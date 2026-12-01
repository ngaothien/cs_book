<!-- [Vol. 2 | Book Page 485 | PDF Page 497] -->

### 4.6.4. Evaluation of Polynomials

Now that we know efficient ways to evaluate the special polynomial $x^n$, let us consider the general problem of computing an $n$th degree polynomial
$$
u(x) = u_n x^n + u_{n-1} x^{n-1} + \cdots + u_1 x + u_0, \qquad u_n \ne 0, \tag{1}
$$
for given values of $x$. This problem arises frequently in practice.

In the following discussion we shall concentrate on minimizing the number of operations required to evaluate polynomials by computer, blithely assuming that all arithmetic operations are exact. Polynomials are most commonly evaluated using floating point arithmetic, which is not exact, and different schemes for the evaluation will, in general, give different answers. A numerical analysis of the accuracy achieved depends on the coefficients of the particular polynomial being considered, and is beyond the scope of this book; the reader should be careful to investigate the accuracy of any calculations undertaken with floating point arithmetic. In most cases the methods we shall describe turn out to be reasonably satisfactory from a numerical standpoint, but many bad examples can also be given. [See Webb Miller, *SICOMP* **4** (1975), 105–107, for a survey of the literature on stability of fast polynomial evaluation, and for a demonstration that certain kinds of numerical stability cannot be guaranteed for some families of high-speed algorithms.]

<!-- [Vol. 2 | Book Page 486 | PDF Page 498] -->
Throughout this section we will act as if the variable $x$ were a single number. But it is important to keep in mind that most of the methods we will discuss are valid also when the variables are large objects like multiprecision numbers, polynomials, or matrices. In such cases efficient formulas lead to even bigger payoffs, especially when we can reduce the number of multiplications.

A beginning programmer will often evaluate the polynomial (1) in a manner that corresponds directly to its conventional textbook form: First $u_n x^n$ is calculated, then $u_{n-1} x^{n-1}$, $\ldots$, $u_1 x$, and finally all of the terms of (1) are added together. But even if the efficient methods of Section 4.6.3 are used to evaluate the powers of $x$ in this approach, the resulting calculation is needlessly slow unless nearly all of the coefficients $u_k$ are zero. If the coefficients are all nonzero, an obvious alternative would be to evaluate (1) from right to left, computing the values of $x^k$ and $u_k x^k + \cdots + u_0$ for $k = 1$, $\ldots$, $n$. Such a process involves $2n - 1$ multiplications and $n$ additions, and it might also require further instructions to store and retrieve intermediate results from memory.

**Horner's rule.** One of the first things a novice programmer is usually taught is an elegant way to rearrange this computation, by evaluating $u(x)$ as follows:
$$
u(x) = \bigl(\ldots (u_n x + u_{n-1})x + \cdots\bigr)x + u_0. \tag{2}
$$
Start with $u_n$, multiply by $x$, add $u_{n-1}$, multiply by $x$, $\ldots$, multiply by $x$, add $u_0$. This form of the computation is usually called "Horner's rule"; we have already seen it used in connection with radix conversion in Section 4.4. The entire process requires $n$ multiplications and $n$ additions, minus one addition for each coefficient that is zero. Furthermore, there is no need to store partial results, since each quantity arising during the calculation is used immediately after it has been computed.

W. G. Horner gave this rule early in the nineteenth century [*Philosophical Transactions*, Royal Society of London **109** (1819), 308–335] in connection with a procedure for calculating polynomial roots. The fame of the latter method [see J. L. Coolidge, *Mathematics of Great Amateurs* (Oxford, 1949), Chapter 15] accounts for the fact that Horner's name has been attached to (2); but actually Isaac Newton had made use of the same idea more than 150 years earlier. For example, in a well-known work entitled *De Analysi per Æquationes Infinitas*, originally written in 1669, Newton wrote
$$
\overline{\overline{\overline{y - 4} \times y : + \,5} \times y : - \,12} \times y : + \,17
$$
for the polynomial $y^4 - 4y^3 + 5y^2 - 12y + 17$, while illustrating what later came to be known as Newton's method for rootfinding. This clearly shows the idea of (2), since he often denoted grouping by using horizontal lines and colons instead of parentheses. Newton had been using the idea for several years in unpublished notes. [See *The Mathematical Papers of Isaac Newton*, edited by D. T. Whiteside, **1** (1967), 490, 531; **2** (1968), 222.] Independently, a method equivalent to Horner's had in fact been used in 13th-century China by Ch'in Chiu Shao [see Y. Mikami, *The Development of Mathematics in China and Japan* (1913), 73–77].

<!-- [Vol. 2 | Book Page 487 | PDF Page 499] -->
Several generalizations of Horner's rule have been suggested. Let us first consider evaluating $u(z)$ when $z$ is a complex number, while the coefficients $u_k$ are real. In particular, when $z = e^{i\theta} = \cos\theta + i\sin\theta$, the polynomial $u(z)$ is essentially two Fourier series,
$$
(u_0 + u_1 \cos\theta + \cdots + u_n \cos n\theta) + i(u_1 \sin\theta + \cdots + u_n \sin n\theta).
$$
Complex addition and multiplication can obviously be reduced to a sequence of ordinary operations on real numbers:
$$
\begin{array}{lll}
\text{real} + \text{complex} & \text{requires} & 1\text{ addition} \\
\text{complex} + \text{complex} & \text{requires} & 2\text{ additions} \\
\text{real} \times \text{complex} & \text{requires} & 2\text{ multiplications} \\
\text{complex} \times \text{complex} & \text{requires} & 4\text{ multiplications, } 2\text{ additions} \\
& \multicolumn{1}{r}{\text{or}} & 3\text{ multiplications, } 5\text{ additions}
\end{array}
$$
(See exercise 41. Subtraction is considered here as if it were equivalent to addition.) Therefore Horner's rule (2) uses either $4n - 2$ multiplications and $3n - 2$ additions or $3n - 1$ multiplications and $6n - 5$ additions to evaluate $u(z)$ when $z = x + iy$ is complex. Actually $2n - 4$ of these additions can be saved, since we are multiplying by the same number $z$ each time. An alternative procedure for evaluating $u(x + iy)$ is to let
$$
\begin{alignedat}{4}
a_1 &= u_n, &\qquad b_1 &= u_{n-1}, &\qquad r &= x + x, &\qquad s &= x^2 + y^2; \\
a_j &= b_{j-1} + r a_{j-1}, &\qquad b_j &= u_{n-j} - s a_{j-1}, &\qquad 1 &< j \le n.
\end{alignedat}
\tag{3}
$$
Then it is easy to prove by induction that $u(z) = z a_n + b_n$. This scheme [*BIT* **5** (1965), 142; see also G. Goertzel, *AMM* **65** (1958), 34–35] requires only $2n + 2$ multiplications and $2n + 1$ additions, so it is an improvement over Horner's rule when $n \ge 3$. In the case of Fourier series, when $z = e^{i\theta}$, we have $s = 1$, so the number of multiplications drops to $n + 1$. The moral of this story is that a good programmer does not make indiscriminate use of the built-in complex-arithmetic features of high-level programming languages.

Consider the process of dividing the polynomial $u(x)$ by $x - x_0$, using Algorithm 4.6.1D to obtain $u(x) = (x - x_0)q(x) + r(x)$; here $\deg(r) < 1$, so $r(x)$ is a constant independent of $x$, and $u(x_0) = 0 \cdot q(x_0) + r = r$. An examination of this division process reveals that the computation is essentially the same as Horner's rule for evaluating $u(x_0)$. Similarly, if we divide $u(z)$ by the polynomial $(z - z_0)(z - \bar{z}_0) = z^2 - 2x_0 z + x_0^2 + y_0^2$, the resulting computation turns out to be equivalent to (3); we obtain $u(z) = (z - z_0)(z - \bar{z}_0)q(z) + a_n z + b_n$, hence $u(z_0) = a_n z_0 + b_n$.

In general, if we divide $u(x)$ by $f(x)$ to obtain $u(x) = f(x)q(x) + r(x)$, and if $f(x_0) = 0$, we have $u(x_0) = r(x_0)$; this observation leads to further generalizations of Horner's rule. For example, we may let $f(x) = x^2 - x_0^2$; this yields the "second-order" Horner's rule
$$
\begin{aligned}
u(x) &= \bigl(\ldots (u_{2\lfloor n/2 \rfloor} x^2 + u_{2\lfloor n/2 \rfloor - 2})x^2 + \cdots\bigr)x^2 + u_0 \\
&\qquad + \bigl((\ldots (u_{2\lceil n/2 \rceil - 1} x^2 + u_{2\lceil n/2 \rceil - 3})x^2 + \cdots)x^2 + u_1\bigr)x.
\end{aligned}
\tag{4}
$$

<!-- [Vol. 2 | Book Page 488 | PDF Page 500] -->
The second-order rule uses $n + 1$ multiplications and $n$ additions (see exercise 5); so it is no improvement over Horner's rule from this standpoint. But there are at least two circumstances in which (4) is useful: If we want to evaluate both $u(x)$ and $u(-x)$, this approach yields $u(-x)$ with just one more addition operation; two values can be obtained almost as cheaply as one. Moreover, if we have a computer that allows parallel computations, the two lines of (4) may be evaluated independently, so we save about half the running time.

When our computer allows parallel computation on $k$ arithmetic units at once, a "$k$th-order" Horner's rule (obtained in a similar manner from $f(x) = x^k - x_0^k$) may be used. Another attractive method for parallel computation has been suggested by G. Estrin [*Proc. Western Joint Computing Conf.* **17** (1960), 33–40]; for $n = 7$, Estrin's method is:
$$
\begin{array}{ccccc}
\text{Processor 1} & \text{Processor 2} & \text{Processor 3} & \text{Processor 4} & \text{Processor 5} \\[4pt]
a_1 = u_7 x + u_6 & b_1 = u_5 x + u_4 & c_1 = u_3 x + u_2 & d_1 = u_1 x + u_0 & x^2 \\
a_2 = a_1 x^2 + b_1 & & c_2 = c_1 x^2 + d_1 & & x^4 \\
a_3 = a_2 x^4 + c_2 & & & &
\end{array}
$$
Here $a_3 = u(x)$. However, an interesting analysis by W. S. Dorn [*IBM J. Res. and Devel.* **6** (1962), 239–245] shows that these methods might not actually be an improvement over the second-order rule, if each arithmetic unit must access a memory that communicates with only one processor at a time.

**Tabulating polynomial values.** If we wish to evaluate an $n$th degree polynomial at many points in an arithmetic progression (that is, if we want to calculate $u(x_0)$, $u(x_0 + h)$, $u(x_0 + 2h)$, $\ldots$), the process can be reduced to addition only, after the first few steps. For if we start with any sequence of numbers $(\alpha_0, \alpha_1, \ldots, \alpha_n)$ and apply the transformation
$$
\alpha_0 \leftarrow \alpha_0 + \alpha_1, \quad \alpha_1 \leftarrow \alpha_1 + \alpha_2, \quad \ldots, \quad \alpha_{n-1} \leftarrow \alpha_{n-1} + \alpha_n, \tag{5}
$$
we find that $k$ applications of (5) yields
$$
\alpha_j^{(k)} = \binom{k}{0}\beta_j + \binom{k}{1}\beta_{j+1} + \binom{k}{2}\beta_{j+2} + \cdots, \qquad 0 \le j \le n,
$$
where $\beta_j$ denotes the initial value of $\alpha_j$ and $\beta_j = 0$ for $j > n$. In particular,
$$
\alpha_0^{(k)} = \binom{k}{0}\beta_0 + \binom{k}{1}\beta_1 + \cdots + \binom{k}{n}\beta_n \tag{6}
$$
is a polynomial of degree $n$ in $k$. By properly choosing the $\beta$'s, as shown in exercise 7, we can set things up so that this quantity $\alpha_0^{(k)}$ is the desired value $u(x_0 + kh)$, for all $k$. In other words, each execution of the $n$ additions in (5) will produce the next value of the given polynomial.

*Caution:* Rounding errors can accumulate after many repetitions of (5), and an error in $\alpha_j$ produces a corresponding error in the coefficients of $x^0$, $\ldots$, $x^j$ in the polynomial being computed. Therefore the values of the $\alpha$'s should be "refreshed" after a large number of iterations.

<!-- [Vol. 2 | Book Page 489 | PDF Page 501] -->
**Derivatives and changes of variable.** Sometimes we want to find the coefficients of $u(x + x_0)$, given a constant $x_0$ and the coefficients of $u(x)$. For example, if $u(x) = 3x^2 + 2x - 1$, then $u(x - 2) = 3x^2 - 10x + 7$. This is analogous to a radix conversion problem, converting from base $x$ to base $x + 2$. By Taylor's theorem, the new coefficients are given by the derivatives of $u(x)$ at $x = x_0$, namely
$$
u(x + x_0) = u(x_0) + u'(x_0)x + \bigl(u''(x_0)/2!\bigr)x^2 + \cdots + \bigl(u^{(n)}(x_0)/n!\bigr)x^n, \tag{7}
$$
so the problem is equivalent to evaluating $u(x)$ and all its derivatives.

If we write $u(x) = q(x)(x - x_0) + r$, then $u(x + x_0) = q(x + x_0)x + r$; so $r$ is the constant coefficient of $u(x + x_0)$, and the problem reduces to finding the coefficients of $q(x + x_0)$, where $q(x)$ is a known polynomial of degree $n - 1$. Thus the following algorithm is indicated:

- **H1.** Set $v_j \leftarrow u_j$ for $0 \le j \le n$.
- **H2.** For $k = 0, 1, \ldots, n - 1$ (in this order), set $v_j \leftarrow v_j + x_0 v_{j+1}$ for $j = n - 1, \ldots, k + 1, k$ (in this order). $\blacksquare$

At the conclusion of step H2 we have $u(x + x_0) = v_n x^n + \cdots + v_1 x + v_0$. This procedure was a principal part of Horner's root-finding method, and when $k = 0$ it is exactly rule (2) for evaluating $u(x_0)$.

Horner's method requires $(n^2 + n)/2$ multiplications and $(n^2 + n)/2$ additions; but notice that if $x_0 = 1$ we avoid all of the multiplications. Fortunately we can reduce the general problem to the case $x_0 = 1$ by introducing comparatively few multiplications and divisions:

- **S1.** Compute and store the values $x_0^2, \ldots, x_0^n$.
- **S2.** Set $v_j \leftarrow u_j x_0^j$ for $0 \le j \le n$. (Now $v(x) = u(x_0 x)$.)
- **S3.** Perform step H2 but with $x_0 = 1$. (Now $v(x) = u\bigl(x_0(x + 1)\bigr) = u(x_0 x + x_0)$.)
- **S4.** Set $v_j \leftarrow v_j / x_0^j$ for $0 < j \le n$. (Now $v(x) = u(x + x_0)$ as desired.) $\blacksquare$

This idea, due to M. Shaw and J. F. Traub [*JACM* **21** (1974), 161–167], has the same number of additions and the same numerical stability as Horner's method, but it needs only $2n - 1$ multiplications and $n - 1$ divisions. About $\frac{1}{2}n$ of these multiplications can, in turn, be avoided (see exercise 6).

If we want only the first few or the last few derivatives, Shaw and Traub have observed that there are further ways to save time. For example, if we just want to evaluate $u(x)$ and $u'(x)$, we can do the job with $2n - 1$ additions and about $n + \sqrt{2n}$ multiplications/divisions as follows:

- **D1.** Compute and store the values $x^2, x^3, \ldots, x^t, x^{2t}$, where $t = \lceil \sqrt{n/2}\,\rceil$.
- **D2.** Set $v_j \leftarrow u_j x^{f(j)}$ for $0 \le j \le n$, where $f(j) = t - 1 - ((n - 1 - j) \bmod 2t)$ for $0 \le j < n$, and $f(n) = t$.
- **D3.** Set $v_j \leftarrow v_j + v_{j+1} x^{g(j)}$ for $j = n - 1, \ldots, 1, 0$; here $g(j) = 2t$ when $n - 1 - j$ is a positive multiple of $2t$, otherwise $g(j) = 0$ and the multiplication by $x^{g(j)}$ need not be done.
- **D4.** Set $v_j \leftarrow v_j + v_{j+1} x^{g(j)}$ for $j = n - 1, \ldots, 2, 1$. Now $v_0 / x^{f(0)} = u(x)$ and $v_1 / x^{f(1)} = u'(x)$. $\blacksquare$

<!-- [Vol. 2 | Book Page 490 | PDF Page 502] -->
**Adaptation of coefficients.** Let us now return to our original problem of evaluating a given polynomial $u(x)$ as rapidly as possible, for "random" values of $x$. The importance of this problem is due partly to the fact that standard functions such as $\sin x$, $\cos x$, $e^x$, etc., are usually computed by subroutines that rely on the evaluation of certain polynomials; such polynomials are evaluated so often, it is desirable to find the fastest possible way to do the computation.

Arbitrary polynomials of degree five and higher can be evaluated with fewer operations than Horner's rule requires, if we first "adapt" or "precondition" the coefficients $u_0$, $u_1$, $\ldots$, $u_n$. This adaptation process might involve a lot of work, as explained below; but the preliminary calculation is not wasted, since it must be done only once while the polynomial will be evaluated many times. For examples of "adapted" polynomials for standard functions, see V. Y. Pan, *USSR Computational Math. and Math. Physics* **2** (1963), 137–146.

The simplest case for which adaptation of coefficients is helpful occurs for a fourth degree polynomial:
$$
u(x) = u_4 x^4 + u_3 x^3 + u_2 x^2 + u_1 x + u_0, \qquad u_4 \ne 0. \tag{8}
$$
This equation can be rewritten in a form originally suggested by T. S. Motzkin,
$$
y = (x + \alpha_0)x + \alpha_1, \qquad u(x) = \bigl((y + x + \alpha_2)y + \alpha_3\bigr)\alpha_4, \tag{9}
$$
for suitably "adapted" coefficients $\alpha_0$, $\alpha_1$, $\alpha_2$, $\alpha_3$, $\alpha_4$. The computation in this scheme involves three multiplications, five additions, and (on a one-accumulator machine like `MIX`) one instruction to store the partial result $y$ into temporary storage. By comparison with Horner's rule, we have traded a multiplication for an addition and a possible storage command. Even this comparatively small savings is worthwhile if the polynomial is to be evaluated often. (Of course, if the time for multiplication is comparable to the time for addition, (9) gives no improvement; we will see that a general fourth-degree polynomial always requires at least eight arithmetic operations for its evaluation.)

By equating coefficients in (8) and (9), we obtain formulas for computing the $\alpha_j$'s in terms of the $u_k$'s:
$$
\begin{alignedat}{3}
\alpha_0 &= \tfrac{1}{2}(u_3/u_4 - 1), &\qquad \beta &= u_2/u_4 - \alpha_0(\alpha_0 + 1), &\qquad \alpha_1 &= u_1/u_4 - \alpha_0\beta, \\
\alpha_2 &= \beta - 2\alpha_1, &\qquad \alpha_3 &= u_0/u_4 - \alpha_1(\alpha_1 + \alpha_2), &\qquad \alpha_4 &= u_4.
\end{alignedat}
\tag{10}
$$
A similar scheme, which evaluates a fourth-degree polynomial in the same number of steps as (9), appears in exercise 18; this alternative method will give greater numerical accuracy than (9) in certain cases, although it yields poorer accuracy in others.

Polynomials that arise in practice often have a rather small leading coefficient, so that the division by $u_4$ in (10) leads to instability. In such a case it is usually preferable to replace $x$ by $|u_4|^{1/4}x$ as the first step, reducing (8) to a polynomial whose leading coefficient is $\pm 1$. A similar transformation applies to polynomials of higher degrees. This idea is due to C. T. Fike [*CACM* **10** (1967), 175–178], who has presented several interesting examples.

