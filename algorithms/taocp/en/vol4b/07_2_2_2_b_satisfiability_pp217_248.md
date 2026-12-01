<!-- [Vol. 4B | Book Page 217 | PDF Page 237] -->
<a id="page-217"></a>

is found, because $5$ is cyclically after $6$; we want to look at $7$ before $5$, instead of revisiting more-or-less the same clauses. After $6$ has been chosen, $9$ is inserted at the left, because the watch list for $\bar{9}$ becomes nonempty. After backtracking, variables $8, 7, 9, 6$ are successively inserted at the left as they lose their forced values.

![Fig. 82. The search tree that is implicitly traversed by Algorithm D, when that algorithm is applied to the eight unsatisfiable clauses R defined in (6).](../../assets/vol4b/fig_07_2_2_2_82_alg_d_search_tree.png)

> **Fig. 82.** The search tree that is implicitly traversed by Algorithm D, when that algorithm is applied to the eight unsatisfiable clauses $R$ defined in (6). Branch nodes are labeled with the variable being tested; leaf nodes are labeled with a clause that is found to be contradicted. When the right child of a branch node is a leaf, the left branch was forced by a conditional unary clause.

The following algorithm represents the active ring by giving a $\texttt{NEXT}$ field to each variable, with $x_{\texttt{NEXT}(k)}$ the successor of $x_k$. The ring is accessed via "head" and "tail" pointers $h$ and $t$ at the left and right, with $h = \texttt{NEXT}(t)$. If the ring is empty, however, $t = 0$, and $h$ is undefined.

**Algorithm D** (*Satisfiability by cyclic DPLL*). Given nonempty clauses $C_1 \land \dots \land C_m$ on $n > 0$ Boolean variables $x_1\dots x_n$, represented with lazy data structures and an active ring as explained above, this algorithm finds a solution if and only if the clauses are satisfiable. It records its current progress in an array $h_1\dots h_n$ of indices and an array $m_0\dots m_n$ of "moves," whose significance is explained below.
- **D1.** [Initialize.] Set $m_0 \leftarrow d \leftarrow h \leftarrow t \leftarrow 0$, and do the following for $k = n, n - 1, \dots, 1$: Set $x_k \leftarrow -1$ (denoting an unset value); if $W_{2k} \ne 0$ or $W_{2k+1} \ne 0$, set $\texttt{NEXT}(k) \leftarrow h$, $h \leftarrow k$, and if $t = 0$ also set $t \leftarrow k$. Finally, if $t \ne 0$, complete the active ring by setting $\texttt{NEXT}(t) \leftarrow h$.
- **D2.** [Success?] Terminate if $t = 0$ (all clauses are satisfied). Otherwise set $k \leftarrow t$.
- **D3.** [Look for unit clauses.] Set $h \leftarrow \texttt{NEXT}(k)$ and use the subroutine in exercise 129 to compute $f \leftarrow [2h \text{ is a unit}] + 2[2h + 1 \text{ is a unit}]$. If $f = 3$, go to D7. If $f = 1$ or $2$, set $m_{d+1} \leftarrow f + 3$, $t \leftarrow k$, and go to D5. Otherwise, if $h \ne t$, set $k \leftarrow h$ and repeat this step.
- **D4.** [Two-way branch.] Set $h \leftarrow \texttt{NEXT}(t)$ and $m_{d+1} \leftarrow [W_{2h} = 0 \text{ or } W_{2h+1} \ne 0]$.
- **D5.** [Move on.] Set $d \leftarrow d + 1$, $h_d \leftarrow k \leftarrow h$. If $t = k$, set $t \leftarrow 0$; otherwise delete variable $k$ from the ring by setting $\texttt{NEXT}(t) \leftarrow h \leftarrow \texttt{NEXT}(k)$.
- **D6.** [Update watches.] Set $b \leftarrow (m_d + 1) \bmod 2$, $x_k \leftarrow b$, and clear the watch list for $\bar{x}_k$ (see exercise 130). Return to D2.

<!-- [Vol. 4B | Book Page 218 | PDF Page 238] -->
<a id="page-218"></a>

- **D7.** [Backtrack.] Set $t \leftarrow k$. While $m_d \ge 2$, set $k \leftarrow h_d$, $x_k \leftarrow -1$; if $W_{2k} \ne 0$ or $W_{2k+1} \ne 0$, set $\texttt{NEXT}(k) \leftarrow h$, $h \leftarrow k$, $\texttt{NEXT}(t) \leftarrow h$; and set $d \leftarrow d - 1$.
- **D8.** [Failure?] If $d > 0$, set $m_d \leftarrow 3 - m_d$, $k \leftarrow h_d$, and return to D6. Otherwise terminate the algorithm (because the clauses aren't satisfiable). $\blacksquare$

The move codes of this algorithm are slightly different from the earlier ones:
- $m_j = 0$ means we're trying $x_{h_j} = 1$ and haven't yet tried $x_{h_j} = 0$.
- $m_j = 1$ means we're trying $x_{h_j} = 0$ and haven't yet tried $x_{h_j} = 1$.
- $m_j = 2$ means we're trying $x_{h_j} = 1$ after $x_{h_j} = 0$ has failed.
- $m_j = 3$ means we're trying $x_{h_j} = 0$ after $x_{h_j} = 1$ has failed.
- $m_j = 4$ means we're trying $x_{h_j} = 1$ because it's forced by a unit clause.
- $m_j = 5$ means we're trying $x_{h_j} = 0$ because it's forced by a unit clause.

As before, the number of two-way branch nodes in the implicit search tree is the number of times that $m_j$ is set to $0$ or $1$.

#### Comparison of the algorithms.

OK, we've just seen three rudimentary SAT solvers. How well do they actually do? Detailed performance statistics will be given later in this section, after we've studied several more algorithms. But a brief quantitative study of Algorithms A, B, and D now will give us some concrete facts with which we can calibrate our expectations before moving on.

Consider, for example, $\textit{langford}(n)$, the problem of Langford pairs. This problem is typical of SAT instances where many unit clauses arise during the computation. For example, when Algorithm D is applied to $\textit{langford}(5)$, it reaches a stage where the move codes are

$$m_1 m_2\dots m_d \;=\; 1255555555555555114545545, \tag{60}$$

indicating only four two-way branches (the $1$s and the $2$) amongst a sea of forced moves (the $4$s and the $5$s). We therefore expect Algorithm D to outperform Algorithms A and B, which don't capitalize on unit clauses.

Sure enough, Algorithm D wins (slightly), even on a small example such as $\textit{langford}(5)$, which has 213 clauses, 480 cells, 28 variables. The detailed stats are

$$\begin{array}{ll}
\text{Algorithm A:} & 5379 + 108952\text{ mems, } 10552\text{ bytes, } 705\text{ nodes.} \\
\text{Algorithm B:} & 1206 + 30789\text{ mems, } 4320\text{ bytes, } 771\text{ nodes.} \\
\text{Algorithm D:} & 1417 + 28372\text{ mems, } 4589\text{ bytes, } 11\text{ nodes.}
\end{array}$$

(Here "$5379 + 108952\text{ mems}$" means that 5379 memory accesses were made while initializing the data structures before the algorithm began; then the algorithm itself accessed octabytes of memory 108,952 times.) Notice that Algorithm B is more than thrice as fast as Algorithm A in this example, although it makes 771 two-way branches instead of 705. Algorithm A needs fewer nodes, because it recognizes pure literals; but Algorithm B does much less work per node. Algorithm D, on the other hand, works very hard at each node, yet comes out ahead because its decision-making choices reduce the search to only a few nodes.

<!-- [Vol. 4B | Book Page 219 | PDF Page 239] -->
<a id="page-219"></a>

These differences become more dramatic when we consider larger problems. For instance, $\textit{langford}(9)$ has 1722 clauses, 3702 cells, 104 variables, and we find

$$\begin{array}{ll}
\text{Algorithm A:} & 332.0\text{ megamems, } 77216\text{ bytes, } 1{,}405{,}230\text{ nodes.} \\
\text{Algorithm B:} & 53.4\text{ megamems, } 31104\text{ bytes, } 1{,}654{,}352\text{ nodes.} \\
\text{Algorithm D:} & 23.4\text{ megamems, } 32057\text{ bytes, } 6093\text{ nodes.}
\end{array}$$

And with $\textit{langford}(13)$'s 5875 clauses, 12356 cells, 228 variables, the results are

$$\begin{array}{ll}
\text{Algorithm A:} & 2699.1\text{ gigamems, } 253.9\text{ kilobytes, } 8.7\text{ giganodes.} \\
\text{Algorithm B:} & 305.2\text{ gigamems, } 101.9\text{ kilobytes, } 10.6\text{ giganodes.} \\
\text{Algorithm D:} & 71.7\text{ gigamems, } 104.0\text{ kilobytes, } 14.0\text{ meganodes.}
\end{array}$$

Mathematicians will recall that, at the beginning of Chapter 7, we used elementary reasoning to prove the unsatisfiability of $\textit{langford}(4k + 1)$ for all $k$. Evidently SAT solvers have great difficulty discovering this fact, even when $k$ is fairly small. We are using that problem here as a benchmark test, not because we recommend replacing mathematics by brute force! Its unsatisfiability actually enhances its utility as a benchmark, because algorithms for satisfiability are more easily compared with respect to unsatisfiable instances: Extreme variations in performance occur when clauses are satisfiable, because solutions can be found purely by luck. Still, we might as well see what happens when our three algorithms are set loose on the satisfiable problem $\textit{langford}(16)$, which turns out to be "no sweat." Its 11494 clauses, 23948 cells, and 352 variables lead to the statistics

$$\begin{array}{ll}
\text{Algorithm A:} & 11262.6\text{ megamems, } 489.2\text{ kilobytes, } 28.8\text{ meganodes.} \\
\text{Algorithm B:} & 932.1\text{ megamems, } 196.2\text{ kilobytes, } 40.9\text{ meganodes.} \\
\text{Algorithm D:} & 4.9\text{ megamems, } 199.4\text{ kilobytes, } 167\text{ nodes.}
\end{array}$$

Algorithm D is certainly our favorite so far, based on the *langford* data. But it is far from a panacea, because it loses badly to the lightweight Algorithm B on other problems. For example, the 2779 unsatisfiable clauses, 11662 cells, and 97 variables of $\textit{waerden}(3, 10; 97)$ yield

$$\begin{array}{ll}
\text{Algorithm A:} & 150.9\text{ gigamems, } 212.8\text{ kilobytes, } 106.7114\text{ meganodes.} \\
\text{Algorithm B:} & 6.2\text{ gigamems, } 71.2\text{ kilobytes, } 106.7116\text{ meganodes.} \\
\text{Algorithm D:} & 1430.4\text{ gigamems, } 72.1\text{ kilobytes, } 102.7\text{ meganodes.}
\end{array}$$

And $\textit{waerden}(3, 10; 96)$'s 2721 satisfiable clauses, 11418 cells, 96 variables give us

$$\begin{array}{ll}
\text{Algorithm A:} & 96.9\text{ megamems, } 208.3\text{ kilobytes, } 72.9\text{ kilonodes.} \\
\text{Algorithm B:} & 12.4\text{ megamems, } 69.8\text{ kilobytes, } 207.7\text{ kilonodes.} \\
\text{Algorithm D:} & 57962.8\text{ megamems, } 70.6\text{ kilobytes, } 4447.7\text{ kilonodes.}
\end{array}$$

In such cases unit clauses don't reduce the search tree size by very much, so we aren't justified in spending so much time per node.

#### \*Speeding up by working harder.

Algorithms A, B, and D are OK on smallish problems, but they cannot really cope with the larger instances of SAT that have arisen in our examples. Significant enhancements are possible if we are willing to do more work and to develop more elaborate algorithms.

Mathematicians generally strive for nice, short, elegant proofs of theorems; and computer scientists generally aim for nice, short, elegant sequences of steps

<!-- [Vol. 4B | Book Page 220 | PDF Page 240] -->
<a id="page-220"></a>

with which a problem can quickly be solved. But some theorems have no short proofs, and some problems cannot be solved efficiently with short programs.

Let us therefore adopt a new attitude, at least temporarily, by fearlessly deciding to throw lots of code at SAT: Let's look at the bottlenecks that hinder Algorithm D on large problems, and let's try to devise new methods that will streamline the calculations even though the resulting program might be ten times larger. In this subsection we shall examine an advanced SAT solver, Algorithm L, which is able to outperform Algorithm D by many orders of magnitude on many important problems. This algorithm cannot be described in just a few lines; but it does consist of cooperating procedures that are individually nice, short, elegant, and understandable by themselves.

The first important ingredient of Algorithm L is an improved mechanism for unit propagation. Algorithm D needs only a few lines of code in step D3 to discover whether or not the value of an unknown variable has been forced by previous assignments; but that mechanism isn't particularly fast, because it is based on indirect inferences from a lazy data structure. We can do better by using "eager" data structures that are specifically designed to recognize forced values quickly, because high-speed propagation of the consequences of a newly asserted value turns out to be extremely important in practice.

A literal $l$ is forced true when it appears in a clause $C$ whose other literals have become false, namely when the set of currently assigned literals $L$ has reduced $C$ to the unit clause $C|L = (l)$. Such unit clauses arise from the reduction of binary clauses. Algorithm L therefore keeps track of the binary clauses $(u \lor v)$ that are relevant to the current subproblem $F|L$. This information is kept in a so-called "bimp table" $\texttt{BIMP}(l)$ for every literal $l$, which is a list of other literals $l'$ whose truth is implied by the truth of $l$. Indeed, instead of simply including binary clauses within the whole list of given clauses, as Algorithms A, B, and D do, Algorithm L stores the relevant facts about $(u \lor v)$ directly, in a ready-to-use way, by listing $u$ in $\texttt{BIMP}(\bar{v})$ and $v$ in $\texttt{BIMP}(\bar{u})$. Each of the $2n$ tables $\texttt{BIMP}(l)$ is represented internally as a sequential list of length $\texttt{BSIZE}(l)$, with memory allocated dynamically via the buddy system (see exercise 134).

Binary clauses, in turn, are spawned by ternary clauses. For simplicity, Algorithm L assumes that all clauses have length 3 or less, because every instance of general SAT can readily be converted to 3SAT form (see exercise 28). And for speed, Algorithm L represents the ternary clauses by means of "timp tables," which are analogous to the bimp tables: Every literal $l$ has a sequential list $\texttt{TIMP}(l)$ of length $\texttt{TSIZE}(l)$, consisting of pairs $p_1 = (u_1, v_1)$, $p_2 = (u_2, v_2)$, $\dots$, such that the truth of $l$ implies that each $(u_i \lor v_i)$ becomes a relevant binary clause. If $(u \lor v \lor w)$ is a ternary clause, there will be three pairs $p = (v, w)$, $p' = (w, u)$, and $p'' = (u, v)$, appearing in the respective lists $\texttt{TIMP}(\bar{u})$, $\texttt{TIMP}(\bar{v})$, and $\texttt{TIMP}(\bar{w})$. Moreover, these three pairs are linked together cyclically, with

$$\texttt{LINK}(p) = p', \qquad \texttt{LINK}(p') = p'', \qquad \texttt{LINK}(p'') = p. \tag{61}$$

Memory is allocated for the timp tables once and for all, as the clauses are input, because Algorithm L does not generate new ternaries during its computations.

<!-- [Vol. 4B | Book Page 221 | PDF Page 241] -->
<a id="page-221"></a>

Individual pairs $p$ are, however, swapped around within these sequential tables, so that the currently active ternary clauses containing $u$ always appear in the first $\texttt{TSIZE}(\bar{u})$ positions that have been allocated to $\texttt{TIMP}(\bar{u})$.

