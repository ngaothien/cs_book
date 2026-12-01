<!-- [Vol. 3 | Book Page 73 | PDF Page 84] -->

# 5.2. INTERNAL SORTING

LET'S BEGIN our discussion of good "sortsmanship" by conducting a little experiment. How would you solve the following programming problem?

> "Memory locations `R+1`, `R+2`, `R+3`, `R+4`, and `R+5` contain five numbers. Write a computer program that rearranges these numbers, if necessary, so that they are in ascending order."

(If you already are familiar with some sorting methods, please do your best to forget about them momentarily; imagine that you are attacking this problem for the first time, without any prior knowledge of how to proceed.)

*Before reading any further, you are requested to construct a solution to this problem.*

$$\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot\quad\cdot$$

The time you spent working on the challenge problem will pay dividends as you continue to read this chapter. Chances are your solution is one of the following types:

- **A.** *An insertion sort.* The items are considered one at a time, and each new item is inserted into the appropriate position relative to the previously-sorted items. (This is the way many bridge players sort their hands, picking up one card at a time.)
- **B.** *An exchange sort.* If two items are found to be out of order, they are interchanged. This process is repeated until no more exchanges are necessary.
- **C.** *A selection sort.* First the smallest (or perhaps the largest) item is located, and it is somehow separated from the rest; then the next smallest (or next largest) is selected, and so on.
- **D.** *An enumeration sort.* Each item is compared with each of the others; an item's final position is determined by the number of keys that it exceeds.
- **E.** *A special-purpose sort*, which works nicely for sorting five elements as stated in the problem, but does not readily generalize to larger numbers of items.
- **F.** *A lazy attitude*, with which you ignored the suggestion above and decided not to solve the problem at all. Sorry, by now you have read too far and you have lost your chance.
- **G.** *A new, super sorting technique* that is a definite improvement over known methods. (Please communicate this to the author at once.)

If the problem had been posed for, say, $1000$ items, not merely $5$, you might also have discovered some of the more subtle techniques that will be mentioned later. At any rate, when attacking a new problem it is often wise to find some fairly obvious procedure that works, and then try to improve upon it. Cases A, B, and C above lead to important classes of sorting techniques that are refinements of the simple ideas stated.

Many different sorting algorithms have been invented, and we will be discussing about $25$ of them in this book. This rather alarming number of methods is actually only a fraction of the algorithms that have been devised so far; many techniques that are now obsolete will be omitted from our discussion, or

<!-- [Vol. 3 | Book Page 74 | PDF Page 85] -->

mentioned only briefly. Why are there so many sorting methods? For computer programming, this is a special case of the question, "Why are there so many $x$ methods?", where $x$ ranges over the set of problems; and the answer is that each method has its own advantages and disadvantages, so that it outperforms the others on some configurations of data and hardware. Unfortunately, there is no known "best" way to sort; there are *many* best methods, depending on what is to be sorted on what machine for what purpose. In the words of Rudyard Kipling, "There are nine and sixty ways of constructing tribal lays, and every single one of them is right."

It is a good idea to learn the characteristics of each sorting method, so that an intelligent choice can be made for particular applications. Fortunately, it is not a formidable task to learn these algorithms, since they are interrelated in interesting ways.

At the beginning of this chapter we defined the basic terminology and notation to be used in our study of sorting: The records

$$R_1, R_2, \ldots, R_N \tag{1}$$

are supposed to be sorted into nondecreasing order of their keys $K_1, K_2, \ldots, K_N$, essentially by discovering a permutation $p(1)\,p(2)\ldots p(N)$ such that

$$K_{p(1)} \le K_{p(2)} \le \cdots \le K_{p(N)}. \tag{2}$$

In the present section we are concerned with *internal sorting*, when the number of records to be sorted is small enough that the entire process can be performed in a computer's high-speed memory.

In some cases we will want the records to be physically rearranged in memory so that their keys are in order, while in other cases it may be sufficient merely to have an auxiliary table of some sort that specifies the permutation. If the records and/or the keys each take up quite a few words of computer memory, it is often better to make up a new table of link addresses that point to the records, and to manipulate these link addresses instead of moving the bulky records around. This method is called *address table sorting* (see Fig. 6). If the key is short but the satellite information of the records is long, the key may be placed with the link addresses for greater speed; this is called *keysorting*. Other sorting schemes utilize an auxiliary link field that is included in each record; these links are manipulated in such a way that, in the final result, the records are linked together to form a straight linear list, with each link pointing to the following record. This is called *list sorting* (see Fig. 7).

