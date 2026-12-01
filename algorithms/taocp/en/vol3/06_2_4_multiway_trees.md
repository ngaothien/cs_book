<!-- [Vol. 3 | Book Page 481 | PDF Page 492] -->
<a id="page-481"></a>

## 6.2.4. Multiway Trees

The tree search methods we have been discussing were developed primarily for internal searching, when we want to look at a table that is contained entirely within a computer’s high-speed internal memory. Let’s now consider the problem of *external* searching, when we want to retrieve information from a very large file that appears on direct access storage units such as disks or drums. (An introduction to disks and drums appears in Section 5.4.9.)

Tree structures lend themselves nicely to external searching, if we choose an appropriate way to represent the tree. Consider the large binary search tree shown in Fig. 29, and imagine that it has been stored in a disk file. (The `LLINK`s and `RLINK`s of the tree are now disk addresses instead of internal memory addresses.) If we search this tree in a naïve manner, simply applying the algorithms we have learned for internal tree searching, we will have to make about $\lg N$ disk accesses before our search is complete. When $N$ is a million, this means we will need $20$ or so seeks. But suppose we divide the table into $7$-node “pages,” as shown by the dotted lines in Fig. 29; if we access one page at a time, we need only about one third as many seeks, so the search goes about three times as fast!

Grouping the nodes into pages in this way essentially changes the tree from a binary tree to an octonary tree, with $8$-way branching at each page-node. If we let the pages be still larger, with $128$-way branching after each disk access, we can find any desired key in a million-entry table after looking at only three pages. We can keep the root page in the internal memory at all times, so that only two references to the disk are required even though the internal memory never needs to hold more than $254$ keys at any time.

Of course we don’t want to make the pages arbitrarily large, since the internal memory size is limited and also since it takes a long time to read a large page. For example, suppose that it takes $72.5 + 0.05m$ milliseconds to read a page that allows $m$-way branching. The internal processing time per page will

<!-- [Vol. 3 | Book Page 482 | PDF Page 493] -->
<a id="page-482"></a>

![Fig. 29. A large binary search tree can be divided into "pages."](../../assets/vol3/fig_06_29_tree_divided_into_pages.png)

be about $a + b \lg m$, where $a$ is small compared to $72.5\text{ ms}$, so the total amount of time needed for searching a large table is approximately proportional to $\lg N$ times
$$(72.5 + 0.05m) / \lg m + b.$$
This quantity achieves a minimum when $m \approx 307$; actually the minimum is very “broad” — a nearly optimum value is achieved for all $m$ between $200$ and $500$. In practice there will be a similar range of good values for $m$, based on the characteristics of particular external memory devices and on the length of the records in the table.

W. I. Landauer [*IEEE Trans.* **EC-12** (1963), 863–871] suggested building an $m$-ary tree by requiring level $l$ to become nearly full before anything is allowed to appear on level $l + 1$. This scheme requires a rather complicated rotation method, since we may have to make major changes throughout the tree just to insert a single new item; Landauer was assuming that we need to search for items in the tree much more often than we need to insert or delete them.

When a file is stored on disk, and is subject to comparatively few insertions and deletions, a three-level tree is appropriate, where the first level of branching determines what cylinder is to be used, the second level of branching determines the appropriate track on that cylinder, and the third level contains the records themselves. This method is called *indexed-sequential* file organization [see *JACM* **16** (1969), 569–571].

R. Muntz and R. Uzgalis [*Proc. Princeton Conf. on Inf. Sciences and Systems* **4** (1970), 345–349] suggested modifying the tree search and insertion method, Algorithm 6.2.2T, so that all insertions go onto nodes belonging to the same page as their parent node, whenever possible; if that page is full, a new page is started, whenever possible. If the number of pages is unlimited, and if the data arrives in random order, it can be shown that the average number of page accesses is approximately $H_N / (H_m - 1)$, only slightly more than we would obtain in the best possible $m$-ary tree. (See exercise 8.)

