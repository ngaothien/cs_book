<!-- [Vol. 1 | Book Page 39 | PDF Page 55] -->

### 1.2.4. Integer Functions and Elementary Number Theory

If $x$ is any real number, we write

- $\lfloor x \rfloor =$ the greatest integer less than or equal to $x$ (the *floor* of $x$);
- $\lceil x \rceil =$ the least integer greater than or equal to $x$ (the *ceiling* of $x$).

The notation $[x]$ was often used before 1970 for one or the other of these functions, usually the former; but the notations above, introduced by K. E. Iverson in the 1960s, are more useful, because both $\lfloor x \rfloor$ and $\lceil x \rceil$ occur about equally often in practice. The function $\lfloor x \rfloor$ is sometimes called the *entier* function, from the French word for "integer."

The following formulas and examples are easily verified:

$$\lfloor \sqrt{2} \rfloor = 1, \quad \lceil \sqrt{2} \rceil = 2, \quad \bigl\lfloor +\tfrac{1}{2} \bigr\rfloor = 0, \quad \bigl\lceil -\tfrac{1}{2} \bigr\rceil = 0, \quad \bigl\lfloor -\tfrac{1}{2} \bigr\rfloor = -1 \text{ (\emph{not} zero!)};$$

$$\begin{aligned}
\lceil x \rceil &= \lfloor x \rfloor &&\text{if and only if } x \text{ is an integer,} \\
\lceil x \rceil &= \lfloor x \rfloor + 1 &&\text{if and only if } x \text{ is not an integer;}
\end{aligned}$$

$$\lfloor -x \rfloor = -\lceil x \rceil; \qquad x - 1 < \lfloor x \rfloor \le x \le \lceil x \rceil < x + 1.$$

Exercises at the end of this section list other important formulas involving the floor and ceiling operations.

If $x$ and $y$ are any real numbers, we define the following binary operation:

$$x \bmod y = x - y\lfloor x/y \rfloor, \quad \text{if } y \ne 0; \qquad x \bmod 0 = x. \tag{1}$$

From this definition we can see that, when $y \ne 0$,

$$0 \le \frac{x}{y} - \biggl\lfloor \frac{x}{y} \biggr\rfloor = \frac{x \bmod y}{y} < 1. \tag{2}$$

Consequently

- a) if $y > 0$, then $0 \le x \bmod y < y$;
- b) if $y < 0$, then $0 \ge x \bmod y > y$;

<!-- [Vol. 1 | Book Page 40 | PDF Page 56] -->

- c) the quantity $x - (x \bmod y)$ is an integral multiple of $y$.

We call $x \bmod y$ the *remainder* when $x$ is divided by $y$; similarly, we call $\lfloor x/y \rfloor$ the *quotient*.

When $x$ and $y$ are integers, "$\bmod$" is therefore a familiar operation:

$$5 \bmod 3 = 2, \qquad 18 \bmod 3 = 0, \qquad -2 \bmod 3 = 1. \tag{3}$$

We have $x \bmod y = 0$ if and only if $x$ is a multiple of $y$, that is, if and only if $x$ is divisible by $y$. The notation $y \backslash x$, read "$y$ divides $x$," means that $y$ is a positive integer and $x \bmod y = 0$.

The "$\bmod$" operation is useful also when $x$ and $y$ take arbitrary real values. For example, with trigonometric functions we can write

$$\tan x = \tan(x \bmod \pi).$$

The quantity $x \bmod 1$ is the *fractional part* of $x$; we have, by Eq. $(1)$,

$$x = \lfloor x \rfloor + (x \bmod 1). \tag{4}$$

Writers on number theory often use the abbreviation "$\bmod$" in a different but closely related sense. We will use the following form to express the number-theoretical concept of *congruence*: The statement

$$x \equiv y \pmod z \tag{5}$$

means that $x \bmod z = y \bmod z$; it is the same as saying that $x - y$ is an integral multiple of $z$. Expression $(5)$ is read, "$x$ is congruent to $y$ modulo $z$."

