<!-- [Vol. 2 | Book Page 439 | PDF Page 451] -->

## \*4.6.2. Factorization of Polynomials

Let us now consider the problem of *factoring* polynomials, not merely finding the greatest common divisor of two or more of them.

### Factoring modulo $p$.

As in the case of integer numbers (Sections 4.5.2, 4.5.4), the problem of factoring seems to be more difficult than finding the greatest common divisor. But factorization of polynomials modulo a prime integer $p$ is not as hard to do as we might expect. It is much easier to find the factors of an arbitrary polynomial of degree $n$, modulo 2, than to use any known method to find the factors of an arbitrary $n$-bit binary number. This surprising situation is a consequence of an instructive factorization algorithm discovered in 1967 by Elwyn R. Berlekamp [*Bell System Technical J.* **46** (1967), 1853–1859].

Let $p$ be a prime number; all arithmetic on polynomials in the following discussion will be done modulo $p$. Suppose that someone has given us a polynomial $u(x)$, whose coefficients are chosen from the set $\{0, 1, \dots, p - 1\}$; we may assume that $u(x)$ is monic. Our goal is to express $u(x)$ in the form

$$u(x) = p_1(x)^{e_1} \dots p_r(x)^{e_r}, \tag{1}$$

where $p_1(x), \dots, p_r(x)$ are distinct, monic, irreducible polynomials.

As a first step, we can use a standard technique to determine whether any of the exponents $e_1, \dots, e_r$ are greater than unity. If

$$u(x) = u_n x^n + \dots + u_0 = v(x)^2 w(x), \tag{2}$$

then the derivative (formed in the usual way, but modulo $p$) is

$$u'(x) = n u_n x^{n-1} + \dots + u_1 = 2v(x)v'(x)w(x) + v(x)^2 w'(x), \tag{3}$$

and this is a multiple of the squared factor $v(x)$. Therefore our first step in factoring $u(x)$ is to form

