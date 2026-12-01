<!-- [Vol. 4A | Book Page 241 | PDF Page 258] -->
<a id="page-241"></a>

![Fig. 26. Interchanging the top two levels of a BDD base.](../../assets/vol4a/fig_07_26.png)

**Fig. 26.** Interchanging the top two levels of a BDD base. Here $(s_1, s_2, s_3, s_4)$ are source functions; $(t_1, t_2, t_3, t_4)$ are target nodes, representing subfunctions at lower levels.

The reverse of a swap is, of course, the same as a swap, but with the roles of $\textcircled{1}$ and $\textcircled{2}$ interchanged. If we begin with the diagram at the right of Fig. 26, we see that it has three tangled nodes (labeled $\textcircled{2}$) and one that's visible (labeled $\textcircled{1}$); two of its nodes are hidden, none are solitary. The swapping process in general sends (tangled, solitary, visible, hidden) nodes into (tangled, visible, solitary, newbie) nodes, respectively — after which newbies would become hidden in a reverse swap, and the originally hidden nodes would reappear as newbies.

Transmogrification is easiest to understand if we treat all nodes below the top two levels as if they were sinks, having constant values. Then every source function $f(x_1, x_2)$ depends only on $x_1$ and $x_2$; hence it takes on four values $a = f(0, 0)$, $b = f(0, 1)$, $c = f(1, 0)$, and $d = f(1, 1)$, where $a$, $b$, $c$, and $d$ represent sinks. We may suppose that there are $q$ sinks, $\boxed{1}$, $\boxed{2}$, $\dots$, $\boxed{q}$, and that $1 \le a, b, c, d \le q$. Then $f(x_1, x_2)$ is fully described by its *extended truth table*, $f(0, 0)f(0, 1)f(1, 0)f(1, 1) = abcd$. And after swapping, we're left with $f(x_2, x_1)$, which has the extended truth table $acbd$. For example, Fig. 26 can be redrawn as follows, using extended truth tables to label its nodes:

![Fig. 27. Another way to represent the transformations in Fig. 26.](../../assets/vol4a/fig_07_27.png)

**Fig. 27.** Another way to represent the transformations in Fig. 26.

In these terms, the source function $abcd$ points to a solitary node when $a = b \ne c = d$, and to a visible node when $a = c \ne b = d$; otherwise it points to a tangled node (unless $a = b = c = d$, when it points directly to a sink). The tangled node $abcd$ usually has $\text{LO} = ab$ and $\text{HI} = cd$, unless $a = b$ or $c = d$; in the exceptional cases, $\text{LO}$ or $\text{HI}$ is a sink. After transmogrification it will have $\text{LO} = ac$ and $\text{HI} = bd$ in a similar way, where latter nodes will be either newbies or visibles or sinks (but not both sinks). One interesting case is $1224$, whose children $12$ and $24$ on the left are hidden nodes, while the $12$ and $24$ on the right are newbies.

Exercise 147 discusses an efficient implementation of this transformation, which was introduced by Richard Rudell in *IEEE/ACM International Conf. Computer-Aided Design* **CAD-93** (1993), 42–47. It has the important property that no pointers need to change, except within the nodes on the top two levels:

<!-- [Vol. 4A | Book Page 242 | PDF Page 259] -->
<a id="page-242"></a>

All source nodes $s_j$ still point to the same place in computer memory, and all sinks retain their previous identity. We have described it as a swap between $\textcircled{1}$s and $\textcircled{2}$s, but in fact the same transformation will swap $\textcircled{j}$s and $\textcircled{k}$s whenever the variables $x_j$ and $x_k$ correspond to branching on adjacent levels. The reason is that the upper levels of any BDD base essentially define source functions for the lower levels, which constitute a BDD base in their own right.

We know from our study of sorting that *any* reordering of the variables of a BDD base can be produced by a sequence of swaps between adjacent levels. In particular, we can use adjacent swaps to do a "jump-up" transformation, which brings a given variable $x_k$ to the top level without disturbing the relative order of the other variables. It's easy, for instance, to jump $x_4$ up to the top: We simply swap $\textcircled{4} \leftrightarrow \textcircled{3}$, then $\textcircled{4} \leftrightarrow \textcircled{2}$, then $\textcircled{4} \leftrightarrow \textcircled{1}$, because $x_4$ will be adjacent to $x_1$ after it has jumped past $x_2$.

Since repeated swaps can produce any ordering, they are sometimes able to make a BDD base grow until it is too big to handle. How bad can a single swap be? If exactly $(s, t, v, h, \nu)$ nodes are solitary, tangled, visible, hidden, and newbie, the top two levels end up with $s + t + v + \nu$ nodes; and this is at most $m + \nu \le m + 2t$ when there are $m$ source functions, because $m \ge s + t + v$. Thus the new size of those levels can't exceed twice the original, plus the number of sources.

If a single swap can double the size, a jump-up for $x_k$ threatens to increase the size exponentially, because it does $k - 1$ swaps. Fortunately, however, jump-ups are no worse than single swaps in this regard:

**Theorem $\text{J}^+$.** $B(f_1^\pi, \dots, f_m^\pi) < m + 2B(f_1, \dots, f_m)$ *after a jump-up operation.*

*Proof.* Let $a_1a_2\dots a_{2^k-1}a_{2^k}$ be the extended truth table for a source function $f(x_1, \dots, x_k)$, with lower-level nodes regarded as sinks. After the jump-up, the extended truth table for $f^\pi(x_1, \dots, x_k) = f(x_{1\pi}, \dots, x_{k\pi}) = f(x_2, \dots, x_k, x_1)$ is $a_1a_3\dots a_{2^k-1}a_2a_4\dots a_{2^k}$. Thus we can see that each bead on level $j$ of $f^\pi$ is derived from some bead on level $j - 1$ of $f$, for $1 \le j < k$; but every bead on level $j - 1$ of $f$ spawns at most two beads, of half the size, in $f^\pi$. Therefore, if the respective profiles of $\{f_1, \dots, f_m\}$ and $\{f_1^\pi, \dots, f_m^\pi\}$ are $(b_0, \dots, b_n)$ and $(b_0', \dots, b_n')$, we must have $b_0' \le m$, $b_1' \le 2b_0$, $\dots$, $b_{k-1}' \le 2b_{k-2}$, $b_k' = b_k$, $\dots$, $b_n' = b_n$. The total is therefore $\le m + B(f_1, \dots, f_m) + b_0 + \dots + b_{k-2} - b_{k-1}$. $\blacksquare$

The opposite of a jump-up is a "jump-down," which demotes the topmost variable by $k - 1$ levels. As before, this operation can be implemented with $k - 1$ swaps. But we have to settle for a much weaker upper bound on the resulting size:

**Theorem $\text{J}^-$.** $B(f_1^\pi, \dots, f_m^\pi) < B(f_1, \dots, f_m)^2$ *after a jump-down operation.*

*Proof.* Now the extended truth table in the previous proof changes from $a_1\dots a_{2^k}$ to $a_1\dots a_{2^{k-1}} \ddagger a_{2^{k-1}+1}\dots a_{2^k} = a_1a_{2^{k-1}+1}\dots a_{2^{k-1}}a_{2^k}$, the "zipper function" 7.1.3–(76). In this case we can identify every bead after the jump with an ordered pair of original subfunctions, as in the melding operation (37) and (38). For example, when $k = 3$ the truth table $12345678$ becomes $15263748$, whose bead $1526$ can be regarded as the meld $12 \diamond 56$. $\blacksquare$

<!-- [Vol. 4A | Book Page 243 | PDF Page 260] -->
<a id="page-243"></a>

This proof indicates why quadratic growth might occur. If, for example,
$$
\begin{aligned}
f(x_1, \dots, x_n) = x_1?\; & M_m(x_2, \dots, x_{m+1}; x_{2m+2}, \dots, x_n) : \\
& M_m(x_{m+2}, \dots, x_{2m+1}; \bar{x}_{2m+2}, \dots, \bar{x}_n),
\end{aligned}
\tag{103}
$$
where $n = 1 + 2m + 2^m$, a jump-down of $2m$ levels changes $B(f) = 4n - 8m - 3$ to $B(f^\pi) = 2n^2 - 8m(n - m) - 2(n - 2m) + 1 \approx \frac{1}{2}B(f)^2$.

Since jump-up and jump-down are inverse operations, we can also use Theorems $\text{J}^+$ and $\text{J}^-$ in reverse: *A jump-up operation might conceivably decrease the BDD size to something like its square root, but a jump-down cannot reduce the size to less than about half.* That's bad news for fans of jump-down, although they can take comfort from the knowledge that jump-downs are sometimes the only decent way to get from a given ordering to an optimum one.

Theorems $\text{J}^+$ and $\text{J}^-$ are due to B. Bollig, M. Löbbing, and I. Wegener, *Inf. Processing Letters* **59** (1996), 233–239. (See also exercise 149.)

***Dynamic reordering.** In practice, a natural way to order the variables often suggests itself, based on the modules-in-a-row perspective of Fig. 23 and Theorem M. But sometimes no suitable ordering is apparent, and we can only hope to be lucky; perhaps the computer will come to our rescue and find one. Furthermore, even if we do know a good way to begin a computation, the ordering of variables that works best in the first stages of the work might turn out to be unsatisfactory in later stages. Therefore we can get better results if we don't insist on a fixed ordering. Instead, we can try to tune up the current order of branching whenever a BDD base becomes unwieldy.

For example, we might try to swap $x_{j-1} \leftrightarrow x_j$ in the order, for $1 < j \le n$, undoing the swap if it increases the total number of nodes but letting it ride otherwise; we could keep this up until no such swap makes an improvement. That method is easy to implement, but unfortunately it's too weak; it doesn't give much of a reduction. A much better reordering technique was proposed by Richard Rudell at the same time as he introduced the swap-in-place algorithm of exercise 147. His method, called "sifting," has proved to be quite successful. The idea is simply to take a variable $x_k$ and to try jumping it up or down to all other levels — that is, essentially to remove $x_k$ from the ordering and then to insert it again, choosing a place for insertion that keeps the BDD size as small as possible. All of the necessary work can be done with a sequence of elementary swaps:

**Algorithm J** (*Sifting a variable*). This algorithm moves variable $x_k$ into an optimum position with respect to the current ordering of the other variables $\{x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n\}$ in a given BDD base. It works by repeatedly calling the procedure of exercise 147 to swap adjacent variables $x_{j-1} \leftrightarrow x_j$. Throughout this algorithm, $S$ denotes the current size of the BDD base (the total number of nodes); the swapping operation usually changes $S$.

- **J1.** [Initialize.] Set $p \leftarrow 0$, $j \leftarrow k$, and $s \leftarrow S$. If $k > n/2$, go to J5.
- **J2.** [Sift up.] While $j > 1$, swap $x_{j-1} \leftrightarrow x_j$ and set $j \leftarrow j - 1$, $s \leftarrow \min(S, s)$.

<!-- [Vol. 4A | Book Page 244 | PDF Page 261] -->
<a id="page-244"></a>

- **J3.** [End the pass.] If $p = 1$, go to J4. Otherwise, while $j \ne k$, set $j \leftarrow j + 1$ and swap $x_{j-1} \leftrightarrow x_j$; then set $p \leftarrow 1$ and go to J5.
- **J4.** [Finish downward.] While $s \ne S$, set $j \leftarrow j + 1$ and swap $x_{j-1} \leftrightarrow x_j$. Stop.
- **J5.** [Sift down.] While $j < n$, set $j \leftarrow j + 1$, swap $x_{j-1} \leftrightarrow x_j$, and set $s \leftarrow \min(S, s)$.
- **J6.** [End the pass.] If $p = 1$, go to J7. Otherwise, while $j \ne k$, swap $x_{j-1} \leftrightarrow x_j$ and set $j \leftarrow j - 1$; then set $p \leftarrow 1$ and go to J2.
- **J7.** [Finish upward.] While $s \ne S$, swap $x_{j-1} \leftrightarrow x_j$ and set $j \leftarrow j - 1$. Stop. $\blacksquare$

Whenever Algorithm J swaps $x_{j-1} \leftrightarrow x_j$, the original variable $x_k$ is currently called either $x_{j-1}$ or $x_j$. The total number of swaps varies from about $n$ to about $2.5n$, depending on $k$ and the optimum final position of $x_k$. But we can improve the running time substantially, without seriously affecting the outcome, if steps J2 and J5 are modified to proceed immediately to J3 and J6, respectively, whenever $S$ becomes larger than, say, $1.2s$ or even $1.1s$ or even $1.05s$. In such cases, further sifting in the same direction is unlikely to decrease $s$.

Rudell's sifting procedure consists of applying Algorithm J exactly $n$ times, once for each variable that is present; see exercise 151. We could continue sifting again and again until there is no more improvement; but the additional gain is usually not worth the extra effort.

Let's look at a detailed example, in order to make these ideas concrete. We've observed that when the contiguous United States are arranged in the order
$$
\begin{array}{c}
\texttt{ME NH VT MA RI CT NY NJ PA DE MD DC VA NC SC GA FL AL TN KY WV OH MI IN} \\
\texttt{IL WI MN IA MO AR MS LA TX OK KS NE SD ND MT WY CO NM AZ UT ID WA OR NV CA}
\end{array}
\tag{104}
$$
as in (17), they lead to a BDD of size 428 for the independent-set function
$$
\neg\bigl((x_{\texttt{AL}} \wedge x_{\texttt{FL}}) \vee (x_{\texttt{AL}} \wedge x_{\texttt{GA}}) \vee (x_{\texttt{AL}} \wedge x_{\texttt{MS}}) \vee \dots \vee (x_{\texttt{UT}} \wedge x_{\texttt{WY}}) \vee (x_{\texttt{VA}} \wedge x_{\texttt{WV}})\bigr). \tag{105}
$$
The author chose the ordering (104) by hand, starting with the historical/geographical listing of states that he had been taught as a child, then trying to minimize the size of the boundary between states-already-listed and states-to-come, so that the BDD for (105) would not need to "remember" too many partial results at any level. The resulting size, 428, is pretty good for a function of 49 variables; but sifting is able to make it even better. For example, consider $\texttt{WV}$: Some of the possibilities for altering its position, with varying sizes $S$, are
$$
\underset{424}{\big|}\texttt{RI}\underset{422}{\big|}\texttt{CT}\underset{417}{\big|}\texttt{NY}\underset{415}{\big|}\texttt{NJ}\underset{414}{\big|}\texttt{PA}\underset{412}{\big|}\texttt{DE}\underset{411}{\big|}\texttt{MD}\underset{410}{\big|}\texttt{DC}\underset{412}{\big|}\texttt{VA}\underset{412}{\big|}\texttt{NC}\underset{415}{\big|}\texttt{SC}\underset{420}{\big|}\texttt{GA}\underset{421}{\big|}\texttt{FL}\underset{426}{\big|}\texttt{AL}\underset{425}{\big|}\texttt{TN}\underset{427}{\big|}\texttt{KY}\underset{428}{\big|}\texttt{OH}\underset{428}{\big|}\texttt{MI}\underset{436}{\big|}\texttt{IN}\underset{442}{\big|}\texttt{IL}\underset{453}{\big|}
$$
so we can save $428 - 410 = 18$ nodes by jumping $\texttt{WV}$ up to a position between $\texttt{MD}$ and $\texttt{DC}$. By using Algorithm J to sift on all the variables — first on $\texttt{ME}$, then on $\texttt{NH}$, then $\dots$, then on $\texttt{CA}$ — we end up with the ordering
$$
\begin{array}{c}
\texttt{VT MA ME NH CT RI NY NJ DE PA MD WV VA DC KY OH NC GA SC AL FL MS TN IN} \\
\texttt{IL MI AR TX LA OK MO IA WI MN CO NE KS MT ND WY SD UT AZ NM ID CA OR WA NV}
\end{array}
\tag{106}
$$
and the BDD size has been reduced to $345(!)$. That sifting process involves a total of 4663 swaps, requiring less than 4 megamems of computation altogether.

<!-- [Vol. 4A | Book Page 245 | PDF Page 262] -->
<a id="page-245"></a>

Instead of choosing an ordering carefully, let's consider a lazier alternative: We might begin with the states in alphabetic order
$$
\begin{array}{c}
\texttt{AL AR AZ CA CO CT DC DE FL GA IA ID IL IN KS KY LA MA MD ME MI MN MO MS} \\
\texttt{MT NC ND NE NH NJ NM NV NY OH OK OR PA RI SC SD TN TX UT VA VT WA WI WV WY}
\end{array}
\tag{107}
$$
and proceed from there. Then the BDD for (105) turns out to have 306,214 nodes; it can be computed either via Algorithm S (with about 380 megamems of machine time) or via (55) and Algorithm U (with about 565 megamems). In this case sifting makes a dramatic difference: Those 306,214 nodes become only 2871, at a cost of 430 additional megamems. Furthermore, the sifting cost goes down from $430\text{ M}\mu$ to $210\text{ M}\mu$ if the loops of Algorithm J are aborted when $S > 1.1s$. (The more radical choice of aborting when $S > 1.05s$ would reduce the cost of sifting to $155\text{ M}\mu$; but the BDD size would be reduced only to 2946 in that case.)

And we can actually do much, much better, if we sift the variables *while* evaluating (105), instead of waiting until that whole long sequence of disjunctions has been entirely computed. For example, suppose we invoke sifting automatically whenever the BDD size surpasses twice the number of nodes that were present after the previous sift. Then the evaluation of (105), starting from the alphabetic ordering (107), runs like a breeze: It automatically churns out a BDD that has only 419 nodes, after only about 60 megamems of calculation! Neither human ingenuity nor "geometric understanding" are needed to discover the ordering
$$
\begin{array}{c}
\texttt{NV OR ID WA AZ CA UT NM WY CO MT OK TX NE MO KS LA AR MS TN IA ND MN SD} \\
\texttt{GA FL AL NC SC KY WI MI IL OH IN WV MD VA DC PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{108}
$$
which beats the author's (104). For this one, the computer just decided to invoke autosifting 39 times, on smaller BDDs.

What is the *best* ordering of states for the function (105)? The answer to that question will probably never be known for sure, but we can make a pretty good guess. First of all, a few more sifts of (108) will yield a still-better ordering
$$
\begin{array}{c}
\texttt{OR ID NV WA AZ CA UT NM WY CO MT SD MN ND IA NE OK KS TX MO LA AR MS TN} \\
\texttt{GA FL AL NC SC KY WI MI IL OH IN WV MD DC VA PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{109}
$$
with BDD size 354. Sifting will not improve (109) further; but sifting has only limited power, because it explores only $(n - 1)^2$ alternative orderings, out of $n!$ possibilities. (Indeed, exercise 134 exhibits a function of only four variables whose BDD cannot be improved by sifting, even though the ordering of its variables is not optimum.) There is, however, another arrow in our quiver: We can use *master profile charts* to optimize every window of, say, 16 consecutive levels in the BDD. There are 34 such windows; and the algorithm of exercise 139 optimizes each of them rather quickly. After about 9.6 gigamems of computation, that algorithm discovers a new champion
$$
\begin{array}{c}
\texttt{OR ID NV WA AZ CA UT NM WY CO MT SD MN ND IA NE OK KS TX MO LA AR MS WI} \\
\texttt{KY MI IN IL AL TN FL NC SC GA WV OH MD DC VA PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{110}
$$
by cleverly rearranging 16 states within (109). This ordering, for which the BDD size is only 339, might well be optimum, because it cannot be improved either by sifting or by optimizing any window of width 25. However, such a conjecture

<!-- [Vol. 4A | Book Page 246 | PDF Page 263] -->
<a id="page-246"></a>

rests on shaky ground: The ordering
$$
\begin{array}{c}
\texttt{AL GA FL TN NC SC VA MS AR TX LA OK KY MO NM WV MD DC PA NJ DE OH IL MI} \\
\texttt{IN IA NE KS WI SD WY ND MN MT UT CO ID CA AZ OR WA NV NY CT RI NH ME VT MA}
\end{array}
\tag{111}
$$
also happens to be unimprovable by sifting and by width-25 window optimization, yet its BDD has 606 nodes and is far from optimum.

With the improved ordering (110), the 98-variable $\text{COLOR}$ function of (73) needs only 22037 BDD nodes, instead of 25579. Sifting reduces it to 16098.

***Read-once functions.** Boolean functions such as $(x_1 \supset x_2) \oplus ((x_3 \equiv x_4) \wedge x_5)$, which can be expressed as formulas in which each variable occurs exactly once, form an important class for which optimum orderings of variables can easily be computed. Formally, let us say that $f(x_1, \dots, x_n)$ is a *read-once function* if either (i) $n = 1$ and $f(x_1) = x_1$; or (ii) $f(x_1, \dots, x_n) = g(x_1, \dots, x_k) \circ h(x_{k+1}, \dots, x_n)$, where $\circ$ is one of the binary operators $\{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}, \oplus, \equiv\}$ and where both $g$ and $h$ are read-once functions. In case (i) we obviously have $B(f) = 3$. And in case (ii), exercise 163 proves that
$$
B(f) = \begin{cases}
B(g) + B(h) - 2, & \text{if } \circ \in \{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}\}; \\
B(g) + B(h, \bar{h}) - 2, & \text{if } \circ \in \{\oplus, \equiv\}.
\end{cases} \tag{112}
$$
In order to get a recurrence, we also need the similar formulas
$$
B(f, \bar{f}) = \begin{cases}
4, & \text{if } n = 1; \\
2B(g) + B(h, \bar{h}) - 4, & \text{if } \circ \in \{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}\}; \\
B(g, \bar{g}) + B(h, \bar{h}) - 2, & \text{if } \circ \in \{\oplus, \equiv\}.
\end{cases} \tag{113}
$$

