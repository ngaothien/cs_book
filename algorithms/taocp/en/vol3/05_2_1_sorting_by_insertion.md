<!-- [Vol. 3 | Book Page 80 | PDF Page 91] -->
# 5.2.1. Sorting by Insertion

One of the important families of sorting techniques is based on the "bridge player" method mentioned near the beginning of Section 5.2: Before examining record $R_j$, we assume that the preceding records $R_1, \ldots, R_{j-1}$ have already been sorted; then we insert $R_j$ into its proper place among the previously sorted records. Several interesting variations on this basic theme are possible.

**Straight insertion.** The simplest insertion sort is the most obvious one. Assume that $1 < j \le N$ and that records $R_1, \ldots, R_{j-1}$ have been rearranged so that
$$K_1 \le K_2 \le \cdots \le K_{j-1}.$$
(Remember that, throughout this chapter, $K_j$ denotes the key portion of $R_j$.) We compare the new key $K_j$ with $K_{j-1}, K_{j-2}, \ldots$, in turn, until discovering that $R_j$ should be inserted between records $R_i$ and $R_{i+1}$; then we move records $R_{i+1}, \ldots, R_{j-1}$ up one space and put the new record into position $i + 1$. It is convenient to combine the comparison and moving operations, interleaving them as shown in the following algorithm; since $R_j$ "settles to its proper level" this method of sorting has often been called the *sifting* or *sinking* technique.

![Fig. 10. Algorithm S: Straight insertion.](../../assets/vol3/fig_5_2_1_10.png)

**Algorithm S** (*Straight insertion sort*). Records $R_1, \ldots, R_N$ are rearranged in place; after sorting is complete, their keys will be in order, $K_1 \le \cdots \le K_N$.

<!-- [Vol. 3 | Book Page 81 | PDF Page 92] -->
- **S1.** [Loop on $j$.] Perform steps S2 through S5 for $j = 2, 3, \ldots, N$; then terminate the algorithm.
- **S2.** [Set up $i, K, R$.] Set $i \leftarrow j - 1$, $K \leftarrow K_j$, $R \leftarrow R_j$. (In the following steps we will attempt to insert $R$ into the correct position, by comparing $K$ with $K_i$ for decreasing values of $i$.)
- **S3.** [Compare $K : K_i$.] If $K \ge K_i$, go to step S5. (We have found the desired position for record $R$.)
- **S4.** [Move $R_i$, decrease $i$.] Set $R_{i+1} \leftarrow R_i$, then $i \leftarrow i - 1$. If $i > 0$, go back to step S3. (If $i = 0$, $K$ is the smallest key found so far, so record $R$ belongs in position $1$.)
- **S5.** [$R$ into $R_{i+1}$.] Set $R_{i+1} \leftarrow R$. $\blacksquare$

Table 1 shows how our sixteen example numbers are sorted by Algorithm S. This method is extremely easy to implement on a computer; in fact the following `MIX` program is the shortest decent sorting routine in this book.

**Table 1**
EXAMPLE OF STRAIGHT INSERTION

$$\begin{array}{l}
\hline
\noalign{\smallskip}
{}_\wedge\mathtt{503:087} \\
\phantom{{}_\wedge}\mathtt{087\ \,503\underset{\wedge}{:}512} \\
{}_\wedge\mathtt{087\ \,503\ \,512:061} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,503\ \,512\underset{\wedge}{:}908} \\
\phantom{{}_\wedge}\mathtt{061\ \,087{}_\wedge 503\ \,512\ \,908:170} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,170\ \,503\ \,512{}_\wedge 908:897} \\
\phantom{{}_\wedge}\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,154\ \,170\ \,275\ \,426\ \,503\ \,509\ \,512\ \,612\ \,653\ \,677{}_\wedge 765\ \,897\ \,908:703} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,154\ \,170\ \,275\ \,426\ \,503\ \,509\ \,512\ \,612\ \,653\ \,677\ \,703\ \,765\ \,897\ \,908} \\
\noalign{\smallskip}
\hline
\end{array}$$

**Program S** (*Straight insertion sort*). The records to be sorted are in locations `INPUT+1` through `INPUT+N`; they are sorted in place in the same area, on a full-word key. $\text{rI1} \equiv j - N$; $\text{rI2} \equiv i$; $\text{rA} \equiv R \equiv K$; assume that $N \ge 2$.

$$\begin{array}{rllcll}
01 & \texttt{START} & \texttt{ENT1 2-N} & 1 & \underline{\text{S1. Loop on } j.}\ j \leftarrow 2. \\
02 & \texttt{2H} & \texttt{LDA \ INPUT+N,1} & N - 1 & \underline{\text{S2. Set up } i, K, R.} \\
03 & & \texttt{ENT2 N-1,1} & N - 1 & i \leftarrow j - 1. \\
04 & \texttt{3H} & \texttt{CMPA INPUT,2} & B + N - 1 - A & \underline{\text{S3. Compare } K : K_i.} \\
05 & & \texttt{JGE \ 5F} & B + N - 1 - A & \text{To S5 if } K \ge K_i. \\
06 & \texttt{4H} & \texttt{LDX \ INPUT,2} & B & \underline{\text{S4. Move } R_i\text{, decrease } i.} \\
07 & & \texttt{STX \ INPUT+1,2} & B & R_{i+1} \leftarrow R_i. \\
08 & & \texttt{DEC2 1} & B & i \leftarrow i - 1. \\
09 & & \texttt{J2P \ 3B} & B & \text{To S3 if } i > 0. \\
10 & \texttt{5H} & \texttt{STA \ INPUT+1,2} & N - 1 & \underline{\text{S5. } R\text{ into } R_{i+1}.} \\
11 & & \texttt{INC1 1} & N - 1 & \\
12 & & \texttt{J1NP 2B} & N - 1 & 2 \le j \le N. \quad \blacksquare
\end{array}$$

<!-- [Vol. 3 | Book Page 82 | PDF Page 93] -->
The running time of this program is $9B + 10N - 3A - 9$ units, where $N$ is the number of records sorted, $A$ is the number of times $i$ decreases to zero in step S4, and $B$ is the number of moves. Clearly $A$ is the number of times $K_j < \min(K_1, \ldots, K_{j-1})$ for $1 < j \le N$; this is one less than the number of left-to-right minima, so $A$ is equivalent to the quantity that was analyzed carefully in Section 1.2.10. Some reflection shows us that $B$ is also a familiar quantity: The number of moves for fixed $j$ is the number of inversions of $K_j$, so $B$ is the total number of inversions of the permutation $K_1 K_2 \ldots K_N$. Hence by Eqs. 1.2.10–(16), 5.1.1–(12), and 5.1.1–(13), we have
$$\begin{aligned}
A &= \Bigl(\min 0, \ \text{ave } H_N - 1, \ \max N - 1, \ \text{dev } \sqrt{H_N - H_N^{(2)}}\,\Bigr); \\
B &= \Bigl(\min 0, \ \text{ave } (N^2 - N)/4, \ \max (N^2 - N)/2, \ \text{dev } \sqrt{N(N - 1)(N + 2.5)}/6\Bigr);
\end{aligned}$$
and the average running time of Program S, assuming that the input keys are distinct and randomly ordered, is $(2.25N^2 + 7.75N - 3H_N - 6)u$. Exercise 33 explains how to improve this slightly.

The example data in Table 1 involves $16$ items; there are two changes to the left-to-right minimum, namely $\mathtt{087}$ and $\mathtt{061}$; and there are $41$ inversions, as we have seen in the previous section. Hence $N = 16$, $A = 2$, $B = 41$, and the total sorting time is $514u$.

**Binary insertion and two-way insertion.** While the $j$th record is being processed during a straight insertion sort, we compare its key with about $j/2$ of the previously sorted keys, on the average; therefore the total number of comparisons performed comes to roughly $(1 + 2 + \cdots + N)/2 \approx N^2/4$, and this gets very large when $N$ is only moderately large. In Section 6.2.1 we shall study "binary search" techniques, which show where to insert the $j$th item after only about $\lg j$ well-chosen comparisons have been made. For example, when inserting the $64$th record we can start by comparing $K_{64}$ with $K_{32}$; if it is less, we compare it with $K_{16}$, but if it is greater we compare it with $K_{48}$, etc., so that the proper place to insert $R_{64}$ will be known after making only six comparisons. The total number of comparisons for inserting all $N$ items comes to about $N \lg N$, a substantial improvement over $\frac{1}{4}N^2$; and Section 6.2.1 shows that the corresponding program need not be much more complicated than a program for straight insertion. This method is called *binary insertion*; it was mentioned by John Mauchly as early as 1946, in the first published discussion of computer sorting.

The unfortunate difficulty with binary insertion is that it solves only half of the problem; after we have found where record $R_j$ is to be inserted, we still need to move about $\frac{1}{2}j$ of the previously sorted records in order to make room for $R_j$, so the total running time is still essentially proportional to $N^2$. Some early computers such as the IBM 705 had a built-in "tumble" instruction that did such move operations at high speed, and modern machines can do the moves even faster with special hardware attachments; but as $N$ increases, the dependence on $N^2$ eventually takes over. For example, an analysis by H. Nagler [*CACM* **3**

<!-- [Vol. 3 | Book Page 83 | PDF Page 94] -->
(1960), 618–620] indicated that binary insertion could not be recommended for sorting more than about $N = 128$ records on the IBM 705, when each record was $80$ characters long, and similar analyses apply to other machines.

Of course, a clever programmer can think of various ways to reduce the amount of moving that is necessary; the first such trick, proposed early in the 1950s, is illustrated in Table 2. Here the first item is placed in the center of an output area, and space is made for subsequent items by moving to the right or to the left, whichever is most convenient. This saves about half the running time of ordinary binary insertion, at the expense of a somewhat more complicated program. It is possible to use this method without using up more space than required for $N$ records (see exercise 6); but we shall not dwell any longer on this "two-way" method of insertion, since considerably more interesting techniques have been developed.

**Table 2**
TWO-WAY INSERTION

$$\begin{array}{c}
\hline
\noalign{\smallskip}
\phantom{\mathtt{061\ \,087\ \,170\ \,}}{}_\wedge\mathtt{503}\phantom{\mathtt{\ \,512\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,087\ \,}}\mathtt{087\ \,503}{}_\wedge\phantom{\mathtt{512\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,087}}{}_\wedge\mathtt{087\ \,503\ \,512}\phantom{\mathtt{\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,}}\mathtt{061\ \,087\ \,503\ \,512}{}_\wedge\phantom{\mathtt{897\ \,908}} \\
\phantom{\mathtt{061\ \,}}\mathtt{061\ \,087{}_\wedge 503\ \,512\ \,908}\phantom{\mathtt{\ \,908}} \\
\phantom{\mathtt{061}}\mathtt{061\ \,087\ \,170\ \,503\ \,512{}_\wedge 908}\phantom{\mathtt{\ \,908}} \\
\phantom{\mathtt{061}}\mathtt{061\ \,087\ \,170{}_\wedge 503\ \,512\ \,897\ \,908} \\
\mathtt{061\ \,087\ \,170\ \,275\ \,503\ \,512\ \,897\ \,908} \\
\noalign{\smallskip}
\hline
\end{array}$$

