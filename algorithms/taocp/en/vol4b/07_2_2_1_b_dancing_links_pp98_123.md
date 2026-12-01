<!-- [Vol. 4B | Book Page 98 | PDF Page 118] -->
<a id="page-98"></a>

  otherwise $\text{commit}(p, j)$ and set $p \leftarrow p + 1$. (This loop covers or commits the items $\ne i$ in the option that contains $x_l$.) Set $l \leftarrow l + 1$ and return to M2.
- **M7.** [Try again.] Set $p \leftarrow x_l - 1$, and do the following steps while $p \ne x_l$: Set $j \leftarrow \texttt{TOP}(p)$; if $j \le 0$, set $p \leftarrow \texttt{DLINK}(p)$; otherwise if $j \le N_1$, set $\texttt{BOUND}(j) \leftarrow \texttt{BOUND}(j) + 1$, $p \leftarrow p - 1$, and $\text{uncover}'(j)$ if $\texttt{BOUND}(j)$ is now $1$; otherwise $\text{uncommit}(p, j)$ and set $p \leftarrow p - 1$. (This loop uncovers or uncommits the items $\ne i$ in the option that contains $x_l$, using the reverse order.) Set $x_l \leftarrow \texttt{DLINK}(x_l)$ and return to M5.
- **M8.** [Restore $i$.] If $\texttt{BOUND}(i) = \texttt{SLACK}(i) = 0$, uncover item $i$ using (52). Otherwise call $\text{untweak}(l)$ (see (71)), or $\text{untweak}'(l)$ if $\texttt{BOUND}(i) = 0$. Set $\texttt{BOUND}(i) \leftarrow \texttt{BOUND}(i) + 1$.
- **M9.** [Leave level $l$.] Terminate if $l = 0$. Otherwise set $l \leftarrow l - 1$. If $x_l \le N$, set $i \leftarrow x_l$, $p \leftarrow \texttt{LLINK}(i)$, $q \leftarrow \texttt{RLINK}(i)$, $\texttt{RLINK}(p) \leftarrow \texttt{LLINK}(q) \leftarrow i$, and go to M8. (That reactivates $i$.) Otherwise set $i \leftarrow \texttt{TOP}(x_l)$ and go to M7. $\blacksquare$

#### \*Analysis of Algorithm X

Now let's get quantitative, and see what we can actually *prove* about the running time of these algorithms.

For simplicity, we'll ignore color constraints and look only at Algorithm X, as it finds all solutions to an exact cover problem, where the problem is specified in terms of an $M \times N$ matrix $A$ of $0$s and $1$s such as (5).

We'll assume that the problem is *strict*, in the sense that no two rows of the matrix are identical, and no two columns of the matrix are identical. For if two or more rows or columns are equal, we need keep only one of them; it's easy to relate all solutions of the original problem $A$ to the solutions of this reduced problem $A'$. (See exercise 179.)

Our first goal will be to find an upper bound on the number of nodes in the search tree, as a function of the number of rows of $A$ (the number of options). This upper bound grows exponentially, because the exact cover problem can have lots of solutions; but we'll see that it can't actually be extremely large.

For this purpose we'll define the *doomsday function* $D(n)$, which will have the property that the search tree for every strict exact cover problem with $n$ options has at most $D(n)$ nodes, when Algorithm X uses the MRV heuristic in step X3.

The search tree has a root node labeled with the original matrix $A$, and its other nodes are defined recursively: When a node at level $l$ is labeled with a subproblem for which step X3 makes a $t$-way branch, that node has $t$ subtrees, whose roots are labeled by the reduced problem that remains after step X4 has covered item $i$ and after step X5 has optionally covered one or more other items $j$, for $t$ different choices of $x_l$.

Here, for example, is the complete search tree when $A$ is the matrix of (5):

![Complete search tree when A is the matrix of (5)](../../assets/vol4b/fig_7_2_2_1_p98_tree.png)

<!-- [Vol. 4B | Book Page 99 | PDF Page 119] -->
<a id="page-99"></a>

(Each matrix and submatrix in this diagram has been framed with a light-gray border. The node at bottom left illustrates a $0 \times 1$ submatrix, where the algorithm had to backtrack because it had no way to cover the remaining column. The node at bottom right illustrates a $0 \times 0$ submatrix, which happens to be a solution to the $1 \times 2$ problem above it.) We can, if we like, *reduce* all of the submatrices by eliminating repeated columns, although Algorithm X doesn't do this; then we get *strict* exact cover problems at every node of the search tree:

![Search tree with reduced strict submatrices (73)](../../assets/vol4b/eq_7_2_2_1_73.png)

$$\tag{73}$$

A $t$-way branch implies that the matrix $A$ has a certain structure. We know that there's some column, say $i_1 = i$, that has $1$ in exactly $t$ rows, say $o_1$, $\dots$, $o_t$, and that *every* column contains at least $t$ $1$s. When we branch on row $o_p$, for $1 \le p \le t$, the reduced problem that defines the $p$th subtree will retain all but $s_p$ of the rows of $A$, where $s_p$ is the number of rows that intersect $o_p$. We can order the rows so that $s_1 \le \cdots \le s_t$. For example, in (73) we have $t = 2$ and $s_1 = s_2 = 4$.

A nice thing now happens: There's always a unique index $0 \le t' \le t$ such that
$$s_p \;=\; t + p - 1, \qquad \text{for } 1 \le p \le t'. \tag{74}$$
That is, either $s_1 > t$ and $t' = 0$; or $s_1 = t$ and $t' = 1$ and either ($t = 1$ or $s_2 > t + 1$); or $s_1 = t$ and $s_2 = t + 1$ and $t' = 2$ and either ($t = 2$ or $s_3 > t + 2$); or $\dots$; or $s_1 = t$ and $s_2 = t + 1$ and $\dots$ and $s_t = 2t - 1$ and $t' = t$.

Suppose, for example, that $t = 4$ and $s_1 = 4$; we must prove that $s_2 \ge 5$. Since $s_1 = 4$, row $o_1$ doesn't intersect any rows except $\{o_1, \dots, o_t\}$; consequently option $o_1$ consists of the *single* item ‘$i_1$’. Hence option $o_2$ must contain at least two items, ‘$i_1\ i_2\ \dots$’, otherwise the problem wouldn't be strict. This new item appears in at least $4$ options, however, one of which is different from $o_1$. Option $o_2$ therefore intersects $5$ or more options (including itself). QED.

Similarly, if $t = 4$ and $s_1 = 4$ and $s_2 = 5$, exercise 180 proves that $s_3 \ge 6$, and indeed it proves that even more is true. For example, if $t = t' = 4$, so that $(s_1, s_2, s_3, s_4) = (4, 5, 6, 7)$ as demanded by (74), exercise 180 proves the existence of options $o_5$, $o_6$, $o_7$ that have a particularly simple form:
$$\begin{gathered}
o_1 = \text{‘}i_1\text{’}; \quad o_2 = \text{‘}i_1\ i_2\text{’}; \quad o_3 = \text{‘}i_1\ i_2\ i_3\text{’}; \quad o_4 = \text{‘}i_1\ i_2\ i_3\ i_4\text{’}; \\
o_5 = \text{‘}i_2\ i_3\ i_4\ \dots\text{’}; \quad o_6 = \text{‘}i_3\ i_4\ \dots\text{’}; \quad o_7 = \text{‘}i_4\ \dots\text{’}.
\end{gathered} \tag{75}$$

