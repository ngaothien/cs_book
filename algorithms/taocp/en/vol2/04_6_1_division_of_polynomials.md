<!-- [Vol. 2 | Book Page 418 | PDF Page 430] -->

# 4.6. POLYNOMIAL ARITHMETIC

THE TECHNIQUES we have been studying apply in a natural way to many types of mathematical quantities, not simply to numbers. In this section we shall deal with polynomials, which are the next step up from numbers. Formally speaking, a *polynomial over $S$* is an expression of the form

$$u(x) = u_n x^n + \dots + u_1 x + u_0, \tag{1}$$

where the *coefficients* $u_n, \dots, u_1, u_0$ are elements of some algebraic system $S$, and the *variable* $x$ may be regarded as a formal symbol with an indeterminate meaning. We will assume that the algebraic system $S$ is a *commutative ring with identity*; this means that $S$ admits the operations of addition, subtraction, and multiplication, satisfying the customary properties: Addition and multiplication are binary operations defined on $S$; they are associative and commutative, and multiplication distributes over addition. There is an additive identity element $0$ and a multiplicative identity element $1$, such that $a + 0 = a$ and $a \cdot 1 = a$ for all $a$ in $S$. Subtraction is the inverse of addition, but we assume nothing about the possibility of division as an inverse to multiplication. The polynomial $0x^{n+m} + \dots + 0x^{n+1} + u_n x^n + \dots + u_1 x + u_0$ is regarded as the same polynomial as (1), although its expression is formally different.

We say that (1) is a polynomial of *degree* $n$ and *leading coefficient* $u_n$ if $u_n \ne 0$; and in this case we write

$$\deg(u) = n, \qquad \ell(u) = u_n. \tag{2}$$

By convention, we also set

$$\deg(0) = -\infty, \qquad \ell(0) = 0, \tag{3}$$

where "$0$" denotes the zero polynomial whose coefficients are all zero. We say that $u(x)$ is a *monic polynomial* if its leading coefficient $\ell(u)$ is $1$.

Arithmetic on polynomials consists primarily of addition, subtraction, and multiplication; in some cases, further operations such as division, exponentiation, factoring, and taking the greatest common divisor are important. Addition, subtraction, and multiplication are defined in a natural way, as though the variable $x$ were an element of $S$: We add or subtract polynomials by adding or subtracting the coefficients of like powers of $x$. Multiplication is done by the rule

$$(u_r x^r + \dots + u_0)(v_s x^s + \dots + v_0) = w_{r+s} x^{r+s} + \dots + w_0,$$

where

$$w_k = u_0 v_k + u_1 v_{k-1} + \dots + u_{k-1} v_1 + u_k v_0. \tag{4}$$

In the latter formula $u_i$ or $v_j$ are treated as zero if $i > r$ or $j > s$.

The algebraic system $S$ is usually the set of integers, or the rational numbers; or it may itself be a set of polynomials (in variables other than $x$), in which case (1) is a *multivariate* polynomial, a polynomial in several variables. Another important case occurs when the algebraic system $S$ consists of the integers $0, 1, \dots, m - 1$, with addition, subtraction, and multiplication performed $\bmod m$

<!-- [Vol. 2 | Book Page 419 | PDF Page 431] -->

(see Eq. 4.3.2–(11)); this is called *polynomial arithmetic modulo $m$*. Polynomial arithmetic modulo 2, when each of the coefficients is 0 or 1, is especially important.

The reader should note the similarity between polynomial arithmetic and multiple-precision arithmetic (Section 4.3.1), where the radix $b$ is substituted for $x$. The chief difference is that the coefficient $u_k$ of $x^k$ in polynomial arithmetic bears no essential relation to its neighboring coefficients $u_{k \pm 1}$, so the idea of "carrying" from one place to the next is absent. In fact, polynomial arithmetic modulo $b$ is essentially identical to multiple-precision arithmetic with radix $b$, except that all carries are suppressed. For example, compare the multiplication of $(1101)_2$ by $(1011)_2$ in the binary number system with the analogous multiplication of $x^3 + x^2 + 1$ by $x^3 + x + 1$ modulo 2:

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Binary system} & \text{Polynomials modulo 2} \\[4pt]
\begin{array}{r}
1101 \\
\underline{{}\times 1011} \\
1101 \\
1101\phantom{0} \\
\underline{1101\phantom{000}} \\
10001111
\end{array}
&
\begin{array}{r}
1101 \\
\underline{{}\times 1011} \\
1101 \\
1101\phantom{0} \\
\underline{1101\phantom{000}} \\
1111111
\end{array}
\end{array}$$

The product of these polynomials modulo 2 is obtained by suppressing all carries, and it is $x^6 + x^5 + x^4 + x^3 + x^2 + x + 1$. If we had multiplied the same polynomials over the integers, without taking residues modulo 2, the result would have been $x^6 + x^5 + x^4 + 3x^3 + x^2 + x + 1$; again carries are suppressed, but in this case the coefficients can get arbitrarily large.

In view of this strong analogy with multiple-precision arithmetic, it is unnecessary to discuss polynomial addition, subtraction, and multiplication much further in this section. However, we should point out some aspects that often make polynomial arithmetic somewhat different from multiple-precision arithmetic in practice: There is often a tendency to have a large number of zero coefficients, and polynomials of huge degrees, so special forms of representation are desirable; see Section 2.2.4. Furthermore, arithmetic on polynomials in several variables leads to routines that are best understood in a recursive framework; this situation is discussed in Chapter 8.

Although the techniques of polynomial addition, subtraction, and multiplication are comparatively straightforward, several other important aspects of polynomial arithmetic deserve special examination. The following subsections therefore discuss *division* of polynomials, with associated techniques such as finding greatest common divisors and factoring. We shall also discuss the problem of efficient *evaluation* of polynomials, namely the task of finding the value of $u(x)$ when $x$ is a given element of $S$, using as few operations as possible. The special case of evaluating $x^n$ rapidly when $n$ is large is quite important by itself, so it is discussed in detail in Section 4.6.3.

The first major set of computer subroutines for doing polynomial arithmetic was the ALPAK system [W. S. Brown, J. P. Hyde, and B. A. Tague, *Bell System Tech. J.* **42** (1963), 2081–2119; **43** (1964), 785–804, 1547–1562].

<!-- [Vol. 2 | Book Page 420 | PDF Page 432] -->

Another early landmark in this field was the PM system of George Collins [*CACM* **9** (1966), 578–589]; see also C. L. Hamblin, *Comp. J.* **10** (1967), 168–171.

### EXERCISES

- **1.** $[10]$ If we are doing polynomial arithmetic modulo 10, what is $7x + 2$ minus $x^2 + 5$? What is $6x^2 + x + 3$ times $5x^2 + 2$?
- **2.** $[17]$ True or false: (a) The product of monic polynomials is monic. (b) The product of polynomials of degrees $m$ and $n$ has degree $m + n$. (c) The sum of polynomials of degrees $m$ and $n$ has degree $\max(m, n)$.
- **3.** $[M20]$ If each of the coefficients $u_r, \dots, u_0, v_s, \dots, v_0$ in (4) is an integer satisfying the conditions $|u_i| \le m_1$, $|v_j| \le m_2$, what is the maximum absolute value of the product coefficients $w_k$?
- ► **4.** $[21]$ Can the multiplication of polynomials modulo 2 be facilitated by using the ordinary arithmetic operations on a binary computer, if coefficients are packed into computer words?
- ► **5.** $[M21]$ Show how to multiply two polynomials of degree $\le n$, modulo 2, with an execution time proportional to $O(n^{\lg 3})$ when $n$ is large, by adapting Karatsuba's method (see Section 4.3.3).

---

## 4.6.1. Division of Polynomials

It is possible to divide one polynomial by another in essentially the same way that we divide one multiple-precision integer by another, when arithmetic is being done on polynomials over a *field*. A field $S$ is a commutative ring with identity, in which exact division is possible as well as the operations of addition, subtraction, and multiplication; this means as usual that whenever $u$ and $v$ are elements of $S$, and $v \ne 0$, there is an element $w$ in $S$ such that $u = vw$. The most important fields of coefficients that arise in applications are
- **a)** the rational numbers (represented as fractions, see Section 4.5.1);
- **b)** the real or complex numbers (represented within a computer by means of floating point approximations; see Section 4.2);
- **c)** the integers modulo $p$ where $p$ is prime (where division can be implemented as suggested in exercise 4.5.2–16);
- **d)** *rational functions* over a field, that is, quotients of two polynomials whose coefficients are in that field, the denominator being monic.

Of special importance is the field of integers modulo 2, whose only elements are 0 and 1. Polynomials over this field (namely polynomials modulo 2) have many analogies to integers expressed in binary notation; and rational functions over this field have striking analogies to rational numbers whose numerator and denominator are represented in binary notation.

Given two polynomials $u(x)$ and $v(x)$ over a field, with $v(x) \ne 0$, we can divide $u(x)$ by $v(x)$ to obtain a quotient polynomial $q(x)$ and a remainder polynomial $r(x)$ satisfying the conditions

$$u(x) = q(x) \cdot v(x) + r(x), \qquad \deg(r) < \deg(v). \tag{1}$$

<!-- [Vol. 2 | Book Page 421 | PDF Page 433] -->

It is easy to see that there is at most one pair of polynomials $(q(x), r(x))$ satisfying these relations; for if $(q_1(x), r_1(x))$ and $(q_2(x), r_2(x))$ both satisfy (1) with respect to the same polynomials $u(x)$ and $v(x)$, then $q_1(x)v(x) + r_1(x) = q_2(x)v(x) + r_2(x)$, so $(q_1(x) - q_2(x))v(x) = r_2(x) - r_1(x)$. Now if $q_1(x) - q_2(x)$ is nonzero, we have $\deg((q_1 - q_2)\cdot v) = \deg(q_1 - q_2) + \deg(v) \ge \deg(v) > \deg(r_2 - r_1)$, a contradiction; hence $q_1(x) - q_2(x) = 0$ and $r_1(x) = r_2(x)$.