**B-trees.** A new approach to external searching by means of multiway tree branching was discovered in 1970 by R. Bayer and E. McCreight [*Acta Informa-*

<!-- [Vol. 3 | Book Page 483 | PDF Page 494] -->
<a id="page-483"></a>

*tica* **1** (1972), 173–189], and independently at about the same time by M. Kaufman [unpublished]. Their idea, based on a versatile new kind of data structure called a *B-tree*, makes it possible both to search and to update a large file with guaranteed efficiency, in the worst case, using comparatively simple algorithms.

A *B-tree of order $m$* is a tree that satisfies the following properties:
- i) Every node has at most $m$ children.
- ii) Every node, except for the root and the leaves, has at least $m/2$ children.
- iii) The root has at least $2$ children (unless it is a leaf).
- iv) All leaves appear on the same level, and carry no information.
- v) A nonleaf node with $k$ children contains $k - 1$ keys.

(As usual, a “leaf” is a terminal node, one with no children. Since the leaves carry no information, we may regard them as external nodes that aren’t really in the tree, so that $\Lambda$ is a pointer to a leaf.)

Figure 30 shows a $B$-tree of order $7$. Each node (except for the root and the leaves) has between $\lceil 7/2 \rceil$ and $7$ children, so it contains $3$, $4$, $5$, or $6$ keys. The root node is allowed to contain from $1$ to $6$ keys; in this case it has $2$. All of the leaves are at level $3$. Notice that (a) the keys appear in increasing order from left to right, using a natural extension of the concept of symmetric order; and (b) the number of leaves is exactly one greater than the number of keys.

$B$-trees of order $1$ or $2$ are obviously uninteresting, so we will consider only the case $m \ge 3$. The 2-3 trees defined at the close of Section 6.2.3 are equivalent to $B$-trees of order $3$. (Bayer and McCreight considered only the case that $m$ is odd; some authors consider a $B$-tree of order $m$ to be what we are calling a $B$-tree of order $2m + 1$.)

A node that contains $j$ keys and $j + 1$ pointers can be represented as

![Equation (1): B-tree node representation](../../assets/vol3/fig_06_2_4_eq01_btree_node.png)

$$\text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, K_2, \texttt{P}_2, \dots, \texttt{P}_{j-1}, K_j, \texttt{P}_j) \tag{1}$$

where $K_1 < K_2 < \dots < K_j$ and $\texttt{P}_i$ points to the subtree for keys between $K_i$ and $K_{i+1}$. Therefore searching in a $B$-tree is quite straightforward: After node (1) has been fetched into the internal memory, we search for the given argument among the keys $K_1, K_2, \dots, K_j$. (When $j$ is large, we probably do a binary search; but when $j$ is smallish, a sequential search is best.) If the search is successful, we have found the desired key; but if the search is unsuccessful because the argument lies between $K_i$ and $K_{i+1}$, we fetch the node indicated by $\texttt{P}_i$ and continue the process. The pointer $\texttt{P}_0$ is used if the argument is less than $K_1$, and $\texttt{P}_j$ is used if the argument is greater than $K_j$. If $\texttt{P}_i = \Lambda$, the search is unsuccessful.

The nice thing about $B$-trees is that insertion is also quite simple. Consider Fig. 30, for example; every leaf corresponds to a place where a new insertion might happen. If we want to insert the new key $337$, we simply change the

<!-- [Vol. 3 | Book Page 484 | PDF Page 495] -->
<a id="page-484"></a>

![Fig. 30. A B-tree of order 7, with all leaves on level 3. Every node contains 3, 4, 5, or 6 keys. The leaf that precedes key 449 has been marked A; see (8).](../../assets/vol3/fig_06_30_btree_order_7.png)

<!-- [Vol. 3 | Book Page 485 | PDF Page 496] -->
<a id="page-485"></a>

appropriate node from

![Equation (2): Inserting key 337 into a node](../../assets/vol3/fig_06_2_4_eq02_insert_337.png)

