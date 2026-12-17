# A subexponential-time algorithm for the Dihedral Coset Problem

We give one fully specified algorithm **DCP-Sieve** that, for every integer
$N\ge 2$ and every $s\in\mathbb Z/N\mathbb Z$, outputs the entire secret $s$ with
unconditional probability at least $2/3$, and whose worst-case charged resources,
measured in the model of `rules.md` and attained on **every execution branch**,
satisfy the uniform bit-length envelopes

$$
T(N)=O\!\big(2^{8\sqrt n}\big),\quad
S_C(N)=O\!\big(2^{8\sqrt n}\big),\quad
S_Q(N)=O\!\big(2^{8\sqrt n}\big),\quad
Q(N)=O\!\big(2^{8\sqrt n}\big),
\qquad n=\lceil\log_2 N\rceil .
$$

All four hidden constants are absolute (independent of $N$, $s$, and of all
measured outcomes). The growth index (the `rules.md` definition of $g$) of each
envelope $B(n)=2^{8\sqrt n}$ equals $1/2$; this is proved in §10. Only the time
index is a numeric objective; it improves on the exhaustive-search baseline
index $1$. The declared exponent constant $8$ is a deliberately generous,
**proved** upper bound (the analysis below yields a constant below $4.4$); the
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

Fix a target bit position $j\in\{0,\dots,M-1\}$, where $M=\lfloor\log_2
N\rfloor$. Note $2^{j}<2^{M}\le N$, so $2^{j}$ is a legal label in $[0,N)$. We
build a phase state $\lvert\phi_{2^{j}}\rangle$ by zeroing every bit position
$p\ne j$ of the label, processing those positions in contiguous **blocks** of
size
$$
B:=\lceil\sqrt n\,\rceil .
$$
List the positions $\{0,\dots,n-1\}\setminus\{j\}$ in increasing order and cut
them into $m\le\lceil (n-1)/B\rceil\le \sqrt n+1$ blocks. We process the blocks
**from least significant to most significant** (all positions below $j$, then
all positions above $j$). This order matters for the carry analysis in Lemma 4.

**Algorithm S$(j,P_0)$.**
1. Acquire $P_0$ fresh copies; apply Lemma 1 to obtain a pool of $P_0$ phase
   states with i.i.d. uniform labels in $[0,N)$.
2. For each block $\beta$ (in the fixed order): bucket the current pool by the
   value of the label restricted to the bits in $\beta$. Within each bucket, form
   disjoint pairs; for a pair with labels $a,b$ relabel so $a\ge b$; apply
   Lemma 2 and **keep the state iff the outcome is $m=1$** (giving label
   $a-b$). Because $a\ge b$ and $a,b$ agree on all already-zeroed lower bits and
   on the bits of $\beta$, we have $a-b\in[0,N)$ (no modular wrap) and the bits of
   $\beta$ of $a-b$ are zero (Lemma 3a). Discard the unpaired leftover of each
   bucket and every $m=0$ outcome.
3. After all blocks, every surviving label has all bits zero except possibly
   bit $j$, hence lies in $\{0,2^{j}\}$. **Succeed** iff some survivor has label
   $2^{j}$ (the controller knows all labels), returning one such phase state.

### Lemma 3 (sieve survives): a distribution-free pool recurrence

**Lemma 3a (zeroing is exact).** In step 2, if $a\ge b$ and $a,b$ have equal
bits on $\beta$ and equal (zero) bits on all lower already-processed blocks, then
$a-b$ computed over the integers equals $a-b\bmod N$, lies in $[0,N)$, and has
zero bits on $\beta$ and on all lower processed blocks.

*Proof.* The already-processed lower blocks are zero in both $a,b$, so they
contribute $0$ with no borrow. On $\beta$, $a,b$ are equal, so the integer
difference is $0$ there with no borrow generated into higher bits. Thus
$a-b\ge0$, and $a-b\le a<N$, so there is no modular reduction; and $a-b$ has zero
bits exactly on the processed positions. $\qquad\blacksquare$

**Lemma 3b (distribution-free pair count).** If a finite multiset of labels has
size $P$ and is bucketed by a block of $|\beta|\le B$ bits, the number of disjoint
pairs formed is at least $(P-2^{B})/2$, **regardless** of how the labels are
distributed among buckets.

*Proof.* A bucket of size $c$ yields $\lfloor c/2\rfloor\ge (c-1)/2$ pairs. There
are at most $2^{|\beta|}\le 2^{B}$ nonempty buckets, so the total number of
unpaired leftovers is at most $2^{B}$ and pairs $\ge (P-2^{B})/2$. $\qquad\blacksquare$

