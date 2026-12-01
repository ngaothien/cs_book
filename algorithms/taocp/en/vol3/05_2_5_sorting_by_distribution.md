<!-- [Vol. 3 | Book Page 168 | PDF Page 179] -->

# 5.2.5. Sorting by Distribution

We come now to an interesting class of sorting methods that are essentially the exact *opposite* of merging, when considered from a standpoint we shall discuss

<!-- [Vol. 3 | Book Page 169 | PDF Page 180] -->

in Section 5.4.7. These methods were used to sort punched cards for many years, long before electronic computers existed. The same approach can be adapted to computer programming, and it is generally known as “bucket sorting,” “radix sorting,” or “digital sorting,” because it is based on the digits of the keys.

Suppose we want to sort a 52-card deck of playing cards. We may define
$$\texttt{A} < 2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < 10 < \texttt{J} < \texttt{Q} < \texttt{K},$$
as an ordering of the face values, and for the suits we may define
$$\clubsuit < \diamondsuit < \heartsuit < \spadesuit.$$
One card is to precede another if either (i) its suit is less than the other suit, or (ii) its suit equals the other suit but its face value is less. (This is a particular case of *lexicographic ordering* between ordered pairs of objects; see exercise 5–2.) Thus
$$\texttt{A}\clubsuit < 2\clubsuit < \cdots < \texttt{K}\clubsuit < \texttt{A}\diamondsuit < \cdots < \texttt{Q}\spadesuit < \texttt{K}\spadesuit.$$

We could sort the cards by any of the methods already discussed. Card players often use a technique somewhat analogous to the idea behind radix exchange: First they divide the cards into four piles, according to suit, then they fiddle with each individual pile until everything is in order.

But there is a faster way to do the trick! First deal the cards face up into 13 piles, one for each face value. Then collect these piles by putting the aces on the bottom, the 2s face up on top of them, then the 3s, etc., finally putting the kings (face up) on top. Turn the deck face down and deal again, this time into four piles for the four suits. (Again you turn the cards face up as you deal them.) By putting the resulting piles together, with clubs on the bottom, then diamonds, hearts, and spades, you’ll get the deck in perfect order.

The same idea applies to the sorting of numbers and alphabetic data. Why does it work? Because (in our playing card example) if two cards go into different piles in the final deal, they have different suits, so the one with the lower suit is lowest. But if two cards have the same suit (and consequently go into the same pile), they are already in proper order because of the previous sorting. In other words, the face values will be in increasing order, on each of the four piles, as we deal the cards on the second pass. The same proof can be abstracted to show that any lexicographic ordering can be sorted in this way; for details, see the answer to exercise 5–2, at the beginning of this chapter.

The sorting method just described is not immediately obvious, and it isn’t clear who first discovered the fact that it works so conveniently. A 19-page pamphlet entitled “The Inventory Simplified,” published by the Tabulating Machines Company division of IBM in 1923, presented an interesting Digit Plan method for forming sums of products on their Electric Sorting Machine: Suppose, for example, that we want to multiply the number punched in columns 1–10 by the number punched in columns 23–25, and to sum all of these products for a large number of cards. We can sort first on column 25, then use the Tabulating Machine to find the quantities $a_1, a_2, \ldots, a_9$, where $a_k$ is the total

<!-- [Vol. 3 | Book Page 170 | PDF Page 181] -->

of columns 1–10 summed over all cards having $k$ in column 25. Then we can sort on column 24, finding the analogous totals $b_1, b_2, \ldots, b_9$; also on column 23, obtaining $c_1, c_2, \ldots, c_9$. The desired sum of products is easily seen to be
$$a_1 + 2a_2 + \cdots + 9a_9 + 10b_1 + 20b_2 + \cdots + 90b_9 + 100c_1 + 200c_2 + \cdots + 900c_9.$$
This punched-card tabulating method leads naturally to the discovery of least-significant-digit-first radix sorting, so it probably became known to the machine operators. The first published reference to this principle for sorting appears in L. J. Comrie’s early discussion of punched-card equipment [*Transactions of the Office Machinery Users’ Assoc.*, Ltd. (1929), 25–37, especially page 28].

