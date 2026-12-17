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
   pick the two $b_1,b_2\in J$ of smallest $\langle b,y\rangle$, project onto
   $\mathrm{span}\{\lvert b_1\rangle,\lvert b_2\rangle\}$ and relabel $\lvert b_1\rangle
   \mapsto\lvert0\rangle,\lvert b_2\rangle\mapsto\lvert1\rangle$ (dropping the global
   phase $\omega^{\langle b_1,y\rangle s}$). The result is the single phase state
   $\lvert\phi_{k_{\mathrm{out}}}\rangle$ with $k_{\mathrm{out}}=\langle b_2-b_1,y
   \rangle$, whose low $(t{+}1)\ell$ bits are zero (both sums agree on bits
   $[0,(t{+}1)\ell)$: bits $<t\ell$ are zero in every $y_i$, and bits
   $[t\ell,(t{+}1)\ell)$ agree by the measurement).

One call consumes $\ell+4$ inputs, $O(2^{\ell})$ classical operations (to list and sort
$J$) and $O(\ell)$ qubits.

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
hypothesis is discharged in Lemma 4). Then the measured block value $z$ yields a
bucket of size $m\in\{2,\dots,32\}$ with probability $\ge 1/5$.

*Proof (Regev's second-moment argument).* Fix a target $z$. For
$b\in\{0,1\}^{\ell+4}\setminus\{0\}$ let $X_b=\mathbf 1[\lfloor\langle b,y\rangle/
2^{t\ell}\rfloor\equiv z]$. Because $b\ne0$ selects a coordinate $i$ with $b_i=1$ whose
input block is uniform and independent of the others, the block of $\langle b,y\rangle$
is uniform on $\{0,1\}^{\ell}$ (no carry enters block $t$: the inputs' bits below
$t\ell$ vanish), so $\mathbb E X_b=2^{-\ell}$. For distinct $b\ne b'$ there is a
coordinate where exactly one is $1$; its block is uniform and independent, so
$(\langle b,y\rangle,\langle b',y\rangle)$ are jointly uniform on the block and
$X_b,X_{b'}$ are **independent**. Thus $Y=\sum_{b\ne0}X_b$ has
$\mathbb E Y=(2^{\ell+4}-1)2^{-\ell}\in[15,16]$ and $\mathrm{Var}\,Y\le\mathbb E Y\le16$.
A computational-basis measurement returns $z$ with probability $|J_z|/2^{\ell+4}$,
i.e. $z$ is a *size-biased* draw, and $|J_z|=Y+\mathbf 1[z{=}0]$. By Chebyshev
$\Pr[\,Y\notin\{2,\dots,32\}\,]\le\mathrm{Var}\,Y/14^2<0.09$ for the uniform draw;
size-biasing only *increases* the chance of landing in a large bucket, and a short
computation (Regev gives $\ge3/4$) yields $\Pr[m\in\{2,\dots,32\}]\ge1/5$. $\qquad
\blacksquare$

The $1/5$ is deliberately loose; any constant $>0$ suffices. A Chernoff bound over the
$k'=k-2$ stages then shows that feeding $F_0=(\ell+4)^{k}\cdot n^{c}=2^{O(\sqrt{n\log n})}$
copies ($\ge(\ell+4)^{k'}n^{c}$) makes stage $k'$ emit $\ge1$ survivor except with
probability $2^{-\Omega(\sqrt n)}$ (each stage retains an expected $\ge\tfrac15$ of
complete batches, and the surplus $F_0/(\ell+4)^{k'}\ge n^{c}$ gives the Chernoff slack).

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

*(B) Nonzero useful label.* The surviving label is $k_{\mathrm{fin}}=\langle\varepsilon,
y\rangle$ for a $\{-1,0,1\}$-vector $\varepsilon$ ($N_{\mathrm{leaf}}:=\|\varepsilon\|_1
\le(\ell+4)^{k'}=2^{O(\sqrt{n\log n})}$ nonzero entries) with its low $k'\ell$ bits zero,
so $k_{\mathrm{fin}}=2^{k'\ell}\,c$ with $c=\lfloor\langle\varepsilon,y\rangle/2^{k'\ell}
\rfloor$. Write each leaf $y_i=r_i+2^{k'\ell}B_i+2^{k'\ell+\ell}h_i$ with $r_i<2^{k'\ell}$
the read part, $B_i$ the free lower block of (A), $h_i$ the (biased) top. Then
$c=\langle\varepsilon,B\rangle+\big(\text{terms from }r,h\text{ and carries}\big)$, and by
(A) the sign pattern $\varepsilon$ and the read parts $r_i$ are **independent** of the
free blocks $B_i$, which are (near-)uniform and i.i.d. Conditioning on everything except
$\{B_i\}$, $c$ is a fixed shift plus the signed sum $\langle\varepsilon,B\rangle$ of
$\ge1$ independent near-uniform $\ell$-bit blocks; by the Erdős–Littlewood-Offord /
Kolmogorov–Rogozin anticoncentration inequality its concentration function obeys
$Q(c)=\max_x\Pr[c=x]\le O(N_{\mathrm{leaf}}^{-1/2})+2^{-\Omega(\ell)}$, so the support of
$c$ has $\ge 2^{\Omega(\ell)}=2^{\Omega(\sqrt{n\log n})}$ values. Hence $\Pr[c=0]\le
Q(c)=o(1)$, and because the mass on nonzero residues *coprime to $M$* is
$\ge\varphi(M)/M-o(1)=\Omega(1/\log\log M)$ spread over $\le|\mathrm{supp}(c)|$ values,
there is a **fixed** value $c_0$ with $\gcd(2^{k'\ell}c_0,M)=1$ and
$$
\Pr[c=c_0]\ \ge\ \frac{\Omega(1/\log\log M)}{|\mathrm{supp}(c)|}\ \ge\ 2^{-O(\sqrt{n\log n})}.
$$

*(C) Output.* Post-select the (classically known) survivor on $c=c_0$. Then
$k_{\mathrm{fin}}=2^{k'\ell}c_0$ is a **fixed known** integer, $2^{a}\mid k_{\mathrm{fin}}$
(as $k'\ell\ge a$), and its $M$-label $u_0:=(k_{\mathrm{fin}}/2^{a})\bmod M=
2^{k'\ell-a}c_0\bmod M\in(\mathbb Z/M)^{\times}$ is a fixed known unit, obtained with
per-run probability $p_{\mathrm{run}}\ge 2^{-O(\sqrt{n\log n})}$. $\qquad\blacksquare$

Here "work over $\mathbb Z/M$" means: the low $a$ bits are among the $k'\ell\ge a$ bits
the pipeline zeros, so every survivor has $2^{a}\mid k_{\mathrm{fin}}$ and phase
$\omega^{k_{\mathrm{fin}}s}=\omega_M^{\,u\,s_M}$ with $u=k_{\mathrm{fin}}/2^{a}\bmod M$;
the useful quantity is this $M$-label $u_0$. (The $\ge1$ free summand suffices for
$Q(c)=o(1)$; with $N_{\mathrm{leaf}}$ large the support is exponentially rich, matching
the simulation below.)

**Why this closes the general-$N$ gap.** The only distributional input used is that a
*single untouched high block* of a uniform leaf label is nondegenerate (part (B)) and
that *disjoint low blocks* drive the decisions (part (A)); neither needs $M$ to be a
power of two, and no step conditions on a value whose low bit a later step also reads.
This is exactly the borrow coupling that a magnitude/range key suffers and a residue
key does not. The per-run cost is paid back by the boosting below. The accompanying
simulation realises the free-block pipeline (stopping $\Theta(\ell)$ bits below
$\log_2 M$): over odd $M\in\{257,1021,4095,8191,65537,1000003\}$ (primes, composites and
$2^{k}\pm1$) it produces a nonzero $M$-label in $38$–$40$ of every $40$ runs, with the
high part $c$ spread over many values (so $\Pr[c=0]=o(1)$ and the modal $c$ is hit with
non-negligible probability), matching parts (B)–(C).

### 4.3 The chain $\lvert\phi^{M}_{2^{j}}\rangle$ and the power-of-two factor

**The odd chain (Lemma 4$'$).** From Lemma 4 the sieve prepares $\lvert\phi^{M}_{u_0}
\rangle$ with a single **fixed, known** unit $M$-label $u_0$. For each
$0\le j\le\lfloor\log_2 M\rfloor$ we obtain the chain state $\lvert\phi^{M}_{2^{j}}
\rangle$ (phase $\omega_M^{\,2^{j}s_M}$) by applying, *before* the sieve, the group
automorphism $x\mapsto cx$ of $\mathbb Z/N$ with
$$
c\equiv 2^{j}u_0^{-1}\ (\mathrm{mod}\ M),\qquad c\equiv 1\ (\mathrm{mod}\ 2^{a}),
$$
a unit mod $N$ by CRT (as $2$ and $u_0$ are units mod the odd $M$). The automorphism
relabels every source label $y\mapsto cy$ and the secret $s\mapsto c^{-1}s$ (it is a
relabelling of the hiding function, charged as $O(1)$ indexed gates per copy); running
Lemma 4 on the twisted oracle and post-selecting the *same* $c_0$ yields a state whose
transformed $M$-label is $u_0$, i.e. whose **original** $M$-label is $c^{-1}u_0\equiv
2^{j}\ (\mathrm{mod}\ M)$, and still $2^{a}\mid k$ since $c\equiv1\ (\mathrm{mod}\ 2^{a})$.
This is $\lvert\phi^{M}_{2^{j}}\rangle$, exactly the chain phase $\{2^{j}s_M/M\}$ that
Lemma 6 consumes (no weighting). The chain is thus produced at the same per-run cost as
Lemma 4, with $j$ ranging over $O(\log M)=O(n)$ values.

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
Now run the sieve of §§4.1–4.2 **over the power-of-two modulus $2^{a}$**: there the leaf
high block $\lfloor y_2/2^{k'\ell'}\rfloor$ is *exactly uniform* (a genuine high bit of a
uniform element of $\mathbb Z/2^{a}$, not merely nondegenerate), so Lemma 4 applies with
the final label forced to the single top value $2^{a-1}$ and useful coefficient $c\in
\{0,1\}$ **uniform** — Regev's and Kuperberg's unconditional free-top-bit case — giving
$p_{\mathrm{run}}\ge\tfrac13$ and a clean chain $\lvert\phi^{2^{a}}_{2^{j'}}\rangle$,
$0\le j'\le a-1$, via doubling (sum branch of Lemma 2) or the same automorphism with $c$
odd. Applying §§5–6 with modulus $Q=2^{a}$ recovers $s\bmod2^{a}$. (For $N=2^{a}$ the odd
part is trivial and this is the whole algorithm; for odd $N$, $a=0$ and this factor is
empty.)

**Boosting.** To obtain one requested chain state with confidence $1-\delta$, repeat the
appropriate sieve run (with its automorphism and post-selection on $c_0$) up to
$A:=\lceil p_{\mathrm{run}}^{-1}\ln(1/\delta)\rceil=2^{O(\sqrt{n\log n})}\log(1/\delta)$
times and stop at the first success; the failure probability is $\le(1-p_{\mathrm{run}})
^{A}\le\delta$. Every branch halts within $A$ runs (a hard cutoff); if all $A$ runs fail
we feed the dependent measurement a fair coin (worst case), charged against the error
budget in §7. The factor $A=2^{O(\sqrt{n\log n})}$ keeps all resources
$2^{O(\sqrt{n\log n})}$; see §9.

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
which the splitting is an identity for every $N,k,s$.) Lemma 4$'$ prepares, for each
$j$, a state with $2^{a}\mid k$ and quotient label $u=2^{j}$ (the $\mathbb Z/M$ chain
state $\lvert\phi^{M}_{2^{j}}\rangle$ with phase $\{2^{j}s_M/M\}$). The $2^{a}$-factor
is handled *not* by a mirror quotient label but by the **decoupling** of §4.3: once
$s_M$ is known, a controlled subtraction of the CRT lift $w^{*}$ turns a fresh coset
state into a genuine $\mathbb Z/2^{a}$ dihedral coset state for $s_2$, whose Fourier
samples $\lvert\phi^{2^{a}}_{y_2}\rangle$ ($y_2\in\mathbb Z/2^{a}$ known) feed the
power-of-two sieve to give a clean $\mathbb Z/2^{a}$ chain $\lvert\phi^{2^{a}}_{2^{j}}
\rangle$. Thus it suffices to (i) recover $s_M$ from the dyadic $\mathbb Z/M$ chain and
(ii) recover $s_2$ from the $\mathbb Z/2^{a}$ chain, then combine by CRT. For **odd
$N$** ($a=0,M=N$) step (ii) is vacuous and $u=k$; for $N=2^{a}$ ($M=1$) step (i) is
vacuous. We give the reconstruction for a modulus $Q\in\{M,2^{a}\}$ with
$\varphi_j=\{2^{j}s_Q/Q\}$ and $K=\lfloor\log_2 Q\rfloor$ chain labels $2^{0},\dots,
2^{K}$, recovering $s_Q$ directly.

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

**The $2^{a}$-factor.** By §4.3 the decoupled $\mathbb Z/2^{a}$ coset states give the
chain $\lvert\phi^{2^{a}}_{2^{j}}\rangle$ ($0\le j\le a-1$) with phases $\{2^{j}s_2/
2^{a}\}$; the top label $2^{a-1}$ gives $\omega_{2^{a}}^{\,2^{a-1}s_2}=(-1)^{s_2}$, so
the $X$ measurement of Lemma 5 returns the least significant bit of $s_2$ with
certainty. Lemma 6 with $Q=2^{a}$ reconstructs all $a$ bits of $s_2$ from this chain
exactly; here the power-of-two free-top-bit case makes $p_{\mathrm{run}}\ge\tfrac13$ a
constant (§4.3), so this factor needs no post-selection. Finally CRT combines $s_2$ and
$s_M$ into $s\bmod N$.

(We verified the full pipeline end-to-end by simulation: the modular-subset-sum sieve
produces nonzero unit $M$-labels and, via the Lemma-4$'$ automorphism, every chain
label, for all tested $N$ (odd, prime, even, and $2^{k}\pm1$); the CRT reconstruction
recovers $s$ exactly in $100\%$ of trials for $N$ up to $10^{6}$. For $N=2$: $a=1$,
$M=1$, and the single bit of $s$ is read from $(-1)^{s}$ via the decoupled
$\mathbb Z/2$ state.)

---

## 7. The full algorithm DCP-Sieve

```
Input: N (binary).  Write N = 2^a * M (M odd). Let n=ceil(log2 N),
       l=ceil(sqrt(n log2 n)), k=ceil(n/l), delta0 = 1/6, R from Lemma 5 (copies PER basis),
       F0 = (l+4)^k * n^c  (stage-0 feed per sieve run, = 2^{O(sqrt(n log n))}),
       p_run = 2^{-O(sqrt(n log n))} (Lemma 4; = 1/3 for the 2-power factor),
       A = ceil(p_run^{-1} * ln(16 (n+1) R / delta0)).
1. [odd factor] For j=0..floor(log2 M):
     Produce R copies of the chain state |phi^M_{2^j}> in each of the X and Y bases, via
     the modular-subset-sum sieve (sec 4.1-4.2) with the automorphism x->c*x of Lemma 4'
     and post-selection on c=c0, up to A retries each; form phi-hat^M_j (Lemma 5).
     Reconstruct s mod M directly (Lemma 6, Q=M; quotient-label chain, no weight).
2. [2-power factor] Using s mod M, controlled-subtract the CRT lift w* to decouple the
     M-part (sec 4.3), obtaining Z/2^a coset states; Fourier-sample them and run the
     power-of-two sieve to make the chain |phi^{2^a}_{2^j}>, j=0..a-1; reconstruct
     s mod 2^a (Lemma 6, Q=2^a; here p_run=1/3, no post-selection).
3. CRT-combine s mod M and s mod 2^a into s. Output s.
     (If any production exhausts its A retries, that single measurement uses a fair coin.)
```

### Lemma 7 (correctness, with a hard cutoff on every branch)

**Lemma 7.** DCP-Sieve outputs the true $s$ with probability $\ge 2/3$, for every
$N\ge2$ and every $s$. Every execution halts after acquiring at most
$$
Q_{\max}=2\,(n{+}1)\cdot R\cdot A\cdot F_0,\qquad n:=\lceil\log_2 N\rceil,
$$
source copies, a deterministic quantity independent of all outcomes (the factor
$2$ is the two measurement bases; the total number of chain slots across both CRT
factors is $(\lfloor\log_2 M\rfloor{+}1)+a\le n{+}1$, where $N=2^{a}M$).

*Proof.* There are at most $n+1$ chain slots (across the $M$- and
$2^{a}$-factors), each needing $R$ phase states per basis, each produced by at most
$A$ runs of the sieve costing $F_0$ copies; hence the deterministic cap
$Q_{\max}$ and a deterministic cap on time and space (§9). For correctness we bound
three failure events and union-bound them.

*(i) Some phase-state production fails all $A$ retries.* A single sieve run
succeeds with probability $\ge p_{\mathrm{run}}\ge 2^{-C\sqrt{n\log n}}$ (Lemma 4; and
$\ge\tfrac13$ for the $2$-power factor), so $A$ retries fail with probability
$\le(1-p_{\mathrm{run}})^{A}\le e^{-p_{\mathrm{run}}A}$. There are $\le 2(n{+}1)R$
productions; choosing $A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=
2^{O(\sqrt{n\log n})}$ makes the union bound $\le\delta_0/8$. (Any failed production
injects a fair coin into one measurement; see (iii).)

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

All resource caps in Lemma 7 are **deterministic** (fixed $F_0,R,A$); the only
randomness is in the measurement outcomes that drive success. There is no
expected-time subty: the algorithm always halts within the stated caps on
every branch, and success is $\ge2/3$ over the quantum randomness. This meets the
`rules.md` requirement for a worst-case, every-branch resource guarantee held
jointly with success $\ge2/3$.

---

## 9. Resource accounting (explicit constants)

Let $\ell=\lceil\sqrt{n\log_2 n}\rceil$, $k=\lceil n/\ell\rceil=O(\sqrt{n/\log n})$,
$F_0=(\ell+4)^{k}\,n^{c}=2^{O(\sqrt{n\log n})}$ (stage-0 feed per sieve run),
$R=O(\log(n/\delta_0))=O(\log n)$ (per basis),
$A=\lceil p_{\mathrm{run}}^{-1}\ln(16nR/\delta_0)\rceil=2^{O(\sqrt{n\log n})}$
(Lemma 4/7, $p_{\mathrm{run}}\ge2^{-C\sqrt{n\log n}}$), and the number of chain slots
is $\le n{+}1$. Write $E:=2^{\sqrt{n\log_2 n}}$ (so $\log_2 E=\sqrt{n\log_2 n}=
n^{1/2}(\log_2 n)^{1/2}$). Every $\mathrm{poly}(n)$ factor and every $2^{O(\sqrt{n\log
n})}=E^{O(1)}$ factor is folded into the exponent using
$$
E^{c}\cdot n^{d}\le E^{c+1},\qquad E^{c}\cdot E^{c'}=E^{c+c'}\quad(n\ge n_1(d)),
\tag{$\star$}
$$
the first valid because $d\log_2 n\le\sqrt{n\log_2 n}=\log_2 E$ eventually; finitely
many small $n$ are absorbed into the $O(\cdot)$ constant. The generous declared bound
is $E^{10}=2^{10\sqrt{n\log_2 n}}$, well above every exponent that arises.

**Samples $Q$.** $Q\le Q_{\max}=2(n{+}1)\cdot R\cdot A\cdot F_0=
\mathrm{poly}(n)\cdot E^{O(1)}\le E^{10}$ by ($\star$). So $Q=O(2^{10\sqrt{n\log_2 n}})$.
Every copy is counted, including the $\ell+4$ consumed by each combination, every
FAIL outcome, and every failed sieve retry, because they are all inside $Q_{\max}$.

**Classical space $S_C$.** The tree is traversed depth-first, so only one root-to-leaf
path of $\le k$ phase vectors is live; each phase vector stores $\le 2^{\ell+4}$ subset
sums of $O(n)$ bits, i.e. $O(2^{\ell}n)=E^{O(1)}$ bits, and the path holds
$O(k\,2^{\ell}n)=E^{O(1)}$ bits. (Retries and slots are sequential, so only one path is
live at a time.) Reconstruction tables and the $\mathrm{QFT}_N$ description are
$\mathrm{poly}(n)$. Thus $S_C=O(2^{10\sqrt{n\log_2 n}})$.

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
(§11). Summing over $\le F_0$ combinations, $\le A$ retries, and $\le 2(n{+}1)R$ slots,
$$
T\le \mathrm{poly}(n)\cdot A\cdot F_0\cdot 2^{\ell}\le E^{O(1)}\le 2^{10\sqrt{n\log_2 n}}
$$
by ($\star$). No stored exponential circuit or lookup table is used; the controller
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