A particularly interesting family of read-once functions arises when we define
$$
\begin{aligned}
u_{m+1}(x_1, \dots, x_{2^{m+1}}) &= v_m(x_1, \dots, x_{2^m}) \wedge v_m(x_{2^m+1}, \dots, x_{2^{m+1}}), \\
v_{m+1}(x_1, \dots, x_{2^{m+1}}) &= u_m(x_1, \dots, x_{2^m}) \oplus u_m(x_{2^m+1}, \dots, x_{2^{m+1}}),
\end{aligned} \tag{114}
$$
and $u_0(x_1) = v_0(x_1) = x_1$; for example, $u_3(x_1, \dots, x_8) = ((x_1 \wedge x_2) \oplus (x_3 \wedge x_4)) \wedge ((x_5 \wedge x_6) \oplus (x_7 \wedge x_8))$. Exercise 165 shows that the BDD sizes for these functions, calculated via (112) and (113), involve Fibonacci numbers:
$$
\begin{aligned}
B(u_{2m}) &= 2^m F_{2m+2} + 2, &\qquad B(u_{2m+1}) &= 2^{m+1} F_{2m+2} + 2; \\
B(v_{2m}) &= 2^m F_{2m+2} + 2, &\qquad B(v_{2m+1}) &= 2^m F_{2m+4} + 2.
\end{aligned} \tag{115}
$$
Thus $u_m$ and $v_m$ are functions of $n = 2^m$ variables whose BDD sizes grow as
$$
\Theta(2^{m/2} \phi^m) = \Theta(n^\beta), \qquad \text{where } \beta = 1/2 + \lg \phi \approx 1.19424. \tag{116}
$$

In fact, the BDD sizes in (115) are optimum for the $u$ and $v$ functions, under all permutations of the variables, because of a fundamental result due to M. Sauerhoff, I. Wegener, and R. Werchner:

**Theorem W.** *If $f(x_1, \dots, x_n) = g(x_1, \dots, x_k) \circ h(x_{k+1}, \dots, x_n)$ is a read-once function, there is a permutation $\pi$ that minimizes $B(f^\pi)$ and $B(f^\pi, \bar{f}^\pi)$ simultaneously, and in which the variables $\{x_1, \dots, x_k\}$ occur either first or last.*

<!-- [Vol. 4A | Book Page 247 | PDF Page 264] -->
<a id="page-247"></a>

*Proof.* Any permutation $(1\pi, \dots, n\pi)$ leads naturally to an "unshuffled" permutation $(1\sigma, \dots, n\sigma)$ in which the first $k$ elements are $\{1, \dots, k\}$ and the last $n - k$ elements are $\{k + 1, \dots, n\}$, retaining the $\pi$ order within each group. For example, if $k = 7$, $n = 9$, and $(1\pi, \dots, 9\pi) = (3, 1, 4, 5, 9, 2, 6, 8, 7)$, we have $(1\sigma, \dots, 9\sigma) = (3, 1, 4, 5, 2, 6, 7, 9, 8)$. Exercise 166 proves that, in appropriate circumstances, we have $B(f^\sigma) \le B(f^\pi)$ and $B(f^\sigma, \bar{f}^\sigma) \le B(f^\pi, \bar{f}^\pi)$. $\blacksquare$

Using this theorem together with (112) and (113), we can readily optimize the ordering of variables for the BDD of any given read-once function. Consider, for example, $(x_1 \vee x_2) \oplus (x_3 \wedge x_4 \wedge x_5) = g(x_1, x_2) \oplus h(x_3, x_4, x_5)$. We have $B(g) = 4$ and $B(g, \bar{g}) = 6$; $B(h) = 5$ and $B(h, \bar{h}) = 8$. For the overall formula $f = g \oplus h$, Theorem W says that there are two candidates for a best ordering $(1\pi, \dots, 5\pi)$, namely $(1, 2, 3, 4, 5)$ and $(4, 5, 1, 2, 3)$. The first of these gives $B(f^\pi) = B(g) + B(h, \bar{h}) - 2 = 10$; the other one excels, with $B(f^\pi) = B(h) + B(g, \bar{g}) - 2 = 9$.

The algorithm in exercise 167 finds an optimum $\pi$ for any read-once function $f(x_1, \dots, x_n)$ in $O(n)$ steps. Moreover, a careful analysis proves that $B(f^\pi) = O(n^\beta)$ in the best ordering, where $\beta$ is the constant in (116). (See exercise 168.)

***Multiplication.** Some of the most interesting Boolean functions, from a mathematical standpoint, are the $m + n$ bits that arise when an $m$-bit number is multiplied by an $n$-bit number:
$$
(x_m \dots x_2 x_1)_2 \times (y_n \dots y_2 y_1)_2 = (z_{m+n} \dots z_2 z_1)_2. \tag{117}
$$
In particular, the "leading bit" $z_{m+n}$, and the "middle bit" $z_n$ when $m = n$, are especially noteworthy. To remove the dependence of this notation on $m$ and $n$, we can imagine that $m = n = \infty$ by letting $x_i = y_j = 0$ for all $i > m$ and $j > n$; then each $z_k$ is a function of $2k$ variables, $z_k = Z_k(x_1, \dots, x_k; y_1, \dots, y_k)$, namely the middle bit of the product $(x_k \dots x_1)_2 \times (y_k \dots y_1)_2$.

The middle bit turns out to be difficult, BDDwise, even when $y$ is constant. Let $Z_{n,a}(x_1, \dots, x_n) = Z_n(x_1, \dots, x_n; a_1, \dots, a_n)$, where $a = (a_n \dots a_1)_2$.

**Theorem X.** *There is a constant $a$ such that $B_{\min}(Z_{n,a}) > \frac{5}{288} \cdot 2^{\lfloor n/2 \rfloor} - 2$.*

*Proof.* [P. Woelfel, *J. Computer and System Sci.* **71** (2005), 520–534.] We may assume that $n = 2t$ is even, since $Z_{2t+1, 2a} = Z_{2t, a}$. Let $x = (x_n \dots x_1)_2$ and $m = ([n\pi \le t] \dots [1\pi \le t])_2$. Then $x = p + q$, where $q = x \mathbin{\&} m$ represents the "known" bits of $x$ after $t$ branches have been taken in a BDD for $Z_{n,a}$ with the ordering $\pi$, and $p = x \mathbin{\&} \bar{m}$ represents the bits yet unknown. Let
$$
P = \{x \mathbin{\&} \bar{m} \mid 0 \le x < 2^n\} \quad \text{and} \quad Q = \{x \mathbin{\&} m \mid 0 \le x < 2^n\}. \tag{118}
$$
For any fixed $a$, the function $Z_{n,a}$ has $2^t$ subfunctions
$$
f_q(p) = \bigl((pa + qa) \gg (n - 1)\bigr) \mathbin{\&} 1, \qquad q \in Q. \tag{119}
$$
We want to show that some $n$-bit number $a$ will make many of these subfunctions differ; in other words we want to find a large subset $Q^* \subseteq Q$ such that
$$
q \in Q^* \text{ and } q' \in Q^* \text{ and } q \ne q' \text{ implies } f_q(p) \ne f_{q'}(p) \text{ for some } p \in P. \tag{120}
$$
Exercise 176 shows in detail how this can be done. $\blacksquare$

<!-- [Vol. 4A | Book Page 248 | PDF Page 265] -->
<a id="page-248"></a>

**Table 1**
BEST AND WORST ORDERINGS FOR THE MIDDLE BIT $z_n$ OF MULTIPLICATION

$$
\begin{array}{c@{\qquad\qquad}c}
x_{11}x_{10}x_9x_7x_8x_6x_{13}x_{15} & x_{10}x_{11}x_9x_8x_7x_{16}x_6x_{15} \\
\times\; x_{16}x_{14}x_{12}x_5x_4x_3x_2x_1 & \times\; x_5x_4x_3x_{12}x_{13}x_2x_1x_{14} \\
B_{\min}(Z_8) = 756 & B_{\max}(Z_8) = 6791 \\[10pt]
x_{24}x_{20}x_{18}x_{16}x_9x_8x_{10}x_{11}x_7x_{12}x_{14}x_{21} & x_{16}x_{17}x_{15}x_{14}x_{24}x_{13}x_{12}x_{11}x_{20}x_{10}x_9x_{23} \\
\times\; x_{22}x_{19}x_{17}x_{15}x_6x_5x_4x_3x_2x_1x_{13}x_{23} & \times\; x_8x_7x_6x_5x_{18}x_4x_{22}x_3x_2x_{19}x_1x_{21} \\
B_{\min}(Z_{12}) = 21931 & B_{\max}(Z_{12}) = 866283
\end{array}
$$

**Table 2**
BEST AND WORST ORDERINGS FOR ALL BITS $\{z_1, \dots, z_{m+n}\}$ OF MULTIPLICATION

$$
\begin{array}{c@{\qquad\qquad}c}
x_{11}x_{16}x_{15}x_{14}x_{13}x_{12}x_{10}x_9 & x_{10}x_8x_9x_{13}x_2x_1x_{11}x_7 \\
\times\; x_8x_7x_6x_5x_4x_3x_2x_1 & \times\; x_{16}x_5x_{15}x_6x_4x_{14}x_3x_{12} \\
B_{\min}(Z_{8,8}^{(1)}, \dots, Z_{8,8}^{(16)}) = 9700 & B_{\max}(Z_{8,8}^{(1)}, \dots, Z_{8,8}^{(16)}) = 28678 \\[10pt]
x_{15}x_{17}x_{24}x_{23}x_{22}x_{21}x_{20}x_{19}x_{18}x_{16}x_{14}x_{13} & x_{17}x_{22}x_{14}x_{13}x_{16}x_{10}x_{20}x_3x_2x_1x_{19}x_{12} \\
\times\; x_1x_2x_3x_4x_5x_6x_7x_8x_9x_{10}x_{11}x_{12} & \times\; x_{24}x_{15}x_9x_8x_{21}x_7x_6x_{11}x_{23}x_5x_4x_{18} \\
B_{\min}(Z_{12,12}^{(1)}, \dots, Z_{12,12}^{(24)}) = 648957 & B_{\max}(Z_{12,12}^{(1)}, \dots, Z_{12,12}^{(24)}) = 4224195 \\[10pt]
x_{17}x_{16}x_{10}x_9x_{11}x_{12}\dots x_{15}x_{18}x_{19}x_{24}x_{23}\dots x_{20} & x_{13}x_{14}x_{12}x_{15}x_{16}x_{17}x_{22}x_{10}x_8x_7x_{18}x_9x_2x_1x_{19}x_6 \\
\qquad\qquad\qquad\quad \times\; x_1x_2x_3x_4x_5x_6x_7x_8 & \qquad\qquad\qquad\quad \times\; x_{24}x_{11}x_{21}x_5x_4x_{23}x_3x_{20} \\
B_{\min}(Z_{16,8}^{(1)}, \dots, Z_{16,8}^{(24)}) = 157061 & B_{\max}(Z_{16,8}^{(1)}, \dots, Z_{16,8}^{(24)}) = 1236251
\end{array}
$$

A good upper bound for the BDD size of the middle bit function when neither operand is constant has been found by K. Amano and A. Maruoka, *Discrete Applied Math.* **155** (2007), 1224–1232:

**Theorem A.** *Let $f(x_1, \dots, x_{2n}) = Z_n(x_1, x_3, \dots, x_{2n-1}; x_2, x_4, \dots, x_{2n})$. Then*
$$
B(f) \le Q(f) < \frac{19}{7} 2^{\lceil 6n/5 \rceil}. \tag{121}
$$

*Proof.* Consider two $n$-bit numbers $x = 2^k x_h + x_l$ and $y = 2^k y_h + y_l$, with $n - k$ unknown bits in each of their high parts $(x_h, y_h)$, while their $k$-bit low parts $(x_l, y_l)$ are both known. Then the middle bit of $xy$ is determined by adding together three $(n - k)$-bit quantities when $k \ge n/2$, namely $x_h y_l \bmod 2^{n-k}$, $x_l y_h \bmod 2^{n-k}$, and $(x_l y_l \gg k) \bmod 2^{n-k}$. Hence level $2k$ of the QDD needs to "remember" only the least significant $n - k$ bits of each of the prior quantities $x_l$, $y_l$, and $x_l y_l \gg k$, a total of $3n - 3k$ bits, and we have $q_{2k} \le 2^{3n-3k}$ in $f$'s quasi-profile. Exercise 177 completes the proof. $\blacksquare$

Amano and Maruoka also discovered another important upper bound. Let $Z_{m,n}^{(p)}(x_1, \dots, x_m; y_1, \dots, y_n)$ denote the $p$th bit $z_p$ of the product (117).

**Theorem Y.** *For all constants $(a_m \dots a_1)_2$ and for all $p$, the BDD and QDD for the function $Z_{m,n}^{(p)}(a_1, \dots, a_m; x_1, \dots, x_n)$ have fewer than $3 \cdot 2^{n/2}$ nodes.*

*Proof.* Exercise 180 proves that $q_k \le 2^{n+1-k}$ for this function. The theorem follows when we combine that result with the obvious upper bound $q_k \le 2^k$. $\blacksquare$

<!-- [Vol. 4A | Book Page 249 | PDF Page 266] -->
<a id="page-249"></a>

Theorem Y shows that the lower bound of Theorem X is best possible, except for a constant factor. It also shows that the BDD base for all $m + n$ product functions $Z_{m,n}^{(p)}(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+n})$ is not nearly as large as $\Theta(2^{m+n})$, which we get for almost all instances of $m + n$ functions of $m + n$ variables:

**Corollary Y.** *If $m \le n$, $B(Z_{m,n}^{(1)}, \dots, Z_{m,n}^{(m+n)}) < 3(m + n)2^{m+(n+1)/2}$.* $\blacksquare$

The best orderings of variables for the middle-bit function $Z_n$ and for the complete BDD base remain mysterious, but empirical results for small $m$ and $n$ give reason to conjecture that the upper bounds of Theorem A and Corollary Y are not far from the truth; see Tables 1 and 2. Here, for example, are the optimum results of $Z_n$ when $n \le 12$:
$$
\begin{array}{r@{\;=\;}cccccccccccc}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
B_{\min}(Z_n) & 4 & 8 & 14 & 31 & 63 & 136 & 315 & 756 & 1717 & 4026 & 9654 & 21931 \\
2^{6n/5} \approx & 2 & 5 & 12 & 28 & 64 & 147 & 338 & 776 & 1783 & 4096 & 9410 & 21619
\end{array}
$$
The ratios $B_{\max}/B_{\min}$ with respect to the full BDD base $\{Z_{m,n}^{(1)}, \dots, Z_{m,n}^{(m+n)}\}$ are surprisingly small in Table 2. Therefore all orderings for that problem might turn out to be roughly equivalent.

**Zero-suppressed BDDs: A combinatorial alternative.** When BDDs are applied to combinatorial problems, a glance at the data in memory often reveals that most of the $\text{HI}$ fields simply point to $\boxed{\perp}$. In such cases, we're better off using a variant data structure called a *zero-suppressed binary decision diagram*, or "ZDD" for short, introduced by Shin-ichi Minato [*ACM/IEEE Design Automation Conf.* **30** (1993), 272–277]. A ZDD has nodes like a BDD, but its nodes are interpreted differently: When an $\textcircled{i}$ node branches to a $\textcircled{j}$ node for $j > i + 1$, it means that the Boolean function is false unless $x_{i+1} = \dots = x_{j-1} = 0$.

For example, the BDDs for independent sets and kernels in (12) have many nodes with $\text{HI} = \boxed{\perp}$. Those nodes go away in the corresponding ZDDs, although a few new nodes must also be added:

![Equation (122): ZDDs for Independent sets and Kernels of the cycle C6](../../assets/vol4a/eq_07_1_4_122.png)
$$
\text{Independent sets} \qquad\qquad \text{The cycle } C_6 \qquad\qquad \text{Kernels} \tag{122}
$$

Notice that we might have $\text{LO} = \text{HI}$ in a ZDD, because of the new conventions. Furthermore, the example on the left shows that a ZDD need not contain $\boxed{\perp}$ at all! About 40% of the nodes in (12) have been eliminated from each diagram.

<!-- [Vol. 4A | Book Page 250 | PDF Page 267] -->
<a id="page-250"></a>

One good way to understand a ZDD is to regard it as a condensed representation of a *family of sets*. Indeed, the ZDDs in (122) represent respectively the families of all independent sets and all kernels of $C_6$. The root node of a ZDD names the smallest element that appears in at least one of the sets; its $\text{HI}$ and $\text{LO}$ branches represent the residual subfamilies that do and don't contain that element; and so on. At the bottom, $\boxed{\perp}$ represents the empty family '$\emptyset$', and $\boxed{\top}$ represents '$\{\emptyset\}$'. For example, the rightmost ZDD in (122) represents the family $\bigl\{\{1, 3, 5\}, \{1, 4\}, \{2, 4, 6\}, \{2, 5\}, \{3, 6\}\bigr\}$, because the $\text{HI}$ branch of the root represents $\bigl\{\{3, 5\}, \{4\}\bigr\}$ and the $\text{LO}$ branch represents $\bigl\{\{2, 4, 6\}, \{2, 5\}, \{3, 6\}\bigr\}$.

Every Boolean function $f(x_1, \dots, x_n)$ is, of course, equivalent to a family of subsets of $\{1, \dots, n\}$, and vice versa. But the family concept gives us a different perspective from the function concept. For example, the family $\bigl\{\{1, 3\}, \{2\}, \{2, 5\}\bigr\}$ has the same ZDD for all $n \ge 5$; but if, say, $n = 7$, the BDD for the function $f(x_1, \dots, x_7)$ that defines this family needs additional nodes to ensure that $x_4 = x_6 = x_7 = 0$ when $f(x) = 1$.

Almost every notion that we've discussed for BDDs has a counterpart in the theory of ZDDs, although the actual data structures are often strikingly different. We can, for example, take the truth table for any given function $f(x_1, \dots, x_n)$ and construct its unique ZDD in a straightforward way, analogous to the construction of its BDD as illustrated in (5). We know that the BDD nodes for $f$ correspond to the "beads" of $f$'s truth table; the ZDD nodes, similarly, correspond to *zeads*, which are binary strings of the form $\alpha\beta$ with $|\alpha| = |\beta|$ and $\beta \ne 0\dots 0$, or with $|\alpha| = |\beta| - 1$. Any binary string corresponds to a unique zead, obtained by lopping off the right half repeatedly, if necessary, until the string either has odd length or its right half is nonzero.

Dear reader, please take a moment now to work exercise 187. (Really.)

The *$z$-profile* of $f(x_1, \dots, x_n)$ is $(z_0, \dots, z_n)$, where $z_k$ is the number of zeads of order $n - k$ in $f$'s truth table, for $0 \le k < n$, namely the number of $\textcircled{$k{+}1$}$ nodes in the ZDD; also $z_n$ is the number of sinks. We write $Z(f) = z_0 + \dots + z_n$ for the total number of nodes. For example, the functions in (122) have $z$-profiles $(1, 1, 2, 2, 2, 1, 1)$ and $(1, 1, 2, 2, 1, 1, 2)$, respectively, so $Z(f) = 10$ in each case.

The basic relations (83)–(85) between profiles and quasi-profiles hold true also for $z$-profiles, but with $q_k'$ counting only *nonzero* subtables of order $n - k$:
$$
\begin{align}
q_k' &\ge z_k, \qquad \text{for } 0 \le k < n; \tag{123} \\
q_k' \le 1 + z_0 + \dots + z_{k-1} \;\; &\text{and} \;\; q_k' \le z_k + \dots + z_n, \quad \text{for } 0 \le k \le n; \tag{124} \\
Z(f) &\ge 2q_k' - 1, \qquad \text{for } 0 \le k \le n. \tag{125}
\end{align}
$$
Consequently the BDD size and the ZDD size can never be wildly different:
$$
Z(f) \le \frac{n}{2}\bigl(B(f) + 1\bigr) + 1 \qquad \text{and} \qquad B(f) \le \frac{n}{2}\bigl(Z(f) + 1\bigr) + 2. \tag{126}
$$
On the other hand, a factor of 50 when $n = 100$ is nothing to sneeze at.

When ZDDs are used to find independent sets and kernels of the contiguous USA, using the original order of (17), the BDD sizes of 428 and 780 go down to 177 and 385, respectively. Sifting reduces these ZDD sizes to 160 and 335. Is anybody sneezing? That's amazingly good, for complicated functions of 49 variables.

<!-- [Vol. 4A | Book Page 251 | PDF Page 268] -->
<a id="page-251"></a>

When we know the ZDDs for $f$ and $g$, we can synthesize them to obtain the ZDDs for $f \wedge g$, $f \vee g$, $f \oplus g$, etc., using algorithms that are very much like the methods we've used for BDDs. Furthermore we can count and/or optimize the solutions of $f$, with analogs of Algorithms C and B; in fact, ZDD-based techniques for counting and optimization turn out to be a bit easier than the corresponding BDD-based algorithms are. With slight modifications of BDD methods, we can also do dynamic variable reordering via sifting. Exercises 197–209 discuss the nuts and bolts of all the basic ZDD procedures.

In general, a ZDD tends to be better than a BDD when we're dealing with functions whose solutions are *sparse*, in the sense that $\nu x$ tends to be small when $f(x) = 1$. And if $f(x)$ itself happens to be sparse, in the sense that it has comparatively few solutions, so much the better.

For example, ZDDs are well suited to *exact cover problems*, defined by an $m \times n$ matrix of $0$s and $1$s: We want to find all ways to choose rows that sum to $(1, 1, \dots, 1)$. Our goal might be, say, to cover a chessboard with 32 dominoes, like

![Equation (127): Three domino coverings of a chessboard](../../assets/vol4a/eq_07_1_4_127.png)
$$
\tag{127}
$$

This is an exact cover problem whose matrix has $8 \times 8 = 64$ columns, one for each cell; there are $2 \times 7 \times 8 = 112$ rows, one for each pair of adjacent cells:
$$
\left(\begin{array}{c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c}
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
& & & & & & \vdots & & & & & & & & & & & & \vdots & & & & & & \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1
\end{array}\right). \tag{128}
$$
Let variable $x_j$ represent the choice (or not) of row $j$. Thus the three solutions in (127) have $(x_1, x_2, x_3, x_4, \dots, x_{110}, x_{111}, x_{112}) = (1, 0, 0, 0, \dots, 1, 0, 1)$, $(1, 0, 0, 0, \dots, 1, 0, 1)$, and $(0, 1, 0, 1, \dots, 1, 0, 0)$, respectively. In general, the solutions to an exact cover problem are represented by the function
$$
f(x_1, \dots, x_m) = \bigwedge_{j=1}^n S_1(X_j) = \bigwedge_{j=1}^n \bigl[\nu X_j = 1\bigr], \tag{129}
$$
where $X_j = \{x_i \mid a_{ij} = 1\}$ and $(a_{ij})$ is the given matrix.

