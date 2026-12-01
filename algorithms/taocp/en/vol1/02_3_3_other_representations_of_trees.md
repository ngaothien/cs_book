<!-- [Vol. 1 | Book Page 348 | PDF Page 364] -->

### 2.3.3. Other Representations of Trees

There are many ways to represent tree structures inside a computer besides the `LLINK`–`RLINK` (left child–right sibling) method given in the previous section. As usual, the proper choice of representation depends heavily on what kind of operations we want to perform on the trees. In this section we will consider a few of the tree representation methods that have proved to be especially useful.

First we can use *sequential* memory techniques. As in the case of linear lists, this mode of allocation is most suitable when we want a compact representation of a tree structure that is not going to be subject to radical dynamic changes in size or shape during program execution. There are many situations in which we need essentially constant tables of tree structures for reference within a program, and the desired form of these trees in memory depends on the way in which the tables are to be examined.

The most common sequential representation of trees (and forests) corresponds essentially to the omission of `LLINK` fields, by using consecutive addressing

<!-- [Vol. 1 | Book Page 349 | PDF Page 365] -->

instead. For example, let us look again at the forest

$$(A(B, C(K)),\, D(E(H), F(J), G)) \tag{1}$$

considered in the previous section, which has the tree diagrams

![Eq. (2): Tree diagrams for forest (1).](../../assets/vol1/fig_02_03_03_eq02.png)

$$\tag{2}$$

The *preorder sequential representation* has the nodes appearing in preorder, with the fields `INFO`, `RLINK`, and `LTAG` in each node:

![Eq. (3): Preorder sequential representation.](../../assets/vol1/fig_02_03_03_eq03.png)

$$\tag{3}$$

Here nonnull `RLINK`s have been indicated by arrows, and $\text{`LTAG`} = 1$ (for terminal nodes) is indicated by "$\rfloor$". `LLINK` is unnecessary, since it would either be null or it would point to the next item in sequence. It is instructive to compare $(1)$ with $(3)$.

This representation has several interesting properties. In the first place, all subtrees of a node appear immediately after that node, so that all subtrees within the original forest appear in consecutive blocks. [Compare this with the "nested parentheses" in $(1)$ and in Fig. 20(b).] In the second place, notice that the `RLINK` arrows never cross each other in $(3)$; this will be true in general, for in a binary tree all nodes between `X` and `RLINK(X)` in preorder lie in the left subtree of `X`, hence no outward arrows will emerge from that part of the tree. In the third place, we may observe that the `LTAG` field, which indicates whether a node is terminal or not, is redundant, since "$\rfloor$" occurs only at the end of the forest and just *preceding* every downward pointing arrow.

Indeed, these remarks show that the `RLINK` field itself is almost redundant; all we really need to represent the structure is `RTAG` and `LTAG`. Thus it is possible to deduce $(3)$ from much less data:

![Eq. (4): Preorder representation using only RTAG, INFO, and LTAG.](../../assets/vol1/fig_02_03_03_eq04.png)

$$\tag{4}$$

As we scan $(4)$ from left to right, the positions with $\text{`RTAG`} \ne \text{"}\rceil\text{"}$ correspond to nonnull `RLINK`s that must be filled in. Each time we pass an item with $\text{`LTAG`} = \text{"}\rfloor\text{"}$, we should complete the most recent instance of an incomplete `RLINK`. (The locations of incomplete `RLINK`s can therefore be kept on a stack.) We have essentially proved Theorem 2.3.1A again.

The fact that `RLINK` or `LTAG` is redundant in $(3)$ is of little or no help to us unless we are scanning the entire forest sequentially, since extra computation is required to deduce the missing information. Therefore we often need all of

<!-- [Vol. 1 | Book Page 350 | PDF Page 366] -->

the data in $(3)$. However, there is evidently some wasted space, since more than half of the `RLINK` fields are equal to $\Lambda$ for this particular forest. There are two common ways to make use of the wasted space:

1) Fill the `RLINK` of each node with the address following the subtree below that node. The field is now often called "`SCOPE`" instead of `RLINK`, since it indicates the right boundary of the "influence" (descendants) of each node. Instead of $(3)$, we would have

![Eq. (5): Preorder sequential representation with SCOPE links.](../../assets/vol1/fig_02_03_03_eq05.png)

$$\tag{5}$$

The arrows still do not cross each other. Furthermore, $\text{`LTAG(X)`} = \text{"}\rfloor\text{"}$ is characterized by the condition $\text{`SCOPE(X)`} = \text{`X`} + c$, where $c$ is the number of words per node. One example of the use of this `SCOPE` idea appears in exercise 2.4–12.

2) Decrease the size of each node by removing the `RLINK` field, and add special "link" nodes just before nodes that formerly had a nonnull `RLINK`:

![Eq. (6): Preorder representation with special link nodes.](../../assets/vol1/fig_02_03_03_eq06.png)

$$\tag{6}$$

Here "$*$" indicates the special link nodes, whose `INFO` somehow characterizes them as links pointing as shown by the arrows. If the `INFO` and `RLINK` fields of $(3)$ occupy roughly the same amount of space, the net effect of the change to $(6)$ is to consume less memory, since the number of "$*$" nodes is always less than the number of non-"$*$" nodes. Representation $(6)$ is somewhat analogous to a sequence of instructions in a one-address computer like `MIX`, with the "$*$" nodes corresponding to conditional jump instructions.

