<!-- [Vol. 4A | Book Page 319 | PDF Page 336] -->
<a id="page-319"></a>

### 7.2.1.2. Generating all permutations

After $n$-tuples, the next most important item on nearly everybody's wish list for combinatorial generation is the task of visiting all *permutations* of some given set or multiset. Many different ways have been devised to solve this problem. In fact, almost as many different algorithms have been published for unsorting as for sorting! We will study the most important permutation generators in this section, beginning with a classical method that is both simple and flexible:

**Algorithm L** (*Lexicographic permutation generation*). Given a sequence of $n$ elements $a_1 a_2 \dots a_n$, initially sorted so that
$$a_1 \le a_2 \le \cdots \le a_n, \tag{1}$$
this algorithm generates all permutations of $\{a_1, a_2, \dots, a_n\}$, visiting them in lexicographic order. (For example, the permutations of $\{1, 2, 2, 3\}$ are
$$1223,\; 1232,\; 1322,\; 2123,\; 2132,\; 2213,\; 2231,\; 2312,\; 2321,\; 3122,\; 3212,\; 3221,$$
ordered lexicographically.) An auxiliary element $a_0$ is assumed to be present for convenience; $a_0$ must be strictly less than the largest element $a_n$.

- **L1.** [Visit.] Visit the permutation $a_1 a_2 \dots a_n$.
- **L2.** [Find $j$.] Set $j \leftarrow n - 1$. If $a_j \ge a_{j+1}$, decrease $j$ by $1$ repeatedly until $a_j < a_{j+1}$. Terminate the algorithm if $j = 0$. (At this point $j$ is the smallest subscript such that we've already visited all permutations beginning with $a_1 \dots a_j$. So the lexicographically next permutation will make $a_j$ larger.)
- **L3.** [Increase $a_j$.] Set $l \leftarrow n$. If $a_j \ge a_l$, decrease $l$ by $1$ repeatedly until $a_j < a_l$. Then interchange $a_j \leftrightarrow a_l$. (Since $a_{j+1} \ge \cdots \ge a_n$, element $a_l$ is the smallest element greater than $a_j$ that can legitimately follow $a_1 \dots a_{j-1}$ in a permutation. Before the interchange we had $a_{j+1} \ge \cdots \ge a_{l-1} \ge a_l > a_j \ge a_{l+1} \ge \cdots \ge a_n$; after the interchange, we have $a_{j+1} \ge \cdots \ge a_{l-1} \ge a_j > a_l \ge a_{l+1} \ge \cdots \ge a_n$.)
- **L4.** [Reverse $a_{j+1} \dots a_n$.] Set $k \leftarrow j + 1$ and $l \leftarrow n$. Then, while $k < l$, interchange $a_k \leftrightarrow a_l$ and set $k \leftarrow k + 1$, $l \leftarrow l - 1$. Return to L1. $\blacksquare$

This algorithm goes back to Nārāyaṇa Paṇḍita in 14th-century India (see Section 7.2.1.7); it also appeared in C. F. Hindenburg's preface to *Specimen Analyticum de Lineis Curvis Secundi Ordinis* by C. F. Rudiger (Leipzig: 1784), xlvi–xlvii, and it has been frequently rediscovered ever since. The parenthetical remarks in steps L2 and L3 explain why it works.

<!-- [Vol. 4A | Book Page 320 | PDF Page 337] -->
<a id="page-320"></a>

> *Tin tan din dan bim bam bom bo—*  
> *tan tin din dan bam bim bo bom—*  
> *tin tan dan din bim bam bom bo—*  
> *tan tin dan din bam bim bo bom—*  
> *tan dan tin bam din bo bim bom—*  
> $\dots$ *Tin tan din dan bim bam bom bo.*  
> — DOROTHY L. SAYERS, *The Nine Tailors* (1934)

> *A permutation on the ten decimal digits is simply a 10 digit decimal number*  
> *in which all digits are distinct. Hence all we need to do is to produce*  
> *all 10 digit numbers and select only those whose digits are distinct.*  
> *Isn't it wonderful how high speed computing saves us from*  
> *the drudgery of thinking! We simply program $k + 1 \to k$*  
> *and examine the digits of $k$ for undesirable equalities.*  
> *This gives us the permutations in dictionary order too!*  
> *On second sober thought $\dots$ we do need to think of something else.*  
> — D. H. LEHMER (1957)

In general, the lexicographic successor of any combinatorial pattern $a_1 \dots a_n$ is obtainable by a three-step procedure:

1. Find the largest $j$ such that $a_j$ can be increased.
2. Increase $a_j$ by the smallest feasible amount.
3. Find the lexicographically least way to extend the new $a_1 \dots a_j$ to a complete pattern.

Algorithm L follows this general procedure in the case of permutation generation, just as Algorithm 7.2.1.1M followed it in the case of $n$-tuple generation; we will see numerous further instances later, as we consider other kinds of combinatorial patterns. Notice that we have $a_{j+1} \ge \cdots \ge a_n$ at the beginning of step L4. Therefore the first permutation beginning with the current prefix $a_1 \dots a_j$ is $a_1 \dots a_j a_n \dots a_{j+1}$, and step L4 produces it by doing $\lfloor (n - j)/2 \rfloor$ interchanges.

In practice, step L2 finds $j = n - 1$ half of the time when the elements are distinct, because exactly $n!/2$ of the $n!$ permutations have $a_{n-1} < a_n$. Therefore Algorithm L can be speeded up by recognizing this special case, without making it significantly more complicated. (See exercise 1.) Similarly, the probability that $j \le n - t$ is only $1/t!$ when the $a$'s are distinct; hence the loops in steps L2–L4 usually go very fast. Exercise 6 analyzes the running time in general, showing that Algorithm L is reasonably efficient even when equal elements are present, unless some values appear much more often than others do in the multiset $\{a_1, a_2, \dots, a_n\}$.

#### Adjacent interchanges

We saw in Section 7.2.1.1 that Gray codes are advantageous for generating $n$-tuples, and similar considerations apply when we want to generate permutations. The simplest possible change to a permutation is to interchange adjacent elements, and we know from Chapter 5 that any permutation can be sorted into order if we make a suitable sequence of such interchanges. (For example, Algorithm 5.2.2B works in this way.) Hence we can

<!-- [Vol. 4A | Book Page 321 | PDF Page 338] -->
<a id="page-321"></a>

go backward and obtain any desired permutation, by starting with all elements in order and then exchanging appropriate pairs of adjacent elements.

A natural question now arises: Is it possible to run through *all* permutations of a given multiset in such a way that only two adjacent elements change places at every step? If so, the overall program that is examining all permutations will often be simpler and faster, because it will only need to calculate the effect of an exchange instead of to reprocess an entirely new array $a_1 \dots a_n$ each time.

Alas, when the multiset has repeated elements, we can't always find such a Gray-like sequence. For example, the six permutations of $\{1, 1, 2, 2\}$ are connected to each other in the following way by adjacent interchanges:
$$1122 \;\frac{\quad}{\quad}\; 1212 \begin{array}{c} \diagup \\ \diagdown \end{array} \begin{matrix} 2112 \\[4pt] 1221 \end{matrix} \begin{array}{c} \diagdown \\ \diagup \end{array} 2121 \;\frac{\quad}{\quad}\; 2211; \tag{2}$$
this graph has no Hamiltonian path.

But most applications deal with permutations of *distinct* elements, and for this case there is good news: A simple algorithm makes it possible to generate all $n!$ permutations by making just $n! - 1$ adjacent interchanges. Furthermore, another such interchange returns to the starting point, so we have a Hamiltonian cycle analogous to Gray binary code.

The idea is to take such a sequence for $\{1, \dots, n - 1\}$ and to insert the number $n$ into each permutation in all ways. For example, if $n = 4$ the sequence $(123, 132, 312, 321, 231, 213)$ leads to the columns of the array
$$\begin{matrix}
1234 & 1324 & 3124 & 3214 & 2314 & 2134 \\
1243 & 1342 & 3142 & 3241 & 2341 & 2143 \\
1423 & 1432 & 3412 & 3421 & 2431 & 2413 \\
4123 & 4132 & 4312 & 4321 & 4231 & 4213
\end{matrix}\tag{3}$$
when $4$ is inserted in all four possible positions. Now we obtain the desired sequence by reading downwards in the first column, upwards in the second, downwards in the third, $\dots$, upwards in the last: $(1234, 1243, 1423, 4123, 4132, 1432, 1342, 1324, 3124, 3142, \dots, 2143, 2134)$.

In Section 5.1.1 we studied the inversions of a permutation, namely the pairs of elements (not necessarily adjacent) that are out of order. Every interchange of adjacent elements changes the total number of inversions by $\pm 1$. In fact, when we consider the so-called inversion table $c_1 \dots c_n$ of exercise 5.1.1–7, where $c_j$ is the number of elements lying to the right of $j$ that are less than $j$, we find that the permutations in (3) have the following inversion tables:
$$\begin{matrix}
0000 & 0010 & 0020 & 0120 & 0110 & 0100 \\
0001 & 0011 & 0021 & 0121 & 0111 & 0101 \\
0002 & 0012 & 0022 & 0122 & 0112 & 0102 \\
0003 & 0013 & 0023 & 0123 & 0113 & 0103
\end{matrix}\tag{4}$$
And if we read these columns alternately down and up as before, we obtain precisely the reflected Gray code for mixed radices $(1, 2, 3, 4)$, as in Eqs. (46)–(51)

<!-- [Vol. 4A | Book Page 322 | PDF Page 339] -->
<a id="page-322"></a>

of Section 7.2.1.1. The same property holds for all $n$, as noticed by E. W. Dijkstra [*Acta Informatica* **6** (1976), 357–359], and it leads us to the following formulation:

**Algorithm P** (*Plain changes*). Given a sequence $a_1 a_2 \dots a_n$ of $n$ distinct elements, this algorithm generates all of their permutations by repeatedly interchanging adjacent pairs. It uses an auxiliary array $c_1 c_2 \dots c_n$, which represents inversions as described above, running through all sequences of integers such that
$$0 \le c_j < j \qquad \text{for } 1 \le j \le n. \tag{5}$$
Another array $o_1 o_2 \dots o_n$ governs the directions by which the entries $c_j$ change.

- **P1.** [Initialize.] Set $c_j \leftarrow 0$ and $o_j \leftarrow 1$ for $1 \le j \le n$.
- **P2.** [Visit.] Visit the permutation $a_1 a_2 \dots a_n$.
- **P3.** [Prepare for change.] Set $j \leftarrow n$ and $s \leftarrow 0$. (The following steps determine the coordinate $j$ for which $c_j$ is about to change, preserving (5); variable $s$ is the number of indices $k > j$ such that $c_k = k - 1$.)
- **P4.** [Ready to change?] Set $q \leftarrow c_j + o_j$. If $q < 0$, go to P7; if $q = j$, go to P6.
- **P5.** [Change.] Interchange $a_{j - c_j + s} \leftrightarrow a_{j - q + s}$. Then set $c_j \leftarrow q$ and return to P2.
- **P6.** [Increase $s$.] Terminate if $j = 1$; otherwise set $s \leftarrow s + 1$.
- **P7.** [Switch direction.] Set $o_j \leftarrow -o_j$, $j \leftarrow j - 1$, and go back to P4. $\blacksquare$

This procedure, which clearly works for all $n \ge 1$, originated in 17th-century England, when bell ringers began the delightful custom of ringing a set of bells in all possible permutations. They called Algorithm P the method of *plain changes*. Figure 38(a) illustrates the "Cambridge Forty-Eight," an irregular and ad hoc sequence of $48$ permutations on $5$ bells that had been used in the early 1600s, before the plain-change principle revealed how to achieve all $5! = 120$ possibilities. The venerable history of Algorithm P has been traced to a manuscript by Peter Mundy now in the Bodleian Library, written about 1653 and transcribed by Ernest Morris in *The History and Art of Change Ringing* (1931), 29–30. Shortly afterwards, a famous book called *Tintinnalogia*, published anonymously in 1668 but now known to have been written by Richard Duckworth and Fabian Stedman, devoted its first 60 pages to a detailed description of plain changes, working up from $n = 3$ to the case of arbitrarily large $n$.

> Cambridge Forty-eight, *for many years,*  
> *was the greatest* Peal *that was* Rang *or invented; but now,*  
> *neither* Forty-eight, *nor a* Hundred, *nor* Seven-hundred and twenty,  
> *nor any Number can confine us; for we can* Ring Changes, Ad infinitum  
> $\dots$ *On four Bells, there are* Twenty four several Changes,  
> *in Ringing of which, there is one Bell called the* Hunt,  
> *and the other three are* Extream *Bells;*  
> *the* Hunt *moves, and hunts up and down continually* $\dots$;  
> *two of the* Extream *Bells makes a* Change  
> *every time the* Hunt *comes before or behind them.*  
> — R. DUCKWORTH and F. STEDMAN, *Tintinnalogia* (1668)

<!-- [Vol. 4A | Book Page 323 | PDF Page 340] -->
<a id="page-323"></a>

![Fig. 38. Four patterns that were used in 17th-century England to ring permutations of five different church-bells. Pattern (b) corresponds to Algorithm P.](../../assets/vol4a/fig_7_2_1_2_38_bell_ringing.png)

**Fig. 38.** Four patterns that were used in 17th-century England to ring permutations of five different church-bells. Pattern (b) corresponds to Algorithm P.

British bellringing enthusiasts soon went on to develop more complicated schemes in which two or more pairs of bells change places simultaneously. For example, they devised the pattern in Fig. 38(c) known as Grandsire Doubles, "the best and most ingenious Peal that ever was composed, to be rang on five bells" [*Tintinnalogia*, page 95]. Such fancier methods are more interesting than Algorithm P from a musical standpoint, but they are less useful in computer applications, so we shall not dwell on them here. Interested readers can learn more by reading W. G. Wilson's book, *Change Ringing* (1965); see also A. T. White, *AMM* **103** (1996), 771–778.

H. F. Trotter published the first computer implementation of plain changes in *CACM* **5** (1962), 434–435. The algorithm is quite efficient, especially when it is streamlined as in exercise 16, because $n - 1$ out of every $n$ permutations are generated without using steps P6 and P7. By contrast, Algorithm L enjoys its best case only about half of the time.

The fact that Algorithm P does exactly one interchange per visit means that the permutations it generates are alternately even and odd (see exercise 5.1.1–13). Therefore we can generate all the even permutations by simply bypassing the odd ones. In fact, the $c$ and $o$ tables make it easy to keep track of the current total number of inversions, $c_1 + \cdots + c_n$, as we go.

Many programs need to generate the same permutations repeatedly, and in such cases we needn't run through the steps of Algorithm P each time. We can simply prepare a list of suitable transitions, using the following method:

**Algorithm T** (*Plain change transitions*). This algorithm computes a table $t[1]$, $t[2]$, $\dots$, $t[n! - 1]$ such that the actions of Algorithm P are equivalent to the successive interchanges $a_{t[k]} \leftrightarrow a_{t[k]+1}$ for $1 \le k < n!$. We assume that $n \ge 2$.

- **T1.** [Initialize.] Set $N \leftarrow n!$, $d \leftarrow N/2$, $t[d] \leftarrow 1$, and $m \leftarrow 2$.


<!-- [Vol. 4A | Book Page 324 | PDF Page 341] -->
<a id="page-324"></a>

- **T2.** [Loop on $m$.] Terminate if $m = n$. Otherwise set $m \leftarrow m + 1$, $d \leftarrow d/m$, and $k \leftarrow 0$. (We maintain the condition $d = n!/m!$.)
- **T3.** [Hunt down.] Set $k \leftarrow k + d$ and $j \leftarrow m - 1$. Then while $j > 0$, set $t[k] \leftarrow j$, $k \leftarrow k + d$, and $j \leftarrow j - 1$.
- **T4.** [Offset.] Set $t[k] \leftarrow t[k] + 1$.
- **T5.** [Hunt up.] Set $k \leftarrow k + d$, $j \leftarrow 1$. While $j < m$, set $t[k] \leftarrow j$, $k \leftarrow k + d$, $j \leftarrow j + 1$. Then return to T3 if $k < N$, otherwise return to T2. $\blacksquare$

For example, if $n = 4$ we get the table $(t[1], t[2], \dots, t[23]) = (3, 2, 1, 3, 1, 2, 3, 1, 3, 2, 1, 3, 1, 2, 3, 1, 3, 2, 1, 3, 1, 2, 3)$.

#### Alphametics

Now let's consider a simple kind of puzzle in which permutations are useful: How can the pattern
$$\begin{array}{r@{\;}l}
& \mathtt{SEND} \\
+ & \mathtt{MORE} \\
\hline
& \mathtt{MONEY}
\end{array}\tag{6}$$
represent a correct sum, if every letter stands for a different decimal digit? [H. E. Dudeney, *Strand* **68** (1924), 97, 214.] Such puzzles are often called "alphametics," a word coined by J. A. H. Hunter [*Globe and Mail* (Toronto: 27 October 1955), 27]; another term, "cryptarithm," has also been suggested by S. Vatriquant [*Sphinx* **1** (May 1931), 50].

The classic alphametic (6) can easily be solved by hand (see exercise 21). But let's suppose we want to deal with a large set of complicated alphametics, some of which may be unsolvable while others may have dozens of solutions. Then we can save time by programming a computer to try out all permutations of digits that match a given pattern, seeing which permutations yield a correct sum. [A computer program for solving alphametics was published by John Beidler in *Creative Computing* **4**, 6 (November–December 1978), 110–113.]

We might as well raise our sights slightly and consider additive alphametics in general, dealing not only with simple sums like (6) but also with examples like
$$\mathtt{VIOLIN} + \mathtt{VIOLIN} + \mathtt{VIOLA} = \mathtt{TRIO} + \mathtt{SONATA}.$$
Equivalently, we want to solve puzzles such as
$$2(\mathtt{VIOLIN}) + \mathtt{VIOLA} - \mathtt{TRIO} - \mathtt{SONATA} = 0, \tag{7}$$
where a sum of terms with integer coefficients is given and the goal is to obtain zero by substituting distinct decimal digits for the different letters. Each letter in such a problem has a "signature" obtained by substituting $1$ for that letter and $0$ for the others; for example, the signature for $\mathtt{I}$ in (7) is
$$2(010010) + 01000 - 0010 - 000000,$$
namely $21010$. If we arbitrarily assign the codes $(1, 2, \dots, 10)$ to the letters $(\mathtt{V, I, O, L, N, A, T, R, S, X})$, the respective signatures corresponding to (7) are
$$\begin{gathered}
s_1 = 210000, \quad s_2 = 21010, \quad s_3 = -7901, \quad s_4 = 210, \quad s_5 = -998, \\
s_6 = -100, \quad s_7 = -1010, \quad s_8 = -100, \quad s_9 = -100000, \quad s_{10} = 0.
\end{gathered}\tag{8}$$

<!-- [Vol. 4A | Book Page 325 | PDF Page 342] -->
<a id="page-325"></a>

(An additional letter, $\mathtt{X}$, has been added because we need ten of them.) The problem now is to find all permutations $a_1 \dots a_{10}$ of $\{0, 1, \dots, 9\}$ such that
$$a \cdot s = \sum_{j=1}^{10} a_j s_j = 0. \tag{9}$$
There also is a side condition, because the numbers in alphametics should not have zero as a leading digit. For example, the sums
$$\begin{array}{r@{\;}l} & 7316 \\ + & 0823 \\ \hline & 08139 \end{array}
\qquad \text{and} \qquad
\begin{array}{r@{\;}l} & 5731 \\ + & 0647 \\ \hline & 06378 \end{array}
\qquad \text{and} \qquad
\begin{array}{r@{\;}l} & 6524 \\ + & 0735 \\ \hline & 07259 \end{array}
\qquad \text{and} \qquad
\begin{array}{r@{\;}l} & 2817 \\ + & 0368 \\ \hline & 03185 \end{array}$$
and numerous others are *not* considered to be valid solutions of (6). In general there is a set $F$ of first letters such that we must have
$$a_j \ne 0 \qquad \text{for all } j \in F; \tag{10}$$
the set $F$ corresponding to (7) and (8) is $\{1, 7, 9\}$.

One way to tackle a family of additive alphametics is to start by using Algorithm T to prepare a table of $10! - 1$ transitions $t[k]$. Then, for each problem defined by a signature sequence $(s_1, \dots, s_{10})$ and a first-letter set $F$, we can exhaustively look for solutions as follows:

- **A1.** [Initialize.] Set $a_1 a_2 \dots a_{10} \leftarrow 01 \dots 9$, $v \leftarrow \sum_{j=1}^{10} (j - 1)s_j$, $k \leftarrow 1$, and $\delta_j \leftarrow s_{j+1} - s_j$ for $1 \le j < 10$.
- **A2.** [Test.] If $v = 0$ and if (10) holds, output the solution $a_1 \dots a_{10}$.
- **A3.** [Swap.] Stop if $k = 10!$. Otherwise set $j \leftarrow t[k]$, $v \leftarrow v - (a_{j+1} - a_j)\delta_j$, $a_{j+1} \leftrightarrow a_j$, $k \leftarrow k + 1$, and return to A2. $\blacksquare$

Step A3 is justified by the fact that swapping $a_j$ with $a_{j+1}$ simply decreases $a \cdot s$ by $(a_{j+1} - a_j)(s_{j+1} - s_j)$. Even though $10!$ is $3{,}628{,}800$, a fairly large number, the operations in step A3 are so simple that the whole job takes only a fraction of a second on a modern computer.

An alphametic is said to be *pure* if it has a unique solution. Unfortunately (7) is not pure; the permutations $1764802539$ and $3546281970$ both solve (9) and (10), hence we have both
$$176478 + 176478 + 17640 = 2576 + 368020$$
and
$$354652 + 354652 + 35468 = 1954 + 742818.$$
Furthermore $s_6 = s_8$ in (8), so we can obtain two more solutions by interchanging the digits assigned to $\mathtt{A}$ and $\mathtt{R}$.

On the other hand (6) *is* pure, yet the method we have described will find two different permutations that solve it. The reason is that (6) involves only eight distinct letters, hence we will set it up for solution by using two dummy signatures $s_9 = s_{10} = 0$. In general, an alphametic with $m$ distinct letters will have $10 - m$ dummy signatures $s_{m+1} = \cdots = s_{10} = 0$, and each of its solutions will be found $(10 - m)!$ times unless we insist that, say, $a_{m+1} < \cdots < a_{10}$.

<!-- [Vol. 4A | Book Page 326 | PDF Page 343] -->
<a id="page-326"></a>

#### A general framework

A great many algorithms have been proposed for generating permutations of distinct objects, and the best way to understand them is to apply the multiplicative properties of permutations that we studied in Section 1.3.3. For this purpose we will change our notation slightly, by using 0-origin indexing and writing $a_0 a_1 \dots a_{n-1}$ for permutations of $\{0, 1, \dots, n - 1\}$ instead of writing $a_1 a_2 \dots a_n$ for permutations of $\{1, 2, \dots, n\}$. More importantly, we will consider schemes for generating permutations in which most of the action takes place at the *left*, so that all permutations of $\{0, 1, \dots, k - 1\}$ will be generated during the first $k!$ steps, for $1 \le k \le n$. For example, one such scheme for $n = 4$ is
$$\begin{matrix}
0123, & 1023, & 0213, & 2013, & 1203, & 2103, & 0132, & 1032, & 0312, & 3012, & 1302, & 3102, \\
0231, & 2031, & 0321, & 3021, & 2301, & 3201, & 1230, & 2130, & 1320, & 3120, & 2310, & 3210;
\end{matrix}\tag{11}$$
this is called "reverse colex order," because if we reflect the strings from right to left we get $3210$, $3201$, $3120$, $\dots$, $0123$, the reverse of lexicographic order. Another way to think of (11) is to view the entries as $(n - a_n)\dots(n - a_2)(n - a_1)$, where $a_1 a_2 \dots a_n$ runs lexicographically through the permutations of $\{1, 2, \dots, n\}$.

Let's recall from Section 1.3.3 that a permutation like $\alpha = 250143$ can be written either in the two-line form
$$\alpha = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix}$$
or in the more compact cycle form
$$\alpha = (0\;2)(1\;5\;3),$$
with the meaning that $\alpha$ takes $0 \mapsto 2$, $1 \mapsto 5$, $2 \mapsto 0$, $3 \mapsto 1$, $4 \mapsto 4$, and $5 \mapsto 3$; a 1-cycle like '$(4)$' need not be indicated. Since $4$ is a fixed point of this permutation we say that "$\alpha$ fixes $4$." We also write $0\alpha = 2$, $1\alpha = 5$, and so on, saying that $j\alpha$ is "the image of $j$ under $\alpha$." Multiplication of permutations, like $\alpha$ times $\beta$ where $\beta = 543210$, is readily carried out either in the two-line form
$$\alpha\beta = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix} \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 5 & 4 & 3 & 2 & 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix} \begin{pmatrix} 2 & 5 & 0 & 1 & 4 & 3 \\ 3 & 0 & 5 & 4 & 1 & 2 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 3 & 0 & 5 & 4 & 1 & 2 \end{pmatrix}$$
or in the cycle form
$$\alpha\beta = (0\;2)(1\;5\;3) \cdot (0\;5)(1\;4)(2\;3) = (0\;3\;4\;1)(2\;5).$$
Notice that the image of $1$ under $\alpha\beta$ is $1(\alpha\beta) = (1\alpha)\beta = 5\beta = 0$, etc. *Warning:* About half of all books that deal with permutations multiply them the other way (from right to left), imagining that $\alpha\beta$ means that $\beta$ should be applied before $\alpha$. The reason is that traditional functional notation, in which one writes $\alpha(1) = 5$, makes it natural to think that $\alpha\beta(1)$ should mean $\alpha(\beta(1)) = \alpha(4) = 4$. However, the present book subscribes to the other philosophy, and we shall always multiply permutations from left to right.

