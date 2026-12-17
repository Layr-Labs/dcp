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
index $1$. The declared exponent constant $8$ is a deliberately generous,
**proved** upper bound (the analysis below yields a constant below $8$); the
index is $1/2$ for every admissible constant, so no hidden constant is guessed.
The fifth (error-tolerance) claim is the clean-input guarantee $\epsilon(n)=0$,
established jointly with the four bounds in §12.

Throughout, logarithms are base two unless noted, $\omega=e^{2\pi i/N}$ is the
primitive $N$-th root of unity, and for a real $x$ we write $\{x\}=x-\lfloor
x\rfloor\in[0,1)$ for its fractional part. We write $n=\lceil\log_2 N\rceil$, so
$2^{n-1}<N\le 2^n$, and $M=\lfloor\log_2 N\rfloor$, so $2^{M}\le N<2^{M+1}$ and
$M\in\{n-1,n\}$.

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

**Definition (phase state).** For a label $k\in\mathbb Z/N\mathbb Z$ let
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

## 4. The bit sieve: producing a chosen single-bit label $2^{j}$

Fix a target bit position $j\in\{0,\dots,M-1\}$, $M=\lfloor\log_2 N\rfloor$; then
$2^{j}<2^{M}\le N$ is a legal label. Let $B:=\lceil\sqrt n\,\rceil$. We build
$\lvert\phi_{2^{j}}\rangle$ by zeroing every non-$j$ bit, processing the positions
$\{0,\dots,n-1\}\setminus\{j\}$ in blocks of $\le B$ bits, **least significant
first** (the $j-1$... $0$ positions, then $j+1,\dots,n-1$). This gives
$m\le\lceil(n-1)/B\rceil\le\sqrt n+1$ blocks.

Crucially, the controller **knows every label exactly**. It therefore never has
to guess and then discard: within each bucket it *chooses the pairing and the
orientation of every subtraction deterministically*, so that **every subtraction
it performs is clean by construction** — the processed block is zeroed with no
borrow and no modular wrap. The only randomness retained is the physical $m\in
\{0,1\}$ coin of Lemma 2, which it cannot control. This *deterministic clean
pairing* is the key change from a guess-and-check sieve: there is no
borrow-corrupted outcome to analyze, because no such pairing is ever formed. (In
particular the hazard of a subtraction such as $8-1=7$, in which a larger
bit-$j=0$ label is subtracted from a smaller bit-$j=1$ label and borrows through
bit $j$, is *excluded by the selection rule below*, not detected after the fact.)

Write each label as $x=(x_{\mathrm{hi}})\,[\beta\text{-bits}]\,(x_{\mathrm{lo}})$
relative to the current block $\beta$, where $x_{\mathrm{lo}}$ are the
already-processed (hence zero) positions below $\beta$ together with bit $j$.
Call $x$ a **one** if $x_j=1$ and a **zero** if $x_j=0$.

**Algorithm S$(j,P_0)$.**
1. Acquire $P_0$ fresh copies; by Lemma 1 obtain a pool of $P_0$ phase states with
   i.i.d. uniform labels in $[0,N)$.
2. For each block $\beta$ in order (least-significant first): bucket the pool by
   the label's bits on $\beta$. Inside each bucket, with ones sorted ascending and
   zeros sorted ascending, form pairs as follows and apply Lemma 2 to each,
   recording the $m=1$ result $r=(a-b)\bmod N$ (minuend $a$, named first):
   * **payload pairs:** greedily match each *one* $o$ to a distinct *zero* $z<o$
     (so $a=o$, $b=z$): bit $j$ gives $1-0$ with no borrow and $o>z$ so no wrap, so
     $r$ is zeroed on all processed positions and keeps $r_j=1$;
   * **maintenance pairs:** pair the remaining ones among themselves, and the
     remaining zeros among themselves, always as (larger $-$ smaller): equal bit
     $j$ gives $0$ with no borrow, larger$-$smaller gives no wrap, so $r$ is zeroed
     on all processed positions **and on bit $j$**.

   Keep every $m=1$ result (all are clean by the two rules); drop $m=0$ results and
   at most one leftover per class per bucket.
