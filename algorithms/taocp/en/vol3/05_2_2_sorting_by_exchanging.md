<!-- [Vol. 3 | Book Page 105 | PDF Page 116] -->

### 5.2.2. Sorting by Exchanging

We come now to the second family of sorting algorithms mentioned near the beginning of Section 5.2: "exchange" or "transposition" methods that systematically interchange pairs of elements that are out of order until no more such pairs exist.

The process of straight insertion, Algorithm 5.2.1S, can be viewed as an exchange method: We take each new record $R_j$ and essentially exchange it with its neighbors to the left until it has been inserted into the proper place. Thus the classification of sorting methods into various families such as "insertion,"

<!-- [Vol. 3 | Book Page 106 | PDF Page 117] -->

![Fig. 14. The bubble sort in action.](../../assets/vol3/fig_5_2_2_14.png)

**Fig. 14.** The bubble sort in action.

"exchange," "selection," etc., is not always clear-cut. In this section, we shall discuss four types of sorting methods for which exchanging is a dominant characteristic: *exchange selection* (the "bubble sort"); *merge exchange* (Batcher's parallel sort); *partition exchange* (Hoare's "quicksort"); and *radix exchange*.

**The bubble sort.** Perhaps the most obvious way to sort by exchanges is to compare $K_1$ with $K_2$, interchanging $R_1$ and $R_2$ if the keys are out of order; then do the same to records $R_2$ and $R_3$, $R_3$ and $R_4$, etc. During this sequence of operations, records with large keys tend to move to the right, and in fact the record with the largest key will move up to become $R_N$. Repetitions of the process will get the appropriate records into positions $R_{N-1}$, $R_{N-2}$, etc., so that all records will ultimately be sorted.

Figure 14 shows this sorting method in action on the sixteen keys $503\ 087\ 512\ \ldots\ 703$; it is convenient to represent the file of numbers vertically instead of horizontally, with $R_N$ at the top and $R_1$ at the bottom. The method is called "bubble sorting" because large elements "bubble up" to their proper position, by contrast with the "sinking sort" (that is, straight insertion) in which elements sink down to an appropriate level. The bubble sort is also known by more prosaic names such as "exchange selection" or "propagation."

After each pass through the file, it is not hard to see that all records above and including the last one to be exchanged must be in their final position, so

<!-- [Vol. 3 | Book Page 107 | PDF Page 118] -->

they need not be examined on subsequent passes. Horizontal lines in Fig. 14 show the progress of the sorting from this standpoint; notice, for example, that five more elements are known to be in final position as a result of Pass 4. On the final pass, no exchanges are performed at all. With these observations we are ready to formulate the algorithm.

**Algorithm B** (*Bubble sort*). Records $R_1, \dots, R_N$ are rearranged in place; after sorting is complete their keys will be in order, $K_1 \le \cdots \le K_N$.

- **B1.** [Initialize $\text{BOUND}$.] Set $\text{BOUND} \leftarrow N$. ($\text{BOUND}$ is the highest index for which the record is not known to be in its final position; thus we are indicating that nothing is known at this point.)
- **B2.** [Loop on $j$.] Set $t \leftarrow 0$. Perform step B3 for $j = 1, 2, \dots, \text{BOUND} - 1$, and then go to step B4. (If $\text{BOUND} = 1$, this means go directly to B4.)
- **B3.** [Compare/exchange $R_j : R_{j+1}$.] If $K_j > K_{j+1}$, interchange $R_j \leftrightarrow R_{j+1}$ and set $t \leftarrow j$.
- **B4.** [Any exchanges?] If $t = 0$, terminate the algorithm. Otherwise set $\text{BOUND} \leftarrow t$ and return to step B2. $\blacksquare$

![Fig. 15. Flow chart for bubble sorting.](../../assets/vol3/fig_5_2_2_15.png)

**Fig. 15.** Flow chart for bubble sorting.

**Program B** (*Bubble sort*). As in previous MIX programs of this chapter, we assume that the items to be sorted are in locations $\text{INPUT}+1$ through $\text{INPUT}+N$. $\text{rI1} \equiv t$; $\text{rI2} \equiv j$.

