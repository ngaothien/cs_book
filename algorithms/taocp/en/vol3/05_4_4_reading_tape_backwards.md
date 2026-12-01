<!-- [Vol. 3 | Book Page 299 | PDF Page 310] -->

### \*5.4.4. Reading Tape Backwards

Many magnetic tape units have the ability to read tape in the opposite direction from which it was written. The merging patterns we have encountered so far always write information onto tape in the "forward" direction, then rewind the tape, read it forwards, and rewind again. The tape files therefore behave as queues, operating in a first-in-first-out manner. Backwards reading allows us to eliminate both of these rewind operations: We write the tape forwards and read it backwards. In this case the files behave as stacks, since they are used in a last-in-first-out manner.

The balanced, polyphase, and cascade merge patterns can all be adapted to backward reading. The main difference is that *merging reverses the order of the runs* when we read backwards and write forwards. If two runs are in ascending order on tape, we can merge them while reading backwards, but this produces descending order. The descending runs produced in this way will subsequently become ascending on the next pass; so the merging algorithms must be capable of dealing with runs in either order. Programmer who are confronted with read-backwards for the first time often feel like they are standing on their heads!

As an example of backwards reading, consider the process of merging $8$ initial runs, using a *balanced* merge on four tapes. The operations can be summarized as follows:

| | T1 | T2 | T3 | T4 | |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Pass 1 | $A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1$ | — | — | Initial distribution |
| Pass 2 | — | — | $D_2 D_2$ | $D_2 D_2$ | Merge to T3 and T4 |
| Pass 3 | $A_4$ | $A_4$ | — | — | Merge to T1 and T2 |
| Pass 4 | — | — | $D_8$ | — | Final merge to T3 |

Here $A_r$ stands for a run of relative length $r$ that appears on tape in ascending order, if the tape is read forwards as in our previous examples; $D_r$ is the corresponding notation for a descending run of length $r$. During Pass 2 the ascending runs become descending: They appear to be descending in the input, since we are reading T1 and T2 backwards. Then the runs switch orientation again on Pass 3.

Notice that the process above finishes with the result on tape T3, in *descending* order. If this is bad (depending on whether the output is to be read

<!-- [Vol. 3 | Book Page 300 | PDF Page 311] -->

backwards, or to be dismounted and put away for future use), we could copy it to another tape, reversing the direction. A faster way would be to rewind T1 and T2 after Pass 3, producing $A_8$ during Pass 4. Still faster would be to start with eight *descending* runs during Pass 1, since this would interchange all the $A$'s and $D$'s. However, the balanced merge on $16$ initial runs would require the initial runs to be ascending; and we usually don't know in advance how many initial runs will be formed, so it is necessary to choose one consistent direction. Therefore the idea of rewinding after Pass 3 is probably best.

The *cascade* merge carries over in the same way. For example, consider sorting $14$ initial runs on four tapes:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Pass 1 | $A_1 A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1$ | — |
| Pass 2 | — | $D_1$ | $D_2 D_2$ | $D_3 D_3 D_3$ |
| Pass 3 | $A_6$ | $A_5$ | $A_3$ | — |
| Pass 4 | — | — | — | $D_{14}$ |

Again, we could produce $A_{14}$ instead of $D_{14}$, if we rewound T1, T2, T3 just before the final pass. This tableau illustrates a "pure" cascade merge, in the sense that all of the one-way merges have been performed explicitly. If we had suppressed the copying operations, as in Algorithm 5.4.3C, we would have been confronted with the situation
$$\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}c@{\qquad\qquad}c}
A_1 & \text{—} & D_2 D_2 & D_3 D_3 D_3
\end{array}$$
after Pass 2, and it would have been impossible to continue with a three-way merge since we cannot merge runs that are in opposite directions! The operation of copying T1 to T2 could be avoided if we rewound T1 and proceeded to read it forward during the next merge phase (while reading T3 and T4 backwards). But it would then be necessary to rewind T1 again after merging, so this trick trades one copy for two rewinds.

Thus the distribution method of Algorithm 5.4.3C does not work as efficiently for read-backwards as for read-forwards; the amount of time required jumps rather sharply every time the number of initial runs passes a "perfect" cascade distribution number. Another dispersion technique can be used to give a smoother transition between perfect cascade distributions (see exercise 17).

**Read-backward polyphase.** At first glance (and even at second and third glance), the polyphase merge scheme seems to be totally unfit for reading backwards. For example, suppose that we have $13$ initial runs and three tapes:

