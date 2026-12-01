<!-- [Vol. 1 | Book Page 435 | PDF Page 451] -->

## 2.5. DYNAMIC STORAGE ALLOCATION

WE HAVE SEEN how the use of links implies that data structures need not be sequentially located in memory; a number of tables may independently grow and shrink in a common pooled memory area. However, our discussions have always tacitly assumed that all nodes have the same size — that every node occupies a certain fixed number of memory cells.

For a great many applications, a suitable compromise can be found so that a uniform node size is indeed used for all structures (for example, see exercise 2). Instead of simply taking the maximum size that is needed and wasting space in smaller nodes, it is customary to pick a rather small node size and to employ what may be called the classical *linked-memory philosophy*: “If there isn't room for the information here, let's put it somewhere else and plant a link to it.”

For a great many other applications, however, a single node size is not reasonable; we often wish to have nodes of varying sizes sharing a common memory area. Putting this another way, we want algorithms for reserving and freeing variable-size blocks of memory from a larger storage area, where these blocks are to consist of consecutive memory locations. Such techniques are generally called *dynamic storage allocation* algorithms.

Sometimes, often in simulation programs, we want dynamic storage allocation for nodes of rather small sizes (say one to ten words); and at other times, often in operating systems, we are dealing primarily with rather large blocks of information. These two points of view lead to slightly different approaches to dynamic storage allocation, although the methods have much in common. For uniformity in terminology between these two approaches, we will generally use the terms *block* and *area* rather than “node” in this section, to denote a set of contiguous memory locations.

Several authors began about 1975 to call the pool of available memory a “heap.” But in the present series of books, we will use that word only in its more traditional sense related to priority queues (see Section 5.2.3).

**A. Reservation.** Figure 42 shows a typical *memory map* or “checkerboard,” a chart showing the current state of some memory pool. In this case the memory is shown partitioned into 53 blocks of storage that are “reserved,” or in use, mixed together with 21 “free” or “available” blocks that are not in use. After dynamic storage allocation has been in operation for a while, the computer memory will perhaps look something like this. Our first problem is to answer two questions:

a) How is this partitioning of available space to be represented inside the computer?
b) Given such a representation of the available spaces, what is a good algorithm for finding a block of $n$ consecutive free spaces and reserving them?

The answer to question (a) is, of course, to keep a *list* of the available space somewhere; this is almost always done best by using the available space *itself* to contain such a list. (An exception is the case when we are allocating storage for a disk file or other memory in which nonuniform access time makes it better to maintain a separate directory of available space.)

<!-- [Vol. 1 | Book Page 436 | PDF Page 452] -->

![Fig. 42. A memory map.](../../assets/vol1/fig_02_42_memory_map.png)

**Fig. 42.** A memory map.

Thus, we can *link together* the available segments: The first word of each free storage area can contain the size of that block and the address of the next free area. The free blocks can be linked together in increasing or decreasing order of size, or in order of memory address, or in essentially random order.

For example, consider Fig. 42, which illustrates a memory of 131,072 words, addressed from 0 to 131071. If we were to link together the available blocks in order of memory location, we would have one variable `AVAIL` pointing to the first free block (in this case `AVAIL` would equal 0), and the other blocks would be represented as follows:

$$
\begin{array}{rrrl}
\textit{location} & \texttt{SIZE} & \texttt{LINK} & \\[2pt]
0 & 101 & 632 & \\
632 & 42 & 1488 & \\
\vdots & \vdots & \vdots & \text{[17 similar entries]} \\
73654 & 1909 & 77519 & \\
77519 & 53553 & \Lambda & \text{[special marker for last link]}
\end{array}
$$

Thus locations 0 through 100 form the first available block; after the reserved areas 101–290 and 291–631 shown in Fig. 42, we have more free space in location 632–673; etc.

As for question (b), if we want $n$ consecutive words, clearly we must locate some block of $m \ge n$ available words and reduce its size to $m - n$. (Furthermore, when $m = n$, we must also delete this block from the list.) There may be several blocks with $n$ or more cells, and so the question becomes, *which* area should be chosen?

Two principal answers to this question suggest themselves: We can use the *best-fit method* or the *first-fit method*. In the former case, we decide to choose an area with $m$ cells, where $m$ is the smallest value present that is $n$ or more. This might require searching the entire list of available space before a decision can be made. The first-fit method, on the other hand, simply chooses the first area encountered that has $\ge n$ words.

Historically, the best-fit method was widely used for several years; this naturally appears to be a good policy since it saves the larger available areas

<!-- [Vol. 1 | Book Page 437 | PDF Page 453] -->

for a later time when they might be needed. But several objections to the best-fit technique can be raised: It is rather slow, since it involves a fairly long search; if best-fit is not substantially better than first-fit for other reasons, this extra searching time is not worthwhile. More importantly, the best-fit method tends to increase the number of very small blocks, and proliferation of small blocks is usually undesirable. There are certain situations in which the first-fit technique is demonstrably better than the best-fit method; for example, suppose we are given just two available areas of memory, of sizes 1300 and 1200, and suppose there are subsequent requests for blocks of sizes 1000, 1100, and 250:

$$
\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}c}
\textit{memory} & \textit{available areas,} & \textit{available areas,} \\
\textit{request} & \textit{first-fit} & \textit{best-fit} \\[4pt]
\text{---} & 1300,\ 1200 & 1300,\ 1200 \\
1000 & \phantom{1}300,\ 1200 & 1300,\ \phantom{1}200 \\
1100 & \phantom{1}300,\ \phantom{1}100 & \phantom{1}200,\ \phantom{1}200 \\
\phantom{1}250 & \phantom{13}50,\ \phantom{1}100 & \text{stuck}
\end{array}
\tag{1}
$$

(A contrary example appears in exercise 7.) The point is that neither method clearly dominates the other, hence the simple first-fit method can be recommended.

**Algorithm A** (*First-fit method*). Let `AVAIL` point to the first available block of storage, and suppose that each available block with address `P` has two fields: `SIZE(P)`, the number of words in the block; and `LINK(P)`, a pointer to the next available block. The last pointer is $\Lambda$. This algorithm searches for and reserves a block of `N` words, or reports failure.

- **A1.** [Initialize.] Set $\texttt{Q} \leftarrow \texttt{LOC(AVAIL)}$. (Throughout the algorithm we use two pointers, `Q` and `P`, which are generally related by the condition $\texttt{P} = \texttt{LINK(Q)}$. We assume that $\texttt{LINK(LOC(AVAIL))} = \texttt{AVAIL}$.)
- **A2.** [End of list?] Set $\texttt{P} \leftarrow \texttt{LINK(Q)}$. If $\texttt{P} = \Lambda$, the algorithm terminates unsuccessfully; there is no room for a block of `N` consecutive words.
- **A3.** [Is `SIZE` enough?] If $\texttt{SIZE(P)} \ge \texttt{N}$, go to A4; otherwise set $\texttt{Q} \leftarrow \texttt{P}$ and return to step A2.
- **A4.** [Reserve `N`.] Set $\texttt{K} \leftarrow \texttt{SIZE(P)} - \texttt{N}$. If $\texttt{K} = 0$, set $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P)}$ (thereby removing an empty area from the list); otherwise set $\texttt{SIZE(P)} \leftarrow \texttt{K}$. The algorithm terminates successfully, having reserved an area of length `N` beginning with location $\texttt{P} + \texttt{K}$. $\blacksquare$

This algorithm is certainly straightforward enough. However, a significant improvement in its running speed can be made with only a rather slight change in strategy. This improvement is quite important, and the reader will find it a pleasure to discover it without being told the secret (see exercise 6).

Algorithm A may be used whether storage allocation is desired for small `N` or large `N`. Let us assume temporarily, however, that we are primarily interested in *large* values of `N`. Then notice what happens when `SIZE(P)` is equal to $\texttt{N} + 1$ in that algorithm: We get to step A4 and reduce `SIZE(P)` to 1. In other words, an

<!-- [Vol. 1 | Book Page 438 | PDF Page 454] -->

available block of size 1 has just been created; this block is so small it is virtually useless, and it just clogs up the system. We would have been better off if we had reserved the whole block of $\texttt{N} + 1$ words, instead of saving the extra word; it is often better to expend a few words of memory to avoid handling unimportant details. Similar remarks apply to blocks of $\texttt{N} + \texttt{K}$ words when `K` is very small.

If we allow the possibility of reserving slightly more than `N` words it will be necessary to remember how many words have been reserved, so that later when this block becomes available again the entire set of $\texttt{N} + \texttt{K}$ words is freed. This added amount of bookkeeping means that we are tying up space in *every* block in order to make the system more efficient only in certain circumstances when a tight fit is found; so the strategy doesn't seem especially attractive. However, a special *control word* as the first word of each variable-size block often turns out to be desirable for other reasons, and so it is usually not unreasonable to expect the `SIZE` field to be present in the first word of all blocks, whether they are available or reserved.