Let's turn now to the basic elementary properties of congruences that will be used in the number-theoretical arguments of this book. All variables in the following formulas are assumed to be integers. Two integers $x$ and $y$ are said to be *relatively prime* if they have no common factor, that is, if their greatest common divisor is $1$; in such a case we write $x \perp y$. The concept of relatively prime integers is a familiar one, since it is customary to say that a fraction is in "lowest terms" when the numerator is relatively prime to the denominator.

**Law A.** If $a \equiv b$ and $x \equiv y$, then $a \pm x \equiv b \pm y$ and $ax \equiv by \pmod m$.

**Law B.** If $ax \equiv by$ and $a \equiv b$, and if $a \perp m$, then $x \equiv y \pmod m$.

**Law C.** $a \equiv b \pmod m$ if and only if $an \equiv bn \pmod{mn}$, when $n \ne 0$.

**Law D.** If $r \perp s$, then $a \equiv b \pmod{rs}$ if and only if $a \equiv b \pmod r$ and $a \equiv b \pmod s$.

Law A states that we can do addition, subtraction, and multiplication modulo $m$ just as we do ordinary addition, subtraction, and multiplication. Law B considers the operation of division and shows that, when the divisor is relatively prime to the modulus, we can also divide out common factors. Laws C and D consider what happens when the modulus is changed. These laws are proved in the exercises below.

The following important theorem is a consequence of Laws A and B.

<!-- [Vol. 1 | Book Page 41 | PDF Page 57] -->

**Theorem F** (*Fermat's theorem*, 1640). *If $p$ is a prime number, then $a^p \equiv a \pmod p$ for all integers $a$.*

*Proof.* If $a$ is a multiple of $p$, obviously $a^p \equiv 0 \equiv a \pmod p$. So we need only consider the case $a \bmod p \ne 0$. Since $p$ is a prime number, this means that $a \perp p$. Consider the numbers

$$0 \bmod p, \quad a \bmod p, \quad 2a \bmod p, \quad \dots, \quad (p - 1)a \bmod p. \tag{6}$$

These $p$ numbers are all *distinct*, for if $ax \bmod p = ay \bmod p$, then by definition $(5)$ $ax \equiv ay \pmod p$; hence by Law B, $x \equiv y \pmod p$.

Since $(6)$ gives $p$ distinct numbers, all nonnegative and less than $p$, we see that the first number is zero and the rest are the integers $1, 2, \dots, p - 1$ in some order. Therefore by Law A,

$$(a)(2a)\dots((p - 1)a) \equiv 1 \cdot 2 \dots (p - 1) \pmod p. \tag{7}$$

Multiplying each side of this congruence by $a$, we obtain

$$a^p \bigl(1 \cdot 2 \dots (p - 1)\bigr) \equiv a \bigl(1 \cdot 2 \dots (p - 1)\bigr) \pmod p; \tag{8}$$

and this proves the theorem, since each of the factors $1, 2, \dots, p - 1$ is relatively prime to $p$ and can be canceled by Law B. $\blacksquare$

### EXERCISES

**1.** $[00]$ What are $\lfloor 1.1 \rfloor$, $\lfloor -1.1 \rfloor$, $\lceil -1.1 \rceil$, $\lfloor 0.99999 \rfloor$, and $\lfloor \lg 35 \rfloor$?

**► 2.** $[01]$ What is $\lceil \lfloor x \rfloor \rceil$?

**3.** $[M10]$ Let $n$ be an integer, and let $x$ be a real number. Prove that
- a) $\lfloor x \rfloor < n$ if and only if $x < n$;
- b) $n \le \lfloor x \rfloor$ if and only if $n \le x$;
- c) $\lceil x \rceil \le n$ if and only if $x \le n$;
- d) $n < \lceil x \rceil$ if and only if $n < x$;
- e) $\lfloor x \rfloor = n$ if and only if $x - 1 < n \le x$, and if and only if $n \le x < n + 1$;
- f) $\lceil x \rceil = n$ if and only if $x \le n < x + 1$, and if and only if $n - 1 < x \le n$.

[These formulas are the most important tools for proving facts about $\lfloor x \rfloor$ and $\lceil x \rceil$.]

