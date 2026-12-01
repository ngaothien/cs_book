<!-- [Vol. 3 | Book Page 197 | PDF Page 208] -->

### \*5.3.2. Minimum-Comparison Merging

Let us now consider a related question: What is the best way to merge an ordered set of $m$ elements with an ordered set of $n$? Denoting the elements to be merged by

$$A_1 < A_2 < \dots < A_m \qquad \text{and} \qquad B_1 < B_2 < \dots < B_n, \tag{1}$$

we shall assume as in Section 5.3.1 that the $m + n$ elements are distinct. The $A$'s may appear among the $B$'s in $\binom{m+n}{m}$ ways, so the arguments we have used for the sorting problem tell us immediately that at least

$$\left\lceil \lg \binom{m + n}{m} \right\rceil \tag{2}$$

comparisons are required. If we set $m = \alpha n$ and let $n \to \infty$, while $\alpha$ is fixed, Stirling's approximation tells us that

$$\lg \binom{\alpha n + n}{\alpha n} = n \bigl( (1 + \alpha) \lg(1 + \alpha) - \alpha \lg \alpha \bigr) - \tfrac{1}{2} \lg n + O(1). \tag{3}$$

The normal merging procedure, Algorithm 5.2.4M, takes $m + n - 1$ comparisons in its worst case.

Let $M(m, n)$ denote the function analogous to $S(n)$, namely the minimum number of comparisons that will always suffice to merge $m$ things with $n$. By the observations we have just made,

$$\left\lceil \lg \binom{m + n}{m} \right\rceil \le M(m, n) \le m + n - 1 \qquad \text{for all } m, n \ge 1. \tag{4}$$

Formula $(3)$ shows how far apart this lower bound and upper bound can be. When $\alpha = 1$ (that is, $m = n$), the lower bound is $2n - \frac{1}{2} \lg n + O(1)$, so both bounds have the right order of magnitude but the difference between them can be arbitrarily large. When $\alpha = 0.5$ (that is, $m = \frac{1}{2} n$), the lower bound is

$$\tfrac{3}{2} n \bigl( \lg 3 - \tfrac{2}{3} \bigr) + O(\log n),$$

which is about $\lg 3 - \frac{2}{3} \approx 0.918$ times the upper bound. And as $\alpha$ decreases, the bounds get farther and farther apart, since the standard merging algorithm is primarily designed for files with $m \approx n$.

<!-- [Vol. 3 | Book Page 198 | PDF Page 209] -->

When $m = n$, the merging problem has a fairly simple solution; it turns out that the *lower* bound of $(4)$, not the upper bound, is at fault. The following theorem was discovered independently by R. L. Graham and R. M. Karp about 1968:

**Theorem M.** $M(m, m) = 2m - 1$, *for* $m \ge 1$.

*Proof.* Consider any algorithm that merges $A_1 < \dots < A_m$ with $B_1 < \dots < B_m$. When it compares $A_i:B_j$, take the branch $A_i < B_j$ if $i < j$, the branch $A_i > B_j$ if $i \ge j$. Merging must eventually terminate with the configuration

$$B_1 < A_1 < B_2 < A_2 < \dots < B_m < A_m, \tag{5}$$

since this is consistent with all the branches taken. And each of the $2m - 1$ comparisons

$$B_1:A_1, \quad A_1:B_2, \quad B_2:A_2, \quad \dots, \quad B_m:A_m$$

must have been made explicitly, or else there would be at least two configurations consistent with the known facts. For example, if $A_1$ has not been compared to $B_2$, the configuration

$$B_1 < B_2 < A_1 < A_2 < \dots < B_m < A_m$$

is indistinguishable from $(5)$. $\blacksquare$

A simple modification of this proof yields the companion formula

$$M(m, m + 1) = 2m, \qquad \text{for } m \ge 0. \tag{6}$$

**Constructing lower bounds.** Theorem M shows that the "information theoretic" lower bound $(2)$ can be arbitrarily far from the true value; thus the technique used to prove Theorem M gives us another way to discover lower bounds. Such a proof technique is often viewed as the creation of an *adversary*, a pernicious being who tries to make algorithms run slowly. When an algorithm for merging decides to compare $A_i:B_j$, the adversary determines the fate of the comparison so as to force the algorithm down the more difficult path. If we can invent a suitable adversary, as in the proof of Theorem M, we can ensure that every valid merging algorithm will have to make quite a few comparisons.

We shall make use of *constrained adversaries*, whose power is limited with regard to the outcomes of certain comparisons. A merging method that is under the influence of a constrained adversary does not know about the constraints, so it must make the necessary comparisons even though their outcomes have been predetermined. For example, in our proof of Theorem M we constrained all outcomes by condition $(5)$, yet the merging algorithm was unable to make use of that fact in order to avoid any of the comparisons.

The constraints we shall use in the following discussion apply to the left and right ends of the files. Left constraints are symbolized by

$$\begin{aligned}
.\quad &\text{(meaning no left constraint)}, \\
\backslash\quad &\text{(meaning that all outcomes must be consistent with } A_1 < B_1\text{)}, \\
/\quad &\text{(meaning that all outcomes must be consistent with } A_1 > B_1\text{)};
\end{aligned}$$

