<!-- [Vol. 1 | Book Page 334 | PDF Page 350] -->

### 2.3.2. Binary Tree Representation of Trees

We turn now from binary trees to just plain trees. Let us recall the basic differences between trees and binary trees as we have defined them:

1) A tree always has a root node, so it is never empty; each node of a tree can have $0, 1, 2, 3, \dots$ children.
2) A binary tree can be empty, and each of its nodes can have $0$, $1$, or $2$ children; we distinguish between a "left" child and a "right" child.

Recall also that a forest is an ordered set of zero or more trees. The subtrees immediately below any node of a tree form a forest.

There is a natural way to represent any forest as a binary tree. Consider the following forest of two trees:

![Eq. (1): Forest of two trees.](../../assets/vol1/fig_02_03_02_eq01.png)

$$\tag{1}$$

The corresponding binary tree is obtained by linking together the children of each family and removing vertical links except from a parent to a first child:

![Eq. (2): Linking children and removing vertical links.](../../assets/vol1/fig_02_03_02_eq02.png)

$$\tag{2}$$

<!-- [Vol. 1 | Book Page 335 | PDF Page 351] -->

Then, tilt the diagram $45^\circ$ and tweak it slightly, obtaining a binary tree:

![Eq. (3): Binary tree corresponding to the forest (1).](../../assets/vol1/fig_02_03_02_eq03.png)

$$\tag{3}$$

Conversely, it is easy to see that any binary tree corresponds to a unique forest of trees by reversing the process.

The transformation from $(1)$ to $(3)$ is extremely important; it is called the *natural correspondence* between forests and binary trees. In particular, it gives a correspondence between trees and a special class of binary trees, namely the binary trees that have a root but no right subtree. (We might also change our viewpoint slightly and let the root of a tree correspond to the list head of a binary tree, thus obtaining a one-to-one correspondence between trees with $n + 1$ nodes and binary trees with $n$ nodes.)

Let $F = (T_1, T_2, \dots, T_n)$ be a forest of trees. The binary tree $B(F)$ corresponding to $F$ can be defined rigorously as follows:

- **a)** If $n = 0$, $B(F)$ is empty.
- **b)** If $n > 0$, the root of $B(F)$ is $\text{root}(T_1)$; the left subtree of $B(F)$ is $B(T_{11}, T_{12}, \dots, T_{1m})$, where $T_{11}, T_{12}, \dots, T_{1m}$ are the subtrees of $\text{root}(T_1)$; and the right subtree of $B(F)$ is $B(T_2, \dots, T_n)$.

These rules specify the transformation from $(1)$ to $(3)$ precisely.

It will occasionally be convenient to draw our binary tree diagram as in $(2)$, without the $45^\circ$ rotation. The *threaded* binary tree corresponding to $(1)$ is

![Eq. (4): Threaded binary tree corresponding to (1).](../../assets/vol1/fig_02_03_02_eq04.png)

$$\tag{4}$$

(compare with Fig. 24, giving the latter a $45^\circ$ change in orientation). Notice that *right thread links go from the rightmost child of a family to the parent*.

<!-- [Vol. 1 | Book Page 336 | PDF Page 352] -->

Left thread links do not have such a natural interpretation, due to the lack of symmetry between left and right.

The ideas about traversal explored in the previous section can be recast in terms of forests (and, therefore, trees). There is no simple analog of the inorder sequence, since there is no obvious place to insert a root among its descendants; but preorder and postorder carry over in an obvious manner. Given any nonempty forest, the two basic ways to traverse it may be defined as follows:

| Preorder traversal | Postorder traversal |
| :--- | :--- |
| Visit the root of the first tree | Traverse the subtrees of the first tree |
| Traverse the subtrees of the first tree | Visit the root of the first tree |
| Traverse the remaining trees | Traverse the remaining trees |

In order to understand the significance of these two methods of traversal, consider the following notation for expressing tree structure by nested parentheses:

$$(A(B, C(K)),\, D(E(H), F(J), G)). \tag{5}$$

This notation corresponds to the forest $(1)$: We represent a tree by the information written in its root, followed by a representation of its subtrees; we represent a nonempty forest by a parenthesized list of the representations of its trees, separated by commas.

If $(1)$ is traversed in preorder, we visit the nodes in the sequence $A\,B\,C\,K\,D\,E\,H\,F\,J\,G$; this is simply $(5)$ with the parentheses and commas removed. Preorder is a natural way to list the nodes of a tree: We list the root first, then the descendants. If a tree structure is represented by indentation as in Fig. 20(c), the rows appear in preorder. The section numbers of this book itself (see Fig. 22) appear in preorder; thus, for example, Section 2.3 is followed by Section 2.3.1, then come Sections 2.3.2, 2.3.3, 2.3.4, 2.3.4.1, $\dots$, 2.3.4.6, 2.3.5, 2.4, etc.

It is interesting to note that preorder is a time-honored concept that might meaningfully be called *dynastic order*. At the death of a king, duke, or earl, the title passes to the first son, then to descendants of the first son, and finally if these all die out it passes to other sons of the family in the same way. (English custom also includes daughters in a family on the same basis as sons, except that they come after all the sons.) In theory, we could take a lineal chart of all the aristocracy and write out the nodes in preorder; then if we consider only the people presently living, we would obtain the *order of succession to the throne* (except as modified by Acts of Abdication).

Postorder for the nodes in $(1)$ is $B\,K\,C\,A\,H\,E\,J\,F\,G\,D$; this is analogous to preorder, except that it corresponds to the similar parenthesis notation

$$((B, (K)C)A,\, ((H)E, (J)F, G)D), \tag{6}$$

in which a node appears just *after* its descendants instead of just before.

The definitions of preorder and postorder mesh very nicely with the natural correspondence between trees and binary trees, since the subtrees of the first tree correspond to the left binary subtree, and the remaining trees correspond to the right binary subtree. By comparing these definitions with the corresponding

<!-- [Vol. 1 | Book Page 337 | PDF Page 353] -->

