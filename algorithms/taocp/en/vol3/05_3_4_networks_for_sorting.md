<!-- [Vol. 3 | Book Page 219 | PDF Page 230] -->

## \*5.3.4. Networks for Sorting

In this section we shall study a constrained type of sorting that is particularly interesting because of its applications and its rich underlying theory. The new constraint is to insist on an *oblivious* sequence of comparisons, in the sense that whenever we compare $K_i$ versus $K_j$ the subsequent comparisons for the case $K_i < K_j$ are exactly the same as for the case $K_i > K_j$, but with $i$ and $j$ interchanged.

Figure 43(a) shows a comparison tree in which this homogeneity condition is satisfied. Notice that every level has the same number of comparisons, so there are $2^m$ outcomes after $m$ comparisons have been made. But $n!$ is not a power of $2$; some of the comparisons must therefore be redundant, in the sense that

<!-- [Vol. 3 | Book Page 220 | PDF Page 231] -->

![Fig. 43. (a) An oblivious comparison tree. (b) The corresponding network.](../../assets/vol3/fig_43_oblivious_tree_and_network.png)

**Fig. 43.** (a) An oblivious comparison tree. (b) The corresponding network.

<!-- [Vol. 3 | Book Page 221 | PDF Page 232] -->

one of their subtrees can never arise in practice. In other words, some branches of the tree must make more comparisons than necessary, in order to ensure that all of the corresponding branches of the tree will sort properly.

Since each path from top to bottom of such a tree determines the entire tree, such a sorting scheme is most easily represented as a *network*; see Fig. 43(b). The boxes in such a network represent "comparator modules" that have two inputs (represented as lines coming into the module from above) and two outputs (represented as lines leading downward); the left-hand output is the smaller of the two inputs, and the right-hand output is the larger. At the bottom of the network, $K'_1$ is the smallest of $\{K_1, K_2, K_3, K_4\}$, $K'_2$ the second smallest, etc. It is not difficult to prove that any sorting network corresponds to an oblivious comparison tree in the sense above, and any oblivious tree corresponds to a network of comparator modules.

Incidentally, we may note that comparator modules are fairly easy to manufacture, from an engineering point of view. For example, assume that the lines contain binary numbers, where one bit enters each module per unit time, most significant bit first. Each comparator module has three states, and behaves as follows:
$$\begin{array}{cccc}
\multicolumn{2}{c}{\text{Time } t} & \multicolumn{2}{c}{\text{Time } (t + 1)} \\
\text{State} & \text{Inputs} & \text{State} & \text{Outputs} \\
0 & 0\;0 & 0 & 0\;0 \\
0 & 0\;1 & 1 & 0\;1 \\
0 & 1\;0 & 2 & 0\;1 \\
0 & 1\;1 & 0 & 1\;1 \\
1 & x\;y & 1 & x\;y \\
2 & x\;y & 2 & y\;x
\end{array}$$
Initially all modules are in state $0$ and are outputting $0\;0$. A module enters either state $1$ or state $2$ as soon as its inputs differ. Numbers that begin to be transmitted at the top of Fig. 43(b) at time $t$ will begin to be output at the bottom, in sorted order, at time $t + 3$, if a suitable delay element is attached to the $K'_1$ and $K'_4$ lines.

![Fig. 44. Another way to represent the network of Fig. 43, as it sorts the sequence of four numbers ⟨4, 1, 3, 2⟩.](../../assets/vol3/fig_44_sorting_network_4_1_3_2.png)

**Fig. 44.** Another way to represent the network of Fig. 43, as it sorts the sequence of four numbers $\langle 4, 1, 3, 2\rangle$.

In order to develop the theory of sorting networks it is convenient to represent them in a slightly different way, illustrated in Fig. 44. Here numbers enter at the *left*, and comparator modules are represented by vertical connections between two lines; each comparator causes an interchange of its inputs, if necessary, so that the larger number sinks to the *lower* line after passing the comparator. At the right of the diagram all the numbers are in order from top to bottom.

<!-- [Vol. 3 | Book Page 222 | PDF Page 233] -->

Our previous studies of optimal sorting have concentrated on minimizing the number of comparisons, with little or no regard for any underlying data movement or for the complexity of the decision structure that may be necessary. In this respect sorting networks have obvious advantages, since the data can be maintained in $n$ locations and the decision structure is "straight line" — there is no need to remember the results of previous comparisons, since the plan is immutably fixed in advance. Another important advantage of sorting networks is that we can usually overlap several of the operations, performing them simultaneously (on a suitable machine). For example, the five steps in Figs. 43 and 44 can be collapsed into three when simultaneous nonoverlapping comparisons are allowed, since the first two and the second two can be combined. We shall exploit this property of sorting networks later in this section. Thus sorting networks can be very useful, although it is not at all obvious that efficient $n$-element sorting networks can be constructed for large $n$; we may find that many additional comparisons are needed in order to keep the decision structure oblivious.

![Fig. 45. Making (n + 1)-sorters from n-sorters: (a) insertion, (b) selection.](../../assets/vol3/fig_45_insertion_and_selection_sorters.png)

**Fig. 45.** Making $(n + 1)$-sorters from $n$-sorters: (a) insertion, (b) selection.

There are two simple ways to construct a sorting network for $n + 1$ elements when an $n$-element network is given, using either the principle of *insertion* or the principle of *selection*. Figure 45(a) shows how the $(n + 1)$st element can be inserted into its proper place after the first $n$ elements have been sorted; and part (b) of the figure shows how the largest element can be selected before we proceed to sort the remaining ones. Repeated application of Fig. 45(a) gives the network analog of straight insertion sorting (Algorithm 5.2.1S), and repeated application of Fig. 45(b) yields the network analog of the bubble sort (Algorithm 5.2.2B). Figure 46 shows the corresponding six-element networks.

![Fig. 46. Network analogs of elementary internal sorting schemes, obtained by applying the constructions of Fig. 45 repeatedly: (a) straight insertion, (b) bubble sort.](../../assets/vol3/fig_46_elementary_sorting_networks.png)

**Fig. 46.** Network analogs of elementary internal sorting schemes, obtained by applying the constructions of Fig. 45 repeatedly: (a) straight insertion, (b) bubble sort.

<!-- [Vol. 3 | Book Page 223 | PDF Page 234] -->

![Fig. 47. With parallelism, straight insertion = bubble sort!](../../assets/vol3/fig_47_parallel_insertion_bubble.png)

**Fig. 47.** With parallelism, straight insertion = bubble sort!

Notice that when we collapse either network together to allow simultaneous operations, both methods actually reduce to the same "triangular" $(2n - 3)$-stage procedure (Fig. 47).

It is easy to prove that the network of Figs. 43 and 44 will sort any set of four numbers into order, since the first four comparators route the smallest and the largest elements to the correct places, and the last comparator puts the remaining two elements in order. But it is not always so easy to tell whether or not a given network will sort all possible input sequences; for example, both

![Valid 4-element sorting networks](../../assets/vol3/fig_p223_4_element_networks.png)

are valid 4-element sorting networks, but the proofs of their validity are not trivial. It would be sufficient to test each $n$-element network on all $n!$ permutations of $n$ distinct numbers, but in fact we can get by with far fewer tests:

**Theorem Z** (Zero-one principle). *If a network with $n$ input lines sorts all $2^n$ sequences of $0$s and $1$s into nondecreasing order, it will sort any arbitrary sequence of $n$ numbers into nondecreasing order.*

*Proof.* (This is a special case of Bouricius's theorem, exercise 5.3.1–12.) If $f(x)$ is any monotonic function, with $f(x) \le f(y)$ whenever $x \le y$, and if a given network transforms $\langle x_1, \ldots, x_n\rangle$ into $\langle y_1, \ldots, y_n\rangle$, then it is easy to see that the network will transform $\langle f(x_1), \ldots, f(x_n)\rangle$ into $\langle f(y_1), \ldots, f(y_n)\rangle$. If $y_i > y_{i+1}$ for some $i$, consider the monotonic function $f$ that takes all numbers $< y_i$ into $0$ and all numbers $\ge y_i$ into $1$; this defines a sequence $\langle f(x_1), \ldots, f(x_n)\rangle$ of $0$s and $1$s that is not sorted by the network. Hence if all $0$–$1$ sequences are sorted, we have $y_i \le y_{i+1}$ for $1 \le i < n$. $\blacksquare$

The zero-one principle is quite helpful in the construction of sorting networks. As a nontrivial example, we can derive a generalized version of Batcher's "merge exchange" sort (Algorithm 5.2.2M). The idea is to sort $m + n$ elements by sorting the first $m$ and the last $n$ independently, then applying an *(m, n)-merging network* to the result. An $(m, n)$-merging network can be constructed inductively as follows:
- a) If $m = 0$ or $n = 0$, the network is empty. If $m = n = 1$, the network is a single comparator module.
- b) If $mn > 1$, let the sequences to be merged be $\langle x_1, \ldots, x_m\rangle$ and $\langle y_1, \ldots, y_n\rangle$. Merge the "odd sequences" $\langle x_1, x_3, \ldots, x_{2\lceil m/2\rceil - 1}\rangle$ and $\langle y_1, y_3, \ldots, y_{2\lceil n/2\rceil - 1}\rangle$,

<!-- [Vol. 3 | Book Page 224 | PDF Page 235] -->

![Fig. 48. The odd-even merge, when m = 4 and n = 7.](../../assets/vol3/fig_48_odd_even_merge_4_7.png)

**Fig. 48.** The odd-even merge, when $m = 4$ and $n = 7$.

  obtaining the sorted result $\langle v_1, v_2, \ldots, v_{\lceil m/2\rceil + \lceil n/2\rceil}\rangle$; and merge the "even sequences" $\langle x_2, x_4, \ldots, x_{2\lfloor m/2\rfloor}\rangle$ and $\langle y_2, y_4, \ldots, y_{2\lfloor n/2\rfloor}\rangle$, obtaining the sorted result $\langle w_1, w_2, \ldots, w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}\rangle$. Finally, apply the comparison-interchange operations
  $$w_1:v_2, \quad w_2:v_3, \quad w_3:v_4, \quad \ldots, \quad w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}:v^* \tag{1}$$
  to the sequence
  $$\langle v_1, w_1, v_2, w_2, v_3, w_3, \ldots, v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}, w_{\lfloor m/2\rfloor + \lfloor n/2\rfloor}, v^*, v^{**}\rangle; \tag{2}$$
  the result will be sorted. (!) Here $v^* = v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor + 1}$ does not exist if both $m$ and $n$ are even, and $v^{**} = v_{\lfloor m/2\rfloor + \lfloor n/2\rfloor + 2}$ does not exist unless both $m$ and $n$ are odd; the total number of comparator modules indicated in (1) is $\lfloor (m + n - 1)/2\rfloor$.

Batcher's $(m, n)$-merging network is called the *odd-even merge*. A $(4, 7)$-merge constructed according to these principles is illustrated in Fig. 48.

