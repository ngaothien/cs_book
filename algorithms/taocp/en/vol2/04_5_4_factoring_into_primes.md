<!-- [Vol. 2 | Book Page 379 | PDF Page 391] -->
# 4.5.4. Factoring into Primes

Several of the computational methods we have encountered in this book rest on the fact that every positive integer $n$ can be expressed in a unique way in the

<!-- [Vol. 2 | Book Page 380 | PDF Page 392] -->
form
$$n = p_1 p_2 \ldots p_t, \qquad p_1 \le p_2 \le \cdots \le p_t, \tag{1}$$
where each $p_k$ is prime. (When $n = 1$, this equation holds for $t = 0$.) It is unfortunately not a simple matter to find this prime factorization of $n$, or to determine whether or not $n$ is prime. So far as anyone knows, it is a great deal harder to factor a large number $n$ than to compute the greatest common divisor of two large numbers $m$ and $n$; therefore we should avoid factoring large numbers whenever possible. But several ingenious ways to speed up the factoring process have been discovered, and we will now investigate some of them. [A comprehensive history of factoring before 1950 has been compiled by H. C. Williams and J. O. Shallit, *Proc. Symp. Applied Math.* **48** (1993), 481–531.]

**Divide and factor.** First let us consider the most obvious algorithm for factorization: If $n > 1$, we can divide $n$ by successive primes $p = 2, 3, 5, \ldots$ until discovering the smallest $p$ for which $n \bmod p = 0$. Then $p$ is the smallest prime factor of $n$, and the same process may be applied to $n \leftarrow n/p$ in an attempt to divide this new value of $n$ by $p$ and by higher primes. If at any stage we find that $n \bmod p \ne 0$ but $\lfloor n/p \rfloor \le p$, we can conclude that $n$ is prime; for if $n$ is not prime, then by (1) we must have $n \ge p_1^2$, but $p_1 > p$ implies that $p_1^2 \ge (p + 1)^2 > p(p + 1) > p^2 + (n \bmod p) \ge \lfloor n/p \rfloor p + (n \bmod p) = n$. This leads us to the following procedure:

**Algorithm A** (*Factoring by division*). Given a positive integer $N$, this algorithm finds the prime factors $p_1 \le p_2 \le \cdots \le p_t$ of $N$ as in Eq. (1). The method makes use of an auxiliary sequence of trial divisors
$$2 = d_0 < d_1 < d_2 < d_3 < \cdots, \tag{2}$$
which includes all prime numbers $\le \sqrt{N}$ (and possibly values that are *not* prime, if convenient). The sequence of $d$'s must also include at least one value such that $d_k \ge \sqrt{N}$.

- **A1.** [Initialize.] Set $t \leftarrow 0$, $k \leftarrow 0$, $n \leftarrow N$. (During this algorithm the variables $t, k, n$ are related by the following condition: "$n = N/p_1 \ldots p_t$, and $n$ has no prime factors less than $d_k$.")
- **A2.** [$n = 1$?] If $n = 1$, the algorithm terminates.
- **A3.** [Divide.] Set $q \leftarrow \lfloor n/d_k \rfloor$, $r \leftarrow n \bmod d_k$. (Here $q$ and $r$ are the quotient and remainder obtained when $n$ is divided by $d_k$.)
- **A4.** [Zero remainder?] If $r \ne 0$, go to step A6.
- **A5.** [Factor found.] Increase $t$ by $1$, and set $p_t \leftarrow d_k$, $n \leftarrow q$. Return to step A2.
- **A6.** [Low quotient?] If $q > d_k$, increase $k$ by $1$ and return to step A3.
- **A7.** [$n$ is prime.] Increase $t$ by $1$, set $p_t \leftarrow n$, and terminate the algorithm. $\blacksquare$

As an example of Algorithm A, consider the factorization of the number $N = 25852$. We find immediately that $N = 2 \cdot 12926$; hence $p_1 = 2$. Furthermore, $12926 = 2 \cdot 6463$, so $p_2 = 2$. But now $n = 6463$ is not divisible by $2, 3, 5, \ldots, 19$;

<!-- [Vol. 2 | Book Page 381 | PDF Page 393] -->
![Fig. 11. A simple factoring algorithm.](../../assets/vol2/fig_4_5_4_11.png)

we find that $n = 23 \cdot 281$, hence $p_3 = 23$. Finally $281 = 12 \cdot 23 + 5$ and $12 \le 23$; hence $p_4 = 281$. The determination of $25852$'s factors has therefore involved a total of $12$ division operations; on the other hand, if we had tried to factor the slightly smaller number $25849$ (which is prime), at least $38$ division operations would have been performed. This illustrates the fact that Algorithm A requires a running time roughly proportional to $\max(p_{t-1}, \sqrt{p_t}\,)$. (If $t = 1$, this formula is valid if we adopt the convention $p_0 = 1$.)

The sequence $d_0, d_1, d_2, \ldots$ of trial divisors used in Algorithm A can be taken to be simply $2, 3, 5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35, \ldots$, where we alternately add $2$ and $4$ after the first three terms. This sequence contains all numbers that are not multiples of $2$ or $3$; it also includes numbers such as $25, 35, 49$, etc., which are not prime, but the algorithm will still give the correct answer. A further savings of $20$ percent in computation time can be made by removing the numbers $30m \pm 5$ from the list for $m \ge 1$, thereby eliminating all of the spurious multiples of $5$. The exclusion of multiples of $7$ shortens the list by $14$ percent more, etc. A compact bit table can be used to govern the choice of trial divisors.

If $N$ is known to be small, it is reasonable to have a table of all the necessary primes as part of the program. For example, if $N$ is less than a million, we need only include the $168$ primes less than a thousand (followed by the value $d_{168} = 1000$, to terminate the list in case $N$ is a prime larger than $997^2$). Such a table can be set up by means of a short auxiliary program; see, for example, Algorithm 1.3.2P or exercise 8.

How many trial divisions are necessary in Algorithm A? Let $\pi(x)$ be the number of primes $\le x$, so that $\pi(2) = 1$, $\pi(10) = 4$; the asymptotic behavior of this function has been studied extensively by many of the world's greatest mathematicians, beginning with Legendre in 1798. Numerous advances made during the nineteenth century culminated in 1899, when Charles de La Vallée Poussin proved that, for some $A > 0$,
$$\pi(x) = \int_2^x \frac{dt}{\ln t} + O\bigl(x e^{-A\sqrt{\log x}}\,\bigr). \tag{3}$$

