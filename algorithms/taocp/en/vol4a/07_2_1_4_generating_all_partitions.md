<!-- [Vol. 4A | Book Page 390 | PDF Page 407] -->
<a id="page-390"></a>

#### 7.2.1.4. Generating all partitions

Richard Stanley's magnificent book *Enumerative Combinatorics* (1986) begins by discussing The Twelvefold Way, a $2 \times 2 \times 3$ array of basic combinatorial problems that arise frequently in practice (see Table 1), based on a series of lectures by Gian-Carlo Rota. All twelve of these basic problems can be described in terms of the ways that a given number of balls can be placed into a given number of urns. For example, there are nine ways to put 2 balls into 3 urns if the balls and urns are labeled:

![Nine ways to put 2 labeled balls into 3 labeled urns](../../assets/vol4a/fig_07_2_1_4_balls_urns_9.png)

(The order of balls *within* an urn is ignored.) But if the balls are unlabeled, some of these arrangements are indistinguishable, so only six different ways are possible:

![Six ways to put 2 unlabeled balls into 3 labeled urns](../../assets/vol4a/fig_07_2_1_4_eq01_balls_urns_6.png)

$$\tag{1}$$

If the urns are unlabeled, arrangements like ![Urns 1 2](../../assets/vol4a/fig_07_2_1_4_urns_inline_1.png) and ![Urns 2 empty 1](../../assets/vol4a/fig_07_2_1_4_urns_inline_2.png) are essentially the same, hence only two of the original nine arrangements are distinguishable. And if we have three labeled balls, the only distinct ways to place them into three unlabeled urns are

![Five ways to put 3 labeled balls into 3 unlabeled urns](../../assets/vol4a/fig_07_2_1_4_eq02_balls_urns_5.png)

$$\tag{2}$$

Finally, if neither balls nor urns are labeled, these five possibilities reduce to only three:

![Three ways to put 3 unlabeled balls into 3 unlabeled urns](../../assets/vol4a/fig_07_2_1_4_eq03_balls_urns_3.png)

$$\tag{3}$$

The Twelvefold Way considers all arrangements that are possible when balls and urns are labeled or unlabeled, and when the urns may optionally be required to contain at least one ball or at most one ball.

**Table 1**
THE TWELVEFOLD WAY

| *balls per urn* | unrestricted | $\le 1$ | $\ge 1$ |
| :---: | :---: | :---: | :---: |
| $n$ labeled balls,<br>$m$ labeled urns | $n$-tuples<br>of $m$ things | $n$-permutations<br>of $m$ things | partitions of $\{1, \dots, n\}$<br>into $m$ ordered parts |
| $n$ unlabeled balls,<br>$m$ labeled urns | $n$-multicombinations<br>of $m$ things | $n$-combinations<br>of $m$ things | compositions of $n$<br>into $m$ parts |
| $n$ labeled balls,<br>$m$ unlabeled urns | partitions of $\{1, \dots, n\}$<br>into $\le m$ parts | $n$ pigeons<br>into $m$ holes | partitions of $\{1, \dots, n\}$<br>into $m$ parts |
| $n$ unlabeled balls,<br>$m$ unlabeled urns | partitions of $n$<br>into $\le m$ parts | $n$ pigeons<br>into $m$ holes | partitions of $n$<br>into $m$ parts |

<!-- [Vol. 4A | Book Page 391 | PDF Page 408] -->
<a id="page-391"></a>

We've learned about $n$-tuples, permutations, combinations, and compositions in previous sections of this chapter; and two of the twelve entries in Table 1 are trivial (namely the ones related to "pigeons"). So we can complete our study of classical combinatorial mathematics by learning about the remaining five entries in the table, which all involve *partitions*.

> *Let us begin by acknowledging that the word "partition"*
> *has numerous meanings in mathematics.*
> *Any time a division of some object into subobjects is undertaken,*
> *the word partition is likely to pop up.*
> — GEORGE ANDREWS, *The Theory of Partitions* (1976)

Two quite different concepts share the same name: The *partitions of a set* are the ways to subdivide it into nonempty, disjoint subsets; thus (2) illustrates the five partitions of $\{1, 2, 3\}$, namely

$$\{1, 2, 3\}, \qquad \{1, 2\}\{3\}, \qquad \{1, 3\}\{2\}, \qquad \{1\}\{2, 3\}, \qquad \{1\}\{2\}\{3\}. \tag{4}$$

And the *partitions of an integer* are the ways to write it as a sum of positive integers, disregarding order; thus (3) illustrates the three partitions of $3$, namely

$$3, \qquad\qquad 2 + 1, \qquad\qquad 1 + 1 + 1. \tag{5}$$

We shall follow the common practice of referring to integer partitions as simply "partitions," without any qualifying adjective; the other kind will be called "set partitions" in what follows, to make the distinction clear. Both kinds of partitions are important, so we'll study each of them in turn.

**Generating all partitions of an integer.** A partition of $n$ can be defined formally as a sequence of nonnegative integers $a_1 \ge a_2 \ge \cdots$ such that $n = a_1 + a_2 + \cdots$; for example, one partition of $7$ has $a_1 = a_2 = 3$, $a_3 = 1$, and $a_4 = a_5 = \cdots = 0$. The number of nonzero terms is called the number of *parts*, and the zero terms are usually suppressed. Thus we write $7 = 3 + 3 + 1$, or simply $331$ to save space when the context is clear.

The simplest way to generate all partitions, and one of the fastest, is to visit them in reverse lexicographic order, starting with '$n$' and ending with '$11\dots 1$'. For example, the partitions of $8$ are

$$\begin{gathered}
8,\ 71,\ 62,\ 611,\ 53,\ 521,\ 5111,\ 44,\ 431,\ 422,\ 4211,\ 41111,\ 332,\ 3311, \\
3221,\ 32111,\ 311111,\ 2222,\ 22211,\ 221111,\ 2111111,\ 11111111,
\end{gathered} \tag{6}$$

when listed in this order.

If a partition isn't all $1\text{s}$, it ends with $(x+1)$ followed by zero or more $1\text{s}$, for some $x \ge 1$; therefore the next smallest partition in lexicographic order is obtained by replacing the suffix $(x+1)1\dots 1$ by $x\dots x r$ for some appropriate remainder $r \le x$. The process is quite efficient if we keep track of the largest subscript $q$ such that $a_q \ne 1$, as suggested by J. K. S. McKay [*CACM* **13** (1970), 52], and pad the array with $1\text{s}$ as suggested by A. Zoghbi and I. Stojmenović [*International Journal of Computer Math.* **70** (1998), 319–332]:

<!-- [Vol. 4A | Book Page 392 | PDF Page 409] -->
<a id="page-392"></a>

**Algorithm P** (*Partitions of $n$ in reverse lexicographic order*). Given an integer $n \ge 1$, this algorithm generates all partitions $a_1 \ge a_2 \ge \cdots \ge a_m \ge 1$ with $a_1 + a_2 + \cdots + a_m = n$ and $1 \le m \le n$. The value of $a_0$ is also set to zero.

- **P1.** [Initialize.] Set $a_m \leftarrow 1$ for $n \ge m > 1$. Then set $m \leftarrow 1$ and $a_0 \leftarrow 0$.
- **P2.** [Store the final part.] Set $a_m \leftarrow n$ and $q \leftarrow m - [n = 1]$.
- **P3.** [Visit.] Visit the partition $a_1 a_2 \dots a_m$. Then go to P5 if $a_q \ne 2$.
- **P4.** [Change $2$ to $1+1$.] Set $a_q \leftarrow 1$, $q \leftarrow q - 1$, $m \leftarrow m + 1$, and return to P3. (At this point we have $a_k = 1$ for $q < k \le n$.)
- **P5.** [Decrease $a_q$.] Terminate the algorithm if $q = 0$. Otherwise set $x \leftarrow a_q - 1$, $a_q \leftarrow x$, $n \leftarrow m - q + 1$, and $m \leftarrow q + 1$.
- **P6.** [Copy $x$ if necessary.] If $n \le x$, return to step P2. Otherwise set $a_m \leftarrow x$, $m \leftarrow m + 1$, $n \leftarrow n - x$, and repeat this step. $\blacksquare$

Notice that the operation of going from one partition to the next is particularly easy if a $2$ is present; then step P4 simply changes the rightmost $2$ to a $1$ and appends another $1$ at the right. This happy situation is, fortunately, the most common case. For example, nearly $79\%$ of all partitions contain a $2$ when $n = 100$.

Another simple algorithm is available when we want to generate all partitions of $n$ into a fixed number of parts. The following method, which was featured in C. F. Hindenburg's 18th-century dissertation [*Infinitinomii Dignitatum Exponentis Indeterminati* (Göttingen, 1779), 73–91], visits the partitions in *colex* order, namely in lexicographic order of the reflected sequence $a_m \dots a_2 a_1$:

**Algorithm H** (*Partitions of $n$ into $m$ parts*). Given integers $n \ge m \ge 2$, this algorithm generates all integer $m$-tuples $a_1 \dots a_m$ such that $a_1 \ge \cdots \ge a_m \ge 1$ and $a_1 + \cdots + a_m = n$. A sentinel value is stored in $a_{m+1}$.

- **H1.** [Initialize.] Set $a_1 \leftarrow n - m + 1$ and $a_j \leftarrow 1$ for $1 < j \le m$. Also set $a_{m+1} \leftarrow -1$.
- **H2.** [Visit.] Visit the partition $a_1 \dots a_m$. Then go to H4 if $a_2 \ge a_1 - 1$.
- **H3.** [Tweak $a_1$ and $a_2$.] Set $a_1 \leftarrow a_1 - 1$, $a_2 \leftarrow a_2 + 1$, and return to H2.
- **H4.** [Find $j$.] Set $j \leftarrow 3$ and $s \leftarrow a_1 + a_2 - 1$. Then, while $a_j \ge a_1 - 1$, set $s \leftarrow s + a_j$ and $j \leftarrow j + 1$. (Now $s = a_1 + \cdots + a_{j-1} - 1$ and $a_j < a_1 - 1$.)
- **H5.** [Increase $a_j$.] Terminate if $j > m$. Otherwise set $x \leftarrow a_j + 1$, $a_j \leftarrow x$, $j \leftarrow j - 1$.
- **H6.** [Tweak $a_1 \dots a_j$.] While $j > 1$, set $a_j \leftarrow x$, $s \leftarrow s - x$, and $j \leftarrow j - 1$. Finally set $a_1 \leftarrow s$ and return to H2. $\blacksquare$

For example, when $n = 11$ and $m = 4$ the successive partitions visited are

$$8111,\ 7211,\ 6311,\ 5411,\ 6221,\ 5321,\ 4421,\ 4331,\ 5222,\ 4322,\ 3332. \tag{7}$$

The basic idea is that colex order goes from one partition $a_1 \dots a_m$ to the next by finding the smallest $j$ such that $a_j$ can be increased without changing $a_{j+1} \dots a_m$. The new partition $a'_1 \dots a'_m$ will have $a'_1 \ge \cdots \ge a'_j = a_j + 1$ and $a'_1 + \cdots + a'_j =$

<!-- [Vol. 4A | Book Page 393 | PDF Page 410] -->
<a id="page-393"></a>

$a_1 + \cdots + a_j$, and these conditions are achievable if and only if $a_j < a_1 - 1$. Furthermore, the smallest such partition $a'_1 \dots a'_m$ in colex order has $a'_2 = \cdots = a'_j = a_j + 1$.

Step H3 handles the simple case $j = 2$, which is by far the most common. And indeed, the value of $j$ almost always turns out to be quite small; we will prove later that the total running time of Algorithm H is at most a small constant times the number of partitions visited, plus $O(m)$.

**Other representations of partitions.** We've defined a partition as a sequence of nonnegative integers $a_1 a_2 \dots$ with $a_1 \ge a_2 \ge \cdots$ and $a_1 + a_2 + \cdots = n$, but we can also regard it as an $n$-tuple of nonnegative integers $c_1 c_2 \dots c_n$ such that

$$c_1 + 2c_2 + \cdots + nc_n = n. \tag{8}$$

Here $c_j$ is the number of times the integer $j$ appears in the sequence $a_1 a_2 \dots$; for example, the partition $331$ corresponds to the counts $c_1 = 1$, $c_2 = 0$, $c_3 = 2$, $c_4 = c_5 = c_6 = c_7 = 0$. The number of parts is then $c_1 + c_2 + \cdots + c_n$. A procedure analogous to Algorithm P can readily be devised to generate partitions in part-count form; see exercise 5.