To prove that this rather strange merging procedure actually works, when $mn > 1$, we use the zero-one principle, testing it on all sequences of $0$s and $1$s. After the initial $m$-sort and $n$-sort, the sequence $\langle x_1, \ldots, x_m\rangle$ will consist of $k$ $0$s followed by $m - k$ $1$s, and the sequence $\langle y_1, \ldots, y_n\rangle$ will be $l$ $0$s followed by $n - l$ $1$s, for some $k$ and $l$. Hence the sequence $\langle v_1, v_2, \ldots\rangle$ will consist of exactly $\lceil k/2\rceil + \lceil l/2\rceil$ $0$s, followed by $1$s; and $\langle w_1, w_2, \ldots\rangle$ will consist of $\lfloor k/2\rfloor + \lfloor l/2\rfloor$ $0$s, followed by $1$s. Now here's the point:
$$\bigl(\lceil k/2\rceil + \lceil l/2\rceil\bigr) - \bigl(\lfloor k/2\rfloor + \lfloor l/2\rfloor\bigr) = 0, 1, \text{ or } 2. \tag{3}$$
If this difference is $0$ or $1$, the sequence (2) is already in order, and if the difference is $2$ one of the comparison-interchanges in (1) will fix everything up. This completes the proof. (Note that the zero-one principle reduces the merging problem from a consideration of $\binom{m+n}{m}$ cases to only $(m + 1)(n + 1)$, represented by the two parameters $k$ and $l$.)

Let $C(m, n)$ be the number of comparator modules used in the odd-even merge for $m$ and $n$, not counting the initial $m$-sort and $n$-sort; we have
$$C(m, n) = \begin{cases}
mn, & \text{if } mn \le 1; \\
C\bigl(\lceil m/2\rceil, \lceil n/2\rceil\bigr) + C\bigl(\lfloor m/2\rfloor, \lfloor n/2\rfloor\bigr) + \lfloor (m + n - 1)/2\rfloor, & \text{if } mn > 1.
\end{cases} \tag{4}$$

<!-- [Vol. 3 | Book Page 225 | PDF Page 236] -->

This is not an especially simple function of $m$ and $n$, in general, but by noting that $C(1, n) = n$ and that
$$\begin{aligned}
C(m + 1, n + 1) - C(m, n) \\
&= 1 + C\bigl(\lfloor m/2\rfloor + 1, \lfloor n/2\rfloor + 1\bigr) - C\bigl(\lfloor m/2\rfloor, \lfloor n/2\rfloor\bigr), \quad \text{if } mn \ge 1,
\end{aligned}$$
we can derive the relation
$$C(m + 1, n + 1) - C(m, n) = \lfloor \lg m\rfloor + 2 + \bigl\lfloor n/2^{\lfloor \lg m\rfloor + 1}\bigr\rfloor, \quad \text{if } n \ge m \ge 1. \tag{5}$$
Consequently
$$C(m, m + r) = B(m) + m + R_m(r), \qquad \text{for } m \ge 0 \text{ and } r \ge 0, \tag{6}$$
where $B(m)$ is the "binary insertion" function $\sum_{k=1}^m \lceil \lg k\rceil$ of Eq. 5.3.1–(3), and where $R_m(r)$ denotes the sum of the first $m$ terms of the series
$$\left\lfloor \frac{r + 0}{1}\right\rfloor + \left\lfloor \frac{r + 1}{2}\right\rfloor + \left\lfloor \frac{r + 2}{4}\right\rfloor + \left\lfloor \frac{r + 3}{4}\right\rfloor + \left\lfloor \frac{r + 4}{8}\right\rfloor + \cdots + \left\lfloor \frac{r + j}{2^{\lfloor \lg j\rfloor + 1}}\right\rfloor + \cdots\,. \tag{7}$$
In particular, when $r = 0$ we have the important special case
$$C(m, m) = B(m) + m. \tag{8}$$
Furthermore if $t = \lceil \lg m\rceil$,
$$\begin{aligned}
R_m(r + 2^t) &= R_m(r) + 1 \cdot 2^{t-1} + 2 \cdot 2^{t-2} + \cdots + 2^{t-1} \cdot 2^0 + m \\
&= R_m(r) + m + t \cdot 2^{t-1}.
\end{aligned}$$
Hence $C(m, n + 2^t) - C(m, n)$ has a simple form, and
$$C(m, n) = \left(\frac{t}{2} + \frac{m}{2^t}\right)n + O(1), \qquad \text{for } m \text{ fixed, } n \to \infty, \, t = \lceil \lg m\rceil; \tag{9}$$
the $O(1)$ term is an eventually periodic function of $n$, with period length $2^t$. As $n \to \infty$ we have $C(n, n) = n \lg n + O(n)$, by Eq. (8) and exercise 5.3.1–15.

**Minimum-comparison networks.** Let $\hat{S}(n)$ be the minimum number of comparators needed in a sorting network for $n$ elements; clearly $\hat{S}(n) \ge S(n)$, where $S(n)$ is the minimum number of comparisons needed in an not-necessarily-oblivious sorting procedure (see Section 5.3.1). We have $\hat{S}(4) = 5 = S(4)$, so the new constraint causes no loss of efficiency when $n = 4$; but already when $n = 5$ it turns out that $\hat{S}(5) = 9$ while $S(5) = 7$. The problem of determining $\hat{S}(n)$ seems to be even harder than the problem of determining $S(n)$; even the asymptotic behavior of $\hat{S}(n)$ is still unknown.

It is interesting to trace the history of this problem, since each step was forged with some difficulty. Sorting networks were first explored by P. N. Armstrong, R. J. Nelson, and D. J. O'Connor, about 1954 [see *U.S. Patent 3029413*]; in the words of their patent attorney, "By the use of skill, it is possible to design economical $n$-line sorting switches using a reduced number of two-line sorting switches." After observing that $\hat{S}(n + 1) \le \hat{S}(n) + n$, they gave special constructions for $4 \le n \le 8$, using $5, 9, 12, 18$, and $19$ comparators, respectively.

<!-- [Vol. 3 | Book Page 226 | PDF Page 237] -->

Then Nelson worked together with R. C. Bose to show that $\hat{S}(2^n) \le 3^n - 2^n$ for all $n$; hence $\hat{S}(n) = O(n^{\lg 3}) = O(n^{1.585})$. Bose and Nelson published their interesting method in *JACM* **9** (1962), 282–296, where they conjectured that it was best possible; T. N. Hibbard [*JACM* **10** (1963), 142–150] found a similar but slightly simpler construction that used the same number of comparisons, thereby reinforcing the conjecture.

In 1964, R. W. Floyd and D. E. Knuth found a new way to approach the problem, leading to an asymptotic bound of the form $\hat{S}(n) = O\bigl(n^{1+c/\sqrt{\log n}}\bigr)$. Working independently, K. E. Batcher discovered the general merging strategy outlined above. Using a number of comparators defined by the recursion
$$c(1) = 0, \quad c(n) = c\bigl(\lceil n/2\rceil\bigr) + c\bigl(\lfloor n/2\rfloor\bigr) + C\bigl(\lceil n/2\rceil, \lfloor n/2\rfloor\bigr) \quad \text{for } n \ge 2, \tag{10}$$
he proved (see exercise 5.2.2–14) that
$$c(2^t) = (t^2 - t + 4)2^{t-2} - 1;$$
consequently $\hat{S}(n) = O\bigl(n(\log n)^2\bigr)$. Neither Floyd and Knuth nor Batcher published their constructions until some time later [*Notices of the Amer. Math. Soc.* **14** (1967), 283; *Proc. AFIPS Spring Joint Computer Conf.* **32** (1968), 307–314].

Several people have found ways to reduce the number of comparators used by Batcher's merge-exchange construction; the following table shows the best upper bounds currently known for $\hat{S}(n)$:
$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
c(n) & 0 & 1 & 3 & 5 & 9 & 12 & 16 & 19 & 26 & 31 & 37 & 41 & 48 & 53 & 59 & 63 \\
\multicolumn{1}{r@{\;\le\;}}{\hat{S}(n)} & 0 & 1 & 3 & 5 & 9 & 12 & 16 & 19 & 25 & 29 & 35 & 39 & 45 & 51 & 56 & 60
\end{array} \tag{11}$$
Since $\hat{S}(n) < c(n)$ for $8 < n \le 16$, merge exchange is nonoptimal for all $n > 8$. When $n \le 8$, merge exchange uses the same number of comparators as the construction of Bose and Nelson. Floyd and Knuth proved in 1964–1966 that the values listed for $\hat{S}(n)$ are *exact* when $n \le 8$ [see *A Survey of Combinatorial Theory* (North-Holland, 1973), 163–172]; the values of $\hat{S}(n)$ for $n > 8$ are still not known.

Constructions that lead to the values in (11) are shown in Fig. 49. The network for $n = 9$, based on an interesting three-way merge, was found by R. W. Floyd in 1964; its validity can be established by using the general principle described in exercise 27. The network for $n = 10$ was discovered by A. Waksman in 1969, by regarding the inputs as permutations of $\{1, 2, \ldots, 10\}$ and trying to reduce as much as possible the number of values that can appear on each line at a given stage, while maintaining some symmetry.

The network shown for $n = 13$ has quite a different pedigree: Hughes Juillé [*Lecture Notes in Comp. Sci.* **929** (1995), 246–260] used a computer program to construct it, by simulating an evolutionary process of genetic breeding. The network exhibits no obvious rhyme or reason, but it works — and it's shorter than any other construction devised so far by human ratiocination.

A 62-comparator sorting network for 16 elements was found by G. Shapiro in 1969, and this was rather surprising since Batcher's method (63 comparisons)

<!-- [Vol. 3 | Book Page 227 | PDF Page 238] -->

![Fig. 49. Efficient sorting networks.](../../assets/vol3/fig_49_efficient_sorting_networks.png)

**Fig. 49.** Efficient sorting networks.

would appear to be at its best when $n$ is a power of $2$. Soon after hearing of Shapiro's construction, M. W. Green tripled the amount of surprise by finding the 60-comparison sorter in Fig. 49. The first portion of Green's construction is fairly easy to understand; after the 32 comparison/interchanges to the left of the dotted line have been made, the lines can be labeled with the 16 subsets of $\{a, b, c, d\}$, in such a way that the line labeled $s$ is known to contain a number less than or equal to the contents of the line labeled $t$ whenever $s$ is a subset of $t$. The state of the sort at this point is discussed further in exercise 32. Comparisons made on subsequent levels of Green's network become increasingly mysterious, however, and as yet nobody has seen how to generalize the construction in order to obtain correspondingly efficient networks for higher values of $n$.

Shapiro and Green also discovered the network shown for $n = 12$. When $n = 11$, $14$, or $15$, good networks can be found by removing the bottom line of the network for $n + 1$, together with all comparators touching that line.

<!-- [Vol. 3 | Book Page 228 | PDF Page 239] -->