For example, let's consider again the ternary clauses (9) of $\textit{waerden}(3, 3; 9)$. Initially there are no binary clauses, so all $\texttt{BIMP}$ tables are empty. Each of the ternary clauses appears in three of the $\texttt{TIMP}$ tables. At level 0 of the search tree we might decide that $x_5 = 0$; then $\texttt{TIMP}(5)$ tells us that we gain eight binary clauses, namely $\{13, 19, 28, 34, 37, 46, 67, 79\}$. These new binary clauses are represented by sixteen entries in $\texttt{BIMP}$ tables; $\texttt{BIMP}(\bar{3})$, for instance, will now be $\{1, 4, 7\}$. Furthermore, we'll want all of the $\texttt{TIMP}$ pairs that involve either $5$ or $\bar{5}$ to become inactive, because the ternary clauses that contain $5$ are weaker than the new binary clauses, and the ternary clauses that contain $\bar{5}$ are now satisfied. (See exercise 136.)

As in (57) above, we shall assume that the variables of a given formula are numbered from $1$ to $n$, and we represent the literals $k$ and $\bar{k}$ internally by the numbers $2k$ and $2k + 1$. Algorithm L introduces a new twist, however, by allowing variables to have many different *degrees of truth* [see M. Heule, M. Dufour, J. van Zwieten, and H. van Maaren, *LNCS* **3542** (2005), 345–359]: We say that $x_k$ is true with degree $D$ if $\texttt{VAL}[k] = D$, and false with degree $D$ if $\texttt{VAL}[k] = D + 1$, where $D$ is any even number.

The highest possible degree, typically $2^{32} - 2$ inside a computer, is called $\texttt{RT}$ for "real truth." The next highest degree, typically $2^{32} - 4$, is called $\texttt{NT}$ for "near truth"; and then comes $\texttt{PT} = 2^{32} - 6$, "proto truth." Lower degrees $\texttt{PT} - 2$, $\texttt{PT} - 4$, $\dots$, $2$ also turn out to be useful. A literal $l$ is said to be *fixed in context* $T$ if and only if $\texttt{VAL}[\lvert l\rvert] \ge T$; it is *fixed true* if we also have $\texttt{VAL}[\lvert l\rvert] \,\&\, 1 = l \,\&\, 1$, and it is *fixed false* if its complement $\bar{l}$ is fixed true.

Suppose, for example, that $\texttt{VAL}[2] = \texttt{RT} + 1$ and $\texttt{VAL}[7] = \texttt{PT}$; hence $x_2$ is "really false" while $x_7$ is "proto true." Then the literal '$7$', represented internally by $l = 14$, is fixed true in context $\texttt{PT}$, but $l$ is not fixed in contexts $\texttt{NT}$ or $\texttt{RT}$. The literal '$\bar{2}$', represented internally by $l = 5$, is fixed true in *every* context.

Algorithm L uses a sequential stack $R_0$, $R_1$, $\dots$, to record the names of literals that have received values. The current stack size, $E$, satisfies $0 \le E \le n$. With those data structures we can use a simple breadth-first search procedure to propagate the binary consequences of a literal $l$ in context $T$ at high speed:

$$\begin{aligned}
&\text{Set } H \leftarrow E;\text{ take account of } l; \\
&\text{while } H < E,\text{ set } l \leftarrow R_H,\; H \leftarrow H + 1,\text{ and} \\
&\qquad\text{take account of } l'\text{ for all } l'\text{ in } \texttt{BIMP}(l).
\end{aligned} \tag{62}$$

Here "take account of $l$" means "if $l$ is fixed true in context $T$, do nothing; if $l$ is fixed false in context $T$, go to step $\texttt{CONFLICT}$; otherwise set $\texttt{VAL}[\lvert l\rvert] \leftarrow T + (l \,\&\, 1)$, $R_E \leftarrow l$, and $E \leftarrow E + 1$." The step called $\texttt{CONFLICT}$ is changeable.

A literal's $\texttt{BIMP}$ table might grow repeatedly as computation proceeds. But we can undo the consequences of bad decisions by simply resetting $\texttt{BSIZE}(l)$ to the value that it had before those decisions were made. A special variable $\texttt{ISTAMP}$ is increased whenever we begin a new round of decision-making, and each

<!-- [Vol. 4B | Book Page 222 | PDF Page 242] -->
<a id="page-222"></a>

literal $l$ has its private stamp $\texttt{IST}(l)$. Whenever $\texttt{BSIZE}(l)$ is about to increase, we check if $\texttt{IST}(l) = \texttt{ISTAMP}$. If not, we set

$$\texttt{IST}(l) \leftarrow \texttt{ISTAMP}, \quad \texttt{ISTACK}[I] \leftarrow \bigl(l, \texttt{BSIZE}(l)\bigr), \quad I \leftarrow I + 1. \tag{63}$$

Then the entries on $\texttt{ISTACK}$ make it easy to downdate the $\texttt{BIMP}$ tables when we backtrack. (See step L13 in the algorithm below.)

We're ready now to look at the detailed steps of Algorithm L, except that one more member of its arsenal of data structures needs to be introduced: There's an array $\texttt{VAR}$, which contains a permutation of $\{1, \dots, n\}$, with $\texttt{VAR}[k] = x$ if and only if $\texttt{INX}[x] = k$. Furthermore $\texttt{VAR}[k]$ is a "free variable" — not fixed in context $\texttt{RT}$ — if and only if $0 \le k < N$. This setup makes it convenient to keep track of the variables that are currently free: A variable becomes fixed by swapping it to the end of the free list and decreasing $N$ (see exercise 137); then we can free it later by simply increasing $N$, without swapping.

**Algorithm L** (*Satisfiability by DPLL with lookahead*). Given nonempty clauses $C_1 \land \dots \land C_m$ of size $\le 3$, on $n > 0$ Boolean variables $x_1\dots x_n$, this algorithm finds a solution if and only if the clauses are satisfiable. Its family of cooperating data structures is discussed in the text.
- **L1.** [Initialize.] Record all binary clauses in the $\texttt{BIMP}$ array and all ternary clauses in the $\texttt{TIMP}$ array. Let $U$ be the number of distinct variables in unit clauses; terminate unsuccessfully if two unit clauses contradict each other, otherwise record all distinct unit literals in $\texttt{FORCE}[k]$ for $0 \le k < U$. Set $\texttt{VAR}[k] \leftarrow k + 1$ and $\texttt{INX}[k + 1] \leftarrow k$ for $0 \le k < n$; and $d \leftarrow F \leftarrow I \leftarrow \texttt{ISTAMP} \leftarrow 0$. (Think $d = \text{depth}$, $F = \text{fixed variables}$, $I = \texttt{ISTACK}\text{ size}$.)
- **L2.** [New node.] Set $\texttt{BRANCH}[d] \leftarrow -1$. If $U = 0$, invoke Algorithm X below (which looks ahead for simplifications and also gathers data about how to make the next branch). Terminate happily if Algorithm X finds all clauses satisfied; go to L15 if Algorithm X discovers a conflict; go to L5 if $U > 0$.
- **L3.** [Choose $l$.] Select a literal $l$ that's desirable for branching (see exercise 168). If $l = 0$, set $d \leftarrow d + 1$ and return to L2. Otherwise set $\texttt{DEC}[d] \leftarrow l$, $\texttt{BACKF}[d] \leftarrow F$, $\texttt{BACKI}[d] \leftarrow I$, and $\texttt{BRANCH}[d] \leftarrow 0$.
- **L4.** [Try $l$.] Set $U \leftarrow 1$, $\texttt{FORCE}[0] \leftarrow l$.
- **L5.** [Accept near truths.] Set $T \leftarrow \texttt{NT}$, $G \leftarrow E \leftarrow F$, $\texttt{ISTAMP} \leftarrow \texttt{ISTAMP} + 1$, and $\texttt{CONFLICT} \leftarrow \text{L11}$. Perform the binary propagation routine (62) for $l \leftarrow \texttt{FORCE}[0]$, $\dots$, $l \leftarrow \texttt{FORCE}[U - 1]$; then set $U \leftarrow 0$.
- **L6.** [Choose a nearly true $L$.] (At this point the stacked literals $R_k$ are "really true" for $0 \le k < G$, and "nearly true" for $G \le k < E$. We want them all to be really true.) If $G = E$, go to L10. Otherwise set $L \leftarrow R_G$, $G \leftarrow G + 1$.
- **L7.** [Promote $L$ to real truth.] Set $X \leftarrow \lvert L\rvert$ and $\texttt{VAL}[X] \leftarrow \texttt{RT} + L \,\&\, 1$. Remove variable $X$ from the free list and from all $\texttt{TIMP}$ pairs (see exercise 137). Do step L8 for all pairs $(u, v)$ in $\texttt{TIMP}(L)$, then return to L6.
- **L8.** [Consider $u \lor v$.] (We have deduced that $u$ or $v$ must be true; five cases arise.) If either $u$ or $v$ is fixed true (in context $T$, which equals $\texttt{NT}$), do

<!-- [Vol. 4B | Book Page 223 | PDF Page 243] -->
<a id="page-223"></a>

  nothing. If both $u$ and $v$ are fixed false, go to $\texttt{CONFLICT}$. If $u$ is fixed false but $v$ isn't fixed, perform (62) with $l \leftarrow v$. If $v$ is fixed false but $u$ isn't fixed, perform (62) with $l \leftarrow u$. If neither $u$ nor $v$ is fixed, do step L9.
- **L9.** [Exploit $u \lor v$.] If $\bar{v} \in \texttt{BIMP}(\bar{u})$, perform (62) with $l \leftarrow u$ (because $\bar{u}$ implies both $v$ and $\bar{v}$). Otherwise if $v \in \texttt{BIMP}(\bar{u})$, do nothing (because we already have the clause $u \lor v$). Otherwise if $\bar{u} \in \texttt{BIMP}(\bar{v})$, perform (62) with $l \leftarrow v$. Otherwise append $v$ to $\texttt{BIMP}(\bar{u})$ and $u$ to $\texttt{BIMP}(\bar{v})$. (Each change to $\texttt{BIMP}$ means that (63) might be invoked. Exercise 139 explains how to improve this step by deducing further implications called "compensation resolvents.")
- **L10.** [Accept real truths.] Set $F \leftarrow E$. If $\texttt{BRANCH}[d] \ge 0$, set $d \leftarrow d + 1$ and go to L2. Otherwise go to L3 if $d > 0$, to L2 if $d = 0$.
- **L11.** [Unfix near truths.] While $E > G$, set $E \leftarrow E - 1$ and $\texttt{VAL}[\lvert R_E\rvert] \leftarrow 0$.
- **L12.** [Unfix real truths.] While $E > F$, do the following: Set $E \leftarrow E - 1$ and $X \leftarrow \lvert R_E\rvert$; reactivate the $\texttt{TIMP}$ pairs that involve $X$ and restore $X$ to the free list (see exercise 137); set $\texttt{VAL}[X] \leftarrow 0$.
- **L13.** [Downdate $\texttt{BIMP}$s.] If $\texttt{BRANCH}[d] \ge 0$, do the following while $I > \texttt{BACKI}[d]$: Set $I \leftarrow I - 1$ and $\texttt{BSIZE}(l) \leftarrow s$, where $\texttt{ISTACK}[I] = (l, s)$.
- **L14.** [Try again?] (We've discovered that $\texttt{DEC}[d]$ doesn't work.) If $\texttt{BRANCH}[d] = 0$, set $l \leftarrow \texttt{DEC}[d]$, $\texttt{DEC}[d] \leftarrow l \leftarrow \bar{l}$, $\texttt{BRANCH}[d] \leftarrow 1$, and go back to L4.
- **L15.** [Backtrack.] Terminate unsuccessfully if $d = 0$. Otherwise set $d \leftarrow d - 1$, $E \leftarrow F$, $F \leftarrow \texttt{BACKF}[d]$, and return to L12. $\blacksquare$

Exercise 143 extends this algorithm so that it will handle clauses of arbitrary size.

#### \*Speeding up by looking ahead.

Algorithm L as it stands is incomplete, because step L2 relies on an as-yet-unspecified "Algorithm X" before it chooses a literal for branching. If we use the simplest possible Algorithm X, by branching on whatever literal happens to be first in the current list of free variables, the streamlined methods for propagating forced moves in (62) and (63) will tend to make Algorithm L run roughly three times as fast as Algorithm D, and that isn't a negligible improvement. But with a sophisticated Algorithm X we can often gain another factor of 10 or more in speed, on significant problems.

For example, here are some typical empirical statistics:

$$\begin{array}{lccc}
\quad\text{Problem} & \text{Algorithm D} & \text{Algorithm L}^0 & \text{Algorithm L}^+ \\
\textit{waerden}(3, 10; 97) & 1430\text{ gigamems,} & 391\text{ gigamems,} & 772\text{ megamems,} \\
& 103\text{ meganodes} & 31\text{ meganodes} & 4672\text{ nodes} \\
\textit{langford}(13) & 71.7\text{ gigamems,} & 21.5\text{ gigamems,} & 45.7\text{ gigamems,} \\
& 14.0\text{ meganodes} & 10.9\text{ meganodes} & 944\text{ kilonodes} \\
\textit{rand}(3, 420, 100, 0) & 184\text{ megamems,} & 34\text{ megamems,} & 626\text{ kilomems,} \\
& 34\text{ kilonodes} & 7489\text{ nodes} & 19\text{ nodes}
\end{array}$$

Here Algorithm $\text{L}^0$ stands for Algorithm L with the simplest Algorithm X, while Algorithm $\text{L}^+$ uses all of the lookahead heuristics that we are about to discuss. The first two problems involve rather large clauses, so they use the extended

<!-- [Vol. 4B | Book Page 224 | PDF Page 244] -->
<a id="page-224"></a>

Algorithm L of exercise 143. The third problem consists of 420 random ternary clauses on 100 variables. (Algorithm B, incidentally, needs 80.1 teramems, and a search tree of 4.50 teranodes, to show that those clauses are unsatisfiable.)

The moral of this story is that it's wise to do 100 times as much computation at every node of a large search tree, if we can thereby decrease the size of the tree by a factor of 1000.

How then can we distinguish a variable that's good for branching from a variable that isn't? We shall consider a three-step approach:
- Preselecting, to identify free variables that appear to be good candidates;
- Nesting, to allow candidate literals to share implied computations;
- Exploring, to examine the immediate consequences of hypothetical decisions.

While carrying out these steps, Algorithm X might discover a contradiction (in which case Algorithm L will take charge again at step L15); or the lookahead process might discover that several of the free literals are forced to be true (in which case it places them in the first $U$ positions of the $\texttt{FORCE}$ array). The explorations might even discover a way to satisfy all of the clauses (in which case Algorithm L will terminate and everybody will be happy). Thus, Algorithm X might do much more than simply choose a good variable on which to branch.

The following recommendations for Algorithm X are based on Marijn Heule's lookahead solver called $\texttt{march}$, one of the world's best, as it existed in 2013.

The first stage, preselection, is conceptually simplest, although it also involves some "handwaving" because it depends on necessarily shaky assumptions. Suppose there are $N$ free variables. Experience has shown that we tend to get a good heuristic score $h(l)$ for each literal $l$, representing the relative amount by which asserting $l$ will reduce the current problem, if these scores approximately satisfy the simultaneous nonlinear equations

$$h(l) = 0.1 + \alpha \sum_{\substack{u \in \texttt{BIMP}(l) \\ u \text{ not fixed}}} \hat{h}(u) + \sum_{(u,v) \in \texttt{TIMP}(l)} \hat{h}(u)\hat{h}(v). \tag{64}$$

Here $\alpha$ is a magic constant, typically $3.5$; and $\hat{h}(l)$ is a multiple of $h(l)$ chosen so that $\sum_l \hat{h}(l) = 2N$ is the total number of free literals. (In other words, the $h$ scores on the right are "normalized" so that their average is $1$.)