| Line | Loc | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N` | $1$ | **B1.** *Initialize $\text{BOUND}$.* $t \leftarrow N$. |
| *02* | `1H` | `ST1` | `BOUND(1:2)` | $A$ | $\text{BOUND} \leftarrow t$. |
| *03* | | `ENT2` | `1` | $A$ | **B2.** *Loop on $j$.* $j \leftarrow 1$. |
| *04* | | `ENT1` | `0` | $A$ | $t \leftarrow 0$. |
| *05* | | `JMP` | `BOUND` | $A$ | Exit if $j \ge \text{BOUND}$. |
| *06* | `3H` | `LDA` | `INPUT,2` | $C$ | **B3.** *Compare/exchange $R_j : R_{j+1}$.* |
| *07* | | `CMPA` | `INPUT+1,2` | $C$ | |
| *08* | | `JLE` | `2F` | $C$ | No exchange if $K_j \le K_{j+1}$. |
| *09* | | `LDX` | `INPUT+1,2` | $B$ | $R_{j+1}$ |
| *10* | | `STX` | `INPUT,2` | $B$ | $\quad \rightarrow R_j$. |
| *11* | | `STA` | `INPUT+1,2` | $B$ | $(\text{old } R_j) \rightarrow R_{j+1}$. |
| *12* | | `ENT1` | `0,2` | $B$ | $t \leftarrow j$. |
| *13* | `2H` | `INC2` | `1` | $C$ | $j \leftarrow j + 1$. |
| *14* | `BOUND` | `ENTX` | `-*,2` | $A + C$ | $\text{rX} \leftarrow j - \text{BOUND}$. [Instruction modified] |
| *15* | | `JXN` | `3B` | $A + C$ | Do step B3 for $1 \le j < \text{BOUND}$. |
| *16* | `4H` | `J1P` | `1B` | $A$ | **B4.** *Any exchanges?* To B2 if $t > 0$. $\blacksquare$ |

<!-- [Vol. 3 | Book Page 108 | PDF Page 119] -->

**Analysis of the bubble sort.** It is quite instructive to analyze the running time of Algorithm B. Three quantities are involved in the timing: the number of passes, $A$; the number of exchanges, $B$; and the number of comparisons, $C$. If the input keys are distinct and in random order, we may assume that they form a random permutation of $\{1, 2, \dots, n\}$. The idea of *inversion tables* (Section 5.1.1) leads to an easy way to describe the effect of each pass in a bubble sort.

**Theorem I.** *Let $a_1\, a_2 \dots a_n$ be a permutation of $\{1, 2, \dots, n\}$, and let $b_1\, b_2 \dots b_n$ be the corresponding inversion table. If one pass of the bubble sort, Algorithm B, changes $a_1\, a_2 \dots a_n$ to the permutation $a'_1\, a'_2 \dots a'_n$, the corresponding inversion table $b'_1\, b'_2 \dots b'_n$ is obtained from $b_1\, b_2 \dots b_n$ by decreasing each nonzero entry by $1$.*

*Proof.* If $a_i$ is preceded by a larger element, the largest preceding element is exchanged with it, so $b_{a_i}$ decreases by $1$. But if $a_i$ is not preceded by a larger element, it is never exchanged with a larger element, so $b_{a_i}$ remains $0$. $\blacksquare$

Thus we can see what happens during a bubble sort by studying the sequence of inversion tables between passes. For example, the successive inversion tables corresponding to Fig. 14 are
$$
\begin{array}{r@{\quad}c}
& 3\ 1\ 8\ 3\ 4\ 5\ 0\ 4\ 0\ 3\ 2\ 2\ 3\ 2\ 1\ 0 \\
\text{Pass 1} & \\[-4pt]
& 2\ 0\ 7\ 2\ 3\ 4\ 0\ 3\ 0\ 2\ 1\ 1\ 2\ 1\ 0\ 0 \\
\text{Pass 2} & \\[-4pt]
& 1\ 0\ 6\ 1\ 2\ 3\ 0\ 2\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0 \\
\text{Pass 3} & \\[-4pt]
& 0\ 0\ 5\ 0\ 1\ 2\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 0
\end{array}
\tag{1}
$$
and so on. If $b_1\, b_2 \dots b_n$ is the inversion table of the input permutation, we must therefore have
$$
\begin{aligned}
A &= 1 + \max\,(b_1, b_2, \dots, b_n), \tag{2} \\
B &= b_1 + b_2 + \cdots + b_n, \tag{3} \\
C &= c_1 + c_2 + \cdots + c_A, \tag{4}
\end{aligned}
$$
where $c_j$ is the value of $\text{BOUND} - 1$ at the beginning of pass $j$. In terms of the inversion table,
$$
c_j = \max\,\{b_i + i \mid b_i \ge j - 1\} - j \tag{5}
$$
(see exercise 5). In example (1) we therefore have $A = 9$, $B = 41$, $C = 15 + 14 + 13 + 12 + 7 + 5 + 4 + 3 + 2 = 75$. The total MIX sorting time for Fig. 14 is $960u$.

The distribution of $B$ (the total number of inversions in a random permutation) is very well-known to us by now; so we are left with $A$ and $C$ to be analyzed.

The probability that $A \le k$ is $1/n!$ times the number of inversion tables having no components $\ge k$, namely $k^{n-k}k!$, when $1 \le k \le n$. Hence the probability that exactly $k$ passes are required is
$$
A_k = \frac{1}{n!}\bigl(k^{n-k}k! - (k - 1)^{n-k+1}(k - 1)!\bigr). \tag{6}
$$

<!-- [Vol. 3 | Book Page 109 | PDF Page 120] -->

The mean value $\sum k A_k$ can now be calculated; summing by parts, it is
$$
A_{\text{ave}} = n + 1 - \sum_{k=0}^n \frac{k^{n-k}k!}{n!} = n + 1 - P(n), \tag{7}
$$
where $P(n)$ is the function whose asymptotic value was found to be $\sqrt{\pi n/2} - \frac{2}{3} + O(1/\sqrt{n})$ in Eq. 1.2.11.3–(24). Formula (7) was stated without proof by E. H. Friend in *JACM* **3** (1956), 150; a proof was given by Howard B. Demuth [Ph.D. Thesis (Stanford University, October 1956), 64–68]. For the standard deviation of $A$, see exercise 7.

The total number of comparisons, $C$, is somewhat harder to handle, and we will consider only $C_{\text{ave}}$. For fixed $n$, let $f_j(k)$ be the number of inversion tables $b_1 \dots b_n$ such that for $1 \le i \le n$ we have either $b_i < j - 1$ or $b_i + i - j \le k$; then
$$
f_j(k) = (j + k)!\,(j - 1)^{n-j-k}, \qquad \text{for } 0 \le k \le n - j. \tag{8}
$$
(See exercise 8.) The average value of $c_j$ in (5) is $\bigl(\sum k(f_j(k) - f_j(k - 1))\bigr)/n!$; summing by parts and then summing on $j$ leads to the formula
$$
C_{\text{ave}} = \binom{n + 1}{2} - \frac{1}{n!} \sum_{\substack{1 \le j \le n \\ 0 \le k \le n - j}} f_j(k) = \binom{n + 1}{2} - \frac{1}{n!} \sum_{0 \le r < s \le n} s!\, r^{n-s}. \tag{9}
$$
Here the asymptotic value is not easy to determine, and we shall return to it at the end of this section.

To summarize our analysis of the bubble sort, the formulas derived above and below may be written as follows:
$$
\begin{aligned}
A &= \bigl(\min 1,\ \text{ave } N - \sqrt{\pi N/2} + O(1),\ \max N\bigr); \tag{10} \\
B &= \bigl(\min 0,\ \text{ave } \tfrac{1}{4}(N^2 - N),\ \max \tfrac{1}{2}(N^2 - N)\bigr); \tag{11} \\
C &= \bigl(\min N - 1,\ \text{ave } \tfrac{1}{2}\bigl(N^2 - N \ln N - (\gamma + \ln 2 - 1)N\bigr) + O(\sqrt{N}), \\
&\qquad\qquad\qquad\qquad \max \tfrac{1}{2}(N^2 - N)\bigr). \tag{12}
\end{aligned}
$$
In each case the minimum occurs when the input is already in order, and the maximum occurs when it is in reverse order; so the MIX running time is $8A + 7B + 8C + 1 = \bigl(\min 8N + 1,\ \text{ave } 5.75N^2 + O(N \log N),\ \max 7.5N^2 + 0.5N + 1\bigr)$.

**Refinements of the bubble sort.** It took a good deal of work to analyze the bubble sort; and although the techniques used in the calculations are instructive, the results are disappointing since they tell us that the bubble sort isn't really very good at all. Compared to straight insertion (Algorithm 5.2.1S), bubble sorting requires a more complicated program and takes more than twice as long!

Some of the bubble sort's deficiencies are easy to spot. For example, in Fig. 14, the first comparison in Pass 4 is redundant, as are the first two in Pass 5 and the first three in Passes 6 and 7. Notice also that elements can never move to the left more than one step per pass; so if the smallest item happens to be initially at the far right we are forced to make the maximum number of

<!-- [Vol. 3 | Book Page 110 | PDF Page 121] -->

![Fig. 16. The cocktail-shaker short [shic].](../../assets/vol3/fig_5_2_2_16.png)

**Fig. 16.** The cocktail-shaker short [shic].

comparisons. This suggests the "cocktail-shaker sort," in which alternate passes go in opposite directions (see Fig. 16). The average number of comparisons is slightly reduced by this approach. K. E. Iverson [*A Programming Language* (Wiley, 1962), 218–219] made an interesting observation in this regard: If $j$ is an index such that $R_j$ and $R_{j+1}$ are not exchanged with each other on two consecutive passes in opposite directions, then $R_j$ and $R_{j+1}$ must be in their final position, and they need not enter into any subsequent comparisons. For example, traversing $4\ 3\ 2\ 1\ 8\ 6\ 9\ 7\ 5$ from left to right yields $3\ 2\ 1\ 4\ 6\ 8\ 7\ 5\ 9$; no interchange occurred between $R_4$ and $R_5$. When we traverse the latter permutation from right to left, we find $R_4$ still less than (the new) $R_5$, so we may immediately conclude that $R_4$ and $R_5$ need not participate in any further comparisons.

But none of these refinements lead to an algorithm better than straight insertion; and we already know that straight insertion isn't suitable for large $N$. Another idea is to eliminate most of the exchanges; since most elements simply shift left one step during an exchange, we could achieve the same effect by viewing the array differently, shifting the origin of indexing! But the resulting algorithm is no better than straight *selection*, Algorithm 5.2.3S, which we shall study later.

In short, the bubble sort seems to have nothing to recommend it, except a catchy name and the fact that it leads to some interesting theoretical problems.

**Batcher's parallel method.** If we are going to have an exchange algorithm whose running time is faster than order $N^2$, we need to select some *nonadjacent* pairs of keys $(K_i, K_j)$ for comparisons; otherwise we will need as many exchanges

<!-- [Vol. 3 | Book Page 111 | PDF Page 122] -->

as the original permutation has inversions, and the average number of inversions is $\frac{1}{4}(N^2 - N)$. An ingenious way to program a sequence of comparisons, looking for potential exchanges, was discovered in 1964 by K. E. Batcher [see *Proc. AFIPS Spring Joint Computer Conference* **32** (1968), 307–314]. His method is not at all obvious; in fact, a fairly intricate proof is needed just to show that it is valid, since comparatively few comparisons are made. We shall discuss two proofs, one in this section and another in Section 5.3.4.

![Fig. 17. Algorithm M.](../../assets/vol3/fig_5_2_2_17.png)

**Fig. 17.** Algorithm M.

Batcher's sorting scheme is similar to shellsort, but the comparisons are done in a novel way so that no propagation of exchanges is necessary. We can, for instance, compare Table 1 (on the next page) to Table 5.2.1–3; Batcher's method achieves the effect of $8$-sorting, $4$-sorting, $2$-sorting, and $1$-sorting, but the comparisons do not overlap. Since Batcher's algorithm essentially merges pairs of sorted subsequences, it may be called the "merge exchange sort."

**Algorithm M** (*Merge exchange*). Records $R_1, \dots, R_N$ are rearranged in place; after sorting is complete their keys will be in order, $K_1 \le \cdots \le K_N$. We assume that $N \ge 2$.

- **M1.** [Initialize $p$.] Set $p \leftarrow 2^{t-1}$, where $t = \lceil \lg N \rceil$ is the least integer such that $2^t \ge N$. (Steps M2 through M5 will be performed for $p = 2^{t-1}, 2^{t-2}, \dots, 1$.)
- **M2.** [Initialize $q$, $r$, $d$.] Set $q \leftarrow 2^{t-1}$, $r \leftarrow 0$, $d \leftarrow p$.
- **M3.** [Loop on $i$.] For all $i$ such that $0 \le i < N - d$ and $i \wedge p = r$, do step M4. Then go to step M5. (Here $i \wedge p$ means the "bitwise and" of the binary representations of $i$ and $p$; each bit of the result is zero except where both $i$ and $p$ have $1$ bits in corresponding positions. Thus $13 \wedge 21 = (1101)_2 \wedge (10101)_2 = (00101)_2 = 5$. At this point, $d$ is an odd multiple of $p$, and $p$ is a power of $2$, so that $i \wedge p \ne (i + d) \wedge p$; it follows that the actions of step M4 can be done for all relevant $i$ in any order, even simultaneously.)
- **M4.** [Compare/exchange $R_{i+1} : R_{i+d+1}$.] If $K_{i+1} > K_{i+d+1}$, interchange the records $R_{i+1} \leftrightarrow R_{i+d+1}$.
- **M5.** [Loop on $q$.] If $q \ne p$, set $d \leftarrow q - p$, $q \leftarrow q/2$, $r \leftarrow p$, and return to M3.
- **M6.** [Loop on $p$.] (At this point the permutation $K_1\, K_2 \dots K_N$ is $p$-ordered.) Set $p \leftarrow \lfloor p/2 \rfloor$. If $p > 0$, go back to M2. $\blacksquare$

<!-- [Vol. 3 | Book Page 112 | PDF Page 123] -->

**Table 1**
MERGE-EXCHANGE SORTING (BATCHER'S METHOD)

![Table 1. Merge-Exchange Sorting (Batcher's Method)](../../assets/vol3/table_5_2_2_1.png)

$$
\begin{array}{cccc@{\quad}cccccccccccccccc}
p & q & r & d & \\
& & & & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 \\
8 & 8 & 0 & 8 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 765 & 275 & 653 & 426 & 512 & 509 & 908 & 677 & 897 & 703 \\
4 & 8 & 0 & 4 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 765 & 275 & 653 & 426 & 512 & 509 & 908 & 677 & 897 & 703 \\
4 & 4 & 4 & 4 \\
& & & & 503 & 087 & 154 & 061 & 612 & 170 & 512 & 275 & 653 & 426 & 765 & 509 & 908 & 677 & 897 & 703 \\
2 & 8 & 0 & 2 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
2 & 4 & 2 & 6 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
2 & 2 & 2 & 2 \\
& & & & 154 & 061 & 503 & 087 & 512 & 170 & 612 & 275 & 653 & 426 & 765 & 509 & 897 & 677 & 908 & 703 \\
1 & 8 & 0 & 1 \\
& & & & 061 & 154 & 087 & 503 & 170 & 512 & 275 & 612 & 426 & 653 & 509 & 765 & 677 & 897 & 703 & 908 \\
1 & 4 & 1 & 7 \\
& & & & 061 & 154 & 087 & 503 & 170 & 512 & 275 & 612 & 426 & 653 & 509 & 765 & 677 & 897 & 703 & 908 \\
1 & 2 & 1 & 3 \\
& & & & 061 & 154 & 087 & 275 & 170 & 426 & 503 & 509 & 512 & 653 & 612 & 703 & 677 & 897 & 765 & 908 \\
1 & 1 & 1 & 1 \\
& & & & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908
\end{array}
$$

Table 1 illustrates the method for $N = 16$. Notice that the algorithm sorts $N$ elements essentially by sorting $R_1, R_3, R_5, \dots$ and $R_2, R_4, R_6, \dots$ independently; then we perform steps M2 through M5 for $p = 1$, in order to merge the two sorted sequences together.

In order to prove that the magic sequence of comparison/exchanges specified in Algorithm M actually will sort all possible input files $R_1\, R_2 \dots R_N$, we must show only that steps M2 through M5 will merge all $2$-ordered files $R_1\, R_2 \dots R_N$ when $p = 1$. For this purpose we can use the lattice-path method of Section 5.2.1 (see Fig. 11 on page 87); each $2$-ordered permutation of $\{1, 2, \dots, N\}$ corresponds uniquely to a path from $(0, 0)$ to $(\lceil N/2 \rceil, \lfloor N/2 \rfloor)$ in a lattice diagram. Figure 18(a) shows an example for $N = 16$, corresponding to the permutation $1\ 3\ 2\ 4\ 10\ 5\ 11\ 6\ 13\ 7\ 14\ 8\ 15\ 9\ 16\ 12$. When we perform step M3 with $p = 1$, $q = 2^{t-1}$, $r = 0$, $d = 1$, the effect is to compare (and possibly exchange) $R_1 : R_2$, $R_3 : R_4$, etc. This operation corresponds to a simple transformation of the lattice path, "folding" it about the diagonal if necessary so that it never goes above the diagonal. (See Fig. 18(b) and the proof in exercise 10.) The

<!-- [Vol. 3 | Book Page 113 | PDF Page 124] -->

next iterations of step M3 have $p = r = 1$, and $d = 2^{t-1} - 1, 2^{t-2} - 1, \dots, 1$; their effect is to compare/exchange $R_2 : R_{2+d}$, $R_4 : R_{4+d}$, etc., and again there is a simple lattice interpretation: The path is "folded" about a line $\frac{1}{2}(d + 1)$ units below the diagonal. See Fig. 18(c) and (d); eventually we get to the path in Fig. 18(e), which corresponds to a completely sorted permutation. This completes a "geometric proof" that Batcher's algorithm is valid; we might call it sorting by folding!

![Fig. 18. A geometric interpretation of Batcher's method, N = 16.](../../assets/vol3/fig_5_2_2_18.png)

**Fig. 18.** A geometric interpretation of Batcher's method, $N = 16$.

A MIX program for Algorithm M appears in exercise 12. Unfortunately the amount of bookkeeping needed to control the sequence of comparisons is rather large, so the program is less efficient than other methods we have seen. But it has one important redeeming feature: All comparison/exchanges specified by a given iteration of step M3 can be done *simultaneously*, on computers or networks that allow parallel computations. With such parallel operations, sorting is completed in $\frac{1}{2}\lceil \lg N \rceil(\lceil \lg N \rceil + 1)$ steps, and this is about as fast as any general method known. *For example, $1024$ elements can be sorted in only $55$ parallel steps by Batcher's method.* The nearest competitor is Pratt's method (see exercise 5.2.1–30), which uses either $40$ or $73$ steps, depending on how we count; if we are willing to allow overlapping comparisons as long as no overlapping exchanges are necessary, Pratt's method requires only $40$ comparison/exchange cycles to sort $1024$ elements. For further comments, see Section 5.3.4.

**Quicksort.** The sequence of comparisons in Batcher's method is predetermined; we compare the same pairs of keys each time, regardless of what we may have learned about the file from previous comparisons. The same is largely true of the bubble sort, although Algorithm B does make limited use of previous knowledge in order to reduce its work at the right end of the file. Let us now turn to a quite different strategy, which uses the result of each comparison to determine what keys are to be compared next. Such a strategy is inappropriate for parallel computations, but on computers that work serially it can be quite fruitful.

The basic idea of the following method is to take one record, say $R_1$, and to move it to the final position that it should occupy in the sorted file, say position $s$. While determining this final position, we will also rearrange the other records so that there will be none with greater keys to the left of position $s$, and none with smaller keys to the right. Thus the file will have been partitioned in such a way

<!-- [Vol. 3 | Book Page 114 | PDF Page 125] -->

that the original sorting problem is reduced to two simpler problems, namely to sort $R_1 \dots R_{s-1}$ and (independently) to sort $R_{s+1} \dots R_N$. We can apply the same technique to each of these subfiles, until the job is done.

There are several ways to achieve such a partitioning into left and right subfiles; the following scheme due to R. Sedgewick seems to be best, for reasons that will become clearer when we analyze the algorithm: Keep two pointers, $i$ and $j$, with $i = 2$ and $j = N$ initially. If $R_i$ is eventually supposed to be part of the left-hand subfile after partitioning (we can tell this by comparing $K_i$ with $K_1$), increase $i$ by $1$, and continue until encountering a record $R_i$ that belongs to the right-hand subfile. Similarly, decrease $j$ by $1$ until encountering a record $R_j$ belonging to the left-hand subfile. If $i < j$, exchange $R_i$ with $R_j$; then move on to process the next records in the same way, "burning the candle at both ends" until $i \ge j$. The partitioning is finally completed by exchanging $R_j$ with $R_1$. For example, consider what happens to our file of sixteen numbers:
$$
\begin{array}{l@{\quad}r@{}c@{}l}
& & \underset{\downarrow}{i}\phantom{\ 512\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ 154\ 509\ 612\ 677\ 765\ } \underset{\downarrow}{j} & \\
\text{Initial file:} & [503\ & \mathbf{087}\ 512\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ 154\ 509\ 612\ 677\ 765\ \mathbf{703} & ] \\
\text{1st exchange:} & 503\ & 087\ \mathbf{512}\ 061\ 908\ 170\ 897\ 275\ 653\ 426\ \mathbf{154}\ 509\ 612\ 677\ 765\ 703 & \\
\text{2nd exchange:} & 503\ & 087\ 154\ 061\ \mathbf{908}\ 170\ 897\ 275\ 653\ \mathbf{426}\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{3rd exchange:} & 503\ & 087\ 154\ 061\ 426\ 170\ \mathbf{897}\ \mathbf{275}\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{Pointers cross:} & 503\ & 087\ 154\ 061\ 426\ 170\ \mathbf{275}\ \mathbf{897}\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & \\
\text{Partitioned file:} & [275\ & 087\ 154\ 061\ 426\ 170]\mathbf{503}[897\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703 & ] \\
& & \phantom{087\ 154\ 061\ 426\ 170]}\overset{\uparrow}{j}\phantom{03[}\overset{\uparrow}{i}\phantom{97\ 653\ 908\ 512\ 509\ 612\ 677\ 765\ 703} &
\end{array}
$$
(In order to indicate the positions of $i$ and $j$, keys $K_i$ and $K_j$ are shown here in **boldface** type.)

Table 2 shows how our example file gets completely sorted by this approach, in $11$ stages. Brackets indicate subfiles that still need to be sorted; double brackets identify the subfile of current interest. Inside a computer, the current subfile can be represented by boundary values $(l, r)$, and the other subfiles by a stack of additional pairs $(l_k, r_k)$. Whenever a file is subdivided, we put the *longer* subfile on the stack and commence work on the shorter one, until we reach trivially short files; this strategy guarantees that the stack will never contain more than $\lg N$ entries (see exercise 20).

The sorting procedure just described may be called *partition-exchange sorting*; it is due to C. A. R. Hoare, whose interesting paper [*Comp. J.* **5** (1962), 10–15] contains one of the most comprehensive accounts of a sorting method that has ever been published. Hoare dubbed his method "quicksort," and that name is not inappropriate, since the inner loops of the computation are extremely fast on most computers. All comparisons during a given stage are made against the same key, so this key may be kept in a register. Only a single index needs to be changed between comparisons. Furthermore, the amount of data movement

<!-- [Vol. 3 | Book Page 115 | PDF Page 126] -->

**Table 2**
QUICKSORTING

$$
\begin{array}{l@{\quad}c@{\quad}c}
& (l, r) & \text{Stack} \\
\hline
\rule{0pt}{12pt}[\![503\ \ 087\ \ 512\ \ 061\ \ 908\ \ 170\ \ 897\ \ 275\ \ 653\ \ 426\ \ 154\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703]\!] & (1, 16) & - \\
[\![275\ \ 087\ \ 154\ \ 061\ \ 426\ \ 170]\!]\ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 6) & (8, 16) \\
[\![170\ \ 087\ \ 154\ \ 061]\!]\ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 4) & (8, 16) \\
[\![061\ \ 087\ \ 154]\!]\ 170\ \ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (1, 3) & (8, 16) \\
\phantom{[\![}061\ [\![087\ \ 154]\!]\ 170\ \ 275\ \ 426\ \ 503\ [897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703] & (2, 3) & (8, 16) \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![897\ \ 653\ \ 908\ \ 512\ \ 509\ \ 612\ \ 677\ \ 765\ \ 703]\!] & (8, 16) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![765\ \ 653\ \ 703\ \ 512\ \ 509\ \ 612\ \ 677]\!]\ 897\ \ 908 & (8, 14) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![677\ \ 653\ \ 703\ \ 512\ \ 509\ \ 612]\!]\ 765\ \ 897\ \ 908 & (8, 13) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ [\![509\ \ 653\ \ 612\ \ 512]\!]\ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (8, 11) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ [\![653\ \ 612\ \ 512]\!]\ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (9, 11) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ [\![512\ \ 612]\!]\ 653\ \ 677\ \ 703\ \ 765\ \ 897\ \ 908 & (9, 10) & - \\
\phantom{[\![}061\ \ 087\ \ 154\ \ 170\ \ 275\ \ 426\ \ 503\ \ 509\ \ 512\ \ 612\ \ 653\ \ 677\ \ 703\ \ 765\ \ 897\ \ 908 & - & - \\
\hline
\end{array}
$$

is quite reasonable; the computation in Table 2, for example, makes only $17$ exchanges.

The bookkeeping required to control $i$, $j$, and the stack is not difficult, but it makes the quicksort partitioning procedure most suitable for fairly large $N$. Therefore the following algorithm uses another strategy after the subfiles have become short.

**Algorithm Q** (*Quicksort*). Records $R_1, \dots, R_N$ are rearranged in place; after sorting is complete their keys will be in order, $K_1 \le \cdots \le K_N$. An auxiliary stack with at most $\lfloor \lg N \rfloor$ entries is needed for temporary storage. This algorithm follows the quicksort partitioning procedure described in the text above, with slight modifications for extra efficiency:

- **a)** We assume the presence of artificial keys $K_0 = -\infty$ and $K_{N+1} = +\infty$ such that
$$
K_0 \le K_i \le K_{N+1} \qquad \text{for } 1 \le i \le N. \tag{13}
$$
(Equality is allowed.)
- **b)** Subfiles of $M$ or fewer elements are left unsorted until the very end of the procedure; then a single pass of straight insertion is used to produce the final ordering. Here $M \ge 1$ is a parameter that should be chosen as described in the text below. (This idea, due to R. Sedgewick, saves some of the overhead that would be necessary if we applied straight insertion directly to each small subfile, unless locality of reference is significant.)
- **c)** Records with equal keys are exchanged, although it is not strictly necessary to do so. (This idea, due to R. C. Singleton, keeps the inner loops fast and helps to split subfiles nearly in half when equal elements are present; see exercise 18.)

- **Q1.** [Initialize.] If $N \le M$, go to step Q9. Otherwise set the stack empty, and set $l \leftarrow 1$, $r \leftarrow N$.

<!-- [Vol. 3 | Book Page 116 | PDF Page 127] -->

![Fig. 19. Partition-exchange sorting (quicksort).](../../assets/vol3/fig_5_2_2_19.png)

**Fig. 19.** Partition-exchange sorting (quicksort).

- **Q2.** [Begin new stage.] (We now wish to sort the subfile $R_l \dots R_r$; from the nature of the algorithm, we have $r \ge l + M$, and $K_{l-1} \le K_i \le K_{r+1}$ for $l \le i \le r$.) Set $i \leftarrow l$, $j \leftarrow r + 1$; and set $K \leftarrow K_l$. (The text below discusses alternative choices for $K$ that might be better.)
- **Q3.** [Compare $K_i : K$.] (At this point the file has been rearranged so that
$$
K_k \le K \quad \text{for } l - 1 \le k \le i, \qquad K \le K_k \quad \text{for } j \le k \le r + 1; \tag{14}
$$
and $l \le i < j$.) Increase $i$ by $1$; then if $K_i < K$, repeat this step. (Since $K_j \ge K$, the iteration must terminate with $i \le j$.)
- **Q4.** [Compare $K : K_j$.] Decrease $j$ by $1$; then if $K < K_j$, repeat this step. (Since $K \ge K_{i-1}$, the iteration must terminate with $j \ge i - 1$.)
- **Q5.** [Test $i : j$.] (At this point, (14) holds except for $k = i$ and $k = j$; also $K_i \ge K \ge K_j$, and $r \ge j \ge i - 1 \ge l$.) If $j \le i$, interchange $R_l \leftrightarrow R_j$ and go to step Q7.
- **Q6.** [Exchange.] Interchange $R_i \leftrightarrow R_j$ and go back to step Q3.
- **Q7.** [Put on stack.] (Now the subfile $R_l \dots R_j \dots R_r$ has been partitioned so that $K_k \le K_j$ for $l - 1 \le k \le j$ and $K_j \le K_k$ for $j \le k \le r + 1$. If $r - j \ge j - l > M$, insert $(j + 1, r)$ on top of the stack, set $r \leftarrow j - 1$, and go to Q2. If $j - l > r - j > M$, insert $(l, j - 1)$ on top of the stack, set $l \leftarrow j + 1$, and go to Q2. (Each entry $(a, b)$ on the stack is a request to sort the subfile $R_a \dots R_b$ at some future time.) Otherwise if $r - j > M \ge j - l$, set $l \leftarrow j + 1$ and go to Q2; or if $j - l > M \ge r - j$, set $r \leftarrow j - 1$ and go to Q2.
- **Q8.** [Take off stack.] If the stack is nonempty, remove its top entry $(l', r')$, set $l \leftarrow l'$, $r \leftarrow r'$, and return to step Q2.
- **Q9.** [Straight insertion sort.] For $j = 2, 3, \dots, N$, if $K_{j-1} > K_j$ do the following operations: Set $K \leftarrow K_j$, $R \leftarrow R_j$, $i \leftarrow j - 1$; then set $R_{i+1} \leftarrow R_i$ and $i \leftarrow i - 1$ one or more times until $K_i \le K$; then set $R_{i+1} \leftarrow R$. (This

<!-- [Vol. 3 | Book Page 117 | PDF Page 128] -->

is Algorithm 5.2.1S, modified as suggested in exercise 5.2.1–10 and answer 5.2.1–33. Step Q9 may be omitted if $M = 1$. *Caution:* The final straight insertion might conceal bugs in steps Q1–Q8; don't trust an implementation just because it gives the correct answers!) $\blacksquare$

The corresponding MIX program is rather long, but not complicated; in fact, a large part of the coding is devoted to step Q7, which just fools around with the variables in a very straightforward way.

**Program Q** (*Quicksort*). Records to be sorted appear in locations $\text{INPUT}+1$ through $\text{INPUT}+N$; assume that locations $\text{INPUT}$ and $\text{INPUT}+N+1$ contain, respectively, the smallest and largest values possible in MIX. The stack is kept in locations $\text{STACK}+1, \text{STACK}+2, \dots$; see exercise 20 for the exact number of locations to set aside for the stack. $\text{rI2} \equiv l$, $\text{rI3} \equiv r$, $\text{rI4} \equiv i$, $\text{rI5} \equiv j$, $\text{rI6} \equiv \text{size of stack}$, $\text{rA} \equiv K \equiv R$. We assume that $N > M$.

| Line | Loc | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | `A` | `EQU` | `2:3` | | First component of stack entry. |
| | `B` | `EQU` | `4:5` | | Second component of stack entry. |
| *01* | `START` | `ENT6` | `0` | $1$ | **Q1.** *Initialize.* Set stack empty. |
| *02* | | `ENT2` | `1` | $1$ | $l \leftarrow 1$. |
| *03* | | `ENT3` | `N` | $1$ | $r \leftarrow N$. |
| *04* | `2H` | `ENT5` | `1,3` | $A$ | **Q2.** *Begin new stage.* $j \leftarrow r + 1$. |
| *05* | | `LDA` | `INPUT,2` | $A$ | $K \leftarrow K_l$. |
| *06* | | `ENT4` | `1,2` | $A$ | $i \leftarrow l + 1$. |
| *07* | | `JMP` | `0F` | $A$ | To Q3 omitting "$i \leftarrow i + 1$". |
| *08* | `6H` | `LDX` | `INPUT,4` | $B$ | **Q6.** *Exchange.* |
| *09* | | `ENT1` | `INPUT,4` | $B$ | |
| *10* | | `MOVE` | `INPUT,5` | $B$ | |
| *11* | | `STX` | `INPUT,5` | $B$ | $R_i \leftrightarrow R_j$. |
| *12* | `3H` | `INC4` | `1` | $C' - A$ | **Q3.** *Compare $K_i : K$.* $i \leftarrow i + 1$. |
| *13* | `0H` | `CMPA` | `INPUT,4` | $C'$ | |
| *14* | | `JG` | `3B` | $C'$ | Repeat if $K > K_i$. |
| *15* | `4H` | `DEC5` | `1` | $C - C'$ | **Q4.** *Compare $K : K_j$.* $j \leftarrow j - 1$. |
| *16* | | `CMPA` | `INPUT,5` | $C - C'$ | |
| *17* | | `JL` | `4B` | $C - C'$ | Repeat if $K < K_j$. |
| *18* | `5H` | `ENTX` | `0,5` | $B + A$ | **Q5.** *Test $i : j$.* |
| *19* | | `DECX` | `0,4` | $B + A$ | |
| *20* | | `JXP` | `6B` | $B + A$ | To Q6 if $j > i$. |
| *21* | | `LDX` | `INPUT,5` | $A$ | |
| *22* | | `STX` | `INPUT,2` | $A$ | $R_l \leftarrow R_j$. |
| *23* | | `STA` | `INPUT,5` | $A$ | $R_j \leftarrow R$. |
| *24* | `7H` | `ENT4` | `0,3` | $A$ | **Q7.** *Put on stack.* |
| *25* | | `DEC4` | `M,5` | $A$ | $\text{rI4} \leftarrow r - j - M$. |
| *26* | | `ENT1` | `0,5` | $A$ | |
| *27* | | `DEC1` | `M,2` | $A$ | $\text{rI1} \leftarrow j - l - M$. |
| *28* | | `ENTA` | `0,4` | $A$ | |
| *29* | | `DECA` | `0,1` | $A$ | |
| *30* | | `JANN` | `1F` | $A$ | Jump if $r - j \ge j - l$. |
| *31* | | `J1NP` | `8F` | $A'$ | To Q8 if $M \ge j - l > r - j$. |
| *32* | | `J4NP` | `3F` | $S' + A''$ | Jump if $j - l > M \ge r - j$. |

<!-- [Vol. 3 | Book Page 118 | PDF Page 129] -->

| Line | Loc | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *33* | | `INC6` | `1` | $S'$ | (Now $j - l > r - j > M$.) |
| *34* | | `ST2` | `STACK,6(A)` | $S'$ | |
| *35* | | `ENTA` | `-1,5` | $S'$ | |
| *36* | | `STA` | `STACK,6(B)` | $S'$ | $(l, j - 1) \Rightarrow \text{stack}$. |
| *37* | `4H` | `ENT2` | `1,5` | $S' + A'''$ | $l \leftarrow j + 1$. |
| *38* | | `JMP` | `2B` | $S' + A'''$ | To Q2. |
| *39* | `1H` | `J4NP` | `8F` | $A - A'$ | To Q8 if $M \ge r - j \ge j - l$. |
| *40* | | `J1NP` | `4B` | $S - S' + A'''$ | Jump if $r - j > M \ge j - l$. |
| *41* | | `INC6` | `1` | $S - S'$ | (Now $r - j \ge j - l > M$.) |
| *42* | | `ST3` | `STACK,6(B)` | $S - S'$ | |
| *43* | | `ENTA` | `1,5` | $S - S'$ | |
| *44* | | `STA` | `STACK,6(A)` | $S - S'$ | $(j + 1, r) \Rightarrow \text{stack}$. |
| *45* | `3H` | `ENT3` | `-1,5` | $S - S' + A''$ | $r \leftarrow j - 1$. |
| *46* | | `JMP` | `2B` | $S - S' + A''$ | To Q2. |
| *47* | `8H` | `LD2` | `STACK,6(A)` | $S + 1$ | **Q8.** *Take off stack.* |
| *48* | | `LD3` | `STACK,6(B)` | $S + 1$ | |
| *49* | | `DEC6` | `1` | $S + 1$ | $(l, r) \Leftarrow \text{stack}$. |
| *50* | | `J6NN` | `2B` | $S + 1$ | To Q2 if stack wasn't empty. |
| *51* | `9H` | `ENT5` | `2-N` | $1$ | **Q9.** *Straight insertion sort.* $j \leftarrow 2$. |
| *52* | `2H` | `LDA` | `INPUT+N,5` | $N - 1$ | $K \leftarrow K_j$, $R \leftarrow R_j$. |
| *53* | | `CMPA` | `INPUT+N-1,5` | $N - 1$ | (In this loop, $\text{rI5} \equiv j - N$) |
| *54* | | `JGE` | `6F` | $N - 1$ | Jump if $K \ge K_{j-1}$. |
| *55* | `3H` | `ENT4` | `N-1,5` | $D$ | $i \leftarrow j - 1$. |
| *56* | `4H` | `LDX` | `INPUT,4` | $E$ | |
| *57* | | `STX` | `INPUT+1,4` | $E$ | $R_{i+1} \leftarrow R_i$. |
| *58* | | `DEC4` | `1` | $E$ | $i \leftarrow i - 1$. |
| *59* | | `CMPA` | `INPUT,4` | $E$ | |
| *60* | | `JL` | `4B` | $E$ | Repeat if $K < K_i$. |
| *61* | `5H` | `STA` | `INPUT+1,4` | $D$ | $R_{i+1} \leftarrow R$. |
| *62* | `6H` | `INC5` | `1` | $N - 1$ | |
| *63* | | `J5NP` | `2B` | $N - 1$ | $2 \le j \le N$. $\blacksquare$ |

**Analysis of quicksort.** The timing information shown with Program Q is not hard to derive using Kirchhoff's conservation law (Section 1.3.3) and the fact that everything put onto the stack is eventually removed again. Kirchhoff's law applied at Q2 also shows that
$$
A = 1 + (S' + A''') + (S - S' + A'') + S = 2S + 1 + A'' + A''', \tag{15}
$$
hence the total running time comes to
$$
24A + 11B + 4C + 3D + 8E + 7N + 9S \text{ units,}
$$
where
$$
\begin{aligned}
A &= \text{number of partitioning stages;} \\
B &= \text{number of exchanges in step Q6;} \\
C &= \text{number of comparisons made while partitioning;} \\
D &= \text{number of times } K_{j-1} > K_j \text{ during straight insertion (step Q9);} \\
E &= \text{number of inversions removed by straight insertion;} \\
S &= \text{number of times an entry is put on the stack.}
\end{aligned}
\tag{16}
$$

<!-- [Vol. 3 | Book Page 119 | PDF Page 130] -->

By analyzing these six quantities, we will be able to make an intelligent choice of the parameter $M$ that specifies the "threshold" between straight insertion and partitioning. The analysis is particularly instructive because the algorithm is rather complex; the unraveling of this complexity makes a particularly good illustration of important techniques. However, nonmathematical readers are advised to skip to Eq. (25).

As in most other analyses of this chapter, we shall assume that the keys to be sorted are distinct; exercise 18 indicates that equalities between keys do not seriously harm the efficiency of Algorithm Q, and in fact they seem to help it. Since the method depends only on the relative order of the keys, we may as well assume that they are simply $\{1, 2, \dots, N\}$ in some order.

We can attack this problem by considering the behavior of the very first partitioning stage, which takes us to Q7 for the first time. Once this partitioning has been achieved, *both of the subfiles $R_1 \dots R_{j-1}$ and $R_{j+1} \dots R_N$ will be in random order if the original file was in random order*, since the relative order of elements in these subfiles has no effect on the partitioning algorithm. Therefore the contribution of subsequent partitionings can be determined by induction on $N$. (This is an important observation, since some alternative algorithms that violate this property have turned out to be significantly slower; see *Computing Surveys* **6** (1974), 287–289.)

Let $s$ be the value of the first key, $K_1$, and assume that exactly $t$ of the keys $K_1, \dots, K_s$ are greater than $s$. (Remember that the keys being sorted are the integers $\{1, 2, \dots, N\}$.) If $s = 1$, it is easy to see what happens during the first stage of partitioning: Step Q3 is performed once, step Q4 is performed $N$ times, and then step Q5 takes us to Q7. So the contributions of the first stage in this case are $A = 1$, $B = 0$, $C = N + 1$. A similar but slightly more complicated argument when $s > 1$ (see exercise 21) shows that the contributions of the first stage to the total running time are, in general,
$$
A = 1, \quad B = t, \quad C = N + 1, \qquad \text{for } 1 \le s \le N. \tag{17}
$$
To this we must add the contributions of the later stages, which sort subfiles of $s - 1$ and $N - s$ elements, respectively.

If we assume that the original file is in random order, it is now possible to write down formulas that define the generating functions for the probability distributions of $A, B, \dots, S$ (see exercise 22). But for simplicity we shall consider here only the *average* values of these quantities, $A_N, B_N, \dots, S_N$, as functions of $N$. Consider, for example, the average number of comparisons, $C_N$, that occur during the partitioning process. When $N \le M$, $C_N = 0$. Otherwise, since any given value of $s$ occurs with probability $1/N$, we have
$$
\begin{aligned}
C_N &= \frac{1}{N} \sum_{s=1}^N (N + 1 + C_{s-1} + C_{N-s}) \\
&= N + 1 + \frac{2}{N} \sum_{0 \le k < N} C_k, \qquad \text{for } N > M.
\end{aligned}
\tag{18}
$$

<!-- [Vol. 3 | Book Page 120 | PDF Page 131] -->

Similar formulas hold for other quantities $A_N, B_N, D_N, E_N, S_N$ (see exercise 23).

There is a simple way to solve recurrence relations of the form
$$
x_n = f_n + \frac{2}{n} \sum_{0 \le k < n} x_k, \qquad \text{for } n \ge m. \tag{19}
$$
The first step is to get rid of the summation sign: Since
$$
\begin{aligned}
(n + 1)x_{n+1} &= (n + 1)f_{n+1} + 2 \sum_{0 \le k \le n} x_k, \\
n x_n &= n f_n + 2 \sum_{0 \le k < n} x_k,
\end{aligned}
$$
we may subtract, obtaining
$$
(n + 1)x_{n+1} - n x_n = g_n + 2x_n, \qquad \text{where } g_n = (n + 1)f_{n+1} - n f_n.
$$
Now the recurrence takes the much simpler form
$$
(n + 1)x_{n+1} = (n + 2)x_n + g_n, \qquad \text{for } n \ge m. \tag{20}
$$
*Any* recurrence relation that has the general form
$$
a_n x_{n+1} = b_n x_n + g_n \tag{21}
$$
can be reduced to a summation if we multiply both sides by the "summation factor" $a_0\, a_1 \dots a_{n-1} / b_0\, b_1 \dots b_n$; we obtain
$$
y_{n+1} = y_n + c_n, \quad \text{where} \quad y_n = \frac{a_0 \dots a_{n-1}}{b_0 \dots b_{n-1}} x_n, \quad c_n = \frac{a_0 \dots a_{n-1}}{b_0\, b_1 \dots b_n} g_n. \tag{22}
$$
In our case (20), the summation factor is simply $n!/(n + 2)! = 1/(n + 1)(n + 2)$, so we find that the simple relation
$$
\frac{x_{n+1}}{n + 2} = \frac{x_n}{n + 1} + \frac{(n + 1)f_{n+1} - n f_n}{(n + 1)(n + 2)}, \qquad \text{for } n \ge m, \tag{23}
$$
is a consequence of (19).

For example, if we set $f_n = 1/n$, we get the unexpected result $x_n/(n + 1) = x_m/(m + 1)$ for all $n \ge m$. If we set $f_n = n + 1$, we get
$$
\begin{aligned}
x_n/(n + 1) &= 2/(n + 1) + 2/n + \cdots + 2/(m + 2) + x_m/(m + 1) \\
&= 2(H_{n+1} - H_{m+1}) + x_m/(m + 1),
\end{aligned}
$$
for all $n \ge m$. Thus we obtain the solution to (18) by setting $m = M + 1$ and $x_n = 0$ for $n \le M$; the required formula is
$$
\begin{aligned}
C_N &= (N + 1)(2H_{N+1} - 2H_{M+2} + 1) \\
&\approx 2(N + 1) \ln\left(\frac{N + 1}{M + 2}\right), \qquad \text{for } N > M.
\end{aligned}
\tag{24}
$$
Exercise 6.2.2–8 proves that, when $M = 1$, the standard deviation of $C_N$ is asymptotically $\sqrt{(21 - 2\pi^2)/3}\,N$; this is reasonably small compared to (24).

<!-- [Vol. 3 | Book Page 121 | PDF Page 132] -->

The other quantities can be found in a similar way (see exercise 23); when $N > M$ we have
$$
\begin{aligned}
A_N &= 2(N + 1)/(M + 2) - 1, \\
B_N &= \frac{1}{6}(N + 1)\left(2H_{N+1} - 2H_{M+2} + 1 - \frac{6}{M + 2}\right) + \frac{1}{2}, \\
D_N &= (N + 1)\bigl(1 - 2H_{M+1}/(M + 2)\bigr), \\
E_N &= \frac{1}{6}(N + 1)M(M - 1)/(M + 2); \\
S_N &= (N + 1)/(2M + 3) - 1, \qquad \text{for } N > 2M + 1.
\end{aligned}
\tag{25}
$$

The discussion above shows that it is possible to carry out an exact analysis of the average running time of a fairly complex program, by using techniques that we have previously applied only to simpler cases.

Formulas (24) and (25) can be used to determine the best value of $M$ on a particular computer. In MIX's case, Program Q requires $(35/3)(N + 1)H_{N+1} + \frac{1}{6}(N + 1)f(M) - 34.5$ units of time on the average, for $N > 2M + 1$, where
$$
f(M) = 8M - 70H_{M+2} + 71 - 36\frac{H_{M+1}}{M + 2} + \frac{270}{M + 2} + \frac{54}{2M + 3}. \tag{26}
$$
We want to choose $M$ so that $f(M)$ is a minimum, and a simple computer calculation shows that $M = 9$ is best. The average running time of Program Q is approximately $11.667(N + 1)\ln N - 1.74N - 18.74$ units when $M = 9$, for large $N$.

So Program Q is quite fast, on the average, considering that it requires very little memory space. Its speed is primarily due to the fact that the inner loops, in steps Q3 and Q4, are extremely short — only three MIX instructions each (see lines 12–14 and 15–17). The number of exchanges, in step Q6, is only about $1/6$ of the number of comparisons in steps Q3 and Q4; hence we have saved a significant amount of time by not comparing $i$ to $j$ in the inner loops.

But what is the *worst* case of Algorithm Q? Are there some inputs that it does not handle efficiently? The answer to this question is quite embarrassing: If the original file is already in order, with $K_1 < K_2 < \cdots < K_N$, each "partitioning" operation is almost useless, since it reduces the size of the subfile by only one element! So this situation (which ought to be easiest of all to sort) makes quicksort anything but quick; the sorting time becomes proportional to $N^2$ instead of $N \lg N$. (See exercise 25.) Unlike the other sorting methods we have seen, Algorithm Q *likes* a disordered file.

Hoare suggested two ways to remedy the situation, in his original paper, by choosing a better value of the test key $K$ that governs the partitioning. One of his recommendations was to choose a *random* integer $q$ between $l$ and $r$ in the last part of step Q2; we can change the instruction "$K \leftarrow K_l$" to
$$
K \leftarrow K_q, \qquad R \leftarrow R_q, \qquad R_q \leftarrow R_l, \qquad R_l \leftarrow R \tag{27}
$$


<!-- [Vol. 3 | Book Page 122 | PDF Page 133] -->

in that step. (The last assignment "$R_l \leftarrow R$" is necessary; otherwise step Q4 would stop with $j = l - 1$ when $K$ is the smallest key of the subfile being partitioned.) According to Eqs. (25), such random integers need to be calculated only $2(N + 1)/(M + 2) - 1$ times on the average, so the additional running time is not substantial; and the random choice gives good protection against the occurrence of the worst case. Even a mildly random choice of $q$ should be safe. Exercise 58 proves that, with truly random $q$, the probability of more than, say, $20 N \ln N$ comparisons will surely be less than $10^{-8}$.

Hoare's second suggestion was to look at a small sample of the file and to choose a median value of the sample. This approach was adopted by R. C. Singleton [*CACM* **12** (1969), 185–187], who suggested letting $K_q$ be the median of the three values
$$
K_l, \qquad K_{\lfloor (l+r)/2 \rfloor}, \qquad K_r. \tag{28}
$$
Singleton's procedure cuts the number of comparisons down from $2N \ln N$ to about $\frac{12}{7} N \ln N$ (see exercise 29). It can be shown that $B_N$ is asymptotically $C_N/5$ instead of $C_N/6$ in this case, so the median method slightly increases the amount of time spent in transferring the data; the total running time therefore decreases by roughly $8$ percent. (See exercise 56 for a detailed analysis.) The worst case is still of order $N^2$, but such slow behavior will hardly ever occur.

W. D. Frazer and A. C. McKellar [*JACM* **17** (1970), 496–507] have suggested taking a much larger sample consisting of $2^k - 1$ records, where $k$ is chosen so that $2^k \approx N/\ln N$. The sample can be sorted by the usual quicksort method, then inserted among the remaining records by taking $k$ passes over the file (partitioning it into $2^k$ subfiles, bounded by the elements of the sample). Finally the subfiles are sorted. The average number of comparisons required by such a "samplesort" procedure is about the same as in Singleton's median method, when $N$ is in a practical range, but it decreases to the asymptotic value $N \lg N$ as $N \to \infty$.

An absolute guarantee of $O(N \log N)$ sorting time in the worst case, together with fast running time on the average, can be obtained by combining quicksort with other schemes. For example, D. R. Musser [*Software Practice & Exper.* **27** (1997), 983–993] has suggested adding a "depth of partitioning" component to each entry on quicksort's stack. If any subfile is found to have been subdivided more than, say, $2 \lg N$ times, we can abandon Algorithm Q and switch to Algorithm 5.2.3H. The inner loop time remains unchanged, so the average total running time remains almost the same as before.

Robert Sedgewick has analyzed a number of optimized variants of quicksort in *Acta Informatica* **7** (1977), 327–356, and in *CACM* **21** (1978), 847–857, **22** (1979), 368. See also J. L. Bentley and M. D. McIlroy, *Software Practice & Exper.* **23** (1993), 1249–1265, for a version of quicksort that has been tuned up to fit the $\text{UNIX}^{\circledR}$ software library, based on $15$ further years of experience.

**Radix exchange.** We come now to a method that is quite different from any of the sorting schemes we have seen before; it makes use of the *binary representation* of the keys, so it is intended only for binary computers. Instead

<!-- [Vol. 3 | Book Page 123 | PDF Page 134] -->

of comparing two keys with each other, this method inspects individual bits of the keys, to see if they are $0$ or $1$. In other respects it has the characteristics of exchange sorting, and, in fact, it is rather similar to quicksort. Since it depends on radix $2$ representations, we call it "radix exchange sorting." The algorithm can be described roughly as follows:

- **i)** Sort the sequence on its *most significant binary bit*, so that all keys that have a leading $0$ come before all keys that have a leading $1$. This sorting is done by finding the leftmost key $K_i$ that has a leading $1$, and the rightmost key $K_j$ with a leading $0$. Then $R_i$ and $R_j$ are exchanged and the process is repeated until $i > j$.
- **ii)** Let $F_0$ be the elements with leading bit $0$, and let $F_1$ be the others. Apply the radix exchange sorting method to $F_0$ (starting now at the *second* bit from the left instead of the most significant bit), until $F_0$ is completely sorted; then do the same for $F_1$.

For example, Table 3 shows how the radix exchange sort acts on our $16$ random numbers, which have been converted to octal notation. Stage $1$ in the table shows the initial input, and after exchanging on the first bit we get to stage $2$. Stage $2$ sorts the first group on bit $2$, and stage $3$ works on bit $3$. (The reader should mentally convert the octal notation to $10$-bit binary numbers. For example, *0232* stands for $(0\,010\,011\,010)_2$.) When we reach stage $5$, after sorting on bit $4$, we find that each group remaining has but a single element, so this part of the file need not be further examined. The notation "${}^4[\textit{0232}\ \ \textit{0252}]$" means that the subfile $\textit{0232}\ \ \textit{0252}$ is waiting to be sorted on bit $4$ from the left. In this particular case, no progress occurs when sorting on bit $4$; we need to go to bit $5$ before the items are separated.

The complete sorting process shown in Table 3 takes $22$ stages, somewhat more than the comparable number for quicksort (Table 2). Similarly, the number of bit inspections, $82$, is rather high; but we shall see that the number of bit inspections for large $N$ is actually less than the number of comparisons made by quicksort, assuming a uniform distribution of keys. The total number of exchanges in Table 3 is $17$, which is quite reasonable. Note that bit inspections never have to go past bit $7$ here, although $10$-bit numbers are being sorted.

As in quicksort, we can use a stack to keep track of the "boundary line information" for waiting subfiles. Instead of sorting the smallest subfile first, it is convenient simply to go from left to right, since the stack size in this case can never exceed the number of bits in the keys being sorted. In the following algorithm the stack entry $(r, b)$ is used to indicate the right boundary $r$ of a subfile waiting to be sorted on bit $b$; the left boundary need not be recorded in the stack — it is implicit because of the left-to-right nature of the procedure.

**Algorithm R** (*Radix exchange sort*). Records $R_1, \dots, R_N$ are rearranged in place; after sorting is complete, their keys will be in order, $K_1 \le \cdots \le K_N$. Each key is assumed to be a nonnegative $m$-bit binary number, $(a_1\, a_2 \dots a_m)_2$; the $i$th most significant bit, $a_i$, is called "bit $i$" of the key. An auxiliary stack with room for at most $m - 1$ entries is needed for temporary storage. This algorithm

<!-- [Vol. 3 | Book Page 124 | PDF Page 135] -->

**Table 3**
RADIX EXCHANGE SORTING

$$
\begin{array}{r@{\quad}l@{\quad}c@{\ }c@{\ }c@{\quad}r}
\text{Stage} & & l & r & b & \text{Stack} \\
\hline
\rule{0pt}{12pt} 1 & {}^1[\![\textit{0767}\ \ \textit{0127}\ \ \textit{1000}\ \ \textit{0075}\ \ \textit{1614}\ \ \textit{0252}\ \ \textit{1601}\ \ \textit{0423}\ \ \textit{1215}\ \ \textit{0652}\ \ \textit{0232}\ \ \textit{0775}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}]\!] & 1 & 16 & 1 & \text{---} \\
2 & {}^2[\![\textit{0767}\ \ \textit{0127}\ \ \textit{0775}\ \ \textit{0075}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0652}\ \ \textit{0423}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 8 & 2 & (16, 2) \\
3 & {}^3[\![\textit{0252}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0075}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 4 & 3 & (8, 3)(16, 2) \\
4 & {}^4[\![\textit{0075}\ \ \textit{0127}]\!]{}^4[\textit{0232}\ \ \textit{0252}]\ {}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 1 & 2 & 4 & (4, 4)(8, 3)(16, 2) \\
5 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ {}^4[\![\textit{0232}\ \ \textit{0252}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 3 & 4 & 4 & (8, 3)(16, 2) \\
6 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ {}^5[\![\textit{0232}\ \ \textit{0252}]\!]{}^3[\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\ {}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 3 & 4 & 5 & (8, 3)(16, 2) \\
7 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ {}^3[\![\textit{0775}\ \ \textit{0767}\ \ \textit{0652}\ \ \textit{0423}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 5 & 8 & 3 & (16, 2) \\
8 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ {}^4[\![\textit{0767}\ \ \textit{0652}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 6 & 8 & 4 & (16, 2) \\
9 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^5[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 5 & (16, 2) \\
10 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^6[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 6 & (16, 2) \\
11 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ {}^7[\![\textit{0767}\ \ \textit{0775}]\!]{}^2[\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}] & 7 & 8 & 7 & (16, 2) \\
12 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^2[\![\textit{1215}\ \ \textit{1601}\ \ \textit{1614}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}\ \ \textit{1375}\ \ \textit{1277}]\!] & 9 & 16 & 2 & \text{---} \\
13 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^3[\![\textit{1215}\ \ \textit{1277}\ \ \textit{1375}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1245}]\!]{}^3[\textit{1614}\ \ \textit{1601}] & 9 & 14 & 3 & (16, 3) \\
14 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ {}^4[\![\textit{1144}\ \ \textit{1000}]\!]{}^4[\textit{1375}\ \ \textit{1277}\ \ \textit{1215}\ \ \textit{1245}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 9 & 10 & 4 & (14, 4)(16, 3) \\
15 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ {}^4[\![\textit{1375}\ \ \textit{1277}\ \ \textit{1215}\ \ \textit{1245}]\!]\ {}^3[\textit{1614}\ \ \textit{1601}] & 11 & 14 & 4 & (16, 3) \\
16 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ {}^5[\![\textit{1245}\ \ \textit{1277}\ \ \textit{1215}]\!]{}^5[\textit{1375}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 11 & 13 & 5 & (14, 5)(16, 3) \\
17 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ {}^6[\![\textit{1277}\ \ \textit{1245}]\!]{}^5[\textit{1375}]\ {}^3[\textit{1614}\ \ \textit{1601}] & 12 & 13 & 6 & (14, 5)(16, 3) \\
18 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^3[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 3 & \text{---} \\
19 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^4[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 4 & \text{---} \\
20 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^5[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 5 & \text{---} \\
21 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^6[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 6 & \text{---} \\
22 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ {}^7[\![\textit{1614}\ \ \textit{1601}]\!] & 15 & 16 & 7 & \text{---} \\
23 & \phantom{{}^4[\![}\textit{0075}\ \ \textit{0127}\ \ \textit{0232}\ \ \textit{0252}\ \ \textit{0423}\ \ \textit{0652}\ \ \textit{0767}\ \ \textit{0775}\ \ \textit{1000}\ \ \textit{1144}\ \ \textit{1215}\ \ \textit{1245}\ \ \textit{1277}\ \ \textit{1375}\ \ \textit{1601}\ \ \textit{1614} & 17 & \text{--} & \text{--} & \text{---} \\
\hline
\end{array}
$$

The radix exchange method looks precisely once at every bit that is needed to determine the final order of the keys.

<!-- [Vol. 3 | Book Page 125 | PDF Page 136] -->

essentially follows the radix exchange partitioning procedure described in the text above; certain improvements in its efficiency are possible, as described in the text and exercises below.

- **R1.** [Initialize.] Set the stack empty, and set $l \leftarrow 1$, $r \leftarrow N$, $b \leftarrow 1$.
- **R2.** [Begin new stage.] (We now wish to sort the subfile $R_l \le \cdots \le R_r$ on bit $b$; from the nature of the algorithm, we have $l \le r$.) If $l = r$, go to step R10 (since a one-word file is already sorted). Otherwise set $i \leftarrow l$, $j \leftarrow r$.
- **R3.** [Inspect $K_i$ for $1$.] Examine bit $b$ of $K_i$. If it is a $1$, go to step R6.
- **R4.** [Increase $i$.] Increase $i$ by $1$. If $i \le j$, return to step R3; otherwise go to step R8.
- **R5.** [Inspect $K_{j+1}$ for $0$.] Examine bit $b$ of $K_{j+1}$. If it is a $0$, go to step R7.
- **R6.** [Decrease $j$.] Decrease $j$ by $1$. If $i \le j$, go to step R5; otherwise go to step R8.
- **R7.** [Exchange $R_i, R_{j+1}$.] Interchange records $R_i \leftrightarrow R_{j+1}$; then go to step R4.
- **R8.** [Test special cases.] (At this point a partitioning stage has been completed; $i = j + 1$, bit $b$ of keys $K_l, \dots, K_j$ is $0$, and bit $b$ of keys $K_i, \dots, K_r$ is $1$.) Increase $b$ by $1$. If $b > m$, where $m$ is the total number of bits in the keys, go to step R10. (In such a case, the subfile $R_l \dots R_r$ has been sorted. This test need not be made if there is no chance of having equal keys present in the file.) Otherwise if $j < l$ or $j = r$, go back to step R2 (all bits examined were $1$ or $0$, respectively). Otherwise if $j = l$, increase $l$ by $1$ and go to step R2 (there was only one $0$ bit).
- **R9.** [Put on stack.] Insert the entry $(r, b)$ on top of the stack; then set $r \leftarrow j$ and go to step R2.
- **R10.** [Take off stack.] If the stack is empty, we are done sorting; otherwise set $l \leftarrow r + 1$, remove the top entry $(r', b')$ of the stack, set $r \leftarrow r'$, $b \leftarrow b'$, and return to step R2. $\blacksquare$

**Program R** (*Radix exchange sort*). The following MIX code uses essentially the same conventions as Program Q. We have $\text{rI1} \equiv l - r$, $\text{rI2} \equiv r$, $\text{rI3} \equiv i$, $\text{rI4} \equiv j$, $\text{rI5} \equiv m - b$, $\text{rI6} \equiv \text{size of stack}$, except that it proves convenient for certain instructions (designated below) to leave $\text{rI3} = i - j$ or $\text{rI4} = j - i$. Because of the binary nature of radix exchange, this program uses the operations `SRB` (shift right AX binary), `JAE` (jump A even), and `JAO` (jump A odd), defined in Section 4.5.2. We assume that $N \ge 2$.

| Line | Loc | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT6` | `0` | $1$ | **R1.** *Initialize.* Set stack empty. |
| *02* | | `ENT1` | `1-N` | $1$ | $l \leftarrow 1$. |
| *03* | | `ENT2` | `N` | $1$ | $r \leftarrow N$. |
| *04* | | `ENT5` | `M-1` | $1$ | $b \leftarrow 1$. |
| *05* | | `JMP` | `1F` | $1$ | To R2 (omit testing $l = r$). |
| *06* | `9H` | `INC6` | `1` | $S$ | **R9.** *Put on stack.* $\qquad [\text{rI4} = l - j]$ |
| *07* | | `ST2` | `STACK,6(A)` | $S$ | |
| *08* | | `ST5` | `STACK,6(B)` | $S$ | $(r, b) \Rightarrow \text{stack}$. |