**Shell's method.** If we have a sorting algorithm that moves items only one position at a time, its average time will be, at best, proportional to $N^2$, since each record must travel an average of about $\frac{1}{3}N$ positions during the sorting process (see exercise 7). Therefore, if we want to make substantial improvements over straight insertion, we need some mechanism by which the records can take long leaps instead of short steps.

Such a method was proposed in 1959 by Donald L. Shell [*CACM* **2**, 7 (July 1959), 30–32], and it became known as *shellsort*. Table 3 illustrates the general idea behind the method: First we divide the $16$ records into $8$ groups of two each, namely $(R_1, R_9), (R_2, R_{10}), \ldots, (R_8, R_{16})$. Sorting each group of records separately takes us to the second line of Table 3; this is called the "first pass." Notice that $\mathtt{154}$ has changed places with $\mathtt{512}$; $\mathtt{908}$ and $\mathtt{897}$ have both jumped to the right. Now we divide the records into $4$ groups of four each, namely $(R_1, R_5, R_9, R_{13}), \ldots, (R_4, R_8, R_{12}, R_{16})$, and again each group is sorted separately; this "second pass" takes us to line 3. A third pass sorts two groups of eight records, then a fourth pass completes the job by sorting all $16$ records. Each of the intermediate sorting processes involves either a comparatively short file or a file that is comparatively well ordered, so straight insertion can be used

<!-- [Vol. 3 | Book Page 84 | PDF Page 95] -->
![Table 3. Shellsort with increments 8, 4, 2, 1](../../assets/vol3/table_5_2_1_3.png)

for each sorting operation. In this way the records tend to converge quickly to their final destinations.

Shellsort is also known as the "diminishing increment sort," since each pass is defined by an increment $h$ such that we sort the records that are $h$ units apart. The sequence of increments $8, 4, 2, 1$ is not sacred; indeed, *any* sequence $h_{t-1}, h_{t-2}, \ldots, h_0$ can be used, so long as the last increment $h_0$ equals $1$. For example, Table 4 shows the same data sorted with increments $7, 5, 3, 1$. Some sequences are much better than others; we will discuss the choice of increments later.

**Algorithm D** (*Shellsort*). Records $R_1, \ldots, R_N$ are rearranged in place; after sorting is complete, their keys will be in order, $K_1 \le \cdots \le K_N$. An auxiliary sequence of increments $h_{t-1}, h_{t-2}, \ldots, h_0$ is used to control the sorting process, where $h_0 = 1$; proper choice of these increments can significantly decrease the sorting time. This algorithm reduces to Algorithm S when $t = 1$.

- **D1.** [Loop on $s$.] Perform step D2 for $s = t - 1, t - 2, \ldots, 0$; then terminate the algorithm.
- **D2.** [Loop on $j$.] Set $h \leftarrow h_s$, and perform steps D3 through D6 for $h < j \le N$. (We will use a straight insertion method to sort elements that are $h$ positions apart, so that $K_i \le K_{i+h}$ for $1 \le i \le N - h$. Steps D3 through D6 are essentially the same as steps S2 through S5, respectively, in Algorithm S.)
- **D3.** [Set up $i, K, R$.] Set $i \leftarrow j - h$, $K \leftarrow K_j$, $R \leftarrow R_j$.
- **D4.** [Compare $K : K_i$.] If $K \ge K_i$, go to step D6.
- **D5.** [Move $R_i$, decrease $i$.] Set $R_{i+h} \leftarrow R_i$, then $i \leftarrow i - h$. If $i > 0$, go back to step D4.
- **D6.** [$R$ into $R_{i+h}$.] Set $R_{i+h} \leftarrow R$. $\blacksquare$

The corresponding `MIX` program is not much longer than our program for straight insertion. Lines 08–19 of the following code are a direct translation of Program S into the more general framework of Algorithm D.

**Program D** (*Shellsort*). We assume that the increments are stored in an auxiliary table, with $h_s$ in location $\texttt{H} + s$; all increments are less than $N$. Register

<!-- [Vol. 3 | Book Page 85 | PDF Page 96] -->
![Table 4. Shellsort with increments 7, 5, 3, 1](../../assets/vol3/table_5_2_1_4.png)

assignments: $\text{rI1} \equiv j - N$; $\text{rI2} \equiv i$; $\text{rA} \equiv R \equiv K$; $\text{rI3} \equiv s$; $\text{rI4} \equiv h$. Note that this program modifies itself, in order to obtain efficient execution of the inner loop.

$$\begin{array}{rllcll}
01 & \texttt{START} & \texttt{ENT3 T-1} & 1 & \underline{\text{D1. Loop on } s.}\ s \leftarrow t - 1. \\
02 & \texttt{1H} & \texttt{LD4 \ H,3} & T & \underline{\text{D2. Loop on } j.}\ h \leftarrow h_s. \\
03 & & \texttt{ENT1 INPUT,4} & T & \text{Modify the addresses of three} \\
04 & & \texttt{ST1 \ 5F(0:2)} & T & \quad\text{instructions in the main loop.} \\
05 & & \texttt{ST1 \ 6F(0:2)} & T & \\
06 & & \texttt{ENN1 -N,4} & T & \text{rI1} \leftarrow N - h. \\
07 & & \texttt{ST1 \ 3F(0:2)} & T & \\
08 & & \texttt{ENT1 1-N,4} & T & j \leftarrow h + 1. \\
09 & \texttt{2H} & \texttt{LDA \ INPUT+N,1} & NT - S & \underline{\text{D3. Set up } i, K, R.} \\
10 & \texttt{3H} & \texttt{ENT2 N-H,1} & NT - S & i \leftarrow j - h.\qquad\quad \text{[Instruction modified]} \\
11 & \texttt{4H} & \texttt{CMPA INPUT,2} & B + NT - S - A & \underline{\text{D4. Compare } K : K_i.} \\
12 & & \texttt{JGE \ 6F} & B + NT - S - A & \text{To D6 if } K \ge K_i. \\
13 & & \texttt{LDX \ INPUT,2} & B & \underline{\text{D5. Move } R_i\text{, decrease } i.} \\
14 & \texttt{5H} & \texttt{STX \ INPUT+H,2} & B & R_{i+h} \leftarrow R_i.\quad\ \ \text{[Instruction modified]} \\
15 & & \texttt{DEC2 0,4} & B & i \leftarrow i - h. \\
16 & & \texttt{J2P \ 4B} & B & \text{To D4 if } i > 0. \\
17 & \texttt{6H} & \texttt{STA \ INPUT+H,2} & NT - S & \underline{\text{D6. } R\text{ into } R_{i+h}.}\ \text{[Instruction modified]} \\
18 & \texttt{7H} & \texttt{INC1 1} & NT - S & j \leftarrow j + 1. \\
19 & & \texttt{J1NP 2B} & NT - S & \text{To D3 if } j \le N. \\
20 & & \texttt{DEC3 1} & T & \\
21 & & \texttt{J3NN 1B} & T & t > s \ge 0. \quad \blacksquare
\end{array}$$

**\*Analysis of shellsort.** In order to choose a good sequence of increments $h_{t-1}, \ldots, h_0$ for use in Algorithm D, we need to analyze the running time as a function of those increments. This leads to some fascinating mathematical problems, not yet completely resolved; nobody has been able to determine the best possible sequence of increments for large values of $N$. Yet a good many interesting facts are known about the behavior of shellsort, and we will summarize them here; details appear in the exercises below. [Readers who are not mathematically inclined should skim over the next few pages, continuing with the discussion of list insertion following (12).]

<!-- [Vol. 3 | Book Page 86 | PDF Page 97] -->
The frequency counts shown with Program D indicate that five factors determine the execution time: the size of the file, $N$; the number of passes (that is, the number of increments), $T = t$; the sum of the increments,
$$S = h_0 + \cdots + h_{t-1};$$
the number of comparisons, $B + NT - S - A$; and the number of moves, $B$. As in the analysis of Program S, $A$ is essentially the number of left-to-right minima encountered in the intermediate sorting operations, and $B$ is the number of inversions in the subfiles. The factor that governs the running time is $B$, so we shall devote most of our attention to it. For purposes of analysis we shall assume that the keys are distinct and initially in random order.

Let us call the operation of step D2 "$h$-sorting," so that shellsort consists of $h_{t-1}$-sorting, followed by $h_{t-2}$-sorting, $\ldots$, followed by $h_0$-sorting. A file in which $K_i \le K_{i+h}$ for $1 \le i \le N - h$ will be called "$h$-ordered."

Consider first the simplest generalization of straight insertion, when there are just two increments, $h_1 = 2$ and $h_0 = 1$. In this case the second pass begins with a $2$-ordered sequence of keys, $K_1 K_2 \ldots K_N$. It is easy to see that the number of permutations $a_1 a_2 \ldots a_n$ of $\{1, 2, \ldots, n\}$ having $a_i \le a_{i+2}$ for $1 \le i \le n - 2$ is
$$\binom{n}{\lfloor n/2 \rfloor},$$
since we obtain exactly one $2$-ordered permutation for each choice of $\lfloor n/2 \rfloor$ elements to put in the even-numbered positions $a_2 a_4 \ldots$, while the remaining $\lceil n/2 \rceil$ elements occupy the odd-numbered positions. Each $2$-ordered permutation is equally likely after a random file has been $2$-sorted. What is the average number of inversions among all such permutations?

Let $A_n$ be the total number of inversions among all $2$-ordered permutations of $\{1, 2, \ldots, n\}$. Clearly $A_1 = 0$, $A_2 = 1$, $A_3 = 2$; and by considering the six cases
$$\begin{array}{cccccc}
1\,3\,2\,4 & 1\,2\,3\,4 & 1\,2\,4\,3 & 2\,1\,3\,4 & 2\,1\,4\,3 & 3\,1\,4\,2
\end{array}$$
we find that $A_4 = 1 + 0 + 1 + 1 + 2 + 3 = 8$. One way to investigate $A_n$ in general is to consider the "lattice diagram" illustrated in Fig. 11 for $n = 15$. A $2$-ordered permutation of $\{1, 2, \ldots, n\}$ can be represented as a path from the upper left corner point $(0, 0)$ to the lower right corner point $(\lceil n/2 \rceil, \lfloor n/2 \rfloor)$, if we make the $k$th step of the path go downwards or to the right, respectively, according as $k$ appears in an odd or an even position in the permutation. This rule defines a one-to-one correspondence between $2$-ordered permutations and $n$-step paths from corner to corner of the lattice diagram; for example, the path shown by the heavy line in Fig. 11 corresponds to the permutation
$$2\ \,1\ \,3\ \,4\ \,6\ \,5\ \,7\ \,10\ \,8\ \,11\ \,9\ \,12\ \,14\ \,13\ \,15. \tag{1}$$
Furthermore, we can attach "weights" to the vertical lines of the path, as Fig. 11 shows; a line from $(i, j)$ to $(i + 1, j)$ gets weight $|i - j|$. A little study will convince the reader that the sum of these weights along each path is equal to the number of inversions of the corresponding permutation; this sum also equals the number

