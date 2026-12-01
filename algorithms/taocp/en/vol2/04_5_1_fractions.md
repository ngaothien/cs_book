<!-- [Vol. 2 | Book Page 330 | PDF Page 342] -->

# 4.5. RATIONAL ARITHMETIC

IT IS OFTEN IMPORTANT to know that the answer to some numerical problem is exactly $1/3$, not a floating point number that gets printed as "$0.333333574$". If arithmetic is done on fractions instead of on approximations to fractions, many computations can be done entirely *without any accumulated rounding errors*. This results in a comfortable feeling of security that is often lacking when floating point calculations have been made, and it means that the accuracy of the calculation cannot be improved upon.

## 4.5.1. Fractions

When fractional arithmetic is desired, the numbers can be represented as pairs of integers, $(u/u')$, where $u$ and $u'$ are relatively prime to each other and $u' > 0$. The number zero is represented as $(0/1)$. In this form, $(u/u') = (v/v')$ if and only if $u = v$ and $u' = v'$.

Multiplication of fractions is, of course, easy; to form $(u/u') \times (v/v') = (w/w')$, we can simply compute $uv$ and $u'v'$. The two products $uv$ and $u'v'$ might not be relatively prime, but if $d = \gcd(uv, u'v')$, the desired answer is $w = uv/d$, $w' = u'v'/d$. (See exercise 2.) Efficient algorithms to compute the greatest common divisor are discussed in Section 4.5.2.

Another way to perform the multiplication is to find $d_1 = \gcd(u, v')$ and $d_2 = \gcd(u', v)$; then the answer is $w = (u/d_1)(v/d_2)$, $w' = (u'/d_2)(v'/d_1)$. (See exercise 3.) This method requires two gcd calculations, but it is not really slower than the former method; the gcd process involves a number of iterations that is essentially proportional to the logarithm of its inputs, so the total number of iterations needed to evaluate both $d_1$ and $d_2$ is essentially the same as the number of iterations during the single calculation of $d$. Furthermore, each iteration in the evaluation of $d_1$ and $d_2$ is potentially faster, because comparatively small numbers are being examined. If $u$, $u'$, $v$, and $v'$ are single-precision quantities, this method has the advantage that no double-precision numbers appear in the calculation unless it is impossible to represent both of the answers $w$ and $w'$ in single-precision form.

Division may be done in a similar manner; see exercise 4.

Addition and subtraction are slightly more complicated. The obvious procedure is to set $(u/u') \pm (v/v') = \bigl((uv' \pm u'v)/u'v'\bigr)$ and then to reduce this fraction to lowest terms by calculating $d = \gcd(uv' \pm u'v, u'v')$, as in the first multiplication method. But again it is possible to avoid working with such large numbers, if we start by calculating $d_1 = \gcd(u', v')$. If $d_1 = 1$, then the desired numerator and denominator are $w = uv' \pm u'v$ and $w' = u'v'$. (According to Theorem 4.5.2D, $d_1$ will be $1$ about $61$ percent of the time, if the denominators $u'$ and $v'$ are randomly distributed, so it is wise to single out this case.) If $d_1 > 1$, then let $t = u(v'/d_1) \pm v(u'/d_1)$ and calculate $d_2 = \gcd(t, d_1)$; finally the answer is $w = t/d_2$, $w' = (u'/d_1)(v'/d_2)$. (Exercise 6 proves that these values of $w$ and $w'$ are relatively prime to each other.) If single-precision numbers are being used, this method requires only single-precision operations, except that

<!-- [Vol. 2 | Book Page 331 | PDF Page 343] -->

$t$ may be a double-precision number or slightly larger (see exercise 7); since $\gcd(t, d_1) = \gcd(t \bmod d_1, d_1)$, the calculation of $d_2$ does not require double precision.

For example, to compute $(7/66) + (17/12)$, we form $d_1 = \gcd(66, 12) = 6$; then $t = 7 \cdot 2 + 17 \cdot 11 = 201$, and $d_2 = \gcd(201, 6) = 3$, so the answer is

$$
\frac{201}{3} \bigg/ \left(\frac{66}{6} \cdot \frac{12}{3}\right) = 67/44.
$$

To help check out subroutines for rational arithmetic, inversion of matrices with known inverses (like Cauchy matrices, exercise 1.2.3–41) is suggested.

Experience with fractional calculations shows that in many cases the numbers grow to be quite large. So if $u$ and $u'$ are intended to be single-precision numbers for each fraction $(u/u')$, it is important to include tests for overflow in each of the addition, subtraction, multiplication, and division subroutines. For numerical problems in which perfect accuracy is important, a set of subroutines for fractional arithmetic with *arbitrary* precision allowed in numerator and denominator is very useful.

The methods of this section extend also to other number fields besides the rational numbers; for example, we could do arithmetic on quantities of the form $(u + u'\sqrt{5})/u''$, where $u$, $u'$, $u''$ are integers, $\gcd(u, u', u'') = 1$, and $u'' > 0$; or on quantities of the form $(u + u'\sqrt[3]{2} + u''\sqrt[3]{4})/u'''$, etc.

Instead of insisting on exact calculations with fractions, it is interesting to consider also "fixed slash" and "floating slash" numbers, which are analogous to floating point numbers but based on rational fractions instead of radix-oriented fractions. In a binary fixed-slash scheme, the numerator and denominator of a representable fraction each consist of at most $p$ bits, for some given $p$. In a floating-slash scheme, the *sum* of numerator bits plus denominator bits must be a total of at most $q$, for some given $q$, and another field of the representation is used to indicate how many of these $q$ bits belong to the numerator. Infinity can be represented as $(1/0)$. To do arithmetic on such numbers, we define $x \oplus y = \operatorname{round}(x + y)$, $x \ominus y = \operatorname{round}(x - y)$, etc., where $\operatorname{round}(x) = x$ if $x$ is representable, otherwise it is one of the two representable numbers that surround $x$.

It may seem at first that the best definition of $\operatorname{round}(x)$ would be to choose the representable number that is closest to $x$, by analogy with the way we round in floating point arithmetic. But experience has shown that it is best to bias our rounding towards "simple" numbers, since numbers with small numerator and denominator occur much more often than complicated fractions do. We want more numbers to round to $\frac{1}{2}$ than to $\frac{127}{255}$. The rounding rule that turns out to be most successful in practice is called "mediant rounding": If $(u/u')$ and $(v/v')$ are adjacent representable numbers, so that whenever $u/u' \le x \le v/v'$ we must have $\operatorname{round}(x)$ equal to $(u/u')$ or $(v/v')$, the mediant rounding rule says that

$$
\operatorname{round}(x) = \frac{u}{u'}\ \text{for } x < \frac{u + v}{u' + v'}, \qquad \operatorname{round}(x) = \frac{v}{v'}\ \text{for } x > \frac{u + v}{u' + v'}.
\tag{1}
$$

<!-- [Vol. 2 | Book Page 332 | PDF Page 344] -->

If $x = (u + v)/(u' + v')$ exactly, we let $\operatorname{round}(x)$ be the neighboring fraction with the smallest denominator (or, if $u' = v'$, with the smallest numerator). Exercise 4.5.3–43 shows that it is not difficult to implement mediant rounding efficiently.

For example, suppose we are doing fixed slash arithmetic with $p = 8$, so that the representable numbers $(u/u')$ have $-128 < u < 128$ and $0 \le u' < 256$ and $u \perp u'$. This isn't much precision, but it is enough to give us a feel for slash arithmetic. The numbers adjacent to $0 = (0/1)$ are $(-1/255)$ and $(1/255)$; according to the mediant rounding rule, we will therefore have $\operatorname{round}(x) = 0$ if and only if $|x| \le 1/256$. Suppose we have a calculation that would take the overall form $\frac{22}{7} = \frac{314}{159} + \frac{1300}{1113}$ if we were working in exact rational arithmetic, but the intermediate quantities have had to be rounded to representable numbers. In this case $\frac{314}{159}$ would round to $(79/40)$ and $\frac{1300}{1113}$ would round to $(7/6)$. The rounded terms sum to $\frac{79}{40} + \frac{7}{6} = \frac{377}{120}$, which rounds to $(22/7)$; so we have obtained the correct answer even though three roundings were required. This example was not specially contrived. When the answer to a problem is a simple fraction, slash arithmetic tends to make the intermediate rounding errors cancel out.

Exact representation of fractions within a computer was first discussed in the literature by P. Henrici, *JACM* **3** (1956), 6–9. Fixed and floating slash arithmetic were proposed by David W. Matula, in *Applications of Number Theory to Numerical Analysis*, edited by S. K. Zaremba (New York: Academic Press, 1972), 486–489. Further developments of the idea are discussed by Matula and Kornerup in *Proc. IEEE Symp. Computer Arith.* **4** (1978), 29–47; *Lecture Notes in Comp. Sci.* **72** (1979), 383–397; *Computing*, Suppl. **2** (1980), 85–111; *IEEE Trans.* **C-32** (1983), 378–388; *IEEE Trans.* **C-34** (1985), 3–18; *IEEE Trans.* **C-39** (1990), 1106–1115.

### EXERCISES

**1.** $[15]$ Suggest a reasonable computational method for comparing two fractions, to test whether or not $(u/u') < (v/v')$.

**2.** $[M15]$ Prove that if $d = \gcd(u, v)$ then $u/d$ and $v/d$ are relatively prime.

**3.** $[M20]$ Prove that $u \perp u'$ and $v \perp v'$ implies $\gcd(uv, u'v') = \gcd(u, v')\gcd(u', v)$.

**4.** $[11]$ Design a division algorithm for fractions, analogous to the second multiplication method of the text. (Note that the sign of $v$ must be considered.)

**5.** $[10]$ Compute $(17/120) + (-27/70)$ by the method recommended in the text.

**► 6.** $[M23]$ Show that $u \perp u'$ and $v \perp v'$ implies $\gcd(uv' + vu', u'v') = d_1 d_2$, where $d_1 = \gcd(u', v')$ and $d_2 = \gcd\bigl(d_1, u(v'/d_1) + v(u'/d_1)\bigr)$. (Hence if $d_1 = 1$ we have $(uv' + vu') \perp u'v'$.)

**7.** $[M22]$ How large can the absolute value of the quantity $t$ become, in the addition-subtraction method recommended in the text, if the numerators and denominators of the inputs are less than $N$ in absolute value?

**► 8.** $[22]$ Discuss using $(1/0)$ and $(-1/0)$ as representations for $\infty$ and $-\infty$, and/or as representations of overflow.

**9.** $[M23]$ If $1 \le u', v' < 2^n$, show that $\lfloor 2^{2n}u/u' \rfloor = \lfloor 2^{2n}v/v' \rfloor$ implies $u/u' = v/v'$.

<!-- [Vol. 2 | Book Page 333 | PDF Page 345] -->

**10.** $[41]$ Extend the subroutines suggested in exercise 4.3.1–34 so that they deal with "arbitrary" rational numbers.

**11.** $[M23]$ Consider fractions of the form $(u + u'\sqrt{5})/u''$, where $u$, $u'$, $u''$ are integers, $\gcd(u, u', u'') = 1$, and $u'' > 0$. Explain how to divide two such fractions and to obtain a quotient having the same form.

**12.** $[M16]$ What is the largest finite floating slash number, given a bound $q$ on the numerator length plus the denominator length? Which numbers round to $(0/1)$?

**13.** $[20]$ (Matula and Kornerup.) Discuss the representation of floating slash numbers in a 32-bit word.

**14.** $[M23]$ Explain how to compute the exact number of pairs of integers $(u, u')$ such that $M_1 < u \le M_2$ and $N_1 < u' \le N_2$ and $u \perp u'$. (This can be used to determine how many numbers are representable in slash arithmetic. According to Theorem 4.5.2D, the number will be approximately $(6/\pi^2)(M_2 - M_1)(N_2 - N_1)$.)

**15.** $[42]$ Modify one of the compilers at your installation so that it will replace all floating point calculations by floating slash calculations. Experiment with the use of slash arithmetic by running existing programs that were written by programmers who actually had floating point arithmetic in mind. (When special subroutines like square root or logarithm are called, your system should automatically convert slash numbers to floating point form before the subroutine is invoked, then back to slash form again afterwards. There should be a new option to print slash numbers in a fractional format; however, you should also print slash numbers in decimal notation as usual, if no changes are made to a user's source program.) Are the results better or worse, when floating slash numbers are substituted?

**16.** $[40]$ Experiment with interval arithmetic on slash numbers.