$$\gcd\bigl(u(x), u'(x)\bigr) = d(x). \tag{4}$$

If $d(x)$ is equal to $1$, we know that $u(x)$ is *squarefree*, the product of distinct primes $p_1(x) \dots p_r(x)$. If $d(x)$ is not equal to $1$ and $d(x) \ne u(x)$, then $d(x)$ is a proper factor of $u(x)$; the relation between the factors of $d(x)$ and the factors of $u(x)/d(x)$ speeds up the factorization process nicely in this case (see exercises 34 and 36). Finally, if $d(x) = u(x)$, we must have $u'(x) = 0$; hence the coefficient $u_k$ of $x^k$ is nonzero only when $k$ is a multiple of $p$. This means that $u(x)$ can be written as a polynomial of the form $v(x^p)$, and in such a case we have

$$u(x) = v(x^p) = \bigl(v(x)\bigr)^p; \tag{5}$$

the factorization process can be completed by finding the irreducible factors of $v(x)$ and raising them to the $p$th power.

<!-- [Vol. 2 | Book Page 440 | PDF Page 452] -->

Identity (5) may appear somewhat strange to the reader; it is an important fact that is basic to Berlekamp's algorithm and to several other methods we shall discuss. We can prove it as follows: If $v_1(x)$ and $v_2(x)$ are any polynomials modulo $p$, then

$$\begin{aligned}
\bigl(v_1(x) + v_2(x)\bigr)^p &= v_1(x)^p + \binom{p}{1} v_1(x)^{p-1} v_2(x) + \dots + \binom{p}{p-1} v_1(x) v_2(x)^{p-1} + v_2(x)^p \\
&= v_1(x)^p + v_2(x)^p,
\end{aligned}$$

since the binomial coefficients $\binom{p}{1}, \dots, \binom{p}{p-1}$ are all multiples of $p$. Furthermore if $a$ is any integer, we have $a^p \equiv a \pmod{p}$ by Fermat's theorem. Therefore when $v(x) = v_m x^m + v_{m-1} x^{m-1} + \dots + v_0$, we find that

$$\begin{aligned}
v(x)^p &= (v_m x^m)^p + (v_{m-1} x^{m-1})^p + \dots + (v_0)^p \\
&= v_m x^{mp} + v_{m-1} x^{(m-1)p} + \dots + v_0 = v(x^p).
\end{aligned}$$

The remarks above show that the problem of factoring a polynomial reduces to the problem of factoring a squarefree polynomial. Let us therefore assume that

$$u(x) = p_1(x) p_2(x) \dots p_r(x) \tag{6}$$

is the product of distinct primes. How can we be clever enough to discover the $p_j(x)$'s when only $u(x)$ is given? Berlekamp's idea is to make use of the Chinese remainder theorem, which is valid for polynomials just as it is valid for integers (see exercise 3). If $(s_1, s_2, \dots, s_r)$ is any $r$-tuple of integers $\bmod p$, the Chinese remainder theorem implies that *there is a unique polynomial $v(x)$ such that*

$$\begin{gathered}
v(x) \equiv s_1 \pmod{p_1(x)}, \qquad \dots, \qquad v(x) \equiv s_r \pmod{p_r(x)}, \\
\deg(v) < \deg(p_1) + \deg(p_2) + \dots + \deg(p_r) = \deg(u).
\end{gathered} \tag{7}$$

The notation "$g(x) \equiv h(x) \pmod{f(x)}$" that appears here has the same meaning as "$g(x) \equiv h(x) \pmod{f(x) \text{ and } p}$" in exercise 3.2.2–11, since we are considering polynomial arithmetic modulo $p$. The polynomial $v(x)$ in (7) gives us a way to get at the factors of $u(x)$, for if $r \ge 2$ and $s_1 \ne s_2$, we will have $\gcd\bigl(u(x), v(x) - s_1\bigr)$ divisible by $p_1(x)$ but not by $p_2(x)$.

Since this observation shows that we can get information about the factors of $u(x)$ from appropriate solutions $v(x)$ of (7), let us analyze (7) more closely. In the first place we can observe that the polynomial $v(x)$ satisfies the condition $v(x)^p \equiv s_j^p = s_j \equiv v(x) \pmod{p_j(x)}$ for $1 \le j \le r$; therefore

$$v(x)^p \equiv v(x) \pmod{u(x)}, \qquad \deg(v) < \deg(u). \tag{8}$$

In the second place we have the basic polynomial identity

$$x^p - x \equiv (x - 0)(x - 1) \dots \bigl(x - (p - 1)\bigr) \pmod{p} \tag{9}$$

(see exercise 6); hence

$$v(x)^p - v(x) = \bigl(v(x) - 0\bigr)\bigl(v(x) - 1\bigr) \dots \bigl(v(x) - (p - 1)\bigr) \tag{10}$$

is an identity for any polynomial $v(x)$, when we are working modulo $p$. If $v(x)$ satisfies (8), it follows that $u(x)$ divides the left-hand side of (10), so every

<!-- [Vol. 2 | Book Page 441 | PDF Page 453] -->

irreducible factor of $u(x)$ must divide one of the $p$ relatively prime factors of the right-hand side of (10). In other words, *all* solutions of (8) must have the form of (7), for some $s_1, s_2, \dots, s_r$; there are exactly $p^r$ solutions of (8).

The solutions $v(x)$ to congruence (8) therefore provide a key to the factorization of $u(x)$. It may seem harder to find all solutions to (8) than to factor $u(x)$ in the first place, but in fact this is not true, since the set of solutions to (8) is closed under addition. Let $\deg(u) = n$; we can construct the $n \times n$ matrix

$$Q = \begin{pmatrix}
q_{0,0} & q_{0,1} & \dots & q_{0,n-1} \\
\vdots & \vdots & & \vdots \\
q_{n-1,0} & q_{n-1,1} & \dots & q_{n-1,n-1}
\end{pmatrix} \tag{11}$$

where

$$x^{pk} \equiv q_{k,n-1} x^{n-1} + \dots + q_{k,1} x + q_{k,0} \pmod{u(x)}. \tag{12}$$

Then $v(x) = v_{n-1} x^{n-1} + \dots + v_1 x + v_0$ is a solution to (8) if and only if

$$(v_0, v_1, \dots, v_{n-1})Q = (v_0, v_1, \dots, v_{n-1}); \tag{13}$$

for the latter equation holds if and only if

$$v(x) = \sum_j v_j x^j = \sum_j \sum_k v_k q_{k,j} x^j \equiv \sum_k v_k x^{pk} = v(x^p) \equiv v(x)^p \pmod{u(x)}.$$

Berlekamp's factoring algorithm therefore proceeds as follows:
- **B1.** Ensure that $u(x)$ is squarefree; in other words, if $\gcd\bigl(u(x), u'(x)\bigr) \ne 1$, reduce the problem of factoring $u(x)$, as stated earlier in this section.
- **B2.** Form the matrix $Q$ defined by (11) and (12). This can be done in one of two ways, depending on whether or not $p$ is very large, as explained below.
- **B3.** "Triangularize" the matrix $Q - I$, where $I = (\delta_{ij})$ is the $n \times n$ identity matrix, finding its rank $n - r$ and finding linearly independent vectors $v^{[1]}, \dots, v^{[r]}$ such that $v^{[j]}(Q - I) = (0, 0, \dots, 0)$ for $1 \le j \le r$. (The first vector $v^{[1]}$ may always be taken as $(1, 0, \dots, 0)$, representing the trivial solution $v^{[1]}(x) = 1$ to (8). The computation can be done using appropriate column operations, as explained in Algorithm N below.) *At this point, $r$ is the number of irreducible factors of $u(x)$*, because the solutions to (8) are the $p^r$ polynomials corresponding to the vectors $t_1 v^{[1]} + \dots + t_r v^{[r]}$ for all choices of integers $0 \le t_1, \dots, t_r < p$. Therefore if $r = 1$ we know that $u(x)$ is irreducible, and the procedure terminates.
- **B4.** Calculate $\gcd\bigl(u(x), v^{[2]}(x) - s\bigr)$ for $0 \le s < p$, where $v^{[2]}(x)$ is the polynomial represented by vector $v^{[2]}$. The result will be a nontrivial factorization of $u(x)$, because $v^{[2]}(x) - s$ is nonzero and has degree less than $\deg(u)$, and by exercise 7 we have

$$u(x) = \prod_{0 \le s < p} \gcd\bigl(v(x) - s,\, u(x)\bigr) \tag{14}$$

whenever $v(x)$ satisfies (8).

<!-- [Vol. 2 | Book Page 442 | PDF Page 454] -->

If the use of $v^{[2]}(x)$ does not succeed in splitting $u(x)$ into $r$ factors, further factors can be obtained by calculating $\gcd\bigl(v^{[k]}(x) - s, w(x)\bigr)$ for $0 \le s < p$ and all factors $w(x)$ found so far, for $k = 3, 4, \dots,$ until $r$ factors are obtained. (If we choose $s_i \ne s_j$ in (7), we obtain a solution $v(x)$ to (8) that distinguishes $p_i(x)$ from $p_j(x)$; some $v^{[k]}(x) - s$ will be divisible by $p_i(x)$ and not by $p_j(x)$, so this procedure will eventually find all of the factors.)

If $p$ is 2 or 3, the calculations of this step are quite efficient; but if $p$ is more than 25, say, there is a much better way to proceed, as we shall see later. $\blacksquare$

*Historical notes:* M. C. R. Butler [*Quart. J. Math.* **5** (1954), 102–107] observed that the matrix $Q - I$ corresponding to a squarefree polynomial with $r$ irreducible factors will have rank $n - r$, modulo $p$. Indeed, this fact was implicit in a more general result of K. Petr [*Časopis pro Pěstování Matematiky a Fysiky* **66** (1937), 85–94], who determined the characteristic polynomial of $Q$. See also Š. Schwarz, *Quart. J. Math.* **7** (1956), 110–124.

As an example of Algorithm B, let us now determine the factorization of

$$u(x) = x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8 \tag{15}$$

modulo 13. (This polynomial appears in several of the examples in Section 4.6.1.) A quick calculation using Algorithm 4.6.1E shows that $\gcd\bigl(u(x), u'(x)\bigr) = 1$; therefore $u(x)$ is squarefree, and we turn to step B2. Step B2 involves calculating the $Q$ matrix, which in this case is an $8 \times 8$ array. The first row of $Q$ is always $(1, 0, 0, \dots, 0)$, representing the polynomial $x^0 \bmod u(x) = 1$. The second row represents $x^{13} \bmod u(x)$, and, in general, $x^k \bmod u(x)$ may readily be determined as follows (for relatively small values of $k$): If

$$u(x) = x^n + u_{n-1} x^{n-1} + \dots + u_1 x + u_0$$

and if

$$x^k \equiv a_{k,n-1} x^{n-1} + \dots + a_{k,1} x + a_{k,0} \pmod{u(x)},$$

then

$$\begin{aligned}
x^{k+1} &\equiv a_{k,n-1} x^n + \dots + a_{k,1} x^2 + a_{k,0} x \\
&\equiv a_{k,n-1}(-u_{n-1} x^{n-1} - \dots - u_1 x - u_0) + a_{k,n-2} x^{n-1} + \dots + a_{k,0} x \\
&= a_{k+1,n-1} x^{n-1} + \dots + a_{k+1,1} x + a_{k+1,0},
\end{aligned}$$

where

$$a_{k+1,j} = a_{k,j-1} - a_{k,n-1} u_j. \tag{16}$$

In this formula $a_{k,-1}$ is treated as zero, so that $a_{k+1,0} = -a_{k,n-1} u_0$. The simple "shift register" recurrence (16) makes it easy to calculate $x^k \bmod u(x)$ for $k = 1, 2, 3, \dots, (n - 1)p$. Inside a computer, this calculation is of course generally done by maintaining a one-dimensional array $(a_{n-1}, \dots, a_1, a_0)$ and repeatedly setting

$$t \leftarrow a_{n-1}, \quad a_{n-1} \leftarrow (a_{n-2} - t u_{n-1}) \bmod p, \quad \dots, \quad a_1 \leftarrow (a_0 - t u_1) \bmod p,$$

<!-- [Vol. 2 | Book Page 443 | PDF Page 455] -->

and $a_0 \leftarrow (-t u_0) \bmod p$. (We have seen similar procedures in connection with random number generation, 3.2.2–(10).) For the example polynomial $u(x)$ in (15), we obtain the following sequence of coefficients of $x^k \bmod u(x)$, using arithmetic modulo 13:

$$\begin{array}{r@{\qquad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
k & a_{k,7} & a_{k,6} & a_{k,5} & a_{k,4} & a_{k,3} & a_{k,2} & a_{k,1} & a_{k,0} \\[2pt]
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\
2 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 \\
3 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \\
4 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\
5 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 \\
6 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
7 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
8 & 0 & 12 & 0 & 3 & 3 & 5 & 11 & 5 \\
9 & 12 & 0 & 3 & 3 & 5 & 11 & 5 & 0 \\
10 & 0 & 4 & 3 & 2 & 8 & 0 & 2 & 8 \\
11 & 4 & 3 & 2 & 8 & 0 & 2 & 8 & 0 \\
12 & 3 & 11 & 8 & 12 & 1 & 2 & 5 & 7 \\
13 & 11 & 5 & 12 & 10 & 11 & 7 & 1 & 2
\end{array}$$

Therefore the second row of $Q$ is $(2, 1, 7, 11, 10, 12, 5, 11)$. Similarly we may determine $x^{26} \bmod u(x), \dots, x^{91} \bmod u(x)$, and we find that

$$\begin{aligned}
Q &= \begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
2 & 1 & 7 & 11 & 10 & 12 & 5 & 11 \\
3 & 6 & 4 & 3 & 0 & 4 & 7 & 2 \\
4 & 3 & 6 & 5 & 1 & 6 & 2 & 3 \\
2 & 11 & 8 & 8 & 3 & 1 & 3 & 11 \\
6 & 11 & 8 & 6 & 2 & 7 & 10 & 9 \\
5 & 11 & 7 & 10 & 0 & 11 & 7 & 12 \\
3 & 3 & 12 & 5 & 0 & 11 & 9 & 12
\end{pmatrix}, \\
Q - I &= \begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
2 & 0 & 7 & 11 & 10 & 12 & 5 & 11 \\
3 & 6 & 3 & 3 & 0 & 4 & 7 & 2 \\
4 & 3 & 6 & 4 & 1 & 6 & 2 & 3 \\
2 & 11 & 8 & 8 & 2 & 1 & 3 & 11 \\
6 & 11 & 8 & 6 & 2 & 6 & 10 & 9 \\
5 & 11 & 7 & 10 & 0 & 11 & 6 & 12 \\
3 & 3 & 12 & 5 & 0 & 11 & 9 & 11
\end{pmatrix}.
\end{aligned} \tag{17}$$

That finishes step B2; the next step of Berlekamp's procedure requires finding the "null space" of $Q - I$. In general, suppose that $A$ is an $n \times n$ matrix over a field, whose rank $n - r$ is to be determined; suppose further that we wish to determine linearly independent vectors $v^{[1]}, v^{[2]}, \dots, v^{[r]}$ such that $v^{[1]}A = v^{[2]}A = \dots = v^{[r]}A = (0, \dots, 0)$. An algorithm for this calculation can be based on the observation that any column of $A$ may be multiplied by a nonzero quantity, and any multiple of one of its columns may be added to a different column, without changing the rank or the vectors $v^{[1]}, \dots, v^{[r]}$. (These

<!-- [Vol. 2 | Book Page 444 | PDF Page 456] -->

transformations amount to replacing $A$ by $AB$, where $B$ is a nonsingular matrix.) The following well-known "triangularization" procedure may therefore be used.

**Algorithm N** (*Null space algorithm*). Let $A$ be an $n \times n$ matrix, whose elements $a_{ij}$ belong to a field and have subscripts in the range $0 \le i, j < n$. This algorithm outputs $r$ vectors $v^{[1]}, \dots, v^{[r]}$, which are linearly independent over the field and satisfy $v^{[j]}A = (0, \dots, 0)$, where $n - r$ is the rank of $A$.
- **N1.** [Initialize.] Set $c_0 \leftarrow c_1 \leftarrow \dots \leftarrow c_{n-1} \leftarrow -1$, $r \leftarrow 0$. (During the calculation we will have $c_j \ge 0$ only if $a_{c_j j} = -1$ and all other entries of row $c_j$ are zero.)
- **N2.** [Loop on $k$.] Do step N3 for $k = 0, 1, \dots, n - 1$, then terminate the algorithm.
- **N3.** [Scan row for dependence.] If there is some $j$ in the range $0 \le j < n$ such that $a_{kj} \ne 0$ and $c_j < 0$, then do the following: Multiply column $j$ of $A$ by $-1/a_{kj}$ (so that $a_{kj}$ becomes equal to $-1$); then add $a_{ki}$ times column $j$ to column $i$ for all $i \ne j$; finally set $c_j \leftarrow k$. (Since it is not difficult to show that $a_{sj} = 0$ for all $s < k$, these operations have no effect on rows $0, 1, \dots, k - 1$ of $A$.)

On the other hand, if there is no $j$ in the range $0 \le j < n$ such that $a_{kj} \ne 0$ and $c_j < 0$, then set $r \leftarrow r + 1$ and output the vector

$$v^{[r]} = (v_0, v_1, \dots, v_{n-1})$$

defined by the rule

$$v_j = \begin{cases}
a_{ks}, & \text{if } c_s = j \ge 0; \\
1, & \text{if } j = k; \\
0, & \text{otherwise.}
\end{cases} \tag{18}$$

$\blacksquare$

An example will reveal the mechanism of this algorithm. Let $A$ be the matrix $Q - I$ of (17) over the field of integers modulo 13. When $k = 0$, we output the vector $v^{[1]} = (1, 0, 0, 0, 0, 0, 0, 0)$. When $k = 1$, we may take $j$ in step N3 to be either $0, 2, 3, 4, 5, 6,$ or $7$; the choice here is completely arbitrary, although it affects the particular vectors that are chosen to be output by the algorithm. For hand calculation, it is most convenient to pick $j = 5$, since $a_{15} = 12 = -1$ already; the column operations of step N3 then change $A$ to the matrix

$$\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
11 & 6 & 5 & 8 & 1 & 4 & 1 & 7 \\
3 & 3 & 9 & 5 & 9 & 6 & 6 & 4 \\
4 & 11 & 2 & 6 & 12 & 1 & 8 & 9 \\
5 & 11 & 11 & 7 & 10 & 6 & 1 & 10 \\
1 & 11 & 6 & 1 & 6 & 11 & 9 & 3 \\
12 & 3 & 11 & 9 & 6 & 11 & 12 & 2
\end{pmatrix}.$$

(The circled element in column "5", row "1", is used here to indicate that $c_5 = 1$. Remember that Algorithm N numbers the rows and columns of the matrix starting with 0, not 1.) When $k = 2$, we may choose $j = 4$ and proceed
<!-- [Vol. 2 | Book Page 445 | PDF Page 457] -->

in a similar way, obtaining the following matrices, which all have the same null space as $Q - I$:

$$\begin{array}{c@{\qquad}c}
k = 2 & k = 3 \\[4pt]
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
8 & 1 & 3 & 11 & 4 & 9 & 10 & 6 \\
2 & 4 & 7 & 1 & 1 & 5 & 9 & 3 \\
12 & 3 & 0 & 5 & 3 & 5 & 4 & 5 \\
0 & 1 & 2 & 5 & 7 & 0 & 3 & 0 \\
11 & 6 & 7 & 0 & 7 & 0 & 6 & 12
\end{pmatrix}
&
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
9 & 9 & 8 & 9 & 11 & 8 & 8 & 5 \\
1 & 10 & 4 & 11 & 4 & 4 & 0 & 0 \\
5 & 12 & 12 & 7 & 3 & 4 & 6 & 7 \\
2 & 7 & 2 & 12 & 9 & 11 & 11 & 2
\end{pmatrix}
\\[12pt]
k = 4 & k = 5 \\[4pt]
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & \boxed{12} \\
1 & 10 & 4 & 11 & 4 & 4 & 0 & 0 \\
8 & 2 & 6 & 10 & 11 & 11 & 0 & 9 \\
1 & 6 & 4 & 11 & 2 & 0 & 0 & 10
\end{pmatrix}
&
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 \\
0 & 0 & 0 & 0 & \boxed{12} & 0 & 0 & 0 \\
0 & \boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & \boxed{12} \\
\boxed{12} & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
5 & 0 & 0 & 0 & 5 & 5 & 0 & 9 \\
12 & 9 & 0 & 0 & 11 & 9 & 0 & 10
\end{pmatrix}
\end{array}$$

Now every column that has no circled entry is completely zero; so when $k = 6$ and $k = 7$ the algorithm outputs two more vectors, namely

$$v^{[2]} = (0, 5, 5, 0, 9, 5, 1, 0), \qquad v^{[3]} = (0, 9, 11, 9, 10, 12, 0, 1).$$

From the form of matrix $A$ after $k = 5$, it is evident that these vectors satisfy the equation $vA = (0, \dots, 0)$. Since the computation has produced three linearly independent vectors, $u(x)$ must have exactly three irreducible factors.

Finally we can go to step B4 of the factoring procedure. The calculation of $\gcd\bigl(u(x), v^{[2]}(x) - s\bigr)$ for $0 \le s < 13$, where $v^{[2]}(x) = x^6 + 5x^5 + 9x^4 + 5x^2 + 5x$, gives $x^5 + 5x^4 + 9x^3 + 5x + 5$ as the answer when $s = 0$, and $x^3 + 8x^2 + 4x + 12$ when $s = 2$; the gcd is unity for other values of $s$. Therefore $v^{[2]}(x)$ gives us only two of the three factors. Turning to $\gcd\bigl(v^{[3]}(x) - s,\, x^5 + 5x^4 + 9x^3 + 5x + 5\bigr)$, where $v^{[3]}(x) = x^7 + 12x^5 + 10x^4 + 9x^3 + 11x^2 + 9x$, we obtain the factor $x^4 + 2x^3 + 3x^2 + 4x + 6$ when $s = 6$, $x + 3$ when $s = 8$, and unity otherwise. Thus the complete factorization is

$$u(x) = (x^4 + 2x^3 + 3x^2 + 4x + 6)(x^3 + 8x^2 + 4x + 12)(x + 3). \tag{19}$$

Let us now estimate the running time of Berlekamp's method when an $n$th degree polynomial is factored modulo $p$. First assume that $p$ is relatively small, so that the four arithmetic operations can be done modulo $p$ in essentially a fixed length of time. (Division modulo $p$ can be converted to multiplication, by storing a table of reciprocals as suggested in exercise 9; for example, when working modulo 13, we have $\frac{1}{2} = 7$, $\frac{1}{3} = 9$, etc.) The computation in step B1

<!-- [Vol. 2 | Book Page 446 | PDF Page 458] -->

takes $O(n^2)$ units of time; step B2 takes $O(pn^2)$. For step B3 we use Algorithm N, which requires $O(n^3)$ units of time at most. Finally, in step B4 we can observe that the calculation of $\gcd\bigl(f(x), g(x)\bigr)$ by Euclid's algorithm takes $O\bigl(\deg(f)\deg(g)\bigr)$ units of time; hence the calculation of $\gcd\bigl(v^{[j]}(x) - s, w(x)\bigr)$ for fixed $j$ and $s$ and for all factors $w(x)$ of $u(x)$ found so far takes $O(n^2)$ units. Step B4 therefore requires $O(prn^2)$ units of time at most. *Berlekamp's procedure factors an arbitrary polynomial of degree $n$, modulo $p$, in $O(n^3 + prn^2)$ steps*, when $p$ is a small prime; and exercise 5 shows that the average number of factors, $r$, is approximately $\ln n$. Thus the algorithm is much faster than any known methods of factoring $n$-digit numbers in the $p$-ary number system.

Of course, when $n$ and $p$ are small, a trial-and-error factorization procedure analogous to Algorithm 4.5.4A will be even faster than Berlekamp's method. Exercise 1 implies that it is a good idea to cast out factors of small degree first when $p$ is small, before going to any more complicated procedure, even when $n$ is large.

When $p$ is large, a different implementation of Berlekamp's procedure would be used for the calculations. Division modulo $p$ would not be done with an auxiliary table of reciprocals; instead the method of exercise 4.5.2–16, which takes $O\bigl((\log p)^2\bigr)$ steps, would probably be used. Then step B1 would take $O\bigl(n^2(\log p)^2\bigr)$ units of time; similarly, step B3 would take $O\bigl(n^3(\log p)^2\bigr)$. In step B2, we can form $x^p \bmod u(x)$ in a more efficient way than (16) when $p$ is large: Section 4.6.3 shows that this value can be obtained by essentially using $O(\log p)$ operations of squaring $\bmod u(x)$, going from $x^k \bmod u(x)$ to $x^{2k} \bmod u(x)$, together with the operation of multiplying by $x$. The squaring operation is relatively easy to perform if we first make an auxiliary table of $x^m \bmod u(x)$ for $m = n, n + 1, \dots, 2n - 2$; if $x^k \bmod u(x) = c_{n-1} x^{n-1} + \dots + c_1 x + c_0$, then

$$x^{2k} \bmod u(x) = \bigl(c_{n-1}^2 x^{2n-2} + \dots + (c_1 c_0 + c_1 c_0)x + c_0^2\bigr) \bmod u(x),$$

where $x^{2n-2}, \dots, x^n$ can be replaced by polynomials in the auxiliary table. The total time to compute $x^p \bmod u(x)$ comes to $O\bigl(n^2(\log p)^3\bigr)$ units, and we obtain the second row of $Q$. To get further rows of $Q$, we can compute $x^{2p} \bmod u(x)$, $x^{3p} \bmod u(x), \dots,$ simply by multiplying repeatedly by $x^p \bmod u(x)$, in a fashion analogous to squaring $\bmod u(x)$; step B2 is completed in $O\bigl(n^3(\log p)^2\bigr)$ additional units of time. Thus steps B1, B2, and B3 take a total of $O\bigl(n^2(\log p)^3 + n^3(\log p)^2\bigr)$ time units; these three steps tell us the number of factors of $u(x)$.

But when $p$ is large and we get to step B4, we are asked to calculate a greatest common divisor for $p$ different values of $s$, and that is out of the question if $p$ is even moderately large. This hurdle was first surmounted by Hans Zassenhaus [*J. Number Theory* **1** (1969), 291–311], who showed how to determine all of the "useful" values of $s$ (see exercise 14); but an even better way to proceed was found by Zassenhaus and Cantor in 1980. If $v(x)$ is any solution to (8), we know that $u(x)$ divides $v(x)^p - v(x) = v(x) \cdot \bigl(v(x)^{(p-1)/2} + 1\bigr) \cdot \bigl(v(x)^{(p-1)/2} - 1\bigr)$. This suggests that we calculate

$$\gcd\bigl(u(x),\, v(x)^{(p-1)/2} - 1\bigr); \tag{20}$$

<!-- [Vol. 2 | Book Page 447 | PDF Page 459] -->

with a little bit of luck, (20) will be a nontrivial factor of $u(x)$. In fact, we can determine exactly how much luck is involved, by considering (7). Let $v(x) \equiv s_j \pmod{p_j(x)}$ for $1 \le j \le r$; then $p_j(x)$ divides $v(x)^{(p-1)/2} - 1$ if and only if $s_j^{(p-1)/2} \equiv 1 \pmod{p}$. We know that exactly $(p - 1)/2$ of the integers $s$ in the range $0 \le s < p$ satisfy $s^{(p-1)/2} \equiv 1 \pmod{p}$, hence about half of the $p_j(x)$ will appear in the gcd (20). More precisely, if $v(x)$ is a random solution of (8), where all $p^r$ solutions are equally likely, the probability that the gcd (20) equals $u(x)$ is exactly

$$\bigl((p - 1)/2p\bigr)^r,$$

and the probability that it equals $1$ is $\bigl((p + 1)/2p\bigr)^r$. The probability that a nontrivial factor will be obtained is therefore

$$1 - \left(\frac{p - 1}{2p}\right)^r - \left(\frac{p + 1}{2p}\right)^r = 1 - \frac{1}{2^{r-1}}\left(1 + \binom{r}{2}p^{-2} + \binom{r}{4}p^{-4} + \dots\right) \ge \frac{4}{9},$$

for all $r \ge 2$ and $p \ge 3$.

It is therefore a good idea to replace step B4 by the following procedure, unless $p$ is quite small: Set $v(x) \leftarrow a_1 v^{[1]}(x) + a_2 v^{[2]}(x) + \dots + a_r v^{[r]}(x)$, where the coefficients $a_j$ are randomly chosen in the range $0 \le a_j < p$. Let the current partial factorization of $u(x)$ be $u_1(x) \dots u_t(x)$ where $t$ is initially $1$. Compute

$$g_i(x) = \gcd\bigl(u_i(x),\, v(x)^{(p-1)/2} - 1\bigr)$$

for all $i$ such that $\deg(u_i) > 1$; replace $u_i(x)$ by $g_i(x) \cdot \bigl(u_i(x)/g_i(x)\bigr)$ and increase the value of $t$, whenever a nontrivial gcd is found. Repeat this process for different choices of $v(x)$ until $t = r$.

If we assume (as we may) that only $O(\log r)$ random solutions $v(x)$ to (8) will be needed, we can give an upper bound on the time required to perform this alternative to step B4. It takes $O\bigl(rn(\log p)^2\bigr)$ steps to compute $v(x)$; and if $\deg(u_i) = d$, it takes $O\bigl(d^2(\log p)^3\bigr)$ steps to compute $v(x)^{(p-1)/2} \bmod u_i(x)$ and $O\bigl(d^2(\log p)^2\bigr)$ further steps to compute $\gcd\bigl(u_i(x), v(x)^{(p-1)/2} - 1\bigr)$. Thus the total time is $O\bigl(n^2(\log p)^3 \log r\bigr)$.

### Distinct-degree factorization.

We shall now turn to a somewhat simpler way to find factors modulo $p$. The ideas we have studied so far in this section involve many instructive insights into computational algebra, so the author does not apologize to the reader for presenting them; but it turns out that the problem of factorization modulo $p$ can actually be solved without relying on so many concepts.

In the first place we can make use of the fact that an irreducible polynomial $q(x)$ of degree $d$ is a divisor of $x^{p^d} - x$, and it is not a divisor of $x^{p^c} - x$ for $1 \le c < d$; see exercise 16. We can therefore cast out the irreducible factors of each degree separately, by adopting the following strategy.
- **D1.** Rule out squared factors, as in Berlekamp's method. Also set $v(x) \leftarrow u(x)$, $w(x) \leftarrow \text{"}x\text{"}$, and $d \leftarrow 0$. (Here $v(x)$ and $w(x)$ are variables that have polynomials as values.)

<!-- [Vol. 2 | Book Page 448 | PDF Page 460] -->

- **D2.** (At this point $w(x) = x^{p^d} \bmod v(x)$; all of the irreducible factors of $v(x)$ are distinct and have degree $> d$.) If $d + 1 > \frac{1}{2}\deg(v)$, the procedure terminates since we either have $v(x) = 1$ or $v(x)$ is irreducible. Otherwise increase $d$ by 1 and replace $w(x)$ by $w(x)^p \bmod v(x)$.
- **D3.** Find $g_d(x) = \gcd\bigl(w(x) - x, v(x)\bigr)$. (This is the product of all the irreducible factors of $u(x)$ whose degree is $d$.) If $g_d(x) \ne 1$, replace $v(x)$ by $v(x)/g_d(x)$ and $w(x)$ by $w(x) \bmod v(x)$; and if the degree of $g_d(x)$ is greater than $d$, use the algorithm below to find its factors. Return to step D2. $\blacksquare$

This procedure determines the product of all irreducible factors of each degree $d$, and therefore it tells us how many factors there are of each degree. Since the three factors of our example polynomial (19) have different degrees, they would all be discovered without any need to factorize the polynomials $g_d(x)$.

To complete the method, we need a way to split the polynomial $g_d(x)$ into its irreducible factors when $\deg(g_d) > d$. Michael Rabin pointed out in 1976 that this can be done by doing arithmetic in the field of $p^d$ elements. David G. Cantor and Hans Zassenhaus discovered in 1979 that there is an even simpler way to proceed, based on the following identity: If $p$ is any odd prime, we have

$$g_d(x) = \gcd\bigl(g_d(x), t(x)\bigr)\, \gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} + 1\bigr)\, \gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} - 1\bigr) \tag{21}$$