Any given set of scores $h(l)$ can be used to derive a refined set $h'(l)$ by letting

$$h'(l) = 0.1 + \alpha \sum_{\substack{u \in \texttt{BIMP}(l) \\ u \text{ not fixed}}} \frac{h(u)}{h_{\text{ave}}} + \sum_{(u,v) \in \texttt{TIMP}(l)} \frac{h(u)}{h_{\text{ave}}} \frac{h(v)}{h_{\text{ave}}}, \quad h_{\text{ave}} = \frac{1}{2N} \sum_l h(l). \tag{65}$$

Near the root of the search tree, when $d \le 1$, we start with $h(l) = 1$ for all $l$ and then refine it five times (say). At deeper levels we start with the $h(l)$ values from the parent node and refine them once. Exercise 145 contains an example.

We've computed $h(l)$ for all of the free literals $l$, but we won't have time to explore them all. The next step is to select free variables $\texttt{CAND}[j]$ for $0 \le j < C$, where $C$ isn't too large; we will insist that the number of candidates does not exceed

$$C_{\max} \;=\; \max(C_0, C_1/d), \tag{66}$$

<!-- [Vol. 4B | Book Page 225 | PDF Page 245] -->
<a id="page-225"></a>

using cutoff parameters that are typically $C_0 = 30$, $C_1 = 600$. (See exercise 148.)

We start by dividing the free variables into "participants" and "newbies": A *participant* is a variable such that either $x$ or $\bar{x}$ has played the role of $u$ or $v$ in step L8, at some node above us in the search tree; a *newbie* is a nonparticipant. When $d = 0$ every variable is a newbie, because we're at the root of the tree. But usually there is at least one participant, and we want to branch only on participants whenever possible, in order to maintain focus while backtracking.

If we've got too many potential candidates, even after restricting consideration to participants, we can winnow the list down by preferring the variables $x$ that have the largest combined score $h(x)h(\bar{x})$. Step X3 below describes a fairly fast way to come up with the desired selection of $C \le C_{\max}$ candidates.

A simple lookahead algorithm can now proceed to compute a more accurate heuristic score $H(l)$, for each of the $2C$ literals $l = \texttt{CAND}[j]$ or $l = \neg\texttt{CAND}[j]$ that we've selected for further scrutiny. The idea is to simulate what would happen if $l$ were used for branching, by mimicking steps L4–L9 (at least to a first approximation): Unit literals are propagated as in the exact algorithm, but whenever we get to the part of step L9 that changes the $\texttt{BIMP}$ tables, we don't actually make such a change; we simply note that a branch on $l$ would imply $u \lor v$, and we consider the value of that potential new clause to be $h(u)h(v)$. The heuristic score $H(l)$ is then defined to be the sum of all such clause weights:

$$H(l) = \sum\{\,h(u)h(v) \mid \text{asserting } l \text{ in L4 leads to asserting } u \lor v \text{ in L9}\,\}. \tag{67}$$

For example, the problem $\textit{waerden}(3, 3; 9)$ of (9) has nine candidate variables $\{1, 2, \dots, 9\}$ at the root of the search tree, and exercise 145 finds their rough heuristic scores $h(l)$. The more discriminating scores $H(l)$ turn out to be

$$\begin{aligned}
H(1) &= h(\bar{2})h(\bar{3}) + h(\bar{3})h(\bar{5}) + h(\bar{4})h(\bar{7}) + h(\bar{5})h(\bar{9}) \approx 168.6; \\
H(2) &= h(\bar{1})h(\bar{3}) + h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6}) + h(\bar{5})h(\bar{8}) \approx 157.3; \\
H(3) &= h(\bar{1})h(\bar{2}) + h(\bar{2})h(\bar{4}) + h(\bar{4})h(\bar{5}) + \dots + h(\bar{6})h(\bar{9}) \approx 233.4; \\
H(4) &= h(\bar{2})h(\bar{3}) + h(\bar{3})h(\bar{5}) + h(\bar{5})h(\bar{6}) + \dots + h(\bar{1})h(\bar{7}) \approx 231.8; \\
H(5) &= h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6}) + h(\bar{6})h(\bar{7}) + \dots + h(\bar{1})h(\bar{9}) \approx 284.0.
\end{aligned}$$

This problem is symmetrical, so we also have $H(6) = H(\bar{6}) = H(4) = H(\bar{4})$, etc. The best literal for branching, according to this estimate, is $5$ or $\bar{5}$.

Suppose we set $x_5$ false and proceed to look ahead at the reduced problem, with $d = 1$. At this point there are eight candidates, $\{1, 2, 3, 4, 6, 7, 8, 9\}$; and they're now related also by binary implications, because the original clause '$357$' has, for instance, been reduced to '$37$'. In fact, the $\texttt{BIMP}$ tables now define the dependency digraph

![Equation (68): Dependency digraph defined by the BIMP tables](../../assets/vol4b/fig_07_2_2_2_eq68_dependency_digraph.png)

$$\tag{68}$$

because $\bar{3} \longrightarrow 7$, etc.; and in general the $2C$ candidate literals will define a dependency digraph whose structure yields important clues about the current subproblem. We can, for example, use Tarjan's algorithm to find the strong

<!-- [Vol. 4B | Book Page 226 | PDF Page 246] -->
<a id="page-226"></a>

components of that digraph, as mentioned after Theorem 7.1.1K. If some strong component includes both $l$ and $\bar{l}$, the current subproblem is unsatisfiable. Otherwise two literals of the same component are constrained to have the same value; so we shall choose one literal from each of the $S \le 2C$ strong components, and use those choices as the actual candidates for lookahead.

Continuing our example, at this point we can use a nice trick to save redundant computation, by extracting a *subforest* of the dependency digraph:

![Equation (69): Subforest of the dependency digraph](../../assets/vol4b/fig_07_2_2_2_eq69_dependency_subforest.png)

$$\tag{69}$$

The relation $\bar{8} \longrightarrow 2$ means that whatever happens after asserting the literal '$2$' will also happen after asserting '$\bar{8}$'; hence we need not repeat the steps for '$2$' while studying '$\bar{8}$'. And similarly, each of the other subordinate literals '$\bar{1}$', $\dots$, '$\bar{9}$' inherits the assertions of its parent in this hierarchy. Tarjan's algorithm actually produces such a subforest with comparatively little extra work.

The nested structure of a forest also fits beautifully with "degrees of truth" in our data structure, if we visit the $S$ candidate literals in *preorder* of the subforest, and if we successively assert each literal $l$ at the truth degree that corresponds to twice its position in *postorder*. For instance, (69) becomes the following arrangement, which we shall call the "lookahead forest":

$$\begin{array}{rcccccccccccccccc}
\text{preorder} & 1 & 2 & \bar{8} & 3 & 4 & 6 & \bar{4} & 7 & \bar{3} & \bar{6} & \bar{9} & 8 & \bar{2} & 9 & \bar{1} & \bar{7} \\
2\cdot\text{postorder} & 2 & 6 & 4 & 8 & 10 & 14 & 12 & 22 & 16 & 18 & 20 & 26 & 24 & 32 & 28 & 30
\end{array} \tag{70}$$