<!-- [Vol. 3 | Book Page 87 | PDF Page 98] -->
![Fig. 11. Correspondence between 2-ordering and paths in a lattice. Italicized numbers are weights that yield the number of inversions in the 2-ordered permutation.](../../assets/vol3/fig_5_2_1_11.png)

of shaded squares between the given path and the staircase path indicated by heavy dots in the figure. (See exercise 12.) Thus, for example, (1) has $1 + 0 + 1 + 0 + 1 + 2 + 1 + 0 = 6$ inversions.

When $a \le a'$ and $b \le b'$, the number of relevant paths from $(a, b)$ to $(a', b')$ is the number of ways to mix $a' - a$ vertical lines with $b' - b$ horizontal lines, namely
$$\binom{a' - a + b' - b}{a' - a};$$
hence the number of permutations whose corresponding path traverses the vertical line segment from $(i, j)$ to $(i + 1, j)$ is
$$\binom{i + j}{i} \binom{n - i - j - 1}{\lfloor n/2 \rfloor - j}.$$
Multiplying by the associated weight and summing over all segments gives
$$\begin{aligned}
A_{2n} &= \sum_{\substack{0 \le i \le n \\ 0 \le j \le n}} |i - j| \binom{i + j}{i} \binom{2n - i - j - 1}{n - j}; \\
A_{2n+1} &= \sum_{\substack{0 \le i \le n \\ 0 \le j \le n}} |i - j| \binom{i + j}{i} \binom{2n - i - j}{n - j}.
\end{aligned} \tag{2}$$
The absolute value signs in these sums make the calculations somewhat tricky, but exercise 14 shows that $A_n$ has the surprisingly simple form $\lfloor n/2 \rfloor 2^{n-2}$. Hence

<!-- [Vol. 3 | Book Page 88 | PDF Page 99] -->
the average number of inversions in a random $2$-ordered permutation is
$$\lfloor n/2 \rfloor 2^{n-2} \bigg/ \binom{n}{\lfloor n/2 \rfloor};$$
by Stirling's approximation this is asymptotically $\sqrt{\pi/128}\,n^{3/2} \approx 0.15n^{3/2}$. The maximum number of inversions is easily seen to be
$$\binom{\lfloor n/2 \rfloor + 1}{2} \approx \frac{1}{8}n^2.$$

It is instructive to study the distribution of inversions more carefully, by examining the generating functions
$$\begin{aligned}
h_1(z) &= 1, \\
h_2(z) &= 1 + z, \\
h_3(z) &= 1 + 2z, \\
h_4(z) &= 1 + 3z + z^2 + z^3, \qquad \ldots,
\end{aligned} \tag{3}$$
as in exercise 15. In this way we find that the standard deviation is also proportional to $n^{3/2}$, so the distribution is not extremely stable about the mean.

Now let us consider the general two-pass case of Algorithm D, when the increments are $h$ and $1$:

**Theorem H.** *The average number of inversions in an $h$-ordered permutation of $\{1, 2, \ldots, n\}$ is*
$$f(n, h) = \frac{2^{2q-1} q!\,q!}{(2q + 1)!}\left(\binom{h}{2} q(q + 1) + \binom{r}{2}(q + 1) - \frac{1}{2}\binom{h - r}{2} q\right), \tag{4}$$
*where $q = \lfloor n/h \rfloor$ and $r = n \bmod h$.*

This theorem is due to Douglas H. Hunt [Bachelor's thesis, Princeton University (April 1967)]. Note that when $h \ge n$ the formula correctly gives $f(n, h) = \frac{1}{2}\binom{n}{2}$.

*Proof.* An $h$-ordered permutation contains $r$ sorted subsequences of length $q + 1$, and $h - r$ of length $q$. Each inversion comes from a pair of distinct subsequences, and a given pair of distinct subsequences in a random $h$-ordered permutation defines a random $2$-ordered permutation. The average number of inversions is therefore the sum of the average number of inversions between each pair of distinct subsequences, namely
$$\binom{r}{2} \frac{A_{2q+2}}{\dbinom{2q + 2}{q + 1}} + r(h - r) \frac{A_{2q+1}}{\dbinom{2q + 1}{q}} + \binom{h - r}{2} \frac{A_{2q}}{\dbinom{2q}{q}} = f(n, h). \quad \blacksquare$$

**Corollary.** *If the sequence of increments $h_{t-1}, \ldots, h_1, h_0$ satisfies the condition*
$$h_{s+1} \bmod h_s = 0, \qquad \text{for} \qquad t - 1 > s \ge 0, \tag{5}$$

<!-- [Vol. 3 | Book Page 89 | PDF Page 100] -->
![Fig. 12. The average number, f(n, h), of inversions in an h-ordered file of n elements, shown for n = 64.](../../assets/vol3/fig_5_2_1_12.png)

*then the average number of move operations in Algorithm D is*
$$\sum_{t > s \ge 0} \bigl(r_s f(q_s + 1, h_{s+1}/h_s) + (h_s - r_s) f(q_s, h_{s+1}/h_s)\bigr), \tag{6}$$
*where $r_s = N \bmod h_s$, $q_s = \lfloor N/h_s \rfloor$, $h_t = N h_{t-1}$, and $f$ is defined in (4).*

*Proof.* The process of $h_s$-sorting consists of a straight insertion sort on $r_s$ $(h_{s+1}/h_s)$-ordered subfiles of length $q_s + 1$, and on $(h_s - r_s)$ such subfiles of length $q_s$. The divisibility condition implies that each of these subfiles is a random $(h_{s+1}/h_s)$-ordered permutation, in the sense that each $(h_{s+1}/h_s)$-ordered permutation is equally likely, since we are assuming that the original input was a random permutation of distinct elements. $\blacksquare$

Condition (5) in this corollary is always satisfied for *two-pass* shellsorts, when the increments are $h$ and $1$. If $q = \lfloor N/h \rfloor$ and $r = N \bmod h$, the quantity $B$ in Program D will have an average value of
$$r f(q + 1, N) + (h - r) f(q, N) + f(N, h) = \frac{r}{2}\binom{q + 1}{2} + \frac{h - r}{2}\binom{q}{2} + f(N, h).$$
To a first approximation, the function $f(n, h)$ equals $(\sqrt{\pi}/8) n^{3/2} h^{1/2}$; we can, for example, compare it to the smooth curve in Fig. 12 when $n = 64$. Hence the running time for a two-pass Program D is approximately proportional to
$$2N^2 / h + \sqrt{\pi N^3 h}.$$
The best choice of $h$ is therefore approximately $\sqrt[3]{16N/\pi} \approx 1.72\sqrt[3]{N}$; and with this choice of $h$ we get an average running time proportional to $N^{5/3}$.

<!-- [Vol. 3 | Book Page 90 | PDF Page 101] -->
Thus we can make a substantial improvement over straight insertion, from $O(N^2)$ to $O(N^{1.667})$, just by using shellsort with two increments. Clearly we can do even better when more increments are used. Exercise 18 discusses the optimum choice of $h_{t-1}, \ldots, h_0$ when $t$ is fixed and when the $h$'s are constrained by the divisibility condition; the running time decreases to $O(N^{1.5+\epsilon/2})$, where $\epsilon = 1/(2^t - 1)$, for large $N$. We cannot break the $N^{1.5}$ barrier by using the formulas above, since the last pass always contributes
$$f(N, h_1) \approx (\sqrt{\pi}/8) N^{3/2} h_1^{1/2}$$
inversions to the sum.

But our intuition tells us that we can do even better when the increments $h_t, \ldots, h_1$ do *not* satisfy the divisibility condition (5). For example, $8$-sorting followed by $4$-sorting followed by $2$-sorting does not allow any interaction between keys in even and odd positions; therefore the final $1$-sorting pass is inevitably faced with $\Theta(N^{3/2})$ inversions, on the average. By contrast, $7$-sorting followed by $5$-sorting followed by $3$-sorting jumbles things up in such a way that the final $1$-sorting pass cannot encounter more than $2N$ inversions! (See exercise 26.) Indeed, an astonishing phenomenon occurs:

**Theorem K.** *If a $k$-ordered file is $h$-sorted, it remains $k$-ordered.*

Thus a file that is first $7$-sorted, then $5$-sorted, becomes both $7$-ordered and $5$-ordered. And if we $3$-sort it, the result is ordered by $7$s, $5$s, and $3$s. Examples of this remarkable property can be seen in Table 4 on page 85.

*Proof.* Exercise 20 shows that Theorem K is a consequence of the following fact:

**Lemma L.** *Let $m, n, r$ be nonnegative integers, and let $(x_1, \ldots, x_{m+r})$ and $(y_1, \ldots, y_{n+r})$ be any sequences of numbers such that*
$$y_1 \le x_{m+1}, \qquad y_2 \le x_{m+2}, \qquad \ldots, \qquad y_r \le x_{m+r}. \tag{7}$$
*If the $x$'s and $y$'s are sorted independently, so that $x_1 \le \cdots \le x_{m+r}$ and $y_1 \le \cdots \le y_{n+r}$, the relations (7) will still be valid.*

*Proof.* All but $m$ of the $x$'s are known to dominate (that is, to be greater than or equal to) some $y$, where distinct $x$'s dominate distinct $y$'s. Let $1 \le j \le r$. Since $x_{m+j}$ after sorting dominates $m + j$ of the $x$'s, it dominates at least $j$ of the $y$'s; therefore it dominates the *smallest* $j$ of the $y$'s; hence $x_{m+j} \ge y_j$ after sorting. $\blacksquare\quad\blacksquare$

Theorem K suggests that it is desirable to sort with relatively prime increments, but it does not lead directly to exact estimates of the number of moves made in Algorithm D. Moreover, the number of permutations of $\{1, 2, \ldots, n\}$ that are both $h$-ordered and $k$-ordered is not always a divisor of $n!$, so we can see that Theorem K does not tell the whole story; some $k$- and $h$-ordered files are obtained more often than others after $k$- and $h$-sorting. Therefore the average-case analysis of Algorithm D for general increments $h_{t-1}, \ldots, h_0$ has baffled everyone so far when $t > 3$. There is not even an obvious way to find the *worst*

<!-- [Vol. 3 | Book Page 91 | PDF Page 102] -->
case, when $N$ and $(h_{t-1}, \ldots, h_0)$ are given. We can, however, derive several facts about the approximate maximum running time when the increments have certain forms:

**Theorem P.** *The running time of Algorithm D is $O(N^{3/2})$, when $h_s = 2^{s+1} - 1$ for $0 \le s < t = \lfloor\lg N\rfloor$.*

*Proof.* It suffices to bound $B_s$, the number of moves in pass $s$, in such a way that $B_{t-1} + \cdots + B_0 = O(N^{3/2})$. During the first $t/2$ passes, for $t > s \ge t/2$, we may use the obvious bound $B_s = O\bigl(h_s(N/h_s)^2\bigr)$; and for subsequent passes we may use the result of exercise 23, $B_s = O(N h_{s+2} h_{s+1} / h_s)$. Consequently $B_{t-1} + \cdots + B_0 = O\bigl(N(2 + 2^2 + \cdots + 2^{t/2} + 2^{t/2} + \cdots + 2)\bigr) = O(N^{3/2})$. $\blacksquare$

This theorem is due to A. A. Papernov and G. V. Stasevich, *Problemy Peredachi Informatsii* **1**, 3 (1965), 81–98. It gives an upper bound on the *worst case* running time of the algorithm, not merely a bound on the *average* running time. The result is not trivial since the maximum running time when the $h$'s satisfy the divisibility constraint (5) is of order $N^2$; and exercise 24 shows that the exponent $3/2$ cannot be lowered.

An interesting improvement of Theorem P was discovered by Vaughan Pratt in 1969: *If the increments are chosen to be the set of all numbers of the form $2^p 3^q$ that are less than $N$, the running time of Algorithm D is of order $N(\log N)^2$.* In this case we can also make several important simplifications to the algorithm; see exercises 30 and 31. However, even with these simplifications, Pratt's method requires a substantial overhead because it makes quite a few passes over the data. Therefore his increments don't actually sort faster than those of Theorem P in practice, unless $N$ is astronomically large. The best sequences for real-world $N$ appear to satisfy $h_s \approx \rho^s$, where the ratio $\rho \approx h_{s+1}/h_s$ is roughly independent of $s$ but may depend on $N$.

We have observed that it is unwise to choose increments in such a way that each is a divisor of all its predecessors; but we should not conclude that the best increments are relatively prime to all of their predecessors. Indeed, every element of a file that is $gh$-sorted and $gk$-sorted with $h \perp k$ has at most $\frac{1}{2}(h - 1)(k - 1)$ inversions when we are $g$-sorting. (See exercise 21.) Pratt's sequence $\{2^p 3^q\}$ wins as $N \to \infty$ by exploiting this fact, but it grows too slowly for practical use.

Janet Incerpi and Robert Sedgewick [*J. Comp. Syst. Sci.* **31** (1985), 210–224; see also *Lecture Notes in Comp. Sci.* **1136** (1996), 1–11] have found a way to have the best of both worlds, by showing how to construct a sequence of increments for which $h_s \approx \rho^s$ yet each increment is the gcd of two of its predecessors. Given any number $\rho > 1$, they start by defining a *base sequence* $a_1, a_2, \ldots$, where $a_k$ is the least integer $\ge \rho^k$ such that $a_j \perp a_k$ for $1 \le j < k$. If $\rho = 2.5$, for example, the base sequence is
$$a_1, a_2, a_3, \ldots = 3, 7, 16, 41, 101, 247, 613, 1529, 3821, 9539, \ldots\,.$$
Now they define the increments by setting $h_0 = 1$ and
$$h_s = h_{s-r} a_r \qquad \text{for } \binom{r}{2} < s \le \binom{r + 1}{2}. \tag{8}$$

<!-- [Vol. 3 | Book Page 92 | PDF Page 103] -->
Thus the sequence of increments starts
$$1;\ a_1;\ a_2, a_1 a_2;\ a_1 a_3, a_2 a_3, a_1 a_2 a_3;\ \ldots\,.$$
For example, when $\rho = 2.5$ we get
$$1, 3, 7, 21, 48, 112, 336, 861, 1968, 4592, 13776, 33936, 86961, 198768, \ldots\,.$$
The crucial point is that we can turn recurrence (8) around:
$$h_s = h_{r+s}/a_r = h_{\binom{r}{2}} / a_{\binom{r}{2}-s} \qquad \text{for } \binom{r - 1}{2} \le s \le \binom{r}{2}. \tag{9}$$
Therefore, by the argument in the previous paragraph, the number of inversions per element when we are $h_0$-sorting, $h_1$-sorting, $\ldots$ is at most
$$b(a_2, a_1);\, b(a_3, a_2), b(a_3, a_1);\, b(a_4, a_3), b(a_4, a_2), b(a_4, a_1);\, \ldots \tag{10}$$
where $b(h, k) = \frac{1}{2}(h - 1)(k - 1)$. If $\rho^{t-1} \le N < \rho^t$, the total number $B$ of moves is at most $N$ times the sum of the first $t$ elements of this sequence. Therefore (see exercise 41) we can prove that the worst case running time is much better than order $N^{1.5}$:

**Theorem I.** *The running time for Algorithm D is $O(N e^{c\sqrt{\ln n}}\,)$ when the increments $h_s$ are defined by (8). Here $c = \sqrt{8\ln \rho}$ and the constant implied by $O$ depends on $\rho$.* $\blacksquare$

This asymptotic upper bound is not especially important as $N \to \infty$, because Pratt's sequence does better. The main point of Theorem I is that a sequence of increments with the practical growth rate $h_s \approx \rho^s$ can have a running time that is guaranteed to be $O(N^{1+\epsilon})$ for arbitrarily small $\epsilon > 0$, when any value $\rho > 1$ is given.

Let's consider practical sizes of $N$ more carefully by looking at the *total* running time of Program D, namely $(9B + 10NT + 13T - 10S - 3A + 1)u$. Table 5 shows the average running time for various sequences of increments when $N = 8$. For this small value of $N$, bookkeeping operations are the most significant part of the cost, and the best results are obtained when $t = 1$; hence for $N = 8$ we are better off using simple straight insertion. (The average running time of Program S when $N = 8$ is only $191.85u$.) Curiously, the best two-pass algorithm occurs when $h_1 = 6$, since a large value of $S$ is more important here than a small value of $B$. Similarly, the three increments $3\ \,2\ \,1$ minimize the average number of moves, but they do not lead to the best three-pass sequence. It may be of interest to record here some "worst case" permutations that maximize the number of moves, since the general construction of such permutations is still unknown:
$$\begin{aligned}
h_2 &= 5, & h_1 &= 3, & h_0 &= 1\text{:} & 8\ \,5\ \,2\ \,6\ \,3\ \,7\ \,4\ \,1 & \qquad (\text{$19$ moves}) \\
h_2 &= 3, & h_1 &= 2, & h_0 &= 1\text{:} & 8\ \,3\ \,5\ \,7\ \,2\ \,4\ \,6\ \,1 & \qquad (\text{$17$ moves})
\end{aligned}$$

<!-- [Vol. 3 | Book Page 93 | PDF Page 104] -->
**Table 5**
ANALYSIS OF ALGORITHM D WHEN $N = 8$

$$\begin{array}{rrcrrl}
\hline
\text{Increments} & A_{\text{ave}} & B_{\text{ave}} & S & T & \text{\texttt{MIX} time} \\
\hline
1 & 1.718 & 14.000 & 1 & 1 & 204.85u \\
2\ \,1 & 2.667 & \phantom{0}9.657 & 3 & 2 & 235.91u \\
3\ \,1 & 2.917 & \phantom{0}9.100 & 4 & 2 & 220.15u \\
4\ \,1 & 3.083 & 10.000 & 5 & 2 & 217.75u \\
5\ \,1 & 2.601 & 10.000 & 6 & 2 & 209.20u \\
6\ \,1 & 2.135 & 10.667 & 7 & 2 & 206.60u \\
7\ \,1 & 1.718 & 12.000 & 8 & 2 & 209.85u \\
4\ \,2\ \,1 & 3.500 & \phantom{0}8.324 & 7 & 3 & 274.42u \\
5\ \,3\ \,1 & 3.301 & \phantom{0}8.167 & 9 & 3 & 253.60u \\
3\ \,2\ \,1 & 3.320 & \phantom{0}7.829 & 6 & 3 & 280.50u \\
\hline
\end{array}$$

As $N$ grows larger we have a slightly different picture. Table 6 shows the approximate number of moves for various sequences of increments when $N = 1000$. The first few entries satisfy the divisibility constraints (5), so that formula (6) and exercise 19 can be used; empirical tests were used to get approximate average values for the other cases. Ten thousand random files of $1000$ elements were generated, and they each were sorted with each of the sequences of increments. The standard deviation of the number of left-to-right minima $A$ was usually about $15$; the standard deviation of the number of moves $B$ was usually about $300$.

Some patterns are evident in this data, but the behavior of Algorithm D still remains very obscure. Shell originally suggested using the increments $\lfloor N/2 \rfloor$, $\lfloor N/4 \rfloor$, $\lfloor N/8 \rfloor$, $\ldots$, but this is undesirable when the binary representation of $N$ contains a long string of zeros. Lazarus and Frank [*CACM* **3** (1960), 20–22] suggested using essentially the same sequence, but adding $1$ when necessary, to make all increments odd. Hibbard [*CACM* **6** (1963), 206–213] suggested using increments of the form $2^k - 1$; Papernov and Stasevich suggested the form $2^k + 1$. Other natural sequences investigated in Table 6 involve the numbers $(2^k - (-1)^k)/3$ and $(3^k - 1)/2$, as well as Fibonacci numbers and the Incerpi–Sedgewick sequences (8) for $\rho = 2.5$ and $\rho = 2$. Pratt-like sequences $\{5^p 11^q\}$ and $\{7^p 13^q\}$ are also shown, because they retain the asymptotic $O\bigl(N(\log N)^2\bigr)$ behavior but have lower overhead costs for small $N$. The final examples in Table 6 come from another sequence devised by Sedgewick, based on slightly different heuristics [*J. Algorithms* **7** (1986), 159–173]:
$$h_s = \begin{cases} 9 \cdot 2^s - 9 \cdot 2^{s/2} + 1, & \text{if $s$ is even;} \\ 8 \cdot 2^s - 6 \cdot 2^{(s+1)/2} + 1, & \text{if $s$ is odd.} \end{cases} \tag{11}$$
When these increments $(h_0, h_1, h_2, \ldots) = (1, 5, 19, 41, 109, 209, \ldots)$ are used, Sedgewick proved that the worst-case running time is $O(N^{4/3})$.

The minimum number of moves, about $6750$, was observed for increments of the form $2^k + 1$, and also in the Incerpi–Sedgewick sequence for $\rho = 2$. But it is important to realize that the number of moves is not the only consideration,

<!-- [Vol. 3 | Book Page 94 | PDF Page 105] -->
**Table 6**
APPROXIMATE BEHAVIOR OF ALGORITHM D WHEN $N = 1000$

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\quad}rrr}
\hline
\multicolumn{13}{c}{\text{Increments}} & A_{\text{ave}} & B_{\text{ave}} & T \\
\hline
& & & & & & & & & & & & 1 & 6 & 249750 & 1 \\
& & & & & & & & & & & 17 & 1 & 65 & 41667 & 2 \\
& & & & & & & & & & 60 & 6 & 1 & 158 & 26361 & 3 \\
& & & & & & & & & 140 & 20 & 4 & 1 & 262 & 21913 & 4 \\
& & & & & & & & 256 & 64 & 16 & 4 & 1 & 362 & 20459 & 5 \\
& & & & & & & 576 & 192 & 48 & 16 & 4 & 1 & 419 & 20088 & 6 \\
& & & & & & 729 & 243 & 81 & 27 & 9 & 3 & 1 & 378 & 18533 & 7 \\
& & & 512 & 256 & 128 & 64 & 32 & 16 & 8 & 4 & 2 & 1 & 493 & 16435 & 10 \\
& & & & 500 & 250 & 125 & 62 & 31 & 15 & 7 & 3 & 1 & 516 & 7655 & 9 \\
& & & & 501 & 251 & 125 & 63 & 31 & 15 & 7 & 3 & 1 & 558 & 7370 & 9 \\
& & & & 511 & 255 & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 559 & 7200 & 9 \\
& & & & & 255 & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 436 & 7445 & 8 \\
& & & & & & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 299 & 8170 & 7 \\
& & & & & & & 63 & 31 & 15 & 7 & 3 & 1 & 190 & 9860 & 6 \\
& & & & & & & & 31 & 15 & 7 & 3 & 1 & 114 & 13615 & 5 \\
& & & 513 & 257 & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 561 & 6745 & 10 \\
& & & & 257 & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 440 & 6995 & 9 \\
& & & & & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 304 & 7700 & 8 \\
& & & & & & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 197 & 9300 & 7 \\
& & & & & & & 33 & 17 & 9 & 5 & 3 & 1 & 122 & 12695 & 6 \\
& & & 683 & 341 & 171 & 85 & 43 & 21 & 11 & 5 & 3 & 1 & 511 & 7365 & 10 \\
& & & & 341 & 171 & 85 & 43 & 21 & 11 & 5 & 3 & 1 & 490 & 7490 & 9 \\
& & & & & & & 255 & 63 & 15 & 7 & 3 & 1 & 373 & 8620 & 6 \\
& & & & & & & 257 & 65 & 17 & 5 & 3 & 1 & 375 & 8990 & 6 \\
& & & & & & & 341 & 85 & 21 & 5 & 3 & 1 & 410 & 9345 & 6 \\
377 & 233 & 144 & 89 & 55 & 34 & 21 & 13 & 8 & 5 & 3 & 2 & 1 & 518 & 7400 & 13 \\
& 233 & 144 & 89 & 55 & 34 & 21 & 13 & 8 & 5 & 3 & 2 & 1 & 432 & 7610 & 12 \\
& & & & & & 377 & 144 & 55 & 21 & 8 & 3 & 1 & 456 & 8795 & 7 \\
& & & & & & 365 & 122 & 41 & 14 & 5 & 2 & 1 & 440 & 8085 & 7 \\
& & & & & & & 364 & 121 & 40 & 13 & 4 & 1 & 437 & 8900 & 6 \\
& & & & & & & & 121 & 40 & 13 & 4 & 1 & 268 & 9790 & 5 \\
& & & & & & 336 & 112 & 48 & 21 & 7 & 3 & 1 & 432 & 7840 & 7 \\
& & & & 306 & 170 & 90 & 45 & 18 & 10 & 5 & 2 & 1 & 465 & 6755 & 9 \\
& & & & & & & 169 & 91 & 49 & 13 & 7 & 1 & 349 & 8698 & 6 \\
& & & & & 275 & 125 & 121 & 55 & 25 & 11 & 5 & 1 & 446 & 6788 & 8 \\
& & & & & 929 & 505 & 209 & 109 & 41 & 19 & 5 & 1 & 512 & 7725 & 8 \\
& & & & & & 505 & 209 & 109 & 41 & 19 & 5 & 1 & 519 & 7790 & 7 \\
& & & & & & & 209 & 109 & 41 & 19 & 5 & 1 & 382 & 8165 & 6 \\
\hline
\end{array}$$

