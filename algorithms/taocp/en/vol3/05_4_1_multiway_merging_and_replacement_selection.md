<!-- [Vol. 3 | Book Page 248 | PDF Page 259] -->

# 5.4. EXTERNAL SORTING

NOW IT IS TIME for us to study the interesting problems that arise when the number of records to be sorted is larger than our computer can hold in its high-speed internal memory. External sorting is quite different from internal sorting, even though the problem in both cases is to sort a given file into nondecreasing order, since efficient storage accessing on external files is rather severely limited. The data structures must be arranged so that comparatively slow peripheral memory devices (tapes, disks, drums, etc.) can quickly cope with the requirements of the sorting algorithm. Consequently most of the internal sorting techniques we have studied (insertion, exchange, selection) are virtually useless for external sorting, and it is necessary to reconsider the whole question.

Suppose, for example, that we are supposed to sort a file of five million records $R_1\,R_2\dots R_{5000000}$, and that each record $R_i$ is $20$ words long (although the keys $K_i$ are not necessarily this long). If only one million of these records will fit in the internal memory of our computer at one time, what shall we do?

One fairly obvious solution is to start by sorting each of the five subfiles $R_1\dots R_{1000000}$, $R_{1000001}\dots R_{2000000}$, $\dots$, $R_{4000001}\dots R_{5000000}$ independently, then to merge the resulting subfiles together. Fortunately the process of merging uses only very simple data structures, namely linear lists that are traversed in a sequential manner as stacks or as queues; hence merging can be done without difficulty on the least expensive external memory devices.

The process just described—internal sorting followed by external merging—is very commonly used, and we shall devote most of our study of external sorting to variations on this theme.

The ascending sequences of records that are produced by the initial internal sorting phase are often called *strings* in the published literature about sorting; this terminology is fairly widespread, but it unfortunately conflicts with even more widespread usage in other branches of computer science, where "strings" are *arbitrary* sequences of symbols. Our study of permutations has already given us a perfectly good name for the sorted segments of a file, which are conventionally called ascending runs or simply *runs*. Therefore we shall consistently use the word "runs" to describe sorted portions of a file. In this way it is possible to distinguish between "strings of runs" and "runs of strings" without ambiguity. (Of course, "runs of a program" means something else again; we can't have everything.)

Let us consider first the process of external sorting when *magnetic tapes* are used for auxiliary storage. Perhaps the simplest and most appealing way to merge with tapes is the *balanced two-way merge* following the central idea that was used in Algorithms 5.2.4N, S, and L. We use four "working tapes" in this process. During the first phase, ascending runs produced by internal sorting are placed alternately on Tapes 1 and 2, until the input is exhausted. Then Tapes 1 and 2 are rewound to their beginnings, and we merge the runs from these tapes, obtaining new runs that are twice as long as the original ones; the new runs are written alternately on Tapes 3 and 4 as they are being formed. (If Tape 1 contains one more run than Tape 2, an extra "dummy" run of length $0$ is

<!-- [Vol. 3 | Book Page 249 | PDF Page 260] -->
assumed to be present on Tape 2.) Then all tapes are rewound, and the contents of Tapes 3 and 4 are merged into quadruple-length runs recorded alternately on Tapes 1 and 2. The process continues, doubling the length of runs each time, until only one run is left (namely the entire sorted file). If $S$ runs were produced during the internal sorting phase, and if $2^{k-1} < S \le 2^k$, this balanced two-way merge procedure makes exactly $k = \lceil \lg S \rceil$ merging passes over all the data.

For example, in the situation above where $5000000$ records are to be sorted with an internal memory capacity of $1000000$, we have $S = 5$. The initial distribution phase of the sorting process places five runs on tape as follows:
$$\begin{aligned}
\text{Tape 1} \qquad & R_1\dots R_{1000000};\; R_{2000001}\dots R_{3000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Tape 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Tape 3} \qquad & \text{(empty)} \\
\text{Tape 4} \qquad & \text{(empty)}
\end{aligned} \tag{1}$$
The first pass of merging then produces longer runs on Tapes 3 and 4, as it reads Tapes 1 and 2, as follows:
$$\begin{aligned}
\text{Tape 3} \qquad & R_1\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Tape 4} \qquad & R_{2000001}\dots R_{4000000}.
\end{aligned} \tag{2}$$
(A dummy run has implicitly been added at the end of Tape 2, so that the last run $R_{4000001}\dots R_{5000000}$ on Tape 1 is merely copied onto Tape 3.) After all tapes are rewound, the next pass over the data produces
$$\begin{aligned}
\text{Tape 1} \qquad & R_1\dots R_{4000000}. \\
\text{Tape 2} \qquad & R_{4000001}\dots R_{5000000}.
\end{aligned} \tag{3}$$
(Again that run $R_{4000001}\dots R_{5000000}$ was simply copied; but if we had started with $8000000$ records, Tape 2 would have contained $R_{4000001}\dots R_{8000000}$ at this point.) Finally, after another spell of rewinding, $R_1\dots R_{5000000}$ is produced on Tape 3, and the sorting is complete.

Balanced merging can easily be generalized to the case of $T$ tapes, for any $T \ge 3$. Choose any number $P$ with $1 \le P < T$, and divide the $T$ tapes into two "banks," with $P$ tapes on the left bank and $T - P$ on the right. Distribute the initial runs as evenly as possible onto the $P$ tapes in the left bank; then do a $P$-way merge from the left to the right, followed by a $(T - P)$-way merge from the right to the left, etc., until sorting is complete. The best choice of $P$ usually turns out to be $\lceil T/2 \rceil$ (see exercises 3 and 4).

Balanced two-way merging is the special case $T = 4$, $P = 2$. Let us reconsider the example above using more tapes, taking $T = 6$ and $P = 3$. The initial distribution now gives us
$$\begin{aligned}
\text{Tape 1} \qquad & R_1\dots R_{1000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Tape 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Tape 3} \qquad & R_{2000001}\dots R_{3000000}.
\end{aligned} \tag{4}$$

<!-- [Vol. 3 | Book Page 250 | PDF Page 261] -->
And the first merging pass produces
$$\begin{aligned}
\text{Tape 4} \qquad & R_1\dots R_{3000000}. \\
\text{Tape 5} \qquad & R_{3000001}\dots R_{5000000}. \\
\text{Tape 6} \qquad & \text{(empty)}
\end{aligned} \tag{5}$$
(A dummy run has been assumed on Tape 3.) The second merging pass completes the job, placing $R_1\dots R_{5000000}$ on Tape 1. In this special case $T = 6$ is essentially the same as $T = 5$, since the sixth tape is used only when $S \ge 7$.

Three-way merging requires more computer processing than two-way merging; but this is generally negligible compared to the cost of reading, writing, and rewinding the tapes. We can get a fairly good estimate of the running time by considering only the amount of tape motion. The example in (4) and (5) required only two passes over the data, compared to three passes when $T = 4$, so the merging takes only about two-thirds as long when $T = 6$.

