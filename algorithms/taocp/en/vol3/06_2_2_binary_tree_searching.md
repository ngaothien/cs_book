<!-- [Vol. 3 | Book Page 426 | PDF Page 437] -->
<a id="page-426"></a>

## 6.2.2. Binary Tree Searching

In the preceding section, we learned that an implicit binary tree structure makes the behavior of binary search and Fibonaccian search easier to understand. For a given value of $N$, the tree corresponding to binary search achieves the theoretical minimum number of comparisons that are necessary to search a table by means of key comparisons. But the methods of the preceding section are appropriate mainly for fixed-size tables, since the sequential allocation of records makes insertions and deletions rather expensive. If the table is changing dynamically, we might spend more time maintaining it than we save in binary-searching it.

The use of an *explicit* binary tree structure makes it possible to insert and delete records quickly, as well as to search the table efficiently. As a result, we essentially have a method that is useful both for searching and for sorting. This gain in flexibility is achieved by adding two link fields to each record of the table.

Techniques for searching a growing table are often called *symbol table algorithms*, because assemblers and compilers and other system routines generally use such methods to keep track of user-defined symbols. For example, the key of each record within a compiler might be a symbolic identifier denoting a variable in some FORTRAN or C program, and the rest of the record might contain information about the type of that variable and its storage allocation. Or the key might be a symbol in a MIXAL program, with the rest of the record containing the equivalent of that symbol. The tree search and insertion routines to be described in this section are quite efficient for use as symbol table algorithms, especially in applications where it is desirable to print out a list of the symbols in alphabetic order. Other symbol table algorithms are described in Sections 6.3 and 6.4.

Figure 10 shows a binary search tree containing the names of eleven signs of the zodiac. If we now search for the twelfth name, `SAGITTARIUS`, starting at the

<!-- [Vol. 3 | Book Page 427 | PDF Page 438] -->
<a id="page-427"></a>

![Fig. 10. A binary search tree.](../../assets/vol3/fig_06_10_binary_search_tree.png)

root or apex of the tree, we find it is greater than `CAPRICORN`, so we move to the right; it is greater than `PISCES`, so we move right again; it is less than `TAURUS`, so we move left; and it is less than `SCORPIO`, so we arrive at external node $\boxed{8}$. The search was unsuccessful; we can now *insert* `SAGITTARIUS` at the place the search ended, by linking it into the tree in place of the external node $\boxed{8}$. In this way the table can grow without the necessity of moving any of the existing records. Figure 10 was formed by starting with an empty tree and successively inserting the keys `CAPRICORN`, `AQUARIUS`, `PISCES`, `ARIES`, `TAURUS`, `GEMINI`, `CANCER`, `LEO`, `VIRGO`, `LIBRA`, `SCORPIO`, in this order.

All of the keys in the left subtree of the root in Fig. 10 are alphabetically less than `CAPRICORN`, and all keys in the right subtree are alphabetically greater. A similar statement holds for the left and right subtrees of every node. It follows that the keys appear in strict alphabetic sequence from left to right,

$$\texttt{AQUARIUS}, \quad \texttt{ARIES}, \quad \texttt{CANCER}, \quad \texttt{CAPRICORN}, \quad \texttt{GEMINI}, \quad \texttt{LEO}, \quad \ldots, \quad \texttt{VIRGO}$$

if we traverse the tree in *symmetric order* (see Section 2.3.1), since symmetric order is based on traversing the left subtree of each node just before that node, then traversing the right subtree.

The following algorithm spells out the searching and insertion processes in detail.

**Algorithm T** (*Tree search and insertion*). Given a table of records that form a binary tree as described above, this algorithm searches for a given argument $K$. If $K$ is not in the table, a new node containing $K$ is inserted into the tree in the appropriate place.

<!-- [Vol. 3 | Book Page 428 | PDF Page 439] -->
<a id="page-428"></a>

The nodes of the tree are assumed to contain at least the following fields:

$$\begin{aligned}
\text{KEY(P)} &= \text{key stored in NODE(P);} \\
\text{LLINK(P)} &= \text{pointer to left subtree of NODE(P);} \\
\text{RLINK(P)} &= \text{pointer to right subtree of NODE(P).}
\end{aligned}$$

Null subtrees (the external nodes in Fig. 10) are represented by the null pointer $\Lambda$. The variable `ROOT` points to the root of the tree. For convenience, we assume that the tree is not empty (that is, $\text{ROOT} \ne \Lambda$), since the necessary operations are trivial when $\text{ROOT} = \Lambda$.

- **T1.** [Initialize.] Set $\text{P} \leftarrow \text{ROOT}$. (The pointer variable `P` will move down the tree.)
- **T2.** [Compare.] If $K < \text{KEY(P)}$, go to T3; if $K > \text{KEY(P)}$, go to T4; and if $K = \text{KEY(P)}$, the search terminates successfully.
- **T3.** [Move left.] If $\text{LLINK(P)} \ne \Lambda$, set $\text{P} \leftarrow \text{LLINK(P)}$ and go back to T2. Otherwise go to T5.
- **T4.** [Move right.] If $\text{RLINK(P)} \ne \Lambda$, set $\text{P} \leftarrow \text{RLINK(P)}$ and go back to T2.
- **T5.** [Insert into tree.] (The search is unsuccessful; we will now put $K$ into the tree.) Set $\text{Q} \Leftarrow \text{AVAIL}$, the address of a new node. Set $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. (In practice, other fields of the new node should also be initialized.) If $K$ was less than $\text{KEY(P)}$, set $\text{LLINK(P)} \leftarrow \text{Q}$, otherwise set $\text{RLINK(P)} \leftarrow \text{Q}$. (At this point we could set $\text{P} \leftarrow \text{Q}$ and terminate the algorithm successfully.) $\blacksquare$

![Fig. 11. Tree search and insertion.](../../assets/vol3/fig_06_11_tree_search_and_insertion.png)

This algorithm lends itself to a convenient machine language implementation. We may assume, for example, that the tree nodes have the form

$$\begin{array}{|c|c|c|c|}
\hline
+ & 0 & \text{LLINK} & \text{RLINK} \\
\hline
\multicolumn{4}{|c|}{\text{KEY}} \\
\hline
\end{array} \tag{1}$$

followed perhaps by additional words of `INFO`. Using an `AVAIL` list for the free storage pool, as in Chapter 2, we can write the following MIX program:

<!-- [Vol. 3 | Book Page 429 | PDF Page 440] -->
<a id="page-429"></a>

**Program T** (*Tree search and insertion*). $\text{rA} \equiv K$, $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv \text{Q}$.

| Line | LOC | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `LLINK` | `EQU` | `2:3` | | |
| *02* | `RLINK` | `EQU` | `4:5` | | |
| *03* | `START` | `LDA` | `K` | $1$ | **T1.** *Initialize.* |
| *04* | | `LD1` | `ROOT` | $1$ | $\text{P} \leftarrow \text{ROOT}$. |
| *05* | | `JMP` | `2F` | $1$ | |
| *06* | `4H` | `LD2` | `0,1(RLINK)` | $C2$ | **T4.** *Move right.* $\text{Q} \leftarrow \text{RLINK(P)}$. |
| *07* | | `J2Z` | `5F` | $C2$ | To T5 if $\text{Q} = \Lambda$. |
| *08* | `1H` | `ENT1` | `0,2` | $C - 1$ | $\text{P} \leftarrow \text{Q}$. |
| *09* | `2H` | `CMPA` | `1,1` | $C$ | **T2.** *Compare.* |
| *10* | | `JG` | `4B` | $C$ | To T4 if $K > \text{KEY(P)}$. |
| *11* | | `JE` | `SUCCESS` | $C1$ | Exit if $K = \text{KEY(P)}$. |
| *12* | | `LD2` | `0,1(LLINK)` | $C1 - S$ | **T3.** *Move left.* $\text{Q} \leftarrow \text{LLINK(P)}$. |
| *13* | | `J2NZ` | `1B` | $C1 - S$ | To T2 if $\text{Q} \ne \Lambda$. |
| *14* | `5H` | `LD2` | `AVAIL` | $1 - S$ | **T5.** *Insert into tree.* |
| *15* | | `J2Z` | `OVERFLOW` | $1 - S$ | |
| *16* | | `LDX` | `0,2(RLINK)` | $1 - S$ | |
| *17* | | `STX` | `AVAIL` | $1 - S$ | $\text{Q} \Leftarrow \text{AVAIL}$. |
| *18* | | `STA` | `1,2` | $1 - S$ | $\text{KEY(Q)} \leftarrow K$. |
| *19* | | `STZ` | `0,2` | $1 - S$ | $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. |
| *20* | | `JL` | `1F` | $1 - S$ | Was $K < \text{KEY(P)}$? |
| *21* | | `ST2` | `0,1(RLINK)` | $A$ | $\text{RLINK(P)} \leftarrow \text{Q}$. |
| *22* | | `JMP` | `*+2` | $A$ | |
| *23* | `1H` | `ST2` | `0,1(LLINK)` | $1 - S - A$ | $\text{LLINK(P)} \leftarrow \text{Q}$. |
| *24* | `DONE` | `EQU` | `*` | $1 - S$ | Exit after insertion. $\blacksquare$ |

The first $13$ lines of this program do the search; the last $11$ lines do the insertion. The running time for the searching phase is $(7C + C1 - 3S + 4)u$, where

$$\begin{aligned}
C &= \text{number of comparisons made;} \\
C1 &= \text{number of times } K \le \text{KEY(P);} \\
C2 &= \text{number of times } K > \text{KEY(P);} \\
S &= [\text{search is successful}].
\end{aligned}$$

On the average we have $C1 = \frac{1}{2}(C + S)$, since $C1 + C2 = C$ and $C1 - S$ has the same probability distribution as $C2$; so the running time is about $(7.5C - 2.5S + 4)u$. This compares favorably with the binary search algorithms that use an implicit tree (see Program 6.2.1C). By duplicating the code as in Program 6.2.1F we could effectively eliminate line *08* of Program T, reducing the running time to $(6.5C - 2.5S + 5)u$. If the search is unsuccessful, the insertion phase of the program costs an extra $14u$ or $15u$.

Algorithm T can conveniently be adapted to *variable-length keys* and variable-length records. For example, if we allocate the available space sequentially, in a last-in-first-out manner, we can easily create nodes of varying size; the first word of $(1)$ could indicate the size. Since this is an efficient use of storage, symbol table algorithms based on trees are often especially attractive for use in compilers, assemblers, and loaders.

<!-- [Vol. 3 | Book Page 430 | PDF Page 441] -->
<a id="page-430"></a>

**But what about the worst case?** Programmers are often skeptical of Algorithm T when they first see it. If the keys of Fig. 10 had been entered into the tree in alphabetic order `AQUARIUS`, $\ldots$, `VIRGO` instead of the calendar order `CAPRICORN`, $\ldots$, `SCORPIO`, the algorithm would have built a degenerate tree that essentially specifies a *sequential* search. All `LLINK`s would be null. Similarly, if the keys come in the uncommon order

$$\begin{gathered}
\texttt{AQUARIUS, VIRGO, ARIES, TAURUS, CANCER, SCORPIO,} \\
\texttt{CAPRICORN, PISCES, GEMINI, LIBRA, LEO}
\end{gathered}$$

we obtain a "zigzag" tree that is just as bad. (Try it!)

On the other hand, the particular tree in Fig. 10 requires only $3\frac{2}{11}$ comparisons, on the average, for a successful search; this is just a little higher than the minimum possible average number of comparisons, $3$, achievable in the best possible binary tree.

When we have a fairly balanced tree, the search time is roughly proportional to $\log N$, but when we have a degenerate tree, the search time is roughly proportional to $N$. Exercise 2.3.4.5–5 proves that the average search time would be roughly proportional to $\sqrt{N}$ if we considered each $N$-node binary tree to be equally likely. What behavior can we really expect from Algorithm T?

Fortunately, it turns out that tree search will require only about $2\ln N \approx 1.386\lg N$ comparisons, if the keys are inserted into the tree in random order; well-balanced trees are common, and degenerate trees are very rare.