<!-- [Vol. 2 | Book Page 382 | PDF Page 394] -->
[*Mém. Couronnés Acad. Roy. Belgique* **59** (1899), 1–74; see also J. Hadamard, *Bull. Soc. Math. France* **24** (1896), 199–220.] Integrating by parts yields
$$\pi(x) = \frac{x}{\ln x} + \frac{x}{(\ln x)^2} + \frac{2!\,x}{(\ln x)^3} + \cdots + \frac{r!\,x}{(\ln x)^{r+1}} + O\left(\frac{x}{(\log x)^{r+2}}\right) \tag{4}$$
for all fixed $r \ge 0$. The error term in (3) has subsequently been improved; for example, it can be replaced by $O\bigl(x \exp\bigl(-A(\log x)^{3/5} / (\log\log x)^{1/5}\bigr)\bigr)$. [See A. Walfisz, *Weyl'sche Exponentialsummen in der neueren Zahlentheorie* (Berlin: 1963), Chapter 5.] Bernhard Riemann conjectured in 1859 that
$$\pi(x) = \sum_{k=1}^{\lg x} \frac{\mu(k)}{k} L(\sqrt[k]{x}\,) + O(1) = L(x) - \frac{1}{2} L(\sqrt{x}\,) - \frac{1}{3} L(\sqrt[3]{x}\,) + \cdots + O(1) \tag{5}$$
where $L(x) = \int_2^x dt/\ln t$, and his formula agrees well with actual counts when $x$ is of reasonable size:
$$\begin{array}{lrrr}
x & \pi(x) & L(x) & \text{Riemann's formula} \\[2pt]
10^3 & 168 & 176.6 & 168.3 \\
10^6 & 78498 & 78626.5 & 78527.4 \\
10^9 & 50847534 & 50849233.9 & 50847455.4 \\
10^{12} & 37607912018 & 37607950279.8 & 37607910542.2 \\
10^{15} & 29844570422669 & 29844571475286.5 & 29844570495886.9 \\
10^{18} & 24739954287740860 & 24739954309690414.0 & 24739954284239494.4
\end{array}$$
(See exercise 41.) However, the distribution of large primes is not that simple, and Riemann's conjecture (5) was disproved by J. E. Littlewood in 1914; see Hardy and Littlewood, *Acta Math.* **41** (1918), 119–196, where it is shown that there is a positive constant $C$ such that
$$\pi(x) > L(x) + C\sqrt{x} \log\log\log x / \log x$$
for infinitely many $x$. Littlewood's result shows that prime numbers are inherently somewhat mysterious, and it will be necessary to develop deep properties of mathematics before their distribution is really understood. Riemann made another much more plausible conjecture, the famous "Riemann hypothesis," which states that the complex function $\zeta(z)$ is zero only when the real part of $z$ is equal to $1/2$, except in the trivial cases where $z$ is a negative even integer. This hypothesis, if true, would imply that $\pi(x) = L(x) + O(\sqrt{x} \log x)$; see exercise 25. Richard Brent has used a method of D. H. Lehmer to verify Riemann's hypothesis computationally for all "small" values of $z$, by showing that $\zeta(z)$ has exactly $75{,}000{,}000$ zeros whose imaginary part is in the range $0 < \Im z < 32585736.4$; all of these zeros have $\Re z = \frac{1}{2}$ and $\zeta'(z) \ne 0$. [*Math. Comp.* **33** (1979), 1361–1372.]

In order to analyze the average behavior of Algorithm A, we would like to know how large the largest prime factor $p_t$ will tend to be. This question was first investigated by Karl Dickman [*Arkiv för Mat., Astron. och Fys.* **22A**, 10 (1930), 1–14], who studied the probability that a random integer between $1$ and $x$ will have its largest prime factor $\le x^\alpha$. Dickman gave a heuristic argument to show

<!-- [Vol. 2 | Book Page 383 | PDF Page 395] -->
that this probability approaches the limiting value $F(\alpha)$ as $x \to \infty$, where $F$ can be calculated from the functional equation
$$F(\alpha) = \int_0^\alpha F\left(\frac{t}{1 - t}\right) \frac{dt}{t}, \quad \text{for } 0 \le \alpha \le 1; \qquad F(\alpha) = 1 \quad \text{for } \alpha \ge 1. \tag{6}$$
His argument was essentially this: Given $0 < t < 1$, the number of integers less than $x$ whose largest prime factor is between $x^t$ and $x^{t+dt}$ is $x F'(t)\,dt$. The number of primes $p$ in that range is $\pi(x^{t+dt}) - \pi(x^t) = \pi\bigl(x^t + (\ln x) x^t\,dt\bigr) - \pi(x^t) = x^t\,dt/t$. For every such $p$, the number of integers $n$ such that "$np \le x$ and the largest prime factor of $n$ is $\le p$" is the number of $n \le x^{1-t}$ whose largest prime factor is $\le (x^{1-t})^{t/(1-t)}$, namely $x^{1-t} F\bigl(t/(1 - t)\bigr)$. Hence $x F'(t)\,dt = (x^t\,dt/t)\bigl(x^{1-t} F(t/(1 - t))\bigr)$, and (6) follows by integration. This heuristic argument can be made rigorous; V. Ramaswami [*Bull. Amer. Math. Soc.* **55** (1949), 1122–1127] showed that the probability in question for fixed $\alpha$ is asymptotically $F(\alpha) + O(1/\log x)$, as $x \to \infty$, and many other authors have extended the analysis [see the survey by Karl K. Norton, *Memoirs Amer. Math. Soc.* **106** (1971), 9–27].

If $\frac{1}{2} \le \alpha \le 1$, formula (6) simplifies to
$$F(\alpha) = 1 - \int_\alpha^1 F\left(\frac{t}{1 - t}\right) \frac{dt}{t} = 1 - \int_\alpha^1 \frac{dt}{t} = 1 + \ln \alpha.$$
Thus, for example, the probability that a random positive integer $\le x$ has a prime factor $> \sqrt{x}$ is $1 - F(\frac{1}{2}) = \ln 2$, about $69$ percent. In all such cases, Algorithm A must work hard.

The net result of this discussion is that Algorithm A will give the answer rather quickly if we want to factor a six-digit number; but for large $N$ the amount of computer time for factorization by trial division will rapidly exceed practical limits, unless we are unusually lucky.

Later in this section we will see that there are fairly good ways to determine whether or not a reasonably large number $n$ is prime, without trying all divisors up to $\sqrt{n}$. Therefore Algorithm A would often run faster if we inserted a primality test between steps A2 and A3; the running time for this improved algorithm would then be roughly proportional to $p_{t-1}$, the *second-largest* prime factor of $N$, instead of to $\max(p_{t-1}, \sqrt{p_t}\,)$. By an argument analogous to Dickman's (see exercise 18), we can show that the second-largest prime factor of a random integer $\le x$ will be $\le x^\beta$ with approximate probability $G(\beta)$, where
$$G(\beta) = \int_0^\beta \left(G\left(\frac{t}{1 - t}\right) - F\left(\frac{t}{1 - t}\right)\right) \frac{dt}{t}, \qquad \text{for } 0 \le \beta \le \tfrac{1}{2}. \tag{7}$$
Clearly $G(\beta) = 1$ for $\beta \ge \frac{1}{2}$. (See Fig. 12.) Numerical evaluation of (6) and (7) yields the following "percentage points":
$$\begin{array}{rccccccccccc}
F(\alpha), G(\beta) = & .01 & .05 & .10 & .20 & .35 & .50 & .65 & .80 & .90 & .95 & .99 \\[2pt]
\alpha = & .2697 & .3348 & .3785 & .4430 & .5220 & .6065 & .7047 & .8187 & .9048 & .9512 & .9900 \\[2pt]
\beta = & .0056 & .0273 & .0531 & .1003 & .1611 & .2117 & .2582 & .3104 & .3590 & .3967 & .4517
\end{array}$$
Thus, the second-largest prime factor will be $\le x^{.2117}$ about half the time, etc.

<!-- [Vol. 2 | Book Page 384 | PDF Page 396] -->
![Fig. 12. Probability distribution functions for the two largest prime factors of a random integer <= x.](../../assets/vol2/fig_4_5_4_12.png)

The *total number of prime factors*, $t$, has also been intensively analyzed. Obviously $1 \le t \le \lg N$, but these lower and upper bounds are seldom achieved. It is possible to prove that if $N$ is chosen at random between $1$ and $x$, the probability that $t \le \ln\ln x + c\sqrt{\ln\ln x}$ approaches
$$\frac{1}{\sqrt{2\pi}} \int_{-\infty}^c e^{-u^2/2}\,du \tag{8}$$
as $x \to \infty$, for any fixed $c$. In other words, the distribution of $t$ is essentially normal, with mean and variance $\ln\ln x$; about $99.73$ percent of all the large integers $\le x$ have $|t - \ln\ln x| \le 3\sqrt{\ln\ln x}$. Furthermore the average value of $t - \ln\ln x$ for $1 \le N \le x$ is known to approach
$$\begin{aligned}
\gamma + \sum_{p \text{ prime}} \bigl(\ln(1 - 1/p) + 1/(p - 1)\bigr) &= \gamma + \sum_{n \ge 2} \frac{\varphi(n) \ln \zeta(n)}{n} \\
&= 1.03465\,38818\,97437\,91161\,97942\,98464\,63825\,46703 + .
\end{aligned} \tag{9}$$
[See G. H. Hardy and E. M. Wright, *An Introduction to the Theory of Numbers*, 5th edition (Oxford, 1979), §22.11; see also P. Erdős and M. Kac, *Amer. J. Math.* **26** (1940), 738–742.]

The size of prime factors has a remarkable connection with permutations: The average number of bits in the $k$th largest prime factor of a random $n$-bit integer is asymptotically the same as the average length of the $k$th largest cycle of a random $n$-element permutation, as $n \to \infty$. [See D. E. Knuth and L. Trabb Pardo, *Theoretical Comp. Sci.* **3** (1976), 321–348; A. M. Vershik, *Soviet Math. Doklady* **34** (1987), 57–61.] It follows that Algorithm A usually finds a few small factors and then begins a long-drawn-out search for the big ones that are left.

An excellent exposition of the probability distribution of the prime factors of a random integer has been given by Patrick Billingsley, *AMM* **80** (1973), 1099–1115; see also his paper in *Annals of Probability* **2** (1974), 749–791.

**Factoring by pseudorandom cycles.** Near the beginning of Chapter 3, we observed that "a random number generator chosen at random isn't very random." This principle, which worked against us in that chapter, has the redeeming virtue

<!-- [Vol. 2 | Book Page 385 | PDF Page 397] -->
that it leads to a surprisingly efficient method of factorization, discovered by J. M. Pollard [*BIT* **15** (1975), 331–334]. The number of computational steps in Pollard's method is on the order of $\sqrt{p_{t-1}}$, so it is significantly faster than Algorithm A when $N$ is large. According to (7) and Fig. 12, the running time will usually be well under $N^{1/4}$.

Let $f(x)$ be any polynomial with integer coefficients, and consider the two sequences defined by
$$x_0 = y_0 = A; \qquad x_{m+1} = f(x_m) \bmod N, \qquad y_{m+1} = f(y_m) \bmod p, \tag{10}$$
where $p$ is any prime factor of $N$. It follows that
$$y_m = x_m \bmod p, \qquad \text{for } m \ge 1. \tag{11}$$
Now exercise 3.1–7 shows that we will have $y_m = y_{\ell(m)-1}$ for some $m \ge 1$, where $\ell(m)$ is the greatest power of $2$ that is $\le m$. Thus $x_m - x_{\ell(m)-1}$ will be a multiple of $p$. Furthermore if $f(y) \bmod p$ behaves as a random mapping from the set $\{0, 1, \ldots, p - 1\}$ into itself, exercise 3.1–12 shows that the average value of the least such $m$ will be of order $\sqrt{p}$. In fact, exercise 4 below shows that this average value for random mappings is less than $1.625\,Q(p)$, where the function $Q(p) \approx \sqrt{\pi p/2}$ was defined in Section 1.2.11.3. If the different prime divisors of $N$ correspond to different values of $m$ (as they almost surely will, when $N$ is large), we will be able to find them by calculating $\gcd(x_m - x_{\ell(m)-1}, N)$ for $m = 1, 2, 3, \ldots$, until the unfactored residue is prime. Pollard called his technique the "rho method," because an eventually periodic sequence such as $y_0, y_1, \ldots$ is reminiscent of the Greek letter $\rho$.

From the theory in Chapter 3, we know that a linear polynomial $f(x) = ax + c$ will not be sufficiently random for our purposes. The next-simplest case is quadratic, say $f(x) = x^2 + 1$. We don't *know* that this function is sufficiently random, but our lack of knowledge tends to support the hypothesis of randomness, and empirical tests show that this $f$ does work essentially as predicted. In fact, $f$ is probably slightly *better* than random, since $x^2 + 1$ takes on only $\frac{1}{2}(p + 1)$ distinct values $\bmod p$. Therefore the following procedure is reasonable:

**Algorithm B** (*Factoring by the rho method*). This algorithm outputs the prime factors of a given integer $N \ge 2$, with high probability, although there is a chance that it will fail.

- **B1.** [Initialize.] Set $x \leftarrow 5$, $x' \leftarrow 2$, $k \leftarrow 1$, $l \leftarrow 1$, $n \leftarrow N$. (During this algorithm, $n$ is the unfactored part of $N$, and the variables $x$ and $x'$ represent the quantities $x_m \bmod n$ and $x_{\ell(m)-1} \bmod n$ in (10), where $f(x) = x^2 + 1$, $A = 2$, $l = \ell(m)$, and $k = 2l - m$.)
- **B2.** [Test primality.] If $n$ is prime (see the discussion below), output $n$; the algorithm terminates.
- **B3.** [Factor found?] Set $g \leftarrow \gcd(x' - x, n)$. If $g = 1$, go on to step B4; otherwise output $g$. Now if $g = n$, the algorithm terminates (and it has failed, because

<!-- [Vol. 2 | Book Page 386 | PDF Page 398] -->
  we know that $n$ isn't prime). Otherwise set $n \leftarrow n/g$, $x \leftarrow x \bmod n$, $x' \leftarrow x' \bmod n$, and return to step B2. (Note that $g$ may not be prime; this should be tested. In the rare event that $g$ isn't prime, its prime factors won't be determinable with this algorithm.)
- **B4.** [Advance.] Set $k \leftarrow k - 1$. If $k = 0$, set $x' \leftarrow x$, $l \leftarrow 2l$, $k \leftarrow l$. Set $x \leftarrow (x^2 + 1) \bmod n$ and return to B3. $\blacksquare$

As an example of Algorithm B, let's try to factor $N = 25852$ again. The third execution of step B3 will output $g = 4$ (which isn't prime). After six more iterations the algorithm finds the factor $g = 23$. Algorithm B has not distinguished itself in this example, but of course it was designed to factor *big* numbers. Algorithm A takes much longer to find large prime factors, but it can't be beat when it comes to removing the small ones. In practice, we should run Algorithm A awhile before switching over to Algorithm B.

We can get a better idea of Algorithm B's prowess by considering the ten largest six-digit primes. The number of iterations, $m(p)$, that Algorithm B needs to find the factor $p$ is given in the following table:
$$\begin{array}{rcccccccccc}
p = & 999863 & 999883 & 999907 & 999917 & 999931 & 999953 & 999959 & 999961 & 999979 & 999983 \\
m(p) = & 276 & 409 & 2106 & 1561 & 1593 & 1091 & 474 & 1819 & 395 & 814
\end{array}$$
Experiments indicate that $m(p)$ has an average value of about $2\sqrt{p}$, and it never exceeds $12\sqrt{p}$ when $p < 1000000$. The maximum $m(p)$ for $p < 10^6$ is $m(874771) = 7685$; and the maximum of $m(p)/\sqrt{p}$ occurs when $p = 290047$, $m(p) = 6251$. According to these experimental results, almost all $12$-digit numbers can be factored in fewer than $2000$ iterations of Algorithm B (compared to roughly $75{,}000$ divisions in Algorithm A).

The time-consuming operations in each iteration of Algorithm B are the multiple-precision multiplication and division in step B4, and the gcd in step B3. The technique of "Montgomery multiplication" (exercise 4.3.1–41) will speed this up. Moreover, if the gcd operation is slow, Pollard suggests gaining speed by accumulating the product $\bmod n$ of, say, ten consecutive $(x' - x)$ values before taking each gcd; this replaces $90$ percent of the gcd operations by a single multiplication $\bmod N$ while only slightly increasing the chance of failure. He also suggests starting with $m = q$ instead of $m = 1$ in step B1, where $q$ is, say, one tenth of the number of iterations you are planning to use.

In those rare cases where failure occurs for large $N$, we could try using $f(x) = x^2 + c$ for some $c \ne 0$ or $1$. The value $c = -2$ should also be avoided, since the recurrence $x_{m+1} = x_m^2 - 2$ has solutions of the form $x_m = r^{2^m} + r^{-2^m}$. Other values of $c$ do not seem to lead to simple relationships $\bmod p$, and they should all be satisfactory when used with suitable starting values.

Richard Brent used a modification of Algorithm B to discover the prime factor $1238926361552897$ of $2^{256} + 1$. [See *Math. Comp.* **36** (1981), 627–630; **38** (1982), 253–255.]

**Fermat's method.** Another approach to the factoring problem, which was used by Pierre de Fermat in 1643, is more suited to finding large factors than small

<!-- [Vol. 2 | Book Page 387 | PDF Page 399] -->
ones. [Fermat's original description of his method, translated into English, can be found in L. E. Dickson's monumental *History of the Theory of Numbers* **1** (Carnegie Inst. of Washington, 1919), 357.]

Assume that $N = uv$, where $u \le v$. For practical purposes we may assume that $N$ is odd; this means that $u$ and $v$ are odd, and we can let
$$\begin{aligned}
x &= (u + v)/2, & y &= (v - u)/2, \tag{12} \\
N &= x^2 - y^2, & 0 &\le y < x \le N. \tag{13}
\end{aligned}$$
Fermat's method consists of searching systematically for values of $x$ and $y$ that satisfy Eq. (13). The following algorithm shows how factoring can therefore be done *without using any division*:

**Algorithm C** (*Factoring by addition and subtraction*). Given an odd number $N$, this algorithm determines the largest factor of $N$ less than or equal to $\sqrt{N}$.

- **C1.** [Initialize.] Set $x \leftarrow 2\lfloor\sqrt{N}\,\rfloor + 1$, $y \leftarrow 1$, $r \leftarrow \lfloor\sqrt{N}\,\rfloor^2 - N$. (During this algorithm $x, y, r$ correspond respectively to $2x + 1$, $2y + 1$, $x^2 - y^2 - N$ as we search for a solution to (13); we will have $|r| < x$ and $y < x$.)
- **C2.** [Done?] If $r = 0$, the algorithm terminates; we have
$$N = \bigl((x - y)/2\bigr)\bigl((x + y - 2)/2\bigr),$$
and $(x - y)/2$ is the largest factor of $N$ less than or equal to $\sqrt{N}$.
- **C3.** [Step $x$.] Set $r \leftarrow r + x$ and $x \leftarrow x + 2$.
- **C4.** [Step $y$.] Set $r \leftarrow r - y$ and $y \leftarrow y + 2$.
- **C5.** [Test $r$.] Return to step C3 if $r > 0$, otherwise go back to C2. $\blacksquare$

The reader may find it amusing to find the factors of $377$ by hand, using this algorithm. The number of steps needed to find the factors $u$ and $v$ of $N = uv$ is essentially proportional to $(x + y - 2)/2 - \lfloor\sqrt{N}\,\rfloor = v - \lfloor\sqrt{N}\,\rfloor$; this can, of course, be a very large number, although each step can be done very rapidly on most computers. An improvement that requires only $O(N^{1/3})$ operations in the worst case has been developed by R. S. Lehman [*Math. Comp.* **28** (1974), 637–646].

It is not quite correct to call Algorithm C "Fermat's method," since Fermat used a somewhat more streamlined approach. Algorithm C's main loop is quite fast on computers, but it is not very suitable for hand calculation. Fermat didn't actually maintain the running value of $y$; he would look at $x^2 - N$ and guess whether or not this quantity was a perfect square by looking at its least significant digits. (The last two digits of a perfect square must be $00$, $e1$, $e4$, $25$, $o6$, or $e9$, where $e$ is an even digit and $o$ is an odd digit.) Therefore he avoided the operations of steps C4 and C5, replacing them by an occasional determination that a certain number is not a perfect square.

Fermat's method of looking at the rightmost digits can, of course, be generalized by using other moduli. Suppose for clarity that $N = 8616460799$, a number

<!-- [Vol. 2 | Book Page 388 | PDF Page 400] -->
whose historic significance is explained below, and consider the following table:
$$\begin{array}{rlll}
m & \text{if } x \bmod m \text{ is} & \text{then } x^2 \bmod m \text{ is} & \text{and } (x^2 - N) \bmod m \text{ is} \\[2pt]
3 & 0, 1, 2 & 0, 1, 1 & 1, 2, 2 \\
5 & 0, 1, 2, 3, 4 & 0, 1, 4, 4, 1 & 1, 2, 0, 0, 2 \\
7 & 0, 1, 2, 3, 4, 5, 6 & 0, 1, 4, 2, 2, 4, 1 & 5, 6, 2, 0, 0, 2, 6 \\
8 & 0, 1, 2, 3, 4, 5, 6, 7 & 0, 1, 4, 1, 0, 1, 4, 1 & 1, 2, 5, 2, 1, 2, 5, 2 \\
11 & 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 & 0, 1, 4, 9, 5, 3, 3, 5, 9, 4, 1 & 10, 0, 3, 8, 4, 2, 2, 4, 8, 3, 0
\end{array}$$
If $x^2 - N$ is to be a perfect square $y^2$, it must have a residue $\bmod m$ consistent with this fact, for all $m$. For example, if $N = 8616460799$ and $x \bmod 3 \ne 0$, then $(x^2 - N) \bmod 3 = 2$, so $x^2 - N$ cannot be a perfect square; therefore $x$ must be a multiple of $3$ whenever $N = x^2 - y^2$. The table tells us, in fact, that
$$\begin{aligned}
x \bmod 3\phantom{1} &= 0; \\
x \bmod 5\phantom{1} &= 0, 2, \text{ or } 3; \\
x \bmod 7\phantom{1} &= 2, 3, 4, \text{ or } 5; \\
x \bmod 8\phantom{1} &= 0 \text{ or } 4 \text{ (hence } x \bmod 4 = 0\text{)}; \\
x \bmod 11 &= 1, 2, 4, 7, 9, \text{ or } 10.
\end{aligned} \tag{14}$$
This narrows down the search for $x$ considerably. For example, $x$ must be a multiple of $12$. We must have $x \ge \lceil\sqrt{N}\,\rceil = 92825$, and the least such multiple of $12$ is $92832$. This value has residues $(2, 5, 3)$ modulo $(5, 7, 11)$ respectively, so it fails (14) with respect to modulus $11$. Increasing $x$ by $12$ changes the residue $\bmod 5$ by $2$, $\bmod 7$ by $5$, and $\bmod 11$ by $1$; so it is easy to see that the first value of $x \ge 92825$ that satisfies all of the conditions in (14) is $x = 92880$. Now $92880^2 - N = 10233601$, and the pencil-and-paper method for square root tells us that $10233601 = 3199^2$ is indeed a perfect square. Therefore we have found the desired solution $x = 92880$, $y = 3199$, and the factorization is
$$8616460799 = (x - y)(x + y) = 89681 \cdot 96079.$$

This value of $N$ is interesting because the English economist and logician W. S. Jevons introduced it as follows in a well-known book: "Given any two numbers, we may by a simple and infallible process obtain their product, but it is quite another matter when a large number is given to determine its factors. Can the reader say what two numbers multiplied together will produce the number $8{,}616{,}460{,}799$? I think it unlikely that anyone but myself will ever know." [*The Principles of Science* (Macmillan, 1874), Chapter 7.] We have just seen, however, that Fermat could have factored $N$ in less than $10$ minutes, on the back of an envelope! Jevons's main point about the difficulty of factoring versus multiplying is well taken, but only if we form the product of numbers that aren't so close to each other.

In place of the moduli considered in (14), we can use any powers of distinct primes. For example, if we had used $25$ in place of $5$, we would find that the only permissible values of $x \bmod 25$ are $0, 5, 7, 10, 15, 18$, and $20$. This gives more information than (14). In general, we will get more information modulo $p^2$ than we do modulo $p$, for odd primes $p$, whenever $x^2 - N \equiv 0$ (modulo $p$) has a solution $x$.

<!-- [Vol. 2 | Book Page 389 | PDF Page 401] -->
The modular method just used is called a *sieve procedure*, since we can imagine passing all integers through a "sieve" for which only those values with $x \bmod 3 = 0$ come out, then sifting these numbers through another sieve that allows only numbers with $x \bmod 5 = 0, 2$, or $3$ to pass, etc. Each sieve by itself will remove about half of the remaining values (see exercise 6); and when we sieve with respect to moduli that are relatively prime in pairs, each sieve is independent of the others because of the Chinese remainder theorem (Theorem 4.3.2C). So if we sieve with respect to, say, $30$ different primes, only about one value in every $2^{30}$ will need to be examined to see if $x^2 - N$ is a perfect square $y^2$.

**Algorithm D** (*Factoring with sieves*). Given an odd number $N$, this algorithm determines the largest factor of $N$ less than or equal to $\sqrt{N}$. The procedure uses moduli $m_1, m_2, \ldots, m_r$ that are relatively prime to each other in pairs and relatively prime to $N$. We assume that we have access to $r$ *sieve tables* $S[i, j]$ for $0 \le j < m_i$, $1 \le i \le r$, where
$$S[i, j] = \bigl[j^2 - N \equiv y^2 \text{ (modulo $m_i$) has a solution } y\bigr].$$

- **D1.** [Initialize.] Set $x \leftarrow \lceil\sqrt{N}\,\rceil$, and set $k_i \leftarrow (-x) \bmod m_i$ for $1 \le i \le r$. (Throughout this algorithm the index variables $k_1, k_2, \ldots, k_r$ will be set so that $k_i = (-x) \bmod m_i$.)
- **D2.** [Sieve.] If $S[i, k_i] = 1$ for $1 \le i \le r$, go to step D4.
- **D3.** [Step $x$.] Set $x \leftarrow x + 1$, and set $k_i \leftarrow (k_i - 1) \bmod m_i$ for $1 \le i \le r$. Return to step D2.
- **D4.** [Test $x^2 - N$.] Set $y \leftarrow \lfloor\sqrt{x^2 - N}\,\rfloor$ or to $\lceil\sqrt{x^2 - N}\,\rceil$. If $y^2 = x^2 - N$, then $(x - y)$ is the desired factor, and the algorithm terminates. Otherwise return to step D3. $\blacksquare$

There are several ways to make this procedure run fast. For example, we have seen that if $N \bmod 3 = 2$, then $x$ must be a multiple of $3$; we can set $x = 3x'$, and use a different sieve corresponding to $x'$, increasing the speed threefold. If $N \bmod 9 = 1, 4$, or $7$, then $x$ must be congruent respectively to $\pm 1$, $\pm 2$, or $\pm 4$ (modulo $9$); so we run two sieves (one for $x'$ and one for $x''$, where $x = 9x' + a$ and $x = 9x'' - a$) to increase the speed by a factor of $4\frac{1}{2}$. If $N \bmod 4 = 3$, then $x \bmod 4$ is known and the speed is increased by an additional factor of $4$; in the other case, when $N \bmod 4 = 1$, $x$ must be odd so the speed may be doubled. Another way to double the speed of the algorithm (at the expense of storage space) is to combine pairs of moduli, using $m_{r-k} m_k$ in place of $m_k$ for $1 \le k < \frac{1}{2}r$.

An even more important method of speeding up Algorithm D is to use the Boolean operations found on most binary computers. Let us assume, for example, that `MIX` is a binary computer with $30$ bits per word. The tables $S[i, k_i]$ can be kept in memory with one bit per entry; thus $30$ values can be stored in a single word. The operation `AND`, which replaces the $k$th bit of the accumulator by zero if the $k$th bit of a specified word in memory is zero, for $1 \le k \le 30$, can be used to process $30$ values of $x$ at once! For convenience,

<!-- [Vol. 2 | Book Page 390 | PDF Page 402] -->
we can make several copies of the tables $S[i, j]$ so that the table entries for $m_i$ involve $\operatorname{lcm}(m_i, 30)$ bits; then the sieve tables for each modulus fill an integral number of words. Under these assumptions, $30$ executions of the main loop in Algorithm D are equivalent to code of the following form:
```mixal
D2  LD1   K1      rI1 <- k'_1.
    LDA   S1,1    rA <- S'[1, rI1].
    DEC1  1       rI1 <- rI1 - 1.
    J1NN  *+2
    INC1  M1      If rI1 < 0, set rI1 <- rI1 + lcm(m_1, 30).
    ST1   K1      k'_1 <- rI1.
    LD1   K2      rI1 <- k'_2.
    AND   S2,1    rA <- rA ^ S'[2, rI1].
    DEC1  1       rI1 <- rI1 - 1.
    J1NN  *+2
    INC1  M2      If rI1 < 0, set rI1 <- rI1 + lcm(m_2, 30).
    ST1   K2      k'_2 <- rI1.
    LD1   K3      rI1 <- k'_3.
    ...           (m_3 through m_r are like m_2)
    ST1   Kr      k'_r <- rI1.
    INCX  30      x <- x + 30.
    JAZ   D2      Repeat if all sieved out.  ■
```
The number of cycles for $30$ iterations is essentially $2 + 8r$; if $r = 11$, this means three cycles are being used on each iteration, just as in Algorithm C, and Algorithm C involves $y = \frac{1}{2}(v - u)$ more iterations.

If the table entries for $m_i$ do not come out to be an integral number of words, further shifting of the table entries would be necessary on each iteration in order to align the bits properly. This would add quite a lot of coding to the main loop and it would probably make the program too slow to compete with Algorithm C unless $v/u \le 100$ (see exercise 7).

Sieve procedures can be applied to a variety of other problems, not necessarily having much to do with arithmetic. A survey of these techniques has been prepared by Marvin C. Wunderlich, *JACM* **14** (1967), 10–19.

F. W. Lawrence proposed the construction of special sieve machines for factorization in the 19th century [*Quart. J. of Pure and Applied Math.* **28** (1896), 285–311], and E. O. Carissan completed such a device with $14$ moduli in 1919. [See Shallit, Williams, and Morain, *Math. Intelligencer* **17**, 3 (1995), 41–47, for the interesting story of how Carissan's long-lost sieve was rediscovered and preserved for posterity.] D. H. Lehmer and his associates constructed and used many different sieve devices during the period 1926–1989, beginning with bicycle chains and later using photoelectric cells and other kinds of technology; see, for example, *AMM* **40** (1933), 401–406. Lehmer's electronic delay-line sieve, which began operating in 1965, processed one million numbers per second. By 1995 it was possible to construct a machine that sieved $6144$ million numbers per second, performing $256$ iterations of steps D2 and D3 in about $5.2$ nanoseconds [see Lukes, Patterson, and Williams, *Nieuw Archief voor Wiskunde* (4) **13** (1995),

<!-- [Vol. 2 | Book Page 391 | PDF Page 403] -->
113–139]. Another way to factor with sieves was described by D. H. and Emma Lehmer in *Math. Comp.* **28** (1974), 625–635.

**Primality testing.** None of the algorithms we have discussed so far is an efficient way to determine that a large number $n$ is prime. Fortunately, there are other methods available for settling this question; efficient techniques have been devised by É. Lucas and others, notably D. H. Lehmer [see *Bull. Amer. Math. Soc.* **33** (1927), 327–340].

According to Fermat's theorem (Theorem 1.2.4F), we have
$$x^{p-1} \bmod p = 1$$
whenever $p$ is prime and $x$ is not a multiple of $p$. Furthermore, there are efficient ways to calculate $x^{n-1} \bmod n$, requiring only $O(\log n)$ operations of multiplication $\bmod n$. (We shall study them in Section 4.6.3 below.) Therefore we can often determine that $n$ is *not* prime when this relationship fails.

For example, Fermat once verified that the numbers $2^1 + 1$, $2^2 + 1$, $2^4 + 1$, $2^8 + 1$, and $2^{16} + 1$ are prime. In a letter to Mersenne written in 1640, Fermat conjectured that $2^{2^n} + 1$ is always prime, but said he was unable to determine definitely whether the number $4294967297 = 2^{32} + 1$ is prime or not. Neither Fermat nor Mersenne ever resolved this problem, although they could have done it as follows: The number $3^{2^{32}} \bmod (2^{32} + 1)$ can be computed by doing $32$ operations of squaring modulo $2^{32} + 1$, and the answer is $3029026160$; therefore (by Fermat's own theorem, which he discovered in the same year 1640!) the number $2^{32} + 1$ is *not* prime. This argument gives us absolutely no idea what the factors are, but it answers Fermat's question.

Fermat's theorem is a powerful test for showing nonprimality of a given number. When $n$ is not prime, it is always possible to find a value of $x < n$ such that $x^{n-1} \bmod n \ne 1$; experience shows that, in fact, such a value can almost always be found very quickly. There are some rare values of $n$ for which $x^{n-1} \bmod n$ is frequently equal to unity, redundant though it may be, when $n$ has a factor less than $\sqrt[3]{n}$; see exercise 9.

The same method can be extended to prove that a large prime number $n$ really *is* prime, by using the following idea: *If there is a number $x$ for which the order of $x$ modulo $n$ is equal to $n - 1$, then $n$ is prime.* (The order of $x$ modulo $n$ is the smallest positive integer $k$ such that $x^k \bmod n = 1$; see Section 3.2.1.2.) For this condition implies that the numbers $x^1 \bmod n$, $\ldots$, $x^{n-1} \bmod n$ are distinct and relatively prime to $n$, so they must be the numbers $1, 2, \ldots, n - 1$ in some order; thus $n$ has no proper divisors. If $n$ is prime, such a number $x$ (called a *primitive root* of $n$) will always exist; see exercise 3.2.1.2–16. In fact, primitive roots are rather numerous. There are $\varphi(n - 1)$ of them, and this is quite a substantial number, since $n/\varphi(n - 1) = O(\log\log n)$.

It is unnecessary to calculate $x^k \bmod n$ for all $k \le n - 1$ to determine if the order of $x$ is $n - 1$ or not. The order of $x$ will be $n - 1$ if and only if
- i) $x^{n-1} \bmod n = 1$;
- ii) $x^{(n-1)/p} \bmod n \ne 1$ for all primes $p$ that divide $n - 1$.

<!-- [Vol. 2 | Book Page 392 | PDF Page 404] -->
For $x^s \bmod n = 1$ if and only if $s$ is a multiple of the order of $x$ modulo $n$. If the two conditions hold, and if $k$ is the order of $x$ modulo $n$, we therefore know that $k$ is a divisor of $n - 1$, but not a divisor of $(n - 1)/p$ for any prime factor $p$ of $n - 1$; the only remaining possibility is $k = n - 1$. This completes the proof that conditions (i) and (ii) suffice to establish the primality of $n$.

Exercise 10 shows that we can in fact use different values of $x$ for each of the primes $p$, and $n$ will still be prime. We may restrict consideration to prime values of $x$, since the order of $uv$ modulo $n$ divides the least common multiple of the orders of $u$ and $v$ by exercise 3.2.1.2–15. Conditions (i) and (ii) can be tested efficiently by using the rapid methods for evaluating powers of numbers discussed in Section 4.6.3. But it is necessary to know the prime factors of $n - 1$, so we have an interesting situation in which the factorization of $n$ depends on that of $n - 1$.

**An example.** The study of a reasonably typical large factorization will help to fix the ideas we have discussed so far. Let us try to find the prime factors of $2^{214} + 1$, a $65$-digit number. The factorization can be initiated with a bit of clairvoyance if we notice that
$$2^{214} + 1 = (2^{107} - 2^{54} + 1)(2^{107} + 2^{54} + 1); \tag{15}$$
this is a special case of the factorization $4x^4 + 1 = (2x^2 + 2x + 1)(2x^2 - 2x + 1)$, which Euler communicated to Goldbach in 1742 [P. H. Fuss, *Correspondance Math. et Physique* **1** (1843), 145]. The problem now boils down to examining each of the $33$-digit factors in (15).

A computer program readily discovers that $2^{107} - 2^{54} + 1 = 5 \cdot 857 \cdot n_0$, where
$$n_0 = 37866809061660057264219253397 \tag{16}$$
is a $29$-digit number having no prime factors less than $1000$. A multiple-precision calculation using Algorithm 4.6.3A shows that
$$3^{n_0-1} \bmod n_0 = 1,$$
so we suspect that $n_0$ is prime. It is certainly out of the question to prove that $n_0$ is prime by trying the $10$ million million or so potential divisors, but the method discussed above gives a feasible test for primality: Our next goal is to factor $n_0 - 1$. With little difficulty, our computer will tell us that
$$n_0 - 1 = 2 \cdot 2 \cdot 19 \cdot 107 \cdot 353 \cdot n_1, \qquad n_1 = 13191270754108226049301.$$
Here $3^{n_1-1} \bmod n_1 \ne 1$, so $n_1$ is not prime; by continuing Algorithm A or Algorithm B we obtain another factor,
$$n_1 = 91813 \cdot n_2, \qquad n_2 = 143675413657196977.$$
This time $3^{n_2-1} \bmod n_2 = 1$, so we will try to prove that $n_2$ is prime. Casting out factors $< 1000$ yields $n_2 - 1 = 2 \cdot 2 \cdot 2 \cdot 2 \cdot 3 \cdot 3 \cdot 547 \cdot n_3$, where $n_3 = 1824032775457$. Since $3^{n_3-1} \bmod n_3 \ne 1$, we know that $n_3$ is composite, and Algorithm A finds that $n_3 = 1103 \cdot n_4$, where $n_4 = 1653701519$. The number $n_4$ behaves like a prime (that is, $3^{n_4-1} \bmod n_4 = 1$), so we calculate
$$n_4 - 1 = 2 \cdot 7 \cdot 19 \cdot 23 \cdot 137 \cdot 1973.$$

<!-- [Vol. 2 | Book Page 393 | PDF Page 405] -->
Good; this is our first complete factorization. We are now ready to backtrack to the previous subproblem, proving that $n_4$ is prime. Using the procedure suggested by exercise 10, we compute the following values:
$$\begin{array}{cccc}
x & p & x^{(n_4-1)/p} \bmod n_4 & x^{n_4-1} \bmod n_4 \\[2pt]
2 & 2 & 1 & (1) \\
2 & 7 & 766408626 & (1) \\
2 & 19 & 332952683 & (1) \\
2 & 23 & 1154237810 & (1) \\
2 & 137 & 373782186 & (1) \\
2 & 1973 & 490790919 & (1) \\
3 & 2 & 1 & (1) \\
5 & 2 & 1 & (1) \\
7 & 2 & 1653701518 & 1
\end{array} \tag{17}$$
(Here "$(1)$" means a result of $1$ that needn't be computed since it can be deduced from previous calculations.) Thus $n_4$ is prime, and $n_2 - 1$ has been completely factored. A similar calculation shows that $n_2$ is prime, and this complete factorization of $n_0 - 1$ finally shows, after still another calculation like (17), that $n_0$ is prime.

The last three lines of (17) represent a search for an integer $x$ that satisfies $x^{(n_4-1)/2} \not\equiv x^{n_4-1} \equiv 1$ (modulo $n_4$). If $n_4$ is prime, we have only a 50-50 chance of success, so the case $p = 2$ is typically the hardest one to verify. We could streamline this part of the calculation by using the law of quadratic reciprocity (see exercise 23), which tells us for example that $5^{(q-1)/2} \equiv 1$ (modulo $q$) whenever $q$ is a prime congruent to $\pm 1$ (modulo $5$). Merely calculating $n_4 \bmod 5$ would have told us right away that $x = 5$ could not possibly help in showing that $n_4$ is prime. In fact, however, the result of exercise 26 implies that the case $p = 2$ doesn't really need to be considered at all when testing $n$ for primality, unless $n - 1$ is divisible by a high power of $2$, so we could have dispensed with the last three lines of (17) entirely.

The next quantity to be factored is the other half of (15), namely
$$n_5 = 2^{107} + 2^{54} + 1.$$
Since $3^{n_5-1} \bmod n_5 \ne 1$, we know that $n_5$ is not prime, and Algorithm B shows that $n_5 = 843589 \cdot n_6$, where $n_6 = 192343993140277293096491917$. Unfortunately, $3^{n_6-1} \bmod n_6 \ne 1$, so we are left with a $27$-digit nonprime. Continuing Algorithm B might well exhaust our patience (not our budget—we're using idle time on a weekend rather than "prime time"). But the sieve method of Algorithm D will be able to crack $n_6$ into its two factors,
$$n_6 = 8174912477117 \cdot 23528569104401.$$
(It turns out that Algorithm B would also have succeeded, after $6{,}432{,}966$ iterations.) The factors of $n_6$ could *not* have been discovered by Algorithm A in a reasonable length of time.

<!-- [Vol. 2 | Book Page 394 | PDF Page 406] -->
Now the computation is complete: $2^{214} + 1$ has the prime factorization
$$5 \cdot 857 \cdot 843589 \cdot 8174912477117 \cdot 23528569104401 \cdot n_0,$$
where $n_0$ is the $29$-digit prime in (16). A certain amount of good fortune entered into these calculations, for if we had not started with the known factorization (15) it is quite probable that we would first have cast out the small factors, reducing $n$ to $n_6 n_0$. This $55$-digit number would have been much more difficult to factor—Algorithm D would be useless and Algorithm B would have to work overtime because of the high precision necessary.

Dozens of further numerical examples can be found in an article by John Brillhart and J. L. Selfridge, *Math. Comp.* **21** (1967), 87–96.

**Improved primality tests.** The procedure just illustrated requires the complete factorization of $n - 1$ before we can prove that $n$ is prime, so it will bog down for large $n$. Another technique, which uses the factorization of $n + 1$ instead, is described in exercise 15; if $n - 1$ turns out to be too hard, $n + 1$ might be easier.

Significant improvements are available for dealing with large $n$. For example, it is not difficult to prove a stronger converse of Fermat's theorem that requires only a partial factorization of $n - 1$. Exercise 26 shows that we could have avoided most of the calculations in (17); the three conditions $2^{n_4-1} \bmod n_4 = \gcd(2^{(n_4-1)/23} - 1, n_4) = \gcd(2^{(n_4-1)/1973} - 1, n_4) = 1$ are sufficient by themselves to prove that $n_4$ is prime. Brillhart, Lehmer, and Selfridge have in fact developed a method that works when the numbers $n - 1$ and $n + 1$ have been only partially factored [*Math. Comp.* **29** (1975), 620–647, Corollary 11]: Suppose $n - 1 = f^- r^-$ and $n + 1 = f^+ r^+$, where we know the complete factorizations of $f^-$ and $f^+$, and we also know that all factors of $r^-$ and $r^+$ are $\ge b$. If the product $\bigl(b^3 f^- f^+ \max(f^-, f^+)\bigr)$ is greater than $2n$, a small amount of additional computation, described in their paper, will determine whether or not $n$ is prime. Therefore numbers of up to $35$ digits can usually be tested for primality in a fraction of a second, simply by casting out all prime factors $< 30030$ from $n \pm 1$ [see J. L. Selfridge and M. C. Wunderlich, *Congressus Numerantium* **12** (1974), 109–120]. The partial factorization of other quantities like $n^2 \pm n + 1$ and $n^2 + 1$ can be used to improve this method still further [see H. C. Williams and J. S. Judd, *Math. Comp.* **30** (1976), 157–172, 867–886].

In practice, when $n$ has no small prime factors and $3^{n-1} \bmod n = 1$, further calculations almost always show that $n$ is prime. (One of the rare exceptions in the author's experience is $n = \frac{1}{7}(2^{28} - 9) = 2341 \cdot 16381$.) On the other hand, some nonprime values of $n$ are definitely bad news for the primality test we have discussed, because it might happen that $x^{n-1} \bmod n = 1$ for all $x$ relatively prime to $n$ (see exercise 9). The smallest such number is $n = 3 \cdot 11 \cdot 17 = 561$; here $\lambda(n) = \operatorname{lcm}(2, 10, 16) = 80$ in the notation of Eq. 3.2.1.2–(9), so $x^{80} \bmod 561 = 1 = x^{560} \bmod 561$ whenever $x$ is relatively prime to $561$. Our procedure would repeatedly fail to show that such an $n$ is prime, until we had stumbled across one of its divisors. To improve the method, we need a quick way to determine the nonprimality of nonprime $n$, even in such pathological cases.

<!-- [Vol. 2 | Book Page 395 | PDF Page 407] -->
The following surprisingly simple procedure is guaranteed to do the job with high probability:

**Algorithm P** (*Probabilistic primality test*). Given an odd integer $n$, this algorithm attempts to decide whether or not $n$ is prime. By repeating the algorithm several times, as explained in the remarks below, it is possible to be extremely confident about the primality of $n$, in a precise sense, yet the primality will not be rigorously proved. Let $n = 1 + 2^k q$, where $q$ is odd.

- **P1.** [Generate $x$.] Let $x$ be a random integer in the range $1 < x < n$.
- **P2.** [Exponentiate.] Set $j \leftarrow 0$ and $y \leftarrow x^q \bmod n$. (As in our previous primality test, $x^q \bmod n$ should be calculated in $O(\log q)$ steps; see Section 4.6.3.)
- **P3.** [Done?] (Now $y = x^{2^j q} \bmod n$.) If $j = 0$ and $y = 1$, or if $y = n - 1$, terminate the algorithm and say "$n$ is probably prime." If $j > 0$ and $y = 1$, go to step P5.
- **P4.** [Increase $j$.] Increase $j$ by $1$. If $j < k$, set $y \leftarrow y^2 \bmod n$ and return to step P3.
- **P5.** [Not prime.] Terminate the algorithm and say that "$n$ is definitely not prime." $\blacksquare$

The idea underlying Algorithm P is that if $x^q \bmod n \ne 1$ and $n = 1 + 2^k q$ is prime, the sequence of values
$$x^q \bmod n, \quad x^{2q} \bmod n, \quad x^{4q} \bmod n, \quad \ldots, \quad x^{2^k q} \bmod n$$
will end with $1$, and the value just preceding the first appearance of $1$ will be $n - 1$. (The only solutions to $y^2 \equiv 1$ (modulo $p$) are $y \equiv \pm 1$, when $p$ is prime, since $(y - 1)(y + 1)$ must be a multiple of $p$.)

Exercise 22 proves the basic fact that Algorithm P will be wrong at most $1/4$ of the time, for all $n$. Actually it will rarely fail at all, for most $n$; but the crucial point is that the probability of failure is bounded *regardless* of the value of $n$.

Suppose we invoke Algorithm P repeatedly, choosing $x$ independently and at random whenever we get to step P1. If the algorithm ever reports that $n$ is nonprime, we can be sure this is so. But if the algorithm reports $25$ times in a row that $n$ is "probably prime," we can say that $n$ is "almost surely prime." For the probability is less than $(1/4)^{25}$ that such a $25$-times-in-a-row procedure gives the wrong information about $n$. This is less than one chance in a quadrillion; even if we certified a billion different primes with such a procedure, the expected number of mistakes would be less than $\frac{1}{1000000}$. It's much more likely that our computer has dropped a bit in its calculations, due to hardware malfunctions or cosmic radiations, than that Algorithm P has repeatedly guessed wrong!

Probabilistic algorithms like this lead us to question our traditional standards of reliability. Do we really *need* to have a rigorous proof of primality? For people unwilling to abandon traditional notions of proof, Gary L. Miller has demonstrated (in slightly weaker form) that if a certain well-known conjecture in number theory called the Extended Riemann Hypothesis can be proved, then

<!-- [Vol. 2 | Book Page 396 | PDF Page 408] -->
either $n$ is prime or there is an $x < 2(\ln n)^2$ such that Algorithm P will discover the nonprimality of $n$. [See *J. Comp. System Sci.* **13** (1976), 300–317. The constant $2$ in this upper bound is due to Eric Bach, *Math. Comp.* **55** (1990), 355–380. See Chapter 8 of *Algorithmic Number Theory* **1** by E. Bach and J. O. Shallit (MIT Press, 1996), for an exposition of various generalizations of the Riemann hypothesis.] Thus, we would have a rigorous way to test primality in $O(\log n)^5$ elementary operations, as opposed to a probabilistic method whose running time is $O(\log n)^3$, if the Extended Riemann Hypothesis were proved. But one might well ask whether any purported proof of that hypothesis will ever be as reliable as repeated application of Algorithm P on random $x$'s.

A probabilistic test for primality was first proposed in 1974 by R. Solovay and V. Strassen, who devised the interesting but more complicated test described in exercise 23(b). [See *SICOMP* **6** (1977), 84–85; **7** (1978), 118.] Algorithm P is a simplified version of a procedure due to M. O. Rabin, based in part on ideas of Gary L. Miller [see *Algorithms and Complexity*, edited by J. F. Traub (Academic Press, 1976), 35–36]. B. Arazi [*Comp. J.* **37** (1994), 219–222] has observed that Algorithm P can be speeded up significantly for large $n$ by using Montgomery's fast method for remainders (exercise 4.3.1–41).

A completely different approach to primality testing was discovered in 1980 by Leonard M. Adleman. His highly interesting method is based on the theory of algebraic integers, so it is beyond the scope of this book; but it leads to a non-probabilistic procedure that will decide the primality of any number of up to, say, $250$ digits, in a few hours at most. [The running time in general is $(\log n)^{O(\log\log\log n)}$; see L. M. Adleman, C. Pomerance, and R. S. Rumely, *Annals of Math.* **117** (1983), 173–206.] A modification by H. W. Lenstra, Jr. is faster yet in practice, as implemented by H. Cohen and A. K. Lenstra [*Math. Comp.* **42** (1984), 297–330; **48** (1987), 103–121].

Adleman and Ming-Deh A. Huang later found a procedure that finds rigorous proofs of primality for all prime $n$, with a running time that is polynomial in $\log n$ with high probability [*Lecture Notes in Math.* **1512** (1992)]. However, their method seems to be purely of theoretical interest.

**Factoring via continued fractions.** The factorization procedures we have discussed so far will often balk at numbers of $30$ digits or more, and another idea is needed if we are to go much further. Fortunately there is such an idea; in fact, there were two ideas, due respectively to A. M. Legendre and M. Kraitchik, which led D. H. Lehmer and R. E. Powers to devise a new technique many years ago [*Bull. Amer. Math. Soc.* **37** (1931), 770–776]. However, the method was not used at the time because it was comparatively unsuitable for desk calculators. This negative judgment prevailed until the late 1960s, when John Brillhart found that the Lehmer–Powers approach deserved to be resurrected, since it was quite well suited to computer programming. In fact, he and Michael A. Morrison later developed it into the champion of all multiprecision factorization methods that were known in the 1970s. Their program would handle typical $25$-digit numbers in about $30$ seconds, and $40$-digit numbers in about $50$ minutes, on an IBM

<!-- [Vol. 2 | Book Page 397 | PDF Page 409] -->
360/91 computer [see *Math. Comp.* **29** (1975), 183–205]. The method had its first triumphant success in 1970, discovering that $2^{128} + 1 = 59649589127497217 \cdot 5704689200685129054721$.

The basic idea is to search for numbers $x$ and $y$ such that
$$x^2 \equiv y^2 \text{ (modulo $N$)}, \qquad 0 < x, y < N, \qquad x \ne y, \qquad x + y \ne N. \tag{18}$$
Fermat's method imposes the stronger requirement $x^2 - y^2 = N$, but actually the congruence (18) is enough to split $N$ into factors: It implies that $N$ is a divisor of $x^2 - y^2 = (x - y)(x + y)$, yet $N$ divides neither $x - y$ nor $x + y$; hence $\gcd(N, x - y)$ and $\gcd(N, x + y)$ are proper factors of $N$ that can be found by the efficient methods of Section 4.5.2.

One way to discover solutions of (18) is to look for values of $x$ such that $x^2 \equiv a$ (modulo $N$), for small values of $|a|$. As we will see, it is often a simple matter to piece together solutions of this congruence to obtain solutions of (18). Now if $x^2 = a + kNd^2$ for some $k$ and $d$, with small $|a|$, the fraction $x/d$ is a good approximation to $\sqrt{kN}$; conversely, if $x/d$ is an especially good approximation to $\sqrt{kN}$, the difference $|x^2 - kNd^2|$ will be small. This observation suggests looking at the continued fraction expansion of $\sqrt{kN}$, since we have seen in Eq. 4.5.3–(12) and exercise 4.5.3–42 that continued fractions yield good rational approximations.

Continued fractions for quadratic irrationalities have many pleasant properties, which are proved in exercise 4.5.3–12. The algorithm below makes use of these properties to derive solutions to the congruence
$$x^2 \equiv (-1)^{e_0} p_1^{e_1} p_2^{e_2} \ldots p_m^{e_m} \text{ (modulo $N$)}. \tag{19}$$
Here we use a fixed set of small primes $p_1 = 2$, $p_2 = 3$, $\ldots$, up to $p_m$; only primes $p$ such that either $p = 2$ or $(kN)^{(p-1)/2} \bmod p \le 1$ should appear in this list, since other primes will never be factors of the numbers generated by the algorithm (see exercise 14). If $(x_1, e_{01}, e_{11}, \ldots, e_{m1})$, $\ldots$, $(x_r, e_{0r}, e_{1r}, \ldots, e_{mr})$ are solutions of (19) such that the vector sum
$$(e_{01}, e_{11}, \ldots, e_{m1}) + \cdots + (e_{0r}, e_{1r}, \ldots, e_{mr}) = (2e_0', 2e_1', \ldots, 2e_m') \tag{20}$$
is *even* in each component, then
$$x = (x_1 \ldots x_r) \bmod N, \qquad y = \bigl((-1)^{e_0'} p_1^{e_1'} \ldots p_m^{e_m'}\bigr) \bmod N \tag{21}$$
yields a solution to (18), except for the possibility that $x \equiv \pm y$. Condition (20) essentially says that the vectors are linearly dependent modulo $2$, so we must have a solution to (20) if we have found at least $m + 2$ solutions to (19).

**Algorithm E** (*Factoring via continued fractions*). Given a positive integer $N$ and a positive integer $k$ such that $kN$ is not a perfect square, this algorithm attempts to discover solutions to the congruence (19) for a given sequence of primes $p_1, \ldots, p_m$, by analyzing the convergents of the continued fraction for $\sqrt{kN}$. (Another algorithm, which uses the outputs to discover factors of $N$, is the subject of exercise 12.)

<!-- [Vol. 2 | Book Page 398 | PDF Page 410] -->
**Table 1**
AN ILLUSTRATION OF ALGORITHM E
$N = 197209$, $k = 1$, $m = 3$, $p_1 = 2$, $p_2 = 3$, $p_3 = 5$

$$\begin{array}{lrrrrrrl}
\hline
& U & V & A & P & S & T & \multicolumn{1}{c}{\text{Output}} \\
\hline
\text{After E1:} & 888 & 1 & 0 & 444 & 0 & \text{---} & \\
\text{After E4:} & 876 & 73 & 12 & 444 & 1 & 73 & \\
\text{After E4:} & 882 & 145 & 6 & 5329 & 0 & 29 & \\
\text{After E4:} & 857 & 37 & 23 & 32418 & 1 & 37 & \\
\text{After E4:} & 751 & 720 & 1 & 159316 & 0 & 1 & 159316^2 \equiv +2^4 \cdot 3^2 \cdot 5^1 \\
\text{After E4:} & 852 & 143 & 5 & 191734 & 1 & 143 & \\
\text{After E4:} & 681 & 215 & 3 & 131941 & 0 & 43 & \\
\text{After E4:} & 863 & 656 & 1 & 193139 & 1 & 41 & \\
\text{After E4:} & 883 & 33 & 26 & 127871 & 0 & 11 & \\
\text{After E4:} & 821 & 136 & 6 & 165232 & 1 & 17 & \\
\text{After E4:} & 877 & 405 & 2 & 133218 & 0 & 1 & 133218^2 \equiv +2^0 \cdot 3^4 \cdot 5^1 \\
\text{After E4:} & 875 & 24 & 36 & 37250 & 1 & 1 & \phantom{0}37250^2 \equiv -2^3 \cdot 3^1 \cdot 5^0 \\
\text{After E4:} & 490 & 477 & 1 & 93755 & 0 & 53 & \\
\hline
\end{array}$$

- **E1.** [Initialize.] Set $D \leftarrow kN$, $R \leftarrow \lfloor\sqrt{D}\,\rfloor$, $R' \leftarrow 2R$, $U \leftarrow U' \leftarrow R'$, $V \leftarrow 1$, $V' \leftarrow D - R^2$, $P \leftarrow R$, $P' \leftarrow 1$, $A \leftarrow 0$, $S \leftarrow 0$. (This algorithm follows the general procedure of exercise 4.5.3–12, finding the continued fraction expansion of $\sqrt{kN}$. The variables $U, U', V, V', P, P', A$, and $S$ represent, respectively, what that exercise calls $R + U_n$, $R + U_{n-1}$, $V_n$, $V_{n-1}$, $p_n \bmod N$, $p_{n-1} \bmod N$, $A_n$, and $n \bmod 2$. We will always have $0 < V \le U \le R'$, so the highest precision is needed only for $P$ and $P'$.)
- **E2.** [Advance $U, V, S$.] Set $T \leftarrow V$, $V \leftarrow A(U' - U) + V'$, $V' \leftarrow T$, $A \leftarrow \lfloor U/V \rfloor$, $U' \leftarrow U$, $U \leftarrow R' - (U \bmod V)$, $S \leftarrow 1 - S$.
- **E3.** [Factor $V$.] (Now we have $P^2 - kNQ^2 = (-1)^S V$, for some $Q$ relatively prime to $P$, by exercise 4.5.3–12(c).) Set $(e_0, e_1, \ldots, e_m) \leftarrow (S, 0, \ldots, 0)$, $T \leftarrow V$. Now do the following, for $1 \le j \le m$: If $T \bmod p_j = 0$, set $T \leftarrow T/p_j$ and $e_j \leftarrow e_j + 1$, and repeat this process until $T \bmod p_j \ne 0$.
- **E4.** [Solution?] If $T = 1$, output the values $(P, e_0, e_1, \ldots, e_m)$, which comprise a solution to (19). (If enough solutions have been generated, we may terminate the algorithm now.)
- **E5.** [Advance $P, P'$.] If $V \ne 1$, set $T \leftarrow P$, $P \leftarrow (AP + P') \bmod N$, $P' \leftarrow T$, and return to step E2. Otherwise the continued fraction process has started to repeat its cycle, except perhaps for $S$, so the algorithm terminates. (The cycle will usually be so long that this doesn't happen.) $\blacksquare$

We can illustrate the application of Algorithm E to relatively small numbers by considering the case $N = 197209$, $k = 1$, $m = 3$, $p_1 = 2$, $p_2 = 3$, $p_3 = 5$. The computation begins as shown in Table 1.

Continuing the computation gives $25$ outputs in the first $100$ iterations; in other words, the algorithm is finding solutions quite rapidly. But some of the solutions are trivial. For example, if the computation above were continued $14$

<!-- [Vol. 2 | Book Page 399 | PDF Page 411] -->
more times, we would obtain the output $197197^2 \equiv 2^4 \cdot 3^2 \cdot 5^0$, which is of no interest since $197197 \equiv -12$. The first two solutions above are already enough to complete the factorization: We have found that
$$(159316 \cdot 133218)^2 \equiv (2^2 \cdot 3^3 \cdot 5^1)^2 \text{ (modulo $197209$)};$$
thus (18) holds with $x = (159316 \cdot 133218) \bmod 197209 = 126308$, $y = 540$. By Euclid's algorithm, $\gcd(126308 - 540, 197209) = 199$; hence we obtain the pretty factorization
$$197209 = 199 \cdot 991.$$

We can get some understanding of why Algorithm E factors large numbers so successfully by considering a heuristic analysis of its running time, following unpublished ideas that R. Schroeppel communicated to the author in 1975. Let us assume for convenience that $k = 1$. The number of outputs needed to produce a factorization of $N$ will be roughly proportional to the number $m$ of small primes being cast out. Each execution of step E3 takes about order $m \log N$ units of time, so the total running time will be roughly proportional to $m^2 \log N / P$, where $P$ is the probability of a successful output per iteration. If we make the conservative assumption that $V$ is randomly distributed between $0$ and $2\sqrt{N}$, the probability $P$ is $(2\sqrt{N}\,)^{-1}$ times the number of integers $< 2\sqrt{N}$ whose prime factors are all in the set $\{p_1, \ldots, p_m\}$. Exercise 29 gives a lower bound for $P$, from which we conclude that the running time is at most of order
$$\frac{2\sqrt{N}\, m^2 \log N}{m^r / r!}, \qquad \text{where } r = \left\lfloor \frac{\log 2\sqrt{N}}{\log p_m} \right\rfloor. \tag{22}$$
If we let $\ln m$ be approximately $\frac{1}{2}\sqrt{\ln N \ln\ln N}$, we have $r \approx \sqrt{\ln N / \ln\ln N} - 1$, assuming that $p_m = O(m \log m)$, so formula (22) reduces to
$$\exp\Bigl(2\sqrt{(\ln N)(\ln\ln N)} + O\bigl((\log N)^{1/2} (\log\log N)^{-1/2} (\log\log\log N)\bigr)\Bigr).$$
Stating this another way, the running time of Algorithm E is expected to be at most $N^{\epsilon(N)}$ under reasonably plausible assumptions, where the exponent $\epsilon(N) \approx 2\sqrt{\ln\ln N / \ln N}$ goes to $0$ as $N \to \infty$.

When $N$ is in a practical range, we should of course be careful not to take such asymptotic estimates too seriously. For example, if $N = 10^{50}$ we have $N^{1/\alpha} = (\lg N)^\alpha$ when $\alpha \approx 4.75$, and the same relation holds for $\alpha \approx 8.42$ when $N = 10^{200}$. The function $N^{\epsilon(N)}$ has an order of growth that is sort of a cross between $N^{1/\alpha}$ and $(\lg N)^\alpha$; but all three of these forms are about the same, unless $N$ is intolerably large. Extensive computational experiments by M. C. Wunderlich have shown that a well-tuned version of Algorithm E performs much better than our estimate would indicate [see *Lecture Notes in Math.* **751** (1979), 328–342]; although $2\sqrt{\ln\ln N / \ln N} \approx .41$ when $N = 10^{50}$, he obtained running times of about $N^{0.15}$ while factoring thousands of numbers in the range $10^{13} \le N \le 10^{42}$.

Algorithm E begins its attempt to factorize $N$ by essentially replacing $N$ by $kN$, and this is a rather curious way to proceed (if not downright stupid).

<!-- [Vol. 2 | Book Page 400 | PDF Page 412] -->
"Excuse me, do you mind if I multiply your number by $3$ before I try to factor it?" Nevertheless, it turns out to be a good idea, since certain values of $k$ will make the $V$ numbers potentially divisible by more small primes, hence they will be more likely to factor completely in step E3. On the other hand, a large value of $k$ will make the $V$ numbers larger, hence they will be less likely to factor completely; we want to balance these tendencies by choosing $k$ wisely. Consider, for example, the divisibility of $V$ by powers of $5$. We have $P^2 - kNQ^2 = (-1)^S V$ in step E3, so if $5$ divides $V$ we have $P^2 \equiv kNQ^2$ (modulo $5$). In this congruence $Q$ cannot be a multiple of $5$, since it is relatively prime to $P$, so we may write $(P/Q)^2 \equiv kN$ (modulo $5$). If we assume that $P$ and $Q$ are random relatively prime integers, so that the $24$ possible pairs $(P \bmod 5, Q \bmod 5) \ne (0, 0)$ are equally likely, the probability that $5$ divides $V$ is therefore $\frac{4}{24}, \frac{8}{24}, 0, 0$, or $\frac{8}{24}$ according as $kN \bmod 5$ is $0, 1, 2, 3$, or $4$. Similarly the probability that $25$ divides $V$ is $0, \frac{40}{600}, 0, 0, \frac{40}{600}$ respectively, unless $kN$ is a multiple of $25$. In general, given an odd prime $p$ with $(kN)^{(p-1)/2} \bmod p = 1$, we find that $V$ is a multiple of $p^e$ with probability $2/\bigl(p^{e-1}(p + 1)\bigr)$; and the average number of times $p$ divides $V$ comes to $2p/(p^2 - 1)$. This analysis, suggested by R. Schroeppel, suggests that the best choice of $k$ is the value that maximizes
$$\sum_{j=1}^m f(p_j, kN) \log p_j - \frac{1}{2} \log k, \tag{23}$$
where $f$ is the function defined in exercise 28, since this is essentially the expected value of $\ln(\sqrt{N}/T)$ when we reach step E4.

Best results will be obtained with Algorithm E when both $k$ and $m$ are well chosen. The proper choice of $m$ can only be made by experimental testing, since the asymptotic analysis we have made is too crude to give sufficiently precise information, and since a variety of refinements to the algorithm tend to have unpredictable effects. For example, we can make an important improvement by comparing step E3 with Algorithm A: The factoring of $V$ can stop whenever we find $T \bmod p_j \ne 0$ and $\lfloor T/p_j \rfloor \le p_j$, since $T$ will then be either $1$ or prime. If $T$ is a prime greater than $p_m$ (it will be at most $p_m^2 + p_m - 1$ in such a case), we can still output $(P, e_0, \ldots, e_m, T)$, since a complete factorization has been obtained. The second phase of the algorithm will use only those outputs whose prime $T$'s have occurred at least twice. This modification gives the effect of a much longer list of primes, without increasing the factorization time. Wunderlich's experiments indicate that $m \approx 150$ works well in the presence of this refinement, when $N$ is in the neighborhood of $10^{40}$.

Since step E3 is by far the most time-consuming part of the algorithm, Morrison, Brillhart, and Schroeppel have suggested several ways to abort this step when success becomes improbable: (a) Whenever $T$ changes to a single-precision value, continue only if $\lfloor T/p_j \rfloor > p_j$ and $3^{T-1} \bmod T \ne 1$. (b) Give up if $T$ is still $> p_m^2$ after casting out factors $< \frac{1}{10} p_m$. (c) Cast out factors only up to $p_5$, say, for batches of $100$ or so consecutive $V$'s; continue the factorization later, but only on the $V$ from each batch that has produced the

<!-- [Vol. 2 | Book Page 401 | PDF Page 413] -->
smallest residual $T$. (Before casting out the factors up to $p_5$, it is wise to calculate $V \bmod p_1^{f_1} p_2^{f_2} p_3^{f_3} p_4^{f_4} p_5^{f_5}$, where the $f$'s are small enough to make $p_1^{f_1} p_2^{f_2} p_3^{f_3} p_4^{f_4} p_5^{f_5}$ fit in single precision, but large enough to make $V \bmod p_i^{f_i+1} = 0$ unlikely. One single-precision remainder will therefore characterize the value of $V$ modulo five small primes.)

For estimates of the cycle length in the output of Algorithm E, see H. C. Williams, *Math. Comp.* **36** (1981), 593–601.

**\*A theoretical upper bound.** From the standpoint of computational complexity, we would like to know if there is any method of factorization whose expected running time can be proved to be $O(N^{\epsilon(N)})$, where $\epsilon(N) \to 0$ as $N \to \infty$. We have seen that Algorithm E probably has such behavior, but it seems hopeless to find a rigorous proof, because continued fractions are not sufficiently well disciplined. The first proof that a good factorization algorithm exists in this sense was discovered by John Dixon in 1978; Dixon showed, in fact, that it suffices to consider a simplified version of Algorithm E, in which the continued fraction apparatus is removed but the basic idea of (18) remains.

Dixon's method [*Math. Comp.* **36** (1981), 255–260] is simply this, assuming that $N$ is known to have at least two distinct prime factors, and that $N$ is not divisible by the first $m$ primes $p_1, p_2, \ldots, p_m$: Choose a random integer $X$ in the range $0 < X < N$, and let $V = X^2 \bmod N$. If $V = 0$, the number $\gcd(X, N)$ is a proper factor of $N$. Otherwise cast out all of the small prime factors of $V$ as in step E3; in other words, express $V$ in the form
$$V = p_1^{e_1} \ldots p_m^{e_m} T, \tag{24}$$
where $T$ is not divisible by any of the first $m$ primes. If $T = 1$, the algorithm proceeds as in step E4 to output $(X, e_1, \ldots, e_m)$, which represents a solution to (19) with $e_0 = 0$. This process continues with new random values of $X$ until there are sufficiently many outputs to discover a factor of $N$ by the method of exercise 12.

In order to analyze this algorithm, we want to find bounds on (a) the probability that a random $X$ will yield an output, and (b) the probability that a large number of outputs will be required before a factor is found. Let $P(m, N)$ be the probability (a), namely the probability that $T = 1$ when $X$ is chosen at random. After $M$ values of $X$ have been tried, we will obtain $M P(m, N)$ outputs, on the average; and the number of outputs has a binomial distribution, so the standard deviation is less than the square root of the mean. The probability (b) is fairly easy to deal with, since exercise 13 proves that the algorithm needs more than $m + k$ outputs with probability $\le 2^{-k}$.

Exercise 30 proves that $P(m, N) \ge m^r / (r!\,N)$ when $r = 2\lfloor\log N / (2\log p_m)\rfloor$, so we can estimate the running time almost as we did in (22) but with the quantity $2\sqrt{N}$ replaced by $N$. This time we choose
$$r = \sqrt{2\ln N / \ln\ln N} + \theta,$$
where $|\theta| \le 1$ and $r$ is even, and we choose $m$ so that
$$r = \ln N / \ln p_m + O(1/\log\log N);$$

<!-- [Vol. 2 | Book Page 402 | PDF Page 414] -->
this means
$$\begin{aligned}
\ln p_m &= \sqrt{\frac{\ln N \ln\ln N}{2}} - \frac{\theta}{2} \ln\ln N + O(1), \\
\ln m = \ln \pi(p_m) &= \ln p_m - \ln\ln p_m + O(1/\log p_m) \\
&= \sqrt{\frac{\ln N \ln\ln N}{2}} - \frac{\theta + 1}{2} \ln\ln N + O(\log\log\log N), \\
\frac{m^r}{r!\,N} &= \exp\bigl(-\sqrt{2\ln N \ln\ln N} + O(r\log\log\log N)\bigr).
\end{aligned}$$
We will choose $M$ so that $M m^r / (r!\,N) \ge 4m$; thus the expected number of outputs $M P(m, N)$ will be at least $4m$. The running time of the algorithm is of order $M m \log N$, plus $O(m^3)$ steps for exercise 12; it turns out that $O(m^3)$ is less than $M m \log N$, which is
$$\exp\Bigl(\sqrt{8(\ln N)(\ln\ln N)} + O\bigl((\log N)^{1/2} (\log\log N)^{-1/2} (\log\log\log N)\bigr)\Bigr).$$
The probability that this method fails to find a factor is negligibly small, since the probability is at most $e^{-m/2}$ that fewer than $2m$ outputs are obtained (see exercise 31), while the probability is at most $2^{-m}$ that no factors are found from the first $2m$ outputs, and $m \gg \ln N$. We have proved the following slight strengthening of Dixon's original theorem:

**Theorem D.** *There is an algorithm whose running time is $O(N^{\epsilon(N)})$, where $\epsilon(N) = c\sqrt{\ln\ln N / \ln N}$ and $c$ is any constant greater than $\sqrt{8}$, that finds a nontrivial factor of $N$ with probability $1 - O(1/N)$, whenever $N$ has at least two distinct prime divisors.* $\blacksquare$

**Other approaches.** Another factorization technique was suggested by John M. Pollard [*Proc. Cambridge Phil. Soc.* **76** (1974), 521–528], who gave a practical way to discover prime factors $p$ of $N$ when $p - 1$ has no large prime factors. The latter algorithm (see exercise 19) is probably the first thing to try after Algorithms A and B have run too long on a large $N$.

A survey paper by R. K. Guy, written in collaboration with J. H. Conway, *Congressus Numerantium* **16** (1976), 49–89, gave a unique perspective on the developments up till that time. Guy stated, "I shall be surprised if anyone regularly factors numbers of size $10^{80}$ without special form during the present century"; and he was indeed destined to be surprised many times during the next $20$ years.

Tremendous advances in factorization techniques for large numbers were made during the 1980s, beginning with Carl Pomerance's *quadratic sieve method* of 1981 [see *Lecture Notes in Comp. Sci.* **209** (1985), 169–182]. Then Hendrik Lenstra devised the *elliptic curve method* [*Annals of Math.* **126** (1987), 649–673], which heuristically is expected to take about $\exp\bigl(\sqrt{(2 + \epsilon)(\ln p)(\ln\ln p)}\,\bigr)$ multiplications to find a prime factor $p$. This is asymptotically the square root of the running time in our estimate for Algorithm E when $p \approx \sqrt{N}$, and it becomes even better when $N$ has relatively small prime factors.

<!-- [Vol. 2 | Book Page 403 | PDF Page 415] -->
John Pollard came back in 1988 with another new technique, which has become known as the *number field sieve*; see *Lecture Notes in Math.* **1554** (1993) for a series of papers about this method, which is the current champion for factoring extremely large integers. Its running time is predicted to be of order
$$\exp\bigl((64/9 + \epsilon)^{1/3} (\ln N)^{1/3} (\ln\ln N)^{2/3}\bigr) \tag{25}$$
as $N \to \infty$. The crossover point at which a well-tuned version of the number field sieve begins to beat a well-tuned version of the quadratic sieve appears to be at $N \approx 10^{112}$, according to A. K. Lenstra.

Details of the new methods are beyond the scope of this book, but we can get an idea of their effectiveness by noting some of the early success stories in which unfactored Fermat numbers of the form $2^{2^k} + 1$ were cracked. For example, the factorization
$$\begin{aligned}
2^{512} + 1 &= 2424833 \cdot {} \\
&\qquad 7455602825647884208337395736200454918783366342657 \cdot p_{99}
\end{aligned}$$
was found by the number field sieve, after four months of computation that occupied otherwise idle time on about $700$ workstations [Lenstra, Lenstra, Manasse, and Pollard, *Math. Comp.* **61** (1993), 319–349; **64** (1995), 1357]; here $p_{99}$ denotes a $99$-digit prime number. The next Fermat number has twice as many digits, but it yielded to the elliptic curve method on October 20, 1995:
$$\begin{aligned}
2^{1024} + 1 &= 45592577 \cdot 6487031809 \cdot {} \\
&\qquad 4659775785220018543264560743076778192897 \cdot p_{252}.
\end{aligned}$$
[Richard Brent, *Math. Comp.* **67** (1998), to appear.] In fact, Brent had already used the elliptic curve method to resolve the next case as early as 1988:
$$\begin{aligned}
2^{2048} + 1 &= 319489 \cdot 974849 \cdot {} \\
&\qquad 167988556341760475137 \cdot 3560841906445833920513 \cdot p_{564};
\end{aligned}$$
by a stroke of good luck, all but one of the prime factors was $< 10^{22}$, so the elliptic curve method was a winner.

What about $2^{4096} + 1$? At present, that number seems completely out of reach. It has five factors $< 10^{16}$, but the unfactored residual has $1187$ decimal digits. The next case, $2^{8192} + 1$, has four known factors $< 10^{27}$ [Crandall and Fagin, *Math. Comp.* **62** (1994), 321; Brent, Crandall, Dilcher, and van Halewyn, to appear] and a huge unfactored residual.

**Secret factors.** Worldwide interest in the problem of factorization increased dramatically in 1977, when R. L. Rivest, A. Shamir, and L. Adleman discovered a way to encode messages that can apparently be decoded only by knowing the factors of a large number $N$, even though the method of encoding is known to everyone. Since a significant number of the world's greatest mathematicians have been unable to find efficient methods of factoring, this scheme [*CACM* **21** (1978), 120–126] almost certainly provides a secure way to protect confidential data and communications in computer networks.

<!-- [Vol. 2 | Book Page 404 | PDF Page 416] -->
Let us imagine a small electronic device called an *RSA box* that has two large prime numbers $p$ and $q$ stored in its memory. We will assume that $p - 1$ and $q - 1$ are not divisible by $3$. The RSA box is connected somehow to a computer, and it has told the computer the product $N = pq$; however, no human being will be able to discover the values of $p$ and $q$ except by factoring $N$, since the RSA box is cleverly designed to self-destruct if anybody tries to tamper with it. In other words, it will erase its memory if it is jostled or if it is subjected to any radiation that could change or read out the data stored inside. Furthermore, the RSA box is sufficiently reliable that it never needs to be maintained; we simply would discard it and buy another, if an emergency arose or if it wore out. The prime factors $p$ and $q$ were generated by the RSA box itself, using some scheme based on truly random phenomena in nature like cosmic rays. The important point is that *nobody* knows $p$ or $q$, not even a person or organization that owns or has access to this RSA box; there is no point in bribing or blackmailing anyone or holding anybody hostage in order to discover $N$'s factors.

To send a secret message to the owner of an RSA box whose product number is $N$, you break the message up into a sequence of numbers $(x_1, \ldots, x_k)$, where each $x_i$ is between $0$ and $N$; then you transmit the numbers
$$(x_1^3 \bmod N, \, \ldots, \, x_k^3 \bmod N).$$
The RSA box, knowing $p$ and $q$, can decode the message, because it has precomputed a number $d < N$ such that $3d \equiv 1$ $\bigl(\text{modulo }(p - 1)(q - 1)\bigr)$; it can now compute $(x^3)^d \bmod N = x$ in a reasonable amount of time, using the method of Section 4.6.3. Naturally the RSA box keeps this magic number $d$ to itself; in fact, the RSA box might choose to remember only $d$ instead of $p$ and $q$, because its only duties after having computed $N$ are to protect its secrets and to take cube roots $\bmod N$.

Such an encoding scheme is ineffective if $x < \sqrt[3]{N}$, since $x^3 \bmod N = x^3$ and the cube root will easily be found. The logarithmic law of leading digits in Section 4.2.4 implies that the leading place $x_1$ of a $k$-place message $(x_1, \ldots, x_k)$ will be less than $\sqrt[3]{N}$ about $\frac{1}{3}$ of the time, so this is a problem that needs to be resolved. Exercise 32 presents one way to avoid the difficulty.

The security of the RSA encoding scheme relies on the fact that nobody has been able to discover how to take cube roots $\bmod N$ without knowing $N$'s factors. It seems likely that no such method will be found, but we cannot be absolutely sure. So far all that can be said for certain is that all of the ordinary ways to discover cube roots will fail. For example, there is essentially no point in trying to compute the number $d$ as a function of $N$; the reason is that if $d$ is known, or in fact if any number $m$ of reasonable size is known such that $x^m \bmod N = 1$ holds for a significant number of $x$'s, then we can find the factors of $N$ in a few more steps (see exercise 34). Thus, any method of attack based explicitly or implicitly on finding such an $m$ can be no better than factoring.

Some precautions are necessary, however. If the same message is sent to three different people on a computer network, a person who knows $x^3$ modulo $N_1$, $N_2$, and $N_3$ could reconstruct $x^3 \bmod N_1 N_2 N_3 = x^3$ by the Chinese remainder

<!-- [Vol. 2 | Book Page 405 | PDF Page 417] -->
theorem, so $x$ would no longer be a secret. In fact, even if a "time-stamped" message $(2^{\lceil\lg t_i\rceil} x + t_i)^3 \bmod N_i$ is sent to seven different people, with known or guessable $t_i$, the value of $x$ can be deduced (see exercise 44). Therefore some cryptographers have recommended encoding with the exponent $2^{16} + 1 = 65537$ instead of $3$; this exponent is prime, and the computation of $x^{65537} \bmod N$ takes only about $8.5$ times as long as the computation of $x^3 \bmod N$. [*CCITT Recommendations Blue Book* (Geneva: International Telecommunication Union, 1989), Fascicle VIII.8, Recommendation X.509, Annex C, pages 74–76.] The original proposal of Rivest, Shamir, and Adleman was to encode $x$ by $x^a \bmod N$ where $a$ is any exponent prime to $\varphi(N)$, not just $a = 3$; in practice, however, we prefer an exponent for which encoding is faster than decoding.

The numbers $p$ and $q$ shouldn't merely be "random" primes in order to make the RSA scheme effective. We have mentioned that $p - 1$ and $q - 1$ should not be divisible by $3$, since we want to ensure that unique cube roots exist modulo $N$. Another condition is that $p - 1$ should have at least one very large prime factor, and so should $q - 1$; otherwise $N$ can be factored using the algorithm of exercise 19. In fact, that algorithm essentially relies on finding a fairly small number $m$ with the property that $x^m \bmod N$ is frequently equal to $1$, and we have just seen that such an $m$ is dangerous. When $p - 1$ and $q - 1$ have large prime factors $p_1$ and $q_1$, the theory in exercise 34 implies that $m$ is either a multiple of $p_1 q_1$ (hence $m$ will be hard to discover) or the probability that $x^m \equiv 1$ will be less than $1/p_1 q_1$ (hence $x^m \bmod N$ will almost never be $1$). Besides this condition, we don't want $p$ and $q$ to be close to each other, lest Algorithm D succeed in discovering them; in fact, we don't want the ratio $p/q$ to be near a simple fraction, otherwise Lehman's generalization of Algorithm C could find them.

The following procedure for generating $p$ and $q$ is almost surely unbreakable: Start with a truly random number $p_0$ between, say, $10^{80}$ and $10^{81}$. Search for the first prime number $p_1$ greater than $p_0$; this will require testing about $\frac{1}{2}\ln p_0 \approx 90$ odd numbers, and it will be sufficient to have $p_1$ a "probable prime" with probability $> 1 - 2^{-100}$ after $50$ trials of Algorithm P. Then choose another truly random number $p_2$ between, say, $10^{39}$ and $10^{40}$. Search for the first prime number $p$ of the form $kp_1 + 1$ where $k \ge p_2$, $k$ is even, and $k \equiv p_1$ (modulo $3$). This will require testing about $\frac{1}{3}\ln p_1 p_2 \approx 90$ numbers before a prime $p$ is found. The prime $p$ will be about $120$ digits long; a similar construction can be used to find a prime $q$ about $130$ digits long. For extra security, it is probably advisable to check that neither $p + 1$ nor $q + 1$ consists entirely of rather small prime factors (see exercise 20). The product $N = pq$, whose order of magnitude will be about $10^{250}$, now meets all of our requirements, and it is inconceivable at this time that such an $N$ could be factored.

For example, suppose we knew a method that could factor a $250$-digit number $N$ in $N^{0.1}$ microseconds. This amounts to $10^{25}$ microseconds, and there are only $31{,}556{,}952{,}000{,}000\;\mu\text{s}$ per year, so we would need more than $3 \times 10^{11}$ years of CPU time to complete the factorization. Even if a government agency purchased $10$ billion computers and set them all to working on this problem, it would take more than $31$ years before one of them would crack $N$ into factors;

<!-- [Vol. 2 | Book Page 406 | PDF Page 418] -->
meanwhile the fact that the government had purchased so many specialized machines would leak out, and people would start using $300$-digit $N$'s.

Since the encoding method $x \mapsto x^3 \bmod N$ is known to everyone, there are additional advantages besides the fact that the code can be cracked only by the RSA box. Such "public key" systems were first considered by W. Diffie and M. E. Hellman in *IEEE Trans.* **IT-22** (1976), 644–654. As an example of what can be done when the encoding method is public knowledge, suppose that Alice wants to communicate with Bob via electronic mail, and suppose each of them wants the letters to be *signed* so that the receiver can be sure that nobody else is forging any messages. Let $E_A(M)$ be the encoding function for messages $M$ sent to Alice, let $D_A(M)$ be the decoding done by Alice's RSA box, and let $E_B(M)$, $D_B(M)$ be the corresponding encoding and decoding functions for Bob's RSA box. Then Alice can send a signed message by affixing her name and the date to some confidential message, then transmitting $E_B\bigl(D_A(M)\bigr)$ to Bob, using her machine to compute $D_A(M)$. When Bob gets this message, his RSA box converts it to $D_A(M)$, and he knows $E_A$ so he can compute $M = E_A\bigl(D_A(M)\bigr)$. This should convince him that the message did indeed come from Alice; nobody else could have sent the message $D_A(M)$. (Well, Bob himself now knows $D_A(M)$, so he could impersonate Alice by passing $E_X\bigl(D_A(M)\bigr)$ to Xavier. To defeat any such attempted forgery, the content of $M$ should clearly indicate that it is for Bob's eyes only.)

We might ask, how do Alice and Bob know each other's encoding functions $E_A$ and $E_B$? It wouldn't do simply to have them stored in a public file, since some Charlie could tamper with that file, substituting an $N$ that he has computed by himself; Charlie could then surreptitiously intercept and decode a private message before Alice or Bob would discover that something is amiss. The solution is to keep the product numbers $N_A$ and $N_B$ in a special public directory that has its own RSA box and its own widely publicized product number $N_D$. When Alice wants to know how to communicate with Bob, she asks the directory for Bob's product number; the directory computer sends her a *signed* message giving the value of $N_B$. Nobody can forge such a message, so it must be legitimate.

An interesting alternative to the RSA scheme has been proposed by Michael Rabin [MIT Lab. for Comp. Sci., report TR-212 (1979)], who suggests encoding by the function $x^2 \bmod N$ instead of $x^3 \bmod N$. In this case the decoding mechanism, which we can call a SQRT box, returns four different messages; the reason is that four different numbers have the same square modulo $N$, namely $x$, $-x$, $fx \bmod N$, and $(-fx) \bmod N$, where
$$f = (p^{q-1} - q^{p-1}) \bmod N.$$
If we agree in advance that $x$ is even, or that $x < \frac{1}{2}N$, then the ambiguity drops to two messages, presumably only one of which makes any sense. The ambiguity can in fact be eliminated entirely, as shown in exercise 35. Rabin's scheme has the important property that it is provably as difficult to find square roots $\bmod N$ as to find the factorization $N = pq$; for by taking the square root of $x^2 \bmod N$ when $x$ is chosen at random, we have a 50-50 chance of finding a value $y$ such

<!-- [Vol. 2 | Book Page 407 | PDF Page 419] -->
that
$$x^2 \equiv y^2 \qquad \text{and} \qquad x \not\equiv \pm y,$$
after which $\gcd(x - y, N) = p$ or $q$. However, the system has a fatal flaw that does not seem to be present in the RSA scheme (see exercise 33): Anyone with access to a SQRT box can easily determine the factors of its $N$. This not only permits cheating by dishonest employees, or threats of extortion, it also allows people to reveal their $p$ and $q$, after which they might claim that their "signature" on some transmitted document was a forgery. Thus it is clear that the goal of secure communication leads to subtle problems quite different from those we usually face in the design and analysis of algorithms.

**The largest known primes.** We have discussed several computational methods elsewhere in this book that require the use of large prime numbers, and the techniques just described can be used to discover primes of up to, say, $25$ digits or fewer, with relative ease. Table 2 shows the ten largest primes that are less than the word size of typical computers. (Some other useful primes appear in the answers to exercises 3.2.1.2–22 and 4.6.4–57.)

Actually much larger primes of special forms are known, and it is occasionally important to find primes that are as large as possible. Let us therefore conclude this section by investigating the interesting manner in which the largest explicitly known primes have been discovered. Such primes are of the form $2^n - 1$, for various special values of $n$, and so they are especially suited to certain applications of binary computers.

A number of the form $2^n - 1$ cannot be prime unless $n$ is prime, since $2^{uv} - 1$ is divisible by $2^u - 1$. In 1644, Marin Mersenne astonished his contemporaries by stating, in essence, that the numbers $2^p - 1$ are prime for $p = 2, 3, 5, 7, 13, 17, 19, 31, 67, 127, 257$, and for no other $p$ less than $257$. (This statement appeared in connection with a discussion of perfect numbers in the preface to his *Cogitata Physico-Mathematica*. Curiously, he also made the following remark: "To tell if a given number of $15$ or $20$ digits is prime or not, all time would not suffice for the test, whatever use is made of what is already known.") Mersenne, who had corresponded frequently with Fermat, Descartes, and others about similar topics in previous years, gave no proof of his assertions, and for over $200$ years nobody knew whether he was correct. Euler showed that $2^{31} - 1$ is prime in 1772, after having tried unsuccessfully to prove this in previous years. About $100$ years later, É. Lucas discovered that $2^{127} - 1$ is prime, but $2^{67} - 1$ was questionable; therefore Mersenne might not be completely accurate. Then I. M. Pervushin proved in 1883 that $2^{61} - 1$ is prime [see *Istoriko-Mat. Issledovaniĭa* **6** (1953), 559], and this touched off speculation that Mersenne had only made a copying error, writing $67$ for $61$. Eventually other errors in Mersenne's statement were discovered; R. E. Powers [*AMM* **18** (1911), 195] showed that $2^{89} - 1$ is prime, as had been conjectured by some earlier writers, and three years later he proved that $2^{107} - 1$ also is prime. M. Kraitchik found in 1922 that $2^{257} - 1$ is *not* prime [see his *Recherches sur la Théorie des Nombres* (Paris: 1924), 21]; computational errors may have crept in to his calculations, but his conclusion has turned out to be correct.

<!-- [Vol. 2 | Book Page 408 | PDF Page 420] -->
**Table 2**
USEFUL PRIME NUMBERS

$$\begin{array}{lrrrrrrrrrr}
\hline
N & a_1 & a_2 & a_3 & a_4 & a_5 & a_6 & a_7 & a_8 & a_9 & a_{10} \\
\hline
2^{15} & 19 & 49 & 51 & 55 & 61 & 75 & 81 & 115 & 121 & 135 \\
2^{16} & 15 & 17 & 39 & 57 & 87 & 89 & 99 & 113 & 117 & 123 \\
2^{17} & 1 & 9 & 13 & 31 & 49 & 61 & 63 & 85 & 91 & 99 \\
2^{18} & 5 & 11 & 17 & 23 & 33 & 35 & 41 & 65 & 75 & 93 \\
2^{19} & 1 & 19 & 27 & 31 & 45 & 57 & 67 & 69 & 85 & 87 \\
2^{20} & 3 & 5 & 17 & 27 & 59 & 69 & 129 & 143 & 153 & 185 \\
2^{21} & 9 & 19 & 21 & 55 & 61 & 69 & 105 & 111 & 121 & 129 \\
2^{22} & 3 & 17 & 27 & 33 & 57 & 87 & 105 & 113 & 117 & 123 \\
2^{23} & 15 & 21 & 27 & 37 & 61 & 69 & 135 & 147 & 157 & 159 \\
2^{24} & 3 & 17 & 33 & 63 & 75 & 77 & 89 & 95 & 117 & 167 \\
2^{25} & 39 & 49 & 61 & 85 & 91 & 115 & 141 & 159 & 165 & 183 \\
2^{26} & 5 & 27 & 45 & 87 & 101 & 107 & 111 & 117 & 125 & 135 \\
2^{27} & 39 & 79 & 111 & 115 & 135 & 187 & 199 & 219 & 231 & 235 \\
2^{28} & 57 & 89 & 95 & 119 & 125 & 143 & 165 & 183 & 213 & 273 \\
2^{29} & 3 & 33 & 43 & 63 & 73 & 75 & 93 & 99 & 121 & 133 \\
2^{30} & 35 & 41 & 83 & 101 & 105 & 107 & 135 & 153 & 161 & 173 \\
2^{31} & 1 & 19 & 61 & 69 & 85 & 99 & 105 & 151 & 159 & 171 \\
2^{32} & 5 & 17 & 65 & 99 & 107 & 135 & 153 & 185 & 209 & 267 \\
2^{33} & 9 & 25 & 49 & 79 & 105 & 285 & 301 & 303 & 321 & 355 \\
2^{34} & 41 & 77 & 113 & 131 & 143 & 165 & 185 & 207 & 227 & 281 \\
2^{35} & 31 & 49 & 61 & 69 & 79 & 121 & 141 & 247 & 309 & 325 \\
2^{36} & 5 & 17 & 23 & 65 & 117 & 137 & 159 & 173 & 189 & 233 \\
2^{37} & 25 & 31 & 45 & 69 & 123 & 141 & 199 & 201 & 351 & 375 \\
2^{38} & 45 & 87 & 107 & 131 & 153 & 185 & 191 & 227 & 231 & 257 \\
2^{39} & 7 & 19 & 67 & 91 & 135 & 165 & 219 & 231 & 241 & 301 \\
2^{40} & 87 & 167 & 195 & 203 & 213 & 285 & 293 & 299 & 389 & 437 \\
2^{41} & 21 & 31 & 55 & 63 & 73 & 75 & 91 & 111 & 133 & 139 \\
2^{42} & 11 & 17 & 33 & 53 & 65 & 143 & 161 & 165 & 215 & 227 \\
2^{43} & 57 & 67 & 117 & 175 & 255 & 267 & 291 & 309 & 319 & 369 \\
2^{44} & 17 & 117 & 119 & 129 & 143 & 149 & 287 & 327 & 359 & 377 \\
2^{45} & 55 & 69 & 81 & 93 & 121 & 133 & 139 & 159 & 193 & 229 \\
2^{46} & 21 & 57 & 63 & 77 & 167 & 197 & 237 & 287 & 305 & 311 \\
2^{47} & 115 & 127 & 147 & 279 & 297 & 339 & 435 & 541 & 619 & 649 \\
2^{48} & 59 & 65 & 89 & 93 & 147 & 165 & 189 & 233 & 243 & 257 \\[4pt]
2^{59} & 55 & 99 & 225 & 427 & 517 & 607 & 649 & 687 & 861 & 871 \\
2^{60} & 93 & 107 & 173 & 179 & 257 & 279 & 369 & 395 & 399 & 453 \\
2^{63} & 25 & 165 & 259 & 301 & 375 & 387 & 391 & 409 & 457 & 471 \\
2^{64} & 59 & 83 & 95 & 179 & 189 & 257 & 279 & 323 & 353 & 363 \\[4pt]
10^6 & 17 & 21 & 39 & 41 & 47 & 69 & 83 & 93 & 117 & 137 \\
10^7 & 9 & 27 & 29 & 57 & 63 & 69 & 71 & 93 & 99 & 111 \\
10^8 & 11 & 29 & 41 & 59 & 69 & 153 & 161 & 173 & 179 & 213 \\
10^9 & 63 & 71 & 107 & 117 & 203 & 239 & 243 & 249 & 261 & 267 \\
10^{10} & 33 & 57 & 71 & 119 & 149 & 167 & 183 & 213 & 219 & 231 \\
10^{11} & 23 & 53 & 57 & 93 & 129 & 149 & 167 & 171 & 179 & 231 \\
10^{12} & 11 & 39 & 41 & 63 & 101 & 123 & 137 & 143 & 153 & 233 \\
10^{16} & 63 & 83 & 113 & 149 & 183 & 191 & 329 & 357 & 359 & 369 \\
\hline
\end{array}$$

The ten largest primes less than $N$ are $N - a_1$, $\ldots$, $N - a_{10}$.

<!-- [Vol. 2 | Book Page 409 | PDF Page 421] -->
Numbers of the form $2^p - 1$ are now called *Mersenne numbers*, and it is known that Mersenne primes are obtained for $p$ equal to
$$\begin{gathered}
2, 3, 5, 7, 13, 17, 19, 31, 61, 89, 107, 127, 521, 607, 1279, 2203, 2281, \\
3217, 4253, 4423, 9689, 9941, 11213, 19937, 21701, 23209, 44497, 86243, \\
110503, 132049, 216091, 756839, 859433, 1257787, 1398269, 2976221.
\end{gathered} \tag{26}$$
Most of the entries on the bottom line were found by David Slowinski and associates while testing new supercomputers [see *J. Recreational Math.* **11** (1979), 258–261]; he found $756839$, $859433$, and $1257787$ in collaboration with Paul Gage during the 1990s. However, the two currently largest exponents, $1398269$ and $2976221$, were found respectively by Joel Armengaud and Gordon Spence with off-the-shelf personal computers; they used a program by George Woltman, who launched the Great Internet Mersenne Prime Search project (GIMPS) in 1996. Notice that the prime $8191 = 2^{13} - 1$ does not occur in (26); Mersenne had stated that $2^{8191} - 1$ is prime, and others had conjectured that any Mersenne prime could perhaps be used in the exponent.

The search for large primes has not been systematic, because people have generally tried to set a hard-to-beat world record instead of spending time with smaller exponents; for example, $2^{132049} - 1$ was proved prime in 1983, and $2^{216091} - 1$ in 1984, but the case $2^{110503} - 1$ was not discovered until 1988. Therefore one or more unknown Mersenne primes less than $2^{2976221} - 1$ might still exist. (According to Woltman, all exponents to $1{,}000{,}000$ were checked as of May 26, 1997, and his volunteers are systematically filling the remaining gaps.)

Since $2^{2976221} - 1$ has nearly $900{,}000$ decimal digits, it is clear that some special techniques have been used to prove that such numbers are prime. (In fact, the initial verification of $2^{1257787} - 1$ on April 12, 1996, took less than $8.3$ hours on a Cray T94. The initial verification of $2^{2976221} - 1$ in August, 1997, took $15$ days on a 100 MHz Pentium PC.) An efficient way to test the primality of a given Mersenne number $2^p - 1$ was first devised by É. Lucas [*Amer. J. Math.* **1** (1878), 184–239, 289–321, especially page 316] and improved by D. H. Lehmer [*Annals of Math.* **31** (1930), 419–448, especially page 443]. The Lucas–Lehmer test, which is a special case of the method now used for testing the primality of $n$ when the factors of $n + 1$ are known, is the following:

**Theorem L.** *Let $q$ be an odd prime, and define the sequence $\langle L_n \rangle$ by the rule*
$$L_0 = 4, \qquad L_{n+1} = (L_n^2 - 2) \bmod (2^q - 1). \tag{27}$$
*Then $2^q - 1$ is prime if and only if $L_{q-2} = 0$.*

For example, $2^3 - 1$ is prime since $L_1 = (4^2 - 2) \bmod 7 = 0$. This test is particularly well suited to binary computers, since calculation $\bmod (2^q - 1)$ is so convenient; see Section 4.3.2. Exercise 4.3.2–14 explains how to save time when $q$ is extremely large.

*Proof.* We will prove Theorem L using only very simple principles of number theory, by investigating several features of recurring sequences that are of inde-

<!-- [Vol. 2 | Book Page 410 | PDF Page 422] -->
pendent interest. Consider the sequences $\langle U_n \rangle$ and $\langle V_n \rangle$ defined by
$$\begin{aligned}
U_0 &= 0, & U_1 &= 1, & U_{n+1} &= 4U_n - U_{n-1}; \\
V_0 &= 2, & V_1 &= 4, & V_{n+1} &= 4V_n - V_{n-1}.
\end{aligned} \tag{28}$$
The following equations are readily proved by induction:
$$\begin{aligned}
V_n &= U_{n+1} - U_{n-1}; \tag{29} \\
U_n &= \bigl((2 + \sqrt{3}\,)^n - (2 - \sqrt{3}\,)^n\bigr) / \sqrt{12}; \tag{30} \\
V_n &= (2 + \sqrt{3}\,)^n + (2 - \sqrt{3}\,)^n; \tag{31} \\
U_{m+n} &= U_m U_{n+1} - U_{m-1} U_n. \tag{32}
\end{aligned}$$
Let us now prove an auxiliary result, when $p$ is prime and $e \ge 1$:
$$\text{if} \qquad U_n \equiv 0 \text{ (modulo $p^e$)} \qquad \text{then} \qquad U_{np} \equiv 0 \text{ (modulo $p^{e+1}$)}. \tag{33}$$
This follows from the more general considerations of exercise 3.2.2–11, but a direct proof can be given for sequence (28). Assume that $U_n = b p^e$, $U_{n+1} = a$. By (32) and (28), $U_{2n} = b p^e(2a - 4b p^e) \equiv 2a U_n$ (modulo $p^{e+1}$), while we have $U_{2n+1} = U_{n+1}^2 - U_n^2 \equiv a^2$. Similarly, $U_{3n} = U_{2n+1} U_n - U_{2n} U_{n-1} \equiv 3a^2 U_n$ and $U_{3n+1} = U_{2n+1} U_{n+1} - U_{2n} U_n \equiv a^3$. In general,
$$U_{kn} \equiv k a^{k-1} U_n \qquad \text{and} \qquad U_{kn+1} \equiv a^k \text{ (modulo $p^{e+1}$)},$$
so (33) follows if we take $k = p$.

From formulas (30) and (31) we can obtain other expressions for $U_n$ and $V_n$, expanding $(2 \pm \sqrt{3}\,)^n$ by the binomial theorem:
$$U_n = \sum_k \binom{n}{2k + 1} 2^{n-2k-1} 3^k, \qquad V_n = \sum_k \binom{n}{2k} 2^{n-2k+1} 3^k. \tag{34}$$
Now if we set $n = p$, where $p$ is an odd prime, and if we use the fact that $\binom{p}{k}$ is a multiple of $p$ except when $k = 0$ or $k = p$, we find that
$$U_p \equiv 3^{(p-1)/2}, \qquad V_p \equiv 4 \qquad \text{(modulo $p$)}. \tag{35}$$
If $p \ne 3$, Fermat's theorem tells us that $3^{p-1} \equiv 1$; hence $\bigl(3^{(p-1)/2} - 1\bigr) \times \bigl(3^{(p-1)/2} + 1\bigr) \equiv 0$, and $3^{(p-1)/2} \equiv \pm 1$. When $U_p \equiv -1$, we have $U_{p+1} = 4U_p - U_{p-1} = 4U_p + V_p - U_{p+1} \equiv -U_{p+1}$; hence $U_{p+1} \bmod p = 0$. When $U_p \equiv +1$, we have $U_{p-1} = 4U_p - U_{p+1} = 4U_p - V_p - U_{p-1} \equiv -U_{p-1}$; hence $U_{p-1} \bmod p = 0$. We have proved that, for all primes $p$, there is an integer $\epsilon(p)$ such that
$$U_{p + \epsilon(p)} \bmod p = 0, \qquad |\epsilon(p)| \le 1. \tag{36}$$

Now if $N$ is any positive integer, and if $m = m(N)$ is the smallest positive integer such that $U_{m(N)} \bmod N = 0$, we have
$$U_n \bmod N = 0 \qquad \text{if and only if} \qquad n \text{ is a multiple of } m(N). \tag{37}$$
(This number $m(N)$ is called the *rank of apparition* of $N$ in the sequence.) To prove (37), observe that the sequence $U_m, U_{m+1}, U_{m+2}, \ldots$ is congruent

<!-- [Vol. 2 | Book Page 411 | PDF Page 423] -->
(modulo $N$) to $aU_0, aU_1, aU_2, \ldots$, where $a = U_{m+1} \bmod N$ is relatively prime to $N$ because $\gcd(U_n, U_{n+1}) = 1$.

With these preliminaries out of the way, we are ready to prove Theorem L. By (27) and induction,
$$L_n = V_{2^n} \bmod (2^q - 1). \tag{38}$$
Furthermore, the identity $2U_{n+1} = 4U_n + V_n$ implies that $\gcd(U_n, V_n) \le 2$, since any common factor of $U_n$ and $V_n$ must divide $U_n$ and $2U_{n+1}$, while $U_n \perp U_{n+1}$. So $U_n$ and $V_n$ have no odd factor in common, and if $L_{q-2} = 0$ we must have
$$\begin{aligned}
U_{2^{q-1}} = U_{2^{q-2}} V_{2^{q-2}} &\equiv 0 \text{ (modulo $2^q - 1$)}, \\
U_{2^{q-2}} &\not\equiv 0 \text{ (modulo $2^q - 1$)}.
\end{aligned}$$

Now if $m = m(2^q - 1)$ is the rank of apparition of $2^q - 1$, it must be a divisor of $2^{q-1}$ but not of $2^{q-2}$; thus $m = 2^{q-1}$. We will prove that $n = 2^q - 1$ must therefore be prime: Let the factorization of $n$ be $p_1^{e_1} \ldots p_r^{e_r}$. All primes $p_j$ are greater than $3$, since $n$ is odd and congruent to $(-1)^q - 1 = -2$ (modulo $3$). From (33), (36), and (37) we know that $U_t \equiv 0$ (modulo $2^q - 1$), where
$$t = \operatorname{lcm}\bigl(p_1^{e_1-1}(p_1 + \epsilon_1), \, \ldots, \, p_r^{e_r-1}(p_r + \epsilon_r)\bigr),$$
and each $\epsilon_j$ is $\pm 1$. It follows that $t$ is a multiple of $m = 2^{q-1}$. Let $n_0 = \prod_{j=1}^r p_j^{e_j-1}(p_j + \epsilon_j)$; we have $n_0 \le \prod_{j=1}^r p_j^{e_j-1}(p_j + \frac{1}{5} p_j) = (\frac{6}{5})^r n$. Also, because $p_j + \epsilon_j$ is even, $t \le n_0 / 2^{r-1}$, since a factor of two is lost each time the least common multiple of two even numbers is taken. Combining these results, we have $m \le t \le 2(\frac{3}{5})^r n < 4(\frac{3}{5})^r m < 3m$; hence $r \le 2$ and $t = m$ or $t = 2m$, a power of $2$. Therefore $e_1 = 1$, $e_r = 1$, and if $n$ is not prime we must have $n = 2^q - 1 = (2^k + 1)(2^l - 1)$ where $2^k + 1$ and $2^l - 1$ are prime. The latter factorization is obviously impossible when $q$ is odd, so $n$ is prime.

Conversely, suppose that $n = 2^q - 1$ is prime; we must show that $V_{2^{q-2}} \equiv 0$ (modulo $n$). For this purpose it suffices to prove that $V_{2^{q-1}} \equiv -2$ (modulo $n$), since $V_{2^{q-1}} = (V_{2^{q-2}})^2 - 2$. Now
$$\begin{aligned}
V_{2^{q-1}} &= \bigl((\sqrt{2} + \sqrt{6}\,)/2\bigr)^{n+1} + \bigl((\sqrt{2} - \sqrt{6}\,)/2\bigr)^{n+1} \\
&= 2^{-n} \sum_k \binom{n + 1}{2k} \sqrt{2}^{\,n+1-2k} \sqrt{6}^{\,2k} = 2^{(1-n)/2} \sum_k \binom{n + 1}{2k} 3^k.
\end{aligned}$$
Since $n$ is an odd prime, the binomial coefficient
$$\binom{n + 1}{2k} = \binom{n}{2k} + \binom{n}{2k - 1}$$
is divisible by $n$ except when $2k = 0$ and $2k = n + 1$; hence
$$2^{(n-1)/2} V_{2^{q-1}} \equiv 1 + 3^{(n+1)/2} \text{ (modulo $n$)}.$$
Here $2 \equiv (2^{(q+1)/2})^2$, so $2^{(n-1)/2} \equiv (2^{(q+1)/2})^{(n-1)} \equiv 1$ by Fermat's theorem. Finally, by a simple case of the law of quadratic reciprocity (see exercise 23), $3^{(n-1)/2} \equiv -1$, since $n \bmod 3 = 1$ and $n \bmod 4 = 3$. This means $V_{2^{q-1}} \equiv -2$, so we must have $V_{2^{q-2}} \equiv 0$ as desired. $\blacksquare$

<!-- [Vol. 2 | Book Page 412 | PDF Page 424] -->
An anonymous author whose works are now preserved in Italian libraries had discovered by 1460 that $2^{17} - 1$ and $2^{19} - 1$ are prime [see E. Picutti, *Historia Math.* **16** (1989), 123–136]. Ever since then, the world's largest explicitly known prime numbers have almost always been Mersenne primes. But the situation might change, since Mersenne primes are getting harder to find, and since exercise 27 presents an efficient test for primes of other forms.

## EXERCISES

**1.** $[10]$ If the sequence $d_0, d_1, d_2, \ldots$ of trial divisors in Algorithm A contains a number that is not prime, why will it never appear in the output?

**2.** $[15]$ If it is known that the input $N$ to Algorithm A is equal to $3$ or more, could step A2 be eliminated?

**3.** $[M20]$ Show that there is a number $P$ with the following property: If $1000 \le n \le 1000000$, then $n$ is prime if and only if $\gcd(n, P) = 1$.

**4.** $[M29]$ In the notation of exercise 3.1–7 and Section 1.2.11.3, prove that the average value of the least $n$ such that $X_n = X_{\ell(n)-1}$ lies between $1.5 Q(m) - 0.5$ and $1.625 Q(m) - 0.5$.

**5.** $[21]$ Use Fermat's method (Algorithm D) to find the factors of $11111$ by hand, when the moduli are $3, 5, 7, 8$, and $11$.

**6.** $[M24]$ If $p$ is an odd prime and if $N$ is not a multiple of $p$, prove that the number of integers $x$ such that $0 \le x < p$ and $x^2 - N \equiv y^2$ (modulo $p$) has a solution $y$ is equal to $(p \pm 1)/2$.

**7.** $[25]$ Discuss the problems of programming the sieve of Algorithm D on a binary computer when the table entries for modulus $m_i$ do not exactly fill an integral number of memory words.

**► 8.** $[23]$ (*The sieve of Eratosthenes*, 3rd century B.C.) The following procedure evidently discovers all odd prime numbers less than a given integer $N$, since it removes all the nonprime numbers: Start with all the odd numbers between $1$ and $N$; then successively strike out the multiples $p_k^2, p_k(p_k + 2), p_k(p_k + 4), \ldots$, of the $k$th prime $p_k$, for $k = 2, 3, 4, \ldots$, until reaching a prime $p_k$ with $p_k^2 > N$.

Show how to adapt the procedure just described into an algorithm that is directly suited to efficient computer calculation, using no multiplication.

**9.** $[M25]$ Let $n$ be an odd number, $n \ge 3$. Show that if the number $\lambda(n)$ of Theorem 3.2.1.2B is a divisor of $n - 1$ but not equal to $n - 1$, then $n$ must have the form $p_1 p_2 \ldots p_t$ where the $p$'s are distinct primes and $t \ge 3$.

**► 10.** $[M26]$ (John Selfridge.) Prove that if, for each prime divisor $p$ of $n - 1$, there is a number $x_p$ such that $x_p^{(n-1)/p} \bmod n \ne 1$ but $x_p^{n-1} \bmod n = 1$, then $n$ is prime.

**11.** $[M20]$ What outputs does Algorithm E give when $N = 197209$, $k = 5$, $m = 1$? [*Hint:* $\sqrt{5 \cdot 197209} = 992 + /\!/\overline{1, 495, 2, 495, 1, 1984}/\!/$.]

**► 12.** $[M28]$ Design an algorithm that uses the outputs of Algorithm E to find a proper factor of $N$, provided that Algorithm E has produced enough outputs to deduce a solution of (18).

**13.** $[HM25]$ (J. D. Dixon.) Prove that whenever the algorithm of exercise 12 is presented with a solution $(x, e_0, \ldots, e_m)$ whose exponents are linearly dependent modulo $2$

<!-- [Vol. 2 | Book Page 413 | PDF Page 425] -->
on the exponents of previous solutions, the probability is $2^{1-d}$ that a factorization will not be found, when $N$ has $d$ distinct prime factors and $x$ is chosen at random.

**14.** $[M20]$ Prove that the number $T$ in step E3 of Algorithm E will never be a multiple of an odd prime $p$ for which $(kN)^{(p-1)/2} \bmod p > 1$.

**► 15.** $[M34]$ (Lucas and Lehmer.) Let $P$ and $Q$ be relatively prime integers, and let $U_0 = 0$, $U_1 = 1$, $U_{n+1} = P U_n - Q U_{n-1}$ for $n \ge 1$. Prove that if $N$ is a positive integer relatively prime to $2P^2 - 8Q$, and if $U_{N+1} \bmod N = 0$, while $U_{(N+1)/p} \bmod N \ne 0$ for each prime $p$ dividing $N + 1$, then $N$ is prime. (This gives a test for primality when the factors of $N + 1$ are known instead of the factors of $N - 1$. We can evaluate $U_m$ in $O(\log m)$ steps as in exercise 4.6.3–26.) [*Hint:* See the proof of Theorem L.]

**16.** $[M50]$ Are there infinitely many Mersenne primes?

**17.** $[M25]$ (V. R. Pratt.) A complete proof of primality by the converse of Fermat's theorem takes the form of a tree whose nodes have the form $(q, x)$, where $q$ and $x$ are positive integers satisfying the following arithmetic conditions: (i) If $(q_1, x_1), \ldots, (q_t, x_t)$ are the children of $(q, x)$ then $q = q_1 \ldots q_t + 1$. [In particular, if $(q, x)$ is childless, then $q = 2$.] (ii) If $(r, y)$ is a child of $(q, x)$, then $x^{(q-1)/r} \bmod q \ne 1$. (iii) For each node $(q, x)$, we have $x^{q-1} \bmod q = 1$. From these conditions it follows that $q$ is prime and $x$ is a primitive root modulo $q$, for all nodes $(q, x)$. [For example, the tree

![Pratt primality certificate tree for 1009](../../assets/vol2/fig_4_5_4_ex17.png)

demonstrates that $1009$ is prime.] Prove that such a tree with root $(q, x)$ has at most $f(q)$ nodes, where $f$ is a rather slowly growing function.

**► 18.** $[HM23]$ Give a heuristic proof of (7), analogous to the text's derivation of (6). What is the approximate probability that $p_{t-1} \le \sqrt{p_t}\,$?

**► 19.** $[M25]$ (J. M. Pollard.) Show how to compute a number $M$ that is divisible by all odd primes $p$ such that $p - 1$ is a divisor of some given number $D$. [*Hint:* Consider numbers of the form $a^n - 1$.] Such an $M$ is useful in factorization, for by computing $\gcd(M, N)$ we may discover a factor of $N$. Extend this idea to an efficient method that has high probability of discovering prime factors $p$ of a given large number $N$, when all prime power factors of $p - 1$ are less than $10^3$ except for at most one prime factor less than $10^5$. [For example, the second-largest prime dividing (15) would be detected by this method, since it is $1 + 2^4 \cdot 5^2 \cdot 67 \cdot 107 \cdot 199 \cdot 41231$.]

**20.** $[M40]$ Consider exercise 19 with $p + 1$ replacing $p - 1$.

**21.** $[M49]$ (R. K. Guy.) Let $m(p)$ be the number of iterations required by Algorithm B to cast out the prime factor $p$. Is $m(p) = O(\sqrt{p \log p}\,)$ as $p \to \infty$?

**► 22.** $[M30]$ (M. O. Rabin.) Let $p_n$ be the probability that Algorithm P guesses wrong, given $n$. Show that $p_n < \frac{1}{4}$ for all $n$.

**23.** $[M35]$ The *Jacobi symbol* $\bigl(\frac{p}{q}\bigr)$ is defined to be $-1$, $0$, or $+1$ for all integers $p \ge 0$ and all odd integers $q > 1$ by the rules $\bigl(\frac{p}{q}\bigr) \equiv p^{(q-1)/2}$ (modulo $q$) when $q$ is prime;

<!-- [Vol. 2 | Book Page 414 | PDF Page 426] -->
$\bigl(\frac{p}{q}\bigr) = \bigl(\frac{p}{q_1}\bigr) \ldots \bigl(\frac{p}{q_t}\bigr)$ when $q$ is the product $q_1 \ldots q_t$ of $t$ primes (not necessarily distinct). Thus it generalizes the Legendre symbol of exercise 1.2.4–47.
- a) Prove that $\bigl(\frac{p}{q}\bigr)$ satisfies the following relationships, hence it can be computed efficiently: $\bigl(\frac{0}{q}\bigr) = 0$; $\bigl(\frac{1}{q}\bigr) = 1$; $\bigl(\frac{p}{q}\bigr) = \bigl(\frac{p \bmod q}{q}\bigr)$; $\bigl(\frac{2}{q}\bigr) = (-1)^{(q^2-1)/8}$; $\bigl(\frac{pp'}{q}\bigr) = \bigl(\frac{p}{q}\bigr)\bigl(\frac{p'}{q}\bigr)$; $\bigl(\frac{p}{q}\bigr) = (-1)^{(p-1)(q-1)/4} \bigl(\frac{q}{p}\bigr)$ if both $p$ and $q$ are odd. [The latter law, which is a reciprocity relation reducing the evaluation of $\bigl(\frac{p}{q}\bigr)$ to the evaluation of $\bigl(\frac{q}{p}\bigr)$, has been proved in exercise 1.2.4–47(d) when both $p$ and $q$ are prime, so you may assume its validity in that special case.]
- b) (Solovay and Strassen.) Prove that if $n$ is odd but not prime, the number of integers $x$ such that $1 \le x < n$ and $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$) is at most $\frac{1}{2}\varphi(n)$. (Thus, the following testing procedure correctly determines whether or not a given $n$ is prime, with probability at least $1/2$ for all fixed $n$: "Generate $x$ at random with $1 \le x < n$. If $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$), say that $n$ is probably prime, otherwise say that $n$ is definitely not prime.")
- c) (L. Monier.) Prove that if $n$ and $x$ are numbers for which Algorithm P concludes that "$n$ is probably prime", then $0 \ne \bigl(\frac{x}{n}\bigr) \equiv x^{(n-1)/2}$ (modulo $n$). [Hence Algorithm P is always superior to the test in (b).]

**► 24.** $[M25]$ (L. Adleman.) When $n > 1$ and $x > 1$ are integers, $n$ odd, let us say that $n$ "passes the $x$ test of Algorithm P" if either $x \bmod n = 0$ or if steps P2–P5 lead to the conclusion that $n$ is probably prime. Prove that, for any $N$, there exists a set of positive integers $x_1, \ldots, x_m \le N$ with $m \le \lfloor\lg N\rfloor$ such that a positive odd integer in the range $1 < n \le N$ is prime if and only if it passes the $x$ test of Algorithm P for $x = x_1 \bmod n$, $\ldots$, $x = x_m \bmod n$. Thus, the probabilistic test for primality can in principle be converted into an efficient test that leaves nothing to chance. (You need not show how to compute the $x_j$ efficiently; just prove that they exist.)

**25.** $[HM41]$ (B. Riemann.) Prove that
$$\pi(x) + \frac{\pi(x^{1/2})}{2} + \frac{\pi(x^{1/3})}{3} + \cdots = \int_2^x \frac{dt}{\ln t} - 2 \sum \int_{-\infty}^\sigma \frac{e^{(t+i\tau)\ln x}\,dt}{t + i\tau} + O(1),$$
where the sum is over all complex $\sigma + i\tau$ such that $\tau > 0$ and $\zeta(\sigma + i\tau) = 0$.

**► 26.** $[M25]$ (H. C. Pocklington, 1914.) Let $N = fr + 1$, where $0 < r \le f + 1$. Prove that $N$ is prime if, for every prime divisor $p$ of $f$, there is an integer $x_p$ such that $x_p^{N-1} \bmod N = \gcd\bigl(x_p^{(N-1)/p} - 1, N\bigr) = 1$.

**► 27.** $[M30]$ Show that there is a way to test numbers of the form $N = 5 \cdot 2^n + 1$ for primality, using approximately the same number of squarings $\bmod N$ as the Lucas–Lehmer test for Mersenne primes in Theorem L. [*Hint:* See the previous exercise.]

**28.** $[M27]$ Given a prime $p$ and a positive integer $d$, what is the value of $f(p, d)$, the average number of times that $p$ divides $A^2 - dB^2$ (counting multiplicity), when $A$ and $B$ are random integers that are independent except for the condition $A \perp B$?

**29.** $[M25]$ Prove that the number of positive integers $\le n$ whose prime factors are all contained in a given set of primes $\{p_1, \ldots, p_m\}$ is at least $m^r / r!$, when $r = \lfloor\log n / \log p_m\rfloor$ and $p_1 < \cdots < p_m$.

**30.** $[HM35]$ (J. D. Dixon and Claus-Peter Schnorr.) Let $p_1 < \cdots < p_m$ be primes that do not divide the odd number $N$, and let $r$ be an even integer $\le \log N / \log p_m$. Prove that the number of integers $X$ in the range $0 \le X < N$ such that $X^2 \bmod N =$

<!-- [Vol. 2 | Book Page 415 | PDF Page 427] -->
$p_1^{e_1} \ldots p_m^{e_m}$ is at least $m^r / r!$. *Hint:* Let the prime factorization of $N$ be $q_1^{f_1} \ldots q_d^{f_d}$. Show that a sequence of exponents $(e_1, \ldots, e_m)$ leads to $2^d$ solutions $X$ whenever we have $e_1 + \cdots + e_m \le r$ and $p_1^{e_1} \ldots p_m^{e_m}$ is a quadratic residue modulo $q_i$ for $1 \le i \le d$. Such exponent sequences can be obtained as ordered pairs $(e_1', \ldots, e_m'; e_1'', \ldots, e_m'')$ where $e_1' + \cdots + e_m' \le \frac{1}{2}r$ and $e_1'' + \cdots + e_m'' \le \frac{1}{2}r$ and
$$\bigl(p_1^{e_1'} \ldots p_m^{e_m'}\bigr)^{(q_i - 1)/2} \equiv \bigl(p_1^{e_1''} \ldots p_m^{e_m''}\bigr)^{(q_i - 1)/2} \text{ (modulo $q_i$)} \qquad \text{for } 1 \le i \le d.$$

**31.** $[M20]$ Use exercise 1.2.10–21 to estimate the probability that Dixon's factorization algorithm (as described preceding Theorem D) obtains fewer than $2m$ outputs.

**► 32.** $[M21]$ Show how to modify the RSA encoding scheme so that there is no problem with messages $< \sqrt[3]{N}$, in such a way that the length of messages is not substantially increased.

**33.** $[M50]$ Prove or disprove: If a reasonably efficient algorithm exists that has a nonnegligible probability of being able to find $x \bmod N$, given a number $N = pq$ whose prime factors satisfy $p \equiv q \equiv 2$ (modulo $3$) and given the value of $x^3 \bmod N$, then there is a reasonably efficient algorithm that has a nonnegligible probability of being able to find the factors of $N$. [If this could be proved, it would not only show that the cube root problem is as difficult as factoring, it would also show that the RSA scheme has the same fatal flaw as the SQRT scheme.]

**34.** $[M30]$ (Peter Weinberger.) Suppose $N = pq$ in the RSA scheme, and suppose you know a number $m$ such that $x^m \bmod N = 1$ for at least $10^{-12}$ of all positive integers $x$. Explain how you could go about factoring $N$ without great difficulty, if $m$ is not too large (say $m < N^{10}$).

**► 35.** $[M25]$ (H. C. Williams, 1979.) Let $N$ be the product of two primes $p$ and $q$, where $p \bmod 8 = 3$ and $q \bmod 8 = 7$. Prove that the Jacobi symbol satisfies $\bigl(\frac{-x}{N}\bigr) = \bigl(\frac{x}{N}\bigr) = -\bigl(\frac{2x}{N}\bigr)$, and use this to design an encoding/decoding scheme analogous to Rabin's SQRT box but with no ambiguity of messages.

**36.** $[HM24]$ The asymptotic analysis following (22) is too coarse to give meaningful values unless $N$ is extremely large, since $\ln\ln N$ is always rather small when $N$ is in a practical range. Carry out a more precise analysis that gives insight into the behavior of (22) for reasonable values of $N$; also explain how to choose a value of $\ln m$ that minimizes (22) except for a factor of size at most $\exp\bigl(O(\log\log N)\bigr)$.

**37.** $[M27]$ Prove that the square root of every positive integer $D$ has a periodic continued fraction of the form
$$\sqrt{D} = R + /\!/a_1, \ldots, a_n, 2R, a_1, \ldots, a_n, 2R, a_1, \ldots, a_n, 2R, \ldots/\!/,$$
unless $D$ is a perfect square, where $R = \lfloor\sqrt{D}\,\rfloor$ and $(a_1, \ldots, a_n)$ is a *palindrome* (that is, $a_i = a_{n+1-i}$ for $1 \le i \le n$).

**38.** $[25]$ (*Useless primes.*) For $0 \le d \le 9$, find $P_d$, the largest $50$-digit prime number that has the maximum possible number of decimal digits equal to $d$. (First maximize the number of $d$'s, then find the largest such prime.)

**39.** $[40]$ Many primes $p$ have the property that $2p + 1$ is also prime; for example, $5 \to 11 \to 23 \to 47$. More generally, say that $q$ is a *successor* of $p$ if $p$ and $q$ are both prime and $q = 2^k p + 1$ for some $k \ge 0$. For example, $2 \to 3 \to 7 \to 29 \to 59 \to 1889 \to 3779 \to 7559 \to 4058207223809 \to 32465657790473 \to 4462046030502692971872257 \to 95\langle 30 \text{ omitted digits}\rangle 37 \to \cdots$; the smallest successor of $95\ldots 37$ has $103$ digits.

Find the longest chain of successive primes that you can.

<!-- [Vol. 2 | Book Page 416 | PDF Page 428] -->
**► 40.** $[M36]$ (A. Shamir.) Consider an abstract computer that can perform the operations $x + y$, $x - y$, $x \cdot y$, and $\lfloor x/y \rfloor$ on integers $x$ and $y$ of arbitrary length, in just one unit of time, no matter how large those integers are. The machine stores integers in a random-access memory and it can select different program steps depending on whether or not $x = y$, given $x$ and $y$. The purpose of this exercise is to demonstrate that there is an amazingly fast way to factorize numbers on such a computer. (Therefore it will probably be quite difficult to show that factorization is inherently complicated on *real* machines, although we suspect that it is.)
- a) Find a way to compute $n!$ in $O(\log n)$ steps on such a computer, given an integer value $n \ge 2$. [*Hint:* If $A$ is a sufficiently large integer, the binomial coefficients $\binom{m}{k} = m!/(m - k)!\,k!$ can be computed readily from the value of $(A + 1)^m$.]
- b) Show how to compute a number $f(n)$ in $O(\log n)$ steps on such a computer, given an integer value $n \ge 2$, having the following properties: $f(n) = n$ if $n$ is prime, otherwise $f(n)$ is a proper (but not necessarily prime) divisor of $n$. [*Hint:* If $n \ne 4$, one such function $f(n)$ is $\gcd\bigl(m(n), n\bigr)$, where $m(n) = \min\{m \mid m! \bmod n = 0\}$.]

(As a consequence of (b), we can completely factor a given number $n$ by doing only $O(\log n)^2$ arithmetic operations on arbitrarily large integers: Given a partial factorization $n = n_1 \ldots n_r$, each nonprime $n_i$ can be replaced by $f(n_i) \cdot \bigl(n_i / f(n_i)\bigr)$ in $\sum O(\log n_i) = O(\log n)$ steps, and this refinement can be repeated until all $n_i$ are prime.)

**► 41.** $[M28]$ (Lagarias, Miller, and Odlyzko.) The purpose of this exercise is to show that the number of primes less than $N^3$ can be calculated by looking only at the primes less than $N^2$, and thus to evaluate $\pi(N^3)$ in $O(N^{2+\epsilon})$ steps.

Say that an "$m$-survivor" is a positive integer whose prime factors all exceed $m$; thus, an $m$-survivor remains in the sieve of Eratosthenes (exercise 8) after all multiples of primes $\le m$ have been sieved out. Let $f(x, m)$ be the number of $m$-survivors that are $\le x$, and let $f_k(x, m)$ be the number of such survivors that have exactly $k$ prime factors (counting multiplicity).
- a) Prove that $\pi(N^3) = \pi(N) + f(N^3, N) - 1 - f_2(N^3, N)$.
- b) Explain how to compute $f_2(N^3, N)$ from the values of $\pi(x)$ for $x \le N^2$. Use your method to evaluate $f(1000, 10)$ by hand.
- c) Same question as (b), but evaluate $f(N^3, N)$ instead of $f_2(N^3, N)$. [*Hint:* Use the identity $f(x, p_j) = f(x, p_{j-1}) - f(x/p_j, p_{j-1})$, where $p_j$ is the $j$th prime and $p_0 = 1$.]
- d) Discuss data structures for the efficient evaluation of the quantities in (b) and (c).

