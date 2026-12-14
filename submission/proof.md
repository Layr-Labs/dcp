# Asymmetric two-level representation tables for few-copy decoding

Let \(N\ge2\) and \(n=\lceil\log_2 N\rceil\). Set \(k=n\) when either \(50\cdot2^n\ge99N\), or \(n\ge576\) and \(4\cdot2^n\ge 5N\). Set \(k=n+1\) otherwise. This algorithm acquires exactly \(k\) independent ideal copies, sets \(D=2^k\), and recovers \(s\bmod N\) with unconditional probability greater than \(2/3\). It reduces branchwise charged total work to \(O(2^{(21/50)n})\) and peak classical workspace to \(O(2^{(171/500)n})\) while keeping \(S_Q=O(n)\) and \(Q=k=O(n)\). The improvement over the symmetric four-part decoder of `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf` comes from two coupled changes: (1) an asymmetric signed representation split \(x=l+h\) that shrinks the quantum right-half pool \(S_R\) at the cost of a larger left pool \(S_L\), and (2) a two-level classical representation split \(l=l_A+l_B\) that builds the filtered left table \(L_w\) via four-part enumeration on \(l_A,l_B\) and a streamed two-pointer merge with batched deduplication.

## Phase rows, ideal rank erasure, and Poisson window

Write \(\omega=\exp(2\pi i/N)\) and use modular translation \(U|x\rangle=|x+1\bmod N\rangle\) extended by the identity on padding. Measuring the Fourier eigenvalue on each of the \(k\) copies yields uniform independent labels \(b_1,\dots,b_k\in\mathbb Z/N\mathbb Z\) and leaves the phase state \(D^{-1/2}\sum_{x\in\{0,1\}^k}\omega^{s F(x)}|x\rangle\), where \(F(x)=\sum_{i=1}^k b_i x_i\bmod N\) and \(m_z=|\{x\in\{0,1\}^k:F(x)=z\}|\). By the exact ideal rank-erasure and bounded factorial-moment analysis of `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf` (Sections 1–3), erasing the fiber rank \(r(x)\in\{0,\dots,m_z-1\}\) produces residue amplitudes \(\omega^{sz}\sqrt{m_z/D}\) and ideal success probability \(P_b=(\sum_z\sqrt{m_z})^2/(ND)\), whose expectation over \(b\) exceeds \(2/3+1/400\) for every \(N\ge 2\) under the choice of \(k\) above (using \(\mu=D/N\ge 3\), \(\mu\in[99/50,3]\), and the 10-moment Poisson window for \(k=n\ge 576, \mu\in[5/4,2)\)).

## Direct bounded listing fallback

Set the absolute listing cap \(H=1024\). For any modulus \(N\) failing the public guards below, the decoder runs the exact direct bounded-list circuit of `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf` with \(H=1024\), \(512\) trials per slot, and \(J=2^{\lceil k/2\rceil+2}\). Since the public guards eventually hold (proved below), the fallback applies only to finitely many lengths \(n\), each with finite worst-case charged cost and listing error at most \(\delta=H(7/8)^{512}<2^{-80}\) on fibers with \(m_z\le H\).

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

Take \(r_1=\lfloor 4038n/10000\rfloor\), \(P_1=2^{r_1}\), \(r=\lfloor 6747n/10000\rfloor\), and \(P=2^r\), so \(P_1\mid P\). Independently select uniform \(c_{w,1}\in\mathbb Z/P_1\mathbb Z\) and \(c_w\in\mathbb Z/P\mathbb Z\) for each central tuple \(w\). For any signed word \(v\), write \(F_{\mathrm{int}}(v)=\sum_i b_i v_i\) with canonical \(0\le b_i<N\).

