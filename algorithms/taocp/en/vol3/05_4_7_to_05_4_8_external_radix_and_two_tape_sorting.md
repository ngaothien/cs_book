<!-- [Vol. 3 | Book Page 343 | PDF Page 354] -->

## \*5.4.7. External Radix Sorting

The previous sections have discussed the process of tape sorting by merging; but there is another way to sort with tapes, based on the radix sorting principle that was once used in mechanical card sorters (see Section 5.2.5). This method is sometimes called distribution sorting, column sorting, pocket sorting, digital sorting, separation sorting, etc.; it turns out to be essentially the *opposite* of merging!

Suppose, for example, that we have four tapes and that there are only eight possible keys: $0, 1, 2, 3, 4, 5, 6, 7$. If the input data is on tape T1, we can begin by transferring all even keys to T3, all odd keys to T4:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Given | $\{0, 1, 2, 3, 4, 5, 6, 7\}$ | --- | --- | --- |
| Pass 1 | --- | --- | $\{0, 2, 4, 6\}$ | $\{1, 3, 5, 7\}$ |

Now we rewind, and read T3 and then T4, putting $\{0, 1, 4, 5\}$ on T1 and $\{2, 3, 6, 7\}$ on T2:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Pass 2 | $\{0, 4\}\{1, 5\}$ | $\{2, 6\}\{3, 7\}$ | --- | --- |

(The notation "$\{0, 4\}\{1, 5\}$" stands for a file that contains some records whose keys are all $0$ or $4$ followed by records whose keys are all $1$ or $5$. Notice that T1 now contains those keys whose middle binary digit is $0$.) After rewinding again and distributing $0, 1, 2, 3$ to T3 and $4, 5, 6, 7$ to T4, we have

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Pass 3 | | | $\{0\}\{1\}\{2\}\{3\}$ | $\{4\}\{5\}\{6\}\{7\}$ |

Now we can finish up by copying T4 to the end of T3. In general, if the keys range from $0$ to $2^k - 1$, we could sort the file in an analogous way using $k$ passes, followed by a final collection phase that copies about half of the data from one tape to another. With six tapes we could use radix $3$ representations in a similar way, to sort keys from $0$ to $3^k - 1$ in $k$ passes.

Partial-pass methods can also be used. For example, suppose that there are ten possible keys $\{0, 1, \dots, 9\}$, and consider the following procedure due to

<!-- [Vol. 3 | Book Page 344 | PDF Page 355] -->

R. L. Ashenhurst [*Theory of Switching*, Progress Report BL-7 (Harvard Univ. Comp. Laboratory: May 1954), I.1–I.76]:

| Phase | T1 | T2 | T3 | T4 | passes |
| :---: | :---: | :---: | :---: | :---: | :---: |
| | $\{0, 1, \dots, 9\}$ | --- | --- | --- | |
| 1 | --- | $\{0, 2, 4, 7\}$ | $\{1, 5, 6\}$ | $\{3, 8, 9\}$ | $1.0$ |
| 2 | $\{0\}$ | --- | $\{1, 5, 6\}\{2, 7\}$ | $\{3, 8, 9\}\{4\}$ | $0.4$ |
| 3 | $\{0\}\{1\}\{2\}$ | $\{6\}\{7\}$ | --- | $\{3, 8, 9\}\{4\}\{5\}$ | $0.5$ |
| 4 | $\{0\}\{1\}\{2\}\{3\}$ | $\{6\}\{7\}\{8\}$ | $\{9\}$ | $\{4\}\{5\}$ | $0.3$ |
| C | $\{0\}\{1\}\{2\}\{3\}\{4\}\dots\{9\}$ | | | | $\underline{0.6}$ |
| | | | | | $2.8$ |

Here C represents the collection phase. If each key value occurs about one-tenth of the time, the procedure above takes only $2.8$ passes to sort ten keys, while the first example required $3.5$ passes to sort only eight keys. Therefore we find that a clever distribution pattern can make a significant difference, for radix sorting as well as for merging.

The distribution patterns in the examples above can conveniently be represented as tree structures:

![Distribution trees for Examples 1 and 2](../../assets/vol3/fig_5_4_7_trees.png)

The circular internal nodes of these trees are numbered $1, 2, 3, \dots$, corresponding to steps $1, 2, 3, \dots$ of the process. Tape names $A, B, C, D$ (instead of T1, T2, T3, T4) have been placed next to the lines of the trees, in order to show where the records go. Square external nodes represent portions of a file that contain only one key, and that key is shown in boldface type just below the node. The lines just above square nodes all carry the name of the output tape ($C$ in the first example, $A$ in the second).

Thus, step 3 of example 1 consists of reading from tape $D$ and writing 1s and 5s on tape $A$, 3s and 7s on tape $B$. It is not difficult to see that the number of passes performed is equal to the *external path length* of the tree divided by the number of external nodes, if we assume that each key occurs equally often.

<!-- [Vol. 3 | Book Page 345 | PDF Page 356] -->