for all polynomials $t(x)$, since $t(x)^{p^d} - t(x)$ is a multiple of all irreducible polynomials of degree $d$. (We may regard $t(x)$ as an element of the field of size $p^d$, when that field consists of all polynomials modulo an irreducible $f(x)$ as in exercise 16.) Now exercise 29 shows that $\gcd\bigl(g_d(x), t(x)^{(p^d-1)/2} - 1\bigr)$ will be a nontrivial factor of $g_d(x)$ about 50 per cent of the time, when $t(x)$ is a random polynomial of degree $\le 2d - 1$; hence we will not need many random trials to discover all of the factors. We may assume without loss of generality that $t(x)$ is monic, since integer multiples of $t(x)$ make no difference except possibly to change $t(x)^{(p^d-1)/2}$ into its negative. Thus in the case $d = 1$, we can take $t(x) = x + s$, where $s$ is chosen at random.

Sometimes this procedure will in fact succeed for $d > 1$ when only linear polynomials $t(x)$ are used. For example, there are eight irreducible polynomials $f(x)$ of degree 3, modulo 3, and they will all be distinguished by calculating $\gcd\bigl(f(x), (x + s)^{13} - 1\bigr)$ for $0 \le s < 3$:

$$\begin{array}{r@{\ }c@{\ }r@{\ }c@{\ }r@{\qquad}c@{\qquad}c@{\qquad}c}
\multicolumn{5}{c@{\qquad}}{f(x)} & s = 0 & s = 1 & s = 2 \\[4pt]
x^3 + & & & 2x + & 1 & 1 & 1 & 1 \\
x^3 + & & & 2x + & 2 & f(x) & f(x) & f(x) \\
x^3 + & x^2 + & & & 2 & f(x) & f(x) & 1 \\
x^3 + & x^2 + & & x + & 2 & f(x) & 1 & f(x) \\
x^3 + & x^2 + & & 2x + & 1 & 1 & f(x) & f(x) \\
x^3 + & 2x^2 + & & & 1 & 1 & f(x) & 1 \\
x^3 + & 2x^2 + & & x + & 1 & 1 & 1 & f(x) \\
x^3 + & 2x^2 + & & 2x + & 2 & f(x) & 1 & 1
\end{array}$$