We have already seen the part-count representation implicitly in formulas like Eq. 1.2.9–(38), which expresses the symmetric function

$$h_n = \sum_{N \ge d_n \ge \cdots \ge d_2 \ge d_1 \ge 1} x_{d_1} x_{d_2} \dots x_{d_n} \tag{9}$$

as

$$\sum_{\substack{c_1, c_2, \dots, c_n \ge 0 \\ c_1 + 2c_2 + \cdots + nc_n = n}} \frac{S_1^{c_1}}{1^{c_1} c_1!} \frac{S_2^{c_2}}{2^{c_2} c_2!} \dots \frac{S_n^{c_n}}{n^{c_n} c_n!}, \tag{10}$$

where $S_j$ is the symmetric function $x_1^j + x_2^j + \cdots + x_N^j$. The sum in (9) is essentially taken over all $n$-multicombinations of $N$ things, while the sum in (10) is taken over all partitions of $n$. Thus, for example, $h_3 = \frac{1}{6}S_1^3 + \frac{1}{2}S_1 S_2 + \frac{1}{3}S_3$, and when $N = 2$ we have

$$x^3 + x^2 y + xy^2 + y^3 = \frac{1}{6}(x + y)^3 + \frac{1}{2}(x + y)(x^2 + y^2) + \frac{1}{3}(x^3 + y^3).$$

Other sums over partitions appear in exercises 1.2.5–21, 1.2.9–10, 1.2.9–11, 1.2.10–12, etc.; for this reason partitions are of central importance in the study of symmetric functions, a class of functions that pervades mathematics in general. [Chapter 7 of Richard Stanley's *Enumerative Combinatorics* **2** (1999) is an excellent introduction to advanced aspects of symmetric function theory.]

Partitions can be visualized in an appealing way by considering an array of $n$ dots, having $a_1$ dots in the top row and $a_2$ in the next row, etc. Such an arrangement of dots is called the *Ferrers diagram* of the partition, in honor of N. M. Ferrers [see *Philosophical Mag.* **5** (1853), 199–202]; and the largest square subarray of dots that it contains is called the *Durfee square*, after W. P. Durfee [see *Johns Hopkins Univ. Circular* **2** (December 1882), 23]. For example, the Ferrers diagram of $8887211$ is shown with its $4 \times 4$ Durfee square in Fig. 48(a).

<!-- [Vol. 4A | Book Page 394 | PDF Page 411] -->
<a id="page-394"></a>

![Fig. 48. The Ferrers diagrams and Durfee squares of two conjugate partitions.](../../assets/vol4a/fig_07_48_ferrers_durfee.png)

**Fig. 48.** The Ferrers diagrams and Durfee squares of two conjugate partitions.

The Durfee square contains $k^2$ dots when $k$ is the largest subscript such that $a_k \ge k$; we may call $k$ the *trace* of the partition.

If $\alpha$ is any partition $a_1 a_2 \dots$, its *conjugate* $\alpha^T = b_1 b_2 \dots$ is obtained by transposing its Ferrers diagram — that is, by reflecting the diagram about the main diagonal. For example, Fig. 48(b) shows that $(8887211)^T = 75444443$. When $\beta = \alpha^T$ we obviously have $\alpha = \beta^T$; the partition $\beta$ has $a_1$ parts and $\alpha$ has $b_1$ parts. Indeed, there's a simple relation between the part-count representation $c_1 \dots c_n$ of $\alpha$ and the conjugate partition $b_1 b_2 \dots$, namely

$$b_j - b_{j+1} = c_j \qquad \text{for all } j \ge 1. \tag{11}$$

This relation makes it easy to compute the conjugate of a given partition, or to write it down by inspection (see exercise 6).

The notion of conjugation often explains properties of partitions that would otherwise be quite mysterious. For example, now that we know the definition of $\alpha^T$, we can easily see that the value of $j - 1$ in step H5 of Algorithm H is just the second-smallest part of the conjugate partition $(a_1 \dots a_m)^T$, if $m < n$. Therefore the average amount of work that needs to be done in steps H4 and H6 is essentially proportional to the average size of the second-smallest part of a random partition whose largest part is $m$. And we will see below that the second-smallest part is almost always quite small.

Moreover, *Algorithm H produces partitions in lexicographic order of their conjugates*. For example, the respective conjugates of (7) are

$$\begin{gathered}
41111111,\ 4211111,\ 422111,\ 42221,\ 431111, \\
43211,\ 4322,\ 4331,\ 44111,\ 4421,\ 443;
\end{gathered} \tag{12}$$

these are the partitions of $n = 11$ with largest part $4$. One way to generate all partitions of $n$ is to start with the trivial partition '$n$', then run Algorithm H for $m = 2$, $3$, $\dots$, $n$ in turn; this process yields all $\alpha$ in lexicographic order of $\alpha^T$ (see exercise 7). Thus Algorithm H can be regarded as a dual of Algorithm P.

There is at least one more useful way to represent partitions, called the *rim representation* [see S. Comét, *Numer. Math.* **1** (1959), 90–109]. Suppose we replace the dots of a Ferrers diagram by boxes, thereby obtaining a tableau shape as we did in Section 5.1.4; for example, the partition $8887211$ of Fig. 48(a) becomes

![Rim representation of 8887211](../../assets/vol4a/fig_07_2_1_4_eq13_rim.png)

$$\tag{13}$$

<!-- [Vol. 4A | Book Page 395 | PDF Page 412] -->
<a id="page-395"></a>

The right-hand boundary of this shape can be regarded as a path of length $2n$ from the lower left corner to the upper right corner of an $n \times n$ square, and we know from Table 7.2.1.3–1 that such a path corresponds to an $(n, n)$-combination.

For example, (13) corresponds to the 70-bit string

$$0\dots 01001011111010001\dots 1 = 0^{28} 1^1 0^2 1^1 0^1 1^5 0^1 1^1 0^3 1^{27}, \tag{14}$$

where we place enough $0\text{s}$ at the beginning and $1\text{s}$ at the end to make exactly $n$ of each. The $0\text{s}$ represent upward steps of the path, and the $1\text{s}$ represent rightward steps. It is easy to see that the bit string defined in this way has exactly $n$ inversions; conversely, every permutation of the multiset $\{n \cdot 0,\, n \cdot 1\}$ that has exactly $n$ inversions corresponds to a partition of $n$. When the number of distinct parts of a partition is equal to $t$, its bit string can be written in the form

$$0^{n - q_1 - q_2 - \cdots - q_t} 1^{p_1} 0^{q_1} 1^{p_2} 0^{q_2} \dots 1^{p_t} 0^{q_t} 1^{n - p_1 - p_2 - \cdots - p_t}, \tag{15}$$

where the exponents $p_j$ and $q_j$ are positive integers. Then the partition's standard representation is

$$a_1 a_2 \dots = (p_1 + \cdots + p_t)^{q_t} (p_1 + \cdots + p_{t-1})^{q_{t-1}} \dots (p_1)^{q_1}, \tag{16}$$

namely $(1+1+5+1)^3 (1+1+5)^1 (1+1)^1 (1)^2 = 8887211$ in our example.

**The number of partitions.** Inspired by a question that was posed to him by Philippe Naudé in 1740, Leonhard Euler wrote two fundamental papers in which he counted partitions of various kinds by studying their generating functions [*Commentarii Academiæ Scientiarum Petropolitanæ* **13** (1741), 64–93; *Novi Comment. Acad. Sci. Pet.* **3** (1750), 125–169]. He observed that the coefficient of $z^n$ in the infinite product

$$(1 + z + z^2 + \cdots + z^j + \cdots)(1 + z^2 + z^4 + \cdots + z^{2k} + \cdots)(1 + z^3 + z^6 + \cdots + z^{3l} + \cdots)\dots$$

is the number of nonnegative integer solutions to the equation $j + 2k + 3l + \cdots = n$; and $1 + z^m + z^{2m} + \cdots$ is $1/(1 - z^m)$. Therefore if we write

$$P(z) = \prod_{m=1}^\infty \frac{1}{1 - z^m} = \sum_{n=0}^\infty p(n) z^n, \tag{17}$$

the number of partitions of $n$ is $p(n)$. This function $P(z)$ turns out to have an amazing number of subtle mathematical properties.

For example, Euler discovered that massive cancellation occurs when the denominator of $P(z)$ is multiplied out:

$$\begin{aligned}
(1 - z)(1 - z^2)(1 - z^3)\dots &= 1 - z - z^2 + z^5 + z^7 - z^{12} - z^{15} + z^{22} + z^{26} - \cdots \\
&= \sum_{-\infty < n < \infty} (-1)^n z^{(3n^2 + n)/2}.
\end{aligned} \tag{18}$$

A combinatorial proof of this remarkable identity, based on Ferrers diagrams, appears in exercise 5.1.1–14; we can also prove it by setting $u = z$ and $v = z^2$ in

<!-- [Vol. 4A | Book Page 396 | PDF Page 413] -->
<a id="page-396"></a>

the even more remarkable identity that Jacobi published in 1829,

$$\prod_{k=1}^\infty (1 - u^k v^{k-1})(1 - u^{k-1} v^k)(1 - u^k v^k) = \sum_{n=-\infty}^\infty (-1)^n u^{\binom{n}{2}} v^{\binom{-n}{2}}, \tag{19}$$

because the left-hand side becomes $\prod_{k=1}^\infty (1 - z^{3k-2})(1 - z^{3k-1})(1 - z^{3k})$; see exercise 5.1.1–20. Euler pointed out that, because of (18), the partition numbers for $n > 0$ satisfy the unusual recurrence

$$p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \cdots, \tag{20}$$

with $p(k) = 0$ when $k < 0$; this recurrence allows us to compute their values more rapidly than by performing the power series calculations in (17):

$$\begin{array}{rccccccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\
p(n) = & 1 & 1 & 2 & 3 & 5 & 7 & 11 & 15 & 22 & 30 & 42 & 56 & 77 & 101 & 135 & 176
\end{array}$$

We know from Section 1.2.8 that solutions to the Fibonacci recurrence $f(n) = f(n - 1) + f(n - 2)$ grow exponentially, with $f(n) = \Theta(\phi^n)$ when $f(0)$ and $f(1)$ are positive. The additional terms '$-p(n - 5) - p(n - 7)$' in (20) have a dampening effect on partition numbers, however; in fact, if we were to stop the recurrence there, the resulting sequence would oscillate between positive and negative values. Further terms '$+p(n - 12) + p(n - 15)$' reinstate exponential growth.

The actual growth rate of $p(n)$ turns out to be of order $A^{\sqrt{n}}/n$ for a certain constant $A$. For example, exercise 33 proves directly that $p(n)$ grows at least as fast as $e^{2\sqrt{n}}/n$. And one fairly easy way to obtain a decent *upper* bound is to take logarithms in (17),

$$\ln P(z) = \sum_{m=1}^\infty \ln \frac{1}{1 - z^m} = \sum_{m=1}^\infty \sum_{n=1}^\infty \frac{z^{mn}}{n}, \tag{21}$$

and then to look at the behavior near $z = 1$ by setting $z = e^{-t}$ with $t > 0$:

$$\ln P(e^{-t}) = \sum_{m, n \ge 1} \frac{e^{-mnt}}{n} = \sum_{n \ge 1} \frac{1}{n} \frac{1}{e^{tn} - 1} < \sum_{n \ge 1} \frac{1}{n^2 t} = \frac{\zeta(2)}{t}. \tag{22}$$

Consequently, since $p(n) \le p(n + 1) < p(n + 2) < \cdots$ and $e^t > 1$, we have

$$\frac{p(n)}{1 - e^{-t}} = \sum_{k=n}^\infty p(n) e^{(n-k)t} < \sum_{k=0}^\infty p(k) e^{(n-k)t} = e^{nt} P(e^{-t}) < e^{nt + \zeta(2)/t} \tag{23}$$

for all $t > 0$. Setting $t = \sqrt{\zeta(2)/n}$ gives

$$p(n) < C e^{2C\sqrt{n}} / \sqrt{n}, \qquad \text{where } C = \sqrt{\zeta(2)} = \pi / \sqrt{6}. \tag{24}$$

We can obtain more accurate information about the size of $\ln P(e^{-t})$ by using Euler's summation formula (Section 1.2.11.2) or Mellin transforms (Section 5.2.2); see exercise 25. But the methods we have seen so far aren't powerful enough to deduce the precise behavior of $P(e^{-t})$, so it is time for us to add a new weapon to our arsenal of techniques.

<!-- [Vol. 4A | Book Page 397 | PDF Page 414] -->
<a id="page-397"></a>

Euler's generating function $P(z)$ is ideally suited to the *Poisson summation formula* [*J. École Royale Polytechnique* **12** (1823), 404–509, §63], according to which

$$\sum_{n=-\infty}^\infty f(n + \theta) = \lim_{M \to \infty} \sum_{m=-M}^M e^{2\pi m i \theta} \int_{-\infty}^\infty e^{-2\pi m i y} f(y)\,dy, \tag{25}$$

whenever $f$ is a "well-behaved" function. This formula is based on the fact that the left-hand side is a periodic function of $\theta$, and the right-hand side is the expansion of that function as a Fourier series. The function $f$ is sufficiently nice if, for example, $\int_{-\infty}^\infty |f(y)|\,dy < \infty$ and either

- i) $f(n + \theta)$ is an analytic function of the complex variable $\theta$ in the region $|\Im\theta| \le \epsilon$ for some $\epsilon > 0$ and $0 \le \Re\theta \le 1$ and every $n$, and the left-hand side of (25) converges uniformly for $|\Im\theta| \le \epsilon$; or
- ii) $f(\theta) = \frac{1}{2} \lim_{\epsilon \to 0} \bigl(f(\theta - \epsilon) + f(\theta + \epsilon)\bigr) = g(\theta) - h(\theta)$ for all real numbers $\theta$, where $g$ and $h$ are monotone increasing and $g(\pm\infty)$, $h(\pm\infty)$ are finite.

