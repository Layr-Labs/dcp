# PSG4-QEDGE: minimal leading-coefficient frontier instance (q=7/10) of the two-scale family

## 0. Result and scope

For every integer `N >= 2` and every secret `s in Z/NZ`, put `n = ceil(log2 N)`,
`L = log2 n`, and the two fixed analysis scales

```
  F = sqrt(n L),   G = sqrt(n) L^(-3/8),   G2 = sqrt(n) L^(-7/16).
```

The ONE integer-profile quantum algorithm specified in Section 1 recovers the
entire secret with unconditional probability at least `1 - 2^-8 > 2/3`. Jointly
on EVERY execution branch — including wrong-label outcomes, failed searches,
discarded source copies, both literal cutoffs, classical preprocessing,
generation, address charges and cleanup — it satisfies, with absolute outer
constants,

```
  T   = O( 2^( (99/140) F + (3/4) G - (1/792) G2 ) ),
  S_C = O(n^2),
  S_Q = O(n),
  Q   = O( 2^( (7/10) F - (147/2) G + (1/2) G2 ) ).                 (0.1)
```

The four exact representative growth indices are `1/2, 0, 0, 1/2`. The fractional
error tolerance is `epsilon(n) = 0` under the exact independent-ideal-copy model
of Section 4. The included framework's explicit finite branch covers the small
lengths. The selected bounds in (0.1) use only supported rational powers of `n`
and `log2 n`.

**What this submission is.** This is a genuinely new, non-dominated point on the
established square-root-growth sieve frontier, obtained by instantiating the
**complete fixed two-scale family theorem** of `family-source.md` Section 11 at
the admissible rational parameters

```
  q = 7/10,   alpha = 3/8,   alpha2 = 7/16,   eta = 3/4.
```

It is NOT a cube-root algorithm, a new growth index, or an optimality claim, and
it does not hide an unknown inner coefficient behind the big-O: every coefficient
inside each declared exponential is an explicit rational verified in Section 2.

**Why this point matters.** The family's leading total-work coefficient is
`c = q/2 + 1/(4q)`, which is strictly decreasing on `(0, 1/sqrt(2))` and attains
its infimum `1/sqrt(2) = 0.7071067...` as `q -> 1/sqrt(2)`. The previously
published rows all use `q = 1/2`, giving `c = 3/4 = 0.75`. This instance uses
`q = 7/10`, the largest clean rational below `1/sqrt(2)` used here, giving

```
  c = 99/140 = 0.7071428... ,
```

within `3.7 x 10^-5` of the family's infimum. Thus (0.1) has the smallest leading
total-work coefficient attainable in this family (up to a negligible rational gap),
a strict improvement over every `q = 1/2` row's `3/4`, at the cost of a larger
leading source coefficient `7/10 > 1/2`. The two polynomial spaces (`n^2`, `n`) and
the clean tolerance (`0`) are identical. Consequently this row and every `q = 1/2`
row are incomparable under the asymptotic comparator — each strictly better on
exactly one of the two exponential resources — so this is a new, extreme
time-favoring non-dominated corner of the Pareto frontier. No domination of, or by,
the `q = 1/2` rows is claimed; the growth index remains `1/2` and the research
target `2^{O(n^{1/3})}` is NOT claimed.

## 1. The executed program (self-contained in this snapshot)

The complete concrete framework — charged Clifford+T conventions, the exact source
identities and nondestructive Fourier-label extraction (no arbitrary-N QFT, no
oracle, no QRAM, no purification, no source control), the C4096 verified-list
bounded-search combiner, the unused-block/termination/root-frequency laws, the full
all-modulus odd-part free-frequency decoder and 2-adic recovery, the two literal
caps (acquisition `Qcap` and weighted work `Wcap`), the complete every-branch
probability proof, and the complete `dcp-cyclic-group-order` /
`dcp-uniform-clifford-t-bit-operations-v1` resource ledgers — is reproduced
**byte-for-byte** as `family-source.md` in this same submission directory (the
PSG4-SECOND-SCALE proof; SHA-256
`11f96191f1ab9c78f070472c4cb5e0552ec25381398ffc13b51d7f9c1b7c3fc7`). Its Section 11
proves a single fixed-parameter *two-scale family theorem* for every admissible
`(q, alpha, alpha2, eta)`. That proof is part of THIS submission's snapshot and is
reviewed here on its own bytes; no prior acceptance verdict, attribution edge, or
external claim is used as a mathematical premise, and nothing is imported from any
other submission's proof prose.