Because of the sequential nature of tape, and the first-in-first-out discipline of forwards reading, we can't simply use *any* labeled tree as the basis of a distribution pattern. In the tree of example 1, data gets written on tape $A$ during step 2 and step 3; it is necessary to use the data written during step 2 before we use the data written during step 3. In general if we write onto a tape during steps $i$ and $j$, where $i < j$, we must use the data written during step $i$ first; when the tree contains two branches of the form

![Two branches with tape label A](../../assets/vol3/fig_5_4_7_branches.png)

we must have $k < l$. Furthermore we cannot write anything onto tape $A$ *between* steps $k$ and $l$, because we must rewind between reading and writing.

The reader who has worked the exercises of Section 5.4.4 will now immediately perceive that the allowable trees for read-forward radix sorting on $T$ tapes are precisely the *strongly $T$-fifo trees*, which characterize read-forward *merge* sorting on $T$ tapes! (See exercise 5.4.4–20.) The only difference is that all of the external nodes on the trees we are considering here have the same tape labels. We could remove this restriction by assuming a final collection phase that transfers all records to an output tape, or we could add that restriction to the rules for $T$-fifo trees by requiring that the initial distribution pass of a merge sort be explicitly represented in the corresponding merge tree.

In other words, *every merge pattern corresponds to a distribution pattern, and every distribution pattern corresponds to a merge pattern.* A moment's reflection shows why this is so: Consider running a merge sort backwards, "unmerging" the final output into subfiles, which are unmerged into others, etc.; finally we will have unmerged the file into $S$ runs. Such a pattern is possible with tapes if and only if the corresponding radix sort distribution pattern, for $S$ keys, is possible. This duality between merging and distribution is almost perfect; it breaks down only in one respect, namely that the input tape must be saved at different times.

The eight-key example treated at the beginning of this section is clearly dual to a balanced merge on four tapes. The ten-key example with partial passes corresponds to the following ten-run merge pattern (if we suppress the copy phases, steps 6–11 in the tree):

$$\begin{array}{lcccc}
& \text{T1} & \text{T2} & \text{T3} & \text{T4} \\
\text{Initial distribution} & 1^4 & 1^3 & 1^1 & 1^2 \\
\quad \text{Tree step 5} & 1^3 & 1^2 & \text{---} & 1^2 3^1 \\
\quad \text{Tree step 4} & 1^2 & 1^1 & 2^1 & 1^2 3^1 \\
\quad \text{Tree step 3} & 1^1 & \text{---} & 2^1 3^1 & 1^1 3^1 \\
\quad \text{Tree step 2} & \text{---} & 4^1 & 3^1 & 3^1 \\
\quad \text{Tree step 1} & 10^1 & \text{---} & \text{---} & \text{---}
\end{array}$$

If we compare this to the radix sort, we see that the methods have essentially the same structure but are reversed in time, with the tape contents also reversed

<!-- [Vol. 3 | Book Page 346 | PDF Page 357] -->

from back to front: $1^2 3^1$ (two runs each of length $1$ followed by one of length $3$) corresponds to $\{3, 8, 9\}\{4\}\{5\}$ (two subfiles containing one key each, preceded by one subfile containing three).

Going the other way, we can in principle construct a radix sort dual to polyphase merge, another one dual to cascade merge, etc. For example, the 21-run polyphase merge on three tapes, illustrated at the beginning of Section 5.4.2, corresponds to the following interesting radix sort:

$$\begin{array}{cccc}
\text{Phase} & \text{T1} & \text{T2} & \text{T3} \\[2pt]
& \{0, 1, \dots, 20\} & \text{---} & \text{---} \\[2pt]
1 & \text{---} & \{0, 2, 4, 5, 7, 9, 10, 12, 13, 15, 17, 18, 20\} & \{1, 3, 6, 8, 11, 14, 16, 19\} \\[4pt]
2 & \{0, 5, 10, 13, 18\} & \text{---} & \begin{matrix} \{1, 3, 6, 8, 11, 14, 16, 19\} \\ \{2, 4, 7, 9, 12, 15, 17, 20\} \end{matrix} \\[8pt]
3 & \begin{matrix} \{0, 5, 10, 13, 18\}\{1, 6, 11, 14, 19\} \\ \{2, 7, 12, 15, 20\} \end{matrix} & \{3, 8, 16\}\{4, 9, 17\} & \text{---} \\[8pt]
4 & \text{---} & \begin{matrix} \{3, 8, 16\}\{4, 9, 17\}\{5, 10, 18\} \\ \{6, 11, 19\}\{7, 12, 20\} \end{matrix} & \{0, 13\}\{1, 14\}\{2, 15\} \\[8pt]
5 & \{8\}\{9\}\{10\}\{11\}\{12\} & \text{---} & \begin{matrix} \{0, 13\}\{1, 14\}\{2, 15\} \\ \{3, 16\}\dots\{7, 20\} \end{matrix} \\[8pt]
6 & \{8\}\{9\}\{10\}\{11\}\{12\}\{13\}\dots\{20\} & \{0\}\{1\}\dots\{7\} & \text{---}
\end{array}$$

The distribution rule used here to decide which keys go on which tapes at each step appears to be magic, but in fact it has a simple connection with the Fibonacci number system. (See exercise 2.)

