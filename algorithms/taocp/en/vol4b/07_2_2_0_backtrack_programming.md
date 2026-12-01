<!-- [Vol. 4B | Book Page 30 | PDF Page 50] -->
<a id="page-30"></a>

> *Nowhere to go but out,*
> *Nowhere to come but back.*
> — BEN KING, in *The Sum of Life* (c. 1893)
>
> *Lewis back-tracked the original route up the Missouri.*
> — LEWIS R. FREEMAN, in *National Geographic Magazine* (1928)
>
> *When you come to one legal road that’s blocked,*
> *you back up and try another.*
> — PERRY MASON, in *The Case of the Black-Eyed Blonde* (1944)

## 7.2.2. Backtrack Programming

Now that we know how to generate simple combinatorial patterns such as tuples, permutations, combinations, partitions, and trees, we’re ready to tackle more exotic patterns that have subtler and less uniform structure. Instances of almost *any* desired pattern can be generated systematically, at least in principle, if we organize the search carefully. Such a method was christened “backtrack” by R. J. Walker in the 1950s, because it is basically a way to examine all fruitful possibilities while exiting gracefully from situations that have been fully explored.

Most of the patterns we shall deal with can be cast in a simple, general framework: We seek all sequences $x_1 x_2 \dots x_n$ for which some property $P_n(x_1, x_2, \dots, x_n)$ holds, where each item $x_k$ belongs to some given domain $D_k$ of integers. The backtrack method, in its most elementary form, involves the invention of intermediate “cutoff” properties $P_l(x_1, \dots, x_l)$ for $1 \le l < n$, such that
$$\begin{align}
P_l(x_1, \dots, x_l) &\text{ is true whenever } P_{l+1}(x_1, \dots, x_{l+1}) \text{ is true;} \tag{1} \\
P_l(x_1, \dots, x_l) &\text{ is fairly easy to test, if } P_{l-1}(x_1, \dots, x_{l-1}) \text{ holds.} \tag{2}
\end{align}$$
(We assume that $P_0()$ is always true. Exercise 1 shows that all of the basic patterns studied in Section 7.2.1 can easily be formulated in terms of domains $D_k$ and cutoff properties $P_l$.) Then we can proceed lexicographically as follows:

**Algorithm B** (*Basic backtrack*). Given domains $D_k$ and properties $P_l$ as above, this algorithm visits all sequences $x_1 x_2 \dots x_n$ that satisfy $P_n(x_1, x_2, \dots, x_n)$.

- **B1.** [Initialize.] Set $l \leftarrow 1$, and initialize the data structures needed later.
- **B2.** [Enter level $l$.] (Now $P_{l-1}(x_1, \dots, x_{l-1})$ holds.) If $l > n$, visit $x_1 x_2 \dots x_n$ and go to B5. Otherwise set $x_l \leftarrow \min D_l$, the smallest element of $D_l$.
- **B3.** [Try $x_l$.] If $P_l(x_1, \dots, x_l)$ holds, update the data structures to facilitate testing $P_{l+1}$, set $l \leftarrow l + 1$, and go to B2.
- **B4.** [Try again.] If $x_l \ne \max D_l$, set $x_l$ to the next larger element of $D_l$ and return to B3.
- **B5.** [Backtrack.] Set $l \leftarrow l - 1$. If $l > 0$, downdate the data structures by undoing the changes recently made in step B3, and return to B4. (Otherwise stop.) $\blacksquare$

The main point is that if $P_l(x_1, \dots, x_l)$ is false in step B3, we needn’t waste time trying to append any further values $x_{l+1} \dots x_n$. Thus we can often rule out huge regions of the space of all potential solutions. A second important point is that very little memory is needed, although there may be many, many solutions.

<!-- [Vol. 4B | Book Page 31 | PDF Page 51] -->
<a id="page-31"></a>

For example, let’s consider the classic *problem of $n$ queens*: In how many ways can $n$ queens be placed on an $n \times n$ board so that no two are in the same row, column, or diagonal? We can suppose that one queen is in each row, and that the queen in row $k$ is in column $x_k$, for $1 \le k \le n$. Then each domain $D_k$ is $\{1, 2, \dots, n\}$; and $P_n(x_1, \dots, x_n)$ is the condition that
$$x_j \ne x_k \quad \text{and} \quad |x_k - x_j| \ne k - j, \qquad \text{for } 1 \le j < k \le n. \tag{3}$$
(If $x_j = x_k$ and $j < k$, two queens are in the same column; if $|x_k - x_j| = k - j$, they’re in the same diagonal.)

This problem is easy to set up for Algorithm B, because we can let property $P_l(x_1, \dots, x_l)$ be the same as (3) but restricted to $1 \le j < k \le l$. Condition (1) is clear; and so is condition (2), because $P_l$ requires testing (3) only for $k = l$ when $P_{l-1}$ is known. Notice that $P_1(x_1)$ is always true in this example.

One of the best ways to learn about backtracking is to execute Algorithm B by hand in the special case $n = 4$ of the $n$ queens problem: First we set $x_1 \leftarrow 1$. Then when $l = 2$ we find $P_2(1, 1)$ and $P_2(1, 2)$ false; hence we don’t get to $l = 3$ until trying $x_2 \leftarrow 3$. Then, however, we’re stuck, because $P_3(1, 3, x)$ is false for $1 \le x \le 4$. Backtracking to level $2$, we now try $x_2 \leftarrow 4$; and this allows us to set $x_3 \leftarrow 2$. However, we’re stuck again, at level $4$; and this time we must back up all the way to level $1$, because there are no further valid choices at levels $3$ and $2$. The next choice $x_1 \leftarrow 2$ does, happily, lead to a solution without much further ado, namely $x_1 x_2 x_3 x_4 = 2413$. And one more solution ($3142$) turns up before the algorithm terminates.

The behavior of Algorithm B is nicely visualized as a tree structure, called a search tree or *backtrack tree*. For example, the backtrack tree for the four queens problem has just $17$ nodes,

![Eq. (4): Backtrack tree for four queens](../../assets/vol4b/eq_7_2_2_4_tree.png)

$$\tag{4}$$

corresponding to the $17$ times step B2 is performed. Here $x_l$ is shown as the label of an edge from level $l - 1$ to level $l$ of the tree. (Level $l$ of the algorithm actually corresponds to the tree’s level $l - 1$, because we’ve chosen to represent patterns using subscripts from $1$ to $n$ instead of from $0$ to $n - 1$ in this discussion.) The *profile* $(p_0, p_1, \dots, p_n)$ of this particular tree — the number of nodes at each level — is $(1, 4, 6, 4, 2)$; and we see that the number of solutions, $p_n = p_4$, is $2$.

Figure 68 shows the corresponding tree when $n = 8$. This tree has $2057$ nodes, distributed according to the profile $(1, 8, 42, 140, 344, 568, 550, 312, 92)$. Thus the early cutoffs facilitated by backtracking have allowed us to find all $92$ solutions by examining only $0.01\%$ of the $8^8 = 16,777,216$ possible sequences $x_1 \dots x_8$. (And $8^8$ is only $0.38\%$ of the $\binom{64}{8} = 4,426,165,368$ ways to put eight queens on the board.)

<!-- [Vol. 4B | Book Page 32 | PDF Page 52] -->
<a id="page-32"></a>

![Fig. 68. The problem of placing eight nonattacking queens has this backtrack tree.](../../assets/vol4b/fig_68_eight_queens_tree.png)

**Fig. 68.** The problem of placing eight nonattacking queens has this backtrack tree.

Notice that, in this case, Algorithm B spends most of its time in the vicinity of level $5$ below the root. Such behavior is typical: The tree for $n = 16$ queens has $1,141,190,303$ nodes, and its profile is $(1, 16, 210, 2236, 19688, 141812, 838816, 3998456, 15324708, 46358876, 108478966, 193892860, 260303408, 253897632, 171158018, 72002088, 14772512)$, concentrated near level $12$.

### Data structures

Backtrack programming is often used when a *huge* tree of possibilities needs to be examined. Thus we want to be able to test property $P_l$ as quickly as possible in step B3.

One way to implement Algorithm B for the $n$ queens problem is to avoid auxiliary data structures and simply to make a bunch of sequential comparisons in that step: “Is $x_l - x_j \in \{j - l, 0, l - j\}$ for some $j < l$?” Assuming that we must access memory whenever referring to $x_j$, given a trial value $x_l$ in a register, such an implementation performs approximately $112$ billion memory accesses when $n = 16$; that’s about $98$ mems per node.

We can do better by introducing three simple arrays. Property $P_l$ in (3) says essentially that the numbers $x_k$ are distinct, and so are the numbers $x_k + k$, and so are the numbers $x_k - k$. Therefore we can use auxiliary Boolean arrays $a_1 \dots a_n$, $b_1 \dots b_{2n-1}$, and $c_1 \dots c_{2n-1}$, where $a_j$ means ‘some $x_k = j$’, $b_j$ means ‘some $x_k + k - 1 = j$’, and $c_j$ means ‘some $x_k - k + n = j$’. Those arrays are readily updated and downdated if we customize Algorithm B as follows:

- **B1\*.** [Initialize.] Set $a_1 \dots a_n \leftarrow 0 \dots 0$, $b_1 \dots b_{2n-1} \leftarrow 0 \dots 0$, $c_1 \dots c_{2n-1} \leftarrow 0 \dots 0$, and $l \leftarrow 1$.
- **B2\*.** [Enter level $l$.] (Now $P_{l-1}(x_1, \dots, x_{l-1})$ holds.) If $l > n$, visit $x_1 x_2 \dots x_n$ and go to B5\*. Otherwise set $t \leftarrow 1$.
- **B3\*.** [Try $t$.] If $a_t = 1$ or $b_{t+l-1} = 1$ or $c_{t-l+n} = 1$, go to B4\*. Otherwise set $a_t \leftarrow 1$, $b_{t+l-1} \leftarrow 1$, $c_{t-l+n} \leftarrow 1$, $x_l \leftarrow t$, $l \leftarrow l + 1$, and go to B2\*.
- **B4\*.** [Try again.] If $t < n$, set $t \leftarrow t + 1$ and return to B3\*.
- **B5\*.** [Backtrack.] Set $l \leftarrow l - 1$. If $l > 0$, set $t \leftarrow x_l$, $c_{t-l+n} \leftarrow 0$, $b_{t+l-1} \leftarrow 0$, $a_t \leftarrow 0$, and return to B4\*. (Otherwise stop.) $\blacksquare$

Notice how step B5\* neatly undoes the updates that step B3\* had made, in the reverse order. Reverse order for downdating is typical of backtrack algorithms,

<!-- [Vol. 4B | Book Page 33 | PDF Page 53] -->
<a id="page-33"></a>

although there is some flexibility; we could, for example, have restored $a_t$ before $b_{t+l-1}$ and $c_{t-l+n}$, because those arrays are independent.

The auxiliary arrays $a$, $b$, $c$ make it easy to test property $P_l$ at the beginning of step B3\*, but we must also access memory when we update them and downdate them. Does that cost us more than it saves? Fortunately, no: The running time for $n = 16$ goes down to about $34$ billion mems, roughly $30$ mems per node.

Furthermore we could keep the bit vectors $a$, $b$, $c$ entirely in registers, on a machine with 64-bit registers, assuming that $n \le 32$. Then there would be just two memory accesses per node, namely to store $x_l \leftarrow t$ and later to fetch $t \leftarrow x_l$. However, quite a lot of in-register computation would become necessary.

### Walker’s method

The 1950s-era programs of R. J. Walker organized backtracking in a somewhat different way. Instead of letting $x_l$ run through all elements of $D_l$, he calculated and stored the set
$$S_l \leftarrow \bigl\{ x \in D_l \bigm| P_l(x_1, \dots, x_{l-1}, x) \text{ holds} \bigr\} \tag{5}$$
upon entry to each node at level $l$. This computation can often be done efficiently all at once, instead of piecemeal, because some cutoff properties make it possible to combine steps that would otherwise have to be repeated for each $x \in D_l$. In essence, he used the following variant of Algorithm B:

**Algorithm W** (*Walker’s backtrack*). Given domains $D_k$ and cutoffs $P_l$ as above, this algorithm visits all sequences $x_1 x_2 \dots x_n$ that satisfy $P_n(x_1, x_2, \dots, x_n)$.

- **W1.** [Initialize.] Set $l \leftarrow 1$, and initialize the data structures needed later.
- **W2.** [Enter level $l$.] (Now $P_{l-1}(x_1, \dots, x_{l-1})$ holds.) If $l > n$, visit $x_1 x_2 \dots x_n$ and go to W4. Otherwise determine the set $S_l$ as in (5).
- **W3.** [Try to advance.] If $S_l$ is nonempty, set $x_l \leftarrow \min S_l$, update the data structures to facilitate computing $S_{l+1}$, set $l \leftarrow l + 1$, and go to W2.
- **W4.** [Backtrack.] Set $l \leftarrow l - 1$. If $l > 0$, downdate the data structures by undoing changes made in step W3, set $S_l \leftarrow S_l \setminus x_l$, and retreat to W3. $\blacksquare$

Walker applied this method to the $n$ queens problem by computing $S_l = U \setminus A_l \setminus B_l \setminus C_l$, where $U = D_l = \{1, \dots, n\}$ and
$$A_l = \{x_j \mid 1 \le j < l\}, \quad B_l = \{x_j + j - l \mid 1 \le j < l\}, \quad C_l = \{x_j - j + l \mid 1 \le j < l\}. \tag{6}$$
He represented these auxiliary sets by bit vectors $a$, $b$, $c$, analogous to (but different from) the bit vectors of Algorithm B\* above. Exercise 10 shows that the updating in step W3 is easy, using bitwise operations on $n$-bit numbers; furthermore, no downdating is needed in step W4. The corresponding run time when $n = 16$ turns out to be just $9.1$ gigamems, or $8$ mems per node.