<!-- [Vol. 3 | Book Page 199 | PDF Page 210] -->

similarly, right constraints are symbolized by

$$\begin{aligned}
.\quad &\text{(meaning no right constraint)}, \\
\backslash\quad &\text{(meaning that all outcomes must be consistent with } A_m < B_n\text{)}, \\
/\quad &\text{(meaning that all outcomes must be consistent with } A_m > B_n\text{)}.
\end{aligned}$$

There are nine kinds of adversaries, denoted by $\lambda M \rho$, where $\lambda$ is a left constraint and $\rho$ is a right constraint. For example, a $\backslash M \backslash$ adversary must say that $A_1 < B_j$ and $A_i < B_n$; a $.M.$ adversary is unconstrained. For small values of $m$ and $n$, constrained adversaries of certain kinds are impossible; when $m = 1$ we obviously can't have a $\backslash M /$ adversary.

Let us now construct a rather complicated, but very formidable, adversary for merging. It does not always produce optimum results, but it gives lower bounds that cover a lot of interesting cases. Given $m$, $n$, and the left and right constraints $\lambda$ and $\rho$, suppose the adversary is asked which is the greater of $A_i$ or $B_j$. Six strategies can be used to reduce the problem to cases of smaller $m + n$:

*Strategy* $\text{A}(k, l)$, for $i \le k \le m$ and $1 \le l \le j$. Say that $A_i < B_j$, and require that subsequent operations merge $\{A_1, \dots, A_k\}$ with $\{B_1, \dots, B_{l-1}\}$ and $\{A_{k+1}, \dots, A_m\}$ with $\{B_l, \dots, B_n\}$. Thus future comparisons $A_p:B_q$ will result in $A_p < B_q$ if $p \le k$ and $q \ge l$; $A_p > B_q$ if $p > k$ and $q < l$; they will be handled by a $(k, l-1, \lambda, .)$ adversary if $p \le k$ and $q < l$; they will be handled by an $(m-k, n+1-l, ., \rho)$ adversary if $p > k$ and $q \ge l$.

*Strategy* $\text{B}(k, l)$, for $i \le k \le m$ and $1 \le l < j$. Say that $A_i < B_j$, and require that subsequent operations merge $\{A_1, \dots, A_k\}$ with $\{B_1, \dots, B_l\}$ and $\{A_{k+1}, \dots, A_m\}$ with $\{B_l, \dots, B_n\}$, stipulating that $A_k < B_l < A_{k+1}$. (Note that $B_l$ appears in both lists to be merged. The condition $A_k < B_l < A_{k+1}$ ensures that merging one group gives no information that could help to merge the other.) Thus future comparisons $A_p:B_q$ will result in $A_p < B_q$ if $p \le k$ and $q \ge l$; $A_p > B_q$ if $p > k$ and $q \le l$; they will be handled by a $(k, l, \lambda, \backslash)$ adversary if $p \le k$ and $q \le l$; by an $(m-k, n+1-l, /, \rho)$ adversary if $p > k$ and $q \ge l$.

*Strategy* $\text{C}(k, l)$, for $i < k \le m$ and $1 \le l \le j$. Say that $A_i < B_j$, and require that subsequent operations merge $\{A_1, \dots, A_k\}$ with $\{B_1, \dots, B_{l-1}\}$ and $\{A_k, \dots, A_m\}$ with $\{B_l, \dots, B_n\}$, stipulating that $B_{l-1} < A_k < B_l$. (Analogous to Strategy B, interchanging the roles of $A$ and $B$.)

*Strategy* $\text{A}'(k, l)$, for $1 \le k \le i$ and $j \le l \le n$. Say that $A_i > B_j$, and require the merging of $\{A_1, \dots, A_{k-1}\}$ with $\{B_1, \dots, B_l\}$ and $\{A_k, \dots, A_m\}$ with $\{B_{l+1}, \dots, B_n\}$. (Analogous to Strategy A.)

*Strategy* $\text{B}'(k, l)$, for $1 \le k \le i$ and $j < l \le n$. Say that $A_i > B_j$, and require the merging of $\{A_1, \dots, A_{k-1}\}$ with $\{B_1, \dots, B_l\}$ and $\{A_k, \dots, A_m\}$ with $\{B_l, \dots, B_n\}$, subject to $A_{k-1} < B_l < A_k$. (Analogous to Strategy B.)

*Strategy* $\text{C}'(k, l)$, for $1 \le k < i$ and $j \le l \le n$. Say that $A_i > B_j$, and require the merging of $\{A_1, \dots, A_k\}$ with $\{B_1, \dots, B_l\}$ and $\{A_k, \dots, A_m\}$ with $\{B_{l+1}, \dots, B_n\}$, subject to $B_l < A_k < B_{l+1}$. (Analogous to Strategy C.)

<!-- [Vol. 3 | Book Page 200 | PDF Page 211] -->

Because of the constraints, the strategies above cannot be used in certain cases summarized here:

$$\begin{array}{lc}
\qquad \text{Strategy} & \text{Must be omitted when} \\[4pt]
\text{A}(k, 1),\; \text{B}(k, 1),\; \text{C}(k, 1) & \lambda = / \\
\text{A}'(1, l),\; \text{B}'(1, l),\; \text{C}'(1, l) & \lambda = \backslash \\
\text{A}(m, l),\; \text{B}(m, l),\; \text{C}(m, l) & \rho = / \\
\text{A}'(k, n),\; \text{B}'(k, n),\; \text{C}'(k, n) & \rho = \backslash
\end{array}$$

Let $\lambda M \rho(m, n)$ denote the maximum lower bound for merging that is obtainable by an adversary of the class described above. Each strategy, when applicable, gives us an inequality relating these nine functions, when the first comparison is $A_i:B_j$, namely,

$$\begin{aligned}
\text{A}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M .(k, l - 1) + .M \rho(m - k, n + 1 - l); \\
\text{B}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M \backslash(k, l) + / M \rho(m - k, n + 1 - l); \\
\text{C}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M /(k, l - 1) + \backslash M \rho(m + 1 - k, n + 1 - l); \\
\text{A}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M .(k - 1, l) + .M \rho(m + 1 - k, n - l); \\
\text{B}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M \backslash(k - 1, l) + / M \rho(m + 1 - k, n + 1 - l); \\
\text{C}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M /(k, l) + \backslash M \rho(m + 1 - k, n - l).
\end{aligned}$$

For fixed $i$ and $j$, the adversary will adopt a strategy that maximizes the lower bound given by all possible right-hand sides, when $k$ and $l$ lie in the ranges permitted by $i$ and $j$. Then we define $\lambda M \rho(m, n)$ to be the minimum of these lower bounds taken over $1 \le i \le m$ and $1 \le j \le n$. When $m$ or $n$ is zero, $\lambda M \rho(m, n)$ is zero.

For example, consider the case $m = 2$ and $n = 3$, and suppose that our adversary is unconstrained. If the first comparison is $A_1:B_1$, the adversary may adopt strategy $\text{A}'(1, 1)$, requiring $.M.(0, 1) + .M.(2, 2) = 3$ further comparisons. If the first comparison is $A_1:B_3$, the adversary may adopt strategy $\text{B}(1, 2)$, requiring $.M\backslash(1, 2) + /M.(1, 2) = 4$ further comparisons. No matter what comparison $A_i:B_j$ is made first, the adversary can guarantee that at least three further comparisons must be made. Hence $.M.(2, 3) = 4$.

It isn't easy to do these calculations by hand, but a computer can grind out tables of $\lambda M \rho$ functions rather quickly. There are obvious symmetries, such as

$$/M.(m, n) = .M\backslash(m, n) = \backslash M.(n, m) = .M/(n, m), \tag{7}$$

by means of which we can reduce the nine functions to just four,

$$.M.(m, n), \qquad /M.(m, n), \qquad /M\backslash(m, n), \qquad \text{and} \qquad /M/(m, n).$$

Table 1 shows the resulting values for all $m, n \le 10$; our merging adversary has been defined in such a way that

$$.M.(m, n) \le M(m, n) \qquad \text{for all} \qquad m, n \ge 0. \tag{8}$$

<!-- [Vol. 3 | Book Page 201 | PDF Page 212] -->

**Table 1**
LOWER BOUNDS FOR MERGING, FROM THE "ADVERSARY"