<!-- [Vol. 2 | Book Page 449 | PDF Page 461] -->

Exercise 31 contains a partial explanation of why linear polynomials can be effective; however, when the number of irreducible polynomials of degree $d$ exceeds $2^p$, it is clear that there will exist irreducibles that cannot be distinguished by linear choices of $t(x)$.

An alternative to (21) that works when $p = 2$ is discussed in exercise 30. A faster algorithm for distinct-degree factorization when $p$ is very large has been found by E. Kaltofen and V. Shoup; the running time is $O(n^{2.5} + n^{1+\epsilon} \log p)$ arithmetic operations modulo $p$ for numbers of practical size, and $O\bigl(n^{(5+\omega+\epsilon)/4} \log p\bigr)$ such operations as $n \to \infty$, when $\omega$ is the exponent of "fast" matrix multiplication in exercise 4.6.4–66. [See *J. Symbolic Comp.* **20** (1995), 363–397; *Math. Comp.* **67** (1998), to appear.]

*Historical notes:* The idea of finding all the linear factors of a squarefree polynomial $f(x)$ modulo $p$ by first calculating $g(x) = \gcd\bigl(x^{p-1} - 1, f(x)\bigr)$ and then calculating $\gcd\bigl(g(x), (x + s)^{(p-1)/2} \pm 1\bigr)$ for arbitrary $s$ is due to A. M. Legendre, *Mémoires Acad. Sci.* Paris (1785), 484–490; his motive was to find all of the integer solutions to Diophantine equations of the form $f(x) = py$, that is, $f(x) \equiv 0 \pmod{p}$. The more general degree-separation technique embodied in Algorithm D was discovered by C. F. Gauss before 1800, but not published [see his *Werke* **2** (1876), 237], and then by Évariste Galois in the now-classic paper that launched the theory of finite fields [*Bulletin des Sciences Mathématiques, Physiques et Chimiques* **13** (1830), 428–435; reprinted in *J. de Math. Pures et Appliquées* **11** (1846), 398–407]. However, this work of Gauss and Galois was ahead of its time, and not well understood until J. A. Serret gave a detailed exposition somewhat later [*Mémoires Acad. Sci.* Paris, series 2, **35** (1866), 617–688; Algorithm D is in §7]. Special procedures for splitting $g_d(x)$ into irreducible factors were devised subsequently by various authors, but methods of full generality that would work efficiently for large $p$ were apparently not discovered until the advent of computers made them desirable. The first such randomized algorithm with a rigorously analyzed running time was published by E. Berlekamp [*Math. Comp.* **24** (1970), 713–735]; it was refined and simplified by Robert T. Moenck [*Math. Comp.* **31** (1977), 235–250], M. O. Rabin [*SICOMP* **9** (1980), 273–280], D. G. Cantor and H. J. Zassenhaus [*Math. Comp.* **36** (1981), 587–592]. Paul Camion independently found a generalization to special classes of multivariate polynomials [*Comptes Rendus Acad. Sci.* Paris **A291** (1980), 479–482; *IEEE Trans.* **IT-29** (1983), 378–385].

The average number of operations needed to factor a random polynomial $\bmod p$ has been analyzed by P. Flajolet, X. Gourdon, and D. Panario, *Lecture Notes in Comp. Sci.* **1099** (1996), 232–243.

### Factoring over the integers.

It is somewhat more difficult to find the complete factorization of polynomials with integer coefficients when we are *not* working modulo $p$, but some reasonably efficient methods are available for this purpose.

Isaac Newton gave a method for finding linear and quadratic factors of polynomials with integer coefficients in his *Arithmetica Universalis* (1707). His method was extended by an astronomer named Friedrich von Schubert in 1793,
<!-- [Vol. 2 | Book Page 450 | PDF Page 462] -->

who showed how to find all factors of degree $n$ in a finite number of steps; see M. Cantor, *Geschichte der Mathematik* **4** (Leipzig: Teubner, 1908), 136–137. L. Kronecker rediscovered von Schubert's method independently about 90 years later; but unfortunately the method is very inefficient when $n$ is five or more. Much better results can be obtained with the help of the "$\bmod p$" factorization methods presented above.

Suppose that we want to find the irreducible factors of a given polynomial

$$u(x) = u_n x^n + u_{n-1} x^{n-1} + \dots + u_0, \qquad u_n \ne 0,$$