<!-- [Vol. 2 | Book Page 491 | PDF Page 503] -->
Any polynomial of the fifth degree may be evaluated using four multiplications, six additions, and one storing, by using the rule $u(x) = U(x)x + u_0$, where $U(x) = u_5 x^4 + u_4 x^3 + u_3 x^2 + u_2 x + u_1$ is evaluated as in (9). Alternatively, we can do the evaluation with four multiplications, five additions, and three storings, if the calculations take the form
$$
y = (x + \alpha_0)^2, \qquad u(x) = \bigl(((y + \alpha_1)y + \alpha_2)(x + \alpha_3) + \alpha_4\bigr)\alpha_5. \tag{11}
$$
The determination of the $\alpha$'s this time requires the solution of a cubic equation (see exercise 19).

On many computers the number of "storing" operations required by (11) is less than $3$; for example, we may be able to compute $(x + \alpha_0)^2$ without storing $x + \alpha_0$. In fact, most computers nowadays have more than one arithmetic register for floating point calculations, so we can avoid storing altogether. Because of the wide variety of features available for arithmetic on different computers, we shall henceforth in this section count only the arithmetic operations, not the operations of storing and loading an accumulator. The computation schemes can usually be adapted to any particular computer in a straightforward manner, so that very few of these auxiliary operations are necessary; on the other hand, it must be remembered that overhead costs might well overshadow the fact that we are saving a multiplication or two, especially if the machine code is being produced by a compiler that does not optimize.

A polynomial $u(x) = u_6 x^6 + \cdots + u_1 x + u_0$ of degree six can always be evaluated using four multiplications and seven additions, with the scheme
$$
\begin{gathered}
z = (x + \alpha_0)x + \alpha_1, \qquad w = (x + \alpha_2)z + \alpha_3, \\
u(x) = \bigl((w + z + \alpha_4)w + \alpha_5\bigr)\alpha_6.
\end{gathered}
\tag{12}
$$
[See D. E. Knuth, *CACM* **5** (1962), 595–599.] This saves two of the six multiplications required by Horner's rule. Here again we must solve a cubic equation: Since $\alpha_6 = u_6$, we may assume that $u_6 = 1$. Under this assumption, let
$$
\begin{gathered}
\beta_1 = (u_5 - 1)/2, \qquad \beta_2 = u_4 - \beta_1(\beta_1 + 1), \\
\beta_3 = u_3 - \beta_1\beta_2, \qquad \beta_4 = \beta_1 - \beta_2, \qquad \beta_5 = u_2 - \beta_1\beta_3.
\end{gathered}
$$
Let $\beta_6$ be a real root of the cubic equation
$$
2y^3 + (2\beta_4 - \beta_2 + 1)y^2 + (2\beta_5 - \beta_2\beta_4 - \beta_3)y + (u_1 - \beta_2\beta_5) = 0. \tag{13}
$$
(This equation always has a real root, since the polynomial on the left approaches $+\infty$ for large positive $y$, and it approaches $-\infty$ for large negative $y$; it must assume the value zero somewhere in between.) Now if we define
$$
\beta_7 = \beta_6^2 + \beta_4\beta_6 + \beta_5, \qquad \beta_8 = \beta_3 - \beta_6 - \beta_7,
$$
we have finally
$$
\begin{alignedat}{3}
\alpha_0 &= \beta_2 - 2\beta_6, &\qquad \alpha_2 &= \beta_1 - \alpha_0, &\qquad \alpha_1 &= \beta_6 - \alpha_0\alpha_2, \\
\alpha_3 &= \beta_7 - \alpha_1\alpha_2, &\qquad \alpha_4 &= \beta_8 - \beta_7 - \alpha_1, &\qquad \alpha_5 &= u_0 - \beta_7\beta_8.
\end{alignedat}
\tag{14}
$$

<!-- [Vol. 2 | Book Page 492 | PDF Page 504] -->
We can illustrate this procedure with a contrived example: Suppose that we want to evaluate $x^6 + 13x^5 + 49x^4 + 33x^3 - 61x^2 - 37x + 3$. We obtain $\alpha_6 = 1$, $\beta_1 = 6$, $\beta_2 = 7$, $\beta_3 = -9$, $\beta_4 = -1$, $\beta_5 = -7$, and so we meet with the cubic equation
$$
2y^3 - 8y^2 + 2y + 12 = 0. \tag{15}
$$
This equation has $\beta_6 = 2$ as a root, and we continue to find
$$
\begin{gathered}
\beta_7 = -5, \qquad \beta_8 = -6, \\
\alpha_0 = 3, \quad \alpha_2 = 3, \quad \alpha_1 = -7, \quad \alpha_3 = 16, \quad \alpha_4 = 6, \quad \alpha_5 = -27.
\end{gathered}
$$
The resulting scheme is therefore
$$
z = (x + 3)x - 7, \qquad w = (x + 3)z + 16, \qquad u(x) = (w + z + 6)w - 27.
$$
By sheer coincidence the quantity $x + 3$ appears twice here, so we have found a method that uses three multiplications and six additions.

Another method for handling sixth-degree equations has been suggested by V. Y. Pan [*Problemy Kibernetiki* **5** (1961), 17–29]. His method requires one more addition operation, but it involves only rational operations in the preliminary steps; no cubic equation needs to be solved. We may proceed as follows:
$$
\begin{gathered}
z = (x + \alpha_0)x + \alpha_1, \qquad w = z + x + \alpha_2, \\
u(x) = \bigl(((z - x + \alpha_3)w + \alpha_4)z + \alpha_5\bigr)\alpha_6.
\end{gathered}
\tag{16}
$$
To determine the $\alpha$'s, we divide the polynomial once again by $u_6 = \alpha_6$ so that $u(x)$ becomes monic. It can then be verified that $\alpha_0 = u_5/3$ and that
$$
\alpha_1 = (u_1 - \alpha_0 u_2 + \alpha_0^2 u_3 - \alpha_0^3 u_4 + 2\alpha_0^5)/(u_3 - 2\alpha_0 u_4 + 5\alpha_0^3). \tag{17}
$$
Note that Pan's method requires that the denominator in (17) does not vanish. In other words, (16) can be used only when
$$
27u_3 u_6^2 - 18u_6 u_5 u_4 + 5u_5^3 \ne 0; \tag{18}
$$
in fact, this quantity should not be so small that $\alpha_1$ becomes too large. Once $\alpha_1$ has been determined, the remaining $\alpha$'s may be determined from the equations
$$
\begin{aligned}
\beta_1 &= 2\alpha_0, & \beta_2 &= u_4 - \alpha_0\beta_1 - \alpha_1, \\
\beta_3 &= u_3 - \alpha_0\beta_2 - \alpha_1\beta_1, & \beta_4 &= u_2 - \alpha_0\beta_3 - \alpha_1\beta_2, \\
\alpha_3 &= \tfrac{1}{2}\bigl(\beta_3 - (\alpha_0 - 1)\beta_2 + (\alpha_0 - 1)(\alpha_0^2 - 1)\bigr) - \alpha_1, \span\span \\
\alpha_2 &= \beta_2 - (\alpha_0^2 - 1) - \alpha_3 - 2\alpha_1, & \alpha_4 &= \beta_4 - (\alpha_2 + \alpha_1)(\alpha_3 + \alpha_1), \\
\alpha_5 &= u_0 - \alpha_1\beta_4.
\end{aligned}
\tag{19}
$$

We have discussed the cases of degree $n = 4$, $5$, $6$ in detail because the smaller values of $n$ arise most frequently in applications. Let us now consider a general evaluation scheme for $n$th degree polynomials, a method that involves at most $\lfloor n/2 \rfloor + 2$ multiplications and $n$ additions.

<!-- [Vol. 2 | Book Page 493 | PDF Page 505] -->
**Theorem E.** *Every $n$th degree polynomial (1) with real coefficients, $n \ge 3$, can be evaluated by the scheme*
$$
\begin{gathered}
y = x + c, \qquad w = y^2; \qquad z = \begin{cases}
(u_n y + \alpha_0)y + \beta_0, & n\text{ even,} \\
u_n y + \beta_0, & n\text{ odd,}
\end{cases} \\
u(x) = \bigl(\ldots \bigl((z(w - \alpha_1) + \beta_1)(w - \alpha_2) + \beta_2\bigr) \ldots\bigr)(w - \alpha_m) + \beta_m,
\end{gathered}
\tag{20}
$$
*for suitable real parameters $c$, $\alpha_k$ and $\beta_k$, where $m = \lceil n/2 \rceil - 1$. In fact, it is possible to select these parameters so that $\beta_m = 0$.*

*Proof.* Let us first examine the circumstances under which the $\alpha$'s and $\beta$'s can be chosen in (20), if $c$ is fixed. Let
$$
p(x) = u(x - c) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0. \tag{21}
$$
We want to show that $p(x)$ has the form $p_1(x)(x^2 - \alpha_m) + \beta_m$ for some polynomial $p_1(x)$ and some constants $\alpha_m$, $\beta_m$. If we divide $p(x)$ by $x^2 - \alpha_m$, we can see that the remainder $\beta_m$ is a constant only if the auxiliary polynomial
$$
q(x) = a_{2m+1} x^m + a_{2m-1} x^{m-1} + \cdots + a_1, \tag{22}
$$
formed from every odd-numbered coefficient of $p(x)$, is a multiple of $x - \alpha_m$. Conversely, if $q(x)$ has $x - \alpha_m$ as a factor, then $p(x) = p_1(x)(x^2 - \alpha_m) + \beta_m$, for some constant $\beta_m$ that may be determined by division.

Similarly, we want $p_1(x)$ to have the form $p_2(x)(x^2 - \alpha_{m-1}) + \beta_{m-1}$, and this is the same as saying that $q(x)/(x - \alpha_m)$ is a multiple of $x - \alpha_{m-1}$; for if $q_1(x)$ is the polynomial corresponding to $p_1(x)$ as $q(x)$ corresponds to $p(x)$, we have $q_1(x) = q(x)/(x - \alpha_m)$. Continuing in the same way, we find that the parameters $\alpha_1$, $\beta_1$, $\ldots$, $\alpha_m$, $\beta_m$ will exist if and only if
$$
q(x) = a_{2m+1}(x - \alpha_1) \ldots (x - \alpha_m). \tag{23}
$$
In other words, either $q(x)$ is identically zero (and this can happen only when $n$ is even), or else $q(x)$ is an $m$th degree polynomial having all real roots.

Now we have a surprising fact discovered by J. Eve [*Numer. Math.* **6** (1964), 17–21]: *If $p(x)$ has at least $n - 1$ complex roots whose real parts are all nonnegative, or all nonpositive, then the corresponding polynomial $q(x)$ is identically zero or has all real roots.* (See exercise 23.) Since $u(x) = 0$ if and only if $p(x + c) = 0$, we need merely choose the parameter $c$ large enough that at least $n - 1$ of the roots of $u(x) = 0$ have a real part $\ge -c$, and (20) will apply whenever $a_{n-1} = u_{n-1} - nc u_n \ne 0$.

We can also determine $c$ so that these conditions are fulfilled and also that $\beta_m = 0$. First the $n$ roots of $u(x) = 0$ are determined. If $a + bi$ is a root having the largest or the smallest real part, and if $b \ne 0$, let $c = -a$ and $\alpha_m = -b^2$; then $x^2 - \alpha_m$ is a factor of $u(x - c)$. If the root with smallest or largest real part is real, but the root with *second* smallest (or second largest) real part is nonreal, the same transformation applies. If the two roots with smallest (or largest) real parts are both real, they can be expressed in the form $a - b$ and $a + b$, respectively; let $c = -a$ and $\alpha_m = b^2$. Again $x^2 - \alpha_m$ is a factor of $u(x - c)$. (Still other values

<!-- [Vol. 2 | Book Page 494 | PDF Page 506] -->
of $c$ are often possible; see exercise 24.) The coefficient $a_{n-1}$ will be nonzero for at least one of these alternatives, unless $q(x)$ is identically zero. $\blacksquare$

Note that this method of proof usually gives at least two values of $c$, and we also have the chance to permute $\alpha_1$, $\ldots$, $\alpha_{m-1}$ in $(m - 1)!$ ways. Some of these alternatives may give more desirable numerical accuracy than others.

Questions of numerical accuracy do not arise, of course, when we are working with integers modulo $m$ instead of with real numbers. Scheme (9) works for $n = 4$ when $m$ is relatively prime to $2u_4$, and (16) works for $n = 6$ when $m$ is relatively prime to $6u_6$ and to the denominator of (17). Exercise 44 shows that $n/2 + O(\log n)$ multiplications and $O(n)$ additions suffice for any monic $n$th degree polynomial modulo any $m$.

**\*Polynomial chains.** Now let us consider questions of optimality. What are the *best possible* schemes for evaluating polynomials of various degrees, in terms of the minimum possible number of arithmetic operations? This question was first analyzed by A. M. Ostrowski in the case that no preliminary adaptation of coefficients is allowed [*Studies in Mathematics and Mechanics Presented to R. von Mises* (New York: Academic Press, 1954), 40–48], and by T. S. Motzkin in the case of adapted coefficients [see *Bull. Amer. Math. Soc.* **61** (1955), 163].

In order to investigate this question, we can extend Section 4.6.3's concept of addition chains to the notion of *polynomial chains*. A polynomial chain is a sequence of the form
$$
x = \lambda_0, \quad \lambda_1, \quad \ldots, \quad \lambda_r = u(x), \tag{24}
$$
where $u(x)$ is some polynomial in $x$, and for $1 \le i \le r$
$$
\begin{alignedat}{2}
\text{either }\lambda_i &= (\pm \lambda_j) \circ \lambda_k, &\qquad 0 &\le j, k < i, \\
\text{or }\lambda_i &= \alpha_j \circ \lambda_k, &\qquad 0 &\le k < i.
\end{alignedat}
\tag{25}
$$
Here "$\circ$" denotes any of the three operations "$+$", "$-$", or "$\times$", and $\alpha_j$ denotes a so-called parameter. Steps of the first kind are called *chain steps*, and steps of the second kind are called *parameter steps*. We shall assume that a different parameter $\alpha_j$ is used in each parameter step; if there are $s$ parameter steps, they should involve $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ in this order.

It follows that the polynomial $u(x)$ at the end of the chain has the form
$$
u(x) = q_n x^n + \cdots + q_1 x + q_0, \tag{26}
$$
where $q_n$, $\ldots$, $q_1$, $q_0$ are polynomials in $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ with integer coefficients. We shall interpret the parameters $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ as real numbers, and we shall therefore restrict ourselves to considering the evaluation of polynomials with real coefficients. The *result set* $R$ of a polynomial chain is defined to be the set of all vectors $(q_n, \ldots, q_1, q_0)$ of real numbers that occur as $\alpha_1$, $\alpha_2$, $\ldots$, $\alpha_s$ independently assume all possible real values.

If for every choice of $t + 1$ distinct integers $j_0$, $\ldots$, $j_t \in \{0, 1, \ldots, n\}$ there is a nonzero multivariate polynomial $f_{j_0\ldots j_t}$ with integer coefficients such that $f_{j_0\ldots j_t}(q_{j_0}, \ldots, q_{j_t}) = 0$ for all $(q_n, \ldots, q_1, q_0)$ in $R$, let us say that the result

<!-- [Vol. 2 | Book Page 495 | PDF Page 507] -->
set $R$ has *at most $t$ degrees of freedom*, and that the chain (24) has at most $t$ degrees of freedom. We also say that the chain (24) *computes* a given polynomial $u(x) = u_n x^n + \cdots + u_1 x + u_0$ if $(u_n, \ldots, u_1, u_0)$ is in $R$. It follows that a polynomial chain with at most $n$ degrees of freedom cannot compute all $n$th degree polynomials (see exercise 27).

As an example of a polynomial chain, consider the following chain corresponding to Theorem E, when $n$ is odd:
$$
\left.
\begin{aligned}
\lambda_0 &= x \\
\lambda_1 &= \alpha_1 + \lambda_0 \\
\lambda_2 &= \lambda_1 \times \lambda_1 \\
\lambda_3 &= \alpha_2 \times \lambda_1 \\
\lambda_{1+3i} &= \alpha_{1+2i} + \lambda_{3i} \\
\lambda_{2+3i} &= \alpha_{2+2i} + \lambda_2 \\
\lambda_{3+3i} &= \lambda_{1+3i} \times \lambda_{2+3i}
\end{aligned}
\quad\right\}\quad 1 \le i < n/2. \tag{27}
$$
There are $\lfloor n/2 \rfloor + 2$ multiplications and $n$ additions; $\lfloor n/2 \rfloor + 1$ chain steps and $n + 1$ parameter steps. By Theorem E, the result set $R$ includes the set of all $(u_n, \ldots, u_1, u_0)$ with $u_n \ne 0$, so (27) computes all polynomials of degree $n$. We cannot prove that $R$ has at most $n$ degrees of freedom, since the result set has $n + 1$ independent components.

*A polynomial chain with $s$ parameter steps has at most $s$ degrees of freedom.* In a sense, this is obvious: We can't compute a function with $t$ degrees of freedom using fewer than $t$ arbitrary parameters. But this intuitive fact is not easy to prove formally; for example, there are continuous functions ("space-filling curves") that map the real line onto a plane, and such functions map a single parameter into two independent parameters. For our purposes, we need to verify that no polynomial functions with integer coefficients can have such a property; a proof appears in exercise 28.

Given this fact, we can proceed to prove the results we seek:

**Theorem M** (T. S. Motzkin, 1954). *A polynomial chain with $m > 0$ multiplications has at most $2m$ degrees of freedom.*

*Proof.* Let $\mu_1$, $\mu_2$, $\ldots$, $\mu_m$ be the $\lambda_i$'s of the chain that are multiplication operations. Then
$$
\mu_i = S_{2i-1} \times S_{2i} \quad\text{for } 1 \le i \le m \qquad\text{and}\qquad u(x) = S_{2m+1}, \tag{28}
$$
where each $S_j$ is a certain sum of $\mu$'s, $x$'s, and $\alpha$'s. Write $S_j = T_j + \beta_j$, where $T_j$ is a sum of $\mu$'s and $x$'s while $\beta_j$ is a sum of $\alpha$'s.

Now $u(x)$ is expressible as a polynomial in $x$, $\beta_1$, $\ldots$, $\beta_{2m+1}$ with integer coefficients. Since the $\beta$'s are expressible as linear functions of $\alpha_1$, $\ldots$, $\alpha_s$, the set of values represented by all real values of $\beta_1$, $\ldots$, $\beta_{2m+1}$ contains the result set of the chain. Therefore there are at most $2m + 1$ degrees of freedom; this can be improved to $2m$ when $m > 0$, as shown in exercise 30. $\blacksquare$

<!-- [Vol. 2 | Book Page 496 | PDF Page 508] -->
An example of the construction in the proof of Theorem M appears in exercise 25. A similar result can be proved for additions:

**Theorem A** (É. G. Belaga, 1958). *A polynomial chain containing $q$ additions and subtractions has at most $q + 1$ degrees of freedom.*

*Proof.* [*Problemy Kibernetiki* **5** (1961), 7–15.] Let $\kappa_1$, $\ldots$, $\kappa_q$ be the $\lambda_i$'s of the chain that correspond to addition or subtraction operations. Then
$$
\kappa_i = \pm T_{2i-1} \pm T_{2i} \quad\text{for } 1 \le i \le q \qquad\text{and}\qquad u(x) = T_{2q+1}, \tag{29}
$$
where each $T_j$ is a product of $\kappa$'s, $x$'s, and $\alpha$'s. We may write $T_j = A_j B_j$, where $A_j$ is a product of $\alpha$'s and $B_j$ is a product of $\kappa$'s and $x$'s. The following transformation may now be made to the chain, successively for $i = 1$, $2$, $\ldots$, $q$: Let $\beta_i = A_{2i} / A_{2i-1}$, so that $\kappa_i = A_{2i-1}(\pm B_{2i-1} \pm \beta_i B_{2i})$. Then change $\kappa_i$ to $\pm B_{2i-1} \pm \beta_i B_{2i}$, and replace each occurrence of $\kappa_i$ in future formulas $T_{2i+1}$, $T_{2i+2}$, $\ldots$, $T_{2q+1}$ by $A_{2i-1}\kappa_i$. (This replacement may change the values of $A_{2i+1}$, $A_{2i+2}$, $\ldots$, $A_{2q+1}$.)