There is a surprisingly simple proof of this fact. Let us assume that each of the $N!$ possible orderings of the $N$ keys is an equally likely sequence of insertions for building the tree. The number of comparisons needed to find a key is exactly one more than the number of comparisons that were needed when that key was entered into the tree. Therefore if $C_N$ is the average number of comparisons involved in a successful search and $C'_N$ is the average number in an unsuccessful search, we have

$$C_N = 1 + \frac{C'_0 + C'_1 + \cdots + C'_{N-1}}{N}. \tag{2}$$

But the relation between internal and external path length tells us that

$$C_N = \left(1 + \frac{1}{N}\right)C'_N - 1; \tag{3}$$

this is Eq. 6.2.1–(2). Putting $(3)$ together with $(2)$ yields

$$(N + 1)C'_N = 2N + C'_0 + C'_1 + \cdots + C'_{N-1}. \tag{4}$$

This recurrence is easy to solve. Subtracting the equation

$$NC'_{N-1} = 2(N - 1) + C'_0 + C'_1 + \cdots + C'_{N-2},$$

we obtain

$$(N + 1)C'_N - NC'_{N-1} = 2 + C'_{N-1}, \qquad \text{hence} \qquad C'_N = C'_{N-1} + 2/(N + 1).$$

<!-- [Vol. 3 | Book Page 431 | PDF Page 442] -->
<a id="page-431"></a>

Since $C'_0 = 0$, this means that

$$C'_N = 2H_{N+1} - 2. \tag{5}$$

Applying $(3)$ and simplifying yields the desired result

$$C_N = 2\left(1 + \frac{1}{N}\right)H_N - 3. \tag{6}$$

Exercises 6, 7, and 8 below give more detailed information; it is possible to compute the exact probability distribution of $C_N$ and $C'_N$, not merely the average values.

**Tree insertion sorting.** Algorithm T was developed for searching, but it can also be used as the basis of an internal *sorting* algorithm; in fact, we can view it as a natural generalization of list insertion, Algorithm 5.2.1L. When properly programmed, its average running time will be only a little slower than some of the best algorithms we discussed in Chapter 5. After the tree has been constructed for all keys, a symmetric tree traversal (Algorithm 2.3.1T) will visit the records in sorted order.

A few precautions are necessary, however. Something different needs to be done if $K = \text{KEY(P)}$ in step T2, since we are sorting instead of searching. One solution is to treat $K = \text{KEY(P)}$ exactly as if $K > \text{KEY(P)}$; this leads to a stable sorting method. (Equal keys will not necessarily be adjacent in the tree; they will only be adjacent in symmetric order.) But if many duplicate keys are present, this method will cause the tree to get badly unbalanced, and the sorting will slow down. Another idea is to keep a list, for each node, of all records having the same key; this requires another link field, but it will make the sorting faster when a lot of equal keys occur.

Thus if we are interested only in sorting, not in searching, Algorithm T isn't the best, but it isn't bad. And if we have an application that combines searching with sorting, the tree method can be warmly recommended.

It is interesting to note that there is a strong relation between the analysis of tree insertion sorting and the analysis of quicksort, although the methods are superficially dissimilar. If we successively insert $N$ keys into an initially empty tree, we make the same average number of comparisons between keys as Algorithm 5.2.2Q does, with minor exceptions. For example, in tree insertion every key gets compared with $K_1$, and then every key less than $K_1$ gets compared with the first key less than $K_1$, etc.; in quicksort, every key gets compared to the first partitioning element $K$ and then every key less than $K$ gets compared to a particular element less than $K$, etc. The average number of comparisons needed in both cases is $NC_N - N$. (However, Algorithm 5.2.2Q actually makes a few more comparisons, in order to speed up the inner loops.)

**Deletions.** Sometimes we want to make the computer forget one of the table entries it knows. We can easily delete a node in which either $\text{LLINK}$ or $\text{RLINK} = \Lambda$; but when both subtrees are nonempty, we have to do something special, since we can't point two ways at once.

<!-- [Vol. 3 | Book Page 432 | PDF Page 443] -->
<a id="page-432"></a>

For example, consider Fig. 10 again; how could we delete the root node, `CAPRICORN`? One solution is to delete the alphabetically *next* node, which always has a null `LLINK`, then reinsert it in place of the node we really wanted to delete. For example, in Fig. 10 we could delete `GEMINI`, then replace `CAPRICORN` by `GEMINI`. This operation preserves the essential left-to-right order of the table entries. The following algorithm gives a detailed description of such a deletion process.

**Algorithm D** (*Tree deletion*). Let `Q` be a variable that points to a node of a binary search tree represented as in Algorithm T. This algorithm deletes that node, leaving a binary search tree. (In practice, we will have either $\text{Q} \equiv \text{ROOT}$ or $\text{Q} \equiv \text{LLINK(P)}$ or $\text{RLINK(P)}$ in some node of the tree. This algorithm resets the value of `Q` in memory, to reflect the deletion.)

- **D1.** [Is `RLINK` null?] Set $\text{T} \leftarrow \text{Q}$. If $\text{RLINK(T)} = \Lambda$, set $\text{Q} \leftarrow \text{LLINK(T)}$ and go to D4. (For example, if $\text{Q} \equiv \text{RLINK(P)}$ for some `P`, we would set $\text{RLINK(P)} \leftarrow \text{LLINK(T)}$.)
- **D2.** [Find successor.] Set $\text{R} \leftarrow \text{RLINK(T)}$. If $\text{LLINK(R)} = \Lambda$, set $\text{LLINK(R)} \leftarrow \text{LLINK(T)}$, $\text{Q} \leftarrow \text{R}$, and go to D4.
- **D3.** [Find null `LLINK`.] Set $\text{S} \leftarrow \text{LLINK(R)}$. Then if $\text{LLINK(S)} \ne \Lambda$, set $\text{R} \leftarrow \text{S}$ and repeat this step until $\text{LLINK(S)} = \Lambda$. (At this point `S` will be equal to $\text{Q\$}$, the symmetric successor of `Q`.) Finally, set $\text{LLINK(S)} \leftarrow \text{LLINK(T)}$, $\text{LLINK(R)} \leftarrow \text{RLINK(S)}$, $\text{RLINK(S)} \leftarrow \text{RLINK(T)}$, $\text{Q} \leftarrow \text{S}$.
- **D4.** [Free the node.] Set $\text{AVAIL} \Leftarrow \text{T}$, thus returning the deleted node to the free storage pool. $\blacksquare$

The reader may wish to try this algorithm by deleting `AQUARIUS`, `CANCER`, and `CAPRICORN` from Fig. 10; each case is slightly different. An alert reader may have noticed that no special test has been made for the case $\text{RLINK(T)} \ne \Lambda$, $\text{LLINK(T)} = \Lambda$; we will defer the discussion of this case until later, since the algorithm as it stands has some very interesting properties.

Since Algorithm D is quite unsymmetrical between left and right, it stands to reason that a sequence of deletions will make the tree get way out of balance, so that the efficiency estimates we have made will be invalid. But deletions don't actually make the trees degenerate at all!

**Theorem H** (T. N. Hibbard, 1962). *After a random element is deleted from a random tree by Algorithm D, the resulting tree is still random.*

[Nonmathematical readers, please skip to $(10)$.] This statement of the theorem is admittedly quite vague. We can summarize the situation more precisely as follows: Let $T$ be a tree of $n$ elements, and let $P(T)$ be the probability that $T$ occurs if its keys are inserted in random order by Algorithm T. Some trees are more probable than others. Let $Q(T)$ be the probability that $T$ will occur if $n + 1$ elements are inserted in random order by Algorithm T and then one of these elements is chosen at random and deleted by Algorithm D. In calculating $P(T)$, we assume that the $n!$ permutations of the keys are equally likely; in calculating

<!-- [Vol. 3 | Book Page 433 | PDF Page 444] -->
<a id="page-433"></a>

$Q(T)$, we assume that the $(n + 1)!(n + 1)$ permutations of keys and selections of the doomed key are equally likely. The theorem states that $P(T) = Q(T)$ for all $T$.

*Proof.* We are faced with the fact that permutations are equally probable, not trees, and therefore we shall prove the result by considering *permutations* as the random objects. We shall define a deletion from a permutation, and then we will prove that "a random element deleted from a random permutation leaves a random permutation."

Let $a_1 a_2 \ldots a_{n+1}$ be a permutation of $\{1, 2, \ldots, n + 1\}$; we want to define the operation of deleting $a_i$, so as to obtain a permutation $b_1 b_2 \ldots b_n$ of $\{1, 2, \ldots, n\}$. This operation should correspond to Algorithms T and D, so that if we start with the tree constructed from the sequence of insertions $a_1, a_2, \ldots, a_{n+1}$ and delete $a_i$, renumbering the keys from $1$ to $n$, we obtain the tree constructed from $b_1 b_2 \ldots b_n$.

It is not hard to define such a deletion operation. There are two cases:

*Case 1:* $a_i = n + 1$, or $a_i + 1 = a_j$ for some $j < i$. (This is essentially the condition "$\text{RLINK}(a_i) = \Lambda$.") Remove $a_i$ from the sequence, and subtract unity from each element greater than $a_i$.

*Case 2:* $a_i + 1 = a_j$ for some $j > i$. Replace $a_i$ by $a_j$, remove $a_j$ from its original place, and subtract unity from each element greater than $a_i$.

For example, suppose we have the permutation $4\ 6\ 1\ 3\ 5\ 2$. If we circle the element to be deleted, we have

$$\begin{aligned}
\textcircled{4}\ 6\ 1\ 3\ 5\ 2 &= 4\ 5\ 1\ 3\ 2 & \qquad 4\ 6\ 1\ \textcircled{3}\ 5\ 2 &= 3\ 5\ 1\ 4\ 2 \\
4\ \textcircled{6}\ 1\ 3\ 5\ 2 &= 4\ 1\ 3\ 5\ 2 & \qquad 4\ 6\ 1\ 3\ \textcircled{5}\ 2 &= 4\ 5\ 1\ 3\ 2 \\
4\ 6\ \textcircled{1}\ 3\ 5\ 2 &= 3\ 5\ 1\ 2\ 4 & \qquad 4\ 6\ 1\ 3\ 5\ \textcircled{2} &= 3\ 5\ 1\ 2\ 4
\end{aligned}$$

Since there are $(n + 1)!(n + 1)$ possible deletion operations, the theorem will be established if we can show that every permutation of $\{1, 2, \ldots, n\}$ is the result of exactly $(n + 1)^2$ deletions.

Let $b_1 b_2 \ldots b_n$ be a permutation of $\{1, 2, \ldots, n\}$. We shall define $(n + 1)^2$ deletions, one for each pair $i, j$ with $1 \le i, j \le n + 1$, as follows:

If $i < j$, the deletion is

$$b'_1 \ldots b'_{i-1} \textcircled{$b_i$} b'_{i+1} \ldots b'_{j-1} (b_i + 1) b'_j \ldots b'_n. \tag{7}$$

Here, as below, $b'_k$ stands for either $b_k$ or $b_k + 1$, depending on whether or not $b_k$ is less than the circled element. This deletion corresponds to Case 2.

If $i > j$, the deletion is

$$b'_1 \ldots b'_{i-1} \textcircled{$b_j$} b'_i \ldots b'_n; \tag{8}$$

this deletion fits the definition of Case 1.

Finally, if $i = j$, we have another Case 1 deletion, namely

$$b'_1 \ldots b'_{i-1} \textcircled{$n{+}1$} b'_i \ldots b'_n. \tag{9}$$

<!-- [Vol. 3 | Book Page 434 | PDF Page 445] -->
<a id="page-434"></a>

As an example, let $n = 4$ and consider the $25$ deletions that map into $3\ 1\ 4\ 2$:

$$\begin{array}{l@{\quad}c@{\quad}c@{\quad}c@{\quad}c@{\quad}c}
& i = 1 & i = 2 & i = 3 & i = 4 & i = 5 \\[4pt]
j = 1 & \textcircled{5}\ 3\ 1\ 4\ 2 & 4\ \textcircled{3}\ 1\ 5\ 2 & 4\ 1\ \textcircled{3}\ 5\ 2 & 4\ 1\ 5\ \textcircled{3}\ 2 & 4\ 1\ 5\ 2\ \textcircled{3} \\
j = 2 & \textcircled{3}\ 4\ 1\ 5\ 2 & 3\ \textcircled{5}\ 1\ 4\ 2 & 4\ 2\ \textcircled{1}\ 5\ 3 & 4\ 2\ 5\ \textcircled{1}\ 3 & 4\ 2\ 5\ 3\ \textcircled{1} \\
j = 3 & \textcircled{3}\ 1\ 4\ 5\ 2 & 4\ \textcircled{1}\ 2\ 5\ 3 & 3\ 1\ \textcircled{5}\ 4\ 2 & 3\ 1\ 5\ \textcircled{4}\ 2 & 3\ 1\ 5\ 2\ \textcircled{4} \\
j = 4 & \textcircled{3}\ 1\ 5\ 4\ 2 & 4\ \textcircled{1}\ 5\ 2\ 3 & 3\ 1\ \textcircled{4}\ 5\ 2 & 3\ 1\ 4\ \textcircled{5}\ 2 & 4\ 1\ 5\ 3\ \textcircled{2} \\
j = 5 & \textcircled{3}\ 1\ 5\ 2\ 4 & 4\ \textcircled{1}\ 5\ 3\ 2 & 3\ 1\ \textcircled{4}\ 2\ 5 & 4\ 1\ 5\ \textcircled{2}\ 3 & 3\ 1\ 4\ 2\ \textcircled{5}
\end{array}$$

The circled element is always in position $i$, and for fixed $i$ we have constructed $n + 1$ different deletions, one for each $j$; hence $(n + 1)^2$ different deletions have been constructed for each permutation $b_1 b_2 \ldots b_n$. Since only $(n + 1)^2 n!$ deletions are possible, we must have found all of them. $\blacksquare$

The proof of Theorem H not only tells us about the result of deletions, it also helps us analyze the running time in an average deletion. Exercise 12 shows that we can expect to execute step D2 slightly less than half the time, on the average, when deleting a random element from a random table.

Let us now consider how often the loop in step D3 needs to be performed: Suppose that we are deleting a node on level $l$, and that the *external* node immediately following in symmetric order is on level $k$. For example, if we are deleting `CAPRICORN` from Fig. 10, we have $l = 0$ and $k = 3$ since node $\boxed{4}$ is on level $3$. If $k = l + 1$, we have $\text{RLINK(T)} = \Lambda$ in step D1; and if $k > l + 1$, we will set $\text{S} \leftarrow \text{LLINK(R)}$ exactly $k - l - 2$ times in step D3. The average value of $l$ is $(\text{internal path length})/N$; the average value of $k$ is

$$(\text{external path length} - \text{distance to leftmost external node})/N.$$

The distance to the leftmost external node is the number of left-to-right minima in the insertion sequence, so it has the average value $H_N$ by the analysis of Section 1.2.10. Since external path length minus internal path length is $2N$, the average value of $k - l - 2$ is $-H_N/N$. Adding to this the average number of times that $k - l - 2$ is $-1$, we see that *the operation $\text{S} \leftarrow \text{LLINK(R)}$ in step D3 is performed only*

$$\frac{1}{2} + \left(\frac{1}{2} - H_N\right)/N \tag{10}$$

*times, on the average, in a random deletion.* This is reassuring, since the worst case can be pretty slow (see exercise 11).

Although Theorem H is rigorously true, in the precise form we have stated it, it *cannot* be applied, as we might expect, to a sequence of deletions followed by insertions. The shape of the tree is random after deletions, but the relative distribution of values in a given tree shape may change, and it turns out that the first random insertion after deletion actually *destroys* the randomness property on the shapes. This startling fact, first observed by Gary Knott in 1972, must be seen to be believed (see exercise 15). Even more startling is the empirical evidence gathered by J. L. Eppinger [*CACM* **26** (1983), 663–669, **27** (1984),

<!-- [Vol. 3 | Book Page 435 | PDF Page 446] -->
<a id="page-435"></a>

235], who found that the path length decreases slightly when a few random deletions and insertions are made, but then it *increases* until reaching a steady state after about $n^2$ deletion/insertion operations have been performed. This steady state is *worse* than the behavior of a random tree, when $N$ is greater than about $150$. Further study by Culberson and Munro [*Comp. J.* **32** (1989), 68–75; *Algorithmica* **5** (1990), 295–311] has led to a plausible conjecture that the average search time in the steady state is asymptotically $\sqrt{2N/9\pi}$. However, Eppinger also devised a simple modification that alternates between Algorithm D and a left-right reflection of the same algorithm; he found that this leads to an excellent steady state in which the path length is reduced to about $88\%$ of its normal value for random trees. A theoretical explanation for this behavior is still lacking.

As mentioned above, Algorithm D does not test for the case $\text{LLINK(T)} = \Lambda$, although this is one of the easy cases for deletion. We could add a new step between D1 and D2, namely,

- **$\text{D1}\frac{1}{2}$.** [Is `LLINK` null?] If $\text{LLINK(T)} = \Lambda$, set $\text{Q} \leftarrow \text{RLINK(T)}$ and go to D4.

Exercise 14 shows that Algorithm D with this extra step always leaves a tree that is at least as good as the original Algorithm D, in the path-length sense, and sometimes the result is even better. When this idea is combined with Eppinger's symmetric deletion strategy, the steady-state path length for repeated random deletion/insertion operations decreases to about $86\%$ of its insertion-only value.

**Frequency of access.** So far we have assumed that each key was equally likely as a search argument. In a more general situation, let $p_k$ be the probability that we will search for the $k$th element inserted, where $p_1 + \cdots + p_N = 1$. Then a straightforward modification of Eq. $(2)$, if we retain the assumption of random order so that the shape of the tree stays random and Eq. $(5)$ holds, shows that the average number of comparisons in a successful search will be

$$1 + \sum_{k=1}^N p_k(2H_k - 2) = 2\sum_{k=1}^N p_k H_k - 1. \tag{11}$$

For example, if the probabilities obey Zipf's law, Eq. 6.1–(8), the average number of comparisons reduces to

$$H_N - 1 + H_N^{(2)} / H_N \tag{12}$$

if we insert the keys in decreasing order of importance. (See exercise 18.) This is about half as many comparisons as predicted by the equal-frequency analysis, and it is fewer than we would make using binary search.

Fig. 12 shows the tree that results when the most common $31$ words of English are entered in decreasing order of frequency. The relative frequency is shown with each word, using statistics from *Cryptanalysis* by H. F. Gaines (New York: Dover, 1956), 226. The average number of comparisons for a successful search in this tree is $4.042$; the corresponding binary search, using Algorithm 6.2.1B or 6.2.1C, would require $4.393$ comparisons.

<!-- [Vol. 3 | Book Page 436 | PDF Page 447] -->
<a id="page-436"></a>

![Fig. 12. The 31 most common English words, inserted in decreasing order of frequency.](../../assets/vol3/fig_06_12_31_common_english_words.png)

**Optimum binary search trees.** These considerations make it natural to ask about the best possible tree for searching a table of keys with given frequencies. For example, the optimum tree for the $31$ most common English words is shown in Fig. 13; it requires only $3.437$ comparisons for an average successful search.

Let us now explore the problem of finding the optimum tree. When $N = 3$, for example, let us assume that the keys $K_1 < K_2 < K_3$ have respective probabilities $p, q, r$. There are five possible trees:

![Equation (13): Five possible binary search trees for N = 3](../../assets/vol3/fig_06_02_2_eq13_five_trees.png)

$$\tag{13}$$

Figure 14 shows the ranges of $p, q, r$ for which each tree is optimum; the balanced tree is best about $45$ percent of the time, if we choose $p, q, r$ at random (see exercise 21).

Unfortunately, when $N$ is large there are

$$\binom{2N}{N}\Big/(N + 1) \approx 4^N / \bigl(\sqrt{\pi}\,N^{3/2}\bigr)$$

binary trees, so we can't just try them all and see which is best. Let us therefore study the properties of optimum binary search trees more closely, in order to discover a better way to find them.

<!-- [Vol. 3 | Book Page 437 | PDF Page 448] -->
<a id="page-437"></a>

![Fig. 13. An optimum search tree for the 31 most common English words.](../../assets/vol3/fig_06_13_optimum_search_tree.png)

![Fig. 14. If the relative frequencies of (K1, K2, K3) are (p, q, r), this graph shows which of the five trees in (13) is best.](../../assets/vol3/fig_06_14_relative_frequencies_simplex.png)

So far we have considered only the probabilities for a successful search; in practice, the unsuccessful case must usually be considered as well. For example, the $31$ words in Fig. 13 account for only about $36$ percent of typical English text; the other $64$ percent will certainly influence the structure of the optimum search tree.

Therefore let us set the problem up in the following way: We are given $2n + 1$ probabilities $p_1, p_2, \ldots, p_n$ and $q_0, q_1, \ldots, q_n$, where

$$\begin{aligned}
p_i &= \text{probability that } K_i \text{ is the search argument;} \\
q_i &= \text{probability that the search argument lies between } K_i \text{ and } K_{i+1}.
\end{aligned}$$

(By convention, $q_0$ is the probability that the search argument is less than $K_1$, and $q_n$ is the probability that the search argument is greater than $K_n$.) Thus,

<!-- [Vol. 3 | Book Page 438 | PDF Page 449] -->
<a id="page-438"></a>

$p_1 + p_2 + \cdots + p_n + q_0 + q_1 + \cdots + q_n = 1$, and we want to find a binary tree that minimizes the expected number of comparisons in the search, namely

$$\sum_{j=1}^n p_j\bigl(\operatorname{level}(\textcircled{$j$}) + 1\bigr) + \sum_{k=0}^n q_k\operatorname{level}(\boxed{k}), \tag{14}$$

where $\textcircled{$j$}$ is the $j$th internal node in symmetric order and $\boxed{k}$ is the $(k + 1)$st external node, and where the root has level zero. Thus the expected number of comparisons for the binary tree

![Equation (15) binary tree](../../assets/vol3/fig_06_02_2_eq15_tree.png)

$$\tag{15}$$

is $2q_0 + 2p_1 + 3q_1 + 3p_2 + 3q_2 + p_3 + q_3$. Let us call this the *cost* of the tree; and let us say that a minimum-cost tree is *optimum*. In this definition there is no need to require that the $p$'s and $q$'s sum to unity; we can ask for a minimum-cost tree with any given sequence of "weights" $(p_1, \ldots, p_n; q_0, \ldots, q_n)$.

We have studied Huffman's procedure for constructing trees with minimum weighted path length, in Section 2.3.4.5; but that method requires all the $p$'s to be zero, and the tree it produces will usually not have the external node weights $(q_0, \ldots, q_n)$ in the proper symmetric order from left to right. Therefore we need another approach.

What saves us is that *all subtrees of an optimum tree are optimum*. For example, if $(15)$ is an optimum tree for the weights $(p_1, p_2, p_3; q_0, q_1, q_2, q_3)$, then the left subtree of the root must be optimum for $(p_1, p_2; q_0, q_1, q_2)$; any improvement to a subtree leads to an improvement in the whole tree.

This principle suggests a computation procedure that systematically finds larger and larger optimum subtrees. We have used much the same idea in Section 5.4.9 to construct optimum merge patterns; the general approach is known as "dynamic programming," and we shall consider it further in Section 7.7.

Let $c(i, j)$ be the cost of an optimum subtree with weights $(p_{i+1}, \ldots, p_j; q_i, \ldots, q_j)$; and let $w(i, j) = p_{i+1} + \cdots + p_j + q_i + \cdots + q_j$ be the sum of all those weights; thus $c(i, j)$ and $w(i, j)$ are defined for $0 \le i \le j \le n$. It follows that

$$\begin{aligned}
c(i, i) &= 0, \\
c(i, j) &= w(i, j) + \min_{i < k \le j}\bigl(c(i, k - 1) + c(k, j)\bigr), \qquad \text{for } i < j,
\end{aligned} \tag{16}$$

since the minimum possible cost of a tree with root $\textcircled{$k$}$ is $w(i, j) + c(i, k - 1) + c(k, j)$. When $i < j$, let $R(i, j)$ be the set of all $k$ for which the minimum is achieved in $(16)$; this set specifies the possible roots of the optimum trees.

Equation $(16)$ makes it possible to evaluate $c(i, j)$ for $j - i = 1, 2, \ldots, n$; there are about $\frac{1}{2}n^2$ such values, and the minimization operation is carried out

<!-- [Vol. 3 | Book Page 439 | PDF Page 450] -->
<a id="page-439"></a>

for about $\frac{1}{6}n^3$ values of $k$. This means we can determine an optimum tree in $O(n^3)$ units of time, using $O(n^2)$ cells of memory.

A factor of $n$ can actually be removed from the running time if we make use of a monotonicity property. Let $r(i, j)$ denote an element of $R(i, j)$; we need not compute the entire set $R(i, j)$, a single representative is sufficient. Once we have found $r(i, j - 1)$ and $r(i + 1, j)$, the result of exercise 27 proves that we may always assume that

$$r(i, j - 1) \le r(i, j) \le r(i + 1, j) \tag{17}$$

when the weights are nonnegative. This limits the search for the minimum, since only $r(i + 1, j) - r(i, j - 1) + 1$ values of $k$ need to be examined in $(16)$ instead of $j - i$. The total amount of work when $j - i = d$ is now bounded by the telescoping series

$$\sum_{\substack{d \le j \le n \\ i = j - d}} \bigl(r(i + 1, j) - r(i, j - 1) + 1\bigr) = r(n - d + 1, n) - r(0, d - 1) + n - d + 1 < 2n;$$

hence the total running time is reduced to $O(n^2)$.

The following algorithm describes this procedure in detail.

**Algorithm K** (*Find optimum binary search trees*). Given $2n + 1$ nonnegative weights $(p_1, \ldots, p_n; q_0, \ldots, q_n)$, this algorithm constructs binary trees $t(i, j)$ that have minimum cost for the weights $(p_{i+1}, \ldots, p_j; q_i, \ldots, q_j)$ in the sense defined above. Three arrays are computed, namely

$$\begin{aligned}
c[i, j], &\qquad \text{for } 0 \le i \le j \le n, && \text{the cost of } t(i, j); \\
r[i, j], &\qquad \text{for } 0 \le i < j \le n, && \text{the root of } t(i, j); \\
w[i, j], &\qquad \text{for } 0 \le i \le j \le n, && \text{the total weight of } t(i, j).
\end{aligned}$$

The results of the algorithm are specified by the $r$ array: If $i = j$, $t(i, j)$ is null; otherwise its left subtree is $t\bigl(i, r[i, j] - 1\bigr)$ and its right subtree is $t\bigl(r[i, j], j\bigr)$.

- **K1.** [Initialize.] For $0 \le i \le n$, set $c[i, i] \leftarrow 0$ and $w[i, i] \leftarrow q_i$ and $w[i, j] \leftarrow w[i, j - 1] + p_j + q_j$ for $j = i + 1, \ldots, n$. Then for $1 \le j \le n$ set $c[j - 1, j] \leftarrow w[j - 1, j]$ and $r[j - 1, j] \leftarrow j$. (This determines all the $1$-node optimum trees.)
- **K2.** [Loop on $d$.] Do step K3 for $d = 2, 3, \ldots, n$, then terminate the algorithm.
- **K3.** [Loop on $j$.] (We have already determined the optimum trees of fewer than $d$ nodes. This step determines all the $d$-node optimum trees.) Do step K4 for $j = d, d + 1, \ldots, n$.
- **K4.** [Find $c[i, j]$, $r[i, j]$.] Set $i \leftarrow j - d$. Then set

$$c[i, j] \leftarrow w[i, j] + \min_{r[i, j-1] \le k \le r[i+1, j]}\bigl(c[i, k - 1] + c[k, j]\bigr),$$

and set $r[i, j]$ to a value of $k$ for which the minimum occurs. (Exercise 22 proves that $r[i, j - 1] \le r[i + 1, j]$.) $\blacksquare$

As an example of Algorithm K, consider Fig. 15, which is based on a "keyword-in-context" (KWIC) indexing application. The titles of all articles in the

<!-- [Vol. 3 | Book Page 440 | PDF Page 451] -->
<a id="page-440"></a>

first ten volumes of the *Journal of the ACM* were sorted to prepare a concordance in which there was one line for every word of every title. However, certain words like "`THE`" and "`EQUATION`" were felt to be sufficiently uninformative that they were left out of the index. These special words and their frequency of occurrence are shown in the internal nodes of Fig. 15. Notice that a title such as "On the solution of an equation for a certain new problem" would be so uninformative, it wouldn't appear in the index at all! The idea of KWIC indexing is due to H. P. Luhn, *Amer. Documentation* **11** (1960), 288–295. (See W. W. Youden, *JACM* **10** (1963), 583–646, where the full KWIC index appears.)

![Fig. 15. An optimum binary search tree for a KWIC indexing application.](../../assets/vol3/fig_06_15_kwic_optimum_tree.png)

When preparing a KWIC index file for sorting, we might want to use a binary search tree in order to test whether or not each particular word is to be indexed. The other words fall between two of the unindexed words, with the frequencies shown in the external nodes of Fig. 15; thus, exactly $277$ words that are alphabetically between "`PROBLEMS`" and "`SOLUTION`" appeared in the *JACM* titles during 1954–1963.

Figure 15 shows the optimum tree obtained by Algorithm K, with $n = 35$. The computed values of $r[0, j]$ for $j = 1, 2, \ldots, 35$ are $(1, 1, 2, 3, 3, 3, 3, 8, 8, 8, 8, 8, 8, 11, 11, \ldots, 11, 21, 21, 21, 21, 21, 21)$; the values of $r[i, 35]$ for $i = 0, 1, \ldots, 34$ are $(21, 21, \ldots, 21, 25, 25, 25, 25, 25, 25, 26, 26, 26, 30, 30, 30, 30, 30, 30, 30, 33, 33, 33, 35, 35)$.

The "betweenness frequencies" $q_j$ have a noticeable effect on the optimum tree structure; Fig. 16(a) shows the optimum tree that would have been obtained with the $q_j$ set to zero. Similarly, the internal frequencies $p_i$ are important; Fig. 16(b) shows the optimum tree when the $p_i$ are set to zero. Considering the full set of frequencies, the tree of Fig. 15 requires only $4.15$ comparisons, on the average, while the trees of Fig. 16 require, respectively, $4.69$ and $4.55$.

<!-- [Vol. 3 | Book Page 441 | PDF Page 452] -->
<a id="page-441"></a>

![Fig. 16. Optimum binary search trees based on half of the data of Fig. 15: (a) external frequencies suppressed; (b) internal frequencies suppressed.](../../assets/vol3/fig_06_16_kwic_half_data_trees.png)

Since Algorithm K requires time and space proportional to $n^2$, it becomes impractical when $n$ is very large. Of course we may not really want to use binary search trees for large $n$, in view of the other search techniques to be discussed later in this chapter; but let's assume anyway that we want to find an optimum or nearly optimum tree when $n$ is large.

We have seen that the idea of inserting the keys in order of decreasing frequency can tend to make a fairly good tree, on the average; but it can also be very bad (see exercise 20), and it is not usually very near the optimum, since it makes no use of the $q_j$ weights. Another approach is to choose the root $k$ so that the resulting maximum subtree weight, $\max\bigl(w(0, k - 1), w(k, n)\bigr)$, is as small as possible. This approach can also be fairly poor, because it may choose a node with very small $p_k$ to be the root; however, Theorem M below shows that the resulting tree will not be extremely far from the optimum.

<!-- [Vol. 3 | Book Page 442 | PDF Page 453] -->
<a id="page-442"></a>

![Fig. 17. Behavior of the cost as a function of the root, k.](../../assets/vol3/fig_06_17_cost_vs_root.png)

A more satisfactory procedure can be obtained by combining these two methods, as suggested by W. A. Walker and C. C. Gotlieb [*Graph Theory and Computing* (Academic Press, 1972), 303–323]: Try to equalize the left-hand and right-hand weights, but be prepared to move the root a few steps to the left or right to find a node with relatively large $p_k$. Figure 17 shows why this method is reasonable: If we plot $c(0, k - 1) + c(k, n)$ as a function of $k$, for the KWIC data of Fig. 15, we see that the result is quite sensitive to the magnitude of $p_k$.

A top-down method such as this can be used for large $n$ to choose the root and then to work on the left and the right subtrees. When we get down to a sufficiently small subtree we can apply Algorithm K. The resulting method yields fairly good trees (reportedly within $2$ or $3$ percent of the optimum), and it requires only $O(n)$ units of space, $O(n \log n)$ units of time. In fact, M. Fredman has shown that $O(n)$ units of time suffice, if suitable data structures are used [*STOC* **7** (1975), 240–244]; see K. Mehlhorn, *Data Structures and Algorithms* **1** (Springer, 1984), Section 4.2.

**Optimum trees and entropy.** The minimum cost is closely related to a mathematical concept called *entropy*, which was introduced by Claude Shannon in his seminal work on information theory [*Bell System Tech. J.* **27** (1948), 379–423, 623–656]. If $p_1, p_2, \ldots, p_n$ are probabilities with $p_1 + p_2 + \cdots + p_n = 1$, we define the entropy $H(p_1, p_2, \ldots, p_n)$ by the formula

$$H(p_1, p_2, \ldots, p_n) = \sum_{k=1}^n p_k \lg \frac{1}{p_k}. \tag{18}$$

Intuitively, if $n$ events are possible and the $k$th event occurs with probability $p_k$, we can imagine that we have received $\lg(1/p_k)$ bits of information when the $k$th

<!-- [Vol. 3 | Book Page 443 | PDF Page 454] -->
<a id="page-443"></a>

event has occurred. (An event of probability $\frac{1}{32}$ gives $5$ bits of information, etc.) Then $H(p_1, p_2, \ldots, p_n)$ is the expected number of bits of information in a random event. If $p_k = 0$, we define $p_k \lg(1/p_k) = 0$, because

$$\lim_{\epsilon \to 0+} \epsilon \lg \frac{1}{\epsilon} = \lim_{m \to \infty} \frac{1}{m}\lg m = 0.$$

This convention allows us to use $(18)$ when some of the probabilities are zero.

The function $x \lg(1/x)$ is concave; that is, its second derivative, $-1/(x \ln 2)$, is negative. Therefore the maximum value of $H(p_1, p_2, \ldots, p_n)$ occurs when $p_1 = p_2 = \cdots = p_n = 1/n$, namely

$$H\left(\frac{1}{n}, \frac{1}{n}, \ldots, \frac{1}{n}\right) = \lg n. \tag{19}$$

In general, if we specify $p_1, \ldots, p_{n-k}$ but allow the other probabilities $p_{n-k+1}, \ldots, p_n$ to vary, we have

$$\begin{aligned}
H(p_1, \ldots, p_{n-k}, p_{n-k+1}, \ldots, p_n) &\le H\left(p_1, \ldots, p_{n-k}, \frac{q}{k}, \ldots, \frac{q}{k}\right) \\
&= H(p_1, \ldots, p_{n-k}, q) + q \lg k, \tag{20} \\
H(p_1, \ldots, p_{n-k}, p_{n-k+1}, \ldots, p_n) &\ge H(p_1, \ldots, p_{n-k}, q, 0, \ldots, 0) \\
&= H(p_1, \ldots, p_{n-k}, q), \tag{21}
\end{aligned}$$

where $q = 1 - (p_1 + \cdots + p_{n-k})$.

Consider any not-necessarily-binary tree in which probabilities have been assigned to the leaves, say

![Equation (22) tree](../../assets/vol3/fig_06_02_2_eq22_tree.png)

$$\tag{22}$$

Here $p_k$ represents the probability that a search procedure will end at leaf $\boxed{k}$. Then the branching at each internal (nonleaf) node corresponds to a local probability distribution based on the sums of leaf probabilities below each branch. For example, at node $\textcircled{$A$}$ the first, second, and third branches are taken with the respective probabilities

$$(p_1 + p_2 + p_3 + p_4,\ p_5,\ p_6 + p_7 + p_8 + p_9),$$

and at node $\textcircled{$B$}$ the probabilities are

$$(p_1, p_2, p_3 + p_4)/(p_1 + p_2 + p_3 + p_4).$$

<!-- [Vol. 3 | Book Page 444 | PDF Page 455] -->
<a id="page-444"></a>

Let us say that each internal node has the entropy of its local probability distribution; thus

$$\begin{aligned}
H(A) &= (p_1 + p_2 + p_3 + p_4)\lg \frac{1}{p_1 + p_2 + p_3 + p_4} \\
&\quad + p_5 \lg \frac{1}{p_5} + (p_6 + p_7 + p_8 + p_9)\lg \frac{1}{p_6 + p_7 + p_8 + p_9}, \\
H(B) &= \frac{p_1}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_1} + \frac{p_2}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_2} \\
&\quad + \frac{p_3 + p_4}{p_1 + p_2 + p_3 + p_4}\lg \frac{p_1 + p_2 + p_3 + p_4}{p_3 + p_4}, \\
H(C) &= \frac{p_2}{p_2}\lg \frac{p_2}{p_2}, \\
H(D) &= \frac{p_3}{p_3 + p_4}\lg \frac{p_3 + p_4}{p_3} + \frac{p_4}{p_3 + p_4}\lg \frac{p_3 + p_4}{p_4}, \\
H(E) &= \frac{p_6}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_6} + \frac{p_7}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_7} \\
&\quad + \frac{p_8}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_8} + \frac{p_9}{p_6 + p_7 + p_8 + p_9}\lg \frac{p_6 + p_7 + p_8 + p_9}{p_9}.
\end{aligned}$$