The best sorting network currently known for 256 elements, due to D. Van Voorhis, shows that $\hat{S}(256) \le 3651$, compared to $3839$ by Batcher's method. [See R. L. Drysdale and F. H. Young, *SICOMP* **4** (1975), 264–270.] As $n \to \infty$, it turns out in fact that $\hat{S}(n) = O(n \log n)$; this astonishing upper bound was proved by Ajtai, Komlós, and Szemerédi in *Combinatorica* **3** (1983), 1–19. The networks they constructed are not of practical interest, since many comparators were introduced just to save a factor of $\log n$; Batcher's method is much better, unless $n$ exceeds the total memory capacity of all computers on earth! But the theorem of Ajtai, Komlós, and Szemerédi does establish the true asymptotic growth rate of $\hat{S}(n)$, up to a constant factor.

**Minimum-time networks.** In physical realizations of sorting networks, and on parallel computers, it is possible to do nonoverlapping comparison-exchanges at the same time; therefore it is natural to try to minimize the delay time. A moment's reflection shows that the delay time of a sorting network is equal to the maximum number of comparators in contact with any "path" through the network, if we define a path to consist of any left-to-right route that possibly switches lines at the comparators. We can put a sequence number on each comparator indicating the earliest time it can be executed; this is one higher than the maximum of the sequence numbers of the comparators that occur earlier on its input lines. (See Fig. 50(a); part (b) of the figure shows the same network redrawn so that each comparison is done at the earliest possible moment.)

![Fig. 50. Doing each comparison at the earliest possible time.](../../assets/vol3/fig_50_earliest_possible_time.png)

**Fig. 50.** Doing each comparison at the earliest possible time.

Batcher's odd-even merging network described above takes $T_B(m, n)$ units of time, where $T_B(m, 0) = T_B(0, n) = 0$, $T_B(1, 1) = 1$, and
$$T_B(m, n) = 1 + \max\bigl(T_B(\lfloor m/2\rfloor, \lfloor n/2\rfloor),\, T_B(\lceil m/2\rceil, \lceil n/2\rceil)\bigr) \quad \text{for } mn \ge 2.$$
We can use these relations to prove that $T_B(m, n + 1) \ge T_B(m, n)$, by induction; hence $T_B(m, n) = 1 + T_B(\lceil m/2\rceil, \lceil n/2\rceil)$ for $mn \ge 2$, and it follows that
$$T_B(m, n) = 1 + \bigl\lceil \lg\max(m, n)\bigr\rceil, \qquad \text{for } mn \ge 1. \tag{12}$$
Exercise 5 shows that Batcher's sorting method therefore has a delay time of
$$\binom{1 + \lceil \lg n\rceil}{2}. \tag{13}$$

Let $\hat{T}(n)$ be the minimum achievable delay time in any sorting network for $n$ elements. It is possible to improve some of the networks described above so

<!-- [Vol. 3 | Book Page 229 | PDF Page 240] -->

![Fig. 51. Sorting networks that are the fastest known, when comparisons are performed in parallel.](../../assets/vol3/fig_51_fastest_sorting_networks.png)

**Fig. 51.** Sorting networks that are the fastest known, when comparisons are performed in parallel.

that they have smaller delay time but use no more comparators, as shown for $n = 6$ and $n = 9$ in Fig. 51, and for $n = 10$ in exercise 7. Still smaller delay time can be achieved if we add one or two extra comparator modules, as shown in the remarkable networks for $n = 10$, $12$, and $16$ in Fig. 51. These constructions yield the following upper bounds on $\hat{T}(n)$ for small $n$:
$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
\multicolumn{1}{r@{\;\le\;}}{\hat{T}(n)} & 0 & 1 & 3 & 3 & 5 & 5 & 6 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & 9 & 9
\end{array} \tag{14}$$
For $n \le 10$ the values given here are known to be exact (see exercise 4). The networks in Fig. 51 merit careful study, because it is by no means obvious that they always sort; they were discovered in 1969–1971 by G. Shapiro ($n = 6, 9, 12$) and D. Van Voorhis ($n = 10, 16$).

<!-- [Vol. 3 | Book Page 230 | PDF Page 241] -->

**Merging networks.** Let $\hat{M}(m, n)$ denote the minimum number of comparator modules needed in a network that merges $m$ elements $x_1 \le \cdots \le x_m$ with $n$ elements $y_1 \le \cdots \le y_n$ to form the sorted sequence $z_1 \le \cdots \le z_{m+n}$. At present no merging networks have been discovered that are superior to the odd-even merge described above; hence the function $C(m, n)$ in (6) represents the best upper bound known for $\hat{M}(m, n)$.

R. W. Floyd has discovered an interesting way to find *lower* bounds for this merging problem.

**Theorem F.** $\hat{M}(2n, 2n) \ge 2\hat{M}(n, n) + n$, *for all* $n \ge 1$.

*Proof.* Consider a network with $\hat{M}(2n, 2n)$ comparator modules, capable of sorting all input sequences $\langle z_1, \ldots, z_{4n}\rangle$ such that $z_1 \le z_3 \le \cdots \le z_{4n-1}$ and $z_2 \le z_4 \le \cdots \le z_{4n}$. We may assume that each module replaces $(z_i, z_j)$ by $\bigl(\min(z_i, z_j), \max(z_i, z_j)\bigr)$, for some $i < j$ (see exercise 16). The comparators can therefore be divided into three classes:
- a) $i \le 2n$ and $j \le 2n$.
- b) $i > 2n$ and $j > 2n$.
- c) $i \le 2n$ and $j > 2n$.

Class (a) must contain at least $\hat{M}(n, n)$ comparators, since $z_{2n+1}, z_{2n+2}, \ldots, z_{4n}$ may be already in their final position when the merge starts; similarly, there are at least $\hat{M}(n, n)$ comparators in class (b). Furthermore the input sequence $\langle 0, 1, 0, 1, \ldots, 0, 1\rangle$ shows that class (c) contains at least $n$ comparators, since $n$ zeros must move from $\{z_{2n+1}, \ldots, z_{4n}\}$ to $\{z_1, \ldots, z_{2n}\}$. $\blacksquare$

Repeated use of Theorem F proves that $\hat{M}(2^m, 2^m) \ge \frac{1}{2}(m + 2)2^m$; hence $\hat{M}(n, n) \ge \frac{1}{2}n \lg n + O(n)$. We know from Theorem 5.3.2M that merging *without* the network restriction requires only $M(n, n) = 2n - 1$ comparisons; hence we have proved that merging with networks is intrinsically harder than merging in general.

The odd-even merge shows that
$$\hat{M}(m, n) \le C(m, n) = \frac{1}{2}(m + n)\lg\min(m, n) + O(m + n).$$
P. B. Miltersen, M. Paterson, and J. Tarui [*JACM* **43** (1996), 147–165] have improved Theorem F by establishing the lower bound
$$\hat{M}(m, n) \ge \frac{1}{2}\bigl((m + n)\lg(m + 1) - m/\ln 2\bigr) \qquad \text{for } 1 \le m \le n.$$
Consequently $\hat{M}(m, n) = \frac{1}{2}(m + n)\lg\min(m, n) + O(m + n)$.

The exact formula $\hat{M}(2, n) = C(2, n) = \lceil \frac{3}{2}n\rceil$ has been proved by A. C. Yao and F. F. Yao [*JACM* **23** (1976), 566–571]. The value of $\hat{M}(m, n)$ is also known to equal $C(m, n)$ for $m = n \le 5$; see exercise 9.

**Bitonic sorting.** When simultaneous comparisons are allowed, we have seen in Eq. (12) that the odd-even merge uses $\lceil \lg(2n)\rceil$ units of delay time, when $1 \le m \le n$. Batcher has devised another type of network for merging, called a

<!-- [Vol. 3 | Book Page 231 | PDF Page 242] -->