even though it dominates the asymptotic running time. Since Program D takes $9B + 10NT + \cdots$ units of time, we see that saving one pass is about as desirable as saving $\frac{10}{9}N$ moves; when $N = 1000$ we are willing to add $1111$ moves if we can save one pass. Therefore it seems unwise to start with $h_{t-1}$ greater than, say, $\frac{1}{3}N$, since a large increment will not decrease the subsequent number of moves enough to justify the first pass.

<!-- [Vol. 3 | Book Page 95 | PDF Page 106] -->
Extensive empirical tests conducted by M. A. Weiss [*Comp. J.* **34** (1991), 88–91] suggest strongly that the average number of moves performed by Algorithm D with increments $2^k - 1, \ldots, 15, 7, 3, 1$ is approximately proportional to $N^{5/4}$. More precisely, Weiss found that $B_{\text{ave}} \approx 1.55 N^{5/4} - 4.48 N + O(N^{3/4})$ for $100 \le N \le 12000000$ when these increments are used; the empirical standard deviation was approximately $.065 N^{5/4}$. He also discovered that Sedgewick's sequence (11) gives asymptotically better performance, $B_{\text{ave}} \approx 0.43 N^{7/6} + 18.5 N + O(N^{5/6})$. Surprisingly, the standard deviation for this sequence of increments appears to be quite small, approximately of order $N^{3/4}$.