In accordance with these conventions, we would modify step A4 above to read as follows:

- **A4$'$.** [Reserve $\ge \texttt{N}$.] Set $\texttt{K} \leftarrow \texttt{SIZE(P)} - \texttt{N}$. If $\texttt{K} < c$ (where $c$ is a small positive constant chosen to reflect an amount of storage we are willing to sacrifice in the interests of saving time), set $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P)}$ and $\texttt{L} \leftarrow \texttt{P}$. Otherwise set $\texttt{SIZE(P)} \leftarrow \texttt{K}$, $\texttt{L} \leftarrow \texttt{P} + \texttt{K}$, $\texttt{SIZE(L)} \leftarrow \texttt{N}$. The algorithm terminates successfully, having reserved an area of length `N` or more beginning with location `L`.

A value for the constant $c$ of about 8 or 10 is suggested, although very little theory or empirical evidence exists to compare this with other choices. When the best-fit method is being used, the test of $\texttt{K} < c$ is even *more* important than it is for the first-fit method, because tighter fits (smaller values of `K`) are much more likely to occur, and the number of available blocks should be kept as small as possible for that algorithm.

**B. Liberation.** Now let's consider the inverse problem: How should we return blocks to the available space list when they are no longer needed?

It is perhaps tempting to dismiss this problem by using garbage collection (see Section 2.3.5); we could follow a policy of simply doing nothing until space runs out, then searching for all the areas currently in use and fashioning a new `AVAIL` list.

The idea of garbage collection is not to be recommended, however, for all applications. In the first place, we need a fairly “disciplined” use of pointers if we are to be able to guarantee that all areas currently in use will be easy to locate, and this amount of discipline is often lacking in the applications considered here. Secondly, as we have seen before, garbage collection tends to be slow when the memory is nearly full.

There is another more important reason why garbage collection is not satisfactory, due to a phenomenon that did not confront us in our previous discussion of the technique: Suppose that there are two adjacent areas of memory, both

<!-- [Vol. 1 | Book Page 439 | PDF Page 455] -->

of which are available, but because of the garbage-collection philosophy one of them (shown shaded) is not in the `AVAIL` list.

![Memory diagram (2)](../../assets/vol1/fig_02_5_eq2.png)

$$
\tag{2}
$$

In this diagram, the heavily shaded areas at the extreme left and right are unavailable. We may now reserve a section of the area known to be available:

![Memory diagram (3)](../../assets/vol1/fig_02_5_eq3.png)

$$
\tag{3}
$$

If garbage collection occurs at this point, we have two separate free areas,

![Memory diagram (4)](../../assets/vol1/fig_02_5_eq4.png)

$$
\tag{4}
$$

Boundaries between available and reserved areas have a tendency to perpetuate themselves, and as time goes on the situation gets progressively worse. But if we had used a philosophy of returning blocks to the `AVAIL` list as soon as they become free, *and collapsing adjacent available areas together*, we would have collapsed (2) into

![Memory diagram (5)](../../assets/vol1/fig_02_5_eq5.png)

$$
\tag{5}
$$

and we would have obtained

![Memory diagram (6)](../../assets/vol1/fig_02_5_eq6.png)

$$
\tag{6}
$$

which is much better than (4). This phenomenon causes the garbage-collection technique to leave memory more broken up than it should be.

In order to remove this difficulty, we can use garbage collection together with the process of *compacting memory*, that is, moving all the reserved blocks into consecutive locations, so that all available blocks come together whenever garbage collection is done. The allocation algorithm now becomes completely trivial by contrast with Algorithm A, since there is only one available block at all times. Even though this technique takes time to recopy all the locations that are in use, and to change the value of the link fields therein, it can be applied with reasonable efficiency when there is a disciplined use of pointers, and when there is a spare link field in each block for use by the garbage collection algorithms. (See exercise 33.)

Since many applications do not meet the requirements for the feasibility of garbage collection, we shall now study methods for returning blocks of memory to the available space list. The only difficulty in these methods is the collapsing problem: Two adjacent free areas should be merged into one. In fact, when an area bounded by two available blocks becomes free, all three areas should be merged together into one. *In this way a good balance is obtained in memory even though storage areas are continually reserved and freed over a long period of time.* (For a proof of this fact, see the “fifty-percent rule” below.)

The problem is to determine whether the areas at either side of the returned block are currently available; and if they are, we want to update the `AVAIL` list properly. The latter operation is a little more difficult than it sounds.

<!-- [Vol. 1 | Book Page 440 | PDF Page 456] -->

The first solution to these problems is to maintain the `AVAIL` list in order of increasing memory locations.

**Algorithm B** (*Liberation with sorted list*). Under the assumptions of Algorithm A, with the additional assumption that the `AVAIL` list is sorted by memory location (that is, if `P` points to an available block and $\texttt{LINK(P)} \ne \Lambda$, then $\texttt{LINK(P)} > \texttt{P}$), this algorithm adds the block of `N` consecutive cells beginning at location `P0` to the `AVAIL` list. We naturally assume that none of these `N` cells is already available.

- **B1.** [Initialize.] Set $\texttt{Q} \leftarrow \texttt{LOC(AVAIL)}$. (See the remarks in step A1 above.)
- **B2.** [Advance `P`.] Set $\texttt{P} \leftarrow \texttt{LINK(Q)}$. If $\texttt{P} = \Lambda$, or if $\texttt{P} > \texttt{P0}$, go to B3; otherwise set $\texttt{Q} \leftarrow \texttt{P}$ and repeat step B2.
- **B3.** [Check upper bound.] If $\texttt{P0} + \texttt{N} = \texttt{P}$ and $\texttt{P} \ne \Lambda$, set $\texttt{N} \leftarrow \texttt{N} + \texttt{SIZE(P)}$ and set $\texttt{LINK(P0)} \leftarrow \texttt{LINK(P)}$. Otherwise set $\texttt{LINK(P0)} \leftarrow \texttt{P}$.
- **B4.** [Check lower bound.] If $\texttt{Q} + \texttt{SIZE(Q)} = \texttt{P0}$ (we assume that

$$
\texttt{SIZE(LOC(AVAIL))} = 0,
$$

  so this test always fails when $\texttt{Q} = \texttt{LOC(AVAIL)}$), set $\texttt{SIZE(Q)} \leftarrow \texttt{SIZE(Q)} + \texttt{N}$ and $\texttt{LINK(Q)} \leftarrow \texttt{LINK(P0)}$. Otherwise set $\texttt{LINK(Q)} \leftarrow \texttt{P0}$, $\texttt{SIZE(P0)} \leftarrow \texttt{N}$. $\blacksquare$

Steps B3 and B4 do the desired collapsing, based on the fact that the pointers $\texttt{Q} < \texttt{P0} < \texttt{P}$ are the beginning locations of three consecutive available areas.

If the `AVAIL` list is not maintained in order of locations, the reader can see that a “brute force” approach to the collapsing problem would require a complete search through the entire `AVAIL` list; Algorithm B reduces this to a search through about *half* of the `AVAIL` list (in step B2) on the average. Exercise 11 shows how Algorithm B can be modified so that, on the average, only about one-third of the `AVAIL` list must be searched. But obviously, when the `AVAIL` list is long, all of these methods are much slower than we want them to be. Isn't there some way to reserve and free storage areas so that we don't need to do extensive searching through the `AVAIL` list?

We will now consider a method that eliminates all searching when storage is returned and that can be modified, as in exercise 6, to avoid almost all of the searching when storage is reserved. The technique makes use of a `TAG` field at both ends of each block, and a `SIZE` field in the first word of each block; this overhead is negligible when reasonably large blocks are being used, although it is perhaps too much of a penalty to pay in situations when the blocks have a very small average size. Another method described in exercise 19 requires only one bit in the first word of each block, at the expense of a little more running time and a slightly more complicated program.

At any rate, let us now assume that we don't mind adding a little bit of control information, in order to save a good deal of time over Algorithm B when the `AVAIL` list is long. The method we will describe assumes that each block has

<!-- [Vol. 1 | Book Page 441 | PDF Page 457] -->

the following form:

![Boundary tag block format (7)](../../assets/vol1/fig_02_5_eq7_boundary_tags.png)

$$
\tag{7}
$$

The idea in the following algorithm is to maintain a doubly linked `AVAIL` list, so that entries may conveniently be deleted from random parts of the list. The `TAG` field at either end of a block can be used to control the collapsing process, since we can tell easily whether or not both adjacent blocks are available.

