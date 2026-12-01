<!-- [Vol. 1 | Book Page 318 | PDF Page 334] -->

### 2.3.1. Traversing Binary Trees

It is important to acquire a good understanding of the properties of binary trees before making further investigations of trees, since general trees are usually represented in terms of some equivalent binary tree inside a computer.

We have defined a binary tree as a finite set of nodes that either is empty, or consists of a root together with two binary trees. This definition suggests a natural way to represent binary trees within a computer: We can have two links, $\texttt{LLINK}$ and $\texttt{RLINK}$, within each node, and a link variable $\texttt{T}$ that is a "pointer to the tree." If the tree is empty, $\texttt{T} = \Lambda$; otherwise $\texttt{T}$ is the address of the root node of the tree, and $\texttt{LLINK(T)}$, $\texttt{RLINK(T)}$ are pointers to the left and right subtrees of the root, respectively. These rules recursively define the memory representation of any binary tree; for example,

![Binary tree (1)](../../assets/vol1/sec2_3_1_eq1_binary_tree.png)
$$\tag{1}$$

is represented by

![Memory representation (2) of binary tree (1)](../../assets/vol1/sec2_3_1_eq2_memory_representation.png)
$$\tag{2}$$

This simple and natural memory representation accounts for the special importance of binary tree structures. We will see in Section 2.3.2 that general trees can conveniently be represented as binary trees. Moreover, many trees that arise in applications are themselves inherently binary, so binary trees are of interest in their own right.

<!-- [Vol. 1 | Book Page 319 | PDF Page 335] -->

There are many algorithms for manipulation of tree structures, and one idea that occurs repeatedly in these algorithms is the notion of *traversing* or "walking through" a tree. This is a method of examining the nodes of the tree systematically so that each node is visited exactly once. A complete traversal of the tree gives us a linear arrangement of the nodes, and many algorithms are facilitated if we can talk about the "next" node following or preceding a given node in such a sequence.

Three principal ways may be used to traverse a binary tree: We can visit the nodes in *preorder*, *inorder*, or *postorder*. These three methods are defined recursively. When the binary tree is empty, it is "traversed" by doing nothing; otherwise the traversal proceeds in three steps:

$$\begin{array}{l@{\qquad\qquad}l}
\quad\text{Preorder traversal} & \quad\text{Inorder traversal} \\[3pt]
\text{Visit the root} & \text{Traverse the left subtree} \\
\text{Traverse the left subtree} & \text{Visit the root} \\
\text{Traverse the right subtree} & \text{Traverse the right subtree}
\end{array}$$

$$\begin{array}{l}
\quad\text{Postorder traversal} \\[3pt]
\text{Traverse the left subtree} \\
\text{Traverse the right subtree} \\
\text{Visit the root}
\end{array}$$

If we apply these definitions to the binary tree of $(1)$ and $(2)$, we find that the nodes in preorder are
$$A\ \ B\ \ D\ \ C\ \ E\ \ G\ \ F\ \ H\ \ J.\tag{3}$$
(First comes the root $A$, then comes the left subtree

![Left subtree B-D](../../assets/vol1/sec2_3_1_left_subtree_bd.png)

in preorder, and finally we traverse the right subtree in preorder.) For inorder we visit the root between visits to the nodes of each subtree, essentially as though the nodes were "projected" down onto a single horizontal line, and this gives the sequence
$$D\ \ B\ \ A\ \ E\ \ G\ \ C\ \ H\ \ F\ \ J.\tag{4}$$
The postorder for the nodes of this binary tree is, similarly,
$$D\ \ B\ \ G\ \ E\ \ H\ \ J\ \ F\ \ C\ \ A.\tag{5}$$

We will see that these three ways of arranging the nodes of a binary tree into a sequence are extremely important, as they are intimately connected with most of the computer methods for dealing with trees. The names *preorder*, *inorder*, and *postorder* come, of course, from the relative position of the root with respect to its subtrees. In many applications of binary trees, there is symmetry between the meanings of left subtrees and right subtrees, and in such cases the term *symmetric order* is used as a synonym for inorder. Inorder, which puts the root

<!-- [Vol. 1 | Book Page 320 | PDF Page 336] -->

![Fig. 23. Algorithm T for inorder traversal.](../../assets/vol1/fig23_algorithm_t_inorder_traversal.png)

**Fig. 23.** Algorithm T for inorder traversal.

in the middle, is essentially symmetric between left and right: If the binary tree is reflected about a vertical axis, the symmetric order is simply reversed.

A recursively stated definition, such as the one just given for the three basic orders, must be reworked in order to make it directly applicable to computer implementation. General methods for doing this are discussed in Chapter 8; we usually make use of an auxiliary stack, as in the following algorithm:

**Algorithm T** (*Traverse binary tree in inorder*). Let $\texttt{T}$ be a pointer to a binary tree having a representation as in $(2)$; this algorithm visits all the nodes of the binary tree in inorder, making use of an auxiliary stack $\texttt{A}$.

- **T1.** [Initialize.] Set stack $\texttt{A}$ empty, and set the link variable $\texttt{P} \leftarrow \texttt{T}$.
- **T2.** [$\texttt{P} = \Lambda$?] If $\texttt{P} = \Lambda$, go to step T4.
- **T3.** [$\text{Stack} \Leftarrow \texttt{P}$.] (Now $\texttt{P}$ points to a nonempty binary tree that is to be traversed.) Set $\texttt{A} \Leftarrow \texttt{P}$; that is, push the value of $\texttt{P}$ onto stack $\texttt{A}$. (See Section 2.2.1.) Then set $\texttt{P} \leftarrow \texttt{LLINK(P)}$ and return to step T2.
- **T4.** [$\texttt{P} \Leftarrow \text{Stack}$.] If stack $\texttt{A}$ is empty, the algorithm terminates; otherwise set $\texttt{P} \Leftarrow \texttt{A}$.
- **T5.** [Visit $\texttt{P}$.] Visit $\texttt{NODE(P)}$. Then set $\texttt{P} \leftarrow \texttt{RLINK(P)}$ and return to step T2. $\blacksquare$

In the final step of this algorithm, the word "visit" means that we do whatever activity is intended as the tree is being traversed. Algorithm T runs like a coroutine with respect to this other activity: The main program activates the coroutine whenever it wants $\texttt{P}$ to move from one node to its inorder successor. Of course, since this coroutine calls the main routine in only one place, it is not much different from a subroutine (see Section 1.4.2). Algorithm T assumes that the external activity deletes neither $\texttt{NODE(P)}$ nor any of its ancestors from the tree.

The reader should now attempt to play through Algorithm T using the binary tree $(2)$ as a test case, in order to see the reasons behind the procedure. When we get to step T3, we want to traverse the binary tree whose root is indicated by pointer $\texttt{P}$. The idea is to save $\texttt{P}$ on a stack and then to traverse the left subtree; when this has been done, we will get to step T4 and will find the