**Lemma E.** *The sum of $p(\alpha)H(\alpha)$ over all internal nodes $\alpha$ of a tree, where $p(\alpha)$ is the probability of reaching node $\alpha$ and $H(\alpha)$ is the entropy of $\alpha$, equals the entropy of the probability distribution on the leaves.*

*Proof.* It is easy to establish this identity by induction from bottom to top. For example, we have

$$\begin{aligned}
H(A) + (p_1 + p_2 + p_3 + p_4)H(B) &+ p_2 H(C) + (p_3 + p_4)H(D) + (p_6 + p_7 + p_8 + p_9)H(E) \\
&= p_1 \lg \frac{1}{p_1} + p_2 \lg \frac{1}{p_2} + \cdots + p_9 \lg \frac{1}{p_9}
\end{aligned}$$

with respect to the formulas above; all terms involving $\lg(p_1 + p_2 + p_3 + p_4)$, $\lg(p_3 + p_4)$, and $\lg(p_6 + p_7 + p_8 + p_9)$ cancel out. $\blacksquare$

As a consequence of Lemma E, we can use entropy to establish a convenient lower bound on the cost of any binary tree.

**Theorem B.** *Let $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ be nonnegative weights as in Algorithm K, normalized so that $p_1 + \cdots + p_n + q_0 + \cdots + q_n = 1$, and let $P = p_1 + \cdots + p_n$ be the probability of a successful search. Let*

