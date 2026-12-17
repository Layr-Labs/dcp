# PSG4 q=7/10 denominator-scale: dominating the plain q=7/10 frontier point

## 0. Selected theorem and provenance

For every integer N>=2 and secret s in Z/NZ, let n=ceil(log2 N). For n>=2
write L=log2 n and define the analysis scales

 F=sqrt(nL), G=sqrt(n)L^(-3/8), J=sqrt(n)L^(-7/16), H=sqrt(n)L^(-1/2)log2 L.

The ONE integer program specified in Section 1 recovers the entire secret
with unconditional probability at least 1-2^-8. On EVERY execution branch,
including wrong-label outcomes, failed searches, discarded source copies,
cutoffs, classical preprocessing, address charges and cleanup, jointly

 T=O(2^((99/140)F+(3/4)G-(1/400)J)), S_C=O(n^2), S_Q=O(n),
 Q=O(2^((7/10)F-(147/2)G+(99/400)J)).                        (0.1)

All outer constants are absolute, independent of N, s and outcomes. The four
exact representative growth indices are 1/2,0,0,1/2. Fractional error tolerance
is zero under the exact independent-ideal-copy model of Section 7. The explicit
finite branch covers n<256. H is an INTERNAL analytic scale; it is never
misencoded as a structured bound term. The selected bounds in (0.1) contain only
supported rational powers of n and log2 n.

This is a lower-order resource improvement within the established
square-root-growth sieve family: it combines the family's leading quarter-step
constant c=q/2+1/(4q) at the time-favoring base q=7/10 (giving the near-minimal
leading total-work coefficient 99/140) with a denominator (log-log) scale correction
that reshapes the J-scale coefficients. It is not a cube-root algorithm, a new
growth index, or an optimality claim. Its actual integer base changes, so every
profile, decoder quantity, precision and both literal resource caps are
recomputed.

Two directly used public sources are declared and attributed:

* PSG4-SECOND-SCALE (the family framework), included BYTE-FOR-BYTE as
  family-source.md, SHA-256
  11f96191f1ab9c78f070472c4cb5e0552ec25381398ffc13b51d7f9c1b7c3fc7. It supplies
  the complete C4096 instrument, exact source/extraction and quantum circuits,
  the unused-label law, the full all-modulus odd-part and 2-adic decoder, both
  caps, the every-branch probability proof, the charged Clifford+T ledgers, and
  the integral capacity inequality 2S_u(R)>=(R^2-u^2)/D_R with D_R<=log2 R+4,
  which holds for EVERY integer profile.
* The denominator-scale (log-log) construction of the accepted PSG4-QLOG
  submission 8870de8 and its cited PSG4-LOGLOG-ENDPOINT 08d74dc3, which first
  introduced the integer h-root a^2 ell<=n z^2 and its capacity bookkeeping at
  the base q=1/2. The present proof ADAPTS that construction to q=7/10 with the
  constants derived in Section 2; the h-root definition, the profile rule (1.1)
  and the capacity certificate (3.1)-(3.5) are written out explicitly below and
  reviewed on their own merits. No prior acceptance or attribution verdict is
  used as a mathematical lemma.

Its selected numerical configuration is NOT executed here. The conventions,
circuits and probability arguments in family-source.md Sections 1-8 are executed
with Section 1 below replacing its profile-selection rule at EVERY use. Its
Sections 9 and 11 selected resource conclusions are replaced by this proof's
Sections 3-6, not silently combined with a different configuration.

## 1. Complete executed integer rule

For n<256 execute family-source.md Section 8's exact finite exhaustive shift
test, with n+10 fresh copies per candidate. For n>=256 compute

 ell=ceil(log2 n), z=ceil(log2 ell),
 g=max integer a>=0 with a^8 ell^3<=n^4,
 j=max integer a>=0 with a^16 ell^7<=n^8,
 h=max integer a>=0 with a^2 ell<=n z^2.

These are finite integer roots, found by binary search on [0,n], with fixed
integer powers and comparisons. Ceilings of logarithms of integers use bit
lengths and an exact power-of-two check. No real arithmetic oracle is supplied.
For EVERY positive integer trial R set

 u=min(R,max(1,floor(R/99)+floor(2450 g/33)-floor(j/4)+h)).     (1.1)