Double linking is achieved in a familiar way, by letting the `LINK` in the first word point to the next free block in the list, and letting the `LINK` in the second word point back to the previous block; thus, if `P` is the address of an available block, we always have

$$
\texttt{LINK(LINK(P)} + 1\texttt{)} = \texttt{P} = \texttt{LINK(LINK(P} + 1\texttt{))}. \tag{8}
$$

To ensure proper “boundary conditions,” the list head is set up as follows:

![List head setup (9)](../../assets/vol1/fig_02_5_eq9_list_head.png)

$$
\tag{9}
$$

A first-fit reservation algorithm for this technique may be designed very much like Algorithm A, so we shall not consider it here (see exercise 12). The principal new feature of this method is the way the block can be freed in essentially a fixed amount of time:

**Algorithm C** (*Liberation with boundary tags*). Assume that blocks of locations have the forms shown in (7), and assume that the `AVAIL` list is doubly linked, as described above. This algorithm puts the block of locations starting with address `P0` into the `AVAIL` list. If the pool of available storage runs from locations $m_0$ through $m_1$, inclusive, the algorithm assumes for convenience that

$$
\texttt{TAG(}m_0 - 1\texttt{)} = \texttt{TAG(}m_1 + 1\texttt{)} = \text{“}\texttt{+}\text{”}.
$$

- **C1.** [Check lower bound.] If $\texttt{TAG(P0} - 1\texttt{)} = \text{“}\texttt{+}\text{”}$, go to C3.
- **C2.** [Delete lower area.] Set $\texttt{P} \leftarrow \texttt{P0} - \texttt{SIZE(P0} - 1\texttt{)}$, and then set $\texttt{P1} \leftarrow \texttt{LINK(P)}$, $\texttt{P2} \leftarrow \texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P1} + 1\texttt{)} \leftarrow \texttt{P2}$, $\texttt{LINK(P2)} \leftarrow \texttt{P1}$, $\texttt{SIZE(P)} \leftarrow \texttt{SIZE(P)} + \texttt{SIZE(P0)}$, $\texttt{P0} \leftarrow \texttt{P}$.
- **C3.** [Check upper bound.] Set $\texttt{P} \leftarrow \texttt{P0} + \texttt{SIZE(P0)}$. If $\texttt{TAG(P)} = \text{“}\texttt{+}\text{”}$, go to C5.
- **C4.** [Delete upper area.] Set $\texttt{P1} \leftarrow \texttt{LINK(P)}$, $\texttt{P2} \leftarrow \texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P1} + 1\texttt{)} \leftarrow \texttt{P2}$, $\texttt{LINK(P2)} \leftarrow \texttt{P1}$, $\texttt{SIZE(P0)} \leftarrow \texttt{SIZE(P0)} + \texttt{SIZE(P)}$, $\texttt{P} \leftarrow \texttt{P} + \texttt{SIZE(P)}$.

<!-- [Vol. 1 | Book Page 442 | PDF Page 458] -->

- **C5.** [Add to `AVAIL` list.] Set $\texttt{SIZE(P} - 1\texttt{)} \leftarrow \texttt{SIZE(P0)}$, $\texttt{LINK(P0)} \leftarrow \texttt{AVAIL}$, $\texttt{LINK(P0} + 1\texttt{)} \leftarrow \texttt{LOC(AVAIL)}$, $\texttt{LINK(AVAIL} + 1\texttt{)} \leftarrow \texttt{P0}$, $\texttt{AVAIL} \leftarrow \texttt{P0}$, $\texttt{TAG(P0)} \leftarrow \texttt{TAG(P} - 1\texttt{)} \leftarrow \text{“}\texttt{-}\text{”}$. $\blacksquare$

The steps of Algorithm C are straightforward consequences of the storage layout (7); a slightly longer algorithm that is a little faster appears in exercise 15. In step C5, `AVAIL` is an abbreviation for `LINK(LOC(AVAIL))`, as shown in (9).

**C. The “buddy system.”** We will now study another approach to dynamic storage allocation, suitable for use with binary computers. This method uses one bit of overhead in each block, and it requires all blocks to be of length 1, 2, 4, 8, or 16, etc. If a block is not $2^k$ words long for some integer $k$, the next higher power of 2 is chosen and extra unused space is allocated accordingly.

The idea of this method is to keep separate lists of available blocks of each size $2^k$, $0 \le k \le m$. The entire pool of memory space under allocation consists of $2^m$ words, which can be assumed to have the addresses 0 through $2^m - 1$. Originally, the entire block of $2^m$ words is available. Later, when a block of $2^k$ words is desired, and if nothing of this size is available, a larger available block is *split* into two equal parts; ultimately, a block of the right size $2^k$ will appear. When one block splits into two (each of which is half as large as the original), these two blocks are called *buddies*. Later when both buddies are available again, they coalesce back into a single block; thus the process can be maintained indefinitely, unless we run out of space at some point.

The key fact underlying the practical usefulness of this method is that if we know the address of a block (the memory location of its first word), and if we also know the size of that block, we know the address of its buddy. For example, the buddy of the block of size 16 beginning in binary location 101110010110000 is a block starting in binary location 101110010100000. To see why this must be true, we first observe that as the algorithm proceeds, *the address of a block of size $2^k$ is a multiple of $2^k$*. In other words, the address in binary notation has at least $k$ zeros at the right. This observation is easily justified by induction: If it is true for all blocks of size $2^{k+1}$, it is certainly true when such a block is halved.

