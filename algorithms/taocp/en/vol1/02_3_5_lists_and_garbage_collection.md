<!-- [Vol. 1 | Book Page 408 | PDF Page 424] -->

### 2.3.5. Lists and Garbage Collection

Near the beginning of Section 2.3 we defined a List informally as "a finite sequence of zero or more atoms or Lists."

Any forest is a List; for example,

![Forest example (1)](../../assets/vol1/fig_02_3_5_eq01_forest.png)

may be regarded as the List

$$\bigl(a\colon(b, c, d),\, e\colon(f, g\colon(h))\bigr), \tag{2}$$

and the corresponding List diagram would be

![List diagram (3)](../../assets/vol1/fig_02_3_5_eq03_list_diagram.png)

The reader should review at this point the introduction to Lists given earlier, in particular $(3)$, $(4)$, $(5)$, $(6)$, $(7)$ in the opening pages of Section 2.3. Recall that, in $(2)$ above, the notation "$a\colon(b, c, d)$" means that $(b, c, d)$ is a List of three atoms, which has been labeled with the attribute "$a$". This convention is compatible

<!-- [Vol. 1 | Book Page 409 | PDF Page 425] -->

with our general policy that each node of a tree may contain information besides its structural connections. However, as was discussed for trees in Section 2.3.3, it is quite possible and sometimes desirable to insist that all Lists be unlabeled, so that all the information appears in the atoms.

Although any forest may be regarded as a List, the converse is not true. The following List is perhaps more typical than $(2)$ and $(3)$ since it shows how the restrictions of tree structure might be violated:

$$L = \bigl(a\colon N,\, b,\, c\colon(d\colon N),\, e\colon L\bigr), \qquad N = \bigl(f\colon(),\, g\colon(h\colon L,\, j\colon N)\bigr) \tag{4}$$

which may be diagrammed as

![Recursive List diagram (5)](../../assets/vol1/fig_02_3_5_eq05_recursive_list.png)

[Compare with the example in 2.3–(7). The form of these diagrams need not be taken too seriously.]

As we might expect, there are many ways to represent List structures within a computer memory. These methods are usually variations on the same basic theme by which we have used binary trees to represent general forests of trees: One field, say `RLINK`, is used to point to the next element of a List, and another field `DLINK` may be used to point to the first element of a sub-List. By a natural extension of the memory representation described in Section 2.3.2, we would represent the List $(5)$ as follows:

![Memory representation of List (5) — (6)](../../assets/vol1/fig_02_3_5_eq06_memory_rep.png)

Unfortunately, this simple idea is *not* quite adequate for the most common List processing applications. For example, suppose that we have the List $L = \bigl(A, a, (A, A)\bigr)$, which contains three references to another List $A = (b, c, d)$. One of the typical List processing operations is to remove the leftmost element of $A$, so that $A$ becomes $(c, d)$; but this requires *three* changes to the representation of $L$, if we are to use the technique shown in $(6)$, since each pointer to $A$ points

<!-- [Vol. 1 | Book Page 410 | PDF Page 426] -->

to the element $b$ that is being deleted. A moment's reflection will convince the reader that it is extremely undesirable to change the pointers in every reference to $A$ just because the first element of $A$ is being deleted. (In this example we could try to be tricky, assuming that there are no pointers to the element $c$, by copying the entire element $c$ into the location formerly occupied by $b$ and then deleting the old element $c$. But this trick fails to work when $A$ loses its last element and becomes empty.)

For this reason the representation scheme $(6)$ is generally replaced by another scheme that is similar, but uses a *List head* to begin each List, as was introduced in Section 2.2.4. Each List contains an additional node called its List head, so that the configuration $(6)$ would, for example, be represented thus:

![Memory representation of List (5) with List heads — (7)](../../assets/vol1/fig_02_3_5_eq07_list_head_rep.png)

The introduction of such header nodes is not really a waste of memory space in practice, since many uses for the apparently unused fields — the shaded areas in diagram $(7)$ — generally present themselves. For example, there is room for a reference count, or a pointer to the right end of the List, or an alphabetic name, or a "scratch" field that aids traversal algorithms, etc.

In our original diagram $(6)$, the node containing $b$ is an atom while the node containing $f$ specifies an empty List. These two things are structurally identical, so the reader would be quite justified in asking why we bother to talk about "atoms" at all; with no loss of generality we could have defined Lists as merely "a finite sequence of zero or more Lists," with our usual convention that each node of a List may contain data besides its structural information. This point of view is certainly defensible and it makes the concept of an "atom" seem very artificial. There is, however, a good reason for singling out atoms as we have done, when efficient use of computer memory is taken into consideration, since atoms are not subject to the same sort of general-purpose manipulation that is desired for Lists. The memory representation $(6)$ shows there is probably more room for information in an atomic node, $b$, than in a List node, $f$; and when List head nodes are also present as in $(7)$, there is a dramatic difference between the storage requirements for the nodes $b$ and $f$. Thus the concept of atoms is introduced primarily to aid in the effective use of computer memory. Typical

<!-- [Vol. 1 | Book Page 411 | PDF Page 427] -->

Lists contain many more atoms than our example would indicate; the example of $(4)$–$(7)$ is intended to show the complexities that are possible, not the simplicities that are usual.

A List is in essence nothing more than a linear list whose elements may contain pointers to other Lists. The common operations we wish to perform on Lists are the usual ones desired for linear lists (creation, destruction, insertion, deletion, splitting, concatenation), plus further operations that are primarily of interest for tree structures (copying, traversal, input and output of nested information). For these purposes any of the three basic techniques for representing linked linear lists in memory — namely straight, circular, or double linkage — can be used, with varying degrees of efficiency depending on the algorithms being employed. For these three types of representation, diagram $(7)$ might appear in memory as follows:

$$\begin{array}{c|ccc|ccc|cccc}
\textit{Memory} & \multicolumn{3}{c|}{\textit{Straight linkage}} & \multicolumn{3}{c|}{\textit{Circular linkage}} & \multicolumn{4}{c}{\textit{Double linkage}} \\
\textit{location} & \texttt{INFO} & \texttt{DLINK} & \texttt{RLINK} & \texttt{INFO} & \texttt{DLINK} & \texttt{RLINK} & \texttt{INFO} & \texttt{DLINK} & \texttt{LLINK} & \texttt{RLINK} \\[3pt]
010\colon & \text{---} & \text{head} & 020 & \text{---} & \text{head} & 020 & \text{---} & \text{head} & 050 & 020 \\
020\colon & a & 060 & 030 & a & 060 & 030 & a & 060 & 010 & 030 \\
030\colon & b & \text{atom} & 040 & b & \text{atom} & 040 & b & \text{atom} & 020 & 040 \\
040\colon & c & 090 & 050 & c & 090 & 050 & c & 090 & 030 & 050 \\
050\colon & e & 010 & \Lambda & e & 010 & 010 & e & 010 & 040 & 010 \\
060\colon & \text{---} & \text{head} & 070 & \text{---} & \text{head} & 070 & \text{---} & \text{head} & 080 & 070 \\
070\colon & f & 110 & 080 & f & 110 & 080 & f & 110 & 060 & 080 \\
080\colon & g & 120 & \Lambda & g & 120 & 060 & g & 120 & 070 & 060 \\
090\colon & \text{---} & \text{head} & 100 & \text{---} & \text{head} & 100 & \text{---} & \text{head} & 100 & 100 \\
100\colon & d & 060 & \Lambda & d & 060 & 090 & d & 060 & 090 & 090 \\
110\colon & \text{---} & \text{head} & \Lambda & \text{---} & \text{head} & 110 & \text{---} & \text{head} & 110 & 110 \\
120\colon & \text{---} & \text{head} & 130 & \text{---} & \text{head} & 130 & \text{---} & \text{head} & 140 & 130 \\
130\colon & h & 010 & 140 & h & 010 & 140 & h & 010 & 120 & 140 \\
140\colon & j & 060 & \Lambda & j & 060 & 120 & j & 060 & 130 & 120
\end{array} \tag{8}$$

Here "`LLINK`" is used for a pointer to the left in a doubly linked representation. The `INFO` and `DLINK` fields are identical in all three forms.

There is no need to repeat here the algorithms for List manipulation in any of these three forms, since we have already discussed the ideas many times. The following important points about Lists, which distinguish them from the simpler special cases treated earlier, should however be noted:

1) It is implicit in the memory representation above that atomic nodes are distinguishable from nonatomic nodes; furthermore, when circular or doubly linked Lists are being used, it is desirable to distinguish header nodes from the other types, as an aid in traversing the Lists. Therefore each node generally contain a `TYPE` field that tells what kind of information the node represents. This `TYPE` field is often used also to distinguish between various types of atoms (for example, between alphabetic, integer, or floating point quantities, for use when manipulating or displaying the data).

2) The format of nodes for general List manipulation with the `MIX` computer might be designed in one of the following two ways.

<!-- [Vol. 1 | Book Page 412 | PDF Page 428] -->

a) Possible one-word format, assuming that all `INFO` appears in atoms:

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{S} & \texttt{T} & \;\texttt{REF}\; & \texttt{RLINK} \\
\hline
\end{array} \tag{9}$$

- `S` (sign): Mark bit used in garbage collection (see below).
- `T` (type): $\texttt{T} = 0$ for List head; $\texttt{T} = 1$ for sub-List element; $\texttt{T} > 1$ for atoms.
- `REF`: When $\texttt{T} = 0$, `REF` is a reference count (see below); when $\texttt{T} = 1$, `REF` points to the List head of the sub-List in question; when $\texttt{T} > 1$, `REF` points to a node containing a mark bit and five bytes of atomic information.
- `RLINK`: Pointer for straight or circular linkage as in $(8)$.

b) Possible two-word format:

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{S} & \texttt{T} & \texttt{LLINK} & \texttt{RLINK} \\
\hline
\multicolumn{4}{|c|}{\texttt{INFO}} \\
\hline
\end{array} \tag{10}$$

- `S`, `T`: As in $(9)$.
- `LLINK`, `RLINK`: The usual pointers for double linkage as in $(8)$.
- `INFO`: A full word of information associated with this node; for a header node this may include a reference count, a running pointer to the interior of the List to facilitate linear traversal, an alphabetic name, etc. When $\texttt{T} = 1$ this information includes `DLINK`.

3) It is clear that Lists are very general structures; indeed, it seems fair to state that any structure whatsoever can be represented as a List when appropriate conventions are made. Because of this universality of Lists, a large number of programming systems have been designed to facilitate List manipulation, and there are usually several such systems available at any computer installation. Such systems are based on a general-purpose format for nodes such as $(9)$ or $(10)$ above, designed for flexibility in List operations. Actually, it is clear that this general-purpose format is usually not the best format suited to a *particular* application, and the processing time using the general-purpose routines is noticeably slower than a person would achieve by hand-tailoring the system to a particular problem. For example, it is easy to see that nearly all of the applications we have worked out so far in this chapter would be encumbered by a general-List representation as in $(9)$ or $(10)$ instead of the node format that was given in each case. A List manipulation routine must often examine the `T`-field when it processes nodes, and that was not needed in any of our programs so far. This loss of efficiency is repaid in many instances by the comparative ease of programming and the reduction of debugging time when a general-purpose system is used.

