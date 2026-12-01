<!-- [Vol. 1 | Book Page 254 | PDF Page 270] -->

### 2.2.3. Linked Allocation

Instead of keeping a linear list in sequential memory locations, we can make use of a much more flexible scheme in which each node contains a link to the next node of the list.

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Sequential allocation:} & \text{Linked allocation:} \\[4pt]
\begin{array}{l|c|}
\multicolumn{1}{c}{\text{Address}} & \multicolumn{1}{c}{\text{Contents}} \\[2pt]
\cline{2-2}
L_0 + c\text{:} & \text{Item 1} \\
\cline{2-2}
L_0 + 2c\text{:} & \text{Item 2} \\
\cline{2-2}
L_0 + 3c\text{:} & \text{Item 3} \\
\cline{2-2}
L_0 + 4c\text{:} & \text{Item 4} \\
\cline{2-2}
L_0 + 5c\text{:} & \text{Item 5} \\
\cline{2-2}
\end{array}
&
\begin{array}{l|c|c|}
\multicolumn{1}{c}{\text{Address}} & \multicolumn{2}{c}{\text{Contents}} \\[2pt]
\cline{2-3}
\text{A:} & \text{Item 1} & \text{B} \\
\cline{2-3}
\text{B:} & \text{Item 2} & \text{C} \\
\cline{2-3}
\text{C:} & \text{Item 3} & \text{D} \\
\cline{2-3}
\text{D:} & \text{Item 4} & \text{E} \\
\cline{2-3}
\text{E:} & \text{Item 5} & \Lambda \\
\cline{2-3}
\end{array}
\end{array}$$

<!-- [Vol. 1 | Book Page 255 | PDF Page 271] -->

Here A, B, C, D, and E are arbitrary locations in the memory, and $\Lambda$ is the null link (see Section 2.1). The program that uses this table in the case of sequential allocation would have an additional variable or constant whose value indicates that the table is five items in length, or else this information would be specified by a sentinel code within item 5 or in the following location. A program for linked allocation would have a link variable or link constant that points to A; all the other items of the list can be found from address A.

Recall from Section 2.1 that links are often shown simply by arrows, since the actual memory locations occupied are usually irrelevant. The linked table above might therefore be shown as follows:

![Linked list (1)](../../assets/vol1/eq_02_2_3_01_linked_list.png)

Here `FIRST` is a link variable pointing to the first node of the list.

We can make several obvious comparisons between these two basic forms of storage:

1) Linked allocation takes up additional memory space for the links. This can be the dominating factor in some situations. However, we frequently find that the information in a node does not take up a whole word anyway, so there is already space for a link field present. Also, it is possible in many applications to combine several items into one node so that there is only one link for several items of information (see exercise 2.5–2). But even more importantly, there is often an implicit *gain* in storage by the linked memory approach, since tables can overlap, sharing common parts; and in many cases, sequential allocation will not be as efficient as linked allocation unless a rather large number of additional memory locations are left vacant anyway. For example, the discussion at the end of the previous section explains why the systems described there are necessarily inefficient when memory is densely loaded.

2) It is easy to delete an item from within a linked list. For example, to delete item 3 we need only change the link associated with item 2. But with sequential allocation such a deletion generally implies moving a large part of the list up into different locations.

3) It is easy to insert an item into the midst of a list when the linked scheme is being used. For example, to insert an item $2\frac{1}{2}$ into $(1)$ we need to change only two links:

![Linked list insertion (2)](../../assets/vol1/eq_02_2_3_02_linked_insert.png)

By comparison, this operation would be extremely time-consuming in a long sequential table.

4) References to random parts of the list are much faster in the sequential case. To gain access to the $k$th item in the list, when $k$ is a variable, takes a fixed time in the sequential case, but we need $k$ iterations to march down to the right

<!-- [Vol. 1 | Book Page 256 | PDF Page 272] -->

place in the linked case. Thus the usefulness of linked memory is predicated on the fact that in the large majority of applications we want to walk through lists sequentially, not randomly; if items in the middle or at the bottom of the list are needed, we try to keep an additional link variable or list of link variables pointing to the proper places.

5) The linked scheme makes it easier to join two lists together, or to break one apart into two that will grow independently.

6) The linked scheme lends itself immediately to more intricate structures than simple linear lists. We can have a variable number of variable-size lists; any node of the list may be a starting point for another list; the nodes may simultaneously be linked together in several orders corresponding to different lists; and so on.

7) Simple operations, like proceeding sequentially through a list, are slightly faster for sequential lists on many computers. For `MIX`, the comparison is between "`INC1` $c$" and "`LD1 0,1(LINK)`", which is only one cycle different, but many machines do not enjoy the property of being able to load an index register from an indexed location. If the elements of a linked list belong to different pages in a bulk memory, the memory accesses might take significantly longer.

Thus we see that the linking technique, which frees us from any constraints imposed by the consecutive nature of computer memory, gives us a good deal more efficiency in some operations, while we lose some capabilities in other cases. It is usually clear which allocation technique will be most appropriate in a given situation, and both methods are often used in different lists of the same program.

In the next few examples we will assume for convenience that a node has one word and that it is broken into the two fields `INFO` and `LINK`:

$$\begin{array}{|ccc|cc|}
\hline
& \texttt{INFO} & & \texttt{LINK} & \\
\hline
\end{array}\,. \tag{3}$$

The use of linked allocation generally implies the existence of some mechanism for finding empty space available for a new node, when we wish to insert some newly created information onto a list. This is usually done by having a special list called the *list of available space*. We will call it the `AVAIL` list (or the `AVAIL` stack, since it is usually treated in a last-in-first-out manner). The set of all nodes not currently in use is linked together in a list just like any other list; the link variable `AVAIL` refers to the top element of this list. Thus, if we want to set link variable `X` to the address of a new node, and to reserve that node for future use, we can proceed as follows:

$$\texttt{X} \leftarrow \texttt{AVAIL}, \qquad \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}. \tag{4}$$

This effectively removes the top of the `AVAIL` stack and makes `X` point to the node just removed. *Operation $(4)$ occurs so often that we have a special notation for it: "$\texttt{X} \Leftarrow \texttt{AVAIL}$" will mean $\texttt{X}$ is set to point to a new node.*

When a node is deleted and no longer needed, process $(4)$ can be reversed:

$$\texttt{LINK(X)} \leftarrow \texttt{AVAIL}, \qquad \texttt{AVAIL} \leftarrow \texttt{X}. \tag{5}$$

<!-- [Vol. 1 | Book Page 257 | PDF Page 273] -->

This operation puts the node addressed by `X` back onto the list of raw material; we denote $(5)$ by "$\texttt{AVAIL} \Leftarrow \texttt{X}$".

Several important things have been omitted from this discussion of the `AVAIL` stack. We did not say how to set it up at the beginning of a program; clearly this can be done by (a) linking together all nodes that are to be used for linked memory, (b) setting `AVAIL` to the address of the first of these nodes, and (c) making the last node link to $\Lambda$. The set of all nodes that can be allocated is called the *storage pool*.

A more important omission in our discussion was the test for overflow: We neglected to check in $(4)$ if all available memory space has been taken. The operation $\texttt{X} \Leftarrow \texttt{AVAIL}$ should really be defined as follows:

$$\begin{aligned}
&\text{if } \texttt{AVAIL} = \Lambda\text{, then } \texttt{OVERFLOW}; \\
&\qquad\text{otherwise } \texttt{X} \leftarrow \texttt{AVAIL},\; \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}.
\end{aligned} \tag{6}$$