$$(\texttt{P}_0, 307, \texttt{P}_1, 313, \texttt{P}_2, 331, \texttt{P}_3, 347, \texttt{P}_4) \quad\text{to}\quad (\texttt{P}_0, 307, \texttt{P}_1, 313, \texttt{P}_2, 331, \texttt{P}'_2, 337, \texttt{P}_3, 347, \texttt{P}_4). \tag{2}$$

On the other hand, if we want to insert the new key $071$, there is no room since the corresponding node on level $2$ is already “full.” This case can be handled by splitting the node into two parts, with three keys in each part, and passing the middle key up to level $1$:

![Equation (3): Splitting a full node when inserting key 071](../../assets/vol3/fig_06_2_4_eq03_split_071.png)

$$(041, 047, 059, 067, 071, 073, 083) \quad\text{becomes}\quad (041, 047, 059) \text{ and } (071, 073, 083) \text{ with } 067 \text{ passed up.} \tag{3}$$

In general, if we want to insert a new item into a $B$-tree of order $m$, when all the leaves are at level $l$, we insert the new key into the appropriate node on level $l - 1$. If that node now contains $m$ keys, so that it has the form (1) with $j = m$, we split it into two nodes

![Equation (4): Splitting a node of m keys into two nodes](../../assets/vol3/fig_06_2_4_eq04_general_split.png)

$$\text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, \dots, K_{\lceil m/2 \rceil - 1}, \texttt{P}_{\lceil m/2 \rceil - 1}) \quad\text{and}\quad \text{NODE}(\texttt{P}') = (\texttt{P}_{\lceil m/2 \rceil}, K_{\lceil m/2 \rceil + 1}, \texttt{P}_{\lceil m/2 \rceil + 1}, \dots, K_m, \texttt{P}_m) \tag{4}$$

and insert the key $K_{\lceil m/2 \rceil}$ into the parent of the original node. (Thus the pointer $\texttt{P}$ in the parent node is replaced by the sequence $\texttt{P}, K_{\lceil m/2 \rceil}, \texttt{P}'$.) This insertion may cause the parent node to contain $m$ keys, and if so, it should be split in the same way. (Fig. 27 in the previous section illustrates the case $m = 3$.) If we need to split the root node, which has no parent, we simply create a new root node containing the single key $K_{\lceil m/2 \rceil}$; the tree gets one level taller in this case.

This insertion procedure neatly preserves all of the $B$-tree properties; in order to appreciate the full beauty of the idea, the reader should work exercise 1. The tree essentially grows up from the top, instead of down from the bottom, since it gains in height only when the root splits.

Deletion from $B$-trees is only slightly more complicated than insertion (see exercise 6).

**Upper bounds on the running time.** Let us now see how many nodes have to be accessed in the worst case, while searching in a $B$-tree of order $m$. Suppose that there are $N$ keys, and that the $N + 1$ leaves appear on level $l$. Then the number of nodes on levels $1, 2, 3, \dots$ is at least $2, 2\lceil m/2 \rceil, 2\lceil m/2 \rceil^2, \dots$; hence
$$N + 1 \ge 2\lceil m/2 \rceil^{l-1}. \tag{5}$$
In other words,
$$l \le 1 + \log_{\lceil m/2 \rceil}\!\left(\frac{N + 1}{2}\right); \tag{6}$$

<!-- [Vol. 3 | Book Page 486 | PDF Page 497] -->
<a id="page-486"></a>

this means, for example, that if $N = 1,999,998$ and $m = 199$, then $l$ is at most $3$. Since we need to access at most $l$ nodes during a search, this formula guarantees that the running time is quite small.

When a new key is being inserted, we may have to split as many as $l$ nodes. However, the average number of nodes that need to be split is much less, since the total number of splittings that occur while the entire tree is being constructed is just the total number of internal nodes in the tree, minus $l$. If there are $p$ internal nodes, there are at least $1 + (\lceil m/2 \rceil - 1)(p - 1)$ keys; hence
$$p \le 1 + \frac{N - 1}{\lceil m/2 \rceil - 1}. \tag{7}$$
It follows that the average number of times we need to split a node while building a tree of $N$ keys is less than $1/(\lceil m/2 \rceil - 1)$ split per insertion.

**Refinements and variations.** There are several ways to improve upon the basic $B$-tree structure defined above, by breaking the rules a little.

In the first place, we note that all of the pointers in the level $l - 1$ nodes are $\Lambda$, and none of the pointers in the other levels are $\Lambda$. This often represents a significant amount of wasted space, so we can save both time and space by eliminating all the $\Lambda$’s and using a different value of $m$ for all of the “bottom” nodes. This use of two different $m$’s does not foul up the insertion algorithm, since both halves of a node that is being split remain on the same level as the original node. We could in fact define a generalized $B$-tree of orders $m_1, m_2, m_3, \dots$ by requiring all nonroot nodes on level $l - k$ to have between $m_k/2$ and $m_k$ children; such a $B$-tree has different $m$’s on each level, yet the insertion algorithm still works essentially as before.

To carry the idea in the preceding paragraph even further, we might use a completely different node format in each level of the tree, and we might also store information in the leaves. Sometimes the keys form only a small part of the records in a file, and in such cases it is a mistake to store the entire records in the branch nodes near the root of the tree; this would make $m$ too small for efficient multiway branching.

We can therefore reconsider Fig. 30, imagining that all the records of the file are now stored in the leaves, and that only a few of the keys have been duplicated in the branch nodes. Under this interpretation, the leftmost leaf contains all records whose key is $\le 011$; the leaf marked $A$ contains all records whose key satisfies
$$439 < K \le 449; \tag{8}$$
and so on. Under this interpretation the leaf nodes grow and split just as the branch nodes do, except that a record is never passed up from a leaf to the next level. Thus the leaves are always at least half filled to capacity. A new key enters the nonleaf part of the tree whenever a leaf splits. If each leaf is linked to its successor in symmetric order, we gain the ability to traverse the file both sequentially and randomly in an efficient and convenient manner. This variant has become known as a $B^+$-tree.

<!-- [Vol. 3 | Book Page 487 | PDF Page 498] -->
<a id="page-487"></a>

Some calculations by S. P. Ghosh and M. E. Senko [*JACM* **16** (1969), 569–579] suggest that it might be a good idea to make the leaves fairly large, say up to about $10$ consecutive pages long. By linear interpolation in the known range of keys for each leaf, we can guess which of the $10$ pages probably contains a given search argument. If our guess is wrong, we lose time, but experiments indicate that this loss might be less than the time we save by decreasing the size of the tree.

T. H. Martin [unpublished] has pointed out that the idea underlying $B$-trees can be used also for *variable-length* keys. We need not put bounds $[m/2\,..\,m]$ on the number of children of each node; instead we can say merely that each node should be at least about half full of data. The insertion and splitting mechanism still works fine, even though the exact number of keys per node depends on whether the keys are long or short. However, the keys shouldn’t be allowed to get extremely long, or they can mess things up. (See exercise 5.)

Another important modification to the basic $B$-tree scheme is the idea of *overflow* introduced by Bayer and McCreight. The idea is to improve the insertion algorithm by resisting its temptation to split nodes so often; a local rotation is used instead. Suppose we have a node that is over-full because it contains $m$ keys and $m + 1$ pointers; instead of splitting it, we can look first at its sibling node on the right, which has say $j$ keys and $j + 1$ pointers. In the parent node there is a key $\bar{K}_f$ that separates the keys of the two siblings; schematically,

![Equation (9): Two sibling nodes separated by K_f in the parent node](../../assets/vol3/fig_06_2_4_eq09_overflow_siblings.png)

$$\text{Parent: } (\dots, \texttt{P}, \bar{K}_f, \texttt{P}', \dots); \quad \text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, \dots, K_m, \texttt{P}_m), \quad \text{NODE}(\texttt{P}') = (\texttt{P}'_0, K'_1, \texttt{P}'_1, \dots, K'_j, \texttt{P}'_j). \tag{9}$$

If $j < m - 1$, a simple rearrangement makes splitting unnecessary: We leave $\lfloor (m + j)/2 \rfloor$ keys in the left node, we replace $\bar{K}_f$ by $K_{\lfloor (m+j)/2 \rfloor + 1}$ in the parent node, and we put the $\lceil (m + j)/2 \rceil$ remaining keys (including $\bar{K}_f$) and the corresponding pointers into the right node. Thus the full node “flows over” into its sibling node. On the other hand, if the sibling node is already full ($j = m - 1$), we can split *both* of the nodes, making three nodes each about two-thirds full, containing, respectively, $\lfloor (2m - 2)/3 \rfloor$, $\lfloor (2m - 1)/3 \rfloor$, and $\lfloor 2m/3 \rfloor$ keys:

![Equation (10): Splitting two full sibling nodes into three nodes](../../assets/vol3/fig_06_2_4_eq10_three_way_split.png)

$$\text{Parent: } (\dots, \texttt{P}, K_{\lfloor (2m+1)/3 \rfloor}, \texttt{P}'', K'_{\lfloor (m-1)/3 \rfloor}, \texttt{P}', \dots). \tag{10}$$

If the original node has no right sibling, we can look at its left sibling in essentially the same way. (If the original node has both a right and a left sibling, we could even refrain from splitting off a new node unless *both* left and right siblings are full.) Finally if the original node to be split has no siblings at all, it must be

<!-- [Vol. 3 | Book Page 488 | PDF Page 499] -->
<a id="page-488"></a>

the root; we can change the definition of $B$-tree, allowing the root to contain as many as $2\lfloor (2m - 2)/3 \rfloor$ keys, so that when the root splits it produces two nodes of $\lfloor (2m - 2)/3 \rfloor$ keys each.

The effect of all the technicalities in the preceding paragraph is to produce a superior breed of tree, say a $B^*$-tree of order $m$, which can be defined as follows:
- i) Every node except the root has at most $m$ children.
- ii) Every node, except for the root and the leaves, has at least $(2m - 1)/3$ children.
- iii) The root has at least $2$ and at most $2\lfloor (2m - 2)/3 \rfloor + 1$ children.
- iv) All leaves appear on the same level.
- v) A nonleaf node with $k$ children contains $k - 1$ keys.