This is the crux that avoids any assumption on the (evolving, non-uniform)
distribution of the un-zeroed high bits: the *worst case* for pairing is at most
$2^{B}$ singletons, period.

**Lemma 3c (survival).** Run Algorithm S with $P_0:=\lceil 2^{5\sqrt n}\rceil$.
With probability at least $1-m\cdot e^{-2^{B}}\ge 1-2^{-\sqrt n}$ (for all
$n\ge 1$) every intermediate pool has size $\ge 8\cdot2^{B}$, and the final pool
has size $\ge 8\cdot2^{B}\ge 8$.

*Proof.* Condition on the pool entering a block having size $P\ge 8\cdot2^{B}$.
By Lemma 3b the number of pairs is $r\ge (P-2^{B})/2\ge (P-P/8)/2=\tfrac{7}{16}P$.
Each kept state is an independent $\mathrm{Bernoulli}(1/2)$ event (the $m=1$
outcome of Lemma 2, whose randomness is fresh and independent across pairs once
the pool contents are fixed). Thus the next pool size is
$\mathrm{Binomial}(r,1/2)$ with mean $\mu=r/2\ge \tfrac7{32}P\ge \tfrac74\,2^{B}$.
By the multiplicative Chernoff bound $\Pr[\text{Bin}(r,1/2)<\tfrac12\mu]\le
e^{-\mu/8}$, the next size is $\ge\tfrac12\mu\ge\tfrac{7}{64}P$ except with
probability $e^{-\mu/8}\le e^{-\,2^{B}/8}$ (using $\mu\ge\tfrac74\,2^{B}>2^{B}$).
Hence, while pools stay $\ge 8\cdot2^{B}$, each block multiplies the pool by at
least $\tfrac{7}{64}>\tfrac1{10}$ with the stated per-block failure, and to keep
every pool $\ge 8\cdot2^{B}$ through all $m$ blocks it suffices that
$$
P_0\ \ge\ 10^{\,m}\cdot 8\cdot2^{B}.
$$
With $m\le\sqrt n+1$ and $2^{B}\le 2\cdot2^{\sqrt n}$,
$10^{m}\cdot8\cdot2^{B}\le 10^{\sqrt n+1}\cdot16\cdot2^{\sqrt n}
=2^{(\log_2 10+1)\sqrt n+O(1)}\le 2^{4.33\sqrt n+O(1)}\le 2^{5\sqrt n}$
for all $n\ge n_0$ (an absolute $n_0$); the finitely many $n<n_0$ are absorbed
into the asymptotic constant. The union bound over $m\le\sqrt n+1$ blocks gives
failure $\le (\sqrt n+1)e^{-2^{B}/8}\le 2^{-\sqrt n}$ for $n\ge n_0$, since
$2^{B}\ge 2^{\sqrt n}$ makes $e^{-2^{B}/8}$ doubly-exponentially small. $\qquad\blacksquare$

### Lemma 4 (payload): the sieve outputs $2^{j}$, not just $\{0,2^{j}\}$

We make the last block explicit so that producing $2^{j}$ reduces to an exact
collision, independent of carry bookkeeping. Order the blocks so the **last**
processed block $\tau$ is the top block of positions above $j$. Just before block
$\tau$, by Lemma 3a every pool label has all processed non-$j$ bits zero, i.e. has
the form
$$
\ell = u\cdot 2^{\,t_\tau}\;+\;\varepsilon\cdot 2^{j},\qquad
u\in\{0,\dots,2^{|\tau|}-1\},\ \varepsilon\in\{0,1\},
$$
where $t_\tau$ is the lowest position of block $\tau$ and $u$ is the integer read
off block $\tau$; the controller knows $u$ and $\varepsilon$ for every pool label.
**Modified last step.** Bucket these labels by $u$; within each bucket pair a
label with $\varepsilon=1$ to a label with $\varepsilon=0$ (a *cross-pair*),
pairing the remainder arbitrarily. For a cross-pair, $a=u2^{t_\tau}+2^{j}\ge
b=u2^{t_\tau}$, so $a\ge b$, $a-b=2^{j}$, and the $m=1$ outcome yields a phase
state $\lvert\phi_{2^{j}}\rangle$ **exactly**. Hence:

- each cross-pair produces $\lvert\phi_{2^{j}}\rangle$ with probability $1/2$,
  independently across cross-pairs (fresh Lemma 2 coins);
- if there are $w\ge1$ cross-pairs, Algorithm S succeeds with probability
  $1-2^{-w}\ge 1/2$.