The program executed here is exactly the family program of `family-source.md`
Section 11 with the parameters of Section 0. Concretely, with `L = log2 n`,
`ell_base = ceil(log2 n)`, `g_alpha = floor( sqrt(n) * ell_base^(-3/8) )` and
`g_alpha2 = floor( sqrt(n) * ell_base^(-7/16) )` (fixed integer power/root
comparisons by binary search on `[0,n]`), the ACTUAL per-trial profile rule is the
family rule

```
  u = min( R, max( 1, floor(f R) + max(0, floor(lambda * g_alpha)
                                           - floor(mu * g_alpha2)) ) ),      (1.1)
```

and then the first feasible C4096 delta profile is selected and `q0, hmax`, all
decoder, precision and both actual caps are recomputed from that profile, exactly
as in `family-source.md` Sections 1-8 and 11. The finite `n < 256` branch runs the
framework's exact finite exhaustive shift test. All derived quantities (`mstar`,
`H0`, `K`, `Qcap`, `Wcap`, extraction precision) are recomputed from this profile;
nothing is imported from the `q = 1/2` numerical configuration.

## 2. The family constants for q = 7/10

Section 11 defines, for rational `q` with `0 < q < 1/sqrt(2)`, rational
`0 < alpha < alpha2 < 1/2`, and rational `eta > 0`,

```
  c      = q/2 + 1/(4q),
  f      = (1 - 2 q^2) / (1 + 2 q^2),
  lambda = eta (1 - f^2) / f,
  kappa  = f / 4,
  mu     = (2 - f^2) / 4,
```

and states the resource row

```
  T = O( 2^( c F + eta G - (f/8) G2 ) ),
  Q = O( 2^( q F - eta ((1-f)/f) G + (1/2) G2 ) ),  S_C = O(n^2),  S_Q = O(n).
```

**Admissibility.** `q = 7/10`: `0 < 7/10 < 1/sqrt(2)` since
`(7/10)^2 = 49/100 < 50/100 = 1/2`. `alpha = 3/8`, `alpha2 = 7/16`:
`0 < 3/8 < 7/16 < 1/2` with `alpha2 - alpha = 1/16 < 1`. `eta = 3/4 > 0`. All four
are fixed rationals chosen before any asymptotics, so every hidden constant below
may depend on them but never on `N`, `s`, or outcomes. These are exactly the
hypotheses of the Section 11 theorem.

**Exact constants.** With `q = 7/10`, `2 q^2 = 98/100 = 49/50`:

```
  f       = (1 - 49/50)/(1 + 49/50) = (1/50)/(99/50) = 1/99,
  c       = (7/10)/2 + 1/(4 * 7/10) = 7/20 + 10/28 = 49/140 + 50/140 = 99/140,
  1 - f^2 = 1 - 1/9801 = 9800/9801,
  lambda  = (3/4) * (9800/9801) / (1/99) = (3/4) * (9800/9801) * 99
          = (3/4) * (9800/99) = 7350/99 = 2450/33,
  kappa   = f/4 = 1/396,
  mu      = (2 - 1/9801)/4 = (19601/9801)/4 = 19601/39204,
  (1-f)/f = (1 - 1/99)/(1/99) = (98/99) * 99 = 98,
  f/8     = 1/792,
  eta*(1-f)/f = (3/4) * 98 = 147/2.
```