Let $Q(n)$ be the number of solutions to the $n$ queens problem. Then we have
$$\begin{array}{rccccccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
Q(n) = & 1 & 1 & 0 & 0 & 2 & 10 & 4 & 40 & 92 & 352 & 724 & 2680 & 14200 & 73712 & 365596 & 2279184 & 14772512
\end{array}$$
and the values for $n \le 11$ were computed independently by several people during the nineteenth century. Small cases were relatively easy; but when T. B. Sprague

<!-- [Vol. 4B | Book Page 34 | PDF Page 54] -->
<a id="page-34"></a>

had finished computing $Q(11)$ he remarked that “This was a very heavy piece of work, and occupied most of my leisure time for several months. . . . It will, I imagine, be scarcely possible to obtain results for larger boards, unless a number of persons co-operate in the work.” [See *Proc. Edinburgh Math. Soc.* **17** (1899), 43–68; Sprague was the leading actuary of his day.] Nevertheless, H. Onnen went on to evaluate $Q(12) = 14,200$ — an astonishing feat of hand calculation — in 1910. [See W. Ahrens, *Math. Unterhaltungen und Spiele* **2**, second edition (1918), 344.]

All of these hard-won results were confirmed in 1960 by R. J. Walker, using the SWAC computer at UCLA and the method of exercise 10. Walker also computed $Q(13)$; but he couldn’t go any further with the machine available to him at the time. The next step, $Q(14)$, was computed by Michael D. Kennedy at the University of Tennessee in 1963, commandeering an IBM 1620 for $120$ hours. S. R. Bunch evaluated $Q(15)$ in 1974 at the University of Illinois, using about two hours on an IBM System 360-75; then J. R. Bitner found $Q(16)$ after about three hours on the same computer, but with an improved method.

Computers and algorithms have continued to get better, of course, and such results are now obtained almost instantly. Hence larger and larger values of $n$ lie at the frontier. The whopping value $Q(27) = 234,907,967,154,122,528$, found in 2016 by Thomas B. Preußer and Matthias R. Engelhardt, probably won’t be exceeded for awhile! [See *J. Signal Processing Systems* **88** (2017), 185–201. This distributed computation occupied a dynamic cluster of diverse FPGA devices for $383$ days; those devices provided a total peak of more than $7000$ custom-designed hardware solvers to handle $2,024,110,796$ independent subproblems.]

### Permutations and Langford pairs

Every solution $x_1 \dots x_n$ to the $n$ queens problem is a permutation of $\{1, \dots, n\}$, and many other problems are permutation-based. Indeed, we’ve already seen Algorithm 7.2.1.2X, which is an elegant backtrack procedure specifically designed for special kinds of permutations. When that algorithm begins to choose the value of $x_l$, it makes all of the appropriate elements $\{1, 2, \dots, n\} \setminus \{x_1, \dots, x_{l-1}\}$ conveniently accessible in a linked list.

We can get further insight into such data structures by returning to the problem of Langford pairs, which was discussed at the very beginning of Chapter 7. That problem can be reformulated as the task of finding all permutations of $\{1, 2, \dots, n\} \cup \{-1, -2, \dots, -n\}$ with the property that
$$x_j = k \quad \text{implies} \quad x_{j+k+1} = -k, \qquad \text{for } 1 \le j \le 2n \text{ and } 1 \le k \le n. \tag{7}$$
For example, when $n = 4$ there are two solutions, namely $234\bar{2}1\bar{3}\bar{1}\bar{4}$ and $413\bar{1}2\bar{4}\bar{3}\bar{2}$. (As usual we find it convenient to write $\bar{1}$ for $-1$, $\bar{2}$ for $-2$, etc.) Notice that if $x = x_1 x_2 \dots x_{2n}$ is a solution, so is its “dual” $-x^R = (-x_{2n})\dots(-x_2)(-x_1)$.

Here’s a Langford-inspired adaptation of Algorithm 7.2.1.2X, with the former notation modified slightly to match Algorithms B and W: We want to maintain pointers $p_0 p_1 \dots p_n$ such that, if the positive integers not already present in $x_1 \dots x_{l-1}$ are $k_1 < k_2 < \cdots < k_t$ when we’re choosing $x_l$, we have the linked list
$$p_0 = k_1, \quad p_{k_1} = k_2, \quad \dots, \quad p_{k_{t-1}} = k_t, \quad p_{k_t} = 0. \tag{8}$$
Such a condition turns out to be easy to maintain.

<!-- [Vol. 4B | Book Page 35 | PDF Page 55] -->
<a id="page-35"></a>

**Algorithm L** (*Langford pairs*). This algorithm visits all solutions $x_1 \dots x_{2n}$ to (7) in lexicographic order, using pointers $p_0 p_1 \dots p_n$ that satisfy (8), and also using an auxiliary array $y_1 \dots y_{2n}$ for backtracking.

- **L1.** [Initialize.] Set $x_1 \dots x_{2n} \leftarrow 0 \dots 0$, $p_k \leftarrow k + 1$ for $0 \le k < n$, $p_n \leftarrow 0$, $l \leftarrow 1$.
- **L2.** [Enter level $l$.] Set $k \leftarrow p_0$. If $k = 0$, visit $x_1 x_2 \dots x_{2n}$ and go to L5. Otherwise set $j \leftarrow 0$, and while $x_l < 0$ set $l \leftarrow l + 1$.
- **L3.** [Try $x_l = k$.] (At this point we have $k = p_j$.) If $l + k + 1 > 2n$, go to L5. Otherwise, if $x_{l+k+1} = 0$, set $x_l \leftarrow k$, $x_{l+k+1} \leftarrow -k$, $y_l \leftarrow j$, $p_j \leftarrow p_k$, $l \leftarrow l + 1$, and return to L2.
- **L4.** [Try again.] (We’ve found all solutions that begin with $x_1 \dots x_{l-1} k$ or something smaller.) Set $j \leftarrow k$ and $k \leftarrow p_j$, then go to L3 if $k \ne 0$.
- **L5.** [Backtrack.] Set $l \leftarrow l - 1$. If $l > 0$ do the following: While $x_l < 0$, set $l \leftarrow l - 1$. Then set $k \leftarrow x_l$, $x_l \leftarrow 0$, $x_{l+k+1} \leftarrow 0$, $j \leftarrow y_l$, $p_j \leftarrow k$, and go back to L4. Otherwise terminate the algorithm. $\blacksquare$

Careful study of these steps will reveal how everything fits together nicely. Notice that, for example, step L3 removes $k$ from the linked list (8) by simply setting $p_j \leftarrow p_k$. That step also sets $x_{l+k+1} \leftarrow -k$, in accordance with (7), so that we can skip over position $l + k + 1$ when we encounter it later in step L2.

The main point of Algorithm L is the somewhat subtle way in which step L5 undoes the deletion operation by setting $p_j \leftarrow k$. The pointer $p_k$ still retains the appropriate link to the next element in the list, *because $p_k$ has not been changed by any of the intervening updates*. (Think about it.) This is the germ of an idea called “dancing links” that we will explore in Section 7.2.2.1.

To draw the search tree corresponding to a run of Algorithm L, we can label the edges with the positive choices of $x_l$ as we did in (4), while labeling the nodes with any previously set negative values that are passed over in step L2. For instance the tree for $n = 4$ is

![Eq. (9): Search tree for Langford pairs n=4](../../assets/vol4b/eq_7_2_2_9_langford_tree.png)

$$\tag{9}$$

Solutions appear at depth $n$ in this tree, even though they involve $2n$ values $x_1 x_2 \dots x_{2n}$.

Algorithm L sometimes makes false starts and doesn’t realize the problem until probing further than necessary. Notice that the value $x_l = k$ can appear only when $l + k + 1 \le 2n$; hence if we haven’t seen $k$ by the time $l$ reaches $2n - k - 1$, we’re *forced* to choose $x_l = k$. For example, the branch $12\bar{1}$ in (9) needn’t be pursued, because $4$ must appear in $\{x_1, x_2, x_3\}$. Exercise 20 explains how to incorporate this cutoff principle into Algorithm L. When $n = 17$, it reduces the number of nodes in the search tree from $1.29$ trillion to $330$ billion,

<!-- [Vol. 4B | Book Page 36 | PDF Page 56] -->
<a id="page-36"></a>

and reduces the running time from $25.0$ teramems to $8.1$ teramems. (The amount of work has gone up from $19.4$ mems per node to $24.4$ mems per node, because of the extra tests for cutoffs, yet there’s a significant overall reduction.)

Furthermore, we can “break the symmetry” by ensuring that we don’t consider both a solution and its dual. This idea, exploited in exercise 21, reduces the search tree to just $160$ billion nodes and costs just $3.94$ teramems — that’s $24.6$ mems per node.

### Word rectangles

Let’s look next at a problem where the search domains $D_l$ are much larger. An $m \times n$ *word rectangle* is an array of $n$-letter words\* whose columns are $m$-letter words. For example,
$$\begin{matrix}
\texttt{S} & \texttt{T} & \texttt{A} & \texttt{T} & \texttt{U} & \texttt{S} \\
\texttt{L} & \texttt{O} & \texttt{W} & \texttt{E} & \texttt{S} & \texttt{T} \\
\texttt{U} & \texttt{T} & \texttt{O} & \texttt{P} & \texttt{I} & \texttt{A} \\
\texttt{M} & \texttt{A} & \texttt{K} & \texttt{I} & \texttt{N} & \texttt{G} \\
\texttt{S} & \texttt{L} & \texttt{E} & \texttt{D} & \texttt{G} & \texttt{E}
\end{matrix} \tag{10}$$
is a $5 \times 6$ word rectangle whose columns all belong to $\texttt{WORDS}(5757)$, the collection of $5$-letter words in the Stanford GraphBase. To find such patterns, we can suppose that column $l$ contains the $x_l$th most common $5$-letter word, where $1 \le x_l \le 5757$ for $1 \le l \le 6$; hence there are $5757^6 = 36,406,369,848,837,732,146,649$ ways to choose the columns. In (10) we have $x_1 \dots x_6 = 1446\ 185\ 1021\ 2537\ 66\ 255$. Of course very few of those choices will yield suitable rows; but backtracking will hopefully help us to find all solutions in a reasonable amount of time.

We can set this problem up for Algorithm B by storing the $n$-letter words in a trie (see Section 6.3), with one trie node of size $26$ for each $l$-letter prefix of a legitimate word, $0 \le l \le n$.

For example, such a trie for $n = 6$ represents $15727$ words with $23667$ nodes. The prefix $\texttt{ST}$ corresponds to node number $260$, whose $26$ entries are
$$(484, 0, 0, 0, 1589, 0, 0, 0, 2609, 0, 0, 0, 0, 0, 1280, 0, 0, 251, 0, 0, 563, 0, 0, 0, 1621, 0); \tag{11}$$
this means that $\texttt{STA}$ is node $484$, $\texttt{STE}$ is node $1589$, $\dots$, $\texttt{STY}$ is node $1621$, and there are no $6$-letter words beginning with $\texttt{STB}$, $\texttt{STC}$, $\dots$, $\texttt{STX}$, $\texttt{STZ}$. A slightly different convention is used for prefixes of length $n - 1$; for example, the entries for node $580$, ‘$\texttt{CORNE}$’, are
$$(3879, 0, 0, 3878, 0, 0, 0, 0, 0, 0, 0, 9602, 0, 0, 0, 0, 0, 171, 0, 5013, 0, 0, 0, 0, 0, 0), \tag{12}$$
meaning that $\texttt{CORNEA}$, $\texttt{CORNED}$, $\texttt{CORNEL}$, $\texttt{CORNER}$, and $\texttt{CORNET}$ are ranked $3879$, $3878$, $9602$, $171$, and $5013$ in the list of $6$-letter words.

> \* Whenever five-letter words are used in the examples of this book, they’re taken from the 5757 Stanford GraphBase words as explained at the beginning of Chapter 7. Words of other lengths are taken from *The Official SCRABBLE$^\circledR$ Players Dictionary*, fourth edition (Hasbro, 2005), because those words have been incorporated into many widely available computer games. Such words have been ranked according to the British National Corpus of 2007 — where ‘$\texttt{the}$’ occurs $5,405,633$ times and the next-most common word, ‘$\texttt{of}$’, occurs roughly half as often ($3,021,525$). The OSPD4 list includes respectively ($101$, $1004$, $4002$, $8887$, $15727$, $23958$, $29718$, $29130$, $22314$, $16161$, $11412$) words of lengths ($2$, $3$, $\dots$, $12$), of which ($97$, $771$, $2451$, $4474$, $6910$, $8852$, $9205$, $8225$, $6626$, $4642$, $3061$) occur at least six times in the British National Corpus.

<!-- [Vol. 4B | Book Page 37 | PDF Page 57] -->
<a id="page-37"></a>

Suppose $x_1$ and $x_2$ specify the $5$-letter column-words $\texttt{SLUMS}$ and $\texttt{TOTAL}$ as in (10). Then the trie tells us that the next column-word $x_3$ must have the form $c_1 c_2 c_3 c_4 c_5$ where $c_1 \in \{\texttt{A}, \texttt{E}, \texttt{I}, \texttt{O}, \texttt{R}, \texttt{U}, \texttt{Y}\}$, $c_2 \notin \{\texttt{E}, \texttt{H}, \texttt{J}, \texttt{K}, \texttt{Y}, \texttt{Z}\}$, $c_3 \in \{\texttt{E}, \texttt{M}, \texttt{O}, \texttt{T}\}$, $c_4 \notin \{\texttt{A}, \texttt{B}, \texttt{O}\}$, and $c_5 \in \{\texttt{A}, \texttt{E}, \texttt{I}, \texttt{O}, \texttt{U}, \texttt{Y}\}$. (There are $221$ such words.)

Let $a_{l1} \dots a_{lm}$ be the trie nodes corresponding to the prefixes of the first $l$ columns of a partial solution to the word rectangle problem. This auxiliary array enables Algorithm B to find all solutions, as explained in exercise 24. It turns out that there are exactly $625,415$ valid $5 \times 6$ word rectangles, according to our conventions; and the method of exercise 24 needs about $19$ teramems of computation to find them all. In fact, the profile of the search tree is
$$(1,\ 5757,\ 2458830,\ 360728099,\ 579940198,\ 29621728,\ 625415), \tag{13}$$
indicating for example that just $360,728,099$ of the $5757^3 = 190,804,533,093$ choices for $x_1 x_2 x_3$ will lead to valid prefixes of $6$-letter words.

With care, exercise 24’s running time can be significantly decreased, once we realize that every node of the search tree for $1 \le l \le n$ requires testing $5757$ possibilities for $x_l$ in step B3. If we build a more elaborate data structure for the $5$-letter words, so that it becomes easy to run though all words that have a specific letter in a specific position, we can refine the algorithm so that the average number of possibilities per level that need to be investigated becomes only
$$(5757.0,\ 1697.9,\ 844.1,\ 273.5,\ 153.5,\ 100.8); \tag{14}$$
the total running time then drops to $1.15$ teramems. Exercise 25 has the details. And exercise 28 discusses a method that’s faster yet.

### Commafree codes

Our next example deals entirely with *four*-letter words. But it’s not obscene; it’s an intriguing question of coding theory. The problem is to find a set of four-letter codewords that can be decoded even if we don’t put spaces or other delimiters between them. If we take any message that’s formed from strings of the set by simply concatenating them together, $\texttt{likethis}$, and if we look at any seven consecutive letters $\dots x_1 x_2 x_3 x_4 x_5 x_6 x_7 \dots$, exactly one of the four-letter substrings $x_1 x_2 x_3 x_4$, $x_2 x_3 x_4 x_5$, $x_3 x_4 x_5 x_6$, $x_4 x_5 x_6 x_7$ will be a codeword. Equivalently, if $x_1 x_2 x_3 x_4$ and $x_5 x_6 x_7 x_8$ are codewords, then $x_2 x_3 x_4 x_5$ and $x_3 x_4 x_5 x_6$ and $x_4 x_5 x_6 x_7$ aren’t. (For example, $\texttt{iket}$ isn’t.) Such a set is called a “commafree code” or a “self-synchronizing block code” of length four.

Commafree codes were introduced by F. H. C. Crick, J. S. Griffith, and L. E. Orgel [*Proc. National Acad. Sci.* **43** (1957), 416–421], and studied further by S. W. Golomb, B. Gordon, and L. R. Welch [*Canadian Journal of Mathematics* **10** (1958), 202–209], who considered the general case of $m$-letter alphabets and $n$-letter words. They constructed optimum commafree codes for all $m$ when $n = 2$, $3$, $5$, $7$, $9$, $11$, $13$, and $15$; and optimum codes for all $m$ were subsequently found also for $n = 17$, $19$, $21$, $\dots$ (see exercise 37). We will focus our attention on the four-letter case here ($n = 4$), partly because that case is still very far from being resolved, but mostly because the task of finding such codes is especially instructive. Indeed, our discussion will lead us naturally to an understanding of several significant techniques that are important for backtrack programming in general.

<!-- [Vol. 4B | Book Page 38 | PDF Page 58] -->
<a id="page-38"></a>

To begin, we can see immediately that a commafree codeword cannot be “periodic,” like $\texttt{dodo}$ or $\texttt{gaga}$. Such a string already appears within two adjacent copies of itself. Thus we’re restricted to *aperiodic* strings like $\texttt{item}$, of which there are $m^4 - m^2$. Notice further that if $\texttt{item}$ has been chosen, we aren’t allowed to include any of its cyclic shifts $\texttt{temi}$, $\texttt{emit}$, or $\texttt{mite}$, because they all appear within $\texttt{itemitem}$. Hence the maximum number of codewords in our commafree code cannot exceed $(m^4 - m^2)/4$.

For example, consider the binary case, $m = 2$, when this maximum is $3$. Can we choose three four-bit “words,” one from each of the cyclic classes
$$\begin{aligned}
[0001] &= \{0001, 0010, 0100, 1000\}, \\
[0011] &= \{0011, 0110, 1100, 1001\}, \\
[0111] &= \{0111, 1110, 1101, 1011\},
\end{aligned} \tag{15}$$
so that the resulting code is commafree? Yes: One solution in this case is simply to choose the smallest word in each class, namely $0001$, $0011$, and $0111$. (Alert readers will recall that we studied the smallest word in the cyclic class of *any* aperiodic string in Section 7.2.1.1, where such words were called *prime strings* and where some of the remarkable properties of prime strings were proved.)

That trick doesn’t work when $m = 3$, however, when there are $(81 - 9)/4 = 18$ cyclic classes. Then we cannot include $1112$ after we’ve chosen $0001$ and $0011$. Indeed, a code that contains $0001$ and $1112$ can’t contain either $0011$ or $0111$.

We could systematically backtrack through $18$ levels, choosing $x_1$ in $[0001]$ and $x_2$ in $[0011]$, etc., and rejecting each $x_l$ as in Algorithm B whenever we discover that $\{x_1, x_2, \dots, x_l\}$ isn’t commafree. For example, if $x_1 = 0010$ and we try $x_2 = 1001$, this approach would backtrack because $x_1$ occurs inside $x_2 x_1$.

But a naïve strategy of that kind, which recognizes failure only after a bad choice has been made, can be vastly improved. If we had been clever enough, we could have looked a little bit ahead, and never even considered the choice $x_2 = 1001$ in the first place. Indeed, after choosing $x_1 = 0010$, we can automatically exclude *all* further words of the form $\ast 001$, such as $2001$ when $m \ge 3$ and $3001$ when $m \ge 4$.

Even better pruning occurs if, for example, we’ve chosen $x_1 = 0001$ and $x_2 = 0011$. Then we can immediately rule out all words of the forms $1\ast\ast\ast$ or $\ast\ast\ast 0$, because $x_1 1\ast\ast\ast$ includes $x_2$ and $\ast\ast\ast 0 x_2$ includes $x_1$. Already we could then deduce, in the case $m \ge 3$, that classes $[0002]$, $[0021]$, $[0111]$, $[0211]$, and $[1112]$ *must* be represented by $0002$, $0021$, $0111$, $0211$, and $2111$, respectively; each of the other three possibilities in those classes has been wiped out!

Thus we see the desirability of a lookahead mechanism.

### Dynamic ordering of choices

Furthermore, we can see from this example that it’s not always good to choose $x_1$, then $x_2$, then $x_3$, and so on when trying to satisfy a general property $P_n(x_1, x_2, \dots, x_n)$ in the setting of Algorithm B. Maybe the search tree will be much smaller if we first choose $x_5$, say, and then turn next to some other $x_j$, depending on the particular value of $x_5$ that was selected. Some orderings might have much better cutoff properties than others, and every branch of the tree is free to choose its variables in any desired order.

<!-- [Vol. 4B | Book Page 39 | PDF Page 59] -->
<a id="page-39"></a>

Indeed, our commafree coding problem for ternary $4$-tuples doesn’t dictate any particular ordering of the $18$ classes that would be likely to keep the search tree small. Therefore, instead of calling those choices $x_1$, $x_2$, $\dots$, $x_{18}$, it’s better to identify them by the various class names, namely $x_{0001}$, $x_{0002}$, $x_{0011}$, $x_{0012}$, $x_{0021}$, $x_{0022}$, $x_{0102}$, $x_{0111}$, $x_{0112}$, $x_{0121}$, $x_{0122}$, $x_{0211}$, $x_{0212}$, $x_{0221}$, $x_{0222}$, $x_{1112}$, $x_{1122}$, $x_{1222}$. (Algorithm 7.2.1.1F is a good way to generate those names.) At every node of the search tree we then can choose a convenient variable on which to branch, based on previous choices. After beginning with $x_{0001} \leftarrow 0001$ at level $1$ we might decide to try $x_{0011} \leftarrow 0011$ at level $2$; and then, as we’ve seen, the choices $x_{0002} \leftarrow 0002$, $x_{0021} \leftarrow 0021$, $x_{0111} \leftarrow 0111$, $x_{0211} \leftarrow 0211$, and $x_{1112} \leftarrow 2111$ are forced, so we should make them at levels $3$ through $7$.

Furthermore, after those forced moves are made, it turns out that they don’t force any others. But only two choices for $x_{0012}$ will remain, while $x_{0122}$ will have three. Therefore it will probably be wiser to branch on $x_{0012}$ rather than on $x_{0122}$ at level $8$. (Incidentally, it also turns out that there *is* no commafree code of length $(m^4 - m^2)/4$ with $x_{0001} = 0001$ and $x_{0011} = 0011$, *except* when $m = 2$.)

It’s easy to adapt Algorithms B and W to allow dynamic ordering. Every node of the search tree can be given a “frame” in which we record the variable being set and the choice that was made. This choice of variable and value can be called a “move” made by the backtrack procedure.

Dynamic ordering can be helpful also after backtracking has taken place. If we continue the example above, where $x_{0001} = 0001$ and we’ve explored all cases in which $x_{0011} = 0011$, we aren’t obliged to continue by trying another value for $x_{0011}$. We do want to remember that $0011$ should no longer be considered legal, until $x_{0001}$ changes; but we could decide to explore next a case such as $x_{0002} \leftarrow 2000$ at level $2$. In fact, $x_{0002} = 2000$ is quickly seen to be impossible in the presence of $0001$ (see exercise 39). An even more efficient choice at level $2$ turns out to be $x_{0012} \leftarrow 0012$, because that branch immediately forces $x_{0002} \leftarrow 0002$, $x_{0022} \leftarrow 0022$, $x_{0122} \leftarrow 0122$, $x_{0222} \leftarrow 0222$, $x_{1222} \leftarrow 1222$, and $x_{0011} \leftarrow 1001$.

### Sequential allocation redux

The choice of a variable and value on which to branch is a delicate tradeoff. We don’t want to devote more time to planning than we’ll save by having a good plan.

If we’re going to benefit from dynamic ordering, we’ll need efficient data structures that will lead to good decisions without much deliberation. On the other hand, elaborate data structures need to be updated whenever we branch to a new level, and they need to be downdated whenever we return from that level. Algorithm L illustrates an efficient mechanism based on linked lists; but sequentially allocated lists are often even more appealing, because they are cache-friendly and they involve fewer accesses to memory.

Assume then that we wish to represent a set of items as an unordered sequential list. The list begins in a cell of memory pointed to by $\texttt{HEAD}$, and $\texttt{TAIL}$ points just beyond the end of the list. For example,

![Eq. (16): Unordered sequential list with HEAD and TAIL](../../assets/vol4b/eq_7_2_2_16_seq_list.png)

$$\tag{16}$$

<!-- [Vol. 4B | Book Page 40 | PDF Page 60] -->
<a id="page-40"></a>

is one way to represent the set $\{1, 3, 4, 9\}$. The number of items currently in the set is $\texttt{TAIL} - \texttt{HEAD}$; thus $\texttt{TAIL} = \texttt{HEAD}$ if and only if the list is empty. If we wish to insert a new item $x$, knowing that $x$ isn’t already present, we simply set
$$\texttt{MEM}[\texttt{TAIL}] \leftarrow x, \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} + 1. \tag{17}$$
Conversely, if $\texttt{HEAD} \le \texttt{P} < \texttt{TAIL}$, we can easily delete $\texttt{MEM}[\texttt{P}]$:
$$\texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \qquad \text{if } \texttt{P} \ne \texttt{TAIL}, \text{ set } \texttt{MEM}[\texttt{P}] \leftarrow \texttt{MEM}[\texttt{TAIL}]. \tag{18}$$
(We’ve tacitly assumed in (17) that $\texttt{MEM}[\texttt{TAIL}]$ is available for use whenever a new item is inserted. Otherwise we would have had to test for memory overflow.)