The possibility of overflow must always be considered. Here `OVERFLOW` generally means that we terminate the program with regrets; or else we can go into a "garbage collection" routine that attempts to find more available space. Garbage collection is discussed in Section 2.3.5.

There is another important technique for handling the `AVAIL` stack: We often do not know in advance how much memory space should be used for the storage pool. There may be a sequential table of variable size that wants to coexist in memory with the linked tables; in such a case we do not want the linked memory area to take any more space than is absolutely necessary. So suppose that we wish to place the linked memory area in ascending locations beginning with $L_0$ and that this area is never to extend past the value of variable `SEQMIN` (which represents the current lower bound of the sequential table). Then we can proceed as follows, using a new variable `POOLMAX`:

a) Initially set $\texttt{AVAIL} \leftarrow \Lambda$ and $\texttt{POOLMAX} \leftarrow L_0$.
b) The operation $\texttt{X} \Leftarrow \texttt{AVAIL}$ becomes the following:

$$\begin{aligned}
&\text{"If } \texttt{AVAIL} \ne \Lambda\text{, then } \texttt{X} \leftarrow \texttt{AVAIL},\; \texttt{AVAIL} \leftarrow \texttt{LINK(AVAIL)}. \\
&\text{Otherwise set } \texttt{X} \leftarrow \texttt{POOLMAX} \text{ and } \texttt{POOLMAX} \leftarrow \texttt{X} + c\text{, where } c \text{ is the} \\
&\qquad\text{node size; } \texttt{OVERFLOW} \text{ now occurs if } \texttt{POOLMAX} > \texttt{SEQMIN}\text{."}
\end{aligned} \tag{7}$$

c) When other parts of the program attempt to decrease the value of `SEQMIN`, they should sound the `OVERFLOW` alarm if $\texttt{SEQMIN} < \texttt{POOLMAX}$.
d) The operation $\texttt{AVAIL} \Leftarrow \texttt{X}$ is unchanged from $(5)$.

This idea actually represents little more than the previous method with a special recovery procedure substituted for the `OVERFLOW` situation in $(6)$. The net effect is to keep the storage pool as small as possible. Many people like to use this idea even when *all* lists occupy the storage pool area (so that `SEQMIN` is constant), since it avoids the rather time-consuming operation of initially linking all available cells together and it facilitates debugging. We could, of course, put the sequential list on the bottom and the pool on the top, having `POOLMIN` and `SEQMAX` instead of `POOLMAX` and `SEQMIN`.

<!-- [Vol. 1 | Book Page 258 | PDF Page 274] -->

Thus it is quite easy to maintain a pool of available nodes, in such a way that free nodes can efficiently be found and later returned. These methods give us a source of raw material to use in linked tables. Our discussion was predicated on the implicit assumption that all nodes have a fixed size, $c$; the cases that arise when different sizes of nodes are present are very important, but we will defer that discussion until Section 2.5. Now we will consider a few of the most common list operations in the special case where stacks and queues are involved.

The simplest kind of linked list is a stack. Figure 5 shows a typical stack, with a pointer `T` to the top of the stack. When the stack is empty, this pointer will have the value $\Lambda$.

![Fig. 5. A linked stack.](../../assets/vol1/fig_02_05_linked_stack.png)

It is clear how to insert ("push down") new information `Y` onto the top of such a stack, using an auxiliary pointer variable `P`.

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \qquad \texttt{INFO(P)} \leftarrow \texttt{Y}, \qquad \texttt{LINK(P)} \leftarrow \texttt{T}, \qquad \texttt{T} \leftarrow \texttt{P}. \tag{8}$$

Conversely, to set `Y` equal to the information at the top of the stack and to "pop up" the stack:

$$\begin{aligned}
&\text{If } \texttt{T} = \Lambda\text{, then } \texttt{UNDERFLOW}; \\
&\qquad\text{otherwise set } \texttt{P} \leftarrow \texttt{T},\; \texttt{T} \leftarrow \texttt{LINK(P)},\; \texttt{Y} \leftarrow \texttt{INFO(P)},\; \texttt{AVAIL} \Leftarrow \texttt{P}.
\end{aligned} \tag{9}$$

These operations should be compared with the analogous mechanisms for sequentially allocated stacks, $(2\text{a})$ and $(3\text{a})$ in Section 2.2.2. The reader should study $(8)$ and $(9)$ carefully, since they are extremely important operations.

Before looking at the case of queues, let us see how the stack operations can be expressed conveniently in programs for `MIX`. A program for insertion, with $\texttt{P} \equiv \text{rI1}$, can be written as follows:

$$\begin{array}{lll}
\left.\begin{array}{lll}
\texttt{INFO} & \texttt{EQU} & \texttt{0:3} & \text{Definition of the \texttt{INFO} field} \\
\texttt{LINK} & \texttt{EQU} & \texttt{4:5} & \text{Definition of the \texttt{LINK} field}
\end{array}\quad\right. \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LD1} & \texttt{AVAIL} & \texttt{P} \leftarrow \texttt{AVAIL}. \\
& \texttt{J1Z} & \texttt{OVERFLOW} & \text{Is } \texttt{AVAIL} = \Lambda\text{?} \\
& \texttt{LDA} & \texttt{0,1(LINK)} & \\
& \texttt{STA} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{LINK(P)}.
\end{array}\right\} \; \texttt{P} \Leftarrow \texttt{AVAIL} \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LDA} & \texttt{Y} & \\
& \texttt{STA} & \texttt{0,1(INFO)} & \texttt{INFO(P)} \leftarrow \texttt{Y}. \\
& \texttt{LDA} & \texttt{T} & \\
& \texttt{STA} & \texttt{0,1(LINK)} & \texttt{LINK(P)} \leftarrow \texttt{T}. \\
& \texttt{ST1} & \texttt{T} & \texttt{T} \leftarrow \texttt{P}. \qquad\qquad\qquad\qquad\blacksquare
\end{array}\right.
\end{array} \tag{10}$$

This takes 17 cycles, compared to 12 cycles for the comparable operation with a sequential table (although `OVERFLOW` in the sequential case would in many cases take considerably longer). In this program, as in others to follow in this chapter, `OVERFLOW` denotes either an ending routine or a subroutine that finds more space and returns to location $\text{rJ} - 2$.

<!-- [Vol. 1 | Book Page 259 | PDF Page 275] -->

A program for deletion is equally simple:

$$\begin{array}{lll}
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LD1} & \texttt{T} & \texttt{P} \leftarrow \texttt{T}. \\
& \texttt{J1Z} & \texttt{UNDERFLOW} & \text{Is } \texttt{T} = \Lambda\text{?} \\
& \texttt{LDA} & \texttt{0,1(LINK)} & \\
& \texttt{STA} & \texttt{T} & \texttt{T} \leftarrow \texttt{LINK(P)}. \\
& \texttt{LDA} & \texttt{0,1(INFO)} & \\
& \texttt{STA} & \texttt{Y} & \texttt{Y} \leftarrow \texttt{INFO(P)}.
\end{array}\right. \\
\left.\begin{array}{lll}
\phantom{\texttt{LINK}} & \texttt{LDA} & \texttt{AVAIL} & \\
& \texttt{STA} & \texttt{0,1(LINK)} & \texttt{LINK(P)} \leftarrow \texttt{AVAIL}. \\
& \texttt{ST1} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{P}.
\end{array}\right\} \; \begin{array}{c} \texttt{AVAIL} \Leftarrow \texttt{P} \\ \blacksquare \end{array}
\end{array} \tag{11}$$

