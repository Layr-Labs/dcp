# Asymmetric two-level representation tables for few-copy decoding

Let \(N\ge2\) and \(n=\lceil\log_2 N\rceil\). Set \(k=n\) when either \(50\cdot2^n\ge99N\), or \(n\ge576\) and \(4\cdot2^n\ge 5N\). Set \(k=n+1\) otherwise. This algorithm acquires exactly \(k\) independent ideal copies, sets \(D=2^k\), and recovers \(s\bmod N\) with unconditional probability greater than \(2/3\). It reduces branchwise charged total work to \(O(2^{(21/50)n})\) and peak classical workspace to \(O(2^{(173/500)n})\) while keeping \(S_Q=O(n)\) and \(Q=k=O(n)\). The improvement over symmetric four-part representation decoding comes from two coupled changes: (1) an asymmetric signed representation split \(x=l+h\) that shrinks the quantum right-half pool \(S_R\) at the cost of a larger left pool \(S_L\), and (2) a two-level classical representation split \(l=l_A+l_B\) that builds the filtered left table \(L_w\) via four-part enumeration on \(l_A,l_B\) and a streamed two-pointer merge with batched deduplication.

## Phase rows and ideal rank erasure

Write (\omega=exp(2\pi i/N)) and use translation (U|x\rangle=|x+1\bmod N\rangle), extended by the identity on padding. A Fourier eigenvector with eigenvalue (\omega^b) has coefficients (\omega^{-bx}). Measuring the eigenvalue on the position register of a source copy gives a uniform (b\in\mathbb Z/N\mathbb Z) and leaves the row \((|0\rangle+\omega^{bs}|1\rangle)/\sqrt2\). Indeed the position inner products on the two arms differ by the factor (\omega^{bs}), for every offset (x). Use the bounded approximate implementation below in the actual algorithm.

For the (k) independent labels (b_i), let (F(x)=\sum_i b_i x_i\bmod N) for a binary word (x) and let (m_z=|{x:F(x)=z}|). Order the solutions within each fiber by binary word, with zero-based rank (r(x)). The tensor product phase state, after the reversible change of encoding (|x\rangle\mapsto|F(x),r(x)\rangle), is
$$
  D^{-1/2}\sum_{z=0}^{N-1}\omega^{sz}|z\rangle
     \sum_{0\le r<m_z}|r\rangle .
$$
For each nonempty fiber, erase the rank by applying an \(m_z\)-dependent unitary sending its normalized uniform state to the rank basis state zero. After that operation the residue amplitude on \(z\) is \(\omega^{sz}\sqrt{m_z/D}\). The ideal probability to observe the eigenvector \(N^{-1/2}\sum_{z<N}\omega^{sz}|z\rangle\) is
$$
 P_b=\frac{(\sum_z\sqrt{m_z})^2}{ND}.
$$
The actual decoder applies phase estimation for \(U\) on the residue register. The desired eigenvalue is \(\omega^{-s}\), so rounding and negating return \(s\). Orthogonality of the residue eigenvectors ensures that all other components can only add to the probability of returning \(s\).

## Averaging the ideal success probability

For each nonzero word \(x\), \(F(x)\) is uniform modulo \(N\), because some coefficient is 1. If two nonzero words are distinct, their two rows contain a pair of columns with determinant \(+1\) or \(-1\). If their supports intersect, take a common column and one in the symmetric difference. If they are disjoint, take one column from each. Conditioning on the other labels gives an invertible two-column map over \(\mathbb Z/N\mathbb Z\). Thus indicators \([F(x)=z]\) for different nonzero words are pairwise independent for every fixed \(z\), including for composite \(N\). The zero word contributes the deterministic term \([z=0]\).

Let \(\mu=D/N\), so \(5/4\le\mu<4\). For each fixed label vector use \(E_z\) for averaging over all \(N\) residues, and set \(M_2=E_z m_z^2\). Since \(E_z m_z=\mu\), Hölder's inequality gives
$$
 \mu=E_z[(\sqrt{m_z})^{2/3}(m_z^2)^{1/3}]
       \le (E_z\sqrt{m_z})^{2/3}M_2^{1/3}.
$$
Therefore \(P_b\ge\mu^2/M_2\). For the expected second moment, the means are \((D-1)/N+[z=0]\). The mean-over-\(z\) square of their deviation from \(\mu\) is \((1-1/N)/N\). The variance at each \(z\) is \((D-1)(1-1/N)/N\) by pairwise independence. Adding these contributions yields \(\mathbb E M_2=\mu^2+\mu(1-1/N)\). Convexity of the reciprocal gives \(\mathbb E P_b\ge\mu/(\mu+1)\), which is at least \(3/4\) for \(\mu\ge3\).

For \(99/50\le\mu\le3\), sharpen the second-moment bound using the final uniform label. Let \(c_z\) be the fiber counts for the first \(k-1\) labels alone, and \(\lambda=\mu/2\ge99/100\). Conditional on that prefix, choose \(z\) and the last label independently and uniformly. Then \(m_z=c_z+c_{z-b_k}\), a sum of two independent draws \(X,Y\) from the prefix's empirical histogram. Let \(a,b,c\) be the conditional probabilities that \(X\) is odd, positive even, or zero, respectively. The probability of a positive even sum is \(a^2+b^2+2bc\ge(a+b)^2/2\).