The important change is condition (ii), which asserts that we utilize at least two-thirds of the available space in every node. This change not only uses space more efficiently, it also makes the search process faster, since we may replace $\lceil m/2 \rceil$ by $\lceil (2m - 1)/3 \rceil$ in (6) and (7). However, the insertion process gets slower, because nodes tend to need more attention as they fill up; see B. Zhang and M. Hsu, *Acta Informatica* **26** (1989), 421–438, for an approximate analysis of the tradeoffs involved.

At the other extreme, it is sometimes better to let nodes become less than half full in a tree that changes quite frequently, especially if insertions tend to outnumber deletions. This situation has been analyzed by T. Johnson and D. Shasha, *J. Comput. Syst. Sci.* **47** (1993), 45–76.

Perhaps the reader has been skeptical of $B$-trees because the degree of the root can be as low as $2$. Why should we waste a whole disk access on merely a $2$-way decision?! A simple buffering scheme, called *least-recently-used page replacement*, overcomes this objection; we can keep several bufferloads of information in the internal memory, so that input commands can be avoided when the corresponding page is already present. Under this scheme, the algorithms for searching or insertion issue “virtual read” commands that are translated into actual input instructions only when the necessary page is not in memory; a subsequent “release” command is issued when the buffer has been read and possibly modified by the algorithm. When an actual read is required, the buffer that has least recently been released is chosen; we write out that buffer, if its contents have changed since they were read in, then we read the desired page into the chosen buffer.