We can’t delete an item from a list without knowing its $\texttt{MEM}$ location. Thus we will often want to maintain an “inverse list,” assuming that all items $x$ lie in the range $0 \le x < M$. For example, (16) becomes the following, if $M = 10$:

![Eq. (19): Sequential list with inverse list IHEAD](../../assets/vol4b/eq_7_2_2_19_inv_list.png)

$$\tag{19}$$

(Shaded cells have undefined contents.) With this setup, insertion (17) becomes
$$\texttt{MEM}[\texttt{TAIL}] \leftarrow x, \qquad \texttt{MEM}[\texttt{IHEAD} + x] \leftarrow \texttt{TAIL}, \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} + 1, \tag{20}$$
and $\texttt{TAIL}$ will never exceed $\texttt{HEAD} + M$. Similarly, deletion of $x$ becomes
$$\begin{aligned}
\texttt{P} &\leftarrow \texttt{MEM}[\texttt{IHEAD} + x], \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \\
&\text{if } \texttt{P} \ne \texttt{TAIL}, \text{ set } y \leftarrow \texttt{MEM}[\texttt{TAIL}],\ \texttt{MEM}[\texttt{P}] \leftarrow y,\ \texttt{MEM}[\texttt{IHEAD} + y] \leftarrow \texttt{P}.
\end{aligned} \tag{21}$$
For example, after deleting ‘$9$’ from (19) we would obtain this:

![Eq. (22): Sequential list after deleting 9](../../assets/vol4b/eq_7_2_2_22_del9.png)

$$\tag{22}$$

In more elaborate situations we also want to test whether or not a given item $x$ is present. If so, we can keep more information in the inverse list. A particularly useful variation arises when the list that begins at $\texttt{IHEAD}$ contains a *complete* permutation of the values $\{\texttt{HEAD}, \texttt{HEAD} + 1, \dots, \texttt{HEAD} + M - 1\}$, and the memory cells beginning at $\texttt{HEAD}$ contain the inverse permutation — although only the first $\texttt{TAIL} - \texttt{HEAD}$ elements of that list are considered to be “active.”

For example, in our commafree code problem with $m = 3$, we can begin by putting items representing the $M = 18$ cycle classes $[0001]$, $[0002]$, $\dots$, $[1222]$ into memory cells $\texttt{HEAD}$ through $\texttt{HEAD} + 17$. Initially they’re all active, with $\texttt{TAIL} = \texttt{HEAD} + 18$ and $\texttt{MEM}[\texttt{IHEAD} + c] = \texttt{HEAD} + c$ for $0 \le c < 18$. Then whenever we decide to choose a codeword for class $c$, we delete $c$ from the active

<!-- [Vol. 4B | Book Page 41 | PDF Page 61] -->
<a id="page-41"></a>

list by using a souped-up version of (21) that maintains full permutations:
$$\begin{aligned}
\texttt{P} &\leftarrow \texttt{MEM}[\texttt{IHEAD} + c], \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \\
&\text{if } \texttt{P} \ne \texttt{TAIL}, \text{ set } y \leftarrow \texttt{MEM}[\texttt{TAIL}], \quad \texttt{MEM}[\texttt{TAIL}] \leftarrow c, \quad \texttt{MEM}[\texttt{P}] \leftarrow y, \\
&\phantom{\text{if } \texttt{P} \ne \texttt{TAIL}, \text{ set }} \texttt{MEM}[\texttt{IHEAD} + c] \leftarrow \texttt{TAIL}, \quad \texttt{MEM}[\texttt{IHEAD} + y] \leftarrow \texttt{P}.
\end{aligned} \tag{23}$$
Later on, after backtracking to a state where we once again want $c$ to be considered active, we simply set $\texttt{TAIL} \leftarrow \texttt{TAIL} + 1$, because $c$ will already be in place! (This data-structuring technique has been called a *sparse-set representation*; see P. Briggs and L. Torczon, *ACM Letters Prog. Lang. and Syst.* **2** (1993), 59–69.)

### Lists for the commafree problem

The task of finding all four-letter commafree codes of maximum length is not difficult when $m = 3$ and only $18$ cycle classes are involved. But it already becomes challenging when $m = 4$, because we must then deal with $(4^4 - 4^2)/4 = 60$ classes. Therefore we’ll want to give it some careful thought as we try to set it up for backtracking.

The example scenarios for $m = 3$ considered above suggest that we’ll repeatedly want to know the answers to questions such as, “How many words of the form $02\ast\ast$ are still available for selection as codewords?” Redundant data structures, oriented to queries of that kind, appear to be needed. Fortunately, we shall see that there’s a nice way to provide them, using sequential lists as in (19)–(23).

In Algorithm C below, each of the $m^4$ four-letter words is given one of three possible states during the search for commafree codes. A word is *green* if it’s part of the current set of tentative codewords. It is *red* if it’s not currently a candidate for such status, either because it is incompatible with the existing green words or because the algorithm has already examined all scenarios in which it is green in their presence. Every other word is *blue*, and sort of in limbo; the algorithm might or might not decide to make it red or green. All words are initially blue — except for the $m^2$ periodic words, which are permanently red.

We’ll use the Greek letter $\alpha$ to stand for the integer value of a four-letter word $x$ in radix $m$. For example, if $m = 3$ and if $x$ is the word $0102$, then $\alpha = (0102)_3 = 11$. The current state of word $x$ is kept in $\texttt{MEM}[\alpha]$, using one of the arbitrary internal codes $2$ ($\texttt{GREEN}$), $0$ ($\texttt{RED}$), or $1$ ($\texttt{BLUE}$).

The most important feature of the algorithm is that *every blue word $x = x_1 x_2 x_3 x_4$ is potentially present in seven different lists*, called $\texttt{P1}(x)$, $\texttt{P2}(x)$, $\texttt{P3}(x)$, $\texttt{S1}(x)$, $\texttt{S2}(x)$, $\texttt{S3}(x)$, and $\texttt{CL}(x)$, where

- $\texttt{P1}(x)$, $\texttt{P2}(x)$, $\texttt{P3}(x)$ are the blue words matching $x_1\ast\ast\ast$, $x_1 x_2\ast\ast$, $x_1 x_2 x_3\ast$;
- $\texttt{S1}(x)$, $\texttt{S2}(x)$, $\texttt{S3}(x)$ are the blue words matching $\ast\ast\ast x_4$, $\ast\ast x_3 x_4$, $\ast x_2 x_3 x_4$;
- $\texttt{CL}(x)$ hosts the blue words in $\{x_1 x_2 x_3 x_4, x_2 x_3 x_4 x_1, x_3 x_4 x_1 x_2, x_4 x_1 x_2 x_3\}$.

These seven lists begin respectively in $\texttt{MEM}$ locations $\texttt{P1OFF} + p_1(\alpha)$, $\texttt{P2OFF} + p_2(\alpha)$, $\texttt{P3OFF} + p_3(\alpha)$, $\texttt{S1OFF} + s_1(\alpha)$, $\texttt{S2OFF} + s_2(\alpha)$, $\texttt{S3OFF} + s_3(\alpha)$, and $\texttt{CLOFF} + 4\mathit{cl}(\alpha)$; here $(\texttt{P1OFF}, \texttt{P2OFF}, \texttt{P3OFF}, \texttt{S1OFF}, \texttt{S2OFF}, \texttt{S3OFF}, \texttt{CLOFF})$ are respectively $(2m^4, 5m^4, 8m^4, 11m^4, 14m^4, 17m^4, 20m^4)$. We define $p_1((x_1 x_2 x_3 x_4)_m) = (x_1 000)_m$, $p_2((x_1 x_2 x_3 x_4)_m) = (x_1 x_2 00)_m$, $p_3((x_1 x_2 x_3 x_4)_m) = (x_1 x_2 x_3 0)_m$; and $s_1((x_1 x_2 x_3 x_4)_m) = (x_4 000)_m$, $s_2((x_1 x_2 x_3 x_4)_m) = (x_3 x_4 00)_m$, $s_3((x_1 x_2 x_3 x_4)_m) = (x_2 x_3 x_4 0)_m$; and finally $\mathit{cl}((x_1 x_2 x_3 x_4)_m)$ is an internal number, between $0$ and

<!-- [Vol. 4B | Book Page 42 | PDF Page 62] -->
<a id="page-42"></a>

**Table 1**
LISTS USED BY ALGORITHM C ($m = 2$), ENTERING LEVEL 1
$$\scriptsize\begin{array}{r|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|l}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\texttt{0}} & \multicolumn{1}{c}{\texttt{1}} & \multicolumn{1}{c}{\texttt{2}} & \multicolumn{1}{c}{\texttt{3}} & \multicolumn{1}{c}{\texttt{4}} & \multicolumn{1}{c}{\texttt{5}} & \multicolumn{1}{c}{\texttt{6}} & \multicolumn{1}{c}{\texttt{7}} & \multicolumn{1}{c}{\texttt{8}} & \multicolumn{1}{c}{\texttt{9}} & \multicolumn{1}{c}{\texttt{a}} & \multicolumn{1}{c}{\texttt{b}} & \multicolumn{1}{c}{\texttt{c}} & \multicolumn{1}{c}{\texttt{d}} & \multicolumn{1}{c}{\texttt{e}} & \multicolumn{1}{c}{\texttt{f}} & \\ \cline{2-17}
\texttt{0} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{BLUE} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \\ \cline{2-17}
\texttt{10} & & \texttt{20} & \texttt{21} & \texttt{22} & & & \texttt{23} & \texttt{24} & & \texttt{29} & & \texttt{2c} & \texttt{28} & \texttt{2b} & \texttt{2a} & & \\
\texttt{20} & 0001 & 0010 & 0011 & 0110 & 0111 & & & & 1100 & 1001 & 1110 & 1101 & 1011 & & & & \texttt{P1} \\
\texttt{30} & \texttt{25} & & & & & & & & \texttt{2d} & & & & & & & & \\ \cline{2-17}
\texttt{40} & & \texttt{50} & \texttt{51} & \texttt{52} & & & \texttt{54} & \texttt{55} & & \texttt{58} & & \texttt{59} & \texttt{5c} & \texttt{5e} & \texttt{5d} & & \\
\texttt{50} & 0001 & 0010 & 0011 & & 0110 & 0111 & & & 1001 & 1011 & & & 1100 & 1110 & 1101 & & \texttt{P2} \\
\texttt{60} & \texttt{53} & & & & \texttt{56} & & & & \texttt{5a} & & & & \texttt{5f} & & & & \\ \cline{2-17}
\texttt{70} & & \texttt{80} & \texttt{82} & \texttt{83} & & & \texttt{86} & \texttt{87} & & \texttt{88} & & \texttt{8a} & \texttt{8c} & \texttt{8d} & \texttt{8e} & & \\
\texttt{80} & 0001 & & 0010 & 0011 & & & 0110 & 0111 & 1001 & & 1011 & & 1100 & 1101 & 1110 & & \texttt{P3} \\
\texttt{90} & \texttt{81} & & \texttt{84} & & \texttt{84} & & \texttt{88} & & \texttt{89} & & \texttt{8b} & & \texttt{8e} & & \texttt{8f} & & \\ \cline{2-17}
\texttt{a0} & & \texttt{b8} & \texttt{b0} & \texttt{b9} & & & \texttt{b1} & \texttt{bb} & & \texttt{ba} & & \texttt{bd} & \texttt{b2} & \texttt{bc} & \texttt{b3} & & \\
\texttt{b0} & 0010 & 0110 & 1100 & 1110 & & & & & 0001 & 0011 & 1001 & 0111 & 1101 & 1011 & & & \texttt{S1} \\
\texttt{c0} & \texttt{b4} & & & & & & & & \texttt{be} & & & & & & & & \\ \cline{2-17}
\texttt{d0} & & \texttt{e4} & \texttt{e8} & \texttt{ec} & & & \texttt{e9} & \texttt{ed} & & \texttt{e5} & & \texttt{ee} & \texttt{e0} & \texttt{e6} & \texttt{ea} & & \\
\texttt{e0} & 1100 & & & & 0001 & 1001 & 1101 & & 0010 & 0110 & 1110 & & 0011 & 0111 & 1011 & & \texttt{S2} \\
\texttt{f0} & \texttt{e1} & & & & \texttt{e7} & & & & \texttt{eb} & & & & \texttt{ef} & & & & \\ \cline{2-17}
\texttt{100} & & \texttt{112} & \texttt{114} & \texttt{116} & & & \texttt{11c} & \texttt{11e} & & \texttt{113} & & \texttt{117} & \texttt{118} & \texttt{11a} & \texttt{11d} & & \\
\texttt{110} & & & 0001 & 1001 & 0010 & & 0011 & 1011 & 1100 & & 1101 & & 0110 & 1110 & 0111 & & \texttt{S3} \\
\texttt{120} & \texttt{110} & & \texttt{114} & & \texttt{115} & & \texttt{118} & & \texttt{119} & & \texttt{11b} & & \texttt{11e} & & \texttt{11f} & & \\ \cline{2-17}
\texttt{130} & & \texttt{140} & \texttt{141} & \texttt{144} & & & \texttt{145} & \texttt{148} & & \texttt{147} & & \texttt{14b} & \texttt{146} & \texttt{14a} & \texttt{149} & & \\
\texttt{140} & 0001 & 0010 & & & 0011 & 0110 & 1100 & 1001 & 0111 & 1110 & 1101 & 1011 & & & & & \texttt{CL} \\
\texttt{150} & \texttt{142} & & & & \texttt{148} & & & & \texttt{14c} & & & & & & & & \\ \cline{2-17}
\end{array}$$
This table shows $\texttt{MEM}$ locations $\texttt{0000}$ through $\texttt{150f}$, using hexadecimal notation. (For example, $\texttt{MEM[40d]=5e}$; see exercise 41.) Blank entries are unused by the algorithm.

$(m^4 - m^2)/4 - 1$, assigned to each class. The seven $\texttt{MEM}$ locations where $x$ appears in these seven lists are respectively kept in inverse lists that begin in $\texttt{MEM}$ locations $\texttt{P1OFF} - m^4 + \alpha$, $\texttt{P2OFF} - m^4 + \alpha$, $\dots$, $\texttt{CLOFF} - m^4 + \alpha$. And the $\texttt{TAIL}$ pointers, which indicate the current list sizes as in (19)–(23), are respectively kept in $\texttt{MEM}$ locations $\texttt{P1OFF} + m^4 + p_1(\alpha)$, $\texttt{P2OFF} + m^4 + p_2(\alpha)$, $\dots$, $\texttt{S3OFF} + m^4 + s_3(\alpha)$, $\texttt{CLOFF} + m^4 + 4\mathit{cl}(\alpha)$. (Whew; got that?)

This vast apparatus, which occupies $22m^4$ cells of $\texttt{MEM}$, is illustrated in Table 1, at the beginning of the computation for the case $m = 2$. Fortunately it’s not really as complicated as it may seem at first. Nor is it especially vast: After all, $22m^4$ is only $13,750$ when $m = 5$.

(A close inspection of Table 1 reveals incidentally that the words $0100$ and $1000$ have been colored red, not blue. That’s because we can assume without loss of generality that class $[0001]$ is represented either by $0001$ or by $0010$. The other two cases are covered by left-right reflection of all codewords.)

Algorithm C finds these lists invaluable when it is deciding where next to branch. But it has no further use for a list in which one of the items has become green. Therefore it declares such lists “closed”; and it saves most of the work of list maintenance by updating *only* the lists that remain open. A closed list is represented internally by setting its $\texttt{TAIL}$ pointer to $\texttt{HEAD} - 1$.

For example, Table 2 shows how the lists in $\texttt{MEM}$ will have changed just after $x = 0010$ has been chosen to be a tentative codeword. The elements $\{0001, 0010, 0011, 0110, 0111\}$ of $\texttt{P1}(x)$ are effectively hidden, because the tail

<!-- [Vol. 4B | Book Page 43 | PDF Page 63] -->
<a id="page-43"></a>

