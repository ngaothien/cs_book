<!-- [Vol. 3 | Book Page 138 | PDF Page 149] -->

# 5.2.3. Sorting by Selection

Another important family of sorting techniques is based on the idea of repeated selection. The simplest selection method is perhaps the following:

- i) Find the smallest key; transfer the corresponding record to the output area; then replace the key by the value $\infty$ (which is assumed to be higher than any actual key).
- ii) Repeat step (i). This time the second smallest key will be selected, since the smallest key has been replaced by $\infty$.
- iii) Continue repeating step (i) until $N$ records have been selected.

<!-- [Vol. 3 | Book Page 139 | PDF Page 150] -->

A selection method requires all of the input items to be present before sorting may proceed, and it generates the final outputs one by one in sequence. This is essentially the opposite of insertion, where the inputs are received sequentially but we do not know any of the final outputs until sorting is completed.

Step (i) involves $N - 1$ comparisons each time a new record is selected, and it also requires a separate output area in memory. But we can obviously do better: We can move the selected record into its proper final position, by exchanging it with the record currently occupying that position. Then we need not consider that position again in future selections, and we need not deal with infinite keys. This idea yields our first selection sorting algorithm.

**Algorithm S** (*Straight selection sort*). Records $R_1, \ldots, R_N$ are rearranged in place; after sorting is complete, their keys will be in order, $K_1 \le \cdots \le K_N$. Sorting is based on the method indicated above, except that it proves to be more convenient to select the *largest* element first, then the second largest, etc.

- **S1.** [Loop on $j$.] Perform steps S2 and S3 for $j = N, N - 1, \ldots, 2$.
- **S2.** [Find $\max(K_1, \ldots, K_j)$.] Search through keys $K_j, K_{j-1}, \ldots, K_1$ to find a maximal one; let it be $K_i$, where $i$ is as large as possible.
- **S3.** [Exchange with $R_j$.] Interchange records $R_i \leftrightarrow R_j$. (Now records $R_j, \ldots, R_N$ are in their final position.) $\blacksquare$

![Fig. 21. Straight selection sorting.](../../assets/vol3/fig_05_21_straight_selection_sorting.png)

Table 1 shows this algorithm in action on our sixteen example keys. Elements that are candidates for the maximum during the right-to-left search in step S2 are shown in boldface type.

**Table 1**
STRAIGHT SELECTION SORTING

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }l}
\hline
503 & 087 & 512 & 061 & \mathbf{908} & 170 & \mathbf{897} & 275 & 653 & 426 & 154 & 509 & 612 & 677 & \mathbf{765} & \mathbf{703}\!\mid \\
503 & 087 & 512 & 061 & 703 & 170 & \mathbf{897} & 275 & 653 & 426 & 154 & 509 & 612 & 677 & \mathbf{765}\!\mid & \!\!908 \\
503 & 087 & 512 & 061 & 703 & 170 & \mathbf{765} & 275 & 653 & 426 & 154 & 509 & 612 & \mathbf{677}\!\mid & \!\!897 & 908 \\
503 & 087 & 512 & 061 & \mathbf{703} & 170 & \mathbf{677} & 275 & \mathbf{653} & 426 & 154 & 509 & \mathbf{612}\!\mid & \!\!765 & 897 & 908 \\
503 & 087 & 512 & 061 & 612 & 170 & \mathbf{677} & 275 & \mathbf{653} & 426 & 154 & \mathbf{509}\!\mid & \!\!703 & 765 & 897 & 908 \\
503 & 087 & 512 & 061 & 612 & 170 & 509 & 275 & \mathbf{653} & \mathbf{426} & \mathbf{154}\!\mid & \!\!677 & 703 & 765 & 897 & 908 \\
\multicolumn{16}{l}{\ldots} \\
061\!\mid & \!\!087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 \\
\hline
\end{array}$$

<!-- [Vol. 3 | Book Page 140 | PDF Page 151] -->

The corresponding MIX program is quite simple:

**Program S** (*Straight selection sort*). As in previous programs of this chapter, the records in locations `INPUT+1` through `INPUT+N` are sorted in place, on a full-word key. $\text{rA} \equiv \text{current maximum}$, $\text{rI1} \equiv j - 1$, $\text{rI2} \equiv k$ (the current search position), $\text{rI3} \equiv i$. Assume that $N \ge 2$.

```mixal
01 START ENT1 N-1        1      S1. Loop on j. j <- N.
02 2H    ENT2 0,1        N - 1  S2. Find max(K_1, ..., K_j). k <- j - 1.
03       ENT3 1,1        N - 1  i <- j.
04       LDA  INPUT,3    N - 1  rA <- K_i.
05 8H    CMPA INPUT,2    A
06       JGE  *+3        A      Jump if K_i >= K_k.
07       ENT3 0,2        B      Otherwise set i <- k,
08       LDA  INPUT,3    B        rA <- K_i.
09       DEC2 1          A      k <- k - 1.
10       J2P  8B         A      Repeat if k > 0.
11       LDX  INPUT+1,1  N - 1  S3. Exchange with R_j.
12       STX  INPUT,3    N - 1  R_i <- R_j.
13       STA  INPUT+1,1  N - 1  R_j <- rA.
14       DEC1 1          N - 1
15       J1P  2B         N - 1  N >= j >= 2.  ◼
```

The running time of this program depends on the number of items, $N$; the number of comparisons, $A$; and the number of changes to right-to-left maxima, $B$. It is easy to see that
$$A = \binom{N}{2} = \frac{1}{2}N(N - 1), \tag{1}$$
regardless of the values of the input keys; hence only $B$ is variable. In spite of the simplicity of straight selection, this quantity $B$ is not easy to analyze precisely. Exercises 3 through 6 show that
$$B = \bigl(\text{min } 0, \text{ ave } (N + 1)H_N - 2N, \text{ max } \lfloor N^2/4 \rfloor\bigr); \tag{2}$$
in this case the maximum value turns out to be particularly interesting. The standard deviation of $B$ is of order $N^{3/4}$; see exercise 7.

Thus the average running time of Program S is $2.5N^2 + 3(N + 1)H_N + 3.5N - 11$ units, just slightly slower than straight insertion (Program 5.2.1S). It is interesting to compare Algorithm S to the bubble sort (Algorithm 5.2.2B), since bubble sorting may be regarded as a selection algorithm that sometimes selects more than one element at a time. For this reason bubble sorting usually does fewer comparisons than straight selection and it may seem to be preferable; but in fact Program 5.2.2B is more than twice as slow as Program S! Bubble sorting is handicapped by the fact that it does so many exchanges, while straight selection involves very little data movement.

**Refinements of straight selection.** Is there any way to improve on the selection method used in Algorithm S? For example, take the search for a maximum in step S2; is there a substantially faster way to find a maximum? The answer to the latter question is *no*!

<!-- [Vol. 3 | Book Page 141 | PDF Page 152] -->

**Lemma M.** *Every algorithm for finding the maximum of $n$ elements, based on comparing pairs of elements, must make at least $n - 1$ comparisons.*

*Proof.* If we have made fewer than $n - 1$ comparisons, there will be at least two elements that have never been found to be less than any others. Therefore we do not know which of these two elements is larger, and we cannot have determined the maximum. $\blacksquare$