4) There is also an extremely significant difference between algorithms for List processing and the algorithms given previously in this chapter. Since a single

<!-- [Vol. 1 | Book Page 413 | PDF Page 429] -->

List may be contained in many other Lists, it is by no means clear exactly when a List should be returned to the pool of available storage. Our algorithms so far have always said "$\texttt{AVAIL} \Leftarrow \texttt{X}$", whenever $\texttt{NODE(X)}$ was no longer needed. But since general Lists can grow and die in a completely unpredictable manner, it is often quite difficult to tell just when a particular node is superfluous. Therefore the problem of maintaining the list of available space is considerably more difficult with Lists than it was in the simple cases considered previously. We will devote the rest of this section to a discussion of the storage reclamation problem.

Let us imagine that we are designing a general-purpose List processing system that will be used by hundreds of other programmers. Two principal methods have been suggested for maintaining the available space list: the use of *reference counters*, and *garbage collection*. The reference-counter technique makes use of a new field in each node, which contains a count of how many arrows point to this node. Such a count is rather easy to maintain as a program runs, and whenever it drops to zero, the node in question becomes available. The garbage-collection technique, on the other hand, requires a new one-bit field in each node called the *mark bit*. The idea in this case is to write nearly all the algorithms so that they do not return any nodes to free storage, and to let the program run merrily along until all of the available storage is gone; then a "recycling" algorithm makes use of the mark bits to identify all nodes that are not currently accessible and to return them to available storage, after which the program can continue.

Neither of these two methods is completely satisfactory. The principal drawback of the reference-counter method is that it does not always free all the nodes that are available. It works fine for overlapped Lists (Lists that contain common sub-Lists); but recursive Lists, like our examples $L$ and $N$ in $(4)$, will *never* be returned to storage by the reference-counter technique. Their counts will be nonzero (since they refer to themselves) even when no other List accessible to the running program points to them. Furthermore, the reference-counter method uses a good chunk of space in each node (although this space is sometimes available anyway due to the computer word size).

The difficulty with the garbage-collection technique, besides the annoying loss of a bit in each node, is that it runs very slowly when nearly all the memory space is in use; and in such cases the number of free storage cells found by the reclamation process is not worth the effort. Programs that exceed the capacity of storage (and many undebugged programs do!) often waste a good deal of time calling the garbage collector several almost fruitless times just before storage is finally exhausted. A partial solution to this problem is to let the programmer specify a number $k$, signifying that processing should not continue after a garbage collection run has found $k$ or fewer free nodes.

Another problem is the occasional difficulty of determining exactly what Lists are not garbage at a given stage. If the programmer has been using any nonstandard techniques or keeping any pointer values in unusual places, chances are good that the garbage collector will go awry. Some of the greatest mysteries in the history of debugging have been caused by the fact that garbage collection

<!-- [Vol. 1 | Book Page 414 | PDF Page 430] -->

suddenly took place at an unexpected time during the running of programs that had worked many times before. Garbage collection also requires that programmers keep valid information in all pointer fields at all times, although we often find it convenient to leave meaningless information in fields that the program doesn't use — for example, the link in the rear node of a queue; see exercise 2.2.3–6.

Although garbage collection requires one mark bit for each node, we could keep a separate table of all the mark bits packed together in another memory area, with a suitable correspondence between the location of a node and its mark bit. On some computers this idea can lead to a method of handling garbage collection that is more attractive than giving up a bit in each node.

J. Weizenbaum has suggested an interesting modification of the reference-counter technique. Using doubly linked List structures, he puts a reference counter only in the header of each List. Thus, when pointer variables traverse a List, they are not included in the reference counts for the individual nodes. If we know the rules by which reference counts are maintained for entire Lists, we know (in theory) how to avoid referring to any List that has a reference count of zero. We also have complete freedom to explicitly override reference counts and to return particular Lists to available storage. These ideas require careful handling; they prove to be somewhat dangerous in the hands of inexperienced programmers, and they've tended to make program debugging more difficult due to the consequences of referring to nodes that have been erased. The nicest part of Weizenbaum's approach is his treatment of Lists whose reference count has just gone to zero: Such a List is appended at the *end* of the current available list — this is easy to do with doubly linked Lists — and it is considered for available space only after all previously available cells are used up. Eventually, as the individual nodes of this List do become available, the reference counters of Lists *they* refer to are decreased by one. This delayed action of erasing Lists is quite efficient with respect to running time; but it tends to make incorrect programs run correctly for awhile! For further details see *CACM* **6** (1963), 524–544.

Algorithms for garbage collection are quite interesting for several reasons. In the first place, such algorithms are useful in other situations when we want to mark all nodes that are directly or indirectly referred to by a given node. (For example, we might want to find all subroutines called directly or indirectly by a certain subroutine, as in exercise 2.2.3–26.)

Garbage collection generally proceeds in two phases. We assume that the mark bits of all nodes are initially zero (or we set them all to zero). Now the first phase marks all the nongarbage nodes, starting from those that are immediately accessible to the main program. The second phase makes a sequential pass over the entire memory pool area, putting all unmarked nodes onto the list of free space. The marking phase is the most interesting, so we will concentrate our attention on it. Certain variations on the second phase can, however, make it nontrivial; see exercise 9.

When a garbage collection algorithm is running, only a very limited amount of storage is available to control the marking procedure. This intriguing problem

<!-- [Vol. 1 | Book Page 415 | PDF Page 431] -->

will become clear in the following discussion; it is a difficulty that is not appreciated by most people when they first hear about the idea of garbage collection, and for several years there was no good solution to it.

The following marking algorithm is perhaps the most obvious.