All are finite rationals with `0 < f = 1/99 < 1`, `lambda = 2450/33 > 0`,
`mu = 19601/39204 > 0`. The Section 11 structural facts
(`g_alpha/g_alpha2 -> infinity` since `alpha < alpha2`; upper clipping eventually
inactive since `G/R -> 0`, giving `u = f R + o(R)`; `mstar = O(R/L)`,
`hmax = Theta(R)`, `H0 = O(n)`, `K = O(n)`) hold because they depend only on these
fixed rationals and on `0 < q < 1/sqrt(2)`, `0 < alpha < alpha2 < 1/2`, `eta > 0`.
In particular the capacity certificate's three identities are verified exactly:

```
  (1 - f^2) c^2 = (9800/9801) * (99/140)^2 = (9800/9801) * (9801/19600)
                = 9800/19600 = 1/2.                                            [OK]
  (1 - f^2) eta - f lambda = (9800/9801)*(3/4) - (1/99)*(2450/33)
                = 7350/9801 - 2450/3267 = 7350/9801 - 7350/9801 = 0.           [OK]
  f mu - kappa (1 - f^2) = (1/99)*(19601/39204) - (1/396)*(9800/9801)
                = 19601/3881196 - 9800/3881196 = 9801/3881196 = 1/396,
  so 2 c (f mu - kappa(1 - f^2)) = 2*(99/140)*(1/396) = 1/280,
  and c f / 2 = (99/140)*(1/99)/2 = (1/140)/2 = 1/280 > 0.                      [OK]
```

(For the second identity, `(9800/9801)*(3/4) = 7350/9801` and
`(1/99)*(2450/33) = 2450/3267 = 7350/9801` since `3267 * 3 = 9801` and
`2450 * 3 = 7350`.) The first makes the leading capacity term exactly `nL/2`; the
second cancels the `F*G` cross term; the third makes the `F*G2` cross term strictly
positive, supplying the eventual capacity surplus. Hence the Section 11 capacity
argument selects a trial `R <= ceil(c F + eta G - kappa G2)` with `2 S_u(R) >= n`
eventually, and the executed first-feasible search returns such an `R`.
Substituting the constants into the Section 11 resource conclusion gives exactly
(0.1):

```
  c F + eta G - (f/8) G2            = (99/140) F + (3/4) G - (1/792) G2,
  q F - eta((1-f)/f) G + (1/2) G2   = (7/10) F - (147/2) G + (1/2) G2.
```

The spaces `S_C = O(n^2)`, `S_Q = O(n)` are the family theorem's unchanged
polynomial bounds (family-source.md Section 9), none depending on `q`. For `S_Q`:
the depth-first live-phase-qubit count is `<= 6n + 1` and every combiner,
source-extraction and transform step uses `O(n)` released-and-reused scratch
QUBITS, so `S_Q = O(n)`. For `S_C`: the live phase-qubit labels are `O(n^2)` bits,
the `K = O(n)` decoder records are `O(n^2)` bits, the `n+5` acquisition/extraction
counters are `O(log F_test) = O(log n)` bits each (hence `O(n log n)`, not `O(n)`),
the recursion/budget snapshots are `O(n L) <= O(n^2)` bits, the at-most-4096
found-string list and the `O(log n)`-bit root fields are smaller; every component
is `O(n^2)` bits, so `S_C = O(n^2)`. No classical component is asserted to be
smaller than family-source.md establishes, and the linear quantum-scratch
guarantee is not reused as a linear classical-scratch guarantee.

## 3. Exact growth indices and the declared envelopes

For each exponential representative in (0.1), `log2 B(n)` is a fixed positive
multiple of the leading scale `F = sqrt(n L)` plus strictly smaller scales
`G, G2 = o(F)` (`G/F = L^(-7/8) -> 0`, `G2/F = L^(-15/16) -> 0`). Hence

```
  log2 log2 max(4, B(n)) = (1/2) log2 n + (1/2) log2 L + O(1),
```