Therefore a block of size, say, 32 has an address of the form $xx\dots x00000$ (where the $x$'s represent either 0 or 1); if it is split, the newly formed buddy blocks have the addresses $xx\dots x00000$ and $xx\dots x10000$. In general, let $\text{buddy}_k(x) = \text{address}$ of the buddy of the block of size $2^k$ whose address is $x$; we find that

$$
\text{buddy}_k(x) = \begin{cases}
x + 2^k, & \text{if } x \bmod 2^{k+1} = 0; \\
x - 2^k, & \text{if } x \bmod 2^{k+1} = 2^k.
\end{cases}
\tag{10}
$$

This function is readily computed with the “exclusive or” instruction (sometimes called “selective complement” or “add without carry”) usually found on binary computers; see exercise 28.

The buddy system makes use of a one-bit `TAG` field in each block:

$$
\begin{aligned}
\texttt{TAG(P)} &= 0, & &\text{if the block with address }\texttt{P}\text{ is reserved;} \\
\texttt{TAG(P)} &= 1, & &\text{if the block with address }\texttt{P}\text{ is available.}
\end{aligned}
\tag{11}
$$

<!-- [Vol. 1 | Book Page 443 | PDF Page 459] -->

Besides this `TAG` field, which is present in all blocks, *available* blocks also have two link fields, `LINKF` and `LINKB`, which are the usual forward and backward links of a doubly linked list; and they also have a `KVAL` field to specify $k$ when their size is $2^k$. The algorithms below make use of the table locations `AVAIL[0]`, `AVAIL[1]`, $\dots$, `AVAIL[`$m$`]`, which serve respectively as the heads of the lists of available storage of sizes $1, 2, 4, \dots, 2^m$. These lists are doubly linked, so as usual the list heads contain two pointers (see Section 2.2.5):

$$
\begin{aligned}
\texttt{AVAILF[}k\texttt{]} &= \texttt{LINKF(LOC(AVAIL[}k\texttt{]))} = \text{link to rear of }\texttt{AVAIL[}k\texttt{]}\text{ list;} \\
\texttt{AVAILB[}k\texttt{]} &= \texttt{LINKB(LOC(AVAIL[}k\texttt{]))} = \text{link to front of }\texttt{AVAIL[}k\texttt{]}\text{ list.}
\end{aligned}
\tag{12}
$$

Initially, before any storage has been allocated, we have

$$
\begin{gathered}
\texttt{AVAILF[}m\texttt{]} = \texttt{AVAILB[}m\texttt{]} = 0, \\
\texttt{LINKF(0)} = \texttt{LINKB(0)} = \texttt{LOC(AVAIL[}m\texttt{])}, \\
\texttt{TAG(0)} = 1, \qquad \texttt{KVAL(0)} = m
\end{gathered}
\tag{13}
$$

(indicating a single available block of length $2^m$, beginning in location 0), and

$$
\texttt{AVAILF[}k\texttt{]} = \texttt{AVAILB[}k\texttt{]} = \texttt{LOC(AVAIL[}k\texttt{])}, \qquad \text{for } 0 \le k < m \tag{14}
$$

(indicating empty lists for available blocks of lengths $2^k$ for all $k < m$).

From this description of the buddy system, the reader may find it enjoyable to design the necessary algorithms for reserving and freeing storage areas before looking at the algorithms given below. Notice the comparative ease with which blocks can be halved in the reservation algorithm.

**Algorithm R** (*Buddy system reservation*). This algorithm finds and reserves a block of $2^k$ locations, or reports failure, using the organization of the buddy system as explained above.

- **R1.** [Find block.] Let $j$ be the smallest integer in the range $k \le j \le m$ for which $\texttt{AVAILF[}j\texttt{]} \ne \texttt{LOC(AVAIL[}j\texttt{])}$, that is, for which the list of available blocks of size $2^j$ is not empty. If no such $j$ exists, the algorithm terminates unsuccessfully, since there are no known available blocks of sufficient size to meet the request.
- **R2.** [Remove from list.] Set $\texttt{L} \leftarrow \texttt{AVAILF[}j\texttt{]}$, $\texttt{P} \leftarrow \texttt{LINKF(L)}$, $\texttt{AVAILF[}j\texttt{]} \leftarrow \texttt{P}$, $\texttt{LINKB(P)} \leftarrow \texttt{LOC(AVAIL[}j\texttt{])}$, and $\texttt{TAG(L)} \leftarrow 0$.
- **R3.** [Split required?] If $j = k$, the algorithm terminates (we have found and reserved an available block starting at address `L`).
- **R4.** [Split.] Decrease $j$ by 1. Then set $\texttt{P} \leftarrow \texttt{L} + 2^j$, $\texttt{TAG(P)} \leftarrow 1$, $\texttt{KVAL(P)} \leftarrow j$, $\texttt{LINKF(P)} \leftarrow \texttt{LINKB(P)} \leftarrow \texttt{LOC(AVAIL[}j\texttt{])}$, $\texttt{AVAILF[}j\texttt{]} \leftarrow \texttt{AVAILB[}j\texttt{]} \leftarrow \texttt{P}$. (This splits a large block and enters the unused half in the $\texttt{AVAIL[}j\texttt{]}$ list, which was empty.) Go back to step R3. $\blacksquare$

**Algorithm S** (*Buddy system liberation*). This algorithm returns a block of $2^k$ locations, starting in address `L`, to free storage, using the organization of the buddy system as explained above.

<!-- [Vol. 1 | Book Page 444 | PDF Page 460] -->

- **S1.** [Is buddy available?] Set $\texttt{P} \leftarrow \text{buddy}_k(\texttt{L})$. (See Eq. (10).) If $k = m$ or if $\texttt{TAG(P)} = 0$, or if $\texttt{TAG(P)} = 1$ and $\texttt{KVAL(P)} \ne k$, go to S3.
- **S2.** [Combine with buddy.] Set

$$
\texttt{LINKF(LINKB(P))} \leftarrow \texttt{LINKF(P)}, \qquad \texttt{LINKB(LINKF(P))} \leftarrow \texttt{LINKB(P)}.
$$

  (This removes block `P` from the $\texttt{AVAIL[}k\texttt{]}$ list.) Then set $k \leftarrow k + 1$, and if $\texttt{P} < \texttt{L}$ set $\texttt{L} \leftarrow \texttt{P}$. Return to S1.
- **S3.** [Put on list.] Set $\texttt{TAG(L)} \leftarrow 1$, $\texttt{P} \leftarrow \texttt{AVAILF[}k\texttt{]}$, $\texttt{LINKF(L)} \leftarrow \texttt{P}$, $\texttt{LINKB(P)} \leftarrow \texttt{L}$, $\texttt{KVAL(L)} \leftarrow k$, $\texttt{LINKB(L)} \leftarrow \texttt{LOC(AVAIL[}k\texttt{])}$, $\texttt{AVAILF[}k\texttt{]} \leftarrow \texttt{L}$. (This puts block `L` on the $\texttt{AVAIL[}k\texttt{]}$ list.) $\blacksquare$

**D. Comparison of the methods.** The mathematical analysis of these dynamic storage-allocation algorithms has proved to be quite difficult, but there is one interesting phenomenon that is fairly easy to analyze, namely the “fifty-percent rule”:

> *If Algorithms A and B are used continually in such a way that the system tends to an equilibrium condition, where there are $N$ reserved blocks in the system, on the average, each equally likely to be the next one deleted, and where the quantity $\texttt{K}$ in Algorithm A takes on nonzero values (or, more generally, values $\ge c$ as in step A4$'$) with probability $p$, then the average number of available blocks tends to approximately $\frac{1}{2}pN$.*

This rule tells us approximately how long the `AVAIL` list will be. When the quantity $p$ is near 1 — this will happen if $c$ is very small and if the block sizes are infrequently equal to each other — we have about half as many available blocks as unavailable ones; hence the name “fifty-percent rule.”

It is not hard to derive this rule. Consider the following memory map:

![Fifty-percent rule memory map](../../assets/vol1/fig_02_5_fifty_percent_map.png)

This shows the reserved blocks divided into three categories:
- $A$: when freed, the number of available blocks will decrease by one;
- $B$: when freed, the number of available blocks will not change;
- $C$: when freed, the number of available blocks will increase by one.

Now let $N$ be the number of reserved blocks, and let $M$ be the number of available ones; let $A$, $B$, and $C$ be the number of blocks of the types identified above. We have

$$
\begin{aligned}
N &= A + B + C \\
M &= \frac{1}{2}(2A + B + \epsilon)
\end{aligned}
\tag{15}
$$

where $\epsilon = 0$, 1, or 2 depending on conditions at the lower and upper boundaries.

Let us assume that $N$ is essentially constant, but that $A$, $B$, $C$, and $\epsilon$ are random quantities that reach a stationary distribution after a block is freed and a (slightly different) stationary distribution after a block is allocated. The average change in $M$ when a block is freed is the average value of $(C - A)/N$; the average change in $M$ when a block is allocated is $1 - p$. So the equilibrium assumption

<!-- [Vol. 1 | Book Page 445 | PDF Page 461] -->

tells us that the average value of $C - A - N + pN$ is zero. But then the average value of $2M$ is $pN$ plus the average value of $\epsilon$, since $2M = N + A - C + \epsilon$ by (15). The fifty-percent rule follows.

Our assumption that each deletion applies to a random reserved block will be valid if the lifetime of a block is an exponentially distributed random variable. On the other hand, if all blocks have roughly the same lifetime, this assumption is false; John E. Shore has pointed out that type A blocks tend to be “older” than type C blocks when allocations and liberations tend to have a somewhat first-in-first-out character, since a sequence of adjacent reserved blocks tends to be in order from youngest to oldest and since the most recently allocated block is almost never type A. This tends to produce a smaller number of available blocks, giving even better performance than the fifty-percent rule would predict. [See *CACM* **20** (1977), 812–820.]

For more detailed information about the fifty-percent rule, see D. J. M. Davies, *BIT* **20** (1980), 279–288; C. M. Reeves, *Comp. J.* **26** (1983), 25–35; G. Ch. Pflug, *Comp. J.* **27** (1984), 328–333.

Besides this interesting rule, our knowledge of the performance of dynamic storage allocation algorithms is based almost entirely on Monte Carlo experiments. Readers will find it instructive to conduct their own simulation experiments when they are choosing between storage allocation algorithms for a particular machine and a particular application or class of applications. The author carried out several such experiments just before writing this section (and, indeed, the fifty-percent rule was noticed during those experiments before a proof for it was found); let us briefly examine the methods and results of those experiments here.

The basic simulation program ran as follows, with `TIME` initially zero and with the memory area initially all available:

- **P1.** Advance `TIME` by 1.
- **P2.** Free all blocks in the system that are scheduled to be freed at the current value of `TIME`.
- **P3.** Calculate two quantities $S$ (a random size) and $T$ (a random lifetime), based on some probability distributions, using the methods of Chapter 3.
- **P4.** Reserve a new block of length $S$, which is due to be freed at $(\texttt{TIME} + T)$. Return to P1. $\blacksquare$

Whenever `TIME` was a multiple of 200, detailed statistics about the performance of the reservation and liberation algorithms were printed. The same sequence of values of $S$ and $T$ was used for each pair of algorithms tested. After `TIME` advanced past 2000, the system usually had reached a more or less steady state that gave every indication of being maintained indefinitely thereafter. However, depending on the total amount of storage available and on the distributions of $S$ and $T$ in step P3, the allocation algorithms would occasionally fail to find enough space and the simulation experiment was then terminated.

<!-- [Vol. 1 | Book Page 446 | PDF Page 462] -->

Let $C$ be the total number of memory locations available, and let $\bar{S}$ and $\bar{T}$ denote the average values of $S$ and $T$ in step P3. It is easy to see that the expected number of unavailable words of memory at any given time is $\bar{S}\bar{T}$, once `TIME` is sufficiently large. When $\bar{S}\bar{T}$ was greater than about $\frac{2}{3}C$ in the experiments, memory overflow usually occurred, often before $C$ words of memory were actually needed. The memory was able to become over 90 percent filled when the block size was small compared to $C$, but when the block sizes were allowed to exceed $\frac{1}{3}C$ (as well as taking on much smaller values) the program tended to regard the memory as “full” when fewer than $\frac{1}{2}C$ locations were actually in use. Empirical evidence suggests strongly that *block sizes larger than $\frac{1}{10}C$ should not be used with dynamic storage allocation* if effective operation is expected.

The reason for this behavior can be understood in terms of the fifty-percent rule: If the system reaches an equilibrium condition in which the size $f$ of an average free block is less than the size $r$ of an average block in use, we can expect to get an unfillable request unless a large free block is available for emergencies. Hence $f \ge r$ in a saturated system that doesn't overflow, and we have $C = fM + rN \ge rM + rN \approx (\frac{1}{2}p + 1)rN$. The total memory in use is therefore $rN \le C/(\frac{1}{2}p + 1)$; when $p \approx 1$ we are unable to use more than about $\frac{2}{3}$ of the memory cells.

The experiments were conducted with three size distributions for $S$:
- $(S1)$ an integer chosen uniformly between 100 and 2000;
- $(S2)$ sizes $(1, 2, 4, 8, 16, 32)$ chosen with respective probabilities $(\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}, \frac{1}{32}, \frac{1}{32})$;
- $(S3)$ sizes $(10, 12, 14, 16, 18, 20, 30, 40, 50, 60, 70, 80, 90, 100, 150, 200, 250, 500, 1000, 2000, 3000, 4000)$ selected with equal probability.

The time distribution $T$ was usually a random integer chosen uniformly between 1 and $t$, for fixed $t = 10$, 100, or 1000.

Experiments were also made in which $T$ was chosen uniformly between 1 and $\min(\lfloor \frac{5}{4}U \rfloor, 12500)$ in step P3, where $U$ is the number of time units remaining until the next scheduled freeing of some currently reserved block in the system. This time distribution was meant to simulate an “almost-last-in-first-out” behavior: For if $T$ were always chosen $\le U$, the storage allocation system would degenerate into simply a stack operation requiring no complex algorithms. (See exercise 1.) The stated distribution causes $T$ to be chosen greater than $U$ about 20 percent of the time, so we have almost, but not quite, a stack operation. When this distribution was used, algorithms such as A, B, and C behaved much better than usual; there were rarely, if ever, more than two items in the entire `AVAIL` list, while there were about 14 reserved blocks. On the other hand, the buddy system algorithms, R and S, were slower when this distribution was used, because they tend to split and coalesce blocks more frequently in a stack-like operation. The theoretical properties of this time distribution appear to be quite difficult to deduce (see exercise 32).

Figure 42, which appeared near the beginning of this section, was the configuration of memory at $\texttt{TIME} = 5000$, with size distribution $(S1)$ and with the

<!-- [Vol. 1 | Book Page 447 | PDF Page 463] -->

![Fig. 43. Memory map obtained with the best-fit method.](../../assets/vol1/fig_02_43_memory_map_best_fit.png)

**Fig. 43.** Memory map obtained with the best-fit method. (Compare this with Fig. 42, which shows the first-fit method, and Fig. 44, which shows the buddy system, for the same sequence of storage requests.)

time distribution chosen randomly between 1 and 100, using the first-fit method just as in Algorithms A and B above. For this experiment, the probability $p$ that enters into the “fifty-percent rule” was essentially 1, so we would expect about half as many available blocks as reserved blocks. Actually Fig. 42 shows 21 available and 53 reserved. This does not disprove the fifty-percent rule: For example, at $\texttt{TIME} = 4600$ there were 25 available and 49 reserved. The configuration in Fig. 42 merely shows how the fifty-percent rule is subject to statistical variations. The number of available blocks generally ranged between 20 and 30, while the number of reserved blocks was generally between 45 and 55.

Figure 43 shows the configuration of memory obtained with *the same data as Fig. 42* but with the best-fit method used instead of the first-fit method. The constant $c$ in step A4$'$ was set to 16, to eliminate small blocks, and as a result the probability $p$ dropped to about 0.7 and there were fewer available areas.

When the time distribution was changed to vary from 1 to 1000 instead of 1 to 100, situations precisely analogous to those shown in Figs. 42 and 43 were obtained, with all appropriate quantities approximately multiplied by 10. For example, there were 515 reserved blocks; and 240 free blocks in the equivalent of Fig. 42, 176 free blocks in the equivalent of Fig. 43.

In all experiments comparing the best-fit and first-fit methods, the latter always appeared to be superior. When memory size was exhausted, the first-fit method actually stayed in action longer than the best-fit method before memory overflow occurred, in most instances.

The buddy system was also applied to the same data that led to Figs. 42 and 43, and Fig. 44 was the result. Here, all sizes in the range 257 to 512 were treated as 512, those between 513 and 1024 were raised to 1024, etc. On the average this means that about four thirds as much memory was requested (see exercise 21); the buddy system, of course, works better on size distributions like that of $(S2)$ above, instead of $(S1)$. Notice that there are available blocks of sizes $2^9$, $2^{10}$, $2^{11}$, $2^{12}$, $2^{13}$, and $2^{14}$ in Fig. 44.

Simulation of the buddy system showed that it performs much better than might be expected. It is clear that the buddy system will sometimes allow two adjacent areas of the same size to be available without merging them into one

<!-- [Vol. 1 | Book Page 448 | PDF Page 464] -->

![Fig. 44. Memory map obtained with the buddy system.](../../assets/vol1/fig_02_44_memory_map_buddy.png)

**Fig. 44.** Memory map obtained with the buddy system. (The tree structure indicates the division of certain large blocks into buddies of half the size. Squares indicate available blocks.)

(if they are not buddies); but this situation is not present in Fig. 44 and, in fact, it is rare in practice. In cases where memory overflow occurred, memory was 95 percent reserved, and this reflects a surprisingly good allocation balance. Furthermore, it was very seldom necessary to split blocks in Algorithm R, or to merge them in Algorithm S; the tree remained much like Fig. 44, with available blocks on the most commonly used levels. Some mathematical results that give insight into this behavior, at the lowest level of the tree, have been obtained by P. W. Purdom, Jr., and S. M. Stigler, *JACM* **17** (1970), 683–697.

Another surprise was the excellent behavior of Algorithm A after the modification described in exercise 6; only 2.8 inspections of available block sizes were necessary on the average (using size distribution $(S1)$ and times chosen uniformly between 1 and 1000), and more than half of the time only the minimum value, one iteration, was necessary. This was true in spite of the fact that about 250 available blocks were present. The same experiment with Algorithm A unmodified showed that about 125 iterations were necessary on the average (so about half of the `AVAIL` list was being examined each time); 200 or more iterations were found to be necessary about 20 percent of the time.

This behavior of Algorithm A unmodified can, in fact, be predicted as a consequence of the fifty-percent rule. At equilibrium, the portion of memory containing the last half of the reserved blocks will also contain the last half of the free blocks; that portion will be involved half of the time when a block is freed, and so it must be involved in half of the allocations in order to maintain equilibrium. The same argument holds when one-half is replaced by any other fraction. (These observations are due to J. M. Robson.)

<!-- [Vol. 1 | Book Page 449 | PDF Page 465] -->

The exercises below include `MIX` programs for the two principal methods that are recommended as a consequence of the remarks above: (i) the boundary tag system, as modified in exercises 12 and 16; and (ii) the buddy system. Here are the approximate results:

| | Time for reservation | Time for liberation |
| :--- | :--- | :--- |
| Boundary tag system: | $33 + 7A$ | $18, 29, 31, \text{ or } 34$ |
| Buddy system: | $19 + 25R$ | $27 + 26S$ |

Here $A \ge 1$ is the number of iterations necessary when searching for an available block that is large enough; $R \ge 0$ is the number of times a block is split in two (the initial difference of $j - k$ in Algorithm R); and $S \ge 0$ is the number of times buddy blocks are reunited during Algorithm S. The simulation experiments indicate that under the stated assumptions with size distribution $(S1)$ and time chosen between 1 and 1000, we may take $A = 2.8$, $R = S = 0.04$ on the average. (The average values $A = 1.3$, $R = S = 0.9$ were observed when the “almost-last-in-first-out” time distribution was substituted as explained above.) This shows that both methods are quite fast, with the buddy system slightly faster in `MIX`'s case. Remember that the buddy system requires about 44 percent more space when block sizes are not constrained to be powers of 2.

A corresponding time estimate for the garbage collection and compacting algorithm of exercise 33 is about 104 units of time to locate a free node, assuming that garbage collection occurs when the memory is approximately half full, and assuming that the nodes have an average length of 5 words with 2 links per node. The pros and cons of garbage collection are discussed in Section 2.3.5. When the memory is not heavily loaded and when the appropriate restrictions are met, garbage collection and compacting is very efficient; for example, on the `MIX` computer, the garbage collection method is faster than the other two, if the accessible items never occupy more than about one-third of the total memory space, and if the nodes are relatively small.

If the assumptions underlying garbage collection are met, the best strategy may be to divide the pool of memory into two halves and to do all allocation sequentially within one half. Instead of freeing blocks as they become available, we simply wait until the current active half of memory is full; then we can copy all active data to the other half, simultaneously removing all holes between blocks, with a method like that of exercise 33. The size of each half pool might also be adjusted as we switch from one half to the other.

The simulation techniques mentioned above were applied also to some other storage allocation algorithms. The other methods were so poor by comparison with the algorithms of this section that they will be given only brief mention here:

a) Separate `AVAIL` lists were kept for each size. A single free block was occasionally split into two smaller blocks when necessary, but no attempt was made to put such blocks together again. The memory map became fragmented into finer and finer parts until it was in terrible shape; a simple scheme like this is almost equivalent to doing separate allocation in disjoint areas, one area for each block size.