**► 4.** $[M10]$ Using the previous exercise, prove that $\lfloor -x \rfloor = -\lceil x \rceil$.

**5.** $[16]$ Given that $x$ is a positive real number, state a simple formula that expresses $x$ *rounded to the nearest integer*. The desired rounding rule is to produce $\lfloor x \rfloor$ when $x \bmod 1 < \frac{1}{2}$, and to produce $\lceil x \rceil$ when $x \bmod 1 \ge \frac{1}{2}$. Your answer should be a single formula that covers both cases. Discuss the rounding that would be obtained by your formula when $x$ is negative.

**► 6.** $[20]$ Which of the following equations are true for all positive real numbers $x$? (a) $\lfloor \sqrt{\lfloor x \rfloor} \rfloor = \lfloor \sqrt{x} \rfloor$; (b) $\lceil \sqrt{\lceil x \rceil} \rceil = \lceil \sqrt{x} \rceil$; (c) $\lceil \sqrt{\lfloor x \rfloor} \rceil = \lceil \sqrt{x} \rceil$.

**7.** $[M15]$ Show that $\lfloor x \rfloor + \lfloor y \rfloor \le \lfloor x + y \rfloor$ and that equality holds if and only if $x \bmod 1 + y \bmod 1 < 1$. Does a similar formula hold for ceilings?

**8.** $[00]$ What are $100 \bmod 3$, $100 \bmod 7$, $-100 \bmod 7$, $-100 \bmod 0$?

**9.** $[05]$ What are $5 \bmod -3$, $18 \bmod -3$, $-2 \bmod -3$?

**► 10.** $[10]$ What are $1.1 \bmod 1$, $0.11 \bmod .1$, $0.11 \bmod -.1$?

**11.** $[00]$ What does "$x \equiv y \pmod 0$" mean by our conventions?

<!-- [Vol. 1 | Book Page 42 | PDF Page 58] -->

**12.** $[00]$ What integers are relatively prime to $1$?

**13.** $[M00]$ By convention, we say that the greatest common divisor of $0$ and $n$ is $|n|$. What integers are relatively prime to $0$?

**► 14.** $[12]$ If $x \bmod 3 = 2$ and $x \bmod 5 = 3$, what is $x \bmod 15$?

**15.** $[10]$ Prove that $z(x \bmod y) = (zx) \bmod (zy)$. [Law C is an immediate consequence of this distributive law.]

**16.** $[M10]$ Assume that $y > 0$. Show that if $(x - z)/y$ is an integer and if $0 \le z < y$, then $z = x \bmod y$.

**17.** $[M15]$ Prove Law A directly from the definition of congruence, and also prove half of Law D: If $a \equiv b \pmod{rs}$, then $a \equiv b \pmod r$ and $a \equiv b \pmod s$. (Here $r$ and $s$ are arbitrary integers.)

**18.** $[M15]$ Using Law B, prove the other half of Law D: If $a \equiv b \pmod r$ and $a \equiv b \pmod s$, then $a \equiv b \pmod{rs}$, provided that $r \perp s$.

**► 19.** $[M10]$ (*Law of inverses.*) If $n \perp m$, there is an integer $n'$ such that $nn' \equiv 1 \pmod m$. Prove this, using the extension of Euclid's algorithm (Algorithm 1.2.1E).

**20.** $[M15]$ Use the law of inverses and Law A to prove Law B.

