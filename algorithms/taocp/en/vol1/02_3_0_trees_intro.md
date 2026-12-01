<!-- [Vol. 1 | Book Page 308 | PDF Page 324] -->

## 2.3. TREES

WE NOW TURN to a study of trees, the most important nonlinear structures that arise in computer algorithms. Generally speaking, tree structure means a "branching" relationship between nodes, much like that found in the trees of nature.

Let us define a *tree* formally as a finite set $T$ of one or more nodes such that
- **a)** there is one specially designated node called the *root* of the tree, $\text{root}(T)$; and
- **b)** the remaining nodes (excluding the root) are partitioned into $m \ge 0$ disjoint sets $T_1, \ldots, T_m$, and each of these sets in turn is a tree. The trees $T_1, \ldots, T_m$ are called the *subtrees* of the root.

The definition just given is recursive: We have defined a tree in terms of trees. Of course, there is no problem of circularity involved here, since trees with one node must consist of only the root, and trees with $n > 1$ nodes are defined in terms of trees with fewer than $n$ nodes; hence the concept of a tree with two nodes, three nodes, or ultimately any number of nodes, is determined by the definition given. There are nonrecursive ways to define trees (for example, see exercises 10, 12, and 14, and Section 2.3.4), but a recursive definition seems most appropriate since recursion is an innate characteristic of tree structures. The recursive character of trees is present also in nature, since buds on young trees eventually grow into subtrees with buds of their own, and so on. Exercise 3 illustrates how to give rigorous proofs of important facts about trees based on a recursive definition such as the one above, by using induction on the number of nodes in a tree.

It follows from our definition that every node of a tree is the root of some subtree contained in the whole tree. The number of subtrees of a node is called the *degree* of that node. A node of degree zero is called a *terminal node*, or sometimes a *leaf*. A nonterminal node is often called a *branch node*. The *level* of a node with respect to $T$ is defined recursively: The level of $\text{root}(T)$ is zero, and the level of any other node is one higher than that node's level with respect to the subtree of $\text{root}(T)$ containing it.

These concepts are illustrated in Fig. 15, which shows a tree with seven nodes. The root is $A$, and it has the two subtrees $\{B\}$ and $\{C, D, E, F, G\}$. The tree $\{C, D, E, F, G\}$ has node $C$ as its root. Node $C$ is on level $1$ with respect to the whole tree, and it has three subtrees $\{D\}$, $\{E\}$, and $\{F, G\}$; therefore $C$ has degree $3$. The terminal nodes in Fig. 15 are $B$, $D$, $E$, and $G$; $F$ is the only node with degree $1$; $G$ is the only node with level $3$.

If the relative order of the subtrees $T_1, \ldots, T_m$ in (b) of the definition is important, we say that the tree is an *ordered tree*; when $m \ge 2$ in an ordered tree, it makes sense to call $T_2$ the "second subtree" of the root, etc. Ordered trees are also called "plane trees" by some authors, since the manner of embedding the tree in a plane is relevant. If we do not care to regard two trees as different when they differ only in the respective ordering of subtrees of nodes, the tree is said to be *oriented*, since only the relative orientation of the nodes, not their

<!-- [Vol. 1 | Book Page 309 | PDF Page 325] -->

![Fig. 15. A tree. Fig. 16. Another tree.](../../assets/vol1/fig15_16_trees.png)

**Fig. 15.** A tree. $\qquad\qquad\qquad\qquad\qquad$ **Fig. 16.** Another tree.

order, is being considered. The very nature of computer representation defines an implicit ordering for any tree, so in most cases ordered trees are of greatest interest to us. We will therefore tacitly assume that *all trees we discuss are ordered, unless explicitly stated otherwise*. Accordingly, the trees of Figs. 15 and 16 will generally be considered to be different, although they would be the same as oriented trees.

A *forest* is a set (usually an ordered set) of zero or more disjoint trees. Another way to phrase part (b) of the definition of tree would be to say that *the nodes of a tree excluding the root form a forest*.

There is very little distinction between abstract forests and trees. If we delete the root of a tree, we have a forest; conversely, if we add just one node to any forest and regard the trees of the forest as subtrees of the new node, we get a tree. Therefore the words tree and forest are often used almost interchangeably during informal discussions about data structures.

![Fig. 17. How shall we draw a tree?](../../assets/vol1/fig17_how_shall_we_draw_a_tree.png)

**Fig. 17.** How shall we draw a tree?