In order to handle radix sorting inside a computer, we must decide what to do with the piles. Suppose that there are $M$ piles; we could set aside $M$ areas of memory, moving each record from an input area into its appropriate pile area. But this is unsatisfactory, since each area must be large enough to hold $N$ items, and $(M + 1)N$ record spaces would be required. Therefore most people rejected the idea of radix sorting within a computer, until H. H. Seward [Master’s thesis, M.I.T. Digital Computer Laboratory Report R-232 (1954), 25–28] pointed out that we can achieve the same effect with only $2N$ record areas and $M$ count fields. We simply count how many elements will lie in each of the $M$ piles, by making a preliminary pass over the data; this tells us precisely how to allocate memory for the piles. We have already made use of the same idea in the “distribution counting sort,” Algorithm 5.2D.

Thus radix sorting can be carried out as follows: Start with a distribution sort based on the *least significant digit* of the keys (in radix $M$ notation), moving records from the input area to an auxiliary area. Then do another distribution sort, on the next least significant digit, moving the records back into the original input area; and so on, until the final pass (on the most significant digit) puts all records into the desired order.

If we have a decimal computer with 12-digit keys, and if $N$ is rather large, we can choose $M = 1000$ (considering three decimal digits as one radix-1000 digit); then sorting will be complete in four passes, regardless of the size of $N$. Similarly, if we have a binary computer and a 40-bit key, we can set $M = 1024 = 2^{10}$ and complete the sorting in four passes. Actually each pass consists of three parts (counting, allocating, moving); E. H. Friend [*JACM* **3** (1956), 151] suggested combining two of those parts at the expense of $M$ more memory locations, by accumulating the counts for pass $k + 1$ while moving the records on pass $k$.

Table 1 shows how such a radix sort can be applied to our 16 example numbers, with $M = 10$. Radix sorting is generally not useful for such small $N$, so a small example like this is intended to illustrate the sufficiency rather than the efficiency of the method.

An alert, “modern” reader will note, however, that the whole idea of making digit counts for the storage allocation is tied to old-fashioned ideas about sequential data representation. We know that *linked* allocation is specifically designed to handle a set of tables of variable size, so it is natural to choose a linked data structure for radix sorting. Since we traverse each pile serially, all

<!-- [Vol. 3 | Book Page 171 | PDF Page 182] -->

**Table 1**
RADIX SORTING

$$\begin{array}{l@{\ \ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
\hline
\text{Input area contents:} & 503 & 087 & 512 & 061 & 908 & 170 & 897 & 275 & 653 & 426 & 154 & 509 & 612 & 677 & 765 & 703 \\[2pt]
\text{Counts for units digit distribution:} & 1 & 1 & 2 & 3 & 1 & 2 & 1 & 3 & 1 & 1 & & & & & & \\[2pt]
\text{Storage allocations based on these counts:} & 1 & 2 & 4 & 7 & 8 & 10 & 11 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Auxiliary area contents:} & 170 & 061 & 512 & 612 & 503 & 653 & 703 & 154 & 275 & 765 & 426 & 087 & 897 & 677 & 908 & 509 \\[2pt]
\text{Counts for tens digit distribution:} & 4 & 2 & 1 & 0 & 0 & 2 & 2 & 3 & 1 & 1 & & & & & & \\[2pt]
\text{Storage allocations based on these counts:} & 4 & 6 & 7 & 7 & 7 & 9 & 11 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Input area contents:} & 503 & 703 & 908 & 509 & 512 & 612 & 426 & 653 & 154 & 061 & 765 & 170 & 275 & 677 & 087 & 897 \\[2pt]
\text{Counts for hundreds digit distribution:} & 2 & 2 & 1 & 0 & 1 & 3 & 3 & 2 & 1 & 1 & & & & & & \\[2pt]
\text{Storage allocations based on these counts:} & 2 & 4 & 5 & 5 & 6 & 9 & 12 & 14 & 15 & 16 & & & & & & \\[2pt]
\text{Auxiliary area contents:} & 061 & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765 & 897 & 908 \\
\hline
\end{array}$$