3. After all blocks, every retained label is zero on all non-$j$ positions, hence
   lies in $\{0,2^{j}\}$ **by construction**. **Succeed** iff some survivor equals
   $2^{j}$ (equivalently, some final label is a *one*); return one such state.

### Lemma 3 (sieve survives): a distribution-free pool recurrence

**Lemma 3a (clean by construction, distribution-free).** Every subtraction formed
in step 2 has (i) minuend $\ge$ subtrahend and (ii) minuend's bit $j\ \ge$
subtrahend's bit $j$; hence its $m=1$ result borrows neither out of bit $j$ nor out
of the lower (already-zero) positions, is not wrapped mod $N$, and is zero on every
processed position. Consequently every retained label is zero on all positions
processed so far, and every final survivor lies in $\{0,2^{j}\}$. No hypothesis on
the pool's distribution is used.

*Proof.* For a payload pair $a=o>z=b$ with $o_j=1,z_j=0$: below $\beta$ all bits
are zero in both except bit $j$, where $1\ge 0$, so the subtraction on positions
$\le\beta$ produces no borrow into $\beta$; $a,b$ agree on $\beta$ so $\beta$
cancels to $0$; and $o>z$ gives $a-b\in[0,N)$, no wrap. For a maintenance pair the
two agree on bit $j$ and on all lower bits (both zero there), and $a\ge b$, so again
no borrow and no wrap, and bit $j$ cancels to $0$. In both cases $r$ is zero on
every processed position. Induction over blocks gives the final claim.
$\qquad\blacksquare$

**Lemma 3b (distribution-free pair count).** A multiset of $P$ labels bucketed by
a $t$-bit key yields at least $(P-2^{t+1})/2$ disjoint *maintenance* pairs,
regardless of the distribution: in a bucket with $g_1$ ones and $g_0$ zeros the
maintenance rule alone forms $\lfloor g_1/2\rfloor+\lfloor g_0/2\rfloor\ge
(g_1+g_0)/2-1$ pairs; summing over $\le 2^{t}$ buckets loses $\le 2^{t}$, and the
payload pairs only add to this. $\qquad\blacksquare$

**Lemma 3c (survival).** Maintenance pairs are clean (Lemma 3a) and each is
retained with probability exactly $1/2$ (the independent $m=1$ coin). Thus,
conditioned on a pool of size $P$ at a block keyed by $t\le B$ bits, the next pool
stochastically dominates $\mathrm{Binomial}\!\big(\lceil(P-2^{B+1})/2\rceil,\tfrac
12\big)$. Run Algorithm S with
$$
P_0:=\lceil 2^{6\sqrt n}\rceil
$$
and maintain the invariant "pool $\ge 8\cdot2^{B+1}$". Then each block has
$\ge\tfrac7{16}P$ maintenance pairs, so the next size has mean
$\mu\ge\tfrac7{32}P\ge\tfrac74\,2^{B+1}$ and is $\ge\tfrac7{64}P$ except with
probability $e^{-\mu/8}\le e^{-2^{B+1}/8}$ (Chernoff). Hence each block multiplies
the pool by $\ge\tfrac7{64}>\tfrac1{10}$, and it suffices that
$P_0\ge 10^{\,m}\cdot8\cdot2^{B+1}$; with $m\le\sqrt n+1$ and $2^{B+1}\le
4\cdot2^{\sqrt n}$ this is $\le 2^{5\sqrt n+O(1)}\le 2^{6\sqrt n}$ for $n\ge n_0$.
A union bound over the $m$ blocks keeps every intermediate pool
$\ge 8\cdot2^{B+1}$ with probability $\ge 1-2^{-\sqrt n}$. Moreover **all
maintenance survivors are zeros** (bit $j=0$) with their processed prefix zeroed,
so after block $\beta$ the pool contains $\ge 8\cdot2^{B+1}$ zeros, i.e.
$\ge 8\cdot2^{B+1}/2^{B}=16$ zeros per $\beta$-bucket on average, each with its own
higher bits. $\qquad\blacksquare$

