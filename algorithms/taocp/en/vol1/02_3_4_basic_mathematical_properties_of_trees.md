<!-- [Vol. 1 | Book Page 362 | PDF Page 378] -->

### 2.3.4. Basic Mathematical Properties of Trees

Tree structures have been the object of extensive mathematical investigations for many years, long before the advent of computers, and many interesting facts have been discovered about them. In this section we will survey the mathematical theory of trees, which not only gives us more insight into the nature of tree structures but also has important applications to computer algorithms.

Nonmathematical readers are advised to skip to subsection 2.3.4.5, which discusses several topics that arise frequently in the applications we shall study later.

The material that follows comes mostly from a larger area of mathematics known as the theory of graphs. Unfortunately, there will probably never be a standard terminology in this field, and so the author has followed the usual practice of contemporary books on graph theory, namely to use words that are similar but not identical to the terms used in any *other* books on graph theory. An attempt has been made in the following subsections (and, indeed, throughout this book) to choose short, descriptive words for the important concepts, selected from those that are in reasonably common use and that do not sharply conflict with other common terminology. The nomenclature used here is also biased towards computer applications. Thus, an electrical engineer may prefer to call a "tree" what we call a "free tree"; but we want the shorter term "tree" to stand for the concept that is generally used in the computer literature and that is so much

<!-- [Vol. 1 | Book Page 363 | PDF Page 379] -->

![Fig. 29. A graph.](../../assets/vol1/fig_02_29_a_graph.png)

![Fig. 30. A free tree.](../../assets/vol1/fig_02_30_a_free_tree.png)

more important in computer applications. If we were to follow the terminology of some authors on graph theory, we would have to say "finite labeled rooted ordered tree" instead of just "tree," and "topological bifurcating arborescence" instead of "binary tree"!

#### 2.3.4.1. Free trees.

A *graph* is generally defined to be a set of points (called *vertices*) together with a set of lines (called *edges*) joining certain pairs of distinct vertices. There is at most one edge joining any pair of vertices. Two vertices are called *adjacent* if there is an edge joining them. If $V$ and $V'$ are vertices and if $n \ge 0$, we say that $(V_0, V_1, \dots, V_n)$ is a *path* of length $n$ from $V$ to $V'$ if $V = V_0$, $V_k$ is adjacent to $V_{k+1}$ for $0 \le k < n$, and $V_n = V'$. The path is *simple* if $V_0, V_1, \dots, V_{n-1}$ are distinct and if $V_1, \dots, V_{n-1}, V_n$ are distinct. A graph is *connected* if there is a path between any two vertices of the graph. A *cycle* is a simple path of length three or more from a vertex to itself.

These definitions are illustrated in Fig. 29, which shows a connected graph with five vertices and six edges. Vertex $C$ is adjacent to $A$ but not to $B$; there are two paths of length two from $B$ to $C$, namely $(B, A, C)$ and $(B, D, C)$. There are several cycles, including $(B, D, E, B)$.

A *free tree* or "unrooted tree" (Fig. 30) is defined to be a connected graph with no cycles. This definition applies to infinite graphs as well as to finite ones, although for computer applications we naturally are most concerned with finite trees. There are many equivalent ways to define a free tree; some of them appear in the following well-known theorem:

**Theorem A.** *If $G$ is a graph, the following statements are equivalent:*

- a) *$G$ is a free tree.*
- b) *$G$ is connected, but if any edge is deleted, the resulting graph is no longer connected.*
- c) *If $V$ and $V'$ are distinct vertices of $G$, there is exactly one simple path from $V$ to $V'$.*

*Furthermore, if $G$ is finite, containing exactly $n > 0$ vertices, the following statements are also equivalent to* (a), (b) *and* (c)*:*

- d) *$G$ contains no cycles and has $n - 1$ edges.*
- e) *$G$ is connected and has $n - 1$ edges.*

<!-- [Vol. 1 | Book Page 364 | PDF Page 380] -->

*Proof.* (a) implies (b), for if the edge $V \text{---} V'$ is deleted but $G$ is still connected, there must be a simple path $(V, V_1, \dots, V')$ of length two or more — see exercise 2 — and then $(V, V_1, \dots, V', V)$ would be a cycle in $G$.

(b) implies (c), for there is at least one simple path from $V$ to $V'$. And if there were two such paths $(V, V_1, \dots, V')$ and $(V, V'_1, \dots, V')$, we could find the smallest $k$ for which $V_k \ne V'_k$; deleting the edge $V_{k-1}V_k$ would not disconnect the graph, since there would still be a path $(V_{k-1}, V'_k, \dots, V', \dots, V_k)$ from $V_{k-1}$ to $V_k$ that does not use the deleted edge.

(c) implies (a), for if $G$ contains a cycle $(V, V_1, \dots, V)$, there are two simple paths from $V$ to $V_1$.

To show that (d) and (e) are also equivalent to (a), (b), and (c), let us first prove an auxiliary result: If $G$ is any finite graph that has no cycles and at least one edge, then there is at least one vertex that is adjacent to exactly one other vertex. For we take an arbitrary vertex $V_1$ and an adjacent vertex $V_2$; for $k \ge 2$ either $V_k$ is adjacent to $V_{k-1}$ and no other, or it is adjacent to a vertex that we may call $V_{k+1} \ne V_{k-1}$. Since there are no cycles, $V_1, V_2, \dots, V_{k+1}$ must be distinct vertices, so this process must ultimately terminate.

Now assume that $G$ is a tree with $n > 1$ vertices, and let $V_n$ be a vertex that is adjacent to only one other vertex, namely $V_{n-1}$. If we delete $V_n$ and the edge $V_{n-1} \text{---} V_n$, the remaining graph $G'$ is a tree, since $V_n$ appears in no simple path of $G$ except as the first or the last element. This argument proves (by induction on $n$) that $G$ has $n - 1$ edges; hence (a) implies (d).

Assume that $G$ satisfies (d) and let $V_n$, $V_{n-1}$, $G'$ be as in the preceding paragraph. Then the graph $G$ is connected, since $V_n$ is connected to $V_{n-1}$, which (by induction on $n$) is connected to all other vertices of $G'$. Thus (d) implies (e).

Finally assume that $G$ satisfies (e). If $G$ contains a cycle, we can delete any edge appearing in that cycle and $G$ would still be connected. We can therefore continue deleting edges in this way until we obtain a connected graph $G'$ with $n - 1 - k$ edges and no cycles. But since (a) implies (d), we must have $k = 0$, that is, $G = G'$. $\blacksquare$

The idea of a free tree can be applied directly to the analysis of computer algorithms. In Section 1.3.3, we discussed the application of Kirchhoff's first law to the problem of counting the number of times each step of an algorithm is performed; we found that Kirchhoff's law does not completely determine the number of times each step is executed, but it reduces the number of unknowns that must be specially interpreted. The theory of trees tells us how many independent unknowns will remain, and it gives us a systematic way to find them.

It is easier to understand the method that follows if an example is studied, so we will work an example as the theory is being developed. Figure 31 shows an abstracted flow chart for Program 1.3.3A, which was subjected to a "Kirchhoff's law" analysis in Section 1.3.3. Each box in Fig. 31 represents part of the computation, and the letter or number inside the box denotes the number of times that computation will be performed during one run of the program, using

<!-- [Vol. 1 | Book Page 365 | PDF Page 381] -->

![Fig. 31. Abstracted flow chart of Program 1.3.3A.](../../assets/vol1/fig_02_31_abstracted_flow_chart.png)

the notation of Section 1.3.3. An arrow between boxes represents a possible jump in the program. The arrows have been labeled $e_1, e_2, \dots, e_{27}$. Our goal is to find all relations between the quantities $A$, $B$, $C$, $D$, $E$, $F$, $G$, $H$, $J$, $K$, $L$, $P$, $Q$, $R$, and $S$ that are implied by Kirchhoff's law, and at the same time we hope to gain some insight into the general problem. (*Note:* Some simplifications have already been made in Fig. 31; for example, the box between $C$ and $E$ has been labeled "$1$", and this in fact is a consequence of Kirchhoff's law.)

Let $E_j$ denote the number of times branch $e_j$ is taken during the execution of the program being studied; Kirchhoff's law is

$$\text{sum of $E$'s into box} = \text{value in box} = \text{sum of $E$'s leaving box}; \tag{1}$$

for example, in the case of the box marked $K$ we have

$$E_{19} + E_{20} = K = E_{18} + E_{21}. \tag{2}$$

*In the discussion that follows, we will regard $E_1, E_2, \dots, E_{27}$ as the unknowns, instead of $A, B, \dots, S$.*

The flow chart in Fig. 31 may be abstracted further so that it becomes a graph $G$ as in Fig. 32. The boxes have shrunk to vertices, and the arrows $e_1, e_2, \dots$ now represent edges of the graph. (A graph, strictly speaking, has no implied direction in its edges, and the direction of the arrows should be ignored when we refer to graph-theoretical properties of $G$. Our application to Kirchhoff's law, however, makes use of the arrows, as we will see shortly.) For convenience an extra edge $e_0$ has been drawn from the Stop vertex to the Start vertex, so that Kirchhoff's law applies uniformly to all parts of the graph. Figure 32 also includes some other minor changes from Fig. 31: An extra vertex and edge have been added to divide $e_{13}$ into two parts $e'_{13}$ and $e''_{13}$, so that the basic definition of a graph (no two edges join the same two vertices) is valid; $e_{19}$ has also been split up in this way. A similar modification would have been made if we had any vertex with an arrow leading back to itself.

Some of the edges in Fig. 32 have been drawn much heavier than the others. These edges form a *free subtree* of the graph, connecting all the vertices. It is always possible to find a free subtree of the graphs arising from flow charts, because the graphs must be connected and, by part (b) of Theorem A, if $G$ is connected and not a free tree, we can delete some edge and still have the resulting

<!-- [Vol. 1 | Book Page 366 | PDF Page 382] -->

![Fig. 32. Graph corresponding to Fig. 31, including a free subtree.](../../assets/vol1/fig_02_32_graph_with_free_subtree.png)

graph connected; this process can be iterated until we reach a subtree. Another algorithm for finding a free subtree appears in exercise 6. We can in fact always discard the edge $e_0$ (which went from the Stop to the Start vertex) first; thus we may assume that $e_0$ does not appear in the subtree chosen.

Let $G'$ be a free subtree of the graph $G$ found in this way, and consider any edge $V \text{---} V'$ of $G$ that is *not* in $G'$. We may now note an important consequence of Theorem A: $G'$ plus this new edge $V \text{---} V'$ contains a cycle; and in fact there is *exactly one* cycle, having the form $(V, V', \dots, V)$, since there is a unique simple path from $V'$ to $V$ in $G'$. For example, if $G'$ is the free subtree shown in Fig. 32, and if we add the edge $e_2$, we obtain a cycle that goes along $e_2$ and then (in the direction opposite to the arrows) along $e_4$ and $e_3$. This cycle may be written algebraically as "$e_2 - e_4 - e_3$", using plus signs and minus signs to indicate whether the cycle goes in the direction of the arrows or not.

If we carry out this process for each edge not in the free subtree, we obtain the so-called *fundamental cycles*, which in the case of Fig. 32 are

$$\begin{aligned}
C_0\text{:} &\ \ e_0 + e_1 + e_3 + e_4 + e_6 + e_7 + e_9 + e_{10} + e_{11} + e_{12} + e_{14}, \\
C_2\text{:} &\ \ e_2 - e_4 - e_3, \\
C_5\text{:} &\ \ e_5 - e_7 - e_6, \\
C_8\text{:} &\ \ e_8 + e_3 + e_4 + e_6 + e_7, \\
C''_{13}\text{:} &\ \ e''_{13} + e_{12} + e'_{13}, \\
C_{17}\text{:} &\ \ e_{17} + e_{22} + e_{24} + e_{27} + e_{11} + e_{15} + e_{16}, \\
C''_{19}\text{:} &\ \ e''_{19} + e_{18} + e'_{19}, \\
C_{20}\text{:} &\ \ e_{20} + e_{18} + e_{22} + e_{23}, \\
C_{21}\text{:} &\ \ e_{21} - e_{16} - e_{15} - e_{11} - e_{27} - e_{24} - e_{22} - e_{18}, \\
C_{25}\text{:} &\ \ e_{25} + e_{26} - e_{27}.
\end{aligned} \tag{3}$$

<!-- [Vol. 1 | Book Page 367 | PDF Page 383] -->

Obviously an edge $e_j$ that is not in the free subtree will appear in only one of the fundamental cycles, namely $C_j$.

We are now approaching the climax of this construction. Each fundamental cycle represents a solution to Kirchhoff's equations; for example, the solution corresponding to $C_2$ is to let $E_2 = +1$, $E_4 = -1$, $E_3 = -1$, and all other $E\text{'s} = 0$. It is clear that flow around a cycle in a graph always satisfies the condition $(1)$ of Kirchhoff's law. Moreover, Kirchhoff's equations are "homogeneous," so the sum or difference of solutions to $(1)$ yields another solution. Therefore we may conclude that the values of $E_0, E_2, E_5, \dots, E_{25}$ are *independent* in the following sense:

