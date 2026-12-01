<!-- [Vol. 4B | Book Page 124 | PDF Page 144] -->
<a id="page-124"></a>

The history of XCC solving is clearly still in its infancy, and much more work needs to be done. For example, many applications will benefit from improved ways to choose an item for branching—especially in step M3 of Algorithm M, where only a few strategies have been explored so far. It's important to maintain a good "focus"; furthermore, techniques of "factoring" can dramatically prune away unproductive branches, as shown for example in exercise 343.

Algorithm M deserves to be extended to Algorithm $\text{M}^\$$, and perhaps also to produce ZDD output. A further generalization would be to allow each item of each option to have an associated weight. (Thus the associated matrix, analogous to (5), would not consist merely of 0s and 1s.)

Hence we can expect to see many continued advances in XCC solving.

### EXERCISES — First Set

▶ **1.** *[M25]* A doubly linked list of $n$ elements, with a list head at $0$, begins with $\texttt{LLINK}(k) = k - 1$ and $\texttt{RLINK}(k - 1) = k$ for $1 \le k \le n$; furthermore $\texttt{LLINK}(0) = n$ and $\texttt{RLINK}(n) = 0$, as in (3). But after we use operation (1) to delete elements $a_1$, $a_2$, $\dots$, $a_n$, where $a_1 a_2 \dots a_n$ is a permutation of $\{1, 2, \dots, n\}$, the list will be empty and the links will be entangled as in (4).
- **a)** Show that the final settings of $\texttt{LLINK}$ and $\texttt{RLINK}$ can be described in terms of the binary search tree that is obtained when the keys $a_n, \dots, a_2, a_1$ (in reverse order) are inserted by Algorithm 6.2.2T into an initially empty tree.
- **b)** Say that permutations $a_1 a_2 \dots a_n$ and $b_1 b_2 \dots b_n$ are equivalent if they both yield the same $\texttt{LLINK}$ and $\texttt{RLINK}$ values after deletion. How many distinct equivalence classes arise, for a given value of $n$?
- **c)** How many of those equivalence classes contain just one permutation?

**2.** *[M30]* Continuing exercise 1, we know that the original list will be restored if we use (2) to undelete the elements $a_n$, $\dots$, $a_2$, $a_1$, reversing the order of deletion.
- **a)** Prove that it's restored *also* if we use the unreversed order $a_1$, $a_2$, $\dots$, $a_n$ (!).
- **b)** Is the original list restored if we undelete the elements in *any* order whatsoever?
- **c)** What if we delete only $k$ of the elements, say $a_1$, $\dots$, $a_k$, then undelete them in exactly the same order $a_1$, $\dots$, $a_k$. Is the list always restored?

**3.** *[20]* An $m \times n$ matrix that's supposed to be exactly covered can be regarded as a set of $n$ simultaneous equations in $m$ unknowns. For example, (5) is equivalent to
$$x_2 + x_4 = x_3 + x_5 = x_1 + x_3 = x_2 + x_4 + x_6 = x_1 + x_6 = x_3 + x_4 = x_2 + x_5 + x_6 = 1,$$
where each $x_k = [\text{choose row } k]$ is either $0$ or $1$.
- **a)** What is the general solution to those seven equations?
- **b)** Why is this approach to exact cover problems almost never useful in practice?

**4.** *[M20]* Given a graph $G$, construct a matrix with one row for each vertex $v$ and one column for each edge $e$, putting the value $[e \text{ touches } v]$ into column $e$ of row $v$. What do the exact covers of this "incidence matrix" represent?

**5.** *[18]* Among the many combinatorial problems that can be formulated in terms of 0–1 matrices, some of the most important deal with *families of sets*: The columns of the matrix represent elements of a given universe, and the rows represent subsets of that universe. The exact cover problem is then to partition the universe into such subsets. In geometric contexts, an exact cover is often called a *tiling*.

<!-- [Vol. 4B | Book Page 125 | PDF Page 145] -->
<a id="page-125"></a>

Equivalently, we can use the terminology of hypergraphs, speaking of hyperedges (rows) that consist of vertices (columns); then the exact cover problem is to find a perfect matching, also called a perfect packing, namely a set of nonoverlapping hyperedges that hit every vertex.

Such problems generally have *duals*, which arise when we transpose the rows and columns of the input matrix. What is the dual of the exact cover problem, in hypergraph terminology?

**6.** *[15]* If an exact cover problem has $N$ items and $M$ options, and if the total length of all options is $L$, how many nodes are in the data structures used by Algorithm X?

**7.** *[16]* Why is $\texttt{TOP}(23) = -4$ in Table 1? Why is $\texttt{DLINK}(23) = 25$?

**8.** *[22]* Design an algorithm to set up the initial memory contents of an exact cover problem, as needed by Algorithm X and illustrated in Table 1. The input to your algorithm should consist of a sequence of lines with the following format:
- The very first line lists the names of all items.
- Each remaining line specifies the items of a particular option, one option per line.

**9.** *[18]* Explain how to branch in step X3 on an item $i$ for which $\texttt{LEN}(i)$ is minimum. If several items have that minimum length, $i$ itself should also be minimum. (This choice is often called the "minimum remaining values" (MRV) heuristic.)

**10.** *[20]* In some applications the MRV heuristic of exercise 9 leads the search astray, because certain primary items have short lists yet convey little information about desirable choices. Modify answer 9 so that an item $p$ whose name does not begin with the character '$\texttt{\#}$' will be chosen only if $\texttt{LEN}(p) \le 1$ or no other choices exist. (This tactic is called the "sharp preference" heuristic.)

▶ **11.** *[19]* Play through Algorithm X by hand, using exercise 9 in step X3 and the input in Table 1, until first reaching step X7. What are the contents of memory at that time?

▶ **12.** *[21]* Design an algorithm that prints the option associated with a given node $x$, cyclically ordering the option so that $\texttt{TOP}(x)$ is its first item. Also print the position of that option in the vertical list for that item. (For example, if $x = 21$ in Table 1, your algorithm should print '$d\ f\ a$' and state that it's option 2 of 3 in the list for item $d$.)

**13.** *[16]* When Algorithm X finds a solution in step X2, how can we use the values of $x_0 x_1 \dots x_{l-1}$ to figure out what that solution is?

▶ **14.** *[20]* (*Problème des ménages.*) "In how many ways can $n$ male-female couples sit at a circular table, with men and women alternating, and with no couples adjacent?"
- **a)** Suppose the women have already been seated, and let the vacant seats be $(S_0, S_1, \dots, S_{n-1})$. Let $M_j$ be the spouse of the woman between seats $S_j$ and $S_{(j+1)\bmod n}$. Formulate the ménage problem as an exact cover problem with items $S_j$ and $M_j$.
- **b)** Apply Algorithm X to find the solutions for $n \le 10$. Approximately how many mems are needed per solution, with and without the MRV heuristic?

**15.** *[20]* The options in (16) give us every solution to the Langford pair problem twice, because the left-right reversal of any solution is also a solution. Show that, if a few of those options are removed, we'll get only half as many solutions; the others will be the reversals of the solutions found.

**16.** *[16]* What are the solutions to the four queens problem, as formulated in (23) and (24)? What branches are taken at the top four levels of Algorithm X's search tree?

**17.** *[16]* Repeat exercise 16, but consider $a_j$ and $b_j$ to be secondary items and omit the slack options (24). Consider the primary items in order $r_3, c_3, r_2, c_2, r_4, c_4, r_1, c_1$.

<!-- [Vol. 4B | Book Page 126 | PDF Page 146] -->
<a id="page-126"></a>

**18.** *[10]* What are the solutions to (6) if items $e$, $f$, and $g$ are *secondary*?

▶ **19.** *[21]* Modify Algorithm X so that it doesn't require the presence of any primary items in the options. A valid solution should not contain any purely secondary options; but it must intersect every such option. (For example, if only items $a$ and $b$ of (6) were primary, the only valid solution would be to choose options '$a\ d\ g$' and '$b\ c\ f$'.)

▶ **20.** *[25]* Generalize (26) to a pairwise ordering of options $(\alpha_0, \dots, \alpha_{m-1}; \beta_0, \dots, \beta_{m-1})$ that uses at most $\lceil \lg m \rceil$ of the secondary items $y_1$, $\dots$, $y_{m-1}$ in each option. *Hint:* Think of binary notation, and use $y_j$ at most $2^{\rho j}$ times within each of the $\alpha$'s and $\beta$'s.

**21.** *[22]* Extend exercise 20 to $k$-wise ordering of $km$ options $\alpha_j^i$, for $1 \le i \le k$ and $0 \le j < m$. The solutions should be $(\alpha_{j_1}^1, \dots, \alpha_{j_k}^k)$ with $0 \le j_1 \le \dots \le j_k < m$. Again there should be at most $\lceil \lg m \rceil$ secondary items in each option.

▶ **22.** *[28]* Most of the solutions to the $n$ queens problem are unsymmetrical, hence they lead to seven other solutions when rotated and/or reflected. In each of the following cases, use pairwise encoding to reduce the number of solutions by a factor of 8.
- **a)** No queen is in either diagonal, and $n$ is odd.
- **b)** Only one of the two diagonals contains a queen.
- **c)** There are two queens in the two diagonals.

![Exercise 22 queen configurations in diagonals](../../assets/vol4b/ex_7_2_2_1_22.png)

**23.** *[28]* Use pairwise encoding to reduce the number of solutions by *nearly* a factor of 8 in the remaining cases not covered by exercise 22:
- **a)** No queen is in either diagonal, and $n$ is even.
- **b)** A queen is in the center of the board, and $n$ is odd.

**24.** *[20]* With Algorithm X, find all solutions to the $n$ queens problem that are unchanged when they're rotated by (a) $180^\circ$; (b) $90^\circ$.

**25.** *[20]* By setting up an exact cover problem and solving it with Algorithm X, show that the queen graph $Q_8$ (exercise 7.1.4–241) cannot be colored with eight colors.

**26.** *[21]* In how many ways can the queen graph $Q_8$ be colored in a "balanced" fashion, using eight queens of color 0 and seven each of colors 1 to 8?

**27.** *[22]* Introduce secondary items cleverly into the options (16), so that only *planar* solutions to Langford's problem are obtained. (See exercise 7–8.)

**28.** *[M22]* For what integers $c_0$, $t_0$, $c_1$, $t_1$, $\dots$, $c_l$, $t_l$ with $1 \le c_j \le t_j$ does the text's formula (27) for estimated completion ratio give the value (a) $1/2$? (b) $1/3$?

▶ **29.** *[26]* Let $T$ be any tree. Construct the 0–1 matrix of an unsolvable exact cover problem for which $T$ is the backtrack tree traversed by Algorithm X with the MRV heuristic. (A *unique* item should have the minimum $\texttt{LEN}$ value whenever step X3 is encountered.) Illustrate your construction when $T =$ ![Tree T](../../assets/vol4b/ex_7_2_2_1_29_tree.png).

**30.** *[25]* Continuing exercise 29, let $T$ be a tree in which certain leaves have been distinguished from the others and designated as "solutions." Can all such trees arise as backtrack trees in Algorithm X?

**31.** *[M21]* The running time of Algorithm X depends on the order of primary items in the active list, as well as on the order of options in the individual item lists. Explain how to *randomize* the algorithm so that (a) every item list is in random order after step X1; (b) step X3 chooses randomly among items with the minimum $\texttt{LEN}$.

**32.** *[M21]* The solution to an exact cover problem with $M$ options can be regarded as a binary vector $x = x_1 \dots x_M$, with $x_k = [\text{choose option } k]$. The *distance* between two

<!-- [Vol. 4B | Book Page 127 | PDF Page 147] -->
<a id="page-127"></a>

solutions $x$ and $x'$ can then be defined as the Hamming distance $d(x, x') = \nu(x \oplus x')$, the number of places where $x$ and $x'$ differ. The *diversity* of the problem is the minimum distance between two of its solutions. (If there's at most one solution, the diversity is $\infty$.)
- **a)** Is it possible to have diversity 1?
- **b)** Is it possible to have diversity 2?
- **c)** Is it possible to have diversity 3?
- **d)** Prove that the distance between solutions of a *uniform* exact cover problem—that is, a problem having the same number of items in each option—is always even.
- **e)** Most of the exact cover problems that arise in applications are at least *quasi-uniform*, in the sense that they have a nonempty subset of primary items such that the problem is uniform when restricted to only those items. (For example, every polyomino or polycube packing problem is quasi-uniform, because every option specifies exactly one piece name.) Can such problems have odd distances?

**33.** *[M16]* Given an exact cover problem, specified by a 0–1 matrix $A$, construct an exact cover problem $A'$ that has exactly one more solution than $A$ does. [Consequently it is NP-hard to determine whether an exact cover problem with at least one solution has more than one solution.] Assume that $A$ contains no all-zero rows.

**34.** *[M25]* Given an exact cover problem $A$ as in exercise 33, construct an exact cover problem $A'$ such that (i) $A'$ has at most three 1s in every column; (ii) $A'$ and $A$ have exactly the same number of solutions.

**35.** *[M21]* Continuing exercise 34, construct $A'$ having *exactly* three 1s per column.

▶ **36.** *[25]* Let $i_k = \texttt{TOP}(x_k)$ be the item on which branching occurs at level $k$ in Algorithm X. Modify that algorithm so that it finds the solution for which $i_0 x_0 i_1 x_1 i_2 x_2 \dots$ is *smallest* in lexicographic order. (It's easy to do this by simply setting $i \leftarrow \texttt{RLINK}(0)$ in step X3. But there's a much faster way, by using the MRV heuristic most of the time.)

What is the lexicographically first solution to the 32 queens problem?

**37.** *[M46]* (N. J. A. Sloane, 2016.) Let $\langle q_n \rangle$ be the lexicographically smallest solution to the $\infty$ queens problem. (This sequence begins
$$1, 3, 5, 2, 4, 9, 11, 13, 15, 6, 8, 19, 7, 22, 10, 25, 27, 29, 31, 12, 14, 35, 37, 39, 41, 16, 18, 45, \dots,$$
and it clearly has strange regularities and irregularities.)
- **a)** Prove that every positive integer occurs in the sequence.
- **b)** Prove that $q_n$ is either $n\phi + O(1)$ or $n/\phi + O(1)$.

▶ **38.** *[M25]* Devise an efficient way to compute the sequence $\langle q_n \rangle$ of exercise 37.

▶ **39.** *[M21]* Experiment with exact cover problems that are defined by $m$ *random* options on $n$ items. (Each option is generated independently, with repetitions permitted.)
- **a)** Use a fixed probability $p$ that item $i$ is included in any given option.
- **b)** Let every option be a random sample of $r$ distinct items.

▶ **40.** *[21]* If we merely want to count the number of solutions to an exact cover problem, without actually constructing them, a completely different approach based on bitwise manipulation instead of list processing is sometimes useful.

The following naïve algorithm illustrates the idea: We're given an $m \times n$ matrix of 0s and 1s, represented as $n$-bit vectors $r_1$, $\dots$, $r_m$. The algorithm works with a (potentially huge) database of pairs $(s_j, c_j)$, where $s_j$ is an $n$-bit number representing a set of items, and $c_j$ is a positive integer representing the number of ways to cover that set exactly. Let $p$ be the $n$-bit mask that represents the primary items.

<!-- [Vol. 4B | Book Page 128 | PDF Page 148] -->
<a id="page-128"></a>

- **N1.** [Initialize.] Set $N \leftarrow 1$, $s_1 \leftarrow 0$, $c_1 \leftarrow 1$, $k \leftarrow 1$.
- **N2.** [Done?] If $k > m$, terminate; the answer is $\sum_{j=1}^N c_j [s_j \mathbin{\&} p = p]$.
- **N3.** [Append $r_k$ where possible.] Set $t \leftarrow r_k$. For $N \ge j \ge 1$, if $s_j \mathbin{\&} t = 0$, insert $(s_j + t, c_j)$ into the database (see below).
- **N4.** [Loop on $k$.] Set $k \leftarrow k + 1$ and return to N2. $\blacksquare$