It is interesting to observe that each of these operations involves a cyclic permutation of three links. For example, in the insertion operation let `P` be the value of `AVAIL` before the insertion; if $\texttt{P} \ne \Lambda$, we find that after the operation

- the value of `AVAIL` has become the previous value of `LINK(P)`,
- the value of `LINK(P)` has become the previous value of `T`, and
- the value of `T` has become the previous value of `AVAIL`.

So the insertion process (except for setting $\texttt{INFO(P)} \leftarrow \texttt{Y}$) is the cyclic permutation

![Cyclic permutation for insertion](../../assets/vol1/diag_02_2_3_cyclic_insert.png)

Similarly in the case of deletion, where `P` has the value of `T` before the operation and we assume that $\texttt{P} \ne \Lambda$, we have $\texttt{Y} \leftarrow \texttt{INFO(P)}$ and

![Cyclic permutation for deletion](../../assets/vol1/diag_02_2_3_cyclic_delete.png)

The fact that the permutation is cyclic is not really a relevant issue, since *any* permutation of three elements that moves every element is cyclic. The important point is rather that precisely three links are permuted in these operations.

The insertion and deletion algorithms of $(8)$ and $(9)$ have been described for stacks, but they apply much more generally to insertion and deletion in *any* linear list. Insertion, for example, is performed just before the node pointed to by link variable `T`. The insertion of item $2\frac{1}{2}$ in $(2)$ above would be done by using operation $(8)$ with $\texttt{T} = \texttt{LINK(LINK(FIRST))}$.

Linked allocation applies in a particularly convenient way to queues. In this case it is easy to see that the links should run from the front of the queue towards the rear, so that when a node is removed from the front, the new front node is directly specified. We will make use of pointers `F` and `R`, to the front and rear:

![Linked queue (12)](../../assets/vol1/eq_02_2_3_12_linked_queue.png)

Except for `R`, this diagram is abstractly identical to Fig. 5 on page 258.

<!-- [Vol. 1 | Book Page 260 | PDF Page 276] -->

Whenever the layout of a list is designed, it is important to specify all conditions carefully, particularly for the case when the list is empty. One of the most common programming errors connected with linked allocation is the failure to handle empty lists properly; the other common error is to forget about changing some of the links when a structure is being manipulated. In order to avoid the first type of error, we should always examine the "boundary conditions" carefully. To avoid making the second type of error, it is helpful to draw "before and after" diagrams and to compare them, in order to see which links must change.

Let's illustrate the remarks of the preceding paragraph by applying them to the case of queues. First consider the insertion operation: If $(12)$ is the situation before insertion, the picture after insertion at the rear of the queue should be

![Queue insertion (13)](../../assets/vol1/eq_02_2_3_13_queue_insert.png)

(The notation used here implies that a new node has been obtained from the `AVAIL` list.) Comparing $(12)$ and $(13)$ shows us how to proceed when inserting the information `Y` at the rear of the queue:

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \quad \texttt{INFO(P)} \leftarrow \texttt{Y}, \quad \texttt{LINK(P)} \leftarrow \Lambda, \quad \texttt{LINK(R)} \leftarrow \texttt{P}, \quad \texttt{R} \leftarrow \texttt{P}. \tag{14}$$

Let us now consider the "boundary" situation when the queue is empty: In this case the situation before insertion is yet to be determined, and the situation "after" is

![Queue after insertion into empty queue (15)](../../assets/vol1/eq_02_2_3_15_queue_empty_insert.png)

It is desirable to have operations $(14)$ apply in this case also, even if insertion into an empty queue means that we must change *both* `F` and `R`, not only `R`. We find that $(14)$ will work properly if $\texttt{R} = \texttt{LOC(F)}$ when the queue is empty, *assuming that $\texttt{F} \equiv \texttt{LINK(LOC(F))}$; the value of variable $\texttt{F}$ must be stored in the $\texttt{LINK}$ field of its location* if this idea is to work. In order to make the testing for an empty queue as efficient as possible, we will let $\texttt{F} = \Lambda$ in this case. Our policy is therefore that

$$\textit{an empty queue is represented by } \texttt{F} = \Lambda \textit{ and } \texttt{R} = \texttt{LOC(F)}.$$

If the operations $(14)$ are applied under these circumstances, we obtain $(15)$.

The deletion operation for queues is derived in a similar fashion. If $(12)$ is the situation before deletion, the situation afterwards is

![Queue deletion (16)](../../assets/vol1/eq_02_2_3_16_queue_delete.png)

For the boundary conditions we must make sure that the deletion operation works when the queue is empty either before or after the operation. These

<!-- [Vol. 1 | Book Page 261 | PDF Page 277] -->

considerations lead us to the following way to do queue deletion in general:

$$\begin{aligned}
&\text{If } \texttt{F} = \Lambda\text{, then } \texttt{UNDERFLOW}; \\
&\text{otherwise set } \texttt{P} \leftarrow \texttt{F},\; \texttt{F} \leftarrow \texttt{LINK(P)},\; \texttt{Y} \leftarrow \texttt{INFO(P)},\; \texttt{AVAIL} \Leftarrow \texttt{P}, \\
&\qquad\qquad\qquad\qquad\qquad\qquad\text{and if } \texttt{F} = \Lambda\text{, then set } \texttt{R} \leftarrow \texttt{LOC(F)}.
\end{aligned} \tag{17}$$

Notice that `R` must be changed when the queue becomes empty; this is precisely the type of "boundary condition" we should always be watching for.

These suggestions are not the only way to represent queues in a linearly linked fashion; exercise 30 describes a somewhat more natural alternative, and we will give other methods later in this chapter. Indeed, none of the operations above are meant to be prescribed as the only way to do something; they are intended as examples of the basic means of operating with linked lists. The reader who has had only a little previous experience with such techniques will find it helpful to reread the present section up to this point before going on.

So far in this chapter we have discussed how to perform certain operations on tables, but our discussions have always been "abstract," in the sense that we never exhibited actual programs in which the particular techniques were useful. People aren't generally motivated to study abstractions of a problem until they've seen enough special instances of the problem to arouse their interest. The operations discussed so far — manipulations of variable-size lists of information by insertion and deletion, and the use of tables as stacks or queues — are of such wide application, it is hoped that the reader will have encountered them often enough already to grant their importance. But now we will leave the realm of the abstract as we begin to study a series of significant practical examples of the techniques of this chapter.

Our first example is a problem called *topological sorting*, which is an important process needed in connection with network problems, with so-called PERT charts, and even with linguistics; in fact, it is of potential use whenever we have a problem involving a *partial ordering*. A partial ordering of a set $S$ is a relation between the objects of $S$, which we may denote by the symbol "$\preceq$", satisfying the following properties for any objects $x$, $y$, and $z$ (not necessarily distinct) in $S$:

- i) If $x \preceq y$ and $y \preceq z$, then $x \preceq z$. (Transitivity.)
- ii) If $x \preceq y$ and $y \preceq x$, then $x = y$. (Antisymmetry.)
- iii) $x \preceq x$. (Reflexivity.)

The notation $x \preceq y$ may be read "$x$ precedes or equals $y$." If $x \preceq y$ and $x \ne y$, we write $x \prec y$ and say "$x$ precedes $y$." It is easy to see from (i), (ii), and (iii) that we always have

- $\text{i}')$ If $x \prec y$ and $y \prec z$, then $x \prec z$. (Transitivity.)
- $\text{ii}')$ If $x \prec y$, then $y \not\prec x$. (Asymmetry.)
- $\text{iii}')$ $x \not\prec x$. (Irreflexivity.)