> *If $x_0, x_2, \dots, x_{25}$ are any real numbers $($one $x_j$ for each $e_j$ not in the free subtree $G')$, there is a solution to Kirchhoff's equations $(1)$ such that $E_0 = x_0$, $E_2 = x_2$, $\dots$, $E_{25} = x_{25}$.* $(4)$

Such a solution is found by going $x_0$ times around the cycle $C_0$, $x_2$ times around cycle $C_2$, etc. Furthermore, we find that the values of the remaining variables $E_1, E_3, E_4, \dots$ are completely *dependent* on the values $E_0, E_2, \dots, E_{25}$:

> *The solution mentioned in statement $(4)$ is unique.* $(5)$

For if there are two solutions to Kirchhoff's equations such that $E_0 = x_0, \dots, E_{25} = x_{25}$, we can subtract one from the other and we thereby obtain a solution in which $E_0 = E_2 = E_5 = \cdots = E_{25} = 0$. But now *all* $E_j$ must be zero, for it is easy to see that a nonzero solution to Kirchhoff's equations is impossible when the graph is a free tree (see exercise 4). Therefore the two assumed solutions must be identical. We have now proved that all solutions of Kirchhoff's equations may be obtained as sums of multiples of the fundamental cycles.

When these remarks are applied to the graph in Fig. 32, we obtain the following general solution of Kirchhoff's equations in terms of the independent variables $E_0, E_2, \dots, E_{25}$:

$$\begin{aligned}
E_1 &= E_0, & E_{14} &= E_0, \\
E_3 &= E_0 - E_2 + E_8, & E_{15} &= E_{17} - E_{21}, \\
E_4 &= E_0 - E_2 + E_8, & E_{16} &= E_{17} - E_{21}, \\
E_6 &= E_0 - E_5 + E_8, & E_{18} &= E''_{19} + E_{20} - E_{21}, \\
E_7 &= E_0 - E_5 + E_8, & E'_{19} &= E''_{19}, \\
E_9 &= E_0, & E_{22} &= E_{17} + E_{20} - E_{21}, \\
E_{10} &= E_0, & E_{23} &= E_{20}, \\
E_{11} &= E_0 + E_{17} - E_{21}, \qquad & E_{24} &= E_{17} - E_{21}, \\
E_{12} &= E_0 + E''_{13}, & E_{26} &= E_{25}, \\
E'_{13} &= E''_{13}, & E_{27} &= E_{17} - E_{21} - E_{25}.
\end{aligned} \tag{6}$$

To obtain these equations, we merely list, for each edge $e_j$ in the subtree, all $E_k$ for which $E_j$ appears in cycle $C_k$, with the appropriate sign. [Thus, the matrix of coefficients in $(6)$ is just the transpose of the matrix of coefficients in $(3)$.]

<!-- [Vol. 1 | Book Page 368 | PDF Page 384] -->

Strictly speaking, $C_0$ should not be called a fundamental cycle, since it involves the special edge $e_0$. We may call $C_0$ minus the edge $e_0$ a *fundamental path from Start to Stop*. Our boundary condition, that the Start and Stop boxes in the flow chart are performed exactly once, is equivalent to the relation

$$E_0 = 1. \tag{7}$$

The preceding discussion shows how to obtain all solutions to Kirchhoff's law; the same method may be applied (as Kirchhoff himself applied it) to electrical circuits instead of program flow charts. It is natural to ask at this point whether Kirchhoff's law is the strongest possible set of equations that can be given for the case of program flow charts, or whether more can be said: Any execution of a computer program that goes from Start to Stop gives us a set of values $E_1, E_2, \dots, E_{27}$ for the number of times each edge is traversed, and these values obey Kirchhoff's law; but are there solutions to Kirchhoff's equations that do not correspond to any computer program execution? (In this question, we do not assume that we know anything about the given computer program, except its flow chart.) If there are solutions that meet Kirchhoff's conditions but do not correspond to actual program execution, we can give stronger conditions than Kirchhoff's law. For the case of electrical circuits Kirchhoff himself gave a second law [*Ann. Physik und Chemie* **64** (1845), 497–514]: The sum of the voltage drops around a fundamental cycle must be zero. This second law does not apply to our problem.

There is indeed an obvious further condition that the $E$'s must satisfy, if they are to correspond to some actual path in the flow chart from Start to Stop; they must be integers, and in fact they must be *nonnegative integers*. This is not a trivial condition, since we cannot simply assign any arbitrary nonnegative integer values to the independent variables $E_2, E_5, \dots, E_{25}$; for example, if we take $E_2 = 2$ and $E_8 = 0$, we find from $(6)$ and $(7)$ that $E_3 = -1$. (Thus, no execution of the flow chart in Fig. 31 will take branch $e_2$ twice without taking branch $e_8$ at least once.) The condition that all the $E$'s be nonnegative integers is not enough either; for example, consider the solution in which $E''_{19} = 1$, $E_2 = E_5 = \cdots = E_{17} = E_{20} = E_{21} = E_{25} = 0$; there is no way to get to $e_{18}$ except via $e_{15}$. The following condition is a necessary and sufficient condition that answers the problem raised in the previous paragraph: Let $E_2, E_5, \dots, E_{25}$ be any given values, and determine $E_1, E_3, \dots, E_{27}$ according to $(6)$, $(7)$. Assume that all the $E$'s are nonnegative integers, and assume that the graph whose edges are those $e_j$ for which $E_j > 0$, and whose vertices are those that touch such $e_j$, is *connected*. Then there is a path from Start to Stop in which edge $e_j$ is traversed exactly $E_j$ times. This fact is proved in the next section (see exercise 2.3.4.2–24).

Let us now summarize the preceding discussion:

**Theorem K.** *If a flow chart $($such as Fig. $31)$ contains $n$ boxes $($including Start and Stop$)$ and $m$ arrows, it is possible to find $m - n + 1$ fundamental cycles and a fundamental path from Start to Stop, such that any path from Start to Stop is equivalent $($in terms of the number of times each edge is traversed$)$*

<!-- [Vol. 1 | Book Page 369 | PDF Page 385] -->

*to one traversal of the fundamental path plus a uniquely determined number of traversals of each of the fundamental cycles.* (The fundamental path and fundamental cycles may include some edges that are to be traversed in a direction *opposite* that shown by the arrow on the edge; we conventionally say that such edges are being traversed $-1$ times.)

*Conversely, for any traversal of the fundamental path and the fundamental cycles in which the total number of times each edge is traversed is nonnegative, and in which the vertices and edges corresponding to a positive number of traversals form a connected graph, there is at least one equivalent path from Start to Stop.* $\blacksquare$

The fundamental cycles are found by picking a free subtree as in Fig. 32; if we choose a different subtree we get, in general, a different set of fundamental cycles. The fact that there are $m - n + 1$ fundamental cycles follows from Theorem A. The modifications we made to get from Fig. 31 to Fig. 32, after adding $e_0$, do not change the value of $m - n + 1$, although they may increase both $m$ and $n$; the construction could have been generalized so as to avoid these trivial modifications entirely (see exercise 9).

Theorem K is encouraging because it says that Kirchhoff's law (which consists of $n$ equations in the $m$ unknowns $E_1, E_2, \dots, E_m$) has just one "redundancy": These $n$ equations allow us to eliminate $n - 1$ unknowns. However, the unknown variables throughout this discussion have been the number of times the *edges* have been traversed, not the number of times each *box* of the flow chart has been entered. Exercise 8 shows how to construct another graph whose edges correspond to the boxes of the flow chart, so that the theory above can be used to deduce the true number of redundancies between the variables of interest.

Applications of Theorem K to software for measuring the performance of programs in high-level languages are discussed by Thomas Ball and James R. Larus in *ACM Trans. Prog. Languages and Systems* **16** (1994), 1319–1360.

---

### EXERCISES

**1.** $[14]$ List all cycles from $B$ to $B$ that are present in the graph of Fig. 29.

**2.** $[M20]$ Prove that if $V$ and $V'$ are vertices of a graph and if there is a path from $V$ to $V'$, then there is a simple path from $V$ to $V'$.

**3.** $[15]$ What path from Start to Stop is equivalent (in the sense of Theorem K) to one traversal of the fundamental path plus one traversal of cycle $C_2$ in Fig. 32?

**► 4.** $[M20]$ Let $G'$ be a finite free tree in which arrows have been drawn on its edges $e_1, \dots, e_{n-1}$; let $E_1, \dots, E_{n-1}$ be numbers satisfying Kirchhoff's law $(1)$ in $G'$. Show that $E_1 = \cdots = E_{n-1} = 0$.

**5.** $[20]$ Using Eqs. $(6)$, express the quantities $A, B, \dots, S$ that appear inside the boxes of Fig. 31 in terms of the independent variables $E_2, E_5, \dots, E_{25}$.

**► 6.** $[M27]$ Suppose a graph has $n$ vertices $V_1, \dots, V_n$ and $m$ edges $e_1, \dots, e_m$. Each edge $e$ is represented by a pair of integers $(a, b)$ if it joins $V_a$ to $V_b$. Design an algorithm that takes the input pairs $(a_1, b_1), \dots, (a_m, b_m)$ and prints out a subset of edges that forms a free tree; the algorithm reports failure if this is impossible. Strive for an efficient algorithm.

<!-- [Vol. 1 | Book Page 370 | PDF Page 386] -->

**7.** $[22]$ Carry out the construction in the text for the flow chart

![Flow chart for exercise 7.](../../assets/vol1/fig_02_3_4_1_ex7.png)

using the free subtree consisting of edges $e_1$, $e_2$, $e_3$, $e_4$, $e_9$. What are the fundamental cycles? Express $E_1$, $E_2$, $E_3$, $E_4$, $E_9$ in terms of $E_5$, $E_6$, $E_7$, and $E_8$.

**► 8.** $[M25]$ When applying Kirchhoff's first law to program flow charts, we usually are interested only in the *vertex flows* (the number of times each box of the flow chart is performed), not the edge flows analyzed in the text. For example, in the graph of exercise 7, the vertex flows are $A = E_2 + E_4$, $B = E_5$, $C = E_3 + E_7 + E_8$, $D = E_6 + E_9$.

If we group some vertices together, treating them as one "supervertex," we can combine edge flows that correspond to the same vertex flow. For example, edges $e_2$ and $e_4$ can be combined in the flow chart above if we also put $B$ with $D$:

![Intermediate reduced flow chart for exercise 8.](../../assets/vol1/fig_02_3_4_1_ex8a.png)

(Here $e_0$ has also been added from Stop to Start, as in the text.) Continuing this procedure, we can combine $e_3 + e_7$, then $(e_3 + e_7) + e_8$, then $e_6 + e_9$, until we obtain the *reduced flow chart* having edges $s = e_1$, $a = e_2 + e_4$, $b = e_5$, $c = e_3 + e_7 + e_8$, $d = e_6 + e_9$, $t = e_0$, precisely one edge for each vertex in the original flow chart:

![Final reduced flow chart for exercise 8.](../../assets/vol1/fig_02_3_4_1_ex8b.png)

By construction, Kirchhoff's law holds in this reduced flow chart. The new edge flows are the vertex flows of the original; hence the analysis in the text, applied to the reduced flow chart, shows how the original vertex flows depend on each other.

Prove that this reduction process can be reversed, in the sense that any set of flows $\{a, b, \dots\}$ satisfying Kirchhoff's law in the reduced flow chart can be "split up" into a set of edge flows $\{e_0, e_1, \dots\}$ in the original flow chart. These flows $e_j$ satisfy Kirchhoff's law and combine to yield the given flows $\{a, b, \dots\}$; some of them might, however, be negative. (Although the reduction procedure has been illustrated here for only one particular flow chart, your proof should be valid in general.)

**9.** $[M22]$ Edges $e_{13}$ and $e_{19}$ were split into two parts in Fig. 32, since a graph is not supposed to have two edges joining the same two vertices. However, if we look at the final result of the construction, this splitting into two parts seems quite artificial since $E'_{13} = E''_{13}$ and $E'_{19} = E''_{19}$ are two of the relations found in $(6)$, while $E''_{13}$ and $E''_{19}$ are two of the independent variables. Explain how the construction could be generalized so that an artificial splitting of edges may be avoided.

<!-- [Vol. 1 | Book Page 371 | PDF Page 387] -->

**10.** $[16]$ An electrical engineer, designing the circuitry for a computer, has $n$ terminals $T_1, T_2, \dots, T_n$ that should be at essentially the same voltage at all times. To achieve this, the engineer can solder wires between any pairs of terminals; the idea is to make enough wire connections to that there is a path through the wires from any terminal to any other. Show that the minimum number of wires needed to connect all the terminals is $n - 1$, and $n - 1$ wires achieve the desired connection if and only if they form a free tree (with terminals and wires standing for vertices and edges).

**11.** $[M27]$ (R. C. Prim, *Bell System Tech. J.* **36** (1957), 1389–1401.) Consider the wire connection problem of exercise 10 with the additional proviso that a cost $c(i, j)$ is given for each $i < j$, denoting the expense of wiring terminal $T_i$ to terminal $T_j$. Show that the following algorithm gives a connection tree of minimum cost: "If $n = 1$, do nothing. Otherwise, renumber terminals $\{1, \dots, n - 1\}$ and the associated costs so that $c(n - 1, n) = \min_{1 \le i < n} c(i, n)$; connect terminal $T_{n-1}$ to $T_n$; then change $c(j, n - 1)$ to $\min\bigl(c(j, n - 1), c(j, n)\bigr)$ for $1 \le j < n - 1$, and repeat the algorithm for $n - 1$ terminals $T_1, \dots, T_{n-1}$ using these new costs. (The algorithm is to be repeated with the understanding that whenever a connection is subsequently requested between the terminals now called $T_j$ and $T_{n-1}$, the connection is actually made between terminals now called $T_j$ and $T_n$ if it is cheaper; thus $T_{n-1}$ and $T_n$ are being regarded as though they were one terminal in the remainder of the algorithm.)" This algorithm may also be stated as follows: "Choose a particular terminal to start with; then repeatedly make the cheapest possible connection from an unchosen terminal to a chosen one, until all have been chosen."

![Fig. 33. Free tree of minimum cost. (See exercise 11.)](../../assets/vol1/fig_02_33_free_tree_min_cost.png)

For example, consider Fig. 33(a), which shows nine terminals on a grid; let the cost of connecting two terminals be the wire length, namely the distance between them. (The reader may wish to try to find a minimal cost tree by hand, using intuition instead of the suggested algorithm.) The algorithm would first connect $T_8$ to $T_9$, then $T_6$ to $T_8$, $T_5$ to $T_6$, $T_2$ to $T_6$, $T_1$ to $T_2$, $T_3$ to $T_1$, $T_7$ to $T_3$, and finally $T_4$ to either $T_2$ or $T_6$. A minimum cost tree (wire length $7 + 2\sqrt{2} + 2\sqrt{5}$) is shown in Fig. 33(b).

**► 12.** $[29]$ The algorithm of exercise 11 is not stated in a fashion suitable for direct computer implementation. Reformulate that algorithm, specifying in more detail the operations that are to be done, in such a way that a computer program can carry out the process with reasonable efficiency.

**13.** $[M24]$ Consider a graph with $n$ vertices and $m$ edges, in the notation of exercise 6. Show that it is possible to write any permutation of the integers $\{1, 2, \dots, n\}$ as a product of transpositions $(a_{k_1} b_{k_1})(a_{k_2} b_{k_2})\dots(a_{k_t} b_{k_t})$ if and only if the graph is connected. (Hence there are sets of $n - 1$ transpositions that generate all permutations on $n$ elements, but no set of $n - 2$ will do so.)

<!-- [Vol. 1 | Book Page 372 | PDF Page 388] -->

### 2.3.4.2. Oriented trees

In the previous section, we saw that an abstracted flow chart may be regarded as a graph, if we ignore the direction of the arrows on its edges; the graph-theoretic ideas of cycle, free subtree, etc., were shown to be relevant in the study of flow charts. There is a good deal more that can be said when the direction of each edge is given more significance, and in this case we have what is called a "directed graph" or "digraph."

Let us define a *directed graph* formally as a set of vertices and a set of *arcs*, each arc leading from a vertex $V$ to a vertex $V'$. If $e$ is an arc from $V$ to $V'$ we say $V$ is the *initial* vertex of $e$, and $V'$ is the *final* vertex, and we write $V = \operatorname{init}(e)$, $V' = \operatorname{fin}(e)$. The case that $\operatorname{init}(e) = \operatorname{fin}(e)$ is not excluded (although it was excluded from the definition of edge in an ordinary graph), and several different arcs may have the same initial and final vertices. The *out-degree* of a vertex $V$ is the number of arcs leading out from it, namely the number of arcs $e$ such that $\operatorname{init}(e) = V$; similarly, the *in-degree* of $V$ is defined to be the number of arcs with $\operatorname{fin}(e) = V$.

The concepts of paths and cycles are defined for directed graphs in a manner similar to the corresponding definitions for ordinary graphs, but some important new technicalities must be considered. If $e_1, e_2, \dots, e_n$ are arcs (with $n \ge 1$), we say that $(e_1, e_2, \dots, e_n)$ is an *oriented path* of length $n$ from $V$ to $V'$ if $V = \operatorname{init}(e_1)$, $V' = \operatorname{fin}(e_n)$, and $\operatorname{fin}(e_k) = \operatorname{init}(e_{k+1})$ for $1 \le k < n$. An oriented path $(e_1, e_2, \dots, e_n)$ is called *simple* if $\operatorname{init}(e_1), \dots, \operatorname{init}(e_n)$ are distinct and $\operatorname{fin}(e_1), \dots, \operatorname{fin}(e_n)$ are distinct. An *oriented cycle* is a simple oriented path from a vertex to itself. (An oriented cycle can have length $1$ or $2$, but such short cycles were excluded from our definition of "cycle" in the previous section. Can the reader see why this makes sense?)

As examples of these straightforward definitions, we may refer to Fig. 31 in the previous section. The box labeled "$J$" is a vertex with in-degree $2$ (because of the arcs $e_{16}$, $e_{21}$) and out-degree $1$. The sequence $(e_{17}, e_{19}, e_{18}, e_{22})$ is an oriented path of length $4$ from $J$ to $P$; this path is not simple since, for example, $\operatorname{init}(e_{19}) = L = \operatorname{init}(e_{22})$. The diagram contains no oriented cycles of length $1$, but $(e_{18}, e_{19})$ is an oriented cycle of length $2$.

A directed graph is said to be *strongly connected* if there is an oriented path from $V$ to $V'$ for any two vertices $V \ne V'$. It is said to be *rooted* if there is at least one *root*, that is, at least one vertex $R$ such that there is an oriented path from $V$ to $R$ for all $V \ne R$. "Strongly connected" always implies "rooted," but the converse does not hold. A flow chart such as Fig. 31 in the previous section is an example of a rooted digraph, with $R$ the Stop vertex; with the additional arc from Stop to Start (Fig. 32) it becomes strongly connected.

Every directed graph $G$ corresponds in an obvious manner to an ordinary graph $G_0$, if we ignore orientations and discard duplicate edges or loops. Formally speaking, $G_0$ has an edge from $V$ to $V'$ if and only if $V \ne V'$ and $G$ has an arc from $V$ to $V'$ or from $V'$ to $V$. We can speak of (unoriented) *paths* and *cycles* in $G$ with the understanding that these are paths and cycles of $G_0$; we can say that $G$ is *connected*—this is a much weaker property than "strongly connected," even weaker than "rooted"—if the corresponding graph $G_0$ is connected.

<!-- [Vol. 1 | Book Page 373 | PDF Page 389] -->

An *oriented tree* (see Fig. 34), sometimes called a "rooted tree" by other authors, is a directed graph with a specified vertex $R$ such that:
- a) Each vertex $V \ne R$ is the initial vertex of exactly one arc, denoted by $e[V]$.
- b) $R$ is the initial vertex of no arc;
- c) $R$ is a root in the sense defined above (that is, for each vertex $V \ne R$ there is an oriented path from $V$ to $R$).

![Fig. 34. An oriented tree.](../../assets/vol1/fig_02_34_an_oriented_tree.png)

It follows immediately that for each vertex $V \ne R$ there is a *unique* oriented path from $V$ to $R$; and hence there are no oriented cycles.

Our previous definition of "oriented tree" (at the beginning of Section 2.3) is easily seen to be compatible with the new definition just given, when there are finitely many vertices. The vertices correspond to nodes, and the arc $e[V]$ is the link from $V$ to $\text{PARENT}[V]$.

The (undirected) graph corresponding to an oriented tree is connected, because of property (c). Furthermore, if $(V_0, V_1, \dots, V_n)$ is an undirected cycle with $n \ge 3$, and if the edge between $V_0$ and $V_1$ is $e[V_1]$, then the edge between $V_1$ and $V_2$ must be $e[V_2]$, and similarly the edge between $V_{k-1}$ and $V_k$ must be $e[V_k]$ for $1 \le k \le n$, contradicting the absence of oriented cycles. If the edge between $V_0$ and $V_1$ is not $e[V_1]$, it must be $e[V_0]$, and the same argument applies to the cycle

$$(V_1, V_0, V_{n-1}, \dots, V_1).$$

Therefore there are no cycles; *an oriented tree is a free tree when the direction of the arcs is neglected.*

Conversely, it is important to note that we can reverse the process just described. If we start with any nonempty free tree, such as that in Fig. 30, we can choose *any* vertex as the root $R$, and assign directions to the edges. The intuitive idea is to "pick up" the graph at vertex $R$ and shake it; then assign upward-pointing arrows. More formally, the rule is this:

> Change the edge $V \text{ --- } V'$ to an arc from $V$ to $V'$ if and only if the simple path from $V$ to $R$ leads through $V'$, that is, if it has the form $(V_0, V_1, \dots, V_n)$, where $n > 0$, $V_0 = V$, $V_1 = V'$, $V_n = R$.

To verify that such a construction is valid, we need to prove that each edge $V \text{ --- } V'$ is assigned the direction $V \leftarrow V'$ or the direction $V \rightarrow V'$; and this is easy to prove, for if $(V, V_1, \dots, R)$ and $(V', V'_1, \dots, R)$ are simple paths, there is a cycle unless $V = V'_1$ or $V_1 = V'$. This construction demonstrates that the directions of the arcs in an oriented tree are completely determined if we know which vertex is the root, so they need not be shown in diagrams when the root is explicitly indicated.

<!-- [Vol. 1 | Book Page 374 | PDF Page 390] -->

![Fig. 35. Three tree structures.](../../assets/vol1/fig_02_35_three_tree_structures.png)