Okay, we're ready now to construct the promised "doomsday function" $D(n)$. It starts out very tame,
$$D(0) \;=\; D(1) \;=\; 1; \tag{76}$$
and for convenience we set $D(n) = -\infty$ if $n < 0$. When $n \ge 2$ the definition is
$$D(n) = \max \bigl\{ d(n, t, t') \bigm| 1 \le t < n \text{ and } 0 \le t' \le t \bigr\}, \tag{77}$$

<!-- [Vol. 4B | Book Page 100 | PDF Page 120] -->
<a id="page-100"></a>

where $d(n, t, t')$ is an upper bound for the size of the search tree over all $n$-option strict exact cover problems whose parameters (74) are $t$ and $t'$. One such bound,
$$d(n, t, 0) \;=\; 1 + t \cdot D(n - t - 1), \tag{78}$$
handles the case $t' = 0$, because the search tree in that case is a $t$-way branch

![Search tree for t-way branch with t' = 0 (79)](../../assets/vol4b/eq_7_2_2_1_79.png)

$$\tag{79}$$

and each subproblem $A_p$ has at most $n - t - 1$ options.

The formula for $t' > 0$ is more intricate, and less obvious:
$$d(n, t, t') \;=\; t' + t' \cdot D(n - t - t' + 1) + (t - t') \cdot D(n - t - t' - 1), \quad \text{if } 1 \le t' \le t. \tag{80}$$
It can be justified by the structure theory of exercise 180, using the fact that each of the first $t' - 1$ branches is immediately followed by a 1-way branch. For example, the search tree looks like this when $t = 5$ and $t' = 3$:

![Search tree when t = 5 and t' = 3 (81)](../../assets/vol4b/eq_7_2_2_1_81.png)

$$\tag{81}$$

Here $A_1'$ is the only way to cover $i_2$ in $A_1$, and $A_2'$ is the only way to cover $i_3$ in $A_2$. The strict problems $A_1'$, $A_2'$, and $A_3$ have at most $n - 7$ options; $A_4$ and $A_5$ have at most $n - 9$. Therefore (81) has at most $3 + 3D(n - 7) + 2D(n - 9)$ nodes.

With an easy computer program, (76), (78), and (80) lead to the values

$$\begin{array}{r@{\;=\;}cccccccccccccccccccccc}
n & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 \\
D(n) & 1 & 1 & 2 & 4 & 5 & 6 & 10 & 13 & 17 & 22 & 31 & 41 & 53 & 69 & 94 & 125 & 165 & 213 & 283 & 377 & 501 & 661
\end{array}$$

and it turns out that the maximum is attained *uniquely* when $t = 4$ and $t' = 0$, for all $n \ge 19$. Hence we have $D(n) = 1 + 4D(n - 5)$ for all sufficiently large $n$; and in fact exercise 181 exhibits a simple formula that expresses $D(n)$ exactly.

**Theorem E.** *The search tree of a strict exact cover problem with $n$ options has $O(4^{n/5}) = O(1.31951^n)$ nodes; it might have as many as $\Omega(7^{n/8}) = \Omega(1.27537^n)$.*

*Proof.* The upper bound follows from exercise 181; the lower bound follows from the family of problems in exercise 182. $\blacksquare$

[David Eppstein presented this theorem to the author as a birthday greeting(!); see `11011110.github.io/blog/2008/01/10/analyzing-algorithm-x.html`.]

<!-- [Vol. 4B | Book Page 101 | PDF Page 121] -->
<a id="page-101"></a>

So far we've simply been analyzing the number of nodes in Algorithm X's search tree. But some nodes might cost much more than others, because they might remove unusually many options from the currently active lists.

Therefore let's probe deeper, by studying the number of *updates* that Algorithm X makes to its data structures, namely the number of times that it uses operation (1) to remove an element from a doubly linked list. (This is also the number of times that it will eventually use operation (2) to *restore* an element.) More precisely, the number of updates is the number of times $\text{cover}(i)$ is called, plus the number of times that $\text{hide}(p)$ sets $\texttt{LEN}(x) \leftarrow \texttt{LEN}(x) - 1$. (See (12) and (13).) The total running time of Algorithm X, measured in mems, usually turns out to be roughly $13$ times the total number of updates that it makes.

It's instructive to analyze the number of updates that are made when solving the "extreme" exact cover problems, which arise when there are $n$ items and $2^n - 1$ options: Such problems have the most solutions and the most data, because *every* nonempty subset of the items is an option. The solutions to these extreme problems are precisely the *set partitions*—the $\varpi_n$ possible ways to partition the items into disjoint blocks, which we studied in Section 7.2.1.5. For example, when $n = 3$ the options are ‘$1$’, ‘$2$’, ‘$1\ 2$’, ‘$3$’, ‘$1\ 3$’, ‘$2\ 3$’, ‘$1\ 2\ 3$’, and there are $\varpi_3 = 5$ solutions: ‘$1$’, ‘$2$’, ‘$3$’; ‘$1$’, ‘$2\ 3$’; ‘$1\ 2$’, ‘$3$’; ‘$1\ 3$’, ‘$2$’; ‘$1\ 2\ 3$’.

Any given item can be covered in $2^{n-1}$ ways; and if we cover it with an option of size $k$, we're left with the extreme problem on the remaining $n - k$ items. Algorithm X therefore advances $2^{n-1}$ times from level $0$ to level $1$, after which it essentially calls itself recursively. And at level $0$ it performs a certain number of updates, say $v_n$, regardless of what strategy is used in step X3 to choose an item for branching. Therefore it makes a total of $x_n$ updates, where
$$x_n \;=\; v_n + \binom{n - 1}{0} x_{n-1} + \binom{n - 1}{1} x_{n-2} + \cdots + \binom{n - 1}{n - 1} x_0. \tag{82}$$

The solution to this recurrence is $x_0 = v_0$, $x_1 = v_0 + v_1$, $x_2 = 2v_0 + v_1 + v_2$, and in general $x_n = \sum_{k=0}^n a_{nk} v_k$, where the matrix $(a_{nk})$ is
$$\left(\begin{array}{ccccccc}
1 & 0 & 0 & 0 & 0 & 0 & 0 \dots \\
1 & 1 & 0 & 0 & 0 & 0 & 0 \dots \\
2 & 1 & 1 & 0 & 0 & 0 & 0 \dots \\
5 & 3 & 1 & 1 & 0 & 0 & 0 \dots \\
15 & 9 & 4 & 1 & 1 & 0 & 0 \dots \\
52 & 31 & 14 & 5 & 1 & 1 & 0 \dots \\
203 & 121 & 54 & 20 & 6 & 1 & 1 \dots \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot
\end{array}\right)
\;=\;
\left(\begin{array}{rrrrrrr}
1 & 0 & 0 & 0 & 0 & 0 & 0 \dots \\
-1 & 1 & 0 & 0 & 0 & 0 & 0 \dots \\
-1 & -1 & 1 & 0 & 0 & 0 & 0 \dots \\
-1 & -2 & -1 & 1 & 0 & 0 & 0 \dots \\
-1 & -3 & -3 & -1 & 1 & 0 & 0 \dots \\
-1 & -4 & -6 & -4 & -1 & 1 & 0 \dots \\
-1 & -5 & -10 & -10 & -5 & -1 & 1 \dots \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot
\end{array}\right)^{-1}, \tag{83}$$
with rows and columns numbered from $0$. The numbers $a_{n0}$ in the left column, which solve (82) when $v_n = \delta_{n0}$, are the familiar Bell numbers $\varpi_n$; they enumerate the leaves in the search tree. The numbers $a_{n1}$ in the next column, which solve (82) when $v_n = \delta_{n1}$, are the Gould numbers $\widehat{\varpi}_n$; they enumerate set partitions whose last block or "tail" is a singleton, when the blocks of the partition are ordered by their least elements. In general, $a_{nk}$ for $k > 0$ is the number of set

<!-- [Vol. 4B | Book Page 102 | PDF Page 122] -->
<a id="page-102"></a>

partitions whose tail has size $k$. [See H. W. Gould and J. Quaintance, *Applicable Analysis and Discrete Mathematics* **1** (2007), 371–385.]

Exercise 186 proves that the actual number of updates at level $0$ is
$$v_n \;=\; \bigl((9n - 27) 4^n - (8n - 32) 3^n + (36n - 36) 2^n + 72 - 41 \delta_{n0}\bigr) / 72; \tag{84}$$
and exercise 187 exploits relationships between the sequences $\langle a_{nk} \rangle$ to show that
$$x_n \;=\; 22 \varpi_n + 12 \widehat{\varpi}_n - (\tfrac{2}{3} n - 1) 3^n - \tfrac{5}{2} n 2^n - 12n - 5 - 12 \delta_{n1} - 18 \delta_{n0}. \tag{85}$$
Asymptotically, $\widehat{\varpi}_n / \varpi_n$ converges rapidly to the "Euler–Gompertz constant"
$$\hat{g} = \int_0^\infty \frac{e^{-x} dx}{1 + x} = 0.59634\,73623\,23194\,07434\,10784\,99369\,27937\,60741+ \tag{86}$$
(see exercise 189). Thus $x_n \approx (22 + 12 \hat{g}) \varpi_n \approx 29.156 \varpi_n$, and we've proved that *Algorithm X performs approximately $29.156$ updates per solution to the extreme exact cover problem, on average.* That's encouraging: One might suspect that the list manipulations needed to deal with $2^n$ options of average length $n$ would cost substantially more, but the dancing-links approach turns out to be within a constant factor of Section 7.2.1.5's highly tuned methods for set partitions.

#### \*Analysis of matching problems

Among the simplest exact cover problems are the ones whose options don't contain many items. For example, a so-called X2C problem ("exact cover with 2-sets") is the special case where every option has exactly $2$ items; an X3C problem has $3$ items per option; and so on. We've seen in (30) that sudoku is an X4C problem.

Let's take a close look at the simplest case, the X2C problems. Despite their simplicity, we'll see that such problems actually include many cases of interest. Every X2C problem corresponds in an obvious way to a graph $G$, whose vertices $v$ are the items and whose edges $u \mathrel{\text{---}} v$ are the pairs of items that occur together in an option ‘$u\ v$’. In these terms the X2C problem is the classical task of finding a perfect matching, namely a set of edges that contains each vertex exactly once.

We shall study efficient algorithms for perfect matching in Section 7.5.5 below. But an interesting question faces us now, in the present section: How well does our general-purpose Algorithm X compare to the highly tuned special-purpose algorithms that have been developed especially for matching in graphs?

Suppose, for example, that $G$ is the complete graph $K_{2q+1}$. In other words, suppose that there are $n = 2q + 1$ items $\{0, 1, \dots, 2q\}$, and that there are $m = \binom{2q+1}{2} = (2q + 1)q$ options ‘$i\ j$’ for $0 \le i < j \le 2q$. This problem clearly has no solution, because we can't cover an odd number of points with 2-element sets! But Algorithm X won't know this (unless we give it a hint by factoring the problem appropriately). Thus it's interesting to see how long Algorithm X will spin its wheels before giving up on this problem.

In fact the analysis is easy: No matter what item $i$ is chosen in step X3, the algorithm will split nicely into $2q$ branches, one for each option ‘$i\ j$’ with $j \ne i$. And each of those branches will be equivalent to the matching problem on the remaining $2q - 1$ items; the remaining options will, in fact, be equivalent to the complete graph $K_{2q-1}$. Thus the search tree will have $2q$ nodes at depth $1$,

<!-- [Vol. 4B | Book Page 103 | PDF Page 123] -->
<a id="page-103"></a>

$(2q)(2q - 2)$ nodes at depth $2$, $\dots$, and $(2q)(2q - 2) \dots (2) = 2^q q!$ nodes at depth $q$. Backtracking will occur at the latter nodes, which are leaves because they correspond to impossible matching in the graph $K_1$.

How long does this process take? A closer look (see exercise 193) shows that the total number of updates to the data structure will satisfy the recurrence
$$U(2q + 1) \;=\; 1 + 2q + 4q^2 + 2q U(2q - 1), \quad \text{for } q > 0; \qquad U(1) = 1. \tag{87}$$
Consequently (see exercise 194) the number of updates needed by Algorithm X to discover that $K_{2q+1}$ has no perfect matching turns out to be less than $8.244$ times the number of leaves.

There's better news when Algorithm X is presented with the complete graph $K_{2q}$, because this problem has solutions—lots of them. Indeed, it's easy to see that $K_{2q}$ has exactly $(2q - 1)(2q - 3) \dots (3)(1) = (2q)! / (2^q q!)$ perfect matchings. For example, $K_8$ has $7 \cdot 5 \cdot 3 \cdot 1 = 105$ of them. The total number of updates in this case satisfies a recurrence similar to (87):
$$U(2q) \;=\; 1 - 2q + 4q^2 + (2q - 1) U(2q - 2), \quad \text{for } q > 0; \qquad U(0) = 0. \tag{88}$$
And exercise 194 proves that this is less than $10.054$ updates per matching found.

Armed with these facts, we can work out what happens when the graph

![Graph K_{2q+1} connected to K_{2r} via an intermediate vertex (89)](../../assets/vol4b/eq_7_2_2_1_89.png)

$$\tag{89}$$

is presented to Algorithm X. (This graph has $2q + 2r + 2$ vertices.) The result, which is revealed in exercise 195, is both instructive and bizarre.

A 2D matching problem—also called bipartite matching, and 2DM for short—is the special case of an X2C problem in which every option has the form ‘$X_j\ Y_k$’, where the items $\{X_1, \dots, X_n\}$ and $\{Y_1, \dots, Y_n\}$ are disjoint sets. Higher-dimensional matching is defined similarly; sudoku is actually a case of 4DM.

Let's round out our analyses of matching by considering the *bounded permutation problem*: "Given a sequence of positive integers $a_1 \dots a_n$, find all permutations $p_1 \dots p_n$ of $\{1, \dots, n\}$ such that $p_j \le a_j$ for $1 \le j \le n$." We can assume that $a_1 \le \cdots \le a_n$, because $p_1 \dots p_n$ is a permutation; we can also assume that $a_j \ge j$, otherwise there are no solutions; and we can assume without loss of generality that $a_n \le n$. This is easily seen to be a 2DM problem, having exactly $a_1 + \cdots + a_n$ options, namely ‘$X_j\ Y_k$’ for $1 \le j \le n$ and $1 \le k \le a_j$.

Suppose we branch first on $X_1$. Then each of the $a_1$ subproblems is easily seen to be essentially a bounded permutation problem with $n$ decreased by $1$, and with $a_1 \dots a_n$ replaced by $(a_2 - 1) \dots (a_n - 1)$. Thus a recursive analysis applies, and again we find that the dancing links algorithm does rather well. For example, if $a_j = \min(j + 1, n)$ for $1 \le j \le n$, there are $2^{n-1}$ solutions, and Algorithm X performs only about $12$ updates per solution. If $a_j = \min(2j, n)$ for $1 \le j \le n$, there are $\lfloor \frac{n+1}{2} \rfloor! \lfloor \frac{n+2}{2} \rfloor!$ solutions, and Algorithm X needs only about $4e - 1 \approx 9.87$ updates per solution. Exercise 196 has the details.

<!-- [Vol. 4B | Book Page 104 | PDF Page 124] -->
<a id="page-104"></a>

#### \*Maintaining a decent focus

Some backtrack algorithms waste time by trying to solve two or more loosely related problems at once. Consider, for example, the 2DM problem with $7$ items $\{0, 1, \dots, 6\}$ and the following $13$ options:
$$\text{‘}0\ 1\text{’},\ \text{‘}0\ 2\text{’},\ \text{‘}1\ 4\text{’},\ \text{‘}1\ 5\text{’},\ \text{‘}1\ 6\text{’},\ \text{‘}2\ 4\text{’},\ \text{‘}2\ 5\text{’},\ \text{‘}2\ 6\text{’},\ \text{‘}3\ 4\text{’},\ \text{‘}3\ 5\text{’},\ \text{‘}3\ 6\text{’},\ \text{‘}4\ 5\text{’},\ \text{‘}4\ 6\text{’}. \tag{90}$$
Algorithm X, using its MRV heuristic, will branch on item $0$, choosing either ‘$0\ 1$’ or ‘$0\ 2$’; then it will be faced with a three-way branch; and it will eventually conclude that there's no solution, after implicitly traversing a 19-node search tree,

![19-node search tree for problem (90) (91)](../../assets/vol4b/eq_7_2_2_1_91.png)

$$\tag{91}$$

We get an extreme example of bad focus if we take $n$ independent copies of problem (90), with $7n$ items $\{k0, k1, \dots, k6\}$ and $13n$ options ‘$k0\ k1$’, ‘$k0\ k2$’, $\dots$, ‘$k4\ k6$’, for $0 \le k < n$: The algorithm will begin with 2-way branches on each of $00$, $10$, $\dots$, $(n - 1)0$; then it will show that each of the $2^n$ resulting subproblems is unsolvable, making 3-way branches as it begins to study each one. Its search tree, before giving up, will have $10 \cdot 2^n - 1$ nodes. By contrast, if we had somehow forced the algorithm to keep its attention on the very first copy of (90) (the case $k = 0$), instead of using the MRV heuristic, it would have concluded that there are no solutions after backtracking through only $19$ nodes.

Similarly, the simple exact cover problem on items $\{0, 1, \dots, 5\}$ with options
$$\text{‘}0\ 1\text{’},\ \text{‘}0\ 2\text{’},\ \text{‘}1\ 3\ 4\text{’},\ \text{‘}1\ 3\ 5\text{’},\ \text{‘}1\ 4\ 5\text{’},\ \text{‘}2\ 3\ 4\text{’},\ \text{‘}2\ 3\ 4\ 5\text{’},\ \text{‘}2\ 4\ 5\text{’},\ \text{‘}3\ 4\text{’},\ \text{‘}3\ 5\text{’},\ \text{‘}4\ 5\text{’}, \tag{92}$$
has a search tree with $9$ nodes, one of which is a solution:

![9-node search tree for problem (92) (93)](../../assets/vol4b/eq_7_2_2_1_93.png)

$$\tag{93}$$

Taking $n$ independent copies of (92) gives us an exact cover problem with a unique solution, whose search tree via Algorithm X and MRV has $8 \cdot 2^n - 7$ nodes. But if the algorithm had been able to focus on one problem at a time, it would have discovered the solution with a search tree of only $8n + 1$ nodes.

From a practical standpoint, it must be admitted that the exponential behavior of these badly focused toy examples is worrisome only when $n$ is larger than $30$ or so, because $2^n$ is not scary for modern computers when $n$ is small. Still, we can see that a well-focused approach can give significant advantages. So it will be useful to understand how Algorithm X and its cousins behave in general, when the input actually consists of two independent problems.

Let's pause a minute to define the search tree precisely. Given an $m \times n$ matrix $A$ of $0$s and $1$s, the search tree $T$ of its associated exact cover problem is simply a solution node ‘$\blacksquare$’ when $n = 0$; otherwise $T$ is

![Search tree T with subtrees T_1, T_2, ..., T_d (94)](../../assets/vol4b/eq_7_2_2_1_94.png)

$$\tag{94}$$

<!-- [Vol. 4B | Book Page 105 | PDF Page 125] -->
<a id="page-105"></a>

where the item chosen for branching in step X3 has $d$ options, and $T_k$ is the search tree for the reduced problem after the items of the $k$th option have been removed. (With the MRV heuristic, $d$ is the minimum length of all active item lists, and we choose the leftmost item having this value of $d$.)

The exact cover problem that we get when trying to solve two independent problems given by matrices $A$ and $A'$ is the problem that corresponds to the direct sum $A \oplus A'$ (see Eq. 7–(40)). Therefore if $T$ and $T'$ are the corresponding search trees, we will write $T \oplus T'$ for the search tree of $A \oplus A'$, under the MRV heuristic. (That tree depends only on $T$ and $T'$, not on any other aspects of $A$ or $A'$.) If either $T$ or $T'$ is simply a solution node, the rule is simple:
$$T \oplus \blacksquare = T; \qquad \blacksquare \oplus T' = T'. \tag{95}$$
Otherwise $T$ and $T'$ have the form (94), and we have

![Recursive definition of direct sum search tree T \oplus T' (96)](../../assets/vol4b/eq_7_2_2_1_96.png)

$$\tag{96}$$

Dear reader, please work exercise 202—which is very easy!—before reading further. That exercise will help you to understand the definition of $T \oplus T'$; and you'll also see that every node of $T \oplus T'$ is associated with an ordered pair $\alpha\alpha'$, where $\alpha$ and $\alpha'$ are nodes of $T$ and $T'$, respectively. These ordered pairs are the key to the structure of $T \oplus T'$: If $\alpha$ and $\alpha'$ appear at levels $l > 0$ and $l' > 0$ of their trees, so that they are reached from the roots by the respective paths $\alpha_0 \mathrel{\text{---}} \alpha_1 \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_l = \alpha$ and $\alpha_0' \mathrel{\text{---}} \alpha_1' \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_{l'}' = \alpha'$, then the parent of $\alpha\alpha'$ in $T \oplus T'$ is either $\alpha_{l-1}\alpha'$ or $\alpha\alpha_{l'-1}'$. Consequently every ancestor $\alpha_k$ of $\alpha$ in $T$, for $0 \le k \le l$, occurs in an ancestor $\alpha_k \alpha_{k'}'$ of $\alpha\alpha'$ in $T \oplus T'$, for some $0 \le k' \le l'$.

Let $\deg(\alpha)$ be the number of children that node $\alpha$ has in a search tree, except that we define $\deg(\alpha) = \infty$ when $\alpha$ is a solution node. (Equivalently, $\deg(\alpha)$ is the minimum length of an item list, taken over all active items in the subproblem that corresponds to node $\alpha$. If $\alpha$ is a solution, there are no active items, hence the minimum is infinite.) Let's call $\alpha$ a *dominant node* if its degree exceeds the degree of all its proper ancestors. The root node is always dominant, and so is every solution node. For example, (91) has three dominant nodes, and (93) has four.

In these terms, exercise 205 proves a significant fact about direct sums:

**Lemma D.** *Every node of $T \oplus T'$ corresponds to an ordered pair $\alpha\alpha'$ of nodes belonging to $T$ and $T'$. Either $\alpha$ or $\alpha'$ is dominant in its tree, or both are.* $\blacksquare$

Lemma D is good news, focuswise, because the search trees that arise in practice tend to have comparatively few dominant nodes. In such cases the MRV heuristic manages to keep the search reasonably well focused, because $T \oplus T'$ isn't too large. For example, the search trees for Langford pairs, or for the $n$ queens problem, are "minimally dominant": Only their root nodes and their solutions dominate; elsewhere the branching degrees don't reach new heights.

<!-- [Vol. 4B | Book Page 106 | PDF Page 126] -->
<a id="page-106"></a>

![Fig. 73. A 15 x 15 square tiled with Y pentominoes](../../assets/vol4b/fig_7_2_2_1_73.png)

**Fig. 73.** A $15 \times 15$ square can be tiled with Y pentominoes, by setting up an exact cover problem with one item for each cell and one option for each placement of a Y. (To eliminate the 8-fold symmetry, only $5$ of the $40$ options for occupying the center cell were permitted.) Algorithm X's first solution, shown here, was found by branching successively on the possible ways to fill the cells marked `0`, `1`, $\dots$, `9`, `a`, $\dots$, `z`, `A`, $\dots$, `I`.

Let's look now at a non-contrived example. Figure 73 illustrates a somewhat surprising way to pack $45$ Y pentominoes into a $15 \times 15$ square. [Such tilings were first found in 1973 by J. Haselgrove, at a time when perfect Y-packings were known only for rectangles whose area was even. Her program first ruled out all rectangles of odd area less than $225$, as well as the case $9 \times 25$, before discovering a $15 \times 15$ solution. See *JRM* **7** (1974), 229.] Notice that the first eight pentominoes in Fig. 73, those marked `0` through `7`, were placed in or next to the four corners—thus flirting dangerously with the possibility that the algorithm might be trying to solve four independent problems at once! Luckily, the subsequent choices were able to gain and retain focus, because hard-to-fill cells almost always kept popping up near the recent activity. A five-way branch was needed only when placing the pentominoes marked `8`, `b`, `e`, `g`, `h`, and `C` in the solution shown.

Focus can sometimes be improved by explicitly preferring some items to others, based on their names; see the "sharp preference" heuristic of exercise 10.

Exercise 207 discusses another approach, an experimental modification of Algorithm X, which attempts to improve focus in situations like Fig. 73 by allowing a user to specify the importance of recent activity. The ideas are interesting, but so far they haven't led to any spectacular successes.

#### Exploiting local equivalence

A close look at Fig. 73 reveals another phenomenon that is often present in exact cover problems: The tiles marked `8` and `b`, near the upper right corner, form an ‘H’ shape, which could be reflected left-right to yield another valid tiling. In fact there are three other such H's in the picture; therefore Fig. 73 actually represents $2^4 = 16$ different solutions to the problem, although those solutions are "locally" equivalent.

It turns out that the $15 \times 15$ tiling problem in Fig. 73 has exactly $212$ mutually incongruent solutions, each of which can be rotated and/or reflected to make a set of eight that are congruent to each other; and each of those solutions contains at least two H's. Algorithm X needs just $92\text{ G}\mu$ to find them all. But we can do even better, because of H-equivalence: A slight extension to the options of the exact cover problem will produce only the solutions for which every ‘H’ has just one of its two forms—and so does every ‘$\text{\rotatebox{90}{H}}$’, namely every $90^\circ$ rotation of an ‘H’. (See exercise 208.) This modified problem has just $16$ solutions, which are obtained with only $26\text{ G}\mu$ of computation and compactly represent all $212$.

<!-- [Vol. 4B | Book Page 107 | PDF Page 127] -->
<a id="page-107"></a>

In general, an exact cover might contain four distinct options $\alpha$, $\beta$, $\alpha'$, $\beta'$ for which $\alpha$ and $\beta$ are disjoint, $\alpha'$ and $\beta'$ are disjoint, and
$$\alpha + \beta \;=\; \alpha' + \beta'. \tag{97}$$
(The ‘$+$’ sign here is like ‘$\cup$’; it stands for addition of binary vectors, when options are rows of a $0$–$1$ matrix.) In such cases we say that $(\alpha, \beta; \alpha', \beta')$ is a *bipair*. Whenever $(\alpha, \beta; \alpha', \beta')$ is a bipair, every solution that contains both $\alpha$ and $\beta$ leads to another solution that contains both $\alpha'$ and $\beta'$, and vice versa. Thus we can avoid considering half of all such solutions if we exclude one of those alternatives. And it's easy to do that: For example, to exclude all cases that contain both $\alpha'$ and $\beta'$, we simply introduce a new secondary item, and append it to options $\alpha'$ and $\beta'$.

To illustrate this idea, let's apply it to the unsolvable toy problem (90). That problem has many bipairs, but we'll consider only two of them,
$$(\text{‘}0\ 1\text{’}, \text{‘}2\ 4\text{’};\, \text{‘}0\ 2\text{’}, \text{‘}1\ 4\text{’}) \quad \text{and} \quad (\text{‘}0\ 1\text{’}, \text{‘}2\ 5\text{’};\, \text{‘}0\ 2\text{’}, \text{‘}1\ 5\text{’}). \tag{98}$$
To avoid solutions that contain both ‘$0\ 1$’ and ‘$2\ 4$’, as well as those that contain both ‘$0\ 2$’ and ‘$1\ 5$’, we introduce secondary items A and B, and we extend four of the options (90) to
$$\text{‘}0\ 1\ \text{A’}, \quad \text{‘}0\ 2\ \text{B’}, \quad \text{‘}1\ 5\ \text{B’}, \quad \text{‘}2\ 4\ \text{A’}. \tag{99}$$
Then the search tree (91) reduces to

![Reduced search tree after adding secondary items for bipairs (100)](../../assets/vol4b/eq_7_2_2_1_100.png)

$$\tag{100}$$

and the former focusing problems disappear.

But wait, you say. Both of the bipairs in (98) involve the options ‘$0\ 1$’ and ‘$0\ 2$’. Why is it legal to prefer different halves of those overlapping bipairs? Isn't it possible that we might "paint ourselves into a corner," if we allow ourselves to make arbitrary decisions about each of several interrelated bipairs?

That's a good question. Indeed, bad decisions *can* lead to trouble. Consider, for example, the problem of perfect matching on the complete bipartite graph $K_{3,3}$, which can be coded as an X2C with the nine options ‘$x\ X$’ for $x \in \{\texttt{x}, \texttt{y}, \texttt{z}\}$ and $X \in \{\texttt{X}, \texttt{Y}, \texttt{Z}\}$. (The problem of perfect matching on $K_{n,n}$ is equivalent to finding the permutations of $n$ elements; thus $K_{3,3}$ has $3! = 6$ perfect matchings.)

Every bipair $(\text{‘}t\ u\text{’}, \text{‘}v\ w\text{’};\, \text{‘}t\ w\text{’}, \text{‘}u\ v\text{’})$ in a perfect matching problem is equivalent to a 4-cycle $t \mathrel{\text{---}} u \mathrel{\text{---}} v \mathrel{\text{---}} w \mathrel{\text{---}} t$ in the given graph. And if we disallow the right halves of the six bipairs
$$\begin{aligned}
(\text{‘}\texttt{x}\ \texttt{Y}\text{’}, \text{‘}\texttt{y}\ \texttt{X}\text{’};\, \text{‘}\texttt{x}\ \texttt{X}\text{’}, \text{‘}\texttt{y}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{x}\ \texttt{Y}\text{’}, \text{‘}\texttt{y}\ \texttt{Z}\text{’};\, \text{‘}\texttt{x}\ \texttt{Z}\text{’}, \text{‘}\texttt{y}\ \texttt{Y}\text{’}) \\
(\text{‘}\texttt{y}\ \texttt{Y}\text{’}, \text{‘}\texttt{z}\ \texttt{X}\text{’};\, \text{‘}\texttt{y}\ \texttt{X}\text{’}, \text{‘}\texttt{z}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{y}\ \texttt{Y}\text{’}, \text{‘}\texttt{z}\ \texttt{Z}\text{’};\, \text{‘}\texttt{y}\ \texttt{Z}\text{’}, \text{‘}\texttt{z}\ \texttt{Y}\text{’}) \\
(\text{‘}\texttt{z}\ \texttt{Y}\text{’}, \text{‘}\texttt{x}\ \texttt{X}\text{’};\, \text{‘}\texttt{z}\ \texttt{X}\text{’}, \text{‘}\texttt{x}\ \texttt{Y}\text{’}) &\qquad (\text{‘}\texttt{z}\ \texttt{Y}\text{’}, \text{‘}\texttt{x}\ \texttt{Z}\text{’};\, \text{‘}\texttt{z}\ \texttt{Z}\text{’}, \text{‘}\texttt{x}\ \texttt{Y}\text{’})
\end{aligned}$$
we obtain nine options that have no solution:
$$\begin{aligned}
&\text{‘}\texttt{x}\ \texttt{X}\ \text{A’}, &\qquad &\text{‘}\texttt{y}\ \texttt{X}\ \text{B’}, &\qquad &\text{‘}\texttt{z}\ \texttt{X}\ \text{C’}, \\
&\text{‘}\texttt{x}\ \texttt{Y}\ \text{C}\ \text{D’}, &\qquad &\text{‘}\texttt{y}\ \texttt{Y}\ \text{A}\ \text{E’}, &\qquad &\text{‘}\texttt{z}\ \texttt{Y}\ \text{B}\ \text{F’}, \\
&\text{‘}\texttt{x}\ \texttt{Z}\ \text{E’}, &\qquad &\text{‘}\texttt{y}\ \texttt{Z}\ \text{F’}, &\qquad &\text{‘}\texttt{z}\ \texttt{Z}\ \text{D’}.
\end{aligned} \tag{101}$$

<!-- [Vol. 4B | Book Page 108 | PDF Page 128] -->
<a id="page-108"></a>

Fortunately, however, there's always a safe and easy way to proceed. We can assign an arbitrary (but fixed) ordering to the set of all options. Then, if for every bipair $(\alpha, \beta; \alpha', \beta')$ we always choose the half that contains $\min(\alpha, \beta, \alpha', \beta')$, the choices will be consistent.

More precisely, we can express every bipair in the canonical form
$$(\alpha, \beta; \alpha', \beta') \qquad \alpha < \beta,\ \alpha < \alpha',\text{ and }\alpha' < \beta', \tag{102}$$
with respect to any fixed ordering of the options. An exact covering is called *strong*, with respect to a set of such canonical bipairs, if its options don't include both $\alpha'$ and $\beta'$ for any bipair in that set.

**Theorem S.** *If an exact cover problem has a solution, it has a strong solution.*

*Proof.* Every solution $\Sigma$ corresponds to a binary vector $x = x_1 \dots x_M$, where $x_j = [\text{option } j \text{ is in } \Sigma]$. If $\Sigma$ isn't strong, with respect to a given set of canonical bipairs, it violates at least one of those bipairs, say $(\alpha, \beta; \alpha', \beta')$. Thus there are indices $j$, $k$, $j'$, $k'$ with $j < k$, $j < j'$, and $j' < k'$ such that $\alpha$, $\beta$, $\alpha'$, $\beta'$ are respectively the $j$th, $k$th, $j'$th, $k'$th options, and such that $x_{j'} = x_{k'} = 1$. By (97), $x_j = x_k = 0$; and we obtain another solution $\Sigma'$ by setting $x_j' \leftarrow x_k' \leftarrow 1$, $x_{j'}' \leftarrow x_{k'}' \leftarrow 0$, otherwise $x_i' = x_i$. This vector $x'$ is lexicographically greater than $x$; so we'll eventually obtain a strong solution by repeating the process. $\blacksquare$