After the transformation has been done for all $i$, let $\beta_{q+1} = A_{2q+1}$; then $u(x)$ can be expressed as a polynomial in $\beta_1$, $\ldots$, $\beta_{q+1}$, and $x$, with integer coefficients. We are almost ready to complete the proof, but we must be careful because the polynomials obtained as $\beta_1$, $\ldots$, $\beta_{q+1}$ range over all real values may not include all polynomials representable by the original chain (see exercise 26); it is possible to have $A_{2i-1} = 0$, for some values of the $\alpha$'s, and this makes $\beta_i$ undefined.

To complete the proof, let us observe that the result set $R$ of the original chain can be written $R = R_1 \cup R_2 \cup \cdots \cup R_q \cup R'$, where $R_i$ is the set of result vectors possible when $A_{2i-1} = 0$, and where $R'$ is the set of result vectors possible when all $\alpha$'s are nonzero. The discussion above proves that $R'$ has at most $q + 1$ degrees of freedom. If $A_{2i-1} = 0$, then $T_{2i-1} = 0$, so addition step $\kappa_i$ may be dropped to obtain another chain computing the result set $R_i$; by induction we see that each $R_i$ has at most $q$ degrees of freedom. Hence by exercise 29, $R$ has at most $q + 1$ degrees of freedom. $\blacksquare$

**Theorem C.** *If a polynomial chain (24) computes all $n$th degree polynomials $u(x) = u_n x^n + \cdots + u_0$, for some $n \ge 2$, then it includes at least $\lfloor n/2 \rfloor + 1$ multiplications and at least $n$ addition-subtractions.*

*Proof.* Let there be $m$ multiplication steps. By Theorem M, the chain has at most $2m$ degrees of freedom, so $2m \ge n + 1$. Similarly, by Theorem A there are $\ge n$ addition-subtractions. $\blacksquare$

This theorem states that no *single* method having fewer than $\lfloor n/2 \rfloor + 1$ multiplications or fewer than $n$ additions can evaluate all possible $n$th degree polynomials. The result of exercise 29 allows us to strengthen this and say that no finite collection of such polynomial chains will suffice for all polynomials of a given degree. Some special polynomials can, of course, be evaluated more efficiently; all we have really proved is that polynomials whose coefficients are *algebraically independent*, in the sense that they satisfy no nontrivial polynomial equation,

<!-- [Vol. 2 | Book Page 497 | PDF Page 509] -->
require $\lfloor n/2 \rfloor + 1$ multiplications and $n$ additions. Unfortunately the coefficients we deal with in computers are always rational numbers, so the theorems above don't really apply; in fact, exercise 42 shows that we can always get by with $O(\sqrt{n}\,)$ multiplications (and a possibly huge number of additions). From a practical standpoint, the bounds of Theorem C apply to "almost all" coefficients, and they seem to apply to all reasonable schemes for evaluation. Furthermore it is possible to obtain lower bounds corresponding to those of Theorem C even in the rational case: By strengthening the proofs above, V. Strassen has shown, for example, that the polynomial
$$
u(x) = \sum_{k=0}^n 2^{2^{k n^3}} x^k \tag{30}
$$
cannot be evaluated by any polynomial chain of length $< n^2/\lg n$ unless the chain has at least $\frac{1}{2}n - 2$ multiplications and $n - 4$ additions [*SICOMP* **3** (1974), 128–149]. The coefficients of (30) are very large; but it is also possible to find polynomials whose coefficients are just $0$s and $1$s, such that every polynomial chain computing them involves at least $\sqrt{n}/(4 \lg n)$ chain multiplications, for all sufficiently large $n$, even when the parameters $\alpha_j$ are allowed to be arbitrary complex numbers. [See R. J. Lipton, *SICOMP* **7** (1978), 61–69; C.-P. Schnorr, *Lecture Notes in Comp. Sci.* **53** (1977), 135–147.] Jean-Paul van de Wiele has shown that the evaluation of certain $0$–$1$ polynomials requires a total of at least $cn / \log n$ arithmetic operations, for some $c > 0$ [*FOCS* **19** (1978), 159–165].

A gap still remains between the lower bounds of Theorem C and the actual operation counts known to be achievable, except in the trivial case $n = 2$. Theorem E gives $\lfloor n/2 \rfloor + 2$ multiplications, not $\lfloor n/2 \rfloor + 1$, although it does achieve the minimum number of additions. Our special methods for $n = 4$ and $n = 6$ have the minimum number of multiplications, but one extra addition. When $n$ is odd, it is not difficult to prove that the lower bounds of Theorem C cannot be achieved simultaneously for both multiplications and additions; see exercise 33. For $n = 3$, $5$, and $7$, it is possible to show that at least $\lfloor n/2 \rfloor + 2$ multiplications are necessary. Exercises 35 and 36 show that the lower bounds of Theorem C cannot both be achieved when $n = 4$ or $n = 6$; thus the methods we have discussed are best possible, for $n < 8$. When $n$ is even, Motzkin proved that $\lfloor n/2 \rfloor + 1$ multiplications are sufficient, but his construction involves an indeterminate number of additions (see exercise 39). An optimal scheme for $n = 8$ was found by V. Y. Pan, who showed that $n + 1$ additions are necessary and sufficient for this case when there are $\lfloor n/2 \rfloor + 1$ multiplications; he also showed that $\lfloor n/2 \rfloor + 1$ multiplications and $n + 2$ additions will suffice for all even $n \ge 10$. Pan's paper [*STOC* **10** (1978), 162–172] also establishes the exact minimum number of multiplications and additions needed when calculations are done entirely with complex numbers instead of reals, for all degrees $n$. Exercise 40 discusses the interesting situation that arises for odd values of $n \ge 9$.

It is clear that the results we have obtained about chains for polynomials in a single variable can be extended without difficulty to multivariate polynomials.

<!-- [Vol. 2 | Book Page 498 | PDF Page 510] -->
For example, if we want to find an optimum scheme for polynomial evaluation *without* adaptation of coefficients, we can regard $u(x)$ as a polynomial in the $n + 2$ variables $x$, $u_n$, $\ldots$, $u_1$, $u_0$; exercise 38 shows that $n$ multiplications and $n$ additions are necessary in this case. Indeed, A. Borodin [*Theory of Machines and Computations*, edited by Z. Kohavi and A. Paz (New York: Academic Press, 1971), 45–58] has proved that Horner's rule (2) is essentially the *only* way to compute $u(x)$ in $2n$ operations without preconditioning.

With minor variations, the methods above can be extended to chains involving division, that is, to rational functions as well as polynomials. Curiously, the continued-fraction analog of Horner's rule now turns out to be optimal from an operation-count standpoint, if multiplication and division speeds are equal, even when preconditioning is allowed (see exercise 37).

Sometimes division is helpful during the evaluation of polynomials, even though polynomials are defined only in terms of multiplication and addition; we have seen examples of this in the Shaw–Traub algorithms for polynomial derivatives. Another example is the polynomial
$$
x^n + \cdots + x + 1;
$$
since this polynomial can be written $(x^{n+1} - 1)/(x - 1)$, we can evaluate it with $l(n + 1)$ multiplications (see Section 4.6.3), two subtractions, and one division, while techniques that avoid division seem to require about three times as many operations (see exercise 43).

**Special multivariate polynomials.** The *determinant* of an $n \times n$ matrix may be considered to be a polynomial in $n^2$ variables $x_{ij}$, $1 \le i, j \le n$. If $x_{11} \ne 0$, we have
$$
\det\begin{pmatrix}
x_{11} & x_{12} & \dots & x_{1n} \\
x_{21} & x_{22} & \dots & x_{2n} \\
x_{31} & x_{32} & \dots & x_{3n} \\
\vdots & \vdots & & \vdots \\
x_{n1} & x_{n2} & \dots & x_{nn}
\end{pmatrix} = x_{11} \det\begin{pmatrix}
x_{22} - (x_{21}/x_{11})x_{12} & \dots & x_{2n} - (x_{21}/x_{11})x_{1n} \\
x_{32} - (x_{31}/x_{11})x_{12} & \dots & x_{3n} - (x_{31}/x_{11})x_{1n} \\
\vdots & & \vdots \\
x_{n2} - (x_{n1}/x_{11})x_{12} & \dots & x_{nn} - (x_{n1}/x_{11})x_{1n}
\end{pmatrix}. \tag{31}
$$
The determinant of an $n \times n$ matrix may therefore be evaluated by evaluating the determinant of an $(n - 1) \times (n - 1)$ matrix and performing an additional $(n - 1)^2 + 1$ multiplications, $(n - 1)^2$ additions, and $n - 1$ divisions. Since a $2 \times 2$ determinant can be evaluated with two multiplications and one addition, we see that the determinant of almost all matrices (namely those for which no division by zero is needed) can be computed with at most $(2n^3 - 3n^2 + 7n - 6)/6$ multiplications, $(2n^3 - 3n^2 + n)/6$ additions, and $(n^2 - n - 2)/2$ divisions.

When zero occurs, the determinant is even easier to compute. For example, if $x_{11} = 0$ but $x_{21} \ne 0$, we have
$$
\det\begin{pmatrix}
0 & x_{12} & \dots & x_{1n} \\
x_{21} & x_{22} & \dots & x_{2n} \\
x_{31} & x_{32} & \dots & x_{3n} \\
\vdots & \vdots & & \vdots \\
x_{n1} & x_{n2} & \dots & x_{nn}
\end{pmatrix} = -x_{21} \det\begin{pmatrix}
x_{12} & \dots & x_{1n} \\
x_{32} - (x_{31}/x_{21})x_{22} & \dots & x_{3n} - (x_{31}/x_{21})x_{2n} \\
\vdots & & \vdots \\
x_{n2} - (x_{n1}/x_{21})x_{22} & \dots & x_{nn} - (x_{n1}/x_{21})x_{2n}
\end{pmatrix}. \tag{32}
$$

<!-- [Vol. 2 | Book Page 499 | PDF Page 511] -->
Here the reduction to an $(n - 1) \times (n - 1)$ determinant saves $n - 1$ of the multiplications and $n - 1$ of the additions used in (31), in compensation for the additional bookkeeping required to recognize this case. Thus any determinant can be evaluated with roughly $\frac{2}{3}n^3$ arithmetic operations (including division); this is remarkable, since it is a polynomial with $n!$ terms and $n$ variables in each term.

If we want to evaluate the determinant of a matrix with *integer* elements, the procedure of (31) and (32) appears to be unattractive since it requires rational arithmetic. However, we can use the method to evaluate the determinant $\bmod p$, for any prime $p$, since division $\bmod p$ is possible (exercise 4.5.2–16). If this is done for sufficiently many primes, the exact value of the determinant can be found as explained in Section 4.3.2, since Hadamard's inequality 4.6.1–(25) gives an upper bound on the magnitude.

The coefficients of the *characteristic polynomial* $\det(xI - X)$ of an $n \times n$ matrix $X$ can also be computed in $O(n^3)$ steps; see J. H. Wilkinson, *The Algebraic Eigenvalue Problem* (Oxford: Clarendon Press, 1965), 353–355, 410–411. Exercise 70 discusses an interesting division-free method that involves $O(n^4)$ steps.

The *permanent* of a matrix is a polynomial that is very similar to the determinant; the only difference is that all of its nonzero coefficients are $+1$. Thus we have
$$
\operatorname{per}\begin{pmatrix}
x_{11} & \dots & x_{1n} \\
\vdots & & \vdots \\
x_{n1} & \dots & x_{nn}
\end{pmatrix} = \sum x_{1j_1} x_{2j_2} \ldots x_{nj_n}, \tag{33}
$$
summed over all permutations $j_1 j_2 \ldots j_n$ of $\{1, 2, \ldots, n\}$. It would seem that this function should be even easier to compute than its more complicated-looking cousin, but no way to evaluate the permanent as efficiently as the determinant is known. Exercises 9 and 10 show that substantially fewer than $n!$ operations will suffice, for large $n$, but the execution time of all known methods still grows exponentially with the size of the matrix. In fact, Leslie G. Valiant has shown that it is as difficult to compute the permanent of a given $0$–$1$ matrix as it is to count the number of accepting computations of a nondeterministic polynomial-time Turing machine, if we ignore polynomial factors in the running time of the calculation. Therefore a polynomial-time evaluation algorithm for permanents would imply that scores of other well known problems that have resisted efficient solution would be solvable in polynomial time. On the other hand, Valiant proved that the permanent of an $n \times n$ integer matrix can be evaluated modulo $2^k$ in $O(n^{4k-3})$ steps for all $k \ge 2$. [See *Theoretical Comp. Sci.* **8** (1979), 189–201.]

Another fundamental operation involving matrices is, of course, *matrix multiplication*: If $X = (x_{ij})$ is an $m \times n$ matrix, $Y = (y_{jk})$ is an $n \times s$ matrix, and $Z = (z_{ik})$ is an $m \times s$ matrix, then the formula $Z = XY$ means that
$$
z_{ik} = \sum_{j=1}^n x_{ij} y_{jk}, \qquad 1 \le i \le m, \qquad 1 \le k \le s. \tag{34}
$$
This equation may be regarded as the computation of $ms$ simultaneous polynomials in $mn + ns$ variables; each polynomial is the "inner product" of two $n$-place

<!-- [Vol. 2 | Book Page 500 | PDF Page 512] -->
vectors. A straightforward calculation would involve $mns$ multiplications and $ms(n - 1)$ additions; but S. Winograd discovered in 1967 that there is a way to trade about half of the multiplications for additions:
$$
\begin{gathered}
z_{ik} = \sum_{1 \le j \le n/2} (x_{i,2j} + y_{2j-1,k})(x_{i,2j-1} + y_{2j,k}) - a_i - b_k + x_{in} y_{nk}[n\text{ odd}]; \\
a_i = \sum_{1 \le j \le n/2} x_{i,2j} x_{i,2j-1}; \qquad b_k = \sum_{1 \le j \le n/2} y_{2j-1,k} y_{2j,k}.
\end{gathered}
\tag{35}
$$
This scheme uses $\lceil n/2 \rceil ms + \lfloor n/2 \rfloor (m + s)$ multiplications and $(n + 2)ms + (\lfloor n/2 \rfloor - 1)(ms + m + s)$ additions or subtractions; the total number of operations has increased slightly, but the number of multiplications has roughly been halved. [See *IEEE Trans.* **C-17** (1968), 693–694.] Winograd's surprising construction led many people to look more closely at the problem of matrix multiplication, and it touched off widespread speculation that $n^3/2$ multiplications might be necessary to multiply $n \times n$ matrices, because of the somewhat similar lower bound that was known to hold for polynomials in one variable.

An even better scheme for large $n$ was discovered by Volker Strassen in 1968; he found a way to compute the product of $2 \times 2$ matrices with only seven multiplications, without relying on the commutativity of multiplication as in (35). Since $2n \times 2n$ matrices can be partitioned into four $n \times n$ matrices, his idea can be used recursively to obtain the product of $2^k \times 2^k$ matrices with only $7^k$ multiplications instead of $(2^k)^3 = 8^k$. The number of additions also grows as order $7^k$. Strassen's original $2 \times 2$ identity [*Numer. Math.* **13** (1969), 354–356] used $7$ multiplications and $18$ additions; S. Winograd later discovered the following more economical formula:
$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} A & C \\ B & D \end{pmatrix} = \begin{pmatrix} aA + bB & w + v + (a + b - c - d)D \\ w + u + d(B + C - A - D) & w + u + v \end{pmatrix}, \tag{36}
$$
where $u = (c - a)(C - D)$, $v = (c + d)(C - A)$, $w = aA + (c + d - a)(A + D - C)$. If intermediate results are appropriately saved, this involves $7$ multiplications and only $15$ additions; by induction on $k$, we can multiply $2^k \times 2^k$ matrices with $7^k$ multiplications and $5(7^k - 4^k)$ additions. The total number of operations needed to multiply $n \times n$ matrices has therefore been reduced from order $n^3$ to $O(n^{\lg 7}) = O(n^{2.8074})$. A similar reduction applies also to the evaluation of determinants and matrix inverses; see J. R. Bunch and J. E. Hopcroft, *Math. Comp.* **28** (1974), 231–236.

Strassen's exponent $\lg 7$ resisted numerous attempts at improvement until 1978, when Viktor Pan discovered that it could be lowered to $\log_{70} 143640 \approx 2.795$ (see exercise 60). This new breakthrough led to further intensive analysis of the problem, and the combined efforts of D. Bini, M. Capovani, D. Coppersmith, G. Lotti, F. Romani, A. Schönhage, V. Pan, and S. Winograd, produced a dramatic reduction in the asymptotic running time. Exercises 60–67 discuss some of the interesting techniques by which such upper bounds have been established; in particular, exercise 66 contains a reasonably simple proof that $O(n^{2.55})$

<!-- [Vol. 2 | Book Page 501 | PDF Page 513] -->
operations suffice. The best upper bound known as of 1997 is $O(n^{2.376})$, due to Coppersmith and Winograd [*J. Symbolic Comp.* **9** (1990), 251–280]. By contrast, the best current lower bound is $2n^2 - 1$ (see exercise 12).

These theoretical results are quite striking, but from a practical standpoint they are of little use because $n$ must be very large before we overcome the effect of additional bookkeeping costs. Richard Brent [Stanford Computer Science report CS157 (March 1970), see also *Numer. Math.* **16** (1970), 145–156] found that a careful implementation of Winograd's scheme (35), with appropriate scaling for numerical stability, became better than the conventional method only when $n \ge 40$, and it saved only about $7$ percent of the running time when $n = 100$. For complex arithmetic the situation was somewhat different; scheme (35) became advantageous for $n > 20$, and saved $18$ percent when $n = 100$. He estimated that Strassen's scheme (36) would not begin to excel over (35) until $n \approx 250$; and such enormous matrices rarely occur in practice unless they are very sparse, when other techniques apply. Furthermore, the known methods of order $n^\omega$ where $\omega < 2.7$ have such large constants of proportionality that they require more than $10^{23}$ multiplications before they start to beat (36).