The dominoes-on-a-chessboard ZDD turns out to have only $Z(f) = 2300$ nodes, even though $f$ has $m = 112$ variables in this case. We can use it to prove that there are exactly 12,988,816 coverings such as (127).

<!-- [Vol. 4A | Book Page 252 | PDF Page 269] -->
<a id="page-252"></a>

Similarly, we can investigate more exotic kinds of covering. In

![Equation (130): Chessboard covered with monominoes, dominoes, and trominoes](../../assets/vol4a/eq_07_1_4_130.png)
$$
\tag{130}
$$

for instance, a chessboard has been covered with monominoes, dominoes, and/or trominoes — that is, with rookwise-connected pieces that each have either one, two, or three cells. There are exactly 92,109,458,286,284,989,468,604 ways to do this(!); and we can compute that number almost instantly, doing only about 75 megamems of calculation, by forming a ZDD of size 512,227 on 468 variables.

A special algorithm could be devised to find the ZDD for any given exact cover problem; or we can synthesize the result using (129). See exercise 212.

Incidentally, the problem of domino covering as in (127) is equivalent to finding the perfect matchings of the grid graph $P_8 \mathbin{\square} P_8$, which is bipartite. We will see in Section 7.5.1 that efficient algorithms are available by which perfect matchings can be studied on graphs that are far too large to be treated with BDD/ZDD techniques. In fact, there's even an explicit formula for the number of domino coverings of an $m \times n$ grid. By contrast, general coverings such as (130) fall into a wider category of hypergraph problems for which polynomial-time methods are unlikely to exist as $m, n \to \infty$.

![Mutilated chessboard covered with 30 dominoes](../../assets/vol4a/fig_07_1_4_mutilated_chessboard.png)

An amusing variant of domino covering called the "mutilated chessboard" was considered by Max Black in his book *Critical Thinking* (1946), pages 142 and 394: Suppose we remove opposite corners of the chessboard, and try to cover the remaining cells with 31 dominoes. It's easy to place 30 of them, for example as shown here; but then we're stuck. Indeed, if we consider the corresponding $108 \times 62$ exact cover problem, but leave out the last two constraints of (129), we obtain a ZDD with 1224 nodes from which we can deduce that there are 324,480 ways to choose rows that sum to $(1, 1, \dots, 1, 1, *, *)$. But each of those solutions has at least two $1$s in column 61; therefore the ZDD reduces to $\boxed{\perp}$ after we AND in the constraint $[\nu X_{61} = 1]$. ("Critical thinking" explains why; see exercise 213.) This example reminds us that (i) the size of the final ZDD or BDD in a calculation can be much smaller than the time needed to compute it; and (ii) using our brains can save oodles of computer cycles.

**ZDDs as dictionaries.** Let's switch gears now, to note that ZDDs are advantageous also in applications that have an entirely different flavor. We can use them, for instance, to represent the *five-letter words of English*, the set $\text{WORDS}(5757)$ from the Stanford GraphBase that is discussed near the beginning of this chapter. One way to do this is to consider the function $f(x_1, \dots, x_{25})$ that is defined to be $1$ if and only if the five numbers $(x_1\dots x_5)_2$, $(x_6\dots x_{10})_2$, $\dots$, $(x_{21}\dots x_{25})_2$ encode the letters of an English word, where $\texttt{a} = (00001)_2$, $\dots$, $\texttt{z} = (11010)_2$.

<!-- [Vol. 4A | Book Page 253 | PDF Page 270] -->
<a id="page-253"></a>

For example, $f(0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 1, 1, 0, 0, x_{25}) = x_{25}$. This function of 25 variables has $Z(f) = 6233$ nodes — which isn't bad, since it represents 5757 words.

Of course we've studied many other ways to represent 5757 words, in Chapter 6. The ZDD approach is no match for binary trees or tries or hash tables, when we merely want to do simple searches. But with ZDDs we can also retrieve data that is only partially specified, or data that is only supposed to match a key approximately; many complex queries can be handled with ease.

Furthermore, we don't need to worry very much about having lots of variables when ZDDs are being used. Instead of working with the 25 variables $x_j$ considered above, we can also represent those five-letter words as a sparse function $F(a_1, \dots, z_1, a_2, \dots, z_2, \dots, a_5, \dots, z_5)$ that has $26 \times 5 = 130$ variables, where variable $a_2$ (for example) controls whether the second letter is '$\texttt{a}$'. To indicate that $\texttt{crazy}$ is a word, we make $F$ true when $c_1 = r_2 = a_3 = z_4 = y_5 = 1$ and all other variables are $0$. Equivalently, we consider $F$ to be a family consisting of the 5757 subsets $\{\texttt{w}_1, \texttt{h}_2, \texttt{i}_3, \texttt{c}_4, \texttt{h}_5\}$, $\{\texttt{t}_1, \texttt{h}_2, \texttt{e}_3, \texttt{r}_4, \texttt{e}_5\}$, etc. With these 130 variables the ZDD size $Z(F)$ turns out to be only 5020 instead of 6233.

Incidentally, $B(F)$ is 46,189 — more than nine times as large as $Z(F)$. But $B(f)/Z(f)$ is only $8870/6233 \approx 1.4$ in the 25-variable case. The ZDD world is different from the BDD world in many ways, in spite of having similar algorithms and a similar theory.

One consequence of this difference is a need for new primitive operations by which complex families of subsets can readily be constructed from elementary families. Notice that the simple subset $\{\texttt{f}_1, \texttt{u}_2, \texttt{n}_3, \texttt{n}_4, \texttt{y}_5\}$ is actually an extremely long-winded Boolean function:
$$
\bar{a}_1 \wedge \dots \wedge \bar{e}_1 \wedge f_1 \wedge \bar{g}_1 \wedge \dots \wedge \bar{t}_2 \wedge u_2 \wedge \bar{v}_2 \wedge \dots \wedge \bar{x}_5 \wedge y_5 \wedge \bar{z}_5, \tag{131}
$$
a minterm of 130 Boolean variables. Exercise 203 discusses an important *family algebra*, by which that subset is expressed more naturally as '$\texttt{f}_1 \sqcup \texttt{u}_2 \sqcup \texttt{n}_3 \sqcup \texttt{n}_4 \sqcup \texttt{y}_5$'. With family algebra we can readily describe and compute many interesting collections of words and word fragments (see exercise 222).

**ZDDs to represent simple paths.** An important connection between arbitrary directed, acyclic graphs (dags) and a special class of ZDDs is illustrated in Fig. 28. When every source vertex of the dag has out-degree 1 and every sink vertex has in-degree 1, the ZDD for all oriented paths from a source to a sink has essentially the same "shape" as the original dag. The variables in this ZDD are the *arcs* of the dag, in a suitable topological order. (See exercise 224.)

![Fig. 28. A dag, and the ZDD for its source-to-sink paths.](../../assets/vol4a/fig_07_28.png)

**Fig. 28.** A dag, and the ZDD for its source-to-sink paths. Arcs of the dag correspond to vertices of the ZDD. All branches to $\boxed{\perp}$ have been omitted from the ZDD in order to show the structural similarities more clearly.

<!-- [Vol. 4A | Book Page 254 | PDF Page 271] -->
<a id="page-254"></a>

We can also use ZDDs to represent simple paths in an *undirected* graph. For example, there are 12 ways to go from the upper left corner of a $3 \times 3$ grid to the lower right corner, without visiting any point twice:

![3x3 grid graph](../../assets/vol4a/fig_07_1_4_grid3x3.png)

![Equation (132): 12 simple paths on a 3x3 grid](../../assets/vol4a/eq_07_1_4_132.png)
$$
\tag{132}
$$

![ZDD for simple paths of (132)](../../assets/vol4a/fig_07_1_4_paths_zdd.png)

These paths can be represented by the ZDD shown at the right, which characterizes all sets of suitable edges. For example, we get the first path by taking the $\text{HI}$ branches at $\textcircled{13}$, $\textcircled{36}$, $\textcircled{68}$, and $\textcircled{89}$ of the ZDD. (As in Fig. 28, this diagram has been simplified by omitting all of the uninteresting $\text{LO}$ branches that merely go to $\boxed{\perp}$.) Of course this ZDD isn't a truly great way to represent (132), because that family of paths has only 12 members. But on the larger grid $P_8 \mathbin{\square} P_8$, the number of simple paths from corner to corner turns out to be 789,360,053,252; and they can all be represented by a ZDD that has at most 33580 nodes. Exercise 225 explains how to construct such a ZDD quickly.

A similar algorithm, discussed in exercise 226, constructs a ZDD that represents all *cycles* of a given graph. With a ZDD of size 22275, we can deduce that $P_8 \mathbin{\square} P_8$ has exactly 603,841,648,931 simple cycles. This ZDD may well provide the best way to represent all of those cycles within a computer, and the best way to generate them systematically if desired.

The same ideas work well with graphs from the "real world" that don't have a neat mathematical structure. For example, we can use them to answer a question posed to the author in 2008 by Randal Bryant: "Suppose I wanted to take a driving tour of the Continental U.S., visiting all of the state capitols, and passing through each state only once. What route should I take to minimize the total distance?" The following diagram shows the shortest distances between neighboring capital cities, when restricted to local itineraries that each cross only one state boundary:

![Equation (133): Shortest distances between neighboring U.S. state capitols](../../assets/vol4a/eq_07_1_4_133.png)
$$
\tag{133}
$$

The problem is to choose a subset of these edges that form a Hamiltonian path of smallest total length.

<!-- [Vol. 4A | Book Page 255 | PDF Page 272] -->
<a id="page-255"></a>

Every Hamiltonian path in this graph must clearly either start or end at Augusta, Maine ($\texttt{ME}$). Suppose we start in Sacramento, California ($\texttt{CA}$). Proceeding as above, we can find a ZDD that characterizes all paths from $\texttt{CA}$ to $\texttt{ME}$; this ZDD turns out to have only 7850 nodes, and it quickly tells us that exactly 437,525,772,584 simple paths from $\texttt{CA}$ to $\texttt{ME}$ are possible. In fact, the generating function by number of edges turns out to be
$$
4z^{11} + 124z^{12} + 1539z^{13} + \dots + 33385461z^{46} + 2707075z^{47}; \tag{134}
$$
so the longest such paths are Hamiltonian, and there are exactly 2,707,075 of them. Furthermore, exercise 227 shows how to construct a smaller ZDD, of size 4726, which describes just the Hamiltonian paths from $\texttt{CA}$ to $\texttt{ME}$.

We could repeat this experiment for each of the states in place of California. (Well, the starting point had better be outside of New England, if we are going to get past New York, which is an articulation point of this graph.) For example, there are 483,194 Hamiltonian paths from $\texttt{NJ}$ to $\texttt{ME}$. But exercise 228 shows how to construct a *single* ZDD of size 28808 for the family of all Hamiltonian paths from $\texttt{ME}$ to *any* other final state — of which there are 68,656,026. The answer to Bryant's problem now pops out immediately, via Algorithm B. (The reader may like to try finding a minimum route by hand, before turning to exercise 230 and discovering the absolutely optimum answer.)

***ZDDs and prime implicants.** Finally, let's look at an instructive application in which BDDs and ZDDs are both used simultaneously.

According to Theorem 7.1.1Q, every monotone Boolean function $f$ has a unique shortest two-level representation as an OR of ANDs, called its "disjunctive prime form" — the disjunction of all of its prime implicants. The prime implicants correspond to the minimal points where $f(x) = 1$, namely the binary vectors $x$ for which we have $f(x') = 1$ and $x' \subseteq x$ if and only if $x' = x$. If
$$
f(x_1, x_2, x_3) = x_1 \vee (x_2 \wedge x_3), \tag{135}
$$
for example, the prime implicants of $f$ are $x_1$ and $x_2 \wedge x_3$, while the minimal solutions are $x_1 x_2 x_3 = 100$ and $011$. These minimal solutions can also be expressed conveniently as $e_1$ and $e_2 \sqcup e_3$, using family algebra (see exercise 203).

In general, $x_{i_1} \wedge \dots \wedge x_{i_s}$ is a prime implicant of a monotone function $f$ if and only if $e_{i_1} \sqcup \dots \sqcup e_{i_s}$ is a minimal solution of $f$. Thus we can consider $f$'s prime implicants $\text{PI}(f)$ to be its family of minimal solutions. Notice, however, that $x_{i_1} \wedge \dots \wedge x_{i_s} \subseteq x_{j_1} \wedge \dots \wedge x_{j_t}$ if and only if $e_{i_1} \sqcup \dots \sqcup e_{i_s} \supseteq e_{j_1} \sqcup \dots \sqcup e_{j_t}$; so it's confusing to say that one prime implicant "contains" another. Instead, we say that the shorter one "absorbs" the longer one.

A curious phenomenon shows up in example (135): The diagram ![BDD for f and ZDD for PI(f)](../../assets/vol4a/fig_07_1_4_p255_1.png) is not only the BDD for $f$, it's also the ZDD for $\text{PI}(f)$! Similarly, Fig. 21 at the beginning of this section illustrates not only the BDD for $\langle x_1 x_2 x_3 \rangle$ but also the ZDD for $\text{PI}(\langle x_1 x_2 x_3 \rangle)$. On the other hand, let $g = (x_1 \wedge x_3) \vee x_2$. Then the BDD for $g$ is ![BDD for g](../../assets/vol4a/fig_07_1_4_p255_2.png) but the ZDD for $\text{PI}(g)$ is ![ZDD for PI(g)](../../assets/vol4a/fig_07_1_4_p255_3.png). What's going on here?

<!-- [Vol. 4A | Book Page 256 | PDF Page 273] -->
<a id="page-256"></a>

The key to resolving this mystery lies in the recursive structure on which BDDs and ZDDs are based. Every Boolean function can be represented as
$$
f(x_1, \dots, x_n) = (\bar{x}_1?\; f_0 : f_1) = (\bar{x}_1 \wedge f_0) \vee (x_1 \wedge f_1), \tag{136}
$$
where $f_c$ is the value of $f$ when $x_1$ is replaced by $c$. When $f$ is monotone we also have $f = f_0 \vee (x_1 \wedge f_1)$, because $f_0 \subseteq f_1$. If $f_0 \ne f_1$, the BDD for $f$ is obtained by creating a node $\textcircled{1}$ whose $\text{LO}$ and $\text{HI}$ branches point to the BDDs for $f_0$ and $f_1$. Similarly, it's not difficult to see that the prime implicants of $f$ are
$$
\text{PI}(f) = \text{PI}(f_0) \cup \bigl(e_1 \sqcup (\text{PI}(f_1) \setminus \text{PI}(f_0))\bigr). \tag{137}
$$
(See exercise 253.) This is the recursion that defines the ZDD for $\text{PI}(f)$, when we add the termination conditions for constant functions: The ZDDs for $\text{PI}(0)$ and $\text{PI}(1)$ are $\boxed{\perp}$ and $\boxed{\top}$.

Let's say that a Boolean function $f$ is *sweet* if it is monotone and if the ZDD for $\text{PI}(f)$ is exactly the same as the BDD for $f$. Constant functions are clearly sweet. And nonconstant sweetness is easily characterized:

**Theorem S.** *A Boolean function that depends on $x_1$ is sweet if and only if its prime implicants are $P \cup (x_1 \sqcup Q)$, where $P$ and $Q$ are sweet and independent of $x_1$, and every member of $P$ is absorbed by some member of $Q$.*

*Proof.* See exercise 246. (To say that "$P$ and $Q$ are sweet" means that they each are families of prime implicants that define a sweet Boolean function.) $\blacksquare$

**Corollary S.** *The connectedness function of any graph is sweet.*

*Proof.* The prime implicants of the connectedness function $f$ are the spanning trees of the graph. Every spanning tree that does not include arc $x_1$ has at least one subtree that will be spanning when arc $x_1$ is added to it. Furthermore, all subfunctions of $f$ are the connectedness functions of smaller graphs. $\blacksquare$

Thus, for example, the BDD in Fig. 22, which defines all 431 of the connected subgraphs of $P_3 \mathbin{\square} P_3$, also is the ZDD that defines all 192 of its spanning trees.

Whether $f$ is sweet or not, we can use (137) to compute the ZDD for $\text{PI}(f)$ whenever $f$ is monotone. When we do this we can actually let the BDD nodes and the ZDD nodes *coexist* in the same big base of data: Two nodes with identical $(\text{V}, \text{LO}, \text{HI})$ fields might as well appear only once in memory, even though they might have complete different meanings in different contexts. We use one routine to synthesize $f \wedge \bar{g}$ when $f$ and $g$ point to BDDs, and another routine to form $f \setminus g$ when $f$ and $g$ point to ZDDs; no trouble will arise if these routines happen to share nodes, as long as the variables aren't being reordered. (Of course the cache memos must distinguish BDD facts from ZDD facts when we do this.)

For example, exercise 7.1.1–67 defines an interesting class of self-dual functions called the $Y$ functions, and the BDD for $Y_{12}$ (which is a function of 91 variables) has 748,416 nodes. This function has 2,178,889,774 prime implicants; yet $Z(\text{PI}(Y_{12}))$ is only 217,388. (We can find this ZDD with a computational cost of about 13 gigamems and 660 megabytes.)

<!-- [Vol. 4A | Book Page 257 | PDF Page 274] -->
<a id="page-257"></a>

**A brief history.** The seeds of binary decision diagrams were implicitly planted by Claude Shannon [*Trans. Amer. Inst. Electrical Engineers* **57** (1938), 713–723], in his illustrations of relay-contact networks. Section 4 of that paper showed that any symmetric Boolean function of $n$ variables has a BDD with at most $\binom{n+1}{2}$ branch nodes. Shannon preferred to work with Boolean algebra; but C. Y. Lee, in *Bell System Tech. J.* **38** (1959), 985–999, pointed out several advantages of what he called "binary-decision programs," because any $n$-variable function could be evaluated by executing at most $n$ branch instructions in such a program.

S. Akers coined the name "binary decision diagrams" and pursued the ideas further in *IEEE Trans.* **C-27** (1978), 509–516. He showed how to obtain a BDD from a truth table by working bottom-up, or from algebraic subfunctions by working top-down. He explained how to count the paths from a root to $\boxed{\top}$ or $\boxed{\perp}$, and observed that these paths partition the $n$-cube into disjoint subcubes.

Meanwhile a very similar model of Boolean computation arose in theoretical studies of automata. For example, A. Cobham [*FOCS* **7** (1966), 78–87] related the minimum sizes of branching programs for a sequence of functions $f_n(x_1, \dots, x_n)$ to the space complexity of nonuniform Turing machines that compute this sequence. More significantly, S. Fortune, J. Hopcroft, and E. M. Schmidt [*Lecture Notes in Comp. Sci.* **62** (1978), 227–240] considered "free $B$-schemes," now known as FBDDs, in which no Boolean variable is tested twice on any path (see exercise 35). Among other results, they gave a polynomial-time algorithm to test whether $f = g$, given FBDDs for $f$ and $g$, provided that at least one of those FBDDs is ordered consistently as in a BDD. The theory of finite-state automata, which has intimate connections to BDD structure, was also being developed; thus several researchers worked on problems that are equivalent to analyzing the size, $B(f)$, for various functions $f$. (See exercise 261.)

All of this work was conceptual, not implemented in computer programs, although programmers had found good uses for binary tries and Patrician trees — which are similar to BDDs except that they are trees instead of dags (see Section 6.3). But then Randal E. Bryant discovered that binary decision diagrams are significantly important in practice when they are required to be both *reduced* and *ordered*. His introduction to the subject [*IEEE Trans.* **C-35** (1986), 677–691] became for many years the most cited paper in all of computer science, because it revolutionized the data structures used to represent Boolean functions.

In his paper, Bryant pointed out that the BDD for any function is essentially unique under his conventions, and that most of the functions encountered in practice had BDDs of reasonable size. He presented efficient algorithms to synthesize the BDDs for $f \wedge g$ and $f \oplus g$, etc., from the BDDs for $f$ and $g$. He also showed how to compute the lexicographically least $x$ such that $f(x) = 1$, etc.

Lee, Akers, and Bryant all noted that many functions can profitably coexist in a BDD base, sharing their common subfunctions. A high-performance "package" for BDD base operations, developed by K. S. Brace, R. L. Rudell, and R. E. Bryant [*ACM/IEEE Design Automation Conf.* **27** (1990), 40–45], has strongly influenced all subsequent implementations of BDD toolkits. Bryant summarized the early uses of BDDs in *Computing Surveys* **24** (1992), 293–318.

<!-- [Vol. 4A | Book Page 258 | PDF Page 275] -->
<a id="page-258"></a>

Shin-ichi Minato introduced ZDDs in 1993, as noted above, to improve performance in combinatorial work. He gave a retrospective account of early ZDD applications in *Software Tools for Technology Transfer* **3** (2001), 156–170.

The use of Boolean methods in graph theory was pioneered by K. Maghout [*Comptes Rendus Acad. Sci.* **248** (Paris, 1959), 3522–3523], who showed how to express the maximal independent sets and the minimal dominating sets of any graph or digraph as the prime implicants of a monotone function. Then R. Fortet [*Cahiers du Centre d'Etudes Recherche Operationelle* **1**, 4 (1959), 5–36] considered Boolean approaches to a variety of other problems; for example, he introduced the idea of 4-coloring a graph by assigning two Boolean variables to each vertex, as we have done in (73). P. Camion, in that same journal [**2** (1960), 234–289], transformed integer programming problems into equivalent problems in Boolean algebra, hoping to resolve them via techniques of symbolic logic. This work was extended by others, notably P. L. Hammer and S. Rudeanu, whose book *Boolean Methods in Operations Research* (Springer, 1968) summarized the ideas. Unfortunately, however, their approach foundered, because no good techniques for Boolean calculation were available at the time. The proponents of Boolean methods had to wait until the advent of BDDs before the general Boolean programming problem (7) could be resolved, thanks to Algorithm B. The special case of Algorithm B in which all weights are nonnegative was introduced by B. Lin and F. Somenzi [*International Conf. Computer-Aided Design* **CAD-90** (IEEE, 1990), 88–91]. S. Minato [*Formal Methods in System Design* **10** (1997), 221–242] developed software that automatically converts linear inequalities between integer variables into BDDs that can be manipulated conveniently, somewhat as the researchers of the 1960s had hoped would be possible.

The classic problem of finding a minimum size DNF for a given function also became spectacularly simpler when BDD methods became understood. The latest techniques for that problem are beyond the scope of this book, but Olivier Coudert has given an excellent overview in *Integration* **17** (1994), 97–140.

A fine book by Ingo Wegener, *Branching Programs and Binary Decision Diagrams* (SIAM, 2000), surveys the vast literature of the subject, develops the mathematical foundations carefully, and discusses many ways in which the basic ideas have been generalized and extended.

**Caveat.** We've seen dozens of examples in which the use of BDDs and/or ZDDs has made it possible to solve a wide variety of combinatorial problems with amazing efficiency, and the exercises below contain dozens of additional examples where such methods shine. But BDD and ZDD structures are by no means a panacea; they're only two of the weapons in our arsenal. They apply chiefly to problems that have more solutions than can readily be examined one by one, problems whose solutions have a local structure that allows our algorithms to deal with only relatively few subproblems at a time. In later sections of *The Art of Computer Programming* we shall be studying additional techniques by which other kinds of combinatorial problems can be tamed.

<!-- [Vol. 4A | Book Page 259 | PDF Page 276] -->
<a id="page-259"></a>

### EXERCISES

- **► 1.** $[20]$ Draw the BDDs for all 16 Boolean functions $f(x_1, x_2)$. What are their sizes?
- **► 2.** $[21]$ Draw a planar dag with sixteen vertices, each of which is the root of one of the 16 BDDs in exercise 1.
- **3.** $[16]$ How many Boolean functions $f(x_1, \dots, x_n)$ have BDD size 3 or less?
- **4.** $[21]$ Suppose three fields $\begin{array}{|c|c|c|}\hline \texttt{V} & \texttt{LO} & \texttt{HI} \\\hline\end{array}$ have been packed into a 64-bit word $x$, where $\texttt{V}$ occupies 8 bits and the other two fields occupy 28 bits each. Show that five bitwise instructions will transform $x \mapsto x'$, where $x'$ is equal to $x$ except that a $\texttt{LO}$ or $\texttt{HI}$ value of $0$ is changed to $1$ and vice versa. (Repeating this operation on every branch node $x$ of a BDD for $f$ will produce the BDD for the complementary function, $\bar{f}$.)
- **5.** $[20]$ If you take the BDD for $f(x_1, \dots, x_n)$ and interchange the $\text{LO}$ and $\text{HI}$ pointers of every node, and if you also swap the two sinks $\boxed{\perp} \leftrightarrow \boxed{\top}$, what do you get?
- **6.** $[10]$ Let $g(x_1, x_2, x_3, x_4) = f(x_4, x_3, x_2, x_1)$, where $f$ has the BDD in (6). What is the truth table of $g$, and what are its beads?
- **7.** $[21]$ Given a Boolean function $f(x_1, \dots, x_n)$, let
  $$
  g_k(x_0, x_1, \dots, x_n) = f(x_0, \dots, x_{k-2}, x_{k-1} \vee x_k, x_{k+1}, \dots, x_n) \qquad \text{for } 1 \le k \le n.
  $$
  Find a simple relation between (a) the truth tables and (b) the BDDs of $f$ and $g_k$.
- **8.** $[22]$ Solve exercise 7 with $x_{k-1} \oplus x_k$ in place of $x_{k-1} \vee x_k$.
- **9.** $[16]$ Given the BDD for a function $f(x) = f(x_1, \dots, x_n)$, represented sequentially as in (8), explain how to determine the lexicographically largest $x$ such that $f(x) = 0$.
- **► 10.** $[21]$ Given two BDDs that define Boolean functions $f$ and $f'$, represented sequentially as in (8) and (10), design an algorithm that tests $f = f'$.
- **11.** $[20]$ Does Algorithm C give the correct answer if it is applied to a binary decision diagram that is (a) ordered but not reduced? (b) reduced but not ordered?
- **► 12.** $[M21]$ A *kernel* of a digraph is a set of vertices $K$ such that
  $$
  \begin{aligned}
  v \in K \quad &\text{implies} \quad v \not\longrightarrow u \text{ for all } u \in K; \\
  v \notin K \quad &\text{implies} \quad v \longrightarrow u \text{ for some } u \in K.
  \end{aligned}
  $$
  - **a)** Show that when the digraph is an ordinary graph (that is, when $u \longrightarrow v$ if and only if $v \longrightarrow u$), a kernel is the same as a maximal independent set.
  - **b)** Describe the kernels of the *oriented* cycle $C_n^{\rightarrow}$.
  - **c)** Prove that an acyclic digraph has a *unique* kernel.