In particular, we're allowed to exclude both ‘$0\ 1$’ and ‘$2\ 4$’, as well as both ‘$0\ 2$’ and ‘$1\ 5$’, with respect to the bipairs (98), because we can choose an ordering in which options ‘$1\ 4$’ and ‘$2\ 5$’ precede the other options ‘$0\ 1$’, ‘$0\ 2$’, ‘$1\ 5$’, ‘$2\ 4$’.

Another convenient way to make consistent choices among related bipairs is based on ordering the primary items, instead of the options. (See exercise 212.)

It's interesting to apply this theory to the problem of perfect matching in the complete graph $K_{2q+1}$. We showed in (87) above that Algorithm X needs a *long* time—$\Omega(2^q q!)$ mems—to discover that this problem has no solution. But bipairs come to the rescue.

Indeed, $K_{2q+1}$ has lots of bipairs, $\Theta(q^4)$ of them. A straightforward application of Theorem S, using the natural order ‘$0\ 1$’ $<$ ‘$0\ 2$’ $<$ $\cdots$ $<$ ‘$(2q - 1)\ 2q$’ on the $\binom{2q+1}{2}$ options, solves the problem in $\Theta(q^4)$ mems, by using just $\Theta(q^3)$ of the bipairs. And a more clever way to order the options allows us to solve it in only $\Theta(q^2)$ mems, using just $\Theta(q^2)$ well-chosen bipairs. The search tree can in fact be reduced to just $2q + 1$ nodes—which is optimum! Exercise 215 explains all.

