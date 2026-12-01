<!-- [Vol. 4B | Book Page 317 | PDF Page 337] -->
<a id="page-317"></a>

variables, the proximity to Horn clauses, etc. Samples could quickly be taken to estimate how many unit propagations occur at levels $1$, $4$, $16$, $64$, $256$, and how many decisions are needed before reaching a conflict. Based on these numbers, and experience with the performance of the other solvers on the previous year's benchmarks, `SATzilla` was trained to select the algorithm that appeared most likely to succeed. This "portfolio" approach, which tunes itself nicely to the characteristics of vastly different sets of clauses, has continued to dominate the international competitions ever since. Of course portfolio solvers rely on the existence of "real" solvers, invented independently and bug-free, which shine with respect to particular classes of problems. And of course the winner of competitions may not be the best actual system for practical use. [See L. Xu, F. Hutter, H. H. Hoos, and K. Leyton-Brown, *J. Artificial Intelligence Research* **32** (2008), 565–606; *LNCS* **7317** (2012), 228–241; *CACM* **57**, 5 (May 2014), 98–107.]

Historical notes about details of the algorithms, and about important related techniques such as preprocessing and encoding, have already been discussed above as the algorithms and techniques were described.

One recurring theme appears to be that the behavior of SAT solvers is full of surprises: Some of the most important improvements have been introduced for what has turned out to be the wrong reasons, and a theoretical understanding is still far from adequate.

[The next future breakthrough might come from "variable learning," as suggested by Tseytin's idea of extended resolution: Just as clause learning increases the number of clauses, $m$, we might find good ways to increase the number of variables, $n$. The subject seems to be far from fully explored.]

## EXERCISES

**1.** [*10*] What are the shortest (a) satisfiable (b) unsatisfiable sets of clauses?

**2.** [*20*] Travelers to the remote planet Pincus have reported that all the healthy natives like to dance, unless they're lazy. The lazy nondancers are happy, and so are the healthy dancers. The happy nondancers are healthy; but natives who are lazy and healthy aren't happy. Although the unhappy, unhealthy ones are always lazy, the lazy dancers are healthy. What can we conclude about Pincusians, based on these reports?

**3.** [*M21*] Exactly how many clauses are in $\textit{waerden}(j, k; n)$?

**4.** [*22*] Show that the $32$ constraints of $\textit{waerden}(3, 3; 9)$ in $(9)$ remain unsatisfiable even if up to four of them are removed.

**5.** [*M46*] Is $W(3, k) = \Theta(k^2)$?

**► 6.** [*HM37*] Use the Local Lemma to show that $W(3, k) = \Omega\bigl(k^2 / (\log k)^3\bigr)$.

**7.** [*21*] Can one satisfy the clauses $\{(x_i \vee x_{i+2^d} \vee x_{i+2^{d+1}}) \mid 1 \le i \le n - 2^{d+1},\, d \ge 0\} \cup \{(\bar{x}_i \vee \bar{x}_{i+2^d} \vee \bar{x}_{i+2^{d+1}}) \mid 1 \le i \le n - 2^{d+1},\, d \ge 0\}$?

**► 8.** [*20*] Define clauses $\textit{waerden}(k_0, k_1, \ldots, k_{b-1}; n)$ that are satisfiable if and only if $n < W(k_0, k_1, \ldots, k_{b-1})$.

**9.** [*24*] Determine the value of $W(2, 2, k)$ for all $k \ge 0$. *Hint:* Consider $k \bmod 6$.

**► 10.** [*21*] Show that every satisfiability problem with $m$ clauses and $n$ variables can be transformed into an equivalent monotonic problem with $m + n$ clauses and $2n$ variables,

<!-- [Vol. 4B | Book Page 318 | PDF Page 338] -->
<a id="page-318"></a>

in which the first $m$ clauses have only negative literals, and the last $n$ clauses are binary with two positive literals.

**11.** [*27*] (M. Tsimelzon, 1994.) Show that a general 3SAT problem with clauses $\{C_1, \ldots, C_m\}$ and variables $\{1, \ldots, n\}$ can be reduced to a 3D matching problem of size $10m$ that involves the following cleverly designed triples:

Each clause $C_j$ corresponds to $3 \times 10$ vertices, namely $lj$, $\bar{l}j$, $|l|j'$, and $|l|j''$ for each $l \in C_j$, together with $wj$, $xj$, $yj$, and $zj$, and also $j'k$ and $j''k$ for $1 \le k \le 7$. If $i$ or $\bar{i}$ occurs in $t$ clauses $C_{j_1}$, $\ldots$, $C_{j_t}$, there are $t$ "true" triples $\{ij_k, ij_k', ij_k''\}$ and $t$ "false" triples $\{\bar{i}j_k, ij_k', ij_{1+(k \bmod t)}''\}$, for $1 \le k \le t$. Each clause $C_j = (l_1 \vee l_2 \vee l_3)$ also spawns three "satisfiability" triples $\{\bar{l}_1 j, j'1, j''1\}$, $\{\bar{l}_2 j, j'1, j''2\}$, $\{\bar{l}_3 j, j'1, j''3\}$; six "filler" triples $\{l_1 j, j'2, j''1\}$, $\{\bar{l}_1 j, j'3, j''1\}$, $\{l_2 j, j'4, j''2\}$, $\{\bar{l}_2 j, j'5, j''2\}$, $\{l_3 j, j'6, j''3\}$, $\{\bar{l}_3 j, j'7, j''3\}$; and twelve "gadget" triples $\{wj, j'2, j''4\}$, $\{wj, j'4, j''4\}$, $\{wj, j'6, j''4\}$, $\{xj, j'2, j''5\}$, $\{xj, j'5, j''5\}$, $\{xj, j'7, j''5\}$, $\{yj, j'3, j''6\}$, $\{yj, j'4, j''6\}$, $\{yj, j'7, j''6\}$, $\{zj, j'3, j''7\}$, $\{zj, j'5, j''7\}$, $\{zj, j'6, j''7\}$. Thus there are $27m$ triples altogether.

For example, Rivest's satisfiability problem $(6)$ leads to a 3D matching problem with $216$ triples on $240$ vertices; the triples that involve vertices $18$ and $\bar{1}8$ are $\{18, 18', 18''\}$, $\{\bar{1}8, 18', 11''\}$, $\{\bar{1}8, 8'1, 8''2\}$, $\{18, 8'4, 8''2\}$, $\{\bar{1}8, 8'5, 8''2\}$.

**12.** [*21*] (M. J. H. Heule.) Simplify $(13)$ by exploiting the identity
$$
S_{\le 1}(y_1, \ldots, y_p) = \exists t\,\bigl(S_{\le 1}(y_1, \ldots, y_j, t) \wedge S_{\le 1}(\bar{t}, y_{j+1}, \ldots, y_p)\bigr).
$$

**13.** [*24*] Exercise 7.2.2.1–15 defines an exact cover problem that corresponds to Langford pairs of order $n$.
- a) What are the constraints analogous to $(12)$ when $n = 4$?
- b) Show that there's a simple way to avoid duplicate binary clauses such as those in $(14)$, whenever an exact cover problem is converted to clauses using $(13)$.
- c) Describe the corresponding clauses $\textit{langford}(4)$ and $\textit{langford}'(4)$.

**14.** [*22*] Explain why the clauses $(17)$ might help a SAT solver to color a graph.

**15.** [*24*] By comparing the McGregor graph of order $10$ in Fig. 76 with the McGregor graph of order $3$ shown here, give a precise definition of the vertices and edges of the McGregor graph whose order is a given number $n \ge 3$. Exactly how many vertices and edges are present in this graph, as a function of $n$?

![McGregor graph of order 3](../../assets/vol4b/ex_07_2_2_2_ex15_mcgregor3.png)

**16.** [*21*] Do McGregor graphs have cliques of size $4$?

**17.** [*26*] Let $f(n)$ and $g(n)$ be the smallest and largest values of $r$ such that McGregor's graph of order $n$ can be $4$-colored, and such that some color appears exactly $r$ times. Use a SAT solver to find as many values of $f(n)$ and $g(n)$ as you can.

**► 18.** [*28*] By examining the colorings found in exercise 17, define an explicit way to $4$-color a McGregor graph of *arbitrary* order $n$, in such a way that one of the colors is used at most $\frac{5}{6}n$ times. *Hint:* The construction depends on the value of $n \bmod 6$.

**► 19.** [*29*] Continuing exercise 17, let $h(n)$ be the largest number of regions that can be given two colors simultaneously (without using the clauses $(17)$). Investigate $h(n)$.

**20.** [*40*] In exactly how many ways can McGregor's map (Fig. 76) be four-colored?

**21.** [*22*] Use a SAT solver to find a minimum-size *kernel* in the graph of Fig. 76.

**22.** [*20*] Color the graph $\overline{C_5 \boxtimes C_5}$ with the fewest colors. (Two vertices of this graph can receive the same color if and only if they are a king move apart in a $5 \times 5$ torus.)

<!-- [Vol. 4B | Book Page 319 | PDF Page 339] -->
<a id="page-319"></a>

**23.** [*20*] Compare the clauses $(18)$ and $(19)$ to $(20)$ and $(21)$ in the case $n = 7$, $r = 4$.

**► 24.** [*M34*] The clauses obtained from $(20)$ and $(21)$ in the previous exercise can be simplified, because we can remove the two that contain the pure literal $b_1^2$.
- a) Prove that the literal $b_1^2$ is *always* pure in $(20)$ and $(21)$, when $r > n/2$.
- b) Show that $b_1^2$ might also be pure in some cases when $r < n/2$.
- c) The clauses obtained from $(20)$ and $(21)$ have *many* pure literals $b_j^k$ when $r$ has its maximum value $n - 1$. Furthermore, their removal makes other literals pure. How many clauses will remain in this case after all pure literals have been eliminated?
- d) Show that the complete binary tree with $n \ge 2$ leaves is obtained from complete binary trees with $n'$ and $n'' = n - n'$ leaves, where either $n'$ or $n''$ is a power of $2$.
- e) Let $a(n, r)$ and $c(n, r)$ be respectively the number of auxiliary variables $b_j^k$ and the total number of clauses that remain after all of the pure auxiliary literals have been removed from $(20)$ and $(21)$. What are $a(2^k, 2^{k-1})$ and $c(2^k, 2^{k-1})$?
- f) Prove that $a(n, r) = a(n, n'') = a(n, n')$ for $n'' \le r \le n'$, and this common value is $\max_{1 \le r < n} a(n, r)$. Also $a(n, r) = a(n, n - r)$; and $c(n, r) \ge c(n, n - r)$ if $r \le n/2$.

**25.** [*21*] Show that $(18)$–$(19)$ and $(20)$–$(21)$ are equally effective when $r = 2$.

**26.** [*22*] Prove that Sinz's clauses $(18)$ and $(19)$ enforce the cardinality constraint $x_1 + \cdots + x_n \le r$. *Hint:* Show that they imply $s_j^k = 1$ whenever $x_1 + \cdots + x_{j+k-1} \ge k$.

**27.** [*20*] Similarly, prove the correctness of Bailleux and Boufkhad's $(20)$ and $(21)$. *Hint:* They imply $b_j^k = 1$ whenever the leaves below node $k$ contain $j$ or more $1$s.

**► 28.** [*20*] What clauses result from $(18)$ and $(19)$ when we want to ensure that $x_1 + \cdots + x_n \ge 1$? (This special case converts arbitrary clauses into 3SAT clauses.)

**► 29.** [*20*] Instead of the single constraint $x_1 + \cdots + x_n \le r$, suppose we wish to impose a sequence of constraints $x_1 + \cdots + x_i \le r_i$ for $1 \le i \le n$. Can this be done nicely with additional clauses and auxiliary variables?

**► 30.** [*22*] If auxiliary variables $s_j^k$ are used as in $(18)$ and $(19)$ to make $x_1 + \cdots + x_n \le r$, while $s_j^{\prime k}$ are used to make $\bar{x}_1 + \cdots + \bar{x}_n \le n - r$, show that we may unify them by taking $s_k^{\prime j} = \overline{s_j^k}$, for $1 \le j \le n - r$, $1 \le k \le r$. Can $(20)$ and $(21)$ be similarly unified?

**► 31.** [*28*] Let $F_t(r)$ be the smallest $n$ for which there is a bit vector $x_1 \ldots x_n$ with $x_1 + \cdots + x_n = r$ and with no $t$ equally spaced $1$s. For example, $F_3(12) = 30$ because of the unique solution $101100011010000000010110001101$. Discuss how $F_t(r)$ might be computed efficiently with the help of a SAT solver.

**32.** [*15*] A *list coloring* is a graph coloring in which $v$'s color belongs to a given set $L(v)$, for each vertex $v$. Represent list coloring as a SAT problem.

**33.** [*21*] A *double coloring* of a graph is an assignment of two distinct colors to every vertex in such a way that neighboring vertices share no common colors. Similarly, a $q$-tuple coloring assigns $q$ distinct colors to each vertex. Find double and triple colorings of the cycle graphs $C_5$, $C_7$, $C_9$, $\ldots$, using as few colors as possible.

**34.** [*HM26*] The *fractional coloring number* $\chi^*(G)$ of a graph $G$ is defined to be the minimum ratio $p/q$ for which $G$ has a $q$-tuple coloring that uses $p$ colors.
- a) Prove that $\chi^*(G) \le \chi(G)$, and show that equality holds in McGregor's graphs.
- b) Let $S_1$, $\ldots$, $S_N$ be all the independent subsets of $G$'s vertices. Show that
$$
\chi^*(G) = \min_{\lambda_1, \ldots, \lambda_N \ge 0} \bigl\{\lambda_1 + \cdots + \lambda_N \bigm| \textstyle\sum_{j=1}^N \lambda_j [v \in S_j] = 1 \text{ for all vertices } v\bigr\}.
$$
(This is a fractional exact cover problem.)

<!-- [Vol. 4B | Book Page 320 | PDF Page 340] -->
<a id="page-320"></a>

- c) What is the fractional coloring number $\chi^*(C_n)$ of the cycle graph $C_n$?
- d) Consider the following greedy algorithm for coloring $G$: Set $k \leftarrow 0$ and $G_0 \leftarrow G$; while $G_k$ is nonempty, set $k \leftarrow k + 1$ and $G_k \leftarrow G_{k-1} \setminus C_k$, where $C_k$ is a maximum independent set of $G_{k-1}$. Prove that $k \le H_{\alpha(G)} \chi^*(G)$, where $\alpha(G)$ is the size of $G$'s largest independent set; hence $\chi(G)/\chi^*(G) \le H_{\alpha(G)} = O(\log n)$. *Hint:* Let $t_v = 1/|C_i|$ if $v \in C_i$, and show that $\sum_{v \in S} t_v \le H_{|S|}$ whenever $S$ is an independent set.

**35.** [*22*] Determine $\chi^*(G)$ when $G$ is (a) the graph of the contiguous United States (see 7.2.2.1–(113)); (b) the graph of exercise 22.

**► 36.** [*22*] A *radio coloring* of a graph, also known as an $L(2, 1)$ labeling, is an assignment of integer colors to vertices so that the colors of $u$ and $v$ differ by at least $2$ when $u \text{---} v$, and by at least $1$ when $u$ and $v$ have a common neighbor. (This notion, introduced by Fred Roberts in 1988, was motivated by the problem of assigning channels to radio transmitters, without interference from "close" transmitters and without strong interference from "very close" transmitters.) Find a radio coloring of McGregor's graph, Fig. 76, that uses only $16$ consecutive colors.

**37.** [*20*] Find an optimum radio coloring of the contiguous USA graph, 7.2.2.1–(113).

**38.** [*M25*] How many consecutive colors are needed for a radio coloring of (a) the $n \times n$ square grid $P_n \mathbin{\square} P_n$? (b) the vertices $\{(x, y, z) \mid x, y, z \ge 0,\, x + y + z = n\}$, which form a triangular grid with $n + 1$ vertices on each side?