| | T1 | T2 | T3 |
| :--- | :---: | :---: | :---: |
| Phase 1 | $A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1 A_1 A_1 A_1 A_1$ | — |
| Phase 2 | — | $A_1 A_1 A_1$ | $D_2 D_2 D_2 D_2 D_2$ |

Now we're stuck; we could rewind either T2 or T3 and then read it forwards, while reading the other tape backwards, but this would jumble things up and we would have gained comparatively little by reading backwards.

<!-- [Vol. 3 | Book Page 301 | PDF Page 312] -->

An ingenious idea that saves the situation is to *alternate the direction of runs on each tape*. Then the merging can proceed in perfect synchronization:

| | T1 | T2 | T3 |
| :--- | :---: | :---: | :---: |
| Phase 1 | $A_1 D_1 A_1 D_1 A_1$ | $D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1$ | — |
| Phase 2 | — | $D_1 A_1 D_1$ | $D_2 A_2 D_2 A_2 D_2$ |
| Phase 3 | $A_3 D_3 A_3$ | — | $D_2 A_2$ |
| Phase 4 | $A_3$ | $D_5 A_5$ | — |
| Phase 5 | — | $D_5$ | $D_8$ |
| Phase 6 | $A_{13}$ | — | — |

This principle was mentioned briefly by R. L. Gilstad in his original article on polyphase merging, and he described it more fully in *CACM* **6** (1963), 220–223.

The $ADA\dots$ technique works properly for polyphase merging on *any* number of tapes; for we can show that the $A$'s and $D$'s will be properly synchronized at each phase, provided only that the initial distribution pass produces alternating $A$'s and $D$'s on each tape and that each tape ends with $A$ (or each tape ends with $D$): Since the last run written on the output file during one phase is in the opposite direction from the last runs used from the input files, the next phase always finds its runs in the proper orientation. Furthermore we have seen in exercise 5.4.2–13 that most of the perfect Fibonacci distributions call for an *odd* number of runs on one tape (the eventual output tape), and an *even* number of runs on each other tape. If T1 is designated as the final output tape, we can therefore guarantee that all tapes end with an $A$ run, if we start T1 with an $A$ and let the remaining tapes start with a $D$. A distribution method analogous to Algorithm 5.4.2D can be used, modified so that the distributions on each level have T1 as the final output tape. (We skip levels $1, T + 1, 2T + 1, \dots$, since they are the levels in which the initially empty tape is the final output tape.) For example, in the six-tape case, we can use the following distribution numbers in place of 5.4.2–(1):

$$\begin{array}{c@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}c}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{Total} & \begin{array}{c}\text{Final output}\\\text{will be on}\end{array} \\[6pt]
0 & 1 & 0 & 0 & 0 & 0 & 1 & \text{T1} \\
2 & 1 & 2 & 2 & 2 & 2 & 9 & \text{T1} \\
3 & 3 & 4 & 4 & 4 & 2 & 17 & \text{T1} \\
4 & 7 & 8 & 8 & 6 & 4 & 33 & \text{T1} \\
5 & 15 & 16 & 14 & 12 & 8 & 65 & \text{T1} \\
6 & 31 & 30 & 28 & 24 & 16 & 129 & \text{T1} \\
8 & 61 & 120 & 116 & 108 & 92 & 497 & \text{T1}
\end{array} \tag{1}$$

Thus, T1 always gets an odd number of runs, while T2 through T5 get the even numbers, in decreasing order for flexibility in dummy run assignment. Such a distribution has the advantage that the final output tape is known in advance, regardless of the number of initial runs that happen to be present. It turns out (see exercise 3) that the output will always appear in *ascending* order on T1 when this scheme is used.

<!-- [Vol. 3 | Book Page 302 | PDF Page 313] -->

Another way to handle the distribution for read-backward polyphase has been suggested by D. T. Goodwin and J. L. Venn [*CACM* **7** (1964), 315]. We can distribute runs almost as in Algorithm 5.4.2D, beginning with a $D$ run on each tape. When the input is exhausted, a dummy $A$ run is imagined to be at the beginning of the unique "odd" tape, unless a distribution with all odd numbers has been reached. Other dummies are imagined at the end of the tapes, or grouped into pairs in the middle. The question of optimum placement of dummy runs is analyzed in exercise 5 below.

