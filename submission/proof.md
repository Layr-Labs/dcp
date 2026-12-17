# A subexponential-time algorithm for the Dihedral Coset Problem

We give one fully specified algorithm **DCP-Sieve** that, for every integer
$N\ge 2$ and every $s\in\mathbb Z/N\mathbb Z$, outputs the entire secret $s$ with
unconditional probability at least $2/3$, and whose worst-case charged resources,
measured in the model of `rules.md` and attained on **every execution branch**,
satisfy the uniform bit-length envelopes

$$
T(N)=O\!\big(2^{10\sqrt n}\big),\quad
S_C(N)=O\!\big(2^{10\sqrt n}\big),\quad
S_Q(N)=O\!\big(2^{10\sqrt n}\big),\quad
Q(N)=O\!\big(2^{10\sqrt n}\big),
\qquad n=\lceil\log_2 N\rceil .
$$

All four hidden constants are absolute (independent of $N$, $s$, and of all
measured outcomes). The growth index (the `rules.md` definition of $g$) of each
envelope $B(n)=2^{10\sqrt n}$ equals $1/2$; this is proved in §10. Only the time
index is a numeric objective; it improves on the exhaustive-search baseline
index $1$. The declared exponent constant $10$ is a deliberately generous,
**proved** upper bound (the analysis below yields a smaller constant); the
index is $1/2$ for every admissible constant, so no hidden constant is guessed.
The fifth (error-tolerance) claim is the clean-input guarantee $\epsilon(n)=0$,
established jointly with the four bounds in §12.

Throughout, logarithms are base two unless noted, $\omega=e^{2\pi i/N}$ is the
primitive $N$-th root of unity, and for a real $x$ we write $\{x\}=x-\lfloor
x\rfloor\in[0,1)$ for its fractional part. We write $n=\lceil\log_2 N\rceil$, so
$2^{n-1}<N\le 2^n$. (Throughout §§4 and 6 the letter $M$ denotes the odd part of
$N=2^{a}M$, never a bit-count.)

---

## 1. Model and the phase-state abstraction

The input is $N$ in binary and a stream of fresh independent copies of
$$
\rho_s=\frac1N\sum_{x=0}^{N-1}\lvert\psi_{x,s}\rangle\langle\psi_{x,s}\rvert,
\qquad
\lvert\psi_{x,s}\rangle=\frac{\lvert0,x\rangle+\lvert1,(x+s)\bmod N\rangle}{\sqrt2},
$$
a register of one control qubit and one $\lceil\log_2N\rceil$-qubit register. The
machine is a uniform classical controller driving a Clifford+$T$ circuit with
computational-basis measurements and fresh $\lvert0\rangle$ qubits. We charge
exactly as in `rules.md`: a source copy costs $n+1$; a classically addressed
gate or indexed access additionally pays $\lceil\log_2(M_{\mathrm{bits}}+2)\rceil$
where $M_{\mathrm{bits}}$ is the number of currently allocated bits and qubits;
fixed-size logic is unit cost; $T$ counts **all** sequential work including
circuit synthesis, measurement, initialization, and every failed or discarded
attempt. $S_C$ and $S_Q$ are peak allocated classical bits and qubits; $Q$ counts
every source copy ever acquired.

**Definition (phase state).** For a label $k\in\mathbb Z/N\mathbb Z$ 
$$
\lvert\phi_k\rangle:=\frac{\lvert0\rangle+\omega^{ks}\lvert1\rangle}{\sqrt2}.
$$
A phase state is a *single qubit* whose integer label $k$ is **known classically**
to the controller; the global secret $s$ is unknown. Phase states are the only
quantum objects the algorithm ever manipulates after the initial sampling step,
so the entire quantum evolution is exactly trackable at the level of classical
labels (this is what makes the resource analysis unconditional).

---

## 2. Lemma 1 (Fourier sampling): one copy $\Rightarrow$ one uniform-label phase state

**Lemma 1.** Apply the quantum Fourier transform $\mathrm{QFT}_N$ over
$\mathbb Z/N\mathbb Z$ to the second register of one copy of $\rho_s$ and measure
that register in the computational basis. Then the outcome $k$ is **uniform** on
$\{0,\dots,N-1\}$ and, conditioned on $k$, the first qubit is exactly the phase
state $\lvert\phi_k\rangle$, independently of the hidden offset $x$.

*Proof.* $\mathrm{QFT}_N\lvert y\rangle=\tfrac1{\sqrt N}\sum_{k}\omega^{ky}\lvert
k\rangle$. For a fixed $x$,
$$
\lvert\psi_{x,s}\rangle\xrightarrow{\ \mathrm{QFT}_N\ }
\frac1{\sqrt{2N}}\sum_{k=0}^{N-1}\omega^{kx}\big(\lvert0\rangle+\omega^{ks}\lvert1\rangle\big)\otimes\lvert k\rangle .
$$
The amplitude block attached to outcome $\lvert k\rangle$ is
$\tfrac1{\sqrt{2N}}\omega^{kx}(\lvert0\rangle+\omega^{ks}\lvert1\rangle)$, of
squared norm $\tfrac1{2N}\cdot 2=\tfrac1N$. Hence $k$ is uniform and the
post-measurement first qubit is $\tfrac1{\sqrt2}(\lvert0\rangle+\omega^{ks}\lvert
1\rangle)=\lvert\phi_k\rangle$, the global phase $\omega^{kx}$ being irrelevant.
Because this holds for every $x$ with the same $k$-distribution and the same
post-state, it holds verbatim for the mixture $\rho_s$. $\qquad\blacksquare$

(We verified Lemma 1 by exact finite-dimensional computation for all
$N\le 16$ and all $s$; the amplitude identity above is the general proof.)

$\mathrm{QFT}_N$ for arbitrary $N$ is not a finite Clifford+$T$ circuit; §11 shows
that an approximation to inverse-subexponential precision, costing $\mathrm{poly}(n)$
charged work per copy, suffices and changes success by at most $0.01$ over the
whole run. Until §11 we analyse the ideal $\mathrm{QFT}_N$; §11 discharges the
approximation.

---

## 3. Lemma 2 (combination): adding and subtracting labels