By contrast, the methods we shall discuss next are eminently practical and have found wide use. The *discrete Fourier transform* $f$ of a complex-valued function $F$ of $n$ variables, over respective domains of $m_1$, $\ldots$, $m_n$ elements, is defined by the equation
$$
f(s_1, \ldots, s_n) = \sum_{\substack{0 \le t_1 < m_1 \\ \dots \\ 0 \le t_n < m_n}} \exp\left(2\pi i\left(\frac{s_1 t_1}{m_1} + \cdots + \frac{s_n t_n}{m_n}\right)\right) F(t_1, \ldots, t_n) \tag{37}
$$
for $0 \le s_1 < m_1$, $\ldots$, $0 \le s_n < m_n$; the name "transform" is justified because we can recover the values $F(t_1, \ldots, t_n)$ from the values $f(s_1, \ldots, s_n)$, as shown in exercise 13. In the important special case that all $m_j = 2$, we have
$$
f(s_1, \ldots, s_n) = \sum_{0 \le t_1, \ldots, t_n \le 1} (-1)^{s_1 t_1 + \cdots + s_n t_n} F(t_1, \ldots, t_n) \tag{38}
$$
for $0 \le s_1, \ldots, s_n \le 1$, and this may be regarded as a simultaneous evaluation of $2^n$ linear polynomials in $2^n$ variables $F(t_1, \ldots, t_n)$. A well-known technique due to F. Yates [*The Design and Analysis of Factorial Experiments* (Harpenden: Imperial Bureau of Soil Sciences, 1937)] can be used to reduce the number of additions implied in (38) from $2^n(2^n - 1)$ to $n2^n$. Yates's method can be understood by considering the case $n = 3$: Let $x_{t_1 t_2 t_3} = F(t_1, t_2, t_3)$.
$$
\begin{array}{cccc}
\text{Given} & \text{First step} & \text{Second step} & \text{Third step} \\[4pt]
x_{000} & x_{000} + x_{001} & x_{000} + x_{001} + x_{010} + x_{011} & x_{000} + x_{001} + x_{010} + x_{011} + x_{100} + x_{101} + x_{110} + x_{111} \\
x_{001} & x_{010} + x_{011} & x_{100} + x_{101} + x_{110} + x_{111} & x_{000} - x_{001} + x_{010} - x_{011} + x_{100} - x_{101} + x_{110} - x_{111} \\
x_{010} & x_{100} + x_{101} & x_{000} - x_{001} + x_{010} - x_{011} & x_{000} + x_{001} - x_{010} - x_{011} + x_{100} + x_{101} - x_{110} - x_{111} \\
x_{011} & x_{110} + x_{111} & x_{100} - x_{101} + x_{110} - x_{111} & x_{000} - x_{001} - x_{010} + x_{011} + x_{100} - x_{101} - x_{110} + x_{111} \\
x_{100} & x_{000} - x_{001} & x_{000} + x_{001} - x_{010} - x_{011} & x_{000} + x_{001} + x_{010} + x_{011} - x_{100} - x_{101} - x_{110} - x_{111} \\
x_{101} & x_{010} - x_{011} & x_{100} + x_{101} - x_{110} - x_{111} & x_{000} - x_{001} + x_{010} - x_{011} - x_{100} + x_{101} - x_{110} + x_{111} \\
x_{110} & x_{100} - x_{101} & x_{000} - x_{001} - x_{010} + x_{011} & x_{000} + x_{001} - x_{010} - x_{011} - x_{100} - x_{101} + x_{110} + x_{111} \\
x_{111} & x_{110} - x_{111} & x_{100} - x_{101} - x_{110} + x_{111} & x_{000} - x_{001} - x_{010} + x_{011} - x_{100} + x_{101} + x_{110} - x_{111}
\end{array}
$$

<!-- [Vol. 2 | Book Page 502 | PDF Page 514] -->
To get from the "Given" to the "First step" requires four additions and four subtractions; and the interesting feature of Yates's method is that exactly the same transformation that takes us from "Given" to "First step" will take us from "First step" to "Second step" and from "Second step" to "Third step." In each case we do four additions, then four subtractions; and after three steps we magically have the desired Fourier transform $f(s_1, s_2, s_3)$ in the place originally occupied by $F(s_1, s_2, s_3)$.

This special case is often called the *Walsh transform* of $2^n$ data elements, since the corresponding pattern of signs was studied by J. L. Walsh [*Amer. J. Math.* **45** (1923), 5–24]. Notice that the number of sign changes from left to right in the "Third step" assumes the respective values
$$
0, 7, 3, 4, 1, 6, 2, 5;
$$
this is a permutation of the numbers $\{0, 1, 2, 3, 4, 5, 6, 7\}$. Walsh observed that there will be exactly $0$, $1$, $\ldots$, $2^n - 1$ sign changes in the general case, if we permute the transformed elements appropriately, so the coefficients provide discrete approximations to sine waves with various frequencies. (See H. F. Harmuth, *IEEE Spectrum* **6**, 11 (November 1969), 82–91, for applications of this property; and see Section 7.2.1 for further discussion of the Walsh coefficients.)

Yates's method can be generalized to the evaluation of any discrete Fourier transform, and, in fact, to the evaluation of any set of sums that can be written in the general form
$$
\begin{aligned}
f(s_1, s_2, \ldots, s_n) &= \\
\sum_{\substack{0 \le t_1 < m_1 \\ \dots \\ 0 \le t_n < m_n}} &g_1(s_1, s_2, \ldots, s_n, t_1) g_2(s_2, \ldots, s_n, t_2) \ldots g_n(s_n, t_n) F(t_1, t_2, \ldots, t_n)
\end{aligned}
\tag{39}
$$
for $0 \le s_j < m_j$, given the functions $g_j(s_j, \ldots, s_n, t_j)$. We proceed as follows.
$$
\begin{aligned}
f_0(t_1, t_2, t_3, \ldots, t_n) &= F(t_1, t_2, t_3, \ldots, t_n); \\
f_1(s_n, t_1, t_2, \ldots, t_{n-1}) &= \sum_{0 \le t_n < m_n} g_n(s_n, t_n) f_0(t_1, t_2, \ldots, t_n); \\
f_2(s_{n-1}, s_n, t_1, \ldots, t_{n-2}) &= \sum_{0 \le t_{n-1} < m_{n-1}} g_{n-1}(s_{n-1}, s_n, t_{n-1}) f_1(s_n, t_1, \ldots, t_{n-1}); \\
&\;\;\vdots \\
f_n(s_1, s_2, s_3, \ldots, s_n) &= \sum_{0 \le t_1 < m_1} g_1(s_1, \ldots, s_n, t_1) f_{n-1}(s_2, s_3, \ldots, s_n, t_1); \\
f(s_1, s_2, s_3, \ldots, s_n) &= f_n(s_1, s_2, s_3, \ldots, s_n).
\end{aligned}
\tag{40}
$$
For Yates's method as shown above, $g_j(s_j, \ldots, s_n, t_j) = (-1)^{s_j t_j}$; $f_0(t_1, t_2, t_3)$ represents the "Given"; $f_1(s_3, t_1, t_2)$ represents the "First step"; and so on. Whenever a desired set of sums can be put into the form of (39), for reasonably

<!-- [Vol. 2 | Book Page 503 | PDF Page 515] -->
simple functions $g_j(s_j, \ldots, s_n, t_j)$, the scheme (40) will reduce the amount of computation from order $N^2$ to order $N \log N$ or thereabouts, where $N = m_1 \ldots m_n$ is the number of data points; furthermore this scheme is ideally suited to parallel computation. The important special case of one-dimensional Fourier transforms is discussed in exercises 14 and 53; we have considered the one-dimensional case also in Section 4.3.3C.

Let us consider one more special case of polynomial evaluation. *Lagrange's interpolation polynomial* of order $n$, which we shall write as
$$
\begin{aligned}
u_{[n]}(x) &= y_0 \frac{(x - x_1)(x - x_2) \ldots (x - x_n)}{(x_0 - x_1)(x_0 - x_2) \ldots (x_0 - x_n)} + y_1 \frac{(x - x_0)(x - x_2) \ldots (x - x_n)}{(x_1 - x_0)(x_1 - x_2) \ldots (x_1 - x_n)} \\
&\qquad\qquad\qquad\qquad + \cdots + y_n \frac{(x - x_0)(x - x_1) \ldots (x - x_{n-1})}{(x_n - x_0)(x_n - x_1) \ldots (x_n - x_{n-1})},
\end{aligned}
\tag{41}
$$
is the only polynomial of degree $\le n$ in $x$ that takes on the respective values $y_0$, $y_1$, $\ldots$, $y_n$ at the $n + 1$ distinct points $x = x_0$, $x_1$, $\ldots$, $x_n$. (For it is evident from (41) that $u_{[n]}(x_k) = y_k$ for $0 \le k \le n$. If $f(x)$ is any such polynomial of degree $\le n$, then $g(x) = f(x) - u_{[n]}(x)$ is of degree $\le n$, and $g(x)$ is zero for $x = x_0$, $x_1$, $\ldots$, $x_n$; therefore $g(x)$ must be a multiple of the polynomial $(x - x_0)(x - x_1) \ldots (x - x_n)$. The degree of the latter polynomial is greater than $n$, so $g(x) = 0$.) If we assume that the values of a function in some table are well approximated by a polynomial, formula (41) may therefore be used to "interpolate" for values of the function at points $x$ not appearing in the table. Lagrange presented (41) to his class at the Paris École Normale in 1795 [see his *Œuvres* **7** (Paris: 1877), 286]; but Edward Waring of Cambridge University actually deserves the credit, because he had already presented the same formula quite clearly and explicitly in *Philosophical Transactions* **69** (1779), 59–67.

There seem to be quite a few additions, subtractions, multiplications, and divisions in Waring and Lagrange's formula; in fact, there are exactly $n$ additions, $2n^2 + 2n$ subtractions, $2n^2 + n - 1$ multiplications, and $n + 1$ divisions. But fortunately (as we might be conditioned to suspect by now), improvement is possible.

The basic idea for simplifying (41) is to exploit the fact that
$$
u_{[n]}(x) - u_{[n-1]}(x) = 0 \qquad\text{for } x = x_0, \ldots, x_{n-1};
$$
thus $u_{[n]}(x) - u_{[n-1]}(x)$ is a polynomial of degree $n$ or less, and a multiple of $(x - x_0) \ldots (x - x_{n-1})$. We conclude that $u_{[n]}(x) = \alpha_n(x - x_0) \ldots (x - x_{n-1}) + u_{[n-1]}(x)$, where $\alpha_n$ is a constant. This leads us to *Newton's interpolation formula*
$$
\begin{aligned}
u_{[n]}(x) &= \alpha_n(x - x_0)(x - x_1) \ldots (x - x_{n-1}) + \cdots \\
&\qquad + \alpha_2(x - x_0)(x - x_1) + \alpha_1(x - x_0) + \alpha_0,
\end{aligned}
\tag{42}
$$
where the $\alpha$'s are some coefficients that we want to determine from the given numbers $x_0$, $x_1$, $\ldots$, $x_n$, $y_0$, $y_1$, $\ldots$, $y_n$. Notice that this formula holds for all $n$; the coefficient $\alpha_k$ does not depend on $x_{k+1}$, $\ldots$, $x_n$, or on $y_{k+1}$, $\ldots$, $y_n$. Once

<!-- [Vol. 2 | Book Page 504 | PDF Page 516] -->
the $\alpha$'s are known, Newton's interpolation formula is convenient for calculation, since we may generalize Horner's rule once again and write
$$
u_{[n]}(x) = \bigl((\ldots (\alpha_n(x - x_{n-1}) + \alpha_{n-1})(x - x_{n-2}) + \cdots)(x - x_0) + \alpha_0\bigr). \tag{43}
$$
This requires $n$ multiplications and $2n$ additions. Alternatively, we may evaluate each of the individual terms of (42) from right to left; with $2n - 1$ multiplications and $2n$ additions we thereby calculate all of the values $u_{[0]}(x)$, $u_{[1]}(x)$, $\ldots$, $u_{[n]}(x)$, and this indicates whether or not an interpolation process is converging.

The coefficients $\alpha_k$ in Newton's formula may be found by computing the *divided differences* in the following tableau (shown for $n = 3$):
$$
\begin{array}{cccc}
y_0 & & & \\[-4pt]
& (y_1 - y_0)/(x_1 - x_0) = y_1' & & \\[-4pt]
y_1 & & (y_2' - y_1')/(x_2 - x_0) = y_2'' & \\[-4pt]
& (y_2 - y_1)/(x_2 - x_1) = y_2' & & (y_3'' - y_2'')/(x_3 - x_0) = y_3''' \\[-4pt]
y_2 & & (y_3' - y_2')/(x_3 - x_1) = y_3'' & \\[-4pt]
& (y_3 - y_2)/(x_3 - x_2) = y_3' & & \\[-4pt]
y_3 & & &
\end{array}
\tag{44}
$$
It is possible to prove that $\alpha_0 = y_0$, $\alpha_1 = y_1'$, $\alpha_2 = y_2''$, etc., and to show that the divided differences have important relations to the derivatives of the function being interpolated; see exercise 15. Therefore the following calculation (corresponding to (44)) may be used to obtain the $\alpha$'s:

> Start with $(\alpha_0, \alpha_1, \ldots, \alpha_n) \leftarrow (y_0, y_1, \ldots, y_n)$;
> then, for $k = 1$, $2$, $\ldots$, $n$ (in this order),
> $\quad$ set $\alpha_j \leftarrow (\alpha_j - \alpha_{j-1})/(x_j - x_{j-k})$ for $j = n$, $n - 1$, $\ldots$, $k$ (in this order).

This process requires $\frac{1}{2}(n^2 + n)$ divisions and $n^2 + n$ subtractions, so about three-fourths of the work implied in (41) has been saved.

For example, suppose that we want to estimate $1.5!$ from the values of $0!$, $1!$, $2!$, and $3!$, using a cubic polynomial. The divided differences are
$$
\begin{array}{c|cccc}
x & y & y' & y'' & y''' \\[2pt]
0 & 1 & & & \\[-4pt]
& & 0 & & \\[-4pt]
1 & 1 & & \frac{1}{2} & \\[-4pt]
& & 1 & & \frac{1}{3} \\[-4pt]
2 & 2 & & \frac{3}{2} & \\[-4pt]
& & 4 & & \\[-4pt]
3 & 6 & & &
\end{array}
$$
so $u_{[0]}(x) = u_{[1]}(x) = 1$, $u_{[2]}(x) = \frac{1}{2}x(x - 1) + 1$, $u_{[3]}(x) = \frac{1}{3}x(x - 1)(x - 2) + \frac{1}{2}x(x - 1) + 1$. Setting $x = 1.5$ in $u_{[3]}(x)$ gives $-.125 + .375 + 1 = 1.25$; presumably the "correct" value is $\Gamma(2.5) = \frac{3}{4}\sqrt{\pi} \approx 1.33$. (But there are of course many other sequences that begin with the numbers $1$, $1$, $2$, and $6$.)

If we want to interpolate several polynomials that have the same interpolation points $x_0$, $x_1$, $\ldots$, $x_n$ but varying values $y_0$, $y_1$, $\ldots$, $y_n$, it is desirable to rewrite (41) in a form suggested by W. J. Taylor [*J. Research Nat. Bur. Standards* **35** (1945), 151–155]:
$$
u_{[n]}(x) = \left(\frac{y_0 w_0}{x - x_0} + \cdots + \frac{y_n w_n}{x - x_n}\right) \bigg/ \left(\frac{w_0}{x - x_0} + \cdots + \frac{w_n}{x - x_n}\right), \tag{45}
$$

<!-- [Vol. 2 | Book Page 505 | PDF Page 517] -->
when $x \notin \{x_0, x_1, \ldots, x_n\}$, where
$$
w_k = 1/(x_k - x_0) \ldots (x_k - x_{k-1})(x_k - x_{k+1}) \ldots (x_k - x_n). \tag{46}
$$
This form is also recommended for its numerical stability [see P. Henrici, *Essentials of Numerical Analysis* (New York: Wiley, 1982), 237–243]. The denominator of (45) is the partial fraction expansion of $1/(x - x_0)(x - x_1) \ldots (x - x_n)$.

An important and somewhat surprising application of polynomial interpolation was discovered by Adi Shamir [*CACM* **22** (1979), 612–613], who observed that polynomials $\bmod p$ can be used to "share a secret." This means that we can design a system of secret keys or passwords such that the knowledge of any $n + 1$ of the keys enables efficient calculation of a magic number $N$ that unlocks a door (say), but the knowledge of any $n$ of the keys gives no information whatsoever about $N$. Shamir's amazingly simple solution to this problem is to choose a random polynomial $u(x) = u_n x^n + \cdots + u_1 x + u_0$, where $0 \le u_i < p$ and $p$ is a large prime number. Each part of the secret is an integer $x$ in the range $0 < x < p$, together with the value of $u(x) \bmod p$; and the supersecret number $N$ is the constant term $u_0$. Given $n + 1$ values $u(x_i)$, we can deduce $N$ by interpolation. But if only $n$ values of $u(x_i)$ are given, there is a unique polynomial $u(x)$ having a given constant term but the same values at $x_1$, $\ldots$, $x_n$; thus the $n$ values do not make one particular $N$ more likely than any other.

It is instructive to note that evaluation of the interpolation polynomial is just a special case of the Chinese remainder algorithm of Section 4.3.2 and exercise 4.6.2–3, since we know the values of $u_{[n]}(x)$ modulo the relatively prime polynomials $x - x_0$, $\ldots$, $x - x_n$. (As we have seen in Section 4.6.2 and in the discussion following (3), $f(x) \bmod (x - x_0) = f(x_0)$.) Under this interpretation, Newton's formula (42) is precisely the "mixed-radix representation" of Eq. 4.3.2–(25); and 4.3.2–(24) yields another way to compute $\alpha_0$, $\ldots$, $\alpha_n$ using the same number of operations as (44).

By applying fast Fourier transforms, it is possible to reduce the running time for interpolation to $O\bigl(n(\log n)^2\bigr)$, and a similar reduction can also be made for related algorithms such as the solution to the Chinese remainder problem and the evaluation of an $n$th degree polynomial at $n$ different points. [See E. Horowitz, *Inf. Proc. Letters* **1** (1972), 157–163; A. Borodin and R. Moenck, *J. Comp. Syst. Sci.* **8** (1974), 336–385; A. Borodin, *Complexity of Sequential and Parallel Numerical Algorithms*, edited by J. F. Traub (New York: Academic Press, 1973), 149–180; D. Bini and V. Pan, *Polynomial and Matrix Computations* **1** (Boston: Birkhäuser, 1994), Chapter 1.] However, these observations are primarily of theoretical interest, since the known algorithms have a rather large overhead factor that makes them unattractive unless $n$ is quite large.

A remarkable extension of the method of divided differences, which applies to quotients of polynomials as well as to polynomials, was introduced by T. N. Thiele in 1909. Thiele's method of "reciprocal differences" is discussed in L. M. Milne-Thompson's *Calculus of Finite Differences* (London: MacMillan, 1933), Chapter 5; see also R. W. Floyd, *CACM* **3** (1960), 508.

<!-- [Vol. 2 | Book Page 506 | PDF Page 518] -->
**\*Bilinear forms.** Several of the problems we have considered in this section are special cases of the general problem of evaluating a set of *bilinear forms*
$$
z_k = \sum_{i=1}^m \sum_{j=1}^n t_{ijk} x_i y_j, \qquad\text{for } 1 \le k \le s, \tag{47}
$$
where the $t_{ijk}$ are specific coefficients belonging to some given field. The three-dimensional array $(t_{ijk})$ is called an $m \times n \times s$ *tensor*, and we can display it by writing down $s$ matrices of size $m \times n$, one for each value of $k$. For example, the problem of multiplying complex numbers, namely the problem of evaluating
$$
z_1 + iz_2 = (x_1 + ix_2)(y_1 + iy_2) = (x_1 y_1 - x_2 y_2) + i(x_1 y_2 + x_2 y_1), \tag{48}
$$
is the problem of computing the bilinear form specified by the $2 \times 2 \times 2$ tensor
$$
\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.
$$
Matrix multiplication as defined in (34) is the problem of evaluating a set of bilinear forms corresponding to a particular $mn \times ns \times ms$ tensor. Fourier transforms (37) can also be cast in this mold, although they are linear instead of bilinear, if we let the $x$'s be constant rather than variable.

The evaluation of bilinear forms is most easily studied if we restrict ourselves to what might be called *normal* evaluation schemes, in which all chain multiplications take place between a linear combination of the $x$'s and a linear combination of the $y$'s. Thus, we form $r$ products
$$
w_l = (a_{1l} x_1 + \cdots + a_{ml} x_m)(b_{1l} y_1 + \cdots + b_{nl} y_n), \qquad\text{for } 1 \le l \le r, \tag{49}
$$
and obtain the $z$'s as linear combinations of these products,
$$
z_k = c_{k1} w_1 + \cdots + c_{kr} w_r, \qquad\text{for } 1 \le k \le s. \tag{50}
$$
Here all the $a$'s, $b$'s, and $c$'s belong to a given field of coefficients. By comparing (50) to (47), we see that a normal evaluation scheme is correct for the tensor $(t_{ijk})$ if and only if
$$
t_{ijk} = a_{i1} b_{j1} c_{k1} + \cdots + a_{ir} b_{jr} c_{kr} \tag{51}
$$
for $1 \le i \le m$, $1 \le j \le n$, and $1 \le k \le s$.