<!-- [Vol. 1 | Book Page 321 | PDF Page 337] -->

old value of $\texttt{P}$ on the stack again. After visiting the root, $\texttt{NODE(P)}$, in step T5, the remaining job is to traverse the right subtree.

Algorithm T is typical of many other algorithms that we will see later, so it is instructive to look at a formal proof of the remarks made in the preceding paragraph. Let us now attempt to *prove* that Algorithm T traverses a binary tree of $n$ nodes in inorder, by using induction on $n$. Our goal is readily established if we can prove a slightly more general result:

> *Starting at step T2 with $\texttt{P}$ a pointer to a binary tree of $n$ nodes and with the stack $\texttt{A}$ containing $\texttt{A}[1]\ldots\texttt{A}[m]$ for some $m \ge 0$, the procedure of steps T2–T5 will traverse the binary tree in question, in inorder, and will then arrive at step T4 with stack $\texttt{A}$ returned to its original value $\texttt{A}[1]\ldots\texttt{A}[m]$.*

This statement is obviously true when $n = 0$, because of step T2. If $n > 0$, let $\texttt{P}_0$ be the value of $\texttt{P}$ upon entry to step T2. Since $\texttt{P}_0 \ne \Lambda$, we will perform step T3, which means that stack $\texttt{A}$ is changed to $\texttt{A}[1]\ldots\texttt{A}[m]\,\texttt{P}_0$ and $\texttt{P}$ is set to $\texttt{LLINK}(\texttt{P}_0)$. Now the left subtree has fewer than $n$ nodes, so by induction we will traverse the left subtree in inorder and will ultimately arrive at step T4 with $\texttt{A}[1]\ldots\texttt{A}[m]\,\texttt{P}_0$ on the stack. Step T4 returns the stack to $\texttt{A}[1]\ldots\texttt{A}[m]$ and sets $\texttt{P} \leftarrow \texttt{P}_0$. Step T5 now visits $\texttt{NODE}(\texttt{P}_0)$ and sets $\texttt{P} \leftarrow \texttt{RLINK}(\texttt{P}_0)$. Now the right subtree has fewer than $n$ nodes, so by induction we will traverse the right subtree in inorder and arrive at step T4 as required. The tree has been traversed in inorder, by the definition of that order. This completes the proof.

An almost identical algorithm may be formulated that traverses binary trees in preorder (see exercise 12). It is slightly more difficult to achieve the traversal in postorder (see exercise 13), and for this reason postorder is not as important for binary trees as the others are.

It is convenient to define a new notation for the successors and predecessors of nodes in these various orders. If $\texttt{P}$ points to a node of a binary tree, let
$$\begin{aligned}
\texttt{P*} &= \text{address of successor of } \texttt{NODE(P)} \text{ in preorder;} \\
\texttt{P\$} &= \text{address of successor of } \texttt{NODE(P)} \text{ in inorder;} \\
\texttt{P}\sharp &= \text{address of successor of } \texttt{NODE(P)} \text{ in postorder;} \\
\texttt{*P} &= \text{address of predecessor of } \texttt{NODE(P)} \text{ in preorder;} \\
\texttt{\$P} &= \text{address of predecessor of } \texttt{NODE(P)} \text{ in inorder;} \\
\sharp\texttt{P} &= \text{address of predecessor of } \texttt{NODE(P)} \text{ in postorder.}
\end{aligned}\tag{6}$$
If there is no such successor or predecessor of $\texttt{NODE(P)}$, the value $\texttt{LOC(T)}$ is generally used, where $\texttt{T}$ is an external pointer to the tree in question. We have $\texttt{*(P*)} = \texttt{(*P)*} = \texttt{P}$, $\texttt{\$(P\$)} = \texttt{(\$P)\$} = \texttt{P}$, and $\sharp(\texttt{P}\sharp) = (\sharp\texttt{P})\sharp = \texttt{P}$. As an example of this notation, let $\texttt{INFO(P)}$ be the letter shown in $\texttt{NODE(P)}$ in the tree $(2)$; then if $\texttt{P}$ points to the root, we have $\texttt{INFO(P)} = A$, $\texttt{INFO(P*)} = B$, $\texttt{INFO(P\$)} = E$, $\texttt{INFO(\$P)} = B$, $\texttt{INFO}(\sharp\texttt{P}) = C$, and $\texttt{P}\sharp = \texttt{*P} = \texttt{LOC(T)}$.

At this point the reader will perhaps experience a feeling of insecurity about the intuitive meanings of $\texttt{P*}$, $\texttt{P\$}$, etc. As we proceed further, the ideas will gradually become clearer; exercise 16 at the end of this section may also be of help. The "$\texttt{\$}$" in "$\texttt{P\$}$" is meant to suggest the letter S, for "symmetric order."

<!-- [Vol. 1 | Book Page 322 | PDF Page 338] -->

There is an important alternative to the memory representation of binary trees given in $(2)$, which is somewhat analogous to the difference between circular lists and straight one-way lists. Notice that there are more null links than other pointers in the tree $(2)$, and indeed this is true of any binary tree represented by the conventional method (see exercise 14). But we don't really need to waste all that memory space. For example, we could store two "tag" indicators with each node, which would tell in just two bits of memory whether or not the $\texttt{LLINK}$ or $\texttt{RLINK}$, or both, are null; the memory space for terminal links could then be used for other purposes.

An ingenious use of this extra space has been suggested by A. J. Perlis and C. Thornton, who devised the so-called *threaded* tree representation. In this method, terminal links are replaced by "threads" to other parts of the tree, as an aid to traversal. The threaded tree equivalent to $(2)$ is

![Threaded tree (7) equivalent to (2)](../../assets/vol1/sec2_3_1_eq7_threaded_tree.png)
$$\tag{7}$$

Here dotted lines represent the "threads," which always go to a higher node of the tree. *Every* node now has two links: Some nodes, like $C$, have two ordinary links to left and right subtrees; other nodes, like $H$, have two thread links; and some nodes have one link of each type. The special threads emanating from $D$ and $J$ will be explained later. They appear in the "leftmost" and "rightmost" nodes.

In the memory representation of a threaded binary tree it is necessary to distinguish between the dotted and solid links; this can be done as suggested above by two additional one-bit fields in each node, $\texttt{LTAG}$ and $\texttt{RTAG}$. The threaded representation may be defined precisely as follows:

$$\begin{array}{l@{\qquad}l}
\text{Unthreaded representation} & \quad\text{Threaded representation} \\[3pt]
\quad\texttt{LLINK(P)} = \Lambda & \texttt{LTAG(P)} = 1,\ \ \texttt{LLINK(P)} = \texttt{\$P} \\
\quad\texttt{LLINK(P)} = \texttt{Q} \ne \Lambda & \texttt{LTAG(P)} = 0,\ \ \texttt{LLINK(P)} = \texttt{Q} \\
\quad\texttt{RLINK(P)} = \Lambda & \texttt{RTAG(P)} = 1,\ \ \texttt{RLINK(P)} = \texttt{P\$} \\
\quad\texttt{RLINK(P)} = \texttt{Q} \ne \Lambda & \texttt{RTAG(P)} = 0,\ \ \texttt{RLINK(P)} = \texttt{Q}
\end{array}$$

