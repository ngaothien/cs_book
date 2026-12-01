<!-- [Vol. 3 | Book Page 356 | PDF Page 367] -->
# \*5.4.9. Disks and Drums

So far we have considered tapes as the vehicles for external sorting, but more flexible types of mass storage devices are generally available. Although such "bulk memory" or "direct-access storage" units come in many different forms, they may be roughly characterized by the following properties:

<!-- [Vol. 3 | Book Page 357 | PDF Page 368] -->
- i) Any specified part of the stored information can be accessed quickly.
- ii) Blocks of consecutive words can be transmitted rapidly between the internal and external memory.

Magnetic tape satisfies (ii) but not (i), because it takes a long time to get from one end of a tape to the other.

Every external memory unit has idiosyncrasies that ought to be studied carefully before major programs are written for it; but technology changes so rapidly, it is impossible to give a complete discussion here of all the available varieties of hardware. Therefore we shall consider only some typical memory devices that illustrate useful approaches to the sorting problem.

One of the most common types of external memories satisfying (i) and (ii) is a disk device (see Fig. 89). Data is kept on a number of rapidly rotating circular disks, covered with magnetic material; a comb-like access arm, containing one or more "read/write heads" for each disk surface, is used to store and retrieve the information. Each individual surface is divided into concentric rings called *tracks*, so that an entire track of data passes a read/write head every time the disk completes one revolution. The access arm can move in and out, shifting the read/write heads from track to track; but this motion takes time. A set of tracks that can be read or written without repositioning the access arm is called a *cylinder*. For example, Fig. 89 illustrates a disk unit that has just one read/write head per surface; the light gray circles show one of the cylinders, consisting of all tracks currently being scanned by the read/write heads.

![Fig. 89. A disk device.](../../assets/vol3/fig_05_89_disk_device.png)

**Fig. 89.** A disk device.

To fix the ideas, let us consider hypothetical `MIXTEC` disk units, for which

$$\begin{aligned}
1\text{ track} &= 5000\text{ characters} \\
1\text{ cylinder} &= \phantom{50}20\text{ tracks} \\
1\text{ disk unit} &= \phantom{5}200\text{ cylinders}
\end{aligned}$$

Such a disk unit contains 20 million characters, slightly less than the amount of data that can be stored on a single `MIXT` magnetic tape. On some machines, tracks near the center have fewer characters than tracks near the rim; this tends

<!-- [Vol. 3 | Book Page 358 | PDF Page 369] -->
to make the programming much more complicated, and `MIXTEC` fortunately avoids such problems. (See Section 5.4.6 for a discussion of `MIXT` tapes. As in that section, we are studying classical techniques by considering machine characteristics that were typical of the early 1970s; modern disks are much bigger and faster.)

The amount of time required to read or write on a disk device is essentially the sum of three quantities:
- seek time (the time to move the access arm to the proper cylinder);
- latency time (rotational delay until the read/write head reaches the right spot);
- transmission time (rotational delay while the data passes the read/write head).

On `MIXTEC` devices the seek time required to go from cylinder $i$ to cylinder $j$ is $25 + \frac{1}{2}|i - j|$ milliseconds. If $i$ and $j$ are randomly selected integers between 1 and 200, the average value of $|i - j|$ is $2\binom{201}{3}/200^2 \approx 66.7$, so the average seek time is about $60\text{ ms}$. `MIXTEC` disks rotate once every $25\text{ ms}$, so the latency time averages about $12.5\text{ ms}$. The transmission time for $n$ characters is $(n/5000) \times 25\text{ ms} = 5n\,\mu\text{s}$. (This is about $3\frac{1}{3}$ times as fast as the transmission rate of the `MIXT` tapes that were used in the examples of Section 5.4.6.)

Thus the main differences between `MIXTEC` disks and `MIXT` tapes are these:
- a) Tapes can only be accessed sequentially.
- b) Individual disk operations tend to require significantly more overhead (seek time + latency time compared to stop/start time).
- c) The disk transmission rate is faster.

By using clever merge patterns on tape, we were able to compensate somewhat for disadvantage (a). Our goal now is to think of some clever algorithms for disk sorting that will compensate for disadvantage (b).

**Overcoming latency time.** Let us consider first the problem of minimizing the delays caused by the fact that the disks aren't always positioned properly when we want to start an I/O command. We can't make the disk spin faster, but we can still apply some tricks that reduce or even eliminate all of the latency time. The addition of more access arms would obviously help, but that would be an expensive hardware modification. Here are some software ideas:

- If we read or write several tracks of a cylinder at a time, we avoid the latency time (*and* the seek time) on all tracks but the first. In general it is often possible to synchronize the computing time with the disk movement in such a way that a sequence of input/output instructions can be carried out without latency delays.
- Consider the problem of reading half a track of data (Fig. 90): If the read command begins when the heads are at axis $A$, there is no latency delay, and the total time for reading is just the transmission time, $\frac{1}{2} \times 25\text{ ms}$. If the command begins with the heads at $B$, we need $\frac{1}{4}$ of a revolution for latency and $\frac{1}{2}$ for transmission, totalling $\frac{3}{4} \times 25\text{ ms}$. The most interesting case occurs when the

<!-- [Vol. 3 | Book Page 359 | PDF Page 370] -->
![Fig. 90. Analysis of the latency time when reading half of a track.](../../assets/vol3/fig_05_90_latency_half_track.png)

**Fig. 90.** Analysis of the latency time when reading half of a track.

heads are initially at $C$: With proper hardware and software we need *not* waste $\frac{3}{4}$ of a revolution for latency delay. Reading can begin immediately, into the second half of the input buffer; then after a $\frac{1}{2} \times 25\text{ ms}$ pause, reading can resume into the first half of the buffer, so that the instruction is completed when axis $C$ is reached again. In a similar manner, we can ensure that the total latency plus transmission time will never exceed the time for one revolution, regardless of the initial position of the disk. The average amount of latency delay is reduced by this scheme from half a revolution to $\frac{1}{2}(1 - x^2)$ of a revolution, if we are reading or writing a given fraction $x$ of a track, for $0 < x \le 1$. When an entire track is being read or written ($x = 1$), this technique eliminates *all* the latency time.

**Drums: The no-seek case.** Some external memory units, traditionally called drum memories, eliminate the seek time by having one read/write head for every track. If the technique of Fig. 90 is employed on such devices, both seek time and latency time reduce to zero, provided that we always read or write a track at a time; this is the ideal situation in which transmission time is the only limiting factor.

Let us consider again the example application of Section 5.4.6, sorting 100,000 records of 100 characters each, with a 100,000-character internal memory. The total amount of data to be sorted fills half of a `MIXTEC` disk. It is usually impossible to read and write simultaneously on a single disk unit; we shall assume that two disks are available, so that reading and writing can overlap each other. For the moment we shall assume, in fact, that the disks are actually drums, containing 4000 tracks of 5000 characters each, with no seek time required.

What sorting algorithm should be used? The method of merging is a fairly natural choice; other methods of internal sorting do not lend themselves so well to a disk implementation, except for the radix techniques of Section 5.2.5. The considerations of Section 5.4.7 show that radix sorting is usually inferior to merging for general-purpose applications, because the duality theorem of that section applies to disks as well as to tapes. Radix sorting does have a strong advantage, however, when the keys are uniformly distributed and many disks can be used in parallel, because an initial distribution by the most significant digits of the keys will divide the work up into independent subproblems that need no further communication. (See, for example, R. C. Agarwal, *SIGMOD Record* **25**, 2 (June 1996), 240–246.)

<!-- [Vol. 3 | Book Page 360 | PDF Page 371] -->
We will concentrate on merge sorting in the following discussion. To begin a merge sort for the stated problem we can use replacement selection, with two 5000-character input buffers and two 5000-character output buffers. In fact, it is possible to reduce this to *three* 5000-character buffers, if records in the current input buffer are replaced by records that come off the selection tree. That leaves 85,000 characters (850 records) for a selection tree, so one pass over our example data will form about 60 initial runs. (See Eq. 5.4.6–(3).) This pass takes only about 50 seconds, if we assume that the internal processing time is fast enough to keep up with the input/output rate, with one record moving to the output buffer every 500 microseconds. If the input to be sorted appeared on a `MIXT` tape, instead of a drum, this pass would be slower, governed by the tape speed.

With two drums and full-track reading/writing, it is not hard to see that the total transmission time for $P$-way merging is minimized if we let $P$ be as large as possible. Unfortunately we can't simply do a 60-way merge on all of the initial runs, since there isn't room for 60 buffers in memory. (A buffer of fewer than 5000 characters would introduce unwanted latency time. Remember that we are still pretending to be living in the 1970s, when internal memory space was significantly limited.) If we do $P$-way merges, passing all the data from one drum to the other so that reading and writing are overlapped, the number of merge passes is $\lceil \log_P 60 \rceil$, so we may complete the job in two passes if $8 \le P \le 59$. The smallest such $P$ reduces the amount of internal computing, so we choose $P = 8$; if 65 initial runs had been formed we would take $P = 9$. If 82 or more initial runs had been formed, we could take $P = 10$, but since there is room for only 18 input buffers and 2 output buffers there would be a possibility of hangup during the merge (see Algorithm 5.4.6F); it may be better in such a case to do two partial passes over a small portion of the data, reducing the number of initial runs to 81 or less.