The order of multiplication needs to be understood carefully when permutations are represented by arrays of numbers. For example, if we "apply" the reflection $\beta = 543210$ to the permutation $\alpha = 250143$, the result $341052$ is not $\alpha\beta$

<!-- [Vol. 4A | Book Page 327 | PDF Page 344] -->
<a id="page-327"></a>

but $\beta\alpha$. In general, the operation of replacing a permutation $\alpha = a_0 a_1 \dots a_{n-1}$ by some rearrangement $a_{0\beta} a_{1\beta} \dots a_{(n-1)\beta}$ takes $k \mapsto a_{k\beta} = k\beta\alpha$. Permuting the *positions* by $\beta$ corresponds to *premultiplication* by $\beta$, changing $\alpha$ to $\beta\alpha$; permuting the *values* by $\beta$ corresponds to *postmultiplication* by $\beta$, changing $\alpha$ to $\alpha\beta$. Thus, for example, a permutation generator that interchanges $a_1 \leftrightarrow a_2$ is premultiplying the current permutation by $(1\;2)$, postmultiplying it by $(a_1\;a_2)$.

Following a proposal made by Évariste Galois in 1830, a nonempty set $G$ of permutations is said to form a *group* if it is closed under multiplication, that is, if the product $\alpha\beta$ is in $G$ whenever $\alpha$ and $\beta$ are elements of $G$ [see *Écrits et Mémoires Mathématiques d'Évariste Galois* (Paris: 1962), 47]. Consider, for example, the 4-cube represented as a $4 \times 4$ torus
$$\begin{array}{|cccc|}
\hline
\mathtt{0} & \mathtt{1} & \mathtt{3} & \mathtt{2} \\
\mathtt{4} & \mathtt{5} & \mathtt{7} & \mathtt{6} \\
\mathtt{c} & \mathtt{d} & \mathtt{f} & \mathtt{e} \\
\mathtt{8} & \mathtt{9} & \mathtt{b} & \mathtt{a} \\
\hline
\end{array}\tag{12}$$
as in exercise 7.2.1.1–17, and let $G$ be the set of all permutations of the vertices $\{\mathtt{0}, \mathtt{1}, \dots, \mathtt{f}\}$ that preserve adjacency: A permutation $\alpha$ is in $G$ if and only if $u \;\text{---}\; v$ implies $u\alpha \;\text{---}\; v\alpha$ in the 4-cube. (Here we are using hexadecimal digits $(\mathtt{0}, \mathtt{1}, \dots, \mathtt{f})$ to stand for the integers $(0, 1, \dots, 15)$. The labels in (12) are chosen so that $u \;\text{---}\; v$ if and only if $u$ and $v$ differ in only one bit position.) This set $G$ is obviously a group, and its elements are called the symmetries or "automorphisms" of the 4-cube.

Groups of permutations $G$ are conveniently represented inside a computer by means of a *Sims table*, introduced by Charles C. Sims [*Computational Methods in Abstract Algebra* (Oxford: Pergamon, 1970), 169–183], which is a family of subsets $S_1, S_2, \dots$ of $G$ having the following property: $S_k$ contains exactly one permutation $\sigma_{kj}$ that takes $k \mapsto j$ and fixes the values of all elements greater than $k$, whenever $G$ contains such a permutation. We let $\sigma_{kk}$ be the identity permutation, which is always present in $G$; but when $0 \le j < k$, any suitable permutation can be selected to play the role of $\sigma_{kj}$. The main advantage of a Sims table is that it provides a convenient representation of the entire group:

**Lemma S.** *Let $S_1, S_2, \dots, S_{n-1}$ be a Sims table for a group $G$ of permutations on $\{0, 1, \dots, n - 1\}$. Then every element $\alpha$ of $G$ has a unique representation*
$$\alpha = \sigma_1 \sigma_2 \dots \sigma_{n-1}, \qquad \text{where } \sigma_k \in S_k \text{ for } 1 \le k < n. \tag{13}$$

*Proof.* If $\alpha$ has such a representation and if $\sigma_{n-1}$ is the permutation $\sigma_{(n-1)j} \in S_{n-1}$, then $\alpha$ takes $n - 1 \mapsto j$, because all elements of $S_1 \cup \cdots \cup S_{n-2}$ fix the value of $n - 1$. Conversely, if $\alpha$ takes $n - 1 \mapsto j$ we have $\alpha = \alpha'\sigma_{(n-1)j}$, where
$$\alpha' = \alpha\sigma_{(n-1)j}^-$$
is a permutation of $G$ that fixes $n - 1$. (As in Section 1.3.3, $\sigma^-$ denotes the inverse of $\sigma$.) The set $G'$ of all such permutations is a group, and $S_1, \dots, S_{n-2}$ is a Sims table for $G'$; therefore the result follows by induction on $n$. $\blacksquare$

<!-- [Vol. 4A | Book Page 328 | PDF Page 345] -->
<a id="page-328"></a>

For example, a bit of calculation shows that one possible Sims table for the automorphism group of the 4-cube is
$$\begin{aligned}
S_{\mathtt{f}} &= \{(),\; (\mathtt{01})(\mathtt{23})(\mathtt{45})(\mathtt{67})(\mathtt{89})(\mathtt{ab})(\mathtt{cd})(\mathtt{ef}),\; \dots, \\
&\qquad\qquad\qquad\qquad\qquad\qquad (\mathtt{0f})(\mathtt{1e})(\mathtt{2d})(\mathtt{3c})(\mathtt{4b})(\mathtt{5a})(\mathtt{69})(\mathtt{78})\}; \\
S_{\mathtt{e}} &= \{(),\; (\mathtt{12})(\mathtt{56})(\mathtt{9a})(\mathtt{de}),\; (\mathtt{14})(\mathtt{36})(\mathtt{9c})(\mathtt{be}),\; (\mathtt{18})(\mathtt{3a})(\mathtt{5c})(\mathtt{7e})\}; \\
S_{\mathtt{d}} &= \{(),\; (\mathtt{24})(\mathtt{35})(\mathtt{ac})(\mathtt{bd}),\; (\mathtt{28})(\mathtt{39})(\mathtt{6c})(\mathtt{7d})\}; \\
S_{\mathtt{c}} &= \{()\}; \\
S_{\mathtt{b}} &= \{(),\; (\mathtt{48})(\mathtt{59})(\mathtt{6a})(\mathtt{7b})\}; \\
S_{\mathtt{a}} &= S_{\mathtt{9}} = \cdots = S_{\mathtt{1}} = \{()\};
\end{aligned}\tag{14}$$
here $S_{\mathtt{f}}$ contains $16$ permutations $\sigma_{\mathtt{f}j}$ for $0 \le j \le 15$, which respectively take $i \mapsto i \oplus (15 - j)$ for $0 \le i \le 15$. The set $S_{\mathtt{e}}$ contains only four permutations, because an automorphism that fixes $\mathtt{f}$ must take $\mathtt{e}$ into a neighbor of $\mathtt{f}$; thus the image of $\mathtt{e}$ must be either $\mathtt{e}$ or $\mathtt{d}$ or $\mathtt{b}$ or $\mathtt{7}$. The set $S_{\mathtt{c}}$ contains only the identity permutation, because an automorphism that fixes $\mathtt{f}$, $\mathtt{e}$, and $\mathtt{d}$ must also fix $\mathtt{c}$. Most groups have $S_k = \{()\}$ for all small values of $k$, as in this example; hence a Sims table usually needs to contain only a fairly small number of permutations although the group itself might be quite large.

The Sims representation (13) makes it easy to test if a given permutation $\alpha$ lies in $G$: First we determine $\sigma_{n-1} = \sigma_{(n-1)j}$, where $\alpha$ takes $n - 1 \mapsto j$, and we let $\alpha' = \alpha\sigma_{n-1}^-$; then we determine $\sigma_{n-2} = \sigma_{(n-2)j'}$, where $\alpha'$ takes $n - 2 \mapsto j'$, and we let $\alpha'' = \alpha'\sigma_{n-2}^-$; and so on. If at any stage the required $\sigma_{kj}$ does not exist in $S_k$, the original permutation $\alpha$ does not belong to $G$. In the case of (14), this process must reduce $\alpha$ to the identity after finding $\sigma_{\mathtt{f}}$, $\sigma_{\mathtt{e}}$, $\sigma_{\mathtt{d}}$, $\sigma_{\mathtt{c}}$, and $\sigma_{\mathtt{b}}$.

For example, let $\alpha$ be the permutation $(\mathtt{14})(\mathtt{28})(\mathtt{3c})(\mathtt{69})(\mathtt{7d})(\mathtt{be})$, which corresponds to transposing (12) about its main diagonal $\{\mathtt{0, 5, f, a}\}$. Since $\alpha$ fixes $\mathtt{f}$, $\sigma_{\mathtt{f}}$ will be the identity permutation $()$, and $\alpha' = \alpha$. Then $\sigma_{\mathtt{e}}$ is the member of $S_{\mathtt{e}}$ that takes $\mathtt{e} \mapsto \mathtt{b}$, namely $(\mathtt{14})(\mathtt{36})(\mathtt{9c})(\mathtt{be})$, and we find $\alpha'' = (\mathtt{28})(\mathtt{39})(\mathtt{6c})(\mathtt{7d})$. This permutation belongs to $S_{\mathtt{d}}$, so $\alpha$ is indeed an automorphism of the 4-cube.