[See Peter Henrici, *Applied and Computational Complex Analysis* **2** (New York: Wiley, 1977), Theorem 10.6e.] Poisson's formula is not a panacea for summation problems of every kind; but when it does apply the results can be spectacular, as we will see.

Let us multiply Euler's formula (18) by $z^{1/24}$ in order to "complete the square":

$$\frac{z^{1/24}}{P(z)} = \sum_{n=-\infty}^\infty (-1)^n z^{\frac{3}{2}(n + \frac{1}{6})^2}. \tag{26}$$

Then for all $t > 0$ we have $e^{-t/24}/P(e^{-t}) = \sum_{n=-\infty}^\infty f(n)$, where

$$f(y) = e^{-\frac{3}{2}t(y + \frac{1}{6})^2 + \pi i y}; \tag{27}$$

and this function $f$ qualifies for Poisson's summation formula under both of the criteria (i) and (ii) stated above. Therefore we try to integrate $e^{-2\pi m i y} f(y)$, and that integral turns out to be easy for all $m$ (see exercise 27):

$$\int_{-\infty}^\infty e^{-a(y+b)^2 + 2c i y}\,dy = \sqrt{\frac{\pi}{a}} e^{-c^2/a - 2b c i} \qquad \text{when } a > 0. \tag{28}$$

Plugging in to (25), with $\theta = 0$, $a = \frac{3}{2}t$, $b = \frac{1}{6}$, and $c = (\frac{1}{2} - m)\pi$, yields

$$\sum_{n=-\infty}^\infty f(n) = \sum_{m=-\infty}^\infty g(m), \qquad g(m) = \sqrt{\frac{2\pi}{3t}} e^{-2(m - \frac{1}{2})^2 \pi^2 / (3t) + \frac{1-2m}{6}\pi i}. \tag{29}$$

These terms combine and cancel beautifully, as shown in exercise 27, giving

$$\frac{e^{-t/24}}{P(e^{-t})} = \sqrt{\frac{2\pi}{t}} \sum_{n=-\infty}^\infty (-1)^n e^{-6\pi^2(n + \frac{1}{6})^2/t} = \sqrt{\frac{2\pi}{t}} \frac{e^{-\zeta(2)/t}}{P(e^{-4\pi^2/t})}. \tag{30}$$

Surprise! We have proved another remarkable fact about $P(z)$:

<!-- [Vol. 4A | Book Page 398 | PDF Page 415] -->
<a id="page-398"></a>

**Theorem D.** *The generating function (17) for partitions satisfies the functional relation*

$$\ln P(e^{-t}) = \frac{\zeta(2)}{t} + \frac{1}{2} \ln \frac{t}{2\pi} - \frac{t}{24} + \ln P(e^{-4\pi^2/t}) \tag{31}$$

*when $\Re t > 0$.* $\blacksquare$

This theorem was discovered by Richard Dedekind [*Crelle* **83** (1877), 265–292, §6], who wrote $\eta(\tau)$ for the function $z^{1/24}/P(z)$ when $z = e^{2\pi i \tau}$; his proof was based on a much more complicated theory of elliptic functions. Notice that when $t$ is a small positive number, $\ln P(e^{-4\pi^2/t})$ is *extremely* tiny; for example, when $t = 0.1$ we have $\exp(-4\pi^2/t) \approx 3.5 \times 10^{-172}$. Therefore Theorem D tells us essentially everything we need to know about the value of $P(z)$ when $z$ is near $1$.

G. H. Hardy and S. Ramanujan used this knowledge to deduce the asymptotic behavior of $p(n)$ for large $n$, and their work was extended many years later by Hans Rademacher, who discovered a series that is not only asymptotic but convergent [*Proc. London Math. Soc.* (2) **17** (1918), 75–115; **43** (1937), 241–254]. The Hardy–Ramanujan–Rademacher formula for $p(n)$ is surely one of the most astonishing identities ever discovered; it states that

$$p(n) = \frac{\pi}{2^{5/4} 3^{3/4} (n - 1/24)^{3/4}} \sum_{k=1}^\infty \frac{A_k(n)}{k} I_{3/2}\!\left(\sqrt{\frac{2}{3}} \frac{\pi}{k} \sqrt{n - 1/24}\right). \tag{32}$$

Here $I_{3/2}$ denotes the modified spherical Bessel function

$$I_{3/2}(z) = \left(\frac{z}{2}\right)^{3/2} \sum_{k=0}^\infty \frac{1}{\Gamma(k + 5/2)} \frac{(z^2/4)^k}{k!} = \sqrt{\frac{2z}{\pi}} \left(\frac{\cosh z}{z} - \frac{\sinh z}{z^2}\right); \tag{33}$$

and the coefficient $A_k(n)$ is defined by the formula

$$A_k(n) = \sum_{h=0}^{k-1} [h \perp k] \exp\!\left(2\pi i \left(\frac{\sigma(h, k, 0)}{24} - \frac{nh}{k}\right)\right) \tag{34}$$

where $\sigma(h, k, 0)$ is the Dedekind sum defined in Eq. 3.3.3–(16). We have

$$A_1(n) = 1, \qquad A_2(n) = (-1)^n, \qquad A_3(n) = 2 \cos \frac{(24n + 1)\pi}{18}, \tag{35}$$

and in general $A_k(n)$ lies between $-k$ and $k$.

A proof of (32) would take us far afield, but the basic idea is to use the "saddle point method" discussed in Section 7.2.1.5. The term for $k = 1$ is derived from the behavior of $P(z)$ when $z$ is near $1$; and the next term is derived from the behavior when $z$ is near $-1$, where a transformation similar to (31) can be applied. In general, the $k$th term of (32) takes account of the way $P(z)$ behaves when $z$ approaches $e^{2\pi i h / k}$ for irreducible fractions $h/k$ with denominator $k$; every $k$th root of unity is a pole of each of the factors $1/(1 - z^k)$, $1/(1 - z^{2k})$, $1/(1 - z^{3k})$, $\dots$ in the infinite product for $P(z)$.

<!-- [Vol. 4A | Book Page 399 | PDF Page 416] -->
<a id="page-399"></a>

The leading term of (32) can be simplified greatly, if we merely want a rough approximation:

$$p(n) = \frac{e^{\pi\sqrt{2n/3}}}{4n\sqrt{3}} \bigl(1 + O(n^{-1/2})\bigr). \tag{36}$$

Or, if we choose to retain a few more details,