#### \*Preprocessing the options

Sometimes the input to an XCC problem can be greatly simplified, because we can eliminate many of its options and/or items. The general idea of "preprocessing," which transforms one combinatorial problem into an equivalent but hopefully simpler one, is an important paradigm, which is often called *kernelization* for reasons that we shall discuss later.

Algorithm P below is a case in point. It takes any sequence of items and options that would be acceptable to Algorithm X or to Algorithm C, and produces another such sequence with the same number of solutions. Any solution of the new problem can in fact be converted to a solution of the original one, if desired.

<!-- [Vol. 4B | Book Page 109 | PDF Page 129] -->
<a id="page-109"></a>

The algorithm is based entirely on two general principles, used repeatedly until they no longer apply:

- An option can be removed if it blocks all uses of some primary item.
- An item can be removed if some primary item always forces it to appear.

More precisely, let $o$ be a generic option ‘$i_1\ i_2[:c_2]\ \dots\ i_t[:c_t]$’, where $i_1$ is primary and the other $t - 1$ items might have color controls. When Algorithm C deals with option $o$, it covers $i_1$ in step C4 and commits the other items in step C5, thereby removing all options that aren't compatible with $o$. If this process causes some primary item $p$ to lose its last remaining option, we say that $p$ is "blocked" by $o$. In such a case $o$ is useless, and we can remove it. For example, ‘$d\ e\ g$’ can be removed from (6), because it blocks $a$; ‘$1\ s_4\ s_6$’ can be removed from (17), because it blocks $s_3$; then ‘$1\ s_1\ s_3$’ and ‘$2\ s_2\ s_5$’ also go away, because they block $s_4$.

That was the first principle mentioned above, the one that removes options. The item-removing principle is similar, but more dramatic when it applies: Let $p$ be a primary item, and suppose that $p$'s options all contain an uncolored instance of some other item, $i$. In such a case we say that $p$ "forces" $i$; and we can remove item $i$, because $p$ must be covered in every solution and it carries $i$ along. For example, $a$ forces $d$ in (6). Hence we can remove item $d$, shortening the second and fourth options to just ‘$a\ g$’ and ‘$a\ f$’.

These two principles, blocking and forcing, are by no means a complete catalog of transformations that could be used to preprocess exact cover problems. For example, they are incapable of discovering the fact that (38) is a useless option in the pentomino problem, nor do they discover the simplifications that we deduced by factoring the Soma cube problem. (See the discussion before (46).) Exercise 219 discusses yet another way to discard superfluous options.

A "perfect" and "complete" preprocessor would in fact be able to recognize *any* problem that has at most one solution. We can't hope to achieve that, so we've got to stop somewhere. We shall limit ourselves to the removal of blocking and forcing, because those transformations can be done in polynomial time, and because no other easily recognizable simplifications are apparent.

Algorithm P discovers all such simplifications by systematically traversing the given items and options, using the same data structures that were enjoyed by Algorithm C. It cycles through all items $i$, trying first to remove $i$ by studying what happens when $i$ is covered. If that fails, it studies what happens when the items of options that begin with $i$ are committed. It needs some small variations of the former ‘cover’ and ‘hide’ operations (compare with (12)–(15), (50)–(53)):
$$\begin{aligned}
\text{cover}''(i) &= \begin{cases}
\text{Set } p \leftarrow \texttt{DLINK}(i).\text{ While } p \ne i, \\
\quad \text{hide}''(i)\text{ unless }\texttt{COLOR}(p) \ne 0, \\
\quad \text{then set } p \leftarrow \texttt{DLINK}(p)\text{ and repeat.}
\end{cases} \tag{103} \\[4pt]
\text{hide}''(p) &= \begin{cases}
\text{Do operation }\text{hide}(p);\text{ but also set } S \leftarrow x, \\
\quad \text{whenever }\texttt{LEN}(x)\text{ has been set to }0\text{ and } x \le N_1.
\end{cases} \tag{104} \\[4pt]
\text{uncover}''(i) &= \begin{cases}
\text{Set } p \leftarrow \texttt{ULINK}(i).\text{ While } p \ne i, \\
\quad \text{unhide}(i)\text{ unless }\texttt{COLOR}(p) \ne 0, \\
\quad \text{then set } p \leftarrow \texttt{ULINK}(p)\text{ and repeat.}
\end{cases} \tag{105}
\end{aligned}$$

<!-- [Vol. 4B | Book Page 110 | PDF Page 130] -->
<a id="page-110"></a>

**Algorithm P** (*Preprocessing for exact covering*). This algorithm reduces a given XCC problem until no instances of blocking or forcing are present. It uses the data structures of Algorithm C, together with new global variables $C$ and $S$.

- **P1.** [Initialize.] Set the problem up in memory, as in step C1 of Algorithm C. (Again there are $N$ items, of which $N_1$ are primary.) Also set $C \leftarrow 1$. If there's an item $i \le N_1$ with $\texttt{LEN}(i) = 0$, go to P9.
- **P2.** [Begin a round.] If $C = 0$, go to P10. Otherwise set $C \leftarrow 0$, $i \leftarrow 1$.
- **P3.** [Is item $i$ active?] If $i = N$, return to P2. Otherwise if $\texttt{LEN}(i) = 0$, go to P8.
- **P4.** [Cover $i$.] Set $S \leftarrow 0$. Use (103) to cover item $i$. Then go to P7 if $S \ne 0$; otherwise set $x \leftarrow \texttt{DLINK}(i)$.
- **P5.** [Try $x$.] If $x$ isn't the leftmost remaining node of its option, go to P6. Otherwise use the method of exercise 220 to test whether this option blocks some primary item. If so, set $C \leftarrow 1$, $\texttt{TOP}(x) \leftarrow S$, and $S \leftarrow x$.
- **P6.** [Try again.] Set $x \leftarrow \texttt{DLINK}(x)$, and return to P5 if $x \ne i$. Otherwise uncover item $i$ using (105); use the method of exercise 221 to delete all options that were stacked in step P5; and go to P8.
- **P7.** [Remove item $i$.] Uncover item $i$ (which is forced by the primary item $S$). Then use the method of exercise 222 to delete or shorten every option that uses item $i$. Finally, set $C \leftarrow 1$, $\texttt{DLINK}(i) \leftarrow \texttt{ULINK}(i) \leftarrow i$, $\texttt{LEN}(i) \leftarrow 0$.
- **P8.** [Loop on $i$.] Set $i \leftarrow i + 1$ and return to P3.
- **P9.** [Collapse.] Set $N \leftarrow 1$ and delete all options. (The problem is unsolvable.)
- **P10.** [Finish.] Output the reduced problem, whose items are those for which $\texttt{LEN}(i) > 0$ or $i = N = 1$, and terminate. (See exercise 223.) $\blacksquare$