$$\begin{array}{r|rrrrrrrrrr|c|rrrrrrrrrr|l}
\multicolumn{11}{c}{.M.(m, n)} & & \multicolumn{10}{c}{/M.(m, n)} & \\
& 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & \\
\hline
1 & 1 & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & & 1 & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & 1 \\
2 & 2 & 3 & 4 & 5 & 5 & 6 & 6 & 6 & 7 & 7 & & 1 & 3 & 4 & 4 & 5 & 5 & 6 & 6 & 7 & 7 & 2 \\
3 & 2 & 4 & 5 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & & 1 & 3 & 5 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & 3 \\
4 & 3 & 5 & 6 & 7 & 8 & 9 & 10 & 10 & 11 & 11 & & 1 & 4 & 5 & 7 & 8 & 9 & 9 & 10 & 10 & 11 & 4 \\
5 & 3 & 5 & 7 & 8 & 9 & 10 & 11 & 12 & 12 & 13 & & 1 & 4 & 6 & 8 & 9 & 10 & 11 & 12 & 12 & 13 & 5 \\
6 & 3 & 6 & 7 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & & 1 & 4 & 6 & 8 & 10 & 11 & 12 & 13 & 14 & 14 & 6 \\
7 & 3 & 6 & 8 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & & 1 & 4 & 7 & 9 & 10 & 12 & 13 & 14 & 15 & 16 & 7 \\
8 & 4 & 6 & 8 & 10 & 12 & 13 & 14 & 15 & 16 & 17 & & 1 & 5 & 7 & 9 & 11 & 13 & 14 & 15 & 16 & 17 & 8 \\
9 & 4 & 7 & 9 & 11 & 12 & 14 & 15 & 16 & 17 & 18 & & 1 & 5 & 8 & 10 & 11 & 13 & 15 & 16 & 17 & 18 & 9 \\
10 & 4 & 7 & 9 & 11 & 13 & 15 & 16 & 17 & 18 & 19 & & 1 & 5 & 8 & 10 & 12 & 14 & 15 & 17 & 18 & 19 & 10 \\
\multicolumn{1}{c}{m} & \multicolumn{10}{c}{/M\backslash(m, n)} & & \multicolumn{10}{c}{/M/(m, n)} & \multicolumn{1}{c}{m} \\
1 & -\infty & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
2 & -\infty & 2 & 4 & 4 & 5 & 5 & 6 & 6 & 7 & 7 & & 1 & 3 & 3 & 4 & 4 & 4 & 4 & 5 & 5 & 5 & 2 \\
3 & -\infty & 2 & 4 & 6 & 6 & 7 & 8 & 8 & 8 & 9 & & 1 & 3 & 5 & 5 & 6 & 6 & 7 & 7 & 8 & 8 & 3 \\
4 & -\infty & 2 & 5 & 6 & 8 & 8 & 9 & 10 & 10 & 11 & & 1 & 4 & 5 & 7 & 7 & 8 & 9 & 9 & 9 & 10 & 4 \\
5 & -\infty & 2 & 5 & 7 & 8 & 10 & 10 & 11 & 12 & 13 & & 1 & 4 & 6 & 7 & 9 & 9 & 10 & 11 & 11 & 12 & 5 \\
6 & -\infty & 2 & 5 & 7 & 9 & 10 & 12 & 13 & 14 & 14 & & 1 & 4 & 6 & 8 & 9 & 11 & 11 & 12 & 13 & 14 & 6 \\
7 & -\infty & 2 & 5 & 8 & 10 & 11 & 12 & 14 & 15 & 16 & & 1 & 4 & 7 & 9 & 10 & 11 & 13 & 14 & 15 & 15 & 7 \\
8 & -\infty & 2 & 6 & 8 & 10 & 12 & 13 & 15 & 16 & 17 & & 1 & 5 & 7 & 9 & 11 & 12 & 14 & 15 & 16 & 17 & 8 \\
9 & -\infty & 2 & 6 & 9 & 10 & 12 & 14 & 16 & 17 & 18 & & 1 & 5 & 8 & 9 & 11 & 13 & 15 & 16 & 17 & 18 & 9 \\
10 & -\infty & 2 & 6 & 9 & 11 & 13 & 15 & 16 & 18 & 19 & & 1 & 5 & 8 & 10 & 12 & 14 & 15 & 17 & 18 & 19 & 10 \\
\hline
& 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 &
\end{array}$$

This relation includes Theorem M as a special case, because our adversary will use the simple strategy of that theorem when $|m - n| \le 1$.

Let us now consider some simple relations satisfied by the $M$ function:

$$\begin{aligned}
M(m, n) &= M(n, m); \tag{9} \\
M(m, n) &\le M(m, n + 1); \tag{10} \\
M(k + m, n) &\le M(k, n) + M(m, n); \tag{11} \\
M(m, n) &\le \max\bigl(M(m, n - 1) + 1,\, M(m - 1, n) + 1\bigr), \quad \text{for } m \ge 1,\, n \ge 1; \tag{12} \\
M(m, n) &\le \max\bigl(M(m, n - 2) + 1,\, M(m - 1, n) + 2\bigr), \quad \text{for } m \ge 1,\, n \ge 2. \tag{13}
\end{aligned}$$

Relation $(12)$ comes from the usual merging procedure, if we first compare $A_1:B_1$. Relation $(13)$ is derived similarly, by first comparing $A_1:B_2$; if $A_1 > B_2$, we need $M(m, n - 2)$ more comparisons, but if $A_1 < B_2$, we can insert $A_1$ into its proper place and merge $\{A_2, \dots, A_m\}$ with $\{B_1, \dots, B_n\}$. Generalizing, we can see that if $m \ge 1$ and $n \ge k$ we have

$$M(m, n) \le \max\bigl(M(m, n - k) + 1,\, M(m - 1, n) + 1 + \lceil \lg k \rceil\bigr), \tag{14}$$

by first comparing $A_1:B_k$ and using binary search if $A_1 < B_k$.

It turns out that $M(m, n) = .M.(m, n)$ for all $m, n \le 10$, so Table 1 actually gives the optimum values for merging. This can be proved by using $(9)$–$(14)$ together with special constructions for $(m, n) = (2, 8)$, $(3, 6)$, and $(5, 9)$ given in exercises 8, 9, and 10.

<!-- [Vol. 3 | Book Page 202 | PDF Page 213] -->