**Optimum merge patterns.** So far we have been discussing various patterns for merging on tape, without asking for "best possible" methods. It appears to be quite difficult to determine the optimal patterns, especially in the read-forward case where the interaction of rewind time with merge time is hard to handle. On the other hand, when merging is done by reading backwards and writing forwards, all rewinding is essentially eliminated, and it is possible to get a fairly good characterization of optimal ways to merge. Richard M. Karp has introduced some very interesting approaches to this problem, and we shall conclude this section by discussing the theory he has developed.

In the first place we need a more satisfactory way to describe merging patterns, instead of the rather mysterious tape-content tableaux that have been used above. Karp has suggested two ways to do this, the *vector representation* and the *tree representation* of a merge pattern. Both forms of representation are useful in practice, so we shall describe them in turn.

The vector representation of a merge pattern consists of a sequence of "merge vectors" $y^{(m)}\dots y^{(1)}y^{(0)}$, each of which has $T$ components. The $i$th-last merge step is represented by $y^{(i)}$ in the following way:
$$y_j^{(i)} = \begin{cases}
+1, & \text{if tape number } j \text{ is an input to the merge;} \\
0, & \text{if tape number } j \text{ is not used in the merge;} \\
-1, & \text{if tape number } j \text{ gets the output of the merge.}
\end{cases} \tag{2}$$
Thus, exactly one component of $y^{(i)}$ is $-1$, and the other components are $0$s and $1$s. The final vector $y^{(0)}$ is special; it is a unit vector, having $1$ in position $j$ if the final sorted output appears on unit $j$, and $0$ elsewhere. These definitions imply that the vector sum
$$v^{(i)} = y^{(i)} + y^{(i-1)} + \dots + y^{(0)} \tag{3}$$
represents the distribution of runs on tape just before the $i$th-last merge step, with $v_j^{(i)}$ runs on tape $j$. In particular, $v^{(m)}$ tells how many runs the initial distribution pass places on each tape.

It may seem awkward to number these vectors backwards, with $y^{(m)}$ coming first and $y^{(0)}$ last, but this peculiar viewpoint turns out to be advantageous for developing the theory. One good way to search for an optimal method is to start with the sorted output and to imagine "unmerging" it to various tapes, then unmerging these, etc., considering the successive distributions $v^{(0)}, v^{(1)}, v^{(2)}, \dots$ in the reverse order from which they actually occur during the sorting process.

<!-- [Vol. 3 | Book Page 303 | PDF Page 314] -->

In fact that is essentially the approach we have taken already in our analysis of polyphase and cascade merging.

The three merge patterns described in tabular form earlier in this section have the following vector representations:

$$\begin{array}{l@{\qquad}l@{\qquad}l}
\text{Balanced } (T = 4, S = 8) & \text{Cascade } (T = 4, S = 14) & \text{Polyphase } (T = 3, S = 13) \\[4pt]
\begin{aligned}
v^{(7)} &= (\phantom{+}4,\phantom{+}4,\phantom{+}0,\phantom{+}0) \\
y^{(7)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(6)} &= (+1,+1,\phantom{+}0,-1) \\
y^{(5)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(4)} &= (+1,+1,\phantom{+}0,-1) \\
y^{(3)} &= (-1,\phantom{+}0,+1,+1) \\
y^{(2)} &= (\phantom{+}0,-1,+1,+1) \\
y^{(1)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(0)} &= (\phantom{+}0,\phantom{+}0,\phantom{+}1,\phantom{+}0) \\
\\
\\
\\
\\
\end{aligned} &
\begin{aligned}
v^{(10)} &= (\phantom{+}6,\phantom{+}5,\phantom{+}3,\phantom{+}0) \\
y^{(10)} &= (+1,+1,+1,-1) \\
y^{(9)} &= (+1,+1,+1,-1) \\
y^{(8)} &= (+1,+1,+1,-1) \\
y^{(7)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(6)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(5)} &= (+1,-1,\phantom{+}0,\phantom{+}0) \\
y^{(4)} &= (-1,+1,+1,+1) \\
y^{(3)} &= (\phantom{+}0,-1,+1,+1) \\
y^{(2)} &= (\phantom{+}0,\phantom{+}0,-1,+1) \\
y^{(1)} &= (+1,+1,+1,-1) \\
y^{(0)} &= (\phantom{+}0,\phantom{+}0,\phantom{+}0,\phantom{+}1) \\
\\
\end{aligned} &
\begin{aligned}
v^{(12)} &= (\phantom{+}5,\phantom{+}8,\phantom{+}0) \\
y^{(12)} &= (+1,+1,-1) \\
y^{(11)} &= (+1,+1,-1) \\
y^{(10)} &= (+1,+1,-1) \\
y^{(9)} &= (+1,+1,-1) \\
y^{(8)} &= (+1,+1,-1) \\
y^{(7)} &= (-1,+1,+1) \\
y^{(6)} &= (-1,+1,+1) \\
y^{(5)} &= (-1,+1,+1) \\
y^{(4)} &= (+1,-1,+1) \\
y^{(3)} &= (+1,-1,+1) \\
y^{(2)} &= (+1,+1,-1) \\
y^{(1)} &= (-1,+1,+1) \\
y^{(0)} &= (\phantom{+}1,\phantom{+}0,\phantom{+}0)
\end{aligned}
\end{array}$$