According to this definition, each new thread link points directly to the predecessor or successor of the node in question, in symmetric order (inorder). Figure 24 illustrates the general orientation of thread links in any binary tree.

In some algorithms it can be guaranteed that the root of any subtree always will appear in a lower memory location than the other nodes of the subtree. Then $\texttt{LTAG(P)}$ will be $1$ if and only if $\texttt{LLINK(P)} < \texttt{P}$, so $\texttt{LTAG}$ will be redundant. The $\texttt{RTAG}$ bit will be redundant for the same reason.

<!-- [Vol. 1 | Book Page 323 | PDF Page 339] -->

![Fig. 24. General orientation of left and right thread links in a threaded binary tree.](../../assets/vol1/fig24_thread_links_orientation.png)

**Fig. 24.** General orientation of left and right thread links in a threaded binary tree. Wavy lines indicate links or threads to other parts of the tree.

The great advantage of threaded trees is that traversal algorithms become simpler. For example, the following algorithm calculates $\texttt{P\$}$, given $\texttt{P}$:

**Algorithm S** (*Symmetric (inorder) successor in a threaded binary tree*). If $\texttt{P}$ points to a node of a threaded binary tree, this algorithm sets $\texttt{Q} \leftarrow \texttt{P\$}$.

- **S1.** [$\texttt{RLINK(P)}$ a thread?] Set $\texttt{Q} \leftarrow \texttt{RLINK(P)}$. If $\texttt{RTAG(P)} = 1$, terminate the algorithm.
- **S2.** [Search to left.] If $\texttt{LTAG(Q)} = 0$, set $\texttt{Q} \leftarrow \texttt{LLINK(Q)}$ and repeat this step. Otherwise the algorithm terminates. $\blacksquare$

Notice that no stack is needed here to accomplish what was done using a stack in Algorithm T. In fact, the ordinary representation $(2)$ makes it impossible to find $\texttt{P\$}$ efficiently, given only the address of a random point $\texttt{P}$ in the tree. Since no links point upward in an unthreaded representation, there is no clue to what nodes are above a given node, unless we retain a history of how we reached that point. The stack in Algorithm T provides the necessary history when threads are absent.

We claim that Algorithm S is "efficient," although this property is not immediately obvious, since step S2 can be executed any number of times. In view of the loop in step S2, would it perhaps be faster to use a stack after all,

<!-- [Vol. 1 | Book Page 324 | PDF Page 340] -->

as Algorithm T does? To investigate this question, we will consider the average number of times that step S2 must be performed if $\texttt{P}$ is a "random" point in the tree; or what is the same, we will determine the total number of times that step S2 is performed if Algorithm S is used repeatedly to traverse an entire tree.

At the same time as this analysis is being carried out, it will be instructive to study complete programs for both Algorithms S and T. As usual, we should be careful to set all of our algorithms up so that they work properly with empty binary trees; and if $\texttt{T}$ is the pointer to the tree, we would like to have $\texttt{LOC(T)*}$ and $\texttt{LOC(T)\$}$ be the *first* nodes in preorder or symmetric order, respectively. For threaded trees, it turns out that things will work nicely if $\texttt{NODE(LOC(T))}$ is made into a "list head" for the tree, with
$$\begin{aligned}
\texttt{LLINK(HEAD)} &= \texttt{T}, & \qquad \texttt{LTAG(HEAD)} &= 0, \\
\texttt{RLINK(HEAD)} &= \texttt{HEAD}, & \qquad \texttt{RTAG(HEAD)} &= 0.
\end{aligned}\tag{8}$$
(Here $\texttt{HEAD}$ denotes $\texttt{LOC(T)}$, the address of the list head.) An empty threaded tree will satisfy the conditions
$$\texttt{LLINK(HEAD)} = \texttt{HEAD},\qquad \texttt{LTAG(HEAD)} = 1.\tag{9}$$
The tree grows by having nodes inserted to the *left* of the list head. (These initial conditions are primarily dictated by the algorithm to compute $\texttt{P*}$, which appears in exercise 17.) In accordance with these conventions, the computer representation for the binary tree $(1)$, as a threaded tree, is

![Computer representation (10) of threaded tree with List head](../../assets/vol1/sec2_3_1_eq10_threaded_memory_representation.png)
$$\tag{10}$$

With these preliminaries out of the way, we are now ready to consider $\text{MIX}$ versions of Algorithms S and T. The following programs assume that binary tree nodes have the two-word form
$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{LTAG} & \multicolumn{2}{c|}{\texttt{LLINK}} & \multicolumn{2}{c|}{\texttt{INFO1}} \\
\hline
\texttt{RTAG} & \multicolumn{2}{c|}{\texttt{RLINK}} & \multicolumn{2}{c|}{\texttt{INFO2}} \\
\hline
\end{array}\;.$$
In an unthreaded tree, $\texttt{LTAG}$ and $\texttt{RTAG}$ will always be "$\texttt{+}$" and terminal links will be represented by zero. In a threaded tree, we will use "$\texttt{+}$" for tags that are $0$ and "$\texttt{-}$" for tags that are $1$. The abbreviations $\texttt{LLINKT}$ and $\texttt{RLINKT}$ will be used to stand for the combined $\texttt{LTAG-LLINK}$ and $\texttt{RTAG-RLINK}$ fields, respectively.

<!-- [Vol. 1 | Book Page 325 | PDF Page 341] -->

> $\text{[Under Construction]}$ *The two tag bits occupy otherwise-unused sign positions of a $\text{MIX}$ word, so they cost nothing in memory space. Similarly, with the $\text{MMIX}$ computer we will be able to use the least significant bits of link fields as tag bits that come "for free," because pointer values will generally be even, and because $\text{MMIX}$ will make it easy to ignore the low-order bits when addressing memory.*

The following two programs traverse a binary tree in symmetric order (that is, inorder), jumping to location $\texttt{VISIT}$ periodically with index register $5$ pointing to the node that is currently of interest.

**Program T.** In this implementation of Algorithm T, the stack is kept in locations $\texttt{A} + 1, \texttt{A} + 2, \ldots, \texttt{A} + \texttt{MAX}$; $\text{rI6}$ is the stack pointer and $\text{rI5} \equiv \texttt{P}$. $\texttt{OVERFLOW}$ occurs if the stack grows too large. The program has been rearranged slightly from Algorithm T (step T2 appears thrice), so that the test for an empty stack need not be made when going directly from T3 to T2 to T4.