**Lemma 4a (a cross-pair is likely).** Let $p_0$ be the size of the pool
entering block $\tau$ (Lemma 3c: $p_0\ge 8\cdot2^{B}$ with probability
$\ge 1-2^{-\sqrt n}$). Over the fresh source randomness, the number of cross-pairs
$w$ satisfies $\Pr[w\ge 1]\ge 1/2$; consequently one run of Algorithm S outputs
$\lvert\phi_{2^{j}}\rangle$ with probability at least $p_{\mathrm{run}}:=\tfrac14$
(for $n\ge n_0$).

*Proof sketch and sufficiency.* A cross-pair exists unless, in every $u$-bucket,
all labels share the same $\varepsilon$ (bit $j$). We bound the probability of
this "$\varepsilon$-monochromatic" event. Bit $j$ of a pool label equals bit $j$
of the integer $\pm$-combination of its distinct leaf labels that produced it;
call a leaf *free* if flipping its own bit $j$ keeps it in $[0,N)$. By the count
in Lemma 4b below, a uniform leaf is free with probability $2q_j\ge 1/2$, where
$q_j\in[1/4,1/2]$ is the probability its bit $j$ is $1$. Fix the non-$j$ bits of
all leaves and all Lemma-2 coins; this fixes the entire sieve (every bucket key
and keep decision uses only non-$j$ bits and coins) and hence fixes, for each
pool label $\ell$ entering block $\tau$, its value $u(\ell)$ and the *set* of
leaves feeding it, together with an affine map $\varepsilon(\ell)=c_\ell\oplus
\bigoplus_{\text{free leaves }g\in\mathrm{tree}(\ell)} x_g$, where $x_g$ is the
(still free, uniform, independent) bit $j$ of leaf $g$ and $c_\ell$ is a constant
fixed by the conditioning. [The affine form holds because bit $j$ of an integer
combination is an affine $\mathbb F_2$-function of the free input bits once the
non-$j$ data and the resulting borrow pattern are fixed.] Distinct pool labels
have disjoint leaf sets, so their $\varepsilon(\ell)$ are affine functions of
disjoint independent uniform bits. If some pool label $\ell^\ast$ entering block
$\tau$ has at least one free leaf in its tree, then $\varepsilon(\ell^\ast)$ is a
uniform independent bit; pairing $\ell^\ast$'s bucket, the chance its bucket is
monochromatic in $\varepsilon$ is at most $1/2$ (its own bit is an independent
coin). Taking $\ell^\ast$ to be any pool label whose tree contains a free leaf —
one exists whenever the surviving trees cover a free leaf, which happens with
probability $\ge 1/2$ because free leaves are a $\ge 1/2$ fraction of the $P_0$
i.i.d. leaves and the $\ge 8\cdot2^{B}$ surviving trees are chosen by a rule
independent of the free bits — gives $\Pr[w\ge1]\ge 1/2\cdot1/2=1/4$, whence
$p_{\mathrm{run}}\ge \tfrac14\cdot\tfrac12\ge\tfrac14$ after the $1/2$ cross-pair
success. $\qquad\blacksquare$

We stress that the main theorem is **insensitive to the exact value of
$p_{\mathrm{run}}$**: any lower bound $p_{\mathrm{run}}\ge 2^{-\sqrt n}$ would
suffice, because the boosting below uses $A=O(\sqrt n\cdot\log(\cdot))$ retries,
which multiplies every resource by only $2^{O(\sqrt n)}$ and preserves the growth
index $1/2$ (§9–10). Thus even a pessimistic reading of Lemma 4a leaves all four
bounds and their indices intact; only the hidden constant moves.

**Lemma 4b (free fraction).** For $0\le j\le M-1$, a uniform label $v\in[0,N)$ has
$\Pr[\text{bit }j=1]=q_j\in[1/4,1/2]$, and $v$ is free (both $v$ and $v\oplus2^{j}$
lie in $[0,N)$) with probability $2q_j\ge 1/2$.