![Fig. 52. Batcher's bitonic sorter of order 7.](../../assets/vol3/fig_52_bitonic_sorter_7.png)

**Fig. 52.** Batcher's bitonic sorter of order 7.

*bitonic sorter*, which lowers the delay time to $\lceil \lg(m + n)\rceil$ although it requires more comparator modules. [See *U.S. Patent 3428946* (1969).]

Let us say that a sequence $\langle z_1, \ldots, z_p\rangle$ of $p$ numbers is *bitonic* if $z_1 \ge \cdots \ge z_k \le \cdots \le z_p$ for some $k$, $1 \le k \le p$. (Compare this with the ordinary definition of "monotonic" sequences.) A bitonic sorter of order $p$ is a comparator network that is capable of sorting any bitonic sequence of length $p$ into nondecreasing order. The problem of merging $x_1 \le \cdots \le x_m$ with $y_1 \le \cdots \le y_n$ is a special case of the bitonic sorting problem, since merging can be done by applying a bitonic sorter of order $m + n$ to the sequence $\langle x_m, \ldots, x_1, y_1, \ldots, y_n\rangle$.

Notice that when a sequence $\langle z_1, \ldots, z_p\rangle$ is bitonic, so are all of its subsequences. Shortly after Batcher discovered the odd-even merging networks, he observed that we can construct a bitonic sorter of order $p$ in an analogous way, by first sorting the bitonic subsequences $\langle z_1, z_3, z_5, \ldots\rangle$ and $\langle z_2, z_4, z_6, \ldots\rangle$ independently, then comparing and interchanging $z_1:z_2$, $z_3:z_4$, $\ldots\,$. (See exercise 10 for a proof.) If $C'(p)$ is the corresponding number of comparator modules, we have
$$C'(p) = C'\bigl(\lceil p/2\rceil\bigr) + C'\bigl(\lfloor p/2\rfloor\bigr) + \lfloor p/2\rfloor, \qquad \text{for } p \ge 2; \tag{15}$$
and the delay time is clearly $\lceil \lg p\rceil$. Figure 52 shows the bitonic sorter of order 7 constructed in this way: It can be used as a $(3, 4)$- as well as a $(2, 5)$-merging network, with three units of delay; the odd-even merge for $m = 2$ and $n = 5$ saves one comparator but adds one more level of delay.

Batcher's bitonic sorter of order $2^t$ is particularly interesting; it consists of $t$ levels of $2^{t-1}$ comparators each. If we number the input lines $z_0, z_1, \ldots, z_{2^t-1}$, element $z_i$ is compared to $z_j$ on level $l$ if and only if $i$ and $j$ differ only in the $l$th most significant bit of their binary representations. This simple structure leads to parallel sorting networks that are as fast as merge exchange, Algorithm 5.2.2M, but considerably easier to implement. (See exercises 11 and 13.)

Bitonic merging is optimum, in the sense that no parallel merging method based on simultaneous disjoint comparisons can sort in fewer than $\lceil \lg(m + n)\rceil$ stages, whether it works obliviously or not. (See exercise 46.) Another way to achieve this optimum time, with fewer comparisons but a slightly more complicated control logic, is discussed in exercise 57.

When $1 \le m \le n$, the $n$th smallest output of an $(m, n)$ merging network depends on $2m + [m < n]$ of the inputs (see exercise 29). If it can be computed by comparators with $l$ levels of delay, it involves at most $2^l$ of the inputs; hence $2^l \ge 2m + [m < n]$, and $l \ge \bigl\lceil \lg\bigl(2m + [m < n]\bigr)\bigr\rceil$. Batcher has shown [Report GER-14122 (Akron, Ohio: Goodyear Aerospace Corporation, 1968)] that this

<!-- [Vol. 3 | Book Page 232 | PDF Page 243] -->

![Fig. 53. Merging one item with six others, with multiple fanout, in order to achieve the minimum possible delay time.](../../assets/vol3/fig_53_merging_multiple_fanout.png)

**Fig. 53.** Merging one item with six others, with multiple fanout, in order to achieve the minimum possible delay time.

minimum delay time is achievable if we allow "multiple fanout" in the network, namely the splitting of lines so that the same number is fed to many modules at once. For example, one of his networks, capable of merging one item with $n$ others after only two levels of delay, is illustrated for $n = 6$ in Fig. 53. Of course, networks with multiple fanout do not conform to our conventions, and it is fairly easy to see that any $(1, n)$ merging network without multiple fanout must have a delay time of $\lg(n + 1)$ or more. (See exercise 45.)

**Selection networks.** We can also use networks to approach the problem of Section 5.3.3. Let $\hat{U}_t(n)$ denote the minimum number of comparators required in a network that moves the $t$ largest of $n$ distinct inputs into $t$ specified output lines; the numbers are allowed to appear in any order on these output lines. Let $\hat{V}_t(n)$ denote the minimum number of comparators required to move the $t$th largest of $n$ distinct inputs into a specified output line; and let $\hat{W}_t(n)$ denote the minimum number of comparators required to move the $t$ largest of $n$ distinct inputs into $t$ specified output lines in nondecreasing order. It is not difficult to deduce (see exercise 17) that
$$\hat{U}_t(n) \le \hat{V}_t(n) \le \hat{W}_t(n). \tag{16}$$

Suppose first that we have $2t$ elements $\langle x_1, \ldots, x_{2t}\rangle$ and we wish to select the largest $t$. V. E. Alekseev [*Kibernetika* **5**, 5 (1969), 99–103] has observed that we can do the job by first sorting $\langle x_1, \ldots, x_t\rangle$ and $\langle x_{t+1}, \ldots, x_{2t}\rangle$, then comparing and interchanging
$$x_1:x_{2t}, \qquad x_2:x_{2t-1}, \qquad \ldots, \qquad x_t:x_{t+1}. \tag{17}$$
Since none of these pairs can contain more than one of the largest $t$ elements (why?), Alekseev's procedure must select the largest $t$ elements.

If we want to select the $t$ largest of $nt$ elements, we can apply Alekseev's procedure $n - 1$ times, eliminating $t$ elements each time; hence
$$\hat{U}_t(nt) \le (n - 1)\bigl(2\hat{S}(t) + t\bigr). \tag{18}$$

<!-- [Vol. 3 | Book Page 233 | PDF Page 244] -->

![Fig. 54. Separating the largest four from the smallest four. (Numbers on these lines are used in the proof of Theorem A.)](../../assets/vol3/fig_54_separating_four_from_four.png)

**Fig. 54.** Separating the largest four from the smallest four. (Numbers on these lines are used in the proof of Theorem A.)

Alekseeev also derived an interesting *lower* bound for the selection problem:

**Theorem A.** $\hat{U}_t(n) \ge (n - t)\lceil \lg(t + 1)\rceil$.

*Proof.* It is most convenient to consider the equivalent problem of selecting the *smallest* $t$ elements. We can attach numbers $(l, u)$ to each line of a comparator network, as shown in Fig. 54, where $l$ and $u$ denote respectively the minimum and maximum values that can appear at that position when the input is a permutation of $\{1, 2, \ldots, n\}$. Let $l_i$ and $l_j$ be the lower bounds on lines $i$ and $j$ before a comparison of $x_i:x_j$, and let $l'_i$ and $l'_j$ be the corresponding lower bounds after the comparison. It is obvious that $l'_i = \min(l_i, l_j)$; exercise 24 proves the (nonobvious) relation
$$l'_j \le l_i + l_j. \tag{19}$$

![Fig. 55. Another interpretation for the network of Fig. 54.](../../assets/vol3/fig_55_another_interpretation_fig_54.png)

**Fig. 55.** Another interpretation for the network of Fig. 54.

Now let us reinterpret the network operations in another way (see Fig. 55): All input lines are assumed to contain zero, and each "comparator" now places the smaller of its inputs on the upper line and the larger *plus one* on the lower line. The resulting numbers $\langle m_1, m_2, \ldots, m_n\rangle$ have the property that
$$2^{m_i} \ge l_i \tag{20}$$

<!-- [Vol. 3 | Book Page 234 | PDF Page 245] -->

**Table 1**
COMPARISONS NEEDED IN SELECTION NETWORKS ($\hat{U}_t(n),\, \hat{V}_t(n),\, \hat{W}_t(n)$)

| | $t = 1$ | $t = 2$ | $t = 3$ | $t = 4$ | $t = 5$ | $t = 6$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $n = 1$ | $(0, 0, 0)$ | | | | | |
| $n = 2$ | $(1, 1, 1)$ | $(0, 1, 1)$ | | | | |
| $n = 3$ | $(2, 2, 2)$ | $(2, 3, 3)$ | $(0, 2, 3)$ | | | |
| $n = 4$ | $(3, 3, 3)$ | $(4, 5, 5)$ | $(3, 5, 5)$ | $(0, 3, 5)$ | | |
| $n = 5$ | $(4, 4, 4)$ | $(6, 7, 7)$ | $(6, 7, 8)$ | $(4, 7, 9)$ | $(0, 4, 9)$ | |
| $n = 6$ | $(5, 5, 5)$ | $(8, 9, 9)$ | $(8, 10, 10)$ | $(8, 10, 12)$ | $(5, 9, 12)$ | $(0, 5, 12)$ |

throughout the network, since this holds initially and it is preserved by each comparator because of (19). Furthermore, the final value of
$$m_1 + m_2 + \cdots + m_n$$
is the total number of comparators in the network, since each comparator adds unity to this sum.

If the network selects the smallest $t$ numbers, $n - t$ of the $l_i$ are $\ge t + 1$; hence $n - t$ of the $m_i$ must be $\ge \lceil \lg(t + 1)\rceil$. $\blacksquare$

The lower bound in Theorem A turns out to be exact when $t = 1$ and when $t = 2$ (see exercise 19). Table 1 gives some values of $\hat{U}_t(n)$, $\hat{V}_t(n)$, and $\hat{W}_t(n)$ for small $t$ and $n$. Andrew Yao [Ph.D. thesis, U. of Illinois (1975)] determined the asymptotic behavior of $\hat{U}_t(n)$ for fixed $t$, by showing that $\hat{U}_3(n) = 2n + \lg n + O(1)$ and $\hat{U}_t(n) = n\lceil \lg(t + 1)\rceil + O\bigl((\log n)^{\lfloor \lg t\rfloor}\bigr)$ as $n \to \infty$; the minimum delay time is $\lg n + \lfloor \lg t\rfloor \lg \lg n + O(\log \log \log n)$. N. Pippenger [*SICOMP* **20** (1991), 878–887] has proved by nonconstructive methods that for any $\epsilon > 0$ there exist selection networks with $\hat{U}_{\lfloor n/2\rfloor}(n) \le (2 + \epsilon)n \lg n$, whenever $n$ is sufficiently large (depending on $\epsilon$).

### EXERCISES — First Set

Several of the following exercises develop the theory of sorting networks in detail, and it is convenient to introduce some notation. We let $[i:j]$ stand for a comparison/interchange module. A network with $n$ inputs and $r$ comparator modules is written $[i_1:j_1][i_2:j_2]\ldots[i_r:j_r]$, where each of the $i$'s and $j$'s is $\le n$; we shall call it an *$n$-network* for short. A network is called *standard* if $i_q < j_q$ for $1 \le q \le r$. Thus, for example, Fig. 44 on page 221 depicts a standard 4-network, denoted by the comparator sequence $[1:2][3:4][1:3][2:4][2:3]$.

The text's convention for drawing network diagrams represents only standard networks; all comparators $[i:j]$ are represented by a line from $i$ to $j$, where $i < j$. When nonstandard networks must be drawn, we can use an *arrow* from $i$ to $j$, indicating that the larger number goes to the point of the arrow. For example, Fig. 56 illustrates a nonstandard network for 16 elements, whose comparators are $[1:2][4:3][5:6][8:7]$ etc. Exercise 11 proves that Fig. 56 is a sorting network.

If $x = \langle x_1, \ldots, x_n\rangle$ is an $n$-vector and $\alpha$ is an $n$-network, we write $x\alpha$ for the vector of numbers $\langle (x\alpha)_1, \ldots, (x\alpha)_n\rangle$ produced by the network. For brevity, we also let $a \vee b = \max(a, b)$, $a \wedge b = \min(a, b)$, $\bar{a} = 1 - a$. Thus $(x[i:j])_i = x_i \wedge x_j$, $(x[i:j])_j = x_i \vee x_j$,

<!-- [Vol. 3 | Book Page 235 | PDF Page 246] -->

![Fig. 56. A nonstandard sorting network based on bitonic sorting.](../../assets/vol3/fig_56_nonstandard_bitonic_network.png)

**Fig. 56.** A nonstandard sorting network based on bitonic sorting.

and $(x[i:j])_k = x_k$ when $i \ne k \ne j$. We say $\alpha$ is a *sorting network* if $(x\alpha)_i \le (x\alpha)_{i+1}$ for all $x$ and for $1 \le i < n$.

The symbol $e^{(i)}$ stands for a vector that has $1$ in position $i$, $0$ elsewhere; thus $(e^{(i)})_j = \delta_{ij}$. The symbol $D_n$ stands for the set of all $2^n$ $n$-place vectors of $0$s and $1$s, and $P_n$ stands for the set of all $n!$ vectors that are permutations of $\{1, 2, \ldots, n\}$. We write $x \wedge y$ and $x \vee y$ for the vectors $\langle x_1 \wedge y_1, \ldots, x_n \wedge y_n\rangle$ and $\langle x_1 \vee y_1, \ldots, x_n \vee y_n\rangle$, and we write $x \le y$ if $x_i \le y_i$ for all $i$. Thus $x \le y$ if and only if $x \vee y = y$ if and only if $x \wedge y = x$. If $x$ and $y$ are in $D_n$, we say that $x$ *covers* $y$ if $x = (y \vee e^{(i)}) \ne y$ for some $i$. Finally for all $x$ in $D_n$ we let $\nu(x)$ be the number of $1$s in $x$, and $\zeta(x)$ the number of $0$s; thus $\nu(x) + \zeta(x) = n$.

**1.** $[20]$ Draw a network diagram for the odd-even merge when $m = 3$ and $n = 5$.

**2.** $[22]$ Show that V. Pratt's sorting algorithm (exercise 5.2.1–30) leads to a sorting network for $n$ elements that has approximately $(\log_2 n)(\log_3 n)$ levels of delay. Draw the corresponding network for $n = 12$.

**3.** $[M20]$ (K. E. Batcher.) Find a simple relation between $C(m, m - 1)$ and $C(m, m)$.

**► 4.** $[M23]$ Prove that $\hat{T}(6) = 5$.

**5.** $[M16]$ Prove that (13) is the delay time associated with the sorting network outlined in (10).

**6.** $[28]$ Let $T(n)$ be the minimum number of stages needed to sort $n$ distinct numbers by making *simultaneous disjoint comparisons* (without necessarily obeying the network constraint); such comparisons can be represented as a node containing a set of pairs $\{i_1:j_1, i_2:j_2, \ldots, i_r:j_r\}$ where $i_1, j_1, i_2, j_2, \ldots, i_r, j_r$ are distinct, with $2^r$ branches below this node for the respective cases
$$\begin{aligned}
\langle K_{i_1} < K_{j_1},\; K_{i_2} < K_{j_2},\; \ldots,\; K_{i_r} < K_{j_r}\rangle, & \\
\langle K_{i_1} > K_{j_1},\; K_{i_2} < K_{j_2},\; \ldots,\; K_{i_r} < K_{j_r}\rangle, & \qquad \text{etc.}
\end{aligned}$$
Prove that $T(5) = T(6) = 5$.

<!-- [Vol. 3 | Book Page 236 | PDF Page 247] -->

![Fig. 57. Sorting 16 elements with perfect shuffles.](../../assets/vol3/fig_57_sorting_16_perfect_shuffles.png)

**Fig. 57.** Sorting 16 elements with perfect shuffles.

<!-- [Vol. 3 | Book Page 237 | PDF Page 248] -->

**7.** $[25]$ Show that if the final three comparators of the network for $n = 10$ in Fig. 49 are replaced by the "weaker" sequence $[5:6][4:5][6:7]$, the network will still sort.

**8.** $[M20]$ Prove that $\hat{M}(m_1 + m_2, n_1 + n_2) \ge \hat{M}(m_1, n_1) + \hat{M}(m_2, n_2) + \min(m_1, n_2)$, for $m_1, m_2, n_1, n_2 \ge 0$.

**9.** $[M25]$ (R. W. Floyd.) Prove that $\hat{M}(3, 3) = 6$, $\hat{M}(4, 4) = 9$, $\hat{M}(5, 5) = 13$.

**10.** $[M22]$ Prove that Batcher's bitonic sorter, as defined in the remarks preceding (15), is valid. [*Hint:* It is only necessary to prove that all sequences consisting of $k$ $1$s followed by $l$ $0$s followed by $n - k - l$ $1$s will be sorted.]

**11.** $[M23]$ Prove that Batcher's bitonic sorter of order $2^t$ will not only sort sequences $\langle z_0, z_1, \ldots, z_{2^t-1}\rangle$ for which $z_0 \ge \cdots \ge z_k \le \cdots \le z_{2^t-1}$, it also will sort any sequence for which $z_0 \le \cdots \le z_k \ge \cdots \ge z_{2^t-1}$. [As a consequence, the network in Fig. 56 will sort 16 elements, since each stage consists of bitonic sorters or reverse-order bitonic sorters, applied to sequences that have been sorted in opposite directions.]

**12.** $[M20]$ Prove or disprove: If $x$ and $y$ are bitonic sequences of the same length, so are $x \vee y$ and $x \wedge y$.

**► 13.** $[24]$ (H. S. Stone.) Show that a sorting network for $2^t$ elements can be constructed by following the pattern illustrated for $t = 4$ in Fig. 57. Each of the $t^2$ steps in this scheme consists of a "perfect shuffle" of the first $2^{t-1}$ elements with the last $2^{t-1}$, followed by simultaneous operations performed on $2^{t-1}$ pairs of adjacent elements. Each of the latter operations is either "$0$" (no operation), "$+$" (a standard comparator module), or "$-$" (a reverse comparator module). The sorting proceeds in $t$ stages of $t$ steps each; during the last stage all operations are "$+$". During stage $s$, for $s < t$, we do $t - s$ steps in which all operations are "$0$", followed by $s$ steps in which the operations within step $q$ consist alternately of $2^{q-1}$ "$+$" followed by $2^{q-1}$ "$-$", for $q = 1, 2, \ldots, s$.

[Note that this sorting scheme could be performed by a fairly simple device whose circuitry performs one "shuffle-and-operate" step and feeds the output lines back into the input. The first three steps in Fig. 57 could of course be eliminated; they have been retained only to make the pattern clear. Stone notes that the same pattern "shuffle/operate" occurs in several other algorithms, such as the fast Fourier transform (see 4.6.4–(40)).]

**► 14.** $[M27]$ (V. E. Alekseev.) Let $\alpha = [i_1:j_1]\ldots[i_r:j_r]$ be an $n$-network; for $1 \le s \le r$ we define $\alpha^s = [i'_1:j'_1]\ldots[i'_{s-1}:j'_{s-1}][i_s:j_s]\ldots[i_r:j_r]$, where the $i'_k$ and $j'_k$ are obtained from $i_k$ and $j_k$ by changing $i_s$ to $j_s$ and changing $j_s$ to $i_s$ wherever they appear. For example, if $\alpha = [1:2][3:4][1:3][2:4][2:3]$, then $\alpha^4 = [1:4][3:2][1:3][2:4][2:3]$.
- a) Prove that $D_n\alpha = D_n(\alpha^s)$.
- b) Prove that $(\alpha^s)^t = (\alpha^t)^s$.
- c) A *conjugate* of $\alpha$ is any network of the form $\bigl(\ldots((\alpha^{s_1})^{s_2})\ldots\bigr)^{s_k}$. Prove that $\alpha$ has at most $2^{r-1}$ conjugates.
- d) Let $g_\alpha(x) = [x \in D_n\alpha]$, and let $f_\alpha(x) = (\bar{x}_{i_1} \vee x_{j_1}) \wedge \cdots \wedge (\bar{x}_{i_r} \vee x_{j_r})$. Prove that $g_\alpha(x) = \bigvee \{f_{\alpha'}(x) \mid \alpha' \text{ is a conjugate of } \alpha\}$.
- e) Let $G_\alpha$ be the directed graph with vertices $\{1, \ldots, n\}$ and with arcs $i_s \to j_s$ for $1 \le s \le r$. Prove that $\alpha$ is a sorting network if and only if $G_{\alpha'}$ has an oriented path from $i$ to $i + 1$ for $1 \le i < n$ and for all $\alpha'$ conjugate to $\alpha$. [This condition is somewhat remarkable, since $G_\alpha$ does not depend on the order of the comparators in $\alpha$.]

**15.** $[20]$ Find a nonstandard sorting network for four elements that has only five comparator modules.

<!-- [Vol. 3 | Book Page 238 | PDF Page 249] -->

**16.** $[M22]$ Prove that the following algorithm transforms any sorting network $[i_1:j_1]\ldots[i_r:j_r]$ into a standard sorting network of the same length:
- **T1.** Let $q$ be the smallest index such that $i_q > j_q$. If no such index exists, stop.
- **T2.** Change all occurrences of $i_q$ to $j_q$, and all occurrences of $j_q$ to $i_q$, in all comparators $[i_s:j_s]$ for $q \le s \le r$. Return to T1. $\blacksquare$

Thus, $[4:1][3:2][1:3][2:4][1:2][3:4]$ is first transformed into $[1:4][3:2][4:3][2:1][4:2][3:1]$, then $[1:4][2:3][4:2][3:1][4:3][2:1]$, then $[1:4][2:3][2:4][3:1][2:3][4:1]$, etc., until the standard network $[1:4][2:3][2:4][1:3][1:2][3:4]$ is obtained.

**17.** $[M25]$ Let $D_{tn}$ be the set of all $\binom{n}{t}$ sequences $\langle x_1, \ldots, x_n\rangle$ of $0$s and $1$s having exactly $t$ $1$s. Show that $\hat{U}_t(n)$ is the minimum number of comparators needed in a network that sorts all the elements of $D_{tn}$; $\hat{V}_t(n)$ is the minimum number needed to sort $D_{tn} \cup D_{(t-1)n}$; and $\hat{W}_t(n)$ is the minimum number needed to sort $\bigcup_{0\le k\le t} D_{kn}$.

**► 18.** $[M20]$ Prove that a network that finds the median of $2t - 1$ elements requires at least $(t - 1)\lceil \lg(t + 1)\rceil + \lceil \lg t\rceil$ comparator modules. [*Hint:* See the proof of Theorem A.]

**19.** $[M22]$ Prove that $\hat{U}_2(n) = 2n - 4$ and $\hat{V}_2(n) = 2n - 3$, for all $n \ge 2$.

**20.** $[24]$ Prove that $\hat{V}_3(5) = 7$.

**21.** $[21]$ True or false: Inserting a new standard comparator into any standard sorting network yields another standard sorting network.

**22.** $[M17]$ Let $\alpha$ be any $n$-network, and let $x$ and $y$ be $n$-vectors.
- a) Prove that $x \le y$ implies that $x\alpha \le y\alpha$.
- b) Prove that $x \cdot y \le (x\alpha) \cdot (y\alpha)$, where $x \cdot y$ denotes the dot product $x_1 y_1 + \cdots + x_n y_n$.