over the integers. As a first step, we can divide by the greatest common divisor of the coefficients; this leaves us with a *primitive* polynomial. We may also assume that $u(x)$ is squarefree, by dividing out $\gcd\bigl(u(x), u'(x)\bigr)$ as in exercise 34.

Now if $u(x) = v(x)w(x)$, where each of these polynomials has integer coefficients, we obviously have $u(x) \equiv v(x)w(x) \pmod{p}$ for all primes $p$, so there is a nontrivial factorization modulo $p$ unless $p$ divides $\ell(u)$. An efficient algorithm for factoring $u(x)$ modulo $p$ can therefore be used in an attempt to reconstruct possible factorizations of $u(x)$ over the integers.

For example, let

$$u(x) = x^8 + x^6 - 3x^4 - 3x^3 + 8x^2 + 2x - 5. \tag{22}$$

We have seen above in (19) that

$$u(x) \equiv (x^4 + 2x^3 + 3x^2 + 4x + 6)(x^3 + 8x^2 + 4x + 12)(x + 3) \pmod{13}; \tag{23}$$

and the complete factorization of $u(x)$ modulo 2 shows one factor of degree 6 and another of degree 2 (see exercise 10). From (23) we can see that $u(x)$ has no factor of degree 2, so it must be irreducible over the integers.

This particular example was perhaps too simple; experience shows that most irreducible polynomials can be recognized as such by examining their factors modulo a few primes, but it is *not* always so easy to establish irreducibility. For example, there are polynomials that can be properly factored modulo $p$ for all primes $p$, with consistent degrees of the factors, yet they are irreducible over the integers (see exercise 12).

A large family of irreducible polynomials is exhibited in exercise 38, and exercise 27 proves that almost all polynomials are irreducible over the integers. But we usually aren't trying to factor a random polynomial; there is probably some reason to expect a nontrivial factor or else the calculation would not have been attempted in the first place. We need a method that identifies factors when they are there.

In general if we try to find the factors of $u(x)$ by considering its behavior modulo different primes, the results will not be easy to combine. For example, if $u(x)$ is actually the product of four quadratic polynomials, we will have trouble matching up their images with respect to different prime moduli. Therefore it is desirable to stick to a single prime and to see how much mileage we can get out of it, once we feel that the factors modulo this prime have the right degrees.

One idea is to work modulo a very *large* prime $p$, big enough so that the coefficients in any true factorization $u(x) = v(x)w(x)$ over the integers must

<!-- [Vol. 2 | Book Page 451 | PDF Page 463] -->

actually lie between $-p/2$ and $p/2$. Then all possible integer factors can be read off from the factors that we know how to compute $\bmod p$.

Exercise 20 shows how to obtain fairly good bounds on the coefficients of polynomial factors. For example, if (22) were reducible it would have a factor $v(x)$ of degree $\le 4$, and the coefficients of $v$ would be at most $34$ in magnitude by the results of that exercise. So all potential factors of $u(x)$ will be fairly evident if we work modulo any prime $p > 68$. Indeed, the complete factorization modulo 71 is

$$(x + 12)(x + 25)(x^2 - 13x - 7)(x^4 - 24x^3 - 16x^2 + 31x - 12),$$

and we see immediately that none of these polynomials could be a factor of (22) over the integers since the constant terms do not divide $5$; furthermore there is no way to obtain a divisor of (22) by grouping two of these factors, since none of the conceivable constant terms $12 \times 25$, $12 \times (-7)$, $12 \times (-12)$ is congruent to $\pm 1$ or $\pm 5 \pmod{71}$.

Incidentally, it is not trivial to obtain good bounds on the coefficients of polynomial factors, since a lot of cancellation can occur when polynomials are multiplied. For example, the innocuous-looking polynomial $x^n - 1$ has irreducible factors whose coefficients exceed $\exp\bigl(n^{1/\lg\lg n}\bigr)$ for infinitely many $n$. [See R. C. Vaughan, *Michigan Math. J.* **21** (1974), 289–295.] The factorization of $x^n - 1$ is discussed in exercise 32.

Instead of using a large prime $p$, which might need to be truly enormous if $u(x)$ has large degree or large coefficients, we can also make use of small $p$, provided that $u(x)$ is squarefree $\bmod p$. For in this case, an important construction known as Hensel's Lemma can be used to extend a factorization modulo $p$ in a unique way to a factorization modulo $p^e$ for arbitrarily high exponents $e$ (see exercise 22). If we apply Hensel's Lemma to (23) with $p = 13$ and $e = 2$, we obtain the unique factorization

$$u(x) \equiv (x - 36)(x^3 - 18x^2 + 82x - 66)(x^4 + 54x^3 - 10x^2 + 69x + 84)$$

(modulo 169). Calling these factors $v_1(x)v_3(x)v_4(x)$, we see that $v_1(x)$ and $v_3(x)$ are not factors of $u(x)$ over the integers, nor is their product $v_1(x)v_3(x)$ when the coefficients have been reduced modulo 169 to the range $(-\frac{169}{2}, \frac{169}{2})$. Thus we have exhausted all possibilities, proving once again that $u(x)$ is irreducible over the integers — this time using only its factorization modulo 13.

The example we have been considering is atypical in one important respect: We have been factoring the *monic* polynomial $u(x)$ in (22), so we could assume that all its factors were monic. What should we do if $u_n > 1$? In such a case, the leading coefficients of all but one of the polynomial factors can be varied almost arbitrarily modulo $p^e$; we certainly don't want to try all possibilities. Perhaps the reader has already noticed this problem. Fortunately there is a simple way out: The factorization $u(x) = v(x)w(x)$ implies a factorization $u_n u(x) = v_1(x)w_1(x)$ where $\ell(v_1) = \ell(w_1) = u_n = \ell(u)$. ("Excuse me, do you mind if I multiply your polynomial by its leading coefficient before I factor it?") We can proceed essentially as above, but using $p^e > 2B$ where $B$ now bounds the maximum

<!-- [Vol. 2 | Book Page 452 | PDF Page 464] -->

coefficient for factors of $u_n u(x)$ instead of $u(x)$. Another way to solve the leading coefficient problem is discussed in exercise 40.

Putting these observations all together results in the following procedure:
- **F1.** Find the unique squarefree factorization

$$u(x) \equiv \ell(u)v_1(x) \dots v_r(x) \pmod{p^e},$$

where $p^e$ is sufficiently large as explained above, and where the $v_j(x)$ are monic. (This will be possible for all but a few primes $p$; see exercise 23.) Also set $d \leftarrow 1$.
- **F2.** For every combination of factors $v(x) = v_{i_1}(x) \dots v_{i_d}(x)$, with $i_1 = 1$ if $d = \frac{1}{2}r$, form the unique polynomial $\bar{v}(x) \equiv \ell(u)v(x) \pmod{p^e}$ whose coefficients all lie in the interval $[-\frac{1}{2}p^e\mathinner{.\,.}\frac{1}{2}p^e)$. If $\bar{v}(x)$ divides $\ell(u)u(x)$, output the factor $\operatorname{pp}(\bar{v}(x))$, divide $u(x)$ by this factor, and remove the corresponding $v_i(x)$ from the list of factors modulo $p^e$; decrease $r$ by the number of factors removed, and terminate the algorithm if $d > \frac{1}{2}r$.
- **F3.** Increase $d$ by 1, and return to F2 if $d \le \frac{1}{2}r$. $\blacksquare$

At the conclusion of this process, the current value of $u(x)$ will be the final irreducible factor of the originally given polynomial. Notice that if $|u_0| < |u_n|$, it is preferable to do all of the work with the reverse polynomial $u_0 x^n + \dots + u_n$, whose factors are the reverses of the factors of $u(x)$.

The procedure as stated requires $p^e > 2B$, where $B$ is a bound on the coefficients of *any* divisor of $u_n u(x)$, but we can use a much smaller value of $B$ if we only guarantee it to be valid for divisors of degree $\le \frac{1}{2}\deg(u)$. In this case the divisibility test in step F2 should be applied to $w(x) = v_1(x) \dots v_r(x)/v(x)$ instead of $v(x)$, whenever $\deg(v) > \frac{1}{2}\deg(u)$.

We can decrease $B$ still more if we decide to guarantee only that $B$ should bound the coefficients of *at least one* proper divisor of $u(x)$. (For example, when we're factoring a nonprime integer $N$ instead of a polynomial, some of the divisors might be very large, but at least one will be $\le \sqrt{N}$.) This idea, due to B. Beauzamy, V. Trevisan, and P. S. Wang [*J. Symbolic Comp.* **15** (1993), 393–413], is discussed in exercise 21. The divisibility test in step F2 must then be applied to both $v(x)$ and $w(x)$, but the computations are faster because $p^e$ is often much smaller.

The algorithm above contains an obvious bottleneck: We may have to test as many as $2^{r-1} - 1$ potential factors $v(x)$. The average value of $2^r$ in a random situation is about $n$, or perhaps $n^{1.5}$ (see exercise 5), but in nonrandom situations we will want to speed up this part of the routine as much as we can. One way to rule out spurious factors quickly is to compute the trailing coefficient $\bar{v}(0)$ first, continuing only if this divides $\ell(u)u(0)$; the complications explained in the preceding paragraphs do not have to be considered unless this divisibility condition is satisfied, since such a test is valid even when $\deg(v) > \frac{1}{2}\deg(u)$.

Another important way to speed up the procedure is to reduce $r$ so that it tends to reflect the true number of factors. The distinct degree factorization algorithm above can be applied for various small primes $p_j$, thus obtaining for

<!-- [Vol. 2 | Book Page 453 | PDF Page 465] -->

each prime a set $D_j$ of possible degrees of factors modulo $p_j$; see exercise 26. We can represent $D_j$ as a string of $n$ binary bits. Now we compute the intersection $\bigcap D_j$, namely the bitwise "and" of these strings, and we perform step F2 only for

$$\deg(i_1) + \dots + \deg(i_d) \in \bigcap D_j.$$

Furthermore $p$ is chosen to be that $p_j$ having the smallest value of $r$. This technique is due to David R. Musser, whose experience suggests trying about five primes $p_j$ [see *JACM* **25** (1978), 271–282]. Of course we would stop immediately if the current $\bigcap D_j$ shows that $u(x)$ is irreducible.

Musser has given a complete discussion of a factorization method similar to the steps above, in *JACM* **22** (1975), 291–308. Steps F1–F3 incorporate an improvement suggested in 1978 by G. E. Collins, namely to look for trial divisors by taking combinations of $d$ factors at a time rather than combinations of total degree $d$. This improvement is important because of the statistical behavior of the modulo-$p$ factors of polynomials that are irreducible over the rationals (see exercise 37).

A. K. Lenstra, H. W. Lenstra, Jr., and L. Lovász introduced their famous "LLL algorithm" in order to obtain rigorous worst-case bounds on the amount of computation needed to factor a polynomial over the integers [*Math. Annalen* **261** (1982), 515–534]. Their method requires no random numbers, and its running time for $u(x)$ of degree $n$ is $O\bigl(n^{12} + n^9(\log\|u\|)^3\bigr)$ bit operations, where $\|u\|$ is defined in exercise 20. This estimate includes the time to search for a suitable prime number $p$ and to find all factors modulo $p$ with Algorithm B. Of course, heuristic methods that use randomization run noticeably faster in practice.

### Greatest common divisors.

Similar techniques can be used to calculate greatest common divisors of polynomials: If $\gcd\bigl(u(x), v(x)\bigr) = d(x)$ over the integers, and if $\gcd\bigl(u(x), v(x)\bigr) = q(x) \pmod{p}$ where $q(x)$ is monic, then $d(x)$ is a common divisor of $u(x)$ and $v(x)$ modulo $p$; hence

$$d(x) \text{ divides } q(x) \pmod{p}. \tag{24}$$

If $p$ does not divide the leading coefficients of both $u$ and $v$, it does not divide the leading coefficient of $d$; in such a case $\deg(d) \le \deg(q)$. When $q(x) = 1$ for such a prime $p$, we must therefore have $\deg(d) = 0$, and $d(x) = \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$. This justifies the remark made in Section 4.6.1 that the simple computation of $\gcd\bigl(u(x), v(x)\bigr)$ modulo 13 in 4.6.1–(6) is enough to prove that $u(x)$ and $v(x)$ are relatively prime over the integers; the comparatively laborious calculations of Algorithm 4.6.1E or Algorithm 4.6.1C are unnecessary. Since two random primitive polynomials are almost always relatively prime over the integers, and since they are relatively prime modulo $p$ with probability $1 - 1/p$ by exercise 4.6.1–5, it is usually a good idea to do the computations modulo $p$.

As remarked before, we need good methods also for the nonrandom polynomials that arise in practice. Therefore we wish to sharpen our techniques and discover how to find $\gcd\bigl(u(x), v(x)\bigr)$ in general, over the integers, based entirely on information that we obtain working modulo primes $p$. We may assume that $u(x)$ and $v(x)$ are primitive.

<!-- [Vol. 2 | Book Page 454 | PDF Page 466] -->

Instead of calculating $\gcd\bigl(u(x), v(x)\bigr)$ directly, it will be convenient to search instead for the polynomial

$$\bar{d}(x) = c \cdot \gcd\bigl(u(x), v(x)\bigr), \tag{25}$$

where the constant $c$ is chosen so that

$$\ell(\bar{d}) = \gcd\bigl(\ell(u), \ell(v)\bigr). \tag{26}$$

This condition will always hold for suitable $c$, since the leading coefficient of any common divisor of $u(x)$ and $v(x)$ must be a divisor of $\gcd\bigl(\ell(u), \ell(v)\bigr)$. Once $\bar{d}(x)$ has been found satisfying these conditions, we can readily compute $\operatorname{pp}(\bar{d}(x))$, which is the true greatest common divisor of $u(x)$ and $v(x)$. Condition (26) is convenient since it avoids the uncertainty of unit multiples of the gcd; we have used essentially the same idea to control the leading coefficients in our factorization routine.

If $p$ is a sufficiently large prime, based on the bounds for coefficients in exercise 20 applied either to $\ell(\bar{d})u(x)$ or $\ell(\bar{d})v(x)$, let us compute the unique polynomial $\bar{q}(x) \equiv \ell(\bar{d})q(x) \pmod{p}$ having all coefficients in $[-\frac{1}{2}p\mathinner{.\,.}\frac{1}{2}p)$. When $\operatorname{pp}(\bar{q}(x))$ divides both $u(x)$ and $v(x)$, it must equal $\gcd\bigl(u(x), v(x)\bigr)$ because of (24). On the other hand if it does not divide both $u(x)$ and $v(x)$ we must have $\deg(q) > \deg(d)$. A study of Algorithm 4.6.1E reveals that this will be the case only if $p$ divides the leading coefficient of one of the nonzero remainders computed by that algorithm with exact integer arithmetic; otherwise Euclid's algorithm modulo $p$ deals with precisely the same sequence of polynomials as Algorithm 4.6.1E except for nonzero constant multiples (modulo $p$). So only a small number of "unlucky" primes can cause us to miss the gcd, and we will soon find a lucky prime if we keep trying.

If the bound on coefficients is so large that single-precision primes $p$ are insufficient, we can compute $\bar{d}(x)$ modulo several primes $p$ until it has been determined via the Chinese remainder algorithm of Section 4.3.2. This approach, which is due to W. S. Brown and G. E. Collins, has been described in detail by Brown in *JACM* **18** (1971), 478–504. Alternatively, as suggested by J. Moses and D. Y. Y. Yun [*Proc. ACM Conf.* **28** (1973), 159–166], we can use Hensel's method to determine $\bar{d}(x)$ modulo $p^e$ for sufficiently large $e$. Hensel's construction appears to be computationally superior to the Chinese remainder approach; but it is valid directly only when

$$d(x) \perp u(x)/d(x) \qquad \text{or} \qquad d(x) \perp v(x)/d(x), \tag{27}$$

since the idea is to apply the techniques of exercise 22 to one of the factorizations $\ell(\bar{d})u(x) \equiv \bar{q}(x)u_1(x)$ or $\ell(\bar{d})v(x) \equiv \bar{q}(x)v_1(x) \pmod{p}$. Exercises 34 and 35 show that it is possible to arrange things so that (27) holds whenever necessary. (The notation

$$u(x) \perp v(x) \tag{28}$$

used in (27) means that $u(x)$ and $v(x)$ are relatively prime, by analogy with the notation used for relatively prime integers.)
<!-- [Vol. 2 | Book Page 455 | PDF Page 467] -->

The gcd algorithms sketched here are significantly faster than those of Section 4.6.1 except when the polynomial remainder sequence is very short. Perhaps the best general procedure would be to start with the computation of $\gcd\bigl(u(x), v(x)\bigr)$ modulo a fairly small prime $p$, not a divisor of both $\ell(u)$ and $\ell(v)$. If the result $q(x)$ is $1$, we're done; if it has high degree, we use Algorithm 4.6.1C; otherwise we use one of the methods above, first computing a bound for the coefficients of $\bar{d}(x)$ based on the coefficients of $u(x)$ and $v(x)$, and on the (small) degree of $q(x)$. As in the factorization problem, we should apply this procedure to the reverses of $u(x), v(x)$ and reverse the result, if the trailing coefficients are simpler than the leading ones.

### Multivariate polynomials.

Similar techniques lead to useful algorithms for factorization or gcd calculations on multivariate polynomials with integer coefficients. It is convenient to deal with the polynomial $u(x_1, \dots, x_t)$ by working modulo the irreducible polynomials $x_2 - a_2, \dots, x_t - a_t$, which play the role of $p$ in the discussion above. Since $v(x) \bmod (x - a) = v(a)$, the value of

$$u(x_1, \dots, x_t) \bmod \{x_2 - a_2, \dots, x_t - a_t\}$$

is the univariate polynomial $u(x_1, a_2, \dots, a_t)$. When the integers $a_2, \dots, a_t$ are chosen so that $u(x_1, a_2, \dots, a_t)$ has the same degree in $x_1$ as the original polynomial $u(x_1, x_2, \dots, x_t)$, an appropriate generalization of Hensel's construction will "lift" squarefree factorizations of this univariate polynomial to factorizations modulo $\{(x_2 - a_2)^{n_2}, \dots, (x_t - a_t)^{n_t}\}$, where $n_j$ is the degree of $x_j$ in $u$; at the same time we can also work modulo an appropriate integer prime $p$. As many as possible of the $a_j$ should be zero, so that sparseness of the intermediate results is retained. For details, see P. S. Wang, *Math. Comp.* **32** (1978), 1215–1231, in addition to the papers by Musser and by Moses and Yun cited earlier.

Significant computational experience has been accumulating since the days when the pioneering papers cited above were written. See R. E. Zippel, *Efficient Polynomial Computations* (Boston: Kluwer, 1993) for a more recent survey. Moreover, it is now possible to factor polynomials that are given implicitly by a "black box" computational procedure, even when both input and output polynomials would fill the universe if they were written out explicitly [see E. Kaltofen and B. M. Trager, *J. Symbolic Comp.* **9** (1990), 301–320; Y. N. Lakshman and B. David Saunders, *SICOMP* **24** (1995), 387–397].

> *The asymptotically best algorithms frequently turn out*
> *to be worst on all problems for which they are used.*
> — D. G. CANTOR and H. ZASSENHAUS (1981)

### EXERCISES

- ► **1.** $[M24]$ Let $p$ be prime, and let $u(x)$ be a random polynomial of degree $n$, assuming that each of the $p^n$ monic polynomials is equally likely. Show that if $n \ge 2$, the probability that $u(x)$ has a linear factor $\bmod p$ lies between $(1 + p^{-1})/2$ and $(2 + p^{-2})/3$, inclusive. Give a closed form for this probability when $n \ge p$. What is the average number of linear factors?

<!-- [Vol. 2 | Book Page 456 | PDF Page 468] -->

- ► **2.** $[M25]$ (a) Show that any monic polynomial $u(x)$, over a unique factorization domain, may be expressed uniquely in the form

$$u(x) = v(x)^2 w(x),$$

where $w(x)$ is squarefree (has no factor of positive degree of the form $d(x)^2$) and both $v(x)$ and $w(x)$ are monic. (b) (E. R. Berlekamp.) How many monic polynomials of degree $n$ are squarefree modulo $p$, when $p$ is prime?
- **3.** $[M25]$ (*The Chinese remainder theorem for polynomials.*) Let $u_1(x), \dots, u_r(x)$ be polynomials over a field $S$, with $u_j(x) \perp u_k(x)$ for all $j \ne k$. For any given polynomials $w_1(x), \dots, w_r(x)$ over $S$, prove that there is a unique polynomial $v(x)$ over $S$ such that $\deg(v) < \deg(u_1) + \dots + \deg(u_r)$ and $v(x) \equiv w_j(x) \pmod{u_j(x)}$ for $1 \le j \le r$. Does this result hold also when $S$ is the set of all integers?
- **4.** $[HM28]$ Let $a_{np}$ be the number of monic irreducible polynomials of degree $n$, modulo a prime $p$. Find a formula for the generating function $G_p(z) = \sum_n a_{np} z^n$. [*Hint:* Prove the following identity connecting power series: $f(z) = \sum_{j \ge 1} g(z^j)/j^t$ if and only if $g(z) = \sum_{n \ge 1} \mu(n) f(z^n)/n^t$.] What is $\lim_{p \to \infty} a_{np}/p^n$?
- **5.** $[HM30]$ Let $A_{np}$ be the average number of irreducible factors of a randomly selected polynomial of degree $n$, modulo a prime $p$. Show that $\lim_{p \to \infty} A_{np} = H_n$. What is the limiting average value of $2^r$, when $r$ is the number of irreducible factors?
- **6.** $[M21]$ (J. L. Lagrange, 1771.) Prove the congruence (9). [*Hint:* Factor $x^p - x$ in the field of $p$ elements.]
- **7.** $[M22]$ Prove Eq. (14).
- **8.** $[HM20]$ How can we be sure that the vectors output by Algorithm N are linearly independent?
- **9.** $[20]$ Explain how to construct a table of reciprocals $\bmod 101$ in a simple way, given that 2 is a primitive root of 101.
- ► **10.** $[21]$ Find the complete factorization of the polynomial $u(x)$ in (22), modulo 2, using Berlekamp's procedure.
- **11.** $[22]$ Find the complete factorization of the polynomial $u(x)$ in (22), modulo 5.
- ► **12.** $[M22]$ Use Berlekamp's algorithm to determine the number of factors of $u(x) = x^4 + 1$, modulo $p$, for all primes $p$. [*Hint:* Consider the cases $p = 2$, $p = 8k + 1$, $p = 8k + 3$, $p = 8k + 5$, $p = 8k + 7$ separately; what is the matrix $Q$? You need not discover the factors; just determine how many there are.]
- **13.** $[M25]$ Continuing the previous exercise, give an explicit formula for the factors of $x^4 + 1$, modulo $p$, for all odd primes $p$, in terms of the quantities $\sqrt{-1}$, $\sqrt{2}$, $\sqrt{-2}$ when such square roots exist modulo $p$.
- **14.** $[M25]$ (H. Zassenhaus.) Let $v(x)$ be a solution to (8), and let $w(x) = \prod(x - s)$ where the product is over all $0 \le s < p$ such that $\gcd\bigl(u(x), v(x) - s\bigr) \ne 1$. Explain how to compute $w(x)$, given $u(x)$ and $v(x)$. [*Hint:* Eq. (14) implies that $w(x)$ is the polynomial of least degree such that $u(x)$ divides $w(v(x))$.]
- ► **15.** $[M27]$ (*Square roots modulo a prime.*) Design an algorithm to calculate the square root of a given integer $u$ modulo a given prime $p$, that is, to find an integer $v$ such that $v^2 \equiv u \pmod{p}$ whenever such a $v$ exists. Your algorithm should be efficient even for very large primes $p$. (For $p \ne 2$, a solution to this problem leads to a procedure for solving any given quadratic equation modulo $p$, using the quadratic formula in the usual

<!-- [Vol. 2 | Book Page 457 | PDF Page 469] -->

way.) *Hint:* Consider what happens when the factorization methods of this section are applied to the polynomial $x^2 - u$.
- **16.** $[M30]$ (*Finite fields.*) The purpose of this exercise is to prove basic properties of the fields introduced by É. Galois in 1830.
  - **a)** Given that $f(x)$ is an irreducible polynomial modulo a prime $p$, of degree $n$, prove that the $p^n$ polynomials of degree less than $n$ form a field under arithmetic modulo $f(x)$ and $p$. (*Note:* The existence of irreducible polynomials of each degree is proved in exercise 4; therefore fields with $p^n$ elements exist for all primes $p$ and all $n \ge 1$.)
  - **b)** Show that any field with $p^n$ elements has a "primitive root" element $\xi$ such that the elements of the field are $\{0, 1, \xi, \xi^2, \dots, \xi^{p^n-2}\}$. [*Hint:* Exercise 3.2.1.2–16 provides a proof in the special case $n = 1$.]
  - **c)** If $f(x)$ is an irreducible polynomial modulo $p$, of degree $n$, prove that $x^{p^m} - x$ is divisible by $f(x)$ if and only if $m$ is a multiple of $n$. (It follows that we can test irreducibility rather quickly: A given $n$th degree polynomial $f(x)$ is irreducible modulo $p$ if and only if $x^{p^n} - x$ is divisible by $f(x)$ and $x^{p^{n/q}} - x \perp f(x)$ for all primes $q$ that divide $n$.)