$$\begin{array}{rlllll}
\mathit{01} & \texttt{LLINK} & \texttt{EQU} & \texttt{1:2} & & \\
\mathit{02} & \texttt{RLINK} & \texttt{EQU} & \texttt{1:2} & & \\
\mathit{03} & \texttt{T1} & \texttt{LD5} & \texttt{HEAD(LLINK)} & 1 & \underline{\text{T1. Initialize.}}\ \text{Set } \texttt{P} \leftarrow \texttt{T}. \\
\mathit{04} & \texttt{T2A} & \texttt{J5Z} & \texttt{DONE} & 1 & \text{Stop if } \texttt{P} = \Lambda. \\
\mathit{05} & & \texttt{ENT6} & \texttt{0} & 1 & \\
\mathit{06} & \texttt{T3} & \texttt{DEC6} & \texttt{MAX} & n & \underline{\text{T3. Stack} \Leftarrow \texttt{P}.} \\
\mathit{07} & & \texttt{J6NN} & \texttt{OVERFLOW} & n & \text{Has that stack reached capacity?} \\
\mathit{08} & & \texttt{INC6} & \texttt{MAX+1} & n & \text{If not, increase the stack pointer.} \\
\mathit{09} & & \texttt{ST5} & \texttt{A,6} & n & \text{Store } \texttt{P} \text{ in the stack.} \\
\mathit{10} & & \texttt{LD5} & \texttt{0,5(LLINK)} & n & \texttt{P} \leftarrow \texttt{LLINK(P)}. \\
\mathit{11} & \texttt{T2B} & \texttt{J5NZ} & \texttt{T3} & n & \text{To T3 if } \texttt{P} \ne \Lambda. \\
\mathit{12} & \texttt{T4} & \texttt{LD5} & \texttt{A,6} & n & \underline{\text{T4. } \texttt{P} \Leftarrow \text{Stack.}} \\
\mathit{13} & & \texttt{DEC6} & \texttt{1} & n & \text{Decrease the stack pointer.} \\
\mathit{14} & \texttt{T5} & \texttt{JMP} & \texttt{VISIT} & n & \underline{\text{T5. Visit } \texttt{P}.} \\
\mathit{15} & & \texttt{LD5} & \texttt{1,5(RLINK)} & n & \texttt{P} \leftarrow \texttt{RLINK(P)}. \\
\mathit{16} & \texttt{T2C} & \texttt{J5NZ} & \texttt{T3} & n & \underline{\text{T2. } \texttt{P} = \Lambda\text{?}} \\
\mathit{17} & & \texttt{J6NZ} & \texttt{T4} & a & \text{Test if the stack is empty.} \\
\mathit{18} & \texttt{DONE} & \ldots & & & \blacksquare
\end{array}$$

**Program S.** Algorithm S has been augmented with initialization and termination conditions to make this program comparable to Program T.

$$\begin{array}{rlllll}
\mathit{01} & \texttt{LLINKT} & \texttt{EQU} & \texttt{0:2} & & \\
\mathit{02} & \texttt{RLINKT} & \texttt{EQU} & \texttt{0:2} & & \\
\mathit{03} & \texttt{S0} & \texttt{ENT5} & \texttt{HEAD} & 1 & \underline{\text{S0. Initialize.}}\ \text{Set } \texttt{P} \leftarrow \texttt{HEAD}. \\
\mathit{04} & & \texttt{JMP} & \texttt{2F} & 1 & \\
\mathit{05} & \texttt{S3} & \texttt{JMP} & \texttt{VISIT} & n & \underline{\text{S3. Visit } \texttt{P}.} \\
\mathit{06} & \texttt{S1} & \texttt{LD5N} & \texttt{1,5(RLINKT)} & n & \underline{\text{S1. } \texttt{RLINK(P)}\text{ a thread?}} \\
\mathit{07} & & \texttt{J5NN} & \texttt{1F} & n & \text{Jump if } \texttt{RTAG(P)} = 1. \\
\mathit{08} & & \texttt{ENN6} & \texttt{0,5} & n - a & \text{Otherwise set } \texttt{Q} \leftarrow \texttt{RLINK(P)}. \\
\mathit{09} & \texttt{S2} & \texttt{ENT5} & \texttt{0,6} & n & \underline{\text{S2. Search to left.}}\ \text{Set } \texttt{P} \leftarrow \texttt{Q}. \\
\mathit{10} & \texttt{2H} & \texttt{LD6} & \texttt{0,5(LLINKT)} & n + 1 & \texttt{Q} \leftarrow \texttt{LLINKT(P)}. \\
\mathit{11} & & \texttt{J6P} & \texttt{S2} & n + 1 & \text{If } \texttt{LTAG(P)} = 0\text{, repeat.} \\
\mathit{12} & \texttt{1H} & \texttt{ENT6} & \texttt{-HEAD,5} & n + 1 & \\
\mathit{13} & & \texttt{J6NZ} & \texttt{S3} & n + 1 & \text{Visit unless } \texttt{P} = \texttt{HEAD}.\quad\blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 326 | PDF Page 342] -->

An analysis of the running time appears with the code above. These quantities are easy to determine, using Kirchhoff's law and the facts that
- **i)** in Program T, the number of insertions onto the stack must equal the number of deletions;
- **ii)** in Program S, the $\texttt{LLINK}$ and $\texttt{RLINK}$ of each node are examined precisely once;
- **iii)** the number of "visits" is the number of nodes in the tree.

The analysis tells us Program T takes $15n + a + 4$ units of time, and Program S takes $11n - a + 7$ units, where $n$ is the number of nodes in the tree and $a$ is the number of terminal right links (nodes with no right subtree). The quantity $a$ can be as low as $1$, assuming that $n \ne 0$, and it can be as high as $n$. If left and right are symmetrical, the average value of $a$ is $(n + 1)/2$, as a consequence of facts proved in exercise 14.

The principal conclusions we may reach on the basis of this analysis are that
- **i)** Step S2 of Algorithm S is performed only *once* on the average per execution of that algorithm, if $\texttt{P}$ is a random node of the tree.
- **ii)** Traversal is slightly faster for threaded trees, because it requires no stack manipulation.
- **iii)** Algorithm T needs more memory space than Algorithm S because of the auxiliary stack required. In Program T we kept the stack in consecutive memory locations; therefore we needed to put an arbitrary bound on its size. It would be very embarrassing if this bound were exceeded, so it must be set reasonably large (see exercise 10); thus the memory requirement of Program T is significantly more than Program S. Not infrequently a complex computer application will be independently traversing several trees at once, and a separate stack will be needed for each tree under Program T. This suggests that Program T might use linked allocation for its stack (see exercise 20); its execution time then becomes $30n + a + 4$ units, roughly twice as slow as before, although the traversal speed may not be terribly important when the execution time for the other coroutine is added in. Still another alternative is to keep the stack links within the tree itself in a tricky way, as discussed in exercise 21.
- **iv)** Algorithm S is, of course, more general than Algorithm T, since it allows us to go from $\texttt{P}$ to $\texttt{P\$}$ when we are not necessarily traversing the entire binary tree.