**42.** $[M35]$ (H. W. Lenstra, Jr.) Given $0 < r < s < N$ with $r \perp s$ and $N \perp s$, show that it is possible to find all divisors of $N$ that are $\equiv r$ (modulo $s$) by performing $O(\lceil N/s^3 \rceil^{1/2} \log s)$ well-chosen arithmetic operations on $(\lg N)$-bit numbers. [*Hint:* Apply exercise 4.5.3–49.]

**► 43.** $[M43]$ Let $m = pq$ be an $r$-bit Blum integer as in Theorem 3.5P, and let $Q_m = \{y \mid y = x^2 \bmod m \text{ for some } x\}$. Then $Q_m$ has $(p + 1)(q + 1)/4$ elements, and every element $y \in S_m$ has a unique square root $x = \sqrt{y}$ such that $x \in Q_m$. Suppose $G(y)$ is an algorithm that correctly guesses $\sqrt{y} \bmod 2$ with probability $\ge \frac{1}{2} + \epsilon$, when $y$ is a random element of $Q_m$. The goal of this exercise is to prove that the problem solved by $G$ is almost as hard as the problem of factoring $m$.
- a) Construct an algorithm $A(G, m, \epsilon, y, \delta)$ that uses random numbers and algorithm $G$ to guess whether a given integer $y$ is in $Q_m$, without necessarily computing $\sqrt{y}$. Your algorithm should guess correctly with probability $\ge 1 - \delta$, and its running