To insert $(s, c)$ there are two cases: If $s = s_i$ for some $(s_i, c_i)$ already present, we simply set $c_i \leftarrow c_i + c$. Otherwise we set $N \leftarrow N + 1$, $s_N \leftarrow s$, $c_N \leftarrow c$.

Show that this algorithm can be significantly improved by using the following trick: Set $u_k \leftarrow r_k \mathbin{\&} \bar{f}_k$, where $f_k = r_{k+1} \mathbin{|} \dots \mathbin{|} r_m$ is the bitwise OR of all future rows. If $u_k \ne 0$, we can remove any entry from the database for which $s_j$ does not contain $u_k \mathbin{\&} p$. We can also exploit the nonprimary items of $u_k$ to compress the database further.

**41.** *[25]* Implement the improved algorithm of the previous exercise, and compare its running time to that of Algorithm X when applied to the $n$ queens problem.

**42.** *[M21]* Explain how the method of exercise 40 could be extended to give representations of all solutions, instead of simply counting them.

**43.** *[M20]* Give formulas for the entries $a_{ij}$, $b_{ij}$, $c_{ij}$ of the sudoku squares in (28).

**44.** *[M04]* Could the clues of a sudoku puzzle be the first 33 digits of $\pi$? (See (29a).)

**45.** *[14]* List the sequence of naked single moves by which Algorithm X cruises to the solution of (29a). (If several such $p_{ij}$ are possible, choose the smallest $ij$ at each step.)

**46.** *[19]* List all of the *hidden* single sudoku moves that are present in chart (31).

**47.** *[19]* What hidden singles are present in (32), after '$\texttt{3}$' is placed in cell $(2, 3)$?

▶ **48.** *[24]* Chart (33) essentially plots rows versus columns. Show that the same data could be plotted as either (a) rows versus values; or (b) values versus columns.

▶ **49.** *[24]* Any solution to an exact cover problem will also solve the "relaxed" subproblems that are obtained by removing some of the items. For example, we might relax a sudoku problem (30) by removing all items $c_{jk}$ and $b_{xk}$, as well as $r_{ik}$ with $i \ne i_0$. Then we're left with a subproblem in which every option contains just two items, '$p_{i_0 j}\ r_{i_0 k}$', for certain pairs $(j, k)$. In other words, we're left with a 2D matching problem.

Consider the bipartite graph with $u_j \text{ --- } v_k$ whenever a sudoku option contains '$p_{i_0 j}\ r_{i_0 k}$'. For example, the graph for $i_0 = 4$ in (33) is illustrated below. A perfect matching of this graph must take $u_3$ and $u_8$ to either $v_7$ or $v_1$, hence the edges from other $u$'s to those $v$'s can be deleted; that's called a "naked pair" in row $i_0$. Dually, $v_5$ and $v_8$ must be matched to either $u_2$ or $u_7$, hence the edges from other $v$'s to those $u$'s can be deleted; that's called a "hidden pair" in row $i_0$.

![Exercise 49 bipartite graph for naked and hidden pairs](../../assets/vol4b/ex_7_2_2_1_49.png)

In general, $q$ of the $u$'s form a *naked $q$-tuple* if their neighbors include only $q$ of the $v$'s; and $q$ of the $v$'s form a *hidden $q$-tuple* if their neighbors include only $q$ of the $u$'s.
- **a)** These definitions have been given for rows. Show that naked and hidden $q$-tuples can be defined analogously for (i) columns, (ii) boxes.
- **b)** Prove that if the bipartite graph has $r$ vertices in each part, it has a hidden $q$-tuple if and only if it has a naked $(r - q)$-tuple.
- **c)** Find all the naked and hidden $q$-tuples of (33). What options do they rule out?
- **d)** Consider deleting items $p_{ij}$ and $b_{xk}$, as well as all $r_{ik}$ and $c_{jk}$ for $k \ne k_0$. Does this lead to further reductions of (33)?

**50.** *[20]* How many uniquely solvable 17-clue puzzles contain the 16 clues of (29c)?

<!-- [Vol. 4B | Book Page 129 | PDF Page 149] -->
<a id="page-129"></a>

**51.** *[22]* In how many ways can (29c) be completed so that every row, every column, and every box contains a permutation of the multiset $\{1, 2, 3, 4, 5, 6, 7, 7, 9\}$?

**52.** *[40]* Try to find a sudoku puzzle that's as difficult as possible for Algorithm X.

**53.** *[M26]* Beginners to sudoku might want to cut their teeth on a miniature variant called *shidoku*, which features $4 \times 4$ squares divided into four $2 \times 2$ boxes.
- **a)** Prove that every uniquely solvable shidoku problem has at least four clues.
- **b)** Two shidoku problems are equivalent if we can get from one to the other by permuting rows and columns in such a way that boxes are preserved, and/or by $90^\circ$ rotation, and/or by permuting the numbers. Show that exactly 13 essentially different 4-clue shidoku problems have a unique solution.

▶ **54.** *[35]* (*Minimal clues.*) Puzzle (29a) contains more clues than necessary to make the sudoku solution unique. (For example, the final '$\texttt{95}$' could be omitted.) Find all subsets $X$ of those 32 clues for which (i) the solution is unique, given $X$; yet also (ii) for every $x \in X$, the solution is *not* unique, given $X \setminus x$.

**55.** *[34]* (G. McGuire.) Prove that at least 18 clues are necessary, in any sudoku puzzle whose unique answer is (28a). Also find 18 clues that suffice. *Hint:* At least two of the nine appearances of $\{1, 4, 7\}$ in the top three rows must be among the clues.

Similarly, find a smallest-possible set of clues whose unique answer is (28b).

**56.** *[47]* What is the largest number of clues in a minimal sudoku puzzle?

**57.** *[22]* Every sudoku solution has at most 27 horizontal trios and 27 vertical trios, namely the 3-digit sets that appear within a single row or column of a box. For example, (28a) has nine horizontal trios $\{1, 2, 3\}$, $\{2, 3, 4\}$, $\dots$, $\{9, 1, 2\}$ and three vertical trios $\{1, 4, 7\}$, $\{2, 5, 8\}$, $\{3, 6, 9\}$; (28b) has just three of each. The solution to (29a) has 26 horizontal trios and 23 vertical trios; $\{3, 6, 8\}$ occurs once horizontally, twice vertically.

Let $T$ be the 27 trios $\{\{\texttt{A}, \texttt{B}, \texttt{C}\} \mid \texttt{A} \in \{1, 2, 3\}, \texttt{B} \in \{4, 5, 6\}, \texttt{C} \in \{7, 8, 9\}\}$. Find all sudoku solutions whose horizontal trios and vertical trios are both equal to $T$.

▶ **58.** *[22]* (A. Thoen and A. van de Wetering, 2019.) Find all sudoku solutions for which the 1s, 2s, $\dots$, 7s also solve the nine queens problem.

**59.** *[20]* Solve the jigsaw sudokus in (34). How large is Algorithm X's search tree?

**60.** *[20]* (*The Puzzlium Sudoku ABC.*) Complete these hexomino-shaped boxes:

![Exercise 60 hexomino-shaped boxes](../../assets/vol4b/ex_7_2_2_1_60.png)

**61.** *[21]* Turn Behrens's $5 \times 5$ gerechte design (35a) into a jigsaw sudoku puzzle, by erasing all but five of its 25 entries.

▶ **62.** *[34]* For $n \le 7$, generate all of the ways in which an $n \times n$ square can be packed with $n$ nonstraight $n$-ominoes. (These are the possible arrangements of boxes in a square jigsaw sudoku.) How many of them are symmetric? *Hint:* See exercise 7.2.2–76.

**63.** *[29]* In how many different ways can Behrens's $9 \times 9$ array (35c) be regarded as a gerechte latin square? (In other words, how many decompositions of that square into nine boxes of size 9 have a complete "rainbow" $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ in each box? None of the boxes should simply be an entire row or an entire column.)

<!-- [Vol. 4B | Book Page 130 | PDF Page 150] -->
<a id="page-130"></a>

**64.** *[23]* (*Clueless jigsaw sudoku.*) A jigsaw sudoku puzzle can be called "clueless" if its solution is uniquely determined by the entries in a single row or column, because such clues merely assign names to the $n$ individual symbols that appear. For example, the first such puzzle to be published, discovered in 2000 by Oriel Maxime, is shown here.
- **a)** Find all clueless sudoku jigsaw puzzles of order $n \le 6$.
- **b)** Prove that such puzzles exist of all orders $n \ge 4$.

![Exercise 64 clueless jigsaw sudoku](../../assets/vol4b/ex_7_2_2_1_64.png)

**65.** *[24]* Find the unique solutions to the following examples of jigsaw sudoku:

![Exercise 65 jigsaw sudoku examples](../../assets/vol4b/ex_7_2_2_1_65.png)

▶ **66.** *[30]* Arrange the following sets of nine cards in a $3 \times 3$ array so that they define a sudoku problem with a unique solution. (Don't rotate them.)

![Exercise 66 nine cards in a 3x3 array](../../assets/vol4b/ex_7_2_2_1_66.png)

▶ **67.** *[22]* *Hypersudoku* extends normal sudoku by adding four more (shaded) boxes in which a complete "rainbow" $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ is required to appear:

![Exercise 67 hypersudoku puzzles](../../assets/vol4b/ex_7_2_2_1_67.png)

(Such puzzles, introduced by P. Ritmeester in 2005, are featured by many newspapers.)
- **a)** Show that a hypersudoku solution actually has 18 rainbow boxes, not only 13.
- **b)** Use that observation to solve hypersudoku puzzles efficiently by extending (30).
- **c)** How much does that observation help when solving (i) and (ii)?
- **d)** True or false: A hypersudoku solution remains a hypersudoku solution if the four $4 \times 4$ blocks that touch its four corners are simultaneously rotated $180^\circ$, while also flipping the middle half-rows and middle half-columns (keeping the center fixed).

**68.** *[28]* A polyomino is called *convex* if it contains all of the cells between any two of its cells that lie in the same row or the same column. (This happens if and only if it has the same perimeter as its minimum bounding box does, because each row and column contribute 2.) For example, all of the pentominoes (36) are convex, except for 'U'.
- **a)** Generate all ways to pack $n$ convex $n$-ominoes into an $n \times n$ box, for $n \le 7$.
- **b)** In how many ways can nine convex nonominoes be packed into a $9 \times 9$ box, when each of them is small enough to fit into a $4 \times 4$? (Consider also the symmetries.)

<!-- [Vol. 4B | Book Page 131 | PDF Page 151] -->
<a id="page-131"></a>

▶ **69.** *[30]* Diagram (i) below shows the 81 communities of Bitland, and their nine electoral districts. The voters in each community are either Big-Endian ($\texttt{B}$) or Little-Endian ($\texttt{L}$). Each district has a representative in Bitland's parliament, based on a majority vote.

Notice that there are five $\texttt{L}$s and four $\texttt{B}$s in every district, hence the parliament is 100% Little-Endian. Everybody agrees that this is unfair. So you have been hired as a computer consultant, to engineer the redistricting.

A rich bigwig secretly offers to pay you a truckload of money if you get the best possible deal for his side. You could gerrymander the districts as in diagram (ii), thereby obtaining seven Big-Endian seats. But that would be too blatantly biased.

![Exercise 69 Bitland electoral districts](../../assets/vol4b/ex_7_2_2_1_69.png)

Show that seven wins for $\texttt{B}$ are actually obtainable with nine districts that do respect the local neighborhoods of Bitland quite decently, because each of them is a convex nonomino that fits in a $4 \times 4$ square (see exercise 68).

**70.** *[21]* *Dominosa* is a solitaire game in which you "shuffle" the 28 pieces $[0|0]$, $[0|1]$, $\dots$, $[6|6]$ of double-six dominoes and place them at random into a $7 \times 8$ frame. Then you write down the number of spots in each cell, put the dominoes away, and try to reconstruct their positions based only on that $7 \times 8$ array of numbers. For example,

![Exercise 70 Dominosa placement](../../assets/vol4b/ex_7_2_2_1_70_dominoes.png)

$$\text{yields the array}\qquad \begin{pmatrix}
0 & 6 & 5 & 2 & 1 & 4 & 1 & 2 \\
1 & 4 & 5 & 3 & 5 & 3 & 3 & 6 \\
1 & 1 & 5 & 6 & 0 & 0 & 4 & 4 \\
4 & 4 & 5 & 6 & 2 & 2 & 2 & 3 \\
0 & 0 & 5 & 6 & 1 & 3 & 3 & 6 \\
6 & 6 & 2 & 0 & 3 & 2 & 5 & 1 \\
1 & 5 & 0 & 4 & 4 & 0 & 3 & 2
\end{pmatrix}.$$

- **a)** Show that *another* placement of dominoes also yields the same matrix of numbers.
- **b)** What domino placement yields the array
$$\begin{pmatrix}
3 & 3 & 6 & 5 & 1 & 5 & 1 & 5 \\
6 & 5 & 6 & 1 & 2 & 3 & 2 & 4 \\
2 & 4 & 3 & 3 & 3 & 6 & 2 & 0 \\
4 & 1 & 6 & 1 & 4 & 4 & 6 & 0 \\
3 & 0 & 3 & 0 & 1 & 1 & 4 & 4 \\
2 & 6 & 2 & 5 & 0 & 5 & 0 & 0 \\
2 & 5 & 0 & 5 & 4 & 2 & 1 & 6
\end{pmatrix}\text{?}$$

▶ **71.** *[20]* Show that Dominosa reconstruction is a special case of 3DM (3D matching).

**72.** *[M22]* Generate random instances of Dominosa, and estimate the probability of obtaining a $7 \times 8$ matrix with a unique solution. Use two models of randomness: (i) Each matrix whose elements are permutations of the multiset $\{8 \times 0, 8 \times 1, \dots, 8 \times 6\}$ is equally likely; (ii) each matrix obtained from a random shuffle of the dominoes is equally likely.

**73.** *[46]* What's the maximum number of solutions to an instance of Dominosa?

<!-- [Vol. 4B | Book Page 132 | PDF Page 152] -->
<a id="page-132"></a>

**74.** *[22]* (M. Keller, 1987.) Is there a uniquely solvable Dominosa array for which every domino matches two adjacent cells of the array in either three or four places?

▶ **75.** *[M24]* A *grope* is a set $G$ together with a binary operation $\circ$, in which the identity $x \circ (y \circ x) = y$ is satisfied for all $x \in G$ and $y \in G$.
- **a)** Prove that the identity $(x \circ y) \circ x = y$ also holds, in every grope.
- **b)** Which of the following "multiplication tables" define a grope on $\{0, 1, 2, 3\}$?
$$\begin{matrix} 0123 \\ 1032 \\ 2301 \\ 3210 \end{matrix};\qquad \begin{matrix} 0321 \\ 3210 \\ 2103 \\ 1032 \end{matrix};\qquad \begin{matrix} 0132 \\ 1023 \\ 3210 \\ 2301 \end{matrix};\qquad \begin{matrix} 0231 \\ 3102 \\ 1320 \\ 2013 \end{matrix};\qquad \begin{matrix} 0312 \\ 2130 \\ 3021 \\ 1203 \end{matrix}.$$
  (In the first example, $x \circ y = x \oplus y$; in the second, $x \circ y = (-x - y) \bmod 4$. The last two have $x \circ y = x \oplus f(x \oplus y)$ for certain functions $f$.)
- **c)** For all $n$, construct a grope whose elements are $\{0, 1, \dots, n - 1\}$.
- **d)** Consider the exact cover problem that has $n^2$ items $xy$ for $0 \le x, y < n$ and the following $n + (n^3 - n)/3$ options:
  - **i)** '$xx$', for $0 \le x < n$;
  - **ii)** '$xx\ xy\ yx$', for $0 \le x < y < n$;
  - **iii)** '$xy\ yz\ zx$', for $0 \le x < y, z < n$.
  
  Show that its solutions are in one-to-one correspondence with the multiplication tables of gropes on the elements $\{0, 1, \dots, n - 1\}$.