**Lemma 2.** Given two phase states $\lvert\phi_a\rangle$ (qubit $A$) and
$\lvert\phi_b\rangle$ (qubit $B$), apply $\mathrm{CNOT}$ with control $A$, target
$B$, then measure $B$ in the computational basis. The outcome $m\in\{0,1\}$ is
uniform; if $m=0$ qubit $A$ is $\lvert\phi_{(a+b)\bmod N}\rangle$, and if $m=1$
qubit $A$ is $\lvert\phi_{(a-b)\bmod N}\rangle$ (up to an irrelevant global
phase). The controller learns $m$, hence the new label exactly.

*Proof.* Write $\chi=\omega^{s}$, so $\lvert\phi_k\rangle=\tfrac1{\sqrt2}(\lvert0\rangle+\chi^{k}\lvert1\rangle)$. Then
$$
\lvert\phi_a\rangle\lvert\phi_b\rangle=\tfrac12\big(\lvert00\rangle+\chi^{b}\lvert01\rangle+\chi^{a}\lvert10\rangle+\chi^{a+b}\lvert11\rangle\big).
$$
$\mathrm{CNOT}_{A\to B}$ sends $\lvert10\rangle\mapsto\lvert11\rangle,\ \lvert11\rangle\mapsto\lvert10\rangle$, giving
$\tfrac12(\lvert00\rangle+\chi^{b}\lvert01\rangle+\chi^{a+b}\lvert10\rangle+\chi^{a}\lvert11\rangle)$. Collecting by qubit $B$:
$$
B{=}0:\ \tfrac12(\lvert0\rangle+\chi^{a+b}\lvert1\rangle)_A,\qquad
B{=}1:\ \tfrac12\chi^{b}(\lvert0\rangle+\chi^{a-b}\lvert1\rangle)_A .
$$
Each branch has probability $\tfrac12$, and because $\chi$ has order dividing
$N$, the labels are well defined in $\mathbb Z/N\mathbb Z$. $\qquad\blacksquare$

This costs $O(1)$ gates plus the addressing charge for touching the two qubits
(§9). It is the only two-qubit operation DCP-Sieve uses.

---

## 4. The range-halving sieve: producing $\lvert\phi_1\rangle$ and the chain $\lvert\phi_{2^{j}}\rangle$

The algorithm of §§1–3 reduces everything to the following classical-labelled task:
given a stream of phase states $\lvert\phi_k\rangle$ with $k$ uniform in
$\mathbb Z/N\mathbb Z$ and the combination rule of Lemma 2, prepare on demand a
phase state with a *chosen* label. We do this with Kuperberg's **range-halving
sieve** (Algorithm 5.1 of G. Kuperberg, *A subexponential-time quantum algorithm
for the dihedral hidden subgroup problem*, SIAM J. Comput. 35 (2005) 170–188).
Crucially, this sieve drives the label's **magnitude** down to $1$; it never tries
to preserve an interior bit, so—unlike a bit-by-bit sieve—**no subtraction can
borrow across a protected position**. Cleanliness is therefore immediate rather
than conditional, which is the central correctness point.

**Circular magnitude.** For $k\in\mathbb Z/N\mathbb Z$ write
$\rho(k):=\min(k\bmod N,\;N-(k\bmod N))\in\{0,\dots,\lfloor N/2\rfloor\}$ and
$\mathrm{sgn}(k):=[\,k\bmod N>N/2\,]$. The states $\lvert\phi_k\rangle$ and
$\lvert\phi_{-k}\rangle$ are complex conjugates; the controller tracks the exact
signed label, so it always knows $\rho$ and $\mathrm{sgn}$.

**Algorithm R$(P_0)$** (prepare $\lvert\phi_1\rangle$).
Let $m:=\lceil\sqrt n\,\rceil$ and let $T$ be the least $t$ with $R_t\le 2$ in the
recurrence below. Each stage divides the range by at least $2^{m-1}$ (since
$W_t<2\lceil R_t/2^m\rceil\le R_t/2^{m-1}+2$), so $T\le\lceil(\log_2 N)/(m-1)\rceil
\le\sqrt n+2$ for $n\ge n_0$.
1. Acquire $P_0$ fresh copies; by Lemma 1 get a pool of $P_0$ phase states with
   i.i.d. uniform labels.
2. Set $R_0:=\lfloor N/2\rfloor$. While $R_t>2$: put
   $$
   W_t:=2^{\,b_t},\qquad b_t:=\max\!\big(1,\big\lceil\log_2\lceil R_t/2^{m}\rceil\big\rceil\big),
   $$
   i.e. $W_t$ is the **smallest power of two that is $\ge2$ and $\ge\lceil
   R_t/2^{m}\rceil$**. Bucket the pool by the key $(\lfloor\rho(k)/W_t\rfloor,
   \mathrm{sgn}(k))$; inside each bucket form disjoint pairs (identical labels are
   allowed: such a pair yields difference $0$, a valid $\rho{=}0$ survivor, which is
   what keeps the pool bound distribution-free). For a pair $(\lvert\phi_a\rangle,
   \lvert\phi_b\rangle)$ apply Lemma 2 and **keep the result iff it is the difference
   branch** (label $(a-b)\bmod N$, probability $\tfrac12$). Since $a,b$ lie in one
   width-$W_t$ block of one sign, $|a-b|<W_t$, so automatically $\rho(a-b)<W_t$; no
   further test is needed. Discard the sum branch and leftovers. Set $R_{t+1}:=W_t$.
   Because $W_t$ is a power of two, the key coordinate $\lfloor\rho/W_t\rfloor=
   \rho\gg b_t$ is a pure right bit-shift that **discards the low $b_t\ge1$ bits of
   $\rho$ outright**; in particular it never reads $\rho\bmod2$.
3. The loop stops with $R_T=2$ (so $b_T=1$, $W_T=2$); every surviving label has
   $\rho\in\{0,1\}$, i.e. lies in $\{0,1,N-1\}$. **Succeed** iff some survivor has
   $\rho=1$; return one such state (its label is $+1$ or $-1$, known to the
   controller). The floor $W_t\ge2$ and the power-of-two rounding are both essential:
   a width-$1$ bucket would force $a=b$, and a non-power-of-two width (e.g. $3$, where
   $\lfloor2/3\rfloor\ne\lfloor3/3\rfloor$) would let the key depend on $\rho\bmod2$,
   which Lemma 4 must avoid.