<!-- [Vol. 3 | Book Page 126 | PDF Page 137] -->

| Line | Loc | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *09* | | `ENN1` | `0,4` | $S$ | $\text{rI1} \leftarrow l - j$. |
| *10* | | `ENT2` | `-1,3` | $S$ | $r \leftarrow j$. |
| *11* | `1H` | `ENT3` | `0,1` | $A$ | **R2.** *Begin new stage.* $\qquad [\text{rI3} = i - j]$ |
| *12* | | `ENT4` | `0,2` | $A$ | $i \leftarrow l$, $j \leftarrow r$. $\qquad [\text{rI3} = i - j]$ |
| *13* | `3H` | `INC3` | `0,4` | $C'$ | **R3.** *Inspect $K_i$ for $1$.* |
| *14* | | `LDA` | `INPUT,3` | $C'$ | |
| *15* | | `SRB` | `0,5` | $C'$ | $\text{units bit of rA} \leftarrow \text{bit } b \text{ of } K_i$. |
| *16* | | `JAE` | `4F` | $C'$ | To R4 if it is $0$. |
| *17* | `6H` | `DEC4` | `1,3` | $C'' + X$ | **R6.** *Decrease $j$.* $j \leftarrow j - 1$. $[\text{rI4} = j - i]$ |
| *18* | | `J4N` | `8F` | $C'' + X$ | To R8 if $j < i$. $\qquad [\text{rI4} = j - i]$ |
| *19* | `5H` | `INC4` | `0,3` | $C''$ | **R5.** *Inspect $K_{j+1}$ for $0$.* |
| *20* | | `LDA` | `INPUT+1,4` | $C''$ | |
| *21* | | `SRB` | `0,5` | $C''$ | $\text{units bit of rA} \leftarrow \text{bit } b \text{ of } K_{j+1}$. |
| *22* | | `JAO` | `6B` | $C''$ | To R6 if it is $1$. |
| *23* | `7H` | `LDA` | `INPUT+1,4` | $B$ | **R7.** *Exchange $R_i, R_{j+1}$.* |
| *24* | | `LDX` | `INPUT,3` | $B$ | |
| *25* | | `STX` | `INPUT+1,4` | $B$ | |
| *26* | | `STA` | `INPUT,3` | $B$ | |
| *27* | `4H` | `DEC3` | `-1,4` | $C' - X$ | **R4.** *Increase $i$.* $i \leftarrow i + 1$. $[\text{rI3} = i - j]$ |
| *28* | | `J3NP` | `3B` | $C' - X$ | To R3 if $i \le j$. $\qquad [\text{rI3} = i - j]$ |
| *29* | | `INC3` | `0,4` | $A - X$ | $\text{rI3} \leftarrow i$. |
| *30* | `8H` | `J5Z` | `0F` | $A$ | **R8.** *Test special cases.* $[\text{rI4 unknown}]$ |
| *31* | | `DEC5` | `1` | $A - G$ | To R10 if $b = m$, else $b \leftarrow b - 1$. |
| *32* | | `ENT4` | `-1,3` | $A - G$ | $\text{rI4} \leftarrow j$. |
| *33* | | `DEC4` | `0,2` | $A - G$ | $\text{rI4} \leftarrow j - r$. |
| *34* | | `J4Z` | `1B` | $A - G$ | To R2 if $j = r$. |
| *35* | | `DEC4` | `0,1` | $A - G - R$ | $\text{rI4} \leftarrow j - l$. |
| *36* | | `J4N` | `1B` | $A - G - R$ | To R2 if $j < l$. |
| *37* | | `J4NZ` | `9B` | $A - G - L - R$ | To R9 if $j \ne l$. |
| *38* | | `INC1` | `1` | $K$ | $l \leftarrow l + 1$. |
| *39* | `2H` | `J1NZ` | `1B` | $K + S$ | Jump if $l \ne r$. |
| *40* | `0H` | `ENT1` | `1,2` | $S + 1$ | **R10.** *Take off stack.* |
| *41* | | `LD2` | `STACK,6(A)` | $S + 1$ | |
| *42* | | `DEC1` | `0,2` | $S + 1$ | |
| *43* | | `LD5` | `STACK,6(B)` | $S + 1$ | $\text{stack} \Rightarrow (r, b)$. |
| *44* | | `DEC6` | `1` | $S + 1$ | |
| *45* | | `J6NN` | `2B` | $S + 1$ | To R2 if stack was nonempty. $\blacksquare$ |