Table 7 shows typical breakdowns of moves per pass obtained in three random experiments, using increments of the forms $2^k - 1$, $2^k + 1$, and (11). The same file of numbers was used in each case. The total number of moves, $\sum_s B_s$, comes to $346152$, $329532$, $248788$ in the three cases, so sequence (11) is clearly superior in this example.

**Table 7**
MOVES PER PASS: EXPERIMENTS WITH $N = 20000$

$$\begin{array}{rr@{\qquad\qquad}rr@{\qquad\qquad}rr}
\hline
h_s & B_s & h_s & B_s & h_s & B_s \\
\hline
4095 & 19458 & 4097 & 19459 & 3905 & 20714 \\
2047 & 15201 & 2049 & 14852 & 2161 & 13428 \\
1023 & 16363 & 1025 & 15966 & 929 & 18206 \\
511 & 18867 & 513 & 18434 & 505 & 16444 \\
255 & 23232 & 257 & 22746 & 209 & 21405 \\
127 & 28034 & 129 & 27595 & 109 & 19605 \\
63 & 33606 & 65 & 34528 & 41 & 26604 \\
31 & 40350 & 33 & 45497 & 19 & 23441 \\
15 & 66037 & 17 & 48717 & 5 & 38941 \\
7 & 43915 & 9 & 38560 & 1 & 50000 \\
3 & 24191 & 5 & 20271 & & \\
1 & 16898 & 3 & 9448 & & \\
& & 1 & 13459 & & \\
\hline
\end{array}$$

Although Algorithm D is gradually becoming better understood, more than three decades of research have failed to turn up any grounds for making strong assertions about what sequences of increments make it work best. If $N$ is less than $1000$, a simple rule such as
$$\text{\emph{Let $h_0 = 1$, $h_{s+1} = 3h_s + 1$, and stop with $h_{t-1}$ when $3h_t \ge N$}} \tag{12}$$
seems to be about as good as any other. For larger values of $N$, Sedgewick's sequence (11) can be recommended, again stopping with $h_{t-1}$ when $3h_t \ge N$.

Exercise 43 explains how to remove the test "$i > 0$" from step D5. This change will make Program D run about $10\%$ faster.

**List insertion.** Let us now leave shellsort and consider other types of improvements over straight insertion. One of the most important general ways to improve on a given algorithm is to examine its data structures carefully, since

<!-- [Vol. 3 | Book Page 96 | PDF Page 107] -->
a reorganization of data structures to avoid unnecessary operations often leads to substantial savings. Further discussion of this general idea appears in Section 2.4, where a rather complex algorithm is studied; let us consider how it applies to a very simple algorithm like straight insertion. What is the most appropriate data structure for Algorithm S?

Straight insertion involves two basic operations:
- i) scanning an ordered file to find the largest key less than or equal to a given key; and
- ii) inserting a new record into a specified part of the ordered file.

The file is obviously a linear list, and Algorithm S handles this list by using sequential allocation (Section 2.2.2); therefore it is necessary to move roughly half of the records in order to accomplish each insertion operation. On the other hand, we know that linked allocation (Section 2.2.3) is ideally suited to insertion, since only a few links need to be changed; and the other operation, sequential scanning, is about as easy with linked allocation as with sequential allocation. Only one-way linkage is needed, since we always scan the list in the same direction. Therefore we conclude that the right data structure for straight insertion is a one-way, linked linear list. It also becomes convenient to revise Algorithm S so that the list is scanned in increasing order:

**Algorithm L** (*List insertion*). Records $R_1, \ldots, R_N$ are assumed to contain keys $K_1, \ldots, K_N$, together with link fields $L_1, \ldots, L_N$ capable of holding the numbers $0$ through $N$; there is also an additional link field $L_0$, in an artificial record $R_0$ at the beginning of the file. This algorithm sets the link fields so that the records are linked together in ascending order. Thus, if $p(1)\ldots p(N)$ is the stable permutation that makes $K_{p(1)} \le \cdots \le K_{p(N)}$, this algorithm will yield
$$L_0 = p(1); \qquad L_{p(i)} = p(i + 1), \quad \text{for } 1 \le i < N; \qquad L_{p(N)} = 0. \tag{13}$$

- **L1.** [Loop on $j$.] Set $L_0 \leftarrow N$, $L_N \leftarrow 0$. (Link $L_0$ acts as the "head" of the list, and $0$ acts as a null link; hence the list is essentially circular.) Perform steps L2 through L5 for $j = N - 1, N - 2, \ldots, 1$; then terminate the algorithm.
- **L2.** [Set up $p, q, K$.] Set $p \leftarrow L_0$, $q \leftarrow 0$, $K \leftarrow K_j$. (In the following steps we will insert $R_j$ into its proper place in the linked list, by comparing $K$ with the previous keys in ascending order. The variables $p$ and $q$ act as pointers to the current place in the list, with $p = L_q$ so that $q$ is one step behind $p$.)
- **L3.** [Compare $K : K_p$.] If $K \le K_p$, go to step L5. (We have found the desired position for record $R$, between $R_q$ and $R_p$ in the list.)
- **L4.** [Bump $p, q$.] Set $q \leftarrow p$, $p \leftarrow L_q$. If $p > 0$, go back to step L3. (If $p = 0$, $K$ is the largest key found so far; hence record $R$ belongs at the end of the list, between $R_q$ and $R_0$.)
- **L5.** [Insert into list.] Set $L_q \leftarrow j$, $L_j \leftarrow p$. $\blacksquare$