<!-- [Vol. 1 | Book Page 262 | PDF Page 278] -->

The relation denoted by $y \not\prec x$ means "$y$ does not precede $x$." If we start with a relation $\prec$ satisfying properties $(\text{i}')$, $(\text{ii}')$, and $(\text{iii}')$, we can reverse the process above and define $x \preceq y$ if $x \prec y$ or $x = y$; then properties (i), (ii), and (iii) are true. Therefore we may regard either properties (i), (ii), (iii) or properties $(\text{i}')$, $(\text{ii}')$, $(\text{iii}')$ as the definition of partial order. Notice that property $(\text{ii}')$ is actually a consequence of $(\text{i}')$ and $(\text{iii}')$, although (ii) does not follow from (i) and (iii).

Partial orderings occur quite frequently in everyday life as well as in mathematics. As examples from mathematics we can mention the relation $x \le y$ between real numbers $x$ and $y$; the relation $x \subseteq y$ between sets of objects; the relation $x \backslash y$ ($x$ divides $y$) between positive integers. In the case of PERT networks, $S$ is a set of jobs that must be done, and the relation "$x \prec y$" means "$x$ must be done before $y$."

![Fig. 6. A partial ordering.](../../assets/vol1/fig_02_06_partial_ordering.png)

We will naturally assume that $S$ is a finite set, since we want to work with $S$ inside a computer. A partial ordering on a finite set can always be illustrated by drawing a diagram such as Fig. 6, in which the objects are represented by small boxes and the relation is represented by arrows between these boxes; $x \prec y$ means there is a path from the box labeled $x$ to box $y$ that follows the direction of the arrows. Property (ii) of partial ordering means there are *no closed loops* (no paths that close on themselves) in the diagram. If an arrow were drawn from 4 to 1 in Fig. 6, we would no longer have a partial ordering.

The problem of topological sorting is to *embed the partial order in a linear order*; that is, to arrange the objects into a linear sequence $a_1 a_2 \dots a_n$ such that whenever $a_j \prec a_k$, we have $j < k$. Graphically, this means that the boxes are to be rearranged into a line so that all arrows go towards the right (see Fig. 7). It is not immediately obvious that such a rearrangement is possible in every case, although such a rearrangement certainly could not be done if any loops were present. Therefore the algorithm we will give is interesting not only because it does a useful operation, but also because it proves that this operation is *possible* for every partial ordering.

As an example of topological sorting, imagine a large glossary containing definitions of technical terms. We can write $w_2 \prec w_1$ if the definition of word $w_1$

<!-- [Vol. 1 | Book Page 263 | PDF Page 279] -->

![Fig. 7. The ordering relation of Fig. 6 after topological sorting.](../../assets/vol1/fig_02_07_topological_order.png)

depends directly or indirectly on that of word $w_2$. This relation is a partial ordering provided that there are no "circular" definitions. The problem of topological sorting in this case is to *find a way to arrange the words in the glossary so that no term is used before it has been defined*. Analogous problems arise in writing programs to process the declarations in certain assembly and compiler languages; they also arise in writing a user's manual describing a computer language or in writing textbooks about information structures.

There is a very simple way to do topological sorting: We start by taking an object that is not preceded by any other object in the ordering. This object may be placed first in the output. Now we remove this object from the set $S$; the resulting set is again partially ordered, and the process can be repeated until the whole set has been sorted. For example, in Fig. 6 we could start by removing 1 or 9; after 1 has been removed, 3 can be taken, and so on. The only way in which this algorithm could fail would be if there were a nonempty partially ordered set in which every element was preceded by another; for in such a case the algorithm would find nothing to do. But if every element is preceded by another, we could construct an arbitrarily long sequence $b_1, b_2, b_3, \dots$ in which $b_{j+1} \prec b_j$. Since $S$ is finite, we must have $b_j = b_k$ for some $j < k$; but this implies that $b_k \preceq b_{j+1}$, contradicting (ii).

In order to implement this process efficiently by computer, we need to be ready to perform the actions described above, namely to locate objects that are not preceded by any others, and to remove them from the set. Our implementation is also influenced by the desired input and output characteristics. The most general program would accept alphabetic names for the objects and would allow gigantic sets of objects to be sorted — more than could possibly fit in the computer memory at once. Such complications would obscure the main points we are trying to make here, however; the handling of alphabetic data can be done efficiently by using the methods of Chapter 6, and the handling of large networks is left as an interesting project for the reader.

Therefore we will assume that the objects to be sorted are numbered from $1$ to $n$ in any order. The input of the program will be on tape unit 1: Each tape record contains 50 pairs of numbers, where the pair $(j, k)$ means that object $j$ precedes object $k$. The first pair, however, is $(0, n)$, where $n$ is the number of objects. The pair $(0, 0)$ terminates the input. We shall assume that $n$ plus the number of relation pairs will fit comfortably in memory; and we shall assume that it is not necessary to check the input for validity. The output is to be the numbers of the objects in sorted order, followed by the number 0, on tape unit 2.

<!-- [Vol. 1 | Book Page 264 | PDF Page 280] -->

As an example of the input, we might have the pairs

$$9 \prec 2, \; 3 \prec 7, \; 7 \prec 5, \; 5 \prec 8, \; 8 \prec 6, \; 4 \prec 6, \; 1 \prec 3, \; 7 \prec 4, \; 9 \prec 5, \; 2 \prec 8. \tag{18}$$

It is not necessary to give any more pairs than are needed to characterize the desired partial ordering. Thus, additional relations like $9 \prec 8$ (which can be deduced from $9 \prec 5$ and $5 \prec 8$) may be omitted from or added to the input without harm. In general, it is necessary to give only the pairs corresponding to arrows on a diagram such as Fig. 6.

The algorithm that follows uses a sequential table $\texttt{X}[1], \texttt{X}[2], \dots, \texttt{X}[n]$, and each node $\texttt{X}[k]$ has the form

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{COUNT}[k] & \texttt{TOP}[k] \\
\hline
\end{array}\,.$$

Here $\texttt{COUNT}[k]$ is the *number of direct predecessors* of object $k$ (the number of pairs $j \prec k$ that have appeared in the input), and $\texttt{TOP}[k]$ is a link to the beginning of the *list of direct successors* of object $k$. The latter list contains entries in the format

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{SUC} & \texttt{NEXT} \\
\hline
\end{array}\,,$$

where `SUC` is a direct successor of $k$ and `NEXT` is the next item of the list. As an example of these conventions, Fig. 8 shows the schematic contents of memory corresponding to the input $(18)$.

![Fig. 8. Computer representation of Fig. 6 corresponding to the relations (18).](../../assets/vol1/fig_02_08_computer_rep_fig6.png)

Using this memory layout, it is not difficult to work out the algorithm. We want to output the nodes whose `COUNT` field is zero, then to decrease the `COUNT` fields of all successors of those nodes by one. The trick is to avoid doing any "searching" for nodes whose `COUNT` field is zero, and this can be done by maintaining a queue containing those nodes. The links for this queue are kept in the `COUNT` field, which by now has served its previous purpose; for clarity in the algorithm below, we use the notation $\texttt{QLINK}[k]$ to stand for $\texttt{COUNT}[k]$ when that field is no longer being used to keep a count.

<!-- [Vol. 1 | Book Page 265 | PDF Page 281] -->

**Algorithm T** (*Topological sort*). This algorithm inputs pairs of relations $j \prec k$, indicating that object $j$ precedes object $k$ in a certain partial ordering, assuming that $1 \le j, k \le n$. The output is the set of $n$ objects embedded in linear order. The internal tables used are: $\texttt{QLINK}[0]$, $\texttt{COUNT}[1] = \texttt{QLINK}[1]$, $\texttt{COUNT}[2] = \texttt{QLINK}[2]$, $\dots$, $\texttt{COUNT}[n] = \texttt{QLINK}[n]$; $\texttt{TOP}[1], \texttt{TOP}[2], \dots, \texttt{TOP}[n]$; a storage pool with one node for each input relation and with `SUC` and `NEXT` fields as shown above; `P`, a link variable used to refer to the nodes in the storage pool; `F` and `R`, integer-valued variables used to refer to the front and rear of a queue whose links are in the `QLINK` table; and `N`, a variable that counts how many objects have yet to be output.

- **T1.** [Initialize.] Input the value of $n$. Set $\texttt{COUNT}[k] \leftarrow 0$ and $\texttt{TOP}[k] \leftarrow \Lambda$ for $1 \le k \le n$. Set $\texttt{N} \leftarrow n$.
- **T2.** [Next relation.] Get the next relation "$j \prec k$" from the input; if the input has been exhausted, however, go to T4.
- **T3.** [Record the relation.] Increase $\texttt{COUNT}[k]$ by one. Set

$$\texttt{P} \Leftarrow \texttt{AVAIL}, \quad \texttt{SUC(P)} \leftarrow k, \quad \texttt{NEXT(P)} \leftarrow \texttt{TOP}[j], \quad \texttt{TOP}[j] \leftarrow \texttt{P}.$$

(This is operation $(8)$.) Go back to T2.

- **T4.** [Scan for zeros.] (At this point we have completed the input phase; the input $(18)$ would now have been transformed into the computer representation shown in Fig. 8. The next job is to initialize the queue of output, which is linked together in the `QLINK` field.) Set $\texttt{R} \leftarrow 0$ and $\texttt{QLINK}[0] \leftarrow 0$. For $1 \le k \le n$ examine $\texttt{COUNT}[k]$, and if it is zero, set $\texttt{QLINK}[\texttt{R}] \leftarrow k$ and $\texttt{R} \leftarrow k$. After this has been done for all $k$, set $\texttt{F} \leftarrow \texttt{QLINK}[0]$ (which will contain the first value $k$ encountered for which $\texttt{COUNT}[k]$ was zero).
- **T5.** [Output front of queue.] Output the value of `F`. If $\texttt{F} = 0$, go to T8; otherwise, set $\texttt{N} \leftarrow \texttt{N} - 1$, and set $\texttt{P} \leftarrow \texttt{TOP}[\texttt{F}]$. (Since the `QLINK` and `COUNT` tables overlap, we have $\texttt{QLINK}[\texttt{R}] = 0$; therefore the condition $\texttt{F} = 0$ occurs when the queue is empty.)
- **T6.** [Erase relations.] If $\texttt{P} = \Lambda$, go to T7. Otherwise decrease $\texttt{COUNT}[\texttt{SUC(P)}]$ by one, and if it has thereby gone down to zero, set $\texttt{QLINK}[\texttt{R}] \leftarrow \texttt{SUC(P)}$ and $\texttt{R} \leftarrow \texttt{SUC(P)}$. Set $\texttt{P} \leftarrow \texttt{NEXT(P)}$ and repeat this step. (We are removing all relations of the form "$\texttt{F} \prec k$" for some $k$ from the system, and putting new nodes into the queue when all their predecessors have been output.)
- **T7.** [Remove from queue.] Set $\texttt{F} \leftarrow \texttt{QLINK}[\texttt{F}]$ and go back to T5.
- **T8.** [End of process.] The algorithm terminates. If $\texttt{N} = 0$, we have output all of the object numbers in the desired "topological order," followed by a zero. Otherwise the `N` object numbers not yet output contain a loop, in violation of the hypothesis of partial order. (See exercise 23 for an algorithm that prints out the contents of one such loop.) $\blacksquare$

The reader will find it helpful to try this algorithm by hand on the input $(18)$. Algorithm T shows a nice interplay between sequential memory and linked

<!-- [Vol. 1 | Book Page 266 | PDF Page 282] -->

memory techniques. Sequential memory is used for the main table $\texttt{X}[1], \dots, \texttt{X}[n]$, which contains the $\texttt{COUNT}[k]$ and $\texttt{TOP}[k]$ entries, because we want to make references to "random" parts of this table in step T3. (If the input were alphabetic, however, another type of table would be used for speedier search, as in Chapter 6.) Linked memory is used for the tables of "immediate successors," since those table entries have no particular order in the input. The queue of nodes waiting to be output is kept in the midst of the sequential table by linking the nodes together in output order. This linking is done by table index instead of by address; in other words, when the front of the queue is $\texttt{X}[k]$, we have $\texttt{F} = k$ instead of $\texttt{F} = \texttt{LOC(X}[k]\texttt{)}$. The queue operations used in steps T4, T6, and T7 are not identical to those in $(14)$ and $(17)$, since we are taking advantage of special properties of the queue in this system; no nodes need to be created or returned to available space during this part of the algorithm.

The coding of Algorithm T in `MIX` assembly language has a few additional points of interest. Since no deletion from tables is made in the algorithm (because no storage must be freed for later use), the operation $\texttt{P} \Leftarrow \texttt{AVAIL}$ can be done in an extremely simple way, as shown in lines 19 and 32 below; we need not keep any linked pool of memory, and we can choose new nodes consecutively. The program includes complete input and output with magnetic tape, according to the conventions mentioned above, but buffering is omitted for the sake of simplicity. The reader should not find it very difficult to follow the details of the coding in this program, since it corresponds directly to Algorithm T. The efficient use of index registers, which is an important aspect of linked memory processing, is illustrated here.

**Program T** (*Topological sort*). In this program, the following equivalences should be noted: $\text{rI6} \equiv \texttt{N}$, $\text{rI5} \equiv \text{buffer pointer}$, $\text{rI4} \equiv k$, $\text{rI3} \equiv j \text{ and } \texttt{R}$, $\text{rI2} \equiv \texttt{AVAIL} \text{ and } \texttt{P}$, $\text{rI1} \equiv \texttt{F}$, $\texttt{TOP}[j] \equiv \texttt{X} + j\text{(4:5)}$, $\texttt{COUNT}[j] \equiv \texttt{QLINK}[k] \equiv \texttt{X} + k\text{(2:3)}$.

```mixal
01 * BUFFER AREA AND FIELD DEFINITIONS
02 COUNT    EQU  2:3                    Definition of symbolic
03 QLINK    EQU  2:3                      names of fields
04 TOP      EQU  4:5
05 SUC      EQU  2:3
06 NEXT     EQU  4:5
07 TAPEIN   EQU  1                      Input is on tape unit 1
08 TAPEOUT  EQU  2                      Output is on tape unit 2
09 BUFFER   ORIG *+100                  Tape buffer area
10          CON  -1                     Sentinel at end of buffer
11 * INPUT PHASE
12 TOPSORT  IN   BUFFER(TAPEIN)   1     T1. Initialize. Read in the first
13          JBUS *(TAPEIN)                tape block; wait for completion.
14 1H       LD6  BUFFER+1         1     N <- n.
15          ENT4 0,6              1
16          STZ  X,4              n+1   Set COUNT[k] <- 0 and TOP[k] <- Lambda,
17          DEC4 1                n+1     for 0 <= k <= n.
18          J4NN *-2              n+1   (Anticipate QLINK[0] <- 0 in step T4.)
19          ENT2 X,6              1     Available storage starts after X[n].
```

<!-- [Vol. 1 | Book Page 267 | PDF Page 283] -->

![Fig. 9. Topological sorting.](../../assets/vol1/fig_02_09_topological_sorting.png)

```mixal
20          ENT5 BUFFER+2         1     Prepare to read the first pair (j, k).
21 2H       LD3  0,5              m+b   T2. Next relation.
22          J3P  3F               m+b   Is j > 0?
23          J3Z  4F               b     Is input exhausted?
24          IN   BUFFER(TAPEIN)   b-1   Sentinel sensed; read another
25          JBUS *(TAPEIN)                tape block, wait for completion.
26          ENT5 BUFFER           b-1   Reset the buffer pointer.
27          JMP  2B               b-1
28 3H       LD4  1,5              m     T3. Record the relation.
29          LDA  X,4(COUNT)       m     COUNT[k]
30          INCA 1                m       + 1
31          STA  X,4(COUNT)       m       -> COUNT[k].
32          INC2 1                m     AVAIL <- AVAIL + 1.
33          LDA  X,3(TOP)         m     TOP[j]
34          STA  0,2(NEXT)        m       -> NEXT(P).
35          ST4  0,2(SUC)         m     k -> SUC(P).
36          ST2  X,3(TOP)         m     P -> TOP[j].
37          INC5 2                m     Increase buffer pointer.
38          JMP  2B               m
39 4H       IOC  0(TAPEIN)        1     Rewind the input tape.
40          ENT4 0,6              1     T4. Scan for zeros. k <- n.
41          ENT5 -100             1     Reset buffer pointer for output.
42          ENT3 0                1     R <- 0.
43 4H       LDA  X,4(COUNT)       n     Examine COUNT[k].
44          JAP  *+3              n     Is it nonzero?
45          ST4  X,3(QLINK)       a     QLINK[R] <- k.
46          ENT3 0,4              a     R <- k.
47          DEC4 1                n
48          J4P  4B               n     n >= k >= 1.
```

<!-- [Vol. 1 | Book Page 268 | PDF Page 284] -->

```mixal
49 * SORTING PHASE
50          LD1  X(QLINK)         1     F <- QLINK[0].
51 5H       JBUS *(TAPEOUT)             T5. Output front of queue.
52          ST1  BUFFER+100,5     n+1   Store F in buffer area.
53          J1Z  8F               n+1   Is F zero?
54          INC5 1                n     Advance buffer pointer.
55          J5N  *+3              n     Test if buffer is full.
56          OUT  BUFFER(TAPEOUT)  c-1   If so, output a tape block.
57          ENT5 -100             c-1   Reset the buffer pointer.
58          DEC6 1                n     N <- N - 1.
59          LD2  X,1(TOP)         n     P <- TOP[F].
60          J2Z  7F               n     T6. Erase relations.
61 6H       LD4  0,2(SUC)         m     rI4 <- SUC(P).
62          LDA  X,4(COUNT)       m     COUNT[rI4]
63          DECA 1                m       - 1
64          STA  X,4(COUNT)       m       -> COUNT[rI4].
65          JAP  *+3              m     Has zero been reached?
66          ST4  X,3(QLINK)       n-a   If so, set QLINK[R] <- rI4.
67          ENT3 0,4              n-a   R <- rI4.
68          LD2  0,2(NEXT)        m     P <- NEXT(P).
69          J2P  6B               m     If P != Lambda, repeat.
70 7H       LD1  X,1(QLINK)       n     T7. Remove from queue.
71          JMP  5B               n     F <- QLINK(F), go to T5.
72 8H       OUT  BUFFER(TAPEOUT)  1     T8. End of process.
73          IOC  0(TAPEOUT)       1     Output last block and rewind.
74          HLT  0,6              1     Stop, displaying N on console.
75 X        END  TOPSORT                Beginning of table area  _
```

The analysis of Algorithm T is quite simple with the aid of Kirchhoff's law; the execution time has the approximate form $c_1 m + c_2 n$, where $m$ is the number of input relations, $n$ is the number of objects, and $c_1$ and $c_2$ are constants. It is hard to imagine a faster algorithm for this problem! The exact quantities in the analysis are given with Program T above, where $a =$ number of objects with no predecessor, $b =$ number of tape records in input $= \lceil (m + 2)/50 \rceil$, and $c =$ number of tape records in output $= \lceil (n + 1)/100 \rceil$. Exclusive of input-output operations, the total running time in this case is only $(32m + 24n + 7b + 2c + 16)u$.

A topological sorting technique similar to Algorithm T (but without the important feature of the queue links) was first published by A. B. Kahn, *CACM* **5** (1962), 558–562. The fact that topological sorting of a partial ordering is always possible was first proved in print by E. Szpilrajn, *Fundamenta Mathematicæ* **16** (1930), 386–389; he proved it for infinite sets as well as finite sets, and mentioned that the result was already known to several of his colleagues.

In spite of the fact that Algorithm T is so efficient, we will study an even better algorithm for topological sorting in Section 7.4.1.

---

#### EXERCISES

**► 1.** $[10]$ Operation $(9)$ for popping up a stack mentions the possibility of `UNDERFLOW`; why doesn't operation $(8)$, pushing down a stack, mention the possibility of `OVERFLOW`?

<!-- [Vol. 1 | Book Page 269 | PDF Page 285] -->

**2.** $[22]$ Write a "general purpose" `MIX` subroutine to do the insertion operation, $(10)$. This subroutine should have the following specifications (as in Section 1.4.1):

$$\begin{array}{lll}
\text{Calling sequence:} & \texttt{JMP} & \texttt{INSERT} & \text{Jump to subroutine.} \\
& \texttt{NOP} & \texttt{T} & \text{Location of pointer variable} \\
\text{Entry conditions:} & \multicolumn{3}{l}{\text{rA} = \text{information to be put into the \texttt{INFO} field of a new node.}} \\
\text{Exit conditions:} & \multicolumn{3}{l}{\text{The stack whose pointer is the link variable \texttt{T} has the new node on}} \\
& \multicolumn{3}{l}{\text{top; } \text{rI1} = \texttt{T}\text{; rI2, rI3 are altered.}}
\end{array}$$

**3.** $[22]$ Write a "general purpose" `MIX` subroutine to do the deletion operation, $(11)$. This subroutine should have the following specifications:

$$\begin{array}{lll}
\text{Calling sequence:} & \texttt{JMP} & \texttt{DELETE} & \text{Jump to subroutine.} \\
& \texttt{NOP} & \texttt{T} & \text{Location of pointer variable} \\
& \texttt{JMP} & \texttt{UNDERFLOW} & \text{First exit, if \texttt{UNDERFLOW} sensed} \\
\text{Entry conditions:} & \multicolumn{3}{l}{\text{None}} \\
\text{Exit conditions:} & \multicolumn{3}{l}{\text{If the stack whose pointer is the link variable \texttt{T} is empty, the first}} \\
& \multicolumn{3}{l}{\text{exit is taken; otherwise the top node of that stack is deleted, and exit}} \\
& \multicolumn{3}{l}{\text{is made to the third location following "\texttt{JMP DELETE}". In the latter}} \\
& \multicolumn{3}{l}{\text{case, } \text{rI1} = \texttt{T} \text{ and rA is the contents of the \texttt{INFO} field of the deleted}} \\
& \multicolumn{3}{l}{\text{node. In either case, rI2 and rI3 are used by this subroutine.}}
\end{array}$$

**4.** $[22]$ The program in $(10)$ is based on the operation $\texttt{P} \Leftarrow \texttt{AVAIL}$, as given in $(6)$. Show how to write an `OVERFLOW` subroutine so that, without *any* change in the coding $(10)$, the operation $\texttt{P} \Leftarrow \texttt{AVAIL}$ makes use of `SEQMIN`, as given by $(7)$. For general-purpose use, your subroutine should not change the contents of any registers, except rJ and possibly the comparison indicator. It should exit to location $\text{rJ} - 2$, instead of the usual rJ.

**5.** $[24]$ Operations $(14)$ and $(17)$ give the effect of a queue; show how to define the further operation "insert at front" so as to obtain all the actions of an output-restricted deque. How could the operation "delete from rear" be defined (so that we would have a general deque)?

**6.** $[21]$ In operation $(14)$ we set $\texttt{LINK(P)} \leftarrow \Lambda$, while the very next insertion at the rear of the queue will change the value of this same link field. Show how the setting of $\texttt{LINK(P)}$ in $(14)$ could be avoided if we make a change to the testing of "$\texttt{F} = \Lambda$" in $(17)$.

**7.** $[23]$ Design an algorithm to "invert" a linked linear list such as $(1)$, that is, to change its links so that the items appear in the opposite order. [If, for example, the list $(1)$ were inverted, we would have `FIRST` linking to the node containing item 5; that node would link to the one containing item 4; etc.] Assume that the nodes have the form $(3)$.

**8.** $[24]$ Write a `MIX` program for the problem of exercise 7, attempting to design your program to operate as fast as possible.

**9.** $[20]$ Which of the following relations is a partial ordering on the specified set $S$? [*Note:* If the relation "$x \prec y$" is defined below, the intent is to define the relation "$x \preceq y \equiv (x \prec y \text{ or } x = y)$," and then to determine whether $\preceq$ is a partial ordering.] (a) $S = \text{all rational numbers}$, $x \prec y$ means $x > y$. (b) $S = \text{all people}$, $x \prec y$ means $x$ is an ancestor of $y$. (c) $S = \text{all integers}$, $x \preceq y$ means $x$ is a multiple of $y$ (that is, $x \bmod y = 0$). (d) $S = \text{all the mathematical results proved in this book}$, $x \prec y$ means the proof of $y$ depends upon the truth of $x$. (e) $S = \text{all positive integers}$, $x \preceq y$ means $x + y$ is even. (f) $S = \text{a set of subroutines}$, $x \prec y$ means "$x$ calls $y$," that is, $y$ may be in operation while $x$ is in operation, with recursion not allowed.

<!-- [Vol. 1 | Book Page 270 | PDF Page 286] -->

**10.** $[M21]$ Given that "$\subset$" is a relation that satisfies properties (i) and (ii) of a partial ordering, prove that the relation "$\preceq$", defined by the rule "$x \preceq y$ if and only if $x = y$ or $x \subset y$," satisfies all three properties of a partial ordering.

**► 11.** $[24]$ The result of topological sorting is not always completely determined, since there may be several ways to arrange the nodes and to satisfy the conditions of topological order. Find all possible ways to arrange the nodes of Fig. 6 into topological order.

**12.** $[M20]$ There are $2^n$ subsets of a set of $n$ elements, and these subsets are partially ordered by the set-inclusion relation. Give two interesting ways to arrange these subsets in topological order.

**13.** $[M48]$ How many ways are there to arrange the $2^n$ subsets described in exercise 12 into topological order? (Give the answer as a function of $n$.)

**14.** $[M21]$ A *linear ordering* of a set $S$, also called a *total ordering*, is a partial ordering that satisfies the additional "comparability" condition

$$\text{(iv)} \qquad \text{For any two objects } x, y \text{ in } S\text{, either } x \preceq y \text{ or } y \preceq x.$$

Prove directly from the definitions given that a topological sort can result in only one possible output if and only if the relation $\preceq$ is a linear ordering. (You may assume that the set $S$ is finite.)

**15.** $[M25]$ Show that for any partial ordering on a finite set $S$ there is a *unique* set of irredundant pairs of relations that characterizes this ordering, as in $(18)$ and Fig. 6. Is the same fact true also when $S$ is an infinite set?

**16.** $[M22]$ Given any partial ordering on a set $S = \{x_1, \dots, x_n\}$, we can construct its *incidence matrix* $(a_{ij})$, where $a_{ij} = 1$ if $x_i \preceq x_j$, and $a_{ij} = 0$ otherwise. Show that there is a way to permute the rows and columns of this matrix so that all entries below the diagonal are zero.

**► 17.** $[21]$ What output does Algorithm T produce if it is presented with the input $(18)$?

**18.** $[20]$ What, if anything, is the significance of the values of $\texttt{QLINK}[0], \texttt{QLINK}[1], \dots, \texttt{QLINK}[n]$ when Algorithm T terminates?

**19.** $[18]$ In Algorithm T we examine the front position of the queue in step T5, but do not remove that element from the queue until step T7. What would happen if we set $\texttt{F} \leftarrow \texttt{QLINK}[\texttt{F}]$ at the conclusion of step T5, instead of in T7?

**► 20.** $[24]$ Algorithm T uses `F`, `R`, and the `QLINK` table to obtain the effect of a queue that contains those nodes whose `COUNT` field has become zero but whose successor relations have not yet been removed. Could a stack be used for this purpose instead of a queue? If so, compare the resulting algorithm with Algorithm T.

**21.** $[21]$ Would Algorithm T still perform a valid topological sort if one of the relations "$j \prec k$" were repeated several times in the input? What if the input contained a relation of the form "$j \prec j$"?

**22.** $[23]$ Program T assumes that its input tape contains valid information, but a program that is intended for general use should always make careful tests on its input so that clerical errors can be detected, and so that the program cannot "destroy itself." For example, if one of the input relations for $k$ were negative, Program T may erroneously change one of its own instructions when storing into $\texttt{X}[k]$. Suggest ways to modify Program T so that it is suitable for general use.

<!-- [Vol. 1 | Book Page 271 | PDF Page 287] -->

**► 23.** $[27]$ When the topological sort algorithm cannot proceed because it has detected a loop in the input (see step T8), it is usually of no use to stop and say, "There was a loop." It is helpful to print out one of the loops, thereby showing part of the input that was in error. Extend Algorithm T so that it will do this additional printing of a loop when necessary. [*Hint:* The text gives a proof for the existence of a loop when $\texttt{N} > 0$ in step T8; that proof suggests an algorithm.]

**24.** $[24]$ Incorporate the extensions of Algorithm T made in exercise 23 into Program T.

**25.** $[47]$ Design as efficient an algorithm as possible for doing a topological sort of very large sets $S$ having considerably more nodes than the computer memory can contain. Assume that the input, output, and temporary working space are done with magnetic tape. [*Possible hint:* A conventional sort of the input allows us to assume that all relations for a given node appear together. But then what can be done? In particular, we must consider the worst case in which the given ordering is already a linear ordering that has been wildly permuted; exercise 24 in the introduction to Chapter 5 explains how to handle this case with $O(\log n)^2$ passes over the data.]

**26.** $[29]$ (*Subroutine allocation.*) Suppose that we have a tape containing the main subroutine library in relocatable form, for a 1960s-style computer installation. The loading routine wants to determine the amount of relocation for each subroutine used, so that it can make one pass through the tape to load the necessary routines. The problem is that some subroutines require others to be present in memory. Infrequently used subroutines (which appear toward the end of the tape) may call on frequently used subroutines (which appear toward the beginning of the tape), and we want to know all of the subroutines that are required, before passing through the tape.

One way to tackle this problem is to have a "tape directory" that fits in memory. The loading routine has access to two tables:

a) The tape directory. This table is composed of variable-length nodes having the form