Every merge pattern obviously has a vector representation. Conversely, it is easy to see that the sequence of vectors $y^{(m)}\dots y^{(1)}y^{(0)}$ corresponds to an actual merge pattern if and only if the following three conditions are satisfied:
- **i)** $y^{(0)}$ is a unit vector.
- **ii)** $y^{(i)}$ has exactly one component equal to $-1$, all other components equal to $0$ or $+1$, for $m \ge i \ge 1$.
- **iii)** All components of $y^{(i)} + \dots + y^{(1)} + y^{(0)}$ are nonnegative, for $m \ge i \ge 1$.

The tree representation of a merge pattern gives another picture of the same information. We construct a tree with one external leaf node for each initial run, and one internal node for each run that is merged, in such a way that the descendants of each internal node are the runs from which it was fabricated. Each internal node is labeled with the step number on which the corresponding run was formed, numbering steps backwards as in the vector representation; furthermore, the line just above each node is labeled with the name of the tape on which that run appears. For example, the three merge patterns above have the tree representations depicted in Fig. 76, if we call the tapes $A, B, C, D$ instead of T1, T2, T3, T4.

This representation displays many of the relevant properties of the merge pattern in convenient form; for example, if the run on level $0$ of the tree (the root) is to be ascending, then the runs on level $1$ must be descending, those on level $2$ must be ascending, etc.; an initial run is ascending if and only if the corresponding external node is on an even-numbered level. Furthermore the total number of initial runs processed during the merging (not including the initial distribution) is exactly equal to the *external path length* of the tree, since each initial run on level $k$ is processed exactly $k$ times.

<!-- [Vol. 3 | Book Page 304 | PDF Page 315] -->

![Fig. 76. Tree representations of three merge patterns.](../../assets/vol3/fig76_tree_representations.png)

**Fig. 76.** Tree representations of three merge patterns.

Every merge pattern has a tree representation, but not every tree defines a merge pattern. A tree whose internal nodes have been labeled with the numbers $1$ through $m$, and whose lines have been labeled with tape names, represents a valid read-backward merge pattern if and only if
- **a)** no two lines adjacent to the same internal node have the same tape name;
- **b)** if $i > j$, and if $A$ is a tape name, the tree does not contain the configuration

  ![Configuration b](../../assets/vol3/fig_p304_cond_b.png)

- **c)** if $i < j < k < l$, and if $A$ is a tape name, the tree does not contain

  ![Configuration (4)](../../assets/vol3/fig_p304_eq4.png)

<!-- [Vol. 3 | Book Page 305 | PDF Page 316] -->

Condition (a) is self-evident, since the input and output tapes in a merge must be distinct; similarly, (b) is obvious. The "no crossover" condition (c) mirrors the last-in-first-out restriction that characterizes read-backward operations on tape: The run formed at step $k$ must be removed before any runs formed previously on that same tape; hence the configurations in (4) are impossible. It is not difficult to verify that any labeled tree satisfying conditions (a), (b), (c) does indeed correspond to a read-backward merge pattern.

If there are $T$ tape units, condition (a) implies that the degree of each internal node is $T - 1$ or less. It is not always possible to attach suitable labels to all such trees; for example, when $T = 3$ there is no merge pattern whose tree has the shape

![Tree shape (5)](../../assets/vol3/fig_p305_eq5.png)

This shape would lead to an optimal merge pattern if we could attach step numbers and tape names in a suitable way, since it is the only way to achieve the minimum external path length in a tree having four external nodes. But there is essentially only one way to do the labeling according to conditions (a) and (b), because of the symmetries of the diagram, namely,

![Labeled tree (6)](../../assets/vol3/fig_p305_eq6.png)

and this violates condition (c). A shape that *can* be labeled according to the conditions above, using at most $T$ tape names, is called a *$T$-lifo* tree.

