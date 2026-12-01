<!-- [Vol. 1 | Book Page 52 | PDF Page 68] -->

### 1.2.6. Binomial Coefficients

The *combinations of $n$ objects taken $k$ at a time* are the possible choices of $k$ different elements from a collection of $n$ objects, disregarding order. The

<!-- [Vol. 1 | Book Page 53 | PDF Page 69] -->

combinations of the five objects $\{a, b, c, d, e\}$ taken three at a time are

$$abc, \quad abd, \quad abe, \quad acd, \quad ace, \quad ade, \quad bcd, \quad bce, \quad bde, \quad cde. \tag{1}$$

It is a simple matter to count the total number of $k$-combinations of $n$ objects: Equation $(2)$ of the previous section told us that there are $n(n - 1)\dots(n - k + 1)$ ways to choose the first $k$ objects for a permutation; and every $k$-combination appears exactly $k!$ times in these arrangements, since each combination appears in all its permutations. Therefore the number of combinations, which we denote by $\binom{n}{k}$, is

$$\binom{n}{k} = \frac{n(n - 1)\dots(n - k + 1)}{k(k - 1)\dots(1)}. \tag{2}$$

For example,

$$\binom{5}{3} = \frac{5 \cdot 4 \cdot 3}{3 \cdot 2 \cdot 1} = 10,$$

which is the number of combinations we found in $(1)$.

The quantity $\binom{n}{k}$, read "$n$ choose $k$," is called a *binomial coefficient*; these numbers have an extraordinary number of applications. They are probably the most important quantities entering into the analysis of algorithms, so the reader is urged to become familiar with them.

Equation $(2)$ may be used to define $\binom{n}{k}$ even when $n$ is not an integer. To be precise, we define the symbol $\binom{r}{k}$ for all real numbers $r$ and all integers $k$ as follows:

$$\begin{aligned}
\binom{r}{k} &= \frac{r(r - 1)\dots(r - k + 1)}{k(k - 1)\dots(1)} = \frac{r^{\underline{k}}}{k!} = \prod_{j=1}^k \frac{r + 1 - j}{j}, && \text{integer } k \ge 0; \\[6pt]
\binom{r}{k} &= 0, && \text{integer } k < 0.
\end{aligned} \tag{3}$$

In particular cases we have

$$\binom{r}{0} = 1, \qquad \binom{r}{1} = r, \qquad \binom{r}{2} = \frac{r(r - 1)}{2}. \tag{4}$$

Table 1 gives values of the binomial coefficients for small integer values of $r$ and $k$; the values for $0 \le r \le 4$ should be memorized.

Binomial coefficients have a long and interesting history. Table 1 is called "Pascal's triangle" because it appeared in Blaise Pascal's *Traité du Triangle Arithmétique* in 1653. This treatise was significant because it was one of the first works on probability theory, but Pascal did not invent the binomial coefficients (which were well-known in Europe at that time). Table 1 also appeared in the treatise *Szu-yüan Yü-chien* ("The Precious Mirror of the Four Elements") by the Chinese mathematician Shih-Chieh Chu in 1303, where they were said to be an old invention. The earliest known detailed discussion of binomial coefficients is in a tenth-century commentary, due to Halāyudha, on an ancient Hindu classic, Piṅgala's *Chandaḥ-sūtra*. [See G. Chakravarti, *Bull. Calcutta Math. Soc.* **24** (1932), 79–88.] In about 1150 the Hindu mathematician Bhāskara Āchārya gave

<!-- [Vol. 1 | Book Page 54 | PDF Page 70] -->