- **13.** $[M15]$ How is the concept of a graph kernel related to the concept of (a) a maximal clique? (b) a minimal vertex cover?
- **14.** $[M24]$ How big, exactly, are the BDDs for (a) all independent sets of the cycle graph $C_n$, and (b) all kernels of $C_n$, when $n \ge 3$? (Number the vertices as in (12).)
- **15.** $[M23]$ How many (a) independent sets and (b) kernels does $C_n$ have, when $n \ge 3$?
- **► 16.** $[22]$ Design an algorithm that successively generates all vectors $x_1\dots x_n$ for which $f(x_1, \dots, x_n) = 1$, when a BDD for $f$ is given.
- **17.** $[32]$ If possible, improve the algorithm of exercise 16 so that its running time is $O(B(f)) + O(N)$ when there are $N$ solutions.
- **18.** $[13]$ Play through Algorithm B with the BDD (8) and $(w_1, \dots, w_4) = (1, -2, -3, 4)$.

<!-- [Vol. 4A | Book Page 260 | PDF Page 277] -->
<a id="page-260"></a>

- **19.** $[20]$ What are the largest and smallest possible values of variable $m_k$ in Algorithm B, based only on the weights $(w_1, \dots, w_n)$, not on any details of the function $f$?
- **20.** $[15]$ Devise a fast way to compute the Thue–Morse weights (15) for $1 \le j \le n$.
- **21.** $[05]$ Can Algorithm B *minimize* $w_1 x_1 + \dots + w_n x_n$, instead of maximizing it?
- **► 22.** $[M21]$ Suppose step B3 has been simplified so that '$W_{v+1} - W_{v_l}$' and '$W_{v+1} - W_{v_h}$' are eliminated from the formulas. Prove that the algorithm will still work, when applied to BDDs that represent kernels of graphs.
- **► 23.** $[M20]$ All paths from the root of the BDD in Fig. 22 to $\boxed{\top}$ have exactly eight solid arcs. Why is this not a coincidence?
- **24.** $[M22]$ Suppose twelve weights $(w_{12}, w_{13}, \dots, w_{89})$ have been assigned to the edges of the grid in Fig. 22. Explain how to find a minimum spanning tree in that graph (namely, a spanning tree whose edges have minimum total weight), by applying Algorithm B to the BDD shown there.
- **25.** $[M20]$ Modify Algorithm C so that it computes the generating function for the solutions to $f(x_1, \dots, x_n) = 1$, namely $G(z) = \sum_{x_1=0}^1 \dots \sum_{x_n=0}^1 z^{x_1 + \dots + x_n} f(x_1, \dots, x_n)$.
- **26.** $[M20]$ Modify Algorithm C so that it computes the reliability polynomial for given probabilities, namely
  $$
  F(p_1, \dots, p_n) = \sum_{x_1=0}^1 \dots \sum_{x_n=0}^1 (1 - p_1)^{1-x_1} p_1^{x_1} \dots (1 - p_n)^{1-x_n} p_n^{x_n} f(x_1, \dots, x_n).
  $$
- **► 27.** $[M26]$ Suppose $F(p_1, \dots, p_n)$ and $G(p_1, \dots, p_n)$ are the reliability polynomials for Boolean functions $f(x_1, \dots, x_n)$ and $g(x_1, \dots, x_n)$, where $f \ne g$. Let $q$ be a prime number, and choose independent random integers $q_1, \dots, q_n$, uniformly distributed in the range $0 \le q_k < q$. Prove that $F(q_1, \dots, q_n) \bmod q \ne G(q_1, \dots, q_n) \bmod q$ with probability $\ge (1 - 1/q)^n$. (In particular, if $n = 1000$ and $q = 2^{31} - 1$, different functions lead to different "hash values" under this scheme with probability at least $0.9999995$.)
- **28.** $[M16]$ Let $F(p)$ be the value of the reliability polynomial $F(p_1, \dots, p_n)$ when $p_1 = \dots = p_n = p$. Show that it's easy to compute $F(p)$ from the generating function $G(z)$.
- **29.** $[HM20]$ Modify Algorithm C so that it computes the reliability polynomial $F(p)$ of exercise 28 and also its derivative $F'(p)$, given $p$ and the BDD for $f$.
- **► 30.** $[M21]$ The reliability polynomial is the sum, over all solutions to $f(x_1, \dots, x_n) = 1$, of contributions from all "minterms" $(1 - p_1)^{1-x_1} p_1^{x_1} \dots (1 - p_n)^{1-x_n} p_n^{x_n}$. Explain how to find a solution $x_1\dots x_n$ whose contribution to the total reliability is maximum, given a BDD for $f$ and a sequence of probabilities $(p_1, \dots, p_n)$.
- **31.** $[M21]$ Modify Algorithm C so that it computes the fully elaborated truth table of $f$, formalizing the procedure by which (24) was obtained from Fig. 21.
- **► 32.** $[M20]$ What interpretations of '$\circ$', '$\bullet$', '$\perp$', '$\top$', '$\bar{x}_j$', and '$x_j$' will make the general algorithm of exercise 31 specialize to the algorithms of exercises 25, 26, 29, and 30?
- **► 33.** $[M22]$ Specialize exercise 31 so that we can efficiently compute
  $$
  \sum_{f(x)=1} (w_1 x_1 + \dots + w_n x_n) \qquad \text{and} \qquad \sum_{f(x)=1} (w_1 x_1 + \dots + w_n x_n)^2
  $$
  from the BDD of a Boolean function $f(x) = f(x_1, \dots, x_n)$.

<!-- [Vol. 4A | Book Page 261 | PDF Page 278] -->
<a id="page-261"></a>

- **34.** $[M25]$ Specialize exercise 31 so that we can efficiently compute
  $$
  \max\bigl\{\max_{1\le k\le n} (w_1 x_1 + \dots + w_{k-1} x_{k-1} + w_k' x_k + w_{k+1} x_{k+1} + \dots + w_n x_n + w_k'') \;\big|\; f(x) = 1\bigr\}
  $$
  from the BDD of $f$, given $3n$ arbitrary weights $(w_1, \dots, w_n, w_1', \dots, w_n', w_1'', \dots, w_n'')$.
- **► 35.** $[22]$ A *free binary decision diagram* (FBDD) is a binary decision diagram such as

  ![FBDD example in exercise 35](../../assets/vol4a/fig_07_1_4_ex35.png)

  where the branch variables needn't appear in any particular order, but no variable is allowed to occur more than once on any downward path from the root. (An FBDD is "free" in the sense that every path in the dag is possible: No branch constrains another.)
  - **a)** Design an algorithm to verify that a supposed FBDD is really free.
  - **b)** Show that it's easy to compute the reliability polynomial $F(p_1, \dots, p_n)$ of a Boolean function $f(x_1, \dots, x_n)$, given $(p_1, \dots, p_n)$ and an FBDD that defines $f$, and to compute the number of solutions to $f(x_1, \dots, x_n) = 1$.
- **36.** $[25]$ By extending exercise 31, explain how to compute the elaborated truth table for any given FBDD, if the abstract operators $\circ$ and $\bullet$ are commutative as well as distributive and associative. (Thus we can find optimum solutions as in Algorithm B, or solve problems such as those in exercises 30 and 33, with FBDDs as well as with BDDs.)
- **37.** $[M20]$ (R. L. Rivest and J. Vuillemin, 1976.) A Boolean function $f(x_1, \dots, x_n)$ is called *evasive* if every FBDD for $f$ contains a downward path of length $n$. Let $G(z)$ be the generating function for $f$, as in exercise 25. Prove that $f$ is evasive if $G(-1) \ne 0$.
- **► 38.** $[27]$ Let $I_{s-1}, \dots, I_0$ be branch instructions that define a nonconstant Boolean function $f(x_1, \dots, x_n)$ as in (8) and (10). Design an algorithm that computes the status variables $t_1\dots t_n$, where
  $$
  t_j = \begin{cases}
  +1, & \text{if } f(x_1, \dots, x_n) = 1 \text{ whenever } x_j = 1; \\
  -1, & \text{if } f(x_1, \dots, x_n) = 1 \text{ whenever } x_j = 0; \\
  0, & \text{otherwise.}
  \end{cases}
  $$
  (If $t_1\dots t_n \ne 0\dots 0$, the function $f$ is therefore *canalizing* as defined in Section 7.1.1.) The running time of your algorithm should be $O(n + s)$.
- **39.** $[M20]$ What is the size of the BDD for the threshold function $[x_1 + \dots + x_n \ge k]$?
- **► 40.** $[22]$ Let $g$ be the "condensation" of $f$ obtained by setting $x_{k+1} \leftarrow x_k$ as in (27).
  - **a)** Prove that $B(g) \le B(f)$. [*Hint:* Consider subtables and beads.]
  - **b)** Suppose $h$ is obtained from $f$ by setting $x_{k+2} \leftarrow x_k$. Is $B(h) \le B(f)$?
- **41.** $[M25]$ Assuming that $n \ge 4$, find the BDD size of the Fibonacci threshold functions (a) $\langle x_1^{F_1} x_2^{F_2} \dots x_{n-2}^{F_{n-2}} x_{n-1}^{F_{n-1}} x_n^{F_{n-2}} \rangle$ and (b) $\langle x_n^{F_1} x_{n-1}^{F_2} \dots x_3^{F_{n-2}} x_2^{F_{n-1}} x_1^{F_{n-2}} \rangle$.
- **42.** $[22]$ Draw the BDD base for all symmetric Boolean functions of 3 variables.
- **► 43.** $[22]$ What is $B(f)$ when (a) $f(x_1, \dots, x_{2n}) = [x_1 + \dots + x_n = x_{n+1} + \dots + x_{2n}]$? (b) $f(x_1, \dots, x_{2n}) = [x_1 + x_3 + \dots + x_{2n-1} = x_2 + x_4 + \dots + x_{2n}]$?
- **► 44.** $[M32]$ Determine the maximum possible size, $\Sigma_n$, of $B(f)$ when $f$ is a symmetric Boolean function of $n$ variables.

<!-- [Vol. 4A | Book Page 262 | PDF Page 279] -->
<a id="page-262"></a>

- **45.** $[22]$ Give precise specifications for the Boolean modules that compute the three-in-a-row function as in (33) and (34), and show that the network is well defined.
- **46.** $[M23]$ What is the true BDD size of the three-in-a-row function?
- **47.** $[M21]$ Devise and prove a *converse* of Theorem M: Every Boolean function $f$ with a small BDD can be implemented by an efficient network of modules.
- **48.** $[M22]$ Implement the hidden weighted bit function with a network of modules like Fig. 23, using $a_k = 2 + \lambda k$ and $b_k = 1 + \lambda(n - k)$ connecting wires for $1 \le k < n$. Conclude from Theorem B that the upper bound in Theorem M cannot be improved to $\sum_{k=0}^n 2^{p(a_k, b_k)}$ for any polynomial $p$.
- **49.** $[20]$ Draw the BDD base for the following sets of symmetric Boolean functions: (a) $\{S_{\ge k}(x_1, x_2, x_3, x_4) \mid 1 \le k \le 4\}$; (b) $\{S_k(x_1, x_2, x_3, x_4) \mid 0 \le k \le 4\}$.
- **50.** $[22]$ Draw the BDD base for the functions of the 7-segment display (7.1.2–(42)).
- **51.** $[22]$ Describe the BDD base for binary addition when the input bits are numbered from right to left, namely $(f_{n+1} f_n f_{n-1}\dots f_1)_2 = (x_{2n-1}\dots x_3 x_1)_2 + (x_{2n}\dots x_4 x_2)_2$, instead of from left to right as in (35) and (36).
- **52.** $[20]$ There's a sense in which the BDD base for $m$ functions $\{f_1, \dots, f_m\}$ isn't really very different from a BDD with just one root: Consider the *junction function* $J(u_1, \dots, u_n; v_1, \dots, v_n) = (u_1?\; v_1 : u_2?\; v_2 : \dots : u_n?\; v_n : 0)$, and let
  $$
  f(t_1, \dots, t_{m+1}, x_1, \dots, x_n) = J\bigl(t_1, \dots, t_{m+1}; f_1(x_1, \dots, x_n), \dots, f_m(x_1, \dots, x_n), 1\bigr),
  $$
  where $(t_1, \dots, t_{m+1})$ are new "dummy" variables, placed ahead of $(x_1, \dots, x_n)$ in the ordering. Show that $B(f)$ is almost the same as the size of the BDD base for $\{f_1, \dots, f_m\}$.