**Algorithm A** (*Marking*). Let the entire memory used for List storage be $\texttt{NODE(1)}, \texttt{NODE(2)}, \dots, \texttt{NODE(M)}$, and suppose that these words either are atoms or contain two link fields `ALINK` and `BLINK`. Assume that all nodes are initially *unmarked*. The purpose of this algorithm is to *mark* all of the nodes that can be reached by a chain of `ALINK` and/or `BLINK` pointers in nonatomic nodes, starting from a set of "immediately accessible" nodes, that is, nodes pointed to by certain fixed locations in the main program; these fixed pointers are used as a source for all memory accesses.

- **A1.** [Initialize.] Mark all nodes that are immediately accessible. Set $\texttt{K} \leftarrow 1$.
- **A2.** [Does $\texttt{NODE(K)}$ imply another?] Set $\texttt{K1} \leftarrow \texttt{K} + 1$. If $\texttt{NODE(K)}$ is an atom or unmarked, go to step A3. Otherwise, if $\texttt{NODE(ALINK(K))}$ is unmarked: Mark it and, if it is not at atom, set $\texttt{K1} \leftarrow \min(\texttt{K1}, \texttt{ALINK(K)})$. Similarly, if $\texttt{NODE(BLINK(K))}$ is unmarked: Mark it and, if it is not an atom, set $\texttt{K} \leftarrow \min(\texttt{K1}, \texttt{BLINK(K)})$.
- **A3.** [Done?] Set $\texttt{K} \leftarrow \texttt{K1}$. If $\texttt{K} \le \texttt{M}$, return to step A2; otherwise the algorithm terminates. $\blacksquare$

*Throughout this algorithm and the ones that follow in this section, we will assume for convenience that the nonexistent node "$\texttt{NODE}(\Lambda)$" is marked.* (For example, $\texttt{ALINK(K)}$ or $\texttt{BLINK(K)}$ may equal $\Lambda$ in step A2.)

A variant of Algorithm A sets $\texttt{K1} \leftarrow \texttt{M} + 1$ in step A1, removes the operation "$\texttt{K1} \leftarrow \texttt{K} + 1$" from step A2, and instead changes step A3 to

- **A3$'$.** [Done?] Set $\texttt{K} \leftarrow \texttt{K} + 1$. If $\texttt{K} \le \texttt{M}$, return to step A2. Otherwise if $\texttt{K1} \le \texttt{M}$, set $\texttt{K} \leftarrow \texttt{K1}$ and $\texttt{K1} \leftarrow \texttt{M} + 1$ and return to step A2. Otherwise the algorithm terminates.

It is very difficult to give a precise analysis of Algorithm A, or to determine whether it is better or worse than the variant just described, since no meaningful way to describe the probability distribution of the input presents itself. We can say that it takes up time proportional to $n\texttt{M}$ in the worst case, where $n$ is the number of cells it marks; and, in general, we can be sure that it is very slow when $n$ is large. Algorithm A is too slow to make garbage collection a usable technique.

Another fairly evident marking algorithm is to follow all paths and to record branch points on a stack as we go:

**Algorithm B** (*Marking*). This algorithm achieves the same effect as Algorithm A, using $\texttt{STACK[1]}, \texttt{STACK[2]}, \dots$ as auxiliary storage to keep track of all paths that have not yet been pursued to completion.

- **B1.** [Initialize.] Let `T` be the number of immediately accessible nodes; mark them and place pointers to them in $\texttt{STACK[1]}, \dots, \texttt{STACK[T]}$.

<!-- [Vol. 1 | Book Page 416 | PDF Page 432] -->

- **B2.** [Stack empty?] If $\texttt{T} = 0$, the algorithm terminates.
- **B3.** [Remove top entry.] Set $\texttt{K} \leftarrow \texttt{STACK[T]}$, $\texttt{T} \leftarrow \texttt{T} - 1$.
- **B4.** [Examine links.] If $\texttt{NODE(K)}$ is an atom, return to step B2. Otherwise, if $\texttt{NODE(ALINK(K))}$ is unmarked, mark it and set $\texttt{T} \leftarrow \texttt{T} + 1$, $\texttt{STACK[T]} \leftarrow \texttt{ALINK(K)}$; if $\texttt{NODE(BLINK(K))}$ is unmarked, mark it and set $\texttt{T} \leftarrow \texttt{T} + 1$, $\texttt{STACK[T]} \leftarrow \texttt{BLINK(K)}$. Return to B2. $\blacksquare$

Algorithm B clearly has an execution time essentially proportional to the number of cells it marks, and this is as good as we could possibly expect; but it is not really usable for garbage collection because there is no place to keep the stack! It does not seem unreasonable to assume that the stack in Algorithm B might grow up to, say, five percent of the size of memory; but when garbage collection is called, and all available space has been used up, there is only a fixed (rather small) number of cells to use for such a stack. Most of the early garbage collection procedures were essentially based on this algorithm. If the special stack space was used up, the entire program had to be terminated.

A somewhat better alternative is possible, using a fixed stack size, by combining Algorithms A and B:

**Algorithm C** (*Marking*). This algorithm achieves the same effect as Algorithms A and B, using an auxiliary table of `H` cells, $\texttt{STACK[0]}, \texttt{STACK[1]}, \dots, \texttt{STACK[H}-1\texttt{]}$.

In this algorithm, the action "insert `X` on the stack" means the following: "Set $\texttt{T} \leftarrow (\texttt{T} + 1) \bmod \texttt{H}$, and $\texttt{STACK[T]} \leftarrow \texttt{X}$. If $\texttt{T} = \texttt{B}$, set $\texttt{B} \leftarrow (\texttt{B} + 1) \bmod \texttt{H}$ and $\texttt{K1} \leftarrow \min(\texttt{K1}, \texttt{STACK[B]})$." (Note that `T` points to the current top of the stack, and `B` points one place below the current bottom; `STACK` essentially operates as an input-restricted deque.)