definitions on page 319, we find that traversing a forest in preorder is *exactly the same* as traversing the corresponding binary tree in preorder. Traversing a forest in postorder is exactly the same as traversing the corresponding binary tree in *inorder*. The algorithms developed in Section 2.3.1 may therefore be used without change. (Note that postorder for trees corresponds to inorder, *not* postorder, for binary trees. This is fortunate, since we have seen that it is comparatively hard to traverse binary trees in postorder.) Because of this equivalence, we use the notation $\text{P\$}$ for the *postorder* successor of node `P` in a tree, while it denotes the *inorder* successor in a binary tree.

As an example of the application of these methods to a practical problem, we will consider the manipulation of algebraic formulas. Such formulas are most properly regarded as representations of tree structures, not as one- or two-dimensional configurations of symbols, nor even as binary trees. For example, the formula $y = 3\ln(x + 1) - a/x^2$ has the tree representation

![Eq. (7): Tree representation and right-threaded binary tree for y = 3 ln(x+1) - a/x^2.](../../assets/vol1/fig_02_03_02_eq07.png)

$$\tag{7}$$

Here the illustration on the left is a conventional tree diagram like Fig. 21, in which the binary operators $+$, $-$, $\times$, $/$, and $\uparrow$ (the latter denotes exponentiation) have two subtrees corresponding to their operands; the unary operator "$\ln$" has one subtree; variables and constants are terminal nodes. The illustration on the right shows the equivalent right-threaded binary tree, including an additional node $y$ that is a list head for the tree. The list head has the form described in 2.3.1–(8).

It is important to note that, even though the left-hand tree in $(7)$ bears a superficial resemblance to a binary tree, we are treating it here as a *tree*, and representing it by a quite different binary tree, shown at the right in $(7)$. Although we could develop routines for algebraic manipulations based directly on binary tree structures — the so-called "three-address code" representations of algebraic formulas — several simplifications occur in practice if we use the general tree representation of algebraic formulas, as in $(7)$, because postorder traversal is easier in a tree.

<!-- [Vol. 1 | Book Page 338 | PDF Page 354] -->

The nodes of the left-hand tree in $(7)$ are

$$\begin{array}{*{13}{c}@{\qquad}l}
- & \times & 3 & \ln & + & x & 1 & / & a & \uparrow & x & 2 & \text{in preorder;} \\
3 & x & 1 & + & \ln & \times & a & x & 2 & \uparrow & / & - & \text{in postorder.}
\end{array} \begin{aligned} \tag{8} \\ \tag{9} \end{aligned}$$

Algebraic expressions like $(8)$ and $(9)$ are very important, and they are known as "Polish notations" because form $(8)$ was introduced by the Polish logician, Jan Łukasiewicz. Expression $(8)$ is the *prefix notation* for formula $(7)$, and $(9)$ is the corresponding *postfix notation*. We will return to the interesting topic of Polish notation in later chapters; for now let us be content with the knowledge that Polish notation is directly related to the basic orders of tree traversal.

We shall assume that tree structures for the algebraic formulas with which we will be dealing have nodes of the following form in `MIX` programs:

![Eq. (10): Two-word node format in MIX.](../../assets/vol1/fig_02_03_02_eq10.png)

$$\tag{10}$$

Here `RLINK` and `LLINK` have the usual significance, and `RTAG` is negative for thread links (corresponding to $\text{`RTAG`} = 1$ in the statements of algorithms). The `TYPE` field is used to distinguish different kinds of nodes: $\text{`TYPE`} = 0$ means that the node represents a constant, and `INFO` is the value of the constant. $\text{`TYPE`} = 1$ means that the node represents a variable, and `INFO` is the five-letter alphabetic name of this variable. $\text{`TYPE`} \ge 2$ means that the node represents an operator; `INFO` is the alphabetic name of the operator and the value $\text{`TYPE`} = 2, 3, 4, \dots$ is used to distinguish the different operators $+, -, \times, /$, etc. We will not concern ourselves here with how the tree structure has been set up inside the computer memory in the first place, since this topic is analyzed in great detail in Chapter 10; let us merely assume that the tree already appears in our computer memory, deferring questions of input and output until later.

We shall now discuss the classical example of algebraic manipulation, finding the *derivative* of a formula with respect to the variable $x$. Programs for algebraic differentiation were among the first symbol-manipulation routines ever written for computers; they were used as early as 1952. The process of differentiation illustrates many of the techniques of algebraic manipulation, and it is of significant practical value in scientific applications.

Readers who are not familiar with mathematical calculus may consider this problem as an abstract exercise in formula manipulation, defined by the following rules:

$$\begin{aligned}
D(x) &= 1 \tag{11} \\
D(a) &= 0, \qquad \text{if } a \text{ is a constant or a variable } \ne x \tag{12} \\
D(\ln u) &= D(u)/u, \qquad \text{if } u \text{ is any formula} \tag{13} \\
D(-u) &= -D(u) \tag{14} \\
D(u + v) &= D(u) + D(v) \tag{15} \\
D(u - v) &= D(u) - D(v) \tag{16} \\
D(u \times v) &= D(u) \times v + u \times D(v) \tag{17}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 339 | PDF Page 355] -->

$$\begin{aligned}
D(u / v) &= D(u)/v - (u \times D(v))/(v \uparrow 2) \tag{18} \\
D(u \uparrow v) &= D(u) \times (v \times (u \uparrow (v - 1))) + ((\ln u) \times D(v)) \times (u \uparrow v) \tag{19}
\end{aligned}$$

These rules allow us to evaluate the derivative $D(y)$ for any formula $y$ composed of the operators listed. The "$-$" sign in rule $(14)$ is a unary operator, which is different from the binary "$-$" in $(16)$; we will use "$\text{neg}$" to stand for unary negation in the tree nodes below.

Unfortunately rules $(11)$–$(19)$ don't tell the whole story. If we apply them blindly to a rather simple formula like

$$y = 3\ln(x + 1) - a/x^2,$$

we get

$$\begin{aligned}
D(y) &= 0 \cdot \ln(x + 1) + 3((1 + 0)/(x + 1)) \\
&\qquad - (0/x^2 - (a(1(2x^{2-1}) + ((\ln x) \cdot 0)x^2))/(x^2)^2),
\end{aligned} \tag{20}$$