Another sequential representation analogous to $(3)$ may be devised by omitting `RLINK`s instead of `LLINK`s. In this case we list the nodes of the forest in a new order that may be called *family order* since the members of each family appear together. Family order for any forest may be defined recursively as follows:

- Visit the root of the first tree.
- Traverse the remaining trees (in family order).
- Traverse the subtrees of the root of the first tree (in family order).

(Compare this with the definitions of preorder and postorder in the previous section. Family order is identical with the reverse of postorder in the corresponding binary tree.)

The *family order sequential representation* of the trees $(2)$ is

![Eq. (7): Family order sequential representation.](../../assets/vol1/fig_02_03_03_eq07.png)

$$\tag{7}$$

In this case the `RTAG` entries serve to delimit the families. Family order begins by listing the roots of all trees in the forest, then continues by listing individual families, successively choosing the family of the most recently appearing node whose family has not yet been listed. It follows that the `LLINK` arrows will

<!-- [Vol. 1 | Book Page 351 | PDF Page 367] -->

never cross; and the other properties of preorder representation carry over in a similar way.

Instead of using family order, we could also simply list the nodes from left to right, one level at a time. This is called "level order" [see G. Salton, *CACM* **5** (1962), 103–114], and the *level order sequential representation* of $(2)$ is

![Eq. (8): Level order sequential representation.](../../assets/vol1/fig_02_03_03_eq08.png)

$$\tag{8}$$

This is like $(7)$, but the families are chosen in first-in-first-out fashion rather than last-in-first-out. Either $(7)$ or $(8)$ may be regarded as a natural analog, for trees, of the sequential representation of linear lists.

The reader will easily see how to design algorithms that traverse and analyze trees represented sequentially as above, since the `LLINK` and `RLINK` information is essentially available just as though we had a fully linked tree structure.