**Table 2**
LISTS USED BY ALGORITHM C ($m = 2$), ENTERING LEVEL 2
$$\scriptsize\begin{array}{r|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|l}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\texttt{0}} & \multicolumn{1}{c}{\texttt{1}} & \multicolumn{1}{c}{\texttt{2}} & \multicolumn{1}{c}{\texttt{3}} & \multicolumn{1}{c}{\texttt{4}} & \multicolumn{1}{c}{\texttt{5}} & \multicolumn{1}{c}{\texttt{6}} & \multicolumn{1}{c}{\texttt{7}} & \multicolumn{1}{c}{\texttt{8}} & \multicolumn{1}{c}{\texttt{9}} & \multicolumn{1}{c}{\texttt{a}} & \multicolumn{1}{c}{\texttt{b}} & \multicolumn{1}{c}{\texttt{c}} & \multicolumn{1}{c}{\texttt{d}} & \multicolumn{1}{c}{\texttt{e}} & \multicolumn{1}{c}{\texttt{f}} & \\ \cline{2-17}
\texttt{0} & \texttt{RED} & \texttt{RED} & \texttt{GREEN} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \\ \cline{2-17}
\texttt{10} & & & & & & & & & & & & \texttt{29} & \texttt{28} & \texttt{2b} & \texttt{2a} & & \\
\texttt{20} & & & & & & & & & 1100 & 1011 & 1110 & 1101 & & & & & \texttt{P1} \\
\texttt{30} & \texttt{1f} & & & & & & & & \texttt{2c} & & & & & & & & \\ \cline{2-17}
\texttt{40} & & & & & & & \texttt{54} & \texttt{55} & & & & \texttt{58} & \texttt{5c} & \texttt{5e} & \texttt{5d} & & \\
\texttt{50} & & & & & 0110 & 0111 & & & 1011 & & & & 1100 & 1110 & 1101 & & \texttt{P2} \\
\texttt{60} & \texttt{4f} & & & & \texttt{56} & & & & \texttt{59} & & & & \texttt{5f} & & & & \\ \cline{2-17}
\texttt{70} & & & & & & & \texttt{86} & \texttt{87} & & & & \texttt{8a} & \texttt{8c} & \texttt{8d} & \texttt{8e} & & \\
\texttt{80} & & & & & & & 0110 & 0111 & & & 1011 & & 1100 & 1101 & 1110 & & \texttt{P3} \\
\texttt{90} & \texttt{80} & & \texttt{81} & & \texttt{84} & & \texttt{88} & & \texttt{88} & & \texttt{8b} & & \texttt{8e} & & \texttt{8f} & & \\ \cline{2-17}
\texttt{a0} & & & & \texttt{b9} & & & & \texttt{bb} & & & & \texttt{b8} & & \texttt{ba} & & & \\
\texttt{b0} & & & & & & & & & 1011 & 0011 & 1101 & 0111 & & & & & \texttt{S1} \\
\texttt{c0} & \texttt{af} & & & & & & & & \texttt{bc} & & & & & & & & \\ \cline{2-17}
\texttt{d0} & & & & \texttt{ec} & & & & \texttt{ed} & & & & \texttt{ee} & \texttt{e0} & \texttt{e4} & & & \\
\texttt{e0} & 1100 & & & & 1101 & & & & & & & & 0011 & 0111 & 1011 & & \texttt{S2} \\
\texttt{f0} & \texttt{e1} & & & & \texttt{e5} & & & & \texttt{e7} & & & & \texttt{ef} & & & & \\ \cline{2-17}
\texttt{100} & & & & \texttt{116} & & & \texttt{11c} & \texttt{11e} & & & & \texttt{117} & \texttt{118} & \texttt{11a} & \texttt{11d} & & \\
\texttt{110} & & & & & & & 0011 & 1011 & 1100 & & 1101 & & 0110 & 1110 & 0111 & & \texttt{S3} \\
\texttt{120} & \texttt{110} & & \texttt{112} & & \texttt{113} & & \texttt{118} & & \texttt{119} & & \texttt{11b} & & \texttt{11e} & & \texttt{11f} & & \\ \cline{2-17}
\texttt{130} & & & & \texttt{144} & & & \texttt{145} & \texttt{148} & & & & \texttt{14b} & \texttt{146} & \texttt{14a} & \texttt{149} & & \\
\texttt{140} & & & & & 0011 & 0110 & 1100 & & 0111 & 1110 & 1101 & 1011 & & & & & \texttt{CL} \\
\texttt{150} & \texttt{13f} & & & & \texttt{147} & & & & \texttt{14c} & & & & & & & & \\ \cline{2-17}
\end{array}$$
The word $0010$ has become green, thus closing its seven lists and making $0001$ red. The logic of Algorithm C has also made $1001$ red. Hence $0001$ and $1001$ have been deleted from the open lists in which they formerly appeared (see exercise 42).

pointer $\texttt{MEM[30]} = \texttt{1f} = \texttt{20} - 1$ marks that list as closed. (Those list elements actually do still appear in $\texttt{MEM}$ locations $\texttt{200}$ through $\texttt{204}$, just as they did in Table 1. But there’s no need to look at that list while any word of the form $0\ast\ast\ast$ is green.)

### A general mechanism for doing and undoing

We’re almost ready to finalize the details of Algorithm C and to get on with the search for commafree codes, but a big problem still remains: The state of computation at every level of the search involves all of the marvelous lists that we’ve just specified, and those lists aren’t tiny. They occupy more than $5000$ cells of $\texttt{MEM}$ when $m = 4$, and they can change substantially from level to level.

We could make a new copy of the entire state, whenever we advance to a new node of the search tree. But that’s a bad idea, because we don’t want to perform thousands of memory accesses per node. A much better strategy would be to stick with a single instance of $\texttt{MEM}$, and to update and downdate the lists as the search progresses, if we could only think of a simple way to do that.

And we’re in luck: There *is* such a way, first formulated by R. W. Floyd in his classic paper “Nondeterministic algorithms” [*JACM* **14** (1967), 636–644]. Floyd’s original idea, which required a special compiler to generate forward and backward versions of every program step, can in fact be greatly simplified when all of the changes in state are confined to a single $\texttt{MEM}$ array. All we need to do is to replace every assignment operation of the form ‘$\texttt{MEM}[a] \leftarrow v$’ by the

<!-- [Vol. 4B | Book Page 44 | PDF Page 64] -->
<a id="page-44"></a>

slightly more cumbersome operation
$$\operatorname{store}(a, v):\ \text{Set } \texttt{UNDO}[u] \leftarrow \bigl(a, \texttt{MEM}[a]\bigr),\ \texttt{MEM}[a] \leftarrow v,\ \text{and } u \leftarrow u + 1. \tag{24}$$
Here $\texttt{UNDO}$ is a sequential stack that holds (address, value) pairs; in our application we could say ‘$\texttt{UNDO}[u] \leftarrow (a \ll 16) + \texttt{MEM}[a]$’, because the cell addresses and values never exceed $16$ bits. Of course we’ll also need to check that the stack pointer $u$ doesn’t get too large, if the number of assignments has no a priori limit.