we need is a single link from each item to its successor. Furthermore, we never need to move the records; we merely adjust the links and proceed merrily down the lists. The amount of memory required is $(1 + \epsilon)N + 2\epsilon M$ records, where $\epsilon$ is the amount of space taken up by a link field. Formal details of this procedure are rather interesting since they furnish an excellent example of typical data structure manipulations, combining sequential and linked allocation:

**Algorithm R** (*Radix list sort*). Records $R_1, \ldots, R_N$ are each assumed to contain a `LINK` field. Their keys are assumed to be $p$-tuples
$$(a_1, a_2, \ldots, a_p), \qquad 0 \le a_i < M, \tag{1}$$
where the order is defined lexicographically so that
$$(a_1, a_2, \ldots, a_p) < (b_1, b_2, \ldots, b_p) \tag{2}$$
if and only if for some $j$, $1 \le j \le p$, we have
$$a_i = b_i \quad \text{for all } i < j, \qquad \text{but} \qquad a_j < b_j. \tag{3}$$
The keys may, in particular, be thought of as numbers written in radix $M$ notation,
$$a_1 M^{p-1} + a_2 M^{p-2} \cdots + a_{p-1} M + a_p, \tag{4}$$
and in this case lexicographic order corresponds to the normal ordering of nonnegative numbers. The keys may also be strings of alphabetic letters, etc.

Sorting is done by keeping $M$ “piles” of records, in a manner that exactly parallels the action of a card sorting machine. The piles are really queues in the sense of Chapter 2, since we link them together so that they are traversed in a first-in-first-out manner. There are two pointer variables `TOP[i]` and `BOTM[i]` for each pile, $0 \le i < M$, and we assume as in Chapter 2 that
$$\text{LINK(LOC(BOTM[}i\text{]))} \equiv \text{BOTM[}i\text{]}. \tag{5}$$

<!-- [Vol. 3 | Book Page 172 | PDF Page 183] -->

![Fig. 32. Radix list sort.](../../assets/vol3/fig_05_32_radix_list_sort_flowchart.png)

- **R1.** [Loop on $k$.] In the beginning, set $\text{P} \leftarrow \text{LOC}(R_N)$, a pointer to the last record. Then perform steps R2 through R6 for $k = 1, 2, \ldots, p$. (Steps R2 through R6 constitute one “pass.”) Then the algorithm terminates, with `P` pointing to the record with the smallest key, `LINK(P)` to the record with next smallest, then `LINK(LINK(P))`, etc.; the `LINK` in the final record will be $\Lambda$.
- **R2.** [Set piles empty.] Set $\text{TOP}[i] \leftarrow \text{LOC}(\text{BOTM}[i])$ and $\text{BOTM}[i] \leftarrow \Lambda$, for $0 \le i < M$.
- **R3.** [Extract $k$th digit of key.] Let `KEY(P)`, the key in the record referenced by `P`, be $(a_1, a_2, \ldots, a_p)$; set $i \leftarrow a_{p+1-k}$, the $k$th least significant digit of this key.
- **R4.** [Adjust links.] Set $\text{LINK}(\text{TOP}[i]) \leftarrow \text{P}$, then set $\text{TOP}[i] \leftarrow \text{P}$.
- **R5.** [Step to next record.] If $k = 1$ (the first pass) and if $\text{P} = \text{LOC}(R_j)$, for some $j \ne 1$, set $\text{P} \leftarrow \text{LOC}(R_{j-1})$ and return to R3. If $k > 1$ (subsequent passes), set $\text{P} \leftarrow \text{LINK(P)}$, and return to R3 if $\text{P} \ne \Lambda$.
- **R6.** [Do Algorithm H.] (We are now done distributing all elements onto the piles.) Perform Algorithm H below, which “hooks together” the individual piles into one list, in preparation for the next pass. Then set $\text{P} \leftarrow \text{BOTM}[0]$, a pointer to the first element of the hooked-up list. (See exercise 3.) $\blacksquare$