**Reading backwards.** Duality between radix sorting and merging applies also to algorithms that read tapes backwards. We have defined "$T$-lifo trees" in Section 5.4.4, and it is easy to see that they correspond to radix sorts as well as to merge sorts.

A read-backward radix sort was actually considered by John Mauchly already in 1946, in one of the first papers ever to be published about sorting (see Section 5.5); Mauchly essentially gave the following construction:

$$\begin{array}{lcccc}
\text{Phase} & \text{T1} & \text{T2} & \text{T3} & \text{T4} \\
& \text{---} & \{0, 1, 2, \dots, 9\} & \text{---} & \text{---} \\
1 & \{4, 5\} & \text{---} & \{2, 3, 6, 7\} & \{0, 1, 8, 9\} \\
2 & \{4, 5\}\{2, 7\} & \{3, 6\} & \text{---} & \{0, 1, 8, 9\} \\
3 & \{4, 5\}\{2, 7\}\{0, 9\} & \{3, 6\}\{1, 8\} & \text{---} & \text{---} \\
4 & \{4, 5\}\{2, 7\} & \{3, 6\}\{1, 8\} & \{9\} & \{0\} \\
\multispan{5}{\dotfill} \\
8 & \text{---} & \text{---} & \{9\}\{8\}\{7\}\{6\}\{5\} & \{0\}\{1\}\{2\}\{3\}\{4\} \\
\text{C} & \text{---} & \text{---} & \text{---} & \{0\}\{1\}\{2\}\{3\}\{4\}\{5\}\dots\{9\}
\end{array}$$

His scheme is not the most efficient one possible, but it is interesting because it shows that partial pass methods were considered for radix sorting already in 1946, although they did not appear in the literature for merging until about 1960.

An efficient construction of read-backward distribution patterns has been suggested by A. Bayes [*CACM* **11** (1968), 491–493]: Given $P + 1$ tapes and $S$ keys, divide the keys into $P$ subfiles each containing $\lfloor S / P \rfloor$ or $\lceil S / P \rceil$ keys,

<!-- [Vol. 3 | Book Page 347 | PDF Page 358] -->