Thus, any selection process that finds the largest element must perform at least $n - 1$ comparisons; and we might suspect that all sorting methods based on $n$ repeated selections are doomed to require $\Omega(n^2)$ operations. But fortunately Lemma M applies only to the *first* selection step; subsequent selections can make use of previously gained information. For example, exercises 8 and 9 show that a comparatively simple change to Algorithm S will cut the average number of comparisons in half.

Consider the 16 numbers in Table 1; one way to save time on repeated selections is to regard them as four groups of four. We can start by determining the largest in each group, namely the respective keys
$$512, \, 908, \, 653, \, 765;$$
the largest of these four elements, $908$, is then the largest of the entire file. To get the second largest we need only look at $512, 653, 765$, and the other three elements of the group containing $908$; the largest of $\{170, 897, 275\}$ is $897$, and the largest of
$$512, \, 897, \, 653, \, 765$$
is $897$. Similarly, to get the third largest element we determine the largest of $\{170, 175\}$ and then the largest of
$$512, \, 275, \, 653, \, 765.$$
Each selection after the first takes at most 5 additional comparisons. In general, if $N$ is a perfect square, we can divide the file into $\sqrt{N}$ groups of $\sqrt{N}$ elements each; each selection after the first takes at most $\sqrt{N} - 2$ comparisons within the group of the previously selected item, plus $\sqrt{N} - 1$ comparisons among the “group leaders.” This idea is called *quadratic selection*; its total execution time is $O(N\sqrt{N})$, which is substantially better than order $N^2$.

Quadratic selection was first published by E. H. Friend [*JACM* **3** (1956), 152–154], who pointed out that the same idea can be generalized to cubic, quartic, and higher degrees of selection. For example, cubic selection divides the file into $\sqrt[3]{N}$ large groups, each containing $\sqrt[3]{N}$ small groups, each containing $\sqrt[3]{N}$ records; the execution time is proportional to $N\sqrt[3]{N}$. If we carry this idea to its ultimate conclusion we arrive at what Friend called “$n$th degree selecting,” based on a binary tree structure. This method has an execution time proportional to $N \log N$; we shall call it *tree selection*.

**Tree selection.** The principles of tree selection sorting are easy to understand in terms of matches in a typical “knockout tournament.” Consider, for example,

<!-- [Vol. 3 | Book Page 142 | PDF Page 153] -->

the results of the ping-pong contest shown in Fig. 22; at the bottom level, Kim beats Sandy and Chris beats Lou, then in the next round Chris beats Kim, etc.

![Fig. 22. A ping-pong tournament.](../../assets/vol3/fig_05_22_ping_pong_tournament.png)

Figure 22 shows that Chris is the champion of the eight players, and $8 - 1 = 7$ matches/comparisons were required to determine this fact. Pat is not necessarily the second-best player; any of the people defeated by Chris, including the first-round loser Lou, might possibly be second best. We can determine the second-best player by having Lou play Kim, and the winner of that match plays Pat; only two additional matches are required to find the second-best player, because of the structure we have remembered from the earlier games.

In general, we can “output” the player at the root of the tree, and replay the tournament as if that player had been sick and unable to play a good game. Then the original second-best player will rise to the root; and to recalculate the winners in the upper levels of the tree, only one path must be changed. It follows that fewer than $\lceil \lg N \rceil$ further comparisons are needed to select the second-best player. The same procedure will find the third-best, etc.; hence the total time for such a selection sort will be roughly proportional to $N \log N$, as claimed above.

Figure 23 shows tree selection sorting in action, on our 16 example numbers. Notice that we need to know where the key at the root came from, in order to know where to insert the next “$-\infty$”. Therefore each branch node of the tree should actually contain a pointer or index specifying the position of the relevant key, instead of the key itself. It follows that we need memory space for $N$ input records, $N - 1$ pointers, and $N$ output records or pointers to those records. (If the output goes to tape or disk, of course, we don’t need to retain the output records in high-speed memory.)

The reader should pause at this point and work exercise 10, because a good understanding of the basic principles of tree selection will make it easier to appreciate the remarkable improvements we are about to discuss.

One way to modify tree selection, essentially introduced by K. E. Iverson [*A Programming Language* (Wiley, 1962), 223–227], does away with the need for pointers by “looking ahead” in the following way: When the winner of a match in the bottom level of the tree is moved up, the winning value can be replaced immediately by $-\infty$ at the bottom level; and whenever a winner moves up from one branch to another, we can replace the corresponding value by the one that should eventually move up into the vacated place (namely the larger of the two keys below). Repeating this operation as often as possible converts Fig. 23(a) into Fig. 24.


<!-- [Vol. 3 | Book Page 143 | PDF Page 154] -->

![Fig. 23. An example of tree selection sorting.](../../assets/vol3/fig_05_23_tree_selection_sorting.png)

![Fig. 24. The Peter Principle applied to sorting. Everyone rises to their level of incompetence in the hierarchy.](../../assets/vol3/fig_05_24_peter_principle_sorting.png)

<!-- [Vol. 3 | Book Page 144 | PDF Page 155] -->

Once the tree has been set up in this way we can proceed to sort by a “top-down” method, instead of the “bottom up” method of Fig. 23: We output the root, then move up its largest descendant, then move up the latter’s largest descendant, and so forth. The process begins to look less like a ping-pong tournament and more like a corporate system of promotions.

The reader should be able to see that this top-down method has the advantage that redundant comparisons of $-\infty$ with $-\infty$ can be avoided. (The bottom-up approach finds $-\infty$ omnipresent in the latter stages of sorting, but the top-down approach can stop modifying the tree during each stage as soon as a $-\infty$ has been stored.)

Figures 23 and 24 are *complete binary trees* with 16 terminal nodes (see Section 2.3.4.5), and it is convenient to represent such trees in consecutive locations as shown in Fig. 25. Note that the parent of node number $k$ is node $\lfloor k/2 \rfloor$, and its children are nodes $2k$ and $2k + 1$. This leads to another advantage of the top-down approach, since it is often considerably simpler to go top-down from node $k$ to nodes $2k$ and $2k + 1$ than bottom-up from node $k$ to nodes $k \oplus 1$ and $\lfloor k/2 \rfloor$. (Here $k \oplus 1$ stands for $k + 1$ or $k - 1$, according as $k$ is even or odd.)

![Fig. 25. Sequential storage allocation for a complete binary tree.](../../assets/vol3/fig_05_25_complete_binary_tree.png)

Our examples of tree selection so far have more or less assumed that $N$ is a power of 2; but actually we can work with arbitrary $N$, since the complete binary tree with $N$ terminal nodes is readily constructed for any $N$.

Now we come to the crucial question: Can’t we do the top-down method without using $-\infty$ at all? Wouldn’t it be nice if the important information of Fig. 24 were all in locations 1 through 16 of the complete binary tree, without the useless “holes” containing $-\infty$? Some reflection shows that it is indeed possible to achieve this goal, not only eliminating $-\infty$ but also avoiding the need for an auxiliary output area. This line of thinking leads us to an important sorting algorithm that was christened “heapsort” by its discoverer J. W. J. Williams [*CACM* **7** (1964), 347–348].

**Heapsort.** Let us say that a file of keys $K_1, K_2, \ldots, K_N$ is a *heap* if
$$K_{\lfloor j/2 \rfloor} \ge K_j \qquad \text{for } 1 \le \lfloor j/2 \rfloor < j \le N. \tag{3}$$