$$H = H(p_1, \ldots, p_n, q_0, \ldots, q_n)$$

*be the entropy of the corresponding probability distribution, and let $C$ be the minimum cost, $(14)$. Then if $H \ge 2P/e$ we have*

$$C \ge H - P \lg \frac{eH}{2P}. \tag{23}$$

<!-- [Vol. 3 | Book Page 445 | PDF Page 456] -->
<a id="page-445"></a>

*Proof.* Take a binary tree of cost $C$ and assign the probabilities $q_k$ to its leaves. Also add a middle branch below each internal node, leading to a new leaf that has probability $p_k$. Then $C = \sum p(\alpha)$, summed over the internal nodes $\alpha$ of the resulting ternary tree, and $H = \sum p(\alpha)H(\alpha)$ by Lemma E.

The entropy $H(\alpha)$ corresponds to a three-way distribution, where one of the probabilities is $p_j / p(\alpha)$ if $\alpha$ is internal node $\textcircled{$j$}$. Exercise 35 proves that

$$H(p, q, r) \le p \lg x + 1 + \lg\left(1 + \frac{1}{2x}\right) \tag{24}$$

for all $x > 0$, whenever $p + q + r = 1$. Therefore we have the inequality

$$H = \sum_\alpha p(\alpha)H(\alpha) \le \sum_{j=1}^n p_j \lg x + \left(1 + \lg\left(1 + \frac{1}{2x}\right)\right)C$$