- **C1.** [Initialize.] Set $\texttt{T} \leftarrow \texttt{H} - 1$, $\texttt{B} \leftarrow \texttt{H} - 1$, $\texttt{K1} \leftarrow \texttt{M} + 1$. Mark all the immediately accessible nodes, and successively insert their locations onto the stack (as just described above).
- **C2.** [Stack empty?] If $\texttt{T} = \texttt{B}$, go to C5.
- **C3.** [Remove top entry.] Set $\texttt{K} \leftarrow \texttt{STACK[T]}$, $\texttt{T} \leftarrow (\texttt{T} - 1) \bmod \texttt{H}$.
- **C4.** [Examine links.] If $\texttt{NODE(K)}$ is an atom, return to step C2. Otherwise, if $\texttt{NODE(ALINK(K))}$ is unmarked, mark it and insert $\texttt{ALINK(K)}$ on the stack. Similarly, if $\texttt{NODE(BLINK(K))}$ is unmarked, mark it and insert $\texttt{BLINK(K)}$ on the stack. Return to C2.
- **C5.** [Sweep.] If $\texttt{K1} > \texttt{M}$, the algorithm terminates. (The variable `K1` represents the smallest location where there is a possibility of a new lead to a node that should be marked.) Otherwise, if $\texttt{NODE(K1)}$ is an atom or unmarked, increase `K1` by $1$ and repeat this step. If $\texttt{NODE(K1)}$ is marked, set $\texttt{K} \leftarrow \texttt{K1}$, increase `K1` by $1$, and go to C4. $\blacksquare$

This algorithm and Algorithm B can be improved if `X` is never put on the stack when $\texttt{NODE(X)}$ is an atom; moreover, steps B4 and C4 need not put items on the stack when they know that the items will immediately be removed. Such

<!-- [Vol. 1 | Book Page 417 | PDF Page 433] -->

modifications are straightforward and they have been left out to avoid making the algorithms unnecessarily complicated.

Algorithm C is essentially equivalent to Algorithm A when $\texttt{H} = 1$, and to Algorithm B when $\texttt{H} = \texttt{M}$; it gradually becomes more efficient as `H` becomes larger. Unfortunately, Algorithm C defies a precise analysis for the same reason as Algorithm A, and we have no good idea how large `H` should be to make this method fast enough. It is plausible but uncomfortable to say that a value like $\texttt{H} = 50$ is sufficient to make Algorithm C usable for garbage collection in most applications.

Algorithms B and C use a stack kept in sequential memory locations; but we have seen earlier in this chapter that linked memory techniques are well suited to maintaining stacks that are not consecutive in memory. This suggests the idea that we might keep the stack of Algorithm B somehow scattered *through the same memory area in which we are collecting garbage*. This could be done easily if we were to give the garbage collection routine a little more room in which to breathe. Suppose, for example, we assume that all Lists are represented as in $(9)$, except that the `REF` fields of List head nodes are used for garbage collection purposes instead of as reference counts. We can then redesign Algorithm B so that the stack is maintained in the `REF` fields of the header nodes:

**Algorithm D** (*Marking*). This algorithm achieves the same effect as Algorithms A, B, and C, but it assumes that the nodes have `S`, `T`, `REF`, and `RLINK` fields as described above, instead of `ALINK`s and `BLINK`s. The `S` field is used as the mark bit, so that $\texttt{S(P)} = 1$ means that $\texttt{NODE(P)}$ is marked.

- **D1.** [Initialize.] Set $\texttt{TOP} \leftarrow \Lambda$. Then for each pointer `P` to the head of an immediately accessible List (see step A1 of Algorithm A), if $\texttt{S(P)} = 0$, set $\texttt{S(P)} \leftarrow 1$, $\texttt{REF(P)} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{P}$.
- **D2.** [Stack empty?] If $\texttt{TOP} = \Lambda$, the algorithm terminates.
- **D3.** [Remove top entry.] Set $\texttt{P} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{REF(P)}$.
- **D4.** [Move through List.] Set $\texttt{P} \leftarrow \texttt{RLINK(P)}$; then if $\texttt{P} = \Lambda$, or if $\texttt{T(P)} = 0$, go to D2. Otherwise set $\texttt{S(P)} \leftarrow 1$. If $\texttt{T(P)} > 1$, set $\texttt{S(REF(P))} \leftarrow 1$ (thereby marking the atomic information). Otherwise ($\texttt{T(P)} = 1$), set $\texttt{Q} \leftarrow \texttt{REF(P)}$; if $\texttt{Q} \ne \Lambda$ and $\texttt{S(Q)} = 0$, set $\texttt{S(Q)} \leftarrow 1$, $\texttt{REF(Q)} \leftarrow \texttt{TOP}$, $\texttt{TOP} \leftarrow \texttt{Q}$. Repeat step D4. $\blacksquare$

Algorithm D may be compared to Algorithm B, which is quite similar, and its running time is essentially proportional to the number of nodes marked. However, Algorithm D is *not* recommended without qualification, because its seemingly rather mild restrictions are often too stringent for a general List-processing system. This algorithm essentially requires that all List structures be well-formed, as in $(7)$, whenever garbage collection is called into action. But algorithms for List manipulations *momentarily* leave the List structures malformed, and a garbage collector such as Algorithm D must not be used during those momentary periods. Moreover, care must be taken in step D1 when the program contains pointers to the middle of a List.

<!-- [Vol. 1 | Book Page 418 | PDF Page 434] -->

![Fig. 38. Algorithm E for marking with no auxiliary stack space.](../../assets/vol1/fig_02_38_algorithm_e_marking.png)