Balanced merging is quite simple, but if we look more closely, we find immediately that it isn't the *best* way to handle the particular cases treated above. Instead of going from (1) to (2) and rewinding all of the tapes, we should have stopped the first merging pass after Tapes 3 and 4 contained $R_1\dots R_{2000000}$ and $R_{2000001}\dots R_{4000000}$, respectively, with Tape 1 poised ready to read the records $R_{4000001}\dots R_{5000000}$. Then Tapes 2, 3, 4 could be rewound and we could complete the sort by doing a three-way merge onto Tape 2. The total number of records read from tape during this procedure would be only $4000000 + 5000000 = 9000000$, compared to $5000000 + 5000000 + 5000000 = 15{,}000{,}000$ in the balanced scheme. A smart computer would be able to figure this out!

Indeed, when we have five runs and four tapes we can do even better by distributing them as follows:
$$\begin{aligned}
\text{Tape 1} \qquad & R_1\dots R_{1000000};\; R_{3000001}\dots R_{4000000}. \\
\text{Tape 2} \qquad & R_{1000001}\dots R_{2000000};\; R_{4000001}\dots R_{5000000}. \\
\text{Tape 3} \qquad & R_{2000001}\dots R_{3000000}. \\
\text{Tape 4} \qquad & \text{(empty)}
\end{aligned}$$
Then a three-way merge to Tape 4, followed by a rewind of Tapes 3 and 4, followed by a three-way merge to Tape 3, would complete the sort with only $3000000 + 5000000 = 8000000$ records read.

And, of course, if we had six tapes we could put the initial runs on Tapes 1 through 5 and complete the sort in one pass by doing a five-way merge to Tape 6. These considerations indicate that simple balanced merging isn't the best, and it is interesting to look for improved merging patterns.

Subsequent portions of this chapter investigate external sorting more deeply. In Section 5.4.1, we will consider the internal sorting phase that produces the initial runs; of particular interest is the technique of "replacement selection," which takes advantage of the order present in most data to produce long initial runs that actually exceed the internal memory capacity by a significant amount. Section 5.4.1 also discusses a suitable data structure for multiway merging.

<!-- [Vol. 3 | Book Page 251 | PDF Page 262] -->
The most important merging patterns are discussed in Sections 5.4.2 through 5.4.5. It is convenient to have a rather naïve conception of tape sorting as we learn the characteristics of these patterns, before we come to grips with the harsh realities of real tape drives and real data to be sorted. For example, we may blithely assume (as we did above) that the original input records appear magically during the initial distribution phase; in fact, these input records might well occupy one of our tapes, and they may even fill several tape reels since tapes aren't of infinite length! It is best to ignore such mundane considerations until after an academic understanding of the classical merging patterns has been gained. Then Section 5.4.6 brings the discussion down to earth by discussing real-life constraints that strongly influence the choice of a pattern. Section 5.4.6 compares the basic merging patterns of Sections 5.4.2 through 5.4.5, using a variety of assumptions that arise in practice.

Some other approaches to external sorting, *not* based on merging, are discussed in Sections 5.4.7 and 5.4.8. Finally Section 5.4.9 completes our survey of external sorting by treating the important problem of sorting on bulk memories such as disks and drums.

When this book was first written, magnetic tapes were abundant and disk drives were expensive. But disks became enormously better during the 1980s, and by the late 1990s they had almost completely replaced magnetic tape units on most of the world's computer systems. Therefore the once-crucial topic of patterns for tape merging has become of limited relevance to current needs.

Yet many of the patterns are quite beautiful, and the associated algorithms reflect some of the best research done in computer science during its early years; the techniques are just too nice to be discarded abruptly onto the rubbish heap of history. Indeed, the ways in which these methods blend theory with practice are especially instructive. Therefore merging patterns are discussed carefully and completely below, in what may be their last grand appearance before they accept a final curtain call.

> *For all we know now,*
> *these techniques may well become crucial once again.*
> — PAVEL CURTIS (1997)

### EXERCISES

**1.** $[15]$ The text suggests internal sorting first, followed by external merging. Why don't we do away with the internal sorting phase, simply merging the records into longer and longer runs right from the start?

**2.** $[10]$ What will the sequence of tape contents be, analogous to (1) through (3), when the example records $R_1\,R_2\dots R_{5000000}$ are sorted using a $3$-tape balanced method with $P = 2$? Compare this to the $4$-tape merge; how many passes are made over all the data, after the initial distribution of runs?

**3.** $[20]$ Show that the balanced $(P, T - P)$-way merge applied to $S$ initial runs takes $2k$ passes, when $P^k(T - P)^{k-1} < S \le P^k(T - P)^k$; and it takes $2k + 1$ passes, when $P^k(T - P)^k < S \le P^{k+1}(T - P)^k$.

Give simple formulas for (a) the exact number of passes, as a function of $S$, when $T = 2P$; and (b) the approximate number of passes, as $S \to \infty$, for general $P$ and $T$.

**4.** $[HM15]$ What value of $P$, for $1 \le P < T$, makes $P(T - P)$ a maximum?

<!-- [Vol. 3 | Book Page 252 | PDF Page 263] -->

## 5.4.1. Multiway Merging and Replacement Selection

In Section 5.2.4, we studied internal sorting methods based on two-way merging, the process of combining two ordered sequences into a single ordered sequence. It is not difficult to extend this to the notion of $P$-way merging, where $P$ runs of input are combined into a single run of output.

Let's assume that we have been given $P$ ascending runs, that is, sequences of records whose keys are in nondecreasing order. The obvious way to merge them is to look at the first record of each run and to select the record whose key is smallest; this record is transferred to the output and removed from the input, and the process is repeated. At any given time we need to look at only $P$ keys (one from each input run) and select the smallest. If two or more keys are smallest, an arbitrary one is selected.

When $P$ isn't too large, it is convenient to make this selection by simply doing $P - 1$ comparisons to find the smallest of the current keys. But when $P$ is, say, $8$ or more, we can save work by using a *selection tree* as described in Section 5.2.3; then only about $\lg P$ comparisons are needed each time, once the tree has been set up.

Consider, for example, the case of four-way merging, with a two-level selection tree:

$$\begin{array}{l@{\qquad}r}
\textit{Step 1.} & 087 \left\{ \begin{array}{l} 087 \left\{ \begin{array}{l} 087\;503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 154 \left\{ \begin{array}{l} 154\;426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[24pt]
\textit{Step 2.} & 087\;154 \left\{ \begin{array}{l} 170 \left\{ \begin{array}{l} 503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 154 \left\{ \begin{array}{l} 154\;426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[24pt]
\textit{Step 3.} & 087\;154\;170 \left\{ \begin{array}{l} 170 \left\{ \begin{array}{l} 503\;\infty \\ 170\;908\;\infty \end{array} \right. \\[8pt] 426 \left\{ \begin{array}{l} 426\;653\;\infty \\ 612\;\infty \end{array} \right. \end{array} \right. \\[14pt]
\quad \vdots & \\[6pt]
\textit{Step 9.} & 087\;154\;170\;426\;503\;612\;653\;908\;\infty \left\{ \begin{array}{l} \infty \left\{ \begin{array}{l} \infty \\ \infty \end{array} \right. \\[8pt] \infty \left\{ \begin{array}{l} \infty \\ \infty \end{array} \right. \end{array} \right.
\end{array}$$

An additional key "$\infty$" has been placed at the end of each run in this example, so that the merging terminates gracefully. Since external merging generally deals with very long runs, the addition of records with $\infty$ keys does not add substantially to the length of the data or to the amount of work involved in merging, and such sentinel records frequently serve as a useful way to delimit the runs on a file.

<!-- [Vol. 3 | Book Page 253 | PDF Page 264] -->

![Fig. 62. A tournament to select the smallest key, using a complete binary tree whose nodes are numbered from 1 to 23](../../assets/vol3/fig_5_4_1_fig62.png)

**Fig. 62.** A tournament to select the smallest key, using a complete binary tree whose nodes are numbered from $1$ to $23$.

Each step after the first in this process consists of replacing the smallest element by the succeeding element in its run, and changing the corresponding path in the selection tree. Thus the three positions of the tree that contain $087$ in Step 1 are changed in Step 2; the three positions containing $154$ in Step 2 are changed in Step 3; and so on. The process of replacing one key by another in the selection tree is called *replacement selection*.

We can look at this four-way merge in several ways. From one standpoint it is equivalent to three two-way merges performed concurrently as coroutines; each node in the selection tree represents one of the sequences involved in concurrent merging processes. The selection tree is also essentially operating as a priority queue, with a smallest-in-first-out discipline.

As in Section 5.2.3 we could implement the priority queue by using a heap instead of a selection tree. (The heap would, of course, be arranged so that the *smallest* element appears at the top, instead of the largest, reversing the order of Eq. 5.2.3–(3).) Since a heap does not have a fixed size, we could therefore avoid the use of $\infty$ keys; merging would be complete when the heap becomes empty. On the other hand, external sorting applications usually deal with comparatively long records and keys, so that the heap is filled with pointers to keys instead of the keys themselves; we shall see below that selection trees can be represented by pointers in such a convenient manner that they are probably superior to heaps in this situation.

**A tree of losers.** Figure 62 shows the complete binary tree with $12$ external (rectangular) nodes and $11$ internal (circular) nodes. The external nodes have been filled with keys, and the internal nodes have been filled with the "winners," if the tree is regarded as a tournament to select the smallest key. The smaller numbers above each node show the traditional way to allocate consecutive storage positions for complete binary trees.

<!-- [Vol. 3 | Book Page 254 | PDF Page 265] -->

![Fig. 63. The same tournament as Fig. 62, but showing the losers instead of the winners; the champion appears at the very top](../../assets/vol3/fig_5_4_1_fig63.png)

**Fig. 63.** The same tournament as Fig. 62, but showing the losers instead of the winners; the champion appears at the very top.

When the smallest key, $061$, is to be replaced by another key in the selection tree of Fig. 62, we will have to look at the keys $512$, $087$, and $154$, and no other existing keys, in order to determine the new state of the selection tree. Considering the tree as a tournament, these three keys are the losers in the matches played by $061$. This suggests that the *loser* of a match should actually be stored in each internal node of the tree, instead of the winner; then the information required for updating the tree will be readily available.

Figure 63 shows the same tree as Fig. 62, but with the losers represented instead of the winners. An extra node number $0$ has been appended at the top of the tree, to indicate the champion of the tournament. Each key except the champion is a loser exactly once (see Section 5.3.3), so each key appears just once in an external node and once in an internal node.

In practice, the external nodes at the bottom of Fig. 63 will represent fairly long records stored in computer memory, and the internal nodes will represent pointers to those records. Note that $P$-way merging calls for exactly $P$ external nodes and $P$ internal nodes, each in consecutive positions of memory, hence several efficient methods of storage allocation suggest themselves. It is not difficult to see how to use a loser-oriented tree for replacement selection; we shall discuss the details later.

**Initial runs by replacement selection.** The technique of replacement selection can be used also in the *first* phase of external sorting, if we essentially do a $P$-way merge of the input data with itself! In this case we take $P$ to be quite large, so that the internal memory is essentially filled. When a record is output, it is replaced by the next record from the input. If the new record has a smaller key than the one just output, we cannot include it in the current run; but

<!-- [Vol. 3 | Book Page 255 | PDF Page 266] -->

**Table 1**
EXAMPLE OF FOUR-WAY REPLACEMENT SELECTION

| Memory contents | | | | Output |
|---:|---:|---:|---:|:---:|
| 503 | 087 | 512 | 061 | 061 |
| 503 | 087 | 512 | 908 | 087 |
| 503 | 170 | 512 | 908 | 170 |
| 503 | 897 | 512 | 908 | 503 |
| (275) | 897 | 512 | 908 | 512 |
| (275) | 897 | 653 | 908 | 653 |
| (275) | 897 | (426) | 908 | 897 |
| (275) | (154) | (426) | 908 | 908 |
| (275) | (154) | (426) | (509) | (end of run) |
| 275 | 154 | 426 | 509 | 154 |
| 275 | 612 | 426 | 509 | 275 |
| | | etc. | | |

otherwise we can enter it into the selection tree in the usual way and it will form part of the run currently being produced. Thus the runs can contain more than $P$ records each, even though we never have more than $P$ in the selection tree at any time. Table 1 illustrates this process for $P = 4$; parenthesized numbers are waiting for inclusion in the following run.

This important method of forming initial runs was first described by Harold H. Seward [Master's Thesis, Digital Computer Laboratory Report R-232 (Mass. Inst. of Technology, 1954), 29–30], who gave reason to believe that the runs would contain more than $1.5P$ records when applied to random data. A. I. Dumey had also suggested the idea about 1950 in connection with a special sorting device planned by Engineering Research Associates, but he did not publish it. The name "replacement selecting" was coined by E. H. Friend [*JACM* **3** (1956), 154], who remarked that "the expected length of the sequences produced eludes formulation but experiment suggests that $2P$ is a reasonable expectation."

A clever way to show that $2P$ is indeed the expected run length was discovered by E. F. Moore, who compared the situation to a snowplow on a circular track [*U.S. Patent 2983904* (1961), columns 3–4]. Consider the situation shown in Fig. 64: Flakes of snow are falling uniformly on a circular road, and a lone snowplow is continually clearing the snow. Once the snow has been plowed off the road, it disappears from the system. Points on the road may be designated by real numbers $x$, $0 \le x < 1$; a flake of snow falling at position $x$ represents an input record whose key is $x$, and the snowplow represents the output of replacement selection. The ground speed of the snowplow is inversely proportional to the height of snow it encounters, and the situation is perfectly balanced so that the total amount of snow on the road at all times is exactly $P$. A new run is formed in the output whenever the plow passes point $0$.

After this system has been in operation for awhile, it is intuitively clear that it will approach a stable situation in which the snowplow runs at constant speed (because of the circular symmetry of the track). This means that the snow is at

<!-- [Vol. 3 | Book Page 256 | PDF Page 267] -->

![Fig. 64. The perpetual plow on its ceaseless cycle](../../assets/vol3/fig_5_4_1_fig64.png)

**Fig. 64.** The perpetual plow on its ceaseless cycle.

constant height when it meets the plow, and the height drops off linearly in front of the plow as shown in Fig. 65. It follows that the volume of snow removed in one revolution (namely the run length) is twice the amount present at any one time (namely $P$).

![Fig. 65. Cross-section, showing the varying height of snow in front of the plow when the system is in its steady state](../../assets/vol3/fig_5_4_1_fig65.png)

**Fig. 65.** Cross-section, showing the varying height of snow in front of the plow when the system is in its steady state.

In many commercial applications the input data is *not* completely random; it already has a certain amount of existing order. Therefore the runs produced by replacement selection will tend to contain even more than $2P$ records. We shall see that the time required for external merge sorting is largely governed by the number of runs produced by the initial distribution phase, so that replacement selection becomes especially desirable; other types of internal sorting would produce about twice as many initial runs because of the limitations on memory size.

Let us now consider the process of creating initial runs by replacement selection in detail. The following algorithm is due to John R. Walters, James Painter, and Martin Zalk, who used it in a merge-sort program for the Philco 2000 in 1958. It incorporates a rather nice way to initialize the selection tree and to distinguish records belonging to different runs, as well as to flush out the last run, with comparatively simple and uniform logic. (The proper handling of the last run produced by replacement selection turns out to be a bit tricky,

<!-- [Vol. 3 | Book Page 257 | PDF Page 268] -->

![Fig. 66. Making initial runs by replacement selection](../../assets/vol3/fig_5_4_1_fig66.png)

**Fig. 66.** Making initial runs by replacement selection.

and it has tended to be a stumbling block for programmers.) The principal idea is to consider each key as a pair $(S, K)$, where $K$ is the original key and $S$ is the run number to which this record belongs. When such extended keys are lexicographically ordered, with $S$ as major key and $K$ as minor key, we obtain the output sequence produced by replacement selection.

The algorithm below uses a data structure containing $P$ nodes to represent the selection tree; the $j$th node $X[j]$ is assumed to contain $c$ words beginning in $\operatorname{LOC}(X[j]) = L_0 + cj$, for $0 \le j < P$, and it represents both internal node number $j$ and external node number $P + j$ in Fig. 63. There are several named fields in each node:
$$\begin{aligned}
\texttt{KEY} &= \text{the key stored in this external node;} \\
\texttt{RECORD} &= \text{the record stored in this external node (including \texttt{KEY} as a subfield);} \\
\texttt{LOSER} &= \text{pointer to the "loser" stored in this internal node;} \\
\texttt{RN} &= \text{run number of the record pointed to by \texttt{LOSER};} \\
\texttt{PE} &= \text{pointer to internal node above this external node in the tree;} \\
\texttt{PI} &= \text{pointer to internal node above this internal node in the tree.}
\end{aligned}$$
For example, when $P = 12$, internal node number $5$ and external node number $17$ of Fig. 63 would both be represented in $X[5]$, by the fields $\texttt{KEY} = 170$, $\texttt{LOSER} = L_0 + 9c$ (the address of external node number $21$), $\texttt{PE} = L_0 + 8c$, $\texttt{PI} = L_0 + 2c$.

The $\texttt{PE}$ and $\texttt{PI}$ fields have constant values, so they need not appear explicitly in memory; however, the initial phase of external sorting sometimes has trouble keeping up with the I/O devices, and it can be worthwhile to store these redundant values with the data instead of recomputing them each time.

**Algorithm R** (*Replacement selection*). This algorithm reads records sequentially from an input file and writes them sequentially onto an output file, producing $\texttt{RMAX}$ runs whose length is $P$ or more (except for the final run). There are $P \ge 2$ nodes, $X[0], \dots, X[P - 1]$, having fields as described above.

- **R1.** [Initialize.] Set $\texttt{RMAX} \leftarrow 0$, $\texttt{RC} \leftarrow 0$, $\texttt{LASTKEY} \leftarrow \infty$, $\texttt{Q} \leftarrow \operatorname{LOC}(X[0])$, and $\texttt{RQ} \leftarrow 0$. ($\texttt{RC}$ is the number of the current run and $\texttt{LASTKEY}$ is the key of the

<!-- [Vol. 3 | Book Page 258 | PDF Page 269] -->
last record output. The initial setting of $\texttt{LASTKEY}$ should be larger than any possible key; see exercise 8.) For $0 \le j < P$, set the initial contents of $X[j]$ as follows, when $\texttt{J} = \operatorname{LOC}(X[j])$:
$$\begin{aligned}
\texttt{LOSER(J)} &\leftarrow \texttt{J}; \qquad & \texttt{RN(J)} &\leftarrow 0; \\
\texttt{PE(J)} &\leftarrow \operatorname{LOC}\bigl(X[\lfloor(P + j)/2\rfloor]\bigr); \qquad & \texttt{PI(J)} &\leftarrow \operatorname{LOC}\bigl(X[\lfloor j/2\rfloor]\bigr).
\end{aligned}$$
(The settings of $\texttt{LOSER(J)}$ and $\texttt{RN(J)}$ are artificial ways to get the tree initialized by considering a fictitious run number $0$ that is never output. This is tricky; see exercise 10.)

- **R2.** [End of run?] If $\texttt{RQ} = \texttt{RC}$, go on to step R3. (Otherwise $\texttt{RQ} = \texttt{RC} + 1$ and we have just completed run number $\texttt{RC}$; any special actions required by a merging pattern for subsequent passes of the sort would be done at this point.) If $\texttt{RQ} > \texttt{RMAX}$, stop; otherwise set $\texttt{RC} \leftarrow \texttt{RQ}$.
- **R3.** [Output top of tree.] (Now $\texttt{Q}$ points to the "champion," and $\texttt{RQ}$ is its run number.) If $\texttt{RQ} \ne 0$, output $\texttt{RECORD(Q)}$ and set $\texttt{LASTKEY} \leftarrow \texttt{KEY(Q)}$.
- **R4.** [Input new record.] If the input file is exhausted, set $\texttt{RQ} \leftarrow \texttt{RMAX} + 1$ and go on to step R5. Otherwise set $\texttt{RECORD(Q)}$ to the next record from the input file. If $\texttt{KEY(Q)} < \texttt{LASTKEY}$ (so that this new record does not belong to the current run), set $\texttt{RQ} \leftarrow \texttt{RQ} + 1$ and then if $\texttt{RQ} > \texttt{RMAX}$ set $\texttt{RMAX} \leftarrow \texttt{RQ}$.
- **R5.** [Prepare to update.] (Now $\texttt{Q}$ points to a new record, whose run number is $\texttt{RQ}$.) Set $\texttt{T} \leftarrow \texttt{PE(Q)}$. ($\texttt{T}$ is a pointer variable that will move up the tree.)
- **R6.** [Set new loser.] If $\texttt{RN(T)} < \texttt{RQ}$ or if $\texttt{RN(T)} = \texttt{RQ}$ and $\texttt{KEY(LOSER(T))} < \texttt{KEY(Q)}$, then interchange $\texttt{LOSER(T)} \leftrightarrow \texttt{Q}$, $\texttt{RN(T)} \leftrightarrow \texttt{RQ}$. (Variables $\texttt{Q}$ and $\texttt{RQ}$ keep track of the current winner and its run number.)
- **R7.** [Move up.] If $\texttt{T} = \operatorname{LOC}(X[1])$ then go back to R2, otherwise set $\texttt{T} \leftarrow \texttt{PI(T)}$ and return to R6. $\blacksquare$

Algorithm R speaks of input and output of records one at a time, while in practice it is best to read and write relatively large blocks of records. Therefore some input and output buffers are actually present in memory, behind the scenes, effectively lowering the size of $P$. We shall illustrate this in Section 5.4.6.

**\*Delayed reconstitution of runs.** A very interesting way to improve on replacement selection has been suggested by R. J. Dinsmore [*CACM* **8** (1965), 48] using a concept that we shall call *degrees of freedom*. As we have seen, each block of records on tape within a run is in nondecreasing order, so that its first element is the lowest and its last element is the highest. In the ordinary process of replacement selection, the lowest element of each block within a run is never less than the highest element of the preceding block in that run; this is "1 degree of freedom." Dinsmore suggests relaxing this condition to "$m$ degrees of freedom," where the lowest element of each block may be less than the highest element of the preceding block so long as it is *not less than the highest elements in $m$ different preceding blocks of the same run.* Records within individual blocks are ordered, as before, but adjacent blocks need not be in order.

<!-- [Vol. 3 | Book Page 259 | PDF Page 270] -->
For example, suppose that there are just two records per block; the following sequence of blocks is a run with three degrees of freedom:
$$\lvert\; 08\;50 \;\rvert\; 06\;90 \;\rvert\; 17\;27 \;\rvert\; 42\;67 \;\rvert\; 51\;89 \;\rvert \tag{1}$$
A subsequent block that is to be part of the same run must begin with an element not less than the third largest element of $\{50, 90, 27, 67, 89\}$, namely $67$. The sequence (1) would not be a run if there were only two degrees of freedom, since $17$ is less than both $50$ and $90$.

A run with $m$ degrees of freedom can be "reconstituted" while it is being read during the next phase of sorting, so that for all practical purposes it is a run in the ordinary sense. We start by reading the first $m$ blocks into $m$ buffers, and doing an $m$-way merge on them; when one buffer is exhausted, we replace it with the $(m + 1)$st block, and so on. In this way we can recover the run as a single sequence, for the first word of every newly read block must be greater than or equal to the last word of the just-exhausted block (lest it be less than the highest elements in $m$ different blocks that precede it). This method of reconstituting the run is essentially like an $m$-way merge using a single tape unit for all the input blocks! The reconstitution procedure acts as a coroutine that is called upon to deliver one record of the run at a time. We could be reconstituting different runs from different tape units with different degrees of freedom, and merging the resulting runs, all at the same time, in essentially the same way as the four-way merge illustrated at the beginning of this section may be thought of as several two-way merges going on at once.

This ingenious idea is difficult to analyze precisely, but T. O. Espelid has shown how to extend the snowplow analogy to obtain an approximate formula for the behavior [*BIT* **16** (1976), 133–142]. According to his approximation, which agrees well with empirical tests, the run length will be about
$$2P + (m - 1.5)\left(\frac{2P + (m - 2)b}{2P + (2m - 3)b}\right)b,$$
when $b$ is the block size and $m \ge 2$. Such an increase may not be enough to justify the added complication; on the other hand, it may be advantageous when there is room for a rather large number of buffers during the second phase of sorting.

**\*Natural selection.** Another way to increase the run lengths produced by replacement selection has been explored by W. D. Frazer and C. K. Wong [*CACM* **15** (1972), 910–913]. Their idea is to proceed as in Algorithm R, except that a new record is not placed in the tree when its key is less than $\texttt{LASTKEY}$; it is output into an external *reservoir* instead, and another new record is read in. This process continues until the reservoir is filled with a certain number of records, $P'$; then the remainder of the current run is output from the tree, and the reservoir items are used as input for the next run.

The use of a reservoir tends to produce longer runs than replacement selection, because it reroutes the "dead" records that belong to the next run instead of letting them clutter up the tree; but it requires extra time for input and output

<!-- [Vol. 3 | Book Page 260 | PDF Page 271] -->

![Fig. 67. Equal amounts of snow are input and output; the plow moves dx in time dt](../../assets/vol3/fig_5_4_1_fig67.png)

**Fig. 67.** Equal amounts of snow are input and output; the plow moves $dx$ in time $dt$.

to and from the reservoir. When $P' > P$ it is possible that some records will be placed into the reservoir twice, but when $P' \le P$ this will never happen.

Frazer and Wong made extensive empirical tests of their method, noticing that when $P$ is reasonably large (say $P \ge 32$) and $P' = P$ the average run length for random data is approximately given by $eP$, where $e \approx 2.718$ is the base of natural logarithms. This phenomenon, and the fact that the method is an evolutionary improvement over simple replacement selection, naturally led them to call their method *natural selection*.

The "natural" law for run lengths can be proved by considering the snowplow of Fig. 64 again, and applying elementary calculus. Let $L$ be the length of the track, and let $x(t)$ be the position of the snowplow at time $t$, for $0 \le t \le T$. The reservoir is assumed to be full at time $T$, when the snow stops temporarily while the plow returns to its starting position (clearing the $P$ units of snow remaining in its path). The situation is the same as before except that the "balance condition" is different; instead of $P$ units of snow on the road at all times, we have $P$ units of snow in front of the plow, and the reservoir (behind the plow) gets up to $P' = P$ units. The snowplow advances by $dx$ during a time interval $dt$ if $h(x, t)\,dx$ records are output, where $h(x, t)$ is the height of the snow at time $t$ and position $x = x(t)$, measured in suitable units; hence $h(x, t) = h(x, 0) + Kt$ for all $x$, where $K$ is the rate of snowfall. Since the number of records in memory stays constant, $h(x, t)\,dx$ is also the number of records that are input *ahead* of the plow, namely $K\,dt\,(L - x)$ (see Fig. 67). Thus
$$\frac{dx}{dt} = \frac{K(L - x)}{h(x, t)}. \tag{2}$$
Fortunately, it turns out that $h(x, t)$ is constant, equal to $KT$, whenever $x = x(t)$ and $0 \le t \le T$, since the snow falls steadily at position $x(t)$ for $T - t$ units of time after the plow passes that point, plus $t$ units of time before it comes back. In other words, the plow sees all snow at the same height on its journey, assuming that a steady state has been reached where each journey is the same. Hence the total amount of snow cleared (the run length) is $LKT$; and the amount of snow in memory is the amount cleared after time $T$, namely $KT\bigl(L - x(T)\bigr)$. The solution to (2) such that $x(0) = 0$ is
$$x(t) = L(1 - e^{-t/T}); \tag{3}$$
hence $P = LKTe^{-1} = (\text{run length})/e$; and this is what we set out to prove.

<!-- [Vol. 3 | Book Page 261 | PDF Page 272] -->
Exercises 21 through 23 show that this analysis can be extended to the case of general $P'$; for example, when $P' = 2P$ the average run length turns out to be $e^\theta(e - \theta)P$, where $\theta = (e - \sqrt{e^2 - 4})/2$, a result that probably wouldn't have been guessed offhand! Table 2 shows the dependence of run length on reservoir size; the usefulness of natural selection in a given computer environment can be estimated by referring to this table. The table entries for reservoir size $< P$ use an improved technique that is discussed in exercise 27.

The ideas of delayed run reconstitution and natural selection can be combined, as discussed by T. C. Ting and Y. W. Wang in *Comp. J.* **20** (1977), 298–301.

**Table 2**
RUN LENGTHS BY NATURAL SELECTION

| Reservoir size | Run length | $k + \theta$ | Reservoir size | Run length | $k + \theta$ |
|---:|---:|---:|---:|---:|---:|
| $0.10000P$ | $2.15780P$ | $0.32071$ | $0.00000P$ | $2.00000P$ | $0.00000$ |
| $0.50000P$ | $2.54658P$ | $0.69952$ | $0.43428P$ | $2.50000P$ | $0.65348$ |
| $1.00000P$ | $2.71828P$ | $1.00000$ | $1.30432P$ | $3.00000P$ | $1.15881$ |
| $2.00000P$ | $3.53487P$ | $1.43867$ | $1.95014P$ | $3.50000P$ | $1.42106$ |
| $3.00000P$ | $4.16220P$ | $1.74773$ | $2.72294P$ | $4.00000P$ | $1.66862$ |
| $4.00000P$ | $4.69446P$ | $2.01212$ | $4.63853P$ | $5.00000P$ | $2.16714$ |
| $5.00000P$ | $5.16369P$ | $2.24938$ | $21.72222P$ | $10.00000P$ | $4.66667$ |
| $10.00000P$ | $7.00877P$ | $3.17122$ | $5.29143P$ | $5.29143P$ | $2.31329$ |

The quantity $k + \theta$ is defined in exercise 22, or (when $k = 0$) in exercise 27.

**\*Analysis of replacement selection.** Let us now return to the case of replacement selection without an auxiliary reservoir. The snowplow analogy gives us a fairly good indication of the average length of runs obtained by replacement selection in the steady-state limit, but it is possible to get much more precise information about Algorithm R by applying the facts about runs in permutations that we have studied in Section 5.1.3. For this purpose it is convenient to assume that the input file is an arbitrarily long sequence of independent random real numbers between $0$ and $1$.

Let
$$g_P(z_1, z_2, \dots, z_k) = \sum_{l_1, l_2, \dots, l_k \ge 0} a_P(l_1, l_2, \dots, l_k) z_1^{l_1} z_2^{l_2} \dots z_k^{l_k}$$
be the generating function for run lengths produced by $P$-way replacement selection on such a file, where $a_P(l_1, l_2, \dots, l_k)$ is the probability that the first run has length $l_1$, the second has length $l_2$, $\dots$, the $k$th has length $l_k$. The following "independence theorem" is basic, since it reduces the analysis to the case $P = 1$:

**Theorem K.** $g_P(z_1, z_2, \dots, z_k) = g_1(z_1, z_2, \dots, z_k)^P$.

*Proof.* Let the input keys be $X_1, X_2, X_3, \dots\,$. Algorithm R partitions them into $P$ subsequences, according to which external node position they occupy in the

<!-- [Vol. 3 | Book Page 262 | PDF Page 273] -->
tree; the subsequence containing $X_n$ is determined by the values of $X_1, \dots, X_{n-1}$. Each of these subsequences is therefore an independent sequence of independent random numbers between $0$ and $1$. Furthermore, the output of replacement selection is precisely what would be obtained by doing a $P$-way merge on these subsequences; an element belongs to the $j$th run of a subsequence if and only if it belongs to the $j$th run produced by replacement selection (since $\texttt{LASTKEY}$ and $\texttt{KEY(Q)}$ belong to the same subsequence in step R4).

In other words, we might just as well assume that Algorithm R is being applied to $P$ independent random input files, and that step R4 reads the next record from the file corresponding to external node $\texttt{Q}$; in this sense, the algorithm is equivalent to a $P$-way merge, with "stepdowns" marking the ends of the runs.

Thus the output has runs of lengths $(l_1, \dots, l_k)$ if and only if the subsequences have runs of respective lengths $(l_{11}, \dots, l_{1k})$, $\dots$, $(l_{P1}, \dots, l_{Pk})$, where the $l_{ij}$ are some nonnegative integers satisfying $\sum_{1 \le i \le P} l_{ij} = l_j$ for $1 \le j \le k$. It follows that
$$a_P(l_1, \dots, l_k) = \sum_{\substack{l_{11} + \dots + l_{P1} = l_1 \\ \vdots \\ l_{1k} + \dots + l_{Pk} = l_k}} a_1(l_{11}, \dots, l_{1k}) \dots a_1(l_{P1}, \dots, l_{Pk}),$$
and this is equivalent to the desired result. $\blacksquare$

We have discussed the average length $L_k$ of the $k$th run, when $P = 1$, in Section 5.1.3, where the values are tabulated in Table 5.1.3–2. Theorem K implies that the average length of the $k$th run for general $P$ is $P$ times as long as the average when $P = 1$, namely $L_k P$; and the variance is also $P$ times as large, so the standard deviation of the run length is proportional to $\sqrt{P}$. These results were first derived by B. J. Gassner about 1958.

Thus the first run produced by Algorithm R will be about $(e - 1)P \approx 1.718P$ records long, for random data; the second run will be about $(e^2 - 2e)P \approx 1.952P$ records long; the third, about $1.996P$; and subsequent runs will be very close to $2P$ records long until we get to the last two runs (see exercise 14). The standard deviation of most of these run lengths is approximately $\sqrt{(4e - 10)P} \approx 0.934\sqrt{P}$ [*CACM* **6** (1963), 685–687]. Furthermore, exercise 5.1.3–10 shows that the *total* length of the first $k$ runs will be fairly close to $(2k - \frac{1}{3})P$, with a standard deviation of $\bigl((\frac{2}{3}k + \frac{2}{9})P\bigr)^{1/2}$. The generating functions $g_1(z, z, \dots, z)$ and $g_1(1, \dots, 1, z)$ are derived in exercises 5.1.3–9 and 11.

The analysis above has assumed that the input file is infinitely long, but the proof of Theorem K shows that the same probability $a_P(l_1, \dots, l_k)$ would be obtained in any random input sequence containing at least $l_1 + \dots + l_k + P$ elements. So the results above are applicable for, say, files of size $N > (2k + 1)P$, in view of the small standard deviation.

We will be seeing some applications in which the merging pattern wants some of the runs to be ascending and some to be descending. Since the residue accumulated in memory at the end of an ascending run tends to contain numbers somewhat smaller on the average than random data, a change in the direction

<!-- [Vol. 3 | Book Page 263 | PDF Page 274] -->
of ordering decreases the average length of the runs. Consider, for example, a snowplow that must make a U-turn every time it reaches an end of a straight road; it will go very speedily over the area just plowed. The run lengths when directions are reversed vary between $1.5P$ and $2P$ for random data (see exercise 24).

### EXERCISES

**1.** $[10]$ What is Step 4, in the example of four-way merging at the beginning of this section?

**2.** $[12]$ What changes would be made to the tree of Fig. 63 if the key $061$ were replaced by $612$?

**3.** $[16]$ (E. F. Moore.) What output is produced by four-way replacement selection when it is applied to successive words of the following sentence:
```text
fourscore and seven years ago our fathers brought forth
on this continent a new nation conceived in liberty and
dedicated to the proposition that all men are created equal.
```
(Use ordinary alphabetic order, treating each word as one key.)

**4.** $[16]$ Apply four-way *natural* selection to the sentence in exercise 3, using a reservoir of capacity $4$.

**5.** $[00]$ True or false: Replacement selection using a tree works only when $P$ is a power of $2$ or the sum of two powers of $2$.

**6.** $[15]$ Algorithm R specifies that $P$ must be $\ge 2$; what comparatively small changes to the algorithm would make it valid for all $P \ge 1$?

**7.** $[17]$ What does Algorithm R do when there is no input at all?

**8.** $[20]$ Algorithm R makes use of an artificial key "$\infty$" that must be larger than any possible key. Show that the algorithm might fail if an actual key were equal to $\infty$, and explain how to modify the algorithm in case the implementation of a true $\infty$ is inconvenient.

▶ **9.** $[23]$ How would you modify Algorithm R so that it causes certain specified runs (depending on $\texttt{RC}$) to be output in ascending order, and others in descending order?

**10.** $[26]$ The initial setting of the $\texttt{LOSER}$ pointers in step R1 usually doesn't correspond to any actual tournament, since external node $P + j$ may not lie in the subtree below internal node $j$. Explain why Algorithm R works anyway. [*Hint:* Would the algorithm work if $\{\texttt{LOSER}(\operatorname{LOC}(X[0])), \dots, \texttt{LOSER}(\operatorname{LOC}(X[P - 1]))\}$ were set to an *arbitrary* permutation of $\{\operatorname{LOC}(X[0]), \dots, \operatorname{LOC}(X[P - 1])\}$ in step R1?]

**11.** $[M25]$ True or false: The probability that $\texttt{KEY(Q)} < \texttt{LASTKEY}$ in step R4 is approximately $\frac{1}{2}$, assuming random input.

**12.** $[M46]$ Carry out a detailed analysis of the number of times each portion of Algorithm R is executed; for example, how often are interchanges made in step R6?

**13.** $[13]$ Why is the second run produced by replacement selection usually longer than the first run?

▶ **14.** $[HM25]$ Use the snowplow analogy to estimate the average length of the *last two runs* produced by replacement selection on a long sequence of input data.

<!-- [Vol. 3 | Book Page 264 | PDF Page 275] -->
**15.** $[20]$ True or false: The final run produced by replacement selection never contains more than $P$ records. Discuss your answer.

**16.** $[M26]$ Find a "simple" necessary and sufficient condition that a file $R_1\,R_2\dots R_N$ will be completely sorted in one pass by $P$-way replacement selection. What is the probability that this happens, as a function of $P$ and $N$, when the input is a random permutation of $\{1, 2, \dots, N\}$?

**17.** $[20]$ What is output by Algorithm R when the input keys are in decreasing order, $K_1 \ge K_2 \ge \dots \ge K_N$?

▶ **18.** $[22]$ What happens if Algorithm R is applied *again* to an output file that was produced by Algorithm R?

**19.** $[HM22]$ Use the snowplow analogy to prove that the first run produced by replacement selection is approximately $(e - 1)P$ records long.

**20.** $[HM24]$ Approximately how long is the first run produced by natural selection, when $P = P'$?

▶ **21.** $[HM23]$ Determine the approximate length of runs produced by natural selection when $P' < P$.

**22.** $[HM40]$ The purpose of this exercise is to determine the average run length obtained in natural selection, when $P' > P$. Let $\kappa = k + \theta$ be a real number $\ge 1$, where $k = \lfloor \kappa \rfloor$ and $\theta = \kappa \bmod 1$, and consider the function $F(\kappa) = F_k(\theta)$, where $F_k(\theta)$ is the polynomial defined by the generating function
$$\sum_{k \ge 0} F_k(\theta) z^k = e^{-\theta z} / (1 - z e^{1 - z}).$$
Thus, $F_0(\theta) = 1$, $F_1(\theta) = e - \theta$, $F_2(\theta) = e^2 - e - e\theta + \frac{1}{2}\theta^2$, etc.

Suppose that a snowplow starts out at time $0$ to simulate the process of natural selection, and suppose that after $T$ units of time exactly $P$ snowflakes have fallen behind it. At this point a second snowplow begins on the same journey, occupying the same position at time $t + T$ as the first snowplow did at time $t$. Finally, at time $\kappa T$, exactly $P'$ snowflakes have fallen behind the first snowplow; it instantaneously plows the rest of the road and disappears.

Using this model to represent the process of natural selection, show that a run length equal to $e^\theta F(\kappa) P$ is obtained when
$$P'/P = k + 1 + e^\theta\left(\kappa F(\kappa) - \sum_{j=0}^k F(\kappa - j)\right).$$

**23.** $[HM35]$ The preceding exercise analyzes natural selection when the records from the reservoir are always read in the same order that they were written, first-in-first-out. Find the approximate run length that would be obtained if the reservoir contents from the preceding run were read in completely *random* order, as if the records in the reservoir had been thoroughly shuffled between runs.

**24.** $[HM39]$ The purpose of this exercise is to analyze the effect caused by haphazardly changing the direction of runs in replacement selection.
- a) Let $g_P(z_1, z_2, \dots, z_k)$ be a generating function defined as in Theorem K, but with each of the $k$ runs specified as to whether it is to be ascending or descending.

<!-- [Vol. 3 | Book Page 265 | PDF Page 276] -->
For example, we might say that all odd-numbered runs are ascending, all even-numbered runs are descending. Show that Theorem K is valid for each of the $2^k$ generating functions of this type.
- b) As a consequence of (a), we may assume that $P = 1$. We may also assume that the input is a uniformly distributed sequence of independent random numbers between $0$ and $1$. Let
$$a(x, y) = \begin{cases} e^{1-x} - e^{y-x}, & \text{if } x \le y; \\ e^{1-x}, & \text{if } x > y. \end{cases}$$
Given that $f(x)\,dx$ is the probability that a certain ascending run begins with $x$, prove that $\bigl(\int_0^1 a(x, y) f(x)\,dx\bigr)\,dy$ is the probability that the following run begins with $y$. [*Hint:* Consider, for each $n \ge 0$, the probability that $x \le X_1 \le \dots \le X_n > y$, when $x$ and $y$ are given.]
- c) Consider runs that change direction with probability $p$; in other words, the direction of each run after the first is randomly chosen to be the same as that of the previous run, $q = (1 - p)$ of the time, but it is to be in the opposite direction $p$ of the time. (Thus when $p = 0$, all runs have the same direction; when $p = 1$, the runs alternate in direction; and when $p = \frac{1}{2}$, the runs are independently random.) Let
$$f_1(x) = 1, \qquad f_{n+1}(y) = p \int_0^1 a(x, y) f_n(1 - x)\,dx + q \int_0^1 a(x, y) f_n(x)\,dx.$$
Show that the probability that the $n$th run begins with $x$ is $f_n(x)\,dx$ when the $(n - 1)$st run is ascending, $f_n(1 - x)\,dx$ when the $(n - 1)$st run is descending.
- d) Find a solution $f$ to the steady-state equations
$$f(y) = p \int_0^1 a(x, y) f(1 - x)\,dx + q \int_0^1 a(x, y) f(x)\,dx, \qquad \int_0^1 f(x)\,dx = 1.$$
[*Hint:* Show that $f''(x)$ is independent of $x$.]
- e) Show that the sequence $f_n(x)$ in part (c) converges rather rapidly to the function $f(x)$ in part (d).
- f) Show that the average length of an ascending run starting with $x$ is $e^{1-x}$.
- g) Finally, put all these results together to prove the following theorem: *If the directions of consecutive runs are independently reversed with probability $p$ in replacement selection, the average run length approaches $\bigl(6/(3 + p)\bigr)P$.*

(The case $p = 1$ of this theorem was first derived by Knuth [*CACM* **6** (1963), 685–688]; the case $p = \frac{1}{2}$ was first proved by A. G. Konheim in 1970.)

**25.** $[HM40]$ Consider the following procedure:
- **N1.** Read a record into a one-word "reservoir." Then read another record, $\texttt{R}$, and let $\texttt{K}$ be its key.
- **N2.** Output the reservoir, set $\texttt{LASTKEY}$ to its key, and set the reservoir empty.
- **N3.** If $\texttt{K} < \texttt{LASTKEY}$ then output $\texttt{R}$ and set $\texttt{LASTKEY} \leftarrow \texttt{K}$ and go to N5.
- **N4.** If the reservoir is nonempty, return to N2; otherwise enter $\texttt{R}$ into the reservoir.
- **N5.** Read in a new record, $\texttt{R}$, and let $\texttt{K}$ be its key. Go to N3. $\blacksquare$

This is essentially equivalent to natural selection with $P = 1$ and with $P' = 1$ or $2$ (depending on whether you choose to empty the reservoir at the moment it fills or at

<!-- [Vol. 3 | Book Page 266 | PDF Page 277] -->
the moment it is about to overfill), except that it produces *descending* runs, and it never stops. The latter anomalies are convenient and harmless assumptions for the purposes of this problem.

Proceeding as in exercise 24, let $f_n(x, y)\,dy\,dx$ be the probability that $x$ and $y$ are the respective values of $\texttt{LASTKEY}$ and $\texttt{K}$ just after the $n$th time step N2 is performed. Prove that there is a function $g_n(x)$ of one variable such that $f_n(x, y) = g_n(x)$ when $x < y$, and $f_n(x, y) = g_n(x) - e^{-y}\bigl(g_n(x) - g_n(y)\bigr)$ when $x > y$. This function $g_n(x)$ is defined by the relations $g_1(x) = 1$,
$$\begin{aligned}
g_{n+1}(x) &= \int_0^x e^u g_n(u)\,du + \int_0^x dv\,(v + 1)\int_v^1 du\,\bigl((e^v - 1)g_n(u) + g_n(v)\bigr) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + x \int_x^1 dv \int_v^1 du\,\bigl((e^v - 1)g_n(u) + g_n(v)\bigr).
\end{aligned}$$
Show further that the expected length of the $n$th run is
$$\int_0^1 dx \int_0^x dy\,\bigl(g_n(x)(e^y - 1) + g_n(y)\bigr)(2 - \tfrac{1}{2}y^2) + \int_0^1 dx\,(1 - x)g_n(x)e^x.$$
[*Note:* The steady-state solution to these equations appears to be very complicated; it has been obtained numerically by J. McKenna, who showed that the run lengths approach a limiting value $\approx 2.61307209$. Theorem K does not apply to natural selection, so the case $P = 1$ does not carry over to other $P$.]

**26.** $[M33]$ Considering the algorithm in exercise 25 as a definition of natural selection when $P' = 1$, find the expected length of the *first* run when $P' = r$, for any $r \ge 0$, as follows.
- a) Show that the first run has length $n$ with probability
$$(n + r)\left[\begin{matrix} n + r \\ n \end{matrix}\right] \Big/ (n + r + 1)!.$$
- b) Define "associated Stirling numbers" $\bigl[\bigl[\begin{smallmatrix} n \\ m \end{smallmatrix}\bigr]\bigr]$ by the rules
$$\left[\!\left[\begin{matrix} 0 \\ m \end{matrix}\right]\!\right] = \delta_{m0}, \qquad \left[\!\left[\begin{matrix} n \\ m \end{matrix}\right]\!\right] = (n + m - 1)\left(\left[\!\left[\begin{matrix} n - 1 \\ m \end{matrix}\right]\!\right] + \left[\!\left[\begin{matrix} n - 1 \\ m - 1 \end{matrix}\right]\!\right]\right) \qquad \text{for } n > 0.$$
Prove that
$$\left[\begin{matrix} n + r \\ n \end{matrix}\right] = \sum_{k=0}^r \binom{n + r}{k + r} \left[\!\left[\begin{matrix} r \\ k \end{matrix}\right]\!\right].$$
- c) Prove that the average length of the first run is therefore $c_r e - r - 1$, where
$$c_r = \sum_{k=0}^r \left[\!\left[\begin{matrix} r \\ k \end{matrix}\right]\!\right] \frac{r + k + 1}{(r + k)!}.$$

▶ **27.** $[HM30]$ (W. Dobosiewicz.) When natural selection is used with $P' < P$, we need not stop forming a run when the reservoir becomes full; we can store records that do not belong to the current run in the main priority queue, as in replacement selection, until only $P'$ records of the current run are left. Then we can flush them to the output and replace them with the reservoir contents.

How much better is this method than the simpler approach analyzed in exercise 21?

**28.** $[25]$ The text considers only the case that all records to be sorted have a fixed size. How can replacement selection be done reasonably well on *variable-length* records?

<!-- [Vol. 3 | Book Page 267 | PDF Page 278] -->
**29.** $[22]$ Consider the $2^k$ nodes of a complete binary tree that has been right-threaded, illustrated here when $k = 3$:

![Right-threaded complete binary tree in Exercise 29](../../assets/vol3/fig_5_4_1_ex29.png)

(Compare with 2.3.1–(10); the top node is the list head, and the dotted lines are thread links. In this exercise we are not concerned with sorting but rather with the structure of complete binary trees when a list-head-like node $0$ has been added above node $1$, as in the "tree of losers," Fig. 63.)

Show how to assign the $2^{n+k}$ internal nodes of a large tree of losers onto these $2^k$ host nodes so that (i) every host node holds exactly $2^n$ nodes of the large tree; (ii) adjacent nodes in the large tree either are assigned to the same host node or to host nodes that are adjacent (linked); and (iii) no two pairs of adjacent nodes in the large tree are separated by the same link in the host tree. [Multiple virtual processors in a large binary tree network can thereby be mapped to actual processors without undue congestion in the communication links.]

**30.** $[M29]$ Prove that if $n \ge k \ge 1$, the construction in the preceding exercise is optimum, in the sense that *any* $2^k$-node host graph satisfying (i), (ii), and (iii) must have at least $2^k + 2^{k-1} - 1$ edges (links) between nodes.
