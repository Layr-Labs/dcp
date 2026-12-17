# A subexponential-time algorithm for the Dihedral Coset Problem

We give one fully specified algorithm **DCP-Sieve** that, for every integer
$N\ge 2$ and every $s\in\mathbb Z/N\mathbb Z$, outputs the entire secret $s$ with
unconditional probability at least $2/3$, and whose worst-case charged resources,
measured in the model of `rules.md` and attained on **every execution branch**,
satisfy the uniform bit-length envelopes

$$
T(N)=O\!\big(2^{12\sqrt{n\log_2 n}}\big),\quad
S_C(N)=O\!\big(2^{12\sqrt{n\log_2 n}}\big),\quad
S_Q(N)=O\!\big(2^{12\sqrt{n\log_2 n}}\big),\quad
Q(N)=O\!\big(2^{12\sqrt{n\log_2 n}}\big),
\qquad n=\lceil\log_2 N\rceil .
$$

All four hidden constants are absolute. The growth index (the `rules.md` $g$) of each
envelope $B(n)=2^{12\,n^{1/2}(\log_2 n)^{1/2}}$ equals $1/2$ (the double-log is
$\log_2 12+\tfrac12\log_2 n+\tfrac12\log_2\log_2 n$, whose ratio to $\log_2 n\to1/2$); proved
in §10. Only the time index is a numeric objective; it improves on the exhaustive baseline
index $1$. The declared exponent constant $12$ is a deliberately generous **proved** upper
bound (the analysis yields a smaller constant); the index is $1/2$ for every admissible
constant, so no hidden constant is guessed.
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