Under our assumptions, both of the merging passes will take about 50 seconds, so the entire sort in this ideal situation will be completed in just 2.5 minutes (plus a few seconds for bookkeeping, initialization, etc.). This is six times faster than the best six-tape sort considered in Section 5.4.6; the reasons for this speedup are the improved external/internal transmission rate (3.5 times faster), the higher order of merge (we can't do an eight-way tape merge unless we have nine or more tapes), and the fact that the output was left on disk (no final rewind, etc., was necessary). If the initial input and sorted output were required to be on `MIXT` tapes, with the drums used for merging only, the corresponding sorting time would have been about 8.2 minutes.

If only one drum were available instead of two, the input-output time would take twice as long, since reading and writing must be done separately. (In fact, the input-output operations would take *three times* as long, since we would be overwriting the initial input data; in such a case it is prudent to follow each write by a "read-back check" operation, lest some of the input data be irretrievably lost, if the hardware does not provide automatic verification of written information.) But some of this excess time can be recovered because we can use partial pass methods that process some data records more often than others. The two-

<!-- [Vol. 3 | Book Page 361 | PDF Page 372] -->
drum case requires all data to be processed an even number or an odd number of times, but the one-drum case can use more general merge patterns.

We observed in Section 5.4.4 that merge patterns can be represented by trees, and that the transmission time corresponding to a merge pattern is proportional to the external path length of its tree. Only certain trees ($T$-lifo or strongly $T$-fifo) could be used as efficient tape merging patterns, because some runs get buried in the middle of a tape as the merging proceeds. But *on disks or drums, all trees define usable merge patterns* if the degrees of their internal nodes are not too large for the available internal memory size.

Therefore we can minimize transmission time by choosing a tree with minimum external path length, such as a complete $P$-ary tree where $P$ is as large as possible. By Eq. 5.4.4–(9), the external path length of such a tree is equal to

$$qS - \lfloor (P^q - S)/(P - 1) \rfloor, \qquad q = \lceil \log_P S \rceil, \tag{1}$$

if there are $S$ external nodes (leaves).

It is particularly easy to design an algorithm that merges according to the complete $P$-ary tree pattern. See, for example, Fig. 91, which shows the case $P = 3$, $S = 6$. First we add dummy runs, if necessary, to make $S \equiv 1 \pmod{P - 1}$; then we combine runs according to a first-in-first-out discipline, at every stage merging the $P$ oldest runs at the front of the queue into a single run that is placed at the rear.

![Fig. 91. Complete ternary tree with six leaves, and the corresponding merge pattern.](../../assets/vol3/fig_05_91_ternary_tree_merge.png)

**Fig. 91.** Complete ternary tree with six leaves, and the corresponding merge pattern.

The complete $P$-ary tree gives an optimum pattern if all of the initial runs are the same length, but we can often do better if some runs are longer than others. An optimum pattern for this general situation can be constructed without difficulty by using Huffman's method (exercise 2.3.4.5–10), which may be stated in merging language as follows: "First add $(1 - S) \bmod (P - 1)$ dummy runs of length 0. Then repeatedly merge together the $P$ *shortest* existing runs until only one run is left." When all initial runs have the same length this method reduces to the FIFO discipline described above.

In our 100,000-record example we can do nine-way merging, since 18 input buffers and two output buffers will fit in memory and Algorithm 5.4.6F will overlap all compute time. The complete 9-ary tree with 60 leaves corresponds to a merging pattern with $1\frac{29}{30}$ passes, if all initial runs have the same length. The total sorting time with one drum, using read-back check after every write,

<!-- [Vol. 3 | Book Page 362 | PDF Page 373] -->
therefore comes to about 7.4 minutes. A higher value of $P$ may reduce this running time slightly; but the situation is complicated because "reading hangup" might occur when the buffers become too full or too empty.

**The influence of seek time.** Our discussion shows that it is relatively easy to construct optimum merging patterns for drums, because seek time and latency time can be essentially nonexistent. But when disks are used with small buffers we often spend more time seeking information than reading it, so the seek time has a considerable influence on the sorting strategy. Decreasing the order of merge, $P$, makes it possible to use larger buffers, so fewer seeks are required; this often compensates for the extra transmission time demanded by the smaller value of $P$.

Seek time depends on the distance traveled by the access arm, and we could try to arrange things so that this distance is minimized. For example, it may be wise to sort the records within cylinders first. However, large-scale merging requires a good deal of jumping around between cylinders (see exercise 2). Furthermore, the multiprogramming capability of modern operating systems means that users tend to lose control over the position of disk access arms. We are often justified, therefore, in assuming that each disk command involves a "random" seek.

Our goal is to discover a merge pattern that achieves the best balance between seek time and transmission time. For this purpose we need some way to estimate the goodness of any particular tree with respect to a particular hardware configuration. Consider, for example, the tree in Fig. 92; we want to estimate how long it will take to carry out the corresponding merge, so that we can compare this tree to other trees.

In the following discussion we shall make some simple assumptions about disk merging, in order to illustrate some of the general ideas. Let us suppose that (i) it takes $72.5 + 0.005n$ milliseconds to read or write $n$ characters; (ii) 100,000 characters of internal memory are available for working storage; (iii) an average of $0.004$ milliseconds of computation time are required to transmit each character from input to output; (iv) there is to be *no overlap* between reading, writing, or computing; and (v) the buffer size used on output need not be the same as the buffer size used to read the data on the following pass. An analysis of the sorting problem under these simple assumptions will give us some insights when we turn to more complicated situations.

If we do a $P$-way merge, we can divide the internal working storage into $P + 1$ buffer areas, $P$ for input and one for output, with $B = 100000/(P + 1)$ characters per buffer. Suppose the files being merged contain a total of $L$ characters; then we will do approximately $L/B$ output operations and about the same number of input operations, so the total merging time under our assumptions will be approximately

$$2\left(72.5\frac{L}{B} + 0.005L\right) + 0.004L = (0.00145P + 0.01545)L \tag{2}$$

milliseconds.

<!-- [Vol. 3 | Book Page 363 | PDF Page 374] -->
![Fig. 92. A tree whose external path length is 16 and whose degree path length is 52.](../../assets/vol3/fig_05_92_degree_path_length_tree.png)

**Fig. 92.** A tree whose external path length is 16 and whose degree path length is 52.

In other words, a $P$-way merge of $L$ characters takes about $(\alpha P + \beta)L$ units of time, for some constants $\alpha$ and $\beta$ depending on the seek time, latency time, compute time, and memory size. This formula leads to an interesting way to construct good merge patterns for disks. Consider Fig. 92, for example, and assume that all initial runs (represented by square leaf nodes) have length $L_0$. Then the merges at nodes 9 and 10 each take $(2\alpha + \beta)(2L_0)$ units of time, the merge at node 11 takes $(3\alpha + \beta)(4L_0)$, and the final merge at node 12 takes $(4\alpha + \beta)(8L_0)$. The total merging time therefore comes to $(52\alpha + 16\beta)L_0$ units. The coefficient "16" here is well-known to us, it is simply the external path length of the tree. The coefficient "52" of $\alpha$ is, however, a new concept, which we may call the *degree path length* of the tree; it is the sum, taken over all leaf nodes, of the internal-node degrees on the path from the leaf to the root. For example, in Fig. 92 the degree path length is

$$(2 + 4) + (2 + 4) + (3 + 4) + (2 + 3 + 4) + (2 + 3 + 4) + (3 + 4) + (4) + (4) = 52.$$

If $\mathcal{T}$ is any tree, let $D(\mathcal{T})$ and $E(\mathcal{T})$ denote its degree path length and its external path length, respectively. Our analysis may be summarized as follows:

**Theorem H.** *If the time required to do a $P$-way merge on $L$ characters has the form $(\alpha P + \beta)L$, and if there are $S$ equal-length runs to be merged, the best merge pattern corresponds to a tree $\mathcal{T}$ for which $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ is a minimum, over all trees having $S$ leaves.* $\blacksquare$

(This theorem was implicitly contained in an unpublished paper that George U. Hubbard presented at the ACM National Conference in 1963.)

Let $\alpha$ and $\beta$ be fixed constants; we shall say a tree is *optimal* if it has the minimum value of $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$ over all trees, $\mathcal{T}$, with the same number of leaves. It is not difficult to see that *all subtrees of an optimal tree are optimal*, and therefore we can construct optimal trees with $n$ leaves by piecing together optimal trees with $< n$ leaves.

<!-- [Vol. 3 | Book Page 364 | PDF Page 375] -->
**Theorem K.** *Let the sequence of numbers $A_m(n)$ be defined for $1 \le m \le n$ by the rules*

$$\begin{aligned}
A_1(1) &= 0; \tag{3} \\
A_m(n) &= \min_{1 \le k \le n/m} \bigl(A_1(k) + A_{m-1}(n - k)\bigr), \qquad \text{for } 2 \le m \le n; \tag{4} \\
A_1(n) &= \min_{2 \le m \le n} \bigl(\alpha mn + \beta n + A_m(n)\bigr), \qquad \text{for } n \ge 2. \tag{5}
\end{aligned}$$

*Then $A_1(n)$ is the minimum value of $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$, over all trees $\mathcal{T}$ with $n$ leaves.*

*Proof.* Equation (4) implies that $A_m(n)$ is the minimum value of $A_1(n_1) + \cdots + A_1(n_m)$ taken over all positive integers $n_1, \dots, n_m$ such that $n_1 + \cdots + n_m = n$. The result now follows by induction on $n$. $\blacksquare$

The recurrence relations (3), (4), (5) can also be used to construct the optimal trees themselves: Let $k_m(n)$ be a value for which the minimum occurs in the definition of $A_m(n)$. Then we can construct an optimal tree with $n$ leaves by joining $m = k_1(n)$ subtrees at the root; the subtrees are optimal trees with $k_m(n),\, k_{m-1}(n - k_m(n)),\, k_{m-2}(n - k_m(n) - k_{m-1}(n - k_m(n))),\, \dots$ leaves, respectively.

For example, Table 1 illustrates this construction when $\alpha = \beta = 1$. A compact specification of the corresponding optimal trees appears at the right of the table; the entry "4:9:9" when $n = 22$ means, for example, that an optimal tree $\mathcal{T}_{22}$ with 22 leaves may be obtained by combining $\mathcal{T}_4$, $\mathcal{T}_9$, and $\mathcal{T}_9$ (see Fig. 93). Optimal trees are not unique; for instance, 5:8:9 would be just as good as 4:9:9.

![Fig. 93. An optimum way to merge 22 initial runs of equal length, when alpha = beta in Theorem H.](../../assets/vol3/fig_05_93_optimum_merge_22_runs.png)

**Fig. 93.** An optimum way to merge 22 initial runs of equal length, when $\alpha = \beta$ in Theorem H. This pattern minimizes the seek time, under the assumptions leading to Eq. (2) in the text.

Our derivation of (2) shows that the relation $\alpha \le \beta$ will hold whenever $P + 1$ equal buffer areas are used. The limiting case $\alpha = \beta$, shown in Table 1 and Fig. 93, occurs when the seek time itself is to be minimized without regard to transmission time.

Returning to our original application, we still haven't considered how to get the initial runs in the first place; without read/write/compute overlap, replacement selection loses some of its advantages. Perhaps we should fill the entire internal memory, sort it, and output the results; such input and output

<!-- [Vol. 3 | Book Page 365 | PDF Page 376] -->
**Table 1**
OPTIMAL TREE CHARACTERISTICS $A_m(n), k_m(n)$ WHEN $\alpha = \beta = 1$

| $n$ | $m=1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | Tree | $n$ |
|---:|---|---|---|---|---|---|---|---|---|---|---|---|---|---:|
| 1 | 0,0 | | | | | | | | | | | | — | 1 |
| 2 | 6,2 | 0,1 | | | | | | | | | | | 1:1 | 2 |
| 3 | 12,3 | 6,1 | 0,1 | | | | | | | | | | 1:1:1 | 3 |
| 4 | 20,4 | 12,1 | 6,1 | 0,1 | | | | | | | | | 1:1:1:1 | 4 |
| 5 | 30,5 | 18,2 | 12,1 | 6,1 | 0,1 | | | | | | | | 1:1:1:1:1 | 5 |
| 6 | 42,2 | 24,3 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | | | 3:3 | 6 |
| 7 | 52,3 | 32,3 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | | 1:3:3 | 7 |
| 8 | 62,3 | 40,4 | 30,2 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | | 2:3:3 | 8 |
| 9 | 72,3 | 50,4 | 36,3 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | | 3:3:3 | 9 |
| 10 | 84,3 | 60,5 | 44,3 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | | 3:3:4 | 10 |
| 11 | 96,3 | 72,4 | 52,3 | 42,2 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | | 3:4:4 | 11 |
| 12 | 108,3 | 82,4 | 60,4 | 48,3 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 0,1 | 4:4:4 | 12 |
| 13 | 121,4 | 92,4 | 70,4 | 56,3 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 6,1 | 3:3:3:4 | 13 |
| 14 | 134,4 | 102,5 | 80,4 | 64,3 | 54,2 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 12,1 | 3:3:4:4 | 14 |
| 15 | 147,4 | 114,5 | 90,4 | 72,3 | 60,3 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 18,1 | 3:4:4:4 | 15 |
| 16 | 160,4 | 124,7 | 102,4 | 80,4 | 68,3 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 24,1 | 4:4:4:4 | 16 |
| 17 | 175,4 | 134,8 | 112,4 | 90,4 | 76,3 | 66,2 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 30,1 | 4:4:4:5 | 17 |
| 18 | 190,4 | 144,9 | 122,4 | 100,4 | 84,3 | 72,3 | 66,1 | 60,1 | 54,1 | 48,1 | 42,1 | 36,1 | 4:4:5:5 | 18 |
| 19 | 205,4 | 156,9 | 132,5 | 110,4 | 92,3 | 80,3 | 72,1 | 66,1 | 60,1 | 54,1 | 48,1 | 42,1 | 4:5:5:5 | 19 |
| 20 | 220,4 | 168,9 | 144,4 | 120,5 | 100,4 | 88,3 | 78,2 | 72,1 | 66,1 | 60,1 | 54,1 | 48,1 | 5:5:5:5 | 20 |
| 21 | 236,5 | 180,9 | 154,4 | 132,4 | 110,4 | 96,3 | 84,3 | 78,1 | 72,1 | 66,1 | 60,1 | 54,1 | 4:4:4:4:5 | 21 |
| 22 | 252,3 | 192,10 | 164,4 | 142,4 | 120,4 | 104,3 | 92,3 | 84,1 | 78,1 | 72,1 | 66,1 | 60,1 | 4:9:9 | 22 |
| 23 | 266,3 | 204,11 | 174,5 | 152,4 | 130,4 | 112,3 | 100,3 | 90,2 | 84,1 | 78,1 | 72,1 | 66,1 | 5:9:9 | 23 |
| 24 | 282,3 | 216,12 | 186,5 | 162,5 | 140,4 | 120,4 | 108,3 | 96,3 | 90,1 | 84,1 | 78,1 | 72,1 | 5:9:10 | 24 |
| 25 | 296,3 | 229,12 | 196,7 | 174,4 | 150,5 | 130,4 | 116,3 | 104,3 | 96,1 | 90,1 | 84,1 | 78,1 | 7:9:9 | 25 |

operations can each be done with one seek. Or perhaps we are better off using, say, 20 percent of the memory as a combination input/output buffer, and doing replacement selection. This requires five times as many seeks (an extra 60 seconds or so!), but it reduces the number of initial runs from 100 to 64; the reduction would be more dramatic if the input file were pretty much in order already.

If we decide not to use replacement selection, the optimum tree for $S = 100$, $\alpha = 0.00145$, $\beta = 0.01545$ [see (2)] turns out to be rather prosaic: It is simply a 10-way merge, completed in two passes over the data. Allowing 30 seconds for internal sorting (100 quicksorts, say), the initial distribution pass takes about 2.5 minutes, and the merge passes each take almost 5 minutes, for a total of 12.4 minutes. If we decide to use replacement selection, the optimal tree for $S = 64$ turns out to be equally uninteresting (two 8-way merge passes); the initial distribution pass takes about 3.5 minutes, the merge passes each take about 4.5 minutes, and the estimated total time comes to 12.6 minutes. Remember that both of these methods give up virtually all read/write/compute overlap in order to have larger buffers, reducing seek time. None of these estimated times includes the time that might be necessary for read-back check operations.

In practice the final merge pass tends to be quite different from the others; for example, the output is often expanded and/or written onto tape. In such cases the tree pattern should be chosen using a different optimality criterion at the root.

<!-- [Vol. 3 | Book Page 366 | PDF Page 377] -->
**\*A closer look at optimal trees.** It is interesting to examine the extreme case $\beta = 0$ in Theorems H and K, even though practical situations usually lead to parameters with $0 \le \alpha \le \beta$. What tree with $n$ leaves has the smallest possible degree path length? Curiously it turns out that three-way merging is best.

**Theorem L.** *The degree path length of a tree with $n$ leaves is never less than*

$$f(n) = \begin{cases}
3qn + 2(n - 3^q), & \text{if } 2 \cdot 3^{q-1} \le n \le 3^q; \\
3qn + 4(n - 3^q), & \text{if } 3^q \le n \le 2 \cdot 3^q.
\end{cases} \tag{6}$$

*Ternary trees $\mathcal{T}_n$ defined by the rules*

![Eq. (7): Ternary trees T_n](../../assets/vol3/fig_05_4_9_eq7_ternary_trees.png)

$$\mathcal{T}_1 = \square, \qquad \mathcal{T}_2 = \text{root}(\square, \square), \qquad \mathcal{T}_n = \text{root}\bigl(\mathcal{T}_{\lfloor n/3 \rfloor}, \mathcal{T}_{\lfloor (n+1)/3 \rfloor}, \mathcal{T}_{\lfloor (n+2)/3 \rfloor}\bigr) \tag{7}$$

*have the minimum degree path length.*

*Proof.* It is important to observe that $f(n)$ is a *convex function*, namely that

$$f(n + 1) - f(n) \ge f(n) - f(n - 1) \qquad \text{for all } n \ge 2. \tag{8}$$

The relevance of this property is due to the following lemma, which is dual to the result of exercise 2.3.4.5–17.

**Lemma C.** *A function $g(n)$ defined on the positive integers satisfies*

$$\min_{1 \le k < n} \bigl(g(k) + g(n - k)\bigr) = g(\lfloor n/2 \rfloor) + g(\lceil n/2 \rceil), \qquad n \ge 2, \tag{9}$$

*if and only if it is convex.*

*Proof.* If $g(n + 1) - g(n) < g(n) - g(n - 1)$ for some $n \ge 2$, we have $g(n + 1) + g(n - 1) < g(n) + g(n)$, contradicting (9). Conversely, if (8) holds for $g$, and if $1 \le k < n - k$, we have $g(k + 1) + g(n - k - 1) \le g(k) + g(n - k)$ by convexity. $\blacksquare$

The latter part of Lemma C's proof can be extended for any $m \ge 2$ to show that

$$\begin{aligned}
\min_{\substack{n_1 + \cdots + n_m = n \\ n_1, \dots, n_m \ge 1}} &\bigl(g(n_1) + \cdots + g(n_m)\bigr) \\
&= g(\lfloor n/m \rfloor) + g(\lfloor (n + 1)/m \rfloor) + \cdots + g(\lfloor (n + m - 1)/m \rfloor) \tag{10}
\end{aligned}$$

whenever $g$ is convex. Let

$$f_m(n) = f(\lfloor n/m \rfloor) + f(\lfloor (n + 1)/m \rfloor) + \cdots + f(\lfloor (n + m - 1)/m \rfloor); \tag{11}$$

the proof of Theorem L is completed by proving that $f_3(n) + 3n = f(n)$ and $f_m(n) + mn \ge f(n)$ for all $m \ge 2$. (See exercise 11.) $\blacksquare$

It would be very nice if optimal trees could always be characterized neatly as in Theorem L. But the results we have seen for $\alpha = \beta$ in Table 1 show that the function $A_1(n)$ is not always convex. In fact, Table 1 is sufficient to disprove most simple conjectures about optimal trees! We can, however, salvage part of Theorem L in the general case; M. Schlumberger and J. Vuillemin have shown that *large* orders of merge can always be avoided:

<!-- [Vol. 3 | Book Page 367 | PDF Page 378] -->
**Theorem M.** *Given $\alpha$ and $\beta$ as in Theorem H, there exists an optimal tree in which the degree of every node is at most*

$$d(\alpha, \beta) = \left\lceil \min_{k \ge 1} \left(k + \left(1 + \frac{1}{k}\right)\left(1 + \frac{\beta}{\alpha}\right)\right) \right\rceil. \tag{12}$$

*Proof.* Let $n_1, \dots, n_m$ be positive integers such that $n_1 + \cdots + n_m = n$, $A(n_1) + \cdots + A(n_m) = A_m(n)$, and $n_1 \le \cdots \le n_m$, and assume that $m \ge d(\alpha, \beta) + 1$. Let $k$ be the value that minimizes (12); we shall show that

$$\alpha n(m - k) + \beta n + A_{m-k}(n) \le \alpha n m + \beta n + A_m(n), \tag{13}$$

hence the minimum value in (4) is always achieved for some $m \le d(\alpha, \beta)$.

By definition, since $m \ge k + 2$, we must have

$$\begin{aligned}
A_{m-k}(n) &\le A_1(n_1 + \cdots + n_{k+1}) + A_1(n_{k+2}) + \cdots + A_1(n_m) \\
&\le \alpha(n_1 + \cdots + n_{k+1})(k + 1) + \beta(n_1 + \cdots + n_{k+1}) + A_1(n_1) + \cdots + A_1(n_m) \\
&= (\alpha(k + 1) + \beta)(n_1 + \cdots + n_{k+1}) + A_m(n) \\
&\le (\alpha(k + 1) + \beta)(k + 1)n/m + A_m(n),
\end{aligned}$$

and (13) now follows easily. (Careful inspection of this proof shows that (12) is best possible, in the sense that some optimal trees must have nodes of degree $d(\alpha, \beta)$; see exercise 13.) $\blacksquare$

The construction in Theorem K needs $O(N^2)$ memory cells and $O(N^2 \log N)$ steps to evaluate $A_m(n)$ for $1 \le m \le n \le N$; Theorem M shows that only $O(N)$ cells and $O(N^2)$ steps are needed. Schlumberger and Vuillemin have discovered several more very interesting properties of optimal trees [*Acta Informatica* **3** (1973), 25–36]. Furthermore the asymptotic value of $A_1(n)$ can be worked out as shown in exercise 9.

**\*Another way to allocate buffers.** David E. Ferguson [*CACM* **14** (1971), 476–478] pointed out that seek time can be reduced if we don't make all buffers the same size. The same idea occurred at about the same time to several other people [S. J. Waters, *Comp. J.* **14** (1971), 109–112; Ewing S. Walker, *Software Age* **4** (August–September, 1970), 16–17].

Suppose we are doing a four-way merge on runs of equal length $L_0$, with $M$ characters of memory. If we divide the memory into equal buffers of size $B = M/5$, we need about $L_0/B$ seeks on each input file and $4L_0/B$ seeks for the output, totalling $8L_0/B = 40L_0/M$ seeks. But if we use four input buffers of size $M/6$ and one output buffer of size $M/3$, we need only about $4 \times (6L_0/M) + 4 \times (3L_0/M) = 36L_0/M$ seeks! The transmission time is the same in both cases, so we haven't lost anything by the change.

In general, suppose that we want to merge sorted files of lengths $L_1, \dots, L_P$ into a sorted file of length

$$L_{P+1} = L_1 + \cdots + L_P,$$

<!-- [Vol. 3 | Book Page 368 | PDF Page 379] -->
and assume that a buffer of size $B_k$ is being used for the $k$th file. Thus

$$B_1 + \cdots + B_P + B_{P+1} = M, \tag{14}$$

where $M$ is the total size of available internal memory. The number of seeks will be approximately

$$\frac{L_1}{B_1} + \cdots + \frac{L_P}{B_P} + \frac{L_{P+1}}{B_{P+1}}. \tag{15}$$

Let's try to minimize this quantity, subject to condition (14), assuming for convenience that the $B_k$'s don't have to be integers. If we increase $B_j$ by $\delta$ and decrease $B_k$ by the same amount, the number of seeks changes by

$$\frac{L_j}{B_j + \delta} - \frac{L_j}{B_j} + \frac{L_k}{B_k - \delta} - \frac{L_k}{B_k} = \left(\frac{L_k}{B_k(B_k - \delta)} - \frac{L_j}{B_j(B_j + \delta)}\right)\delta,$$

so the allocation can be improved if $L_j / B_j^2 \ne L_k / B_k^2$. Therefore we get the minimum number of seeks only if

$$\frac{L_1}{B_1^2} = \cdots = \frac{L_P}{B_P^2} = \frac{L_{P+1}}{B_{P+1}^2}. \tag{16}$$

Since a minimum does exist it must occur when

$$B_k = \sqrt{L_k}\, M / \bigl(\sqrt{L_1} + \cdots + \sqrt{L_{P+1}}\bigr), \qquad 1 \le k \le P + 1; \tag{17}$$

these are the only values of $B_1, \dots, B_{P+1}$ that satisfy both (14) and (16). Plugging (17) into (15) gives a fairly simple formula for the total number of seeks,

$$\bigl(\sqrt{L_1} + \cdots + \sqrt{L_{P+1}}\bigr)^2 / M, \tag{18}$$

which may be compared with the number $(P + 1)(L_1 + \cdots + L_{P+1})/M$ obtained if all buffers are equal in length. By exercise 1.2.3–31, the improvement is

$$\sum_{1 \le j < k \le P+1} \bigl(\sqrt{L_j} - \sqrt{L_k}\bigr)^2 / M.$$

Unfortunately formula (18) does not lend itself to an easy determination of optimum merge patterns as in Theorem K (see exercise 14).

**The use of chaining.** M. A. Goetz [*CACM* **6** (1963), 245–248] has suggested an interesting way to avoid seek time on output, by linking individual tracks together. His idea requires a fairly fancy set of disk storage management routines, but it applies to many problems besides sorting, and it may therefore be a very worthwhile technique for general-purpose use.

The concept is simple: Instead of allocating tracks sequentially within cylinders of the disk, we link them together and maintain lists of available space, one for each cylinder. When it is time to output a track of information, we write it on the current cylinder (wherever the access arm happens to be), unless that cylinder is full. In this way the seek time usually disappears.

The catch is that we can't store a link-to-next-track within the track itself, since the necessary information isn't known at the right time. (We could store a

<!-- [Vol. 3 | Book Page 369 | PDF Page 380] -->
link-to-previous-track and read the file backwards on the next pass, if that were suitable.) A table of link addresses for the tracks of each file can be maintained separately, because it requires comparatively little space. The available space lists can be represented compactly by using bit tables, with 1000 bits specifying the availability or unavailability of 1000 tracks.

**Forecasting revisited.** Algorithm 5.4.6F shows that we can forecast which input buffer of a $P$-way merge will empty first, by looking at the last keys in each buffer. Therefore we can be reading and computing at the same time. That algorithm uses floating input buffers, not dedicated to a particular file; so the buffers must all be the same size, and the buffer allocation technique above cannot be used. But the restriction to a uniform buffer size is no great loss, since computers now have much larger internal memories than they used to. Nowadays a natural buffer size, such as the capacity of a full disk track, often suggests itself.

Let us therefore imagine that the $P$ runs to be merged each consist of a sequence of data *blocks*, where each block (except possibly the last) contains exactly $B$ records. D. L. Whitlow and A. Sasson developed an interesting algorithm called SyncSort [*U.S. Patent 4210961* (1980)], which improves on Algorithm 5.4.6F by needing only three buffers of size $B$ together with a memory pool holding $PB$ records and $PB$ pointers. By contrast, Algorithm 5.4.6F requires $2P$ input buffers and 2 output buffers, but no pointers.

The three SyncSort buffers are arranged in a circle. As merging proceeds, the computer is processing data in the current buffer, while input is being read into the next buffer and output is being written from the third. Many disk devices allow simultaneous reading and writing in the same cylinder; indeed, disk merging allows us to write new runs in place of the runs we are reading. Otherwise we could use two disks, one for reading and one for writing. If perfect synchronization between reading and writing is impossible (because of seek time, for example), we could also extend the circle to four or more buffers, as in Fig. 26 of Section 1.4.4.

SyncSort begins by reading the first block of each run and putting these $PB$ records into the memory pool. Each record in the memory pool is linked to its successor in the run it belongs to, except that the final record in each block has no successor as yet. The smallest of the keys in those final records determines the run that will need to replenished first, so we begin to read the second block of that run. Merging begins as soon as that second block has been read; by looking at its final key we can accurately forecast the next relevant block, and we can continue in the same way to prefetch exactly the right blocks to input, just before they are needed.

The SyncSort merging algorithm exchanges each record in the current buffer with the next record of output, namely the record of the memory pool that has the smallest key. The selection tree and the successor links are also updated appropriately as we make each exchange. Once the end of the current buffer is reached, we are ready to rotate the buffer circle: The reading buffer becomes current, the writing buffer is used for reading, and we begin to write from the former current buffer.

<!-- [Vol. 3 | Book Page 370 | PDF Page 381] -->
**Using several disks.** Disk devices once were massive both in size and weight, but they became dramatically smaller, lighter, and less expensive during the late 1980s — although they began to hold more data than ever before. Therefore people began to design algorithms for once-unimaginable clusters of 5 or 10 or 50 disk devices or for even larger disk farms.

One easy way to gain speed with additional disks is to use the technique of *disk striping* for large files. Suppose we have $D$ disk units, numbered $0, 1, \dots, D - 1$, and consider a file that consists of $L$ blocks $a_0 a_1 \dots a_{L-1}$. Striping this file on $D$ disks means that we put block $a_j$ on disk number $j \bmod D$; thus, disk 0 holds $a_0 a_D a_{2D} \dots$, disk 1 holds $a_1 a_{D+1} a_{2D+1} \dots$, etc. Then we can perform $D$ reads or writes simultaneously on $D$-block groups $a_0 a_1 \dots a_{D-1}$, $a_D a_{D+1} \dots a_{2D-1}$, $\dots$, which are called *superblocks*. The individual blocks of each superblock should be on corresponding cylinders on different disks so that the seek time will be the same on each unit. In essence, we are acting as if we had a single disk unit with blocks and buffers of size $DB$, but the input and output operations run $D$ times faster.

An elegant improvement on superblock striping can be used when we're doing 2-way merging, or in general whenever we want to match records with equal keys in two files that are in order by keys. Suppose the blocks $a_0 a_1 a_2 \dots$ of the first file are striped on $D$ disks as above, but the blocks $b_0 b_1 b_2 \dots$ of the other file are striped in the reverse direction, with block $b_j$ on disk $(D - 1 - j) \bmod D$. For example, if $D = 5$ the blocks $a_j$ appear respectively on disks $0, 1, 2, 3, 4, 0, 1, \dots$, while the blocks $b_j$ for $j \ge 0$ appear on $4, 3, 2, 1, 0, 4, 3, \dots$. Let $\alpha_j$ be the last key of block $a_j$ and let $\beta_j$ be the last key of block $b_j$. By examining the $\alpha$'s and $\beta$'s we can forecast the sequence in which we will want to read the data blocks; this sequence might, for example, be

$$a_0 b_0 a_1 a_2 b_1\ \ a_3 a_4 b_2 a_5 a_6\ \ a_7 a_8 b_3 b_4 b_5\ \ b_6 b_7 b_8 b_9 b_{10}\ \ \dots$$

These blocks appear respectively on disks

$$0\ 4\ 1\ 2\ 3\ \ 3\ 4\ 2\ 0\ 1\ \ 2\ 3\ 1\ 0\ 4\ \ 3\ 2\ 1\ 0\ 4\ \ \dots$$

when $D = 5$, and if we read them five at a time we will be inputting successively from disks $\{0, 4, 1, 2, 3\}$, $\{3, 4, 2, 0, 1\}$, $\{2, 3, 1, 0, 4\}$, $\{3, 2, 1, 0, 4\}$, $\dots$; there will never be a conflict in which we need to read two blocks from the same disk at the same time! In general, with $D$ disks we can read $D$ at a time without conflict, because the first group will have $k$ blocks $a_0 \dots a_{k-1}$ on disks 0 through $k - 1$ and $D - k$ blocks $b_0 \dots b_{D-k-1}$ on disks $D - 1$ through $k$, for some $k$; then we will be poised to continue in the same way but with disk numbers shifted cyclically by $k$.

This trick is well known to card magicians, who call it the *Gilbreath principle*; it was invented during the 1960s by Norman Gilbreath [see Martin Gardner, *Mathematical Magic Show* (New York: Knopf, 1977), Chapter 7; N. Gilbreath, *Genii* **52** (1989), 743–744]. We need to know the $\alpha$'s and $\beta$'s, to decide what blocks should be read next, but that information takes up only a small fraction of the space needed by the $a$'s and $b$'s, and it can be kept in separate files. Therefore we need fewer buffers to keep the input going at full speed (see exercise 23).

<!-- [Vol. 3 | Book Page 371 | PDF Page 382] -->
**Randomized striping.** If we want to do $P$-way merging with $D$ disks when $P$ and $D$ are large, we cannot keep reading the information simultaneously from $D$ disks without conflict unless we have a large number of buffers, because there is no analog of the Gilbreath principle when $P > 2$. No matter how we allocate the blocks of a file to disks, there will be a chance that we might need to read many blocks into memory before we are ready to use them, because the blocks that we really need might all happen to reside on the same disk.

Suppose, for example, that we want to do 8-way merging on 5 disks, and suppose that the blocks $a_0 a_1 a_2 \dots$, $b_0 b_1 b_2 \dots$, $\dots$, $h_0 h_1 h_2 \dots$ of 8 runs have been striped with $a_j$ on disk $j \bmod D$, $b_j$ on disk $(j + 1) \bmod D$, $\dots$, $h_j$ on disk $(j + 7) \bmod D$. We might need to access these blocks in the order

$$a_0 b_0 c_0 d_0 e_0\, f_0 g_0 h_0 d_1 e_1\, d_2 e_2 d_3 a_1 f_1\, b_1 g_1 a_2 f_2 e_3\, d_4 c_1 h_1 b_2 g_2\, a_3 f_3 e_4 d_5 d_6\, \dots; \tag{19}$$

then they appear on the respective disks

$$0\ 1\ 2\ 3\ 4\ \, 0\ 1\ 2\ 4\ 0\ \, 0\ 1\ 1\ 1\ 1\ \, 2\ 2\ 2\ 2\ 2\ \, 2\ 3\ 3\ 3\ 3\ \, 3\ 3\ 3\ 3\ 4\ \dots, \tag{20}$$

so our best bet is to input them as follows:

$$\begin{array}{ccccc}
\text{Time 1} & \text{Time 2} & \text{Time 3} & \text{Time 4} & \text{Time 5} \\
a_0 b_0 c_0 d_0 e_0 & f_0 g_0 h_0 c_1 d_1 & e_1 e_2 b_1 h_1 d_6 & d_2 d_3 g_1 b_2\,? & ?\,a_1 a_2 g_2\,? \\[6pt]
\end{array}$$
$$\begin{array}{cccc}
\text{Time 6} & \text{Time 7} & \text{Time 8} & \text{Time 9} \\
?\,f_1 f_2 a_3\,? & ?\,?\,e_3 f_3\,? & ?\,?\,d_4 e_4\,? & ?\,?\,?\,d_5\,?
\end{array} \tag{21}$$

By the time we are able to look at block $d_5$, we need to have read $d_6$ as well as 15 blocks of future data denoted by "$?$", because of congestion on disk 3. And we will not yet be done with the seven buffers containing remnants of $a_3$, $b_2$, $c_1$, $e_4$, $f_3$, $g_2$, and $b_1$; so we will need buffer space for at least $(16 + 8 + 5)B$ input records in this particular example.

The simple superblock approach to disk striping would proceed instead to read blocks $a_0 a_1 a_2 a_3 a_4$ at time 1, $b_0 b_1 b_2 b_3 b_4$ at time 2, $\dots$, $h_0 h_1 h_2 h_3 h_4$ at time 8, then $d_5 d_6 d_7 d_8 d_9$ at time 9 (since $d_5 d_6 d_7 d_8 d_9$ is the superblock needed next), and so on. Using the SyncSort strategy, it would require buffers for $(P + 3)DB$ records and $PDB$ pointers in memory. The more versatile approach indicated above can be shown to need only about half as much buffer space; but the memory requirement is still approximately proportional to $PDB$ when $P$ and $D$ are large (see exercise 24).

R. D. Barve, E. F. Grove, and J. S. Vitter [*Parallel Computing* **23** (1997), 601–631] showed that a slight modification of the independent-block approach leads to an algorithm that keeps the disk input/output running at nearly its full speed while needing only $O(P + D \log D)$ buffer blocks instead of $\Omega(PD)$. Their technique of *randomized striping* puts block $j$ of run $k$ on disk $(x_k + j) \bmod D$, where $x_k$ is a random integer selected just before run $k$ is first written. Instead of insisting that $D$ blocks are constantly being input, one from each disk, they introduced a simple mechanism for holding back when there isn't enough space to keep reading ahead on certain disks, and they proved that their method is asymptotically optimal.

<!-- [Vol. 3 | Book Page 372 | PDF Page 383] -->
To do $P$-way merging on $D$ disks with randomized striping, we can maintain $2D + P + Q - 1$ floating input buffers, each holding a block of $B$ records. Input is typically being read into $D$ of these buffers, called *active read buffers*, while $P$ of the others contain the leading blocks from which records are currently being merged; these are called *active merge buffers*. The remaining $D + Q - 1$ "scratch buffers" are either empty or they hold prefetched data that will be needed later; $Q$ is a nonnegative parameter that can be increased in order to lessen the chance that reading will be held back on any of the disks.

The blocks of all runs can be arranged into *chronological order* as in (19): First we list block 0 of each run, then we list the others by determining the order in which active merge buffers will become empty. As explained above, this order is determined by the final keys in each block, so we can readily forecast which blocks ought to be prefetched first.

Let's consider example (19) again, with $P = 8$, $D = 5$, and $Q = 4$. Now we will have only $2D + P + Q - 1 = 21$ input buffer blocks to work with instead of the 29 that were needed above for maximum-speed reading. We will use the offsets

$$x_1 = 3,\ x_2 = 1,\ x_3 = 4,\ x_4 = 1,\ x_5 = 0,\ x_6 = 4,\ x_7 = 2,\ x_8 = 1 \tag{22}$$

(suggested by the decimal digits of $\pi$) for runs $a, b, \dots, h$; thus the respective disks contain

$$\begin{array}{lccccccccccccccccc}
\text{Disk} & \multicolumn{4}{l}{\text{Blocks}} \\
0: & & & e_0 & & & & f_1 & & a_2 & & d_4 c_1 & & & & & \dots \\
1: & b_0 & d_0 & & h_0 & e_1 & & & & & f_2 & & & a_3 & & d_5 & \dots \\
2: & & & g_0 & d_1 & & e_2 & & b_1 & & & & h_1 & & f_3 & & d_6\ \dots \\
3: & a_0 & & & & d_2 & & & & g_1 & & e_3 & & b_2 & & & \dots \\
4: & & c_0 & f_0 & & & & d_3 a_1 & & & & & & g_2 & & e_4 & \dots
\end{array} \tag{23}$$

if we list their blocks in chronological order. The "random" offsets of (22), together with sequential striping within each run, will tend to minimize the congestion of any particular chronological sequence. The actual processing now goes like this:

$$\begin{array}{lcccc}
& \text{Active reading} & \text{Active merging} & \text{Scratch} & \text{Waiting for} \\
\text{Time 1} & e_0 b_0 g_0 a_0 c_0 & -\ -\ -\ -\ -\ -\ -\ - & (-\ -\ -\ -\ -\ -\ -\ -) & a_0 \\
\text{Time 2} & f_1 d_0 d_1 d_2 f_0 & a_0 -\ -\ -\ -\ -\ -\ - & b_0 c_0 (e_0 g_0 -\ -\ -\ -) & d_0 \\
\text{Time 3} & a_2 h_0 e_2 g_1 d_3 & a_0 b_0 c_0 d_0 -\ -\ -\ - & e_0 f_0 g_0 (d_1 d_2 f_1 -\ -) & h_0 \\
\text{Time 4} & a_2 e_1 b_1 g_1 a_1 & a_0 b_0 c_0 d_0 e_0 f_0 g_0 h_0 & d_1 (d_2 e_2 d_3 f_1 g_1 a_2 -) & e_1 \\
\text{Time 5} & d_4 f_2 h_1 e_3 g_2 & a_0 b_0 c_0 d_1 e_1 f_0 g_0 h_0 & d_2 e_2 d_3 a_1 f_1 b_1 g_1 a_2 () & f_2 \\
\text{Time 6} & c_1 a_3 f_3 b_2 e_4 & a_2 b_1 c_0 d_3 e_2 f_2 g_1 h_0 & e_3 d_4 (h_1 g_2 -\ -\ -\ -) & c_1 \\
\text{Time 7} & ?\,d_5 d_6\,?\,? & a_2 b_1 c_1 d_4 e_3 f_2 g_1 h_0 & h_1 b_2 g_2 a_3 f_3 e_4 (-\ -) & d_5
\end{array} \tag{24}$$

At each unit of time we are waiting for the chronologically first block that is not yet merged and not yet in a scratch buffer; this is one of the blocks that is currently being input to an active read buffer. We assume that the computer is much faster than the disks; thus, all blocks before the one we are waiting for will have already entered the merging process before input is complete. We also

<!-- [Vol. 3 | Book Page 373 | PDF Page 384] -->
assume that sufficient output buffers are available so that merging will not be delayed by the lack of a place to place the output (see exercise 26). When a round of input is complete, the block we were waiting for is immediately classified as an active merge buffer, and the empty merge buffer it replaces will be used for the next active reading. The other $D - 1$ active read buffers now trade places with the $D - 1$ least important scratch buffers; scratch buffers are ranked by chronological order of their contents. On the next round we will wait for the first unmerged block that isn't present in the scratch buffers. Any scratch buffers preceding that block in chronological order will become part of the active merge before the next input cycle, but the others — shown in parentheses above — will be carried over and they will remain as scratch buffers on the next round. However, at most $Q$ of the buffers in parentheses can be carried over, because we will need to convert $D - 1$ scratch buffers to active read status immediately after the input is ready. Any additional scratch buffers are effectively blanked out, as if they hadn't been read. This blanking-out occurs at Time 4 in (24): We cannot carry all six of the blocks $d_2 e_2 d_3 f_1 g_1 a_2$ over to Time 5, because $Q = 4$, so we reread $g_1$ and $a_2$. Otherwise the reading operations in this example take place at full speed.

Exercise 29 proves that, given any chronological sequence of runs to be merged, the method of randomized striping will achieve the minimum number of disk reads within a factor of $r(D, Q + 2)$, on the average, where the function $r$ is tabulated in Table 2. For example, if $D = 4$ and $Q = 18$, the average time to do a $P$-way merge on $L$ blocks of data with 4 disks and $P + 25$ input buffers will be at most the time to read $r(4, 20)L/D \approx 1.785L/4$ blocks on a single disk. This theoretical upper bound is quite conservative; in practice the performance is even better, very near the optimum time $L/4$.

**Table 2**
GUARANTEES ON THE PERFORMANCE OF RANDOMIZED STRIPING

| | $r(d, d)$ | $r(d, 2d)$ | $r(d, 3d)$ | $r(d, 4d)$ | $r(d, 5d)$ | $r(d, 6d)$ | $r(d, 7d)$ | $r(d, 8d)$ | $r(d, 9d)$ | $r(d, 10d)$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $d = 2$ | 1.500 | 1.500 | 1.499 | 1.467 | 1.444 | 1.422 | 1.393 | 1.370 | 1.353 | 1.339 |
| $d = 4$ | 2.460 | 2.190 | 1.986 | 1.888 | 1.785 | 1.724 | 1.683 | 1.633 | 1.597 | 1.570 |
| $d = 8$ | 3.328 | 2.698 | 2.365 | 2.183 | 2.056 | 1.969 | 1.889 | 1.836 | 1.787 | 1.743 |
| $d = 16$ | 4.087 | 3.103 | 2.662 | 2.434 | 2.277 | 2.156 | 2.067 | 1.997 | 1.933 | 1.890 |
| $d = 32$ | 4.503 | 3.392 | 2.917 | 2.654 | 2.458 | 2.319 | 2.218 | 2.130 | 2.062 | 2.005 |
| $d = 64$ | 5.175 | 3.718 | 3.165 | 2.847 | 2.613 | 2.465 | 2.346 | 2.249 | 2.174 | 2.107 |
| $d = 128$ | 5.431 | 3.972 | 3.356 | 2.992 | 2.759 | 2.603 | 2.459 | 2.358 | 2.273 | 2.201 |
| $d = 256$ | 5.909 | 4.222 | 3.536 | 3.155 | 2.910 | 2.714 | 2.567 | 2.464 | 2.363 | 2.289 |
| $d = 512$ | 6.278 | 4.455 | 3.747 | 3.316 | 3.024 | 2.820 | 2.675 | 2.556 | 2.450 | 2.375 |
| $d = 1024$ | 6.567 | 4.689 | 3.879 | 3.434 | 3.142 | 2.937 | 2.780 | 2.639 | 2.536 | 2.452 |

**Will keysorting help?** When records are long and keys are short, it is very tempting to create a new file consisting simply of the keys together with a serial number specifying their original file location. After sorting this key file, we can replace the keys by the successive numbers $1, 2, \dots$; the new file can then be sorted by original file location and we will have a convenient specification of how to unshuffle the records for the final rearrangement. Schematically, the process

<!-- [Vol. 3 | Book Page 374 | PDF Page 385] -->
has the following form:

$$\begin{array}{rlcc}
\text{i)} & \text{Original file} & (K_1, I_1)(K_2, I_2) \dots (K_N, I_N) & \text{long} \\
\text{ii)} & \text{Key file} & (K_1, 1)(K_2, 2) \dots (K_N, N) & \text{short} \\
\text{iii)} & \text{Sorted (ii)} & (K_{p_1}, p_1)(K_{p_2}, p_2) \dots (K_{p_N}, p_N) & \text{short} \\
\text{iv)} & \text{Edited (iii)} & (1, p_1)(2, p_2) \dots (N, p_N) & \text{short} \\
\text{v)} & \text{Sorted (iv)} & (q_1, 1)(q_2, 2) \dots (q_N, N) & \text{short} \\
\text{vi)} & \text{Edited (i)} & (q_1, I_1)(q_2, I_2) \dots (q_N, I_N) & \text{long}
\end{array}$$