- **e)** Element $x$ of a grope is *idempotent* if $x \circ x = x$. If $k$ elements are idempotent and $n - k$ are not, prove that $k \equiv n^2$ (modulo 3).

**76.** *[21]* Modify the exact cover problem of exercise 75(d) in order to find the multiplication tables of (a) all idempotent gropes—gropes such that $x \circ x = x$ for all $x$; (b) all commutative gropes—gropes such that $x \circ y = y \circ x$ for all $x$ and $y$; (c) all gropes with the identity element 0—gropes such that $x \circ 0 = 0 \circ x = x$ for all $x$.

**77.** *[M21]* Given graphs $G$ and $H$, each with $n$ vertices, use Algorithm X to decide whether or not $G$ is isomorphic to a subgraph of $H$. (In such a case we say that $G$ is *embedded* in $H$.)

**78.** *[16]* Show that it's quite easy to pack the 27 mathematicians' names of Fig. 71 into a $12 \times 15$ array, with all names reading correctly from left to right. (Of course that would be a *terrible* word search puzzle.)

**79.** *[M20]* How many options are in (48), when they are completely listed?

**80.** *[19]* Play through Algorithm C by hand, using exercise 9 in step C3 and the input in Table 2, until first reaching a solution. What are the contents of memory then?

**81.** *[21]* True or false: An exact cover problem that has no color assignments has exactly the same running time on Algorithms X and C.

**82.** *[21]* True or false: It's possible to save memory references in Algorithms X and C by not updating the $\texttt{LEN}$ fields in the hide/unhide operations when $x > N_1$.

▶ **83.** *[20]* Algorithm C can be extended in the following curious way: Let $p$ be the primary item that is covered first, and suppose that there are $k$ ways to cover it. Suppose further that the $j$th option for $p$ ends with a secondary item $s_j$, where $\{s_1, \dots, s_k\}$ are distinct. Modify the algorithm so that, whenever a solution contains the $j$th option for $p$, it leaves items $\{s_1, \dots, s_{j-1}\}$ uncovered. (In other words, the modified algorithm will emulate the behavior of the unmodified algorithm on a much larger instance, in which the $j$th option for $p$ contains all of $s_1$, $s_2$, $\dots$, $s_j$.)

<!-- [Vol. 4B | Book Page 133 | PDF Page 153] -->
<a id="page-133"></a>

▶ **84.** *[25]* Number the options of an XCC problem from $1$ to $M$. A *minimax solution* is one whose maximum option number is as small as possible. Explain how to modify Algorithm C so that it determines all of the minimax solutions (omitting any that are known to be worse than a solution already found).

**85.** *[22]* Sharpen the algorithm of exercise 84 so that it produces *exactly one* minimax solution—unless, of course, there are no solutions at all.

▶ **86.** *[M25]* Modify Algorithm C so that, instead of finding all solutions to a given XCC problem, it gives a *Monte Carlo estimate* of the number of solutions and the time needed to find them, using Theorem 7.2.2E. (Thus the modified algorithm is to Algorithm C as Algorithm 7.2.2E is to Algorithm 7.2.2B.)

**87.** *[20]* A *double word square* is an $n \times n$ array whose rows and columns contain $2n$ different words. Encode this problem as an XCC problem. Can you save a factor of 2 by not generating the transpose of previous solutions? Does Algorithm C compete with the algorithm of exercise 7.2.2–28 (which was designed explicitly to handle such problems)?

**88.** *[21]* Instead of finding *all* of the double word squares, we usually are more interested in finding the *best* one, in the sense of using only words that are quite common. For example, it turns out that a double word square can be made from the words of $\texttt{WORDS}(1720)$ but not from those of $\texttt{WORDS}(1719)$. Show that it's rather easy to find the smallest $W$ such that $\texttt{WORDS}(W)$ supports a double word square, via dancing links.

**89.** *[24]* What are the best double word squares of sizes $2 \times 2$, $3 \times 3$, $\dots$, $7 \times 7$, in the sense of exercise 88, with respect to *The Official* $\text{SCRABBLE}^{\circledR}$ *Players Dictionary*? [Exercise 7.2.2–32 considered the analogous problem for *symmetric* word squares.]

▶ **90.** *[22]* A *word stair* of period $p$ is a cyclic arrangement of words, offset stepwise, that contains $2p$ distinct words across and down. They exist in two varieties, left and right:
```text
                  . . .                 . . .
                S T A I R             S T A I R
              S H A R P                 S L O O P
            S T E M S                     S T O O D
          S C R A P                         S T E E R
        S T A I R                             S T A I R
      S H A R P                                 S L O O P
    S T E M S                 p = 4               S T O O D
  S C R A P                                         S T E E R
S T A I R                                             S T A I R
  . . .                                                 . . .
```
What are the best five-letter word stairs, in the sense of exercise 88, for $1 \le p \le 10$? *Hint:* You can save a factor of $2p$ by assuming that the first word is the most common.

**91.** *[40]* For given $W$, find the largest $p$ such that $\texttt{WORDS}(W)$ supports a word stair of period $p$. (There are two questions for each $W$, examining stairs to the $\{\text{left}, \text{right}\}$.)

**92.** *[24]* Some $p$-word cycles define *two-way* word stairs that have $3p$ distinct words:
```text
                  . . .                 . . .
                R A P I D             R A P I D
              R A T E D                 R A T E D
            L A C E S                     L A C E S
          R O B E S                         R O B E S
        R A P I D                             R A P I D
      R A T E D                                 R A T E D
    L A C E S                 p = 4               L A C E S
  R O B E S                                         R O B E S
R A P I D                                             R A P I D
  . . .                                                 . . .
```
What are the best five-letter examples of this variety, for $1 \le p \le 10$?

<!-- [Vol. 4B | Book Page 134 | PDF Page 154] -->
<a id="page-134"></a>

**93.** *[22]* Another periodic arrangement of $3p$ words, perhaps even nicer than that of exercise 92 and illustrated here for $p = 3$, lets us read them *diagonally* up or down, as well as across. What are the best five-letter examples of *this* variety, for $1 \le p \le 10$? (Notice that there is $2p$-way symmetry.)

![Exercise 93 diagonal word arrangement](../../assets/vol4b/ex_7_2_2_1_93.png)

**94.** *[20]* (É. Lucas.) Find a binary cycle $(x_0 x_1 \dots x_{15})$ for which the 16 quadruples $x_k x_{(k+1)\bmod 16} x_{(k+3)\bmod 16} x_{(k+4)\bmod 16}$ for $0 \le k < 16$ are distinct.

▶ **95.** *[20]* Given $0 \le p < q \le n$, explain how to use color controls and Algorithm C to find all cycles $(x_0 x_1 \dots x_{m-1})$ of 0s and 1s, where $m = \sum_{k=p}^q \binom{n}{k}$, with the property that the $m$ binary vectors $\{x_0 x_1 \dots x_{n-1}, x_1 x_2 \dots x_n, \dots, x_{m-1} x_0 \dots x_{n-2}\}$ are distinct and have weight between $p$ and $q$. (In other words, all $n$-bit binary vectors $y = y_1 \dots y_n$ with $p \le \nu y \le q$ occur exactly once in the cycle. We studied the special case of *de Bruijn cycles*, for which $p = 0$ and $q = n$, in Section 7.2.1.1.)

For example, when $n = 7$, $p = 0$, and $q = 3$, the cycle
$$(0000000100000110000101000101100010010101001001100100011010000111)$$
exhibits all binary 7-tuples with a majority of 0s. When $n = 7$, $p = 3$, $q = 4$, the cycle
$$(0000111000101100011010010101011010100110011011001011100100111010001111)$$
shows all 7-tuples obtainable by removing the first bit of an 8-tuple with four 0s, four 1s.

Exactly how many cycles exist, when $(n, p, q) = (7, 0, 3)$ or $(7, 3, 4)$? How long does it take for Algorithm C to find them?

**96.** *[M20]* Find an $8 \times 8$ binary torus whose sixty-four $2 \times 3$ subrectangles are distinct.

**97.** *[M21]* Find all $9 \times 9$ ternary ourotoruses $D = (d_{i,j})$ that are symmetrical, in the sense that $d_{(i+3)\bmod 9, (j+3)\bmod 9} = (d_{i,j} + 1) \bmod 3$. (See exercise 7.2.1.1–109.)

**98.** *[25]* Prove that the exact cover problem with color controls is NP-complete, even if every option consists of only two items.

**99.** *[20]* True or false: Every XCC problem can be reformulated as an *ordinary* exact cover problem with the same solutions and the same number of options.

▶ **100.** *[20]* The general *constraint satisfaction problem* (CSP) is the task of finding all $n$-tuples $x_1 \dots x_n$ that satisfy a given system of constraints $C_1$, $\dots$, $C_m$, where each constraint is defined by a relation on a nonempty subset of the variables $\{x_1, \dots, x_n\}$.

For example, a unary constraint is a relation of the form $x_k \in D_k$; a binary constraint is a relation of the form $(x_j, x_k) \in D_{jk}$; a ternary constraint is a relation of the form $(x_i, x_j, x_k) \in D_{ijk}$; and so on.
- **a)** Find all $x_1 x_2 x_3 x_4 x_5$ for which $0 \le x_1 \le x_2 \le x_3 \le x_4 \le x_5 \le 2$ and $x_1 + x_3 + x_5 = 3$.
- **b)** Formulate the problem of part (a) as an XCC problem.
- **c)** Explain how to formulate *any* CSP as an XCC problem.

▶ **101.** *[25]* (*The zebra puzzle.*) Formulate the following query as an XCC problem: "Five people, from five different countries, have five different occupations, own five different pets, drink five different beverages, and live in a row of five differently colored houses.
- The Englishman lives in a red house.
- The yellow house hosts a diplomat.
- The Norwegian's house is the leftmost.
- The milk drinker lives in the middle house.
- The painter comes from Japan.
- The coffee-lover's house is green.
- The dog's owner is from Spain.
- The violinist drinks orange juice.

<!-- [Vol. 4B | Book Page 135 | PDF Page 155] -->
<a id="page-135"></a>

- The white house is just left of the green one.
- The Norwegian lives next to the blue house.
- The horse lives next to the diplomat.
- The Ukrainian drinks tea.
- The sculptor breeds snails.
- The nurse lives next to the fox.

Who trains the zebra, and who prefers to drink just plain water?"

▶ **102.** *[25]* Explain how to find all solutions to a *Japanese arrow puzzle* with Algorithm C. (See exercise 7.2.2–68.)

▶ **103.** *[M28]* Musical pitches in the Western system of "equal temperament" are the notes whose frequency is $440 \cdot 2^{n/12}$ cycles per second, for some integer $n$. The *pitch class* of such a note is $n \bmod 12$, and seven of the twelve possible pitch classes are conventionally designated by letters:
$$0 = \text{A},\quad 2 = \text{B},\quad 3 = \text{C},\quad 5 = \text{D},\quad 7 = \text{E},\quad 8 = \text{F},\quad 10 = \text{G}.$$
The other classes are named by appending sharp ($\sharp$) or flat ($\flat$) signs, to go up or down by 1; thus $1 = \text{A}\sharp = \text{B}\flat$, $4 = \text{C}\sharp = \text{D}\flat$, $\dots$, $11 = \text{G}\sharp = \text{A}\flat$.

Arnold Schoenberg popularized a composition technique that he called a twelve-tone row, which is simply a permutation of the twelve pitch classes. For example, his student Alban Berg featured the motif

![Exercise 103 Alban Berg Lyric Suite motif](../../assets/vol4b/ex_7_2_2_1_103.png)

which is the twelve-tone row $8\ 7\ 3\ 0\ 10\ 5\ 11\ 4\ 6\ 9\ 1\ 2$, in the first movement of his Lyric Suite (1926), and in another composition he had written in 1925.

In general we can say that an $n$-tone row $x = x_0 x_1 \dots x_{n-1}$ is a permutation of $\{0, 1, \dots, n - 1\}$. Two $n$-tone rows $x$ and $x'$ are considered to be *equivalent* if they differ only by a transposition—that is, if $x_k' = (x_k + d) \bmod n$ for some $d$ and for $0 \le k < n$. Thus, the number of inequivalent $n$-tone rows is exactly $(n - 1)!$.
- **a)** Berg's 12-tone row above has the additional property that the intervals between adjacent notes, $(x_k - x_{k-1}) \bmod n$, are $\{1, \dots, n - 1\}$. Prove that an $n$-tone row can have this all-interval property only if $n$ is even and $x_{n-1} = (x_0 + n/2) \bmod n$.
- **b)** Use Algorithm C to find $n$-tone rows with the all-interval property. How many inequivalent solutions arise, when $2 \le n \le 12$?
- **c)** Any all-interval $n$-tone row leads easily to several others. For example, if $x = x_0 x_1 \dots x_{n-1}$ is a solution, so is its reversal $x^R = x_{n-1} \dots x_1 x_0$; and so is $cx = (cx_0 \bmod n)(cx_1 \bmod n) \dots (cx_{n-1} \bmod n)$ whenever $c \perp n$. Prove that the cyclic shift $x^Q = x_k \dots x_{n-1} x_0 \dots x_{k-1}$ is also a solution, when $x_k - x_{k-1} = \pm n/2$.
- **d)** True or false: In part (c) we always have $x^{RQ} = x^{QR}$.
- **e)** The 12-tone row of Alban Berg shown above is symmetrical, because it is equivalent to $x^R$. Other kinds of symmetry are also possible; for example, the row $x = 0\ 1\ 3\ 7\ 2\ 5\ 11\ 10\ 8\ 4\ 9\ 6$ is equivalent to $-x^Q$. How many symmetrical all-interval $n$-tone rows exist, for $n \le 12$?

**104.** *[M28]* Assume that $n + 1 = p$ is prime. Given an $n$-tone row $x = x_0 x_1 \dots x_{n-1}$, define $y_k = x_{(k-1)\bmod p}$ whenever $k$ is not a multiple of $p$, and let $x^{(r)} = y_r y_{2r} \dots y_{nr}$ be the $n$-tone row consisting of "every $r$th element of $x$" (if $x_n$ is blank). For example, when $n = 12$, every 5th element of $x$ is the sequence $x^{(5)} = x_4 x_9 x_1 x_6 x_{11} x_3 x_8 x_0 x_5 x_{10} x_2 x_7$.

An $n$-tone row is called *perfect* if it is equivalent to $x^{(r)}$ for $1 \le r \le n$. For example, the amazing 12-tone row $0\ 1\ 4\ 2\ 9\ 5\ 11\ 3\ 8\ 10\ 7\ 6$ is perfect.
- **a)** Prove that a perfect $n$-tone row has the all-interval property.
- **b)** Prove that a perfect $n$-tone row also satisfies $x \equiv x^R$.

<!-- [Vol. 4B | Book Page 136 | PDF Page 156] -->
<a id="page-136"></a>

**105.** *[22]* Using the "word search puzzle" conventions of Figs. 71 and 72, show that the words $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\texttt{FOUR}$, $\texttt{FIVE}$, $\texttt{SIX}$, $\texttt{SEVEN}$, $\texttt{EIGHT}$, $\texttt{NINE}$, $\texttt{TEN}$, $\texttt{ELEVEN}$, and $\texttt{TWELVE}$ can all be packed into a $6 \times 6$ square, leaving one cell untouched.

**106.** *[22]* Also pack *two* copies of $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\texttt{FOUR}$, $\texttt{FIVE}$ into a $5 \times 5$ square.

▶ **107.** *[25]* Pack as many of the following words as possible into a $9 \times 9$ array, simultaneously satisfying the rules of *both* word search *and* sudoku:
$$\begin{array}{llllll}
\texttt{ACRE} & \texttt{COMPARE} & \texttt{CORPORATE} & \texttt{MACRO} & \texttt{MOTET} & \texttt{ROAM} \\
\texttt{ART} & \texttt{COMPUTER} & \texttt{CROP} & \texttt{META} & \texttt{PARAMETER} & \texttt{TAME}
\end{array}$$