This algorithm is important not only because it is a simple sorting method, but also because it occurs frequently as part of other list-processing algorithms.

<!-- [Vol. 3 | Book Page 97 | PDF Page 108] -->
Table 8 shows the first few steps that occur when our sixteen example numbers are sorted; exercise 32 gives the final link setting.

**Table 8**
EXAMPLE OF LIST INSERTION

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\hline
j\text{:} & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
\hline
K_j\text{:} & - & \mathtt{503} & \mathtt{087} & \mathtt{512} & \mathtt{061} & \mathtt{908} & \mathtt{170} & \mathtt{897} & \mathtt{275} & \mathtt{653} & \mathtt{426} & \mathtt{154} & \mathtt{509} & \mathtt{612} & \mathtt{677} & \mathtt{765} & \mathtt{703} \\
L_j\text{:} & 16 & - & - & - & - & - & - & - & - & - & - & - & - & - & - & - & 0 \\
L_j\text{:} & 16 & - & - & - & - & - & - & - & - & - & - & - & - & - & - & 0 & 15 \\
L_j\text{:} & 14 & - & - & - & - & - & - & - & - & - & - & - & - & - & 16 & 0 & 15 \\
\multicolumn{18}{c}{\dotfill} \\
\hline
\end{array}$$

**Program L** (*List insertion*). We assume that $K_j$ is stored in $\texttt{INPUT}+j\,\texttt{(0:3)}$, and $L_j$ is stored in $\texttt{INPUT}+j\,\texttt{(4:5)}$. $\text{rI1} \equiv j$; $\text{rI2} \equiv p$; $\text{rI3} \equiv q$; $\text{rA(0:3)} \equiv K$.

$$\begin{array}{rllcll}
01 & \texttt{KEY} & \texttt{EQU \ 0:3} & & \\
02 & \texttt{LINK} & \texttt{EQU \ 4:5} & & \\
03 & \texttt{START} & \texttt{ENT1 N} & 1 & \underline{\text{L1. Loop on } j.}\ j \leftarrow N. \\
04 & & \texttt{ST1 \ INPUT(LINK)} & 1 & L_0 \leftarrow N. \\
05 & & \texttt{STZ \ INPUT+N(LINK)} & 1 & L_N \leftarrow 0. \\
06 & & \texttt{JMP \ 6F} & 1 & \text{Go to decrease } j. \\
07 & \texttt{2H} & \texttt{LD2 \ INPUT(LINK)} & N - 1 & \underline{\text{L2. Set up } p, q, K.}\ p \leftarrow L_0. \\
08 & & \texttt{ENT3 0} & N - 1 & q \leftarrow 0. \\
09 & & \texttt{LDA \ INPUT,1} & N - 1 & K \leftarrow K_j. \\
10 & \texttt{3H} & \texttt{CMPA INPUT,2(KEY)} & B + N - 1 - A & \underline{\text{L3. Compare } K : K_p.} \\
11 & & \texttt{JLE \ 5F} & B + N - 1 - A & \text{To L5 if } K \le K_p. \\
12 & \texttt{4H} & \texttt{ENT3 0,2} & B & \underline{\text{L4. Bump } p, q.}\ q \leftarrow p. \\
13 & & \texttt{LD2 \ INPUT,3(LINK)} & B & p \leftarrow L_q. \\
14 & & \texttt{J2P \ 3B} & B & \text{To L3 if } p > 0. \\
15 & \texttt{5H} & \texttt{ST1 \ INPUT,3(LINK)} & N - 1 & \underline{\text{L5. Insert into list.}}\ L_q \leftarrow j. \\
16 & & \texttt{ST2 \ INPUT,1(LINK)} & N - 1 & L_j \leftarrow p. \\
17 & \texttt{6H} & \texttt{DEC1 1} & N & \\
18 & & \texttt{J1P \ 2B} & N & N > j \ge 1. \quad \blacksquare
\end{array}$$

The running time of this program is $7B + 14N - 3A - 6$ units, where $N$ is the length of the file, $A + 1$ is the number of right-to-left maxima, and $B$ is the number of inversions in the original permutation. (See the analysis of Program S. Note that Program L does not rearrange the records in memory; this can be done as in exercise 5.2–12, at a cost of about $20N$ additional units of time.) Program S requires $(9B + 10N - 3A - 9)u$, and since $B$ is about $\frac{1}{4}N^2$, we can see that the extra memory space used for the link fields has saved about $22$ percent of the execution time. Another $22$ percent can be saved by careful programming (see exercise 33), but the running time remains proportional to $N^2$.

*To summarize what we have done so far:* We started with Algorithm S, a simple and natural sorting algorithm that does about $\frac{1}{4}N^2$ comparisons and $\frac{1}{4}N^2$ moves. We improved it in one direction by considering binary insertion, which does about $N \lg N$ comparisons and $\frac{1}{4}N^2$ moves. Changing the data

<!-- [Vol. 3 | Book Page 98 | PDF Page 109] -->
![Fig. 13. Example of Wheeler's tree insertion scheme.](../../assets/vol3/fig_5_2_1_13.png)

structure slightly with "two-way insertion" cuts the number of moves down to about $\frac{1}{8}N^2$. Shellsort cuts the number of comparisons and moves to about $N^{7/6}$, for $N$ in a practical range; as $N \to \infty$ this number can be lowered to order $N(\log N)^2$. Another way to improve on Algorithm S, using a linked data structure, gave us the list insertion method, which does about $\frac{1}{4}N^2$ comparisons, $0$ moves, and $2N$ changes of links.

Is it possible to marry the best features of these methods, reducing the number of comparisons to order $N \log N$ as in binary insertion, yet reducing the number of moves as in list insertion? The answer is yes, by going to a tree-structured arrangement. This possibility was first explored about 1957 by D. J. Wheeler, who suggested using two-way insertion until it becomes necessary to move some data; then instead of moving the data, a pointer to another area of memory is inserted, and the same technique is applied recursively to all items that are to be inserted into this new area of memory. Wheeler's original method [see A. S. Douglas, *Comp. J.* **2** (1959), 5] was a complicated combination of sequential and linked memory, with nodes of varying size; for our $16$ example numbers the tree of Fig. 13 would be formed. A similar but simpler tree-insertion scheme, using binary trees, was devised by C. M. Berners-Lee about 1958 [see *Comp. J.* **3** (1960), 174, 184]. Since the binary tree method and its refinements are quite important for searching as well as sorting, they are discussed at length in Section 6.2.2.

Still another way to improve on straight insertion is to consider inserting several things at a time. For example, if we have a file of $1000$ items, and if $998$ of them have already been sorted, Algorithm S makes two more passes through the file (first inserting $R_{999}$, then $R_{1000}$). We can obviously save time if we compare $K_{999}$ with $K_{1000}$, to see which is larger, then insert them *both* with one look at the file. A combined operation of this kind involves about $\frac{2}{3}N$ comparisons and moves (see exercise 3.4.2–5), instead of two passes each with about $\frac{1}{2}N$ comparisons and moves.

In other words, it is generally a good idea to "batch" operations that require long searches, so that multiple operations can be done together. If we carry this idea to its natural conclusion, we rediscover the method of sorting by merging, which is so important it is discussed below in Section 5.2.4.

<!-- [Vol. 3 | Book Page 99 | PDF Page 110] -->
**Address calculation sorting.** Surely by now we have exhausted all possible ways to improve on the simple method of straight insertion; but let's look again! Suppose you want to arrange several dozen books on your bookshelves, in order by authors' names, when the books are given to you in random order. You'll naturally try to estimate the final position of each book as you put it in place, thereby reducing the number of comparisons and moves that you'll have to make. And the whole process will be somewhat more efficient if you start with a little more shelf space than is absolutely necessary. This method was first suggested for computer sorting by Isaac and Singleton, *JACM* **3** (1956), 169–174, and it was developed further by Tarter and Kronmal, *Proc. ACM Nat'l Conf.* **21** (1966), 331–337.

Address calculation sorting usually requires additional storage space proportional to $N$, either to leave enough room so that excessive moving is not required, or to maintain auxiliary tables that account for irregularities in the distribution of keys. (See the "distribution counting" sort, Algorithm 5.2D, which is a form of address calculation.) We can probably make the best use of this additional memory space if we devote it to link fields, as in the list insertion method. In this way we can also avoid having separate areas for input and output; everything can be done in the same area of memory.

These considerations suggest that we generalize list insertion so that *several* lists are kept, not just one. Each list is used for certain ranges of keys. We make the important assumption that the keys are pretty evenly distributed, not "bunched up" irregularly: The set of all possible values of the keys is partitioned into $M$ parts, and we assume a probability of $1/M$ that a given key falls into a given part. Then we provide additional storage for $M$ list heads, and each list is maintained as in simple list insertion.

It is not necessary to give the algorithm in great detail here; the method simply begins with all list heads set to $\Lambda$. As each new item enters, we first decide which of the $M$ parts its key falls into, then we insert it into the corresponding list as in Algorithm L.

To illustrate this approach, suppose that the $16$ keys used in our examples are divided into the $M = 4$ ranges $0$–$249$, $250$–$499$, $500$–$749$, $750$–$999$. We obtain the following configurations as the keys $K_1, K_2, \ldots, K_{16}$ are successively inserted:

$$\begin{array}{lllll}
& \text{After} & \text{After} & \text{After} & \text{Final} \\
& \text{$4$ items:} & \text{$8$ items:} & \text{$12$ items:} & \text{state:} \\[4pt]
\text{List 1:} & \mathtt{061, 087} & \mathtt{061, 087, 170} & \mathtt{061, 087, 154, 170} & \mathtt{061, 087, 154, 170} \\
\text{List 2:} & & \mathtt{275} & \mathtt{275, 426} & \mathtt{275, 426} \\
\text{List 3:} & \mathtt{503, 512} & \mathtt{503, 512} & \mathtt{503, 509, 512, 653} & \mathtt{503, 509, 512, 612, 653, 677, 703} \\
\text{List 4:} & & \mathtt{897, 908} & \mathtt{897, 908} & \mathtt{765, 897, 908}
\end{array}$$

(Program M below actually inserts the keys in reverse order, $K_{16}, \ldots, K_2, K_1$, but the final result is the same.) Because linked memory is used, the varying-length lists cause no storage allocation problem. All lists can be combined into a single list at the end, if desired (see exercise 35).

<!-- [Vol. 3 | Book Page 100 | PDF Page 111] -->
**Program M** (*Multiple list insertion*). In this program we make the same assumptions as in Program L, except that the keys must be *nonnegative*, thus
$$0 \le K_j < (\texttt{BYTESIZE})^3.$$
The program divides this range into $\texttt{M}$ equal parts by multiplying each key by a suitable constant. The list heads are in locations `HEAD+1` through `HEAD+M`.

$$\begin{array}{rllcll}
01 & \texttt{KEY} & \texttt{EQU \ 1:3} & & \\
02 & \texttt{LINK} & \texttt{EQU \ 4:5} & & \\
03 & \texttt{START} & \texttt{ENT2 M} & 1 & \\
04 & & \texttt{STZ \ HEAD,2} & M & \texttt{HEAD}[p] \leftarrow \Lambda. \\
05 & & \texttt{DEC2 1} & M & \\
06 & & \texttt{J2P \ *-2} & M & M \ge p \ge 1. \\
07 & & \texttt{ENT1 N} & 1 & j \leftarrow N. \\
08 & \texttt{2H} & \texttt{LDA \ INPUT,1(KEY)} & N & \\
09 & & \texttt{MUL \ =M(1:3)=} & N & \text{rA} \leftarrow \lfloor M \cdot K_j / \texttt{BYTESIZE}^3 \rfloor. \\
10 & & \texttt{STA \ *+1(1:2)} & N & \\
11 & & \texttt{ENT4 0} & N & \text{rI4} \leftarrow \text{rA}. \\
12 & & \texttt{ENT3 HEAD+1-INPUT,4} & N & q \leftarrow \operatorname{LOC}(\texttt{HEAD}[\text{rA}]). \\
13 & & \texttt{LDA \ INPUT,1} & N & K \leftarrow K_j. \\
14 & & \texttt{JMP \ 4F} & N & \text{Jump to set } p. \\
15 & \texttt{3H} & \texttt{CMPA INPUT,2(KEY)} & B + N - A & \\
16 & & \texttt{JLE \ 5F} & B + N - A & \text{Jump to insert, if } K \le K_p. \\
17 & & \texttt{ENT3 0,2} & B & q \leftarrow p. \\
18 & \texttt{4H} & \texttt{LD2 \ INPUT,3(LINK)} & B + N & p \leftarrow \texttt{LINK}(q). \\
19 & & \texttt{J2P \ 3B} & B + N & \text{Jump if not end of list.} \\
20 & \texttt{5H} & \texttt{ST1 \ INPUT,3(LINK)} & N & \texttt{LINK}(q) \leftarrow \operatorname{LOC}(R_j). \\
21 & & \texttt{ST2 \ INPUT,1(LINK)} & N & \texttt{LINK}(\operatorname{LOC}(R_j)) \leftarrow p. \\
22 & \texttt{6H} & \texttt{DEC1 1} & N & \\
23 & & \texttt{J1P \ 2B} & N & N \ge j \ge 1. \quad \blacksquare
\end{array}$$

This program is written for general $M$, but it would be better to fix $M$ at some convenient value; for example, we might choose $M = \texttt{BYTESIZE}$, so that the list heads could be cleared with a single `MOVE` instruction and the multiplication sequence of lines 08–11 could be replaced by the single instruction `LD3 INPUT,1(1:1)`. The most notable contrast between Program L and Program M is the fact that Program M must consider the case of an empty list, when no comparisons are to be made.

How much time do we save by having $M$ lists? The total running time of Program M is $7B + 31N - 3A + 4M + 2$ units, where $M$ is the number of lists and $N$ is the number of records sorted; $A$ and $B$ respectively count the right-to-left maxima and the inversions present among the keys belonging to each list. (In contrast to other time analyses of this section, the rightmost element of a nonempty permutation is included in the count $A$.) We have already studied $A$ and $B$ for $M = 1$, when their average values are respectively $H_N$ and $\frac{1}{2}\binom{N}{2}$. By our assumption about the distribution of keys, the probability that a given list contains precisely $n$ items at the conclusion of sorting is the "binomial" probability
$$\binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n}. \tag{14}$$