Later on, when we want to undo all changes to $\texttt{MEM}$ that were made after the time when $u$ had reached a particular value $u_0$, we simply do this:
$$\begin{aligned}
\operatorname{unstore}(u_0):\ \text{While } u > u_0,\ \text{set } u &\leftarrow u - 1, \\
(a, v) &\leftarrow \texttt{UNDO}[u],\ \text{and } \texttt{MEM}[a] \leftarrow v.
\end{aligned} \tag{25}$$
In our application the unstacking operation ‘$(a, v) \leftarrow \texttt{UNDO}[u]$’ here could be implemented by saying ‘$a \leftarrow \texttt{UNDO}[u] \gg 16$, $v \leftarrow \texttt{UNDO}[u] \mathbin{\&} \texttt{^\#ffff}$’.

A useful refinement of this reversible-memory technique is often advantageous, based on the idea of “stamping” that is part of the folklore of programming. It puts only one item on the $\texttt{UNDO}$ stack when the same memory address is updated more than once in the same round.
$$\begin{aligned}
\operatorname{store}(a, v):\ \text{If } \texttt{STAMP}[a] \ne \sigma,\ \text{set } \texttt{STAMP}[a] &\leftarrow \sigma, \\
\texttt{UNDO}[u] \leftarrow \bigl(a, \texttt{MEM}[a]\bigr),\ \text{and } u &\leftarrow u + 1. \\
\text{Then set } \texttt{MEM}[a] \leftarrow v.\phantom{\text{and } u \leftarrow u + 1.}
\end{aligned} \tag{26}$$
Here $\texttt{STAMP}$ is an array with one entry for each address in $\texttt{MEM}$. It’s initially all zero, and $\sigma$ is initially $1$. Whenever we come to a fallback point, where the current stack pointer will be remembered as the value $u_0$ for some future undoing, we “bump” the current stamp by setting $\sigma \leftarrow \sigma + 1$. Then (26) will continue to do the right thing. (In programs that run for a long time, we must be careful when integer overflow causes $\sigma$ to be bumped to zero; see exercise 43.)

Notice that the combination of (24) and (25) will perform five memory accesses for each assignment and its undoing. The combination of (26) and (25) will cost seven mems for the first assignment to $\texttt{MEM}[a]$, but only two mems for every subsequent assignment to the same address. So (26) wins, if multiple assignments exceed one-time-only assignments.

### Backtracking through commafree codes

OK, we’re now equipped with enough basic knowhow to write a pretty good backtrack program for the problem of generating all commafree four-letter codes.

Algorithm C below incorporates one more key idea, which is a lookahead mechanism that is specific to commafree backtracking; we’ll call it the “poison list.” Every item on the poison list is a pair, consisting of a suffix and a prefix that the commafree rule forbids from occurring together. Every green word $x_1 x_2 x_3 x_4$ — that is, every word that will be a final codeword in the current branch of our backtrack search — contributes three items to the poison list, namely
$$(\ast x_1 x_2 x_3, x_4\ast\ast\ast), \quad (\ast\ast x_1 x_2, x_3 x_4\ast\ast), \quad \text{and} \quad (\ast\ast\ast x_1, x_2 x_3 x_4\ast). \tag{27}$$

<!-- [Vol. 4B | Book Page 45 | PDF Page 65] -->
<a id="page-45"></a>

If there’s a green word on both sides of a poison list entry, we’re dead: The commafree condition fails, and we mustn’t proceed. If there’s a green word on one side but not the other, we can kill off all blue words on the other side by making them red. And if either side of a poison list entry corresponds to an *empty* list, we can remove this entry from the poison list because it will never affect the outcome. (Blue words become red or green, but red words stay red.)

For example, consider the transition from Table 1 to Table 2. When word $0010$ becomes green, the poison list receives its first three items:
$$(\ast 001, 0\ast\ast\ast), \quad (\ast\ast 00, 10\ast\ast), \quad (\ast\ast\ast 0, 010\ast).$$
The first of these kills off the $\ast 001$ list, because $0\ast\ast\ast$ contains the green word $0010$. That makes $1001$ red. The last of these, similarly, kills off the $010\ast$ list; but that list is empty when $m = 2$. The poison list now reduces to a single item, $(\ast\ast 00, 10\ast\ast)$, which remains poisonous because list $\ast\ast 00$ contains the blue word $1100$ and $10\ast\ast$ contains the blue word $1011$.

We’ll maintain the poison list at the end of $\texttt{MEM}$, following the $\texttt{CL}$ lists. It obviously will contain at most $3(m^4 - m^2)/4$ entries, and in fact it usually turns out to be quite small. No inverse list is required; so we shall adopt the simple method of (17) and (18), but with two cells per entry so that $\texttt{TAIL}$ will change by $\pm 2$ instead of by $\pm 1$. The value of $\texttt{TAIL}$ will be stored in $\texttt{MEM}$ at key times so that temporary changes to it can be undone.

The case $m = 4$, in which each codeword consists of four *quaternary* digits $\{0, 1, 2, 3\}$, is particularly interesting, because an early backtrack program by Lee Laxdal found that no such commafree code can make use of all $60$ of the cycle classes $[0001]$, $[0002]$, $\dots$, $[2333]$. [See B. H. Jiggs, *Canadian Journal of Math.* **15** (1963), 178–187.] Laxdal’s program also reportedly showed that at least three of those classes must be omitted; and it found several valid $57$-word sets. Further details were never published, because the proof that $58$ codewords are impossible depended on what Jiggs called a “quite time-consuming” computation.

Because size $60$ is impossible, our algorithm cannot simply assume that a move such as $1001$ is forced when the other words $0011$, $0110$, $1100$ of its class have been ruled out. We must also consider the possibility that class $[0011]$ is entirely absent from the code. Such considerations add an interesting further twist to the problem, and Algorithm C describes one way to cope with it.

**Algorithm C** (*Four-letter commafree codes*). Given an alphabet size $m \le 7$ and a goal $g$ in the range $L - m(m - 1) \le g \le L$, where $L = (m^4 - m^2)/4$, this algorithm finds all sets of $g$ four-letter words that are commafree and include either $0001$ or $0010$. It uses an array $\texttt{MEM}$ of $M = \lfloor 23.5 m^4 \rfloor$ 16-bit numbers, as well as several more auxiliary arrays: $\texttt{ALF}$ of size $16^3 m$; $\texttt{STAMP}$ of size $M$; $\texttt{X}$, $\texttt{C}$, $\texttt{S}$, and $\texttt{U}$ of size $L + 1$; $\texttt{FREE}$ and $\texttt{IFREE}$ of size $L$; and a sufficiently large array called $\texttt{UNDO}$ whose maximum size is difficult to guess.

- **C1.** [Initialize.] Set $\texttt{ALF}[(abcd)_{16}] \leftarrow (abcd)_m$ for $0 \le a, b, c, d < m$. Set $\texttt{STAMP}[k] \leftarrow 0$ for $0 \le k < M$ and $\sigma \leftarrow 0$. Put the initial prefix, suffix, and class lists into $\texttt{MEM}$, as in Table 1. Also create an empty poison list by

<!-- [Vol. 4B | Book Page 46 | PDF Page 66] -->
<a id="page-46"></a>

  setting $\texttt{MEM}[\texttt{PP}] \leftarrow \texttt{POISON}$, where $\texttt{POISON} = 22m^4$ and $\texttt{PP} = \texttt{POISON} - 1$. Set $\texttt{FREE}[k] \leftarrow \texttt{IFREE}[k] \leftarrow k$ for $0 \le k < L$. Then set $l \leftarrow 1$, $x \leftarrow \texttt{^\#0001}$, $c \leftarrow 0$, $s \leftarrow L - g$, $f \leftarrow L$, $u \leftarrow 0$, and go to step C3. (Variable $l$ is the level, $x$ is a trial word, $c$ is its class, $s$ is the “slack,” $f$ is the number of free classes, and $u$ is the size of the $\texttt{UNDO}$ stack.)
- **C2.** [Enter level $l$.] If $l > L$, visit the solution $x_1 \dots x_L$ and go to C6. Otherwise choose a candidate word $x$ and class $c$ as described in exercise 44.
- **C3.** [Try the candidate.] Set $\texttt{U}[l] \leftarrow u$ and $\sigma \leftarrow \sigma + 1$. If $x < 0$, go to C6 if $s = 0$ or $l = 1$, otherwise set $s \leftarrow s - 1$. If $x \ge 0$, update the data structures to make $x$ green, as described in exercise 45, escaping to C5 if trouble arises.
- **C4.** [Make the move.] Set $\texttt{X}[l] \leftarrow x$, $\texttt{C}[l] \leftarrow c$, $\texttt{S}[l] \leftarrow s$, $p \leftarrow \texttt{IFREE}[c]$, $f \leftarrow f - 1$. If $p \ne f$, set $y \leftarrow \texttt{FREE}[f]$, $\texttt{FREE}[p] \leftarrow y$, $\texttt{IFREE}[y] \leftarrow p$, $\texttt{FREE}[f] \leftarrow c$, $\texttt{IFREE}[c] \leftarrow f$. (This is (23).) Then set $l \leftarrow l + 1$ and go to C2.
- **C5.** [Try again.] While $u > \texttt{U}[l]$, set $u \leftarrow u - 1$ and $\texttt{MEM}[\texttt{UNDO}[u] \gg 16] \leftarrow \texttt{UNDO}[u] \mathbin{\&} \texttt{^\#ffff}$. (Those operations restore the previous state, as in (25).) Then $\sigma \leftarrow \sigma + 1$ and redden $x$ (see exercise 45). Go to C2.
- **C6.** [Backtrack.] Set $l \leftarrow l - 1$, and terminate if $l = 0$. Otherwise set $x \leftarrow \texttt{X}[l]$, $c \leftarrow \texttt{C}[l]$, $f \leftarrow f + 1$. If $x < 0$, repeat this step (class $c$ was omitted from the code). Otherwise set $s \leftarrow \texttt{S}[l]$ and go back to C5. $\blacksquare$

Exercises 44 and 45 provide the instructive details that flesh out this skeleton.

Algorithm C needs just $13$, $177$, and $2380$ megamems to prove that no solutions exist for $m = 4$ when $g$ is $60$, $59$, and $58$. It needs about $22800$ megamems to find the $1152$ solutions for $g = 57$; see exercise 47. There are roughly $(14, 240, 3700, 38000)$ thousand nodes in the respective search trees, with most of the activity taking place on levels $30 \pm 10$. The height of the $\texttt{UNDO}$ stack never exceeds $2804$, and the poison list never contains more than $12$ entries at a time.

### Running time estimates

Backtrack programs are full of surprises. Sometimes they produce instant answers to a supposedly difficult problem. But sometimes they spin their wheels endlessly, trying to traverse an astronomically large search tree. And sometimes they deliver results just about as fast as we might expect.

Fortunately, we needn’t sit in the dark. There’s a simple Monte Carlo algorithm by which we can often tell in advance whether or not a given backtrack strategy will be feasible. This method, based on random sampling, can actually be worked out by hand *before* writing a program, in order to help decide whether to invest further time while following a particular approach. In fact, the very act of carrying out this pleasant pencil-and-paper method often suggests useful cutoff strategies and/or data structures that will be valuable later when a program is being written. For example, the author developed Algorithm C above after first doing some armchair experiments with random choices of potential commafree codewords; these dry runs revealed that a family of lists such as those in Tables 1 and 2 would be quite helpful when making further choices.

To illustrate the method, let’s consider the $n$ queens problem again, as represented in Algorithm B\* above. When $n = 8$, we can obtain a decent “ballpark

<!-- [Vol. 4B | Book Page 47 | PDF Page 67] -->
<a id="page-47"></a>

![Fig. 69. Four random attempts to solve the 8 queens problem.](../../assets/vol4b/fig_69_random_eight_queens.png)

**Fig. 69.** Four random attempts to solve the $8$ queens problem. Such experiments help to estimate the size of the backtrack tree in Fig. 68. The branching degrees are shown at the right of each diagram, while the random bits used for sampling appear below. Cells have been shaded in gray if they are attacked by one or more queens in earlier rows.

estimate” of the size of Fig. 68 by examining only a few random paths in that search tree. We start by writing down the number $D_1 \leftarrow 8$, because there are eight ways to place the queen in row $1$. (In other words, the root node of the search tree has degree $8$.) Then we use a source of random numbers — say the binary digits of $\pi \bmod 1 = (.001001000011\dots)_2$ — to select one of those placements. Eight choices are possible, so we look at three of those bits; we shall set $X_1 \leftarrow 2$, because $001$ is the second of the eight possibilities ($000$, $001$, $\dots$, $111$).

Given $X_1 = 2$, the queen in row $2$ can’t go into columns $1$, $2$, or $3$. Hence five possibilities remain for $X_2$, and we write down $D_2 \leftarrow 5$. The next three bits of $\pi$ lead us to set $X_2 \leftarrow 5$, since $5$ is the second of the available columns ($4$, $5$, $6$, $7$, $8$) and $001$ is the second value of ($000$, $001$, $\dots$, $100$). Incidentally, if $\pi$ had continued with $101$ or $110$ or $111$ instead of $001$, we would have used the “rejection method” of Section 3.4.1 and moved to the next three bits; see exercise 49.

Continuing in this way leads to $D_3 \leftarrow 4$, $X_3 \leftarrow 1$; then $D_4 \leftarrow 3$, $X_4 \leftarrow 4$. (Here we used the two bits $00$ to select $X_3$, and the next two bits $00$ to select $X_4$.) The remaining branches are forced: $D_5 \leftarrow 1$, $X_5 \leftarrow 7$; $D_6 \leftarrow 1$, $X_6 \leftarrow 3$; $D_7 \leftarrow 1$, $X_7 \leftarrow 6$; and we’re stuck when we reach level $8$ and find $D_8 \leftarrow 0$.

These sequential random choices are depicted in Fig. 69(a), where we’ve used them to place each queen successively into an unshaded cell. Parts (b), (c), and (d) of Fig. 69 correspond in the same way to choices based on the binary digits of $e \bmod 1$, $\phi \bmod 1$, and $\gamma \bmod 1$. Exactly $10$ bits of $\pi$, $20$ bits of $e$, $13$ bits of $\phi$, and $13$ bits of $\gamma$ were used to generate these examples.

In this discussion the notation $D_k$ stands for a branching degree, not for a domain of values. We’ve used uppercase letters for the numbers $D_1$, $X_1$, $D_2$, etc., because those quantities are random variables. Once we’ve reached $D_l = 0$ at some level, we’re ready to estimate the overall cost, by implicitly assuming that the path we’ve taken is representative of *all* root-to-leaf paths in the tree.

The cost of a backtrack program can be assessed by summing the individual amounts of time spent at each node of the search tree. Notice that every node on level $l$ of that tree can be labeled uniquely by a sequence $x_1 \dots x_{l-1}$, which defines the path from the root to that node. Thus our goal is to estimate the sum of all $c(x_1 \dots x_{l-1})$, where $c(x_1 \dots x_{l-1})$ is the cost associated with node $x_1 \dots x_{l-1}$.

<!-- [Vol. 4B | Book Page 48 | PDF Page 68] -->
<a id="page-48"></a>

For example, the four queens problem is represented by the search tree (4), and its cost is the sum of $17$ individual costs
$$c() + c(1) + c(13) + c(14) + c(142) + c(2) + c(24) + \cdots + c(413) + c(42). \tag{28}$$
If $C(x_1 \dots x_l)$ denotes the total cost of the subtree rooted at $x_1 \dots x_l$, then
$$C(x_1 \dots x_l) = c(x_1 \dots x_l) + C(x_1 \dots x_l x_{l+1}^{(1)}) + \cdots + C(x_1 \dots x_l x_{l+1}^{(d)}) \tag{29}$$
when the choices for $x_{l+1}$ at node $x_1 \dots x_l$ are $\{x_{l+1}^{(1)}, \dots, x_{l+1}^{(d)}\}$. For instance in (4) we have $C(1) = c(1) + C(13) + C(14)$; $C(13) = c(13)$; and $C() = c() + C(1) + C(2) + C(3) + C(4)$ is the overall cost (28).

In these terms a Monte Carlo estimate for $C()$ is extremely easy to compute:

**Theorem E.** *Given $D_1$, $X_1$, $D_2$, $X_2$, $\dots$ as above, the cost of backtracking is*
$$C() = \operatorname{E}\Bigl(c() + D_1\bigl(c(X_1) + D_2\bigl(c(X_1 X_2) + D_3\bigl(c(X_1 X_2 X_3) + \cdots\bigr)\bigr)\bigr)\Bigr). \tag{30}$$

*Proof.* Node $x_1 \dots x_l$, with branch degrees $d_1$, $\dots$, $d_l$ above it, is reached with probability $1/d_1 \dots d_l$; so it contributes $d_1 \dots d_l c(x_1 \dots x_l)/d_1 \dots d_l = c(x_1 \dots x_l)$ to the expected value in this formula. $\blacksquare$

For example, the tree (4) has six root-to-leaf paths, and they occur with respective probabilities $1/8$, $1/8$, $1/4$, $1/4$, $1/8$, $1/8$. The first one contributes $1/8$ times $c() + 4(c(1) + 2(c(13)))$, namely $c()/8 + c(1)/2 + c(13)$, to the expected value. The second contributes $c()/8 + c(1)/2 + c(14) + c(142)$; and so on.

A special case of Theorem E, with all $c(x_1 \dots x_l) = 1$, tells us how to estimate the total size of the tree, which is often a crucial quantity:

**Corollary E.** *The number of nodes in the search tree, given $D_1$, $D_2$, $\dots$, is*
$$\operatorname{E}(1 + D_1 + D_1 D_2 + \cdots) = \operatorname{E}\Bigl(1 + D_1\bigl(1 + D_2\bigl(1 + D_3(1 + \cdots)\bigr)\bigr)\Bigr). \tag{31}$$

For example, Fig. 69 gives us four estimates for the size of the tree in Fig. 68, using the numbers $D_j$ at the right of each $8 \times 8$ diagram. The estimate from Fig. 69(a) is $1 + 8(1 + 5(1 + 4(1 + 3(1 + 1(1 + 1(1 + 1)))))) = 2129$; and the other three are respectively $2689$, $1489$, $2609$. None of them is extremely far from the true number, $2057$, although we can’t expect to be so lucky all the time.

The detailed study in exercise 53 shows that the estimate (31) in the case of $8$ queens turns out to be quite well behaved:
$$\bigl(\text{min } 489,\quad \text{ave } 2057,\quad \text{max } 7409,\quad \text{dev } \sqrt{1146640} \approx 1071\bigr). \tag{32}$$
The analogous problem for $16$ queens has a much less homogeneous search tree:
$$\bigl(\text{min } 2597105,\ \text{ave } 1141190303,\ \text{max } 131048318769,\ \text{dev } \approx 1234000000\bigr). \tag{33}$$
Still, this standard deviation is roughly the same as the mean, so we’ll usually guess the correct order of magnitude. (For example, ten independent experiments predicted $.632$, $.866$, $.237$, $1.027$, $4.006$, $.982$, $.143$, $.140$, $3.402$, and $.510$ billion nodes, respectively. The mean of these is $1.195$.) A thousand trials with $n = 64$ suggest that the problem of $64$ queens will have about $3 \times 10^{65}$ nodes in its tree.

<!-- [Vol. 4B | Book Page 49 | PDF Page 69] -->
<a id="page-49"></a>

Let’s formulate this estimation procedure precisely, so that it can be performed conveniently by machine as well as by hand:

**Algorithm E** (*Estimated cost of backtrack*). Given domains $D_k$ and properties $P_l$ as in Algorithm B, together with node costs $c(x_1 \dots x_l)$ as above, this algorithm computes the quantity $S$ whose expected value is the total cost $C()$ in (30). It uses an auxiliary array $y_0 y_1 \dots$ whose size should be $\ge \max(|D_1|, \dots, |D_n|)$.

- **E1.** [Initialize.] Set $l \leftarrow D \leftarrow 1$, $S \leftarrow 0$, and initialize any data structures needed.
- **E2.** [Enter level $l$.] (At this point $P_{l-1}(X_1, \dots, X_{l-1})$ holds.) Set $S \leftarrow S + D \cdot c(X_1 \dots X_{l-1})$. If $l > n$, terminate the algorithm. Otherwise set $d \leftarrow 0$ and set $x \leftarrow \min D_l$, the smallest element of $D_l$.
- **E3.** [Test $x$.] If $P_l(X_1, \dots, X_{l-1}, x)$ holds, set $y_d \leftarrow x$ and $d \leftarrow d + 1$.
- **E4.** [Try again.] If $x \ne \max D_l$, set $x$ to the next larger element of $D_l$ and return to step E3.
- **E5.** [Choose and try.] If $d = 0$, terminate. Otherwise set $D \leftarrow D \cdot d$ and $X_l \leftarrow y_I$, where $I$ is a uniformly random integer in $\{0, \dots, d - 1\}$. Update the data structures to facilitate testing $P_{l+1}$, set $l \leftarrow l + 1$, and go back to E2. $\blacksquare$

Although Algorithm E looks rather like Algorithm B, it never backtracks.

Of course we can’t expect this algorithm to give decent estimates in cases where the backtrack tree is wildly erratic. The *expected* value of $S$, namely $\operatorname{E} S$, is indeed the true cost; but the *probable* values of $S$ might be quite different.

An extreme example of bad behavior occurs if property $P_l$ is the simple condition ‘$x_1 > \cdots > x_l$’, and all domains are $\{1, \dots, n\}$. Then there’s only one solution, $x_1 \dots x_n = n \dots 1$; and backtracking is a particularly stupid way to find it!

The search tree for this somewhat ridiculous problem is, nevertheless, quite interesting. It is none other than the binomial tree $T_n$ of Eq. 7.2.1.3–(21), which has $\binom{n}{l}$ nodes on level $l + 1$ and $2^n$ nodes in total. If we set all costs to $1$, the expected value of $S$ is therefore $2^n = e^{n\ln 2}$. But exercise 52 proves that $S$ will almost always be much smaller, less than $e^{(\ln n)^2 \ln\ln n}$. Furthermore the average value of $l$ when Algorithm E terminates with respect to $T_n$ is only $H_n + 1$. When $n = 100$, for example, the probability that $l \ge 20$ on termination is only $0.0000000027$, while the vast majority of the nodes are near level $51$.

Many refinements of Algorithm E are possible. For example, exercise 54 shows that the choices in step E5 need not be uniform. We shall discuss improved estimation techniques in Section 7.2.2.9, after having seen numerous examples of backtracking in practice.

### \*Estimating the number of solutions

Sometimes we know that a problem has more solutions than we could ever hope to generate, yet we still want to know roughly how many there are. Algorithm E will tell us the approximate number, in cases where the backtrack process never reaches a dead end — that is, if it never terminates with $d = 0$ in step E5. There may be another criterion for successful termination in step E2 even though $l$ might still be $\le n$. The expected final value of $D$ is exactly the total number of solutions, because every solution $X_1 \dots X_l$ constructed by the algorithm is obtained with probability $1/D$.

<!-- [Vol. 4B | Book Page 50 | PDF Page 70] -->
<a id="page-50"></a>

For example, suppose we want to know the number of different paths by which a king can go from one corner of a chessboard to the opposite corner, without revisiting any square. One such path, chosen at random using the bits of $\pi$ for guidance as we did in Fig. 69(a), is shown here. Starting in the upper left corner, we have $3$ choices for the first move. Then, after moving to the right, there are $4$ choices for the second move. And so on. We never make a move that would disconnect us from the goal; in particular, two of the moves are actually forced. (Exercise 58 explains one way to avoid fatal mistakes.)

![Random king path on a chessboard](../../assets/vol4b/p050_king_path.png)

The probability of obtaining this particular path is exactly $\frac{1}{3} \frac{1}{4} \frac{1}{6} \frac{1}{6} \frac{1}{2} \frac{1}{6} \frac{1}{7} \cdots \frac{1}{2} = 1/D$, where $D = 3 \times 4 \times 6 \times 6 \times 2 \times 6 \times 7 \times \cdots \times 2 = 1^2 \cdot 2^4 \cdot 3^4 \cdot 4^{10} \cdot 5^9 \cdot 6^6 \cdot 7^1 \approx 8.7 \times 10^{20}$. Thus we can reasonably guess, at least tentatively, that there are $10^{21}$ such paths, more or less.

Of course that guess, based on a single random sample, rests on very shaky ground. But we know that the average value $M_N = (D^{(1)} + \cdots + D^{(N)})/N$ of $N$ guesses, in $N$ independent experiments, will almost surely approach the correct number.

How large should $N$ be, before we can have any confidence in the results? The actual values of $D$ obtained from random king paths tend to vary all over the map. Figure 70 plots typical results, as $N$ varies from $1$ to $10000$. For each value of $N$ we can follow the advice of statistics textbooks and calculate the sample variance $V_N = S_N/(N - 1)$ as in Eq. 4.2.2–(16); then $M_N \pm \sqrt{V_N/N}$ is the textbook estimate. The top diagram in Fig. 70 shows these “error bars” in gray, surrounding black dots for $M_N$. This sequence $M_N$ does appear to settle down after $N$ reaches $3000$ or so, and to approach a value near $5 \times 10^{25}$. That’s much higher than our first guess, but it has lots of evidence to back it up.

On the other hand, the bottom chart in Fig. 70 shows the distribution of the *logarithms* of the $10000$ values of $D$ that were used to make the top chart. Almost half of those values were totally negligible — less than $10^{20}$. About $75\%$ of them were less than $10^{24}$. But some of them\* exceeded $10^{28}$. Can we really rely on a result that’s based on such chaotic behavior? Is it really right to throw away most of our data and to trust almost entirely on observations that were obtained from comparatively few rare events?

Yes, we’re okay! Some of the justification appears in exercise MPR–124, which is based on theoretical work by S. Chatterjee and P. Diaconis. In the paper cited with that exercise, they defend a simple measure of quality,
$$\widehat{\chi}_N = \max(D^{(1)}, \dots, D^{(N)})/(N M_N) = \frac{\max(D^{(1)}, \dots, D^{(N)})}{D^{(1)} + \cdots + D^{(N)}}, \tag{34}$$

> \* Four of the actual values that led to Fig. 70 were larger than $10^{28}$; the largest, $\approx 2.1 \times 10^{28}$, came from a path of length $57$. The smallest estimate, $19361664$, came from a path of length $10$.

<!-- [Vol. 4B | Book Page 51 | PDF Page 71] -->
<a id="page-51"></a>

![Fig. 70. Estimates of the number of king paths, based on up to 10000 random trials.](../../assets/vol4b/fig_70_king_path_estimates.png)

**Fig. 70.** Estimates of the number of king paths, based on up to $10000$ random trials. The middle graph shows the corresponding quality measures of Eq. (34). The lower graph shows the *logarithms* of the individual estimates $D^{(k)}$, after they’ve been sorted.

arguing that a reasonable policy in most experiments such as these is to stop sampling when $\widehat{\chi}_N$ gets small. (Values of this statistic $\widehat{\chi}_N$ have been plotted in the middle of Fig. 70.)

Furthermore we can estimate other properties of the solutions to a backtrack problem, instead of merely counting those solutions. For example, the expected value of $lD$ on termination of the random king’s path algorithm is the total *length* of such paths. The data underlying Fig. 70 suggests that this total is $(2.66 \pm .14) \times 10^{27}$; hence the average path length appears to be about $53$. The samples also indicate that about $34\%$ of the paths pass through the center; about $46\%$ touch the upper right corner; about $22\%$ touch both corners; and about $7\%$ pass through the center and both corners.

For this particular problem we don’t actually need to rely on estimates, because the ZDD technology of Section 7.1.4 allows us to compute the *true* values. (See exercise 59.) The total number of simple corner-to-corner king paths on a chessboard is exactly $50,819,542,770,311,581,606,906,543$; this value lies almost within the error bars of Fig. 70 for all $N \ge 250$, except for a brief interval near $N = 1400$. And the total length of all these paths turns out to be exactly $2,700,911,171,651,251,701,712,099,831$, which is a little higher than our estimate. The true average length is therefore $\approx 53.15$. The true probabilities of hitting the center, a given corner, both corners, and all three of those spots are respectively about $38.96\%$, $50.32\%$, $25.32\%$, and $9.86\%$.

The total number of corner-to-corner king paths of the maximum length, $63$, is $2,811,002,302,704,446,996,926$. This is a number that can *not* be estimated well by a method such as Algorithm E without additional heuristics.

The analogous problem for corner-to-corner *knight* paths, of any length, lies a bit beyond ZDD technology because many more ZDD nodes are needed. Using Algorithm E we can estimate that there are about $(8.6 \pm 1.2) \times 10^{19}$ such paths.

<!-- [Vol. 4B | Book Page 52 | PDF Page 72] -->
<a id="page-52"></a>

### Factoring the problem

Imagine an instance of backtracking that is equivalent to solving two *independent* subproblems. For example, we might be looking for all sequences $x = x_1 x_2 \dots x_n$ that satisfy $P_n(x_1, x_2, \dots, x_n) = F(x_1, x_2, \dots, x_n)$, where
$$F(x_1, x_2, \dots, x_n) = G(x_1, \dots, x_k) \land H(x_{k+1}, \dots, x_n). \tag{35}$$
Then the size of the backtrack tree is essentially the *product* of the tree sizes for $G$ and for $H$, even if we use dynamic ordering. Hence it’s obviously foolish to apply the general setup of (1) and (2). We can do much better by finding all solutions to $G$ first, then finding all solutions to $H$, thereby reducing the amount of computation to the *sum* of the tree sizes. Again we’ve divided and conquered, by factoring the compound problem (35) into separate subproblems.

We discussed a less obvious application of problem factorization near the beginning of Chapter 7, in connection with latin squares: Recall that E. T. Parker sped up the solution of 7–(6) by more than a dozen orders of magnitude, when he discovered 7–(7) by essentially factoring 7–(6) into ten subproblems whose solutions could readily be combined.

In general, each solution $x$ to some problem $F$ often implies the existence of solutions $x^{(p)} = \phi_p(x)$ to various simpler problems $F_p$ that are “homomorphic images” of $F$. And if we’re lucky, the solutions to those simpler problems can be combined and “lifted” to a solution of the overall problem. Thus it pays to be on the lookout for such simplifications.

Let’s look at another example. F. A. Schossow invented a tantalizing puzzle [*U.S. Patent 646463* (3 April 1900)] that went viral in 1967 when a marketing genius decided to rename it “Instant Insanity.” The problem is to take four cubes such as

![Eq. (36): Four cubes for Instant Insanity](../../assets/vol4b/eq_7_2_2_36_four_cubes.png)

$$\tag{36}$$

where each face has been marked in one of four ways, and to arrange them in a row so that all four markings appear on the top, bottom, front, and back sides. The placement in (36) is incorrect, because there are two $\clubsuit$s (and no $\spadesuit$) on top. But we get a solution if we rotate each cube by $90^\circ$.

There are $24$ ways to place each cube, because any of the six faces can be on top and we can rotate four ways while keeping the top unchanged. So the total number of placements is $24^4 = 331776$. But this problem can be factored in an ingenious way, so that all solutions can be found quickly by hand! [See F. de Carteblanche, *Eureka* **9** (1947), 9–11.] The idea is that any solution to the puzzle gives us two each of $\{\clubsuit, \diamondsuit, \heartsuit, \spadesuit\}$, if we look only at the top and bottom or only at the front and back. That’s a much easier problem to solve.

For this purpose a cube can be characterized by its three pairs of markings on opposite faces; in (36) these face-pairs are respectively
$$\{\clubsuit\spadesuit, \clubsuit\diamondsuit, \spadesuit\heartsuit\}, \quad \{\clubsuit\clubsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit\}, \quad \{\heartsuit\heartsuit, \spadesuit\diamondsuit, \clubsuit\diamondsuit\}, \quad \{\spadesuit\diamondsuit, \spadesuit\heartsuit, \clubsuit\heartsuit\}. \tag{37}$$

<!-- [Vol. 4B | Book Page 53 | PDF Page 73] -->
<a id="page-53"></a>

Which of the $3^4 = 81$ ways to choose one face-pair from each cube will give us $\{\clubsuit, \clubsuit, \diamondsuit, \diamondsuit, \heartsuit, \heartsuit, \spadesuit, \spadesuit\}$? They can all be discovered in a minute or two, by listing the nine possibilities for cubes $(1, 2)$ and the nine for $(3, 4)$. We get just three,
$$(\clubsuit\diamondsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit, \spadesuit\heartsuit), \quad (\spadesuit\heartsuit, \clubsuit\heartsuit, \clubsuit\diamondsuit, \spadesuit\diamondsuit), \quad (\spadesuit\heartsuit, \spadesuit\diamondsuit, \clubsuit\diamondsuit, \clubsuit\heartsuit). \tag{38}$$
Notice furthermore that each solution can be “halved” so that one each of $\{\clubsuit, \diamondsuit, \heartsuit, \spadesuit\}$ appears on both sides, by swapping face-pairs; we can change (38) to
$$(\diamondsuit\clubsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit, \heartsuit\spadesuit), \quad (\heartsuit\spadesuit, \clubsuit\heartsuit, \diamondsuit\clubsuit, \spadesuit\diamondsuit), \quad (\heartsuit\spadesuit, \spadesuit\diamondsuit, \diamondsuit\clubsuit, \clubsuit\heartsuit). \tag{39}$$
Each of these solutions to the opposite-face subproblem can be regarded as a $2$-regular graph, because every vertex of the multigraph whose edges are (say) $\diamondsuit \mathrel{\text{---}} \clubsuit$, $\clubsuit \mathrel{\text{---}} \heartsuit$, $\spadesuit \mathrel{\text{---}} \diamondsuit$, $\heartsuit \mathrel{\text{---}} \spadesuit$ has exactly two neighbors.

A solution to “Instant Insanity” will give us *two* such $2$-regular factors, one for top-and-bottom and one for front-and-back. Furthermore those two factors will have disjoint edges: We can’t use the same face-pair in both. Therefore problem (36) can be solved only by using the first and third factor in (39).

Conversely, whenever we have two disjoint $2$-regular graphs, we can always use them to position the cubes as desired, thus “lifting” the factors to a solution of the full problem.

Exercise 67 illustrates another kind of problem factorization. We can conveniently think of each subproblem as a “relaxation” of constraints.

### Historical notes

The origins of backtrack programming are obscure. Equivalent ideas must have occurred to many people, yet there was hardly any reason to write them down until computers existed. We can be reasonably sure that James Bernoulli used such principles in the 17th century, when he successfully solved the “Tot tibi sunt dotes” problem that had eluded so many others (see Section 7.2.1.7), because traces of the method exist in his exhaustive list of solutions.

Backtrack programs typically traverse the tree of possibilities by using what is now called depth-first search, a general graph exploration procedure that Édouard Lucas credited to a telegraph engineer named Trémaux [*Récréations Mathématiques* **1** (Paris: Gauthier-Villars, 1882), 47–50].

The eight queens problem was first proposed by Max Bezzel [*Schachzeitung* **3** (1848), 363; **4** (1849), 40] and by Franz Nauck [*Illustrirte Zeitung* **14**, 361 (1 June 1850), 352; **15**, 377 (21 September 1850), 182], perhaps independently. C. F. Gauss saw the latter publication, and wrote several letters about it to his friend H. C. Schumacher. Gauss’s letter of 27 September 1850 is especially interesting, because it explained how to find all the solutions by backtracking — which he called ‘Tatonniren’, from a French term meaning “to feel one’s way.” He also listed the lexicographically first solutions of each equivalence class under reflection and rotation: $15863724$, $16837425$, $24683175$, $25713864$, $25741863$, $26174835$, $26831475$, $27368514$, $27581463$, $35281746$, $35841726$, and $36258174$.

Computers arrived a hundred years later, and people began to use them for combinatorial problems. The time was therefore ripe for backtracking to be described as a general technique, and Robert J. Walker rose to the occasion [*Proc. Symposia in Applied Math.* **10** (1960), 91–94]. His brief note introduced

<!-- [Vol. 4B | Book Page 54 | PDF Page 74] -->
<a id="page-54"></a>

Algorithm W in machine-oriented form, and mentioned that the procedure could readily be extended to find variable-length patterns $x_1 \dots x_n$ where $n$ is not fixed.

The next milestone was a paper by Solomon W. Golomb and Leonard D. Baumert [*JACM* **12** (1965), 516–524], who formulated the general problem carefully and presented a variety of examples. In particular, they discussed the search for maximum commafree codes, and noted that backtracking can be used to find successively better and better solutions to combinatorial optimization problems. They introduced certain kinds of lookahead, as well as the important idea of dynamic ordering by branching on variables with the fewest remaining choices.

Backtrack methods allow special cutoffs when applied to integer programming problems [see E. Balas, *Operations Research* **13** (1965), 517–546]. A. M. Geoffrion simplified and extended that work, calling it “implicit enumeration” because many cases aren’t enumerated explicitly [*SIAM Rev.* **9** (1967), 178–190].

Other noteworthy early discussions of backtrack programming appear in Mark Wells’s book *Elements of Combinatorial Computing* (1971), Chapter 4; in a survey by J. R. Bitner and E. M. Reingold, *CACM* **18** (1975), 651–656; and in the Ph.D. thesis of John Gaschnig [Report CMU-CS-79-124 (Carnegie Mellon University, 1979), Chapter 4]. Gaschnig introduced techniques of “backmarking” and “backjumping” that we shall discuss later.

Monte Carlo estimates of the cost of backtracking were first described briefly by M. Hall, Jr., and D. E. Knuth in *Computers and Computing*, *AMM* **72**, 2, part 2, Slaught Memorial Papers No. 10 (February 1965), 21–28. Knuth gave a much more detailed exposition a decade later, in *Math. Comp.* **29** (1975), 121–136. Such methods can be considered as special cases of so-called “importance sampling”; see J. M. Hammersley and D. C. Handscomb, *Monte Carlo Methods* (London: Methuen, 1964), 57–59. Studies of random self-avoiding walks such as the king paths discussed above were inaugurated by M. N. Rosenbluth and A. W. Rosenbluth, *J. Chemical Physics* **23** (1955), 356–359.

Backtrack applications are nicely adaptable to parallel programming, because different parts of the search tree are often completely independent of each other; thus disjoint subtrees can be explored on different machines, with a minimum of interprocess communication. Already in 1964, D. H. Lehmer explained how to subdivide a problem so that two computers of different speeds could work on it simultaneously and finish at the same time. The problem that he considered had a search tree of known shape (see Theorem 7.2.1.3L); but we can do essentially similar load balancing even in much more complicated situations, by using Monte Carlo estimates of the subtree sizes. Although many ideas for parallelizing combinatorial searches have been developed over the years, such techniques are beyond the scope of this book. Readers can find a nice introduction to a fairly general approach in the paper by R. Finkel and U. Manber, *ACM Transactions on Programming Languages and Systems* **9** (1987), 235–256.

M. Alekhnovich, A. Borodin, J. Buresh-Oppenheim, R. Impagliazzo, A. Magen, and T. Pitassi have defined *priority branching trees*, a general model of computation with which they were able to prove rigorous bounds on what backtrack programs can do, in *Computational Complexity* **20** (2011), 679–740.

<!-- [Vol. 4B | Book Page 55 | PDF Page 75] -->
<a id="page-55"></a>

## EXERCISES

- **► 1.** \[22\] Explain how the tasks of generating (i) $n$-tuples, (ii) permutations of distinct items, (iii) combinations, (iv) integer partitions, (v) set partitions, and (vi) nested parentheses can all be regarded as special cases of backtrack programming, by presenting suitable domains $D_k$ and cutoff properties $P_l(x_1, \dots, x_l)$ that satisfy (1) and (2).

- **2.** \[10\] True or false: We can choose $D_1$ so that $P_1(x_1)$ is always true.

- **3.** \[20\] Let $T$ be any tree. Is it possible to define domains $D_k$ and cutoff properties $P_l(x_1, \dots, x_l)$ so that $T$ is the backtrack tree traversed by Algorithm B?

- **4.** \[16\] Using a chessboard and eight coins to represent queens, one can follow the steps of Algorithm B and essentially traverse the tree of Fig. 68 by hand in about three hours. Invent a trick to save half of the work.

- **► 5.** \[20\] Reformulate Algorithm B as a *recursive* procedure called $\operatorname{try}(l)$, having global variables $n$ and $x_1 \dots x_n$, to be invoked by saying ‘$\operatorname{try}(1)$’. Can you imagine why the author of this book decided *not* to present the algorithm in such a recursive form?

- **6.** \[20\] Given $r$, with $1 \le r \le 8$, in how many ways can $7$ nonattacking queens be placed on an $8 \times 8$ chessboard, if no queen is placed in row $r$?

- **7.** \[20\] (T. B. Sprague, 1890.) Are there any values $n > 5$ for which the $n$ queens problem has a “framed” solution with $x_1 = 2$, $x_2 = n$, $x_{n-1} = 1$, and $x_n = n - 1$?

- **8.** \[20\] Are there two $8$-queen placements with the same $x_1 x_2 x_3 x_4 x_5 x_6$?

- **9.** \[21\] Can a $4m$-queen placement have $3m$ queens on “white” squares?

- **► 10.** \[22\] Adapt Algorithm W to the $n$ queens problem, using bitwise operations on $n$-bit numbers as suggested in the text.

- **11.** \[*M25*\] (W. Ahrens, 1910.) Both solutions of the $n$ queens problem when $n = 4$ have *quarterturn symmetry*: Rotation by $90^\circ$ leaves them unchanged, but reflection doesn’t.

  - **a)** Can the $n$ queens problem have a solution with reflection symmetry?
  - **b)** Show that quarterturn symmetry is impossible if $n \bmod 4 \in \{2, 3\}$.
  - **c)** Sometimes the solution to an $n$ queens problem contains four queens that form the corners of a tilted square, as shown here. Prove that we can always get another solution by tilting the square the other way (but leaving the other $n - 4$ queens in place).
  - **d)** Let $C_n$ be the number of solutions with $90^\circ$ symmetry, and suppose $c_n$ of them have $x_k > k$ for $1 \le k \le n/2$. Prove that $C_n = 2^{\lfloor n/4 \rfloor} c_n$.