for all positive $x$. Choosing $2x = H/P$ now leads to the desired result, since

$$\begin{aligned}
C &\ge \frac{1}{1 + \lg(1 + P/H)}\left(H - P \lg \frac{H}{2P}\right) \\
&= \frac{1}{1 + \lg(1 + P/H)}(H + P \lg e) - \frac{P}{1 + \lg(1 + P/H)}\lg \frac{eH}{2P} \\
&\ge H - P \lg \frac{eH}{2P},
\end{aligned}$$

because $\lg(1 + y) \le y \lg e$ for all $y > 0$. $\blacksquare$

Eq. $(23)$ does not necessarily hold when the entropy is extremely low. But the restriction to cases where $H \ge 2P/e$ is not severe, since the value of $H$ is usually near $\lg n$; see exercise 37. Notice that the proof doesn't actually use the left-to-right order of the nodes; the lower bound $(23)$ holds for any binary search tree that has internal node probabilities $p_j$ and external node probabilities $q_k$ in any order.

Entropy calculations also yield an upper bound that is not too far from $(23)$, even when we do stick to the left-to-right order:

**Theorem M.** *Under the assumptions of Theorem B, we also have*

$$C < H + 2 - P. \tag{25}$$

*Proof.* Form the $n + 1$ sums $s_0 = \frac{1}{2}q_0$, $s_1 = q_0 + p_1 + \frac{1}{2}q_1$, $s_2 = q_0 + p_1 + q_1 + p_2 + \frac{1}{2}q_2$, $\ldots$, $s_n = q_0 + p_1 + \cdots + q_{n-1} + p_n + \frac{1}{2}q_n$; we may assume that $s_0 < s_1 < \cdots < s_n$ (see exercise 38). Express each $s_k$ as a binary fraction, writing $s_n = (.111\ldots)_2$ if $s_n = 1$. Then let the string $\sigma_k$ be the leading bits of $s_k$, retaining just enough bits to distinguish $s_k$ from $s_j$ for $j \ne k$. For example, we might have $n = 3$ and

$$\begin{aligned}
s_0 &= (.0000001)_2 & \qquad \sigma_0 &= 00000 \\
s_1 &= (.0000101)_2 & \qquad \sigma_1 &= 00001 \\
s_2 &= (.0001011)_2 & \qquad \sigma_2 &= 0001 \\
s_3 &= (.1100000)_2 & \qquad \sigma_3 &= 1
\end{aligned}$$

<!-- [Vol. 3 | Book Page 446 | PDF Page 457] -->
<a id="page-446"></a>

Construct a binary tree with $n + 1$ leaves, in such a way that $\sigma_k$ corresponds to the path from the root to $\boxed{k}$ for $0 \le k \le n$, where `$0$' denotes a left branch and `$1$' denotes a right branch. Also, if $\sigma_{k-1}$ has the form $\alpha_k 0 \beta_k$ and $\sigma_k$ has the form $\alpha_k 1 \gamma_k$ for some $\alpha_k$, $\beta_k$, and $\gamma_k$, let the internal node $\textcircled{$k$}$ correspond to the path $\alpha_k$. Thus we would have

![Theorem M binary tree](../../assets/vol3/fig_06_02_2_thm_m_tree.png)

in the example above. There may be some internal nodes that are still nameless; replace each of them by their one and only child. The cost of the resulting tree is at most $\sum_{k=1}^n p_k(|\alpha_k| + 1) + \sum_{k=0}^n q_k|\sigma_k|$.

We have

$$p_k \le \tfrac{1}{2}q_{k-1} + p_k + \tfrac{1}{2}q_k = s_k - s_{k-1} \le 2^{-|\alpha_k|}, \tag{26}$$

because $s_k \le (.\alpha_k)_2 + 2^{-|\alpha_k|}$ and $s_{k-1} \ge (.\alpha_k)_2$. Furthermore, if $q_k \ge 2^{-t}$ we have $s_k \ge s_{k-1} + 2^{-t-1}$ and $s_{k+1} \ge s_k + 2^{-t-1}$, hence $|\sigma_k| \le t + 1$. It follows that $q_k < 2^{-|\sigma_k|+2}$, and we have constructed a binary tree of cost

$$\begin{aligned}
\le \sum_{k=1}^n p_k(1 + |\alpha_k|) + \sum_{k=0}^n q_k|\sigma_k| &\le \sum_{k=1}^n p_k\left(1 + \lg \frac{1}{p_k}\right) + \sum_{k=0}^n q_k\left(2 + \lg \frac{1}{q_k}\right) \\
&= P + 2(1 - P) + H = H + 2 - P. \quad \blacksquare
\end{aligned}$$

In the KWIC indexing application of Fig. 15, we have $P = 1304/3288 \approx 0.39659$, and $H(p_1, \ldots, p_{35}, q_0, \ldots, q_{35}) \approx 5.00635$. Therefore Theorem B tells us that $C \ge 3.3800$, and Theorem M tells us that $C < 6.6098$.

**\*The Garsia–Wachs algorithm.** An amazing improvement on Algorithm K is possible in the special case that $p_1 = \cdots = p_n = 0$. This case, in which only the leaf probabilities $(q_0, q_1, \ldots, q_n)$ are relevant, is especially important because it arises in a several significant applications. Let us therefore assume in the remainder of this section that the probabilities $p_j$ are zero. Notice that Theorems B and M reduce to the inequalities

$$H(q_0, q_1, \ldots, q_n) \le C(q_0, q_1, \ldots, q_n) < H(q_0, q_1, \ldots, q_n) + 2 \tag{27}$$

in this case; and the cost function $(14)$ simplifies to

$$C = \sum_{k=0}^n q_k l_k, \qquad l_k = \text{the level of }\boxed{k}. \tag{28}$$

The key property that makes a simpler algorithm possible is the following observation:

<!-- [Vol. 3 | Book Page 447 | PDF Page 458] -->
<a id="page-447"></a>

**Lemma W.** *If $q_{k-1} > q_{k+1}$ then $l_k \le l_{k+1}$ in every optimum tree. If $q_{k-1} = q_{k+1}$ then $l_k \le l_{k+1}$ in some optimum tree.*

*Proof.* Suppose $q_{k-1} \ge q_{k+1}$ and consider a tree in which $l_k > l_{k+1}$. Then $\boxed{k}$ must be a right child, and its left sibling $L$ is a subtree of cost $c \ge q_{k-1}$. Replace the parent of $\boxed{k}$ by $L$; replace $\boxed{k{+}1}$ by a node whose children are $\boxed{k}$ and $\boxed{k{+}1}$. This changes the overall cost by $-c - q_k(l_k - l_{k+1} - 1) + q_{k+1} \le q_{k+1} - q_{k-1}$. So the given tree was not optimum if $q_{k-1} > q_{k+1}$, and it has been transformed into another optimum tree if $q_{k-1} = q_{k+1}$. In the latter case a sequence of such transformations will make $l_k \le l_{k+1}$. $\blacksquare$

A deeper analysis of the structure tells us considerably more.

**Lemma X.** *Suppose $j$ and $k$ are indices such that $j < k$ and we have*
- i) $q_{i-1} > q_{i+1}$ *for $1 \le i < k$;*
- ii) $q_{k-1} \le q_{k+1}$;
- iii) $q_i < q_{k-1} + q_k$ *for $j \le i < k - 1$; and*
- iv) $q_{j-1} \ge q_{k-1} + q_k$.

*Then there is an optimum tree in which $l_{k-1} = l_k$ and either*
- a) $l_j = l_k - 1$, *or*
- b) $l_j = l_k$ *and $\boxed{j}$ is a left child.*

*Proof.* By reversing left and right in Lemma W, we see that (ii) implies the existence of an optimum tree in which $l_{k-1} \ge l_k$. But Lemma W and (i) also imply that $l_1 \le l_2 \le \cdots \le l_k$. Therefore $l_{k-1} = l_k$.