Since the number of levels in the tree is generally small compared to the number of buffers, this paging scheme will ensure that the root page is always present in memory; and if the root has only $2$ or $3$ children, the first-level pages will almost surely stay there too. Any pages that might need to be split during an insertion are automatically present in memory when they are needed, because they will be remembered from the immediately preceding search.

Experiments by E. McCreight have shown that this policy is quite successful. For example, he found that with $10$ buffers and $m = 121$, the process of inserting

<!-- [Vol. 3 | Book Page 489 | PDF Page 500] -->
<a id="page-489"></a>

$100,000$ keys in ascending order required only $22$ actual read commands, and only $857$ actual write commands; thus most of the activity took place in the internal memory. Furthermore the tree contained only $835$ nodes, just one higher than the minimum possible value $\lceil 100000/(m - 1) \rceil = 834$; thus the storage utilization was nearly $100$ percent. For this experiment he used the overflow technique, but with only $2$-way node splitting as in (4), not $3$-way splitting as in (10). (See exercise 3.)

In another experiment, again with $10$ buffers and $m = 121$ and the overflow technique, he inserted $5000$ keys into an initially empty tree, in *random* order; this produced a $2$-level tree with $48$ nodes ($87$ percent storage utilization), after making $2762$ actual reads and $2739$ actual writes. Then $1000$ random searches required $786$ actual reads. The same experiment *without* the overflow feature produced a $2$-level tree with $62$ nodes ($67$ percent storage utilization), after making $2743$ actual reads and $2800$ actual writes; $1000$ subsequent random searches required $836$ actual reads. This shows not only that the paging scheme is effective but also that it is wise to handle overflows locally before deciding to split a node.