- **17.** $[M23]$ Let $F$ be a field with $13^2$ elements. How many elements of $F$ have order $f$, for each integer $f$ with $1 \le f < 13^2$? (The *order* of an element $a$ is the least positive integer $m$ such that $a^m = 1$.)
- ► **18.** $[M25]$ Let $u(x) = u_n x^n + \dots + u_0$, $u_n \ne 0$, be a primitive polynomial with integer coefficients, and let $v(x)$ be the monic polynomial defined by

$$v(x) = u_n^{n-1} \cdot u(x/u_n) = x^n + u_{n-1} x^{n-1} + u_{n-2} u_n x^{n-2} + \dots + u_0 u_n^{n-1}.$$

(a) Given that $v(x)$ has the complete factorization $p_1(x) \dots p_r(x)$ over the integers, where each $p_j(x)$ is monic, what is the complete factorization of $u(x)$ over the integers? (b) If $w(x) = x^m + w_{m-1} x^{m-1} + \dots + w_0$ is a factor of $v(x)$, prove that $w_k$ is a multiple of $u_n^{m-1-k}$ for $0 \le k < m$.
- **19.** $[M20]$ (*Eisenstein's criterion.*) Perhaps the best-known class of irreducible polynomials over the integers was introduced by T. Schönemann in *Crelle* **32** (1846), 100, then popularized by G. Eisenstein in *Crelle* **39** (1850), 166–169: Let $p$ be prime and let $u(x) = u_n x^n + \dots + u_0$ have the following properties: (i) $u_n$ is not divisible by $p$; (ii) $u_{n-1}, \dots, u_0$ are divisible by $p$; (iii) $u_0$ is not divisible by $p^2$. Show that $u(x)$ is irreducible over the integers.
- **20.** $[HM33]$ If $u(x) = u_n x^n + \dots + u_0$ is any polynomial over the complex numbers, let $\|u\| = \bigl(|u_n|^2 + \dots + |u_0|^2\bigr)^{1/2}$.
  - **a)** Let $u(x) = (x - \alpha)u(x)$ and $v(x) = (\bar{\alpha}x - 1)u(x)$, where $\alpha$ is any complex number and $\bar{\alpha}$ is its complex conjugate. Prove that $\|u\| = \|v\|$.
  - **b)** Let $u_n(x - \alpha_1) \dots (x - \alpha_n)$ be the complete factorization of $u(x)$ over the complex numbers, and write $M(u) = |u_n| \prod_{j=1}^n \max(1, |\alpha_j|)$. Prove that $M(u) \le \|u\|$.
  - **c)** Show that $|u_j| \le \binom{n-1}{j} M(u) + \binom{n-1}{j-1} |u_n|$, for $0 \le j \le n$.
  - **d)** Combine these results to prove that if $u(x) = v(x)w(x)$ and $v(x) = v_m x^m + \dots + v_0$, where $u$, $v$, $w$ all have integer coefficients, then the coefficients of $v$ are bounded by

