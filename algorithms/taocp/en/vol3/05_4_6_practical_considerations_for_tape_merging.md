<!-- [Vol. 3 | Book Page 317 | PDF Page 328] -->

## \*5.4.6. Practical Considerations for Tape Merging

Now comes the nitty-gritty: We have discussed the various families of merge patterns, so it is time to see how they actually apply to real configurations of computers and magnetic tapes, and to compare them in a meaningful way. Our study of internal sorting showed that we can't adequately judge the efficiency of a sorting method merely by counting the number of comparisons it performs; similarly we can't properly evaluate an external sorting method by simply knowing the number of passes it makes over the data.

<!-- [Vol. 3 | Book Page 318 | PDF Page 329] -->

In this section we shall discuss the characteristics of typical tape units, and the way they affect initial distribution and merging. In particular we shall study some schemes for buffer allocation, and the corresponding effects on running time. We also shall consider briefly the construction of *sort generator* programs.

**How tape works.** Different manufacturers have provided tape units with widely varying characteristics. For convenience, we shall define a hypothetical `MIXT` tape unit, which is reasonably typical of the equipment that was being manufactured at the time this book was first written. `MIXT` reads and writes 800 characters per inch of tape, at a rate of 75 inches per second. This means that one character is read or written every $\frac{1}{60}\text{ ms}$, or $16\frac{2}{3}$ microseconds, when the tape is active. Actual tape units that were available in 1970 had densities ranging from 200 to 1600 characters per inch, and tape speeds ranging from $37\frac{1}{2}$ to 150 inches per second, so their effective speed varied from $1/8$ to $4$ times as fast as `MIXT`.

Of course, we observed near the beginning of Section 5.4 that magnetic tapes in general are now pretty much obsolete. But many lessons were learned during the decades when tape sorting was of major importance, and those lessons are still valuable. Thus our main concern here is not to obtain particular answers; it is to learn how to combine theory and practice in a reasonable way. Methodology is much more important than phenomenology, because the principles of problem solving remain useful despite technological changes. Readers will benefit most from this material by transplanting themselves temporarily into the mindset of the 1970s. *Let us therefore pretend that we still live in that bygone era.*

One of the important considerations to keep in mind, as we adopt the perspective of the early days, is the fact that individual tapes have a strictly limited capacity. Each reel contains 2400 feet of tape or less; hence there is room for at most 23,000,000 or so characters per reel of `MIXT` tape, and it takes about $23000000 / 3600000 \approx 6.4$ minutes to read them all. If larger files must be sorted, it is generally best to sort one reelful at a time, and then to merge the individually sorted reels, in order to avoid excessive tape handling. This means that the number of initial runs, $S$, actually present in the merge patterns we have been studying is never extremely large. We will never find $S > 5000$, even with a very small internal memory that produces initial runs only 5000 characters long. Consequently the formulas that give asymptotic efficiency of the algorithms as $S \to \infty$ are primarily of academic interest.

Data appears on tape in *blocks* (Fig. 79), and each read/write instruction transmits a single block. Tape blocks are often called "records," but we shall avoid that terminology because it conflicts with the fact that we are sorting a file of "records" in another sense. Such a distinction was unnecessary on many of the early sorting programs written during the 1950s, since one record was written per block; but we shall see that it is usually advantageous to have quite a few records in every block on the tape.

An *interblock gap*, 480 character positions long, appears between adjacent blocks, in order to allow the tape to stop and to start between individual read or write commands. The effect of interblock gaps is to decrease the number of

<!-- [Vol. 3 | Book Page 319 | PDF Page 330] -->

![Fig. 79. Magnetic tape with variable-size blocks.](../../assets/vol3/fig_5_4_6_79.png)

**Fig. 79.** Magnetic tape with variable-size blocks.

characters per reel of tape, depending on the number of characters per block (see Fig. 80); and the average number of characters transmitted per second decreases in the same way, since tape moves at a fairly constant speed.

![Fig. 80. The number of characters per reel of MIXT tape, as a function of the block size.](../../assets/vol3/fig_5_4_6_80.png)

**Fig. 80.** The number of characters per reel of `MIXT` tape, as a function of the block size.

Many old-fashioned computers had fixed block sizes that were rather small; their design was reflected in the `MIX` computer as defined in Chapter 1, which always reads and writes 100-word blocks. But `MIX`'s convention corresponds to about 500 characters per block, and 480 characters per gap, hence almost half the tape is wasted! Most machines of the 1970s therefore allowed the block size to be variable; we shall discuss the choice of appropriate block sizes below.

At the end of a read or write operation, the tape unit "coasts" at full speed over the first 66 characters (or so) of the gap. If the next operation for the same tape is initiated during this time, the tape motion continues without interruption. But if the next operation doesn't come soon enough, the tape will stop and it will also require some time to accelerate to full speed on the next operation. The combined stop/start time delay is $5\text{ ms}$, $2$ for the stop and $3$ for the start (see Fig. 81). Thus if we just miss the chance to have continuous full-speed reading, the effect on running time is essentially the same as if there were 780 characters instead of 480 in the interblock gap.

Now let us consider the operation of *rewinding*. Unfortunately, the exact time needed to rewind over a given number $n$ of characters is not easy to characterize. On some machines there is a high-speed rewind that applies only when $n$ is greater than 5 million or so; for smaller values of $n$, rewinding goes at

<!-- [Vol. 3 | Book Page 320 | PDF Page 331] -->

![Fig. 81. How to compute the stop/start delay time. (This gets added to the time used for reading or writing the blocks and the gaps.)](../../assets/vol3/fig_5_4_6_81.png)

**Fig. 81.** How to compute the stop/start delay time. (This gets added to the time used for reading or writing the blocks and the gaps.)

normal read/write speed. On other machines a special motor is used to control all of the rewind operations; it gradually accelerates the tape reel to a certain number of revolutions per minute, then puts on the brakes when it is time to stop, and the actual tape speed varies with the fullness of the reel. For simplicity, we shall assume that `MIXT` requires $\max(30, n/150)\text{ ms}$ to rewind over $n$ character positions (including gaps), roughly two-fifths as long as it took to write them. This is a reasonably good approximation to the behavior of many actual tape units, where the ratio of read/write time to rewind time is generally between $2$ and $3$, but it does not adequately model the effect of combined low-speed and high-speed rewind that is present on many other machines. (See Fig. 82.)

Initial loading and/or rewinding will position a tape at "load point," and an extra $110\text{ ms}$ are necessary for any read or write operation initiated at load point. When the tape is not at load point, it may be read backwards; an extra $32\text{ ms}$ is added to the time of any backward operation following a forward operation or any forward operation following a backward one.

![Fig. 82. Approximate running time for two commonly used rewind techniques.](../../assets/vol3/fig_5_4_6_82.png)

**Fig. 82.** Approximate running time for two commonly used rewind techniques.

<!-- [Vol. 3 | Book Page 321 | PDF Page 332] -->

**Merging revisited.** Let us now look again at the process of $P$-way merging, with an emphasis on input and output activities, assuming that $P + 1$ tape units are being used for the input files and the output file. Our goal is to overlap the input/output operations as much as possible with each other and with the computations of the program, so that the overall merging time is minimized.

It is instructive to consider the following special case, in which serious restrictions are placed on the amount of simultaneity possible. Suppose that
- **a)** at most one tape may be written on at any one time;
- **b)** at most one tape may be read from at any one time;
- **c)** reading, writing, and computing may take place simultaneously only when the read and write operations have been initiated simultaneously.

It turns out that a system of $2P$ input buffers and $2$ output buffers is sufficient to keep the tape moving at essentially its maximum speed, even though these three restrictions are imposed, unless the computer is unusually slow. Note that condition (a) is not really a restriction, since there is only one output tape. Furthermore the amount of input is equal to the amount of output, so there is only one tape being read, on the average, at any given time; if condition (b) is not satisfied, there will necessarily be periods when no input at all is occurring. Thus we can minimize the merging time if we keep the output tape busy.

An important technique called *forecasting* leads to the desired effect. While we are doing a $P$-way merge, we generally have $P$ *current input buffers*, which are being used as the source of data; some of them are more full than others, depending on how much of their data has already been scanned. If all of them become empty at about the same time, we will need to do a lot of reading before we can proceed further, unless we have foreseen this eventuality in advance. Fortunately it is always possible to tell which buffer will empty first, by simply looking at the *last* record in each buffer. The buffer whose last record has the smallest key will always be the first one empty, regardless of the values of any other keys; so we always know which file should be the source of our next input command. The following algorithm spells out this principle in detail.

**Algorithm F** (*Forecasting with floating buffers*). This algorithm controls the buffering during a $P$-way merge of long input files, for $P \ge 2$. Assume that the input tapes and files are numbered $1, 2, \dots, P$. The algorithm uses $2P$ input buffers $\text{I}[1], \dots, \text{I}[2P]$; two output buffers $\text{O}[0]$ and $\text{O}[1]$; and the following auxiliary tables:

- $\text{A}[j]$, $1 \le j \le 2P$: $0$ if $\text{I}[j]$ is available for input, $1$ otherwise.
- $\text{B}[i]$, $1 \le i \le P$: Index of the buffer holding the last block read so far from file $i$.
- $\text{C}[i]$, $1 \le i \le P$: Index of the buffer currently being used for the input from file $i$.
- $\text{L}[i]$, $1 \le i \le P$: The last key read so far from file $i$.
- $\text{S}[j]$, $1 \le j \le 2P$: Index of the buffer to use when $\text{I}[j]$ becomes empty.

The algorithm described here does not terminate; an appropriate way to shut it off is discussed below.

<!-- [Vol. 3 | Book Page 322 | PDF Page 333] -->

![Fig. 83. Forecasting with floating buffers.](../../assets/vol3/fig_5_4_6_83.png)

**Fig. 83.** Forecasting with floating buffers.

- **F1.** [Initialize.] Read the first block from tape $i$ into buffer $\text{I}[i]$, set $\text{A}[i] \leftarrow 1$, $\text{A}[P + i] \leftarrow 0$, $\text{B}[i] \leftarrow i$, $\text{C}[i] \leftarrow i$, and set $\text{L}[i]$ to the key of the final record in buffer $\text{I}[i]$, for $1 \le i \le P$. Then find $m$ such that $\text{L}[m] = \min\{\text{L}[1], \dots, \text{L}[P]\}$; and set $t \leftarrow 0$, $k \leftarrow P + 1$. Begin to read from tape $m$ into buffer $\text{I}[k]$.
- **F2.** [Merge.] Merge records from buffers $\text{I}[\text{C}[1]], \dots, \text{I}[\text{C}[P]]$ to $\text{O}[t]$, until $\text{O}[t]$ is full. If during this process an input buffer, say $\text{I}[\text{C}[i]]$, becomes empty and $\text{O}[t]$ is not yet full, set $\text{A}[\text{C}[i]] \leftarrow 0$, $\text{C}[i] \leftarrow \text{S}[\text{C}[i]]$, and continue to merge.
- **F3.** [I/O complete.] Wait until the previous read (or read/write) operation is complete. Then set $\text{A}[k] \leftarrow 1$, $\text{S}[\text{B}[m]] \leftarrow k$, $\text{B}[m] \leftarrow k$, and set $\text{L}[m]$ to the key of the final record in $\text{I}[k]$.
- **F4.** [Forecast.] Find $m$ such that $\text{L}[m] = \min\{\text{L}[1], \dots, \text{L}[P]\}$, and find $k$ such that $\text{A}[k] = 0$.
- **F5.** [Read/write.] Begin to read from tape $m$ into buffer $\text{I}[k]$, and to write from buffer $\text{O}[t]$ onto the output tape. Then set $t \leftarrow 1 - t$ and return to F2. $\blacksquare$

The example in Fig. 84 shows how forecasting works when $P = 2$, assuming that each block on tape contains only two records. The input buffer contents are illustrated each time we get to the beginning of step F2. Algorithm F essentially forms $P$ *queues of buffers*, with $\text{C}[i]$ pointing to the front and $\text{B}[i]$ to the rear of the $i$th queue, and with $\text{S}[j]$ pointing to the successor of buffer $\text{I}[j]$; these pointers are shown as arrows in Fig. 84. Line 1 illustrates the state of affairs after initialization: There is one buffer for each input file, and another block is being read from File 1 (since $03 < 05$). Line 2 shows the status of things after the first block has been merged: We are outputting a block containing $\begin{array}{|c|} \hline 01\ 02 \\ \hline \end{array}$, and inputting the next block from File 2 (since $05 < 09$). Note that in line 3, three of the four input buffers are essentially committed to File 2, since we are reading from that file and we already have a full buffer and a partly full buffer in its

<!-- [Vol. 3 | Book Page 323 | PDF Page 334] -->

![Fig. 84. Buffer queuing, according to Algorithm F.](../../assets/vol3/fig_5_4_6_84.png)

**Fig. 84.** Buffer queuing, according to Algorithm F.

queue. This floating-buffer arrangement is an important feature of Algorithm F, since we would be unable to proceed in line 4 if we had chosen File 1 instead of File 2 for the input on line 3.

In order to prove that Algorithm F is valid, we must show two things:
- **i)** There is always an input buffer available (that is, we can always find a $k$ in step F4).
- **ii)** If an input buffer is exhausted while merging, its successor is already present in memory (that is, $\text{S}[\text{C}[i]]$ is meaningful in step F2).

Suppose (i) is false, so that all buffers are unavailable at some point when we reach step F4. Each time we get to that step, the total amount of unprocessed data among all the buffers is exactly $P$ bufferloads, just enough data to fill $P$ buffers if it were redistributed, since we are inputting and outputting data at the same rate. Some of the buffers are only partially full; but at most one buffer for each file is partially full, so at most $P$ buffers are in that condition. By hypothesis all $2P$ of the buffers are unavailable; therefore at least $P$ of them must be completely full. This can happen only if $P$ are full and $P$ are empty, otherwise we would have too much data. But at most one buffer can be unavailable and empty at any one time; hence (i) cannot be false.

Suppose (ii) is false, so that we have no unprocessed records in memory, for some file, but the current output buffer is not yet full. By the principle of forecasting, we must have no more than one block of data for each of the other files, since we do not read in a block for a file unless that block will be needed before the buffers on any other file are exhausted. Therefore the total number of unprocessed records amounts to at most $P - 1$ blocks; adding the unfilled output buffer leads to less than $P$ bufferloads of data in memory, a contradiction.

<!-- [Vol. 3 | Book Page 324 | PDF Page 335] -->

This argument establishes the validity of Algorithm F; and it also indicates the possibility of pathological circumstances under which the algorithm just barely avoids disaster. An important subtlety that we have not mentioned, regarding the possibility of equal keys, is discussed in exercise 5. See also exercise 4, which considers the case $P = 1$.

One way to terminate Algorithm F gracefully is to set $\text{L}[m]$ to $\infty$ in step F3 if the block just read is the last of a run. (It is customary to indicate the end of a run in some special way.) After all of the data on all of the files has been read, we will eventually find all of the $L$'s equal to $\infty$ in step F4; then it is usually possible to begin reading the first blocks of the next run on each file, beginning initialization of the next merge phase as the final $P + 1$ blocks are output.

Thus we can keep the output tape going at essentially full speed, without reading more than one tape at a time. An exception to this rule occurs in step F1, where it would be beneficial to read several tapes at once in order to get things going in the beginning; but step F1 can usually be arranged to overlap with the preceding part of the computation.

The idea of looking at the last record in each block, to predict which buffer will empty first, was discovered in 1953 by F. E. Holberton. The technique was first published by E. H. Friend [*JACM* **3** (1956), 144–145, 165]. His rather complicated algorithm used $3P$ input buffers, with three dedicated to each input file; Algorithm F improves the situation by making use of floating buffers, allowing any single file to claim as many as $P + 1$ input buffers at once, yet never needing more than $2P$ in all. A discussion of merging with fewer than $2P$ input buffers appears at the end of this section. Some interesting improvements to Algorithm F are discussed in Section 5.4.9.

**Comparative behavior of merge patterns.** Let us now use what we know about tapes and merging to compare the effectiveness of the various merge patterns that we have studied in Sections 5.4.2 through 5.4.5. It is very instructive to work out the details when each method is applied to the same task. Consider therefore the problem of sorting a file whose records each contain 100 characters, when there are 100,000 character positions of memory available for data storage — not counting the space needed for the program and its auxiliary variables, or the space occupied by links in a selection tree. (Remember that we are pretending to live in the days when memories were small.) The input appears in random order on tape, in blocks of 5000 characters each, and the output is to appear in the same format. There are five scratch tapes to work with, in addition to the unit containing the input tape.

The total number of records to be sorted is 100,000, but this information is not known in advance to the sorting algorithm.

The foldout illustration in Chart A summarizes the actions that transpire when ten different merging schemes are applied to this data. The best way to look at this important illustration is to imagine that you are actually watching the sort take place: Scan each line slowly from left to right, pretending that you can actually see six tapes reading, writing, rewinding, and/or reading backwards, as

<!-- [Vol. 3 | Book Page 325 | PDF Page 336] -->

indicated on the diagram. During a $P$-way merge the input tapes will be moving only $1/P$ times as often as the output tape. When the original input tape has been completely read (and rewound "with lock"), Chart A assumes that a skilled computer operator dismounts it and replaces it with a scratch tape, in just 30 seconds. In examples 2, 3, and 4 this is "critical path time" when the computer is idly waiting for the operator to finish; but in the remaining examples, the dismount-reload operation is overlapped by other processing.