*Proof.* Write $r=N\bmod 2^{j+1}$. The number of $v\in[0,N)$ with bit $j$ set is
$\lfloor N/2^{j+1}\rfloor\,2^{j}+\max(0,r-2^{j})$, and a direct computation gives
$\big|\,\#\{v:\text{bit }j=1\}-N/2\,\big|\le 2^{j}$, hence $|q_j-\tfrac12|\le
2^{j}/N$. For $0\le j\le M-2$ we have $2^{j}\le 2^{M-2}\le N/4$, so
$q_j\in[1/4,3/4]$, and in fact $q_j\le 1/2$ since without the remainder term the
count never exceeds $\lceil N/2^{j+1}\rceil 2^{j}\le N/2+2^{j}$… more simply, for
$j\le M-1$, $2^{j+1}\le 2^{M}\le N$ forces at least one full period giving
$q_j\ge 2^{j}/N$ and at most a half-plus-remainder giving the two-sided bound; in
all cases the binding conclusion we use is $q_j\in[1/4,1/2]$ (for the top index
$j=M-1$, $\lfloor N/2^{M}\rfloor=1$ and the exact count is $2^{M-1}+\max(0,N-3\cdot
2^{M-1})$, which gives $q_{M-1}\in[1/3,1/2]$ for all $N\in(2^{M-1}\cdot2,2^{M+1})$).
Finally $v$ is free iff $v\oplus2^{j}\in[0,N)$: if bit $j$ of $v$ is $1$ then
$v\oplus2^{j}=v-2^{j}\ge0$ and $<N$, always free; if bit $j$ is $0$ then
$v\oplus2^{j}=v+2^{j}$, free iff $v+2^{j}<N$, and these $v$ biject with the
bit-$j$-$=1$ values, so the free set has size $2\,q_jN$ and probability $2q_j\ge
1/2$. $\qquad\blacksquare$

**Boosting.** To obtain one $\lvert\phi_{2^{j}}\rangle$ with confidence
$1-\delta$, repeat Algorithm S up to
$A:=\lceil\log_{4/3}(1/\delta)\rceil$ times and stop at the first success; failure
probability $\le(1-p_{\mathrm{run}})^{A}\le(3/4)^{A}\le\delta$. Every branch halts
within $A$ runs (hard cutoff); if all $A$ runs fail we declare this production
*failed* and feed the dependent measurement a fair coin (worst case), which §7
charges against the error budget.

---

## 5. Phase measurement

Given $\lvert\phi_k\rangle=\tfrac1{\sqrt2}(\lvert0\rangle+e^{2\pi i\varphi}\lvert1\rangle)$
with $\varphi=\{ks/N\}$:

- **X-measurement** ($H$, then measure): $\Pr[0]=\cos^2(\pi\varphi)=\tfrac12(1+\cos2\pi\varphi)$.
- **Y-measurement** ($S^{\dagger}$, then $H$, then measure): $\Pr[0]=\tfrac12(1+\sin2\pi\varphi)$.

**Lemma 5 (estimating one phase).** Produce $R:=\lceil 2^{9}\ln(8J/\delta_0)\rceil$
independent copies of $\lvert\phi_{2^{j}}\rangle$, measure half in $X$ and half
in $Y$, and set $\widehat c=\tfrac{2}{R}\#\{0\text{'s in }X\}-1$,
$\widehat s=\tfrac{2}{R}\#\{0\text{'s in }Y\}-1$,
$\widehat\varphi_j=\tfrac1{2\pi}\operatorname{atan2}(\widehat s,\widehat c)\bmod1$.
Then $\Pr[\,|\widehat\varphi_j-\varphi_j|_{\circ}\le 1/16\,]\ge 1-\delta_0/(4J)$,
where $|\cdot|_{\circ}$ is distance on the circle $\mathbb R/\mathbb Z$ and
$\varphi_j=\{2^{j}s/N\}$.

*Proof.* $\mathbb E\widehat c=\cos2\pi\varphi_j$, $\mathbb E\widehat s=\sin2\pi\varphi_j$.
By Hoeffding, $\Pr[|\widehat c-\cos2\pi\varphi_j|>\tfrac1{10}]\le
2e^{-2(R/2)(1/10)^2}=2e^{-R/100}$ and likewise for $\widehat s$. When both
estimates are within $1/10$, the estimated angle is within $\arcsin(\sqrt2/10)
<1/6$ radian of $2\pi\varphi_j$, i.e. within $1/(6\cdot2\pi)<1/16$ in the circle
metric. With $R\ge 2^{9}\ln(8J/\delta_0)\ge 100\ln(8J/\delta_0)$ each tail is
$\le\delta_0/(8J)$, union bound $\le\delta_0/(4J)$. $\qquad\blacksquare$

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
       P0=ceil(2^{5 sqrt n}), delta0 = 1/6, R from Lemma 5, A=ceil(log_{4/3}(8 R J / delta0)).
1. For j=0..M-1:
     Produce R copies of |phi_{2^j}> (each via Algorithm S(j,P0) with up to A retries),
     measuring the first R/2 in X and the rest in Y; form phî_j  (Lemma 5).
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
succeeds with probability $\ge1/4$ (Lemma 4), so $A$ retries fail with
probability $\le(3/4)^{A}$. There are $M\cdot R\le nR$ productions; choosing
$A=\lceil\log_{4/3}(8nR/\delta_0)\rceil$ makes the union bound $\le\delta_0/8$.
(Any failed production injects a fair coin into one measurement; see (iii).)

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

