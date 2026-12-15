# CAPPOOL-a11_10: memory-capped streaming odd-partition pool before linear-merge collimation

## 0. Theorem and notation

For every integer N >= 2 and every s in Z/NZ put n = ceil(log2 N), and let

    alpha = 11/10,   c = 23111847/20000000,   zeta = sqrt(3 alpha^2/2 + 1) - alpha   (so 2 zeta = sqrt(6 alpha^2 + 4) - 2 alpha = 1.155592347...).

The single algorithm CAPPOOL-a11_10 below receives N in binary and fresh independent copies of rho_s, and outputs the
entire s with unconditional probability at least 1 - 2^-7 > 2/3. On EVERY execution branch (every failure, discard
and abort included) it satisfies jointly

    T = O(2^(c sqrt n)),  S_C = O(2^(c sqrt n)),  S_Q = O(n^(4/3) 2^(alpha sqrt n)),  Q = O(2^(c sqrt n)).

All constants are absolute. Each of the four envelopes has growth index exactly 1/2 (Section 15). The fifth claim is
the clean-input tolerance 0 (Section 16). The explicit bounds proved in Sections 14-15 are

    T, S_C, Q <= C * 2^[(2 zeta) sqrt n + 134 n^(1/3)],     S_Q <= C * n^(4/3) * 2^(alpha sqrt n),        (0.1)

with an absolute C. Classical data (label tables, schedule, stored compiled circuit) are held in ordinary classical
memory; the only exponential quantum storage is the capped live pool of Section 9.

Notation:
- dn = floor(log2 N); N = 2^a2 M with M odd; s1 = s mod M; s2 in [0, 2^a2) with
  s = s1 + M s2 (mod N).
- omega = exp(2 pi i/N). Data basis states are |u>, u in [0,N), stored in n qubits.
- A "label" is a known nonnegative integer. log means log2 unless stated otherwise.

Main-branch parameters, computed by exact integer arithmetic for n >= 2^512 (Section 8):

    r = ceil(sqrt n),  L = ceilLog n,  a = ceil(alpha r),  z0 = min{ j >= 0 : 2j^2 + 4ja - a^2 >= 2n },  z = z0 + 16L,
    ell = m = dl = z,  kappa = ceil(log2 m) + 1.

So there are ell PARTADAPT LEVELS, a collimation tree of depth m, and leaf tables built from dl qubits. Every
PARTADAPT level collimates at most a = ceil(alpha r) key bits and is executed on chunks of at most Dcap = 2^a * 2(k+1)ell inputs,
so at most O(ell * Dcap) pool qubits are ever live. Since r >= 2^256 these satisfy ell >= 2, dl >= kappa + 1,
2^kappa >= 2m.

## 1. Provenance and what is new

This algorithm directly adapts the PCROOT-1 logical (virtual) program: PCROOT-1 is gregchristianTL's submission
bcd08da3-dd96-42d6-b542-133b67a48d05, and its complete virtual.md and odd_partition.md were republished unchanged inside
this account's submission 57743385-3a61-4e11-bc52-f94c6a57b2e8, from which the text here is taken. PCROOT-1 in turn adapts PARTROOT196 (submission 3315027c-4ec3-4352-80e5-f8f384e286f1, virtual.md: cell family,
source identities, label extraction, merges, pool concentration, integer-root schedule, full-modulus decoder and finite
caps) and ODDPOLY1322876 (submission e6fb060b-cab8-4a37-83aa-a98b50bde141, odd_partition.md: the direct polynomial
token compiler). Their mathematical content is reproduced in full in this snapshot (Sections 2-7 and 10-12 below and
odd_partition.md); no earlier verdict is a premise.

New in CAPPOOL-a11_10:

1. MEMORY CAP. PCROOT-1 runs each PARTADAPT level on its whole pool, holding C_0 ~ 2^(2z) labeled qubits at once
   and keying up to log2 C_i bits per level. Here every level keys at most a = ceil(alpha r) bits and runs on chunks of at most
   Dcap = 2^a 2(k+1) ell inputs. Chunks are produced on demand by a depth-first refill recursion (Section 9), so the
   live pool never exceeds 3(ell+1) Dcap qubits.
2. A NEW SCHEDULE (Section 8). The chunk sizes D_i, per-chunk outputs out_i, chunk counts n_i and level totals C_i
   are defined by an exact backward recurrence; Lemma 8.0 proves C_0 <= 64 q^ell C_ell. The capped bit capacity is
   sum_i min(a, 2z - i) for the pool plus 3z^2/2 for the tree; with a = ceil(alpha r), alpha = 11/10, the integer rule for z0 makes it exceed n,
   and z0 <= zeta sqrt n + 1 with 2 zeta^2 + 4 alpha zeta - alpha^2 = 2 (Lemma 8.1).
3. ORDINARY CLASSICAL MEMORY. No counted basis-qubit bank is used: label tables, schedule and the generated circuit
   are ordinary classical memory, so the exponential classical tables do not inflate S_Q.

The result is a new point of the time/quantum-memory trade-off: work 2^((2 zeta+o(1)) sqrt n) = 2^(1.155592.. sqrt n)
with only O(n^(4/3) 2^(alpha sqrt n)) qubits, alpha = 11/10. It is not a lower time index and not the cube-root goal.

## 2. Model and counting conventions

A CORE STEP is one of: a NOT/CNOT/Toffoli/H/S/S^dagger gate; a computational-basis
single-qubit measurement or reset; a Boolean operation on at most three classical bits; a
classical bit read or write. Toffoli has an exact constant-size Clifford+T decomposition.
Integers are bit strings; an L-bit addition, comparison or copy costs O(L) core steps.
Generating a gate costs O(1) core steps. Each core step additionally pays its address,
ceil(log2(Mem+2)) bit operations, where Mem <= S_C + S_Q is the number of allocated bits and
qubits. Gates on pooled qubits are classically addressed through this charge; there is no
quantum-addressed memory and no QRAM. A source acquisition costs n+1. Hence

    T <= (number of core steps) * (1 + ceil(log2(S_C+S_Q+2))) + (n+1) Q.          (2.1)

## 3. Source identities, the latent-label model and data transforms

Let chi_k = N^(-1/2) sum_u omega^(k u)|u> and phi_k(s) = (|0> + omega^(-k s)|1>)/sqrt 2.
Substituting |u> = N^(-1/2) sum_k omega^(-k u) chi_k into rho_s = (1/N) sum_x |psi_x><psi_x|,
with psi_x = (|0,x> + |1,x+s>)/sqrt 2, gives

    rho_s = (1/N) sum_(k=0)^(N-1) |phi_k(s)><phi_k(s)| (x) |chi_k><chi_k|,          (3.1)

because the cross terms k != k' carry (1/N) sum_x omega^(-(k-k')x) = 0.

Latent-label model. By (3.1) each copy is a convex mixture, with uniform weights, of the
product states phi_k(s) (x) chi_k. The whole algorithm is a linear adaptive quantum instrument
on independent copies. So the joint law of all classical outcomes equals the law obtained by
first drawing, per copy, an independent uniform latent label k and then running on
phi_k(s) (x) chi_k. All probabilities below use this model. Applying X to the control maps
phi_k(s) to, up to a global phase, the POSITIVE qubit pq_k(s) = (|0> + omega^(k s)|1>)/sqrt 2.

Two exact data transforms act on a fresh copy before label extraction. Each is a permutation
of all 2^n data encodings, extended by the identity on encodings >= N, and maps the copy
exactly to rho_s' for a known s'. The latent label of a copy is the Fourier label of its
TRANSFORMED data register.

(T1) Mult_alpha: u -> alpha u mod N, for known alpha coprime to N. Since x -> alpha x is a
bijection of Z/NZ, the copy becomes exactly rho_(alpha s). It uses n controlled modular
additions of the constants alpha 2^v mod N into a clean register, a swap, and the inverse
computation with alpha^(-1): O(n^2) core steps and O(n) scratch.

(T2) Shift_c: if the control is |1>, replace u by u - c mod N, for known c. Since |1,x+s>
becomes |1,x+(s-c)>, the copy becomes exactly rho_(s-c). This takes O(n) core steps.

Modular addition of a known constant in [0,N) is a ripple comparison with N, an addition, a
comparison and a selector. It is the identity on encodings >= N, uses O(n) Boolean gates, and
is computed cleanly: compute, swap or XOR out, uncompute.

## 4. Rational trigonometric table