**39.** [*M46*] Find an optimum radio coloring of the $n$-cube, for some value of $n > 6$.

**40.** [*01*] Is the factorization problem $(22)$ unsatisfiable whenever $z$ is a prime number?

**41.** [*M21*] Determine the number of Boolean operations $\wedge$, $\vee$, $\oplus$ needed to multiply $m$-bit numbers by $n$-bit numbers with Dadda's scheme, when $2 \le m \le n$.

**42.** [*21*] Tseytin encoding analogous to $(24)$ can be devised also for ternary operations, without introducing any additional variables besides those of the function being encoded. Illustrate this principle by encoding the basic operations $x \leftarrow t \oplus u \oplus v$ and $y \leftarrow \langle tuv \rangle$ of a full adder directly, instead of composing them from $\oplus$, $\wedge$, and $\vee$.

**► 43.** [*21*] For which integers $n \ge 2$ do there exist odd palindromic binary numbers $x = (x_n \ldots x_1)_2 = (x_1 \ldots x_n)_2$ and $y = (y_n \ldots y_1)_2 = (y_1 \ldots y_n)_2$ such that their product $xy = (z_{2n} \ldots z_1)_2 = (z_1 \ldots z_{2n})_2$ is also palindromic?

**► 44.** [*30*] (*Maximum ones.*) Find the largest possible value of $\nu x + \nu y + \nu(xy)$, namely the greatest total number of $1$ bits, over all multiplications of $32$-bit binary $x$ and $y$.

**45.** [*20*] Specify clauses that constrain $(z_t \ldots z_1)_2$ to be a perfect square.

**46.** [*30*] Find the largest perfect square less than $2^{100}$ that is a binary palindrome.

**► 47.** [*20*] Suppose a circuit such as Fig. 77 has $m$ outputs and $n$ inputs, with $g$ gates that transform two signals into one and $h$ gates that transform one signal into two. Find a relation between $g$ and $h$, by expressing the total number of wires in two ways.

**48.** [*20*] The small circuit shown here has three inputs, three XOR gates, one fanout gate, eight wires, and one output. Which single-stuck-at faults are detected by each of the eight test patterns $pqr$?

![Small XOR circuit with inputs p, q, r and output z](../../assets/vol4b/ex_07_2_2_2_ex48_circuit.png)

**49.** [*24*] Write a program that determines exactly which of the $100$ single-stuck-at faults of the circuit in Fig. 77 are detected by each of the $32$ possible input patterns. Also find all the minimum sets of test patterns that will discover every such fault (unless it's not detectable).

<!-- [Vol. 4B | Book Page 321 | PDF Page 341] -->
<a id="page-321"></a>

**50.** [*24*] Demonstrate Larrabee's method of representing stuck-at faults by describing the clauses that characterize test patterns for the fault "$x_2^1$ stuck at $1$" in Fig. 77. (This is the wire that splits off of $x_2$ and feeds into $x_2^3$ and $x_2^4$, then to $b_2$ and $b_3$; see Table 1.)

**51.** [*40*] Study the behavior of SAT solvers on the problem of finding a small number of test patterns for all of the detectable single-stuck-at faults of the circuit $\textit{prod}(32, 32)$. Can a complete set of patterns for this large circuit be discovered "automatically" (without relying on number theory)?

**52.** [*15*] What clauses correspond to $(29)$ and $(30)$ when the *second* case on the left of Table 2, $f(1, 0, 1, 0, \ldots, 1) = 1$, is taken into account?

**► 53.** [*M20*] The numbers in Table 2 are definitely nonrandom. Can you see why?

**► 54.** [*23*] Extend Table 2 using the rule in the previous exercise. How many rows are needed before $f(x)$ has no $M$-term representation in DNF, when $M = 3$, $4$, and $5$?

**55.** [*21*] Find an equation analogous to $(27)$ that is consistent with Table 2 and has every variable complemented. (Thus the resulting function is monotone decreasing.)

**► 56.** [*22*] Equation $(27)$ exhibits a function matching Table 2 that depends on only $8$ of the $20$ variables. Use a SAT solver to show that we can actually find a suitable $f$ that depends on only *five* of the $x_j$.

**► 57.** [*29*] Combining the previous exercise with the methods of Section 7.1.2, exhibit a function $f$ for Table 2 that can be evaluated with only six Boolean operations(!).

**► 58.** [*20*] Discuss adding the clauses $\bar{p}_{i,j} \vee \bar{q}_{i,j}$ to $(29)$, $(30)$, and $(31)$.

**59.** [*M20*] Compute the exact probability that $\hat{f}(x)$ in $(32)$ differs from $f(x)$ in $(27)$.

**60.** [*24*] Experiment with the problem of learning $f(x)$ in $(27)$ from training sets of sizes $32$ and $64$. Use a SAT solver to find a conjectured function, $\hat{f}(x)$; then use BDD methods to determine the probability that this $\hat{f}(x)$ differs from $f(x)$ for random $x$.

**61.** [*20*] Explain how to test when a set of clauses generated from a training set via $(29)$–$(31)$ is satisfiable only by the function $f(x)$ in $(27)$.

**62.** [*23*] Try to learn a secret small-DNF function with $N$-bit training sets $x^{(0)}$, $x^{(1)}$, $x^{(2)}$, $\ldots$, where $x^{(0)}$ is random but each bit of $x^{(k)} \oplus x^{(k-1)}$ for $k > 0$ is $1$ with probability $p$. (Thus, if $p$ is small, successive data points will tend to be near each other.) Do such sets turn out to be more efficient in practice than the purely random ones that arise for $p = 1/2$?

**► 63.** [*20*] Given an $n$-network $\alpha = [i_1 : j_1][i_2 : j_2] \ldots [i_r : j_r]$, as defined in the exercises for Section 5.3.4, explain how to use a SAT solver to test whether or not $\alpha$ is a sorting network. *Hint:* Use Theorem 5.3.4Z.

**64.** [*26*] The exact minimum time $\hat{T}(n)$ of a sorting network for $n$ elements is a famous unsolved problem, and the fact that $\hat{T}(9) = 7$ was first established in 1987 by running a highly optimized program for many hours on a Cray 2 supercomputer.

Show that this result can now be proved with a SAT solver in less than a second(!).

**► 65.** [*28*] Describe encodings of the Life transition function $(35)$ into clauses.
- a) Use only the variables $x_{ij}'$ and $x_{ij}$.
- b) Use auxiliary variables as in the Bailleux and Boufkhad encoding $(20)$–$(21)$, sharing intermediate results between neighboring cells as discussed in the text.

**66.** [*24*] Use a SAT solver to find short counterparts to Fig. 78 in which (a) $X_1 = \text{\textbf{\textsf{LIFE}}}$; (b) $X_2 = \text{\textbf{\textsf{LIFE}}}$. In each case $X_0$ should have the smallest possible number of live cells.

<!-- [Vol. 4B | Book Page 322 | PDF Page 342] -->
<a id="page-322"></a>

**67.** [*24*] Find a mobile chessboard path $X_0 \to X_1 \to \cdots \to X_{21}$ with no more than five cells alive in each $X_t$. (The glider in $(37)$ leaves the board after $X_{20}$.) How about $X_{22}$?

**68.** [*39*] Find a maximum-length mobile path in which $6$ to $10$ cells are always alive.

**69.** [*23*] Find all (a) still lifes and (b) oscillators of period $> 1$ that live in a $4 \times 4$ board.

**70.** [*21*] The live cells of an oscillator are divided into a *rotor* (those that change) and a *stator* (those that stay alive).
- a) Show that the rotor cannot be just a single cell.
- b) Find the smallest example of an oscillator whose rotor is $\square\square \leftrightarrow \blacksquare\blacksquare$.
- c) Similarly, find the smallest oscillators of period $3$ whose rotors have the following forms: ![Three period-3 rotor forms](../../assets/vol4b/ex_07_2_2_2_ex70c_rotors.png)

**► 71.** [*22*] When looking for sequences of Life transition on a square grid, an asymmetrical solution will appear in eight different forms, because the grid has eight different symmetries. Furthermore, an asymmetrical periodic solution will appear in $8r$ different forms, if $r$ is the length of the period.

Explain how to add further clauses so that essentially equivalent solutions will occur only once: Only "canonical forms" will satisfy the conditions.

**72.** [*28*] Oscillators of period $3$ are particularly intriguing, because Life seems so inherently binary.
- a) What are the smallest such oscillators (in terms of bounding box)?
- b) Find period-$3$ oscillators of sizes $9 \times n$ and $10 \times n$, with $n$ odd, that have "fourfold symmetry": The patterns are unchanged after left-right and/or up-down reflection. (Such patterns are not only pleasant to look at, they also are much easier to find, because we need only consider about one-fourth as many variables.)
- c) What period-$3$ oscillators with fourfold symmetry have the most possible live cells, on grids of sizes $15 \times 15$, $15 \times 16$, and $16 \times 16$?
- d) The period-$3$ oscillator shown here has another kind of four-way symmetry, because it's unchanged after $90^\circ$ rotation. (It was discovered in 1972 by Robert Wainwright, who called it "snake dance" because its stator involves four snakes.) What period-$3$ oscillators with $90^\circ$ symmetry have the most possible live cells, on grids of sizes $15 \times 15$ and $16 \times 16$?

![Robert Wainwright's "snake dance" period-3 oscillator](../../assets/vol4b/ex_07_2_2_2_ex72d_snakedance.png)

**► 73.** [*21*] (*Mobile flipflops.*) An oscillator of period $2$ is called a *flipflop*, and the Life patterns of mobile flipflops are particularly appealing: Each cell is either blank (dead at every time $t$) or type A (alive when $t$ is even) or type B (alive when $t$ is odd). Every nonblank cell (i) has exactly three neighbors of the other type, and (ii) doesn't have exactly two or three neighbors of the same type.
- a) The blank cells of a mobile flipflop also satisfy a special condition. What is it?
- b) Find a mobile flipflop on an $8 \times 8$ grid, with top row ![Top row BA / ABAB](../../assets/vol4b/ex_07_2_2_2_ex73b_toprow.png).
- c) Find patterns that are mobile flipflops on $m \times n$ toruses for various $m$ and $n$. (Thus, if replicated indefinitely, each one will tile the plane with an infinite mobile flipflop.) *Hint:* One solution has no blank cells whatsoever; another has blank cells like a checkerboard.

**74.** [*M28*] Continuing the previous exercise, prove that no nonblank cell of a finite mobile flipflop has more than one neighbor of its own type. (This fact greatly speeds up the search for finite mobile flipflops.) Can two type A cells be diagonally adjacent?

**75.** [*M22*] (Stephen Silver, 2000.) Show that a finite, mobile oscillator of period $p \ge 3$ must have some cell that is alive more than once during the cycle.

<!-- [Vol. 4B | Book Page 323 | PDF Page 343] -->
<a id="page-323"></a>

**76.** [*41*] Construct a mobile Life oscillator of period $3$.

**77.** [*20*] "Step $X_{-1}$," which precedes $X_0$ in $(38)$, has the glider configuration ![Glider configuration 1](../../assets/vol4b/ex_07_2_2_2_ex77_glider1.png) instead of ![Glider configuration 2](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png). What conditions on the still life $X_5$ will ensure that state $X_0$ is indeed reached? (We don't want digestion to begin prematurely.)

**78.** [*21*] Find a solution to the four-step eater problem in $(38)$ that works on a $7 \times n$ grid, for some $n$, instead of $8 \times 8$.

**79.** [*23*] What happens if the glider meets the eater of $(39)$ in its opposite phase (namely ![Glider in opposite phase](../../assets/vol4b/ex_07_2_2_2_ex79_glider3.png) instead of ![Glider in original phase](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png))?

**80.** [*21*] To counteract the problem in the previous exercise, find an eater that is symmetrical when reflected about a diagonal, so that it eats both ![Glider in opposite phase](../../assets/vol4b/ex_07_2_2_2_ex79_glider3.png) and ![Glider in original phase](../../assets/vol4b/ex_07_2_2_2_ex77_glider2.png). (You'll have to go larger than $8 \times 8$, and you'll have to wait longer for digestion.)

**81.** [*21*] Conway discovered a remarkable "spaceship," where $X_4$ is $X_0$ shifted up $2$:

![Conway's spaceship X0 -> ... -> X4](../../assets/vol4b/ex_07_2_2_2_ex81_spaceship.png)

Is there a left-right symmetrical still life that will eat such spaceships?

**► 82.** [*22*] (*Light speed.*) Imagine Life on an infinite plane, with all cells dead at time $0$ except in the lower left quadrant. More precisely, suppose $X_t = (x_{tij})$ is defined for all $t \ge 0$ and all integers $-\infty < i, j < +\infty$, and that $x_{0ij} = 0$ whenever $i > 0$ or $j > 0$.
- a) Prove that $x_{tij} = 0$ whenever $0 \le t < \max(i, j)$.
- b) Furthermore $x_{tij} = 0$ when $0 \le -i \le j$ and $0 \le t < i + 2j$.
- c) And $x_{tij} = 0$ for $0 \le t < 2i + 2j$, if $i \ge 0$ and $j \ge 0$. *Hint:* If $x_{tij} = 0$ whenever $i \ge -j$, prove that $x_{tij} = 0$ whenever $i > -j$.

**83.** [*21*] According to the previous exercise, the earliest possible time that cell $(i, j)$ can become alive, if all initial life is confined to the lower left quadrant of the plane, is at least
$$
f(i, j) = i[i \ge 0] + j[j \ge 0] + (i + j)[i + j \ge 0].
$$
For example, when $|i| \le 5$ and $|j| \le 5$ the values of $f(i, j)$ are shown at the right.
$$
\begin{array}{r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
5 & 6 & 7 & 8 & 9 & 10 & 12 & 14 & 16 & 18 & 20 \\
4 & 4 & 5 & 6 & 7 & 8 & 10 & 12 & 14 & 16 & 18 \\
3 & 3 & 3 & 4 & 5 & 6 & 8 & 10 & 12 & 14 & 16 \\
2 & 2 & 2 & 2 & 3 & 4 & 6 & 8 & 10 & 12 & 14 \\
1 & 1 & 1 & 1 & 1 & 2 & 4 & 6 & 8 & 10 & 12 \\
0 & 0 & 0 & 0 & 0 & 0 & 2 & 4 & 6 & 8 & 10 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 3 & 5 & 7 & 9 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 4 & 6 & 8 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 5 & 7 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 4 & 6 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 2 & 3 & 4 & 5
\end{array}
$$

Let $f^*(i, j)$ be the actual minimum time at which cell $(i, j)$ can be alive, for some such initial state. Devise a set of clauses by which a SAT solver can test whether or not $f^*(i_0, j_0) = f(i_0, j_0)$, given $i_0$ and $j_0$. (Such clauses make interesting benchmark tests.)

**84.** [*33*] Prove that $f^*(i, j) = f(i, j)$ in the following cases when $j > 0$: (a) $i = j$, $i = j + 1$, and $i = j - 1$. (b) $i = 0$ and $i = -1$. (c) $i = 1 - j$. (d) $i = j - 2$. (e) $i = -2$.

**► 85.** [*39*] A *Garden of Eden* is a state of Life that has no predecessor.
- a) If the pattern of $92$ cells illustrated here occurs anywhere within a bitmap $X$, verify that $X$ is a Garden of Eden. (The gray cells can be either dead or alive.)
- b) This "orphan" pattern, found with a SAT solver's help, is the smallest that is currently known. Can you imagine how it was discovered?

![Smallest known Garden of Eden orphan pattern](../../assets/vol4b/ex_07_2_2_2_ex85_garden.png)

**86.** [*M23*] How many Life predecessors does a random $10 \times 10$ bitmap have, on average?