<!-- [Vol. 2 | Book Page 417 | PDF Page 429] -->
  time $T(A)$ should be at most $O\bigl(\epsilon^{-2}(\log \delta^{-1}) T(G)\bigr)$, assuming that $T(G) \ge r^2$. (If $T(G) < r^2$, replace $T(G)$ by $\bigl(T(G) + r^2\bigr)$ in this formula.)
- b) Construct an algorithm $F(G, m, \epsilon)$ that finds the factors of $m$ with expected running time $T(F) = O\bigl(r^2(\epsilon^{-6} + \epsilon^{-4}(\log \epsilon^{-1}) T(G))\bigr)$.

*Hints:* For fixed $y \in Q_m$, and for $0 \le v < m$, let $\tau v = v\sqrt{y} \bmod m$ and $\lambda v = \tau v \bmod 2$. Notice that $\lambda(-v) + \lambda v = 1$ and $\lambda(v_1 + \cdots + v_n) = \bigl(\lambda v_1 + \cdots + \lambda v_n + \lfloor(\tau v_1 + \cdots + \tau v_m)/m\rfloor\bigr) \bmod 2$. Furthermore we have $\tau(\frac{1}{2}v) = \frac{1}{2}(\tau v + m\lambda v)$; here $\frac{1}{2}v$ stands for $(\frac{m+1}{2}v) \bmod m$. If $\pm v \in Q_m$ we have $\tau(\pm v) = \sqrt{v^2 y}$; therefore algorithm $G$ gives us a way to guess $\lambda v$ for about half of all $v$.