$$p(n) = \frac{e^{\pi\sqrt{2n'/3}}}{4n'\sqrt{3}} \left(1 - \frac{1}{\pi}\sqrt{\frac{3}{2n'}}\,\right) \bigl(1 + O(e^{-\pi\sqrt{n/6}})\bigr), \quad n' = n - \frac{1}{24}. \tag{37}$$

For example, $p(100)$ has the exact value $190{,}569{,}292$; formula (36) tells us that $p(100) \approx 1.993 \times 10^8$, while (37) gives the far better estimate $190{,}568{,}944.783$.

Andrew Odlyzko has observed that, when $n$ is large, the Hardy–Ramanujan–Rademacher formula actually gives a near-optimum way to compute the precise value of $p(n)$, because the arithmetic operations can be carried out in nearly $O\bigl(\log p(n)\bigr) = O(n^{1/2})$ steps. The first few terms of (32) give the main contribution; then the series settles down to terms that are of order $k^{-3/2}$ and usually of order $k^{-2}$. Furthermore, about half of the coefficients $A_k(n)$ turn out to be zero (see exercise 28). For example, when $n = 10^6$, the terms for $k = 1$, $2$, and $3$ are $\approx 1.47 \times 10^{1107}$, $1.23 \times 10^{550}$, and $-1.23 \times 10^{364}$, respectively. The sum of the first 250 terms is $\approx 1471684986\dots 73818.01$, while the true value is $1471684986\dots 73818$; and 123 of those 250 terms are zero.

**The number of parts.** It is convenient to introduce the notation

$$\left| \begin{matrix} n \\ m \end{matrix} \right| \tag{38}$$

for the number of partitions of $n$ that have exactly $m$ parts. Then the recurrence

$$\left| \begin{matrix} n \\ m \end{matrix} \right| = \left| \begin{matrix} n - 1 \\ m - 1 \end{matrix} \right| + \left| \begin{matrix} n - m \\ m \end{matrix} \right| \tag{39}$$

holds for all integers $m$ and $n$, because $\left|\begin{smallmatrix} n - 1 \\ m - 1 \end{smallmatrix}\right|$ counts the partitions whose smallest part is $1$ and $\left|\begin{smallmatrix} n - m \\ m \end{smallmatrix}\right|$ counts the others. (If the smallest part is $2$ or more, we can subtract $1$ from each part and get a partition of $n - m$ into $m$ parts.) By similar reasoning we can conclude that $\left|\begin{smallmatrix} m + n \\ m \end{smallmatrix}\right|$ is the number of partitions of $n$ into *at most* $m$ parts, namely into $m$ nonnegative summands. We also know, by transposing Ferrers diagrams, that $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ is the number of partitions of $n$ whose *largest* part is $m$. Thus $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ is a good number to know. The boundary conditions

$$\left| \begin{matrix} n \\ 0 \end{matrix} \right| = \delta_{n0} \qquad\text{and}\qquad \left| \begin{matrix} n \\ m \end{matrix} \right| = 0 \quad \text{for } m < 0 \text{ or } n < 0 \tag{40}$$

make it easy to tabulate $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ for small values of the parameters, and we obtain an array of numbers analogous to the familiar triangles for $\binom{n}{m}$, $\left[\begin{smallmatrix} n \\ m \end{smallmatrix}\right]$, $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$, and $\left\langle\begin{smallmatrix} n \\ m \end{smallmatrix}\right\rangle$ that we've seen before; see Table 2. The generating function is

$$\sum_n \left| \begin{matrix} n \\ m \end{matrix} \right| z^n = \frac{z^m}{(1 - z)(1 - z^2)\dots(1 - z^m)}. \tag{41}$$

<!-- [Vol. 4A | Book Page 400 | PDF Page 417] -->
<a id="page-400"></a>

**Table 2**
PARTITION NUMBERS

| $n$ | $\left\vert\begin{matrix} n \\ 0 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 1 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 2 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 3 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 4 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 5 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 6 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 7 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 8 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 9 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 10 \end{matrix}\right\vert$ | $\left\vert\begin{matrix} n \\ 11 \end{matrix}\right\vert$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0 | 1 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 1 | 2 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 1 | 3 | 3 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 7 | 0 | 1 | 3 | 4 | 3 | 2 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 0 | 1 | 4 | 5 | 5 | 3 | 2 | 1 | 1 | 0 | 0 | 0 |
| 9 | 0 | 1 | 4 | 7 | 6 | 5 | 3 | 2 | 1 | 1 | 0 | 0 |
| 10 | 0 | 1 | 5 | 8 | 9 | 7 | 5 | 3 | 2 | 1 | 1 | 0 |
| 11 | 0 | 1 | 5 | 10 | 11 | 10 | 7 | 5 | 3 | 2 | 1 | 1 |

Almost all partitions of $n$ have $\Theta(\sqrt{n} \log n)$ parts. This fact, discovered by P. Erdös and J. Lehner [*Duke Math. J.* **8** (1941), 335–345], has a very instructive proof:

**Theorem E.** *Let $C = \pi/\sqrt{6}$ and $m = \frac{1}{2C}\sqrt{n}\ln n + x\sqrt{n} + O(1)$. Then*

$$\frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| = F(x) \bigl(1 + O(n^{-1/2+\epsilon})\bigr) \tag{42}$$

*for all $\epsilon > 0$ and all fixed $x$ as $n \to \infty$, where*

$$F(x) = e^{-e^{-Cx}/C}. \tag{43}$$

The function $F(x)$ in (43) approaches $0$ quite rapidly when $x \to -\infty$, and it rapidly increases to $1$ when $x \to +\infty$; so it is a probability distribution function. Figure 49(b) shows that the corresponding density function $f(x) = F'(x)$ is largely concentrated in the region $-2 \le x \le 4$. (See exercise 35.)

The values of $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| = \left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right| - \left|\begin{smallmatrix} m-1+n \\ m-1 \end{smallmatrix}\right|$ are shown in Fig. 49(a) for comparison when $n = 100$; in this case $\frac{1}{2C}\sqrt{n}\ln n \approx 18$.

*Proof.* We will use the fact that $\left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right|$ is the number of partitions of $n$ whose largest part is $\le m$. Then, by the principle of inclusion and exclusion, Eq. 1.3.3–(29), we have

$$\left| \begin{matrix} m + n \\ m \end{matrix} \right| = p(n) - \sum_{j > m} p(n - j) + \sum_{j_2 > j_1 > m} p(n - j_1 - j_2) - \sum_{j_3 > j_2 > j_1 > m} p(n - j_1 - j_2 - j_3) + \cdots,$$

because $p(n - j_1 - \cdots - j_r)$ is the number of partitions of $n$ that use each of the parts $\{j_1, \dots, j_r\}$ at least once. Let us write this as

$$\frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| = 1 - \Sigma_1 + \Sigma_2 - \Sigma_3 + \cdots, \quad \Sigma_r = \sum_{j_r > \cdots > j_1 > m} \frac{p(n - j_1 - \cdots - j_r)}{p(n)}. \tag{44}$$

<!-- [Vol. 4A | Book Page 401 | PDF Page 418] -->
<a id="page-401"></a>

![Fig. 49. Partitions of n with m parts, when (a) n = 100; (b) n -> infinity. (See Theorem E.)](../../assets/vol4a/fig_07_49_partitions_m_parts.png)

**Fig. 49.** Partitions of $n$ with $m$ parts, when (a) $n = 100$; (b) $n \to \infty$. (See Theorem E.)

In order to evaluate $\Sigma_r$ we need to have a good estimate of the ratio $p(n - t)/p(n)$. And we're in luck, because Eq. (36) implies that

$$\begin{aligned}
\frac{p(n - t)}{p(n)} &= \exp\bigl(2C\sqrt{n - t} - \ln(n - t) + O\bigl((n - t)^{-1/2}\bigr) - 2C\sqrt{n} + \ln n\bigr) \\
&= \exp\bigl(-Ct n^{-1/2} + O(n^{-1/2+2\epsilon})\bigr) \qquad \text{if } 0 \le t \le n^{1/2+\epsilon}.
\end{aligned} \tag{45}$$

Furthermore, if $t \ge n^{1/2+\epsilon}$ we have $p(n - t)/p(n) \le p(n - n^{1/2+\epsilon})/p(n) \approx \exp(-Cn^\epsilon)$, a value that is asymptotically smaller than any power of $n$. Therefore we may safely use the approximation

$$\frac{p(n - t)}{p(n)} \approx \alpha^t, \qquad\qquad \alpha = \exp(-Cn^{-1/2}), \tag{46}$$

for all values of $t \ge 0$. For example, we have

$$\begin{aligned}
\Sigma_1 = \sum_{j > m} \frac{p(n - j)}{p(n)} &= \frac{\alpha^{m+1}}{1 - \alpha} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + \sum_{n \ge j > n^{1/2+\epsilon}} \frac{p(n - j)}{p(n)} \\
&= \frac{e^{-Cx}}{C} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + O(n e^{-Cn^\epsilon}),
\end{aligned}$$

because $\alpha/(1 - \alpha) = n^{1/2}/C + O(1)$ and $\alpha^m = n^{-1/2} e^{-Cx} + O(n^{-1})$. A similar argument (see exercise 36) proves that, if $r = O(\log n)$,

$$\Sigma_r = \frac{e^{-Crx}}{C^r r!} \bigl(1 + O(n^{-1/2+2\epsilon})\bigr) + O(e^{-n^{\epsilon/2}}). \tag{47}$$

Finally — and this is a wonderful property of the inclusion-exclusion principle in general — the partial sums of (44) always "bracket" the true value, in the sense that

$$1 - \Sigma_1 + \Sigma_2 - \cdots - \Sigma_{2r-1} \le \frac{1}{p(n)} \left| \begin{matrix} m + n \\ m \end{matrix} \right| \le 1 - \Sigma_1 + \Sigma_2 - \cdots - \Sigma_{2r-1} + \Sigma_{2r} \tag{48}$$

for all $r$. (See exercise 37.) When $2r$ is near $\ln n$ and $n$ is large, the term $\Sigma_{2r}$ is extremely tiny; therefore we obtain (42), except with $2\epsilon$ in place of $\epsilon$. $\blacksquare$

<!-- [Vol. 4A | Book Page 402 | PDF Page 419] -->
<a id="page-402"></a>

![Fig. 50. Temperley's curve (49) for the limiting shape of a random partition.](../../assets/vol4a/fig_07_50_temperley_curve.png)

**Fig. 50.** Temperley's curve (49) for the limiting shape of a random partition.

Theorem E tells us that the largest part of a random partition almost always is $\frac{1}{2C}\sqrt{n}\ln n + O(\sqrt{n}\log\log\log n)$, and when $n$ is reasonably large the other parts tend to be predictable as well. Suppose, for example, that we take all the partitions of $25$ and superimpose their Ferrers diagrams, changing dots to boxes as in the rim representation. Which cells are occupied most often? Figure 50 shows the result: A random partition tends to have a typical shape that approaches a limiting curve as $n \to \infty$.

H. N. V. Temperley [*Proc. Cambridge Philos. Soc.* **48** (1952), 683–697] gave heuristic reasons to believe that most parts $a_k$ of a large random partition $a_1 \dots a_m$ will satisfy the approximate law

$$e^{-Ck/\sqrt{n}} + e^{-Ca_k/\sqrt{n}} \approx 1, \tag{49}$$

and his formula has subsequently been verified in a strong form. For example, a theorem of Boris Pittel [*Advances in Applied Math.* **18** (1997), 432–488] allows us to conclude that the trace of a random partition is almost always $\frac{\ln 2}{C}\sqrt{n} \approx 0.54\sqrt{n}$, in accordance with (49), with an error of at most $O(\sqrt{n}\ln n)^{1/2}$; thus about $29\%$ of all the Ferrers dots tend to lie in the Durfee square.

If, on the other hand, we look only at partitions of $n$ with $m$ parts, where $m$ is fixed, the limiting shape is rather different: Almost all such partitions have

$$a_k \approx \frac{n}{m} \ln \frac{m}{k}, \tag{50}$$

if $m$ and $n$ are reasonably large. Figure 51 illustrates the case $n = 50$, $m = 5$. In fact, the same limit holds when $m$ grows with $n$, but at a slower rate than $\sqrt{n}$ [see Vershik and Yakubovich, *Moscow Math. J.* **1** (2001), 457–468].

![Fig. 51. The limiting shape (50) when there are m parts.](../../assets/vol4a/fig_07_51_limiting_shape_m_parts.png)

**Fig. 51.** The limiting shape (50) when there are $m$ parts.

<!-- [Vol. 4A | Book Page 403 | PDF Page 420] -->
<a id="page-403"></a>

The rim representation of partitions gives us further information about partitions that are *doubly* bounded, in the sense that we not only restrict the number of parts but also the size of each part. A partition that has at most $m$ parts, each of size at most $l$, fits inside an $m \times l$ box. All such partitions correspond to permutations of the multiset $\{m \cdot 0,\, l \cdot 1\}$ that have exactly $n$ inversions, and we have studied the inversions of multiset permutations in exercise 5.1.2–16. In particular, that exercise derives a nonobvious formula for the number of ways $n$ inversions can happen:

**Theorem C.** *The number of partitions of $n$ that have no more than $m$ parts and no part larger than $l$ is*

$$[z^n] \binom{l + m}{m}_z = [z^n] \frac{(1 - z^{l+1})(1 - z^{l+2})\dots(1 - z^{l+m})}{(1 - z)(1 - z^2)\dots(1 - z^m)}. \tag{51}$$

This result is due to A. Cauchy, *Comptes Rendus Acad. Sci.* **17** (Paris, 1843), 523–531. Notice that when $l \to \infty$ the numerator becomes simply $1$. An interesting combinatorial proof of a more general result appears in exercise 40 below. $\blacksquare$

**Analysis of the algorithms.** Now we know more than enough about the quantitative aspects of partitions to deduce the behavior of Algorithm P quite precisely. Suppose steps P1, $\dots$, P6 of that algorithm are executed respectively $T_1(n)$, $\dots$, $T_6(n)$ times. We obviously have $T_1(n) = 1$ and $T_3(n) = p(n)$; furthermore Kirchhoff's law tells us that $T_2(n) = T_5(n)$ and $T_4(n) + T_5(n) = T_3(n)$. We get to step P4 once for each partition that contains a $2$; and this is clearly $p(n - 2)$.

Thus the only possible mystery about the running time of Algorithm P is the number of times we must perform step P6, which loops back to itself. A moment's thought, however, reveals that the algorithm stores a value $\ge 2$ into the array $a_1 a_2 \dots$ only in step P2 or when we'll soon test $n \le x$ in P6; and every such value is eventually decreased by $1$, either in step P4 or step P5. Therefore

$$T''_2(n) + T_6(n) = p(n) - 1, \tag{52}$$

where $T''_2(n)$ is the number of times step P2 sets $a_m$ to a value $\ge 2$. Let $T_2(n) = T'_2(n) + T''_2(n)$, so that $T'_2(n)$ is the number of times step P2 sets $a_m \leftarrow 1$. Then $T'_2(n) + T_4(n)$ is the number of partitions that end in $1$, hence

$$T'_2(n) + T_4(n) = p(n - 1). \tag{53}$$

Aha! We've found enough equations to determine all of the required quantities:

$$\begin{aligned}
\bigl(T_1(n), \dots, T_6(n)\bigr) &= \\
\bigl(1,\;\; p(n) &- p(n - 2),\;\; p(n),\;\; p(n - 2),\;\; p(n) - p(n - 2),\;\; p(n - 1) - 1\bigr).
\end{aligned} \tag{54}$$

And from the asymptotics of $p(n)$ we also know the average amount of computation per partition:

$$\left(\frac{T_1(n)}{p(n)}, \dots, \frac{T_6(n)}{p(n)}\right) = \left(0,\, \frac{2C}{\sqrt{n}},\, 1,\, 1 - \frac{2C}{\sqrt{n}},\, \frac{2C}{\sqrt{n}},\, 1 - \frac{C}{\sqrt{n}}\right) + O\!\left(\frac{1}{n}\right), \tag{55}$$

where $C = \pi/\sqrt{6} \approx 1.283$. (See exercise 45.) The total number of memory accesses per partition therefore comes to only $3 + C/\sqrt{n} + O(1/n)$.

<!-- [Vol. 4A | Book Page 404 | PDF Page 421] -->
<a id="page-404"></a>

> *Whoever wants to go about generating all partitions*
> *not only immerses himself in immense labor,*
> *but also must take pains to keep fully attentive,*
> *so as not to be grossly deceived.*
> — LEONHARD EULER, *De Partitione Numerorum* (1750)

Algorithm H is more difficult to analyze, but we can at least prove a decent upper bound on its running time. The key quantity is the value of $j$, the smallest subscript for which $a_j < a_1 - 1$. The successive values of $j$ when $m = 4$ and $n = 11$ are $(2, 2, 2, 3, 2, 2, 3, 4, 2, 3, 5)$, and we have observed that $j = b_{l-1} + 1$ when $b_1 \dots b_l$ is the conjugate partition $(a_1 \dots a_m)^T$ and $m < n$. (See (7) and (12).) Step H3 singles out the case $j = 2$, because this case is not only the most common, it is also especially easy to handle.

Let $c_m(n)$ be the accumulated total value of $j - 1$, summed over all of the $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ partitions generated by Algorithm H. For example, $c_4(11) = 1 + 1 + 1 + 2 + 1 + 1 + 2 + 3 + 1 + 2 + 4 = 19$. We can regard $c_m(n)/\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ as a good indication of the running time per partition, because the time to perform the most costly steps, H4 and H6, is roughly proportional to $j - 2$. This ratio $c_m(n)/\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$ is *not* bounded, because $c_m(m) = m$ while $\left|\begin{smallmatrix} m \\ m \end{smallmatrix}\right| = 1$. But the following theorem shows that Algorithm H is efficient nonetheless:

**Theorem H.** *The cost measure $c_m(n)$ for Algorithm H is at most $3\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| + m$.*

*Proof.* We can readily verify that $c_m(n)$ satisfies the same recurrence as $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$, namely

$$c_m(n) = c_{m-1}(n - 1) + c_m(n - m), \qquad \text{for } m, n \ge 1, \tag{56}$$

if we artificially define $c_m(n) = 1$ when $1 \le n < m$; see (39). But the boundary conditions are now different:

$$c_m(0) = [m > 0]; \qquad\qquad c_0(n) = 0. \tag{57}$$

Table 3 shows how $c_m(n)$ behaves when $m$ and $n$ are small.

To prove the theorem, we will actually prove a stronger result,

$$c_m(n) \le 3\left| \begin{matrix} n \\ m \end{matrix} \right| + 2m - n - 1 \qquad \text{for } n \ge m \ge 2. \tag{58}$$

Exercise 50 shows that this inequality holds when $m \le n \le 2m$, so the proof will be complete if we can prove it when $n > 2m$. In the latter case we have

$$\begin{aligned}
c_m(n) &= c_1(n - m) + c_2(n - m) + c_3(n - m) + \cdots + c_m(n - m) \\
&\le 1 + \left(3\left|\begin{matrix} n - m \\ 2 \end{matrix}\right| + 3 - n + m\right) + \left(3\left|\begin{matrix} n - m \\ 3 \end{matrix}\right| + 5 - n + m\right) + \cdots \\
&\qquad\qquad\qquad\qquad\qquad\qquad\qquad + \left(3\left|\begin{matrix} n - m \\ m \end{matrix}\right| + 2m - 1 - n + m\right) \\
&= 3\left|\begin{matrix} n - m \\ 1 \end{matrix}\right| + 3\left|\begin{matrix} n - m \\ 2 \end{matrix}\right| + \cdots + 3\left|\begin{matrix} n - m \\ m \end{matrix}\right| - 3 + m^2 - (m - 1)(n - m) \\
&= 3\left|\begin{matrix} n \\ m \end{matrix}\right| + 2m^2 - m - (m - 1)n - 3
\end{aligned}$$

by induction; and $2m^2 - m - (m - 1)n - 3 \le 2m - n - 1$ because $n \ge 2m + 1$. $\blacksquare$


<!-- [Vol. 4A | Book Page 405 | PDF Page 422] -->
<a id="page-405"></a>

**Table 3**
COSTS IN ALGORITHM H

| $n$ | $c_0(n)$ | $c_1(n)$ | $c_2(n)$ | $c_3(n)$ | $c_4(n)$ | $c_5(n)$ | $c_6(n)$ | $c_7(n)$ | $c_8(n)$ | $c_9(n)$ | $c_{10}(n)$ | $c_{11}(n)$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 0 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 1 | 2 | 3 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 4 | 0 | 1 | 3 | 3 | 4 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 5 | 0 | 1 | 3 | 4 | 4 | 5 | 1 | 1 | 1 | 1 | 1 | 1 |
| 6 | 0 | 1 | 4 | 6 | 5 | 5 | 6 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0 | 1 | 4 | 7 | 7 | 6 | 6 | 7 | 1 | 1 | 1 | 1 |
| 8 | 0 | 1 | 5 | 8 | 11 | 8 | 7 | 7 | 8 | 1 | 1 | 1 |
| 9 | 0 | 1 | 5 | 11 | 12 | 12 | 9 | 8 | 8 | 9 | 1 | 1 |
| 10 | 0 | 1 | 6 | 12 | 16 | 17 | 13 | 10 | 9 | 9 | 10 | 1 |
| 11 | 0 | 1 | 6 | 14 | 19 | 21 | 18 | 14 | 11 | 10 | 10 | 11 |

**\*A Gray code for partitions.** When partitions are generated in part-count form $c_1 \dots c_n$ as in exercise 5, at most four of the $c_j$ values change at each step. But we might prefer to minimize the changes to the individual parts, generating partitions in such a way that the successor of $a_1 a_2 \dots$ is always obtained by simply setting $a_j \leftarrow a_j + 1$ and $a_k \leftarrow a_k - 1$ for some $j$ and $k$, as in the "revolving door" algorithms of Section 7.2.1.3. It turns out that this is always possible; in fact, there is a unique way to do it when $n = 6$:

$$111111,\ 21111,\ 3111,\ 2211,\ 222,\ 321,\ 33,\ 42,\ 411,\ 51,\ 6. \tag{59}$$

And in general, the $\left|\begin{smallmatrix} m+n \\ m \end{smallmatrix}\right|$ partitions of $n$ into at most $m$ parts can always be generated by a suitable Gray path.

Notice that $\alpha \to \beta$ is an allowable transition from one partition to another if and only if we get the Ferrers diagram for $\beta$ by moving just one dot in the Ferrers diagram for $\alpha$. Therefore $\alpha^T \to \beta^T$ is also an allowable transition. It follows that every Gray code for partitions into at most $m$ parts corresponds to a Gray code for partitions into parts that do not exceed $m$. We shall work with the latter constraint.

The total number of Gray codes for partitions is vast: There are $52$ when $n = 7$, and $652$ when $n = 8$; there are $298{,}896$ when $n = 9$, and $2{,}291{,}100{,}484$ when $n = 10$. But no really simple construction is known. The reason is probably that a few partitions have only two neighbors, namely the partitions $d^{n/d}$ when $1 < d < n$ and $d$ is a divisor of $n$. Such partitions must be preceded and followed by $\{(d+1)d^{n/d-2}(d-1),\, d^{n/d-1}(d-1)1\}$, and this requirement seems to rule out any simple recursive approach.

Carla D. Savage [*J. Algorithms* **10** (1989), 577–595] found a way to surmount the difficulties with only a modest amount of complexity. Let

$$\mu(m, n) = \overbrace{m\;\; m\;\; \dots\;\; m}^{\lfloor n/m \rfloor}\;\; (n \bmod m) \tag{60}$$

<!-- [Vol. 4A | Book Page 406 | PDF Page 423] -->
<a id="page-406"></a>

be the lexicographically largest partition of $n$ with parts $\le m$; our goal will be to construct recursively defined Gray paths $L(m, n)$ and $M(m, n)$ from the partition $1^n$ to $\mu(m, n)$, where $L(m, n)$ runs through all partitions whose parts are bounded by $m$ while $M(m, n)$ runs through those partitions and a few more: $M(m, n)$ also includes partitions whose largest part is $m + 1$, provided that the other parts are all strictly less than $m$. For example, $L(3, 8)$ is $11111111$, $2111111$, $311111$, $221111$, $22211$, $2222$, $3221$, $32111$, $3311$, $332$, while $M(3, 8)$ is

$$\begin{gathered}
11111111,\ 2111111,\ 221111,\ 22211,\ 2222,\ 3221, \\
3311,\ 32111,\ 311111,\ 41111,\ 4211,\ 422,\ 332;
\end{gathered} \tag{61}$$

the additional partitions starting with $4$ will give us "wiggle room" in other parts of the recursion. We will define $L(m, n)$ for all $n \ge 0$, but $M(m, n)$ only for $n > 2m$.

The following construction, illustrated for $m = 5$ to simplify the notation, *almost* works:

$$L(5) = \left\{\begin{array}{l} L(3) \\ 4L(\infty)^R \\ 5L(\infty) \end{array}\right\} \text{ if } n \le 7; \quad \left\{\begin{array}{l} L(3) \\ 4L(2)^R \\ 5L(2) \\ 4\,3\,1 \\ 4\,4 \\ 5\,3 \end{array}\right\} \text{ if } n = 8; \quad \left\{\begin{array}{l} M(4) \\ 5\,4L(4)^R \\ 5\,5L(5) \end{array}\right\} \text{ if } n \ge 9; \tag{62}$$

$$M(5) = \left\{\begin{array}{l} L(4) \\ 5L(4)^R \\ 6L(3) \\ 6\,4L(\infty)^R \\ 5\,5L(\infty) \end{array}\right\} \text{ if } 11 \le n \le 13; \qquad \left\{\begin{array}{l} L(4) \\ 5M(4)^R \\ 6L(4) \\ 5\,5\,4L(4)^R \\ 5\,5\,5L(5) \end{array}\right\} \text{ if } n \ge 14. \tag{63}$$

Here the parameter $n$ in $L(m, n)$ and $M(m, n)$ has been omitted because it can be deduced from the context; each $L$ or $M$ is supposed to generate partitions of whatever amount remains after previous parts have been subtracted. Thus, for example, (63) specifies that

$$M(5, 14) = L(4, 14),\; 5M(4, 9)^R,\; 6L(4, 8),\; 5\,5\,4L(4, 0)^R,\; 5\,5\,5L(5, -1);$$

the sequence $L(5, -1)$ is actually empty, and $L(4, 0)$ is the empty string, so the final partition of $M(5, 14)$ is $5\,5\,4 = \mu(5, 14)$ as it should be. The notation $L(\infty)$ stands for $L(\infty, n) = L(n, n)$, the Gray path of all partitions of $n$, starting with $1^n$ and ending with $n^1$.

In general, $L(m)$ and $M(m)$ are defined for all $m \ge 3$ by essentially the same rules, if we replace the digits $2$, $3$, $4$, $5$, and $6$ in (62) and (63) by $m - 3$, $m - 2$, $m - 1$, $m$, and $m + 1$, respectively. The ranges $n \le 7$, $n = 8$, $n \ge 9$ become $n \le 2m - 3$, $n = 2m - 2$, $n \ge 2m - 1$; the ranges $11 \le n \le 13$ and $n \ge 14$ become $2m + 1 \le n \le 3m - 2$ and $n \ge 3m - 1$. The sequences $L(0)$, $L(1)$, $L(2)$ have obvious definitions because the paths are unique when $m \le 2$. The sequence $M(2)$ is $1^n$, $21^{n-2}$, $31^{n-3}$, $221^{n-4}$, $2221^{n-6}$, $\dots$, $\mu(2, n)$ for $n \ge 5$.

<!-- [Vol. 4A | Book Page 407 | PDF Page 424] -->
<a id="page-407"></a>

**Theorem S.** *Gray paths $L'(m, n)$ for $m, n \ge 0$ and $M'(m, n)$ for $n \ge 2m + 1 \ge 5$ exist for all partitions with the properties described above, except in the case $L'(4, 6)$. Furthermore, $L'$ and $M'$ obey the mutual recursions (62) and (63) except in a few cases.*

*Proof.* We noted above that (62) and (63) *almost* work; the reader may verify that the only glitch occurs in the case $L(4, 6)$, when (62) gives

$$\begin{aligned}
L(4, 6) &= L(2, 6),\; 3L(1, 3)^R,\; 4L(1, 2),\; 321,\; 33,\; 42 \\
&= 111111,\; 21111,\; 2211,\; 222,\; 3111,\; 411,\; 321,\; 33,\; 42.
\end{aligned} \tag{64}$$

If $m > 4$, we're OK because the transition from the end of $L(m-2, 2m-2)$ to the beginning of $(m-1)L(m-3, m-1)^R$ is from $(m-2)(m-2)2$ to $(m-1)(m-3)2$. There is no satisfactory path $L(4, 6)$, because all Gray codes through those nine partitions must end with either $411$, $33$, $3111$, $222$, or $2211$.

In order to neutralize this anomaly we need to patch the definitions of $L(m, n)$ and $M(m, n)$ at eight places where the "buggy subroutine" $L(4, 6)$ is invoked. One simple way is to make the following definitions:

$$\begin{aligned}
L'(4, 6) &= 111111,\ 21111,\ 3111,\ 411,\ 321,\ 33,\ 42; \\
L'(3, 5) &= 11111,\ 2111,\ 221,\ 311,\ 32.
\end{aligned} \tag{65}$$

Thus, we omit $222$ and $2211$ from $L(4, 6)$; we also reprogram $L(3, 5)$ so that $2111$ is adjacent to $221$. Then exercise 60 shows that it is always easy to "splice in" the two partitions that are missing from $L(4, 6)$. $\blacksquare$

### EXERCISES

- **► 1.** [*M21*] Give formulas for the total number of possibilities in each problem of The Twelvefold Way. For example, the number of $n$-tuples of $m$ things is $m^n$. (Use the notation (38) when appropriate, and be careful to make your formulas correct even when $m = 0$ or $n = 0$.)
- **► 2.** [*20*] Show that a small change to step H1 yields an algorithm that will generate all partitions of $n$ into *at most* $m$ parts.
- **3.** [*M17*] A partition $a_1 + \cdots + a_m$ of $n$ into $m$ parts $a_1 \ge \cdots \ge a_m$ is *optimally balanced* if $|a_i - a_j| \le 1$ for $1 \le i, j \le m$. Prove that there is exactly one such partition, whenever $n \ge m \ge 1$, and give a simple formula that expresses the $j$th part $a_j$ as a function of $j$, $m$, and $n$.
- **4.** [*M22*] (Gideon Ehrlich, 1974.) What is the lexicographically smallest partition of $n$ in which all parts are $\ge r$? For example, when $n = 19$ and $r = 5$ the answer is $766$.
- **► 5.** [*23*] Design an algorithm that generates all partitions of $n$ in the part-count form $c_1 \dots c_n$ of (8). Generate them in colex order, namely in the lexicographic order of $c_n \dots c_1$, which is equivalent to lexicographic order of the corresponding partitions $a_1 a_2 \dots$. For efficiency, maintain also a table of links $l_0 l_1 \dots l_n$ so that, if the distinct values of $k$ for which $c_k > 0$ are $k_1 < \cdots < k_t$, we have

$$l_0 = k_1, \quad l_{k_1} = k_2, \quad \dots, \quad l_{k_{t-1}} = k_t, \quad l_{k_t} = 0.$$

(Thus the partition $331$ would be represented by $c_1 \dots c_7 = 1020000$, $l_0 = 1$, $l_1 = 3$, and $l_3 = 0$; the other links $l_2$, $l_4$, $l_5$, $l_6$, $l_7$ can be set to any convenient values.)

<!-- [Vol. 4A | Book Page 408 | PDF Page 425] -->
<a id="page-408"></a>

- **6.** [*20*] Design an algorithm to compute $b_1 b_2 \dots = (a_1 a_2 \dots)^T$, given $a_1 a_2 \dots$.
- **7.** [*M20*] Suppose $a_1 \dots a_n$ and $a'_1 \dots a'_n$ are partitions of $n$ with $a_1 \ge \cdots \ge a_n \ge 0$ and $a'_1 \ge \cdots \ge a'_n \ge 0$, and let their respective conjugates be $b_1 \dots b_n = (a_1 \dots a_n)^T$, $b'_1 \dots b'_n = (a'_1 \dots a'_n)^T$. Show that $b_1 \dots b_n < b'_1 \dots b'_n$ if and only if $a_n \dots a_1 < a'_n \dots a'_1$.
- **8.** [*15*] When $(p_1 \dots p_t, q_1 \dots q_t)$ yields the rim representation of a partition $a_1 a_2 \dots$ as in (15) and (16), what's the rim representation of the conjugate partition $(a_1 a_2 \dots)^T$?
- **9.** [*22*] If $a_1 a_2 \dots a_m$ and $b_1 b_2 \dots b_m = (a_1 a_2 \dots a_m)^T$ are conjugate partitions, show that the multisets $\{a_1 + 1, a_2 + 2, \dots, a_m + m\}$ and $\{b_1 + 1, b_2 + 2, \dots, b_m + m\}$ are equal.
- **10.** [*21*] Two simple kinds of binary trees are sometimes helpful for reasoning about partitions: (a) a tree that includes all partitions of all integers, and (b) a tree that includes all partitions of a given integer $n$, illustrated here for $n = 8$:

![Exercise 10 binary trees for partitions](../../assets/vol4a/ex_07_2_1_4_10_trees.png)

Deduce the general rules underlying these constructions. What order of tree traversal corresponds to lexicographic order of the partitions?

- **11.** [*M22*] How many ways are there to pay one euro, using coins worth $1$, $2$, $5$, $10$, $20$, $50$, and/or $100$ cents? What if you are allowed to use at most two of each coin?
- **► 12.** [*M21*] (L. Euler, 1750.) Use generating functions to prove that the number of ways to partition $n$ into *distinct* parts is the number of ways to partition $n$ into *odd* parts. For example, $5 = 4 + 1 = 3 + 2$; $5 = 3 + 1 + 1 = 1 + 1 + 1 + 1 + 1$.
  [*Note:* The next two exercises use combinatorial techniques to prove extensions of this famous theorem.]
- **► 13.** [*M23*] (F. Franklin, 1882.) Find a one-to-one correspondence $\alpha \leftrightarrow \beta$ between partitions of $n$ such that $\alpha$ has exactly $k$ parts repeated more than once if and only if $\beta$ has exactly $k$ even parts. (For example, the partition $64421111$ has two repeated parts $\{4, 1\}$ and three even parts $\{6, 4, 2\}$. The case $k = 0$ corresponds to Euler's result.)
- **► 14.** [*M28*] (J. J. Sylvester, 1882.) Find a one-to-one correspondence between partitions of $n$ into distinct parts $a_1 > a_2 > \cdots > a_m$ that have exactly $k$ "gaps" where $a_j > a_{j+1} + 1$, and partitions of $n$ into odd parts that have exactly $k + 1$ different values. (For example, when $k = 0$ this construction proves that the number of ways to write $n$ as a sum of consecutive integers is the number of odd divisors of $n$.)
- **15.** [*M20*] (J. J. Sylvester.) Find a generating function for the number of partitions that are *self-conjugate* (namely, partitions such that $\alpha = \alpha^T$).
- **16.** [*M21*] Find a formula for $\sum_{m, n} p(k, m, n) w^m z^n$, where $p(k, m, n)$ is the number of partitions of $n$ that have $m$ parts and trace $k$. Sum it on $k$ to obtain a nontrivial identity.

<!-- [Vol. 4A | Book Page 409 | PDF Page 426] -->
<a id="page-409"></a>

- **17.** [*M26*] A *joint partition* of $n$ is a pair of sequences $(a_1, \dots, a_r;\; b_1, \dots, b_s)$ of positive integers for which we have

$$a_1 \ge \cdots \ge a_r, \quad b_1 > \cdots > b_s, \quad\text{and}\quad a_1 + \cdots + a_r + b_1 + \cdots + b_s = n.$$

Thus it is an ordinary partition if $s = 0$, and a partition into distinct parts if $r = 0$.
  - a) Find a simple formula for the generating function $\sum u^{r+s} v^s z^n$, summed over all joint partitions of $n$ with $r$ ordinary parts $a_i$ and $s$ distinct parts $b_j$.
  - b) Similarly, find a simple formula for $\sum v^s z^n$ when the sum is over all joint partitions that have exactly $r + s = t$ total parts, given the value of $t$. For example, the answer when $t = 2$ is $(1 + v)(1 + vz)z^2 / \bigl((1 - z)(1 - z^2)\bigr)$.
  - c) What identity do you deduce?
- **► 18.** [*M23*] (Doron Zeilberger.) Show that there is a one-to-one correspondence between pairs of integer sequences $(a_1, a_2, \dots, a_r;\; b_1, b_2, \dots, b_s)$ such that

$$a_1 \ge a_2 \ge \cdots \ge a_r, \qquad b_1 > b_2 > \cdots > b_s,$$

and pairs of integer sequences $(c_1, c_2, \dots, c_{r+s};\; d_1, d_2, \dots, d_{r+s})$ such that

$$c_1 \ge c_2 \ge \cdots \ge c_{r+s}, \qquad d_j \in \{0, 1\} \quad \text{for } 1 \le j \le r + s,$$

related by the multiset equations

$$\{a_1, a_2, \dots, a_r\} = \{c_j \mid d_j = 0\} \quad\text{and}\quad \{b_1, b_2, \dots, b_s\} = \{c_j + r + s - j \mid d_j = 1\}.$$

Consequently we obtain the interesting identity

$$\sum_{\substack{a_1 \ge \cdots \ge a_r > 0,\, r \ge 0 \\ b_1 > \cdots > b_s > 0,\, s \ge 0}} u^{r+s} v^s z^{a_1 + \cdots + a_r + b_1 + \cdots + b_s} = \sum_{\substack{c_1 \ge \cdots \ge c_t > 0,\, t \ge 0 \\ d_1, \dots, d_t \in \{0, 1\}}} u^t v^{d_1 + \cdots + d_t} z^{c_1 + \cdots + c_t + (t-1)d_1 + \cdots + d_{t-1}}.$$

- **19.** [*M22*] (E. Heine, 1847.) Prove the four-parameter identity

$$\prod_{m=1}^\infty \frac{(1 - wxz^m)(1 - wyz^m)}{(1 - wz^m)(1 - wxyz^m)} = \sum_{k=0}^\infty \frac{w^k (x - 1)(x - z)\dots(x - z^{k-1})(y - 1)(y - z)\dots(y - z^{k-1})z^k}{(1 - z)(1 - z^2)\dots(1 - z^k)(1 - wz)(1 - wz^2)\dots(1 - wz^k)}.$$

*Hint:* Carry out the sum over either $k$ or $l$ in the formula

$$\sum_{k, l \ge 0} u^k v^l z^{kl} \frac{(z - az)(z - az^2)\dots(z - az^k)}{(1 - z)(1 - z^2)\dots(1 - z^k)} \frac{(z - bz)(z - bz^2)\dots(z - bz^l)}{(1 - z)(1 - z^2)\dots(1 - z^l)}$$

and consider the simplifications that occur when $b = auz$.

- **► 20.** [*M21*] Approximately how long does it take to compute a table of the partition numbers $p(n)$ for $1 \le n \le N$, using Euler's recurrence (20)?
- **21.** [*M21*] (L. Euler.) Let $q(n)$ be the number of partitions of $n$ into distinct parts. What is a good way to compute $q(n)$ if you already know the values of $p(1)$, $\dots$, $p(n)$?
- **22.** [*HM21*] (L. Euler.) Let $\sigma(n)$ be the sum of all positive divisors of the positive integer $n$. Thus, $\sigma(n) = n + 1$ when $n$ is prime, and $\sigma(n)$ can be significantly larger than $n$ when $n$ is highly composite. Prove that, in spite of this rather chaotic behavior, $\sigma(n)$ satisfies almost the same recurrence (20) as the partition numbers:

$$\sigma(n) = \sigma(n - 1) + \sigma(n - 2) - \sigma(n - 5) - \sigma(n - 7) + \sigma(n - 12) + \sigma(n - 15) - \cdots$$

for $n \ge 1$, except that when a term on the right is '$\sigma(0)$' the value '$n$' is used instead. For example, $\sigma(11) = 1 + 11 = \sigma(10) + \sigma(9) - \sigma(6) - \sigma(4) = 18 + 13 - 12 - 7$; $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = \sigma(11) + \sigma(10) - \sigma(7) - \sigma(5) + 12 = 12 + 18 - 8 - 6 + 12$.

<!-- [Vol. 4A | Book Page 410 | PDF Page 427] -->
<a id="page-410"></a>

- **23.** [*HM25*] Use Jacobi's triple product identity (19) to prove another formula that he discovered:

$$\prod_{k=1}^\infty (1 - z^k)^3 = 1 - 3z + 5z^3 - 7z^6 + 9z^{10} - \cdots = \sum_{n=0}^\infty (-1)^n (2n + 1) z^{\binom{n+1}{2}}.$$

- **24.** [*M26*] (S. Ramanujan, 1919.) Let $A(z) = \prod_{k=1}^\infty (1 - z^k)^4$.
  - a) Prove that $[z^n]\,A(z)$ is a multiple of $5$ when $n \bmod 5 = 4$.
  - b) Prove that $[z^n]\,A(z)B(z)^5$ has the same property, if $B$ is any power series with integer coefficients.
  - c) Therefore $p(n)$ is a multiple of $5$ when $n \bmod 5 = 4$.
- **25.** [*HM27*] Improve on (22) by using (a) Euler's summation formula and (b) Mellin transforms to estimate $\ln P(e^{-t})$. *Hint:* The dilogarithm function $\operatorname{Li}_2(x) = x/1^2 + x^2/2^2 + x^3/3^2 + \cdots$ satisfies $\operatorname{Li}_2(x) + \operatorname{Li}_2(1 - x) = \zeta(2) - (\ln x)\ln(1 - x)$.
- **26.** [*HM22*] In exercises 5.2.2–44 and 5.2.2–51 we studied two ways to prove that

$$\sum_{k=1}^\infty e^{-k^2/n} = \frac{1}{2}(\sqrt{\pi n} - 1) + O(n^{-M}) \qquad \text{for all } M > 0.$$

Show that Poisson's summation formula gives a much stronger result.

- **27.** [*HM21*] Prove (28) and complete the calculations leading to Theorem D.
- **28.** [*HM42*] (D. H. Lehmer.) Show that the Hardy–Ramanujan–Rademacher coefficients $A_k(n)$ defined in (34) have the following remarkable properties:
  - a) If $k$ is odd, then $A_{2k}\bigl(km + 4n + (k^2 - 1)/8\bigr) = A_2(m) A_k(n)$.
  - b) If $p$ is prime, $p^e > 2$, and $k \perp 2p$, then