So a threaded binary tree is decidedly superior to an unthreaded one, with respect to traversal. These advantages are offset in some applications by the slightly increased time needed to insert and delete nodes in a threaded tree. It is also sometimes possible to save memory space by "sharing" common subtrees with an unthreaded representation, while threaded trees require adherence to a strict tree structure with no overlapping of subtrees.

Thread links can also be used to compute $\texttt{P*}$, $\texttt{\$P}$, and $\sharp\texttt{P}$ with efficiency comparable to that of Algorithm S. The functions $\texttt{*P}$ and $\texttt{P}\sharp$ are slightly harder

<!-- [Vol. 1 | Book Page 327 | PDF Page 343] -->

to compute, just as they are for unthreaded tree representations. The reader is urged to work exercise 17.

Most of the usefulness of threaded trees would disappear if it were hard to set up the thread links in the first place. What makes the idea really work is that threaded trees grow almost as easily as ordinary ones do. We have the following algorithm:

**Algorithm I** (*Insertion into a threaded binary tree*). This algorithm attaches a single node, $\texttt{NODE(Q)}$, as the right subtree of $\texttt{NODE(P)}$, if the right subtree is empty (that is, if $\texttt{RTAG(P)} = 1$); otherwise it inserts $\texttt{NODE(Q)}$ between $\texttt{NODE(P)}$ and $\texttt{NODE(RLINK(P))}$, making the latter node the right child of $\texttt{NODE(Q)}$. The binary tree in which the insertion takes place is assumed to be threaded as in $(10)$; for a modification, see exercise 23.

- **I1.** [Adjust tags and links.] Set $\texttt{RLINK(Q)} \leftarrow \texttt{RLINK(P)}$, $\texttt{RTAG(Q)} \leftarrow \texttt{RTAG(P)}$, $\texttt{RLINK(P)} \leftarrow \texttt{Q}$, $\texttt{RTAG(P)} \leftarrow 0$, $\texttt{LLINK(Q)} \leftarrow \texttt{P}$, $\texttt{LTAG(Q)} \leftarrow 1$.
- **I2.** [Was $\texttt{RLINK(P)}$ a thread?] If $\texttt{RTAG(Q)} = 0$, set $\texttt{LLINK(Q\$)} \leftarrow \texttt{Q}$. (Here $\texttt{Q\$}$ is determined by Algorithm S, which will work properly even though $\texttt{LLINK(Q\$)}$ now points to $\texttt{NODE(P)}$ instead of $\texttt{NODE(Q)}$. This step is necessary only when inserting into the midst of a threaded tree instead of merely inserting a new leaf.) $\blacksquare$

By reversing the roles of left and right (in particular, by replacing $\texttt{Q\$}$ by $\texttt{\$Q}$ in step I2), we obtain an algorithm that inserts to the left in a similar way.

Our discussion of threaded binary trees so far has made use of thread links both to the left and to the right. There is an important middle ground between the completely unthreaded and completely threaded methods of representation: A *right-threaded binary tree* combines the two approaches by making use of threaded $\texttt{RLINK}$s, while representing empty left subtrees by $\texttt{LLINK} = \Lambda$. (Similarly, a left-threaded binary tree threads only the null $\texttt{LLINK}$s.) Algorithm S does not make essential use of threaded $\texttt{LLINK}$s; if we change the test "$\texttt{LTAG} = 0$" in step S2 to "$\texttt{LLINK} \ne \Lambda$", we obtain an algorithm for traversing right-threaded binary trees in symmetric order. Program S works without change in the right-threaded case. A great many applications of binary tree structures require only a left-to-right traversal of trees using the functions $\texttt{P\$}$ and/or $\texttt{P*}$, and for these applications there is no need to thread the $\texttt{LLINK}$s. We have described threading in both the left and right directions in order to indicate the symmetry and possibilities of the situation, but in practice one-sided threading is much more common.

Let us now consider an important property of binary trees, and its connection to traversal. Two binary trees $T$ and $T'$ are said to be *similar* if they have the same structure; formally, this means that (a) they are both empty, or (b) they are both nonempty and their left and right subtrees are respectively similar. Similarity means, informally, that the diagrams of $T$ and $T'$ have the same "shape." Another way to phrase similarity is to say that there is a one-to-one correspondence between the nodes of $T$ and $T'$ that preserves the structure:

<!-- [Vol. 1 | Book Page 328 | PDF Page 344] -->

If nodes $u_1$ and $u_2$ in $T$ correspond respectively to $u'_1$ and $u'_2$ in $T'$, then $u_1$ is in the left subtree of $u_2$ if and only if $u'_1$ is in the left subtree of $u'_2$, and the same is true for right subtrees.

The binary trees $T$ and $T'$ are said to be *equivalent* if they are similar and if corresponding nodes contain the same information. Formally, let $\text{info}(u)$ denote the information contained in a node $u$; the trees are equivalent if and only if (a) they are both empty, or (b) they are both nonempty and $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$ and their left and right subtrees are respectively equivalent.

As examples of these definitions, consider the four binary trees

![Four binary trees illustrating similarity and equivalence](../../assets/vol1/sec2_3_1_four_binary_trees.png)

in which the first two are dissimilar. The second, third, and fourth are similar and, in fact, the second and fourth are equivalent.

Some computer applications involving tree structures require an algorithm to decide whether two binary trees are similar or equivalent. The following theorem is useful in this regard:

**Theorem A.** *Let the nodes of binary trees $T$ and $T'$ be respectively*
$$u_1, u_2, \ldots, u_n \qquad\text{and}\qquad u'_1, u'_2, \ldots, u'_{n'}$$
*in preorder. For any node $u$ let*
$$\begin{aligned}
l(u) &= 1 \quad\text{if } u \text{ has a nonempty left subtree,} &\quad l(u) &= 0 \quad\text{otherwise;} \\
r(u) &= 1 \quad\text{if } u \text{ has a nonempty right subtree,} &\quad r(u) &= 0 \quad\text{otherwise.}
\end{aligned}\tag{11}$$
*Then $T$ and $T'$ are similar if and only if $n = n'$ and*
$$l(u_j) = l(u'_j),\qquad r(u_j) = r(u'_j)\qquad\text{for } 1 \le j \le n.\tag{12}$$
*Moreover, $T$ and $T'$ are equivalent if and only if in addition we have*
$$\text{info}(u_j) = \text{info}(u'_j)\qquad\text{for } 1 \le j \le n.\tag{13}$$

Notice that $l$ and $r$ are the contents of the $\texttt{LTAG}$ and $\texttt{RTAG}$ bits in a threaded tree. This theorem characterizes any binary tree structure in terms of two sequences of $0$s and $1$s.

*Proof.* It is clear that the condition for equivalence of binary trees will follow immediately if we prove the condition for similarity; furthermore the conditions $n = n'$ and $(12)$ are certainly necessary, since corresponding nodes of similar trees must have the same position in preorder. Therefore it suffices to prove that the conditions $(12)$ and $n = n'$ are sufficient to guarantee the similarity of $T$ and $T'$. The proof is by induction on $n$, using the following auxiliary result:

<!-- [Vol. 1 | Book Page 329 | PDF Page 345] -->

**Lemma P.** *Let the nodes of a nonempty binary tree be $u_1, u_2, \ldots, u_n$ in preorder, and let $f(u) = l(u) + r(u) - 1$. Then*
$$f(u_1) + f(u_2) + \cdots + f(u_n) = -1,\quad\text{and}\quad f(u_1) + \cdots + f(u_k) \ge 0,\ \ 1 \le k < n.\tag{14}$$

*Proof.* The result is clear for $n = 1$. If $n > 1$, the binary tree consists of its root $u_1$ and further nodes. If $f(u_1) = 0$, then either the left subtree or the right subtree is empty, so the condition is obviously true by induction. If $f(u_1) = 1$, let the left subtree have $n_l$ nodes; by induction we have
$$f(u_1) + \cdots + f(u_k) > 0\quad\text{for } 1 \le k \le n_l,\qquad f(u_1) + \cdots + f(u_{n_l+1}) = 0,\tag{15}$$
and the condition $(14)$ is again evident. $\blacksquare$

(For other theorems analogous to Lemma P, see the discussion of Polish notation in Chapter 10.)

To complete the proof of Theorem A, we note that the theorem is clearly true when $n = 0$. If $n > 0$, the definition of preorder implies that $u_1$ and $u'_1$ are the respective roots of their trees, and there are integers $n_l$ and $n'_l$ (the sizes of the left subtrees) such that
$$\begin{aligned}
&u_2, \ldots, u_{n_l+1}\ \text{and}\ u'_2, \ldots, u'_{n'_l+1}\ \text{are the left subtrees of } T \text{ and } T'; \\
&u_{n_l+2}, \ldots, u_n\ \text{and}\ u'_{n'_l+2}, \ldots, u'_n\ \text{are the right subtrees of } T \text{ and } T'.
\end{aligned}$$
The proof by induction will be complete if we can show $n_l = n'_l$. There are three cases:

- if $l(u_1) = 0$, then $n_l = 0 = n'_l$;
- if $l(u_1) = 1$, $r(u_1) = 0$, then $n_l = n - 1 = n'_l$;
- if $l(u_1) = r(u_1) = 1$, then by Lemma P we can find the least $k > 0$ such that $f(u_1) + \cdots + f(u_k) = 0$; and $n_l = k - 1 = n'_l$ (see $(15)$). $\blacksquare$

As a consequence of Theorem A, we can test two threaded binary trees for equivalence or similarity by simply traversing them in preorder and checking the $\texttt{INFO}$ and $\texttt{TAG}$ fields. Some interesting extensions of Theorem A have been obtained by A. J. Blikle, *Bull. de l'Acad. Polonaise des Sciences*, Série des Sciences Math., Astr., Phys., **14** (1966), 203–208; he considered an infinite class of possible traversal orders, only six of which (including preorder) were called "addressless" because of their simple properties.

We conclude this section by giving a typical, yet basic, algorithm for binary trees, one that makes a copy of a binary tree into different memory locations.

**Algorithm C** (*Copy a binary tree*). Let $\texttt{HEAD}$ be the address of the list head of a binary tree $T$; thus, $T$ is the left subtree of $\texttt{HEAD}$, reached via $\texttt{LLINK(HEAD)}$. Let $\texttt{NODE(U)}$ be a node with an empty left subtree. This algorithm makes a copy of $T$ and the copy becomes the left subtree of $\texttt{NODE(U)}$. In particular, if $\texttt{NODE(U)}$ is the list head of an empty binary tree, this algorithm changes the empty tree into a copy of $T$.

- **C1.** [Initialize.] Set $\texttt{P} \leftarrow \texttt{HEAD}$, $\texttt{Q} \leftarrow \texttt{U}$. Go to C4.

<!-- [Vol. 1 | Book Page 330 | PDF Page 346] -->

- **C2.** [Anything to right?] If $\texttt{NODE(P)}$ has a nonempty right subtree, set $\texttt{R} \Leftarrow \texttt{AVAIL}$, and attach $\texttt{NODE(R)}$ to the right of $\texttt{NODE(Q)}$. (At the beginning of step C2, the right subtree of $\texttt{NODE(Q)}$ was empty.)
- **C3.** [Copy $\texttt{INFO}$.] Set $\texttt{INFO(Q)} \leftarrow \texttt{INFO(P)}$. (Here $\texttt{INFO}$ denotes all parts of the node that are to be copied, except for the links.)
- **C4.** [Anything to left?] If $\texttt{NODE(P)}$ has a nonempty left subtree, set $\texttt{R} \Leftarrow \texttt{AVAIL}$, and attach $\texttt{NODE(R)}$ to the left of $\texttt{NODE(Q)}$. (At the beginning of step C4, the left subtree of $\texttt{NODE(Q)}$ was empty.)
- **C5.** [Advance.] Set $\texttt{P} \leftarrow \texttt{P*}$, $\texttt{Q} \leftarrow \texttt{Q*}$.
- **C6.** [Test if complete.] If $\texttt{P} = \texttt{HEAD}$ (or equivalently if $\texttt{Q} = \texttt{RLINK(U)}$, assuming that $\texttt{NODE(U)}$ has a nonempty right subtree), the algorithm terminates; otherwise go to step C2. $\blacksquare$

This simple algorithm shows a typical application of tree traversal. The description here applies to threaded, unthreaded, or partially threaded trees. Step C5 requires the calculation of preorder successors $\texttt{P*}$ and $\texttt{Q*}$; for unthreaded trees, this generally is done with an auxiliary stack. A proof of the validity of Algorithm C appears in exercise 29; a $\text{MIX}$ program corresponding to this algorithm in the case of a right-threaded binary tree appears in exercise 2.3.2–13. For threaded trees, the "attaching" in steps C2 and C4 is done using Algorithm I.

The exercises that follow include quite a few topics of interest relating to the material of this section.

> *Binary or dichotomous systems, although regulated by a principle, are among the most artificial arrangements that have ever been invented.*
> — WILLIAM SWAINSON, *A Treatise on the Geography and Classification of Animals* (1835)

### EXERCISES

**1.** $[01]$ In the binary tree $(2)$, let $\texttt{INFO(P)}$ denote the letter stored in $\texttt{NODE(P)}$. What is $\texttt{INFO(LLINK(RLINK(RLINK(T))))}$?

**2.** $[11]$ List the nodes of the binary tree

![Exercise 2 binary tree](../../assets/vol1/sec2_3_1_ex2_tree.png)

in (a) preorder; (b) symmetric order; (c) postorder.

**3.** $[20]$ Is the following statement true or false? "The terminal nodes of a binary tree occur in the same relative position in preorder, inorder, and postorder."

**► 4.** $[20]$ The text defines three basic orders for traversing a binary tree; another alternative would be to proceed in three steps as follows:
- **a)** Visit the root,
- **b)** traverse the right subtree,
- **c)** traverse the left subtree,