After sorting with an address table or list method, the records can be rearranged into increasing order as desired. Exercises 10 and 12 discuss interesting ways to do this, requiring only enough additional memory space to hold one record; alternatively, we can simply move the records into a new area capable of holding all records. The latter method is usually about twice as fast as the former, but it demands nearly twice as much storage space. Many applications can get by without moving the records at all, since the link fields are often adequate for all of the subsequent processing.

<!-- [Vol. 3 | Book Page 75 | PDF Page 86] -->

![Fig. 6. Address table sorting.](../../assets/vol3/fig_05_06_address_table_sorting.png)

![Fig. 7. List sorting.](../../assets/vol3/fig_05_07_list_sorting.png)

All of the sorting methods that we shall examine in depth will be illustrated in four ways, by means of
- a) an English-language description of the algorithm,
- b) a flow diagram,
- c) a MIX program, and
- d) an example of the sorting method applied to a certain set of $16$ numbers.

For convenience, the MIX programs will usually assume that the key is numeric and that it fits in a single word; sometimes we will even restrict the key to part of a word. The order relation $<$ will be ordinary arithmetic order; and the record will consist of the key alone, with no satellite information. These assumptions make the programs shorter and easier to understand, and a reader should find it fairly easy to adapt any of the programs to the general case by using address table sorting or list sorting. An analysis of the running time of each sorting algorithm will be given with the MIX programs.

**Sorting by counting.** As a simple example of the way in which we shall study internal sorting methods, let us consider the "counting" idea mentioned near the beginning of this section. This simple method is based on the idea that the $j$th key in the final sorted sequence is greater than exactly $j - 1$ of the other keys. Putting this another way, if we know that a certain key exceeds exactly $27$ others, and if no two keys are equal, the corresponding record should go into

<!-- [Vol. 3 | Book Page 76 | PDF Page 87] -->

position $28$ after sorting. So the idea is to compare every pair of keys, counting how many are less than each particular one.

The obvious way to do the comparisons is to

$$\bigl((\text{compare } K_j \text{ with } K_i)\text{ for } 1 \le j \le N\bigr)\text{ for } 1 \le i \le N;$$

but it is easy to see that more than half of these comparisons are redundant, since it is unnecessary to compare a key with itself, and it is unnecessary to compare $K_a$ with $K_b$ and later to compare $K_b$ with $K_a$. We need merely to

$$\bigl((\text{compare } K_j \text{ with } K_i)\text{ for } 1 \le j < i\bigr)\text{ for } 1 < i \le N.$$

Hence we are led to the following algorithm.

**Algorithm C** (*Comparison counting*). This algorithm sorts $R_1, \ldots, R_N$ on the keys $K_1, \ldots, K_N$ by maintaining an auxiliary table $\text{COUNT}[1], \ldots, \text{COUNT}[N]$ to count the number of keys less than a given key. After the conclusion of the algorithm, $\text{COUNT}[j] + 1$ will specify the final position of record $R_j$.
- **C1.** [Clear `COUNT`s.] Set $\text{COUNT}[1]$ through $\text{COUNT}[N]$ to zero.
- **C2.** [Loop on $i$.] Perform step C3, for $i = N, N - 1, \ldots, 2$; then terminate the algorithm.
- **C3.** [Loop on $j$.] Perform step C4, for $j = i - 1, i - 2, \ldots, 1$.
- **C4.** [Compare $K_i : K_j$.] If $K_i < K_j$, increase $\text{COUNT}[j]$ by $1$; otherwise increase $\text{COUNT}[i]$ by $1$. $\blacksquare$

Note that this algorithm involves no movement of records. It is similar to an address table sort, since the `COUNT` table specifies the final arrangement of records; but it is somewhat different because $\text{COUNT}[j]$ tells us where to move $R_j$, instead of indicating which record should be moved into the place of $R_j$. (Thus the `COUNT` table specifies the *inverse* of the permutation $p(1)\ldots p(N)$; see Section 5.1.1.)

Table 1 illustrates the typical behavior of comparison counting, by applying it to $16$ numbers that were chosen at random by the author on March 19, 1963. The same $16$ numbers will be used to illustrate almost all of other methods that we shall discuss later.