which is correct but totally unsatisfactory. To avoid so many redundant operations in the answer, we must recognize the special cases of adding or multiplying by zero, multiplying by one, or raising to the first power. These simplifications reduce $(20)$ to

$$D(y) = 3(1/(x + 1)) - ((-(a(2x)))/(x^2)^2), \tag{21}$$

which is more acceptable but still not ideal. The concept of a really satisfactory answer is not well-defined, because different mathematicians will prefer formulas to be expressed in different ways; however, it is clear that $(21)$ is not as simple as it could be. In order to make substantial progress over formula $(21)$, it is necessary to develop algebraic simplification routines (see exercise 17), which would reduce $(21)$ to, for example,

$$D(y) = 3(x + 1)^{-1} + 2ax^{-3}. \tag{22}$$

We will content ourselves here with routines that can produce $(21)$, not $(22)$.

Our main interest in this algorithm is, as usual, in the details of how the process is carried out inside a computer. Many higher-level languages and special routines are available at most computer installations, with built-in facilities to simplify algebraic manipulations like these; but the purpose of the present example is to gain more experience in fundamental tree operations.

The idea behind the following algorithm is to traverse the tree in postorder, forming the derivative of each node as we go, until eventually the entire derivative has been calculated. Using postorder means that we will arrive at an operator node (like "$+$") *after* its operands have been differentiated. Rules $(11)$ through $(19)$ imply that every subformula of the original formula will have to be differentiated, sooner or later, so we might as well do the differentiations in postorder.

By using a right-threaded tree, we avoid the need for a stack during the operation of the algorithm. On the other hand, a threaded tree representation has the disadvantage that we will need to make copies of subtrees; for example, in the rule for $D(u \uparrow v)$ we might need to copy $u$ and $v$ three times each. If we

<!-- [Vol. 1 | Book Page 340 | PDF Page 356] -->

had chosen to use a List representation as in Section 2.3.5 instead of a tree, we could have avoided such copying.

**Algorithm D** (*Differentiation*). If `Y` is the address of a list head that points to a formula represented as described above, and if `DY` is the address of the list head for an empty tree, this algorithm makes `NODE(DY)` point to a tree representing the analytic derivative of `Y` with respect to the variable "`X`".

- **D1.** [Initialize.] Set $\text{`P`} \leftarrow \text{`Y`$}$ (namely, the first node of the tree, in postorder, which is the first node of the corresponding binary tree in inorder).
- **D2.** [Differentiate.] Set $\text{`P1`} \leftarrow \text{`LLINK(P)`}$; and if $\text{`P1`} \ne \Lambda$, also set $\text{`Q1`} \leftarrow \text{`RLINK(P1)`}$. Then perform the routine `DIFF[TYPE(P)]`, described below. (The routines `DIFF[0]`, `DIFF[1]`, etc., will form the derivative of the tree with root `P`, and will set pointer variable `Q` to the address of the root of the derivative. The variables `P1` and `Q1` are set up first, in order to simplify the specification of the `DIFF` routines.)
- **D3.** [Restore link.] If `TYPE(P)` denotes a binary operator, set $\text{`RLINK(P1)`} \leftarrow \text{`P2`}$. (See the next step for an explanation.)
- **D4.** [Advance to $\text{`P`$}$.] Set $\text{`P2`} \leftarrow \text{`P`}$, $\text{`P`} \leftarrow \text{`P`$}$. Now if $\text{`RTAG(P2)`} = 0$ (that is, if `NODE(P2)` has a sibling to the right), set $\text{`RLINK(P2)`} \leftarrow \text{`Q`}$. (This is the tricky part of the algorithm: We temporarily destroy the structure of tree `Y`, so that a link to the derivative of `P2` is saved for future use. The missing link will be restored later in step D3. See exercise 21 for further discussion of this trick.)
- **D5.** [Done?] If $\text{`P`} \ne \text{`Y`}$, return to step D2. Otherwise set $\text{`LLINK(DY)`} \leftarrow \text{`Q`}$ and $\text{`RLINK(Q)`} \leftarrow \text{`DY`}$, $\text{`RTAG(Q)`} \leftarrow 1$. $\blacksquare$

The procedure described in Algorithm D is just the background routine for the differentiation operations that are performed by the processing routines `DIFF[0]`, `DIFF[1]`, $\dots$, called in step D2. In many ways, Algorithm D is like the control routine for an interpretive system or machine simulator, as discussed in Section 1.4.3, but it traverses a tree instead of a simple sequence of instructions.

To complete Algorithm D we must define the routines that do the actual differentiation. In the following discussion, the statement "`P` points to a tree" means that `NODE(P)` is the root of a tree stored as a right-threaded binary tree, although both `RLINK(P)` and `RTAG(P)` will be meaningless so far as this tree is concerned. We will make use of a *tree construction function* that makes new trees by joining smaller ones together: Let $x$ denote some kind of node, either a constant, variable, or operator, and let `U` and `V` denote pointers to trees; then

- `TREE(`$x$`,U,V)` makes a new tree with $x$ in its root node and with `U` and `V` the subtrees of the root: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \text{`U`}$, $\text{`RLINK(U)`} \leftarrow \text{`V`}$, $\text{`RTAG(U)`} \leftarrow 0$, $\text{`RLINK(V)`} \leftarrow \text{`W`}$, $\text{`RTAG(V)`} \leftarrow 1$.
- `TREE(`$x$`,U)` similarly makes a new tree with only one subtree: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \text{`U`}$, $\text{`RLINK(U)`} \leftarrow \text{`W`}$, $\text{`RTAG(U)`} \leftarrow 1$.
- `TREE(`$x$`)` makes a new tree with $x$ as a terminal root node: $\text{`W`} \Leftarrow \text{`AVAIL`}$, $\text{`INFO(W)`} \leftarrow x$, $\text{`LLINK(W)`} \leftarrow \Lambda$.

<!-- [Vol. 1 | Book Page 341 | PDF Page 357] -->

Furthermore `TYPE(W)` is set appropriately, depending on $x$. In all cases, the value of `TREE` is `W`, that is, a pointer to the tree just constructed. The reader should study these three definitions carefully, since they illustrate the binary tree representation of trees. Another function, `COPY(U)`, makes a copy of the tree pointed to by `U` and has as its value a pointer to the tree thereby created. The basic functions `TREE` and `COPY` make it easy to build up a tree for the derivative of a formula, step by step.