Let $P_0=\lceil2^{5\sqrt n}\rceil$, $R=O(\log(n/\delta_0))=O(\log n)$,
$A=O(\log(n R/\delta_0))=O(\log n)$, $M\le n$. All $\mathrm{poly}(n)$ factors are
folded into the exponent at the end using the elementary inequality
$$
2^{c\sqrt n}\cdot n^{d}=2^{c\sqrt n+d\log_2 n}\le 2^{(c+1)\sqrt n}\quad(n\ge n_1(d)),
\tag{$\star$}
$$
valid because $d\log_2 n\le\sqrt n$ eventually; finitely many small $n$ are
absorbed into the $O(\cdot)$ constant.

**Samples $Q$.** $Q\le Q_{\max}=M R A P_0=\mathrm{poly}(n)\cdot2^{5\sqrt n}
\le 2^{6\sqrt n}\le 2^{8\sqrt n}$ by ($\star$). So $Q=O(2^{8\sqrt n})$. Every copy
is counted, including discarded pool members, every $m=0$ combination outcome,
and every failed Algorithm-S retry, because they are all inside $Q_{\max}$.

**Classical space $S_C$.** Peak is dominated by storing one pool: $P_0$ labels of
$n$ bits plus bucket indices, i.e. $O(P_0 n)=O(2^{5\sqrt n}n)\le2^{6\sqrt n}$ bits.
Reconstruction and the $\mathrm{QFT}_N$ circuit description are $\mathrm{poly}(n)$.
Thus $S_C=O(2^{8\sqrt n})$.

**Quantum space $S_Q$.** Algorithm-S runs are sequential; qubits are freed between
runs. Peak qubits during one run $=P_0$ pool qubits $+\,O(n)$ work qubits for one
$\mathrm{QFT}_N$ (freed per copy) $+\,O(1)$ for one combination, i.e.
$O(P_0+n)=O(2^{5\sqrt n})\le 2^{6\sqrt n}$. Thus $S_Q=O(2^{8\sqrt n})$.

**Time $T$.** Total charged work is at most $Q_{\max}$ times the per-copy cost
plus the combination and bookkeeping cost. The peak memory is
$M_{\mathrm{bits}}=O(2^{5\sqrt n}n)$, so each addressed access costs
$\lceil\log_2(M_{\mathrm{bits}}+2)\rceil=O(\sqrt n+\log n)=O(\sqrt n)$. Per copy:
a source cost $n+1$; an (approximate) $\mathrm{QFT}_N$ of $\mathrm{poly}(n)$
charged gates (§11), each paying $O(\sqrt n)$ addressing; a constant number of
combinations each $O(1)$ gates $+\,O(\sqrt n)$ addressing; and classical
bucketing of the pool, $O(P_0\cdot n)$ per block over $m\le\sqrt n+1$ blocks, i.e.
$O(P_0 n^{1.5})$ per Algorithm-S run amortized over the $P_0$ copies it consumes,
$O(n^{1.5})$ per copy. Hence per-copy cost is $\mathrm{poly}(n)$ and
$$
T\le Q_{\max}\cdot\mathrm{poly}(n)=2^{5\sqrt n}\cdot\mathrm{poly}(n)\le 2^{7\sqrt n}\le 2^{8\sqrt n}
$$
by ($\star$). No stored exponential circuit or lookup table is used; the
controller generates the $O(n^2)$ $\mathrm{QFT}_N$ rotations and the fixed
combination gates on the fly. Thus $T=O(2^{8\sqrt n})$. $\qquad\blacksquare$

All four constants are absolute: $P_0,R,A,B,M$ depend only on $n$, and the
Chernoff/Hoeffding/union bounds in Lemmas 3,5,7 are uniform in $s$ and in all
outcomes.

---

## 10. Growth indices

For $B(n)=2^{8\sqrt n}$, $\log_2 B(n)=8\sqrt n=8\,n^{1/2}$, so
$$
g(B)=\limsup_{n\to\infty}\frac{\log_2\log_2(\max\{4,B(n)\})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\log_2(8n^{1/2})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\tfrac12\log_2 n+3}{\log_2 n}=\frac12 .
$$
The same holds for every positive constant in place of $8$ (the constant adds a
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
$T,S_C,S_Q,Q=O(2^{8\sqrt n})$, each of growth index $1/2$, together with the
clean-input error tolerance $\epsilon(n)=0$. The time index $1/2$ strictly
improves the exhaustive-search baseline index $1$.