Trees can be drawn in many ways. Besides the diagram of Fig. 15, three of the principal alternatives are shown in Fig. 17, depending on where the root is placed. It is not a frivolous joke to worry about how tree structures are drawn in diagrams, since there are many occasions in which we want to say that one node is "above" or "higher than" another node, or to refer to the "rightmost" element, etc. Certain algorithms for dealing with tree structures have become known as "top down" methods, as opposed to "bottom up." Such terminology leads to confusion unless we adhere to a uniform convention for drawing trees.

It may seem that the form of Fig. 15 would be preferable simply because that is how trees grow in nature; in the absence of any compelling reason to adopt

<!-- [Vol. 1 | Book Page 310 | PDF Page 326] -->

![Fig. 18. Family trees: (a) pedigree; (b) lineal chart.](../../assets/vol1/fig18_family_trees.png)

**Fig. 18.** Family trees: (a) pedigree; (b) lineal chart. [References: *Burke's Peerage* (1959); *Almanach de Gotha* (1871); *Genealogisches Handbuch des Adels: Fürstliche Häuser*, **1**; Genesis 10 : 1–25.]

<!-- [Vol. 1 | Book Page 311 | PDF Page 327] -->

any of the other three forms, we might as well adopt nature's time-honored tradition. With this in mind, the author consistently followed a root-at-the-bottom convention as the present set of books was being prepared, but after two years of trial it was found to be a mistake: Observations of the computer literature and numerous informal discussions with computer scientists about a wide variety of algorithms showed that trees were drawn with the *root at the top* in more than 80 percent of the cases examined. There is an overwhelming tendency to make hand-drawn charts grow downwards instead of upwards (and this is easy to understand in view of the way we write); even the word "subtree," as opposed to "supertree," tends to connote a downward relationship. From these considerations we conclude that *Fig. 15 is upside down*. Henceforth we will almost always draw trees as in Fig. 17(b), with the root at the top and leaves at the bottom. Corresponding to this orientation, we should perhaps call the root node the *apex* of the tree, and speak of nodes at *shallow* and *deep* levels.

It is necessary to have good descriptive terminology for talking about trees. Instead of making somewhat ambiguous references to "above" and "below," we generally use genealogical words taken from the terminology of *family trees*. Figure 18 shows two common types of family trees. The two types are quite different: A *pedigree* shows the ancestors of a given individual, while a *lineal chart* shows the descendants.

If "cross-breeding" occurs, a pedigree is not really a tree, because different branches of a tree (as we have defined it) can never be joined together. To compensate for this discrepancy, Fig. 18(a) mentions Queen Victoria and Prince Albert twice in the sixth generation; King Christian IX and Queen Louise actually appear in both the fifth and sixth generations. A pedigree can be regarded as a true tree if each of its nodes represents, not a person, but "a person in the role of mother or father of so-and-so."

Standard terminology for tree structures is taken from the *second* form of family tree, the lineal chart: Each root is said to be the *parent* of the roots of its subtrees, and the latter are said to be *siblings*; they are *children* of their parent. The root of the entire tree has no parent. For example, in Fig. 19, $C$ has three children, $D$, $E$, and $F$; $E$ is the parent of $G$; $B$ and $C$ are siblings. Extension of this terminology — for example, $A$ is the great-grandparent of $G$; $B$ is an aunt or uncle of $F$; $H$ and $F$ are first cousins — is clearly possible. Some authors use the masculine designations "father, son, brother" instead of "parent, child, sibling"; others use "mother, daughter, sister." In any case a node has at most one parent or progenitor. We use the words *ancestor* and *descendant* to denote a relationship that may span several levels of the tree: The descendants of $C$ in Fig. 19 are $D$, $E$, $F$, and $G$; the ancestors of $G$ are $E$, $C$, and $A$.

![Fig. 19. Conventional tree diagram.](../../assets/vol1/fig19_conventional_tree_diagram.png)

**Fig. 19.** Conventional tree diagram.

The pedigree in Figure 18(a) is an example of a *binary tree*, which is another important type of tree structure. The reader has undoubtedly seen binary trees

<!-- [Vol. 1 | Book Page 312 | PDF Page 328] -->

in connection with tennis tournaments or other sporting events. In a binary tree each node has at most two subtrees; and when only one subtree is present, we distinguish between the left and right subtree. More formally, let us define a binary tree as a *finite set of nodes that either is empty, or consists of a root and the elements of two disjoint binary trees* called the left and right subtrees of the root.

This recursive definition of binary tree should be studied carefully. Notice that a binary tree is *not* a special case of a tree; it is another concept entirely (although we will see many relations between the two concepts). For example, the binary trees

![Equation (1) binary trees](../../assets/vol1/sec2_3_eq1_binary_trees.png)
$$\tag{1}$$

are distinct — the root has an empty right subtree in one case and a nonempty right subtree in the other — although as trees these diagrams would represent identical structures. A binary tree can be empty; a tree cannot. Therefore we will always be careful to use the word "binary" to distinguish between binary trees and ordinary trees. Some authors define binary trees in a slightly different manner (see exercise 20).

Tree structure can be represented graphically in several other ways bearing no resemblance to actual trees. Figure 20 shows three diagrams that reflect the structure of Fig. 19: Figure 20(a) essentially represents Fig. 19 as an *oriented* tree; this diagram is a special case of the general idea of *nested sets*, namely a collection of sets in which any pair of sets is either disjoint or one contains the other. (See exercise 10.) Part (b) of the figure shows nested sets in a line, much as part (a) shows them in a plane; in part (b) the ordering of the tree is also indicated. Part (b) may also be regarded as an outline of an algebraic formula involving nested parentheses. Part (c) shows still another common way to represent tree structure, using *indentation*. The number of different representation methods in itself is ample evidence for the importance of tree structures in everyday life as well as in computer programming. Any hierarchical classification scheme leads to a tree structure.

![Fig. 20. Further ways to show tree structure: (a) nested sets; (b) nested parentheses; (c) indentation.](../../assets/vol1/fig20_further_ways_tree_structure.png)

**Fig. 20.** Further ways to show tree structure: (a) nested sets; (b) nested parentheses; (c) indentation.

<!-- [Vol. 1 | Book Page 313 | PDF Page 329] -->

An algebraic formula defines an implicit tree structure that is often conveyed by other means instead of, or in addition to, the use of parentheses. For example, Figure 21 shows a tree corresponding to the arithmetic expression
$$a - b(c/d + e/f).\tag{2}$$
Standard mathematical conventions, according to which multiplication and division take precedence over addition and subtraction, allow us to use a simplified form like $(2)$ instead of the fully parenthesized form "$a - \bigl(b \times \bigl((c/d) + (e/f)\bigr)\bigr)$". This connection between formulas and trees is very important in applications.

![Fig. 21. Tree representation of formula (2).](../../assets/vol1/fig21_tree_representation_formula.png)

**Fig. 21.** Tree representation of formula $(2)$.

Notice that the indented list in Fig. 20(c) looks very much the table of contents in a book. Indeed, this book itself has a tree structure; the tree structure of Chapter 2 is shown in Fig. 22. Here we notice a significant idea: *The method used to number sections in this book is another way to specify tree structure.* Such a method is often called "Dewey decimal notation" for trees, by analogy with the similar classification scheme of this name used in libraries. The Dewey decimal notation for the tree of Fig. 19 is
$$\begin{gathered}
1\ A;\quad 1.1\ B;\quad 1.1.1\ H;\quad 1.1.2\ J;\quad 1.2\ C; \\
1.2.1\ D;\quad 1.2.2\ E;\quad 1.2.2.1\ G;\quad 1.2.3\ F.
\end{gathered}$$
Dewey decimal notation applies to any forest: The root of the $k$th tree in the forest is given number $k$; and if $\alpha$ is the number of any node of degree $m$, its children are numbered $\alpha.1, \alpha.2, \ldots, \alpha.m$. The Dewey decimal notation satisfies many simple mathematical properties, and it is a useful tool in the analysis of trees. One example of this is the natural sequential ordering it gives to the nodes of an arbitrary tree, analogous to the ordering of sections within this book. Section 2.3 precedes Section 2.3.1, and follows Section 2.2.6.

There is an intimate relation between Dewey decimal notation and the notation for indexed variables that we have already been using extensively. If $F$ is a forest of trees, we may let $F[1]$ denote the subtrees of the first tree, so that $F[1][2] \equiv F[1, 2]$ stands for the subtrees of the second subtree of $F[1]$, and $F[1, 2, 1]$ stands for the first subforest of the latter, and so on. Node $a.b.c.d$ in Dewey decimal notation is $\text{parent}(F[a, b, c, d])$. This notation is an extension of ordinary index notation, because the admissible range of each index depends on the values in the preceding index positions.

<!-- [Vol. 1 | Book Page 314 | PDF Page 330] -->

![Fig. 22. The structure of Chapter 2.](../../assets/vol1/fig22_structure_of_chapter_2.png)

**Fig. 22.** The structure of Chapter 2.

<!-- [Vol. 1 | Book Page 315 | PDF Page 331] -->

Thus, in particular, we see that any rectangular array can be thought of as a special case of a tree or forest structure. For example, here are two representations of a $3 \times 4$ matrix:
$$\begin{pmatrix}
A[1, 1] & A[1, 2] & A[1, 3] & A[1, 4] \\
A[2, 1] & A[2, 2] & A[2, 3] & A[2, 4] \\
A[3, 1] & A[3, 2] & A[3, 3] & A[3, 4]
\end{pmatrix}$$

![Tree representation of a 3x4 matrix](../../assets/vol1/sec2_3_matrix_tree.png)

It is important to observe, however, that this tree structure does not faithfully reflect all of the matrix structure; the row relationships appear explicitly in the tree but the column relationships do not.

A forest can, in turn, be regarded as a special case of what is commonly called a *list structure*. The word "list" is being used here in a very technical sense, and to distinguish the technical use of the word we will always capitalize it: "List." A List is defined (recursively) as *a finite sequence of zero or more atoms or Lists*. Here "atom" is an undefined concept referring to elements from any universe of objects that might be desired, so long as it is possible to distinguish an atom from a List. By means of an obvious notational convention involving commas and parentheses, we can distinguish between atoms and Lists and we can conveniently display the ordering within a List. As an example, consider
$$L = \bigl(a,\; (b, a, b),\; (\;),\; c,\; (((2)))\bigr),\tag{3}$$
which is a List with five elements: first the atom $a$, then the List $(b, a, b)$, then the empty List $(\;)$, then the atom $c$, and finally the List $(((2)))$. The latter List consists of the List $((2))$, which consists of the List $(2)$, which consists of the atom $2$.

The following tree structure corresponds to $L$:

![Tree structure (4) corresponding to L](../../assets/vol1/sec2_3_eq4_list_tree.png)
$$\tag{4}$$

The asterisks in this diagram indicate the definition and appearance of a List, as opposed to the appearance of an atom. Index notation applies to Lists as it does to forests; for example, $L[2] = (b, a, b)$, and $L[2, 2] = a$.

No data is carried in the nodes for the Lists in $(4)$ other than the fact that they are Lists. But it is possible to label the nonatomic elements of Lists with information, as we have done for trees and other structures; thus
$$A = \bigl(a{:}\,(b, c),\; d{:}\,(\;)\bigr)$$

<!-- [Vol. 1 | Book Page 316 | PDF Page 332] -->

would correspond to a tree that we can draw as follows:

![Tree corresponding to labeled List A](../../assets/vol1/sec2_3_labeled_list_tree.png)

The big difference between Lists and trees is that Lists may overlap (that is, sub-Lists need not be disjoint) and they may even be recursive (may contain themselves). The List
$$M = (M)\tag{5}$$
corresponds to no tree structure, nor does the List
$$N = (a{:}\,M, b{:}\,M, c, N).\tag{6}$$
(In these examples, capital letters refer to Lists, lower case letters to labels and atoms.) We might diagram $(5)$ and $(6)$ as follows, using an asterisk to denote each place where a List is defined:

![Diagram (7) of recursive Lists M and N](../../assets/vol1/sec2_3_eq7_recursive_list_diagram.png)
$$\tag{7}$$

Actually, Lists are not so complicated as the examples above might indicate. They are, in essence, a rather simple generalization of the linear lists that we have considered in Section 2.2, with the additional proviso that the elements of linear Lists may be link variables that point to other linear Lists (and possibly to themselves).

*Summary:* Four closely related kinds of information structures — trees, forests, binary trees, and Lists — arise from many sources, and they are therefore important in computer algorithms. We have seen various ways to diagram these structures, and we have considered some terminology and notations that are useful in talking about them. The following sections develop these ideas in greater detail.

### EXERCISES

**1.** $[18]$ How many different trees are there with three nodes, $A$, $B$, and $C$?

**2.** $[20]$ How many different *oriented* trees are there with three nodes, $A$, $B$, and $C$?

**3.** $[M20]$ Prove rigorously from the definitions that for every node $X$ in a tree there is a unique path up to the root, namely a unique sequence of $k \ge 1$ nodes $X_1, X_2, \ldots, X_k$ such that $X_1$ is the root of the tree, $X_k = X$, and $X_j$ is the parent of $X_{j+1}$ for $1 \le j < k$. (This proof will be typical of the proofs of nearly all the elementary facts about tree structures.) *Hint:* Use induction on the number of nodes in the tree.

**4.** $[01]$ True or false: In a conventional tree diagram (root at the top), if node $X$ has a *higher* level number than node $Y$, then node $X$ appears *lower* in the diagram than node $Y$.

<!-- [Vol. 1 | Book Page 317 | PDF Page 333] -->

**5.** $[02]$ If node $A$ has three siblings and $B$ is the parent of $A$, what is the degree of $B$?

**6.** $[21]$ Define the statement "$X$ is an $m$th cousin of $Y$, $n$ times removed" as a meaningful relation between nodes $X$ and $Y$ of a tree, by analogy with family trees, if $m > 0$ and $n \ge 0$. (See a dictionary for the meaning of these terms in regard to family trees.)

**7.** $[23]$ Extend the definition given in the previous exercise to all $m \ge -1$ and to all integers $n \ge -(m + 1)$ in such a way that for any two nodes $X$ and $Y$ of a tree there are unique $m$ and $n$ such that $X$ is an $m$th cousin of $Y$, $n$ times removed.

**8.** $[03]$ What binary tree is not a tree?

**9.** $[00]$ In the two binary trees of $(1)$, which node is the root ($B$ or $A$)?

**10.** $[M20]$ A collection of nonempty sets is said to be *nested* if, given any pair $X$, $Y$ of the sets, either $X \subseteq Y$ or $X \supseteq Y$ or $X$ and $Y$ are disjoint. (In other words, $X \cap Y$ is either $X$, $Y$, or $\emptyset$.) Figure 20(a) indicates that any tree corresponds to a collection of nested sets; conversely, does every such collection correspond to a tree?

**11.** $[HM32]$ Extend the definition of tree to infinite trees by considering collections of nested sets as in exercise 10. Can the concepts of level, degree, parent, and child be defined for each node of an infinite tree? Give examples of nested sets of real numbers that correspond to a tree in which
- **a)** every node has uncountable degree and there are infinitely many levels;
- **b)** there are nodes with uncountable level;
- **c)** every node has degree at least $2$ and there are uncountably many levels.