Another way to characterize all labeled trees that can arise from merge patterns is to consider how all such trees can be "grown." Start with some tape name, say $A$, and with the seedling

![Seedling](../../assets/vol3/fig_p305_seedling.png)

Step number $i$ in the tree's growth consists of choosing distinct tape names $B, B_1, B_2, \dots, B_k$, and changing the *most recently formed* external node corre-

<!-- [Vol. 3 | Book Page 306 | PDF Page 317] -->

sponding to $B$

![Growth step (7)](../../assets/vol3/fig_p306_eq7.png)

This "last formed, first grown on" rule explains how the tree representation can be constructed directly from the vector representation.

The determination of strictly optimum $T$-tape merge patterns—that is, of $T$-lifo trees whose path length is minimum for a given number of external nodes—seems to be quite difficult. For example, the following nonobvious pattern turns out to be an optimum way to merge seven initial runs on four tapes, reading backwards:

![Optimum 4-tape 7-run pattern (8)](../../assets/vol3/fig_p306_eq8.png)

A one-way merge is actually necessary to achieve the optimum! (See exercise 8.) On the other hand, it is not so difficult to give constructions that are *asymptotically* optimal, for any fixed $T$.

Let $K_T(n)$ be the minimum external path length achievable in a $T$-lifo tree with $n$ external nodes. From the theory developed in Section 2.3.4.5, it is not difficult to prove that
$$K_T(n) \ge nq - \bigl\lfloor\bigl((T - 1)^q - n\bigr)/(T - 2)\bigr\rfloor, \qquad q = \lceil \log_{T-1} n \rceil, \tag{9}$$
since this is the minimum external path length of *any* tree with $n$ external nodes and all nodes of degree $< T$. At the present time comparatively few values of $K_T(n)$ are known explicitly. Here are some upper bounds that are probably exact:
$$\begin{array}{r@{\;=\;}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[3pt]
K_3(n) \le{} \llap{0} & 0 & 2 & 5 & 9 & 12 & 16 & 21 & 25 & 30 & 34 & 39 & 45 & 50 & 56 & 61 \\
K_4(n) \le{} \llap{0} & 0 & 2 & 3 & 6 & 8 & 11 & 14 & 17 & 20 & 24 & 27 & 31 & 33 & 37 & 40
\end{array} \tag{10}$$

Karp discovered that *any* tree whose internal nodes have degrees $< T$ is *almost* $T$-lifo, in the sense that it can be made $T$-lifo by changing some of the external nodes to one-way merges. In fact, the construction of a suitable labeling is fairly simple. Let $A$ be a particular tape name, and proceed as follows:

<!-- [Vol. 3 | Book Page 307 | PDF Page 318] -->

**Step 1.** Attach tape names to the lines of the tree diagram, in any manner consistent with condition (a) above, provided that the special name $A$ is used only in the leftmost line of a branch.

**Step 2.** Replace each external node of the form

![Step 2 replacement](../../assets/vol3/fig_p307_step2.png)

whenever $B \ne A$.

**Step 3.** Number the internal nodes of the tree in *preorder*. The result will be a labeling satisfying conditions (a), (b), and (c).

For example, if we start with the tree

![Tree (11)](../../assets/vol3/fig_p307_eq11.png)

and three tapes, this procedure might assign labels as follows:

![Labeled tree (12)](../../assets/vol3/fig_p307_eq12.png)

It is not difficult to verify that Karp's construction satisfies the "last formed, first grown on" discipline, because of the nature of preorder (see exercise 12).

The result of this construction is a merge pattern for which all of the initial runs appear on tape $A$. This suggests the following distribution and sorting scheme, which we may call the *preorder merge*:

<!-- [Vol. 3 | Book Page 308 | PDF Page 319] -->

- **P1.** Distribute initial runs onto Tape A until the input is exhausted. Let $S$ be the total number of initial runs.
- **P2.** Carry out the construction above, using a minimum-path-length $(T - 1)$-ary tree with $S$ external nodes, obtaining a $T$-lifo tree whose external path length is within $S$ of the lower bound in (9).
- **P3.** Merge the runs according to this pattern. $\blacksquare$

This scheme will produce its output on any desired tape. But *it has one serious flaw*—does the reader see what will go wrong? The problem is that the merge pattern requires some of the runs initially on tape $A$ to be ascending, and some to be descending, depending on whether the corresponding external node appears on an odd or an even level. This problem can be resolved without knowing $S$ in advance, by copying runs that should be descending onto an auxiliary tape or tapes, just before they are needed. Then the total amount of processing, in terms of initial run lengths, comes to
$$S\log_{T-1} S + O(S). \tag{13}$$

Thus the preorder merge is definitely better than polyphase or cascade, as $S \to \infty$; indeed, it is asymptotically *optimum*, since (9) shows that $S\log_{T-1} S + O(S)$ is the best we could ever hope to achieve on $T$ tapes. On the other hand, for the comparatively small values of $S$ that usually arise in practice, the preorder merge is rather inefficient; polyphase or cascade methods are simpler and faster, when $S$ is reasonably small. Perhaps it will be possible to invent a simple distribution-and-merge scheme that is competitive with polyphase and cascade for small $S$, and that is asymptotically optimum for large $S$.

The second set of exercises below shows how Karp has formulated the question of *read-forward* merging in a similar way. The theory turns out to be rather more complicated in this case, although some very interesting results have been discovered.

### EXERCISES — First Set

**1.** $[17]$ It is often convenient, during read-forward merging, to mark the end of each run on tape by including an artificial sentinel record whose key is $+\infty$. How should this practice be modified, when reading backwards?

**2.** $[20]$ Will the columns of an array like (1) always be nondecreasing, or is there a chance that we will have to "subtract" runs from some tape as we go from one level to the next?

**3.** $► [20]$ Prove that when read-backward polyphase merging is used with the perfect distributions of (1), we will always obtain an $A$ run on tape T1 when sorting is complete, if T1 originally starts with $ADA\dots$ and T2 through T5 start with $DAD\dots\,$.

**4.** $[M22]$ Is it a good idea to do read-backward polyphase merging after distributing all runs in *ascending* order, imagining all the $D$ positions to be initially filled with dummies?

**5.** $► [23]$ What formulas for the strings of merge numbers replace (8), (9), (10), and (11) of Section 5.4.2, when read-backward polyphase merging is used? Show the

<!-- [Vol. 3 | Book Page 309 | PDF Page 320] -->

merge numbers for the fifth level distribution on six tapes, by drawing a diagram like Fig. 71(a).

**6.** $[07]$ What is the vector representation of the merge pattern whose tree representation is (8)?

**7.** $[16]$ Draw the tree representation for the read-backward merge pattern defined by the following sequence of vectors:
$$\begin{aligned}
v^{(33)} &= (\;20,\phantom{+}9,\phantom{+}5) & y^{(16)} &= (+1,+1,-1) \\
y^{(33)} &= (+1,-1,+1) & y^{(15)} &= (+1,+1,-1) \\
y^{(32)} &= (+1,+1,-1) & y^{(14)} &= (+1,-1,+1) \\
y^{(31)} &= (+1,+1,-1) & y^{(13)} &= (+1,-1,+1) \\
y^{(30)} &= (+1,+1,-1) & y^{(12)} &= (-1,+1,+1) \\
y^{(29)} &= (+1,-1,+1) & y^{(11)} &= (+1,+1,-1) \\
y^{(28)} &= (-1,+1,+1) & y^{(10)} &= (+1,+1,-1) \\
y^{(27)} &= (+1,-1,+1) & y^{(9)} &= (+1,-1,+1) \\
y^{(26)} &= (+1,-1,+1) & y^{(8)} &= (+1,+1,-1) \\
y^{(25)} &= (+1,+1,-1) & y^{(7)} &= (+1,+1,-1) \\
y^{(24)} &= (+1,-1,+1) & y^{(6)} &= (+1,+1,-1) \\
y^{(23)} &= (+1,-1,+1) & y^{(5)} &= (-1,+1,+1) \\
y^{(22)} &= (+1,-1,+1) & y^{(4)} &= (+1,-1,+1) \\
y^{(21)} &= (-1,+1,+1) & y^{(3)} &= (-1,+1,+1) \\
y^{(20)} &= (+1,+1,-1) & y^{(2)} &= (+1,-1,+1) \\
y^{(19)} &= (-1,+1,+1) & y^{(1)} &= (-1,+1,+1) \\
y^{(18)} &= (+1,+1,-1) & y^{(0)} &= (\phantom{+}1,\phantom{+}0,\phantom{+}0) \\
y^{(17)} &= (+1,+1,-1) & &
\end{aligned}$$

**8.** $[23]$ Prove that (8) is an optimum way to merge, reading backwards, when $S = 7$ and $T = 4$, and that all methods that avoid one-way merging are inferior.

**9.** $[M22]$ Prove the lower bound (9).

**10.** $[41]$ Prepare a table of the exact values of $K_T(n)$, using a computer.

**11.** $► [20]$ True or false: Any read-backward merge pattern that uses nothing but $(T - 1)$-way merging must always have the runs alternating $ADAD\dots$ on each tape; it will not work if two adjacent runs appear in the same order.

**12.** $[22]$ Prove that Karp's preorder construction always yields a labeled tree satisfying conditions (a), (b), and (c).

**13.** $[16]$ Make (12) more efficient, by removing as many of the one-way merges as possible so that preorder still gives a valid labeling of the internal nodes.

**14.** $[40]$ Devise an algorithm that carries out the preorder merge without explicitly representing the tree in steps P2 and P3, using only $O(\log S)$ words of memory to control the merging pattern.

**15.** $[M39]$ Karp's preorder construction in the text yields trees with one-way merges at several terminal nodes. Prove that when $T = 3$ it is possible to construct asymptotically optimal $3$-lifo trees in which two-way merging is used throughout.

In other words, let $\hat{K}_T(n)$ be the minimum external path length over all $T$-lifo trees with $n$ external nodes, such that every internal node has degree $T - 1$. Prove that $\hat{K}_3(n) = n\lg n + O(n)$.

**16.** $[M46]$ In the notation of exercise 15, is $\hat{K}_T(n) = n\log_{T-1} n + O(n)$ for *all* $T \ge 3$, when $n \equiv 1 \pmod{T - 2}$?

<!-- [Vol. 3 | Book Page 310 | PDF Page 321] -->

**17.** $► [28]$ (Richard D. Pratt.) To achieve ascending order in a read-backward cascade merge, we could insist on an *even* number of merging passes; this suggests a technique of initial distribution that is somewhat different from Algorithm 5.4.3C.
- **a)** Change 5.4.3–(1) so that it shows only the perfect distributions that require an even number of merging passes.
- **b)** Design an initial distribution scheme that interpolates between these perfect distributions. (Thus, if the number of initial runs falls between perfect distributions, it is desirable to merge some, but not all, of the runs twice, in order to reach a perfect distribution.)