Writing \(M'_2=E_z c_z^2\), Cauchy–Schwarz gives \(a+b\ge \lambda^2/M'_2\). The prefix second-moment calculation is identical to the calculation above with \(2^{k-1}\) words. Thus \(\mathbb E M'_2=\lambda^2+\lambda(1-1/N)\), and Jensen gives \(\mathbb E(a+b)\ge\lambda/(\lambda+1)\). A further Jensen inequality shows that the unconditional probability of a positive even \(m_z\) is at least \(\frac12(\lambda/(\lambda+1))^2\).

For any nonnegative \(u\), set \(h(u)=\sqrt3\,u/2-u^2/(6\sqrt3)\). The difference \(\sqrt u-h(u)\) equals \(\frac{\sqrt3}{2}t(t-1)^2(t+2)\) with \(t=\sqrt{u/3}\). It is nonnegative and exceeds \(1/16\) on the positive even integers. At \(u=2\) and \(u=4\), the strict estimates are \(\sqrt2-7/(3\sqrt3)>1/16\) and \(2-10/(3\sqrt3)>1/16\). For \(u\ge4\), the factorization is increasing because \(t>1\) and all its positive factors increase. Combining the even-count probability with the exact second-moment bound gives
$$
 \mathbb E_b E_z\sqrt{m_z}
 \ge \frac{8\mu-\mu^2}{6\sqrt3}+\frac1{32}\left(\frac{\lambda}{1+\lambda}\right)^2.
$$
For \(2\le\mu\le3\), division of the first term by \(\sqrt\mu\) gives \(\sqrt\mu(8-\mu)/(6\sqrt3)\). Its derivative has the sign of \(8-3\mu\), so its minimum on this interval is at an endpoint. The value at 2 is \(\sqrt{2/3}\), and the value at 3 is \(5/6\). Since \(P_b=(E_z\sqrt{m_z})^2/\mu\), Jensen on this square yields the uniform estimate
$$
 \mathbb E P_b\ \ge\ \left(\sqrt{2/3}+\frac{1}{128\sqrt3}\right)^2
 > \frac23+\frac1{160}.
$$
On \(99/50\le\mu\le2\), that first normalized term is increasing by the same derivative check. The second normalized term is at least \((99/199)^2/(32\sqrt2)\). Their sum is greater than \(2051/2500\), since
$$
 \frac{8124}{10000}\frac{301}{300}
 + \frac{(99/199)^2}{32(99/70)} > \frac{2051}{2500}.
$$
Here \(8124/10000<\sqrt{33/50}\) and \(99/70>\sqrt2\), by squaring. Also \((2051/2500)^2>2/3+1/160\). Jensen's inequality on the square as above gives the same ideal success bound in this range. The bound also holds when \(\mu\ge3\), by the preceding \(3/4\) estimate.

## A wider n-copy window from bounded factorial moments

Let \(k=n\), \(D=2^k\), \(\mu=D/N\in[5/4,2)\), and \(V=m_z\) for an independent uniform residue \(z\). Fix \(1\le r\le10\). For an ordered tuple of distinct binary selectors, the equations saying that their sums all equal \(z\) have a coefficient matrix whose columns are the ordinary \(r\)-bit patterns and a final column of minus ones. Let \(d\) be its rational rank.

If, for each coordinate, two ordinary columns differ only in that coordinate, their integer span contains all the unit vectors. The matrix then induces a surjection onto \((\mathbb Z/N\mathbb Z)^r\). Its uniform input therefore gives probability \(N^{-r}\) of zero. In general take a nonsingular \(d\)-by-\(d\) minor \(A\), and condition on all variables other than those selected columns. The number of possible choices for those variables is at most \(|\det A|\), including for composite \(N\). Indeed the kernel size of \(A\) modulo \(N\) equals its cokernel size over that finite group, which is the index of \(A\mathbb Z^d+N\mathbb Z^d\) in \(\mathbb Z^d\). This is at most the lattice index \(|\det A|\). By Hadamard, \(|\det A|\le d^{d/2}\le10^5<2^{17}\). The probability is thus at most \(2^{17}/N^d\).

For a given coordinate the binary cube partitions into \(2^{r-1}\) pairs along that axis. A full-rank tuple missing an edge along that axis is contained in a set selecting one endpoint from each pair. There are \(2^{2^{r-1}}\) such sets, and at most \((2^{r-1})^k\) tuples per set. Union over the \(r\) axes. For deficient rank, the column span is one of at most \(2^{rd}\) spans of \(d\) binary vectors, counting the final column with its sign reversed. It contains the all-ones vector. Select \(d\) coordinates giving an injective projection, and express each omitted coordinate as a linear form of the selected coordinates. A form with only one nonzero coefficient must have that coefficient one because of the all-ones vector, but this duplicates a selected coordinate on every ordinary column, contrary to distinct selector rows. Every omitted coordinate thus has at least two nonzero coefficients. Fix one such form and two nonzero coefficients. On every two-bit face of the projected cube in those positions, the four values \(a,a+b,a+c,a+b+c\), with \(bc\ne0\), cannot all belong to \(\{0,1\}\). If all were binary, both nonzero differences from \(a\) would have to equal \(1-2a\), which would place the fourth value outside the set. Thus at most \(3\cdot2^{d-2}\) cube points can correspond to binary vectors in the span. If \(d=1\) no such deficient tuple exists by the same distinctness argument. The number of tuples in a given deficient span is bounded by \(((3/4)2^d)^k\).

The baseline estimate for \(\mathbb E(V)_r\) is \((D)_r/N^r\), with falling factorials. Its absolute error on full-rank exceptions is at most
\[
 r\,2^{2^{r-1}}(2^{17}+1)\mu^r 2^{-k}\le 2^{544-k}.
\]
The absolute error from deficient rank is at most
\[
 \sum_{d=1}^{r-1}2^{rd}(2^{17}+1)\mu^d(3/4)^k
 \le 2^{121}(3/4)^k .
\]
Both estimates use the sum of actual and baseline bounds on each exceptional tuple. The difference \(\mu^r-(D)_r/N^r\) is at most \(\binom r2\mu^r/D\) by bounding the chance of a repeat in \(r\) independent uniform words. Since \((3/4)^5<1/4\), for \(k\ge576\) the three errors together are less than \(2^{-16}\). Dividing by \(r!\) shows that \(\mathbb E\binom Vr\) differs from the Poisson moment \(\mu^r/r!\) by less than \(2^{-16}\).

For a nonnegative integer \(v\), integration by parts and the Gaussian integral give
\[
 \sqrt v=\frac1{2\sqrt\pi}\int_0^\infty (1-e^{-vt})t^{-3/2}\,dt.
\]
Write \(u=1-e^{-t}\). The alternating binomial sum for \(1-(1-u)^v\) truncated at degree 10 is a lower bound, with gap at most \(\binom v{11}u^{11}\), by applying the two successive Bonferroni bounds to the union of \(v\) independent events of probability \(u\). After integrating, each coefficient of the signed moment sum has magnitude at most one, since \(u^r\le u\). For \(Y\) Poisson of mean \(\mu\), using its factorial moments then gives
\[
 \mathbb E\sqrt V\ge\mathbb E\sqrt Y-\left(10/2^{16}+2^{11}/11!\right).
\]
The normalized Poisson expectation \(\mathbb E\sqrt{Y/\mu}\) increases with \(\mu\). For \(\mu_1\le\mu_2\), thin \(Y_2\) by keeping each count with probability \(\mu_1/\mu_2\). The thinned count \(Y_1\) has mean and Poisson parameter \(\mu_1\) by its generating function, and \(\mathbb E[Y_1/\mu_1\mid Y_2]=Y_2/\mu_2\). Apply conditional Jensen.

For an explicit rational certificate at \(\mu_*=5/4\), the Taylor sum for \(e^{5/4}\) through degree 8 plus \(8/7\) times the degree-9 term is less than \(3491/1000\) and bounds the entire exponential above. For the first eight positive Poisson masses bound \(\sqrt j\) below by \(a_j/100000\) with \(a_j=(100000,141421,173205,200000,223606,244948,264575,282842)\), as checked by squaring. This yields
\[
 L=\frac{1000}{3491}\sum_{j=1}^8 \frac{a_j}{100000}\frac{(5/4)^j}{j!}
 \le \mathbb E\sqrt{\operatorname{Pois}(5/4)} .
\]
Write \(\varepsilon_0=10/2^{16}+2^{11}/11!\). Exact rational arithmetic gives \((L-\varepsilon_0)^2/(5/4)>2/3+1/400\). Monotonicity of the normalized Poisson expectation, and \(\mu\ge5/4\), imply the same lower bound for \((\mathbb E\sqrt V)^2/\mu\). Jensen over the label-dependent average of the square root proves the ideal success bound for every modulus in this branch. With listing cap \(H=1024\), the earlier projection bound costs less than \(1/800\), and adding the readout and synthesis costs still uses less than the \(1/400\) margin.

## Direct bounded listing and its coherent interface

Set the absolute cap (H=1024). The direct finite fallback implements an approximate clean lookup for the entire sorted fiber of (z), on all (z) such that (m_z\le H). Its output is a fixed-length array of (H) words tagged with validity bits, with invalid slots at the end. Every gate bound also applies to (z) outside this guarantee.

In the following idealized analysis of the listing circuit, a search trial prepares a uniform (k)-bit candidate. The mark checks that the candidate sums to (z) and differs from all valid words previously selected. It computes the modular sum by controlled additions of each label into a rolling register using exact ripple logic. Each constant modular addition can be evaluated in fresh scratch, swapped into place and cleared using the inverse addition, with identity on padded values. Only a constant number of linear-sized words, counters and scratch registers are live. Use probability (1/2) to run no Grover steps. Otherwise choose (j) uniformly from (0,\ldots,J-1), where (J=2^{\lceil k/2\rceil+2}), and apply (j) Grover steps. Recompute the mark and return the word only if it is valid. For (q) remaining matches among (D) candidates, write (\sin^2\theta=q/D). If (q>D/2), the no-step branch yields success probability greater than (1/4) after including its probability. If (1\le q\le D/2), the success averaged over (j) is
$$
 \frac{1}{J}\sum_{j=0}^{J-1}\sin^2((2j+1)\theta)
 \ge \frac{1}{2}-\frac{1}{2J|\sin 2\theta|}\ge \frac{3}{8} .
$$
The first inequality sums the geometric series and the second uses (\sin 2\theta\ge \sqrt{2/D}) and (J\ge4\sqrt D). Thus the mixture succeeds with probability at least (1/8) whenever any match remains. If (q=0), the mark check rejects every trial.

Run (512) trials per slot and pick the first valid result, if any. Repeat for all (H) slots, excluding earlier valid results. Set the value in each invalid slot to zero during selection. Sort the selected results by validity then binary value. For (m_z\le H), all slots agree with the desired listing except with probability at most
$$
 \delta=H(7/8)^{512}<2^{-80}.
$$
This holds by conditioning on the earlier trial outputs, then applying the union bound. Verification and exclusion ensure no duplicates or false matches. The sort is a fixed reversible sequence of compare-and-swap operations with recorded swap flags.

The above analysis is of the measured version. The implementation stores each trial's candidate and all its control coins without measuring. It computes selection from these registers using computational-basis reversible gates. Subsequent trials use the selection as controls and fresh candidate registers. Squaring amplitudes of the retained orthogonal histories gives the same joint law as in the measured version. There are absolute constant numbers of trials, slots, selection registers and sorting flags. For a trial with a coherent iteration count, execute (J-1) stages, each with a zero-based index and guarded by the strict comparison that the count exceeds the index and by the branch coin. The uniform candidate comes from Hadamards. Guard the phase marker by controlling the final sign after computing its predicate. Guard diffusion by using the candidate-wide Hadamards unconditionally around the guarded reflection of the all-zero word. Controlled signs, comparisons, and these reflections have exact Clifford+T circuits using Toffoli, X, CNOT and Z. No controlled arbitrary rotations are needed for this subroutine.

For fixed good (z), write (V_z) for this unitary with its listing in a designated scratch register. Apply (V_z), XOR the listing into an output array, then apply (V_z^{-1}). Its action on zero scratch differs in vector norm by at most (2\sqrt\delta) from an ideal XOR of the true listing leaving scratch unchanged. Indeed on the success component before XOR the two XOR operations agree, and the norm of the remaining component is at most (\sqrt\delta). The same bound holds with an arbitrary initial XOR target and entangled reference, since (V_z) acts on neither. It holds in superposition over good (z) by orthogonality of the retained (z) register. We also use the inverse of this clean lookup, which is the same circuit.

## Asymmetric two-level signed representation classes

Split the \(k\) coordinates into four consecutive blocks of sizes \(k_j\) differing by at most one. For each part \(j\in\{1,2,3,4\}\) set \(u_j=\lfloor k_j^{2/3}\rfloor\). A central weight tuple \(w=(w_1,w_2,w_3,w_4)\) consists of integers with \(|w_j-k_j/2|\le u_j\) and \(0\le w_j\le k_j\). Let \(G\) be the number of central weight tuples, ordered lexicographically. On part \(j\), define the asymmetric split parameters:
$$
 p_{1,j}=\left\lfloor\frac{358 w_j}{500}\right\rfloor,\qquad
 a_j=\left\lfloor\frac{41(k_j-w_j)}{500}\right\rfloor,\qquad
 b_j=\left\lfloor\frac{k_j-w_j}{100}\right\rfloor.
$$
Set \(\alpha_j=p_{1,j}+a_j\) and \(\beta_j=b_j\). For each tuple \(w\) and part \(j\):
- The left part class \(\mathcal L_{w,j}\) consists of ternary words in \(\{-1,0,+1\}^{k_j}\) with \(\alpha_j\) entries equal to \(+1\) and \(\beta_j\) entries equal to \(-1\).
- The right part class \(\mathcal R_{w,j}\) consists of ternary words in \(\{-1,0,+1\}^{k_j}\) with \(w_j-p_{1,j}+b_j\) entries equal to \(+1\) and \(a_j\) entries equal to \(-1\).
- The split left part classes \(\mathcal L_{A,w,j}\) and \(\mathcal L_{B,w,j}\) consist of ternary words in \(\{-1,0,+1\}^{k_j}\) with \((\lfloor\alpha_j/2\rfloor,\lfloor\beta_j/2\rfloor)\) and \((\lceil\alpha_j/2\rceil,\lceil\beta_j/2\rceil)\) counts of \((+1,-1)\), respectively.

Let \(\mathcal L_w=\prod_{j=1}^4\mathcal L_{w,j}\), \(\mathcal R_w=\prod_{j=1}^4\mathcal R_{w,j}\), \(\mathcal L_{A,w}=\prod_{j=1}^4\mathcal L_{A,w,j}\), and \(\mathcal L_{B,w}=\prod_{j=1}^4\mathcal L_{B,w,j}\). Let \(S_{L,\min},S_{L,\max}\) be the extrema of \(|\mathcal L_w|\), \(S_{R,\min},S_{R,\max}\) be the extrema of \(|\mathcal R_w|\), and \(S_{A,\min},S_{A,\max}\) be the extrema of \(|\mathcal L_{A,w}|\) and \(|\mathcal L_{B,w}|\) over all central tuples \(w\). Write \(A_{w,j}=|\mathcal L_{A,w,j}|\) and \(B_{w,j}=|\mathcal L_{B,w,j}|\). All cardinalities are computed exactly by the controller using binomial products.

For any binary word \(x\in\{0,1\}^k\) with central weight tuple \(w\), choosing \(p_{1,j}\) of the \(w_j\) ones in part \(j\) for \(l\) (and the remaining \(w_j-p_{1,j}\) for \(h\)), and choosing \(a_j\) zeros for \((+1,-1)\) and \(b_j\) zeros for \((-1,+1)\) in part \(j\), yields exactly
$$
 R_w=\prod_{j=1}^4\binom{w_j}{p_{1,j}}\frac{(k_j-w_j)!}{a_j!\,b_j!\,(k_j-w_j-a_j-b_j)!}
$$
representations \(x=l+h\) with \(l\in\mathcal L_w\) and \(h\in\mathcal R_w\). Each left half \(l\) uniquely determines \(h=x-l\). Moreover, for any fixed \(l\in\mathcal L_w\), partitioning its \(\alpha_j\) positive coordinates into \(\lfloor\alpha_j/2\rfloor\) and \(\lceil\alpha_j/2\rceil\) and its \(\beta_j\) negative coordinates into \(\lfloor\beta_j/2\rfloor\) and \(\lceil\beta_j/2\rceil\) yields exactly
$$
 R_{L,w}=\prod_{j=1}^4\binom{\alpha_j}{\lfloor\alpha_j/2\rfloor}\binom{\beta_j}{\lfloor\beta_j/2\rfloor}
$$
disjoint-support representations \(l=l_A+l_B\) with \(l_A\in\mathcal L_{A,w}\) and \(l_B\in\mathcal L_{B,w}\). Notice that every \(l_A\) representing \(l\) has support contained in \(\operatorname{supp}(l)\) and signs forced by \(l\). Write \(R_{\min}=\min_w R_w\) and \(R_{L,\min}=\min_w R_{L,w}\).

## Public guards and two-level classical table construction

Take \(r_1=\lfloor 4000n/10000\rfloor\), \(P_1=2^{r_1}\), \(r=\lfloor 6747n/10000\rfloor\), and \(P=2^r\), so \(P_1\mid P\). Independently select uniform \(c_{w,1}\in\mathbb Z/P_1\mathbb Z\) and \(c_w\in\mathbb Z/P\mathbb Z\) for each central tuple \(w\). For any signed word \(v\), write \(F_{\mathrm{int}}(v)=\sum_i b_i v_i\) with canonical \(0\le b_i<N\).

Define the support-signing and restriction bounds \(B_A=\max_w 2^{\sum_j(\lfloor\alpha_j/2\rfloor+\lfloor\beta_j/2\rfloor)}\), \(B_L=\max_w 2^{\sum_j(\alpha_j+\beta_j)}\), \(B_R=\max_w 2^{\sum_j(w_j-p_{1,j}+a_j+b_j)}\), \(B_4=\max_w \binom{k}{u_A} 2^{2\sum_j\lceil\beta_j/2\rceil}\),
$$
 B_{AB,x}=\max_w\max_{\star\in\{\lfloor\cdot\rfloor,\lceil\cdot\rceil\}}\prod_{j=1}^4\sum_{v_j=0}^{a_j}\binom{w_j}{\star(\alpha_j/2)-v_j}\frac{(k_j-w_j)!}{v_j!\,\star(\beta_j/2)!\,(k_j-w_j-v_j-\star(\beta_j/2))!},
$$
and
$$
 B_{\mathrm{priv}}=\max_w\frac{1}{R_w R_{L,w}}\prod_{j=1}^4\sum_{v_j=0}^{a_j}\binom{p_{1,j}}{u_j}\binom{w_j-u_j}{p_{1,j}-u_j}\binom{a_j+b_j}{z_{A,j}}\binom{z_{A,j}}{\lfloor\beta_j/2\rfloor}\binom{k_j-w_j-z_{A,j}}{a_j+b_j-z_{A,j}}\binom{a_j+b_j-z_{A,j}}{\lceil\beta_j/2\rceil},
$$
where \(u_j=\lfloor\alpha_j/2\rfloor-v_j\) and \(z_{A,j}=v_j+\lfloor\beta_j/2\rfloor\) (interpreting out-of-range binomials as zero), where \(u_A=\sum_j(\lceil\alpha_j/2\rceil+\lceil\beta_j/2\rceil)\) and the binomial \(\binom{\min(k,3u_A)}{u_A}\) bounds the number of words in \(\mathcal L_{A,w}\cup\mathcal L_{B,w}\) supported inside the union of three fixed supports. The public checks require \(P\ge P_1\ge 4\), all factorials defined, \(\alpha_j\ge 2\), \(\beta_j\ge 2\), \(w_j-p_{1,j}+b_j>a_j\ge 2\), \(k_j-w_j\ge a_j+b_j\), and the size guards:
$$
\begin{split}
 2^{\lfloor 101208n/100000\rfloor} &\le S_{L,\min}\le S_{L,\max}\le 2^{\lceil 101210n/100000\rceil},\\
 2^{\lfloor 83951n/100000\rfloor} &\le S_{R,\min}\le S_{R,\max}\le 2^{\lceil 83953n/100000\rceil},\\
 2^{\lfloor 74532n/100000\rfloor} &\le S_{A,\min}\le S_{A,\max}\le 2^{\lceil 74535n/100000\rceil},\\
 R_{\min}&\ge\max\{2P,\,2^{\lfloor 67478n/100000\rfloor}\},\qquad
 R_{L,\min}\ge\max\{2P_1,\,2^{\lfloor 40399n/100000\rfloor}\},\\
 A_{w,j},B_{w,j}&\le 2^{\lceil 18635n/100000\rceil},\qquad
 \max(A_{w,1}A_{w,2},A_{w,3}A_{w,4},B_{w,1}B_{w,2},B_{w,3}B_{w,4})\le 2^{\lceil 37270n/100000\rceil}.
\end{split}
$$
Set the caps \(L_{A,b}=\lceil 2S_{A,\max}/P_1\rceil\), \(M_b=\lceil 2S_{A,\max}^2/(P_1 P)\rceil\), and \(L_b=\lceil 2S_{L,\max}/P\rceil\). Require also \(J_1^2\ge 256 P S_{R,\max}/S_{R,\min}\) and \(J_2^2\ge 128 M_{\mathrm{lo}}\) for \(J_1=2^{\lceil 3374n/10000\rceil+8}\), \(J_2=2^{\lceil 8245n/100000\rceil+8}\), and \(M_{\mathrm{lo}}=2G(k+1)S_{R,\max}/P\), together with \(\mathcal E\le 2^{-64}\) (defined below).

For each central tuple \(w\) sequentially:
1. Build \(L_{A,w}=\{l_A\in\mathcal L_{A,w}: F_{\mathrm{int}}(l_A)\equiv c_{w,1}\pmod{P_1}\}\) and \(L_{B,w}=\{l_B\in\mathcal L_{B,w}: F_{\mathrm{int}}(l_B)\equiv c_w-c_{w,1}\pmod{P_1}\}\) using the four-part rotated-heap merge modulo \(P_1\) (sorting each of the four part lists by its low sum modulo \(P_1\), running an ascending rotated-sequence heap iterator on parts 1 and 2 and a complementary rotated-sequence heap iterator on parts 3 and 4, and merging matching keys up to cap \(L_{A,b}\)), aborting globally if either list would exceed \(L_{A,b}\). Sort \(L_{A,w}\) by \(F_{\mathrm{int}}(l_A)\bmod P\) and \(L_{B,w}\) by \((c_w-F_{\mathrm{int}}(l_B))\bmod P\).
2. Perform a two-pointer merge of \(L_{A,w}\) and \(L_{B,w}\) by their keys modulo \(P\). Track the total number of matching pairs \((l_A,l_B)\) and abort globally if it would exceed \(M_b\). Whenever a matching pair has disjoint supports (equivalently \(l=l_A+l_B\in\mathcal L_w\)), append \((l, F_{\mathrm{int}}(l))\) to a temporary batch buffer of capacity \(L_b\).
3. Whenever the batch buffer reaches \(L_b\) entries (or at the end of the merge), sort the buffer lexicographically, remove duplicates in place, and merge it with the sorted deduplicated table \(D_w\) (initially empty), keeping unique entries and aborting globally if \(|D_w|\) would exceed \(L_b\). Discard \(L_{A,w}, L_{B,w}\), and the batch buffer before proceeding to the next tuple \(w\).

Each tuple uses \(O((A_{w,1}A_{w,2}+A_{w,3}A_{w,4}+L_{A,b}\log L_{A,b}+M_b)\operatorname{poly}(n))\) charged bit operations, since the batch sort-and-merge runs at most \(\lceil M_b/L_b\rceil\) times at cost \(O(L_b\operatorname{poly}(n))\) each. Peak classical space across all tuples is \(O((G L_b + L_{A,b} + \max_{w,j}(A_{w,j}+B_{w,j}))\operatorname{poly}(n))\).

## Variance bounds and fiber-weighted coverage

Each spectral label modulo \(P\) (or \(P_1\)) differs from uniform by at most \(P/N\) in total variation, so we analyze uniform low labels and add \(kP/N\) once. For any class \(\mathcal C\) of unequal positive and negative counts, two distinct words on different supports have a \(\pm 1\) two-column minor, while two distinct words on the same support cannot be negatives and have a nonzero minor of determinant at most \(2\). Thus Chebyshev's inequality bounds the probability that \(|\{v\in\mathcal C: F_{\mathrm{int}}(v)\equiv c\pmod Q\}|\) falls outside \([|\mathcal C|/(2Q), 2|\mathcal C|/Q]\) by \(4(Q+B_{\mathcal C})/|\mathcal C|\).
- Applying this to \(L_{A,w}, L_{B,w}\) modulo \(P_1\) over all \(G\) tuples gives failure probability at most \(8G(P_1+B_A)/S_{A,\min}\).
- For the right pool, for fixed labels and binary \(x\) with \(z=F(x)\), as \(c_w\) varies uniformly modulo \(P\), each target \(y=z+qN-c_w\bmod P\) is uniform, so the union bound over \(G(k+1)\) query types \((w,q)\) bounds the probability of any right pool outside \([S_{R,\min}/(2P), 2S_{R,\max}/P]\) by \(4G(k+1)(P+B_R)/S_{R,\min}\).
- For the deduplicated output table \(D_w\), every entry lies in \(\{l\in\mathcal L_w: F_{\mathrm{int}}(l)\equiv c_w\pmod P\}\). Applying Chebyshev's inequality directly to the full left class \(\mathcal L_w\) modulo \(P\) (whose positive and negative counts \(\alpha_j>\beta_j\) are unequal) bounds the probability that any \(D_w\) exceeds \(L_b\) by \(4G(P+B_L)/S_{L,\min}\).
- For a central binary \(x\) of tuple \(w\), let \(N_x\) count all disjoint-support joint triples \((l_A,l_B,h)\in\mathcal L_{A,w}\times\mathcal L_{B,w}\times\mathcal R_w\) with \(\operatorname{supp}(l_A)\cap\operatorname{supp}(l_B)=\emptyset\), \(l_A+l_B+h=x\), \(F_{\mathrm{int}}(l_A)\equiv c_{w,1}\pmod{P_1}\), and \(F_{\mathrm{int}}(l_A+l_B)\equiv c_w\pmod P\). Because disjointness forces \(l=l_A+l_B\in\mathcal L_w\) (and hence survival in \(D_w\)), there are exactly \(R_w R_{L,w}\) such triples, so \(\mathbb E N_x=R_w R_{L,w}/(P_1 P)\ge 4\). To bound \(\mathbb E N_x^2\) over uniform low labels without conditioning on \(l=l_A+l_B\), consider pairs of triples \((l_A,l_B,h)\) and \((l_A',l_B',h')\) with \(l'=l_A'+l_B'\):
  1. When \(l\ne l'\) and \((l_A,l_B,l_A',l_B')\) have four private coordinates (one nonzero in each vector and zero in the other three), the four columns form a diagonal \(\pm 1\) minor, so all four congruences hold with probability \(1/(P_1^2 P^2)\), contributing at most \((\mathbb E N_x)^2\).
  2. When \(l\ne l'\) and the four vectors have rank 4 without four private coordinates, at least one of \(l_A,l_B,l_A',l_B'\) has its support contained in the union of the other three. Since \(l_A,l_B\) are disjoint-support, e.g. \(\operatorname{supp}(l_A)\subseteq\operatorname{supp}(l')\) forces \(l_A\)'s \(u_j=\lfloor\alpha_j/2\rfloor-v_j\) ones on \(x\)'s ones (with \(0\le v_j\le a_j\)) to lie inside \(l'\)'s \(p_{1,j}\) ones and its \(z_{A,j}=v_j+\lfloor\beta_j/2\rfloor\) zero-position nonzeros inside \(l'\)'s \(a_j+b_j\) nonzeros on \(x\)'s zeros, reducing the fraction of such pairs by at most \(4 B_{\mathrm{priv}}\), and Hadamard's bound gives probability \(\le 16/(P_1^2 P^2)\), contributing ratio at most \(64 B_{\mathrm{priv}}\) to \((\mathbb E N_x)^2\).
  3. When \(l\ne l'\) and the four vectors have rank 3, there are \(R_w R_{L,w}\) choices for \((l_A,l_B)\) and at most \(B_{AB,x}\le 2^{0.67754 n+o(n)}\) valid choices for \(l_A'\) (or symmetrically \(l_B'\)) compatible with \(x\), and at most \(4\cdot 27\) choices of the fourth vector in the span of the other three; since \(l\ne l'\) and both are nonnegative on \(x\)'s ones with equal weight, \(l,l'\) are linearly independent, so at least one independent triple includes both \(\bmod P\) equations and one \(\bmod P_1\) equation, giving probability \(\le 6/(P_1 P^2)\) and ratio to \((\mathbb E N_x)^2\) at most \(648 P_1 B_{AB,x}/(R_{\min} R_{L,\min})\le 2^{-0.0012 n+o(n)}\).
  4. When \(l\ne l'\) and the four vectors have rank \(\le 2\), linear independence of \(l,l'\) forces rank 2 with \(\{l,l'\}\) spanning the subspace, so \(l_A,l_A'\in\operatorname{span}(l,l')\cap\{-1,0,+1\}^k\) have at most \(3^2\cdot 3^2=81\) choices for fixed \((l,l')\), and a \(2\times 2\) minor of \(l,l'\) has \(|\det|\le 4\), giving probability \(\le 4/P^2\) and ratio to \((\mathbb E N_x)^2\) at most \(324 P_1^2/R_{L,\min}^2\le 2^{-0.0080 n+o(n)}\).
  5. When \(l=l'\), if \(l_A'\notin\{l_A,l_B\}\) then \(l\) has a private coordinate outside \(\operatorname{supp}(l_A)\cup\operatorname{supp}(l_A')\), while \(l_A\) and \(l_A'\) each have a private coordinate outside the other, giving an upper-triangular \(\pm 1\) minor of determinant \(\pm 1\) and probability \(1/(P P_1^2)\) for \((l\bmod P, l_A\bmod P_1, l_A'\bmod P_1)\); this contributes \(R_w R_{L,w}^2/(P P_1^2)=(P/R_w)(\mathbb E N_x)^2\). The remaining \(l_A'\in\{l_A,l_B\}\) cases contribute \(2(P P_1/(R_w R_{L,w}))(\mathbb E N_x)^2\).
  By Chebyshev's inequality, \(\Pr[N_x=0]\le \operatorname{Var}(N_x)/(\mathbb E N_x)^2\le \Delta_N\), where \(\Delta_N = 64 B_{\mathrm{priv}} + \frac{648 P_1 B_{AB,x}}{R_{\min} R_{L,\min}} + \frac{324 P_1^2}{R_{L,\min}^2} + \frac{P}{R_{\min}} + \frac{2 P P_1}{R_{\min} R_{L,\min}}\), every term of which decays exponentially in \(n\).

To bound the probability that the matching-pair count \(M_w\) exceeds \(M_b\), note that over uniform independent \((c_{w,1},c_w)\), \(\mathbb E M_w=|\mathcal L_{A,w}||\mathcal L_{B,w}|/(P_1 P)\le S_{A,\max}^2/(P_1 P)\). For a pair of pairs \((l_A,l_B,l_A',l_B')\in(\mathcal L_{A,w}\times\mathcal L_{B,w})^2\):
1. If all four vectors each possess a private coordinate (nonzero in one vector and zero in the other three), those four columns form a diagonal \(\pm 1\) minor of determinant \(\pm 1\), so the four equations \(F_{\mathrm{int}}(l_A)\equiv c_{w,1}\pmod{P_1}\), \(F_{\mathrm{int}}(l_A+l_B)\equiv c_w\pmod P\), \(F_{\mathrm{int}}(l_A')\equiv c_{w,1}\pmod{P_1}\), \(F_{\mathrm{int}}(l_A'+l_B')\equiv c_w\pmod P\) hold over the low labels with probability exactly \(1/(P_1^2 P^2)\).
2. If the four vectors have rank 4 over \(\mathbb Q\) but lack four private coordinates, at least one vector is supported inside the union of the other three supports (at most \(4 S_{A,\max}^3 B_4\) such tuples), and by Hadamard's bound any \(4\times 4\) nonsingular minor has \(|\det|\le 16\), giving probability at most \(16/(P_1^2 P^2)\) (via summing over \((P/P_1)^2\) lifts of \(c_{w,1}\)).
3. If the four vectors have rank 3 over \(\mathbb Q\), choosing 3 coordinates on which an independent triple is invertible restricts the fourth vector to at most \(3^3=27\) ternary values (at most \(4\cdot 27 S_{A,\max}^3\) tuples), and a \(3\times 3\) minor of \(|\det|\le 3^{3/2}<6\) gives probability at most \(6/(P_1^2 P)\) (using two \(\bmod P_1\) and one \(\bmod P\) independent equations, or \(6/(P_1 P^2)\)).
4. Similarly, rank 2 gives at most \(4\cdot 9 S_{A,\max}^2\) tuples with probability at most \(4/P_1^2\), and rank 1 gives at most \(3 S_{A,\max}\) tuples with probability at most \(1/P_1\).

Hence \(\operatorname{Var}(M_w)\le (\mathbb E M_w)^2\cdot \Delta_M\), where
$$
 \Delta_M=\frac{64 S_{A,\max}^3 B_4}{S_{A,\min}^4} + \frac{648 P S_{A,\max}^3}{S_{A,\min}^4} + \frac{144 P^2 S_{A,\max}^2}{S_{A,\min}^4} + \frac{3 P_1 P^2 S_{A,\max}}{S_{A,\min}^4}.
$$
By Chebyshev's inequality, \(\Pr[M_w>M_b]\le \Delta_M\) for each tuple \(w\). Defining a word \(x\) to be uncovered if it is noncentral, if any global table abort occurs, if its right pool bounds fail, or if it has no surviving representation in \(D_w\), the expected uncovered fraction is at most
$$
 \mathcal E=\sum_{j=1}^4 2^{1-\lfloor 2u_j^2/k_j\rfloor} + \frac{kP}{N} + \frac{8G(P_1+B_A)}{S_{A,\min}} + G\Delta_M + \frac{4G(P+B_L)}{S_{L,\min}} + \frac{4G(k+1)(P+B_R)}{S_{R,\min}} + \Delta_N.
$$
Requiring \(\mathcal E\le 2^{-64}\) ensures that the average squared mass on fibers containing any uncovered word is at most \(\sqrt{5\mathcal E}\).

## Finding words with a coherent target and a counted list scan

The desired residue \(z\) stays coherent. A right query consists of a central weight tuple \(w\), an integer \(q\in[0,k]\), and a signed right half \(h\) from the right class at \(w\), represented by its lexicographic index. Use a padded binary space in which the \(w,q,h\)-index fields range over their least enclosing powers of two, taking \(S_{R,\max}\) as capacity for the index. The maximum possible ordinary binary sum is \(k(N-1)\), so every solution of residue \(z\) has full sum \(z+qN\) for some allowed \(q\). Define low membership by validity of all fields and
$$
 F_{\mathrm{int}}(h)\equiv z+qN-c_w\pmod P .
$$
The public constants \(c_w\) can be loaded by scanning all central weights, with a reversible comparison and XOR for each. Use a unitary \(A_z\) to prepare uniform padded query fields and a uniform coin \(j\) in a binary range of size \(J_1=2^{\lceil3374n/10000\rceil+8}\), and apply \(j\) Grover iterations of low membership under classically streamed coherent guards. Retain the coin as part of the state. Every computational query field in the low-pass subspace has equal probability under this preparation after ignoring that coin. On any good fiber the cardinality of low-pass fields is between \(G(k+1)S_{R,\min}/(2P)\) and \(M_{\mathrm{lo}}=2G(k+1)S_{R,\max}/P\). The padded space has at most \(8G(k+1)S_{R,\max}\) fields. Thus its low-pass fraction is at least \(S_{R,\min}/(16PS_{R,\max})\) and at most \(2/P\). Require \(J_1^2\ge256 P S_{R,\max}/S_{R,\min}\). The geometric-series Grover bound gives low-pass probability at least \(3/8\) in \(A_z|0\rangle\) for that coherent target.

For a candidate \(h\), an exact oracle scans every saved record in \(D_w\), with equality to the candidate weight as an additional guard. It checks whether \(x=l+h\) is binary, whether \(\sum_i b_i x_i=z+qN\), and whether \(x\) differs from all already verified words for the current fiber. The integer sum test can add the stored signed sum to \(F_{\mathrm{int}}(h)\). A reversible binary counter records the number of matching records; flip the mark sign for a nonzero counter and uncompute. The capacity of the counter is all records, including duplicates. The oracle never uses a quantum address to read the classical table. Check all records in ordinary classical order. A marked field necessarily passes the low predicate, by the construction of its qualifying left half.

For a good fiber and a nonempty remainder, at least one right field is marked, by the representation covering each remaining word. The chance of initially finding a marked field under \(A_z|0\rangle\) is at least \(3/(8M_{\mathrm{lo}})\). Use randomized Grover search with respect to that initial state, implementing diffusion by the actual \(A_z\), its inverse, and a zero-state reflection. Use a fair zero-step branch and otherwise a uniform iteration count in a binary range of length \(J_2=2^{\lceil8245n/100000\rceil+8}\). Require \(J_2^2\ge128 M_{\mathrm{lo}}\). This gives trial success at least \(1/8\) for any such nonempty remainder. If no mark exists, verification never returns a word.

To verify and recover a word in a successful right field, stream the table \(D_w\) again and select its first matching record. Count matches and set a fresh index to the first match, then reverse the count, without touching the recorded index. Drop the record data by uncomputation. A further streamed scan XORs the binary sum \(l+h\) at the selected index into a word register. An absence flag distinguishes no match. The earlier listing procedure with \(H=1024\) and 512 trials per slot now uses these right searches. Keep the trial coins, right fields and verification results coherent, choose the first successful trial and exclude its returned word at following slots. The canonical ordering, invalid-slot zeros, and compute–copy–uncompute proof are unchanged. On a fiber with at most \(H\) words, all covered and with the global events good, the norm error per clean lookup is at most \(2\sqrt{\delta}\), with \(\delta=H(7/8)^{512}<2^{-80}\).

## Arithmetic scratch and joint cost of the tables

The class rank data and the signed sums have \(O(n)\)-bit encodings. For a right query, unrank the weight tuple from its polynomial-size index by mixed-radix division, and decode the right-class index into four ranks using its four class sizes as radices. Compute these sizes from the four weights by the binomial arithmetic below. Reversible quotient and remainder calculations use \(O(n)\) space, and there are only four part ranks. Use scratch to compute these ranks, unrank each part, then reverse the mixed-radix conversion. This gives the signed word from its coherent query, with the query fields retained. For reversible unranking without storing polynomially many arithmetic histories, use an equivalent register-level conversion by successive weighted radix steps. Keep the rank and remaining symbol counts. At each coordinate compare the current rank against the number of completions for each next symbol, select one symbol, and subtract the cumulative preceding completions. The counts and resulting symbol suffice to reverse the subtraction and restore the previous counts. The completion counts are binomial products of at most \(k\) binary factors. The reversible arithmetic details below implement these counts within \(O(n)\) scratch using bounded arithmetic. All prefix symbols are already required in the output word and record the branch of each step. To erase an unranking, reverse the steps using the output symbols and perform the inverse calculation. Index-invalid states use a separate range flag. Signed sum evaluation uses a rolling register of \(O(n)\) bits, additions of known constants under symbol controls, and reused scratch.

For completeness a method of obtaining each binomial count with linear scratch is to update the exact coefficient along the sequence \(\binom{M}{j+1}=\binom{M}{j}(M-j)/(j+1)\). Multiply by the short integer \(M-j\) into a fresh product, and divide exactly by \(j+1\), preserving the output. The original coefficient is uniquely determined by the final quotient, so compute the inverse rational update into temporary registers to XOR-clear the original after swapping. Extend all calculations by fixed scratch targets and use this cleanup on the valid coefficient subspace. Long division by a short integer uses reversible compare-subtract rounds with the quotient flags retained, and at most \(O(n)\) simultaneously live bits. Products are formed by linear-workspace reversible shift-add. Each multiplication/division takes polynomial gates, and the inverse update and reverse iteration clean all intermediates. Iterate from coefficient one, XOR the desired coefficient into its destination and reverse. If \(M,j\) are quantum counts, use controlled iterations over the public range \(0,\ldots,k\), with the counts retained, defining invalid inputs by an identity branch. The product of two binomial values obtains a completion count. Reuse scratch for each coordinate and never retain a history of all counts and multiplications. These constructions use \(O(n)\) qubits and polynomial time since only a constant number of \(O(n)\)-bit registers are live. Exact reversible circuits can use ripple arithmetic, comparisons, Toffoli, CNOT and X with clean work. Classical state generation consumes polynomial charged time per invocation. All coherent reads of candidate symbols use fixed, classically emitted wires. The only large persistent table is ordinary classical storage and is accessed by streams. The rule's address debit is \(O(n)\) because the allocation is at most exponential in \(n\). This is included in all suppressed polynomial factors.

## Using the listing in the decoder

Retain the original (k) row bits (x), compute (z=F(x)) reversibly into a zero register, and perform the approximate clean listing into another zero register. Scan the listing with equality checks to compute into a fresh register the index of (x) among the valid words. Use that index to XOR the corresponding (k)-bit word into the original register, zeroing it in the ideal successful listing. The index has (k) bits and the scan compares against classical slot constants. Specify the scans on all inputs by XOR of each enabled value, so missing matches produce zero and even malformed scratch remains governed by a unitary circuit. With the listing still available, count the valid slots coherently to obtain the size \(m\). Conditioned on that count, send the rank's normalized uniform state on indices \(0,\ldots,m-1\) to zero. Use identity when the count is zero. The inverse operation, preparation, is an explicit finite-dimensional circuit: for each admissible \(m\), build a binary prefix tree on the first \(m\) indices. On each nonempty prefix rotate the next bit so that the two output probabilities are the fractions of its leaves in the two children. Arbitrary prefixes off this support can act as identity. Take the reverse circuit for erasure. Only the lowest \(\log_2 H\) rank bits are acted on, or all \(k\) if \(k<\log_2 H\). Include only sizes up to the dimension on those bits. Thus there are a fixed finite number of controlled rotations on a fixed number of wires, using the low rank bits and the count. Synthesize them as fixed Clifford+T words up to global phase with total operator error at most \(2^{-16}\). Multi-bit conditions can be built using Toffoli gates and uncomputed. For each controlled real Y rotation, conjugate its target by a fixed Clifford carrying the Y axis to Z. Compile the resulting controlled axial rotation using exact Boolean control and parity, as in spectral readout. Any conditional scalar phase is a single-qubit phase on the computed control flag. Uncompute the flag after the controlled operation. Synthesis up to global phase applies to the unconditional one-qubit gates of the decomposition, so the global phases are independent of the flag. This is uniform, since all target rotation entries are square roots of ratios of fixed bounded integers and a finite certified search for each needed fixed-precision rotation terminates by universality. Uncompute the count from the listing, then undo the listing and run the final spectral readout. Any residual work registers on erroneous paths may be discarded.

For the ideal comparison, use exact rank listing and erasure in every fiber. Let \(B=\{z:m_z>H\}\), \(p_B=D^{-1}\sum_{z\in B}m_z\), and let \(p_U\) be the squared mass on any fiber with an uncovered word on the main branch. On the direct fallback put \(p_U=0\). On good fibers, outside both exceptional sets, the two clean lookups and exact rank rotations give vector-norm difference at most \(4\sqrt\delta\) on the unnormalized good component by a two-call hybrid. Ideal intermediate states have clean lookup scratch and the target \(z\) is retained. Rotation synthesis is accounted for separately.

Before final spectral readout both the ideal and actual rank circuits keep \(z\) fixed. For any state supported on \(B\) of norm \(\sqrt{p_B}\), project onto the desired target eigenvector on \(z\), tensored with identity on all scratch. The projected norm is at most \(\sqrt{|B|/N}\sqrt{p_B}\) by Cauchy–Schwarz using the eigenvector's flat coefficient magnitudes. Since \(|B|/N\le \mu p_B/H\), each of these two heavy components contributes at most \(\sqrt{\mu/H}\,p_B\) to the projected norm. For the remaining component on uncovered light fibers, each projected norm is at most \(\sqrt{p_U}\). The difference in target probabilities is therefore at most \(8\sqrt\delta+4\sqrt{\mu/H}\,p_B+4\sqrt{p_U}\), using twice the vector norm upper bound for the difference of the squared norms. If a global classical table preparation aborts, all words are uncovered and the loss bound trivially exceeds one. No physical postselection on either exceptional set is performed.

The second moment gives \(\mathbb E p_B\le (\mu+1-1/N)/H<5/H\); the coverage estimate gives \(\mathbb E p_U\le\sqrt{5\mathcal E}\). Thus the mean target loss is bounded by
$$
 8\sqrt\delta + 40/H^{3/2}+4(5\mathcal E)^{1/4}.
$$
With \(H=1024\) the first two terms sum to less than \(1/800\). The last is less than \(2^{-13}\) by the public coverage check on the main branch. The uncovered-fiber term is zero in the direct fallback.

## Uniform spectral readout

Use binary-register phase estimation of the padded modular increment. Let (d=n+\lceil\log_2(n+2)\rceil+16) and (M=2^d). Prepare a uniform control of (d) bits, use controlled modular additions by the powers of two modulo (N), apply the inverse binary Fourier transform on the control and read its integer (y). Round (Ny/M) to the nearest integer and reduce modulo (N) (fix any deterministic tie rule). On an eigenvector of angle (b/N), the ideal probability of (y) is the squared geometric sum
$$
 \left|M^{-1}\sum_{t=0}^{M-1} e^{2\pi i t(b/N-y/M)}\right|^2.
$$
At circular distance (v>0) from (Mb/N) in integer units, the probability is at most (1/(4v^2)) by (\sin(\pi v/M)\ge 2v/M). A wrong rounding requires (v\ge M/(2N)). There are at most two outcomes per half-open unit-distance shell, and summing the reciprocal squares gives failure at most (1/(2(\lfloor M/(2N)\rfloor-1))). This is less than (1/(2^{14}(n+2))).

For raw source readout, analyze a hypothetical preliminary exact eigenvalue measurement on its position register. It does not affect the joint law of the reported label and the retained row, since the physical spectral readout preserves position eigenvectors and then discards the position register. Thus the ideal phase-estimation report can be coupled to the exact spectral label at the above cost per copy. The final spectral readout uses the same guarantee for the desired eigencomponent. Only (k+1) spectral readouts are used.

Use Clifford+T approximations to each controlled Fourier rotation with operator error up to global phase at most (2^{-16}/((k+1)d^2)). The inverse binary Fourier circuit has at most (d^2) rotations. A controlled phase can be constructed from one-qubit Z rotations and CNOT gates using the bit identity ab = (a+b-(a XOR b))/2. Use the uniform constructive Solovay–Kitaev synthesis algorithm with the fixed inverse-closed Clifford+T single-qubit generating set, as in Dawson and Nielsen, [The Solovay–Kitaev algorithm](https://arxiv.org/abs/quant-ph/0505030). Use polynomially many bits of precision and bit operations in (n) for this preprocessing. More specifically, it uses a fixed polynomial in (log(n+2)) for each rotation, including truncating its specified binary angle to the necessary precision and generating the gate sequence. Fixed starting nets and word libraries in the algorithm are absolute finite objects and can be compiled or generated as part of the uniform controller. The initial net and the recursive approximations can use a constant fraction of the target error for input accuracy and certify the operator-error bound using extra precision. By telescoping before measurements, the total change of output event probabilities from rotation synthesis is at most (2^{-15}).

The ideal rank erasure and exact final readout give success greater than \(2/3+1/400\). Bounded listing costs less than \(1/800+2^{-13}\), including heavy and uncovered fibers. Phase readout costs at most \((k+1)/(2^{14}(n+2))\le2^{-14}\) by coupling, and the combined synthesis costs at most \(2^{-14}\) in output event probability. Their sum is less than \(1/400\), giving success greater than \(2/3\) unconditionally for every \(N,s\).

## Asymptotic bounds and rational certificates

As \(k/n\to 1\), \(k_j/k\to 1/4\), \(w_j/k_j=1/2+o(1)\) uniformly over central tuples, and Stirling's bounds give the exponents:
- \(S_L\) exponent \(H(399,5,596;1000)\in[101209247/10^8, 101209249/10^8]\),
- \(S_R\) exponent \(H(147,41,812;1000)\in[83952004/10^8, 83952006/10^8]\),
- \(R\) exponent \(\frac{1}{2}H(358,142;500)+\frac{1}{2}H(41,5,454;500)\in[67479185/10^8, 67479187/10^8]\),
- \(S_A\) exponent \(H(399,5,1596;2000)\in[74533513/10^8, 74533515/10^8]\),
- \(R_L\) exponent \(404/1000=0.404\) (exact).
- For \(B_{AB,x}\), the ratio of the \((v_j+1)\)-th term to the \(v_j\)-th term in each part sum is \(\frac{\star(\alpha_j/2)-v_j}{w_j-\star(\alpha_j/2)+v_j+1}\cdot\frac{k_j-w_j-v_j-\star(\beta_j/2)}{v_j+1}\), which for \(0\le v_j<a_j\) and large \(n\) is at least \((0.158/0.342)(0.456/0.042)>5>1\), so the product increases with \(v_j\) on \([0,a_j]\) and each sum of \(a_j+1\le n\) terms is at most \(n\) times its \(v_j=a_j\) term; Stirling's 12-term rational certificate gives \(B_{AB,x}\) exponent \(\frac{1}{2}H(317,683;1000)+\frac{1}{2}H(82,5,913;1000)\in[677535/10^6,677537/10^6]\).
- For \(B_{\mathrm{priv}}\), using \(\binom{p_{1,j}}{u_j}\le 2^{p_{1,j}}\), \(\binom{w_j-u_j}{w_j-p_{1,j}}\le\binom{w_j-\lfloor\alpha_j/2\rfloor+a_j}{w_j-p_{1,j}}\) (monotone in \(u_j\)), and \(\binom{a_j+b_j}{z_{A,j}}\binom{z_{A,j}}{\lfloor\beta_j/2\rfloor}\binom{k_j-w_j-z_{A,j}}{a_j+b_j-z_{A,j}}\binom{a_j+b_j-z_{A,j}}{\lceil\beta_j/2\rceil}\le 2^{3(a_j+b_j)}\binom{k_j-w_j}{a_j+b_j}\), the 12-term certificate gives numerator exponent \(\le 0.358+\frac{1}{2}H(142,199.5,0;341.5)\cdot 0.683+0.138+\frac{1}{2}H(92,908;1000)\le 1.05204<1.07879\le R+R_L\), so \(B_{\mathrm{priv}}\le 2^{-0.0267 n+o(n)}\).

These rational intervals follow from scaling each logarithm into \([1,2)\) and using the 12-term series \(2\sum_{i=0}^{11}t^{2i+1}/(2i+1)\) with tail \(\le 2t^{25}/(25(1-t^2))\) for \(t=(x-1)/(x+1)\) and \(t=1/3\) for \(\ln 2\).

With \(r_1=\lfloor 4000n/10000\rfloor\) and \(r=\lfloor 6747n/10000\rfloor\), all size, \(J_1\), and \(J_2\) guards hold with strict positive exponent margins, and every term in \(\mathcal E\) decays exponentially (confining the \(O(2^{n/2}\operatorname{poly}(n))\) direct fallback to finitely many lengths \(n\), absorbed by an absolute constant in the \(O(2^{(21/50)n})\) envelope):
- \(S_A/P_1\le 2^{0.34535 n+o(n)}\) and \(L_b\le 2^{0.33740 n+o(n)}\), so \(S_C=O(2^{(173/500)n})\) with growth index \(1\).
- Classical table work is \(O((2^{0.37270 n}+2^{0.41601 n})\operatorname{poly}(n))\).
- Quantum right search work is \(O(J_2(J_1+G L_b)\operatorname{poly}(n))\), where \(J_2\le 2^{0.08245 n+9}\), \(J_1\le 2^{0.3374 n+9}\), and \(L_b\le 2^{0.33740 n+O(1)}\), giving \(O(2^{0.41985 n}\operatorname{poly}(n))\le O(2^{(21/50)n})\) with growth index \(1\).
- Quantum space is \(S_Q=O(n)\) qubits (growth index \(0\)), acquisition count is \(Q=k=O(n)\) (growth index \(0\)), and malformed fraction is \(\epsilon(n)=0\).

## Sources

The Fourier-phase representation and the ideal subset-fiber measurement belong to the pretty-good-measurement framework of Bacon, Childs and van Dam, [Optimal measurements for the dihedral hidden subgroup problem](https://arxiv.org/abs/quant-ph/0501044). The bounded, reversibly sorted search construction implements that decoding here without assuming a subset-sum sampler. The randomized search schedule uses the averaging argument of Boyer, Brassard, Høyer and Tapp, [Tight bounds on quantum searching](https://arxiv.org/abs/quant-ph/9605034). Yukon candidate 6f49290 supplied the guarded modular-translation readout and the determinant-one argument for pairwise independence of nonzero binary subsets. The Poisson-window precursor supplies the adaptive copy count, the direct fallback, the canonical-list compute-copy-uncompute structure, and the ideal sample analysis. The four-part table enumeration builds on the signed representations and the classical list construction of Helm and May, [The Power of Few Qubits and Collisions](https://casa.rub.de/fileadmin/img/2_Forschung/2.1_Publikationen_PDFs/2020_The_Power_of_Few_Qubits_and_Collisions_Subset_Sum_below_Grover-s_Bound_Publication_ClusterofExcellence_CASA_Bochum.pdf). The earlier signed-representation draft supplies the coherent right query and the rank-erasure interface. This proof changes the left table to complete four-part enumeration and controls right pool sizes in expectation over the actually occupied target fibers. The arithmetic and all-branch caps are explicit. Its collimation, residual balancing and target generation are not part of this construction.


## Adaptive spectral channel wrapper (Asymmetric-Rep-MIX)

Wrapping the asymmetric two-level decoder above with the streaming randomized signed-erasure CNOT block mixer `MIX` in `channel-mixer.md` (`Asymmetric-Rep-MIX`) proves unheralded tolerance `epsilon(n) = 1` under the `Adaptive spectral channel model` (Theorem M.3 of `channel-mixer.md`) jointly with `T = O(2^((21/50)n))`, `S_C = O(2^((173/500)n))`, `S_Q = O(n)`, and `Q = O(n^2)`.