<!-- [Vol. 1 | Book Page 450 | PDF Page 466] -->

b) An attempt was made to do two-level allocation: The memory was divided into 32 large sectors. A brute-force allocation method was used to reserve large blocks of 1, 2, or 3 (rarely more) adjacent sectors; each large block such as this was subdivided to meet storage requests until no more room was left within the current large block, and then another large block was reserved for use in subsequent allocations. Each large block was returned to free storage only when *all* space within it became available. This method almost always ran out of storage space very quickly.

Although this particular method of two-level allocation was a failure for the data considered in the author's simulation experiments, there are other circumstances (which occur not infrequently in practice) when a multiple-level allocation strategy can be beneficial. For example, if a rather large program operates in several stages, we might know that certain types of nodes are needed only within a certain subroutine. Some programs might also find it desirable to use quite different allocation strategies for different classes of nodes. The idea of allocating storage by zones, with possibly different strategies employed in each zone and with the ability to free an entire zone at once, is discussed by Douglas T. Ross in *CACM* **10** (1967), 481–492.

For further empirical results about dynamic storage allocation, see the articles by B. Randell, *CACM* **12** (1969), 365–369, 372; P. W. Purdom, S. M. Stigler, and T. O. Cheam, *BIT* **11** (1971), 187–195; B. H. Margolin, R. P. Parmelee, and M. Schatzoff, *IBM Systems J.* **10** (1971), 283–304; J. A. Campbell, *Comp. J.* **14** (1971), 7–9; John E. Shore, *CACM* **18** (1975), 433–440; Norman R. Nielsen, *CACM* **20** (1977), 864–873.