Here $p_j = k$ if and only if $q_k = j$. The two sorting processes in (iii) and (v) are comparatively fast (perhaps even internal sorts), since the records aren't very long. In stage (vi) we have reduced the problem to sorting a file whose keys are simply the numbers $\{1, 2, \dots, N\}$; each record now specifies exactly where it is to be moved.

The external rearrangement problem that remains after stage (vi) seems trivial, at first glance; but in fact it is rather difficult, and no really good algorithms (significantly better than sorting) have yet been found. We could obviously do the rearrangement in $N$ steps, moving one record at a time; for large enough $N$ this is better than the $N \log N$ of a sorting method. But $N$ is never that large; $N$ is, however, sufficiently large that $N$ seeks are unthinkable.

A radix sorting method can be used efficiently on the edited records of (vi), since their keys have a perfectly uniform distribution. On modern computers, the processing time for an eight-way distribution is much faster than the processing time for an eight-way merge; hence a distribution sort is probably the best procedure. (See Section 5.4.7, and see also exercise 19.)

On the other hand, it seems wasteful to do a full sort after the keys have already been sorted. One reason the external rearrangement problem is unexpectedly difficult has been discovered by R. W. Floyd, who found a nontrivial lower bound on the number of seeks required to rearrange records on a disk device [*Complexity of Computer Computations* (New York: Plenum, 1972), 105–109].