- **► 53.** $[23]$ Play through Algorithm R, when it is applied to the binary decision diagram with seven branch nodes in (2).
- **54.** $[17]$ Construct the BDD of $f(x_1, \dots, x_n)$ from $f$'s truth table, in $O(2^n)$ steps.
- **55.** $[M30]$ Explain how to construct the "connectedness BDD" of a graph (like Fig. 22).
- **56.** $[20]$ Modify Algorithm R so that, instead of pushing any unnecessary nodes onto an $\texttt{AVAIL}$ stack, it creates a brand new BDD, consisting of consecutive instructions $I_{s-1}, \dots, I_1, I_0$ that have the compact form $(\bar{v}_k?\; l_k : h_k)$ assumed in Algorithms B and C. (The original nodes input to the algorithm can then all be recycled en masse.)
- **57.** $[25]$ Specify additional actions to be taken between steps R1 and R2 when Algorithm R is extended to compute the restriction of a function. Assume that $\texttt{FIX}[v] = t \in \{0, 1\}$ if variable $v$ is to be given the fixed value $t$; otherwise $\texttt{FIX}[v] < 0$.
- **58.** $[20]$ Prove that the "melded" diagram defined by recursive use of (37) is reduced.
- **► 59.** $[M28]$ Let $h(x_1, \dots, x_n)$ be a Boolean function. Describe the melded BDD $f \diamond g$ in terms of the BDD for $h$, when (a) $f(x_1, \dots, x_{2n}) = h(x_1, \dots, x_n)$ and $g(x_1, \dots, x_{2n}) = h(x_{n+1}, \dots, x_{2n})$; (b) $f(x_1, x_2, \dots, x_{2n}) = h(x_1, x_3, \dots, x_{2n-1})$ and $g(x_1, x_2, \dots, x_{2n}) = h(x_2, x_4, \dots, x_{2n})$. [In both cases we obviously have $B(f) = B(g) = B(h)$.]
- **60.** $[M22]$ Suppose $f(x_1, \dots, x_n)$ and $g(x_1, \dots, x_n)$ have the profiles $(b_0, \dots, b_n)$ and $(b_0', \dots, b_n')$, respectively, and let their respective quasi-profiles be $(q_0, \dots, q_n)$ and $(q_0', \dots, q_n')$. Show that their meld $f \diamond g$ has $B(f \diamond g) \le \sum_{j=0}^n (q_j b_j' + b_j q_j' - b_j b_j')$ nodes.
- **► 61.** $[M27]$ If $\alpha$ and $\beta$ are nodes of the respective BDDs for $f$ and $g$, prove that
  $$
  \text{in-degree}(\alpha \diamond \beta) \le \text{in-degree}(\alpha)\,\text{in-degree}(\beta)
  $$
  in the melded BDD $f \diamond g$. (Imagine that the root of a BDD has in-degree 1.)

<!-- [Vol. 4A | Book Page 263 | PDF Page 280] -->
<a id="page-263"></a>

- **► 62.** $[M21]$ If $f(x) = \bigvee_{j=1}^{\lfloor n/2 \rfloor} (x_{2j-1} \wedge x_{2j})$ and $g(x) = (x_1 \wedge x_n) \vee \bigvee_{j=1}^{\lceil n/2 \rceil - 1} (x_{2j} \wedge x_{2j+1})$, what are the asymptotic values of $B(f)$, $B(g)$, $B(f \diamond g)$, and $B(f \vee g)$ as $n \to \infty$?
- **63.** $[M27]$ Let $f(x_1, \dots, x_n) = M_m(x_1 \oplus x_2, x_3 \oplus x_4, \dots, x_{2m-1} \oplus x_{2m}; x_{2m+1}, \dots, x_n)$ and $g(x_1, \dots, x_n) = M_m(x_2 \oplus x_3, \dots, x_{2m-2} \oplus x_{2m-1}, x_{2m}; \bar{x}_{2m+1}, \dots, \bar{x}_n)$, where $n = 2m + 2^m$. What are $B(f)$, $B(g)$, and $B(f \wedge g)$?
- **64.** $[M21]$ We can compute the median $\langle f_1 f_2 f_3 \rangle$ of three Boolean functions by forming
  $$
  f_4 = f_1 \vee f_2, \qquad f_5 = f_1 \wedge f_2, \qquad f_6 = f_3 \wedge f_4, \qquad f_7 = f_5 \vee f_6.
  $$
  Then $B(f_4) = O(B(f_1)B(f_2))$, $B(f_5) = O(B(f_1)B(f_2))$, $B(f_6) = O(B(f_3)B(f_4)) = O(B(f_1)B(f_2)B(f_3))$; therefore $B(f_7) = O(B(f_5)B(f_6)) = O(B(f_1)^2 B(f_2)^2 B(f_3))$. Prove, however, that $B(f_7)$ is actually only $O(B(f_1)B(f_2)B(f_3))$, and the running time to compute it from $f_5$ and $f_6$ is also $O(B(f_1)B(f_2)B(f_3))$.
- **► 65.** $[M25]$ If $h(x_1, \dots, x_n) = f(x_1, \dots, x_{j-1}, g(x_1, \dots, x_n), x_{j+1}, \dots, x_n)$, prove that $B(h) = O(B(f)^2 B(g))$. Can this upper bound be improved to $O(B(f)B(g))$ in general?
- **66.** $[20]$ Complete Algorithm S by explaining what to do in step S1 if $f \circ g$ turns out to be trivially constant.
- **67.** $[24]$ Sketch the actions of Algorithm S when (41) defines $f$ and $g$, and $\mathit{op} = 1$.
- **68.** $[20]$ Speed up step S10 by streamlining the common case when $\texttt{LEFT}(t) < 0$.
- **69.** $[21]$ Algorithm S ought to have one or more precautionary instructions such as "if $\texttt{NTOP} > \texttt{TBOT}$, terminate the algorithm unsuccessfully," in case it runs out of room. Where are the best places to insert them?
- **70.** $[21]$ Discuss setting $b$ to $\lfloor \lg \texttt{LCOUNT}[l] \rfloor$ instead of $\lceil \lg \texttt{LCOUNT}[l] \rceil$ in step S4.
- **71.** $[20]$ Discuss how to extend Algorithm S to ternary operators.
- **72.** $[25]$ Explain how to eliminate hashing from Algorithm S.
- **► 73.** $[25]$ Discuss the use of "virtual addresses" instead of actual addresses as the links of a BDD: Each pointer $p$ has the form $\pi(p)2^e + \sigma(p)$, where $\pi(p) = p \gg e$ is $p$'s "page" and $\sigma(p) = p \bmod 2^e$ is $p$'s "slot"; the parameter $e$ can be chosen for convenience. Show that, with this approach, only two fields $(\texttt{LO}, \texttt{HI})$ are needed in BDD nodes, because the variable identifier $V(p)$ can be deduced from the virtual address $p$ itself.
- **► 74.** $[M23]$ Explain how to count the number of *self-dual* monotone Boolean functions of $n$ variables, by modifying (49).
- **75.** $[M20]$ Let $\rho_n(x_1, \dots, x_{2^n})$ be the Boolean function that is true if and only if $x_1\dots x_{2^n}$ is the truth table of a *regular* function (see exercise 7.1.1–110). Show that the BDD for $\rho_n$ can be computed by a procedure similar to that of $\mu_n$ in (49).
- **► 76.** $[M22]$ A "clutter" is a family $\mathcal{S}$ of mutually incomparable sets; in other words, $S \not\subseteq S'$ whenever $S$ and $S'$ are distinct members of $\mathcal{S}$. Every set $S \subseteq \{0, 1, \dots, n - 1\}$ can be represented as an $n$-bit integer $s = \sum \{2^e \mid e \in S\}$; so every family of such sets corresponds to a binary vector $x_0 x_1\dots x_{2^n-1}$, with $x_s = 1$ if and only if $s$ represents a set of the family.
  
  Show that the BDD for the function '$[x_0 x_1\dots x_{2^n-1} \text{ corresponds to a clutter}]$' has a simple relation to the BDD for the monotone-function function $\mu_n(x_1, \dots, x_{2^n})$.
- **► 77.** $[M30]$ Show that there's an infinite sequence $(b_0, b_1, b_2, \dots) = (1, 2, 3, 5, 6, \dots)$ such that the profile of the BDD for $\mu_n$ is $(b_0, b_1, \dots, b_{2^{n-1}-1}, b_{2^{n-1}-1}, \dots, b_1, b_0, 2)$. (See Fig. 25.) How many branch nodes of that BDD have $\text{LO} = \boxed{\perp}$?

<!-- [Vol. 4A | Book Page 264 | PDF Page 281] -->
<a id="page-264"></a>

- **► 78.** $[25]$ Use BDDs to determine the number of graphs on 12 labeled vertices for which the maximum vertex degree is $d$, for $0 \le d \le 11$.
- **79.** $[20]$ For $0 \le d \le 11$, compute the probability that a graph on vertices $\{1, \dots, 12\}$ has maximum degree $d$, if each edge is present with probability $1/3$.
- **80.** $[23]$ The recursive algorithm (55) computes $f \wedge g$ in a depth-first manner, while Algorithm S does its computation breadth-first. Do both algorithms encounter the same subproblems $f' \wedge g'$ as they proceed (but in a different order), or does one algorithm consider fewer cases than the other?
- **► 81.** $[20]$ By modifying (55), explain how to compute $f \oplus g$ in a BDD base.
- **► 82.** $[25]$ When the nodes of a BDD base have been endowed with $\texttt{REF}$ fields, explain how those fields should be adjusted within (55) and within Algorithm U.
- **83.** $[M20]$ Prove that if $f$ and $g$ both have reference count 1, we needn't consult the memo cache when computing $\text{AND}(f, g)$ by (55).
- **84.** $[24]$ Suggest strategies for choosing the size of the memo cache and the sizes of the unique tables, when implementing algorithms for BDD bases. What is a good way to schedule periodic garbage collections?
- **85.** $[16]$ Compare the size of a BDD base for the 32 functions of $16 \times 16$-bit binary multiplication with the alternative of just storing a complete table of all possible products.
- **► 86.** $[21]$ The routine $\text{MUX}$ in (62) refers to "obvious" values. What are they?
- **87.** $[20]$ If the median operator $\langle fgh \rangle$ is implemented with a recursive subroutine analogous to (62), what are its "obvious" values?
- **► 88.** $[M25]$ Find functions $f$, $g$, and $h$ for which the recursive ternary computation of $f \wedge g \wedge h$ outperforms any of the binary computations $(f \wedge g) \wedge h$, $(g \wedge h) \wedge f$, $(h \wedge f) \wedge g$.
- **89.** $[15]$ Are the following quantified formulas true or false? (a) $\exists x_1 \exists x_2 f = \exists x_2 \exists x_1 f$. (b) $\forall x_1 \forall x_2 f = \forall x_2 \forall x_1 f$. (c) $\forall x_1 \exists x_2 f \le \exists x_2 \forall x_1 f$. (d) $\forall x_1 \exists x_2 f \ge \exists x_2 \forall x_1 f$.
- **90.** $[M20]$ When $l = m = n = 3$, Eq. (64) corresponds to the $\texttt{MOR}$ operation of $\text{MMIX}$. Is there an analogous formula that corresponds to $\texttt{MXOR}$ (matrix multiplication mod 2)?
- **► 91.** $[26]$ In practice we often want to simplify a Boolean function $f$ with respect to a "care set" $g$, by finding a function $\hat{f}$ with small $B(\hat{f})$ such that
  $$
  f(x) \wedge g(x) \le \hat{f}(x) \le f(x) \vee \bar{g}(x) \qquad \text{for all } x.
  $$
  In other words, $\hat{f}(x)$ must agree with $f(x)$ whenever $x$ satisfies $g(x) = 1$, but we don't care what value $\hat{f}(x)$ assumes when $g(x) = 0$. An appealing candidate for such an $\hat{f}$ is provided by the function $f \downarrow g$, "$f$ constrained by $g$," defined as follows: If $g(x)$ is identically $0$, $f \downarrow g = 0$. Otherwise $(f \downarrow g)(x) = f(y)$, where $y$ is the first element of the sequence $x$, $x \oplus 1$, $x \oplus 2$, $\dots$, such that $g(y) = 1$. (Here we think of $x$ and $y$ as $n$-bit numbers $(x_1\dots x_n)_2$ and $(y_1\dots y_n)_2$. Thus $x \oplus 1 = x \oplus 0\dots 01 = x_1\dots x_{n-1}\bar{x}_n$; $x \oplus 2 = x \oplus 0\dots 010 = x_1\dots x_{n-2}\bar{x}_{n-1}x_n$; etc.)
  - **a)** What are $f \downarrow 1$, $f \downarrow x_j$, and $f \downarrow \bar{x}_j$?
  - **b)** Prove that $(f \wedge f') \downarrow g = (f \downarrow g) \wedge (f' \downarrow g)$.
  - **c)** True or false: $\bar{f} \downarrow g = \overline{f \downarrow g}$.
  - **d)** Simplify the formula $f(x_1, \dots, x_n) \downarrow (x_2 \wedge \bar{x}_3 \wedge \bar{x}_5 \wedge x_6)$.
  - **e)** Simplify the formula $f(x_1, \dots, x_n) \downarrow (x_1 \oplus x_2 \oplus \dots \oplus x_n)$.
  - **f)** Simplify the formula $f(x_1, \dots, x_n) \downarrow ((x_1 \wedge \dots \wedge x_n) \vee (\bar{x}_1 \wedge \dots \wedge \bar{x}_n))$.
  - **g)** Simplify the formula $f(x_1, \dots, x_n) \downarrow (x_1 \wedge g(x_2, \dots, x_n))$.

<!-- [Vol. 4A | Book Page 265 | PDF Page 282] -->
<a id="page-265"></a>

  - **h)** Find functions $f(x_1, x_2)$ and $g(x_1, x_2)$ such that $B(f \downarrow g) > B(f)$.
  - **i)** Devise a recursive way to compute $f \downarrow g$, analogous to (55).
- **92.** $[M27]$ The operation $f \downarrow g$ in exercise 91 sometimes depends on the ordering of the variables. Given $g = g(x_1, \dots, x_n)$, prove that $(f^\pi \downarrow g^\pi) = (f \downarrow g)^\pi$ for all permutations $\pi$ of $\{1, \dots, n\}$ and for all functions $f = f(x_1, \dots, x_n)$ if and only if $g = 0$ or $g$ is a subcube (a conjunction of literals).
- **93.** $[36]$ Given a graph $G$ on the vertices $\{1, \dots, n\}$, construct Boolean functions $f$ and $g$ with the property that an approximating function $\hat{f}$ exists as in exercise 91 with small $B(\hat{f})$ if and only if $G$ can be 3-colored. (Hence the task of minimizing $B(\hat{f})$ is NP-complete.)
- **94.** $[21]$ Explain why (65) performs existential quantification correctly.
- **► 95.** $[20]$ Improve on (65) by testing if $r_l = 1$ before computing $r_h$.
- **96.** $[20]$ Show how to achieve (a) universal quantification $\forall x_{j_1}\dots \forall x_{j_m} f = f \mathbin{\text{A}} g$, and (b) differential quantification $\operatorname{D} x_{j_1}\dots \operatorname{D} x_{j_m} f = f \mathbin{\text{D}} g$, by modifying (65).
- **97.** $[M20]$ Prove that it's possible to compute arbitrary bottom-of-the-BDD quantifications such as $\exists x_{n-5} \forall x_{n-4} \operatorname{D} x_{n-3} \exists x_{n-2} \operatorname{\curlywedge} x_{n-1} \forall x_n f(x_1, \dots, x_n)$ in $O(B(f))$ steps.
- **► 98.** $[22]$ In addition to (70), explain how to define the vertices $\text{ENDPT}(x)$ of $\mathcal{G}$ that have degree $\le 1$. Also characterize $\text{PAIR}(x, y)$, the components of size 2.
- **99.** $[20]$ (R. E. Bryant, 1984.) Every 4-coloring of the US map considered in the text corresponds to 24 solutions of the $\text{COLOR}$ function (73), under permutation of colors. What's a good way to remove this redundancy?
- **► 100.** $[24]$ In how many ways is it possible to 4-color the contiguous USA with exactly 12 states of each color? (Eliminate $\texttt{DC}$ from the graph.)
- **101.** $[20]$ Continuing exercise 100, with colors $\{1, 2, 3, 4\}$, find such a coloring that maximizes $\sum (\text{state weight}) \times (\text{state color})$, where states are weighted as in (18).
- **102.** $[23]$ Design a method to cache the results of functional composition using the following conventions: The system maintains at all times an array of functions $[g_1, \dots, g_n]$, one for each variable $x_j$. Initially $g_j$ is simply the projection function $x_j$, for $1 \le j \le n$. This array can be changed only by the subroutine $\text{NEWG}(j, g)$, which replaces $g_j$ by $g$. The subroutine $\text{COMPOSE}(f)$ always performs functional composition with respect to the current array of replacement functions.
- **► 103.** $[20]$ Mr. B. C. Dull wanted to evaluate the formula
  $$
  \exists y_1 \dots \exists y_m \bigl((y_1 = f_1(x_1, \dots, x_n)) \wedge \dots \wedge (y_m = f_m(x_1, \dots, x_n)) \wedge g(y_1, \dots, y_m)\bigr),
  $$
  for certain functions $f_1, \dots, f_m$, and $g$. But his fellow student, J. H. Quick, found a much simpler formula for the same problem. What was Quick's idea?
- **► 104.** $[21]$ Devise an efficient way to decide whether $f \le g$ or $f \ge g$ or $f \parallel g$, where $f \parallel g$ means that $f$ and $g$ are incomparable, given the BDDs for $f$ and $g$.
- **105.** $[25]$ A Boolean function $f(x_1, \dots, x_n)$ is called *unate* with polarities $(y_1, \dots, y_n)$ if the function $h(x_1, \dots, x_n) = f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ is monotone.
  - **a)** Show that $f$ can be tested for unateness by using the $\operatorname{\curlywedge}$ and $\operatorname{N}$ quantifiers.
  - **b)** Design a recursive algorithm to test unateness in at most $O(B(f)^2)$ steps, given the BDD for $f$. If $f$ is unate, your algorithm should also find appropriate polarities.

<!-- [Vol. 4A | Book Page 266 | PDF Page 283] -->
<a id="page-266"></a>

- **106.** $[25]$ Let $f \mathbin{\$} g \mathbin{\$} h$ denote the relation "$f(x) = g(y) = 1$ implies $h(x \wedge y) = 1$, for all $x$ and $y$." Show that this relation can be evaluated in at most $O(B(f)B(g)B(h))$ steps. [*Motivation:* Theorem 7.1.1H states that $f$ is a Horn function if and only if $f \mathbin{\$} f \mathbin{\$} f$; thus we can test Horn-ness in $O(B(f)^3)$ steps.]
- **107.** $[26]$ Continuing exercise 106, show that it's possible to determine whether or not $f$ is a Krom function in $O(B(f)^4)$ steps. [*Hint:* See Theorem 7.1.1S.]
- **108.** $[HM24]$ Let $b(n, s)$ be the number of $n$-variable Boolean functions with $B(f) \le s$. Prove that $(s - 3)!\, b(n, s) \le (n(s - 1)^2)^{s-2}$ when $s \ge 3$, and explore the ramifications of this inequality when $s = \lfloor 2^n / (n + 1/\ln 2) \rfloor$. *Hint:* See the proof of Theorem 7.1.2S.
- **► 109.** $[HM17]$ Continuing exercise 108, show that almost all Boolean functions of $n$ variables have $B(f^\pi) > 2^n / (n + 1/\ln 2)$, for all permutations $\pi$ of $\{1, \dots, n\}$, as $n \to \infty$.
- **110.** $[25]$ Construct explicit worst-case functions $f_n$ with $B(f_n) = U_n$ in Theorem U.
- **111.** $[M21]$ Verify the summation formula (79) in Theorem U.
- **112.** $[HM23]$ Prove that $\min(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}}) - \hat{b}_k$ is very small, where $\hat{b}_k$ is the number defined in (80), except when $n - \lg n - 1 < k < n - \lg n + 1$.
- **113.** $[20]$ Instead of having two sink nodes, one for each Boolean constant, we could have $2^{16}$ sinks, one for each Boolean function of four variables. Then a BDD could stop four levels earlier, after branching on $x_{n-4}$. Would this be a good idea?
- **114.** $[20]$ Is there a function with profile $(1, 1, 1, 1, 1, 2)$ and quasi-profile $(1, 2, 3, 4, 3, 2)$?
- **► 115.** $[M22]$ Prove the quasi-profile inequalities (84) and (124).
- **116.** $[M21]$ What is the (a) worst case (b) average case of a random quasi-profile?
- **117.** $[M20]$ Compare $Q(f)$ to $B(f)$ when $f = M_m(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+2^m})$.
- **118.** $[M23]$ Show that, from the perspective of Section 7.1.2, the hidden weighted bit function has cost $C(h_n) = O(n)$. What is the exact value of $C(h_4)$?
- **119.** $[20]$ True or false: Every symmetric Boolean function of $n$ variables is a special case of $h_{2n+1}$. (For example, $x_1 \oplus x_2 = h_5(0, 1, 0, x_1, x_2)$.)
- **120.** $[18]$ Explain the hidden-permuted-weighted-bit formula (94).
- **► 121.** $[M22]$ If $f(x_1, \dots, x_n)$ is any Boolean function, its *dual* $f^D$ is $\bar{f}(\bar{x}_1, \dots, \bar{x}_n)$, and its *reflection* $f^R$ is $f(x_n, \dots, x_1)$. Notice that $f^{DD} = f^{RR} = f$ and $f^{DR} = f^{RD}$.
  - **a)** Show that $h_n^{DR}(x_1, \dots, x_n) = h_n(x_2, \dots, x_n, x_1)$.
  - **b)** Furthermore, the hidden weighted bit function satisfies the recurrence
    $$
    h_1(x_1) = x_1, \qquad h_{n+1}(x_1, \dots, x_{n+1}) = \bigl(x_{n+1}?\; h_n(x_2, \dots, x_n, x_1) : h_n(x_1, \dots, x_n)\bigr).
    $$
  - **c)** Define $x\psi$, a permutation on the set of all binary strings $x$, by the recursive rules
    $$
    \epsilon\psi = \epsilon, \qquad (x_1\dots x_n 0)\psi = (x_1\dots x_n\psi)0, \qquad (x_1\dots x_n 1)\psi = (x_2\dots x_n x_1)\psi 1.
    $$
    For example, $1101\psi = (101\psi)1 = (01\psi)11 = (0\psi)111 = (\psi)0111 = 0111$; and we also have $0111\psi = 1101$. Is $\psi$ an involution?
  - **d)** Show that $h_n(x) = \hat{h}_n(x\psi)$, where the function $\hat{h}_n$ has a very small BDD.
- **122.** $[27]$ Construct an FBDD for $h_n$ that has fewer than $n^2$ nodes, when $n > 1$.
- **123.** $[M20]$ Prove formula (97), which enumerates all slates of offset $s$.
- **► 124.** $[27]$ Design an efficient algorithm to compute the profile and quasi-profile of $h_n^\pi$, given a permutation $\pi$. *Hint:* When does the slate $[r_0, \dots, r_{n-k}]$ correspond to a bead?

<!-- [Vol. 4A | Book Page 267 | PDF Page 284] -->
<a id="page-267"></a>

- **► 125.** $[HM34]$ Prove that $B(h_n)$ can be expressed exactly in terms of the sequences
  $$
  A_n = \sum_{k=0}^n \binom{n - k}{2k}, \qquad B_n = \sum_{k=0}^n \binom{n - k}{2k + 1}.
  $$
- **126.** $[HM42]$ Analyze $B(h_n^\pi)$ for the organ-pipe permutation $\pi = (2, 4, \dots, n, \dots, 3, 1)$.
- **127.** $[46]$ Find a permutation $\pi$ that minimizes $B(h_{100}^\pi)$.
- **► 128.** $[25]$ Given a permutation $\pi$ of $\{1, \dots, m + 2^m\}$, explain how to compute the profile and quasi-profile of the permuted $2^m$-way multiplexer
  $$
  M_m^\pi(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+2^m}) = M_m(x_{1\pi}, \dots, x_{m\pi}; x_{(m+1)\pi}, \dots, x_{(m+2^m)\pi}).
  $$
- **129.** $[M25]$ Define $Q_m(x_1, \dots, x_{m^2})$ to be $1$ if and only if the $0\text{--}1$ matrix $(x_{(i-1)m+j})$ has no all-zero row and no all-zero column. Prove that $B(Q_m^\pi) = \Omega(2^m / m^2)$ for all $\pi$.
- **130.** $[HM31]$ The adjacency matrix of an undirected graph $G$ on vertices $\{1, \dots, m\}$ consists of $\binom{m}{2}$ variable entries $x_{uv} = [u \mathrel{\text{---}} v \text{ in } G]$, for $1 \le u < v \le m$. Let $C_{m,k}$ be the Boolean function $[G \text{ has a } k\text{-clique}]$, for some ordering of those $\binom{m}{2}$ variables.
  - **a)** If $1 < k \le \sqrt{m}$, prove that $B(C_{m,k}) \ge \binom{s+t}{s}$, where $s = \binom{k}{2} - 1$ and $t = m + 2 - k^2$.
  - **b)** Consequently $B(C_{m,\lceil m/2 \rceil}) = \Omega(2^{m/3} / \sqrt{m})$, regardless of the variable ordering.
- **131.** $[M28]$ (*The covering function.*) The Boolean function
  $$
  \begin{aligned}
  C(x_1, x_2, \dots, x_p; y_{11}, y_{12}, \dots, y_{1q}, y_{21}, \dots, y_{2q}, \dots, y_{p1}, y_{p2}, \dots, y_{pq}) \\
  = \bigl((x_1 \wedge y_{11}) \vee (x_2 \wedge y_{21}) \vee \dots \vee (x_p \wedge y_{p1})\bigr) \wedge \dots \wedge \bigl((x_1 \wedge y_{1q}) \vee (x_2 \wedge y_{2q}) \vee \dots \vee (x_p \wedge y_{pq})\bigr)
  \end{aligned}
  $$
  is true if and only if all columns of the matrix product
  $$
  x \cdot Y = (x_1 x_2 \dots x_p) \begin{pmatrix}
  y_{11} & y_{12} & \dots & y_{1q} \\
  y_{21} & y_{22} & \dots & y_{2q} \\
  \vdots & \vdots & \ddots & \vdots \\
  y_{p1} & y_{p2} & \dots & y_{pq}
  \end{pmatrix}
  $$
  are positive, i.e., when the rows of $Y$ selected by $x$ "cover" every column of that matrix. The reliability polynomial of $C$ is important in the analysis of fault-tolerant systems.
  - **a)** When a BDD for $C$ tests the variables in the order
    $$
    x_1, y_{11}, y_{12}, \dots, y_{1q}, x_2, y_{21}, y_{22}, \dots, y_{2q}, \dots, x_p, y_{p1}, y_{p2}, \dots, y_{pq},
    $$
    show that the number of nodes is asymptotically $pq 2^{q-1}$ for fixed $q$ as $p \to \infty$.
  - **b)** Find an ordering for which the size is asymptotically $pq 2^{p-1}$ for fixed $p$ as $q \to \infty$.
  - **c)** Prove, however, that $B_{\min}(C) = \Omega(2^{\min(p, q)/2})$ in general.
- **132.** $[32]$ What Boolean functions $f(x_1, x_2, x_3, x_4, x_5)$ have the largest $B_{\min}(f)$?
- **133.** $[20]$ Explain how to compute $B_{\min}(f)$ and $B_{\max}(f)$ from $f$'s master profile chart.
- **134.** $[24]$ Construct the master profile chart, analogous to (102), for the Boolean function $x_1 \oplus \bigl((x_2 \oplus (x_1 \vee (\bar{x}_2 \wedge x_3))) \wedge (x_3 \oplus x_4)\bigr)$. What are $B_{\min}(f)$ and $B_{\max}(f)$? *Hint:* The identity $f(x_1, x_2, x_3, x_4) = f(x_1, x_2, \bar{x}_4, \bar{x}_3)$ saves about half the work.
- **135.** $[M27]$ For all $n \ge 4$, find a Boolean function $\theta_n(x_1, \dots, x_n)$ that is *uniquely thin*, in the sense that $B(\theta_n^\pi) = n + 2$ for exactly one permutation $\pi$. (See (93) and (102).)