$$|v_j| \le \binom{m-1}{j} \|u\| + \binom{m-1}{j-1} |u_n|.$$

<!-- [Vol. 2 | Book Page 458 | PDF Page 470] -->

- **21.** $[HM32]$ Continuing exercise 20, we will derive useful bounds on the coefficients of *multivariate* polynomial factors over the integers. For convenience we will let boldface letters stand for sequences of $t$ integers; thus, instead of writing

$$u(x_1, \dots, x_t) = \sum_{j_1, \dots, j_t} u_{j_1 \dots j_t} x_1^{j_1} \dots x_t^{j_t}$$

we will write simply $u(\mathbf{x}) = \sum_{\mathbf{j}} u_{\mathbf{j}} \mathbf{x}^{\mathbf{j}}$. Notice the convention for $\mathbf{x}^{\mathbf{j}}$; we also write $\mathbf{j}! = j_1! \dots j_t!$ and $\Sigma\mathbf{j} = j_1 + \dots + j_t$.
  - **a)** Prove the identity

$$\begin{aligned}
\sum_{\mathbf{j}, \mathbf{k}} \frac{1}{\mathbf{j}!\,\mathbf{k}!} \sum_{\mathbf{p}, \mathbf{q} \ge \mathbf{0}} [\mathbf{p} - \mathbf{j} = \mathbf{q} - \mathbf{k}]\, a_{\mathbf{p}} b_{\mathbf{q}} \frac{\mathbf{p}!\,\mathbf{q}!}{(\mathbf{p} - \mathbf{j})!} \sum_{\mathbf{r}, \mathbf{s} \ge \mathbf{0}} [\mathbf{r} - \mathbf{j} = \mathbf{s} - \mathbf{k}]\, c_{\mathbf{r}} d_{\mathbf{s}} \frac{\mathbf{r}!\,\mathbf{s}!}{(\mathbf{r} - \mathbf{j})!} \\
= \sum_{\mathbf{i} \ge \mathbf{0}} \mathbf{i}! \sum_{\mathbf{p}, \mathbf{s} \ge \mathbf{0}} [\mathbf{p} + \mathbf{s} = \mathbf{i}]\, a_{\mathbf{p}} d_{\mathbf{s}} \sum_{\mathbf{q}, \mathbf{r} \ge \mathbf{0}} [\mathbf{q} + \mathbf{r} = \mathbf{i}]\, b_{\mathbf{q}} c_{\mathbf{r}}\,.
\end{aligned}$$

  - **b)** The polynomial $u(\mathbf{x}) = \sum_{\mathbf{j}} u_{\mathbf{j}} \mathbf{x}^{\mathbf{j}}$ is called *homogeneous* of degree $n$ if each term has total degree $n$; thus, $\Sigma\mathbf{j} = n$ whenever $v_{\mathbf{j}} \ne 0$. Consider the weighted sum of coefficients $B(u) = \sum_{\mathbf{j}} \mathbf{j}!\,|u_{\mathbf{j}}|^2$. Use part (a) to show that $B(u) \ge B(v)B(w)$ whenever $u(\mathbf{x}) = v(\mathbf{x})w(\mathbf{x})$ is homogeneous.
  - **c)** The *Bombieri norm* $[u]$ of a polynomial $u(\mathbf{x})$ is defined to be $\sqrt{B(u)/n!}$ when $u$ is homogeneous of degree $n$. It is also defined for nonhomogeneous polynomials, by adding a new variable $x_{t+1}$ and multiplying each term by a power of $x_{t+1}$ so that $u$ becomes homogeneous without increasing its maximum degree. For example, let $u(x) = 4x^3 + x - 2$; the corresponding homogeneous polynomial is $4x^3 + xy^2 - 2y^3$, and we have $[u]^2 = (3!\,0!\,4^2 + 1!\,2!\,1^2 + 0!\,3!\,2^2)/3! = 16 + \frac{1}{3} + 4$. If $u(x, y, z) = 3xy^3 - z^2$ we have, similarly, $[u]^2 = (1!\,3!\,0!\,0!\,3^2 + 0!\,0!\,2!\,2!\,1^1)/4! = \frac{9}{4} + \frac{1}{6}$. What does part (b) tell us about the relation between $[u]$, $[v]$, and $[w]$, when $u(\mathbf{x}) = v(\mathbf{x})w(\mathbf{x})$?
  - **d)** Prove that if $u(x)$ is a reducible polynomial of degree $n$ in one variable, it has a factor whose coefficients are at most $n!^{1/4}[u]^{1/2}/(n/4)!$ in absolute value. What is the corresponding result for homogeneous polynomials in $t$ variables?
  - **e)** Calculate $[u]$ both explicitly and asymptotically when $u(x) = (x^2 - 1)^n$.
  - **f)** Prove that $[u][v] \ge [uv]$.
  - **g)** Show that $2^{-n/2} M(u) \le [u] \le 2^{n/2} M(u)$, when $u(x)$ is a polynomial of degree $n$ and $M(u)$ is the quantity defined in exercise 20. (Therefore the bound in part (d) is roughly the square root of the bound we obtained in that exercise.)