In our discussion preceding this algorithm we blithely assumed that no two keys were equal. This was a potentially dangerous assumption, for if equal keys corresponded to equal `COUNT`s the final rearrangement of records would be quite complicated. Fortunately, however, Algorithm C gives the correct result no matter how many equal keys are present; see exercise 2.

**Program C** (*Comparison counting*). The following MIX implementation of Algorithm C assumes that $R_j$ is stored in location $\text{INPUT} + j$, and $\text{COUNT}[j]$ in location $\text{COUNT} + j$, for $1 \le j \le N$; $\text{rI1} \equiv i$; $\text{rI2} \equiv j$; $\text{rA} \equiv K_i \equiv R_i$; $\text{rX} \equiv \text{COUNT}[i]$.

| Line | LOC | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `ENT1` | `N` | $1$ | **C1.** *Clear `COUNT`s.* |
| *02* | | `STZ` | `COUNT,1` | $N$ | $\text{COUNT}[i] \leftarrow 0$. |
| *03* | | `DEC1` | `1` | $N$ | |
| *04* | | `J1P` | `*-2` | $N$ | $N \ge i > 0$. |

<!-- [Vol. 3 | Book Page 77 | PDF Page 88] -->

**Table 2**
SORTING BY COUNTING (ALGORITHM C)

$$\begin{array}{l@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
\hline
\multicolumn{1}{c}{\texttt{KEYS:}} & \texttt{503} & \texttt{087} & \texttt{512} & \texttt{061} & \texttt{908} & \texttt{170} & \texttt{897} & \texttt{275} & \texttt{653} & \texttt{426} & \texttt{154} & \texttt{509} & \texttt{612} & \texttt{677} & \texttt{765} & \texttt{703} \\
\texttt{COUNT}\text{ (init.):} & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
\texttt{COUNT}\ (i = N)\text{:} & 0 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 12 \\
\texttt{COUNT}\ (i = N - 1)\text{:} & 0 & 0 & 0 & 0 & 2 & 0 & 2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 2)\text{:} & 0 & 0 & 0 & 0 & 3 & 0 & 3 & 0 & 0 & 0 & 0 & 0 & 0 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 3)\text{:} & 0 & 0 & 0 & 0 & 4 & 0 & 4 & 0 & 1 & 0 & 0 & 0 & 9 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 4)\text{:} & 0 & 0 & 1 & 0 & 5 & 0 & 5 & 0 & 2 & 0 & 0 & 7 & 9 & 11 & 13 & 12 \\
\texttt{COUNT}\ (i = N - 5)\text{:} & 1 & 0 & 2 & 0 & 6 & 1 & 6 & 1 & 3 & 1 & 2 & 7 & 9 & 11 & 13 & 12 \\
\multicolumn{17}{c}{\dotfill} \\
\texttt{COUNT}\ (i = 2)\text{:} & 6 & 1 & 8 & 0 & 15 & 3 & 14 & 4 & 10 & 5 & 2 & 7 & 9 & 11 & 13 & 12 \\
\hline
\end{array}$$

![Fig. 8. Algorithm C: Comparison counting.](../../assets/vol3/fig_05_08_algorithm_c_comparison_counting.png)

| Line | LOC | OP | ADDRESS | Time | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *05* | | `ENT1` | `N` | $1$ | **C2.** *Loop on $i$.* |
| *06* | | `JMP` | `1F` | $1$ | |
| *07* | `2H` | `LDA` | `INPUT,1` | $N - 1$ | |
| *08* | | `LDX` | `COUNT,1` | $N - 1$ | |
| *09* | `3H` | `CMPA` | `INPUT,2` | $A$ | **C4.** *Compare $K_i : K_j$.* |
| *10* | | `JGE` | `4F` | $A$ | Jump if $K_i \ge K_j$. |
| *11* | | `LD3` | `COUNT,2` | $B$ | $\text{COUNT}[j]$ |
| *12* | | `INC3` | `1` | $B$ | $+ 1$ |
| *13* | | `ST3` | `COUNT,2` | $B$ | $\to \text{COUNT}[j]$. |
| *14* | | `JMP` | `5F` | $B$ | |
| *15* | `4H` | `INCX` | `1` | $A - B$ | $\text{COUNT}[i] \leftarrow \text{COUNT}[i] + 1$. |
| *16* | `5H` | `DEC2` | `1` | $A$ | **C3.** *Loop on $j$.* |
| *17* | | `J2P` | `3B` | $A$ | |
| *18* | | `STX` | `COUNT,1` | $N - 1$ | |
| *19* | | `DEC1` | `1` | $N - 1$ | |
| *20* | `1H` | `ENT2` | `-1,1` | $N$ | $N \ge i > j > 0$. |
| *21* | | `J2P` | `2B` | $N$ | $\blacksquare$ |