**Example 1. Read-forward balanced merge.** Let's review the specifications of the problem: The records are 100 characters long, there is enough internal memory to hold 1000 records at a time, and each block on the input tape contains 5000 characters (50 records). There are 100,000 records ($= 10{,}000{,}000$ characters $= 2000$ blocks) in all.

We are free to choose the block size for intermediate files. A six-tape balanced merge uses three-way merging, so the technique of Algorithm F calls for 8 buffers; we may therefore use blocks containing $1000/8 = 125$ records ($= 12500$ characters) each.

The initial distribution pass can make use of replacement selection (Algorithm 5.4.1R), and in order to keep the tapes running smoothly we may use two input buffers of 50 records each, plus two output buffers of 125 records each. This leaves room for 650 records in the replacement selection tree. Most of the initial runs will therefore be about 1300 records long (10 or 11 blocks); it turns out that 78 initial runs are produced in Chart A, the last one being rather short.

The first merge pass indicated shows nine runs merged to tape 4, instead of alternating between tapes 4, 5, and 6. This makes it possible to do useful work while the computer operator is loading a scratch tape onto unit 6; since the total number $S$ of runs is known once the initial distribution has been completed, the algorithm knows that $\lceil S / 9 \rceil$ runs should be merged to tape 4, then $\lceil (S - 3) / 9 \rceil$ to tape 5, then $\lceil (S - 6) / 9 \rceil$ to tape 6.

The entire sorting procedure for this example can be summarized in the following way, using the notation introduced in Section 5.4.2:

$$\begin{array}{cccccc}
1^{26} & 1^{26} & 1^{26} & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & 3^9 & 3^9 & 3^8 \\
9^3 & 9^3 & 9^2 6^1 & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & 27^1 & 27^1 & 24^1 \\
78^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Example 2. Read-forward polyphase merge.** The second example in Chart A carries out the polyphase merge, according to Algorithm 5.4.2D. In this case we do five-way merging, so the memory is split into 12 buffers of 83 records each. During the initial replacement selection we have two 50-record input buffers and two 83-record output buffers, leaving 734 records in the tree; so the initial runs this time are about 1468 records long (17 or 18 blocks). The situation illustrated shows that $S = 70$ initial runs were obtained, the last two

<!-- [Vol. 3 | Book Page 326 | PDF Page 337] -->

actually being only four blocks and one block long, respectively. The merge pattern can be summarized thus:

$$\begin{array}{cccccc}
0^{13} 1^{18} & 0^{13} 1^{17} & 0^{13} 1^{15} & 0^{12} 1^{12} & 0^8 1^8 & \text{---} \\
1^{15} & 1^{14} & 1^{12} & 1^8 & \text{---} & 0^8 1^4 2^1 5^3 \\
1^7 & 1^6 & 1^4 & \text{---} & 4^8 & 1^4 2^1 5^3 \\
1^3 & 1^2 & \text{---} & 8^4 & 4^4 & 2^1 5^3 \\
1^1 & \text{---} & 16^1 19^1 & 8^2 & 4^2 & 5^2 \\
\text{---} & 34^1 & 19^1 & 8^1 & 4^1 & 5^1 \\
70^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

Curiously, polyphase actually took about 25 seconds *longer* than the far less sophisticated balanced merge! There are two main reasons for this:

1) Balanced merge was particularly lucky in this case, since $S = 78$ is just less than a perfect power of $3$. If 82 initial runs had been produced, the balanced merge would have needed an extra pass.

2) Polyphase merge wasted 30 seconds while the input tape was being changed, and a total of more than 5 minutes went by while it was waiting for rewind operations to be completed. By contrast the balanced merge needed comparatively little rewind time. In the second phase of the polyphase merge, 13 seconds were saved because the 8 dummy runs on tape 6 could be assumed present even while that tape was rewinding; but no other rewind overlap occurred. Therefore polyphase lost out even though it required significantly less read/write time.

**Example 3. Read-forward cascade merge.** This case is analogous to the preceding, but using Algorithm 5.4.3C. The merging may be summarized thus:

$$\begin{array}{cccccc}
1^{14} & 1^{15} & 1^{12} & 1^{14} & 1^{15} & \text{---} \\
1^5 & 1^9 & \text{---} & 1^{14} & 1^{15} & 1^3 2^3 3^6 \\
5^1 6^3 & 5^3 & 5^3 6^2 & \text{---} & 1^1 & 2^2 \\
\text{---} & 12^1 & 6^1 & 18^1 & 18^1 & 16^1 \\
70^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

(Remember to watch each of these examples in action, by scanning Chart A in the foldout illustration.)

**Example 4. Tape-splitting polyphase merge.** This procedure, described at the end of Section 5.4.2, allows most of the rewind time to be overlapped. It uses four-way merging, so we divide the memory into ten 100-record buffers; there are 700 records in the replacement selection tree, so it turns out that 72 initial runs are formed. The last run, again, is very short. A distribution scheme analogous to Algorithm 5.4.2D has been used, followed by a simple but somewhat ad hoc

<!-- [Vol. 3 | Book Page 327 | PDF Page 338] -->

method of placing dummy runs:

$$\begin{array}{cccccc}
1^{21} & 1^{19} & 1^{15} & 1^8 & \text{---} & 0^2 1^9 \\
0^2 1^{17} & 0^2 1^{15} & 0^2 1^{11} & 0^2 1^4 & \text{---} & 0^2 1^9 4^4 \\
1^{13} & 1^{11} & 1^7 & \text{---} & 0^2 4^4 & 0^2 1^9 4^4 \\
1^{10} & 1^8 & 1^4 & \text{---} & 0^2 4^4 3^2 4^1 & 1^8 4^4 \\
1^6 & 1^4 & \text{---} & 4^4 & 0^2 4^4 3^2 4^1 & 1^4 4^4 \\
1^5 & 1^3 & \text{---} & 4^4 3^1 & 0^1 4^4 3^2 4^1 & 1^3 4^4 \\
1^2 & \text{---} & 3^1 7^2 & 4^4 3^1 & 4^2 3^2 4^1 & 4^4 \\
1^1 & \text{---} & 3^1 7^2 13^1 & 4^3 3^1 & 4^1 3^2 4^1 & 4^3 \\
\text{---} & 13^1 & 3^1 7^2 13^1 & 4^2 3^1 & 3^2 4^1 & 4^2 \\
\text{---} & 13^1 14^1 & 7^2 13^1 & 4^1 3^1 & 3^1 4^1 & 4^1 \\
18^1 & 13^1 14^1 & 7^1 13^1 & 3^1 & 4^1 & \text{---} \\
18^1 & 14^1 & 13^1 & \text{---} & \text{---} & 27^1 \\
\text{---} & \text{---} & \text{---} & 72^1 & \text{---} & \text{---}
\end{array}$$

This turns out to give the best running time of all the examples in Chart A that do not read backwards. Since $S$ will never be very large, it would be possible to develop a more complicated algorithm that places dummy runs in an even better way; see Eq. 5.4.2–(26).

**Example 5. Cascade merge with rewind overlap.** This procedure runs almost as fast as the previous example, although the algorithm governing it is much simpler. We simply use the cascade sort method as in Algorithm 5.4.3C for the initial distribution, but with $T = 5$ instead of $T = 6$. Then each phase of each "cascade" staggers the tapes so that we ordinarily don't write on a tape until after it has had a chance to be rewound. The pattern, very briefly, is

$$\begin{array}{cccccc}
1^{21} & 1^{22} & 1^{19} & 1^{10} & \text{---} & \text{---} \\
1^4 & 1^7 & \text{---} & \text{---} & 1^2 2^2 3^5 & 4^{10} \\
7^2 & \text{---} & 8^3 & 7^2 8^2 & \text{---} & 4^1 \\
\text{---} & 26^1 & \text{---} & 8^1 & 22^1 & 16^1 \\
72^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Example 6. Read-backward balanced merge.** This is like example 1 but with all the rewinding eliminated:

$$\begin{array}{cccccc}
A_1^{26} & A_1^{26} & A_1^{26} & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & D_3^9 & D_3^9 & D_3^8 \\
A_9^3 & A_9^3 & A_9^2 A_6^1 & \text{---} & \text{---} & \text{---} \\
\text{---} & \text{---} & \text{---} & D_{24}^1 & D_{27}^1 & D_{27}^1 \\
A_{78}^1 & \text{---} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

<!-- [Vol. 3 | Book Page 328 | PDF Page 339] -->

Since there was comparatively little rewinding in example 1, this scheme is not a great deal better than the read-forward case. In fact, it turns out to be slightly slower than tape-splitting polyphase, in spite of the fortunate value $S = 78$.