<!-- [Vol. 3 | Book Page 145 | PDF Page 156] -->

Thus, $K_1 \ge K_2$, $K_1 \ge K_3$, $K_2 \ge K_4$, etc.; this is exactly the condition that holds in Fig. 24, and it implies in particular that the largest key appears “on top of the heap,”
$$K_1 = \max(K_1, K_2, \ldots, K_N). \tag{4}$$
If we can somehow transform an arbitrary input file into a heap, we can sort the elements by using a top-down selection procedure as described above.

An efficient approach to heap creation has been suggested by R. W. Floyd [*CACM* **7** (1964), 701]. Let us assume that we have been able to arrange the file so that
$$K_{\lfloor j/2 \rfloor} \ge K_j \qquad \text{for } l < \lfloor j/2 \rfloor < j \le N, \tag{5}$$
where $l$ is some number $\ge 1$. (In the original file this condition holds vacuously for $l = \lfloor N/2 \rfloor$, since no subscript $j$ satisfies the condition $\lfloor N/2 \rfloor < \lfloor j/2 \rfloor < j \le N$.) It is not difficult to see how to transform the file so that the inequalities in (5) are extended to the case $l = \lfloor j/2 \rfloor$, working entirely in the subtree whose root is node $l$. Then we can decrease $l$ by $1$, until condition (3) is finally achieved. These ideas of Williams and Floyd lead to the following elegant algorithm, which merits careful study:

**Algorithm H** (*Heapsort*). Records $R_1, \ldots, R_N$ are rearranged in place; after sorting is complete, their keys will be in order, $K_1 \le \cdots \le K_N$. First we rearrange the file so that it forms a heap, then we repeatedly remove the top of the heap and transfer it to its proper final position. Assume that $N \ge 2$.

- **H1.** [Initialize.] Set $l \leftarrow \lfloor N/2 \rfloor + 1$, $r \leftarrow N$.
- **H2.** [Decrease $l$ or $r$.] If $l > 1$, set $l \leftarrow l - 1$, $R \leftarrow R_l$, $K \leftarrow K_l$. (If $l > 1$, we are in the process of transforming the input file into a heap; on the other hand if $l = 1$, the keys $K_1 K_2 \ldots K_r$ presently constitute a heap.) Otherwise set $R \leftarrow R_r$, $K \leftarrow K_r$, $R_r \leftarrow R_1$, and $r \leftarrow r - 1$; if this makes $r = 1$, set $R_1 \leftarrow R$ and terminate the algorithm.
- **H3.** [Prepare for siftup.] Set $j \leftarrow l$. (At this point we have
$$K_{\lfloor k/2 \rfloor} \ge K_k \qquad \text{for } l < \lfloor k/2 \rfloor < k \le r; \tag{6}$$
and record $R_k$ is in its final position for $r < k \le N$. Steps H3–H8 are called the *siftup algorithm*; their effect is equivalent to setting $R_l \leftarrow R$ and then rearranging $R_l, \ldots, R_r$ so that condition (6) holds also for $l = \lfloor k/2 \rfloor$.)
- **H4.** [Advance downward.] Set $i \leftarrow j$ and $j \leftarrow 2j$. (In the following steps we have $i = \lfloor j/2 \rfloor$.) If $j < r$, go right on to step H5; if $j = r$, go to step H6; and if $j > r$, go to H8.
- **H5.** [Find larger child.] If $K_j < K_{j+1}$, then set $j \leftarrow j + 1$.
- **H6.** [Larger than $K$?] If $K \ge K_j$, then go to step H8.
- **H7.** [Move it up.] Set $R_i \leftarrow R_j$, and go back to step H4.
- **H8.** [Store $R$.] Set $R_i \leftarrow R$. (This terminates the siftup algorithm initiated in step H3.) Return to step H2. $\blacksquare$

<!-- [Vol. 3 | Book Page 146 | PDF Page 157] -->

![Fig. 26. Heapsort; dotted lines enclose the siftup algorithm.](../../assets/vol3/fig_05_26_heapsort_flowchart.png)

Heapsort has sometimes been described as the $\not\!\lozenge$ algorithm, because of the motion of $l$ and $r$. The upper triangle represents the heap-creation phase, when $r = N$ and $l$ decreases to $1$; and the lower triangle represents the selection phase, when $l = 1$ and $r$ decreases to $1$. Table 2 shows the process of heapsorting our sixteen example numbers. (Each line in that table shows the state of affairs at the beginning of step H2, and brackets indicate the position of $l$ and $r$.)

**Program H** (*Heapsort*). The records in locations `INPUT+1` through `INPUT+N` are sorted by Algorithm H, with the following register assignments: $\text{rI1} \equiv l - 1$, $\text{rI2} \equiv r - 1$, $\text{rI3} \equiv i$, $\text{rI4} \equiv j$, $\text{rI5} \equiv r - j$, $\text{rA} \equiv K \equiv R$, $\text{rX} \equiv R_j$.

```mixal
01 START ENT1 N/2        1          H1. Initialize. l <- floor(N/2) + 1.
02       ENT2 N-1        1          r <- N.
03 1H    DEC1 1          floor(N/2) l <- l - 1.
04       LDA  INPUT+1,1  floor(N/2) R <- R_l, K <- K_l.
05 3H    ENT4 1,1        P          H3. Prepare for siftup. j <- l.
06       ENT5 0,2        P
07       DEC5 0,1        P          rI5 <- r - j.
08       JMP  4F         P          To H4.
09 5H    LDX  INPUT,4    B + A - D  H5. Find larger child.
10       CMPX INPUT+1,4  B + A - D
11       JGE  6F         B + A - D  Jump if K_j >= K_{j+1}.
12       INC4 1          C          Otherwise set j <- j + 1.
13       DEC5 1          C
14 9H    LDX  INPUT,4    C + D      rX <- R_j.
15 6H    CMPA INPUT,4    B + A      H6. Larger than K?
16       JGE  8F         B + A      To H8 if K >= K_j.
17 7H    STX  INPUT,3    B          H7. Move it up. R_i <- R_j.
18 4H    ENT3 0,4        B + P      H4. Advance downward. i <- j.
19       DEC5 0,4        B + P      rI5 <- rI5 - j.
20       INC4 0,4        B + P      j <- j + j.
```

<!-- [Vol. 3 | Book Page 147 | PDF Page 158] -->