![Exercise 7.2.2–11: Tilted squares of four queens](../../assets/vol4b/ex_7_2_2_11_boards.png)

- **12.** \[*M28*\] (*Wraparound queens.*) Replace (3) by the stronger conditions ‘$x_j \ne x_k$, $(x_k - x_j) \bmod n \ne k - j$, $(x_j - x_k) \bmod n \ne k - j$’. (The $n \times n$ grid becomes a torus.) Prove that the resulting problem is solvable if and only if $n$ is not divisible by $2$ or $3$.

- **13.** \[*M30*\] For which $n \ge 0$ does the $n$ queens problem have at least one solution?

- **14.** \[*M25*\] If exercise 12 has $T(n)$ toroidal solutions, show that $Q(mn) \ge Q(m)^n T(n)$.

- **15.** \[*HM42*\] (M. Simkin, 2021.) Show that $Q(n) \approx \sigma^n n!$ as $n \to \infty$, where $\sigma \approx 0.389068$.

- **16.** \[21\] Let $H(n)$ be the number of ways that $n$ queen bees can occupy an $n \times n$ honeycomb so that no two are in the same line. (For example, one of the $H(4) = 7$ ways is shown here.) Compute $H(n)$ for small $n$.

![Exercise 7.2.2–16: Queen bees on an n x n honeycomb](../../assets/vol4b/ex_7_2_2_16_honeycomb.png)

- **17.** \[15\] J. H. Quick (a student) noticed that the loop in step L2 of Algorithm L can be changed from ‘while $x_l < 0$’ to ‘while $x_l \ne 0$’, because $x_l$ cannot be positive at

<!-- [Vol. 4B | Book Page 56 | PDF Page 76] -->
<a id="page-56"></a>

  that point of the algorithm. So he decided to eliminate the minus signs and just set $x_{l+k+1} \leftarrow k$ in step L3. Was it a good idea?

- **18.** \[17\] Suppose that $n = 4$ and Algorithm L has reached step L2 with $l = 4$ and $x_1 x_2 x_3 = 241$. What are the current values of $x_4 x_5 x_6 x_7 x_8$, $p_0 p_1 p_2 p_3 p_4$, and $y_1 y_2 y_3$?

- **19.** \[*M10*\] What are the domains $D_l$ in Langford’s problem (7)?

- **► 20.** \[21\] Extend Algorithm L so that it forces $x_l \leftarrow k$ whenever $k \notin \{x_1, \dots, x_{l-1}\}$ and $l \ge 2n - k - 1$.

- **► 21.** \[*M25*\] If $x = x_1 x_2 \dots x_{2n}$, let $x^D = (-x_{2n})\dots(-x_2)(-x_1) = -x^R$ be its dual.

  - **a)** Show that if $n$ is odd and $x$ solves Langford’s problem (7), we have $x_k = n$ for some $k \le \lfloor n/2 \rfloor$ if and only if $x_k^D = n$ for some $k > \lfloor n/2 \rfloor$.
  - **b)** Find a similar rule that distinguishes $x$ from $x^D$ when $n$ is even.
  - **c)** Consequently the algorithm of exercise 20 can be modified so that exactly one of each dual pair of solutions $\{x, x^D\}$ is visited.

- **22.** \[*M26*\] Explore “loose Langford pairs”: Replace ‘$j + k + 1$’ in (7) by ‘$j + \lfloor 3k/2 \rfloor$’.

- **23.** \[17\] We can often obtain one word rectangle from another by changing only a letter or two. Can you think of any $5 \times 6$ word rectangles that almost match (10)?

- **24.** \[20\] Customize Algorithm B so that it will find all $5 \times 6$ word rectangles.

- **► 25.** \[25\] Explain how to use *orthogonal lists*, as in Fig. 13 of Section 2.2.6, so that it’s easy to visit all $5$-letter words whose $k$th character is $c$, given $1 \le k \le 5$ and $\texttt{a} \le c \le \texttt{z}$. Use those sublists to speed up the algorithm of exercise 24.

- **26.** \[21\] Can you find nice word rectangles of sizes $5 \times 7$, $5 \times 8$, $5 \times 9$, $5 \times 10$?

- **27.** \[22\] What profile and average node costs replace (13) and (14) when we ask the algorithm of exercise 25 for $6 \times 5$ word rectangles instead of $5 \times 6$?

- **► 28.** \[23\] The method of exercises 24 and 25 does $n$ levels of backtracking to fill the cells of an $m \times n$ rectangle one column at a time, using a trie to detect illegal prefixes in the rows. Devise a method that does $mn$ levels of backtracking and fills just *one* cell per level, using tries for *both* rows and columns.

- **29.** \[20\] Do any $5 \times 6$ word rectangles contain fewer than $11$ different words?

- **30.** \[22\] *Symmetric* word squares, whose columns are the same as their rows, were popular in England during the 1850s. For example, A. De Morgan praised the square
  $$\begin{matrix}
  \texttt{L} & \texttt{E} & \texttt{A} & \texttt{V} & \texttt{E} \\
  \texttt{E} & \texttt{L} & \texttt{L} & \texttt{E} & \texttt{N} \\
  \texttt{A} & \texttt{L} & \texttt{O} & \texttt{N} & \texttt{E} \\
  \texttt{V} & \texttt{E} & \texttt{N} & \texttt{O} & \texttt{M} \\
  \texttt{E} & \texttt{N} & \texttt{E} & \texttt{M} & \texttt{Y}
  \end{matrix}$$
  because it actually is “meaningful”! Determine the total number of symmetric $5 \times 5$ word squares, by adapting the method of exercise 28. How many belong to $\texttt{WORDS}(500)$?

- **31.** \[20\] (Charles Babbage, 1864.) Do any of the symmetric $5 \times 5$ word squares also have valid words on both diagonals?

- **32.** \[22\] How many symmetric word squares of sizes $2 \times 2$, $3 \times 3$, $\dots$, are supported by *The Official SCRABBLE$^\circledR$ Players Dictionary*, fourth edition (Hasbro, 2005)?

- **33.** \[21\] Puzzlers who tried to construct word squares by hand found long ago that it was easiest to work from bottom to top. Therefore they used “reverse dictionaries,” whose words appear in colex order. Does this idea speed up computer experiments?

<!-- [Vol. 4B | Book Page 57 | PDF Page 77] -->
<a id="page-57"></a>

- **34.** \[15\] What’s the largest commafree subset of the following words?
  $$\texttt{aced}\ \ \texttt{babe}\ \ \texttt{bade}\ \ \texttt{bead}\ \ \texttt{beef}\ \ \texttt{cafe}\ \ \texttt{cede}\ \ \texttt{dada}\ \ \texttt{dead}\ \ \texttt{deaf}\ \ \texttt{face}\ \ \texttt{fade}\ \ \texttt{feed}$$

- **► 35.** \[22\] Let $w_1$, $w_2$, $\dots$, $w_n$ be four-letter words on an $m$-letter alphabet. Design an algorithm that accepts or rejects each $w_j$, according as $w_j$ is commafree or not with respect to the accepted words of $\{w_1, \dots, w_{j-1}\}$.

- **36.** \[*M22*\] A two-letter block code on an $m$-letter alphabet can be represented as a digraph $D$ on $m$ vertices, with $a \to b$ if and only if $ab$ is a codeword.

  - **a)** Prove that the code is commafree $\iff D$ has no oriented paths of length $3$.
  - **b)** How many arcs can be in an $m$-vertex digraph with no oriented paths of length $r$?