$$\begin{array}{c@{\quad\text{or}\quad}c}
\begin{array}{|c|c|c|}
\hline
\texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
\hline
\texttt{B} & \texttt{SUB1} & \texttt{SUB2} \\
\hline
\multicolumn{3}{c}{\vdots} \\
\hline
\texttt{B} & \texttt{SUB}n & \texttt{0} \\
\hline
\end{array}
&
\begin{array}{|c|c|c|}
\hline
\texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
\hline
\texttt{B} & \texttt{SUB1} & \texttt{SUB2} \\
\hline
\multicolumn{3}{c}{\vdots} \\
\hline
\texttt{B} & \texttt{SUB}(n-1) & \texttt{SUB}n \\
\hline
\end{array}
\end{array}$$

where `SPACE` is the number of words of memory required by the subroutine; `LINK` is a link to the directory entry for the subroutine that appears on the tape following this subroutine; `SUB1`, `SUB2`, $\dots$, `SUB`$n$ ($n \ge 0$) are links to the directory entries for any other subroutines required by this one; $\texttt{B} = 0$ on all words except the last, $\texttt{B} = -1$ on the last word of a node. The address of the directory entry for the first subroutine on the library tape is specified by the link variable `FIRST`.

b) The list of subroutines directly referred to by the program to be loaded. This is stored in consecutive locations $\texttt{X}[1], \texttt{X}[2], \dots, \texttt{X}[\texttt{N}]$, where $\texttt{N} \ge 0$ is a variable known to the loading routine. Each entry in this list is a link to the directory entry for the subroutine desired.