Conversely, (13) also makes it easy to generate all elements of the corresponding group. We simply run through all permutations of the form
$$\sigma(1, c_1)\sigma(2, c_2)\dots\sigma(n - 1, c_{n-1}),$$
where $\sigma(k, c_k)$ is the $(c_k + 1)$st element of $S_k$ for $0 \le c_k < s_k = |S_k|$ and $1 \le k < n$, using any algorithm of Section 7.2.1.1 that runs through all $(n - 1)$-tuples $(c_1, \dots, c_{n-1})$ for the respective radices $(s_1, \dots, s_{n-1})$.

#### Using the general framework

Our chief concern is the group of *all* permutations on $\{0, 1, \dots, n - 1\}$, and in this case every set $S_k$ of a Sims table will contain $k + 1$ elements $\{\sigma(k, 0), \sigma(k, 1), \dots, \sigma(k, k)\}$, where $\sigma(k, 0)$ is the identity and the others take $k$ to the values $\{0, \dots, k - 1\}$ in some order. (The permutation $\sigma(k, j)$ need not be the same as $\sigma_{kj}$, and it usually is different.) Every such Sims table leads to a permutation generator, according to the following outline:


<!-- [Vol. 4A | Book Page 329 | PDF Page 346] -->
<a id="page-329"></a>

**Algorithm G** (*General permutation generator*). Given a Sims table $(S_1, S_2, \dots, S_{n-1})$ where each $S_k$ has $k + 1$ elements $\sigma(k, j)$ as just described, this algorithm generates all permutations $a_0 a_1 \dots a_{n-1}$ of $\{0, 1, \dots, n - 1\}$, using an auxiliary control table $c_n \dots c_2 c_1$.

- **G1.** [Initialize.] Set $a_j \leftarrow j$ and $c_{j+1} \leftarrow 0$ for $0 \le j < n$.
- **G2.** [Visit.] (At this point the mixed-radix number $\left[\begin{smallmatrix} c_{n-1}, & \dots, & c_2, & c_1 \\ n, & \dots, & 3, & 2 \end{smallmatrix}\right]$ is the number of permutations visited so far.) Visit the permutation $a_0 a_1 \dots a_{n-1}$.
- **G3.** [Add $1$ to $c_n \dots c_2 c_1$.] Set $k \leftarrow 1$. While $c_k = k$, set $c_k \leftarrow 0$ and $k \leftarrow k + 1$. Terminate the algorithm if $k = n$; otherwise set $c_k \leftarrow c_k + 1$.
- **G4.** [Permute.] Apply the permutation $\tau(k, c_k)\omega(k - 1)^-$ to $a_0 a_1 \dots a_{n-1}$, as explained below, and return to G2. $\blacksquare$

Applying a permutation $\pi$ to $a_0 a_1 \dots a_{n-1}$ means replacing $a_j$ by $a_{j\pi}$ for $0 \le j < n$; this corresponds to premultiplication by $\pi$ as explained earlier. Let us define
$$\begin{align}
\tau(k, j) &= \sigma(k, j)\sigma(k, j - 1)^-, \qquad \text{for } 1 \le j \le k; \tag{15} \\
\omega(k) &= \sigma(1, 1)\dots\sigma(k, k). \tag{16}
\end{align}$$
Then steps G3 and G4 maintain the property that
$$a_0 a_1 \dots a_{n-1} \text{ is the permutation } \sigma(1, c_1)\sigma(2, c_2)\dots\sigma(n - 1, c_{n-1}), \tag{17}$$
and Lemma S proves that every permutation is visited exactly once.

![Fig. 39. Algorithm G implicitly traverses this tree when n = 4.](../../assets/vol4a/fig_7_2_1_2_39_tree.png)

**Fig. 39.** Algorithm G implicitly traverses this tree when $n = 4$.

The tree in Fig. 39 illustrates Algorithm G in the case $n = 4$. According to (17), every permutation $a_0 a_1 a_2 a_3$ of $\{0, 1, 2, 3\}$ corresponds to a three-digit control string $c_3 c_2 c_1$, with $0 \le c_3 \le 3$, $0 \le c_2 \le 2$, and $0 \le c_1 \le 1$. Some nodes of the tree are labeled by a single digit $c_3$; these correspond to the permutations $\sigma(3, c_3)$ of the Sims table being used. Other nodes, labeled with two digits $c_3 c_2$, correspond to the permutations $\sigma(2, c_2)\sigma(3, c_3)$. A heavy line connects node $c_3$ to node $c_3 0$ and node $c_3 c_2$ to node $c_3 c_2 0$, because $\sigma(2, 0)$ and $\sigma(1, 0)$ are the identity permutation and these nodes are essentially equivalent. Adding $1$ to the mixed-radix number $c_3 c_2 c_1$ in step G3 corresponds to moving from one node of Fig. 39 to its successor in preorder, and the transformation in step G4 changes the permutations accordingly. For example, when $c_3 c_2 c_1$ changes from $121$ to $200$, step G4 premultiplies the current permutation by
$$\tau(3, 2)\omega(2)^- = \tau(3, 2)\sigma(2, 2)^-\sigma(1, 1)^-;$$

<!-- [Vol. 4A | Book Page 330 | PDF Page 347] -->
<a id="page-330"></a>

premultiplying by $\sigma(1, 1)^-$ takes us from node $121$ to node $12$, premultiplying by $\sigma(2, 2)^-$ takes us from node $12$ to node $1$, and premultiplying by $\tau(3, 2) = \sigma(3, 2)\sigma(3, 1)^-$ takes us from node $1$ to node $2 \equiv 200$, which is the preorder successor of node $121$. Stating this another way, premultiplication by $\tau(3, 2)\omega(2)^-$ is exactly what is needed to change $\sigma(1, 1)\sigma(2, 2)\sigma(3, 1)$ to $\sigma(1, 0)\sigma(2, 0)\sigma(3, 2)$, preserving (17).

Algorithm G defines a huge number of permutation generators (see exercise 37), so it is no wonder that many of its special cases have appeared in the literature. Of course some of its variants are much more efficient than others, and we want to find examples where the operations are particularly well suited to the computer we are using.

We can, for instance, obtain permutations in reverse colex order as a special case of Algorithm G (see (11)), by letting $\sigma(k, j)$ be the $(j + 1)$-cycle
$$\sigma(k, j) = (k{-}j\;\;k{-}j{+}1\;\;\dots\;\;k). \tag{18}$$
The reason is that $\sigma(k, j)$ should be the permutation that corresponds to $c_n \dots c_1$ in reverse colex order when $c_k = j$ and $c_i = 0$ for $i \ne k$, and this permutation $a_0 a_1 \dots a_{n-1}$ is $0 1 \dots (k - j - 1)(k - j + 1)\dots(k)(k - j)(k + 1)\dots(n - 1)$. For example, when $n = 8$ and $c_n \dots c_1 = 00030000$ the corresponding reverse colex permutation is $01345267$, which is $(2\;3\;4\;5)$ in cycle form. When $\sigma(k, j)$ is given by (18), Eqs. (15) and (16) lead to the formulas
$$\begin{align}
\tau(k, j) &= (k{-}j\;\;k); \tag{19} \\
\omega(k) &= (0\;1)(0\;1\;2)\dots(0\;1\;\dots\;k) = (0\;k)(1\;k{-}1)(2\;k{-}2)\dots = \phi(k); \tag{20}
\end{align}$$
here $\phi(k)$ is the "$(k + 1)$-flip" that changes $a_0 \dots a_k$ to $a_k \dots a_0$. In this case $\omega(k)$ turns out to be the same as $\omega(k)^-$, because $\phi(k)^2 = ()$.

Equations (19) and (20) are implicitly present behind the scenes in Algorithm L and in its reverse colex equivalent (exercise 2), where step L3 essentially applies a transposition and step L4 does a flip. Step G4 actually does the flip first; but the identity
$$(k{-}j\;\;k)\phi(k - 1) = \phi(k - 1)(j{-}1\;\;k) \tag{21}$$
shows that a flip followed by a transposition is the same as a (different) transposition followed by the flip.

In fact, equation (21) is a special case of the important identity
$$\pi^-(j_1\;j_2\;\dots\;j_t)\pi = (j_1\pi\;j_2\pi\;\dots\;j_t\pi), \tag{22}$$
which is valid for *any* permutation $\pi$ and any $t$-cycle $(j_1\;j_2\;\dots\;j_t)$. On the left of (22) we have, for example, $j_1\pi \mapsto j_1 \mapsto j_2 \mapsto j_2\pi$, in agreement with the cycle on the right. Therefore if $\alpha$ and $\pi$ are any permutations whatsoever, the permutation $\pi^-\alpha\pi$ (called the *conjugate* of $\alpha$ by $\pi$) has exactly the same cycle structure as $\alpha$; we simply replace each element $j$ in each cycle by $j\pi$.

Another significant special case of Algorithm G was introduced by R. J. Ord-Smith [*CACM* **10** (1967), 452; **12** (1969), 638; see also *Comp. J.* **14** (1971),

<!-- [Vol. 4A | Book Page 331 | PDF Page 348] -->
<a id="page-331"></a>

136–139], whose algorithm is obtained by setting
$$\sigma(k, j) = (k\;\;\dots\;\;1\;\;0)^j. \tag{23}$$
Now it is clear from (15) that
$$\tau(k, j) = (k\;\;\dots\;\;1\;\;0); \tag{24}$$
and once again we have
$$\omega(k) = (0\;k)(1\;k{-}1)(2\;k{-}2)\dots = \phi(k), \tag{25}$$
because $\sigma(k, k) = (0\;1\;\dots\;k)$ is the same as before. The nice thing about this method is that the permutation needed in step G4, namely $\tau(k, c_k)\omega(k - 1)^-$, does not depend on $c_k$:
$$\tau(k, j)\omega(k - 1)^- = (k\;\;\dots\;\;1\;\;0)\phi(k - 1)^- = \phi(k). \tag{26}$$
Thus, Ord-Smith's algorithm is the special case of Algorithm G in which step G4 simply interchanges $a_0 \leftrightarrow a_k$, $a_1 \leftrightarrow a_{k-1}$, $\dots$; this operation is usually quick, because $k$ is small, and it saves some of the work of Algorithm L. (See exercise 38 and the reference to G. S. Klugel in Section 7.2.1.7.)

We can do even better by rigging things so that step G4 needs to do only a single transposition each time, somewhat as in Algorithm P but not necessarily on adjacent elements. Many such schemes are possible. The best is probably to let
$$\tau(k, j)\omega(k - 1)^- = \begin{cases}
(k\;\;0), & \text{if } k \text{ is even,} \\
(k\;\;j{-}1), & \text{if } k \text{ is odd,}
\end{cases}\tag{27}$$
as suggested by B. R. Heap [*Comp. J.* **6** (1963), 293–294]. Notice that Heap's method always transposes $a_k \leftrightarrow a_0$ except when $k = 3, 5, \dots$; and the value of $k$, in $5$ of every $6$ steps, is either $1$ or $2$. Exercise 40 proves that Heap's method does indeed generate all permutations.

#### Bypassing unwanted blocks

One noteworthy advantage of Algorithm G is that it runs through all permutations of $a_0 \dots a_{k-1}$ before touching $a_k$; then it performs another $k!$ cycles before changing $a_k$ again, and so on. Therefore if at any time we reach a setting of the final elements $a_k \dots a_{n-1}$ that is unimportant to the problem we're working on, we can skip quickly over all permutations that end with the undesirable suffix. More precisely, we could replace step G2 by the following substeps:

- **G2.0.** [Acceptable?] If $a_k \dots a_{n-1}$ is not an acceptable suffix, go to G2.1. Otherwise set $k \leftarrow k - 1$. Then if $k > 0$, repeat this step; if $k = 0$, proceed to step G2.2.
- **G2.1.** [Skip this suffix.] While $c_k = k$, apply $\sigma(k, k)^-$ to $a_0 \dots a_{n-1}$ and set $c_k \leftarrow 0$, $k \leftarrow k + 1$. Terminate if $k = n$; otherwise set $c_k \leftarrow c_k + 1$, apply $\tau(k, c_k)$ to $a_0 \dots a_{n-1}$, and return to G2.0.
- **G2.2.** [Visit.] Visit the permutation $a_0 \dots a_{n-1}$. $\blacksquare$

Step G1 should also set $k \leftarrow n - 1$. Notice that the new steps are careful to preserve condition (17). The algorithm has become more complicated, because

<!-- [Vol. 4A | Book Page 332 | PDF Page 349] -->
<a id="page-332"></a>

we need to know the permutations $\tau(k, j)$ and $\sigma(k, k)$ in addition to the permutations $\tau(k, j)\omega(k - 1)^-$ that appear in G4. But the additional complications are often worth the effort, because the resulting program might run significantly faster.

![Fig. 40. Unwanted branches can be pruned from the tree of Fig. 39, if Algorithm G is suitably extended.](../../assets/vol4a/fig_7_2_1_2_40_pruned_tree.png)

**Fig. 40.** Unwanted branches can be pruned from the tree of Fig. 39, if Algorithm G is suitably extended.