**Example 7. Read-backward polyphase merge.** In this example only five of the six tapes are used, in order to eliminate the time for rewinding and changing the input tape. Thus, the merging is only four-way, and the buffer allocation is like that in examples 4 and 5. A distribution like Algorithm 5.4.2D is used, but with alternating directions of runs, and with tape 1 fixed as the final output tape. First an ascending run is written on tape 1; then descending runs on tapes 2, 3, 4; then ascending runs on 2, 3, 4; then descending on 1, 2, 3; etc. Each time we switch direction, replacement selection usually produces a shorter run, so it turns out that 77 initial runs are formed instead of the 72 in examples 4 and 5.

This procedure results in a distribution of $(22, 21, 19, 15)$ runs, and the next perfect distribution is $(29, 56, 52, 44)$. Exercise 5.4.4–5 shows how to generate strings of merge numbers that can be used to place dummy runs in optimum positions; such a procedure is feasible in practice because the finiteness of a tape reel ensures that $S$ is never too large. Therefore the example in Chart A has been constructed using such a method for dummy run placement (see exercise 7). This turns out to be the fastest of all the examples illustrated.

**Example 8. Read-backward cascade merge.** As in example 7, only five tapes are used here. This procedure follows Algorithm 5.4.3C, using rewind and forward read to avoid one-way merging (since rewinding is more than twice as fast as reading on `MIXT` units). Distribution is therefore the same as in example 6. The pattern may be summarized briefly as follows, using $\downarrow$ to denote rewinding:

$$\begin{array}{ccccc}
A_1^{21} & A_1^{22} & A_1^{19} & A_1^{10} & \text{---} \\
A_1^4\downarrow & A_1^7\downarrow & \text{---} & D_1^2 D_2^2 D_3^5 & D_4^{10} \\
A_8 A_7^2 & A_5^2 & A_9^4 & \text{---} & D_4^1\downarrow \\
\text{---} & D_{17} & A_9\downarrow & D_{25} & D_{21} \\
A_{72} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Example 9. Read-backward oscillating sort.** Oscillating sort with $T = 5$ (Algorithm 5.4.5B) can use buffer allocation as in examples 4, 5, 7, and 8, since it does four-way merging. However, replacement selection does not behave in the same way, since a run of length 700 (not 1400 or so) is output just before entering each merge phase, in order to clear the internal memory. Consequently 85 runs are produced in this example, instead of 72. Some of the key steps in the process are

$$\begin{array}{ccccc}
\text{---} & A_1 & A_1 A_1 & A_1 A_1 & A_1 A_1 \\
D_4 & \text{---} & A_1 & A_1 & A_1 \\
\multispan{5}{\dotfill}
\end{array}$$

<!-- [Vol. 3 | Book Page 329 | PDF Page 340] -->

$$\begin{array}{ccccc}
D_4 D_4 & D_4 D_4 & D_4 D_4 & D_4 & \text{---} \\
D_4 & D_4 & D_4 & \text{---} & A_{16} \\
\multispan{5}{\dotfill} \\
D_4 & A_{16} D_4 D_4 & A_{16} D_4 & A_{16} D_4 A_1 & A_{16} \\
D_4 & A_{16} D_4 D_4 & A_{16} D_4 D_1 & A_{16} D_4 & A_{16} \\
\text{---} & A_{16} D_4 & A_{16} D_4 & A_{16} & A_{16} A_{13} \\
\text{---} & A_{16} D_4 & A_{16} & A_{16} A_4 & A_{16} A_{13} \\
\text{---} & A_{16} & A_{16} A_4 & A_{16} A_4 & A_{16} A_{13} \\
D_{37} & \text{---} & A_{16}\downarrow & A_{16}\downarrow & A_{16}\downarrow \\
\text{---} & A_{85} & \text{---} & \text{---} & \text{---}
\end{array}$$

**Example 10. Read-forward oscillating sort.** In the final example, replacement selection is not used because all initial runs must be the same length. Therefore full core loads of 1000 records are sorted internally whenever an initial run is required; this makes $S = 100$. Some key steps in the process are

$$\begin{array}{ccccc}
A_1 & A_1 & A_1 & A_1 & A_1 \\
\text{---} & \text{---} & \text{---} & \text{---} & A_1 A_4 \\
\multispan{5}{\dotfill} \\
A_1 & A_1 & A_1 & A_1 & A_1 A_4 \\
\text{---} & \text{---} & \text{---} & A_1 A_4 & \not{A}_1 A_4 \\
\text{---} & \text{---} & \text{---} & A_1 A_4 & A_1 A_4 \\
\multispan{5}{\dotfill} \\
A_1 & A_1 A_4 & A_1 A_4 & A_1 A_4 & A_1 A_4 \\
A_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 \\
A_1 A_4 A_{16} & \text{---} & \text{---} & \text{---} & \text{---} \\
\multispan{5}{\dotfill} \\
\text{---} & A_1 A_4 & A_1 A_4 & A_1 A_4 & A_1 A_4 A_{16} A_{64} \\
A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 & \not{A}_1 A_4 A_{16} A_{64} \\
A_4 A_{16} & \text{---} & \text{---} & \text{---} & \not{A}_1 \not{A}_4 A_{16} A_{64} \\
\not{A}_4 A_{16} & A_4 & \text{---} & \text{---} & \not{A}_1 \not{A}_4 A_{16} A_{64} \\
\text{---} & \text{---} & \text{---} & A_{36} & \not{A}_1 \not{A}_4 \not{A}_{16} A_{64} \\
A_{100} & \text{---} & \text{---} & \text{---} & \text{---}
\end{array}$$

This routine turns out to be slowest of all, partly because it does not use replacement selection, but mostly because of its rather awkward ending (a two-way merge).

<!-- [Vol. 3 | Book Page 330 | PDF Page 341] -->

![Fig. 85. A somewhat misleading way to compare merge patterns.](../../assets/vol3/fig_5_4_6_85.png)

**Fig. 85.** A somewhat misleading way to compare merge patterns.

**Estimating the running time.** Let's see now how to figure out the approximate execution time of a sorting method using `MIXT` tapes. Could we have predicted the outcomes shown in Chart A without carrying out a detailed simulation?

One way that has traditionally been used to compare different merge patterns is to superimpose graphs such as we have seen in Figs. 70, 74, and 78. These graphs show the effective number of passes over the data, as a function of the number of initial runs, assuming that each initial run has approximately the same length. (See Fig. 85.) But this is *not* a very realistic comparison, because we have seen that different methods lead to different numbers of initial runs; furthermore there is a different overhead time caused by the relative frequency of interblock gaps, and the rewind time also has significant effects. All of these machine-dependent features make it impossible to prepare charts that provide a valid machine-independent comparison of the methods. On the other hand, Fig. 85 does show us that, except for balanced merge, the effective number of passes can be reasonably well approximated by smooth curves of the form $\alpha \ln S + \beta$. Therefore we can make a fairly good comparison of the methods in any particular situation, by studying formulas that approximate the running time. Our goal, of course, is to find formulas that are simple yet sufficiently realistic.

Let us now attempt to develop such formulas, in terms of the following parameters:
- $N =$ number of records to be sorted,
- $C =$ number of characters per record,
- $M =$ number of character positions available in the internal memory (assumed to be a multiple of $C$),

<!-- [Vol. 3 | Book Page 331 | PDF Page 342] -->

- $\tau =$ number of seconds to read or write one character,
- $\rho \tau =$ number of seconds to rewind over one character,
- $\sigma \tau =$ number of seconds for stop/start time delay,
- $\gamma =$ number of characters per interblock gap,
- $\delta =$ number of seconds for operator to dismount and replace input tape,
- $B_i =$ number of characters per block in the unsorted input,
- $B_o =$ number of characters per block in the sorted output.

For `MIXT` we have $\tau = 1/60000$, $\rho = 2/5$, $\sigma = 300$, $\gamma = 480$. The example application treated above has $N = 100000$, $C = 100$, $M = 100000$, $\delta = 30$, $B_i = B_o = 5000$. These parameters are usually the machine and data characteristics that affect sorting time most critically (although rewind time is often given by a more complicated expression than a simple ratio $\rho$). Given the parameters above and a merge pattern, we shall compute further quantities such as
- $P =$ maximum order of merge in the pattern,
- $P' =$ number of records in replacement selection tree,
- $S =$ number of initial runs,
- $\pi = \alpha \ln S + \beta =$ approximate average number of times each character is read and written, not counting the initial distribution or the final merge,
- $\pi' = \alpha' \ln S + \beta' =$ approximate average number of times rewinding over each character during intermediate merge phases,
- $B =$ number of characters per block in the intermediate merge phases,
- $\omega_i, \omega, \omega_o =$ "overhead ratio," the effective time required to read or write a character (due to gaps and stop/start) divided by the hardware time $\tau$.