Suppose $l_s < l_k - 1 \le l_{s+1}$ for some $s$ with $j \le s < k$. Let $t$ be the smallest index $< k$ such that $l_t = l_k$. Then $l_{s+1} = \cdots = l_{t-1} = l_k - 1$, and $\boxed{s{+}1}$ is a left child; hence $t - s$ is odd, and node $\boxed{i}$ is a left child for $i = s + 1, s + 3, \ldots, t$. Replace the parent of $\boxed{t}$ by $\boxed{t{+}1}$; replace $\boxed{i}$ by $\boxed{i{+}1}$ for $s < i < t$; and replace the external node $\boxed{s}$ by an internal node whose children are $\boxed{s}$ and $\boxed{s{+}1}$. This changes the cost by $\le q_s - q_t - q_{t+1} \le q_s - q_{k-1} - q_k$, so it is an improvement if $q_s < q_{k-1} + q_k$. Therefore, by (iii), $l_j \ge l_k - 1$.

We still have not used hypothesis (iv). If $l_j = l_k$ and $\boxed{j}$ is not a left child, $\boxed{j}$ must be the right sibling of $\boxed{j{+}1}$. Replace their parent by $\boxed{j{+}1}$; then replace leaf $\boxed{i}$ by $\boxed{i{+}1}$ for $j < i < k$; and replace the external node $\boxed{k}$ by an internal node whose children are $\boxed{k{+}1}$ and $\boxed{k}$. This changes the cost by $-q_{j-1} + q_{k-1} + q_k \le 0$, so we obtain an optimum tree satisfying (b). $\blacksquare$

**Lemma Y.** *Let $j$ and $k$ be as in Lemma X, and consider the modified probabilities $(q'_0, \ldots, q'_{n-1}) = (q_0, \ldots, q_{j-1}, q_{k-1} + q_k, q_j, \ldots, q_{k-2}, q_{k+1}, \ldots, q_n)$ obtained by removing $q_{k-1}$ and $q_k$ and inserting $q_{k-1} + q_k$ after $q_{j-1}$. Then*

$$C(q'_0, \ldots, q'_{n-1}) \le (q_{k-1} + q_k) + C(q_0, \ldots, q_n). \tag{29}$$

*Proof.* It suffices to show that any optimum tree for $(q_0, \ldots, q_n)$ can be transformed into a tree of the same cost in which $\boxed{k{-}1}$ and $\boxed{k}$ are siblings and the leaves appear in permuted order

$$\boxed{0}\quad\boxed{j{-}1}\quad\boxed{k{-}1}\quad\boxed{k}\quad\boxed{j}\quad\ldots\quad\boxed{k{-}2}\quad\boxed{k{+}1}\quad\ldots\quad\boxed{n}. \tag{30}$$

<!-- [Vol. 3 | Book Page 448 | PDF Page 459] -->
<a id="page-448"></a>

![Fig. 18. The Garsia-Wachs algorithm applied to alphabetic frequency data: Phases 1 and 2.](../../assets/vol3/fig_06_18_garsia_wachs_phases_1_2.png)

<!-- [Vol. 3 | Book Page 449 | PDF Page 460] -->
<a id="page-449"></a>

We start with the tree constructed in Lemma X. If it is of type (b), we simply rename the leaves, sliding $\boxed{k{-}1}$ and $\boxed{k}$ to the left by $k - 1 - j$ places. If it is of type (a), suppose $l_{s-1} = l_k - 1$ and $l_s = l_k$; we proceed as follows: First slide $\boxed{k{-}1}$ and $\boxed{k}$ left by $k - 1 - s$ places; then replace their (new) parent by $\boxed{k{-}2}$; finally replace $\boxed{j}$ by a node whose children are $\boxed{k{-}1}$ and $\boxed{k}$, and replace node $\boxed{i}$ by $\boxed{i{-}1}$ for $j < i < k - 1$. $\blacksquare$

**Lemma Z.** *Under the hypotheses of Lemma Y, equality holds in $(29)$.*

*Proof.* Every tree for $(q'_0, \ldots, q'_{n-1})$ corresponds to a tree with leaves $(30)$ in which the two out-of-order leaf nodes $\boxed{k{-}1}$ and $\boxed{k}$ are siblings. Let internal node $\textcircled{$x$}$ be their parent. We want to show that any optimum tree of that type can be converted to a tree of the same cost in which the leaves appear in normal order $\boxed{0}\ \ldots\ \boxed{n}$.

There is nothing to prove if $j = k - 1$. Otherwise we have $q'_{i-1} > q'_{i+1}$ for $j \le i < k - 1$, because $q_{j-1} \ge q_{k-1} + q_k > q_j$. Therefore by Lemma W we have $l_x \le l_j \le \cdots \le l_{k-2}$, where $l_x$ is the level of $\textcircled{$x$}$ and $l_i$ is the level of $\boxed{i}$ for $j \le i < k - 1$. If $l_x = l_{k-2}$, we simply slide node $\textcircled{$x$}$ to the right, replacing the sequence $\textcircled{$x$}\ \boxed{j}\ \ldots\ \boxed{k{-}2}$ by $\boxed{j}\ \ldots\ \boxed{k{-}2}\ \textcircled{$x$}$; this straightens out the leaves as desired.

Otherwise suppose $l_s = l_x$ and $l_{s+1} > l_x$. We first replace $\textcircled{$x$}\ \boxed{j}\ \ldots\ \boxed{s}$ by $\boxed{j}\ \ldots\ \boxed{s}\ \textcircled{$x$}$; this makes $l \le l_{s+1} \le \cdots \le l_{k-2}$, where $l = l_x + 1$ is the common level of nodes $\boxed{k{-}1}$ and $\boxed{k}$. Finally replace nodes

$$\boxed{k{-}1}\quad\boxed{k}\quad\boxed{s{+}1}\quad\ldots\quad\boxed{k{-}2}$$

by the cyclically shifted sequence

$$\boxed{s{+}1}\quad\ldots\quad\boxed{k{-}2}\quad\boxed{k{-}1}\quad\boxed{k}.$$

Exercise 40 proves that this decreases the cost, unless $l_{k-2} = l$. But the cost cannot decrease, because of Lemma Y. Therefore $l_{k-2} = l$, and the proof is complete. $\blacksquare$

These lemmas show that the problem for $n + 1$ weights $q_0, q_1, \ldots, q_n$ can be reduced to an $n$-weight problem: We first find the smallest index $k$ with $q_{k-1} \le q_{k+1}$; then we find the largest $j < k$ with $q_{j-1} \ge q_{k-1} + q_k$; then we remove $q_{k-1}$ and $q_k$ from the list, and insert the sum $q_{k-1} + q_k$ just after $q_{j-1}$. In the special cases $j = 0$ or $k = n$, the proofs show that we should proceed as if infinite weights $q_{-1}$ and $q_{n+1}$ were present at the left and right. The proofs also show that any optimum tree $T'$ that is obtained from the new weights $(q'_0, \ldots, q'_{n-1})$ can be rearranged into a tree $T$ that has the original weights $(q_0, \ldots, q_n)$ in the correct left-to-right order; moreover, each weight will appear at the same level in both $T$ and $T'$.

For example, Fig. 18 illustrates the construction when the weights $q_k$ are the relative frequencies of the characters $\textvisiblespace, \texttt{A}, \texttt{B}, \ldots, \texttt{Z}$ in English text. The first few weights are

$$186,\ 64,\ 13,\ 22,\ 32,\ 103,\ \ldots$$

<!-- [Vol. 3 | Book Page 450 | PDF Page 461] -->
<a id="page-450"></a>

![Fig. 19. The Garsia-Wachs algorithm applied to alphabetic frequency data: Phase 3.](../../assets/vol3/fig_06_19_garsia_wachs_phase_3.png)

<!-- [Vol. 3 | Book Page 451 | PDF Page 462] -->
<a id="page-451"></a>

and we have $186 > 13$, $64 > 22$, $13 \le 32$; therefore we replace "$13, 22$" by $35$. In the new sequence

$$186,\ 64,\ 35,\ 32,\ 103,\ \ldots$$

we replace "$35, 32$" by $67$ and slide $67$ to the left of $64$, obtaining

$$186,\ 67,\ 64,\ 103,\ \ldots\,.$$

Then "$67, 64$" becomes $131$, and we begin to examine the weights that follow $103$. After the $27$ original weights have been combined into the single weight $1000$, the history of successive combinations specifies a binary tree whose weighted path length is the solution to the original problem.

But the leaves of the tree in Fig. 18 are not at all in the correct order, because they get tangled up when we slide $q_{k-1} + q_k$ to the left (see exercise 41). Still, the proof of Lemma Z guarantees that there is a tree whose leaves are in the correct order and on exactly the same levels as in the tangled tree. This untangled tree, Fig. 19, is therefore optimum; it is the binary tree output by the Garsia–Wachs algorithm.

**Algorithm G** (*Garsia–Wachs algorithm for optimum binary trees*). Given a sequence of nonnegative weights $w_0, w_1, \ldots, w_n$, this algorithm constructs a binary tree with $n$ internal nodes for which $\sum_{k=0}^n w_k l_k$ is minimum, where $l_k$ is the distance of external node $\boxed{k}$ from the root. It uses an array of $2n + 2$ nodes whose addresses are $\text{X}_k$ for $0 \le k \le 2n + 1$; each node has four fields called `WT`, `LLINK`, `RLINK`, and `LEVEL`. The leaves of the constructed tree will be nodes $\text{X}_0 \ldots \text{X}_n$; the internal nodes will be $\text{X}_{n+1} \ldots \text{X}_{2n}$; the root will be $\text{X}_{2n}$; and $\text{X}_{2n+1}$ is used as a temporary sentinel. The algorithm also maintains a working array of pointers $\text{P}_0, \text{P}_1, \ldots, \text{P}_t$, where $t \le n + 1$.

- **G1.** [Begin phase 1.] Set $\text{WT}(\text{X}_k) \leftarrow w_k$ and $\text{LLINK}(\text{X}_k) \leftarrow \text{RLINK}(\text{X}_k) \leftarrow \Lambda$ for $0 \le k \le n$. Also set $\text{P}_0 \leftarrow \text{X}_{2n+1}$, $\text{WT}(\text{P}_0) \leftarrow \infty$, $\text{P}_1 \leftarrow \text{X}_0$, $t \leftarrow 1$, $m \leftarrow n$. Then perform step G2 for $j = 1, 2, \ldots, n$, and go to G3.
- **G2.** [Absorb $w_j$.] (At this point we have the basic condition

$$\text{WT}(\text{P}_{i-1}) > \text{WT}(\text{P}_{i+1}) \qquad \text{for } 1 \le i < t; \tag{31}$$

in other words, the weights in the working array are "2-descending.") Perform Subroutine C below, zero or more times, until $\text{WT}(\text{P}_{t-1}) > w_j$. Then set $t \leftarrow t + 1$ and $\text{P}_t \leftarrow \text{X}_j$.
- **G3.** [Finish phase 1.] Perform Subroutine C zero or more times, until $t = 1$.
- **G4.** [Do phase 2.] (Now $\text{P}_1 = \text{X}_{2n}$ is the root of a binary tree, and $\text{WT}(\text{P}_1) = w_0 + \cdots + w_n$.) Set $l_k$ to the distance of node $\text{X}_k$ from node $\text{P}_1$, for $0 \le k \le n$. (See exercise 43. An example is shown in Fig. 18, where level numbers appear at the right of each node.)
- **G5.** [Do phase 3.] By changing the links of $\text{X}_{n+1}, \ldots, \text{X}_{2n}$, construct a new binary tree having the same level numbers $l_k$, but with the leaf nodes in symmetric order $\text{X}_0, \ldots, \text{X}_n$. (See exercise 44; an example appears in Fig. 19.) $\blacksquare$

<!-- [Vol. 3 | Book Page 452 | PDF Page 463] -->
<a id="page-452"></a>

**Subroutine C** (*Combination*). This subroutine is the heart of the Garsia–Wachs algorithm. It combines two weights, shifts them left as appropriate, and maintains the 2-descending condition $(31)$.