**21.** $[M22]$ (*Fundamental theorem of arithmetic.*) Use Law B and exercise 1.2.1–5 to prove that every integer $n > 1$ has a *unique* representation as a product of primes (except for the order of the factors. In other words, show that there is exactly one way to write $n = p_1 p_2 \dots p_k$, where each $p_j$ is prime and $p_1 \le p_2 \le \dots \le p_k$.

**► 22.** $[M10]$ Give an example to show that Law B is not always true if $a$ is not relatively prime to $m$.

**23.** $[M10]$ Give an example to show that Law D is not always true if $r$ is not relatively prime to $s$.

**► 24.** $[M20]$ To what extent can Laws A, B, C, and D be generalized to apply to arbitrary real numbers instead of integers?

**25.** $[M02]$ Show that, according to Theorem F, $a^{p-1} \bmod p = [a \text{ is not a multiple of } p]$, whenever $p$ is a prime number.

**26.** $[M15]$ Let $p$ be an odd prime number, let $a$ be any integer, and let $b = a^{(p-1)/2}$. Show that $b \bmod p$ is either $0$ or $1$ or $p - 1$. [*Hint:* Consider $(b + 1)(b - 1)$.]

**27.** $[M15]$ Given that $n$ is a positive integer, let $\varphi(n)$ be the number of values among $\{0, 1, \dots, n - 1\}$ that are relatively prime to $n$. Thus $\varphi(1) = 1$, $\varphi(2) = 1$, $\varphi(3) = 2$, $\varphi(4) = 2$, etc. Show that $\varphi(p) = p - 1$ if $p$ is a prime number; and evaluate $\varphi(p^e)$, when $e$ is a positive integer.

**► 28.** $[M25]$ Show that the method used to prove Theorem F can be used to prove the following extension, called *Euler's theorem*: $a^{\varphi(m)} \equiv 1 \pmod m$, for *any* positive integer $m$, when $a \perp m$. (In particular, the number $n'$ in exercise 19 may be taken to be $n^{\varphi(m)-1} \bmod m$.)

**29.** $[M22]$ A function $f(n)$ of positive integers $n$ is called *multiplicative* if $f(rs) = f(r)f(s)$ whenever $r \perp s$. Show that each of the following functions is multiplicative: (a) $f(n) = n^c$, where $c$ is any constant; (b) $f(n) = [n \text{ is not divisible by } k^2 \text{ for any integer } k > 1]$; (c) $f(n) = c^k$, where $k$ is the number of distinct primes that divide $n$; (d) the product of any two multiplicative functions.

<!-- [Vol. 1 | Book Page 43 | PDF Page 59] -->

**30.** $[M30]$ Prove that the function $\varphi(n)$ of exercise 27 is multiplicative. Using this fact, evaluate $\varphi(1000000)$, and give a method for evaluating $\varphi(n)$ in a simple way once $n$ has been factored into primes.

**31.** $[M22]$ Prove that if $f(n)$ is multiplicative, so is $g(n) = \sum_{d \backslash n} f(d)$.

**32.** $[M18]$ Prove the double-summation identity

$$\sum_{d \backslash n} \sum_{c \backslash d} f(c, d) = \sum_{c \backslash n} \sum_{d \backslash (n/c)} f(c, cd),$$

for any function $f(x, y)$.

**33.** $[M18]$ Given that $m$ and $n$ are integers, evaluate (a) $\lfloor \frac{1}{2}(n + m) \rfloor + \lfloor \frac{1}{2}(n - m + 1) \rfloor$; (b) $\lceil \frac{1}{2}(n + m) \rceil + \lceil \frac{1}{2}(n - m + 1) \rceil$. (The special case $m = 0$ is worth noting.)

**► 34.** $[M21]$ What conditions on the real number $b > 1$ are necessary and sufficient to guarantee that $\lfloor \log_b x \rfloor = \lfloor \log_b \lfloor x \rfloor \rfloor$ for all real $x \ge 1$?

**► 35.** $[M20]$ Given that $m$ and $n$ are integers and $n > 0$, prove that

$$\lfloor (x + m)/n \rfloor = \lfloor (\lfloor x \rfloor + m)/n \rfloor$$

for all real $x$. (When $m = 0$, we have an important special case.) Does an analogous result hold for the ceiling function?

**36.** $[M23]$ Prove that $\sum_{k=1}^n \lfloor k/2 \rfloor = \lfloor n^2/4 \rfloor$; also evaluate $\sum_{k=1}^n \lceil k/2 \rceil$.

**► 37.** $[M30]$ Let $m$ and $n$ be integers, $n > 0$. Show that

$$\sum_{0 \le k < n} \biggl\lfloor \frac{mk + x}{n} \biggr\rfloor = \frac{(m - 1)(n - 1)}{2} + \frac{d - 1}{2} + d\lfloor x/d \rfloor,$$