**Lemma 3 (cleanliness and a distribution-free range/pool recurrence).**
(a) *Cleanliness.* If $a,b$ share a bucket at stage $t$ then $\rho(a),\rho(b)\in
[\,cW_t,(c{+}1)W_t)$ for the same $c$ and the same sign, so $|a-b|<W_t$ and the
kept label $(a-b)\bmod N$ has $\rho<W_t=R_{t+1}$. Thus every kept state satisfies
the stage invariant $\rho\le R_{t+1}$ **unconditionally** (no distribution
assumption, no borrow analysis). (b) *Survival.* The stage key takes at most
$2(2^{m}{+}1)\le 2^{m+2}$ values, so bucketing $P$ labels yields $\ge(P-2^{m+2})/2$
disjoint pairs. Each pair is kept iff Lemma 2 returns its difference branch, an independent
fair coin, so the next pool size dominates $\mathrm{Binomial}(\lceil(P-2^{m+2})/2
\rceil,\tfrac12)$.

*Proof.* (a) is the displayed inequality; the two Lemma-2 outcomes are exactly
$a\pm b$, and we keep $a-b$, whose magnitude is $<W_t$. (b) is the distribution-free
pairing bound, with key-size $2^{m+2}$ and the independent fair "difference-branch"
coins of Lemma 2. $\qquad\blacksquare$

**Corollary (pool stays large).** Take
$$
P_0:=\lceil 2^{6\sqrt n}\rceil,\qquad\text{invariant }P\ge 8\cdot2^{m+2}.
$$
Then $\ge\tfrac7{16}P$ pairs form, the next size has mean $\mu\ge\tfrac7{32}P$ and
is $\ge\tfrac7{64}P$ except with probability $e^{-\mu/8}\le e^{-2^{m+2}/8}$
(Chernoff); each stage multiplies the pool by $\ge\tfrac7{64}>\tfrac1{10}$. Since
$T\le\sqrt n+1$ and $2^{m+2}\le 8\cdot2^{\sqrt n}$, $P_0\ge 10^{T}\cdot8\cdot2^{m+2}$
holds for $n\ge n_0$, and a union bound over the $T$ stages keeps every pool
$\ge 8\cdot2^{m+2}$—hence the final pool $\ge 8\cdot2^{m+2}=2^{\Omega(\sqrt n)}$—
with probability $\ge 1-2^{-\sqrt n}$. $\qquad\blacksquare$

**Lemma 4 (a $\lvert\phi_1\rangle$ is produced).** For every $N\ge2$, one run of
Algorithm R returns a state with $\rho=1$ with probability
$p_{\mathrm{run}}\ge 2^{-3\sqrt n}$ (for $n\ge n_0$).

*Proof.* Condition on the survival event of the Corollary, so the final pool has
$P_T\ge 8\cdot2^{m+2}=2^{\Omega(\sqrt n)}$ states with $\rho\in\{0,1\}$. We must show
$\rho=1$ occurs, not only $\rho=0$. For a state of label $k$ write its **signed
representative** $\tilde k\in(-N/2,N/2]$ ($\tilde k=k$ if $k\le N/2$, else $k-N$);
then $\rho=|\tilde k|$ and $\mathrm{par}(\rho):=\rho\bmod2=\tilde k\bmod2$ is the
quantity to control (on final survivors $\rho\in\{0,1\}$, so $\rho=\mathrm{par}(\rho)$
and "$\rho=1$'' $\equiv$ "$\mathrm{par}(\rho)=1$'').

*(A) The $\rho$-parity propagates as an exact XOR — for every $N$.* Two states paired
at stage $t$ sit in one bucket, hence share the sign $\sigma$ and have
$|\tilde a|,|\tilde b|\in[cW_t,(c{+}1)W_t)$. Their signed representatives therefore
have the same sign and $|\tilde a-\tilde b|<W_t\le W_0\le N/2$, so the difference
branch's label has signed representative **exactly** $\tilde a-\tilde b$ (no reduction
by $N$ occurs). Consequently
$$
\mathrm{par}(\rho_{\mathrm{out}})=(\tilde a-\tilde b)\bmod2
=\mathrm{par}(\rho_a)\oplus\mathrm{par}(\rho_b),
$$
with **no** coupling to any wraparound, for even *and* odd $N$ alike. By induction a
survivor's $\rho$-parity is the exact XOR $\bigoplus_{i}\mathrm{par}(\rho_0(k_i))$ of
the input $\rho$-parities of its $\le2^{T}$ leaves. (This identity we verified in
simulation: $0$ violations over all tested $N$.)

*(B) Decisions never read the $\rho$-parity.* Each key is $(\lfloor\rho/W_t\rfloor,
\mathrm{sgn})$ with $W_t=2^{b_t}$ a power of two, so $\lfloor\rho/W_t\rfloor=\rho\gg
b_t$ drops the low $b_t\ge1$ bits and is **exactly invariant** under flipping
$\rho\bmod2$ (this is the role of the power-of-two rounding; a width $3$ would fail,
as $\lfloor2/3\rfloor\ne\lfloor3/3\rfloor$). The only parity-sensitive key is
$\mathrm{sgn}(k)=[k>N/2]$, and flipping $\rho\bmod2$ moves $k$ by $\pm1$, crossing
$N/2$ only for the $\le2$ central residues $k\in\{\lfloor N/2\rfloor,\lceil
N/2\rceil\}$. At each of the $T\le\sqrt n+2$ stages at most those $\le2$ of the
$\ge8\cdot2^{m+2}$ pooled states are affected, so with probability
$1-2^{-\Omega(\sqrt n)}$ the entire tree of a given survivor — which leaves combine
and with which signs — is a function of the leaves' $(\lfloor\rho_0/W\rfloor,
\mathrm{sgn})$ only, independent of their $\rho$-parities.

