<!-- [Vol. 3 | Book Page 409 | PDF Page 420] -->

# 6.2. SEARCHING BY COMPARISON OF KEYS

IN THIS SECTION we shall discuss search methods that are based on a linear ordering of the keys, such as alphabetic order or numeric order. After comparing the given argument $K$ to a key $K_i$ in the table, the search continues in three different ways, depending on whether $K < K_i$, $K = K_i$, or $K > K_i$. The sequential search methods of Section 6.1 were essentially limited to a two-way decision ($K = K_i$ versus $K \ne K_i$), but if we free ourselves from the restriction of sequential access we are able to make effective use of an order relation.

## 6.2.1. Searching an Ordered Table

What would you do if someone handed you a large telephone directory and told you to find the name of the person whose number is 795-6841? There is no better way to tackle this problem than to use the sequential methods of Section 6.1. (Well, you might try to dial the number and talk to the person who answers; or you might know how to obtain a special directory that is sorted by number instead of by name.) The point is that it is much easier to find an entry by the party's name, instead of by number, although the telephone directory contains all the information necessary in both cases. When a large file must be searched, sequential scanning is almost out of the question, but an ordering relation simplifies the job enormously.

With so many sorting methods at our disposal (Chapter 5), we will have little difficulty rearranging a file into order so that it may be searched conveniently. Of course, if we need to search the table only once, a sequential search would be faster than to do a complete sort of the file; but if we need to make repeated searches in the same file, we are better off having it in order. Therefore in this section we shall concentrate on methods that are appropriate for searching a table whose keys satisfy
$$K_1 < K_2 < \cdots < K_N,$$
assuming that we can easily access the key in any given position. After comparing $K$ to $K_i$ in such a table, we have either
$$\begin{aligned}
&\bullet K < K_i \qquad [R_i, R_{i+1}, \ldots, R_N \text{ are eliminated from consideration}]; \\
\text{or}\quad &\bullet K = K_i \qquad [\text{the search is done}]; \\
\text{or}\quad &\bullet K > K_i \qquad [R_1, R_2, \ldots, R_i \text{ are eliminated from consideration}].
\end{aligned}$$
In each of these three cases, substantial progress has been made, unless $i$ is near one of the ends of the table; this is why the ordering leads to an efficient algorithm.

**Binary search.** Perhaps the first such method that suggests itself is to start by comparing $K$ to the middle key in the table; the result of this probe tells which half of the table should be searched next, and the same procedure can be used again, comparing $K$ to the middle key of the selected half, etc. After at most about $\lg N$ comparisons, we will have found the key or we will have established

<!-- [Vol. 3 | Book Page 410 | PDF Page 421] -->

![Fig. 3. Binary search.](../../assets/vol3/fig_06_03_binary_search.png)

**Fig. 3.** Binary search.

that it is not present. This procedure is sometimes known as "logarithmic search" or "bisection," but it is most commonly called *binary search*.

Although the basic idea of binary search is comparatively straightforward, the details can be surprisingly tricky, and many good programmers have done it wrong the first few times they tried. One of the most popular correct forms of the algorithm makes use of two pointers, $l$ and $u$, that indicate the current lower and upper limits for the search, as follows:

**Algorithm B** (*Binary search*). Given a table of records $R_1 R_2 \ldots R_N$ whose keys are in increasing order $K_1 < K_2 < \cdots < K_N$, this algorithm searches for a given argument $K$.

- **B1.** [Initialize.] Set $l \leftarrow 1$, $u \leftarrow N$.
- **B2.** [Get midpoint.] (At this point we know that if $K$ is in the table, it satisfies $K_l \le K \le K_u$. A more precise statement of the situation appears in exercise 1 below.) If $u < l$, the algorithm terminates unsuccessfully. Otherwise, set $i \leftarrow \lfloor(l + u)/2\rfloor$, the approximate midpoint of the relevant table area.
- **B3.** [Compare.] If $K < K_i$, go to B4; if $K > K_i$, go to B5; and if $K = K_i$, the algorithm terminates successfully.
- **B4.** [Adjust $u$.] Set $u \leftarrow i - 1$ and return to B2.
- **B5.** [Adjust $l$.] Set $l \leftarrow i + 1$ and return to B2. $\quad\blacksquare$

Figure 4 illustrates two cases of this binary search algorithm: first to search for the argument $653$, which is present in the table, and then to search for $400$, which is absent. The brackets indicate $l$ and $u$, and the underlined key represents $K_i$. In both examples the search terminates after making four comparisons.

<!-- [Vol. 3 | Book Page 411 | PDF Page 422] -->