**87.** [*21*] Explain why the clauses $(42)$ represent Alice and Bob's programs $(40)$, and give a general recipe for converting such programs into equivalent sets of clauses.

<!-- [Vol. 4B | Book Page 324 | PDF Page 344] -->
<a id="page-324"></a>

**88.** [*18*] Satisfy $(41)$ and $(42)$ for $0 \le t < 6$, and the $20 \times 6$ additional binary clauses that exclude multiple states, along with the "embarrassing" unit clauses $(\text{A3}_6) \wedge (\text{B3}_6)$.

**89.** [*21*] Here's a mutual-exclusion protocol once recommended in 1966. Does it work?

| | |
| :--- | :--- |
| $\text{A0.}$ Maybe go to $\text{A1}$. | $\text{B0.}$ Maybe go to $\text{B1}$. |
| $\text{A1.}$ Set $a \leftarrow 1$, go to $\text{A2}$. | $\text{B1.}$ Set $b \leftarrow 1$, go to $\text{B2}$. |
| $\text{A2.}$ If $l$ go to $\text{A3}$, else to $\text{A5}$. | $\text{B2.}$ If $l$ go to $\text{B5}$, else to $\text{B3}$. |
| $\text{A3.}$ If $b$ go to $\text{A3}$, else to $\text{A4}$. | $\text{B3.}$ If $a$ go to $\text{B3}$, else to $\text{B4}$. |
| $\text{A4.}$ Set $l \leftarrow 0$, go to $\text{A2}$. | $\text{B4.}$ Set $l \leftarrow 1$, go to $\text{B2}$. |
| $\text{A5.}$ Critical, go to $\text{A6}$. | $\text{B5.}$ Critical, go to $\text{B6}$. |
| $\text{A6.}$ Set $a \leftarrow 0$, go to $\text{A0}$. | $\text{B6.}$ Set $b \leftarrow 0$, go to $\text{B0}$. |

**90.** [*20*] Show that $(43)$, $(45)$, and $(46)$ permit starvation, by satisfying $(47)$ and $(48)$.

**91.** [*M21*] Formally speaking, Alice is said to "starve" if there is (i) an infinite sequence of transitions $X_0 \to X_1 \to \cdots$ starting from the initial state $X_0$, and (ii) an infinite sequence $@_0, @_1, \ldots$ of Boolean "bumps" that changes infinitely often, such that (iii) Alice is in a "maybe" or "critical" state only a finite number of times. Prove that this can happen if and only if there is a starvation cycle $(47)$ as discussed in the text.

**92.** [*20*] Suggest $O(r^2)$ clauses with which we can determine whether or not a mutual exclusion protocol permits a path $X_0 \to X_1 \to \cdots \to X_r$ of *distinct* states.

**93.** [*20*] What clauses correspond to the term $\neg\Phi(X')$ in $(51)$?

**► 94.** [*21*] Suppose we know that $(X_0 \to X_1 \to \cdots \to X_r) \wedge \neg\Phi(X_r)$ is unsatisfiable for $0 \le r \le k$. What clauses will guarantee that $\Phi$ is invariant? (The case $k = 1$ is $(51)$.)

**95.** [*20*] Using invariants like $(50)$, prove that $(45)$ and $(46)$ provide mutual exclusion.

**96.** [*22*] Find all solutions to $(52)$ when $r = 2$. Also illustrate the fact that invariants are extremely helpful, by finding a solution with distinct states $X_0$, $X_1$, $\ldots$, $X_r$ and with $r$ substantially greater than $2$, if the clauses involving $\Phi$ are removed.

**97.** [*20*] Can states $\text{A6}$ and $\text{B6}$ occur simultaneously in Peterson's protocol $(49)$?

**► 98.** [*M23*] This exercise is about proving the nonexistence of starvation cycles $(47)$.
- a) A cycle of states is called "pure" if one of the players is never bumped, and "simple" if no state is repeated. Prove that the shortest impure cycle, if any, is either simple or consists of two simple pure cycles that share a common state.
- b) If Alice is starved by some cycle with protocol $(49)$, we know that she is never in states $\text{A0}$ or $\text{A5}$ within the cycle. Show that she can't be in $\text{A1}$, $\text{A2}$, or $\text{A6}$ either.
- c) Construct clauses to test whether there exist states $X_0 \to X_1 \to \cdots \to X_r$, with $X_0$ arbitrary, such that $(X_0 X_1 \ldots X_{k-1})$ is a starvation cycle for some $k \le r$.
- d) Therefore we can conclude that $(49)$ is starvation-free without much extra work.

**99.** [*25*] Th. Dekker devised the first correct mutual-exclusion protocol in 1965:

| | |
| :--- | :--- |
| $\text{A0.}$ Maybe go to $\text{A1}$. | $\text{B0.}$ Maybe go to $\text{B1}$. |
| $\text{A1.}$ Set $a \leftarrow 1$, go to $\text{A2}$. | $\text{B1.}$ Set $b \leftarrow 1$, go to $\text{B2}$. |
| $\text{A2.}$ If $b$ go to $\text{A3}$, else to $\text{A6}$. | $\text{B2.}$ If $a$ go to $\text{B3}$, else to $\text{B6}$. |
| $\text{A3.}$ If $l$ go to $\text{A4}$, else to $\text{A2}$. | $\text{B3.}$ If $l$ go to $\text{B2}$, else to $\text{B4}$. |
| $\text{A4.}$ Set $a \leftarrow 0$, go to $\text{A5}$. | $\text{B4.}$ Set $b \leftarrow 0$, go to $\text{B5}$. |
| $\text{A5.}$ If $l$ go to $\text{A5}$, else to $\text{A1}$. | $\text{B5.}$ If $l$ go to $\text{B1}$, else to $\text{B5}$. |
| $\text{A6.}$ Critical, go to $\text{A7}$. | $\text{B6.}$ Critical, go to $\text{B7}$. |
| $\text{A7.}$ Set $l \leftarrow 1$, go to $\text{A8}$. | $\text{B7.}$ Set $l \leftarrow 0$, go to $\text{B8}$. |
| $\text{A8.}$ Set $a \leftarrow 0$, go to $\text{A0}$. | $\text{B8.}$ Set $b \leftarrow 0$, go to $\text{B0}$. |

Use bounded model checking to verify its correctness.

<!-- [Vol. 4B | Book Page 325 | PDF Page 345] -->
<a id="page-325"></a>

**100.** [*22*] Show that the following protocol can starve one player but not the other:

| | |
| :--- | :--- |
| $\text{A0.}$ Maybe go to $\text{A1}$. | $\text{B0.}$ Maybe go to $\text{B1}$. |
| $\text{A1.}$ Set $a \leftarrow 1$, go to $\text{A2}$. | $\text{B1.}$ Set $b \leftarrow 1$, go to $\text{B2}$. |
| $\text{A2.}$ If $b$ go to $\text{A2}$, else to $\text{A3}$. | $\text{B2.}$ If $a$ go to $\text{B3}$, else to $\text{B5}$. |
| $\text{A3.}$ Critical, go to $\text{A4}$. | $\text{B3.}$ Set $b \leftarrow 0$, go to $\text{B4}$. |
| $\text{A4.}$ Set $a \leftarrow 0$, go to $\text{A0}$. | $\text{B4.}$ If $a$ go to $\text{B4}$, else to $\text{B1}$. |
| | $\text{B5.}$ Critical, go to $\text{B6}$. |
| | $\text{B6.}$ Set $b \leftarrow 0$, go to $\text{B0}$. |

**► 101.** [*31*] Protocol $(49)$ has the potential defect that Alice and Bob might both be trying to set the value of $l$ at the same time. Design a mutual-exclusion protocol in which each of them controls two binary signals, visible to the other. *Hint:* The method of the previous exercise can be enclosed in another protocol.

**102.** [*22*] If Alice is setting a variable at the same time that Bob is trying to read it, we might want to consider a more stringent model under which he sees either $0$ or $1$, nondeterministically. (And if he looks $k$ times before she moves to the next step, he might see $2^k$ possible sequences of bits.) Explain how to handle this model of "flickering" variables by modifying the clauses of exercise 87.

**103.** [*18*] (Do this exercise *by hand*, it's fun!) Find the $7 \times 21$ image whose tomographic sums are $(r_1, \ldots, r_7) = (1, 0, 13, 6, 12, 7, 19)$; $(c_1, \ldots, c_{21}) = (4, 3, 3, 4, 1, 6, 1, 3, 3, 3, 5, 1, 1, 5, 1, 5, 1, 5, 1, 1, 1)$; $(a_1, \ldots, a_{27}) = (0, 0, 1, 2, 2, 3, 2, 3, 3, 2, 3, 3, 4, 3, 2, 3, 3, 3, 4, 3, 2, 2, 1, 1, 1, 1, 1)$; $(b_1, \ldots, b_{27}) = (0, 0, 0, 0, 0, 1, 3, 3, 4, 3, 2, 2, 2, 3, 3, 4, 2, 3, 3, 3, 3, 3, 4, 3, 2, 1, 1)$.

**104.** [*M21*] For which $m$ and $n$ is it possible to satisfy the digital tomography problem with $a_d = b_d = 1$ for $0 < d < m + n$? (Equivalently, when can $m + n - 1$ nonattacking bishops be placed on an $m \times n$ board?)

**► 105.** [*M28*] A matrix whose entries are $\{-1, 0, +1\}$ is *tomographically balanced* if its row, column, and diagonal sums are all zero. Two binary images $X = (x_{ij})$ and $X' = (x_{ij}')$ clearly have the same row, column, and diagonal sums if and only if $X - X'$ is tomographically balanced.
- a) Suppose $Y$ is tomographically balanced and has $m$ rows, $n$ columns, and $t$ occurrences of $+1$. How many $m \times n$ binary matrices $X$ and $X'$ satisfy $X - X' = Y$?
- b) Express the condition "$Y$ is tomographically balanced" in terms of clauses, with the values $\{-1, 0, +1\}$ represented respectively by the $2$-bit codes $\{10, 00, 01\}$.
- c) Count the number $T(m, n)$ of tomographically balanced matrices, for $m, n \le 8$.
- d) How many such matrices have exactly four occurrences of $+1$?
- e) At most how many $+1$s can a $2n \times 2n$ tomographically balanced matrix have?
- f) True or false: The positions of the $+1$s determine the positions of the $-1$s.

**106.** [*M20*] Determine a generous upper bound on the possible number of different sets of input data $\{r_i, c_j, a_d, b_d\}$ that might be given to a $25 \times 30$ digital tomography problem, by assuming that each of those sums independently has any of its possible values. How does this bound compare to $2^{750}$?

**► 107.** [*22*] Basket weavers from the Tonga culture of Inhambane, Mozambique, have developed appealing periodic designs called "gipatsi patterns" such as this:

![Tonga gipatsi basket-weaving pattern](../../assets/vol4b/ex_07_2_2_2_ex107_gipatsi.png)

(Notice that an ordinary pixel grid has been rotated by $45^\circ$.) Formally speaking, a gipatsi pattern of period $p$ and width $n$ is a $p \times n$ binary matrix $(x_{i,j})$ in which we have

<!-- [Vol. 4B | Book Page 326 | PDF Page 346] -->
<a id="page-326"></a>

$x_{i,1} = x_{i,n} = 1$ for $1 \le i \le p$. Row $i$ of the matrix is to be shifted right by $i - 1$ places in the actual pattern. The example above has $p = 6$, $n = 13$, and the first row of its matrix is $1111101111101$. Such a pattern has row sums $r_i = \sum_{j=1}^n x_{i,j}$ for $1 \le i \le p$ and column sums $c_j = \sum_{i=1}^p x_{i,j}$ for $1 \le j \le n$, as usual. By analogy with $(53)$, it also has
$$
a_d = \sum_{i + j \equiv d \pmod p} x_{i,j}, \quad 1 \le d \le p; \qquad b_d = \sum_{2i + j \equiv d \pmod{2p}} x_{i,j}, \quad 1 \le d \le 2p.
$$
- a) What are the tomographic parameters $r_i$, $c_j$, $a_d$, and $b_d$ in the example pattern?
- b) Do any other gipatsi patterns have the same parameters?

**108.** [*23*] The column sums $c_j$ in the previous exercise are somewhat artificial, because they count black pixels in only a small part of an infinite line. If we rotate the grid at a different angle, however, we can obtain infinite periodic patterns for which each of Fig. 79's four directions encounters only a finite number of pixels.

Design a pattern of period $6$ in which parallel lines always have equal tomographic projections, by changing each of the gray pixels in the following diagram to either white or black:

![Rotated periodic grid for tomographic projections](../../assets/vol4b/ex_07_2_2_2_ex108_tomo.png)

**► 109.** [*20*] Explain how to find the lexicographically smallest solution $x_1 \ldots x_n$ to a satisfiability problem, using a SAT solver repeatedly. (See Fig. 80(a).)

**110.** [*19*] What are the lexicographically (first, last) solutions to $\textit{waerden}(3, 10; 96)$?

**111.** [*40*] The lexicographically first and last solutions to the "Cheshire Tom" problem in Fig. 80 are based on the top-to-bottom-and-left-to-right ordering of pixels. Experiment with other pixel orderings—for example, try bottom-to-top-and-right-to-left.

**112.** [*46*] Exactly how many solutions does the tomography problem of Fig. 79 have?

**► 113.** [*30*] Prove that the digital tomography problem is NP-complete, even if the marginal sums $r$, $c$, $a$, $b$ are binary: Show that an efficient algorithm to decide whether or not an $n \times n$ pixel image $(x_{ij})$ exists, having given $0$–$1$ values of $r_i = \sum_j x_{ij}$, $c_j = \sum_i x_{ij}$, $a_d = \sum_{i+j=d+1} x_{ij}$, and $b_d = \sum_{i-j=d-n} x_{ij}$, could be used to solve the binary tensor contingency problem of exercise 212(a).

**114.** [*27*] Each cell $(i, j)$ of a given rectangular grid either contains a land mine ($x_{i,j} = 1$) or is safe ($x_{i,j} = 0$). In the game of *Minesweeper*, you are supposed to identify all of the hidden mines, by probing locations that you hope are safe: If you decide to probe a cell with $x_{i,j} = 1$, the mine explodes and you die (at least virtually). But if $x_{i,j} = 0$ you're told the number $n_{i,j}$ of neighboring cells that contain mines, $0 \le n_{i,j} \le 8$, and you live to make another probe. By carefully considering these numeric clues, you can often continue with completely safe probes, eventually touching every mine-free cell.

For example, suppose the hidden mines happen to match the $25 \times 30$ pattern of the Cheshire cat (Fig. 79), and you start by probing the upper right corner. That cell turns out to be safe, and you learn that $n_{1,30} = 0$; hence it's safe to probe all three neighbors of $(1, 30)$. Continuing in this vein soon leads to illustration $(\alpha)$ below, which depicts information about cells $(i, j)$ for $1 \le i \le 9$ and $21 \le j \le 30$; unprobed cells are

<!-- [Vol. 4B | Book Page 327 | PDF Page 347] -->
<a id="page-327"></a>

shown in gray, otherwise the value of $n_{i,j}$ appears. From this data it's easy to deduce that $x_{1,24} = x_{2,24} = x_{3,25} = x_{4,25} = \cdots = x_{9,26} = 1$; you'll never want to probe in those places, so you can mark such cells with $\text{\textsf{X}}$, arriving at state $(\beta)$ since $n_{3,24} = n_{5,25} = 4$. Further progress downward to row $17$, then leftward and up, leads without difficulty to state $(\gamma)$. (Notice that this process is analogous to digital tomography, because you're trying to reconstruct a binary array from information about partial sums.)

![Minesweeper states (alpha), (beta), and (gamma)](../../assets/vol4b/ex_07_2_2_2_ex114_minesweeper.png)

- a) Now find safe probes for all thirteen of the cells that remain gray in $(\gamma)$.
- b) Exactly how much of the Cheshire cat can be revealed without making any unsafe guesses, if you're told in advance that (i) $x_{1,1} = 0$? (ii) $x_{1,30} = 0$? (iii) $x_{25,1} = 0$? (iv) $x_{25,30} = 0$? (v) all four corners are safe? *Hint:* A SAT solver can help.

