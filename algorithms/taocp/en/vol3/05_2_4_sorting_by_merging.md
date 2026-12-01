<!-- [Vol. 3 | Book Page 158 | PDF Page 169] -->

# 5.2.4. Sorting by Merging

*Merging* (or *collating*) means the combination of two or more ordered files into a single ordered file. For example, we can merge the two files $503\ 703\ 765$ and $087\ 512\ 677$ to obtain $087\ 503\ 512\ 677\ 703\ 765$. A simple way to accomplish this is to compare the two smallest items, output the smallest, and then repeat the same process. Starting with
$$\left\{\begin{array}{l}
503\ 703\ 765 \\
087\ 512\ 677
\end{array}\right.$$
we obtain
$$087\ \left\{\begin{array}{l}
503\ 703\ 765 \\
512\ 677
\end{array}\right.$$
then
$$087\ 503\ \left\{\begin{array}{l}
703\ 765 \\
512\ 677
\end{array}\right.$$
and
$$087\ 503\ 512\ \left\{\begin{array}{l}
703\ 765 \\
677
\end{array}\right.$$
and so on. Some care is necessary when one of the two files becomes exhausted; a detailed description of the process appears in the following algorithm:

**Algorithm M** (*Two-way merge*). This algorithm merges nonempty ordered files $x_1 \le x_2 \le \cdots \le x_m$ and $y_1 \le y_2 \le \cdots \le y_n$ into a single file $z_1 \le z_2 \le \cdots \le z_{m+n}$.

- **M1.** [Initialize.] Set $i \leftarrow 1$, $j \leftarrow 1$, $k \leftarrow 1$.
- **M2.** [Find smaller.] If $x_i \le y_j$, go to step M3, otherwise go to M5.

<!-- [Vol. 3 | Book Page 159 | PDF Page 170] -->

![Fig. 29. Merging $x_1 \le \cdots \le x_m$ with $y_1 \le \cdots \le y_n$.](../../assets/vol3/fig_05_29_two_way_merge.png)

- **M3.** [Output $x_i$.] Set $z_k \leftarrow x_i$, $k \leftarrow k + 1$, $i \leftarrow i + 1$. If $i \le m$, return to M2.
- **M4.** [Transmit $y_j, \ldots, y_n$.] Set $(z_k, \ldots, z_{m+n}) \leftarrow (y_j, \ldots, y_n)$ and terminate the algorithm.
- **M5.** [Output $y_j$.] Set $z_k \leftarrow y_j$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. If $j \le n$, return to M2.
- **M6.** [Transmit $x_i, \ldots, x_m$.] Set $(z_k, \ldots, z_{m+n}) \leftarrow (x_i, \ldots, x_m)$ and terminate the algorithm. $\blacksquare$

We shall see in Section 5.3.2 that this straightforward procedure is essentially the best possible way to merge on a conventional computer, when $m \approx n$. (On the other hand, when $m$ is much smaller than $n$, it is possible to devise more efficient merging algorithms, although they are rather complicated in general.) Algorithm M could be made slightly simpler without much loss of efficiency by placing sentinel elements $x_{m+1} = y_{n+1} = \infty$ at the end of the input files, stopping just before $\infty$ is output. For an analysis of Algorithm M, see exercise 2.

The total amount of work involved in Algorithm M is essentially proportional to $m + n$, so it is clear that merging is a simpler problem than sorting. Furthermore, we can reduce the problem of sorting to merging, because we can repeatedly merge longer and longer subfiles until everything is in sort. We may consider this to be an extension of the idea of insertion sorting: Inserting a new element into a sorted file is the special case $n = 1$ of merging. If we want to speed up the insertion process we can consider inserting several elements at a time, “batching” them, and this leads naturally to the general idea of merge sorting. From a historical point of view, merge sorting was one of the very first methods proposed for computer sorting; it was suggested by John von Neumann as early as 1945 (see Section 5.5).

We shall study merging in considerable detail in Section 5.4, with regard to external sorting algorithms; our main concern in the present section is the somewhat simpler question of merge sorting within a high-speed random-access memory.

Table 1 shows a merge sort that “burns the candle at both ends” in a manner similar to the scanning procedure we have used in quicksort and radix exchange: We examine the input from the left and from the right, working towards the

<!-- [Vol. 3 | Book Page 160 | PDF Page 171] -->

middle. Ignoring the top line of the table for a moment, let us consider the transformation from line 2 to line 3. At the left we have the ascending run $503\ 703\ 765$; at the right, reading leftwards, we have the run $087\ 512\ 677$. Merging these two sequences leads to $087\ 503\ 512\ 677\ 703\ 765$, which is placed at the left of line 3. Then the keys $061\ 612\ 908$ in line 2 are merged with $170\ 509\ 897$, and the result ($061\ 170\ 509\ 612\ 897\ 908$) is recorded at the *right* end of line 3. Finally, $154\ 275\ 426\ 653$ is merged with $653$ — discovering the overlap before it causes any harm — and the result is placed at the left, following the previous run. Line 2 of the table was formed in the same way from the original input in line 1.

**Table 1**
NATURAL TWO-WAY MERGE SORTING

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\underline{503}\!\mid & \underline{087} & \underline{512}\!\mid & \underline{061} & \underline{908}\!\mid & \underline{170} & \underline{897}\!\mid & \underline{275} & \!\mid\overline{\underline{653}}\!\mid & \overline{426} & \overline{154} & \!\mid\overline{509} & \!\mid\overline{612} & \!\mid\overline{677} & \!\mid\overline{765} & \overline{703} \\[3pt]
\underline{503} & \underline{703} & \underline{765}\!\mid & \underline{061} & \underline{612} & \underline{908}\!\mid & \underline{154} & \underline{275} & \underline{426} & \!\mid\overline{\underline{653}}\!\mid & \!\mid\overline{897} & \overline{509} & \overline{170} & \!\mid\overline{677} & \overline{512} & \overline{087} \\[3pt]
\underline{087} & \underline{503} & \underline{512} & \underline{677} & \underline{703} & \underline{765}\!\mid & \underline{154} & \underline{275} & \underline{426} & \!\mid\overline{\underline{653}}\!\mid & \!\mid\overline{908} & \overline{897} & \overline{612} & \overline{509} & \overline{170} & \overline{061} \\[3pt]
\underline{061} & \underline{087} & \underline{170} & \underline{503} & \underline{509} & \underline{512} & \underline{612} & \underline{677} & \underline{703} & \underline{765} & \underline{897} & \!\mid\overline{\underline{908}}\!\mid & \overline{653} & \overline{426} & \overline{275} & \overline{154} \\[3pt]
\underline{061} & \underline{087} & \underline{154} & \underline{170} & \underline{275} & \underline{426} & \underline{503} & \underline{509} & \underline{512} & \underline{612} & \underline{653} & \underline{677} & \underline{703} & \underline{765} & \underline{897} & \!\mid\overline{\underline{908}}\!\mid
\end{array}$$

Vertical lines in Table 1 represent the boundaries between runs. They are the so-called *stepdowns*, where a smaller element follows a larger one in the direction of reading. We generally encounter an ambiguous situation in the middle of the file, when we read the same key from both directions; this causes no problem if we are a little bit careful as in the following algorithm. The method is traditionally called a “natural” merge because it makes use of the runs that occur naturally in its input.

**Algorithm N** (*Natural two-way merge sort*). Records $R_1, \ldots, R_N$ are sorted using two areas of memory, each of which is capable of holding $N$ records. For convenience, we shall say that the records of the second area are $R_{N+1}, \ldots, R_{2N}$, although it is not really necessary that $R_{N+1}$ be adjacent to $R_N$. The initial contents of $R_{N+1}, \ldots, R_{2N}$ are immaterial. After sorting is complete, the keys will be in order, $K_1 \le \cdots \le K_N$.

- **N1.** [Initialize.] Set $s \leftarrow 0$. (When $s = 0$, we will be transferring records from the $(R_1, \ldots, R_N)$ area to the $(R_{N+1}, \ldots, R_{2N})$ area; when $s = 1$, we will be going the other way.)
- **N2.** [Prepare for pass.] If $s = 0$, set $i \leftarrow 1$, $j \leftarrow N$, $k \leftarrow N + 1$, $l \leftarrow 2N$; if $s = 1$, set $i \leftarrow N + 1$, $j \leftarrow 2N$, $k \leftarrow 1$, $l \leftarrow N$. (Variables $i, j, k, l$ point to the current positions in the “source files” being read and the “destination files” being written.) Set $d \leftarrow 1$, $f \leftarrow 1$. (Variable $d$ gives the current direction of output; $f$ is set to zero if future passes are necessary.)
- **N3.** [Compare $K_i : K_j$.] If $K_i > K_j$, go to step N8. If $i = j$, set $R_k \leftarrow R_i$ and go to N13.

<!-- [Vol. 3 | Book Page 161 | PDF Page 172] -->

![Fig. 30. Merge sorting.](../../assets/vol3/fig_05_30_merge_sorting_flowchart.png)

- **N4.** [Transmit $R_i$.] (Steps N4–N7 are analogous to steps M3–M4 of Algorithm M.) Set $R_k \leftarrow R_i$, $k \leftarrow k + d$.
- **N5.** [Stepdown?] Increase $i$ by $1$. Then if $K_{i-1} \le K_i$, go back to step N3.
- **N6.** [Transmit $R_j$.] Set $R_k \leftarrow R_j$, $k \leftarrow k + d$.
- **N7.** [Stepdown?] Decrease $j$ by $1$. Then if $K_{j+1} \le K_j$, go back to step N6; otherwise go to step N12.
- **N8.** [Transmit $R_j$.] (Steps N8–N11 are dual to steps N4–N7.) Set $R_k \leftarrow R_j$, $k \leftarrow k + d$.
- **N9.** [Stepdown?] Decrease $j$ by $1$. Then if $K_{j+1} \le K_j$, go back to step N3.
- **N10.** [Transmit $R_i$.] Set $R_k \leftarrow R_i$, $k \leftarrow k + d$.
- **N11.** [Stepdown?] Increase $i$ by $1$. Then if $K_{i-1} \le K_i$, go back to step N10.
- **N12.** [Switch sides.] Set $f \leftarrow 0$, $d \leftarrow -d$, and interchange $k \leftrightarrow l$. Return to step N3.
- **N13.** [Switch areas.] If $f = 0$, set $s \leftarrow 1 - s$ and return to N2. Otherwise sorting is complete; if $s = 0$, set $(R_1, \ldots, R_N) \leftarrow (R_{N+1}, \ldots, R_{2N})$. (This last copying operation is unnecessary if it is acceptable to have the output in $(R_{N+1}, \ldots, R_{2N})$ about half of the time.) $\blacksquare$

This algorithm contains one tricky feature that is explained in exercise 5.

It would not be difficult to program Algorithm N for MIX, but we can deduce the essential facts of its behavior without constructing the entire program. The number of ascending runs in the input will be about $\frac{1}{2}N$, under random conditions, since we have $K_i > K_{i+1}$ with probability $\frac{1}{2}$; detailed information about the number of runs, under slightly different hypotheses, has been derived

<!-- [Vol. 3 | Book Page 162 | PDF Page 173] -->

in Section 5.1.3. Each pass cuts the number of runs in half (except in unusual cases such as the situation in exercise 6). So the number of passes will usually be about $\lg \frac{1}{2}N = \lg N - 1$. Each pass requires us to transmit each of the $N$ records, and by exercise 2 most of the time is spent in steps N3, N4, N5, N8, N9. We can sketch the time in the inner loop as follows, if we assume that there is low probability of equal keys:
$$\begin{array}{rlllr}
& & \text{Step} & \text{Operations} & \text{Time} \\[2pt]
& & \text{N3} & \texttt{CMPA, JG, JE} & 3.5u \\
\text{Either} & \smash{\left\{\vphantom{\begin{array}{l}1\\1\end{array}}\right.} & \text{N4} & \texttt{STA, INC} & 3u \\
& & \text{N5} & \texttt{INC, LDA, CMPA, JGE} & 6u \\
\text{Or} & \smash{\left\{\vphantom{\begin{array}{l}1\\1\end{array}}\right.} & \text{N8} & \texttt{STX, INC} & 3u \\
& & \text{N9} & \texttt{DEC, LDX, CMPX, JGE} & 6u
\end{array}$$
Thus about $12.5u$ is spent on each record in each pass, and the total running time will be asymptotically $12.5N \lg N$, for both the average case and the worst case. This is slower than quicksort’s average time, and it may not be enough better than heapsort to justify taking twice as much memory space, since the asymptotic running time of Program 5.2.3H is never more than $18N \lg N$.

The boundary lines between runs are determined in Algorithm N entirely by stepdowns. This has the possible advantage that input files with a preponderance of increasing order can be handled very quickly, and so can input files with a preponderance of decreasing order; but it slows down the main loop of the calculation. Instead of testing stepdowns, we can determine the length of runs artificially, by saying that all runs in the input have length $1$, all runs after the first pass (except possibly the last run) have length $2, \ldots,$ all runs after $k$ passes (except possibly the last run) have length $2^k$. This is called a *straight* two-merge, as opposed to the “natural” merge in Algorithm N.

Straight two-way merging is very similar to Algorithm N, and it has essentially the same flow chart; but things are sufficiently different that we had better write down the whole algorithm again:

**Algorithm S** (*Straight two-way merge sort*). Records $R_1, \ldots, R_N$ are sorted using two memory areas as in Algorithm N.

- **S1.** [Initialize.] Set $s \leftarrow 0$, $p \leftarrow 1$. (For the significance of variables $s, i, j, k, l$, and $d$, see Algorithm N. Here $p$ represents the size of ascending runs to be merged on the current pass; further variables $q$ and $r$ will keep track of the number of unmerged items in a run.)
- **S2.** [Prepare for pass.] If $s = 0$, set $i \leftarrow 1$, $j \leftarrow N$, $k \leftarrow N$, $l \leftarrow 2N + 1$; if $s = 1$, set $i \leftarrow N + 1$, $j \leftarrow 2N$, $k \leftarrow 0$, $l \leftarrow N + 1$. Then set $d \leftarrow 1$, $q \leftarrow p$, $r \leftarrow p$.
- **S3.** [Compare $K_i : K_j$.] If $K_i > K_j$, go to step S8.
- **S4.** [Transmit $R_i$.] Set $k \leftarrow k + d$, $R_k \leftarrow R_i$.
- **S5.** [End of run?] Set $i \leftarrow i + 1$, $q \leftarrow q - 1$. If $q > 0$, go back to step S3.
- **S6.** [Transmit $R_j$.] Set $k \leftarrow k + d$. Then if $k = l$, go to step S13; otherwise set $R_k \leftarrow R_j$.

<!-- [Vol. 3 | Book Page 163 | PDF Page 174] -->

**Table 2**
STRAIGHT TWO-WAY MERGE SORTING

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\hline
503\!\mid & \!\!087\!\mid & \!\!512\!\mid & \!\!061\!\mid & \!\!908\!\mid & \!\!170\!\mid & \!\!897\!\mid & \!\!275\,\mathbf{\Vert} & \!\!653\!\mid & \!\!426\!\mid & \!\!154\!\mid & \!\!509\!\mid & \!\!612\!\mid & \!\!677\!\mid & \!\!765\!\mid & \!\!703 \\
503\phantom{\!\mid} & 703\!\mid & \!\!512\phantom{\!\mid} & 677\!\mid & \!\!509\phantom{\!\mid} & 908\!\mid & \!\!426\phantom{\!\mid} & 897\,\mathbf{\Vert} & \!\!653\phantom{\!\mid} & 275\!\mid & \!\!170\phantom{\!\mid} & 154\!\mid & \!\!612\phantom{\!\mid} & 061\!\mid & \!\!765\phantom{\!\mid} & 087 \\
087\phantom{\!\mid} & 503\phantom{\!\mid} & 703\phantom{\!\mid} & 765\!\mid & \!\!154\phantom{\!\mid} & 170\phantom{\!\mid} & 509\phantom{\!\mid} & 908\,\mathbf{\Vert} & \!\!897\phantom{\!\mid} & 653\phantom{\!\mid} & 426\phantom{\!\mid} & 275\!\mid & \!\!677\phantom{\!\mid} & 612\phantom{\!\mid} & 512\phantom{\!\mid} & 061 \\
061\phantom{\!\mid} & 087\phantom{\!\mid} & 503\phantom{\!\mid} & 512\phantom{\!\mid} & 612\phantom{\!\mid} & 677\phantom{\!\mid} & 703\phantom{\!\mid} & 765\,\mathbf{\Vert} & \!\!908\phantom{\!\mid} & 897\phantom{\!\mid} & 653\phantom{\!\mid} & 509\phantom{\!\mid} & 426\phantom{\!\mid} & 275\phantom{\!\mid} & 170\phantom{\!\mid} & 154 \\
061\phantom{\!\mid} & 087\phantom{\!\mid} & 154\phantom{\!\mid} & 170\phantom{\!\mid} & 275\phantom{\!\mid} & 426\phantom{\!\mid} & 503\phantom{\!\mid} & 509\phantom{\!\mid} & 512\phantom{\!\mid} & 612\phantom{\!\mid} & 653\phantom{\!\mid} & 677\phantom{\!\mid} & 703\phantom{\!\mid} & 765\phantom{\!\mid} & 897\phantom{\!\mid} & 908 \\
\hline
\end{array}$$

- **S7.** [End of run?] Set $j \leftarrow j - 1$, $r \leftarrow r - 1$. If $r > 0$, go back to step S6; otherwise go to S12.
- **S8.** [Transmit $R_j$.] Set $k \leftarrow k + d$, $R_k \leftarrow R_j$.
- **S9.** [End of run?] Set $j \leftarrow j - 1$, $r \leftarrow r - 1$. If $r > 0$, go back to step S3.
- **S10.** [Transmit $R_i$.] Set $k \leftarrow k + d$. Then if $k = l$, go to step S13; otherwise set $R_k \leftarrow R_i$.
- **S11.** [End of run?] Set $i \leftarrow i + 1$, $q \leftarrow q - 1$. If $q > 0$, go back to step S10.
- **S12.** [Switch sides.] Set $q \leftarrow p$, $r \leftarrow p$, $d \leftarrow -d$, and interchange $k \leftrightarrow l$. If $j - i < p$, return to step S10; otherwise return to S3.
- **S13.** [Switch areas.] Set $p \leftarrow p + p$. If $p < N$, set $s \leftarrow 1 - s$ and return to S2. Otherwise sorting is complete; if $s = 0$, set
$$(R_1, \ldots, R_N) \leftarrow (R_{N+1}, \ldots, R_{2N}).$$
(The latter copying operation will be done if and only if $\lceil \lg N \rceil$ is odd, regardless of the distribution of the input. Therefore it is possible to predict the location of the sorted output in advance, and copying will usually be unnecessary.) $\blacksquare$

An example of this algorithm appears in Table 2. It is somewhat amazing that the method works properly when $N$ is not a power of 2; the runs being merged are not all of length $2^k$, yet no provision has apparently been made for the exceptions! (See exercise 8.) The former tests for stepdowns have been replaced by decrementing $q$ or $r$ and testing the result for zero; this reduces the asymptotic MIX running time to $11N \lg N$ units, slightly faster than we were able to achieve with Algorithm N.

In practice it would be worthwhile to combine Algorithm S with straight insertion; we can sort groups of, say, 16 items using straight insertion, in place of the first four passes of Algorithm S, thereby avoiding the comparatively wasteful bookkeeping operations involved in short merges. As we saw with quicksort, such a combination of methods does not affect the asymptotic running time, but it gives us a reasonable improvement nevertheless.

Let us now study Algorithms N and S from the standpoint of data structures. Why did we need $2N$ record locations instead of $N$? The reason is comparatively simple: We were dealing with four lists of varying size (two source lists and two destination lists on each pass); and we were using the standard “growing

<!-- [Vol. 3 | Book Page 164 | PDF Page 175] -->

together” idea discussed in Section 2.2.2, for each pair of sequentially allocated lists. But half of the memory space was always unused, and a little reflection shows that we could really make use of a *linked* allocation for the four lists. If we add one link field to each of the $N$ records, we can do everything required by the merging algorithms using simple link manipulations, without moving the records at all! Adding $N$ link fields is generally better than adding the space needed for $N$ more records, and the reduced record movement may also save us time, unless our computer memory is especially good at sequential reading and writing. Therefore we ought to consider also a merging algorithm like the following one:

**Algorithm L** (*List merge sort*). Records $R_1, \ldots, R_N$ are assumed to contain keys $K_1, \ldots, K_N$, together with link fields $L_1, \ldots, L_N$ capable of holding the numbers $-(N + 1)$ through $(N + 1)$. There are two auxiliary link fields $L_0$ and $L_{N+1}$ in artificial records $R_0$ and $R_{N+1}$ at the beginning and end of the file. This algorithm is a “list sort” that sets the link fields so that the records are linked together in ascending order. After sorting is complete, $L_0$ will be the index of the record with the smallest key; and $L_k$, for $1 \le k \le N$, will be the index of the record that follows $R_k$, or $L_k = 0$ if $R_k$ is the record with the largest key. (See Eq. 5.2.1–(13).)

During the course of this algorithm, $R_0$ and $R_{N+1}$ serve as list heads for two linear lists whose sublists are being merged. A negative link denotes the end of a sublist known to be ordered; a zero link denotes the end of the entire list. We assume that $N \ge 2$.

The notation “$|L_s| \leftarrow p$” means “Set $L_s$ to $p$ or $-p$, retaining the previous sign of $L_s$.” This operation is well-suited to MIX, but unfortunately not to most computers; it is possible to modify the algorithm in straightforward ways to obtain an equally efficient method for most other machines.

- **L1.** [Prepare two lists.] Set $L_0 \leftarrow 1$, $L_{N+1} \leftarrow 2$, $L_i \leftarrow -(i + 2)$ for $1 \le i \le N - 2$, and $L_{N-1} \leftarrow L_N \leftarrow 0$. (We have created two lists containing $R_1, R_3, R_5, \ldots$ and $R_2, R_4, R_6, \ldots,$ respectively; the negative links indicate that each ordered sublist consists of one element only. For another way to do this step, taking advantage of ordering that may be present in the initial data, see exercise 12.)
- **L2.** [Begin new pass.] Set $s \leftarrow 0$, $t \leftarrow N + 1$, $p \leftarrow L_s$, $q \leftarrow L_t$. If $q = 0$, the algorithm terminates. (During each pass, $p$ and $q$ traverse the lists being merged; $s$ usually points to the most recently processed record of the current sublist, while $t$ points to the end of the previously output sublist.)
- **L3.** [Compare $K_p : K_q$.] If $K_p > K_q$, go to L6.
- **L4.** [Advance $p$.] Set $|L_s| \leftarrow p$, $s \leftarrow p$, $p \leftarrow L_p$. If $p > 0$, return to L3.
- **L5.** [Complete the sublist.] Set $L_s \leftarrow q$, $s \leftarrow t$. Then set $t \leftarrow q$ and $q \leftarrow L_q$, one or more times, until $q \le 0$. Finally go to L8.
- **L6.** [Advance $q$.] (Steps L6 and L7 are dual to L4 and L5.) Set $|L_s| \leftarrow q$, $s \leftarrow q$, $q \leftarrow L_q$. If $q > 0$, return to L3.


<!-- [Vol. 3 | Book Page 165 | PDF Page 176] -->

**Table 3**
LIST MERGE SORTING

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
\hline
K_j & - & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 & - \\
L_j & 1 & -3 & -4 & -5 & -6 & -7 & -8 & -9 & -10 & -11 & -12 & -13 & -14 & -15 & -16 & 0 & 0 & 2 \\
L_j & 2 & -6 & 1 & -8 & 3 & -10 & 5 & -11 & 7 & -13 & 9 & 12 & -16 & 14 & 0 & 0 & 15 & 4 \\
L_j & 4 & 3 & 1 & -11 & 2 & -13 & 8 & 5 & 7 & 0 & 12 & 10 & 9 & 14 & 16 & 0 & 15 & 6 \\
L_j & 4 & 3 & 6 & 7 & 2 & 0 & 8 & 5 & 1 & 14 & 12 & 10 & 13 & 9 & 16 & 0 & 15 & 11 \\
L_j & 4 & 12 & 11 & 13 & 2 & 0 & 8 & 5 & 10 & 14 & 1 & 6 & 3 & 9 & 16 & 7 & 15 & 0 \\
\hline
\end{array}$$

- **L7.** [Complete the sublist.] Set $L_s \leftarrow p$, $s \leftarrow t$. Then set $t \leftarrow p$ and $p \leftarrow L_p$, one or more times, until $p \le 0$.
- **L8.** [End of pass?] (At this point, $p \le 0$ and $q \le 0$, since both pointers have moved to the end of their respective sublists.) Set $p \leftarrow -p$, $q \leftarrow -q$. If $q = 0$, set $|L_s| \leftarrow p$, $|L_t| \leftarrow 0$ and return to L2. Otherwise return to L3. $\blacksquare$

An example of this algorithm in action appears in Table 3, where we can see the link settings each time step L2 is encountered. It is possible to rearrange the records $R_1, \ldots, R_N$ at the end of this algorithm so that their keys are in order, using the method of exercise 5.2–12. There is an interesting similarity between list merging and the addition of sparse polynomials (see Algorithm 2.2.4A).

Let us now construct a MIX program for Algorithm L, to see whether the list manipulation is advantageous from the standpoint of speed as well as space:

**Program L** (*List merge sort*). For convenience, we assume that records are one word long, with $L_j$ in the $(0:2)$ field and $K_j$ in the $(3:5)$ field of location $\text{INPUT} + j$; $\text{rI1} \equiv p$, $\text{rI2} \equiv q$, $\text{rI3} \equiv s$, $\text{rI4} \equiv t$, $\text{rA} \equiv K_q$; $N \ge 2$.

```mixal
01 L     EQU  0:2                   Definition of field names
02 ABSL  EQU  1:2
03 KEY   EQU  3:5
04 START ENT1 N-2           1       L1. Prepare two lists.
05       ENNA 2,1           N - 2
06       STA  INPUT,1(L)    N - 2   L_i <- -(i + 2).
07       DEC1 1             N - 2
08       J1P  *-3           N - 2   N - 2 >= i > 0.
09       ENTA 1             1
10       STA  INPUT(L)      1       L_0 <- 1.
11       ENTA 2             1
12       STA  INPUT+N+1(L)  1       L_{N+1} <- 2.
13       STZ  INPUT+N-1(L)  1       L_{N-1} <- 0.
14       STZ  INPUT+N(L)    1       L_N <- 0.
15       JMP  L2            1       To L2.
16 L3Q   LDA  INPUT,2       C''+B'  L3. Compare K_p : K_q.
17 L3P   CMPA INPUT,1(KEY)  C
18       JL   L6            C       To L6 if K_q < K_p.
19 L4    ST1  INPUT,3(ABSL) C'      L4. Advance p. |L_s| <- p.
20       ENT3 0,1           C'      s <- p.
21       LD1  INPUT,1(L)    C'      p <- L_p.
22       J1P  L3P           C'      To L3 if p > 0.
```

<!-- [Vol. 3 | Book Page 166 | PDF Page 177] -->

```mixal
23 L5    ST2  INPUT,3(L)    B'      L5. Complete the sublist. L_s <- q.
24       ENT3 0,4           B'      s <- t.
25       ENT4 0,2           D'      t <- q.
26       LD2  INPUT,2(L)    D'      q <- L_q.
27       J2P  *-2           D'      Repeat if q > 0.
28       JMP  L8            B'      To L8.
29 L6    ST2  INPUT,3(ABSL) C''     L6. Advance q. |L_s| <- q.
30       ENT3 0,2           C''     s <- q.
31       LD2  INPUT,2(L)    C''     q <- L_q.
32       J2P  L3Q           C''     To L3 if q > 0.
33 L7    ST1  INPUT,3(L)    B''     L7. Complete the sublist. L_s <- p.
34       ENT3 0,4           B''     s <- t.
35       ENT4 0,1           D''     t <- p.
36       LD1  INPUT,1(L)    D''     p <- L_p.
37       J1P  *-2           D''     Repeat if p > 0.
38 L8    ENN1 0,1           B       L8. End of pass? p <- -p.
39       ENN2 0,2           B       q <- -q.
40       J2NZ L3Q           B       To L3 if q != 0.
41       ST1  INPUT,3(ABSL) A       |L_s| <- p.
42       STZ  INPUT,4(ABSL) A       |L_t| <- 0.
43 L2    ENT3 0             A + 1   L2. Begin new pass. s <- 0.
44       ENT4 N+1           A + 1   t <- N + 1.
45       LD1  INPUT(L)      A + 1   p <- L_s.
46       LD2  INPUT+N+1(L)  A + 1   q <- L_t.
47       J2NZ L3Q           A + 1   To L3 if q != 0.  ◼
```

The running time of this program can be deduced using techniques we have seen many times before (see exercises 13 and 14); it comes to approximately $(10N\lg N + 4.92N)u$ on the average, with a small standard deviation of order $\sqrt{N}$. Exercise 15 shows that the running time can be reduced to about $9N\lg N$ at the expense of a somewhat longer program.

Thus we have a clear victory for linked-memory techniques over sequential allocation, when internal merging is being done: Less memory space is required, and the program runs about 10 to 20 percent faster. Similar algorithms have been published by L. J. Woodrum [*IBM Systems J.* **8** (1969), 189–203] and A. D. Woodall [*Comp. J.* **13** (1970), 110–111.]

## EXERCISES

**1.** $[21]$ Generalize Algorithm M to a *k-way merge* of the input files $x_{i1} \le \cdots \le x_{i m_i}$ for $i = 1, 2, \ldots, k$.

**2.** $[M24]$ Assuming that each of the $\binom{m+n}{m}$ possible arrangement of $m$ $x$’s among $n$ $y$’s is equally likely, find the mean and standard deviation of the number of times step M2 is performed during Algorithm M. What are the maximum and minimum values of this quantity?

**3.** ► $[20]$ (*Updating.*) Given records $R_1, \ldots, R_M$ and $R'_1, \ldots, R'_N$ whose keys are distinct and in order, so that $K_1 < \cdots < K_M$ and $K'_1 < \cdots < K'_N$, show how to modify Algorithm M to obtain a merged file in which records $R_i$ of the first file have been *discarded* if their key appears also in the second file.

<!-- [Vol. 3 | Book Page 167 | PDF Page 178] -->

**4.** $[21]$ The text observes that merge sorting may be regarded as a generalization of insertion sorting. Show that merge sorting is also strongly related to tree selection sorting as depicted in Fig. 23.

**5.** ► $[21]$ Prove that $i$ can never be equal to $j$ in steps N6 or N10. (Therefore it is unnecessary to test for a possible jump to N13 in those steps.)

**6.** $[22]$ Find a permutation $K_1 K_2 \ldots K_{16}$ of $\{1, 2, \ldots, 16\}$ such that
$$K_2 > K_3, \quad K_4 > K_5, \quad K_6 > K_7, \quad K_8 > K_9, \quad K_{10} < K_{11}, \quad K_{12} < K_{13}, \quad K_{14} < K_{15},$$
yet Algorithm N will sort the file in only two passes. (Since there are eight or more runs, we would expect to have at least four runs after the first pass, two runs after the second pass, and sorting would ordinarily not be complete until after at least three passes. How can we get by with only two passes?)

**7.** $[16]$ Give a formula for the exact number of passes required by Algorithm S, as a function of $N$.

**8.** $[22]$ During Algorithm S, the variables $q$ and $r$ are supposed to represent the lengths of the unmerged elements in the runs currently being processed; $q$ and $r$ both start out equal to $p$, while the runs are not always this long. How can this possibly work?

**9.** $[24]$ Write a MIX program for Algorithm S. Specify the instruction frequencies in terms of quantities analogous to $A, B', B'', C', \ldots$ in Program L.

**10.** $[25]$ (D. A. Bell.) Show that sequentially allocated straight two-way merging can be done with at most $\frac{3}{2}N$ memory locations, instead of $2N$ as in Algorithm S.

**11.** $[21]$ Is Algorithm L a stable sorting method?

**12.** ► $[22]$ Revise step L1 of Algorithm L so that the two-way merge is “natural,” taking advantage of ascending runs that are initially present. (In particular, if the input is already sorted, step L2 should terminate the algorithm immediately after your step L1 has acted.)

**13.** ► $[M34]$ Give an analysis of the average running time of Program L, in the style of other analyses in this chapter: Interpret the quantities $A, B, B', \ldots,$ and explain how to compute their exact average values. How long does Program L take to sort the 16 numbers in Table 3?

**14.** $[M24]$ Let the binary representation of $N$ be $2^{e_1} + 2^{e_2} + \cdots + 2^{e_t}$, where $e_1 > e_2 > \cdots > e_t \ge 0$, $t \ge 1$. Prove that the maximum number of key comparisons performed by Algorithm L is $1 - 2^{e_t} + \sum_{k=1}^t (e_k + k - 1)2^{e_k}$.

**15.** $[20]$ Hand simulation of Algorithm L reveals that it occasionally does redundant operations; the assignments $|L_s| \leftarrow p$, $|L_s| \leftarrow q$ in steps L4 and L6 are unnecessary about half of the time, since we have $L_s = p$ (or $q$) each time step L4 (or L6) returns to L3. How can Program L be improved so that this redundancy disappears?

**16.** $[28]$ Design a list merging algorithm like Algorithm L but based on three-way merging.

**17.** $[20]$ (J. McCarthy.) Let the binary representation of $N$ be as in exercise 14, and assume that we are given $N$ records arranged in $t$ ordered subfiles of respective sizes $2^{e_1}, 2^{e_2}, \ldots, 2^{e_t}$. Show how to maintain this state of affairs when a new $(N + 1)$st record is added and $N \leftarrow N + 1$. (The resulting algorithm may be called an *online merge sort*.)

<!-- [Vol. 3 | Book Page 168 | PDF Page 179] -->

![Fig. 31. A railway network with five “stacks.”](../../assets/vol3/fig_05_31_railway_network_five_stacks.png)

**18.** $[40]$ (M. A. Kronrod.) Given a file on $N$ records containing only two runs,
$$K_1 \le \cdots \le K_M \qquad \text{and} \qquad K_{M+1} \le \cdots \le K_N,$$
is it possible to sort the file with $O(N)$ operations in a random-access memory, *using only a small fixed amount of additional memory space* regardless of the sizes of $M$ and $N$? (All of the merging algorithms described in this section make use of extra memory space proportional to $N$.)

**19.** $[26]$ Consider a railway switching network with $n$ “stacks,” as shown in Fig. 31 when $n = 5$; we considered one-stack networks in exercises 2.2.1–2 through 2.2.1–5. If $N$ railroad cars enter at the right, we observed that only comparatively few of the $N!$ permutations of those cars could appear at the left, in the one-stack case.

In the $n$-stack network, assume that $2^n$ cars enter at the right. Prove that each of the $2^n!$ possible permutations of these cars *is* achievable at the left, by a suitable sequence of operations. (Each stack is actually much bigger than indicated in the illustration — big enough to accommodate all the cars, if necessary.)

**20.** $[47]$ In the notation of exercise 2.2.1–4, at most $a_N^n$ permutations of $N$ elements can be produced with an $n$-stack railway network; hence the number of stacks needed to obtain all $N!$ permutations is at least $\log N! / \log a_N \approx \log_4 N$. Exercise 19 shows that at most $\lceil \lg N \rceil$ stacks are needed. What is the true rate of growth of the necessary number of stacks, as $N \to \infty$?

**21.** $[23]$ (A. J. Smith.) Explain how to extend Algorithm L so that, in addition to sorting, it computes the number of *inversions* present in the input permutation.

**22.** $[28]$ (J. K. R. Barnett.) Develop a way to speed up merge sorting on multiword keys. (Exercise 5.2.2–30 considers the analogous problem for quicksort.)

**23.** $[M30]$ Exercises 13 and 14 analyze a “bottom-up” or iterative version of merge sort, where the cost $c(N)$ of sorting $N$ items satisfies the recurrence
$$c(N) = c(2^k) + c(N - 2^k) + f(2^k, N - 2^k) \qquad \text{for } 2^k < N \le 2^{k+1}$$
and $f(m, n)$ is the cost of merging $m$ things with $n$. Study the “top-down” or divide-and-conquer recurrence
$$c(N) = c(\lceil N/2 \rceil) + c(\lfloor N/2 \rfloor) + f(\lceil N/2 \rceil, \lfloor N/2 \rfloor) \qquad \text{for } N > 1,$$
which arises when merge sort is programmed recursively.