Another sequential method, called *postorder with degrees*, is somewhat different from the techniques above. We list the nodes in postorder and give the degree of each node instead of links:

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DEGREE`} & 0 & 0 & 1 & 2 & 0 & 1 & 0 & 1 & 0 & 3 \\
\text{`INFO`} & B & K & C & A & H & E & J & F & G & D
\end{array} \tag{9}$$

For a proof that this is sufficient to characterize the tree structure, see exercise 2.3.2–10. This order is useful for the "bottom-up" evaluation of functions defined on the nodes of a tree, as in the following algorithm.

**Algorithm F** (*Evaluate a locally defined function in a tree*). Suppose $f$ is a function of the nodes of a tree, such that the value of $f$ at a node $x$ depends only on $x$ and the values of $f$ on the children of $x$. The following algorithm, using an auxiliary stack, evaluates $f$ at each node of a nonempty forest.

- **F1.** [Initialize.] Set the stack empty, and let `P` point to the first node of the forest in postorder.
- **F2.** [Evaluate $f$.] Set $d \leftarrow \text{`DEGREE(P)`}$. (The first time this step is reached, $d$ will be zero. In general, when we get to this point, it will always be true that the top $d$ items of the stack are $f(x_d), \dots, f(x_1)$ — from the top of the stack downward — where $x_1, \dots, x_d$ are the children of `NODE(P)` from left to right.) Evaluate $f(\text{`NODE(P)`})$, using the values of $f(x_d), \dots, f(x_1)$ found on the stack.
- **F3.** [Update the stack.] Remove the top $d$ items of the stack; then put the value $f(\text{`NODE(P)`})$ on top of the stack.
- **F4.** [Advance.] If `P` is the last node in postorder, terminate the algorithm. (The stack will then contain $f(\text{root}(T_m)), \dots, f(\text{root}(T_1))$, from top to bottom, where $T_1, \dots, T_m$ are the trees of the given forest.) Otherwise set `P` to its successor in postorder (this would be simply $\text{`P`} \leftarrow \text{`P`} + 1$ in the representation $(9)$), and return to step F2. $\blacksquare$

<!-- [Vol. 1 | Book Page 352 | PDF Page 368] -->

The validity of Algorithm F follows by induction on the size of the trees processed (see exercise 16). This algorithm bears a striking similarity to the differentiation procedure of the previous section (Algorithm 2.3.2D), which evaluates a function of a closely related type; see exercise 3. The same idea is used in many interpretive routines in connection with the evaluation of arithmetic expressions in postfix notation; we will return to this topic in Chapter 8. See also exercise 17, which gives another important procedure similar to Algorithm F.

Thus we have seen various sequential representations of trees and forests. There are also a number of *linked* forms of representation, which we shall now consider.

The first idea is related to the transformation that takes $(3)$ into $(6)$: We remove the `INFO` fields from all nonterminal nodes and put this information as a new terminal node below the previous node. For example, the trees $(2)$ would become

![Eq. (10): Trees with INFO moved to terminal nodes.](../../assets/vol1/fig_02_03_03_eq10.png)

$$\tag{10}$$

This new form shows that we may assume (without loss of generality) that all `INFO` in a tree structure appears in its terminal nodes. Therefore in the natural binary tree representation of Section 2.3.2, the `LLINK` and `INFO` fields are mutually exclusive and they can share the same field in each node. A node might have the fields

![One-word node format sharing LLINK and INFO.](../../assets/vol1/fig_02_03_03_node1.png)

where the sign `LTAG` tells whether the second field is a link or not. (Compare this representation with, for example, the two-word format of $(10)$ in Section 2.3.2.) By cutting `INFO` down from 6 bytes to 3, we can fit each node into one word. However, notice that there are now 15 nodes instead of 10; the forest $(10)$ takes 15 words of memory while $(2)$ takes 20, yet the latter has 60 bytes of `INFO` compared to 30 in the other. There is no real gain in memory space in $(10)$ unless the excess `INFO` space was going to waste; the `LLINK`s replaced in $(10)$ are removed at the expense of about the same number of new `RLINK`s in the added nodes. Precise details of the differences between the two representations are discussed in exercise 4.

In the standard binary tree representation of a tree, the `LLINK` field might be more accurately called the `LCHILD` field, since it points from a parent node to its leftmost child. The leftmost child is usually the "youngest" of the children in the tree, since it is easier to insert a node at the left of a family than at the right; so the abbreviation `LCHILD` may also be thought of as the "last child" or "least child."

<!-- [Vol. 1 | Book Page 353 | PDF Page 369] -->

Many applications of tree structures require rather frequent references upward in the tree as well as downward. A threaded tree gives us the ability to go upward, but not with great speed; we can sometimes do better if we have a third link, `PARENT`, in each node. This leads to a *triply linked tree*, where each node has `LCHILD`, `RLINK`, and `PARENT` links. Figure 26 shows a triply linked tree representation of $(2)$. For an example of the use of triply linked trees, see Section 2.4.

![Fig. 26. A triply linked tree.](../../assets/vol1/fig_02_03_03_26.png)

It is clear that the `PARENT` link all by itself is enough to specify any *oriented* tree (or forest) completely. For we can draw the diagram of the tree if we know all the upward links. Every node except the root has just one parent, but there may be several children; so it is simpler to give upward links than downward ones. Why then haven't we considered upward links much earlier in our discussion? The answer, of course, is that upward links by themselves are hardly adequate in most situations, since it is very difficult to tell quickly if a node is terminal or not, or to locate any of its children, etc. There is, however, a very important application in which upward links are sufficient by themselves: We now turn to a brief study of an elegant algorithm for dealing with equivalence relations, due to M. J. Fischer and B. A. Galler.

An *equivalence relation* "$\equiv$" is a relation between the elements of a set of objects $S$ satisfying the following three properties for any objects $x$, $y$, and $z$ (not necessarily distinct) in $S$:

- **i)** If $x \equiv y$ and $y \equiv z$, then $x \equiv z$. (Transitivity.)
- **ii)** If $x \equiv y$, then $y \equiv x$. (Symmetry.)
- **iii)** $x \equiv x$. (Reflexivity.)

(Compare this with the definition of a partial ordering relation in Section 2.2.3; equivalence relations are quite different from partial orderings, in spite of the fact that two of the three defining properties are the same.) Examples of equivalence relations are the relation "$=$", the relation of congruence (modulo $m$) for integers, the relation of similarity between trees as defined in Section 2.3.1, etc.

<!-- [Vol. 1 | Book Page 354 | PDF Page 370] -->

The equivalence problem is to read in pairs of equivalences and to determine later whether two particular elements can be proved equivalent or not on the basis of the given pairs. For example, suppose that $S$ is the set $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ and suppose that we are given the pairs

$$1 \equiv 5, \quad 6 \equiv 8, \quad 7 \equiv 2, \quad 9 \equiv 8, \quad 3 \equiv 7, \quad 4 \equiv 2, \quad 9 \equiv 3. \tag{11}$$

It follows that, for example, $2 \equiv 6$, since $2 \equiv 7 \equiv 3 \equiv 9 \equiv 8 \equiv 6$. But we cannot show that $1 \equiv 6$. In fact, the pairs $(11)$ divide $S$ into two classes

$$\{1, 5\} \qquad \text{and} \qquad \{2, 3, 4, 6, 7, 8, 9\}, \tag{12}$$

such that two elements are equivalent if and only if they belong to the same class. It is not difficult to prove that *any* equivalence relation partitions its set $S$ into disjoint classes (called the *equivalence classes*), such that two elements are equivalent if and only if they belong to the same class.

Therefore a solution to the equivalence problem is a matter of keeping track of equivalence classes like $(12)$. We may start with each element alone in its class, thus:

$$\{1\} \ \{2\} \ \{3\} \ \{4\} \ \{5\} \ \{6\} \ \{7\} \ \{8\} \ \{9\} \tag{13}$$

Now if we are given the relation $1 \equiv 5$, we put $\{1, 5\}$ together in a class. After processing the first three relations $1 \equiv 5$, $6 \equiv 8$, and $7 \equiv 2$, we will have changed $(13)$ to

$$\{1, 5\} \ \{2, 7\} \ \{3\} \ \{4\} \ \{6, 8\} \ \{9\}. \tag{14}$$

Now the pair $9 \equiv 8$ puts $\{6, 8, 9\}$ together, etc.

The problem is to find a good way to represent situations like $(12)$, $(13)$, and $(14)$ within a computer so that we can efficiently perform the operations of merging classes together and of testing whether two given elements are in the same class. The algorithm below uses oriented tree structures for this purpose: The elements of $S$ become nodes of an oriented forest; and two nodes are equivalent, as a consequence of the pairs of equivalences read so far, *if and only if they belong to the same tree*. This test is easy to make, since two elements are in the same tree if and only if they are below the same root element. Furthermore, it is easy to merge two oriented trees together, by simply attaching one as a new subtree of the other's root.

**Algorithm E** (*Process equivalence relations*). Let $S$ be the set of numbers $\{1, 2, \dots, n\}$, and let $\text{`PARENT`}[1], \text{`PARENT`}[2], \dots, \text{`PARENT`}[n]$ be integer variables. This algorithm inputs a set of relations such as $(11)$ and adjusts the `PARENT` table to represent a set of oriented trees, so that two elements are equivalent as a consequence of the given relations if and only if they belong to the same tree. (*Note:* In a more general situation, the elements of $S$ would be symbolic names instead of simply the numbers from $1$ to $n$; then a search routine, as in Chapter 6, would locate nodes corresponding to the elements of $S$, and `PARENT` would be a field in each node. The modifications for this more general case are straightforward.)

<!-- [Vol. 1 | Book Page 355 | PDF Page 371] -->

- **E1.** [Initialize.] Set $\text{`PARENT`}[k] \leftarrow 0$ for $1 \le k \le n$. (This means that all trees initially consist of a root alone, as in $(13)$.)
- **E2.** [Input new pair.] Get the next pair of equivalent elements "$j \equiv k$" from the input. If the input is exhausted, the algorithm terminates.
- **E3.** [Find roots.] If $\text{`PARENT`}[j] > 0$, set $j \leftarrow \text{`PARENT`}[j]$ and repeat this step. If $\text{`PARENT`}[k] > 0$, set $k \leftarrow \text{`PARENT`}[k]$ and repeat this step. (After this operation, $j$ and $k$ have moved up to the roots to two trees that are to be made equivalent. The input relation $j \equiv k$ was redundant if and only if we now have $j = k$.)
- **E4.** [Merge trees.] If $j \ne k$, set $\text{`PARENT`}[j] \leftarrow k$. Go back to step E2. $\blacksquare$

The reader should try this algorithm on the input $(11)$. After processing $1 \equiv 5$, $6 \equiv 8$, $7 \equiv 2$, and $9 \equiv 8$, we will have

$$\begin{array}{r@{\quad}*{9}{c}}
\text{`PARENT`}[k]\text{:} & 5 & 0 & 0 & 0 & 0 & 8 & 2 & 0 & 8 \\
k\text{:} & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9
\end{array} \tag{15}$$

which represents the trees

![Eq. (16): Oriented trees represented by (15).](../../assets/vol1/fig_02_03_03_eq16.png)

$$\tag{16}$$

After this point, the remaining relations of $(11)$ are somewhat more interesting; see exercise 9.

This equivalence problem arises in many applications. We will discuss significant refinements of Algorithm E in Section 7.4.1, when we study the connectivity of graphs. A more general version of the problem, which arises when a compiler processes "equivalence declarations" in languages like FORTRAN, is discussed in exercise 11.

![Fig. 27. A ring structure.](../../assets/vol1/fig_02_03_03_27.png)

There are still more ways to represent trees in computer memory. Recall that we discussed three principal methods for representing linear lists in Section 2.2: the straight representation with terminal link $\Lambda$, the circularly linked lists, and the doubly linked lists. The representation of unthreaded binary trees described in Section 2.3.1 corresponds to a straight representation in both `LLINK`s and

<!-- [Vol. 1 | Book Page 356 | PDF Page 372] -->

![Fig. 28. Representation of polynomials using four-directional links. Shaded areas of nodes indicate information that is irrelevant in the context considered.](../../assets/vol1/fig_02_03_03_28.png)

<!-- [Vol. 1 | Book Page 357 | PDF Page 373] -->

`RLINK`s. It is possible to get eight other binary tree representations by independently using any of these three methods in the `LLINK` and `RLINK` directions. For example, Fig. 27 shows what we get if circular linking is used in both directions. If circular links are used throughout as in the figure, we have what is called a *ring structure*; ring structures have proved to be quite flexible in a number of applications. The proper choice of representation depends, as always, on the types of insertions, deletions, and traversals that are needed in the algorithms that manipulate these structures. A reader who has looked over the examples given so far in this chapter should have no difficulty understanding how to deal with any of these memory representations.

We close this section with an example of modified doubly linked ring structures applied to a problem we have considered before: arithmetic on polynomials. Algorithm 2.2.4A performs the addition of one polynomial to another, given that the two polynomials are expressed as circular lists; various other algorithms in that section give other operations on polynomials. However, the polynomials of Section 2.2.4 are restricted to at most three variables. When multi-variable polynomials are involved, it is usually more appropriate to use a tree structure instead of a linear list.

A polynomial either is a constant or has the form

$$\sum_{0 \le j \le n} g_j x^{e_j},$$

where $x$ is a variable, $n > 0$, $0 = e_0 < e_1 < \cdots < e_n$, and $g_0, \dots, g_n$ are polynomials involving only variables alphabetically less than $x$; $g_1, \dots, g_n$ are not zero. This recursive definition of polynomials lends itself to tree representation as indicated in Fig. 28. Nodes have six fields, which in the case of `MIX` might fit in three words:

![Eq. (17): Three-word node format for polynomials in MIX.](../../assets/vol1/fig_02_03_03_eq17.png)

$$\tag{17}$$

Here `LEFT`, `RIGHT`, `UP`, and `DOWN` are links; `EXP` is an integer representing an exponent; and `CV` is either a constant (coefficient) or the alphabetic name of a variable. The root node has $\text{`UP`} = \Lambda$, $\text{`EXP`} = 0$, $\text{`LEFT`} = \text{`RIGHT`} = *$ (self).

The following algorithm illustrates traversal, insertion, and deletion in such a four-way-linked tree, so it bears careful study.

**Algorithm A** (*Addition of polynomials*). This algorithm adds `polynomial(P)` to `polynomial(Q)`, assuming that `P` and `Q` are pointer variables that link to the roots of distinct polynomial trees having the form shown in Fig. 28. At the conclusion of the algorithm, `polynomial(P)` will be unchanged, and `polynomial(Q)` will contain the sum.

- **A1.** [Test type of polynomial.] If $\text{`DOWN(P)`} = \Lambda$ (that is, if `P` points to a constant), then set $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ zero or more times until $\text{`DOWN(Q)`} = \Lambda$

<!-- [Vol. 1 | Book Page 358 | PDF Page 374] -->

  and go to A3. If $\text{`DOWN(P)`} \ne \Lambda$, then if $\text{`DOWN(Q)`} = \Lambda$ or if $\text{`CV(Q)`} < \text{`CV(P)`}$, go to A2. Otherwise if $\text{`CV(Q)`} = \text{`CV(P)`}$, set $\text{`P`} \leftarrow \text{`DOWN(P)`}$, $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ and repeat this step; if $\text{`CV(Q)`} > \text{`CV(P)`}$, set $\text{`Q`} \leftarrow \text{`DOWN(Q)`}$ and repeat this step. (Step A1 either finds two matching terms of the polynomials or else determines that an insertion of a new variable must be made into the current part of `polynomial(Q)`.)
- **A2.** [Downward insertion.] Set $\text{`R`} \Leftarrow \text{`AVAIL`}$, $\text{`S`} \leftarrow \text{`DOWN(Q)`}$. If $\text{`S`} \ne \Lambda$, set $\text{`UP(S)`} \leftarrow \text{`R`}$, $\text{`S`} \leftarrow \text{`RIGHT(S)`}$ and if $\text{`EXP(S)`} \ne 0$, repeat this operation until ultimately $\text{`EXP(S)`} = 0$. Set $\text{`UP(R)`} \leftarrow \text{`Q`}$, $\text{`DOWN(R)`} \leftarrow \text{`DOWN(Q)`}$, $\text{`LEFT(R)`} \leftarrow \text{`R`}$, $\text{`RIGHT(R)`} \leftarrow \text{`R`}$, $\text{`CV(R)`} \leftarrow \text{`CV(Q)`}$ and $\text{`EXP(R)`} \leftarrow 0$. Finally, set $\text{`CV(Q)`} \leftarrow \text{`CV(P)`}$ and $\text{`DOWN(Q)`} \leftarrow \text{`R`}$, and return to A1. (We have inserted a "dummy" zero polynomial just below `NODE(Q)`, to obtain a match with a corresponding polynomial found within `P`'s tree. The link manipulations done in this step are straightforward and may be derived easily using "before-and-after" diagrams, as explained in Section 2.2.3.)
- **A3.** [Match found.] (At this point, `P` and `Q` point to corresponding terms of the given polynomials, so addition is ready to proceed.) Set $\text{`CV(Q)`} \leftarrow \text{`CV(Q)`} + \text{`CV(P)`}$. If this sum is zero and if $\text{`EXP(Q)`} \ne 0$, go to step A8. If $\text{`EXP(Q)`} = 0$, go to A7.
- **A4.** [Advance to left.] (After successfully adding a term, we look for the next term to add.) Set $\text{`P`} \leftarrow \text{`LEFT(P)`}$. If $\text{`EXP(P)`} = 0$, go to A6. Otherwise set $\text{`Q`} \leftarrow \text{`LEFT(Q)`}$ one or more times until $\text{`EXP(Q)`} \le \text{`EXP(P)`}$. If then $\text{`EXP(Q)`} = \text{`EXP(P)`}$, return to step A1.
- **A5.** [Insert to right.] Set $\text{`R`} \Leftarrow \text{`AVAIL`}$. Set $\text{`UP(R)`} \leftarrow \text{`UP(Q)`}$, $\text{`DOWN(R)`} \leftarrow \Lambda$, $\text{`CV(R)`} \leftarrow 0$, $\text{`LEFT(R)`} \leftarrow \text{`Q`}$, $\text{`RIGHT(R)`} \leftarrow \text{`RIGHT(Q)`}$, $\text{`LEFT(RIGHT(R))`} \leftarrow \text{`R`}$, $\text{`RIGHT(Q)`} \leftarrow \text{`R`}$, $\text{`EXP(R)`} \leftarrow \text{`EXP(P)`}$, and $\text{`Q`} \leftarrow \text{`R`}$. Return to step A1. (We needed to insert a new term in the current row, just to the right of `NODE(Q)`, in order to match a corresponding exponent in `polynomial(P)`. As in step A2, a "before-and-after" diagram makes the operations clear.)
- **A6.** [Return upward.] (A row of `polynomial(P)` has now been completely traversed.) Set $\text{`P`} \leftarrow \text{`UP(P)`}$.
- **A7.** [Move `Q` up to right level.] If $\text{`UP(P)`} = \Lambda$, go to A11; otherwise set $\text{`Q`} \leftarrow \text{`UP(Q)`}$ zero or more times until $\text{`CV(UP(Q))`} = \text{`CV(UP(P))`}$. Return to step A4.
- **A8.** [Delete zero term.] Set $\text{`R`} \leftarrow \text{`Q`}$, $\text{`Q`} \leftarrow \text{`RIGHT(R)`}$, $\text{`S`} \leftarrow \text{`LEFT(R)`}$, $\text{`LEFT(Q)`} \leftarrow \text{`S`}$, $\text{`RIGHT(S)`} \leftarrow \text{`Q`}$, and $\text{`AVAIL`} \Leftarrow \text{`R`}$. (Cancellation occurred, so a row element of `polynomial(Q)` is deleted.) If now $\text{`EXP(LEFT(P))`} = 0$ and $\text{`Q`} = \text{`S`}$, go to A9; otherwise return to A4.
- **A9.** [Delete constant polynomial.] (Cancellation has caused a polynomial to reduce to a constant, so a row of `polynomial(Q)` is deleted.) Set $\text{`R`} \leftarrow \text{`Q`}$, $\text{`Q`} \leftarrow \text{`UP(Q)`}$, $\text{`DOWN(Q)`} \leftarrow \text{`DOWN(R)`}$, $\text{`CV(Q)`} \leftarrow \text{`CV(R)`}$, and $\text{`AVAIL`} \Leftarrow \text{`R`}$. Set $\text{`S`} \leftarrow \text{`DOWN(Q)`}$; if $\text{`S`} \ne \Lambda$, set $\text{`UP(S)`} \leftarrow \text{`Q`}$, $\text{`S`} \leftarrow \text{`RIGHT(S)`}$, and if $\text{`EXP(S)`} \ne 0$, repeat this operation until ultimately $\text{`EXP(S)`} = 0$.

<!-- [Vol. 1 | Book Page 359 | PDF Page 375] -->

- **A10.** [Zero detected?] If $\text{`DOWN(Q)`} = \Lambda$, $\text{`CV(Q)`} = 0$, and $\text{`EXP(Q)`} \ne 0$, set $\text{`P`} \leftarrow \text{`UP(P)`}$ and go to A8; otherwise go to A6.
- **A11.** [Terminate.] Set $\text{`Q`} \leftarrow \text{`UP(Q)`}$ zero or more times until $\text{`UP(Q)`} = \Lambda$ (thus bringing `Q` to the root of the tree). $\blacksquare$

This algorithm will actually run much faster than Algorithm 2.2.4A if `polynomial(P)` has few terms and `polynomial(Q)` has many, since it is not necessary to pass over all of `polynomial(Q)` during the addition process. The reader will find it instructive to simulate Algorithm A by hand, adding the polynomial $xy - x^2 - xyz - z^3 + 3xz^3$ to the polynomial shown in Fig. 28. (This case does not demonstrate the efficiency of the algorithm, but it makes the algorithm go through all of its paces by showing the difficult situations that must be handled.) For further commentary on Algorithm A, see exercises 12 and 13.

No claim is being made here that the representation shown in Fig. 28 is the "best" for polynomials in several variables; in Chapter 8 we will consider another format for polynomial representation, together with arithmetic algorithms using an auxiliary stack, with significant advantages of conceptual simplicity when compared to Algorithm A. Our main interest in Algorithm A is the way it typifies manipulations on trees with many links.

### EXERCISES

1. ► $[20]$ If we had only `LTAG`, `INFO`, and `RTAG` fields (not `LLINK`) in a level order sequential representation like $(8)$, would it be possible to reconstruct the `LLINK`s? (In other words, are the `LLINK`s redundant in $(8)$, as the `RLINK`s are in $(3)$?)

2. $[22]$ (Burks, Warren, and Wright, *Math. Comp.* **8** (1954), 53–57.) The trees $(2)$ stored in *preorder* with degrees would be

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DEGREE`} & 2 & 0 & 1 & 0 & 3 & 1 & 0 & 1 & 0 & 0 \\
\text{`INFO`} & A & B & C & K & D & E & H & F & J & G
\end{array}$$