Since g>=j and 2450/33>1/4, the base correction floor(2450 g/33)-floor(j/4)+h is
nonnegative. Thus u>=floor(R/99) unless that floor is zero, when u>=1. This
implies u>=R/200 for R>=1. Clipping makes every trial meaningful with 1<=u<=R.

Set delta(v) to the least integer d>=0 with 20*2^d>=21*(2v+6). Start at v=R and
repeatedly subtract delta(v), retaining values v>=u. Reverse the retained
sequence to obtain v_1,...,v_m=R, and let S=sum_i v_i. Choose the FIRST positive
R for which 2S>=n, using sequential search. This does not assume monotonicity of
S or of the clipped rule. Since R itself is retained, the search terminates by
R=ceil(n/2). All its work is polynomial in n, even by enumerating each trial and
each height literally.

Run the FULL algorithm in family-source.md Sections 1-8 with this selected
profile and u. In particular, greedily allocate actual widths b_i<=2v_i, from the
root downward, summing to each requested B; use b_i+6 fresh children at every
positive width, with C4096 bounded Grover discovery, verified pairs and exact
phase compression. A zero width returns its child. Depth-first evaluation
discards every failed attempt's inputs. All source transforms, signed labels and
exact extraction circuits remain as specified.

Recompute, rather than import from another configuration,

 q0=(2u+6)*2^(R-u), hmax=1+floor(u/8),

and the complete source Section 6's h,stride,nq,odd stages Sodd and
K=2^13(ceil(log2 nq)+ceil(log2 n)+30). If M=1, set K=Sodd=0 as there. Its
complete CRT multiplier, frequency grids and 2-adic correction are used. Use
literal integer caps

 H0=Sodd*K+2n, Qstar=6(2u+6)*2^(R-u)*H0+2n, Qcap=1024 Qstar,
 Wstar=3m*2^R*H0, Wcap=1024 Wstar.

Check the acquisition counter before EVERY source copy, including rejected
Fourier labels; abort to output 0 before exceeding Qcap. Check and charge weight
2^v_i before every complete level-i combiner attempt; abort before exceeding
Wcap. Child work before a parent abort remains charged. EXTRACT uses this actual
Qcap, with h_e=ceil(log2(2^16 Qcap(n+5))) and 2^21 h_e collective rounds in each
basis, as in complete source Section 3. No source control, inverse preparation,
purification, QRAM or extra oracle is used.

## 2. The derived constants

With q=7/10 the family constants are f=(1-2q^2)/(1+2q^2)=1/99 and
c=q/2+1/(4q)=99/140. The profile multipliers in (1.1) are the exact rationals

 f=1/99, lambda=eta(1-f^2)/f=2450/33, mu=1/4, rho=1, nu=1, eta=3/4,

and kappa_J=f*mu/(1-f^2)=99/39200. Here lambda is the G multiplier 2450/33, mu the
quarter-J multiplier, rho the unit h multiplier, and eta,nu,kappa_J appear only
in the analysis trial of Section 3. Admissibility: q^2=49/100<1/2 so
0<q<1/sqrt(2); 3/8<7/16<1/2; eta,nu,rho,mu,lambda>0. All are fixed rationals, so
hidden constants may depend on them but never on N, s or outcomes. The two
polynomial spaces are family-source.md Section 9's bounds, independent of these
choices.

## 3. Root estimates and direct capacity certificate

All assertions in this section are asymptotic inequalities with absolute
constants and an eventual threshold independent of N and s. Finite exceptions
still execute (1.1) and the literal caps; they enlarge only outer resource
constants. Put x=sqrt(n), k=log2 L. As n tends to infinity,

 g=G+O(G/L+1), j=J+O(J/L+1), h=H+O(x/sqrt(L)+1).            (3.1)

Indeed ell lies in [L,L+1], z lies in [k,k+2] eventually, and the exact roots
equal the floors of x ell^(-3/8), x ell^(-7/16), and x z/sqrt(ell). For a fixed
a>0, convexity gives 1-a/L<=(1+1/L)^(-a)<=1. Floor errors are at most one. All
three scales are o(F).

The complete source's integral estimate applies to EVERY integer u:

 2S_u(R)>=(R^2-u^2)/D_R,  D_R<=log2 R+4.                    (3.2)