The examples of Chart A have chosen block and buffer sizes according to the formula

$$B = \left\lfloor \frac{M}{C(2P + 2)} \right\rfloor C, \tag{1}$$

so that the blocks can be as large as possible consistent with the buffering scheme of Algorithm F. (In order to avoid trouble during the final pass, $P$ should be small enough that $(1)$ makes $B \ge B_o$.) The size of the tree during replacement selection is then

$$P' = (M - 2B_i - 2B) / C. \tag{2}$$

For random data the number of initial runs $S$ can be estimated as

$$S \approx \left\lceil \frac{N}{2P'} + \frac{7}{6} \right\rceil, \tag{3}$$

<!-- [Vol. 3 | Book Page 332 | PDF Page 343] -->

using the results of Section 5.4.1. Assuming that $B_i < B$ and that the input tape can be run at full speed during the distribution (see below), it takes about $N C \omega_i \tau$ seconds to distribute the initial runs, where

$$\omega_i = (B_i + \gamma) / B_i. \tag{4}$$

While merging, the buffering scheme allows simultaneous reading, writing, and computing, but the frequent switching between input tapes means that we must add the stop/start time penalty; therefore we set

$$\omega = (B + \gamma + \sigma) / B, \tag{5}$$

and the merge time is approximately

$$(\pi + \rho \pi') N C \omega \tau. \tag{6}$$

This formula penalizes rewind slightly, since $\omega$ includes stop/start time, but other considerations, such as rewind interlock and the penalty for reading from load point, usually compensate for this. The final merge pass, assuming that $B_o \le B$, is constrained by the overhead ratio

$$\omega_o = (B_o + \gamma) / B_o. \tag{7}$$

We may estimate the running time of the final merge and rewind as

$$n C (1 + \rho) \omega_o \tau;$$

in practice it might take somewhat longer due to the presence of unequal block lengths (input and output are not synchronized as in Algorithm F), but the running time will be pretty much the same for all merge patterns.

Before going into more specific formulas for individual patterns, let us try to justify two of the assumptions made above.

**a)** *Can replacement selection keep up with the input tape?* In the examples of Chart A it probably can, since it takes about ten iterations of the inner loop of Algorithm 5.4.1R to select the next record, and we have $C \omega_i \tau > 1667$ microseconds in which to do this. With careful programming of the replacement selection loop, this can be done on most machines (even in the 1970s). Notice that the situation is somewhat less critical while merging: The computation time per record is almost always less than the tape time per record during a $P$-way merge, since $P$ isn't very large.

**b)** *Should we really choose $B$ to be the maximum possible buffer size, as in $(1)$?* A large buffer size cuts down the overhead ratio $\omega$ in $(5)$; but it also increases the number of initial runs $S$, since $P'$ is decreased. It is not immediately clear which factor is more important. Considering the merging time as a function of $x = C P'$, we can express it in the approximate form

$$\left( \theta_1 \ln \left( \frac{N}{x} + \frac{7}{6} \right) + \theta_2 \right) \left( \frac{\theta_3 - x}{\theta_4 - x} \right) \tag{8}$$

for some appropriate constants $\theta_1$, $\theta_2$, $\theta_3$, $\theta_4$, with $\theta_3 > \theta_4$. Differentiating with respect to $x$ shows that there is some $N_0$ such that for all $N \ge N_0$ it does not pay

<!-- [Vol. 3 | Book Page 333 | PDF Page 344] -->

to increase $x$ at the expense of buffer size. In the sorting application of Chart A, for example, $N_0$ turns out to be roughly $10000$; when sorting more than $10000$ records the large buffer size is superior.

Note, however, that with balanced merge the number of passes jumps sharply when $S$ passes a power of $P$. If an approximation to $N$ is known in advance, the buffer size should be chosen so that $S$ will most likely be slightly less than a power of $P$. For example, the buffer size for the first line of Chart A was $12500$; since $S = 78$, this was very satisfactory, but if $S$ had turned out to be $82$ it would have been much better to decrease the buffer size a little.

**Formulas for the ten examples.** Returning to Chart A, let us try to give formulas that approximate the running time in each of the ten methods. In most cases the basic formula