It is convenient to describe Floyd's result in terms of the elevator problem of Section 5.4.8; but this time we want to find an elevator schedule that minimizes the number of *stops*, instead of minimizing the distance traveled. Minimizing the number of stops is not precisely equivalent to finding the minimum-seek rearrangement algorithm, since a stop combines input to the elevator with output from the elevator; but the stop-minimization criterion is close enough to indicate the basic ideas.

We shall make use of the "discrete entropy" function

$$F(n) = \sum_{1 < k \le n} (\lceil \lg k \rceil + 1) = B(n) + n - 1 = n\lceil \lg n \rceil - 2^{\lceil \lg n \rceil} + n, \tag{25}$$

where $B(n)$ is the binary insertion function, Eq. 5.3.1–(3). By Eq. 5.3.1–(34), $F(n)$ is the minimum external path length of a binary tree with $n$ leaves, and

$$n \lg n \le F(n) \le n \lg n + 0.0861n. \tag{26}$$

<!-- [Vol. 3 | Book Page 375 | PDF Page 386] -->
Since $F(n)$ is convex and satisfies $F(n) = n + F(\lfloor n/2 \rfloor) + F(\lceil n/2 \rceil)$, we know by Lemma C above that

$$F(n) \le F(k) + F(n - k) + n, \qquad \text{for } 0 \le k \le n. \tag{27}$$