For example, Fig. 40 shows what happens to the tree of Fig. 39 when the suffixes of $a_0 a_1 a_2 a_3$ that correspond to nodes $00$, $11$, $121$, and $2$ are not acceptable. (Each suffix $a_k \dots a_{n-1}$ of the permutation $a_0 \dots a_{n-1}$ corresponds to a *prefix* $c_n \dots c_k$ of the control string $c_n \dots c_1$, because the permutations $\sigma(1, c_1)\dots\sigma(k - 1, c_{k-1})$ do not affect $a_k \dots a_{n-1}$.) Step G2.1 premultiplies by $\tau(k, j)$ to move from node $c_{n-1}\dots c_{k+1}(j - 1)$ to its right sibling $c_{n-1}\dots c_{k+1}j$, and it premultiplies by $\sigma(k, k)^-$ to move up from node $c_{n-1}\dots c_{k+1}k$ to its parent $c_{n-1}\dots c_{k+1}$. Thus, to get from the rejected prefix $121$ to its preorder successor, the algorithm premultiplies by $\sigma(1, 1)^-$, $\sigma(2, 2)^-$, and $\tau(3, 2)$, thereby moving from node $121$ to $12$ to $1$ to $2$. (This is a somewhat exceptional case, because a prefix with $k = 1$ is rejected only if we don't want to visit the unique permutation $a_0 a_1 \dots a_{n-1}$ that has suffix $a_1 \dots a_{n-1}$.) After node $2$ is rejected, $\tau(3, 3)$ takes us to node $3$, etc.

Notice, incidentally, that bypassing a suffix $a_k \dots a_{n-1}$ in this extension of Algorithm G is essentially the same as bypassing a prefix $a_1 \dots a_j$ in our original notation, if we go back to the idea of generating permutations $a_1 \dots a_n$ of $\{1, \dots, n\}$ and doing most of the work at the right-hand end. Our original notation corresponds to choosing $a_1$ first, then $a_2$, $\dots$, then $a_n$; the notation in Algorithm G essentially chooses $a_{n-1}$ first, then $a_{n-2}$, $\dots$, then $a_0$. Algorithm G's conventions may seem backward, but they make the formulas for Sims table manipulation a lot simpler. A good programmer soon learns to switch without difficulty from one viewpoint to another.

We can apply these ideas to alphametics, because it is clear for example that most choices of the values for the letters $\mathtt{D}$, $\mathtt{E}$, and $\mathtt{Y}$ will make it impossible for $\mathtt{SEND}$ plus $\mathtt{MORE}$ to equal $\mathtt{MONEY}$: We need to have $(\mathtt{D} + \mathtt{E} - \mathtt{Y}) \bmod 10 = 0$ in that problem. Therefore many permutations can be eliminated from consideration.

In general, if $r_k$ is the maximum power of $10$ that divides the signature value $s_k$, we can sort the letters and assign codes $\{0, 1, \dots, 9\}$ so that $r_0 \ge r_1 \ge \cdots \ge r_9$. For example, to solve the trio sonata problem (7), we could use $(0, 1, \dots, 9)$ respectively for $(\mathtt{X, S, V, A, R, I, L, T, O, N})$, obtaining the signatures
$$\begin{alignedat}{5}
s_0 &= 0, \quad & s_1 &= -100000, \quad & s_2 &= 210000, \quad & s_3 &= -100, \quad & s_4 &= -100, \\
s_5 &= 21010, \quad & s_6 &= 210, \quad & s_7 &= -1010, \quad & s_8 &= -7901, \quad & s_9 &= -998;
\end{alignedat}$$

<!-- [Vol. 4A | Book Page 333 | PDF Page 350] -->
<a id="page-333"></a>

hence $(r_0, \dots, r_9) = (\infty, 5, 4, 2, 2, 1, 1, 1, 0, 0)$. Now if we get to step G2.0 for a value of $k$ with $r_{k-1} \ne r_k$, we can say that the suffix $a_k \dots a_9$ is unacceptable unless $a_k s_k + \cdots + a_9 s_9$ is a multiple of $10^{r_{k-1}}$. Also, (10) tells us that $a_k \dots a_9$ is unacceptable if $a_k = 0$ and $k \in F$; the first-letter set $F$ is now $\{1, 2, 7\}$.

Our previous approach to alphametics with steps A1–A3 above used brute force to run through $10!$ possibilities. It operated rather fast under the circumstances, since the adjacent-transposition method allowed it to get by with only $6$ memory references per permutation; but still, $10!$ is $3{,}628{,}800$, so the entire process cost almost $22$ megamems, regardless of the alphametic being solved. By contrast, the extended Algorithm G with Heap's method and the cutoffs just described will find all four solutions to (7) with fewer than $128$ *kilo*mems! Thus the suffix-skipping technique runs more than $170$ times faster than the previous method, which simply blasted away blindly.

Most of the $128$ kilomems in the new approach are spent applying $\tau(k, c_k)$ in step G2.1. The other memory references come primarily from applications of $\sigma(k, k)^-$ in that step, but $\tau$ is needed $7812$ times while $\sigma^-$ is needed only $2162$ times. The reason is easy to understand from Fig. 40, because the "shortcut move" $\tau(k, c_k)\omega(k - 1)^-$ in step G4 hardly ever applies; in this case it is used only four times, once for each solution. Thus, preorder traversal of the tree is accomplished almost entirely by $\tau$ steps that move to the right and $\sigma^-$ steps that move upward. The $\tau$ steps dominate in a problem like this, where very few complete permutations are actually visited, because each step $\sigma(k, k)^-$ is preceded by $k$ steps $\tau(k, 1)$, $\tau(k, 2)$, $\dots$, $\tau(k, k)$.

This analysis reveals that Heap's method—which goes to great lengths to optimize the permutations $\tau(k, j)\omega(k - 1)^-$ so that each transition in step G4 is a simple transposition—is *not* especially good for the extended Algorithm G unless comparatively few suffixes are rejected in step G2.0. The simpler reverse colex order, for which $\tau(k, j)$ itself is always a simple transposition, is now much more attractive (see (19)). Indeed, Algorithm G with reverse colex order solves the alphametic (7) with only $97$ kilomems.

Similar results occur with respect to other alphametic problems. For example, if we apply the extended Algorithm G to the alphametics in exercise 24, parts (a) through (h), the computations involve respectively
$$\begin{aligned}
&(551,\; 110,\; 14,\; 8,\; 350,\; 84,\; 153,\; 1598) \text{ kilomems with Heap's method;} \\
&(429,\; \phantom{0}84,\; 10,\; 5,\; 256,\; 63,\; 117,\; 1189) \text{ kilomems with reverse colex.}
\end{aligned}\tag{28}$$
The speedup factor for reverse colex in these examples, compared to brute force with Algorithm T, ranges from $18$ in case (h) to $4200$ in case (d), and it is about $80$ on the average; Heap's method gives an average speedup of about $60$.

We know from Algorithm L, however, that lexicographic order is easily handled *without* the complication of the control table $c_n \dots c_1$ used by Algorithm G. And a closer look at Algorithm L shows that we can improve its behavior when permutations are frequently being skipped, by using a linked list instead of a sequential array. The improved algorithm is well-suited to a wide variety of algorithms that wish to generate restricted classes of permutations:


<!-- [Vol. 4A | Book Page 334 | PDF Page 351] -->
<a id="page-334"></a>

**Algorithm X** (*Lexicographic permutations with restricted prefixes*). This algorithm generates all permutations $a_1 a_2 \dots a_n$ of $\{1, 2, \dots, n\}$ that pass a given sequence of tests
$$t_1(a_1),\quad t_2(a_1, a_2),\quad \dots,\quad t_n(a_1, a_2, \dots, a_n),$$
visiting them in lexicographic order. It uses an auxiliary table of links $l_0, l_1, \dots, l_n$ to maintain a cyclic list of unused elements, so that if the currently available elements are
$$\{1, \dots, n\} \setminus \{a_1, \dots, a_k\} = \{b_1, \dots, b_{n-k}\}, \qquad \text{where } b_1 < \cdots < b_{n-k}, \tag{29}$$
then we have
$$l_0 = b_1,\quad l_{b_j} = b_{j+1} \;\;\text{for } 1 \le j < n - k,\quad \text{and}\quad l_{b_{n-k}} = 0. \tag{30}$$
It also uses an auxiliary table $u_1 \dots u_n$ to undo operations that have been performed on the $l$ array.

- **X1.** [Initialize.] Set $l_k \leftarrow k + 1$ for $0 \le k < n$, and $l_n \leftarrow 0$. Then set $k \leftarrow 1$.
- **X2.** [Enter level $k$.] Set $p \leftarrow 0$, $q \leftarrow l_0$.
- **X3.** [Test $a_1 \dots a_k$.] Set $a_k \leftarrow q$. If $t_k(a_1, \dots, a_k)$ is false, go to X5. Otherwise, if $k = n$, visit $a_1 \dots a_n$ and go to X6.
- **X4.** [Increase $k$.] Set $u_k \leftarrow p$, $l_p \leftarrow l_q$, $k \leftarrow k + 1$, and return to X2.
- **X5.** [Increase $a_k$.] Set $p \leftarrow q$, $q \leftarrow l_p$. If $q \ne 0$ return to X3.
- **X6.** [Decrease $k$.] Set $k \leftarrow k - 1$, and terminate if $k = 0$. Otherwise set $p \leftarrow u_k$, $q \leftarrow a_k$, $l_p \leftarrow q$, and go to X5. $\blacksquare$

The basic idea of this elegant algorithm is due to M. C. Er [*Comp. J.* **30** (1987), 282]. We can apply it to alphametics by changing notation slightly, obtaining permutations $a_0 \dots a_9$ of $\{0, \dots, 9\}$ and letting $l_{10}$ play the former role of $l_0$. The resulting algorithm needs only $49$ kilomems to solve the trio-sonata problem (7), and it solves the alphametics of exercise 24(a)–(h) in
$$(248,\; 38,\; 4,\; 3,\; 122,\; 30,\; 55,\; 553) \text{ kilomems}, \tag{31}$$
respectively. Thus it runs about $165$ times faster than the brute-force approach.

Another way to apply Algorithm X to alphametics is often faster yet (see exercise 49).

![Fig. 41. The tree implicitly traversed by Algorithm X when n = 4, if all permutations are visited except those beginning with 132, 14, 2, 314, or 4312.](../../assets/vol4a/fig_7_2_1_2_41_tree_alg_x.png)

**Fig. 41.** The tree implicitly traversed by Algorithm X when $n = 4$, if all permutations are visited except those beginning with $132$, $14$, $2$, $314$, or $4312$.

<!-- [Vol. 4A | Book Page 335 | PDF Page 352] -->
<a id="page-335"></a>

#### \*Dual methods

If $S_1, \dots, S_{n-1}$ is a Sims table for a permutation group $G$, we learned in Lemma S that every element of $G$ can be expressed uniquely as a product $\sigma_1 \dots \sigma_{n-1}$, where $\sigma_k \in S_k$; see (13). Exercise 50 shows that every element $\alpha$ can also be expressed uniquely in the dual form
$$\alpha = \sigma_{n-1}^- \dots \sigma_2^- \sigma_1^-, \qquad \text{where } \sigma_k \in S_k \text{ for } 1 \le k < n, \tag{32}$$
and this fact leads to another large family of permutation generators. In particular, when $G$ is the group of all $n!$ permutations, every permutation can be written
$$\sigma(n - 1, c_{n-1})^- \dots \sigma(2, c_2)^- \sigma(1, c_1)^-, \tag{33}$$
where $0 \le c_k \le k$ for $1 \le k < n$ and the permutations $\sigma(k, j)$ are the same as in Algorithm G. Now, however, we want to vary $c_{n-1}$ most rapidly and $c_1$ least rapidly, so we arrive at an algorithm of a different kind:

**Algorithm H** (*Dual permutation generator*). Given a Sims table as in Algorithm G, this algorithm generates all permutations $a_0 \dots a_{n-1}$ of $\{0, \dots, n - 1\}$, using an auxiliary table $c_0 \dots c_{n-1}$.

- **H1.** [Initialize.] Set $a_j \leftarrow j$ and $c_j \leftarrow 0$ for $0 \le j < n$.
- **H2.** [Visit.] (At this point the mixed-radix number $\left[\begin{smallmatrix} c_1, & c_2, & \dots, & c_{n-1} \\ 2, & 3, & \dots, & n \end{smallmatrix}\right]$ is the number of permutations visited so far.) Visit the permutation $a_0 a_1 \dots a_{n-1}$.
- **H3.** [Add $1$ to $c_0 c_1 \dots c_{n-1}$.] Set $k \leftarrow n - 1$. If $c_k = k$, set $c_k \leftarrow 0$, $k \leftarrow k - 1$, and repeat until $k = 0$ or $c_k < k$. Terminate the algorithm if $k = 0$; otherwise set $c_k \leftarrow c_k + 1$.
- **H4.** [Permute.] Apply the permutation $\tau(k, c_k)\omega(k + 1)^-$ to $a_0 a_1 \dots a_{n-1}$, as explained below, and return to H2. $\blacksquare$

Although this algorithm looks almost identical to Algorithm G, the permutations $\tau$ and $\omega$ that it needs in step H4 are quite different from those needed in step G4. The new rules, which replace (15) and (16), are
$$\begin{align}
\tau(k, j) &= \sigma(k, j)^- \sigma(k, j - 1), \qquad \text{for } 1 \le j \le k; \tag{34} \\
\omega(k) &= \sigma(n - 1, n - 1)^- \sigma(n - 2, n - 2)^- \dots \sigma(k, k)^-. \tag{35}
\end{align}$$

The number of possibilities is just as vast as it was for Algorithm G, so we will confine our attention to a few cases that have special merit. One natural case to try is, of course, the Sims table that makes Algorithm G produce reverse colex order, namely
$$\sigma(k, j) = (k{-}j\;\;k{-}j{+}1\;\;\dots\;\;k) \tag{36}$$
as in (18). The resulting permutation generator turns out to be very nearly the same as the method of plain changes; so we can say that Algorithms L and P are essentially dual to each other. (See exercise 52.)

Another natural idea is to construct a Sims table for which step H4 always makes a single transposition of two elements, by analogy with the construction of (27) that achieves maximum efficiency in step G4. But such a mission now turns out to be impossible: We cannot achieve it even when $n = 4$. For if

<!-- [Vol. 4A | Book Page 336 | PDF Page 353] -->
<a id="page-336"></a>

we start with the identity permutation $a_0 a_1 a_2 a_3 = 0123$, the transitions that take us from control table $c_0 c_1 c_2 c_3 = 0000$ to $0001$ to $0002$ to $0003$ must move the $3$; so, if they are transpositions, they must be $(3\;a)$, $(a\;b)$, and $(b\;c)$ for some permutation $abc$ of $\{0, 1, 2\}$. The permutation corresponding to $c_0 c_1 c_2 c_3 = 0003$ is now $\sigma(3, 3)^- = (b\;c)(a\;b)(3\;a) = (3\;a\;b\;c)$; and the next permutation, which corresponds to $c_0 c_1 c_2 c_3 = 0010$, will be $\sigma(2, 1)^-$, which must fix the element $3$. The only suitable transposition is $(3\;c)$, hence $\sigma(2, 1)^-$ must be $(3\;c)(3\;a\;b\;c) = (a\;b\;c)$. Similarly we find that $\sigma(2, 2)^-$ must be $(a\;c\;b)$, and the permutation corresponding to $c_0 c_1 c_2 c_3 = 0023$ will be $(3\;a\;b\;c)(a\;c\;b) = (3\;c)$. Step H4 is now supposed to convert this to the permutation $\sigma(1, 1)^-$, which corresponds to the control table $0100$ that follows $0023$. But the only transposition that will convert $(3\;c)$ into a permutation that fixes $2$ and $3$ is $(3\;c)$; and the resulting permutation also fixes $1$, so it cannot be $\sigma(1, 1)^-$.

The proof in the preceding paragraph shows that we cannot use Algorithm H to generate all permutations with the minimum number of transpositions. But it also suggests a simple generation scheme that comes very close to the minimum, and the resulting algorithm is quite attractive because it needs to do extra work only once per $n(n - 1)$ steps. (See exercise 53.)

Finally, let's consider the dual of Ord-Smith's method, when
$$\sigma(k, j) = (k\;\;\dots\;\;1\;\;0)^j \tag{37}$$
as in (23). Once again the value of $\tau(k, j)$ is independent of $j$,
$$\tau(k, j) = (0\;\;1\;\;\dots\;\;k), \tag{38}$$
and this fact is particularly advantageous in Algorithm H because it allows us to dispense with the control table $c_0 c_1 \dots c_{n-1}$. The reason is that $c_{n-1} = 0$ in step H3 if and only if $a_{n-1} = n - 1$, because of (32); and indeed, when $c_j = 0$ for $k < j < n$ in step H3 we have $c_k = 0$ if and only if $a_k = k$. Therefore we can reformulate this variant of Algorithm H as follows.

**Algorithm C** (*Permutation generation by cyclic shifts*). This algorithm visits all permutations $a_1 \dots a_n$ of the distinct elements $\{x_1, \dots, x_n\}$.

- **C1.** [Initialize.] Set $a_j \leftarrow x_j$ for $1 \le j \le n$.
- **C2.** [Visit.] Visit the permutation $a_1 \dots a_n$, and set $k \leftarrow n$.
- **C3.** [Shift.] Replace $a_1 a_2 \dots a_k$ by the cyclic shift $a_2 \dots a_k a_1$, and return to C2 if $a_k \ne x_k$.
- **C4.** [Decrease $k$.] Set $k \leftarrow k - 1$, and go back to C3 if $k > 1$. $\blacksquare$

For example, the successive permutations of $\{1, 2, 3, 4\}$ generated when $n = 4$ are
$$\begin{aligned}
&1234,\; 2341,\; 3412,\; 4123,\; (1234), \\
&2314,\; 3142,\; 1423,\; 4231,\; (2314), \\
&3124,\; 1243,\; 2431,\; 4312,\; (3124),\; (1234), \\
&2134,\; 1342,\; 3421,\; 4213,\; (2134), \\
&1324,\; 3241,\; 2413,\; 4132,\; (1324), \\
&3214,\; 2143,\; 1432,\; 4321,\; (3214),\; (2134),\; (1234),
\end{aligned}$$

<!-- [Vol. 4A | Book Page 337 | PDF Page 354] -->
<a id="page-337"></a>

with unvisited intermediate permutations shown in parentheses. This algorithm may well be the simplest permutation generator of all, in terms of minimum program length. It is due to G. G. Langdon, Jr. [*CACM* **10** (1967), 298–299; **11** (1968), 392]; similar methods had been published previously by C. Tompkins [*Proc. Symp. Applied Math.* **6** (1956), 202–205] and, more explicitly, by R. Seitz [*Unternehmensforschung* **6** (1962), 2–15]. The procedure is particularly well suited to applications in which cyclic shifting is efficient, for example when successive permutations are being kept in a machine register instead of in an array.

The main disadvantage of dual methods is that they usually do not adapt well to situations where large blocks of permutations need to be skipped, because the set of all permutations with a given value of the first control entries $c_0 c_1 \dots c_{k-1}$ is usually not of importance. The special case (36) is, however, sometimes an exception, because the $n!/k!$ permutations with $c_0 c_1 \dots c_{k-1} = 00\dots 0$ in that case are precisely those $a_0 a_1 \dots a_{n-1}$ in which $0$ precedes $1$, $1$ precedes $2$, $\dots$, and $k - 2$ precedes $k - 1$.

#### \*Ehrlich's swap method

Gideon Ehrlich has discovered a completely different approach to permutation generation, based on yet another way to use a control table $c_1 \dots c_{n-1}$. His method obtains each permutation from its predecessor by interchanging the leftmost element with another:

**Algorithm E** (*Ehrlich swaps*). This algorithm generates all permutations of the distinct elements $a_0 \dots a_{n-1}$ by using auxiliary tables $b_0 \dots b_{n-1}$ and $c_1 \dots c_n$.

- **E1.** [Initialize.] Set $b_j \leftarrow j$ and $c_{j+1} \leftarrow 0$ for $0 \le j < n$.
- **E2.** [Visit.] Visit the permutation $a_0 \dots a_{n-1}$.
- **E3.** [Find $k$.] Set $k \leftarrow 1$. Then while $c_k = k$, set $c_k \leftarrow 0$ and $k \leftarrow k + 1$. Terminate if $k = n$, otherwise set $c_k \leftarrow c_k + 1$.
- **E4.** [Swap.] Interchange $a_0 \leftrightarrow a_{b_k}$.
- **E5.** [Flip.] Set $j \leftarrow 1$, $k \leftarrow k - 1$. While $j < k$, interchange $b_j \leftrightarrow b_k$ and set $j \leftarrow j + 1$, $k \leftarrow k - 1$. Return to E2. $\blacksquare$

Notice that steps E2 and E3 are identical to steps G2 and G3 of Algorithm G. The most amazing thing about this algorithm, which Ehrlich communicated to Martin Gardner in 1987, is that it works; exercise 55 contains a proof. A similar method, which simplifies the operations of step E5, can be validated in the same way (see exercise 56). The average number of interchanges performed in step E5 is less than $0.18$ (see exercise 57).

As it stands, Algorithm E isn't faster than other methods we have seen. But it has the nice property that it changes each permutation in a minimal way, using only $n - 1$ different kinds of transpositions. Whereas Algorithm P used adjacent interchanges, $a_{t-1} \leftrightarrow a_t$, Algorithm E uses first-element swaps, $a_0 \leftrightarrow a_t$, also called *star transpositions*, for some well-chosen sequence of indices $t[1], t[2], \dots, t[n! - 1]$. And if we are generating permutations repeatedly for the same fairly small value of $n$, we can precompute this sequence, as we did in Algorithm T

<!-- [Vol. 4A | Book Page 338 | PDF Page 355] -->
<a id="page-338"></a>

for the index sequence of Algorithm P. Notice that star transpositions have an advantage over adjacent interchanges, because we always know the value of $a_0$ from the previous swap; we need not read it from memory.

Let $E_n$ be the sequence of $n! - 1$ indices $t$ such that Algorithm E swaps $a_0$ with $a_t$ in step E4. Since $E_{n+1}$ begins with $E_n$, we can regard $E_n$ as the first $n! - 1$ elements of an infinite sequence
$$E_\infty = 121213212123121213212124313132131312\dots\;. \tag{39}$$
For example, if $n = 4$ and $a_0 a_1 a_2 a_3 = 1234$, the permutations visited by Algorithm E are
$$\begin{matrix}
1234, & 2134, & 3124, & 1324, & 2314, & 3214, \\
4213, & 1243, & 2143, & 4123, & 1423, & 2413, \\
3412, & 4312, & 1342, & 3142, & 4132, & 1432, \\
2431, & 3421, & 4321, & 2341, & 3241, & 4231.
\end{matrix}\tag{40}$$

#### \*Using fewer generators

After seeing Algorithms P and E, we might naturally ask whether all permutations can be obtained by using just *two* basic operations, instead of $n - 1$. For example, Nijenhuis and Wilf [*Combinatorial Algorithms* (1975), Exercise 6] noticed that all permutations can be generated for $n = 4$ if we replace $a_1 a_2 a_3 \dots a_n$ at each step by either $a_2 a_3 \dots a_n a_1$ or $a_2 a_1 a_3 \dots a_n$, and they wondered whether such a method exists for all $n$.

In general, if $G$ is any group of permutations and if $\alpha_1, \dots, \alpha_k$ are elements of $G$, the *Cayley graph* for $G$ with generators $(\alpha_1, \dots, \alpha_k)$ is the directed graph whose vertices are the permutations $\pi$ of $G$ and whose arcs go from $\pi$ to $\alpha_1\pi, \dots, \alpha_k\pi$. [Arthur Cayley, *American J. Math.* **1** (1878), 174–176.] The question of Nijenhuis and Wilf is equivalent to asking whether the Cayley graph for all permutations of $\{1, 2, \dots, n\}$, with generators $\sigma$ and $\tau$ where $\sigma$ is the cyclic permutation $(1\;2\;\dots\;n)$ and $\tau$ is the transposition $(1\;2)$, has a Hamiltonian path.

A basic theorem due to R. A. Rankin [*Proc. Cambridge Philos. Soc.* **44** (1948), 17–25] allows us to conclude in many cases that Cayley graphs with two generators do not have a Hamiltonian cycle:

**Theorem R.** *Let $G$ be a group consisting of $g$ permutations. If the Cayley graph for $G$ with generators $(\alpha, \beta)$ has a Hamiltonian cycle, and if the permutations $(\alpha, \beta, \alpha\beta^-)$ are respectively of order $(a, b, c)$, then either $c$ is even or $g/a$ and $g/b$ are odd.*

(The *order* of a permutation $\alpha$ is the least positive integer $a$ such that $\alpha^a$ is the identity.)

*Proof.* See exercise 73. $\blacksquare$

In particular, when $\alpha = \sigma$ and $\beta = \tau$ as above, we have $g = n!$, $a = n$, $b = 2$, and $c = n - 1$, because $\sigma\tau^- = (2\;\dots\;n)$. Therefore we conclude that no Hamiltonian cycle is possible when $n \ge 4$ is even. However, a Hamiltonian *path* is easy to


<!-- [Vol. 4A | Book Page 339 | PDF Page 356] -->
<a id="page-339"></a>

construct when $n = 4$, because we can join up the 12-cycles
$$\begin{aligned}
1234 &\to 2341 \to 3412 \to 4312 \to 3124 \to 1243 \to 2431 \\
&\qquad \to 4231 \to 2314 \to 3142 \to 1423 \to 4123 \to 1234, \\
2134 &\to 1342 \to 3421 \to 4321 \to 3214 \to 2143 \to 1432 \\
&\qquad \to 4132 \to 1324 \to 3241 \to 2413 \to 4213 \to 2134,
\end{aligned}\tag{41}$$
by starting at $2341$ and jumping from $1234$ to $2134$, ending at $4213$.

Ruskey, Jiang, and Weston [*Discrete Applied Math.* **57** (1995), 75–83] undertook an exhaustive search in the $\sigma\text{–}\tau$ graph for $n = 5$ and discovered that it has five essentially distinct Hamiltonian cycles, one of which (the "most beautiful") is illustrated in Fig. 42(a). They also found a Hamiltonian path for $n = 6$; this was a difficult feat, because it is the outcome of a 720-stage binary decision tree. Unfortunately the solution they discovered has no apparent logical structure. A somewhat less complex path is described in exercise 70, but even that path cannot be called simple. Therefore a $\sigma\text{–}\tau$ approach will probably not be of practical interest for larger values of $n$ unless a new construction is discovered. R. C. Compton and S. G. Williamson [*Linear and Multilinear Algebra* **35** (1993), 237–293] have proved that Hamiltonian cycles exist for all $n$ if the three generators $\sigma$, $\sigma^-$, and $\tau$ are allowed instead of just $\sigma$ and $\tau$; their cycles have the interesting property that every $n$th transformation is $\tau$, and the intervening $n - 1$ transformations are either all $\sigma$ or all $\sigma^-$. But their method is too complicated to explain in a short space.

Exercise 69 describes a general permutation algorithm that is reasonably simple and needs only three generators, each of order $2$. Figure 42(b) illustrates the case $n = 5$ of this method, which was motivated by examples of bell-ringing.

![Fig. 42. Hamiltonian cycles for 5! permutations.](../../assets/vol4a/fig_7_2_1_2_42_hamiltonian_cycles.png)

**Fig. 42.** Hamiltonian cycles for $5!$ permutations.

#### Faster, faster

What is the fastest way to generate permutations? This question has often been raised in computer publications, because people who examine $n!$ possibilities want to keep the running time as small as possible. But the answers have generally been contradictory, because there are many different ways to formulate the question. Let's try to understand the related issues by studying how permutations might be generated most rapidly on the `MMIX` computer.

Suppose first that our goal is to produce permutations in an array of $n$ consecutive memory words (octabytes). The fastest way to do this, of all those we've seen in this section, is to streamline Heap's method (27), as suggested by R. Sedgewick [*Computing Surveys* **9** (1977), 157–160].

<!-- [Vol. 4A | Book Page 340 | PDF Page 357] -->
<a id="page-340"></a>

The key idea is to optimize the code for the most common cases of steps G2 and G3, namely the cases in which all activity occurs at the beginning of the array. If registers $u$, $v$, and $w$ contain the contents of the first three words, and if the next six permutations to be generated involve permuting those words in all six possible ways, we can clearly do the job as follows:
$$\begin{array}{lll}
\mathtt{PUSHJ} & \mathtt{0,Visit} & \\
\mathtt{STO\;\;v,A0;} & \mathtt{STO\;\;u,A1;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;w,A0;} & \mathtt{STO\;\;v,A2;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;u,A0;} & \mathtt{STO\;\;w,A1;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;v,A0;} & \mathtt{STO\;\;u,A2;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;w,A0;} & \mathtt{STO\;\;v,A1;} & \mathtt{PUSHJ\;\;0,Visit}
\end{array}\tag{42}$$
(Here `A0` is the address of octabyte $a_0$, etc.) A complete permutation program, which takes care of getting the right things into $u$, $v$, and $w$, appears in exercise 77, but the other instructions are less important because they need to be performed only $\frac{1}{6}$ of the time. The total cost per permutation, not counting the $4\upsilon$ needed for `PUSHJ` and `POP` on each call to `Visit`, comes to approximately $2.77\mu + 5.69\upsilon$ with this approach. If we use four registers $u$, $v$, $w$, $x$, and if we expand (42) to $24$ calls on `Visit`, the running time per permutation drops to about $2.19\mu + 3.07\upsilon$. And with $r$ registers and $r!$ `Visit`s, exercise 78 shows that the cost is $(2 + O(1/r!))(\mu + \upsilon)$, which is very nearly the cost of two `STO` instructions.

The latter is, of course, the minimum possible time for any method that generates all permutations in a sequential array. $\dots$ Or is it? We have assumed that the visiting routine wants to see permutations in consecutive locations, but perhaps that routine is able to read the permutations from different starting points. Then we can arrange to keep $a_{n-1}$ fixed and to keep two copies of the other elements in its vicinity:
$$a_0 a_1 \dots a_{n-2} a_{n-1} a_0 a_1 \dots a_{n-2}. \tag{43}$$
If we now let $a_0 a_1 \dots a_{n-2}$ run through $(n - 1)!$ permutations, always changing both copies simultaneously by doing two `STO` commands instead of one, we can let every call to `Visit` look at the $n$ permutations
$$a_0 a_1 \dots a_{n-1},\quad a_1 \dots a_{n-1} a_0,\quad \dots,\quad a_{n-1} a_0 \dots a_{n-2}, \tag{44}$$
which all appear consecutively. The cost per permutation is now reduced to the cost of three simple instructions like `ADD`, `CMP`, `PBNZ`, plus $O(1/n)$. [See Varol and Rotem, *Comp. J.* **24** (1981), 173–176.]

Furthermore, we might not want to waste time storing permutations into memory at all. Suppose, for example, that our goal is to generate all permutations of $\{0, 1, \dots, n - 1\}$. The value of $n$ will probably be at most $16$, because $16! = 20{,}922{,}789{,}888{,}000$ and $17! = 355{,}687{,}428{,}096{,}000$. Therefore an entire permutation will fit in the $16$ nybbles of an octabyte, and we can keep it in a single register. This will be advantageous only if the visiting routine doesn't need to unpack the individual nybbles; but let's suppose that it doesn't. How fast can we generate permutations in the nybbles of a 64-bit register?

<!-- [Vol. 4A | Book Page 341 | PDF Page 358] -->
<a id="page-341"></a>

One idea, suggested by a technique due to A. J. Goldstein [*U. S. Patent 3383661* (14 May 1968)], is to precompute the table $(t[1], \dots, t[5039])$ of plain-change transitions for seven elements, using Algorithm T. These numbers $t[k]$ lie between $1$ and $6$, so we can pack $20$ of them into a 64-bit word. It is convenient to put the number $\sum_{k=1}^{20} 2^{3k-1} t[20j + k]$ into word $j$ of an auxiliary table, for $0 \le j < 252$, with $t[5040] = 1$; for example, the table begins with the codeword
$$00|001|010|011|100|101|110|100|110|101|100|011|010|001|110|001|010|011|100|101|110|00.$$
The following program reads such codes efficiently:
$$\begin{array}{llll}
\mathtt{Perm} & \multicolumn{3}{l}{\langle\,\text{Set register }\mathtt{a}\text{ to the first permutation}\,\rangle} \\
\mathtt{0H} & \mathtt{LDA} & \mathtt{p,T} & p \leftarrow \text{address of first codeword.} \\
& \mathtt{JMP} & \mathtt{3F} & \\
\mathtt{1H} & \multicolumn{3}{l}{\langle\,\text{Visit the permutation in register }\mathtt{a}\,\rangle} \\
& \multicolumn{3}{l}{\langle\,\text{Swap the nybbles of }\mathtt{a}\text{ that lie }\mathtt{t}\text{ bits from the right}\,\rangle} \\
& \mathtt{SRU} & \mathtt{c,c,3} & c \leftarrow c \gg 3. \\
\mathtt{2H} & \mathtt{AND} & \mathtt{t,c,\#1c} & t \leftarrow c \mathbin{\&} (11100)_2. \\
& \mathtt{PBNZ} & \mathtt{t,1B} & \text{Branch if } t \ne 0. \\
& \mathtt{ADD} & \mathtt{p,p,8} & \\
\mathtt{3H} & \mathtt{LDO} & \mathtt{c,p,0} & c \leftarrow \text{next codeword.} \\
& \mathtt{PBNZ} & \mathtt{c,2B} & \text{(The final codeword is followed by } 0\text{.)} \\
& \multicolumn{3}{l}{\langle\,\text{If not done, advance the leading } n - 7 \text{ nybbles and return to }\mathtt{0B}\,\rangle}
\end{array}\tag{45}$$
Exercise 79 shows how to $\langle\,\text{Swap the nybbles }\dots\,\rangle$ with seven instructions, using bit manipulation operations that are found on most computers. Therefore the cost per permutation is just a bit more than $10\upsilon$. (The instructions that fetch new codewords cost only $(\mu + 5\upsilon)/20$; and the instructions that advance the leading $n - 7$ nybbles are even more negligible since their cost is divided by $5040$.) Notice that there is now no need for `PUSHJ` and `POP` as there was with (42); we ignored those instructions before, but they did cost $4\upsilon$.

We can, however, do even better by adapting Langdon's cyclic-shift method, Algorithm C. Suppose we start with the lexicographically largest permutation and operate as follows:
$$\begin{array}{llll}
& \mathtt{GREG} & \mathtt{@} & \\
\mathtt{0H} & \mathtt{OCTA} & \multicolumn{2}{l}{\mathtt{\#fedcba9876543210\&(1\ll(4*N)-1)}} \\
\mathtt{Perm} & \mathtt{LDOU} & \mathtt{a,0B} & \text{Set }\mathtt{a} \leftarrow {}^{\#}\mathtt{\dots 3210}. \\
& \mathtt{JMP} & \mathtt{2F} & \\
\mathtt{1H} & \mathtt{SRU} & \mathtt{a,a,4*(16-N)} & a \leftarrow \lfloor a / 16^{16-n} \rfloor. \\
& \mathtt{OR} & \mathtt{a,a,t} & a \leftarrow a \mid t. \\
\mathtt{2H} & \multicolumn{3}{l}{\langle\,\text{Visit the permutation in register }\mathtt{a}\,\rangle} \\
& \mathtt{SRU} & \mathtt{t,a,4*(N-1)} & t \leftarrow \lfloor a / 16^{n-1} \rfloor. \\
& \mathtt{SLU} & \mathtt{a,a,4*(17-N)} & a \leftarrow 16^{17-n}a \bmod 16^{16}. \\
& \mathtt{PBNZ} & \mathtt{t,1B} & \text{To }\mathtt{1B}\text{ if } t \ne 0. \\
& \multicolumn{3}{l}{\langle\,\text{Continue with Langdon's method}\,\rangle}
\end{array}\tag{46}$$
The running time per permutation is now only $5\upsilon + O(1/n)$, again without the need for `PUSHJ` and `POP`. See exercise 81 for an interesting way to extend (46) to a complete program, obtaining a remarkably short and fast routine.

<!-- [Vol. 4A | Book Page 342 | PDF Page 359] -->
<a id="page-342"></a>

Fast permutation generators are amusing, but in practice we can usually save more time by streamlining the visiting routine than by speeding up the generator.

#### Topological sorting

Instead of working with all $n!$ permutations of $\{1, \dots, n\}$, we often want to look only at permutations that obey certain restrictions. For example, we might be interested only in permutations for which $1$ precedes $3$, $2$ precedes $3$, and $2$ precedes $4$; there are five such permutations of $\{1, 2, 3, 4\}$, namely
$$1234,\; 1243,\; 2134,\; 2143,\; 2413. \tag{47}$$
The problem of *topological sorting*, which we studied in Section 2.2.3 as a first example of nontrivial data structures, is the general problem of finding a permutation that satisfies $m$ such conditions $x_1 \prec y_1$, $\dots$, $x_m \prec y_m$, where $x \prec y$ means that $x$ should precede $y$ in the permutation. This problem arises frequently in practice, so it has several different names; for example, it is often called the *linear embedding* problem, because we want to arrange objects in a line while preserving certain order relationships. It is also the problem of extending a partial ordering to a total ordering (see exercise 2.2.3–14).

Our goal in Section 2.2.3 was to find a *single* permutation that satisfies all the relations. But now we want rather to find *all* such permutations, all topological sorts. Indeed, we will assume in the present section that the elements $x$ and $y$ on which the relations are defined are integers between $1$ and $n$, and that we have $x < y$ whenever $x \prec y$. Consequently the permutation $12 \dots n$ will always be topologically correct. (If this simplifying assumption is not met, we can preprocess the data by using Algorithm 2.2.3T to rename the objects appropriately.)

Many important classes of permutations are special cases of this topological ordering problem. For example, the permutations of $\{1, \dots, 8\}$ such that
$$1 \prec 2,\quad 2 \prec 3,\quad 3 \prec 4,\quad 6 \prec 7,\quad 7 \prec 8$$
are equivalent to permutations of the multiset $\{1, 1, 1, 1, 2, 3, 3, 3\}$, because we can map $\{1, 2, 3, 4\} \mapsto 1$, $5 \mapsto 2$, and $\{6, 7, 8\} \mapsto 3$. We know how to generate permutations of a multiset using Algorithm L, but now we will learn another way.

Notice that $x$ precedes $y$ in a permutation $a_1 \dots a_n$ if and only if $a'_x < a'_y$ in the inverse permutation $a'_1 \dots a'_n$. Therefore the algorithm we are about to study will also find all permutations $a'_1 \dots a'_n$ such that $a'_j < a'_k$ whenever $j \prec k$. For example, we learned in Section 5.1.4 that a Young tableau is an arrangement of $\{1, \dots, n\}$ in rows and columns so that each row is increasing from left to right and each column is increasing from top to bottom. The problem of generating all $3 \times 3$ Young tableaux is therefore equivalent to generating all $a'_1 \dots a'_9$ such that
$$\begin{aligned}
a'_1 < a'_2 < a'_3, \quad a'_4 < a'_5 < a'_6, \quad a'_7 < a'_8 < a'_9, \\
a'_1 < a'_4 < a'_7, \quad a'_2 < a'_5 < a'_8, \quad a'_3 < a'_6 < a'_9,
\end{aligned}\tag{48}$$
and this is a special kind of topological sorting.

<!-- [Vol. 4A | Book Page 343 | PDF Page 360] -->
<a id="page-343"></a>

We might also want to find all *perfect matchings* of $2n$ elements, namely all ways to partition $\{1, \dots, 2n\}$ into $n$ pairs. There are $(2n - 1)(2n - 3)\dots(1) = (2n)!/(2^n n!)$ ways to do this, and they correspond to permutations that satisfy
$$a'_1 < a'_2,\quad a'_3 < a'_4,\quad \dots,\quad a'_{2n-1} < a'_{2n},\qquad a'_1 < a'_3 < \cdots < a'_{2n-1}. \tag{49}$$

An elegant algorithm for exhaustive topological sorting was discovered by Y. L. Varol and D. Rotem [*Comp. J.* **24** (1981), 83–84], who realized that a method analogous to plain changes (Algorithm P) can be used. Suppose we have found a way to arrange $\{1, \dots, n - 1\}$ topologically, so that $a_1 \dots a_{n-1}$ satisfies all the conditions that do not involve $n$. Then we can easily write down all the allowable ways to insert the final element $n$ without changing the relative order of $a_1 \dots a_{n-1}$: We simply start with $a_1 \dots a_{n-1}n$, then shift $n$ left one step at a time, until it cannot move further. Applying this idea recursively yields the following straightforward procedure.

**Algorithm V** (*All topological sorts*). Given a relation $\prec$ on $\{1, \dots, n\}$ with the property that $x \prec y$ implies $x < y$, this algorithm generates all permutations $a_1 \dots a_n$ and their inverses $a'_1 \dots a'_n$ with the property that $a'_j < a'_k$ whenever $j \prec k$. We assume for convenience that $a_0 = a'_0 = 0$ and that $0 \prec k$ for $1 \le k \le n$.

- **V1.** [Initialize.] Set $a_j \leftarrow j$ and $a'_j \leftarrow j$ for $0 \le j \le n$.
- **V2.** [Visit.] Visit the permutation $a_1 \dots a_n$ and its inverse $a'_1 \dots a'_n$. Then set $k \leftarrow n$.
- **V3.** [Can $k$ move left?] Set $j \leftarrow a'_k$ and $l \leftarrow a_{j-1}$. If $l \prec k$, go to V5.
- **V4.** [Yes, move it.] Set $a_{j-1} \leftarrow k$, $a_j \leftarrow l$, $a'_k \leftarrow j - 1$, and $a'_l \leftarrow j$. Go to V2.
- **V5.** [No, put $k$ back.] While $j < k$, set $l \leftarrow a_{j+1}$, $a_j \leftarrow l$, $a'_l \leftarrow j$, and $j \leftarrow j + 1$. Then set $a_k \leftarrow a'_k \leftarrow k$. Decrease $k$ by $1$ and return to V3 if $k > 0$. $\blacksquare$

For example, Theorem 5.1.4H tells us that there are exactly $42$ Young tableaux of size $3 \times 3$. If we apply Algorithm V to the relations (48) and write the inverse permutation in array form
$$\begin{array}{|c@{\;}c@{\;}c|}
\hline
a'_1 & a'_2 & a'_3 \\
a'_4 & a'_5 & a'_6 \\
a'_7 & a'_8 & a'_9 \\
\hline
\end{array}\,, \tag{50}$$
we get the following $42$ results:
$$\begin{array}{cccccccccccccc}
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{456}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{457}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{458}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{467}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{468}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{356}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{357}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{358}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{367}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{368}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{367}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{368}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{346}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{347}\\\mathtt{689}\\\hline \end{array} \\[20pt]
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{348}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{347}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{348}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{127}\\\mathtt{348}\\\mathtt{569}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{357}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{358}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{127}\\\mathtt{358}\\\mathtt{469}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{256}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{257}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{258}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{267}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{268}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{267}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{268}\\\mathtt{479}\\\hline \end{array} \\[20pt]
\begin{array}{|c|} \hline \mathtt{145}\\\mathtt{267}\\\mathtt{389}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{145}\\\mathtt{268}\\\mathtt{379}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{246}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{247}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{248}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{247}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{248}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{137}\\\mathtt{248}\\\mathtt{569}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{257}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{258}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{137}\\\mathtt{258}\\\mathtt{469}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{146}\\\mathtt{257}\\\mathtt{389}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{146}\\\mathtt{258}\\\mathtt{379}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{147}\\\mathtt{258}\\\mathtt{369}\\\hline \end{array}
\end{array}$$


<!-- [Vol. 4A | Book Page 344 | PDF Page 361] -->
<a id="page-344"></a>

Let $t_r$ be the number of topological sorts for which the final $n - r$ elements are in their initial position $a_j = j$ for $r < j \le n$. Equivalently, $t_r$ is the number of topological sorts $a_1 \dots a_r$ of $\{1, \dots, r\}$, when we ignore the relations involving elements greater than $r$. Then the recursive mechanism underlying Algorithm V shows that step V2 is performed $N$ times and step V3 is performed $M$ times, where
$$M = t_n + \cdots + t_1 \qquad \text{and} \qquad N = t_n. \tag{51}$$
Also, step V4 and the loop operations of V5 are performed $N - 1$ times; the rest of step V5 is done $M - N + 1$ times. Therefore the total running time of the algorithm is a linear combination of $M$, $N$, and $n$.

If the element labels are chosen poorly, $M$ might be much larger than $N$. For example, if the constraints input to Algorithm V are
$$2 \prec 3,\quad 3 \prec 4,\quad \dots,\quad n - 1 \prec n, \tag{52}$$
then $t_j = j$ for $1 \le j \le n$ and we have $M = \frac{1}{2}(n^2 + n)$, $N = n$. But those constraints are also equivalent to
$$1 \prec 2,\quad 2 \prec 3,\quad \dots,\quad n - 2 \prec n - 1, \tag{53}$$
under renaming of the elements; then $M$ is reduced to $2n - 1 = 2N - 1$.

Exercise 89 shows that a simple preprocessing step will find element labels so that a slight modification of Algorithm V is able to generate all topological sorts in $O(N + n)$ steps. Thus topological sorting can always be done efficiently.

#### Think twice before you permute

We have seen several attractive algorithms for permutation generation in this section, but many algorithms are known by which permutations that are optimum for particular purposes can be found *without* running through all possibilities. For example, Theorem 6.1S showed that we can find the best way to arrange records on a sequential storage simply by sorting them with respect to a certain cost criterion, and this process takes only $O(n\log n)$ steps. In Section 7.5.2 we will study the *assignment problem*, which asks how to permute the columns of a square matrix so that the sum of the diagonal elements is maximized. That problem can be solved in at most $O(n^3)$ operations, so it would be foolish to use a method of order $n!$ unless $n$ is extremely small. Even in cases like the traveling salesrep problem, when no efficient algorithm is known, we can usually find a much better approach than to examine every possible solution. Permutation generation is best used when there is good reason to look at each permutation individually.

### EXERCISES

- **► 1.** $[20]$ Explain how to make Algorithm L run faster, by streamlining its operations when the value of $j$ is near $n$.
- **2.** $[20]$ Rewrite Algorithm L so that it produces all permutations of $a_1 \dots a_n$ in reverse colex order. (In other words, the values of the reflections $a_n \dots a_1$ should be lexicographically decreasing, as in (11). This form of the algorithm is often simpler and faster than the original, because fewer calculations depend on the value of $n$.)

<!-- [Vol. 4A | Book Page 345 | PDF Page 362] -->
<a id="page-345"></a>

- **► 3.** $[M21]$ The *rank* of a combinatorial arrangement $X$ with respect to a generation algorithm is the number of other arrangements that the algorithm visits prior to $X$. Explain how to compute the rank of a given permutation $a_1 \dots a_n$ with respect to Algorithm L, if $\{a_1, \dots, a_n\} = \{1, \dots, n\}$. What is the rank of $314592687$?
- **4.** $[M23]$ Generalizing exercise 3, explain how to compute the rank of $a_1 \dots a_n$ with respect to Algorithm L when $\{a_1, \dots, a_n\}$ is the multiset $\{n_1\cdot x_1, \dots, n_t\cdot x_t\}$; here $n_1 + \cdots + n_t = n$ and $x_1 < \cdots < x_t$. (The total number of permutations is, of course, the multinomial coefficient
$$\binom{n}{n_1, \dots, n_t} = \frac{n!}{n_1! \dots n_t!};$$
see Eq. 5.1.2–(3).) What is the rank of $314159265$?
- **5.** $[HM25]$ Compute the mean and variance of the number of comparisons made by Algorithm L in (a) step L2, (b) step L3, when the elements $\{a_1, \dots, a_n\}$ are distinct.
- **6.** $[HM34]$ Derive generating functions for the mean number of comparisons made by Algorithm L in (a) step L2, (b) step L3, when $\{a_1, \dots, a_n\}$ is a general multiset as in exercise 4. Also give the results in closed form when $\{a_1, \dots, a_n\}$ is the binary multiset $\{s\cdot 0, (n - s)\cdot 1\}$.
- **7.** $[HM35]$ What is the limit as $t \to \infty$ of the average number of comparisons made per permutation in step L2 when Algorithm L is being applied to the multiset (a) $\{2\cdot 1, 2\cdot 2, \dots, 2\cdot t\}$? (b) $\{1\cdot 1, 2\cdot 2, \dots, t\cdot t\}$? (c) $\{2\cdot 1, 4\cdot 2, \dots, 2^t\cdot t\}$?
- **► 8.** $[21]$ The *variations* of a multiset are the permutations of all its submultisets. For example, the variations of $\{1, 2, 2, 3\}$ are
$$\begin{aligned}
\epsilon,\; &1,\; 12,\; 122,\; 1223,\; 123,\; 1232,\; 13,\; 132,\; 1322, \\
&2,\; 21,\; 212,\; 2123,\; 213,\; 2132,\; 22,\; 221,\; 2213,\; 223,\; 2231,\; 23,\; 231,\; 2312,\; 232,\; 2321, \\
&3,\; 31,\; 312,\; 3122,\; 32,\; 321,\; 3212,\; 322,\; 3221.
\end{aligned}$$
Show that simple changes to Algorithm L will generate all variations of a given multiset $\{a_1, a_2, \dots, a_n\}$.
- **9.** $[22]$ Continuing the previous exercise, design an algorithm to generate all $r$-variations of a given multiset $\{a_1, a_2, \dots, a_n\}$, also called its $r$-permutations, namely all permutations of its $r$-element submultisets. (For example, the solution to an alphametic with $r$ distinct letters is an $r$-variation of $\{0, 1, \dots, 9\}$.)
- **10.** $[20]$ What are the values of $a_1 a_2 \dots a_n$, $c_1 c_2 \dots c_n$, and $o_1 o_2 \dots o_n$ at the end of Algorithm P, if $a_1 a_2 \dots a_n = 12 \dots n$ at the beginning?
- **11.** $[M22]$ How many times is each step of Algorithm P performed? (Assume that $n \ge 2$.)
- **► 12.** $[M23]$ What is the $1000000$th permutation visited by (a) Algorithm L, (b) Algorithm P, (c) Algorithm C, if $\{a_1, \dots, a_n\} = \{0, \dots, 9\}$? *Hint:* In mixed-radix notation we have $1000000 = \left[\begin{smallmatrix} 2, & 6, & 6, & 2, & 5, & 1, & 2, & 2, & 0, & 0 \\ 10, & 9, & 8, & 7, & 6, & 5, & 4, & 3, & 2, & 1 \end{smallmatrix}\right] = \left[\begin{smallmatrix} 0, & 0, & 1, & 2, & 3, & 0, & 2, & 7, & 1, & 0 \\ 1, & 2, & 3, & 4, & 5, & 6, & 7, & 8, & 9, & 10 \end{smallmatrix}\right]$.
- **13.** $[M21]$ (Martin Gardner, 1974.) True or false: If $a_1 a_2 \dots a_n$ is initially $12 \dots n$, Algorithm P begins by visiting all $n!/2$ permutations in which $1$ precedes $2$; then the next permutation is $n \dots 21$.
- **14.** $[M22]$ True or false: If $a_1 a_2 \dots a_n$ is initially $x_1 x_2 \dots x_n$ in Algorithm P, we always have $a_{j - c_j + s} = x_j$ at the beginning of step P5.

<!-- [Vol. 4A | Book Page 346 | PDF Page 363] -->
<a id="page-346"></a>

- **15.** $[M23]$ (Selmer Johnson, 1963.) Show that the offset variable $s$ never exceeds $2$ in Algorithm P.
- **16.** $[21]$ Explain how to make Algorithm P run faster, by streamlining its operations when the value of $j$ is near $n$. (This problem is analogous to exercise 1.)
- **► 17.** $[20]$ Extend Algorithm P so that the *inverse permutation* $a'_1 \dots a'_n$ is available for processing when $a_1 \dots a_n$ is visited in step P2. (The inverse satisfies $a'_k = j$ if and only if $a_j = k$.)
- **18.** $[21]$ (*Rosary permutations.*) Devise an efficient way to generate $(n - 1)!/2$ permutations that represent all possible undirected cycles on the vertices $\{1, \dots, n\}$; that is, no cyclic shift of $a_1 \dots a_n$ or $a_n \dots a_1$ will be generated if $a_1 \dots a_n$ is generated. The permutations $(1234,\; 1324,\; 3124)$ could, for example, be used when $n = 4$.
- **19.** $[25]$ Construct an algorithm that generates all permutations of $n$ distinct elements *looplessly* in the spirit of Algorithm 7.2.1.1L.
- **► 20.** $[20]$ The $n$-cube has $2^n n!$ symmetries, one for each way to permute and/or complement the coordinates. Such a symmetry is conveniently represented as a *signed permutation*, namely a permutation with optional signs attached to the elements. For example, $23\bar{1}$ is a signed permutation that transforms the vertices of the 3-cube by changing $x_1 x_2 x_3$ to $x_2 x_3 \bar{x}_1$, so that $000 \mapsto 001$, $001 \mapsto 011$, $\dots$, $111 \mapsto 110$. Design a simple algorithm that generates all signed permutations of $\{1, 2, \dots, n\}$, where each step either interchanges two adjacent elements or negates the first element.
- **21.** $[M21]$ (E. P. McCravy, 1971.) How many solutions does the alphametic (6) have in radix $b$?
- **22.** $[M15]$ True or false: If an alphametic has a solution in radix $b$, it has a solution in radix $b + 1$.
- **23.** $[M20]$ True or false: A pure alphametic cannot have two identical signatures $s_j = s_k \ne 0$ when $j \ne k$.
- **24.** $[25]$ Solve the following alphametics by hand or by computer:
  - a) $\mathtt{SEND} + \mathtt{A} + \mathtt{TAD} + \mathtt{MORE} = \mathtt{MONEY}$.
  - b) $\mathtt{ZEROES} + \mathtt{ONES} = \mathtt{BINARY}$. (Peter MacDonald, 1977)
  - c) $\mathtt{DCLIX} + \mathtt{DLXVI} = \mathtt{MCCXXV}$. (Willy Enggren, 1972)
  - d) $\mathtt{COUPLE} + \mathtt{COUPLE} = \mathtt{QUARTET}$. (Michael R. W. Buckley, 1977)
  - e) $\mathtt{FISH} + \mathtt{N} + \mathtt{CHIPS} = \mathtt{SUPPER}$. (Bob Vinnicombe, 1978)
  - f) $\mathtt{SATURN} + \mathtt{URANUS} + \mathtt{NEPTUNE} + \mathtt{PLUTO} = \mathtt{PLANETS}$. (Willy Enggren, 1968)
  - g) $\mathtt{EARTH} + \mathtt{AIR} + \mathtt{FIRE} + \mathtt{WATER} = \mathtt{NATURE}$. (Herman Nijon, 1977)
  - h) $\mathtt{AN} + \mathtt{ACCELERATING} + \mathtt{INFERENTIAL} + \mathtt{ENGINEERING} + \mathtt{TALE} + \mathtt{ELITE} + \mathtt{GRANT} + \mathtt{FEE} + \mathtt{ET} + \mathtt{CETERA} = \mathtt{ARTIFICIAL} + \mathtt{INTELLIGENCE}$.
  - i) $\mathtt{HARDY} + \mathtt{NESTS} = \mathtt{NASTY} + \mathtt{HERDS}$.