[compare with $(9)$, where postorder was used]. Design an algorithm analogous to Algorithm F to evaluate a locally defined function of the nodes by going from right to left in this representation.

3. ► $[24]$ Modify Algorithm 2.3.2D so that it follows the ideas of Algorithm F, placing the derivatives it computes as intermediate results on a stack, instead of recording their locations in an anomalous fashion as is done in step D3. (See exercise 2.3.2–21.) The stack may be maintained by using the `RLINK` field in the root of each derivative.

4. $[18]$ The trees $(2)$ contain 10 nodes, five of which are terminal. Representation of these trees in the normal binary-tree fashion involves 10 `LLINK` fields and 10 `RLINK` fields (one for each node). Representation of these trees in the form $(10)$, where `LLINK` and `INFO` share the same space in a node, requires 5 `LLINK`s and 15 `RLINK`s. There are 10 `INFO` fields in each case.

Given a forest with $n$ nodes, $m$ of which are terminal, compare the total number of `LLINK`s and `RLINK`s that must be stored using these two methods of tree representation.

5. $[16]$ A triply linked tree, as shown in Fig. 26, contains `PARENT`, `LCHILD`, and `RLINK` fields in each node, with liberal use of $\Lambda$-links when there is no appropriate node to mention in the `PARENT`, `LCHILD`, or `RLINK` field. Would it be a good idea to extend this