This relation is also evident from the external path length characterization of $F$; it is the crucial fact we need in the following argument.

As in Section 5.4.8 we shall assume that each floor holds $b$ people, the elevator holds $m$ people, and there are $n$ floors. Let $s_{ij}$ be the number of people currently on floor $i$ whose destination is floor $j$. The *togetherness rating* of any configuration of people in the building is defined to be the sum $\sum_{1 \le i, j \le n} F(s_{ij})$.

For example, assume that $b = m = n = 6$ and that the 36 people are initially scattered among the floors as follows:

$$\begin{array}{cccccc}
\texttt{␣␣␣␣␣␣} \\
\texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{28}$$

The elevator is empty, sitting on floor 1; "`␣`" denotes a vacant position. Each floor contains one person with each possible destination, so all $s_{ij}$ are 1 and the togetherness rating is zero. If the elevator now transports six people to floor 2, we have the configuration

$$\begin{array}{cccccc}
& \texttt{123456} \\
\texttt{␣␣␣␣␣␣} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{29}$$

and the togetherness rating becomes $6F(0) + 24F(1) + 6F(2) = 12$. Suppose the elevator now carries 1, 1, 2, 3, 3, and 4 to floor 3:

$$\begin{array}{cccccc}
& & \texttt{112334} \\
\texttt{␣␣␣␣␣␣} & \texttt{245566} & \texttt{123456} & \texttt{123456} & \texttt{123456} & \texttt{123456}
\end{array} \tag{30}$$