**115.** [*25*] Empirically estimate the probability that a $9 \times 9$ game of Minesweeper, with $10$ randomly placed mines, can be won with entirely safe probes after the first guess.

**116.** [*22*] Find examples of Life flipflops for which $X$ and $X'$ are tomographically equal.

**117.** [*23*] Given a sequence $x = x_1 \ldots x_n$, let $\nu^{(2)} x = x_1 x_2 + x_2 x_3 + \cdots + x_{n-1} x_n$. (A similar sum appears in the serial correlation coefficient, 3.3.2–(23).)
- a) Show that, when $x$ is a binary sequence, the number of runs of $1$s in $x$ can be expressed in terms of $\nu x$ and $\nu^{(2)} x$.
- b) Explain how to encode the condition $\nu^{(2)} x \le r$ as a set of clauses, by modifying the cardinality constraints $(20)$–$(21)$ of Bailleux and Boufkhad.
- c) Similarly, encode the condition $\nu^{(2)} x \ge r$.

**118.** [*20*] A *tatami tiling* is a covering by dominoes in which no three share a corner:

![TATAMI domino tiling](../../assets/vol4b/ex_07_2_2_2_ex118_tatami.png)

(Notice that ![Four dominoes sharing a corner](../../assets/vol4b/ex_07_2_2_2_ex118_corner1.png) is disallowed, but ![Three dominoes not sharing an interior corner](../../assets/vol4b/ex_07_2_2_2_ex118_corner2.png) would be fine.) Explain how to use a SAT solver to find a tatami tiling that covers a given set of pixels, unless no such tiling exists.

**119.** [*18*] Let $F = \textit{waerden}(3, 3; 9)$ be the $32$ clauses in $(9)$. For which literal $l$ is the reduced formula $F|l$ smallest? Exhibit the resulting clauses.

**120.** [*M20*] True or false: $F|L = \{C \setminus \bar{L} \mid C \in F \text{ and } C \cap L = \emptyset\}$, if $\bar{L} = \{\bar{l} \mid l \in L\}$.

**121.** [*21*] Spell out the changes to the link fields in the data structures, by expanding the higher-level descriptions that appear in steps A3, A4, A7, and A8 of Algorithm A.

**► 122.** [*21*] Modify Algorithm A so that it finds *all* satisfying assignments of the clauses.

**123.** [*17*] Show the contents of the internal data structures $\text{L}$, $\text{START}$, and $\text{LINK}$ when Algorithm B or Algorithm D begins to process the seven clauses $R'$ of $(7)$.

<!-- [Vol. 4B | Book Page 328 | PDF Page 348] -->
<a id="page-328"></a>

**► 124.** [*21*] Spell out the low-level link field operations that are sketched in step B3.

**► 125.** [*20*] Modify Algorithm B so that it finds *all* satisfying assignments of the clauses.

**126.** [*20*] Extend the computation in $(59)$ by one more step.

**127.** [*17*] What move codes $m_1 \ldots m_d$ correspond to the computation sketched in $(59)$, just before and after backtracking occurs?

**128.** [*19*] Describe the entire computation by which Algorithm D proves that Rivest's clauses $(6)$ are unsatisfiable, using a format like $(59)$. (See Fig. 82.)

**129.** [*20*] In the context of Algorithm D, design a subroutine that, given a literal $l$, returns $1$ or $0$ according as $l$ is or is not being watched in some clause whose other literals are entirely false.

**130.** [*22*] What low-level list processing operations are needed to "clear the watch list for $\bar{x}_k$" in step D6?

**► 131.** [*30*] After Algorithm D exits step D3 without finding any unit clauses, it has examined the watch lists of every free variable. Therefore it could have computed the lengths of those watch lists, with little additional cost; and information about those lengths could be used to make a more informed decision about the variable that's chosen for branching in step D4. Experiment with different branching heuristics of this kind.

**► 132.** [*22*] Theorem 7.1.1K tells us that every 2SAT problem can be solved in linear time. Is there a sequence of 2SAT clauses for which Algorithm D takes exponential time?

**► 133.** [*25*] The size of a backtrack tree such as Fig. 82 can depend greatly on the choice of branching variable that is made at every node.
- a) Find a backtrack tree for $\textit{waerden}(3, 3; 9)$ that has the fewest possible nodes.
- b) What's the *largest* backtrack tree for that problem?

**134.** [*22*] The $\text{BIMP}$ tables used by Algorithm L are sequential lists of dynamically varying size. One attractive way to implement them is to begin with every list having capacity $4$ (say); then when a list needs to become larger, its capacity can be doubled.

Adapt the buddy system (Algorithm 2.5R) to this situation. (Lists that shrink when backtracking needn't free their memory, since they're likely to grow again later.)

**► 135.** [*16*] The literals $l'$ in $\text{BIMP}(l)$ are those for which $l \longrightarrow l'$ in the "implication digraph" of a given satisfiability problem. How can we easily find all of the literals $l''$ such that $l'' \longrightarrow l$, given $l$?

**136.** [*15*] What pairs will be in $\text{TIMP}(\bar{3})$, before and after $x_5$ is set to zero with respect to the clauses $(9)$ of $\textit{waerden}(3, 3; 9)$, assuming that we are on decision level $d = 0$?

**137.** [*24*] Spell out in detail the processes of (a) removing a variable $X$ from the free list and from all pairs in $\text{TIMP}$ lists (step L7 of Algorithm L), and of (b) restoring it again later (step L12). Exactly how do the data structures change?

**► 138.** [*20*] Discuss what happens in step L9 of Algorithm L if we happen to have both $\bar{v} \in \text{BIMP}(\bar{u})$ and $\bar{u} \in \text{BIMP}(\bar{v})$.

**139.** [*25*] (*Compensation resolvents.*) If $w \in \text{BIMP}(v)$, the binary clause $u \vee v$ implies the binary clause $u \vee w$, because we can resolve $u \vee v$ with $\bar{v} \vee w$. Thus step L9 could exploit each new binary clause further, by appending $w$ as well as $v$ to $\text{BIMP}(\bar{u})$, for all such $w$. Discuss how to do this efficiently.

<!-- [Vol. 4B | Book Page 329 | PDF Page 349] -->
<a id="page-329"></a>

**140.** [*21*] The $\text{FORCE}$, $\text{BRANCH}$, $\text{BACKF}$, and $\text{BACKI}$ arrays in Algorithm L will obviously never contain more than $n$ items each. Is there a fairly small upper bound on the maximum possible size of $\text{ISTACK}$?

**141.** [*18*] Algorithm L might increase $\text{ISTAMP}$ so often that it overflows the size of the $\text{IST}(l)$ fields. How can the mechanism of $(63)$ avoid bugs in such a case?

**142.** [*24*] Algorithms A, B, and D can display their current progress by exhibiting a sequence of move codes $m_1 \ldots m_d$ such as $(58)$ and $(60)$; but Algorithm L has no such codes. Show that an analogous sequence $m_1 \ldots m_F$ could be printed in step L2, if desired. Use the codes of Algorithm D; but extend them to show $m_j = 6$ (or $7$) if $R_{j-1}$ is a true (or false) literal whose value was found to be forced by Algorithm X, or forced by being a unit clause in the input.

**► 143.** [*30*] Modify Algorithm L so that it will apply to nonempty clauses of any size. Call a clause *big* if its size is greater than $2$. Instead of $\text{TIMP}$ tables, represent every big clause by '$\text{KINX}$' and '$\text{CINX}$' tables: Every literal $l$ has a sequential list $\text{KINX}(l)$ of big clause numbers; every big clause $c$ has a sequential list $\text{CINX}(c)$ of literals; $c$ is in $\text{KINX}(l)$ if and only if $l$ is in $\text{CINX}(c)$. The current number of active clauses containing $l$ is indicated by $\text{KSIZE}(l)$; the current number of active literals in $c$ is indicated by $\text{CSIZE}(c)$.

**144.** [*15*] True or false: If $l$ doesn't appear in any clause, $h'(l) = 0.1$ in $(65)$.

**145.** [*23*] Starting with $h(l) = 1$ for each of the $18$ literals $l$ in $\textit{waerden}(3, 3; 9)$, find successively refined estimates $h'(l)$, $h''(l)$, $\ldots$, using $(65)$ with respect to the $32$ ternary clauses $(9)$. Then, assuming that $x_5$ has been set false as in exercise 136, and that the resulting binary clauses $13$, $19$, $28$, $34$, $37$, $46$, $67$, $79$ have been included in the $\text{BIMP}$ tables, do the same for the $16$ literals that remain at depth $d = 1$.

**146.** [*25*] Suggest an alternative to $(64)$ and $(65)$ for use when Algorithm L has been extended to nonternary clauses as in exercise 143. (Strive for simplicity.)

**147.** [*05*] Evaluate $C_{\max}$ in $(66)$ for $d = 0$, $1$, $10$, $20$, $30$, using the default $C_0$ and $C_1$.

**148.** [*21*] Equation $(66)$ bounds the maximum number of candidates using a formula that depends on the current depth $d$, but not on the total number of free variables. The same cutoffs are used in problems with any number of variables. Why is that a reasonable strategy?

**► 149.** [*26*] Devise a data structure that makes it convenient to tell whether a given variable $x$ is a "participant" in Algorithm L.

**150.** [*24*] Continue the text's story of lookahead in $\textit{waerden}(3, 3; 9)$: What happens at depth $d = 1$ when $l \leftarrow 7$ and $T \leftarrow 22$ (see $(70)$), after literal $4$ has become proto true? (Assume that no double-lookahead is done.)

**► 151.** [*26*] The dependency digraph $(68)$ has $16$ arcs, only $8$ of which are captured in the subforest $(69)$. Show that, instead of $(70)$, we could actually list the literals $l$ and give them offsets $o(l)$ in such a way that $u$ appears before $v$ in the list and has $o(u) > o(v)$ if and only if $v \longrightarrow u$ in $(68)$. Thus we could capture all $16$ dependencies via levels of truth.

**152.** [*22*] Give an instance of 3SAT for which no free "participants" are found in step X3, yet all clauses are satisfied. Also describe an efficient way to verify satisfaction.

**153.** [*17*] What's a good way to weed out unwanted candidates in step X3, if $C > C_{\max}$?

**154.** [*20*] Suppose we're looking ahead with just four candidate variables, $\{a, b, c, d\}$, and that they're related by three binary clauses $(a \vee \bar{b}) \wedge (a \vee \bar{c}) \wedge (c \vee \bar{d})$. Find a subforest and a sequence of truth levels to facilitate lookaheads, analogous to $(69)$ and $(70)$.

<!-- [Vol. 4B | Book Page 330 | PDF Page 350] -->
<a id="page-330"></a>

**155.** [*32*] Sketch an efficient way to construct the lookahead forest in step X4.

**156.** [*05*] Why is a pure literal a special case of an autarky?

**157.** [*10*] Give an example of an autarky that is not a pure literal.

**158.** [*15*] If $l$ is a pure literal, will Algorithm X discover it?

**159.** [*M17*] True or false: (a) $A$ is an autarky for $F$ if and only if $F|A \subseteq F$. (b) If $A$ is an autarky for $F$ and $A' \subseteq A$, then $A \setminus A'$ is an autarky for $F|A'$.

**160.** [*18*] (*Black and white principle.*) Consider any rule by which literals have been colored white, black, or gray in such a way that $l$ is white if and only if $\bar{l}$ is black. (For example, we might say that $l$ is white if it appears in fewer clauses than $\bar{l}$.)
- a) Suppose every clause of $F$ that contains a white literal also contains a black literal. Prove that $F$ is satisfiable if and only if its all-gray clauses are satisfiable.
- b) Explain why this metaphor is another way to describe the notion of an autarky.

**► 161.** [*21*] (*Black and blue principle.*) Now consider coloring literals either white, black, orange, blue, or gray, in such a way that $l$ is white if and only if $\bar{l}$ is black, and $l$ is orange if and only if $\bar{l}$ is blue. (Hence $l$ is gray if and only if $\bar{l}$ is gray.) Suppose further that $F$ is a set of clauses in which every clause containing a white literal also contains either a black literal or a blue literal (or both). Let $A = \{a_1, \ldots, a_p\}$ be the black literals and let $L = \{l_1, \ldots, l_q\}$ be the blue literals. Also let $F'$ be the set of clauses obtained by adding $p$ additional clauses $(\bar{l}_1 \vee \cdots \vee \bar{l}_q \vee a_j)$ to $F$, for $1 \le j \le p$.
- a) Prove that $F$ is satisfiable if and only if $F'$ is satisfiable.
- b) Restate and simplify that result in the case that $p = 1$.
- c) Restate and simplify that result in the case that $q = 1$.
- d) Restate and simplify that result in the case that $p = q = 1$. (In this special case, $(\bar{l} \vee a)$ is called a *blocked binary clause*.)