<!-- [Vol. 1 | Book Page 360 | PDF Page 376] -->

representation to a *threaded* tree, by putting "thread" links in place of the null `LCHILD` and `RLINK` entries, as we did in Section 2.3.1?

6. ► $[24]$ Suppose that the nodes of an *oriented* forest have three link fields, `PARENT`, `LCHILD`, and `RLINK`, but only the `PARENT` link has been set up to indicate the tree structure. The `LCHILD` field of each node is $\Lambda$ and the `RLINK` fields are set as a linear list that simply links the nodes together in some order. The link variable `FIRST` points to the first node, and the last node has $\text{`RLINK`} = \Lambda$.

Design an algorithm that goes through these nodes and fills in the `LCHILD` and `RLINK` fields compatible with the `PARENT` links, so that a triply linked tree representation like that in Fig. 26 is obtained. Also, reset `FIRST` so that it now points to the root of the first tree in this representation.

7. $[15]$ What classes would appear in $(12)$ if the relation $9 \equiv 3$ had not been given in $(11)$?

8. $[15]$ Algorithm E sets up a tree structure that represents the given pairs of equivalences, but the text does not mention explicitly how the result of Algorithm E can be used. Design an algorithm that answers the question, "Is $j \equiv k$?", assuming that $1 \le j \le n$, $1 \le k \le n$, and that Algorithm E has set up the `PARENT` table for some set of equivalences.