**Table 2**
EXAMPLE OF HEAPSORT

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
K_1 & K_2 & K_3 & K_4 & K_5 & K_6 & K_7 & K_8 & K_9 & K_{10} & K_{11} & K_{12} & K_{13} & K_{14} & K_{15} & K_{16} & l & r \\
\hline
503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & [653 & 426 & 154 & 509 & 612 & 677 & 765 & 703] & 9 & 16 \\
503 & 087 & 512 & 061 & 908 & 170 & 897 & [703 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 275] & 8 & 16 \\
503 & 087 & 512 & 061 & 908 & 170 & [897 & 703 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 275] & 7 & 16 \\
503 & 087 & 512 & 061 & 908 & [612 & 897 & 703 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 275] & 6 & 16 \\
503 & 087 & 512 & 061 & [908 & 612 & 897 & 703 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 275] & 5 & 16 \\
503 & 087 & 512 & [703 & 908 & 612 & 897 & 275 & 653 & 426 & 154 & 509 & 170 & 677 & 765 & 061] & 4 & 16 \\
503 & 087 & [897 & 703 & 908 & 612 & 765 & 275 & 653 & 426 & 154 & 509 & 170 & 677 & 512 & 061] & 3 & 16 \\
503 & [908 & 897 & 703 & 426 & 612 & 765 & 275 & 653 & 087 & 154 & 509 & 170 & 677 & 512 & 061] & 2 & 16 \\
[908 & 703 & 897 & 653 & 426 & 612 & 765 & 275 & 503 & 087 & 154 & 509 & 170 & 677 & 512 & 061] & 1 & 16 \\
[897 & 703 & 765 & 653 & 426 & 612 & 677 & 275 & 503 & 087 & 154 & 509 & 170 & 061 & 512] & 908 & 1 & 15 \\
[765 & 703 & 677 & 653 & 426 & 612 & 512 & 275 & 503 & 087 & 154 & 509 & 170 & 061] & 897 & 908 & 1 & 14 \\
[703 & 653 & 677 & 503 & 426 & 612 & 512 & 275 & 061 & 087 & 154 & 509 & 170] & 765 & 897 & 908 & 1 & 13 \\
[677 & 653 & 612 & 503 & 426 & 509 & 512 & 275 & 061 & 087 & 154 & 170] & 703 & 765 & 897 & 908 & 1 & 12 \\
[653 & 503 & 612 & 275 & 426 & 509 & 512 & 170 & 061 & 087 & 154] & 677 & 703 & 765 & 897 & 908 & 1 & 11 \\
[612 & 503 & 512 & 275 & 426 & 509 & 154 & 170 & 061 & 087] & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 10 \\
[512 & 503 & 509 & 275 & 426 & 087 & 154 & 170 & 061] & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 9 \\
[509 & 503 & 154 & 275 & 426 & 087 & 061 & 170] & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 8 \\
[503 & 426 & 154 & 275 & 170 & 087 & 061] & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 7 \\
[426 & 275 & 154 & 061 & 170 & 087] & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 6 \\
[275 & 170 & 154 & 061 & 087] & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 5 \\
[170 & 087 & 154 & 061] & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 4 \\
[154 & 087 & 061] & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 3 \\
[087 & 061] & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 & 1 & 2 \\
\hline
\end{array}$$

```mixal
21       J5P  5B         B + P      To H5 if j < r.
22       J5Z  9B         P - A + D  To H6 if j = r.
23 8H    STA  INPUT,3    P          H8. Store R. R_i <- R.
24 2H    J1P  1B         P          H2. Decrease l or r.
25       LDA  INPUT+1,2  N - 1      If l = 1, set R <- R_r, K <- K_r.
26       LDX  INPUT+1    N - 1
27       STX  INPUT+1,2  N - 1      R_r <- R_1.
28       DEC2 1          N - 1      r <- r - 1.
29       J2P  3B         N - 1      To H3 if r > 1.
30       STA  INPUT+1    1          R_1 <- R.  ◼
```

Although this program is only about twice as long as Program S, it is much more efficient when $N$ is large. Its running time depends on
$$\begin{aligned}
P &= N + \lfloor N/2 \rfloor - 2, \text{ the number of siftup passes;} \\
A&, \text{ the number of siftup passes in which the key } K \text{ finally lands} \\
&\quad \text{in an interior node of the heap;} \\
B&, \text{ the total number of keys promoted during siftups;} \\
C&, \text{ the number of times } j \leftarrow j + 1 \text{ in step H5; and} \\
D&, \text{ the number of times } j = r \text{ in step H4.}
\end{aligned}$$


<!-- [Vol. 3 | Book Page 148 | PDF Page 159] -->

These quantities are analyzed below; in practice they show comparatively little fluctuation about their average values,
$$\begin{aligned}
A &\approx 0.349N, & \qquad B &\approx N \lg N - 1.87N, \\
C &\approx \tfrac{1}{2}N \lg N - 0.94N, & D &\approx \ln N.
\end{aligned} \tag{7}$$
For example, when $N = 1000$, four experiments on random input gave, respectively, $A = 371, 351, 341, 340$; $B = 8055, 8072, 8094, 8108$; $C = 4056, 4087, 4017, 4083$; and $D = 12, 14, 8, 13$. The total running time,
$$7A + 14B + 4C + 20N - 2D + 15\lfloor N/2 \rfloor - 28,$$
is therefore approximately $16N \lg N + 0.01N$ units on the average.

A glance at Table 2 makes it hard to believe that heapsort is very efficient; large keys migrate to the left before we stash them at the right! It is indeed a strange way to sort, when $N$ is small; the sorting time for the 16 keys in Table 2 is $1068u$, while the simple method of straight insertion (Program 5.2.1S) takes only $514u$. Straight selection (Program S) takes $853u$.

For larger $N$, Program H is more efficient. It invites comparison with shellsort (Program 5.2.1D) and quicksort (Program 5.2.2Q), since all three programs sort by comparisons of keys and use little or no auxiliary storage. When $N = 1000$, the approximate average running times on MIX are
$$\begin{aligned}
160000u &\text{ for heapsort,} \\
130000u &\text{ for shellsort,} \\
80000u &\text{ for quicksort.}
\end{aligned}$$
(MIX is a typical computer, but particular machines will of course yield somewhat different relative values.) As $N$ gets larger, heapsort will be superior to shellsort, but its asymptotic running time $16N \lg N \approx 23.08N \ln N$ will never beat quicksort’s $11.67N \ln N$. A modification of heapsort discussed in exercise 18 will speed up the process by substantially reducing the number of comparisons, but even this improvement falls short of quicksort.

On the other hand, quicksort is efficient only on the average, and its worst case is of order $N^2$. Heapsort has the interesting property that its worst case isn’t much worse than the average: We always have
$$A \le 1.5N, \qquad B \le N\lfloor \lg N \rfloor, \qquad C \le N\lfloor \lg N \rfloor, \tag{8}$$
so Program H will take no more than $18N\lfloor \lg N \rfloor + 38N$ units of time, regardless of the distribution of the input data. Heapsort is the first sorting method we have seen that is *guaranteed* to be of order $N \log N$. Merge sorting, discussed in Section 5.2.4 below, also has this property, but it requires more memory space.

**Largest in, first out.** We have seen in Chapter 2 that linear lists can often be classified in a meaningful way by the nature of the insertion and deletion operations that make them grow and shrink. A *stack* has last-in-first-out behavior, in the sense that every deletion removes the youngest item in the list — the item that was inserted most recently of all items currently present. A simple *queue*

<!-- [Vol. 3 | Book Page 149 | PDF Page 160] -->

has first-in-first-out behavior, in the sense that every deletion removes the oldest remaining item. In more complex situations, such as the elevator simulation of Section 2.2.5, we want a smallest-in-first-out list, where every deletion removes the item having the smallest key. Such a list may be called a *priority queue*, since the key of each item reflects its relative ability to get out of the list quickly. Selection sorting is a special case of a priority queue in which we do $N$ insertions followed by $N$ deletions.