**44.** $[M35]$ (J. Håstad.) Show that it is not difficult to find $x$ when $a_{i0} + a_{i1} x + a_{i2} x^2 + a_{i3} x^3 \equiv 0$ (modulo $m_i$), $0 < x < m_i$, $\gcd(a_{i0}, a_{i1}, a_{i2}, a_{i3}, m_i) = 1$, and $m_i > 10^{27}$ for $1 \le i \le 7$, if $m_i \perp m_j$ for $1 \le i < j \le 7$. (All variables are integers; all but $x$ are known.) *Hint:* When $L$ is any nonsingular matrix of real numbers, the algorithm of Lenstra, Lenstra, and Lovász [*Mathematische Annalen* **261** (1982), 515–534] efficiently finds a nonzero integer vector $v = (v_1, \ldots, v_n)$ such that $\operatorname{length}(vL) \le \sqrt{n 2^n}\,|\det L|^{1/n}$.

**► 45.** $[M41]$ (J. M. Pollard and Claus-Peter Schnorr.) Show that there is an efficient way to solve the congruence
$$x^2 - ay^2 \equiv b \text{ (modulo $n$)}$$
for integers $x$ and $y$, given integers $a$, $b$, and $n$ with $ab \perp n$ and $n$ odd, even if the factorization of $n$ is unknown. [*Hint:* Use the identity $(x_1^2 - a y_1^2)(x_2^2 - a y_2^2) = x^2 - ay^2$, where $x = x_1 x_2 - a y_1 y_2$ and $y = x_1 y_2 + x_2 y_1$.]

