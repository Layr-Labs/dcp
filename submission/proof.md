# PSG4-QTIME: a time-favoring frontier instance (q=2/3) of the two-scale family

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
  T   = O( 2^( (17/24) F + (3/4) G - (1/136) G2 ) ),
  S_C = O(n^2),
  S_Q = O(n),
  Q   = O( 2^( (2/3) F - 12 G + (1/2) G2 ) ).                       (0.1)
```

The four exact representative growth indices are `1/2, 0, 0, 1/2`. The fractional
error tolerance is `epsilon(n) = 0` under the exact independent-ideal-copy model
of Section 4. The explicit finite branch of the included framework covers the
small lengths. The selected bounds in (0.1) use only supported rational powers of
`n` and `log2 n`.

**What this submission is.** This is a genuinely new, non-dominated point on the
established square-root-growth sieve frontier, obtained by instantiating the
**complete fixed two-scale family theorem** of `family-source.md` Section 11 at
the admissible rational parameters

```
  q = 2/3,   alpha = 3/8,   alpha2 = 7/16,   eta = 3/4.
```

It is NOT a cube-root algorithm, a new growth index, or an optimality claim, and
it does not use the big-O to hide an unknown inner coefficient: every coefficient
inside each declared exponential is an explicit rational, verified in Section 3.

Relative to the previously published `q = 1/2` row
`T = 2^((3/4) F + (3/4) G - J/12)` (same `F, G`, with `J = G2`), this instance has
a **strictly smaller leading time coefficient** `17/24 < 3/4`, i.e. a strictly
smaller total-work envelope, at the cost of a larger leading source coefficient
`2/3 > 1/2`. The two rows are therefore incomparable (each is better on one of the
two exponential resources and equal on both polynomial spaces and on the clean
tolerance), so this instance adds a new, time-favoring non-dominated corner to the
Pareto frontier. No domination of, or by, the `q = 1/2` rows is claimed.

## 1. The executed program (self-contained in this snapshot)

The complete concrete framework — charged Clifford+T conventions, the exact source
identities and nondestructive label-extraction circuits, the C4096 verified-list
bounded-search combiner, the unused-block/termination laws, the full all-modulus
odd-part and 2-adic decoder, the two literal caps (acquisition `Qcap` and weighted
work `Wcap`), the complete every-branch probability proof, and the complete
`dcp-cyclic-group-order` / `dcp-uniform-clifford-t-bit-operations-v1` resource
ledgers — is reproduced **byte-for-byte** as `family-source.md` in this same
submission directory (the PSG4-SECOND-SCALE proof; SHA-256
`11f96191f1ab9c78f070472c4cb5e0552ec25381398ffc13b51d7f9c1b7c3fc7`). Its
Section 11 proves a single fixed-parameter *two-scale family theorem* for every
admissible `(q, alpha, alpha2, eta)`. That proof is part of THIS submission's
snapshot and is reviewed here on its own bytes; no prior acceptance verdict,
attribution edge, or external claim is used as a mathematical premise, and nothing
is imported from proof prose of any other submission.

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

The fixed rational constants required by Section 11 are computed in Section 2 and
are the only numbers that change from the published selection.

## 2. The family constants for q = 2/3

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

**Admissibility.** `q = 2/3`: `0 < 2/3 < 1/sqrt(2) = 0.70710...`, since
`(2/3)^2 = 4/9 < 1/2`. `alpha = 3/8`, `alpha2 = 7/16`: `0 < 3/8 < 7/16 < 1/2`, and
`alpha2 - alpha = 1/16 < 1`. `eta = 3/4 > 0`. All four parameters are fixed
rationals chosen before any asymptotics, so every hidden constant below may depend
on them but never on `N`, `s`, or outcomes. These are exactly the hypotheses of the
Section 11 theorem, so its conclusion applies verbatim to the program of Section 1.

**Exact constants.** With `q = 2/3`:

```
  2 q^2   = 8/9,
  f       = (1 - 8/9)/(1 + 8/9) = (1/9)/(17/9) = 1/17,
  c       = (2/3)/2 + 1/(4 * 2/3) = 1/3 + 3/8 = 8/24 + 9/24 = 17/24,
  1 - f^2 = 1 - 1/289 = 288/289,
  lambda  = (3/4) * (288/289) / (1/17) = (3/4) * (288/289) * 17 = (3/4)*(288/17)
          = 216/17,
  kappa   = f/4 = 1/68,
  mu      = (2 - 1/289)/4 = (577/289)/4 = 577/1156,
  (1-f)/f = (1 - 1/17)/(1/17) = (16/17) * 17 = 16,
  f/8     = 1/136,
  eta*(1-f)/f = (3/4) * 16 = 12.
```

All are finite rationals; `0 < f = 1/17 < 1`, `lambda = 216/17 > 0`,
`mu = 577/1156 > 0`, and the Section 11 proof's structural facts
(`g_alpha/g_alpha2 -> infinity` since `alpha < alpha2`; upper clipping eventually
inactive since `G/R -> 0` and `u = f R + o(R)`; `mstar = O(R/L)`, `hmax =
Theta(R)`, `H0 = O(n)`, and `K = O(n)`) hold because they depend only on these
fixed rationals and on `0 < q < 1/sqrt(2)`, `0 < alpha < alpha2 < 1/2`, `eta > 0`,
all of which are satisfied. In particular the capacity certificate of Section 11
— the identities

```
  (1 - f^2) c^2 = 1/2,
  (1 - f^2) eta - f lambda = 0,
  2 c (f mu - kappa (1 - f^2)) = c f / 2 > 0,