The loading routine also knows `MLOC`, the amount of relocation to be used for the first subroutine loaded.

<!-- [Vol. 1 | Book Page 272 | PDF Page 288] -->

As a small example, consider the following configuration:

$$\begin{array}{c@{\qquad\qquad}c}
\text{Tape directory} & \text{List of subroutines needed} \\[4pt]
\begin{array}{rrrr}
& \texttt{B} & \texttt{SPACE} & \texttt{LINK} \\
1000\text{:} & 0 & 20 & 1005 \\
1001\text{:} & -1 & 1002 & 0 \\
1002\text{:} & -1 & 30 & 1010 \\
1003\text{:} & 0 & 200 & 1007 \\
1004\text{:} & -1 & 1000 & 1006 \\
1005\text{:} & -1 & 100 & 1003 \\
1006\text{:} & -1 & 60 & 1000 \\
1007\text{:} & 0 & 200 & 0 \\
1008\text{:} & 0 & 1005 & 1002 \\
1009\text{:} & -1 & 1006 & 0 \\
1010\text{:} & -1 & 20 & 1006
\end{array}
&
\begin{array}{c}
\texttt{X[1]} = 1003 \\
\texttt{X[2]} = 1010 \\[10pt]
\texttt{N} = 2 \\
\texttt{FIRST} = 1002 \\
\texttt{MLOC} = 2400
\end{array}
\end{array}$$