A nonzero tensor $(t_{ijk})$ is said to be of *rank one* if there are three vectors $(a_1, \ldots, a_m)$, $(b_1, \ldots, b_n)$, $(c_1, \ldots, c_s)$ such that $t_{ijk} = a_i b_j c_k$ for all $i$, $j$, $k$. We can extend this definition to all tensors by saying that *the rank of $(t_{ijk})$ is the minimum number $r$ such that $(t_{ijk})$ is expressible as the sum of $r$ rank-one tensors* in the given field. Comparing this definition with Eq. (51) shows that the rank of a tensor is the minimum number of chain multiplications in a normal evaluation of the corresponding bilinear forms. Incidentally, when $s = 1$ the tensor $(t_{ijk})$ is just an ordinary matrix, and the rank of $(t_{ij1})$ as a tensor is the same as its rank as a matrix (see exercise 49). The concept of tensor rank was introduced by F. L. Hitchcock in *J. Math. and Physics* **6** (1927), 164–189; its

<!-- [Vol. 2 | Book Page 507 | PDF Page 519] -->
application to the complexity of polynomial evaluation was pointed out in an important paper by V. Strassen, *Crelle* **264** (1973), 184–202.

Winograd's scheme (35) for matrix multiplication is "abnormal" because it mixes $x$'s and $y$'s before multiplying them. The Strassen–Winograd scheme (36), on the other hand, does not rely on the commutativity of multiplication, so it is normal. In fact, (36) corresponds to the following way to represent the $4 \times 4 \times 4$ tensor for $2 \times 2$ matrix multiplication as a sum of seven rank-one tensors:
$$
\begin{aligned}
&\begin{pmatrix} 1&0&0&0 \\ 0&1&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 1&0&0&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&0&0&1 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&1&0 \\ 0&0&0&1 \end{pmatrix}
=
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&1&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&\bar{1}&1 \\ 0&0&0&0 \\ 0&0&1&\bar{1} \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&\bar{1}&1 \\ 0&0&0&0 \\ 0&0&1&\bar{1} \\ 0&0&0&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&1&1&\bar{1} \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&0&1&0 \\ \bar{1}&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ \bar{1}&0&1&0 \\ \bar{1}&0&1&0 \end{pmatrix} \\
&\quad +
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&0&1 \\ 0&0&0&\bar{1} \\ 0&0&0&\bar{1} \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
+
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}
\begin{pmatrix} \bar{1}&0&1&\bar{1} \\ 0&0&0&0 \\ 1&0&\bar{1}&1 \\ 1&0&\bar{1}&1 \end{pmatrix}.
\end{aligned}
\tag{52}
$$
(Here $\bar{1}$ stands for $-1$.)

The fact that (51) is symmetric in $i$, $j$, $k$ and invariant under a variety of transformations makes the study of tensor rank mathematically tractable, and it also leads to some surprising consequences about bilinear forms. We can permute the indices $i$, $j$, $k$ to obtain "transposed" bilinear forms, and the transposed tensor clearly has the same rank; but the corresponding bilinear forms are conceptually quite different. For example, a normal scheme for evaluating an $(m \times n)$ times $(n \times s)$ matrix product implies the existence of a normal scheme to evaluate an $(n \times s)$ times $(s \times m)$ matrix product, using the same number of chain multiplications. In matrix terms these two problems hardly seem to be related at all — they involve different numbers of dot products, on vectors of different sizes — but in tensor terms they are equivalent. [See V. Y. Pan, *Uspekhi Mat. Nauk* **27**, 5 (September–October 1972), 249–250; J. E. Hopcroft and J. Musinski, *SICOMP* **2** (1973), 159–173.]

When the tensor $(t_{ijk})$ can be represented as a sum (51) of $r$ rank-one tensors, let $A$, $B$, $C$ be the matrices $(a_{il})$, $(b_{jl})$, $(c_{kl})$ of respective sizes $m \times r$, $n \times r$, $s \times r$; we shall say that $(A, B, C)$ is a *realization* of the tensor $(t_{ijk})$. For example, the realization of $2 \times 2$ matrix multiplication in (52) can be specified by the matrices
$$
A = \begin{pmatrix}
1 & 0 & \bar{1} & 0 & 0 & 1 & \bar{1} \\
0 & 1 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 1 & 0 & 1 & \bar{1} & 1 \\
0 & 0 & 0 & 1 & 1 & \bar{1} & 1
\end{pmatrix}, \quad
B = \begin{pmatrix}
1 & 0 & 0 & \bar{1} & \bar{1} & 0 & 1 \\
0 & 1 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & \bar{1} \\
0 & 0 & \bar{1} & \bar{1} & 0 & 1 & 1
\end{pmatrix}, \quad
C = \begin{pmatrix}
1 & 1 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 1 & 1 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 1 & 1 & 1 \\
1 & 0 & 1 & 0 & 1 & 0 & 1
\end{pmatrix}. \tag{53}
$$

<!-- [Vol. 2 | Book Page 508 | PDF Page 520] -->
An $m \times n \times s$ tensor $(t_{ijk})$ can also be represented as a matrix by grouping its subscripts together. We shall write $(t_{(ij)k})$ for the $mn \times s$ matrix whose rows are indexed by the pair of subscripts $\langle i, j \rangle$ and whose columns are indexed by $k$. Similarly, $(t_{k(ij)})$ stands for the $s \times mn$ matrix that contains $t_{ijk}$ in row $k$ and column $\langle i, j \rangle$; $(t_{(ik)j})$ is an $ms \times n$ matrix, and so on. The indices of an array need not be integers, and we are using ordered pairs as indices here. We can use this notation to derive the following simple but useful lower bound on the rank of a tensor.

**Lemma T.** *Let $(A, B, C)$ be a realization of an $m \times n \times s$ tensor $(t_{ijk})$. Then $\operatorname{rank}(A) \ge \operatorname{rank}(t_{i(jk)})$, $\operatorname{rank}(B) \ge \operatorname{rank}(t_{j(ik)})$, and $\operatorname{rank}(C) \ge \operatorname{rank}(t_{k(ij)})$; consequently*
$$
\operatorname{rank}(t_{ijk}) \ge \max\bigl(\operatorname{rank}(t_{i(jk)}),\, \operatorname{rank}(t_{j(ik)}),\, \operatorname{rank}(t_{k(ij)})\bigr).
$$

*Proof.* It suffices by symmetry to show that $r \ge \operatorname{rank}(A) \ge \operatorname{rank}(t_{i(jk)})$. Since $A$ is an $m \times r$ matrix, it is obvious that $A$ cannot have rank greater than $r$. Furthermore, according to (51), the matrix $(t_{i(jk)})$ is equal to $AQ$, where $Q$ is the $r \times ns$ matrix defined by $Q_{l\langle j, k \rangle} = b_{jl} c_{kl}$. If $x$ is any row vector such that $xA = 0$ then $xAQ = 0$, hence all linear dependencies in $A$ occur also in $AQ$. It follows that $\operatorname{rank}(AQ) \le \operatorname{rank}(A)$. $\blacksquare$

As an example of the use of Lemma T, let us consider the problem of polynomial multiplication. Suppose we want to multiply a general polynomial of degree $2$ by a general polynomial of degree $3$, obtaining the coefficients of the product:
$$
(x_0 + x_1 u + x_2 u^2)(y_0 + y_1 u + y_2 u^2 + y_3 u^3) = z_0 + z_1 u + z_2 u^2 + z_3 u^3 + z_4 u^4 + z_5 u^5. \tag{54}
$$
This is the problem of evaluating six bilinear forms corresponding to the $3 \times 4 \times 6$ tensor
$$
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&0&0 \\ 0&0&0&0 \\ 0&0&0&1 \end{pmatrix}. \tag{55}
$$
For brevity, we may write (54) as $x(u)y(u) = z(u)$, letting $x(u)$ denote the polynomial $x_0 + x_1 u + x_2 u^2$, etc. (We have come full circle from the way we began this section, since Eq. (1) refers to $u(x)$, not $x(u)$; the notation has changed because the *coefficients* of the polynomials are now the variables of interest to us.)

If each of the six matrices in (55) is regarded as a vector of length $12$ indexed by $\langle i, j \rangle$, it is clear that the vectors are linearly independent, since they are nonzero in different positions; hence the rank of (55) is at least $6$ by Lemma T. Conversely, it is possible to obtain the coefficients $z_0$, $z_1$, $\ldots$, $z_5$ by making only six chain multiplications, for example by computing
$$
x(0)y(0),\; x(1)y(1),\; \ldots,\; x(5)y(5); \tag{56}
$$
this gives the values of $z(0)$, $z(1)$, $\ldots$, $z(5)$, and the formulas developed above for interpolation will yield the coefficients of $z(u)$. The evaluation of $x(j)$

<!-- [Vol. 2 | Book Page 509 | PDF Page 521] -->
and $y(j)$ can be carried out entirely in terms of additions and/or parameter multiplications, and the interpolation formula merely takes linear combinations of these values. Thus, all of the chain multiplications are shown in (56), and the rank of (55) is $6$. (We used essentially this same technique when multiplying high-precision numbers in Algorithm 4.3.3T.)

The realization $(A, B, C)$ of (55) sketched in the paragraph above turns out to be
$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 \\
0 & 1 & 2 & 3 & 4 & 5 \\
0 & 1 & 4 & 9 & 16 & 25
\end{pmatrix}, \;
\begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 \\
0 & 1 & 2 & 3 & 4 & 5 \\
0 & 1 & 4 & 9 & 16 & 25 \\
0 & 1 & 8 & 27 & 64 & 125
\end{pmatrix}, \;
\begin{pmatrix}
120 & 0 & 0 & 0 & 0 & 0 \\
-274 & 600 & -600 & 400 & -150 & 24 \\
225 & -770 & 1070 & -780 & 305 & -50 \\
-85 & 355 & -590 & 490 & -205 & 35 \\
15 & -70 & 130 & -120 & 55 & -10 \\
-1 & 5 & -10 & 10 & -5 & 1
\end{pmatrix} \times \frac{1}{120}. \tag{57}
$$
Thus, the scheme does indeed achieve the minimum number of chain multiplications, but it is completely impractical because it involves so many additions and parameter multiplications. We shall now study a practical approach to the generation of more efficient schemes, introduced by S. Winograd.

In the first place, to evaluate the coefficients of $x(u)y(u)$ when $\deg(x) = m$ and $\deg(y) = n$, we can use the identity
$$
x(u)y(u) = \bigl(x(u)y(u) \bmod p(u)\bigr) + x_m y_n p(u), \tag{58}
$$
when $p(u)$ is any monic polynomial of degree $m + n$. The polynomial $p(u)$ should be chosen so that the coefficients of $x(u)y(u) \bmod p(u)$ are easy to evaluate.

In the second place, to evaluate the coefficients of $x(u)y(u) \bmod p(u)$, when the polynomial $p(u)$ can be factored into $q(u)r(u)$ where $\gcd\bigl(q(u), r(u)\bigr) = 1$, we can use the identity
$$
\begin{aligned}
x(u)y(u) \bmod q(u)r(u) = \bigl(&a(u)r(u)\bigl(x(u)y(u) \bmod q(u)\bigr) \\
&+ b(u)q(u)\bigl(x(u)y(u) \bmod r(u)\bigr)\bigr) \bmod q(u)r(u)
\end{aligned}
\tag{59}
$$
where $a(u)r(u) + b(u)q(u) = 1$; this is essentially the Chinese remainder theorem applied to polynomials.

In the third place, we can always evaluate the coefficients of the polynomial $x(u)y(u) \bmod p(u)$ by using the trivial identity
$$
x(u)y(u) \bmod p(u) = \bigl(x(u) \bmod p(u)\bigr)\bigl(y(u) \bmod p(u)\bigr) \bmod p(u). \tag{60}
$$
Repeated application of (58), (59), and (60) tends to produce efficient schemes, as we shall see.

For our example problem (54), let us choose $p(u) = u^5 - u$ and apply (58); the reason for this choice of $p(u)$ will appear as we proceed. Writing $p(u) = u(u^4 - 1)$, rule (59) reduces to
$$
\begin{aligned}
x(u)y(u) \bmod u(u^4 - 1) = \bigl(-(u^4 - 1)x_0 y_0 + u^4\bigl(x(u)y(u) &\bmod (u^4 - 1)\bigr)\bigr) \\
&\bmod (u^5 - u).
\end{aligned}
\tag{61}
$$
Here we have used the fact that $x(u)y(u) \bmod u = x_0 y_0$; in general it is a good idea to choose $p(u)$ in such a way that $p(0) = 0$, so that this simplification can be

<!-- [Vol. 2 | Book Page 510 | PDF Page 522] -->
used. If we could now determine the coefficients $w_0$, $w_1$, $w_2$, $w_3$ of the polynomial $x(u)y(u) \bmod (u^4 - 1) = w_0 + w_1 u + w_2 u^2 + w_3 u^3$, our problem would be solved, since
$$
u^4\bigl(x(u)y(u) \bmod (u^4 - 1)\bigr) \bmod (u^5 - u) = w_0 u^4 + w_1 u + w_2 u^2 + w_3 u^3,
$$
and the combination of (58) and (61) would reduce to
$$
x(u)y(u) = x_0 y_0 + (w_1 - x_2 y_3)u + w_2 u^2 + w_3 u^3 + (w_0 - x_0 y_0)u^4 + x_2 y_3 u^5. \tag{62}
$$
(This formula can, of course, be verified directly.)

The problem remaining to be solved is to compute $x(u)y(u) \bmod (u^4 - 1)$; and this subproblem is interesting in itself. Let us momentarily allow $x(u)$ to be of degree $3$ instead of degree $2$. Then the coefficients of $x(u)y(u) \bmod (u^4 - 1)$ are respectively
$$
\begin{aligned}
x_0 y_0 + x_1 y_3 + x_2 y_2 + x_3 y_1, &\qquad x_0 y_1 + x_1 y_0 + x_2 y_3 + x_3 y_2, \\
x_0 y_2 + x_1 y_1 + x_2 y_0 + x_3 y_3, &\qquad x_0 y_3 + x_1 y_2 + x_2 y_1 + x_3 y_0,
\end{aligned}
$$
and the corresponding tensor is
$$
\begin{pmatrix} 1&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \end{pmatrix}
\begin{pmatrix} 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&1 \\ 0&0&1&0 \end{pmatrix}
\begin{pmatrix} 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \\ 0&0&0&1 \end{pmatrix}
\begin{pmatrix} 0&0&0&1 \\ 0&0&1&0 \\ 0&1&0&0 \\ 1&0&0&0 \end{pmatrix}. \tag{63}
$$
In general when $\deg(x) = \deg(y) = n - 1$, the coefficients of $x(u)y(u) \bmod (u^n - 1)$ are called the *cyclic convolution* of $(x_0, x_1, \ldots, x_{n-1})$ and $(y_0, y_1, \ldots, y_{n-1})$. The $k$th coefficient $w_k$ is the bilinear form $\sum x_i y_j$ summed over all $i$ and $j$ with $i + j \equiv k$ (modulo $n$).

The cyclic convolution of degree $4$ can be obtained by applying rule (59). The first step is to find the factors of $u^4 - 1$, namely $(u - 1)(u + 1)(u^2 + 1)$. We could write this as $(u^2 - 1)(u^2 + 1)$, then apply rule (59), then use (59) again on the part modulo $(u^2 - 1) = (u - 1)(u + 1)$; but it is easier to generalize the Chinese remainder rule (59) directly to the case of several relatively prime factors. For example, we have
$$
\begin{aligned}
&x(u)y(u) \bmod q_1(u)q_2(u)q_3(u) \\
&\quad = \bigl(a_1(u)q_2(u)q_3(u)\bigl(x(u)y(u) \bmod q_1(u)\bigr) + a_2(u)q_1(u)q_3(u)\bigl(x(u)y(u) \bmod q_2(u)\bigr) \\
&\qquad\qquad + a_3(u)q_1(u)q_2(u)\bigl(x(u)y(u) \bmod q_3(u)\bigr)\bigr) \bmod q_1(u)q_2(u)q_3(u),
\end{aligned}
\tag{64}
$$
where $a_1(u)q_2(u)q_3(u) + a_2(u)q_1(u)q_3(u) + a_3(u)q_1(u)q_2(u) = 1$. (This equation can also be understood in another way, by noting that the partial fraction expansion of $1/q_1(u)q_2(u)q_3(u)$ is $a_1(u)/q_1(u) + a_2(u)/q_2(u) + a_3(u)/q_3(u)$.) From (64) we obtain
$$
\begin{aligned}
x(u)y(u) \bmod (u^4 - 1) = \bigl(\tfrac{1}{4}(u^3 + u^2 + u + 1)&x(1)y(1) - \tfrac{1}{4}(u^3 - u^2 + u - 1)x(-1)y(-1) \\
&- \tfrac{1}{2}(u^2 - 1)\bigl(x(u)y(u) \bmod (u^2 + 1)\bigr)\bigr) \bmod (u^4 - 1).
\end{aligned}
\tag{65}
$$

The remaining problem is to evaluate $x(u)y(u) \bmod (u^2 + 1)$, and it is time to invoke rule (60). First we reduce $x(u)$ and $y(u)$ $\bmod (u^2 + 1)$, obtaining

<!-- [Vol. 2 | Book Page 511 | PDF Page 523] -->
$X(u) = (x_0 - x_2) + (x_1 - x_3)u$, $Y(u) = (y_0 - y_2) + (y_1 - y_3)u$. Then (60) tells us to evaluate $X(u)Y(u) = Z_0 + Z_1 u + Z_2 u^2$, and to reduce this in turn modulo $(u^2 + 1)$, obtaining $(Z_0 - Z_2) + Z_1 u$. The job of computing $X(u)Y(u)$ is simple; we can use rule (58) with $p(u) = u(u + 1)$ and we get
$$
Z_0 = X_0 Y_0, \qquad Z_1 = X_0 Y_0 - (X_0 - X_1)(Y_0 - Y_1) + X_1 Y_1, \qquad Z_2 = X_1 Y_1.
$$
(We have thereby rediscovered the trick of Eq. 4.3.3–(2) in a more systematic way.) Putting everything together yields the following realization $(A, B, C)$ of degree-$4$ cyclic convolution:
$$
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 2 & \bar{2} & 0 \\
1 & \bar{1} & 2 & 2 & \bar{2} \\
1 & 1 & \bar{2} & 2 & 0 \\
1 & \bar{1} & \bar{2} & \bar{2} & 2
\end{pmatrix} \times \frac{1}{4}. \tag{66}
$$
Here $\bar{1}$ stands for $-1$ and $\bar{2}$ stands for $-2$.