These considerations bring us to Algorithm E, which is an elegant marking method discovered independently by Peter Deutsch and by Herbert Schorr and W. M. Waite in 1965. The assumptions used in this algorithm are just a little different from those of Algorithms A through D.

**Algorithm E** (*Marking*). Assume that a collection of nodes is given having the following fields:

$$\begin{aligned}
\texttt{MARK} &\text{ (a one-bit field),} \\
\texttt{ATOM} &\text{ (another one-bit field),} \\
\texttt{ALINK} &\text{ (a pointer field),} \\
\texttt{BLINK} &\text{ (a pointer field).}
\end{aligned}$$

When $\texttt{ATOM} = 0$, the `ALINK` and `BLINK` fields may contain $\Lambda$ or a pointer to another node of the same format; when $\texttt{ATOM} = 1$, the contents of the `ALINK` and `BLINK` fields are irrelevant to this algorithm.

Given a nonnull pointer `P0`, this algorithm sets the `MARK` field equal to $1$ in $\texttt{NODE(P0)}$ and in every other node that can be reached from $\texttt{NODE(P0)}$ by a chain of `ALINK` and `BLINK` pointers in nodes with $\texttt{ATOM} = \texttt{MARK} = 0$. The algorithm uses three pointer variables, `T`, `Q`, and `P`. It modifies the links and control bits in such a way that all `ATOM`, `ALINK`, and `BLINK` fields are restored to their original settings after completion, although they may be changed temporarily.

- **E1.** [Initialize.] Set $\texttt{T} \leftarrow \Lambda$, $\texttt{P} \leftarrow \texttt{P0}$. (Throughout the remainder of this algorithm, the variable `T` has a dual significance: When $\texttt{T} \ne \Lambda$, it points to the top of what is essentially a stack as in Algorithm D; and the node that `T` points to once contained a link equal to `P` in place of the "artificial" stack link that currently occupies $\texttt{NODE(T)}$.)
- **E2.** [Mark.] Set $\texttt{MARK(P)} \leftarrow 1$.
- **E3.** [Atom?] If $\texttt{ATOM(P)} = 1$, go to E6.
- **E4.** [Down `ALINK`.] Set $\texttt{Q} \leftarrow \texttt{ALINK(P)}$. If $\texttt{Q} \ne \Lambda$ and $\texttt{MARK(Q)} = 0$, set $\texttt{ATOM(P)} \leftarrow 1$, $\texttt{ALINK(P)} \leftarrow \texttt{T}$, $\texttt{T} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, and go to E2. (Here the `ATOM` field and `ALINK` fields are temporarily being altered, so that the list structure in certain marked nodes has been rather drastically changed. But these changes will be restored in step E6.)
- **E5.** [Down `BLINK`.] Set $\texttt{Q} \leftarrow \texttt{BLINK(P)}$. If $\texttt{Q} \ne \Lambda$ and $\texttt{MARK(Q)} = 0$, set $\texttt{BLINK(P)} \leftarrow \texttt{T}$, $\texttt{T} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, and go to E2.

<!-- [Vol. 1 | Book Page 419 | PDF Page 435] -->

![Fig. 39. A structure marked by Algorithm E. (The table shows only changes that have occurred since the previous step.)](../../assets/vol1/fig_02_39_structure_marked_algorithm_e.png)

- **E6.** [Up.] (This step undoes the link switching made in step E4 or E5; the setting of $\texttt{ATOM(T)}$ tells whether $\texttt{ALINK(T)}$ or $\texttt{BLINK(T)}$ is to be restored.) If $\texttt{T} = \Lambda$, the algorithm terminates. Otherwise set $\texttt{Q} \leftarrow \texttt{T}$. If $\texttt{ATOM(Q)} = 1$, set $\texttt{ATOM(Q)} \leftarrow 0$, $\texttt{T} \leftarrow \texttt{ALINK(Q)}$, $\texttt{ALINK(Q)} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, and return to E5. If $\texttt{ATOM(Q)} = 0$, set $\texttt{T} \leftarrow \texttt{BLINK(Q)}$, $\texttt{BLINK(Q)} \leftarrow \texttt{P}$, $\texttt{P} \leftarrow \texttt{Q}$, and repeat E6. $\blacksquare$

An example of this algorithm in action appears in Fig. 39, which shows the successive steps encountered for a simple List structure. The reader will find it worthwhile to study Algorithm E very carefully; notice how the linking structure is artificially changed in steps E4 and E5, in order to maintain a stack analogous to the stack in Algorithm D. When we return to a previous state, the `ATOM` field is used to tell whether `ALINK` or `BLINK` contains the artificial address. The "nesting" shown at the bottom of Fig. 39 illustrates how each nonatomic node is visited three times during Algorithm E: The same configuration $(\texttt{T}, \texttt{P})$ occurs at the beginning of steps E2, E5, and E6.

<!-- [Vol. 1 | Book Page 420 | PDF Page 436] -->

A proof that Algorithm E is valid can be formulated by induction on the number of nodes that are to be marked. We prove at the same time that `P` returns to its initial value `P0` at the conclusion of the algorithm; for details, see exercise 3. Algorithm E will run faster if step E3 is deleted and if special tests for "$\texttt{ATOM(Q)} = 1$" and appropriate actions are made in steps E4 and E5, as well as a test "$\texttt{ATOM(P0)} = 1$" in step E1. We have stated the algorithm in its present form for simplicity; the modifications just stated appear in the answer to exercise 4.

The idea used in Algorithm E can be applied to problems other than garbage collection; in fact, its use for tree traversal has already been mentioned in exercise 2.3.1–21. The reader may also find it useful to compare Algorithm E with the simpler problem solved in exercise 2.2.3–7.