where $d$ is the greatest common divisor of $m$ and $n$, and $x$ is any real number.

**38.** $[M26]$ (E. Busche, 1909.) Prove that, for all real $x$ and $y$ with $y > 0$,

$$\sum_{0 \le k < y} \biggl\lfloor x + \frac{k}{y} \biggr\rfloor = \bigl\lfloor xy + \lfloor x + 1 \rfloor (\lceil y \rceil - y) \bigr\rfloor.$$

In particular, when $y$ is a positive integer $n$, we have the important formula

$$\lfloor x \rfloor + \biggl\lfloor x + \frac{1}{n} \biggr\rfloor + \dots + \biggl\lfloor x + \frac{n - 1}{n} \biggr\rfloor = \lfloor nx \rfloor.$$

**39.** $[HM35]$ A function $f$ for which $f(x) + f(x + \frac{1}{n}) + \dots + f(x + \frac{n-1}{n}) = f(nx)$, whenever $n$ is a positive integer, is called a *replicative function*. The previous exercise establishes the fact that $\lfloor x \rfloor$ is replicative. Show that the following functions are replicative:
- a) $f(x) = x - \frac{1}{2}$;
- b) $f(x) = [x \text{ is an integer}]$;
- c) $f(x) = [x \text{ is a positive integer}]$;
- d) $f(x) = [\text{there exists a rational number } r \text{ and an integer } m \text{ such that } x = r\pi + m]$;
- e) three other functions like the one in (d), with $r$ and/or $m$ restricted to positive values;
- f) $f(x) = \log|2 \sin \pi x|$, if the value $f(x) = -\infty$ is allowed;
- g) the sum of any two replicative functions;
- h) a constant multiple of a replicative function;
- i) the function $g(x) = f(x - \lfloor x \rfloor)$, where $f(x)$ is replicative.

<!-- [Vol. 1 | Book Page 44 | PDF Page 60] -->

**40.** $[HM46]$ Study the class of replicative functions; determine all replicative functions of a special type. For example, is the function in (a) of exercise 39 the only continuous replicative function? It may be interesting to study also the more general class of functions for which

$$f(x) + f\biggl(x + \frac{1}{n}\biggr) + \dots + f\biggl(x + \frac{n - 1}{n}\biggr) = a_n f(nx) + b_n.$$

Here $a_n$ and $b_n$ are numbers that depend on $n$ but not on $x$. Derivatives and (if $b_n = 0$) integrals of these functions are of the same type. If we require that $b_n = 0$, we have, for example, the Bernoulli polynomials, the trigonometric functions $\cot \pi x$ and $\csc^2 \pi x$, as well as Hurwitz's generalized zeta function $\zeta(s, x) = \sum_{k \ge 0} 1/(k + x)^s$ for fixed $s$. With $b_n \ne 0$ we have still other well-known functions, such as the psi function.

**41.** $[M23]$ Let $a_1, a_2, a_3, \dots$ be the sequence $1, 2, 2, 3, 3, 3, 4, 4, 4, 4, \dots$; find an expression for $a_n$ in terms of $n$, using the floor and/or ceiling function.

**42.** $[M24]$ (a) Prove that

$$\sum_{k=1}^n a_k = na_n - \sum_{k=1}^{n-1} k(a_{k+1} - a_k), \qquad \text{if } n > 0.$$

(b) The preceding formula is useful for evaluating certain sums involving the floor function. Prove that, if $b$ is an integer $\ge 2$,

$$\sum_{k=1}^n \lfloor \log_b k \rfloor = (n + 1)\lfloor \log_b n \rfloor - (b^{\lfloor \log_b n \rfloor + 1} - b)/(b - 1).$$

**43.** $[M23]$ Evaluate $\sum_{k=1}^n \lfloor \sqrt{k} \rfloor$.

**44.** $[M24]$ Show that $\sum_{k \ge 0} \sum_{1 \le j < b} \lfloor (n + jb^k)/b^{k+1} \rfloor = n$, if $b$ and $n$ are integers, $n \ge 0$, and $b \ge 2$. What is the value of this sum when $n < 0$?