Define the support-signing bounds \(B_A=\max_w 2^{\sum_j(\lfloor\alpha_j/2\rfloor+\lfloor\beta_j/2\rfloor)}\), \(B_R=\max_w 2^{\sum_j(w_j-p_{1,j}+a_j+b_j)}\), \(B_{\mathrm{rep}}=\max_w 2^{\sum_j(a_j+b_j)}\), and \(B_4=\max_w \binom{k}{u_A} 2^{2\sum_j\lceil\beta_j/2\rceil}\) where \(u_A=\sum_j(\lceil\alpha_j/2\rceil+\lceil\beta_j/2\rceil)\) and the binomial \(\binom{\min(k,3u_A)}{u_A}\) bounds the number of words in \(\mathcal L_{A,w}\cup\mathcal L_{B,w}\) supported inside the union of three fixed supports. The public checks require \(P\ge P_1\ge 4\), all factorials defined, \(\alpha_j\ge 2\), \(\beta_j\ge 2\), \(w_j-p_{1,j}+b_j>a_j\ge 2\), \(k_j-w_j\ge a_j+b_j\), and the size guards:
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
1. Build \(L_{A,w}=\{l_A\in\mathcal L_{A,w}: F_{\mathrm{int}}(l_A)\equiv c_{w,1}\pmod{P_1}\}\) and \(L_{B,w}=\{l_B\in\mathcal L_{B,w}: F_{\mathrm{int}}(l_B)\equiv c_w-c_{w,1}\pmod{P_1}\}\) using the exact four-part rotated-heap merge of `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf` modulo \(P_1\), aborting globally if either list would exceed \(L_{A,b}\). Sort \(L_{A,w}\) by \(F_{\mathrm{int}}(l_A)\bmod P\) and \(L_{B,w}\) by \((c_w-F_{\mathrm{int}}(l_B))\bmod P\).
2. Perform a two-pointer merge of \(L_{A,w}\) and \(L_{B,w}\) by their keys modulo \(P\). Track the total number of matching pairs \((l_A,l_B)\) and abort globally if it would exceed \(M_b\). Whenever a matching pair has disjoint supports (equivalently \(l=l_A+l_B\in\mathcal L_w\)), append \((l, F_{\mathrm{int}}(l))\) to a temporary batch buffer of capacity \(L_b\).
3. Whenever the batch buffer reaches \(L_b\) entries (or at the end of the merge), sort the buffer lexicographically, remove duplicates in place, and merge it with the sorted deduplicated table \(D_w\) (initially empty), keeping unique entries and aborting globally if \(|D_w|\) would exceed \(L_b\). Discard \(L_{A,w}, L_{B,w}\), and the batch buffer before proceeding to the next tuple \(w\).

Each tuple uses \(O((A_{w,1}A_{w,2}+A_{w,3}A_{w,4}+L_{A,b}\log L_{A,b}+M_b)\operatorname{poly}(n))\) charged bit operations, since the batch sort-and-merge runs at most \(\lceil M_b/L_b\rceil\) times at cost \(O(L_b\operatorname{poly}(n))\) each. Peak classical space across all tuples is \(O((G L_b + L_{A,b} + \max_{w,j}(A_{w,j}+B_{w,j}))\operatorname{poly}(n))\).

## Variance bounds and fiber-weighted coverage

As in `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf`, each spectral label modulo \(P\) (or \(P_1\)) differs from uniform by at most \(P/N\) in total variation, so we analyze uniform low labels and add \(kP/N\) once. For any class \(\mathcal C\) of unequal positive and negative counts, two distinct words on different supports have a \(\pm 1\) two-column minor, while two distinct words on the same support cannot be negatives and have a nonzero minor of determinant at most \(2\). Thus Chebyshev's inequality bounds the probability that \(|\{v\in\mathcal C: F_{\mathrm{int}}(v)\equiv c\pmod Q\}|\) falls outside \([|\mathcal C|/(2Q), 2|\mathcal C|/Q]\) by \(4(Q+B_{\mathcal C})/|\mathcal C|\).
- Applying this to \(L_{A,w}, L_{B,w}\) modulo \(P_1\) over all \(G\) tuples gives failure probability at most \(8G(P_1+B_A)/S_{A,\min}\).
- For the right pool, for fixed labels and binary \(x\) with \(z=F(x)\), as \(c_w\) varies uniformly modulo \(P\), each target \(y=z+qN-c_w\bmod P\) is uniform, so the union bound over \(G(k+1)\) query types \((w,q)\) bounds the probability of any right pool outside \([S_{R,\min}/(2P), 2S_{R,\max}/P]\) by \(4G(k+1)(P+B_R)/S_{R,\min}\).
- For a central binary \(x\) of tuple \(w\), the count of \((l,h)\) representations with \(F_{\mathrm{int}}(l)\equiv c_w\pmod P\) is less than \(R_w/(2P)\ge 1\) with probability at most \(4(P+B_{\mathrm{rep}})/R_{\min}\). Given at least one such \((l,h)\), every \(l_A\) representing \(l\) has support inside \(\operatorname{supp}(l)\) and signs forced by \(l\), so distinct \(l_A\)'s have distinct supports and pairwise independent sums modulo \(P_1\); thus the count of \((l_A,l_B)\) with \(F_{\mathrm{int}}(l_A)\equiv c_{w,1}\pmod{P_1}\) is zero with probability at most \(4P_1/R_{L,\min}\).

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
 \mathcal E=\sum_{j=1}^4 2^{1-\lfloor 2u_j^2/k_j\rfloor} + \frac{kP}{N} + \frac{8G(P_1+B_A)}{S_{A,\min}} + G\Delta_M + \frac{4G(k+1)(P+B_R)}{S_{R,\min}} + \frac{4(P+B_{\mathrm{rep}})}{R_{\min}} + \frac{4P_1}{R_{L,\min}}.