Of all the marking algorithms we have discussed, only Algorithm D is directly applicable to Lists represented as in $(9)$. The other algorithms all test whether or not a given node `P` is an atom, and the conventions of $(9)$ are incompatible with such tests because they allow atomic information to fill an entire word except for the mark bit. However, each of the other algorithms can be modified so that they will work when atomic data is distinguished from pointer data in the word that links to it instead of by looking at the word itself. In Algorithms A or C we can simply avoid marking atomic words until all nonatomic words have been properly marked; then one further pass over all the data suffices to mark all the atomic words. Algorithm B is even easier to modify, since we need merely keep atomic words off the stack. The adaptation of Algorithm E is almost as simple, although if both `ALINK` and `BLINK` are allowed to point to atomic data it will be necessary to introduce another 1-bit field in nonatomic nodes. This is generally not hard to do. (For example, when there are two words per node, the least significant bit of each link field may be used to store temporary information.)

Although Algorithm E requires a time proportional to the number of nodes it marks, this constant of proportionality is not as small as in Algorithm B; the fastest garbage collection method known combines Algorithms B and E, as discussed in exercise 5.

Let us now try to make some quantitative estimates of the efficiency of garbage collection, as opposed to the philosophy of "$\texttt{AVAIL} \Leftarrow \texttt{X}$" that was used in most of the previous examples in this chapter. In each of the previous cases we could have omitted all specific mention of returning nodes to free space and we could have substituted a garbage collector instead. (In a special-purpose application, as opposed to a set of general-purpose List manipulation subroutines, the programming and debugging of a garbage collector is more difficult than the methods we have used, and, of course, garbage collection requires an extra bit reserved in each node; but we are interested here in the relative speed of the programs once they have been written and debugged.)

The best garbage collection routines known have an execution time essentially of the form $c_1\texttt{N} + c_2\texttt{M}$, where $c_1$ and $c_2$ are constants, `N` is the number of nodes marked, and `M` is the total number of nodes in the memory. Thus $\texttt{M} - \texttt{N}$ is

<!-- [Vol. 1 | Book Page 421 | PDF Page 437] -->

the number of free nodes found, and the amount of time required to return these nodes to free storage is $(c_1\texttt{N} + c_2\texttt{M})/(\texttt{M} - \texttt{N})$ per node. Let $\texttt{N} = \rho\texttt{M}$; this figure becomes $(c_1\rho + c_2)/(1 - \rho)$. So if $\rho = \frac{3}{4}$, that is, if the memory is three-fourths full, we spend $3c_1 + 4c_2$ units of time per free node returned to storage; when $\rho = \frac{1}{4}$, the corresponding cost is only $\frac{1}{3}c_1 + \frac{4}{3}c_2$. If we do not use the garbage collection technique, the amount of time per node returned is essentially a constant, $c_3$, and it is doubtful that $c_3/c_1$ will be very large. Hence we can see to what extent garbage collection is inefficient when the memory becomes full, and how it is correspondingly efficient when the demand on memory is light.

Many programs have the property that the ratio $\rho = \texttt{N}/\texttt{M}$ of good nodes to garbage is quite small. When the pool of memory becomes full in such cases, it might be best to move all the active List data to another memory pool of equal size, using a copying technique (see exercise 10) but without bothering to preserve the contents of the nodes being copied. Then when the second memory pool fills up, we can move the data back to the first one again. With this method more data can be kept in high-speed memory at once, because link fields tend to point to nearby nodes. Moreover, there's no need for a marking phase, and storage allocation is simply sequential.

It is possible to combine garbage collection with some of the other methods of returning cells to free storage; these ideas are not mutually exclusive, and some systems employ both the reference counter and the garbage collection schemes, besides allowing the programmer to erase nodes explicitly. The idea is to employ garbage collection only as a "last resort" whenever all other methods of returning cells have failed. An elaborate system, which implements this idea and also includes a mechanism for postponing operations on reference counts in order to achieve further efficiency, has been described by L. P. Deutsch and D. G. Bobrow in *CACM* **19** (1976), 522–526.

A sequential representation of Lists, which saves many of the link fields at the expense of more complicated storage management, is also possible. See N. E. Wiseman and J. O. Hiles, *Comp. J.* **10** (1968), 338–343; W. J. Hansen, *CACM* **12** (1969), 499–506; and C. J. Cheney, *CACM* **13** (1970), 677–678.

Daniel P. Friedman and David S. Wise have observed that the reference counter method can be employed satisfactorily in many cases even when Lists point to themselves, if certain link fields are not included in the counts [*Inf. Proc. Letters* **8** (1979), 41–45].

A great many variants and refinements of garbage collection algorithms have been proposed. Jacques Cohen, in *Computing Surveys* **13** (1981), 341–367, presents a detailed review of the literature prior to 1981, with important comments about the extra cost of memory accesses when pages of data are shuttled between slow memory and fast memory.

Garbage collection as we have described it is unsuitable for "real time" applications, where each basic List operation must be quick; even if the garbage collector goes into action infrequently, it requires large chunks of computer time on those occasions. Exercise 12 discusses some approaches by which real-time garbage collection is possible.

<!-- [Vol. 1 | Book Page 422 | PDF Page 438] -->

> *It is a very sad thing nowadays that there is so little useless information.*
> — OSCAR WILDE (1894)

---

### EXERCISES

**► 1.** $[M21]$ In Section 2.3.4 we saw that trees are special cases of the "classical" mathematical concept of a directed graph. Can Lists be described in graph-theoretic terminology?

**2.** $[20]$ In Section 2.3.1 we saw that tree traversal can be facilitated using a threaded representation inside the computer. Can List structures be threaded in an analogous way?