The tensor for cyclic convolution of degree $n$ satisfies
$$
t_{i,j,k} = t_{k,-j,i}, \tag{67}
$$
treating the subscripts modulo $n$, since $t_{ijk} = 1$ if and only if $i + j \equiv k$ (modulo $n$). Thus if $(a_{il})$, $(b_{jl})$, $(c_{kl})$ is a realization of the cyclic convolution, so is $(c_{kl})$, $(b_{-j,l})$, $(a_{il})$; in particular, we can realize (63) by transforming (66) into
$$
\begin{pmatrix}
1 & 1 & 2 & \bar{2} & 0 \\
1 & \bar{1} & 2 & 2 & \bar{2} \\
1 & 1 & \bar{2} & 2 & 0 \\
1 & \bar{1} & \bar{2} & \bar{2} & 2
\end{pmatrix} \times \frac{1}{4}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & \bar{1} & 1 \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & 1 & \bar{1}
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 1 & 1 & 0 & 1 \\
1 & \bar{1} & 0 & 1 & \bar{1} \\
1 & 1 & \bar{1} & 0 & \bar{1} \\
1 & \bar{1} & 0 & \bar{1} & 1
\end{pmatrix}. \tag{68}
$$
Now all of the complicated scalars appear in the $A$ matrix. This is important in practice, since we often want to compute the convolution for many values of $y_0$, $y_1$, $y_2$, $y_3$ but for a fixed choice of $x_0$, $x_1$, $x_2$, $x_3$. In such a situation, the arithmetic on $x$'s can be done once and for all, and we need not count it. Thus (68) leads to the following scheme for evaluating the cyclic convolution $w_0$, $w_1$, $w_2$, $w_3$ when $x_0$, $x_1$, $x_2$, $x_3$ are known in advance:
$$
\begin{gathered}
s_1 = y_0 + y_2, \quad s_2 = y_1 + y_3, \quad s_3 = s_1 + s_2, \quad s_4 = s_1 - s_2, \\
s_5 = y_0 - y_2, \quad s_6 = y_3 - y_1, \quad s_7 = s_5 - s_6; \\
m_1 = \tfrac{1}{4}(x_0 + x_1 + x_2 + x_3) \cdot s_3, \quad m_2 = \tfrac{1}{4}(x_0 - x_1 + x_2 - x_3) \cdot s_4, \\
m_3 = \tfrac{1}{2}(x_0 + x_1 - x_2 - x_3) \cdot s_5, \quad m_4 = \tfrac{1}{2}(-x_0 + x_1 + x_2 - x_3) \cdot s_6, \quad m_5 = \tfrac{1}{2}(x_3 - x_1) \cdot s_7; \\
t_1 = m_1 + m_2, \quad t_2 = m_3 + m_5, \quad t_3 = m_1 - m_2, \quad t_4 = m_4 - m_5; \\
w_0 = t_1 + t_2, \quad w_1 = t_3 + t_4, \quad w_2 = t_1 - t_2, \quad w_3 = t_3 - t_4.
\end{gathered}
\tag{69}
$$
There are $5$ multiplications and $15$ additions, while the definition of cyclic convolution involves $16$ multiplications and $12$ additions. We will prove later that $5$ multiplications are necessary.

<!-- [Vol. 2 | Book Page 512 | PDF Page 524] -->
Going back to our original multiplication problem (54), using (62), we have derived the realization
$$
\begin{pmatrix}
4 & 0 & 1 & 1 & 2 & \bar{2} & 0 \\
0 & 0 & 1 & \bar{1} & 2 & 2 & \bar{2} \\
0 & 4 & 1 & 1 & \bar{2} & 2 & 0
\end{pmatrix} \times \frac{1}{4}, \qquad
\begin{pmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 1 \\
0 & 0 & 1 & \bar{1} & 0 & \bar{1} & 1 \\
0 & 0 & 1 & 1 & \bar{1} & 0 & \bar{1} \\
0 & 1 & 1 & \bar{1} & 0 & 1 & \bar{1}
\end{pmatrix}, \qquad
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & \bar{1} & 1 & \bar{1} & 0 & 1 & \bar{1} \\
0 & 0 & 1 & 1 & \bar{1} & 0 & \bar{1} \\
0 & 0 & 1 & \bar{1} & 0 & \bar{1} & 1 \\
\bar{1} & 0 & 1 & 1 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}. \tag{70}
$$
This scheme uses one more than the minimum number of chain multiplications, but it requires far fewer parameter multiplications than (57). Of course, it must be admitted that the scheme is still rather complicated: If our goal is simply to compute the coefficients $z_0$, $z_1$, $\ldots$, $z_5$ of the product of two given polynomials $(x_0 + x_1 u + x_2 u^2)(y_0 + y_1 u + y_2 u^2 + y_3 u^3)$, as a one-shot problem, our best bet may well be to use the obvious method that does $12$ multiplications and $6$ additions — unless (say) the $x$'s and $y$'s are matrices. Another reasonably attractive scheme, which requires $8$ multiplications and $18$ additions, appears in exercise 58(b). Notice that if the $x$'s are fixed as the $y$'s vary, (70) does the evaluation with $7$ multiplications and $17$ additions. Even though this scheme isn't especially useful as it stands, our derivation has illustrated important techniques that are useful in a variety of other situations. For example, Winograd has used this approach to compute Fourier transforms using significantly fewer multiplications than the fast Fourier transform algorithm needs (see exercise 53).

Let us conclude this section by determining the exact rank of the $n \times n \times n$ tensor that corresponds to the multiplication of two polynomials modulo a third,
$$
\begin{aligned}
z_0 + z_1 u + \cdots &+ z_{n-1} u^{n-1} \\
&= (x_0 + x_1 u + \cdots + x_{n-1} u^{n-1})(y_0 + y_1 u + \cdots + y_{n-1} u^{n-1}) \bmod p(u).
\end{aligned}
\tag{71}
$$
Here $p(u)$ stands for any given monic polynomial of degree $n$; in particular, $p(u)$ might be $u^n - 1$, so one of the results of our investigation will be to deduce the rank of the tensor corresponding to cyclic convolution of degree $n$. It will be convenient to write $p(u)$ in the form
$$
p(u) = u^n - p_{n-1} u^{n-1} - \cdots - p_1 u - p_0, \tag{72}
$$
so that $u^n \equiv p_0 + p_1 u + \cdots + p_{n-1} u^{n-1}$ (modulo $p(u)$).

The tensor element $t_{ijk}$ is the coefficient of $u^k$ in $u^{i+j} \bmod p(u)$; and this is the element in row $i$, column $k$ of the matrix $P^j$, where
$$
P = \begin{pmatrix}
0 & 1 & 0 & \dots & 0 \\
0 & 0 & 1 & \dots & 0 \\
\vdots & \vdots & \vdots & & \vdots \\
0 & 0 & 0 & \dots & 1 \\
p_0 & p_1 & p_2 & \dots & p_{n-1}
\end{pmatrix} \tag{73}
$$
is called the *companion matrix* of $p(u)$. (The indices $i$, $j$, $k$ in our discussion will run from $0$ to $n - 1$ instead of from $1$ to $n$.) It is convenient to transpose the

<!-- [Vol. 2 | Book Page 513 | PDF Page 525] -->
tensor, for if $T_{ijk} = t_{ikj}$ the individual layers of $(T_{ijk})$ for $k = 0$, $1$, $2$, $\ldots$, $n - 1$ are simply given by the matrices
$$
I \qquad P \qquad P^2 \qquad \dots \qquad P^{n-1}. \tag{74}
$$

The first rows of the matrices in (74) are respectively the unit vectors $(1, 0, 0, \ldots, 0)$, $(0, 1, 0, \ldots, 0)$, $(0, 0, 1, \ldots, 0)$, $\ldots$, $(0, 0, 0, \ldots, 1)$, hence a linear combination $\sum_{k=0}^{n-1} v_k P^k$ will be the zero matrix if and only if the coefficients $v_k$ are all zero. Furthermore, most of these linear combinations are actually nonsingular matrices, for we have
$$
\begin{gathered}
(w_0, w_1, \ldots, w_{n-1}) \sum_{k=0}^{n-1} v_k P^k = (0, 0, \ldots, 0) \\
\text{if and only if} \qquad v(u)w(u) \equiv 0 \pmod{p(u)},
\end{gathered}
$$
where $v(u) = v_0 + v_1 u + \cdots + v_{n-1} u^{n-1}$ and $w(u) = w_0 + w_1 u + \cdots + w_{n-1} u^{n-1}$. Thus, $\sum_{k=0}^{n-1} v_k P^k$ is a singular matrix if and only if the polynomial $v(u)$ is a multiple of some factor of $p(u)$. We are now ready to prove the desired result.

**Theorem W** (S. Winograd, 1975). *Let $p(u)$ be a monic polynomial of degree $n$ whose complete factorization over a given infinite field is*
$$
p(u) = p_1(u)^{e_1} \ldots p_q(u)^{e_q}. \tag{75}
$$
*Then the rank of the tensor (74) corresponding to the bilinear forms (71) is $2n - q$ over this field.*

*Proof.* The bilinear forms can be evaluated with only $2n - q$ chain multiplications by using rules (58), (59), (60) in an appropriate fashion, so we must prove only that the rank $r$ is $\ge 2n - q$. The discussion above establishes the fact that $\operatorname{rank}(T_{(ij)k}) = n$; hence by Lemma T, any $n \times r$ realization $(A, B, C)$ of $(T_{ijk})$ has $\operatorname{rank}(C) = n$. Our strategy will be to use Lemma T again, by finding a vector $(v_0, v_1, \ldots, v_{n-1})$ that has the following two properties:
- **i)** The vector $(v_0, v_1, \ldots, v_{n-1})C$ has at most $q + r - n$ nonzero coefficients.
- **ii)** The matrix $v(P) = \sum_{k=0}^{n-1} v_k P^k$ is nonsingular.

This and Lemma T will prove that $q + r - n \ge n$, since the identity
$$
\sum_{l=1}^r a_{il} b_{jl} \left(\sum_{k=0}^{n-1} v_k c_{kl}\right) = v(P)_{ij}
$$
shows how to realize the $n \times n \times 1$ tensor $v(P)$ of rank $n$ with $q + r - n$ chain multiplications.

We may assume for convenience that the first $n$ columns of $C$ are linearly independent. Let $D$ be the $n \times n$ matrix such that the first $n$ columns of $DC$ are equal to the identity matrix. Our goal will be achieved if there is a linear combination $(v_0, v_1, \ldots, v_{n-1})$ of at most $q$ rows of $D$, such that $v(P)$ is nonsingular; such a vector will satisfy conditions (i) and (ii).

<!-- [Vol. 2 | Book Page 514 | PDF Page 526] -->
Since the rows of $D$ are linearly independent, no irreducible factor $p_\lambda(u)$ can divide the polynomials corresponding to every row. Given a vector
$$
w = (w_0, w_1, \ldots, w_{n-1}),
$$
let $\operatorname{covered}(w)$ be the set of all $\lambda$ such that $w(u)$ is not a multiple of $p_\lambda(u)$. From two vectors $v$ and $w$ we can find a linear combination $v + \alpha w$ such that
$$
\operatorname{covered}(v + \alpha w) = \operatorname{covered}(v) \cup \operatorname{covered}(w), \tag{76}
$$
for some $\alpha$ in the field. The reason is that if $\lambda$ is covered by $v$ or $w$ but not both, then $\lambda$ is covered by $v + \alpha w$ for all nonzero $\alpha$; if $\lambda$ is covered by both $v$ and $w$ but $\lambda$ is not covered by $v + \alpha w$, then $\lambda$ is covered by $v + \beta w$ for all $\beta \ne \alpha$. By trying $q + 1$ different values of $\alpha$, at least one must yield (76). In this way we can systematically construct a linear combination of at most $q$ rows of $D$, covering all $\lambda$ for $1 \le \lambda \le q$. $\blacksquare$

One of the most important corollaries of Theorem W is that the rank of a tensor can depend on the field from which we draw the elements of the realization $(A, B, C)$. For example, consider the tensor corresponding to cyclic convolution of degree $5$; this is equivalent to multiplication of polynomials $\bmod p(u) = u^5 - 1$. Over the field of rational numbers, the complete factorization of $p(u)$ is $(u - 1) \times (u^4 + u^3 + u^2 + u + 1)$ by exercise 4.6.2–32, so the tensor rank is $10 - 2 = 8$. On the other hand, the complete factorization over the real numbers, in terms of the number $\phi = \frac{1}{2}(1 + \sqrt{5}\,)$, is $(u - 1)(u^2 + \phi u + 1)(u^2 - \phi^{-1} u + 1)$; thus, the rank is only $7$, if we allow arbitrary real numbers to appear in $A$, $B$, $C$. Over the complex numbers the rank is $5$. This phenomenon does not occur in two-dimensional tensors (matrices), where the rank can be determined by evaluating determinants of submatrices and testing for $0$. The rank of a matrix does not change when the field containing its elements is embedded in a larger field, but the rank of a tensor *can* decrease when the field gets larger.

In the paper that introduced Theorem W [*Math. Systems Theory* **10** (1977), 169–180], Winograd went on to show that *all* realizations of (71) in $2n - q$ chain multiplications correspond to the use of (59), when $q$ is greater than $1$. Furthermore he has shown that the only way to evaluate the coefficients of $x(u)y(u)$ in $\deg(x) + \deg(y) + 1$ chain multiplications is to use interpolation or to use (58) with a polynomial that splits into distinct linear factors in the field. Finally he has proved that the only way to evaluate $x(u)y(u) \bmod p(u)$ in $2n - 1$ chain multiplications when $q = 1$ is essentially to use (60). These results hold for *all* polynomial chains, not only "normal" ones. He has extended the results to multivariate polynomials in *SICOMP* **9** (1980), 225–229.

The tensor rank of an arbitrary $m \times n \times 2$ tensor in a suitably large field has been determined by Joseph Ja'Ja', *SICOMP* **8** (1979), 443–462; *JACM* **27** (1980), 822–830. See also his interesting discussion of commutative bilinear forms in *SICOMP* **9** (1980), 713–728. However, the problem of computing the tensor rank of an arbitrary $n \times n \times n$ tensor over any finite field is NP-complete [J. Håstad, *Journal of Algorithms* **11** (1990), 644–654].

<!-- [Vol. 2 | Book Page 515 | PDF Page 527] -->
**For further reading.** In this section we have barely scratched the surface of a very large subject in which many beautiful theories are emerging. Considerably more comprehensive treatments can be found in the books *Computational Complexity of Algebraic and Numeric Problems* by A. Borodin and I. Munro (New York: American Elsevier, 1975); *Polynomial and Matrix Computations* **1** by D. Bini and V. Pan (Boston: Birkhäuser, 1994); *Algebraic Complexity Theory* by P. Bürgisser, M. Clausen, and M. Amin Shokrollahi (Heidelberg: Springer, 1997).

### EXERCISES

**1.** $[15]$ What is a good way to evaluate an "odd" polynomial
$$
u(x) = u_{2n+1} x^{2n+1} + u_{2n-1} x^{2n-1} + \cdots + u_1 x?
$$

**► 2.** $[M20]$ Instead of computing $u(x + x_0)$ by steps H1 and H2 as in the text, discuss the application of Horner's rule (2) when *polynomial* multiplication and addition are used instead of arithmetic in the domain of coefficients.

**3.** $[20]$ Give a method analogous to Horner's rule, for evaluating a polynomial in two variables $\sum_{i+j \le n} u_{ij} x^i y^j$. (This polynomial has $(n + 1)(n + 2)/2$ coefficients, and its "total degree" is $n$.) Count the number of additions and multiplications you use.

**4.** $[M20]$ The text shows that scheme (3) is superior to Horner's rule when we are evaluating a polynomial with real coefficients at a complex point $z$. Compare (3) to Horner's rule when *both* the coefficients and the variable $z$ are complex numbers; how many (real) multiplications and addition-subtractions are required by each method?

**5.** $[M15]$ Count the number of multiplications and additions required by the second-order rule (4).

**6.** $[22]$ (L. de Jong and J. van Leeuwen.) Show how to improve on steps S1, $\ldots$, S4 of the Shaw–Traub algorithm by computing only about $\frac{1}{2}n$ powers of $x_0$.

**7.** $[M25]$ How can $\beta_0$, $\ldots$, $\beta_n$ be calculated so that (6) has the value $u(x_0 + kh)$ for all integers $k$?

**8.** $[M20]$ The factorial power $x^{\underline{k}}$ is defined to be $k!\binom{x}{k} = x(x - 1) \ldots (x - k + 1)$. Explain how to evaluate $u_n x^{\underline{n}} + \cdots + u_1 x^{\underline{1}} + u_0$ with at most $n$ multiplications and $2n - 1$ additions, starting with $x$ and the $n + 3$ constants $u_n$, $\ldots$, $u_0$, $1$, $n - 1$.

**9.** $[M25]$ (H. J. Ryser.) Show that if $X = (x_{ij})$ is an $n \times n$ matrix, then
$$
\operatorname{per}(X) = \sum (-1)^{n - \epsilon_1 - \cdots - \epsilon_n} \prod_{1 \le i \le n} \sum_{1 \le j \le n} \epsilon_j x_{ij}
$$
summed over all $2^n$ choices of $\epsilon_1$, $\ldots$, $\epsilon_n$ equal to $0$ or $1$ independently. Count the number of addition and multiplication operations required to evaluate $\operatorname{per}(X)$ by this formula.

**10.** $[M21]$ The permanent of an $n \times n$ matrix $X = (x_{ij})$ may be calculated as follows: Start with the $n$ quantities $x_{11}$, $x_{12}$, $\ldots$, $x_{1n}$. For $1 \le k < n$, assume that the $\binom{n}{k}$ quantities $A_{kS}$ have been computed, for all $k$-element subsets $S$ of $\{1, 2, \ldots, n\}$, where $A_{kS} = \sum x_{1j_1} \ldots x_{kj_k}$ summed over all $k!$ permutations $j_1 \ldots j_k$ of the elements of $S$; then form all of the sums
$$
A_{(k+1)S} = \sum_{j \in S} A_{k(S \setminus \{j\})} x_{(k+1)j}.
$$
We have $\operatorname{per}(X) = A_{n\{1,\ldots,n\}}$. How many additions and multiplications does this method require? How much temporary storage is needed?

<!-- [Vol. 2 | Book Page 516 | PDF Page 528] -->

**11.** $[M46]$ Is there any way to evaluate the permanent of a general $n \times n$ matrix using fewer than $2^n$ arithmetic operations?

**12.** $[M50]$ What is the minimum number of multiplications required to form the product of two $n \times n$ matrices? What is the smallest exponent $\omega$ such that $O(n^{\omega+\epsilon})$ multiplications are sufficient for all $\epsilon > 0$? (Find good upper and lower bounds for small $n$ as well as large $n$.)

**13.** $[M23]$ Find the inverse of the general discrete Fourier transform (37), by expressing $F(t_1, \ldots, t_n)$ in terms of the values of $f(s_1, \ldots, s_n)$. [*Hint:* See Eq. 1.2.9–(13).]

**► 14.** $[HM28]$ (*Fast Fourier transforms.*) Show that the scheme (40) can be used to evaluate the one-dimensional discrete Fourier transform
$$
f(s) = \sum_{0 \le t < 2^n} F(t)\,\omega^{st}, \qquad \omega = e^{2\pi i/2^n}, \qquad 0 \le s < 2^n,
$$
using arithmetic on complex numbers. Estimate the number of arithmetic operations performed.

**► 15.** $[HM28]$ The $n$th *divided difference* $f(x_0, x_1, \ldots, x_n)$ of a function $f(x)$ at $n + 1$ distinct points $x_0$, $x_1$, $\ldots$, $x_n$ is defined by the formula
$$
f(x_0, x_1, \ldots, x_n) = \bigl(f(x_0, x_1, \ldots, x_{n-1}) - f(x_1, \ldots, x_{n-1}, x_n)\bigr) / (x_0 - x_n),
$$
for $n > 0$. Thus $f(x_0, x_1, \ldots, x_n) = \sum_{k=0}^n f(x_k) / \prod_{0 \le j \le n,\, j \ne k} (x_k - x_j)$ is a symmetric function of its $n + 1$ arguments. (a) Prove that $f(x_0, \ldots, x_n) = f^{(n)}(\theta)/n!$, for some $\theta$ between $\min(x_0, \ldots, x_n)$ and $\max(x_0, \ldots, x_n)$, if the $n$th derivative $f^{(n)}(x)$ exists and is continuous. [*Hint:* Prove the identity
$$
\begin{aligned}
f(x_0, x_1, \ldots, x_n) = \int_0^1 dt_1 \int_0^{t_1} dt_2 \ldots \int_0^{t_{n-1}} dt_n\, f^{(n)}\bigl(x_0(1 - t_1) &+ x_1(t_1 - t_2) + \cdots \\
&+ x_{n-1}(t_{n-1} - t_n) + x_n(t_n - 0)\bigr).
\end{aligned}
$$
This formula also defines $f(x_0, x_1, \ldots, x_n)$ in a useful manner when the $x_j$ are not distinct.] (b) If $y_j = f(x_j)$, show that $\alpha_j = f(x_0, \ldots, x_j)$ in Newton's interpolation polynomial (42).