$$A_{p^e k}\bigl(k^2 m + p^{2e} n - (k^2 + p^{2e} - 1)/24\bigr) = (-1)^{[p^e = 4]} A_{p^e}(m) A_k(n).$$

    In this formula $k^2 + p^{2e} - 1$ is a multiple of $24$ if $p$ or $k$ is divisible by $2$ or $3$; otherwise division by $24$ should be done modulo $p^e k$.
  - c) If $p$ is prime, $|A_{p^e}(n)| < 2^{[p > 2]} p^{e/2}$.
  - d) If $p$ is prime, $A_{p^e}(n) \ne 0$ if and only if $1 - 24n$ is a quadratic residue modulo $p$ and either $e = 1$ or $24n \bmod p \ne 1$.
  - e) The probability that $A_k(n) = 0$, when $k$ is divisible by exactly $t$ primes $\ge 5$ and $n$ is a random integer, is approximately $1 - 2^{-t}$.
- **► 29.** [*M16*] Generalizing (41), evaluate the sum $\sum_{a_1 \ge a_2 \ge \cdots \ge a_m \ge 1} z_1^{a_1} z_2^{a_2} \dots z_m^{a_m}$.
- **30.** [*M17*] Find closed forms for the sums

$$\text{(a)}\quad \sum_{k \ge 0} \left| \begin{matrix} n - km \\ m - 1 \end{matrix} \right| \qquad\text{and}\qquad \text{(b)}\quad \sum_{k \ge 0} \left| \begin{matrix} n \\ m - k \end{matrix} \right|$$