**3.** $[M26]$ Prove the validity of Algorithm E. [*Hint:* See the proof of Algorithm 2.3.1T.]

**4.** $[28]$ Write a `MIX` program for Algorithm E, assuming that nodes are represented as one `MIX` word, with `MARK` the `(0:0)` field [`"+"` $= 0$, `"-" = 1$], `ATOM` the `(1:1)` field, `ALINK` the `(2:3)` field, `BLINK` the `(4:5)` field, and $\Lambda = 0$. Also determine the execution time of your program in terms of relevant parameters. (In the `MIX` computer the problem of determining whether a memory location contains $-0$ or $+0$ is not quite trivial, and this can be a factor in your program.)

**5.** $[25]$ (Schorr and Waite.) Give a marking algorithm that combines Algorithms B and E as follows: The assumptions of Algorithm E with regard to fields within the nodes, etc., are retained; but an auxiliary stack $\texttt{STACK[1]}, \texttt{STACK[2]}, \dots, \texttt{STACK[N]}$ is used as in Algorithm B, and the mechanism of Algorithm E is employed only when the stack is full.

**6.** $[00]$ The quantitative discussion at the end of this section says that the cost of garbage collection is approximately $c_1\texttt{N} + c_2\texttt{M}$ units of time; where does the "$c_2\texttt{M}$" term come from?

**7.** $[24]$ (R. W. Floyd.) Design a marking algorithm that is similar to Algorithm E in using no auxiliary stack, except that (i) it has a more difficult task to do, because each node contains only `MARK`, `ALINK`, and `BLINK` fields — there is no `ATOM` field to provide additional control; yet (ii) it has a simpler task to do, because it marks only a binary tree instead of a general List. Here `ALINK` and `BLINK` are the usual `LLINK` and `RLINK` in a binary tree.

**► 8.** $[27]$ (L. P. Deutsch.) Design a marking algorithm similar to Algorithms D and E in that it uses no auxiliary memory for a stack, but modify the method so that it works with nodes of variable size and with a variable number of pointers having the following format: The first word of a node has two fields `MARK` and `SIZE`; the `MARK` field is to be treated as in Algorithm E, and the `SIZE` field contains a number $n \ge 0$. This means that there are $n$ consecutive words after the first word, each containing two fields `MARK` (which is zero and should remain so) and `LINK` (which is $\Lambda$ or points to the first word of another node). For example, a node with three pointers would comprise four consecutive words:

$$\begin{array}{lll}
\text{First word} & \texttt{MARK} = 0\text{ (will be set to }1\text{)} & \texttt{SIZE} = 3 \\
\text{Second word} & \texttt{MARK} = 0 & \texttt{LINK} = \text{first pointer} \\
\text{Third word} & \texttt{MARK} = 0 & \texttt{LINK} = \text{second pointer} \\
\text{Fourth word} & \texttt{MARK} = 0 & \texttt{LINK} = \text{third pointer.}
\end{array}$$

Your algorithm should mark all nodes reachable from a given node `P0`.

<!-- [Vol. 1 | Book Page 423 | PDF Page 439] -->

**► 9.** $[28]$ (D. Edwards.) Design an algorithm for the second phase of garbage collection that "compacts storage" in the following sense: Let $\texttt{NODE(1)}, \dots, \texttt{NODE(M)}$ be one-word nodes with fields `MARK`, `ATOM`, `ALINK`, and `BLINK`, as described in Algorithm E. Assume that $\texttt{MARK} = 1$ in all nodes that are not garbage. The desired algorithm should relocate the marked nodes, if necessary, so that they all appear in consecutive locations $\texttt{NODE(1)}, \dots, \texttt{NODE(K)}$, and at the same time the `ALINK` and `BLINK` fields of nonatomic nodes should be altered if necessary so that the List structure is preserved.

**► 10.** $[28]$ Design an algorithm that copies a List structure, assuming that an internal representation like that in $(7)$ is being used. (Thus, if your procedure is asked to copy the List whose head is the node at the upper left corner of $(7)$, a new set of Lists having $14$ nodes, and with structure and information identical to that shown in $(7)$, should be created.)

Assume that the List structure is stored in memory using `S`, `T`, `REF`, and `RLINK` fields as in $(9)$, and that $\texttt{NODE(P0)}$ is the head of the List to be copied. Assume further that the `REF` field in each List head node is $\Lambda$; to avoid the need for additional memory space, your copying procedure should make use of the `REF` fields (and reset them to $\Lambda$ again afterwards).

**11.** $[M30]$ Any List structure can be "fully expanded" into a tree structure by repeating all overlapping elements until none are left; when the List is recursive, this gives an infinite tree. For example, the List $(5)$ would expand into an infinite tree whose first four levels are

![Expanded infinite tree of List (5)](../../assets/vol1/fig_02_3_5_ex11_expanded_tree.png)

Design an algorithm to test the *equivalence* of two List structures, in the sense that they have the same diagram when fully expanded. For example, Lists $A$ and $B$ are equivalent in this sense, if

$$\begin{aligned}
A &= \bigl(a\colon C,\, b,\, a\colon(b\colon D)\bigr) \\
B &= \bigl(a\colon(b\colon D),\, b,\, a\colon E\bigr) \\
C &= \bigl(b\colon(a\colon C)\bigr) \\
D &= \bigl(a\colon(b\colon D)\bigr) \\
E &= \bigl(b\colon(a\colon C)\bigr).
\end{aligned}$$

**12.** $[30]$ (M. Minsky.) Show that it is possible to use a garbage collection method reliably in a "real time" application, for example when a computer is controlling some physical device, even when stringent upper bounds are placed on the maximum execution time required for each List operation performed. [*Hint:* Garbage collection can be arranged to work in parallel with the List operations, if appropriate care is taken.]