Priority queues arise in a wide variety of applications. For example, some numerical iterative schemes are based on repeated selection of an item having the largest (or smallest) value of some test criterion; parameters of the selected item are changed, and it is reinserted into the list with a new test value, based on the new values of its parameters. Operating systems often make use of priority queues for the scheduling of jobs. Exercises 15, 29, and 36 mention other typical applications of priority queues, and many other examples will appear in later chapters.

How shall we implement priority queues? One of the obvious methods is to maintain a sorted list, containing the items in order of their keys. Inserting a new item is then essentially the same problem we have treated in our study of insertion sorting, Section 5.2.1. Another even more obvious way to deal with priority queues is to keep the list of elements in arbitrary order, selecting the appropriate element each time a deletion is required by finding the largest (or smallest) key. The trouble with both of these obvious approaches is that they require $\Omega(N)$ steps either for insertion or deletion, when there are $N$ entries in the list, so they are very time-consuming when $N$ is large.

In his original paper on heapsorting, Williams pointed out that heaps are ideally suited to large priority queue applications, since we can insert or delete elements from a heap in $O(\log N)$ steps; furthermore, all elements of the heap are compactly located in consecutive memory locations. The selection phase of Algorithm H is a sequence of deletion steps of a *largest-in-first-out* process: To delete the largest element $K_1$ we remove it and sift $K_N$ up into a new heap of $N - 1$ elements. (If we want a smallest-in-first-out algorithm, as in the elevator simulation, we can obviously change the definition of heap so that “$\ge$” becomes “$\le$” in (3); for convenience, we shall consider only the largest-in-first-out case here.) In general, if we want to delete the largest item and then insert a new element $x$, we can do the siftup procedure with
$$l = 1, \qquad r = N, \qquad \text{and} \qquad K = x.$$
If we wish to insert an element $x$ without a prior deletion, we can use the bottom-up procedure of exercise 16.

**A linked representation for priority queues.** An efficient way to represent priority queues as linked binary trees was discovered in 1971 by Clark A. Crane [Technical Report STAN-CS-72-259 (Computer Science Department, Stanford University, 1972)]. His method requires two link fields and a small count in every record, but it has the following advantages over a heap:

<!-- [Vol. 3 | Book Page 150 | PDF Page 161] -->

- i) When the priority queue is being treated as a stack, the insertion and deletion operations take a fixed time independent of the queue size.
- ii) The records never move, only the pointers change.
- iii) Two disjoint priority queues, having a total of $N$ elements, can easily be merged into a single priority queue, in only $O(\log N)$ steps.

Crane’s original method, slightly modified, is illustrated in Fig. 27, which shows a special kind of binary tree structure. Each node contains a `KEY` field, a `DIST` field, and two link fields `LEFT` and `RIGHT`. The `DIST` field is always set to the length of a shortest path from that node to the null link $\Lambda$; in other words, it is the distance from that node to the nearest empty subtree. If we define $\text{DIST}(\Lambda) = 0$ and $\text{KEY}(\Lambda) = -\infty$, the `KEY` and `DIST` fields in the tree satisfy the following properties:
$$\begin{gather}
\text{KEY(P)} \ge \text{KEY(LEFT(P))}, \qquad \text{KEY(P)} \ge \text{KEY(RIGHT(P))}; \tag{9} \\
\text{DIST(P)} = 1 + \min\bigl(\text{DIST(LEFT(P))}, \text{DIST(RIGHT(P))}\bigr); \tag{10} \\
\text{DIST(LEFT(P))} \ge \text{DIST(RIGHT(P))}. \tag{11}
\end{gather}$$
Relation (9) is analogous to the heap condition (3); it guarantees that the root of the tree has the largest key. Relation (10) is just the definition of the `DIST` fields as stated above. Relation (11) is the interesting innovation: It implies that a shortest path to $\Lambda$ may always be obtained by moving to the right. We shall say that a binary tree with this property is a *leftist tree*, because it tends to lean so heavily to the left.

It is clear from these definitions that $\text{DIST(P)} = n$ implies the existence of at least $2^n$ empty subtrees below `P`; otherwise there would be a shorter path from `P` to $\Lambda$. Thus, if there are $N$ nodes in a leftist tree, the path leading downward from the root towards the right contains at most $\lfloor \lg(N + 1) \rfloor$ nodes. It is possible to insert a new node into the priority queue by traversing this path (see exercise 33); hence only $O(\log N)$ steps are needed in the worst case. The best case occurs when the tree is linear (all `RIGHT` links are $\Lambda$), and the worst case occurs when the tree is perfectly balanced.

To remove the node at the root, we simply need to merge its two subtrees. The operation of merging two disjoint leftist trees, pointed to respectively by `P` and `Q`, is conceptually simple: If $\text{KEY(P)} \ge \text{KEY(Q)}$ we take `P` as the root and merge `Q` with `P`’s right subtree; then $\text{DIST(P)}$ is updated, and $\text{LEFT(P)}$ is interchanged with $\text{RIGHT(P)}$ if necessary. A detailed description of this process is not difficult to devise (see exercise 33).

**Comparison of priority queue techniques.** When the number of nodes, $N$, is small, it is best to use one of the straightforward linear list methods to maintain a priority queue; but when $N$ is large, a $\log N$ method using heaps or leftist trees is obviously much faster. In Section 6.2.3 we shall discuss the representation of linear lists as *balanced trees*, and this leads to a third $\log N$ method suitable for priority queue implementation. It is therefore appropriate to compare these three techniques.

<!-- [Vol. 3 | Book Page 151 | PDF Page 162] -->

![Fig. 27. A priority queue represented as a leftist tree.](../../assets/vol3/fig_05_27_leftist_tree.png)

We have seen that leftist tree operations tend to be slightly faster than heap operations, although heaps consume less memory space because they have no link fields. Balanced trees take about the same space as leftist trees, perhaps slightly less; the operations are slower than heaps, and the programming is more complicated, but the balanced tree structure is considerably more flexible in several ways. When using a heap or a leftist tree we cannot predict very easily what will happen to two items with equal keys; it is impossible to guarantee that items with equal keys will be treated in a last-in-first-out or first-in-first-out manner, unless the key is extended to include an additional “serial number of insertion” field so that no equal keys are really present. With balanced trees, on the other hand, we can easily stipulate consistent conventions about equal keys, and we can also do things such as “insert $x$ immediately before (or after) $y$.” Balanced trees are symmetrical, so that we can delete either the largest or the smallest element at any time, while heaps and leftist trees must be oriented one way or the other. (See exercise 31, however, which shows how to construct *symmetrical* heaps). Balanced trees can be used for searching as well as for sorting; and we can rather quickly remove consecutive blocks of elements from a balanced tree. But $\Omega(N)$ steps are needed in general to merge two balanced trees, while leftist trees can be merged in only $O(\log N)$ steps.

In summary, heaps use minimum memory; leftist trees are great for merging disjoint priority queues; and the flexibility of balanced trees is available, if necessary, at reasonable cost.

<!-- [Vol. 3 | Book Page 152 | PDF Page 163] -->

*Many new ways to represent priority queues have been discovered since the pioneering work of Williams and Crane discussed above. Programmers now have a large menu of options to ponder, besides simple lists, heaps, leftist or balanced trees:*