**Nullary operators** (*constants and variables*). For these operations, `NODE(P)` is a terminal node, and the values of `P1`, `P2`, `Q1`, and `Q` before the operation are irrelevant.

- `DIFF[0]`: (`NODE(P)` is a constant.) Set $\text{`Q`} \leftarrow \text{`TREE(0)`}$.
- `DIFF[1]`: (`NODE(P)` is a variable.) If $\text{`INFO(P)`} = \text{"`X`"}$, set $\text{`Q`} \leftarrow \text{`TREE(1)`}$; otherwise set $\text{`Q`} \leftarrow \text{`TREE(0)`}$.

**Unary operators** (*logarithm and negation*). For these operations, `NODE(P)` has one child, $U$, pointed to by `P1`, and `Q` points to $D(U)$. The values of `P2` and `Q1` before the operation are irrelevant.

- `DIFF[2]`: (`NODE(P)` is "$\ln$".) If $\text{`INFO(Q)`} \ne 0$, set $\text{`Q`} \leftarrow \text{`TREE("/",Q,COPY(P1))`}$.
- `DIFF[3]`: (`NODE(P)` is "$\text{neg}$".) If $\text{`INFO(Q)`} \ne 0$, set $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$.

**Binary operators** (*addition, subtraction, multiplication, division, exponentiation*). For these operations, `NODE(P)` has two children, $U$ and $V$, pointed to respectively by `P1` and `P2`; `Q1` and `Q` point respectively to $D(U)$, $D(V)$.

- `DIFF[4]`: ("$+$" operation.) If $\text{`INFO(Q1)`} = 0$, set $\text{`AVAIL`} \Leftarrow \text{`Q1`}$. Otherwise if $\text{`INFO(Q)`} = 0$, set $\text{`AVAIL`} \Leftarrow \text{`Q`}$ and $\text{`Q`} \leftarrow \text{`Q1`}$; otherwise set $\text{`Q`} \leftarrow \text{`TREE("+",Q1,Q)`}$.
- `DIFF[5]`: ("$-$" operation.) If $\text{`INFO(Q)`} = 0$, set $\text{`AVAIL`} \Leftarrow \text{`Q`}$ and $\text{`Q`} \leftarrow \text{`Q1`}$. Otherwise if $\text{`INFO(Q1)`} = 0$, set $\text{`AVAIL`} \Leftarrow \text{`Q1`}$ and set $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$; otherwise set $\text{`Q`} \leftarrow \text{`TREE("-",Q1,Q)`}$.
- `DIFF[6]`: ("$\times$" operation.) If $\text{`INFO(Q1)`} \ne 0$, set $\text{`Q1`} \leftarrow \text{`MULT(Q1,COPY(P2))`}$. Then if $\text{`INFO(Q)`} \ne 0$, set $\text{`Q`} \leftarrow \text{`MULT(COPY(P1),Q)`}$. Then go to `DIFF[4]`.

Here `MULT(U,V)` is a new function that constructs a tree for $\text{`U`} \times \text{`V`}$ but also makes a test to see if `U` or `V` is equal to $1$:

$$\begin{aligned}
&\text{if } \text{`INFO(U)`} = 1 \text{ and } \text{`TYPE(U)`} = 0, \text{ set } \text{`AVAIL`} \Leftarrow \text{`U`} \text{ and } \text{`MULT(U,V)`} \leftarrow \text{`V`}; \\
&\text{if } \text{`INFO(V)`} = 1 \text{ and } \text{`TYPE(V)`} = 0, \text{ set } \text{`AVAIL`} \Leftarrow \text{`V`} \text{ and } \text{`MULT(U,V)`} \leftarrow \text{`U`}; \\
&\qquad \text{otherwise set } \text{`MULT(U,V)`} \leftarrow \text{`TREE("}\times\text{",U,V)`}.
\end{aligned}$$

- `DIFF[7]`: ("$/$" operation.) If $\text{`INFO(Q1)`} \ne 0$, set

$$\text{`Q1`} \leftarrow \text{`TREE("/",Q1,COPY(P2))`}.$$

Then if $\text{`INFO(Q)`} \ne 0$, set

$$\text{`Q`} \leftarrow \text{`TREE("/",MULT(COPY(P1),Q),TREE("}\uparrow\text{", COPY(P2),TREE(2)))`}.$$

Then go to `DIFF[5]`.

- `DIFF[8]`: ("$\uparrow$" operation.) See exercise 12.

<!-- [Vol. 1 | Book Page 342 | PDF Page 358] -->

We conclude this section by showing how all of the operations above are readily transformed into a computer program, starting "from scratch" with only `MIX` machine language as a basis.

**Program D** (*Differentiation*). The following `MIXAL` program performs Algorithm D, with $\text{rI1} \equiv \text{`P`}$, $\text{rI3} \equiv \text{`P2`}$, $\text{rI4} \equiv \text{`P1`}$, $\text{rI5} \equiv \text{`Q`}$, $\text{rI6} \equiv \text{`Q1`}$. The order of computations has been rearranged a little, for convenience.