**162.** [*21*] Devise an efficient way to discover all of the (a) blocked binary clauses $(\bar{l} \vee a)$ and (b) size-two autarkies $A = \{a, a'\}$ of a given $k$SAT problem $F$.

**► 163.** [*M25*] Prove that the following recursive procedure $R(F)$ will solve any $n$-variable 3SAT problem $F$ with at most $O(\phi^n)$ executions of steps R1, R2, or R3:

- **R1.** [Check easy cases.] If $F = \emptyset$, return true. If $\emptyset \in F$, return false. Otherwise let $\{l_1, \ldots, l_s\} \in F$ be a clause of minimum size $s$.
- **R2.** [Check autarkies.] If $s = 1$ or if $\{l_s\}$ is an autarky, set $F \leftarrow F|l_s$ and return to R1. Otherwise if $\{\bar{l}_s, l_{s-1}\}$ is an autarky, set $F \leftarrow F|\bar{l}_s, l_{s-1}$ and return to R1.
- **R3.** [Recurse.] If $R(F|l_s)$ is true, return true. Otherwise set $F \leftarrow F|\bar{l}_s$, $s \leftarrow s - 1$, and go back to R2. $\blacksquare$

**164.** [*M30*] Continuing exercise 163, bound the running time when $F$ is $k$SAT.

**► 165.** [*26*] Design an algorithm to find the largest positive autarky $A$ for a given $F$, namely an autarky that contains only positive literals. *Hint:* Warm up by finding the largest positive autarky for the clauses $\{12\bar{3}, 1\bar{2}5, \bar{1}3\bar{4}, 13\bar{6}, 1\bar{4}5, 156, \bar{2}35, 2\bar{4}6, 345, \bar{3}\bar{5}6\}$.

**166.** [*30*] Justify the operations of step X9. *Hint:* Prove that an autarky can be constructed, if $w = 0$ after $(72)$ has been performed.

**► 167.** [*21*] Justify step X11 and the similar use of X12 in step X6.

**168.** [*26*] Suggest a way to choose the branch literal $l$ in step L3, based on the heuristic scores $H(l)$ that were compiled by Algorithm X in step L2. *Hint:* Experience shows that it's good to have both $H(l)$ and $H(\bar{l})$ large.

<!-- [Vol. 4B | Book Page 331 | PDF Page 351] -->
<a id="page-331"></a>

**► 169.** [*HM30*] (T. Ahmed, O. Kullmann.) Excellent results have been obtained in some problems when the branch variable in step L3 is chosen to minimize the quantity $\tau(H(l), H(\bar{l}))$, where $\tau(a, b)$ is the positive solution to $\tau^{-a} + \tau^{-b} = 1$. (For example, $\tau(1, 2) = \phi \approx 1.62$ and $\tau(\sqrt{2}, \sqrt{2}) = 2^{1/\sqrt{2}} \approx 1.63$, so we prefer $(1, 2)$ to $(\sqrt{2}, \sqrt{2})$.) Given a list of pairs of positive numbers $(a_1, b_1)$, $\ldots$, $(a_s, b_s)$, what's an efficient way to determine an index $j$ that minimizes $\tau(a_j, b_j)$, without computing logarithms?

**170.** [*25*] (Marijn Heule, 2013.) Show that Algorithm L solves 2SAT in linear time.

**171.** [*20*] What is the purpose of $\text{DFAIL}$ in Algorithm Y?

**172.** [*21*] Explain why `$+\text{LO}[j]$` appears in step Y2's formula for $\text{DT}$.

**173.** [*40*] Use an implementation of Algorithm L to experiment with random 3SAT problems such as $\textit{rand}(3, 2062, 500, 314)$. Examine the effects of such things as (i) disabling double lookahead; (ii) disabling "wraparound," by changing the cases $j = S$ and $\hat{\jmath} = S$ in X7 and Y4 so that they simply go to X6 and Y3; (iii) disabling the lookahead forest, by letting all candidate literals have null $\text{PARENT}$; (iv) disabling compensation resolvents in step L9; (v) disabling "windfalls" in $(72)$; (vi) branching on a *random* free candidate $l$ in L3, instead of using the $H$ scores as in exercise 168; or (vii) disabling all lookahead entirely as in "Algorithm $\text{L}^0$."

**174.** [*15*] What's an easy way to accomplish (i) in the previous exercise?

**175.** [*32*] When Algorithm L is extended to nonternary clauses as in exercise 143, how should Algorithms X and Y also change? (Instead of using $(64)$ and $(65)$ to compute a heuristic for preselection, use the much simpler formula in answer 146. And instead of using $h(u)h(v)$ in $(67)$ to estimate the weight of a ternary clause that will be reduced to binary, consider a simulated reduced clause of size $s \ge 2$ to have weight $K_s \approx \gamma^{s-2}$, where $\gamma$ is a constant (typically $0.2$).)

**176.** [*M25*] The "flower snark" $J_q$ is a cubic graph with $4q$ vertices $t_j$, $u_j$, $v_j$, $w_j$, and $6q$ edges $t_j \text{---} t_{j+1}$, $t_j \text{---} u_j$, $u_j \text{---} v_j$, $u_j \text{---} w_j$, $v_j \text{---} w_{j+1}$, $w_j \text{---} v_{j+1}$, for $1 \le j \le q$, with subscripts treated modulo $q$. Here, for example, are $J_5$ and its line graph $L(J_5)$:

![The flower snark J5 and its line graph L(J5)](../../assets/vol4b/ex_07_2_2_2_ex176_snark.png)

- a) Give labels $a_j$, $b_j$, $c_j$, $d_j$, $e_j$, and $f_j$ to the edges of $J_q$, for $1 \le j \le q$. (Thus $a_j$ denotes $t_j \text{---} t_{j+1}$ and $b_j$ denotes $t_j \text{---} u_j$, etc.) What are the edges of $L(J_q)$?
- b) Show that $\chi(J_q) = 2$ and $\chi(L(J_q)) = 3$ when $q$ is even.
- c) Show that $\chi(J_q) = 3$ and $\chi(L(J_q)) = 4$ when $q$ is odd. *Note:* Let $\textit{fsnark}(q)$ denote the clauses $(15)$ and $(16)$ that correspond to $3$-coloring $L(J_q)$, together with $(b_{1,1}) \wedge (c_{1,2}) \wedge (d_{1,3})$ to set the colors of $(b_1, c_1, d_1)$ to $(1, 2, 3)$. These clauses make excellent benchmark tests for SAT solvers.

**177.** [*HM26*] Let $I_q$ be the number of independent sets of the flower snark line graph $L(J_q)$. Compute $I_q$ for $1 \le q \le 8$, and determine the asymptotic growth rate.

**► 178.** [*M23*] When Algorithm B is presented with the unsatisfiable clauses $\textit{fsnark}(q)$ of exercise 176, with $q$ odd, its speed depends critically on the ordering of the variables.

<!-- [Vol. 4B | Book Page 332 | PDF Page 352] -->
<a id="page-332"></a>

Show that the running time is $\Theta(2^q)$ when the variables are considered in the order
$$
a_{1,1} a_{1,2} a_{1,3} b_{1,1} b_{1,2} b_{1,3} c_{1,1} c_{1,2} c_{1,3} d_{1,1} d_{1,2} d_{1,3} e_{1,1} e_{1,2} e_{1,3} f_{1,1} f_{1,2} f_{1,3} a_{2,1} a_{2,2} a_{2,3} \ldots;
$$
but much, much more time is needed when the order is
$$
a_{1,1} b_{1,1} c_{1,1} d_{1,1} e_{1,1} f_{1,1} a_{2,1} b_{2,1} c_{2,1} d_{2,1} e_{2,1} f_{2,1} \ldots a_{q,1} b_{q,1} c_{q,1} d_{q,1} e_{q,1} f_{q,1} a_{1,2} b_{1,2} c_{1,2} \ldots\,.
$$

**179.** [*25*] Show that there are exactly $4380$ ways to fill the $32$ cells of the $5$-cube with eight $4$-element subcubes. For example, one such way is to use the subcubes $000{**}$, $001{**}$, $\ldots$, $111{**}$, in the notation of 7.1.1–(29); a more interesting way is to use
$$
0{*}0{*}0, \quad 1{*}0{*}0, \quad {**}001, \quad {**}110, \quad {*}010{*}, \quad {*}110{*}, \quad 0{**}11, \quad 1{**}11.
$$
What does this fact tell you about the value of $q_8$ in Fig. 83?

**► 180.** [*25*] Explain how to use BDDs to compute the numbers $Q_m$ that underlie Fig. 83. What is $\max_{0 \le m \le 80} Q_m$?

**► 181.** [*25*] Extend the idea of the previous exercise so that it is possible to determine the probability distributions $T_m$ of Fig. 84.

**182.** [*M16*] For which values of $m$ in Fig. 84 does $T_m$ have a constant value?

**183.** [*M30*] Discuss the relation between Figs. 85 and 86.

**184.** [*M20*] Why does $(77)$ characterize the relation between $\hat{q}_m$ and $q_m$?

**185.** [*M20*] Use $(77)$ to prove the intuitively obvious fact that $\hat{q}_m \ge q_m$.

**186.** [*M21*] Use $(77)$ to reduce $\sum_m \hat{q}_m$ and $\sum_m (2m + 1)\hat{q}_m$ to $(78)$ and $(79)$.

**187.** [*M20*] Analyze random satisfiability in the case $k = n$: What are $S_{n,n}$ and $\widehat{S}_{n,n}$?

**► 188.** [*HM25*] Analyze random 1SAT, the case $k = 1$: What are $S_{1,n}$ and $\widehat{S}_{1,n}$?

**189.** [*27*] Apply BDD methods to random 3SAT problems on $50$ variables. What is the approximate BDD size after $m$ distinct clauses have been ANDed together, as $m$ grows?

**190.** [*M20*] Exhibit a Boolean function of $4$ variables that can't be expressed in 3CNF. (No auxiliary variables are allowed: Only $x_1$, $x_2$, $x_3$, and $x_4$ may appear.)

**191.** [*M25*] How many Boolean functions of $4$ variables *can* be expressed in 3CNF?

**► 192.** [*HM21*] Another way to model satisfiability when there are $N$ equally likely clauses is to study $S(p)$, the probability of satisfiability when each clause is independently present with probability $p$.
- a) Express $S(p)$ in terms of the numbers $Q_m = \binom{N}{m} q_m$.
- b) Assign uniform random numbers in $[0\,.\,.\,1)$ to each clause; then at time $t$, for $0 \le t \le N$, consider all clauses that have been assigned a number less than $t/N$. (Approximately $t$ clauses will therefore be selected, when $N$ is large.) Show that $\overline{S}_{k,n} = \int_0^N S_{k,n}(t/N)\,dt$, the expected amount of time during which the chosen clauses remain satisfiable, is very similar to the satisfiability threshold $S_{k,n}$ of $(76)$.

**193.** [*HM48*] Determine the satisfiability threshold $(81)$ of random 3SAT. Is it true that $\liminf_{n \to \infty} S_{3,n}/n = \limsup_{n \to \infty} S_{3,n}/n$? If so, is the limit $\approx 4.2667$?

**194.** [*HM49*] If $\alpha < \liminf_{n \to \infty} S_{3,n}/n$, is there a polynomial-time algorithm that is able to satisfy $\lfloor \alpha n \rfloor$ random 3SAT clauses with probability $\ge \delta$, for some $\delta > 0$?

**195.** [*HM21*] (J. Franco and M. Paull, 1983.) Use the first moment principle MPR–(21) to prove that $\lfloor (2^k \ln 2)n \rfloor$ random $k$SAT clauses are almost always unsatisfiable. *Hint:* Let $X = \sum_x [x \text{ satisfies all clauses}]$, summed over all $2^n$ binary vectors $x = x_1 \ldots x_n$.

<!-- [Vol. 4B | Book Page 333 | PDF Page 353] -->
<a id="page-333"></a>

**► 196.** [*HM25*] (D. B. Wilson.) A clause of a satisfiability problem is "easy" if it contains one or more variables that don't appear in any other clauses. Prove that, with probability $1 - O(n^{-2\epsilon})$, a $k$SAT problem that has $m = \lfloor \alpha n \rfloor$ random clauses contains $\bigl(1 - (1 - e^{-k\alpha})^k\bigr)m + O(n^{1/2+\epsilon})$ easy ones. (For example, about $0.000035n$ of the $4.27n$ clauses in a random 3SAT problem near the threshold will be easy.)

**197.** [*HM21*] Prove that the quotient $q(a, b, A, B, n) = \binom{(a+b)n}{an}\binom{(A+B)n}{An} \Big/ \binom{(a+b+A+B)n}{(a+A)n}$ is $O(n^{-1/2})$ as $n \to \infty$, if $a, b, A, B > 0$.

**► 198.** [*HM30*] Use exercises 196 and 197 to show that the phase transition in Fig. 89 is not extremely abrupt: If $S_3(m, n) > \frac{2}{3}$ and $S_3(m', n) < \frac{1}{3}$, prove that $m' = m + \Omega(\sqrt{n})$.

**199.** [*M21*] Let $p(t, m, N)$ be the probability that $t$ specified letters each occur at least once within a random $m$-letter word on an $N$-letter alphabet.
- a) Prove that $p(t, m, N) \le m^{\underline{t}} / N^t$.
- b) Derive the exact formula $p(t, m, N) = \sum_k \binom{t}{k} (-1)^k (N - k)^m / N^m$.
- c) And $p(t, m, N)/t! = \left\{\begin{matrix} t \\ t \end{matrix}\right\}\binom{m}{t}/N^t - \left\{\begin{matrix} t + 1 \\ t \end{matrix}\right\}\binom{m}{t+1}/N^{t+1} + \left\{\begin{matrix} t + 2 \\ t \end{matrix}\right\}\binom{m}{t+2}/N^{t+2} - \cdots\,$.

**► 200.** [*M21*] Complete the text's proof of $(84)$ when $c < 1$:
- a) Show that every unsatisfiable 2SAT formula contains clauses of a snare.
- b) Conversely, are the clauses of a snare always unsatisfiable?
- c) Verify the inequality $(89)$. *Hint:* See exercise 199.

**201.** [*HM29*] The $t$-snake clauses specified by a chain $(l_1, \ldots, l_{2t-1})$ can be written $(\bar{l}_i \vee l_{i+1})$ for $0 \le i < 2t$, where $l_0 = \bar{l}_t$ and subscripts are treated mod $2t$.
- a) Describe all ways to set two of the $l$'s so that $(\bar{x}_1 \vee x_2)$ is one of those $2t$ clauses.
- b) Similarly, set three $l$'s in order to obtain $(\bar{x}_1 \vee x_2)$ and $(\bar{x}_2 \vee x_3)$.
- c) Also set three to obtain both $(\bar{x}_0 \vee x_1)$ and $(\bar{x}_{t-1} \vee x_t)$; here $\bar{x}_0 \equiv x_t$ and $t > 2$.
- d) How can the clauses $(\bar{x}_i \vee x_{i+1})$ for $0 \le i < t$ all be obtained by setting $t$ of the $l$'s?
- e) In general, let $N(q, r)$ be the number of ways to choose $r$ of the standard clauses $(\bar{x}_i \vee x_{i+1})$, which involve exactly $q$ of the variables $\{x_1, \ldots, x_{2t-1}\}$, and to set $q$ values of $\{l_1, \ldots, l_{2t-1}\}$ in order to obtain the $r$ chosen clauses. Evaluate $N(2, 1)$.
- f) Similarly, evaluate $N(3, 2)$, $N(t, t)$, and $N(2t - 1, 2t)$.
- g) Show that the probability $p_r$ in $(95)$ is $\le \sum_q N(q, r)/(2^q n^{\underline{q}})$.
- h) Therefore the upper bound $(96)$ is valid.

**202.** [*HM21*] This exercise amplifies the text's proof of Theorem C when $c > 1$.
- a) Explain the right-hand side of Eq. $(93)$.
- b) Why does $(97)$ follow from $(95)$, $(96)$, and the stated choices of $t$ and $m$?

**► 203.** [*HM33*] (K. Xu and W. Li, 2000.) Beginning with the $n$ graph-coloring clauses $(15)$, and optionally the $n\binom{d}{2}$ exclusion clauses $(17)$, consider using randomly generated binary clauses instead of $(16)$. There are $mq$ random binary clauses, obtained as $m$ independent sets of $q$ clauses each, where every such set is selected by choosing distinct vertices $u$ and $v$, then choosing $q$ distinct binary clauses $(\bar{u}_i \vee \bar{v}_j)$ for $1 \le i, j \le d$. (The number of different possible sequences of random clauses is therefore exactly $\bigl(\binom{n}{2}\binom{d^2}{q}\bigr)^m$ and each sequence is equally likely.) This method of clause generation is known as "Model RB"; it generalizes random 2SAT, which is the case $d = 2$ and $q = 1$.

Suppose $d = n^\alpha$ and $q = pd^2$, where we require $\frac{1}{2} < \alpha < 1$ and $0 \le p \le \frac{1}{2}$. Also let $m = rn \ln d$. For this range of the parameters, we will prove that there is a sharp threshold of satisfiability: The clauses are unsatisfiable q.s., as $n \to \infty$, if $r \ln(1 - p) + 1 < 0$; but they are satisfiable a.s. if $r \ln(1 - p) + 1 > 0$.

<!-- [Vol. 4B | Book Page 334 | PDF Page 354] -->
<a id="page-334"></a>

Let $X(j_1, \ldots, j_n) = [\text{all clauses are satisfied when each } i\text{th variable } v \text{ has } v_{j_i} = 1]$; here $1 \le j_1, \ldots, j_n \le d$. Also let $X = \sum_{1 \le j_1, \ldots, j_n \le d} X(j_1, \ldots, j_n)$. Then $X = 0$ if and only if the clauses are unsatisfiable.
- a) Use the first moment principle to prove that $X = 0$ q.s. when $r \ln(1 - p) + 1 < 0$.
- b) Find a formula for $p_s = \Pr(X(j_1, \ldots, j_n) = 1 \mid X(1, \ldots, 1) = 1)$, given that exactly $s$ of the colors $\{j_1, \ldots, j_n\}$ are equal to $1$.
- c) Use (b) and the conditional expectation inequality MPR–(24) to prove that $X > 0$ a.s. if
$$
\sum_{s=0}^n \binom{n}{s}\biggl(\frac{1}{d}\biggr)^s \biggl(1 - \frac{1}{d}\biggr)^{n-s} \biggl(1 + \frac{p}{1 - p}\frac{s^2}{n^2}\biggr)^m \to 1 \qquad \text{as } n \to \infty.
$$
- d) Letting $t_s$ denote the term for $s$ in that sum, prove that $\sum_{s=0}^{3n/d} t_s \approx 1$.
- e) Suppose $r \ln(1 - p) + 1 = \epsilon > 0$, where $\epsilon$ is small. Show that the terms $t_s$ first increase, then decrease, then increase, then decrease again, as $s$ grows from $0$ to $n$. *Hint:* Consider the ratio $x_s = t_{s+1}/t_s$.
- f) Finally, prove that $t_s$ is exponentially small for $3n/d \le s \le n$.