On the other hand, our adversary doesn't always give the best possible lower bounds; the simplest example is $m = 3$, $n = 11$, when $.M.(3, 11) = 9$ but $M(3, 11) = 10$. To see where the adversary has "failed" in this case, we must study the reasons for its decisions. Further scrutiny reveals that if $(i, j) \ne (2, 6)$, the adversary can find a strategy that demands $10$ comparisons; but when $(i, j) = (2, 6)$, no strategy beats Strategy $\text{A}(2, 4)$, leading to the lower bound $1 + .M.(2, 3) + .M.(1, 8) = 9$. It is necessary but not sufficient to finish by merging $\{A_1, A_2\}$ with $\{B_1, B_2, B_3\}$ and $\{A_3\}$ with $\{B_4, \dots, B_{11}\}$, so the lower bound fails to be sharp in this case.

Similarly it can be shown that $.M.(2, 38) = 10$ while $M(2, 38) = 11$, so our adversary isn't even good enough to solve the case $m = 2$. But there is an infinite class of values for which it excels:

**Theorem K.**

$$\begin{aligned}
M(m, m + 2) &= 2m + 1 \qquad \text{for } m \ge 2; \\
M(m, m + 3) &= 2m + 2 \qquad \text{for } m \ge 4; \\
M(m, m + 4) &= 2m + 3 \qquad \text{for } m \ge 6.
\end{aligned}$$

*Proof.* We can in fact prove the result with $M$ replaced by $.M.$; for small $m$ the results have been obtained by computer, so we may assume that $m$ is sufficiently large. We may also assume that the first comparison is $A_i:B_j$ where $i \le \lceil m/2 \rceil$. If $j \le i$ we use strategy $\text{A}'(i, i)$, obtaining

$$.M.(m, m + d) \ge 1 + .M.(i - 1, i) + .M.(m + 1 - i, m + d - i) = 2m + d - 1$$

by induction on $d$, for $d \le 4$. If $j > i$ we use strategy $\text{A}(i, i + 1)$, obtaining

$$.M.(m, m + d) \ge 1 + .M.(i, i) + .M.(m - i, m + d - i) = 2m + d - 1$$

by induction on $m$. $\blacksquare$

The first two parts of Theorem K were obtained by F. Hwang and S. Lin in 1969. Paul Stockmeyer and Frances Yao showed several years later that the pattern evident in these three formulas holds in general, namely that the lower bounds derived by the adversarial strategies above suffice to establish the values $M(m, m + d) = 2m + d - 1$ for $m \ge 2d - 2$. [*SICOMP* **9** (1980), 85–90.]

**Upper bounds.** Now let us consider *upper* bounds for $M(m, n)$; good upper bounds correspond to efficient merging algorithms.

When $m = 1$ the merging problem is equivalent to an insertion problem, and there are $n + 1$ places in which $A_1$ might fall among $B_1, \dots, B_n$. For this case it is easy to see that *any* extended binary tree with $n + 1$ external nodes is the tree for some merging method! (See exercise 2.) Hence we may choose an optimum binary tree, realizing the information-theoretic lower bound

$$1 + \lfloor \lg n \rfloor = M(1, n) = \lceil \lg(n + 1) \rceil. \tag{15}$$

Binary search (Section 6.2.1) is, of course, a simple way to attain this value.

The case $m = 2$ is extremely interesting, but considerably harder. It has been solved completely by R. L. Graham, F. K. Hwang, and S. Lin (see exercises

<!-- [Vol. 3 | Book Page 203 | PDF Page 214] -->

11, 12, and 13), who proved the general formula

$$M(2, n) = \bigl\lceil \lg \tfrac{7}{12}(n + 1) \bigr\rceil + \bigl\lceil \lg \tfrac{14}{17}(n + 1) \bigr\rceil. \tag{16}$$

We have seen that the usual merging procedure is optimum when $m = n$, while the rather different binary search procedure is optimum when $m = 1$. What we need is an in-between method that combines the normal merging algorithm with binary search in such a way that the best features of both are retained. Formula $(14)$ suggests the following algorithm, due to F. K. Hwang and S. Lin [*SICOMP* **1** (1972), 31–39]:

**Algorithm H** (*Binary merging*).

- **H1.** If $m$ or $n$ is zero, stop. Otherwise, if $m > n$, set $t \leftarrow \lfloor \lg(m/n) \rfloor$ and go to step H4. Otherwise set $t \leftarrow \lfloor \lg(n/m) \rfloor$.
- **H2.** Compare $A_m:B_{n+1-2^t}$. If $A_m$ is smaller, set $n \leftarrow n - 2^t$ and return to step H1.
- **H3.** Using binary search (which requires exactly $t$ more comparisons), insert $A_m$ into its proper place among $\{B_{n+1-2^t}, \dots, B_n\}$. If $k$ is maximal such that $B_k < A_m$, set $m \leftarrow m - 1$ and $n \leftarrow k$. Return to H1.
- **H4.** (Steps H4 and H5 are like H2 and H3, interchanging the roles of $m$ and $n$, $A$ and $B$.) If $B_n < A_{m+1-2^t}$, set $m \leftarrow m - 2^t$ and return to step H1.
- **H5.** Insert $B_n$ into its proper place among the $A$'s. If $k$ is maximal such that $A_k < B_n$, set $m \leftarrow k$ and $n \leftarrow n - 1$. Return to H1. $\blacksquare$