- ► **22.** $[M24]$ (*Hensel's Lemma.*) Let $u(x)$, $v_e(x)$, $w_e(x)$, $a(x)$, $b(x)$ be polynomials with integer coefficients, satisfying the relations

$$u(x) \equiv v_e(x) w_e(x) \pmod{p^e}, \qquad a(x) v_e(x) + b(x) w_e(x) \equiv 1 \pmod{p},$$

where $p$ is prime, $e \ge 1$, $v_e(x)$ is monic, $\deg(a) < \deg(w_e)$, $\deg(b) < \deg(v_e)$, and $\deg(u) = \deg(v_e) + \deg(w_e)$. Show how to compute polynomials $v_{e+1}(x) \equiv v_e(x)$ and $w_{e+1}(x) \equiv w_e(x) \pmod{p^e}$, satisfying the same conditions with $e$ increased by 1. Furthermore, prove that $v_{e+1}(x)$ and $w_{e+1}(x)$ are unique, modulo $p^{e+1}$.

Use your method for $p = 2$ to prove that (22) is irreducible over the integers, starting with its factorization modulo 2 found in exercise 10. (Note that Euclid's extended algorithm, exercise 4.6.1–3, will get the process started for $e = 1$.)

<!-- [Vol. 2 | Book Page 459 | PDF Page 471] -->

- **23.** $[HM23]$ Let $u(x)$ be a squarefree polynomial with integer coefficients. Prove that there are only finitely many primes $p$ such that $u(x)$ is not squarefree modulo $p$.
- **24.** $[M20]$ The text speaks only of factorization over the integers, not over the field of rational numbers. Explain how to find the complete factorization of a polynomial with rational coefficients, over the field of rational numbers.
- **25.** $[M25]$ What is the complete factorization of $x^5 + x^4 + x^2 + x + 2$ over the field of rational numbers?
- **26.** $[20]$ Let $d_1, \dots, d_r$ be the degrees of the irreducible factors of $u(x)$ modulo $p$, with proper multiplicity, so that $d_1 + \dots + d_r = n = \deg(u)$. Explain how to compute the set $\{\deg(v) \mid u(x) \equiv v(x)w(x) \pmod{p} \text{ for some } v(x), w(x)\}$ by performing $O(r)$ operations on binary bit strings of length $n$.
- **27.** $[HM30]$ Prove that a random primitive polynomial over the integers is "almost always" irreducible, in some appropriate sense.
- **28.** $[M25]$ The distinct-degree factorization procedure is "lucky" when there is at most one irreducible polynomial of each degree $d$; then $g_d(x)$ never needs to be broken into factors. What is the probability of such a lucky circumstance, when factoring a random polynomial of degree $n$, modulo $p$, for fixed $n$ as $p \to \infty$?
- **29.** $[M22]$ Let $g(x)$ be a product of two or more distinct irreducible polynomials of degree $d$, modulo an odd prime $p$. Prove that $\gcd\bigl(g(x), t(x)^{(p^d-1)/2} - 1\bigr)$ will be a proper factor of $g(x)$ with probability $\ge 1/2 - 1/(2p^d)$, for any fixed $g(x)$, when $t(x)$ is selected at random from among the $p^{2d}$ polynomials of degree $< 2d$ modulo $p$.
- **30.** $[M25]$ Prove that if $q(x)$ is an irreducible polynomial of degree $d$, modulo $p$, and if $t(x)$ is any polynomial, then the value of $\bigl(t(x) + t(x)^p + t(x)^{p^2} + \dots + t(x)^{p^{d-1}}\bigr) \bmod q(x)$ is an integer (that is, a polynomial of degree $\le 0$). Use this fact to design a randomized algorithm for factoring a product $g_d(x)$ of degree-$d$ irreducibles, analogous to (21), for the case $p = 2$.
- **31.** $[HM30]$ Let $p$ be an odd prime and let $d \ge 1$. Show that there exists a number $n(p, d)$ having the following two properties: (i) For all integers $t$, exactly $n(p, d)$ irreducible polynomials $q(x)$ of degree $d$, modulo $p$, satisfy $(x + t)^{(p^d-1)/2} \bmod q(x) = 1$. (ii) For all integers $0 \le t_1 < t_2 < p$, exactly $n(p, d)$ irreducible polynomials $q(x)$ of degree $d$, modulo $p$, satisfy $(x + t_1)^{(p^d-1)/2} \bmod q(x) = (x + t_2)^{(p^d-1)/2} \bmod q(x)$.
- ► **32.** $[M30]$ (*Cyclotomic polynomials.*) Let $\Psi_n(x) = \prod_{1 \le k \le n,\, k \perp n} (x - \omega^k)$, where $\omega = e^{2\pi i/n}$; thus, the roots of $\Psi_n(x)$ are the complex $n$th roots of unity that aren't $m$th roots for $m < n$.
  - **a)** Prove that $\Psi_n(x)$ is a polynomial with integer coefficients, and that

$$x^n - 1 = \prod_{d \backslash n} \Psi_d(x); \qquad \Psi_n(x) = \prod_{d \backslash n} (x^d - 1)^{\mu(n/d)}.$$

(See exercises 4.5.2–10(b) and 4.5.3–28(c).)
  - **b)** Prove that $\Psi_n(x)$ is irreducible over the integers, hence the formula above is the complete factorization of $x^n - 1$ over the integers. [*Hint:* If $f(x)$ is an irreducible factor of $\Psi_n(x)$ over the integers, and if $\zeta$ is a complex number with $f(\zeta) = 0$, prove that $f(\zeta^p) = 0$ for all primes $p$ not dividing $n$. It may help to use the fact that $x^n - 1$ is squarefree modulo $p$ for all such primes.]
  - **c)** Discuss the calculation of $\Psi_n(x)$, and tabulate the values for $n \le 15$.

<!-- [Vol. 2 | Book Page 460 | PDF Page 472] -->

- **33.** $[M18]$ True or false: If $u(x) \ne 0$ and the complete factorization of $u(x)$ modulo $p$ is $p_1(x)^{e_1} \dots p_r(x)^{e_r}$, then $u(x)/\gcd\bigl(u(x), u'(x)\bigr) = p_1(x) \dots p_r(x)$.
- ► **34.** $[M25]$ (*Squarefree factorization.*) It is clear that any primitive polynomial of a unique factorization domain can be expressed in the form $u(x) = u_1(x) u_2(x)^2 u_3(x)^3 \dots,$ where the polynomials $u_i(x)$ are squarefree and relatively prime to each other. This representation, in which $u_j(x)$ is the product of all the irreducible polynomials that divide $u(x)$ exactly $j$ times, is unique except for unit multiples; and it is a useful way to represent polynomials that participate in multiplication, division, and gcd operations.

Let $\operatorname{GCD}\bigl(u(x), v(x)\bigr)$ be a procedure that returns three answers:

$$\operatorname{GCD}\bigl(u(x), v(x)\bigr) = \bigl(d(x),\, u(x)/d(x),\, v(x)/d(x)\bigr), \qquad \text{where } d(x) = \gcd\bigl(u(x), v(x)\bigr).$$

The modular method described in the text following Eq. (25) always ends with a trial division of $u(x)/d(x)$ and $v(x)/d(x)$, to make sure that no "unlucky prime" has been used, so the quantities $u(x)/d(x)$ and $v(x)/d(x)$ are byproducts of the gcd computation; thus we can compute $\operatorname{GCD}\bigl(u(x), v(x)\bigr)$ essentially as fast as $\gcd\bigl(u(x), v(x)\bigr)$ when we are using a modular method.

Devise a procedure that obtains the squarefree representation $(u_1(x), u_2(x), \dots)$ of a given primitive polynomial $u(x)$ over the integers. Your algorithm should perform exactly $e$ computations of a $\operatorname{GCD}$, where $e$ is the largest subscript with $u_e(x) \ne 1$; furthermore, each $\operatorname{GCD}$ calculation should satisfy (27), so that Hensel's construction can be used.
- **35.** $[M22]$ (D. Y. Y. Yun.) Design an algorithm that computes the squarefree representation $(w_1(x), w_2(x), \dots)$ of $w(x) = \gcd\bigl(u(x), v(x)\bigr)$ over the integers, given the squarefree representations $(u_1(x), u_2(x), \dots)$ and $(v_1(x), v_2(x), \dots)$ of $u(x)$ and $v(x)$.
- **36.** $[M27]$ Extend the procedure of exercise 34 so that it will obtain the squarefree representation $(u_1(x), u_2(x), \dots)$ of a given polynomial $u(x)$ when the coefficient arithmetic is performed modulo $p$.
- **37.** $[HM24]$ (George E. Collins.) Let $d_1, \dots, d_r$ be positive integers whose sum is $n$, and let $p$ be prime. What is the probability that the irreducible factors of a random $n$th-degree integer polynomial $u(x)$ have degrees $d_1, \dots, d_r$, when it is completely factored modulo $p$? Show that this probability is asymptotically the same as the probability that a random permutation on $n$ elements has cycles of lengths $d_1, \dots, d_r$.
- **38.** $[HM27]$ (*Perron's criterion.*) Let $u(x) = x^n + u_{n-1} x^{n-1} + \dots + u_0$ be a polynomial with integer coefficients such that $u_0 \ne 0$ and either $|u_{n-1}| > 1 + |u_{n-2}| + \dots + |u_0|$ or $(u_{n-1} = 0 \text{ and } u_{n-2} > 1 + |u_{n-3}| + \dots + |u_0|)$. Show that $u(x)$ is irreducible over the integers. [*Hint:* Prove that almost all of $u$'s roots are less than $1$ in absolute value.]
- **39.** $[HM42]$ (David G. Cantor.) Show that if the polynomial $u(x)$ is irreducible over the integers, it has a "succinct" proof of irreducibility, in the sense that the number of bits in the proof is at most a polynomial in $\deg(u)$ and the length of the coefficients. (Only a bound on the *length* of proof is requested here, as in exercise 4.5.4–17, not a bound on the time needed to find such a proof.) *Hint:* If $v(x)$ is irreducible and $t$ is any polynomial over the integers, all factors of $v(t(x))$ have degree $\ge \deg(v)$. Perron's criterion gives a large supply of irreducible polynomials $v(x)$.
- ► **40.** $[M20]$ (P. S. Wang.) If $u_n$ is the leading coefficient of $u(x)$ and $B$ is a bound on coefficients of some factor of $u$, the text's factorization algorithm requires us to find a factorization modulo $p^e$ where $p^e > 2|u_n|B$. But $|u_n|$ might be larger than $B$, when $B$ is chosen by the method of exercise 21. Show that if $u(x)$ is reducible, there is a way

<!-- [Vol. 2 | Book Page 461 | PDF Page 473] -->

to recover one of its true factors from a factorization modulo $p^e$ whenever $p^e \ge 2B^2$, by using the algorithm of exercise 4.5.3–51.
- **41.** $[M47]$ (Beauzamy, Trevisan, and Wang.) Prove or disprove: There is a constant $c$ such that, if $f(x)$ is any integer polynomial with all coefficients $\le B$ in absolute value, then one of its irreducible factors has coefficients bounded by $cB$.