9. $[20]$ Give a table analogous to $(15)$ and a diagram analogous to $(16)$ that shows the trees present after Algorithm E has processed all of the pairs of equivalences in $(11)$ from left to right.

10. $[28]$ In the worst case, Algorithm E may take order $n^2$ steps to process $n$ equivalences. Show how to modify the algorithm so that the worst case is not this bad.

11. ► $[24]$ (*Equivalence declarations.*) Several compiler languages, notably FORTRAN, provide a facility for overlapping the memory locations assigned to sequentially stored tables. The programmer gives the compiler pairs of relations of the form "$\text{`X`}[j] \equiv \text{`Y`}[k]$," which means that variable $\text{`X`}[j + s]$ is to be assigned to the same location as variable $\text{`Y`}[k + s]$ for all $s$. Each variable is also given a range of allowable subscripts: "`ARRAY X[`$l\text{:}u$`]`" means that space is to be set aside in memory for the table entries $\text{`X`}[l], \text{`X`}[l + 1], \dots, \text{`X`}[u]$. For each equivalence class of variables, the compiler reserves as small a block of consecutive memory locations as possible, to contain all the table entries for the allowable subscript values of these variables.

For example, suppose we have `ARRAY X[0:10]`, `ARRAY Y[3:10]`, `ARRAY A[1:1]`, and `ARRAY Z[-2:0]`, plus the equivalences $\text{`X`}[7] \equiv \text{`Y`}[3]$, $\text{`Z`}[0] \equiv \text{`A`}[0]$, and $\text{`Y`}[1] \equiv \text{`A`}[8]$. We must set aside 20 consecutive locations