**► 204.** [*28*] Figure 89 might suggest that 3SAT problems on $n$ variables are always easy when there are fewer than $2n$ clauses. We shall prove, however, that *any* set of $m$ ternary clauses on $n$ variables can be transformed mechanically into another set of ternary clauses on $N = O(m)$ variables in which no variable occurs more than four times. The transformed problem has the same number of solutions as the original one; thus it isn't any simpler, although (with at most $4N$ literals) it has at most $\frac{4}{3}N$ clauses.
- a) First replace the original $m$ clauses by $m$ new clauses $(X_1 \vee X_2 \vee X_3)$, $\ldots$, $(X_{3m-2} \vee X_{3m-1} \vee X_{3m})$, on $3m$ new variables, and show how to add $3m$ clauses of size $2$ so that the resulting $4m$ clauses have exactly as many solutions as the original.
- b) Construct ternary clauses that have a unique solution, yet no variable occurs more than four times.
- c) Use (a) and (b) to prove the $N$-variable result claimed above.

**205.** [*26*] If $F$ and $F'$ are sets of clauses, let $F \sqcup F'$ stand for any other set obtained from $F \cup F'$ by replacing one or more clauses $C$ of $F$ by $x \vee C$ and one or more clauses $C'$ of $F'$ by $\bar{x} \vee C'$, where $x$ is a new variable. Then $F \sqcup F'$ is unsatisfiable whenever $F$ and $F'$ are both unsatisfiable. For example, if $F = \{\epsilon\}$ and $F' = \{1, \bar{1}\}$, then $F \sqcup F'$ is either $\{2, 1\bar{2}, \bar{1}\bar{2}\}$ or $\{2, 1, \bar{1}\bar{2}\}$ or $\{2, 1\bar{2}, \bar{1}\}$.
- a) Construct $16$ unsatisfiable ternary clauses on $15$ variables, where each variable occurs at most four times.
- b) Construct an unsatisfiable 4SAT problem in which every variable occurs at most five times.

**206.** [*M22*] A set of clauses is *minimally unsatisfiable* if it is unsatisfiable, yet becomes satisfiable if any clause is deleted. Show that, if $F$ and $F'$ have no variables in common, then $F \sqcup F'$ is minimally unsatisfiable if and only if $F$ and $F'$ are minimally unsatisfiable.

**207.** [*25*] Each of the literals $\{1, \bar{1}, 2, \bar{2}, 3, \bar{3}, 4, \bar{4}\}$ occurs exactly thrice in the eight unsatisfiable clauses $(6)$. Construct an unsatisfiable 3SAT problem with $15$ variables in which each of the $30$ literals occurs exactly *twice*. *Hint:* Consider $\{\bar{1}2, \bar{2}3, \bar{3}1, 123, \bar{1}\bar{2}\bar{3}\}$.

**208.** [*25*] Via exercises 204(a) and 207, show that any 3SAT problem can be transformed into an equivalent set of ternary clauses where every literal occurs just twice.

**209.** [*25*] (C. A. Tovey.) Prove that every $k$SAT formula in which no variable occurs more than $k$ times is satisfiable. (Thus the limits on occurrences in exercises 204–208 cannot be lowered, when $k = 3$ and $k = 4$.) *Hint:* Use the theory of bipartite matching.

<!-- [Vol. 4B | Book Page 335 | PDF Page 355] -->
<a id="page-335"></a>

**210.** [*M36*] But the result in the previous exercise can be improved when $k$ is large. Use the Local Lemma to show that every 7SAT problem with at most $13$ occurrences of each variable is satisfiable.

**211.** [*30*] (R. W. Irving and M. Jerrum, 1994.) Use exercise 208 to reduce 3SAT to the problem of list coloring a grid graph of the form $K_N \mathbin{\square} K_3$. (Hence the latter problem, which is also called *latin rectangle construction*, is NP-complete.)

**212.** [*32*] Continuing the previous exercise, we shall reduce grid list coloring to another interesting problem called *partial latin square construction*. Given three $n \times n$ binary matrices $(r_{ik})$, $(c_{jk})$, $(p_{ij})$, the task is to construct an $n \times n$ array $(X_{ij})$ such that $X_{ij}$ is blank when $p_{ij} = 0$, otherwise $X_{ij} = k$ for some $k$ with $r_{ik} = c_{jk} = 1$; furthermore the nonblank entries must be distinct in each row and column.
- a) Show that this problem is symmetrical in all three coordinates: It's equivalent to constructing a binary $n \times n \times n$ tensor $(x_{ijk})$ such that $x_{*jk} = c_{jk}$, $x_{i*k} = r_{ik}$, and $x_{ij*} = p_{ij}$, for $1 \le i, j, k \le n$, where '$*$' denotes summing an index from $1$ to $n$. (Therefore it is also known as the *binary $n \times n \times n$ contingency problem*, given $n^2$ row sums, $n^2$ column sums, and $n^2$ pile sums.)
- b) A necessary condition for solution is that $c_{*k} = r_{*k}$, $c_{j*} = p_{*j}$, and $r_{i*} = p_{i*}$. Exhibit a small example where this condition is not sufficient.
- c) If $M < N$, reduce $K_M \mathbin{\square} K_N$ list coloring to the problem of $K_N \mathbin{\square} K_N$ list coloring.
- d) Finally, explain how to reduce $K_N \mathbin{\square} K_N$ list coloring to the problem of constructing an $n \times n$ partial latin square, where $n = N + \sum_{I,J} |L(I, J)|$. *Hint:* Instead of considering integers $1 \le i, j, k \le n$, let $i$, $j$, $k$ range over a *set* of $n$ elements. Define $p_{ij} = 0$ for most values of $i$ and $j$; also make $r_{ik} = c_{ik}$ for all $i$ and $k$.

**► 213.** [*M20*] Experience with the analyses of sorting algorithms in Chapter 5 suggests that random satisfiability problems might be modeled nicely if we assume that, in each of $m$ independent clauses, the literals $x_j$ and $\bar{x}_j$ occur with respective probabilities $p$ and $q$, independently for $1 \le j \le n$, where $p + q \le 1$. Why is this *not* an interesting model as $n \to \infty$, when $p$ and $q$ are constant? *Hint:* What is the probability that $x_1 \ldots x_n = b_1 \ldots b_n$ satisfies all of the clauses, when $b_1 \ldots b_n$ is a given binary vector?

**214.** [*HM38*] Although the random model in the preceding exercise doesn't teach us how to solve SAT problems, it does lead to interesting mathematics: Let $0 < p < 1$ and consider the recurrence
$$
T_0 = 0; \qquad T_n = n + 2 \sum_{k=0}^{n-1} \binom{n}{k} p^k (1 - p)^{n-k} T_k, \quad \text{for } n > 0.
$$
- a) Find a functional relation satisfied by $T(z) = \sum_{n=0}^\infty T_n z^n / n!$.
- b) Deduce that we have $T(z) = z e^z \sum_{m=0}^\infty (2p)^m \prod_{k=0}^{m-1} (1 - e^{-p^k (1-p) z})$.
- c) Hence, if $p \ne 1/2$, we can use Mellin transforms (as in the derivation of 5.2.2–(50)) to show that $T_n = C_p n^\alpha \bigl(1 + \delta(n) + O(1/n)\bigr) + n/(1 - 2p)$, where $\alpha = 1/\lg(1/p)$, $C_p$ is a constant, and $\delta$ is a small "wobble" with $\delta(n) = \delta(pn)$.

**► 215.** [*HM28*] What is the expected profile of the search tree when a simple backtrack procedure is used to find all solutions to a random 3SAT problem with $m$ independent clauses on $n$ variables? (There is a node on level $l$ for every partial solution $x_1 \ldots x_l$ that doesn't contradict any of the clauses.) Compute these values when $m = 200$ and $n = 50$. Also estimate the total tree size when $m = \alpha n$, for fixed $\alpha$ as $n \to \infty$.

**216.** [*HM38*] (P. W. Purdom, Jr., and C. A. Brown.) Extend the previous exercise to a more sophisticated kind of backtracking, where all choices forced by unit clauses are

<!-- [Vol. 4B | Book Page 336 | PDF Page 356] -->
<a id="page-336"></a>

pursued before two-way branching is done. (The "pure literal rule" is not exploited, however, because it doesn't find all solutions.) Prove that the expected tree size is greatly reduced when $m = 200$ and $n = 50$. (An upper bound is sufficient.)

**217.** [*20*] True or false: If $A$ and $B$ are arbitrary clauses that are simultaneously satisfiable, and if $l$ is any literal, then the clause $C = (A \cup B) \setminus \{l, \bar{l}\}$ is also satisfiable. (We're thinking here of $A$, $B$, and $C$ as *sets* of literals, not as disjunctions of literals.)

**218.** [*20*] Express the formula $(x \vee A) \wedge (\bar{x} \vee B)$ in terms of the ternary operator $u \mathbin{?} v \mathbin{:} w$.

**► 219.** [*M20*] Formulate a general definition of the resolution operator $C = C' \diamond C''$ that (i) agrees with the text's definition when $C' = x \vee A'$ and $C'' = \bar{x} \vee A''$; (ii) applies to *arbitrary* clauses $C'$ and $C''$; (iii) has the property that $C' \wedge C''$ implies $C' \diamond C''$.

**220.** [*M24*] We say that clause $C$ *subsumes* clause $C'$, written $C \subseteq C'$, if $C' = \wp$ or if $C' \ne \wp$ and every literal of $C$ appears in $C'$.
- a) True or false: $C \subseteq C'$ and $C' \subseteq C''$ implies $C \subseteq C''$.
- b) True or false: $(C \vee \alpha) \diamond (C' \vee \alpha') \subseteq (C \diamond C') \vee \alpha \vee \alpha'$, with $\diamond$ as in exercise 219.
- c) True or false: $C' \subseteq C''$ implies $C \diamond C' \subseteq C \diamond C''$.
- d) The notation $C_1, \ldots, C_m \vdash C$ means that a resolution chain $C_1, \ldots, C_{m+r}$ exists with $C_{m+r} \subseteq C$, for some $r \ge 0$. Show that we might have $C_1, \ldots, C_m \vdash C$ even though $C$ cannot be obtained from $\{C_1, \ldots, C_m\}$ by successive resolutions $(104)$.
- e) Prove that if $C_1 \subseteq C_1'$, $\ldots$, $C_m \subseteq C_m'$, and $C_1', \ldots, C_m' \vdash C$, then $C_1, \ldots, C_m \vdash C$.
- f) Furthermore $C_1, \ldots, C_m \vdash C$ implies $C_1 \vee \alpha_1, \ldots, C_m \vee \alpha_m \vdash C \vee \alpha_1 \vee \cdots \vee \alpha_m$.

**221.** [*16*] Draw the search tree analogous to Fig. 81 that is implicitly traversed when Algorithm A is applied to the unsatisfiable clauses $\{\bar{1}\bar{2}, 2, \bar{2}\}$. Explain why it does *not* correspond to a resolution refutation that is analogous to Fig. 91.

**222.** [*M30*] (Oliver Kullmann, 2000.) Prove that, for every clause $C$ in a satisfiability problem $F$, there is an autarky satisfying $C$ if and only if $C$ cannot be used as the label of a source vertex in any resolution refutation of $F$.

**223.** [*HM40*] Step X9 deduces a binary clause that cannot be derived by resolution (see exercise 166). Prove that, nevertheless, the running time of Algorithm L on unsatisfiable input will never be less than the length of a shortest treelike refutation.

**224.** [*M20*] Given a resolution tree that refutes the axioms $F|\bar{x}$, show how to construct a resolution tree of the same size that either refutes the axioms $F$ or derives the clause $\{x\}$ from $F$ without resolving on the variable $x$.

**► 225.** [*M31*] (G. S. Tseytin, 1966.) If $T$ is any resolution tree that refutes a set of axioms $F$, show how to convert it to a *regular* resolution tree $T_r$ that refutes $F$, where $T_r$ is no larger than $T$.

**226.** [*M20*] If $\alpha$ is a node in a refutation tree, let $C(\alpha)$ be its label, and let $\|\alpha\|$ denote the number of leaves in its subtree. Show that, given a refutation tree with $N$ leaves, the Prover can find a node with $\|\alpha\| \le N/2^s$ for which the current assignment falsifies $C(\alpha)$, whenever the Delayer has scored $s$ points in the Prover–Delayer game.

**227.** [*M27*] Given an extended binary tree, exercise 7.2.1.6–124 explains how to label each node with its Horton–Strahler number. For example, the nodes at depth $2$ in Fig. 91 are labeled $1$, because their children have the labels $1$ and $0$; the root is labeled $3$.

Prove that the maximum score that the Delayer can guarantee, when playing the Prover–Delayer game for a set of unsatisfiable clauses $F$, is equal to the minimum possible Horton–Strahler root label in a tree refutation of $F$.

<!-- [Vol. 4B | Book Page 337 | PDF Page 357] -->
<a id="page-337"></a>

**► 228.** [*M21*] Stålmarck's refutation of $(99)$–$(101)$ actually obtains $\epsilon$ without using all of the axioms! Show that only about $1/3$ of those clauses are sufficient for unsatisfiability.

**► 229.** [*M21*] Continuing exercise 228, prove also that the set of clauses $(99)$, $(100')$, $(101)$ is unsatisfiable, where $(100')$ denotes $(100)$ restricted to the cases $i \le k$ and $j < k$.

**230.** [*M22*] Show that the clauses with $i \ne j$ in the previous exercise form a *minimal* unsatisfiable set: Removing any one of them leaves a satisfiable remainder.

**231.** [*M30*] (Sam Buss.) Refute the clauses of exercise 229 with a resolution chain of length $O(m^3)$. *Hint:* Derive the clauses $G_{ij} = (x_{ij} \vee x_{i(j+1)} \vee \cdots \vee x_{im})$ for $1 \le i \le j \le m$.

**► 232.** [*M28*] Prove that the clauses $\textit{fsnark}(q)$ of exercise 176 can be refuted by treelike resolution in $O(q^6)$ steps.

**233.** [*16*] Explain why $(105)$ satisfies $(104)$, by exhibiting $j(i)$ and $k(i)$ for $9 \le i \le 22$.

**234.** [*20*] Show that the Delayer can score at least $m$ points against any Prover who tries to refute the pigeonhole clauses $(106)$ and $(107)$.

**► 235.** [*30*] Refute those pigeonhole clauses with a chain of length $m(m + 3)2^{m-2}$.

**236.** [*48*] Is the chain in the previous exercise as short as possible?

**► 237.** [*28*] Show that a polynomial number of steps suffice to refute the pigeonhole clauses $(106)$, $(107)$, if the *extended resolution* trick is used to append new clauses.

**238.** [*HM21*] Complete the proof of Lemma B. *Hint:* Make $r \le \rho^{-b}$ when $W = b$.

**► 239.** [*M21*] What clauses $\alpha_0$ on $n$ variables make $\|\alpha_0 \vdash \epsilon\|$ as large as possible?

**► 240.** [*HM23*] Choose integers $f_{ij} \in \{1, \ldots, m\}$ uniformly at random, for $1 \le i \le 5$ and $0 \le j \le m$, and let $G_0$ be the bipartite graph with edges $a_j \text{---} b_k$ if and only if $k \in \{f_{1j}, \ldots, f_{5j}\}$. Show that $\Pr(G_0 \text{ satisfies the strong expansion condition } (108)) \ge 1/2$.