**Table 1**
TABLE OF BINOMIAL COEFFICIENTS (PASCAL'S TRIANGLE)

| $r$ | $\binom{r}{0}$ | $\binom{r}{1}$ | $\binom{r}{2}$ | $\binom{r}{3}$ | $\binom{r}{4}$ | $\binom{r}{5}$ | $\binom{r}{6}$ | $\binom{r}{7}$ | $\binom{r}{8}$ | $\binom{r}{9}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $1$ | $2$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $1$ | $3$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $1$ | $4$ | $6$ | $4$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $1$ | $5$ | $10$ | $10$ | $5$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $6$ | $1$ | $6$ | $15$ | $20$ | $15$ | $6$ | $1$ | $0$ | $0$ | $0$ |
| $7$ | $1$ | $7$ | $21$ | $35$ | $35$ | $21$ | $7$ | $1$ | $0$ | $0$ |
| $8$ | $1$ | $8$ | $28$ | $56$ | $70$ | $56$ | $28$ | $8$ | $1$ | $0$ |
| $9$ | $1$ | $9$ | $36$ | $84$ | $126$ | $126$ | $84$ | $36$ | $9$ | $1$ |

a very clear exposition of binomial coefficients in his book *Līlāvatī*, Section 6, Chapter 4. For small values of $k$, they were known much earlier; they appeared in Greek and Roman writings with a geometric interpretation (see Fig. 8). The notation $\binom{r}{k}$ was introduced by Andreas von Ettingshausen in his book *Die combinatorische Analysis* (Vienna: 1826).

![Fig. 8. Geometric interpretation of \binom{n+2}{3}, n = 4.](../../assets/vol1/fig_01_08_binomial_tetrahedron.png)

The reader has probably noticed several interesting patterns in Table 1. Binomial coefficients satisfy literally thousands of identities, and for centuries their amazing properties have been continually explored. In fact, there are so many relations present that when someone finds a new identity, not many people get excited about it any more, except the discoverer. In order to manipulate the formulas that arise in the analysis of algorithms, a facility for handling binomial coefficients is a must, and so an attempt has been made in this section to explain in a simple way how to maneuver with these numbers. Mark Twain once tried to reduce all jokes to a dozen or so primitive kinds (farmer's daughter, mother-in-law, etc.); we will try to condense the thousands of identities into a small set of basic operations with which we can solve nearly every problem involving binomial coefficients that we will meet.

In most applications, both of the numbers $r$ and $k$ that appear in $\binom{r}{k}$ will be integers, and some of the techniques we will describe are applicable only in such cases. Therefore we will be careful to list, at the right of each numbered equation, any restrictions on the variables that appear. For example, Eq. $(3)$ mentions the requirement that $k$ is an integer; there is no restriction on $r$. The identities with fewest restrictions are the most useful.

<!-- [Vol. 1 | Book Page 55 | PDF Page 71] -->

Now let us study the basic techniques for operating on binomial coefficients:

**A. Representation by factorials.** From Eq. $(3)$ we have immediately

$$\binom{n}{k} = \frac{n!}{k!\,(n - k)!}, \qquad \text{integer } n \ge \text{integer } k \ge 0. \tag{5}$$

This allows combinations of factorials to be represented as binomial coefficients and conversely.

**B. Symmetry condition.** From Eqs. $(3)$ and $(5)$, we have

$$\binom{n}{k} = \binom{n}{n - k}, \qquad \text{integer } n \ge 0,\text{ integer } k. \tag{6}$$

This formula holds for all integers $k$. *When $k$ is negative or greater than $n$, the binomial coefficient is zero* (provided that $n$ is a nonnegative integer).

**C. Moving in and out of parentheses.** From the definition $(3)$, we have

$$\binom{r}{k} = \frac{r}{k}\binom{r - 1}{k - 1}, \qquad \text{integer } k \ne 0. \tag{7}$$

This formula is very useful for combining a binomial coefficient with other parts of an expression. By elementary transformation we have the rules

$$k\binom{r}{k} = r\binom{r - 1}{k - 1}, \qquad \frac{1}{r}\binom{r}{k} = \frac{1}{k}\binom{r - 1}{k - 1},$$

the first of which is valid for all integers $k$, and the second when no division by zero has been performed. We also have a similar relation:

$$\binom{r}{k} = \frac{r}{r - k}\binom{r - 1}{k}, \qquad \text{integer } k \ne r. \tag{8}$$

Let us illustrate these transformations, by proving Eq. $(8)$ using Eqs. $(6)$ and $(7)$ alternately:

$$\binom{r}{k} = \binom{r}{r - k} = \frac{r}{r - k}\binom{r - 1}{r - 1 - k} = \frac{r}{r - k}\binom{r - 1}{k}.$$

[*Note:* This derivation is valid only when $r$ is a positive integer $\ne k$, because of the constraints involved in Eqs. $(6)$ and $(7)$; yet Eq. $(8)$ claims to be valid for *arbitrary* $r \ne k$. This can be proved in a simple and important manner: We have verified that

$$r\binom{r - 1}{k} = (r - k)\binom{r}{k}$$

for *infinitely many values of $r$*. Both sides of this equation are *polynomials* in $r$. A nonzero polynomial of degree $n$ can have at most $n$ distinct zeros; so (by subtraction) *if two polynomials of degree $\le n$ agree at $n + 1$ or more different points, the polynomials are identically equal*. This principle may be used to extend the validity of many identities from integers to all real numbers.]

<!-- [Vol. 1 | Book Page 56 | PDF Page 72] -->

**D. Addition formula.** The basic relation

$$\binom{r}{k} = \binom{r - 1}{k} + \binom{r - 1}{k - 1}, \qquad \text{integer } k, \tag{9}$$

is clearly valid in Table 1 (every value is the sum of the two values above and to the left) and we may easily verify it in general from Eq. $(3)$. Alternatively, Eqs. $(7)$ and $(8)$ tell us that

$$r\binom{r - 1}{k} + r\binom{r - 1}{k - 1} = (r - k)\binom{r}{k} + k\binom{r}{k} = r\binom{r}{k}.$$

Equation $(9)$ is often useful in obtaining proofs by induction on $r$, when $r$ is an integer.

**E. Summation formulas.** Repeated application of $(9)$ gives

$$\binom{r}{k} = \binom{r - 1}{k} + \binom{r - 1}{k - 1} = \binom{r - 1}{k} + \binom{r - 2}{k - 1} + \binom{r - 2}{k - 2} = \cdots;$$

or

$$\binom{r}{k} = \binom{r - 1}{k - 1} + \binom{r - 1}{k} = \binom{r - 1}{k - 1} + \binom{r - 2}{k - 1} + \binom{r - 2}{k} = \cdots.$$

Thus we are led to two important summation formulas that can be expressed as follows:

$$\sum_{k=0}^n \binom{r + k}{k} = \binom{r}{0} + \binom{r + 1}{1} + \dots + \binom{r + n}{n} = \binom{r + n + 1}{n}, \qquad \text{integer } n \ge 0. \tag{10}$$

$$\sum_{k=0}^n \binom{k}{m} = \binom{0}{m} + \binom{1}{m} + \dots + \binom{n}{m} = \binom{n + 1}{m + 1}, \qquad \text{integer } m \ge 0,\text{ integer } n \ge 0. \tag{11}$$

Equation $(11)$ can easily be proved by induction on $n$, but it is interesting to see how it can also be derived from Eq. $(10)$ with two applications of Eq. $(6)$:

$$\begin{aligned}
\sum_{0 \le k \le n} \binom{k}{m} &= \sum_{0 \le m + k \le n} \binom{m + k}{m} = \sum_{-m \le k < 0} \binom{m + k}{m} + \sum_{0 \le k \le n - m} \binom{m + k}{k} \\
&= 0 + \binom{m + (n - m) + 1}{n - m} = \binom{n + 1}{m + 1},
\end{aligned}$$

assuming that $n \ge m$. If $n < m$, Eq. $(11)$ is obvious.

Equation $(11)$ occurs very frequently in applications; in fact, we have already derived special cases of it in previous sections. For example, when $m = 1$, we have our old friend, the sum of an arithmetic progression:

$$\binom{0}{1} + \binom{1}{1} + \dots + \binom{n}{1} = 0 + 1 + \dots + n = \binom{n + 1}{2} = \frac{(n + 1)n}{2}.$$

<!-- [Vol. 1 | Book Page 57 | PDF Page 73] -->

Suppose that we want a simple formula for the sum $1^2 + 2^2 + \dots + n^2$. This can be obtained by observing that $k^2 = 2\binom{k}{2} + \binom{k}{1}$; hence

$$\sum_{k=0}^n k^2 = \sum_{k=0}^n \biggl(2\binom{k}{2} + \binom{k}{1}\biggr) = 2\binom{n + 1}{3} + \binom{n + 1}{2}.$$

And this answer, obtained in terms of binomial coefficients, can be put back into polynomial notation if desired:

$$1^2 + 2^2 + \dots + n^2 = 2\frac{(n + 1)n(n - 1)}{6} + \frac{(n + 1)n}{2} = \tfrac{1}{3}n(n + \tfrac{1}{2})(n + 1). \tag{12}$$

The sum $1^3 + 2^3 + \dots + n^3$ can be obtained in a similar way; *any* polynomial $a_0 + a_1 k + a_2 k^2 + \dots + a_m k^m$ can be expressed as $b_0\binom{k}{0} + b_1\binom{k}{1} + \dots + b_m\binom{k}{m}$ for suitably chosen coefficients $b_0, \dots, b_m$. We will return to this subject later.

**F. The binomial theorem.** Of course, the binomial theorem is one of our principal tools:

$$(x + y)^r = \sum_k \binom{r}{k} x^k y^{r-k}, \qquad \text{integer } r \ge 0. \tag{13}$$

For example, $(x + y)^4 = x^4 + 4x^3y + 6x^2y^2 + 4xy^3 + y^4$. (At last we are able to justify the name "binomial coefficient" for the numbers $\binom{r}{k}$.)

It is important to notice that we have written $\sum_k$ in Eq. $(13)$, rather than $\sum_{k=0}^r$ as might have been expected. If no restriction is placed on $k$, we are summing over *all* integers, $-\infty < k < +\infty$; but the two notations are exactly equivalent in this case, since the terms in Eq. $(13)$ are zero when $k < 0$ or $k > r$. The simpler form $\sum_k$ is to be preferred, since all manipulations with sums are simpler when the conditions of summation are simpler. We save a good deal of tedious effort if we do not need to keep track of the lower and/or upper limits of summation, so the limits should be left unspecified whenever possible. Our notation has another advantage also: If $r$ is not a nonnegative integer, Eq. $(13)$ becomes an *infinite* sum, and the *binomial theorem* of calculus states that *Eq. $(13)$ is valid for all $r$, if $|x/y| < 1$*.

It should be noted that formula $(13)$ gives

$$0^0 = 1. \tag{14}$$

We will use this convention consistently.

The special case $y = 1$ in Eq. $(13)$ is so important, we state it specially:

$$\sum_k \binom{r}{k} x^k = (1 + x)^r, \qquad \text{integer } r \ge 0 \text{ or } |x| < 1. \tag{15}$$

The discovery of the binomial theorem was announced by Isaac Newton in letters to Oldenburg on June 13, 1676 and October 24, 1676. [See D. Struik, *Source Book in Mathematics* (Harvard Univ. Press, 1969), 284–291.] But he apparently had no real proof of the formula; at that time the necessity for rigorous proof was not fully realized. The first attempted proof was given by L. Euler

<!-- [Vol. 1 | Book Page 58 | PDF Page 74] -->

in 1774, although his effort was incomplete. Finally, C. F. Gauss gave the first actual proof in 1812. In fact, Gauss's work represented the first time *anything* about infinite sums was proved satisfactorily.

Early in the nineteenth century, N. H. Abel found a surprising generalization of the binomial formula $(13)$:

$$(x + y)^n = \sum_k \binom{n}{k} x(x - kz)^{k-1}(y + kz)^{n-k}, \qquad \text{integer } n \ge 0,\; x \ne 0. \tag{16}$$

This is an identity in *three* variables, $x$, $y$, and $z$ (see exercises 50 through 52). Abel published and proved this formula in Volume 1 of A. L. Crelle's soon-to-be-famous *Journal für die reine und angewandte Mathematik* (1826), pages 159–160. It is interesting to note that Abel contributed many other papers to the same Volume 1, including his famous memoirs on the unsolvability of algebraic equations of degree 5 or more by radicals, and on the binomial theorem. See H. W. Gould, *AMM* **69** (1962), 572, for a number of references to Eq. $(16)$.

**G. Negating the upper index.** The basic identity

$$\binom{r}{k} = (-1)^k \binom{k - r - 1}{k}, \qquad \text{integer } k, \tag{17}$$

follows immediately from the definition $(3)$ when each term of the numerator is negated. This is often a useful transformation on the upper index.

One easy consequence of Eq. $(17)$ is the summation formula

$$\sum_{k \le n} \binom{r}{k}(-1)^k = \binom{r}{0} - \binom{r}{1} + \dots + (-1)^n \binom{r}{n} = (-1)^n \binom{r - 1}{n}, \qquad \text{integer } n. \tag{18}$$

This identity could be proved by induction using Eq. $(9)$, but we can use Eqs. $(17)$ and $(10)$ directly:

$$\sum_{k \le n} \binom{r}{k}(-1)^k = \sum_{k \le n} \binom{k - r - 1}{k} = \binom{-r + n}{n} = (-1)^n \binom{r - 1}{n}.$$

Another important application of Eq. $(17)$ can be made when $r$ is an integer:

$$\binom{n}{m} = (-1)^{n-m} \binom{-(m + 1)}{n - m}, \qquad \text{integer } n \ge 0,\text{ integer } m. \tag{19}$$

(Set $r = n$ and $k = n - m$ in Eq. $(17)$ and use $(6)$.) We have moved $n$ from the upper position to the lower.

**H. Simplifying products.** When products of binomial coefficients appear, they can usually be reexpressed in several different ways by expanding into factorials and out again using Eq. $(5)$. For example,

$$\binom{r}{m}\binom{m}{k} = \binom{r}{k}\binom{r - k}{m - k}, \qquad \text{integer } m,\quad \text{integer } k. \tag{20}$$

<!-- [Vol. 1 | Book Page 59 | PDF Page 75] -->

It suffices to prove Eq. $(20)$ when $r$ is an integer $\ge m$ (see the remarks after Eq. $(8)$), and when $0 \le k \le m$. Then

$$\binom{r}{m}\binom{m}{k} = \frac{r!\,m!}{m!\,(r - m)!\,k!\,(m - k)!} = \frac{r!\,(r - k)!}{k!\,(r - k)!\,(m - k)!\,(r - m)!} = \binom{r}{k}\binom{r - k}{m - k}.$$

Equation $(20)$ is very useful when an index (namely $m$) appears in both the upper and the lower position, and we wish to have it appear in one place rather than two. Notice that Eq. $(7)$ is the special case of Eq. $(20)$ when $k = 1$.

**I. Sums of products.** To complete our set of binomial-coefficient manipulations, we present the following very general identities, which are proved in the exercises at the end of this section. These formulas show how to sum over a product of two binomial coefficients, considering various places where the running variable $k$ might appear:

$$\sum_k \binom{r}{k}\binom{s}{n - k} = \binom{r + s}{n}, \qquad \text{integer } n. \tag{21}$$

$$\sum_k \binom{r}{m + k}\binom{s}{n + k} = \binom{r + s}{r - m + n}, \qquad \text{integer } m,\text{ integer } n,\text{ integer } r \ge 0. \tag{22}$$

$$\sum_k \binom{r}{k}\binom{s + k}{n}(-1)^{r-k} = \binom{s}{n - r}, \qquad \text{integer } n,\text{ integer } r \ge 0. \tag{23}$$

$$\sum_{k=0}^r \binom{r - k}{m}\binom{s}{k - t}(-1)^{k-t} = \binom{r - t - s}{r - t - m}, \qquad \text{integer } t \ge 0,\text{ integer } r \ge 0,\text{ integer } m \ge 0. \tag{24}$$

$$\sum_{k=0}^r \binom{r - k}{m}\binom{s + k}{n} = \binom{r + s + 1}{m + n + 1}, \qquad \text{integer } n \ge \text{integer } s \ge 0,\text{ integer } m \ge 0,\text{ integer } r \ge 0. \tag{25}$$

$$\sum_{k \ge 0} \binom{r - tk}{k}\binom{s - t(n - k)}{n - k}\frac{r}{r - tk} = \binom{r + s - tn}{n}, \qquad \text{integer } n. \tag{26}$$

Of these identities, Eq. $(21)$ is by far the most important, and it should be memorized. One way to remember it is to interpret the right-hand side as the number of ways to select $n$ people from among $r$ men and $s$ women; each term on the left is the number of ways to choose $k$ of the men and $n - k$ of the women. Equation $(21)$ is commonly called Vandermonde's convolution, since A. Vandermonde published it in *Mém. Acad. Roy. Sciences Paris* (1772), 489–498. However, it had appeared already in Shih-Chieh Chu's 1303 treatise mentioned earlier [see J. Needham, *Science and Civilization in China* **3** (Cambridge University Press, 1959), 138–139].

<!-- [Vol. 1 | Book Page 60 | PDF Page 76] -->

If $r = tk$ in Eq. $(26)$, we avoid the zero denominator by canceling with a factor in the numerator; therefore Eq. $(26)$ is a polynomial identity in the variables $r$, $s$, $t$. Obviously Eq. $(21)$ is a special case of Eq. $(26)$ with $t = 0$.

We should point out a nonobvious use of Eqs. $(23)$ and $(25)$: It is often helpful to replace the simple binomial coefficient on the right-hand side by the more complicated expression on the left, interchange the order of summation, and simplify. We may regard the left-hand sides as expansions of

$$\binom{s}{n + a} \quad\text{in terms of}\quad \binom{s + k}{n}.$$

Formula $(23)$ is used for negative $a$, formula $(25)$ for positive $a$.

This completes our study of binomial-coefficientology. The reader is advised to learn especially Eqs. $(5)$, $(6)$, $(7)$, $(9)$, $(13)$, $(17)$, $(20)$, and $(21)$ — frame them with your favorite highlighter pen!

With all these methods at our disposal, we should be able to solve almost any problem that comes along, in at least three different ways. The following examples illustrate the techniques.

**Example 1.** When $r$ is a positive integer, what is the value of $\sum_k \binom{r}{k}\binom{s}{k}k$?

*Solution.* Formula $(7)$ is useful for disposing of the outside $k$:

$$\sum_k \binom{r}{k}\binom{s}{k}k = \sum_k \binom{r}{k}\binom{s - 1}{k - 1}s = s\sum_k \binom{r}{k}\binom{s - 1}{k - 1}.$$

Now formula $(22)$ applies, with $n = -1$. The answer is therefore

$$\sum_k \binom{r}{k}\binom{s}{k}k = \binom{r + s - 1}{r - 1}s, \qquad \text{integer } r \ge 0.$$

**Example 2.** What is the value of $\sum_k \binom{n + k}{2k}\binom{2k}{k}\frac{(-1)^k}{k + 1}$, if $n$ is a nonnegative integer?

*Solution.* This problem is tougher; the summation index $k$ appears in six places! First we apply Eq. $(20)$, and we obtain

$$\sum_k \binom{n + k}{k}\binom{n}{k}\frac{(-1)^k}{k + 1}.$$

We can now breathe more easily, since several of the menacing characteristics of the original formula have disappeared. The next step should be obvious; we apply Eq. $(7)$ in a manner similar to the technique used in Example 1:

$$\sum_k \binom{n + k}{k}\binom{n + 1}{k + 1}\frac{(-1)^k}{n + 1}. \tag{27}$$

Good, another $k$ has vanished. At this point there are two equally promising lines of attack. We can replace the $\binom{n + k}{k}$ by $\binom{n + k}{n}$, assuming that $k \ge 0$, and

<!-- [Vol. 1 | Book Page 61 | PDF Page 77] -->

evaluate the sum with Eq. $(23)$:

$$\begin{aligned}
\sum_{k \ge 0} \binom{n + k}{n}\binom{n + 1}{k + 1}\frac{(-1)^k}{n + 1} &= -\frac{1}{n + 1}\sum_{k \ge 1} \binom{n - 1 + k}{n}\binom{n + 1}{k}(-1)^k \\
&= -\frac{1}{n + 1}\sum_{k \ge 0} \binom{n - 1 + k}{n}\binom{n + 1}{k}(-1)^k + \frac{1}{n + 1}\binom{n - 1}{n} \\
&= -\frac{1}{n + 1}(-1)^{n+1}\binom{n - 1}{-1} + \frac{1}{n + 1}\binom{n - 1}{n} = \frac{1}{n + 1}\binom{n - 1}{n}.
\end{aligned}$$

The binomial coefficient $\binom{n - 1}{n}$ equals zero except when $n = 0$, in which case it equals one. So we can conveniently state the answer to our problem as $[n = 0]$, using Iverson's convention (Eq. 1.2.3–(16)), or as $\delta_{n0}$, using the Kronecker delta (Eq. 1.2.3–(19)).

Another way to proceed from Eq. $(27)$ is to use Eq. $(17)$, obtaining

$$\sum_k \binom{-(n + 1)}{k}\binom{n + 1}{k + 1}\frac{1}{n + 1}.$$

We can now apply Eq. $(22)$, which yields the sum

$$\binom{n + 1 - (n + 1)}{n + 1 - 1 + 0} = \binom{0}{n}\frac{1}{n + 1}.$$

Once again we have derived the answer:

$$\sum_k \binom{n + k}{2k}\binom{2k}{k}\frac{(-1)^k}{k + 1} = \delta_{n0}, \qquad \text{integer } n \ge 0. \tag{28}$$

**Example 3.** What is the value of $\sum_k \binom{n + k}{m + 2k}\binom{2k}{k}\frac{(-1)^k}{k + 1}$, for positive integers $m$ and $n$?

*Solution.* If $m$ were zero, we would have the same formula to work with that we had in Example 2. However, the presence of $m$ means that we cannot even begin to use the method of the previous solution, since the first step there was to use Eq. $(20)$ — which no longer applies. In this situation it pays to complicate things even more by replacing the unwanted $\binom{n + k}{m + 2k}$ by a sum of terms of the form $\binom{x + k}{2k}$, since our problem will then become a sum of problems that we know how to solve. Accordingly, we use Eq. $(25)$ with

$$r = n + k - 1, \qquad m = 2k, \qquad s = 0, \qquad n = m - 1,$$

and we have

$$\sum_k \sum_{0 \le j \le n + k - 1} \binom{n + k - 1 - j}{2k}\binom{2k}{k}\binom{j}{m - 1}\frac{(-1)^k}{k + 1}. \tag{29}$$

<!-- [Vol. 1 | Book Page 62 | PDF Page 78] -->

We wish to perform the summation on $k$ first; but interchanging the order of summation demands that we sum on the values of $k$ that are $\ge 0$ and $\ge j - n + 1$. Unfortunately, the latter condition raises problems, because we do *not* know the desired sum if $j \ge n$. Let us save the situation, however, by observing the terms of $(29)$ are zero when $n \le j \le n + k - 1$. This condition implies that $k \ge 1$; thus $0 \le n + k - 1 - j \le k - 1 < 2k$, and the first binomial coefficient in $(29)$ will vanish. We may therefore replace the condition on the second sum by $0 \le j < n$, and the interchange of summation is routine. Summing on $k$ by Eq. $(28)$ now gives

$$\sum_{0 \le j < n} \binom{j}{m - 1}\delta_{(n - 1 - j)0},$$

and all terms are zero except when $j = n - 1$. Hence our final answer is

$$\binom{n - 1}{m - 1}.$$

The solution to this problem was fairly complicated, but not really mysterious; there was a good reason for each step. The derivation should be studied closely because it illustrates some delicate maneuvering with the conditions in our equations. There is actually a better way to attack this problem, however; it is left to the reader to figure out a way to transform the given sum so that Eq. $(26)$ applies (see exercise 30).

**Example 4.** Prove that

$$\sum_k A_k(r, t) A_{n-k}(s, t) = A_n(r + s, t), \qquad \text{integer } n \ge 0, \tag{30}$$

where $A_n(x, t)$ is the $n$th degree polynomial in $x$ that satisfies

$$A_n(x, t) = \binom{x - nt}{n}\frac{x}{x - nt}, \qquad \text{for } x \ne nt.$$

*Solution.* We may assume that $r \ne kt \ne s$ for $0 \le k \le n$, since both sides of $(30)$ are polynomials in $r$, $s$, $t$. Our problem is to evaluate

$$\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{r}{r - kt}\frac{s}{s - (n - k)t},$$

which, if anything, looks much worse than our previous horrible problems! Notice the strong similarity to Eq. $(26)$, however, and also note the case $t = 0$.

We are tempted to change

$$\binom{r - kt}{k}\frac{r}{r - kt} \qquad\text{to}\qquad \binom{r - kt - 1}{k - 1}\frac{r}{k},$$

except that the latter tends to lose the analogy with Eq. $(26)$ and it fails when $k = 0$. A better way to proceed is to use the technique of *partial fractions*,

<!-- [Vol. 1 | Book Page 63 | PDF Page 79] -->

whereby a fraction with a complicated denominator can often be replaced by a sum of fractions with simpler denominators. Indeed, we have

$$\frac{1}{r - kt}\frac{1}{s - (n - k)t} = \frac{1}{r + s - nt}\biggl(\frac{1}{r - kt} + \frac{1}{s - (n - k)t}\biggr).$$

Putting this into our sum we get

$$\begin{aligned}
&\frac{s}{r + s - nt}\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{r}{r - kt} \\
&\qquad\qquad {} + \frac{r}{r + s - nt}\sum_k \binom{r - kt}{k}\binom{s - (n - k)t}{n - k}\frac{s}{s - (n - k)t},
\end{aligned}$$

and Eq. $(26)$ evaluates both of these formulas if we change $k$ to $n - k$ in the second; the desired result follows immediately. Identities $(26)$ and $(30)$ are due to H. A. Rothe, *Formulæ de Serierum Reversione* (Leipzig: 1793); special cases of these formulas are still being "discovered" frequently. For the interesting history of these identities and some generalizations, see H. W. Gould and J. Kaucký, *Journal of Combinatorial Theory* **1** (1966), 233–248.

**Example 5.** Determine the values of $a_0, a_1, a_2, \dots$ such that

$$n! = a_0 + a_1 n + a_2 n(n - 1) + a_3 n(n - 1)(n - 2) + \cdots \tag{31}$$

for all nonnegative integers $n$.

*Solution.* Equation 1.2.5–(11), which was presented without proof in the previous section, gives the answer. Let us pretend that we don't know it yet. It is clear that the problem does have a solution, since we can set $n = 0$ and determine $a_0$, then set $n = 1$ and determine $a_1$, etc.

First we would like to write Eq. $(31)$ in terms of binomial coefficients:

$$n! = \sum_k \binom{n}{k} k!\,a_k. \tag{32}$$

The problem of solving implicit equations like this for $a_k$ is called the *inversion problem*, and the technique we shall use applies to similar problems as well.

The idea is based on the special case $s = 0$ of Eq. $(23)$:

$$\sum_k \binom{r}{k}\binom{k}{n}(-1)^{r-k} = \binom{0}{n - r} = \delta_{nr}, \qquad \text{integer } n,\text{ integer } r \ge 0. \tag{33}$$

The importance of this formula is that when $n \ne r$, the sum is zero; this enables us to solve our problem since a lot of terms cancel out as they did in Example 3:

$$\begin{aligned}
\sum_n n!\binom{m}{n}(-1)^{m-n} &= \sum_n \sum_k \binom{n}{k} k!\,a_k \binom{m}{n}(-1)^{m-n} \\
&= \sum_k k!\,a_k \sum_n \binom{n}{k}\binom{m}{n}(-1)^{m-n} \\
&= \sum_k k!\,a_k \delta_{km} = m!\,a_m.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 64 | PDF Page 80] -->

Notice how we were able to get an equation in which only one value $a_m$ appears, by adding together suitable multiples of Eq. $(32)$ for $n = 0, 1, \dots$. We have now

$$a_m = \sum_{n \ge 0} (-1)^{m-n} \frac{n!}{m!}\binom{m}{n} = \sum_{0 \le n \le m} \frac{(-1)^{m-n}}{(m - n)!} = \sum_{0 \le n \le m} \frac{(-1)^n}{n!}.$$

This completes the solution to Example 5. Let us now take a closer look at the implications of Eq. $(33)$: When $r$ and $m$ are nonnegative integers we have

$$\sum_k \binom{r}{k}(-1)^{r-k}\biggl(c_0\binom{k}{0} + c_1\binom{k}{1} + \dots + c_m\binom{k}{m}\biggr) = c_r,$$

since the other terms vanish after summation. By properly choosing the coefficients $c_i$, we can represent *any* polynomial in $k$ as a sum of binomial coefficients with upper index $k$. We find therefore that

$$\sum_k \binom{r}{k}(-1)^{r-k}(b_0 + b_1 k + \dots + b_r k^r) = r!\,b_r, \qquad \text{integer } r \ge 0, \tag{34}$$

where $b_0 + \dots + b_r k^r$ represents any polynomial whatever of degree $r$ or less. (This formula will be of no great surprise to students of numerical analysis, since $\sum_k \binom{r}{k}(-1)^{r-k} f(x + k)$ is the "$r$th difference" of the function $f(x)$.)

Using Eq. $(34)$, we can immediately obtain many other relations that appear complicated at first and that are often given very lengthy proofs, such as

$$\sum_k \binom{r}{k}\binom{s - kt}{r}(-1)^k = t^r, \qquad \text{integer } r \ge 0. \tag{35}$$

It is customary in textbooks such as this to give a lot of impressive examples of neat tricks, etc., but never to mention simple-looking problems where the techniques fail. The examples above may have given the impression that all things are possible with binomial coefficients; it should be mentioned, however, that in spite of Eqs. $(10)$, $(11)$, and $(18)$, there seems to be no simple formula for the analogous sum

$$\sum_{k=0}^n \binom{m}{k} = \binom{m}{0} + \binom{m}{1} + \dots + \binom{m}{n}, \tag{36}$$

when $n < m$. (For $n = m$ the answer is simple; what is it? See exercise 36.)

On the other hand this sum does have a closed form as a function of $n$ when $m$ is an explicit negative integer; for example,

$$\sum_{k=0}^n \binom{-2}{k} = (-1)^n \biggl\lceil \frac{n + 1}{2} \biggr\rceil. \tag{37}$$

There is also a simple formula

$$\sum_{k=0}^n \binom{m}{k}\biggl(k - \frac{m}{2}\biggr) = -\frac{m}{2}\binom{m - 1}{n} \tag{38}$$

for a sum that looks as though it should be harder, not easier.

<!-- [Vol. 1 | Book Page 65 | PDF Page 81] -->

How can we decide when to stop working on a sum that resists simplification? Fortunately, there is now a good way to answer that question in many important cases: An algorithm due to R. W. Gosper and D. Zeilberger will discover closed forms in binomial coefficients when they exist, and will prove the impossibility when they do not exist. The Gosper–Zeilberger algorithm is beyond the scope of this book, but it is explained in *CMath* §5.8. See also the book $A = B$ by Petkovšek, Wilf, and Zeilberger (Wellesley, Mass.: A. K. Peters, 1996).

The principal tool for dealing with sums of binomial coefficients in a systematic, mechanical way is to exploit the properties of *hypergeometric functions*, which are infinite series defined as follows in terms of rising factorial powers:

$$F\biggl(\begin{matrix} a_1, \dots, a_m \\ b_1, \dots, b_n \end{matrix} \;\Big|\; z\biggr) = \sum_{k \ge 0} \frac{a_1^{\overline{k}} \dots a_m^{\overline{k}}}{b_1^{\overline{k}} \dots b_n^{\overline{k}}} \frac{z^k}{k!}. \tag{39}$$

An introduction to these important functions can be found in Sections 5.5 and 5.6 of *CMath*. See also J. Dutka, *Archive for History of Exact Sciences* **31** (1984), 15–34, for historical references.

The concept of binomial coefficients has several significant generalizations, which we should discuss briefly. First, we can consider arbitrary real values of the lower index $k$ in $\binom{r}{k}$; see exercises 40 through 45. We also have the generalization

$$\binom{r}{k}_q = \frac{(1 - q^r)(1 - q^{r-1})\dots(1 - q^{r-k+1})}{(1 - q^k)(1 - q^{k-1})\dots(1 - q^1)}, \tag{40}$$

which becomes the ordinary binomial coefficient $\binom{r}{k}_1 = \binom{r}{k}$ when $q$ approaches the limiting value $1$; this can be seen by dividing each term in numerator and denominator by $1 - q$. The basic properties of such "$q$-nomial coefficients" are discussed in exercise 58.

However, for our purposes the most important generalization is the *multinomial coefficient*

$$\binom{k_1 + k_2 + \dots + k_m}{k_1, k_2, \dots, k_m} = \frac{(k_1 + k_2 + \dots + k_m)!}{k_1!\,k_2!\dots k_m!}, \qquad \text{integer } k_i \ge 0. \tag{41}$$

The chief property of multinomial coefficients is the generalization of Eq. $(13)$:

$$(x_1 + x_2 + \dots + x_m)^n = \sum_{k_1 + k_2 + \dots + k_m = n} \binom{n}{k_1, k_2, \dots, k_m} x_1^{k_1} x_2^{k_2} \dots x_m^{k_m}. \tag{42}$$

It is important to observe that any multinomial coefficient can be expressed in terms of binomial coefficients:

$$\binom{k_1 + k_2 + \dots + k_m}{k_1, k_2, \dots, k_m} = \binom{k_1 + k_2}{k_1}\binom{k_1 + k_2 + k_3}{k_1 + k_2}\dots\binom{k_1 + k_2 + \dots + k_m}{k_1 + \dots + k_{m-1}}, \tag{43}$$

so we may apply the techniques that we already know for manipulating binomial coefficients. Both sides of Eq. $(20)$ are the trinomial coefficient

$$\binom{r}{k,\, m - k,\, r - m}.$$

<!-- [Vol. 1 | Book Page 66 | PDF Page 82] -->

**Table 2**
STIRLING NUMBERS OF BOTH KINDS

| $n$ | $\left[\begin{matrix} n \\ 0 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 1 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 2 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 3 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 4 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 5 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 6 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 7 \end{matrix}\right]$ | $\left[\begin{matrix} n \\ 8 \end{matrix}\right]$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $0$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $0$ | $2$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $0$ | $6$ | $11$ | $6$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $0$ | $24$ | $50$ | $35$ | $10$ | $1$ | $0$ | $0$ | $0$ |
| $6$ | $0$ | $120$ | $274$ | $225$ | $85$ | $15$ | $1$ | $0$ | $0$ |
| $7$ | $0$ | $720$ | $1764$ | $1624$ | $735$ | $175$ | $21$ | $1$ | $0$ |
| $8$ | $0$ | $5040$ | $13068$ | $13132$ | $6769$ | $1960$ | $322$ | $28$ | $1$ |

| $n$ | $\left\{\begin{matrix} n \\ 0 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 1 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 2 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 3 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 4 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 5 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 6 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 7 \end{matrix}\right\}$ | $\left\{\begin{matrix} n \\ 8 \end{matrix}\right\}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $1$ | $0$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $2$ | $0$ | $1$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $3$ | $0$ | $1$ | $3$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
| $4$ | $0$ | $1$ | $7$ | $6$ | $1$ | $0$ | $0$ | $0$ | $0$ |
| $5$ | $0$ | $1$ | $15$ | $25$ | $10$ | $1$ | $0$ | $0$ | $0$ |
| $6$ | $0$ | $1$ | $31$ | $90$ | $65$ | $15$ | $1$ | $0$ | $0$ |
| $7$ | $0$ | $1$ | $63$ | $301$ | $350$ | $140$ | $21$ | $1$ | $0$ |
| $8$ | $0$ | $1$ | $127$ | $966$ | $1701$ | $1050$ | $266$ | $28$ | $1$ |

For approximations valid when $n$ is large, see L. Moser and M. Wyman, *J. London Math. Soc.* **33** (1958), 133–146; *Duke Math. J.* **25** (1958), 29–43; D. E. Barton, F. N. David, and M. Merrington, *Biometrika* **47** (1960), 439–445; **50** (1963), 169–176; N. M. Temme, *Studies in Applied Math.* **89** (1993), 233–243; H. S. Wilf, *J. Combinatorial Theory* **A64** (1993), 344–349; H.-K. Hwang, *J. Combinatorial Theory* **A71** (1995), 343–351.

We conclude this section with a brief analysis of the transformation from a polynomial expressed in powers of $x$ to a polynomial expressed in binomial coefficients. The coefficients involved in this transformation are called *Stirling numbers*, and these numbers arise in the study of numerous algorithms.

Stirling numbers come in two flavors: We denote Stirling numbers of the first kind by $\left[\begin{matrix} n \\ k \end{matrix}\right]$, and those of the second kind by $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$. These notations, due to Jovan Karamata [*Mathematica* (Cluj) **9** (1935), 164–178], have compelling advantages over the many other symbolisms that have been tried [see D. E. Knuth, *AMM* **99** (1992), 403–422]. We can remember the curly braces in $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ because curly braces denote sets, and $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ is the number of ways to partition a set of $n$ elements into $k$ disjoint subsets (exercise 64). The other Stirling numbers $\left[\begin{matrix} n \\ k \end{matrix}\right]$ also have a combinatorial interpretation, which we will study in Section 1.3.3: $\left[\begin{matrix} n \\ k \end{matrix}\right]$ is the number of permutations on $n$ letters having $k$ cycles.

Table 2 displays Stirling's triangles, which are in some ways analogous to Pascal's triangle.

<!-- [Vol. 1 | Book Page 67 | PDF Page 83] -->

Stirling numbers of the first kind are used to convert from factorial powers to ordinary powers:

$$\begin{aligned}
x^{\underline{n}} &= x(x - 1)\dots(x - n + 1) \\
&= \left[\begin{matrix} n \\ n \end{matrix}\right] x^n - \left[\begin{matrix} n \\ n - 1 \end{matrix}\right] x^{n-1} + \dots + (-1)^n \left[\begin{matrix} n \\ 0 \end{matrix}\right] \\
&= \sum_k (-1)^{n-k} \left[\begin{matrix} n \\ k \end{matrix}\right] x^k.
\end{aligned} \tag{44}$$

For example, from Table 2,

$$\binom{x}{5} = \frac{x^{\underline{5}}}{5!} = \frac{1}{120}(x^5 - 10x^4 + 35x^3 - 50x^2 + 24x).$$

Stirling numbers of the second kind are used to convert from ordinary powers to factorial powers:

$$x^n = \left\{\begin{matrix} n \\ n \end{matrix}\right\} x^{\underline{n}} + \dots + \left\{\begin{matrix} n \\ 1 \end{matrix}\right\} x^{\underline{1}} + \left\{\begin{matrix} n \\ 0 \end{matrix}\right\} x^{\underline{0}} = \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\} x^{\underline{k}}. \tag{45}$$

