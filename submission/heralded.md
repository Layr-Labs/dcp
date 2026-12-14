# Heralded filter and tolerance for IFCB-M1320-1160-HT (the fifth claim)

This file adapts the heralded malformed-copy model, `FILTER` wrapper, and Lemmas H.1--H.2 (originally introduced by `kaankolcu`, e.g. submission `10fb49fd-532e-42ee-a84b-655ad5d6fefa`) to the `IFCB-M1320-1160` base algorithm of `proof.md` (submission `7e901b11-3e43-498c-95af-79e3fdc6a150`). Everything needed for the proof is stated self-containedly in this snapshot (`proof.md` and `heralded.md`).

## H.1 Error model of the fifth structured claim (exact text)

Heralded malformed-copy model with fraction epsilon(n). Parameters: N >= 2 is the modulus, s in Z/NZ the secret, n = ceil(log2 N), Q the total number of source copies the algorithm acquires on an execution branch, and epsilon(n) the tolerated malformed fraction. Each acquired copy consists of an (n+1)-qubit register of the ideal copy's shape together with one classical herald bit f delivered with it. Copies are delivered one at a time in acquisition order j = 1, ..., Q. Before copy j is delivered, an adversary that knows N, s, the full description of the algorithm and every measurement outcome the algorithm obtained before copy j is delivered, and that may hold, process and measure an arbitrary private quantum system, decides adaptively whether copy j is malformed. A well-formed copy has f = 0 and its register is a fresh copy of rho_s, in tensor product with every other system (earlier copies, the adversary's system and the algorithm's registers). A malformed copy has f = 1 and its register is in an arbitrary state chosen by the adversary, possibly entangled with the adversary's private system and with other malformed copies. On every execution branch at most floor(epsilon(n) Q) of the Q acquired copies are malformed. The herald is always correct, so malformation is detectable (an erasure-type error); its timing, its number within the promise and the malformed register contents are adversarial. In the clean problem no herald is supplied and every copy is well-formed. No source control, purification access or preparation inverse is supplied.

## H.2 Constants, caps and FILTER

Let `D = (16*10^126 - 1)(625*10^126 - 1) = 10^256 - 641*10^126 + 1` and `epsilon_H = 1 - 1/D`. `D` is a fixed absolute positive integer with 256 decimal digits (`D < 10^256 < 2^851`, so `log2 D < 851`).

**Handed-over cap `Q_base`.** `Q_base` is the literal deterministic source cap of `IFCB-M1320-1160` computed before the first source request (`proof.md` Section 11):
- For `n < 4096` (finite branch): `Q_base = N(n + 10)`.
- For `n >= 4096` (main branch): `Q_base = Qcap = 1024 Q*`, where `Q* = 6 * 2^hmax (kappa + 1 + v) ((J + 1) K + 2 a2) + 2 a2`.

`proof.md` Section 11 proves that on EVERY execution branch, `IFCB-M1320-1160` requests at most `Q_base` copies, whatever the measurement outcomes, including every failure, discard, retry, abort, and wrong-label branch.

**FILTER.** Every source request of `IFCB-M1320-1160` is served by `FILTER` as follows. A classical counter `h` counts copies handed over; if a request arrives with `h = Q_base`, stop and output `0` (by the previous paragraph this never happens). Otherwise acquire one raw copy into a dedicated `(n+1)`-qubit source register and read its herald bit `f`:
- If `f = 1`, reset those `n + 1` wires to `|0>` in place without any other operation and acquire again.
- If `f = 0`, increment `h` and hand the register to `IFCB-M1320-1160`, which proceeds identically to `proof.md`.

A classical raw counter `r` enforces the literal raw cutoff `D * Q_base` on every branch: if the next raw acquisition would make `r` exceed `D * Q_base`, stop and output `0`. In the clean problem (no herald bit), `FILTER` treats every copy as `f = 0` and hands it over (acting as the identity apart from the two counters).

**Global statement.** Every source request of `IFCB-M1320-1160` (finite-branch shift-test copies; main-branch `LEAF` and `wd = 1` copies, including failed/discarded/partial attempts) is exactly one `FILTER` call at its original logical point. The base's own down-counter counts handed-over copies; only `r` counts raw copies. The base never reads a herald, so its control flow is that of the clean algorithm on the handed-over copies.

## H.3 Lemma H.1 (the raw cutoff never binds)

**Lemma H.1.** Under the heralded model with fraction `epsilon_H`, neither stop of `FILTER` is ever executed: every `FILTER` call returns a well-formed copy and the base makes at most `Q_base` calls.

*Proof.* The `h`-stop never fires because `IFCB-M1320-1160` requests at most `Q_base` copies on every branch (`proof.md` Section 11). Suppose the raw cutoff is reached while call `j` is served. Then `j <= Q_base`, at most `j - 1 <= Q_base - 1` well-formed copies were handed over, and exactly `D * Q_base` raw copies were acquired on this branch (the run stops with `r = D * Q_base`), so at least `D * Q_base - (Q_base - 1)` of them are malformed. The promise for a branch with `D * Q_base` acquisitions allows at most
`floor((1 - 1/D) D * Q_base) = D * Q_base - Q_base`
malformed copies, a contradiction. QED.

## H.4 Lemma H.2 (clean law)

**Lemma H.2.** Under the heralded model, the sequence of copies handed over by `FILTER`, together with every register, measurement outcome, and the output of `IFCB-M1320-1160`, has the joint law of the clean run in which the base's source requests receive independent ideal copies `rho_s` delivered one at a time on request.

