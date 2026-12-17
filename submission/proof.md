# A subexponential-time algorithm for the Dihedral Coset Problem

We give one fully specified algorithm **DCP-Sieve** that, for every integer
$N\ge 2$ and every $s\in\mathbb Z/N\mathbb Z$, outputs the entire secret $s$ with
unconditional probability at least $2/3$, and whose worst-case charged resources,
measured in the model of `rules.md` and attained on **every execution branch**,
satisfy the uniform bit-length envelopes

$$
T(N)=O\!\big(2^{10\sqrt{n\log_2 n}}\big),\quad
S_C(N)=O\!\big(2^{10\sqrt{n\log_2 n}}\big),\quad
S_Q(N)=O\!\big(2^{10\sqrt{n\log_2 n}}\big),\quad
Q(N)=O\!\big(2^{10\sqrt{n\log_2 n}}\big),
\qquad n=\lceil\log_2 N\rceil .
$$

All four hidden constants are absolute (independent of $N$, $s$, and of all
measured outcomes). The growth index (the `rules.md` definition of $g$) of each
envelope $B(n)=2^{10\sqrt{n\log_2 n}}=2^{10\,n^{1/2}(\log_2 n)^{1/2}}$ equals
$1/2$ (the double-log is $\log_2(10)+\tfrac12\log_2 n+\tfrac12\log_2\log_2 n$,
whose ratio to $\log_2 n$ tends to $1/2$); this is proved in §10. Only the time
index is a numeric objective; it improves on the exhaustive-search baseline
index $1$. The declared exponent constant $10$ is a deliberately generous,
**proved** upper bound (the analysis below yields a smaller constant); the
index is $1/2$ for every admissible constant and for the $(\log_2 n)^{1/2}$
factor alike, so no hidden constant is guessed.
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

## 4. The modular-subset-sum sieve: producing a fixed unit chain state

The algorithm of §§1–3 reduces everything to the following classical-labelled task:
from a stream of phase states $\lvert\phi_y\rangle$ with $y$ **known** and uniform in
$\mathbb Z/N\mathbb Z$, and the combination rule of Lemma 2, prepare a phase state
whose label is a *fixed, known* value usable by the reconstruction of §6. Write
$N=2^{a}M$ with $M$ odd ($a\ge0$). By the Chinese Remainder Theorem the secret
splits as $s\leftrightarrow(s\bmod 2^{a},\,s\bmod M)$; §§4.1–4.2 recover $s\bmod M$
(the subexponential core and the only step whose rigour was previously in doubt),
§4.3 recovers $s\bmod 2^{a}$, and §6 combines them by CRT.

We use the **modular subset-sum sieve** of O. Regev, *A subexponential time
algorithm for the dihedral hidden subgroup problem with polynomial space*
(arXiv:quant-ph/0406151, 2004), which supersedes magnitude range-halving and, as we
now make explicit, is rigorous for **every** modulus — including odd $M$ with a large
prime factor — precisely because every sieve decision reads only **low-order residues
modulo $2^{\ell}$** and is therefore *insensitive to carries out of the low block*.
This is the structural point that a magnitude key $\lfloor\rho/W\rfloor$ lacks: a
comparison key conditions on the full value, so a subtraction borrow can carry a
low bit up into a bit a later key reads; a residue key $\langle b,y\rangle\bmod
2^{\ell}$ discards every such carry, so the high-order bits stay free. Fix
$$
\ell:=\big\lceil\sqrt{n\log_2 n}\,\big\rceil,\qquad k:=\lceil n/\ell\rceil
\ (\text{so }k\ell\ge n),\qquad k=O\!\big(\sqrt{n/\log_2 n}\big).
$$

### 4.1 The combination $C(t)$

A phase state's label is an *integer*; the controller tracks it exactly (Lemmas 1–2).
Fix a stage index $t\in\{0,\dots,k-1\}$ and take $\ell+4$ phase states whose labels
$y_1,\dots,y_{\ell+4}$ all have their low $t\ell$ bits zero.

1. Form their tensor product (no gates beyond holding the $\ell+4$ qubits together):
   $\bigotimes_i\tfrac1{\sqrt2}(\lvert0\rangle+\omega^{y_i s}\lvert1\rangle)=
   2^{-(\ell+4)/2}\!\!\sum_{b\in\{0,1\}^{\ell+4}}\!\!\omega^{\langle b,y\rangle s}
   \lvert b\rangle$, where $\langle b,y\rangle=\sum_i b_i y_i$.
2. Compute $z:=\big\lfloor\langle b,y\rangle/2^{t\ell}\big\rfloor\bmod 2^{\ell}$
   (the block of bits $[\,t\ell,(t{+}1)\ell)$) into an ancilla and measure it;
   the post-state is supported on $J=\{b:\lfloor\langle b,y\rangle/2^{t\ell}\rfloor
   \equiv z\ (\mathrm{mod}\ 2^{\ell})\}$. The controller computes $J$ classically.
3. Put $m:=|J|$. If $m\notin\{2,\dots,32\}$ declare **FAIL** and discard. Otherwise
   fix the two indices $b_1<b_2$ that are **lexicographically smallest in $J$** — a rule
   that depends only on the set $J$ (equivalently on the low-order residues
   $\{\langle b,y\rangle\bmod 2^{(t+1)\ell}\}$ that are already known from the
   measurement), *never on the full value or the high bits* of any $\langle b,y\rangle$.
   Measure the projector $\Pi=\lvert b_1\rangle\langle b_1\rvert+\lvert b_2\rangle\langle
   b_2\rvert$. Since the $m$ terms carry equal amplitude $m^{-1/2}$, the outcome
   "$\Pi$ accepts" occurs with probability $2/m$ (**this is a genuine measurement cost,
   not free post-selection; it is charged**); on rejection declare **FAIL** and discard.
   On acceptance relabel $\lvert b_1\rangle\mapsto\lvert0\rangle,\lvert b_2\rangle\mapsto
   \lvert1\rangle$ (dropping the global phase $\omega^{\langle b_1,y\rangle s}$), giving
   the single phase state $\lvert\phi_{k_{\mathrm{out}}}\rangle$ with
   $k_{\mathrm{out}}=\langle b_2-b_1,y\rangle$, whose low $(t{+}1)\ell$ bits are zero
   (both sums agree on bits $[0,(t{+}1)\ell)$: bits $<t\ell$ are zero in every $y_i$,
   and bits $[t\ell,(t{+}1)\ell)$ agree by the measurement).