| Line | LOC | OP | ADDRESS | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *001* | `*` | `DIFFERENTIATION IN A RIGHT-THREADED TREE` | | |
| *002* | `LLINK` | `EQU` | `4:5` | Definition of fields, see $(10)$ |
| *003* | `RLINK` | `EQU` | `1:2` | |
| *004* | `RLINKT` | `EQU` | `0:2` | |
| *005* | `TYPE` | `EQU` | `3:3` | |
| *006* | `*` | `MAIN CONTROL ROUTINE` | | *D1. Initialize.* |
| *007* | `D1` | `STJ` | `9F` | Treat the whole procedure as a subroutine. |
| *008* | | `LD4` | `Y(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(Y)`}$, prepare to find $\text{`Y`$}$. |
| *009* | `1H` | `ENT2` | `0,4` | $\text{`P`} \leftarrow \text{`P1`}$. |
| *010* | `2H` | `LD4` | `0,2(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(P)`}$. |
| *011* | | `J4NZ` | `1B` | If $\text{`P1`} \ne \Lambda$, repeat. |
| *012* | `D2` | `LD1` | `0,2(TYPE)` | *D2. Differentiate.* |
| *013* | | `JMP` | `*+1,1` | Jump to `DIFF[TYPE(P)]`. |
| *014* | | `JMP` | `CONSTANT` | Switch to table entry for `DIFF[0]`. |
| *015* | | `JMP` | `VARIABLE` | `DIFF[1]`. |
| *016* | | `JMP` | `LN` | `DIFF[2]`. |
| *017* | | `JMP` | `NEG` | `DIFF[3]`. |
| *018* | | `JMP` | `ADD` | `DIFF[4]`. |
| *019* | | `JMP` | `SUB` | `DIFF[5]`. |
| *020* | | `JMP` | `MUL` | `DIFF[6]`. |
| *021* | | `JMP` | `DIV` | `DIFF[7]`. |
| *022* | | `JMP` | `PWR` | `DIFF[8]`. |
| *023* | `D3` | `ST3` | `0,4(RLINK)` | *D3. Restore link.* $\text{`RLINK(P1)`} \leftarrow \text{`P2`}$. |
| *024* | `D4` | `ENT3` | `0,2` | *D4. Advance to $\text{`P`$}$.* $\text{`P2`} \leftarrow \text{`P`}$. |
| *025* | | `LD2` | `0,2(RLINKT)` | $\text{`P`} \leftarrow \text{`RLINKT(P)`}$. |
| *026* | | `J2N` | `1F` | Jump if $\text{`RTAG(P)`} = 1$; |
| *027* | | `ST5` | `0,3(RLINK)` | $\quad$ otherwise set $\text{`RLINK(P2)`} \leftarrow \text{`Q`}$. |
| *028* | | `JMP` | `2B` | Note that `NODE(P$)` will be terminal. |
| *029* | `1H` | `ENN2` | `0,2` | |
| *030* | `D5` | `ENT1` | `-Y,2` | *D5. Done?* |
| *031* | | `LD4` | `0,2(LLINK)` | $\text{`P1`} \leftarrow \text{`LLINK(P)`}$, prepare for step D2. |
| *032* | | `LD6` | `0,4(RLINK)` | $\text{`Q1`} \leftarrow \text{`RLINK(P1)`}$. |
| *033* | | `J1NZ` | `D2` | Jump to D2 if $\text{`P`} \ne \text{`Y`}$; |
| *034* | | `ST5` | `DY(LLINK)` | $\quad$ otherwise set $\text{`LLINK(DY)`} \leftarrow \text{`Q`}$. |
| *035* | | `ENNA` | `DY` | |
| *036* | | `STA` | `0,5(RLINKT)` | $\text{`RLINK(Q)`} \leftarrow \text{`DY`}$, $\text{`RTAG(Q)`} \leftarrow 1$. |
| *037* | `9H` | `JMP` | `*` | Exit from differentiation subroutine. $\blacksquare$ |

The next part of the program contains the basic subroutines `TREE` and `COPY`. The former has three entrances `TREE0`, `TREE1`, and `TREE2`, according to the number of subtrees of the tree being constructed. Regardless of which entrance to the subroutine is used, $\text{rA}$ will contain the address of a special constant indicating

<!-- [Vol. 1 | Book Page 343 | PDF Page 359] -->

what type of node forms the root of the tree being constructed; these special constants appear in lines 105–124.

| Line | LOC | OP | ADDRESS | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *038* | `*` | `BASIC SUBROUTINES FOR TREE CONSTRUCTION` | | |
| *039* | `TREE0` | `STJ` | `9F` | `TREE(rA)` function: |
| *040* | | `JMP` | `2F` | |
| *041* | `TREE1` | `ST1` | `3F(0:2)` | `TREE(rA,rI1)` function: |
| *042* | | `JSJ` | `1F` | |
| *043* | `TREE2` | `STX` | `3F(0:2)` | `TREE(rA,rX,rI1)` function: |
| *044* | `3H` | `ST1` | `*(RLINKT)` | $\text{`RLINK(rX)`} \leftarrow \text{rI1}$, $\text{`RTAG(rX)`} \leftarrow 0$. |
| *045* | `1H` | `STJ` | `9F` | |
| *046* | | `LDXN` | `AVAIL` | |
| *047* | | `JXZ` | `OVERFLOW` | |
| *048* | | `STX` | `0,1(RLINKT)` | $\text{`RLINK(rI1)`} \leftarrow \text{`AVAIL`}$, $\text{`RTAG(rI1)`} \leftarrow 1$. |
| *049* | | `LDX` | `3B(0:2)` | |
| *050* | | `STA` | `*+1(0:2)` | |
| *051* | | `STX` | `*(LLINK)` | Set `LLINK` of next root node. |
| *052* | `2H` | `LD1` | `AVAIL` | $\text{rI1} \Leftarrow \text{`AVAIL`}$. |
| *053* | | `J1Z` | `OVERFLOW` | |
| *054* | | `LDX` | `0,1(LLINK)` | |
| *055* | | `STX` | `AVAIL` | |
| *056* | | `STA` | `*+1(0:2)` | Copy root info to new node. |
| *057* | | `MOVE` | `*(2)` | |
| *058* | | `DEC1` | `2` | Reset $\text{rI1}$ to point to the new root. |
| *059* | `9H` | `JMP` | `*` | Exit from `TREE`, $\text{rI1}$ points to new tree. |
| *060* | `COPYP1` | `ENT1` | `0,4` | `COPY(P1)`, special entrance to `COPY` |
| *061* | | `JSJ` | `COPY` | |
| *062* | `COPYP2` | `ENT1` | `0,3` | `COPY(P2)`, special entrance to `COPY` |
| *063* | `COPY` | `STJ` | `9F` | `COPY(rI1)` function: |
| $\vdots$ | | $\vdots$ | | (see exercise 13) |
| *104* | `9H` | `JMP` | `*` | Exit from `COPY`, $\text{rI1}$ points to new tree. |
| *105* | `CON0` | `CON` | `0` | Node representing the constant "$0$" |
| *106* | | `CON` | `0` | |
| *107* | `CON1` | `CON` | `0` | Node representing "$1$" |
| *108* | | `CON` | `1` | |
| *109* | `CON2` | `CON` | `0` | Node representing "$2$" |
| *110* | | `CON` | `2` | |
| *111* | `LOG` | `CON` | `2(TYPE)` | Node representing "$\ln$" |
| *112* | | `ALF` | `   LN` | |
| *113* | `NEGOP` | `CON` | `3(TYPE)` | Node representing "$\text{neg}$" |
| *114* | | `ALF` | `  NEG` | |
| *115* | `PLUS` | `CON` | `4(TYPE)` | Node representing "$+$" |
| *116* | | `ALF` | `    +` | |
| *117* | `MINUS` | `CON` | `5(TYPE)` | Node representing "$-$" |
| *118* | | `ALF` | `    -` | |
| *119* | `TIMES` | `CON` | `6(TYPE)` | Node representing "$\times$" |
| *120* | | `ALF` | `    *` | |
| *121* | `SLASH` | `CON` | `7(TYPE)` | Node representing "$/$" |
| *122* | | `ALF` | `    /` | |