and apply this procedure recursively to each subfile. When $S < 2P$, one subfile should consist of the smallest key alone, and it should be written onto the output file. (R. M. Karp's general preorder construction, which appears at the end of Section 5.4.4, includes this method as a special case.)

Backward reading makes merging a little more complicated because it reverses the order of runs. There is a corresponding effect on radix sorting: The outcome is stable or "anti-stable" depending on what level is reached in the tree. After a read-backward radix sort in which some of the external nodes are at odd levels and some are at even levels, the relative order of different records with equal keys will be the *same* as the original order for some keys, but it will be the *opposite* of the original order for the other keys. (See exercise 6.)

*Oscillating* merge sorts have their counterparts too, under duality. In an *oscillating radix sort* we continue to separate out the keys until reaching subfiles that have only one key or are small enough to be internally sorted; such subfiles are sorted and written onto the output tape, then the separation process is resumed. For example, if we have three work tapes and one output tape, and if the keys are binary numbers, we may start by putting keys of the form $0x$ on tape T1, keys $1x$ on T2. If T1 receives more than one memory load, we scan it again and put $00x$ on T2 and $01x$ on T3. Now if the $00x$ subfile is short enough to be internally sorted, we do so and output the result, then continue by processing the $01x$ subfile. Such a method was called a "cascading pseudo-radix sort" by E. H. Friend [*JACM* **3** (1956), 157–159]; it was developed further by H. Nagler [*JACM* **6** (1959), 459–468], who gave it the colorful name "amphisbaenic sort," and by C. H. Gaudette [*IBM Tech. Disclosure Bull.* **12** (April 1970), 1849–1853].

**Does radix sorting beat merging?** One important consequence of the duality principle is that *radix sorting is usually inferior to merge sorting.* This happens because the technique of replacement selection gives merge sorting a definite advantage; there is no apparent way to arrange radix sorts so that we can make use of internal sorts encompassing more than one memory load at a time. Indeed, the oscillating radix sort will often produce subfiles that are somewhat smaller than one memory load, so the distribution pattern will correspond to a tree with many more external nodes than would be present if merging and replacement selection were used. Consequently the external path length of the tree — the sorting time — will be increased. (See exercise 5.3.1–33.)

On the other hand, external radix sorting does have its uses. Suppose, for example, that we have a file containing the names of all employees of a large corporation, in alphabetic order; the corporation has 10 divisions, and it is desired to sort the file by division, *retaining* the alphabetic order of the employees in each division. This is a perfect situation in which to apply a stable radix sort, if the file is long, since the number of records that belong to each of the 10 divisions is likely to be more than the number of records that would be obtained in initial runs produced by replacement selection. In general, if the range of key values is so small that the collection of records having a given key is expected to fill the internal memory more than twice, it is wise to use a radix sort technique.

<!-- [Vol. 3 | Book Page 348 | PDF Page 359] -->

We have seen in Section 5.2.5 that *internal* radix sorting is superior to merging, on certain high-speed computers, because the inner loop of the radix sort algorithm avoids complicated branching. If the external memory is especially fast, it may be impossible for such machines to merge data rapidly enough to keep up with the input/output equipment. Radix sorting may therefore turn out to be superior to merging in such a situation, especially if the keys are known to be uniformly distributed.

### EXERCISES

- **1.** $[20]$ The general $T$-tape balanced merge with parameter $P$, $1 \le P < T$, was defined near the beginning of Section 5.4. Show that this corresponds to a radix sort based on a mixed radix system.

- **2.** $[M28]$ The text illustrates the three-tape polyphase radix sort for 21 keys. Generalize to the case of $F_n$ keys; explain what keys appear on what tapes at the end of each phase. [*Hint:* Consider the Fibonacci number system, exercise 1.2.8–34.]

- **3.** $[M35]$ Extend the results of exercise 2 to the polyphase radix sort on four or more tapes. (See exercise 5.4.2–10.)

- **4.** $[M23]$ Prove that Ashenhurst's distribution pattern is the best way to sort 10 keys on four tapes without reading backwards, in the sense that the associated tree has minimum external path length over all strongly 4-fifo trees. (Thus, it is essentially the best method if we ignore rewind time.)

- **5.** $[15]$ Draw the 4-lifo tree corresponding to Mauchly's read-backwards radix sort for 10 keys.

- ► **6.** $[20]$ A certain file contains two-digit keys $00, 01, \dots, 99$. After performing Mauchly's radix sort on the least significant digits, we can repeat the same scheme on the most significant digits, interchanging the roles of tapes T2 and T4. In what order will the keys finally appear on T2?

- **7.** $[21]$ Does the duality principle apply also to multireel files?

---

## \*5.4.8. Two-Tape Sorting

Since we need three tapes to carry out a merge process without excessive tape motion, it is interesting to speculate about how we could preform \[sic: perform\] a reasonable external sort using only two tapes.

One approach, suggested by H. B. Demuth in 1956, is sort of a combined replacement-selection and bubble sort. Assume that the input is on tape T1, and begin by reading $P + 1$ records into memory. Now output the record whose key is smallest, to tape T2, and replace it by the next input record. Continue outputting a record whose key is currently the smallest in memory, maintaining a selection tree or a priority queue of $P + 1$ elements. When the input is finally exhausted, the largest $P$ keys of the file will be present in memory; output them in ascending order. Now rewind both tapes and repeat the process by reading from T2 and writing to T1; each such pass puts at least $P$ more records into their proper place. A simple test can be built into the program that determines when the entire file is in sort. At most $\lceil (N - 1) / P \rceil$ passes will be necessary.

<!-- [Vol. 3 | Book Page 349 | PDF Page 360] -->

A few moments' reflection shows that each pass of this procedure is essentially equivalent to $P$ consecutive passes of the bubble sort (Algorithm 5.2.2B). If an element has $P$ or more inversions, it will be smaller than everything in the tree when it is input, so it will be output immediately — thereby losing $P$ inversions. If an element has fewer than $P$ inversions, it will go into the selection tree and will be output before all greater keys — thereby losing all its inversions. When $P = 1$, this is exactly what happens in the bubble sort, by Theorem 5.2.2I.

The total number of passes will therefore be $\lceil I / P \rceil$, where $I$ is the maximum number of inversions of any element. By the theory developed in Section 5.2.2, the average value of $I$ is $N - \sqrt{\pi N / 2} + 2/3 + O(1 / \sqrt{N})$.

If the file is not too much larger than the memory size, or if it is nearly in order to begin with, this order-$P$ bubble sort will be fairly rapid; in fact, such a method might be advantageous even when extra tape units are available, because scratch tapes must be mounted by a human operator. But a two-tape bubble sort will run quite slowly on fairly long, randomly ordered files, since its average running time will be approximately proportional to $N^2$.

Let us consider how this method might be implemented for the 100,000-record example of Section 5.4.6. We need to choose $P$ intelligently, in order to compensate for interblock gaps while doing simultaneous reading, writing, and computing. Since the example assumes that each record is 100 characters long and that 100,000 characters will fit into memory, we can make room for two input buffers and two output buffers of size $B$ by setting

$$100(P + 1) + 4B = 100000. \tag{1}$$

Using the notation of Section 5.4.6, the running time for each pass will be about

$$N C \omega \tau (1 + \rho), \qquad \omega = (B + \gamma) / B. \tag{2}$$

Since the number of passes is inversely proportional to $P$, we want to choose $B$ to be a multiple of $100$ that minimizes the quantity $\omega / P$. Elementary calculus shows that this occurs when $B$ is approximately $\sqrt{24975\gamma + \gamma^2} - \gamma$, so we take $B = 3000$, $P = 879$. Setting $N = 100000$ in the formulas above shows that the number of passes $\lceil I / P \rceil$ will be about $114$, and the total estimated running time will be approximately $8.57$ hours (assuming for convenience that the initial input and the final output also have $B = 3000$). This represents approximately $0.44$ reelfuls of data; a full reel would take about five times as long. Some improvements could be made if the algorithm were interrupted periodically, writing the records with largest keys onto an auxiliary tape that is dismounted, since such records are merely copied back and forth once they have been put into order.

**Application of quicksort.** Another internal sorting method that traverses the data in a nearly sequential manner is the partition exchange or quicksort procedure, Algorithm 5.2.2Q. Can we adapt it to two tapes? [N. B. Yoash, *CACM* **8** (1965), 649.]

It is not difficult to see how this can indeed be done, using backward reading. Assume that the two tapes are numbered $0$ and $1$, and imagine that the file is

<!-- [Vol. 3 | Book Page 350 | PDF Page 361] -->

laid out as follows:

![Two-tape stack layout](../../assets/vol3/fig_5_4_8_tapes.png)

Each tape serves as a stack; putting them together like this makes it possible to view the file as a linear list in which we can move the current position left or right by copying from one stack to the other. The following recursive subroutines define a suitable sorting procedure:

- `SORT00` [Sort the top subfile on tape 0 and return it to tape 0].  
  If the subfile fits in the internal memory, sort it internally and return it to tape. Otherwise select one record $R$ from the subfile, and let its key be $K$. Reading backwards on tape 0, copy all records whose key is $> K$, forming a new subfile on the top of tape 1. Now read forward on tape 0, copying all records whose key is $= K$ onto tape 1. Then read backwards again, copying all records whose key is $< K$ onto tape 1. Complete the sort by executing `SORT10` on the $< K$ keys, then copying the $= K$ keys to tape 0, and finally executing `SORT10` on the $> K$ keys.

- `SORT01` [Sort the top subfile on tape 0 and write it on tape 1].  
  Same as `SORT00`, but the final "`SORT10`" is changed to "`SORT11`" followed by copying the $\le K$ keys to tape 1.

- `SORT10` [Sort the top subfile on tape 1 and write it on Tape 0].  
  Same as `SORT01`, interchanging $0$ with $1$ and $<$ with $>$.

- `SORT11` [Sort the top subfile on tape 1 and return it to tape 1].  
  Same as `SORT00`, interchanging $0$ with $1$ and $<$ with $>$.

The recursive nature of these subroutines can be handled without difficulty by storing appropriate control information on the tapes.

The running time for this algorithm can be estimated as follows, if we assume that the data are in random order, with negligible probability of equal keys. Let $M$ be the number of records that fit into internal memory. Let $X_N$ be the average number of records read while applying `SORT00` or `SORT11` to a subfile of $N$ records, when $N > M$, and let $Y_N$ be the corresponding quantity for `SORT01` or `SORT10`. Then we have

$$\begin{aligned}
X_N &= \begin{cases}
0, & \text{if } N \le M; \\
3N + 1 + \frac{1}{N} \sum_{0 \le k < N} (Y_k + Y_{N - 1 - k}), & \text{if } N > M;
\end{cases} \\[4pt]
Y_N &= \begin{cases}
0, & \text{if } N \le M; \\
3N + 2 + \frac{1}{N} \sum_{0 \le k < N} (Y_k + X_{N - 1 - k} + k), & \text{if } N > M.
\end{cases}
\end{aligned} \tag{3}$$

The solution to these recurrences (see exercise 2) shows that the total amount of tape reading during the external partitioning phases will be $6\frac{2}{3} N \ln N + O(N)$, on the average, as $N \to \infty$. We also know from Eq. 5.2.2–(25) that the average number of internal sort phases will be $2(N + 1)/(M + 2) - 1$.

<!-- [Vol. 3 | Book Page 351 | PDF Page 362] -->

If we apply this analysis to the 100,000-record example of Section 5.4.6, using 25,000-character buffers and assuming that the sorting time is $2n C \omega \tau$ for a subfile of $n \le M = 1000$ records, we obtain an average sorting time of approximately $103$ minutes (including the final rewind as in Chart A). Thus the quicksort method isn't bad, on the average; but of course its *worst* case turns out to be even more awful than the bubble sort discussed above. Randomization will make the worst case extremely unlikely.

**Radix sorting.** The radix exchange method (Algorithm 5.2.2R) can be adapted to two-tape sorting in a similar way, since it is so much like quicksort. The trick that makes both of these methods work is the idea of reading a file more than once, something we never did in our previous tape algorithms.

The same trick can be used to do a conventional least-significant-digit-first radix sort on two tapes. Given the input data on T1, we copy all records onto T2 whose key ends with $0$ in binary notation; then after rewinding T1 we read it again, copying the records whose key ends with $1$. Now both tapes are rewound and a similar pair of passes is made, interchanging the roles of T1 and T2, and using the *second* least significant binary digit. At this point T1 will contain all records whose keys are $(\dots 00)_2$, followed by those whose keys are $(\dots 01)_2$, then $(\dots 10)_2$, then $(\dots 11)_2$. If the keys are $b$ bits long, we need only $2b$ passes over the file in order to complete the sort.

Such a radix sort could be applied only to the *leading* $b$ bits of the keys, for some judiciously chosen number $b$; that would reduce the number of inversions by a factor of about $2^b$, if the keys were uniformly distributed, so a few passes of the $P$-way bubble sort could then be used to complete the job. This approach reads tape in the forward direction only.

A novel but somewhat more complicated approach to two-tape distribution sorting has been suggested by A. I. Nikitin and L. I. Sholmov [*Kibernetika* **2**, 6 (1966), 79–84]. Counts are made of the number of keys having each possible configuration of leading bits, and artificial keys $\kappa_1, \kappa_2, \dots, \kappa_M$ based on these counts are constructed so that the number of actual keys lying between $\kappa_i$ and $\kappa_{i+1}$ is between predetermined limits $P_1$ and $P_2$, for each $i$. Thus, $M$ lies between $\lceil N / P_2 \rceil$ and $\lceil N / P_1 \rceil$. If the leading bit counts do not give sufficient information to determine such $\kappa_1, \kappa_2, \dots, \kappa_M$, one or more further passes are made to count the frequency of less significant bit patterns, for certain configurations of most significant bits. After the table of artificial keys $\kappa_1, \kappa_2, \dots, \kappa_M$ has been constructed, $2\lceil \lg M \rceil$ further passes will suffice to complete the sort. (This method requires memory space proportional to $N$, so it can't be used for external sorting as $N \to \infty$. In practice we would not use the technique for multireel files, so $M$ will be comparatively small and the table of artificial keys will fit comfortably in memory.)

**Simulation of more tapes.** F. C. Hennie and R. E. Stearns have devised a general technique for simulating $k$ tapes on only two tapes, in such a way that the tape motion required is increased by a factor of only $O(\log L)$, where $L$ is the maximum distance to be traveled on any one tape [*JACM* **13** (1966), 533–546].

<!-- [Vol. 3 | Book Page 352 | PDF Page 363] -->

![Fig. 86. Layout of tape T1 in the Hennie–Stearns construction; nonblank zones are shaded.](../../assets/vol3/fig_5_4_8_86.png)

**Fig. 86.** Layout of tape T1 in the Hennie–Stearns construction; nonblank zones are shaded.

Their construction can be simplified slightly in the case of sorting, as in the following method suggested by R. M. Karp.

We shall simulate an ordinary four-tape balanced merge, using two tapes T1 and T2. The first of these, T1, holds the simulated tape contents in a way that may be diagrammed as in Fig. 86; we imagine that the data is written in four "tracks," one for each simulated tape. (In actual fact the tape doesn't have such tracks; blocks $1, 5, 9, 13, \dots$ are thought of as Track 1, blocks $2, 6, 10, 14, \dots$ as Track 2, etc.) The other tape, T2, is used only for auxiliary storage, to help move things around on T1.

The blocks of each track are divided into *zones*, containing, respectively, $1, 2, 4, 8, \dots, 2^k, \dots$ blocks per zone. Zone $k$ on each track is either filled with exactly $2^k$ blocks of data, or it is completely blank. In Fig. 86, for example, Track 1 has data in zones 1 and 3; Track 2 in zones 0, 1, 2; Track 3 in zones 0 and 2; Track 4 in zone 1; and the other zones are blank.

Suppose that we are merging data from Tracks 1 and 2 to Track 3. The internal computer memory contains two buffers used for input to a two-way merge, plus a third buffer for output. When the input buffer for Track 1 becomes empty, we can refill it as follows: Find the first nonempty zone on Track 1, say zone $k$, and copy its first block into the input buffer; then copy the other $2^k - 1$ blocks of data onto T2, and move them to zones $0, 1, \dots, k - 1$ of Track 1. (Zones $0, 1, \dots, k - 1$ are now full and zone $k$ is blank.) An analogous procedure is used to refill the input buffer for Track 2, whenever it becomes empty. When the output buffer is ready to be written on Track 3, we reverse the process, scanning across T1 to find the first *blank* zone on Track 3, say zone $k$, while copying the data from zones $0, 1, \dots, k - 1$ onto T2. The data on T2, augmented by the contents of the output buffer, is now used to fill zone $k$ of Track 3.

This procedure requires the ability to write in the middle of tape T1, without destroying subsequent information on that tape. As in the case of read-forward oscillating sort (Section 5.4.5), it is possible to do this reliably if suitable precautions are taken.

The amount of tape motion required to bring $2^l - 1$ blocks of Track 1 into memory is $\sum_{0 \le k < l} 2^{l - 1 - k} \cdot c \cdot 2^k = c l 2^{l-1}$, for some constant $c$, since we scan up to zone $k$ only once in every $2^k$ steps. Thus each merge pass requires $O(N \log N)$ steps. Since there are $O(\log N)$ passes in a balanced merge, the total time to

<!-- [Vol. 3 | Book Page 353 | PDF Page 364] -->

sort is guaranteed to be $O(N(\log N)^2)$ in the worst case; this is asymptotically much better than the worst case of quicksort.

But this method wouldn't work very well if we applied it to the 100,000-record example of Section 5.4.6, since the information specified for tape T1 would overflow the contents of one tape reel. Even if we ignore this fact, and if we use optimistic assumptions about read/write/compute overlap and interblock gap lengths, etc., we find that roughly 37 hours would be required to complete the sort! So this method is purely of academic interest; the constant in $O(N(\log N)^2)$ is much too high to be satisfactory when $N$ is in a practical range.

**One-tape sorting.** Could we live with only one tape? It is not difficult to see that the order-$P$ bubble sort described above could be converted into a one-tape sort, but the result would be ghastly.

H. B. Demuth [Ph.D. thesis (Stanford University, 1956), 85] observed that a computer with bounded internal memory cannot reduce the number of inversions of a permutation by more than a bounded amount as it moves a bounded distance on tape; hence every one-tape sorting algorithm must take at least $N^2 d$ units of time on the average, for some positive constant $d$ that depends on the computer configuration.

R. M. Karp has pursued this topic in a very interesting way, discovering an essentially *optimum* way to sort with one tape. It is convenient to discuss Karp's algorithm by reformulating the problem as follows: *What is the fastest way to transport people between floors using a single elevator?* [See *Combinatorial Algorithms*, edited by Randall Rustin (Algorithmics Press, 1972), 17–21.]

Consider a building with $n$ floors, having room for exactly $b$ people on each floor. The building contains no doors, windows, or stairs, but it does have an elevator that can stop on each floor. There are $bn$ people in the building, and exactly $b$ of them want to be on each particular floor. The elevator holds at most $m$ people, and it takes one unit of time to go from floor $i$ to floor $i + 1$. We wish to find the quickest way to get all the people onto the proper floors, if the elevator is required to start and finish on floor 1.

The connection between this elevator problem and one-tape sorting is not hard to see: The people are the records and the building is the tape. The floors are individual blocks on the tape, and the elevator is the internal computer memory. A computer program has more flexibility than an elevator operator (it can, for example, duplicate people, or temporarily chop them into two parts on different floors, etc.); but the solution below solves the problem in the fastest conceivable time without doing such operations.

The following two auxiliary tables are required by Karp's algorithm.

$$\begin{aligned}
u_k,\ 1 \le k \le n\text{:} &\ \text{Number of people on floors } \le k \text{ whose destination is } > k; \\
d_k,\ 1 \le k \le n\text{:} &\ \text{Number of people on floors } \ge k \text{ whose destination is } < k.
\end{aligned} \tag{4}$$

When the elevator is empty, we always have $u_k = d_{k+1}$ for $1 \le k < n$, since there are $b$ people on every floor; the number of misfits on floors $\{1, \dots, k\}$ must equal the corresponding number on floors $\{k + 1, \dots, n\}$. By definition, $u_n = d_1 = 0$.

<!-- [Vol. 3 | Book Page 354 | PDF Page 365] -->

![Fig. 87. Karp's elevator algorithm.](../../assets/vol3/fig_5_4_8_87.png)

**Fig. 87.** Karp's elevator algorithm.

It is clear that the elevator must make at least $\lceil u_k / m \rceil$ trips from floor $k$ to floor $k + 1$, for $1 \le k < n$, since only $m$ passengers can ascend on each trip. Similarly it must make at least $\lceil d_k / m \rceil$ trips from floor $k$ to floor $k - 1$. Therefore the elevator must necessarily take at least

$$\sum_{k=1}^n (\lceil u_k / m \rceil + \lceil d_k / m \rceil) \tag{5}$$

units of time on any correct schedule. Karp discovered that this lower bound can actually be achieved, when $u_1, \dots, u_{n-1}$ are nonzero.

**Theorem K.** *If $u_k > 0$ for $1 \le k < n$, there is an elevator schedule that delivers everyone to the correct floor in the minimum time $(5)$.*

*Proof.* Assume that there are $m$ extra people in the building; they start in the elevator and their destination floor is artificially set to $0$. The elevator can operate according to the following algorithm, starting with $k$ (the current floor) equal to $1$:

- **K1.** [Move up.] From among the $b + m$ people currently in the elevator or on floor $k$, those $m$ with the highest destinations get into the elevator, and the others remain on floor $k$.

  Let there be $u$ people now in the elevator whose destination is $> k$, and $d$ whose destination is $\le k$. (It will turn out that $u = \min(m, u_k)$; if $u_k < m$ we may therefore be transporting some people away from their destination. This represents their sacrifice to the common good.) Decrease $u_k$ by $u$, increase $d_{k+1}$ by $d$, and then increase $k$ by $1$.

- **K2.** [Still going up?] If $u_k > 0$, return to step K1.

- **K3.** [Move down.] From among the $b + m$ people currently in the elevator or on floor $k$, those $m$ with the lowest destinations get into the elevator, and the others remain on floor $k$.

  Let there be $u$ people now in the elevator whose destination is $\ge k$, and $d$ whose destination is $< k$. (It will always turn out that $u = 0$ and $d = m$, but the algorithm is described here in terms of general $u$ and $d$ in order to make the proof a little clearer.) Decrease $d_k$ by $d$, increase $u_{k-1}$ by $u$, and then decrease $k$ by $1$.

<!-- [Vol. 3 | Book Page 355 | PDF Page 366] -->

![Fig. 88. An optimum way to rearrange people using a small, slow elevator. (People are each represented by the number of their destination floor.)](../../assets/vol3/fig_5_4_8_88.png)

**Fig. 88.** An optimum way to rearrange people using a small, slow elevator. (People are each represented by the number of their destination floor.)

- **K4.** [Still going down?] If $k > 1$ and $u_{k-1} > 0$, return to step K3. If $k = 1$ and $u_1 = 0$, terminate the algorithm (everyone has arrived safely and the $m$ "extras" are back in the elevator). Otherwise return to step K2.

Figure 88 shows an example of this algorithm, with a nine-floor building and $b = 2$, $m = 3$. Note that one of the 6s is temporarily transported to floor 7, in spite of the fact that the elevator travels the minimum possible distance. The idea of testing $u_{k-1}$ in step K4 is the crux of the algorithm, as we shall see.

To verify the validity of this algorithm, we note that steps K1 and K3 always keep the $u$ and $d$ tables $(4)$ up to date, if we regard the people in the elevator as being on the "current" floor $k$. It is now possible to prove by induction that the following properties hold at the beginning of each step:

$$\begin{align}
u_l &= d_{l+1}, && \text{for } k \le l < n; \tag{6} \\
u_l &= d_{l+1} - m, && \text{for } 1 \le l < k; \tag{7} \\
u_{l+1} &= 0, && \text{if } u_l = 0 \text{ and } k \le l < n. \tag{8}
\end{align}$$

Furthermore, at the beginning of step K1, the $\min(u_k, m)$ people with highest destinations, among all people on floors $\le k$ with destination $> k$, are in the elevator or on floor $k$. At the beginning of step K3, the $\min(d_k, m)$ people with lowest destinations, among all people on floors $\ge k$ with destination $< k$, are in the elevator or on floor $k$.

From these properties it follows that the parenthesized remarks in steps K1 and K3 are valid. Each execution of step K1 therefore decreases $\lceil u_k / m \rceil$ by $1$ and leaves $\lceil d_{k+1} / m \rceil$ unchanged; each execution of K3 decreases $\lceil d_k / m \rceil$ by $1$ and leaves $\lceil u_{k-1} / m \rceil$ unchanged. The algorithm must therefore terminate in a finite number of steps, and everybody must then be on the correct floor because of $(6)$ and $(8)$. $\blacksquare$

<!-- [Vol. 3 | Book Page 356 | PDF Page 367] -->

When $u_k = 0$ and $u_{k+1} > 0$ we have a "disconnected" situation; the elevator must journey up to floor $k + 1$ in order to rearrange the people up there, even though nobody wants to move from floors $\le k$ to floors $\ge k + 1$. Without loss of generality, we may assume that $u_{n-1} > 0$; then every valid elevator schedule must include at least

$$2 \sum_{1 \le k < n} \max(1, \lceil u_k / m \rceil) \tag{9}$$

moves, since we require the elevator to return to floor 1. A schedule achieving this lower bound is readily constructed (exercise 4).

### EXERCISES

- **1.** $[20]$ The order-$P$ bubble sort discussed in the text uses only forward reading and rewinding. Can the algorithm be modified to take advantage of *backward* reading?

- **2.** $[M26]$ Find explicit closed-form solutions for the numbers $X_N$, $Y_N$ defined in $(3)$. [*Hint:* Study the solution to Eq. 5.2.2–(19).]

- **3.** $[38]$ Is there a two-tape sorting method, based only on comparisons of keys (not digital properties), whose tape motion is $O(N \log N)$ in the worst case, when sorting $N$ records? [Quicksort achieves this on the average, but not in the worst case, and the Hennie–Stearns method (Fig. 86) achieves $O(N(\log N)^2)$.]

- **4.** $[M23]$ In the elevator problem, suppose there are indices $p$ and $q$, with $q \ge p + 2$, $u_p > 0$, $u_q > 0$, and $u_{p+1} = \dots = u_{q-1} = 0$. Explain how to construct a schedule requiring at most $(9)$ units of time.

- ► **5.** $[M23]$ True or false: After step K1 of the algorithm in Theorem K, nobody on the elevator has a lower destination than any person on floors $< k$.

- **6.** $[M30]$ (R. M. Karp.) Generalize the elevator problem (Fig. 87) to the case that there are $b_j$ passengers initially on floor $j$, and $b'_j$ passengers whose destination is floor $j$, for $1 \le j \le n$. Show that a schedule exists that takes $2 \sum_{k=1}^{n-1} \max(1, \lceil u_k / m \rceil, \lceil d_{k+1} / m \rceil)$ units of time, never allowing more than $\max(b_j, b'_j)$ passengers to be on floor $j$ at any one time. [*Hint:* Introduce fictitious people, if necessary, to make $b_j = b'_j$ for all $j$.]

- **7.** $[M40]$ (R. M. Karp.) Generalize the problem of exercise 6, replacing the linear path of an elevator by a network of roads to be traveled by a bus, given that the network forms any *free tree*. The bus has finite capacity, and the goal is to transport passengers to their destinations in such a way that the bus travels a minimum distance.

- **8.** $[M32]$ Let $b = 1$ in the elevator problem treated in the text. How many permutations of the $n$ people on the $n$ floors will make $u_k \le 1$ for $1 \le k \le n$ in $(4)$? [For example, $3\ 1\ 4\ 5\ 9\ 2\ 6\ 8\ 7$ is such a permutation.]

- ► **9.** $[M25]$ Find a significant connection between the "cocktail-shaker sort" described in Section 5.2.2, Fig. 16, and the numbers $u_1, u_2, \dots, u_n$ of $(4)$ in the case $b = 1$.

- **10.** $[20]$ How would you sort a multireel file with only two tapes?