- stratified trees, which provide symmetrical priority queue operations in only $O(\log\log M)$ steps when all keys lie in a given range $0 \le K < M$ [P. van Emde Boas, R. Kaas, and E. Zijlstra, *Math. Systems Theory* **10** (1977), 99–127];
- binomial queues [J. Vuillemin, *CACM* **12** (1978), 309–315; M. R. Brown, *SICOMP* **7** (1978), 298–319];
- pagodas [J. Françon, G. Viennot, and J. Vuillemin, *FOCS* **19** (1978), 1–7];
- pairing heaps [M. L. Fredman, R. Sedgewick, D. D. Sleator, and R. E. Tarjan, *Algorithmica* **1** (1986), 111–129; J. T. Stasko and J. S. Vitter, *CACM* **30** (1987), 234–249];
- skew heaps [D. D. Sleator and R. E. Tarjan, *SICOMP* **15** (1986), 52–59];
- Fibonacci heaps [M. L. Fredman and R. E. Tarjan, *JACM* **34** (1987), 596–615] and the more general AF-heaps [M. L. Fredman and D. E. Willard, *J. Computer and System Sci.* **48** (1994), 533–551];
- calendar queues [R. Brown, *CACM* **31** (1988), 1220–1227; G. A. Davison, *CACM* **32** (1989), 1241–1243];
- relaxed heaps [J. R. Driscoll, H. N. Gabow, R. Shrairman, and R. E. Tarjan, *CACM* **31** (1988), 1343–1354];
- fishspear [M. J. Fischer and M. S. Paterson, *JACM* **41** (1994), 3–30];
- hot queues [B. V. Cherkassky, A. V. Goldberg, and C. Silverstein, *SODA* **8** (1997), 83–92];

*etc. Not all of these methods will survive the test of time; leftist trees are in fact already obsolete, except for applications with a strong tendency towards last-in-first-out behavior. Detailed implementations and expositions of binomial queues and Fibonacci heaps can be found in D. E. Knuth, The Stanford GraphBase (New York: ACM Press, 1994), 475–489.*

**\*Analysis of heapsort.** Algorithm H is rather complicated, so it probably will never submit to a complete mathematical analysis; but several of its properties can be deduced without great difficulty. Therefore we shall conclude this section by studying the anatomy of a heap in some detail.

Figure 28 shows the shape of a heap with 26 elements; each node has been labeled in binary notation corresponding to its subscript in the heap. Asterisks in this diagram denote the *special nodes*, those that lie on the path from $1$ to $N$.

One of the most important attributes of a heap is the collection of its subtree sizes. For example, in Fig. 28 the sizes of the subtrees rooted at $1, 2, \ldots, 26$ are, respectively,
$$26^*, 15, 10^*, 7, 7, 6^*, 3, 3, 3, 3, 3, 2^*, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1^*. \tag{12}$$
Asterisks denote *special subtrees*, rooted at the special nodes; exercise 20 shows that if the binary representation of $N$ is
$$N = (b_n b_{n-1} \ldots b_1 b_0)_2, \qquad n = \lfloor \lg N \rfloor, \tag{13}$$


<!-- [Vol. 3 | Book Page 153 | PDF Page 164] -->

![Fig. 28. A heap of $26 = (11010)_2$ elements looks like this.](../../assets/vol3/fig_05_28_heap_26_elements.png)

then the special subtree sizes are always
$$(1 b_{n-1} \ldots b_1 b_0)_2, \, (1 b_{n-2} \ldots b_1 b_0)_2, \, \ldots, \, (1 b_1 b_0)_2, \, (1 b_0)_2, \, (1)_2. \tag{14}$$
Nonspecial subtrees are always perfectly balanced, so their size is always of the form $2^k - 1$. Exercise 21 shows that the nonspecial sizes consist of exactly
$$\left\lfloor \frac{N - 1}{2} \right\rfloor \text{ 1s}, \;\; \left\lfloor \frac{N - 2}{4} \right\rfloor \text{ 3s}, \;\; \left\lfloor \frac{N - 4}{8} \right\rfloor \text{ 7s}, \;\; \ldots, \;\; \left\lfloor \frac{N - 2^{n-1}}{2^n} \right\rfloor \text{ }(2^n - 1)\text{s}. \tag{15}$$
For example, Fig. 28 contains twelve nonspecial subtrees of size 1, six of size 3, two of size 7, and one of size 15.

Let $s_l$ be the size of the subtree whose root is $l$, and let $M_N$ be the multiset $\{s_1, s_2, \ldots, s_N\}$ of all these sizes. We can calculate $M_N$ easily for any given $N$ by using (14) and (15). Exercise 5.1.4–20 tells us that the total number of ways to arrange the integers $\{1, 2, \ldots, N\}$ into a heap is
$$N! / s_1 s_2 \ldots s_N = N! \Big/ \prod \{s \mid s \in M_N\}. \tag{16}$$
For example, the number of ways to place the 26 letters $\{A, B, C, \ldots, Z\}$ into Fig. 28 so that vertical lines preserve alphabetic order is
$$26! / (26 \cdot 10 \cdot 6 \cdot 2 \cdot 1 \cdot 1^{12} \cdot 3^6 \cdot 7^2 \cdot 15^1).$$

We are now in a position to analyze the heap-creation phase of Algorithm H, namely the computations that take place before the condition $l = 1$ occurs for the first time in step H2. Fortunately we can reduce the study of heap creation to the study of independent siftup operations, because of the following theorem.

**Theorem H.** *If Algorithm H is applied to a random permutation of $\{1, 2, \ldots, N\}$, each of the $N! / \prod \{s \mid s \in M_N\}$ possible heaps is an equally likely outcome of the heap-creation phase. Moreover, each of the $\lfloor N/2 \rfloor$ siftup operations performed during this phase is uniform, in the sense that each of the $s_l$ possible values of $i$ is equally likely when step H8 is reached.*

<!-- [Vol. 3 | Book Page 154 | PDF Page 165] -->

*Proof.* We can apply what numerical analysts might call a “backwards analysis”; given a possible result $K_1 \ldots K_N$ of the siftup operation rooted at $l$, we see that there are exactly $s_l$ prior configurations $K'_1 \ldots K'_N$ of the file that will sift up to that result. Each of these prior configurations has a different value of $K'_l$; hence, working backwards, there are exactly $s_l s_{l+1} \ldots s_N$ input permutations of $\{1, 2, \ldots, N\}$ that yield the configuration $K_1 \ldots K_N$ after the siftup at position $l$ has been completed.

The case $l = 1$ is typical: Let $K_1 \ldots K_N$ be a heap, and let $K'_1 \ldots K'_N$ be a file that is transformed by siftup into $K_1 \ldots K_N$ when $l = 1$, $K = K'_1$. If $K = K_i$, we must have $K'_i = K_{\lfloor i/2 \rfloor}$, $K'_{\lfloor i/2 \rfloor} = K_{\lfloor i/4 \rfloor}$, etc., while $K'_j = K_j$ for all $j$ not on the path from $1$ to $i$. Conversely, for each $i$ this construction yields a file $K'_1 \ldots K'_N$ such that (a) siftup transforms $K'_1 \ldots K'_N$ into $K_1 \ldots K_N$, and (b) $K_{\lfloor j/2 \rfloor} \ge K_j$ for $2 \le \lfloor j/2 \rfloor < j \le N$. Therefore exactly $N$ such files $K'_1 \ldots K'_N$ are possible, and the siftup operation is uniform. (An example of the proof of this theorem appears in exercise 22.) $\blacksquare$