We now see the relation between three types of trees: the (ordered) tree, which is of principal importance in computer programs, as defined at the beginning of Section 2.3; the oriented tree (or unordered tree); and the free tree. Both of the latter two types arise in the study of computer algorithms, but not as often as the first type. *The essential distinction between these types of tree structure is merely the amount of information that is taken to be relevant.* For example, Fig. 35 shows three trees that are distinct if they are considered as ordered trees (with root at the top). As oriented trees, the first and second are identical, since the left-to-right order of subtrees is immaterial; as free trees, all three graphs in Fig. 35 are identical, since the root is immaterial.

An *Eulerian circuit* in a directed graph is an oriented path $(e_1, e_2, \dots, e_m)$ such that *every* arc in the directed graph occurs exactly once, and $\operatorname{fin}(e_m) = \operatorname{init}(e_1)$. This is a "complete traversal" of the arcs of the digraph. (Eulerian circuits get their name from Leonhard Euler's famous discussion in 1736 of the impossibility of traversing each of the seven bridges in the city of Königsberg exactly once during a Sunday stroll. He treated the analogous problem for undirected graphs. Eulerian circuits should be distinguished from "Hamiltonian circuits," which are oriented cycles that encounter each *vertex* exactly once; see Chapter 7.)

A directed graph is said to be *balanced* (see Fig. 36) if every vertex $V$ has the same in-degree as its out-degree, that is, if there are just as many edges with $V$ as their initial vertex as there are with $V$ as their final vertex. This condition is closely related to Kirchhoff's law (see exercise 24). If a directed graph has an Eulerian circuit, it must obviously be connected and balanced—unless it has *isolated vertices*, which are vertices with in-degree and out-degree both equal to zero.

So far in this section we've looked at quite a few definitions (directed graph, arc, initial vertex, final vertex, out-degree, in-degree, oriented path, simple oriented path, oriented cycle, oriented tree, Eulerian circuit, isolated vertex, and the properties of being strongly connected, rooted, and balanced), but there has been a scarcity of important results connecting these concepts. Now we are ready for meatier material. The first basic result is a theorem due to I. J. Good [*J. London Math. Soc.* **21** (1947), 167–169], who showed that Eulerian circuits are always possible unless they are obviously impossible:

<!-- [Vol. 1 | Book Page 375 | PDF Page 391] -->

![Fig. 36. A balanced directed graph.](../../assets/vol1/fig_02_36_a_balanced_directed_graph.png)

**Theorem G.** *A finite, directed graph with no isolated vertices possesses an Eulerian circuit if and only if it is connected and balanced.*

*Proof.* Assume that $G$ is balanced, and let

$$P = (e_1, \dots, e_m)$$

be an oriented path of longest possible length that uses no arc twice. Then if $V = \operatorname{fin}(e_m)$, and if $k$ is the out-degree of $V$, all $k$ arcs $e$ with $\operatorname{init}(e) = V$ must already appear in $P$; otherwise we could add $e$ and get a longer path. But if $\operatorname{init}(e_j) = V$ and $j > 1$, then $\operatorname{fin}(e_{j-1}) = V$. Hence, since $G$ is balanced, we must have

$$\operatorname{init}(e_1) = V = \operatorname{fin}(e_m),$$

otherwise the in-degree of $V$ would be at least $k + 1$.

Now by the cyclic permutation of $P$ it follows that any arc $e$ not in the path has neither initial nor final vertex in common with any arc in the path. So if $P$ is not an Eulerian circuit, $G$ is not connected. $\blacksquare$

There is an important connection between Eulerian circuits and oriented trees:

**Lemma E.** *Let $(e_1, \dots, e_m)$ be an Eulerian circuit of a directed graph $G$ having no isolated vertices. Let $R = \operatorname{fin}(e_m) = \operatorname{init}(e_1)$. For each vertex $V \ne R$ let $e[V]$ be the last exit from $V$ in the circuit; that is,*

$$e[V] = e_j \qquad \text{if } \operatorname{init}(e_j) = V \quad \text{and} \quad \operatorname{init}(e_k) \ne V \quad \text{for } j < k \le m. \tag{1}$$

*Then the vertices of $G$ with the arcs $e[V]$ form an oriented tree with root $R$.*

*Proof.* Properties (a) and (b) of the definition of oriented tree are evidently satisfied. By exercise 7 we need only show that there are no oriented cycles among the $e[V]$; but this is immediate, since if $\operatorname{fin}(e[V]) = V' = \operatorname{init}(e[V'])$, where $e[V] = e_j$ and $e[V'] = e_{j'}$, then $j < j'$. $\blacksquare$

This lemma can perhaps be better understood if we turn things around and consider the "first entrances" to each vertex; the first entrances form an unordered tree with all arcs pointing *away* from $R$. Lemma E has a surprising and important converse, proved by T. van Aardenne-Ehrenfest and N. G. de Bruijn [*Simon Stevin* **28** (1951), 203–217]:

<!-- [Vol. 1 | Book Page 376 | PDF Page 392] -->

**Theorem D.** *Let $G$ be a finite, balanced, directed graph, and let $G'$ be an oriented tree consisting of the vertices of $G$ plus some of the arcs of $G$. Let $R$ be the root of $G'$ and let $e[V]$ be the arc of $G'$ with initial vertex $V$. Let $e_1$ be any arc of $G$ with $\operatorname{init}(e_1) = R$. Then $P = (e_1, e_2, \dots, e_m)$ is an Eulerian circuit if it is an oriented path for which*
- *i) no arc is used more than once; that is, $e_j \ne e_k$ when $j \ne k$.*
- *ii) $e[V]$ is not used in $P$ unless it is the only choice consistent with rule (i); that is, if $e_j = e[V]$ and if $e$ is an arc with $\operatorname{init}(e) = V$, then $e = e_k$ for some $k \le j$.*
- *iii) $P$ terminates only when it cannot be continued by rule (i); that is, if $\operatorname{init}(e) = \operatorname{fin}(e_m)$, then $e = e_k$ for some $k$.*

*Proof.* By (iii) and the argument in the proof of Theorem G, we must have $\operatorname{fin}(e_m) = \operatorname{init}(e_1) = R$. Now if $e$ is an arc not appearing in $P$, let $V = \operatorname{fin}(e)$. Since $G$ is balanced, it follows that $V$ is the initial vertex of some arc not in $P$; and if $V \ne R$, condition (ii) tells us that $e[V]$ is not in $P$. Now use the same argument with $e = e[V]$, and we ultimately find that $R$ is the initial vertex of some arc not in the path, contradicting (iii). $\blacksquare$

The essence of Theorem D is that it shows us a simple way to construct an Eulerian circuit in a balanced directed graph, given any oriented subtree of the graph. (See the example in exercise 14.) In fact, Theorem D allows us to count the exact number of Eulerian circuits in a directed graph; this result and many other important consequences of the ideas developed in this section appear in the exercises that follow.

#### EXERCISES

**1.** $[M20]$ Prove that if $V$ and $V'$ are vertices of a directed graph and if there is an oriented path from $V$ to $V'$, then there is a simple oriented path from $V$ to $V'$.

**2.** $[15]$ Which of the ten "fundamental cycles" listed in $(3)$ of Section 2.3.4.1 are *oriented* cycles in the directed graph (Fig. 32) of that section?

**3.** $[16]$ Draw the diagram for a directed graph that is connected but not rooted.

**► 4.** $[M20]$ The concept of *topological sorting* can be defined for any finite directed graph $G$ as a linear arrangement of the vertices $V_1 V_2 \dots V_n$ such that $\operatorname{init}(e)$ precedes $\operatorname{fin}(e)$ in the ordering for all edges $e$ of $G$. (See Section 2.2.3, Figs. 6 and 7.) Not all finite directed graphs can be topologically sorted; which ones can be? (Use the terminology of this section to give the answer.)

**5.** $[M16]$ Let $G$ be a directed graph that contains an oriented path $(e_1, \dots, e_n)$ with $\operatorname{fin}(e_n) = \operatorname{init}(e_1)$. Give a proof that $G$ is not an oriented tree, using the terminology defined in this section.

**6.** $[M21]$ True or false: A directed graph that is rooted and contains no cycles and no oriented cycles is an oriented tree.

**► 7.** $[M22]$ True or false: A directed graph satisfying properties (a) and (b) of the definition of oriented tree, and having no oriented cycles, is an oriented tree.

<!-- [Vol. 1 | Book Page 377 | PDF Page 393] -->

**8.** $[HM40]$ Study the properties of *automorphism groups* of oriented trees, namely the groups consisting of all permutations $\pi$ of the vertices and arcs for which we have $\operatorname{init}(e\pi) = \operatorname{init}(e)\pi$, $\operatorname{fin}(e\pi) = \operatorname{fin}(e)\pi$.

**9.** $[18]$ By assigning directions to the edges, draw the oriented tree corresponding to the free tree in Fig. 30 on page 363, with $G$ as the root.

**10.** $[22]$ An oriented tree with vertices $V_1, \dots, V_n$ can be represented inside a computer by using a table $P[1], \dots, P[n]$ as follows: If $V_j$ is the root, $P[j] = 0$; otherwise $P[j] = k$, if the arc $e[V_j]$ goes from $V_j$ to $V_k$. (Thus $P[1], \dots, P[n]$ is the same as the "parent" table used in Algorithm 2.3.3E.)

The text shows how a free tree can be converted into an oriented tree by choosing any desired vertex to be the root. Consequently, it is possible to start with an oriented tree that has root $R$, then to convert this into a free tree by neglecting the orientation of the arcs, and finally to assign new orientations, obtaining an oriented tree with any specified vertex as the root. Design an algorithm that performs this transformation: Starting with a table $P[1], \dots, P[n]$, representing an oriented tree, and given an integer $j$, $1 \le j \le n$, design the algorithm to transform the $P$ table so that it represents the same free tree but with $V_j$ as the root.

**► 11.** $[28]$ Using the assumptions of exercise 2.3.4.1–6, but with $(a_k, b_k)$ representing an arc from $V_{a_k}$ to $V_{b_k}$, design an algorithm that not only prints out a free subtree as in that algorithm, but also prints out the fundamental cycles. [*Hint:* The algorithm given in the solution to exercise 2.3.4.1–6 can be combined with the algorithm in the preceding exercise.]

**12.** $[M10]$ In the correspondence between oriented trees as defined here and oriented trees as defined at the beginning of Section 2.3, is the *degree* of a tree node equal to the *in-degree* or the *out-degree* of the corresponding vertex?

**► 13.** $[M24]$ Prove that if $R$ is a root of a (possibly infinite) directed graph $G$, then $G$ contains an oriented subtree with the same vertices as $G$ and with root $R$. (As a consequence, it is always possible to choose the free subtree in flow charts like Fig. 32 of Section 2.3.4.1 so that it is actually an *oriented* subtree; this would be the case in that diagram if we had selected $e''_{13}$, $e''_{19}$, $e_{20}$, and $e_{17}$ instead of $e'_{13}$, $e'_{19}$, $e_{23}$, and $e_{15}$.)

**14.** $[21]$ Let $G$ be the balanced digraph shown in Fig. 36, and let $G'$ be the oriented subtree with vertices $V_0$, $V_1$, $V_2$ and arcs $e_{01}$, $e_{21}$. Find all paths $P$ that meet the conditions of Theorem D, starting with arc $e_{12}$.

**15.** $[M20]$ True or false: A directed graph that is connected and balanced is strongly connected.

**► 16.** $[M24]$ In a popular solitaire game called "clock," the $52$ cards of an ordinary deck of playing cards are dealt face down into $13$ piles of four each; $12$ piles are arranged in a circle like the $12$ hours of a clock and the thirteenth pile goes in the center. The solitaire game now proceeds by turning up the top card of the center pile, and then if its face value is $k$, by placing it next to the $k$th pile. (The numbers $1, 2, \dots, 13$ are equivalent to $\text{A}, 2, \dots, 10, \text{J}, \text{Q}, \text{K}$.) Play continues by turning up the top card of the $k$th pile and putting it next to *its* pile, etc., until we reach a point where we cannot continue since there are no more cards to turn up on the designated pile. (The player has no choice in the game, since the rules completely specify what to do.) The game is won if all cards are face up when play terminates. [*Reference:* E. D. Cheney, *Patience* (Boston: Lee & Shepard, 1870), 62–65; the game was called "Travellers' Patience" in

<!-- [Vol. 1 | Book Page 378 | PDF Page 394] -->

England, according to M. Whitmore Jones, *Games of Patience* (London: L. Upcott Gill, 1900), Chapter 7.]

Show that the game will be won if and only if the following directed graph is an oriented tree: The vertices are $V_1, V_2, \dots, V_{13}$; the arcs are $e_1, e_2, \dots, e_{12}$, where $e_j$ goes from $V_j$ to $V_k$ if $k$ is the *bottom* card in pile $j$ after the deal.

(In particular, if the bottom card of pile $j$ is a "$j$", for $j \ne 13$, it is easy to see that the game is certainly lost, since this card could never be turned up. The result proved in this exercise gives a much faster way to play the game!)

**17.** $[M32]$ What is the probability of winning the solitaire game of clock (described in exercise 16), assuming the deck is randomly shuffled? What is the probability that exactly $k$ cards are still face down when the game is over?

**18.** $[M30]$ Let $G$ be a graph with $n + 1$ vertices $V_0, V_1, \dots, V_n$ and $m$ edges $e_1, \dots, e_m$. Make $G$ into a directed graph by assigning an arbitrary orientation to each edge; then construct the $m \times (n + 1)$ matrix $A$ with

$$a_{ij} = \begin{cases} +1, & \text{if } \operatorname{init}(e_i) = V_j; \\ -1, & \text{if } \operatorname{fin}(e_i) = V_j; \\ 0, & \text{otherwise.} \end{cases}$$

Let $A_0$ be the $m \times n$ matrix $A$ with column $0$ deleted.
- **a)** If $m = n$, show that the determinant of $A_0$ is equal to $0$ if $G$ is not a free tree, and equal to $\pm 1$ if $G$ is a free tree.
- **b)** Show that for general $m$ the determinant of $A_0^T A_0$ is the number of free subtrees of $G$ (namely the number of ways to choose $n$ of the $m$ edges so that the resulting graph is a free tree). [*Hint:* Use (a) and the result of exercise 1.2.3–46.]

**19.** $[M31]$ (*The matrix tree theorem.*) Let $G$ be a directed graph with $n + 1$ vertices $V_0, V_1, \dots, V_n$. Let $A$ be the $(n + 1) \times (n + 1)$ matrix with

$$a_{ij} = \begin{cases} -k, & \text{if } i \ne j \text{ and there are } k \text{ arcs from } V_i \text{ to } V_j; \\ t, & \text{if } i = j \text{ and there are } t \text{ arcs from } V_j \text{ to other vertices.} \end{cases}$$

(It follows that $a_{i0} + a_{i1} + \dots + a_{in} = 0$ for $0 \le i \le n$.) Let $A_0$ be the same matrix with row $0$ and column $0$ deleted. For example, if $G$ is the directed graph of Fig. 36, we have

$$A = \begin{pmatrix} 2 & -2 & 0 \\ -1 & 3 & -2 \\ -1 & -1 & 2 \end{pmatrix}, \qquad A_0 = \begin{pmatrix} 3 & -2 \\ -1 & 2 \end{pmatrix}.$$

- **a)** Show that if $a_{00} = 0$ and $a_{jj} = 1$ for $1 \le j \le n$, and if $G$ contains no arcs from a vertex to itself, then $\det A_0 = [G \text{ is an oriented tree with root } V_0]$.
- **b)** Show that in general, $\det A_0$ is the number of oriented subtrees of $G$ rooted at $V_0$ (namely the number of ways to select $n$ of the arcs of $G$ so that the resulting directed graph is an oriented tree, with $V_0$ as the root). [*Hint:* Use induction on the number of arcs.]

**20.** $[M21]$ If $G$ is an undirected graph on $n + 1$ vertices $V_0, \dots, V_n$, let $B$ be the $n \times n$ matrix defined as follows for $1 \le i, j \le n$:

$$b_{ij} = \begin{cases} t, & \text{if } i = j \text{ and there are } t \text{ edges touching } V_j; \\ -1, & \text{if } i \ne j \text{ and } V_i \text{ is adjacent to } V_j; \\ 0, & \text{otherwise.} \end{cases}$$

<!-- [Vol. 1 | Book Page 379 | PDF Page 395] -->

For example, if $G$ is the graph of Fig. 29 on page 363, with $(V_0, V_1, V_2, V_3, V_4) = (A, B, C, D, E)$, we find that

$$B = \begin{pmatrix} 3 & 0 & -1 & -1 \\ 0 & 2 & -1 & 0 \\ -1 & -1 & 3 & -1 \\ -1 & 0 & -1 & 2 \end{pmatrix}.$$

Show that the number of free subtrees of $G$ is $\det B$. [*Hint:* Use exercise 18 or 19.]

**21.** $[HM38]$ (T. van Aardenne-Ehrenfest and N. G. de Bruijn.) Fig. 36 is an example of a directed graph that is not only balanced, it is *regular*, which means that every vertex has the same in-degree and out-degree as every other vertex. Let $G$ be a regular digraph with $n + 1$ vertices $V_0, V_1, \dots, V_n$, in which every vertex has in-degree and out-degree equal to $m$. (Hence there are $(n + 1)m$ arcs in all.) Let $G^*$ be the graph with $(n + 1)m$ vertices corresponding to the arcs of $G$; let a vertex of $G^*$ corresponding to an arc from $V_j$ to $V_k$ in $G$ be denoted by $V_{jk}$. An arc goes from $V_{jk}$ to $V_{j'k'}$ in $G^*$ if and only if $k = j'$. For example, if $G$ is the directed graph of Fig. 36, $G^*$ is shown in Fig. 37. An Eulerian circuit in $G$ is a Hamiltonian circuit in $G^*$ and conversely.