▶ **108.** *[32]* The first 44 presidents of the U.S.A. had 38 distinct surnames: $\texttt{ADAMS}$, $\texttt{ARTHUR}$, $\texttt{BUCHANAN}$, $\texttt{BUSH}$, $\texttt{CARTER}$, $\texttt{CLEVELAND}$, $\texttt{CLINTON}$, $\texttt{COOLIDGE}$, $\texttt{EISENHOWER}$, $\texttt{FILLMORE}$, $\texttt{FORD}$, $\texttt{GARFIELD}$, $\texttt{GRANT}$, $\texttt{HARDING}$, $\texttt{HARRISON}$, $\texttt{HAYES}$, $\texttt{HOOVER}$, $\texttt{JACKSON}$, $\texttt{JEFFERSON}$, $\texttt{JOHNSON}$, $\texttt{KENNEDY}$, $\texttt{LINCOLN}$, $\texttt{MADISON}$, $\texttt{MCKINLEY}$, $\texttt{MONROE}$, $\texttt{NIXON}$, $\texttt{OBAMA}$, $\texttt{PIERCE}$, $\texttt{POLK}$, $\texttt{REAGAN}$, $\texttt{ROOSEVELT}$, $\texttt{TAFT}$, $\texttt{TAYLOR}$, $\texttt{TRUMAN}$, $\texttt{TYLER}$, $\texttt{VANBUREN}$, $\texttt{WASHINGTON}$, $\texttt{WILSON}$.
- **a)** What's the smallest square into which all of these names can be packed, using word search conventions, and requiring all words to be *connected* via overlaps?
- **b)** What's the smallest *rectangle*, under the same conditions?

▶ **109.** *[28]* A "wordcross puzzle" is the challenge of packing a given set of words into a rectangle under the following conditions: (i) All words must read either across or down, as in a crossword puzzle. (ii) No letters are adjacent unless they belong to one of the given words. (iii) The words are rookwise connected. (iv) Words overlap only when one is vertical and the other is horizontal. For example, the eleven words $\texttt{ZERO}$, $\texttt{ONE}$, $\dots$, $\texttt{TEN}$ can be placed into an $8 \times 8$ square under constraints (i) and (ii) as shown; but (iii) is violated, because there are three different components.

![Exercise 109 wordcross puzzle](../../assets/vol4b/ex_7_2_2_1_109.png)

Explain how to encode a wordcross puzzle as an XCC problem. Use your encoding to find a correct solution to the problem above. Do those eleven words fit into a *smaller* rectangle, under conditions (i), (ii), and (iii)?

**110.** *[30]* What's the smallest wordcross square that contains the surnames of the first 44 U.S. presidents? (Use the names in exercise 108, but change $\texttt{VANBUREN}$ to $\texttt{VAN BUREN}$.)

**111.** *[21]* Find all $8 \times 8$ crossword puzzle diagrams that contain exactly (a) 12 3-letter words, 12 4-letter words, and 4 5-letter words; (b) 12 5-letter words, 8 2-letter words, and 4 8-letter words. They should have no words of other lengths.

▶ **112.** *[28]* A popular word puzzle in Brazil, called 'Torto' ('bent'), asks solvers to find as many words as possible that can be traced by a noncrossing king path in a given $6 \times 3$ array of letters. For example, each of the words $\texttt{THE}$, $\texttt{MATURE}$, $\texttt{ART}$, $\texttt{OF}$, $\texttt{COMPUTER}$, and $\texttt{PROGRAMMING}$ can be found in the array shown here.
- **a)** Does that array contain other common words of eight or more letters?
- **b)** Create a $6 \times 3$ array that contains $\texttt{TORTO}$, $\texttt{WORDS}$, $\texttt{SOLVER}$, and many other interesting English words of five or more letters. (Let your imagination fly.)
- **c)** Is it possible to pack $\texttt{ONE}$, $\texttt{TWO}$, $\texttt{THREE}$, $\dots$, $\texttt{EIGHT}$, $\texttt{NINE}$, $\texttt{TEN}$ into a Torto array?

![Exercise 112 Torto 6x3 array](../../assets/vol4b/ex_7_2_2_1_112.png)

▶ **113.** *[21]* An 'alphabet block' is a cube whose six faces are marked with letters. Is there a set of five alphabet blocks that are able to spell the 25 words $\texttt{TREES}$, $\texttt{NODES}$, $\texttt{STACK}$, $\texttt{AVAIL}$, $\texttt{FIRST}$, $\texttt{RIGHT}$, $\texttt{ORDER}$, $\texttt{LISTS}$, $\texttt{GIVEN}$, $\texttt{LINKS}$, $\texttt{QUEUE}$, $\texttt{GRAPH}$, $\texttt{TIMES}$, $\texttt{BLOCK}$, $\texttt{VALUE}$, $\texttt{TABLE}$, $\texttt{FIELD}$, $\texttt{EMPTY}$, $\texttt{ABOVE}$, $\texttt{POINT}$, $\texttt{THREE}$, $\texttt{UNTIL}$, $\texttt{HENCE}$, $\texttt{QUITE}$, $\texttt{DEQUE}$? (Each of these words appears more than 50 times in Chapter 2.)

<!-- [Vol. 4B | Book Page 137 | PDF Page 157] -->
<a id="page-137"></a>

**114.** *[M25]* Let $\alpha$ be a permutation of the cells of a $9 \times 9$ array that takes any sudoku solution into another sudoku solution. We say that $\alpha$ is an *automorphism* of the sudoku solution $S = (s_{ij})$ if there's a permutation $\pi$ of $\{1, 2, \dots, 9\}$ such that $s_{(ij)\alpha} = s_{ij}\pi$ for $0 \le i, j < 9$. For example, the permutation that takes $ij$ into $(ij)\alpha = ji$, commonly called *transposition*, is an automorphism of (28b), with respect to the permutation $\pi = (24)(37)(68)$; but it is *not* an automorphism of (28a) or (28c).

Show that Algorithm C can be used to find all sudoku solutions that have a given automorphism $\alpha$, by defining an appropriate XCC problem.

How many sudoku solutions have transposition as an automorphism?

**115.** *[M25]* Continuing exercise 114, how many *hypersudoku* solutions have automorphisms of the following types? (a) transposition; (b) the transformation of exercise 67(d); (c) $90^\circ$ rotation; (d) both (b) and (c).

▶ **116.** *[M25]* Given a graph $G$ on vertices $V$, let $\mu(G)$ be obtained by (i) adding new vertices $V' = \{v' \mid v \in V\}$, with $u' \text{ --- } v$ when $u \text{ --- } v$; and also (ii) adding another vertex $w$, with $w \text{ --- } v'$ for all $v' \in V'$. (If $G$ has $m$ edges and $n$ vertices, $\mu(G)$ has $3m + n$ edges and $2n + 1$ vertices.) The *Mycielski graphs* $M_c$ are defined for all $c \ge 2$ by setting $M_2 = K_2$ and $M_{c+1} = \mu(M_c)$; they have $\frac{7}{18} 3^c - \frac{3}{4} 2^c + \frac{1}{2}$ edges and $\frac{3}{4} 2^c - 1$ vertices:

![Exercise 116 Mycielski graphs M2, M3, M4](../../assets/vol4b/ex_7_2_2_1_116.png)

- **a)** Prove that each $M_c$ is triangle-free (contains no subgraph $K_3$).
- **b)** Prove that the chromatic number $\chi(M_c) = c$.
- **c)** Prove that each $M_c$ is in fact "$\chi$-critical": Removing any edge decreases $\chi$.

▶ **117.** *[24]* (*Graph coloring.*) Suppose we want to find all possible ways to label the vertices of graph $G$ with $d$ colors; adjacent vertices should have different colors.
- **a)** Formulate this as an exact cover problem, with one primary item for each vertex and with $d$ secondary items for each edge.
- **b)** Sometimes $G$'s edges are conveniently specified by giving a family $\{C_1, \dots, C_r\}$ of cliques, where each $C_j$ is a subset of vertices; then $u \text{ --- } v$ if and only if $u \in C_j$ and $v \in C_j$ for some $j$. (For example, the 728 edges of the queen graph $Q_8$ can be specified by just $8 + 8 + 13 + 13 = 42$ cliques—one clique for each row, column, and diagonal.) Modify the construction of (a) so that there are only $rd$ secondary items.
- **c)** In how many ways can $Q_8$ be 9-colored? (Compare method (a) to method (b).)
- **d)** Each solution to the coloring problem that uses $k$ different colors is obtained $d^{\underline{k}} = d(d - 1) \dots (d - k + 1)$ times, because of the symmetry between colors. Modify (a) and (b) so that each essentially different solution is obtained just once, when the symmetry-breaking technique of exercise 122 is used.
- **e)** In how many ways can the Mycielski graph $M_c$ be $c$-colored, for $2 \le c \le 5$?
- **f)** Use Algorithm C to verify that $M_c$ can't be $(c - 1)$-colored, for $2 \le c \le 5$.
- **g)** Try $(c - 1)$-coloring $M_c$ when a random edge is removed, for $2 \le c \le 5$.

**118.** *[21]* (*Hypergraph coloring.*) Color the 64 cells of a chessboard with four colors, so that no three cells of the same color lie in a straight line of any slope.

**119.** *[21]* Show that all solutions to the problem of placing MacMahon's 24 triangles (58) into a hexagon with all-white border can be rotated and reflected so that the all-white triangle has the position that it occupies in (59b). *Hint:* Factorize.

<!-- [Vol. 4B | Book Page 138 | PDF Page 158] -->
<a id="page-138"></a>

**120.** *[M29]* Section 2.3.4.3 discussed Hao Wang's "tetrad tiles," which are squares that have specified colors on each side. Find all ways in which the entire plane can be filled with tiles from the following families of tetrad types, always matching colors at the edges where adjacent tiles meet [see *Scientific American* **231**, 5 (Nov. 1965), 103, 106]:

![Exercise 120 Hao Wang tetrad tiles](../../assets/vol4b/ex_7_2_2_1_120.png)

(The tetrad tiles must *not* be rotated or flipped.) *Hint:* Algorithm C will help.

▶ **121.** *[M29]* Exercise 2.3.4.3–5 discusses 92 types of tetrads that are able to tile the plane, and proves that no such tiling is toroidal (periodic).
- **a)** Show that the tile called $\beta\text{US}$ in that exercise can't be part of any infinite tiling. In fact, it can appear in only $n + 1$ cells of an $m \times n$ array, when $m, n \ge 4$.
- **b)** Show that, for all $k \ge 1$, there's a unique $(2^k - 1) \times (2^k - 1)$ tiling for which the middle tile is $\delta\text{RD}$. (Consequently, by the infinity lemma, there's a unique tiling of the entire plane in which $\delta\text{RD}$ is placed at the origin.)
- **c)** Similarly, show that there are exactly $(2, 3, 3, 57)$ tilings of size $(2^k - 1) \times (2^k - 1)$ whose middle tile is respectively $(\delta\text{RU}, \delta\text{LD}, \delta\text{LU}, \delta\text{SU})$, for all $k \ge 3$.
- **d)** How many tilings of the infinite plane have $(\delta\text{RU}, \delta\text{LD}, \delta\text{LU}, \delta\text{SU})$ at the origin?

▶ **122.** *[28]* Extend Algorithm C so that it finds only $1/d!$ of the solutions, in cases where the input options are totally symmetric with respect to $d$ of the color values, and where every solution contains each of those color values at least once. Assume that those values are $\{v, v + 1, \dots, v + d - 1\}$, and that all other colors have values $< v$. *Hint:* Modify the algorithm so that the first such color it assigns is always $v$, then $v + 1$, etc.

**123.** *[M20]* Apply the algorithm of exercise 122 to the following toy problem with parameters $m$ and $n$: There are $n$ primary items $p_k$ and $n$ secondary items $q_k$, for $1 \le k \le n$; and there are $mn$ options, '$p_k\ q_k\text{:}j$' for $1 \le j \le m$ and $1 \le k \le n$. (The solutions to this problem are the mappings of $\{1, \dots, n\}$ into $\{1, \dots, m\}$, which may also be regarded as the partitions of $\{1, \dots, n\}$ into parts labeled $\{1, \dots, m\}$.) Algorithm C will obviously find $m^n = \left\{\begin{matrix} n \\ 1 \end{matrix}\right\} m^{\underline{1}} + \left\{\begin{matrix} n \\ 2 \end{matrix}\right\} m^{\underline{2}} + \dots + \left\{\begin{matrix} n \\ m \end{matrix}\right\} m^{\underline{m}}$ solutions. But the modified algorithm finds only the "unlabeled" partitions, of which there are $\left\{\begin{matrix} n \\ 1 \end{matrix}\right\} + \left\{\begin{matrix} n \\ 2 \end{matrix}\right\} + \dots + \left\{\begin{matrix} n \\ m \end{matrix}\right\}$.

▶ **124.** *[M22]* Devise a system of coordinates for representing the positions of equilateral triangles in patterns such as (59). Represent also the edges between them.

**125.** *[M20]* When a set of $s$ triangles is magnified by an integer $k$, we obtain $sk^2$ triangles. Describe the coordinates of those triangles, in term of the coordinates of the originals, using the system of exercise 124.

**126.** *[23]* Find all solutions of MacMahon's problem (59), by applying Algorithm C to a suitable set of items and options based on the coordinate system in exercise 124. How much time is saved by using the improved algorithm of exercise 122?

**127.** *[M28]* There are $4^{12}$ ways to prescribe the border colors of a hexagon like those in (59). Which of them can be completed to a color-matched placement of all 24 triangles?

▶ **128.** *[25]* Eleven of MacMahon's triangles (58) involve only the first three colors (not black). Arrange them into a pleasant pattern that tiles the entire plane when replicated.

▶ **129.** *[M34]* The most beautiful patterns that can be made with MacMahon's triangles are those with attractive symmetries, which can be of two kinds: *strong symmetry* (a rotation or reflection that doesn't change the pattern, except for permutation of colors)

<!-- [Vol. 4B | Book Page 139 | PDF Page 159] -->
<a id="page-139"></a>

or *weak symmetry* (a rotation or reflection that preserves the "color patches," the set of boundaries between different colors).

![Exercise 129 strong and weak symmetry](../../assets/vol4b/ex_7_2_2_1_129.png)

Exactly how many essentially different symmetrical patterns are possible, in a hexagon?

**130.** *[21]* Partition MacMahon's triangles (58) into three sets of eight, each of which can be placed on the faces of an octahedron, with matching edge colors.

![Exercise 130 octahedron](../../assets/vol4b/ex_7_2_2_1_130.png)

**131.** *[28]* (P. A. MacMahon, 1921.) Instead of using the colored tiles of (58), which yield (59), we can form hexagons from 24 different triangles in two other ways:

![Exercise 131 jigsaw puzzle and triple three triominoes](../../assets/vol4b/ex_7_2_2_1_131.png)

The left diagram shows a "jigsaw puzzle" whose pieces have four kinds of edges. The right diagram shows "triple three triominoes," which have zero, one, two, or three spots at each edge; adjacent triominoes should have a total of three spots where they meet.
- **a)** In how many ways can that jigsaw puzzle make a hexagon? (All pieces are white.)
- **b)** How many triomino arrangements have that pattern of dots at the edges?

**132.** *[40]* (W. E. Philpott, 1971.) There are $4624 = 68^2$ tiles in a set that's like (58), but it uses 24 different colors instead of 4. Can they be assembled into an equilateral triangle of size 68, with constant color on the boundary and with matching edges inside?

**133.** *[21]* (P. A. MacMahon, 1921.) A set of 24 *square* tiles can be constructed, analogous to the triangular tiles of (58), if we restrict ourselves to just three colors. For example, they can be arranged in a $4 \times 6$ rectangle as shown, with all-white border. In how many ways can this be done?

![Exercise 133 MacMahon 24 square tiles](../../assets/vol4b/ex_7_2_2_1_133.png)