- **► 25.** $[M21]$ Devise a fast way to compute $\min(a \cdot s)$ and $\max(a \cdot s)$ over all valid permutations $a_1 \dots a_{10}$ of $\{0, \dots, 9\}$, given the signature vector $s = (s_1, \dots, s_{10})$ and the first-letter set $F$ of an alphametic problem. (Such a procedure makes it possible to rule out many cases quickly when a large family of alphametics is being considered, as in several of the exercises that follow, because a solution can exist only when $\min(a \cdot s) \le 0 \le \max(a \cdot s)$.)
- **26.** $[25]$ What is the unique alphametic solution to
$$\mathtt{NIIHAU} \pm \mathtt{KAUAI} \pm \mathtt{OAHU} \pm \mathtt{MOLOKAI} \pm \mathtt{LANAI} \pm \mathtt{MAUI} \pm \mathtt{HAWAII} = 0?$$
- **27.** $[30]$ Construct pure additive alphametics in which all words have five letters.

<!-- [Vol. 4A | Book Page 347 | PDF Page 364] -->
<a id="page-347"></a>

- **28.** $[M25]$ A *partition* of the integer $n$ is an expression of the form $n = n_1 + \cdots + n_t$ with $n_1 \ge \cdots \ge n_t > 0$. Such a partition is called *doubly true* if $\alpha(n) = \alpha(n_1) + \cdots + \alpha(n_t)$ is also a pure alphametic, where $\alpha(n)$ is the "name" of $n$ in some language. Doubly true partitions were introduced by Alan Wayne in *AMM* **54** (1947), 38, 412–414, where he suggested solving $\mathtt{TWENTY} = \mathtt{SEVEN} + \mathtt{SEVEN} + \mathtt{SIX}$ and a few others.
  - a) Find all partitions that are doubly true in English when $1 \le n \le 20$.
  - b) Wayne also gave the example $\mathtt{EIGHTY} = \mathtt{FIFTY} + \mathtt{TWENTY} + \mathtt{NINE} + \mathtt{ONE}$. Find all doubly true partitions for $1 \le n \le 100$ in which the parts are *distinct*, using the names $\mathtt{ONE}$, $\mathtt{TWO}$, $\dots$, $\mathtt{NINETYNINE}$, $\mathtt{ONEHUNDRED}$.