**Algorithm H** (*Hooking-up of queues*). Given $M$ queues, linked according to the conventions of Algorithm R, this algorithm adjusts at most $M$ links so that a single queue is created, with `BOTM[0]` pointing to the first element, and with pile $0$ preceding pile $1 \ldots$ preceding pile $M - 1$.

- **H1.** [Initialize.] Set $i \leftarrow 0$.
- **H2.** [Point to top of pile.] Set $\text{P} \leftarrow \text{TOP}[i]$.
- **H3.** [Next pile.] Increase $i$ by $1$. If $i = M$, set $\text{LINK(P)} \leftarrow \Lambda$ and terminate the algorithm.
- **H4.** [Is pile empty?] If $\text{BOTM}[i] = \Lambda$, go back to H3.
- **H5.** [Tie piles together.] Set $\text{LINK(P)} \leftarrow \text{BOTM}[i]$. Return to H2. $\blacksquare$

<!-- [Vol. 3 | Book Page 173 | PDF Page 184] -->

Figure 33 shows the contents of the piles after each of the three passes, when our 16 example numbers are sorted with $M = 10$. Algorithm R is very easy to program for MIX, once a suitable way to treat the pass-by-pass variation of steps R3 and R5 has been found. The following program does this without sacrificing any speed in the inner loop, by overlaying two of the instructions. Note that `TOP[i]` and `BOTM[i]` can be packed into the same word.

![Fig. 33. Radix sort using linked allocation: contents of the ten piles after each pass.](../../assets/vol3/fig_05_33_radix_sort_linked_piles.png)

**Program R** (*Radix list sort*). The given records in locations `INPUT+1` through `INPUT+N` are assumed to have $p = 3$ components $(a_1, a_2, a_3)$ stored respectively in the `(1:1)`, `(2:2)`, and `(3:3)` fields. (Thus $M$ is assumed to be less than or equal to the byte size of MIX.) The `(4:5)` field of each record is its `LINK`. We let $\text{TOP}[i] \equiv \text{PILES} + i(1:2)$ and $\text{BOTM}[i] \equiv \text{PILES} + i(4:5)$, for $0 \le i < M$. It is convenient to make links relative to location `INPUT`, so that $\text{LOC}(\text{BOTM}[i]) = \text{PILES} + i - \text{INPUT}$; to avoid negative links we therefore want the `PILES` table to be

<!-- [Vol. 3 | Book Page 174 | PDF Page 185] -->

in higher locations than the `INPUT` table. Index registers are assigned as follows: $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv i$, $\text{rI3} \equiv 3 - k$, $\text{rI4} \equiv \text{TOP}[i]$; during Algorithm H, $\text{rI2} \equiv i - M$.