<!-- [Vol. 1 | Book Page 344 | PDF Page 360] -->

| Line | LOC | OP | ADDRESS | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *123* | `UPARROW` | `CON` | `8(TYPE)` | Node representing "$\uparrow$" |
| *124* | | `ALF` | `   **` | $\blacksquare$ |

The remaining portion of the program corresponds to the differentiation routines `DIFF[0]`, `DIFF[1]`, $\dots$; these routines are written to return control to step D3 after processing a binary operator, otherwise they return to step D4.

| Line | LOC | OP | ADDRESS | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *125* | `*` | `DIFFERENTIATION ROUTINES` | | |
| *126* | `VARIABLE` | `LDX` | `1,2` | |
| *127* | | `ENTA` | `CON1` | |
| *128* | | `CMPX` | `2F` | Is $\text{`INFO(P)`} = \text{"`X`"}$? |
| *129* | | `JE` | `*+2` | If so, call `TREE(1)`. |
| *130* | `CONSTANT` | `ENTA` | `CON0` | Call `TREE(0)`. |
| *131* | | `JMP` | `TREE0` | |
| *132* | `1H` | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{location}$ of new tree. |
| *133* | | `JMP` | `D4` | Return to control routine. |
| *134* | `2H` | `ALF` | `    X` | |
| *135* | `LN` | `LDA` | `1,5` | |
| *136* | | `JAZ` | `D4` | Return to control routine if $\text{`INFO(Q)`} = 0$; |
| *137* | | `JMP` | `COPYP1` | $\quad$ otherwise set $\text{rI1} \leftarrow \text{`COPY(P1)`}$. |
| *138* | | `ENTX` | `0,5` | |
| *139* | | `ENTA` | `SLASH` | |
| *140* | | `JMP` | `TREE2` | $\text{rI1} \leftarrow \text{`TREE("/",Q,rI1)`}$. |
| *141* | | `JMP` | `1B` | $\text{`Q`} \leftarrow \text{rI1}$, return to control. |
| *142* | `NEG` | `LDA` | `1,5` | |
| *143* | | `JAZ` | `D4` | Return if $\text{`INFO(Q)`} = 0$. |
| *144* | | `ENTA` | `NEGOP` | |
| *145* | | `ENT1` | `0,5` | |
| *146* | | `JMP` | `TREE1` | $\text{rI1} \leftarrow \text{`TREE("neg",Q)`}$. |
| *147* | | `JMP` | `1B` | $\text{`Q`} \leftarrow \text{rI1}$, return to control. |
| *148* | `ADD` | `LDA` | `1,6` | |
| *149* | | `JANZ` | `1F` | Jump unless $\text{`INFO(Q1)`} = 0$. |
| *150* | `3H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`Q1`}$. |
| *151* | | `STA` | `0,6(LLINK)` | |
| *152* | | `ST6` | `AVAIL` | |
| *153* | | `JMP` | `D3` | Return to control, binary operator. |
| *154* | `1H` | `LDA` | `1,5` | |
| *155* | | `JANZ` | `1F` | Jump unless $\text{`INFO(Q)`} = 0$. |
| *156* | `2H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`Q`}$. |
| *157* | | `STA` | `0,5(LLINK)` | |
| *158* | | `ST5` | `AVAIL` | |
| *159* | | `ENT5` | `0,6` | $\text{`Q`} \leftarrow \text{`Q1`}$. |
| *160* | | `JMP` | `D3` | Return to control. |
| *161* | `1H` | `ENTA` | `PLUS` | Prepare to call `TREE("+",Q1,Q)`. |
| *162* | `4H` | `ENTX` | `0,6` | |
| *163* | | `ENT1` | `0,5` | |
| *164* | | `JMP` | `TREE2` | |
| *165* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{`TREE("}\pm\text{",Q1,Q)`}$. |
| *166* | | `JMP` | `D3` | Return to control. |
| *167* | `SUB` | `LDA` | `1,5` | |
| *168* | | `JAZ` | `2B` | Jump if $\text{`INFO(Q)`} = 0$. |

<!-- [Vol. 1 | Book Page 345 | PDF Page 361] -->