The togetherness rating has jumped to $4F(2) + 2F(3) = 18$. When all people have finally been transported to their destinations, the togetherness rating will be $6F(6) = 96$.

Floyd observed that the togetherness rating can never increase by more than $b + m$ at each stop, since a set of $s$ equal-destination people joining with a similar set of size $s'$ improves the rating by $F(s + s') - F(s) - F(s') \le s + s'$. Therefore we have the following result.

**Theorem F.** *Let $t$ be the togetherness rating of an initial configuration of $bn$ people, in terms of the definitions above. The elevator must make at least*

$$\lceil (F(b)n - t)/(b + m) \rceil$$

*stops in order to bring them all to their destinations.* $\blacksquare$

Translating this result into disk terminology, let there be $bn$ records, with $b$ per block, and suppose the internal memory can hold $m$ records at a time. Every disk read brings one block into memory, every disk write stores one block, and $s_{ij}$ is the number of records in block $i$ that belong in block $j$. If $n \ge b$, there are initial configurations in which all the $s_{ij}$ are $\le 1$; so $t = 0$ and at least $f(b)n/(b + m) \approx (bn \lg b)/m$ block-reading operations are necessary to rearrange

<!-- [Vol. 3 | Book Page 376 | PDF Page 387] -->
the records. (The factor $\lg b$ makes this lower bound nontrivial when $b$ is large.) Exercise 17 derives a substantially stronger lower bound for the common case that $m$ is substantially larger than $b$.

## EXERCISES

**1.** [*M22*] The text explains a method by which the average latency time required to read a fraction $x$ of a track is reduced from $\frac{1}{2}$ to $\frac{1}{2}(1 - x^2)$ revolutions. This is the minimum possible value, when there is one access arm. What is the corresponding minimum average latency time if there are *two* access arms, $180^\circ$ apart, assuming that only one arm can transmit data at any one time?

**2.** [*M30*] (A. G. Konheim.) The purpose of this problem is to investigate how far the access arm of a disk must move while merging files that are allocated "orthogonally" to the cylinders. Suppose there are $P$ files, each containing $L$ blocks of records, and assume that the first block of each file appears on cylinder 1, the second on cylinder 2, etc. The relative order of the last keys in each block governs the access arm motion during the merge, hence we may represent the situation in the following mathematically tractable way: Consider a set of $PL$ ordered pairs

$$\begin{array}{cccc}
(a_{11}, 1) & (a_{21}, 1) & \dots & (a_{P1}, 1) \\
(a_{12}, 2) & (a_{22}, 2) & \dots & (a_{P2}, 2) \\
\vdots & \vdots & & \vdots \\
(a_{1L}, L) & (a_{2L}, L) & \dots & (a_{PL}, L)
\end{array}$$

where the set $\{a_{ij} \mid 1 \le i \le P,\, 1 \le j \le L\}$ consists of the numbers $\{1, 2, \dots, PL\}$ in some order, and where $a_{ij} < a_{i(j+1)}$ for $1 \le j < L$. (Rows represent cylinders, columns represent input files.) Sort the pairs on their first components and let the resulting sequence be $(1, j_1)\,(2, j_2) \dots (PL, j_{PL})$. Show that, if each of the $(PL)!/L!^P$ choices of the $a_{ij}$ is equally likely, the average value of

$$|j_2 - j_1| + |j_3 - j_2| + \cdots + |j_{PL} - j_{PL-1}|$$

is

$$(L - 1)\left(1 + (P - 1) 2^{2L-2} \bigg/ \binom{2L}{L}\right).$$

[*Hint:* See exercise 5.2.1–14.] Notice that as $L \to \infty$ this value is asymptotically equal to $\frac{1}{4}(P - 1)L\sqrt{\pi L} + O(PL)$.

**3.** [*M15*] Suppose the internal memory is limited so that 10-way merging is not feasible. How can recurrence relations (3), (4), (5) be modified so that $A_1(n)$ is the minimum value of $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$, over all $n$-leaved trees $\mathcal{T}$ having no internal nodes of degree greater than 9?

**► 4.** [*M21*] Consider a modified form of the square root buffer allocation scheme, in which all $P$ of the input buffers have equal length, but the output buffer size should be chosen so as to minimize seek time.
- **a)** Derive a formula corresponding to (2), for the running time of an $L$-character $P$-way merge.
- **b)** Show that the construction in Theorem K can be modified in order to obtain a merge pattern that is optimal according to your formula from part (a).