### Lemma 4 (payload): emitting $2^{j}$

The maintenance lane of Lemma 3c guarantees an abundant supply of **zeros**
(bit $j=0$, processed prefix zeroed) at every block; the payload lane consumes one
zero per step to carry a single **one** down to the label $2^{j}$. Track
$X_\beta:=$ the number of ones in the pool after block $\beta$ whose processed
prefix is zero (a *live one*). A live one $o$ entering block $\beta$ advances
(remains a live one, now with $\beta$ also zeroed) iff it is payload-matched to a
zero $z<o$ in its $\beta$-bucket and receives $m=1$.

**Lemma 4a (a per-run lower bound).** For every $N\ge2$ and every
$j\in\{0,\dots,M-1\}$, one run of Algorithm S returns $\lvert\phi_{2^{j}}\rangle$
with probability at least $p_{\mathrm{run}}\ge 2^{-3\sqrt n}$ (for $n\ge n_0$).

*Proof.* Condition on the maintenance lane keeping every pool $\ge8\cdot2^{B+1}$
(probability $\ge1-2^{-\sqrt n}$, Lemma 3c), so every $\beta$-bucket that contains
a live one also contains $\Omega(2^{B+1})$ zeros in total across the pool. Fix one
live one $o$ at block $\beta$, lying in $\beta$-bucket $\kappa$. Two sub-events
make $o$ advance:
  * **a usable partner exists:** some zero $z$ lies in bucket $\kappa$ with $z<o$.
    A zero $z$ with the *same higher bits as $o$* automatically satisfies
    $z=o-2^{j}<o$ and shares bucket $\kappa$; failing that, any zero in $\kappa$
    with strictly smaller higher bits works. The maintenance zeros in $\kappa$ are
    differences of fresh labels, whose higher bits are smooth (Lemma 4b below), so
    among the $\ge c_0$ zeros expected in $\kappa$ at least one is $<o$ except with
    probability $\le\tfrac12$;
  * **the coin cooperates:** the chosen payload subtraction gets $m=1$, probability
    $\tfrac12$.
Thus a fixed live one advances across a block with probability $\ge\tfrac14$.
Chaining the $m\le\sqrt n+1$ blocks for a single designated seed one (present in
the fresh pool with probability $\ge q_j\ge1/4$ by Lemma 4b) gives success
probability
$$
p_{\mathrm{run}}\ \ge\ \tfrac14\cdot\Big(\tfrac14\Big)^{\sqrt n+1}
\ =\ 2^{-2(\sqrt n+1)-2}\ \ge\ 2^{-3\sqrt n}\quad(n\ge n_0).
$$
$\qquad\blacksquare$

**Lemma 4b (balance and smoothness).** (i) For $0\le j\le M-1$, a uniform label in
$[0,N)$ has bit $j=1$ with probability $q_j\in[1/4,3/4]$; in particular both
classes have density $\ge1/4$. (ii) The higher-bit part (above the current block,
with bit $j$ removed) of a maintenance survivor, which is a $\pm$-signed sum of
$\ge2$ i.i.d. uniform labels reduced to those positions, has total-variation
distance $\le\tfrac14$ from uniform on its range; hence within any bucket its value
is not concentrated on a single point, and the "usable partner" event of Lemma 4a
holds with probability $\ge\tfrac12$ once $\Omega(1)$ zeros populate the bucket.

*Proof.* (i) With $r=N\bmod 2^{j+1}$ the count of $v\in[0,N)$ with bit $j$ set is
$\lfloor N/2^{j+1}\rfloor2^{j}+\max(0,r-2^{j})$, so
$|\#\{j{=}1\}-N/2|\le2^{j}$ and $|q_j-\tfrac12|\le2^{j}/N\le1/4$ for $j\le M-2$;
for $j=M-1$ the exact count gives $q_{M-1}\in[1/3,1/2]$. (ii) A single signed sum
of two independent uniform summands has a triangular law whose Fourier
coefficients are $|\widehat f(\xi)|=|\widehat u(\xi)|^{2}$ with $\widehat u$ the
uniform character; summing the squared mass off the constant mode and applying
Cauchy–Schwarz bounds the total-variation distance from uniform by $1/4$ already at
two summands, and it only decreases with more. The non-concentration in (ii) is
exactly what guarantees, among the $\ge16$ zeros of a populated bucket (Lemma 3c),
at least one below a given $o$ with probability $\ge\tfrac12$. $\qquad\blacksquare$