**\*E. Distributed fit.** If the distribution of block sizes is known in advance, and if each block present is equally likely to be the next one freed regardless of when it was allocated, we can use a technique that has substantially better memory utilization than the general-purpose techniques described so far, by following the suggestions of E. G. Coffman, Jr., and F. T. Leighton [*J. Computer and System Sci.* **38**, (1989), 2–35]. Their “distributed fit” method works by partitioning memory into roughly $N + \sqrt{N} \lg N$ slots, where $N$ is the desired maximum number of blocks to be handled in steady state. Each slot has a fixed size, although different slots may have different sizes; the main point is that any given slot has fixed boundaries, and it will either be empty or contain a single allocated block.

The first $N$ slots in Coffman and Leighton's scheme are laid out according to the assumed distribution of sizes, while the last $\sqrt{N} \lg N$ slots all have the maximum size. For example, if we assume that the block sizes will be uniformly distributed between 1 and 256, and if we expect to handle $N = 2^{14}$ such blocks, we would divide the memory into $N/256 = 2^6$ slots of each size 1, 2, $\dots$, 256, followed by an “overflow area” that contains $\sqrt{N} \lg N = 2^7 \cdot 14 = 1792$ blocks of size 256. When the system is operating at full capacity, we expect it to handle $N$ blocks of average size $\frac{257}{2}$, occupying $\frac{257}{2}N = 2^{21} + 2^{13} = 2{,}105{,}344$ locations; this is the amount of space we have allocated to the first $N$ slots. We have also

<!-- [Vol. 1 | Book Page 451 | PDF Page 467] -->

set aside an additional $1792 \cdot 256 = 458{,}752$ locations to handle the effects of random variations; this additional overhead amounts to $O(N^{-1/2} \log N)$ of the total space, rather than a constant multiple of $N$ as in the buddy system, so it becomes a negligible fraction when $N \to \infty$. In our example, however, it still amounts to about 18% of the total allocation.

The slots should be arranged in order so that the smaller slots precede the larger ones. Given this arrangement, we can allocate blocks by using either the first-fit or the best-fit technique. (Both methods are equivalent in this case, because the slot sizes are ordered.) The effect, under our assumptions, is to start searching at an essentially random place among the first $N$ slots whenever a new allocation request comes in, and to continue until we find an empty slot.

If the starting slot for each search is truly random between 1 and $N$, we will not have to invade the overflow area very often. Indeed, if we insert exactly $N$ items starting at random slots, overflow will occur only $O(\sqrt{N})$ times, on the average. The reason is that we can compare this algorithm to hashing with linear probing (Algorithm 6.4L), which has the same behavior except that the search for an empty cell wraps around from $N$ to 1 instead of going into an overflow area. The analysis of Algorithm 6.4L in Theorem 6.4K shows that, when $N$ items have been inserted, the average displacement of each item from its hash address is $\frac{1}{2}(Q(N) - 1) \sim \sqrt{\pi N/8}$; by circular symmetry this average is easily seen to be the same as the average number of times a search goes from slot $k$ to slot $k + 1$, for each $k$. Overflows in the distributed-fit method correspond to searches that go from slot $N$ to slot 1, except that our situation is even better because we avoid some congestion by not wrapping around. Therefore fewer than $\sqrt{\pi N/8}$ overflows will occur, on the average. This analysis does not take account of deletions, which preserve the assumptions of Algorithm 6.4L only if we move blocks back when deleting another block that intervened between their starting slots and their allocated slots (see Algorithm 6.4R); again, however, moving them back would only increase the chance of overflow. Our analysis also fails to account for the effect of having more than $N$ blocks present at once; this can happen if we assume only that the arrival time between blocks is about one $N$th of the residence time. For the case of more than $N$ blocks we need to extend the analysis of Algorithm 6.4L, but Coffman and Leighton proved that the overflow area will almost never need more than $\sqrt{N} \lg N$ slots; the probability of running off the end is less than $O(N^{-M})$ for all $M$.

In our example, the starting slot for the search during an allocation is not uniform among slots 1, 2, $\dots$, $N$; it is, instead, uniform among slots 1, 65, 129, $\dots$, $N - 63$, because there are $N/256 = 64$ slots of each size. But this deviation from the random model considered in the previous paragraph makes overflow even less likely than predicted. All bets are off, of course, if the assumptions about block size distribution and occupancy time are violated.

**F. Overflow.** What do we do when no more room is available? Suppose there is a request for, say, $n$ consecutive words, when all available blocks are too small. The first time this happens, there usually are more than $n$ available locations

<!-- [Vol. 1 | Book Page 452 | PDF Page 468] -->

present, but they are not consecutive; compacting memory (that is, moving some of the locations that are in use, so that all available locations are brought together) would mean that we could continue processing. But compacting is slow, and it requires a disciplined use of pointers; moreover, the vast majority of cases in which the first-fit method runs out of room will soon thereafter run completely out of space anyway, no matter how much compacting and re-compacting is done. Therefore it is generally not worthwhile to write a compacting program, except under special circumstances in connection with garbage collection, as in exercise 33. If overflow is expected to occur, some method for removing items from memory and storing them on an external memory device can be used, with provision for bringing the information back again when it is needed. This implies that all programs referring to the dynamic memory area must be severely restricted with regard to the allowable references they make to other blocks, and special computer hardware (for example, interrupt on absence of data, or automatic “paging”) is generally required for efficient operation under these conditions.

Some decision procedure is necessary to decide which blocks are the most likely candidates for removal. One idea is to maintain a doubly linked list of the reserved blocks, in which a block is moved up to the front of the list each time it is accessed; then the blocks are effectively sorted in order of their last access, and the block at the rear of the list is the one to remove first. A similar effect can be achieved more simply by putting the reserved blocks into a circular list and including a “recently used” bit in each block; the latter is set to 1 whenever the block is accessed. When it is time to remove a block, a pointer moves along the circular list, resetting all “recently used” bits to 0 until finding a block that has not been used since the last time the pointer reached this part of the circle.