<!-- [Vol. 3 | Book Page 377 | PDF Page 388] -->
**5.** [*M20*] When two disks are being used, so that reading on one is overlapped with writing on the other, we cannot use merge patterns like that of Fig. 93 since some leaves are at even levels and some are at odd levels. Show how to modify the construction of Theorem K in order to produce trees that are optimal subject to the constraint that all leaves appear on even levels or all on odd levels.

**► 6.** [*22*] Find a tree that is optimum in the sense of exercise 5, when $n = 23$ and $\alpha = \beta = 1$. (You may wish to use a computer.)

**► 7.** [*M24*] When the initial runs are not all the same length, the best merge pattern (in the sense of Theorem H) minimizes $\alpha D(\mathcal{T}) + \beta E(\mathcal{T})$, where $D(\mathcal{T})$ and $E(\mathcal{T})$ now represent *weighted* path lengths: Weights $w_1, \dots, w_n$ (corresponding to the lengths of the initial runs) are attached to each leaf of the tree, and the degree sums and path lengths are multiplied by the appropriate weights. For example, if $\mathcal{T}$ is the tree of Fig. 92, we would have $D(\mathcal{T}) = 6w_1 + 6w_2 + 7w_3 + 9w_4 + 9w_5 + 7w_6 + 4w_7 + 4w_8$, $E(\mathcal{T}) = 2w_1 + 2w_2 + 2w_3 + 3w_4 + 3w_5 + 2w_6 + w_7 + w_8$.

Prove that there is always an optimal pattern in which the *shortest* $k$ runs are merged first, for some $k$.

**8.** [*49*] Is there an algorithm that finds optimal trees for given $\alpha, \beta$ and weights $w_1, \dots, w_n$, in the sense of exercise 7, taking only $O(n^c)$ steps for some $c$?

**9.** [*HM39*] (L. Hyafil, F. Prusker, J. Vuillemin.) Prove that, for fixed $\alpha$ and $\beta$,

$$A_1(n) = \left(\min_{m \ge 2} \frac{\alpha m + \beta}{\log m}\right) n \log n + O(n)$$

as $n \to \infty$, where the $O(n)$ term is $\ge 0$.

**10.** [*HM44*] (L. Hyafil, F. Prusker, J. Vuillemin.) Prove that when $\alpha$ and $\beta$ are fixed, $A_1(n) = \alpha mn + \beta n + A_m(n)$ for all sufficiently large $n$, if $m$ minimizes the coefficient in exercise 9.