This formula was, in fact, Stirling's original reason for studying the numbers $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ in his *Methodus Differentialis* (London: 1730). From Table 2 we have, for example,

$$\begin{aligned}
x^5 &= x^{\underline{5}} + 10x^{\underline{4}} + 25x^{\underline{3}} + 15x^{\underline{2}} + x^{\underline{1}} \\
&= 120\binom{x}{5} + 240\binom{x}{4} + 150\binom{x}{3} + 30\binom{x}{2} + \binom{x}{1}.
\end{aligned}$$

We shall now list the most important identities involving Stirling numbers. In these equations, the variables $m$ and $n$ always denote nonnegative integers.

Addition formulas:

$$\begin{aligned}
\left[\begin{matrix} n + 1 \\ m \end{matrix}\right] &= n\left[\begin{matrix} n \\ m \end{matrix}\right] + \left[\begin{matrix} n \\ m - 1 \end{matrix}\right]; \\[4pt]
\left\{\begin{matrix} n + 1 \\ m \end{matrix}\right\} &= m\left\{\begin{matrix} n \\ m \end{matrix}\right\} + \left\{\begin{matrix} n \\ m - 1 \end{matrix}\right\}.
\end{aligned} \tag{46}$$

Inversion formulas (compare with Eq. $(33)$):