- **C1.** [Initialize.] Set $k \leftarrow t$.
- **C2.** [Create a new node.] (At this point we have $k \ge 2$.) Set $m \leftarrow m + 1$, $\text{LLINK}(\text{X}_m) \leftarrow \text{P}_{k-1}$, $\text{RLINK}(\text{X}_m) \leftarrow \text{P}_k$, $\text{WT}(\text{X}_m) \leftarrow \text{WT}(\text{P}_{k-1}) + \text{WT}(\text{P}_k)$.
- **C3.** [Shift the following nodes left.] Set $t \leftarrow t - 1$, then $\text{P}_{j+1} \leftarrow \text{P}_j$ for $k \le j \le t$.
- **C4.** [Shift the preceding nodes right.] Set $j \leftarrow k - 2$; then while $\text{WT}(\text{P}_j) < \text{WT}(\text{X}_m)$ set $\text{P}_{j+1} \leftarrow \text{P}_j$ and $j \leftarrow j - 1$.
- **C5.** [Insert the new node.] Set $\text{P}_{j+1} \leftarrow \text{X}_m$.
- **C6.** [Done?] If $j > 0$ and $\text{WT}(\text{P}_{j-1}) \le \text{WT}(\text{X}_m)$, set $k \leftarrow j$ and return to C2. $\blacksquare$

As stated, Subroutine C might need $\Omega(n)$ steps to create and insert a new node, because it uses sequential memory instead of linked lists. Therefore the total running time of Algorithm G might be $\Omega(n^2)$. But more elaborate data structures can be used to guarantee that phase 1 will require at most $O(n \log n)$ steps (see exercise 45). Phases 2 and 3 need only $O(n)$ steps.

Kleitman and Saks [*SIAM J. Algeb. Discr. Methods* **2** (1981), 142–146] proved that the optimum weighted path length never exceeds the value of the optimum weighted path length that occurs when the $q$'s have been rearranged in "sawtooth order":

$$q_0 \le q_2 \le q_4 \le \cdots \le q_{2\lfloor n/2\rfloor} \le q_{2\lceil n/2\rceil - 1} \le \cdots \le q_3 \le q_1\,. \tag{32}$$

(This is the inverse of the organ-pipe order discussed in exercise 6.1–18.) In the latter case the Garsia–Wachs algorithm essentially reduces to Huffman's algorithm on the weights $q_0 + q_1, q_2 + q_3, \ldots$, because the weights in the working array will actually be nonincreasing (not merely "2-descending" as in $(31)$). Therefore we can improve the upper bound of Theorem M without knowing the order of the weights.

The optimum binary tree in Fig. 19 has an important application to coding theory as well as to searching: Using $0$ to stand for a left branch in the tree and $1$ to stand for a right branch, we obtain the following variable-length codewords:

$$\begin{array}{l@{\ \ }l@{\qquad\qquad}l@{\ \ }l@{\qquad\qquad}l@{\ \ }l}
\textvisiblespace & \texttt{00} & \texttt{I} & \texttt{1000} & \texttt{R} & \texttt{11001} \\
\texttt{A} & \texttt{0100} & \texttt{J} & \texttt{1001000} & \texttt{S} & \texttt{1101} \\
\texttt{B} & \texttt{010100} & \texttt{K} & \texttt{1001001} & \texttt{T} & \texttt{1110} \\
\texttt{C} & \texttt{010101} & \texttt{L} & \texttt{100101} & \texttt{U} & \texttt{111100} \\
\texttt{D} & \texttt{01011} & \texttt{M} & \texttt{10011} & \texttt{V} & \texttt{111101} \\
\texttt{E} & \texttt{0110} & \texttt{N} & \texttt{1010} & \texttt{W} & \texttt{111110} \\
\texttt{F} & \texttt{011100} & \texttt{O} & \texttt{1011} & \texttt{X} & \texttt{11111100} \\
\texttt{G} & \texttt{011101} & \texttt{P} & \texttt{110000} & \texttt{Y} & \texttt{11111101} \\
\texttt{H} & \texttt{01111} & \texttt{Q} & \texttt{110001} & \texttt{Z} & \texttt{1111111}
\end{array} \tag{33}$$

<!-- [Vol. 3 | Book Page 453 | PDF Page 464] -->
<a id="page-453"></a>

Thus a message like "`RIGHT ON`" would be encoded by the string

$$\texttt{1100110000111010111111100010111010}.$$

Decoding from left to right is easy, in spite of the variable length of the codewords, because the tree structure tells us when one codeword ends and another begins. This method of coding preserves the alphabetical order of messages, and it uses an average of about $4.2$ bits per letter. Thus the code could be used to compress data files, without destroying lexicographic order of alphabetic information. (The figure of $4.2$ bits per letter is minimum over all binary tree codes, although it could be reduced to $4.1$ bits per letter if we disregarded the alphabetic ordering constraint. A further reduction, preserving alphabetic order, could be achieved if pairs of letters instead of single letters were encoded.)

**History and bibliography.** The tree search methods of this section were discovered independently by several people during the 1950s. In an unpublished memorandum dated August 1952, A. I. Dumey described a primitive form of tree insertion in the following way:

> Consider a drum with $2^n$ item storages in it, each having a binary address.
> Follow this program:
> 1. Read in the first item and store it in address $2^{n-1}$, i.e., at the halfway storage place.
> 2. Read in the next item. Compare it with the first.
> 3. If it is larger, put it in address $2^{n-1} + 2^{n-2}$. It it is smaller, put it at $2^{n-2}$. $\ldots$

Another early form of tree insertion was introduced by D. J. Wheeler, who actually allowed multiway branching similar to what we shall discuss in Section 6.2.4; and a binary tree insertion technique was devised by C. M. Berners-Lee [see *Comp. J.* **2** (1959), 5].

The first published descriptions of tree insertion were by P. F. Windley [*Comp. J.* **3** (1960), 84–88], A. D. Booth and A. J. T. Colin [*Information and Control* **3** (1960), 327–334], and Thomas N. Hibbard [*JACM* **9** (1962), 13–28]. Each of these authors seems to have developed the method independently of the others, and each paper derived the average number of comparisons $(6)$ in a different way. The individual authors also went on to treat different aspects of the algorithm: Windley gave a detailed discussion of tree insertion sorting; Booth and Colin discussed the effect of preconditioning by making the first $2^n - 1$ elements form a perfectly balanced tree (see exercise 4); Hibbard introduced the idea of deletion and showed the connection between the analysis of tree insertion and the analysis of quicksort.

The idea of *optimum* binary search trees was first developed for the special case $p_1 = \cdots = p_n = 0$, in the context of alphabetic binary encodings like $(33)$. A very interesting paper by E. N. Gilbert and E. F. Moore [*Bell System Tech. J.* **38** (1959), 933–968] discussed this problem and its relation to other

<!-- [Vol. 3 | Book Page 454 | PDF Page 465] -->
<a id="page-454"></a>

coding problems. Gilbert and Moore proved Theorem M in the special case $P = 0$, and observed that an optimum tree could be constructed in $O(n^3)$ steps, using a method like Algorithm K but without making use of the monotonicity relation $(17)$. K. E. Iverson [*A Programming Language* (Wiley, 1962), 142–144] independently considered the *other* case, when all the $q$'s are zero. He suggested that an optimum tree would be obtained if the root is chosen so as to equalize the left and right subtree probabilities as much as possible; unfortunately we have seen that this idea doesn't work. D. E. Knuth [*Acta Informatica* **1** (1971), 14–25, 270] subsequently considered the case of general $p$ and $q$ weights and proved that the algorithm could be reduced to $O(n^2)$ steps; he also presented an example from a compiler application, where the keys in the tree are "reserved words" in an ALGOL-like language. T. C. Hu had been studying his own algorithm for the case $p_j = 0$ for several years; a rigorous proof of the validity of that algorithm was difficult to find because of the complexity of the problem, but he eventually obtained a proof jointly with A. C. Tucker [*SIAM J. Applied Math.* **21** (1971), 514–532]. Simplifications leading to Algorithm G were found several years later by A. M. Garsia and M. L. Wachs, *SICOMP* **6** (1977), 622–642, although their proof was still rather complicated. Lemmas W, X, Y, and Z above are due to J. H. Kingston, *J. Algorithms* **9** (1988), 129–136. See also the paper by Hu, Kleitman, and Tamaki, *SIAM J. Applied Math.* **37** (1979), 246–256, for an elementary proof of the Hu–Tucker algorithm and some generalizations to other cost functions.

Theorem B is due to Paul J. Bayer, report MIT/LCS/TM-69 (Mass. Inst. of Tech., 1975), who also proved a slightly weaker form of Theorem M. The stronger form above is due to K. Mehlhorn, *SICOMP* **6** (1977), 235–239.

### EXERCISES

**1.** $[15]$ Algorithm T has been stated only for nonempty trees. What changes should be made so that it works properly for the empty tree too?

**2.** $[20]$ Modify Algorithm T so that it works with *right-threaded* trees. (See Section 2.3.1; symmetric traversal is easier in such trees.)

► **3.** $[20]$ In Section 6.1 we found that a slight change to the sequential search Algorithm 6.1S made it faster (Algorithm 6.1Q). Can a similar trick be used to speed up Algorithm T?

**4.** $[M24]$ (A. D. Booth and A. J. T. Colin.) Given $N$ keys in random order, suppose that we use the first $2^n - 1$ to construct a perfectly balanced tree, placing $2^k$ keys on level $k$ for $0 \le k < n$; then we use Algorithm T to insert the remaining keys. What is the average number of comparisons in a successful search? [*Hint:* Modify Eq. $(2)$.]

► **5.** $[M25]$ There are $11! = 39,916,800$ different orders in which the names `CAPRICORN`, `AQUARIUS`, etc. could have been inserted into a binary search tree.
- a) How many of these arrangements will produce Fig. 10?
- b) How many of these arrangements will produce a *degenerate* tree, in which `LLINK` or `RLINK` is $\Lambda$ in each node?

**6.** $[M26]$ Let $P_{nk}$ be the number of permutations $a_1 a_2 \ldots a_n$ of $\{1, 2, \ldots, n\}$ such that, if Algorithm T is used to insert $a_1, a_2, \ldots, a_n$ successively into an initially empty

<!-- [Vol. 3 | Book Page 455 | PDF Page 466] -->
<a id="page-455"></a>

tree, exactly $k$ comparisons are made when $a_n$ is inserted. (In this problem, we will ignore the comparisons made when $a_1, \ldots, a_{n-1}$ were inserted. In the notation of the text, we have $C'_{n-1} = \bigl(\sum_k k P_{nk}\bigr)/n!$, since this is the average number of comparisons made in an unsuccessful search of a tree containing $n - 1$ elements.)
- a) Prove that $P_{(n+1)k} = 2P_{n(k-1)} + (n - 1)P_{nk}$. [*Hint:* Consider whether or not $a_{n+1}$ falls below $a_n$ in the tree.]
- b) Find a simple formula for the generating function $G_n(z) = \sum_k P_{nk} z^k$, and use your formula to express $P_{nk}$ in terms of Stirling numbers.
- c) What is the *variance* of this distribution?

**7.** $[M25]$ (S. R. Arora and W. T. Dent.) After $n$ elements have been inserted into an initially empty tree, in random order, what is the average number of comparisons needed by Algorithm T to find the $m$th largest element, given the key of that element?

**8.** $[M38]$ Let $p(n, k)$ be the probability that $k$ is the total internal path length of a tree built by Algorithm T from $n$ randomly ordered keys. (The internal path length is the number of comparisons made by tree insertion sorting as the tree is being built.)
- a) Find a recurrence relation that defines the corresponding generating function.
- b) Compute the variance of this distribution. [Several of the exercises in Section 1.2.7 may be helpful here.]

**9.** $[41]$ We have proved that tree search and insertion requires only about $2\ln N$ comparisons when the keys are inserted in random order; but in practice, the order may not be random. Make empirical studies to see how suitable tree insertion really is for symbol tables within a compiler and/or assembler. Do the identifiers used in typical large programs lead to fairly well-balanced binary search trees?

► **10.** $[22]$ (R. W. Floyd.) Perhaps we are not interested in the sorting property of Algorithm T, but we expect that the input will come in nonrandom order. Devise a way to keep tree search efficient, by making the input "appear to be" in random order.