Prove that the number of oriented subtrees of $G^*$ is $m^{(n+1)(m-1)}$ times the number of oriented subtrees of $G$. [*Hint:* Use exercise 19.]

![Fig. 37. Arc digraph corresponding to Fig. 36. (See exercise 21.)](../../assets/vol1/fig_02_37_arc_digraph.png)

<!-- [Vol. 1 | Book Page 380 | PDF Page 396] -->

**► 22.** $[M26]$ Let $G$ be a balanced, directed graph with vertices $V_1, V_2, \dots, V_n$ and no isolated vertices. Let $\sigma_j$ be the out-degree of $V_j$. Show that the number of Eulerian circuits of $G$ is

$$(\sigma_1 + \sigma_2 + \dots + \sigma_n) \, T \prod_{j=1}^n (\sigma_j - 1)!,$$

where $T$ is the number of oriented subtrees of $G$ with root $V_1$. [*Note:* The factor $(\sigma_1 + \dots + \sigma_n)$, which is the number of arcs of $G$, may be omitted if the Eulerian circuit $(e_1, \dots, e_m)$ is regarded as equal to $(e_k, \dots, e_m, e_1, \dots, e_{k-1})$.]

**► 23.** $[M33]$ (N. G. de Bruijn.) For each sequence of nonnegative integers $x_1, \dots, x_k$ less than $m$, let $f(x_1, \dots, x_k)$ be a nonnegative integer less than $m$. Define an infinite sequence as follows: $X_1 = X_2 = \dots = X_k = 0$; $X_{n+k+1} = f(X_{n+k}, \dots, X_{n+1})$ when $n \ge 0$. For how many of the $m^{m^k}$ possible functions $f$ is this sequence periodic with a period of the maximum length $m^k$? [*Hint:* Construct a directed graph with vertices $(x_1, \dots, x_{k-1})$ for all $0 \le x_j < m$, and with arcs from $(x_1, x_2, \dots, x_{k-1})$ to $(x_2, \dots, x_{k-1}, x_k)$; apply exercises 21 and 22.]

**► 24.** $[M20]$ Let $G$ be a connected digraph with arcs $e_0, e_1, \dots, e_m$. Let $E_0, E_1, \dots, E_m$ be a set of positive integers that satisfy Kirchhoff's law for $G$; that is, for each vertex $V$,

$$\sum_{\operatorname{init}(e_j)=V} E_j = \sum_{\operatorname{fin}(e_j)=V} E_j.$$

Assume further that $E_0 = 1$. Prove that there is an oriented path in $G$ from $\operatorname{fin}(e_0)$ to $\operatorname{init}(e_0)$ such that edge $e_j$ appears exactly $E_j$ times, for $1 \le j \le m$, while edge $e_0$ does not appear. [*Hint:* Apply Theorem G to a suitable directed graph.]

**25.** $[26]$ Design a computer representation for directed graphs that generalizes the right-threaded binary tree representation of a tree. Use two link fields `ALINK`, `BLINK` and two one-bit fields `ATAG`, `BTAG`; and design the representation so that: (i) there is one node for each *arc* of the directed graph (*not* for each vertex); (ii) if the directed graph is an oriented tree with root $R$, and if we add an arc from $R$ to a new vertex $H$, then the representation of this directed graph is essentially the same as a right-threaded representation of this oriented tree (with some order imposed on the children in each family), in the sense that `ALINK`, `BLINK`, `BTAG` are respectively the same as `LLINK`, `RLINK`, `RTAG` in Section 2.3.2; and (iii) the representation is symmetric in the sense that interchanging `ALINK`, `ATAG`, with `BLINK`, `BTAG` is equivalent to changing the direction on all the arcs of the directed graph.

**► 26.** $[HM39]$ (*Analysis of a random algorithm.*) Let $G$ be a directed graph on the vertices $V_1, V_2, \dots, V_n$. Assume that $G$ represents the flow chart for an algorithm, where $V_1$ is the Start vertex and $V_n$ is the Stop vertex. (Therefore $V_n$ is a root of $G$.) Suppose each arc $e$ of $G$ has been assigned a probability $p(e)$, where the probabilities satisfy the conditions

$$0 < p(e) \le 1; \qquad \sum_{\operatorname{init}(e)=V_j} p(e) = 1 \quad \text{for } 1 \le j < n.$$

Consider a random path, which starts at $V_1$ and subsequently chooses branch $e$ of $G$ with probability $p(e)$, until $V_n$ is reached; the choice of branch taken at each step is to be independent of all previous choices.

<!-- [Vol. 1 | Book Page 381 | PDF Page 397] -->

For example, consider the graph of exercise 2.3.4.1–7, and assign the respective probabilities $1, \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, 1, \frac{3}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4}$ to arcs $e_1, e_2, \dots, e_9$. Then the path "$\text{Start} \text{–} A \text{–} B \text{–} C \text{–} A \text{–} D \text{–} B \text{–} C \text{–} \text{Stop}$" is chosen with probability $1 \cdot \frac{1}{2} \cdot 1 \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{3}{4} \cdot 1 \cdot \frac{1}{4} = \frac{3}{128}$.

Such random paths are called *Markov chains*, after the Russian mathematician Andrei A. Markov, who first made extensive studies of stochastic processes of this kind. The situation serves as a model for certain algorithms, although our requirement that each choice must be independent of the others is a very strong assumption. The purpose of this exercise is to analyze the computation time for algorithms of this kind.

The analysis is facilitated by considering the $n \times n$ matrix $A = (a_{ij})$, where $a_{ij} = \sum p(e)$ summed over all arcs $e$ that go from $V_i$ to $V_j$. If there is no such arc, $a_{ij} = 0$. The matrix $A$ for the example considered above is

$$\begin{pmatrix}
0 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & \frac{1}{2} & 0 & \frac{1}{2} & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
0 & \frac{1}{2} & 0 & 0 & \frac{1}{4} & \frac{1}{4} \\
0 & 0 & \frac{3}{4} & 0 & 0 & \frac{1}{4} \\
0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}.$$

It follows easily that $(A^k)_{ij}$ is the probability that a path starting at $V_i$ will be at $V_j$ after $k$ steps.

Prove the following facts, for an arbitrary directed graph $G$ of the stated type:
- **a)** The matrix $(I - A)$ is nonsingular. [*Hint:* Show that there is no nonzero vector $x$ with $x A^n = x$.]
- **b)** The average number of times that vertex $V_j$ appears in the path is

$$(I - A)^{-1}_{1j} = \operatorname{cofactor}_{j1}(I - A) / \det(I - A), \qquad \text{for } 1 \le j \le n.$$

  [Thus in the example considered we find that the vertices $A$, $B$, $C$, $D$ are traversed respectively $\frac{13}{6}$, $\frac{7}{3}$, $\frac{7}{3}$, $\frac{5}{3}$ times, on the average.]
- **c)** The probability that $V_j$ occurs in the path is

$$a_j = \operatorname{cofactor}_{j1}(I - A) / \operatorname{cofactor}_{jj}(I - A);$$

  furthermore, $a_n = 1$, so the path terminates in a finite number of steps with probability one.
- **d)** The probability that a random path starting at $V_j$ will never return to $V_j$ is $b_j = \det(I - A) / \operatorname{cofactor}_{jj}(I - A)$.
- **e)** The probability that $V_j$ occurs exactly $k$ times in the path is $a_j(1 - b_j)^{k-1}b_j$, for $k \ge 1$, $1 \le j \le n$.

**27.** $[M30]$ (*Steady states.*) Let $G$ be a directed graph on vertices $V_1, \dots, V_n$, whose arcs have been assigned probabilities $p(e)$ as in exercise 26. Instead of having Start and Stop vertices, however, assume that $G$ is strongly connected; thus each vertex $V_j$ is a root, and we assume that the probabilities $p(e)$ are positive and satisfy $\sum_{\operatorname{init}(e)=V_j} p(e) = 1$ for all $j$. A random process of the kind described in exercise 26 is said to have a "steady state" $(x_1, \dots, x_n)$ if

$$x_j = \sum_{\operatorname{fin}(e)=V_j} p(e) \, x_{\operatorname{init}(e)}, \qquad 1 \le j \le n.$$

<!-- [Vol. 1 | Book Page 382 | PDF Page 398] -->

Let $t_j$ be the sum, over all oriented subtrees $T_j$ of $G$ that are rooted at $V_j$, of the products $\prod_{e \in T_j} p(e)$. Prove that $(t_1, \dots, t_n)$ is a steady state of the random process.

**► 28.** $[M35]$ Consider the $(m + n) \times (m + n)$ determinant illustrated here for $m = 2$ and $n = 3$:

$$\det \begin{pmatrix}
a_{10} + a_{11} + a_{12} + a_{13} & 0 & a_{11} & a_{12} & a_{13} \\
0 & a_{20} + a_{21} + a_{22} + a_{23} & a_{21} & a_{22} & a_{23} \\
b_{11} & b_{12} & b_{10} + b_{11} + b_{12} & 0 & 0 \\
b_{21} & b_{22} & 0 & b_{20} + b_{21} + b_{22} & 0 \\
b_{31} & b_{32} & 0 & 0 & b_{30} + b_{31} + b_{32}
\end{pmatrix}.$$

Show that when this determinant is expanded as a polynomial in the $a$'s and $b$'s, each nonzero term has coefficient $+1$. How many terms appear in the expansion? Give a rule, related to oriented trees, that characterizes exactly which terms are present.

### \*2.3.4.3. The "infinity lemma"

Until now we have concentrated mainly on trees that have only finitely many vertices (nodes), but the definitions we have given for free trees and oriented trees apply to infinite graphs as well. Infinite *ordered* trees can be defined in several ways; we can, for example, extend the concept of "Dewey decimal notation" to infinite collections of numbers, as in exercise 2.3–14. Even in the study of computer algorithms there is occasionally a need to know the properties of infinite trees—for example, to prove by contradiction that a certain tree is *not* infinite. One of the most fundamental properties of infinite trees, first stated in its full generality by D. Kőnig, is the following:

**Theorem K.** (*The "infinity lemma."*) *Every infinite oriented tree in which every vertex has finite degree has an infinite path to the root, that is, an infinite sequence of vertices $V_0, V_1, V_2, \dots$ in which $V_0$ is the root and $\operatorname{fin}(e[V_{j+1}]) = V_j$ for all $j \ge 0$.*

*Proof.* We define the path by starting with $V_0$, the root of the oriented tree. Assume that $j \ge 0$ and that $V_j$ has been chosen having infinitely many descendants. The degree of $V_j$ is finite by hypothesis, so $V_j$ has finitely many children $U_1, \dots, U_n$. At least one of these children must possess infinitely many descendants, so we take $V_{j+1}$ to be such a child of $V_j$.

Now $V_0, V_1, V_2, \dots$ is an infinite path to the root. $\blacksquare$

Students of calculus may recognize that the argument used here is essentially like that used to prove the classical Bolzano–Weierstrass theorem, "A bounded infinite set of real numbers has an accumulation point." One way of stating Theorem K, as Kőnig observed, is this: "If the human race never dies out, somebody now living has a line of descendants that will never die out."

Most people think that Theorem K is completely obvious when they first encounter it, but after more thought and a consideration of further examples they realize that there is something profound about it. Although the degree of each node of the tree is finite, we have not assumed that the degrees are *bounded* (less than some number $N$ for all vertices), so there may be nodes with higher and higher degrees. It is at least conceivable that everyone's descendants will ultimately die out although there will be some families that go on a million

<!-- [Vol. 1 | Book Page 383 | PDF Page 399] -->

generations, others a billion, and so on. In fact, H. W. Watson once published a "proof" that under certain laws of biological probability carried out indefinitely, there will be infinitely many people born in the future but each family line will die out with probability one. His paper [*J. Anthropological Inst. Gt. Britain and Ireland* **4** (1874), 138–144] contains important and far-reaching theorems in spite of the minor slip that caused him to make this statement, and it is significant that he did not find his conclusions to be logically inconsistent.

The contrapositive of Theorem K is directly applicable to computer algorithms: *If we have an algorithm that periodically divides itself up into finitely many subalgorithms, and if each chain of subalgorithms ultimately terminates, then the algorithm itself terminates.*

Phrased yet another way, suppose we have a set $S$, finite or infinite, such that each element of $S$ is a sequence $(x_1, x_2, \dots, x_n)$ of positive integers of finite length $n \ge 0$. If we impose the conditions that
- i) if $(x_1, \dots, x_n)$ is in $S$, so is $(x_1, \dots, x_k)$ for $0 \le k \le n$;
- ii) if $(x_1, \dots, x_n)$ is in $S$, only finitely many $x_{n+1}$ exist for which $(x_1, \dots, x_n, x_{n+1})$ is also in $S$;
- iii) there is no infinite sequence $(x_1, x_2, \dots)$ all of whose initial subsequences $(x_1, x_2, \dots, x_n)$ lie in $S$;

then $S$ is essentially an oriented tree, specified essentially in a Dewey decimal notation, and Theorem K tells us that $S$ is *finite*.

One of the most convincing examples of the potency of Theorem K arises in connection with a family of interesting tiling problems introduced by Hao Wang. A *tetrad type* is a square divided into four parts, each part having a specified number in it, such as

![Tetrad type (1)](../../assets/vol1/fig_02_3_4_3_eq1.png)

The problem of *tiling the plane* is to take a finite set of tetrad types, with an infinite supply of tetrads of each type, and to show how to place one in each square of an infinite plane (without rotating or reflecting the tetrad types) in such a way that two tetrads are adjacent only if they have equal numbers where they touch. For example, we can tile the plane using the six tetrad types

![Six tetrad types (2)](../../assets/vol1/fig_02_3_4_3_eq2.png)

in essentially only one way, by repeating the rectangle

![Tiled rectangle (3)](../../assets/vol1/fig_02_3_4_3_eq3.png)

<!-- [Vol. 1 | Book Page 384 | PDF Page 400] -->

over and over. The reader may easily verify that there is no way to tile the plane with the three tetrad types

![Three tetrad types (4)](../../assets/vol1/fig_02_3_4_3_eq4.png)

Wang's observation [*Scientific American* **213**, 5 (November 1965), 98–106] is that *if it is possible to tile the upper right quadrant of the plane, it is possible to tile the whole plane.* This is certainly unexpected, since a method for tiling the upper right quadrant involves a "boundary" along the $x$ and $y$ axes, and it would seem to give no hint as to how to tile the upper left quadrant of the plane (since tetrad types may not be rotated or reflected). We cannot get rid of the boundary merely by shifting the upper-quadrant solution down and to the left, since it does not make sense to shift the solution by more than a finite amount. But Wang's proof runs as follows: The existence of an upper-right-quadrant solution implies that there is a way to tile a $2n \times 2n$ square, for all $n$. The set of all solutions to the problem of tiling squares with an even number of cells on each side forms an oriented tree, if the children of each $2n \times 2n$ solution $x$ are the possible $(2n + 2) \times (2n + 2)$ solutions that can be obtained by bordering $x$. The root of this oriented tree is the $0 \times 0$ solution; its children are the $2 \times 2$ solutions, etc. Each node has only finitely many children, since the problem of tiling the plane assumes that only finitely many tetrad types are given; hence by the infinity lemma there is an infinite path to the root. This means that there is a way to tile the whole plane (although we may be at a loss to find it)!

For later developments in tetrad tiling, see the beautiful book *Tilings and Patterns* by B. Grünbaum and G. C. Shephard (Freeman, 1987), Chapter 11.

#### EXERCISES

**1.** $[M10]$ The text refers to a set $S$ containing finite sequences of positive integers, and states that this set is "essentially an oriented tree." What is the root of this oriented tree, and what are the arcs?

**2.** $[20]$ Show that if rotation of tetrad types is allowed, it is always possible to tile the plane.

**► 3.** $[M23]$ If it is possible to tile the upper right quadrant of the plane when given an *infinite* set of tetrad types, is it always possible to tile the whole plane?

**4.** $[M25]$ (H. Wang.) The six tetrad types $(2)$ lead to a toroidal solution to the tiling problem, that is, a solution in which some rectangular pattern—namely $(3)$—is replicated throughout the entire plane.

Assume without proof that whenever it is possible to tile the plane with a finite set of tetrad types, there is a toroidal solution using those tetrad types. Use this assumption together with the infinity lemma to design an algorithm that, given the specifications of any finite set of tetrad types, determines in a finite number of steps whether or not there exists a way to tile the plane with these types.

**5.** $[M40]$ Show that using the following $92$ tetrad types it is possible to tile the plane, but that there is no toroidal solution in the sense of exercise 4.

<!-- [Vol. 1 | Book Page 385 | PDF Page 401] -->

To simplify the specification of the $92$ types, let us first introduce some notation. Define the following "basic codes":

$$\begin{aligned}
\alpha &= (1,\, 2,\, 1,\, 2) & \beta &= (3,\, 4,\, 2,\, 1) & \gamma &= (2,\, 1,\, 3,\, 4) & \delta &= (4,\, 3,\, 4,\, 3) \\
a &= (Q, D, P, R) & b &= (\phantom{Q}, \phantom{D}, L, P) & c &= (U, Q, T, S) & d &= (\phantom{Q}, \phantom{D}, S, T) \\
N &= (Y, \phantom{D}, X, \phantom{R}) & J &= (D, U, \phantom{L}, X) & K &= (\phantom{U}, Y, R, L) & B &= (\phantom{Q}, \phantom{D}, \phantom{S}, \phantom{T}) \\
R &= (\phantom{Y}, \phantom{D}, R, R) & L &= (\phantom{D}, \phantom{U}, L, L) & P &= (\phantom{U}, \phantom{Y}, P, P) & S &= (\phantom{Q}, \phantom{D}, S, S) \\
& & T &= (\phantom{D}, \phantom{U}, T, T) & X &= (\phantom{U}, \phantom{Y}, X, X) & & \\
Y &= (Y, Y, \phantom{R}, \phantom{R}) & U &= (U, U, \phantom{T}, \phantom{T}) & D &= (D, D, \phantom{X}, \phantom{X}) & Q &= (Q, Q, \phantom{S}, \phantom{S})
\end{aligned}$$