**11.** [*M29*] In the notation of (6) and (11), prove that $f_m(n) + mn \ge f(n)$ for all $m \ge 2$ and $n \ge 2$, and determine all $m$ and $n$ for which equality holds.

**12.** [*25*] Prove that, for all $n > 0$, there is a tree with $n$ leaves and minimum degree path length (6), with all leaves at the same level.

**13.** [*M24*] Show that for $2 \le n \le d(\alpha, \beta)$, where $d(\alpha, \beta)$ is defined in (12), the unique best merge pattern in the sense of Theorem H is an $n$-way merge.

**14.** [*40*] Using the square root method of buffer allocation, the seek time for the merge pattern in Fig. 92 would be proportional to $(\sqrt{2} + \sqrt{4} + \sqrt{1} + \sqrt{1} + \sqrt{8})^2 + (\sqrt{1} + \sqrt{1} + \sqrt{2})^2 + (\sqrt{1} + \sqrt{2} + \sqrt{1} + \sqrt{4})^2 + (\sqrt{1} + \sqrt{1} + \sqrt{2})^2$; this is the sum, over each internal node, of $(\sqrt{n_1} + \cdots + \sqrt{n_m} + \sqrt{n_1 + \cdots + n_m})^2$, where that node's respective subtrees have $(n_1, \dots, n_m)$ leaves. Write a computer program that generates minimum-seek time trees having $1, 2, 3, \dots$ leaves, based on this formula.

**15.** [*M22*] Show that Theorem F can be improved slightly if the elevator is initially empty and if $F(b)n \ne t$: At least $\lceil (F(b)n + m - t)/(b + m) \rceil$ stops are necessary in such a case.

**16.** [*23*] (R. W. Floyd.) Find an elevator schedule that transports all the people of (28) to their destinations in at most 12 stops. (Configuration (29) shows the situation after one stop, not two.)

<!-- [Vol. 3 | Book Page 378 | PDF Page 389] -->
**► 17.** [*HM25*] (R. W. Floyd, 1980.) Show that the lower bound of Theorem F can be improved to

$$\frac{n(b \ln n - \ln b - 1)}{\ln n + b(1 + \ln(1 + m/b))},$$

in the sense that some initial configuration must require at least this many stops. [*Hint:* Count the configurations that can be obtained after $s$ stops.]

**18.** [*HM26*] Let $L$ be the lower bound of exercise 17. Show that the average number of elevator stops needed to take all people to their desired floors is at least $L - 1$, when the $(bn)!$ possible permutations of people into $bn$ desks are equally likely.

**► 19.** [*25*] (B. T. Bennett and A. C. McKellar.) Consider the following approach to keysorting, illustrated on an example file with 10 keys:
- **i)** Original file: $(50, I_0)(08, I_1)(51, I_2)(06, I_3)(90, I_4)(17, I_5)(89, I_6)(27, I_7)(65, I_8)(42, I_9)$
- **ii)** Key file: $(50, 0)(08, 1)(51, 2)(06, 3)(90, 4)(17, 5)(89, 6)(27, 7)(65, 8)(42, 9)$
- **iii)** Sorted (ii): $(06, 3)(08, 1)(17, 5)(27, 7)(42, 9)(50, 0)(51, 2)(65, 8)(89, 6)(90, 4)$
- **iv)** Bin assignments (see below): $(2, 1)(2, 3)(2, 5)(2, 7)(2, 8)(2, 9)(1, 0)(1, 2)(1, 4)(1, 6)$
- **v)** Sorted (iv): $(1, 0)(2, 1)(1, 2)(2, 3)(1, 4)(2, 5)(1, 6)(2, 7)(2, 8)(2, 9)$
- **vi)** (i) distributed into bins using (v):
  - Bin 1: $(50, I_0)(51, I_2)(90, I_4)(89, I_6)$
  - Bin 2: $(08, I_1)(06, I_3)(17, I_5)(27, I_7)(65, I_8)(42, I_9)$
- **vii)** The result of replacement selection, reading first bin 2, then bin 1:
  - $(06, I_3)(08, I_1)(17, I_5)(27, I_7)(42, I_9)(50, I_0)(51, I_2)(65, I_8)(89, I_6)(90, I_4)$

The assignment of bin numbers in step (iv) is made by doing *replacement selection* on (iii), *from right to left*, in *decreasing* order of the second component. The bin number is the run number. The example above uses replacement selection with only two elements in the selection tree; the same size tree should be used for replacement selection in both (iv) and (vii). Notice that the bin contents are not necessarily in sorted order!

Prove that this method will sort, namely that the replacement selection in (vii) will produce only one run. (This technique reduces the number of bins needed in a conventional keysort by distribution, especially if the input is largely in order already.)

**► 20.** [*25*] Modern hardware/software systems provide programmers with a *virtual memory*: Programs are written as if there were a very large internal memory, able to contain all of the data. This memory is divided into *pages*, only a few of which are in the actual internal memory at any one time; the others are on disks or drums. Programmers need not concern themselves with such details, since the system takes care of everything; new pages are automatically brought into memory when needed.

It would seem that the advent of virtual memory technology makes external sorting methods obsolete, since the job can simply be done using the techniques developed for internal sorting. Discuss this situation; in what ways might a hand-tailored external sorting method be better than the application of a general-purpose paging technique to an internal sorting method?

**► 21.** [*M15*] How many blocks of an $L$-block file go on disk $j$ when the file is striped on $D$ disks?

**22.** [*22*] If you are merging two files with the Gilbreath principle and you want to store the keys $\alpha_j$ with the $a$ blocks and the keys $\beta_j$ with the $b$ blocks, in which block should $\alpha_j$ be placed in order to have the information available when it is needed?

<!-- [Vol. 3 | Book Page 379 | PDF Page 390] -->
**► 23.** [*20*] How much space is needed for input buffers to keep input going continuously when two-way merging is done by (a) superblock striping? (b) the Gilbreath principle?

**24.** [*M36*] Suppose $P$ runs have been striped on $D$ disks so that block $j$ of run $k$ appears on disk $(x_k + j) \bmod D$. A $P$-way merge will read those blocks in some chronological order such as (19). If groups of $D$ blocks are to be input continuously, we will read at time $t$ the chronologically $t$th block stored on each disk, as in (21). What is the minimum number of buffer records needed in memory to hold input data that has not yet been merged, regardless of the chronological order? Explain how to choose the offsets $x_1, x_2, \dots, x_P$ so that the fewest buffers are needed in the worst case.

**25.** [*23*] Rework the text's example of randomized striping for the case $Q = 3$ instead of $Q = 4$. What buffer contents would occur in place of (24)?

**26.** [*26*] How many output buffers will guarantee that a $P$-way merge with randomized striping will never have to pause for lack of a place in internal memory to put newly merged output? Assume that the time to write a block equals the time to read a block.

**27.** [*HM27*] (*The cyclic occupancy problem.*) Suppose $n$ empty urns have been arranged in a circle and assigned the numbers $0, 1, \dots, n - 1$. For $k = 1, 2, \dots, p$, we throw $m_k$ balls into urns $(X_k + j) \bmod n$ for $j = 0, 1, \dots, m_k - 1$, where the integers $X_k$ are chosen at random. Let $S_n(m_1, \dots, m_p)$ be the number of balls in urn 0, and let $E_n(m_1, \dots, m_p)$ be the expected number of balls in the fullest urn.
- **a)** Prove that $E_n(m_1, \dots, m_p) \le \sum_{t=1}^m \min\bigl(1, n\Pr(S_n(m_1, \dots, m_p) \ge t)\bigr)$, where $m = m_1 + \cdots + m_p$.
- **b)** Use the tail inequality, Eq. 1.2.10–(25), to prove that

$$E_n(m_1, \dots, m_p) \le \sum_{t=1}^m \min\left(1, \frac{n(1 + \alpha_t/n)^m}{(1 + \alpha_t)^t}\right)$$

  for any nonnegative real numbers $\alpha_1, \alpha_2, \dots, \alpha_m$. What values of $\alpha_1, \dots, \alpha_m$ give the best upper bound?

**28.** [*HM47*] Continuing exercise 27, is $E_n(m_1, \dots, m_p) \ge E_n(m_1 + m_2, m_3, \dots, m_p)$?

**► 29.** [*M30*] The purpose of this exercise is to derive an upper bound on the average time needed to input any sequence of blocks in chronological order by the randomized striping procedure, when the blocks represent $P$ runs and $D$ disks. We say that the block being waited for at each time step as the algorithm proceeds (see (24)) is "marked"; thus the total input time is proportional to the number of marked blocks. Marking depends only on the chronological sequence of disk accesses (see (20)).
- **a)** Prove that if $Q + 1$ consecutive blocks in chronological order have $N_j$ blocks on disk $j$, then at most $\max(N_0, N_1, \dots, N_{D-1})$ of those blocks are marked.
- **b)** Strengthen the result of (a) by showing that it holds also for $Q + 2$ consecutive blocks.
- **c)** Now use the cyclic occupancy problem of exercise 27 to obtain an upper bound on the average running time in terms of a function $r(D, Q + 2)$ as in Table 2, given any chronological order.

**30.** [*HM30*] Prove that the function $r(d, m)$ of exercise 29 satisfies $r(d, sd \log d) = 1 + O(1/\sqrt{s})$ for fixed $d$ as $s \to \infty$.

**31.** [*HM48*] Analyze randomized striping to determine its true average behavior, not merely an upper bound, as a function of $P$, $Q$, and $D$. (Even the case $Q = 0$, which needs an average of $\Theta(L/\sqrt{D})$ read cycles, is interesting.)