**23.** $[M18]$ Let $\alpha$ be an $n$-network. Prove that there is a permutation $p \in P_n$ such that $(p\alpha)_i = j$ if and only if there are vectors $x$ and $y$ in $D_n$ such that $x$ covers $y$, $(x\alpha)_i = 1$, $(y\alpha)_i = 0$ and $\zeta(y) = j$.

**► 24.** $[M21]$ (V. E. Alekseev.) Let $\alpha$ be an $n$-network, and for $1 \le k \le n$ let
$$l_k = \min\{(p\alpha)_k \mid p \in P_n\}, \qquad u_k = \max\{(p\alpha)_k \mid p \in P_n\}$$
denote the lower and upper bounds on the range of values that may appear in line $k$ of the output. Let $l'_k$ and $u'_k$ be defined similarly for the network $\alpha' = \alpha[i:j]$. Prove that
$$l'_i = l_i \wedge l_j, \qquad l'_j \le l_i + l_j, \qquad u'_i \ge u_i + u_j - (n + 1), \qquad u'_j = u_i \vee u_j.$$
[*Hint:* Given vectors $x$ and $y$ in $D_n$ with $(x\alpha)_i = (y\alpha)_j = 0$, $\zeta(x) = l_i$, and $\zeta(y) = l_j$, find a vector $z$ in $D_n$ with $(z\alpha')_j = 0$, $\zeta(z) \le l_i + l_j$.]

**25.** $[M30]$ Let $l_k$ and $u_k$ be as defined in exercise 24. Prove that all integers between $l_k$ and $u_k$ inclusive are in the set $\{(p\alpha)_k \mid p \in P_n\}$.

**26.** $[M24]$ (R. W. Floyd.) Let $\alpha$ be an $n$-network. Prove that one can determine the set $D_n\alpha = \{x\alpha \mid x \in D_n\}$ from the set $P_n\alpha = \{p\alpha \mid p \in P_n\}$; conversely, $P_n\alpha$ can be determined from $D_n\alpha$.

**► 27.** $[M20]$ Let $x$ and $y$ be vectors, and let $x\alpha$ and $y\alpha$ be sorted. Prove that $(x\alpha)_i \le (y\alpha)_j$ if and only if, for every choice of $j$ elements from $y$, we can choose $i$ elements from $x$ such that every chosen $x$ element is $\le$ some chosen $y$ element. Use this principle to prove that *if we sort the rows of any matrix, then sort the columns, the rows will remain in order.*

<!-- [Vol. 3 | Book Page 239 | PDF Page 250] -->

**► 28.** $[M20]$ The following diagram illustrates the fact that we can systematically write down formulas for the contents of all lines in a sorting network in terms of the inputs:

![Formulas for the contents of all lines in a sorting network](../../assets/vol3/fig_p239_ex28_network_formulas.png)

Using the commutative laws $x \wedge y = y \wedge x$, $x \vee y = y \vee x$, the associative laws $x \wedge (y \wedge z) = (x \wedge y) \wedge z$, $x \vee (y \vee z) = (x \vee y) \vee z$, the distributive laws $x \wedge (y \vee z) = (x \wedge y) \vee (x \wedge z)$, $x \vee (y \wedge z) = (x \vee y) \wedge (x \vee z)$, the absorption laws $x \wedge (x \vee y) = x \vee (x \wedge y) = x$, and the idempotent laws $x \wedge x = x \vee x = x$, we can reduce the formulas at the right of this network to $(a \wedge b \wedge c \wedge d)$, $(a \wedge b \wedge c) \vee (a \wedge b \wedge d) \vee (a \wedge c \wedge d) \vee (b \wedge c \wedge d)$, $(a \wedge b) \vee (a \wedge c) \vee (a \wedge d) \vee (b \wedge c) \vee (b \wedge d) \vee (c \wedge d)$, and $a \vee b \vee c \vee d$, respectively.

Prove that, in general, the $t$th largest element of $\{x_1, \ldots, x_n\}$ is given by the "elementary symmetric function"
$$\sigma_t(x_1, \ldots, x_n) = \bigvee \{x_{i_1} \wedge x_{i_2} \wedge \cdots \wedge x_{i_t} \mid 1 \le i_1 < i_2 < \cdots < i_t \le n\}.$$
[There are $\binom{n}{t}$ terms being $\vee$'d together. Thus the problem of finding minimum-cost sorting networks is equivalent to the problem of computing the elementary symmetric functions with a minimum of "and/or" circuits, where at every stage we are required to replace two quantities $\phi$ and $\psi$ by $\phi \wedge \psi$ and $\phi \vee \psi$.]

**29.** $[M20]$ Given that $x_1 \le x_2 \le x_3$ and $y_1 \le y_2 \le y_3 \le y_4 \le y_5$, and that $z_1 \le z_2 \le \cdots \le z_8$ is the result of merging the $x$'s with the $y$'s, find formulas for each of the $z$'s in terms of the $x$'s and the $y$'s, using the operators $\wedge$ and $\vee$.

**30.** $[HM24]$ Prove that any formula involving $\wedge$ and $\vee$ and the independent variables $\{x_1, \ldots, x_n\}$ can be reduced using the identities in exercise 28 to a "canonical" form $\tau_1 \vee \tau_2 \vee \cdots \vee \tau_k$, where $k \ge 1$, each $\tau_i$ has the form $\bigwedge \{x_j \mid j \text{ in } S_i\}$ where $S_i$ is a subset of $\{1, 2, \ldots, n\}$, and no set $S_i$ is included in $S_j$ for $i \ne j$. Prove also that two such canonical forms are equal for all $x_1, \ldots, x_n$ if and only if they are identical (up to order).

**31.** $[M24]$ (R. Dedekind, 1897.) Let $\delta_n$ be the number of distinct canonical forms on $x_1, \ldots, x_n$ in the sense of exercise 30. Thus $\delta_1 = 1$, $\delta_2 = 4$, and $\delta_3 = 18$. What is $\delta_4$?

**32.** $[M28]$ (M. W. Green.) Let $G_1 = \{00, 01, 11\}$, and let $G_{t+1}$ be the set of all strings $\theta\phi\psi\omega$ such that $\theta$, $\phi$, $\psi$, $\omega$ have length $2^{t-1}$ and $\theta\phi$, $\psi\omega$, $\theta\psi$, and $\phi\omega$ are in $G_t$. Let $\alpha$ be the network consisting of the first four levels of the 16-sorter shown in Fig. 49. Show that $D_{16}\alpha = G_4$, and prove that it has exactly $\delta_4 + 2$ elements. (See exercise 31.)

**► 33.** $[M22]$ Not all $\delta_n$ of the functions of $\langle x_1, \ldots, x_n\rangle$ in exercise 31 can appear in comparator networks. In fact, prove that the function $(x_1 \wedge x_2) \vee (x_2 \wedge x_3) \vee (x_3 \wedge x_4)$ cannot appear as an output of any comparator network on $\langle x_1, \ldots, x_n\rangle$.

**34.** $[23]$ Is the following a sorting network?

![Exercise 34 network](../../assets/vol3/fig_p239_ex34_network.png)

<!-- [Vol. 3 | Book Page 240 | PDF Page 251] -->

**35.** $[20]$ Prove that any standard sorting network must contain each of the *adjacent* comparators $[i:i+1]$, for $1 \le i < n$, at least once.

**► 36.** $[22]$ The network of Fig. 47 involves only adjacent comparisons $[i:i+1]$; let us call such a network *primitive*.
- a) Prove that a primitive sorting network for $n$ elements must have at least $\binom{n}{2}$ comparators. [*Hint:* Consider the inversions of a permutation.]
- b) (R. W. Floyd, 1964.) Let $\alpha$ be a primitive network for $n$ elements, and let $x$ be a vector such that $(x\alpha)_i > (x\alpha)_j$ for some $i < j$. Prove that $(y\alpha)_i > (y\alpha)_j$, where $y$ is the vector $\langle n, n - 1, \ldots, 1\rangle$.
- c) As a consequence of (b), a primitive network is a sorting network if and only if it sorts the single vector $\langle n, n - 1, \ldots, 1\rangle$.