<!-- [Vol. 4A | Book Page 268 | PDF Page 285] -->
<a id="page-268"></a>

- **► 136.** $[M34]$ What is the master profile chart of the median-of-medians function
  $$
  \bigl\langle \langle x_{11} x_{12}\dots x_{1n} \rangle \langle x_{21} x_{22}\dots x_{2n} \rangle \dots \langle x_{m1} x_{m2}\dots x_{mn} \rangle \bigr\rangle,
  $$
  when $m$ and $n$ are odd integers? What is the best ordering? (There are $mn$ variables.)
- **137.** $[M38]$ Given a graph, the *optimum linear arrangement problem* asks for a permutation $\pi$ of the vertices that minimizes $\sum_{u \mathrel{\text{---}} v} |u\pi - v\pi|$. Construct a Boolean function $f$ for which this minimum value is characterized by the optimum BDD size $B_{\min}(f)$.
- **► 138.** $[M36]$ The purpose of this exercise is to develop an attractive algorithm that computes the master profile chart for a function $f$, given $f$'s QDD (not its BDD).
  - **a)** Explain how to find $\binom{n+1}{2}$ weights of the master profile chart from a single QDD.
  - **b)** Show that the jump-up operation can be performed easily in a QDD, without garbage collection or hashing. *Hint:* See the "bucket sort" in Algorithm R.
  - **c)** Consider the $2^{n-1}$ orderings of variables in which the $(i + 1)$st is obtained from the $i$th by a jump-up from depth $\rho i + \nu i$ to depth $\nu i - 1$. For example, we get
    $$
    12345\; 21345\; 32145\; 31245\; 43125\; 41325\; 42135\; 42315\; 54231\; 52431\; 53241\; 53421\; 51342\; 51432\; 51243\; 51234
    $$
    when $n = 5$. Show that every $k$-element subset of $\{1, \dots, n\}$ occurs at the top $k$ levels of one of these orderings.
  - **d)** Combine these ideas to design the desired chart-construction algorithm.
  - **e)** Analyze the space and time requirements of your algorithm.
- **139.** $[22]$ Generalize the algorithm of exercise 138 so that (i) it computes a common profile chart for all functions of a BDD base, instead of a single function; and (ii) it restricts the chart to variables $\{x_a, x_{a+1}, \dots, x_b\}$, preserving $\{x_1, \dots, x_{a-1}\}$ at the top and $\{x_{b+1}, \dots, x_n\}$ at the bottom.
- **140.** $[27]$ Explain how to find $B_{\min}(f)$ without knowing all of $f$'s master profile chart.
- **141.** $[30]$ True or false: If $X_1, X_2, \dots, X_m$ are disjoint sets of variables, then an optimum BDD ordering for the variables of $g(h_1(X_1), h_2(X_2), \dots, h_m(X_m))$ can be found by restricting consideration to cases where the variables of each $X_j$ are consecutive.
- **► 142.** $[HM32]$ The representation of threshold functions by BDDs is surprisingly mysterious. Consider the self-dual function $f(x) = \langle x_1^{w_1}\dots x_n^{w_n} \rangle$, where each $w_j$ is a positive integer and $w_1 + \dots + w_n$ is odd. We observed in (28) that $B(f) = O(w_1 + \dots + w_n)^2$; and $B(f)$ is often $O(n)$ even when the weights grow exponentially, as in (29) or exercise 41.
  - **a)** Prove that when $w_1 = 1$, $w_k = 2^{k-2}$ for $1 < k \le m$, and $w_k = 2^m - 2^{n-k}$ for $m < k \le 2m = n$, $B(f)$ grows exponentially as $n \to \infty$, but $B_{\min}(f) = O(n^2)$.
  - **b)** Find weights $\{w_1, \dots, w_n\}$ for which $B_{\min}(f) = \Omega(2^{\sqrt{n}/2})$.
- **143.** $[24]$ Continuing exercise 142(a), find an optimum ordering of variables for the function $\langle x_1 x_2 x_3^2 x_4^4 x_5^8 x_6^{16} x_7^{32} x_8^{64} x_9^{128} x_{10}^{256} x_{11}^{512} x_{12}^{768} x_{13}^{896} x_{14}^{960} x_{15}^{992} x_{16}^{1008} x_{17}^{1016} x_{18}^{1020} x_{19}^{1022} x_{20}^{1023} \rangle$.
- **144.** $[16]$ What is the quasi-profile of the addition functions $\{f_1, f_2, f_3, f_4, f_5\}$ in (36)?
- **145.** $[24]$ Find $B_{\min}(f_1, f_2, f_3, f_4, f_5)$ and $B_{\max}(f_1, f_2, f_3, f_4, f_5)$ of those functions.
- **► 146.** $[M22]$ Let $(b_0, \dots, b_n)$ and $(q_0, \dots, q_n)$ be a BDD base profile and quasi-profile.
  - **a)** Prove that $b_0 \le \min(q_0, (b_1 + q_2)(b_1 + q_2 - 1))$, $b_1 \le \min(b_0 + q_0, q_2(q_2 - 1))$, and $b_0 + b_1 \ge q_0 - q_2$.
  - **b)** Conversely, if $b_0$, $b_1$, $q_0$, and $q_2$ are nonnegative integers that satisfy those inequalities, there is a BDD base with such a profile and quasi-profile.
- **► 147.** $[27]$ Flesh out the details of Rudell's swap-in-place algorithm, using the conventions of Algorithm U and the reference counters of exercise 82.

<!-- [Vol. 4A | Book Page 269 | PDF Page 286] -->
<a id="page-269"></a>

- **148.** $[M21]$ True or false: $B(f_1^\pi, \dots, f_m^\pi) \le 2B(f_1, \dots, f_m)$, after swapping $\textcircled{1} \leftrightarrow \textcircled{2}$.
- **149.** $[M20]$ (Bollig, Löbbing, and Wegener.) Show that, in addition to Theorem $\text{J}^-$, we also have $B(f_1^\pi, \dots, f_m^\pi) \le (2^k - 2)b_0 + B(f_1, \dots, f_m)$ after a jump-down operation of $k - 1$ levels, when $(b_0, \dots, b_n)$ is the profile of $\{f_1, \dots, f_m\}$.
- **150.** $[30]$ When repeated swaps are used to implement jump-up or jump-down, the intermediate results might be much larger than the initial or final BDD. Show that variable jumps can actually be done more directly, with a method whose worst-case running time is $O(B(f_1, \dots, f_m) + B(f_1^\pi, \dots, f_m^\pi))$.
- **151.** $[20]$ Suggest a way to invoke Algorithm J so that each variable is sifted just once.
- **152.** $[25]$ The hidden weighted bit function $h_{100}$ has more than 17.5 trillion nodes in its BDD. By how much does sifting reduce this number? *Hint:* Use exercise 124, instead of actually constructing the diagrams.
- **153.** $[30]$ Put the tic-tac-toe functions $\{y_1, \dots, y_9\}$ of exercise 7.1.2–65 into a BDD base. How many nodes are present when variables are tested in the order $x_1, x_2, \dots, x_9$, $o_1, o_2, \dots, o_9$, from top to bottom? What is $B_{\min}(y_1, \dots, y_9)$?
- **154.** $[20]$ By comparing (104) to (106), can you tell how far each state was moved when it was sifted?
- **► 155.** $[25]$ Let $f_1$ be the independent-set function (105) of the contiguous USA, and let $f_2$ be the corresponding kernel function (see (68)). Find orderings $\pi$ of the states so that (a) $B(f_2^\pi)$ and (b) $B(f_1^\pi, f_2^\pi)$ are as small as you can make them. (Note that the ordering (110) gives $B(f_1^\pi) = 339$, $B(f_2^\pi) = 795$, and $B(f_1^\pi, f_2^\pi) = 1129$.)
- **156.** $[30]$ Theorems $\text{J}^+$ and $\text{J}^-$ suggest that we could save reordering time by only jumping up when sifting, not bothering to jump down. Then we could eliminate steps J3, J5, J6, and J7 of Algorithm J. Would that be wise?
- **157.** $[M24]$ Show that if the $m + 2^m$ variables of the $2^m$-way multiplexer $M_m$ are arranged in any order such that $B(M_m^\pi) > 2^{m+1} + 1$, then sifting will reduce the BDD size.
- **158.** $[M24]$ When a Boolean function $f(x_1, \dots, x_n)$ is symmetrical in the variables $\{x_1, \dots, x_p\}$, it's natural to expect that those variables will appear consecutively in at least one of the reorderings $f^\pi(x_1, \dots, x_n)$ that minimize $B(f^\pi)$. Show, however, that if
  $$
  f(x_1, \dots, x_n) = \bigl[x_1 + \dots + x_p = \lfloor p/3 \rfloor\bigr] + \bigl[x_1 + \dots + x_p = \lceil 2p/3 \rceil\bigr]\, g(x_{p+1}, \dots, x_{p+m}),
  $$
  where $p = n - m$ and $g(y_1, \dots, y_m)$ is any nonconstant Boolean function, then $B(f^\pi) = \frac{1}{3}n^2 + O(n)$ as $n \to \infty$ when $\{x_1, \dots, x_p\}$ are consecutive in $\pi$, but $B(f^\pi) = \frac{1}{4}n^2 + O(n)$ when $\pi$ places about half of those variables at the beginning and half at the end.
- **159.** $[20]$ John Conway's basic rule for Life, exercise 7.1.3–167, is a Boolean function $L(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$. What ordering of those nine variables will make the BDD as small as possible?
- **► 160.** $[24]$ (*Chess Life.*) Consider an $8 \times 8$ matrix $X = (x_{ij})$ of $0$s and $1$s, bordered by infinitely many $0$s on all sides. Let $L_{ij}(X) = L(x_{(i-1)(j-1)}, \dots, x_{ij}, \dots, x_{(i+1)(j+1)})$ be Conway's basic rule at position $(i, j)$. Call $X$ "tame" if $L_{ij}(X) = 0$ whenever $i \notin [1\,..\,8]$ or $j \notin [1\,..\,8]$; otherwise $X$ is "wild," because it activates cells outside the matrix.
  - **a)** How many tame configurations $X$ vanish in one Life step, making all $L_{ij}(X) = 0$?
  - **b)** What is the maximum weight $\sum_{i=1}^8 \sum_{j=1}^8 x_{ij}$ among all such solutions?
  - **c)** How many wild configurations vanish *within* the matrix after one Life step?
  - **d)** What are the minimum and maximum weight, among all such solutions?
  - **e)** How many configurations $X$ make $L_{ij}(X) = 1$ for $1 \le i, j \le 8$?

<!-- [Vol. 4A | Book Page 270 | PDF Page 287] -->
<a id="page-270"></a>

  - **f)** Investigate the tame $8 \times 8$ predecessors of the following patterns:

    ![Patterns (1)-(5) for Exercise 160(f)](../../assets/vol4a/fig_07_1_4_ex160f.png)

    (Here, as in Section 7.1.3, black cells denote $1$s in the matrix.)
- **161.** $[28]$ Continuing exercise 160, write $L(X) = Y = (y_{ij})$ if $X$ is a tame matrix such that $L_{ij}(X) = y_{ij}$ for $1 \le i, j \le 8$.
  - **a)** How many $X$'s satisfy $L(X) = X$ ("still Life")?
  - **b)** Find an $8 \times 8$ still Life with weight 35.
  - **c)** A "flip-flop" is a pair of distinct matrices with $L(X) = Y$, $L(Y) = X$. Count them.
  - **d)** Find a flip-flop for which $X$ and $Y$ both have weight 28.
- **► 162.** $[30]$ (*Caged Life.*) If $X$ and $L(X)$ are tame but $L(L(X))$ is wild, we say that $X$ "escapes" its cage after three steps. How many $6 \times 6$ matrices escape their $6 \times 6$ cage after exactly $k$ steps, for $k = 1, 2, \dots$?
- **163.** $[23]$ Prove formulas (112) and (113) for the BDD sizes of read-once functions.
- **► 164.** $[M27]$ What is the maximum of $B(f)$, over all read-once functions $f(x_1, \dots, x_n)$?
- **165.** $[M21]$ Verify the Fibonacci-based formulas (115) for $B(u_m)$ and $B(v_m)$.
- **166.** $[M29]$ Complete the proof of Theorem W.
- **167.** $[21]$ Design an efficient algorithm that computes a permutation $\pi$ for which both $B(f^\pi)$ and $B(f^\pi, \bar{f}^\pi)$ are minimized, given any read-once function $f(x_1, \dots, x_n)$.
- **► 168.** $[HM40]$ Consider the following binary operations on ordered pairs $z = (x, y)$:
  $$
  \begin{aligned}
  z \circ z' = (x, y) \circ (x', y') &= \bigl(x + x', \min(x + y', x' + y)\bigr); \\
  z \bullet z' = (x, y) \bullet (x', y') &= \bigl(x + x' + \min(y, y'), \max(y, y')\bigr).
  \end{aligned}
  $$
  (These operations are associative and commutative.) Let $S_1 = \{(1, 0)\}$, and
  $$
  S_n = \bigcup_{k=1}^{n-1} \{z \circ z' \mid z \in S_k,\; z' \in S_{n-k}\} \cup \bigcup_{k=1}^{n-1} \{z \bullet z' \mid z \in S_k,\; z' \in S_{n-k}\} \quad \text{for } n > 1.
  $$
  Thus $S_2 = \{(2, 0), (2, 1)\}$; $S_3 = \{(3, 0), (3, 1), (3, 2)\}$; $S_4 = \{(4, 0), \dots, (4, 3), (5, 1)\}$; etc.
  - **a)** Prove that there exists a read-once function $f(x_1, \dots, x_n)$ for which we have $\min_\pi B(f^\pi) = c$ and $\min_\pi B(f^\pi, \bar{f}^\pi) = c'$ if and only if $(\frac{1}{2}c' - 1, c - \frac{1}{2}c' - 1) \in S_n$.
  - **b)** True or false: $0 \le y < x$ for all $(x, y) \in S_n$.
  - **c)** If $z^T = (x + y, x - y)/\sqrt{2}$, show that $z^T \circ {z'}^T = (z \bullet z')^T$ and $z^T \bullet {z'}^T = (z \circ z')^T$.
  - **d)** Prove that $x^2 + y^2 \le n^{2\beta}$ for all $(x, y) \in S_n$, if $\beta$ is the constant in (116). *Hints:* Let $|z|^2 = x^2 + y^2$; it suffices to prove that $|z \bullet z'| \le 2^\beta = \sqrt{2}\phi$ whenever $0 \le y \le x$, $0 \le y' \le x'$, $|z| = r = (1 - \delta)^\beta$, $|z'| = r' = (1 + \delta)^\beta$, and $0 \le \delta \le 1$. If also $y = y'$, $z \bullet z'$ lies inside the ellipse $(a \cos\theta + b \sin\theta, b \sin\theta)$, where $a = r + r'$ and $b = \sqrt{rr'}$.
- **169.** $[M46]$ Is $\min_\pi B(f^\pi) \le B(v_{2m+1})$ for every read-once function $f$ of $2^{2m+1}$ variables?
- **► 170.** $[M25]$ Let's say that a Boolean function is "skinny" if its BDD involves all the variables in the simplest possible way: A skinny BDD has exactly one branch node $\textcircled{j}$ for each variable $x_j$, and either $\text{LO}$ or $\text{HI}$ is a sink node at every branch.
  - **a)** How many Boolean functions $f(x_1, \dots, x_n)$ are skinny in this sense?
  - **b)** How many of them are monotone?
  - **c)** Show that $f_t(x_1, \dots, x_n) = [(x_1\dots x_n)_2 \ge t]$ is skinny when $0 < t < 2^n$ and $t$ is odd.

<!-- [Vol. 4A | Book Page 271 | PDF Page 288] -->
<a id="page-271"></a>

  - **d)** What is the *dual* of the function $f_t$ in part (c)?
  - **e)** Explain how to find the shortest CNF and DNF formulas for $f_t$, given $t$.
- **171.** $[M26]$ Continuing exercise 170, show that a function is *read-once* and *regular* if and only if it is skinny and monotone.
- **172.** $[M27]$ How many skinny functions $f(x_1, \dots, x_n)$ are also Horn functions? How many of them have the property that $f$ and $\bar{f}$ *both* satisfy Horn's condition?
- **► 173.** $[HM28]$ Exactly how many Boolean functions $f(x_1, \dots, x_n)$ are skinny after some reordering of the variables, $f(x_{1\pi}, \dots, x_{n\pi})$?
- **► 174.** $[M39]$ Let $S_n$ be the number of Boolean functions $f(x_1, \dots, x_n)$ whose BDD is "thin" in the sense that it has exactly one node labeled $\textcircled{j}$ for $1 \le j \le n$. Show that $S_n$ is also the number of combinatorial objects of the following types:
  - **a)** *Dellac permutations of order $2n$* (namely, permutations $p_1 p_2\dots p_{2n}$ such that $\lceil k/2 \rceil \le p_k \le n + \lceil k/2 \rceil$ for $1 \le k \le 2n$).
  - **b)** *Genocchi derangements of order $2n + 2$* (namely, permutations $q_1 q_2\dots q_{2n+2}$ such that $q_k > k$ if and only if $k$ is odd, for $1 \le k \le 2n + 2$; also $q_k \ne k$ in a derangement).
  - **c)** *Irreducible Dumont pistols of order $2n + 2$* (namely, sequences $r_1 r_2\dots r_{2n+2}$ such that $k \le r_k \le 2n + 2$ for $1 \le k \le 2n + 2$ and $\{r_1, r_2, \dots, r_{2n+2}\} = \{2, 4, 6, \dots, 2n, 2n + 2\}$, with the special property that $2k \in \{r_1, \dots, r_{2k-1}\}$ for $1 \le k \le n$).
  - **d)** Paths from $(1, 0)$ to $(2n + 2, 0)$ in the directed graph
    $$
    \begin{array}{r@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}l}
    & & & & & & & & & & (7,3) & \longrightarrow & (8,3) & \longrightarrow & \cdots \\
    & & & & & & & & & & \uparrow & & \downarrow & & \\
    & & & & & & (5,2) & \longrightarrow & (6,2) & \longrightarrow & (7,2) & \longrightarrow & (8,2) & \longrightarrow & \cdots \\
    & & & & & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \\
    & & (3,1) & \longrightarrow & (4,1) & \longrightarrow & (5,1) & \longrightarrow & (6,1) & \longrightarrow & (7,1) & \longrightarrow & (8,1) & \longrightarrow & \cdots \\
    & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \\
    (1,0) & \longrightarrow & (2,0) & \longrightarrow & (3,0) & \longrightarrow & (4,0) & \longrightarrow & (5,0) & \longrightarrow & (6,0) & \longrightarrow & (7,0) & \longrightarrow & (8,0) & \longrightarrow & \cdots & .
    \end{array}
    $$
  (Notice that objects of type (d) are very easy to count.)
- **175.** $[M30]$ Continuing exercise 174, find a way to enumerate the Boolean functions whose BDD contains exactly $b_{j-1}$ nodes labeled $\textcircled{j}$, given a profile $(b_0, \dots, b_{n-1}, b_n)$.
- **176.** $[M35]$ To complete the proof of Theorem X, we will use exercise 6.4–78, which states that $\{h_{a,b} \mid a \in A \text{ and } b \in B\}$ is a universal family of hash functions from $n$ bits to $l$ bits, when $h_{a,b}(x) = ((ax + b) \gg (n - l)) \bmod 2^l$, $A = \{a \mid 0 < a < 2^n, a \text{ odd}\}$, $B = \{b \mid 0 \le b < 2^{n-l}\}$, and $0 \le l \le n$. Let $I = \{h_{a,b}(p) \mid p \in P\}$ and $J = \{h_{a,b}(q) \mid q \in Q\}$.
  - **a)** Show that if $2^l - 1 \le 2^{t-1}\epsilon / (1 - \epsilon)$, there are constants $a \in A$ and $b \in B$ for which $|I| \ge (1 - \epsilon)2^l$ and $|J| \ge (1 - \epsilon)2^l$.
  - **b)** Given such an $a$, let $J = \{j_1, \dots, j_{|J|}\}$ where $0 = j_1 < \dots < j_{|J|}$, and choose $Q' = \{q_1, \dots, q_{|J|}\} \subseteq Q$ so that $h_{a,b}(q_k) = j_k$ for $1 \le k \le |J|$. Let $g(q)$ denote the middle $l - 1$ bits of $aq$, namely $(aq \gg (n - l + 1)) \bmod 2^{l-1}$. Prove that $g(q) \ne g(q')$ whenever $q$ and $q'$ are distinct elements of the set $Q'' = \{q_1, q_3, \dots, q_{2\lceil |J|/2 \rceil - 1}\}$.
  - **c)** Prove that the following set $Q^*$ satisfies condition (120), when $l \ge 3$ and $y = a$:
    $$
    Q^* = \{q \mid q \in Q'',\; g(q) \text{ is even, and } g(p) + g(q) = 2^{l-1} \text{ for some } p \in P\}.
    $$
  - **d)** Finally, show that $|Q^*|$ is large enough to prove Theorem X.
- **177.** $[M22]$ Complete the proof of Theorem A by bounding the entire quasi-profile.
- **178.** $[M24]$ (Amano and Maruoka.) Improve the constant in (121) by using a better variable ordering: $Z_n(x_{2n-1}, x_1, x_3, \dots, x_{2n-3}; x_{2n}, x_2, x_4, \dots, x_{2n-2})$.

<!-- [Vol. 4A | Book Page 272 | PDF Page 289] -->
<a id="page-272"></a>