**18.** $► [M38]$ Suppose that $T$ tape units are available, for some $T \ge 3$, and that T1 contains $N$ records while the remaining tapes are empty. Is it possible to reverse the order of the records on T1 in fewer than $\Omega(N\log N)$ steps, *without* reading backwards? (The operation is, of course, trivial if backwards reading is allowed.) See exercise 5.2.5–14 for a class of such algorithms that *do* require order $N\log N$ steps.

### EXERCISES — Second Set

The following exercises develop the theory of tape merging on read-forward tapes; in this case each tape acts as a queue instead of as a stack. A merge pattern can be represented as a sequence of vectors $y^{(m)}\dots y^{(1)}y^{(0)}$ exactly as in the text, but when we convert the vector representation to a tree representation we change "last formed, first grown on" to "*first* formed, first grown on." Thus the invalid configurations (4) would be changed to

![Configuration (4')](../../assets/vol3/fig_p310_eq4prime.png)

A tree that can be labeled so as to represent a read-forward merge on $T$ tapes is called *$T$-fifo*, analogous to the term "$T$-lifo" in the read-backward case.

When tapes can be read backwards, they make very good stacks. But unfortunately they don't make very good general-purpose queues. If we randomly write and read, in a first-in-first-out manner, we waste a lot of time moving from one part of the tape to another. Even worse, we will soon run off the end of the tape! We run into the same problem as the queue overrunning memory in 2.2.2–(4) and (5), but the solution in 2.2.2–(6) and (7) doesn't apply to tapes since they aren't circular loops. Therefore we shall call a tree *strongly $T$-fifo* if it can be labeled so that the corresponding merge pattern makes each tape follow the special queue discipline "write, rewind, read all, rewind; write, rewind, read all, rewind; etc."

**19.** $► [22]$ (R. M. Karp.) Find a binary tree that is not $3$-fifo.

**20.** $► [22]$ Formulate the condition "strongly $T$-fifo" in terms of a fairly simple rule about invalid configurations of tape labels, analogous to $(4')$.

**21.** $[18]$ Draw the tree representation for the read-forwards merge pattern defined by the vectors in exercise 7. Is this tree strongly $3$-fifo?

**22.** $[28]$ (R. M. Karp.) Show that the tree representations for polyphase and cascade merging with perfect distributions are exactly the same for both the read-backward and the read-forward case, except for the numbers that label the internal nodes. Find a larger class of vector representations of merging patterns for which this is true.

<!-- [Vol. 3 | Book Page 311 | PDF Page 322] -->

**23.** $[24]$ (R. M. Karp.) Let us say that a segment $y^{(q)}\dots y^{(r)}$ of a merge pattern is a *stage* if no output tape is subsequently used as an input tape—that is, if there do not exist $i, j, k$ with $q \ge i > k \ge r$, $y_j^{(i)} = -1$, and $y_j^{(k)} = +1$. The purpose of this exercise is to prove that *cascade merge minimizes the number of stages*, over all merge patterns having the same number of tapes and initial runs.

It is convenient to define some notation. Let us write $v \to w$ if $v$ and $w$ are $T$-vectors such that $w$ reduces to $v$ in the first stage of some merge pattern. (Thus there is a merge pattern $y^{(m)}\dots y^{(0)}$ such that $y^{(m)}\dots y^{(l+1)}$ is a stage, $w = y^{(m)} + \dots + y^{(0)}$, and $v = y^{(l)} + \dots + y^{(0)}$.) Let us write $v \preceq w$ if $v$ and $w$ are $T$-vectors such that the sum of the largest $k$ elements of $v$ is $\le$ the sum of the largest $k$ elements of $w$, for $1 \le k \le T$. Thus, for example, $(2, 1, 2, 2, 2, 1) \preceq (1, 2, 3, 0, 3, 1)$, since $2 \le 3$, $2 + 2 \le 3 + 3$, $\dots$, $2 + 2 + 2 + 2 + 1 + 1 \le 3 + 3 + 2 + 1 + 1 + 0$. Finally, if $v = (v_1, \dots, v_T)$, let $C(v) = (s_T, s_{T-2}, s_{T-3}, \dots, s_1, 0)$ where $s_k$ is the sum of the largest $k$ elements of $v$.
- **a)** Prove that $v \to C(v)$.
- **b)** Prove that $v \preceq w$ implies $C(v) \preceq C(w)$.
- **c)** Assuming the result of exercise 24, prove that cascade merge minimizes the number of stages.