Referring to the quantities $A, B, C, D$ in the analysis of Program H, we can see that a uniform siftup operation on a subtree of size $s$ contributes $\lfloor s/2 \rfloor / s$ to the average value of $A$; it contributes
$$\frac{1}{s}(0 + 1 + 1 + 2 + \cdots + \lfloor \lg s \rfloor) = \frac{1}{s}\sum_{k=1}^s \lfloor \lg k \rfloor = \frac{1}{s}\bigl((s + 1)\lfloor \lg s \rfloor - 2^{\lfloor \lg s \rfloor + 1} + 2\bigr)$$
to the average value of $B$ (see exercise 1.2.4–42); and it contributes either $2/s$ or $0$ to the average value of $D$, according as $s$ is even or odd. The corresponding contribution to $C$ is somewhat more difficult to determine, so it has been left to the reader (see exercise 26). Summing over all siftups, we find that the average value of $A$ during heap creation is
$$A'_N = \sum\bigl\{\lfloor s/2 \rfloor / s \bigm| s \in M_N\bigr\}, \tag{17}$$
and similar formulas hold for $B$, $C$, and $D$. It is therefore possible to compute these average values exactly without great difficulty, and the following table shows typical results:
$$\begin{array}{r@{\qquad\qquad}r@{\qquad\qquad}r@{\qquad\qquad}r@{\qquad\qquad}r}
N & A'_N & B'_N & C'_N & D'_N \\[2pt]
99 & 19.18 & 68.35 & 42.95 & 0.00 \\
100 & 19.93 & 69.39 & 42.71 & 1.84 \\
999 & 196.16 & 734.66 & 464.53 & 0.00 \\
1000 & 196.94 & 735.80 & 464.16 & 1.92 \\
9999 & 1966.02 & 7428.18 & 4695.54 & 0.00 \\
10000 & 1966.82 & 7429.39 & 4695.06 & 1.97 \\
10001 & 1966.45 & 7430.07 & 4695.84 & 0.00 \\
10002 & 1967.15 & 7430.97 & 4695.95 & 1.73
\end{array}$$
Asymptotically speaking, we may ignore the special subtree sizes in $M_N$, and we find for example that
$$A'_N = \frac{N}{2}\cdot\frac{0}{1} + \frac{N}{4}\cdot\frac{1}{3} + \frac{N}{8}\cdot\frac{3}{7} + \cdots + O(\log N) = (1 - \tfrac{1}{2}\alpha)N + O(\log N), \tag{18}$$

<!-- [Vol. 3 | Book Page 155 | PDF Page 166] -->

where
$$\alpha = \sum_{k \ge 1} \frac{1}{2^k - 1} = 1.60669\,51524\,15291\,76378\,33015\,23190\,92458\,04805-. \tag{19}$$
(This value was first computed to high precision by J. W. Wrench, Jr., using the series transformation of exercise 27. Paul Erdős has proved that $\alpha$ is irrational [*J. Indian Math. Soc.* **12** (1948), 63–66], and Peter Borwein has demonstrated the irrationality of many similar constants [*Proc. Camb. Phil. Soc.* **112** (1992), 141–146].) For large $N$, we may use the approximate formulas
$$\begin{aligned}
A'_N &\approx 0.1967N + (-1)^N 0.3; \\
B'_N &\approx 0.74403N - 1.3\ln N; \\
C'_N &\approx 0.47034N - 0.8\ln N; \\
D'_N &\approx (1.8 \pm 0.2)[N\text{ even}].
\end{aligned} \tag{20}$$
The minimum and maximum values are also readily determined. Only $O(N)$ steps are needed to create the heap (see exercise 23).

This theory nicely explains the heap-creation phase of Algorithm H. But the selection phase is another story, which remains to be written! Let $A''_N$, $B''_N$, $C''_N$, and $D''_N$ denote the average values of $A$, $B$, $C$, and $D$ during the selection phase when $N$ elements are being heapsorted. The behavior of Algorithm H on random input is subject to comparatively little fluctuation about the empirically determined average values
$$\begin{aligned}
A''_N &\approx 0.152N; \\
B''_N &\approx N\lg N - 2.61N; \\
C''_N &\approx \tfrac{1}{2}N\lg N - 1.41N; \\
D''_N &\approx \lg N \pm 2;
\end{aligned} \tag{21}$$
but no adequate theoretical explanation for the behavior of $D''_N$ or for the conjectured constants $0.152$, $2.61$, or $1.41$ has yet been found. The leading terms of $B''_N$ and $C''_N$ have, however, been established in an elegant manner by R. Schaffer and R. Sedgewick; see exercise 30. Schaffer has also proved that the minimum and maximum possible values of $C''_N$ are respectively asymptotic to $\frac{1}{4}N\lg N$ and $\frac{3}{4}N\lg N$.

## EXERCISES

**1.** $[10]$ Is straight selection (Algorithm S) a stable sorting method?

**2.** $[15]$ Why does it prove to be more convenient to select the largest key, then the second-largest, etc., in Algorithm S, instead of first finding the smallest, then the second-smallest, etc.?

**3.** $[M21]$ (a) Prove that if the input to Algorithm S is a random permutation of $\{1, 2, \ldots, N\}$, then the first iteration of steps S2 and S3 yields a random permutation of $\{1, 2, \ldots, N - 1\}$ followed by $N$. (In other words, the presence of each permutation of $\{1, 2, \ldots, N - 1\}$ in $K_1 \ldots K_{N-1}$ is equally likely.) (b) Therefore if $B_N$ denotes the

<!-- [Vol. 3 | Book Page 156 | PDF Page 167] -->

average value of the quantity $B$ in Program S, given randomly ordered input, we have $B_N = H_N - 1 + B_{N-1}$. [*Hint:* See Eq. 1.2.10–(16).]

**4.** ► $[M25]$ Step S3 of Algorithm S accomplishes nothing when $i = j$; is it a good idea to test whether or not $i = j$ before doing step S3? What is the average number of times the condition $i = j$ will occur in step S3 for random input?

**5.** $[20]$ What is the value of the quantity $B$ in the analysis of Program S, when the input is $N \ldots 3\,2\,1$?

**6.** $[M29]$ (a) Let $a_1 a_2 \ldots a_N$ be a permutation of $\{1, 2, \ldots, N\}$ having $C$ cycles, $I$ inversions, and $B$ changes to the right-to-left maxima when sorted by Program S. Prove that $2B \le I + N - C$. [*Hint:* See exercise 5.2.2–1.] (b) Show that $I + N - C \le \lfloor N^2/2 \rfloor$; hence $B$ can never exceed $\lfloor N^2/4 \rfloor$.

**7.** $[M41]$ Find the variance of the quantity $B$ in Program S, as a function of $N$, assuming random input.

**8.** ► $[24]$ Show that if the search for $\max(K_1, \ldots, K_j)$ in step S2 is carried out by examining keys in left-to-right order $K_1, K_2, \ldots, K_j$, instead of going from right to left as in Program S, it is often possible to reduce the number of comparisons needed on the next iteration of step S2. Write a MIX program based on this observation.

**9.** $[M25]$ What is the average number of comparisons performed by the algorithm of exercise 8, for random input?

**10.** $[12]$ What will be the configuration of the tree in Fig. 23 after 14 of the original 16 items have been output?