A simulation of steps L4–L9 with $l \leftarrow 1$ and $T \leftarrow 2$ makes $x_1$ true at degree 2 (we say that it's "2fixed" or "2true"); it also computes the score $H(1) \leftarrow h(\bar{2})h(\bar{3}) + h(\bar{4})h(\bar{7})$, but spawns no other activity if Algorithm Y below isn't active. Simulation with $l \leftarrow 2$ and $T \leftarrow 6$ then 6fixes $2$ and computes $H(2) \leftarrow h(\bar{1})h(\bar{3}) + h(\bar{3})h(\bar{4}) + h(\bar{4})h(\bar{6})$; during this process $x_1$'s value isn't seen, because it is less than $T$. Things get interesting when $l \leftarrow \bar{8}$ and $T \leftarrow 4$: Now we 4fix $\bar{8}$, and we're still able to see that $x_2$ is true because $6 > T$. So we save a little computation by inheriting $H(2)$ and setting $H(\bar{8}) \leftarrow H(2) + h(4)h(6) + h(6)h(7) + h(7)h(9)$.

The real action begins to break through a few steps later, when we set $l \leftarrow \bar{4}$ and $T \leftarrow 12$. Then (62) will 12fix not only $\bar{4}$ but also $3$, since $\bar{4} \longrightarrow 3$; and the 12truth of $3$ will soon take us to the simulated step L8 with $u = \bar{6}$ and $v = \bar{9}$. Aha: We 12fix $\bar{9}$, because $6$ is 14true. Then we also 12fix the literals $7, 1, \dots$, and reach a contradiction. *This contradiction shows that branching on $\bar{4}$ will lead to a conflict*; hence the literal $4$ must be true, if the current clauses are satisfiable.

Whenever the lookahead simulation of Algorithm X learns that some literal $l$ must be true, as in this example, it places $l$ on the $\texttt{FORCE}$ list and makes $l$ *proto true* (that is, true in context $\texttt{PT}$). A proto true literal will remain fixed true throughout this round of lookahead, because all relevant values of $T$ will be less than $\texttt{PT}$. Later, Algorithm L will promote proto truth to near truth, and ultimately to real truth — unless a contradiction arises. (And in the case of $\textit{waerden}(3, 3; 9)$, such a contradiction does in fact arise; see exercise 150.)

<!-- [Vol. 4B | Book Page 227 | PDF Page 247] -->
<a id="page-227"></a>

Why does the combination of preorder and postorder work so magically in (70)? It's because of a basic property of forests in general, which we noted for example in exercise 2.3.2–20: *If $u$ and $v$ are nodes of a forest, $u$ is a proper ancestor of $v$ if and only if $u$ precedes $v$ in preorder and $u$ follows $v$ in postorder.* Moreover, when we look ahead at candidate literals in this way, an important invariant relation is maintained on the $R$ stack, namely that truth degrees never increase as we move from the bottom to the top:

$$\texttt{VAL}[\lvert R_{j-1}\rvert] \mid 1 \;\ge\; \texttt{VAL}[\lvert R_j\rvert], \qquad \text{for } 1 \le j < E. \tag{71}$$

Real truths appear at the bottom, then near truths, then proto truths, etc. For example, the stack at one point in the problem above contains seven literals,

$$\begin{array}{r@{\;=\;}ccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 \\
R_j & \bar{5} & 6 & \bar{4} & 3 & \bar{9} & 7 & 1 \\
\texttt{VAL}[\lvert R_j\rvert] & \texttt{RT}+1 & 14 & 13 & 12 & 13 & 12 & 12
\end{array}\;.$$

One consequence is that the current visibility of truth values matches the recursive structure by which false literals are purged from ternary clauses.

The second phase of Algorithm X, after preselection of candidates, is called "nesting," because it constructs a lookahead forest analogous to (70). More precisely, it constructs a sequence of literals $\texttt{LL}[j]$ and corresponding truth offsets $\texttt{LO}[j]$, for $0 \le j < S$. It also sets up $\texttt{PARENT}$ pointers to indicate the forest structure more directly; for example, with (69) we would have $\texttt{PARENT}(\bar{8}) = 2$ and $\texttt{PARENT}(2) = \Lambda$.

The third phase, "exploration," now does the real work. It uses the lookahead forest to evaluate heuristics $H(l)$ for the candidate literals — and also (if it's lucky) to discover literals whose values are forced.

The heart of the exploration phase is a breadth-first search based on steps L5, L6, and L8. This routine propagates truth values of degree $T$ and also computes $w$, the weight of new binary clauses that would be spawned by branching on $l$:

$$\begin{aligned}
&\text{Set } l_0 \leftarrow l,\; i \leftarrow w \leftarrow 0,\text{ and } G \leftarrow E \leftarrow F;\text{ perform (62);} \\
&\text{while } G < E,\text{ set } L \leftarrow R_G,\; G \leftarrow G + 1,\text{ and} \\
&\qquad\text{take account of } (u, v)\text{ for all } (u, v)\text{ in } \texttt{TIMP}(L); \\
&\text{generate new binary clauses } (\bar{l}_0 \lor W_k)\text{ for } 0 \le k < i.
\end{aligned} \tag{72}$$

Here "take account of $(u, v)$" means "if either $u$ or $v$ is fixed true (in context $T$), do nothing; if both $u$ and $v$ are fixed false, go to $\texttt{CONFLICT}$; if $u$ is fixed false but $v$ isn't fixed, set $W_i \leftarrow v$, $i \leftarrow i + 1$, and perform (62) with $l \leftarrow v$; if $v$ is fixed false but $u$ isn't fixed, set $W_i \leftarrow u$, $i \leftarrow i + 1$, and perform (62) with $l \leftarrow u$; if neither $u$ nor $v$ is fixed, set $w \leftarrow w + h(u)h(v)$."

*Explanation:* A ternary clause of the form $\bar{L} \lor u \lor v$, where $L$ is fixed true and $u$ is fixed false as a consequence of $l_0$ being fixed true, is called a "windfall." Such clauses are good news, because they imply that the *binary* clause $\bar{l}_0 \lor v$ must be satisfied in the current subproblem. Windfalls are recorded on a stack called $W$, and appended to the $\texttt{BIMP}$ database at the end of (72).

<!-- [Vol. 4B | Book Page 228 | PDF Page 248] -->
<a id="page-228"></a>

The exploration phase also exploits an important fact called the *autarky principle*, which generalizes the notion of "pure literal" that we discussed above in connection with Algorithm A. An "autarky" for a SAT problem $F$ is a set of strictly distinct literals $A = \{a_1, \dots, a_t\}$ with the property that every clause of $F$ either contains at least one literal of $A$ or contains none of the literals of $\overline{A} = \{\bar{a}_1, \dots, \bar{a}_t\}$. In other words, $A$ satisfies every clause that $A$ or $\overline{A}$ "touches."

An autarky is a self-sufficient system. Whenever $A$ is an autarky, we can assume without loss of generality that all of its literals are actually true; for if $F$ is satisfiable, the untouched clauses are satisfiable, and $A$ tells us how to satisfy the touched ones. Step X9 of the following algorithm shows that we can detect certain autarkies easily while we're looking ahead.

**Algorithm X** (*Lookahead for Algorithm L*). This algorithm, which is invoked in step L2 of Algorithm L, uses the data structures of that algorithm together with additional arrays of its own to explore properties of the current subproblem. It discovers $U \ge 0$ literals whose values are forced, and puts them in the $\texttt{FORCE}$ array. It terminates either by (i) satisfying all clauses; (ii) finding a contradiction; or (iii) computing heuristic scores $H(l)$ that will allow step L3 to choose a good literal for branching. In case (iii) it might also discover new binary clauses.
- **X1.** [Satisfied?] If $F = n$, terminate happily (no variables are free).
- **X2.** [Compile rough heuristics.] Set $N = n - F$. For each free literal $l$, set $\texttt{VAL}[l] \leftarrow 0$, and use (65) to compute a rough score $h(l)$.
- **X3.** [Preselect candidates.] Let $C$ be the current number of free variables that are "participants," and put them into the $\texttt{CAND}$ array. If $C = 0$, set $C \leftarrow N$ and put *all* free variables into $\texttt{CAND}$; terminate happily, however, if all clauses are satisfied (see exercise 152). Give each variable $x$ in $\texttt{CAND}$ the rating $r(x) = h(x)h(\bar{x})$. Then while $C > 2C_{\max}$ (see (66)), delete all elements of $\texttt{CAND}$ whose rating is less than the mean rating; but terminate this loop if no elements are actually deleted. Finally, if $C > C_{\max}$, reduce $C$ to $C_{\max}$ by retaining only top-ranked candidates. (See exercise 153.)
- **X4.** [Nest the candidates.] Construct a lookahead forest, represented in $\texttt{LL}[j]$ and $\texttt{LO}[j]$ for $0 \le j < S$ and by $\texttt{PARENT}$ pointers (see exercise 155).
- **X5.** [Prepare to explore.] Set $U' \leftarrow j' \leftarrow \texttt{BASE} \leftarrow j \leftarrow 0$ and $\texttt{CONFLICT} \leftarrow \text{X13}$.
- **X6.** [Choose $l$ for lookahead.] Set $l \leftarrow \texttt{LL}[j]$ and $T \leftarrow \texttt{BASE} + \texttt{LO}[j]$. Set $H(l) \leftarrow H(\texttt{PARENT}(l))$, where $H(\Lambda) = 0$. If $l$ is not fixed in context $T$, go to X8. Otherwise, if $l$ is fixed false but not proto false, do step X12 with $l \leftarrow \bar{l}$.
- **X7.** [Move to next.] If $U > U'$, set $U' \leftarrow U$ and $j' \leftarrow j$. Then set $j \leftarrow j + 1$. If $j = S$, set $j \leftarrow 0$ and $\texttt{BASE} \leftarrow \texttt{BASE} + 2S$. Terminate normally if $j = j'$, or if $j = 0$ and $\texttt{BASE} + 2S \ge \texttt{PT}$ (beware of overflow). Otherwise return to X6.
- **X8.** [Compute sharper heuristic.] Perform (72). Then if $w > 0$, set $H(l_0) \leftarrow H(l_0) + w$ and go to X10.
- **X9.** [Exploit an autarky.] If $H(l_0) = 0$, do step X12 with $l \leftarrow l_0$. Otherwise generate the new binary clause $l_0 \lor \neg\texttt{PARENT}(l_0)$. (Exercise 166 explains why.)

<!-- [Vol. 4B | Book Page 229 | PDF Page 249] -->
<a id="page-229"></a>

- **X10.** [Optionally look deeper.] Perform Algorithm Y below.
- **X11.** [Exploit necessary assignments.] Do step X12 for all literals $l \in \texttt{BIMP}(\bar{l}_0)$ that are fixed true but not proto true. Then go to X7. (See exercise 167.)
- **X12.** [Force $l$.] Set $\texttt{FORCE}[U] \leftarrow l$, $U \leftarrow U + 1$, $T' \leftarrow T$, and perform (72) with $T \leftarrow \texttt{PT}$. Then set $T \leftarrow T'$. (This step is a subroutine, used by other steps.)
- **X13.** [Recover from conflict.] If $T < \texttt{PT}$, do step X12 with $l \leftarrow \bar{l}_0$ and go to X7. Otherwise terminate with a contradiction. $\blacksquare$

Notice that, in steps X5–X7, this algorithm proceeds cyclically through the forest, continuing to look ahead until completing a pass in which no new forced literals are found. The $\texttt{BASE}$ address of truth values continues to grow, if necessary, but it isn't allowed to become too close to $\texttt{PT}$.

#### \*Looking even further ahead.

If it's a good idea to look one step ahead, maybe it's a better idea to look *two* steps ahead. Of course that's a somewhat scary proposition, because our data structures are already pretty stretched; and besides, double lookahead might take way too much time. Nevertheless, there's a way to pull it off, and to make Algorithm L run even faster on many problems.

Algorithm X looks at the immediate consequences of assuming that some literal $l_0$ is true. Algorithm Y, which is launched in step X10, goes further out on that limb, and investigates what would happen if *another* literal, $\hat{l}_0$, were also true. The goal is to detect branches that die off early, allowing us to discover new implications of $l_0$ or even to conclude that $l_0$ must be false.

For this purpose Algorithm Y stakes out an area of truth space between the current context $T$ and a degree of truth called "double truth" or $\texttt{DT}$, which is defined in step Y2. The size of this area is determined by a parameter $Y$, which is typically less than 10. The same lookahead forest is used to give relative truth degrees below $\texttt{DT}$. Double truth is less trustworthy than proto truth, $\texttt{PT}$; but literals that are fixed at level $\texttt{DT}$ are known to be conditionally true ("Dtrue") or conditionally false ("Dfalse") under the hypothesis that $l_0$ is true.

Going back to our example of $\textit{waerden}(3, 3; 9)$, the scenario described above was based on the assumption that double lookahead was not done. Actually, however, further activity by Algorithm Y will usually take place after $H(1)$ has been set to $h(\bar{2})h(\bar{3}) + h(\bar{4})h(\bar{7})$. The value of $\texttt{DT}$ will be set to 130, assuming that $Y = 8$, because $S = 8$. Literal $1$ will become Dtrue. Looking then at $2$ will 6fix $2$; and that will 6fix $\bar{3}$ because of the clause $\bar{1}\bar{2}\bar{3}$. Then $\bar{3}$ will 6fix $4$ and $7$, contradicting $\bar{1}\bar{4}\bar{7}$ and causing $2$ to become Dfalse. Other literals also will soon become Dtrue or Dfalse, leading to a contradiction; and that contradiction will allow Algorithm Y to make literal $1$ proto false before Algorithm X has even begun to look ahead at literal $2$.

The main loop of double lookahead is analogous to (72), but it's simpler, because we're further removed from reality:

$$\begin{aligned}
&\text{Set } \hat{l}_0 \leftarrow l\text{ and } G \leftarrow E \leftarrow F;\text{ perform (62);} \\
&\text{while } G < E,\text{ set } L \leftarrow R_G,\; G \leftarrow G + 1,\text{ and} \\
&\qquad\text{take account of } (u, v)\text{ for all } (u, v)\text{ in } \texttt{TIMP}(L).
\end{aligned} \tag{73}$$

<!-- [Vol. 4B | Book Page 230 | PDF Page 250] -->
<a id="page-230"></a>

Now "take account of $(u, v)$" means "if either $u$ or $v$ is fixed true (in context $T$), or if neither $u$ nor $v$ is fixed, do nothing; if both $u$ and $v$ are fixed false, go to $\texttt{CONFLICT}$; if $u$ is fixed false but $v$ isn't fixed, perform (62) with $l \leftarrow v$; if $v$ is fixed false but $u$ isn't fixed, perform (62) with $l \leftarrow u$."

Since double-looking is costly, we want to try it only when there's a fairly good chance that it will be helpful, namely when $H(l_0)$ is large. But how large is large enough? The proper threshold depends on the problem being solved: Some sets of clauses are handled more quickly by double-looking, while others are immune to such insights. Marijn Heule and Hans van Maaren [*LNCS* **4501** (2007), 258–271] have developed an elegant feedback mechanism that automatically tunes itself to the characteristics of the problem at hand: Let $\tau$ be a "trigger," initially $0$. Step Y1 allows double-look only if $H(l_0) > \tau$; otherwise $\tau$ is decreased to $\beta\tau$, where $\beta$ is a damping factor (typically $0.999$), so that double-looking will become more attractive. On the other hand if double-look doesn't find a contradiction that makes $l_0$ proto false, the trigger is raised to $H(l_0)$ in step Y6.

**Algorithm Y** (*Double lookahead for Algorithm X*). This algorithm, invoked in step X10, uses the same data structures (and a few more) to look ahead more deeply. Parameters $\beta$ and $Y$ are explained above. Initially $\texttt{DFAIL}(l) = 0$ for all $l$.
- **Y1.** [Filter.] Terminate if $\texttt{DFAIL}(l_0) = \texttt{ISTAMP}$, or if $T + 2S(Y + 1) > \texttt{PT}$. Otherwise, if $H(l_0) \le \tau$, set $\tau \leftarrow \beta\tau$ and terminate.
- **Y2.** [Initialize.] Set $\texttt{BASE} \leftarrow T - 2$, $\texttt{LBASE} \leftarrow \texttt{BASE} + 2S\cdot Y$, $\texttt{DT} \leftarrow \texttt{LBASE} + \texttt{LO}[j]$, $i \leftarrow \hat{\jmath}' \leftarrow \hat{\jmath} \leftarrow 0$, $E \leftarrow F$, and $\texttt{CONFLICT} \leftarrow \text{Y8}$. Perform (62) with $l \leftarrow l_0$ and $T \leftarrow \texttt{DT}$.
- **Y3.** [Choose $l$ for double look.] Set $l \leftarrow \texttt{LL}[\hat{\jmath}]$ and $T \leftarrow \texttt{BASE} + \texttt{LO}[\hat{\jmath}]$. If $l$ is not fixed in context $T$, go to Y5. Otherwise, if $l$ is fixed false but not Dfalse, do step Y7 with $l \leftarrow \bar{l}$.
- **Y4.** [Move to next.] Set $\hat{\jmath} \leftarrow \hat{\jmath} + 1$. If $\hat{\jmath} = S$, set $\hat{\jmath} \leftarrow 0$ and $\texttt{BASE} \leftarrow \texttt{BASE} + 2S$. Go to Y6 if $\hat{\jmath}' = \hat{\jmath}$, or if $\hat{\jmath} = 0$ and $\texttt{BASE} = \texttt{LBASE}$. Otherwise return to Y3.
- **Y5.** [Look ahead.] Perform (73), and return to Y4 (if no conflict arises).
- **Y6.** [Finish.] Generate new binary clauses $(\bar{l}_0 \lor W_k)$ for $0 \le k < i$. Then set $\texttt{BASE} \leftarrow \texttt{LBASE}$, $T \leftarrow \texttt{DT}$, $\tau \leftarrow H(l_0)$, $\texttt{DFAIL}(l_0) \leftarrow \texttt{ISTAMP}$, $\texttt{CONFLICT} \leftarrow \text{X13}$, and terminate.
- **Y7.** [Assume also $l$.] Set $\hat{\jmath}' \leftarrow \hat{\jmath}$, $T' \leftarrow T$, and perform (73) with $T \leftarrow \texttt{DT}$. Then set $T \leftarrow T'$, $W_i \leftarrow \hat{l}_0$, $i \leftarrow i + 1$. (This step is a subroutine.)
- **Y8.** [Recover from conflict.] If $T < \texttt{DT}$, do step Y7 with $l \leftarrow \neg\texttt{LL}[\hat{\jmath}]$ and go to Y4. Otherwise set $\texttt{BASE} \leftarrow \texttt{LBASE}$, $\texttt{CONFLICT} \leftarrow \text{X13}$, and exit to X13. $\blacksquare$

Some quantitative statistics will help to ground these algorithms in reality: When Algorithm L was let loose on $\textit{rand}(3, 2062, 500, 314)$, a problem with 500 variables and 2062 random ternary clauses, it proved unsatisfiability after making $684{,}433{,}234{,}661$ memory accesses and constructing a search tree of $9{,}530{,}489$ nodes. Exercise 173 explains what would have happened if various parts of the algorithm had been disabled. None of the other SAT solvers we shall discuss are able to handle such large random problems in a reasonable amount of time.

<!-- [Vol. 4B | Book Page 231 | PDF Page 251] -->
<a id="page-231"></a>

#### Random satisfiability.

There seems to be no easy way to analyze the satisfiability problem under random conditions. In fact, the basic question "How many random clauses of 3SAT on $n$ variables do we need to consider, on the average, before they can't all be satisfied?" is a famous unsolved research problem.

From a practical standpoint this question isn't as relevant as the analogous questions were when we studied algorithms for sorting or searching, because real-world instances of 3SAT tend to have highly *non*random clauses. Deviations from randomness in combinatorial algorithms often have a dramatic effect on running time, while methods of sorting and searching generally stay reasonably close to their expected behavior. Thus a focus on randomness can be misleading. On the other hand, random SAT clauses do serve as a nice, clean model, so they give us insights into what goes on in Boolean territory. Furthermore the mathematical issues are of great interest in their own right. And fortunately, much of the basic theory is in fact elementary and easy to understand. So let's take a look at it.

Exercise 180 shows that random satisfiability can be analyzed *exactly*, when there are at most five variables. We might as well start there, because the "tiny" 5-variable case is still large enough to shed some light on the bigger picture. When there are $n$ variables and $k$ literals per clause, the number $N$ of possible clauses that involve $k$ different variables is clearly $2^k \binom{n}{k}$: There are $\binom{n}{k}$ ways to choose the variables, and $2^k$ ways to either complement or not. So we have, for example, $N = 2^3 \binom{5}{3} = 80$ possible clauses in a 3SAT problem on 5 variables.

Let $q_m$ be the probability that $m$ of those clauses, distinct but otherwise selected at random, are satisfiable. Thus $q_m = Q_m / \binom{N}{m}$, where $Q_m$ is the number of ways to choose $m$ of the $N$ clauses so that at least one Boolean vector $x = x_1\dots x_n$ satisfies them all. Figure 83 illustrates these probabilities when $k = 3$ and $n = 5$. Suppose we're being given distinct random clauses one by one. According to Fig. 83, the chances are better than 77% that we'll still be able to satisfy them after 20 different clauses have been received, because $q_{20} \approx 0.776$. But by the time we've accumulated 30 of the 80 clauses, the chance of satisfiability has dropped to $q_{30} \approx 0.179$; and after ten more we reach $q_{40} \approx 0.016$.

![Fig. 83. The probability q_m that m distinct clauses of 3SAT on 5 variables are simultaneously satisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_83_3sat_prob_qm.png)

> **Fig. 83.** The probability $q_m$ that $m$ distinct clauses of 3SAT on 5 variables are simultaneously satisfiable, for $0 \le m \le 80$.

The illustration makes it appear as if $q_m = 1$ for $m < 15$, say, and as if $q_m = 0$ for $m > 55$. But $q_8$ is actually *less* than $1$, because of (6); exercise 179 gives the exact value. And $q_{70}$ is *greater* than $0$, because $Q_{70} = 32$; indeed, every Boolean vector $x$ satisfies exactly $(2^k - 1)\binom{n}{k} = (1 - 2^{-k})N$ of the $N$ possible $k$-clauses, so it's no surprise that 70 noncontradictory 3-clauses on 5 variables can be found. Of course those clauses will hardly ever be the first 70 received, in a random situation. The actual value of $q_{70}$ is $32 / 1646492110120 \approx 2 \times 10^{-11}$.

<!-- [Vol. 4B | Book Page 232 | PDF Page 252] -->
<a id="page-232"></a>

![Fig. 84. The total number T_m of different Boolean vectors x = x_1...x_5 that simultaneously satisfy m distinct clauses of 3SAT on 5 variables, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_84_3sat_solutions_tm.png)

> **Fig. 84.** The total number $T_m$ of different Boolean vectors $x = x_1\dots x_5$ that simultaneously satisfy $m$ distinct clauses of 3SAT on 5 variables, for $0 \le m \le 80$.

Figure 84 portrays the same process from another standpoint: It shows *in how many ways* a random set of $m$ clauses can be satisfied. This value, $T_m$, is a random variable whose mean is indicated in black, surrounded by a gray region that shows the mean plus-or-minus the standard deviation. For example, $T_0$ is always 32, and $T_1$ is always 28; but $T_2$ is either 24, 25, or 26, and it takes these values with the respective probabilities $(2200, 480, 480)/3160$. Thus the mean for $m = 2$ is $\approx 24.5$, and the standard deviation is $\approx 0.743$.

When $m = 20$, we know from Fig. 83 that $T_{20}$ is nonzero more than 77% of the time; yet Fig. 84 shows that $T_{20} \approx 1.47 \pm 1.17$. (Here the notation $\mu \pm \sigma$ stands for the mean value $\mu$ with standard deviation $\sigma$.) It turns out, in fact, that 20 random clauses are *uniquely satisfiable*, with $T_{20} = 1$, more than 33% of the time; and the probability that $T_{20} > 4$ is only $0.013$. With 30 clauses, satisfiability gets dicier and dicier: $T_{30} \approx 0.20 \pm 0.45$; indeed, $T_{30}$ is less than 2, more than 98% of the time — although it can be as high as 11 if the clause-provider is being nice to us. By the time 40 clauses are reached, the odds that $T_{40}$ exceeds 1 are less than 1 in 4700. Figure 85 shows the probability that $T_m = 1$ as $m$ varies.

![Fig. 85. Pr(T_m = 1), the probability that m distinct clauses of 3SAT on 5 variables are uniquely satisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_85_3sat_unique_prob.png)

> **Fig. 85.** $\Pr(T_m = 1)$, the probability that $m$ distinct clauses of 3SAT on 5 variables are uniquely satisfiable, for $0 \le m \le 80$.

Let $P$ be the number of clauses that have been received when we're first unable to satisfy them all. Thus we have $P = m$ with probability $p_m$, where $p_m = q_{m-1} - q_m$ is the probability that $m - 1$ random clauses are satisfiable but $m$ are not. These probabilities are illustrated in Fig. 86. Is it surprising that Figs. 85 and 86 look roughly the same? (See exercise 183.)

The expected "stopping time," $\operatorname{E} P$, is by definition equal to $\sum_m m p_m$; and it's not difficult to see, for example by using the technique of summation by parts (exercise 1.2.7–10), that we can compute it by summing the probabilities in Fig. 83:

$$\operatorname{E} P \;=\; \sum_m q_m. \tag{74}$$

<!-- [Vol. 4B | Book Page 233 | PDF Page 253] -->
<a id="page-233"></a>

![Fig. 86. The stopping time probabilities, p_m, that m distinct clauses of 3SAT on 5 variables have just become unsatisfiable, for 0 <= m <= 80.](../../assets/vol4b/fig_07_2_2_2_86_3sat_stopping_time.png)

> **Fig. 86.** The stopping time probabilities, $p_m$, that $m$ distinct clauses of 3SAT on 5 variables have just become unsatisfiable, for $0 \le m \le 80$.

The variance of $P$, namely $\operatorname{E}(P - \operatorname{E} P)^2 = (\operatorname{E} P^2) - (\operatorname{E} P)^2$, also has a simple expression in terms of the $q$'s, because

$$\operatorname{E} P^2 \;=\; \sum_m (2m + 1) q_m. \tag{75}$$

In Figs. 83 and 86 we have $\operatorname{E} P \approx 25.22$, with variance $\approx 35.73$.

So far we've been focusing our attention on 3SAT problems, but the same ideas apply also to $k$SAT for other clause sizes $k$. Figure 87 shows exact results for the probabilities when $n = 5$ and $1 \le k \le 4$. Larger values of $k$ give clauses that are easier to satisfy, so they increase the stopping time. With five variables the typical stopping times for random 1SAT, 2SAT, 3SAT, and 4SAT turn out to be respectively $4.06 \pm 1.19$, $11.60 \pm 3.04$, $25.22 \pm 5.98$, and $43.39 \pm 7.62$. In general if $P_{k,n}$ is the stopping time for $k$SAT on $n$ variables, we let

$$S_{k,n} \;=\; \operatorname{E} P_{k,n} \tag{76}$$

be its expected value.

![Fig. 87. Extension of Fig. 83 to clauses of other sizes.](../../assets/vol4b/fig_07_2_2_2_87_ksat_prob.png)

> **Fig. 87.** Extension of Fig. 83 to clauses of other sizes.

Our discussions so far have been limited in another way too: We've been assuming that $m$ *distinct* clauses are being presented to a SAT solver for solution. In practice, however, it's much easier to generate clauses by allowing repetitions, so that every clause is chosen without any dependence on the past history. In other words, there's a more natural way to approach random satisfiability, by assuming that $N^m$ possible *ordered sequences* of clauses are equally likely after $m$ steps, not that we have $\binom{N}{m}$ equally likely *sets* of clauses.

Let $\hat{q}_m$ be the probability that $m$ random clauses $C_1 \land \dots \land C_m$ are satisfiable, where each $C_j$ is randomly chosen from among the $N = 2^k \binom{n}{k}$ possibilities in a $k$SAT problem on $n$ variables. Figure 88 illustrates these probabilities in the case $k = 3$, $n = 5$; notice that we always have $\hat{q}_m \ge q_m$. If $N$ is large while $m$ is small, it's clear that $\hat{q}_m$ will be very close to $q_m$, because repeated clauses are unlikely in such a case. Still, we must keep in mind that $q_N$ is always zero, while $\hat{q}_m$ is *never* zero. Furthermore, the "birthday paradox" discussed in Section 6.4 warns

<!-- [Vol. 4B | Book Page 234 | PDF Page 254] -->
<a id="page-234"></a>

![Fig. 88. Random 3SAT on 5 variables when the clauses are sampled with replacement.](../../assets/vol4b/fig_07_2_2_2_88_3sat_with_replacement.png)

> **Fig. 88.** Random 3SAT on 5 variables when the clauses are sampled with replacement. The probabilities $\hat{q}_m$ are shown with a black line; the smaller probabilities $q_m$ of Fig. 83 are shown in gray.

us that repetitions aren't as rare as we might expect. The deviations of $\hat{q}_m$ from $q_m$ are particularly noticeable in small cases such as the scenario of Fig. 88.

In any event, there's a direct way to compute $\hat{q}_m$ from the probabilities $q_t$ and the value of $N$ (see exercise 184):

$$\hat{q}_m \;=\; \sum_{t=0}^N \left\{\begin{matrix} m \\ t \end{matrix}\right\} t!\, q_t \binom{N}{t} \Big/ N^m. \tag{77}$$

And there are surprisingly simple formulas analogous to (74) and (75) for the stopping time $\widehat{P}$, where $\hat{p}_m = \hat{q}_{m-1} - \hat{q}_m$, as shown in exercise 186:

$$\begin{aligned}
\operatorname{E}\widehat{P} &= \sum_{m=0}^{N-1} \frac{N}{N - m} q_m; \tag{78} \\[6pt]
\operatorname{E}\widehat{P}^2 &= \sum_{m=0}^{N-1} \frac{N}{N - m} q_m \biggl(1 + 2\biggl(\frac{N}{N - 1} + \dots + \frac{N}{N - m}\biggr)\biggr). \tag{79}
\end{aligned}$$

These formulas prove that the expected behavior of $\widehat{P}$ is very much like that of $P$, if $q_m$ is small whenever $m/N$ isn't small. In the case $k = 3$ and $n = 5$, the typical stopping times $\widehat{P} = 30.58 \pm 9.56$ are significantly larger than those of $P$; but we are mostly interested in cases where $n$ is large and where $\hat{q}_m$ is essentially indistinguishable from $q_m$. In order to indicate plainly that the probability $\hat{q}_m$ depends on $k$ and $n$ as well as on $m$, we shall denote it henceforth by $S_k(m, n)$:

$$S_k(m, n) = \Pr(m \text{ random clauses of } k\text{SAT are satisfiable}), \tag{80}$$

where the $m$ clauses are "sampled with replacement" (they needn't be distinct). Suitable pseudorandom clauses $\textit{rand}(k, m, n, \textit{seed})$ can easily be generated.

Exact formulas appear to be out of reach when $n > 5$, but we can make empirical tests. For example, extensive experiments on random 3SAT problems by B. Selman, D. G. Mitchell, and H. J. Levesque [*Artificial Intelligence* **81** (1996), 17–29] showed a dramatic drop in the chances of satisfiability when the number of clauses exceeds about $4.27n$. This "phase transition" becomes much sharper as $n$ grows (see Fig. 89).

Similar behavior occurs for random $k$SAT, and this phenomenon has spawned an enormous amount of research aimed at evaluating the so-called *satisfiability thresholds*

$$\alpha_k \;=\; \lim_{n\to\infty} S_{k,n}/n. \tag{81}$$

<!-- [Vol. 4B | Book Page 235 | PDF Page 255] -->
<a id="page-235"></a>

![Fig. 89. Empirical probability data shows that random 3SAT problems rapidly become unsatisfiable when there are more than alpha_3 n clauses, if n is large enough.](../../assets/vol4b/fig_07_2_2_2_89_3sat_phase_transition.png)

> **Fig. 89.** Empirical probability data shows that random 3SAT problems rapidly become unsatisfiable when there are more than $\alpha_3 n$ clauses, if $n$ is large enough.

Indeed, we can obtain quite difficult $k$SAT problems by generating approximately $\alpha_k n$ random $k$-clauses, using empirically observed estimates of $\alpha_k$. If $n$ is large, the running time for random 3SAT with $4.3n$ clauses is typically orders of magnitude larger than it is when the number of clauses is $4n$ or $4.6n$. (And still tougher problems arise in rare instances when we have, say, $3.9n$ clauses that happen to be *un*satisfiable.)

Strictly speaking, however, nobody has been able to prove that the so-called constants $\alpha_k$ actually exist, for all $k$! The empirical evidence is overwhelming; but rigorous proofs for $k = 3$ have so far only established the bounds

$$\liminf_{n\to\infty} S_{3,n}/n \ge 3.52; \qquad \limsup_{n\to\infty} S_{3,n}/n \le 4.49. \tag{82}$$

[See M. Hajiaghayi and G. B. Sorkin, arXiv:math/0310193 [math.CO] (2003), 8 pages; A. C. Kaporis, L. M. Kirousis, and E. G. Lalas, *Random Struct. & Alg.* **28** (2006), 444–480; J. Díaz, L. Kirousis, D. Mitsche, and X. Pérez-Giménez, *Theoretical Comp. Sci.* **410** (2009), 2920–2934.] A "sharp threshold" result has been established by E. Friedgut [*J. American Math. Soc.* **12** (1999), 1017–1045, 1053–1054], who proved the existence for $k \ge 2$ of functions $\alpha_k(n)$ with

$$\lim_{n\to\infty} S_k\bigl(\lfloor (\alpha_k(n) - \epsilon)n\rfloor, n\bigr) = 1, \qquad \lim_{n\to\infty} S_k\bigl(\lfloor (\alpha_k(n) + \epsilon)n\rfloor, n\bigr) = 0, \tag{83}$$

when $\epsilon$ is any positive number. But those functions might not approach a limit. They might, for example, fluctuate periodically, like the "wobble function" that we encountered in Eq. 5.2.2–(47).

The current best guess for $\alpha_3$, based on heuristics of the "survey propagation" technique to be discussed below, is that $\alpha_3 = 4.26675 \pm 0.00015$ [S. Mertens, M. Mézard, and R. Zecchina, *Random Structures & Algorithms* **28** (2006), 340–373]. Similarly, it appears reasonable to believe that $\alpha_4 \approx 9.931$, $\alpha_5 \approx 21.12$, $\alpha_6 \approx 43.37$, $\alpha_7 \approx 87.79$. The $\alpha$'s grow as $\Theta(2^k)$ (see exercise 195); and they *are* known to be constant when $k$ is sufficiently large [see J. Ding, A. Sly, and N. Sun, *STOC* **47** (2015), 59–68].

#### Analysis of random 2SAT.

Although nobody knows how to prove that random 3SAT problems almost always become unsatisfiable when the number of clauses reaches $\approx 4.27n$, the corresponding question for 2SAT does have a nice answer: *The satisfiability threshold $\alpha_2$ equals $1$.* For example, when the author first tried 1000 random 2SAT problems with a million variables, 999 of them turned out to be satisfiable when there were 960,000 clauses, while all were unsatisfiable when the number of clauses rose to 1,040,000. Figure 90 shows how this transition becomes sharper as $n$ increases.

<!-- [Vol. 4B | Book Page 236 | PDF Page 256] -->
<a id="page-236"></a>

![Fig. 90. Empirical satisfaction probabilities for 2SAT with approximately n random clauses.](../../assets/vol4b/fig_07_2_2_2_90_2sat_phase_transition.png)

> **Fig. 90.** Empirical satisfaction probabilities for 2SAT with approximately $n$ random clauses. (When $n = 100$, the probability doesn't become negligible until more than roughly 180 clauses have been generated.)

The fact that $S_{2,n} \approx n$ was discovered in 1991 by V. Chvátal and B. Reed [*FOCS* **33** (1992), 620–627], and the same result was obtained independently at about the same time by A. Goerdt and by W. Fernandez de la Vega [see *J. Comp. Syst. Sci.* **53** (1996), 469–486; *Theor. Comp. Sci.* **265** (2001), 131–146].

The study of this phenomenon is instructive, because it relies on properties of the digraph that characterizes all instances of 2SAT. Furthermore, the proof below provides an excellent illustration of the "first and second moment principles," equations MPR–(21) and MPR–(22). Armed with those principles, we're ready to derive the 2SAT threshold:

**Theorem C.** *Let $c$ be a fixed constant. Then*

$$\lim_{n\to\infty} S_2(\lfloor cn\rfloor, n) \;=\; \begin{cases} 1, & \text{if } c < 1; \\ 0, & \text{if } c > 1. \end{cases} \tag{84}$$

*Proof.* Every 2SAT problem corresponds to an *implication digraph* on the literals, with arcs $\bar{l} \longrightarrow l'$ and $\bar{l}' \longrightarrow l$ for each clause $l \lor l'$. We know from Theorem 7.1.1K that a set of 2SAT clauses is satisfiable if and only if no strong component of its implication digraph contains both $x$ and $\bar{x}$ for some variable $x$. That digraph has $2m = 2\lfloor cn\rfloor$ arcs and $2n$ vertices. If it were a random digraph, well-known theorems of Karp (which we shall study in Section 7.4.4) would imply that only $O(\log n)$ vertices are reachable from any given vertex when $c < 1$, but that there is a unique "giant strong component" of size $\Omega(n)$ when $c > 1$.

The digraph that arises from random 2SAT isn't truly random, because its arcs come in pairs, $u \longrightarrow v$ and $\bar{v} \longrightarrow \bar{u}$. But intuitively we can expect that similar behavior will apply to digraphs that are just halfway random. For example, when the author generated a random 2SAT problem with $n = 1000000$ and $m = .99n$, the resulting digraph had only two complementary pairs of strong components with more than one vertex, and their sizes were only $2, 2$ and $7, 7$; so the clauses were easily satisfiable. Adding another $.01n$ clauses didn't increase the number of nontrivial strong components, and the problem remained satisfiable. But another experiment with $m = n = 1000000$ yielded a strong component of size 420, containing 210 variables and their complements; that problem was unsatisfiable.

Based on a similar intuition into the underlying structure, Chvátal and Reed introduced the following "snares and snakes" approach to the proof of Theorem C: Let's say that an *$s$-chain* is any sequence of $s$ strictly distinct literals; thus there are $2^s n^{\underline{s}}$ possible $s$-chains. Every $s$-chain $C$ corresponds to clauses

$$(\bar{l}_1 \lor l_2),\; (\bar{l}_2 \lor l_3),\; \dots,\; (\bar{l}_{s-1} \lor l_s), \tag{85}$$

<!-- [Vol. 4B | Book Page 237 | PDF Page 257] -->
<a id="page-237"></a>

which in turn correspond to two paths

$$l_1 \longrightarrow l_2 \longrightarrow l_3 \longrightarrow \dots \longrightarrow l_s \quad\text{and}\quad \bar{l}_s \longrightarrow \dots \longrightarrow \bar{l}_3 \longrightarrow \bar{l}_2 \longrightarrow \bar{l}_1 \tag{86}$$

in the digraph. An *$s$-snare* $(C; t, u)$ consists of an $s$-chain $C$ and two indices $t$ and $u$, where $1 < t \le s$ and $1 \le |u| < s$; it specifies the clauses (85) together with

$$(l_t \lor l_1) \qquad\text{and}\qquad (\bar{l}_s \lor l_u)\text{ if } u > 0,\; (\bar{l}_s \lor \bar{l}_{-u})\text{ if } u < 0, \tag{87}$$

representing $\bar{l}_t \longrightarrow l_1$ and either $l_s \longrightarrow l_{|u|}$ or $l_s \longrightarrow \bar{l}_{|u|}$. The number of possible $s$-snares is $2^{s+1}(s - 1)^2 n^{\underline{s}}$. Their clauses are rarely all present when $m$ is small.

Exercise 200 explains how to use these definitions to prove Theorem C in the case $c < 1$. First we show that *every unsatisfiable 2SAT formula contains all the clauses of at least one snare*. Then, if we define the binary random variable

$$X(C; t, u) \;=\; [\text{all clauses of } (C; t, u) \text{ are present}], \tag{88}$$

it isn't difficult to prove that the snares of every $s$-chain $C$ are unlikely:

$$\operatorname{E} X(C; t, u) \;\le\; m^{s+1} / \bigl(2n(n - 1)\bigr)^{s+1}. \tag{89}$$

Finally, letting $X$ be the sum of $X(C; t, u)$ over all snares, we obtain

$$\operatorname{E} X = \sum \operatorname{E} X(C; t, u) \le \sum_{s\ge 0} 2^{s+1} s(s - 1) n^s \biggl(\frac{m}{2n(n - 1)}\biggr)^{s+1} = \frac{2}{n}\biggl(\frac{m}{n - 1 - m}\biggr)^3$$

by Eq. 1.2.9–(20). This formula actually establishes a stronger form of (84), because it shows that $\operatorname{E} X$ is only $O(n^{-1/4})$ when $m = n - n^{3/4} > cn$. Thus

$$S_2\bigl(\lfloor n - n^{3/4}\rfloor, n\bigr) \;\ge\; \Pr(X = 0) \;=\; 1 - \Pr(X > 0) \;\ge\; 1 - O(n^{-1/4}) \tag{90}$$

by the first moment principle.

The other half of Theorem C can be proved by using the concept of a *$t$-snake*, which is the special case $(C; t, -t)$ of a $(2t - 1)$-snare. In other words, given any chain $(l_1, \dots, l_t, \dots, l_{2t-1})$, with $s = 2t - 1$ and $l_t$ in the middle, a $t$-snake generates the clauses (85) together with $(l_t \lor l_1)$ and $(\bar{l}_s \lor \bar{l}_t)$. When $t = 5$, for example, and $(l_1, \dots, l_{2t-1}) = (x_1, \dots, x_9)$, the $2t = 10$ clauses are

$$51,\; \bar{1}2,\; \bar{2}3,\; \bar{3}4,\; \bar{4}5,\; \bar{5}6,\; \bar{6}7,\; \bar{7}8,\; \bar{8}9,\; \bar{9}\bar{5},$$

and they correspond to 20 arcs that loop around to form a strong component as shown here. We will prove that, when $c > 1$ in (84), the digraph almost always contains such impediments to satisfiability.

![Strong component formed by a 5-snake with 20 arcs](../../assets/vol4b/fig_07_2_2_2_5snake_digraph.png)

Given a $(2t - 1)$-chain $C$, where the parameter $t$ will be chosen later, let

$$X_C \;=\; [\text{each clause of } (C; t, -t) \text{ occurs exactly once}]. \tag{91}$$

The expected value $\operatorname{E} X_C$ is clearly $f(2t)$, where

$$f(r) = m^{\underline{r}} \bigl(2n(n - 1) - r\bigr)^{m-r} \big/ \bigl(2n(n - 1)\bigr)^m \tag{92}$$

<!-- [Vol. 4B | Book Page 238 | PDF Page 258] -->
<a id="page-238"></a>

is the probability that $r$ specific clauses occur once each. Notice that

$$f(r) = \biggl(\frac{m}{2n(n - 1)}\biggr)^r \biggl(1 + O\biggl(\frac{r^2}{m}\biggr) + O\biggl(\frac{rm}{n^2}\biggr)\biggr); \tag{93}$$

thus the relative error will be $O(t^2/n)$ if $m = \Theta(n)$ as $n \to \infty$.

Now let $X = \sum X_C$, summed over all $R = 2^{2t-1} n^{\underline{2t-1}}$ possible $t$-snakes $C$; thus $\operatorname{E} X = R f(2t)$. We want to show that $\Pr(X > 0)$ is very nearly $1$, using the second moment principle; so we want to show that the expectation $\operatorname{E} X^2 = \operatorname{E}\bigl(\sum_C X_C\bigr)\bigl(\sum_D X_D\bigr) = \sum_C \sum_D \operatorname{E} X_C X_D$ is small. The key observation is that

$$\operatorname{E} X_C X_D = f(4t - r) \qquad \text{if } C \text{ and } D \text{ have exactly } r \text{ clauses in common.} \tag{94}$$

Let $p_r$ be the probability that a randomly chosen $t$-snake has exactly $r$ clauses in common with the fixed snake $(x_1, \dots, x_{2t-1})$. Then

$$\begin{aligned}
\frac{\operatorname{E} X^2}{(\operatorname{E} X)^2} &= \frac{R^2 \sum_{r=0}^{2t} p_r f(4t - r)}{R^2 f(2t)^2} \\
&= \sum_{r=0}^{2t} p_r \frac{f(4t - r)}{f(2t)^2} = \sum_{r=0}^{2t} p_r \biggl(\frac{2n(n - 1)}{m}\biggr)^r \biggl(1 + O\biggl(\frac{t^2}{n}\biggr)\biggr).
\end{aligned} \tag{95}$$

By studying the interaction of snakes (see exercise 201) one can prove that

$$(2n)^r p_r \;=\; O(t^4/n) + O(t)[r \ge t] + O(n)[r = 2t], \qquad \text{for } 1 \le r \le 2t. \tag{96}$$

Finally then, as explained in exercise 202, we can choose $t = \lfloor n^{1/5}\rfloor$ and $m = \lfloor n + n^{5/6}\rfloor$, to deduce a sharper form of (84) when $c > 1$:

$$S_2\bigl(\lfloor n + n^{5/6}\rfloor, n\bigr) \;=\; O(n^{-1/30}). \tag{97}$$

(Deep breath.) Theorem C is proved. $\blacksquare$

Much more precise results have been derived by B. Bollobás, C. Borgs, J. T. Chayes, J. H. Kim, and D. B. Wilson, in *Random Structures & Algorithms* **18** (2001), 201–256. For example, they showed that

$$S_2\bigl(\lfloor n - n^{3/4}\rfloor, n\bigr) = \exp\bigl(-\Theta(n^{-1/4})\bigr); \quad S_2\bigl(\lfloor n + n^{3/4}\rfloor, n\bigr) = \exp\bigl(-\Theta(n^{1/4})\bigr). \tag{98}$$

#### Resolution.

The backtracking process of Algorithms A, B, D, and L is closely connected to a logical proof procedure called *resolution*. Starting with a family of clauses called "axioms," there's a simple rule by which new clauses can be derived from this given set: Whenever both $x \lor A'$ and $\bar{x} \lor A''$ are in our repertoire of clauses, we're allowed to derive the "resolvent" clause $A = A' \lor A''$, denoted by $(x \lor A') \diamond (\bar{x} \lor A'')$. (See exercises 218 and 219.)

A *proof by resolution* consists of a directed acyclic graph (dag) whose vertices are labeled with clauses in the following way: (i) Every source vertex is labeled with an axiom. (ii) Every other vertex has in-degree 2. (iii) If the predecessors of vertex $v$ are $v'$ and $v''$, the label of $v$ is $C(v) = C(v') \diamond C(v'')$.

When such a dag has a sink vertex labeled $A$, we call it a "resolution proof of $A$"; and if $A$ is the empty clause, the dag is also called a "resolution refutation."

<!-- [Vol. 4B | Book Page 239 | PDF Page 259] -->
<a id="page-239"></a>

The dag of a proof by resolution can be expanded to a binary tree, by replicating any vertex that has out-degree greater than 1. Such a tree is said to be *regular* if no path from the root to a leaf uses the same variable twice to form a resolvent. For example, Fig. 91 is a regular resolution tree that refutes Rivest's unsatisfiable axioms (6). All arcs in this tree are directed upwards.

![Fig. 91. One way to derive epsilon by resolving the inconsistent clauses (6).](../../assets/vol4b/fig_07_2_2_2_91_resolution_tree.png)

> **Fig. 91.** One way to derive $\epsilon$ by resolving the inconsistent clauses (6).

Notice that Fig. 91 is essentially identical to Fig. 82 on page 217, the backtrack tree by which Algorithm D discovers that the clauses of (6) are unsatisfiable. In fact this similarity is no coincidence: *Every backtrack tree that records the behavior of Algorithm D on a set of unsatisfiable clauses corresponds to a regular resolution tree that refutes those axioms*, unless Algorithm D makes an unnecessary branch. (An unnecessary branch occurs if the algorithm tries $x \leftarrow 0$ and $x \leftarrow 1$ without using their consequences to discover an unsatisfiable subset of axioms.) Conversely, every regular refutation tree corresponds to a sequence of choices by which a backtrack-based SAT solver could prove unsatisfiability.

The reason behind this correspondence isn't hard to see. Suppose both values of $x$ need to be tried in order to prove unsatisfiability. When we set $x \leftarrow 0$ in one branch of the backtrack tree, we replace the original clauses $F$ by $F|\bar{x}$, as in (54). The key point is that *we can prove the empty clause by resolution from $F|\bar{x}$ if and only if we can prove $x$ by resolution from $F$ without resolving on $x$*. (See exercise 224.) Similarly, setting $x \leftarrow 1$ corresponds to changing the clauses from $F$ to $F|x$.

Consequently, if $F$ is an inconsistent set of clauses that has no short refutation tree, Algorithm D cannot conclude that those clauses are unsatisfiable unless it runs for a long time. Neither can Algorithm L, in spite of enhanced lookahead.

R. Impagliazzo and P. Pudlák [*SODA* **11** (2000), 128–136] have introduced an appealing *Prover–Delayer game*, with which it's relatively easy to demonstrate that certain sets of unsatisfiable clauses require large refutation trees. The Prover names a variable $x$, and the Delayer responds by saying either $x \leftarrow 0$ or $x \leftarrow 1$ or $x \leftarrow *$. In the latter case the Prover gets to decide the value of $x$; but the Delayer scores one point. The game ends when the current assignments have falsified at least one clause. If the Delayer has a strategy that guarantees a score of at least $m$ points, exercise 226 shows that every refutation tree has at least $2^m$

<!-- [Vol. 4B | Book Page 240 | PDF Page 260] -->
<a id="page-240"></a>

leaves; hence at least $2^m - 1$ resolutions must be done, and every backtrack-based solver needs $\Omega(2^m)$ operations to declare the clauses unsatisfiable.

We can apply their game, for example, to the following interesting clauses:

$$\begin{align}
(\bar{x}_{jj}), &\qquad \text{for } 1 \le j \le m; \tag{99} \\
(\bar{x}_{ij} \lor \bar{x}_{jk} \lor x_{ik}), &\qquad \text{for } 1 \le i, j, k \le m; \tag{100} \\
(x_{j1} \lor x_{j2} \lor \dots \lor x_{jm}), &\qquad \text{for } 1 \le j \le m. \tag{101}
\end{align}$$

There are $m^2$ variables $x_{jk}$, for $1 \le j, k \le m$, which we can regard as the incidence matrix for a binary relation '$j \prec k$'. With this formulation, (99) says that the relation is irreflexive, and (100) says that it's transitive; thus, (99) and (100) amount to saying that $j \prec k$ is a *partial ordering*. Finally, (101) says that, for every $j$, there's a $k$ with $j \prec k$. So these clauses state that there's a partial ordering on $\{1, \dots, m\}$ in which no element is maximal; and they can't all be satisfied.

We can, however, always score $m - 1$ points if we're playing Delayer in that game, by using the following strategy suggested by Massimo Lauria: At every step we know an ordered set $S$ of elements, regarded as "small"; initially $S = \emptyset$, and we'll have $S = \{j_1, \dots, j_s\}$ when our score is $s$. Suppose the Prover queries $x_{jk}$, and $s < m - 2$. If $j = k$, we naturally reply that $x_{jk} \leftarrow 0$. Otherwise, if $j \notin S$ and $k \notin S$, we respond $x_{jk} \leftarrow *$; then $s \leftarrow s + 1$, and $j_s \leftarrow j$ or $k$ according as the Prover specifies $x_{jk} \leftarrow 1$ or $x_{jk} \leftarrow 0$. Otherwise, if $j \in S$ and $k \notin S$, we respond $x_{jk} \leftarrow 1$; if $j \notin S$ and $k \in S$, we respond $x_{jk} \leftarrow 0$. Finally, if $j = j_a \in S$ and $k = j_b \in S$, we respond $x_{jk} \leftarrow [a < b]$. These responses always satisfy (99) and (100). And no clause of (101) becomes false until the Delayer is finally asked a question with $s = m - 2$. Then the response $x_{jk} \leftarrow *$ gains another point. We've proved

**Theorem R.** *Every refutation tree for the clauses (99), (100), (101) represents at least $2^{m-1} - 1$ resolution steps.* $\blacksquare$

On the other hand, those clauses do have a refutation *dag* of size $O(m^3)$. Let $I_j$ and $T_{ijk}$ stand for the irreflexivity and transitivity axioms (99) and (100); and let $M_{jk} = x_{j1} \lor \dots \lor x_{jk}$, so that (101) is $M_{jm}$. Then we have

$$M_{im} \diamond T_{imk} \;=\; M_{i(m-1)} \lor \bar{x}_{mk}, \qquad \text{for } 1 \le i, k < m. \tag{102}$$

Calling this new clause $M'_{imk}$, we can now derive

$$M_{j(m-1)} \;=\; \bigl(\bigl(\cdots\bigl((M_{mm} \diamond M'_{jm1}) \diamond M'_{jm2}\bigr) \diamond \cdots\bigr) \diamond M'_{jm(m-1)}\bigr) \diamond I_m,$$

for $1 \le j < m$. Hence $(m - 1)^2 + (m - 1)m$ resolutions have essentially reduced $m$ to $m - 1$. Eventually we can therefore derive $M_{11}$; then $M_{11} \diamond I_1 = \epsilon$. [This elegant refutation is due to G. Stålmarck, *Acta Informatica* **33** (1996), 277–280.]

The method we've just used to obtain $M_{j(m-1)}$ from $M_{mm}$ is, incidentally, a special case of a useful general formula called *hyperresolution* that is easily proved by induction on $r$:

$$\begin{aligned}
\bigl(\cdots\bigl((C_0 \lor x_1 \lor \dots \lor x_r) \diamond (C_1 \lor \bar{x}_1)\bigr) \diamond \cdots\bigr) &\diamond (C_r \lor \bar{x}_r) \\
&= C_0 \lor C_1 \lor \dots \lor C_r. \tag{103}
\end{aligned}$$

<!-- [Vol. 4B | Book Page 241 | PDF Page 261] -->
<a id="page-241"></a>

#### \*Lower bounds for general resolution.

Let's change our perspective slightly: Instead of visualizing a proof by resolution as a directed graph, we can think of it as a "straight line" *resolution chain*, analogous to the addition chains of Section 4.6.3 and the Boolean chains of Section 7.1.2. A resolution chain based on $m$ axioms $C_1$, $\dots$, $C_m$ appends additional clauses $C_{m+1}$, $\dots$, $C_{m+r}$, each of which is obtained by resolving two previous clauses of the chain. Formally, we have

$$C_i \;=\; C_{j(i)} \diamond C_{k(i)}, \qquad \text{for } m + 1 \le i \le m + r, \tag{104}$$

where $1 \le j(i) < i$ and $1 \le k(i) < i$. It's a *refutation chain* for $C_1$, $\dots$, $C_m$ if $C_{m+r} = \epsilon$. The tree in Fig. 91, for example, yields the refutation chain

$$12\bar{3},\, 23\bar{4},\, 341,\, 4\bar{1}2,\, \bar{1}\bar{2}3,\, \bar{2}\bar{3}4,\, \bar{3}\bar{4}\bar{1},\, \bar{4}1\bar{2},\, 123,\, 1\bar{2}4,\, \bar{1}2\bar{4},\, \bar{1}\bar{2}\bar{3},\, 12,\, 1\bar{2},\, \bar{1}2,\, \bar{1}\bar{2},\, 1,\, \bar{1},\, \epsilon$$

for the axioms (6); and there are many other ways to refute those axioms, such as

$$12\bar{3},\, 23\bar{4},\, 341,\, 4\bar{1}2,\, \bar{1}\bar{2}3,\, \bar{2}\bar{3}4,\, \bar{3}\bar{4}\bar{1},\, \bar{4}1\bar{2},\, 1\bar{2}\bar{3},\, 1\bar{3},\, 14,\, \bar{3}\bar{4},\, 24,\, 2\bar{4},\, 2,\, \bar{1}3,\, \bar{3}4,\, 1\bar{4},\, \bar{3},\, 1,\, \bar{1},\, \epsilon. \tag{105}$$

This chain is quite different from Fig. 91, and perhaps nicer: It has three more steps, but after forming '$1\bar{2}\bar{3}$' it constructs only very short clauses.

We'll see in a moment that short clauses are crucial if we want short chains. That fact turns out to be important when we try to prove that certain easily understood families of axioms are inherently more difficult than (99), (100), and (101), in the sense that they can't be refuted with a chain of polynomial size.

Consider, for example, the well known "pigeonhole principle," which states that $m + 1$ pigeons don't fit in $m$ pigeon-sized holes. If $x_{jk}$ means that pigeon $j$ occupies hole $k$, for $0 \le j \le m$ and $1 \le k \le m$, the relevant unsatisfiable clauses are

$$\begin{align}
(x_{j1} \lor x_{j2} \lor \dots \lor x_{jm}), &\qquad \text{for } 0 \le j \le m; \tag{106} \\
(\bar{x}_{ik} \lor \bar{x}_{jk}), &\qquad \text{for } 0 \le i < j \le m \text{ and } 1 \le k \le m. \tag{107}
\end{align}$$

("Every pigeon has a hole, but no hole hosts more than one pigeon.") These clauses increased the pigeonhole principle's fame during the 1980s, when Armin Haken [*Theoretical Computer Science* **39** (1985), 297–308] proved that they have no short refutation chain. His result marked the first time that *any* set of clauses had been shown to be intractable for resolution in general.

> *It is absolutely necessary that two people have equally many hairs.*
> — JEAN APPIER HANZELET, *Recreation Mathematicque* (1624)

Haken's original proof was rather complicated. But simpler approaches were eventually found, culminating in a method by E. Ben-Sasson and A. Wigderson [*JACM* **48** (2001), 149–169], which is based on clause length and applies to many other sets of axioms. If $\alpha$ is any sequence of clauses, let us say that its *width*, written $w(\alpha)$, is the length of its longest clause or clauses. Furthermore, if $\alpha_0 = (C_1, \dots, C_m)$, we write $w(\alpha_0 \vdash \epsilon)$ for the minimum of $w(\alpha)$ over all refutation chains $\alpha = (C_1, \dots, C_{m+r})$ for $\alpha_0$, and $\|\alpha_0 \vdash \epsilon\|$ for the minimum length $r$ of all such chains. The following lemma is the key to proving lower bounds with Ben-Sasson and Wigderson's strategy:

<!-- [Vol. 4B | Book Page 242 | PDF Page 262] -->
<a id="page-242"></a>

**Lemma B.** $\|\alpha_0 \vdash \epsilon\| \ge e^{(w(\alpha_0 \vdash \epsilon) - 1)^2 / (8n)} - 2$, *for clauses in $n \ge w(\alpha_0)^2$ variables.*

Thus there's exponential growth if we have $w(\alpha_0) = O(1)$ and $w(\alpha_0 \vdash \epsilon) = \Omega(n)$.

*Proof.* Let $\alpha = (C_1, \dots, C_{m+r})$ be a refutation of $\alpha_0$ with $r = \|\alpha_0 \vdash \epsilon\|$. We will say that a clause is "fat" if its length is $W$ or more, where $W \ge w(\alpha_0)$ is a parameter to be set later. If $\alpha \setminus \alpha_0$ contains $f$ fat clauses, those clauses contain at least $Wf$ literals; hence some literal $l$ appears in at least $Wf/(2n)$ of them.

Now $\alpha|l$, the chain obtained by replacing each clause $C_j$ by $C_j|l$, is a refutation of $\alpha_0|l$ that contains at most $\lfloor \rho f\rfloor$ fat clauses, where $\rho = 1 - W/(2n)$. (The clause $C_j|l$ will be $\wp$ if $l \in C_j$, thus tautological and effectively absent.)

Suppose $f < \rho^{-b}$ for some integer $b$. We will prove, by induction on $b$ and secondarily on the total length of all clauses, that there's a refutation $\beta$ of $\alpha_0$ such that $w(\beta) \le W + b$. This assertion holds when $b = 0$, since $W \ge w(\alpha_0)$. If $b > 0$, there's a refutation $\beta_0$ of $\alpha_0|l$ with $w(\beta_0) \le W + b - 1$, when we choose $l$ as above, because $\rho f < \rho^{1-b}$ and $\alpha|l$ refutes $\alpha_0|l$. Then we can form a resolution chain $\beta_1$ that derives $\bar{l}$ from $\alpha_0$, by inserting $\bar{l}$ appropriately into clauses of $\beta_0$. And there's a simple chain $\beta_2$ that derives the clauses of $\alpha_0|\bar{l}$ from $\alpha_0$ and $\bar{l}$. There's also a refutation $\beta_3$ of $\alpha_0|\bar{l}$ with $w(\beta_3) \le W + b$, by induction, because $\alpha|\bar{l}$ refutes $\alpha_0|\bar{l}$. Thus the combination $\beta = \{\beta_1, \beta_2, \beta_3\}$ refutes $\alpha_0$, with

$$w(\beta) = \max\bigl(w(\beta_0) + 1, w(\beta_2), w(\beta_3)\bigr) \le \max\bigl(W + b, w(\alpha_0), W + b\bigr) = W + b.$$

Finally, exercise 238 chooses $W$ so that we get the claimed bound. $\blacksquare$

The pigeon axioms are too wide to be inserted directly into Lemma B. But Ben-Sasson and Wigderson observed that a simplified version of those axioms, involving only clauses of 5SAT, is already intractable.

Notice that we can regard the variable $x_{jk}$ as indicating the presence of an edge between $a_j$ and $b_k$ in a bipartite graph on the vertices $A = \{a_0, \dots, a_m\}$ and $B = \{b_1, \dots, b_m\}$. Condition (106) says that each $a_j$ has degree $\ge 1$, while condition (107) says that each $b_k$ has degree $\le 1$. There is, however, a bipartite graph $G_0$ on those vertices for which each $a_j$ has degree $\le 5$ and such that the following strong "expansion" condition is satisfied:

$$\textit{Every subset } A' \subseteq A \textit{ with } |A'| \le m/3000 \textit{ has } |\partial A'| \ge |A'| \textit{ in } G_0. \tag{108}$$

Here $\partial A'$ denotes the bipartite boundary of $A'$, namely the set of all $b_k$ that have exactly one neighbor in $A'$.

Given such a graph $G_0$, whose existence is proved (nonconstructively) in exercise 240, we can formulate a *restricted pigeonhole principle*, by which the pigeonhole clauses are unsatisfiable if we also require $\bar{x}_{jk}$ whenever $a_j \not\!\text{---}\, b_k$ in $G_0$.

Let $\alpha(G_0)$ denote the resulting clauses, which are obtained when axioms (106) and (107) are conditioned on all such literals $\bar{x}_{jk}$. Then $w(\alpha(G_0)) \le 5$, and at most $5m + 5$ unspecified variables $x_{jk}$ remain. Lemma B tells us that all refutation chains for $\alpha(G_0)$ have length $\exp\Omega(m)$ if we can prove that they all have width $\Omega(m)$. Haken's theorem, which asserts that all refutation chains for (106) and (107) also have length $\exp\Omega(m)$, will follow, because any short refutation would yield a short refutation of $\alpha(G_0)$ after conditioning on the $\bar{x}_{jk}$.

<!-- [Vol. 4B | Book Page 243 | PDF Page 263] -->
<a id="page-243"></a>

Thus the following result gives our story a happy ending:

**Theorem B.** *The restricted pigeonhole axioms $\alpha(G_0)$ have refutation width*

$$w(\alpha(G_0) \vdash \epsilon) \ge m/6000. \tag{109}$$

*Proof.* We can assign a complexity measure to every clause $C$ by defining

$$\mu(C) = \min\bigl\{\,|A'| \;\big|\; A' \subseteq A \text{ and } \alpha(A') \vdash C\,\bigr\}. \tag{110}$$

Here $\alpha(A')$ is the set of "pigeon axioms" (106) for $a_j \in A'$, together with all of the "hole axioms" (107); and $\alpha(A') \vdash C$ means that clause $C$ can be proved by resolution when starting with only those axioms. If $C$ is one of the pigeon axioms, this definition makes $\mu(C) = 1$, because we can let $A' = \{a_j\}$. And if $C$ is a hole axiom, clearly $\mu(C) = 0$. The subadditive law

$$\mu(C' \diamond C'') \;\le\; \mu(C') + \mu(C'') \tag{111}$$

also holds, because a proof of $C' \diamond C''$ needs at most the axioms of $\alpha(A') \cup \alpha(A'')$ if $C'$ follows from $\alpha(A')$ and $C''$ follows from $\alpha(A'')$.

We can assume that $m \ge 6000$. And we must have $\mu(\epsilon) > m/3000$, because of the strong expansion condition (108). (See exercise 241.) Therefore every refutation of $\alpha(G_0)$ must contain a clause $C$ with $m/6000 \le \mu(C) < m/3000$; indeed, the first clause $C_j$ with $\mu(C_j) \ge m/6000$ will satisfy this condition, by (111).

Let $A'$ be a set of vertices with $|A'| = \mu(C)$ and $\alpha(A') \vdash C$. Also let $b_k$ be any element of $\partial A'$, with $a_j$ its unique neighbor in $A'$. Since $|A' \setminus a_j| < \mu(C)$, there must be an assignment of variables that satisfies all axioms of $\alpha(A' \setminus a_j)$, but falsifies $C$ and the pigeon axiom for $j$. That assignment puts no two pigeons into the same hole, and it places every pigeon of $A' \setminus a_j$.

Now suppose $C$ contains no literal of the form $x_{j'k}$ or $\bar{x}_{j'k}$, for any $a_{j'} \in A$. Then we could set $x_{j'k} \leftarrow 0$ for all $j'$, without falsifying any axiom of $\alpha(A' \setminus a_j)$; and we could then make the axioms of $\alpha(\{a_j\})$ true by setting $x_{jk} \leftarrow 1$. But that change to the assignment would leave $C$ false, contradicting our assumption that $\alpha(A') \vdash C$. Thus $C$ contains some $\pm x_{j'k}$ for each $b_k \in \partial A'$; and we must have $w(C) \ge |\partial A'| \ge m/6000$. $\blacksquare$

A similar proof establishes a linear lower bound on the refutation width, hence an exponential lower bound on the refutation length, of almost all random 3SAT instances with $n$ variables and $\lfloor\alpha n\rfloor$ clauses, for fixed $\alpha$ as $n \to \infty$ (see exercise 243), a theorem of V. Chvátal and E. Szemerédi [*JACM* **35** (1988), 759–768].

*Historical notes:* Proofs by resolution, in the more general setting of first-order logic, were introduced by J. A. Robinson in *JACM* **12** (1965), 23–41. [They're also equivalent to G. Gentzen's "cut rule for sequents," *Mathematische Zeitschrift* **39** (1935), 176–210, III.1.21.] Inspired by Robinson's paper, Gregory Tseytin developed the first nontrivial techniques to prove lower bounds on the length of resolution proofs, based on unsatisfiable graph axioms that are considered in exercise 245. His lectures of 1966 were published in Volume 8 of the Steklov Mathematical Institute Seminars in Mathematics (1968); see A. O. Slisenko's English translation, *Studies in Constructive Mathematics and Mathematical Logic*, part 2 (1970), 115–125.

<!-- [Vol. 4B | Book Page 244 | PDF Page 264] -->
<a id="page-244"></a>

Tseytin pointed out that there's a simple way to get around the lower bounds he had proved for his graph-oriented problems, by allowing new kinds of proof steps: Given any set of axioms $F$, we can introduce a new variable $z$ that doesn't appear anywhere in $F$, and add three new clauses $G = \{xz, yz, \bar{x}\bar{y}\bar{z}\}$; here $x$ and $y$ are arbitrary literals of $F$. It's clear that $F$ is satisfiable if and only if $F \cup G$ is satisfiable, because $G$ essentially says that $z = \operatorname{NAND}(x, y)$. Adding new variables in this way is somewhat analogous to using lemmas when proving a theorem, or to introducing a memo cache in a computer program.

His method, which is called *extended resolution*, can be much faster than pure resolution. For example, it allows the pigeonhole clauses (106) and (107) to be refuted in only $O(m^4)$ steps (see exercise 237). It doesn't appear to help much with certain other classes of problems such as random 3SAT; but who knows?

#### SAT solving via resolution.

The concept of resolution also suggests alternative ways to solve satisfiability problems. In the first place we can use it to eliminate variables: If $F$ is any set of clauses on $n$ variables, and if $x$ is one of those variables, we can construct a set $F'$ of clauses on the other $n - 1$ variables in such a way that $F$ is satisfiable if and only if $F'$ is satisfiable. The idea is simply to resolve every clause of the form $x \lor A'$ with every clause of the form $\bar{x} \lor A''$, and then to discard those clauses.

For example, consider the following six clauses in four variables:

$$1234,\; 1\bar{2},\; \bar{1}\bar{2}\bar{3},\; \bar{1}3,\; 2\bar{3},\; 3\bar{4}. \tag{112}$$

We can eliminate the variable $x_4$ by forming $1234 \diamond 3\bar{4} = 123$. Then we can eliminate $x_3$ by resolving $123$ and $\bar{1}3$ with $\bar{1}\bar{2}\bar{3}$ and $2\bar{3}$:

$$123 \diamond \bar{1}\bar{2}\bar{3} = \wp, \quad 123 \diamond 2\bar{3} = 12, \quad \bar{1}3 \diamond \bar{1}\bar{2}\bar{3} = \bar{1}\bar{2}, \quad \bar{1}3 \diamond 2\bar{3} = \bar{1}2.$$

Now we're left with $\{12, 1\bar{2}, \bar{1}2, \bar{1}\bar{2}\}$, because the tautology $\wp$ goes away. Eliminating $x_2$ gives $\{1, \bar{1}\}$, and eliminating $x_1$ gives $\{\epsilon\}$; hence (112) is unsatisfiable.

This method, which was originally proposed for hand calculation by E. W. Samson and R. K. Mueller in 1955, works beautifully on small problems. But why is it valid? There are (at least) two good ways to understand the reason. First, it's easy to see that $F'$ is satisfiable whenever $F$ is satisfiable, because $C' \diamond C''$ is true whenever $C'$ and $C''$ are both true. Conversely, if $F'$ is satisfied by some setting of the other $n - 1$ variables, that setting must either satisfy $A'$ for all clauses of the form $x \lor A'$, or else it must satisfy $A''$ for all clauses of the form $\bar{x} \lor A''$. (Otherwise neither $A'$ nor $A''$ would be satisfied, for some $A'$ and some $A''$, and the clause $A' \lor A''$ in $F'$ would be false.) Thus at least one of the settings $x \leftarrow 0$ or $x \leftarrow 1$ will satisfy $F$.

Another good way to understand variable elimination is to notice that it corresponds to the elimination of an existential quantifier (see exercise 248).

Suppose $p$ clauses of $F$ contain $x$ and $q$ clauses contain $\bar{x}$. Then the elimination of $x$ will give us at most $pq$ new clauses, in the worst case; so $F'$ will have no more clauses than $F$ did, whenever $pq \le p + q$, namely when $(p - 1)(q - 1) \le 1$. This condition clearly holds whenever $p = 0$ or $q = 0$; indeed, we called $x$ a "pure literal" when such cases arose in Algorithm A. The condition also holds whenever $p = 1$ or $q = 1$, and even when $p = q = 2$.

<!-- [Vol. 4B | Book Page 245 | PDF Page 265] -->
<a id="page-245"></a>

Furthermore we don't always get $pq$ new clauses. Some of the resolvents might turn out to be tautologous, as above; others might be subsumed by existing clauses. (The clause $C$ is said to *subsume* another clause $C'$ if $C \subseteq C'$, in the sense that every literal of $C$ appears also in $C'$. In such cases we can safely discard $C'$.) And some of the resolvents might also subsume existing clauses.

Therefore repeated elimination of variables doesn't always cause the set of clauses to explode. In the worst case, however, it can be quite inefficient.

In January of 1972, Stephen Cook showed his students at the University of Toronto a rather different way to employ resolution in SAT-solving. His elegant procedure, which he called "Method I," essentially learns new clauses by doing resolution on demand:

**Algorithm I** (*Satisfiability by clause learning*). Given $m$ nonempty clauses $C_1 \land \dots \land C_m$ on $n$ Boolean variables $x_1\dots x_n$, this algorithm either proves them unsatisfiable or finds strictly distinct literals $l_1\dots l_n$ that satisfy them all. In the process, new clauses may be generated by resolution (and $m$ will then increase).
- **I1.** [Initialize.] Set $d \leftarrow 0$.
- **I2.** [Advance.] If $d = n$, terminate successfully (the literals $\{l_1, \dots, l_d\}$ satisfy $\{C_1, \dots, C_m\}$). Otherwise set $d \leftarrow d + 1$, and let $l_d$ be a literal strictly distinct from $l_1$, $\dots$, $l_{d-1}$.
- **I3.** [Find falsified $C_i$.] If none of $C_1$, $\dots$, $C_m$ are falsified by $\{l_1, \dots, l_d\}$, go back to I2. Otherwise let $C_i$ be a falsified clause.
- **I4.** [Find falsified $C_j$.] (At this point we have $\bar{l}_d \in C_i \subseteq \{\bar{l}_1, \dots, \bar{l}_d\}$, but no clause is contained in $\{\bar{l}_1, \dots, \bar{l}_{d-1}\}$.) Set $l_d \leftarrow \bar{l}_d$. If none of $C_1$, $\dots$, $C_m$ are falsified by $\{l_1, \dots, l_d\}$, go back to I2. Otherwise let $\bar{l}_d \in C_j \subseteq \{\bar{l}_1, \dots, \bar{l}_d\}$.
- **I5.** [Resolve.] Set $m \leftarrow m + 1$, $C_m \leftarrow C_i \diamond C_j$. Terminate unsuccessfully if $C_m$ is empty. Otherwise set $d \leftarrow \max\{\,t \mid \bar{l}_t \in C_m\,\}$, $i \leftarrow m$, and return to I4. $\blacksquare$

In step I5 the new clause $C_m$ cannot be subsumed by any previous clause $C_k$ for $k < m$, because $C_i \diamond C_j \subseteq \{\bar{l}_1, \dots, \bar{l}_{d-1}\}$. Therefore, in particular, no clause is generated twice, and the algorithm must terminate.

This description is intentionally vague when it uses the word "let" in steps I2, I3, and I4: *Any* available literal $l_d$ can be selected in step I2, and *any* falsified clauses $C_i$ and $C_j$ can be selected in steps I3 and I4, without making the method fail. Thus Algorithm I really represents a family of algorithms, depending on what heuristics are used to make those selections.

For example, Cook proposed the following way ("Method IA") to select $l_d$ in step I2: Choose a literal that occurs most frequently in the set of currently unsatisfied clauses that have the fewest unspecified literals. When applied to the six clauses (112), this rule would set $l_1 \leftarrow 3$ and $l_2 \leftarrow 2$ and $l_3 \leftarrow 1$; then step I3 would find $C_i = \bar{1}\bar{2}\bar{3}$ false. So step I4 would set $l_3 \leftarrow \bar{1}$ and find $C_j = 1\bar{2}$ false, and step I5 would learn $C_7 = \bar{2}\bar{3}$. (See exercise 249 for the sequel.)

Cook's main interest when introducing Algorithm I was to minimize the number of resolution steps; he wasn't particularly concerned with minimizing the running time. Subsequent experiments by R. A. Reckhow [Ph.D. thesis

<!-- [Vol. 4B | Book Page 246 | PDF Page 266] -->
<a id="page-246"></a>

(Univ. Toronto, 1976), 81–84] showed that, indeed, relatively short resolution refutations are found with this approach. Furthermore, exercise 251 demonstrates that Algorithm I can handle the anti-maximal-element clauses (99)–(101) in polynomial time; thus it trounces the exponential behavior exhibited by all backtrack-based algorithms for this problem (see Theorem R).

On the other hand, Algorithm I does tend to fill memory with a great many new clauses when it is applied to large problems, and there's no obvious way to deal with those clauses efficiently. Therefore Cook's method did not appear to be of practical importance, and it remained unpublished for more than forty years.

#### Conflict driven clause learning.

Algorithm I demonstrates the fact that unsuccessful choices of literals can lead us to discover valuable new clauses, thereby increasing our knowledge about the characteristics of a problem. When that idea was rediscovered from another point of view in the 1990s, it proved to be revolutionary: Significant industrial instances of SAT with many thousands or even millions of variables suddenly became feasible for the first time.

The name CDCL solver is often given to these new methods, because they are based on "conflict driven clause learning" rather than on classical backtracking. A CDCL solver shares many concepts with the DPLL algorithms that we've already seen; yet it is sufficiently different that we can understand it best by developing the ideas from scratch. Instead of implicitly exploring a search tree such as Fig. 82, a CDCL solver is built on the notion of a *trail*, which is a sequence $L_0 L_1\dots L_{F-1}$ of strictly distinct literals that do not falsify any clause. We can start with $F = 0$ (the empty trail). As computation proceeds, our task is to extend the current trail until $F = n$, thus solving the problem, or to prove that no solution exists, by essentially learning that the empty clause is true.

Suppose there's a clause $c$ of the form $l \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$, where $a_1$ through $a_k$ are in the trail but $l$ isn't. Literals in the trail are tentatively assumed to be true, and $c$ must be satisfied; so we're forced to make $l$ true. In such cases we therefore append $l$ to the current trail and say that $c$ is its "reason." (This operation is equivalent to what we called "unit propagation" in previous algorithms; those algorithms effectively removed the literals $\bar{a}_1$, $\dots$, $\bar{a}_k$ when they became false, thereby leaving $l$ as a "unit" all by itself. But our new viewpoint keeps each clause $c$ intact, and knows all of its literals.) A *conflict* occurs if the complementary literal $\bar{l}$ is already in the trail, because $l$ can't be both true and false; but let's assume for now that no conflicts arise, so that $l$ can legally be appended by setting $L_F \leftarrow l$ and $F \leftarrow F + 1$.

If no such forcing clause exists, and if $F < n$, we choose a new distinct literal in some heuristic way, and we append it to the current trail with a "reason" of $\Lambda$. Such literals are called *decisions*. They partition the trail into a sequence of decision *levels*, whose boundaries can be indicated by a sequence of indices with $0 = i_0 \le i_1 < i_2 < i_3 < \dots$; literal $L_t$ belongs to level $d$ if and only if $i_d \le t < i_{d+1}$. Level 0, at the beginning of the trail, is special: It contains literals that are forced by clauses of length 1, if such clauses exist. Any such literals are unconditionally true. Every other level begins with exactly one decision.

<!-- [Vol. 4B | Book Page 247 | PDF Page 267] -->
<a id="page-247"></a>

Consider, for example, the problem $\textit{waerden}(3, 3; 9)$ of (9). The first items placed on the trail might be

$$\begin{array}{cccccl}
t & L_t & \text{level} & \text{reason} & & \\
0 & \bar{6} & 1 & \Lambda & \text{(a decision)} & \\
1 & \bar{9} & 2 & \Lambda & \text{(a decision)} & \\
2 & 3 & 2 & 396 & \text{(rearrangement of the clause } 369\text{)} & \\
3 & \bar{4} & 3 & \Lambda & \text{(a decision)} & \\
4 & 5 & 3 & 546 & \text{(rearrangement of the clause } 456\text{)} & \\
5 & 8 & 3 & 846 & \text{(rearrangement of the clause } 468\text{)} & \\
6 & 2 & 3 & 246 & & \\
7 & \bar{7} & 3 & \bar{7}\bar{5}\bar{3} & \text{(rearrangement of the clause } \bar{3}\bar{5}\bar{7}\text{)} & \\
8 & \bar{2} & 3 & \bar{2}\bar{5}\bar{8} & \text{(a conflict!)} &
\end{array} \tag{113}$$

Three decisions were made, and they started levels at $i_1 = 0$, $i_2 = 1$, $i_3 = 3$. Several clauses have been rearranged; we'll soon see why. And propagations have led to a conflict, because both $2$ and $\bar{2}$ have been forced. (We don't actually consider the final entry $L_8$ to be part of the trail, because it contradicts $L_6$.)

If the reason for $l$ includes the literal $\bar{l}'$, we say "$l$ depends directly on $l'$." And if there's a chain of one or more direct dependencies, from $l$ to $l_1$ to $\dots$ to $l_k = l'$, we say simply that "$l$ depends on $l'$." For example, $5$ depends directly on $\bar{4}$ and $\bar{6}$ in (113), and $\bar{2}$ depends directly on $5$ and $8$; hence $\bar{2}$ depends on $\bar{6}$.

Notice that a literal can depend only on literals that precede it in the trail. Furthermore, every literal $l$ that's forced at level $d > 0$ depends directly on some *other* literal on that same level $d$; otherwise $l$ would already have been forced at a previous level. Consequently $l$ must necessarily depend on the $d$th decision.

The reason for reasons is that we need to deal with conflicts. We will see that every conflict allows us to construct a new clause $c$ that must be true whenever the existing clauses are satisfiable, although $c$ itself does not contain any existing clause. Therefore we can "learn" $c$ by adding it to the existing clauses, and we can try again. This learning process can't go on forever, because only finitely many clauses are possible. Sooner or later we will therefore either find a solution or learn the empty clause. That will be nice, especially if it happens sooner.

A conflict clause $c$ on decision level $d$ has the form $\bar{l} \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$, where $l$ and all the $a$'s belong to the trail; furthermore $l$ and at least one $a_i$ belong to level $d$. We can assume that $l$ is rightmost in the trail, of all the literals in $c$. Hence $l$ cannot be the $d$th decision; and it has a reason, say $l \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$. Resolving $c$ with this reason gives the clause $c' = \bar{a}_1 \lor \dots \lor \bar{a}_k \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$, which includes at least one literal belonging to level $d$. If more than one such literal is present, then $c'$ is itself a conflict clause; we can set $c \leftarrow c'$ and repeat the process. Eventually we are bound to obtain a new clause $c'$ of the form $\bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$, where $l'$ is on level $d$ and where $b_1$ through $b_r$ are on lower levels.

Such a $c'$ is learnable, as desired, because it can't contain any existing clauses. (Every subclause of $c'$, including $c'$ itself, would otherwise have given us something to force at a lower level.) We can now *discard* levels $> d'$ of the trail, where $d'$ is the maximum level of $b_1$ through $b_r$; and — this is the punch line —

<!-- [Vol. 4B | Book Page 248 | PDF Page 268] -->
<a id="page-248"></a>

we can append $\bar{l}'$ to the end of level $d'$, with $c'$ as its reason. The forcing process now resumes at level $d'$, as if the learned clause had been present all along.

For example, after the conflict in (113), the initial conflict clause is $c = \bar{2}\bar{5}\bar{8}$, our shorthand notation for $\bar{x}_2 \lor \bar{x}_5 \lor \bar{x}_8$; and its rightmost complemented literal in the trail is $2$, because $5$ and $8$ came earlier. So we resolve $c$ with $246$, the reason for $2$, and get $c' = 4\bar{5}6\bar{8}$. This new clause contains complements of three literals from level 3, namely $\bar{4}$, $5$, and $8$; so it's still a conflict clause. We resolve it with the reason for $8$ and get $c' = 4\bar{5}6$. Again $c'$ is a conflict clause. But the result of resolving this conflict with the reason for $5$ is $c' = 46$, a clause that is falsified by the literals currently on the trail but has only $\bar{4}$ at level 3. Good — we have learned '$46$': In every solution to $\textit{waerden}(3, 3; 9)$, either $x_4$ or $x_6$ must be true.

Thus the sequel to (113) is

$$\begin{array}{cccccl}
t & L_t & \text{level} & \text{reason} & & \\
0 & \bar{6} & 1 & \Lambda & \text{(a decision)} & \\
1 & 4 & 1 & 46 & \text{(the newly learned clause)} &
\end{array} \tag{114}$$

and the next step will be to begin a new level 2, because nothing more is forced.

Notice that the former level 2 has gone away. We've learned that there was no need to branch on the decision variable $x_9$, because $\bar{6}$ already forces $4$. This improvement to the usual backtrack regimen is sometimes called "backjumping," because we've jumped back to a level that can be regarded as the root cause of the conflict that was just discovered.

Exercise 253 explores a possible continuation of (114); dear reader, please jump to it now. Incidentally, the clause '$46$' that we learned in this example involves the complements of former decisions $\bar{4}$ and $\bar{6}$; but exercise 255 shows that newly learned clauses might not contain any decision variables whatsoever.

The process of constructing the learned clause from a conflict is not as difficult as it may seem, because there's an efficient way to perform all of the necessary resolution steps. Suppose, as above, that the initial conflict clause is $\bar{l} \lor \bar{a}_1 \lor \dots \lor \bar{a}_k$. Then we "stamp" each of the literals $a_i$ with a unique number $s$; and we also insert $\bar{a}_i$ into an auxiliary array, which will eventually hold the literals $\bar{b}_1$, $\dots$, $\bar{b}_r$, whenever $a_i$ is a literal that received its value on a level $d'$ with $0 < d' < d$. We stamp $l$ too; and we count how many literals of level $d$ have thereby been stamped. Then we repeatedly go back through the trail until coming to a literal $L_t$ whose stamp equals $s$. If the counter is bigger than $1$ at this point, and if $L_t$'s reason is $L_t \lor \bar{a}'_1 \lor \dots \lor \bar{a}'_{k'}$, we look at each $a'_i$, stamping it and possibly putting it into the $b$ array if it had not already been stamped with $s$. Eventually the count of unresolved literals will decrease to $1$; the learned clause is then $\bar{L}_t \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$.

These new clauses might turn out to be quite large, even when we're solving a problem whose clauses were rather small to start with. For example, Table 3 gives a glimpse of typical behavior in a medium-size problem. It shows the beginning of the trail generated when a CDCL solver was applied to the 2779 clauses of $\textit{waerden}(3, 10; 97)$, after about 10,000 clauses had been learned. (Recall that this problem tries to find a binary vector $x_1 x_2\dots x_{97}$ that has no three equally spaced $0$s and no ten equally spaced $1$s.) Level 18 in the table has just been