<!-- [Vol. 3 | Book Page 101 | PDF Page 112] -->
Therefore the average values of $A$ and $B$ in the general case are
$$\begin{aligned}
A_{\text{ave}} &= M \sum_n \binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n} H_n; \tag{15} \\
B_{\text{ave}} &= M \sum_n \binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n} \binom{n}{2} \bigg/ 2. \tag{16}
\end{aligned}$$
Using the identity
$$\binom{N}{n}\binom{n}{2} = \binom{N}{2}\binom{N - 2}{n - 2},$$
which is a special case of Eq. 1.2.6–(20), we can easily evaluate the sum in (16):
$$B_{\text{ave}} = \frac{1}{2M}\binom{N}{2}. \tag{17}$$
And exercise 37 derives the standard deviation of $B$. But the sum in (15) is more difficult. By Theorem 1.2.7A, we have
$$\begin{aligned}
\sum_n \binom{N}{n} (M - 1)^{-n} H_n &= \left(1 - \frac{1}{M}\right)^{-N} (H_N - \ln M) + \epsilon, \\
0 < \epsilon &= \sum_{n > N} \frac{1}{n}\left(1 - \frac{1}{M}\right)^{n-N} < \frac{M - 1}{N + 1};
\end{aligned}$$
hence
$$A_{\text{ave}} = M(H_N - \ln M) + \delta, \qquad 0 < \delta < \frac{M^2}{N + 1}\left(1 - \frac{1}{M}\right)^{N+1}. \tag{18}$$
(This formula is practically useless when $M \approx N$; exercise 40 gives a more detailed analysis of the asymptotic behavior of $A_{\text{ave}}$ when $M = N/\alpha$.)

By combining (17) and (18) we can deduce the total running time of Program M, for fixed $M$ as $N \to \infty$:
$$\begin{aligned}
\min \quad & 31N + M + 2, \\
\text{ave} \quad & 1.75 N^2 / M + 31N - 3M H_N + 3M \ln M + 4M - 3\delta - 1.75N/M + 2, \\
\max \quad & 3.50 N^2 + 24.5N + 4M + 2.
\end{aligned} \tag{19}$$
Notice that when $M$ is not too large *we are speeding up the average time by a factor of $M$*; $M = 10$ will sort about ten times as fast as $M = 1$. However, the maximum time is much larger than the average time; this reiterates the assumption we have made about a fairly equal distribution of keys, since the worst case occurs when all records pile onto the same list.

If we set $M = N$, the average running time of Program M is approximately $34.36N$ units; when $M = \frac{1}{2}N$ it is slightly more, approximately $34.52N$; and when $M = \frac{1}{10}N$ it is approximately $48.04N$. The additional cost of the supplementary program in exercise 35, which links all $M$ lists together in a single list, raises these times respectively to $44.99N$, $41.95N$, and $52.74N$. (Note that

<!-- [Vol. 3 | Book Page 102 | PDF Page 113] -->
$10N$ of these `MIX` time units are spent in the multiplication instruction alone!) *We have achieved a sorting method of order $N$, provided only that the keys are reasonably well spread out over their range.*

Improvements to multiple list insertion are discussed in Section 5.2.5.

## EXERCISES

**1.** $[10]$ Is Algorithm S a stable sorting algorithm?

**2.** $[11]$ Would Algorithm S still sort numbers correctly if the relation "$K \ge K_i$" in step S3 were replaced by "$K > K_i$"?

**► 3.** $[30]$ Is Program S the shortest possible sorting program that can be written for `MIX`, or is there a shorter program that achieves the same effect?

**► 4.** $[M20]$ Find the minimum and maximum running times for Program S, as a function of $N$.

**► 5.** $[M27]$ Find the generating function $g_N(z) = \sum_{k \ge 0} p_{Nk} z^k$ for the total running time of Program S, where $p_{Nk}$ is the probability that Program S takes exactly $k$ units of time, given a random permutation of $\{1, 2, \ldots, N\}$ as input. Also calculate the standard deviation of the running time, given $N$.

**6.** $[23]$ The two-way insertion method illustrated in Table 2 seems to imply that there is an output area capable of holding up to $2N + 1$ records, in addition to the input area containing $N$ records. Show that two-way insertion can be done using only enough space for $N + 1$ records, including both input and output.

**7.** $[M20]$ If $a_1 a_2 \ldots a_n$ is a random permutation of $\{1, 2, \ldots, n\}$, what is the average value of $|a_1 - 1| + |a_2 - 2| + \cdots + |a_n - n|$? (This is $n$ times the average net distance traveled by a record during a sorting process.)

**8.** $[10]$ Is Algorithm D a stable sorting algorithm?

**9.** $[20]$ What are the quantities $A$ and $B$, and the total running time of Program D, corresponding to Tables 3 and 4? Discuss the relative merits of shellsort versus straight insertion in this case.

**► 10.** $[22]$ If $K_j \ge K_{j-h}$ when we begin step D3, Algorithm D specifies a lot of actions that accomplish nothing. Show how to modify Program D so that this redundant computation can be avoided, and discuss the merits of such a modification.

**11.** $[M10]$ What path in a lattice like that of Fig. 11 corresponds to the permutation $1\ \,2\ \,5\ \,3\ \,7\ \,4\ \,8\ \,6\ \,9\ \,11\ \,10\ \,12$?

**12.** $[M20]$ Prove that the area between a lattice path and the staircase path (as shown in Fig. 11) equals the number of inversions in the corresponding $2$-ordered permutation.

**► 13.** $[M16]$ Explain how to put weights on the *horizontal* line segments of a lattice, instead of the vertical segments, so that the sum of the horizontal weights on a lattice path is the number of inversions in the corresponding $2$-ordered permutation.

**14.** $[M28]$ (a) Show that, in the sums defined by Eq. (2), we have $A_{2n+1} = 2A_{2n}$. (b) The general identity of exercise 1.2.6–26 simplifies to
$$\sum_k \binom{2k + s}{k} z^k = \frac{1}{\sqrt{1 - 4z}}\left(\frac{1 - \sqrt{1 - 4z}}{2z}\right)^s$$
if we set $r = s$, $t = -2$. By considering the sum $\sum_n A_{2n} z^n$, show that
$$A_{2n} = n \cdot 4^{n-1}.$$