As an example of this algorithm, Table 2 shows the process of merging the three keys $\{087, 503, 512\}$ with thirteen keys $\{061, 154, \dots, 908\}$; eight comparisons are required in this example. The elements compared at each step are shown in boldface type.

**Table 2**
EXAMPLE OF BINARY MERGING

$$\begin{array}{ccc|ccccccccccccc}
\multicolumn{3}{c|}{A} & \multicolumn{10}{c|}{B} & \multicolumn{3}{c}{\text{Output}} \\
\hline
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & 612 & 653 & 677 & \mathbf{703} & 765 & 897 & \multicolumn{1}{c|}{908} \\
\cline{13-16}
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & 612 & \mathbf{653} & \multicolumn{1}{c|}{677} & 703 & 765 & 897 & 908 \\
\cline{11-12}
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & \mathbf{509} & \multicolumn{1}{c|}{612} & 653 & 677 & 703 & 765 & 897 & 908 \\
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & \multicolumn{1}{c|}{\mathbf{612}} & 653 & 677 & 703 & 765 & 897 & 908 \\
\cline{10-10}
087 & \mathbf{503} & & 061 & 154 & 170 & 275 & \mathbf{426} & \multicolumn{1}{c|}{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897\;\;908 \\
087 & \mathbf{503} & & 061 & 154 & 170 & 275 & 426 & \multicolumn{1}{c|}{\mathbf{509}} & 512 & 612 & 653 & 677 & 703 & 765 & 897\;\;908 \\
\cline{9-9}
\mathbf{087} & & & 061 & \mathbf{154} & 170 & 275 & \multicolumn{1}{c|}{426} & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765\;\;897\;\;908 \\
\cline{6-8}
\mathbf{087} & & & \multicolumn{1}{c|}{\mathbf{061}} & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765\;\;897\;\;908 \\
\cline{5-5}
& & & \multicolumn{1}{c|}{061} & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703\;\;765\;\;897\;\;908 \\
\hline
\end{array}$$

Let $H(m, n)$ be the maximum number of comparisons required by Hwang and Lin's algorithm. To calculate $H(m, n)$, we may assume that $k = n$ in step H3 and $k = m$ in step H5, since we shall prove that $H(m - 1, n) \le H(m - 1, n + 1)$

<!-- [Vol. 3 | Book Page 204 | PDF Page 215] -->

for all $n \ge m - 1$ by induction on $m$. Thus when $m \le n$ we have

$$H(m, n) = \max\bigl(M(m, n - 2^t) + 1,\, H(m - 1, n) + t + 1\bigr), \tag{17}$$

for $2^t m \le n < 2^{t+1} m$. Replace $n$ by $2n + \epsilon$, with $\epsilon = 0$ or $1$, to get

$$H(m, 2n + \epsilon) = \max\bigl(H(m, 2n + \epsilon - 2^{t+1}) + 1,\, H(m - 1, 2n + \epsilon) + t + 2\bigr),$$

for $2^t m \le n < 2^{t+1} m$; and it follows by induction on $n$ that

$$H(m, 2n + \epsilon) = H(m, n) + m, \qquad \text{for } m \le n \text{ and } \epsilon = 0 \text{ or } 1. \tag{18}$$

It is also easy to see that $H(m, n) = m + n - 1$ when $m \le n < 2m$; hence a repeated application of $(18)$ yields the general formula

$$H(m, n) = m + \lfloor n / 2^t \rfloor - 1 + tm, \qquad \text{for} \quad m \le n, \quad t = \lfloor \lg(n/m) \rfloor. \tag{19}$$

This implies that $H(m, n) \le H(m, n + 1)$ for all $n \ge m$, verifying our inductive hypothesis about step H3.

Setting $m = \alpha n$ and $\theta = \lg(n/m) - t$ gives

$$H(\alpha n, n) = \alpha n \bigl(1 + 2^\theta - \theta - \lg \alpha\bigr) + O(1), \tag{20}$$

as $n \to \infty$. We know by Eq. 5.3.1–$(36)$ that $1.9139 < 1 + 2^\theta - \theta \le 2$; hence $(20)$ may be compared with the information-theoretic lower bound $(3)$. Hwang and Lin have proved (see exercise 17) that

$$H(m, n) < \left\lceil \lg \binom{m + n}{m} \right\rceil + \min(m, n). \tag{21}$$

The Hwang–Lin binary merging algorithm does not always give optimum results, but it has the great virtue that it can be programmed rather easily. It reduces to "uncentered binary search" when $m = 1$, and it reduces to the usual merging procedure when $m \approx n$, so it represents an excellent compromise between those two methods. Furthermore, it *is* optimum in many cases (see exercise 16). Improved algorithms have been found by F. K. Hwang and D. N. Deutsch, *JACM* **20** (1973), 148–159; G. K. Manacher, *JACM* **26** (1979), 434–440; and most notably by C. Christen, *FOCS* **19** (1978), 259–266. Christen's merging procedure, called *forward-testing-backward-insertion*, saves about $m/3$ comparisons over Algorithm H when $n/m \to \infty$. Moreover, Christen's procedure achieves the lower bound $.M.(m, n) = \lfloor (11m + n - 3)/4 \rfloor$ when $5m - 3 \le n \le 7m + 2[m\text{ even}]$; hence it is optimum in such cases (and, remarkably, so is our adversarial lower bound).

Formula $(18)$ suggests that the $M$ function itself might satisfy

$$M(m, n) \le M(m, \lfloor n/2 \rfloor) + m. \tag{22}$$

This is actually true (see exercise 19). Tables of $M(m, n)$ suggest several other plausible relations, such as

$$\begin{aligned}
M(m + 1, n) \ge 1 + M(m, n) &\ge M(m, n + 1), \qquad \text{for } m \le n; \tag{23} \\
M(m + 1, n + 1) &\ge 2 + M(m, n); \tag{24}
\end{aligned}$$

but no proof of these inequalities is known.

<!-- [Vol. 3 | Book Page 205 | PDF Page 216] -->

### EXERCISES

**1.** $[15]$ Find an interesting relation between $M(m, n)$ and the function $S$ defined in Section 5.3.1. [*Hint:* Consider $S(m + n)$.]

**► 2.** $[22]$ When $m = 1$, every merging algorithm without redundant comparisons defines an extended binary tree with $\binom{m+n}{m} = n + 1$ external nodes. Prove that, conversely, every extended binary tree with $n + 1$ external nodes corresponds to some merging algorithm with $m = 1$.

**3.** $[M24]$ Prove that $.M.(1, n) = M(1, n)$ for all $n$.

**4.** $[M42]$ Is $.M.(m, n) \ge \bigl\lceil \lg \binom{m+n}{m} \bigr\rceil$ for all $m$ and $n$?

**5.** $[M30]$ Prove that $.M.(m, n) \le .M\backslash(m, n + 1)$.

**6.** $[M26]$ The stated proof of Theorem K requires that a lot of cases be verified by computer. How can the number of such cases be drastically reduced?

**7.** $[21]$ Prove $(11)$.

**► 8.** $[24]$ Prove that $M(2, 8) \le 6$, by finding an algorithm that merges two elements with eight others using at most six comparisons.

**9.** $[27]$ Prove that three elements can be merged with six in at most seven steps.

**10.** $[33]$ Prove that five elements can be merged with nine in at most twelve steps. [*Hint:* Experience with the adversary suggests first comparing $A_1:B_2$, then trying $A_5:B_8$ if $A_1 < B_2$.]

**11.** $[M40]$ (F. Hwang, S. Lin.) Let $g_{2k} = \bigl\lfloor 2^k \frac{17}{14} \bigr\rfloor$, $g_{2k+1} = \bigl\lfloor 2^k \frac{12}{7} \bigr\rfloor$, for $k \ge 0$, so that $(g_0, g_1, g_2, \dots) = (1, 1, 2, 3, 4, 6, 9, 13, 19, 27, 38, 54, 77, \dots)$. Prove that it takes more than $t$ comparisons to merge two elements with $g_t$ elements, in the worst case; but two elements can be merged with $g_t - 1$ in at most $t$ steps. [*Hint:* Show that if $n = g_t$ or $n = g_t - 1$ and if we want to merge $\{A_1, A_2\}$ with $\{B_1, B_2, \dots, B_n\}$ in $t$ comparisons, we can't do better than to compare $A_2:B_{g_{t-1}}$ on the first step.]

**12.** $[M21]$ Let $R_n(i, j)$ be the least number of comparisons required to sort the distinct objects $\{\alpha, \beta, X_1, \dots, X_n\}$, given the relations

$$\alpha < \beta, \qquad X_1 < X_2 < \dots < X_n, \qquad \alpha < X_{i+1}, \qquad \beta > X_{n-j}.$$

(The condition $\alpha < X_{i+1}$ or $\beta > X_{n-j}$ becomes vacuous when $i \ge n$ or $j \ge n$. Therefore $R_n(n, n) = M(2, n)$.)

Clearly, $R_n(0, 0) = 0$. Prove that

$$\begin{aligned}
R_n(i, j) = 1 + \min\Bigl(
&\min_{1 \le k \le i} \max\bigl(R_n(k - 1, j),\, R_{n-k}(i - k, j)\bigr), \\
&\min_{1 \le k \le j} \max\bigl(R_n(i, k - 1),\, R_{n-k}(i, j - k)\bigr)
\Bigr)
\end{aligned}$$

for $0 \le i \le n$, $0 \le j \le n$, $i + j > 0$.

**13.** $[M42]$ (R. L. Graham.) Show that the solution to the recurrence in exercise 12 may be expressed as follows. Define the function $G(x)$, for $0 < x < \infty$, by the rules

$$G(x) = \begin{cases}
1, & \text{if } 0 < x \le \frac{5}{7}; \\
\frac{1}{2} + \frac{1}{8} G(8x - 5), & \text{if } \frac{5}{7} < x \le \frac{3}{4}; \\
\frac{1}{2} G(2x - 1), & \text{if } \frac{3}{4} < x \le 1; \\
0, & \text{if } 1 < x < \infty.
\end{cases}$$

<!-- [Vol. 3 | Book Page 206 | PDF Page 217] -->

(See Fig. 38.) Since $R_n(i, j) = R_n(j, i)$ and since $R_n(0, j) = M(1, j)$, we may assume that $1 \le i \le j \le n$. Let $p = \lfloor \lg i \rfloor$, $q = \lfloor \lg j \rfloor$, $r = \lfloor \lg n \rfloor$, and let $t = n - 2^r + 1$. Then

$$R_n(i, j) = p + q + S_n(i, j) + T_n(i, j),$$

where $S_n$ and $T_n$ are functions that are either $0$ or $1$:

$$\begin{aligned}
S_n(i, j) &= 1 \qquad \text{if and only if} \qquad q < r \text{ or } (i - 2^p \ge u \text{ and } j - 2^r \ge u), \\
T_n(i, j) &= 1 \qquad \text{if and only if} \qquad p < r \text{ or } \bigl(t > \tfrac{6}{7} 2^{r-2} \text{ and } i - 2^r \ge v\bigr),
\end{aligned}$$

where $u = 2^p G(t / 2^p)$ and $v = 2^{r-2} G(t / 2^{r-2})$.

(This may be the most formidable recurrence relation that will ever be solved!)

![Fig. 38. Graham's function (see exercise 13).](../../assets/vol3/fig_05_38_grahams_function.png)

**Fig. 38.** Graham's function (see exercise 13).

**14.** $[41]$ (F. K. Hwang.) Let $h_{3k} = \bigl\lfloor \frac{43}{28} 2^k \bigr\rfloor - 1$, $h_{3k+1} = h_{3k} + 3 \cdot 2^{k-3}$, $h_{3k+2} = \bigl\lfloor \frac{17}{7} 2^k - \frac{6}{7} \bigr\rfloor$ for $k \ge 3$, and let the initial values be defined so that

$$(h_0, h_1, h_2, \dots) = (1, 1, 2, 2, 3, 4, 5, 7, 9, 11, 14, 18, 23, 29, 38, 48, 60, 76, \dots).$$

Prove that $M(3, h_t) > t$ and $M(3, h_t - 1) \le t$ for all $t$, thereby establishing the exact values of $M(3, n)$ for all $n$.

**15.** $[12]$ Step H1 of the binary merge algorithm may require the calculation of the expression $\lfloor \lg(n/m) \rfloor$, for $n \ge m$. Explain how to compute this easily without division or calculation of a logarithm.

**16.** $[18]$ For which $m$ and $n$ is Hwang and Lin's binary merging algorithm optimum, for $1 \le m \le n \le 10$?

**17.** $[M25]$ Prove $(21)$. [*Hint:* The inequality isn't very tight.]

**18.** $[M40]$ Study the *average* number of comparisons used by binary merge.

**► 19.** $[23]$ Prove that the $M$ function satisfies $(22)$.

**20.** $[20]$ Show that if $M(m, n + 1) \le M(m + 1, n)$ for all $m \le n$, then $M(m, n + 1) \le 1 + M(m, n)$ for all $m \le n$.

**21.** $[M47]$ Prove or disprove $(23)$ and $(24)$.

<!-- [Vol. 3 | Book Page 207 | PDF Page 218] -->

**22.** $[M43]$ Study the minimum *average* number of comparisons needed to merge $m$ things with $n$.

**23.** $[M31]$ (E. Reingold.) Let $\{A_1, \dots, A_n\}$ and $\{B_1, \dots, B_n\}$ be sets containing $n$ elements each. Consider an algorithm that attempts to test *equality* of these two sets solely by making comparisons for equality between elements. Thus, the algorithm asks questions of the form "Is $A_i = B_j$?" for certain $i$ and $j$, and it branches depending on the answer.

By defining a suitable adversary, prove that any such algorithm must make at least $\frac{1}{2} n(n + 1)$ comparisons in its worst case.

**24.** $[22]$ (E. L. Lawler.) What is the maximum number of comparisons needed by the following algorithm for merging $m$ elements with $n \ge m$ elements? "Set $t \leftarrow \lfloor \lg(n/m) \rfloor$ and use Algorithm 5.2.4M to merge $A_1, A_2, \dots, A_m$ with $B_{2^t}, B_{2 \cdot 2^t}, \dots, B_{q \cdot 2^t}$, where $q = \lfloor n / 2^t \rfloor$. Then insert each $A_j$ into its proper place among the $B_k$."

**► 25.** $[25]$ Suppose $(x_{ij})$ is an $m \times n$ matrix with nondecreasing rows and columns: $x_{ij} \le x_{(i+1)j}$ for $1 \le i < m$ and $x_{ij} \le x_{i(j+1)}$ for $1 \le j < n$. Show that $M(m, n)$ is the minimum number of comparisons needed to determine whether a given number $x$ is present in the matrix, if all comparisons are between $x$ and some matrix element.