The tetrad types are now

$$\begin{aligned}
&\alpha\{a, b, c, d\} && [\text{4 types}] \\
&\beta\{Y\{B, U, Q\}\{P, T\},\, \{B, U, D, Q\}\{P, S, T\},\, K\{B, U, Q\}\} && [\text{21 types}] \\
&\gamma\{\{\{X, B\}\{L, P, S, T\}, R\}\{B, Q\},\, J\{L, P, S, T\}\} && [\text{22 types}] \\
&\delta\{X\{L, P, S, T\}\{B, Q\},\, Y\{B, U, Q\}\{P, T\},\, N\{a, b, c, d\}, && \\
&\qquad J\{L, P, S, T\},\, K\{B, U, Q\},\, \{R, L, P, S, T\}\{B, U, D, Q\}\} && [\text{45 types}]
\end{aligned}$$

These abbreviations mean that the basic codes are to be put together component by component and sorted into alphabetic order in each component; thus

$$\beta Y\{B, U, Q\}\{P, T\}$$

stands for six types $\beta Y B P$, $\beta Y U P$, $\beta Y Q P$, $\beta Y B T$, $\beta Y U T$, $\beta Y Q T$. The type $\beta Y Q T$ is

$$(3, 4, 2, 1)(Y, Y, \phantom{R}, \phantom{R})(Q, Q, \phantom{S}, \phantom{S})(\phantom{D}, \phantom{U}, T, T) = (3QY, 4QY, 2T, 1T)$$

after multiplying corresponding components and sorting into order. This is intended to correspond to the tetrad type shown on the right, where we use strings of symbols instead of numbers in the four quarters of the type. Two tetrad types can be placed next to each other only if they have the same string of symbols at the place they touch.

![Tetrad type \beta Y Q T](../../assets/vol1/fig_02_3_4_3_ex5.png)

A $\beta$-tetrad is one that has a $\beta$ in its specification as given above. To get started on the solution to this exercise, note that any $\beta$-tetrad must have an $\alpha$-tetrad to its left and to its right, and a $\delta$-tetrad above and below. An $\alpha a$-tetrad must have $\beta K B$ or $\beta K U$ or $\beta K Q$ to its right, and then must come an $\alpha b$-tetrad, etc.

(This construction is a simplified version of a similar one given by Robert Berger, who went on to prove that the general problem in exercise 4, without the invalid assumption, cannot be solved. See *Memoirs Amer. Math. Soc.* **66** (1966).)

**► 6.** $[M23]$ (Otto Schreier.) In a famous paper [*Nieuw Archief voor Wiskunde* (2) **15** (1927), 212–216], B. L. van der Waerden proved the following theorem:

> *If $k$ and $m$ are positive integers, and if we have $k$ sets $S_1, \dots, S_k$ of positive integers with every positive integer included in at least one of these sets, then at least one of the sets $S_j$ contains an arithmetic progression of length $m$.*

(The latter statement means there exist integers $a$ and $\delta > 0$ such that $a + \delta, a + 2\delta, \dots, a + m\delta$ are all in $S_j$.) If possible, use this result and the infinity lemma to prove the following stronger statement:

> *If $k$ and $m$ are positive integers, there is a number $N$ such that if we have $k$ sets $S_1, \dots, S_k$ of integers with every integer between $1$ and $N$ included in at least one of these sets, then at least one of the sets $S_j$ contains an arithmetic progression of length $m$.*

<!-- [Vol. 1 | Book Page 386 | PDF Page 402] -->

**► 7.** $[M30]$ If possible, use van der Waerden's theorem of exercise 6 and the infinity lemma to prove the following stronger statement:

> *If $k$ is a positive integer, and if we have $k$ sets $S_1, \dots, S_k$ of integers with every positive integer included in at least one of these sets, then at least one of the sets $S_j$ contains an infinitely long arithmetic progression.*

**► 8.** $[M39]$ (J. B. Kruskal.) If $T$ and $T'$ are (finite, ordered) trees, let the notation $T \subseteq T'$ signify that $T$ can be embedded in $T'$, as in exercise 2.3.2–22. Prove that if $T_1, T_2, T_3, \dots$ is any infinite sequence of trees, there exist integers $j < k$ such that $T_j \subseteq T_k$. (In other words, it is impossible to construct an infinite sequence of trees in which no tree contains any of the earlier trees of the sequence. This fact can be used to prove that certain algorithms must terminate.)

### \*2.3.4.4. Enumeration of trees

Some of the most instructive applications of the mathematical theory of trees to the analysis of algorithms are connected with formulas for counting how many different trees there are of various kinds. For example, if we want to know how many different oriented trees can be constructed having four indistinguishable vertices, we find that there are just $4$ possibilities:

![Four oriented trees with four indistinguishable vertices (1)](../../assets/vol1/fig_02_3_4_4_eq1.png)

For our first enumeration problem, let us determine the number $a_n$ of structurally different oriented trees with $n$ vertices. Obviously, $a_1 = 1$. If $n > 1$, the tree has a root and various subtrees; suppose there are $j_1$ subtrees with $1$ vertex, $j_2$ with $2$ vertices, etc. Then we may choose $j_k$ of the $a_k$ possible $k$-vertex trees in

$$\binom{a_k + j_k - 1}{j_k}$$

ways, since repetitions are allowed (exercise 1.2.6–60), and so we see that

$$a_n = \sum_{j_1 + 2j_2 + \dots = n - 1} \binom{a_1 + j_1 - 1}{j_1} \dots \binom{a_{n-1} + j_{n-1} - 1}{j_{n-1}}, \qquad \text{for } n > 1. \tag{2}$$

If we consider the generating function $A(z) = \sum_n a_n z^n$, with $a_0 = 0$, we find that the identity

$$\frac{1}{(1 - z^r)^a} = \sum_j \binom{a + j - 1}{j} z^{rj}$$

together with $(2)$ implies

$$A(z) = \frac{z}{(1 - z)^{a_1}(1 - z^2)^{a_2}(1 - z^3)^{a_3} \dots}. \tag{3}$$

This is not an especially nice form for $A(z)$, since it involves an infinite product and the coefficients $a_1, a_2, \dots$ appear on the right-hand side. A somewhat more aesthetic way to represent $A(z)$ is given in exercise 1; it leads to a reasonably

<!-- [Vol. 1 | Book Page 387 | PDF Page 403] -->

efficient formula for calculating the values $a_n$ (see exercise 2) and, in fact, it also can be used to deduce the asymptotic behavior of $a_n$ for large $n$ (see exercise 4). We find that

$$\begin{aligned}
A(z) = z + z^2 + 2z^3 + 4z^4 &+ 9z^5 + 20z^6 + 48z^7 + 115z^8 \\
&+ 286z^9 + 719z^{10} + 1842z^{11} + \dots.
\end{aligned} \tag{4}$$

Now that we have essentially found the number of oriented trees, it is quite interesting to determine the number of structurally different *free trees* with $n$ vertices. There are just two distinct free trees with four vertices, namely

![Two free trees with four vertices (5)](../../assets/vol1/fig_02_3_4_4_eq5.png)

because the first two and last two oriented trees of $(1)$ become identical when the orientation is dropped.

We have seen that it is possible to select any vertex $X$ of a free tree and to assign directions to the edges in a unique way so that it becomes an oriented tree with $X$ as root. Once this has been done, for a given vertex $X$, suppose there are $k$ subtrees of the root $X$, with $s_1, s_2, \dots, s_k$ vertices in these respective subtrees. Clearly, $k$ is the number of arcs touching $X$, and $s_1 + s_2 + \dots + s_k = n - 1$. In these circumstances we say that the *weight* of $X$ is $\max(s_1, s_2, \dots, s_k)$. Thus in the tree

![Free tree with ten vertices (6)](../../assets/vol1/fig_02_3_4_4_eq6.png)

the vertex $D$ has weight $3$ (each of the subtrees leading from $D$ has three of the nine remaining vertices), and vertex $E$ has weight $\max(7, 2) = 7$. A vertex with minimum weight is called a *centroid* of the free tree.

Let $X$ and $s_1, s_2, \dots, s_k$ be as above, and let $Y_1, Y_2, \dots, Y_k$ be the roots of the subtrees emanating from $X$. The weight of $Y_1$ must be at least $n - s_1 = 1 + s_2 + \dots + s_k$, since when $Y_1$ is the assumed root there are $n - s_1$ vertices in its subtree through $X$. If there is a centroid $Y$ in the $Y_1$ subtree, we have

$$\operatorname{weight}(X) = \max(s_1, s_2, \dots, s_k) \ge \operatorname{weight}(Y) \ge 1 + s_2 + \dots + s_k,$$

and this is possible only if $s_1 > s_2 + \dots + s_k$. A similar result may be derived if we replace $Y_1$ by $Y_j$ in this discussion. So *at most one of the subtrees at a vertex can contain a centroid.*

This is a strong condition, for it implies that *there are at most two centroids in a free tree, and if two centroids exist, they are adjacent.* (See exercise 9.)

Conversely, if $s_1 > s_2 + \dots + s_k$, there *is* a centroid in the $Y_1$ subtree, since

$$\operatorname{weight}(Y_1) \le \max(s_1 - 1,\, 1 + s_2 + \dots + s_k) \le s_1 = \operatorname{weight}(X),$$

<!-- [Vol. 1 | Book Page 388 | PDF Page 404] -->

and the weight of all nodes in the $Y_2, \dots, Y_k$ subtrees is at least $s_1 + 1$. We have proved that *the vertex $X$ is the only centroid of a free tree if and only if*

$$s_j \le s_1 + \dots + s_k - s_j, \qquad \text{for } 1 \le j \le k. \tag{7}$$

Therefore the number of free trees with $n$ vertices, having only one centroid, is the number of oriented trees with $n$ vertices minus the number of such oriented trees violating condition $(7)$; the latter consist essentially of an oriented tree with $s_j$ vertices and another oriented tree with $n - s_j \le s_j$ vertices. The number with one centroid therefore comes to

$$a_n - a_1 a_{n-1} - a_2 a_{n-2} - \dots - a_{\lfloor n/2 \rfloor} a_{\lceil n/2 \rceil}. \tag{8}$$

A free tree with two centroids has an even number of vertices, and the weight of each centroid is $n/2$ (see exercise 10). So if $n = 2m$, the number of bicentroidal free trees is the number of choices of $2$ things out of $a_m$ with repetition, namely

$$\binom{a_m + 1}{2}.$$

To get the total number of free trees, we therefore add $\frac{1}{2}a_{n/2}(a_{n/2} + 1)$ to $(8)$ when $n$ is even. The form of Eq. $(8)$ suggests a simple generating function, and indeed, we find without difficulty that *the generating function for the number of structurally different free trees is*

$$\begin{aligned}
F(z) &= A(z) - \frac{1}{2}A(z)^2 + \frac{1}{2}A(z^2) \\
&= z + z^2 + z^3 + 2z^4 + 3z^5 + 6z^6 + 11z^7 + 23z^8 \\
&\qquad\qquad\qquad\qquad\qquad\qquad\quad + 47z^9 + 106z^{10} + 235z^{11} + \dots.
\end{aligned} \tag{9}$$

This simple relation between $F(z)$ and $A(z)$ is due primarily to C. Jordan, who considered the problem in 1869.

Now let us turn to the question of enumerating *ordered trees*, which are our principal concern with respect to computer programming algorithms. There are five structurally different ordered trees with four vertices:

![Five ordered trees with four vertices (10)](../../assets/vol1/fig_02_3_4_4_eq10.png)

The first two are identical as oriented trees, so only one of them appeared in $(1)$ above.

Before we examine the number of different ordered tree structures, let us first consider the case of *binary trees*, since this is closer to the actual computer representation and it is easier to study. Let $b_n$ be the number of different binary trees with $n$ nodes. From the definition of binary tree it is apparent that $b_0 = 1$, and for $n > 0$ the number of possibilities is the number of ways to put a binary

<!-- [Vol. 1 | Book Page 389 | PDF Page 405] -->

tree with $k$ nodes to the left of the root and another with $n - 1 - k$ nodes to the right. So

$$b_n = b_0 b_{n-1} + b_1 b_{n-2} + \dots + b_{n-1} b_0, \qquad n \ge 1. \tag{11}$$

From this relation it is clear that the generating function

$$B(z) = b_0 + b_1 z + b_2 z^2 + \dots$$

satisfies the equation

$$z B(z)^2 = B(z) - 1. \tag{12}$$

Solving this quadratic equation and using the fact that $B(0) = 1$, we obtain

$$\begin{aligned}
B(z) &= \frac{1}{2z}\left(1 - \sqrt{1 - 4z}\right) = \frac{1}{2z}\left(1 - \sum_{k \ge 0} \binom{\frac{1}{2}}{k} (-4z)^k\right) \\
&= 2 \sum_{n \ge 0} \binom{\frac{1}{2}}{n + 1} (-4z)^n = \sum_{n \ge 0} \binom{-\frac{1}{2}}{n} \frac{(-4z)^n}{n + 1} \\
&= \sum_{n \ge 0} \binom{2n}{n} \frac{z^n}{n + 1} \\
&= 1 + z + 2z^2 + 5z^3 + 14z^4 + 42z^5 + 132z^6 + 429z^7 \\
&\qquad\qquad\qquad\qquad\qquad + 1430z^8 + 4862z^9 + 16796z^{10} + \dots.
\end{aligned} \tag{13}$$

(See exercise 1.2.6–47.) The desired answer is therefore

$$b_n = \frac{1}{n + 1}\binom{2n}{n}. \tag{14}$$

By Stirling's formula, this is asymptotically $4^n / n\sqrt{\pi n} + O(4^n n^{-5/2})$. Some important generalizations of Eq. $(14)$ appear in exercises 11 and 32.

Returning to our question about ordered trees with $n$ nodes, we can see that this is essentially the same question as the number of binary trees, since we have a natural correspondence between binary trees and forests, and a tree minus its root is a forest. Hence *the number of (ordered) trees with $n$ vertices is $b_{n-1}$, the number of binary trees with $n - 1$ vertices.*

The enumerations performed above assume that the vertices are indistinguishable points. If we label the vertices $1$, $2$, $3$, $4$ in $(1)$ and insist that $1$ is to be the root, we now get $16$ different oriented trees:

![Sixteen labeled oriented trees on {1,2,3,4} with root 1 (15)](../../assets/vol1/fig_02_3_4_4_eq15.png)

<!-- [Vol. 1 | Book Page 390 | PDF Page 406] -->

The question of enumeration for labeled trees is clearly quite different from the one solved above. In this case it can be rephrased as follows: "Consider drawing three lines, pointing from each of the vertices $2$, $3$, and $4$ to another vertex; there are three choices of lines emanating from each vertex, so there are $3^3 = 27$ possibilities in all. How many of these $27$ ways will yield oriented trees with $1$ as the root?" The answer, as we have seen, is $16$. A similar reformulation of the same problem, this time for the case of $n$ vertices, is the following: "Let $f(x)$ be an integer-valued function such that $f(1) = 1$ and $1 \le f(x) \le n$ for all integers $1 \le x \le n$. We call $f$ a *tree mapping* if $f^{[n]}(x)$, that is, $f(f(\dots(f(x))\dots))$ iterated $n$ times, equals $1$, for all $x$. How many tree mappings are there?" This problem comes up, for example, in connection with random number generation. We will find, rather surprisingly, that on the average exactly one out of every $n$ such functions $f$ is a tree mapping.

The solution to this enumeration problem can readily be derived using the general formulas for counting subtrees of graphs that have been developed in previous sections (see exercise 12). But there is a much more informative way to solve the problem, one that gives us a new and compact manner to represent oriented tree structure.

Suppose that we've been given an oriented tree with vertices $\{1, 2, \dots, n\}$ and with $n - 1$ arcs, where the arcs go from $j$ to $f(j)$ for all $j$ except the root. There is at least one terminal (leaf) vertex; let $V_1$ be the smallest number of a leaf. If $n > 1$, write down $f(V_1)$ and delete both $V_1$ and the arc $V_1 \rightarrow f(V_1)$ from the tree; then let $V_2$ be the smallest number whose vertex is terminal in the resulting tree. If $n > 2$, write down $f(V_2)$ and delete both $V_2$ and the arc $V_2 \rightarrow f(V_2)$ from the tree; and proceed in this way until all vertices have been deleted except the root. The resulting sequence of $n - 1$ numbers,

$$f(V_1),\, f(V_2),\, \dots,\, f(V_{n-1}), \qquad 1 \le f(V_j) \le n, \tag{16}$$

is called the *canonical representation* of the original oriented tree.

For example, the oriented tree

![Oriented tree with 10 vertices (17)](../../assets/vol1/fig_02_3_4_4_eq17.png)

with $10$ vertices has the canonical representation $1, 3, 10, 5, 10, 1, 3, 5, 3$.

The important point here is that we can reverse this process and go from any sequence of $n - 1$ numbers $(16)$ back to the oriented tree that produced it. For if we have any sequence $x_1, x_2, \dots, x_{n-1}$ of numbers between $1$ and $n$, let $V_1$ be the smallest number that does not appear in the sequence $x_1, \dots, x_{n-1}$; then let $V_2$ be the smallest number $\ne V_1$ that does not appear in the sequence $x_2, \dots, x_{n-1}$; and so on. After obtaining a permutation $V_1 V_2 \dots V_n$ of the integers $\{1, 2, \dots, n\}$ in this way, draw arcs from vertex $V_j$ to vertex $x_j$, for $1 \le j < n$. This gives a construction of a directed graph with no oriented cycles, and by