- **► 29.** $[M25]$ Continuing the previous exercise, find all equations of the form $n_1 + \cdots + n_t = n'_1 + \cdots + n'_{t'}$ that are both mathematically and alphametically true in English, when $\{n_1, \dots, n_t, n'_1, \dots, n'_{t'}\}$ are distinct positive integers less than $20$. For example,
$$\mathtt{TWELVE} + \mathtt{NINE} + \mathtt{TWO} = \mathtt{ELEVEN} + \mathtt{SEVEN} + \mathtt{FIVE};$$
the alphametics should all be pure.
- **30.** $[25]$ Solve these multiplicative alphametics by hand or by computer:
  - a) $\mathtt{TWO} \times \mathtt{TWO} = \mathtt{SQUARE}$. (H. E. Dudeney, 1929)
  - b) $\mathtt{HIP} \times \mathtt{HIP} = \mathtt{HURRAY}$. (Willy Enggren, 1970)
  - c) $\mathtt{PI} \times \mathtt{R} \times \mathtt{R} = \mathtt{AREA}$. (Brian Barwell, 1981)
  - d) $\mathtt{NORTH}/\mathtt{SOUTH} = \mathtt{EAST}/\mathtt{WEST}$. (Nob Yoshigahara, 1995)
  - e) $\mathtt{NAUGHT} \times \mathtt{NAUGHT} = \mathtt{ZERO} \times \mathtt{ZERO} \times \mathtt{ZERO}$. (Alan Wayne, 2003)