Andrew Yao has proved that the average number of nodes after random insertions without the overflow feature will be
$$N/(m \ln 2) + O(N/m^2),$$
for large $N$ and $m$, so the storage utilization will be approximately $\ln 2 = 69.3$ percent [*Acta Informatica* **9** (1978), 159–170]. See also the more detailed analyses by B. Eisenbarth, N. Ziviani, G. H. Gonnet, K. Mehlhorn, and D. Wood, *Information and Control* **55** (1982), 125–174; R. A. Baeza-Yates, *Acta Informatica* **26** (1989), 439–471.

$B$-trees became popular soon after they were invented. See, for example, the article by Douglas Comer in *Computing Surveys* **11** (1979), 121–138, 412, which discusses early developments and describes a widely used system called VSAM (Virtual Storage Access Method) developed by IBM Corporation. One of the innovations of VSAM was to replicate blocks on a disk track so that latency time was minimized.

Two of the most interesting developments of the basic $B$-tree strategy have unfortunately been given almost identical names: “*SB*-trees” and “SB-trees.” The *SB*-tree of P. E. O’Neil [*Acta Inf.* **29** (1992), 241–265] is designed to minimize disk I/O time by allocating nearby records to the same track or cylinder, maintaining efficiency in applications where many consecutive records need to be accessed at the same time; in this case “*SB*” is in italic type and the *S* connotes “sequential.” The SB-tree of P. Ferragina and R. Grossi [*STOC* **27** (1995), 693–702; *SODA* **7** (1996), 373–382] is an elegant combination of $B$-tree structure with the Patricia trees that we will consider in Section 6.3; in this case “SB” is in roman type and the S connotes “string.” SB-trees have many applications to large-scale text processing, and they provide a basis for efficient sorting of variable-length strings on disk [see Arge, Ferragina, Grossi, and Vitter, *STOC* **29** (1997), 540–548].

<!-- [Vol. 3 | Book Page 490 | PDF Page 501] -->
<a id="page-490"></a>

### EXERCISES

**1.** $[10]$ What $B$-tree of order $7$ is obtained after the key $613$ is inserted into Fig. 30? (Do not use the overflow technique.)

**2.** $[15]$ Work exercise 1, but use the overflow technique, with $3$-way splitting as in (10).