The running time of this radix exchange program depends on
$$
\begin{aligned}
A &= \text{number of stages encountered with } l < r; \\
B &= \text{number of exchanges;} \\
C &= C' + C'' = \text{number of bit inspections;} \\
G &= \text{number of times } b > m \text{ in step R8;} \\
K &= \text{number of times } b \le m,\, j = l \text{ in step R8;} \\
L &= \text{number of times } b \le m,\, j < l \text{ in step R8;} \\
R &= \text{number of times } b \le m,\, j = r \text{ in step R8;} \\
S &= \text{number of times things are entered onto the stack;} \\
X &= \text{number of times } j < i \text{ in step R6.}
\end{aligned}
\tag{29}
$$

<!-- [Vol. 3 | Book Page 127 | PDF Page 138] -->

By Kirchhoff's law, $S = A - G - K - L - R$; so the total running time comes to $27A + 8B + 8C - 23G - 14K - 17L - 19R - X + 13$ units. The bit-inspection loops can be made somewhat faster, as shown in exercise 34, at the expense of a more complicated program. It is also possible to increase the speed of radix exchange by using straight insertion whenever $r - l$ is sufficiently small, as we did in Algorithm Q; but we shall not dwell on these refinements.

In order to analyze the running time of radix exchange, two kinds of input data suggest themselves. We can