- **► 37.** \[*M30*\] (W. L. Eastman, 1965.) The following elegant construction yields a commafree code of maximum size for any *odd* block length $n$, over any alphabet. Given a sequence $x = x_0 x_1 \dots x_{n-1}$ of nonnegative integers, where $x$ differs from each of its other cyclic shifts $x_k \dots x_{n-1} x_0 \dots x_{k-1}$ for $0 < k < n$, the procedure outputs a cyclic shift $\sigma x$ with the property that the set of all such $\sigma x$ is commafree.

  We regard $x$ as an infinite periodic sequence $\langle x_n \rangle$ with $x_k = x_{k-n}$ for all $k \ge n$. Each cyclic shift then has the form $x_k x_{k+1} \dots x_{k+n-1}$. The simplest nontrivial example occurs when $n = 3$, where $x = x_0 x_1 x_2 x_0 x_1 x_2 x_0 \dots$ and we don’t have $x_0 = x_1 = x_2$. In this case the algorithm outputs $x_k x_{k+1} x_{k+2}$ where $x_k \ge x_{k+1} < x_{k+2}$; and the set of all such triples clearly satisfies the commafree condition.

  One key idea is to think of $x$ as partitioned into $t$ substrings by boundary markers $b_j$, where $0 \le b_0 < b_1 < \cdots < b_{t-1} < n$ and $b_j = b_{j-t} + n$ for $j \ge t$. Then substring $y_j$ is $x_{b_j} x_{b_j+1} \dots x_{b_{j+1}-1}$. The number $t$ of substrings is always odd. Initially $t = n$ and $b_j = j$ for all $j$; ultimately $t = 1$, and $\sigma x = y_0$ is the desired output.

  Eastman’s algorithm is based on comparison of adjacent substrings $y_{j-1}$ and $y_j$. If those substrings have the same length, we use lexicographic comparison; otherwise we declare that the longer substring is bigger.

  The second key idea is the notion of “dips,” which are substrings of the form $z = z_1 \dots z_k$ where $k \ge 2$ and $z_1 \ge \cdots \ge z_{k-1} < z_k$. It’s easy to see that any string $y = y_0 y_1 \dots$ in which we have $y_i < y_{i+1}$ for infinitely many $i$ can be factored into a sequence of dips, $y = z^{(0)} z^{(1)} \dots$, and this factorization is unique. For example,
  $$3141592653589793238462643383\dots = 314\ 15\ 926\ 535\ 89\ 79\ 323\ 846\ 26\ 4338\ 3\dots\,.$$
  Furthermore, if $y$ is a periodic sequence, its factorization into dips is also ultimately periodic, although some of the initial factors may not occur in the period. For example,
  $$123443550123443550123443550\dots = 12\ 34\ 435\ 501\ 23\ 4435\ 501\ 23\ 4435\ \dots\,.$$
  Given a periodic, nonconstant sequence $y$ described by boundary markers as above, where the period length $t$ is odd, its periodic factorization will contain an odd number of odd-length dips. Each round of Eastman’s algorithm simply retains the boundary points at the left of those odd-length dips. Then $t$ is reset to the number of retained boundary points, and another round begins if $t > 1$.

  - **a)** Play through the algorithm by hand when $n = 19$ and $x = 3141592653589793238$.
  - **b)** Show that the number of rounds is at most $\lfloor \log_3 n \rfloor$.
  - **c)** Exhibit a binary $x$ that achieves this worst-case bound when $n = 3^e$.
  - **d)** Implement the algorithm with full details. (It’s surprisingly short!)
  - **e)** Explain why the algorithm yields a commafree code.

<!-- [Vol. 4B | Book Page 58 | PDF Page 78] -->
<a id="page-58"></a>

- **38.** \[*HM28*\] What is the probability that Eastman’s algorithm finishes in one round? (Assume that $x$ is a random $m$-ary string of odd length $n > 1$, unequal to any of its other cyclic shifts. Use a generating function to express the answer.)

- **39.** \[18\] Why can’t a commafree code of length $(m^4 - m^2)/4$ contain $0001$ and $2000$?

- **► 40.** \[15\] Why do you think sequential data structures such as (16)–(23) weren’t featured in Section 2.2.2 of this series of books (entitled “Sequential Allocation”)?

- **41.** \[17\] What’s the significance of (a) $\texttt{MEM[40d]=5e}$ and (b) $\texttt{MEM[904]=84}$ in Table 1?

- **42.** \[18\] Why does Table 2 have (a) $\texttt{MEM[f8] = e7}$ and (b) $\texttt{MEM[a0d] = ba}$?

- **43.** \[20\] Suppose you’re using the undoing scheme (26) and the operation $\sigma \leftarrow \sigma + 1$ has just bumped the current stamp $\sigma$ to zero. What should you do?

- **► 44.** \[25\] Spell out the low-level implementation details of the candidate selection process in step C2 of Algorithm C. Use the routine $\operatorname{store}(a, v)$ of (26) whenever changing the contents of $\texttt{MEM}$, and use the following selection strategy:

  - **a)** Find a class $c$ with the least number $r$ of blue words.
  - **b)** If $r = 0$, set $x \leftarrow -1$; otherwise set $x$ to a word in class $c$.
  - **c)** If $r > 1$, use the poison list to find an $x$ that maximizes the number of blue words that could be killed on the other side of the prefix or suffix list that contains $x$.

- **► 45.** \[28\] Continuing exercise 44, spell out the details of step C3 when $x \ge 0$.

  - **a)** What updates should be done to $\texttt{MEM}$ when a blue word $x$ becomes red?
  - **b)** What updates should be done to $\texttt{MEM}$ when a blue word $x$ becomes green?
  - **c)** Step C3 begins its job by making $x$ green as in part (b). Explain how it should finish its job by updating the poison list.

- **46.** \[*M35*\] Is there a *binary* ($m = 2$) commafree code with one codeword in each of the $\bigl(\sum_{d \backslash n} \mu(d) 2^{n/d}\bigr)/n$ cycle classes, for every word length $n$?

- **47.** \[*HM29*\] A commafree code on $m$ letters is equivalent to at most $2m!$ such codes if we permute the letters and/or replace each codeword by its left-right reflection.

  Determine all of the nonisomorphic commafree codes of length $4$ on $m$ letters when $m$ is (a) $2$ (b) $3$ (c) $4$ and there are (a) $3$ (b) $18$ (c) $57$ codewords.

- **48.** \[*M42*\] Find a maximum-size commafree code of length $4$ on $m = 5$ letters.

- **49.** \[20\] Explain how the choices in Fig. 69 were determined from the “random” bits that are displayed. For instance, why was $X_2$ set to $1$ in Fig. 69(b)?

- **50.** \[*M15*\] Interpret the value $\operatorname{E}(D_1 \dots D_l)$, in the text’s Monte Carlo algorithm.

- **51.** \[*M22*\] What’s a simple martingale that corresponds to Theorem E?

- **► 52.** \[*HM25*\] Elmo uses Algorithm E with $D_k = \{1, \dots, n\}$, $P_l = [x_1 > \cdots > x_l]$, $c = 1$.

  - **a)** Alice flips $n$ coins independently, where coin $k$ yields “heads” with probability $1/k$. True or false: She obtains exactly $l$ heads with probability $\left[\begin{matrix} n \\ l \end{matrix}\right]/n!$.
  - **b)** Let $Y_1$, $Y_2$, $\dots$, $Y_l$ be the numbers on the coins that come up heads. (Thus $Y_1 = 1$, and $Y_2 = 2$ with probability $1/2$.) Show that $\Pr(\text{Alice obtains } Y_1, Y_2, \dots, Y_l) = \Pr(\text{Elmo obtains } X_1 = Y_l, X_2 = Y_{l-1}, \dots, X_l = Y_1)$.
  - **c)** Prove that Alice q.s. obtains at most $(\ln n)(\ln\ln n)$ heads.
  - **d)** Consequently Elmo’s $S$ is q.s. less than $\exp((\ln n)^2(\ln\ln n))$.

- **► 53.** \[*M30*\] Extend Algorithm B so that it also computes the minimum, maximum, mean, and variance of the Monte Carlo estimates $S$ produced by Algorithm E.

<!-- [Vol. 4B | Book Page 59 | PDF Page 79] -->
<a id="page-59"></a>

- **54.** \[*M21*\] Instead of choosing each $y_i$ in step E5 with probability $1/d$, we could use a biased distribution where $\Pr(I = i \mid X_1, \dots, X_{l-1}) = p_{X_1 \dots X_{l-1}}(y_i) > 0$. How should the estimate $S$ be modified so that its expected value in this general scheme is still $C()$?

- **55.** \[*M20*\] If all costs $c(x_1, \dots, x_l)$ are positive, show that the biased probabilities of exercise 54 can be chosen in such a way that the estimate $S$ is always exact.

- **► 56.** \[*M25*\] The commafree code search procedure in Algorithm C doesn’t actually fit the mold of Algorithm E, because it incorporates lookahead, dynamic ordering, reversible memory, and other enhancements to the basic backtrack paradigms. How could its running time be reliably estimated with Monte Carlo methods?

- **57.** \[*HM21*\] Algorithm E can potentially follow $M$ different paths $X_1 \dots X_{l-1}$ before it terminates, where $M$ is the number of leaves of the backtrack tree. Suppose the final values of $D$ at those leaves are $D^{(1)}$, $\dots$, $D^{(M)}$. Prove that $(D^{(1)} \dots D^{(M)})^{1/M} \ge M$.

- **58.** \[27\] The text’s king path problem is a special case of the general problem of counting simple paths from vertex $s$ to vertex $t$ in a given graph.

  We can generate such paths by random walks from $s$ that don’t get stuck, if we maintain a table of values $\texttt{DIST}(v)$ for all vertices $v$ not yet in the path, representing the shortest distance from $v$ to $t$ through unused vertices. For with such a table we can simply move at each step to a vertex for which $\texttt{DIST}(v) < \infty$.

  Devise a way to update the $\texttt{DIST}$ table dynamically without unnecessary work.

- **59.** \[26\] A ZDD with $3,174,197$ nodes can be constructed for the family of all simple corner-to-corner king paths on a chessboard, using the method of exercise 7.1.4–225. Explain how to use this ZDD to compute (a) the total length of all paths; (b) the number of paths that touch any given subset of the center and/or corner points.

- **► 60.** \[20\] Experiment with biased random walks (see exercise 54), weighting each non-dead-end king move to a new vertex $v$ by $1 + \texttt{DIST}(v)^2$ instead of choosing every such move with the same probability. Does this strategy improve on Fig. 70?

- **61.** \[*HM26*\] Let $P_n$ be the number of integer sequences $x_1 \dots x_n$ such that $x_1 = 1$ and $1 \le x_{k+1} \le 2x_k$ for $1 \le k < n$. (The first few values are $1$, $2$, $6$, $26$, $166$, $1626$, $\dots$; this sequence was introduced by A. Cayley in *Philosophical Magazine* (4) **13** (1857), 245–248, who showed that $P_n$ enumerates the partitions of $2^n - 1$ into powers of $2$.)

  - **a)** Show that $P_n$ is the number of different profiles that are possible for a binary tree of height $n$.
  - **b)** Find an efficient way to compute $P_n$ for large $n$. *Hint:* Consider the more general sequence $P_n^{(m)}$, defined similarly but with $x_1 = m$.
  - **c)** Use the estimation procedure of Theorem E to prove that $P_n \ge 2^{\binom{n}{2}}/(n - 1)!$.

- **► 62.** \[22\] When the faces of four cubes are colored randomly with four colors, estimate the probability that the corresponding “Instant Insanity” puzzle has a unique solution. How many $2$-regular graphs tend to appear during the “factored” solution process?

- **63.** \[20\] Find *five* cubes, each of whose faces has one of *five* colors, and where every color occurs at least five times, such that the corresponding puzzle has a unique solution.

- **64.** \[24\] Assemble five cubes with uppercase letters on each face, using the patterns

![Exercise 7.2.2–64: Five unfolded cube patterns](../../assets/vol4b/ex_7_2_2_64_cubes.png)

  By extending the principles of “Instant Insanity,” show that these cubes can be placed in a row so that four $5$-letter words are visible. (Each word’s letters should have a consistent orientation. The letters $\mathsf{C}$ and $\mathsf{U}$, $\mathsf{H}$ and $\mathsf{I}$, $\mathsf{N}$ and $\mathsf{Z}$ are related by $90^\circ$ rotation.)

<!-- [Vol. 4B | Book Page 60 | PDF Page 80] -->
<a id="page-60"></a>

- **65.** \[25\] Show that the generalized “Instant Insanity” problem, with $n$ cubes and $n$ colors on their faces, is NP-complete, even though cases with small $n$ are fairly easy.

- **► 66.** \[23\] (*The Fool’s Disk.*) “Rotate the four disks of the left-hand illustration below so that the four numbers on each ray sum to $12$.” (The current sums are $4 + 3 + 2 + 4 = 13$, etc.) Show that this problem factors nicely, so that it can be solved readily by hand.

![Exercises 7.2.2–66 and 67: The Fool's Disk and The Royal Aquarium Thirteen Puzzle](../../assets/vol4b/ex_7_2_2_66_67_puzzles.png)

- **► 67.** \[26\] (*The Royal Aquarium Thirteen Puzzle.*) “Rearrange the nine cards of the right-hand illustration above, optionally rotating some of them by $180^\circ$, so that the six horizontal sums of gray letters and the six vertical sums of black letters all equal $13$.” (The current sums are $1 + 5 + 4 = 10$, $\dots$, $7 + 5 + 7 = 19$.) The author of *Hoffmann’s Puzzles Old and New* (1893) stated that “There is no royal road to the solution. The proper order must be arrived at by successive transpositions until the conditions are fulfilled.” Prove that he was wrong: “Factor” this problem and solve it by hand.

- **► 68.** \[28\] (Johan de Ruiter, 14 March 2018.) Put a digit into each empty box, in such a way that every box names the exact number of distinct digits that it points to.

![Exercise 7.2.2–68: Pointer-box digit puzzle](../../assets/vol4b/ex_7_2_2_68_boxes.png)

- **69.** \[41\] Is there a puzzle like exercise 68 whose clues contain *more* than $32$ digits of $\pi$?

- **70.** \[*HM40*\] (M. Bousquet-Mélou.) Consider self-avoiding paths from the upper left corner of an $m \times n$ grid to the lower right, where each step is either up, down, or to the right. If we generate such paths at random, making either $1$ or $2$ or $3$ choices at each step as in Algorithm E, the expected value $\operatorname{E} D_{mn}$ is the total number of such paths, $m^{n-1}$. But the variance is considerably larger: Construct polynomials $P_m(z)$ and $Q_m(z)$ such that we have $G_m(z) = \sum_{n=1}^\infty (\operatorname{E} D_{mn}^2) z^n = z P_m(z)/Q_m(z)$ for $m \ge 2$. For example, $G_3(z) = (z + z^2)/(1 - 9z - 6z^2) = z + 10z^2 + 96z^3 + 924z^4 + 8892z^5 + \cdots\,$. Prove furthermore that $\operatorname{E} D_{mn}^2 = \Theta(\rho_m^n)$, where $\rho_m = 2^m + O(1)$.

<!-- [Vol. 4B | Book Page 61 | PDF Page 81] -->
<a id="page-61"></a>

**Table 666**
TWENTY QUESTIONS (SEE EXERCISE 71)

---

**1.** The first question whose answer is A is:
(A) $1$ $\qquad$ (B) $2$ $\qquad$ (C) $3$ $\qquad$ (D) $4$ $\qquad$ (E) $5$

**2.** The next question with the same answer as this one is:
(A) $4$ $\qquad$ (B) $6$ $\qquad$ (C) $8$ $\qquad$ (D) $10$ $\qquad$ (E) $12$

**3.** The only two consecutive questions with identical answers are questions:
(A) $15$ and $16$ $\quad$ (B) $16$ and $17$ $\quad$ (C) $17$ and $18$ $\quad$ (D) $18$ and $19$ $\quad$ (E) $19$ and $20$

**4.** The answer to this question is the same as the answers to questions:
(A) $10$ and $13$ $\quad$ (B) $14$ and $16$ $\quad$ (C) $7$ and $20$ $\quad$ (D) $1$ and $15$ $\quad$ (E) $8$ and $12$

**5.** The answer to question $14$ is:
(A) B $\qquad$ (B) E $\qquad$ (C) C $\qquad$ (D) A $\qquad$ (E) D

**6.** The answer to this question is:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) none of those

**7.** An answer that appears most often is:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) E

**8.** Ignoring answers that appear equally often, the least common answer is:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) E

**9.** The sum of all question numbers whose answers are correct and the same as this one is:
(A) $\in [59\mathinner{..}62]$ $\quad$ (B) $\in [52\mathinner{..}55]$ $\quad$ (C) $\in [44\mathinner{..}49]$ $\quad$ (D) $\in [59\mathinner{..}67]$ $\quad$ (E) $\in [44\mathinner{..}53]$

**10.** The answer to question $17$ is:
(A) D $\qquad$ (B) B $\qquad$ (C) A $\qquad$ (D) E $\qquad$ (E) wrong

**11.** The number of questions whose answer is D is:
(A) $2$ $\qquad$ (B) $3$ $\qquad$ (C) $4$ $\qquad$ (D) $5$ $\qquad$ (E) $6$

**12.** The number of *other* questions with the same answer as this one is the same as the number of questions with answer:
(A) B $\qquad$ (B) C $\qquad$ (C) D $\qquad$ (D) E $\qquad$ (E) none of those

**13.** The number of questions whose answer is E is:
(A) $5$ $\qquad$ (B) $4$ $\qquad$ (C) $3$ $\qquad$ (D) $2$ $\qquad$ (E) $1$

**14.** No answer appears exactly this many times:
(A) $2$ $\qquad$ (B) $3$ $\qquad$ (C) $4$ $\qquad$ (D) $5$ $\qquad$ (E) none of those

**15.** The set of odd-numbered questions with answer A is:
(A) $\{7\}$ $\qquad$ (B) $\{9\}$ $\qquad$ (C) not $\{11\}$ $\qquad$ (D) $\{13\}$ $\qquad$ (E) $\{15\}$

**16.** The answer to question $8$ is the same as the answer to question:
(A) $3$ $\qquad$ (B) $2$ $\qquad$ (C) $13$ $\qquad$ (D) $18$ $\qquad$ (E) $20$

**17.** The answer to question $10$ is:
(A) C $\qquad$ (B) D $\qquad$ (C) B $\qquad$ (D) A $\qquad$ (E) correct

**18.** The number of prime-numbered questions whose answers are vowels is:
(A) prime $\qquad$ (B) square $\qquad$ (C) odd $\qquad$ (D) even $\qquad$ (E) zero

**19.** The last question whose answer is B is:
(A) $14$ $\qquad$ (B) $15$ $\qquad$ (C) $16$ $\qquad$ (D) $17$ $\qquad$ (E) $18$

**20.** The maximum score that can be achieved on this test is:
(A) $18$ $\qquad$ (B) $19$ $\qquad$ (C) $20$ $\qquad$ (D) indeterminate
$\phantom{\text{(A) } 18 \qquad \text{(B) } 19 \qquad \text{(C) } 20}\quad$ (E) achievable only by getting this question wrong

---

- **► 71.** \[*M29*\] (Donald R. Woods, 2000.) Find all ways to maximize the number of correct answers to the questionnaire in Table 666. Each question must be answered with a letter from A to E. *Hint:* Begin by clarifying the exact meaning of this exercise. What answers are best for the following two-question, two-letter “warmup problem”?

  **1.** (A) Answer 2 is B. $\qquad\qquad$ (B) Answer 1 is A.
  **2.** (A) Answer 1 is correct. $\qquad$ (B) Either answer 2 is wrong or answer 1 is A, but not both.

- **72.** \[*HM28*\] Show that exercise 71 has a surprising, somewhat paradoxical answer if two changes are made to Table 666: 9(E) becomes ‘$\in [39\mathinner{..}43]$’; 15(C) becomes ‘$\{11\}$’.

<!-- [Vol. 4B | Book Page 62 | PDF Page 82] -->
<a id="page-62"></a>