For v in [0,4096) the controller computes rationals Cos[v], Sin[v] within 2^-20 of
cos(2 pi v/4096) and sin(2 pi v/4096): bound pi within 2^-90 with Machin's formula
pi = 16 atan(1/5) - 4 atan(1/239), summing 40 terms of each alternating series (tails below
2^-91); at the angle 2 v p_mid/4096 < 7, with p_mid the midpoint of the pi bounds, sum 80 Taylor
terms (remainder <= 7^81/81! < 2^-170; angle error < 2^-89; sin and cos are 1-Lipschitz); round
to denominator 2^20. This is a fixed finite computation, an absolute constant, not advice.

For x in [0,1) put tab_0(x) = Cos[floor(4096x)], tab_1(x) = Sin[floor(4096x)], and let
cs_0(x) = cos(2 pi x), cs_1(x) = sin(2 pi x). Since cs is 2pi-Lipschitz,

    |tab_beta(x) - cs_beta(x)| <= 2 pi/4096 + 2^-20 < 1/625.                        (4.1)

## 5. Label extraction LE

Input: a data register holding chi_k for latent k, beside arbitrary spectators. Let Qcap be the
source cap of Section 13. Parameters: J_e = n + 4, h_e = ceil(log2(Qcap (n+5))) + 12,
F = 2^21 h_e.

Translation Tr_c: u -> u + c mod N satisfies Tr_c chi_k = omega^(-k c) chi_k. A TEST AT LEVEL j
prepares an ancilla in |+>, applies Tr_((N - 2^j) mod N) controlled by it, so that the |1> branch
gets eigenvalue omega^(k 2^j), and measures the ancilla in X (H then Z) or Y (S^dagger, H, then Z).
The +-1 outcome has mean cos(2 pi 2^j k/N) or sin(2 pi 2^j k/N). Conditioned on k, chi_k and every
spectator are unchanged and outcomes are independent. Each test costs O(n) core steps.

For each j = 0..J_e take F tests per basis, giving empirical means x_j and y_j.

Decoding a level. Pick the least dr in [0,64) maximizing x_j Cos[64 dr] + y_j Sin[64 dr]. If both
means are within 1/1024 of their expectations, each computed dot product differs from
cos(2 pi (2^j k/N - dr/64)) by at most 2/1024 + 2^-19 < 1/256. The nearest direction has true dot
>= cos(pi/64) >= 511/512. Any direction at circular distance >= 1/16 has dot <= cos(pi/8) <= 31/32.
The gap 15/512 exceeds 2/256, so alpha_j = dr/64 is within circular distance 1/16 of 2^j k/N.

Unwrapping. Set g_(J_e) = alpha_(J_e). For j = J_e - 1 down to 0, let g_j be whichever of g_(j+1)/2
and (g_(j+1)+1)/2 (mod 1) is circularly closer to alpha_j (ties: the first). If g_(j+1) is within
e < 1/16 of 2^(j+1) k/N, the correct preimage is within e/2 of 2^j k/N, hence within
1/16 + e/2 < 3/32 of alpha_j, while the other is more than 13/32 from alpha_j. So the choice is
correct and the error halves. Finally g_0 is within 2^-(n+8) < 1/(2N) of k/N, and LE outputs
floor(N g_0 + 1/2) mod N = k. On any input LE returns a value in [0,N) after its fixed number of
tests, and then resets the data register. It uses no Fourier transform, no lookup, and no rotation
other than H and S.

Concentration. For F independent +-1 variables the centered log-moment generating function has
second derivative at most 1 and vanishes with its first derivative at 0. Hence
Pr(|mean - E mean| > delta) <= 2 exp(-F delta^2/2). With delta = 1/1024 and F = 2^21 h_e this is
2 exp(-h_e). So LE errs with probability at most 4(n+5) e^(-h_e), uniformly in k and in the adaptive
schedule. Over at most Qcap calls, the probability that ANY call returns a wrong label is at most

    4 (n+5) Qcap 2^(-h_e) <= 2^-10.                                                (5.1)

Cost per call: 2(J_e+1)F tests, O(n^2 h_e) core steps. Since log2 Qcap = O(sqrt n) (Section 14),
this is O(n^(5/2)) core steps per call, with O(n) quantum scratch and O(n) classical bits.

Probability-onlyidealruns. First replace everyLEoutputby its latent
label;coupling5.1 costsatmost2^-10. Thenremoveonlythe internal
identitytrialcaps ofPARTADAPT (7.2);its rejectionterminates almostsurely
and couplingto the cappedlabelidealrun costsatmost2^-128 overthe
entirealgorithm. Keep every supplier,pool,tree andacquisitioncap.
All following probabilitylemmas refer to this analysisidealrun unless
stated otherwise. Every resourcebound concerns the ACTUALfinitecap
program,also onbadLE/identity-abort branches. No unboundedideal
resource or conditioning on favorablecap outcomes is used.

## 6. Phase vectors and the linear merge

A PHASE VECTOR of length 2^lam is a lam-qubit index register with a classical label table
lab[0..2^lam). In the ideal run its state is 2^(-lam/2) sum_x exp(2 pi i lab[x] th) |x>, up to a
global phase, for a fixed real th. Labels are nonnegative integers. The vector is COLLIMATED TO p
if all lab[x] are congruent modulo 2^p. Labels are stored in full, in fixed fields of 3n bits, which
suffices by Section 9 (label bound).

### 6.1 Lookups

LOOKUP(tab), for a classical table of E rows with w-bit entries, XORs tab[x] into a clean w-bit
register, controlled by a lam-qubit index x. For each row x0 it computes the flag [x = x0] with a
Toffoli chain on O(lam) scratch, applies CNOTs from the flag to the output bits where tab[x0] has a
1, and uncomputes the chain. Indices outside [0,E) give output 0. The circuit is its own inverse,
has O(E (lam + w)) gates and O(lam + w) qubits, and is generated by reading each table bit once.

### 6.2 MERGE(X1, X2; p, b, lam'), for b >= 0

Precondition: X1 and X2 are phase vectors from disjoint sets of qubits, both of length 2^lam,
collimated to p, with index registers x, y and tables al, be. Let cA = al[0] mod 2^p,
cB = be[0] mod 2^p, car = floor((cA + cB)/2^p), aa[x] = floor(al[x]/2^p) mod 2^b and
bb[y] = floor(be[y]/2^p) mod 2^b. Then bits p..p+b-1 of al[x] + be[y] equal (aa[x] + bb[y] + car)
mod 2^b. (If b = 0 the residue registers below are empty and e = 0.)

1. LOOKUP aa into a fresh b-bit register Ru and bb into Rv. Add Ru + Rv + car (mod 2^b) cleanly into
   a fresh Rz, and clear Ru and Rv by repeating both lookups. Measure Rz, obtaining e, and reset Rz.
2. Classical. Let S_e = {(x,y) : aa[x] + bb[y] + car = e mod 2^b} and sz = |S_e|. Merge-sort the
   indices y by key (bb[y], y) into order[]; pos[y] is the position of y. For each x the partners y
   form one contiguous run of order[], the class (e - car - aa[x]) mod 2^b; find its start lo[x] and
   length cnt[x] by binary search. Put off[x] = sum_(x' < x) cnt[x'] and
   rank(x,y) = off[x] + pos[y] - lo[x], a bijection from S_e onto [0, sz). If sz < 2^lam', declare FAIL.
3. Let R have 2 lam + 1 bits. LOOKUP pos into Rp and Dx[x] = (off[x] - lo[x]) mod 2^(2lam+1) into Rd.
   Add Rp + Rd (mod 2^(2lam+1)) cleanly into a fresh R, and clear Rp and Rd by repeating the lookups.
   On S_e, R = rank(x,y).