**46.** $[HM30]$ (L. Adleman.) Let $p$ be a rather large prime number and let $a$ be a primitive root modulo $p$; thus, all integers $b$ in the range $1 \le b < p$ can be written $b = a^n \bmod p$, for some unique $n$ with $1 \le n < p$.

Design an algorithm that almost always finds $n$, given $b$, in $O(p^\epsilon)$ steps for all $\epsilon > 0$, using ideas similar to those of Dixon's factoring algorithm. [*Hint:* Start by building a repertoire of numbers $n_i$ such that $a^{n_i} \bmod p$ has only small prime factors.]

**47.** $[M50]$ A certain literary quotation $x = x_1 x_2$, represented in ASCII code, has the enciphered value $(x_1^3 \bmod N, \, x_2^3 \bmod N) =$
```text
(14E97EF5C531D92591B89CDBAB48444A04612C01AA29C2A8FA10FA804EF7AC3CE03D7D3667C4D3E132A24A68
 E6797FE28650DC3ADF327474B86B0CBD5387A49872CE012269A59B3E4B3BD83B74681A78AD7B6D1772A7451B,
 15B025E2AEE095A9542590184CF62F72B2E8E8DD794AEF8511F2591E6BC2C8B8A8E48AF1FE04FF2FD933E730
 9205A3418DBB9BB8C6A7665DA309531735FE86C741D1261B34CB2668FA34D0C0C28575A2454E3DB00E408AC7)
```
in hexadecimal notation, where $N$ is
```text
17B2353B9595ECA69FEF80940160C4084286D1255FFE49D114F2E633F82C88D5224FC4AA6F9104CED2BCA810
BEA76157FFDC78F9656A0ED9B3F6CCAB99001B8B2571F4EBD095925F07F9BEE5111E8375DFD71593628AD8D1.
```
What is $x$?

> *The problem of distinguishing prime numbers from composites,*
> *and of resolving composite numbers into their prime factors,*
> *is one of the most important and useful in all of arithmetic.*
> *. . . The dignity of science seems to demand that every aid to the solution*
> *of such an elegant and celebrated problem be zealously cultivated.*
> — C. F. GAUSS, *Disquisitiones Arithmeticæ*, Article 329 (1801)