$$N C \omega_i \tau + (\pi + \rho \pi') N C \omega \tau + (1 + \rho) N C \omega_o \tau \tag{9}$$

will be a sufficiently good approximation to the overall sorting time, once we have specified the number of intermediate merge passes $\pi = \alpha \ln S + \beta$ and the number of intermediate rewind passes $\pi' = \alpha' \ln S + \beta'$. Sometimes it is necessary to add a further correction to $(9)$; details for each method can be worked out as follows:

**Example 1. Read-forward balanced merge.** The formulas

$$\pi = \lceil \ln S / \ln P \rceil - 1, \qquad \pi' = \lceil \ln S / \ln P \rceil / P$$

may be used for $P$-way merging on $2P$ tapes.

**Example 2. Read-forward polyphase merge.** We may take $\pi' \approx \pi$, since every phase is usually followed by a rewind of about the same length as the previous merge. From Table 5.4.2–1 we get the values $\alpha \approx 0.795$, $\beta \approx 0.864 - 2$, in the case of six tapes. (We subtract $2$ because the table entry includes the initial and final passes as well as the intermediate ones.) The time for rewinding the input tape after the initial distribution, namely $\rho N C \omega_i \tau + \delta$, should be added to $(9)$.

**Example 3. Read-forward cascade merge.** Table 5.4.3–1 gives the values $\alpha \approx 0.773$, $\beta \approx 0.808 - 2$. Rewind time is comparatively difficult to estimate; perhaps setting $\pi' \approx \pi$ is accurate enough. As in example 2, we need to add the initial rewind time to $(9)$.

**Example 4. Tape-splitting polyphase merge.** Table 5.4.2–6 tells us that $\alpha \approx 0.752$, $\beta \approx 1.024 - 2$. The rewind time is almost overlapped except after the initialization ($\rho N C \omega_i \tau + \delta$) and two phases near the end ($2 \rho N C \omega \tau$ times 36 percent). We may also subtract $0.18$ from $\beta$ since the first half phase is overlapped by the initial rewind.

**Example 5. Cascade merge with rewind overlap.** In this case we use Table 5.4.3–1 for $T = 5$, to get $\alpha \approx 0.897$, $\beta \approx 0.800 - 2$. Nearly all of the unoverlapped rewind occurs just after the initial distribution and just after each

<!-- [Vol. 3 | Book Page 334 | PDF Page 345] -->

two-way merge. After a perfect initial distribution, the longest tape contains about $1/g$ of the data, where $g$ is the "growth ratio." After each two-way merge the amount of rewind in the six-tape case is $d_k d_{n-k}$ (see exercise 5.4.3–5), hence the amount of rewind after two-way merges in the $T$-tape case can be shown to be approximately

$$(2 / (2T - 1)) (1 - \cos(4\pi / (2T - 1)))$$

of the file. In our case, $T = 5$, this is $\frac{2}{9}(1 - \cos 80^\circ) \approx 0.184$ of the file, and the number of times it occurs is $0.946 \ln S + 0.796 - 2$.

**Example 6. Read-backward balanced merge.** This is like example 1, except that most of the rewinding is eliminated. The change in direction from forward to backward causes some delays, but they are not significant. There is a 50-50 chance that rewinding will be necessary before the final pass, so we may take $\pi' = 1 / (2P)$.

**Example 7. Read-backward polyphase merge.** Since replacement selection in this case produces runs that change direction about every $P$ times, we must replace $(3)$ by another formula for $S$. A reasonably good approximation, suggested by exercise 5.4.1–24, is $S = \lceil N(3 + 1/P) / (6P') \rceil + 1$. All rewind time is eliminated, and Table 5.4.2–1 gives $\alpha \approx 0.863$, $\beta \approx 0.921 - 2$.

**Example 8. Read-backward cascade merge.** From Table 5.4.3–1 we have $\alpha \approx 0.897$, $\beta \approx 0.800 - 2$. The rewind time can be estimated as twice the difference between "passes with copying" minus "passes without copying" in that table, plus $1 / (2P)$ in case the final merge must be preceded by rewinding to get ascending order.

**Example 9. Read-backward oscillating sort.** In this case replacement selection has to be started and stopped many times; bursts of $P - 1$ to $2P - 1$ runs are distributed at a time, averaging $P$ in length; the average length of runs therefore turns out to be approximately $P'(2P - 4/3)/P$, and we may estimate $S = \lceil N / ((2 - 4/(3P))P') \rceil + 1$. A little time is used to switch from merging to distribution and vice-versa; this is approximately the time to read in $P'$ records from the input tape, namely $P' C \omega_i \tau$, and it occurs about $S / P$ times. Rewind time and merging time may be estimated as in example 6.

**Example 10. Read-forward oscillating sort.** This method is not easy to analyze, because the final "cleanup" phases performed after the input is exhausted are not as efficient as the earlier phases. Ignoring this troublesome aspect, and simply calling it one extra pass, we can estimate the merging time by setting $\alpha = 1 / \ln P$, $\beta = 0$, and $\pi' = \pi / P$. The distribution of runs is somewhat different in this case, since replacement selection is not used; we set $P' = M / C$ and $S = \lceil N / P' \rceil$. With care we will be able to overlap computing, reading, and writing during the distribution, with an additional factor of about $(M + 2B)/M$ in the overhead. The "mode-switching" time mentioned in example 9 is not needed in the present case because it is overlapped by rewinding. So the estimated sorting time in this case is $(9)$ plus $2B N C \omega_i \tau / M$.

<!-- [Vol. 3 | Book Page 335 | PDF Page 346] -->

**Table 1**  
SUMMARY OF SORTING TIME ESTIMATES

| Ex. | $P$ | $B$ | $P'$ | $S$ | $\omega$ | $\alpha$ | $\beta$ | $\alpha'$ | $\beta'$ | $(9)$ | Additions to $(9)$ | Est. total | Actual total |
| ---: | :---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: | ---: | :---: | ---: | ---: |
| 1 | 3 | 12500 | 650 | 79 | 1.062 | 0.910 | $-1.000$ | 0.303 | $\phantom{-}0.000$ | 1064 | | 1064 | 1076 |
| 2 | 5 | 8300 | 734 | 70 | 1.094 | 0.795 | $-1.136$ | 0.795 | $-1.136$ | 1010 | $\rho N C \omega_i \tau + \delta$ | 1113 | 1103 |
| 3 | 5 | 8300 | 734 | 70 | 1.094 | 0.773 | $-1.192$ | 0.773 | $-1.192$ | 972 | $\rho N C \omega_i \tau + \delta$ | 1075 | 1127 |
| 4 | 4 | 10000 | 700 | 73 | 1.078 | 0.752 | $-0.994$ | 0.000 | $\phantom{-}0.720$ | 844 | $\rho N C \omega_i \tau + \delta$ | 947 | 966 |
| 5 | 4 | 10000 | 700 | 73 | 1.078 | 0.897 | $-1.200$ | 0.173 | $\phantom{-}0.129$ | 972 | | 972 | 992 |
| 6 | 3 | 12500 | 650 | 79 | 1.062 | 0.910 | $-1.000$ | 0.000 | $\phantom{-}0.167$ | 981 | | 981 | 980 |
| 7 | 4 | 10000 | 700 | 79 | 1.078 | 0.863 | $-1.079$ | 0.000 | $\phantom{-}0.000$ | 922 | | 922 | 907 |
| 8 | 4 | 10000 | 700 | 73 | 1.078 | 0.897 | $-1.200$ | 0.098 | $\phantom{-}0.117$ | 952 | | 952 | 949 |
| 9 | 4 | 10000 | 700 | 87 | 1.078 | 0.721 | $-1.000$ | 0.000 | $\phantom{-}0.125$ | 846 | $P' S C \omega_i \tau / P$ | 874 | 928 |
| 10 | 4 | 10000 | --- | 100 | 1.078 | 0.721 | $\phantom{-}0.000$ | 0.180 | $\phantom{-}0.000$ | 1095 | $2B N C \omega_i \tau / M$ | 1131 | 1158 |

Table 1 shows that the estimates are not too bad in these examples, although in a few cases there is a discrepancy of 50 seconds or so. The formulas in examples 2 and 3 indicate that cascade merge should be preferable to polyphase on six tapes, yet in practice polyphase was better. The reason is that graphs like Fig. 85 (which shows the five-tape case) are more nearly straight lines for the polyphase algorithm; cascade is superior to polyphase on six tapes for $14 \le S \le 15$ and $43 \le S \le 55$, near the "perfect" cascade numbers 15 and 55, but the polyphase distribution of Algorithm 5.4.2D is equal or better for all other $S \le 100$. Cascade will win over polyphase as $S \to \infty$, but $S$ doesn't actually approach $\infty$. The underestimate in example 9 is due to similar circumstances; polyphase was superior to oscillating even though the asymptotic theory tells us that oscillating will be better for large $S$.

**Some miscellaneous remarks.** It is now appropriate to make a few more or less random observations about tape merging.

- The formulas above show that the cost of tape sorting is essentially a function of $N$ times $C$, not of $N$ and $C$ independently. Except for a few relatively minor considerations (such as the fact that $B$ was taken to be a multiple of $C$), our formulas say that it takes about as long to sort one million records of 10 characters each as to sort 100,000 records of 100 characters each. Actually there may be a difference, not revealed in our formulas, because of the space used by link fields during replacement selection. In any event the size of the *key* makes hardly any difference, unless keys get so long and complicated that internal computation cannot keep up with the tapes.

  With long records and short keys it is tempting to "detach" the keys, sort them first, and then somehow rearrange the records as a whole. But this idea doesn't really work; it merely postpones the agony, because the final rearrangement procedure takes about as long as a conventional merge sort would take.

- When writing a sort routine that is to be used repeatedly, it is wise to estimate the running time very carefully and to compare the theory with actual observed performance. Since the theory of sorting has been fairly well developed, this procedure has been known to turn up bugs in the input/output hardware or

<!-- [Vol. 3 | Book Page 336 | PDF Page 347] -->

  software on existing systems; the service was substantially slower than it should have been, yet nobody had noticed it until the sorting routine ran too slowly!

- Our analysis of replacement selection has been carried out for "random" files, but the files that actually arise in practice very often have a good deal of existing order. (In fact, sometimes people will sort a file that is already in order, just to be sure.) Therefore experience has shown that replacement selection is preferable to other kinds of internal sort, even more so than our formulas indicate. This advantage is slightly mitigated in the case of read-backward polyphase sorting, since a number of descending runs must be produced; indeed, R. L. Gilstad (who first published the polyphase merge) originally rejected the read-backward technique for that reason. But he noticed later that alternating directions will still pick up long ascending runs. Furthermore, read-backward polyphase is the only standard technique that likes descending input files as well as ascending ones.

- Another advantage of replacement selection is that it allows simultaneous reading, writing, and computing. If we merely did the internal sort in an obvious way — filling the memory, sorting it, then writing it out as it becomes filled with the next load — the distribution pass would take about twice as long.

  The only other internal sort we have discussed that appears to be amenable to simultaneous reading, writing, and computing is heapsort. Suppose for convenience that the internal memory holds 1000 records, and that each block on tape holds 100. Example 10 of Chart A was prepared with the following strategy, letting $B_1 B_2 \dots B_{10}$ stand for the contents of memory divided into ten 100-record blocks:

  - *Step 0.* Fill memory, and make the elements of $B_2 \dots B_{10}$ satisfy the inequalities for a heap (with smallest element at the root).
  - *Step 1.* Make $B_1 \dots B_{10}$ into a heap, then select out the least 100 records and move them to $B_{10}$.
  - *Step 2.* Write out $B_{10}$, while selecting the smallest 100 records of $B_1 \dots B_9$ and moving them to $B_9$.
  - *Step 3.* Read into $B_{10}$, and write out $B_9$, while selecting the smallest 100 records of $B_1 \dots B_8$ and moving them to $B_8$.
  - $\vdots$
  - *Step 9.* Read into $B_4$, and write out $B_3$, while selecting the smallest 100 records of $B_1 B_2$ and moving them to $B_2$ and while making the heap inequalities valid in $B_5 \dots B_{10}$.
  - *Step 10.* Read into $B_3$, and write out $B_2$, while sorting $B_1$ and while making the heap inequalities valid in $B_4 \dots B_{10}$.
  - *Step 11.* Read into $B_2$, and write out $B_1$, while making the heap inequalities valid in $B_3 \dots B_{10}$.
  - *Step 12.* Read into $B_1$, while making the heap inequalities valid in $B_2 \dots B_{10}$. Return to step 1. $\blacksquare$

<!-- [Vol. 3 | Book Page 337 | PDF Page 348] -->

- We have been assuming that the number $N$ of records to be sorted is not known in advance. Actually in most computer applications it would be possible to keep track of the number of records in all files at all times, and we could assume that our computer system is capable of telling us the value of $N$. How much help would this be? Unfortunately, not very much! We have seen that replacement selection is very advantageous, but it leads to an unpredictable number of initial runs. In a balanced merge we could use information about $N$ to set the buffer size $B$ in such a way that $S$ will probably be just less than a power of $P$; and in a polyphase distribution with optimum placement of dummy runs we could use information about $N$ to decide what level to shoot for (see Table 5.4.2–2).

- Tape drives tend to be the least reliable part of a computer. Therefore *the original input tape should never be destroyed until it is known that the entire sort has been satisfactorily completed.* The "operator dismount time" is annoying in some of the examples of Chart A, but it would be too risky to overwrite the input in view of the probability that something might go wrong during a long sort.

- When changing from forward write to backward read, we could save some time by never writing the last bufferload onto tape; it will just be read back in again anyway. But Chart A shows that this trick actually saves comparatively little time, except in the oscillating sort where directions are reversed frequently.

- Although a large computer system might have lots of tape units, we might be better off not using them all. The percentage difference between $\log_P S$ and $\log_{P+1} S$ is not very great when $P$ is large, and a higher order of merge usually implies a smaller block size. (Consider also the poor computer operator who has to mount all those scratch tapes.) On the other hand, exercise 12 describes an interesting way to make use of additional tape units, grouping them so as to overlap input/output time without increasing the order of merge.

- On machines like `MIX`, which have fixed rather small block sizes, hardly any internal memory is needed while merging. Oscillating sort then becomes more attractive, because it becomes possible to maintain the replacement selection tree in memory while merging. In fact we can improve on oscillating sort in this case (as suggested by Colin J. Bell in 1962), merging a new initial run into the output every time we merge from the working tapes.

- We have observed that multireel files should be sorted one reel at a time, in order to avoid excessive tape handling. This is sometimes called a "reel time" application. Actually a balanced merge on six tapes can sort *three* reelfuls, up until the time of the final merge, if it has been programmed carefully.

  To merge a fairly large number of individually sorted reels, a minimum-path-length merging tree will be fastest (see Section 5.4.4). This construction was first made by E. H. Friend [*JACM* **3** (1956), 166–167]; then W. H. Burge [*Information and Control* **1** (1958), 181–197] pointed out that an optimum way to merge runs of given (possibly unequal) lengths is obtained by constructing a tree with minimum *weighted* path length, using the run lengths as weights (see Sections 2.3.4.5 and 5.4.9), if we ignore tape handling time.

<!-- [Vol. 3 | Book Page 338 | PDF Page 349] -->

- Our discussions have blithely assumed that we have direct control over the input/output instructions for tape units, and that no complicated operating system keeps us from using tape as efficiently as the tape designers intended. These idealistic assumptions give us insights into the tape merging problem, and may give some insights into the proper design of operating system interfaces, but we should realize that multiprogramming and multiprocessing can make the situation considerably more complicated.

- The issues we have studied in this section were first discussed in print by E. H. Friend [*JACM* **3** (1956), 134–168], W. Zoberbier [*Elektronische Datenverarbeitung* **5** (1960), 28–44], and M. A. Goetz [*Digital Computer User's Handbook* (New York: McGraw–Hill, 1967), 1.292–1.320].

**Summary.** We can sum up what we have learned about the relative efficiencies of different approaches to tape sorting in the following way:

**Theorem A.** *It is difficult to decide which merge pattern is best in a given situation.* $\blacksquare$

The examples we have seen in Chart A show how 100,000 randomly ordered 100-character records (or 1 million 10-character records) might be sorted using six tapes under realistic assumptions. This much data fills about half of a tape, and it can be sorted in about 15 to 19 minutes on the `MIXT` tapes. However, there is considerable variation in available tape equipment, and running times for such a job could vary between about four minutes and about two hours on different machines of the 1970s. In our examples, about 3 minutes of the total time were used for initial distribution of runs and internal sorting; about $4\frac{1}{2}$ minutes were used for the final merge and rewinding the output tape; and about $7\frac{1}{2}$ to $11\frac{1}{2}$ minutes were spent in intermediate stages of merging.

Given six tapes that cannot read backwards, the best sorting method under our assumptions was the "tape-splitting polyphase merge" (example 4); and for tapes that do allow backward reading, the best method turned out to be read-backward polyphase with a complicated placement of dummy runs (example 7). Oscillating sort (example 9) was a close second. In both cases the cascade merge provided a simpler alternative that was only slightly slower (examples 5 and 8). In the read-forward case, a straightforward balanced merge (example 1) was surprisingly effective, partly by luck in this particular example but partly also because it spends comparatively little time rewinding.

The situation would change somewhat if we had a different number of available tapes.

**Sort generators.** Given the wide variability of data and equipment characteristics, it is almost impossible to write a single external sorting program that is satisfactory in a variety of different applications. And it is also rather difficult to prepare a program that really handles tapes efficiently. Therefore the preparation of sorting software is a particularly challenging job. A *sort generator* is a program that produces machine code specially tailored to particular sorting applications,

<!-- [Vol. 3 | Book Page 339 | PDF Page 350] -->

based on parameters that describe the data format and the hardware configuration. Such a program is often tied to high-level languages such as COBOL or PL/I.

One of the features normally provided by a sort generator is the ability to insert the user's "own coding," a sequence of special instructions to be incorporated into the first and last passes of the sorting routine. First-pass own coding is usually used to edit the input records, often shrinking them or slightly expanding them into a form that is easier to sort. For example, suppose that the input records are to be sorted on a nine-character key that represents a date in month-day-year format:

$$\text{\texttt{JUL041776\ \ OCT311517\ \ NOV051605\ \ JUL141789\ \ NOV071917}}$$

On the first pass the three-letter month code can be looked up in a table, and the month codes can be replaced by numbers with the most significant fields at the left:

$$\text{\texttt{17760704\ \ 15171031\ \ 16051105\ \ 17890714\ \ 19171107}}$$

This decreases the record length and makes subsequent comparisons much simpler. (An even more compact code could also be substituted.) Last-pass own coding can be used to restore the original format, and/or to make other desired changes to the file, and/or to compute some function of the output records. The merging algorithms we have studied are organized in such a way that it is easy to distinguish the last pass from other merges. Notice that when own coding is present there must be at least two passes over the file even if it is initially in order. Own coding that changes the record size can make it difficult for the oscillating sort to overlap some of its input/output operations.

Sort generators also take care of system details like tape label conventions, and they often provide for "hash totals" or other checks to make sure that none of the data has been lost or altered. Sometimes there are provisions for stopping the sort at convenient places and resuming later. The fanciest generators allow records to have dynamically varying lengths [see D. J. Waks, *CACM* **6** (1963), 267–272].

**Merging with fewer buffers.** We have seen that $2P + 2$ buffers are sufficient to keep tapes moving rapidly during a $P$-way merge. Let us conclude this section by making a mathematical analysis of the merging time when *fewer* than $2P + 2$ buffers are present.

Two output buffers are clearly desirable, since we can be writing from one while forming the next block of output in the other. Therefore we may ignore the output question entirely, and concentrate only on the input.

Suppose there are $P + Q$ input buffers, where $1 \le Q \le P$. We shall use the following approximate model of the situation, as suggested by L. J. Woodrum [*IBM Systems J.* **9** (1970), 118–144]: It takes one unit of time to read a block of tape. During this time there is a probability $p_0$ that no input buffers have been emptied, $p_1$ that one has been emptied, $p_{\ge 2}$ that two or more have been, etc. When completing a tape read we are in one of $Q + 1$ states:

<!-- [Vol. 3 | Book Page 340 | PDF Page 351] -->

- *State $0$.* $Q$ buffers are empty; we begin to read a block into one of them from the appropriate file, using the forecasting technique explained earlier in this section. After one unit of time we go to state $1$ with probability $p_0$, otherwise we remain in state $0$.
- *State $1$.* $Q - 1$ buffers are empty; we begin to read into one of them, forecasting the appropriate file. After one unit of time we go to state $2$ with probability $p_0$, to state $1$ with probability $p_1$, and to state $0$ with probability $p_{\ge 2}$.
- $\vdots$
- *State $Q - 1$.* One buffer is empty; we begin to read into it, forecasting the appropriate file. After one unit of time we go to state $Q$ with probability $p_0$, to state $Q - 1$ with probability $p_1$, $\dots$, to state $1$ with probability $p_{Q-1}$, and to state $0$ with probability $p_{\ge Q}$.
- *State $Q$.* All buffers are filled. Tape reading stops for an average of $\mu$ units of time and then we go to state $Q - 1$.

We start in state $0$. This model of the situation corresponds to a *Markov process* (see exercise 2.3.4.2–26), which can be analyzed via generating functions in the following interesting way: Let $z$ be an arbitrary parameter, and assume that each time we have a chance to read from tape we make a decision to do so with probability $z$, but we decide to terminate the algorithm with probability $1 - z$. Now let $g_Q(z) = \sum_{n \ge 0} a_n^{(Q)} z^n (1 - z)$ be the average number of times that state $Q$ occurs in such a process; it follows that $a_n^{(Q)}$ is the average number of times state $Q$ occurs when exactly $n$ blocks have been read. Then $n + a_n^{(Q)} \mu$ is the average total time for input plus computation. If we had perfect overlap, as in the $(2P + 2)$-buffer algorithm, the total time would be only $n$ units, so $a_n^{(Q)} \mu$ represents the "reading hangup" time.

Let $A_{ij}$ be the probability that we go from state $i$ to state $j$ in this process, for $0 \le i, j \le Q + 1$, where $Q + 1$ is a new "stopped" state. For example, the $A$-matrix takes the following forms for small $Q$:

$$\begin{aligned}
Q = 1\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 1 - z \\
1 & 0 & 0 \\
0 & 0 & 0
\end{pmatrix}, \\[6pt]
Q = 2\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 0 & 1 - z \\
p_{\ge 2} z & p_1 z & p_0 z & 1 - z \\
0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix}, \\[6pt]
Q = 3\text{:} \qquad &\begin{pmatrix}
p_{\ge 1} z & p_0 z & 0 & 0 & 1 - z \\
p_{\ge 2} z & p_1 z & p_0 z & 0 & 1 - z \\
p_{\ge 3} z & p_2 z & p_1 z & p_0 z & 1 - z \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0
\end{pmatrix}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 341 | PDF Page 352] -->