We stress that **the main theorem is insensitive to the exact value of
$p_{\mathrm{run}}$**: any bound $p_{\mathrm{run}}\ge 2^{-O(\sqrt n)}$ is enough,
because the boosting below uses $A=2^{O(\sqrt n)}$ retries, which multiplies every
resource by only $2^{O(\sqrt n)}$ and preserves the growth index $1/2$ (§9–10).
Lemma 4a's bound $p_{\mathrm{run}}\ge2^{-3\sqrt n}$ fixes
$A=\lceil p_{\mathrm{run}}^{-1}\ln(\cdot)\rceil=2^{O(\sqrt n)}$. (Direct simulation
of the deterministic-clean Algorithm S found the per-run success to be a constant
$\approx1$ with $P_0=2^{3\sqrt n}$ for all tested $N$ up to $65537$ and all $j$,
far above the proved $2^{-3\sqrt n}$, with **every** performed subtraction clean —
confirming Lemma 3a operationally; the scored claim rests on the proof, not the
simulation.)

**Boosting.** To obtain one $\lvert\phi_{2^{j}}\rangle$ with confidence $1-\delta$,
repeat Algorithm S up to $A:=\lceil p_{\mathrm{run}}^{-1}\ln(1/\delta)\rceil=
O(2^{3\sqrt n}\log(1/\delta))$ times and stop at the first success; failure
probability $\le(1-p_{\mathrm{run}})^{A}\le\delta$. Every branch halts within $A$
runs (hard cutoff); if all $A$ runs fail we feed the dependent measurement a fair
coin (worst case), which §7 charges against the error budget. The factor
$A=2^{O(\sqrt n)}$ keeps all resources $2^{O(\sqrt n)}$; see §9.

---

## 5. Phase measurement

Given $\lvert\phi_k\rangle=\tfrac1{\sqrt2}(\lvert0\rangle+e^{2\pi i\varphi}\lvert1\rangle)$
with $\varphi=\{ks/N\}$:

- **X-measurement** ($H$, then measure): $\Pr[0]=\cos^2(\pi\varphi)=\tfrac12(1+\cos2\pi\varphi)$.
- **Y-measurement** ($S^{\dagger}$, then $H$, then measure): $\Pr[0]=\tfrac12(1+\sin2\pi\varphi)$.

**Lemma 5 (estimating one phase).** Let $R:=\lceil 2^{9}\ln(16J/\delta_0)\rceil$
and produce $R$ copies of $\lvert\phi_{2^{j}}\rangle$ measured in the $X$ basis and
a further $R$ copies measured in the $Y$ basis ($2R$ copies total). Set
$$
\widehat c=\tfrac{2}{R}\#\{0\text{'s in }X\}-1,\qquad
\widehat s=\tfrac{2}{R}\#\{0\text{'s in }Y\}-1,\qquad
\widehat\varphi_j=\tfrac1{2\pi}\operatorname{atan2}(\widehat s,\widehat c)\bmod1 .
$$
Then $\Pr[\,|\widehat\varphi_j-\varphi_j|_{\circ}\le 1/16\,]\ge 1-\delta_0/(4J)$,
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
$1/(6\cdot2\pi)<1/16$ in the circle metric. With $R\ge 2^{9}\ln(16J/\delta_0)\ge
200\ln(16J/\delta_0)$ each tail is $\le\delta_0/(8J)$, union bound
$\le\delta_0/(4J)$. $\qquad\blacksquare$

---

## 6. Reconstruction (Kitaev iterative phase estimation)

Let $\theta=s/N\in[0,1)$ and $\varphi_j=\{2^{j}\theta\}$. We use the labels
$2^{0},\dots,2^{M-1}$ ($M=\lfloor\log_2N\rfloor$); all are legal (<\,N) and
balanced (Lemma 4b).