using the same rule recursively on all nonempty subtrees. Does this new order bear any simple relation to the three orders already discussed?

<!-- [Vol. 1 | Book Page 331 | PDF Page 347] -->

**5.** $[22]$ The nodes of a binary tree may be identified by a sequence of zeros and ones, in a notation analogous to "Dewey decimal notation" for trees, as follows: The root (if present) is represented by the sequence "$1$". Roots (if present) of the left and right subtrees of the node represented by $\alpha$ are respectively represented by $\alpha 0$ and $\alpha 1$. For example, the node $H$ in $(1)$ would have the representation "$1110$". (See exercise 2.3–15.)

Show that preorder, inorder, and postorder can be described conveniently in terms of this notation.

**6.** $[M22]$ Suppose that a binary tree has $n$ nodes that are $u_1 u_2 \ldots u_n$ in preorder and $u_{p_1} u_{p_2} \ldots u_{p_n}$ in inorder. Show that the permutation $p_1 p_2 \ldots p_n$ can be obtained by passing $1\,2\ldots n$ through a stack, in the sense of exercise 2.2.1–2. Conversely, show that any permutation $p_1 p_2 \ldots p_n$ obtainable with a stack corresponds to some binary tree in this way.

**7.** $[22]$ Show that if we are given the preorder and the inorder of the nodes of a binary tree, the binary tree structure may be constructed. Does the same result hold true if we are given the preorder and postorder (instead of inorder)? Or if we are given the inorder and postorder?

**8.** $[20]$ Find all binary trees whose nodes appear in exactly the same sequence in both (a) preorder and inorder; (b) preorder and postorder; (c) inorder and postorder.

**9.** $[M20]$ When a binary tree having $n$ nodes is traversed using Algorithm T, state how many times each of the steps T1, T2, T3, T4, and T5 is performed (as a function of $n$).

**10.** $[20]$ What is the largest number of entries that can be in the stack at once, during the execution of Algorithm T, if the binary tree has $n$ nodes? (The answer to this question is very important for storage allocation, if the stack is being stored consecutively.)

**11.** $[HM41]$ Analyze the *average* value of the largest stack size occurring during the execution of Algorithm T as a function of $n$, given that all binary trees with $n$ nodes are considered equally probable.

**12.** $[22]$ Design an algorithm analogous to Algorithm T that traverses a binary tree in *preorder*, and prove that your algorithm is correct.

**► 13.** $[24]$ Design an algorithm analogous to Algorithm T that traverses a binary tree in *postorder*.

**14.** $[22]$ Show that if a binary tree with $n$ nodes is represented as in $(2)$, the total number of $\Lambda$ links in the representation can be expressed as a simple function of $n$; this quantity does not depend on the shape of the tree.

**15.** $[15]$ In a threaded-tree representation like $(10)$, each node except the list head has exactly one link pointing to it from above, namely the link from its parent. Some of the nodes also have links pointing to them from below; for example, the node containing $C$ has two pointers coming up from below, while node $E$ has just one. Is there any simple connection between the number of links pointing to a node and some other basic property of that node? (We need to know how many links point to a given node when we are changing the tree structure.)

**► 16.** $[22]$ The diagrams in Fig. 24 help to provide an intuitive characterization of the position of $\texttt{NODE(Q\$)}$ in a binary tree, in terms of the structure near $\texttt{NODE(Q)}$: If $\texttt{NODE(Q)}$ has a nonempty right subtree, consider $\texttt{Q} = \texttt{\$P}$, $\texttt{Q\$} = \texttt{P}$ in the upper diagrams; $\texttt{NODE(Q\$)}$

<!-- [Vol. 1 | Book Page 332 | PDF Page 348] -->

is the "leftmost" node of that right subtree. If $\texttt{NODE(Q)}$ has an empty right subtree, consider $\texttt{Q} = \texttt{P}$ in the lower diagrams; $\texttt{NODE(Q\$)}$ is located by proceeding upward in the tree until after the first upward step to the right.

Give a similar "intuitive" rule for finding the position of $\texttt{NODE(Q*)}$ in a binary tree in terms of the structure near $\texttt{NODE(Q)}$.

**► 17.** $[22]$ Give an algorithm analogous to Algorithm S for determining $\texttt{P*}$ in a threaded binary tree. Assume that the tree has a list head as in $(8)$, $(9)$, and $(10)$.

**18.** $[24]$ Many algorithms dealing with trees like to visit each node *twice* instead of once, using a combination of preorder and inorder that we might call *double order*. Traversal of a binary tree in double order is defined as follows: If the binary tree is empty, do nothing; otherwise
- **a)** visit the root, for the first time;
- **b)** traverse the left subtree, in double order;
- **c)** visit the root, for the second time;
- **d)** traverse the right subtree, in double order.

For example, traversal of $(1)$ in double order gives the sequence
$$A_1 B_1 D_1 D_2 B_2 A_2 C_1 E_1 E_2 G_1 G_2 C_2 F_1 H_1 H_2 F_2 J_1 J_2,$$
where $A_1$ means that $A$ is being visited for the first time.

If $\texttt{P}$ points to a node of the tree and if $d = 1$ or $2$, define $(\texttt{P}, d)^\Delta = (\texttt{Q}, e)$ if the next step in double order after visiting $\texttt{NODE(P)}$ the $d$th time is to visit $\texttt{NODE(Q)}$ the $e$th time; or, if $(\texttt{P}, d)$ is the last step in double order, we write $(\texttt{P}, d)^\Delta = (\texttt{HEAD}, 2)$, where $\texttt{HEAD}$ is the address of the list head. We also define $(\texttt{HEAD}, 1)^\Delta$ as the first step in double order.

Design an algorithm analogous to Algorithm T that traverses a binary tree in double order, and also design an algorithm analogous to Algorithm S that computes $(\texttt{P}, d)^\Delta$. Discuss the relation between these algorithms and exercises 12 and 17.

**► 19.** $[27]$ Design an algorithm analogous to Algorithm S for the calculation of $\texttt{P}\sharp$ in (a) a right-threaded binary tree; (b) a fully threaded binary tree. If possible, the average running time of your algorithm should be at most a small constant, when $\texttt{P}$ is a random node of the tree.

**20.** $[23]$ Modify Program T so that it keeps the stack in a linked list, not in consecutive memory locations.

**► 21.** $[33]$ Design an algorithm that traverses an unthreaded binary tree in inorder *without using any auxiliary stack*. It is permissible to alter the $\texttt{LLINK}$ and $\texttt{RLINK}$ fields of the tree nodes in any manner whatsoever during the traversal, subject only to the condition that the binary tree should have the conventional representation illustrated in $(2)$ both before and after your algorithm has traversed the tree. No other bits in the tree nodes are available for temporary storage.