- **i)** assume that $N = 2^m$ and that the keys to be sorted are simply the integers $0, 1, 2, \dots, 2^m - 1$ in random order; or
- **ii)** assume that $m = \infty$ (unlimited precision) and that the keys to be sorted are independent uniformly distributed real numbers in $[0\,.\,.\,1)$.

The analysis of case (i) is relatively easy, so it has been left as an exercise for the reader (see exercise 35). Case (ii) is comparatively difficult, so it has *also* been left as an exercise (see exercise 38). The following table shows crude approximations to the results of these analyses:
$$
\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}l}
\text{Quantity} & \text{Case (i)} & \text{Case (ii)} \\[4pt]
A & N & \alpha N \\[2pt]
B & \frac{1}{4}N \lg N & \frac{1}{4}N \lg N \\[2pt]
C & N \lg N & N \lg N \\[2pt]
G & \frac{1}{2}N & 0 \\[2pt]
K & 0 & \frac{1}{2}N \\[2pt]
L & 0 & \frac{1}{2}(\alpha - 1)N \\[2pt]
R & 0 & \frac{1}{2}(\alpha - 1)N \\[2pt]
S & \frac{1}{2}N & \frac{1}{2}N \\[2pt]
X & \frac{1}{2}N & \frac{1}{4}(\alpha + 1)N
\end{array}
\tag{30}
$$
Here $\alpha = 1/\ln 2 \approx 1.4427$. Notice that the average number of exchanges, bit inspections, and stack accesses is essentially the same for both kinds of data, even though case (ii) takes about $44$ percent more stages. Our MIX program takes approximately $14.4\, N \ln N$ units of time, on the average, to sort $N$ items in case (ii), and this could be cut to about $11.5\, N \ln N$ using the suggestion of exercise 34; the corresponding figure for Program Q is $11.7\, N \ln N$, which can be decreased to about $10.6\, N \ln N$ using Singleton's median-of-three suggestion.