```mixal
01 LINK  EQU  4:5
02 TOP   EQU  1:2
03 START ENT1 N                  1       R1. Loop on k. P = LOC(R_N).
04       ENT3 2                  1       k <- 1.
05 2H    ENT2 M-1                3       R2. Set piles empty.
06       ENTA PILES-INPUT,2      3M      LOC(BOTM[i])
07       STA  PILES,2(TOP)       3M         -> TOP[i]
08       STZ  PILES,2(LINK)      3M      BOTM[i] <- Lambda.
09       DEC2 1                  3M
10       J2NN *-4                3M      M > i >= 0.
11       LDA  R3SW,3             3
12       STA  3F                 3       Modify instructions for pass k.
13       LDA  R5SW,3             3
14       STA  5F                 3
15 3H    [LD2  INPUT,1(3:3)]             R3. Extract kth digit of key.
16 4H    LD4  PILES,2(TOP)       3N      R4. Adjust links.
17       ST1  INPUT,4(LINK)      3N      LINK(TOP[i]) <- P.
18       ST1  PILES,2(TOP)       3N      TOP[i] <- P.
19 5H    [DEC1 1]                        R5. Step to next record.
20       J1NZ 3B                 3N      To R3 if end of pass.
21 6H    ENN2 M                  3       R6. Do Algorithm H.
22       JMP  7F                 3       To H2 with i <- 0.
23 R3SW  LD2  INPUT,1(1:1)       N       Instruction for R3 when k = 3.
24       LD2  INPUT,1(2:2)       N       Instruction for R3 when k = 2.
25       LD2  INPUT,1(3:3)       N       Instruction for R3 when k = 1.
26 R5SW  LD1  INPUT,1(LINK)      N       Instruction for R5 when k = 3.
27       LD1  INPUT,1(LINK)      N       Instruction for R5 when k = 2.
28       DEC1 1                  N       Instruction for R5 when k = 1.
29 9H    LDA  PILES+M,2(LINK)    3M - 3  H4. Is pile empty?
30       JAZ  8F                 3M - 3  To H3 if BOTM[i] = Lambda.
31       STA  INPUT,1(LINK)      3M-3-E  H5. Tie piles together.
32 7H    LD1  PILES+M,2(TOP)     3M - E  H2. Point to top of pile.
33 8H    INC2 1                  3M      H3. Next pile. i <- i + 1.
34       J2NZ 9B                 3M      To H4 if i != M.
35       STZ  INPUT,1(LINK)      3       LINK(P) <- Lambda.
36       LD1  PILES(LINK)        3       P <- BOTM[0].
37       DEC3 1                  3
38       J3NN 2B                 3       Loop for 1 <= k <= 3.  ◼
```

The running time of Program R is $32N + 48M + 38 - 4E$, where $N$ is the number of input records, $M$ is the radix (the number of piles), and $E$ is the number of occurrences of empty piles. This compares very favorably with other programs we have constructed based on similar assumptions (Programs 5.2.1M, 5.2.4L). A $p$-pass version of the program would take $(11p - 1)N + O(pM)$ units of time; the critical factor in the timing is the inner loop, which involves five references to memory and one branch. On a typical computer we will have $M = b^r$ and $p = \lceil t/r \rceil$, where $t$ is the number of radix-$b$ digits in the keys;


<!-- [Vol. 3 | Book Page 175 | PDF Page 186] -->

increasing $r$ will decrease $p$, so the formulas can be used to determine a best value of $r$.

The only variable in the timing is $E$, the number of empty piles observed in step H4. If we consider each of the $M^N$ sequences of radix-$M$ digits to be equally probable, we know from our study of the “poker test” in Section 3.3.2D that there are $M - r$ empty piles with probability
$$\frac{M(M - 1) \ldots (M - r + 1)}{M^N} \left\{\begin{matrix} N \\ r \end{matrix}\right\} \tag{6}$$
on each pass, where $\left\{\begin{matrix} N \\ r \end{matrix}\right\}$ is a Stirling number of the second kind. By exercise 6,
$$E = \left(\text{min } \max(M - N, 0)p, \;\; \text{ave } M\left(1 - \frac{1}{M}\right)^N p, \;\; \text{max } (M - 1)p\right). \tag{7}$$

An ever-increasing number of “pipeline” or “number-crunching” computers have appeared in recent years. These machines have multiple arithmetic units and look-ahead circuitry so that memory references and computation can be highly overlapped; but their efficiency deteriorates noticeably in the presence of conditional branch instructions unless the branch almost always goes the same way. The inner loop of a radix sort is well adapted to such machines, because it is a straight iterative calculation of typical number-crunching form. Therefore *radix sorting is usually more efficient than any other known method for internal sorting on such machines*, provided that $N$ is not too small and the keys are not too long.