**134.** *[23]* The nonwhite areas of the pattern in exercise 133 form polyominoes (rotated $45^\circ$); in fact, the lighter color has an $\text{S}$ pentomino, while the darker color has both $\text{P}$ and $\text{V}$. How often do each of the twelve pentominoes occur, among all of the solutions?

**135.** *[23]* (H. L. Nelson, 1970.) Show that MacMahon's squares of exercise 133 can be used to wrap around the faces of a $2 \times 2 \times 2$ cube, matching colors wherever adjacent.

▶ **136.** *[HM28]* (J. H. Conway, 1958.) There are twelve ways to label the edges of a pentagon with $\{0, 1, 2, 3, 4\}$, if we don't consider rotations and reflections to be different:

![Exercise 136 twelve labeled pentagons](../../assets/vol4b/ex_7_2_2_1_136.png)

Cover a *dodecahedron* with these tiles, matching edge numbers. (Reflections are OK.)

<!-- [Vol. 4B | Book Page 140 | PDF Page 160] -->
<a id="page-140"></a>

**137.** *[22]* A popular puzzle called Drive Ya Nuts consists of seven "hex nuts" that have been decorated with permutations of the numbers $\{1, 2, 3, 4, 5, 6\}$. The object is to arrange them as shown, with numbers matching at the edges.
- **a)** Show that this puzzle has a unique solution, with that particular set of seven. (Reflections of the nuts are *not* OK!)
- **b)** Can those seven nuts form the same shape, but with the label numbers summing to 7 where they meet ($\{1, 6\}$, $\{2, 5\}$, or $\{3, 4\}$)?
- **c)** Hex nuts can be decorated with $\{1, 2, 3, 4, 5, 6\}$ in $5! = 120$ different ways. If seven of them are chosen at random, what's the approximate probability that they define a puzzle with a unique solution, under matching condition (a)?
- **d)** Find seven hex nuts that have a unique solution under both conditions (a) and (b).

![Exercise 137 Drive Ya Nuts puzzle](../../assets/vol4b/ex_7_2_2_1_137.png)

**138.** *[25]* (*Heads and tails.*) Here's a set of 24 square tiles that MacMahon missed(!):

![Exercise 138 24 square tiles with heads and tails](../../assets/vol4b/ex_7_2_2_1_138a.png)

They each show two "heads" and two "tails" of triangles, in four colors that exhibit all possible permutations, with heads pointing to tails. The tiles can be rotated, but not flipped over. We can match them properly in many ways, such as

![Exercise 138 4x6 and 5x5 arrangements](../../assets/vol4b/ex_7_2_2_1_138b.png)

where the $4 \times 6$ arrangement will tile the plane; the $5 \times 5$ arrangement has a special "joker" tile in the middle, containing all four heads.
- **a)** How many $4 \times 6$ arrangements will tile the plane? (Consider symmetries.)
- **b)** Notice that the half-objects at the top, bottom, left, and right of the $5 \times 5$ arrangement match the heads in the middle. How many such arrangements are possible?
- **c)** Devise a $5 \times 5$ arrangement that will tile the plane, in conjunction with the $5 \times 5$ pattern shown above. *Hint:* Use an "anti-joker" tile, which contains all four tails.

**139.** *[M25]* Excellent human-scale puzzles have been made by choosing nine of the 24 tiles in exercise 138, redrawing them with whimsical illustrations in place of the triangles, and asking for a $3 \times 3$ arrangement in which heads properly match tails.
- **a)** How many of the $\binom{24}{9}$ choices of 9 tiles lead to essentially different puzzles?
- **b)** How many of those puzzles have exactly $k$ solutions, for $k = 0, 1, 2, \dots$?

**140.** *[29]* (C. D. Langford, 1959.) MacMahon colored the *edges* of his tiles, but we can color the *vertices* instead. For example, we can make two parallelograms, or a

<!-- [Vol. 4B | Book Page 141 | PDF Page 161] -->
<a id="page-141"></a>

truncated triangle, by assembling the 24 vertex-colored analogs of (58):

![Exercise 140 Langford vertex-colored tiles](../../assets/vol4b/ex_7_2_2_1_140.png)

Such arrangements are much rarer than those based on edge matching, because edges are common to only two tiles but vertices might involve up to six.
- **a)** In how many essentially distinct ways can those shapes be formed?
- **b)** The first parallelogram is a scaled-up version of the "straight hexiamond", with dimensions doubled. How many of the other eleven scaled-up hexiamond shapes can be assembled from Langford's tiles? (See exercises 125 and 309.)
- **c)** Each of the seven *tetrahexes* also yields an interesting shape that consists of 24 triangles. (See exercise 316.) How do Langford's tiles behave in those shapes?

**141.** *[24]* Combining exercises 133 and 140, we can also adapt MacMahon's 24 tricolored squares to vertex matching instead of edge matching. Noteworthy solutions are

![Exercise 141 vertex-matched tricolored squares](../../assets/vol4b/ex_7_2_2_1_141.png)

- **a)** In how many essentially different ways can those 24 tiles be properly packed into rectangles of these sizes, leaving a hole in the middle of the $5 \times 5$?
- **b)** Discuss tiling the plane with such solutions.

▶ **142.** *[23]* (Zdravko Zivkovic, 2008.) Edge and vertex matching can be combined into a single design if we replace MacMahon's 24 squares by 24 octagons. For example,

![Exercise 142 Zivkovic 24 octagons](../../assets/vol4b/ex_7_2_2_1_142.png)

illustrate $4 \times 6$ arrangements in which there's vertex matching in the (i) left half, (ii) bottom half, or (iii) northwest and southeast quadrants, while edge matching occurs elsewhere. (We get vertex matching when an octagon's center is '$\diamond$', edge matching when it's '$\square$'.) How many $4 \times 6$ arrangements satisfy (i), (ii), and (iii), respectively?

▶ **143.** *[M25]* The graph $\textit{simplex}(n, a, b, c, 0, 0, 0)$ in the Stanford GraphBase is the truncated triangular grid consisting of all vertices $xyz$ such that $x + y + z = n$, $0 \le x \le a$, $0 \le y \le b$, and $0 \le z \le c$. Two vertices are adjacent if their coordinates all differ by at most 1. The boundary edges always define a convex polygon. For example, $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ is illustrated here.
- **a)** What *simplex* graphs correspond to the three shapes in exercise 140?

![Exercise 143 simplex(7,7,5,3,0,0,0)](../../assets/vol4b/ex_7_2_2_1_143.png)

<!-- [Vol. 4B | Book Page 142 | PDF Page 162] -->
<a id="page-142"></a>

- **b)** The examples in (a) have 24 interior triangles, but $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ has 29. Can any other convex polygons be made from 24 triangles, connected edgewise?
- **c)** Design an efficient algorithm that lists all possible convex polygons that can be formed from exactly $N$ triangles, given $N$. *Hint:* Every convex polygon in a triangular grid can be characterized by the six numbers in its boundary path $x_0 x_1 x_2 x_3 x_4 x_5$, which moves $x_k$ steps in direction $(60k)^\circ$ for $k = 0, 1, \dots, 5$. For example, the boundary of $\textit{simplex}(7, 7, 5, 3, 0, 0, 0)$ is $503412$.
- **d)** Can every convex polygon in a triangular grid be described by a *simplex* graph?

**144.** *[24]* The idea of exercise 142 applies also to triangles and hexagons, allowing us to do both vertex and edge matching with yet another set of 24 tiles:

![Exercise 144 vertex and edge matching hexagons](../../assets/vol4b/ex_7_2_2_1_144.png)

Here there's vertex matching in the bottom five tiles of (i), and in the upper left five and bottom five of (ii), with edge matching elsewhere. In how many ways can the big hexagon be made from these 24 little hexagons, under constraints (i) and (ii)?

▶ **145.** *[M20]* Many problems that involve an $l \times m \times n$ cuboid require a good internal representation of its $(l + 1)(m + 1)(n + 1)$ vertices, its $l(m + 1)(n + 1) + (l + 1)m(n + 1) + (l + 1)(m + 1)n$ edges, and its $lm(n + 1) + l(m + 1)n + (l + 1)mn$ faces, in addition to its $lmn$ individual cells. Show that there's a convenient way to do this with integer coordinates $(x, y, z)$ whose ranges are $0 \le x \le 2l$, $0 \le y \le 2m$, $0 \le z \le 2n$.

▶ **146.** *[M30]* There are 30 ways to paint the colors $\{\texttt{a}, \texttt{b}, \texttt{c}, \texttt{d}, \texttt{e}, \texttt{f}\}$ on the faces of a cube:

![Exercise 146 30 ways to paint a cube](../../assets/vol4b/ex_7_2_2_1_146a.png)

(If $\texttt{a}$ is on top, there are five choices for the bottom color, then six cyclic permutations of the remaining four.) Here's one way to arrange six differently painted cubes in a row, with distinct colors on top, bottom, front, and back (as in "Instant Insanity"), and with the further proviso that adjacent cubes have matching colors where they share a face:

![Exercise 146 six cubes in a row](../../assets/vol4b/ex_7_2_2_1_146b.png)

$$\tag{$*$}$$

- **a)** Explain why any such arrangement also has the same color at the left and right.

<!-- [Vol. 4B | Book Page 143 | PDF Page 163] -->
<a id="page-143"></a>

- **b)** Invent a way to name each cube, distinguishing it from the other 29.
- **c)** How many essentially different arrangements like ($*$) are possible?
- **d)** Can all 30 cubes be used to make five such arrangements simultaneously?

**147.** *[30]* The 30 cubes of exercise 146 can be used to make "bricks" of various sizes $l \times m \times n$, by assembling $l \cdot m \cdot n$ of them into a cuboid that has solid colors on each exterior face, as well as matching colors on each interior face. For example, each cube naturally joins with its mirror image to form a $1 \times 1 \times 2$ brick. Two such bricks can then join up to make a $1 \times 2 \times 2$; the one illustrated here has $\texttt{a}$ in front, $\texttt{b}$ in the back, $\texttt{c}$ at the left and right, $\texttt{d}$ at the top, and $\texttt{e}$ at the bottom.
- **a)** Assemble all 30 cubes into a magnificent brick of size $2 \times 3 \times 5$.
- **b)** Compile a catalog of all the essentially different bricks that can be made.

![Exercise 147 1x2x2 brick of four cubes](../../assets/vol4b/ex_7_2_2_1_147.png)

**148.** *[24]* Find all the distinct cubes whose faces are colored $\texttt{a}$, $\texttt{b}$, or $\texttt{c}$, when opposite faces are required to have different colors. Then arrange them into a symmetric shape (with matching colors wherever they are in contact).

**149.** *[M22]* (*Vertex-colored tetrahedra.*) The graph $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$ is a tetrahedron of side 3 with 20 vertices. It has 60 edges, which come from 10 unit tetrahedra.

There are ten ways to color the vertices of a unit tetrahedron with four of the five colors $\{\texttt{a}, \texttt{b}, \texttt{c}, \texttt{d}, \texttt{e}\}$, because mirror reflections are distinct. Can those ten colored tetrahedra be packed into $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$, with matching colors at every vertex?

**150.** *[23]* Here's a classic 19th century puzzle that was the first of its kind: "Arrange all the pieces to fill the square $\dots$ so that all the links of the Chain join together, forming an Endless Chain. The Chain may be any shape, so long as all the links join together, and all the pieces are used. This Puzzle can be done several different ways."

![Exercise 150 Endless Chain puzzle pieces](../../assets/vol4b/ex_7_2_2_1_150.png)

(The desired square is $8 \times 8$.) In exactly how many different ways *can* it be solved?

▶ **151.** *[30]* (*Path dominoes.*) A domino has six natural attachment points on its boundary, where we could draw part of a path that connects to neighboring dominoes. Thus $\binom{6}{2} = 15$ different partial paths could potentially be drawn on it. However, only 9 distinct domino patterns with one subpath actually arise, because the 15 possibilities are reduced under $180^\circ$ rotation to six pairs, plus three patterns that have central symmetry. Similarly, there are 27 distinct domino patterns that contain *two* partial paths (where the paths might cross each other). An $8 \times 9$ arrangement, which nicely illustrates all 36 of the possibilities, is shown; notice that its path is a Hamiltonian cycle, consisting of a *single loop*.
- **a)** Only two of the dominoes in the arrangement above are in horizontal position. Find a single-loop $8 \times 9$ arrangement that has 18 horizontals and 18 verticals.
- **b)** Similarly, find an arrangement that has the *maximum* number of horizontals.

![Exercise 151 8x9 path dominoes](../../assets/vol4b/ex_7_2_2_1_151.png)

**152.** *[30]* The *complete* set of path dominoes includes also twelve more patterns:

![Exercise 152 twelve more path dominoes](../../assets/vol4b/ex_7_2_2_1_152.png)

Arrange all 48 of them in an $8 \times 12$ array, forming a single loop.

<!-- [Vol. 4B | Book Page 144 | PDF Page 164] -->
<a id="page-144"></a>

**153.** *[25]* Here are six of the path dominoes, plus a "start" piece and a "stop" piece:

![Exercise 153 six path dominoes plus start and stop](../../assets/vol4b/ex_7_2_2_1_153.png)

- **a)** Place them within a $4 \times 5$ array so that they define a path from "start" to "stop."
- **b)** How many distinct "start" or "stop" pieces are possible, if they're each supposed to contain a single subpath together with a single terminal point?
- **c)** Design an eight-piece puzzle that's like (a), but it involves *four* of the two-subpath dominoes instead of only two. (Your puzzle should have a unique solution.)

**154.** *[M30]* (C. R. J. Singleton, 1996.) After twelve days of Christmas, the person who sings a popular carol has received twelve partridges in pear trees, plus eleven pairs of humming birds, $\dots$, plus one set of twelve drummers drumming, from his or her true love. Therefore an "authentic" partridge puzzle should try to pack $(n + 1 - k)$ squares of size $k \times k$, for $1 \le k \le n$, into a box that contains $P(n) = n \cdot 1^2 + (n - 1) \cdot 2^2 + \dots + 1 \cdot n^2$ cells. For which values of $n$ is $P(n)$ a perfect square?

**155.** *[20]* That "authentic" partridge puzzle has a square solution when $n = 6$.
- **a)** Exactly how many different solutions does it have in that case?
- **b)** The *affinity score* of a partridge packing is the number of internal edges that lie on the boundary between two squares of the same size. (In (62) the scores are 165 and 67.) What solutions to (a) have the maximum and minimum affinity scores?

▶ **156.** *[30]* Straightforward backtracking will solve the partridge puzzle for $n = 8$, using bitwise techniques to represent a partially filled $36 \times 36$ square in just 36 octabytes, instead of by treating it as the huge MCC problem (61) and applying a highly general solver such as Algorithm M. Compare these two approaches, by implementing them both. How many essentially different solutions does that partridge puzzle have?

**157.** *[22]* Complete the study of small partridges by extending (63) to $n = 6$ and $7$.

**158.** *[23]* Another variation of the partridge puzzle when $2 \le n \le 7$ asks for the *smallest rectangular area* that will contain $k$ nonoverlapping squares of size $k \times k$ for $1 \le k \le n$. For example, here are solutions for $n = 2$, $3$, and $4$:

![Exercise 158 smallest rectangular area partridges for n=2, 3, 4](../../assets/vol4b/ex_7_2_2_1_158.png)

(To show optimality for $n = 4$ one must prove that rectangles of sizes $6 \times 17$, $8 \times 13$, $5 \times 21$, and $7 \times 15$ are too small.) Solve this puzzle for $n = 5$, $6$, and $7$.

▶ **159.** *[21]* Suggest a way to speed up the text's solution to the 5-queens problem, by using the symmetries of a square to modify the items and options of (64).

**160.** *[21]* The 5-queens problem leads to an interesting graph, whose vertices are the 4860 solutions, with $u \text{ --- } v$ when we can get from $u$ to $v$ by moving one queen. How many connected components does this graph have? Is one of them a "giant"?