<!-- [Vol. 1 | Book Page 391 | PDF Page 407] -->

exercise 2.3.4.2–7 it is an oriented tree. Clearly, the sequence $x_1, x_2, \dots, x_{n-1}$ is the same as the sequence $(16)$ for this oriented tree.

Since the process is reversible, we have obtained a one-to-one correspondence between $(n - 1)$-tuples of numbers $\{1, 2, \dots, n\}$ and oriented trees on these vertices. *Hence there are $n^{n-1}$ distinct oriented trees with $n$ labeled vertices.* If we specify that one vertex is to be the root, there is clearly no difference between one vertex and another, so there are $n^{n-2}$ distinct oriented trees on $\{1, 2, \dots, n\}$ having a given root. This accounts for the $16 = 4^{4-2}$ trees in $(15)$. From this information it is easy to determine the number of *free trees* with labeled vertices (see exercise 22). The number of *ordered trees* with labeled vertices is also easy to determine, once we know the answer to that problem when no labels are involved (see exercise 23). So we have essentially solved the problems of enumerating the three fundamental classes of trees, with both labeled and unlabeled vertices.

It is interesting to see what would happen if we were to apply our usual method of generating functions to the problem of enumerating labeled oriented trees. For this purpose we would probably find it easiest to consider the quantity $r(n, q)$, the number of labeled directed graphs with $n$ vertices, with no oriented cycles, and with one arc emanating from each of $q$ designated vertices. The number of labeled oriented trees with a specified root is therefore $r(n, n - 1)$. In this notation we find by simple counting arguments that, for any fixed integer $m$,

$$\begin{aligned}
r(n, q) &= \sum_k \binom{q}{k} r(m + k, k) r(n - m - k, q - k), && \text{if } 0 \le m \le n - q, \tag{18} \\[4pt]
r(n, q) &= \sum_k \binom{q}{k} r(n - 1, q - k), && \text{if } q = n - 1. \tag{19}
\end{aligned}$$

The first of these relations is obtained if we partition the undesignated vertices into two groups $A$ and $B$, with $m$ vertices in $A$ and $n - q - m$ vertices in $B$; then the $q$ designated vertices are partitioned into $k$ vertices that begin paths leading into $A$, and $q - k$ vertices that begin paths leading into $B$. Relation $(19)$ is obtained by considering oriented trees in which the root has degree $k$.

The form of these relations indicates that we can work profitably with the generating function

$$G_m(z) = r(m, 0) + r(m + 1, 1)z + \frac{r(m + 2, 2)z^2}{2!} + \dots = \sum_k \frac{r(k + m, k)z^k}{k!}.$$

In these terms Eq. $(18)$ says that $G_{n-q}(z) = G_m(z) G_{n-q-m}(z)$, and therefore by induction on $m$, we find that $G_m(z) = G_1(z)^m$. Now from Eq. $(19)$, we obtain

$$\begin{aligned}
G_1(z) &= \sum_{n \ge 1} \frac{r(n, n - 1)z^{n-1}}{(n - 1)!} = \sum_{k \ge 0} \sum_{n \ge 1} \frac{r(n - 1, n - 1 - k)z^{n-1}}{k!\,(n - 1 - k)!} \\
&= \sum_{k \ge 0} \frac{z^k}{k!} G_k(z) = \sum_{k \ge 0} \frac{\bigl(z G_1(z)\bigr)^k}{k!} = e^{z G_1(z)}.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 392 | PDF Page 408] -->

In other words, putting $G_1(z) = w$, the solution to our problem comes from the coefficients of the solution to the transcendental equation

$$w = e^{zw}. \tag{20}$$

This equation can be solved with the use of Lagrange's inversion formula: $z = \zeta / f(\zeta)$ implies that

$$\zeta = \sum_{n \ge 1} \frac{z^n}{n!} g_n^{(n-1)}(0), \tag{21}$$

where $g_n(\zeta) = f(\zeta)^n$, when $f$ is analytic in the neighborhood of the origin, and $f(0) \ne 0$ (see exercise 4.7–16). In this case, we may set $\zeta = zw$, $f(\zeta) = e^\zeta$, and we deduce the solution

$$w = \sum_{n \ge 0} \frac{(n + 1)^{n-1}}{n!} z^n, \tag{22}$$

in agreement with the answer obtained above.

G. N. Raney has shown that we can extend this method in an important way to obtain an explicit power series for the solution to the considerably more general equation

$$w = y_1 e^{z_1 w} + y_2 e^{z_2 w} + \dots + y_s e^{z_s w},$$

solving for $w$ in terms of a power series in $y_1, \dots, y_s$ and $z_1, \dots, z_s$. For this generalization, let us consider $s$-dimensional vectors of integers

$$\mathbf{n} = (n_1, n_2, \dots, n_s),$$

and let us write for convenience

$$\Sigma\mathbf{n} = n_1 + n_2 + \dots + n_s.$$

Suppose that we have $s$ colors $C_1, C_2, \dots, C_s$, and consider directed graphs in which each vertex is assigned a color; for example,

![Colored directed graph (23)](../../assets/vol1/fig_02_3_4_4_eq23.png)

Let $r(\mathbf{n}, \mathbf{q})$ be the number of ways to draw arcs and to assign colors to the vertices $\{1, 2, \dots, n\}$, such that
- i) for $1 \le i \le s$ there are exactly $n_i$ vertices of color $C_i$ (hence $n = \Sigma\mathbf{n}$);
- ii) there are $q$ arcs, one leading from each of the vertices $\{1, 2, \dots, q\}$;
- iii) for $1 \le i \le s$ there are exactly $q_i$ arcs leading to vertices of color $C_i$ (hence $q = \Sigma\mathbf{q}$);
- iv) there are no oriented cycles (hence $q < n$, unless $q = n = 0$).

Let us call this an $(\mathbf{n}, \mathbf{q})$-construction.

<!-- [Vol. 1 | Book Page 393 | PDF Page 409] -->

For example, if $C_1 = \text{red}$, $C_2 = \text{yellow}$, and $C_3 = \text{blue}$, then $(23)$ shows a $\bigl((3, 2, 2), (1, 2, 2)\bigr)$-construction. When there is only one color, we have the oriented tree problem that we have already solved. Raney's idea is to generalize the one-dimension construction to $s$ dimensions.

Let $\mathbf{n}$ and $\mathbf{q}$ be fixed $s$-place vectors of nonnegative integers, and let $n = \Sigma\mathbf{n}$, $q = \Sigma\mathbf{q}$. For each $(\mathbf{n}, \mathbf{q})$-construction and each number $k$, $1 \le k \le n$, we will define a *canonical representation* consisting of four things:
- a) a number $t$, with $q < t \le n$;
- b) a sequence of $n$ colors, with $n_i$ of color $C_i$;
- c) a sequence of $q$ colors, with $q_i$ of color $C_i$;
- d) for $1 \le i \le s$, a sequence of $q_i$ elements of the set $\{1, 2, \dots, n_i\}$.

The canonical representation is defined thus: First list the vertices $\{1, 2, \dots, q\}$ in the order $V_1, V_2, \dots, V_q$ of the canonical representation of oriented trees (as given above), and then write below vertex $V_j$ the number $f(V_j)$ of the vertex on the arc leading from $V_j$. Let $t = f(V_q)$; and let the sequence (c) of colors be the respective colors of the vertices $f(V_1), \dots, f(V_q)$. Let the sequence (b) of colors be the respective colors of the vertices $k, k + 1, \dots, n, 1, \dots, k - 1$. Finally, let the $i$th sequence in (d) be $x_{i1}, x_{i2}, \dots, x_{iq_i}$, where $x_{ij} = m$ if the $j$th $C_i$-colored element of the sequence $f(V_1), \dots, f(V_q)$ is the $m$th $C_i$-colored element of the sequence $k, k + 1, \dots, n, 1, \dots, k - 1$.

For example, consider construction $(23)$ and let $k = 3$. We start by listing $V_1, \dots, V_5$ and $f(V_1), \dots, f(V_5)$ below them as follows:

$$\begin{matrix}
1 & 2 & 4 & 5 & 3 \\
7 & 6 & 3 & 3 & 6
\end{matrix}$$

Hence $t = 6$, and sequence (c) represents the respective colors of $7, 6, 3, 3, 6$, namely red, yellow, blue, blue, yellow. Sequence (b) represents the respective colors of $3, 4, 5, 6, 7, 1, 2$, namely blue, yellow, red, yellow, red, blue, red. Finally, to get the sequences in (d), proceed as follows:

| *color* | *elements this color in $3, 4, 5, 6, 7, 1, 2$* | *elements this color in $7, 6, 3, 3, 6$* | *encode column 3 by column 2* |
| :--- | :---: | :---: | :---: |
| red | $5, 7, 2$ | $7$ | $2$ |
| yellow | $4, 6$ | $6, 6$ | $2, 2$ |
| blue | $3, 1$ | $3, 3$ | $1, 1$ |

Hence the (d) sequences are $2$; $2, 2$; and $1, 1$.

From the canonical representation, we can recover both the original $(\mathbf{n}, \mathbf{q})$-construction and the number $k$ as follows: From (a) and (c) we know the color of vertex $t$. The last element of the (d) sequence for this color tells us, in conjunction with (b), the position of $t$ in the sequence $k, \dots, n, 1, \dots, k - 1$; hence we know $k$ and the colors of all vertices. Then the subsequences in (d) together with (b) and (c) determine $f(V_1), f(V_2), \dots, f(V_q)$, and finally the directed graph is reconstructed by locating $V_1, \dots, V_q$ as we did for oriented trees.

<!-- [Vol. 1 | Book Page 394 | PDF Page 410] -->

The reversibility of this canonical representation allows us to count the number of possible $(\mathbf{n}, \mathbf{q})$-constructions, since there are $n - q$ choices for (a), and the multinomial coefficient

$$\binom{n}{n_1, \dots, n_s}$$

choices for (b), and

$$\binom{q}{q_1, \dots, q_s}$$

choices for (c), and $n_1^{q_1} n_2^{q_2} \dots n_s^{q_s}$ choices for (d). Dividing by the $n$ choices for $k$, we have the general result

$$r(\mathbf{n}, \mathbf{q}) = \frac{n - q}{n} \frac{n!}{n_1! \dots n_s!} \frac{q!}{q_1! \dots q_s!} n_1^{q_1} n_2^{q_2} \dots n_s^{q_s}. \tag{24}$$

Furthermore, we can derive analogs of Eqs. $(18)$ and $(19)$:

$$r(\mathbf{n}, \mathbf{q}) = \sum_{\substack{\mathbf{k}, \mathbf{t} \\ \Sigma(\mathbf{t} - \mathbf{k}) = m}} \binom{\Sigma\mathbf{q}}{\Sigma\mathbf{k}} r(\mathbf{t}, \mathbf{k}) r(\mathbf{n} - \mathbf{t}, \mathbf{q} - \mathbf{k}) \qquad \text{if } 0 \le m \le \Sigma(\mathbf{n} - \mathbf{q}), \tag{25}$$

with the convention that $r(\mathbf{0}, \mathbf{0}) = 1$, and $r(\mathbf{n}, \mathbf{q}) = 0$ if any $n_i$ or $q_i$ is negative or if $q > n$;

$$r(\mathbf{n}, \mathbf{q}) = \sum_{i=1}^s \sum_k \binom{\Sigma\mathbf{q}}{k} r(\mathbf{n} - \mathbf{e}_i, \mathbf{q} - k\mathbf{e}_i) \qquad \text{if } \Sigma\mathbf{n} = 1 + \Sigma\mathbf{q}, \tag{26}$$

where $\mathbf{e}_i$ is the vector with $1$ in position $i$ and zeros elsewhere. Relation $(25)$ is based on breaking the vertices $\{q + 1, \dots, n\}$ into two parts having $m$ and $n - q - m$ elements, respectively; the second relation is derived by removing the unique root and considering the remaining structure. We now obtain the following result:

**Theorem R** (George N. Raney, *Canadian J. Math.* **16** (1964), 755–762). *Let*

$$w = \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = 1}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s}, \tag{27}$$

*where $r(\mathbf{n}, \mathbf{q})$ is defined by $(24)$, and where $\mathbf{n}, \mathbf{q}$ are $s$-dimensional integer vectors. Then $w$ satisfies the identity*

$$w = y_1 e^{z_1 w} + y_2 e^{z_2 w} + \dots + y_s e^{z_s w}. \tag{28}$$

*Proof.* By $(25)$ and induction on $m$, we find that

$$w^m = \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = m}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s}. \tag{29}$$

<!-- [Vol. 1 | Book Page 395 | PDF Page 411] -->

Now by $(26)$,

$$\begin{aligned}
w &= \sum_{i=1}^s \sum_k \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = 1}} \frac{r(\mathbf{n} - \mathbf{e}_i, \mathbf{q} - k\mathbf{e}_i)}{k!\,(\Sigma\mathbf{q} - k)!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s} \\
&= \sum_{i=1}^s \sum_k \frac{1}{k!} y_i z_i^k \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = k}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s} \\
&= \sum_{i=1}^s \sum_k \frac{1}{k!} y_i z_i^k w^k. \quad \blacksquare
\end{aligned}$$

The special case where $s = 1$ and $z_1 = 1$ in $(27)$ and $(28)$ is especially important in applications, so it has become known as the "tree function"

$$T(y) = \sum_{n \ge 1} \frac{n^{n-1}}{n!} y^n = y e^{T(y)}. \tag{30}$$

See Corless, Gonnet, Hare, Jeffrey, and Knuth, *Advances in Computational Math.* **5** (1996), 329–359, for a discussion of some of this function's remarkable properties.

A survey of enumeration formulas for trees, based on skillful manipulations of generating functions, has been given by I. J. Good [*Proc. Cambridge Philos. Soc.* **61** (1965), 499–517; **64** (1968), 489]. More recently, a mathematical *theory of species* developed by André Joyal [*Advances in Math.* **42** (1981), 1–82] has led to a high-level viewpoint in which algebraic operations on generating functions correspond directly to combinatorial properties of structures. The book *Combinatorial Species and Tree-like Structures* by F. Bergeron, G. Labelle, and P. Leroux (Cambridge Univ. Press, 1997), presents numerous examples of this beautiful and instructive theory, generalizing many of the formulas derived above.

#### EXERCISES

**1.** $[M20]$ (G. Pólya.) Show that

$$A(z) = z \cdot \exp\left(A(z) + \frac{1}{2}A(z^2) + \frac{1}{3}A(z^3) + \dots\right).$$

[*Hint:* Take logarithms of $(3)$.]

**2.** $[HM24]$ (R. Otter.) Show that the numbers $a_n$ satisfy the following condition:

$$n a_{n+1} = a_1 s_{n1} + 2 a_2 s_{n2} + \dots + n a_n s_{nn},$$

where

$$s_{nk} = \sum_{1 \le j \le n/k} a_{n+1-jk}.$$

(These formulas are useful for the calculation of the $a_n$, since $s_{nk} = s_{(n-k)k} + a_{n+1-k}$.)

<!-- [Vol. 1 | Book Page 396 | PDF Page 412] -->

**3.** $[M40]$ Write a computer program that determines the number of (unlabeled) free trees and of oriented trees with $n$ vertices, for $n \le 100$. (Use the result of exercise 2.) Explore arithmetical properties of these numbers; can anything be said about their prime factors, or their residues modulo $p$?

**► 4.** $[HM39]$ (G. Pólya, 1937.) Using complex variable theory, determine the asymptotic value of the number of oriented trees as follows:
- **a)** Show that there is a real number $\alpha$ between $0$ and $1$ for which $A(z)$ has radius of convergence $\alpha$ and $A(z)$ converges absolutely for all complex $z$ such that $|z| \le \alpha$, having maximum value $A(\alpha) = a < \infty$. [*Hint:* When a power series has nonnegative coefficients, it either is entire or has a positive real singularity; and show that $A(z)/z$ is bounded as $z \to \alpha-$, by using the identity in exercise 1.]
- **b)** Let

$$F(z, w) = \exp\left(zw + \frac{1}{2}A(z^2) + \frac{1}{3}A(z^3) + \dots\right) - w.$$

  Show that in a neighborhood of $(z, w) = (\alpha, a/\alpha)$, $F(z, w)$ is analytic in each variable separately.
- **c)** Show that at the point $(z, w) = (\alpha, a/\alpha)$, we have $\partial F / \partial w = 0$; hence $a = 1$.
- **d)** At the point $(z, w) = (\alpha, 1/\alpha)$ show that

$$\frac{\partial F}{\partial z} = \beta = \alpha^{-2} + \sum_{k \ge 2} \alpha^{k-2} A'(\alpha^k), \quad \text{and} \quad \frac{\partial^2 F}{\partial w^2} = \alpha.$$

- **e)** When $|z| = \alpha$ and $z \ne \alpha$, show that $\partial F / \partial w \ne 0$; hence $A(z)$ has only one singularity on $|z| = \alpha$.
- **f)** Prove that there is a region larger than $|z| < \alpha$ in which

$$\frac{1}{z}A(z) = \frac{1}{\alpha} - \sqrt{2\beta(1 - z/\alpha)} + (1 - z/\alpha)R(z),$$

  where $R(z)$ is an analytic function of $\sqrt{z - \alpha}$.
- **g)** Prove that consequently

$$a_n = \frac{1}{\alpha^{n-1} n}\sqrt{\beta / 2\pi n} + O(n^{-5/2}\alpha^{-n}).$$

  (*Note:* $1/\alpha \approx 2.955765285652$, and $\alpha\sqrt{\beta / 2\pi} \approx 0.439924012571$.)

**► 5.** $[M25]$ (A. Cayley.) Let $c_n$ be the number of (unlabeled) oriented trees having $n$ leaves (namely, vertices with in-degree zero) and having at least two subtrees at every other vertex. Thus $c_3 = 2$, by virtue of the two trees