The following algorithm, which is essentially the same as Algorithm 4.3.1D for multiple-precision division but without any concerns of carries, may be used to determine $q(x)$ and $r(x)$:

**Algorithm D** (*Division of polynomials over a field*). Given polynomials

$$u(x) = u_m x^m + \dots + u_1 x + u_0, \qquad v(x) = v_n x^n + \dots + v_1 x + v_0$$

over a field $S$, where $v_n \ne 0$ and $m \ge n \ge 0$, this algorithm finds the polynomials

$$q(x) = q_{m-n} x^{m-n} + \dots + q_0, \qquad r(x) = r_{n-1} x^{n-1} + \dots + r_0$$

over $S$ that satisfy (1).
- **D1.** [Iterate on $k$.] Do step D2 for $k = m - n, m - n - 1, \dots, 0$; then terminate the algorithm with $(r_{n-1}, \dots, r_0) = (u_{n-1}, \dots, u_0)$.
- **D2.** [Division loop.] Set $q_k \leftarrow u_{n+k} / v_n$, and then set $u_j \leftarrow u_j - q_k v_{j-k}$ for $j = n + k - 1, n + k - 2, \dots, k$. (The latter operation amounts to replacing $u(x)$ by $u(x) - q_k x^k v(x)$, a polynomial of degree $< n + k$.) $\blacksquare$

An example of Algorithm D appears below in (5). The number of arithmetic operations is essentially proportional to $n(m - n + 1)$. Note that explicit division of coefficients is done only at the beginning of step D2, and the divisor is always $v_n$; thus if $v(x)$ is a monic polynomial (with $v_n = 1$), there is no actual division at all. If multiplication is easier to perform than division it will be preferable to compute $1/v_n$ at the beginning of the algorithm and to multiply by this quantity in step D2.

We shall often write $u(x) \bmod v(x)$ for the remainder $r(x)$ in (1).

### Unique factorization domains.

If we restrict consideration to polynomials over a field, we are not coming to grips with many important cases, such as polynomials over the integers or polynomials in several variables. Let us therefore now consider the more general situation that the algebraic system $S$ of coefficients is a *unique factorization domain*, not necessarily a field. This means that $S$ is a commutative ring with identity, and that
- **i)** $uv \ne 0$, whenever $u$ and $v$ are nonzero elements of $S$;
- **ii)** every nonzero element $u$ of $S$ is either a *unit* or has a "unique" representation as a product of *primes* $p_1, \dots, p_t$:

$$u = p_1 \dots p_t, \qquad t \ge 1. \tag{2}$$

A *unit* is an element that has a reciprocal, namely an element $u$ such that $uv = 1$ for some $v$ in $S$; and a *prime* is a nonunit element $p$ such that the equation $p = qr$

<!-- [Vol. 2 | Book Page 422 | PDF Page 434] -->

can be true only if either $q$ or $r$ is a unit. The representation (2) is to be unique in the sense that if $p_1 \dots p_t = q_1 \dots q_s$, where all the $p$'s and $q$'s are primes, then $s = t$ and there is a permutation $\pi_1 \dots \pi_t$ of $\{1, \dots, t\}$ such that $p_1 = a_1 q_{\pi_1}, \dots, p_t = a_t q_{\pi_t}$ for some units $a_1, \dots, a_t$. In other words, factorization into primes is unique, except for unit multiples and except for the order of the factors.

Any field is a unique factorization domain, in which each nonzero element is a unit and there are no primes. The integers form a unique factorization domain in which the units are $+1$ and $-1$, and the primes are $\pm 2, \pm 3, \pm 5, \pm 7, \pm 11$, etc. The case that $S$ is the set of all integers is of principal importance, because it is often preferable to work with integer coefficients instead of arbitrary rational coefficients.

One of the key facts about polynomials (see exercise 10) is that *the polynomials over a unique factorization domain form a unique factorization domain*. A polynomial that is prime in this domain is usually called an *irreducible polynomial*. By using the unique factorization theorem repeatedly, we can prove that multivariate polynomials over the integers, or over any field, in any number of variables, can be uniquely factored into irreducible polynomials. For example, the multivariate polynomial $90x^3 - 120x^2y + 18x^2yz - 24xy^2z$ over the integers is the product of five irreducible polynomials $2 \cdot 3 \cdot x \cdot (3x - 4y) \cdot (5x + yz)$. The same polynomial, as a polynomial over the rationals, is the product of three irreducible polynomials $(6x) \cdot (3x - 4y) \cdot (5x + yz)$; this factorization can also be written $x \cdot (90x - 120y) \cdot (x + \frac{1}{5}yz)$ and in infinitely many other ways, although the factorization is essentially unique.

As usual, we say that $u(x)$ is a *multiple* of $v(x)$, and that $v(x)$ is a *divisor* of $u(x)$, if $u(x) = v(x)q(x)$ for some polynomial $q(x)$. If we have an algorithm to tell whether or not $u$ is a multiple of $v$ for arbitrary nonzero elements $u$ and $v$ of a unique factorization domain $S$, and to determine $w$ if $u = v \cdot w$, then Algorithm D gives us a method to tell whether or not $u(x)$ is a multiple of $v(x)$ for arbitrary nonzero polynomials $u(x)$ and $v(x)$ over $S$. For if $u(x)$ is a multiple of $v(x)$, it is easy to see that $u_{n+k}$ must be a multiple of $v_n$ each time we get to step D2, hence the quotient $u(x)/v(x)$ will be found. Applying this observation recursively, we obtain an algorithm that decides if a given polynomial over $S$, in any number of variables, is a multiple of another given polynomial over $S$, and the algorithm will find the quotient when it exists.

A set of elements of a unique factorization domain is said to be *relatively prime* if no prime of that unique factorization domain divides all of them. A polynomial over a unique factorization domain is called *primitive* if its coefficients are relatively prime. (This concept should not be confused with the quite different idea of "primitive polynomials modulo $p$" discussed in Section 3.2.2.) The following fact, introduced for the case of polynomials over the integers by C. F. Gauss in article 42 of his celebrated book *Disquisitiones Arithmeticæ* (Leipzig: 1801), is of prime importance:

**Lemma G** (Gauss's Lemma). *The product of primitive polynomials over a unique factorization domain is primitive.*
<!-- [Vol. 2 | Book Page 423 | PDF Page 435] -->

*Proof.* Let $u(x) = u_m x^m + \dots + u_0$ and $v(x) = v_n x^n + \dots + v_0$ be primitive polynomials. If $p$ is any prime of the domain, we must show that $p$ does not divide all the coefficients of $u(x)v(x)$. By assumption, there is an index $j$ such that $u_j$ is not divisible by $p$, and an index $k$ such that $v_k$ is not divisible by $p$. Let $j$ and $k$ be as small as possible; then the coefficient of $x^{j+k}$ in $u(x)v(x)$ is

$$u_j v_k + u_{j+1} v_{k-1} + \dots + u_{j+k} v_0 + u_{j-1} v_{k+1} + \dots + u_0 v_{k+j},$$

and it is easy to see that this is not a multiple of $p$ (since its first term isn't, but all of its other terms are). $\blacksquare$

If a nonzero polynomial $u(x)$ over a unique factorization domain $S$ is not primitive, we can write $u(x) = p_1 \cdot u_1(x)$, where $p_1$ is a prime of $S$ dividing all the coefficients of $u(x)$, and where $u_1(x)$ is another nonzero polynomial over $S$. All of the coefficients of $u_1(x)$ have one less prime factor than the corresponding coefficients of $u(x)$. Now if $u_1(x)$ is not primitive, we can write $u_1(x) = p_2 \cdot u_2(x)$, etc.; this process must ultimately terminate in a representation $u(x) = c \cdot u_k(x)$, where $c$ is an element of $S$ and $u_k(x)$ is primitive. In fact, we have the following companion to Lemma G:

**Lemma H.** *Any nonzero polynomial $u(x)$ over a unique factorization domain $S$ can be factored in the form $u(x) = c \cdot v(x)$, where $c$ is in $S$ and $v(x)$ is primitive. Furthermore, this representation is unique, in the sense that if $u = c_1 \cdot v_1(x) = c_2 \cdot v_2(x)$, then $c_1 = a c_2$ and $v_2(x) = a v_1(x)$ where $a$ is a unit of $S$.*

*Proof.* We have shown that such a representation exists, so only the uniqueness needs to be proved. Assume that $c_1 \cdot v_1(x) = c_2 \cdot v_2(x)$, where $v_1(x)$ and $v_2(x)$ are primitive. Let $p$ be any prime of $S$. If $p^k$ divides $c_1$, then $p^k$ also divides $c_2$; otherwise $p^k$ would divide all the coefficients of $c_2 \cdot v_2(x)$, so $p$ would divide all the coefficients of $v_2(x)$, a contradiction. Similarly, $p^k$ divides $c_2$ only if $p^k$ divides $c_1$. Hence, by unique factorization, $c_1 = a c_2$ where $a$ is a unit; and $0 = a c_2 \cdot v_1(x) - c_2 \cdot v_2(x) = c_2 \cdot \bigl(a v_1(x) - v_2(x)\bigr)$, so $a v_1(x) - v_2(x) = 0$. $\blacksquare$

Therefore we may write any nonzero polynomial $u(x)$ as

$$u(x) = \operatorname{cont}(u) \cdot \operatorname{pp}(u(x)), \tag{3}$$

where $\operatorname{cont}(u)$, the *content* of $u$, is an element of $S$, and $\operatorname{pp}(u(x))$, the *primitive part* of $u(x)$, is a primitive polynomial over $S$. When $u(x) = 0$, it is convenient to define $\operatorname{cont}(u) = \operatorname{pp}(u(x)) = 0$. Combining Lemmas G and H gives us the relations

$$\begin{aligned}
\operatorname{cont}(u \cdot v) &= a \operatorname{cont}(u) \operatorname{cont}(v), \\
\operatorname{pp}\bigl(u(x) \cdot v(x)\bigr) &= b \operatorname{pp}\bigl(u(x)\bigr) \operatorname{pp}\bigl(v(x)\bigr),
\end{aligned} \tag{4}$$

where $a$ and $b$ are units, depending on the way contents are calculated, with $ab = 1$. When we are working with polynomials over the integers, the only units are $+1$ and $-1$, and it is conventional to define $\operatorname{pp}(u(x))$ so that its leading coefficient is positive; then (4) is true with $a = b = 1$. When working with polynomials over a field we may take $\operatorname{cont}(u) = \ell(u)$, so that $\operatorname{pp}(u(x))$ is monic; in this case again (4) holds with $a = b = 1$, for all $u(x)$ and $v(x)$.

<!-- [Vol. 2 | Book Page 424 | PDF Page 436] -->

For example, if we are dealing with polynomials over the integers, let $u(x) = -26x^2 + 39$ and $v(x) = 21x + 14$. Then

$$\begin{aligned}
\operatorname{cont}(u) &= -13, & \operatorname{pp}\bigl(u(x)\bigr) &= 2x^2 - 3, \\
\operatorname{cont}(v) &= +7, & \operatorname{pp}\bigl(v(x)\bigr) &= 3x + 2, \\
\operatorname{cont}(u \cdot v) &= -91, & \operatorname{pp}\bigl(u(x) \cdot v(x)\bigr) &= 6x^3 + 4x^2 - 9x - 6.
\end{aligned}$$

### Greatest common divisors.

When there is unique factorization, it makes sense to speak of a *greatest common divisor* of two elements; this is a common divisor that is divisible by as many primes as possible. (See Eq. 4.5.2–(6).) Since a unique factorization domain may have many units, however, there is ambiguity in this definition of greatest common divisor; if $w$ is a greatest common divisor of $u$ and $v$, so is $a \cdot w$, when $a$ is any unit. Conversely, the assumption of unique factorization implies that if $w_1$ and $w_2$ are both greatest common divisors of $u$ and $v$, then $w_1 = a \cdot w_2$ for some unit $a$. In other words it does not make sense, in general, to speak of "the" greatest common divisor of $u$ and $v$; there is a set of greatest common divisors, each one being a unit multiple of the others.

Let us now consider the problem of finding a greatest common divisor of two given polynomials over an algebraic system $S$, a question originally raised by Pablo Nuñez in his *Libro de Algebra* (Antwerp: 1567). If $S$ is a field, the problem is relatively simple; our division algorithm, Algorithm D, can be extended to an algorithm that computes greatest common divisors, just as Euclid's algorithm (Algorithm 4.5.2A) yields the greatest common divisor of two given integers based on a division algorithm for integers:

$$\begin{aligned}
&\text{If } v(x) = 0, \text{ then } \gcd\bigl(u(x), v(x)\bigr) = u(x); \\
&\text{otherwise } \gcd\bigl(u(x), v(x)\bigr) = \gcd\bigl(v(x), r(x)\bigr),
\end{aligned}$$

where $r(x)$ is given by (1). This procedure is called Euclid's algorithm for polynomials over a field. It was first used by Simon Stevin in *L'Arithmetique* (Leiden: 1585); see A. Girard, *Les Œuvres Mathématiques de Simon Stevin* **1** (Leiden: 1634), 56.

For example, let us determine the gcd of $x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8$ and $3x^6 + 5x^4 + 9x^2 + 4x + 8$, $\bmod 13$, by using Euclid's algorithm for polynomials over the integers modulo 13. First, writing only the coefficients to show the steps of Algorithm D, we have

$$\begin{array}{r@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
& & & & & & & 9 & 0 & 7 \\ \cline{2-10}
3\ 0\ 5\ 0\ 9\ 4\ 8\ \smash{\big)} & 1 & 0 & 1 & 0 & 10 & 10 & 8 & 2 & 8 \\
& 1 & 0 & 6 & 0 & 3 & 10 & 7 & & \\ \cline{2-10}
& & 0 & 8 & 0 & 7 & 0 & 1 & 2 & 8 \\
& & & 8 & 0 & 9 & 0 & 11 & 2 & 4 \\ \cline{4-10}
& & & & 0 & 11 & 0 & 3 & 0 & 4
\end{array} \tag{5}$$

so that $x^8 + x^6 + 10x^4 + 10x^3 + 8x^2 + 2x + 8$ equals

$$(9x^2 + 7)(3x^6 + 5x^4 + 9x^2 + 4x + 8) + (11x^4 + 3x^2 + 4).$$

<!-- [Vol. 2 | Book Page 425 | PDF Page 437] -->

Similarly,

$$\begin{aligned}
3x^6 + 5x^4 + 9x^2 + 4x + 8 &= (5x^2 + 5)(11x^4 + 3x^2 + 4) + (4x + 1); \\
11x^4 + 3x^2 + 4 &= (6x^3 + 5x^2 + 6x + 5)(4x + 1) + 12; \\
4x + 1 &= (9x + 12) \cdot 12 + 0.
\end{aligned} \tag{6}$$

(The equality sign here means congruence modulo 13, since all arithmetic on the coefficients has been done $\bmod 13$.) This computation shows that $12$ is a greatest common divisor of the two original polynomials. Now any nonzero element of a field is a unit of the domain of polynomials over that field, so it is conventional in the case of fields to divide the result of the algorithm by its leading coefficient, producing a *monic* polynomial that is called *the* greatest common divisor of the two given polynomials. The gcd computed in (6) is accordingly taken to be $1$, not $12$. The last step in (6) could have been omitted, for if $\deg(v) = 0$, then $\gcd(u(x), v(x)) = 1$, no matter what polynomial is chosen for $u(x)$. Exercise 4 determines the average running time for Euclid's algorithm on random polynomials modulo $p$.

Let us now turn to the more general situation in which our polynomials are given over a unique factorization domain that is not a field. From Eqs. (4) we can deduce the important relations

$$\begin{aligned}
\operatorname{cont}\bigl(\gcd(u, v)\bigr) &= a \cdot \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr), \\
\operatorname{pp}\bigl(\gcd(u(x), v(x))\bigr) &= b \cdot \gcd\bigl(\operatorname{pp}(u(x)), \operatorname{pp}(v(x))\bigr),
\end{aligned} \tag{7}$$

where $a$ and $b$ are units. Here $\gcd(u(x), v(x))$ denotes any particular polynomial in $x$ that is a greatest common divisor of $u(x)$ and $v(x)$. Equations (7) reduce the problem of finding greatest common divisors of arbitrary polynomials to the problem of finding greatest common divisors of *primitive* polynomials.

Algorithm D for division of polynomials over a field can be generalized to a *pseudo-division* of polynomials over any algebraic system that is a commutative ring with identity. We can observe that Algorithm D requires explicit division only by $\ell(v)$, the leading coefficient of $v(x)$, and that step D2 is carried out exactly $m - n + 1$ times; thus if $u(x)$ and $v(x)$ start with integer coefficients, and if we are working over the rational numbers, then the only denominators that appear in the coefficients of $q(x)$ and $r(x)$ are divisors of $\ell(v)^{m-n+1}$. This suggests that we can always find polynomials $q(x)$ and $r(x)$ such that

$$\ell(v)^{m-n+1} u(x) = q(x)v(x) + r(x), \qquad \deg(r) < n, \tag{8}$$

where $m = \deg(u)$ and $n = \deg(v)$, for any polynomials $u(x)$ and $v(x) \ne 0$, provided that $m \ge n$.

**Algorithm R** (*Pseudo-division of polynomials*). Given polynomials

$$u(x) = u_m x^m + \dots + u_1 x + u_0, \qquad v(x) = v_n x^n + \dots + v_1 x + v_0,$$

where $v_n \ne 0$ and $m \ge n \ge 0$, this algorithm finds polynomials $q(x) = q_{m-n} x^{m-n} + \dots + q_0$ and $r(x) = r_{n-1} x^{n-1} + \dots + r_0$ satisfying (8).

<!-- [Vol. 2 | Book Page 426 | PDF Page 438] -->

- **R1.** [Iterate on $k$.] Do step R2 for $k = m - n, m - n - 1, \dots, 0$; then terminate the algorithm with $(r_{n-1}, \dots, r_0) = (u_{n-1}, \dots, u_0)$.
- **R2.** [Multiplication loop.] Set $q_k \leftarrow u_{n+k} v_n^k$, and set $u_j \leftarrow v_n u_j - u_{n+k} v_{j-k}$ for $j = n + k - 1, n + k - 2, \dots, 0$. (When $j < k$ this means that $u_j \leftarrow v_n u_j$, since we treat $v_{-1}, v_{-2}, \dots$ as zero. These multiplications could have been avoided if we had started the algorithm by replacing $u_t$ by $v_n^{m-n-t} u_t$, for $0 \le t < m - n$.) $\blacksquare$

An example calculation appears below in (10). It is easy to prove the validity of Algorithm R by induction on $m - n$, since each execution of step R2 essentially replaces $u(x)$ by $\ell(v)u(x) - \ell(u)x^k v(x)$, where $k = \deg(u) - \deg(v)$. Notice that no division whatever is used in this algorithm; the coefficients of $q(x)$ and $r(x)$ are themselves certain polynomial functions of the coefficients of $u(x)$ and $v(x)$. If $v_n = 1$, the algorithm is identical to Algorithm D. If $u(x)$ and $v(x)$ are polynomials over a unique factorization domain, we can prove as before that the polynomials $q(x)$ and $r(x)$ are unique; therefore another way to do the pseudo-division over a unique factorization domain is to multiply $u(x)$ by $v_n^{m-n+1}$ and apply Algorithm D, knowing that all the quotients in step D2 will exist.

Algorithm R can be extended to a "generalized Euclidean algorithm" for primitive polynomials over a unique factorization domain, in the following way: Let $u(x)$ and $v(x)$ be primitive polynomials with $\deg(u) \ge \deg(v)$, and determine the polynomial $r(x)$ satisfying (8) by means of Algorithm R. Now we can prove that $\gcd(u(x), v(x)) = \gcd(v(x), r(x))$: Any common divisor of $u(x)$ and $v(x)$ divides $v(x)$ and $r(x)$; conversely, any common divisor of $v(x)$ and $r(x)$ divides $\ell(v)^{m-n+1} u(x)$, and it must be primitive (since $v(x)$ is primitive) so it divides $u(x)$. If $r(x) = 0$, we therefore have $\gcd(u(x), v(x)) = v(x)$; on the other hand if $r(x) \ne 0$, we have $\gcd(v(x), r(x)) = \gcd\bigl(v(x), \operatorname{pp}(r(x))\bigr)$ since $v(x)$ is primitive, so the process can be iterated.

**Algorithm E** (*Generalized Euclidean algorithm*). Given nonzero polynomials $u(x)$ and $v(x)$ over a unique factorization domain $S$, this algorithm calculates a greatest common divisor of $u(x)$ and $v(x)$. We assume that auxiliary algorithms exist to calculate greatest common divisors of elements of $S$, and to divide $a$ by $b$ in $S$ when $b \ne 0$ and $a$ is a multiple of $b$.
- **E1.** [Reduce to primitive.] Set $d \leftarrow \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$, using the assumed algorithm for calculating greatest common divisors in $S$. (By definition, $\operatorname{cont}(u)$ is a greatest common divisor of the coefficients of $u(x)$.) Replace $u(x)$ by the polynomial $u(x)/\operatorname{cont}(u) = \operatorname{pp}(u(x))$; similarly, replace $v(x)$ by $\operatorname{pp}(v(x))$.
- **E2.** [Pseudo-division.] Calculate $r(x)$ using Algorithm R. (It is unnecessary to calculate the quotient polynomial $q(x)$.) If $r(x) = 0$, go to E4. If $\deg(r) = 0$, replace $v(x)$ by the constant polynomial "$1$" and go to E4.
- **E3.** [Make remainder primitive.] Replace $u(x)$ by $v(x)$ and replace $v(x)$ by $\operatorname{pp}(r(x))$. Go back to step E2. (This is the "Euclidean step," analogous to the other instances of Euclid's algorithm that we have seen.)

<!-- [Vol. 2 | Book Page 427 | PDF Page 439] -->

- **E4.** [Attach the content.] The algorithm terminates, with $d \cdot v(x)$ as the desired answer. $\blacksquare$

As an example of Algorithm E, let us calculate the gcd of the polynomials

$$\begin{aligned}
u(x) &= x^8 + x^6 - 3x^4 - 3x^3 + 8x^2 + 2x - 5, \\
v(x) &= 3x^6 + 5x^4 - 4x^2 - 9x + 21,
\end{aligned} \tag{9}$$

over the integers. These polynomials are primitive, so step E1 sets $d \leftarrow 1$. In step E2 we have the pseudo-division

$$\begin{array}{r@{\quad}r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
& & & & & & & 1 & 0 & -6 \\ \cline{2-10}
3\ 0\ 5\ 0\ {-4}\ {-9}\ 21\ \smash{\big)} & 1 & 0 & 1 & 0 & -3 & -3 & 8 & 2 & -5 \\
& 3 & 0 & 3 & 0 & -9 & -9 & 24 & 6 & -15 \\
& 3 & 0 & 5 & 0 & -4 & -9 & 21 & & \\ \cline{2-10}
& & 0 & -2 & 0 & -5 & 0 & 3 & 6 & -15 \\
& & 0 & -6 & 0 & -15 & 0 & 9 & 18 & -45 \\
& & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\ \cline{3-10}
& & & -6 & 0 & -15 & 0 & 9 & 18 & -45 \\
& & & -18 & 0 & -45 & 0 & 27 & 54 & -135 \\
& & & -18 & 0 & -30 & 0 & 24 & 54 & -126 \\ \cline{4-10}
& & & & & -15 & 0 & 3 & 0 & -9
\end{array} \tag{10}$$

Here the quotient $q(x)$ is $1 \cdot 3^2 x^2 + 0 \cdot 3^1 x + (-6) \cdot 3^0$; we have

$$27u(x) = v(x)(9x^2 - 6) + (-15x^4 + 3x^2 - 9). \tag{11}$$

Now step E3 replaces $u(x)$ by $v(x)$ and $v(x)$ by $\operatorname{pp}(r(x)) = 5x^4 - x^2 + 3$. The subsequent calculation is summarized in the following table, where only the coefficients are shown:

$$\begin{array}{r@{\qquad}r@{\qquad}r}
\multicolumn{1}{c@{\qquad}}{u(x)} & \multicolumn{1}{c@{\qquad}}{v(x)} & \multicolumn{1}{c}{r(x)} \\[3pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 & -15, 0, 3, 0, -9 \\
3, 0, 5, 0, -4, -9, 21 & 5, 0, -1, 0, 3 & -585, -1125, 2205 \\
5, 0, -1, 0, 3 & 13, 25, -49 & -233150, 307500 \\
13, 25, -49 & 4663, -6150 & 143193869
\end{array} \tag{12}$$

It is instructive to compare this calculation with the computation of the same greatest common divisor over the *rational* numbers, instead of over the integers, by using Euclid's algorithm for polynomials over a field as described earlier in this section. The following surprisingly complicated sequence appears:

$$\begin{array}{r@{\qquad\qquad}r}
\multicolumn{1}{c@{\qquad\qquad}}{u(x)} & \multicolumn{1}{c}{v(x)} \\[4pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 \\[2pt]
3, 0, 5, 0, -4, -9, 21 & -\frac{5}{9}, 0, \frac{1}{9}, 0, -\frac{1}{3} \\[3pt]
-\frac{5}{9}, 0, \frac{1}{9}, 0, -\frac{1}{3} & -\frac{117}{25}, -9, \frac{441}{25} \\[3pt]
-\frac{117}{25}, -9, \frac{441}{25} & \frac{233150}{19773}, -\frac{102500}{6591} \\[3pt]
\frac{233150}{19773}, -\frac{102500}{6591} & -\frac{1288744821}{543589225}
\end{array} \tag{13}$$
<!-- [Vol. 2 | Book Page 428 | PDF Page 440] -->

To improve that algorithm, we can reduce $u(x)$ and $v(x)$ to monic polynomials at each step, since this removes unit factors that make the coefficients more complicated than necessary; this is actually Algorithm E over the rationals:

$$\begin{array}{r@{\qquad\qquad}r}
\multicolumn{1}{c@{\qquad\qquad}}{u(x)} & \multicolumn{1}{c}{v(x)} \\[4pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 1, 0, \frac{5}{3}, 0, -\frac{4}{3}, -3, 7 \\[2pt]
1, 0, \frac{5}{3}, 0, -\frac{4}{3}, -3, 7 & 1, 0, -\frac{1}{5}, 0, \frac{3}{5} \\[2pt]
1, 0, -\frac{1}{5}, 0, \frac{3}{5} & 1, \frac{25}{13}, -\frac{49}{13} \\[3pt]
1, \frac{25}{13}, -\frac{49}{13} & 1, -\frac{6150}{4663} \\[3pt]
1, -\frac{6150}{4663} & 1
\end{array} \tag{14}$$

In both (13) and (14) the sequence of polynomials is essentially the same as (12), which was obtained by Algorithm E over the integers; the only difference is that the polynomials have been multiplied by certain rational numbers. Whether we have $5x^4 - x^2 + 3$ or $-\frac{5}{9}x^4 + \frac{1}{9}x^2 - \frac{1}{3}$ or $x^4 - \frac{1}{5}x^2 + \frac{3}{5}$, the computations are essentially the same. But either algorithm using rational arithmetic tends to run slower than the all-integer Algorithm E, since rational arithmetic usually requires more evaluations of integer gcds within each step when the polynomials have large degree.

It is instructive to compare (12), (13), and (14) with (6) above, where we determined the gcd of the same polynomials $u(x)$ and $v(x)$ modulo 13 with considerably less labor. Since $\ell(u)$ and $\ell(v)$ are not multiples of 13, the fact that $\gcd(u(x), v(x)) = 1$ modulo 13 is sufficient to prove that $u(x)$ and $v(x)$ are relatively prime over the integers (and therefore over the rational numbers). We will return to this time-saving observation at the close of Section 4.6.2.

### The subresultant algorithm.

An ingenious algorithm that is generally superior to Algorithm E, and that gives us further information about Algorithm E's behavior, was discovered by George E. Collins [*JACM* **14** (1967), 128–142] and subsequently improved by W. S. Brown and J. F. Traub [*JACM* **18** (1971), 505–514; see also W. S. Brown, *ACM Trans. Math. Software* **4** (1978), 237–249]. This algorithm avoids the calculation of primitive parts in step E3, dividing instead by an element of $S$ that is known to be a factor of $r(x)$:

**Algorithm C** (*Greatest common divisor over a unique factorization domain*). This algorithm has the same input and output assumptions as Algorithm E, and has the advantage that fewer calculations of greatest common divisors of coefficients are needed.
- **C1.** [Reduce to primitive.] As in step E1 of Algorithm E, set $d \leftarrow \gcd\bigl(\operatorname{cont}(u), \operatorname{cont}(v)\bigr)$, and replace $(u(x), v(x))$ by $\bigl(\operatorname{pp}(u(x)), \operatorname{pp}(v(x))\bigr)$. Set $g \leftarrow h \leftarrow 1$.
- **C2.** [Pseudo-division.] Set $\delta \leftarrow \deg(u) - \deg(v)$. Calculate $r(x)$ using Algorithm R. If $r(x) = 0$, go to C4. If $\deg(r) = 0$, replace $v(x)$ by the constant polynomial "$1$" and go to C4.
- **C3.** [Adjust remainder.] Replace the polynomial $u(x)$ by $v(x)$, and replace $v(x)$ by $r(x)/gh^\delta$. (At this point all coefficients of $r(x)$ are multiples of $gh^\delta$.)

<!-- [Vol. 2 | Book Page 429 | PDF Page 441] -->

Then set $g \leftarrow \ell(u)$, $h \leftarrow h^{1-\delta} g^\delta$ and return to C2. (The new value of $h$ will be in the domain $S$, even if $\delta > 1$.)
- **C4.** [Attach the content.] Return $d \cdot \operatorname{pp}(v(x))$ as the answer. $\blacksquare$

If we apply this algorithm to the polynomials (9) considered earlier, the following sequence of results is obtained at the beginning of step C2:

$$\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r}
\multicolumn{1}{c@{\qquad}}{u(x)} & \multicolumn{1}{c@{\qquad}}{v(x)} & g & h \\[3pt]
1, 0, 1, 0, -3, -3, 8, 2, -5 & 3, 0, 5, 0, -4, -9, 21 & 1 & 1 \\
3, 0, 5, 0, -4, -9, 21 & -15, 0, 3, 0, -9 & 3 & 9 \\
-15, 0, 3, 0, -9 & 65, 125, -245 & -15 & 25 \\
65, 125, -245 & -9326, 12300 & 65 & 169
\end{array} \tag{15}$$

At the conclusion of the algorithm, $r(x)/gh^\delta = 260708$.

The sequence of polynomials consists of integral multiples of the polynomials in the sequence produced by Algorithm E. In spite of the fact that the polynomials are not reduced to primitive form, the coefficients are kept to a reasonable size because of the reduction factor in step C3.

In order to analyze Algorithm C and to prove that it is valid, let us call the sequence of polynomials it produces $u_1(x), u_2(x), u_3(x), \dots,$ where $u_1(x) = u(x)$ and $u_2(x) = v(x)$. Let $\delta_j = n_j - n_{j+1}$ for $j \ge 1$, where $n_j = \deg(u_j)$; and let $g_1 = h_1 = 1$, $g_j = \ell(u_j)$, $h_j = h_{j-1}^{1-\delta_{j-1}} g_j^{\delta_{j-1}}$ for $j \ge 2$. Then we have

$$\begin{aligned}
g_2^{\delta_1+1} u_1(x) &= u_2(x) q_1(x) + g_1 h_1^{\delta_1} u_3(x), \qquad & n_3 &< n_2; \\
g_3^{\delta_2+1} u_2(x) &= u_3(x) q_2(x) + g_2 h_2^{\delta_2} u_4(x), \qquad & n_4 &< n_3; \\
g_4^{\delta_3+1} u_3(x) &= u_4(x) q_3(x) + g_3 h_3^{\delta_3} u_5(x), \qquad & n_5 &< n_4;
\end{aligned} \tag{16}$$

and so on. The process terminates when $n_{k+1} = \deg(u_{k+1}) \le 0$. We must show that $u_3(x), u_4(x), \dots,$ have coefficients in $S$, namely that the factors $g_j h_j^{\delta_j}$ exactly divide all coefficients of the remainders, and we must also show that the $h_j$ values all belong to $S$. The proof is rather involved, and it can be most easily understood by considering an example.

Suppose, as in (15), that $n_1 = 8$, $n_2 = 6$, $n_3 = 4$, $n_4 = 2$, $n_5 = 1$, $n_6 = 0$, so that $\delta_1 = \delta_2 = \delta_3 = 2$, $\delta_4 = \delta_5 = 1$. Let us write $u_1(x) = a_8 x^8 + a_7 x^7 + \dots + a_0$, $u_2(x) = b_6 x^6 + b_5 x^5 + \dots + b_0, \dots, u_5(x) = e_1 x + e_0$, $u_6(x) = f_0$, so that $h_1 = 1$, $h_2 = b_6^2$, $h_3 = c_4^2 / b_6^2$, $h_4 = d_2^2 b_6^2 / c_4^2$. In these terms it is helpful to consider the array shown in Table 1. For concreteness, let us assume that the coefficients of the polynomials are integers. We have $b_6^3 u_1(x) = u_2(x)q_1(x) + u_3(x)$; so if we multiply row $A_5$ by $b_6^3$ and subtract appropriate multiples of rows $B_7$, $B_6$, and $B_5$ (corresponding to the coefficients of $q_1(x)$) we will get row $C_5$. If we also multiply row $A_4$ by $b_6^3$ and subtract multiples of rows $B_6$, $B_5$, and $B_4$, we get row $C_4$. In a similar way, we have $c_4^3 u_2(x) = u_3(x)q_2(x) + b_6^5 u_4(x)$; so we can multiply row $B_3$ by $c_4^3$, subtract integer multiples of rows $C_5$, $C_4$, and $C_3$, then divide by $b_6^5$ to obtain row $D_3$.

<!-- [Vol. 2 | Book Page 430 | PDF Page 442] -->

In order to prove that $u_4(x)$ has integer coefficients, let us consider the matrix

$$\begin{array}{c}
A_2 \\ A_1 \\ A_0 \\ B_4 \\ B_3 \\ B_2 \\ B_1 \\ B_0
\end{array}
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0
\end{pmatrix} = M. \tag{17}$$

The indicated row operations and a permutation of rows will transform $M$ into

$$\begin{array}{c}
B_4 \\ B_3 \\ B_2 \\ B_1 \\ C_2 \\ C_1 \\ C_0 \\ D_0
\end{array}
\begin{pmatrix}
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0
\end{pmatrix} = M'. \tag{18}$$

Because of the way $M'$ has been derived from $M$, we must have

$$b_6^3 \cdot b_6^3 \cdot b_6^3 \cdot (c_4^3 / b_6^5) \cdot \det M_0 = \pm \det M'_0,$$

if $M_0$ and $M'_0$ represent any square matrices obtained by selecting eight corresponding columns from $M$ and $M'$. For example, let us select the first seven columns and the column containing $d_1$; then

$$b_6^3 \cdot b_6^3 \cdot b_6^3 \cdot (c_4^3 / b_6^5) \cdot \det
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_0 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_1 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_0 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_1
\end{pmatrix} = \pm b_6^4 \cdot c_4^3 \cdot d_1.$$

Since $b_6 c_4 \ne 0$, this proves that $d_1$ is an integer. Similarly, $d_2$ and $d_0$ are integers.

In general, we can show that $u_{j+1}(x)$ has integer coefficients in a similar manner. If we start with the matrix $M$ consisting of rows $A_{n_2-n_j}$ through $A_0$ and $B_{n_1-n_j}$ through $B_0$, and if we perform the row operations indicated in Table 1, we will obtain a matrix $M'$ consisting in some order of rows $B_{n_1-n_j}$ through $B_{n_3-n_j+1}$, then $C_{n_2-n_j}$ through $C_{n_4-n_j+1}$, $\dots$, $P_{n_{j-2}-n_j}$ through $P_1$, then $Q_{n_{j-1}-n_j}$ through $Q_0$, and finally $R_0$ (a row containing the coefficients of $u_{j+1}(x)$). Extracting appropriate columns shows that

$$\begin{aligned}
(g_2^{\delta_1+1} / g_1 h_1^{\delta_1})^{n_2-n_j+1} &(g_3^{\delta_2+1} / g_2 h_2^{\delta_2})^{n_3-n_j+1} \dots (g_j^{\delta_{j-1}+1} / g_{j-1} h_{j-1}^{\delta_{j-1}})^{n_j-n_j+1} \\
&\times \det M_0 = \pm g_2^{n_1-n_3} g_3^{n_2-n_4} \dots g_{j-1}^{n_{j-2}-n_j} g_j^{n_{j-1}-n_j+1} r_t,
\end{aligned} \tag{19}$$

<!-- [Vol. 2 | Book Page 431 | PDF Page 443] -->

**Table 1**
COEFFICIENTS THAT ARISE IN ALGORITHM C

$$\begin{array}{c|cccccccccccccc|c|c}
\text{Row} & \multicolumn{14}{c|}{\text{Row}} & \text{Multiply} & \text{Replace} \\
\text{name} & & & & & & & & & & & & & & & \text{by} & \text{by row} \\ \hline
A_5 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & 0 & 0 & b_6^3 & C_5 \\
A_4 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & 0 & b_6^3 & C_4 \\
A_3 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & 0 & b_6^3 & C_3 \\
A_2 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & 0 & b_6^3 & C_2 \\
A_1 & 0 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 & b_6^3 & C_1 \\
A_0 & 0 & 0 & 0 & 0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & b_6^3 & C_0 \\
B_7 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & & \\
B_6 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & 0 & & \\
B_5 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & 0 & & \\
B_4 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & 0 & & \\
B_3 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 & c_4^3 / b_6^5 & D_3 \\
B_2 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & c_4^3 / b_6^5 & D_2 \\
B_1 & 0 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & c_4^3 / b_6^5 & D_1 \\
B_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & c_4^3 / b_6^5 & D_0 \\
C_5 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & 0 & 0 & & \\
C_4 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & 0 & & \\
C_3 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & 0 & & \\
C_2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & 0 & & \\
C_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 & d_2^2 b_6^4 / c_4^5 & E_1 \\
C_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & d_2^2 b_6^4 / c_4^5 & E_0 \\
D_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & 0 & 0 & & \\
D_2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & 0 & & \\
D_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & 0 & & \\
D_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & d_2 & d_1 & d_0 & e_2^2 c_4^2 / d_2^3 b_6^2 & F_0 \\
E_1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & e_1 & e_0 & 0 & & \\
E_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & e_1 & e_0 & & \\
F_0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & f_0 & &
\end{array}$$

where $r_t$ is a given coefficient of $u_{j+1}(x)$ and $M_0$ is a submatrix of $M$. The $h$'s have been chosen very cleverly so that this equation simplifies to

$$\det M_0 = \pm r_t \tag{20}$$

(see exercise 24). Therefore *every coefficient of $u_{j+1}(x)$ can be expressed as the determinant of an $(n_1 + n_2 - 2n_j + 2) \times (n_1 + n_2 - 2n_j + 2)$ matrix whose elements are coefficients of $u(x)$ and $v(x)$*.

It remains to be shown that the cleverly chosen $h$'s also are integers. A similar technique applies: Let's look, for example, at the matrix

$$\begin{array}{c}
A_1 \\ A_0 \\ B_3 \\ B_2 \\ B_1 \\ B_0
\end{array}
\begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 & 0 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 & a_0 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0
\end{pmatrix} = M. \tag{21}$$

<!-- [Vol. 2 | Book Page 432 | PDF Page 444] -->

Row operations as specified in Table 1, and permutation of rows, leads to

$$\begin{array}{c}
B_3 \\ B_2 \\ B_1 \\ B_0 \\ C_1 \\ C_0
\end{array}
\begin{pmatrix}
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 & 0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 \\
0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0 & 0 \\
0 & 0 & 0 & 0 & 0 & c_4 & c_3 & c_2 & c_1 & c_0
\end{pmatrix} = M'; \tag{22}$$

hence if we consider any submatrices $M_0$ and $M'_0$ obtained by selecting six corresponding columns of $M$ and $M'$ we have $b_6^3 \cdot b_6^3 \cdot \det M_0 = \pm \det M'_0$. When $M_0$ is chosen to be the first six columns of $M$, we find that $\det M_0 = \pm c_4^2 / b_6^2 = \pm h_3$, so $h_3$ is an integer.

In general, to show that $h_j$ is an integer for $j \ge 3$, we start with the matrix $M$ consisting of rows $A_{n_2-n_{j-1}}$ through $A_0$ and $B_{n_1-n_{j-1}}$ through $B_0$; then we perform appropriate row operations until obtaining a matrix $M'$ consisting of rows $B_{n_1-n_{j-1}}$ through $B_{n_3-n_j}$, then $C_{n_2+n_j-1}$ through $C_{n_4-n_j}, \dots, P_{n_{j-2}-n_{j-1}}$ through $P_0$, then $Q_{n_{j-1}-n_{j-1}}$ through $Q_0$. Letting $M_0$ be the first $n_1 + n_2 - 2n_j$ columns of $M$, we obtain

$$\begin{aligned}
(g_2^{\delta_1+1} / g_1 h_1^{\delta_1})^{n_2-n_j} &(g_3^{\delta_2+1} / g_2 h_2^{\delta_2})^{n_3-n_j} \dots (g_j^{\delta_{j-1}+1} / g_{j-1} h_{j-1}^{\delta_{j-1}})^{n_j-n_j} \det M_0 \\
&= \pm g_2^{n_1-n_3} g_3^{n_2-n_4} \dots g_{j-1}^{n_{j-2}-n_j} g_j^{n_{j-1}-n_j},
\end{aligned} \tag{23}$$

an equation that neatly simplifies to

$$\det M_0 = \pm h_j. \tag{24}$$

(This proof, although stated for the domain of integers, obviously applies to any unique factorization domain.)

In the process of verifying Algorithm C, we have also learned that every element of $S$ dealt with by the algorithm can be expressed as a determinant whose entries are the coefficients of the primitive parts of the original polynomials. A well-known theorem of Hadamard (see exercise 15) states that

$$|\det(a_{ij})| \le \prod_{1 \le i \le n} \left(\sum_{1 \le j \le n} a_{ij}^2\right)^{1/2}; \tag{25}$$

therefore every coefficient appearing in the polynomials computed by Algorithm C is at most

$$N^{m+n} (m + 1)^{n/2} (n + 1)^{m/2}, \tag{26}$$

if all coefficients of the given polynomials $u(x)$ and $v(x)$ are bounded by $N$ in absolute value. This same upper bound applies to the coefficients of all polynomials $u(x)$ and $v(x)$ computed during the execution of Algorithm E, since the polynomials obtained in Algorithm E are always divisors of the polynomials obtained in Algorithm C.

This upper bound on the coefficients is extremely gratifying, because it is much better than we would ordinarily have a right to expect. For example, consider what happens if we avoid the corrections in steps E3 and C3, merely
<!-- [Vol. 2 | Book Page 433 | PDF Page 445] -->

replacing $v(x)$ by $r(x)$. This is the simplest gcd algorithm, and it is the one that traditionally appears in textbooks on algebra (for theoretical purposes, not intended for practical calculations). If we suppose that $\delta_1 = \delta_2 = \dots = 1$, we find that the coefficients of $u_3(x)$ are bounded by $N^3$, the coefficients of $u_4(x)$ are bounded by $N^7$, those of $u_5(x)$ by $N^{17}, \dots$; the coefficients of $u_k(x)$ are bounded by $N^{a_k}$, where $a_k = 2a_{k-1} + a_{k-2}$. Thus the upper bound, in place of (26) for $m = n + 1$, would be approximately

$$N^{0.5(2.414)^n}, \tag{27}$$

and experiments show that the simple algorithm does in fact have this behavior; the number of digits in the coefficients grows exponentially at each step! In Algorithm E, by contrast, the growth in the number of digits is only slightly more than linear at most.

Another byproduct of our proof of Algorithm C is the fact that the degrees of the polynomials will almost always decrease by 1 at each step, so that the number of iterations of step C2 (or E2) will usually be $\deg(v)$ if the given polynomials are "random." In order to see why this happens, notice for example that we could have chosen the first eight columns of $M$ and $M'$ in (17) and (18); then we would have found that $u_4(x)$ has degree less than 3 if and only if $d_3 = 0$, that is, if and only if

$$\det \begin{pmatrix}
a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 & a_1 \\
0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 & a_2 \\
0 & 0 & a_8 & a_7 & a_6 & a_5 & a_4 & a_3 \\
b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 & 0 \\
0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 & b_0 \\
0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 & b_1 \\
0 & 0 & 0 & b_6 & b_5 & b_4 & b_3 & b_2 \\
0 & 0 & 0 & 0 & b_6 & b_5 & b_4 & b_3
\end{pmatrix} = 0.$$

In general, $\delta_j$ will be greater than 1 for $j > 1$ if and only if a similar determinant in the coefficients of $u(x)$ and $v(x)$ is zero. Since such a determinant is a nonzero multivariate polynomial in the coefficients, it will be nonzero "almost always," or "with probability 1." (See exercise 16 for a more precise formulation of this statement, and see exercise 4 for a related proof.) The example polynomials in (15) have both $\delta_2$ and $\delta_3$ equal to 2, so they are exceptional indeed.

The considerations above can be used to derive the well-known fact that two polynomials are relatively prime if and only if their *resultant* is nonzero; the resultant is a determinant having the form of rows $A_5$ through $A_0$ and $B_7$ through $B_0$ in Table 1. (This is "Sylvester's determinant"; see exercise 12. Further properties of resultants are discussed in B. L. van der Waerden, *Modern Algebra*, translated by Fred Blum (New York: Ungar, 1949), Sections 27–28.) From the standpoint discussed above, we could say that the gcd is "almost always" of degree zero, since Sylvester's determinant is almost never zero. But many calculations of practical interest would never be undertaken if there weren't some reasonable chance that the gcd would be a polynomial of positive degree.

<!-- [Vol. 2 | Book Page 434 | PDF Page 446] -->

We can see exactly what happens during Algorithms E and C when the gcd is not 1 by considering $u(x) = w(x)u_1(x)$ and $v(x) = w(x)u_2(x)$, where $u_1(x)$ and $u_2(x)$ are relatively prime and $w(x)$ is primitive. Then if the polynomials $u_1(x), u_2(x), u_3(x), \dots$ are obtained when Algorithm E works on $u(x) = u_1(x)$ and $v(x) = u_2(x)$, it is easy to see that the sequence obtained for $u(x) = w(x)u_1(x)$ and $v(x) = w(x)u_2(x)$ is simply $w(x)u_1(x), w(x)u_2(x), w(x)u_3(x), w(x)u_4(x)$, etc. With Algorithm C the behavior is different: If the polynomials $u_1(x), u_2(x), u_3(x), \dots$ are obtained when Algorithm C is applied to $u(x) = u_1(x)$ and $v(x) = u_2(x)$, and if we assume that $\deg(u_{j+1}) = \deg(u_j) - 1$ (which is almost always true when $j > 1$), then the sequence

$$w(x)u_1(x),\ w(x)u_2(x),\ \ell^2 w(x)u_3(x),\ \ell^4 w(x)u_4(x),\ \ell^6 w(x)u_5(x),\ \dots \tag{28}$$

is obtained when Algorithm C is applied to $u(x) = w(x)u_1(x)$ and $v(x) = w(x)u_2(x)$, where $\ell = \ell(w)$. (See exercise 13.) Even though these additional $\ell$-factors are present, Algorithm C will be superior to Algorithm E, because it is easier to deal with slightly larger polynomials than to calculate primitive parts repeatedly.

Polynomial remainder sequences such as those in Algorithms C and E are not useful merely for finding greatest common divisors and resultants. Another important application is to the enumeration of real roots, for a given polynomial in a given interval, according to the famous theorem of J. Sturm [*Mém. Présentés par Divers Savants* **6** (Paris: 1835), 271–318]. Let $u(x)$ be a polynomial over the real numbers, having distinct complex roots. We shall see in the next section that the roots are distinct if and only if $\gcd(u(x), u'(x)) = 1$, where $u'(x)$ is the derivative of $u(x)$; accordingly, there is a polynomial remainder sequence proving that $u(x)$ is relatively prime to $u'(x)$. We set $u_0(x) = u(x)$, $u_1(x) = u'(x)$, and (following Sturm) we negate the sign of all remainders, obtaining

$$\begin{aligned}
c_1 u_0(x) &= u_1(x) q_1(x) - d_1 u_2(x), \\
c_2 u_1(x) &= u_2(x) q_2(x) - d_2 u_3(x), \\
&\;\;\vdots \\
c_k u_{k-1}(x) &= u_k(x) q_k(x) - d_k u_{k+1}(x),
\end{aligned} \tag{29}$$

for some positive constants $c_j$ and $d_j$, where $\deg(u_{k+1}) = 0$. We say that the *variation* $V(u, a)$ of $u(x)$ at $a$ is the number of changes of sign in the sequence $u_0(a), u_1(a), \dots, u_{k+1}(a)$, not counting zeros. For example, if the sequence of signs is $0, +, -, -, 0, +, +, -$, we have $V(u, a) = 3$. Sturm's theorem asserts that *the number of roots of $u(x)$ in the interval $a < x \le b$ is $V(u, a) - V(u, b)$*; and the proof is surprisingly short (see exercise 22).

Although Algorithms C and E are interesting, they aren't the whole story. Important alternative ways to calculate polynomial gcds over the integers are discussed at the end of Section 4.6.2. There is also a general determinant-evaluation algorithm that may be said to include Algorithm C as a special case; see E. H. Bareiss, *Math. Comp.* **22** (1968), 565–578.

<!-- [Vol. 2 | Book Page 435 | PDF Page 447] -->

> 🚧 *In the fourth edition of this book I plan to redo the exposition of the present section, taking into proper account the 19th-century research on determinants, as well as the work of W. Habicht, *Comm. Math. Helvetici* **21** (1948), 99–116. An excellent discussion of the latter has been given by R. Loos in *Computing*, Supplement **4** (1982), 115–137. An interesting method for evaluating determinants, derived by C. L. Dodgson (aka Lewis Carroll) from a theorem of Jacobi, is also highly relevant to these methods. See D. E. Knuth, *Electronic J. Combinatorics* **3**, 2 (1996), paper R5, §3, for a summary of the early history of identities between determinants of submatrices.*

### EXERCISES

- **1.** $[10]$ Compute the pseudo-quotient $q(x)$ and pseudo-remainder $r(x)$, namely the polynomials satisfying (8), when $u(x) = x^6 + x^5 - x^4 + 2x^3 + 3x^2 - x + 2$ and $v(x) = 2x^3 + 2x^2 - x + 3$, over the integers.
- **2.** $[15]$ What is the greatest common divisor of $3x^6 + x^5 + 4x^4 + 4x^3 + 3x^2 + 4x + 2$ and its "reverse" $2x^6 + 4x^5 + 3x^4 + 4x^3 + 4x^2 + x + 3$, modulo 7?
- **3.** $[M25]$ Show that Euclid's algorithm for polynomials over a field $S$ can be extended to find polynomials $U(x)$ and $V(x)$ over $S$ such that

$$u(x)V(x) + U(x)v(x) = \gcd\bigl(u(x), v(x)\bigr).$$

(See Algorithm 4.5.2X.) What are the degrees of the polynomials $U(x)$ and $V(x)$ that are computed by this extended algorithm? Prove that if $S$ is the field of rational numbers, and if $u(x) = x^m - 1$ and $v(x) = x^n - 1$, then the extended algorithm yields polynomials $U(x)$ and $V(x)$ having *integer* coefficients. Find $U(x)$ and $V(x)$ when $u(x) = x^{21} - 1$ and $v(x) = x^{13} - 1$.
- **4.** $[M30]$ Let $p$ be prime, and suppose that Euclid's algorithm applied to the polynomials $u(x)$ and $v(x)$ modulo $p$ yields a sequence of polynomials having respective degrees $m, n, n_1, \dots, n_t, -\infty$, where $m = \deg(u)$, $n = \deg(v)$, and $n_t \ge 0$. Assume that $m \ge n$. If $u(x)$ and $v(x)$ are monic polynomials, independently and uniformly distributed over all the $p^{m+n}$ pairs of monic polynomials having respective degrees $m$ and $n$, what are the average values of the three quantities $t$, $n_1 + \dots + n_t$, and $(n - n_1)n_1 + \dots + (n_{t-1} - n_t)n_t$, as functions of $m$, $n$, and $p$? (These three quantities are the fundamental factors in the running time of Euclid's algorithm applied to polynomials modulo $p$, assuming that division is done by Algorithm D.) [*Hint:* Show that $u(x) \bmod v(x)$ is uniformly distributed and independent of $v(x)$.]
- **5.** $[M22]$ What is the probability that $u(x)$ and $v(x)$ are relatively prime modulo $p$, if $u(x)$ and $v(x)$ are independently and uniformly distributed monic polynomials of degree $n$?
- **6.** $[M23]$ We have seen that Euclid's Algorithm 4.5.2A for integers can be directly adapted to an algorithm for the greatest common divisor of polynomials. Can the binary gcd algorithm, Algorithm 4.5.2B, be adapted in an analogous way to an algorithm that applies to polynomials?
- **7.** $[M10]$ What are the units in the domain of all polynomials over a unique factorization domain $S$?
- **8.** $[M22]$ Show that if a polynomial with integer coefficients is irreducible over the domain of integers, it is irreducible when considered as a polynomial over the field of rational numbers.

<!-- [Vol. 2 | Book Page 436 | PDF Page 448] -->

- **9.** $[M25]$ Let $u(x)$ and $v(x)$ be primitive polynomials over a unique factorization domain $S$. Prove that $u(x)$ and $v(x)$ are relatively prime if and only if there are polynomials $U(x)$ and $V(x)$ over $S$ such that $u(x)V(x) + U(x)v(x)$ is a polynomial of degree zero. [*Hint:* Extend Algorithm E, as Algorithm 4.5.2A is extended in exercise 3.]
- **10.** $[M28]$ Prove that the polynomials over a unique factorization domain form a unique factorization domain. [*Hint:* Use the result of exercise 9 to help show that there is at most one kind of factorization possible.]
- **11.** $[M22]$ What row names would have appeared in Table 1 if the sequence of degrees had been $9, 6, 5, 2, -\infty$ instead of $8, 6, 4, 2, 1, 0$?
- ► **12.** $[M24]$ Let $u_1(x), u_2(x), u_3(x), \dots$ be a sequence of polynomials obtained during a run of Algorithm C. "Sylvester's matrix" is the square matrix formed from rows $A_{n_2-1}$ through $A_0$ and $B_{n_1-1}$ through $B_0$ (in a notation analogous to that of Table 1). Show that if $u_1(x)$ and $u_2(x)$ have a common factor of positive degree, then the determinant of Sylvester's matrix is zero; conversely, given that $\deg(u_k) = 0$ for some $k$, show that the determinant of Sylvester's matrix is nonzero by deriving a formula for its absolute value in terms of $\ell(u_j)$ and $\deg(u_j)$, $1 \le j \le k$.
- **13.** $[M22]$ Show that the leading coefficient $\ell$ of the primitive part of $\gcd(u(x), v(x))$ enters into Algorithm C's polynomial sequence as shown in (28), when $\delta_1 = \delta_2 = \dots = \delta_{k-1} = 1$. What is the behavior for general $\delta_j$?
- **14.** $[M29]$ Let $r(x)$ be the pseudo-remainder when $u(x)$ is pseudo-divided by $v(x)$. If $\deg(u) \ge \deg(v) + 2$ and $\deg(v) \ge \deg(r) + 2$, show that $r(x)$ is a multiple of $\ell(v)$.
- **15.** $[M26]$ Prove Hadamard's inequality (25). [*Hint:* Consider the matrix $AA^T$.]
- ► **16.** $[M22]$ Let $f(x_1, \dots, x_n)$ be a multivariate polynomial that is not identically zero, and let $r(S_1, \dots, S_n)$ be the set of roots $(x_1, \dots, x_n)$ of $f(x_1, \dots, x_n) = 0$ such that $x_1 \in S_1, \dots, x_n \in S_n$. If the degree of $f$ is at most $d_j \le |S_j|$ in the variable $x_j$, prove that

$$|r(S_1, \dots, S_n)| \le |S_1| \dots |S_n| - \bigl(|S_1| - d_1\bigr) \dots \bigl(|S_n| - d_n\bigr).$$

Therefore the probability of finding a root at random, $|r(S_1, \dots, S_n)| / |S_1|\dots|S_n|$, approaches zero as the sets $S_j$ get bigger. [This inequality has many applications in the design of randomized algorithms, because it provides a good way to test whether a complicated sum of products of sums is identically zero without expanding out all the terms.]
- **17.** $[M32]$ (*P. M. Cohn's algorithm for division of string polynomials.*) Let $A$ be an *alphabet*, that is, a set of symbols. A *string* $\alpha$ on $A$ is a sequence of $n \ge 0$ symbols, $\alpha = a_1 \dots a_n$, where each $a_j$ is in $A$. The *length* of $\alpha$, denoted by $|\alpha|$, is the number $n$ of symbols. A *string polynomial* on $A$ is a finite sum $U = \sum_k r_k \alpha_k$, where each $r_k$ is a nonzero rational number and each $\alpha_k$ is a string on $A$; we assume that $\alpha_j \ne \alpha_k$ when $j \ne k$. The *degree* of $U$, $\deg(U)$, is defined to be $-\infty$ if $U = 0$ (that is, if the sum is empty), otherwise $\deg(U) = \max |\alpha_k|$. The sum and product of string polynomials are defined in an obvious manner; thus, $(\sum_j r_j \alpha_j)(\sum_k s_k \beta_k) = \sum_{j,k} r_j s_k \alpha_j \beta_k$, where the product of two strings is obtained by simply juxtaposing them, after which we collect like terms. For example, if $A = \{a, b\}$, $U = ab + ba - 2a - 2b$, and $V = a + b - 1$, then $\deg(U) = 2$, $\deg(V) = 1$, $V^2 = aa + ab + ba + bb - 2a - 2b + 1$, and $V^2 - U = aa + bb + 1$. Clearly $\deg(UV) = \deg(U) + \deg(V)$, and $\deg(U + V) \le \max(\deg(U), \deg(V))$, with equality in the latter formula if $\deg(U) \ne \deg(V)$. (String polynomials may be regarded as ordinary multivariate polynomials over the field of rational numbers, except that the variables are *not commutative* under multiplication. In the conventional language of

<!-- [Vol. 2 | Book Page 437 | PDF Page 449] -->

pure mathematics, the set of string polynomials with the operations defined here is the "free associative algebra" generated by $A$ over the rationals.)
  - **a)** Let $Q_1$, $Q_2$, $U$, and $V$ be string polynomials with $\deg(U) \ge \deg(V)$ and such that $\deg(Q_1 U - Q_2 V) < \deg(Q_1 U)$. Give an algorithm to find a string polynomial $Q$ such that $\deg(U - QV) < \deg(U)$. (Thus if we are given $U$ and $V$ such that $Q_1 U = Q_2 V + R$ and $\deg(R) < \deg(Q_1 U)$, for some $Q_1$ and $Q_2$, then there is a solution to these conditions with $Q_1 = 1$.)
  - **b)** Given that $U$ and $V$ are string polynomials with $\deg(V) > \deg(Q_1 U - Q_2 V)$ for some $Q_1$ and $Q_2$, show that the result of (a) can be improved to find a quotient $Q$ such that $U = QV + R$, $\deg(R) < \deg(V)$. (This is the analog of (1) for string polynomials; part (a) showed that we can make $\deg(R) < \deg(U)$, under weaker hypotheses.)
  - **c)** A *homogeneous polynomial* is one whose terms all have the same degree (length). If $U_1$, $U_2$, $V_1$, $V_2$ are homogeneous string polynomials with $U_1 V_1 = U_2 V_2$ and $\deg(V_1) \ge \deg(V_2)$, show that there is a homogeneous string polynomial $U$ such that $U_2 = U_1 U$ and $V_1 = U V_2$.
  - **d)** Given that $U$ and $V$ are homogeneous string polynomials with $UV = VU$, prove that there is a homogeneous string polynomial $W$ such that $U = rW^m$, $V = sW^n$ for some integers $m$, $n$ and rational numbers $r$, $s$. Give an algorithm to compute such a $W$ having the largest possible degree. (This algorithm is of interest, for example, when $U = \alpha$ and $V = \beta$ are strings satisfying $\alpha\beta = \beta\alpha$; then $W$ is simply a string $\gamma$. When $U = x^m$ and $V = x^n$, the solution of largest degree is the string $W = x^{\gcd(m,n)}$, so this algorithm includes a gcd algorithm for integers as a special case.)