The tape directory in this case shows that the subroutines on tape are $1002$, $1010$, $1006$, $1000$, $1005$, $1003$, and $1007$ in that order. Subroutine $1007$ takes $200$ locations and implies the use of subroutines $1005$, $1002$, and $1006$; etc. The program to be loaded requires subroutines $1003$ and $1010$, which are to be placed into locations $\ge 2400$. These subroutines in turn imply that $1000$, $1006$, and $1002$ must also be loaded.

The subroutine allocator is to change the `X`-table so that each entry $\texttt{X}[1], \texttt{X}[2], \dots$ has the form

$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \texttt{0} & \texttt{BASE} & \texttt{SUB} \\
\hline
\end{array}$$

(except the last entry, which is explained below), where `SUB` is a subroutine to be loaded, and `BASE` is the amount of relocation. These entries are to be in the order in which the subroutines appear on tape. One possible answer for the example above would be

$$\begin{array}{lrr@{\qquad\qquad}lrr}
& \texttt{BASE} & \texttt{SUB} & & \texttt{BASE} & \texttt{SUB} \\[2pt]
\texttt{X[1]:} & 2400 & 1002 & \texttt{X[4]:} & 2510 & 1000 \\
\texttt{X[2]:} & 2430 & 1010 & \texttt{X[5]:} & 2530 & 1003 \\
\texttt{X[3]:} & 2450 & 1006 & \texttt{X[6]:} & 2730 & 0
\end{array}$$