| Line | LOC | OP | ADDRESS | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *169* | | `LDA` | `1,6` | |
| *170* | | `JANZ` | `1F` | Jump unless $\text{`INFO(Q1)`} = 0$. |
| *171* | | `ENTA` | `NEGOP` | |
| *172* | | `ENT1` | `0,5` | |
| *173* | | `JMP` | `TREE1` | |
| *174* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{`TREE("neg",Q)`}$. |
| *175* | | `JMP` | `3B` | $\text{`AVAIL`} \Leftarrow \text{`Q1`}$ and return. |
| *176* | `1H` | `ENTA` | `MINUS` | Prepare to call `TREE("-",Q1,Q)`. |
| *177* | | `JMP` | `4B` | |
| *178* | `MUL` | `LDA` | `1,6` | |
| *179* | | `JAZ` | `1F` | Jump if $\text{`INFO(Q1)`} = 0$; |
| *180* | | `JMP` | `COPY2` | $\quad$ otherwise set $\text{rI1} \leftarrow \text{`COPY(P2)`}$. |
| *181* | | `ENTA` | `0,6` | |
| *182* | | `JMP` | `MULT` | $\text{rI1} \leftarrow \text{`MULT(Q1,COPY(P2))`}$. |
| *183* | | `ENT6` | `0,1` | $\text{`Q1`} \leftarrow \text{rI1}$. |
| *184* | `1H` | `LDA` | `1,5` | |
| *185* | | `JAZ` | `ADD` | Jump if $\text{`INFO(Q)`} = 0$; |
| *186* | | `JMP` | `COPYP1` | $\quad$ otherwise set $\text{rI1} \leftarrow \text{`COPY(P1)`}$. |
| *187* | | `ENTA` | `0,1` | |
| *188* | | `ENT1` | `0,5` | |
| *189* | | `JMP` | `MULT` | $\text{rI1} \leftarrow \text{`MULT(COPY(P1),Q)`}$. |
| *190* | | `ENT5` | `0,1` | $\text{`Q`} \leftarrow \text{rI1}$. |
| *191* | | `JMP` | `ADD` | |
| *192* | `MULT` | `STJ` | `9F` | `MULT(rA,rI1)` subroutine: |
| *193* | | `STA` | `1F(0:2)` | Let $\text{rA} \equiv \text{`U`}$, $\text{rI1} \equiv \text{`V`}$. |
| *194* | | `ST2` | `8F(0:2)` | Save $\text{rI2}$. |
| *195* | `1H` | `ENT2` | `*` | $\text{rI2} \leftarrow \text{`U`}$. |
| *196* | | `LDA` | `1,2` | Test if $\text{`INFO(U)`} = 1$ |
| *197* | | `DECA` | `1` | |
| *198* | | `JANZ` | `1F` | |
| *199* | | `LDA` | `0,2(TYPE)` | $\quad$ and if $\text{`TYPE(U)`} = 0$. |
| *200* | | `JAZ` | `2F` | |
| *201* | `1H` | `LDA` | `1,1` | If not, test if $\text{`INFO(V)`} = 1$ |
| *202* | | `DECA` | `1` | |
| *203* | | `JANZ` | `1F` | |
| *204* | | `LDA` | `0,1(TYPE)` | $\quad$ and if $\text{`TYPE(V)`} = 0$. |
| *205* | | `JANZ` | `1F` | |
| *206* | | `ST1` | `*+2(0:2)` | If so, interchange $\text{`U`} \leftrightarrow \text{`V`}$. |
| *207* | | `ENT1` | `0,2` | |
| *208* | | `ENT2` | `*` | |
| *209* | `2H` | `LDA` | `AVAIL` | $\text{`AVAIL`} \Leftarrow \text{`U`}$. |
| *210* | | `STA` | `0,2(LLINK)` | |
| *211* | | `ST2` | `AVAIL` | |
| *212* | | `JMP` | `8F` | Result is `V`. |
| *213* | `1H` | `ENTA` | `TIMES` | |
| *214* | | `ENTX` | `0,2` | |
| *215* | | `JMP` | `TREE2` | Result is `TREE("`$\times$`",U,V)`. |
| *216* | `8H` | `ENT2` | `*` | Restore $\text{rI2}$ setting. |
| *217* | `9H` | `JMP` | `*` | Exit `MULT` with result in $\text{rI1}$. $\blacksquare$ |

<!-- [Vol. 1 | Book Page 346 | PDF Page 362] -->

The other two routines `DIV` and `PWR` are similar and they have been left as exercises (see exercises 15 and 16).

### EXERCISES

1. ► $[20]$ The text gives a formal definition of $B(F)$, the binary tree corresponding to a forest $F$. Give a formal definition that reverses the process; in other words, define $F(B)$, the forest corresponding to a binary tree $B$.

2. ► $[20]$ We defined Dewey decimal notation for forests in Section 2.3, and for binary trees in exercise 2.3.1–5. Thus the node "$J$" in $(1)$ is represented by "$2.2.1$", and in the equivalent binary tree $(3)$ it is represented by "$11010$". If possible, give a rule that directly expresses the natural correspondence between trees and binary trees as a correspondence between the Dewey decimal notations.

3. $[22]$ What is the relation between Dewey decimal notation for the nodes of a forest and the preorder and postorder of those nodes?

4. $[19]$ Is the following statement true or false? "The terminal nodes of a tree occur in the same relative position in preorder and postorder."

5. $[23]$ Another correspondence between forests and binary trees could be defined by letting `RLINK(P)` point to the rightmost child of `NODE(P)`, and `LLINK(P)` to the nearest sibling on the left. Let $F$ be a forest that corresponds in this way to a binary tree $B$. What order, on the nodes of $B$, corresponds to (a) preorder (b) postorder on $F$?

6. $[25]$ Let $T$ be a nonempty binary tree in which each node has $0$ or $2$ children. If we regard $T$ as an ordinary tree, it corresponds (via the natural correspondence) to *another* binary tree $T'$. Is there any simple relation between preorder, inorder, and postorder of the nodes of $T$ (as defined for binary trees) and the same three orders for the nodes of $T'$?

7. $[M20]$ A forest may be regarded as a partially ordered set, if we say that each node precedes its descendants in the tree. Are the nodes topologically sorted (as defined in Section 2.2.3) when they are listed in (a) preorder? (b) postorder? (c) reverse preorder? (d) reverse postorder?

8. $[M20]$ Exercise 2.3.1–25 shows how an ordering between the information stored in the individual nodes of a binary tree may be extended to a linear ordering of all binary trees. The same construction leads to an ordering of all trees, under the natural correspondence. Reformulate the definition of that exercise, in terms of trees.

9. $[M21]$ Show that the total number of nonterminal nodes in a forest has a simple relation to the total number of right links equal to $\Lambda$ in the corresponding unthreaded binary tree.

10. $[M23]$ Let $F$ be a forest of trees whose nodes in preorder are $u_1, u_2, \dots, u_n$, and let $F'$ be a forest whose nodes in preorder are $u_1', u_2', \dots, u_{n'}'$. Let $d(u)$ denote the degree (the number of children) of node $u$. In terms of these ideas, formulate and prove a theorem analogous to Theorem 2.3.1A.