Of course, radix sorting is not very efficient when the keys are extremely long. For example, imagine sorting 60-digit decimal numbers with 20 passes of a radix sort, using $M = 10^3$; very few pairs of numbers will tend to have identical keys in their leading 9 digits, so the first 17 passes accomplish very little. In our analysis of radix exchange sorting, we found that it was unnecessary to inspect many bits of the key, when we looked at the keys from the left instead of the right. Let us therefore reconsider the idea of a radix sort that starts at the most significant digit (MSD) instead of the least significant digit (LSD).

We have already remarked that an MSD-first radix method suggests itself naturally; in fact, it is not hard to see why the post office uses such a method to sort mail. A large collection of letters can be sorted into separate bags for different geographical areas; each of these bags then contains a smaller number of letters that can be sorted independently of the other bags, into finer and finer geographical divisions. (Indeed, bags of letters can be transported nearer to their destinations before they are sorted further, or as they are being sorted further.) This principle of “divide and conquer” is quite appealing, and the only reason it doesn’t work especially well for sorting punched cards is that it ultimately spends too much time fussing with very small piles. Algorithm R is relatively efficient, even though it considers LSD first, since we never have more than $M$ piles, and the piles need to be hooked together only $p$ times. On the other hand, it is not difficult to design an MSD-first radix method using linked memory, with negative links as in Algorithm 5.2.4L to denote the boundaries

<!-- [Vol. 3 | Book Page 176 | PDF Page 187] -->

between piles. (See exercise 10.) The main difficulty is that empty piles tend to proliferate and to consume a great deal of time in an MSD-first method.