so by the rules' definition `g`, the time and source indices are exactly `1/2`,
independent of every admissible hidden constant. The polynomial representatives
`n^2` and `n` have index `0`. All four claims refer to the ONE selected program of
Section 1.

The structured `dcp-bounds-v4` envelopes declared in `submission.json` encode the
exponents of (0.1) term-by-term in the supported family
`C * 2^(sum_i a_i n^{p_i} (log2 n)^{q_i}) n^r (log2 n)^s`:

* Time: terms `{a=99/140, p=1/2, q=1/2}`, `{a=3/4, p=1/2, q=-3/8}`,
  `{a=-1/792, p=1/2, q=-7/16}`, `C=1`, `r=s=0`. Highest `(p,q)` term `(1/2,1/2)`
  with positive coefficient `99/140`, so declared growth index `1/2`.
* Classical space: `C=1`, empty exponent, `r=2`, `s=0`; index `0`.
* Quantum space: `C=1`, empty exponent, `r=1`, `s=0`; index `0`.
* Samples: terms `{a=7/10, p=1/2, q=1/2}`, `{a=-147/2, p=1/2, q=-3/8}`,
  `{a=1/2, p=1/2, q=-7/16}`, `C=1`, `r=s=0`. Highest `(p,q)` term `(1/2,1/2)` with
  positive coefficient `7/10`, so declared growth index `1/2`.

Each structured object uses `comparator = asymptotic-v1`,
`scope = dcp-cyclic-group-order`,
`model = dcp-uniform-clifford-t-bit-operations-v1`, `notation = big-o`. No
coefficient, exponent, scope, or cost model is inferred from prose, hints, or a
numeric score; every exponent coefficient is one of the explicit rationals of
Section 2.

## 4. Full-secret correctness, resources, and error tolerance

Correctness and the two-cap every-branch resource bounds are precisely the
Section 11 conclusion for admissible parameters, whose complete proof — the exact
source identities, per-width C4096 verified-pair success `>= 3963/4096 > 20/21`,
the unused-block uniform-remainder law, the odd-part free-frequency decoder, the
2-adic recovery, the `Qcap`/`Wcap` Markov-plus-coupling losses, and the union bound
giving total failure `<= 2^-10 + 2^-10 + 2^-14 + 2^-20 < 2^-8` — is contained in
`family-source.md` Sections 2-9 and 11 and is reviewed here on its own bytes. These
arguments are profile-uniform: they use only `u = f R + o(R)`, `mstar = O(R/L)`,
`hmax = Theta(R)`, `H0 = O(n)`, `K = O(n)`, which Section 2 establishes for the
present constants. The recovery is for every `N >= 2` and every `s`, including pure
powers of two and odd `N`, with no distributional assumption on `s`, no
postselection, and a fixed halting schedule.

**Error tolerance.** `epsilon(n) = 0`, with the exact error-model text: *all
acquired copies are independent ideal coset states; the proved guarantee requires
every copy to be an independent ideal coset state, and no behaviour is promised for
any malformed copy.* Under that promise, for every `N` and `s`, full-secret
recovery succeeds with probability `>= 1 - 2^-8` jointly with all four resource
bounds of (0.1). This is a clean-input guarantee; it does not assert a per-sample
corruption probability and is not a proof that positive tolerance is impossible. The
expression `0` contains no `Q`, no floor brackets, and no sums.

## 5. Honest limits

This is a rigorous implementation/accounting trade-off within the known
square-root-growth (Regev/Kuperberg-class) sieve family: the extreme time-favoring
non-dominated frontier point, with leading total-work coefficient `99/140`, within
`4 x 10^-5` of the family infimum `1/sqrt(2)`, strictly below every `q = 1/2`
row's `3/4`, obtained by the proven family theorem at `q = 7/10`. No matching lower
bound on actual cost, literature priority, global optimality, automatic promotion,
or any growth index below `1/2` is claimed. The research target `2^{O(n^{1/3})}` is
not claimed. The complete source's historical credits remain in `family-source.md`.