For clarity it also follows directly by assigning to each retained height v the
interval [max(u,v-delta(v)),v]; these contiguous intervals cover [u,R], on each
the integral of 2t is <=2v*delta(v)<=2v*D_R, and delta(v)<=log2 R+4 holds for
1<=v<=R by its exact definition. Summing proves (3.2) for every integer profile.

Consider the ANALYSIS trial Rtest=ceil(R0), where

 R0=(99/140)F+(3/4)G-(99/39200)J+H,
 u0=f*R0+lambda*G-mu*J+rho*H
   =(1/140)F+(297/4)G-(9801/39200)J+(100/99)H.

This is an analytic comparison trial, not an uncharged operation in the program.
Eventually Rtest is positive, less than F, and neither clipping endpoint binds:
u0/R0 tends to f=1/99 and (3.1) has o(F) error. The actual integer u at this trial
satisfies u=u0+E with E=O(x/sqrt(L)+G/L+J/L+1)=o(F), so |2u0 E+E^2|=o(n k) and
the ceiling contributes O(F+1)=o(n k). Exact expansion gives, with the pair
coefficients computed from the displayed R0 and u0,

 R0^2-u0^2 = (1/2)F^2 + (9701/6930)F H + (-11025/2)G^2 + (297/8)G J
             + (-297/2)G H + (-9801/156800)J^2 + (9801/19600)J H + (-199/9801)H^2.     (3.3)

The F G and F J
coefficients cancel EXACTLY (F G coefficient = 2(c*eta-u0F*u0G)=0 and
F J coefficient = 2(c*(-kappa_J)-u0F*u0J)=0, verified from the displayed
rationals), the F^2 coefficient is (1-f^2)c^2=1/2, and F H=n k. Every term in
[lower] is o(n k): for example G^2/(n k)=L^(-3/4)/k, G J/(n k)=L^(-13/16)/k,
G H/(n k)=L^(-7/8), J^2/(n k)=L^(-7/8)/k, J H/(n k)=L^(-15/16), and
H^2/(n k)=k/L all tend to zero. Thus with the actual rounded u,

 (Rtest^2-u^2)/n = L/2+(9701/6930)k+o(k),
 log2 Rtest+4 = L/2+k/2+O(1).                               (3.4)

There is a strictly positive (3118/3465)k surplus, since 9701/6930-1/2=3118/3465>0.
As k tends to infinity, (3.4) and (3.2) prove 2S_u(Rtest)>=n eventually. The
executed FIRST feasible search therefore selects

 R<=ceil((99/140)F+(3/4)G-(99/39200)J+H).                        (3.5)

Also each retained height is <=R and their number <=R, so n<=2S<=2R^2 and
R>=sqrt(n/2). From (3.5), R=O(F). Because g,j,h=o(sqrt(n)) and R>=sqrt(n/2),
clipping is eventually inactive at the SELECTED R and u=f R+o(R)=Theta(R). These
facts justify all complete-source per-attempt and decoder estimates.

## 4. All acquired source copies, with the full supported bound

The complete source's deterministic caps give Q<=Qcap with
log2 Qcap<=R-u+O(L); all constants absolute. At the actual inactive-clipping
base, R-u<=(1-f)R-floor(lambda g)+j/4-h+2, whence inserting (3.1) and (3.5) the
coefficients are exact:

 R-u <= (7/10)F-(147/2)G+(99/400)J-(1/99)H + O(G/L+J/L+H/k+H/L+1).   (4.1)

Here (1-f)c=7/10, (1-f)eta-lambda=-(147/2), -(1-f)kappa_J+mu=mu/(1+f)=99/400, and
(1-f)nu-rho=-(1/99)<0. Each error term in (4.1), and the O(L) from the cap,
is o(H): (G/L)/H=L^(-7/8)/k, (J/L)/H=L^(-15/16)/k, (H/k)/H=1/k, and L/H tends to
zero. Hence eventually

 log2 Qcap <= (7/10)F-(147/2)G+(99/400)J-(1/200)H.

Dropping ONLY this proved negative remainder establishes exactly the supported Q
representative in (0.1). No positive logarithmic, polynomial or smaller-scale
term is discarded. This is the total number of original source acquisitions, not
surviving leaves, roots or quantum storage.