![Two oriented trees for c_3 = 2](../../assets/vol1/fig_02_3_4_4_ex5.png)

Find a formula analogous to $(3)$ for the generating function

$$C(z) = \sum_n c_n z^n.$$

**6.** $[M25]$ Let an "oriented binary tree" be an oriented tree in which each vertex has in-degree two or less. Find a reasonably simple relation that defines the generating function $G(z)$ for the number of distinct oriented binary trees with $n$ vertices, and find the first few values.

<!-- [Vol. 1 | Book Page 397 | PDF Page 413] -->

**7.** $[HM40]$ Obtain asymptotic values for the numbers of exercise 6. (See exercise 4.)

**8.** $[20]$ According to Eq. $(9)$, there are six free trees with six vertices. Draw them, and indicate their centroids.

**9.** $[M20]$ From the fact that at most one subtree of a vertex in a free tree can contain a centroid, prove there are at most two centroids in a free tree; furthermore if there are two, then they must be adjacent.

**► 10.** $[M22]$ Prove that a free tree with $n$ vertices and two centroids consists of two free trees with $n/2$ vertices, joined by an edge. Conversely, if two free trees with $m$ vertices are joined by an edge, we obtain a free tree with $2m$ vertices and two centroids.

**► 11.** $[M28]$ The text derives the number of different binary trees with $n$ nodes $(14)$. Generalize this to find the number of different $t$-ary trees with $n$ nodes. (See exercise 2.3.1–35; a $t$-ary tree is either empty or consists of a root and $t$ disjoint $t$-ary trees.) *Hint:* Use Eq. $(21)$ of Section 1.2.9.

**12.** $[M20]$ Find the number of labeled oriented trees with $n$ vertices by using determinants and the result of exercise 2.3.4.2–19. (See also exercise 1.2.3–36.)

**13.** $[15]$ What oriented tree on the vertices $\{1, 2, \dots, 10\}$ has the canonical representation $3, 1, 4, 1, 5, 9, 2, 6, 5$?

**14.** $[10]$ True or false: The last entry, $f(V_{n-1})$, in the canonical representation of an oriented tree is always the root of that tree.

**15.** $[21]$ Discuss the relationships that exist (if any) between the topological sort algorithm of Section 2.2.3 and the canonical representation of an oriented tree.

**16.** $[25]$ Design an algorithm (as efficient as possible) that converts from the canonical representation of an oriented tree to a conventional computer representation using `PARENT` links.

**► 17.** $[M26]$ Let $f(x)$ be an integer-valued function, where $1 \le f(x) \le m$ for all integers $1 \le x \le m$. Define $x \equiv y$ if $f^{[r]}(x) = f^{[s]}(y)$ for some $r, s \ge 0$, where $f^{[0]}(x) = x$ and $f^{[r+1]}(x) = f(f^{[r]}(x))$. By using methods of enumeration like those in this section, show that the number of functions such that $x \equiv y$ for all $x$ and $y$ is $m^{m-1} Q(m)$, where $Q(m)$ is the function defined in Section 1.2.11.3.

**18.** $[24]$ Show that the following method is another way to define a one-to-one correspondence between $(n - 1)$-tuples of numbers from $1$ to $n$ and oriented trees with $n$ labeled vertices: Let the leaves of the tree be $V_1, \dots, V_k$ in ascending order. Let $(V_1, V_{k+1}, V_{k+2}, \dots, V_q)$ be the path from $V_1$ to the root, and write down the vertices $V_q, \dots, V_{k+2}, V_{k+1}$. Then let $(V_2, V_{q+1}, V_{q+2}, \dots, V_r)$ be the shortest oriented path from $V_2$ such that $V_r$ has already been written down, and write down $V_r, \dots, V_{q+2}, V_{q+1}$. Then let $(V_3, V_{r+1}, \dots, V_s)$ be the shortest oriented path from $V_3$ such that $V_s$ has already been written, and write $V_s, \dots, V_{r+1}$; and so on. For example, the tree $(17)$ would be encoded as $3, 1, 3, 3, 5, 10, 5, 10, 1$. Show that this process is reversible, and in particular, draw the oriented tree with vertices $\{1, 2, \dots, 10\}$ and representation $3, 1, 4, 1, 5, 9, 2, 6, 5$.

**19.** $[M24]$ How many different labeled, oriented trees are there having $n$ vertices, $k$ of which are leaves (have in-degree zero)?

**20.** $[M24]$ (J. Riordan.) How many different labeled, oriented trees are there having $n$ vertices, $k_0$ of which have in-degree $0$, $k_1$ have in-degree $1$, $k_2$ have in-degree $2$, $\dots$? (Note that necessarily $k_0 + k_1 + k_2 + \dots = n$, and $k_1 + 2k_2 + 3k_3 + \dots = n - 1$.)

<!-- [Vol. 1 | Book Page 398 | PDF Page 414] -->

**► 21.** $[M21]$ Enumerate the number of labeled oriented trees in which each vertex has in-degree zero or two. (See exercise 20 and exercise 2.3–20.)

**22.** $[M20]$ How many *labeled* free trees are possible with $n$ vertices? (In other words, if we are given $n$ vertices, there are $2^{\binom{n}{2}}$ possible graphs having these vertices, depending on which of the $\binom{n}{2}$ possible edges are incorporated into the graph; how many of these graphs are free trees?)

**23.** $[M21]$ How many ordered trees are possible with $n$ labeled vertices? (Give a simple formula involving factorials.)

**24.** $[M16]$ All labeled oriented trees with vertices $1$, $2$, $3$, $4$ and with root $1$ are shown in $(15)$. How many would there be if we listed all labeled *ordered* trees with these vertices and this root?

**25.** $[M20]$ What is the value of the quantity $r(n, q)$ that appears in Eqs. $(18)$ and $(19)$? (Give an explicit formula; the text only mentions that $r(n, n - 1) = n^{n-1}$.)

**26.** $[20]$ In terms of the notation at the end of this section, draw the $\bigl((3, 2, 4), (1, 4, 2)\bigr)$-construction, analogous to $(23)$, and find the number $k$ that corresponds to the canonical representation having $t = 8$, the sequences of colors "red, yellow, blue, red, yellow, blue, red, blue, blue" and "red, yellow, blue, yellow, yellow, blue, yellow", and the index sequences $3$; $1, 2, 2, 1$; $2, 4$.

**► 27.** $[M28]$ Let $U_1, U_2, \dots, U_p, \dots, U_q$; $V_1, V_2, \dots, V_r$ be vertices of a directed graph, where $1 \le p \le q$. Let $f$ be any function from the set $\{p + 1, \dots, q\}$ into the set $\{1, 2, \dots, r\}$, and let the directed graph contain exactly $q - p$ arcs, from $U_k$ to $V_{f(k)}$ for $p < k \le q$. Show that the number of ways to add $r$ additional arcs, one from each of the $V$'s to one of the $U$'s, such that the resulting directed graph contains no oriented cycles, is $q^{r-1} p$. Prove this by generalizing the canonical representation method; that is, set up a one-to-one correspondence between all such ways of adding $r$ further arcs and the set of all sequences of integers $a_1, a_2, \dots, a_r$, where $1 \le a_k \le q$ for $1 \le k < r$, and $1 \le a_r \le p$.

**28.** $[M22]$ (*Bipartite trees.*) Use the result of exercise 27 to enumerate the number of labeled free trees on vertices $U_1, \dots, U_m$, $V_1, \dots, V_n$, such that each edge joins $U_j$ to $V_k$ for some $j$ and $k$.

**29.** $[HM26]$ Prove that if $E_k(r, t) = r(r + kt)^{k-1}/k!$, and if $z x^t = \ln x$, then

$$x^r = \sum_{k \ge 0} E_k(r, t) z^k$$

for fixed $t$ and for sufficiently small $|z|$ and $|x - 1|$. [Use the fact that $G_m(z) = G_1(z)^m$ in the discussion following Eq. $(19)$.] In this formula, $r$ stands for an arbitrary real number. [*Note:* As a consequence of this formula we have the identity

$$\sum_{k=0}^n E_k(r, t) E_{n-k}(s, t) = E_n(r + s, t);$$

this implies Abel's binomial theorem, Eq. $(16)$ of Section 1.2.6. Compare also Eq. $(30)$ of that section.]

**30.** $[M23]$ Let $n, x, y, z_1, \dots, z_n$ be positive integers. Consider a set of $x + y + z_1 + \dots + z_n + n$ vertices $r_i$, $s_{jk}$, $t_j$ ($1 \le i \le x + y$, $1 \le j \le n$, $1 \le k \le z_j$), in which arcs have been drawn from $s_{jk}$ to $t_j$ for all $j$ and $k$. According to exercise 27, there are $(x + y)(x + y + z_1 + \dots + z_n)^{n-1}$ ways to draw one arc from each of $t_1, \dots, t_n$ to other

<!-- [Vol. 1 | Book Page 399 | PDF Page 415] -->

vertices such that the resulting directed graph contains no oriented cycles. Use this to prove Hurwitz's generalization of the binomial theorem:

$$\begin{aligned}
\sum x(x + \epsilon_1 z_1 + \dots + \epsilon_n z_n)^{\epsilon_1 + \dots + \epsilon_n - 1} &y\bigl(y + (1 - \epsilon_1)z_1 + \dots + (1 - \epsilon_n)z_n\bigr)^{n - 1 - \epsilon_1 - \dots - \epsilon_n} \\
&= (x + y)(x + y + z_1 + \dots + z_n)^{n-1},
\end{aligned}$$

where the sum is over all $2^n$ choices of $\epsilon_1, \dots, \epsilon_n$ equal to $0$ or $1$.

**31.** $[M24]$ Solve exercise 5 for ordered trees; that is, derive the generating function for the number of unlabeled ordered trees with $n$ terminal nodes and no nodes of degree $1$.

**32.** $[M37]$ (A. Erdélyi and I. M. H. Etherington, *Edinburgh Math. Notes* **32** (1940), 7–12). How many (ordered, unlabeled) trees are there with $n_0$ nodes of degree $0$, $n_1$ of degree $1$, $\dots$, $n_m$ of degree $m$, and none of degree higher than $m$? (An explicit solution to this problem can be given in terms of factorials, thereby considerably generalizing the result of exercise 11.)

**► 33.** $[M28]$ The text gives an explicit power series solution for the equation $w = y_1 e^{z_1 w} + \dots + y_r e^{z_r w}$, based on enumeration formulas for certain oriented forests. Similarly, show that the enumeration formula of exercise 32 leads to an explicit power series solution to the equation

$$w = z_1 w^{e_1} + z_2 w^{e_2} + \dots + z_r w^{e_r},$$

expressing $w$ as a power series in $z_1, \dots, z_r$. (Here $e_1, \dots, e_r$ are fixed nonnegative integers, at least one of which is zero.)

### 2.3.4.5. Path length

The concept of the "path length" of a tree is of great importance in the analysis of algorithms, since this quantity is often directly related to the execution time. Our primary concern is with binary trees, since they are so close to actual computer representations.

In the following discussion we will extend each binary tree diagram by adding special nodes wherever a null subtree was present in the original tree, so that

![Binary tree and extended binary tree (1)](../../assets/vol1/fig_02_3_4_5_eq1.png)

The latter is called an *extended binary tree*. After the square-shaped nodes have been added in this way, the structure is sometimes more convenient to deal with, and we shall therefore meet extended binary trees frequently in later chapters. It is clear that every circular node has two children and every square node has none. (Compare with exercise 2.3–20.) If there are $n$ circular nodes and $s$ square nodes, we have $n + s - 1$ edges (since the diagram is a free tree); counting another

<!-- [Vol. 1 | Book Page 400 | PDF Page 416] -->

way, by the number of children, we see that there are $2n$ edges. Hence it is clear that

$$s = n + 1; \tag{2}$$

in other words, the number of "external" nodes just added is one more than the number of "internal" nodes we had originally. (For another proof, see exercise 2.3.1–14.) Formula $(2)$ is correct even when $n = 0$.

Assume that a binary tree has been extended in this way. The *external path length of the tree*, $E$, is defined to be the sum—taken over all external (square) nodes—of the lengths of the paths from the root to each node. The *internal path length*, $I$, is the same quantity summed over the internal (circular) nodes. In $(1)$ the external path length is

$$E = 3 + 3 + 2 + 3 + 4 + 4 + 3 + 3 = 25,$$

and the internal path length is

$$I = 2 + 1 + 0 + 2 + 3 + 1 + 2 = 11.$$

These two quantities are always related by the formula

$$E = I + 2n, \tag{3}$$

where $n$ is the number of internal nodes.

To prove formula $(3)$, consider deleting an internal node $V$ at a distance $k$ from the root, where both children of $V$ are external. The quantity $E$ goes down by $2(k + 1)$, since the children of $V$ are removed, then it goes up by $k$, since $V$ becomes external; so the net change in $E$ is $-k - 2$. The net change in $I$ is $-k$, so $(3)$ follows by induction.

It is not hard to see that the internal path length (and hence the external path length also) is greatest when we have a degenerate tree with linear structure; in that case the internal path length is

$$(n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n^2 - n}{2}.$$

It can be shown that the "average" path length over all binary trees is essentially proportional to $n\sqrt{n}$ (see exercise 5).

Consider now the problem of constructing a binary tree with $n$ nodes that has *minimum* path length. Such a tree will be important, since it will minimize the computation time for various algorithms. Clearly, only one node (the root) can be at zero distance from the root; at most two nodes can be at distance $1$ from the root, at most four can be $2$ away, and so on. Therefore *the internal path length is always at least as big as the sum of the first $n$ terms of the series*

$$0,\, 1,\, 1,\, 2,\, 2,\, 2,\, 2,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 4,\, 4,\, 4,\, 4,\, \dots.$$

This is the sum $\sum_{k=1}^n \lfloor \lg k \rfloor$, which we know from exercise 1.2.4–42 is

$$(n + 1)q - 2^{q+1} + 2, \qquad q = \lfloor \lg(n + 1) \rfloor. \tag{4}$$

<!-- [Vol. 1 | Book Page 401 | PDF Page 417] -->

The optimum value $(4)$ is $n \lg n + O(n)$, since $q = \lg n + O(1)$; it is clearly achieved in a tree that looks like this (illustrated for $n = 12$):

![Complete binary tree with n = 12 internal nodes (5)](../../assets/vol1/fig_02_3_4_5_eq5.png)

A tree such as $(5)$ is called the *complete binary tree* with $n$ internal nodes. In the general case we can number the internal nodes $1, 2, \dots, n$; this numbering has the useful property that the parent of node $k$ is node $\lfloor k/2 \rfloor$, and the children of node $k$ are nodes $2k$ and $2k + 1$. The external nodes are numbered $n + 1$ through $2n + 1$, inclusive.

It follows that a complete binary tree may simply be represented in sequential memory locations, with the structure implicit in the locations of the nodes (not in links). The complete binary tree appears explicitly or implicitly in many important computer algorithms, so the reader should give it special attention.

These concepts have important generalizations to ternary, quaternary, and higher-order trees. We define a *$t$-ary tree* as a set of nodes that is either empty or consists of a root and $t$ ordered, disjoint $t$-ary trees. (This generalizes the definition of binary tree in Section 2.3.) The *complete ternary tree* with $12$ internal nodes is

![Complete ternary tree with n = 12 internal nodes (6)](../../assets/vol1/fig_02_3_4_5_eq6.png)

It is easy to see that the same construction works for any $t \ge 2$. In the complete $t$-ary tree with internal nodes $\{1, 2, \dots, n\}$, the parent of node $k$ is node

$$\lfloor (k + t - 2)/t \rfloor = \lceil (k - 1)/t \rceil,$$

and the children of node $k$ are

$$t(k - 1) + 2, \quad t(k - 1) + 3, \quad \dots, \quad tk + 1.$$

<!-- [Vol. 1 | Book Page 402 | PDF Page 418] -->

This tree has the minimum internal path length among all $t$-ary trees with $n$ internal nodes; exercise 8 proves that its internal path length is

$$\left(n + \frac{1}{t - 1}\right)q - \frac{(t^{q+1} - t)}{(t - 1)^2}, \qquad q = \lfloor \log_t((t - 1)n + 1) \rfloor. \tag{7}$$

These results have another important generalization if we shift our point of view slightly. Suppose that we are given $m$ real numbers $w_1, w_2, \dots, w_m$; the problem is to find an extended binary tree with $m$ external nodes, and to associate the numbers $w_1, \dots, w_m$ with these nodes in such a way that the sum $\sum w_j l_j$ is minimized, where $l_j$ is the length of path from the root and the sum is taken over all external nodes. For example, if the given numbers are $2, 3, 4, 11$, we can form extended binary trees such as these three:

![Three extended binary trees with external weights 2, 3, 4, 11 (8)](../../assets/vol1/fig_02_3_4_5_eq8.png)

Here the "weighted" path lengths $\sum w_j l_j$ are $34$, $53$, and $40$, respectively. (Therefore a perfectly balanced tree does *not* give the minimum weighted path length when the weights are $2$, $3$, $4$, and $11$, although we have seen that it does give the minimum in the special case $w_1 = w_2 = \dots = w_m = 1$.)

Several interpretations of weighted path length arise in connection with different computer algorithms; for example, we can apply it to the merging of sorted sequences of respective lengths $w_1, w_2, \dots, w_m$ (see Chapter 5). One of the most straightforward applications of this idea is to consider a binary tree as a general search procedure, where we start at the root and then make some test; the outcome of the test sends us to one of the two branches, where we may make further tests, etc. For example, if we want to decide which of four different alternatives is true, and if these possibilities will be true with the respective probabilities $\frac{2}{20}$, $\frac{3}{20}$, $\frac{4}{20}$, and $\frac{11}{20}$, a tree that minimizes the weighted path length will constitute an *optimal search procedure*. [These are the weights shown in $(8)$, times a scale factor.]

An elegant algorithm for finding a tree with minimum weighted path length was discovered by D. Huffman [*Proc. IRE* **40** (1951), 1098–1101]: First find the two $w$'s of lowest value, say $w_1$ and $w_2$. Then solve the problem for $m - 1$ weights $w_1 + w_2, w_3, \dots, w_m$, and replace the node

![External node w_1 + w_2 (9)](../../assets/vol1/fig_02_3_4_5_eq9.png)

<!-- [Vol. 1 | Book Page 403 | PDF Page 419] -->

in this solution by

![Subtree with w_1 and w_2 (10)](../../assets/vol1/fig_02_3_4_5_eq10.png)

As an example of Huffman's method, let us find the optimal tree for the weights $2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41$. First we combine $2 + 3$, and look for the solution to $5, 5, 7, \dots, 41$; then we combine $5 + 5$, etc. The computation is summarized as follows:

$$\begin{array}{ccccccccccccc}
\underline{2} & \underline{3} & 5 & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& \underline{5} & \underline{5} & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & \underline{10} & \underline{7} & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & 17 & \underline{11} & \underline{13} & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & \underline{17} & & 24 & \underline{17} & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & & & 24 & 34 & \underline{19} & \underline{23} & 29 & 31 & 37 & 41 \\
& & & & & \underline{24} & 34 & & 42 & \underline{29} & 31 & 37 & 41 \\
& & & & & & \underline{34} & & 42 & 53 & \underline{31} & 37 & 41 \\
& & & & & & & & 42 & 53 & 65 & \underline{37} & \underline{41} \\
& & & & & & & & \underline{42} & \underline{53} & 65 & & 78 \\
& & & & & & & & & 95 & \underline{65} & & \underline{78} \\
& & & & & & & & & \underline{95} & & & \underline{143} \\
& & & & & & & & & & & & 238
\end{array}$$

Therefore the following tree corresponds to Huffman's construction:

![Huffman tree for prime weights (11)](../../assets/vol1/fig_02_3_4_5_eq11.png)

(The numbers inside the circular nodes show the correspondence between this tree and our computation; see also exercise 9.)

It is not hard to prove that this method does in fact minimize the weighted path length, by induction on $m$. Suppose we have $w_1 \le w_2 \le w_3 \le \dots \le w_m$, where $m \ge 2$, and suppose that we are given a tree that minimizes the weighted path length. (Such a tree certainly exists, since only finitely many binary trees with $m$ terminal nodes are possible.) Let $V$ be an internal node of maximum distance from the root. If $w_1$ and $w_2$ are not the weights already attached to the

<!-- [Vol. 1 | Book Page 404 | PDF Page 420] -->

children of $V$, we can interchange them with the values that are already there; such an interchange does not increase the weighted path length. Thus there is a tree that minimizes the weighted path length and contains the subtree $(10)$. Now it is easy to prove that the weighted path length of such a tree is minimized if and only if the tree with $(10)$ replaced by $(9)$ has minimum path length for the weights $w_1 + w_2, w_3, \dots, w_m$. (See exercise 9.)

Every time this construction combines two weights, they are at least as big as the weights previously combined, if the given $w_i$ were nonnegative. This means that there is a neat way to find Huffman's tree, provided that the given weights have been sorted into nondecreasing order: We simply maintain two queues, one containing the original weights and the other containing the combined weights. At each step the smallest unused weight will appear at the front of one of the queues, so we never have to search for it. See exercise 13, which shows that the same idea works even when the weights might be negative.

In general, there are many trees that minimize $\sum w_j l_j$. If the algorithm sketched in the preceding paragraph always uses an original weight instead of a combined weight in case of ties, then the tree it constructs has the smallest value of $\max l_j$ and of $\sum l_j$ among all trees that minimize $\sum w_j l_j$. If the weights are positive, this tree actually minimizes $\sum w_j f(l_j)$ for *any* convex function $f$, over all such trees. [See E. S. Schwartz, *Information and Control* **7** (1964), 37–44; G. Markowsky, *Acta Informatica* **16** (1981), 363–370.]

Huffman's method can be generalized to $t$-ary trees as well as binary trees. (See exercise 10.) Another important generalization of Huffman's method is discussed in Section 6.2.2. Further discussion of path length appears in Sections 5.3.1, 5.4.9, and 6.3.

#### EXERCISES

**1.** $[12]$ Are there any other binary trees with $12$ internal nodes and minimum path length, besides the complete binary tree $(5)$?

**2.** $[17]$ Draw an extended binary tree with terminal nodes containing the weights $1, 4, 9, 16, 25, 36, 49, 64, 81, 100$, having minimum weighted path length.

**► 3.** $[M24]$ An extended binary tree with $m$ external nodes determines a set of path lengths $l_1, l_2, \dots, l_m$ that describe the lengths of paths from the root to the respective external nodes. Conversely, if we are given a set of numbers $l_1, l_2, \dots, l_m$, is it always possible to construct an extended binary tree in which these numbers are the path lengths in some order? Show that this is possible if and only if $\sum_{j=1}^m 2^{-l_j} = 1$.

**► 4.** $[M25]$ (E. S. Schwartz and B. Kallick.) Assume that $w_1 \le w_2 \le \dots \le w_m$. Show that there is an extended binary tree that minimizes $\sum w_j l_j$ and for which the terminal nodes in left to right order contain the respective values $w_1, w_2, \dots, w_m$. [For example, tree $(11)$ does *not* meet this condition since the weights appear in the order $19, 23, 11, 13, 29, 2, 3, 5, 7, 17, 31, 37, 41$. We seek a tree for which the weights appear in ascending order, and this does not always happen with Huffman's construction.]

**5.** $[HM26]$ Let

$$B(w, z) = \sum_{n, p \ge 0} b_{np} w^p z^n,$$

<!-- [Vol. 1 | Book Page 405 | PDF Page 421] -->

where $b_{np}$ is the number of binary trees with $n$ nodes and internal path length $p$. [Thus,

$$B(w, z) = 1 + z + 2wz^2 + (w^2 + 4w^3)z^3 + (4w^4 + 2w^5 + 8w^6)z^4 + \dots;$$

$B(1, z)$ is the function $B(z)$ of Eq. $(13)$ in Section 2.3.4.4.]
- **a)** Find a functional relation that characterizes $B(w, z)$, generalizing 2.3.4.4–$(12)$.
- **b)** Use the result of (a) to determine the *average internal path length* of a binary tree with $n$ nodes, assuming that each of the $\frac{1}{n+1}\binom{2n}{n}$ trees is equally probable.
- **c)** Find the asymptotic value of this quantity.