The running time of this program is $13N + 6A + 5B - 4$ units, where $N$ is the number of records; $A$ is the number of choices of two things from a set of $N$ objects, namely $\binom{N}{2} = (N^2 - N)/2$; and $B$ is the number of pairs of indices for which $j < i$ and $K_j > K_i$. Thus, $B$ is the number of *inversions* of the permutation $K_1, \ldots, K_N$; this is the quantity that was analyzed extensively in Section 5.1.1, where we found in Eqs. 5.1.1–(12) and 5.1.1–(13) that, for unequal keys in random order, we have

$$B = \bigl(\min 0,\ \operatorname{ave}\,(N^2 - N)/4,\ \max\,(N^2 - N)/2,\ \operatorname{dev}\,\sqrt{N(N - 1)(N + 2.5)}/6\bigr).$$

<!-- [Vol. 3 | Book Page 78 | PDF Page 89] -->

Hence Program C requires between $3N^2 + 10N - 4$ and $5.5N^2 + 7.5N - 4$ units of time, and the average running time lies halfway between these two extremes. For example, the data in Table 1 has $N = 16$, $A = 120$, $B = 41$, so Program C will sort it in $1129u$. See exercise 5 for a modification of Program C that has slightly different timing characteristics.

The factor $N^2$ that dominates this running time shows that Algorithm C is not an efficient way to sort when $N$ is large; doubling the number of records increases the running time fourfold. Since the method requires a comparison of all distinct pairs of keys $(K_i, K_j)$, there is no apparent way to get rid of the dependence on $N^2$, although we will see later in this chapter that the worst-case running time for sorting can be reduced to order $N \log N$ using other techniques. Our main interest in Algorithm C is its simplicity, not its speed. Algorithm C serves as an example of the style in which we will be describing more complex (and more efficient) methods.

There is another way to sort by counting that *is* quite important from the standpoint of efficiency; it is primarily applicable in the case that many equal keys are present, and when all keys fall into the range $u \le K_j \le v$, where $(v - u)$ is small. These assumptions appear to be quite restrictive, but in fact we shall see quite a few applications of the idea. For example, if we apply this method to the leading digits of keys instead of applying it to entire keys, the file will be partially sorted and it will be comparatively simple to complete the job.

In order to understand the principles involved, suppose that all keys lie between $1$ and $100$. In one pass through the file we can count how many $1$s, $2$s, $\ldots$, $100$s are present; and in a second pass we can move the records into the appropriate place in an output area. The following algorithm spells things out in complete detail:

**Algorithm D** (*Distribution counting*). Assuming that all keys are integers in the range $u \le K_j \le v$ for $1 \le j \le N$, this algorithm sorts the records $R_1, \ldots, R_N$ by making use of an auxiliary table $\text{COUNT}[u], \ldots, \text{COUNT}[v]$. At the conclusion of the algorithm the records are moved to an output area $S_1, \ldots, S_N$ in the desired order.
- **D1.** [Clear `COUNT`s.] Set $\text{COUNT}[u]$ through $\text{COUNT}[v]$ all to zero.
- **D2.** [Loop on $j$.] Perform step D3 for $1 \le j \le N$; then go to step D4.
- **D3.** [Increase $\text{COUNT}[K_j]$.] Increase the value of $\text{COUNT}[K_j]$ by $1$.
- **D4.** [Accumulate.] (At this point $\text{COUNT}[i]$ is the number of keys that are equal to $i$.) Set $\text{COUNT}[i] \leftarrow \text{COUNT}[i] + \text{COUNT}[i - 1]$, for $i = u + 1, u + 2, \ldots, v$.
- **D5.** [Loop on $j$.] (At this point $\text{COUNT}[i]$ is the number of keys that are less than or equal to $i$; in particular, $\text{COUNT}[v] = N$.) Perform step D6 for $j = N, N - 1, \ldots, 1$; then terminate the algorithm.
- **D6.** [Output $R_j$.] Set $i \leftarrow \text{COUNT}[K_j]$, $S_i \leftarrow R_j$, and $\text{COUNT}[K_j] \leftarrow i - 1$. $\blacksquare$