4. Measure bl = floor(R / 2^lam'). If (bl+1) 2^lam' > sz, declare FAIL.
5. Classical. For v in [0, 2^lam'), find the unique (x_v, y_v) with rank bl 2^lam' + v, in one scan
   over x with running offsets. Apply LOOKUP v -> (x_v, y_v) on the low lam' bits of R, XORing into the
   registers x and y, which become |0>. Reset the high bits of R from their known value bl.
6. Output the low lam' bits of R as the index register, with table lab[v] = al[x_v] + be[y_v].

On FAIL, both inputs are reset and released and never reused.

Correctness (ideal run). Before step 1 the state is X1 (x) X2: equal magnitudes over all pairs (x,y),
with phases 2 pi (al[x] + be[y]) th. Steps 1 and 3 compute functions of (x,y) into clean registers and
measure them. So after step 4 the state is the equal-magnitude superposition over the 2^lam' pairs of
block bl, with their original phases. Step 5 maps (x_v, y_v) to v bijectively. The output is a phase
vector with table lab, and every label is congruent to cA + cB + 2^p ((e - car) mod 2^b) modulo
2^(p+b), so it is collimated to p+b.

Lemma 6.1 (distribution-free failure). For ANY input tables collimated to p, the measurement law in
steps 1 and 4 depends only on aa, bb and car (label bits below p+b), and Pr[FAIL] <= 2^(b + lam' - 2 lam).

Proof. Each measurement is a computational-basis measurement of a function of (x,y) on an
equal-magnitude superposition, so its outcome probabilities are ratios of counts, independent of the
phases. Outcome e has probability sz_e / 2^(2lam). Given e, the measured rank is uniform on [0, sz_e).
So FAIL has conditional probability rem_e / sz_e with rem_e = sz_e mod 2^lam' (this also covers
sz_e < 2^lam'). Hence Pr[FAIL] = sum_e rem_e / 2^(2lam) <= 2^b (2^lam' - 1) / 2^(2lam). QED.

Cost. Write L = 2^lam, L' = 2^lam'. With lam, b = O(sqrt n): nine lookup passes of O(L + L') rows with
O(sqrt n)-bit fields; O(L lam) comparisons of O(sqrt n)-bit keys; O(L) binary searches; O(L') additions
of 3n-bit labels. In total O(n (L + L')) core steps. Quantum scratch is O(sqrt n) beyond the index
registers. Classical scratch is O((L + L') n) bits.

## 7. PARTADAPT: uniform growing odd-partition instrument

For the main branch n>=2^512,let t be the least integer with t^3>=n,
and k the leastoddinteger>=t. Compute t byintegerbinarysearch,then
h=(k-1)/2,w=1/[h(h+1)]. Thusk>=n^(1/3),k<=2n^(1/3),k>=3.
No realroot/logoracle is aninstruction. Allmacroparametersarepublic.
A labeledqubit hastable(t0,t1),Del=t1-t0. Conditionalonlatentlabels
andpastoutcomes,the pool consists of its recorded equatorialphase
qubits inproductwithallother source/pool/reference registers,by3/5.
One macro takesk qubits with equalkeysDel mod2^(p+c),collimatedtop.

### 7.1. Complete uniform cell family,poststates and rate

A-cell:chooseoneunorderedoddpair,leaveotherk-2coordinatesfree,weightw.
Forj=0,...,h-1,J_j-cell:partitionallkcoordinates intoj unorderedoddpairs
andoneall-equalremaindergroupofsizek-2j. Itspercellweightandcountare
 w_j=(1-w*j*(k-j))*(k-2j)!/(k-j)!,
 N_j=k!/(2^j*j!*(k-2j)!).
CanonicalenumerationlistsA,J0,...,J_(h-1),thenlexicographicsortedpairlists;
the remainderis theircomplement. Thisnames eachcellonce. The formulas
are uniformfiniteinteger/rationalalgorithms givenpublick,notadvice.
Computefactorialproducts/rationalreductionsserially;donotstorethe
entirecellfamily or its truth-table history.

LetPi_cell projectontothecomputationalcell. IfxhasminorityHammingweight
t<=h,thereare t(k-t)containingAcells. A J_jcontainsxonlyifj=t orj=k-t;
forj<h onlyj=t<hispossible. Thereare (k-t)!/(k-2t)! suchJ_tcells:
matchthe tminoritybits todistinctmajoritybits,leavingequalbits.
For t<h,totalweightis
 w*t*(k-t)+[(k-t)!/(k-2t)!]*w_t=1.
At t=h,Jcellsareabsentandw*h(h+1)=1. Allweightsarenonnegative.
Therefore sum_cell w_cell Pi_cell=I onEVERYoneofthe2^k basisinputs
andalljointstates. The normalizedKrausoperatorsaresqrt(w_cell)Pi_cell.
This is an all-kidentity,not a finite LP/empiricaloptimalityclaim.

On productequatorialinputs,a cellwithLindependentbinarycomponents
hasprobabilityw_cell*2^(L-k),independentofphases,labels,secret,past.
Thus the typeprobabilitiesare
 P_A=choose(k,2)*w/2=k/(k+1),
 P_j=N_j*w_j*2^(j+1-k)=2^(1-k)*choose(k,j)*(1-w*j*(k-j)).
They sumto1 bycompleteness. This is the sameconditionaltypelaw at
EVERYreachedmacro,evenwhenlaterkeysdependonallpreviousoutcomes.

EveryconstrainedgroupGbecomesonephasequbit. Its canonicalpatternb
has smalleroddpairindex0/larger1,orall0foranequalgroup. Outputtable:
 (sum_(i inG)t_(b_i)^i,sum_(i inG)t_(1-b_i)^i).
Choose smallestwirev;CNOTv->i for everyotheri,thenXtoiifb_i xor b_v=1;
finallyXvifb_v=1. Everyothergroupwire becomeszero,andvindexalpha
selectsb xoralpha. This holds onEVERYstate supportedonthecell,
includingarbitraryreferences. Onproductphaseinputs,disjointconstraints
factor the projectionintoallgroupoutputs andunchangedfreeinputs,
inproductwith eachotheranduntouchedreferences. Nothingiscloned.

EachoddpairisGOOD:equalkeys makeDel_a-Del_b divisibleby2^(p+c).
The all-equalgroupRECYCLES atoldp,withdifferenceitsinputDelsum.
A givesoneGOOD andk-2unchanged inputs;J_j givesjGOOD andoneRECYCLED.
GOODleavesLIVE. NetLIVEcostCis2onA andk-1onJ_j;GOODcountGis1onA,
j onJ_j. Compute p=E G=P_A+sum_j jP_j,mu=E C andq=mu/p bythe
exactfiniteformulasBEFORE computing sourceC_i. These are input-dependent
rationals,notfixedconstants or a logoracle. G isnotBernoulli,andmay
dependonitsownC. Uniformlyforourpublick,
 2<q<=2+7/sqrt(k),mu=(3k-1)/(k+1),p>=k/(k+1)>=3/4. (7.1)

Here is a proof ofthe uniformratebound. LetX~Bin(k,1/2),B=|X-k/2|,
T=min(X,k-X). The displayedP_j equalsPr[T=j]*(4B²-1)/(k²-1).
The j=h termis0,soitcanbe included. Independent centeredfairbits give
 E B²=k/4,E B4=(3k²-2k)/16:
expandthefourthpower,retainingthe kfourthpowers and6choose(k,2)
pairedsecondpowers;allodd/crosssingleterms vanish. Therefore
 sumP_j=1/(k+1),mu=(3k-1)/(k+1),
 p=3k/[2(k+1)]-E[4B³-B]/(k²-1),
 mu-2p=[2E(4B³-B)-(k-1)]/(k²-1).
Thisispositive:everyJoutcomehascostk-1>=2j+2 andtotalJmasspositive.
ByCauchy,E B³<=sqrt(E B² E B4)<=sqrt(3k³)/8. Hence
 0<mu-2p<=8E B³/(k²-1)<=sqrt3*k^(3/2)/(k²-1).
Usep>=3/4 andk²/(k²-1)<=9/8 toobtainq-2<7/sqrtk,proving7.1.
Asln(1+x)<=x and2ln2>1,log2q-1<=q-2. For n>=2^512,k>=n^(1/3),
 1<log2q<=1+7n^(-1/6)<1+10^-8,                  (7.2)
since 7*10^8 < 2^(512/6). These inequalitiesare analyticproofs;the controller
computesonlyexactinteger/rationalq,notrealmoments/logarithms.

Alloutputentriesaresums onDISJOINTleafsets. alpha->b xoralpha is
injectiveonitsgroup;differentcomponentsusedisjointgroups,andfree
inputskeepstate,tableandwireID. The product,disjointincidence and
fullpositive3n-bitlabelinvariants thuspersist for everypublick.

### 7.2. Direct polynomial token compiler, fully counted

Use exactly the token encodings, rank/unrank functions f and hfun, bounded
Boolean program, clean reversible conversion and identity retries in
odd_partition.md Sections 7.2-7.5. That file reproduces the full weighted-cell
and arbitrary-reference channel proof. A token is named by its cell matching
and copy ordinal, independently of the basis input; no exponential family or
truth table is enumerated. Conditional on nonidentity, this realizes precisely
the weights and group outputs in 7.1. Thus all subsequent probability arguments
use the same normalized instrument, despite a different token numbering.

Here k is the least odd integer >=ceil(n^(1/3)), b_k=ceilLogk,
F=W=8k^2(b_k+1), and T0=2^128(k+1)^64(b_k+1)^64.
At n>=2^512, odd_partition.md proves F<=n and T0<=n^32. Each trial has at most
T0 exact Clifford+T gates and T0 private wires, with clean scratch after every
rank-function evaluation. One reusable private workspace serves all macros.
A stored generated circuit and its generation use O(T0^2)=O(n^64) ordinary
classical bits and work; they are counted in S_C and T, not free advice.
The circuit is compiled once, before the first source request. Its gate list
is reused on the selected logical macro wires; actual wire-identity
substitution is charged per gate. Polynomial setup, factorials, gcd, ranks,
gate descriptions and all coherent history are included. Label updates cost
O(kn^2), covered by the same budget.

The parameter pass for k,D,q,F and the schedule of Section 8 uses exact
rational/integer arithmetic on O(n)-bit words. Compute each factorial,
weight or contribution serially and discard it after updating the lcm or
rational sum. All reduced denominators divide a product of factorials,
h(h+1) and 2^k; their bit lengths are O(k^2 log k)<=O(n).

Each macro tries at most Ltry=Y+ceilLogn+64 trials and ABORTs its batch if all
are identity. In the probability-only reference remove just these caps.
Identity has probability R/M<1/4 independently of the full input/reference
and leaves it unchanged. At level i the chunks processed in one batch have
total size at most C_i (Section 9), so at most C_i macro starts occur per
level, sum C_i<=2C0, and there are at most n batches. The chance of any
identity-cap mismatch is at most 2nC0*4^(-Ltry)<=2^-128. No trial acquires
source copies. Every actual branch obeys the finite trial and circuit limits
even on incorrect labels or nonproduct inputs. No expected runtime is used as
a worst-case bound.

### 7.3. Uniform PARTLEVEL and random-stopped yield

PARTLEVEL(pool,Cin,p,c),E=2^c:repeatEXACTLY(k+1)(Y+1)/2rounds. SortLIVE
byDel mod2^(p+c),tiesbyoriginallogicalorder;cut eachkeyrunintoconsecutive
k-tuples,leaving<=k-1inputsperkey. Applycappedmacroingrouporder;ABORT
stopsbatch. AppendGOODpivots toOUTPUTinincreasingpivotorder;append
RECYCLEDpivots tonextLIVEthenfreeunchangedinputs byoriginalorder.
Ungroupedinputs stayLIVE. Finallyreset/releaseLIVE. OUTPUTiscollimated
top+c,LIVEoldp;controllerreadsonlylowkeys/outcomes,notroot/highbits.

AroundwithLliveinputsandu<=(k-1)Eleftovers returns<=k-2LIVEpergroup:
 Lnew<=((k-2)L+2u)/k<=((k-2)L+2(k-1)E)/k.
HenceL_j-(k-1)E<=(1-2/k)^j(Cin-(k-1)E).
Since(1-2/k)^((k+1)/2)<=exp(-(k+1)/k)<1/2 andCin<=2^Y,
fixedroundsand integralitygiveLend<=(k-1)E. TotalLIVEvisits are
 <=kCin/2+(k-1)roundsE.

In theprobability-onlyanalysisidealrun5,reached(G,C)pairs have the same
conditionaljointlaw7.1givenALLpastandalllabels. Extendafterstoppingby
independentphantomtypes forproofonly;chainrulegivesthei.i.d.sequence.
Noactualphantomdraws/workoccur. For actualmacrocountA,
 sum_(i<=A)C_i=Cin-Lend.
WithE<=Cin/[2(k+1)ell],ell>=2,
 A>=(Cin-(k-1)E)/(k-1)>=Cin/[2(k+1)],A<=Cin/2.

Puteta=1/(64ell). HoeffdingforG in[0,(k-3)/2]andC in[2,k-1]gives
lowerG/upperCdeviationatmostexp[-2eta²z/(k-3)²]each(theGboundisstronger).
UnionoverALLprefixesceil(Cin/[2(k+1)])<=z<=Cin/2 givesfailure
 <=2Cin exp[-Cin/(64²(k-3)²(k+1)ell²)]
 <=2Cin exp[-Cin/(2^13k³ell²)].
Thiscoversthe randomAwithoutconditioningonit. Outsideit,
 S>=(p-eta)A>=[(p-eta)/(mu+eta)]*(Cin-(k-1)E).
Since1/p+1/mu<2,theratiois>=(p/mu)(1-2eta). Relativeproductloss
is<=2eta+(k-1)/[2(k+1)ell]<17/(32ell)<1/ell. Therefore
 S>=(ell-1)Cin/(qell).                              (7.5)
GisnotBernoulli,norisitassumedindependentofC orlaterkeys.

Atallmainlengths8,k<=2n^(1/3),ell²<=n,sodenominator2^13k³ell²<=2^16n².
AlsoCin>=2^m,ln(2Cin)<=3r,andm>=20+4log2n by8. Thus
ln(2Cin)<=3Cin/(2^18n²),andtheprecedingfailureisatmost
 exp[-Cin/(2^18n²)].                               (7.6)
Indeed2^m>=2^20n³alreadygivesRHS>=12n>=3r. Thisuniformall-label
certificateincludesallgrowing-kconstants,not finitecaseextrapolation.

Cost. Y+1<=6ell implies at most 3(k+1)ell rounds. The total LIVE visits
are less than 2(k+1)C_i. Sorting uses O(L*n*log C_i) elementary operations per
round; log C_i=O(sqrt n), k<=2n^(1/3). A macro has at most Ltry=O(sqrt n)
trials, each with at most T0<=n^32 gates and O(kn^2) label-update work.
Streaming descriptions and substituting O(n)-bit logical wire identities are
also charged. O(n^40 C_i) addressed work per level is a conservative bound.
The once-only O(n^64) compiler setup is charged separately. No 2^(16F)
truth-table factor is executed or hidden in an outside constant.

## 8. Capped schedule, capacities and explicit subleading bound

At n >= 2^512 put L = ceilLog n, r = ceil(sqrt n) (integer square root, by binary search), a = ceil(alpha r) with alpha = 11/10, and

    z0 = min{ j >= 0 : 2j^2 + 4ja - a^2 >= 2n },   z = z0 + 16L,   ell = m = dl = z,   kappa = ceilLog z + 1.

z0 is found by integer binary search over [0, r] (j = r qualifies because 5r^2 >= 2n). Compute k, D, q, F by 7, and

    K = 8192(2r + L + 30),   C_ell = 4096 n K 2^z z,   Dcap = 2^a * 2(k+1) ell,   rho = q ell/(ell-1).

Backwards, for i = ell-1, ..., 0 compute with exact integer/rational arithmetic

    D_i = min(Dcap, ceil(rho C_(i+1))),   out_i = floor(D_i/rho),   n_i = ceil(C_(i+1)/out_i),   C_i = n_i D_i,   (8.0)

then Y = ceilLog C_0, Ltry = Y + L + 64, u = max(Y, 2z) + 2, U = 2^u. Level i is CAPPED if D_i = Dcap < ceil(rho C_(i+1)).
The schedule is O(z) words of O(n) bits; its computation is polynomial and charged. No real-root or logarithm oracle
is an instruction; zeta below is used only in the analysis.

Size bounds (8.4). Put zeta = sqrt(3 alpha^2/2 + 1) - alpha, so 2 zeta^2 + 4 alpha zeta - alpha^2 = 2; numerically
zeta = 0.577796... < 0.578 and 4 zeta - 2 alpha >= 0.111 (alpha = 11/10 lies in [13/20, 11/10]). Write f_a(j) = 2j^2 + 4ja - a^2,
which is increasing in j >= 0.
(i) z0 <= zeta sqrt n + 1. Let j0 = ceil(zeta sqrt n) and b = alpha sqrt n. Since sqrt n <= r < sqrt n + 1, b <= a < b + 3, and
f_a(j0) - f_b(j0) = (a - b)(4 j0 - a - b) >= 0, because 4 j0 >= 4 zeta sqrt n >= (2 alpha + 0.111) sqrt n > a + b. And
f_b(j0) >= f_b(zeta sqrt n) = (2 zeta^2 + 4 alpha zeta - alpha^2) n = 2n. So j0 qualifies; also j = r qualifies, so the search range [0, r] suffices.
(ii) z0 >= r/2. For 0 <= j < r/2, f_a(j) < r^2/2 + 2ar - a^2 <= r^2/2 + r^2 = 3r^2/2 <= (3/2)(n + 2 sqrt n + 1) < 2n.
(iii) (needed because alpha > 1) z0 >= zeta sqrt n - 2. For 0 <= j <= zeta sqrt n - 2, f_a(j) - f_b(j) = (a - b)(4j - a - b) <= 12j
(as 0 <= a - b < 3), and f_b is increasing with f_b(x - 2) = f_b(x) - 8x - 8b + 8, so f_b(j) <= 2n - 8 zeta sqrt n - 8 alpha sqrt n + 8.
Hence f_a(j) <= 2n + 4 zeta sqrt n - 8 alpha sqrt n + 8 < 2n. Consequently 2z >= 2 zeta sqrt n - 4 + 32L >= (alpha + 0.055) sqrt n - 4 + 32L >= a + 32L,
since 2 zeta - alpha >= 0.055 and a < alpha sqrt n + 3.
Since r >= 2^256 we have (2/3 - 0.578) r >= 2 + 16L and (11/10 - 0.578) r >= 2 + 16L, hence

    r/2 <= z <= zeta sqrt n + 1 + 16L <= 2r/3 <= r - 1 < sqrt n,   z^2 < n,   z <= a - 1,   a + 32L <= 2z.      (8.4)

(z <= 0.578 r + 1 + 16L <= alpha r - 1 <= a - 1 since a = ceil(alpha r) >= alpha r; a <= 2z by (iii).)

Lemma 8.0 (schedule). Uniformly at all main lengths:
(a) 2^m <= D_i <= Dcap and out_i >= D_i/rho - 1 >= 1; on an uncapped level n_i = 1 and C_i = D_i <= rho C_(i+1) + 1.
(b) C_i >= rho C_(i+1); hence C_i >= rho^(ell-i) C_ell >= q^(ell-i) 2^m and sum_i C_i <= 2 C_0.         (8.1)
(c) C_0 <= 64 q^ell C_ell.                                                                          (8.2)
Proof. Here 2 < q < 3 by 7.1 and 1 < ell/(ell-1) <= 2, so 2 < rho < 6. C_ell >= 2^m. (a) By (8.4), Dcap >= 2^a >= 2^z = 2^m;
inductively C_(i+1) >= C_ell >= 2^m, so D_i >= 2^m and out_i >= 2^m/6 - 1 >= 1. If the level is uncapped,
D_i = ceil(rho C_(i+1)) >= rho C_(i+1), so out_i >= C_(i+1) (an integer) and n_i = 1. (b) n_i >= C_(i+1)/out_i and
out_i <= D_i/rho give C_i >= rho C_(i+1); iterate and use rho > q > 2, so sum_i C_i <= C_0/(1 - 1/rho) <= 2 C_0.
(c) On a capped level Dcap < rho C_(i+1) and out_i >= (Dcap/rho)(1 - rho/Dcap), so
C_i <= (C_(i+1)/out_i + 1) Dcap <= rho C_(i+1)(1 + 2 rho/Dcap) + Dcap <= rho_+ C_(i+1) + Dcap, with rho_+ = rho(1 + 2^(4-m)).
Because C_(i+1) is decreasing in i, capped levels form a prefix {0, ..., i*}. For i < i*, C_(i+1) >= rho^(i*-i-1) C_(i*) and
C_(i*) = n_(i*) Dcap >= Dcap, so Dcap <= 2^-(i*-i-1) C_(i+1). At i = i*, Dcap < rho C_(i*+1). On uncapped levels the
additive term is 1 <= 2^-m C_(i+1). Hence C_i <= rho_+ C_(i+1)(1 + e_i) with e_i <= 2^-(i*-i) for i < i*, e_(i*) <= 1, and
e_i <= 2^-m otherwise. The product of the (1 + e_i) is at most 2 exp(1 + ell 2^-m) < 6. Also
rho_+^ell <= rho^ell exp(ell 2^(4-m)) <= 2 rho^ell and rho^ell = q^ell (ell/(ell-1))^ell <= 4 q^ell. So C_0 <= 48 q^ell C_ell. QED.

Writing l = log2 r and c_n = log2 q for analysis only, (8.2) gives

    log2 C0 <= (c_n + 1) z + 4l + 33.                                                               (8.3)

The constants include 6 + 12 + 13 + log2(3) < 33, since K <= 3*2^13 r, n <= r^2 and z <= r.
The uniform rate in 7 gives 1 < c_n <= 1 + 7n^(-1/6) < 9/8. By (8.3) and (8.4), log2 C0 < 17r/12 + 4l + 33 < 2r - 1.
Consequently

    Y <= 2r, Ltry <= 4r, Y + 1 <= 6z, dl >= kappa + 1, 2^kappa >= 2m.                                (8.5)

Moreover m >= r/2 gives m >= 20 + 4log2 n and m >= 20 + 8log2 r + 4, so

    2^m >= 2^20 n^4,  2^m >= 2(k+1)ell.                                                             (8.6)

These prove every round, trial, growth and nonnegative-window condition.

Explicit exponent. Put t = log2 n >= 512, so L <= t + 1. By (8.4)(i), 2z <= 2 zeta sqrt n + 32t + 34. By (8.3),

    u <= 2z + 7z n^(-1/6) + 4 log2 r + 36 <= (2 zeta) sqrt n + 64 n^(1/3).                     (8.8)

Indeed 7z n^(-1/6) <= 7(0.578 sqrt n + 16t + 18) n^(-1/6) <= 5 n^(1/3) + 1, 4 log2 r <= 2t + 4, and the remaining
34t + 75 is less than 59 n^(1/3) at t >= 512, with increasing margin.

Pool slot i: pbmax_i is the largest integer b >= 0 with 2^b * 2(k+1)ell <= D_i. On a capped level D_i = Dcap and so
pbmax_i = a. On an uncapped level D_i = C_i >= q^(ell-i) 2^m >= 2^(ell-i+m) by (8.1), and maximality gives
2^(pbmax_i + 1) 2(k+1) ell > D_i, so pbmax_i > (ell - i) + m - lam with lam = log2[4(k+1)ell]. In both cases

    pbmax_i >= min(a, 2z - i - lam).                                                                 (8.9)

Tree: lam_i = dl + i for 0 <= i <= m-1, lam_m = 1; tbmax_i = dl + i - kappa - 1 for 0 <= i <= m-2,
tbmax_(m-1) = 2(dl + m - 1) - kappa - 1. For every b_i <= tbmax_i,

    b_i + lam_(i+1) - 2 lam_i <= -kappa.                                                             (8.7)

The tree windows are nonnegative by dl >= kappa + 1.

Lemma 8.1. Total pool/tree bit capacity is at least n + 2r at ALL main lengths.
Proof. By (8.9), the pool sum is at least sum_(i=0)^(z-1) min(a, 2z - i) - z lam. Since z <= a - 1 and a <= 2z (8.4), the
terms with i <= 2z - a equal a, and the remaining ones are 2z - i = a-1, ..., z+1. So

    sum_(i<z) min(a, 2z - i) = (2z - a + 1)a + [(a-1)a - z(z+1)]/2 = 2za - a^2/2 - z^2/2 + (a - z)/2 >= 2za - a^2/2 - z^2/2.

The exact tree sum is m dl + m^2/2 + dl + m/2 - 1 - m(kappa + 1) >= 3z^2/2 - z(kappa + 1). Hence the capacity is at least
f_a(z)/2 - z(lam + kappa + 1). Now f_a(z0 + 16L) - f_a(z0) >= 4 * 16L * a, so f_a(z)/2 >= n + 32 L a >= n + 20 L r (a >= alpha r >= 0.65 r). Since
k <= 2 r^(2/3), lam < (5/3) l + 4 and kappa + 1 <= l + 3, so the loss is at most r(3l + 20) <= r(1.5L + 23), using z <= r and
l <= L/2 + 1. The net capacity is at least n + r(18.5L - 23) >= n + 2r. QED.

Given B with 1 <= B <= n, allocate exactly B bits greedily: first pb_0, ..., pb_(ell-1) with pb_i = min(pbmax_i, bits remaining),
then tb_(m-1), ..., tb_0 likewise. Lemma 8.1 exhausts B. Put pp_0 = 0, pp_(i+1) = pp_i + pb_i; tp_0 = pp_ell,
tp_(i+1) = tp_i + tb_i, so tp_m = B. Every key/residue/rank partition reads only positions below B, as required for 10.

## 9. BATCH(supplier, B)

Input: a supplier of LEAF QUBITS: positive qubits with phase exp(2 pi i k th) for a fixed real th and a known label k,
where in the ideal run the labels are independent and uniform on [0, 2^(B+1)). The supplier delivers one leaf qubit per
request and may ABORT (Sections 11, 12). Output: K measured-ready roots, or ABORT. A leaf qubit is a labeled qubit with
table (0, k).

1. CAPPED STREAMING POOL. Keep FIFO buffers BUF_1, ..., BUF_ell of labeled qubits (BUF_i holds level-i qubits, collimated to
   pp_i) and a counter fin of final-level qubits delivered, initially empty/zero.
   REFILL(i), for 1 <= i <= ell: obtain a level-(i-1) CHUNK X of exactly D_(i-1) qubits: if i = 1, make D_0 supplier
   requests; otherwise, while |BUF_(i-1)| < D_(i-1) call REFILL(i-1), then remove the first D_(i-1) qubits of BUF_(i-1).
   Run PARTLEVEL(X, D_(i-1), pp_(i-1), pb_(i-1)) of 7.3 with the public k and (k+1)(Y+1)/2 rounds. If fewer than out_(i-1)
   GOOD qubits result, ABORT; otherwise append the first out_(i-1) GOOD qubits, in pivot order, to BUF_i and measure/release
   the rest.
   FINAL(): if fin = C_ell, ABORT (pool exhausted). Otherwise, while BUF_ell is empty call REFILL(ell); pop the first qubit of
   BUF_ell and increment fin.
   Every output of a level-(i-1) chunk is collimated to pp_i, and 2^(pb_(i-1)) <= D_(i-1)/[2(k+1)ell] by 8, which is the
   hypothesis of 7.3 with Cin = D_(i-1). The finite identity trial cap Ltry is exactly 7.2.
2. TREE. VEC(0) = LEAF: take dl qubits by dl calls of FINAL(). Their qubits form the index register, bit j = qubit j. With
   tables (t0_j, t1_j), build lab[0] = sum_j t0_j and lab[x + 2^j] = lab[x] + t1_j - t0_j for x < 2^j. The table has length
   2^dl, is exactly the tensor product state in the ideal run, and is collimated to tp_0 = pp_ell because every difference is
   0 mod 2^(tp_0).
   VEC(i), i >= 1: repeat X1 = VEC(i-1), X2 = VEC(i-1), out = MERGE(X1, X2; tp_(i-1), tb_(i-1), lam_i), until out != FAIL;
   return out. A root is VEC(m), evaluated depth-first. Run it K times. Finally release all buffers.

Deterministic counts. Each REFILL(i) appends exactly out_(i-1) qubits to BUF_i. For i < ell, REFILL(i) is called (inside
REFILL(i+1)) only while |BUF_i| < D_i, and every removal from BUF_i takes exactly D_i qubits; REFILL(ell) is called only while
BUF_ell is empty. Suppose R removals (resp. pops) from BUF_i occur in total and REFILL(i) is called c times. At the moment of the
last call, the amount appended before it was less than the amount removed afterwards plus D_i (resp. 1), hence less than
R D_i (resp. R); so (c - 1) out_(i-1) < R D_i and c <= ceil(R D_i/out_(i-1)). Inductively from the top: fin <= C_ell pops, so at
most ceil(C_ell/out_(ell-1)) = n_(ell-1) level-(ell-1) chunks; if level i has at most n_i chunks, then R <= n_i removals of D_i
from BUF_i, so level i-1 has at most ceil(n_i D_i/out_(i-1)) = ceil(C_i/out_(i-1)) = n_(i-1) chunks. Hence each batch makes at most
n_0 D_0 = C_0 supplier requests, the level-i chunks have total input size at most C_i, and at most sum_i n_i <= 2C_0/2^m chunks
are processed, on EVERY branch and for all labels and outcomes.

Live pool. BUF_i (i < ell) never exceeds D_i + out_(i-1) - 1 qubits, BUF_ell never exceeds out_(ell-1), and only one chunk
is inside PARTLEVEL at any time, because REFILL(i) extracts its chunk only after all of its recursive calls return. Since
D_i, out_i <= Dcap (8.0) the live pool, including the active chunk, holds at most 3(ell+1) Dcap qubits.

Root. VEC(m) is a two-entry table with lab[0] = lab[1] mod 2^B, so its ideal state is, up to global phase,

    (|0> + exp(2 pi i 2^B W th)|1>)/sqrt 2,   W = (lab[1] - lab[0])/2^B, a known integer.     (9.1)

Label bound. Each leaf qubit enters a table entry at most once and all pool qubits are distinct, so every label in the batch
is a sum of at most C_0 leaf labels below 2^(B+1). Thus every label is below 2^(Y+n+1), which fits in 3n bits by Y <= n, and

    |W| <= 2 C_0 <= 2^(Y+1).                                                        (9.2)

Lemma 9.1 (no pool exhaustion). In the ideal run, the tree requests more than C_ell final qubits before K roots finish with
probability at most 2^-10/n, conditionally on all pool contents and outcomes.

Proof. Extend the final-qubit supply by phantom qubits with Del 0 for analysis only. Let A_i be a uniform upper bound on the
expected number of FINAL() calls made by VEC(i), given anything delivered so far and the past. A0 = dl. Each reached parent
attempt makes 2 child calls with conditional expected cost <= 2A_i. Parent MERGE fails with conditional probability
<= delta = 2^-kappa, uniformly over its inputs (Lemma 6.1 and 8.7). Hence Pr[attempt j reached] <= delta^(j-1), and the
conditional cost tower sums to A_(i+1) <= 2A_i/(1-delta). This does NOT condition on the same attempt's success or assume
its cost independent of success. With tt = 1/(1-delta), A_m <= (2tt)^m dl. Since 2^kappa >= 2m, tt^m <= exp(m/(2m-1)) <= e < 3.
K roots request at most 3K 2^m dl final qubits in expectation. Markov against C_ell = 2^12 n K 2^m dl gives failure <= 2^-10/n.
The phantom and actual runs coincide until fin reaches C_ell. QED.

Lemma 9.2 (pool stage). In the analysis ideal run, the probability that some chunk of a batch returns fewer than
out_(i-1) GOOD qubits is at most 2^-(6r+60).
Proof. Every chunk satisfies 7.3 with Cin = D_(i-1) >= 2^m and E <= Cin/[2(k+1)ell], so (7.5) gives at least
(ell-1)D_(i-1)/(q ell) = D_(i-1)/rho >= out_(i-1) GOOD qubits except with probability exp[-D_(i-1)/(2^18 n^2)] <= exp[-2^m/(2^18 n^2)],
by (7.6), conditionally on the whole past. Since m >= r/2 and n <= r^2, 2^m/(2^18 n^2) >= 2^(m - 18 - 4l) >= 8r + 64.
There are at most 2C_0 <= 2^(2r+1) chunks (8.5), so the union bound gives 2^(2r+1) e^(-8r-64) <= 2^-(6r+60). Finite
identity cap failures are separately coupled by 7.2; no new copy is acquired. QED.

## 10. Top-bit independence

Write each leaf label as k_j = low_j + 2^B tau_j, with 0 <= low_j < 2^B and tau_j in {0,1}. Since k_j is uniform on
[0, 2^(B+1)), low_j and tau_j are independent and tau_j is a fair bit. For a batch let G be the sigma-field generated
by: all low_j of its leaves; all PARTADAPT cell/token and identity outcomes; all merge outcomes (e, bl); and all decisions of the controller in
that batch (chunk formation and buffer order, sort orders, groupings into public k-tuples, trimming, FAIL and retries, aborts, assignment of qubits). G does not include
root measurement outcomes, which no decision in the batch reads. It also excludes LE's internal coins and outcomes,
which in the ideal run feed no decision.

Here controller decisions means only the listed abstract selection,
termination and order decisions. G excludes full high-label table values,
arithmetic bit traces and emitted-gate-description data; the proof
marginalizes these records rather than conditioning on them.

Lemma 10.1. In the ideal run, conditional on G and on all independent randomness outside the batch, the top bits tau_j
are i.i.d. fair.

Proof. Induct over the controller's steps. Every key, residue, sort, rank and block partition reads only label bits
strictly below position B, because all positions used are below B (Section 8). Bits below B of a sum of leaf labels,
and of a difference modulo 2^(p+c) with p+c <= B, depend only on the low_j, since multiples of 2^B do not change them.
PARTADAPT cell/token outcomes have phase/label-independent probabilities
by7.1/7.2,including everyidentitytrial. The pool product invariant
makes these the same conditionalprobabilities at everyreachedmacro.
Recycled/mergedtableentries remain sums of selected entries ondisjoint
leaves;unmergedqubits are unchanged. Their laterkeys readonlybitsbelowB.
 By Lemma 6.1 each merge outcome's conditional law, given
labels and earlier outcomes, is a function of the low_j and earlier outcomes only. So the joint law factorizes as
law(tau) x law(low) x law(outcomes and decisions | low). QED.

Incidence. An entry of a table is the sum over leaves j of x_j k_j, for a 0/1 incidence vector x. Distinct indices of a
table have distinct incidence vectors: this holds for a leaf qubit, table (0, k_j); in PARTADAPT a groupedcomponent uses theinjective mapalpha->b xor alpha
onitsselecteddisjointcoordinates,andunmergedqubitskeeptheirtables; a LEAF table concatenates disjoint coordinates; and a
merge re-indexes injectively pairs on disjoint coordinates. So the two root entries have x0 != x1, and with hd = |x0 xor x1| >= 1,

    W = cst + sum_(j in Sp) tau_j - sum_(j in Sm) tau_j,                            (10.1)

where cst = (sum_j low_j (x1_j - x0_j))/2^B is a G-measurable integer, and Sp, Sm are disjoint G-measurable sets with
|Sp| + |Sm| = hd. Each leaf enters at most one root, so given G the W's of distinct roots of a batch are independent.
Since E exp(2 pi i phi tau) = e^(i pi phi) cos(pi phi) for a fair bit, for every real phi

    | E[ exp(2 pi i phi W) | G ] | = |cos(pi phi)|^hd <= |cos(pi phi)|,             (10.2)

and, with phi = 1/2, Pr[W odd | G] = 1/2.                                           (10.3)

## 11. Odd part: s1 = s mod M by free-frequency decoding

If M = 1, put s1 = 0 and skip this section. Otherwise M >= 3, so dn - 1 >= a2. Put theta = s1/M. Every stage uses
B = dn - 1 (B >= 1 on the main branch) and

    K = 2^13 (2r + ceil(log2 n) + 30).                                              (11.0)

The stages are j = 0, ..., J, where J = min{ j >= 0 : 2^(j+3) > 2M }. Then J + 1 <= log2 M.

Supplier for stage j. Compute alpha_j by extended Euclid and CRT so that alpha_j = 1 (mod 2^a2) and
alpha_j = 2^j (2^(dn-1-a2))^(-1) (mod M); it is a unit modulo N. Each supplier request repeats: acquire a fresh copy, apply
Mult_(alpha_j), run LE to obtain k, accept iff k < 2^dn (otherwise discard); on acceptance apply X to the control and deliver
the qubit with label k. The batch's acquisitions are capped at 4 C_0 in total; a request that would exceed the cap ABORTs.
A batch makes at most C_0 requests (Section 9), so an abort needs fewer than C_0 acceptances among 4 C_0 acquisitions. In the
ideal run accepted labels are i.i.d. uniform on [0, 2^dn), each copy is accepted independently with probability 2^dn/N > 1/2,
so by Hoeffding the abort has probability at most exp(-C_0/2). The qubit has phase exp(2 pi i k th) with th = alpha_j s/N. For every integer W,

    2^(dn-1) W th = W 2^(dn-1-a2) alpha_j s / M = 2^j W s1 / M   (mod 1),           (11.1)

so a root is, ideally, (|0> + exp(2 pi i f theta)|1>)/sqrt 2 with the known frequency f = 2^j W.

Measurement. Run BATCH for stage j. For each root i = 1..K obtain a fair bit beta_i by measuring H|0>, and measure the
root in X (beta_i = 0) or Y (beta_i = 1), recording Z_i in {+1,-1} with W_i and beta_i. Given W_i and beta_i,
E Z_i = cs_(beta_i)(f_i theta) with f_i = 2^j W_i.

Candidates. Put P_j = j + Y + 8 and identify an integer c with the point zeta = c/2^(P_j) on R/Z. Stage 0 uses every c in
[0, 2^(P_0)). Stage j >= 1 uses every c within circular distance rad_j = 2^-(j+2) of the previous center z_(j-1); both
z_(j-1) and rad_j are multiples of 2^-(P_j), so the arc endpoints are candidates. There are at most 2^(Y+8) candidates.

Score. For each candidate, with exact integer arithmetic,

    score(c) = sum_i Z_i * tab_(beta_i)( ((f_i c) mod 2^(P_j)) / 2^(P_j) ).

Enumerate candidates in increasing order, keeping the K residues (f_i c) mod 2^(P_j), updating each with one addition per
step, and keep a running maximum. Let z_j = c*/2^(P_j) for the least maximizer c*. All loops have fixed lengths.

Lemma 11.1. Suppose theta is within circular distance rad_j of z_(j-1) (no condition when j = 0). In the ideal run,
conditional on BATCH not aborting, with probability at least 1 - 2^-20/n, theta is within circular distance 2^-(j+3) of z_j.

Proof. Condition on the past of the stage and on G. For a candidate point zeta let Delta = theta - zeta as a circular
difference, and xi_i = Z_i cs_(beta_i)(f_i zeta). Given G, the roots use disjoint leaves and independent coins, and their
measurements are on separate qubits, so xi_1, ..., xi_K are independent with values in [-1,1]. Averaging over beta_i,

    E[xi_i | G, W_i] = (1/2)[cos(2 pi f_i theta) cos(2 pi f_i zeta) + sin(2 pi f_i theta) sin(2 pi f_i zeta)] = (1/2) cos(2 pi f_i Delta).

By (4.1) the computed score differs from sum_i xi_i by at most K/625.

Near point. The candidate zeta0 nearest theta has |Delta0| <= 2^-(P_j + 1). By (9.2), |f_i| <= 2^(j+Y+1), so
|f_i Delta0| <= 2^-8 and E[xi_i | G] >= (1/2) cos(pi/128).

Far points. Call zeta far if |Delta| >= 2^-(j+3). In stage 0, |Delta| <= 1/2. In stage j >= 1, theta and zeta lie within rad_j of
z_(j-1), so |Delta| <= 2^-(j+1). So xx = 2^j |Delta| is in [1/8, 1/2]. By Lemma 10.1 and (10.2) with phi = 2^j Delta,

    E[xi_i | G] = (1/2) Re E[exp(2 pi i 2^j Delta W_i) | G] <= (1/2) cos(pi xx) <= (1/2) cos(pi/8).

Concentration. Apply the one-sided Hoeffding bound to the LOWER tail of the near candidate's sum, and to the UPPER tail
of each far candidate's sum, each at deviation K/64. Each such event has probability at most exp(-K/8192). Outside these events,

    score(zeta0) >= (K/2) cos(pi/128) - K/64 - K/625 > (K/2) cos(pi/8) + K/64 + K/625 >= score(far zeta),

because (1/2)(cos(pi/128) - cos(pi/8)) > 0.0379 > 2/64 + 2/625 = 0.03445. So the maximizer is not far. There are at most 2^(Y+8)
events, one per candidate (the near point is itself a candidate), and exp(-K/8192) <= 2^-(2r + ceil(log2 n) + 30) <= 2^-(Y + ceil(log2 n) + 30), using Y <= 2r. The failure
probability is at most 2^(8-30)/n <= 2^-20/n. QED.

The hypothesis for stage j+1 is the conclusion of stage j, since 2^-(j+3) = rad_(j+1). By induction, with probability at least
1 - 2^-20, theta is within 2^-(J+3) < 1/(2M) of z_J. Output s1 = floor(M z_J + 1/2) mod M.

## 12. 2-adic part: s2 bit by bit

If a2 = 0, put s2 = 0 and skip this section. Otherwise s - s1 = M s2 (mod N) for a unique s2 in [0, 2^a2). Find its bits at levels
g = 0..a2-1. Let s2low be the known low g bits, sh_g = s1 + M s2low (mod N), wd = a2 - g, and rem = (s2 - s2low)/2^g in Z/2^wd, so
s - sh_g = M 2^g rem (mod N).

A leaf qubit for level g: acquire a copy, apply Shift_(sh_g), which makes the secret s - sh_g; run LE to obtain k; apply X to the
control. Ideally the phase is exp(2 pi i k M 2^g rem/N) = exp(2 pi i kk rem/2^wd), with kk = k mod 2^wd. Since 2^wd divides N and k
is uniform on Z/NZ, kk is uniform on [0, 2^wd). Use kk as the label.

- If wd = 1: make up to K leaf qubits, stopping at the first with kk = 1; measure it in X. The outcome is + iff rem is even. If
  none has kk = 1, set the bit to 0.
- If wd >= 2: run BATCH with B = wd - 1, each supplier request making one leaf qubit from one acquisition (never aborting). Take the first root with W odd, and measure it in X. By (9.1) it is
  (|0> + exp(pi i W rem)|1>)/sqrt 2 = (|0> + (-1)^rem |1>)/sqrt 2, which gives rem mod 2 exactly. Release the other roots. If no root
  has W odd, set the bit to 0.

By (10.3), and independence of distinct roots given G, each such level misses with probability at most 2^-K, even if s1 was wrong.
Set bit g of s2. In the ideal run with s1 correct and no miss, every bit is correct. Output (s1 + M s2) mod N.

## 13. Complete algorithm and unconditional success

Finite branch (n < 2^512): for each cand = 0, ..., N-1, use up to n+10 fresh copies; apply Shift_cand, measure the control in X,
and reject cand at the first minus. Output the first unrejected cand, or 0. The true cand has all plus; a wrong cand has
independent fair outcomes because its two data branches are orthogonal. The union bound gives error N 2^(-(n+10)) <= 2^-10.
Workspace is O(n). On every finite-branch execution Q <= N(n+10) <= 2^n (n+10) < 2^(2^512) (2^512 + 10); the schedule, C0, K and Qcap are
NOT defined on this branch, and its bounded costs affect only absolute outside constants.

Main branch: compute a2, M, dn, J, K, k, D, q, F, the exact schedule (8.0), Y and all derived parameters; put
Qcap = 4nC0 + K BEFORE the first LE. Run 11 then 12. Any ABORT releases everything and outputs 0. Since
J + 1 + a2 <= log2 N <= n, there are at most n batches, each with at most 4C0 acquisitions (Section 9 makes at most C_0
supplier requests per batch, and the supplier caps acquisitions at 4C_0), plus at most K for the unique optional wd = 1
level. Thus Q <= Qcap on EVERY main-branch execution. Dynamic compilation and identity trials acquire no copies. Every loop is finite/fixed
or consumes capped pool/source/chunk capacity (Section 9, deterministic counts), including all bad-label branches.

In the analysis ideal run: pool exhaustion total <= n * 2^-10/n = 2^-10 by 9.1. Chunk-yield abort <= n 2^-(6r+60) < 2^-40 by 9.2.
Supplier abort <= n exp(-C0/2) < 2^-40 since C0 >= 2^m >= 2^20 n^4 (in the odd-part supplier an abort needs fewer than
C_0 acceptances among 4C_0 acquisitions; the 2-adic supplier never aborts). Decoder error <= 2^-20, 2-adic miss <= n 2^-K <= 2^-40.
Add LE coupling <= 2^-10 and finite identity cap coupling <= 2^-128. The SUM is

    2^-10 + 2^-40 + 2^-40 + 2^-20 + 2^-40 + 2^-10 + 2^-128 < 2^-8 < 2^-7.

This is unconditional, not conditioned on favorable labels/caps/outcomes. The finite branch error is <= 2^-10. All
resources below refer to the ACTUAL finite caps.

## 14. Uniform resources with polynomial compilation

By (8.2), (8.5) and (8.4): C0 <= 2^Y <= U/4, every phase table has <= 2^(dl+m) = 2^(2z) <= U/4 rows, and
K, ell, m, dl = O(sqrt n). Also sum C_i <= 2C0 and T0 <= n^32.

Samples. On every main-branch execution Q <= Qcap = 4nC0 + K = O(n U); on every finite-branch execution Q <= N(n+10) <= 2^n(n+10), a
number bounded by the absolute constant 2^(2^512)(2^512+10) because n < 2^512 there. Hence Q = O(nU) with an absolute outside constant.

Quantum workspace. Live allocated qubits at any time are: the live pool, at most 3(ell+1) Dcap by Section 9; the tree
recursion, at most 2(m+1) phase vectors of at most dl + m qubits each plus O(sqrt n) merge scratch; at most K roots;
one source copy under transformation with O(n) scratch (Mult/Shift/LE); the reusable compiler workspace of at most
T0 <= n^32 private wires. Hence

    S_Q <= 6(ell+1)(k+1) ell 2^a + O(n^32) <= 6(sqrt n + 2)^2 (2n^(1/3) + 2) * 4 * 2^(alpha sqrt n) + O(n^32) = O(n^(4/3) 2^(alpha sqrt n)),   (14.0)

using ell <= r <= sqrt n + 1, k <= 2n^(1/3) and 2^a < 4 * 2^(alpha sqrt n); the polynomial n^32 is eventually below this term.

Classical workspace. Ordinary classical storage holds the labels of live pool qubits (3n bits each, O(n S_Q) bits), the
tables of the live phase vectors and of one merge (O(n 2^(2z)) bits), the schedule (O(n^(3/2)) bits), the decoder state
(O(Kn) bits plus O(n) per running candidate), the stored generated circuit and its construction tape (O(n^64)), and the
O(n)-word controller state. So S_C = O(n^(7/3) 2^(alpha sqrt n) + n 2^(2z) + n^64) = O(n U), because 2z >= a + 32L gives 2^u >= 2^(2z) >= n^32 2^a.

Time. Per batch: source/extraction/transforms use O(n^(5/2) C0) core work; all chunked partition levels cost
O(n^40 sum_i C_i) = O(n^40 C0) addressed work by 7.3 (each chunk of size D costs O(n^40 D), and chunk sizes at level i
total at most C_i); buffer moves are O(n) per qubit move and each qubit is moved O(1) times per level; the complete tree
uses O(n C_ell 2^dl) = O(n^3 2^(2z)) core work. For the all-branch tree bound: at child level i each reached merge attempt
has obtained two completed children, consuming at least dl 2^i distinct final qubits, and costs O(n 2^(dl+i)) work. Thus
there are at most C_ell/(dl 2^i) such attempts at that level, including failures. Summing over m = dl levels gives
O(n C_ell 2^dl). Work in partial children is charged at their own reached levels; leaf table construction costs at most
O(n C_ell 2^dl/dl). Decoder work is O(n^(3/2) U). There are at most n batches. Setup includes O(n^64) polynomial circuit
generation and its stored descriptions, all exact public parameter arithmetic, and actual label arithmetic. With the
address charge of (2.1), log2(S_C + S_Q + 2) = O(sqrt n), so a common conservative addressed bound is

    T = O(n^70 * 2^u).                          (14.1)

It includes every source debit n+1, bit operation, gate, measurement, initialization, description generation, lookup,
failure, retry and cleanup. Every operation has a fixed public loop bound or consumes capped pool/source/chunk data.

## 15. Explicit leading bounds and exact rational envelopes

By (14.1), (8.8) and log2 n <= n^(1/3) for n >= 2^512,

    T, S_C, Q <= C * 2^[(2 zeta) sqrt n + 134 n^(1/3)],                 (15.1)

because n^70 2^u <= 2^[(2 zeta) sqrt n + 64 n^(1/3) + 70 n^(1/3)], and S_C, Q = O(nU). Also S_Q <= C n^(4/3) 2^(alpha sqrt n) by
(14.0). On the finite branch n < 2^512, T, S_C, S_Q and Q are each at most an absolute constant (the exhaustive tester
has N <= 2^(2^512) candidates, n+10 tests each, and O(n) workspace), and every main length is covered by (14.0)/(14.1); so
(15.1) and the S_Q bound hold for ALL n >= 1 after enlarging C. All C are absolute.

Select the exact rational c = 23111847/20000000. With alpha = 11/10, integer arithmetic gives (115559235*10 + 2*11*10^8)^2 - (6*11^2 + 4*10^2)*10^16 = 19378522500 > 0,
so (c + 2 alpha)^2 > 6 alpha^2 + 4 and c > 2 zeta = sqrt(6 alpha^2 + 4) - 2 alpha. Put eps = c - 2 zeta = ((c + 2 alpha)^2 - 6 alpha^2 - 4)/((c + 2 alpha) + sqrt(6 alpha^2 + 4))
> 19378522500/(7 * 100 * 10^16).
For n >= (134/eps)^6, 134 n^(1/3) <= eps sqrt n, so (15.1) gives T, S_C, Q <= C 2^(c sqrt n). Every main length below that
threshold, and the finite branch, is a finite set of bit lengths on which the algorithm has finite caps, so these
ratios change only the outside constants. Hence the supported envelopes are

    T = O(2^(c sqrt n)),  S_C = O(2^(c sqrt n)),  S_Q = O(2^(alpha sqrt n) n^(4/3)),  Q = O(2^(c sqrt n)).

For B = 2^(c sqrt n), log2 log2 B = (1/2) log2 n + log2 c, so g(B) = 1/2. For B = 2^(alpha sqrt n) n^(4/3),
log2 B = alpha sqrt n + (4/3) log2 n, so log2 log2 B = (1/2) log2 n + o(1) and g(B) = 1/2. All indices are exact rationals and
apply jointly to one configuration. The explicit irrational leading constant 2 zeta in (15.1) is recorded
for information; the structured coefficient is the rational c above, not a rounding of it.

## 16. Error tolerance

The fifth claim is epsilon(n) = 0 under the model in which every acquired copy is an independent ideal coset state.
Everything above is proved under this model. No positive tolerance for malformed copies is claimed, and zero does not
assert that robustness is impossible.

## 17. Limitations

This is an asymptotic proof specification with a huge finite cutoff, not a practical implementation or quantum-hardware
result. It retains the time growth index 1/2. Its contribution is a memory-capped schedule for the credited PCROOT-1 /
PARTROOT196 / ODDPOLY1322876 construction: total work 2^((2 zeta+o(1)) sqrt n) with O(n^(4/3) 2^(alpha sqrt n)) qubits, using
ordinary exponential classical memory. It does not claim cube-root total work, optimality, or a lower bound.