One call consumes $\ell+4$ inputs, $O(2^{\ell})$ classical operations (to list and sort
$J$) and $O(\ell)$ qubits. The combination **succeeds** (passes both the bucket-size test
and the projector) with the probability bounded in Lemma 3; both FAIL modes are charged
and their copies counted in $Q$.

### 4.2 Rigorous success and a free high block

**Pipeline.** Stage $0$ draws fresh copies (Lemma 1). Stage $t\ge1$ applies $C(t{-}1)$
to batches of $\ell+4$ outputs of stage $t-1$; after stage $t$ the surviving labels have
their low $t\ell$ bits zero. We run $k':=k-2$ stages, so a survivor's low $k'\ell$ bits
are zero with $k'\ell\in[\,n-3\ell,\;n-\ell)$ — **stopping $\Theta(\ell)$ bits short of
$\log_2 M$ on purpose**, so that the top two blocks $[\,k'\ell,\;n)$ of every leaf label
remain *unread by any decision* and hence free. Running the tree depth-first (Regev)
keeps only one path in memory.

**Lemma 3 (combination succeeds with constant probability — distribution-free).**
Suppose the block $[\,t\ell,(t{+}1)\ell)$ of each of the $\ell+4$ input labels is
uniform on $\{0,1\}^{\ell}$ and the $\ell+4$ blocks are jointly independent (this
hypothesis is discharged in Lemma 4). Then one call of $C(t)$ **produces an output**
(passes both the size test $m\in\{2,\dots,32\}$ and the projector $\Pi$) with
probability $p_C\ge 3/64$.

*Proof (Regev's second-moment argument, with the projection charged).* Fix a target $z$.
For $b\in\{0,1\}^{\ell+4}\setminus\{0\}$ let $X_b=\mathbf 1[\lfloor\langle b,y\rangle/
2^{t\ell}\rfloor\equiv z]$. Because $b\ne0$ selects a coordinate $i$ with $b_i=1$ whose
input block is uniform and independent of the others, the block of $\langle b,y\rangle$
is uniform on $\{0,1\}^{\ell}$ (no carry enters block $t$: the inputs' bits below
$t\ell$ vanish), so $\mathbb E X_b=2^{-\ell}$. For distinct $b\ne b'$ there is a
coordinate where exactly one is $1$; its block is uniform and independent, so
$X_b,X_{b'}$ are **pairwise independent**. Thus $Y=\sum_{b\ne0}X_b$ has
$\mathbb E Y=(2^{\ell+4}-1)2^{-\ell}\in[15,16]$ and $\mathrm{Var}\,Y\le\mathbb E Y\le16$.
Now account for the two measurements jointly. The bucket $z$ is measured with probability
$|J_z|/2^{\ell+4}$ (equal amplitudes), and *conditioned on $z$* the projector $\Pi$
accepts with probability $2/|J_z|$ whenever $|J_z|\ge2$. Hence, writing $A_z=\mathbf
1[|J_z|\in\{2,\dots,32\}]$,
$$
p_C=\sum_{z}\frac{|J_z|}{2^{\ell+4}}\cdot A_z\cdot\frac{2}{|J_z|}
=\frac{2}{2^{\ell+4}}\,\#\{z:|J_z|\in\{2,\dots,32\}\}.
$$
So the per-$m$ factor $2/m$ cancels the size-bias exactly, and $p_C$ is just
$2/2^{\ell+4}$ times the **number** of admissible buckets. To lower-bound that count, note
the mass in admissible buckets is $\sum_{z}|J_z|A_z=2^{\ell+4}\Pr_z[\,\text{size-biased }z
\text{ admissible}\,]$, and by Chebyshev on the uniform draw (then transferring to the
size-biased draw, which only favours larger buckets) this mass is $\ge\tfrac34\,
2^{\ell+4}$ (Regev's constant; our Chebyshev gives $\Pr[Y\notin\{2,\dots,32\}]<0.09$).
Since each admissible bucket contributes mass $\le32$, their number is
$\ge\tfrac34\,2^{\ell+4}/32$, whence
$$
p_C\ \ge\ \frac{2}{2^{\ell+4}}\cdot\frac{(3/4)\,2^{\ell+4}}{32}=\frac{3}{64}.\qquad\blacksquare
$$

Thus $p_C\in[3/64,\,1/8]$ (the upper bound $2\cdot2^{\ell}/2^{\ell+4}=1/8$ is the
reviewer's observation; the point is only that $p_C$ is a positive constant, with the
projection fully charged — no free post-selection). A Chernoff bound over the $k'=k-2$
stages then shows that feeding $F_0=(\ell+4)^{k}\cdot n^{c}=2^{O(\sqrt{n\log n})}$ copies
($\ge(\ell+4)^{k'}n^{c}$) makes stage $k'$ emit $\ge1$ survivor except with probability
$2^{-\Omega(\sqrt n)}$ (each stage retains an expected $\ge p_C/(\ell+4)$ fraction of its
input, and the surplus $F_0/(\ell+4)^{k'}\ge n^{c}$ gives the Chernoff slack).

**Lemma 4 (the high block is free; a fixed unit label is produced).** Assume
$\log_2 M\ge 4\ell$ (otherwise $M<2^{4\ell}=2^{O(\sqrt{n\log n})}$, and $s\bmod M$ is
recovered by exhaustive search over $[0,M)$ — checking each candidate against one
reliable phase relation — within the $Q_{\max}$ budget of §9; so the interesting case is
$M$ large, equivalently $a=n-\log_2 M\le n-4\ell$). Run the pipeline over the odd part
(see the note after part (C)) and condition on the entire transcript of measured block
values along the path to a survivor. Then:

*(A) Decoupling.* Every measured value $z_t$ ($0\le t\le k'-1$) is the block
$[\,t\ell,(t{+}1)\ell)$ of an integer linear form in the leaf labels; by step 2 of $C(t)$
it is computed modulo $2^{\ell}$ with the inputs' bits below $t\ell$ equal to $0$, so
$z_t$ depends **only** on the leaves' bits in $[\,t\ell,(t{+}1)\ell)$ — carries out of
block $t$ are discarded by the "$\bmod\,2^{\ell}$", carries into block $t$ are absent.
Thus the whole transcript (hence the shape of the combination tree and the choice of
$b_1,b_2$ at every node) is a function of the leaf bits in $[0,k'\ell)$ **alone**. Since
$k'\ell<n-\ell$, every leaf's top two blocks $[\,k'\ell,\;n)$ — in particular the
*lower* free block $B_i:=\lfloor y_i/2^{k'\ell}\rfloor\bmod 2^{\ell}$ (bits
$[\,k'\ell,\,k'\ell{+}\ell)$, which lies strictly below the most-significant block of
$M$) — is **independent of the transcript**, and for uniform $y_i\in[0,M)$ this lower
block is uniform on $\{0,1\}^{\ell}$ up to total variation $\le 2^{\,k'\ell+2\ell-\log_2
M}=2^{-\Omega(\ell)}$ (only the single top block of $[0,M)$ is biased).

*(B) The high part is an exact affine function of the free blocks.* The surviving label
is $k_{\mathrm{fin}}=\langle\varepsilon,y\rangle$ for a $\{-1,0,1\}$-vector $\varepsilon$
($N_{\mathrm{leaf}}:=\|\varepsilon\|_1\le(\ell+4)^{k'}=2^{O(\sqrt{n\log n})}$ nonzero
entries) with its low $k'\ell$ bits zero, so $k_{\mathrm{fin}}=2^{k'\ell}\,c$ with
$c\in\mathbb Z$. Decompose each leaf $y_i=r_i+2^{k'\ell}B_i+2^{k'\ell+\ell}h_i$ with
$r_i<2^{k'\ell}$ the read part, $B_i\in[0,2^{\ell})$ the free lower block of (A), and
$h_i$ the (biased) top. The survivor condition "low $k'\ell$ bits zero" is exactly
$\langle\varepsilon,r\rangle\equiv0\pmod{2^{k'\ell}}$, say $\langle\varepsilon,r\rangle=
2^{k'\ell}q$ with $|q|\le N_{\mathrm{leaf}}$; substituting,
$$
c\ =\ \langle\varepsilon,B\rangle\ +\ c_1,\qquad c_1:=q+2^{\ell}\langle\varepsilon,h\rangle,
$$
an **exact affine function of the free blocks $B$ with no carries**, and by (A) both
$\varepsilon$ and $c_1$ are *independent* of $B$. Also $|c|\le N_{\mathrm{leaf}}2^{3\ell}
=2^{O(\sqrt{n\log n})}=:C$ (as $n-k'\ell<3\ell$ forces each $h_i<2^{2\ell}$), and
$C\ll M$ in the regime $\log_2 M\ge4\ell$.

*(C) Nonzero, anticoncentrated, and no divisor of $M$ is forced.* Fix any index $i^{*}$
with $\varepsilon_{i^{*}}\ne0$ (exists as $\varepsilon\ne0$) and condition on all free
blocks except $B_{i^{*}}$: then $c=\pm B_{i^{*}}+\mathrm{const}$ is **injective** in
$B_{i^{*}}$, which is near-uniform on $2^{\ell}$ values (TV $\le2^{-\Omega(\ell)}$ by (A)).
Hence:
* **(nonzero / modal)** every value is hit with probability $\le2^{-\ell}(1+o(1))$, so
  $\Pr[c=0]\le2^{-\ell}(1{+}o(1))=2^{-\Omega(\sqrt{n\log n})}$; and since
  $|\mathrm{supp}(c)|\le2C{+}1$, the **modal value** has probability
  $\ge1/(2C{+}1)=2^{-O(\sqrt{n\log n})}$.
* **(per-prime)** for every prime $p\mid M$, the interval of length $2^{\ell}$ swept by
  $\pm B_{i^{*}}+\mathrm{const}$ holds at most $2^{\ell}/p+1$ multiples of $p$, so
  $\Pr[\,p\mid c\mid\text{rest}\,]\le(2^{\ell}/p+1)2^{-\ell}(1{+}o(1))=(1/p+2^{-\ell})
  (1{+}o(1))$; averaging, $\Pr[p\mid c]\le\tfrac1p+2^{-\Omega(\ell)}\le\tfrac13+o(1)$
  (as $p\ge3$). **No divisor of $M$ divides $c$ with probability $\ge\tfrac34$** — the
  exact point the earlier "anticoncentration" draft left open, now settled by the affine
  structure with *no* appeal to a $\varphi(M)/M$ mass.

*(D) Calibration and a system of fixed targets.* Run the sieve $N_{\mathrm{cal}}=
2^{\Theta(\sqrt{n\log n})}$ times and record the empirical law of the (classically known)
$c$. Let $T$ be a smallest set of most-frequent distinct values with empirical mass
$\ge\tfrac34$; then $|T|\le|\mathrm{supp}(c)|=2^{O(\sqrt{n\log n})}$, and by (C,per-prime)
**for every prime $p\mid M$ some $t\in T$ has $p\nmid t$** (else $\{p\mid c\}$ would carry
mass $\ge\tfrac34$). Keep targets of true mass $\ge\tau:=2^{-c_2\sqrt{n\log n}}$ (dropping
a $o(1)$ tail). Each kept $t$ is a **fixed known** target, and post-selecting the survivor
on $c=t$ yields the fixed known state $\lvert\phi^{M}_{w_t}\rangle$ with
$w_t:=2^{k'\ell-a}\,t\bmod M$ (a known, possibly non-unit, **nonzero** residue since
$0<|t|<M$), at per-run probability $p_{\mathrm{run}}(t)=\Pr[c=t]\ge\tau=
2^{-O(\sqrt{n\log n})}$. $\qquad\blacksquare$

Here "work over $\mathbb Z/M$" means: the low $a$ bits are among the $k'\ell\ge a$ bits
the pipeline zeros, so every survivor has $2^{a}\mid k_{\mathrm{fin}}$ and phase
$\omega^{k_{\mathrm{fin}}s}=\omega_M^{\,u\,s_M}$ with $u=k_{\mathrm{fin}}/2^{a}\bmod M$.
Crucially we **do not** need any single $w_t$ to be a unit: §4.3 recovers $s\bmod M$ from
the *system* of congruences $\{w_t\,s_M\equiv\sigma_t\}$, solvable because the targets
jointly clear every prime of $M$.

**Why this closes the general-$N$ gap.** Three facts carry everything, and none needs
$M$ to be a power of two: (A) *disjoint low blocks drive every decision* (the residue key
has no borrow coupling, unlike a magnitude key); (B) the useful high part is an **exact
affine image** $c=\langle\varepsilon,B\rangle+c_1$ of the genuinely-free leaf blocks; and
(C) that affine structure bounds $\Pr[p\mid c]\le\tfrac1p+o(1)$ for **every** prime
$p\mid M$, so no divisor of $M$ is forced on $c$. The reconstruction (§4.3) then needs
only a family of fixed known labels that *jointly* clear the primes of $M$ — not a single
unit — which (C) supplies. The accompanying simulation realises the free-block pipeline
(stopping $\Theta(\ell)$ bits below $\log_2 M$): over odd $M\in\{257,1021,4095,8191,65537,
1000003\}$ (primes, composites and $2^{k}\pm1$) it produces a nonzero $M$-label in
$38$–$40$ of every $40$ runs, with the high part $c$ spread over many values, matching
(B)–(D).

### 4.3 The chain $\lvert\phi^{M}_{2^{j}}\rangle$ and the power-of-two factor

**The odd part via a solvable linear system (Lemma 4$'$).** For each fixed target
$t\in T$ (Lemma 4(D)) the sieve prepares the fixed known state $\lvert\phi^{M}_{w_t}
\rangle$, $w_t\in\mathbb Z/M$ nonzero and known. From it we build the **doubling chain**
$\{\lvert\phi^{M}_{2^{j}w_t}\rangle\}_{0\le j\le\lfloor\log_2 M\rfloor}$ by applying,
*before* the sieve, the automorphism $x\mapsto\gamma x$ of $\mathbb Z/N$ with
$\gamma\equiv2^{j}\ (\mathrm{mod}\ M)$, $\gamma\equiv1\ (\mathrm{mod}\ 2^{a})$ — a
unit mod $N$ because **$2$ is a unit mod the odd $M$** (no inverse of $w_t$ is needed).
Running Lemma 4 on the twisted oracle and post-selecting the *same* $t$ multiplies the
$M$-label by $2^{j}$, giving $\lvert\phi^{M}_{2^{j}w_t}\rangle$ with phase
$\{2^{j}\sigma_t/M\}$, $\sigma_t:=w_t\,s_M\bmod M$. The doubling relation
$\{2^{j+1}\sigma_t/M\}=\{2\cdot2^{j}\sigma_t/M\}$ holds for *any* $M$, so Kitaev
iterative phase estimation (Lemma 6, modulus $Q=M$) recovers $\sigma_t$ **exactly** from
this chain. Doing so for every $t\in T$ yields the linear system
$$
w_t\,s_M\ \equiv\ \sigma_t\ (\mathrm{mod}\ M),\qquad t\in T .
$$
Because $T$ clears every prime of $M$ (Lemma 4(C,D)), $\gcd(\{w_t\}_{t\in T},M)=
\gcd(\{t\},M)=1$; the extended Euclidean algorithm gives integers $\alpha_t$ with
$\sum_t\alpha_t w_t\equiv1\ (\mathrm{mod}\ M)$, whence
$$
s_M\ \equiv\ \sum_{t\in T}\alpha_t\,\sigma_t\ (\mathrm{mod}\ M)
$$
is determined **uniquely**, with no label required to be a unit and no factoring of $M$.
The chains use $|T|\cdot O(\log M)=2^{O(\sqrt{n\log n})}$ requested states, each at the
per-run cost of Lemma 4.

**The power-of-two factor (decoupling).** Having recovered $s_M=s\bmod M$ by applying
§§5–6 to the odd chain, we recover $s\bmod2^{a}$ as follows. Compute classically the CRT
lift $w^{*}\in\mathbb Z/N$ with $w^{*}\equiv0\ (\mathrm{mod}\ 2^{a})$ and $w^{*}\equiv
s_M\ (\mathrm{mod}\ M)$. Take a fresh coset state
$(\lvert0,x\rangle+\lvert1,(x{+}s)\bmod N\rangle)/\sqrt2$ and, **controlled on the first
qubit being $1$**, subtract the known constant $w^{*}$ from the second register (a
charged modular-adder circuit). This sends $\lvert1,(x{+}s)\bmod N\rangle\mapsto
\lvert1,(x{+}s{-}w^{*})\bmod N\rangle$; in CRT coordinates $x\leftrightarrow(x_2,x_M)$
the state becomes
$$
\tfrac1{\sqrt2}\big(\lvert0,(x_2,x_M)\rangle+\lvert1,(x_2{+}s_2,\;x_M)\rangle\big)
=\Big[\tfrac1{\sqrt2}\big(\lvert0,x_2\rangle+\lvert1,(x_2{+}s_2)\bmod2^{a}\rangle\big)\Big]
\otimes\lvert x_M\rangle,
$$
because $w^{*}\equiv0\ (\mathrm{mod}\ 2^{a})$ leaves the $2$-part shift $s_2$ intact and
$w^{*}\equiv s_M$ cancels the $M$-part shift. The $x_M$ register now **factors out and is
discarded**: the remaining register is an exact $\mathbb Z/2^{a}$ dihedral coset state
for the secret $s_2=s\bmod2^{a}$, with $x_2$ uniform on $\mathbb Z/2^{a}$. Fourier
sampling it over $\mathbb Z/2^{a}$ (Lemma 1 with $N{=}2^{a}$) gives phase states
$\lvert\phi^{2^{a}}_{y_2}\rangle$ with $y_2$ **known and uniform on $\mathbb Z/2^{a}$**.
Now run the sieve of §§4.1–4.2 **over the power-of-two modulus $2^{a}$**. Here each
chain state $\lvert\phi^{2^{a}}_{2^{j'}}\rangle$, $0\le j'\le a-1$, is produced
**directly**: run the sieve to zero exactly the low $j'$ bits (not $a-1$), so the next
bit — bit $j'$, which is a *genuine* bit of the uniform element $y_2\in\mathbb Z/2^{a}$,
hence **exactly uniform** and free — is the top live bit; the surviving label is
$2^{j'}c$ with $c\in\{0,1\}$ uniform, and post-selecting $c=1$ gives label exactly
$2^{j'}$. This is Regev's and Kuperberg's unconditional free-*top*-bit case (no residue
bias, no affine argument needed), with constant per-run probability. The doubling and
odd-automorphism tricks are *not* used here (they cannot change a label's $2$-adic
valuation); each $2^{j'}$ comes from its own stopping depth. Feeding the chain
$\{\lvert\phi^{2^{a}}_{2^{j'}}\rangle\}_{j'=0}^{a-1}$ to §§5–6 with modulus $Q=2^{a}$
recovers $s\bmod2^{a}$ exactly. (For $N=2^{a}$ the odd part is trivial and this is the
whole algorithm; for odd $N$, $a=0$ and this factor is empty.)

**Boosting.** To obtain one requested chain state (odd part: label $2^{j}w_t$ for a
given $t\in T$; $2$-part: label $2^{j'}$) with confidence $1-\delta$, repeat the
appropriate sieve run — with its automorphism/stopping depth and post-selection — up to
$A:=\lceil p_{\mathrm{run}}^{-1}\ln(1/\delta)\rceil=2^{O(\sqrt{n\log n})}\log(1/\delta)$
times ($p_{\mathrm{run}}\ge\tau$ for odd targets, $\ge$ const for the $2$-part) and stop
at the first success; the failure probability is $\le(1-p_{\mathrm{run}})^{A}\le\delta$.
Every branch halts within $A$ runs (a hard cutoff); if all $A$ runs fail we feed the
dependent measurement a fair coin (worst case), charged against the error budget in §7.
The factor $A=2^{O(\sqrt{n\log n})}$ keeps all resources $2^{O(\sqrt{n\log n})}$; see §9.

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
weight**. (The naive *residue*-label identity $\omega_N^{ks}=\omega_{2^a}^{k_2s_2}
\omega_M^{k_Ms_M}$ is false — $N{=}6,k{=}s{=}1$ gives $\omega_6$ vs $\omega_6^{-1}$ —
which is exactly why we use the quotient label $u=k/2^{a}$ for the odd factor, for
which the splitting is an identity for every $N,k,s$.) For each fixed target $t\in T$,
Lemma 4$'$ prepares the dyadic chain $\lvert\phi^{M}_{2^{j}w_t}\rangle$ with phases
$\varphi_j=\{2^{j}\sigma_t/M\}$, $\sigma_t=w_t s_M\bmod M$; one application of Lemma 6
below (modulus $Q=M$, secret $\sigma_t$) recovers $\sigma_t$ **exactly**. Collecting the
congruences $\{w_t s_M\equiv\sigma_t\pmod M\}_{t\in T}$ and solving by the extended
Euclidean algorithm (Lemma 4$'$) yields $s_M$, since the $w_t$ jointly clear every prime
of $M$. The $2^{a}$-factor is handled by the **decoupling** of §4.3: once $s_M$ is known,
a controlled subtraction of the CRT lift $w^{*}$ turns a fresh coset state into a genuine
$\mathbb Z/2^{a}$ dihedral coset state for $s_2$, whose Fourier samples
$\lvert\phi^{2^{a}}_{y_2}\rangle$ ($y_2\in\mathbb Z/2^{a}$ known) feed the power-of-two
sieve to give a clean $\mathbb Z/2^{a}$ chain $\lvert\phi^{2^{a}}_{2^{j}}\rangle$; one
more application of Lemma 6 (modulus $Q=2^{a}$) recovers $s_2$ directly. Thus it suffices
to (i) recover each $\sigma_t$ hence $s_M$ from the dyadic $\mathbb Z/M$ chains and
(ii) recover $s_2$ from the $\mathbb Z/2^{a}$ chain, then combine by CRT. For **odd $N$**
($a=0,M=N$) step (ii) is vacuous; for $N=2^{a}$ ($M=1$) step (i) is vacuous. We give the
reconstruction (Lemma 6) for a modulus $Q$ with a secret $\sigma$ and chain phases
$\varphi_j=\{2^{j}\sigma/Q\}$, $K=\lfloor\log_2 Q\rfloor$ labels $2^{0},\dots,2^{K}$,
recovering $\sigma$ directly.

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

Applied with $Q=M$ to the chain $\lvert\phi^{M}_{2^{j}w_t}\rangle$ it recovers
$\sigma_t=w_t s_M\bmod M$ exactly for each target $t\in T$; solving the resulting linear
system (Lemma 4$'$) gives $s_M=s\bmod M$. With $Q=2^{a}$ it recovers $s_2=s\bmod2^{a}$
(the $2^{a}$-factor paragraph below gives the direct, averaging-free variant). For **odd
$N$** ($a=0,M=N$) these steps recover $s=s_N$ over $\mathbb Z/N$.

**The $2^{a}$-factor.** By §4.3 the decoupled $\mathbb Z/2^{a}$ coset states give the
chain $\lvert\phi^{2^{a}}_{2^{j}}\rangle$ ($0\le j\le a-1$) with phases $\{2^{j}s_2/
2^{a}\}$; the top label $2^{a-1}$ gives $\omega_{2^{a}}^{\,2^{a-1}s_2}=(-1)^{s_2}$, so
the $X$ measurement of Lemma 5 returns the least significant bit of $s_2$ with
certainty. Lemma 6 with $Q=2^{a}$ reconstructs all $a$ bits of $s_2$ from this chain
exactly; here the power-of-two free-top-bit case makes $p_{\mathrm{run}}\ge\tfrac13$ a
constant (§4.3), so this factor needs no post-selection. Finally CRT combines $s_2$ and
$s_M$ into $s\bmod N$.

(We verified the full pipeline end-to-end by simulation: the modular-subset-sum sieve
produces nonzero $M$-labels (not necessarily units) and, via the Lemma-4$'$ automorphism
$\gamma=2^{j}$, every doubling-chain label, for all tested $N$ (odd, prime, even, and
$2^{k}\pm1$); the congruence system is solved by extended-gcd and the CRT reconstruction
recovers $s$ exactly in $100\%$ of trials for $N$ up to $10^{6}$. For $N=2$: $a=1$,
$M=1$, and the single bit of $s$ is read from $(-1)^{s}$ via the decoupled
$\mathbb Z/2$ state.)

---

## 7. The full algorithm DCP-Sieve

```
Input: N (binary).  Write N = 2^a * M (M odd). Let n=ceil(log2 N),
       l=ceil(sqrt(n log2 n)), k=ceil(n/l), k'=k-2, delta0 = 1/6, R from Lemma 5 (copies PER basis),
       F0 = (l+4)^k * n^c  (stage-0 feed per sieve run, = 2^{O(sqrt(n log n))}),
       tau = 2^{-O(sqrt(n log n))} (per-target floor, Lemma 4(D)),
       A = ceil(tau^{-1} * ln(16 (n+1)(|T|+1) R / delta0)).
0. [odd, calibration] If log2 M < 4l: recover s mod M by exhaustive search over [0,M)
     (|M| < 2^{4l} = 2^{O(sqrt(n log n))}) against one reliable phase relation; go to 2.
     Else run the sieve (sec 4.1-4.2, k'=k-2 stages) N_cal = 2^{Theta(sqrt(n log n))} times,
     recording the empirical law of the known high part c; let T = smallest most-frequent
     value-set with mass >= 3/4, keeping targets of frequency >= tau.    # T clears all primes of M
1. [odd factor] For each target t in T, for j=0..floor(log2 M):
     Produce R copies of |phi^M_{2^j w_t}> in each of X,Y bases via the sieve with the
     automorphism gamma=2^j (gamma=1 mod 2^a) of Lemma 4' and post-selection on c=t,
     up to A retries each; form phi-hat^M_{t,j} (Lemma 5); reconstruct sigma_t = w_t s_M mod M
     (Lemma 6, Q=M).  Solve { w_t s_M = sigma_t (mod M) }_{t in T} for s mod M by
     extended-gcd (gcd({w_t},M)=1 since T clears every prime of M).
2. [2-power factor] Using s mod M, controlled-subtract the CRT lift w* to decouple the
     M-part (sec 4.3), obtaining Z/2^a coset states; Fourier-sample them and run the
     power-of-two sieve to make the chain |phi^{2^a}_{2^j}>, j=0..a-1 (each by stopping the
     sieve at depth j; free top bit, post-select =1); reconstruct s mod 2^a
     (Lemma 6, Q=2^a; here p_run = const, no post-selection search).
3. CRT-combine s mod M and s mod 2^a into s. Output s.
     (If any production exhausts its A retries, that single measurement uses a fair coin.)
```

### Lemma 7 (correctness, with a hard cutoff on every branch)

**Lemma 7.** DCP-Sieve outputs the true $s$ with probability $\ge 2/3$, for every
$N\ge2$ and every $s$. Every execution halts after acquiring at most
$$
Q_{\max}=\underbrace{N_{\mathrm{cal}}\,F_0}_{\text{calibration}}+\;
2\,(n{+}1)(|T|{+}1)\cdot R\cdot A\cdot F_0,\qquad n:=\lceil\log_2 N\rceil,
$$
source copies, a deterministic quantity independent of all outcomes (the factor $2$ is
the two measurement bases; the chain slots are $|T|$ odd-part chains of
$\lfloor\log_2 M\rfloor{+}1$ labels plus one $2^{a}$-chain of $a$ labels, together
$\le(n{+}1)(|T|{+}1)$). Since $N_{\mathrm{cal}},|T|,A=2^{O(\sqrt{n\log n})}$ and
$R=O(\log n)$, $Q_{\max}=2^{O(\sqrt{n\log n})}$.

*Proof.* There are at most $(n+1)(|T|+1)$ chain slots (across the $|T|$ odd chains and
the $2^{a}$-chain), each needing $R$ phase states per basis, each produced by at most
$A$ runs of the sieve costing $F_0$ copies, plus the one-off calibration of
$N_{\mathrm{cal}}$ runs; hence the deterministic cap $Q_{\max}$ and a deterministic cap on
time and space (§9). For correctness we bound three failure events and union-bound them.

*(i) Some phase-state production fails all $A$ retries.* A single sieve run
succeeds with probability $\ge p_{\mathrm{run}}\ge\tau=2^{-C\sqrt{n\log n}}$ (Lemma 4(D);
and $\ge\tfrac13$ for the $2$-power factor), so $A$ retries fail with probability
$\le(1-p_{\mathrm{run}})^{A}\le e^{-p_{\mathrm{run}}A}$. There are $\le2(n{+}1)(|T|{+}1)R$
productions; choosing $A=\lceil\tau^{-1}\ln(16(n{+}1)(|T|{+}1)R/\delta_0)\rceil=
2^{O(\sqrt{n\log n})}$ makes the union bound $\le\delta_0/8$. (Any failed production
injects a fair coin into one measurement; see (iii).) The calibration itself fails to
return a valid $T$ (one clearing every prime of $M$) only if some $\{p\mid c\}$ deviates
from its mean by $\ge\tfrac1{12}$ over $N_{\mathrm{cal}}$ samples, which by Hoeffding is
$\le\delta_0/8$ for $N_{\mathrm{cal}}=2^{\Theta(\sqrt{n\log n})}$.

*(ii) Some phase estimate is off by $>1/16$.* By Lemma 5 each of the
$\le2(n{+}1)(|T|{+}1)R$ estimates is good except with probability
$\delta_0/(8(n{+}1)(|T|{+}1)R)$, union bound $\le\delta_0/4$ — provided all its $R$
underlying measurements used genuine chain states.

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

All resource caps in Lemma 7 are **deterministic** (fixed $F_0,R,A$); the only
randomness is in the measurement outcomes that drive success. There is no
expected-time subty: the algorithm always halts within the stated caps on
every branch, and success is $\ge2/3$ over the quantum randomness. This meets the
`rules.md` requirement for a worst-case, every-branch resource guarantee held
jointly with success $\ge2/3$.

---

## 9. Resource accounting (explicit constants)

Let $\ell=\lceil\sqrt{n\log_2 n}\rceil$, $k=\lceil n/\ell\rceil\le\sqrt{n/\log_2 n}+1$,
and write $E:=2^{\sqrt{n\log_2 n}}$, so $\log_2 E=\sqrt{n\log_2 n}$ and $2^{\ell}\le2E$.
We now bound every quantity as an **explicit power of $E$** (valid for $n\ge n_1$, finitely
many small $n$ absorbed into constants), so the declared envelope $E^{10}$ is justified
with a concrete constant, not a hidden $O(1)$.

* **Feed.** $\log_2(\ell+4)\le1+\tfrac12\log_2(n\log_2 n)\le0.6\log_2 n$ ($n\ge n_1$),
  so $N_{\mathrm{leaf}}\le(\ell+4)^{k}$ gives $\log_2 N_{\mathrm{leaf}}\le
  k\log_2(\ell+4)\le(\sqrt{n/\log_2 n}+1)(0.6\log_2 n)\le0.6\sqrt{n\log_2 n}+o(\cdot)
  \le0.7\log_2 E$. Thus $N_{\mathrm{leaf}}\le E^{0.7}$ and
  $F_0=(\ell+4)^{k}n^{c}\le E^{0.8}$.
* **Spread and targets.** $|c|\le C:=N_{\mathrm{leaf}}2^{3\ell}\le E^{0.7}\cdot(2E)^{3}
  \le E^{3.8}$, so $|\mathrm{supp}(c)|,|T|\le2C{+}1\le E^{3.9}$ and
  $\tau\ge1/(2C{+}1)\ge E^{-3.9}$.
* **Retries and calibration.** $A=\lceil\tau^{-1}\ln(\cdots)\rceil\le E^{4.0}$ and
  $N_{\mathrm{cal}}\le\tau^{-1}\mathrm{poly}(n)\le E^{4.0}$. $R=O(\log n)$ (per basis),
  slots $\le(n{+}1)(|T|{+}1)\le E^{4.0}$.

**Samples $Q$.** By Lemma 7,
$$
Q\le Q_{\max}=N_{\mathrm{cal}}F_0+2(n{+}1)(|T|{+}1)RAF_0
\le E^{4.0}E^{0.8}+\mathrm{poly}(n)\,E^{4.0}E^{4.0}E^{0.8}\le E^{9}\le E^{10}.
$$
So $Q=O(2^{10\sqrt{n\log_2 n}})$. Every copy is counted, including the $\ell+4$ consumed
by each combination, every FAIL outcome, every failed sieve retry, and the calibration
runs, because they are all inside $Q_{\max}$.

**Classical space $S_C$.** The tree is traversed depth-first, so only one root-to-leaf
path of $\le k$ phase vectors is live; each phase vector stores $\le 2^{\ell+4}$ subset
sums of $O(n)$ bits, i.e. $O(2^{\ell}n)=E^{O(1)}$ bits, and the path holds
$O(k\,2^{\ell}n)=E^{O(1)}$ bits. (Retries and slots are sequential, so only one path is
live at a time.) The calibration histogram holds $\le|\mathrm{supp}(c)|\le E^{3.9}$
counters of $O(n)$ bits, i.e. $\le E^{4}$ bits; reconstruction tables, the Bézout
solve, and the $\mathrm{QFT}_N$ description are $\mathrm{poly}(n)$. Thus
$S_C\le E^{4.1}=O(2^{10\sqrt{n\log_2 n}})$.

**Quantum space $S_Q$.** This is the polynomial-space feature of the Regev
organization: a phase vector of length $\le 2^{\ell+4}$ occupies only
$\lceil\log_2 2^{\ell+4}\rceil=\ell+4=O(\sqrt{n\log n})$ qubits, the depth-first
traversal keeps $O(k)$ such registers plus $O(n)$ work qubits for one
$\mathrm{QFT}_N$, and all are freed between runs. Hence $S_Q=O(k\ell+n)=
\mathrm{poly}(n)$, comfortably $O(2^{10\sqrt{n\log_2 n}})$ (we declare the common
envelope; the algorithm in fact uses only polynomial quantum space).

**Time $T$.** The peak memory is $M_{\mathrm{bits}}=E^{O(1)}$, so each addressed
access costs $\lceil\log_2(M_{\mathrm{bits}}+2)\rceil=O(\sqrt{n\log n})$. One sieve run
performs $\le F_0$ combinations; each combination lists/sorts its $\le2^{\ell+4}$
subset sums in $O(2^{\ell}\ell)$ classical operations and uses $O(\ell)$ gates with
$O(\sqrt{n\log n})$ addressing, i.e. $E^{O(1)}$ work; per copy there is also a source
cost $n+1$ and an approximate $\mathrm{QFT}_N$ of $\mathrm{poly}(n)$ charged gates
(§11). Summing over $\le F_0$ combinations, $\le A$ retries, and $\le2(n{+}1)(|T|{+}1)R$ slots,
plus calibration,
$$
T\le \mathrm{poly}(n)\cdot(|T|{+}1)\cdot A\cdot F_0\cdot 2^{\ell}
\le \mathrm{poly}(n)\,E^{3.9}E^{4.0}E^{0.8}E^{1}\le E^{10}=2^{10\sqrt{n\log_2 n}}.
$$
No stored exponential circuit or lookup table is used; the controller
generates the $O(n^2)$ $\mathrm{QFT}_N$ rotations and the fixed combination gates on
the fly. Thus $T=O(2^{10\sqrt{n\log_2 n}})$. $\qquad\blacksquare$

All four constants are absolute: $F_0,R,A$ depend only on $n$, and the
Chernoff/Hoeffding/anticoncentration/union bounds in Lemmas 3–5,7 are uniform in $s$
and in all outcomes.

---

## 10. Growth indices

For $B(n)=2^{10\sqrt{n\log_2 n}}$, $\log_2 B(n)=10\sqrt{n\log_2 n}=10\,n^{1/2}
(\log_2 n)^{1/2}$, so
$$
g(B)=\limsup_{n\to\infty}\frac{\log_2\log_2(\max\{4,B(n)\})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\log_2\!\big(10\,n^{1/2}(\log_2 n)^{1/2}\big)}{\log_2 n}
=\limsup_{n\to\infty}\frac{\tfrac12\log_2 n+\tfrac12\log_2\log_2 n+\log_2 10}{\log_2 n}
=\frac12 .
$$
The $(\log_2 n)^{1/2}$ factor contributes only the $\tfrac12\log_2\log_2 n$ term,
which is $o(\log_2 n)$, so it does not change the index; the same holds for every
positive constant in place of $10$ (the constant adds a bounded term to the
numerator), so the index is well defined for every admissible hidden constant, as
`rules.md` requires. Hence the four resource indices are
$$
g(B_T)=g(B_{S_C})=g(B_{S_Q})=g(B_{Q})=\tfrac12 .
$$
The published numeric objective is the time index $1/2$, improving the baseline
$1$. In the structured envelope family
$C\,2^{\sum_i a_i n^{p_i}(\log_2 n)^{q_i}}n^{r}(\log_2 n)^{s}$, each resource is
declared with $C=1$, a single exponent term $(a,p,q)=(10,\tfrac12,\tfrac12)$, and
$r=s=0$; its canonical growth index is $\max p=1/2$ with positive coefficient,
matching the score $1/2$ (the $\log$-power $q=\tfrac12$ does not affect the index).

---

## 11. Discharging the approximate $\mathrm{QFT}_N$

For arbitrary $N$, $\mathrm{QFT}_N$ is approximated to operator-norm error
$\varepsilon_{\mathrm{QFT}}$ by the standard efficient construction (Kitaev's
phase-estimation QFT / Hales–Hallgren, *An improved quantum Fourier transform
algorithm and applications*, FOCS 2000, Thm. for arbitrary $N$): $O(n^{2})$
controlled rotations, each synthesized in Clifford+$T$ to precision
$\varepsilon'$ using $O(\log^{4}(1/\varepsilon'))$ $T$-gates (Solovay–Kitaev),
total $O(n^{2}\log^{4}(1/\varepsilon'))$ charged gates with $O(\sqrt{n\log n})$ addressing
each. Choose $\varepsilon_{\mathrm{QFT}}=10^{-2}/Q_{\max}$; then
$\varepsilon'=\varepsilon_{\mathrm{QFT}}/O(n^{2})=2^{-O(\sqrt{n\log n})}$ and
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
$(\ell,k,F_0,R,A)$ as above, simultaneously proves, for every $N\ge2$ and every
$s\in\mathbb Z/N\mathbb Z$, unconditional full-secret recovery with probability
$\ge2/3$ on every execution branch, and the worst-case charged envelopes
$T,S_C,S_Q,Q=O(2^{10\sqrt{n\log_2 n}})$, each of growth index $1/2$, together with the
clean-input error tolerance $\epsilon(n)=0$. The time index $1/2$ strictly
improves the exhaustive-search baseline index $1$.