$$\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]\left\{\begin{matrix} k \\ m \end{matrix}\right\}(-1)^{n-k} = \delta_{mn}, \qquad \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\}\left[\begin{matrix} k \\ m \end{matrix}\right](-1)^{n-k} = \delta_{mn}. \tag{47}$$

Special values:

$$\binom{0}{n} = \left[\begin{matrix} 0 \\ n \end{matrix}\right] = \left\{\begin{matrix} 0 \\ n \end{matrix}\right\} = \delta_{n0}, \qquad \binom{n}{n} = \left[\begin{matrix} n \\ n \end{matrix}\right] = \left\{\begin{matrix} n \\ n \end{matrix}\right\} = 1; \tag{48}$$

$$\left[\begin{matrix} n \\ n - 1 \end{matrix}\right] = \left\{\begin{matrix} n \\ n - 1 \end{matrix}\right\} = \binom{n}{2}; \tag{49}$$

<!-- [Vol. 1 | Book Page 68 | PDF Page 84] -->

$$\left[\begin{matrix} n + 1 \\ 0 \end{matrix}\right] = \left\{\begin{matrix} n + 1 \\ 0 \end{matrix}\right\} = 0, \qquad \left[\begin{matrix} n + 1 \\ 1 \end{matrix}\right] = n!, \qquad \left\{\begin{matrix} n + 1 \\ 1 \end{matrix}\right\} = 1, \qquad \left\{\begin{matrix} n + 1 \\ 2 \end{matrix}\right\} = 2^n - 1. \tag{50}$$