**37.** $[M22]$ The *odd-even transposition sort* for $n$ numbers, $n \ge 3$, is a network $n$ levels deep with $\frac{1}{2}n(n - 1)$ comparators, arranged in a brick-like pattern as shown in Fig. 58. (When $n$ is even, there are two possibilities.) Such a sort is especially easy to implement in hardware, since only two kinds of actions are performed alternatively. Prove that such a network is, in fact, a valid sorting network. [*Hint:* See exercise 36.]

![Fig. 58. The odd-even transposition sort.](../../assets/vol3/fig_58_odd_even_transposition_sort.png)

**Fig. 58.** The odd-even transposition sort.

**► 38.** $[43]$ Let $N = \binom{n}{2}$. Find a one-to-one correspondence between Young tableaux of shape $(n - 1, n - 2, \ldots, 1)$ and primitive sorting networks $[i_1:i_1+1]\ldots[i_N:i_N+1]$. [Consequently by Theorem 5.1.4H there are exactly
$$\frac{N!}{1^{n-1}\,3^{n-2}\,5^{n-3}\ldots(2n - 3)^1}$$
such sorting networks.] *Hint:* Exercise 36(c) shows that primitive networks without redundant comparators correspond to paths from $1\,2\ldots n$ to $n\ldots 2\,1$ in polyhedra like Fig. 1 in Section 5.1.1.

**39.** $[25]$ Suppose that a primitive comparator network on $n$ lines is known to sort the single input $1\,0\,1\,0\ldots 1\,0$ correctly. (See exercise 36; assume that $n$ is even.) Show that its "middle third," consisting of all comparators that involve only lines $\lceil n/3\rceil$ through $\lceil 2n/3\rceil$ inclusive, will sort *all* inputs.

**40.** $[HM44]$ Comparators $[i_1:i_1+1][i_2:i_2+1]\ldots[i_r:i_r+1]$ are chosen at random, with each value of $i_k \in \{1, 2, \ldots, n - 1\}$ equally likely; the process stops when the network contains a bubble sort configuration like that of Fig. 47 as a subnetwork. Prove that $r \le 4n^2 + \sqrt{n}\lg n$, except with probability $O(n^{-1000})$.

**41.** $[M47]$ Comparators $[i_1:j_1][i_2:j_2]\ldots[i_r:j_r]$ are chosen at random, with each *irredundant* choice $1 \le i_k < j_k \le n$ equally likely; the process stops when a sorting network has been obtained. Estimate the expected value of $r$; is it $O(n^{1+\epsilon})$ for all $\epsilon > 0$?

**► 42.** $[25]$ (D. Van Voorhis.) Prove that $\hat{S}(n) \ge \hat{S}(n - 1) + \lceil \lg n\rceil$.

<!-- [Vol. 3 | Book Page 241 | PDF Page 252] -->

**43.** $[48]$ Find an $(m, n)$ merging network with fewer than $C(m, n)$ comparators, or prove that no such network exists.

**44.** $[50]$ Find the exact value of $\hat{S}(n)$ for some $n > 8$.

**45.** $[M20]$ Prove that any $(1, n)$-merging network without multiple fanout must have at least $\lceil \lg(n + 1)\rceil$ levels of delay.

**► 46.** $[30]$ (M. Aigner.) Show that the minimum number of stages needed to merge $m$ elements with $n$, using any algorithm that does simultaneous disjoint comparisons as in exercise 6, is at least $\lceil \lg(m + n)\rceil$; hence the bitonic merging network has optimum delay.

**47.** $[47]$ Is the function $T(n)$ of exercise 6 strictly less than $\hat{T}(n)$ for some $n$?

**► 48.** $[26]$ We can interpret sorting networks in another way, letting each line carry a multiset of $m$ numbers instead of a single number; under this interpretation, the operation $[i:j]$ replaces $x_i$ and $x_j$, respectively, by $x_i \mathbin{\bar{\wedge}} x_j$ and $x_i \mathbin{\underline{\vee}} x_j$, the least $m$ and the greatest $m$ of the $2m$ numbers $x_i \uplus x_j$. (For example, the diagram

![Multiset network interpretation](../../assets/vol3/fig_p241_ex48_multiset_network.png)

illustrates this interpretation when $m = 2$; each comparator merges its inputs and separates the lower half from the upper half.)