▶ **161.** *[23]* Three restricted queen-domination problems are prominent in the literature:
- **i)** No two queens of a solution attack each other.
- **ii)** Each queen of a solution is attacked by at least one of the others.
- **iii)** The queens of a solution form a clique.

(The third and fourth examples in (65) are instances of types (ii) and (i).)

Explain how to formulate each of these variants as an MCC problem, analogous to (64). How many solutions of each type are present in the 5-queens problem?

<!-- [Vol. 4B | Book Page 145 | PDF Page 165] -->
<a id="page-145"></a>

**162.** *[24]* Say that a $\mathcal{Q}_n$ is an $n \times n$ array of $n$ nonattacking queens. Sometimes a $\mathcal{Q}_n$ contains a $\mathcal{Q}_m$ for $m < n$; for example, eight of the possible $\mathcal{Q}_5$'s contain a $\mathcal{Q}_4$, and the $\mathcal{Q}_{17}$ illustrated here contains both a $\mathcal{Q}_4$ and a $\mathcal{Q}_5$.

What is the smallest $n$ such that at least one $\mathcal{Q}_n$ contains (a) two $\mathcal{Q}_4$'s? (b) three $\mathcal{Q}_4$'s? (c) four $\mathcal{Q}_4$'s? (d) five $\mathcal{Q}_4$'s? (e) two $\mathcal{Q}_5$'s? (f) three $\mathcal{Q}_5$'s? (g) four $\mathcal{Q}_5$'s? (h) two $\mathcal{Q}_6$'s? (i) three $\mathcal{Q}_6$'s?

![Exercise 162 Q17 containing Q4 and Q5](../../assets/vol4b/ex_7_2_2_1_162.png)

**163.** *[20]* Explain the peculiar rule for setting $p$ in (71).

**164.** *[17]* When Algorithm M finds a solution $x_0 x_1 \dots x_{l-1}$ in step M2, some of the nodes $x_j$ might represent the fact that some primary item will appear in no further options. Explain how to handle this "null" case, by modifying answer 13.

**165.** *[M30]* Consider an MCC problem in which we must choose 2 of 4 options to cover item 1, and 5 of 7 options to cover item 2; the options don't interact.
- **a)** What's the size of the search tree if we branch first on item 1, then on item 2? Would it better to branch first on item 2, then on item 1?
- **b)** Generalize part (a) to the case when item 1 needs $p$ of $p + d$ options, while item 2 needs $q$ of $q + d$ options, where $q > p$ and $d > 0$.

**166.** *[21]* Extend answer 9 to the more general situation that arises in Algorithm M:
- **a)** Let $\theta_p$ be the number of different choices that will be explored at the current position of the search tree if primary item $p$ is selected for branching. Express $\theta_p$ as a function of $\texttt{LEN}(p)$, $\texttt{SLACK}(p)$, and $\texttt{BOUND}(p)$.
- **b)** Suppose $\theta_p = \theta_{p'}$ and $\texttt{SLACK}(p) = \texttt{SLACK}(p') = 0$, but $\texttt{LEN}(p) < \texttt{LEN}(p')$. Should we prefer to branch on $p$ or on $p'$, based on exercise 165?

**167.** *[24]* Let $M_p$ be the number of options that involve the primary item $p$ in a given MCC problem, and suppose that the upper bound $v_p$ for $p$'s multiplicity is $\ge M_p$. Does the precise value of this upper bound affect the behavior of Algorithm M? (In other words, does $v_p = \infty$ lead to the same running time as $v_p = M_p$?)

▶ **168.** *[15]* An MCC problem might have two *identical* options $\alpha$, whose items are allowed to occur more than once. In such cases we might want the second copy of $\alpha$ to be in the solution only if the first copy is also present. How can that be achieved?

▶ **169.** *[22]* Let $G$ be a graph with $n$ vertices. Formulate the problem of finding all of its $t$-element independent sets as an MCC problem with $1 + n$ items and $n$ options.

**170.** *[22]* Continuing exercise 169, generate all of $G$'s $t$-element *kernels*—its *maximal* independent sets. (Your formulation will now need additional items and options.)

**171.** *[25]* Label the vertices of the Petersen graph with ten 5-letter words, in such a way that vertices are adjacent if and only if their labels have a common letter.

▶ **172.** *[29]* A *snake-in-the-box path* in a graph $G$ is a set $U$ of vertices for which the induced graph $G|U$ is a path. (Thus there are start/stop vertices $s \in U$ and $t \in U$ that each have exactly one neighbor in $U$; every other vertex of $U$ has exactly two neighbors in $U$; and $G|U$ is connected.)

For example, let $G = P_4 \boxtimes P_4$ be the graph of king moves on a $4 \times 4$ board. The set of kings illustrated at the right is *not* a snake-in-the-box path in $G$; but it becomes one if we remove the king in the corner.
- **a)** Use Algorithm M to discover all of the longest snake-in-the-box paths that are possible on an $8 \times 8$ chessboard, when $G$ is the graph of all (i) king moves; (ii) knight moves; (iii) bishop moves; (iv) rook moves; (v) queen moves.

![Exercise 172 kings on a 4x4 board](../../assets/vol4b/ex_7_2_2_1_172.png)

<!-- [Vol. 4B | Book Page 146 | PDF Page 166] -->
<a id="page-146"></a>

- **b)** Similarly, a *snake-in-the-box cycle* is a set for which $G|U$ is a cycle. (In other words, that induced graph is connected and 2-regular.) What are the longest possible snake-in-the-box cycles for those five chess pieces?

▶ **173.** *[30]* (*Knight and bishop sudoku.*) Diagram (i) shows 27 knights, arranged with three in each row, three in each column, and three in each $3 \times 3$ box. Each of them has been labeled with the number of others that are a knight's move away. Diagram (ii) shows 8 of them, from which the positions of the other 19 can be deduced. Diagrams (iii) and (iv) are analogous, but for bishops instead of knights: (iii) solves puzzle (iv).

![Exercise 173 knight and bishop sudoku (i)-(iv)](../../assets/vol4b/ex_7_2_2_1_173a.png)

- **a)** Explain how to find all completions of such diagrams using Algorithm M.
- **b)** Find the unique completions of the following puzzles:

![Exercise 173b four knight and bishop sudoku puzzles](../../assets/vol4b/ex_7_2_2_1_173b.png)

- **c)** Compose additional puzzles like those of (b), in which all clues have the same numerical labels. Try to use as few clues as possible.
- **d)** Construct a uniquely solvable knight sudoku puzzle that has only three clues.

**174.** *[35]* (Nikolai Beluhov, 2019.) Find a uniquely solvable sudoku puzzle with nine labeled knights that remains uniquely solvable when the knights are changed to bishops.

▶ **175.** *[M21]* Given an $M \times N$ matrix $A = (a_{ij})$ of 0s and 1s, explain how to find all vectors $x = (x_1 \dots x_M)$ with $0 \le x_i \le a_i$ for $1 \le i \le M$ such that $xA = (y_1 \dots y_N)$, where $u_j \le y_j \le v_j$ for $1 \le j \le N$. (This generalizes the MCC problem by allowing the $i$th option to be repeated up to $a_i$ times.)

▶ **176.** *[M25]* Given an $M \times N$ matrix $A = (a_{ij})$ of 0s, 1s, and 2s, explain how to find all subsets of its rows that sum to exactly (a) 2 (b) 3 (c) 4 (d) 11 in each column, by formulating those tasks as MCC problems.

**177.** *[M21]* Algorithm 7.2.1.5M generates the $p(n_1, \dots, n_m)$ partitions of the multiset $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$ into submultisets. Consider the special cases where $n_1 = \dots = n_s = 1$ and $n_{s+1} = \dots = n_{s+t} = 2$ and $s + t = m$.
- **a)** Generate those partitions with Algorithm M, using the previous two exercises.
- **b)** Also generate the $q(n_1, \dots, n_m)$ multipartitions into *distinct* multisets.

**178.** *[M22]* (*Factorizations of an integer.*) Use Algorithm M to find all representations of $360$ as a product $n_1 \cdot n_2 \cdot \dots \cdot n_t$, where (a) $1 < n_1 < \dots < n_t$; (b) $2 \le n_1 \le \dots \le n_t$.

<!-- [Vol. 4B | Book Page 147 | PDF Page 167] -->
<a id="page-147"></a>

**179.** *[15]* By removing duplicate rows and columns, matrix $A$ reduces to $A'$:
$$A = \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 1 & 1 \\
0 & 1 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 1 \\
0 & 0 & 0 & 0 & 1 & 1 \\
1 & 0 & 1 & 0 & 0 & 0 \\
0 & 1 & 0 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 0 & 0
\end{pmatrix};\qquad
A' = \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 \\
1 & 1 & 0 & 1 \\
0 & 0 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 1 & 1 & 0
\end{pmatrix}.$$
Derive the exact covers of $A$ from the exact covers of $A'$.

▶ **180.** *[M28]* (D. Eppstein, 2008.) Prove that every strict exact cover problem with parameters $1 \le t' \le t$, as defined in (74), contains $t'$ items $i_1$, $\dots$, $i_{t'}$ and $t + t' - 1$ options
$$o_p = \text{'$i_1\ \dots\ i_p$'},\text{ for } 1 \le p \le t';\qquad o_{p+q} = \text{'$\dots\ i_{t'}\ \dots$'},\text{ for } 1 \le q < t.$$
Furthermore, $i_r \in o_{p+q}$ if and only if $1 \le q < t - r - t'$, for $1 \le r \le t'$.

**181.** *[M20]* Find constants $c_r$ such that $D(5n + r) = 4^n c_r - \frac{1}{3}$ for $n \ge 3$ and $0 \le r < 5$.

**182.** *[21]* (D. Eppstein, 2008.) Find a strict exact cover problem with 8 options, whose search tree contains 16 nodes and 7 solutions.

**183.** *[46]* Let $\widehat{D}(n)$ be the maximum number of nodes in Algorithm X's search tree, taken over all strict exact cover problems with $n$ options. What is $\limsup_{n\to\infty} \widehat{D}(n)^{1/n}$?

▶ **184.** *[M22]* Suppose $0 \le t \le \varpi_n$. Is there a strict exact cover problem with $n$ items that has exactly $t$ solutions? (For example, consider the case $n = 9$, $t = 10000$.)

**185.** *[M23]* What is the largest number of solutions to a strict exact cover problem that has $N_1$ primary items and $N_2$ secondary items?

**186.** *[M24]* Consider $l = 0$ when Algorithm X is given the extreme problem of order $n$.
- **a)** How many updates, $u_n$, does it perform when covering $i$ in step X4?
- **b)** How many does it perform in step X5, when the option containing $x_0$ has size $k$?
- **c)** Therefore derive (84).

**187.** *[HM29]* Let $X(z) = \sum_n x_n z^n / n!$ generate the sequence $\langle x_n \rangle$ of (82).
- **a)** Use (84) to prove that $X(z) = e^{e^z} \int_0^z \bigl((2t - 1)e^{4t} - (t - 1)e^{3t} + 2te^{2t} + e^t\bigr)e^{-e^t}\,dt$.
- **b)** Let $T_{r,s}(z) = e^{e^z} \int_0^z t^r e^{st} e^{-e^t}\,dt$. Prove that $T_{r,0}(z)/r!$ generates $\langle a_{n,r+1} \rangle$ in (83).
- **c)** Show that $T_{r,0}(z) = (T_{r+1,1}(z) + z^{r+1})/(r + 1)$; furthermore, when $s > 0$,
$$T_{r,s}(z) = \Biggl(\sum_{k=0}^r \frac{(-1)^k r^{\underline{k}}}{s^{k+1}} \bigl(T_{r-k,s+1}(z) + z^{r-k}e^{sz}\bigr)\Biggr) - \frac{(-1)^r r!}{s^{r+1}} e^{e^z - 1}.$$
- **d)** Therefore $X(z) = 22e^{e^z - 1} + 12T_{0,0}(z) - (2z - 1)e^{3z} - 5ze^{2z} - (12z + 5)e^z - 12z - 18$.

▶ **188.** *[M21]* Prove that the Gould numbers $\langle \widehat{\varpi}_n \rangle = \langle 0, 1, 1, 3, 9, 31, 121, 523, 2469, \dots \rangle$ can be calculated rapidly by forming a triangle of numbers analogous to Peirce's triangle 7.2.1.5–(12):
$$\begin{matrix}
0 \\
1 & 1 \\
3 & 2 & 1 \\
9 & 6 & 4 & 3 \\
31 & 22 & 16 & 12 & 9 \\
121 & 90 & 68 & 52 & 40 & 31
\end{matrix}$$

<!-- [Vol. 4B | Book Page 148 | PDF Page 168] -->
<a id="page-148"></a>

Here the entries $\widehat{\varpi}_{n1}$, $\widehat{\varpi}_{n2}$, $\dots$, $\widehat{\varpi}_{nn}$ of the $n$th row obey the simple recurrence
$$\widehat{\varpi}_{nk} = \widehat{\varpi}_{(n-1)k} + \widehat{\varpi}_{n(k+1)},\text{ if } 1 \le k < n;\qquad \widehat{\varpi}_{nn} = \widehat{\varpi}_{(n-1)1},\text{ if } n > 2;$$
and initially $\widehat{\varpi}_{11} = 0$, $\widehat{\varpi}_{22} = 1$. *Hint:* Give a combinatorial interpretation of $\widehat{\varpi}_{nk}$.

**189.** *[HM34]* Let $\rho_n = \widehat{\varpi}_n - \hat{g}\varpi_n$ (see (86)). We'll prove that $|\rho_n| = O(e^{-n/\ln^2 n}\varpi_n)$, by applying the saddle point method to $R(z) = \sum_n \rho_n z^n / n! = e^{e^z} \int_z^\infty e^{-e^t}\,dt$. The idea is to show that $|R(z)|$ is rather small when $z = \xi e^{i\theta}$, where $\xi e^\xi = n$ as in 7.2.1.5–(24).
- **a)** Express $|e^{e^z}|$ and $|e^{-e^z}|$ in terms of $x$ and $y$ when $z = x + iy$.
- **b)** If $0 \le \theta \le \frac{\pi}{2}$, $y = \xi \sin\theta \le \frac{3}{2}$, $0 < c_1 < \cos\frac{3}{2}$, prove $|R(\xi e^{i\theta})| = O(\exp(e^\xi - c_1 e^\xi))$.
- **c)** If $0 \le \theta \le \frac{\pi}{2}$, $y = \xi \sin\theta \ge \frac{3}{2}$, $0 < c_2 < \frac{9}{8}$, prove $|R(\xi e^{i\theta})| = O(\exp(e^\xi - c_2 e^\xi/\xi))$.
- **d)** Consequently $\rho_{n-1}/\varpi_{n-1} = O(e^{-n/\ln^2 n})$, as desired.

**190.** *[HM46]* Study the *signs* of the residual quantities $\rho_n = \widehat{\varpi}_n - \hat{g}\varpi_n$ in exercise 189.

**191.** *[HM22]* The length of the tail of a random set permutation is known to have a probability distribution whose generating function is $G(z) = \int_0^\infty e^{-x}(1 + x)^z\,dx - 1 = \sum_{k=1}^\infty \hat{g}_k z^k$. (The first few probabilities in this distribution are
$$(\hat{g}_1, \hat{g}_2, \dots, \hat{g}_9) \approx (.59635, .26597, .09678, .03009, .00823, .00202, .00045, .00009, .00002);$$
see answer 189.) What is the average length? What is the variance?

**192.** *[HM29]* What's the asymptotic value of $\hat{g}_n$ when $n$ is large?

**193.** *[M21]* Why do (87) and (88) count updates when matching in complete graphs?