$$\begin{array}{*{20}{c}}
& & & & & \text{`X`}_0 & \text{`X`}_1 & \text{`X`}_2 & \text{`X`}_3 & \text{`X`}_4 & \text{`X`}_5 & \text{`X`}_6 & \text{`X`}_7 & \text{`X`}_8 & \text{`X`}_9 & \text{`X`}_{10} & & & & \\
\bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet & \bullet \\
\text{`Z`}_{-2} & \text{`Z`}_{-1} & \text{`Z`}_0 & \text{`A`}_1 & & & & & & & & & \text{`Y`}_3 & \text{`Y`}_4 & \text{`Y`}_5 & \text{`Y`}_6 & \text{`Y`}_7 & \text{`Y`}_8 & \text{`Y`}_9 & \text{`Y`}_{10}
\end{array}$$

for these variables. (The location following `A[1]` is not an allowable subscript value for any of the arrays, but it must be reserved anyway.)

The object of this exercise is to modify Algorithm E so that it applies to the more general situation just described. Assume that we are writing a compiler for such a language, and the tables inside our compiler program itself have one node for each array, containing the fields `NAME`, `PARENT`, `DELTA`, `LBD`, and `UBD`. Assume that the compiler program has previously processed all the `ARRAY` declarations, so that if

<!-- [Vol. 1 | Book Page 361 | PDF Page 377] -->

"`ARRAY X[`$l\text{:}u$`]`" has appeared and if `P` points to the node for `X`, then

$$\begin{gathered}
\text{`NAME(P)`} = \text{"`X`"}, \quad \text{`PARENT(P)`} = \Lambda, \quad \text{`DELTA(P)`} = 0, \\
\text{`LBD(P)`} = l, \quad \text{`UBD(P)`} = u.
\end{gathered}$$

The problem is to design an algorithm that processes the equivalence declarations, so that, after this algorithm has been performed,

- $\text{`PARENT(P)`} = \Lambda$ means that locations $\text{`X[LBD(P)]`}, \dots, \text{`X[UBD(P)]`}$ are to be reserved in memory for this equivalence class;
- $\text{`PARENT(P)`} = \text{`Q`} \ne \Lambda$ means that location $\text{`X`}[k]$ equals location $\text{`Y`}[k + \text{`DELTA(P)`}]$, where $\text{`NAME(Q)`} = \text{"`Y`"}$.

For example, before the equivalences listed above we might have the nodes