```

which make the `F*G` cross term cancel and the `F*G2` cross term strictly positive
— are verified for these constants:

```
  (1 - f^2) c^2 = (288/289) * (17/24)^2 = (288/289) * (289/576) = 288/576 = 1/2.      [OK]
  (1 - f^2) eta - f lambda = (288/289)*(3/4) - (1/17)*(216/17)
        = (288/289)*(3/4) - 216/289 = 216/289 - 216/289 = 0.                           [OK]
  f mu - kappa (1 - f^2) = (1/17)*(577/1156) - (1/68)*(288/289).
        (1/17)*(577/1156) = 577/19652;  (1/68)*(288/289) = 288/19652;
        difference = (577 - 288)/19652 = 289/19652 = 289/(68*289) = 1/68.
        2 c * (1/68) = 2*(17/24)*(1/68) = (17/12)*(1/68) = 17/816 = 1/48,
        and c f / 2 = (17/24)*(1/17)/2 = (1/24)/2 = 1/48 > 0.                           [OK]
```

The three identities hold EXACTLY, so the Section 11 capacity argument selects a
trial `R <= ceil(c F + eta G - kappa G2)` with `2 S_u(R) >= n` eventually, and the
executed first-feasible search returns such an `R`. Substituting the constants into
the Section 11 resource conclusion gives exactly (0.1):

```
  c F + eta G - (f/8) G2            = (17/24) F + (3/4) G - (1/136) G2,
  q F - eta((1-f)/f) G + (1/2) G2   = (2/3) F - 12 G + (1/2) G2.
```

The spaces `S_C = O(n^2)`, `S_Q = O(n)` are the family theorem's unchanged
polynomial bounds, because the depth-first live-phase-qubit count
`<= 6n + 1`, all combiner/extraction/decoder scratch is `O(n)`, signed labels and
`K = O(n)` decoder records are `O(n^2)` classical bits, and the extra fixed-power
root fields `g_alpha, g_alpha2, ell_base` use `O(log n)` bits. None of these
depends on the choice of `q`.

## 3. Exact growth indices and the declared envelopes

For each exponential representative in (0.1), `log2 B(n)` is a fixed positive
multiple of the leading scale `F = sqrt(n L)` plus strictly smaller scales
`G, G2 = o(F)` (indeed `G/F = L^(-7/8) -> 0` and `G2/F = L^(-15/16) -> 0`). Hence

```
  log2 log2 max(4, B(n)) = (1/2) log2 n + (1/2) log2 L + O(1),
```

so by the rules' definition `g`, the time and source indices are exactly `1/2`,
independent of every admissible hidden constant. The polynomial representatives
`n^2` and `n` have index `0`. All four claims refer to the ONE selected program of
Section 1, not to different family members.

The structured `dcp-bounds-v4` envelopes declared in `submission.json` encode the
exponents of (0.1) term-by-term in the supported family
`C * 2^(sum_i a_i n^{p_i} (log2 n)^{q_i}) n^r (log2 n)^s`:

* Time: `C = 1`, exponent terms `{a=17/24, p=1/2, q=1/2}`,
  `{a=3/4, p=1/2, q=-3/8}`, `{a=-1/136, p=1/2, q=-7/16}`, `r = s = 0`. The
  highest `(p,q)` term is `(1/2, 1/2)` with positive coefficient `17/24`, so the
  declared growth index is `1/2`.
* Classical space: `C = 1`, empty exponent, `r = 2`, `s = 0`; index `0`.
* Quantum space: `C = 1`, empty exponent, `r = 1`, `s = 0`; index `0`.
* Samples: `C = 1`, exponent terms `{a=2/3, p=1/2, q=1/2}`,
  `{a=-12, p=1/2, q=-3/8}`, `{a=1/2, p=1/2, q=-7/16}`, `r = s = 0`. The highest
  `(p,q)` term is `(1/2, 1/2)` with positive coefficient `2/3`, so the declared
  growth index is `1/2`.

Each structured object uses `comparator = asymptotic-v1`,
`scope = dcp-cyclic-group-order`,
`model = dcp-uniform-clifford-t-bit-operations-v1`, `notation = big-o`, matching
the envelope and the `family-source.md` conventions. No coefficient, exponent,
scope, or cost model is inferred from prose, hints, or a numeric score; every
exponent coefficient is one of the explicit rationals derived in Section 2.

## 4. Full-secret correctness, resources, and error tolerance

Correctness and the two-cap every-branch resource bounds are precisely the
Section 11 conclusion for admissible parameters, whose complete proof — the exact
source identities, the per-width C4096 verified-pair success at least
`3963/4096 > 20/21`, the unused-block uniform-remainder law, the odd-part free
frequency decoder, the 2-adic recovery, the `Qcap`/`Wcap` Markov-plus-coupling
losses, and the union bound giving total failure
`<= 2^-10 + 2^-10 + 2^-14 + 2^-20 < 2^-8` — is contained in `family-source.md`
Sections 2-9 and 11 and is reviewed here on its own bytes. These arguments are
profile-uniform: they use only `u = f R + o(R)`, `mstar = O(R/L)`,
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
square-root-growth (Regev/Kuperberg-class) sieve family: a new non-dominated
frontier point with a strictly smaller leading total-work coefficient
`17/24 < 3/4`, obtained by the proven family theorem at `q = 2/3`. No matching
lower bound on actual cost, literature priority, global optimality, automatic
promotion, or any growth index below `1/2` is claimed. The research target
`2^{O(n^{1/3})}` is not claimed. The complete source's historical credits remain
in `family-source.md`.