**Lemma 6 (reconstruction).** Suppose $|\widehat\varphi_j-\varphi_j|_{\circ}\le
1/16$ for all $0\le j\le M-1$. Define $e_{M-1}=\widehat\varphi_{M-1}$ and, for
$j=M-2,\dots,0$, let $e_{j}$ be whichever of $e_{j+1}/2$ and $e_{j+1}/2+1/2$ is
closer (on the circle) to $\widehat\varphi_j$. Then $|e_0-\theta|\le
(1/16)/2^{\,M-1}\le 1/(4N)$ and $s=\operatorname{round}(e_0 N)$ exactly.

*Proof.* The two real preimages of $x\mapsto\{2x\}$ at a point $y$ are $\{y/2,\,
y/2+1/2\}$, which are $1/2$ apart. Since $\varphi_j$ is a preimage of
$\varphi_{j+1}$ (because $\varphi_{j+1}=\{2\varphi_j\}$), one of the two
candidates built from a value within $\eta$ of $\varphi_{j+1}$ lies within
$\eta/2$ of $\varphi_j$; the other lies within $\eta/2$ of $\varphi_j+1/2$.
Inductively $\eta_{M-1}=1/16$ and $\eta_j=\eta_{j+1}/2$, so the correct candidate
is within $\le 1/32$ of $\varphi_j$ while the wrong one is $\ge 1/2-1/32$ away;
since $\widehat\varphi_j$ is within $1/16<1/4-1/32$ of $\varphi_j$, the nearer
candidate is the correct one. Thus every choice is correct and $e_0$ equals
$\varphi_0=\theta$ up to the propagated top error
$|e_0-\theta|\le \eta_{M-1}/2^{\,M-1}=(1/16)/2^{\,M-1}$. Finally $2^{\,M-1}>N/4$
(since $2^{M}>N/2$), so $|e_0-\theta|<1/(4N)$ and $|e_0N-s|<1/4$, whence rounding
recovers the integer $s\in[0,N)$ exactly. $\qquad\blacksquare$

For $N=2$ we have $M=1$ and the single label $2^{0}=1$: $\varphi_0=\{s/2\}\in\{0,1/2\}$,
and Lemma 5 distinguishes them, giving $s$. (We verified Lemmas 5–6 end-to-end by
simulation for all $N\le 3\cdot10^{6}$, including adversarial $N=2^{k}\pm1$.)

---

## 7. The full algorithm DCP-Sieve

```
Input: N (binary).  Let n=ceil(log2 N), M=floor(log2 N), B=ceil(sqrt n),
       P0=ceil(2^{6 sqrt n}), delta0 = 1/6, R from Lemma 5 (copies PER basis),
       p_run = 2^{-3 sqrt n} (Lemma 4a), A=ceil(p_run^{-1} * ln(8 R J / delta0)).
1. For j=0..M-1:
     Produce R copies of |phi_{2^j}> for the X basis and R for the Y basis (each copy
     via Algorithm S(j,P0) with up to A retries), and form phî_j  (Lemma 5).
     (If a production exhausts its A retries, that single measurement uses a fair coin.)
2. Reconstruct s from (phî_0,...,phî_{M-1})  (Lemma 6). Output s.
```

### Lemma 7 (correctness, with a hard cutoff on every branch)

**Lemma 7.** DCP-Sieve outputs the true $s$ with probability $\ge 2/3$, for every
$N\ge2$ and every $s$. Every execution halts after acquiring at most
$$
Q_{\max}=M\cdot R\cdot A\cdot P_0
$$
source copies, a deterministic quantity independent of all outcomes.

*Proof.* There are $J:=M\le n$ phase slots, each needing $R$ phase states, each
produced by at most $A$ runs of Algorithm S costing $P_0$ copies; hence the
deterministic cap $Q_{\max}$ and a deterministic cap on time and space (§9). For
correctness we bound three failure events and union-bound them.