Expansion formulas:

$$\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]\binom{k}{m} = \left[\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right], \qquad \sum_k \left[\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right]\binom{k}{m}(-1)^{k-m} = \left[\begin{matrix} n \\ m \end{matrix}\right]; \tag{51}$$

$$\sum_k \left\{\begin{matrix} k \\ m \end{matrix}\right\}\binom{n}{k} = \left\{\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right\}, \qquad \sum_k \left\{\begin{matrix} k + 1 \\ m + 1 \end{matrix}\right\}\binom{n}{k}(-1)^{n-k} = \left\{\begin{matrix} n \\ m \end{matrix}\right\}; \tag{52}$$

$$\sum_k \binom{m}{k}(-1)^{m-k} k^n = m!\left\{\begin{matrix} n \\ m \end{matrix}\right\}; \tag{53}$$

$$\begin{aligned}
\sum_k \binom{m - n}{m + k}\binom{m + n}{n + k}\left\{\begin{matrix} m + k \\ k \end{matrix}\right\} &= \left[\begin{matrix} n \\ n - m \end{matrix}\right], \\[4pt]
\sum_k \binom{m - n}{m + k}\binom{m + n}{n + k}\left[\begin{matrix} m + k \\ k \end{matrix}\right] &= \left\{\begin{matrix} n \\ n - m \end{matrix}\right\};
\end{aligned} \tag{54}$$