**12.** $[M23]$ Under what conditions does a partially ordered set correspond to an unordered tree or forest? (Partially ordered sets are defined in Section 2.2.3.)

**13.** $[10]$ Suppose that node $X$ is numbered $a_1.a_2.\,\ldots\,.a_k$ in the Dewey decimal system; what are the Dewey numbers of the nodes in the path from $X$ to the root (see exercise 3)?

**14.** $[M22]$ Let $S$ be any nonempty set of elements having the form "$1.a_1.\,\ldots\,.a_k$", where $k \ge 0$ and $a_1, \ldots, a_k$ are positive integers. Show that $S$ specifies a tree when it is finite and satisfies the following condition: "If $\alpha.m$ is in the set, then so is $\alpha.(m - 1)$ if $m > 1$, or $\alpha$ if $m = 1$." (This condition is clearly satisfied in the Dewey decimal notation for a tree; therefore it is another way to characterize tree structure.)

**15.** $[20]$ Invent a notation for the nodes of binary trees, analogous to the Dewey decimal notation for nodes of trees.

**16.** $[20]$ Draw trees analogous to Fig. 21 corresponding to the arithmetic expressions (a) $2(a - b/c)$; (b) $a + b + 5c$.

**17.** $[01]$ If $F$ is Fig. 19 regarded as a forest, what node is $\text{parent}(F[1, 2, 2])$?