How effective is Algorithm P? Well, sometimes it spins its wheels and finds absolutely nothing to simplify. For example, the options (16) for $n$ Langford pairs contain no instances of blocking or forcing when $n > 5$. Neither do the options for the $n$ queens problem when $n > 3$. There's no "excess fat" in those specifications. In MacMahon's triangle problem (exercise 126), Algorithm P needs just $20$ megamems to remove $576$ of the $1537$ options; but the options that it removes don't really matter, because Algorithm C traverses exactly the same search tree, with or without them.

We do gain $10\%$ when we try to pack pentominoes into a $6 \times 10$ box (exercise 271): Without preprocessing, Algorithm X needs $4.11\text{ G}\mu$ to discover all $2339$ solutions to that classic task. But Algorithm P needs just $0.19\text{ G}\mu$ to remove $235$ of the $2032$ options, after which Algorithm X finds the same $2339$ solutions in $3.52\text{ G}\mu$; so the total time has been reduced to $3.71\text{ G}\mu$. The similar problem of packing the *one-sided* pentominoes into a $6 \times 15$ box has an even bigger payoff: It has $3308$ options without preprocessing, and $15.5\text{ T}\mu$ are needed to process them. But after preprocessing—which costs a mere $260\text{ M}\mu$—there are $3157$ options, and the running time has decreased to $13.1\text{ T}\mu$.

The simplifications discovered by Algorithm P for those pentomino problems involve only blocking (see exercise 225). But more subtle reductions occur in the

<!-- [Vol. 4B | Book Page 111 | PDF Page 131] -->
<a id="page-111"></a>

Y pentomino problem of Fig. 73. For example, cell 20 is forced by cell 10, in that problem; and in round 2, cell 00 is forced by cell 22. In round 4, cell 61 is blocked by the option ‘`50 51 52 53 62`’—a surprising discovery! Unfortunately, however, those clever reductions have little effect on the overall running time.

Preprocessing really shines on the problem of exercise 114, which asks for all sudoku solutions that are self-equivalent when reflected about their main diagonal. In this case Algorithm P is presented with $5410$ options that involve intricate color controls, on $585$ primary items and $90$ secondary items. It rapidly reduces them to just $2426$ options, on $506$ primaries and $90$ secondaries; and Algorithm C needs only $287\text{ G}\mu$ to process the reduced options and to discover the $30{,}286{,}432$ solutions. That's $7.5$ times faster than the $2162\text{ G}\mu$ it would have needed without reduction.

Thus, preprocessing is a mixed bag. It might win big, or it might be a waste of time. We can hedge our bets by allocating a fixed budget—for instance by deciding that Algorithm P will be allowed to run at most a minute or so. Its data structures are in a "safe" state at the beginning of step P3; therefore we can jump from there directly to step P10 if we don't want to run to completion.

Of course, preprocessing can also be applied to the subproblems that arise in the midst of a longer computation. A careful balancing of different strategies might be the key to solving problems that are especially tough.

#### Minimum-cost solutions

Many of the exact cover problems that we've been studying have few solutions, if any. In such cases our joy is to discover the rare gems. But in many other cases the problems have solutions galore; and for such problems we've focused our attention so far on the task of minimizing the amount of time per solution, assuming that all of the solutions are interesting.

A new perspective arises when each option of our problem has been assigned a nonnegative *cost*. Then it becomes natural to seek solutions of minimum cost. And ideally we'd like to do this without examining very many of the high-cost solutions at all; they're basically useless, but a low-cost solution might be priceless.

Fortunately there's a reasonably simple way to modify our algorithms, so that they will indeed find minimum-cost solutions rather quickly. But before we look at the details of those modifications, it will be helpful to look at several examples of what is possible.

Consider, for instance, the problem of Langford pairs from this point of view. We observed near the very beginning of Chapter 7 that there are $2L_{16} = 653{,}443{,}600$ ways to place the $32$ numbers $\{1, 1, 2, 2, \dots, 16, 16\}$ into an array $a_1 a_2 \dots a_{32}$ so that exactly $i$ entries lie between the two occurrences of $i$, for $1 \le i \le 16$. And we claimed that the pairing displayed in 7–(3), namely
$$2\ 3\ 4\ 2\ 1\ 3\ 1\ 4\ 16\ 13\ 15\ 5\ 14\ 7\ 9\ 6\ 11\ 5\ 12\ 10\ 8\ 7\ 6\ 13\ 9\ 16\ 15\ 14\ 11\ 8\ 10\ 12, \tag{106}$$
is one of $12{,}016$ solutions that maximize the sum $\Sigma_1 = \sum_{k=1}^{32} k a_k$. Consequently the *reverse* of that pairing, namely
$$12\ 10\ 8\ 11\ 14\ 15\ 16\ 9\ 13\ 6\ 7\ 8\ 10\ 12\ 5\ 11\ 6\ 9\ 7\ 14\ 5\ 15\ 13\ 16\ 4\ 1\ 3\ 1\ 2\ 4\ 3\ 2, \tag{107}$$

<!-- [Vol. 4B | Book Page 112 | PDF Page 132] -->
<a id="page-112"></a>

is one of $12{,}016$ solutions that *minimize* $\Sigma_1$. We noted in (16) above that Langford pairs are the solutions to a simple exact cover problem, whose options ‘$i\ s_j\ s_k$’ represent the assignments $a_j = i$ and $a_k = i$. Therefore, if we associate the cost $\$(ji + ki)$ with option ‘$i\ s_j\ s_k$’, the minimum-cost solutions will be precisely the Langford pairings that minimize $\Sigma_1$. (See exercise 226.)

One way to minimize the total cost is, of course, to visit all solutions and to compute the individual sums. But there's a better way: The min-cost variant of Algorithm X below, which we shall call Algorithm $\text{X}^\$$, finds a solution of cost $\$3708$ and proves its minimality after only $60$ gigamems of computation. That's more than $36$ times faster than the use of plain vanilla Algorithm X, which needs $2.2$ *teramems* to run through the full set of solutions.

Moreover, Algorithm $\text{X}^\$$ doesn't stop there. It actually will compute the $K$ solutions of least cost, for any given value of $K$. For example, if we take $K = 12500$, it needs just $70$ gigamems to discover the $12{,}016$ solutions of cost $\$3708$, together with $484$ solutions of the next-lowest cost (which happens to be $\$3720$).

The news is even better when we try to minimize $\Sigma_2 = \sum_{k=1}^{32} k^2 a_k$ instead of $\Sigma_1$. Algorithm $\text{X}^\$$ needs just $28\text{ G}\mu$ to prove that the minimum $\Sigma_2$ is $\$68880$. And better yet is the fact, obtained in only $10\text{ G}\mu$, that the minimum of $\sum_{k=1}^{32} k a_k^2$ is $\$37552$, obtainable *uniquely* by the remarkable pairing
$$16\ 14\ 15\ 9\ 6\ 13\ 5\ 7\ 12\ 10\ 11\ 6\ 5\ 9\ 8\ 7\ 14\ 16\ 15\ 13\ 10\ 12\ 11\ 8\ 4\ 1\ 3\ 1\ 2\ 4\ 3\ 2, \tag{108}$$
which also happens to minimize both $\Sigma_1$ and $\Sigma_2$! (See exercise 229.)

Another classic combinatorial task, the $16$ queens problem, provides another instructive example. We know from previous discussions that there are exactly $14{,}772{,}512$ ways to place $16$ nonattacking queens on a $16 \times 16$ board. We also know that Algorithm X needs about $40\text{ G}\mu$ of computation to visit them all, when we give it options like (23).

Let's suppose that the cost of placing a queen in cell $(i, j)$ is the *distance* from that cell to the center of the board. (If we number the rows and columns from $1$ to $16$, that distance $d(i, j)$ is $\sqrt{(i - 17/2)^2 + (j - 17/2)^2}$; it varies from $d(8, 8) = 1/\sqrt{2}$ to $d(1, 1) = 15/\sqrt{2}$.) Thus we want to concentrate the queens near the center as much as possible, although many of them must lie at or near the edges because there must be one queen in each row and one queen in each column.

![Fig. 74. Optimum solutions to the 16 queens problem](../../assets/vol4b/fig_7_2_2_1_74.png)

**Fig. 74.** Optimum solutions to the $16$ queens problem, placing them (a) as close as possible to the center, or (b, c) as far as possible from it.

<!-- [Vol. 4B | Book Page 113 | PDF Page 133] -->
<a id="page-113"></a>

Figure 74(a) shows how to minimize the total cost—and this answer actually turns out to be unique, except for rotation and reflection. Similarly, Figs. 74(b) and 74(c) show the placements that *maximize* the cost. (Curiously, those solutions are obtainable from each other by reflecting the middle eight rows, without changing the top four or the bottom four.) Algorithm $\text{X}^\$$, with $K = 9$, discovers and proves the optimality of those placements in just (a) $3.7\text{ G}\mu$; (b, c) $0.8\text{ G}\mu$.

The modifications that convert Algorithm X to Algorithm $\text{X}^\$$ also convert Algorithm C into Algorithm $\text{C}^\$$. Therefore we can find minimum-cost solutions to XCC problems, which go well beyond ordinary exact cover problems.

For example, here's a toy problem that now becomes tractable: *Put ten different 5-digit prime numbers into the rows and columns of a $5 \times 5$ array, in such a way that their product is as small as possible.* (A 5-digit prime number is one of the $8363$ primes between $10007$ and $99991$, inclusive.) One such "prime square," made up entirely of primes that are less than $30000$, is
$$\left[\begin{array}{ccccc}
2 & 1 & 2 & 1 & 1 \\
2 & 0 & 1 & 0 & 1 \\
1 & 1 & 0 & 0 & 3 \\
1 & 1 & 0 & 6 & 9 \\
1 & 1 & 1 & 1 & 3
\end{array}\right]. \tag{109}$$

To set this up as an XCC problem, introduce ten primary items $\{a_1, a_2, a_3, a_4, a_5\}$ and $\{d_1, d_2, d_3, d_4, d_5\}$ that represent "across" and "down," together with $25$ secondary items $ij$ for $1 \le i, j \le 5$ that represent cells of the array, together with $8363$ additional secondary items $p_1 p_2 p_3 p_4 p_5$, one for eligible prime $p = p_1 p_2 p_3 p_4 p_5$. The options for placing $p$ in row $i$ or column $j$ are then
$$\begin{aligned}
&\text{‘}a_i\quad i1\text{:}p_1\quad i2\text{:}p_2\quad i3\text{:}p_3\quad i4\text{:}p_4\quad i5\text{:}p_5\quad p_1 p_2 p_3 p_4 p_5\text{’}; \\
&\text{‘}d_j\quad 1j\text{:}p_1\quad 2j\text{:}p_2\quad 3j\text{:}p_3\quad 4j\text{:}p_4\quad 5j\text{:}p_5\quad p_1 p_2 p_3 p_4 p_5\text{’}.
\end{aligned} \tag{110}$$
For example, ‘$a_4\ 41\text{:}1\ 42\text{:}1\ 43\text{:}0\ 44\text{:}6\ 45\text{:}9\ 11069$’ enables the prime $11069$ in (109).