If $a$ and $b$ are multisets of $m$ numbers each, we say that $a \ll b$ if and only if $a \mathbin{\bar{\wedge}} b = a$ (equivalently, $a \mathbin{\underline{\vee}} b = b$; the largest element of $a$ is less than or equal to the smallest of $b$). Thus $a \mathbin{\bar{\wedge}} b \ll a \mathbin{\underline{\vee}} b$.

Let $\alpha$ be an $n$-network, and let $x = \langle x_1, \ldots, x_n\rangle$ be a vector in which each $x_i$ is a multiset of $m$ elements. Prove that if $(x\alpha)_i$ is not $\ll (x\alpha)_j$ in the interpretation above, there is a vector $y$ in $D_n$ such that $(y\alpha)_i = 1$ and $(y\alpha)_j = 0$. [Consequently, a sorting network for $n$ elements becomes a sorting network for $mn$ elements if we replace comparisons by $m$-way merges. Figure 59 shows an 8-element sorter constructed from a 4-element sorter by using this observation.]

![Fig. 59. An 8-sorter constructed from a 4-sorter, by using the merging interpretation.](../../assets/vol3/fig_59_8_sorter_from_4_sorter.png)

**Fig. 59.** An 8-sorter constructed from a 4-sorter, by using the merging interpretation.

**49.** $[M23]$ Show that, in the notation of exercise 48, $(x \mathbin{\bar{\wedge}} y) \mathbin{\bar{\wedge}} z = x \mathbin{\bar{\wedge}} (y \mathbin{\bar{\wedge}} z)$ and $(x \mathbin{\underline{\vee}} y) \mathbin{\underline{\vee}} z = x \mathbin{\underline{\vee}} (y \mathbin{\underline{\vee}} z)$; however $(x \mathbin{\underline{\vee}} y) \mathbin{\bar{\wedge}} z$ is *not* always equal to $(x \mathbin{\bar{\wedge}} z) \mathbin{\underline{\vee}} (y \mathbin{\bar{\wedge}} z)$, and $(x \mathbin{\bar{\wedge}} y) \mathbin{\underline{\vee}} (x \mathbin{\bar{\wedge}} z) \mathbin{\underline{\vee}} (y \mathbin{\bar{\wedge}} z)$ does *not* always equal the middle $m$ elements of $x \uplus y \uplus z$. Find a correct formula, in terms of $x$, $y$, $z$ and the $\bar{\wedge}$ and $\underline{\vee}$ operations, for those middle elements.

<!-- [Vol. 3 | Book Page 242 | PDF Page 253] -->

**50.** $[HM46]$ Explore the properties of the $\bar{\wedge}$ and $\underline{\vee}$ operations defined in exercise 48. Is it possible to characterize all of the identities in this algebra in some nice way, or to derive them all from a finite set of identities? In this regard, identities such as $x \mathbin{\bar{\wedge}} x \mathbin{\bar{\wedge}} x = x \mathbin{\bar{\wedge}} x$, or $x \mathbin{\bar{\wedge}} \bigl(x \mathbin{\underline{\vee}} \bigl(x \mathbin{\bar{\wedge}} (x \mathbin{\underline{\vee}} y)\bigr)\bigr) = x \mathbin{\bar{\wedge}} (x \mathbin{\underline{\vee}} y)$, which hold only for $m \le 2$, are of comparatively little interest; consider only the identities that are true for all $m$.

**► 51.** $[M25]$ (R. L. Graham.) The comparator $[i:j]$ is called *redundant* in the network $\alpha_1[i:j]\alpha_2$ if either $(x\alpha_1)_i \le (x\alpha_1)_j$ for all vectors $x$, or $(x\alpha_1)_i \ge (x\alpha_1)_j$ for all vectors $x$. Prove that if $\alpha$ is a network with $r$ irredundant comparators, there are at least $r$ distinct ordered pairs $(i, j)$ of distinct indices such that $(x\alpha)_i \le (x\alpha)_j$ for all vectors $x$. (Consequently, a network with no redundant comparators contains at most $\binom{n}{2}$ modules.)

![Fig. 61. A family of networks whose ability to sort is difficult to verify, illustrated for m = 3 and n = 5. (See exercise 52.)](../../assets/vol3/fig_61_rabin_co_np_network.png)

**Fig. 61.** A family of networks whose ability to sort is difficult to verify, illustrated for $m = 3$ and $n = 5$. (See exercise 52.)

**► 52.** $[32]$ (M. O. Rabin, 1980.) Prove that it is intrinsically difficult to decide in general whether a sequence of comparators defines a sorting network, by considering networks of the form sketched in Fig. 61. It is convenient to number the inputs $x_0$ to $x_N$, where $N = 2mn + m + 2n$; the positive integers $m$ and $n$ are parameters. The first comparators are $[j:j+2nk]$ for $1 \le j \le 2n$ and $1 \le k \le m$. Then we have $[2j-1:2j][0:2j]$ for $1 \le j \le n$, in parallel with a special subnetwork that uses only indices $> 2n$. Next we compare $[0:2mn+2n+j]$ for $1 \le j \le m$. And finally there is a complete sorting network for $\langle x_1, \ldots, x_N\rangle$, followed by $[0:1][1:2]\ldots[N-t-1:N-t]$, where $t = mn + n + 1$.
- a) Describe all inputs $\langle x_0, x_1, \ldots, x_N\rangle$ that are *not* sorted by such a network, in terms of the behavior of the special subnetwork.
- b) Given a set of clauses such as $(y_1 \vee y_2 \vee \bar{y}_3) \wedge (\bar{y}_2 \vee y_3 \vee \bar{y}_4) \wedge \ldots$, explain how to construct a special subnetwork such that Fig. 61 sorts all inputs if and only if the clauses are unsatisfiable. [Hence the task of deciding whether a comparator sequence forms a sorting network is co-NP-complete, in the sense of Section 7.9.]

<!-- [Vol. 3 | Book Page 243 | PDF Page 254] -->

**53.** $[30]$ (*Periodic sorting networks.*) The following two 16-networks illustrate general recursive constructions of $t$-level networks for $n = 2^t$ in the case $t = 4$:

![Periodic 16-networks](../../assets/vol3/fig_p243_ex53_periodic_networks.png)

If we number the input lines from $0$ to $2^t - 1$, the $l$th level in case (a) has comparators $[i:j]$ where $i \bmod 2^{t+1-l} < 2^{t-l}$ and $j = i \oplus (2^{t+1-l} - 1)$; there are $t2^{t-1}$ comparators altogether, as in the bitonic merge. In case (b) the first-level comparators are $[2j:2j+1]$ for $0 \le j < 2^{t-1}$, and the $l$th-level comparators for $2 \le l \le t$ are $[2j+1:2j+2^{t+1-l}]$ for $0 \le j < 2^{t-1} - 2^{t-l}$; there are $(t - 1)2^{t-1} + 1$ comparators altogether, as in the odd-even merge.

If the input numbers are $2^k$-ordered in the sense of Theorem 5.2.1H, for some $k \ge 1$, prove that both networks yield outputs that are $2^{k-1}$-ordered. Therefore we can sort $2^t$ numbers by passing them through either network $t$ times. [When $t$ is large, these sorting networks use roughly twice as many comparisons as Algorithm 5.2.2M; but the total delay time is the same as in Fig. 57, and the implementation is simpler because the same network is used repeatedly.]

**54.** $[42]$ Study the properties of sorting networks made from $m$-sorter modules instead of 2-sorters. (For example, G. Shapiro has constructed the network

![Shapiro 16-element network from 4-sorters](../../assets/vol3/fig_p243_ex54_shapiro_4_sorters.png)

which sorts 16 elements using fourteen 4-sorters. Is this the best possible? Prove that $m^2$ elements can be sorted with at most 16 levels of $m$-sorters, when $m$ is sufficiently large.)

**55.** $[23]$ A *permutation network* is a sequence of modules $[i_1:j_1]\ldots[i_r:j_r]$ where each module $[i:j]$ can be set by external controls to pass its inputs unchanged or to switch $x_i$ and $x_j$ (irrespective of the values of $x_i$ and $x_j$), and such that each permutation

<!-- [Vol. 3 | Book Page 244 | PDF Page 255] -->

of the inputs is achievable on the output lines by some setting of the modules. Every sorting network is clearly a permutation network, but the converse is not true: Find a permutation network for five elements that has only eight modules.

**► 56.** $[25]$ Suppose the bit vector $x \in D_n$ is not sorted. Show that there is a standard $n$-network $\alpha_x$ that fails to sort $x$, although it sorts all other elements of $D_n$.

**57.** $[M35]$ The *even-odd merge* is similar to Batcher's odd-even merge, except that when $mn > 2$ it recursively merges the sequence $\langle x_{m \bmod 2 + 1}, \ldots, x_{m-3}, x_{m-1}\rangle$ with $\langle y_1, y_3, \ldots, y_{2\lceil n/2\rceil - 1}\rangle$ and $\langle x_{(m+1) \bmod 2 + 1}, \ldots, x_{m-2}, x_m\rangle$ with $\langle y_2, y_4, \ldots, y_{2\lfloor n/2\rfloor}\rangle$ before making a set of $\lceil m/2\rceil + \lceil n/2\rceil - 1$ comparison-interchanges analogous to (1). Show that the even-odd merge achieves the optimum delay time $\lceil \lg(m + n)\rceil$ of bitonic merging, without making more comparisons than the bitonic method. In fact, prove that the number of comparisons $A(m, n)$ made by even-odd merging satisfies $C(m, n) \le A(m, n) < \frac{1}{2}(m + n)\lg\min(m, n) + m + \frac{3}{2}n$.

### EXERCISES — Second Set

The following exercises deal with several different types of optimality questions related to sorting. The first few problems are based on an interesting "multihead" generalization of the bubble sort, investigated by P. N. Armstrong and R. J. Nelson as early as 1954. [See *U.S. Patents 3029413*, *3034102*.] Let $1 = h_1 < h_2 < \cdots < h_m = n$ be an increasing sequence of integers; we shall call it a "head sequence" of length $m$ and span $n$, and we shall use it to define a special kind of sorting method. The sorting of records $R_1 \ldots R_N$ proceeds in several passes, and each pass consists of $N + n - 1$ steps. On step $j$, for $j = 1 - n, 2 - n, \ldots, N - 1$, the records $R_{j+h[1]}, R_{j+h[2]}, \ldots, R_{j+h[m]}$ are examined and rearranged if necessary so that their keys are in order. (We say that $R_{j+h[1]}, \ldots, R_{j+h[m]}$ are "under the read-write heads.") When $j + h[k]$ is $< 1$ or $> N$, record $R_{j+h[k]}$ is left out of consideration; in effect, the keys $K_0, K_{-1}, K_{-2}, \ldots$ are treated as $-\infty$ and $K_{N+1}, K_{N+2}, \ldots$ are treated as $+\infty$. Therefore step $j$ is actually trivial when $j \le -h[m - 1]$ or $j > N - h[2]$.)