**► 45.** $[M28]$ The result of exercise 37 is somewhat surprising, since it implies that

$$\sum_{0 \le k < n} \biggl\lfloor \frac{mk + x}{n} \biggr\rfloor = \sum_{0 \le k < m} \biggl\lfloor \frac{nk + x}{m} \biggr\rfloor.$$

This "reciprocity relationship" is one of many similar formulas (see Section 3.3.3). Show that for any function $f$, we have

$$\sum_{0 \le j < n} f\biggl(\biggl\lfloor \frac{mj}{n} \biggr\rfloor\biggr) = \sum_{0 \le r < m} \biggl\lceil \frac{rn}{m} \biggr\rceil \bigl(f(r - 1) - f(r)\bigr) + nf(m - 1).$$

In particular, prove that

$$\sum_{0 \le j < n} \binom{\lfloor mj/n \rfloor + 1}{k} + \sum_{0 \le j < m} \biggl\lceil \frac{jn}{m} \biggr\rceil \binom{j}{k - 1} = n \binom{m}{k}.$$

[*Hint:* Consider the change of variable $r = \lfloor mj/n \rfloor$. Binomial coefficients $\binom{m}{k}$ are discussed in Section 1.2.6.]

**46.** $[M29]$ (*General reciprocity law.*) Extend the formula of exercise 45 to obtain an expression for $\sum_{0 \le j < \alpha n} f(\lfloor mj/n \rfloor)$, where $\alpha$ is *any* positive real number.

<!-- [Vol. 1 | Book Page 45 | PDF Page 61] -->

**► 47.** $[M31]$ When $p$ is an odd prime number, the *Legendre symbol* $\bigl(\frac{q}{p}\bigr)$ is defined to be $+1$, $0$, or $-1$, depending on whether $q^{(p-1)/2} \bmod p$ is $1$, $0$, or $p - 1$. (Exercise 26 proves that these are the only possible values.)

- a) Given that $q$ is not a multiple of $p$, show that the numbers

$$(-1)^{\lfloor 2kq/p \rfloor}(2kq \bmod p), \qquad 0 < k < p/2,$$

are congruent in some order to the numbers $2, 4, \dots, p - 1 \pmod p$. Hence $\bigl(\frac{q}{p}\bigr) = (-1)^\sigma$ where $\sigma = \sum_{0 \le k < p/2} \lfloor 2kq/p \rfloor$.
- b) Use the result of (a) to calculate $\bigl(\frac{2}{p}\bigr)$.
- c) Given that $q$ is odd, show that $\sum_{0 \le k < p/2} \lfloor 2kq/p \rfloor \equiv \sum_{0 \le k < p/2} \lfloor kq/p \rfloor \pmod 2$. [*Hint:* Consider the quantity $\lfloor (p - 1 - 2k)q/p \rfloor$.]
- d) Use the general reciprocity formula of exercise 46 to obtain the *law of quadratic reciprocity*, $\bigl(\frac{q}{p}\bigr)\bigl(\frac{p}{q}\bigr) = (-1)^{(p-1)(q-1)/4}$, given that $p$ and $q$ are distinct odd primes.

**48.** $[M26]$ Prove or disprove the following identities, for integers $m$ and $n$:

$$\text{(a)} \ \biggl\lfloor \frac{m + n - 1}{n} \biggr\rfloor = \biggl\lceil \frac{m}{n} \biggr\rceil; \qquad \text{(b)} \ \biggl\lfloor \frac{n + 2 - \lfloor n/25 \rfloor}{3} \biggr\rfloor = \biggl\lfloor \frac{8n + 24}{25} \biggr\rfloor.$$

**49.** $[M30]$ Suppose the function $f(x)$ satisfies the two laws (i) $f(x + 1) = f(x) + 1$; (ii) $f(x) = f(f(nx)/n)$ for all positive integers $n$. Prove that either $f(x) = \lfloor x \rfloor$ for all rational $x$, or $f(x) = \lceil x \rceil$ for all rational $x$.