$$\sum_k \left\{\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right\}\left[\begin{matrix} k \\ m \end{matrix}\right](-1)^{k-m} = \binom{n}{m}; \tag{55}$$

$$\sum_{k \le n} \left[\begin{matrix} k \\ m \end{matrix}\right]\frac{n!}{k!} = \left[\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right], \qquad \sum_{k \le n} \left\{\begin{matrix} k \\ m \end{matrix}\right\}(m + 1)^{n-k} = \left\{\begin{matrix} n + 1 \\ m + 1 \end{matrix}\right\}. \tag{56}$$

Some other fundamental Stirling number identities appear in exercises 1.2.6–61 and 1.2.7–6, and in Eqs. $(23)$, $(26)$, $(27)$, and $(28)$ of Section 1.2.9.

Eq. $(49)$ is just one instance of a general phenomenon: The Stirling numbers $\left[\begin{matrix} n \\ n - m \end{matrix}\right]$ and $\left\{\begin{matrix} n \\ n - m \end{matrix}\right\}$ are polynomials in $n$ of degree $2m$, whenever $m$ is a nonnegative integer. For example, the formulas for $m = 2$ and $m = 3$ are

$$\begin{aligned}
\left[\begin{matrix} n \\ n - 2 \end{matrix}\right] &= \binom{n}{4} + 2\binom{n + 1}{4}, & \left\{\begin{matrix} n \\ n - 2 \end{matrix}\right\} &= \binom{n + 1}{4} + 2\binom{n}{4}, \\[4pt]
\left[\begin{matrix} n \\ n - 3 \end{matrix}\right] &= \binom{n}{6} + 8\binom{n + 1}{6} + 6\binom{n + 2}{6}; \quad & \left\{\begin{matrix} n \\ n - 3 \end{matrix}\right\} &= \binom{n + 2}{6} + 8\binom{n + 1}{6} + 6\binom{n}{6}.
\end{aligned} \tag{57}$$

Therefore it makes sense to define the numbers $\left[\begin{matrix} r \\ r - m \end{matrix}\right]$ and $\left\{\begin{matrix} r \\ r - m \end{matrix}\right\}$ for arbitrary real (or complex) values of $r$. With this generalization, the two kinds of Stirling numbers are united by an interesting duality law

$$\left\{\begin{matrix} n \\ m \end{matrix}\right\} = \left[\begin{matrix} -m \\ -n \end{matrix}\right], \tag{58}$$

<!-- [Vol. 1 | Book Page 69 | PDF Page 85] -->

which was implicit in Stirling's original discussion. Moreover, Eq. $(45)$ remains true in general, in the sense that the infinite series

$$z^r = \sum_k \left\{\begin{matrix} r \\ r - k \end{matrix}\right\} z^{\underline{r-k}} \tag{59}$$

converges whenever the real part of $z$ is positive. The companion formula, Eq. $(44)$, generalizes in a similar way to an asymptotic (but not convergent) series:

$$z^{\underline{r}} = \sum_{k=0}^m \left[\begin{matrix} r \\ r - k \end{matrix}\right](-1)^k z^{r-k} + O(z^{r-m-1}). \tag{60}$$

(See exercise 65.) Sections 6.1, 6.2, and 6.5 of *CMath* contain additional information about Stirling numbers and how to manipulate them in formulas. See also exercise 4.7–21 for a general family of triangles that includes Stirling numbers as a very special case.

---

### EXERCISES

**1.** $[00]$ How many combinations of $n$ things taken $n - 1$ at a time are possible?

**2.** $[00]$ What is $\binom{0}{0}$?

**3.** $[00]$ How many bridge hands ($13$ cards out of a $52$-card deck) are possible?

**4.** $[10]$ Give the answer to exercise 3 as a product of prime numbers.

**► 5.** $[05]$ Use Pascal's triangle to explain the fact that $11^4 = 14641$.

**► 6.** $[10]$ Pascal's triangle (Table 1) can be extended in all directions by use of the addition formula, Eq. $(9)$. Find the three rows that go on *top* of Table 1 (i.e., for $r = -1$, $-2$, and $-3$).

**7.** $[12]$ If $n$ is a fixed positive integer, what value of $k$ makes $\binom{n}{k}$ a maximum?

**8.** $[00]$ What property of Pascal's triangle is reflected in the "symmetry condition," Eq. $(6)$?

**9.** $[01]$ What is the value of $\binom{n}{n}$? (Consider all integers $n$.)

**► 10.** $[M25]$ If $p$ is prime, show that:

- a) $\displaystyle \binom{n}{p} \equiv \biggl\lfloor \frac{n}{p} \biggr\rfloor \pmod p$.
- b) $\displaystyle \binom{p}{k} \equiv 0 \pmod p$, for $1 \le k \le p - 1$.
- c) $\displaystyle \binom{p - 1}{k} \equiv (-1)^k \pmod p$, for $0 \le k \le p - 1$.
- d) $\displaystyle \binom{p + 1}{k} \equiv 0 \pmod p$, for $2 \le k \le p - 1$.
- e) (E. Lucas, 1877.)

$$\binom{n}{k} \equiv \binom{\lfloor n/p \rfloor}{\lfloor k/p \rfloor}\binom{n \bmod p}{k \bmod p} \pmod p.$$

- f) If the $p$-ary number system representations of $n$ and $k$ are