Perhaps the best compromise has been suggested by M. D. MacLaren [*JACM* **13** (1966), 404–411], who recommends an LSD-first sort as in Algorithm R, but *applied only to the most significant digits*. This does not completely sort the file, but it usually brings the file very nearly into order so that very few inversions remain; therefore straight insertion can be used to finish up. Our analysis of Program 5.2.1M applies also to this situation, so that if the keys are uniformly distributed we will have an average of $\frac{1}{4}N(N - 1)M^{-p}$ inversions remaining in the file after sorting on the leading $p$ digits. (See Eq. 5.2.1–(17) and exercise 5.2.1–38.) MacLaren has computed the average number of memory references per item sorted, and the optimum choice of $M$ and $p$ (assuming that $M$ is a power of 2, that the keys are uniformly distributed, and that $N/M^p \le 0.1$ so that deviations from uniformity are tolerable) turns out to be given by the following table:
$$\begin{array}{r@{\ \ }r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
N = & 100 & 1000 & 10000 & 100000 & 1000000 & 10^7 & 10^8 & 10^9 \\[2pt]
\text{best } M = & 32 & 128 & 512 & 1024 & 8192 & 2^{15} & 2^{17} & 2^{19} \\[2pt]
\text{best } p = & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 \\[2pt]
\beta(N) = & 19.3 & 18.5 & 18.2 & 18.1 & 18.0 & 18.0 & 18.0 & 18.0
\end{array}$$
Here $\beta(N)$ denotes the average number of memory references per item sorted,
$$\beta(N) = 5p + 8 + \frac{2pM}{N} + \frac{N - 1}{2M^p} - \frac{H_N}{N}; \tag{8}$$
it is bounded as $N \to \infty$, if we take $p = 2$ and $M > \sqrt{N}$, so the average sorting time is actually $O(N)$ instead of order $N\log N$. This method is an improvement over multiple list insertion (Program 5.2.1M), which is essentially the case $p = 1$. Exercise 12 gives MacLaren’s interesting procedure for final rearrangement of a partially list-sorted file.

It is also possible to avoid the link fields, using the methods of Algorithm 5.2D and exercise 5.2–13, so that only $O(\sqrt{N})$ memory locations are needed in addition to the space required for the records themselves. The average sorting time is proportional to $N$ if the input records are uniformly distributed.

W. Dobosiewicz obtained good results by using an MSD-first distribution sort until reaching short subfiles, with the distribution process constrained so that the first $M/2$ piles were guaranteed to receive between 25% and 75% of the records [see *Inf. Proc. Letters* **7** (1978), 1–6; **8** (1979), 170–172]; this ensured that the average time to sort uniform keys would be $O(N)$ while the worst case would be $O(N\log N)$. His papers inspired several other researchers to devise new address calculation algorithms, of which the most instructive is perhaps the following 2-level scheme due to Markku Tamminen [*J. Algorithms* **6** (1985), 138–144]: Assume that all keys are fractions in the interval $[0 \mathinner{.\,.} 1)$. First distribute the $N$ records into $\lfloor N/8 \rfloor$ bins by mapping key $K$ into bin $\lfloor KN/8 \rfloor$. Then suppose bin $k$ has received $N_k$ records; if $N_k \le 16$, sort it by straight insertion, otherwise

<!-- [Vol. 3 | Book Page 177 | PDF Page 188] -->

sort if by a MacLaren-like distribution-plus-insertion sort into $M^2$ bins, where $M^2 \approx 10N_k$. Tamminen proved the following remarkable result:

**Theorem T.** *There is a constant $T$ such that the sorting method just described performs at most $TN$ operations on the average, whenever the keys are independent random numbers whose density function $f(x)$ is bounded and Riemann-integrable for $0 \le x \le 1$. (The constant $T$ does not depend on $f$.)*

*Proof.* See exercise 18. Intuitively, the first distribution into $N/8$ piles finds intervals in which $f$ is approximately constant; the second distribution will then make the expected bin size approximately constant. $\blacksquare$

Several versions of radix sort that have been well tuned for sorting large arrays of alphabetic strings are described in an instructive article by P. M. McIlroy, K. Bostic, and M. D. McIlroy, *Computing Systems* **6** (1993), 5–27.

## EXERCISES

**1.** ► $[20]$ The algorithm of exercise 5.2–13 shows how to do a distribution sort with only $N$ record areas (and $M$ count fields), instead of $2N$ record areas. Does this lead to an improvement over the radix sorting algorithm illustrated in Table 1?

**2.** $[13]$ Is Algorithm R a stable sorting method?

**3.** $[15]$ Explain why Algorithm H makes `BOTM[0]` point to the first record in the “hooked-up” queue, *even though pile $0$ might be empty*.

**4.** ► $[23]$ Algorithm R keeps the $M$ piles linked together as queues (first-in-first-out). Explore the idea of linking the piles as *stacks* instead. (The arrows in Fig. 33 would go downward instead of upward, and the `BOTM` table would be unnecessary.) Show that if the piles are “hooked together” in an appropriate order, it is possible to achieve a valid sorting method. Does this lead to a simpler or a faster algorithm?

**5.** $[20]$ What changes are necessary to Program R so that it sorts eight-byte keys instead of three-byte keys? Assume that the most significant bytes of $K_i$ are stored in location $\text{KEY} + i(1:5)$, while the three least significant bytes are in location $\text{INPUT} + i(1:3)$ as presently. What is the running time of the program, after these changes have been made?

**6.** $[M24]$ Let $g_{MN}(z) = \sum p_{MNk} z^k$, where $p_{MNk}$ is the probability that exactly $k$ empty piles are present after a random radix-sort pass puts $N$ elements into $M$ piles.
- a) Show that $g_{M(N+1)}(z) = g_{MN}(z) + ((1 - z)/M) g'_{MN}(z)$.
- b) Use this relation to find simple expressions for the mean and variance of this probability distribution, as a function of $M$ and $N$.

**7.** $[20]$ Discuss the similarities and differences between Algorithm R and radix exchange sorting (Algorithm 5.2.2R).

**8.** ► $[20]$ The radix-sorting algorithms discussed in the text assume that all keys being sorted are nonnegative. What changes should be made to the algorithms when the keys are numbers expressed in *two’s complement* or *ones’ complement* notation?