Exercise 2.3.4.2–26(b) tells us that $g_Q(z) = \operatorname{cofactor}_{Q 0}(I - A) / \det(I - A)$. Thus for example when $Q = 1$ we have

$$\begin{aligned}
g_1(z) &= \det \begin{pmatrix}
0 & -p_0 z & z - 1 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix} \bigg/ \det \begin{pmatrix}
1 - p_{\ge 1} z & -p_0 z & z - 1 \\
-1 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix} \\
&= \frac{p_0 z}{1 - p_{\ge 1} z - p_0 z} = \frac{p_0 z}{1 - z} = \sum_{n \ge 0} n p_0 z^n (1 - z),
\end{aligned}$$

so $a_n^{(1)} = n p_0$. This of course was obvious *a priori*, since the problem is very simple when $Q = 1$. A similar calculation when $Q = 2$ (see exercise 14) gives the less obvious formula

$$a_n^{(2)} = \frac{p_0^2 n}{1 - p_1} - \frac{p_0^2(1 - p_1^n)}{(1 - p_1)^2}. \tag{10}$$

In general we can show that $a_n^{(Q)}$ has the form $\alpha^{(Q)} n + O(1)$ as $n \to \infty$, where the constant $\alpha^{(Q)}$ is not terribly difficult to calculate. (See exercise 15.) It turns out that $\alpha^{(3)} = p_0^3 / ((1 - p_1)^2 - p_0 p_2)$.