**16.** $[M22]$ How can we readily compute the coefficients of $u_{[n]}(x) = u_n x^n + \cdots + u_0$, if we are given the values of $x_0$, $x_1$, $\ldots$, $x_{n-1}$, $\alpha_0$, $\alpha_1$, $\ldots$, $\alpha_n$ in Newton's interpolation polynomial (42)?

**17.** $[M20]$ Show that the interpolation formula (45) reduces to a very simple expression involving binomial coefficients when $x_k = x_0 + kh$ for $0 \le k \le n$. [*Hint:* See exercise 1.2.6–48.]

**18.** $[M20]$ If the fourth-degree scheme (9) were changed to
$$
y = (x + \alpha_0)x + \alpha_1, \qquad u(x) = \bigl((y - x + \alpha_2)y + \alpha_3\bigr)\alpha_4,
$$
what formulas for computing the $\alpha_j$'s in terms of the $u_k$'s would take the place of (10)?

**► 19.** $[M24]$ Explain how to determine the adapted coefficients $\alpha_0$, $\alpha_1$, $\ldots$, $\alpha_5$ in (11) from the coefficients $u_5$, $\ldots$, $u_1$, $u_0$ of $u(x)$, and find the $\alpha$'s for the particular polynomial $u(x) = x^5 + 5x^4 - 10x^3 - 50x^2 + 13x + 60$.

**► 20.** $[21]$ Write a `MIX` program that evaluates a fifth-degree polynomial according to scheme (11); try to make the program as efficient as possible, by making slight modifications to (11). Use `MIX`'s floating point arithmetic operators `FADD` and `FMUL`, which are described in Section 4.2.1.

<!-- [Vol. 2 | Book Page 517 | PDF Page 529] -->

**21.** $[20]$ Find two additional ways to evaluate the polynomial $x^6 + 13x^5 + 49x^4 + 33x^3 - 61x^2 - 37x + 3$ by scheme (12), using the two roots of (15) that were not considered in the text.

**22.** $[18]$ What is the scheme for evaluating $x^6 - 3x^5 + x^4 - 2x^3 + x^2 - 3x - 1$, using Pan's method (16)?

**23.** $[HM30]$ (J. Eve.) Let $f(z) = a_n z^n + a_{n-1} z^{n-1} + \cdots + a_0$ be a polynomial of degree $n$ with real coefficients, having at least $n - 1$ roots with a nonnegative real part. Let
$$
\begin{aligned}
g(z) &= a_n z^n + a_{n-2} z^{n-2} + \cdots + a_{n \bmod 2} z^{n \bmod 2}, \\
h(z) &= a_{n-1} z^{n-1} + a_{n-3} z^{n-3} + \cdots + a_{(n-1) \bmod 2} z^{(n-1) \bmod 2}.
\end{aligned}
$$
Assume that $h(z)$ is not identically zero.
- **a)** Show that $g(z)$ has at least $n - 2$ imaginary roots (that is, roots whose real part is zero), and $h(z)$ has at least $n - 3$ imaginary roots. [*Hint:* Consider the number of times the path $f(z)$ circles the origin as $z$ goes around the path shown in Fig. 16, for a sufficiently large radius $R$.]
- **b)** Prove that the squares of the roots of $g(z) = 0$ and $h(z) = 0$ are all real.

![Fig. 16. Proof of Eve's theorem.](../../assets/vol2/fig_04_16_eves_theorem.png)

**Fig. 16.** Proof of Eve's theorem.

**► 24.** $[M24]$ Find values of $c$ and $\alpha_k$, $\beta_k$ satisfying the conditions of Theorem E, for the polynomial $u(x) = (x + 7)(x^2 + 6x + 10)(x^2 + 4x + 5)(x + 1)$. Choose these values so that $\beta_2 = 0$. Give two different solutions.

**25.** $[M20]$ When the construction in the proof of Theorem M is applied to the (inefficient) polynomial chain
$$
\begin{gathered}
\lambda_1 = \alpha_1 + \lambda_0, \qquad \lambda_2 = -\lambda_0 - \lambda_0, \qquad \lambda_3 = \lambda_1 + \lambda_1, \qquad \lambda_4 = \alpha_2 \times \lambda_3, \\
\lambda_5 = \lambda_0 - \lambda_0, \qquad \lambda_6 = \alpha_6 - \lambda_5, \qquad \lambda_7 = \alpha_7 \times \lambda_6, \qquad \lambda_8 = \lambda_7 \times \lambda_7, \\
\lambda_9 = \lambda_1 \times \lambda_4, \qquad \lambda_{10} = \alpha_8 - \lambda_9, \qquad \lambda_{11} = \lambda_3 - \lambda_{10},
\end{gathered}
$$
how can $\beta_1$, $\beta_2$, $\ldots$, $\beta_9$ be expressed in terms of $\alpha_1$, $\ldots$, $\alpha_8$?

**► 26.** $[M21]$ (a) Give the polynomial chain corresponding to Horner's rule for evaluating polynomials of degree $n = 3$. (b) Using the construction that appears in the text's proof of Theorem A, express $\kappa_1$, $\kappa_2$, $\kappa_3$, and the result polynomial $u(x)$ in terms of $\beta_1$, $\beta_2$, $\beta_3$, $\beta_4$, and $x$. (c) Show that the result set obtained in (b), as $\beta_1$, $\beta_2$, $\beta_3$, and $\beta_4$ independently assume all real values, omits certain vectors in the result set of (a).

**27.** $[M22]$ Let $R$ be a set that includes all $(n + 1)$-tuples $(q_n, \ldots, q_1, q_0)$ of real numbers such that $q_n \ne 0$; prove that $R$ does not have at most $n$ degrees of freedom.

<!-- [Vol. 2 | Book Page 518 | PDF Page 530] -->

**28.** $[HM20]$ Show that if $f_0(\alpha_1, \ldots, \alpha_s)$, $\ldots$, $f_s(\alpha_1, \ldots, \alpha_s)$ are multivariate polynomials with integer coefficients, then there is a nonzero polynomial $g(x_0, \ldots, x_s)$ with integer coefficients such that $g\bigl(f_0(\alpha_1, \ldots, \alpha_s), \ldots, f_s(\alpha_1, \ldots, \alpha_s)\bigr) = 0$ for all real $\alpha_1$, $\ldots$, $\alpha_s$. (Hence any polynomial chain with $s$ parameters has at most $s$ degrees of freedom.) [*Hint:* Use the theorems about "algebraic dependence" that are found, for example, in B. L. van der Waerden's *Modern Algebra*, translated by Fred Blum (New York: Ungar, 1949), Section 64.]

**► 29.** $[M20]$ Let $R_1$, $R_2$, $\ldots$, $R_m$ all be sets of $(n + 1)$-tuples of real numbers having at most $t$ degrees of freedom. Show that the union $R_1 \cup R_2 \cup \cdots \cup R_m$ also has at most $t$ degrees of freedom.

**► 30.** $[M28]$ Prove that a polynomial chain with $m_c$ chain multiplications and $m_p$ parameter multiplications has at most $2m_c + m_p + \delta_{0m_c}$ degrees of freedom. [*Hint:* Generalize Theorem M, showing that the first chain multiplication and each parameter multiplication can essentially introduce only one new parameter into the result set.]

**31.** $[M23]$ Prove that a polynomial chain capable of computing all *monic* polynomials of degree $n$ has at least $\lfloor n/2 \rfloor$ multiplications and at least $n$ addition-subtractions.

**32.** $[M24]$ Find a polynomial chain of minimum possible length that can compute all polynomials of the form $u_4 x^4 + u_2 x^2 + u_0$; and prove that its length is minimal.

**► 33.** $[M25]$ Let $n \ge 3$ be odd. Prove that a polynomial chain with $\lfloor n/2 \rfloor + 1$ multiplication steps cannot compute all polynomials of degree $n$ unless it has at least $n + 2$ addition-subtraction steps. [*Hint:* See exercise 30.]

**34.** $[M26]$ Let $\lambda_0$, $\lambda_1$, $\ldots$, $\lambda_r$ be a polynomial chain in which all of the addition and subtraction steps are parameter steps, and in which there is at least one parameter multiplication. Assume that this scheme has $m$ multiplications and $k = r - m$ addition-subtractions, and that the polynomial computed by the chain has maximum degree $n$. Prove that all polynomials computable by this chain, for which the coefficient of $x^n$ is not zero, can be computed by another chain that has at most $m$ multiplications and at most $k$ additions, and no subtractions; furthermore the last step of the new chain should be the only parameter multiplication.

**► 35.** $[M25]$ Show that any polynomial chain that computes a general fourth-degree polynomial using three multiplications must have at least five addition-subtractions. [*Hint:* Assume that there are only four addition-subtractions, and show that exercise 34 applies; therefore the scheme must have a particular form that is incapable of representing all fourth-degree polynomials.]

**36.** $[M27]$ Continuing the previous exercise, show that any polynomial chain that computes a general sixth-degree polynomial using only four multiplications must have at least seven addition-subtractions.

**37.** $[M21]$ (T. S. Motzkin.) Show that "almost all" rational functions of the form
$$
(u_n x^n + u_{n-1} x^{n-1} + \cdots + u_1 x + u_0)/(x^n + v_{n-1} x^{n-1} + \cdots + v_1 x + v_0),
$$
with coefficients in a field $S$, can be evaluated using the scheme
$$
\alpha_1 + \beta_1/\bigl(x + \alpha_2 + \beta_2/\bigl(x + \cdots + \beta_n/(x + \alpha_{n+1})\ldots\bigr)\bigr),
$$
for suitable $\alpha_j$, $\beta_j$ in $S$. (This continued fraction scheme has $n$ divisions and $2n$ additions; by "almost all" rational functions we mean all except those whose coefficients satisfy some nontrivial polynomial equation.) Determine the $\alpha$'s and $\beta$'s for the rational function $(x^2 + 10x + 29)/(x^2 + 8x + 19)$.

<!-- [Vol. 2 | Book Page 519 | PDF Page 531] -->

**► 38.** $[HM32]$ (V. Y. Pan, 1962.) The purpose of this exercise is to prove that Horner's rule is really optimal if no preliminary adaptation of coefficients is made; we need $n$ multiplications and $n$ additions to compute $u_n x^n + \cdots + u_1 x + u_0$, if the variables $u_n$, $\ldots$, $u_1$, $u_0$, $x$, and arbitrary constants are given. Consider chains that are as before except that $u_n$, $\ldots$, $u_1$, $u_0$, $x$ are each considered to be variables; we may say, for example, that $\lambda_{-j-1} = u_j$, $\lambda_0 = x$. In order to show that Horner's rule is best, it is convenient to prove a somewhat more general theorem: Let $A = (a_{ij})$, $0 \le i \le m$, $0 \le j \le n$, be an $(m + 1) \times (n + 1)$ matrix of real numbers, of rank $n + 1$; and let $B = (b_0, \ldots, b_m)$ be a vector of real numbers. *Prove that any polynomial chain that computes*
$$
P(x; u_0, \ldots, u_n) = \sum_{i=0}^m (a_{i0} u_0 + \cdots + a_{in} u_n + b_i)x^i
$$
*involves at least $n$ chain multiplications.* (Note that this does not mean only that we are considering some fixed chain in which the parameters $\alpha_j$ are assigned values depending on $A$ and $B$; it means that both the chain *and* the values of the $\alpha$'s may depend on the given matrix $A$ and vector $B$. No matter how $A$, $B$, and the values of $\alpha_j$ are chosen, it is impossible to compute $P(x; u_0, \ldots, u_n)$ without doing $n$ "chain-step" multiplications.) The assumption that $A$ has rank $n + 1$ implies that $m \ge n$. [*Hint:* Show that from any such scheme we can derive another that has fewer chain multiplications and that has $n$ decreased by one.]

**39.** $[M29]$ (T. S. Motzkin, 1954.) Show that schemes of the form
$$
w_1 = x(x + \alpha_1) + \beta_1, \qquad w_k = w_{k-1}(w_1 + \gamma_k x + \alpha_k) + \delta_k x + \beta_k \quad\text{for } 1 < k \le m,
$$
where the $\alpha_k$, $\beta_k$ are real and the $\gamma_k$, $\delta_k$ are integers, can be used to evaluate all monic polynomials of degree $2m$ over the real numbers. (We may have to choose $\alpha_k$, $\beta_k$, $\gamma_k$, and $\delta_k$ differently for different polynomials.) Try to let $\delta_k = 0$ whenever possible.

**40.** $[M41]$ Can the lower bound in the number of multiplications in Theorem C be raised from $\lfloor n/2 \rfloor + 1$ to $\lceil n/2 \rceil + 1$? (See exercise 33.)

**41.** $[22]$ Show that the real and imaginary parts of $(a + bi)(c + di)$ can be obtained by doing $3$ multiplications and $5$ additions of real numbers, where two of the additions involve $a$ and $b$ only.

**42.** $[36]$ (M. Paterson and L. Stockmeyer.) (a) Prove that a polynomial chain with $m \ge 2$ chain multiplications has at most $m^2 + 1$ degrees of freedom. (b) Show that for all $n \ge 2$ there exist polynomials of degree $n$, all of whose coefficients are $0$ or $1$, that cannot be evaluated by any polynomial chain with fewer than $\lfloor \sqrt{n}\,\rfloor$ multiplications, if we require all parameters $\alpha_j$ to be integers. (c) Show that any polynomial of degree $n$ with integer coefficients can be evaluated by an all-integer algorithm that performs at most $2\lfloor \sqrt{n}\,\rfloor$ multiplications, if we don't care how many additions we do.

**43.** $[22]$ Explain how to evaluate $x^n + \cdots + x + 1$ with $2l(n + 1) - 2$ multiplications and $l(n + 1)$ additions (no divisions or subtractions), where $l(n)$ is the function studied in Section 4.6.3.

**► 44.** $[M25]$ Show that any monic polynomial $u(x) = x^n + u_{n-1} x^{n-1} + \cdots + u_0$ can be evaluated with $\frac{1}{2}n + O(\log n)$ multiplications and $\le \frac{5}{4}n$ additions, using parameters $\alpha_1$, $\alpha_2$, $\ldots$ that are polynomials in $u_{n-1}$, $u_{n-2}$, $\ldots$ with integer coefficients. [*Hint:* Consider first the case $n = 2^l$.]

<!-- [Vol. 2 | Book Page 520 | PDF Page 532] -->

**► 45.** $[HM22]$ Let $(t_{ijk})$ be an $m \times n \times s$ tensor, and let $F$, $G$, $H$ be nonsingular matrices of respective sizes $m \times m$, $n \times n$, $s \times s$. If
$$
T_{ijk} = \sum_{i'=1}^m \sum_{j'=1}^n \sum_{k'=1}^s F_{ii'} G_{jj'} H_{kk'} t_{i'j'k'}
$$
for all $i$, $j$, $k$, prove that the tensor $(T_{ijk})$ has the same rank as $(t_{ijk})$. [*Hint:* Consider what happens when $F^{-1}$, $G^{-1}$, $H^{-1}$ are applied in the same way to $(T_{ijk})$.]

**46.** $[M28]$ Prove that all pairs $(z_1, z_2)$ of bilinear forms in $(x_1, x_2)$ and $(y_1, y_2)$ can be evaluated with at most three chain multiplications. In other words, show that every $2 \times 2 \times 2$ tensor has rank $\le 3$.

**47.** $[M25]$ Prove that for all $m$, $n$, and $s$ there exists an $m \times n \times s$ tensor whose rank is at least $\lceil mns/(m + n + s) \rceil$. Conversely, show that every $m \times n \times s$ tensor has rank at most $mns/\max(m, n, s)$.

**48.** $[M21]$ If $(t_{ijk})$ and $(t'_{ijk})$ are tensors of sizes $m \times n \times s$ and $m' \times n' \times s'$, respectively, their *direct sum* $(t_{ijk}) \oplus (t'_{ijk}) = (t''_{ijk})$ is the $(m + m') \times (n + n') \times (s + s')$ tensor defined by $t''_{ijk} = t_{ijk}$ if $i \le m$, $j \le n$, $k \le s$; $t''_{ijk} = t'_{i-m,j-n,k-s}$ if $i > m$, $j > n$, $k > s$; and $t''_{ijk} = 0$ otherwise. Their *direct product* $(t_{ijk}) \otimes (t'_{ijk}) = (t'''_{ijk})$ is the $mm' \times nn' \times ss'$ tensor defined by $t_{\langle ii' \rangle \langle jj' \rangle \langle kk' \rangle} = t_{ijk} t'_{i'j'k'}$. Derive the upper bounds $\operatorname{rank}(t''_{ijk}) \le \operatorname{rank}(t_{ijk}) + \operatorname{rank}(t'_{ijk})$ and $\operatorname{rank}(t'''_{ijk}) \le \operatorname{rank}(t_{ijk}) \cdot \operatorname{rank}(t'_{ijk})$.

**► 49.** $[HM25]$ Show that the rank of an $m \times n \times 1$ tensor $(t_{ijk})$ is the same as its rank as an $m \times n$ matrix $(t_{ij1})$, according to the traditional definition of matrix rank as the maximum number of linearly independent rows.

**50.** $[HM20]$ (S. Winograd.) Let $(t_{ijk})$ be the $mn \times n \times m$ tensor corresponding to multiplication of an $m \times n$ matrix by an $n \times 1$ column vector. Prove that the rank of $(t_{ijk})$ is $mn$.

**► 51.** $[M24]$ (S. Winograd.) Devise an algorithm for cyclic convolution of degree $2$ that uses $2$ multiplications and $4$ additions, not counting operations on the $x_i$. Similarly, devise an algorithm for degree $3$, using $4$ multiplications and $11$ additions. (See (69), which solves the analogous problem for degree $4$.)

**52.** $[M25]$ (S. Winograd.) Let $n = n'n''$ where $n' \perp n''$. Given normal schemes for cyclic convolutions of degrees $n'$ and $n''$, using respectively $(m', m'')$ chain multiplications, $(p', p'')$ parameter multiplications, and $(a', a'')$ additions, show how to construct a normal scheme for cyclic convolution of degree $n$ using $m'm''$ chain multiplications, $p'n'' + m'p''$ parameter multiplications, and $a'n'' + m'a''$ additions.

**53.** $[HM40]$ (S. Winograd.) Let $\omega$ be a complex $m$th root of unity, and consider the one-dimensional discrete Fourier transform
$$
f(s) = \sum_{t=1}^m F(t)\,\omega^{st}, \qquad\text{for } 1 \le s \le m.
$$
- **a)** When $m = p^e$ is a power of an odd prime, show that efficient normal schemes for computing cyclic convolutions of degrees $(p - 1)p^k$, for $0 \le k < e$, will lead to efficient algorithms for computing the Fourier transform on $m$ complex numbers. Give a similar construction for the case $p = 2$.
- **b)** When $m = m'm''$ and $m' \perp m''$, show that Fourier transformation algorithms for $m'$ and $m''$ can be combined to yield a Fourier transformation algorithm for $m$ elements.

<!-- [Vol. 2 | Book Page 521 | PDF Page 533] -->

**54.** $[M23]$ Theorem W refers to an infinite field. How many elements must a finite field have in order for the proof of Theorem W to be valid?

**55.** $[HM22]$ Determine the rank of tensor (74) when $P$ is an *arbitrary* $n \times n$ matrix.

**56.** $[M32]$ (V. Strassen.) Show that any polynomial chain that evaluates a set of *quadratic forms* $\sum_{i=1}^n \sum_{j=1}^n \tau_{ijk} x_i x_k$ for $1 \le k \le s$ must use at least $\frac{1}{2}\operatorname{rank}(\tau_{ijk} + \tau_{jik})$ chain multiplications altogether. [*Hint:* Show that the minimum number of chain multiplications is the minimum rank of $(t_{ijk})$ taken over all tensors $(t_{ijk})$ such that $t_{ijk} + t_{jik} = \tau_{ijk} + \tau_{jik}$ for all $i$, $j$, $k$.] Use this to prove that any polynomial chain that evaluates a set of bilinear forms (47) corresponding to a tensor $(t_{ijk})$, whether normal or abnormal, must use at least $\frac{1}{2}\operatorname{rank}(t_{ijk})$ chain multiplications.

**57.** $[M20]$ Show that fast Fourier transforms can be used to compute the coefficients of the product $x(u)y(u)$ of two given polynomials of degree $n$, using $O(n \log n)$ operations of (exact) addition and multiplication of complex numbers. [*Hint:* Consider the product of Fourier transforms of the coefficients.]

**58.** $[HM28]$ (a) Show that any realization $(A, B, C)$ of the polynomial multiplication tensor (55) must have the following property: Any nonzero linear combination of the three rows of $A$ must be a vector with at least four nonzero elements; and any nonzero linear combination of the four rows of $B$ must have at least three nonzero elements. (b) Find a realization $(A, B, C)$ of (55) that uses only $0$, $+1$, and $-1$ as elements, where $r = 8$. Try to use as many $0$s as possible.

**► 59.** $[M40]$ (H. J. Nussbaumer, 1980.) The text defines the cyclic convolution of two sequences $(x_0, x_1, \ldots, x_{n-1})$ and $(y_0, y_1, \ldots, y_{n-1})$ to be the sequence $(z_0, z_1, \ldots, z_{n-1})$ where $z_k = x_0 y_k + \cdots + x_k y_0 + x_{k+1} y_{n-1} + \cdots + x_{n-1} y_{k+1}$. Let us define the *negacyclic convolution* similarly, but with
$$
z_k = x_0 y_k + \cdots + x_k y_0 - (x_{k+1} y_{n-1} + \cdots + x_{n-1} y_{k+1}).
$$
Construct efficient algorithms for cyclic and negacyclic convolution over the integers when $n$ is a power of $2$. Your algorithms should deal entirely with integers, and they should perform at most $O(n \log n)$ multiplications and at most $O(n \log n \log\log n)$ additions or subtractions or divisions of even numbers by $2$. [*Hint:* A cyclic convolution of order $2n$ can be reduced to cyclic and negacyclic convolutions of order $n$, using (59).]

**60.** $[M27]$ (V. Y. Pan.) The problem of $(m \times n)$ times $(n \times s)$ matrix multiplication corresponds to an $mn \times ns \times sm$ tensor $(t_{\langle i,j' \rangle \langle j,k' \rangle \langle k,i' \rangle})$ where $t_{\langle i,j' \rangle \langle j,k' \rangle \langle k,i' \rangle} = 1$ if and only $i' = i$ and $j' = j$ and $k' = k$. The rank of this tensor $T(m, n, s)$ is the smallest number $r$ such that numbers $a_{ij'l}$, $b_{jk'l}$, $c_{ki'l}$ exist satisfying
$$
\sum_{\substack{1 \le i \le m \\ 1 \le j \le n \\ 1 \le k \le s}} x_{ij} y_{jk} z_{ki} = \sum_{1 \le l \le r} \left(\sum_{\substack{1 \le i \le m \\ 1 \le j' \le n}} a_{ij'l} x_{ij'}\right) \left(\sum_{\substack{1 \le j \le n \\ 1 \le k' \le s}} b_{jk'l} y_{jk'}\right) \left(\sum_{\substack{1 \le k \le s \\ 1 \le i' \le m}} c_{ki'l} z_{ki'}\right).
$$
Let $M(n)$ be the rank of $T(n, n, n)$. The purpose of this exercise is to exploit the symmetry of such a trilinear representation, obtaining efficient realizations of matrix multiplication over the integers when $m = n = s = 2\nu$. For convenience we divide the indices $\{1, \ldots, n\}$ into two subsets $O = \{1, 3, \ldots, n - 1\}$ and $E = \{2, 4, \ldots, n\}$ of $\nu$ elements each, and we set up a one-to-one correspondence between $O$ and $E$ by the rule $\tilde{\imath} = i + 1$ if $i \in O$; $\tilde{\imath} = i - 1$ if $i \in E$. Thus we have $\tilde{\tilde{\imath}} = i$ for all indices $i$.

<!-- [Vol. 2 | Book Page 522 | PDF Page 534] -->

- **a)** The identity
$$
abc + ABC = (a + A)(b + B)(c + C) - (a + A)bC - A(b + B)c - aB(c + C)
$$
implies that
$$
\sum_{1 \le i,j,k \le n} x_{ij} y_{jk} z_{ki} = \sum_{(i,j,k) \in S} (x_{ij} + x_{\tilde{\kappa}\tilde{\imath}})(y_{jk} + y_{\tilde{\imath}\tilde{\jmath}})(z_{ki} + z_{\tilde{\jmath}\tilde{\kappa}}) - \Sigma_1 - \Sigma_2 - \Sigma_3,
$$
where $S = E \times E \times E \cup E \times E \times O \cup E \times O \times E \cup O \times E \times E$ is the set of all triples of indices containing at most one odd index; $\Sigma_1$ is the sum of all terms of the form $(x_{ij} + x_{\tilde{\kappa}\tilde{\imath}}) y_{jk} z_{\tilde{\jmath}\tilde{\kappa}}$ for $(i, j, k) \in S$; and $\Sigma_2$, $\Sigma_3$ similarly are sums of the terms $x_{\tilde{\kappa}\tilde{\imath}}(y_{jk} + y_{\tilde{\imath}\tilde{\jmath}})z_{ki}$, $x_{ij} y_{\tilde{\imath}\tilde{\jmath}}(z_{ki} + z_{\tilde{\jmath}\tilde{\kappa}})$. Clearly $S$ has $4\nu^3 = \frac{1}{2}n^3$ terms. Show that each of $\Sigma_1$, $\Sigma_2$, $\Sigma_3$ can be realized as the sum of $3\nu^2$ trilinear terms; furthermore, if the $3\nu$ triples of the forms $(i, i, \tilde{\imath})$ and $(i, \tilde{\imath}, i)$ and $(\tilde{\imath}, i, i)$ are removed from $S$, we can modify $\Sigma_1$, $\Sigma_2$, and $\Sigma_3$ in such a way that the identity is still valid, without adding any new trilinear terms. Thus $M(n) \le \frac{1}{2}n^3 + \frac{9}{4}n^2 - \frac{3}{2}n$ when $n$ is even.
- **b)** Apply the method of (a) to show that two *independent* matrix multiplication problems of size $m \times n \times s$ can be performed with $mns + mn + ns + sm$ noncommutative multiplications.

**61.** $[M26]$ Let $(t_{ijk})$ be a tensor over an arbitrary field. We define $\operatorname{rank}_d(t_{ijk})$ as the minimum value of $r$ such that there is a realization of the form
$$
\sum_{l=1}^r a_{il}(u) b_{jl}(u) c_{kl}(u) = t_{ijk} u^d + O(u^{d+1}),
$$
where $a_{il}(u)$, $b_{jl}(u)$, $c_{kl}(u)$ are polynomials in $u$ over the field. Thus $\operatorname{rank}_0$ is the ordinary rank of a tensor. Prove that
- **a)** $\operatorname{rank}_{d+1}(t_{ijk}) \le \operatorname{rank}_d(t_{ijk})$;
- **b)** $\operatorname{rank}(t_{ijk}) \le \binom{d+2}{2} \operatorname{rank}_d(t_{ijk})$;
- **c)** $\operatorname{rank}_d\bigl((t_{ijk}) \oplus (t'_{ijk})\bigr) \le \operatorname{rank}_d(t_{ijk}) + \operatorname{rank}_d(t'_{ijk})$, in the sense of exercise 48;
- **d)** $\operatorname{rank}_{d+d'}\bigl((t_{ijk}) \otimes (t'_{ijk})\bigr) \le \operatorname{rank}_d(t_{ijk}) \cdot \operatorname{rank}_{d'}(t'_{ijk})$;
- **e)** $\operatorname{rank}_{d+d'}\bigl((t_{ijk}) \otimes (t'_{ijk})\bigr) \le \operatorname{rank}_{d'}\bigl(r(t'_{ijk})\bigr)$, where $r = \operatorname{rank}_d(t_{ijk})$ and $rT$ denotes the direct sum $T \oplus \cdots \oplus T$ of $r$ copies of $T$.