This is a good example where preprocessing is helpful, because the primes that are usable in $a_1$ and $d_1$ must not contain a $0$; furthermore, the primes that are usable in $a_5$ and $d_5$ must contain only the digits $\{1, 3, 7, 9\}$. Algorithm P discovers those facts on its own, without being told anything special about number theory. It reduces the $83630$ options of (110) to only $62900$; and those reductions provide useful clues for the choices of items on which to branch.

The Monte Carlo estimate of exercise 86 tells us that there are roughly $6 \times 10^{14}$ different ways to fit ten primes into a $5 \times 5$ array—a vast number. We probably don't need to look at too many of those possibilities, yet it isn't easy to decide which of them can safely be left unexamined.

To minimize the product of the primes, we assign the cost $\$(\ln p)$ to each of the options in (110). (This works because the logarithm of a product is the sum of the logarithms of the factors.) More precisely, we use the cost $\$\lfloor C \ln p \rfloor$, where $C$ is large enough to make truncation errors negligible, but not large enough to cause arithmetic overflow, because Algorithm $\text{C}^\$$ wants all costs to be integers.

Every solution has the same cost as its transpose. Thus we can get the best five prime squares by asking Algorithm $\text{C}^\$$ to compute the $K = 10$ least-cost

<!-- [Vol. 4B | Book Page 114 | PDF Page 134] -->
<a id="page-114"></a>

solutions, each of which occurs twice. Here they are, with the best at the left:
$$\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 1 & 0 & 3 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 7 & 6 & 9 \\
1 & 1 & 1 & 7 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 1 & 0 & 3 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 7 & 7 & 1 \\
1 & 1 & 1 & 9 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 9 & 9 \\
1 & 1 & 1 & 1 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 6 & 3 \\
1 & 1 & 1 & 7 & 7
\end{array}\right]
\left[\begin{array}{ccccc}
1 & 1 & 1 & 1 & 3 \\
1 & 0 & 0 & 0 & 7 \\
1 & 1 & 0 & 0 & 3 \\
3 & 1 & 6 & 6 & 3 \\
1 & 1 & 1 & 9 & 7
\end{array}\right]. \tag{111}$$
The running time, $440\text{ G}\mu$, would have been $1270\text{ G}\mu$ without preprocessing; so the $280\text{ G}\mu$ spent in preprocessing paid off. But the five greatest-cost solutions,
$$\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 6 & 8 & 9 \\
9 & 9 & 7 & 9 & 3 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 9 & 8 & 9 & 9 \\
9 & 6 & 7 & 9 & 9 \\
9 & 8 & 7 & 3 & 7 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 7 & 1 \\
9 & 9 & 9 & 7 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 8 & 1 \\
9 & 9 & 9 & 9 & 1
\end{array}\right]
\left[\begin{array}{ccccc}
9 & 9 & 9 & 8 & 9 \\
8 & 8 & 9 & 9 & 7 \\
9 & 8 & 8 & 9 & 7 \\
9 & 9 & 5 & 7 & 7 \\
9 & 9 & 9 & 7 & 1
\end{array}\right] \tag{112}$$
(greatest at the right), can be found in just $22\text{ G}\mu$, without preprocessing.

Let's turn now from purely mathematical problems to some "organic" scenarios that are more typical of the real world. The USA's $48$ contiguous states