**11.** $[10]$ What will be the configuration of the tree in Fig. 24 after the element $908$ has been output?

**12.** $[M20]$ How many times will $-\infty$ be compared with $-\infty$ when the bottom-up method of Fig. 23 is used to sort a file of $2^n$ elements into order?

**13.** $[20]$ (J. W. J. Williams.) Step H4 of Algorithm H distinguishes between the three cases $j < r$, $j = r$, and $j > r$. Show that if $K \ge K_{r+1}$ it would be possible to simplify step H4 so that only a two-way branch is made. How could the condition $K \ge K_{r+1}$ be ensured throughout the heapsort process, by modifying step H2?

**14.** $[10]$ Show that simple queues are special cases of priority queues. (Explain how keys can be assigned to the elements so that a largest-in-first-out procedure is equivalent to first-in-first-out.) Is a stack also a special case of a priority queue?

**15.** ► $[M22]$ (B. A. Chartres.) Design a high-speed algorithm that builds a table of the prime numbers $\le N$, making use of a priority queue to avoid division operations. [*Hint:* Let the smallest key in the priority queue be the least odd nonprime number greater than the last odd number considered as a prime candidate. Try to minimize the number of elements in the queue.]

**16.** $[20]$ Design an efficient algorithm that inserts a new key into a given heap of $n$ elements, producing a heap of $n + 1$ elements.

**17.** $[20]$ The algorithm of exercise 16 can be used for heap creation, instead of the “decrease $l$ to $1$” method used in Algorithm H. Do both methods create the same heap when they begin with the same input file?

**18.** ► $[21]$ (R. W. Floyd.) During the selection phase of heapsort, the key $K$ tends to be quite small, so that nearly all of the comparisons in step H6 find $K < K_j$. Show how to modify the algorithm so that $K$ is not compared with $K_j$ in the main loop of the computation, thereby nearly cutting the average number of comparisons in half.

<!-- [Vol. 3 | Book Page 157 | PDF Page 168] -->

**19.** $[21]$ Design an algorithm that *deletes* a given element of a heap of length $N$, producing a heap of length $N - 1$.

**20.** $[M20]$ Prove that (14) gives the special subtree sizes in a heap.

**21.** $[M24]$ Prove that (15) gives the nonspecial subtree sizes in a heap.

**22.** $[20]$ What permutations of $\{1, 2, 3, 4, 5\}$ are transformed into $5\,3\,4\,1\,2$ by the heap-creation phase of Algorithm H?

**23.** $[M28]$ (a) Prove that the length of scan, $B$, in a siftup algorithm never exceeds $\lfloor \lg(r/l) \rfloor$. (b) According to (8), $B$ can never exceed $N\lfloor \lg N \rfloor$ in any particular application of Algorithm H. Find the maximum value of $B$ as a function of $N$, taken over all possible input files. (You must prove that an input file exists such that $B$ takes on this maximum value.)

**24.** $[M24]$ Derive an exact formula for the standard deviation of $B'_N$ (the total length of scan during the heap-creation phase of Algorithm H).

**25.** $[M20]$ What is the average value of the contribution to $C$ made during the siftup pass when $l = 1$ and $r = N$, if $N = 2^{n+1} - 1$?

**26.** $[M30]$ Solve exercise 25, (a) for $N = 26$, (b) for general $N$.

**27.** $[M25]$ (T. Clausen, 1828.) Prove that
$$\sum_{n \ge 1} \frac{x^n}{1 - x^n} = \sum_{n \ge 1} \frac{1 + x^n}{1 - x^n} x^{n^2}.$$
(Setting $x = \frac{1}{2}$ gives a very rapidly converging series for the evaluation of (19).)

**28.** $[35]$ Explore the idea of *ternary heaps*, based on complete ternary trees instead of binary trees. Do ternary heaps sort faster than binary heaps?

**29.** $[26]$ (W. S. Brown.) Design an algorithm for multiplication of polynomials or power series $(a_1 x^{i_1} + a_2 x^{i_2} + \cdots)(b_1 x^{j_1} + b_2 x^{j_2} + \cdots)$, in which the coefficients of the answer $c_1 x^{i_1+j_1} + \cdots$ are generated in order as the input coefficients are being multiplied. [*Hint:* Use an appropriate priority queue.]

**30.** ► $[HM35]$ (R. Schaffer and R. Sedgewick.) Let $h_{nm}$ be the number of heaps on the elements $\{1, 2, \ldots, n\}$ for which the selection phase of heapsort does exactly $m$ promotions. Prove that $h_{nm} \le 2^m \prod_{k=2}^n \lg k$, and use this relation to show that the average number of promotions performed by Algorithm H is $N\lg N + O(N\log\log N)$.

**31.** $[37]$ (J. W. J. Williams.) Show that if two heaps are placed “back to back” in a suitable way, it is possible to maintain a structure in which either the smallest or the largest element can be deleted at any time in $O(\log n)$ steps. (Such a structure may be called a *priority deque*.)

**32.** $[M28]$ Prove that the number of heapsort promotions, $B$, is always at least $\frac{1}{2}N\lg N + O(N)$, if the keys being sorted are distinct. *Hint:* Consider the movement of the largest $\lceil N/2 \rceil$ keys.

**33.** $[21]$ Design an algorithm that merges two disjoint priority queues, represented as leftist trees, into one. (In particular, if one of the given queues contains a single element, your algorithm will insert it into the other queue.)

**34.** $[M41]$ How many leftist trees with $N$ nodes are possible, ignoring the `KEY` values? The sequence begins $1, 1, 2, 4, 8, 17, 38, 87, 203, 482, 1160, \ldots$; show that the number is asymptotically $a b^N N^{-3/2}$ for suitable constants $a$ and $b$, using techniques like those of exercise 2.3.4.4–4.

<!-- [Vol. 3 | Book Page 158 | PDF Page 169] -->

**35.** $[26]$ If `UP` links are added to a leftist tree (see the discussion of triply linked trees in Section 6.2.3), it is possible to delete an arbitrary node `P` from within the priority queue as follows: Replace `P` by the merger of `LEFT(P)` and `RIGHT(P)`; then adjust the `DIST` fields of `P`’s ancestors, possibly swapping left and right subtrees, until either reaching the root or reaching a node whose `DIST` is unchanged.

Prove that this process never requires changing more than $O(\log N)$ of the `DIST` fields, if there are $N$ nodes in the tree, even though the tree may contain very long upward paths.

**36.** $[18]$ (*Least-recently-used page replacement.*) Many operating systems make use of the following type of algorithm: A collection of nodes is subjected to two operations, (i) “using” a node, and (ii) replacing the least-recently-used node by a new node. What data structure makes it easy to ascertain the least-recently-used node?

**37.** $[HM32]$ Let $e_N(k)$ be the expected treewise distance of the $k$th-largest element from the root, in a random heap of $N$ elements, and let $e(k) = \lim_{N \to \infty} e_N(k)$. Thus $e(1) = 0$, $e(2) = 1$, $e(3) = 1.5$, and $e(4) = 1.875$. Find the asymptotic value of $e(k)$ to within $O(k^{-1})$.

**38.** $[M21]$ Find a simple recurrence relation for the multiset $M_N$ of subtree sizes in a heap or in a complete binary tree with $N$ internal nodes.