$$
Requiring \(\mathcal E\le 2^{-64}\) ensures that the average squared mass on fibers containing any uncovered word is at most \(\sqrt{5\mathcal E}\).

## Coherent right search, decoder, and spectral readout

The coherent right query, \(O(n)\)-qubit reversible unranking and binomial arithmetic, counted table scan over \(D_w\), bounded fiber listing (\(H=1024\), \(512\) trials per slot), rank erasure, and Solovay–Kitaev Clifford+T uniform spectral readout follow `00140cfb-8fbb-40cb-a1c3-b8f39b3c2fcf` verbatim, replacing the right class \(\mathcal R_w\), table \(D_w\), and iteration bounds \(J_1,J_2\) above. On any good fiber of size at most \(H\), \(A_z|0\rangle\) prepares a low-pass query with probability at least \(3/8\), and each right-search trial succeeds with probability at least \(1/8\), yielding listing error at most \(2\sqrt{\delta}\) per clean lookup and total probability loss less than \(1/400\), so unconditional success exceeds \(2/3\).

## Asymptotic bounds and rational certificates

As \(k/n\to 1\), \(k_j/k\to 1/4\), \(w_j/k_j=1/2+o(1)\) uniformly over central tuples, and Stirling's bounds give the exponents:
- \(S_L\) exponent \(H(399,5,596;1000)\in[101209247/10^8, 101209249/10^8]\),
- \(S_R\) exponent \(H(147,41,812;1000)\in[83952004/10^8, 83952006/10^8]\),
- \(R\) exponent \(\frac{1}{2}H(358,142;500)+\frac{1}{2}H(41,5,454;500)\in[67479185/10^8, 67479187/10^8]\),
- \(S_A\) exponent \(H(399,5,1596;2000)\in[74533513/10^8, 74533515/10^8]\),
- \(R_L\) exponent \(404/1000=0.404\) (exact).

These rational intervals follow from scaling each logarithm into \([1,2)\) and using the 12-term series \(2\sum_{i=0}^{11}t^{2i+1}/(2i+1)\) with tail \(\le 2t^{25}/(25(1-t^2))\) for \(t=(x-1)/(x+1)\) and \(t=1/3\) for \(\ln 2\).

With \(r_1=\lfloor 4038n/10000\rfloor\) and \(r=\lfloor 6747n/10000\rfloor\), all size, \(J_1\), and \(J_2\) guards hold with strict positive exponent margins, and every term in \(\mathcal E\) decays exponentially:
- \(S_A/P_1\le 2^{0.34155 n+o(n)}\) and \(L_b\le 2^{0.33740 n+o(n)}\), so \(S_C=O(2^{(171/500)n})\) with growth index \(1\).
- Classical table work is \(O((2^{0.37270 n}+2^{0.41221 n})\operatorname{poly}(n))\).
- Quantum right search work is \(O(J_2(J_1+G L_b)\operatorname{poly}(n))\), where \(J_2\le 2^{0.08245 n+9}\), \(J_1\le 2^{0.3374 n+9}\), and \(L_b\le 2^{0.33740 n+O(1)}\), giving \(O(2^{0.41985 n}\operatorname{poly}(n))\le O(2^{(21/50)n})\) with growth index \(1\).
- Quantum space is \(S_Q=O(n)\) qubits (growth index \(0\)), acquisition count is \(Q=k=O(n)\) (growth index \(0\)), and malformed fraction is \(\epsilon(n)=0\).