Thus radix exchange sorting takes about as long as quicksort, on the average, when sorting uniformly distributed data; on some machines it is actually a little quicker than quicksort. Exercise 53 indicates to what extent the process slows down for a nonuniform distribution. It is important to note that our entire analysis is predicated on the assumption that keys are distinct; *radix exchange as defined above is not especially efficient when equal keys are present*, since it goes through several time-consuming stages trying to separate sets of identical


<!-- [Vol. 3 | Book Page 128 | PDF Page 139] -->

keys before $b$ becomes $> m$. One plausible way to remedy this defect is suggested in the answer to exercise 40.

Both radix exchange and quicksort are essentially based on the idea of partitioning. Records are exchanged until the file is split into two parts: a left-hand subfile, in which all keys are $\le K$, for some $K$, and a right-hand subfile in which all keys are $\ge K$. Quicksort chooses $K$ to be an actual key in the file, while radix exchange essentially chooses an artificial key $K$ based on binary representations. From a historical standpoint, radix exchange was discovered by P. Hildebrandt, H. Isbitz, H. Rising, and J. Schwartz [*JACM* **6** (1959), 156–163], about a year earlier than quicksort. Other partitioning schemes are also possible; for example, John McCarthy has suggested setting $K \approx \frac{1}{2}(u + v)$, if all keys are known to lie between $u$ and $v$. Yihsiao Wang has suggested that the mean of three key values such as (28) be used as the threshold for partitioning; he has proved that the number of comparisons required to sort uniformly distributed random data will then be asymptotic to $1.082\, N \lg N$.

Still another partitioning strategy has been proposed by M. H. van Emden [*CACM* **13** (1970), 563–567]: Instead of choosing $K$ in advance, we "learn" what a good $K$ might be, by keeping track of $K' = \max(K_l, \dots, K_i)$ and $K'' = \min(K_j, \dots, K_r)$ as partitioning proceeds. We may increase $i$ until encountering a key greater than $K'$, then decrease $j$ until encountering a key less than $K''$, then exchange and/or adjust $K'$ and $K''$. Empirical tests on this "interval-exchange sort" method indicate that it is slightly slower than quicksort; its running time appears to be so difficult to analyze that an adequate theoretical explanation will never be found, especially since the subfiles after partitioning are no longer in random order.

A generalization of radix exchange to radices higher than $2$ is discussed in Section 5.2.5.

**\*Asymptotic methods.** The analysis of exchange sorting algorithms leads to some particularly instructive mathematical problems that enable us to learn more about how to find the asymptotic behavior of functions. For example, we came across the function
$$
W_n = \frac{1}{n!} \sum_{0 \le r < s \le n} s!\, r^{n-s} \tag{31}
$$
in (9), during our analysis of the bubble sort; what is its asymptotic value?

We can proceed as in our study of the number of involutions, Eq. 5.1.4–(41); the reader will find it helpful to review the discussion at the end of Section 5.1.4 before reading further.

Inspection of (31) shows that the contribution for $s = n$ is larger than that for $s = n - 1$, etc.; this suggests replacing $s$ by $n - s$. In fact, we soon discover that it is most convenient to use the substitutions $t = n - s + 1$, $m = n + 1$, so that (31) becomes
$$
\frac{1}{m} W_{m-1} = \frac{1}{m!} \sum_{1 \le t < m} (m - t)! \sum_{0 \le r < m - t} r^{t-1}. \tag{32}
$$

<!-- [Vol. 3 | Book Page 129 | PDF Page 140] -->

The inner sum has a well-known asymptotic series obtained from Euler's summation formula, namely
$$
\begin{aligned}
\sum_{0 \le r < N} r^{t-1} &= \frac{N^t}{t} - \frac{1}{2}(N^{t-1} - \delta_{t1}) + \frac{B_2}{2!}(t - 1)(N^{t-2} - \delta_{t2}) + \cdots \\
&= \frac{1}{t} \sum_{j=0}^k \binom{t}{j} B_j (N^{t-j} - \delta_{tj}) + O(N^{t-k})
\end{aligned}
\tag{33}
$$
(see exercise 1.2.11.2–4); hence our problem reduces to studying sums of the form
$$
\frac{1}{m!} \sum_{1 \le t < m} (m - t)!\,(m - t)^t t^k, \qquad k \ge -1. \tag{34}
$$
As in Section 5.1.4 we can show that the value of this summand is negligible, $O(\exp(-n^\delta))$, whenever $t$ is greater than $m^{1/2+\epsilon}$; hence we may put $t = O(m^{1/2+\epsilon})$ and replace the factorials by Stirling's approximation:
$$
\begin{aligned}
&\frac{(m - t)!\,(m - t)^t}{m!} \\
&\qquad = \sqrt{1 - \frac{t}{m}} \exp\!\left(\frac{t}{12m^2} - \left(\frac{t^2}{2m} + \frac{t^3}{3m^2} + \frac{t^4}{4m^3} + \frac{t^5}{5m^4}\right) + O(m^{-2+6\epsilon})\right).
\end{aligned}
$$
We are therefore interested in the asymptotic value of
$$
r_k(m) = \sum_{1 \le t < m} e^{-t^2/2m} t^k, \qquad k \ge -1. \tag{35}
$$
The sum could also be extended to the full range $1 \le t < \infty$ without changing its asymptotic value, since the values for $t > m^{1/2+\epsilon}$ are negligible.

Let $g_k(x) = x^k e^{-x^2}$ and $f_k(x) = g_k(x/\sqrt{2m})$. When $k \ge 0$, Euler's summation formula tells us that
$$
\begin{aligned}
\sum_{0 \le t < m} f_k(t) &= \int_0^m f_k(x)\,dx + \sum_{j=1}^p \frac{B_j}{j!}\bigl(f_k^{(j-1)}(m) - f_k^{(j-1)}(0)\bigr) + R_p, \\
R_p &= \frac{(-1)^{p+1}}{p!} \int_0^m B_p(\{x\}) f_k^{(p)}(x)\,dx \\
&= \left(\frac{1}{\sqrt{2m}}\right)^p O\!\left(\int_0^\infty \bigl|g_k^{(p)}(y)\bigr|\,dy\right) = O(m^{-p/2});
\end{aligned}
\tag{36}
$$
hence we can get an asymptotic series for $r_k(m)$ whenever $k \ge 0$ by using essentially the same ideas we have used before. But when $k = -1$ the method breaks down, since $f_{-1}(0)$ is undefined; we can't merely sum from $1$ to $m$ either, because the remainders don't give smaller and smaller powers of $m$ when the lower limit is $1$. (This is the crux of the matter, and the reader should pause to appreciate the problem before proceeding further.)

<!-- [Vol. 3 | Book Page 130 | PDF Page 141] -->

To resolve the dilemma we can define $g_{-1}(x) = (e^{-x^2} - 1)/x$ and $f_{-1} = g_{-1}(x/\sqrt{2m})$; then $f_{-1}(0) = 0$, and $r_{-1}(m)$ can be obtained from $\sum_{0 \le t < m} f_{-1}(t)$ in a simple way. Equation (36) is now valid for $k = -1$, and the remaining integral is well known,
$$
\begin{aligned}
\frac{2}{\sqrt{2m}} \int_0^m f_{-1}(x)\,dx &= 2 \int_0^m \frac{e^{-x^2/2m} - 1}{x}\,dx = \int_0^{m/2} \frac{e^{-y} - 1}{y}\,dy \\
&= \int_0^1 \frac{e^{-y} - 1}{y}\,dy + \int_1^{m/2} \frac{e^{-y}}{y}\,dy - \ln \frac{m}{2} \\
&= -\gamma - \ln m + \ln 2 + O(e^{-m/2}),
\end{aligned}
$$
by exercise 43.

Now we have enough facts and formulas to grind out the answer,
$$
W_n = \frac{1}{2}m \ln m + \frac{1}{2}(\gamma + \ln 2)m - \frac{2}{3}\sqrt{2\pi m} + \frac{49}{36} + O(n^{-1/2}), \quad m = n + 1, \tag{37}
$$
as shown in exercise 44. This completes our analysis of the bubble sort.

For the analysis of radix exchange sorting, we need to know the asymptotic value of the finite sum
$$
U_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{1}{2^{k-1} - 1} \tag{38}
$$
as $n \to \infty$. This question turns out to be harder than any of the other asymptotic problems we have met so far; the elementary methods of power series expansions, Euler's summation formula, etc., turn out to be inadequate. The following derivation has been suggested by N. G. de Bruijn.

To get rid of the cancellation effects of the large factors $\binom{n}{k}(-1)^k$ in (38), we start by rewriting the sum as an infinite series
$$
U_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \sum_{j \ge 1} \left(\frac{1}{2^{k-1}}\right)^j = \sum_{j \ge 1} \bigl(2^j(1 - 2^{-j})^n - 2^j + n\bigr). \tag{39}
$$
If we set $x = n/2^j$, the summand is
$$
2^j(1 - 2^{-j})^n - 2^j + n = \frac{n}{x}\left(\left(1 - \frac{x}{n}\right)^n - 1 + x\right).
$$
When $x \le n^\epsilon$, we have
$$
\left(1 - \frac{x}{n}\right)^n = \exp\!\left(n \ln\left(1 - \frac{x}{n}\right)\right) = \exp\bigl(-x + x^2\, O(n^{-1})\bigr), \tag{40}
$$
and this suggests approximating (39) by
$$
T_n = \sum_{j \ge 1} \bigl(2^j e^{-n/2^j} - 2^j + n\bigr). \tag{41}
$$

<!-- [Vol. 3 | Book Page 131 | PDF Page 142] -->