![Planar graph of the USA's 48 contiguous states (113)](../../assets/vol4b/eq_7_2_2_1_113.png)

$$\tag{113}$$

define an interesting planar graph that has already supplied us with a variety of instructive examples. This graph $G$ has $48$ vertices and $105$ edges. Suppose we want to partition it into eight connected subgraphs of six vertices each. What's the minimum number of edges whose removal will do that?

Well, exercise 7.2.2–76 has told us how to list all of the connected subsets of six states, and there happen to be $11505$ of them. That gives us $11505$ options for an exact cover problem on $48$ items, whose solutions are precisely the potential partitions of interest. The total number of solutions turns out to be $4{,}536{,}539$; and Algorithm X is able to visit them all, at a cost of $807$ gigamems.

But let's try to do better, using Algorithm $\text{X}^\$$. Every induced subgraph $G|U$ has an *exterior cost*, which is the number of edges from $U$ to vertices not in $U$. When we partition a graph by removing edges, every such edge contributes to the exterior cost of two of the components that remain; hence the number of removed edges is exactly half the sum of the exterior costs. The best partition therefore corresponds to the minimum-cost solution to our exact cover problem, if we assign the exterior costs to each option. For example, one of the $11505$ options is
$$\text{‘}\texttt{ND SD NE KS OK TX}\text{’}, \tag{114}$$
and we assign a cost of $\$19$ to that option.

Algorithm $\text{X}^\$$ now obligingly finds, in just $3.2$ gigamems, that the optimum solution costs $\$72$. Hence we get the desired partition by removing only $36$ edges.

<!-- [Vol. 4B | Book Page 115 | PDF Page 135] -->
<a id="page-115"></a>

Before we look at the answer, let's stare at the problem a bit longer, because we still haven't discovered the best way to solve it! A closer examination shows that option (114) is useless, because it could never actually appear in any solution: It cuts the graph into two pieces, with $11$ states to the left and $31$ states to the right. (We encountered a similar situation earlier in (38).) In fact, $4961$ of the $11505$ options turn out to be unusable, for essentially the same reason. The state of Maine (`ME`), for example, belongs to $25$ connected subgraphs of order $6$; but we can easily see that the only way to get `ME` into the final partition is to group it with the other five states of New England (`NH`, `VT`, `MA`, `CT`, `RI`). Exercise 242 explains how to detect and reject the useless options quickly.

The remaining problem, which has $6544$ options, is solved by Algorithm X in $327\text{ G}\mu$ and by Algorithm $\text{X}^\$$ in just $1046\text{ M}\mu$.

Essentially the same methods will partition the graph nicely into six connected clusters of order eight. This time the exact cover problem has $40520$ options after reduction, and a total of $4{,}177{,}616$ solutions. But Algorithm $\text{X}^\$$ needs less than $2\text{ G}\mu$ to determine the minimum cost, which is $\$54$.

Here are examples of the optimum partitions found, $8 \times 6$ and $6 \times 8$:

![Optimum partitions 8 x 6 and 6 x 8 of the contiguous-USA graph (115)](../../assets/vol4b/eq_7_2_2_1_115.png)

$$\tag{115}$$

In each case the optimum can actually be achieved in two ways: On the left, one could swap the affiliations of `VA` and `WV`; on the right, a more complicated cyclic shuffle (`MI NE LA VA`) could be used.

It's also instructive to solve a different kind of problem, namely to use census data and to partition $G$ based on the *population* of each state. For example, let's try to find eight connected clusters that each contain nearly the same number of people. The total population, $P$, of the $48$ states was officially $306084180$ in 2010. We want each cluster to represent $P/8$ people, or as close to $P/8$ as we can get. That's about $38$ million people per cluster.

The algorithm of exercise 242 will find and reduce all connected subgraphs whose total population $x$ satisfies $L \le x < U$, for any given bounds $L$ and $U$. If we take $L > \lfloor P/9 \rfloor$ (which is about $34$ million) and $U \le \lceil P/7 \rceil$ (which is about $44$ million), those candidate subgraphs will define an exact cover problem for which every solution uses exactly eight options, because $9x > P$ and $7x < P$.

That algorithm proves that $G$ contains $1{,}926{,}811$ connected sets of states whose population lies in $[34009354 \mathinner{\ldotp\ldotp} 43726312)$; and it prunes away $1{,}571{,}057$ of them, leaving $355{,}754$. But that's overkill. This problem has enough flexibility that its final solution can be expected to contain only sets whose population is quite close to $38$ million. Therefore we might as well restrict ourselves to the range $[37000000 \mathinner{\ldotp\ldotp} 39000000)$ instead. There are $34{,}111$ such options; surely they should be enough to solve our problem.

<!-- [Vol. 4B | Book Page 116 | PDF Page 136] -->
<a id="page-116"></a>

Well, that's very plausible, but unfortunately it doesn't work: Those $34{,}111$ options have no solution, because Algorithm X can't use them to cover `NY` (New York)! Notice that `NY` is an articulation point of $G$. The population of New York is about $19.4$ million, and the combined population of the six New England states is about $14.3$ million. Whatever option covers New York had better cover all of New England too, otherwise New England is stranded. So that makes $19.4 + 14.3 = 33.7$ million people. New York's only other neighbors are New Jersey ($8.8$ million) and Pennsylvania ($12.7$ million); adding either of them will put us over $42$ million.

So we're clearly not going to be able to cover New York with a cluster that's close to the desired $38$ million. We'll either need a lightweight one (New York plus New England) or a heavyweight one (with New Jersey too). Let's throw those two options in with the other $34{,}111$.

Notice that this problem is quite different from the others we've been discussing, because its options vary greatly in size. One of the options contains just one state, `CA` (California), whose population is the largest ($37.3$ million); others contain up to fifteen states, almost spanning the continent from `DE` to `NV`.

Now we assign the cost $\$(x^2)$ to each option with population $x$, because the minimum-cost solutions will then minimize the squared deviations $(x_1 - P/8)^2 + \cdots + (x_8 - P/8)^2$. (See exercise 243.) This works well; and Algorithm $\text{X}^\$$ needs only $3.3$ gigamems to find the optimum solution below. The seven options not involving New York all contain between $37.3$ and $38.1$ million people.

A similar analysis, partitioning into six equipopulated clusters instead of eight, gives in $1.1\text{ G}\mu$ a minimum-cost solution whose six populations are all in the range $[50650000 \mathinner{\ldotp\ldotp} 51150000]$. Both solutions are illustrated here, with the area of each vertex proportional to its population:

![Equipopulated partitions into 8 and 6 clusters of the contiguous-USA graph (116)](../../assets/vol4b/eq_7_2_2_1_116.png)

$$\tag{116}$$

In both cases the solution is unique. (And in both cases, let's face it, the solution is also pretty weird. Partitions like this could only be concocted by a computer. Exercise 246 discusses approximate solutions that are less eccentric.)

#### \*Implementing the min-cost cutoffs

OK, we've now seen lots of reasons why Algorithms $\text{X}^\$$ and $\text{C}^\$$ are desirable. But how exactly can we obtain those algorithms by extending Algorithm X and C? It will suffice to describe Algorithm $\text{C}^\$$.

The mission of Algorithm $\text{C}^\$$ is to find the $K$ min-cost solutions. More precisely, it should discover $K$ solutions whose total cost is as small as possible, with the understanding that different solutions might have the same cost. Let's imagine, for example, a problem that has exactly ten solutions, and that their costs are $\$3$, $\$1$, $\$4$, $\$1$, $\$5$, $\$9$, $\$2$, $\$6$, $\$5$, $\$3$, in the order that Algorithm C would
<!-- [Vol. 4B | Book Page 117 | PDF Page 137] -->
<a id="page-117"></a>

discover them. Algorithm $\text{C}^\$$ won't differ from Algorithm C until it has found $K$ solutions, because those $K$ might turn out to be the best. After $K$ are known, however, it will be harder to please: It will accept a new solution only if that solution is better than one of the best $K$ it knows. Thus if $K = 3$, say, the accepted solutions will have costs $\$3$, $\$1$, $\$4$, $\$1$, $\$2$; Algorithm $\text{C}^\$$ won't find the other five.

To implement that behavior, we maintain a $\text{BEST}$ table, which contains the $K$ least costs known so far. That table is "heap ordered," with

$$\text{BEST}[\lfloor j/2 \rfloor] \ge \text{BEST}[j] \qquad \text{for } 1 \le \lfloor j/2 \rfloor < j \le K \tag{117}$$

(see Eq. 5.2.3–(3)). In particular, $\text{BEST}[1]$ will be the greatest of the least $K$ costs, and we call it the *cutoff value*, $T$. Algorithm $\text{C}^\$$ will reject any solution whose cost is $T$ or more. Initially, $\text{BEST}[j] = \infty$ for $1 \le j \le K$; then every new solution of cost $c < T$ will be "sifted" into the $\text{BEST}$ table as in Algorithm 5.2.3H. The successive cutoff values in the example above, if $K = 3$, would therefore be $\infty$, $\infty$, $4$, $3$, $3$, $3$, $2$, $2$, $2$, $2$. If $K = 4$ they'd be $\infty$, $\infty$, $\infty$, $4$, $4$, $4$, $3$, $3$, $3$, $3$.

Algorithm $\text{C}^\$$ adds a $\text{COST}$ field to every node, thereby making each node $64$ bits larger than before. Step $\text{C1}^\$$ stores the cost of every option, assumed to be a nonnegative integer, in each node belonging to that option.

The costs in every list of options created by step $\text{C1}^\$$ are *ordered*, so that

$$\text{COST}(x) \le \text{COST}(y) \qquad \text{if } y = \text{DLINK}(x), \tag{118}$$

whenever neither $x$ nor $y$ is a header node. Therefore, if $p$ is primary and belongs to $t$ options, we have $\text{COST}(x_1) \le \text{COST}(x_2) \le \cdots \le \text{COST}(x_t)$, where $x_1 = \text{DLINK}(p)$, $x_{j+1} = \text{DLINK}(x_j)$ for $1 \le j < t$, and $p = \text{DLINK}(x_t)$. This fact will allow us to ignore options that are too expensive to be part of a min-cost solution.

For this purpose we generalize the basic operations of covering, purifying, uncovering, and unpurifying (see (50)–(57)), by including a *threshold* parameter $\vartheta$: Their loops in Algorithm $\text{C}^\$$ now say 'While $q \ne i$ and $\text{COST}(q) < \vartheta$' instead of simply 'While $q \ne i$'. We also change the uncovering and unpurifying operations, so that they now go downward using $\text{DLINK}$s instead of upward using $\text{ULINK}$s. Furthermore, we make the unhiding operation of (15) go from left to right, with $q$ increasing, just as hiding does in (13). (These conventions clearly flout the rules by which we established the validity of dancing links in the first place! But we're lucky, because they're justified by the theory in exercise 2.)

At level $l$ of the search, Algorithm $\text{C}^\$$ has constructed a partial solution, consisting of $l$ options represented by nodes $x_0 \ldots x_{l-1}$. Let $C_l$ be their total cost. In step $\text{C4}^\$$ we set $x_l \leftarrow \text{DLINK}(i)$, then cover item $i$ using the threshold value $\vartheta_0 = T - C_l - \text{COST}(x_l)$. (Item $i$ will have been chosen so that $\vartheta_0 > 0$.) The covering process will now proceed faster than before, if $\vartheta_0$ is fairly low, because it won't bother to hide options that could not be in an accepted solution. We need to remember the value of $\vartheta_0$, so that exactly the same threshold will be used when backtracking; therefore step $\text{C4}^\$$ sets $\text{TH0}[l] \leftarrow \vartheta_0$, and step $\text{C7}^\$$ uses $\text{TH0}[l]$ as the threshold for uncovering item $i$, where $\text{TH0}$ is an auxiliary array.

The cutoff value $T$ decreases as computation proceeds. Therefore the threshold $\vartheta = T - C_l - \text{COST}(x_l)$ used in step $\text{C5}^\$$ for covering and purification might

<!-- [Vol. 4B | Book Page 118 | PDF Page 138] -->
<a id="page-118"></a>

be different each time. Step $\text{C5}^\$$ should go directly to $\text{C7}^\$$ if $\vartheta \le 0$. Otherwise it sets $\text{TH}[l] \leftarrow \vartheta$ in that step, and uses $\text{TH}[l]$ for undoing in step $\text{C6}^\$$, where $\text{TH}$ is another auxiliary array.

Step $\text{C3}^\$$, which chooses the item on which to branch at level $l$, is of course crucially important. If some primary item $i$ has no options, or if the cost of its least expensive option is so high that it can't lead to a solution better than we've already found, step $\text{C3}^\$$ should jump immediately to step $\text{C8}^\$$. Otherwise, many strategies are worthy of investigation, and there's room here to discuss only the method that was used in the author's experiments: Good results were obtained by choosing an $i$ with the fewest not-too-costly options, as in the MRV heuristic. In case of ties, the author's implementation chose an $i$ whose least expensive option cost the *most*. (That item must be covered sooner or later, so there's no way to avoid paying that much. We probably have a better chance of reaching a cutoff quickly if we maximize our chances of failure.) Exercise 248 has full details.

Many applications of Algorithm $\text{C}^\$$ have special features that allow us to prune unproductive branches from the search tree long before they would be cut off by the methods discussed so far. For example, every option in our "square of primes" problem has exactly one primary item (see (110)). In such cases, we know that every solution obtained by extending $x_0 \ldots x_{l-1}$ must cost at least

$$C_l + \text{COST}(\text{DLINK}(i_1)) + \cdots + \text{COST}(\text{DLINK}(i_t)), \tag{119}$$

because of (118), where $i_1$, $\ldots$, $i_t$ are the primary items still active. If this total is $T$ or more, step $\text{C3}^\$$ can proceed immediately to step $\text{C8}^\$$.

Similarly, in the $n$ queens problem, every option has exactly two primary items, one of the form $\text{R}_i$ and one of the form $\text{C}_j$. The active items $i_1, \ldots, i_t$ must therefore contain $t/2$ of each. Let $C_{\text{R}}$ and $C_{\text{C}}$ be $\sum \text{COST}(\text{DLINK}(i_j))$, summed over those types. If *either* $C_l + C_{\text{R}}$ *or* $C_l + C_{\text{C}}$ is $\ge T$, step $\text{C3}^\$$ can jump to $\text{C8}^\$$.

In our first problem for the contiguous USA, every option has exactly $6$ items. (See (114).) Hence the number of active items, $t$, is always a multiple of $6$. Exercise 249 presents a nice algorithm to find the least possible cost of $t/6$ future options; step $\text{C3}^\$$ of Algorithm $\text{C}^\$$ uses that method to find early cutoffs.

The Langford pair problem has options with three items, one of which is a digit. The pentomino problems have options with six items, one of which is a piece name. In both cases, Algorithm $\text{C}^\$$ can obtain suitable lower bounds for early cutoffs by *combining* the strategies already mentioned. (See exercise 250.)

Finally, Algorithm $\text{C}^\$$ uses one other important technique: It gains traction by *preprocessing the costs*. Notice that *if $p$ is a primary item, and if the cost of every option that includes $p$ is $c$ or more, we could decrease the cost of all those options by $c$, without changing the set of min-cost solutions*. That's true because $p$ is going to appear exactly once in every solution. We can think of $c$ as an unavoidable *tax* or "cover charge," which must be paid "up front."

In general there are many ways to preprocess the costs without changing the underlying problem. Properly transformed costs can help the algorithm's heuristics to make much more intelligent choices. Exercise 247 discusses the simple method that was used for step $\text{C1}^\$$ in the author's experiments discussed earlier.

<!-- [Vol. 4B | Book Page 119 | PDF Page 139] -->
<a id="page-119"></a>

#### \*Dancing with ZDDs

The solutions visited by Algorithm X in step X2 can be represented naturally in the form of a decision tree, as we discussed in Section 7.1.4. For example, here's a decision tree for the solutions to the problem of covering the eight cells of a $3 \times 3$ board with four dominoes, after the corner cell $22$ has been removed:

![ZDD decision tree for covering a 3x3 board minus cell 22 with four dominoes (120)](../../assets/vol4b/eq_7_2_2_1_120.png)

$$\tag{120}$$

This diagram uses the standard ZDD conventions: Every branch node names an option. A solid line means that the option is taken, while a broken line means that it is not. The terminal nodes $\bot$ and $\top$ represent failure and success. This problem has four solutions, corresponding to the four paths from the root to $\top$.

We learned in Section 7.1.4 that ZDDs can readily be manipulated, and that a small ZDD can sometimes characterize a large family of solutions. If we're lucky, we can save a huge amount of time and energy by simply generating an appropriate ZDD instead of visiting the solutions one by one.

Such economies arise when the same subproblem occurs repeatedly. For example, two branches come together in (120) at the node marked '$\ast$'; this happens because the problem that remains after placing two dominoes '$00\ 10$' and '$01\ 11$' is the same as the residual problem after placing '$00\ 01$' and '$10\ 11$'. "We've been there and done that." Hence we needn't recapitulate our former actions, if we've already built a subZDD to remember what we did. (Those two pairs of domino placements form a "bipair," as discussed earlier; but the ZDD idea is considerably more general and powerful.)

Let's look more closely at the underlying details. The exact cover problem solved by (120) has eight items $00$, $01$, $10$, $02$, $11$, $20$, $12$, $21$, representing cells to be covered; and it has the following ten options, representing domino placements:

$$\begin{aligned}
1\text{: } & 00\ 01 &\qquad 3\text{: } & 01\ 02 &\qquad 5\text{: } & 02\ 12 &\qquad 7\text{: } & 10\ 20 &\qquad 9\text{: } & 11\ 21 \\
2\text{: } & 00\ 10 &\qquad 4\text{: } & 01\ 11 &\qquad 6\text{: } & 10\ 11 &\qquad 8\text{: } & 11\ 12 &\qquad 10\text{: } & 20\ 21
\end{aligned} \tag{121}$$

The ZDD (120) is internally represented as a sequence of branching instructions,

$$\begin{aligned}
I_{12} &= (\bar{2}?\ 8\mathbin{:}11), &\quad I_9 &= (\bar{8}?\ 0\mathbin{:}2), &\quad I_6 &= (\bar{5}?\ 0\mathbin{:}5), \\
I_{11} &= (\bar{4}?\ 10\mathbin{:}3), &\quad I_8 &= (\bar{1}?\ 0\mathbin{:}7), &\quad I_5 &= (\bar{9}?\ 0\mathbin{:}1), \\
I_{10} &= (\bar{3}?\ 0\mathbin{:}9), &\quad I_7 &= (\bar{7}?\ 4\mathbin{:}6), &\quad I_4 &= (\bar{6}?\ 0\mathbin{:}3),
\end{aligned} \qquad \begin{aligned}
I_3 &= (\bar{5}?\ 0\mathbin{:}2), \\
I_2 &= (\overline{10}?\ 0\mathbin{:}1),
\end{aligned} \tag{122}$$

where $0$ and $1$ stand for $\bot$ and $\top$. (See, for instance, 7.1.4–(8).) "If we don't take option $2$, go to instruction $8$; but if we do take it, continue with instruction $11$."

<!-- [Vol. 4B | Book Page 120 | PDF Page 140] -->
<a id="page-120"></a>

A few modifications to Algorithm X will transform it from a solution-visiting method into a constructor of ZDDs. In fact, color controls can be handled too:

**Algorithm Z** (*Dancing with ZDDs*). Given an XCC problem as in Algorithm C, this algorithm outputs a free ZDD for the sets of options that satisfy it. The ZDD instructions $\{I_2, \ldots, I_s\}$ have the form $(\bar{o}_j?\ l_j\mathbin{:}h_j)$ illustrated in (122), and $I_s$ is the root. (But if the problem has no solutions, the algorithm terminates with $s = 1$, and the root is $0$.) The data structures of Algorithm C are extended by a "memo cache" consisting of signatures $\text{S}[j]$ and ZDD pointers $\text{Z}[j]$. Algorithm C's table of choices $x_0 x_1 \ldots$ is joined by two new auxiliary tables $m_0 m_1 \ldots$ and $z_0 z_1 \ldots$, indexed by the current level $l$.

- **Z1.** [Initialize.] Set the problem up in memory, as in step C1 of Algorithm C. Also set $N$ to the number of items, $Z$ to the last spacer address, $l \leftarrow 0$, $\text{S}[0] \leftarrow 0$, $\text{Z}[0] \leftarrow 1$, $m \leftarrow 1$, $s \leftarrow 1$.
- **Z2.** [Enter level $l$.] Form a "signature" $\sigma$ that characterizes the current subproblem (see below). If $\sigma = \text{S}[t]$ for some $t$ (this is a "cache hit"), set $\zeta \leftarrow \text{Z}[t]$ and go to Z8. Otherwise set $\text{S}[m] \leftarrow \sigma$, $m_l \leftarrow m$, $z_l \leftarrow 0$, and $m \leftarrow m + 1$.
- **Z3.** [Choose $i$.] At this point items $i_1$, $\ldots$, $i_t$ still need to be covered, as in step C3 of Algorithm C. Choose one of them, and call it $i$.
- **Z4.** [Cover $i$.] Cover item $i$ using (12), and set $x_l \leftarrow \text{DLINK}(i)$.
- **Z5.** [Try $x_l$.] If $x_l = i$, go to Z7. Otherwise set $p \leftarrow x_l + 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{ULINK}(p)$; otherwise $\text{commit}(p, j)$ and set $p \leftarrow p + 1$. Set $l \leftarrow l + 1$ and return to Z2.
- **Z6.** [Try again.] Set $p \leftarrow x_l - 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $o \leftarrow 1 - j$ and $p \leftarrow \text{DLINK}(p)$; otherwise $\text{uncommit}(p, j)$ and set $p \leftarrow p - 1$. If $\zeta \ne 0$, set $s \leftarrow s + 1$, output $I_s = (\bar{o}?\ z_l\mathbin{:}\zeta)$, and set $z_l \leftarrow s$. Set $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, and return to Z5.
- **Z7.** [Backtrack.] Uncover item $i$ using (14). Then set $\text{Z}[m_l] \leftarrow z_l$ and $\zeta \leftarrow z_l$.
- **Z8.** [Leave level $l$.] Terminate if $l = 0$. Otherwise set $l \leftarrow l - 1$ and go to Z6. $\blacksquare$

*Important:* The '$\text{commit}$' and '$\text{uncommit}$' operations in steps Z5 and Z6 should modify (54)–(57), by calling $\text{cover}(j)$, $\text{hide}(q)$, $\text{uncover}(j)$, and $\text{unhide}(q)$ instead of $\text{cover}'(j)$, $\text{hide}'(q)$, $\text{uncover}'(j)$, and $\text{unhide}'(q)$. These changes cause every step of Algorithm Z to be slightly different from the corresponding step of Algorithm C. (Yet only step Z2 has changed substantially.)

Exercise 253 shows that a few more changes will make Algorithm Z compute the total number of solutions, instead of (or in addition to) outputting a ZDD.

The keys to Algorithm Z's success are the *signatures* computed in step Z2. This computation is easy if there are no secondary items: The signature $\sigma$ is then simply a bit vector of length $N$, containing $1$ in every position $i$ where item $i$ is still active. The computation is, however, somewhat subtler in the presence of secondary items; exercise 254 has the details.

It's instructive to analyze some special cases. For example, suppose Algorithm Z is asked to find the perfect matchings of the complete graph $K_N$. This

<!-- [Vol. 4B | Book Page 121 | PDF Page 141] -->
<a id="page-121"></a>

problem has $N$ primary items $\{1, \ldots, N\}$, and $\binom{N}{2}$ options '$j\ k$' for $1 \le j < k \le N$. We noted earlier, in the discussion preceding (87), that every item list on level $l$ has exactly $N - 1 - 2l$ options, regardless of the choices made in step Z3. If we always choose the smallest uncovered item, step Z2 will compute exactly $\binom{N-l}{l}$ different signatures on level $l$, namely the signatures in which items $\{1, \ldots, l\}$ are covered and so are $l$ of the other items $\{l + 1, \ldots, N\}$. Hence the total number of cache entries is $\sum_{l=0}^N \binom{N-l}{l} = F_{N+1}$, a Fibonacci number(!). (See exercise 1.2.8–16.) Moreover, the main loops in steps Z5 and Z6 are executed $(N - 1 - 2l)\binom{N-l}{l}$ times at level $l$, since steps Z3 and Z4 are executed $\binom{N-l}{l}$ times.

In fact, when $N$ is even, the ZDD that is output for all perfect matchings of $K_N$ turns out to have exactly $\sum_{l=0}^N (N - 1 - 2l)\binom{N-l}{l} + 2$ nodes, which is approximately $\frac{N}{5} F_{N+1}$. Exercise 255 shows that the total running time to compute this ZDD is $\Theta(N^2 F_N) = \Theta(N^2 \phi^N)$; and the same estimate holds also when $N$ is odd and the ZDD has only one node '$\bot$'. This is much smaller than the time needed by Algorithm X, which is $\Theta((N/e)^{N/2})$.

More concretely, Algorithm X computes the $2{,}027{,}025$ perfect matchings of $K_{16}$ in about $360$ megamems, using about $6$ kilobytes of memory. Algorithm Z needs only about $2$ megamems to characterize those matchings with a $10{,}228$-node ZDD; but it uses $2.5$ megabytes of memory. For $K_{32}$ there are $191{,}898{,}783{,}962{,}510{,}625$ perfect matchings, and the difference is even more dramatic: Algorithm X costs about $34$ thousand petamems and $25$ kilobytes; Algorithm Z costs about $16$ gigamems and $85$ megabytes, for a ZDD with $48$ meganodes.

This example illustrates several important points: (1) Algorithm Z can greatly reduce the running time of Algorithm X (or Algorithm C), trading time for space. (2) These improvements can also be achieved for problems that have no solutions, like matchings of $K_{2q+1}$. (3) The number of nodes in the ZDD that is output might greatly exceed the number of memos in Algorithm Z's cache.

Let's take a closer look at the ZDDs. The output for $N = 8$ is, schematically,

![Schematic ZDD output for N = 8 perfect matchings of K_8 (123)](../../assets/vol4b/eq_7_2_2_1_123.png)

$$\tag{123}$$

where, for example, '$\text{\ovalbox{\scriptsize 00101101}}$' represents nodes for the signature $00101101$.

<!-- [Vol. 4B | Book Page 122 | PDF Page 142] -->
<a id="page-122"></a>

A signature represents a subproblem. If that subproblem has at least one solution, the ZDD for the full problem will have a subZDD that specifies all solutions of the subproblem. And if the signature is in cache location $\text{S}[t]$, the root of the corresponding subZDD will be stored in $\text{Z}[t]$, at the end of step Z7.

This subZDD has a very special structure, illustrated in (123). Suppose we branch on item $i$ when working on signature $\sigma$; and suppose solutions are found for options $o_1$, $o_2$, $\ldots$, $o_k$ in the list for item $i$. Then there will be subZDDs rooted at $\zeta_1$, $\zeta_2$, $\ldots$, $\zeta_k$, associated with the subproblems whose signatures are $\sigma \setminus o_1$, $\sigma \setminus o_2$, $\ldots$, $\sigma \setminus o_k$. The net effect of steps Z3–Z6 is to construct a subZDD for $\sigma$ that essentially begins with $k$ conditional instructions:

$$o_k?\ \zeta_k\mathbin{:}\ \ldots\ o_2?\ \zeta_2\mathbin{:}\ o_1?\ \zeta_1\mathbin{:}\ \bot. \tag{124}$$

(The ZDD is constructed from bottom to top, so it tests $o_k$ first.)

For example, '$\text{\ovalbox{\scriptsize 00101101}}$' in (123) is the root of the subZDD for the subproblem that needs to cover $\{3, 5, 6, 8\}$. We branch on item $3$, whose list has the three options '$3\ 5$', '$3\ 6$', '$3\ 8$'. Three branch instructions are output,

$$I_\theta = (\overline{3\ 5}?\ 0\mathbin{:}\gamma), \qquad I_\eta = (\overline{3\ 6}?\ \theta\mathbin{:}\beta), \qquad I_\zeta = (\overline{3\ 8}?\ \eta\mathbin{:}\alpha);$$

here $\gamma$, $\beta$, $\alpha$ are the subZDDs for signatures $00000101$, $00001001$, $00001100$, respectively. The subZDD for $00101101$ begins at $\zeta$.

Thus (123) illustrates a ZDD with $1 \cdot 7 + 7 \cdot 5 + 15 \cdot 3 + 10 \cdot 1 + 2 = 99$ nodes. Notice that the dotted links always go either to $\bot$ or to an "invisible" node, which is one of the $k - 1$ subsidiary nodes in a chain of branches such as (124). Every invisible node has a single parent. But there is one visible node for each successful signature, and a visible node may have many parents.

Exercises 256–262 discuss a number of examples where Algorithm Z gives spectacular improvements over Algorithm X (and over Algorithm C when colors are involved). Many additional examples could also be given. But most of the exact cover problems we've been considering in our examples do *not* have an abundance of common subproblems, so they reap little benefit from the memo cache.

For example, consider our old standby, the problem of Langford pairs. Algorithm X needs $15\text{ G}\mu$ to show that there are no solutions when $n = 14$; Algorithm Z reduces this slightly, to $11\text{ G}\mu$. Algorithm X needs $1153\text{ G}\mu$ to list the $326{,}721{,}800$ solutions for $n = 16$; Algorithm Z computes that number in $450\text{ G}\mu$; but it needs $20$ *gigabytes* of memory, and produces a ZDD of $500$ million nodes!

Similarly, Algorithm Z is not the method of choice for the $n$ queens problem, or for word-packing problems, although it does yield modest speedups more often than one might suspect. Exercise 263 surveys some typical examples.

#### Summary

We began this section by observing that simple properties of linked lists can enhance the efficiency of backtracking, especially when applied to exact cover problems (XC). Then we noticed that a wide variety of combinatorial tasks, going well beyond matching, turn out to be special cases of exact covering.

The most important "takeaway," however, has been the fact that *color codes* lead to a significant generalization of the classical exact cover problem.

<!-- [Vol. 4B | Book Page 123 | PDF Page 143] -->
<a id="page-123"></a>

Indeed, the general XCC problem, "exact covering with colors," has a truly extraordinary number of applications. The exercises below exhibit dozens and dozens of instructive problems that are quite naturally describable in terms of "options," which involve "items" that may or may not be colored in certain ways. We've discussed Algorithm X (for XC problems) and Algorithm C (for XCC problems); and the good news is that those algorithms are almost identical.

Furthermore, we've seen how to extend Algorithm C in several directions: Algorithm M handles the general MCC problem, which allows items to be covered with different ranges of multiplicities. Algorithm $\text{C}^\$$ associates a cost with each option, and finds XCC solutions of minimum total cost. Algorithm Z produces XCC solutions as ZDDs, which can be manipulated and optimized in other ways.

#### Historical notes

The basic idea of (2) was introduced by H. Hitotumatu and K. Noshita [*Information Processing Letters* **8** (1979), 174–175], who applied it to the $n$ queens problem. Algorithm 7.2.1.2X, which was published by J. S. Rohl in 1983, can be regarded as a simplified version of dancing links, for cases when singly linked lists suffice. (Indeed, as Rohl observed, the $n$ queens problem is such a case.) Its extension to exact cover problems in general, as in Algorithm X above, was the subject of the author's tribute to C. A. R. Hoare in *Millennial Perspectives in Computer Science* (2000), 187–214, where numerous examples were given. [That paper was subsequently reprinted with additions and corrections as Chapter 38 of *FGbook*.] His original implementation, called DLX, used a more complex data structure than (10), involving nodes with four-way links.

Knuth extended Algorithm X to Algorithm C in November 2000, while thinking about two-dimensional de Bruijn sequences. A special case of Algorithm M, in which all multiplicities are fixed, followed in August 2004, when he was thinking about packing various sizes of bricks into boxes. The current form of Algorithm M was developed in January 2017, after he'd studied an independent generalization of Algorithm X that Wei-Hwa Huang had written in 2007.

The first computer programs for exact cover problems were developed independently by J. F. Pierce [*Management Science* **15** (1968), 191–209] and by R. S. Garfinkel and G. L. Nemhauser [*Operations Research* **17** (1969), 848–856]. In both cases the given options each had an associated cost, and the goal was to obtain minimum-cost solutions instead of arbitrary solutions. Both algorithms were similar, although they used different ways to prune nonoptimum choices: Items were chosen for branching according to a fixed, precomputed order, and options were represented as bit vectors. An option was never removed from its item list; it would repeatedly be rejected if its bits intersected with previously chosen items. (*Caution:* Literature from the operations research community traditionally reverses the roles of rows and columns in matrices like (5). For them, items are rows and options are columns, even though bit vectors look like rows.)

The concept of "dancing with ZDDs" was introduced by M. Nishino, N. Yasuda, S. Minato, and M. Nagata, in the *AAAI Conference on Artificial Intelligence* **31** (2017), 868–874, where they presented the special case of Algorithm Z in which all items are primary.