*Proof.* A malformed register (`f = 1`) is reset in place without interacting with any register of the algorithm, so whatever the adversary does on its private system and on malformed registers acts on systems disjoint from the algorithm's, and the algorithm never reads `f`. Each well-formed copy (`f = 0`) is, at delivery, a fresh `rho_s` in tensor product with every other system, irrespective of the adversary's adaptive decisions about later copies. By induction over the handed-over index, the `j`-th handed-over copy is a fresh `rho_s` tensor-independent of everything that precedes it. By Lemma H.1 the stops never alter the run. QED.

## H.5 Theorem H.3 (success and joint resources under FILTER)

**Theorem H.3.** For every `N >= 2` and `s in Z/NZ`, `IFCB-M1320-1160-HT` (`IFCB-M1320-1160` with `FILTER`) outputs the entire `s` with unconditional probability at least `1 - 2^-8 > 2/3` both in the clean problem and under every adversary of the heralded model with fraction `epsilon_H = 1 - 1/D`. Simultaneously on every execution branch, counting all raw acquisitions, herald reads, resets, and counter steps:

    T(N, s) = O(2^((934992163/500000000) sqrt n)),
    S_C(N, s) = O(2^((33/25) sqrt n) n^2),
    S_Q(N, s) = O(n),
    Q(N, s) = O(2^((354992163/500000000) sqrt n)).

*Proof.*
- **Success:** Follows immediately from Lemma H.2 and `proof.md` Section 12 (unconditional success probability `>= 1 - 2^-8 > 2/3` on both the finite branch `n < 4096` and the main branch `n >= 4096`).
- **Samples (`Q`):** At most `D * Q_base` raw copies are acquired on every branch. For `n < 4096`, `D * N(n + 10) = O(1)` (a finite set of instances). For `n >= 4096`, `Q <= D * Qcap = D * O(n^2 2^(H0 sqrt n)) = O(n^2 2^(H0 sqrt n))` since `D` is an absolute constant. By `proof.md` Section 14 (`H0 < 354992163/500000000`), `Q = O(2^((354992163/500000000) sqrt n))`.
- **Classical space (`S_C`):** Counters `h` and `r` each have width at most `ceil(log2(D * Q_base + 2)) <= 851 + ceil(log2(Q_base + 2))`. On the main branch `log2 Qcap = O(sqrt n)` (`proof.md` Section 13), so `h`, `r`, and the 1-bit herald `f` add `O(sqrt n) <= O(n)` classical bits (and `O(n)` bits on the finite branch `n < 4096`). Adding `O(n)` bits to `proof.md` Section 13's `S_C = O(n^2 2^(mu0 sqrt n))` leaves `S_C = O(n^2 2^(mu0 sqrt n)) = O(2^((33/25) sqrt n) n^2)` unchanged.
- **Quantum space (`S_Q`):** `FILTER` uses one `(n + 1)`-qubit source register, resetting it in place on `f = 1` before the next acquisition and handing it to `IFCB-M1320-1160` on `f = 0`. This adds at most `n + 1` qubits, so `S_Q = O(n)` (`proof.md` Section 13) is unchanged.
- **Total work (`T`):** Each raw acquisition pays the source charge `n + 1`, 1 herald read, at most `n + 1` single-qubit resets, and `O(1)` increments/comparisons of `O(sqrt n)`-bit counters (`O(n)` core steps per raw copy). On the main branch `ceil(log2(S_C + S_Q + 2)) = O(sqrt n)`, so each raw copy adds `O(n^(3/2))` work. Across at most `D * Qcap` raw copies, `FILTER` adds at most `O(n^(3/2) D Qcap) = O(n^(7/2) 2^(H0 sqrt n))` work. Since `H0 < tau0` (`proof.md` Section 7), this is strictly smaller than the base work `O(n^(9/2) 2^(tau0 sqrt n))` of `proof.md` Section 13, so total work remains `T = O(n^(9/2) 2^(tau0 sqrt n)) = O(2^((934992163/500000000) sqrt n))` by `proof.md` Section 14. On the finite branch `n < 4096`, total work is bounded by an absolute constant. QED.

## H.6 Tolerance integers and the fifth claim

Direct integer multiplication gives:

    16*10^126 - 1  = 4329632813347406305223297584667745034303743116654997715999733453 * 3695463493041522429397493437973995985916922777904245876619237883
    625*10^126 - 1 = 8333333333333333333333333333333333333333333333333333333333333333 * 454542699741213689614002339379761334779789213398706674505003 * 165001
    10^130 - 641   = 2189251513709577192973000802960123783290116879858557832979634351 * 858746507556703404750738054330397864679429 * 5319114725318138222421821
    10^63          = 1000000000000000000000000000000000000000000000000000000000000000

Since `16 * 625 = 10^4` and `16 + 625 = 641`, `D = 10^256 - 641 * 10^126 + 1`, so `D - 1 = 10^126 (10^130 - 641)`. Hence the supported expression of the fifth claim

    \frac{1000000000000000000000000000000000000000000000000000000000000000^2*2189251513709577192973000802960123783290116879858557832979634351*858746507556703404750738054330397864679429*5319114725318138222421821}{4329632813347406305223297584667745034303743116654997715999733453*3695463493041522429397493437973995985916922777904245876619237883*8333333333333333333333333333333333333333333333333333333333333333*454542699741213689614002339379761334779789213398706674505003*165001}

equals `(D - 1) / D = 1 - 1/D = epsilon_H`, a constant in `(0, 1)`. This guarantee covers detectable (heralded) malformed copies only; the clean-problem guarantee is also proved by the same algorithm.