For example, the following table shows one pass of a sort when $m = 3$, $N = 9$, and $h_1 = 1$, $h_2 = 2$, $h_3 = 4$:
$$\begin{array}{lccccccccccccccc}
& K_{-2} & K_{-1} & K_0 & K_1 & K_2 & K_3 & K_4 & K_5 & K_6 & K_7 & K_8 & K_9 & K_{10} & K_{11} & K_{12} \\
j = -3 & \underline{\phantom{0}} & \underline{\phantom{0}} & & \underline{3} & 1 & 4 & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = -2 & & \underline{\phantom{0}} & \underline{\phantom{0}} & 3 & \underline{1} & 4 & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = -1 & & & \underline{\phantom{0}} & \underline{3} & 1 & \underline{4} & 5 & 9 & 2 & 6 & 8 & 7 & & & \\
j = 0 & & & & \underline{1} & \underline{3} & 4 & \underline{5} & 9 & 2 & 6 & 8 & 7 & & & \\
j = 1 & & & & 1 & \underline{3} & \underline{4} & 5 & \underline{9} & 2 & 6 & 8 & 7 & & & \\
j = 2 & & & & 1 & 3 & \underline{2} & \underline{4} & 9 & \underline{5} & 6 & 8 & 7 & & & \\
j = 3 & & & & 1 & 3 & 2 & \underline{4} & \underline{6} & 5 & \underline{9} & 8 & 7 & & & \\
j = 4 & & & & 1 & 3 & 2 & 4 & \underline{5} & \underline{6} & 9 & \underline{8} & 7 & & & \\
j = 5 & & & & 1 & 3 & 2 & 4 & 5 & \underline{6} & \underline{7} & 8 & \underline{9} & & & \\
j = 6 & & & & 1 & 3 & 2 & 4 & 5 & 6 & \underline{7} & \underline{8} & 9 & \underline{\phantom{0}} & & \\
j = 7 & & & & 1 & 3 & 2 & 4 & 5 & 6 & 7 & \underline{8} & \underline{9} & & \underline{\phantom{0}} & \\
j = 8 & & & & 1 & 3 & 2 & 4 & 5 & 6 & 7 & 8 & \underline{9} & \underline{\phantom{0}} & & \underline{\phantom{0}}
\end{array}$$
When $m = 2$, $h_1 = 1$, and $h_2 = 2$, this multihead method reduces to the bubble sort (Algorithm 5.2.2B).

<!-- [Vol. 3 | Book Page 245 | PDF Page 256] -->

**58.** $[21]$ (James Dugundji.) Prove that if $h[k + 1] = h[k] + 1$ for some $k$, $1 \le k < m$, the multihead sorter defined above will eventually sort any input file in a finite number of passes. But if $h[k + 1] \ge h[k] + 2$ for $1 \le k < m$, the input might *never* become sorted.

**59.** $[30]$ (Armstrong and Nelson.) Given that $h[k + 1] \le h[k] + k$ for $1 \le k < m$, and $N \ge n - 1$, prove that the largest $n - 1$ elements always move to their final destination on the first pass. [*Hint:* Use the zero-one principle; when sorting $0$s and $1$s, with fewer than $n$ $1$s, prove that it is impossible to have all heads sensing a $1$ unless all $0$s lie to the left of the heads.]

Prove that sorting will be complete in at most $\lceil (N - 1)/(n - 1)\rceil$ passes when the heads satisfy the given conditions. Is there an input file that requires this many passes?

**60.** $[26]$ If $n = N$, prove that the first pass can be guaranteed to place the smallest key into position $R_1$ if and only if $h[k + 1] \le 2h[k]$ for $1 \le k < m$.

**61.** $[34]$ (J. Hopcroft.) A "perfect sorter" for $N$ elements is a multihead sorter with $N = n$ that always finishes in one pass. Exercise 59 proves that the sequence $\langle h_1, h_2, h_3, h_4, \ldots, h_m\rangle = \bigl\langle 1, 2, 4, 7, \ldots, 1 + \binom{m}{2}\bigr\rangle$ gives a perfect sorter for $N = \binom{m}{2} + 1$ elements, using $m = (\sqrt{8N - 7} + 1)/2$ heads. For example, the head sequence $\langle 1, 2, 4, 7, 11, 16, 22\rangle$ is a perfect sorter for 22 elements.

Prove that, in fact, the head sequence $\langle 1, 2, 4, 7, 11, 16, 23\rangle$ is a perfect sorter for 23 elements.

**62.** $[49]$ Study the largest $N$ for which $m$-head perfect sorters exist, given $m$. Is $N = O(m^2)$?

**63.** $[23]$ (V. Pratt.) When each head $h_k$ is in position $2^{k-1}$ for $1 \le k \le m$, how many passes are necessary to sort the sequence $z_1\,z_2\ldots z_{2^{m-1}}$ of $0$s and $1$s where $z_j = 0$ if and only if $j$ is a power of $2$?

**64.** $[24]$ (*Uniform sorting.*) The tree of Fig. 34 in Section 5.3.1 makes the comparison $2:3$ in both branches on level 1, and on level 2 it compares $1:3$ in each branch unless that comparison would be redundant. In general, we can consider the class of all sorting algorithms whose comparisons are uniform in that way; assuming that the $M = \binom{N}{2}$ pairs $\{(a, b) \mid 1 \le a < b \le N\}$ have been arranged into a sequence
$$(a_1, b_1),\, (a_2, b_2),\, \ldots,\, (a_M, b_M),$$
we can successively make each of the comparisons $K_{a_1}:K_{b_1}$, $K_{a_2}:K_{b_2}$, $\ldots$ whose outcome is not already known. Each of the $M!$ arrangements of the $(a, b)$ pairs defines a uniform sorting algorithm. The concept of uniform sorting is due to H. L. Beus [*JACM* **17** (1970), 482–495], whose work has suggested the next few exercises.

It is convenient to define uniform sorting formally by means of graph theory. Let $G$ be the directed graph on the vertices $\{1, 2, \ldots, N\}$ having no arcs. For $i = 1, 2, \ldots, M$ we add arcs to $G$ as follows:
- *Case 1.* $G$ contains a path from $a_i$ to $b_i$. Add the arc $a_i \to b_i$ to $G$.
- *Case 2.* $G$ contains a path from $b_i$ to $a_i$. Add the arc $b_i \to a_i$ to $G$.
- *Case 3.* $G$ contains no path from $a_i$ to $b_i$ or $b_i$ to $a_i$. Compare $K_{a_i}:K_{b_i}$; then add the arc $a_i \to b_i$ to $G$ if $K_{a_i} \le K_{b_i}$, the arc $b_i \to a_i$ if $K_{a_i} > K_{b_i}$.

We are concerned primarily with the number of key comparisons made by a uniform sorting algorithm, not with the mechanism by which redundant comparisons are actually avoided. Thus the graph $G$ need not be constructed explicitly; it is used here merely to help define the concept of uniform sorting.

<!-- [Vol. 3 | Book Page 246 | PDF Page 257] -->

We shall also consider *restricted uniform sorting*, in which only paths of length 2 are counted in cases 1, 2, and 3 above. (A restricted uniform sorting algorithm may make some redundant comparisons, but exercise 65 shows that the analysis is somewhat simpler in the restricted case.)

Prove that the restricted uniform algorithm is the same as the uniform algorithm when the sequence of pairs is taken in lexicographic order
$$(1, 2)(1, 3)(1, 4)\ldots(1, N)(2, 3)(2, 4)\ldots(2, N)\ldots(N - 1, N).$$
Show in fact that both algorithms are equivalent to quicksort (Algorithm 5.2.2Q) when the keys are distinct and when quicksort's redundant comparisons are removed as in exercise 5.2.2–24. (Disregard the order in which the comparisons are actually made in quicksort; consider only which pairs of keys are compared.)

**65.** $[M38]$ Given a pair sequence $(a_1, b_1)\ldots(a_M, b_M)$ as in exercise 64, let $c_i$ be the number of pairs $(j, k)$ such that $j < k < i$ and $(a_i, b_i)$, $(a_j, b_j)$, $(a_k, b_k)$ forms a triangle.
- a) Prove that the average number of comparisons made by the restricted uniform sorting algorithm is $\sum_{i=1}^M 2/(c_i + 2)$.
- b) Use the results of (a) and exercise 64 to determine the average number of irredundant comparisons performed by quicksort.
- c) The following pair sequence is inspired by (but not equivalent to) merge sorting:
  $$(1, 2)(3, 4)(5, 6)\ldots(1, 3)(1, 4)(2, 3)(2, 4)(5, 7)\ldots(1, 5)(1, 6)(1, 7)(1, 8)(2, 5)\ldots$$
  Does the uniform method based on this sequence do more or fewer comparisons than quicksort, on the average?

**66.** $[M29]$ In the worst case, quicksort does $\binom{N}{2}$ comparisons. Do all restricted uniform sorting algorithms (in the sense of exercise 63) perform $\binom{N}{2}$ comparisons in their worst case?

**67.** $[M48]$ (H. L. Beus.) Does quicksort have the minimum average number of comparisons, over all (restricted) uniform sorting algorithms?

**68.** $[25]$ The Ph.D. thesis "Electronic Data Sorting" by Howard B. Demuth (Stanford University, October 1956) was perhaps the first publication to deal in any detail with questions of computational complexity. Demuth considered several abstract models for sorting devices, and established lower and upper bounds on the mean and maximum execution times achievable with each model. His simplest model, the "circular nonreversible memory" (Fig. 60), is the subject of this exercise.

![Fig. 60. A device for which the bubble-sort strategy is optimum.](../../assets/vol3/fig_60_circular_nonreversible_memory.png)

**Fig. 60.** A device for which the bubble-sort strategy is optimum.

<!-- [Vol. 3 | Book Page 247 | PDF Page 258] -->

Consider a machine that sorts $R_1\,R_2\ldots R_N$ in a number of passes, where each pass contains the following $N + 1$ steps:
- *Step 1.* Set $R \leftarrow R_1$. ($R$ is an internal machine register.)
- *Step $i$*, for $1 \le i \le N$. Either (i) set $R_{i-1} \leftarrow R$, $R \leftarrow R_i$, or (ii) set $R_{i-1} \leftarrow R_i$, leaving $R$ unchanged.
- *Step $N + 1$.* Set $R_N \leftarrow R$.

The problem is to find a way to choose between alternatives (i) and (ii) each time, in order to minimize the number of passes required to sort.

Prove that the "bubble sort" technique is optimum for this model. In other words, show that the strategy that selects alternative (i) whenever $R \le R_i$ and alternative (ii) whenever $R > R_i$ will achieve the minimum number of passes.

> *They that weave networks shall be confounded.*
> — Isaiah 19:9