- **31.** $[M22]$ (Nob Yoshigahara.) (a) What is the unique solution to $\mathtt{A/BC} + \mathtt{D/EF} + \mathtt{G/HI} = 1$, when $\{\mathtt{A}, \dots, \mathtt{I}\} = \{1, \dots, 9\}$? (b) Similarly, make $\mathtt{AB} \bmod 2 = 0$, $\mathtt{ABC} \bmod 3 = 0$, etc.
- **32.** $[M25]$ (H. E. Dudeney, 1901.) Find all ways to represent $100$ by inserting a plus sign and a slash into a permutation of the digits $\{1, \dots, 9\}$. For example, $100 = 91 + 5742/638$. The plus sign should precede the slash.
- **33.** $[25]$ Continuing the previous exercise, find all positive integers less than $150$ that (a) cannot be represented in such a fashion; (b) have a unique representation.
- **34.** $[M26]$ Make the equation $\mathtt{EVEN} + \mathtt{ODD} + \mathtt{PRIME} = x$ doubly true when (a) $x$ is a perfect 5th power; (b) $x$ is a perfect 7th power.
- **► 35.** $[M20]$ The automorphisms of a 4-cube have many different Sims tables, only one of which is shown in (14). How many different Sims tables are possible for that group, when the vertices are numbered as in (12)?
- **36.** $[M23]$ Find a Sims table for the group of all automorphisms of the $4 \times 4$ tic-tac-toe board
$$\begin{array}{|cccc|}
\hline
\mathtt{0} & \mathtt{1} & \mathtt{2} & \mathtt{3} \\
\mathtt{4} & \mathtt{5} & \mathtt{6} & \mathtt{7} \\
\mathtt{8} & \mathtt{9} & \mathtt{a} & \mathtt{b} \\
\mathtt{c} & \mathtt{d} & \mathtt{e} & \mathtt{f} \\
\hline
\end{array}\,,$$
namely the permutations that take lines into lines, where a "line" is a set of four elements that belong to a row, column, or diagonal.
- **► 37.** $[HM22]$ How many Sims tables can be used with Algorithms G or H? Estimate the logarithm of this number as $n \to \infty$.
- **38.** $[HM21]$ Prove that the average number of transpositions per permutation when using Ord-Smith's algorithm (26) is approximately $\sinh 1 \approx 1.175$.

<!-- [Vol. 4A | Book Page 348 | PDF Page 365] -->
<a id="page-348"></a>

- **39.** $[16]$ Write down the $24$ permutations generated for $n = 4$ by (a) Ord-Smith's method (26); (b) Heap's method (27).
- **40.** $[M23]$ Show that Heap's method (27) corresponds to a valid Sims table.
- **► 41.** $[M33]$ Design an algorithm that generates all $r$-variations of $\{0, 1, \dots, n - 1\}$ by interchanging just two elements when going from one variation to the next. (See exercise 9.) *Hint:* Generalize Heap's method (27), obtaining the results in positions $a_{n-r} \dots a_{n-1}$ of an array $a_0 \dots a_{n-1}$. For example, one solution when $n = 5$ and $r = 2$ uses the final two elements of the respective permutations $01234$, $31204$, $30214$, $30124$, $40123$, $20143$, $24103$, $24013$, $34012$, $14032$, $13042$, $13402$, $23401$, $03421$, $02431$, $02341$, $12340$, $42310$, $41320$, $41230$.
- **42.** $[M20]$ Construct a Sims table for all permutations in which every $\sigma(k, j)$ and every $\tau(k, j)$ for $1 \le j \le k$ is a cycle of length $\le 3$.
- **43.** $[M24]$ Construct a Sims table for all permutations in which every $\sigma(k, k)$, $\omega(k)$, and $\tau(k, j)\omega(k - 1)^-$ for $1 \le j \le k$ is a cycle of length $\le 3$.
- **44.** $[20]$ When blocks of unwanted permutations are being skipped by the extended Algorithm G, is the Sims table of Ord-Smith's method (23) superior to the Sims table of the reverse colex method (18)?
- **45.** $[20]$ (a) What are the indices $u_1 \dots u_9$ when Algorithm X visits the permutation $314592687$? (b) What permutation is visited when $u_1 \dots u_9 = 161800000$?
- **46.** $[20]$ True or false: When Algorithm X visits $a_1 \dots a_n$, we have $u_k > u_{k+1}$ if and only if $a_k > a_{k+1}$, for $1 \le k < n$.
- **► 47.** $[M21]$ Express the number of times that each step of Algorithm X is performed in terms of the numbers $N_0, N_1, \dots, N_n$, where $N_k$ is the number of prefixes $a_1 \dots a_k$ that satisfy $t_j(a_1, \dots, a_j)$ for $1 \le j \le k$.
- **► 48.** $[M25]$ Compare the running times of Algorithm X and Algorithm L, in the case when the tests $t_1(a_1)$, $t_2(a_1, a_2)$, $\dots$, $t_n(a_1, a_2, \dots, a_n)$ always are true.
- **► 49.** $[28]$ The text's suggested method for solving additive alphametics with Algorithm X essentially chooses digits from right to left; in other words, it assigns tentative values to the least significant digits before considering digits that correspond to higher powers of $10$.

  Explore an alternative approach that chooses digits from left to right. For example, such a method will deduce immediately that $\mathtt{M} = 1$ when $\mathtt{SEND} + \mathtt{MORE} = \mathtt{MONEY}$. *Hint:* See exercise 25.
- **50.** $[M15]$ Explain why the dual formula (32) follows from (13).
- **51.** $[M16]$ True or false: If the sets $S_k = \{\sigma(k, 0), \dots, \sigma(k, k)\}$ form a Sims table for the group of all permutations, so also do the sets $S_k^- = \{\sigma(k, 0)^-, \dots, \sigma(k, k)^-\}$.
- **► 52.** $[M22]$ What permutations $\tau(k, j)$ and $\omega(k)$ arise when Algorithm H is used with the Sims table (36)? Compare the resulting generator with Algorithm P.
- **► 53.** $[M26]$ (F. M. Ives.) Construct a Sims table for which Algorithm H will generate all permutations by making only $n! + O((n - 2)!)$ transpositions.
- **54.** $[20]$ Would Algorithm C work properly if step C3 did a right-cyclic shift, setting $a_1 \dots a_{k-1} a_k \leftarrow a_k a_1 \dots a_{k-1}$, instead of a left-cyclic shift?
- **55.** $[M27]$ Consider the *factorial ruler function*
$$\rho_!(m) = \max\{k \mid m \bmod k! = 0\}.$$


<!-- [Vol. 4A | Book Page 349 | PDF Page 366] -->
<a id="page-349"></a>

  Let $\sigma_k$ and $\tau_k$ be permutations of the nonnegative integers such that $\sigma_j \tau_k = \tau_k \sigma_j$ whenever $j \le k$. Let $\alpha_0$ and $\beta_0$ be the identity permutation, and for $m > 0$ define
$$\alpha_m = \beta_{m-1}^- \tau_{\rho_!(m)} \beta_{m-1} \alpha_{m-1}, \qquad \beta_m = \sigma_{\rho_!(m)} \beta_{m-1}.$$
  For example, if $\sigma_k$ is the flip operation $(1\;k{-}1)(2\;k{-}2)\dots = (0\;k)\phi(k)$ and if $\tau_k = (0\;k)$, and if Algorithm E is started with $a_j = j$ for $0 \le j < n$, then $\alpha_m$ and $\beta_m$ are the contents of $a_0 \dots a_{n-1}$ and $b_0 \dots b_{n-1}$ after step E5 has been performed $m$ times.
  - a) Prove that $\beta_{(n+1)!} \alpha_{(n+1)!} = \sigma_{n+1} \sigma_n^- \tau_{n+1} \tau_n^- (\beta_{n!} \alpha_{n!})^{n+1}$.
  - b) Use the result of (a) to establish the validity of Algorithm E.
- **56.** $[M22]$ Prove that Algorithm E remains valid if step E5 is replaced by
  - **E5$'$.** [Transpose pairs.] If $k > 2$, interchange $b_{j+1} \leftrightarrow b_j$ for $j = k - 2$, $k - 4$, $\dots$, $(2 \text{ or } 1)$. Return to E2. $\blacksquare$
- **57.** $[HM22]$ What is the average number of interchanges made in step E5?
- **58.** $[M21]$ True or false: If Algorithm E begins with $a_0 \dots a_{n-1} = x_1 \dots x_n$ then the final permutation visited begins with $a_0 = x_n$.
- **59.** $[M20]$ Some authors define the arcs of a Cayley graph as running from $\pi$ to $\pi\alpha_j$ instead of from $\pi$ to $\alpha_j\pi$. Are the two definitions essentially different?
- **► 60.** $[21]$ A *Gray cycle for permutations* is a cycle $(\pi_0, \pi_1, \dots, \pi_{n!-1})$ that includes every permutation of $\{1, 2, \dots, n\}$ and has the property that $\pi_k$ differs from $\pi_{(k+1) \bmod n!}$ by an adjacent transposition. It can also be described as a Hamiltonian cycle on the Cayley graph for the group of all permutations on $\{1, 2, \dots, n\}$, with the $n - 1$ generators $((1\;2), (2\;3), \dots, (n{-}1\;n))$. The *delta sequence* of such a Gray cycle is the sequence of integers $\delta_0 \delta_1 \dots \delta_{n!-1}$ such that
$$\pi_{(k+1) \bmod n!} = (\delta_k\;\delta_k{+}1)\,\pi_k.$$
  (See 7.2.1.1–(24), which describes the analogous situation for binary $n$-tuples.) For example, Fig. 43 illustrates the Gray cycle defined by plain changes when $n = 4$; its delta sequence is $(32131231)^3$.
  - a) Find all Gray cycles for permutations of $\{1, 2, 3, 4\}$.
  - b) Two Gray cycles are considered to be equivalent if their delta sequences can be obtained from each other by cyclic shifting $(\delta_k \dots \delta_{n!-1} \delta_0 \dots \delta_{k-1})$ and/or reversal $(\delta_{n!-1} \dots \delta_1 \delta_0)$ and/or complementation $((n - \delta_0)(n - \delta_1)\dots(n - \delta_{n!-1}))$. Which of the Gray cycles in (a) are equivalent?

![Fig. 43. Algorithm P traces out this Hamiltonian cycle on the truncated octahedron of Fig. 5–1.](../../assets/vol4a/fig_7_2_1_2_43_permutohedron.png)

**Fig. 43.** Algorithm P traces out this Hamiltonian cycle on the truncated octahedron of Fig. 5–1.

<!-- [Vol. 4A | Book Page 350 | PDF Page 367] -->
<a id="page-350"></a>

- **61.** $[21]$ Continuing the previous exercise, a *Gray code for permutations* is like a Gray cycle except that the final permutation $\pi_{n!-1}$ is not required to be adjacent to the initial permutation $\pi_0$. Study the set of all Gray codes for $n = 4$ that start with $1234$.
- **► 62.** $[M23]$ What permutations can be reached as the final element of a Gray code that starts at $12 \dots n$?
- **63.** $[M25]$ Estimate the total number of Gray cycles for permutations of $\{1, 2, 3, 4, 5\}$.
- **64.** $[23]$ A "doubly Gray" code for permutations is a Gray cycle with the additional property that $\delta_{k+1} = \delta_k \pm 1$ for all $k$. Compton and Williamson have proved that such codes exist for all $n \ge 3$. How many doubly Gray codes exist for $n = 5$?
- **65.** $[M25]$ For which integers $N$ is there a Gray path through the $N$ lexicographically smallest permutations of $\{1, \dots, n\}$? (Exercise 7.2.1.1–26 solves the analogous problem for binary $n$-tuples.)
- **66.** $[22]$ Ehrlich's swap method suggests another type of Gray cycle for permutations, in which the $n - 1$ generators are the star transpositions $(1\;2)$, $(1\;3)$, $\dots$, $(1\;n)$. For example, Fig. 44 shows the relevant graph when $n = 4$. Analyze the Hamiltonian cycles of this graph.

![Fig. 44. The Cayley graph for permutations of {1, 2, 3, 4}, generated by the star transpositions (1 2), (1 3), and (1 4), drawn as a twisted torus.](../../assets/vol4a/fig_7_2_1_2_44_star_transpositions.png)

**Fig. 44.** The Cayley graph for permutations of $\{1, 2, 3, 4\}$, generated by the star transpositions $(1\;2)$, $(1\;3)$, and $(1\;4)$, drawn as a twisted torus.

- **67.** $[26]$ Continuing the previous exercise, find a first-element-swap Gray cycle for $n = 5$ in which each star transposition $(1\;j)$ occurs $30$ times, for $2 \le j \le 5$.
- **68.** $[M30]$ (V. L. Kompel'makher and V. A. Liskovets, 1975.) Let $G$ be the Cayley graph for all permutations of $\{1, \dots, n\}$, with generators $(\alpha_1, \dots, \alpha_k)$ where each $\alpha_j$ is a transposition $(u_j\;v_j)$; also let $A$ be the graph with vertices $\{1, \dots, n\}$ and edges $u_j \;\text{---}\; v_j$ for $1 \le j \le k$. Prove that $G$ has a Hamiltonian cycle if and only if $A$ is connected. (Figure 43 is the special case when $A$ is a path; Figure 44 is the special case when $A$ is a "star.")
- **► 69.** $[28]$ If $n \ge 4$, the following algorithm generates all permutations $A_1 A_2 A_3 \dots A_n$ of $\{1, 2, 3, \dots, n\}$ using only three transformations,
$$\rho = (1\;2)(3\;4)(5\;6)\dots, \qquad \sigma = (2\;3)(4\;5)(6\;7)\dots, \qquad \tau = (3\;4)(5\;6)(7\;8)\dots,$$
  never applying $\rho$ and $\tau$ next to each other. Explain why it works.
  - **Z1.** [Initialize.] Set $A_j \leftarrow j$ for $1 \le j \le n$. Also set $a_j \leftarrow 2j$ for $1 \le j \le n/2$ and $a_{n-j} \leftarrow 2j + 1$ for $1 \le j < n/2$. Then invoke Algorithm P, but with parameter $n - 1$ instead of $n$. We will treat that algorithm as a coroutine, which should

<!-- [Vol. 4A | Book Page 351 | PDF Page 368] -->
<a id="page-351"></a>

    return control to us whenever it "visits" $a_1 \dots a_{n-1}$ in step P2. We will also share its variables (except $n$).
  - **Z2.** [Set $x$ and $y$.] Invoke Algorithm P again, obtaining a new permutation $a_1 \dots a_{n-1}$ and a new value of $j$. If $j = 2$, interchange $a_{1+s} \leftrightarrow a_{2+s}$ (thereby undoing the effect of step P5) and repeat this step; in such a case we are at the halfway point of Algorithm P. If $j = 1$ (so that Algorithm P has terminated), set $x \leftarrow y \leftarrow 0$ and go to Z3. Otherwise set
$$x \leftarrow a_{j - c_j + s + [o_j = +1]}, \qquad y \leftarrow a_{j - c_j + s - [o_j = -1]};$$
    these are the two elements most recently interchanged in step P5.
  - **Z3.** [Visit.] Visit the permutation $A_1 \dots A_n$. Then go to Z5 if $A_1 = x$ and $A_2 = y$.
  - **Z4.** [Apply $\rho$, then $\sigma$.] Interchange $A_1 \leftrightarrow A_2$, $A_3 \leftrightarrow A_4$, $A_5 \leftrightarrow A_6$, $\dots$. Visit $A_1 \dots A_n$. Then interchange $A_2 \leftrightarrow A_3$, $A_4 \leftrightarrow A_5$, $A_6 \leftrightarrow A_7$, $\dots$. Terminate if $A_1 \dots A_n = 1 \dots n$, otherwise return to Z3.
  - **Z5.** [Apply $\tau$, then $\sigma$.] Interchange $A_3 \leftrightarrow A_4$, $A_5 \leftrightarrow A_6$, $A_7 \leftrightarrow A_8$, $\dots$. Visit $A_1 \dots A_n$. Then interchange $A_2 \leftrightarrow A_3$, $A_4 \leftrightarrow A_5$, $A_6 \leftrightarrow A_7$, $\dots$, and return to Z2. $\blacksquare$

  *Hint:* Show first that the algorithm works if modified so that $A_j \leftarrow n + 1 - j$ and $a_j \leftarrow j$ in step Z1, and if the "flip" permutations
$$\rho' = (1\;\;n)(2\;\;n{-}1)\dots, \qquad \sigma' = (2\;\;n)(3\;\;n{-}1)\dots, \qquad \tau' = (2\;\;n{-}1)(3\;\;n{-}2)\dots$$
  are used instead of $\rho$, $\sigma$, $\tau$ in steps Z4 and Z5. In this modification, step Z3 should go to Z5 if $A_1 = x$ and $A_n = y$; step Z4 should terminate when $A_1 \dots A_n = n \dots 1$.
- **► 70.** $[M33]$ The two 12-cycles (41) can be regarded as $\sigma\text{–}\tau$ cycles for the twelve permutations of $\{1, 1, 3, 4\}$:
$$\begin{aligned}
1134 &\to 1341 \to 3411 \to 4311 \to 3114 \to 1143 \to 1431 \\
&\qquad \to 4131 \to 1314 \to 3141 \to 1413 \to 4113 \to 1134.
\end{aligned}$$
  Replacing $\{1, 1\}$ by $\{1, 2\}$ yields disjoint cycles, and we obtained a Hamiltonian path by jumping from one to the other. Can a $\sigma\text{–}\tau$ path for all permutations of $6$ elements be formed in a similar way, based on a 360-cycle for the permutations of $\{1, 1, 3, 4, 5, 6\}$?
- **71.** $[48]$ Does the Cayley graph with generators $\sigma = (1\;2\;\dots\;n)$ and $\tau = (1\;2)$ have a Hamiltonian cycle whenever $n \ge 3$ is odd?
- **72.** $[M21]$ Given a Cayley graph with generators $(\alpha_1, \dots, \alpha_k)$, assume that each $\alpha_j$ takes $x \mapsto y$. (For example, both $\sigma$ and $\tau$ in exercise 71 take $1 \mapsto 2$.) Prove that any Hamiltonian path starting at $12 \dots n$ in $G$ must end at a permutation that takes $y \mapsto x$.
- **► 73.** $[M30]$ Let $\alpha$, $\beta$, and $\sigma$ be permutations of a set $X$, where $X = A \cup B$. Assume that $x\sigma = x\alpha$ when $x \in A$ and $x\sigma = x\beta$ when $x \in B$, and that the order of $\alpha\beta^-$ is odd.
  - a) Prove that all three permutations $\alpha$, $\beta$, $\sigma$ have the same sign; that is, they are all even or all odd. *Hint:* A permutation has odd order if and only if its cycles all have odd length.
  - b) Derive Theorem R from part (a).