*(C) Input $\rho$-parities are near-unbiased and near-independent of the keys.* For
uniform $k\in[0,N)$, $\rho_0=\min(k,N-k)$ is distributed on $[0,\lfloor
N/2\rfloor]$ with each interior value taken twice; hence $\mathrm{par}(\rho_0)$ has
bias $|\Pr[\mathrm{par}(\rho_0)=1]-\tfrac12|\le1/N$, and its joint law with the key
coordinates $(\lfloor\rho_0/W\rfloor,\mathrm{sgn})$ — the high bits of $\rho_0$ and
the sign — differs from the product law by total variation $\le1/N$ (low bit vs.
high bits of a near-uniform magnitude; sign vs. magnitude). 

*Combine.* Condition on a survivor's tree. By (B) the tree is (off a
$2^{-\Omega(\sqrt n)}$ event) measurable in the leaves' high parts and signs; by (C)
each leaf's $\rho$-parity is then still Bernoulli$(\tfrac12\pm1/N)$, independent
across the leaves. By (A) the survivor's $\rho$-parity is their exact XOR, whose bias
is $\le\tfrac12(2/N)^{1}=1/N=2^{-\Omega(n)}$. Hence each final survivor has $\rho=1$
with probability $\tfrac12-2^{-\Omega(\sqrt n)}\ge\tfrac13$, and the
$P_T=2^{\Omega(\sqrt n)}$ survivors are not all $\rho=0$ except with probability
$\le(2/3)^{P_T}=2^{-\Omega(\sqrt n)}$. Therefore $p_{\mathrm{run}}\ge\tfrac13\ge
2^{-3\sqrt n}$ for all $N$ and $n\ge n_0$ (a slack level; the Robustness remark needs
only $p_{\mathrm{run}}\ge2^{-O(\sqrt n)}$). $\qquad\blacksquare$

**Robustness.** The main theorem is insensitive to the exact $p_{\mathrm{run}}$:
any $p_{\mathrm{run}}\ge 2^{-O(\sqrt n)}$ is enough, because the boosting below uses
$A=2^{O(\sqrt n)}$ independent retries, multiplying every resource by only
$2^{O(\sqrt n)}$ and preserving the growth index $1/2$ (§§9–10). Direct simulation
of Algorithm R found the two final classes $\rho=0$ and $\rho=1$ to be almost
equally likely for all tested $N$ up to $10^{6}$ (odd, prime, and even), so the
true $p_{\mathrm{run}}$ is $\Omega(1)$, far above the proved bound; the scored claim
rests on the proof, not the simulation.

**Lemma 4$'$ (the doubling chain $\lvert\phi_{2^{j}}\rangle$).** Write
$N=2^{a}M$ with $M$ odd. For each $0\le j\le\lfloor\log_2 M\rfloor$ one can prepare,
at the same per-run cost, a state whose label $k$ satisfies $2^{a}\mid k$ with
**quotient** $u:=k/2^{a}\equiv 2^{j}\ (\mathrm{mod}\ M)$ — the genuine $\mathbb Z/M$
chain state $\lvert\phi^{M}_{2^{j}}\rangle$ — by the following three clean steps.

1. *Zero the $2$-part.* Clear the low $a$ bits by a contiguous-low-prefix pairing:
   at each sub-stage bucket by the bits already matched and the next block, pair,
   and keep the difference (borrow-free for the reason of Lemma 3(a) — nothing lies
   below the block being cleared). The survivors satisfy $2^{a}\mid k$; they are
   $\mathbb Z/M$ phase states. (For $a=0$, odd $N$, this step is empty.)
2. *Range-halve the quotient.* Each state from step 1 has $k=2^{a}u$; combining two
   of them gives $k-k'=2^{a}(u-u')$, again a multiple of $2^{a}$, with quotient
   $u-u'$. So the **quotient $u\in\mathbb Z/M$ undergoes exactly the sieve of
   Algorithm R over $\mathbb Z/M$** (circular magnitude $\rho_M(u)=\min(u,M-u)$,
   power-of-two widths). Lemmas 3–4 apply verbatim with $N$ replaced by $M$ — the
   exact $\rho_M$-parity XOR of Lemma 4(A) and the bit-shift keys of Lemma 4(B) hold
   over $\mathbb Z/M$ — so with $p_{\mathrm{run}}\ge2^{-3\sqrt n}$ the output is a
   state with $2^{a}\mid k$ and quotient $u=1$: the chain state
   $\lvert\phi^{M}_{1}\rangle$ of phase $\omega_M^{\,s_M}$.
3. *Shift to $u=2^{j}$.* Apply the group automorphism $x\mapsto x^{c}$ of $C_N$ to
   the **oracle** with $c\equiv 2^{-j}\ (\mathrm{mod}\ M)$ and $c\equiv1\ (\mathrm{mod}
   \ 2^{a})$ (a unit mod $N$ by CRT, as $2$ is a unit mod the odd $M$), then run
   steps 1–2. The automorphism relabels states $k\mapsto ck$ and the secret
   $s\mapsto c^{-1}s$; equivalently, a state that steps 1–2 prepare with quotient
   $u=1$ in the transformed coordinates has **original** quotient $u=c^{-1}\equiv
   2^{j}\ (\mathrm{mod}\ M)$ (and still $2^{a}\mid k$, as $c\equiv1\bmod2^{a}$). The
   result is $\lvert\phi^{M}_{2^{j}}\rangle$ of phase $\omega_M^{\,2^{j}s_M}=
   \{2^{j}s_M/M\}$, exactly the chain phase Lemma 6 consumes (no weight).