J. M. Robson has shown [*JACM* **18** (1971), 416–423] that dynamic storage allocation strategies that never relocate reserved blocks cannot possibly be guaranteed to use memory efficiently; there will always be pathological circumstances in which the method breaks down. For example, even when blocks are restricted to be of sizes 1 and 2, overflow might occur with the memory only about $\frac{2}{3}$ full, no matter what allocation algorithm is used! Robson's interesting results are surveyed in exercises 36–40, and in exercises 42–43 where he has shown that the best-fit method has a very bad worst case by comparison with first-fit.

**G. For further reading.** A comprehensive survey and critical review of dynamic storage allocation techniques, based on many more years of experience than were available to the author when the material above was written, has been compiled by Paul R. Wilson, Mark S. Johnstone, Michael Neely, and David Boles, *Lecture Notes in Computer Science* **986** (1995), 1–116.

### EXERCISES

**1.** $[20]$ What simplifications can be made to the reservation and liberation algorithms of this section, if storage requests always appear in a “last-in-first-out” manner, that is, if no reserved block is freed until after all blocks that were reserved subsequently have already been freed?

<!-- [Vol. 1 | Book Page 453 | PDF Page 469] -->

**2.** $[HM23]$ (E. Wolman.) Suppose that we want to choose a fixed node size for variable-length items, and suppose also that when each node has length $k$ and when an item has length $l$, it takes $\lceil l/(k - b) \rceil$ nodes to store this item. (Here $b$ is a constant, signifying that $b$ words of each node contain control information, such as a link to the next node.) If the average length $l$ of an item is $L$, what choice of $k$ minimizes the average amount of storage space required? (Assume that the average value of $(l/(k - b)) \bmod 1$ is equal to $1/2$, for any fixed $k$, as $l$ varies.)

**3.** $[40]$ By computer simulation, compare the best-fit, first-fit, and *worst-fit* methods of storage allocation; in the latter method, the largest available block is always chosen. Is there any significant difference in the memory usage?

**4.** $[22]$ Write a `MIX` program for Algorithm A, paying special attention to making the inner loop fast. Assume that the `SIZE` field is `(4:5)`, the `LINK` field is `(0:2)`, and $\Lambda < 0$.

► **5.** $[18]$ Suppose it is known that `N` is always 100 or more in Algorithm A. Would it be a good idea to set $c = 100$ in the modified step A4$'$?

► **6.** $[23]$ (*Next fit.*) After Algorithm A has been used repeatedly, there will be a strong tendency for blocks of small `SIZE` to remain at the front of the `AVAIL` list, so that it will often be necessary to search quite far into the list before finding a block of length `N` or more. For example, notice how the size of the blocks essentially increases in Fig. 42, for both reserved and free blocks, from the beginning of memory to the end. (The `AVAIL` list used while Fig. 42 was being prepared was kept sorted by order of location, as required by Algorithm B.) Can you suggest a way to modify Algorithm A so that (a) short blocks won't tend to accumulate in a particular area, and (b) the `AVAIL` list may still be kept in order of increasing memory locations, for purposes of algorithms like Algorithm B?

**7.** $[10]$ The example (1) shows that first-fit can sometimes be definitely superior to best-fit. Give a similar example that shows a case where best-fit is superior to first-fit.

**8.** $[21]$ Show how to modify Algorithm A in a simple way to obtain an algorithm for the best-fit method, instead of first-fit.

► **9.** $[26]$ In what ways could a reservation algorithm be designed to use the best-fit method, without searching through the whole `AVAIL` list? (Try to think of ways that cut down the necessary search as much as possible.)

**10.** $[22]$ Show how to modify Algorithm B so that the block of `N` consecutive cells beginning at location `P0` is made available, without assuming that each of these `N` cells is currently unavailable; assume, in fact, that the area being freed may actually overlap several blocks that are already free.

**11.** $[M25]$ Show that the improvement to Algorithm A suggested in the answer to exercise 6 can also be used to lead to a slight improvement in Algorithm B, which cuts the average length of search from half the length of the `AVAIL` list to one-third this length. (Assume that the block being freed will be inserted into a random place within the sorted `AVAIL` list.)

► **12.** $[20]$ Modify Algorithm A so that it follows the boundary-tag conventions of (7)–(9), uses the modified step A4$'$ described in the text, and also incorporates the improvement of exercise 6.

**13.** $[21]$ Write a `MIX` program for the algorithm of exercise 12.

<!-- [Vol. 1 | Book Page 454 | PDF Page 470] -->

**14.** $[21]$ What difference would it make to Algorithm C and the algorithm of exercise 12, (a) if the `SIZE` field were not present in the last word of a free block? or (b) if the `SIZE` field were not present in the first word of a reserved block?

► **15.** $[24]$ Show how to speed up Algorithm C at the expense of a slightly longer program, by not changing any more links than absolutely necessary in each of four cases depending on whether $\texttt{TAG(P0} - 1\texttt{)}$, $\texttt{TAG(P0} + \texttt{SIZE(P0))}$ are plus or minus.

**16.** $[24]$ Write a `MIX` program for Algorithm C, incorporating the ideas of exercise 15.

**17.** $[10]$ What should the contents of `LOC(AVAIL)` and $\texttt{LOC(AVAIL)} + 1$ be in (9) when there are no available blocks present?

► **18.** $[20]$ Figs. 42 and 43 were obtained using the same data, and essentially the same algorithms (Algorithms A and B), except that Fig. 43 was prepared by modifying Algorithm A to choose best-fit instead of first-fit. Why did this cause Fig. 42 to have a large available area in the *higher* locations of memory, while in Fig. 43 there is a large available area in the *lower* locations?

► **19.** $[24]$ Suppose that blocks of memory have the form of (7), but without the `TAG` or `SIZE` fields required in the last word of the block. Suppose further that the following simple algorithm is being used to make a reserved block free again: $\texttt{Q} \leftarrow \texttt{AVAIL}$, $\texttt{LINK(P0)} \leftarrow \texttt{Q}$, $\texttt{LINK(P0} + 1\texttt{)} \leftarrow \texttt{LOC(AVAIL)}$, $\texttt{LINK(Q} + 1\texttt{)} \leftarrow \texttt{P0}$, $\texttt{AVAIL} \leftarrow \texttt{P0}$, $\texttt{TAG(P0)} \leftarrow \text{“}\texttt{-}\text{”}$. (This algorithm does nothing about collapsing adjacent areas together.)

Design a reservation algorithm, similar to Algorithm A, that does the necessary collapsing of adjacent free blocks while searching the `AVAIL` list, and at the same time avoids any unnecessary fragmentation of memory as in (2), (3), and (4).

**20.** $[00]$ Why is it desirable to have the $\texttt{AVAIL[}k\texttt{]}$ lists in the buddy system doubly linked instead of simply having straight linear lists?

**21.** $[HM25]$ Examine the ratio $a_n/b_n$, where $a_n$ is the sum of the first $n$ terms of $1 + 2 + 4 + 4 + 8 + 8 + 8 + 8 + 16 + 16 + \dots$, and $b_n$ is the sum of the first $n$ terms of $1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10 + \dots$, as $n$ goes to infinity.

► **22.** $[21]$ The text repeatedly states that the buddy system allows only blocks of size $2^k$ to be used, and exercise 21 shows this can lead to a substantial increase in the storage required. But if an 11-word block is needed in connection with the buddy system, why couldn't we find a 16-word block and divide it into an 11-word piece together with two free blocks of sizes 4 and 1?

**23.** $[05]$ What is the binary address of the buddy of the block of size 4 whose binary address is 011011110000? What would it be if the block were of size 16 instead of 4?

**24.** $[20]$ According to the algorithm in the text, the largest block (of size $2^m$) has no buddy, since it represents all of storage. Would it be correct to define $\text{buddy}_m(0) = 0$ (namely, to make this block its own buddy), and then to avoid testing $k = m$ in step S1?

► **25.** $[22]$ Criticize the following idea: “Dynamic storage allocation using the buddy system will never reserve a block of size $2^m$ in practical situations (since this would fill the whole memory), and, in general, there is a maximum size $2^n$ for which no blocks of greater size will ever be reserved. Therefore it is a waste of time to start with such large blocks available, and to combine buddies in Algorithm S when the combined block has a size larger than $2^n$.”

► **26.** $[21]$ Explain how the buddy system could be used for dynamic storage allocation in memory locations 0 through $\texttt{M} - 1$ even when `M` does not have the form $2^m$ as required in the text.

<!-- [Vol. 1 | Book Page 455 | PDF Page 471] -->

**27.** $[24]$ Write a `MIX` program for Algorithm R, and determine its running time.

