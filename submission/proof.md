# PSG4 two-scale family instance: q=7/10, alpha=3/8, alpha2=7/16, eta=1/4

## 0. Result and scope

For every integer `N >= 2` and every secret `s in Z/NZ`, put `n = ceil(log2 N)`,
`L = log2 n`, `F = sqrt(n L)`, `G = sqrt(n) L^(-3/8)`, `G2 = sqrt(n) L^(-7/16)`.
The ONE integer-profile quantum algorithm of Section 1 recovers the entire secret
with unconditional probability at least `1 - 2^-8 > 2/3`, and jointly on EVERY
execution branch (wrong labels, failed searches, discarded copies, both literal
cutoffs, preprocessing, generation, addressing, cleanup), with absolute outer
constants,

```
  T   = O( 2^( (99/140)F + (1/4)G - (1/792)G2 ) ),
  S_C = O(n^2),  S_Q = O(n),
  Q   = O( 2^( (7/10)F - (49/2)G + (1/2)G2 ) ).
```

The four exact representative growth indices are `1/2, 0, 0, 1/2`; the fractional
error tolerance is `epsilon(n) = 0` (Section 4). This is a non-dominated point on
the established square-root-growth sieve Pareto frontier obtained by instantiating
the proven **fixed two-scale family theorem** of `family-source.md` Section 11 at
the admissible rational parameters `q=7/10, alpha=3/8, alpha2=7/16, eta=1/4`. It is NOT a cube-root algorithm, a new
growth index, or an optimality claim, and hides no unknown inner coefficient:
every exponent coefficient is an explicit rational verified in Section 2. The
leading total-work coefficient is `c = q/2 + 1/(4q) = 99/140`.

## 1. The executed program (self-contained in this snapshot)

The complete concrete framework -- charged Clifford+T conventions; exact source
identities and nondestructive Fourier-label extraction (no arbitrary-N QFT, no
oracle, no QRAM, no purification, no source control); the C4096 verified-list
bounded-search combiner; the unused-block/termination/root-frequency laws; the
full all-modulus odd-part free-frequency decoder and 2-adic recovery; the two
literal caps (acquisition `Qcap`, weighted work `Wcap`); the complete every-branch
probability proof; and the complete `dcp-cyclic-group-order` /
`dcp-uniform-clifford-t-bit-operations-v1` resource ledgers -- is reproduced
BYTE-FOR-BYTE as `family-source.md` (the PSG4-SECOND-SCALE proof, SHA-256
`11f96191f1ab9c78f070472c4cb5e0552ec25381398ffc13b51d7f9c1b7c3fc7`). Its
Section 11 proves a fixed-parameter two-scale family theorem for every admissible
`(q, alpha, alpha2, eta)`. That proof is in THIS snapshot and reviewed on its own
bytes; no prior acceptance verdict or external claim is used as a premise, and
nothing is imported from any other submission's proof prose.

The program executed here is exactly the Section 11 family program with the
parameters `q=7/10, alpha=3/8, alpha2=7/16, eta=1/4`: with `ell_base = ceil(log2 n)`,
`g_alpha = floor(sqrt(n) ell_base^(-3/8))`,
`g_alpha2 = floor(sqrt(n) ell_base^(-7/16))` (fixed integer power/root comparisons),
the actual per-trial profile is the family rule
`u = min(R, max(1, floor(f R) + max(0, floor(lambda g_alpha) - floor(mu g_alpha2))))`,
the first feasible C4096 delta profile is selected, and `q0, hmax`, all decoder,
precision and both caps are recomputed from that profile exactly as in
`family-source.md` Sections 1-8 and 11. The finite `n < 256` branch runs the
framework's exact finite exhaustive shift test.

## 2. The family constants

Section 11 fixes, for rational `0 < q < 1/sqrt(2)`, `0 < alpha < alpha2 < 1/2`,
`eta > 0`: `c = q/2 + 1/(4q)`, `f = (1-2q^2)/(1+2q^2)`,
`lambda = eta(1-f^2)/f`, `kappa = f/4`, `mu = (2-f^2)/4`, and the resource row
`T = O(2^(cF + eta G - (f/8)G2))`, `Q = O(2^(qF - eta((1-f)/f)G + (1/2)G2))`,
`S_C = O(n^2)`, `S_Q = O(n)`.