► **3.** $[23]$ Suppose we insert the keys $1, 2, 3, \dots$ in ascending order into an initially empty $B$-tree of order $101$. Which key causes the leaves to be on level $4$ for the first time
- a) when we use no overflow?
- b) when we use overflow and only $2$-way splitting as in (4)?
- c) when we use a $B^*$-tree of order $101$, with overflow and $3$-way splitting as in (10)?

**4.** $[21]$ (Bayer and McCreight.) Explain how to handle insertions into a generalized $B$-tree so that all nodes except the root and leaves will be guaranteed to have at least $\frac{3}{4}m - \frac{1}{2}$ children.

► **5.** $[21]$ Suppose that a node represents $1000$ character positions of external memory. If each pointer occupies $5$ characters, and if the keys are variable in length, between $5$ and $50$ characters long but always a multiple of $5$ characters, what is the minimum number of character positions occupied in a node after it splits during an insertion? (Consider only a simple splitting procedure analogous to that described in the text for fixed-length-key $B$-trees, without overflowing; move up the key that makes the remaining two parts most nearly equal in size.)

**6.** $[23]$ Design a deletion algorithm for $B$-trees.

**7.** $[28]$ Design a concatenation algorithm for $B$-trees (see Section 6.2.3).

► **8.** $[HM37]$ Consider the generalization of tree insertion suggested by Muntz and Uzgalis, where each page can hold $M$ keys. After $N$ random items have been inserted into such a tree, so that there are $N + 1$ external nodes, let $b_{Nk}^{(j)}$ be the probability that an unsuccessful search requires $k$ page accesses and that it ends at an external node whose parent node belongs to a page containing $j$ keys. If $B_N^{(j)}(z) = \sum b_{Nk}^{(j)} z^k$ is the corresponding generating function, prove that we have $B_1^{(j)}(z) = \delta_{j1}z$ and
$$\begin{aligned}
B_N^{(j)}(z) &= \frac{N - j - 1}{N + 1} B_{N-1}^{(j)}(z) + \frac{j + 1}{N + 1} B_{N-1}^{(j-1)}(z), \qquad\text{for } 1 < j < M; \\
B_N^{(1)}(z) &= \frac{N - 2}{N + 1} B_{N-1}^{(1)}(z) + \frac{2z}{N + 1} B_{N-1}^{(M)}(z); \\
B_N^{(M)}(z) &= \frac{N - 1}{N + 1} B_{N-1}^{(M)}(z) + \frac{M + 1}{N + 1} B_{N-1}^{(M-1)}(z).
\end{aligned}$$
Find the asymptotic behavior of $C'_N = \sum_{j=1}^M B_N^{(j)\prime}(1)$, the average number of page accesses per unsuccessful search. [*Hint:* Express the recurrence in terms of the matrix
$$W(z) = \begin{pmatrix}
-3 & 0 & \dots & 0 & 2z \\
3 & -4 & \dots & 0 & 0 \\
0 & 4 & \dots & 0 & 0 \\
\vdots & \vdots & & \vdots & \vdots \\
0 & 0 & \dots & -M-1 & 0 \\
0 & 0 & \dots & M+1 & -2
\end{pmatrix},$$
and relate $C'_N$ to an $N$th degree polynomial in $W(1)$.]

<!-- [Vol. 3 | Book Page 491 | PDF Page 502] -->
<a id="page-491"></a>

**9.** $[22]$ Can the $B$-tree idea be used to retrieve items of a linear list by position instead of by key value? (See Algorithm 6.2.3B.)

► **10.** $[35]$ Discuss how a large file, organized as a $B$-tree, can be used for concurrent accessing and updating by a large number of simultaneous users, in such a way that users of different pages rarely interfere with each other.

> *Little is known, even for otherwise equivalent algorithms,*
> *about the optimization of storage allocation,*
> *minimization of the number of required operations,*
> *and so on. This area of investigation*
> *must draw upon the most powerful resources*
> *of both pure and applied mathematics*
> *for further progress.*
> — ANTHONY G. OETTINGER (1961)