$$\begin{aligned}
n &= a_r p^r + \dots + a_1 p + a_0, \\
k &= b_r p^r + \dots + b_1 p + b_0,
\end{aligned} \qquad\text{then}\qquad \binom{n}{k} \equiv \binom{a_r}{b_r}\dots\binom{a_1}{b_1}\binom{a_0}{b_0} \pmod p.$$

<!-- [Vol. 1 | Book Page 70 | PDF Page 86] -->

**► 11.** $[M20]$ (E. Kummer, 1852.) Let $p$ be prime. Show that if $p^n$ divides

$$\binom{a + b}{a}$$

but $p^{n+1}$ does not, then $n$ is equal to the number of *carries* that occur when $a$ is added to $b$ in the $p$-ary number system. [*Hint:* See exercise 1.2.5–12.]

**12.** $[M22]$ Are there any positive integers $n$ for which all the nonzero entries in the $n$th row of Pascal's triangle are *odd*? If so, find all such $n$.

**13.** $[M13]$ Prove the summation formula, Eq. $(10)$.

**14.** $[M21]$ Evaluate $\sum_{k=0}^n k^4$.

**15.** $[M15]$ Prove the binomial formula, Eq. $(13)$.

**16.** $[M15]$ Given that $n$ and $k$ are positive integers, prove the symmetrical identity

$$(-1)^n \binom{-n}{k - 1} = (-1)^k \binom{-k}{n - 1}.$$

**► 17.** $[M18]$ Prove the Chu–Vandermonde formula $(21)$ from Eq. $(15)$, using the idea that $(1 + x)^{r+s} = (1 + x)^r(1 + x)^s$.

**18.** $[M15]$ Prove Eq. $(22)$ using Eqs. $(21)$ and $(6)$.

**19.** $[M18]$ Prove Eq. $(23)$ by induction.

**20.** $[M20]$ Prove Eq. $(24)$ by using Eqs. $(21)$ and $(19)$, then show that another use of Eq. $(19)$ yields Eq. $(25)$.

**► 21.** $[M05]$ Both sides of Eq. $(25)$ are polynomials in $s$; why isn't that equation an identity in $s$?

**22.** $[M20]$ Prove Eq. $(26)$ for the special case $s = n - 1 - r + nt$.

**23.** $[M13]$ Assuming that Eq. $(26)$ holds for $(r, s, t, n)$ and $(r, s - t, t, n - 1)$, prove it for $(r, s + 1, t, n)$.

**24.** $[M15]$ Explain why the results of the previous two exercises combine to give a proof of Eq. $(26)$.

**25.** $[HM30]$ Let the polynomial $A_n(x, t)$ be defined as in Eq. $(30)$. Let $z = x^{t+1} - x^t$. Prove that $\sum_k A_k(r, t) z^k = x^r$, provided $z$ is small enough. [*Note:* If $t = 0$, this result is essentially the binomial theorem, and this equation is an important generalization of the binomial theorem. The binomial theorem $(15)$ may be assumed in the proof.] *Hint:* Start with the identity

$$\sum_j (-1)^j \binom{k}{j}\binom{r - jt}{k}\frac{r}{r - jt} = \delta_{k0}.$$

**26.** $[HM25]$ Using the assumptions of the previous exercise, prove that

$$\sum_k \binom{r - tk}{k} z^k = \frac{x^{r+1}}{(t + 1)x - t}.$$

**27.** $[HM21]$ Solve Example 4 in the text by using the result of exercise 25; and prove Eq. $(26)$ from the preceding two exercises. [*Hint:* See exercise 17.]

<!-- [Vol. 1 | Book Page 71 | PDF Page 87] -->

**28.** $[M25]$ Prove that

$$\sum_k \binom{r + tk}{k}\binom{s - tk}{n - k} = \sum_{k \ge 0} \binom{r + s - k}{n - k} t^k,$$

if $n$ is a nonnegative integer.

**29.** $[M20]$ Show that Eq. $(34)$ is just a special case of the general identity proved in exercise 1.2.3–33.

**► 30.** $[M24]$ Show that there is a better way to solve Example 3 than the way used in the text, by manipulating the sum so that Eq. $(26)$ applies.

**► 31.** $[M20]$ Evaluate

$$\sum_k \binom{m - r + s}{k}\binom{n + r - s}{n - k}\binom{r + k}{m + n}$$

in terms of $r$, $s$, $m$, and $n$, given that $m$ and $n$ are nonnegative integers. Begin by replacing

$$\binom{r + k}{m + n} \qquad\text{by}\qquad \sum_j \binom{r}{m + n - j}\binom{k}{j}.$$

**32.** $[M20]$ Show that $\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right] x^k = x^{\overline{n}}$, where $x^{\overline{n}}$ is the rising factorial power defined in Eq. 1.2.5–(19).

**33.** $[M20]$ (*Capelli's sum.*) Show that the binomial formula is valid also when it involves rising factorial powers instead of the ordinary powers; that is, prove the identity $(x + y)^{\overline{n}} = \sum_k \binom{n}{k} x^{\overline{k}} y^{\overline{n-k}}$.

**34.** $[M23]$ (*Torelli's sum.*) In the light of the previous exercise, show that Abel's generalization, Eq. $(16)$, of the binomial formula is true also for rising powers:

$$(x + y)^{\overline{n}} = \sum_k \binom{n}{k} x(x - kz + 1)^{\overline{k-1}}(y + kz)^{\overline{n-k}}.$$

**35.** $[M23]$ Prove the addition formulas $(46)$ for Stirling numbers directly from the definitions, Eqs. $(44)$ and $(45)$.

**36.** $[M10]$ What is the sum $\sum_k \binom{n}{k}$ of the numbers in each row of Pascal's triangle? What is the sum of these numbers with alternating signs, $\sum_k \binom{n}{k}(-1)^k$?

**37.** $[M10]$ From the answers to the preceding exercise, deduce the value of the sum of every other entry in a row, $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \cdots$.

**38.** $[HM30]$ (C. Ramus, 1834.) Generalizing the result of the preceding exercise, show that we have the following formula, given that $0 \le k < m$:

$$\binom{n}{k} + \binom{n}{m + k} + \binom{n}{2m + k} + \dots = \frac{1}{m}\sum_{0 \le j < m} \biggl(2\cos\frac{j\pi}{m}\biggr)^n \cos\frac{j(n - 2k)\pi}{m}.$$

For example,

$$\binom{n}{1} + \binom{n}{4} + \binom{n}{7} + \dots = \frac{1}{3}\biggl(2^n + 2\cos\frac{(n - 2)\pi}{3}\biggr).$$

[*Hint:* Find the right combinations of these coefficients multiplied by $m$th roots of unity.] This identity is particularly remarkable when $m \ge n$.

<!-- [Vol. 1 | Book Page 72 | PDF Page 88] -->

**39.** $[M10]$ What is the sum $\sum_k \left[\begin{matrix} n \\ k \end{matrix}\right]$ of the numbers in each row of Stirling's first triangle? What is the sum of these numbers with alternating signs? (See exercise 36.)

**40.** $[HM17]$ The *beta function* $\mathrm{B}(x, y)$ is defined for positive real numbers $x$, $y$ by the formula $\mathrm{B}(x, y) = \int_0^1 t^{x-1}(1 - t)^{y-1}\,dt$.
- a) Show that $\mathrm{B}(x, 1) = \mathrm{B}(1, x) = 1/x$.
- b) Show that $\mathrm{B}(x + 1, y) + \mathrm{B}(x, y + 1) = \mathrm{B}(x, y)$.
- c) Show that $\mathrm{B}(x, y) = \bigl((x + y)/y\bigr)\,\mathrm{B}(x, y + 1)$.

**41.** $[HM22]$ We proved a relation between the gamma function and the beta function in exercise 1.2.5–19, by showing that $\Gamma_m(x) = m^x \mathrm{B}(x, m + 1)$, if $m$ is a positive integer.
- a) Prove that

$$\mathrm{B}(x, y) = \frac{\Gamma_m(y) m^x}{\Gamma_m(x + y)}\mathrm{B}(x, y + m + 1).$$

- b) Show that

$$\mathrm{B}(x, y) = \frac{\Gamma(x)\Gamma(y)}{\Gamma(x + y)}.$$

**42.** $[HM10]$ Express the binomial coefficient $\binom{r}{k}$ in terms of the beta function defined above. (This gives us a way to extend the definition to all real values of $k$.)

**43.** $[HM20]$ Show that $\mathrm{B}(1/2, 1/2) = \pi$. (From exercise 41 we may now conclude that $\Gamma(1/2) = \sqrt{\pi}$.)

**44.** $[HM20]$ Using the generalized binomial coefficient suggested in exercise 42, show that

$$\binom{r}{1/2} = 2^{2r+1} \bigg/ \binom{2r}{r}\pi.$$

**45.** $[HM21]$ Using the generalized binomial coefficient suggested in exercise 42, find $\lim_{r \to \infty} \binom{r}{k}/r^k$.