(which are finite, because the terms being summed are zero when $k$ is large).

- **31.** [*M24*] (A. De Morgan, 1843.) Show that $\left|\begin{smallmatrix} n \\ 2 \end{smallmatrix}\right| = \lfloor n/2 \rfloor$ and $\left|\begin{smallmatrix} n \\ 3 \end{smallmatrix}\right| = \lfloor (n^2 + 6)/12 \rfloor$; find a similar formula for $\left|\begin{smallmatrix} n \\ 4 \end{smallmatrix}\right|$.
- **32.** [*M15*] Prove that $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right| \le p(n - m)$ for all $m, n \ge 0$. When does equality hold?
- **33.** [*HM20*] Use the fact that there are exactly $\binom{n-1}{m-1}$ *compositions* of $n$ into $m$ parts, Eq. 7.2.1.3–(9), to prove a lower bound on $\left|\begin{smallmatrix} n \\ m \end{smallmatrix}\right|$. Then set $m = \lfloor\sqrt{n}\,\rfloor$ to obtain an elementary lower bound on $p(n)$.

<!-- [Vol. 4A | Book Page 411 | PDF Page 428] -->
<a id="page-411"></a>

- **► 34.** [*HM21*] Show that $\left|\begin{smallmatrix} n - m(m-1)/2 \\ m \end{smallmatrix}\right|$ is the number of partitions of $n$ into $m$ distinct parts. Consequently