- ► **18.** $[M24]$ (*Euclidean algorithm for string polynomials.*) Let $V_1$ and $V_2$ be string polynomials, not both zero, having a *common left multiple*. (This means that there exist string polynomials $U_1$ and $U_2$, not both zero, such that $U_1 V_1 = U_2 V_2$.) The purpose of this exercise is to find an algorithm to compute their *greatest common right divisor* $\operatorname{gcrd}(V_1, V_2)$ and their *least common left multiple* $\operatorname{lclm}(V_1, V_2)$. The latter quantities are defined as follows: $\operatorname{gcrd}(V_1, V_2)$ is a common right divisor of $V_1$ and $V_2$ (that is, $V_1 = W_1 \operatorname{gcrd}(V_1, V_2)$ and $V_2 = W_2 \operatorname{gcrd}(V_1, V_2)$ for some $W_1$ and $W_2$), and any common right divisor of $V_1$ and $V_2$ is a right divisor of $\operatorname{gcrd}(V_1, V_2)$; $\operatorname{lclm}(V_1, V_2) = Z_1 V_1 = Z_2 V_2$ for some $Z_1$ and $Z_2$, and any common left multiple of $V_1$ and $V_2$ is a left multiple of $\operatorname{lclm}(V_1, V_2)$.

For example, let $U_1 = abbbab + abbab - bbab + ab - 1$, $V_1 = babab + abab + ab - b$; $U_2 = abb + ab - b$, $V_2 = babbabab + bababab + babab + abab - babb - 1$. Then we have $U_1 V_1 = U_2 V_2 = abbbabbabab + abbabbabab + abbbababab + abbababab - bbabbabab + abbbabab - bbababab + 2abbabab - abbbabb + ababab - abbabb - bbabab - babab + bbabb - abb - ab + b$. For these string polynomials it can be shown that $\operatorname{gcrd}(V_1, V_2) = ab + 1$, and $\operatorname{lclm}(V_1, V_2) = U_1 V_1$.