To justify this approximation, we have $U_n - T_n = X_n + Y_n$, where
$$
\begin{aligned}
X_n &= \sum_{\substack{j \ge 1 \\ 2^j < n^{1-\epsilon}}} \bigl(2^j(1 - 2^{-j})^n - 2^j e^{-n/2^j}\bigr) && \text{[the terms for $x > n^\epsilon$]} \\
&= \sum_{\substack{j \ge 1 \\ 2^j < n^{1-\epsilon}}} O(n e^{-n/2^j}) && \text{[since $0 < 1 - 2^{-j} < e^{-2^{-j}}$]} \\
&= O(n \log n\, e^{-n^\epsilon}) && \text{[since there are $O(\log n)$ terms];}
\end{aligned}
$$
and
$$
\begin{aligned}
Y_n &= \sum_{\substack{j \ge 1 \\ 2^j \ge n^{1-\epsilon}}} \bigl(2^j(1 - 2^{-j})^n - 2^j e^{-n/2^j}\bigr) && \text{[the terms for $x \le n^\epsilon$]} \\
&= \sum_{\substack{j \ge 1 \\ 2^j \ge n^{1-\epsilon}}} \left(e^{-n/2^j} \frac{n}{2^j}\, O(1)\right) && \text{[by (40)].}
\end{aligned}
$$
Our discussion below will demonstrate that the latter sum is $O(1)$; consequently $U_n - T_n = O(1)$. (See exercise 47.)

So far we haven't applied any techniques that are really different from those we have used before. But the study of $T_n$ requires a new idea, based on simple principles of complex variable theory: If $x$ is any positive number, we have
$$
e^{-x} = \frac{1}{2\pi i} \int_{1/2-i\infty}^{1/2+i\infty} \Gamma(z) x^{-z}\,dz = \frac{1}{2\pi} \int_{-\infty}^\infty \Gamma\bigl(\tfrac{1}{2} + it\bigr) x^{-(1/2+it)}\,dt. \tag{42}
$$
To prove this identity, consider the path of integration shown in Fig. 20(a), where $N$, $N'$, and $M$ are large. The value of the integral along this contour is the sum of the residues inside, namely
$$
\sum_{0 \le k < M} x^{-(-k)} \lim_{z \to -k} (z + k)\Gamma(z) = \sum_{0 \le k < M} x^k \frac{(-1)^k}{k!}.
$$
The integral on the top line is $O\bigl(\int_{-\infty}^{1/2} |\Gamma(t + iN)|\, x^{-t}\,dt\bigr)$, and we have the well-known bound
$$
\Gamma(t + iN) = O\bigl(|t + iN|^{t-1/2} e^{-t - \pi N/2}\bigr) \qquad \text{as } N \to \infty.
$$
[For properties of the gamma function see, for example, Erdélyi, Magnus, Oberhettinger, and Tricomi, *Higher Transcendental Functions* **1** (New York: McGraw–Hill, 1953), Chapter 1.] Therefore the top line integral is quite negligible, $O\bigl(e^{-\pi N/2} \int_{-\infty}^{1/2} (N/xe)^t\,dt\bigr)$. The bottom line integral has a similar innocuous behavior. For the integral along the left line we use the fact that
$$
\begin{aligned}
\Gamma\bigl(\tfrac{1}{2} + it - M\bigr) &= \Gamma\bigl(\tfrac{1}{2} + it\bigr) \big/ \bigl(-M + \tfrac{1}{2} + it\bigr) \dots \bigl(-1 + \tfrac{1}{2} + it\bigr) \\
&= \Gamma\bigl(\tfrac{1}{2} + it\bigr)\, O\bigl(1/(M - 1)!\bigr);
\end{aligned}
$$

<!-- [Vol. 3 | Book Page 132 | PDF Page 143] -->

![Fig. 20. Contours of integration for gamma-function identities.](../../assets/vol3/fig_5_2_2_20.png)

**Fig. 20.** Contours of integration for gamma-function identities.

hence the left-hand integral is $O\bigl(x^{M-1/2}/(M - 1)!\bigr) \int_{-\infty}^\infty \bigl|\Gamma\bigl(\tfrac{1}{2} + it\bigr)\bigr|\,dt$. Therefore as $M, N, N' \to \infty$, only the right-hand integral survives, and this proves (42). In fact, (42) remains valid if we replace $\frac{1}{2}$ by any positive number.

The same argument can be used to derive many other useful relations involving the gamma function. We can replace $x^{-z}$ by other functions of $z$; or we can replace the constant $\frac{1}{2}$ by other quantities. For example,
$$
\frac{1}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \Gamma(z) x^{-z}\,dz = e^{-x} - 1 + x, \tag{43}
$$
and this is the critical quantity in our formula (41) for $T_n$:
$$
T_n = n \sum_{j \ge 1} \frac{1}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \Gamma(z)(n/2^j)^{-1-z}\,dz. \tag{44}
$$
The sum may be placed inside the integrals, since its convergence is absolutely well-behaved; we have
$$
\sum_{j \ge 1} (n/2^j)^w = n^w \sum_{j \ge 1} (1/2^w)^j = n^w / (2^w - 1), \qquad \text{when } \Re(w) > 0,
$$
because $|2^w| = 2^{\Re(w)} > 1$. Therefore
$$
T_n = \frac{n}{2\pi i} \int_{-3/2-i\infty}^{-3/2+i\infty} \frac{\Gamma(z) n^{-1-z}}{2^{-1-z} - 1}\,dz, \tag{45}
$$
and it remains to evaluate the latter integral.

This time we integrate along a path that extends far to the *right*, as in Fig. 20(b). The top line integral is $O\bigl(n^{1/2} e^{-\pi N/2} \int_{-3/2}^M |M + iN|^t\,dt\bigr)$, if $2^{iN} \ne 1$, and the bottom line integral is equally negligible, when $N$ and $N'$ are much larger than $M$. The right-hand line integral is $O\bigl(n^{-1-M} \int_{-\infty}^\infty |\Gamma(M + it)|\,dt\bigr)$. Fixing $M$ and letting $N, N' \to \infty$ shows that $-T_n/n$ is $O(n^{-1-M})$ plus the sum of the residues in the region $-3/2 < \Re(z) < M$. The factor $\Gamma(z)$ has simple poles at $z = -1$ and $z = 0$, while $n^{-1-z}$ has no poles, and $1/(2^{-1-z} - 1)$ has simple poles when $z = -1 + 2\pi i k / \ln 2$.

<!-- [Vol. 3 | Book Page 133 | PDF Page 144] -->

The double pole at $z = -1$ is the hardest to handle. We can use the well-known relation
$$
\Gamma(z + 1) = \exp\bigl(-\gamma z + \zeta(2)z^2/2 - \zeta(3)z^3/3 + \zeta(4)z^4/4 - \cdots\bigr),
$$
where $\zeta(s) = 1^{-s} + 2^{-s} + 3^{-s} + \cdots = H_\infty^{(s)}$, to deduce the following expansions when $w = z + 1$ is small:
$$
\begin{aligned}
\Gamma(z) = \frac{\Gamma(w + 1)}{w(w - 1)} &= -w^{-1} + (\gamma - 1) + O(w), \\
n^{-1-z} &= 1 - w \ln n + O(w^2), \\
1/(2^{-1-z} - 1) &= -w^{-1}/\ln 2 - \tfrac{1}{2} + O(w).
\end{aligned}
$$
The residue at $z = -1$ is the coefficient of $w^{-1}$ in the product of these three formulas, namely $\frac{1}{2} - (\ln n + \gamma - 1)/\ln 2$. Adding the other residues gives the formula
$$
\frac{T_n}{n} = \frac{\ln n + \gamma - 1}{\ln 2} - \frac{1}{2} + \delta(n) + \frac{2}{n} + O(n^{-M}), \tag{46}
$$
for arbitrarily large $M$, where $\delta(n)$ is a rather strange function,
$$
\delta(n) = \frac{2}{\ln 2} \sum_{k \ge 1} \Re\bigl(\Gamma(-1 - 2\pi i k / \ln 2) \exp(2\pi i k \lg n)\bigr). \tag{47}
$$
Notice that $\delta(n) = \delta(2n)$. The average value of $\delta(n)$ is zero, since the average value of each term is zero. (We may assume that $(\lg n) \bmod 1$ is uniformly distributed, in view of the results about floating point numbers in Section 4.2.4.) Furthermore, since $|\Gamma(-1 + it)| = \bigl|\pi/\bigl(t(1 + t^2)\sinh \pi t\bigr)\bigr|^{1/2}$, it is not difficult to show that
$$
\bigl|\delta(n)\bigr| < 0.000000173; \tag{48}
$$
thus we may safely ignore $\delta(n)$ for practical purposes. For theoretical purposes, however, we can't obtain a valid asymptotic expansion of $U_n$ without it; that is why $U_n$ is a comparatively difficult function to analyze.

From the definition of $T_n$ in (41) we can see immediately that
$$
\frac{T_{2n}}{2n} = \frac{T_n}{n} + 1 - \frac{1}{n} + \frac{e^{-n}}{n}. \tag{49}
$$
Therefore the error term $O(n^{-M})$ in (46) is essential; it cannot be replaced by zero. However, exercise 54 presents another approach to the analysis, which avoids such error terms by deriving a rather peculiar convergent series.

In summary, we have deduced the behavior of the difficult sum (38):
$$
U_n = n \lg n + n\left(\frac{\gamma - 1}{\ln 2} - \frac{1}{2} + \delta(n)\right) + O(1). \tag{50}
$$
The gamma-function method we have used to obtain this result is a special case of the general technique of *Mellin transforms*, which are extremely useful in the study of radix-oriented recurrence relations. Other examples of this approach

<!-- [Vol. 3 | Book Page 134 | PDF Page 145] -->

can be found in exercises 51–53 and in Section 6.3. An excellent introduction to Mellin transforms and their applications to algorithmic analysis has been presented by P. Flajolet, X. Gourdon, and P. Dumas in *Theoretical Computer Science* **144** (1995), 3–58.

### EXERCISES

- **1.** $[M20]$ Let $a_1 \dots a_n$ be a permutation of $\{1, \dots, n\}$, and let $i$ and $j$ be indices such that $i < j$ and $a_i > a_j$. Let $a'_1 \dots a'_n$ be the permutation obtained from $a_1 \dots a_n$ by interchanging $a_i$ and $a_j$. Can $a'_1 \dots a'_n$ have more inversions than $a_1 \dots a_n$?
- ► **2.** $[M25]$ (a) What is the minimum number of exchanges that will sort the permutation $3\ 7\ 6\ 9\ 8\ 1\ 4\ 5\ 2$? (b) In general, given any permutation $\pi = a_1 \dots a_n$ of $\{1, \dots, n\}$, let $\text{xch}(\pi)$ be the minimum number of exchanges that will sort $\pi$ into increasing order. Express $\text{xch}(\pi)$ in terms of "simpler" characteristics of $\pi$. (See exercise 5.1.4–41 for another way to measure the disorder of a permutation.)
- **3.** $[10]$ Is the bubble sort Algorithm B a stable sorting algorithm?
- **4.** $[M23]$ If $t = 1$ in step B4, we could actually terminate Algorithm B immediately, because the subsequent step B2 will do nothing useful. What is the probability that $t = 1$ will occur in step B4 when sorting a random permutation?
- **5.** $[M25]$ Let $b_1\, b_2 \dots b_n$ be the inversion table for the permutation $a_1\, a_2 \dots a_n$. Show that the value of $\text{BOUND}$ after $r$ passes of the bubble sort is $\max\,\{b_i + i \mid b_i \ge r\} - r$, for $0 \le r \le \max\,(b_1, \dots, b_n)$.
- **6.** $[M22]$ Let $a_1 \dots a_n$ be a permutation of $\{1, \dots, n\}$ and let $a'_1 \dots a'_n$ be its inverse. Show that the number of passes to bubble-sort $a_1 \dots a_n$ is $1 + \max\,(a'_1 - 1, a'_2 - 2, \dots, a'_n - n)$.
- **7.** $[M28]$ Calculate the standard deviation of the number of passes for the bubble sort, and express it in terms of $n$ and the function $P(n)$. [See Eqs. (6) and (7).]
- **8.** $[M24]$ Derive Eq. (8).
- **9.** $[M48]$ Analyze the number of passes and the number of comparisons in the cocktail-shaker sorting algorithm. *Note:* See exercise 5.4.8–9 for partial information.
- **10.** $[M26]$ Let $a_1\, a_2 \dots a_n$ be a $2$-ordered permutation of $\{1, 2, \dots, n\}$.
  - **a)** What are the coordinates of the endpoints of the $a_i$th step of the corresponding lattice path? (See Fig. 11 on page 87.)
  - **b)** Prove that the comparison/exchange of $a_1 : a_2$, $a_3 : a_4$, $\dots$ corresponds to folding the path about the diagonal, as in Fig. 18(b).
  - **c)** Prove that the comparison/exchange of $a_2 : a_{2+d}$, $a_4 : a_{4+d}$, $\dots$ corresponds to folding the path about a line $m$ units below the diagonal, as in Figs. 18(c), (d), and (e), when $d = 2m - 1$.
- ► **11.** $[M25]$ What permutation of $\{1, 2, \dots, 16\}$ maximizes the number of exchanges done by Batcher's algorithm?
- **12.** $[24]$ Write a MIX program for Algorithm M, assuming that MIX is a binary computer with the operations `AND`, `SRB`. How much time does your program take to sort the sixteen records in Table 1?
- **13.** $[10]$ Is Batcher's method a stable sorting algorithm?

<!-- [Vol. 3 | Book Page 135 | PDF Page 146] -->

- **14.** $[M21]$ Let $c(N)$ be the number of key comparisons used to sort $N$ elements by Batcher's method; this is the number of times step M4 is performed.
  - **a)** Show that $c(2^t) = 2c(2^{t-1}) + (t - 1)2^{t-1} + 1$, for $t \ge 1$.
  - **b)** Find a simple expression for $c(2^t)$ as a function of $t$. *Hint:* Consider the sequence $x_t = c(2^t)/2^t$.
- **15.** $[M38]$ The object of this exercise is to analyze the function $c(N)$ of exercise 14, and to find a formula for $c(N)$ when $N = 2^{e_1} + 2^{e_2} + \cdots + 2^{e_r}$, $e_1 > e_2 > \cdots > e_r \ge 0$.
  - **a)** Let $a(N) = c(N + 1) - c(N)$. Prove that $a(2n) = a(n) + \lfloor \lg(2n) \rfloor$, and $a(2n + 1) = a(n) + 1$; hence