**22.** $[25]$ Write a $\text{MIX}$ program for the algorithm given in exercise 21 and compare its execution time to Programs S and T.

**23.** $[22]$ Design algorithms analogous to Algorithm I for insertion to the right and insertion to the left in a *right-threaded* binary tree. Assume that the nodes have the fields $\texttt{LLINK}$, $\texttt{RLINK}$, and $\texttt{RTAG}$.

**24.** $[M20]$ Is Theorem A still valid if the nodes of $T$ and $T'$ are given in symmetric order instead of preorder?

<!-- [Vol. 1 | Book Page 333 | PDF Page 349] -->

**25.** $[M24]$ Let $\mathcal{T}$ be a set of binary trees in which the value of each info field belongs to a given set $S$, where $S$ is linearly ordered by a relation "$\prec$" (see exercise 2.2.3–14). Given any trees $T, T'$ in $\mathcal{T}$, let us now define $T \preceq T'$ if and only if
- **i)** $T$ is empty; or
- **ii)** $T$ and $T'$ are not empty, and $\text{info}(\text{root}(T)) \prec \text{info}(\text{root}(T'))$; or
- **iii)** $T$ and $T'$ are not empty, $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$, $\text{left}(T) \preceq \text{left}(T')$, and $\text{left}(T)$ is not equivalent to $\text{left}(T')$; or
- **iv)** $T$ and $T'$ are not empty, $\text{info}(\text{root}(T)) = \text{info}(\text{root}(T'))$, $\text{left}(T)$ is equivalent to $\text{left}(T')$, and $\text{right}(T) \preceq \text{right}(T')$.

Here $\text{left}(T)$ and $\text{right}(T)$ denote the left and right subtrees of $T$. Prove that (a) $T \preceq T'$ and $T' \preceq T''$ implies $T \preceq T''$; (b) $T$ is equivalent to $T'$ if and only if $T \preceq T'$ and $T' \preceq T$; (c) for any $T, T'$ in $\mathcal{T}$ we have either $T \preceq T'$ or $T' \preceq T$. [Thus, if equivalent trees in $\mathcal{T}$ are regarded as equal, the relation $\preceq$ induces a linear ordering on $\mathcal{T}$. This ordering has many applications (for example, in the simplification of algebraic expressions). When $S$ has only one element, so that the "info" of each node is the same, we have the special case that equivalence is the same as similarity.]

**26.** $[M24]$ Consider the ordering $T \preceq T'$ defined in the preceding exercise. Prove a theorem analogous to Theorem A, giving a necessary and sufficient condition that $T \preceq T'$, and making use of double order as defined in exercise 18.

**► 27.** $[28]$ Design an algorithm that tests two given trees $T$ and $T'$ to see whether $T \prec T'$, $T \succ T'$, or $T$ is equivalent to $T'$, in terms of the relation defined in exercise 25, assuming that both binary trees are right-threaded. Assume that each node has the fields $\texttt{LLINK}$, $\texttt{RLINK}$, $\texttt{RTAG}$, $\texttt{INFO}$; use no auxiliary stack.

**28.** $[00]$ After Algorithm C has been used to make a copy of a tree, is the new binary tree *equivalent* to the original, or *similar* to it?

**29.** $[M25]$ Prove as rigorously as possible that Algorithm C is valid.

**► 30.** $[22]$ Design an algorithm that threads an unthreaded tree; for example, it should transform $(2)$ into $(10)$. *Note:* Always use notations like $\texttt{P*}$ and $\texttt{P\$}$ when possible, instead of repeating the steps for traversal algorithms like Algorithm T.

**31.** $[23]$ Design an algorithm that "erases" a right-threaded binary tree. Your algorithm should return all of the tree node except the list head to the $\texttt{AVAIL}$ list, and make the list head signify an empty binary tree. Assume that each node has the fields $\texttt{LLINK}$, $\texttt{RLINK}$, $\texttt{RTAG}$; use no auxiliary stack.

**32.** $[21]$ Suppose that each node of a binary tree has four link fields: $\texttt{LLINK}$ and $\texttt{RLINK}$, which point to left and right subtrees or $\Lambda$, as in an unthreaded tree; $\texttt{SUC}$ and $\texttt{PRED}$, which point to the successor and predecessor of the node in symmetric order. (Thus $\texttt{SUC(P)} = \texttt{P\$}$ and $\texttt{PRED(P)} = \texttt{\$P}$. Such a tree contains more information than a threaded tree.) Design an algorithm like Algorithm I for insertion into such a tree.

**► 33.** $[30]$ There is more than one way to thread a tree! Consider the following representation, using three fields $\texttt{LTAG}$, $\texttt{LLINK}$, $\texttt{RLINK}$ in each node:
$$\begin{aligned}
\texttt{LTAG(P)}&: \text{defined the same as in a threaded binary tree;} \\
\texttt{LLINK(P)}&: \text{always equal to } \texttt{P*}; \\
\texttt{RLINK(P)}&: \text{defined the same as in an unthreaded binary tree.}
\end{aligned}$$
Discuss insertion algorithms for such a representation, and write out the copying algorithm, Algorithm C, in detail for this representation.

<!-- [Vol. 1 | Book Page 334 | PDF Page 350] -->

**34.** $[22]$ Let $\texttt{P}$ point to a node in some binary tree, and let $\texttt{HEAD}$ point to the list head of an empty binary tree. Give an algorithm that (i) removes $\texttt{NODE(P)}$ and all of its subtrees from whatever tree it was in, and then (ii) attaches $\texttt{NODE(P)}$ and its subtrees to $\texttt{NODE(HEAD)}$. Assume that all the binary trees in question are right-threaded, with fields $\texttt{LLINK}$, $\texttt{RTAG}$, $\texttt{RLINK}$ in each node.

**35.** $[40]$ Define a *ternary tree* (and, more generally, a $t$-ary tree for any $t \ge 2$) in a manner analogous to our definition of a binary tree, and explore the topics discussed in this section (including topics found in the exercises above) that can be generalized to $t$-ary trees in a meaningful way.

**36.** $[M23]$ Exercise 1.2.1–15 shows that lexicographic order extends a well-ordering of a set $S$ to a well-ordering of the $n$-tuples of elements of $S$. Exercise 25 above shows that a linear ordering of the information in tree nodes can be extended to a linear ordering of trees, using a similar definition. If the relation $\prec$ well-orders $S$, is the extended relation of exercise 25 a well-ordering of $\mathcal{T}$?

**► 37.** $[24]$ (D. Ferguson.) If two computer words are necessary to contain two link fields and an $\texttt{INFO}$ field, representation $(2)$ requires $2n$ words of memory for a tree with $n$ nodes. Design a representation scheme for binary trees that uses less space, assuming that *one* link and an $\texttt{INFO}$ field will fit in a single computer word.