$$\left| \begin{matrix} n \\ m \end{matrix} \right| = \frac{n^{m-1}}{m!\,(m - 1)!} \left(1 + O\!\left(\frac{m^3}{n}\right)\right) \qquad \text{when } m \le n^{1/3}.$$

- **35.** [*HM21*] In the Erdös–Lehner probability distribution (43), what value of $x$ is (a) most probable? (b) the median? (c) the mean? (d) What is the standard deviation?
- **36.** [*HM24*] Prove the key estimate (47) that is needed in Theorem E.
- **37.** [*M22*] Prove the inclusion-exclusion bracketing lemma (48), by analyzing how many times a partition that has exactly $q$ different parts exceeding $m$ is counted in the $r$th partial sum.
- **38.** [*M20*] Given positive integers $l$ and $m$, what generating function enumerates partitions that have exactly $m$ parts, and largest part $l$? (See Eq. (51).)
- **39.** [*M20*] (A. Cauchy.) Continuing exercise 38, what is the generating function for the number of partitions into $m$ parts, all *distinct* and less than $l$?
- **► 40.** [*M25*] (F. Franklin.) Generalizing Theorem C, show that, for $0 \le k \le m$,

$$[z^n] \frac{(1 - z^{l+1})\dots(1 - z^{l+k})}{(1 - z)(1 - z^2)\dots(1 - z^m)}$$

is the number of partitions $a_1 a_2 \dots$ of $n$ into $m$ or fewer parts with the property that $a_1 \le a_{k+1} + l$.

- **41.** [*HM42*] Extend the Hardy–Ramanujan–Rademacher formula (32) to obtain a convergent series for partitions of $n$ into at most $m$ parts, with no part exceeding $l$.
- **42.** [*HM42*] Find the limiting shape, analogous to (49), for random partitions of $n$ into at most $\theta\sqrt{n}$ parts, with no part exceeding $\varphi\sqrt{n}$, assuming that $\theta\varphi > 1$.
- **43.** [*M18*] Given $n$ and $k$, how many partitions of $n$ have $a_1 > a_2 > \cdots > a_k$?
- **► 44.** [*M22*] How many partitions of $n$ have their two smallest parts equal?
- **45.** [*HM21*] Compute the asymptotic value of $p(n - 1)/p(n)$, with relative error $O(n^{-2})$.
- **46.** [*M20*] In the text's analysis of Algorithm P, which is larger, $T'_2(n)$ or $T''_2(n)$?
- **► 47.** [*HM22*] (A. Nijenhuis and H. S. Wilf, 1975.) The following simple algorithm, based on a table of the partition numbers $p(0)$, $p(1)$, $\dots$, $p(n)$, generates a random partition of $n$ using the part-count representation $c_1 \dots c_n$ of (8). Prove that it produces each partition with equal probability.
  - **N1.** [Initialize.] Set $m \leftarrow n$ and $c_1 \dots c_n \leftarrow 0\dots 0$.
  - **N2.** [Done?] Terminate if $m = 0$.
  - **N3.** [Generate.] Generate a random integer $M$ in the range $0 \le M < mp(m)$.
  - **N4.** [Choose parts.] Set $s \leftarrow 0$. Then for $j = 1$, $2$, $\dots$, and for $k = 1$, $2$, $\dots$, $\lfloor m/j \rfloor$, repeatedly set $s \leftarrow s + kp(m - jk)$ until $s > M$.
  - **N5.** [Update.] Set $c_k \leftarrow c_k + j$, $m \leftarrow m - jk$, and return to N2. $\blacksquare$

*Hint:* Step N4, which is based on the identity

$$\sum_{j=1}^\infty \sum_{k=1}^{\lfloor m/j \rfloor} kp(m - jk) = mp(m),$$

chooses each particular pair of values $(j, k)$ with probability $kp(m - jk)/\bigl(mp(m)\bigr)$.

<!-- [Vol. 4A | Book Page 412 | PDF Page 429] -->
<a id="page-412"></a>

- **48.** [*HM40*] Analyze the running time of the algorithm in the previous exercise.
- **► 49.** [*HM26*] (a) What is the generating function $F(z)$ for the sum of the smallest parts of all partitions of $n$? (The series begins $z + 3z^2 + 5z^3 + 9z^4 + 12z^5 + \cdots$.)
  (b) Find the asymptotic value of $[z^n]\,F(z)$, with relative error $O(n^{-1})$.
- **50.** [*HM33*] Let $c(m) = c_m(2m)$ in the recurrence (56), (57).
  - a) Prove that $c_m(m + k) = m - k + c(k)$ for $0 \le k \le m$.
  - b) Consequently (58) holds for $m \le n \le 2m$, if $c(m) < 3p(m)$ for all $m \ge 0$.
  - c) Show that $c(m) - m$ is the sum of the second-smallest parts of all partitions of $m$.
  - d) Find a one-to-one correspondence between all partitions of $n$ with second-smallest part $k$ and all partitions of numbers $\le n$ with smallest part $k + 1$.
  - e) Describe the generating function $\sum_{m \ge 0} c(m) z^m$.
  - f) Conclude that $c(m) < 3p(m)$ for all $m \ge 0$.
- **51.** [*M46*] Make a detailed analysis of Algorithm H.
- **► 52.** [*M21*] What is the millionth partition generated by Algorithm P when $n = 64$?
  *Hint:* $p(64) = 1741630 = 1000000 + \left|\begin{smallmatrix} 77 \\ 13 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 60 \\ 10 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 47 \\ 8 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 35 \\ 5 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 27 \\ 3 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 22 \\ 2 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 18 \\ 1 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 15 \\ 0 \end{smallmatrix}\right|$.
- **► 53.** [*M21*] What is the millionth partition generated by Algorithm H when $m = 32$ and $n = 100$? *Hint:* $999999 = \left|\begin{smallmatrix} 80 \\ 12 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 66 \\ 11 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 50 \\ 7 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 41 \\ 6 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 33 \\ 5 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 26 \\ 4 \end{smallmatrix}\right| + \left|\begin{smallmatrix} 21 \\ 4 \end{smallmatrix}\right|$.
- **► 54.** [*M30*] Let $\alpha = a_1 a_2 \dots$ and $\beta = b_1 b_2 \dots$ be partitions of $n$. We say that $\alpha$ *majorizes* $\beta$, written $\alpha \succeq \beta$ or $\beta \preceq \alpha$, if $a_1 + \cdots + a_k \ge b_1 + \cdots + b_k$ for all $k \ge 0$.
  - a) True or false: $\alpha \succeq \beta$ implies $\alpha \ge \beta$ (lexicographically).
  - b) True or false: $\alpha \succeq \beta$ implies $\beta^T \succeq \alpha^T$.
  - c) Show that any two partitions of $n$ have a greatest lower bound $\alpha \land \beta$ such that $\alpha \succeq \gamma$ and $\beta \succeq \gamma$ if and only if $\alpha \land \beta \succeq \gamma$. Explain how to compute $\alpha \land \beta$.
  - d) Similarly, explain how to compute a least upper bound $\alpha \lor \beta$ such that $\gamma \succeq \alpha$ and $\gamma \succeq \beta$ if and only if $\gamma \succeq \alpha \lor \beta$.
  - e) If $\alpha$ has $l$ parts and $\beta$ has $m$ parts, how many parts do $\alpha \land \beta$ and $\alpha \lor \beta$ have?
  - f) True or false: If $\alpha$ has distinct parts and $\beta$ has distinct parts, then so do $\alpha \land \beta$ and $\alpha \lor \beta$.