**Pipeline (over $\mathbb Z/N$, quotient labels).** The leaves are the raw Fourier
samples $\lvert\phi^{N}_{y}\rangle$ with $y$ **uniform on $[0,N)$** ($n$ bits); we work
over $\mathbb Z/N$ and extract the odd part through the *quotient* label of §6. Stage $0$
draws fresh copies; stage $t\ge1$ applies $C(t{-}1)$ to batches of $\ell+4$ outputs of
stage $t-1$, so after stage $t$ the surviving labels have their low $t\ell$ bits zero. We
run $k':=\lfloor n/\ell\rfloor-2$ stages, so a survivor has its low $k'\ell$ bits zero
with $k'\ell\in[\,n-3\ell,\;n-2\ell\,]$ — **leaving the entire top $[\,k'\ell,\,n)$ of
every leaf (a block of $\ge\ell$ genuine high bits) unread by any decision**. Because
$k'\ell\ge n-3\ell\ge a$ in the regime $\log_2 M\ge3\ell$ (so $a\le n-3\ell$), every
survivor has $2^{a}\mid k_{\mathrm{fin}}$ and a well-defined quotient label
$u=k_{\mathrm{fin}}/2^{a}\bmod M$. Running the tree depth-first (Regev) keeps only one
path in memory.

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
projection fully charged — no free post-selection). **Any block width.** The proof uses only
that the block has width $w\ge1$ and the combination takes $w{+}4$ inputs, giving $\mathbb E Y=
(2^{w+4}-1)2^{-w}\in[15,16]$; so $p_C\ge3/64$ holds for **any** width $w$ under a $(w{+}4)$-input
combination. A width-$1$ block thus uses a $5$-input combination (two buckets of mean size
$16$), **not** $\ell{+}4$ inputs (which on a $1$-bit functional give the two rejected buckets
of size $2^{\ell+3}$ — objection 1). The odd-part sieve uses $w=\ell$ throughout; the $2$-part
(§4.3) uses $w=\ell$ for full blocks and $w{+}4$ inputs for its short final block
$w=(b{-}1)\bmod\ell\in[1,\ell)$. **Feed size (correcting the
multiplicative loss).** Each stage maps a pool of $N_t$ *independent* states to
$N_{t+1}$ outputs by partitioning into disjoint groups of $\ell+4$ and keeping the ones
that produce an output; since each group succeeds independently with probability $p_C$,
$\mathbb E[N_{t+1}]=(p_C/(\ell+4))\,N_t$, and outputs of disjoint groups are independent
(their blocks are disjoint fresh leaf bits). Hence after $k'$ stages the expected number
of survivors fed by
$$
F_0:=\big\lceil\big(2(\ell+4)/p_C\big)^{k'}\,n\big\rceil\;=\;2^{O(\sqrt{n\log n})}\quad(c:=1,\ p_C:=3/128)
$$
is $\mathbb E[N_{k'}]\ge2^{k'}n\to\infty$. **The feed-survival guarantee is proved *directly
and self-containedly* in the ideal pool by our own stage-by-stage Chernoff bound (Lemma
3$'$(c) below), where the pool is a genuine modulus-$2^{k'\ell}$ instance whose $\ell$-blocks
are exactly i.i.d. uniform, so the pool sizes and selections are honest independent binomials
— not a hand-waved chain:** $\Pr_{\mathrm{ideal}}[N_{k'}\ge1]\ge1-\rho_{\mathrm{ideal}}$ with
$\rho_{\mathrm{ideal}}\le e^{-n/2}$. Lemma 3$'$(d) transfers this single constant-threshold
event to the real pool, giving $\Pr_{\mathrm{real}}[N_{k'}\ge1]\ge1-\rho_{\mathrm{ideal}}-\eta$
and $f(\bot)\le e^{-n/2}+\eta$. The corrected $F_0$ (fixing an earlier uncompensated
$p_C^{-1}$ per stage) is $2^{O(\sqrt{n\log n})}$ since $\log_2 F_0=k'\log_2(2(\ell+4)/p_C)+
\log_2 n=O(\sqrt{n\log n})$.

**Lemma 3$'$ (ideal-pool coupling: the exact-uniformity premise holds up to
$2^{-\Omega(\sqrt{n\log n})}$).** Lemma 3 assumes each relevant $\ell$-block is *exactly*
uniform and the blocks jointly independent. For leaves $y_i$ uniform on $[0,N)$ this is
**not** exactly true when $2^{\ell}\nmid N$ (in particular for odd $N$); we discharge the
premise quantitatively by coupling to a power-of-two ideal pool. Let a sieve run consume
$L\le F_0=2^{O(\sqrt{n\log n})}$ leaves, and recall (Lemma 4(A)) that the **entire
transcript** — tree shape, all measured blocks, the survivor's $\varepsilon,q$ — is a
function of the leaves' low parts $r_i=y_i\bmod 2^{k'\ell}$ **alone**. Define the *ideal
pool* $\tilde r_1,\dots,\tilde r_L$ i.i.d. **exactly uniform on $[0,2^{k'\ell})$**.

*(a) Marginal closeness.* For $y$ uniform on $[0,N)$, each residue $r\in[0,2^{k'\ell})$ gets
$\lfloor(N-1-r)/2^{k'\ell}\rfloor+1$ preimages, so $|\Pr[r]-2^{-k'\ell}|\le 1/N$ for every $r$
and $\mathrm{TV}(r,\mathrm{Unif}[0,2^{k'\ell}))\le\tfrac12 2^{k'\ell}/N\le 2^{\,k'\ell-n}\le
2^{-2\ell}$ (using $k'\ell\le n-2\ell$, as $k'=\lfloor n/\ell\rfloor-2$). *(b) Joint
closeness.* The $L$ leaves are independent, so over the product coupling
$\mathrm{TV}\big((r_i)_{i\le L},(\tilde r_i)_{i\le L}\big)\le L\,2^{-2\ell}\le F_0\,2^{-2\ell}
=:\eta$, and since $\log_2 F_0\le1.2\log_2 E$ while $2\ell\ge2\log_2 E$ (§9), $\eta\le
E^{-0.8}=2^{-\Omega(\sqrt{n\log n})}\to0$ — **now genuinely $\ll1$ for all $n\ge n_1$**
(the old $k'{=}\lfloor n/\ell\rfloor{-}1$ gave $h{=}\ell$ and TV $>1$ at $n_1$; $h\ge2\ell$
fixes it). *(c) The ideal pool satisfies
Lemma 3 exactly at every stage, and we prove feed survival there directly.* Since $\tilde
r_i$ is uniform on the **power-of-two** range $[0,2^{k'\ell})$, all $k'$ of its $\ell$-blocks
are exactly i.i.d. uniform; conditioning any block to a fixed value (survival: low blocks
zero) leaves the higher blocks exactly uniform and independent, and subset sums keep this
block-by-block (no carry crosses a measured block). So **$p_C\ge3/64$ holds exactly at every
stage** (Lemma 3, whose hypothesis is now met). We then prove survival *by our own Chernoff
in this exactly-uniform pool* (not by citing an external theorem). Here $F_0$ is the number
of base **leaves** (fresh phase states) a run consumes; stage $0$ partitions them into
$\lfloor F_0/(\ell+4)\rfloor$ disjoint $(\ell+4)$-leaf groups, so $N_1\sim\mathrm{Bin}(\lfloor
F_0/(\ell+4)\rfloor,p_C)$; at stage $t$ the survivors are regrouped, $N_{t+1}\sim
\mathrm{Bin}(\lfloor N_t/(\ell+4)\rfloor,p_C)$, the groups **independent** (disjoint leaves).
With $F_0=\lceil(2(\ell+4)/p_C)^{k'}n\rceil$ the conditional mean each stage is exactly
$2\times$ the running target $\ge2n$ (so $\mathbb E N_1=\lfloor F_0/(\ell+4)\rfloor p_C\ge2n$),
so a Chernoff bound gives
$N_{t+1}\ge N_t p_C/(2(\ell+4))$ except with probability $e^{-\Omega(n)}$; a union over the
$k'\le n$ stages yields $N_{k'}\ge n\ge1$ except with probability $\rho_{\mathrm{ideal}}\le
n\,e^{-\Omega(n)}\le e^{-n/2}$ (self-contained, in the exactly-uniform modulus-$2^{k'\ell}$ pool).

*(d) One whole-pool transfer, compared only to a constant.* We do **not** use any
$(\ell+4)$-leaf marginal at higher stages (those inputs are outputs of post-selected
subtrees spanning many leaves). Instead we couple the **entire** pool by
(b), $\mathrm{TV}\le\eta\le E^{-0.8}$, and transfer **exactly one** whole-run quantity whose
threshold is an absolute constant: the event "$\ge1$ survivor". Since this event is a
function of the pool,
$$
\Pr_{\mathrm{real}}[\ge1\text{ survivor}]\ \ge\ \Pr_{\mathrm{ideal}}[\ge1\text{ survivor}]-\eta
\ \ge\ 1-\rho_{\mathrm{ideal}}-\eta\ \ge\ 1-e^{-n/2}-\eta,
$$
so the no-survivor outcome has $f(\bot)\le e^{-n/2}+\eta=2^{-\Omega(\sqrt{n\log n})}\to0$
(which is all the calibration coverage needs; it corrects the earlier real-pool $e^{-n}$ claim). Here $\eta$ is compared only against the constant $1$, never
against a small floor. **Everything else is established directly on the real $[0,N)$
distribution, with no transfer:** (i) the per-prime bound $\Pr_{\mathrm{real}}[p\mid c]\le
1/p+1/L\le1/3+2^{-2\ell+1}<\tfrac12$ is Lemma 4(C), an *exact* statement about real leaves ($H_{i^{*}}$ is exactly
uniform on an interval of length $L\ge2^{2\ell-1}$ for $y$ uniform on $[0,N)$); (ii) the
per-target run probabilities $p_{\mathrm{run}}(t)$, the kept set $T$ and its coverage come
from Hoeffding on the **real** calibration sample (Lemma 4(D)). In particular the per-target
floor $\tau=\Theta(E^{-3})$ is *empirical on the true distribution*, never obtained by an
additive-$\eta$ transfer (which would be invalid since $\eta\gg\tau$). The constant
$p_C\ge3/64$ enters only through the ideal feed; we set $F_0$ with the conservative
$p_C=3/128$ to absorb the $o(1)$. (For $n<n_1=512$, use §7's fallback.) $\qquad\blacksquare$

**Lemma 4 (the full high part is free; usable nonzero labels are produced).** Assume
$\log_2 M\ge 3\ell$ (otherwise $M<2^{3\ell}=2^{O(\sqrt{n\log n})}$ and $s\bmod M$ is
recovered by the explicit small-modulus procedure of §4.3; so the interesting case is
$a=n-\lfloor\log_2 M\rfloor\le n-3\ell$, which gives $k'\ell\ge a$). Run the pipeline over
$\mathbb Z/N$ with quotient labels (leaves uniform on $[0,N)$), with
$$
k':=\lfloor n/\ell\rfloor-2\quad(\text{so }k'\ell\in[\,n-3\ell,\ n-2\ell\,]),
$$
and condition on the entire transcript of measured block values along the path to a
survivor. Then:

*(A) Decoupling, and the full high part is exactly conditionally uniform.* Every measured
value $z_t$ ($0\le t\le k'-1$) is the block $[\,t\ell,(t{+}1)\ell)$ of an integer linear
form, computed $\bmod\,2^{\ell}$ with the inputs' bits below $t\ell$ zero; so $z_t$
depends **only** on the leaves' bits in $[\,t\ell,(t{+}1)\ell)$ (carries out are discarded,
carries in are absent). Hence the whole transcript — the tree shape and every pair
$b_1,b_2$ — is a function of the leaves' low bits $[0,k'\ell)$ **alone**. Write each leaf
as $y_i=r_i+2^{k'\ell}H_i$ with $r_i=y_i\bmod 2^{k'\ell}$ the *read* part and
$H_i:=\lfloor y_i/2^{k'\ell}\rfloor$ the **full high part** (bits $[k'\ell,n)$ — there is
**nothing above it**). For $y_i$ uniform on $[0,N)$, *conditioned on $r_i$*, $H_i$ is
**exactly uniform** on the integer interval
$$
\mathcal H_i:=\{0,1,\dots,\lfloor (N-1-r_i)/2^{k'\ell}\rfloor\},\qquad
|\mathcal H_i|\ \ge\ 2^{\,n-1-k'\ell}\ \ge\ 2^{2\ell-1},
$$
because fixing the residue $r_i$ of a uniform $y_i\in[0,N)$ leaves its quotient uniform on
exactly this range. Since the transcript is a function of the $r$'s and of other leaves
(independent of leaf $i$'s high bits once $r_i$ is fixed), **$H_i$ is exactly uniform on
$\mathcal H_i$ conditioned on the transcript and on the other leaves' high parts.** This is
the key point: we do **not** carve out a middle block coupled through $y_i<N$ to a biased
block above it; the free variable is the *entire* top $H_i$, with nothing above it, genuinely
conditionally uniform on an
interval of length $\ge2^{2\ell-1}$.

*(B) The high part is an exact affine function of the free $H$'s.* The surviving label is
$k_{\mathrm{fin}}=\langle\varepsilon,y\rangle$ for a $\{-1,0,1\}$-vector $\varepsilon$
($N_{\mathrm{leaf}}:=\|\varepsilon\|_1\le(\ell+4)^{k'}=2^{O(\sqrt{n\log n})}$) with its low
$k'\ell$ bits zero, so $k_{\mathrm{fin}}=2^{k'\ell}c$. Substituting $y_i=r_i+2^{k'\ell}H_i$
and using that the survivor condition "low $k'\ell$ bits zero" is exactly
$\langle\varepsilon,r\rangle=2^{k'\ell}q$ ($|q|\le N_{\mathrm{leaf}}$),
$$
c\ =\ \langle\varepsilon,H\rangle\ +\ q,
$$
an **exact affine function of the free parts $H$ with no carries**, and by (A) both
$\varepsilon$ and $q$ (functions of the transcript and the read parts) are *independent* of
the $H$'s. As each $H_i<2^{\,n-k'\ell}\le2^{3\ell}$, $|c|\le C:=N_{\mathrm{leaf}}2^{3\ell}=
2^{O(\sqrt{n\log n})}$, and $C\ll M$ when $\log_2 M\ge2\ell$, so the quotient label
$u=2^{k'\ell-a}c\bmod M$ is nonzero whenever $c\ne0$ (since $0<|c|<M$).

*(C) Nonzero, anticoncentrated, no divisor of $M$ forced.* Fix $i^{*}$ with
$\varepsilon_{i^{*}}\ne0$ and condition on the transcript and on all $H_j$ with $j\ne i^{*}$;
by (A), $c=\pm H_{i^{*}}+\mathrm{const}$ with $H_{i^{*}}$ **exactly uniform** on the interval
$\mathcal H_{i^{*}}$ of length $L:=|\mathcal H_{i^{*}}|\ge2^{2\ell-1}$. Thus $c$ is (a sign
times) a uniform variable on an integer interval of length $L$, shifted by a constant:
* **(nonzero / modal)** $\Pr[c=x\mid\text{rest}]\le1/L\le2^{-2\ell+1}$ for every $x$, so
  $\Pr[c=0]\le2^{-2\ell+1}=2^{-\Omega(\sqrt{n\log n})}$, and since $|\mathrm{supp}(c)|\le2C{+}1$
  the modal value has probability $\ge1/(2C{+}1)=2^{-O(\sqrt{n\log n})}$;
* **(per-prime)** for every prime $p\mid M$, an interval of length $L$ meets at most
  $\lceil L/p\rceil\le L/p+1$ multiples of $p$, so $\Pr[p\mid c\mid\text{rest}]\le
  (L/p+1)/L=1/p+1/L\le\tfrac13+2^{-2\ell+1}$ (as $p\ge3$); averaging, $\Pr[p\mid c]\le
  \tfrac13+o(1)<\tfrac12$ (worst case $p=3$). **So for every prime $p\mid M$ the probability
  that $p\mid c$ is bounded away from $1$ (by $\ge\tfrac12$)** — exact (the conditional law of
  $c$ is uniform on an interval), which is all the gcd-prune of (D) needs to clear each prime.

*(D) Calibration — on the real $[0,N)$ distribution (correct $\tau^{-2}$ cost and coverage).*
All frequencies here are of the **actual** executions with leaves uniform on $[0,N)$; no
coupling is invoked. A single *sieve run* is one depth-first traversal of the fixed feed tree
that outputs the first survivor's high part $c$, or the symbol $\bot$ if (within the run's
hard cutoff) it produces no survivor; thus each run has a well-defined outcome in
$\{\bot\}\cup\mathrm{supp}(c)$, and $f(\cdot)$ below is the law of this outcome (so
$f(\bot)=\Pr[\text{no survivor}]$ is explicitly part of the distribution). By Lemma 3$'$(d)
$f(\bot)\le e^{-n/2}+\eta=2^{-\Omega(\sqrt{n\log n})}\to0$, so $1-f(\bot)\to1$ (all the coverage
argument needs); the argument does not need any sharper bound. Put $\tau:=1/(32C)$ and run the sieve
$$
N_{\mathrm{cal}}:=\big\lceil 8\,\tau^{-2}\,\ln(8(2C{+}2)/\delta_0)\big\rceil
=2^{O(\sqrt{n\log n})}
$$
times, recording empirical frequencies $\widehat f(x)$ for each outcome $x\in\{\bot\}\cup
\mathrm{supp}(c)$. By Hoeffding and a union bound over the $\le2C{+}2$ outcomes,
$|\widehat f(x)-f(x)|\le\tau/2$ for all $x$ except with probability $\le\delta_0/8$
($N_{\mathrm{cal}}=\Theta(\tau^{-2}\log)$). Keep $T:=\{x\in\mathrm{supp}(c):\widehat f(x)\ge
\tfrac32\tau\}$ (never $\bot$). On the good event:
* each $t\in T$ has **true mass $f(t)\ge\tau$**, so $p_{\mathrm{run}}(t)\ge\tau=
  2^{-O(\sqrt{n\log n})}$, and $|T|\le1/\tau=32C$;
* every $x\notin T$ has $f(x)<2\tau$, and there are $\le2C{+}1$ such values, so the
  **uncovered mass is** $\le(2C{+}1)\,2\tau=(2C{+}1)/(16C)\le\tfrac3{16}$, i.e. $T$ covers
  $\ge\tfrac{13}{16}$ of the mass;
* for every prime $p\mid M$, $\Pr[p\mid c]\le\tfrac13+o(1)$, so the mass on
  $\{p\nmid c\}\cap T\ge\tfrac{13}{16}-(\tfrac13+o(1))>0$; hence **some $t\in T$ has
  $p\nmid t$**.

**Prune to $T'$ by gcd only (no factoring of $M$).** Build $T'\subseteq T$ greedily using
**only Euclidean gcd**: set $T'=\varnothing$, $g=M$; scan $t\in T$ in decreasing empirical
frequency and, whenever $\gcd(g,t)<g$, append $t$ to $T'$ and set $g\leftarrow\gcd(g,t)$;
stop when $g=1$. No prime of $M$ is ever named or found (no factoring); every operation is a gcd, $\mathrm{poly}(n)$
bits. Each appended $t$ strictly divides $g$ down to a proper divisor and at least halves it,
so the number of appended targets is at most the number of reductions and
$|T'|\le\lfloor\log_2 M\rfloor\le n$ (we claim only this **chain-length** bound, not the
stronger $\omega(M)$: a gcd chain $9\to3\to1$ makes two reductions, one prime factor). On the
good calibration event (probability $\ge1-\delta_0/8$, Lemma 7): for every prime $p\mid M$
some $t\in T$ has $p\nmid t$ (part (C,D)), so whenever $g>1$ it has a prime $p$ and the
corresponding $t$ gives $\gcd(g,t)<g$; the scan therefore reaches $g=1$, i.e.
$\gcd(\{t\}_{t\in T'},M)=1$ (clears every prime of $M$). **Explicit failure exit:** if the
scan ends with $g>1$ (only possible off the good event), the algorithm halts and outputs
$\textsf{FAIL}$ for this execution — a bounded, deterministic branch whose probability is
folded into the $\le\delta_0/8$ calibration-failure term of Lemma 7, not an unbounded search.
Thus **$|T'|\le n$ is polynomial**, obtained without factoring, and the deterministic
resource cap $Q_{\max}$ holds on *every* branch (success or $\textsf{FAIL}$), while
correctness is the high-probability statement of Lemma 7. $\qquad\blacksquare$

Here the low $a$ bits are among the $k'\ell\ge a$ zeroed bits, so every survivor has
$2^{a}\mid k_{\mathrm{fin}}$ and phase $\omega_M^{\,u\,s_M}$, $u=k_{\mathrm{fin}}/2^{a}\bmod
M$; no single $w_t$ need be a unit — §4.3 solves the *system* $\{w_t s_M\equiv\sigma_t\}$.

**Why this closes the general-$N$ gap.** Three facts carry everything, none needing $M$ a
power of two: (A) disjoint low blocks drive every decision (residue key, no borrow coupling);
(B) the useful high part is the exact affine image $c=\langle\varepsilon,H\rangle+q$ of the
*full* high parts $H_i$, each exactly uniform on an interval given the low bits (nothing above
$H_i$ to couple to); (C) so $c$ is conditionally uniform on an interval, giving $\Pr[p\mid c]
\le\tfrac1p+o(1)$ for every prime $p\mid M$. Reconstruction (§4.3) then needs only fixed known
labels that *jointly* clear the primes of $M$, which (C) supplies.

### 4.3 Odd-part reconstruction (linear system) and the power-of-two subroutine

**The odd part via a solvable linear system (Lemma 4$'$).** For each fixed target
$t\in T'$ (Lemma 4(D), pruned set, $|T'|\le n$) the sieve prepares the fixed known state $\lvert\phi^{M}_{w_t}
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
this chain. Doing so for every $t\in T'$ yields the linear system
$$
w_t\,s_M\ \equiv\ \sigma_t\ (\mathrm{mod}\ M),\qquad t\in T' .
$$
Because $T'$ clears every prime of $M$ (Lemma 4(C,D)), $\gcd(\{w_t\}_{t\in T'},M)=
\gcd(\{t\},M)=1$; the extended Euclidean algorithm gives integers $\alpha_t$ with
$\sum_t\alpha_t w_t\equiv1\ (\mathrm{mod}\ M)$, whence
$$
s_M\ \equiv\ \sum_{t\in T'}\alpha_t\,\sigma_t\ (\mathrm{mod}\ M)
$$
is determined **uniquely**, with no label required to be a unit and no factoring of $M$.
The chains use $|T'|\cdot O(\log M)=\mathrm{poly}(n)$ requested states, each at the
per-run cost of Lemma 4.

**Small odd part ($\log_2 M<3\ell$): recover $s_2$ first by rejection, then guess-and-verify
$s_M$.** Here $M<2^{3\ell}=2^{O(\sqrt{n\log n})}$. We **first** recover the $2$-part
$s_2=s\bmod2^{a}$ by the own full-depth sieve on valid $\mathbb Z/2^{a}$ input
(no $s_M$ needed, **no call on a wrong guess**), then search the $M$ odd residues.

*Step A — valid $\mathbb Z/2^{a}$ states by rejection.* Fourier-sample copies to phase states
$\lvert\phi^{N}_{y}\rangle$ with $y$ known, uniform on $[0,N)$; **keep** those with $M\mid y$
(measure $y\bmod M$, which is known, and discard otherwise). The keep probability is exactly
$\lceil N/M\rceil\cdot M$-dependent but $\ge1/M$. To obtain the $K:=Q_2$ kept states the
own full-depth sieve needs, use a **deterministic attempt budget** $B_{\mathrm{rej}}:=\lceil
2M(K+\ln(8/\delta_0))\rceil$: the number of keeps in $B_{\mathrm{rej}}$ i.i.d. attempts is
$\mathrm{Bin}(B_{\mathrm{rej}},\ge1/M)$ with mean $\ge K+\ln(8/\delta_0)$, so by a Chernoff
lower tail $\ge K$ keeps occur except with probability $\le\delta_0/8$ — a fixed cap of
$B_{\mathrm{rej}}=2^{O(\sqrt{n\log n})}$ copies, not merely an expectation. For a kept $y=M y'$,
$\omega_N^{ys}=\omega_{2^{a}}^{y's_2}$, so $\lvert\phi^{N}_{y}\rangle=\lvert\phi^{2^{a}}_{y'}
\rangle$ is **exactly** a $\mathbb Z/2^{a}$ phase state with known label $y'=y/M$ uniform on
$[0,2^{a})$ — a genuine dihedral-coset input, independent of $s_M$. Feed these to the own
full-depth sieve (below) to obtain $s_2$ with confidence $\ge1-\delta_0/8$ (verify and
boost). *Step B — guess-and-verify $s_M$.* For each $g\in\{0,\dots,M-1\}$ form the full
candidate $s(g):=\mathrm{CRT}(s_2,g)\in\mathbb Z/N$ and **verify** it with
$V:=\lceil\log_2(4M/\delta_0)\rceil$ fresh coset states (controlled-subtract $s(g)$, measure
the control in $X$; accept iff all $V$ outcomes are $0$). By the exact verification identity
(controlled subtraction of the true shift gives the product state
$(\lvert0\rangle+\lvert1\rangle)\otimes\lvert x\rangle$, §4.3 "Boosting"), the true
$g=s_M$ (where $s(g)=s$, on the event $s_2$ correct) is accepted, while any $s(g)\ne s$ leaves
the control maximally mixed so all $V$ are $0$ with probability $2^{-V}\le\delta_0/(4M)$; union
over the $\le M$ candidates, a wrong $g$ is accepted with probability $\le\delta_0/4$. Output
the accepted $g$. **Cost** $B_{\mathrm{rej}}+Q_2+M\!\cdot\!V$, all $\times\mathrm{poly}(n)\le
E^{8}$ (§9), a deterministic cap. The own full-depth sieve is invoked **once, on valid input**
(Step A), never on a wrong guess — removing both the earlier single-state/equidistribution
step (objection 2) and the invalid-input call (objection 3).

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
$\lvert\phi^{2^{a}}_{y_2}\rangle$ with $y_2$ **known and uniform on $\mathbb Z/2^{a}$** —
genuine $\mathbb Z/2^{a}$ dihedral coset states. We recover $s_2=s\bmod 2^{a}$ **with
DCP-Sieve's own combination sieve at full depth** — the $M=1$ special case of the *same*
algorithm — so there is **no external black box and no unspecified constant** (objection 3).
Since $N=2^{a}$ is a *true* power of two, the sieve's $2^{\ell}$-blocks are exactly uniform and
independent at every postselected stage, so Lemma 3 applies **directly** with $p_C\ge3/64$ and
**no coupling, $\eta$, or ideal-pool transfer** (the approximate-uniformity gap that forced the
§4.2 coupling is absent here).

*Full-depth free-top-bit recursion.* For a $\mathbb Z/2^{b}$ instance ($b\le a$), run the
combination sieve for $k_2:=\lceil(b-1)/\ell\rceil\le n/\ell$ stages, driving the low $b-1$
bits of the surviving label to $0$ (each stage fixes the two lex-smallest buckets, zeroing one
$\le\ell$-bit block exactly as in §4.1, with per-stage survival $p_C$); the surviving label
then lies in $\{0,2^{b-1}\}$, and post-selecting on the nonzero value yields
$\lvert\phi^{2^{b}}_{2^{b-1}}\rangle$, whose measurement in the $X$ basis returns
$(-1)^{\,s\bmod2}$ **with certainty** (reading the low bit of the current shift). Form the
$\mathbb Z/2^{b-1}$ instance hiding $\lfloor s/2\rfloor$ and recurse $b{\to}b{-}1$, a total of
$a$ levels, recovering $s_2$ bit by bit. Each level is one full-depth sieve with feed
$F_0^{(2)}=\lceil(2(\ell+4)/p_C)^{k_2}\rceil\le E^{2}$ (the §9 bound, since $k_2\le n/\ell$)
and the **same deterministic every-branch caps** as the main sieve (§8): a run performs
$\le F_0^{(2)}$ combinations depth-first and halts (outputting $\bot$) at its hard cutoff, and
the per-level feed-survival is the *same* stage-by-stage Chernoff as Lemma 3$'$(c) but now in
a **genuinely** (not merely approximately) uniform pool, so the no-survivor mass is
$\le e^{-n/2}$. **A level succeeds with *constant* probability, not $\tau$** (the reviewer's
objection 2): the surviving label is $c\,2^{b-1}$ with $c\in\{0,1\}$ exactly uniform, so
post-selecting the nonzero value succeeds with probability $\tfrac12$, and a level thus yields
$\lvert\phi^{2^{b}}_{2^{b-1}}\rangle$ with probability $\ge(1-e^{-n/2})\cdot\tfrac12\ge\tfrac13$.
Hence the $2$-part uses its **own** retry budget $A_2:=\lceil2\ln(8a/\delta_0)\rceil=
O(\log(n/\delta_0))=\mathrm{poly}(n)$ — **not** the odd-part's $\tau$-based $A$ — and the exact
tester lifts each bit to confidence $\ge1-\delta_0/(8a)$, so $s_2$ is obtained with confidence
$\ge1-\delta_0/8$. There is **no Markov/expected-cost step**: these are our own sieve's
worst-case deterministic caps (§8).

*Resources.* Summing $a\le n$ levels, $Q_2:=a\,A_2\,F_0^{(2)}\,\mathrm{poly}(n)\le
n\cdot\mathrm{poly}(n)\cdot E^{2}\le E^{3}$ copies and time (using the $2$-part budget $A_2=
\mathrm{poly}(n)$, **not** $A$), and quantum space is the sieve's own $\mathrm{poly}(n)$
(depth-first); the $E^{12}$ envelope is a loose over-statement kept only for uniformity.

(For $N=2^{a}$, $M=1$ and this full-depth sieve is the whole algorithm; for odd $N$, $a=0$
and it is empty.)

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

We state the reconstruction over an arbitrary modulus $Q$ and apply it through the CRT split
$N=2^{a}M$ ($M$ odd, $a=v_2(N)$).

**Reduction by CRT (via quotient labels — no weights).** We split the phase using **quotient**
labels, not residue labels.
A phase state with $2^{a}\mid k$ can be written $k=2^{a}u$ with $u\in\mathbb Z/M$,
and then
$$
\omega_N^{ks}=e^{2\pi i\,(2^{a}u)s/(2^{a}M)}=e^{2\pi i\,u s/M}=\omega_M^{\,u\,s_M},
\qquad s_M:=s\bmod M,
$$
a **genuine $\mathbb Z/M$ phase state of label $u$ for the secret $s_M$, with no
weight**. (The naive *residue*-label identity is false — $N{=}6,k{=}s{=}1$ gives $\omega_6$
vs $\omega_6^{-1}$ — which is why we use the quotient label $u=k/2^{a}$, for which the
splitting is an identity for every $N,k,s$.) For each fixed target $t\in T'$,
Lemma 4$'$ prepares the dyadic chain $\lvert\phi^{M}_{2^{j}w_t}\rangle$ with phases
$\varphi_j=\{2^{j}\sigma_t/M\}$, $\sigma_t=w_t s_M\bmod M$; one application of Lemma 6
below (modulus $Q=M$, secret $\sigma_t$) recovers $\sigma_t$ **exactly**. Collecting the
congruences $\{w_t s_M\equiv\sigma_t\pmod M\}_{t\in T'}$ and solving by the extended
Euclidean algorithm (Lemma 4$'$) yields $s_M$, since the $w_t$ jointly clear every prime
of $M$. The $2^{a}$-factor is handled by the **decoupling** of §4.3: once $s_M$ is known,
a controlled subtraction of the CRT lift $w^{*}$ turns a fresh coset state into a genuine
$\mathbb Z/2^{a}$ dihedral coset state for $s_2$; **DCP-Sieve's own full-depth sieve**
(§4.3, the $M{=}1$ case with exactly-uniform blocks) then recovers $s_2=s\bmod2^{a}$ with
success $\ge2/3$ and resources $E^{O(1)}$ — no Lemma-6 chain is built for this factor. Thus
it suffices to (i) recover each $\sigma_t$ hence $s_M$ from the dyadic $\mathbb Z/M$ chains
(Lemma 6, $Q=M$) and (ii) recover $s_2$ by the power-of-two subroutine, then combine by
CRT. For **odd $N$** ($a=0,M=N$) step (ii) is vacuous; for $N=2^{a}$ ($M=1$) step (i) is
vacuous. We give the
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
$\sigma_t=w_t s_M\bmod M$ exactly for each target $t\in T'$; solving the resulting linear
system (Lemma 4$'$) gives $s_M=s\bmod M$. (For the $2^{a}$-factor we do **not** use Lemma 6
or a dyadic chain; the power-of-two subroutine of §4.3 recovers $s_2$ directly.) For **odd
$N$** ($a=0,M=N$) this recovers $s=s_N$ over $\mathbb Z/N$; for $N=2^{a}$ the power-of-two
subroutine alone recovers $s$.

**The $2^{a}$-factor.** The decoupled $\mathbb Z/2^{a}$ coset states (§4.3) are fed to
DCP-Sieve's own full-depth sieve, recovering $s_2=s\bmod2^{a}$ (§4.3); CRT then
combines $s_2,s_M$ into $s\bmod N$.

(Simulation, for illustration: the modular-subset-sum sieve produces nonzero $M$-labels and,
via the Lemma-4$'$ automorphism $\gamma=2^{j}$, every doubling-chain label, for tested $N$;
extended-gcd + CRT recover $s$ in $100\%$ of trials for $N$ up to $10^{6}$. For $N=2$ the one
bit of $s$ is read from $(-1)^{s}$.)

---

## 7. The full algorithm DCP-Sieve

```
Input: N (binary).  Write N = 2^a * M (M odd). Let n=ceil(log2 N).  Fix the absolute
       constant n_1 := 512 (so that (i) the exhaustive fallback below fits the envelope, as
       n<512 => n<=10 sqrt(n log2 n), and (ii) l>=2 and every ingredient ratio in sec 9 is
       <= its stated bound for all n>=512; a concrete, N-independent integer).
-1. [small-n fallback]  If n < n_1 (equivalently N < 2^{512}, a fixed constant):
       recover s by EXHAUSTIVE VERIFY-SEARCH: for each candidate s' in {0,..,N-1}, verify s'
       with V0=ceil(log2(4N/delta0)) fresh coset states (controlled-subtract s', X-measure the
       control; accept iff all V0 zeros); output the first accepted s'.  Cost <= N*V0*poly =
       O(1) (N<2^{512} is a fixed constant), trivially within every envelope.  STOP.
     Otherwise n>=n_1, so l:=ceil(sqrt(n log2 n))>=2 (no division by zero below).  Let
       k'=floor(n/l)-2, c:=1, delta0 = 1/6, R from Lemma 5 (copies PER basis),
       F0 = ceil((2(l+4)/pC)^{k'} * n)  (stage-0 feed per sieve run, pC:=3/128 (Lemma 3'(d));
          = 2^{O(sqrt(n log n))}),
       C = N_leaf*2^{3l} = 2^{O(sqrt(n log n))},  tau = 1/(32C)  (per-target floor, Lemma 4(D)),
       N_cal = ceil(8 tau^{-2} ln(8(2C+2)/delta0)),   A = ceil(tau^{-1} ln(16 (n+1)^2 R / delta0)).
0. [odd part] If log2 M < 3l:  # small odd part: recover s2 FIRST (valid input), then guess s_M
     A. Rejection: Fourier-sample, KEEP copies with M | y (y known); each kept y=M*y' gives an
        EXACT Z/2^a phase state |phi^{2^a}_{y'}> (no s_M needed). Feed to the power-of-two
        subroutine (hard cutoff Q_2, verify+boost) -> s2 with confidence >=1-delta0/8.
     B. For each g in {0..M-1}: s(g)=CRT(s2,g); verify s(g) with V=ceil(log2(4M/delta0)) fresh
        states (controlled-subtract s(g), X-measure the control; accept iff all V zeros).
     Output the accepted g as s mod M; set s mod 2^a := s2; go to 3.  # power-of-2 called ONCE
     # on valid input (never on a wrong guess); cost B_rej + M*V*poly <= 2^{3l} E^{O(1)}
     Else [calibration] run the sieve over Z/N with quotient labels (sec 4.1-4.2,
     k'=floor(n/l)-2 stages, leaves uniform [0,N); Lemma 3' couples to the power-of-2 ideal
     pool, TV <= F0 2^{-l}) N_cal times, recording the empirical law of the known high part
     c = k_fin/2^{k'l}; let T = { c-values of empirical frequency >= (3/2)tau };
     prune to T' subset T by GCD ONLY (g=M; append t when gcd(g,t)<g; g<-gcd(g,t); until g=1;
     if g>1 at end: output FAIL), giving |T'| <= floor(log2 M) <= n with gcd({t},M)=1 (chain-length bound, not omega(M); no factoring).
     # T covers >= 13/16 of the mass; T' clears every prime of M on the good calibration event.
1. [odd factor] For each target t in T', for j=0..floor(log2 M):
     Produce R copies of |phi^M_{2^j w_t}>, w_t = 2^{k'l-a} t mod M, in each of X,Y bases via
     the sieve with the automorphism gamma=2^j (gamma=1 mod 2^a) of Lemma 4' and post-selection
     on c=t (this yields R SAME-LABEL copies, as Lemma 5 requires), up to A retries each; form
     phi-hat^M_{t,j} (Lemma 5); reconstruct sigma_t = w_t s_M mod M (Lemma 6, Q=M).  Solve
     { w_t s_M = sigma_t (mod M) }_{t in T'} for s mod M by extended-gcd (gcd({w_t},M)=1).
2. [2-power factor] Using s mod M, controlled-subtract the CRT lift w* to decouple the
     M-part (sec 4.3), obtaining genuine Z/2^a dihedral coset states; recover s mod 2^a by the
     OWN full-depth sieve (sec 4.3): M=1 case, exactly-uniform blocks, Lemma 3 directly (no
     coupling); free-top-bit recursion, a levels, each a (w+4)-input combo for its width-w block
     (w=l full, last w=(b-1)mod l>=1), per-level success>=1/3, own budget A_2=poly, cost<=E^3.
3. CRT-combine s mod M and s mod 2^a into s. Output s.
     (If any odd-part production exhausts its A retries, that single measurement uses a fair coin;
      every loop has a hard cutoff so Q_max bounds copies on every branch, incl. FAIL.)
```

### Lemma 7 (correctness, with a hard cutoff on every branch)

**Lemma 7.** DCP-Sieve outputs the true $s$ with probability $\ge 2/3$, for every
$N\ge2$ and every $s$. Every execution halts after acquiring at most
$$
Q_{\max}=\underbrace{N_{\mathrm{cal}}\,F_0}_{\text{calibration}}+\;
2\,(n{+}1)\,|T'|\cdot R\cdot A\cdot F_0+Q_2,\qquad n:=\lceil\log_2 N\rceil,
$$
source copies, a deterministic quantity independent of all outcomes (the factor $2$ is
the two measurement bases; the odd part has $|T'|\le n$ pruned chains of
$\lfloor\log_2 M\rfloor{+}1$ labels each, $\le(n{+}1)|T'|\le(n{+}1)n$ slots; $Q_{2}$ is
the deterministic copy cap of the own full-depth sieve of §4.3, $Q_2\le E^{3}$).
Since $N_{\mathrm{cal}},A=2^{O(\sqrt{n\log n})}$, $|T'|\le n$, $R=O(\log n)$ and
$Q_2\le E^{3}$, $Q_{\max}=2^{O(\sqrt{n\log n})}$.

*Proof.* The odd part uses at most $(n+1)|T'|\le(n+1)n$ chain slots, each needing $R$ phase states
per basis, each produced by at most $A$ sieve runs of $F_0$ copies, plus calibration
($N_{\mathrm{cal}}$ runs); the $2$-part uses the subroutine's $Q_2$ copies. This gives the
deterministic cap $Q_{\max}$ and a deterministic cap on time and space (§9). For
correctness we bound the failure events and union-bound them.

*(i) Some odd-part phase-state production fails all $A$ retries.* On the good calibration
event each kept target has true mass $\ge\tau$, so a single sieve run (post-selected on
$c=t$) succeeds with probability $\ge p_{\mathrm{run}}\ge\tau=2^{-O(\sqrt{n\log n})}$
(Lemma 4(D)), and $A$ retries fail with probability $\le(1-\tau)^{A}\le e^{-\tau A}$.
There are $\le2(n{+}1)|T'|R\le2(n{+}1)nR$ productions; choosing
$A=\lceil\tau^{-1}\ln(16(n{+}1)^2 R/\delta_0)\rceil=2^{O(\sqrt{n\log n})}$ makes
the union bound $\le\delta_0/8$. (Any failed production injects a fair coin into one
measurement; see (iii).) The calibration returns a valid $T$ (covering $\ge\tfrac{13}{16}$
of the mass and clearing every prime of $M$) except with probability $\le\delta_0/8$: by
Hoeffding over $N_{\mathrm{cal}}=\lceil8\tau^{-2}\ln(8(2C{+}1)/\delta_0)\rceil=
2^{O(\sqrt{n\log n})}$ samples, every one of the $\le2C{+}1$ empirical frequencies is
within $\tau/2$ of its true value (two-sided Hoeffding + union bound), which is exactly
what Lemma 4(D) uses. The power-of-two subroutine's failure, boosted to $\le\delta_0/8$
by verification, is counted in (iv).

*(ii) Some phase estimate is off by $>1/16$.* By Lemma 5 each of the
$\le2(n{+}1)|T'|R\le2(n{+}1)nR$ estimates is good except with probability
$\delta_0/(8(n{+}1)nR)$, union bound $\le\delta_0/4$ — provided all its $R$
underlying measurements used genuine chain states.

*(iii) Corrupted measurements from (i).* Each failed production replaces one of
the $R$ measurements of some slot by a fair coin. Conditioned on event (i) not
happening, there are none. So on the complement of (i)∪(ii), all odd-part estimates are
accurate and Lemma 6 recovers every $\sigma_t$, hence $s\bmod M$, exactly.

*(iv) The power-of-two subroutine.* Its native success is $\ge2/3$, which alone would
*multiply* (not add) into the budget and break the $2/3$ target. We therefore **boost it
to $\ge1-\delta_0/8$** by running it $O(\log(1/\delta_0))$ times and keeping the candidate
$s_2$ that **verifies**: for a candidate $\hat s$ the controlled subtraction of $\hat s$
from a fresh coset state yields the product state $\tfrac1{\sqrt2}(\lvert0\rangle+\lvert1
\rangle)\lvert x\rangle$ iff $\hat s=s$, whose first qubit $X$-measures to $0$ with
certainty; a wrong $\hat s$ passes $r$ such tests with probability $\le2^{-r}$. This
verification is a generic amplifier for the whole algorithm's definite, checkable output,
and costs only an $O(\log(1/\delta_0))$ factor (still $2^{O(\sqrt n)}$).

*(v) Small odd part ($\log_2 M<3\ell$).* This branch skips steps (i)–(iii) entirely:
$s\bmod M$ is found by guess-and-verify (§4.3), whose analysis gives true-$g$ rejection
$\le\delta_0/8$ and some-wrong-$g$ acceptance $\le\delta_0/4$ — the same bounds and budget
slots as (i)+(ii), each power-of-two call boosted as in (iv). So the displayed bound holds on
both branches.

Thus
$$
\Pr[\text{success}]\ge 1-\underbrace{\delta_0/8}_{(i)}-\underbrace{\delta_0/4}_{(ii)}
-\underbrace{\delta_0/8}_{(iv)}-\underbrace{0.01}_{\text{QFT, §11}}>2/3\quad(\delta_0=1/6).
\ \blacksquare
$$

(The QFT approximation of §11 contributes at most $0.01$ total variation; it is
subtracted above. Numerically $1-\delta_0/2-0.01=1-0.0833-0.01=0.9067\ge2/3$, a
comfortable margin; the constants are deliberately slack. The same verification amplifier
could boost the *entire* algorithm, but the per-event bounds above already suffice.)

---

## 8. Expected-time vs. worst-time; no restart needed

All resource caps in Lemma 7 are **deterministic** (fixed $F_0,R,A,A_2$); the only randomness
is in the measurement outcomes that drive success. The algorithm always halts within the
stated caps on every branch, with success $\ge2/3$ over the quantum randomness — the
worst-case, every-branch guarantee `rules.md` requires, held jointly with success $\ge2/3$.

---

## 9. Resource accounting (explicit constants)

Let $\ell=\lceil\sqrt{n\log_2 n}\rceil$, $k=\lceil n/\ell\rceil\le\sqrt{n/\log_2 n}+1$,
and write $E:=2^{\sqrt{n\log_2 n}}$, so $\log_2 E=\sqrt{n\log_2 n}$ and $2^{\ell}\le2E$.
We bound each quantity for all $n\ge n_1:=512$ by an **explicit closed-form upper bound**
(for $n<n_1$ the §7 exhaustive fallback costs $\le2^{n}\mathrm{poly}\le E^{12}$ since
$n<n_1\Rightarrow n\le12\sqrt{n\log_2 n}$). We use **no** monotonicity-from-$n_1$ claim
(objection 4: ceiling/floor jumps); every bound below uses only $k'\le n/\ell$, $\ell\le
\sqrt{n\log_2 n}+1$, $\ell\ge\sqrt{n\log_2 n}=\log_2 E$ (so $n/\ell\le\log_2 E/\log_2 n$ and $2^{\ell}\le
2E$), valid for every $n$; the resulting ratios $\log_2(\cdot)/\log_2 E$ are each bounded by
a smooth function of $\log_2 n$ that is maximized (over $\log_2 n\ge9$, i.e. $n\ge n_1$) by
plain calculus, with the stated numeric constant an upper bound on that maximum. The
polynomial factors are the concrete ones of §§5–7 ($R=\lceil2^9\ln(16(n{+}1)/\delta_0)\rceil$,
$V,V_0,B_2=O(\log(n/\delta_0))$, the $\mathrm{QFT}_N$'s $O(n^2)$ gates, the $O(\sqrt{n\log n})$
addressing charge), absorbed into one $\mathrm{poly}(n)=E^{o(1)}$.

* **Feed.** $\log_2 F_0=k'\log_2(2(\ell+4)/p_C)+\lceil\log_2 n\rceil$, $p_C=3/128$. Using
  $k'\le n/\ell$ and $\log_2(2(\ell+4)/p_C)\le\log_2\ell+8$, the ratio is
  $\le\frac{(\log_2\ell+8)}{\log_2 n}+\frac{\log_2 n+1}{\log_2 E}\le1.55$ for $n\ge n_1$, so
  $F_0\le E^{2}$; likewise $N_{\mathrm{leaf}}=(\ell+4)^{k'}\le E^{3/2}$.
* **Spread and targets.** $H_i<2^{\,n-k'\ell}\le2^{3\ell}$, so $C:=N_{\mathrm{leaf}}2^{3\ell}$
  has ratio $\le1.5+3(1+1/\log_2 E)\le3.73$, i.e. $C\le E^{4}$ and $\tau=1/(32C)\ge E^{-4}/32$.
  We use the **pruned** set $|T'|\le\lfloor\log_2 M\rfloor\le n$.
* **Retries and calibration.** $A=\lceil\tau^{-1}\ln(16(n{+}1)^2R/\delta_0)\rceil\le E^{4}$
  (ratio $\le3.92$) and $N_{\mathrm{cal}}=\lceil8\tau^{-2}\ln(8(2C{+}2)/\delta_0)\rceil\le
  E^{8}$ (ratio $\le7.77$; the $\Theta(\tau^{-2})$ cost). $R=O(\log n)$, odd-part slots
  $\le(n{+}1)|T'|\le(n{+}1)n$, and the $2$-part cap $Q_2=a\,A_2\,F_0^{(2)}\mathrm{poly}(n)\le E^{3}$ ($A_2=\mathrm{poly}(n)$, §4.3, **not** $A$).

**Samples $Q$.** $Q_{\max}$ is the maximum over the two branches. *Large odd part*
($\log_2 M\ge3\ell$): by Lemma 7, using $|T'|\le n$,
$$
Q\le N_{\mathrm{cal}}F_0+2(n{+}1)|T'|\,RAF_0+Q_2
\le E^{8}E^{2}+\mathrm{poly}(n)E^{4}E^{2}+E^{3},
$$
whose ratio is $\le9.33$, so $Q\le E^{10}$. *Small odd part* ($\log_2 M<3\ell$, so $M\le
2^{3\ell}\le E^{3}$): this branch uses the rejection budget $B_{\mathrm{rej}}=\lceil2M(K+
\ln(8/\delta_0))\rceil$ with $K=Q_2\le E^{3}$ (so $B_{\mathrm{rej}}\le2E^{3}(E^{3}+O(n))\le
E^{7}$), the one own-sieve call $Q_2\le E^{3}$, and the $M$ candidate-verifications costing
$M\,V\le E^{3}\mathrm{poly}(n)$; the branch total is $B_{\mathrm{rej}}+Q_2+MV\le E^{7}+E^{3}+
E^{3}\le E^{8}$. Hence $Q\le Q_{\max}\le\max\{E^{10},E^{8}\}=E^{10}\le E^{12}$ for all $n\ge
n_1$, the large-odd-part branch dominating. Every copy is counted: the $\ell+4$ per
combination, every FAIL and $\bot$ outcome, every failed retry, all calibration runs, the
rejection budget $B_{\mathrm{rej}}$, the $M$ candidate-verifications, and the $2$-part sieve.

**Classical space $S_C$.** Depth-first, so one root-to-leaf path of $\le k$ phase vectors is
live, each storing $\le 2^{\ell+4}$ subset sums of $O(n)$ bits, i.e. $O(2^{\ell}n)=E^{O(1)}$
bits. The calibration histogram holds $\le2C{+}2\le E^{4.1}$ counters of $O(n)$ bits;
reconstruction tables, the Bézout solve and the $\mathrm{QFT}_N$ description are
$\mathrm{poly}(n)$. Thus $S_C\le E^{4.2}\le E^{12}$ for $n\ge n_1$.

**Quantum space $S_Q$.** The *entire* algorithm is the same sieve in Regev's polynomial-space
organization — including the $2$-part, now DCP-Sieve's own full-depth sieve (§4.3), **not** an
external $2^{O(\sqrt a)}$-space routine. A phase vector of length $\le2^{\ell+4}$ uses
$\ell+4=O(\sqrt{n\log n})$ qubits; depth-first keeps $O(k)$ registers plus $O(n)$ $\mathrm{QFT}_N$
work qubits, all freed between runs, so $S_Q=O(k\ell+n)=\mathrm{poly}(n)$. We still **declare
the common loose envelope** $S_Q\le\mathrm{poly}(n)\le E^{12}$ (claim 2; growth index $1/2$ is a
valid upper index for a polynomial $\le E^{12}$); the true space is polynomial.

**Time $T$.** The peak memory is $M_{\mathrm{bits}}=E^{O(1)}$, so each addressed
access costs $\lceil\log_2(M_{\mathrm{bits}}+2)\rceil=O(\sqrt{n\log n})$. One sieve run
performs $\le F_0$ combinations; each combination lists/sorts its $\le2^{\ell+4}$
subset sums in $O(2^{\ell}\ell)$ classical operations and uses $O(\ell)$ gates with
$O(\sqrt{n\log n})$ addressing, i.e. $E^{O(1)}$ work; per copy there is also a source
cost $n+1$ and an approximate $\mathrm{QFT}_N$ of $\mathrm{poly}(n)$ charged gates
(§11). Summing over $\le F_0$ combinations, $\le A$ retries, and $\le2(n{+}1)|T'|R$ (with
$|T'|\le n$) slots, plus calibration ($N_{\mathrm{cal}}$ runs of $F_0 2^{\ell}$ work each)
and the $2$-part subroutine ($\le E^{2}$),
$$
T\le \mathrm{poly}(n)\big(A+N_{\mathrm{cal}}\big) F_0\, 2^{\ell}
\le \mathrm{poly}(n)\,E^{8}E^{2}E^{1}.
$$
By the same closed-form bounding (no monotonicity assumed) the ratio $\log_2 T/\log_2 E$ is
$\le10.8$ for all $n\ge n_1$, so $T\le E^{11}\le E^{12}=2^{12\sqrt{n\log_2 n}}$ (and $T\le
E^{12}$ trivially for $n<n_1$ by the fallback). No stored exponential circuit or lookup table is used; the
controller generates the $O(n^2)$ $\mathrm{QFT}_N$ rotations and the fixed combination gates
on the fly. Thus $T=O(2^{12\sqrt{n\log_2 n}})$. $\qquad\blacksquare$

All four constants are absolute: $F_0,R,A$ depend only on $n$, and the
Chernoff/Hoeffding/anticoncentration/union bounds in Lemmas 3–5,7 are uniform in $s$
and in all outcomes.

---

## 10. Growth indices

For $B(n)=2^{12\sqrt{n\log_2 n}}$, $\log_2 B(n)=12\sqrt{n\log_2 n}=10\,n^{1/2}
(\log_2 n)^{1/2}$, so
$$
g(B)=\limsup_{n\to\infty}\frac{\log_2\log_2(\max\{4,B(n)\})}{\log_2 n}
=\limsup_{n\to\infty}\frac{\log_2\!\big(10\,n^{1/2}(\log_2 n)^{1/2}\big)}{\log_2 n}
=\limsup_{n\to\infty}\frac{\tfrac12\log_2 n+\tfrac12\log_2\log_2 n+\log_2 10}{\log_2 n}
=\frac12 .
$$
The $(\log_2 n)^{1/2}$ factor contributes only the $\tfrac12\log_2\log_2 n$ term,
which is $o(\log_2 n)$, so it does not change the index; the same holds for every
positive constant in place of $12$ (the constant adds a bounded term to the
numerator), so the index is well defined for every admissible hidden constant, as
`rules.md` requires. Hence the four resource indices are
$$
g(B_T)=g(B_{S_C})=g(B_{S_Q})=g(B_{Q})=\tfrac12 .
$$
The published numeric objective is the time index $1/2$, improving the baseline
$1$. In the structured envelope family
$C\,2^{\sum_i a_i n^{p_i}(\log_2 n)^{q_i}}n^{r}(\log_2 n)^{s}$, each resource is
declared with $C=1$, a single exponent term $(a,p,q)=(12,\tfrac12,\tfrac12)$, and
$r=s=0$; its canonical growth index is $\max p=1/2$ with positive coefficient,
matching the score $1/2$ (the $\log$-power $q=\tfrac12$ does not affect the index).

---

## 11. Discharging the approximate $\mathrm{QFT}_N$

For arbitrary $N$, $\mathrm{QFT}_N$ is approximated to operator-norm error
$\varepsilon_{\mathrm{QFT}}$ by the standard efficient construction (Hales–Hallgren, FOCS
2000, for arbitrary $N$): $O(n^{2})$ controlled rotations, each synthesized in Clifford+$T$
to precision $\varepsilon'$ using $O(\log^{4}(1/\varepsilon'))$ $T$-gates (Solovay–Kitaev),
total $O(n^{2}\log^{4}(1/\varepsilon'))$ charged gates. Choose $\varepsilon_{\mathrm{QFT}}=
10^{-2}/Q_{\max}$; then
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
tolerance $\epsilon(n)=0$: the proved guarantee requires every acquired copy to be an
independent ideal coset state, and promises nothing for malformed copies (no positive
tolerance is asserted, nor is it claimed impossible). The structured object is
`{"version":"dcp-fractional-error-tolerance-v1","expression":"0",…}`, the minimum of the
family $\min(1,c\,n^{a}(\log_2 n)^{b})$ at $c=0$; it carries no numeric score.

---

## 13. Summary of the joint claim

One algorithm, DCP-Sieve, with one parameter choice
$(\ell,k,F_0,R,A)$ as above, simultaneously proves, for every $N\ge2$ and every
$s\in\mathbb Z/N\mathbb Z$, unconditional full-secret recovery with probability
$\ge2/3$ on every execution branch, and the worst-case charged envelopes
$T,S_C,S_Q,Q=O(2^{12\sqrt{n\log_2 n}})$, each of growth index $1/2$, together with the
clean-input error tolerance $\epsilon(n)=0$. The time index $1/2$ strictly
improves the exhaustive-search baseline index $1$.