**► 46.** $[M21]$ Using Stirling's approximation, Eq. 1.2.5–(7), find an approximate value of $\binom{x + y}{y}$, assuming that both $x$ and $y$ are large. In particular, find the approximate size of $\binom{2n}{n}$ when $n$ is large.

**47.** $[M21]$ Given that $k$ is an integer, show that

$$\binom{r}{k}\binom{r - 1/2}{k} = \binom{2r}{k}\binom{2r - k}{k}\bigg/ 4^k = \binom{2r}{2k}\binom{2k}{k}\bigg/ 4^k.$$

Give a simpler formula for the special case $r = -1/2$.

**► 48.** $[M25]$ Show that

$$\sum_{k \ge 0} \binom{n}{k}\frac{(-1)^k}{k + x} = \frac{n!}{x(x + 1)\dots(x + n)} = \frac{1}{x\binom{n + x}{n}},$$

if the denominators are not zero. [Note that this formula gives us the reciprocal of a binomial coefficient, as well as the partial fraction expansion of $1/x(x + 1)\dots(x + n)$.]

**49.** $[M20]$ Show that the identity $(1 + x)^r = (1 - x^2)^r(1 - x)^{-r}$ implies a relation on binomial coefficients.

**50.** $[M20]$ Prove Abel's formula, Eq. $(16)$, in the special case $x + y = 0$.

**51.** $[M21]$ Prove Abel's formula, Eq. $(16)$, by writing $y = (x + y) - x$, expanding the right-hand side in powers of $(x + y)$, and applying the result of the previous exercise.

<!-- [Vol. 1 | Book Page 73 | PDF Page 89] -->

**52.** $[HM11]$ Prove that Abel's binomial formula $(16)$ is not always valid when $n$ is not a nonnegative integer, by evaluating the right-hand side when $n = x = -1$, $y = z = 1$.

**53.** $[M25]$ (a) Prove the following identity by induction on $m$, where $m$ and $n$ are integers:

$$\sum_{k=0}^m \binom{r}{k}\binom{s}{n - k}\bigl(nr - (r + s)k\bigr) = (m + 1)(n - m)\binom{r}{m + 1}\binom{s}{n - m}.$$

(b) Making use of important relations from exercise 47,

$$\binom{-1/2}{n} = \frac{(-1)^n}{2^{2n}}\binom{2n}{n}, \qquad \binom{1/2}{n} = \frac{(-1)^{n-1}}{2^{2n}(2n - 1)}\binom{2n}{n} = \frac{(-1)^{n-1}}{2^{2n-1}(2n - 1)}\binom{2n - 1}{n} - \delta_{n0},$$

show that the following formula can be obtained as a special case of the identity in part (a):

$$\sum_{k=0}^m \binom{2k - 1}{k}\binom{2n - 2k}{n - k}\frac{-1}{2k - 1} = \frac{n - m}{2n}\binom{2m}{m}\binom{2n - 2m}{n - m} + \frac{1}{2}\binom{2n}{n}.$$

(This result is considerably more general than Eq. $(26)$ in the case $r = -1$, $s = 0$, $t = -2$.)

**54.** $[M21]$ Consider Pascal's triangle (as shown in Table 1) as a matrix. What is the *inverse* of that matrix?

**55.** $[M21]$ Considering each of Stirling's triangles (Table 2) as matrices, determine their inverses.

**56.** $[20]$ (*The combinatorial number system.*) For each integer $n = 0, 1, 2, \dots, 20$, find three integers $a, b, c$ for which $n = \binom{a}{1} + \binom{b}{2} + \binom{c}{3}$ and $0 \le a < b < c$. Can you see how this can be continued for higher values of $n$?

**► 57.** $[M22]$ Show that the coefficient $a_m$ in Stirling's attempt at generalizing the factorial function, Eq. 1.2.5–(12), is

$$\frac{(-1)^m}{m!}\sum_{k \ge 1} (-1)^k \binom{m - 1}{k - 1}\ln k.$$

**58.** $[M23]$ In the notation of Eq. $(40)$, prove the "$q$-nomial theorem":

$$(1 + x)(1 + qx)\dots(1 + q^{n-1}x) = \sum_k \binom{n}{k}_q q^{k(k-1)/2} x^k.$$

Find $q$-nomial generalizations of the fundamental identities $(17)$ and $(21)$.

**59.** $[M25]$ A sequence of numbers $A_{nk}$, $n \ge 0$, $k \ge 0$, satisfies the relations $A_{n0} = 1$, $A_{0k} = \delta_{0k}$, $A_{nk} = A_{(n-1)k} + A_{(n-1)(k-1)} + \binom{n}{k}$ for $nk > 0$. Find $A_{nk}$.

**► 60.** $[M23]$ We have seen that $\binom{n}{k}$ is the number of combinations of $n$ things, $k$ at a time, namely the number of ways to choose $k$ different things out of a set of $n$. The *combinations with repetitions* are similar to ordinary combinations, except that we may choose each object any number of times. Thus, the list $(1)$ would be extended to include also $aaa$, $aab$, $aac$, $aad$, $aae$, $abb$, etc., if we were considering combinations with repetition. How many $k$-combinations of $n$ objects are there, if repetition is allowed?

<!-- [Vol. 1 | Book Page 74 | PDF Page 90] -->

**61.** $[M25]$ Evaluate the sum

$$\sum_k \left[\begin{matrix} n + 1 \\ k + 1 \end{matrix}\right]\left\{\begin{matrix} k \\ m \end{matrix}\right\}(-1)^{k-m},$$

thereby obtaining a companion formula for Eq. $(55)$.

**► 62.** $[M23]$ The text gives formulas for sums involving a product of two binomial coefficients. Of the sums involving a product of three binomial coefficients, the following one and the identity of exercise 31 seem to be most useful:

$$\sum_k (-1)^k \binom{l + m}{l + k}\binom{m + n}{m + k}\binom{n + l}{n + k} = \frac{(l + m + n)!}{l!\,m!\,n!}, \qquad \text{integer } l, m, n \ge 0.$$

(The sum includes both positive and negative values of $k$.) Prove this identity.
[*Hint:* There is a very short proof, which begins by applying the result of exercise 31.]

**63.** $[M30]$ If $l$, $m$, and $n$ are integers and $n \ge 0$, prove that

$$\sum_{j, k} (-1)^{j+k} \binom{j + k}{k + l}\binom{r}{j}\binom{n}{k}\binom{s + n - j - k}{m - j} = (-1)^l \binom{n + r}{n + l}\binom{s - r}{m - n - l}.$$

**► 64.** $[M20]$ Show that $\left\{\begin{matrix} n \\ m \end{matrix}\right\}$ is the number of ways to partition a set of $n$ elements into $m$ nonempty disjoint subsets. For example, the set $\{1, 2, 3, 4\}$ can be partitioned into two subsets in $\left\{\begin{matrix} 4 \\ 2 \end{matrix}\right\} = 7$ ways: $\{1, 2, 3\}\{4\}$; $\{1, 2, 4\}\{3\}$; $\{1, 3, 4\}\{2\}$; $\{2, 3, 4\}\{1\}$; $\{1, 2\}\{3, 4\}$; $\{1, 3\}\{2, 4\}$; $\{1, 4\}\{2, 3\}$. *Hint:* Use Eq. $(46)$.

**65.** $[HM35]$ (B. F. Logan.) Prove Eqs. $(59)$ and $(60)$.

**66.** $[M29]$ Let $n$ be a positive integer, and suppose $x$ and $y$ are real numbers satisfying $n \le y \le x \le y + 1$. Then $\binom{y}{n+1} \le \binom{x}{n+1} \le \binom{y+1}{n+1} = \binom{y}{n+1} + \binom{y}{n}$, so there is a unique real number $z$ such that

$$\binom{x}{n + 1} = \binom{y}{n + 1} + \binom{z}{n}, \qquad n - 1 \le z \le y.$$

Prove that

$$\binom{x}{n} \le \binom{y}{n} + \binom{z}{n - 1}.$$

[*Hint:* Consider the expansion $\binom{x}{n+1} = \binom{z+1}{n+1} + \sum_{k \ge 0} \binom{z-k}{n-k}\binom{x-z-1+k}{k+1}$.]

**► 67.** $[M20]$ We often need to know that binomial coefficients aren't too large. Prove the easy-to-remember upper bound

$$\binom{n}{k} \le \biggl(\frac{ne}{k}\biggr)^k, \qquad \text{when } n \ge k \ge 0.$$

**68.** $[M25]$ (A. De Moivre.) Prove that, if $n$ is a nonnegative integer,

$$\sum_k \binom{n}{k} p^k (1 - p)^{n-k} |k - np| = 2\lceil np \rceil \binom{n}{\lceil np \rceil} p^{\lceil np \rceil} (1 - p)^{n + 1 - \lceil np \rceil}.$$