$$
a(N) = \binom{e_1 + 1}{2} - r(e_1 - 1) + (e_1 + e_2 + \cdots + e_r).
$$
  - **b)** Let $x(n) = a(n) - a(\lfloor n/2 \rfloor)$, so that $a(n) = x(n) + x(\lfloor n/2 \rfloor) + x(\lfloor n/4 \rfloor) + \cdots$. Let $y(n) = x(1) + x(2) + \cdots + x(n)$; and let $z(2n) = y(2n) - a(n)$, $z(2n + 1) = y(2n + 1)$. Prove that $c(N + 1) = z(N) + 2z(\lfloor N/2 \rfloor) + 4z(\lfloor N/4 \rfloor) + \cdots$.
  - **c)** Prove that $y(N) = N + (\lfloor N/2 \rfloor + 1)(e_1 - 1) - 2^{e_1} + 2$.
  - **d)** Now put everything together and find a formula for $c(N)$ in terms of the exponents $e_j$, holding $r$ fixed.
- **16.** $[HM42]$ Find the asymptotic value of the *average* number of exchanges occurring when Batcher's method is applied to a random permutation of $N$ distinct elements, assuming that $N$ is a power of two.
- ► **17.** $[20]$ Where in Algorithm Q do we use the fact that $K_0$ and $K_{N+1}$ have the values postulated in (13)?
- ► **18.** $[20]$ Explain how the computation proceeds in Algorithm Q when all of the input keys are equal. What would happen if the "$<$" signs in steps Q3 and Q4 were changed to "$\le$" instead?
- **19.** $[15]$ Would Algorithm Q still work properly if a queue (first-in-first-out) were used instead of a stack (last-in-first-out)?
- **20.** $[M20]$ What is the largest possible number of elements that will ever be on the stack at once in Algorithm Q, as a function of $M$ and $N$?
- **21.** $[20]$ Explain why the first partitioning phase of Algorithm Q takes the number of comparisons and exchanges specified in (17), when the keys are distinct.
- **22.** $[M25]$ Let $p_{kN}$ be the probability that the quantity $A$ in (16) will equal $k$, when Algorithm Q is applied to a random permutation of $\{1, 2, \dots, N\}$, and let $A_N(z) = \sum_k p_{kN} z^k$ be the corresponding generating function. Prove that $A_N(z) = 1$ for $N \le M$, and $A_N(z) = z\bigl(\sum_{1 \le s \le N} A_{s-1}(z) A_{N-s}(z)\bigr)/N$ for $N > M$. Find similar recurrence relations defining the other probability distributions $B_N(z)$, $C_N(z)$, $D_N(z)$, $E_N(z)$, $S_N(z)$.
- **23.** $[M23]$ Let $A_N$, $B_N$, $D_N$, $E_N$, $S_N$ be the average values of the corresponding quantities in (16), when sorting a random permutation of $\{1, 2, \dots, N\}$. Find recurrence relations for these quantities, analogous to (18); and solve these recurrences to obtain (25).
- **24.** $[M21]$ Algorithm Q obviously does a few more comparisons than it needs to, since we can have $i = j$ in step Q3 and even $i > j$ in step Q4. How many comparisons $C_N$ would be done on the average if we avoided all comparisons when $i \ge j$?

<!-- [Vol. 3 | Book Page 136 | PDF Page 147] -->

- **25.** $[M20]$ When the input keys are the numbers $1\ 2 \dots N$ in order, what are the exact values of the quantities $A$, $B$, $C$, $D$, $E$, and $S$ in the timing of Program Q? (Assume that $N > M$.)
- ► **26.** $[M24]$ Construct an input file that makes Program Q go even more slowly than it does in exercise 25. (Try to find a really bad case.)
- **27.** $[M28]$ (R. Sedgewick.) Consider the *best* case of Algorithm Q: Find a permutation of $\{1, 2, \dots, 23\}$ that takes the least time to be sorted when $N = 23$ and $M = 3$.
- **28.** $[M26]$ Find the recurrence relation analogous to (20) that is satisfied by the average number of comparisons in Singleton's modification of Algorithm Q (choosing $s$ as the median of $\{K_1, K_{\lfloor(N+1)/2\rfloor}, K_N\}$ instead of $s = K_1$).
- **29.** $[HM40]$ Continuing exercise 28, find the asymptotic value of the number of comparisons in Singleton's "median of three" method.
- ► **30.** $[25]$ (P. Shackleton.) When *multiword keys* are being sorted, many sorting methods become progressively slower as the file gets closer to its final order, since equal and nearly-equal keys require an inspection of several words to determine the proper lexicographic order. (See exercise 5–5.) Files that arise in practice often involve such keys, so this phenomenon can have a significant impact on the sorting time.

  Explain how Algorithm Q can be extended to avoid this difficulty; within a subfile in which the leading $k$ words are known to have constant values for all keys, only the $(k + 1)$st words of the keys should be inspected.
- ► **31.** $[20]$ (C. A. R. Hoare.) Suppose that, instead of sorting an entire file, we only want to determine the $m$th smallest of a given set of $n$ elements. Show that quicksort can be adapted to this purpose, avoiding many of the computations required to do a complete sort.
- **32.** $[M40]$ Find a simple closed form expression for $C_{nm}$, the average number of key comparisons required to select the $m$th smallest of $n$ elements by the "quickfind" method of exercise 31. (For simplicity, let $M = 1$; that is, don't assume the use of a special technique for short subfiles.) What is the asymptotic behavior of $C_{(2m-1)m}$, the average number of comparisons needed to find the median of $2m - 1$ elements by Hoare's method?
- ► **33.** $[15]$ Design an algorithm that rearranges all the numbers in a given table so that all *negative* values precede all nonnegative ones. (The items need not be sorted completely, just separated between negative and nonnegative.) Your algorithm should use the minimum possible number of exchanges.
- **34.** $[20]$ How can the bit-inspection loops of radix exchange (in steps R3 through R6) be speeded up?
- **35.** $[M23]$ Analyze the values of the frequencies $A$, $B$, $C$, $G$, $K$, $L$, $R$, $S$, and $X$ that arise in radix exchange sorting using "case (i) input."
- **36.** $[M27]$ Given a sequence of numbers $\langle a_n \rangle = a_0, a_1, a_2, \dots$, define its *binomial transform* $\langle \hat{a}_n \rangle = \hat{a}_0, \hat{a}_1, \hat{a}_2, \dots$ by the rule
$$
\hat{a}_n = \sum_k \binom{n}{k} (-1)^k a_k.
$$
  - **a)** Prove that $\langle \hat{\hat{a}}_n \rangle = \langle a_n \rangle$.
  - **b)** Find the binomial transforms of the sequences $\langle 1 \rangle$; $\langle n \rangle$; $\bigl\langle \binom{n}{m} \bigr\rangle$, for fixed $m$; $\langle a^n \rangle$, for fixed $a$; $\bigl\langle \binom{n}{m} a^n \bigr\rangle$, for fixed $a$ and $m$.

<!-- [Vol. 3 | Book Page 137 | PDF Page 148] -->

  - **c)** Suppose that a sequence $\langle x_n \rangle$ satisfies the relation
$$
x_n = a_n + 2^{1-n} \sum_{k \ge 2} \binom{n}{k} x_k, \qquad \text{for } n \ge 2; \qquad x_0 = x_1 = a_0 = a_1 = 0.
$$
    Prove that the solution to this recurrence is
$$
x_n = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{2^{k-1} \hat{a}_k}{2^{k-1} - 1} = a_n + \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{\hat{a}_k}{2^{k-1} - 1}.
$$
- **37.** $[M28]$ Determine all sequences $\langle a_n \rangle$ such that $\langle \hat{a}_n \rangle = \langle a_n \rangle$, in the sense of exercise 36.
- ► **38.** $[M30]$ Find $A_N$, $B_N$, $C_N$, $G_N$, $K_N$, $L_N$, $R_N$, and $X_N$, the average values of the quantities in (29), when radix exchange is applied to "case (ii) input." Express your answers in terms of $N$ and the quantities
$$
U_n = \sum_{k \ge 2} \binom{n}{k} \frac{(-1)^k}{2^{k-1} - 1} \qquad V_n = \sum_{k \ge 2} \binom{n}{k} \frac{(-1)^k k}{2^{k-1} - 1} = n(U_n - U_{n-1}).
$$
  [*Hint:* See exercise 36.]
- **39.** $[20]$ The results shown in (30) indicate that radix exchange sorting involves about $1.44N$ partitioning stages when it is applied to random input. Prove that quicksort will never require more than $N$ stages; and explain why radix exchange often does.
- **40.** $[21]$ Explain how to modify Algorithm R so that it works with reasonable efficiency when sorting files containing numerous equal keys.
- ► **41.** $[30]$ Devise a good way to exchange records $R_l \dots R_r$ so that they are partitioned into three blocks, with (i) $K_k < K$ for $l \le k < i$; (ii) $K_k = K$ for $i \le k \le j$; (iii) $K_k > K$ for $j < k \le r$. Schematically, the final arrangement should be
$$
\begin{array}{l@{}c@{}l@{}c@{}l@{}c@{}r}
\hline
\multicolumn{2}{|c}{\quad < K \quad} & \multicolumn{2}{|c|}{\quad = K \quad} & \multicolumn{2}{c|}{\quad > K \quad} \\
\hline
l & \phantom{\quad < K \quad} & i & \phantom{\quad = K \quad} & j & \phantom{\quad > K \quad} & r
\end{array}.
$$
- **42.** $[HM32]$ For any real number $c > 0$, prove that the probability is less than $e^{-c}$ that Algorithm Q will make more than $(c + 1)(N + 1)H_N$ comparisons when sorting random data. (This upper bound is especially interesting when $c$ is, say, $N^\epsilon$.)
- **43.** $[HM21]$ Prove that $\int_0^1 y^{-1}(e^{-y} - 1)\,dy + \int_1^\infty y^{-1} e^{-y}\,dy = -\gamma$. [*Hint:* Consider $\lim_{a \to 0^+} y^{a-1}$.]
- **44.** $[HM24]$ Derive (37) as suggested in the text.
- **45.** $[HM20]$ Explain why (43) is true, when $x > 0$.
- **46.** $[HM20]$ What is the value of $(1/2\pi i) \int_{a-i\infty}^{a+i\infty} \Gamma(z) n^{s-z}\,dz / (2^{s-z} - 1)$, given that $s$ is a positive integer and $0 < a < s$?
- **47.** $[HM21]$ Prove that $\sum_{j \ge 1} (n/2^j) e^{-n/2^j}$ is a bounded function of $n$.
- **48.** $[HM24]$ Find the asymptotic value of the quantity $V_n$ defined in exercise 38, using a method analogous to the text's study of $U_n$, obtaining terms up to $O(1)$.
- **49.** $[HM24]$ Extend the asymptotic formula (47) for $U_n$ to $O(n^{-1})$.
- **50.** $[HM24]$ Find the asymptotic value of the function
$$
U_{mn} = \sum_{k \ge 2} \binom{n}{k} (-1)^k \frac{1}{m^{k-1} - 1},
$$

<!-- [Vol. 3 | Book Page 138 | PDF Page 149] -->

  when $m$ is any fixed number greater than $1$. (When $m$ is an integer greater than $2$, this quantity arises in the study of generalizations of radix exchange, as well as the trie memory search algorithms of Section 6.3.)
- ► **51.** $[HM28]$ Show that the gamma-function approach to asymptotic problems can be used instead of Euler's summation formula to derive the asymptotic expansion of the quantity $r_k(m)$ in (35). (This gives us a uniform method for studying $r_k(m)$ for all $k$, without relying on tricks such as the text's introduction of $g_{-1}(x) = (e^{-x^2} - 1)/x$.)
- **52.** $[HM35]$ (N. G. de Bruijn.) What is the asymptotic behavior of the sum
$$
S_n = \sum_{t \ge 1} \binom{2n}{n + t} d(t),
$$
  where $d(t)$ is the number of divisors of $t$? (Thus, $d(1) = 1$, $d(2) = d(3) = 2$, $d(4) = 3$, $d(5) = 2$, etc. This question arises in connection with the analysis of a tree traversal algorithm, exercise 2.3.1–11.) Find the value of $S_n / \binom{2n}{n}$ to terms of $O(n^{-1})$.
- **53.** $[HM42]$ Analyze the average number of bit inspections and exchanges done by radix exchange when the input data consists of infinite-precision binary numbers in $[0\,.\,.\,1)$, each of whose bits is independently equal to $1$ with probability $p$. (Only the case $p = \frac{1}{2}$ is discussed in the text; the methods we have used can be generalized to arbitrary $p$.) Consider in particular the case $p = 1/\phi = .61803\ldots\,$.
- **54.** $[HM24]$ (S. O. Rice.) Show that $U_n$ can be written
$$
U_n = (-1)^n \frac{n!}{2\pi i} \oint_C \frac{dz}{z(z - 1)\dots(z - n)} \frac{1}{2^{z-1} - 1},
$$
  where $C$ is a skinny closed curve encircling the points $2, 3, \dots, n$. Changing $C$ to an arbitrarily large circle centered at the origin, derive the convergent series
$$
U_n = \frac{(H_{n-1} - 1)n}{\ln 2} - \frac{n}{2} + 2 + \frac{2}{\ln 2} \sum_{m \ge 1} \Re\bigl(B(n + 1, -1 + ibm)\bigr),
$$
  where $b = 2\pi/\ln 2$, and $B(n + 1, -1 + ibm) = \Gamma(n + 1)\Gamma(-1 + ibm)/\Gamma(n + ibm) = n! \big/ \prod_{k=0}^n (k - 1 + ibm)$.
- ► **55.** $[22]$ Show how to modify Program Q so that the partitioning element is the median of the three keys (28).
- **56.** $[M43]$ Analyze the average behavior of the quantities that occur in the running time of Algorithm Q when the program has been modified to take the median of three elements as in exercise 55. (See exercise 29.)