**62.** $[M24]$ The *border rank* of $(t_{ijk})$, denoted by $\underline{\operatorname{rank}}(t_{ijk})$, is $\min_{d \ge 0} \operatorname{rank}_d(t_{ijk})$, where $\operatorname{rank}_d$ is defined in exercise 61. Prove that the tensor $\bigl(\begin{smallmatrix} 1 & 0 \\ 0 & 1 \end{smallmatrix}\bigr)\bigl(\begin{smallmatrix} 0 & 1 \\ 0 & 0 \end{smallmatrix}\bigr)$ has rank $3$ but border rank $2$, over every field.

**63.** $[HM30]$ Let $T(m, n, s)$ be the tensor for matrix multiplication as in exercise 60, and let $M(N)$ be the rank of $T(N, N, N)$.
- **a)** Show that $T(m, n, s) \otimes T(M, N, S) = T(mM, nN, sS)$.
- **b)** Show that $\operatorname{rank}_d\bigl(T(mN, nN, sN)\bigr) \le \operatorname{rank}_d\bigl(M(N)T(m, n, s)\bigr)$ (see exercise 61(e)).
- **c)** If $T(m, n, s)$ has rank $\le r$, show that $M(N) = O\bigl(N^{\omega(m,n,s,r)}\bigr)$ as $N \to \infty$, where $\omega(m, n, s, r) = 3 \log r / \log mns$.
- **d)** If $T(m, n, s)$ has border rank $\le r$, show that $M(N) = O\bigl(N^{\omega(m,n,s,r)}(\log N)^2\bigr)$.

**64.** $[M30]$ (A. Schönhage.) Show that $\operatorname{rank}_2\bigl(T(3, 3, 3)\bigr) \le 21$, so $M(N) = O(N^{2.78})$.

**► 65.** $[M27]$ (A. Schönhage.) Show that $\operatorname{rank}_2\bigl(T(m, 1, n) \oplus T(1, (m - 1)(n - 1), 1)\bigr) = mn + 1$. *Hint:* Consider the trilinear form
$$
\sum_{i=1}^m \sum_{j=1}^n (x_i + u X_{ij})(y_j + u Y_{ij})(Z + u^2 z_{ij}) - (x_1 + \cdots + x_m)(y_1 + \cdots + y_n)Z
$$

<!-- [Vol. 2 | Book Page 523 | PDF Page 535] -->
when $\sum_{i=1}^m X_{ij} = \sum_{j=1}^n Y_{ij} = 0$.

**66.** $[HM33]$ We can now use the result of exercise 65 to sharpen the asymptotic bounds of exercise 63.
- **a)** Prove that the limit $\omega = \lim_{n \to \infty} \log M(n) / \log n$ exists.
- **b)** Prove that $(mns)^{\omega/3} \le \underline{\operatorname{rank}}\bigl(T(m, n, s)\bigr)$.
- **c)** Let $t$ be the tensor $T(m, n, s) \oplus T(M, N, S)$. Prove that $(mns)^{\omega/3} + (MNS)^{\omega/3} \le \underline{\operatorname{rank}}(t)$. *Hint:* Consider direct products of $t$ with itself.
- **d)** Therefore $16^{\omega/3} + 9^{\omega/3} \le 17$, and we have $\omega < 2.55$.

**67.** $[HM40]$ (D. Coppersmith and S. Winograd.) By generalizing exercises 65 and 66 we can obtain even better upper bounds on $\omega$.
- **a)** Say that the tensor $(t_{ijk})$ is *nondegenerate* if $\operatorname{rank}(t_{i(jk)}) = m$, $\operatorname{rank}(t_{j(ki)}) = n$, and $\operatorname{rank}(t_{k(ij)}) = s$, in the notation of Lemma T. Prove that the tensor $T(m, n, s)$ for $mn \times ns$ matrix multiplication is nondegenerate.
- **b)** Show that the direct sum of nondegenerate tensors is nondegenerate.
- **c)** An $m \times n \times s$ tensor $t$ with realization $(A, B, C)$ of length $r$ is called *improvable* if it is nondegenerate and there are nonzero elements $d_1$, $\ldots$, $d_r$ such that $\sum_{l=1}^r a_{il} b_{jl} d_l = 0$ for $1 \le i \le m$ and $1 \le j \le n$. Prove that in such a case $t \oplus T(1, q, 1)$ has border rank $\le r$, where $q = r - m - n$. *Hint:* There are $q \times r$ matrices $V$ and $W$ such that $\sum_{l=1}^r v_{il} b_{jl} d_l = \sum_{l=1}^r a_{il} w_{jl} d_l = 0$ and $\sum_{l=1}^r v_{il} w_{jl} d_l = \delta_{ij}$ for all relevant $i$ and $j$.
- **d)** Explain why the result of exercise 65 is a special of (c).
- **e)** Prove that $\operatorname{rank}\bigl(T(m, n, s)\bigr) \le r$ implies
$$
\operatorname{rank}_2\bigl(T(m, n, s) \oplus T(1, r - n(m + s - 1), 1)\bigr) \le r + n.
$$
- **f)** Therefore $\omega$ is strictly less than $\log M(n)/\log n$ for all $n > 1$.
- **g)** Generalize (c) to the case where $(A, B, C)$ realizes $t$ only in the weaker sense of exercise 61.
- **h)** From (d) we have $\underline{\operatorname{rank}}\bigl(T(3, 1, 3) \oplus T(1, 4, 1)\bigr) \le 10$; thus by exercise 61(d) we also have $\underline{\operatorname{rank}}\bigl(T(9, 1, 9) \oplus 2T(3, 4, 3) \oplus T(1, 16, 1)\bigr) \le 100$. Prove that if we simply delete the rows of $A$ and $B$ that correspond to the $16 + 16$ variables of $T(1, 16, 1)$, we obtain a realization of $T(9, 1, 9) \oplus 2T(3, 4, 3)$ that is improvable. Therefore we have in fact $\underline{\operatorname{rank}}\bigl(T(9, 1, 9) \oplus 2T(3, 4, 3) \oplus T(1, 34, 1)\bigr) \le 100$.
- **i)** Generalizing exercise 66(c), show that
$$
\sum_{p=1}^t (m_p n_p s_p)^{\omega/3} \le \underline{\operatorname{rank}}\left(\bigoplus_{p=1}^t T(m_p, n_p, s_p)\right).
$$
- **j)** Therefore $\omega < 2.5$.

**68.** $[M45]$ Is there a way to evaluate the polynomial
$$
\sum_{1 \le i < j \le n} x_i x_j = x_1 x_2 + \cdots + x_{n-1} x_n
$$
with fewer than $n - 1$ multiplications and $2n - 4$ additions? (There are $\binom{n}{2}$ terms.)

**► 69.** $[HM27]$ (V. Strassen, 1973.) Show that the determinant (31) of an $n \times n$ matrix can be evaluated by doing $O(n^5)$ multiplications and $O(n^5)$ additions or subtractions, and no divisions. [*Hint:* Consider $\det(I + Y)$ where $Y = X - I$.]

<!-- [Vol. 2 | Book Page 524 | PDF Page 536] -->

**► 70.** $[HM25]$ The *characteristic polynomial* $f_X(\lambda)$ of a matrix $X$ is defined to be $\det(\lambda I - X)$. Prove that if $X = \bigl(\begin{smallmatrix} x & u \\ v & Y \end{smallmatrix}\bigr)$, where $X$, $u$, $v$, and $Y$ are respectively of sizes $n \times n$, $1 \times (n - 1)$, $(n - 1) \times 1$, and $(n - 1) \times (n - 1)$, we have
$$
f_X(\lambda) = f_Y(\lambda)\left(\lambda - x - \frac{uv}{\lambda} - \frac{uYv}{\lambda^2} - \frac{uY^2v}{\lambda^3} - \cdots\right).
$$
Show that this relation allows us to compute the coefficients of $f_X$ with about $\frac{1}{4}n^4$ multiplications, $\frac{1}{4}n^4$ addition-subtractions, and no divisions. *Hint:* Use the identity
$$
\begin{pmatrix} A & B \\ C & D \end{pmatrix} = \begin{pmatrix} I & 0 \\ 0 & D \end{pmatrix} \begin{pmatrix} A - BD^{-1}C & B \\ 0 & I \end{pmatrix} \begin{pmatrix} I & 0 \\ D^{-1}C & I \end{pmatrix},
$$
which holds for any matrices $A$, $B$, $C$, and $D$ of respective sizes $l \times l$, $l \times m$, $m \times l$, and $m \times m$ when $D$ is nonsingular.

**► 71.** $[HM30]$ A *quolynomial chain* is like a polynomial chain except that it allows division as well as addition, subtraction, and multiplication. Prove that if $f(x_1, \ldots, x_n)$ can be computed by a quolynomial chain that has $m$ chain multiplications and $d$ divisions, then $f(x_1, \ldots, x_n)$ and all $n$ of its partial derivatives $\partial f(x_1, \ldots, x_n)/\partial x_k$ for $1 \le k \le n$ can be computed by a single quolynomial chain that has at most $3m + d$ chain multiplications and $2d$ divisions. (Consequently, for example, any efficient method for calculating the determinant of a matrix leads to an efficient method for calculating all of its cofactors, hence an efficient method for computing the inverse matrix.)

**72.** $[M48]$ Is it possible to determine the rank of any given tensor $(t_{ijk})$ over, say, the field of rational numbers, in a finite number of steps?

**73.** $[HM25]$ (J. Morgenstern, 1973.) Prove that any polynomial chain for the discrete Fourier transform (37) has at least $\frac{1}{2}m_1 \ldots m_n \lg m_1 \ldots m_n$ addition-subtractions, if there are no chain multiplications and if every parameter multiplication is by a complex-valued constant with $|\alpha_j| \le 1$. *Hint:* Consider the matrices of the linear transformations computed by the first $k$ steps.

**74.** $[HM35]$ (A. Nozaki, 1978.) Most of the theory of polynomial evaluation is concerned with bounds on chain multiplications, but multiplication by noninteger constants can also be essential. The purpose of this exercise is to develop an appropriate theory of constants. Let us say that vectors $v_1$, $\ldots$, $v_s$ of real numbers are *Z-dependent* if there are integers $(k_1, \ldots, k_s)$ such that $\gcd(k_1, \ldots, k_s) = 1$ and $k_1 v_1 + \cdots + k_s v_s$ is an all-integer vector. If no such $(k_1, \ldots, k_s)$ exist, the vectors $v_1$, $\ldots$, $v_s$ are *Z-independent*.
- **a)** Prove that if the columns of an $r \times s$ matrix $V$ are Z-independent, so are the columns of $VU$, when $U$ is any $s \times s$ unimodular matrix (a matrix of integers whose determinant is $\pm 1$).
- **b)** Let $V$ be an $r \times s$ matrix with Z-independent columns. Prove that a polynomial chain to evaluate the elements of $Vx$ from inputs $x_1$, $\ldots$, $x_s$, where $x = (x_1, \ldots, x_s)^T$, needs at least $s$ multiplications.
- **c)** Let $V$ be an $r \times t$ matrix having $s$ columns that are Z-independent. Prove that a polynomial chain to evaluate the elements of $Vx$ from inputs $x_1$, $\ldots$, $x_t$, where $x = (x_1, \ldots, x_t)^T$, needs at least $s$ multiplications.
- **d)** Show how to compute the pair of values $\{x/2 + y,\, x + y/3\}$ from $x$ and $y$ using only one multiplication, although two multiplications are needed to compute the pair $\{x/2 + y,\, x + y/2\}$.