The last entry contains the first unused memory address.

(Clearly, this is not the only way to treat a library of subroutines. The proper way to design a library is heavily dependent upon the computer used and the applications to be handled. Large modern computers require an entirely different approach to subroutine libraries. But this is a nice exercise anyway, because it involves interesting manipulations on both sequential and linked data.)

The problem in this exercise is to design an algorithm for the stated task. Your allocator may transform the tape directory in any way as it prepares its answer, since the tape directory can be read in anew by the subroutine allocator on its next assignment, and the tape directory is not needed by other parts of the loading routine.

**27.** $[25]$ Write a `MIX` program for the subroutine allocation algorithm of exercise 26.

**28.** $[40]$ The following construction shows how to "solve" a fairly general type of two-person game, including chess, nim, and many simpler games: Consider a finite set of nodes, each of which represents a possible position in the game. For each position there are zero or more moves that transform that position into some other position. We say that position $x$ is a predecessor of position $y$ (and $y$ is a successor of $x$) if there is a move from $x$ to $y$. Certain positions that have no successors are classified as *won* or

<!-- [Vol. 1 | Book Page 273 | PDF Page 289] -->

*lost* positions. The player to move in position $x$ is the opponent of the player to move in the successors of position $x$.

Given such a configuration of positions, we can compute the complete set of won positions (those in which the next player to move can force a victory) and the complete set of lost positions (those in which the player must lose against an expert opponent) by repeatedly doing the following operation until it yields no change: Mark a position "lost" if all its successors are marked "won"; mark a position "won" if at least one of its successors is marked "lost."

After this operation has been repeated as many times as possible, there may be some positions that have not been marked at all; a player in such a position can neither force a victory nor be compelled to lose.

This procedure for obtaining the complete set of won and lost positions can be adapted to an efficient algorithm for computers that closely resembles Algorithm T. We may keep with each position a count of the number of its successors that have not been marked "won," and a list of all its predecessors.

The problem in this exercise is to work out the details of the algorithm that has just been so vaguely described, and to apply it to some interesting games that do not involve too many possible positions [like the "military game": E. Lucas, *Récréations Mathématiques* **3** (Paris: 1893) 105–116; E. R. Berlekamp, J. H. Conway, and R. K. Guy, *Winning Ways* **2** (Academic Press, 1982), Chapter 21].

**► 29.** $[21]$ (a) Give an algorithm to "erase" an entire list like $(1)$, by putting all of its nodes on the `AVAIL` stack, given only the value of `FIRST`. The algorithm should operate as fast as possible. (b) Repeat part (a) for a list like $(12)$, given the values of `F` and `R`.

**30.** $[17]$ Suppose that queues are represented as in $(12)$, but with an empty queue represented by $\texttt{F} = \Lambda$ and `R` *undefined*. What insertion and deletion procedures should replace $(14)$ and $(17)$?