**Admissibility.** `q = 7/10` satisfies `0 < q < 1/sqrt(2)` since
`q^2 = 49/100 < 1/2`; `alpha = 3/8 < alpha2 = 7/16 < 1/2` with
`alpha2 - alpha = 1/16 < 1`; `eta = 1/4 > 0`. All are fixed rationals, so
hidden constants may depend on them but never on `N`, `s`, or outcomes -- exactly
the Section 11 hypotheses.

**Exact constants and capacity identities.** `f = 1/99`, `c = 99/140`,
`lambda = 2450/99`, `kappa = 1/396`, `mu = 19601/39204`, `(1-f)/f = 98`,
`eta((1-f)/f) = 49/2`, `f/8 = 1/792`. The three capacity identities hold
EXACTLY:

```
  (1 - f^2) c^2            = 1/2  -> 1/2
  (1 - f^2) eta - f*lambda = 0  -> 0
  2c(f*mu - (f/4)(1-f^2))  = 1/280 = c f / 2 = 1/280 > 0
```

The first makes the leading capacity term `nL/2`; the second cancels the `F*G`
cross term; the third makes the `F*G2` cross term strictly positive (the capacity
surplus). Hence Section 11 selects `R <= ceil(cF + eta G - kappa G2)` with
`2 S_u(R) >= n` eventually, and substituting the constants gives the resource row
of Section 0. The structural facts (`g_alpha/g_alpha2 -> infinity`,
`u = fR + o(R)`, `mstar = O(R/L)`, `hmax = Theta(R)`, `H0 = O(n)`, `K = O(n)`)
hold because they depend only on these fixed rationals and the admissibility
ranges. The spaces `S_C = O(n^2)`, `S_Q = O(n)` are Section 9's unchanged
polynomial bounds, independent of `q` and `eta`.

## 3. Growth indices and declared envelopes

For each exponential representative, `log2 B` is a fixed positive multiple of
`F = sqrt(nL)` plus strictly smaller scales `G, G2 = o(F)`, so
`log2 log2 max(4,B) = (1/2) log2 n + (1/2) log2 L + O(1)` and the time and source
indices are exactly `1/2`; the polynomial representatives `n^2, n` give index `0`.
The structured `dcp-bounds-v4` objects in `submission.json` encode each exponent
term-by-term with highest `(p,q) = (1/2, 1/2)` carrying the positive leading
coefficient (`99/140` for time, `7/10` for samples), so the declared indices are
`1/2`. All use `comparator=asymptotic-v1`, `scope=dcp-cyclic-group-order`,
`model=dcp-uniform-clifford-t-bit-operations-v1`, `notation=big-o`; no coefficient
is inferred from prose or a score.

## 4. Correctness, resources, and error tolerance

Full-secret correctness and the two-cap every-branch resource bounds are the
Section 11 conclusion for admissible parameters, whose complete proof (source
identities, C4096 verified-pair success `>= 3963/4096 > 20/21`, unused-block
uniform-remainder law, odd-part free-frequency decoder, 2-adic recovery,
`Qcap`/`Wcap` Markov-plus-coupling losses, union bound to total failure
`<= 2^-10 + 2^-10 + 2^-14 + 2^-20 < 2^-8`) is in `family-source.md` Sections 2-9
and 11 and reviewed here on its own bytes. The recovery is for every `N >= 2` and
every `s`, with no distributional assumption, no postselection, and a fixed
halting schedule.

Error tolerance: `epsilon(n) = 0`; error model *all acquired copies are
independent ideal coset states; the proved guarantee requires every copy to be an
independent ideal coset state, and no behaviour is promised for any malformed
copy.* Under that promise full-secret recovery succeeds with probability
`>= 1 - 2^-8` jointly with all four resource bounds. This is a clean-input
guarantee, not a per-sample corruption probability, and not a proof that positive
tolerance is impossible. The expression `0` contains no `Q`, floor brackets, or
sums.

## 5. Honest limits

A rigorous implementation/accounting trade-off within the known
square-root-growth (Regev/Kuperberg-class) sieve family: a non-dominated frontier
point with leading total-work coefficient `99/140`, proven by the family theorem at
`q=7/10, alpha=3/8, alpha2=7/16, eta=1/4`. No matching lower bound, priority, optimality, automatic promotion, or any
growth index below `1/2` is claimed; the target `2^{O(n^{1/3})}` is not claimed.