- **179.** $[M47]$ Does the middle bit of multiplication satisfy $B_{\min}(Z_n) = \Theta(2^{6n/5})$?
- **180.** $[M27]$ Prove Theorem Y, using the hint given in the text.
- **181.** $[M21]$ Let $L_{m,n}$ be the *leading bit function* $Z_{m,n}^{(m+n)}(x_1, \dots, x_m; y_1, \dots, y_n)$. Prove that $B_{\min}(L_{m,n}) = O(2^m n)$ when $m \le n$.
- **182.** $[M38]$ (I. Wegener.) Does $B_{\min}(L_{n,n})$ grow exponentially as $n \to \infty$?
- **► 183.** $[M25]$ Draw the first few levels of the BDD for the "limiting leading bit function"
  $$
  \bigl[(.x_1 x_3 x_5\dots)_2 + (.x_2 x_4 x_6\dots)_2 \ge \tfrac{1}{2}\bigr],
  $$
  which has infinitely many Boolean variables. How many nodes $b_k$ are there on level $k$? (We don't allow $(.x_1 x_3 x_5\dots)_2$ or $(.x_2 x_4 x_6\dots)_2$ to end with infinitely many $1$s.)
- **184.** $[M23]$ What are the BDD and ZDD profiles of the permutation function $P_m$?
- **185.** $[M25]$ How large can $Z(f)$ be, when $f$ is a symmetric Boolean function of $n$ variables? (See exercise 44.)
- **186.** $[10]$ What Boolean function of $\{x_1, x_2, x_3, x_4, x_5, x_6\}$ has the ZDD '![ZDD in exercise 186](../../assets/vol4a/fig_07_1_4_ex186.png)'?
- **► 187.** $[20]$ Draw the ZDDs for all 16 Boolean functions $f(x_1, x_2)$ of two variables.
- **188.** $[16]$ Express the 16 Boolean functions $f(x_1, x_2)$ as families of subsets of $\{1, 2\}$.
- **189.** $[18]$ What functions $f(x_1, \dots, x_n)$ have a ZDD equal to their BDD?
- **190.** $[20]$ Describe all functions $f$ for which (a) $Q(f) = B(f)$; (b) $Q(f) = Z(f)$.
- **► 191.** $[HM25]$ How many functions $f(x_1, \dots, x_n)$ have no $\boxed{\perp}$ in their ZDD?
- **192.** $[M20]$ Define the $Z$-transform of binary strings as follows: $\epsilon^Z = \epsilon$, $0^Z = 0$, $1^Z = 1$, and
  $$
  (\alpha\beta)^Z = \begin{cases}
  \alpha^Z \alpha^Z, & \text{if } |\alpha| = n \text{ and } \beta = 0^n; \\
  \alpha^Z 0^n, & \text{if } |\alpha| = n \text{ and } \beta = \alpha; \\
  \alpha^Z \beta^Z, & \text{if } |\alpha| = |\beta| - 1, \text{ or if } |\alpha| = |\beta| = n \text{ and } \alpha \ne \beta \ne 0^n.
  \end{cases}
  $$
  - **a)** What is $11001001000011111^Z$?
  - **b)** True or false: $(\tau^Z)^Z = \tau$ for all binary strings $\tau$.
  - **c)** If $f(x_1, \dots, x_n)$ is a Boolean function with truth table $\tau$, let $f^Z(x_1, \dots, x_n)$ be the Boolean function whose truth table is $\tau^Z$. Show that the profile of $f$ is almost identical to the $z$-profile of $f^Z$, and vice versa. (Therefore Theorem U holds for ZDDs as well as for BDDs, and statistics such as (80) are valid also for $z$-profiles.)
- **193.** $[M21]$ Continuing exercise 192, what is $S_k^Z(x_1, \dots, x_n)$ when $0 \le k \le n$?
- **194.** $[M25]$ How many $f(x_1, \dots, x_n)$ have the $z$-profile $(1, \dots, 1)$? (See exercise 174.)
- **195.** $[24]$ Find $Z(M_2)$, $Z_{\min}(M_2)$, and $Z_{\max}(M_2)$, where $M_2$ is the 4-way multiplexer.
- **196.** $[M21]$ Find a function $f(x_1, \dots, x_n)$ for which $Z(f) = O(n)$ and $Z(\bar{f}) = \Omega(n^2)$.
- **197.** $[25]$ Modify the algorithm of exercise 138 so that it computes the "master $z$-profile chart" of $f$. (Then $Z_{\min}(f)$ and $Z_{\max}(f)$ can be found as in exercise 133.)
- **► 198.** $[23]$ Explain how to compute $\text{AND}(f, g)$ with ZDDs instead of BDDs (see (55)).
- **199.** $[21]$ Similarly, implement (a) $\text{OR}(f, g)$, (b) $\text{XOR}(f, g)$, (c) $\text{BUTNOT}(f, g)$.
- **200.** $[21]$ And similarly, implement $\text{MUX}(f, g, h)$ for ZDDs (see (62)).
- **201.** $[22]$ The projection functions $x_j$ each have a simple 3-node BDD, but their ZDD representations are more complicated. What's a good way to implement these functions in a general-purpose ZDD toolkit?

<!-- [Vol. 4A | Book Page 273 | PDF Page 290] -->
<a id="page-273"></a>

- **202.** $[24]$ What changes are needed to the swap-in-place algorithm of exercise 147, when levels $\textcircled{u} \leftrightarrow \textcircled{v}$ are being interchanged in a ZDD base instead of a BDD base?
- **► 203.** $[M24]$ (*Family algebra.*) The following algebraic conventions are useful for dealing with finite families of finite subsets of positive integers, and with their representation as ZDDs. The simplest such families are the *empty family*, denoted by $\emptyset$ and represented by $\boxed{\perp}$; the *unit family* $\{\emptyset\}$, denoted by $\epsilon$ and represented by $\boxed{\top}$; and the *elementary families* $\{\{j\}\}$ for $j \ge 1$, denoted by $e_j$ and represented by a branch node $\textcircled{j}$ with $\text{LO} = \boxed{\perp}$ and $\text{HI} = \boxed{\top}$. (Exercise 186 illustrates the ZDD for $e_3$.)
  
  Two families $f$ and $g$ can be combined with the usual set operations:
  - The *union* $f \cup g = \{\alpha \mid \alpha \in f \text{ or } \alpha \in g\}$ is implemented by $\text{OR}(f, g)$;
  - The *intersection* $f \cap g = \{\alpha \mid \alpha \in f \text{ and } \alpha \in g\}$ is implemented by $\text{AND}(f, g)$;
  - The *difference* $f \setminus g = \{\alpha \mid \alpha \in f \text{ and } \alpha \notin g\}$ is implemented by $\text{BUTNOT}(f, g)$;
  - The *symmetric difference* $f \oplus g = (f \setminus g) \cup (g \setminus f)$ is implemented by $\text{XOR}(f, g)$.
  
  And we also define three new ways to construct families of subsets:
  - The *join* $f \sqcup g = \{\alpha \cup \beta \mid \alpha \in f \text{ and } \beta \in g\}$, sometimes written just $fg$;
  - The *meet* $f \sqcap g = \{\alpha \cap \beta \mid \alpha \in f \text{ and } \beta \in g\}$;
  - The *delta* $f \boxplus g = \{\alpha \oplus \beta \mid \alpha \in f \text{ and } \beta \in g\}$.
  
  All three are commutative and associative: $f \sqcup g = g \sqcup f$, $f \sqcup (g \sqcup h) = (f \sqcup g) \sqcup h$, etc.
  - **a)** Suppose $f = \bigl\{\emptyset, \{1, 2\}, \{1, 3\}\bigr\} = \epsilon \cup \bigl(e_1 \sqcup (e_2 \cup e_3)\bigr)$ and $g = \bigl\{\{1, 2\}, \{3\}\bigr\} = (e_1 \sqcup e_2) \cup e_3$. What are $f \sqcup g$ and $(f \sqcap g) \setminus (f \boxplus e_1)$?
  - **b)** Any family $f$ can also be regarded as a Boolean function $f(x_1, x_2, \dots)$, where $\alpha \in f \iff f([1 \in \alpha], [2 \in \alpha], \dots) = 1$. Describe the operations $\sqcup$, $\sqcap$, and $\boxplus$ in terms of Boolean logical formulas.
  - **c)** Which of the following formulas hold for all families $f$, $g$, and $h$? (i) $f \sqcup (g \cup h) = (f \sqcup g) \cup (f \sqcup h)$; (ii) $f \sqcap (g \cup h) = (f \sqcap g) \cup (f \sqcap h)$; (iii) $f \sqcup (g \sqcap h) = (f \sqcup g) \sqcap (f \sqcup h)$; (iv) $f \cup (g \sqcup h) = (f \cup g) \sqcup (f \cup h)$; (v) $f \boxplus \emptyset = \emptyset \sqcap g = h \sqcup \emptyset$; (vi) $f \sqcap \epsilon = \epsilon$.
  - **d)** We say that $f$ and $g$ are *orthogonal*, written $f \perp g$, if $\alpha \cap \beta = \emptyset$ for all $\alpha \in f$ and all $\beta \in g$. Which of the following statements is true for all families $f$ and $g$? (i) $f \perp g \iff f \sqcap g = \epsilon$; (ii) $f \perp g \implies |f \sqcup g| = |f||g|$; (iii) $|f \sqcup g| = |f||g| \implies f \perp g$; (iv) $f \perp g \iff f \sqcup g = f \boxplus g$.
  - **e)** Describe all families $f$ for which the following statements hold: (i) $f \cup g = g$ for all $g$; (ii) $f \sqcup g = g$ for all $g$; (iii) $f \sqcap g = g$ for all $g$; (iv) $f \sqcup (e_1 \sqcup e_2) = f$; (v) $f \sqcup (e_1 \cup e_2) = f$; (vi) $f \boxplus ((e_1 \sqcup e_2) \cup e_3) = f$; (vii) $f \boxplus f = \epsilon$; (viii) $f \sqcap f = f$.
- **► 204.** $[M25]$ Continuing exercise 203, two further operations are also important:
  - the *quotient* $f / g = \{\alpha \mid \alpha \cup \beta \in f \text{ and } \alpha \cap \beta = \emptyset, \text{ for all } \beta \in g\}$.
  - the *remainder* $f \bmod g = f \setminus \bigl(g \sqcup (f / g)\bigr)$.
  
  The quotient is sometimes also called the "cofactor" of $f$ with respect to $g$.
  - **a)** Prove that $f / (g \cup h) = (f / g) \cap (f / h)$.
  - **b)** Suppose $f = \bigl\{\{1, 2\}, \{1, 3\}, \{2\}, \{3\}, \{4\}\bigr\}$. What are $f / e_2$ and $f / (f / e_2)$?
  - **c)** Simplify the expressions $f / \emptyset$, $f / \epsilon$, $f / f$, and $(f \bmod g) / g$, for arbitrary $f$ and $g$.
  - **d)** Show that $f / g = f / (f / (f / g))$. *Hint:* Start with the relation $g \subseteq f / (f / g)$.
  - **e)** Prove that $f / g$ can also be defined as $\bigcup \{h \mid g \sqcup h \subseteq f \text{ and } g \perp h\}$.
  - **f)** Given $f$ and $j$, show that $f$ has a unique representation $(e_j \sqcup g) \cup h$ with $e_j \perp (g \cup h)$.
  - **g)** True or false: $(f \sqcup g) \bmod e_j = (f \bmod e_j) \sqcup (g \bmod e_j)$; $(f \sqcap g) / e_j = (f / e_j) \sqcap (g / e_j)$.
- **205.** $[M25]$ Implement the five basic operations of family algebra, namely (a) $f \sqcup g$, (b) $f \sqcap g$, (c) $f \boxplus g$, (d) $f / g$, and (e) $f \bmod g$, using the conventions of exercise 198.

<!-- [Vol. 4A | Book Page 274 | PDF Page 291] -->
<a id="page-274"></a>

- **206.** $[M46]$ What are the worst-case running times of the algorithms in exercise 205?
- **► 207.** $[M25]$ When one or more projection functions $x_j$ are needed in applications, as in exercise 201, the following "symmetrizing" operation turns out to be very handy:
  $$
  (e_{i_1} \cup e_{i_2} \cup \dots \cup e_{i_l}) \mathbin{\S} k = S_k(x_{i_1}, x_{i_2}, \dots, x_{i_l}), \qquad \text{integer } k \ge 0.
  $$
  For example, $e_j \mathbin{\S} 1 = x_j$; $e_j \mathbin{\S} 0 = \bar{x}_j$; $(e_i \cup e_j) \mathbin{\S} 1 = x_i \oplus x_j$; $(e_2 \cup e_3 \cup e_5) \mathbin{\S} 2 = (x_2 \wedge x_3 \wedge \bar{x}_5) \vee (x_2 \wedge \bar{x}_3 \wedge x_5) \vee (\bar{x}_2 \wedge x_3 \wedge x_5)$. Show that it's easy to implement this operation. (Notice that $e_{i_1} \cup \dots \cup e_{i_l}$ has a very simple ZDD of size $l + 2$, when $l > 0$.)
- **► 208.** $[16]$ By modifying Algorithm C, show that all solutions of a Boolean function can readily be counted when its ZDD is given instead of its BDD.
- **209.** $[M21]$ Explain how to compute the fully elaborated truth table of a Boolean function from its ZDD representation. (See exercise 31.)
- **► 210.** $[23]$ Given the ZDD for $f$, show how to construct the ZDD for the function
  $$
  g(x) = \bigl[f(x) = 1 \text{ and } \nu x = \max\{\nu y \mid f(y) = 1\}\bigr].
  $$
- **211.** $[M20]$ When $f$ describes the solutions to an exact cover problem, is $Z(f) \le B(f)$?
- **► 212.** $[25]$ What's a good way to compute the ZDD for an exact cover problem?
- **213.** $[16]$ Why can't the mutilated chessboard be perfectly covered with dominoes?
- **► 214.** $[21]$ When some shape is covered by dominoes, we say that the covering is *faultfree* if every straight line that passes through the interior of the shape also passes through the interior of some domino. For example, the right-hand covering in (127) is faultfree, but the middle one isn't; and the left-hand one has faults galore.
  
  How many domino coverings of a chessboard are faultfree?
- **215.** $[21]$ Japanese tatami mats are $1 \times 2$ rectangles that are traditionally used to cover rectangular floors in such a way that no four mats meet at any corner. For example, Fig. 29(a) shows a $6 \times 5$ pattern from the 1641 edition of Mitsuyoshi Yoshida's *Jinkōki*, a book first published in 1627.
  
  Find all domino coverings of a chessboard that are also tatami tilings.

![Fig. 29. Two nice examples: (a) A 17th-century tatami tiling; (b) a tricolored domino covering.](../../assets/vol4a/fig_07_29.png)

**Fig. 29.** Two nice examples: (a) A 17th-century tatami tiling; (b) a tricolored domino covering.

- **► 216.** $[30]$ Figure 29(b) shows a chessboard covered with red, white, and blue dominoes, in such a way that no two dominoes of the same color are next to each other.
  - **a)** In how many ways can this be done?
  - **b)** How many of the 12,988,816 domino coverings are 3-colorable?
- **217.** $[29]$ The monomino/domino/tromino covering illustrated in (130) happens to satisfy an additional constraint: *No two congruent pieces are adjacent.* How many of the 92 sextillion coverings mentioned in the text are "separated," in this sense?
- **► 218.** $[24]$ Apply BDD and ZDD techniques to the problem of Langford pairs, discussed at the beginning of this chapter.

<!-- [Vol. 4A | Book Page 275 | PDF Page 292] -->
<a id="page-275"></a>

- **219.** $[20]$ What is $Z(F)$ when $F$ is the family (a) $\texttt{WORDS}(1000)$; $\dots$; (e) $\texttt{WORDS}(5000)$?
- **► 220.** $[21]$ The $z$-profile of the 5757 SGB words, represented with 130 variables $a_1\,..\,z_5$ as discussed in (131), is $(1, 1, 1, \dots, 1, 1, 1, 23, 3, \dots, 6, 2, 0, 3, 2, 1, 1, 2)$.
  - **a)** Explain the entries 23 and 3, which correspond to the variables $a_2$ and $b_2$.
  - **b)** Explain the final entries $0, 3, 2, 1, 1, 2$, which correspond to $v_5, w_5, x_5$, etc.
- **► 221.** $[M27]$ Only 5020 nodes are needed to represent the 5757 most common five-letter words of English, using the 130-variable representation, because of special linguistic properties. But there are $26^5 = 11{,}881{,}376$ possible five-letter words. Suppose we choose 5757 of them at random; how big will the ZDD be then, on average?
- **► 222.** $[27]$ When family algebra is applied to five-letter words as in (131), the 130 variables are called $a_1, b_1, \dots, z_5$ instead of $x_1, x_2, \dots, x_{130}$; and the corresponding elementary families are denoted by the symbols $\texttt{a}_1, \texttt{b}_1, \dots, \texttt{z}_5$ instead of $e_1, e_2, \dots, e_{130}$. Thus the family $F = \texttt{WORDS}(5757)$ can be constructed by synthesizing the formula
  $$
  F = (\texttt{w}_1 \sqcup \texttt{h}_2 \sqcup \texttt{i}_3 \sqcup \texttt{c}_4 \sqcup \texttt{h}_5) \cup \dots \cup (\texttt{f}_1 \sqcup \texttt{u}_2 \sqcup \texttt{n}_3 \sqcup \texttt{n}_4 \sqcup \texttt{y}_5) \cup \dots \cup (\texttt{p}_1 \sqcup \texttt{u}_2 \sqcup \texttt{p}_3 \sqcup \texttt{a}_4 \sqcup \texttt{l}_5).
  $$
  - **a)** Let $\wp$ denote the *universal family* of all subsets of $\{a_1, \dots, z_5\}$, also called the "power set." What does the formula $F \sqcap \wp$ signify?
  - **b)** Let $X = X_1 \sqcup \dots \sqcup X_5$, where $X_j = \{\texttt{a}_j, \texttt{b}_j, \dots, \texttt{z}_j\}$. Interpret the formula $F \sqcap X$.
  - **c)** Find a simple formula for all words of $F$ that match the pattern $\texttt{t*u*h}$.
  - **d)** Find a formula for all SGB words that contain exactly $k$ vowels, for $0 \le k \le 5$ (considering only $\texttt{a}$, $\texttt{e}$, $\texttt{i}$, $\texttt{o}$, and $\texttt{u}$ to be vowels). Let $V_j = \texttt{a}_j \cup \texttt{e}_j \cup \texttt{i}_j \cup \texttt{o}_j \cup \texttt{u}_j$.
  - **e)** How many patterns in which exactly three letters are specified are matched by at least one SGB word? (For example, $\texttt{m*tc*}$ is such a pattern.) Give a formula.
  - **f)** How many of those patterns are matched at least twice (e.g., $\texttt{*atc*}$)?
  - **g)** Express all words that remain words when a '$\texttt{b}$' is changed to '$\texttt{o}$'.
  - **h)** What's the significance of the formula $F / V_2$?
  - **i)** Contrast $(X_1 \sqcup V_2 \sqcup V_3 \sqcup V_4 \sqcup X_5) \cap F$ with $(X_1 \sqcup X_5) \setminus \bigl((\wp \setminus F) / (V_2 \sqcup V_3 \sqcup V_4)\bigr)$.
- **223.** $[28]$ A "median word" is a five-letter word $\mu = \mu_1\dots \mu_5$ that can be obtained from three words $\alpha = \alpha_1\dots \alpha_5$, $\beta = \beta_1\dots \beta_5$, $\gamma = \gamma_1\dots \gamma_5$ by the rule $[\alpha_i = \mu_i] + [\beta_i = \mu_i] + [\gamma_i = \mu_i] = 2$ for $1 \le i \le 5$. For example, $\texttt{mixed}$ is a median of the words $\{\texttt{fixed}, \texttt{mixer}, \texttt{mound}\}$, and also of $\{\texttt{mated}, \texttt{mixup}, \texttt{nixed}\}$. But $\texttt{noted}$ is not a median of $\{\texttt{notes}, \texttt{voted}, \texttt{naked}\}$, because each of those words has $\texttt{e}$ in position 4.
  - **a)** Show that $\{d(\alpha, \mu), d(\beta, \mu), d(\gamma, \mu)\}$ is either $\{1, 1, 3\}$ or $\{1, 2, 2\}$ whenever $\mu$ is a median of $\{\alpha, \beta, \gamma\}$. (Here $d$ denotes Hamming distance.)
  - **b)** How many medians can be obtained from $\texttt{WORDS}(n)$, when $n = 100$? $1000$? $5757$?
  - **c)** How many of those medians belong to $\texttt{WORDS}(m)$, when $m = 100$? $1000$? $5757$?
- **► 224.** $[20]$ Suppose we form the ZDD for all source-to-sink paths in a dag, as in Fig. 28, when the dag happens to be a forest; that is, assume that every non-source vertex of the dag has in-degree 1. Show that the corresponding ZDD is essentially the same as the binary tree that represents the forest under the "natural correspondence between forests and binary trees," Eqs. 2.3.2–(1) through 2.3.2–(3).
- **► 225.** $[30]$ Design an algorithm that will produce a ZDD for all sets of edges that form a simple path from $s$ to $t$, given a graph and two distinct vertices $\{s, t\}$ of the graph.
- **► 226.** $[20]$ Modify the algorithm of exercise 225 so that it yields a ZDD for all of the simple *cycles* in a given graph.
- **227.** $[20]$ Similarly, modify it so that it considers only *Hamiltonian paths* from $s$ to $t$.

<!-- [Vol. 4A | Book Page 276 | PDF Page 293] -->
<a id="page-276"></a>