**18.** $[08]$ In List $(3)$, what is $L[5, 1, 1]$? What is $L[3, 1]$?

**19.** $[15]$ Draw a List diagram analogous to $(7)$ for the List $L = (a, (L))$. What is $L[2]$ in this list? What is $L[2, 1, 1]$?

**20.** $[M21]$ Define a *0-2-tree* as a tree in which each node has exactly zero or two children. (Formally, a 0-2-tree consists of a single node, called its root, plus $0$ or $2$ disjoint 0-2-trees.) Show that every 0-2-tree has an odd number of nodes; and give a one-to-one correspondence between binary trees with $n$ nodes and (ordered) 0-2-trees with $2n + 1$ nodes.

<!-- [Vol. 1 | Book Page 318 | PDF Page 334] -->

**21.** $[M22]$ If a tree has $n_1$ nodes of degree $1$, $n_2$ nodes of degree $2$, $\ldots$, and $n_m$ nodes of degree $m$, how many terminal nodes does it have?

**► 22.** $[21]$ Standard European paper sizes $\text{A0}, \text{A1}, \text{A2}, \ldots$ are rectangles whose sides are in the ratio $\sqrt{2}$ to $1$. Therefore if we cut a sheet of $\text{A}n$ paper in half, we get two sheets of $\text{A}(n + 1)$ paper. Use this principle to design a graphic representation of binary trees, and illustrate your idea by drawing the representation of $2.3.1\text{--}(1)$ below.