- **► 55.** [*M37*] Continuing the previous exercise, say that $\alpha$ *covers* $\beta$ if $\alpha \succeq \beta$ and $\alpha \ne \beta$, and if $\alpha \succeq \gamma \succeq \beta$ implies that $\gamma = \alpha$ or $\gamma = \beta$. For example, Fig. 52 illustrates the covering relations between partitions of the number $12$.
  - a) Let us write $\alpha \mathrel{\blacktriangleright\!\!\!-} \beta$ if $\alpha = a_1 a_2 \dots$ and $\beta = b_1 b_2 \dots$ are partitions for which $b_k = a_k - [k = l] + [k = l + 1]$ for all $k \ge 1$ and some $l \ge 1$. Prove that $\alpha$ covers $\beta$ if and only if $\alpha \mathrel{\blacktriangleright\!\!\!-} \beta$ or $\beta^T \mathrel{\blacktriangleright\!\!\!-} \alpha^T$.
  - b) Show that there is an easy way to tell if $\alpha$ covers $\beta$ by looking at the rim representations of $\alpha$ and $\beta$.
  - c) Let $n = \binom{n_2}{2} + \binom{n_1}{1}$ where $n_2 > n_1 \ge 0$ and $n_2 > 2$. Show that no partition of $n$ covers more than $n_2 - 2$ partitions.
  - d) Say that the partition $\mu$ is *minimal* if there is no partition $\lambda$ with $\mu \mathrel{\blacktriangleright\!\!\!-} \lambda$. Prove that $\mu$ is minimal if and only if $\mu^T$ has distinct parts.
  - e) Suppose $\alpha = \alpha_0 \mathrel{\blacktriangleright\!\!\!-} \alpha_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \alpha_k$ and $\alpha = \alpha'_0 \mathrel{\blacktriangleright\!\!\!-} \alpha'_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \alpha'_{k'}$, where $\alpha_k$ and $\alpha'_{k'}$ are minimal partitions. Prove that $k = k'$ and $\alpha_k = \alpha'_{k'}$.
  - f) Explain how to compute the lexicographically smallest partition into distinct parts that majorizes a given partition $\alpha$.
  - g) Describe $\lambda_n$, the lexicographically smallest partition of $n$ into distinct parts. What is the length of all paths $n^1 = \alpha_0 \mathrel{\blacktriangleright\!\!\!-} \alpha_1 \mathrel{\blacktriangleright\!\!\!-} \cdots \mathrel{\blacktriangleright\!\!\!-} \lambda_n^T$?

<!-- [Vol. 4A | Book Page 413 | PDF Page 430] -->
<a id="page-413"></a>

![Fig. 52. The majorization lattice for partitions of 12. (See exercises 54–58.)](../../assets/vol4a/fig_07_52_majorization_lattice.png)

**Fig. 52.** The majorization lattice for partitions of $12$. (See exercises 54–58.)

  - h) What are the lengths of the longest and shortest paths of the form $n^1 = \alpha_0$, $\alpha_1$, $\dots$, $\alpha_l = 1^n$, where $\alpha_j$ covers $\alpha_{j+1}$ for $0 \le j < l$?
- **► 56.** [*M32*] Design an algorithm to generate all partitions $\alpha$ such that $\lambda \preceq \alpha \preceq \mu$, given partitions $\lambda$ and $\mu$ with $\lambda \preceq \mu$.
  *Note:* Such an algorithm has numerous applications. For example, to generate all partitions that have $m$ parts and no part exceeding $l$, we can let $\lambda$ be the smallest such partition, namely $\lceil n/m \rceil \dots \lfloor n/m \rfloor$ as in exercise 3, and let $\mu$ be the largest, namely $\bigl((n - m + 1)1^{m-1}\bigr) \land \bigl(l^{\lfloor n/l \rfloor}(n \bmod l)\bigr)$. Similarly, according to a well-known theorem of H. G. Landau [*Bull. Math. Biophysics* **15** (1953), 143–148], the partitions of $\binom{m}{2}$ such that

$$\left\lfloor \frac{m}{2} \right\rfloor^{\lfloor m/2 \rfloor} \left\lfloor \frac{m - 1}{2} \right\rfloor^{\lceil m/2 \rceil} \preceq \alpha \preceq (m - 1)(m - 2)\dots 2\,1$$

are the possible "score vectors" of a round-robin tournament, namely the partitions $a_1 \dots a_m$ such that the $j$th strongest player wins $a_j$ games.

<!-- [Vol. 4A | Book Page 414 | PDF Page 431] -->
<a id="page-414"></a>

- **57.** [*M22*] Suppose a matrix $(a_{ij})$ of $0\text{s}$ and $1\text{s}$ has row sums $r_i = \sum_j a_{ij}$ and column sums $c_j = \sum_i a_{ij}$. By permuting rows and columns we can assume that $r_1 \ge r_2 \ge \cdots$ and $c_1 \ge c_2 \ge \cdots$. Then $\lambda = r_1 r_2 \dots$ and $\mu = c_1 c_2 \dots$ are partitions of $n = \sum_{i, j} a_{ij}$. Prove that such a matrix exists if and only if $\lambda \preceq \mu^T$.
- **58.** [*M23*] (*Symmetrical means.*) Let $\alpha = a_1 \dots a_m$ and $\beta = b_1 \dots b_m$ be partitions of $n$. Prove that the inequality

$$\frac{1}{m!} \sum x_{p_1}^{a_1} \dots x_{p_m}^{a_m} \ge \frac{1}{m!} \sum x_{p_1}^{b_1} \dots x_{p_m}^{b_m}$$

holds for all nonnegative values of the variables $(x_1, \dots, x_m)$, where the sums range over all $m!$ permutations of $\{1, \dots, m\}$, if and only if $\alpha \succeq \beta$. (For example, this inequality reduces to $(y_1 + \cdots + y_n)/n \ge (y_1 \dots y_n)^{1/n}$ in the special case $m = n$, $\alpha = n0\dots 0$, $\beta = 11\dots 1$, $x_j = y_j^{1/n}$.)

- **59.** [*M22*] The Gray path (59) is symmetrical in the sense that the reversed sequence $6$, $51$, $\dots$, $111111$ is the same as the conjugate sequence $(111111)^T$, $(21111)^T$, $\dots$, $(6)^T$. Find all Gray paths $\alpha_1$, $\dots$, $\alpha_{p(n)}$ that are symmetrical in this way.
- **60.** [*23*] Complete the proof of Theorem S by modifying the definitions of $L(m, n)$ and $M(m, n)$ in all places where $L(4, 6)$ is called in (62) and (63).
- **61.** [*26*] Implement a partition-generation scheme based on Theorem S, always specifying the two parts that have changed between visits.
- **62.** [*46*] Prove or disprove: For all sufficiently large integers $n$ and $3 \le m < n$ such that $n \bmod m \ne 0$, and for all partitions $\alpha$ of $n$ with $a_1 \le m$, there is a Gray path for all partitions with parts $\le m$, beginning at $1^n$ and ending at $\alpha$, unless $\alpha = 1^n$ or $\alpha = 21^{n-2}$.
- **63.** [*47*] For which partitions $\lambda$ and $\mu$ is there a Gray code through all partitions $\alpha$ such that $\lambda \preceq \alpha \preceq \mu$?
- **► 64.** [*32*] (*Binary partitions.*) Design a loopless algorithm that visits all partitions of $n$ into powers of $2$, where each step replaces $2^k + 2^k$ by $2^{k+1}$ or vice versa.
- **65.** [*23*] It is well known that every commutative group of $m$ elements can be represented as a discrete torus $T(m_1, \dots, m_n)$ with the addition operation of 7.2.1.3–(66), where $m = m_1 \dots m_n$ and $m_j$ is a multiple of $m_{j+1}$ for $1 \le j < n$. For example, when $m = 360 = 2^3 \cdot 3^2 \cdot 5^1$ there are six such groups, corresponding to the factorizations $(m_1, m_2, m_3) = (30, 6, 2)$, $(60, 6, 1)$, $(90, 2, 2)$, $(120, 3, 1)$, $(180, 2, 1)$, and $(360, 1, 1)$.
  Explain how to generate all such factorizations systematically with an algorithm that changes exactly two of the factors $m_j$ at each step.
- **► 66.** [*M25*] (*$P$-partitions.*) Instead of insisting that $a_1 \ge a_2 \ge \cdots$, suppose we want to consider all nonnegative compositions of $n$ that satisfy a given *partial* order. For example, P. A. MacMahon observed that all solutions to the "up-down" inequalities $a_4 \le a_2 \ge a_3 \le a_1$ can be divided into five nonoverlapping types:

$$\begin{gathered}
a_1 \ge a_2 \ge a_3 \ge a_4; \qquad a_1 \ge a_2 \ge a_4 > a_3; \\
a_2 > a_1 \ge a_3 \ge a_4; \qquad a_2 > a_1 \ge a_4 > a_3; \qquad a_2 \ge a_4 > a_1 \ge a_3.
\end{gathered}$$

Each of these types is easily enumerated since, for example, $a_2 > a_1 \ge a_4 > a_3$ is equivalent to $a_2 - 2 \ge a_1 - 1 \ge a_4 - 1 \ge a_3$; the number of solutions with $a_3 \ge 0$ and $a_1 + a_2 + a_3 + a_4 = n$ is the number of partitions of $n - 1 - 2 - 0 - 1$ into at most four parts.
  Explain how to solve a general problem of this kind: Given any partial order relation $\prec$ on $m$ elements, consider all $m$-tuples $a_1 \dots a_m$ with the property that $a_j \ge a_k$

<!-- [Vol. 4A | Book Page 415 | PDF Page 432] -->
<a id="page-415"></a>

when $j \prec k$. Assuming that the subscripts have been chosen so that $j \prec k$ implies $j \le k$, show that all of the desired $m$-tuples fall into exactly $N$ classes, one for each of the outputs of the topological sorting algorithm 7.2.1.2V. What is the generating function for all such $a_1 \dots a_m$ that are nonnegative and sum to $n$? How could you generate them all?

- **67.** [*M25*] (P. A. MacMahon, 1886.) A *perfect partition* of $n$ is a multiset that has exactly $n + 1$ submultisets, and these multisets are partitions of the integers $0$, $1$, $\dots$, $n$. For example, the multisets $\{1, 1, 1, 1, 1\}$, $\{2, 2, 1\}$, and $\{3, 1, 1\}$ are perfect partitions of $5$.
  Explain how to construct the perfect partitions of $n$ that have fewest elements.
- **68.** [*M23*] What partition of $n$ into $m$ parts has the largest product $a_1 \dots a_m$, when (a) $m$ is given; (b) $m$ is arbitrary?
- **69.** [*M30*] Find all $n < 10^9$ such that the equation $x_1 + x_2 + \cdots + x_n = x_1 x_2 \dots x_n$ has only one solution in positive integers $x_1 \ge x_2 \ge \cdots \ge x_n$. (There is, for example, only one solution when $n = 2$, $3$, or $4$; but $5 + 2 + 1 + 1 + 1 = 5 \cdot 2 \cdot 1 \cdot 1 \cdot 1$ and $3 + 3 + 1 + 1 + 1 = 3 \cdot 3 \cdot 1 \cdot 1 \cdot 1$ and $2 + 2 + 2 + 1 + 1 = 2 \cdot 2 \cdot 2 \cdot 1 \cdot 1$.)
- **70.** [*M30*] ("Bulgarian solitaire.") Take $n$ cards and divide them arbitrarily into one or more piles. Then repeatedly remove one card from each pile and form a new pile.
  Show that if $n = 1 + 2 + \cdots + m$, this process always reaches a self-repeating state with piles of sizes $\{m, m - 1, \dots, 1\}$. For example, if $n = 10$ and if we start with piles whose sizes are $\{3, 3, 2, 2\}$, we get the sequence of partitions

$$3322 \to 42211 \to 5311 \to 442 \to 3331 \to 4222 \to 43111 \to 532 \to 4321 \to 4321 \to \cdots.$$

  What cycles of states are possible for other values of $n$?
- **71.** [*M46*] Continuing the previous problem, what is the maximum number of steps that can occur before $n$-card Bulgarian solitaire reaches a cyclic state?
- **72.** [*M30*] How many partitions of $n$ have no predecessor in Bulgarian solitaire?
- **73.** [*M25*] Suppose we write down all partitions of $n$, for example

$$6,\ 51,\ 42,\ 411,\ 33,\ 321,\ 3111,\ 222,\ 2211,\ 21111,\ 111111$$

when $n = 6$, and change each $j$th occurrence of $k$ to $j$ in each one:

$$1,\ 11,\ 11,\ 112,\ 12,\ 111,\ 1123,\ 123,\ 1212,\ 11234,\ 123456.$$

  - a) Prove that this operation yields a permutation of the individual elements.
  - b) How many times does the element $k$ appear altogether?