$$\begin{array}{cccccc}
\text{`P`} & \text{`NAME(P)`} & \text{`PARENT(P)`} & \text{`DELTA(P)`} & \text{`LBD(P)`} & \text{`UBD(P)`} \\
\alpha & \text{`X`} & \Lambda & 0 & 0 & 10 \\
\beta & \text{`Y`} & \Lambda & 0 & 3 & 10 \\
\gamma & \text{`A`} & \Lambda & 0 & 1 & 1 \\
\delta & \text{`Z`} & \Lambda & 0 & -2 & 0
\end{array}$$

After the equivalences are processed, the nodes might appear thus:

$$\begin{array}{cccccc}
\alpha & \text{`X`} & \Lambda & * & -5 & 14 \\
\beta & \text{`Y`} & \alpha & 4 & * & * \\
\gamma & \text{`A`} & \delta & 0 & * & * \\
\delta & \text{`Z`} & \alpha & -3 & * & *
\end{array}$$

("$*$" denotes irrelevant information.)

Design an algorithm that makes this transformation. Assume that inputs to your algorithm have the form $(\text{`P`}, j, \text{`Q`}, k)$, denoting "$\text{`X`}[j] \equiv \text{`Y`}[k]$", where $\text{`NAME(P)`} = \text{"`X`"}$ and $\text{`NAME(Q)`} = \text{"`Y`"}$. Be sure to check whether the equivalences are contradictory; for example, $\text{`X`}[1] \equiv \text{`Y`}[2]$ contradicts $\text{`X`}[2] \equiv \text{`Y`}[1]$.

12. $[21]$ At the beginning of Algorithm A, the variables `P` and `Q` point to the roots of two trees. Let $\text{`P`}_0$ and $\text{`Q`}_0$ denote the values of `P` and `Q` before execution of Algorithm A. (a) After the algorithm terminates, is $\text{`Q`}_0$ always the address of the root of the sum of the two given polynomials? (b) After the algorithm terminates, have `P` and `Q` returned to their original values $\text{`P`}_0$ and $\text{`Q`}_0$?

13. ► $[M29]$ Give an informal proof that at the beginning of step A8 of Algorithm A we always have $\text{`EXP(P)`} = \text{`EXP(Q)`}$ and $\text{`CV(UP(P))`} = \text{`CV(UP(Q))`}$. (This fact is important to the proper understanding of that algorithm.)

14. $[40]$ Give a formal proof (or disproof) of the validity of Algorithm A.

15. $[40]$ Design an algorithm to compute the product of two polynomials represented as in Fig. 28.

16. $[M24]$ Prove the validity of Algorithm F.

17. ► $[25]$ Algorithm F evaluates a "bottom-up" locally defined function, namely, one that should be evaluated at the children of a node before it is evaluated at the node. A "top-down" locally defined function $f$ is one in which the value of $f$ at a node $x$ depends only on $x$ and the value of $f$ at the *parent* of $x$. Using an auxiliary stack, design an algorithm analogous to Algorithm F that evaluates a "top-down" function $f$ at each node of a tree. (Like Algorithm F, your algorithm should work efficiently on trees that have been stored in *postorder* with degrees, as in $(9)$.)

<!-- [Vol. 1 | Book Page 362 | PDF Page 378] -->

18. ► $[28]$ Design an algorithm that, given the two tables $\text{`INFO1`}[j]$ and $\text{`RLINK`}[j]$ for $1 \le j \le n$ corresponding to preorder sequential representation, forms tables $\text{`INFO2`}[j]$ and $\text{`DEGREE`}[j]$ for $1 \le j \le n$, corresponding to postorder with degrees. For example, according to $(3)$ and $(9)$, your algorithm should transform

$$\begin{array}{r@{\qquad}*{10}{c}}
j & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 \\
\text{`INFO1`}[j] & A & B & C & K & D & E & H & F & J & G \\
\text{`RLINK`}[j] & 5 & 3 & 0 & 0 & 0 & 8 & 0 & 10 & 0 & 0
\end{array}$$

into

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`INFO2`}[j] & B & K & C & A & H & E & J & F & G & D \\
\text{`DEGREE`}[j] & 0 & 0 & 1 & 2 & 0 & 1 & 0 & 1 & 0 & 3
\end{array}$$

19. $[M27]$ Instead of using `SCOPE` links in $(5)$, we could simply list the number of descendants of each node, in preorder:

$$\begin{array}{r@{\qquad}*{10}{c}}
\text{`DESC`} & 3 & 0 & 1 & 0 & 5 & 1 & 0 & 1 & 0 & 0 \\
\text{`INFO`} & A & B & C & K & D & E & H & F & J & G
\end{array}$$

Let $d_1 d_2 \dots d_n$ be the sequence of descendant numbers of a forest, obtained in this way.
- **a)** Show that $k + d_k \le n$ for $1 \le k \le n$, and that $k \le j \le k + d_k$ implies $j + d_j \le k + d_k$.
- **b)** Conversely, prove that if $d_1 d_2 \dots d_n$ is a sequence of nonnegative integers satisfying the conditions of (a), it is the sequence of descendant numbers of a forest.
- **c)** Suppose $d_1 d_2 \dots d_n$ and $d_1' d_2' \dots d_n'$ are the descendant number sequences for two forests. Prove that there is a third forest whose descendant numbers are

$$\min(d_1, d_1')\min(d_2, d_2')\dots\min(d_n, d_n').$$