<!-- [Vol. 3 | Book Page 103 | PDF Page 114] -->
**► 15.** $[HM33]$ Let $g_n(z)$, $\hat{g}_n(z)$, $h_n(z)$, and $\hat{h}_n(z)$ be $\sum z^{\text{total weight of path}}$ summed over all lattice paths of length $2n$ from $(0, 0)$ to $(n, n)$, where the weight is defined as in Fig. 11, subject to certain restrictions on the vertices on the paths: For $h_n(z)$, there is no restriction, but for $g_n(z)$ the path must avoid all vertices $(i, j)$ with $i > j$; $\hat{h}_n(z)$ and $\hat{g}_n(z)$ are defined similarly, except that all vertices $(i, i)$ are also excluded, for $0 < i < n$. Thus
$$\begin{aligned}
g_0(z) &= 1, & g_1(z) &= z, & g_2(z) &= z^3 + z^2; & \hat{g}_1(z) &= z, & \hat{g}_2(z) &= z^3; \\
h_0(z) &= 1, & h_1(z) &= z + 1, & h_2(z) &= z^3 + z^2 + 3z + 1; \\
&& \hat{h}_1(z) &= z + 1, & \hat{h}_2(z) &= z^3 + z.
\end{aligned}$$
Find recurrence relations defining these functions, and use these relations to prove that
$$h_n''(1) + h_n'(1) = \frac{7n^3 + 4n^2 + 4n}{30}\binom{2n}{n}.$$
(The exact formula for the variance of the number of inversions in a random $2$-ordered permutation of $\{1, 2, \ldots, 2n\}$ is therefore easily found; it is asymptotically $(\frac{7}{30} - \frac{\pi}{16})n^3$.)

**16.** $[M24]$ Find a formula for the maximum number of inversions in an $h$-ordered permutation of $\{1, 2, \ldots, n\}$. What is the maximum possible number of moves in Algorithm D when the increments satisfy the divisibility condition (5)?

**17.** $[M21]$ Show that, when $N = 2^t$ and $h_s = 2^s$ for $t > s \ge 0$, there is a unique permutation of $\{1, 2, \ldots, n\}$ that maximizes the number of move operations performed by Algorithm D. Find a simple way to describe this permutation.

**18.** $[HM24]$ For large $N$ the sum (6) can be estimated as
$$\frac{1}{4}\frac{N^2}{h_{t-1}} + \frac{\sqrt{\pi}}{8}\left(\frac{N^{3/2} h_{t-1}^{1/2}}{h_{t-2}} + \cdots + \frac{N^{3/2} h_1^{1/2}}{h_0}\right).$$
What real values of $h_{t-1}, \ldots, h_0$ minimize this expression when $N$ and $t$ are fixed and $h_0 = 1$?

**► 19.** $[M25]$ What is the average value of the quantity $A$ in the timing analysis of Program D, when the increments satisfy the divisibility condition (5)?

**20.** $[M22]$ Show that Theorem K follows from Lemma L.

**21.** $[M25]$ Let $h$ and $k$ be relatively prime positive integers, and say that an integer is *generable* if it equals $xh + yk$ for some nonnegative integers $x$ and $y$. Show that $n$ is generable if and only if $hk - h - k - n$ is not generable. (Since $0$ is the smallest generable integer, the largest nongenerable integer must therefore be $hk - h - k$. It follows that $K_i \le K_j$ whenever $j - i \ge (h - 1)(k - 1)$, in any file that is both $h$-ordered and $k$-ordered.)

**22.** $[M30]$ Prove that all integers $\ge 2^s(2^s - 1)$ can be represented in the form
$$a_0(2^s - 1) + a_1(2^{s+1} - 1) + a_2(2^{s+2} - 1) + \cdots,$$
where the $a_j$'s are nonnegative integers; but $2^s(2^s - 1) - 1$ cannot be so represented. Furthermore, exactly $2^{s-1}(2^s + s - 3)$ positive integers are unrepresentable in this form.

Find analogous formulas when the quantities $2^k - 1$ are replaced by $2^k + 1$ in the representations.

<!-- [Vol. 3 | Book Page 104 | PDF Page 115] -->
**► 23.** $[M22]$ Prove that if $h_{s+2}$ and $h_{s+1}$ are relatively prime, the number of moves that occur while Algorithm D is using the increment $h_s$ is $O(N h_{s+2} h_{s+1} / h_s)$. *Hint:* See exercise 21.

**24.** $[M42]$ Prove that Theorem P is best possible, in the sense that the exponent $3/2$ cannot be lowered.

**► 25.** $[M22]$ How many permutations of $\{1, 2, \ldots, N\}$ are both $3$-ordered and $2$-ordered? What is the maximum number of inversions in such a permutation? What is the total number of inversions among all such permutations?

**26.** $[M35]$ Can a file of $N$ elements have more than $N$ inversions if it is $3$-, $5$-, and $7$-ordered? Estimate the maximum number of inversions when $N$ is large.

**27.** $[M41]$ (Bjorn Poonen.) (a) Prove that there is a constant $c$ such that if $m$ of the increments $h_s$ in Algorithm D are less than $N/2$, the running time is $\Omega(N^{1+c/\sqrt{m}})$ in the worst case. (b) Consequently the worst-case running time is $\Omega\bigl(N(\log N / \log\log N)^2\bigr)$ for all sequences of increments.

**28.** $[15]$ Which sequence of increments shown in Table 6 is best from the standpoint of Program D, considering the average total running time?

**29.** $[40]$ For $N = 1000$ and various values of $t$, find empirical values of $h_{t-1}, \ldots, h_1, h_0$ for which the average number of moves, $B_{\text{ave}}$, is as small as you can make it.

**30.** $[M23]$ (V. Pratt.) If the set of increments in shellsort is $\{2^p 3^q \mid 2^p 3^q < N\}$, show that the number of passes is approximately $\frac{1}{2}(\log_2 N)(\log_3 N)$, and the number of moves per pass is at most $N/2$. In fact, if $K_{j-h} > K_j$ on any pass, we will always have $K_{j-3h}, K_{j-2h} \le K_j < K_{j-h} \le K_{j+h}, K_{j+2h}$; so we may simply interchange $K_{j-h}$ and $K_j$ and increase $j$ by $2h$, saving two of the comparisons of Algorithm D. *Hint:* See exercise 25.

**► 31.** $[25]$ Write a `MIX` program for Pratt's sorting algorithm (exercise 30). Express its running time in terms of quantities $A, B, S, T, N$ analogous to those in Program D.

**32.** $[10]$ What would be the final contents of $L_0 L_1 \ldots L_{16}$ if the list insertion sort in Table 8 were carried through to completion?

**► 33.** $[25]$ Find a way to improve on Program L so that its running time is dominated by $5B$ instead of $7B$, where $B$ is the number of inversions. Discuss corresponding improvements to Program S.

**34.** $[M10]$ Verify formula (14).

**35.** $[21]$ Write a `MIX` program to follow Program M, so that all lists are combined into a single list. Your program should set the `LINK` fields exactly as they would have been set by Program L.

**36.** $[18]$ Assume that the byte size of `MIX` is $100$, and that the sixteen example keys in Table 8 are actually $503000, 087000, 512000, \ldots, 703000$. Determine the running time of Programs L and M on this data, when $M = 4$.

**37.** $[M25]$ Let $g_n(z)$ be the probability generating function for inversions in a random permutation of $n$ objects, Eq. 5.1.1–(11). Let $g_{NM}(z)$ be the corresponding generating function for the quantity $B$ in Program M. Show that
$$\sum_{N \ge 0} g_{NM}(z) \frac{M^N w^N}{N!} = \left(\sum_{n \ge 0} g_n(z) \frac{w^n}{n!}\right)^M,$$
and use this formula to derive the variance of $B$.

<!-- [Vol. 3 | Book Page 105 | PDF Page 116] -->
**38.** $[HM23]$ (R. M. Karp.) Let $F(x)$ be a distribution function for a probability distribution, with $F(0) = 0$ and $F(1) = 1$. Given that the keys $K_1, K_2, \ldots, K_N$ are independently chosen at random from this distribution, and that $M = cN$, where $c$ is constant and $N \to \infty$, prove that the running time of Program M is $O(N)$ when $F$ is sufficiently smooth. (A key $K$ is inserted into list $j$ when $\lfloor MK \rfloor = j - 1$; this occurs with probability $F(j/M) - F\bigl((j - 1)/M\bigr)$. Only the case $F(x) = x$, $0 \le x \le 1$, is treated in the text.)

**39.** $[HM16]$ If a program runs in approximately $A/M + B$ units of time and uses $C + M$ locations in memory, what choice of $M$ gives the minimum $\text{time} \times \text{space}$?

**► 40.** $[HM24]$ Find the asymptotic value of the average number of right-to-left maxima that occur in multiple list insertion, Eq. (15), when $M = N/\alpha$ for fixed $\alpha$ as $N \to \infty$. Carry out the expansion to an absolute error of $O(N^{-1})$, expressing your answer in terms of the *exponential integral* function $E_1(z) = \int_z^\infty e^{-t}\,dt/t$.

**41.** $[HM26]$ (a) Prove that the sum of the first $\binom{k}{2}$ elements of (10) is $O(\rho^{2k})$. (b) Now prove Theorem I.

**42.** $[HM43]$ Analyze the average behavior of shellsort when there are $t = 3$ increments $h$, $g$, and $1$, assuming that $h \perp g$. The first pass, $h$-sorting, obviously does a total of $\frac{1}{4}N^2/h + O(N)$ moves.
- a) Prove that the second pass, $g$-sorting, does $\frac{\sqrt{\pi}}{8}(\sqrt{h} - 1/\sqrt{h}\,)N/g + O(hN)$ moves.
- b) Prove that the third pass, $1$-sorting, does $\psi(h, g)N + O(g^3 h^2)$ moves, where
$$\psi(h, g) = \frac{1}{2} \sum_{d=1}^{g-1} \sum_j \binom{h - 1}{j} \left(\frac{d}{g}\right)^j \left(1 - \frac{d}{g}\right)^{h-1-j} \left|\,j - \left\lfloor\frac{hd}{g}\right\rfloor\,\right|.$$

**► 43.** $[25]$ Exercise 33 uses a sentinel to speed up Algorithm S, by making the test "$i > 0$" unnecessary in step S4. This trick does not apply to Algorithm D. Nevertheless, show that there is an easy way to avoid testing "$i > 0$" in step D5, thereby speeding up the inner loop of shellsort.

**44.** $[M25]$ If $\pi = a_1 \ldots a_n$ and $\pi' = a_1' \ldots a_n'$ are permutations of $\{1, \ldots, n\}$, say that $\pi \le \pi'$ if the $i$th-largest element of $\{a_1, \ldots, a_j\}$ is less than or equal to the $i$th-largest element of $\{a_1', \ldots, a_j'\}$, for $1 \le i \le j \le n$. (In other words, $\pi \le \pi'$ if straight insertion sorting of $\pi$ is componentwise less than or equal to straight insertion sorting of $\pi'$ after the first $j$ elements have been inserted, for all $j$.)
- a) If $\pi$ is above $\pi'$ in the sense of exercise 5.1.1–12, does it follow that $\pi \le \pi'$?
- b) If $\pi \le \pi'$, does it follow that $\pi^R \ge \pi'^R$?
- c) If $\pi \le \pi'$, does it follow that $\pi$ is above $\pi'$?