**a) Searching for 653:**
$$\begin{array}{r@{\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;}l}
[ & 061 & 087 & 154 & 170 & 275 & 426 & 503 & \underline{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & ] \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509\;[512 & 612 & 653 & \underline{677} & 703 & 765 & 897 & 908 & ] \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509\;[512 & \underline{612} & 653] & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & [\underline{653}] & 677 & 703 & 765 & 897 & 908 &
\end{array}$$

**b) Searching for 400:**
$$\begin{array}{r@{\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;\;}l@{\;}l}
[ & 061 & 087 & 154 & 170 & 275 & 426 & 503 & \underline{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & ] \\
[ & 061 & 087 & 154 & \underline{170} & 275 & 426 & 503] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170\;[275 & \underline{426} & 503] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170\;[\underline{275}] & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & \\
  & 061 & 087 & 154 & 170 & 275]\;[426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 &
\end{array}$$

**Fig. 4.** Examples of binary search.

**Program B** (*Binary search*). As in the programs of Section 6.1, we assume here that $K_i$ is a full-word key appearing in location $\text{KEY} + i$. The following code uses $\text{rI1} \equiv l$, $\text{rI2} \equiv u$, $\text{rI3} \equiv i$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `1` | $1$ | **B1.** *Initialize.* $l \leftarrow 1$. |
| *02* | | `ENT2` | `N` | $1$ | $u \leftarrow N$. |
| *03* | | `JMP` | `2F` | $1$ | To B2. |
| *04* | `5H` | `JE` | `SUCCESS` | $C1$ | Jump if $K = K_i$. |
| *05* | | `ENT1` | `1,3` | $C1 - S$ | **B5.** *Adjust $l$.* $l \leftarrow i + 1$. |
| *06* | `2H` | `ENTA` | `0,1` | $C + 1 - S$ | **B2.** *Get midpoint.* |
| *07* | | `INCA` | `0,2` | $C + 1 - S$ | $\text{rA} \leftarrow l + u$. |
| *08* | | `SRB` | `1` | $C + 1 - S$ | $\text{rA} \leftarrow \lfloor\text{rA}/2\rfloor$. (rX changes too.) |
| *09* | | `STA` | `TEMP` | $C + 1 - S$ | |
| *10* | | `CMP1` | `TEMP` | $C + 1 - S$ | |
| *11* | | `JG` | `FAILURE` | $C + 1 - S$ | Jump if $u < l$. |
| *12* | | `LD3` | `TEMP` | $C$ | $i \leftarrow \text{midpoint}$. |
| *13* | `3H` | `LDA` | `K` | $C$ | **B3.** *Compare.* |
| *14* | | `CMPA` | `KEY,3` | $C$ | |
| *15* | | `JGE` | `5B` | $C$ | Jump if $K \ge K_i$. |
| *16* | | `ENT2` | `-1,3` | $C2$ | **B4.** *Adjust $u$.* $u \leftarrow i - 1$. |
| *17* | | `JMP` | `2B` | $C2$ | To B2. $\quad\blacksquare$ |

This procedure doesn't blend with MIX quite as smoothly as the other algorithms we have seen, because MIX does not allow much arithmetic in index registers. The running time is $(18C - 10S + 12)u$, where $C = C1 + C2$ is the number of comparisons made (the number of times step B3 is performed), and $S = [\text{outcome is successful}]$. The operation on line 08 of this program is "shift right binary 1," which is legitimate only on binary versions of MIX; for general byte size, this instruction should be replaced by "`MUL =1//2+1=`", increasing the running time to $(26C - 18S + 20)u$.

**A tree representation.** In order to really understand what is happening in Algorithm B, our best bet is to think of the procedure as a binary decision tree, as shown in Fig. 5 for the case $N = 16$.

<!-- [Vol. 3 | Book Page 412 | PDF Page 423] -->

![Fig. 5. A comparison tree that corresponds to binary search when N = 16.](../../assets/vol3/fig_06_05_binary_search_tree_16.png)

**Fig. 5.** A comparison tree that corresponds to binary search when $N = 16$.

When $N$ is $16$, the first comparison made by the algorithm is $K : K_8$; this is represented by the root node $\textcircled{\scriptsize 8}$ in the figure. Then if $K < K_8$, the algorithm follows the left subtree, comparing $K$ to $K_4$; similarly if $K > K_8$, the right subtree is used. An unsuccessful search will lead to one of the external square nodes numbered $\boxed{0}$ through $\boxed{N}$; for example, we reach node $\boxed{6}$ if and only if $K_6 < K < K_7$.

The binary tree corresponding to a binary search on $N$ records can be constructed as follows: If $N = 0$, the tree is simply $\boxed{0}$. Otherwise the root node is
$$\textcircled{$\lceil N/2 \rceil$}\,,$$
the left subtree is the corresponding binary tree with $\lceil N/2 \rceil - 1$ nodes, and the right subtree is the corresponding binary tree with $\lfloor N/2 \rfloor$ nodes and with all node numbers increased by $\lceil N/2 \rceil$.

In an analogous fashion, *any* algorithm for searching an ordered table of length $N$ by means of comparisons can be represented as an $N$-node binary tree in which the nodes are labeled with the numbers $1$ to $N$ (unless the algorithm makes redundant comparisons). Conversely, any binary tree corresponds to a valid method for searching an ordered table; we simply label the nodes
$$\boxed{0} \quad \textcircled{\scriptsize 1} \quad \boxed{1} \quad \textcircled{\scriptsize 2} \quad \boxed{2} \quad \ldots \quad \boxed{N-1} \quad \textcircled{\scriptsize $N$} \quad \boxed{N}\tag{1}$$
in symmetric order, from left to right.

If the search argument input to Algorithm B is $K_{10}$, the algorithm makes the comparisons $K > K_8$, $K < K_{12}$, $K = K_{10}$. This corresponds to the path from the root to $\textcircled{\scriptsize 10}$ in Fig. 5. Similarly, the behavior of Algorithm B on other keys corresponds to the other paths leading from the root of the tree. The method of constructing the binary trees corresponding to Algorithm B therefore makes it easy to prove the following result by induction on $N$:

**Theorem B.** *If $2^{k-1} \le N < 2^k$, a successful search using Algorithm B requires $(\min 1, \max k)$ comparisons. If $N = 2^k - 1$, an unsuccessful search requires*

<!-- [Vol. 3 | Book Page 413 | PDF Page 424] -->
*$k$ comparisons; and if $2^{k-1} \le N < 2^k - 1$, an unsuccessful search requires either $k - 1$ or $k$ comparisons.* $\quad\blacksquare$

**Further analysis of binary search.** (Nonmathematical readers should skip to Eq. (4).) The tree representation shows us also how to compute the *average* number of comparisons in a simple way. Let $C_N$ be the average number of comparisons in a successful search, assuming that each of the $N$ keys is an equally likely argument; and let $C'_N$ be the average number of comparisons in an *unsuccessful* search, assuming that each of the $N + 1$ intervals between and outside the extreme values of the keys is equally likely. Then we have
$$C_N = 1 + \frac{\text{internal path length of tree}}{N}, \qquad C'_N = \frac{\text{external path length of tree}}{N + 1},$$
by the definition of internal and external path length. We saw in Eq. 2.3.4.5–(3) that the external path length is always $2N$ more than the internal path length. Hence there is a rather unexpected relationship between $C_N$ and $C'_N$:
$$C_N = \left(1 + \frac{1}{N}\right) C'_N - 1.\tag{2}$$
This formula, which is due to T. N. Hibbard [*JACM* **9** (1962), 16–17], holds for all search methods that correspond to binary trees; in other words, it holds for all methods that are based on nonredundant comparisons. The variance of successful-search comparisons can also be expressed in terms of the corresponding variance for unsuccessful searches (see exercise 25).

From the formulas above we can see that the "best" way to search by comparisons is one whose tree has minimum external path length, over all binary trees with $N$ internal nodes. Fortunately it can be proved that *Algorithm B is optimum* in this sense, for all $N$; for we have seen (exercise 5.3.1–20) that a binary tree has minimum path length if and only if its external nodes all occur on at most two adjacent levels. It follows that the external path length of the tree corresponding to Algorithm B is
$$(N + 1)\big(\lfloor\lg N\rfloor + 2\big) - 2^{\lfloor\lg N\rfloor + 1}.\tag{3}$$
(See Eq. 5.3.1–(34).) From this formula and (2) we can compute the exact average number of comparisons, assuming that all search arguments are equally probable.
$$\begin{array}{r@{\;=\;}cccccccccccccccc}
N   & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\[3pt]
C_N & 1 & 1\frac{1}{2} & 1\frac{2}{3} & 2 & 2\frac{1}{5} & 2\frac{2}{6} & 2\frac{3}{7} & 2\frac{5}{8} & 2\frac{7}{9} & 2\frac{9}{10} & 3 & 3\frac{1}{12} & 3\frac{2}{13} & 3\frac{3}{14} & 3\frac{4}{15} & 3\frac{6}{16} \\[4pt]
C'_N & 1 & 1\frac{2}{3} & 2 & 2\frac{2}{5} & 2\frac{4}{6} & 2\frac{6}{7} & 3 & 3\frac{2}{9} & 3\frac{4}{10} & 3\frac{6}{11} & 3\frac{8}{12} & 3\frac{10}{13} & 3\frac{12}{14} & 3\frac{14}{15} & 4 & 4\frac{2}{17}
\end{array}$$
In general, if $k = \lfloor\lg N\rfloor$, we have
$$\begin{aligned}
C_N &= k + 1 - (2^{k+1} - k - 2)/N &= \lg N - 1 + \epsilon + (k + 2)/N, \\
C'_N &= k + 2 - 2^{k+1}/(N + 1) &= \lg(N + 1) + \epsilon'
\end{aligned}\tag{4}$$
where $0 \le \epsilon, \epsilon' < 0.0861$; see Eq. 5.3.1–(35).

<!-- [Vol. 3 | Book Page 414 | PDF Page 425] -->

To summarize: Algorithm B never makes more than $\lfloor\lg N\rfloor + 1$ comparisons, and it makes about $\lg N - 1$ comparisons in an average successful search. No search method based on comparisons can do better than this. The average running time of Program B is approximately
$$\begin{aligned}
(18\lg N - 16)u &\qquad\text{for a successful search,} \\
(18\lg N + 12)u &\qquad\text{for an unsuccessful search,}
\end{aligned}\tag{5}$$
if we assume that all outcomes of the search are equally likely.

**An important variation.** Instead of using three pointers $l$, $i$ and $u$ in the search, it is tempting to use only two, namely the current position $i$ and its rate of change, $\delta$; after each unequal comparison, we could then set $i \leftarrow i \pm \delta$ and $\delta \leftarrow \delta/2$ (approximately). It is possible to do this, but only if extreme care is paid to the details, as in the following algorithm. Simpler approaches are doomed to failure!

**Algorithm U** (*Uniform binary search*). Given a table of records $R_1, R_2, \ldots, R_N$ whose keys are in increasing order $K_1 < K_2 < \cdots < K_N$, this algorithm searches for a given argument $K$. If $N$ is even, the algorithm will sometimes refer to a dummy key $K_0$ that should be set to $-\infty$ (or any value less than $K$). We assume that $N \ge 1$.

- **U1.** [Initialize.] Set $i \leftarrow \lceil N/2 \rceil$, $m \leftarrow \lfloor N/2 \rfloor$.
- **U2.** [Compare.] If $K < K_i$, go to U3; if $K > K_i$, go to U4; and if $K = K_i$, the algorithm terminates successfully.
- **U3.** [Decrease $i$.] (We have pinpointed the search to an interval that contains either $m$ or $m - 1$ records; $i$ points just to the right of this interval.) If $m = 0$, the algorithm terminates unsuccessfully. Otherwise set $i \leftarrow i - \lceil m/2 \rceil$; then set $m \leftarrow \lfloor m/2 \rfloor$ and return to U2.
- **U4.** [Increase $i$.] (We have pinpointed the search to an interval that contains either $m$ or $m - 1$ records; $i$ points just to the left of this interval.) If $m = 0$, the algorithm terminates unsuccessfully. Otherwise set $i \leftarrow i + \lceil m/2 \rceil$; then set $m \leftarrow \lfloor m/2 \rfloor$ and return to U2. $\quad\blacksquare$

Figure 6 shows the corresponding binary tree for the search, when $N = 10$. In an unsuccessful search, the algorithm may make a redundant comparison just before termination; those nodes are shaded in the figure. We may call the search process *uniform* because the difference between the number of a node on level $l$ and the number of its ancestor on level $l - 1$ has a constant value $\delta$ for all nodes on level $l$.

The theory underlying Algorithm U can be understood as follows: Suppose that we have an interval of length $n - 1$ to search; a comparison with the middle element (for $n$ even) or with one of the two middle elements (for $n$ odd) leaves us with two intervals of lengths $\lfloor n/2 \rfloor - 1$ and $\lceil n/2 \rceil - 1$. After repeating this process $k$ times, we obtain $2^k$ intervals, of which the smallest has length $\lfloor n/2^k \rfloor - 1$ and the largest has length $\lceil n/2^k \rceil - 1$. Hence the lengths of two intervals at the same

<!-- [Vol. 3 | Book Page 415 | PDF Page 426] -->

![Fig. 6. The comparison tree for a "uniform" binary search, when N = 10.](../../assets/vol3/fig_06_06_uniform_binary_search_tree_10.png)

**Fig. 6.** The comparison tree for a "uniform" binary search, when $N = 10$.

level differ by at most unity; this makes it possible to choose an appropriate "middle" element, without keeping track of the exact lengths.

The principal advantage of Algorithm U is that we need not maintain the value of $m$ at all; we need only refer to a short table of the various $\delta$ to use at each level of the tree. Thus the algorithm reduces to the following procedure, which is equally good on binary or decimal computers:

**Algorithm C** (*Uniform binary search*). This algorithm is just like Algorithm U, but it uses an auxiliary table in place of the calculations involving $m$. The table entries are
$$\text{DELTA}[j] = \left\lfloor \frac{N + 2^{j-1}}{2^j} \right\rfloor, \qquad \text{for } 1 \le j \le \lfloor\lg N\rfloor + 2.\tag{6}$$

- **C1.** [Initialize.] Set $i \leftarrow \text{DELTA}[1]$, $j \leftarrow 2$.
- **C2.** [Compare.] If $K < K_i$, go to C3; if $K > K_i$, go to C4; and if $K = K_i$, the algorithm terminates successfully.
- **C3.** [Decrease $i$.] If $\text{DELTA}[j] = 0$, the algorithm terminates unsuccessfully. Otherwise, set $i \leftarrow i - \text{DELTA}[j]$, $j \leftarrow j + 1$, and go to C2.
- **C4.** [Increase $i$.] If $\text{DELTA}[j] = 0$, the algorithm terminates unsuccessfully. Otherwise, set $i \leftarrow i + \text{DELTA}[j]$, $j \leftarrow j + 1$, and go to C2. $\quad\blacksquare$

Exercise 8 proves that this algorithm refers to the artificial key $K_0 = -\infty$ only when $N$ is even.

**Program C** (*Uniform binary search*). This program does the same job as Program B, using Algorithm C with $\text{rA} \equiv K$, $\text{rI1} \equiv i$, $\text{rI2} \equiv j$, $\text{rI3} \equiv \text{DELTA}[j]$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N+1/2` | $1$ | **C1.** *Initialize.* $i \leftarrow \lfloor(N + 1)/2\rfloor$. |
| *02* | | `ENT2` | `2` | $1$ | $j \leftarrow 2$. |
| *03* | | `LDA` | `K` | $1$ | |
| *04* | | `JMP` | `2F` | $1$ | |
| *05* | `3H` | `JE` | `SUCCESS` | $C1$ | Jump if $K = K_i$. |
| *06* | | `J3Z` | `FAILURE` | $C1 - S$ | Jump if $\text{DELTA}[j] = 0$. |
| *07* | | `DEC1` | `0,3` | $C1 - S - A$ | **C3.** *Decrease $i$.* |

<!-- [Vol. 3 | Book Page 416 | PDF Page 427] -->

![Fig. 7. The comparison tree for Shar's almost uniform search, when N = 10.](../../assets/vol3/fig_06_07_shar_almost_uniform_tree_10.png)

**Fig. 7.** The comparison tree for Shar's almost uniform search, when $N = 10$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *08* | `5H` | `INC2` | `1` | $C - 1$ | $j \leftarrow j + 1$. |
| *09* | `2H` | `LD3` | `DELTA,2` | $C$ | **C2.** *Compare.* |
| *10* | | `CMPA` | `KEY,1` | $C$ | |
| *11* | | `JLE` | `3B` | $C$ | Jump if $K \le K_i$. |
| *12* | | `INC1` | `0,3` | $C2$ | **C4.** *Increase $i$.* |
| *13* | | `J3NZ` | `5B` | $C2$ | Jump if $\text{DELTA}[j] \ne 0$. |
| *14* | `FAILURE` | `EQU` | `*` | $1 - S$ | Exit if not in table. $\quad\blacksquare$ |

In a successful search, this algorithm corresponds to a binary tree with the same internal path length as the tree of Algorithm B, so the average number of comparisons $C_N$ is the same as before. In an unsuccessful search, Algorithm C always makes exactly $\lfloor\lg N\rfloor + 1$ comparisons. The total running time of Program C is not quite symmetrical between left and right branches, since C1 is weighted more heavily than C2, but exercise 11 shows that we have $K < K_i$ roughly as often as $K > K_i$; hence Program C takes approximately
$$\begin{aligned}
(8.5\lg N - 6)u &\qquad\text{for a successful search,} \\
(8.5\lfloor\lg N\rfloor + 12)u &\qquad\text{for an unsuccessful search.}
\end{aligned}\tag{7}$$
This is more than twice as fast as Program B, without using any special properties of binary computers, even though the running times (5) for Program B assume that MIX has a "shift right binary" instruction.

Another modification of binary search, suggested in 1971 by L. E. Shar, will be still faster on some computers, because it is uniform after the first step, and it requires no table. The first step is to compare $K$ with $K_i$, where $i = 2^k$, $k = \lfloor\lg N\rfloor$. If $K < K_i$, we use a uniform search with the $\delta$'s equal to $2^{k-1}, 2^{k-2}, \ldots, 1, 0$. On the other hand, if $K > K_i$ we reset $i$ to $i' = N + 1 - 2^l$, where $l = \lceil\lg(N - 2^k + 1)\rceil$, and pretend that the first comparison was actually $K > K_{i'}$, using a uniform search with the $\delta$'s equal to $2^{l-1}, 2^{l-2}, \ldots, 1, 0$.

Shar's method is illustrated for $N = 10$ in Fig. 7. Like the previous algorithms, it never makes more than $\lfloor\lg N\rfloor + 1$ comparisons; hence it makes at most one more than the minimum possible average number of comparisons, in spite of the fact that it occasionally goes through several redundant steps in succession (see exercise 12).

<!-- [Vol. 3 | Book Page 417 | PDF Page 428] -->

![Fig. 8. The Fibonacci tree of order 6.](../../assets/vol3/fig_06_08_fibonacci_tree_order_6.png)

**Fig. 8.** The Fibonacci tree of order $6$.

Still another modification of binary search, which increases the speed of *all* the methods above when $N$ is extremely large, is discussed in exercise 23. See also exercise 24, for a method that is faster yet.

***Fibonaccian search.** In the polyphase merge we have seen that the Fibonacci numbers can play a role analogous to the powers of $2$. A similar phenomenon occurs in searching, where Fibonacci numbers provide us with an alternative to binary search. The resulting method is preferable on some computers, because it involves only addition and subtraction, not division by $2$. The procedure we are about to discuss should be distinguished from an important numerical procedure called "Fibonacci search," which is used to locate the maximum of a unimodal function [see *Fibonacci Quarterly* **4** (1966), 265–269]; the similarity of names has led to some confusion.

The Fibonaccian search technique looks very mysterious at first glance, if we simply take the program and try to explain what is happening; it seems to work by magic. But the mystery disappears as soon as the corresponding search tree is displayed. Therefore we shall begin our study of the method by looking at *Fibonacci trees*.

Figure 8 shows the Fibonacci tree of order $6$. It looks somewhat more like a real-life shrub than the other trees we have been considering, perhaps because many natural processes satisfy a Fibonacci law. In general, the Fibonacci tree of order $k$ has $F_{k+1} - 1$ internal (circular) nodes and $F_{k+1}$ external (square) nodes, and it is constructed as follows:

- If $k = 0$ or $k = 1$, the tree is simply $\boxed{0}$.
- If $k \ge 2$, the root is $F_k$; the left subtree is the Fibonacci tree of order $k - 1$; and the right subtree is the Fibonacci tree of order $k - 2$ with all numbers increased by $F_k$.

Except for the external nodes, the numbers on the two children of each internal node differ from their parent's number by the same amount, and this amount

<!-- [Vol. 3 | Book Page 418 | PDF Page 429] -->
is a Fibonacci number. For example, $5 = 8 - F_4$ and $11 = 8 + F_4$ in Fig. 8. When the difference is $F_j$, the corresponding Fibonacci difference for the next branch on the left is $F_{j-1}$, while on the right it skips down to $F_{j-2}$. For example, $3 = 5 - F_3$ while $10 = 11 - F_2$.

If we combine these observations with an appropriate mechanism for recognizing the external nodes, we arrive at the following method:

**Algorithm F** (*Fibonaccian search*). Given a table of records $R_1 R_2 \ldots R_N$ whose keys are in increasing order $K_1 < K_2 < \cdots < K_N$, this algorithm searches for a given argument $K$.

For convenience in description, we assume that $N + 1$ is a perfect Fibonacci number, $F_{k+1}$. It is not difficult to make the method work for arbitrary $N$, if a suitable initialization is provided (see exercise 14).

- **F1.** [Initialize.] Set $i \leftarrow F_k$, $p \leftarrow F_{k-1}$, $q \leftarrow F_{k-2}$. (Throughout the algorithm, $p$ and $q$ will be consecutive Fibonacci numbers.)
- **F2.** [Compare.] If $K < K_i$, go to step F3; if $K > K_i$, go to F4; and if $K = K_i$, the algorithm terminates successfully.
- **F3.** [Decrease $i$.] If $q = 0$, the algorithm terminates unsuccessfully. Otherwise set $i \leftarrow i - q$, and set $(p, q) \leftarrow (q, p - q)$; then return to F2.
- **F4.** [Increase $i$.] If $p = 1$, the algorithm terminates unsuccessfully. Otherwise set $i \leftarrow i + q$, $p \leftarrow p - q$, then $q \leftarrow q - p$, and return to F2. $\quad\blacksquare$

The following MIX implementation gains speed by making two copies of the inner loop, one in which $p$ is in rI2 and $q$ in rI3, and one in which the registers are reversed; this simplifies step F3. In fact, the program actually keeps $p - 1$ and $q - 1$ in the registers, instead of $p$ and $q$, in order to simplify the test "$p = 1$?" in step F4.

**Program F** (*Fibonaccian search*). We follow the previous conventions, with $\text{rA} \equiv K$, $\text{rI1} \equiv i$, $(\text{rI2 or rI3}) \equiv p - 1$, $(\text{rI3 or rI2}) \equiv q - 1$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **F1.** *Initialize.* |
| *02* | | `ENT1` | $F_k$ | $1$ | $i \leftarrow F_k$. |
| *03* | | `ENT2` | $F_{k-1}-1$ | $1$ | $p \leftarrow F_{k-1}$. |
| *04* | | `ENT3` | $F_{k-2}-1$ | $1$ | $q \leftarrow F_{k-2}$. |
| *05* | | `JMP` | `F2A` | $1$ | To step F2. |
| *06* | `F4A` | `INC1` | `1,3` | $C2 - S - A$ | **F4.** *Increase $i$.* $i \leftarrow i + q$. |
| *07* | | `DEC2` | `1,3` | $C2 - S - A$ | $p \leftarrow p - q$. |
| *08* | | `DEC3` | `1,2` | $C2 - S - A$ | $q \leftarrow q - p$. |
| *09* | `F2A` | `CMPA` | `KEY,1` | $C$ | **F2.** *Compare.* |
| *10* | | `JL` | `F3A` | $C$ | To F3 if $K < K_i$. |
| *11* | | `JE` | `SUCCESS` | $C2$ | Exit if $K = K_i$. |
| *12* | | `J2NZ` | `F4A` | $C2 - S$ | To F4 if $p \ne 1$. |
| *13* | | `JMP` | `FAILURE` | $A$ | Exit if not in table. |
| *14* | `F3A` | `DEC1` | `1,3` | $C1$ | **F3.** *Decrease $i$.* $i \leftarrow i - q$. |
| *15* | | `DEC2` | `1,3` | $C1$ | $p \leftarrow p - q$. |
| *16* | | `J3NN` | `F2B` | $C1$ | Swap registers if $q > 0$. |
| *17* | | `JMP` | `FAILURE` | $1 - S - A$ | Exit if not in table. |

<!-- [Vol. 3 | Book Page 419 | PDF Page 430] -->

| Line | Loc | Op | Address | Comment |
| :--- | :--- | :--- | :--- | :--- |
| *18* | `F4B` | `INC1` | `1,2` | (Lines 18–29 are parallel to 06–17.) |
| *19* | | `DEC3` | `1,2` | |
| *20* | | `DEC2` | `1,3` | |
| *21* | `F2B` | `CMPA` | `KEY,1` | |
| *22* | | `JL` | `F3B` | |
| *23* | | `JE` | `SUCCESS` | |
| *24* | | `J3NZ` | `F4B` | |
| *25* | | `JMP` | `FAILURE` | |
| *26* | `F3B` | `DEC1` | `1,2` | |
| *27* | | `DEC3` | `1,2` | |
| *28* | | `J2NN` | `F2A` | |
| *29* | | `JMP` | `FAILURE` | $\quad\blacksquare$ |

The running time of this program is analyzed in exercise 18. Figure 8 shows, and the analysis proves, that a left branch is taken somewhat more often than a right branch. Let $C$, $C1$, and $(C2 - S)$ be the respective number of times steps F2, F3, and F4 are performed. Then we have
$$\begin{aligned}
C &= (\text{ave}\quad \phi k/\sqrt{5} + O(1), & \max\;\; & k - 1), \\
C1 &= (\text{ave}\quad k/\sqrt{5} + O(1), & \max\;\; & k - 1), \\
C2 - S &= (\text{ave}\;\; \phi^{-1}k/\sqrt{5} + O(1), & \max\;\; & \lfloor k/2 \rfloor).
\end{aligned}\tag{8}$$
Thus the left branch is taken about $\phi \approx 1.618$ times as often as the right branch (a fact that we might have guessed, since each probe divides the remaining interval into two parts, with the left part about $\phi$ times as large as the right). The total average running time of Program F therefore comes to approximately
$$\tfrac{1}{5}\big((18 + 4\phi)k + 31 - 26\phi\big)u \approx (7.050\lg N + 1.08)u\tag{9}$$
for a successful search, plus $(9 - 3\phi)u \approx 4.15u$ for an unsuccessful search. This is faster than Program C, although the worst case running time (roughly $8.6\lg N$) is slightly slower.

**Interpolation search.** Let's forget computers for a moment, and consider how people actually carry out a search. Sometimes everyday life provides us with clues that lead to good algorithms.

Imagine yourself looking up a word in a dictionary. You probably *don't* begin by looking first at the middle page, then looking at the $1/4$ or $3/4$ point, etc., as in a binary search. It's even less likely that you use a Fibonaccian search!

If the word you want starts with the letter A, you probably begin near the front of the dictionary. In fact, many dictionaries have thumb indexes that show the starting page or the middle page for the words beginning with a fixed letter. This thumb-index technique can readily be adapted to computers, and it will speed up the search; such algorithms are explored in Section 6.3.

Yet even after the initial point of search has been found, your actions still are not much like the methods we have discussed. If you notice that the desired word is alphabetically much greater than the words on the page being examined, you will turn over a fairly large chunk of pages before making the next reference.

<!-- [Vol. 3 | Book Page 420 | PDF Page 431] -->
This is quite different from the algorithms above, which make no distinction between "much greater" and "slightly greater."

Such considerations suggest an algorithm that might be called *interpolation search*: When we know that $K$ lies between $K_l$ and $K_u$, we can choose the next probe to be about $(K - K_l)/(K_u - K_l)$ of the way between $l$ and $u$, assuming that the keys are numeric and that they increase in a roughly constant manner throughout the interval.

Interpolation search is asymptotically superior to binary search. One step of binary search essentially reduces the amount of uncertainty from $n$ to $\frac{1}{2}n$, while one step of interpolation search essentially reduces it to $\sqrt{n}$, when the keys in the table are randomly distributed. Hence interpolation search takes about $\lg\lg N$ steps, on the average, to reduce the uncertainty from $N$ to $2$. (See exercise 22.)

However, computer simulation experiments show that interpolation search does not decrease the number of comparisons enough to compensate for the extra computing time involved, unless the table is rather large. Typical files aren't sufficiently random, and the difference between $\lg\lg N$ and $\lg N$ is not substantial unless $N$ exceeds, say, $2^{16} = 65{,}536$. Interpolation search is most successful in the early stages of searching a large possibly external file; after the range has been narrowed down, binary search finishes things off more quickly. (Note that dictionary lookup by hand is essentially an external, not an internal, search. We shall discuss external searching later.)

**History and bibliography.** The earliest known example of a long list of items that was sorted into order to facilitate searching is the remarkable Babylonian reciprocal table of Inakibit-Anu, dating from about 200 B.C. This clay tablet contains more than 100 pairs of values, which appear to be the beginning of a list of approximately 500 multiple-precision sexagesimal numbers and their reciprocals, sorted into lexicographic order. For example, the list included the following sequence of entries:
$$\begin{array}{l@{\qquad\qquad}l}
01\;\;13\;\;09\;\;34\;\;29\;\;08\;\;08\;\;53\;\;20 & 49\;\;12\;\;27 \\
01\;\;13\;\;14\;\;31\;\;52\;\;30 & 49\;\;09\;\;07\;\;12 \\
01\;\;13\;\;43\;\;40\;\;48 & 48\;\;49\;\;41\;\;15 \\
01\;\;13\;\;48\;\;40\;\;30 & 48\;\;46\;\;22\;\;59\;\;25\;\;25\;\;55\;\;33\;\;20 \\
01\;\;14\;\;04\;\;26\;\;40 & 48\;\;36
\end{array}$$
The task of sorting 500 entries like this, given the technology available at that time, must have been phenomenal. [See D. E. Knuth, *Selected Papers on Computer Science* (Cambridge Univ. Press, 1996), Chapter 11, for further details.]

It is fairly natural to sort numerical values into order, but an order relation between letters or words does not suggest itself so readily. Yet a collating sequence for individual letters was present already in the most ancient alphabets. For example, many of the Biblical psalms have verses that follow a strict alphabetic sequence, the first verse starting with aleph, the second with beth, etc.; this was an aid to memory. Eventually the standard sequence of letters was used by Semitic and Greek peoples to denote numerals; for example, $\alpha, \beta, \gamma$ stood for $1, 2, 3,$ respectively.

<!-- [Vol. 3 | Book Page 421 | PDF Page 432] -->

The use of alphabetic order for entire words seems to be a much later invention; it is something we might think is obvious, yet it has to be taught to children, and at some point in history it was necessary to teach it to adults. Several lists from about 300 B.C. have been found on the Aegean Islands, giving the names of people in certain religious cults; these lists have been alphabetized, but only by the first letter, thus representing only the first pass of a left-to-right radix sort. Some Greek papyri from the years A.D. 134–135 contain fragments of ledgers that show the names of taxpayers alphabetized by the first two letters. Apollonius Sophista used alphabetic order on the first two letters, and often on subsequent letters, in his lengthy concordance of Homer's poetry (first century A.D.). A few examples of more perfect alphabetization are known, notably Galen's *Hippocratic Glosses* (c. 200), but they are very rare. Words were arranged by their first letter only in the *Etymologiarum* of St. Isidorus (c. 630, Book x); and the *Corpus Glossary* (c. 725) used only the first two letters of each word. The latter two works were perhaps the largest nonnumerical files of data to be compiled during the Middle Ages.

It is not until Giovanni di Genoa's *Catholicon* (1286) that we find a specific description of true alphabetical order. In his preface, Giovanni explained that
$$\begin{aligned}
\textit{amo} &\qquad\text{precedes}\qquad & \textit{bibo} \\
\textit{abeo} &\qquad\text{precedes}\qquad & \textit{adeo} \\
\textit{amatus} &\qquad\text{precedes}\qquad & \textit{amor} \\
\textit{imprudens} &\qquad\text{precedes}\qquad & \textit{impudens} \\
\textit{iusticia} &\qquad\text{precedes}\qquad & \textit{iustus} \\
\textit{polisintheton} &\qquad\text{precedes}\qquad & \textit{polissenus}
\end{aligned}$$
(thereby giving examples of situations in which the ordering is determined by the 1st, 2nd, $\ldots,$ 6th letters), "and so in like manner." He remarked that strenuous effort was required to devise these rules. "I beg of you, therefore, good reader, do not scorn this great labor of mine and this order as something worthless."

A detailed study of the development of alphabetic order, up to the time printing was invented, has been made by Lloyd W. Daly [*Collection Latomus* **90** (1967), 100 pages]. He found some interesting old manuscripts that were evidently used as worksheets while sorting words by their first letters (see pages 89–90 of his monograph).

The first dictionary of English, Robert Cawdrey's *Table Alphabeticall* (London, 1604), contains the following instructions:

> Nowe if the word, which thou art desirous to finde, beginne with (a) then looke in the beginning of this Table, but if with (v) looke towards the end. Againe, if thy word beginne with (ca) looke in the beginning of the letter (c) but if with (cu) then looke toward the end of that letter. And so of all the rest. &c.

Cawdrey seems to have been teaching *himself* how to alphabetize as he prepared his dictionary; numerous misplaced words appear on the first few pages, but the alphabetic order in the last part is not as bad.

<!-- [Vol. 3 | Book Page 422 | PDF Page 433] -->

Binary search was first mentioned by John Mauchly, in what was perhaps the first published discussion of nonnumerical programming methods [*Theory and Techniques for the Design of Electronic Digital Computers*, edited by G. W. Patterson, **1** (1946), 9.7–9.8; **3** (1946), 22.8–22.9]. The method became well known to programmers, but nobody seems to have worked out the details of what should be done when $N$ does not have the special form $2^n - 1$. [See A. D. Booth, *Nature* **176** (1955), 565; A. I. Dumey, *Computers and Automation* **5** (December 1956), 7, where binary search is called "Twenty Questions"; Daniel D. McCracken, *Digital Computer Programming* (Wiley, 1957), 201–203; and M. Halpern, *CACM* **1**, 1 (February 1958), 1–3.]

D. H. Lehmer [*Proc. Symp. Appl. Math.* **10** (1960), 180–181] was apparently the first to publish a binary search algorithm that works for all $N$. The next step was taken by H. Bottenbruch [*JACM* **9** (1962), 214], who presented an interesting variation of Algorithm B that avoids a separate test for equality until the very end: Using
$$i \leftarrow \lceil(l + u)/2\rceil$$
instead of $i \leftarrow \lfloor(l + u)/2\rfloor$ in step B2, he set $l \leftarrow i$ whenever $K \ge K_i$; then $u - l$ decreases at every step. Eventually, when $l = u$, we have $K_l \le K < K_{l+1}$, and we can test whether or not the search was successful by making one more comparison. (He assumed that $K \ge K_1$ initially.) This idea speeds up the inner loop slightly on many computers, and the same principle can be used with all of the algorithms we have discussed in this section; but a successful search will require about one more iteration, on the average, because of (2). Since the inner loop is performed only about $\lg N$ times, this tradeoff between an extra iteration and a faster loop does not save time unless $n$ is extremely large. (See exercise 23.) On the other hand Bottenbruch's algorithm will find the rightmost occurrence of a given key when the table contains duplicates, and this property is occasionally important.

K. E. Iverson [*A Programming Language* (Wiley, 1962), 141] gave the procedure of Algorithm B, but without considering the possibility of an unsuccessful search. D. E. Knuth [*CACM* **6** (1963), 556–558] presented Algorithm B as an example used with an automated flowcharting system. The uniform binary search, Algorithm C, was suggested to the author by A. K. Chandra of Stanford University in 1971.

Fibonaccian searching was invented by David E. Ferguson [*CACM* **3** (1960), 648]. Binary trees similar to Fibonacci trees appeared in the pioneering work of the Norwegian mathematician Axel Thue as early as 1910 (see exercise 28). A Fibonacci tree without labels was also exhibited as a curiosity in the first edition of Hugo Steinhaus's popular book *Mathematical Snapshots* (New York: Stechert, 1938), page 28; he drew it upside down and made it look like a real tree, with right branches twice as long as left branches so that all the leaves would occur at the same level.

Interpolation searching was suggested by W. W. Peterson [*IBM J. Res. & Devel.* **1** (1957), 131–132]. A correct analysis of its average behavior was not discovered until many years later (see exercise 22).

<!-- [Vol. 3 | Book Page 423 | PDF Page 434] -->

### EXERCISES

► **1.** [*21*] Prove that if $u < l$ in step B2 of the binary search, we have $u = l - 1$ and $K_u < K < K_l$. (Assume by convention that $K_0 = -\infty$ and $K_{N+1} = +\infty$, although these artificial keys are never really used by the algorithm so they need not be present in the actual table.)

► **2.** [*22*] Would Algorithm B still work properly when $K$ is present in the table if we (a) changed step B5 to "$l \leftarrow i$" instead of "$l \leftarrow i + 1$"? (b) changed step B4 to "$u \leftarrow i$" instead of "$u \leftarrow i - 1$"? (c) made both of these changes?

**3.** [*15*] What searching method corresponds to the tree ![Tree](../../assets/vol3/ex_06_2_1_03_tree.png) ?

What is the average number of comparisons made in a successful search? in an unsuccessful search?

**4.** [*20*] If a search using Program 6.1S (sequential search) takes exactly $638$ units of time, how long does it take with Program B (binary search)?

**5.** [*M24*] For what values of $N$ is Program B actually *slower* than a sequential search (Program $6.1\text{Q}'$) on the average, assuming that the search is successful?

**6.** [*28*] (K. E. Iverson.) Exercise 5 suggests that it would be best to have a hybrid method, changing from binary search to sequential search when the remaining interval has length less than some judiciously chosen value. Write an efficient MIX program for such a search and determine the best changeover value.

► **7.** [*M22*] Would Algorithm U still work properly if we changed step U1 so that
- **a)** both $i$ and $m$ are set equal to $\lfloor N/2 \rfloor$?
- **b)** both $i$ and $m$ are set equal to $\lceil N/2 \rceil$?
[*Hint:* Suppose the first step were "Set $i \leftarrow 0$, $m \leftarrow N$ (or $N + 1$), go to U4."]

**8.** [*M20*] Let $\delta_j = \text{DELTA}[j]$ be the $j$th increment in Algorithm C, as defined in (6).
- **a)** What is the sum $\sum_{j=0}^{\lfloor\lg N\rfloor + 2} \delta_j$?
- **b)** What are the minimum and maximum values of $i$ that can occur in step C2?

**9.** [*20*] Is there any value of $N > 1$ for which Algorithm B and C are exactly equivalent, in the sense that they will both perform the same sequence of comparisons for all search arguments?

**10.** [*21*] Explain how to write a MIX program for Algorithm C containing approximately $7\lg N$ instructions and having a running time of about $4.5\lg N$ units.

**11.** [*M26*] Find exact formulas for the average values of $C1$, $C2$, and $A$ in the frequency analysis of Program C, as a function of $N$ and $S$.

**12.** [*20*] Draw the binary search tree corresponding to Shar's method when $N = 12$.

**13.** [*M24*] Tabulate the average number of comparisons made by Shar's method, for $1 \le N \le 16$, considering both successful and unsuccessful searches.

**14.** [*21*] Explain how to extend Algorithm F so that it will apply for all $N \ge 1$.

**15.** [*M19*] For what values of $k$ does the Fibonacci tree of order $k$ define an optimal search procedure, in the sense that the fewest comparisons are made on the average?

<!-- [Vol. 3 | Book Page 424 | PDF Page 435] -->

**16.** [*21*] Figure 9 shows the lineal chart of the rabbits in Fibonacci's original rabbit problem (see Section 1.2.8). Is there a simple relationship between this and the Fibonacci tree discussed in the text?

![Fig. 9. Pairs of rabbits breeding by Fibonacci's rule.](../../assets/vol3/fig_06_09_fibonacci_rabbits.png)

**Fig. 9.** Pairs of rabbits breeding by Fibonacci's rule.

**17.** [*M21*] From exercise 1.2.8–34 (or exercise 5.4.2–10) we know that every positive integer $n$ has a unique representation as a sum of Fibonacci numbers
$$n = F_{a_1} + F_{a_2} + \cdots + F_{a_r},$$
where $r \ge 1$, $a_j \ge a_{j+1} + 2$ for $1 \le j < r$, and $a_r \ge 2$. Prove that in the Fibonacci tree of order $k$, the path from the root to node $\textcircled{\scriptsize $n$}$ has length $k + 1 - r - a_r$.

**18.** [*M30*] Find exact formulas for the average values of $C1$, $C2$, and $A$ in the frequency analysis of Program F, as a function of $k$, $F_k$, $F_{k+1}$, and $S$.

**19.** [*M42*] Carry out a detailed analysis of the average running time of the algorithm suggested in exercise 14.

**20.** [*M22*] The number of comparisons required in a binary search is approximately $\log_2 N$, and in the Fibonaccian search it is roughly $(\phi/\sqrt{5})\log_\phi N$. The purpose of this exercise is to show that these formulas are special cases of a more general result.

Let $p$ and $q$ be positive numbers with $p + q = 1$. Consider a search algorithm that, given a table of $N$ numbers in increasing order, starts by comparing the argument with the $(pN)$th key, and iterates this procedure on the smaller blocks. (The binary search has $p = q = 1/2$; the Fibonacci search has $p = 1/\phi$, $q = 1/\phi^2$.)

If $C(N)$ denotes the average number of comparisons required to search a table of size $N$, it approximately satisfies the relations
$$C(1) = 0; \qquad C(N) = 1 + pC(pN) + qC(qN) \quad \text{for } N > 1.$$
This happens because there is probability $p$ (roughly) that the search reduces to a $pN$-element search, and probability $q$ that it reduces to a $qN$-element search, after the first comparison. When $N$ is large, we may ignore the small-order effect caused by the fact that $pN$ and $qN$ aren't exactly integers.
- **a)** Show that $C(N) = \log_b N$ satisfies these relations exactly, for a certain choice of $b$. For binary and Fibonaccian search, this value of $b$ agrees with the formulas derived earlier.
- **b)** Consider the following argument: "With probability $p$, the size of the interval being scanned in this algorithm is divided by $1/p$; with probability $q$, the interval size is divided by $1/q$. Therefore the interval is divided by $p \cdot (1/p) + q \cdot (1/q) = 2$ on the average, so the algorithm is exactly as good as the binary search, regardless of $p$ and $q$." Is there anything wrong with this reasoning?

<!-- [Vol. 3 | Book Page 425 | PDF Page 436] -->

**21.** [*20*] Draw the binary tree corresponding to interpolation search when $N = 10$.

**22.** [*M41*] (A. C. Yao and F. F. Yao.) Show that an appropriate formulation of interpolation search requires asymptotically $\lg\lg N$ comparisons, on the average, when applied to $N$ independent uniform random keys that have been sorted. Furthermore *all* search algorithms on such tables must make asymptotically $\lg\lg N$ comparisons, on the average.

► **23.** [*25*] The binary search algorithm of H. Bottenbruch, mentioned at the close of this section, avoids testing for equality until the very end of the search. (During the algorithm we know that $K_l \le K < K_{u+1}$, and the case of equality is not examined until $l = u$.) Such a trick would make Program B run a little bit faster for large $N$, since the "`JE`" instruction could be removed from the inner loop. (However, the idea wouldn't really be practical since $\lg N$ is always rather small; we would need $N > 2^{66}$ in order to compensate for the extra work necessary on a successful search, because the running time $(18\lg N - 16)u$ of (5) is "decreased" to $(17.5\lg N + 17)u$!)

Show that *every* search algorithm corresponding to a binary tree can be adapted to a search algorithm that uses two-way branching ($<$ versus $\ge$) at the internal nodes of the tree, in place of the three-way branching ($<$, $=$, or $>$) used in the text's discussion. In particular, show how to modify Algorithm C in this way.

► **24.** [*23*] We have seen in Sections 2.3.4.5 and 5.2.3 that the complete binary tree is a convenient way to represent a minimum-path-length tree in consecutive locations. Devise an efficient search method based on this representation. [*Hint:* Is it possible to use multiplication by $2$ instead of division by $2$ in a binary search?]

► **25.** [*M25*] Suppose that a binary tree has $a_k$ internal nodes and $b_k$ external nodes on level $k$, for $k = 0, 1, \ldots.$ (The root is at level zero.) Thus in Fig. 8 we have $(a_0, a_1, \ldots, a_5) = (1, 2, 4, 4, 1, 0)$ and $(b_0, b_1, \ldots, b_5) = (0, 0, 0, 4, 7, 2)$.
- **a)** Show that a simple algebraic relationship holds between the generating functions $A(z) = \sum_k a_k z^k$ and $B(z) = \sum_k b_k z^k$.
- **b)** The probability distribution for a successful search in a binary tree has the generating function $g(z) = zA(z)/N$, and for an unsuccessful search the generating function is $h(z) = B(z)/(N + 1)$. (Thus in the text's notation we have $C_N = \operatorname{mean}(g)$, $C'_N = \operatorname{mean}(h)$, and Eq. (2) gives a relation between these quantities.) Find a relation between $\operatorname{var}(g)$ and $\operatorname{var}(h)$.

**26.** [*22*] Show that Fibonacci trees are related to polyphase merge sorting on three tapes.

**27.** [*M30*] (H. S. Stone and John Linn.) Consider a search process that uses $k$ processors simultaneously and that is based solely on comparisons of keys. Thus at every step of the search, $k$ indices $i_1, \ldots, i_k$ are specified, and we perform $k$ simultaneous comparisons; if $K = K_{i_j}$ for some $j$, the search terminates successfully, otherwise the search proceeds to the next step based on the $2^k$ possible outcomes $K < K_{i_j}$ or $K > K_{i_j}$, for $1 \le j \le k$.

Prove that such a process must always take at least approximately $\log_{k+1} N$ steps on the average, as $N \to \infty$, assuming that each key of the table is equally likely as a search argument. (Hence the potential increase in speed over $1$-processor binary search is only a factor of $\lg(k + 1)$, not the factor of $k$ we might expect. In this sense it is more efficient to assign each processor to a different, independent search problem, instead of making them cooperate on a single search.)

<!-- [Vol. 3 | Book Page 426 | PDF Page 437] -->

**28.** [*M23*] Define *Thue trees* $T_n$ by means of algebraic expressions in a binary operator $*$ as follows: $T_0(x) = x * x$, $T_1(x) = x$, $T_{n+2}(x) = T_{n+1}(x) * T_n(x)$.
- **a)** The number of leaves of $T_n$ is the number of occurrences of $x$ when $T_n(x)$ is written out in full. Express this number in terms of Fibonacci numbers.
- **b)** Prove that if the binary operator $*$ satisfies the axiom
  $$\big((x * x) * x\big) * \big((x * x) * x\big) = x,$$
  then $T_m\big(T_n(x)\big) = T_{m+n-1}(x)$ for all $m \ge 0$ and $n \ge 1$.

► **29.** [*22*] (Paul Feldman, 1975.) Instead of assuming that $K_1 < K_2 < \cdots < K_N$, assume only that $K_{p(1)} < K_{p(2)} < \cdots < K_{p(N)}$ where the permutation $p(1)p(2)\ldots p(N)$ is an involution, and $p(j) = j$ for all even values of $j$. Show that we can locate any given key $K$, or determine that $K$ is not present, by making at most $2\lfloor\lg N\rfloor + 1$ comparisons.

**30.** [*27*] (*Involution coding.*) Using the idea of the previous exercise, find a way to arrange $N$ distinct keys in such a way that their relative order implicitly encodes an arbitrarily given array of $t$-bit numbers $x_1, x_2, \ldots, x_m$, when $m \le N/4 + 1 - 2^t$. With your arrangement it should be possible to determine the leading $k$ bits of $x_j$ by making only $k$ comparisons, for any given $j$, as well as to look up an arbitrary key with $\le 2\lfloor\lg N\rfloor + 1$ comparisons. (This result is used in theoretical studies of data structures that are asymptotically efficient in both time and space.)