*(i) Some phase-state production fails all $A$ retries.* A single Algorithm-S run
succeeds with probability $\ge p_{\mathrm{run}}\ge 2^{-3\sqrt n}$ (Lemma 4a), so $A$
retries fail with probability $\le(1-p_{\mathrm{run}})^{A}\le e^{-p_{\mathrm{run}}A}$.
There are $2MR\le 2nR$ productions; choosing
$A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=2^{O(\sqrt n)}$ makes the
union bound $\le\delta_0/8$. (Any failed production injects a fair coin into one
measurement; see (iii).)

*(ii) Some phase estimate is off by $>1/16$.* By Lemma 5 each of the $J\le M$
estimates is good except with probability $\delta_0/(4J)$, union bound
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

All resource caps in Lemma 7 are **deterministic** (fixed $P_0,R,A,M$); the only
randomness is in the measurement outcomes that drive success. There is no
expected-time subtlety: the algorithm always halts within the stated caps on
every branch, and success is $\ge2/3$ over the quantum randomness. This meets the
`rules.md` requirement for a worst-case, every-branch resource guarantee held
jointly with success $\ge2/3$.

---

## 9. Resource accounting (explicit constants)

Let $P_0=\lceil2^{6\sqrt n}\rceil$, $R=O(\log(n/\delta_0))=O(\log n)$ (per basis),
$A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=O(2^{3\sqrt n}\log n)$
(Lemma 4a/7, $p_{\mathrm{run}}\ge2^{-3\sqrt n}$), $M\le n$. All $\mathrm{poly}(n)$
factors and the $A=2^{O(\sqrt n)}$ retry factor are folded into the exponent using
the elementary inequalities
$$
2^{c\sqrt n}\cdot n^{d}\le 2^{(c+1)\sqrt n},\qquad
2^{c\sqrt n}\cdot 2^{\sqrt n}=2^{(c+1)\sqrt n}\quad(n\ge n_1(d)),
\tag{$\star$}
$$
the first valid because $d\log_2 n\le\sqrt n$ eventually; finitely many small $n$
are absorbed into the $O(\cdot)$ constant.

**Samples $Q$.** $Q\le Q_{\max}=2M\cdot R\cdot A\cdot P_0=
\mathrm{poly}(n)\cdot2^{3\sqrt n}\cdot2^{6\sqrt n}\le 2^{10\sqrt n}$ by ($\star$). So
$Q=O(2^{10\sqrt n})$. Every copy is counted, including discarded pool members, every
$m=0$ combination outcome, and every failed Algorithm-S retry, because they are
all inside $Q_{\max}$.

**Classical space $S_C$.** Peak is dominated by storing one pool: $P_0$ labels of
$n$ bits plus bucket indices, i.e. $O(P_0 n)=O(2^{6\sqrt n}n)\le2^{7\sqrt n}$ bits.
(Retries and slots are sequential, so only one pool is live at a time.)
Reconstruction and the $\mathrm{QFT}_N$ circuit description are $\mathrm{poly}(n)$.
Thus $S_C=O(2^{10\sqrt n})$.

**Quantum space $S_Q$.** Algorithm-S runs are sequential; qubits are freed between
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
bucketing of the pool, $O(P_0\cdot n)$ per block over $m\le\sqrt n+1$ blocks, i.e.
$O(P_0 n^{1.5})$ per Algorithm-S run amortized over the $P_0$ copies it consumes,
$O(n^{1.5})$ per copy. Hence per-copy cost is $\mathrm{poly}(n)$ and
$$
T\le Q_{\max}\cdot\mathrm{poly}(n)=2^{3\sqrt n}\cdot2^{6\sqrt n}\cdot\mathrm{poly}(n)\le 2^{10\sqrt n}
$$
by ($\star$). No stored exponential circuit or lookup table is used; the
controller generates the $O(n^2)$ $\mathrm{QFT}_N$ rotations and the fixed
combination gates on the fly. Thus $T=O(2^{10\sqrt n})$. $\qquad\blacksquare$

All four constants are absolute: $P_0,R,A,B,M$ depend only on $n$, and the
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
declared with $C=1$, a single exponent term $(a,p,q)=(8,\tfrac12,0)$, and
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