**6.** $[16]$ If a $t$-ary tree is extended with square nodes as in $(1)$, what is the relation between the number of square and circular nodes corresponding to Eq. $(2)$?

**7.** $[M21]$ What is the relation between external and internal path length in a $t$-ary tree? (See exercise 6; a generalization of Eq. $(3)$ is desired.)

**8.** $[M23]$ Prove Eq. $(7)$.

**9.** $[M21]$ The numbers that appear in the circular nodes of $(11)$ are equal to the sums of the weights in the external nodes of the corresponding subtree. Show that the sum of all values in the circular nodes is equal to the weighted path length.

**► 10.** $[M26]$ (D. Huffman.) Show how to construct a $t$-ary tree with minimum weighted path length, given nonnegative weights $w_1, w_2, \dots, w_m$. Construct an optimal ternary tree for weights $1, 4, 9, 16, 25, 36, 49, 64, 81, 100$.

**11.** $[16]$ Is there any connection between the complete binary tree $(5)$ and the "Dewey decimal notation" for binary trees described in exercise 2.3.1–5?

**► 12.** $[M20]$ Suppose that a node has been chosen at random in a binary tree, with each node equally likely. Show that the average size of the subtree rooted at that node is related to the path length of the tree.

**13.** $[22]$ Design an algorithm that begins with $m$ weights $w_1 \le w_2 \le \dots \le w_m$ and constructs an extended binary tree having minimum weighted path length. Represent the final tree in three arrays

$$A[1] \dots A[2m - 1], \quad L[1] \dots L[m - 1], \quad R[1] \dots R[m - 1];$$

here $L[i]$ and $R[i]$ point to the left and right children of internal node $i$, the root is node $1$, and $A[i]$ is the weight of node $i$. The original weights should appear as the external node weights $A[m], \dots, A[2m - 1]$. Your algorithm should make fewer than $2m$ weight-comparisons. *Caution:* Some or all of the given weights may be negative!

**14.** $[25]$ (T. C. Hu and A. C. Tucker.) After $k$ steps of Huffman's algorithm, the nodes combined so far form a forest of $m - k$ extended binary trees. Prove that this forest has the smallest total weighted path length, among all forests of $m - k$ extended binary trees that have the given weights.

**15.** $[M25]$ Show that a Huffman-like algorithm will find an extended binary tree that minimizes (a) $\max(w_1 + l_1, \dots, w_m + l_m)$; (b) $w_1 x^{l_1} + \dots + w_m x^{l_m}$, given $x > 1$.

**16.** $[M25]$ (F. K. Hwang.) Let $w_1 \le \dots \le w_m$ and $w'_1 \le \dots \le w'_m$ be two sets of weights with

$$\sum_{j=1}^k w_j \le \sum_{j=1}^k w'_j \qquad \text{for } 1 \le k \le m.$$

Prove that the minimum weighted path lengths satisfy $\sum_{j=1}^m w_j l_j \le \sum_{j=1}^m w'_j l'_j$.

<!-- [Vol. 1 | Book Page 406 | PDF Page 422] -->

**17.** $[HM30]$ (C. R. Glassey and R. M. Karp.) Let $s_1, \dots, s_{m-1}$ be the numbers inside the internal (circular) nodes of an extended binary tree formed by Huffman's algorithm, in the order of construction. Let $s'_1, \dots, s'_{m-1}$ be the internal node weights of any extended binary tree on the same set of weights $\{w_1, \dots, w_m\}$, listed in any order such that each nonroot internal node appears before its parent. (a) Prove that $\sum_{j=1}^k s_j \le \sum_{j=1}^k s'_j$ for $1 \le k < m$. (b) The result of (a) is equivalent to

$$\sum_{j=1}^{m-1} f(s_j) \le \sum_{j=1}^{m-1} f(s'_j)$$

for every nondecreasing concave function $f$, namely every function $f$ with $f'(x) \ge 0$ and $f''(x) \le 0$. [See Hardy, Littlewood, and Pólya, *Messenger of Math.* **58** (1939), 145–152.] Use this fact to show that the minimum value in the recurrence

$$F(n) = f(n) + \min_{1 \le k < n} \bigl(F(k) + F(n - k)\bigr), \qquad F(1) = 0$$

always occurs when $k = 2^{\lceil \lg(n/3) \rceil}$, given any function $f(n)$ with the property that $\Delta f(n) = f(n + 1) - f(n) \ge 0$ and $\Delta^2 f(n) = \Delta f(n + 1) - \Delta f(n) \le 0$.

### \*2.3.4.6. History and bibliography

Trees have of course been in existence since the third day of creation, and through the ages tree structures (especially *family* trees) have been in common use. The concept of tree as a formally defined *mathematical* entity seems to have appeared first in the work of G. Kirchhoff [*Annalen der Physik und Chemie* **72** (1847), 497–508, English translation in *IRE Transactions* **CT-5** (1958), 4–7]; Kirchhoff used free trees to find a set of fundamental cycles in an electrical network in connection with the law that bears his name, essentially as we did in Section 2.3.4.1. The concept also appeared at about the same time in the book *Geometrie der Lage* (pp. 20–21) by K. G. Chr. von Staudt. The name "tree" and many results dealing mostly with enumeration of trees began to appear ten years later in a series of papers by Arthur Cayley [see *Collected Mathematical Papers of A. Cayley* **3** (1857), 242–246; **4** (1859), 112–115; **9** (1874), 202–204; **9** (1875), 427–460; **10** (1877), 598–600; **11** (1881), 365–367; **13** (1889), 26–28]. Cayley was unaware of the previous work of Kirchhoff and von Staudt; his investigations began with studies of the structure of algebraic formulas, and they were later inspired chiefly by applications to the problem of isomers in chemistry. Tree structures were also independently studied by C. W. Borchardt [*Crelle* **57** (1860), 111–121]; J. B. Listing [*Göttinger Abhandlungen*, Math. Classe, **10** (1862), 137–139]; and C. Jordan [*Crelle* **70** (1869), 185–190].

The "infinity lemma" was formulated first by Dénes Kőnig [*Fundamenta Math.* **8** (1926), 114–134], and he gave it a prominent place in his classic book *Theorie der endlichen und unendlichen Graphen* (Leipzig: 1936), Chapter 6. A similar result called the "fan theorem" occurred slightly earlier in the work of L. E. J. Brouwer [*Verhandelingen Akad. Amsterdam* **12** (1919), 7], but this involved much stronger hypotheses; see A. Heyting, *Intuitionism* (1956), Section 3.4, for a discussion of Brouwer's work.

Formula $(3)$ of Section 2.3.4.4 for enumerating unlabeled oriented trees was given by Cayley in his first paper on trees. In his second paper he enumerated

<!-- [Vol. 1 | Book Page 407 | PDF Page 423] -->

unlabeled ordered trees; an equivalent problem in geometry (see exercise 1) had already been proposed and solved by J. von Segner and L. Euler $100$ years earlier [*Novi Commentarii Academiæ Scientiarum Petropolitanæ* **7** (1758–1759), 13–15, 203–210], and it was the subject of seven papers by G. Lamé, E. Catalan, O. Rodrigues, and J. Binet in *Journal de mathématiques* **3**, **4** (1838, 1839); additional references appear in the answer to exercise 2.2.1–4. The corresponding numbers are now commonly called "Catalan numbers." A Mongolian Chinese mathematician, An-T'u Ming, had encountered the Catalan numbers before 1750 in his study of infinite series, but he did not relate them to trees or other combinatorial objects [see J. Luo, *Acta Scientiarum Naturalium Universitatis Intramongolicæ* **19** (1988), 239–245; *Combinatorics and Graph Theory* (World Scientific Publishing, 1993), 68–70]. Catalan numbers occur in an enormous number of different contexts; Richard Stanley explains more than $60$ of them in his magnificent book *Enumerative Combinatorics* **2** (Cambridge Univ. Press, to appear), Chapter 6. Perhaps most surprising of all is the Catalan connection to certain arrangements of numbers that H. S. M. Coxeter has called "frieze patterns" because of their symmetry; see exercise 4.

The formula $n^{n-2}$ for the number of *labeled* free trees was discovered by J. J. Sylvester [*Quart. J. Pure and Applied Math.* **1** (1857), 55–56], as a byproduct of his evaluation of a certain determinant (exercise 2.3.4.2–28). Cayley gave an independent derivation of the formula in 1889 [see the reference above]; his discussion, which was extremely vague, hinted at a connection between labeled oriented trees and $(n - 1)$-tuples of numbers. An explicit correspondence demonstrating such a connection was first published by Heinz Prüfer [*Arch. Math. und Phys.* **27** (1918), 142–144], quite independently of Cayley's prior work. A large literature on this subject has developed, and the classical results are surveyed beautifully in J. W. Moon's book, *Counting Labelled Trees* (Montreal: Canadian Math. Congress, 1970).

A very important paper on the enumeration of trees and many other kinds of combinatorial structures was published by G. Pólya in *Acta Math.* **68** (1937), 145–253. For a discussion of enumeration problems for graphs and an excellent bibliography of the early literature, see the survey by Frank Harary in *Graph Theory and Theoretical Physics* (London: Academic Press, 1967), 1–41.

The principle of minimizing weighted path length by repeatedly combining the smallest weights was discovered by D. Huffman [*Proc. IRE* **40** (1952), 1098–1101], in connection with the design of codes for minimizing message lengths. The same idea was independently published by Seth Zimmerman [*AMM* **66** (1959), 690–693].

Several other noteworthy papers about the theory of tree structures have been cited in Sections 2.3.4.1 through 2.3.4.5 in connection with particular topics.

#### EXERCISES

**► 1.** $[21]$ Find a simple one-to-one correspondence between binary trees with $n$ nodes and dissections of an $(n + 2)$-sided convex polygon into $n$ triangles, assuming that the sides of the polygon are distinct.

<!-- [Vol. 1 | Book Page 408 | PDF Page 424] -->

**► 2.** $[M26]$ T. P. Kirkman conjectured in 1857 that the number of ways to draw $k$ nonoverlapping diagonals in an $r$-sided polygon is $\binom{r+k}{k+1}\binom{r-3}{k}/(r + k)$.
- **a)** Extend the correspondence of exercise 1 to obtain an equivalent problem about the enumeration of trees.
- **b)** Prove Kirkman's conjecture by using the methods of exercise 2.3.4.4–32.

**► 3.** $[M30]$ Consider all ways of partitioning the vertices of a convex $n$-gon into $k$ nonempty parts, in such a way that no diagonal between two vertices of one part crosses a diagonal between two vertices of another part.
- **a)** Find a one-to-one correspondence between noncrossing partitions and an interesting class of tree structures.
- **b)** Given $n$ and $k$, how many ways are there to make such a partition?

**► 4.** $[M38]$ (Conway and Coxeter.) A *frieze pattern* is an infinite array such as

$$\begin{array}{ccccccccccccccccccccccccccccccccc}
1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & \dots \\
& 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & \dots \\
5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & \dots \\
& 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & \dots \\
1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & \dots \\
& 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & \dots
\end{array}$$

in which the top and bottom rows consist entirely of $1$s, and each diamond of adjacent values $\begin{smallmatrix} & b & \\ a & & d \\ & c & \end{smallmatrix}$ satisfies $ad - bc = 1$. Find a one-to-one correspondence between $n$-node binary trees and $(n + 1)$-rowed frieze patterns of positive integers.