The division algorithm of exercise 17 may be restated thus: If $V_1$ and $V_2$ are string polynomials, with $V_2 \ne 0$, and if $U_1 \ne 0$ and $U_2$ satisfy the equation $U_1 V_1 = U_2 V_2$, then there exist string polynomials $Q$ and $R$ such that

$$V_1 = QV_2 + R, \qquad \text{where } \deg(R) < \deg(V_2).$$

It follows readily that $Q$ and $R$ are uniquely determined; they do not depend on the given $U_1$ and $U_2$. Furthermore the result is right-left symmetric, in the sense that

$$U_2 = U_1 Q + R', \qquad \text{where } \deg(R') = \deg(U_1) - \deg(V_2) + \deg(R) < \deg(U_1).$$

<!-- [Vol. 2 | Book Page 438 | PDF Page 450] -->

Show that this division algorithm can be extended to an algorithm that computes $\operatorname{lclm}(V_1, V_2)$ and $\operatorname{gcrd}(V_1, V_2)$; in fact, the extended algorithm finds string polynomials $Z_1$ and $Z_2$ such that $Z_1 V_1 + Z_2 V_2 = \operatorname{gcrd}(V_1, V_2)$. [*Hint:* Use auxiliary variables $u_1, u_2, v_1, v_2, w_1, w_2, w'_1, w'_2, z_1, z_2, z'_1, z'_2$, whose values are string polynomials; start by setting $u_1 \leftarrow U_1$, $u_2 \leftarrow U_2$, $v_1 \leftarrow V_1$, $v_2 \leftarrow V_2$, and throughout the algorithm maintain the conditions

$$\begin{aligned}
U_1 w_1 + U_2 w_2 &= u_1, & z_1 V_1 + z_2 V_2 &= v_1, \\
U_1 w'_1 + U_2 w'_2 &= u_2, & z'_1 V_1 + z'_2 V_2 &= v_2, \\
u_1 z_1 - u_2 z'_1 &= (-1)^n U_1, \qquad & w_1 v_1 - w'_1 v_2 &= (-1)^n V_1, \\
-u_1 z_2 + u_2 z'_2 &= (-1)^n U_2, \qquad & -w_2 v_1 + w'_2 v_2 &= (-1)^n V_2
\end{aligned}$$

at the $n$th iteration. This might be regarded as the "ultimate" extension of Euclid's algorithm.]
- **19.** $[M39]$ (*Common divisors of square matrices.*) Exercise 18 shows that the concept of greatest common right divisor can be meaningful when multiplication is not commutative. Prove that any two $n \times n$ matrices $A$ and $B$ of integers have a greatest common right matrix divisor $D$. [*Suggestion:* Design an algorithm whose inputs are $A$ and $B$, and whose outputs are integer matrices $D$, $P$, $Q$, $X$, $Y$, where $A = PD$, $B = QD$, and $D = XA + YB$.] Find a greatest common right divisor of the matrices $\bigl(\begin{smallmatrix} 1 & 2 \\ 3 & 4 \end{smallmatrix}\bigr)$ and $\bigl(\begin{smallmatrix} 4 & 3 \\ 2 & 1 \end{smallmatrix}\bigr)$.
- **20.** $[M40]$ Investigate the accuracy of Euclid's algorithm: What can be said about calculation of the greatest common divisor of polynomials whose coefficients are floating point numbers?
- **21.** $[M25]$ Prove that the computation time required by Algorithm C to compute the gcd of two $n$th degree polynomials over the integers is $O\bigl(n^4(\log Nn)^2\bigr)$, if the coefficients of the given polynomials are bounded by $N$ in absolute value.
- **22.** $[M23]$ Prove Sturm's theorem. [*Hint:* Some sign sequences are impossible.]
- **23.** $[M22]$ Prove that if $u(x)$ in (29) has $\deg(u)$ real roots, then we have $\deg(u_{j+1}) = \deg(u_j) - 1$ for $0 \le j \le k$.
- **24.** $[M21]$ Show that (19) simplifies to (20) and (23) simplifies to (24).
- **25.** $[M24]$ (W. S. Brown.) Prove that all the polynomials $u_j(x)$ in (16) for $j \ge 3$ are multiples of $\gcd\bigl(\ell(u), \ell(v)\bigr)$, and explain how to improve Algorithm C accordingly.
- ► **26.** $[M26]$ The purpose of this exercise is to give an analog for polynomials of the fact that continued fractions with positive integer entries give the best approximations to real numbers (exercise 4.5.3–42).

Let $u(x)$ and $v(x)$ be polynomials over a field, with $\deg(u) > \deg(v)$, and let $a_1(x), a_2(x), \dots$ be the quotient polynomials when Euclid's algorithm is applied to $u(x)$ and $v(x)$. For example, the sequence of quotients in (5) and (6) is $9x^2 + 7$, $5x^2 + 5$, $6x^3 + 5x^2 + 6x + 5$, $9x + 12$. We wish to show that the convergents $p_n(x)/q_n(x)$ of the continued fraction $/\!/a_1(x), a_2(x), \dots/\!/$ are the "best approximations" of low degree to the rational function $v(x)/u(x)$, where we have $p_n(x) = K_{n-1}\bigl(a_2(x), \dots, a_n(x)\bigr)$ and $q_n(x) = K_n\bigl(a_1(x), \dots, a_n(x)\bigr)$ in terms of the continuant polynomials of Eq. 4.5.3–(4). By convention, we let $p_0(x) = q_{-1}(x) = 0$, $p_{-1}(x) = q_0(x) = 1$.

Prove that if $p(x)$ and $q(x)$ are polynomials such that $\deg(q) < \deg(q_n)$ and $\deg(pu - qv) \le \deg(p_{n-1}u - q_{n-1}v)$, for some $n \ge 1$, then $p(x) = c p_{n-1}(x)$ and $q(x) = c q_{n-1}(x)$ for some constant $c$. In particular, each $q_n(x)$ is a "record-breaking" polynomial in the sense that no nonzero polynomial $q(x)$ of smaller degree can make

<!-- [Vol. 2 | Book Page 439 | PDF Page 451] -->

the quantity $p(x)u(x) - q(x)v(x)$, for any polynomial $p(x)$, achieve a degree as small as $p_n(x)u(x) - q_n(x)v(x)$.
- **27.** $[M23]$ Suggest a way to speed up the division of $u(x)$ by $v(x)$ when we know in advance that the remainder will be zero.