**9.** $[20]$ Continuing exercise 8, what changes should be made to the algorithms when the keys are numbers expressed in *signed-magnitude* notation?

<!-- [Vol. 3 | Book Page 178 | PDF Page 189] -->

**10.** $[30]$ Design an efficient most-significant-digit-first radix-sorting algorithm that uses linked memory. (As the size of the subfiles decreases, it is wise to decrease $M$, and to use a nonradix method on the really short subfiles.)

**11.** $[16]$ The sixteen input numbers shown in Table 1 start with 41 inversions; after sorting is complete, of course, there are no inversions remaining. How many inversions would be present in the file if we omitted pass 1, doing a radix sort only on the tens and hundreds digits? How many inversions would be present if we omitted both pass 1 and pass 2?

**12.** $[24]$ (M. D. MacLaren.) Suppose that Algorithm R has been applied only to the $p$ leading digits of the actual keys; thus the file is nearly sorted when we read it in the order of the links, but keys that agree in their first $p$ digits may be out of order. Design an algorithm that rearranges the records in place so that their keys are in order, $K_1 \le K_2 \le \cdots \le K_N$. [*Hint:* The special case that the file is perfectly sorted appears in the answer to exercise 5.2–12; it is possible to combine this with straight insertion without loss of efficiency, since few inversions remain in the file.]

**13.** $[40]$ Implement the internal sorting method suggested in the text at the close of this section, producing a subroutine that sorts random data in $O(N)$ units of time with only $O(\sqrt{N})$ additional memory locations.

**14.** $[22]$ The sequence of playing cards

![Playing cards sequence](../../assets/vol3/fig_05_2_5_ex14_playing_cards.png)

can be sorted into increasing order $\texttt{A}\ 2\ \ldots\ \texttt{J}\ \texttt{Q}\ \texttt{K}$ from top to bottom in two passes, using just two piles for intermediate storage: Deal the cards face down into two piles containing respectively $\texttt{A}\ 2\ 9\ 3\ 10$ and $4\ \texttt{J}\ 5\ 6\ \texttt{Q}\ \texttt{K}\ 7\ 8$ (from bottom to top); then put the second pile on the first, turn the deck face up, and deal into two piles $\texttt{A}\ 2\ 3\ 4\ 5\ 6\ 7\ 8$, $9\ 10\ \texttt{J}\ \texttt{Q}\ \texttt{K}$. Combine these piles, turn them face up, and you’re done.

Prove that this sequence of cards cannot be sorted into *decreasing* order $\texttt{K}\ \texttt{Q}\ \texttt{J}\ \ldots\ 2\ \texttt{A}$ from top to bottom in two passes, even if you are allowed to use up to three piles for intermediate storage. (Dealing must always be from the top of the deck, turning the cards face down as they are dealt. Top to bottom is right to left in the illustration.)

**15.** $[M25]$ Consider the problem of exercise 14 when all cards must be dealt face up instead of face down. Thus, one pass can be used to convert increasing order into decreasing order. How many passes are required?

**16.** ► $[25]$ Design an algorithm to sort strings $\alpha_1, \ldots, \alpha_n$ on an $m$-letter alphabet into lexicographic order. The total running time of your algorithm should be $O(m + n + N)$, where $N = |\alpha_1| + \cdots + |\alpha_n|$ is the total length of all the strings.

<!-- [Vol. 3 | Book Page 179 | PDF Page 190] -->

**17.** $[15]$ In the two-level distribution sort proposed by Tamminen (see Theorem T), why is a MacLaren-like method used for the second level of distribution but not the first level?

**18.** $[HM26]$ Prove Theorem T. *Hint:* Show first that MacLaren’s distribution-plus-insertion algorithm does $O(BN)$ operations, on the average, when it is applied to independent random keys whose probability density function satisfies $f(x) \le B$ for $0 \le x \le 1$.

> *For sorting the roots and words*
> *we had the use of 1100 lozenge boxes,*
> *and used trays for the forms.*
> — GEORGE V. WIGRAM (1843)