**241.** [*20*] Prove that any set of at most $m/3000$ pigeons can be matched to distinct holes, under the restricted pigeonhole constraints $G_0$ of Theorem B.

**242.** [*M20*] The pigeonhole axioms $(106)$ and $(107)$ are equivalent to the clauses $(15)$ and $(16)$ that arise if we try to color the complete graph $K_{m+1}$ with $m$ colors.

Suppose we include further axioms corresponding to $(17)$, namely
$$
(\bar{x}_{jk} \vee \bar{x}_{jk'}), \qquad \text{for } 0 \le j \le m \text{ and } 1 \le k < k' \le m.
$$
Does Theorem B still hold, or do these additional axioms decrease the refutation width?

**243.** [*HM31*] (E. Ben-Sasson and A. Wigderson.) Let $F$ be a set of $\lfloor \alpha n \rfloor$ random 3SAT clauses on $n$ variables, where $\alpha > 1/e$ is a given constant. For any clause $C$ on those variables, define $\mu(C) = \min\bigl\{|F'| \bigm| F' \subseteq F \text{ and } F' \vdash C\bigr\}$. Also let $V(F')$ denote the variables that occur in a given family of clauses $F'$.
- a) Prove that $|V(F')| \ge |F'|$ a.s., when $F' \subseteq F$ and $|F'| \le n/(2\alpha e^2)$.
- b) Therefore either $F$ is satisfiable or $\mu(\epsilon) > n/(2\alpha e^2)$, a.s.
- c) Let $n' = n/(1000000\alpha^4)$, and assume that $n' \ge 2$. Prove that $2|V(F')| - 3|F'| \ge n'/4$ q.s., when $F' \subseteq F$ and $n'/2 \le |F'| < n'$.
- d) Consequently either $F$ is satisfiable or $w(F \vdash \epsilon) \ge n'/4$, a.s.

**244.** [*M20*] If $A$ is a set of variables, let $[A]^0$ or $[A]^1$ stand for the set of all clauses that can be formed from $A$ with an even or odd number of negative literals, respectively; each clause should involve all of the variables. (For example, $[\{1, 2, 3\}]^1 = \{12\bar{3}, 1\bar{2}3, \bar{1}23, \bar{1}\bar{2}\bar{3}\}$.) If $A$ and $B$ are disjoint, express $[A \cup B]^0$ in terms of the sets $[A]^0$, $[A]^1$, $[B]^0$, $[B]^1$.

<!-- [Vol. 4B | Book Page 338 | PDF Page 358] -->
<a id="page-338"></a>

**► 245.** [*M27*] Let $G$ be a connected graph whose vertices $v \in V$ have each been labeled $0$ or $1$, where the sum of all labels is odd. We will construct clauses on the set of variables $e_{uv}$, one for each edge $u \text{---} v$ in $G$. The axioms are $\alpha(v) = [E(v)]^{l(v) \oplus 1}$ for each $v \in V$ (see exercise 244), where $E(v) = \{e_{uv} \mid u \text{---} v\}$ and $l(v)$ is the label of $v$.

For example, vertex $1$ of the graph below is shown as a black dot in order to indicate that $l(1) = 1$, while the other vertices appear as white dots and are labeled $l(2) = \cdots = l(6) = 0$. The graph and its axioms are

![Graph G on 6 vertices with edge labels a through h](../../assets/vol4b/ex_07_2_2_2_ex245_graph.png)

$$
\begin{aligned}
\alpha(1) &= \{af, \bar{a}\bar{f}\}, & \alpha(4) &= \{c\bar{d}, \bar{c}d\}, \\
\alpha(2) &= \{ab\bar{g}, a\bar{b}g, \bar{a}bg, \bar{a}\bar{b}\bar{g}\}, & \alpha(5) &= \{de\bar{h}, d\bar{e}h, \bar{d}eh, \bar{d}\bar{e}\bar{h}\}, \\
\alpha(3) &= \{bc\bar{h}, b\bar{c}h, \bar{b}ch, \bar{b}\bar{c}\bar{h}\}, & \alpha(6) &= \{ef\bar{g}, e\bar{f}g, \bar{e}fg, \bar{e}\bar{f}\bar{g}\}.
\end{aligned}
$$

Notice that, when $v$ has $d > 0$ neighbors in $G$, the set $\alpha(v)$ consists of $2^{d-1}$ clauses of size $d$. Furthermore, the axioms of $\alpha(v)$ are all satisfied if and only if
$$
\bigoplus_{e_{uv} \in E(v)} e_{uv} = l(v).
$$
If we sum this equation over all vertices $v$, mod $2$, we get $0$ on the left, because each edge $e_{uv}$ occurs exactly twice (once in $E(u)$ and once in $E(v)$). But we get $1$ on the right. Therefore the clauses $\alpha(G) = \bigcup_v \alpha(v)$ are unsatisfiable.
- a) The axioms $\alpha(G)|b$ and $\alpha(G)|\bar{b}$ in this example turn out to be $\alpha(G')$ and $\alpha(G'')$, where ![Graphs G' and G'' obtained by deleting edge b](../../assets/vol4b/ex_07_2_2_2_ex245a_graphs.png). Explain what happens in general.
- b) Let $\mu(C) = \min\bigl\{|V'| \bigm| V' \subseteq V \text{ and } \bigcup_{v \in V'} \alpha(v) \vdash C\bigr\}$, for every clause $C$ involving the variables $e_{uv}$. Show that $\mu(C) = 1$ for every axiom $C \in \alpha(G)$. What is $\mu(\epsilon)$?
- c) If $V' \subseteq V$, let $\partial V' = \{e_{uv} \mid u \in V' \text{ and } v \notin V'\}$. Prove that, if $\bigcup_{v \in V'} \alpha(v) \vdash C$ and $|V'| = \mu(C)$, every variable of $\partial V'$ appears in $C$.
- d) A nonbipartite cubic Ramanujan graph $G$ on $m$ vertices $V$ has three edges $v \text{---} v\rho$, $v \text{---} v\sigma$, $v \text{---} v\tau$ touching each vertex, where $\rho$, $\sigma$, and $\tau$ are permutations with the following properties: (i) $\rho = \rho^-$ and $\tau = \sigma^-$; (ii) $G$ is connected; (iii) If $V'$ is any subset of $s$ vertices, and if there are $t$ edges between $V'$ and $V \setminus V'$, then we have $s/(s + t) \le (s/m + 8)/9$. Prove that $w(\alpha(G) \vdash \epsilon) > m/78$.

**► 246.** [*M28*] (G. S. Tseytin.) Given a labeled graph $G$ with $m$ edges, $n$ vertices, and $N$ unsatisfiable clauses $\alpha(G)$ as in the previous exercise, explain how to refute those clauses with $O(mn + N)$ steps of *extended* resolution.

**247.** [*18*] Apply variable elimination to just five of the six clauses $(112)$, omitting `$1\bar{2}$'.

**248.** [*M20*] Formally speaking, SAT is the problem of evaluating the quantified formula
$$
\exists x_1 \ldots \exists x_{n-1} \exists x_n\, F(x_1, \ldots, x_{n-1}, x_n),
$$
where $F$ is a Boolean function given in CNF as a conjunction of clauses. Explain how to transform the CNF for $F$ into the CNF for $F'$ in the reduced problem
$$
\exists x_1 \ldots \exists x_{n-1}\, F'(x_1, \ldots, x_{n-1}), \quad F'(x_1, \ldots, x_{n-1}) = F(x_1, \ldots, x_{n-1}, 0) \vee F(x_1, \ldots, x_{n-1}, 1).
$$

**249.** [*18*] Apply Algorithm I to $(112)$ using Cook's Method IA.

**250.** [*25*] Since the clauses $R'$ in $(7)$ are satisfiable, Algorithm I might discover a solution without ever reaching step I4. Try, however, to make the choices in steps I2, I3, and I4 so that the algorithm takes as long as possible to discover a solution.

<!-- [Vol. 4B | Book Page 339 | PDF Page 359] -->
<a id="page-339"></a>

**► 251.** [*30*] Show that Algorithm I can prove the unsatisfiability of the anti-maximal-element clauses $(99)$–$(101)$ by making $O(m^3)$ resolutions, if suitably clairvoyant choices are made in steps I2, I3, and I4.

**252.** [*M26*] Can the unsatisfiability of $(99)$–$(101)$ be proved in polynomial time by repeatedly performing variable elimination and subsumption?

**► 253.** [*18*] What are the next two clauses learned if decision `$5$' follows next after $(114)$?

**254.** [*16*] Given the binary clauses $\{12, \bar{1}3, \bar{2}\bar{3}, \bar{2}\bar{4}, \bar{3}4\}$, what clause will a CDCL solver learn first if it begins by deciding that $1$ is true?

**► 255.** [*20*] Construct a satisfiability problem with ternary clauses, for which a CDCL solver that is started with decision literals `$1$', `$2$', `$3$' on levels $1$, $2$, and $3$ will learn the clause `$45$' after a conflict on level $3$.

**256.** [*20*] How might the clause `${**}$' in Table 3 have been easily learned?

**► 257.** [*30*] (Niklas Sörensson.) A literal $\bar{l}$ is said to be *redundant*, with respect to a given clause $c$ and the current trail, if $l$ is in the trail and either (i) $l$ is defined at level $0$, or (ii) $l$ is not a decision literal and every false literal in $l$'s reason is either in $c$ or (recursively) redundant. (This definition is stronger than the special cases by which $(115)$ reduces to $(116)$, because $\bar{l}$ itself needn't belong to $c$.) If, for example, $c = (\bar{l}' \vee \bar{b}_1 \vee \bar{b}_2 \vee \bar{b}_3 \vee \bar{b}_4)$, let the reason for $b_4$ be $(b_4 \vee \bar{b}_1 \vee \bar{a}_1)$, where the reason for $a_1$ is $(a_1 \vee \bar{b}_2 \vee \bar{a}_2)$ and the reason for $a_2$ is $(a_2 \vee \bar{b}_1 \vee \bar{b}_3)$. Then $\bar{b}_4$ is redundant, because $\bar{a}_2$ and $\bar{a}_1$ are redundant.
- a) Suppose $c = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$ is a newly learned clause. Prove that if $\bar{b}_j \in c$ is redundant, some other $\bar{b}_i \in c$ became false on the same level of the trail as $\bar{b}_j$ did.
- b) Devise an efficient algorithm that discovers all of the redundant literals $\bar{b}_i$ in a given newly learned clause $c = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$. *Hint:* Use stamps.

**258.** [*21*] A non-decision literal $l$ in Algorithm C's trail always has a reason $R_l = (l_0 \vee l_1 \vee \cdots \vee l_{k-1})$, where $l_0 = l$ and $\bar{l}_1$, $\ldots$, $\bar{l}_{k-1}$ precede $l$ in the trail. Furthermore, the algorithm discovered this clause while looking at the watch list of $l_1$. True or false: $\bar{l}_2$, $\ldots$, $\bar{l}_{k-1}$ precede $\bar{l}_1$ in the trail. *Hint:* Consider Table 3 and its sequel.

**259.** [*M20*] Can $\text{ACT}(j)$ exceed $\text{ACT}(k)$ for values of $\rho$ near $0$ or $1$, but not for *all* $\rho$?

**260.** [*18*] Describe in detail step C1's setting-up of $\text{MEM}$, the watch lists, and the trail.

**261.** [*21*] The main loop of Algorithm C is the unit-propagation process of steps C3 and C4. Describe the low-level details of link adjustment, etc., to be done in those steps.

**262.** [*20*] What low-level operations underlie changes to the heap in steps C6–C8?

**263.** [*21*] Write out the gory details by which step C7 constructs a new clause and step C9 puts it into the data structures of Algorithm C.

**264.** [*20*] Suggest a way by which Algorithm C could indicate progress by displaying "move codes" analogous to those of Algorithms A, B, D, and L. (See exercise 142.)

**265.** [*21*] Describe several circumstances in which the watched literals $l_0$ and/or $l_1$ of a clause $c$ actually become false during the execution of Algorithm C.

**266.** [*20*] In order to keep from getting into a rut, CDCL solvers are often designed to make decisions at random, with a small probability $p$ (say $p = .02$), instead of always choosing a variable of maximum activity. How would this policy change step C6?

**► 267.** [*25*] Instances of SAT often contain numerous binary clauses, which are handled efficiently by the unit-propagation loop $(62)$ of Algorithm L but not by the corresponding loop in step C3 of Algorithm C. (The technique of watched literals is great for long

<!-- [Vol. 4B | Book Page 340 | PDF Page 360] -->
<a id="page-340"></a>

clauses, but it is comparatively cumbersome for short ones.) What additional data structures will speed up Algorithm C's inner loop, when binary clauses are abundant?

**268.** [*21*] When Algorithm C makes a literal false at level $0$ of the trail, we can remove it from all of the clauses. Such updating might take a long time, if we did it "eagerly"; but there's a lazy way out: We can delete a permanently false literal if we happen to encounter it in step C3 while looking for a new literal to watch (see exercise 261).

Explain how to adapt the $\text{MEM}$ data structure conventions so that such deletions can be done *in situ*, without copying clauses from one location into another.

**269.** [*23*] Suppose Algorithm C reaches a conflict at level $d$ of the trail, after having chosen the decision literals $u_1$, $u_2$, $\ldots$, $u_d$. Then the "trivial clause" $(\bar{l}' \vee \bar{u}_1 \vee \cdots \vee \bar{u}_{d'})$ must be true if the given clauses are satisfiable, where $l'$ and $d'$ are defined in step C7.
- a) Show that, if we start with the clause $(\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$ that is obtained in step C7 and then resolve it somehow with zero or more known clauses, we can always reach a clause that subsumes the trivial clause.
- b) Sometimes, as in $(115)$, the clause that is slated to be learned in step C9 is much longer than the trivial clause. Construct an example in which $d = 3$, $d' = 1$, and $r = 10$, yet none of $\bar{b}_1$, $\ldots$, $\bar{b}_r$ are redundant in the sense of exercise 257.
- c) Suggest a way to improve Algorithm C accordingly.

**270.** [*25*] (*On-the-fly subsumption.*) The intermediate clauses that arise in step C7, immediately after resolving with a reason $R_l$, occasionally turn out to be equal to the shorter clause $R_l \setminus l$. In such cases we have an opportunity to *strengthen* that clause by deleting $l$ from it, thus making it potentially more useful in the future.
- a) Construct an example where two clauses can each be subsumed in this way while resolving a single conflict. The subsumed clauses should both contain two literals assigned at the current level in the trail, as well as one literal from a lower level.
- b) Show that it's easy to recognize such opportunities, and to strengthen such clauses efficiently, by modifying the steps of answer 263.