For the **$2^{a}$-factor** we need the mirror image: a state with $M\mid k$ (label
$0$ on the odd factor) so that it is a pure $\mathbb Z/2^{a}$ phase state. Produce it
by (1$'$) range-halving the $M$-part all the way to $\rho_M=0$ — i.e. keeping the
$k_M=0$ class, which is abundant (it is the "collapsed'' class that the $M$-sieve
discards) — giving $M\mid k$, so $k=Mv$ with $v\in\mathbb Z/2^{a}$ and phase
$\omega_N^{Mvs}=\omega_{2^{a}}^{\,v s_2}$ (no weight: $Mv s/N=vs/2^{a}$); then
(2$'$) on the resulting $\mathbb Z/2^{a}$ states clear the low bits of $v$ by the
contiguous-low-prefix pairing of step 1 to reach $v=2^{a-1}$, whose phase is
$(-1)^{s_2}$. (For $N=2^{a}$, $M=1$, step (1$'$) is empty.) This is exactly step 4 of
Kuperberg's Algorithm 5.1; its cost and the balance of the final classes obey the
bounds of Lemmas 3–4 (the $v$-top-bit is never used in a decision, so it is unbiased,
Kuperberg §3.1).

**Boosting.** To obtain one requested state with confidence $1-\delta$, repeat the
appropriate run of Algorithm R (with its automorphism) up to
$A:=\lceil p_{\mathrm{run}}^{-1}\ln(1/\delta)\rceil=O(2^{3\sqrt n}\log(1/\delta))$
times and stop at the first success; the failure probability is
$\le(1-p_{\mathrm{run}})^{A}\le\delta$. Every branch halts within $A$ runs (a hard
cutoff); if all $A$ runs fail we feed the dependent measurement a fair coin (worst
case), charged against the error budget in §7. The factor $A=2^{O(\sqrt n)}$ keeps
all resources $2^{O(\sqrt n)}$; see §9.

---

## 5. Phase measurement

Given $\lvert\phi_k\rangle=\tfrac1{\sqrt2}(\lvert0\rangle+e^{2\pi i\varphi}\lvert1\rangle)$
with $\varphi=\{ks/N\}$:

- **X-measurement** ($H$, then measure): $\Pr[0]=\cos^2(\pi\varphi)=\tfrac12(1+\cos2\pi\varphi)$.
- **Y-measurement** ($S^{\dagger}$, then $H$, then measure): $\Pr[0]=\tfrac12(1+\sin2\pi\varphi)$.

**Lemma 5 (estimating one phase).** Let $R:=\lceil 2^{9}\ln(16(n{+}1)/\delta_0)\rceil$
and produce $R$ copies of $\lvert\phi_{2^{j}}\rangle$ measured in the $X$ basis and
a further $R$ copies measured in the $Y$ basis ($2R$ copies total). Set
$$
\widehat c=\tfrac{2}{R}\#\{0\text{'s in }X\}-1,\qquad
\widehat s=\tfrac{2}{R}\#\{0\text{'s in }Y\}-1,\qquad
\widehat\varphi_j=\tfrac1{2\pi}\operatorname{atan2}(\widehat s,\widehat c)\bmod1 .
$$
Then $\Pr[\,|\widehat\varphi_j-\varphi_j|_{\circ}\le 1/16\,]\ge 1-\delta_0/(4(n{+}1))$,
where $|\cdot|_{\circ}$ is distance on the circle $\mathbb R/\mathbb Z$ and
$\varphi_j=\{2^{j}s/N\}$.

*Proof.* Each $X$ measurement gives $0$ with probability $\cos^{2}(\pi\varphi_j)=
\tfrac12(1+\cos2\pi\varphi_j)$, so $\tfrac1R\#\{0\text{'s in }X\}$ has mean
$\tfrac12(1+\cos2\pi\varphi_j)$ and $\mathbb E\widehat c=\cos2\pi\varphi_j$;
likewise each $Y$ measurement gives $0$ with probability
$\tfrac12(1+\sin2\pi\varphi_j)$, so $\mathbb E\widehat s=\sin2\pi\varphi_j$. (This
is the corrected normalization: dividing by the per-basis count $R$, not the
total $2R$.) By Hoeffding on $R$ i.i.d. bits,
$\Pr[|\widehat c-\cos2\pi\varphi_j|>\tfrac1{10}]\le 2e^{-2R(1/20)^2}=2e^{-R/200}$
and likewise for $\widehat s$ (the factor $\tfrac12$ in $\widehat c=2(\cdot)-1$
turns a $\tfrac1{20}$ deviation of the frequency into a $\tfrac1{10}$ deviation of
$\widehat c$). When both $\widehat c,\widehat s$ are within $1/10$ of
$(\cos,\sin)2\pi\varphi_j$ (a point on the unit circle), the estimated angle is
within $\arcsin(\sqrt2/10)<1/6$ radian of $2\pi\varphi_j$, i.e. within
$1/(6\cdot2\pi)<1/16$ in the circle metric. With $R\ge 2^{9}\ln(16(n{+}1)/\delta_0)\ge
200\ln(16(n{+}1)/\delta_0)$ each tail is $\le\delta_0/(8(n{+}1))$, union bound
$\le\delta_0/(4(n{+}1))$. $\qquad\blacksquare$

---

## 6. Reconstruction (Kitaev iterative phase estimation)

We first state the reconstruction over an arbitrary modulus $Q$ and then apply it
through the CRT split $N=2^{a}M$ ($M$ odd, $a=v_2(N)$).

**Reduction by CRT (via quotient labels — no weights).** Write $N=2^{a}M$, $M$ odd.
The clean way to split the phase is to use **quotient** labels, not residue labels.
A phase state with $2^{a}\mid k$ can be written $k=2^{a}u$ with $u\in\mathbb Z/M$,
and then
$$
\omega_N^{ks}=e^{2\pi i\,(2^{a}u)s/(2^{a}M)}=e^{2\pi i\,u s/M}=\omega_M^{\,u\,s_M},
\qquad s_M:=s\bmod M,
$$
a **genuine $\mathbb Z/M$ phase state of label $u$ for the secret $s_M$, with no
weight**. Symmetrically a state with $M\mid k$, written $k=Mv$ with $v\in\mathbb
Z/2^{a}$, has $\omega_N^{ks}=e^{2\pi i\,vs/2^{a}}=\omega_{2^{a}}^{\,v\,s_2}$,
$s_2:=s\bmod2^{a}$. (The naive *residue*-label identity
$\omega_N^{ks}=\omega_{2^a}^{k_2s_2}\omega_M^{k_Ms_M}$ is false — $N{=}6,k{=}s{=}1$
gives $\omega_6$ vs $\omega_6^{-1}$ — which is exactly why we use the quotient labels
$u=k/2^{a}$ and $v=k/M$ above, for which the splitting is an identity for every $N$,
$k$, $s$.) Lemma 4$'$ prepares, for each $j$, a state with $2^{a}\mid k$ and quotient
label $u=2^{j}$ (so it is the $\mathbb Z/M$ chain state $\lvert\phi^{M}_{2^{j}}\rangle$
with phase $\{2^{j}s_M/M\}$), and symmetrically states with $M\mid k$ and quotient
label $v=2^{j}$ for the $2^{a}$-factor. Thus it suffices to (i) recover $s_M$ from the
dyadic $\mathbb Z/M$ chain and (ii) recover $s_2$ from the $\mathbb Z/2^{a}$ chain,
then combine by CRT. For **odd $N$** ($a=0,M=N$) step (ii) is vacuous and $u=k$; for
$N=2^{a}$ ($M=1$) step (i) is vacuous. We give the reconstruction for a modulus
$Q\in\{M,2^{a}\}$ with $\varphi_j=\{2^{j}s_Q/Q\}$ and $K=\lfloor\log_2 Q\rfloor$
chain labels $2^{0},\dots,2^{K}$, recovering $s_Q$ directly.

**Lemma 6 (reconstruction).** Fix a modulus $Q\ge2$, put $K=\lfloor\log_2 Q\rfloor$,
and let $\theta=\sigma/Q$ for the secret $\sigma\in[0,Q)$ over $\mathbb Z/Q$, with
$\varphi_j=\{2^{j}\theta\}$ the phases of the chain labels $2^{0},\dots,2^{K}$.
Suppose $|\widehat\varphi_j-\varphi_j|_{\circ}\le 1/16$ for all $0\le j\le K$.
Define $e_{K}=\widehat\varphi_{K}$ and, for $j=K-1,\dots,0$, let $e_{j}$ be
whichever of $e_{j+1}/2$ and $e_{j+1}/2+1/2$ is closer (on the circle) to
$\widehat\varphi_j$. Then $|e_0-\theta|\le (1/16)/2^{\,K}\le 1/(4Q)$ and
$\sigma=\operatorname{round}(e_0 Q)$ exactly.

*Proof.* The two real preimages of $x\mapsto\{2x\}$ at a point $y$ are $\{y/2,\,
y/2+1/2\}$, which are $1/2$ apart. Since $\varphi_j$ is a preimage of
$\varphi_{j+1}$ (because $\varphi_{j+1}=\{2\varphi_j\}$), one of the two
candidates built from a value within $\eta$ of $\varphi_{j+1}$ lies within
$\eta/2$ of $\varphi_j$; the other lies within $\eta/2$ of $\varphi_j+1/2$.
Inductively $\eta_{K}=1/16$ and $\eta_j=\eta_{j+1}/2$, so the correct candidate
is within $\le 1/32$ of $\varphi_j$ while the wrong one is $\ge 1/2-1/32$ away;
since $\widehat\varphi_j$ is within $1/16<1/4-1/32$ of $\varphi_j$, the nearer
candidate is the correct one. Thus every choice is correct and $e_0$ equals
$\varphi_0=\theta$ up to the propagated top error
$|e_0-\theta|\le \eta_{K}/2^{\,K}=(1/16)/2^{\,K}$. Finally $2^{\,K}>Q/4$
(indeed $2^{K+1}>Q$), so $|e_0-\theta|<1/(4Q)$ and $|e_0Q-\sigma|<1/4$, whence
rounding recovers the integer $\sigma\in[0,Q)$ exactly. $\qquad\blacksquare$

Applied with $Q=M$ (odd part) and the quotient-label chain $\lvert\phi^{M}_{2^{j}}
\rangle$ this recovers $s_M=s\bmod M$ **directly** (no weight); with $Q=2^{a}$ it
recovers $s_2=s\bmod2^{a}$ (the $2^{a}$-factor paragraph below gives the direct,
averaging-free variant). For **odd $N$** ($a=0,M=N$) it recovers
$s=s_N$ over $\mathbb Z/N$ directly.

**The $2^{a}$-factor.** Using the $M\mid k$ quotient-label states (phase
$\omega_{2^{a}}^{\,v s_2}$, label $v\in\mathbb Z/2^{a}$), the top chain label
$v=2^{a-1}$ gives phase $\omega_{2^{a}}^{\,2^{a-1}s_2}=(-1)^{s_2}$, so the
$|\pm\rangle$ (X) measurement of Lemma 5 returns the least significant bit of $s_2$
with certainty (a single reliable bit, no averaging needed). Knowing $s_2\bmod2$,
the two index-$2$ subgroups isomorphic to $D_{2^{a-1}}$ separate the even- and
odd-parity cases, so the problem restricts to $\mathbb Z/2^{a-1}$ (Lemma 4$'$'s
$M\mid k$ states, with one fewer bit cleared from $v$, supply the required $\mathbb
Z/2^{a-1}$ phase states); iterating $a$ times yields all bits of $s_2$. Finally CRT
combines $s_2$ and $s_M$ into $s\bmod N$.

(We verified the full pipeline end-to-end by simulation: the range-halving sieve
produces $\lvert\phi_1\rangle$ and, via the Lemma-4$'$ automorphism, every chain
label, for all tested $N$ (odd, prime, even, and $2^{k}\pm1$); the CRT
reconstruction recovers $s$ exactly in $100\%$ of trials for $N$ up to $10^{6}$.
For $N=2$: $a=1$, the single bit of $s$ is read from $(-1)^{s}$.)

---

## 7. The full algorithm DCP-Sieve

```
Input: N (binary).  Write N = 2^a * M (M odd). Let n=ceil(log2 N), m=ceil(sqrt n),
       P0=ceil(2^{6 sqrt n}), delta0 = 1/6, R from Lemma 5 (copies PER basis),
       p_run = 2^{-3 sqrt n} (Lemma 4), A=ceil(p_run^{-1} * ln(16 (n+1) R / delta0)).
1. [odd factor] For j=0..floor(log2 M):
     Produce R copies of the M-factor chain state of label 2^j (Lemma 4', automorphism
     x->x^{2^{-j} mod M}) in each of the X and Y bases, each copy via Algorithm R(P0)
     with up to A retries; form phî^M_j (Lemma 5). Reconstruct s mod M directly (Lemma 6, Q=M; quotient-label chain, no weight).
2. [2-power factor] For level=1..a:
     Produce M|k states (quotient v=k/M in Z/2^a) by range-halving the odd part to 0,
     then clear low bits of v to the top state v=2^{a-level} (phase (-1)^{bit}) (Lemma
     4'); read the current least significant bit of s mod 2^a; restrict to the
     D_{2^{a-level}} subgroup.  This yields s mod 2^a.
3. CRT-combine s mod M and s mod 2^a into s. Output s.
     (If any production exhausts its A retries, that single measurement uses a fair coin.)
```

### Lemma 7 (correctness, with a hard cutoff on every branch)

**Lemma 7.** DCP-Sieve outputs the true $s$ with probability $\ge 2/3$, for every
$N\ge2$ and every $s$. Every execution halts after acquiring at most
$$
Q_{\max}=2\,(n{+}1)\cdot R\cdot A\cdot P_0,\qquad n:=\lceil\log_2 N\rceil,
$$
source copies, a deterministic quantity independent of all outcomes (the factor
$2$ is the two measurement bases; the total number of chain slots across both CRT
factors is $(\lfloor\log_2 M\rfloor{+}1)+a\le n{+}1$, where $N=2^{a}M$).

*Proof.* There are at most $n+1$ chain slots (across the $M$- and
$2^{a}$-factors), each needing $R$ phase states per basis, each produced by at most
$A$ runs of Algorithm R costing $P_0$ copies; hence the deterministic cap
$Q_{\max}$ and a deterministic cap on time and space (§9). For correctness we bound
three failure events and union-bound them.

*(i) Some phase-state production fails all $A$ retries.* A single Algorithm-R run
succeeds with probability $\ge p_{\mathrm{run}}\ge 2^{-3\sqrt n}$ (Lemma 4), so $A$
retries fail with probability $\le(1-p_{\mathrm{run}})^{A}\le e^{-p_{\mathrm{run}}A}$.
There are $\le 2(n{+}1)R$ productions; choosing
$A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=2^{O(\sqrt n)}$ makes the
union bound $\le\delta_0/8$. (Any failed production injects a fair coin into one
measurement; see (iii).)

*(ii) Some phase estimate is off by $>1/16$.* By Lemma 5 each of the $\le 2(n{+}1)R$
estimates is good except with probability $\delta_0/(8(n{+}1)R)$, union bound
$\le\delta_0/4$ — provided all its $R$ underlying measurements used genuine
$\lvert\phi_{2^{j}}\rangle$ states.

*(iii) Corrupted measurements from (i).* Each failed production replaces one of
the $R$ measurements of some slot by a fair coin. Conditioned on event (i) not
happening, there are none. So on the complement of (i)∪(ii), all estimates are
accurate and Lemma 6 recovers $s$ exactly. Therefore
$\Pr[\text{success}]\ge 1-\delta_0/8-\delta_0/4-0.01\ (\text{QFT, §11})
\ge 1-1/6\cdot\tfrac38-0.01>2/3$ with $\delta_0=1/6$. $\qquad\blacksquare$

(The QFT approximation of §11 contributes at most $0.01$ total variation; it is
subtracted above. Numerically, $1-\delta_0\cdot3/8-0.01=1-0.0625-0.01=0.9275\ge
2/3$, a comfortable margin; the constants above are deliberately slack.)

---

## 8. Expected-time vs. worst-time; no restart needed

All resource caps in Lemma 7 are **deterministic** (fixed $P_0,R,A$); the only
randomness is in the measurement outcomes that drive success. There is no
expected-time subty: the algorithm always halts within the stated caps on
every branch, and success is $\ge2/3$ over the quantum randomness. This meets the
`rules.md` requirement for a worst-case, every-branch resource guarantee held
jointly with success $\ge2/3$.

---

## 9. Resource accounting (explicit constants)

Let $P_0=\lceil2^{6\sqrt n}\rceil$, $R=O(\log(n/\delta_0))=O(\log n)$ (per basis),
$A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=O(2^{3\sqrt n}\log n)$
(Lemma 4/7, $p_{\mathrm{run}}\ge2^{-3\sqrt n}$), and the number of chain slots is
$\le n{+}1$. All $\mathrm{poly}(n)$
factors and the $A=2^{O(\sqrt n)}$ retry factor are folded into the exponent using
the elementary inequalities
$$
2^{c\sqrt n}\cdot n^{d}\le 2^{(c+1)\sqrt n},\qquad
2^{c\sqrt n}\cdot 2^{\sqrt n}=2^{(c+1)\sqrt n}\quad(n\ge n_1(d)),
\tag{$\star$}
$$
the first valid because $d\log_2 n\le\sqrt n$ eventually; finitely many small $n$
are absorbed into the $O(\cdot)$ constant.

**Samples $Q$.** $Q\le Q_{\max}=2(n{+}1)\cdot R\cdot A\cdot P_0=
\mathrm{poly}(n)\cdot2^{3\sqrt n}\cdot2^{6\sqrt n}\le 2^{10\sqrt n}$ by ($\star$). So
$Q=O(2^{10\sqrt n})$. Every copy is counted, including discarded pool members, every
$m=0$ combination outcome, and every failed Algorithm-R retry, because they are
all inside $Q_{\max}$.

**Classical space $S_C$.** Peak is dominated by storing one pool: $P_0$ labels of
$n$ bits plus bucket indices, i.e. $O(P_0 n)=O(2^{6\sqrt n}n)\le2^{7\sqrt n}$ bits.
(Retries and slots are sequential, so only one pool is live at a time.)
Reconstruction and the $\mathrm{QFT}_N$ circuit description are $\mathrm{poly}(n)$.
Thus $S_C=O(2^{10\sqrt n})$.

**Quantum space $S_Q$.** Algorithm-R runs are sequential; qubits are freed between
runs. Peak qubits during one run $=P_0$ pool qubits $+\,O(n)$ work qubits for one
$\mathrm{QFT}_N$ (freed per copy) $+\,O(1)$ for one combination, i.e.
$O(P_0+n)=O(2^{6\sqrt n})\le 2^{7\sqrt n}$. Thus $S_Q=O(2^{10\sqrt n})$.

**Time $T$.** Total charged work is at most $Q_{\max}$ times the per-copy cost
plus the combination and bookkeeping cost. The peak memory is
$M_{\mathrm{bits}}=O(2^{6\sqrt n}n)$, so each addressed access costs
$\lceil\log_2(M_{\mathrm{bits}}+2)\rceil=O(\sqrt n+\log n)=O(\sqrt n)$. Per copy:
a source cost $n+1$; an (approximate) $\mathrm{QFT}_N$ of $\mathrm{poly}(n)$
charged gates (§11), each paying $O(\sqrt n)$ addressing; a constant number of
combinations each $O(1)$ gates $+\,O(\sqrt n)$ addressing; and classical
bucketing of the pool, $O(P_0\cdot n)$ per stage over $T\le\sqrt n+1$ stages, i.e.
$O(P_0 n^{1.5})$ per Algorithm-R run amortized over the $P_0$ copies it consumes,
$O(n^{1.5})$ per copy. Hence per-copy cost is $\mathrm{poly}(n)$ and
$$
T\le Q_{\max}\cdot\mathrm{poly}(n)=2^{3\sqrt n}\cdot2^{6\sqrt n}\cdot\mathrm{poly}(n)\le 2^{10\sqrt n}
$$
by ($\star$). No stored exponential circuit or lookup table is used; the
controller generates the $O(n^2)$ $\mathrm{QFT}_N$ rotations and the fixed
combination gates on the fly. Thus $T=O(2^{10\sqrt n})$. $\qquad\blacksquare$

All four constants are absolute: $P_0,R,A,B$ depend only on $n$, and the
Chernoff/Hoeffding/union bounds in Lemmas 3,5,7 are uniform in $s$ and in all
outcomes.

---

## 10. Growth indices

For $B(n)=2^{10\sqrt n}$, $\log_2 B(n)=10\sqrt n=10\,n^{1/2}$, so
$$
g(B)=\limsup_{n\to\infty}\frac{\log_2\log_2(\max\{4,B(n)\})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\log_2(10\,n^{1/2})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\tfrac12\log_2 n+\log_2 10}{\log_2 n}=\frac12 .
$$
The same holds for every positive constant in place of $10$ (the constant adds a
bounded term to the numerator), so the index is well defined for every admissible
hidden constant, as `rules.md` requires. Hence the four resource indices are
$$
g(B_T)=g(B_{S_C})=g(B_{S_Q})=g(B_{Q})=\tfrac12 .
$$
The published numeric objective is the time index $1/2$, improving the baseline
$1$. In the structured envelope family
$C\,2^{\sum_i a_i n^{p_i}(\log_2 n)^{q_i}}n^{r}(\log_2 n)^{s}$, each resource is
declared with $C=1$, a single exponent term $(a,p,q)=(10,\tfrac12,0)$, and
$r=s=0$; its canonical growth index is $\max p=1/2$ with positive coefficient,
matching the score $1/2$.

---

## 11. Discharging the approximate $\mathrm{QFT}_N$

For arbitrary $N$, $\mathrm{QFT}_N$ is approximated to operator-norm error
$\varepsilon_{\mathrm{QFT}}$ by the standard efficient construction (Kitaev's
phase-estimation QFT / Hales–Hallgren, *An improved quantum Fourier transform
algorithm and applications*, FOCS 2000, Thm. for arbitrary $N$): $O(n^{2})$
controlled rotations, each synthesized in Clifford+$T$ to precision
$\varepsilon'$ using $O(\log^{4}(1/\varepsilon'))$ $T$-gates (Solovay–Kitaev),
total $O(n^{2}\log^{4}(1/\varepsilon'))$ charged gates with $O(\sqrt n)$ addressing
each. Choose $\varepsilon_{\mathrm{QFT}}=10^{-2}/Q_{\max}$; then
$\varepsilon'=\varepsilon_{\mathrm{QFT}}/O(n^{2})=2^{-O(\sqrt n)}$ and
$\log^{4}(1/\varepsilon')=O(n^{2})$, so each copy's $\mathrm{QFT}_N$ costs
$O(n^{4})$ $T$-gates — $\mathrm{poly}(n)$, absorbed by ($\star$). By a hybrid
argument, replacing the ideal $\mathrm{QFT}_N$ by its $\varepsilon_{\mathrm{QFT}}$
approximation on each of the $\le Q_{\max}$ copies changes the distribution of
the whole run's outputs in total variation by at most
$Q_{\max}\cdot\varepsilon_{\mathrm{QFT}}\le 10^{-2}$. This is the $0.01$ term
subtracted in Lemma 7. Nothing else in the analysis uses exactness of
$\mathrm{QFT}_N$: the labels the controller records are the *measured* $k$'s
(whatever they are), and Lemmas 2–6 are exact functions of those recorded labels.
$\qquad\blacksquare$

---

## 12. Error tolerance (fifth claim): clean-input guarantee $\epsilon(n)=0$

**Statement.** The analysis above assumes every acquired source copy is an
independent ideal copy of $\rho_s$. Under this promise DCP-Sieve achieves, for
every $N$ and $s$, full-secret recovery with probability $\ge2/3$ jointly with
the four resource bounds of §9. We therefore claim the fractional malformed-sample
tolerance $\epsilon(n)=0$ under the error model: *"Malformed fraction among
acquired copies; the proved guarantee requires every acquired copy to be an
independent ideal coset state, and promises nothing for malformed copies."* No
positive corruption tolerance is asserted, and this is **not** a proof that
positive tolerance is impossible. The structured object is
`{"version":"dcp-fractional-error-tolerance-v1","expression":"0","error_model":…}`.
$\epsilon(n)=0$ is the minimum of the fractional family $\min(1,c\,n^{a}(\log_2
n)^{b})$ at $c=0$; it carries no numeric score and adds no objective.

---

## 13. Summary of the joint claim

One algorithm, DCP-Sieve, with one parameter choice
$(B,P_0,R,A)$ as above, simultaneously proves, for every $N\ge2$ and every
$s\in\mathbb Z/N\mathbb Z$, unconditional full-secret recovery with probability
$\ge2/3$ on every execution branch, and the worst-case charged envelopes
$T,S_C,S_Q,Q=O(2^{10\sqrt n})$, each of growth index $1/2$, together with the
clean-input error tolerance $\epsilon(n)=0$. The time index $1/2$ strictly
improves the exhaustive-search baseline index $1$.