**24.** $[M35]$ In the notation of exercise 23, prove that $v \to w$ implies $w \preceq C(v)$.

**25.** $[M36]$ (R. M. Karp.) Let us say that a segment $y^{(q)}\dots y^{(r)}$ of a merge pattern is a *phase* if no tape is used both for input and for output—that is, if there do not exist $i, j, k$ with $q \ge i \ge r$, $q \ge k \ge r$, $y_j^{(i)} = +1$, and $y_j^{(k)} = -1$. The purpose of this exercise is to investigate merge patterns that minimize the number of phases. We shall write $v \Rightarrow w$ if $w$ can be reduced to $v$ in one phase (a similar notation was introduced in exercise 23); and we let
$$D_k(v) = (s_k + t_{k+1},\; s_k + t_{k+2},\; \dots,\; s_k + t_T,\; 0,\; \dots,\; 0),$$
where $t_j$ denotes the $j$th largest element of $v$ and $s_k = t_1 + \dots + t_k$.
- **a)** Prove that $v \Rightarrow D_k(v)$ for $1 \le k < T$.
- **b)** Prove that $v \preceq w$ implies $D_k(v) \preceq D_k(w)$, for $1 \le k < T$.
- **c)** Prove that $v \Rightarrow w$ implies $w \preceq D_k(v)$, for some $k$, $1 \le k < T$.
- **d)** Consequently, a merge pattern that sorts the maximum number of initial runs on $T$ tapes in $q$ phases can be represented by a sequence of integers $k_1\,k_2\dots k_q$, such that the initial distribution is $D_{k_q}(\dots(D_{k_2}(D_{k_1}(u)))\dots)$, where $u = (1, 0, \dots, 0)$. This minimum-phase strategy has a strongly $T$-fifo representation, and it also belongs to the class of patterns in exercise 22. When $T = 3$ it is the *polyphase* merge, and for $T = 4, 5, 6, 7$ it is a variation of the *balanced* merge.

**26.** $[M46]$ (R. M. Karp.) Is the optimum sequence $k_1\,k_2\dots k_q$ mentioned in exercise 25 equal to $1\,\lceil T/2 \rceil\,\lfloor T/2 \rfloor\,\lceil T/2 \rceil\,\lfloor T/2 \rfloor\dots$, for all $T \ge 4$ and all sufficiently large $q$?