- **► 73.** \[30\] (*A clueless anacrostic.*) The letters of $29$ five-letter words
  $$\underset{1}{\underline{\phantom{00}}}\,\underset{2}{\underline{\phantom{00}}}\,\underset{3}{\underline{\phantom{00}}}\,\underset{4}{\underline{\phantom{00}}}\,\underset{5}{\underline{\phantom{00}}},\quad \underset{6}{\underline{\phantom{00}}}\,\underset{7}{\underline{\phantom{00}}}\,\underset{8}{\underline{\phantom{00}}}\,\underset{9}{\underline{\phantom{00}}}\,\underset{10}{\underline{\phantom{00}}},\quad \underset{11}{\underline{\phantom{00}}}\,\underset{12}{\underline{\phantom{00}}}\,\underset{13}{\underline{\phantom{00}}}\,\underset{14}{\underline{\phantom{00}}}\,\underset{15}{\underline{\phantom{00}}},\quad \underset{16}{\underline{\phantom{00}}}\,\underset{17}{\underline{\phantom{00}}}\,\underset{18}{\underline{\phantom{00}}}\,\underset{19}{\underline{\phantom{00}}}\,\underset{20}{\underline{\phantom{00}}},\quad \dots,\quad \underset{141}{\underline{\phantom{00}}}\,\underset{142}{\underline{\phantom{00}}}\,\underset{143}{\underline{\phantom{00}}}\,\underset{144}{\underline{\phantom{00}}}\,\underset{145}{\underline{\phantom{00}}},$$
  all belonging to $\texttt{WORDS}(1000)$, have been shuffled to form the following mystery text:
  $$\begin{aligned}
  &\underset{30}{\underline{\phantom{00}}}\,\underset{29}{\underline{\phantom{00}}}\,\underset{9}{\underline{\phantom{00}}}\quad \underset{140}{\underline{\phantom{00}}}\,\underset{12}{\underline{\phantom{00}}}\,\underset{13}{\underline{\phantom{00}}}\,\underset{145}{\underline{\phantom{00}}}\,\underset{90}{\underline{\phantom{00}}}\,\underset{45}{\underline{\phantom{00}}}\,\underset{99}{\underline{\phantom{00}}}\quad \underset{26}{\underline{\phantom{00}}}\,\underset{107}{\underline{\phantom{00}}}\quad \underset{47}{\underline{\phantom{00}}}\,\underset{84}{\underline{\phantom{00}}}\,\underset{53}{\underline{\phantom{00}}}\,\underset{51}{\underline{\phantom{00}}}\,\underset{27}{\underline{\phantom{00}}}\,\underset{133}{\underline{\phantom{00}}}\,\underset{39}{\underline{\phantom{00}}}\quad \underset{137}{\underline{\phantom{00}}}\,\underset{139}{\underline{\phantom{00}}}\quad \underset{66}{\underline{\phantom{00}}}\,\underset{112}{\underline{\phantom{00}}}\,\underset{69}{\underline{\phantom{00}}}\,\underset{14}{\underline{\phantom{00}}}\,\underset{8}{\underline{\phantom{00}}}\,\underset{20}{\underline{\phantom{00}}}\,\underset{91}{\underline{\phantom{00}}}\,\underset{129}{\underline{\phantom{00}}}\,\underset{70}{\underline{\phantom{00}}} \\[4pt]
  &\underset{16}{\underline{\phantom{00}}}\,\underset{7}{\underline{\phantom{00}}}\,\underset{93}{\underline{\phantom{00}}}\,\underset{19}{\underline{\phantom{00}}}\,\underset{85}{\underline{\phantom{00}}}\quad \underset{101}{\underline{\phantom{00}}}\,\underset{76}{\underline{\phantom{00}}}\,\underset{78}{\underline{\phantom{00}}}\,\underset{44}{\underline{\phantom{00}}}\,\underset{10}{\underline{\phantom{00}}}\,\underset{106}{\underline{\phantom{00}}}\,\underset{60}{\underline{\phantom{00}}}\quad \underset{118}{\underline{\phantom{00}}}\,\underset{119}{\underline{\phantom{00}}}\quad \underset{24}{\underline{\phantom{00}}}\,\underset{25}{\underline{\phantom{00}}}\,\underset{100}{\underline{\phantom{00}}}\quad \underset{1}{\underline{\phantom{00}}}\,\underset{5}{\underline{\phantom{00}}}\,\underset{64}{\underline{\phantom{00}}}\,\underset{11}{\underline{\phantom{00}}}\,\underset{71}{\underline{\phantom{00}}}\quad \underset{42}{\underline{\phantom{00}}}\,\underset{122}{\underline{\phantom{00}}}\,\underset{123}{\underline{\phantom{00}}} \\[4pt]
  &\underset{103}{\underline{\phantom{00}}}\,\underset{104}{\underline{\phantom{00}}}\,\underset{63}{\underline{\phantom{00}}}\,\underset{49}{\underline{\phantom{00}}}\,\underset{31}{\underline{\phantom{00}}}\,\underset{121}{\underline{\phantom{00}}}\,\underset{98}{\underline{\phantom{00}}}\,\underset{79}{\underline{\phantom{00}}}\,\underset{80}{\underline{\phantom{00}}}\quad \underset{46}{\underline{\phantom{00}}}\,\underset{48}{\underline{\phantom{00}}}\quad \underset{134}{\underline{\phantom{00}}}\,\underset{135}{\underline{\phantom{00}}}\,\underset{131}{\underline{\phantom{00}}}\quad \underset{143}{\underline{\phantom{00}}}\,\underset{96}{\underline{\phantom{00}}}\,\underset{142}{\underline{\phantom{00}}}\,\underset{120}{\underline{\phantom{00}}}\,\underset{50}{\underline{\phantom{00}}}\,\underset{132}{\underline{\phantom{00}}}\,\underset{33}{\underline{\phantom{00}}}\,\underset{43}{\underline{\phantom{00}}}\,\underset{34}{\underline{\phantom{00}}}\,\underset{40}{\underline{\phantom{00}}}.\quad \dots \\[4pt]
  &\underset{111}{\underline{\phantom{00}}}\,\underset{97}{\underline{\phantom{00}}}\,\underset{113}{\underline{\phantom{00}}}\,\underset{105}{\underline{\phantom{00}}}\,\underset{38}{\underline{\phantom{00}}}\,\underset{102}{\underline{\phantom{00}}}\,\underset{62}{\underline{\phantom{00}}}\,\underset{65}{\underline{\phantom{00}}}\,\underset{114}{\underline{\phantom{00}}}\quad \underset{74}{\underline{\phantom{00}}}\,\underset{82}{\underline{\phantom{00}}}\,\underset{81}{\underline{\phantom{00}}}\,\underset{83}{\underline{\phantom{00}}}\,\underset{136}{\underline{\phantom{00}}}\,\underset{37}{\underline{\phantom{00}}}\,\underset{21}{\underline{\phantom{00}}}\,\underset{61}{\underline{\phantom{00}}}\,\underset{88}{\underline{\phantom{00}}}\,\underset{86}{\underline{\phantom{00}}}\,\underset{55}{\underline{\phantom{00}}}\quad \bigl(\underset{32}{\underline{\phantom{00}}}\,\underset{35}{\underline{\phantom{00}}}\quad \underset{117}{\underline{\phantom{00}}}\,\underset{116}{\underline{\phantom{00}}}\,\underset{23}{\underline{\phantom{00}}}\,\underset{52}{\underline{\phantom{00}}} \\[4pt]
  &\underset{56}{\underline{\phantom{00}}}\,\underset{17}{\underline{\phantom{00}}}\,\underset{18}{\underline{\phantom{00}}}\,\underset{94}{\underline{\phantom{00}}}\,\underset{67}{\underline{\phantom{00}}}\quad \underset{128}{\underline{\phantom{00}}}\,\underset{15}{\underline{\phantom{00}}}\,\underset{57}{\underline{\phantom{00}}}\,\underset{58}{\underline{\phantom{00}}}\,\underset{89}{\underline{\phantom{00}}}\quad \underset{87}{\underline{\phantom{00}}}\,\underset{109}{\underline{\phantom{00}}}\quad \underset{2}{\underline{\phantom{00}}}\,\underset{4}{\underline{\phantom{00}}}\,\underset{6}{\underline{\phantom{00}}}\,\underset{28}{\underline{\phantom{00}}}\,\underset{95}{\underline{\phantom{00}}}\,\underset{3}{\underline{\phantom{00}}}\,\underset{126}{\underline{\phantom{00}}}\,\underset{77}{\underline{\phantom{00}}}\,\underset{144}{\underline{\phantom{00}}}\,\underset{54}{\underline{\phantom{00}}}\,\underset{41}{\underline{\phantom{00}}}\bigr)\quad \underset{68}{\underline{\phantom{00}}}\,\underset{115}{\underline{\phantom{00}}} \\[4pt]
  &\underset{75}{\underline{\phantom{00}}}\,\underset{138}{\underline{\phantom{00}}}\,\underset{73}{\underline{\phantom{00}}}\,\underset{124}{\underline{\phantom{00}}}\,\underset{36}{\underline{\phantom{00}}}\,\underset{130}{\underline{\phantom{00}}}\,\underset{127}{\underline{\phantom{00}}}\,\underset{141}{\underline{\phantom{00}}}\quad \underset{22}{\underline{\phantom{00}}}\,\underset{92}{\underline{\phantom{00}}}\quad \underset{72}{\underline{\phantom{00}}}\,\underset{59}{\underline{\phantom{00}}}\quad \underset{108}{\underline{\phantom{00}}}\,\underset{125}{\underline{\phantom{00}}}\,\underset{110}{\underline{\phantom{00}}}.
  \end{aligned}$$
  Furthermore, their initial letters $\underset{1}{\underline{\phantom{00}}}$, $\underset{6}{\underline{\phantom{00}}}$, $\underset{11}{\underline{\phantom{00}}}$, $\underset{16}{\underline{\phantom{00}}}$, $\dots$, $\underset{141}{\underline{\phantom{00}}}$ identify the source of that quotation, which consists entirely of common English words. What does it say?

- **74.** \[21\] The fifteenth mystery word in exercise 73 is ‘$\underset{134}{\underline{\phantom{00}}}\,\underset{135}{\underline{\phantom{00}}}\,\underset{131}{\underline{\phantom{00}}}$’. Why does its special form lead to a partial *factorization* of that problem?

- **► 75.** \[30\] (*Connected subsets.*) Let $v$ be a vertex of some graph $G$, and let $H$ be a connected subset of $G$ that contains $v$. The vertices of $H$ can be listed in a canonical way by starting with $v_0 \leftarrow v$ and then letting $v_1$, $v_2$, $\dots$ be the neighbors of $v_0$ that lie in $H$, followed by the neighbors of $v_1$ that haven’t yet been listed, and so on. (We assume that the neighbors of each vertex are listed in some fixed order.)

  For example, if $G$ is the $3 \times 3$ grid $P_3 \mathbin{\square} P_3$, exactly $21$ of its connected five-element subsets contain the upper left corner element $v$. Their canonical orderings are

![Exercise 7.2.2–75: 21 canonical orderings of connected five-element subsets of P_3 box P_3](../../assets/vol4b/ex_7_2_2_75_grids.png)

  if we order the vertices top-to-bottom, left-to-right when listing their neighbors. (Vertices labeled $\textcircled{\scriptsize 0}$, $\textcircled{\scriptsize 1}$, $\textcircled{\scriptsize 2}$, $\textcircled{\scriptsize 3}$, $\textcircled{\scriptsize 4}$ indicate $v_0$, $v_1$, $v_2$, $v_3$, $v_4$. Other vertices are not in $H$.)

  Design a backtrack algorithm to generate all of the $n$-element connected subsets that contain a specified vertex $v$, given a graph that is represented in SGB format (which has $\texttt{ARCS}$, $\texttt{TIP}$, and $\texttt{NEXT}$ fields, as described near the beginning of Chapter 7).

- **76.** \[23\] Use the algorithm of exercise 75 to generate *all* of the connected $n$-element subsets of a given graph $G$. How many such subsets does $P_n \mathbin{\square} P_n$ have, for $1 \le n \le 9$?

- **77.** \[*M22*\] A $v$-reachable subset of a directed graph $G$ is a nonempty set of vertices $H$ with the property that every $u \in H$ can be reached from $v$ by at least one oriented path in $G|H$. (In particular, $v$ itself must be in $H$.)

  - **a)** The digraph $\vec{P}_3 \mathbin{\square} \vec{P}_3$ is like $P_3 \mathbin{\square} P_3$, except that all arcs between vertices are directed downward or to the right. Which of the $21$ connected subsets in exercise 75 are also $v$-reachable from the upper left corner element $v$ of $\vec{P}_3 \mathbin{\square} \vec{P}_3$?

<!-- [Vol. 4B | Book Page 63 | PDF Page 83] -->
<a id="page-63"></a>

  - **b)** True or false: $H$ is $v$-reachable if and only if $G|H$ contains a dual oriented spanning tree rooted at $v$. (An oriented tree has arcs $u \longrightarrow p_u$, where $p_u$ is the parent of the nonroot node $u$; in a *dual* oriented tree, the arcs are reversed: $p_u \longrightarrow u$.)
  - **c)** True or false: If $G$ is undirected, so that $w \longrightarrow u$ whenever $u \longrightarrow w$, its $v$-reachable subsets are the same as the connected subsets that contain $v$.
  - **d)** Modify the algorithm of exercise 75 so that it generates all of the $n$-element $v$-reachable subsets of a digraph $G$, given $n$, $v$, and $G$.

- **78.** \[22\] Extend the algorithm of exercise 77 to weighted graphs, in which every vertex has a nonnegative weight: Generate all of the connected induced subgraphs whose total weight $w$ satisfies $L \le w < U$.

- **► 79.** \[*M30*\] The author and his wife own a pipe organ that contains $812$ pipes, each of which is either playing or silent. Therefore $2^{812}$ different sounds (including silence) can potentially be created. However, the pipes are controlled by a conventional organ console, which has only $56 + 56 + 32 = 144$ keys and pedals that can be played by hands and feet, together with $20$ on-off switches to define the connections between keys and pipes. Therefore at most $2^{164}$ different sounds are actually playable! The purpose of this exercise is to determine the exact number of $n$-pipe playable sounds, for small $n$.

  The keys are binary vectors $s = s_0 s_1 \dots s_{55}$ and $g = g_0 g_1 \dots g_{55}$; the pedals are $p = p_0 p_1 \dots p_{31}$; the console control switches are $c = c_0 c_1 \dots c_{19}$; and the pipes are $r_{i,j}$ for $0 \le i < 16$ and $0 \le j < 56$. Here are the precise rules that define the pipe activity $r_{i,j}$ in terms of the input vectors $s$, $g$, $p$, and $c$ that are governed by the organist:
  $$\begin{aligned}
  r_{i,j} &= \begin{cases}
  c_i p_j \lor c_{i+15} p_{j-12}, & i \in \{0, 1\}; \\
  c_i p_j, & i \in \{2\};
  \end{cases} \\
  r_{i,j} &= \begin{cases}
  (c_i \lor c_{i+1}[j < 12]) s_j^*, & i \in \{3\}; \\
  c_i [j \ge 12] s_j^*, & i \in \{4, 8\}; \\
  c_i s_j^*, & i \in \{5, 6, 7\};
  \end{cases}
  \end{aligned}
  \qquad
  r_{i,j} = \begin{cases}
  (c_i \lor c_{i+1}[j < 12]) g_j^*, & i \in \{9\}; \\
  c_i [j \ge 12] g_j^*, & i \in \{10\}; \\
  c_i g_j^*, & i \in \{11, 12\}; \\
  (c_{13} \lor c_{14}) g_j^*, & i \in \{13\}; \\
  c_{14} g_j^*, & i \in \{14, 15\}.
  \end{cases}$$
  Here $p_j = 0$ if $j < 0$ or $j \ge 32$; $s_j^* = s_j \lor c_{17} g_j \lor c_{18} p_j$; $g_j^* = g_j \lor c_{19} p_j$. \[In organ jargon, the array of pipes has $16$ “ranks”; ranks $\{0, 1, 2\}$, $\{3, \dots, 8\}$, $\{9, \dots, 15\}$ constitute the Pedal, Swell, and Great divisions. Ranks $3$ and $4$ share their lower $12$ pipes, as do ranks $9$ and $10$. Ranks $13$, $14$, and $15$ form a “mixture,” $c_{14}$. Unit ranks $c_{15}$ and $c_{16}$ extend ranks $0$ and $1$, twelve notes higher. Console switches $c_{17}$, $c_{18}$, $c_{19}$ are “couplers” Swell $\to$ Great, Swell $\to$ Pedal, Great $\to$ Pedal, which explain the formulas for $s_j^*$ and $g_j^*$.\]

  A *playable sound* $S$ is a set of pairs $(i, j)$ such that we have $r_{i,j} = [(i, j) \in S]$ for at least one choice of the input vectors $s$, $g$, $p$, $c$. For example, the first chord of Bach’s *Toccata in D minor* is the $8$-pipe sound $\{(3, 33), (3, 45), (4, 33), (4, 45), (5, 33), (5, 45), (6, 33), (6, 45)\}$, which is achievable when $s_{33} = s_{45} = c_3 = c_4 = c_5 = c_6 = 1$ and all other inputs are $0$. We want to find the number $Q_n$ of playable sounds with $\|S\| = n$.

  - **a)** There are $16 \times 56$ variables $r_{i,j}$ but only $812$ actual pipes, because some of the ranks are incomplete. For which pairs $(i, j)$ is $r_{i,j}$ always false?
  - **b)** True or false: If $s \subseteq s'$, $g \subseteq g'$, $p \subseteq p'$, and $c \subseteq c'$, then $r \subseteq r'$.
  - **c)** Show that every playable sound is achievable with $c_{17} = c_{18} = c_{19} = 0$.
  - **d)** Find a $5$-pipe playable sound in which just five of the $s_j$, $g_j$, $p_j$, $c_j$ are nonzero.
  - **e)** For which $i$ and $i'$ are the $2$-pipe sounds $\{(i, 40), (i', 50)\}$ playable?
  - **f)** Determine $Q_1$ by hand, and explain why it is less than $812$.
  - **g)** Determine $Q_{811}$ by hand.
  - **h)** Determine $Q_2$, $\dots$, $Q_{10}$ by computer, and compare them to $\binom{812}{2}$, $\dots$, $\binom{812}{10}$.

<!-- [Vol. 4B | Book Page 64 | PDF Page 84] -->
<a id="page-64"></a>

> *We hold several threads in our hands,*
> *and the odds are that one or other of them guides us to the truth.*
> *We may waste time in following the wrong one,*
> *but sooner or later we must come upon the right.*
> — SHERLOCK HOLMES, in *The Hound of the Baskervilles* (1901)
>
> *The following Receipts are not a mere marrow-less collection of*
> *shreds, and patches, and cuttings, and pastings, from obsolete works,*
> *but a bona fide register of practical facts . . .*
> *the author submitting to a labour no preceding cookery-book-maker, perhaps,*
> *ever attempted to encounter; and having not only dressed, but eaten*
> *each Receipt before he set it down in his book.*
> — WILLIAM KITCHINER, *Apicius Redivivus; Or, The Cook’s Oracle* (1817)
>
> *Just as we hope you will learn from us, we have learned from you,*
> *from the recipes and short cuts and tips and traditions*
> *you have been kind enough to tell us about.*
> *Without your help, truly, this book could not have been written.*
> — *McCall’s Cook Book* (1963)