- **74.** $[M30]$ (R. A. Rankin.) Assuming that $\alpha\beta = \beta\alpha$ in Theorem R, prove that a Hamiltonian cycle exists in the Cayley graph for $G$ if and only if there is a number $k$ such that $0 \le k \le g/c$ and $t + k \perp c$, where $\beta^{g/c} = \gamma^t$, $\gamma = \alpha\beta^-$. *Hint:* Represent elements of the group in the form $\beta^j \gamma^k$.

<!-- [Vol. 4A | Book Page 352 | PDF Page 369] -->
<a id="page-352"></a>

- **75.** $[M26]$ The directed torus $\vec{C}_m \times \vec{C}_n$ has $mn$ vertices $(x, y)$ for $0 \le x < m$, $0 \le y < n$, and arcs $(x, y) \longrightarrow (x, y)\alpha = ((x + 1) \bmod m, y)$, $(x, y) \longrightarrow (x, y)\beta = (x, (y + 1) \bmod n)$. Prove that, if $m > 1$ and $n > 1$, the number of Hamiltonian cycles of this digraph is
$$\sum_{k=1}^{d-1} \binom{d}{k} [\gcd((d - k)m, kn) = d], \qquad d = \gcd(m, n).$$
- **76.** $[M31]$ The cells numbered $0, 1, \dots, 63$ in Fig. 45 illustrate a *northeasterly knight's tour* on an $8 \times 8$ torus: If $k$ appears in cell $(x_k, y_k)$, then $(x_{k+1}, y_{k+1}) \equiv (x_k + 2, y_k + 1)$ or $(x_k + 1, y_k + 2)$, modulo $8$, and $(x_{64}, y_{64}) = (x_0, y_0)$. How many such tours are possible on an $m \times n$ torus, when $m, n \ge 3$?

![Fig. 45. A northeasterly knight's tour.](../../assets/vol4a/fig_7_2_1_2_45_knights_tour.png)

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
29 & 24 & 19 & 14 & 49 & 44 & 39 & 34 \\ \hline
58 & 53 & 48 & 43 & 38 & 9 & 4 & 63 \\ \hline
23 & 18 & 13 & 8 & 3 & 62 & 33 & 28 \\ \hline
52 & 47 & 42 & 37 & 32 & 27 & 22 & 57 \\ \hline
17 & 12 & 7 & 2 & 61 & 56 & 51 & 46 \\ \hline
6 & 41 & 36 & 31 & 26 & 21 & 16 & 11 \\ \hline
35 & 30 & 1 & 60 & 55 & 50 & 45 & 40 \\ \hline
0 & 59 & 54 & 25 & 20 & 15 & 10 & 5 \\ \hline
\end{array}$$

**Fig. 45.** A northeasterly knight's tour.

- **► 77.** $[22]$ Complete the `MMIX` program whose inner loop appears in (42), using Heap's method (27).
- **78.** $[M23]$ Analyze the running time of the program in exercise 77, generalizing it so that the inner loop does $r!$ visits (with $a_0 \dots a_{r-1}$ in global registers).
- **79.** $[20]$ What seven `MMIX` instructions will $\langle\,\text{Swap the nybbles }\dots\,\rangle$ as (45) requires? For example, if register `t` contains the value $4$ and register `a` contains the nybbles ${}^{\#}\mathtt{12345678}$, register `a` should change to ${}^{\#}\mathtt{12345687}$.
- **80.** $[21]$ Solve the previous exercise with only five `MMIX` instructions. *Hint:* Use `MXOR`.
- **► 81.** $[22]$ Complete the `MMIX` program (46) by specifying how to $\langle\,\text{Continue with Langdon's method}\,\rangle$.
- **82.** $[M21]$ Analyze the running time of the program in exercise 81.
- **83.** $[22]$ Use the $\sigma\text{–}\tau$ path of exercise 70 to design an `MMIX` routine analogous to (42) that generates all permutations of ${}^{\#}\mathtt{123456}$ in register `a`.
- **84.** $[20]$ Suggest a good way to generate all $n!$ permutations of $\{1, \dots, n\}$ on $p$ processors that are running in parallel.
- **► 85.** $[25]$ Assume that $n$ is small enough that $n!$ fits in a computer word. What's a good way to convert a given permutation $\alpha = a_1 \dots a_n$ of $\{1, \dots, n\}$ into an integer $k = r(\alpha)$ in the range $0 \le k < n!$? Both functions $k = r(\alpha)$ and $\alpha = r^{[-1]}(k)$ should be computable in only $O(n)$ steps.
- **86.** $[20]$ A partial order relation is supposed to be transitive; that is, $x \prec y$ and $y \prec z$ should imply $x \prec z$. But Algorithm V does not require its input relation to satisfy this condition.

  Show that if $x \prec y$ and $y \prec z$, Algorithm V will produce identical results whether or not $x \prec z$.
- **87.** $[20]$ (F. Ruskey.) Consider the inversion tables $c_1 \dots c_n$ of the permutations visited by Algorithm V. What noteworthy property do they have? (Compare with the inversion tables (4) in Algorithm P.)

<!-- [Vol. 4A | Book Page 353 | PDF Page 370] -->
<a id="page-353"></a>

- **88.** $[21]$ Show that Algorithm V can be used to generate all ways to partition the digits $\{0, 1, \dots, 9\}$ into two 3-element sets and two 2-element sets.
- **► 89.** $[M30]$ Consider the numbers $t_0, t_1, \dots, t_n$ defined before (51). Clearly $t_0 = t_1 = 1$.
  - a) Say that index $j$ is "trivial" if $t_j = t_{j-1}$. For example, $9$ is trivial with respect to the Young tableau relations (48). Explain how to modify Algorithm V so that the variable $k$ takes on only nontrivial values.
  - b) Analyze the running time of the modified algorithm. What formulas replace (51)?
  - c) Say that the interval $[j \mathinner{.\,.} k]$ is not a chain if there is an index $l$ such that $j \le l < k$ and we do not have $l \prec l + 1$. Prove that in such a case $t_k \ge 2t_{j-1}$.
  - d) Every inverse topological sort $a'_1 \dots a'_n$ defines a labeling that corresponds to relations $a'_{j_1} \prec a'_{k_1}$, $\dots$, $a'_{j_m} \prec a'_{k_m}$, which are equivalent to the original relations $j_1 \prec k_1$, $\dots$, $j_m \prec k_m$. Explain how to find a labeling such that $[j \mathinner{.\,.} k]$ is not a chain when $j$ and $k$ are consecutive nontrivial indices.
  - e) Prove that with such a labeling, $M < 4N$ in the formulas of part (b).
- **90.** $[M21]$ Algorithm V can be used to produce all permutations that are $h$-ordered for all $h$ in a given set, namely all $a'_1 \dots a'_n$ such that $a'_j < a'_{j+h}$ for $1 \le j \le n - h$ (see Section 5.2.1). Analyze the running time of Algorithm V when it generates all permutations that are both 2-ordered and 3-ordered.
- **91.** $[HM21]$ Analyze the running time of Algorithm V when it is used with the relations (49) to find perfect matchings.
- **92.** $[M18]$ How many permutations is Algorithm V likely to visit, in a "random" case? Let $P_n$ be the number of partial orderings on $\{1, \dots, n\}$, namely the number of relations that are reflexive, antisymmetric, and transitive. Let $Q_n$ be the number of such relations with the additional property that $j < k$ whenever $j \prec k$. Express the expected number of ways to sort $n$ elements topologically, averaged over all partial orderings, in terms of $P_n$ and $Q_n$.
- **93.** $[35]$ Prove that all topological sorts can be generated in such a way that only one or two adjacent transpositions are made at each step. (The example $1 \prec 2$, $3 \prec 4$ shows that a single transposition per step cannot always be achieved, even if we allow nonadjacent swaps, because only two of the six relevant permutations are odd.)
- **► 94.** $[25]$ Show that in the case of perfect matchings, using the relations in (49), all topological sorts can be generated with just one transposition per step.
- **95.** $[21]$ Discuss how to generate all *up-down permutations* of $\{1, \dots, n\}$, namely those $a_1 \dots a_n$ such that $a_1 < a_2 > a_3 < a_4 > \cdots\,$.
- **96.** $[21]$ Discuss how to generate all *cyclic permutations* of $\{1, \dots, n\}$, namely those $a_1 \dots a_n$ whose cycle representation consists of a single $n$-cycle.
- **97.** $[21]$ Discuss how to generate all *derangements* of $\{1, \dots, n\}$, namely those $a_1 \dots a_n$ such that $a_1 \ne 1$, $a_2 \ne 2$, $a_3 \ne 3$, $\dots\,$.
- **98.** $[HM23]$ Analyze the asymptotic running time of the method in the previous exercise.
- **99.** $[M30]$ Given $n \ge 3$, show that all derangements of $\{1, \dots, n\}$ can be generated by making at most two transpositions between visits.
- **100.** $[21]$ Discuss how to generate all of the *indecomposable* permutations of $\{1, \dots, n\}$, namely those $a_1 \dots a_n$ such that $\{a_1, \dots, a_j\} \ne \{1, \dots, j\}$ for $1 \le j < n$.
- **101.** $[21]$ Discuss how to generate all *involutions* of $\{1, \dots, n\}$, namely those permutations $a_1 \dots a_n$ with $a_{a_1} \dots a_{a_n} = 1 \dots n$.

<!-- [Vol. 4A | Book Page 354 | PDF Page 371] -->
<a id="page-354"></a>

- **102.** $[M30]$ Show that all involutions of $\{1, \dots, n\}$ can be generated by making at most two transpositions between visits.
- **103.** $[M32]$ Show that all even permutations of $\{1, \dots, n\}$ can be generated by successive *rotations of three consecutive elements*.
- **► 104.** $[M22]$ A permutation $a_1 \dots a_n$ of $\{1, \dots, n\}$ is *well-balanced* if
$$\sum_{k=1}^n k a_k = \sum_{k=1}^n (n + 1 - k)a_k.$$
  For example, $3142$ is well-balanced when $n = 4$.
  - a) Prove that no permutation is well-balanced when $n \bmod 4 = 2$.
  - b) Prove that if $a_1 \dots a_n$ is well-balanced, so are its reversal $a_n \dots a_1$, its complement $(n + 1 - a_1)\dots(n + 1 - a_n)$, and its inverse $a'_1 \dots a'_n$.
  - c) Determine the number of well-balanced permutations for small values of $n$.
- **► 105.** $[26]$ A *weak order* is a relation $\preceq$ that is transitive ($x \preceq y$ and $y \preceq z$ implies $x \preceq z$) and complete ($x \preceq y$ or $y \preceq x$ always holds). We can write $x \equiv y$ if $x \preceq y$ and $y \preceq x$; $x \prec y$ if $x \preceq y$ and $y \not\preceq x$. There are thirteen weak orders on three elements $\{1, 2, 3\}$, namely
$$\begin{gathered}
1 \equiv 2 \equiv 3,\quad 1 \equiv 2 \prec 3,\quad 1 \prec 2 \equiv 3,\quad 1 \prec 2 \prec 3,\quad 1 \equiv 3 \prec 2,\quad 1 \prec 3 \prec 2, \\
2 \prec 1 \equiv 3,\quad 2 \prec 1 \prec 3,\quad 2 \equiv 3 \prec 1,\quad 2 \prec 3 \prec 1,\quad 3 \prec 1 \equiv 2,\quad 3 \prec 1 \prec 2,\quad 3 \prec 2 \prec 1.
\end{gathered}$$
  - a) Explain how to generate all weak orders of $\{1, \dots, n\}$ systematically, as sequences of digits separated by the symbols $\equiv$ or $\prec$.
  - b) A weak order can also be represented as a sequence $a_1 \dots a_n$ where $a_j = k$ if $j$ is preceded by $k$ $\prec$ signs. For example, the thirteen weak orders on $\{1, 2, 3\}$ are respectively $000$, $001$, $011$, $012$, $010$, $021$, $101$, $102$, $100$, $201$, $110$, $120$, $210$ in this form. Find a simple way to generate all such sequences of length $n$.
- **106.** $[M40]$ Can exercise 105(b) be solved with a Gray-like code?
- **► 107.** $[30]$ (John H. Conway, 1973.) To play the solitaire game of "topswops," start by shuffling a pack of $n$ cards labeled $\{1, \dots, n\}$ and place them face up in a pile. Then if the top card is $k > 1$, deal out the top $k$ cards and put them back on top of the pile, thereby changing the permutation from $a_1 \dots a_n$ to $a_k \dots a_1 a_{k+1} \dots a_n$. Continue until the top card is $1$. For example, the 7-step sequence
$$31452 \to 41352 \to 53142 \to 24135 \to 42135 \to 31245 \to 21345 \to 12345$$
  might occur when $n = 5$. What is the longest sequence possible when $n = 13$?
- **108.** $[M27]$ If the longest $n$-card game of topswops has length $f(n)$, prove that $f(n) \le F_{n+1} - 1$.
- **109.** $[M47]$ Find good upper and lower bounds on the topswops function $f(n)$.
- **► 110.** $[25]$ Find all permutations $a_0 \dots a_9$ of $\{0, \dots, 9\}$ such that
$$\begin{aligned}
\{a_0, a_2, a_3, a_7\} &= \{2, 5, 7, 8\}, \qquad & \{a_1, a_4, a_5\} &= \{0, 3, 6\}, \\
\{a_1, a_3, a_7, a_8\} &= \{3, 4, 5, 7\}, \qquad & \{a_0, a_3, a_4\} &= \{0, 7, 8\}.
\end{aligned}$$
  Also suggest an algorithm for solving large problems of this type.
- **► 111.** $[M25]$ Several permutation-oriented analogs of de Bruijn cycles have been proposed. The simplest and nicest of these is the notion of a *universal cycle of permutations*, introduced by B. W. Jackson in *Discrete Math.* **117** (1993), 141–150, namely a cycle of $n!$ digits such that each permutation of $\{1, \dots, n\}$ occurs exactly once as a block

<!-- [Vol. 4A | Book Page 355 | PDF Page 372] -->
<a id="page-355"></a>

  of $n - 1$ consecutive digits (with its redundant final element suppressed). For example, $(121323)$ is a universal cycle of permutations for $n = 3$, and it is essentially unique.

  Prove that universal cycles of permutations exist for all $n \ge 2$. What is the lexicographically smallest one when $n = 4$?
- **► 112.** $[M30]$ (A. Williams, 2007.) Continuing exercise 111, construct *explicit* cycles:
  - a) Show that a universal cycle of permutations is equivalent to a Hamiltonian cycle on the Cayley graph with two generators $\rho = (1\;2\;\dots\;n{-}1)$ and $\sigma = (1\;2\;\dots\;n)$.
  - b) Prove that any Hamiltonian path in that graph is actually a Hamiltonian cycle.
  - c) Find such a path of the form $\sigma^2 \rho^{n-3} \alpha_1 \dots \sigma^2 \rho^{n-3} \alpha_{(n-1)!}$, $\alpha_j \in \{\rho, \sigma\}$, for $n \ge 3$.
- **113.** $[HM43]$ Exactly how many universal cycles exist, for permutations of $\le 9$ objects?