**11.** $[20]$ What is the maximum number of times the assignment $\text{S} \leftarrow \text{LLINK(R)}$ might be performed in step D3, when deleting a node from a tree of size $N$? empirical data

**12.** $[M22]$ When making a random deletion from a random tree of $N$ items, how often does step D1 go to D4, on the average? (See the proof of Theorem H.)

► **13.** $[M23]$ If the root of a random tree is deleted by Algorithm D, is the resulting tree still random?

► **14.** $[22]$ Prove that the path length of the tree produced by Algorithm D with step $\text{D1}\frac{1}{2}$ added is never more than the path length of the tree produced without that step. Find a case where step $\text{D1}\frac{1}{2}$ actually decreases the path length.

**15.** $[23]$ Let $a_1 a_2 a_3 a_4$ be a permutation of $\{1, 2, 3, 4\}$, and let $j = 1, 2$, or $3$. Take the one-element tree with key $a_1$ and insert $a_2, a_3$ using Algorithm T; then delete $a_j$ using Algorithm D; then insert $a_4$ using Algorithm T. How many of the $4! \times 3$ possibilities produce trees of shape I, II, III, IV, V, respectively, in $(13)$?

► **16.** $[25]$ Is the deletion operation *commutative*? That is, if Algorithm D is used to delete $X$ and then $Y$, is the resulting tree the same as if Algorithm D is used to delete $Y$ and then $X$?

**17.** $[25]$ Show that if the roles of left and right are completely reversed in Algorithm D, it is easy to extend the algorithm so that it deletes a given node from a *right-threaded* tree, preserving the necessary threads. (See exercise 2.)

**18.** $[M21]$ Show that Zipf's law yields $(12)$.

<!-- [Vol. 3 | Book Page 456 | PDF Page 467] -->
<a id="page-456"></a>

**19.** $[M23]$ What is the approximate average number of comparisons, $(11)$, when the input probabilities satisfy the 80–20 law defined in Eq. 6.1–(11)?

**20.** $[M20]$ Suppose we have inserted keys into a tree in order of decreasing frequency $p_1 \ge p_2 \ge \cdots \ge p_n$. Can this tree be substantially worse than the optimum search tree?

**21.** $[M20]$ If $p, q, r$ are probabilities chosen at random, subject to the condition that $p + q + r = 1$, what are the probabilities that trees I, II, III, IV, V of $(13)$ are optimal, respectively? (Consider the relative areas of the regions in Fig. 14.)

**22.** $[M20]$ Prove that $r[i, j - 1]$ is never greater than $r[i + 1, j]$ when step K4 of Algorithm K is performed.

► **23.** $[M23]$ Find an optimum binary search tree for the case $N = 40$, with weights $p_1 = 9$, $p_2 = p_3 = \cdots = p_{40} = 1$, $q_0 = q_1 = \cdots = q_{40} = 0$. (Don't use a computer.)

**24.** $[M25]$ Given that $p_n = q_n = 0$ and that the other weights are nonnegative, prove that an optimum tree for $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ may be obtained by replacing

![Exercise 24 diagram](../../assets/vol3/fig_06_02_2_ex24.png)

in any optimum tree for $(p_1, \ldots, p_{n-1}; q_0, \ldots, q_{n-1})$.

**25.** $[M20]$ Let $A$ and $B$ be nonempty sets of real numbers, and define $A \le B$ if the following property holds:

$$(a \in A,\ b \in B,\ \text{and } b < a) \qquad \text{implies} \qquad (a \in B \text{ and } b \in A).$$

- a) Prove that this relation is transitive on nonempty sets.
- b) Prove or disprove: $A \le B$ if and only if $A \le A \cup B \le B$.

**26.** $[M22]$ Let $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ be nonnegative weights, where $p_n + q_n = x$. Prove that as $x$ varies from $0$ to $\infty$, while $(p_1, \ldots, p_{n-1}; q_0, \ldots, q_{n-1})$ are held constant, the cost $c(0, n)$ of an optimum binary search tree is a concave, continuous, piecewise linear function of $x$ with integer slopes. In other words, prove that there exist positive integers $l_0 > l_1 > \cdots > l_m$ and real constants $0 = x_0 < x_1 < \cdots < x_m < x_{m+1} = \infty$ and $y_0 < y_1 < \cdots < y_m$ such that $c(0, n) = y_h + l_h x$ when $x_h \le x \le x_{h+1}$, for $0 \le h \le m$.

**27.** $[M33]$ The object of this exercise is to prove that the sets of roots $R(i, j)$ of optimum binary search trees satisfy

$$R(i, j - 1) \le R(i, j) \le R(i + 1, j), \qquad \text{for } j - i \ge 2,$$

in terms of the relation defined in exercise 25, when the weights $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ are nonnegative. The proof is by induction on $j - i$; our task is to prove that $R(0, n - 1) \le R(0, n)$, assuming that $n \ge 2$ and that the stated relation holds for $j - i < n$. [By left-right symmetry it follows that $R(0, n) \le R(1, n)$.]
- a) Prove that $R(0, n - 1) \le R(0, n)$ if $p_n = q_n = 0$. (See exercise 24.)
- b) Let $p_n + q_n = x$. In the notation of exercise 26, let $R_h$ be the set $R(0, n)$ of optimum roots when $x_h < x < x_{h+1}$, and let $R'_h$ be the set of optimum roots when $x = x_h$. Prove that

$$R'_0 \le R_0 \le R'_1 \le R_1 \le \cdots \le R'_m \le R_m.$$

<!-- [Vol. 3 | Book Page 457 | PDF Page 468] -->
<a id="page-457"></a>

Hence by part (a) and exercise 25 we have $R(0, n - 1) \le R(0, n)$ for all $x$. [*Hint:* Consider the case $x = x_h$, and assume that both the trees

![Exercise 27(b) diagram](../../assets/vol3/fig_06_02_2_ex27b.png)

are optimum, with $s < r$ and $l \ge l'$. Use the induction hypothesis to prove that there is an optimum tree with root $\textcircled{$r$}$ such that $\boxed{n}$ is at level $l'$, and an optimum tree with root $\textcircled{$s$}$ such that $\boxed{n}$ is at level $l$.]

**28.** $[24]$ Use some macro language to define a "optimum binary search" macro, whose parameter is a nested specification of an optimum binary tree.

**29.** $[40]$ What is the *worst* possible binary search tree for the $31$ most common English words, using the frequency data of Fig. 12?

**30.** $[M34]$ Prove that the costs of optimum binary search trees satisfy the "quadrangle inequality" $c(i, j) - c(i, j - 1) \ge c(i + 1, j) - c(i + 1, j - 1)$ when $j \ge i + 2$.

**31.** $[M35]$ (K. C. Tan.) Prove that, among all possible sets of probabilities $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ with $p_1 + \cdots + p_n + q_0 + \cdots + q_n = 1$, the most expensive minimum-cost tree occurs when $p_i = 0$ for all $i$, $q_j = 0$ for all even $j$, and $q_j = 1/\lceil n/2\rceil$ for all odd $j$.

**32.** $[M25]$ Let $n + 1 = 2^m + k$, where $0 \le k \le 2^m$. There are exactly $\binom{2^m}{k}$ binary trees in which all external nodes appear on levels $m$ and $m + 1$. Show that, among all these trees, we obtain one with the minimum cost for the weights $(p_1, \ldots, p_n; q_0, \ldots, q_n)$ if we apply Algorithm K to the weights $(p_1, \ldots, p_n; M + q_0, \ldots, M + q_n)$ for sufficiently large $M$.

**33.** $[M41]$ In order to find the binary search tree that minimizes the running time of Program T, we should minimize the quantity $7C + C1$ instead of simply minimizing the number of comparisons $C$. Develop an algorithm that finds optimum binary search trees when different costs are associated with left and right branches in the tree. (Incidentally, when the right cost is twice the left cost, and the node frequencies are all equal, the Fibonacci trees turn out to be optimum; see L. E. Stanfel, *JACM* **17** (1970), 508–517. On machines that cannot make three-way comparisons at once, a program for Algorithm T will have to make two comparisons in step T2, one for equality and one for less-than; B. Sheil and V. R. Pratt have observed that these comparisons need not involve the same key, and it may well be best to have a binary tree whose internal nodes specify either an equality test *or* a less-than test but not both. This situation would be interesting to explore as an alternative to the stated problem.)

**34.** $[HM21]$ Show that the asymptotic value of the multinomial coefficient

$$\binom{N}{p_1 N,\ p_2 N,\ \ldots,\ p_n N}$$

as $N \to \infty$ is related to the entropy $H(p_1, p_2, \ldots, p_n)$.

**35.** $[HM22]$ Complete the proof of Theorem B by establishing the inequality $(24)$.

► **36.** $[HM25]$ (Claude Shannon.) Let $X$ and $Y$ be random variables with finite ranges $\{x_1, \ldots, x_m\}$ and $\{y_1, \ldots, y_n\}$, and let $p_i = \Pr(X = x_i)$, $q_j = \Pr(Y = y_j)$, $r_{ij} = \Pr(X = x_i \text{ and } Y = y_j)$. Let $H(X) = H(p_1, \ldots, p_m)$ and $H(Y) = H(q_1, \ldots, q_n)$ be the

<!-- [Vol. 3 | Book Page 458 | PDF Page 469] -->
<a id="page-458"></a>

respective entropies of the variables singly, and let $H(XY) = H(r_{11}, \ldots, r_{mn})$ be the entropy of their joint distribution. Prove that

$$H(X) \le H(XY) \le H(X) + H(Y).$$

[*Hint:* If $f$ is any concave function, we have $\operatorname{E}f(X) \le f(\operatorname{E}X)$.]

**37.** $[HM26]$ (P. J. Bayer, 1975.) Suppose $(P_1, \ldots, P_n)$ is a random probability distribution, namely a random point in the $(n - 1)$-dimensional simplex defined by $P_k \ge 0$ for $1 \le k \le n$ and $P_1 + \cdots + P_n = 1$. (Equivalently, $(P_1, \ldots, P_n)$ is a set of random *spacings*, in the sense of exercise 3.3.2–26.) What is the expected value of the entropy $H(P_1, \ldots, P_n)$?

**38.** $[M20]$ Explain why Theorem M holds in general, although we have only proved it in the case $s_0 < s_1 < s_2 < \cdots < s_n$.

► **39.** $[M25]$ Let $w_1, \ldots, w_n$ be nonnegative weights with $w_1 + \cdots + w_n = 1$. Prove that the weighted path length of the Huffman tree constructed in Section 2.3.4.5 is less than $H(w_1, \ldots, w_n) + 1$. *Hint:* See the proof of Theorem M.

**40.** $[M26]$ Complete the proof of Lemma Z.

**41.** $[21]$ Fig. 18 shows the construction of a tangled binary tree. List its leaves in left-to-right order.

**42.** $[23]$ Explain why Subroutine C preserves the 2-descending condition $(31)$.

**43.** $[20]$ Explain how to implement phase 2 of the Garsia–Wachs algorithm efficiently.

► **44.** $[25]$ Explain how to implement phase 3 of the Garsia–Wachs algorithm efficiently: Construct a binary tree, given the levels $l_0, l_1, \ldots, l_n$ of its leaves in symmetric order.

► **45.** $[30]$ Explain how to implement Subroutine C so that the total running time of the Garsia–Wachs algorithm is at most $O(n \log n)$.

**46.** $[M30]$ (C. K. Wong and Shi-Kuo Chang.) Consider a scheme whereby a binary search tree is constructed by Algorithm T, except that whenever the number of nodes reaches a number of the form $2^n - 1$ the tree is reorganized into a perfectly balanced uniform tree, with $2^k$ nodes on level $k$ for $0 \le k < n$. Prove that the total number of comparisons made while constructing such a tree is $N \lg N + O(N)$ on the average. (It is not difficult to show that the amount of time needed for the reorganizations is $O(N)$.)

**47.** $[M40]$ Generalize Theorems B and M from binary trees to $t$-ary trees. If possible, also allow the branching costs to be nonuniform as in exercise 33.

**48.** $[M47]$ Carry out a rigorous analysis of the steady state of a binary search tree subjected to random insertions and deletions.

**49.** $[HM42]$ Analyze the average height of a random binary search tree.