The nature of merging makes it fairly reasonable to assume that $\mu = 1 / P$ and that we have a binomial distribution

$$p_k = \binom{P}{k} \left( \frac{1}{P} \right)^k \left( \frac{P - 1}{P} \right)^{P - k}.$$

For example, when $P = 5$ we have $p_0 = .32768$, $p_1 = .4096$, $p_2 = .2048$, $p_3 = .0512$, $p_4 = .0064$, and $p_5 = .00032$; hence $\alpha^{(1)} \approx 0.328$, $\alpha^{(2)} \approx 0.182$, and $\alpha^{(3)} \approx 0.125$. In other words, if we use $5 + 3$ input buffers instead of $5 + 5$, we can expect an additional "reading hangup" time of about $0.125 / 5 \approx 2.5$ percent.

Of course this model is only a very rough approximation; we know that when $Q = P$ there is no hangup time at all, but the model says that there is. The extra reading hangup time for smaller $Q$ just about counterbalances the savings in overhead gained by having larger blocks, so the simple scheme with $Q = P$ seems to be vindicated.

### EXERCISES

- **1.** $[13]$ Give a formula for the exact number of characters per tape, when every block on the tape contains $n$ characters. Assume that the tape could hold exactly 23000000 characters if there were no interblock gaps.

- **2.** $[15]$ Explain why the first buffer for File 2, in line 6 of Fig. 84, is completely blank.

- **3.** $[20]$ Would Algorithm F work properly if there were only $2P - 1$ input buffers instead of $2P$? If so, prove it; if not, give an example where it fails.

- **4.** $[20]$ How can Algorithm F be changed so that it works also when $P = 1$?

- ► **5.** $[21]$ When equal keys are present on different files, it is necessary to be very careful in the forecasting process. Explain why, and show how to avoid difficulty by defining the merging and forecasting operations of Algorithm F more precisely.

<!-- [Vol. 3 | Book Page 342 | PDF Page 353] -->

- **6.** $[22]$ What changes should be made to Algorithm 5.4.3C in order to convert it into an algorithm for cascade merge *with rewind overlap*, on $T + 1$ tapes?

- ► **7.** $[26]$ The initial distribution in example 7 of Chart A produces

$$(A_1 D_1)^{11} \qquad D_1 (A_1 D_1)^{10} \qquad D_1 (A_1 D_1)^9 \qquad D_1 (A_1 D_1)^7$$

  on tapes 1–4, where $(A_1 D_1)^7$ means $A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1 D_1$. Show how to insert additional $A_0$'s and $D_0$'s in a "best possible" way (in the sense that the overall number of initial runs processed while merging is minimized), bringing the distribution up to

$$A(DA)^{14} \qquad (DA)^{28} \qquad (DA)^{26} \qquad (DA)^{22}.$$

  *Hint:* To preserve parity it is necessary to insert many of the $A_0$'s and $D_0$'s as adjacent pairs. The merge numbers for each initial run may be computed as in exercise 5.4.4–5; some simplification occurs since adjacent runs always have adjacent merge numbers.

- **8.** $[20]$ Chart A shows that most of the schemes for initial distribution of runs (with the exception of the initial distribution for the cascade merge) tend to put consecutive runs onto different tapes. If consecutive runs went onto the same tape we could save the stop/start time; would it therefore be a good idea to modify the distribution algorithms so that they switch tapes less often?

- ► **9.** $[22]$ Estimate how long the read-backward polyphase algorithm would have taken in Chart A, if we had used all $T = 6$ tapes for sorting, instead of $T = 5$ as in example 7. Was it wise to avoid using the input tape?

- **10.** $[M23]$ Use the analyses in Sections 5.4.2 and 5.4.3 to show that the length of each rewind during a standard six-tape polyphase or cascade merge is rarely more than about 54 percent of the file (except for the initial and final rewinds, which cover the entire file).

- **11.** $[23]$ By modifying the appropriate entries in Table 1, estimate how long the first nine examples of Chart A would have taken if we had a combined low speed/high speed rewind. Assume that $\rho = 1$ when the tape is less than about one-fourth full, and that the rewind time for fuller tapes is approximately five seconds plus the time that would be obtained for $\rho = \frac{1}{5}$. Change example 8 so that it uses cascade merge *with* copying, since rewinding and reading forward is slower than copying in this case. [*Hint:* Use the result of exercise 10.]

- **12.** $[40]$ Consider partitioning six tapes into three pairs of tapes, with each pair playing the role of a single tape in a polyphase merge with $T = 3$. One tape of each pair will contains blocks $1, 3, 5, \dots$ and the other tape will contain blocks $2, 4, 6, \dots$; in this way we can essentially have two input tapes and two output tapes active at all times while merging, effectively doubling the merging speed.
  - **a)** Find an appropriate way to extend Algorithm F to this situation. How many buffers should there be?
  - **b)** Estimate the total running time that would be obtained if this method were used to sort 100,000 100-character records, considering both the read-forward and read-backward cases.

- **13.** $[20]$ Can a five-tape oscillating sort, as defined in Algorithm 5.4.5B, be used to sort four reelfuls of input data, up until the time of the final merge?

- **14.** $[M19]$ Derive $(10)$.

<!-- [Vol. 3 | Book Page 343 | PDF Page 354] -->

- **15.** $[HM29]$ Prove that $g_Q(z) = h_Q(z) / (1 - z)$, where $h_Q(z)$ is a rational function of $z$ having no singularities inside the unit circle; hence $a_n^{(Q)} = h_Q(1) n + O(1)$ as $n \to \infty$. In particular, show that

$$h_3(1) = \det \begin{pmatrix}
0 & -p_0 & 0 & 0 \\
0 & 1 - p_1 & -p_0 & 0 \\
0 & -p_2 & 1 - p_1 & -p_0 \\
1 & 0 & 0 & 0
\end{pmatrix} \bigg/ \det \begin{pmatrix}
1 & -p_0 & 0 & 0 \\
1 & 1 - p_1 & -p_0 & 0 \\
1 & -p_2 & 1 - p_1 & -p_0 \\
0 & 0 & -1 & 1
\end{pmatrix}.$$

- **16.** $[41]$ Carry out detailed studies of the problem of sorting 100,000 100-character records, drawing charts such as those in Chart A, assuming that 3, 4, or 5 tapes are available.