**► 271.** [*25*] The sequence of learned clauses $C_1$, $C_2$, $\ldots$ often includes cases where $C_i$ subsumes its immediate predecessor, $C_{i-1}$. In such cases we might as well *discard* $C_{i-1}$, which appears at the very end of $\text{MEM}$, and store $C_i$ in its place, unless $C_{i-1}$ is still in use as a reason for some literal on the trail. (For example, more than $8{,}600$ of the $52{,}000$ clauses typically learned from $\textit{waerden}(3, 10; 97)$ by Algorithm C can be discarded in this way. Such discards are different from the on-the-fly subsumptions considered in exercise 270, because the subsumed $C_{i-1}$ includes only one literal from its original conflict level; furthermore, learned clauses have usually been significantly simplified by the procedure of exercise 257, unless they're trivial.)

Design an efficient way to discover when $C_{i-1}$ can be safely discarded.

**272.** [*30*] Experiment with the following idea: The clauses of $\textit{waerden}(j, k; n)$ are symmetrical under reflection, in the sense that they remain unchanged overall if we replace $x_k$ by $x_k^R = x_{n+1-k}$ for $1 \le k \le n$. Therefore, whenever Algorithm C learns a clause $C = (\bar{l}' \vee \bar{b}_1 \vee \cdots \vee \bar{b}_r)$, it is also entitled to learn the reflected clause $C^R = (\bar{l}^{\prime R} \vee \bar{b}_1^R \vee \cdots \vee \bar{b}_r^R)$.

**273.** [*27*] A clause $C$ that is learned from $\textit{waerden}(j, k; n)$ is valid also with respect to $\textit{waerden}(j, k; n')$ when $n' > n$; and so are the clauses $C + i$ that are obtained by adding $i$ to each literal of $C$, for $1 \le i \le n' - n$. For example, the fact that `$35$' follows from $\textit{waerden}(3, 3; 7)$ allows us to add the clauses $35$, $46$, $57$ to $\textit{waerden}(3, 3; 9)$.
- a) Exploit this idea to speed up the calculation of van der Waerden numbers.

<!-- [Vol. 4B | Book Page 341 | PDF Page 361] -->
<a id="page-341"></a>

- b) Explain how to apply it also to bounded model checking.

**274.** [*35*] Algorithm C sets the "reason" for a literal $l$ as soon as it notices a clause that forces $l$ to be true. Later on, other clauses that force $l$ are often encountered, in practice; but Algorithm C ignores them, even though one of them might be a "better reason." (For example, another forcing clause might be significantly shorter.) Explore a modification of Algorithm C that tries to improve the reasons of non-decision literals.

**► 275.** [*22*] Adapt Algorithm C to the problem of finding the lexicographically smallest solution to a satisfiability problem, by incorporating the ideas of exercise 109.

**276.** [*M15*] True or false: If $F$ is a family of clauses and $L$ is a set of strictly distinct literals, then $F \wedge L \vdash_1 \epsilon$ if and only if $(F|L) \vdash_1 \epsilon$.

**277.** [*M18*] If $(C_1, \ldots, C_t)$ is a certificate of unsatisfiability for $F$, and if all clauses of $F$ have length $\ge 2$, prove that some $C_i$ is a unit clause.

**278.** [*22*] Find a six-step certificate of unsatisfiability for $\textit{waerden}(3, 3; 9)$.

**279.** [*M20*] True or false: Every unsatisfiable 2SAT problem has a certificate `$(l, \epsilon)$'.

**► 280.** [*M26*] The problem $\textit{cook}(j, k)$ consists of all $\binom{n}{j}$ positive $j$-clauses and all $\binom{n}{k}$ negative $k$-clauses on $\{1, \ldots, n\}$, where $n = j + k - 1$. For example, $\textit{cook}(2, 3)$ is
$$
\{12, 13, 14, 23, 24, 34, \bar{1}\bar{2}\bar{3}, \bar{1}\bar{2}\bar{4}, \bar{1}\bar{3}\bar{4}, \bar{2}\bar{3}\bar{4}\}.
$$
- a) Why are these clauses obviously unsatisfiable?
- b) Find a totally positive certificate for $\textit{cook}(j, k)$, of length $\binom{n-1}{j-1}$.
- c) Prove in fact that Algorithm C always learns *exactly* $\binom{n-1}{j-1}$ clauses when it proves the unsatisfiability of $\textit{cook}(j, k)$, if $M_{\text{p}} = M_{\text{f}} = \infty$ (no purging or flushing).

**281.** [*21*] Construct a certificate of unsatisfiability that refutes $(99)$, $(100)$, $(101)$.

**► 282.** [*M33*] Construct a certificate of unsatisfiability for the clauses $\textit{fsnark}(q)$ of exercise 176 when $q \ge 3$ is odd, using $O(q)$ clauses, all having length $\le 4$. *Hint:* Include the clauses $(\bar{a}_{j,p} \vee \bar{e}_{j,p})$, $(\bar{a}_{j,p} \vee \bar{f}_{j,p})$, $(\bar{e}_{j,p} \vee \bar{f}_{j,p})$, and $(a_{j,p} \vee e_{j,p} \vee f_{j,p})$ for $1 \le j \le q$, $1 \le p \le 3$.

**283.** [*HM46*] Does Algorithm C solve the flower snark problem in linear time? More precisely, let $p_q(M)$ be the probability that the algorithm refutes $\textit{fsnark}(q)$ while making at most $M$ references to $\text{MEM}$. Is there a constant $N$ such that $p_q(Nq) > \frac{1}{2}$ for all $q$?

**284.** [*23*] Given $F$ and $(C_1, \ldots, C_t)$, a certificate-checking program tests condition $(119)$ by verifying that $F$ and clauses $C_1$, $\ldots$, $C_{i-1}$ will force a conflict when they are augmented by the unit literals of $\bar{C}_i$. While doing this, it can mark each clause of $F \cup \{C_1, \ldots, C_{i-1}\}$ that was reduced to a unit during the forcing process; then the truth of $C_i$ does not depend on the truth of any unmarked clause.

In practice, many clauses of $F$ are never marked at all, hence $F$ will remain unsatisfiable even if we leave them out. Furthermore, many clauses $C_i$ are not marked during the verification of any of their successors, $\{C_{i+1}, \ldots, C_t\}$; such clauses $C_i$ needn't be verified, nor need we mark any of the clauses on which they depend.

Therefore we can save work by checking the certificate backwards: Start by marking the final clause $C_t$, which is $\epsilon$ and always needs to be verified. Then, for $i = t$, $t - 1$, $\ldots$, check $C_i$ only if it has been marked.

The unit propagations can all be done without recording the "reason" $R_l$ that has caused any literal $l$ to be forced. In practice, however, many of the forced literals don't actually contribute to the conflicts that arise, and we don't want to mark any clauses that aren't really involved.

Explain how to use reasons, as in Algorithm C, so that clauses are marked by the verifier only if they actually participate in the proof of a marked clause $C_i$.

<!-- [Vol. 4B | Book Page 342 | PDF Page 362] -->
<a id="page-342"></a>

**285.** [*19*] Using the data in Fig. 93, the text observes that Eq. $(124)$ gives $j = 95$, $s_j = 3081$, and $m_j = 59$ when $\alpha = \frac{15}{16}$. What are $j$, $s_j$, and $m_j$ when (a) $\alpha = \frac{9}{16}$? (b) $\alpha = \frac{1}{2}$? (c) $\alpha = \frac{7}{16}$? Also compare the effectiveness of different $\alpha$'s by computing the number $b_j$ of "black" clauses (those with $0 < \text{RANGE}(c) < j$ that proved to be useful).

**286.** [*M24*] What choice of signatures-to-keep in Fig. 93 is *optimum*, in the sense that it maximizes $\sum b_{pq} x_{pq}$ subject to the conditions $\sum a_{pq} x_{pq} \le 3114$, $x_{pq} \in \{0, 1\}$, and $x_{pq} \ge x_{p'q'}$ for $1 \le p \le p' \le 7$, $0 \le q \le q' \le 8$? Here $a_{pq}$ and $b_{pq}$ are the areas of the gray and black clauses that have signature $(p, q)$, as given by the matrices in the text. [This is a special case of the "knapsack problem with a partial ordering."]

**287.** [*25*] What changes to Algorithm C are necessary to make it do a "full run," and later to learn from all of the conflicts that arose during that run?

**288.** [*28*] Spell out the details of computing $\text{RANGE}$ scores and then compressing the database of learned clauses, during a round of purging.

**289.** [*M20*] Assume that the $k$th round of purging begins with $y_k$ clauses in memory after $k\Delta + \binom{k}{2}\delta$ clauses have been learned, and that purging removes $\frac{1}{2}y_k$ of those clauses. Find a closed formula for $y_k$ as a function of $k$.

**290.** [*17*] Explain how to find $x_k$, the unassigned variable of maximum activity that is used for flushing literals. *Hint:* It's in the $\text{HEAP}$ array.

**291.** [*20*] In the text's hypothetical scenario about flushing Table 3 back to level $15$, why will $49$ soon appear on the trail, instead of $\overline{49}$?

**292.** [*M21*] How large can $\text{AGILITY}$ get after repeatedly executing $(127)$?

**293.** [*21*] Spell out the details of updating $M_{\text{f}}$ to $M + \Delta_{\text{f}}$ when deciding whether or not to flush. Also compute the agility threshold that's specified in Table 4. *Hint:* See $(131)$.

**294.** [*HM21*] For each binary vector $\alpha = x_1 x_2 x_3 x_4$, find the generating function $g_\alpha(z) = \sum_{j=0}^\infty p_{\alpha,j} z^j$, where $p_{\alpha,j}$ is the probability that Algorithm P will solve the seven clauses of $(7)$ after making exactly $j$ flips, given the initial values $\alpha$ in step P1. Deduce the mean and variance of the number of steps needed to find a solution.

**295.** [*M23*] Algorithm P often finds solutions much more quickly than predicted by Corollary W. But show that some 3SAT clauses will indeed require $\Omega((4/3)^n)$ trials.

**296.** [*HM20*] Complete the proof of Theorem U by (approximately) maximizing the quantity $f(p, q)$ in $(129)$. *Hint:* Consider $f(p + 1, q)/f(p, q)$.

**► 297.** [*HM26*] (Emo Welzl.) Let $G_q(z) = \sum_p C_{p,p+q-1} (z/3)^{p+q} (2z/3)^p$ be the generating function for stopping time $t = 2p + q$ when $Y_0 = q$ in the proof of Theorem U.
- a) Find a closed form for $G_q(z)$, using formulas from Section 7.2.1.6.
- b) Explain why $G_q(1)$ is less than $1$.
- c) Evaluate and interpret the quantity $G_q'(1)/G_q(1)$.
- d) Use Markov's inequality to bound the probability that $Y_t = 0$ for some $t \le N$.
- e) Show that Corollary W follows from this analysis.

**298.** [*HM22*] Generalize Theorem U and Corollary W to the case where each clause has at most $k$ literals, where $k \ge 3$.

**299.** [*HM23*] Continuing the previous exercise, investigate the case $k = 2$.

**► 300.** [*25*] Modify Algorithm P so that it can be implemented with bitwise operations, thereby running (say) $64$ independent trials simultaneously.

**► 301.** [*25*] Discuss implementing the algorithm of exercise 300 efficiently on `MMIX`.

<!-- [Vol. 4B | Book Page 343 | PDF Page 363] -->
<a id="page-343"></a>

**302.** [*26*] Expand the text's high-level description of steps W4 and W5, by providing low-level details about exactly what the computer should do.

**303.** [*HM20*] Solve exercise 294 with Algorithm W in place of Algorithm P.

**304.** [*HM34*] Consider the 2SAT problem with $n(n - 1)$ clauses $(\bar{x}_j \vee x_k)$ for all $j \ne k$. Find the generating functions for the number of flips taken by Algorithms P and W. *Hint:* Exercises 1.2.6–68 and MPR–105 are helpful for finding the exact formulas.

**► 305.** [*HM29*] Add one more clause, $(\bar{x}_1 \vee \bar{x}_2)$, to the previous exercise and find the resulting generating functions when $n = 4$. What happens when $p = 0$ in Algorithm W?

**► 306.** [*HM32*] (Luby, Sinclair, and Zuckerman, 1993.) Consider a "Las Vegas algorithm" that succeeds or fails; it succeeds at step $t$ with probability $p_t$, and fails with probability $p_\infty < 1$. Let $q_t = p_1 + p_2 + \cdots + p_t$ and $E_t = p_1 + 2p_2 + \cdots + t p_t$; also let $E_\infty = \infty$ if $p_\infty > 0$, otherwise $E_\infty = \sum_t t p_t$. (The latter sum might be $\infty$.)
- a) Suppose we abort the algorithm and restart it again, whenever the first $N$ steps have not succeeded. Show that if $q_N > 0$, this strategy will succeed after performing an average of $l(N) < \infty$ steps. What is $l(N)$?
- b) Compute $l(N)$ when $p_m = \frac{m}{n}$, $p_\infty = \frac{n-m}{n}$, otherwise $p_t = 0$, where $1 \le m \le n$.
- c) Given the uniform distribution, $p_t = \frac{1}{n}$ for $1 \le t \le n$, what is $l(N)$?
- d) Find all probability distributions such that $l(N) = l(1)$ for all $N \ge 1$.
- e) Find all probability distributions such that $l(N) = l(n)$ for all $N \ge n$.
- f) Find all probability distributions such that $q_{n+1} = 1$ and $l(n) \le l(n + 1)$.
- g) Find all probability distributions such that $q_3 = 1$ and $l(1) < l(3) < l(2)$.
- h) Let $l = \inf_{N \ge 1} l(N)$, and let $N^*$ be the least positive integer such that $l(N^*) = l$, or $\infty$ if no such integer exists. Prove that $N^* = \infty$ implies $l = E_\infty < \infty$.
- i) Find $N^*$ for the probability distribution $p_t = [t > n]/\bigl((t - n)(t + 1 - n)\bigr)$, given $n \ge 0$.
- j) Exhibit a simple example of a probability distribution for which $N^* = \infty$.
- k) Let $L = \min_{t \ge 1} t/q_t$. Prove that $l \le L \le 2l - 1$.

**307.** [*HM28*] Continuing exercise 306, consider a more general strategy defined by an infinite sequence of positive integers $(N_1, N_2, \ldots)$: "Set $j \leftarrow 0$; then, while success has not yet been achieved, set $j \leftarrow j + 1$ and run the algorithm with cutoff parameter $N_j$."
- a) Explain how to compute $\text{E}X$, where $X$ is the number of steps taken before this strategy succeeds.
- b) Let $T_j = N_1 + \cdots + N_j$. Prove that $\text{E}X = \sum_{j=1}^\infty \Pr(T_{j-1} < X \le T_j)\, l(N_j)$, if we have $q_{N_j} > 0$ for all $j$.
- c) Consequently the steady strategy $(N^*, N^*, \ldots)$ is best: $\text{E}X \ge l(N^*) = l$.
- d) Given $n$, exercise 306(b) defines $n$ simple probability distributions $p^{(m)}$ that have $l(N^*) = n$, but the value of $N^* = m$ is different in each case. Prove that any sequence $(N_1, N_2, \ldots)$ must have $\text{E}X > \frac{1}{4}n H_n - \frac{1}{2}n = \frac{1}{4}l H_l - \frac{1}{2}l$ on at least one of those $p^{(m)}$. *Hint:* Consider the smallest $r$ such that, for each $m$, the probability is $\ge \frac{1}{2}$ that $r$ trial runs suffice; show that $\ge n/(2m)$ of $\{N_1, \ldots, N_r\}$ are $\ge m$.

**308.** [*M29*] This exercise explores the "reluctant doubling" sequence $(130)$.
- a) What is the smallest $n$ such that $S_n = 2^a$, given $a \ge 0$?
- b) Show that $\{n \mid S_n = 1\} = \{2k + 1 - \nu k \mid k \ge 0\}$; hence the generating function $\sum_n z^n [S_n = 1]$ is the infinite product $z(1 + z)(1 + z^3)(1 + z^7)(1 + z^{15})\ldots\,$.
- c) Find similar expressions for $\{n \mid S_n = 2^a\}$ and $\sum_n z^n [S_n = 2^a]$.
- d) Let $\Sigma(a, b, k) = \sum_{n=1}^{r(a,b,k)} S_n$, where $S_{r(a,b,k)}$ is the $2^b k$th occurrence of $2^a$ in $\langle S_n \rangle$. For example, $\Sigma(1, 0, 3) = S_1 + \cdots + S_{10} = 16$. Evaluate $\Sigma(a, b, 1)$ in closed form.
- e) Show that $\Sigma(a, b, k + 1) - \Sigma(a, b, k) \le (a + b + 2k - 1)2^{a+b}$, for all $k \ge 1$.