**194.** *[HM23]* Consider recurrences of the form $X(t + 1) = a_t + tX(t - 1)$. For example, $a_t = 1$ yields the total number of nodes in the search tree for matching $K_{t+1}$.
- **a)** Prove that $1 + 2q + (2q)(2q - 2) + \dots + (2q)(2q - 2)\dots(2) = \lfloor e^{1/2} 2^q q! \rfloor$.
- **b)** Find a similar "closed formula" for $1 + (2q - 1) + (2q - 1)(2q - 3) + \dots + (2q - 1) \cdot (2q - 3)\dots(3)(1)$. *Hint:* Use the fact that $e^x \operatorname{erf}(\sqrt{x}) = \sum_{n\ge 0} x^{n+1/2}/(n + 1/2)!$.
- **c)** Estimate the solution $U(2q + 1)$ of (87) to within $O(1)$.
- **d)** Similarly, give a good approximation to the solution $U(2q)$ of (88).

▶ **195.** *[M22]* Approximately how many updates does Algorithm X perform, when it is asked to find all of the perfect matchings of the graph (89)?

▶ **196.** *[M29]* Given a bounded permutation problem defined by $a_1 \dots a_n$, consider the "dual" problem defined by $b_1 \dots b_n$, where $b_k$ is the number of $j$ such that $1 \le j \le n$ and $a_j \ge n + 1 - k$. [Equivalently, $b_n \dots b_1$ is the *conjugate* of the integer partition $a_n \dots a_1$, in the sense of Section 7.2.1.4.]
- **a)** What is the dual problem when $n = 9$ and $a_1 \dots a_9 = 246677889$?
- **b)** Prove that the solutions to the dual problem are essentially the *inverses* of the permutations that solve the original problem.
- **c)** If Algorithm X begins with an $a_1$-way branch on item $X_1$, how many updates does it perform while preparing for the subproblems at depth 1 of its search tree?
- **d)** How many solutions does a bounded permutation problem have, given $a_1 \dots a_n$?
- **e)** Give a formula for the total number of updates, assuming that the algorithm always branches on $X_j$ at depth $j - 1$ of the search tree.
- **f)** Evaluate the formula of (e) when $a_j = n$ for $1 \le j \le n$ (that is, *all* permutations).
- **g)** Evaluate the formula of (e) when $a_j = \min(j + 1, n)$ for $1 \le j \le n$.
- **h)** Evaluate the formula of (e) when $a_j = \min(2j, n)$ for $1 \le j \le n$.
- **i)** Show, however, that the assumption in (e) is not always correct. How can the total updates be calculated correctly in general?

<!-- [Vol. 4B | Book Page 149 | PDF Page 169] -->
<a id="page-149"></a>

**197.** *[M25]* Let $P(a_1, \dots, a_n)$ be the set of all permutations $p_1 \dots p_n$ that solve the bounded permutation problem for $a_1 \dots a_n$, given $a_1 \le a_2 \le \dots \le a_n$ and $a_j \ge j$.
- **a)** Prove that $P(a_1, \dots, a_n) = \{(nt_n) \dots (2t_2)(1t_1) \mid j \le t_j \le a_n \text{ for } 1 \le j \le n\}$.
- **b)** Also prove that $P(a_1, \dots, a_n) = \{\sigma_{nt_n} \dots \sigma_{2t_2} \sigma_{1t_1} \mid j \le t_j \le a_n \text{ for } 1 \le j \le n\}$, where $\sigma_{st}$ is the $(t + 1 - s)$-cycle $(t\ t{-}1\ \dots\ s{+}1\ s)$.
- **c)** Let $C(p)$ be the number of cycles in the permutation $p$, and let $I(p)$ be the number of inversions. Find the generating functions
$$C(a_1, \dots, a_n) = \sum_{p \in P(a_1, \dots, a_n)} z^{C(p)} \qquad\text{and}\qquad I(a_1, \dots, a_n) = \sum_{p \in P(a_1, \dots, a_n)} z^{I(p)}.$$

**198.** *[M25]* Let $\pi_{rs} = \Pr(p_r = s)$, when $p$ is a random element of $P(a_1, \dots, a_n)$.
- **a)** Compute these probabilities when $n = 9$ and $a_1 a_2 \dots a_9 = 255667999$.
- **b)** If $r < r'$ and $s < s'$, show that $\pi_{rs}/\pi_{rs'} = \pi_{r's}/\pi_{r's'}$, when $\pi_{rs'} \pi_{r's'} \ne 0$.

**199.** *[M25]* Analyze the behavior of Algorithm X on the 3D matching problem whose options are '$a_i\ b_j\ c_k$' for $1 \le i, j \le n$ and $1 \le k \le (i \le m \mathbin{?} m - 1 : n)$.

▶ **200.** *[HM25]* (A. Björklund, 2010.) We can use polynomial algebra, instead of backtracking, to decide whether or not a given 3D matching problem is solvable. Let the items be $\{a_1, \dots, a_n\}$, $\{b_1, \dots, b_n\}$, $\{c_1, \dots, c_n\}$, and assign a symbolic variable to each option. If $X$ is any subset of $C$, let $Q(X)$ be the $n \times n$ matrix whose entry in row $i$ and column $j$ is the sum of the variables for all options '$a_i\ b_j\ c_k$' with $c_k \notin X$.

For example, suppose $n = 3$. The seven options $t$: '$a_1\ b_1\ c_2$', $u$: '$a_1\ b_2\ c_1$', $v$: '$a_2\ b_3\ c_2$', $w$: '$a_2\ b_3\ c_3$', $x$: '$a_3\ b_1\ c_3$', $y$: '$a_3\ b_2\ c_1$', $z$: '$a_3\ b_2\ c_2$' yield the matrices
$$\begin{array}{c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c}
X = & \emptyset & \{c_3\} & \{c_2\} & \{c_2, c_3\} & \{c_1\} & \{c_1, c_3\} & \{c_1, c_2\} \\[4pt]
Q(X) = &
\begin{pmatrix} t & u & 0 \\ 0 & 0 & v+w \\ x & y+z & 0 \end{pmatrix} &
\begin{pmatrix} t & u & 0 \\ 0 & 0 & v \\ 0 & y+z & 0 \end{pmatrix} &
\begin{pmatrix} 0 & u & 0 \\ 0 & 0 & w \\ x & y & 0 \end{pmatrix} &
\begin{pmatrix} 0 & u & 0 \\ 0 & 0 & 0 \\ 0 & y & 0 \end{pmatrix} &
\begin{pmatrix} t & 0 & 0 \\ 0 & 0 & v+w \\ x & z & 0 \end{pmatrix} &
\begin{pmatrix} t & 0 & 0 \\ 0 & 0 & v \\ 0 & z & 0 \end{pmatrix} &
\begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & w \\ x & 0 & 0 \end{pmatrix}
\end{array}$$
(and $Q(C)$ is always zero). The determinant of $Q(\emptyset)$ is $u(v + w)x - t(v + w)(y + z)$.
- **a)** If the given problem has $r$ solutions, prove that the polynomial
$$S = \sum_{X \subset C} (-1)^{|X|} \det Q(X)$$
  is the sum of $r$ monomials, each with coefficient $\pm 1$. (In the given example it is $uvx - twy$.) *Hint:* Consider the case where all possible options are present.
- **b)** Use this fact to design a randomized algorithm that decides q.s. whether or not a matching exists, in $O(2^n n^4)$ steps.

▶ **201.** *[M30]* Consider the bipartite matching problem that has $3n$ options, '$X_j\ Y_k$' for $1 \le j, k \le n$ and $(j - k) \bmod n \in \{0, 1, n - 1\}$. (Assume that $n \ge 3$.)
- **a)** What "natural, intuitively obvious" problem is equivalent to this one?
- **b)** How many solutions does this problem have?
- **c)** How many updates does Algorithm X make when finding all solutions, if the items are ordered $X_1, Y_1, \dots, X_n, Y_n$, and if exercise 9 is used in step X3?

**202.** *[13]* What is ![Exercise 202 direct sum of two search trees](../../assets/vol4b/ex_7_2_2_1_202.png) ?

**203.** *[M15]* Equation (95) shows that the binary operation $T \oplus T'$ on search trees has an identity element, '$\blacksquare$'. Is that operation (a) associative? (b) commutative?

<!-- [Vol. 4B | Book Page 150 | PDF Page 170] -->
<a id="page-150"></a>

**204.** *[M25]* True or false: Node $\alpha\alpha'$ is dominant in $T \oplus T'$ if and only if $\alpha$ is dominant in $T$ and $\alpha'$ is dominant in $T'$. *Hint:* Express $\deg(\alpha\alpha')$ in terms of $\deg(\alpha)$ and $\deg(\alpha')$.

**205.** *[M28]* Prove Lemma D, about the structure of $T \oplus T'$.

**206.** *[20]* If $T$ is minimally dominant and $\deg(\operatorname{root}(T)) \le \deg(\operatorname{root}(T'))$, show that it's easy to describe the tree $T \oplus T'$.

**207.** *[35]* The principal SAT solver that we shall discuss later, Algorithm 7.2.2.2C, maintains focus by computing "activity scores," which measure recent changes to the data structures. A similar idea can be applied to Algorithm X, by computing the score
$$\alpha_i = \rho^{t_1} + \rho^{t_2} + \dots,\quad \text{for each item } i,$$
where $\rho$ (typically 0.9) is a user-specified damping factor, and where $i$'s list of active options was modified at times $t - t_1$, $t - t_2$, $\dots$; here $t$ denotes the current "time," as measured by some convenient clock. When step X3 chooses an item for branching, the MRV heuristic of exercise 9 rates $i$ by its degree $\lambda_i = \texttt{LEN}(i)$; the new heuristic replaces this by
$$\lambda_i' = \begin{cases}
\lambda_i, & \text{if } \lambda_i \le 1; \\
1 + \lambda_i / (1 + \mu\alpha_i), & \text{if } \lambda_i \ge 2.
\end{cases}$$
Here $\mu$ is another user-specified parameter. If $\mu = 0$, decisions are made as before; but larger and larger values of $\mu$ cause greater and greater attention to be given to the recently active items, even if they have a somewhat large degree of branching.
- **a)** For example, suppose $\alpha_i = 1$, $\alpha_j = 1/2$, and $\mu = 1$. Which item will be preferable, $i$ or $j$, if $\texttt{LEN}(i) = \texttt{LEN}(j) + 1$ and $0 \le \texttt{LEN}(j) \le 4$?
- **b)** What modifications to Algorithm X will implement this scheme?
- **c)** What values of $\rho$ and $\mu$ will avoid exponential growth, when applied to $n$ independent copies of the toy problems (90) and (92)?
- **d)** Does this method save time in the Y pentomino problem of Fig. 73?

▶ **208.** *[21]* Modify the exact cover problem of Fig. 73 so that none of the Y pentominoes that occur in an '$\text{H}$' or '$\text{I}$' have been flipped over. *Hint:* To prevent the flipped-over Y's marked $\texttt{8}$ and $\texttt{b}$ from occurring simultaneously, use the options '$\texttt{1c}\ \texttt{2c}\ \texttt{3c}\ \texttt{4c}\ \texttt{3b}\ V_{\texttt{1b}}$' and '$\texttt{1a}\ \texttt{2a}\ \texttt{3a}\ \texttt{4a}\ \texttt{2b}\ V_{\texttt{1b}}$', where $V_{\texttt{1b}}$ is a secondary item.

**209.** *[20]* Improve the search tree (93) in the same way that (100) improves on (91), by considering two bipairs of (92).

**210.** *[21]* A "bitriple" $(\alpha, \beta, \gamma; \alpha', \beta', \gamma')$ is analogous to a bipair, but with (97) replaced by $\alpha + \beta + \gamma = \alpha' + \beta' + \gamma'$. How can we modify an exact cover problem so that it excludes all solutions in which options $\alpha'$, $\beta'$, and $\gamma'$ are simultaneously present?

**211.** *[20]* Do the options of the text's formulation of the Langford pair problem have any bipairs? How about the $n$ queens problem? And sudoku?

▶ **212.** *[M21]* If the primary items of an exact cover problem have been linearly ordered, we can say that the bipair $(\alpha, \beta; \alpha', \beta')$ is canonical if (i) the smallest item in all four options appears in $\alpha$ and $\alpha'$; and (ii) option $\alpha$ is lexicographically smaller than option $\alpha'$, when their items have been listed in ascending order.
- **a)** Prove that Theorem S applies to exact coverings that are strong according to this definition of canonicity. *Hint:* Show that it's a special case of the text's definition.
- **b)** Does such an ordering justify the choices made in (99)?

**213.** *[M21]* If $\pi$ and $\pi'$ are two partitions of the same set, say that $\pi < \pi'$ if the restricted growth string of $\pi$ is lexicographically less than the restricted growth string

<!-- [Vol. 4B | Book Page 151 | PDF Page 171] -->
<a id="page-151"></a>

of $\pi'$. Let $(\alpha, \beta; \alpha', \beta')$ be a canonical bipair in the sense of exercise 212. Also let $\pi$ be a partition of the items such that $\alpha$ and $\beta$ are two of its parts, and let $\pi'$ be the same partition but with $\alpha'$ and $\beta'$ substituted. Is $\pi < \pi'$?

▶ **214.** *[21]* Under the assumptions of Theorem S, how can the set of all solutions to an exact cover problem be found from the set of all strong solutions?

▶ **215.** *[M30]* The perfect matching problem on the complete graph $K_{2q+1}$ is the X2C problem with $2q + 1$ primary items $\{0, \dots, 2q\}$ and $\binom{2q+1}{2}$ options '$i\ j$' for $0 \le i < j \le 2q$.
- **a)** How many bipairs are present in this problem?
- **b)** Say that $(i, j, k, l)$ is *excluded* if there's a canonical bipair $(\alpha, \beta; \alpha', \beta')$ for which $\alpha' = \text{'$i\ j$'}$ and $\beta' = \text{'$k\ l$'}$. Prove that, regardless of the ordering of the options, the number of excluded quadruples is $2/3$ of the number of bipairs.
- **c)** What quadruples are excluded when the options are ordered lexicographically?
- **d)** We reduce the amount of search by introducing a secondary item $(i, j, k, l)$ for each excluded quadruple, and appending it to the options for '$i\ j$' and '$k\ l$'. Describe the search tree when this has been done for the quadruples of (c).
- **e)** Show that only $\Theta(q^3)$ excluded quadruples suffice to obtain that search tree.
- **f)** Order the options cleverly so that the search tree has only $2q + 1$ nodes.
- **g)** How many excluded quadruples suffice to obtain *that* search tree?

**216.** *[25]* Continuing exercise 215, experiment with the search trees that are obtained by (i) choosing a *random* ordering of the options, and (ii) using only $m$ of the quadruples that are excluded by that ordering (again chosen at random).

**217.** *[M32]* A *bipair of pentominoes* $(\alpha, \beta; \alpha', \beta')$ is a configuration such as

![Exercise 217 bipair of pentominoes](../../assets/vol4b/ex_7_2_2_1_217.png)

where two pentominoes occupy a 10-cell region in two different ways. In this example we may write $\alpha = \text{S} + 00 + 01 + 11 + 12 + 13$, $\beta = \text{Y} + 02 + 03 + 04 + 05 + 14$, $\alpha' = \text{S} + 04 + 05 + 12 + 13 + 14$, $\beta' = \text{Y} + 00 + 01 + 02 + 03 + 11$; hence $\alpha + \beta = \alpha' + \beta'$ as in (97).

Compile a complete catalog of all bipairs that are possible with distinct pentominoes. In particular, show that each of the twelve pentominoes participates in at least one such bipair. (It's difficult to do this by hand without missing anything. One good approach is to exploit the equation $\alpha - \alpha' = -(\beta - \beta')$: First find all the delta values $\pm(\alpha - \alpha')$ for each of the twelve pentominoes individually; then study all deltas that are shared by two or more of them. For example, the $\text{S}$ and $\text{Y}$ pentominoes both have $00 + 01 - 04 - 05 + 11 - 14$ among their deltas.)

▶ **218.** *[20]* Why must $i$ be uncolored, in the definition of "forcing" for Algorithm P?

**219.** *[20]* Suppose $p$ and $q$ are primary items of an XCC problem, and that every option containing $p$ or $q$ includes an uncolored instance of either $i$ or $j$ (or both), where $i$ and $j$ are other items; yet $p$ and $q$ never occur in the same option. Prove that every option that contains $i$ or $j$, but neither $p$ nor $q$, can be removed without changing the problem.