An example of this algorithm is worked out in exercise 6; a MIX program appears in exercise 9. When the range $v - u$ is small, this sorting procedure is very fast.

<!-- [Vol. 3 | Book Page 79 | PDF Page 90] -->

![Fig. 9. Algorithm D: Distribution counting.](../../assets/vol3/fig_05_09_algorithm_d_distribution_counting.png)

Sorting by comparison counting as in Algorithm C was first mentioned in print by E. H. Friend [*JACM* **3** (1956), 152], although he didn't claim it as his own invention. Distribution sorting as in Algorithm D was first developed by H. Seward in 1954 for use with radix sorting techniques that we will discuss later (see Section 5.2.5); it was also published under the name "Mathsort" by W. Feurzeig, *CACM* **3** (1960), 601.

### EXERCISES

**1.** $[15]$ Would Algorithm C still work if $i$ varies from $2$ up to $N$ in step C2, instead of from $N$ down to $2$? What if $j$ varies from $1$ up to $i - 1$ in step C3?

**2.** $[21]$ Show that Algorithm C works properly when equal keys are present. If $K_j = K_i$ and $j < i$, does $R_j$ come before or after $R_i$ in the final ordering?

► **3.** $[21]$ Would Algorithm C still work properly if the test in step C4 were changed from "$K_i < K_j$" to "$K_i \le K_j$"?

**4.** $[16]$ Write a MIX program that "finishes" the sorting begun by Program C; your program should transfer the keys to locations `OUTPUT+1` through `OUTPUT+N`, in ascending order. How much time does your program require?

**5.** $[22]$ Does the following set of changes improve Program C?

```text
New line 08a: INCX 0,2
Change line 10: JGE 5F
Change line 14: DECX 1
Delete line 15.
```

**6.** $[18]$ Simulate Algorithm D by hand, showing intermediate results when the $16$ records `5T`, `0C`, `5U`, `0O`, `9.`, `1N`, `8S`, `2R`, `6A`, `4A`, `1G`, `5L`, `6T`, `6I`, `7O`, `7N` are being sorted. Here the numeric digit is the key, and the alphabetic information is just carried along with the records.

**7.** $[13]$ Is Algorithm D a stable sorting method?

**8.** $[15]$ Would Algorithm D still work properly if $j$ were to vary from $1$ up to $N$ in step D5, instead of from $N$ down to $1$?

**9.** $[23]$ Write a MIX program for Algorithm D, analogous to Program C and exercise 4. What is the execution time of your program, as a function of $N$ and $(v - u)$?

**10.** $[25]$ Design an efficient algorithm that replaces the $N$ quantities $(R_1, \ldots, R_N)$ by $(R_{p(1)}, \ldots, R_{p(N)})$, respectively, given the values of $R_1, \ldots, R_N$ and the permutation

<!-- [Vol. 3 | Book Page 80 | PDF Page 91] -->

$p(1)\ldots p(N)$ of $\{1, \ldots, N\}$. Try to avoid using excess memory space. (This problem arises if we wish to rearrange records in memory after an address table sort, without having enough room to store $2N$ records.)

**11.** $[M27]$ Write a MIX program for the algorithm of exercise 10, and analyze its efficiency.

► **12.** $[25]$ Design an efficient algorithm suitable for rearranging the records $R_1, \ldots, R_N$ into sorted order, after a list sort (Fig. 7) has been completed. Try to avoid using excess memory space.

► **13.** $[27]$ Algorithm D requires space for $2N$ records $R_1, \ldots, R_N$ and $S_1, \ldots, S_N$. Show that it is possible to get by with only $N$ records $R_1, \ldots, R_N$, if a new unshuffling procedure is substituted for steps D5 and D6. (Thus the problem is to design an algorithm that rearranges $R_1, \ldots, R_N$ in place, based on the values of $\text{COUNT}[u], \ldots, \text{COUNT}[v]$ after step D4, without using additional memory space; this is essentially a generalization of the problem considered in exercise 10.)