**28.** $[25]$ Assume that `MIX` is a binary computer, with a new operation code `XOR` defined as follows (using the notation of Section 1.3.1): “$\text{C} = 5$, $\text{F} = 5$. For each bit position in location M that equals 1, the corresponding bit position in register A is complemented (changed from 0 to 1 or 1 to 0); the sign of $\text{rA}$ is unaffected. The execution time is $2u$.”

Write a `MIX` program for Algorithm S, and determine its running time.

**29.** $[20]$ Could the buddy system do without the tag bit in each reserved block?

**30.** $[M48]$ Analyze the average behavior of Algorithms R and S, given reasonable distributions for the sequence of storage requests.

**31.** $[M40]$ Can a storage allocation system analogous to the buddy system be designed using the Fibonacci sequence instead of powers of two? (Thus, we might start with $F_m$ available words, and split an available block of $F_k$ words into two buddies of respective lengths $F_{k-1}$ and $F_{k-2}$.)

**32.** $[HM47]$ Determine $\lim_{n \to \infty} \alpha_n$, if it exists, where $\alpha_n$ is the mean value of $t_n$ in a random sequence defined as follows: Given the values of $t_k$ for $1 \le k < n$, let $t_n$ be chosen uniformly from $\{1, 2, \dots, g_n\}$, where

$$
g_n = \lfloor \tfrac{5}{4} \min(10000, f(t_{n-1} - 1), f(t_{n-2} - 2), \dots, f(t_1 - (n - 1))) \rfloor,
$$

and $f(x) = x$ if $x > 0$, $f(x) = \infty$ if $x \le 0$. (*Note:* Some limited empirical tests indicate that $\alpha_n$ might be approximately 14, but this is probably not very accurate.)

► **33.** $[28]$ (*Garbage collection and compacting.*) Assume that memory locations $1, 2, \dots, \texttt{AVAIL} - 1$ are being used as a storage pool for nodes of varying sizes, having the following form: The first word of `NODE(P)` contains the fields

$$
\begin{aligned}
\texttt{SIZE(P)} &= \text{number of words in }\texttt{NODE(P)}; \\
\texttt{T(P)} &= \text{number of link fields in }\texttt{NODE(P)};\quad \texttt{T(P)} < \texttt{SIZE(P)}; \\
\texttt{LINK(P)} &= \text{special link field for use only during garbage collection.}
\end{aligned}
$$

The node immediately following `NODE(P)` in memory is $\texttt{NODE(P} + \texttt{SIZE(P))}$. Assume that the only fields in `NODE(P)` that are used as links to other nodes are $\texttt{LINK(P} + 1\texttt{)}$, $\texttt{LINK(P} + 2\texttt{)}$, $\dots$, $\texttt{LINK(P} + \texttt{T(P))}$, and each of these link fields is either $\Lambda$ or the address of the first word of another node. Finally, assume that there is one further link variable in the program, called `USE`, and it points to one of the nodes.

Design an algorithm that (i) determines all nodes accessible directly or indirectly from the variable `USE`, (ii) moves these nodes into memory locations 1 through $\texttt{K} - 1$, for some `K`, changing all links so that structural relationships are preserved, and (iii) sets $\texttt{AVAIL} \leftarrow \texttt{K}$.

For example, consider the following contents of memory, where `INFO(L)` denotes the contents of location `L`, excluding `LINK(L)`:

$$
\begin{array}{r@{\ }l@{\qquad\qquad}r@{\ }l@{\qquad\qquad}l}
1\text{:} & \texttt{SIZE} = 2,\ \texttt{T} = 1 & 6\text{:} & \texttt{SIZE} = 2,\ \texttt{T} = 0 & \texttt{AVAIL} = 11, \\
2\text{:} & \texttt{LINK} = 6,\ \texttt{INFO} = \text{A} & 7\text{:} & \texttt{CONTENTS} = \text{D} & \texttt{USE} = 3. \\
3\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 1 & 8\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 2 & \\
4\text{:} & \texttt{LINK} = 8,\ \texttt{INFO} = \text{B} & 9\text{:} & \texttt{LINK} = 8,\ \texttt{INFO} = \text{E} & \\
5\text{:} & \texttt{CONTENTS} = \text{C} & 10\text{:} & \texttt{LINK} = 3,\ \texttt{INFO} = \text{F} &
\end{array}
$$

Your algorithm should transform this into

$$
\begin{array}{r@{\ }l@{\qquad\qquad}r@{\ }l@{\qquad\qquad}l}
1\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 1 & 4\text{:} & \texttt{SIZE} = 3,\ \texttt{T} = 2 & \texttt{AVAIL} = 7, \\
2\text{:} & \texttt{LINK} = 4,\ \texttt{INFO} = \text{B} & 5\text{:} & \texttt{LINK} = 4,\ \texttt{INFO} = \text{E} & \texttt{USE} = 1. \\
3\text{:} & \texttt{CONTENTS} = \text{C} & 6\text{:} & \texttt{LINK} = 1,\ \texttt{INFO} = \text{F} &
\end{array}
$$

<!-- [Vol. 1 | Book Page 456 | PDF Page 472] -->

**34.** $[29]$ Write a `MIX` program for the algorithm of exercise 33, and determine its running time.

**35.** $[22]$ Contrast the dynamic storage allocation methods of this section with the techniques for variable-size sequential lists discussed at the end of Section 2.2.2.

► **36.** $[20]$ A certain lunch counter in Hollywood, California, contains 23 seats in a row. Diners enter the shop in groups of one or two, and a glamorous hostess shows them where to sit. Prove that she will always be able to seat people immediately without splitting up any pairs, if no customer who comes alone is assigned to any of the seats numbered $2, 5, 8, \dots, 20$, provided that there never are more than 16 customers present at a time. (Pairs leave together.)

► **37.** $[26]$ Continuing exercise 36, prove that the hostess can't always do such a good job when there are only 22 seats at the counter: No matter what strategy she uses, it will be possible to reach a situation where two friends enter and only 14 people are seated, but no two adjacent seats are vacant.

**38.** $[M21]$ (J. M. Robson.) The lunch-counter problem in exercises 36 and 37 can be generalized to establish the worst-case performance of any dynamic storage allocation algorithm that never relocates reserved blocks. Let $N(n, m)$ be the smallest amount of memory such that any series of requests for allocation and liberation can be handled without overflow, provided that all block sizes are $\le m$ and the total amount of space requested never exceeds $n$. Exercises 36 and 37 prove that $N(16, 2) = 23$; determine the exact value of $N(n, 2)$ for all $n$.

**39.** $[HM23]$ (J. M. Robson.) In the notation of exercise 38, show that $N(n_1 + n_2, m) \le N(n_1, m) + N(n_2, m) + N(2m - 2, m)$; hence for fixed $m$, $\lim_{m \to \infty} N(n, m)/n = N(m)$ exists.

**40.** $[HM50]$ Continuing exercise 39, determine $N(3)$, $N(4)$, and $\lim_{n \to \infty} N(m)/\lg m$ if it exists.

**41.** $[M27]$ The purpose of this exercise is to consider the worst-case memory usage of the buddy system. A particularly bad case occurs, for example, if we start with an empty memory and proceed as follows: First reserve $n = 2^{r+1}$ blocks of length 1, which go into locations 0 through $n - 1$; then for $k = 1, 2, \dots, r$, liberate all blocks whose starting location is not divisible by $2^k$, and reserve $2^{-k-1}n$ blocks of length $2^k$, which go into locations $\frac{1}{2}(1 + k)n$ through $\frac{1}{2}(2 + k)n - 1$. This procedure uses $1 + \frac{1}{2}r$ times as much memory as is ever occupied.

Prove that the worst case cannot be substantially worse than this: When all requests are for block sizes $1, 2, \dots, 2^r$, and if the total space requested at any time never exceeds $n$, where $n$ is a multiple of $2^r$, the buddy system will never overflow a memory area of size $(r + 1)n$.

**42.** $[M40]$ (J. M. Robson, 1975.) Let $N_{\text{BF}}(n, m)$ be the amount of memory needed to guarantee non-overflow when the best-fit method is used for allocation as in exercise 38. Find an attacking strategy to show that $N_{\text{BF}}(n, m) \ge mn - O(n + m^2)$.

**43.** $[HM35]$ Continuing exercise 42, let $N_{\text{FF}}(n, m)$ be the memory needed when the first-fit method is used. Find a defensive strategy to show that $N_{\text{FF}}(n, m) \le H_m n/\ln 2$. (Hence the worst case of first-fit is not far from the best possible worst case.)

**44.** $[M21]$ Suppose the distribution function $F(x) = (\text{probability that a block has size} \le x)$ is continuous. For example, $F(x)$ is $(x - a)/(b - a)$ for $a \le x \le b$ if the sizes are uniformly distributed between $a$ and $b$. Give a formula that expresses the sizes of the first $N$ slots that should be set up when we use the distributed-fit method.