- **228.** $[21]$ And mutate it once more, for Hamiltonian paths from $s$ to *any* other vertex.
- **229.** $[15]$ There are 587,218,421,488 paths from $\texttt{CA}$ to $\texttt{ME}$ in the graphs (18), but only 437,525,772,584 such paths in (133). Explain the discrepancy.
- **230.** $[25]$ Find the Hamiltonian paths of (133) that have minimum and maximum total length. What is the *average* length, if all Hamiltonian paths are equally likely?
- **231.** $[23]$ In how many ways can a king travel from one corner of a chessboard to the opposite corner, never occupying the same cell twice? (These are the simple paths from corner to corner of the graph $P_8 \mathbin{\boxtimes} P_8$.)
- **► 232.** $[23]$ Continuing exercise 231, a *king's tour* of the chessboard is an oriented Hamiltonian cycle of $P_8 \mathbin{\boxtimes} P_8$. Determine the exact number of king's tours. What is the longest possible king's tour, in terms of Euclidean distance traveled?
- **► 233.** $[25]$ Design an algorithm that builds a ZDD for the family of all *oriented cycles* of a given digraph. (See exercise 226.)
- **234.** $[22]$ Apply the algorithm of exercise 233 to the directed graph on the 49 postal codes $\texttt{AL}, \texttt{AR}, \dots, \texttt{WY}$ of (18), with $\texttt{XY} \longrightarrow \texttt{YZ}$ as in exercise 7–54(b). For example, one such oriented cycle is $\texttt{NC} \longrightarrow \texttt{CT} \longrightarrow \texttt{TN} \longrightarrow \texttt{NC}$. How many oriented cycles are possible? What are the minimum and maximum cycle lengths?
- **235.** $[22]$ Form a digraph on the five-letter words of English by saying that $x \longrightarrow y$ when the last three letters of $x$ match the first three letters of $y$ (e.g., $\texttt{crown} \longrightarrow \texttt{owner}$). How many oriented cycles does this digraph have? What are the longest and shortest?
- **► 236.** $[M25]$ Many extensions to the family algebra of exercise 203 suggest themselves when ZDDs are applied to combinatorial problems, including the following five operations on families of sets:
  - The *maximal elements* $f^\uparrow = \{\alpha \in f \mid \beta \in f \text{ and } \alpha \subseteq \beta \text{ implies } \alpha = \beta\}$;
  - The *minimal elements* $f^\downarrow = \{\alpha \in f \mid \beta \in f \text{ and } \alpha \supseteq \beta \text{ implies } \alpha = \beta\}$;
  - The *nonsubsets* $f \mathbin{\nearrow} g = \{\alpha \in f \mid \beta \in g \text{ implies } \alpha \not\subseteq \beta\}$;
  - The *nonsupersets* $f \mathbin{\searrow} g = \{\alpha \in f \mid \beta \in g \text{ implies } \alpha \not\supseteq \beta\}$;
  - The *minimal hitting sets* $f^\sharp = \{\alpha \mid \beta \in f \text{ implies } \alpha \cap \beta \ne \emptyset\}^\downarrow$.
  
  For example, when $f$ and $g$ are the families of exercise 203(a) we have $f^\uparrow = e_1 \sqcup (e_2 \cup e_3)$, $f^\downarrow = \epsilon$, $f^\sharp = \emptyset$, $g^\uparrow = g^\downarrow = g$, $g^\sharp = (e_1 \cup e_2) \sqcup e_3$, $f \mathbin{\nearrow} g = e_1 \sqcup e_3$, $f \mathbin{\searrow} g = \epsilon$, $g \mathbin{\nearrow} f = g \mathbin{\searrow} f = \emptyset$.
  - **a)** Prove that $f \mathbin{\nearrow} g = f \setminus (f \sqcap g)$, and give a similar formula for $f \mathbin{\searrow} g$.
  - **b)** Let $f^C = \{\bar{\alpha} \mid \alpha \in f\} = f \boxplus U$, where $U = e_1 \sqcup e_2 \sqcup \dots$ is the "universal set." Clearly $f^{CC} = f$, $(f \cup g)^C = f^C \cup g^C$, $(f \cap g)^C = f^C \cap g^C$, $(f \setminus g)^C = f^C \setminus g^C$. Show that we also have the duality laws $f^{\uparrow C} = f^{C\downarrow}$, $f^{\downarrow C} = f^{C\uparrow}$; $(f \sqcup g)^C = f^C \sqcap g^C$, $(f \sqcap g)^C = f^C \sqcup g^C$; $(f \mathbin{\nearrow} g)^C = f^C \mathbin{\searrow} g^C$, $(f \mathbin{\searrow} g)^C = f^C \mathbin{\nearrow} g^C$; $f^\sharp = (\wp \mathbin{\nearrow} f^C)^\downarrow$.
  - **c)** True or false? (i) $x_1^\downarrow = e_1$; (ii) $x_1^\uparrow = e_1$; (iii) $x_1^\sharp = e_1$; (iv) $(x_1 \vee x_2)^\downarrow = e_1 \cup e_2$; (v) $(x_1 \wedge x_2)^\downarrow = e_1 \sqcup e_2$.
  - **d)** Which of the following formulas hold for all families $f$, $g$, and $h$? (i) $f^{\uparrow\uparrow} = f^\uparrow$; (ii) $f^{\uparrow\downarrow} = f^\downarrow$; (iii) $f^{\downarrow\uparrow} = f^\uparrow$; (iv) $f^{\downarrow\downarrow} = f^\downarrow$; (v) $f^{\sharp\downarrow} = f^\sharp$; (vi) $f^{\sharp\uparrow} = f^\sharp$; (vii) $f^{\downarrow\sharp} = f^\sharp$; (viii) $f^{\uparrow\sharp} = f^\sharp$; (ix) $f^{\sharp\sharp} = f^\sharp$; (x) $f \mathbin{\nearrow} (g \cup h) = (f \mathbin{\nearrow} g) \cap (f \mathbin{\nearrow} h)$; (xi) $f \mathbin{\searrow} (g \cup h) = (f \mathbin{\searrow} g) \cap (f \mathbin{\searrow} h)$; (xii) $f \mathbin{\searrow} (g \cup h) = (f \mathbin{\searrow} g) \mathbin{\searrow} h$; (xiii) $f \mathbin{\nearrow} g^\uparrow = f \mathbin{\nearrow} g$; (xiv) $f \mathbin{\searrow} g^\uparrow = f \mathbin{\searrow} g$; (xv) $(f \sqcup g)^\sharp = (f^\sharp \cup g^\sharp)^\downarrow$; (xvi) $(f \cup g)^\sharp = (f^\sharp \sqcup g^\sharp)^\downarrow$.
  - **e)** Suppose $g = \bigcup_{u \mathrel{\text{---}} v} (e_u \sqcup e_v)$ is the family of all edges in a graph, and let $f$ be the family of all the independent sets. Using the operations of extended family algebra, find simple formulas that express (i) $f$ in terms of $g$; (ii) $g$ in terms of $f$.

<!-- [Vol. 4A | Book Page 277 | PDF Page 294] -->
<a id="page-277"></a>

- **237.** $[25]$ Implement the five operations of exercise 236, in the style of exercise 205.
- **► 238.** $[22]$ Use ZDDs to compute the *maximal induced bipartite subgraphs* of the contiguous-USA graph $G$ in (18), namely the maximal subsets $U$ such that $G \mid U$ has no cycles of odd length. How many such sets $U$ exist? Give examples of the smallest and largest. Consider also the maximal induced *tripartite* (3-colorable) subgraphs.
- **► 239.** $[21]$ Explain how to compute the *maximal cliques* of a graph $G$ using family algebra, when $G$ is specified by its edges $g$ as in exercise 236(e). Find the maximal sets of vertices that can be covered by $k$ cliques, for $k = 1, 2, \dots$, when $G$ is the graph (18).
- **► 240.** $[22]$ A set of vertices $U$ is called a *dominating set* of a graph if every vertex is at most one step away from $U$.
  - **a)** Prove that every kernel of a graph is a minimal dominating set.
  - **b)** How many minimal dominating sets does the USA graph (18) have?
  - **c)** Find seven vertices of (18) that dominate 36 of the others.
- **► 241.** $[28]$ The *queen graph* $Q_8$ consists of the 64 squares of a chessboard, with $u \mathrel{\text{---}} v$ when squares $u$ and $v$ lie in the same row, column, or diagonal. How large are the ZDDs for its (a) kernels? (b) maximal cliques? (c) minimal dominating sets? (d) minimal dominating sets that are also cliques? (e) maximal induced bipartite subgraphs?
  
  Illustrate each of these five categories by exhibiting smallest and largest examples.
- **242.** $[24]$ Find all of the maximal ways to choose points on an $8 \times 8$ grid so that no three points lie on a straight line of any slope.
- **243.** $[M23]$ The *closure* $f^\cap$ of a family $f$ of sets is the family of all sets that can be obtained by intersecting one or more members of $f$.
  - **a)** Prove that $f^\cap = \bigl\{\alpha \;\big|\; \alpha = \bigcap \{\beta \mid \beta \in f \text{ and } \beta \supseteq \alpha\}\bigr\}$.
  - **b)** What's a good way to compute the ZDD for $f^\cap$, given the ZDD for $f$?
  - **c)** Find the generating function for $F^\cap$ when $F = \texttt{WORDS}(5757)$ as in exercise 222.
- **244.** $[25]$ What is the ZDD for the connectedness function of $P_3 \mathbin{\square} P_3$ (Fig. 22)? What is the BDD for the spanning tree function of the same graph? (See Corollary S.)
- **► 245.** $[M22]$ Show that the *prime clauses* of a monotone function $f$ are $\text{PI}(f)^\sharp$.
- **246.** $[M21]$ Prove Theorem S, assuming that (137) is true.
- **► 247.** $[M27]$ Determine the number of sweet Boolean functions of $n$ variables for $n \le 7$.
- **248.** $[M22]$ True or false: If $f$ and $g$ are sweet, so is $f(x_1, \dots, x_n) \wedge g(x_1, \dots, x_n)$.
- **249.** $[HM31]$ The connectedness function of a graph is "ultrasweet," in the sense that it is sweet under all permutations of its variables. Is there a nice way to characterize ultrasweet Boolean functions?
- **250.** $[28]$ There are 7581 monotone Boolean functions $f(x_1, x_2, x_3, x_4, x_5)$. What are the average values of $B(f)$ and $Z(\text{PI}(f))$ when one of them is chosen at random? What is the probability that $Z(\text{PI}(f)) > B(f)$? What is the maximum of $Z(\text{PI}(f)) / B(f)$?
- **251.** $[M46]$ Is $Z(\text{PI}(f)) = O(B(f))$ for all monotone Boolean functions $f$?
- **252.** $[M30]$ When a Boolean function isn't monotone, its prime implicants involve negative literals; for example, the prime implicants of $(x_1?\; x_2 : x_3)$ are $x_1 \wedge x_2$, $\bar{x}_1 \wedge x_3$, and $x_2 \wedge x_3$. In such cases we can conveniently represent them with ZDDs if we consider them to be words in the $2n$-letter alphabet $\{e_1, e_1', \dots, e_n, e_n'\}$. A "subcube" such as $01*0*$ is then $e_1' \sqcup e_2 \sqcup e_4'$ in family algebra (see 7.1.1–(29)); and $\text{PI}(x_1?\; x_2 : x_3) = (e_1 \sqcup e_2) \cup (e_1' \sqcup e_3) \cup (e_2 \sqcup e_3)$.

<!-- [Vol. 4A | Book Page 278 | PDF Page 295] -->
<a id="page-278"></a>

  Exercise 7.1.1–116 shows that symmetric functions of $n$ variables might have $\Omega(3^n / n)$ prime implicants. How large can $Z(\text{PI}(f))$ be when $f$ is symmetric?
- **► 253.** $[M26]$ Continuing exercise 252, prove that if $f = (\bar{x}_1 \wedge f_0) \vee (x_1 \wedge f_1)$ we have $\text{PI}(f) = A \cup (e_1' \sqcup B) \cup (e_1 \sqcup C)$, where $A = \text{PI}(f_0 \wedge f_1)$, $B = \text{PI}(f_0) \setminus A$, and $C = \text{PI}(f_1) \setminus A$. (Equation (137) is the special case when $f$ is monotone.)
- **► 254.** $[M23]$ Let the functions $f$ and $g$ of (52) be monotone, with $f \subseteq g$. Prove that
  $$
  \text{PI}(g) \setminus \text{PI}(f) = \bigl(\text{PI}(g_l) \setminus \text{PI}(f_l)\bigr) \cup \bigl(\text{PI}(g_h) \setminus \text{PI}(f_h \cup g_l)\bigr).
  $$
- **► 255.** $[25]$ A *multifamily* of sets, in which members of $f$ are allowed to occur more than once, can be represented as a sequence of ZDDs $(f_0, f_1, f_2, \dots)$ in which $f_k$ is the family of sets that occur $(\dots a_2 a_1 a_0)_2$ times in $f$ where $a_k = 1$. For example, if $\alpha$ appears exactly $9 = (1001)_2$ times in the multifamily, $\alpha$ would be in $f_3$ and $f_0$.
  - **a)** Explain how to insert and delete items from this representation of a multifamily.
  - **b)** Implement the multiset union $h = f \uplus g$ for multifamilies.
- **256.** $[M32]$ Any nonnegative integer $x$ can be represented as a family of subsets of the binary powers $U = \{2^{2^k} \mid k \ge 0\} = \{2^1, 2^2, 2^4, 2^8, \dots\}$, in the following way: If $x = 2^{e_1} + \dots + 2^{e_t}$, where $e_1 > \dots > e_t \ge 0$ and $t \ge 0$, the corresponding family has $t$ sets $E_j \subseteq U$, where $2^{e_j} = \prod \{u \mid u \in E_j\}$. Conversely, every finite family of finite subsets of $U$ corresponds in this way to a nonnegative integer $x$. For example, the number $41 = 2^5 + 2^3 + 1$ corresponds to the family $\bigl\{\{2^1, 2^4\}, \{2^1, 2^2\}, \emptyset\bigr\}$.
  - **a)** Find a simple connection between the binary representation of $x$ and the truth table of the Boolean function that corresponds to the family for $x$.
  - **b)** Let $Z(x)$ be the size of the ZDD for the family that represents $x$, when the elements of $U$ are tested in reverse order $\dots, 2^4, 2^2, 2^1$ (with highest exponents nearest to the root); for example, $Z(41) = 5$. Show that $Z(x) = O(\log x / \log\log x)$.
  - **c)** The integer $x$ is called "sparse" if $Z(x)$ is substantially smaller than the upper bound in (b). Prove that the sum of sparse integers is sparse, in the sense that $Z(x + y) = O(Z(x)Z(y))$.
  - **d)** Is the saturating difference of sparse integers, $x \mathbin{\dot{-}} y$, always sparse?
  - **e)** Is the product of sparse integers always sparse?
- **257.** $[40]$ (S. Minato.) Explore the use of ZDDs to represent polynomials with nonnegative integer coefficients. *Hint:* Any such polynomial in $x$, $y$, and $z$ can be regarded as a family of subsets of $\{2, 2^2, 2^4, \dots, x, x^2, x^4, \dots, y, y^2, y^4, \dots, z, z^2, z^4, \dots\}$; for example, $x^3 + 3xy + 2z$ corresponds naturally to the family $\bigl\{\{x, x^2\}, \{x, y\}, \{2, x, y\}, \{2, z\}\bigr\}$.
- **► 258.** $[25]$ Given a positive integer $n$, what is the minimum size of a BDD that has exactly $n$ solutions? Answer this question also for a ZDD of minimum size.
- **► 259.** $[25]$ A sequence of *parentheses* can be encoded as a binary string by letting $0$ represent '$($' and $1$ represent '$)$'. For example, $()(())$ is encoded as $011001$.
  
  Every forest of $n$ nodes corresponds to a sequence of $2n$ parentheses that are properly *nested*, in the sense that left and right parentheses match in the normal way. (See, for example, 2.3.3–(1) or 7.2.1.6–(1).) Let
  $$
  N_n(x_1, \dots, x_{2n}) = \bigl[x_1\dots x_{2n} \text{ represents properly nested parentheses}\bigr].
  $$
  For example, $N_3(0, 1, 1, 0, 0, 1) = 0$ and $N_3(0, 0, 1, 0, 1, 1) = 1$; in general, $N_n$ has $C_n \approx 4^n / (\sqrt{\pi}\, n^{3/2})$ solutions, where $C_n$ is a Catalan number. What are $B(N_n)$ and $Z(N_n)$?

<!-- [Vol. 4A | Book Page 279 | PDF Page 296] -->
<a id="page-279"></a>

- **► 260.** $[M27]$ We will see in Section 7.2.1.5 that every partition of $\{1, \dots, n\}$ into disjoint subsets corresponds to a "restricted growth string" $a_1\dots a_n$, which is a sequence of nonnegative integers with
  $$
  a_1 = 0 \quad \text{and} \quad a_{j+1} \le 1 + \max(a_1, \dots, a_j) \text{ for } 1 \le j < n.
  $$
  Elements $j$ and $k$ belong to the same subset of the partition if and only if $a_j = a_k$.
  - **a)** Let $x_{j,k} = [a_j = k]$ for $0 \le k < j \le n$, and let $R_n$ be the function of these $\binom{n+1}{2}$ variables that is true if and only if $a_1\dots a_n$ is a restricted growth string. (By studying this Boolean function we can study the family of all set partitions, and by placing further restrictions on $R_n$ we can study set partitions with special properties. There are $\varpi_{100} \approx 5 \times 10^{115}$ set partitions when $n = 100$.) Calculate $B(R_{100})$ and $Z(R_{100})$. Approximately how large are $B(R_n)$ and $Z(R_n)$ as $n \to \infty$?
  - **b)** Show that, with a proper ordering of the variables $x_{j,k}$, the BDD base for $\{R_1, \dots, R_n\}$ has the same number of nodes as the BDD for $R_n$ alone.
  - **c)** We can also use fewer variables, approximately $n \lg n$ instead of $\binom{n+1}{2}$, if we represent each $a_k$ as a binary integer with $\lceil \lg k \rceil$ bits. How large are the BDD and ZDD bases in *this* representation of set partitions?
- **261.** $[HM21]$ *"The deterministic finite-state automaton with fewest states that accepts any given regular language is unique."* What is the connection between this famous theorem of automata theory and the theory of binary decision diagrams?
- **262.** $[M26]$ The determination of optimum Boolean chains in Section 7.1.2 was greatly accelerated by restricting consideration to Boolean functions that are *normal*, in the sense that $f(0, \dots, 0) = 0$. (See Eq. 7.1.2–(10).) Similarly, we could restrict BDDs so that each of their nodes denotes a normal function.
  - **a)** Explain how to do this by introducing "complement links," which point to the complement of a subfunction instead of to the subfunction itself.
  - **b)** Show that every Boolean function has a unique normalized BDD.
  - **c)** Draw the normalized BDDs for the 16 functions in exercise 1.
  - **d)** Let $B^0(f)$ be the size of the normalized BDD for $f$. Find the average and worst case of $B^0(f)$, and compare $B^0(f)$ to $B(f)$. (See (80) and Theorem U.)
  - **e)** The BDD base for $3 \times 3$ multiplication in (58) has $B(F_1, \dots, F_6) = 52$ nodes. What is $B^0(F_1, \dots, F_6)$?
  - **f)** How do (54) and (55) change, when $\text{AND}$ is implemented with complement links?
- **263.** $[HM25]$ A *linear block code* is the set of binary column vectors $x = (x_1, \dots, x_n)^T$ such that $Hx = 0$, where $H$ is a given $m \times n$ "parity check matrix."
  - **a)** The linear block code with $n = 2^m - 1$, whose columns are the nonzero binary $m$-tuples from $(0, \dots, 0, 1)^T$ to $(1, \dots, 1, 1)^T$, is called the *Hamming code*. Prove that the Hamming code is 1-error correcting in the sense of exercise 7–23.
  - **b)** Let $f(x) = [Hx = 0]$, where $H$ is an $m \times n$ matrix with no all-zero columns. Show that the BDD profile of $f$ has a simple relation to the ranks of submatrices of $H$ mod 2, and compute $B(f)$ for the Hamming code.
  - **c)** In general we can let $f(x) = [x \text{ is a codeword}]$ define *any* block code. Suppose some codeword $x = x_1\dots x_n$ has been transmitted through a possibly noisy channel, and that we've received the bits $y = y_1\dots y_n$, where the channel delivers $y_k = x_k$ with probability $p_k$ for each $k$ independently. Explain how to determine the most likely codeword $x$, given $y$, $p_1, \dots, p_n$, and the BDD for $f$.

<!-- [Vol. 4A | Book Page 280 | PDF Page 297] -->
<a id="page-280"></a>

- **264.** $[M46]$ The text's "sweeping generalization" of Algorithms B and C, based on (22), embraces many important applications; but it does not appear to include quantities such as
  $$
  \max_{f(x)=1} \Biggl(\sum_{k=1}^n w_k x_k + \sum_{k=1}^{n-1} w_k' x_k x_{k+1}\Biggr) \qquad \text{or} \qquad \max_{f(x)=1} \sum_{j=0}^{n-1} \Biggl(w_j \sum_{k=1}^{n-j} x_k\dots x_{k+j}\Biggr),
  $$
  which also can be computed efficiently from the BDD or ZDD for $f$.
  
  Develop a generalization that is even more sweeping.
- **► 265.** $[21]$ Devise an algorithm that finds the $m$th smallest solution to $f(x) = 1$ in lexicographic order of $x_1\dots x_n$, given $m$ and the BDD for a Boolean function $f$ of $n$ variables. Your algorithm should take $O(n B(f) + n^2)$ steps.
- **► 266.** $[20]$ Every forest $F$ whose nodes are numbered $\{1, \dots, n\}$ in preorder defines two families of sets
  $$
  a(F) = \{\text{anc}(1), \dots, \text{anc}(n)\} \quad \text{and} \quad d(F) = \{\text{dec}(1), \dots, \text{dec}(n)\},
  $$
  where $\text{anc}(k)$ and $\text{dec}(k)$ are the inclusive ancestors and descendants of node $k$. For example, if $F$ is

  ![Forest F in exercise 266](../../assets/vol4a/fig_07_1_4_ex266.png)

  then $a(F) = \bigl\{\{1\}, \{1, 2\}, \{3\}, \{3, 4\}, \{3, 5\}\bigr\}$ and $d(F) = \bigl\{\{1, 2\}, \{2\}, \{3, 4, 5\}, \{4\}, \{5\}\bigr\}$. Conversely, $F$ can be reconstructed from either $a(F)$ or $d(F)$.
  
  Prove that the ZDD for the family $a(F)$ has exactly $n + 2$ nodes.
- **267.** $[HM32]$ Continuing exercise 266, find the minimum, maximum, and average size of the ZDD for the family $d(F)$, as $F$ ranges over all forests on $n$ nodes.

> *We dare not lengthen this book much more,*
> *lest it be out of due proportion,*
> *and repel men by its size.*
> — ÆLFRIC, *Catholic Homilies II* (c. 1000)

> *There are a thousand hacking at the branches of evil*
> *to one who is striking at the root.*
> — HENRY D. THOREAU, *Walden; or, Life in the Woods* (1854)