## 5. All charged work and both spaces

Since u>=R/200 and n<=2R^2, the complete source's exact bounded combiner cost is
O(R^2 L*2^(v_i)) core work per entire attempt, not oracle queries alone. The
actual Wcap, the profile m=O(R/L), and the full decoder bound H0=O(n) give all
combiner core work O(n R^3*2^R). Source extraction costs O(n^2 L) per acquired
copy; its total is smaller because u=Theta(R). The exact odd decoder enumerates
its full frequency grid with cost poly(n)*2^(R-u), also smaller. Integer roots,
sequential profile search, CRT, arithmetic tables and all cap bookkeeping use
polynomial work. Every address is charged under total allocated storage O(n^2),
adding O(L) to the core ledger. Streaming generation, initialization,
measurements, failed Grover trials, rejected labels and resets are included.
Thus the same every-branch bound as the complete framework, now at the new R, is

 T=O(n^(5/2)L^(5/2)*2^R).

Using (3.5), the logarithm of this envelope is at most
(99/140)F+(3/4)G-(99/39200)J+H+O(L+log2 L). Since H/J=(log2 L)L^(-1/16) tends to zero
and (L+log2 L)/J also tends to zero, their sum is eventually at most J/39200. The
identity kappa_J-1/39200=99/39200-1/39200=1/400 proves the EXACT selected time bound
in (0.1). All coefficients inside the declared exponential are explicit
rationals; unknown constants occur only in the outer big-O and in paid
lower-order errors with the stated strict margins.

Depth-first live phase qubits number at most B+5m_active+1<=6n+1; all
complete-source modular/extraction/search scratch is O(n). Thus S_Q=O(n). Full
signed labels, decoder frequencies, recursion frames, precision/cap words, the
constant-4096 found list and extraction counters are O(n^2) classical bits as
derived in family-source.md Section 9; the n+5 counters of O(log n) bits give
O(n log n), still O(n^2). The extra public roots g,j,h,ell,z and fixed-power
binary-search intermediates have O(log n) bits. No classical component is claimed
smaller than family-source.md establishes, and the linear quantum-scratch bound
is not reused as a classical one. These preserve S_C=O(n^2). All statements hold
even following wrong labels or an abort; every finite n not covered by the
eventual estimates still has finite literal caps, so taking the maximum over that
finite set enlarges only outer constants.

## 6. Exact indices and comparison of guarantees

For both exponential representatives, log2 B is a fixed positive leading multiple
of F plus lower scales G,J=o(F). Therefore log2 log2 max(4,B)=(1/2)log2 n+
(1/2)log2 L+O(1), giving index 1/2. The polynomial space representatives n^2,n
have index zero. All four claims refer to ONE selected program.

The plain family's q=7/10 representatives (its two-scale instance at this base)
are T_old=2^((99/140)F+(3/4)G-(1/792)J) and Q_old=2^((7/10)F-(147/2)G+(1/2)J). Our
selected time ratio is 2^(-(1/400-1/792)J)=2^(-(49/39600)J) and source ratio
2^(-(1/2-99/400)J)=2^(-(101/400)J), both tending to zero. The leading F and G
coefficients, the two polynomial spaces and the canonical tolerance model agree
exactly. Thus the declared full vector STRICTLY improves (dominates) the plain
q=7/10 row on both exponential resources. No matching lower bound on old actual
costs, literature priority, global optimality, practical speedup or automatic
promotion is claimed. Against a sample-only endpoint without a positive J term,
this row trades more samples for less declared work and does not dominate it.
Equation (1.1) is a changed actual rule; the finite exact derivation is
(3.3)-(3.5), not an input-dependent substitution into a fixed-parameter family
theorem.

## 7. Fractional error tolerance

Malformed fraction among acquired copies. The proved guarantee requires every
copy to be an independent ideal coset state; no behavior is promised for
malformed copies.

For every N and s, with malformed fraction zero, the complete program succeeds
with unconditional probability at least 1-2^-8 and all four branchwise resource
bounds jointly. No positive corruption tolerance or impossibility of positive
tolerance is asserted. There is no new numeric objective for this fifth
expression. It does not use Q's upper bound to manufacture a fraction.