11. $[15]$ Draw trees analogous to those shown in $(7)$, corresponding to the formula $y = e^{-x^2}$.

12. $[M21]$ Give specifications for the routine `DIFF[8]` (the "$\uparrow$" operation), which was omitted from the algorithm in the text.

<!-- [Vol. 1 | Book Page 347 | PDF Page 363] -->

13. ► $[26]$ Write a `MIX` program for the `COPY` subroutine (which fits in the program of the text between lines 063–104). [*Hint:* Adapt Algorithm 2.3.1C to the case of right-threaded binary trees, with suitable initial conditions.]

14. ► $[M21]$ How long does it take the program of exercise 13 to copy a tree with $n$ nodes?

15. $[23]$ Write a `MIX` program for the `DIV` routine, corresponding to `DIFF[7]` as specified in the text. (This routine should be added to the program in the text after line 217.)

16. $[24]$ Write a `MIX` program for the `PWR` routine, corresponding to `DIFF[8]` as specified in exercise 12. (This routine should be added to the program in the text after the solution to exercise 15.)

17. $[M40]$ Write a program to do algebraic simplification capable of reducing, for example, $(20)$ or $(21)$ to $(22)$. [*Hints:* Include a new field with each node, representing its coefficient (for summands) or its exponent (for factors in a product). Apply algebraic identities, like replacing $\ln(u \uparrow v)$ by $v \ln u$; remove the operations $-$, $/$, $\uparrow$, and $\text{neg}$ when possible by using equivalent addition or multiplication operations. Make $+$ and $\times$ into $n$-ary instead of binary operators; collect like terms by sorting their operands in tree order (exercise 8); some sums and products will now reduce to zero or unity, presenting perhaps further simplifications. Other adjustments, like replacing a sum of logarithms by the logarithm of a product, also suggest themselves.]

18. ► $[25]$ An oriented tree specified by $n$ links $\text{`PARENT`}[j]$ for $1 \le j \le n$ implicitly defines an ordered tree if the nodes in each family are ordered by their location. Design an efficient algorithm that constructs a doubly linked circular list containing the nodes of this ordered tree in preorder. For example, given

$$\begin{aligned}
j &= 1 \ \ 2 \ \ 3 \ \ 4 \ \ 5 \ \ 6 \ \ 7 \ \ 8 \\
\text{`PARENT`}[j] &= 3 \ \ 8 \ \ 4 \ \ 0 \ \ 4 \ \ 8 \ \ 3 \ \ 4
\end{aligned}$$

your algorithm should produce

$$\begin{aligned}
\text{`LLINK`}[j] &= 3 \ \ 8 \ \ 4 \ \ 6 \ \ 7 \ \ 2 \ \ 1 \ \ 5 \\
\text{`RLINK`}[j] &= 7 \ \ 6 \ \ 1 \ \ 3 \ \ 8 \ \ 4 \ \ 5 \ \ 2
\end{aligned}$$

and it should also report that the root node is $4$.

19. $[M35]$ A *free lattice* is a mathematical system, which (for the purposes of this exercise) can be simply defined as the set of all formulas composed of variables and two abstract binary operators "$\lor$" and "$\land$". A relation "$X \succeq Y$" is defined between certain formulas $X$ and $Y$ in the free lattice by the following rules:
    - **i)** $X \lor Y \succeq W \land Z$ if and only if $X \lor Y \succeq W$ or $X \lor Y \succeq Z$ or $X \succeq W \land Z$ or $Y \succeq W \land Z$;
    - **ii)** $X \land Y \succeq Z$ if and only if $X \succeq Z$ and $Y \succeq Z$;
    - **iii)** $X \succeq Y \lor Z$ if and only if $X \succeq Y$ and $X \succeq Z$;
    - **iv)** $x \succeq Y \land Z$ if and only if $x \succeq Y$ or $x \succeq Z$, when $x$ is a variable;
    - **v)** $X \lor Y \succeq z$ if and only if $X \succeq z$ or $Y \succeq z$, when $z$ is a variable;
    - **vi)** $x \succeq y$ if and only if $x = y$, when $x$ and $y$ are variables.

For example, we find $a \land (b \lor c) \succeq (a \land b) \lor (a \land c) \not\succeq a \land (b \lor c)$.

Design an algorithm that tests whether or not $X \succeq Y$, given two formulas $X$ and $Y$ in the free lattice.

<!-- [Vol. 1 | Book Page 348 | PDF Page 364] -->

20. ► $[M22]$ Prove that if $u$ and $v$ are nodes of a forest, $u$ is an ancestor of $v$ if and only if $u$ precedes $v$ in preorder and $u$ follows $v$ in postorder.

21. $[25]$ Algorithm D controls the differentiation activity for binary operators, unary operators, and nullary operators, thus for trees whose nodes have degree $2$, $1$, and $0$; but it does not indicate explicitly how the control would be handled for ternary operators and nodes of higher degree. (For example, exercise 17 suggests making addition and multiplication into operators with any number of operands.) Is it possible to extend Algorithm D in a simple way so that it will handle operators of degree more than $2$?

22. ► $[M26]$ If $T$ and $T'$ are trees, let us say $T$ *can be embedded in* $T'$, written $T \subseteq T'$, if there is a one-to-one function $f$ from the nodes of $T$ into the nodes of $T'$ such that $f$ preserves both preorder and postorder. (In other words, $u$ precedes $v$ in preorder for $T$ if and only if $f(u)$ precedes $f(v)$ in preorder for $T'$, and the same holds for postorder. See Fig. 25.)

![Fig. 25. One tree embedded in another (see exercise 22).](../../assets/vol1/fig_02_03_02_25.png)

If $T$ has more than one node, let $l(T)$ be the leftmost subtree of $\text{root}(T)$ and let $r(T)$ be the rest of $T$, that is, $T$ with $l(T)$ deleted. Prove that $T$ can be embedded in $T'$ if (i) $T$ has just one node, or (ii) both $T$ and $T'$ have more than one node and either $T \subseteq l(T')$, or $T \subseteq r(T')$, or ($l(T) \subseteq l(T')$ and $r(T) \subseteq r(T')$). Does the converse hold?