**220.** *[28]* Step P5 of Algorithm P needs to emulate step C5 of Algorithm C, to see if some primary item will lose all of its options. Describe in detail what needs to be done.

**221.** *[23]* After all options that begin with item $i$ have been examined in step P5, those that were found to be blocked appear on a stack, starting at $S$. Explain how to delete them. *Caution:* The problem might become unsolvable when an option goes away.

**222.** *[22]* Before item $i$ is deleted in step P7, it should be removed from every option that contains $S$, by changing the corresponding node into a spacer. All options that involve $i$ but not $S$ should also be deleted. Spell out the low-level details of this process.

<!-- [Vol. 4B | Book Page 152 | PDF Page 172] -->
<a id="page-152"></a>

**223.** *[20]* Implement the output phase of Algorithm P (step P10).

▶ **224.** *[M21]* Construct an exact cover problem with $O(n)$ options that causes Algorithm P to perform $n$ rounds of reduction (that is, it executes step P2 $n$ times).

**225.** *[21]* Why does Algorithm P remove 235 options in the $6 \times 10$ pentomino problem, but only 151 options in the "one-sided" $6 \times 15$ case?

**226.** *[M20]* Assume that $a_1 \dots a_{2n}$ is a Langford pairing, and let $a_k' = a_{2n+1-k}$ so that $a_1' \dots a_{2n}'$ is the reverse of $a_1 \dots a_{2n}$. Are there any obvious relations between the sums
$$\Sigma_1 = \sum_{k=1}^{2n} k a_k,\quad \Sigma_1' = \sum_{k=1}^{2n} k a_k',\quad \Sigma_2 = \sum_{k=1}^{2n} k^2 a_k,\quad \Sigma_2' = \sum_{k=1}^{2n} k^2 a_k'\text{?}$$
What about the analogous sums $S = \sum_{k=1}^{2n} k a_k^2$ and $S' = \sum_{k=1}^{2n} k (a_k')^2$?

**227.** *[10]* What cost should be assigned to option (16), to minimize (a) $\Sigma_2$? (b) $S$?

**228.** *[M30]* The Langford pairings for $n = 16$ that minimize $\Sigma_2$ turn out to be precisely the 12,016 pairings that minimize $\Sigma_1$; and their reversals turn out to be precisely the 12,016 pairings that *maximize* both $\Sigma_2$ and $\Sigma_1$. Is this surprising, or what?

▶ **229.** *[25]* What Langford pairings for $n = 16$ are lexicographically smallest and largest?

**230.** *[20]* Explain how Algorithm $\text{X}^\$$, which *minimizes* the sum of option costs, can also be used to *maximize* that sum, in problems like that of Fig. 74.

**231.** *[21]* What's the maximum $\text{SCRABBLE}^{\circledR}$-like score you can achieve by filling the grid below with 4-letter and 5-letter words that all are among the (a) 1000 (b) 2000 (c) 3000 most common words of English having that many letters?

![Exercise 231 Scrabble-like grid and letter values](../../assets/vol4b/ex_7_2_2_1_231.png)

For example, $\texttt{WATCH}|\texttt{AGILE}|\texttt{RADAR}|\texttt{TREND}$ scores $26 + 10 + 7 + 18 + 14 + 9 + 5 + 7 + 24$ points.

**232.** *[20]* The costs supplied to Algorithm $\text{X}^\$$ must be nonnegative integers; but $d(i, j)$ in the 16 queens problem of Fig. 74 is never an integer. Is it OK to use $\$\lfloor d(i, j) \rfloor$ instead of $\$d(i, j)$ for the cost of placing a queen in cell $(i, j)$?

**233.** *[20]* Minimize and maximize the *product* of the 16 queen distances, not the sum.

**234.** *[M20]* What is the minimum-cost placement of $n$ nonattacking queens when the cost of a queen in cell $(i, j)$ is $\$d(i, j)^2$, the *square* of its distance from the center?

▶ **235.** *[21]* Solve the problem of Fig. 74 using the (integer) costs $\$4d(i, j)^4$.

▶ **236.** *[M41]* When the cost of a queen in cell $(i, j)$ is $\$d(i, j)^N$, for larger and larger values of $N$, the minimum-cost solutions to the $n$ queens problem eventually converge to a fixed pattern. And those "ultimate" solutions turn out to be quite attractive—indeed, this family of solutions is arguably the most beautiful of all! For example, the case $n = 16$, illustrated here, can actually be discovered by hand, with a few moments of concentrated thought. Notice that it is doubly symmetric and nicely "rounded."

Discover such optimum placements for as many $n$ as you can (*not* by hand).

![Exercise 236 optimum 16-queens placement](../../assets/vol4b/ex_7_2_2_1_236.png)

▶ **237.** *[M21]* True or false: Two solutions to the text's prime square problem cannot have the same product unless they are transposes of each other.

<!-- [Vol. 4B | Book Page 153 | PDF Page 173] -->
<a id="page-153"></a>

**238.** *[24]* Find $3 \times n$ arrays filled with distinct 3-digit and $n$-digit primes, for $3 \le n \le 7$, having the minimum and maximum possible product.

▶ **239.** *[M27]* Given a family $\{S_1, \dots, S_m\}$ of subsets of $\{1, \dots, n\}$, together with positive weights $(w_1, \dots, w_m)$, the *optimum set cover* problem asks for a minimum-weight way to cover $\{1, \dots, n\}$ with a union of $S_j$'s. Formulate this problem as an *optimum exact cover* problem, suitable for solution by Algorithm $\text{X}^\$$. *Hint:* Maximize the weight of all sets that do *not* participate in the cover.

**240.** *[16]* What usable 6-state options include $\texttt{MT}$ and $\texttt{TX}$ in the USA-partition problem?

**241.** *[21]* Does preprocessing by Algorithm P remove the useless option (114)?

▶ **242.** *[M23]* Extend the algorithm of exercise 7.2.2–78 so that it visits only subgraphs that don't cut off connected regions whose size isn't a sum of integers in $[L \mathinner{\ldotp\ldotp} U)$.

**243.** *[M20]* Assume that every item $i$ of an XCC problem has been given a *weight* $w_i$, and that every solution to the problem involves exactly $d$ options. If the cost of every option is $\$(x^2)$, where $x$ is the sum of the option's weights, prove that every minimum-cost solution also minimizes $\sum_{k=1}^d (x_k - r)^2$, for any given real number $r$.

**244.** *[M21]* The induced subgraphs $G|U$ of a graph or digraph $G$ have an *interior cost*, defined to be the number of ordered pairs of vertices in $U$ that are *not* adjacent. For example, the interior cost of option (114) is 20, which is the maximum possible for six connected vertices of an undirected graph.

Consider any exact cover problem whose items are the vertices of $G$, and whose options all contain exactly $t$ items. True or false: A solution that minimizes the sum of the interior costs also minimizes the sum of the exterior costs, as defined in the text.

**245.** *[23]* Augment the USA graph by adding a 49th vertex, $\texttt{DC}$, adjacent to $\texttt{MD}$ and $\texttt{VA}$. Partition this graph into seven connected components, (a) all of size 7, removing as few edges as possible; (b) of any size, equalizing their populations as much as possible.

**246.** *[22]* The left-hand graph partition in (116) has a bizarre component that connects $\texttt{AZ}$ with $\texttt{ND}$ and $\texttt{OK}$, without going through $\texttt{NM}$, $\texttt{CO}$, or $\texttt{UT}$. Would we obtain more reasonable-looking solutions if we kept the same options, but minimized the exterior costs instead of the squared populations? (That is, on the left we'd consider the 34,111 options with population in $[37 \mathinner{\ldotp\ldotp} 39]$ million, plus two options that include New York, New England, and possibly New Jersey. The options of the right-hand example would again be the connected subsets with population in $[50.5 \mathinner{\ldotp\ldotp} 51.5]$ million.)

Consider also minimizing the *interior* costs, as defined in exercise 244.

**247.** *[23]* Specify step $\text{C1}^\$$, which takes the place of step C1 when Algorithm C is extended to Algorithm $\text{C}^\$$. Modify the given option costs, if necessary, by assigning a "tax" to each primary item and reducing each option's cost by the sum of the taxes on its items. These new costs should be nonnegative; and every primary item should belong to at least one option whose cost is now zero. Be sure to obey condition (118).

**248.** *[22]* Let $\vartheta = T - C_l$ in step $\text{C3}^\$$, where $T$ is the current cutoff threshold and $C_l$ is the cost of the current partial solution on levels less than $l$. Explain how to choose an active item $i$ that probably belongs to the fewest options of cost $< \vartheta$. Instead of taking the time to make a complete search, assume conservatively that there are $\texttt{LEN}(i)$ such items, after verifying that item $i$ has at least $L$ of them, where $L$ is a parameter.

**249.** *[21]* A set of $dk$ costs, with $0 \le c_1 \le c_2 \le \dots \le c_{dk}$, is said to be bad if $c_k + c_{2k} + \dots + c_{dk} \ge \theta$. Design an "online algorithm" that identifies a bad set as quickly as possible, when the costs are learned one by one in arbitrary order.

<!-- [Vol. 4B | Book Page 154 | PDF Page 174] -->
<a id="page-154"></a>

For example, suppose $d = 6$, $k = 2$, and $\theta = 16$. If costs appear in the order $(3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8)$, your algorithm should stop after seeing the 2.

**250.** *[21]* Users of Algorithm $\text{C}^\$$ are allowed to supply hints that speed up the computation, by specifying (i) a set $Z$ of characters, such that every element of $Z$ is the first character of exactly one primary item in every option; also (ii) a number $z > 0$, meaning that every option contains exactly $z$ primary items whose names *don't* begin with a character in $Z$. (For example, $Z = \{p, r, c, b\}$ in the sudoku options (30); $z = 1$ in options (110). In the options (16) for Langford pairs, we could change the name of each numeric item $i$ to '$!i$', then let $Z = \{!\}$ and $z = 2$.) Explain how to use these hints to supply an early-cutoff test at the beginning of step $\text{C3}^\$$, as explained in the text.

**251.** *[18]* If a given problem is solvable, when does Algorithm Z first discover that fact?

▶ **252.** *[20]* Algorithm Z produces the ZDD (120) from the options (121) if step Z3 simply chooses the leftmost item $i_1 = \texttt{RLINK}(0)$ instead of using the MRV heuristic. What ZDD would have been obtained if the method of exercise 9 had been used instead?

▶ **253.** *[21]* Extend Algorithm Z so that it reports the total number of solutions.

▶ **254.** *[28]* The signature $\sigma$ computed by Algorithm Z in step Z2 is supposed to characterize the current subproblem completely. It contains one bit for each primary item, indicating whether or not that item still needs to be covered.
- **a)** Explain why one bit isn't sufficient for secondary items with colors.
- **b)** Suggest a good way to implement the computation of $\sigma$.
- **c)** Algorithm C uses the operations $\text{hide}'$ and $\text{unhide}'$ in (50)–(57), in order to avoid unnecessary accesses to memory in nodes for secondary items. Explain why Algorithm Z does not want to use those optimizations. *Hint:* Algorithm Z needs to know whether the option list for a secondary item is empty.
- **d)** When the list for item $i$ is purified, its options of the wrong color are removed from other lists. But they *remain* on list $i$, in order to be unpurified later. How then can Algorithm Z know when list $i$ is no longer relevant to the current subproblem?

**255.** *[HM29]* Express the exact number of updates made by Algorithm Z when it finds the perfect matchings of $K_N$, as well as the exact number of ZDD nodes produced, in terms of Fibonacci numbers. *Hint:* See exercise 193.

▶ **256.** *[M23]* What is the behavior of Algorithm Z when it is asked to find all perfect matchings of the "bizarre" graph (89)?

▶ **257.** *[21]* How does Algorithm Z do on the "extreme" exact cover problem, with $n$ items and $2^n - 1$ options? (See the discussion preceding (82).)
- **a)** What signatures are formed in step Z2?
- **b)** Draw the schematic ZDD, analogous to (123), when $n = 4$.

**258.** *[HM21]* How many updates does Algorithm Z perform, in that extreme problem?

**259.** *[M25]* Exercise 196 analyzes the behavior of Algorithm X on the bounded permutation problem defined by $a_1 \dots a_n$. Show that Algorithm Z is considerably faster, by determining the number of memos, ZDD nodes, and updates when $a_1 a_2 \dots a_{n-1} a_n$ is (a) $n\ n \dots n\ n$ [with $n!$ solutions]; (b) $2\ 3 \dots n\ n$ [with $2^{n-1}$ solutions]. Assume that the items are $X_1$, $X_2$, $\dots$, $X_n$, $Y_1$, $Y_2$, $\dots$, $Y_n$, in that order.

**260.** *[M21]* Exercises 14 and 201 are bipartite matching problems related to choosing seats at a circular table. Test Algorithm Z empirically on those problems, and show that it solves the latter in linear time (despite exponentially many solutions).

<!-- [Vol. 4B | Book Page 155 | PDF Page 175] -->
<a id="page-155"></a>

▶ **261.** *[23]* Let $G$ be a directed acyclic graph, with source vertices $S$ and sink vertices $T$.
- **a)** Use Algorithm C (or Z) to find all sets of $m$ vertex-disjoint paths from $S$ to $T$.
- **b)** Also find all such sets of paths from $s_k$ to $t_k$ for $1 \le k \le m$, given $s_k$ and $t_k$.
- **c)** Apply (a) to find all sets of $n - 1$ disjoint paths that enter an $n \times n$ square at the north or east edge, proceed by south and/or west steps, and exit at the south or west edge, avoiding the corners. (A random $16 \times 16$ example is shown.)

![Exercise 261 disjoint paths in a square and knight paths](../../assets/vol4b/ex_7_2_2_1_261.png)

- **d)** Apply (b) to find all vertex-disjoint, downward paths of eight knights that start on the top row of a chessboard and end on the bottom row in reverse order.

▶ **262.** *[M23]* One of the advantages of Algorithm Z is that a ZDD allows us to generate *uniformly random solutions*. (See the remarks following 7.1.4–(13).)
- **a)** Determine the number of ZDD nodes output by Algorithm Z for the set of all domino tilings of $S_n$, where $S_n$ is the shape obtained after right triangles of side 7 have been removed from each corner of a $16 \times n$ rectangle:

![Exercise 262a domino tilings of Sn](../../assets/vol4b/ex_7_2_2_1_262a.png)

  How many tilings are possible for $S_{16}$ (the Aztec diamond of order 8)? For $S_{32}$?
- **b)** Similarly, determine the ZDD size for the family of all diamond tilings of $T_n$—the grid $\textit{simplex}(n + 16, n + 8, 16, n + 8, 0, 0, 0)$, a hexagon of sides $(8, 8, n, 8, 8, n)$:

![Exercise 262b diamond tilings of Tn](../../assets/vol4b/ex_7_2_2_1_262b.png)

**263.** *[24]* Compare the time and space requirements of Algorithms C and Z when they are applied to (a) the 16 queens problem; (b) pentominoes, as in exercises 271 and 274; (c) MacMahon's triangle problem, as in exercise 126; (d) the generalized de Bruijn sequences of exercise 95; (e) the "right word stair" problem of exercise 90; (f) the $6 \times 6$ "word search" problem of exercise 105; (g) the kakuro problem in exercise 431.

**264.** *[M21]* Suppose step Z3 always chooses the first active item $i = \texttt{RLINK}(0)$, instead of using the MRV heuristic, unless some other active item has $\texttt{LEN}(i) = 0$. Prove that Algorithm Z will then output an *ordered* ZDD.

▶ **265.** *[22]* Prove that Algorithm Z will never produce identical ZDD nodes $(\bar{o}_i \mathbin{?} l_i : h_i) = (\bar{o}_j \mathbin{?} l_j : h_j)$ for $i \ne j$, if all items are primary. But secondary items *can* cause duplicates.
