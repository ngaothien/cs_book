<!-- [Vol. 2 | Book Page 356 | PDF Page 368] -->
# \*4.5.3. Analysis of Euclid's Algorithm

The execution time of Euclid's algorithm depends on $T$, the number of times the division step A2 is performed. (See Algorithm 4.5.2A and Program 4.5.2A.) The quantity $T$ is also an important factor in the running time of other algorithms, such as the evaluation of functions satisfying a reciprocity formula (see Section 3.3.3). We shall see in this section that the mathematical analysis of this quantity $T$ is interesting and instructive.

**Relation to continued fractions.** Euclid's algorithm is intimately connected with *continued fractions*, which are expressions of the form
$$\frac{b_1}{a_1 + \dfrac{b_2}{a_2 + \dfrac{b_3}{\ddots \raisebox{-1.2ex}{$+ \dfrac{b_n}{a_{n-1} + \dfrac{b_n}{a_n}}$}}}} = b_1/\bigl(a_1 + b_2/\bigl(a_2 + b_3/\bigl(\cdots/(a_{n-1} + b_n/a_n)\dots\bigr)\bigr)\bigr). \tag{1}$$
Continued fractions have a beautiful theory that is the subject of several classic books, such as O. Perron, *Die Lehre von den Kettenbrüchen*, 3rd edition (Stuttgart: Teubner, 1954), 2 volumes; A. Khinchin, *Continued Fractions*, translated by Peter Wynn (Groningen: P. Noordhoff, 1963); and H. S. Wall, *Analytic Theory*

<!-- [Vol. 2 | Book Page 357 | PDF Page 369] -->
*of Continued Fractions* (New York: Van Nostrand, 1948). See also Claude Brezinski, *History of Continued Fractions and Padé Approximants* (Springer, 1991), for the early history of the subject. It is necessary to limit ourselves to a comparatively brief treatment of the theory here, studying only those aspects that give us more insight into the behavior of Euclid's algorithm.

The continued fractions of primary interest to us are those in which all of the $b$'s in (1) are equal to unity. For convenience in notation, let us define
$$/\!/x_1, x_2, \ldots, x_n/\!/ = 1/\bigl(x_1 + 1/\bigl(x_2 + 1/\bigl(\cdots(x_{n-1} + 1/x_n)\dots\bigr)\bigr)\bigr). \tag{2}$$
Thus, for example,
$$/\!/x_1/\!/ = \frac{1}{x_1}, \qquad /\!/x_1, x_2/\!/ = \frac{1}{x_1 + 1/x_2} = \frac{x_2}{x_1 x_2 + 1}. \tag{3}$$
If $n = 0$, the symbol $/\!/x_1, \ldots, x_n/\!/$ is taken to mean $0$. Let us also define the so-called *continuant polynomials* $K_n(x_1, x_2, \ldots, x_n)$ of $n$ variables, for $n \ge 0$, by the rule
$$K_n(x_1, x_2, \ldots, x_n) = \begin{cases} 1, & \text{if $n = 0$;} \\ x_1, & \text{if $n = 1$;} \\ x_1 K_{n-1}(x_2, \ldots, x_n) + K_{n-2}(x_3, \ldots, x_n), & \text{if $n > 1$.} \end{cases} \tag{4}$$
Thus $K_2(x_1, x_2) = x_1 x_2 + 1$, $K_3(x_1, x_2, x_3) = x_1 x_2 x_3 + x_1 + x_3$, etc. In general, as noted by L. Euler in the eighteenth century, $K_n(x_1, x_2, \ldots, x_n)$ is the sum of all terms obtainable by starting with $x_1 x_2 \ldots x_n$ and deleting zero or more nonoverlapping pairs of consecutive variables $x_j x_{j+1}$; there are $F_{n+1}$ such terms.

The basic property of continuants is the explicit formula
$$/\!/x_1, x_2, \ldots, x_n/\!/ = K_{n-1}(x_2, \ldots, x_n) / K_n(x_1, x_2, \ldots, x_n), \qquad n \ge 1. \tag{5}$$
This can be proved by induction, since it implies that
$$x_0 + /\!/x_1, \ldots, x_n/\!/ = K_{n+1}(x_0, x_1, \ldots, x_n) / K_n(x_1, \ldots, x_n);$$
hence $/\!/x_0, x_1, \ldots, x_n/\!/$ is the reciprocal of the latter quantity.

The $K$-polynomials are symmetrical in the sense that
$$K_n(x_1, x_2, \ldots, x_n) = K_n(x_n, \ldots, x_2, x_1). \tag{6}$$
This follows from Euler's observation above, and as a consequence we have
$$K_n(x_1, \ldots, x_n) = x_n K_{n-1}(x_1, \ldots, x_{n-1}) + K_{n-2}(x_1, \ldots, x_{n-2}) \tag{7}$$
for $n > 1$. The $K$-polynomials also satisfy the important identity
$$K_n(x_1, \ldots, x_n) K_n(x_2, \ldots, x_{n+1}) - K_{n+1}(x_1, \ldots, x_{n+1}) K_{n-1}(x_2, \ldots, x_n) = (-1)^n, \qquad n \ge 1. \tag{8}$$
(See exercise 4.) The latter equation in connection with (5) implies that
$$/\!/x_1, \ldots, x_n/\!/ = \frac{1}{q_0 q_1} - \frac{1}{q_1 q_2} + \frac{1}{q_2 q_3} - \cdots + \frac{(-1)^{n-1}}{q_{n-1} q_n}, \qquad \text{where } q_k = K_k(x_1, \ldots, x_k). \tag{9}$$

<!-- [Vol. 2 | Book Page 358 | PDF Page 370] -->
Thus the $K$-polynomials are intimately related to continued fractions.

Every real number $X$ in the range $0 \le X < 1$ has a *regular continued fraction* defined as follows: Let $X_0 = X$, and for all $n \ge 0$ such that $X_n \ne 0$ let
$$A_{n+1} = \lfloor 1/X_n \rfloor, \qquad X_{n+1} = 1/X_n - A_{n+1}. \tag{10}$$
If $X_n = 0$, the quantities $A_{n+1}$ and $X_{n+1}$ are not defined, and the regular continued fraction for $X$ is $/\!/A_1, \ldots, A_n/\!/$. If $X_n \ne 0$, this definition guarantees that $0 \le X_{n+1} < 1$, so each of the $A$'s is a positive integer. Definition (10) also implies that
$$X = X_0 = \frac{1}{A_1 + X_1} = \frac{1}{A_1 + 1/(A_2 + X_2)} = \cdots;$$
hence
$$X = /\!/A_1, \, \ldots, \, A_{n-1}, \, A_n + X_n/\!/ \tag{11}$$
for all $n \ge 1$, whenever $X_n$ is defined. In particular, we have $X = /\!/A_1, \ldots, A_n/\!/$ when $X_n = 0$. If $X_n \ne 0$, the number $X$ always lies *between* $/\!/A_1, \ldots, A_n/\!/$ and $/\!/A_1, \ldots, A_n + 1/\!/$, since by (7) the quantity $q_n = K_n(A_1, \ldots, A_n + X_n)$ increases monotonically from $K_n(A_1, \ldots, A_n)$ up to $K_n(A_1, \ldots, A_n + 1)$ as $X_n$ increases from $0$ to $1$, and by (9) the continued fraction increases or decreases when $q_n$ increases, according as $n$ is even or odd. In fact,
$$\begin{aligned}
\bigl|X - /\!/A_1, \ldots, A_n/\!/\bigr| &= \bigl|/\!/A_1, \ldots, A_n + X_n/\!/ - /\!/A_1, \ldots, A_n/\!/\bigr| \\
&= \bigl|/\!/A_1, \ldots, A_n, 1/X_n/\!/ - /\!/A_1, \ldots, A_n/\!/\bigr| \\
&= \left|\frac{K_n(A_2, \ldots, A_n, 1/X_n)}{K_{n+1}(A_1, \ldots, A_n, 1/X_n)} - \frac{K_{n-1}(A_2, \ldots, A_n)}{K_n(A_1, \ldots, A_n)}\right| \\
&= 1/\bigl(K_n(A_1, \ldots, A_n) K_{n+1}(A_1, \ldots, A_n, 1/X_n)\bigr) \\
&\le 1/\bigl(K_n(A_1, \ldots, A_n) K_{n+1}(A_1, \ldots, A_n, A_{n+1})\bigr)
\end{aligned} \tag{12}$$
by (5), (7), (8), and (10). Therefore $/\!/A_1, \ldots, A_n/\!/$ is an extremely close approximation to $X$, unless $n$ is small. If $X_n$ is nonzero for all $n$, we obtain an *infinite continued fraction* $/\!/A_1, A_2, A_3, \ldots/\!/$, whose value is defined to be
$$\lim_{n \to \infty} /\!/A_1, A_2, \ldots, A_n/\!/;$$
from inequality (12) it is clear that this limit equals $X$.

The regular continued fraction expansion of real numbers has several properties analogous to the representation of numbers in the decimal system. If we use the formulas above to compute the regular continued fraction expansions of some familiar real numbers, we find, for example, that
$$\begin{aligned}
\tfrac{8}{29} &= /\!/3, 1, 1, 2/\!/; \\
\sqrt{\tfrac{8}{29}} &= /\!/1, 1, 9, 2, 2, 3, 2, 2, 9, 1, 2, 1, 9, 2, 2, 3, 2, 2, 9, 1, 2, 1, 9, 2, 2, 3, 2, 2, 9, 1, \ldots/\!/; \\
\sqrt[3]{2} &= 1 + /\!/3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, 1, 4, 12, 2, 3, 2, 1, 3, 4, 1, 1, 2, 14, 3, \ldots/\!/; \\
\pi &= 3 + /\!/7, 15, 1, 292, 1, 1, 1, 2, 1, 3, 1, 14, 2, 1, 1, 2, 2, 2, 2, 1, 84, 2, 1, 1, 15, 3, 13, \ldots/\!/;
\end{aligned}$$

<!-- [Vol. 2 | Book Page 359 | PDF Page 371] -->
$$\begin{aligned}
e &= 2 + /\!/1, 2, 1, 1, 4, 1, 1, 6, 1, 1, 8, 1, 1, 10, 1, 1, 12, 1, 1, 14, 1, 1, 16, 1, 1, 18, 1, \ldots/\!/; \\
\gamma &= /\!/1, 1, 2, 1, 2, 1, 4, 3, 13, 5, 1, 1, 8, 1, 2, 4, 1, 1, 40, 1, 11, 3, 7, 1, 7, 1, 1, 5, 1, 49, \ldots/\!/; \\
\phi &= 1 + /\!/1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, \ldots/\!/.
\end{aligned} \tag{13}$$
The numbers $A_1, A_2, \ldots$ are called the *partial quotients* of $X$. Notice the regular pattern that appears in the partial quotients for $\sqrt{8/29}$, $\phi$, and $e$; the reasons for this behavior are discussed in exercises 12 and 16. There is no apparent pattern in the partial quotients for $\sqrt[3]{2}$, $\pi$, or $\gamma$.

It is interesting to note that the ancient Greeks' first definition of real numbers, once they had discovered the existence of irrationals, was essentially stated in terms of infinite continued fractions. (Later they adopted the suggestion of Eudoxus that $x = y$ should be defined instead as "$x < r$ if and only if $y < r$, for all rational $r$.") See O. Becker, *Quellen und Studien zur Geschichte Math., Astron., Physik* **B2** (1933), 311–333.

When $X$ is a rational number, the regular continued fraction corresponds in a natural way to Euclid's algorithm. Let us assume that $X = v/u$, where $u > v \ge 0$. The regular continued fraction process starts with $X_0 = X$; let us define $U_0 = u$, $V_0 = v$. Assuming that $X_n = V_n / U_n \ne 0$, (10) becomes
$$A_{n+1} = \lfloor U_n / V_n \rfloor, \qquad X_{n+1} = U_n / V_n - A_{n+1} = (U_n \bmod V_n) / V_n. \tag{14}$$
Therefore, if we define
$$U_{n+1} = V_n, \qquad V_{n+1} = U_n \bmod V_n, \tag{15}$$
the condition $X_n = V_n / U_n$ holds throughout the process. Furthermore, (15) is precisely the transformation made on the variables $u$ and $v$ in Euclid's algorithm (see Algorithm 4.5.2A, step A2). For example, since $\frac{8}{29} = /\!/3, 1, 1, 2/\!/$, we know that Euclid's algorithm applied to $u = 29$ and $v = 8$ will require exactly five division steps, and the quotients $\lfloor u/v \rfloor$ in step A2 will be successively $3, 1, 1, 1$, and $2$. The last partial quotient $A_n$ must always be $2$ or more when $X_n = 0$ and $n \ge 1$, since $X_{n-1}$ is less than unity.

From this correspondence with Euclid's algorithm we can see that the regular continued fraction for $X$ terminates at some step with $X_n = 0$ if and only if $X$ is rational; for it is obvious that $X_n$ cannot be zero if $X$ is irrational, and, conversely, we know that Euclid's algorithm always terminates. If the partial quotients obtained during Euclid's algorithm are $A_1, A_2, \ldots, A_n$, then we have, by (5),
$$\frac{v}{u} = \frac{K_{n-1}(A_2, \ldots, A_n)}{K_n(A_1, A_2, \ldots, A_n)}. \tag{16}$$
This formula holds also if Euclid's algorithm is applied for $u < v$, when $A_1 = 0$. Furthermore, because of relation (8), the continuants $K_{n-1}(A_2, \ldots, A_n)$ and $K_n(A_1, A_2, \ldots, A_n)$ are relatively prime, and the fraction on the right-hand side of (16) is in lowest terms; therefore
$$u = K_n(A_1, A_2, \ldots, A_n) d, \qquad v = K_{n-1}(A_2, \ldots, A_n) d, \tag{17}$$
where $d = \gcd(u, v)$.

<!-- [Vol. 2 | Book Page 360 | PDF Page 372] -->
**The worst case.** We can now apply these observations to determine the behavior of Euclid's algorithm in the worst case, or in other words to give an upper bound on the number of division steps. The worst case occurs when the inputs are consecutive Fibonacci numbers:

**Theorem F.** *For $n \ge 1$, let $u$ and $v$ be integers with $u > v > 0$ such that Euclid's algorithm applied to $u$ and $v$ requires exactly $n$ division steps, and such that $u$ is as small as possible satisfying these conditions. Then $u = F_{n+2}$ and $v = F_{n+1}$.*

*Proof.* By (17), we must have $u = K_n(A_1, A_2, \ldots, A_n) d$, where $A_1, A_2, \ldots, A_n$, and $d$ are positive integers and $A_n \ge 2$. Since $K_n$ is a polynomial with nonnegative coefficients, involving all of the variables, the minimum value is achieved only when $A_1 = 1, \ldots, A_{n-1} = 1$, $A_n = 2$, $d = 1$. Putting these values in (17) yields the desired result. $\blacksquare$

This theorem has the historical claim of being the first practical application of the Fibonacci sequence; since then many other applications of Fibonacci numbers to algorithms and to the study of algorithms have been discovered. The result is essentially due to T. F. de Lagny [*Mém. Acad. Sci.* Paris **11** (1733), 363–364], who tabulated the first several continuants and observed that Fibonacci numbers give the smallest numerator and denominator for continued fractions of a given length. He did not explicitly mention gcd calculation, however; the connection between Fibonacci numbers and Euclid's algorithm was first pointed out by É. Léger [*Correspondance Math. et Physique* **9** (1837), 483–485.]

Shortly afterwards, P. J. É. Finck [*Traité Élémentaire d'Arithmétique* (Strasbourg: 1841), 44] proved by another method that $\gcd(u, v)$ takes at most $2 \lg v + 1$ steps, when $u > v > 0$; and G. Lamé [*Comptes Rendus Acad. Sci.* Paris **19** (1844), 867–870] improved this to $5\lceil \log_{10}(v + 1) \rceil$. Full details about these pioneering studies in the analysis of algorithms appear in a interesting review by J. O. Shallit, *Historia Mathematica* **21** (1994), 401–419. A more precise estimate of the worst case is, however, a direct consequence of Theorem F:

**Corollary L.** If $0 \le v < N$, the number of division steps required when Algorithm 4.5.2A is applied to $u$ and $v$ is at most $\lfloor \log_\phi(3 - \phi)N \rfloor$.

*Proof.* After step A1 we have $v > u \bmod v$. Therefore by Theorem F, the maximum number of steps, $n$, occurs when $v = F_{n+1}$ and $u \bmod v = F_n$. Since $F_{n+1} < N$, we have $\phi^{n+1}/\sqrt{5} < N$ (see Eq. 1.2.8-(15)); thus $\phi^n < (\sqrt{5}/\phi) N = (3 - \phi) N$. $\blacksquare$

The quantity $\log_\phi(3 - \phi)N$ is approximately equal to $2.078 \ln N + .6723 \approx 4.785 \log_{10} N + .6723$. See exercises 31, 36, and 38 for extensions of Theorem F.

**An approximate model.** Now that we know the maximum number of division steps that can occur, let us attempt to find the *average* number. Let $T(m, n)$ be the number of division steps that occur when $u = m$ and $v = n$ are input to Euclid's algorithm. Thus
$$T(m, 0) = 0; \qquad T(m, n) = 1 + T(n, m \bmod n) \quad \text{if } n \ge 1. \tag{18}$$

<!-- [Vol. 2 | Book Page 361 | PDF Page 373] -->
Let $T_n$ be the average number of division steps when $v = n$ and when $u$ is chosen at random; since only the value of $u \bmod v$ affects the algorithm after the first division step, we have
$$T_n = \frac{1}{n} \sum_{0 \le k < n} T(k, n). \tag{19}$$
For example, $T(0, 5) = 1$, $T(1, 5) = 2$, $T(2, 5) = 3$, $T(3, 5) = 4$, $T(4, 5) = 3$, so
$$T_5 = \tfrac{1}{5}(1 + 2 + 3 + 4 + 3) = 2\tfrac{3}{5}.$$

Our goal is to estimate $T_n$ for large $n$. One idea is to try an approximation suggested by R. W. Floyd: We might assume that, for $0 \le k < n$, the value of $n$ is essentially "random" modulo $k$, so that we can set
$$T_n \approx 1 + \frac{1}{n}(T_0 + T_1 + \cdots + T_{n-1}).$$
Then $T_n \approx S_n$, where the sequence $\langle S_n \rangle$ is the solution to the recurrence relation
$$S_0 = 0, \qquad S_n = 1 + \frac{1}{n}(S_0 + S_1 + \cdots + S_{n-1}), \qquad n \ge 1. \tag{20}$$
This recurrence is easy to solve by noting that
$$\begin{aligned}
S_{n+1} &= 1 + \frac{1}{n + 1}(S_0 + S_1 + \cdots + S_{n-1} + S_n) \\
&= 1 + \frac{1}{n + 1}\bigl(n(S_n - 1) + S_n\bigr) = S_n + \frac{1}{n + 1};
\end{aligned}$$
hence $S_n$ is $1 + \frac{1}{2} + \cdots + \frac{1}{n} = H_n$, a harmonic number. The approximation $T_n \approx S_n$ now suggests that we might have $T_n \approx \ln n + O(1)$.

Comparison of this approximation with tables of the true value of $T_n$ show, however, that $\ln n$ is too large; $T_n$ does not grow this fast. Our tentative assumption that $n$ is random modulo $k$ must therefore be too pessimistic. And indeed, a closer look shows that the average value of $n \bmod k$ is less than the average value of $\frac{1}{2}k$, in the range $1 \le k \le n$:
$$\begin{aligned}
\frac{1}{n} \sum_{1 \le k \le n} (n \bmod k) &= \frac{1}{n} \sum_{1 \le k, q \le n} (n - qk)\bigl[\lfloor n/(q + 1) \rfloor < k \le \lfloor n/q \rfloor\bigr] \\
&= n - \frac{1}{n} \sum_{1 \le q \le n} q \left(\binom{\lfloor n/q \rfloor + 1}{2} - \binom{\lfloor n/(q + 1) \rfloor + 1}{2}\right) \\
&= n - \frac{1}{n} \sum_{1 \le q \le n} \binom{\lfloor n/q \rfloor + 1}{2} \\
&= \left(1 - \frac{\pi^2}{12}\right) n + O(\log n)
\end{aligned} \tag{21}$$
(see exercise 4.5.2–10(c)). This is only about $.1775n$, not $.25n$; so the value of $n \bmod k$ tends to be smaller than Floyd's model predicts, and Euclid's algorithm works faster than we might expect.

<!-- [Vol. 2 | Book Page 362 | PDF Page 374] -->
**A continuous model.** The behavior of Euclid's algorithm with $v = N$ is essentially determined by the behavior of the regular continued fraction process when $X = 0/N, 1/N, \ldots, (N - 1)/N$. When $N$ is very large, we therefore want to study the behavior of regular continued fractions when $X$ is essentially a random real number, uniformly distributed in $[0 \mathinner{.\,.} 1)$. Consider the distribution function
$$F_n(x) = \Pr(X_n \le x), \qquad \text{for } 0 \le x \le 1, \tag{22}$$
given a uniform distribution of $X = X_0$. By the definition of regular continued fractions, we have $F_0(x) = x$, and
$$\begin{aligned}
F_{n+1}(x) &= \sum_{k \ge 1} \Pr(k \le 1/X_n \le k + x) \\
&= \sum_{k \ge 1} \Pr\bigl(1/(k + x) \le X_n \le 1/k\bigr) \\
&= \sum_{k \ge 1} \bigl(F_n(1/k) - F_n(1/(k + x))\bigr).
\end{aligned} \tag{23}$$
If the distributions $F_0(x), F_1(x), \ldots$ defined by these formulas approach a limiting distribution $F_\infty(x) = F(x)$, we will have
$$F(x) = \sum_{k \ge 1} \bigl(F(1/k) - F(1/(k + x))\bigr). \tag{24}$$
(An analogous relation, 4.5.2–(36), arose in our study of the binary gcd algorithm.) One function that satisfies (24) is $F(x) = \log_b(1 + x)$, for any base $b > 1$; see exercise 19. The further condition $F(1) = 1$ implies that we should take $b = 2$. Thus it is reasonable to make a guess that $F(x) = \lg(1 + x)$, and that $F_n(x)$ approaches this behavior.

We might conjecture, for example, that $F(\frac{1}{2}) = \lg(\frac{3}{2}) \approx 0.58496$; let us see how close $F_n(\frac{1}{2})$ comes to this value for small $n$. We have $F_0(\frac{1}{2}) = 0.50000$, and
$$\begin{aligned}
F_1(x) &= \sum_{k \ge 1} \left(\frac{1}{k} - \frac{1}{k + x}\right) = H_x; \\
F_1(\tfrac{1}{2}) &= H_{1/2} = 2 - 2\ln 2 \approx 0.61371; \\
F_2(\tfrac{1}{2}) &= H_{2/2} - H_{2/3} + H_{2/4} - H_{2/5} + H_{2/6} - H_{2/7} + \cdots.
\end{aligned}$$
(See Table 3 of Appendix A.) The power series expansion
$$H_x = \zeta(2)x - \zeta(3)x^2 + \zeta(4)x^3 - \zeta(5)x^5 + \cdots \tag{25}$$
makes it feasible to compute the numerical value
$$F_2(\tfrac{1}{2}) = 0.57655\,93276\,99914\,08418\,82618\,72122\,27055\,92452 - . \tag{26}$$
We're getting closer to $0.58496$; but it is not immediately clear how to get a good estimate of $F_n(\frac{1}{2})$ for $n = 3$, much less for really large values of $n$.

<!-- [Vol. 2 | Book Page 363 | PDF Page 375] -->
The distributions $F_n(x)$ were first studied by C. F. Gauss, who first thought of the problem on February 5, 1799. His notebook for 1800 lists various recurrence relations and gives a brief table of values, including the (inaccurate) approximation $F_2(\frac{1}{2}) \approx 0.5748$. After performing these calculations, Gauss wrote, "Tam complicatæ evadunt, ut nulla spes superesse videatur"; i.e., "They come out so complicated that no hope appears to be left." Twelve years later, he wrote a letter to Laplace in which he posed the problem as one he could not resolve to his satisfaction. He said, "I found by very simple reasoning that, for $n$ infinite, $F_n(x) = \log(1 + x)/\log 2$. But the efforts that I made since then in my inquiries to assign $F_n(x) - \log(1 + x)/\log 2$ for very large but not infinite values of $n$ were fruitless." He never published his "very simple reasoning," and it is not completely clear that he had found a rigorous proof. [See Gauss's *Werke*, vol. $10^1$, 552–556.] More than 100 years went by before a proof was finally published, by R. O. Kuz'min [*Atti del Congresso Internazionale dei Matematici* **6** (Bologna, 1928), 83–89], who showed that
$$F_n(x) = \lg(1 + x) + O(e^{-A\sqrt{n}})$$
for some positive constant $A$. The error term was improved to $O(e^{-An})$ by Paul Lévy shortly afterwards [*Bull. Soc. Math. de France* **57** (1929), 178–194]\*; but Gauss's problem, namely to find the asymptotic behavior of $F_n(x) - \lg(1 + x)$, was not really resolved until 1974, when Eduard Wirsing published a beautiful analysis of the situation [*Acta Arithmetica* **24** (1974), 507–528]. We shall study the simplest aspects of Wirsing's approach here, since his method is an instructive use of linear operators.

If $G$ is any function of $x$ defined for $0 \le x \le 1$, let $SG$ be the function defined by
$$SG(x) = \sum_{k \ge 1} \left(G\left(\frac{1}{k}\right) - G\left(\frac{1}{k + x}\right)\right). \tag{27}$$
Thus, $S$ is an operator that changes one function into another. In particular, by (23) we have $F_{n+1}(x) = SF_n(x)$, hence
$$F_n = S^n F_0. \tag{28}$$
(In this discussion $F_n$ stands for a distribution function, *not* for a Fibonacci number.) Notice that $S$ is a "linear operator"; that is, $S(cG) = c(SG)$ for all constants $c$, and $S(G_1 + G_2) = SG_1 + SG_2$.

Now if $G$ has a bounded first derivative, we can differentiate (27) term by term to show that
$$(SG)'(x) = \sum_{k \ge 1} \frac{1}{(k + x)^2} G'\left(\frac{1}{k + x}\right); \tag{29}$$
hence $SG$ also has a bounded first derivative. (Term-by-term differentiation of a convergent series is justified when the series of derivatives is uniformly

---
\* An exposition of Lévy's interesting proof appeared in the first edition of this book.

<!-- [Vol. 2 | Book Page 364 | PDF Page 376] -->
convergent; see, for example, K. Knopp, *Theory and Application of Infinite Series* (Glasgow: Blackie, 1951), §47.)

Let $H = SG$, and let $g(x) = (1 + x)G'(x)$, $h(x) = (1 + x)H'(x)$. It follows that
$$\begin{aligned}
h(x) &= \sum_{k \ge 1} \frac{1 + x}{(k + x)^2} \left(1 + \frac{1}{k + x}\right)^{-1} g\left(\frac{1}{k + x}\right) \\
&= \sum_{k \ge 1} \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) g\left(\frac{1}{k + x}\right).
\end{aligned}$$
In other words, $h = Tg$, where $T$ is the linear operator defined by
$$Tg(x) = \sum_{k \ge 1} \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) g\left(\frac{1}{k + x}\right). \tag{30}$$

Continuing, we see that if $g$ has a bounded first derivative, we can differentiate term by term to show that $Tg$ does also:
$$\begin{aligned}
(Tg)'(x) &= -\sum_{k \ge 1} \Bigg(\left(\frac{k}{(k + 1 + x)^2} - \frac{k - 1}{(k + x)^2}\right) g\left(\frac{1}{k + x}\right) \\
&\qquad\qquad\quad + \left(\frac{k}{k + 1 + x} - \frac{k - 1}{k + x}\right) \frac{1}{(k + x)^2} g'\left(\frac{1}{k + x}\right)\Bigg) \\
&= -\sum_{k \ge 1} \Bigg(\frac{k}{(k + 1 + x)^2} \left(g\left(\frac{1}{k + x}\right) - g\left(\frac{1}{k + 1 + x}\right)\right) \\
&\qquad\qquad\quad + \frac{1 + x}{(k + x)^3(k + 1 + x)} g'\left(\frac{1}{k + x}\right)\Bigg).
\end{aligned}$$
There is consequently a third linear operator, $U$, such that $(Tg)' = -U(g')$, namely
$$U\varphi(x) = \sum_{k \ge 1} \left(\frac{k}{(k + 1 + x)^2} \int_{1/(k+1+x)}^{1/(k+x)} \varphi(t)\,dt + \frac{1 + x}{(k + x)^3(k + 1 + x)} \varphi\left(\frac{1}{k + x}\right)\right). \tag{31}$$

What is the relevance of all this to our problem? Well, if we set
$$\begin{aligned}
F_n(x) &= \lg(1 + x) + R_n\bigl(\lg(1 + x)\bigr), \tag{32} \\
f_n(x) &= (1 + x)F_n'(x) = \frac{1}{\ln 2}\bigl(1 + R_n'(\lg(1 + x))\bigr), \tag{33}
\end{aligned}$$
we have
$$f_n'(x) = R_n''\bigl(\lg(1 + x)\bigr) / \bigl((\ln 2)^2(1 + x)\bigr); \tag{34}$$
the effect of the $\lg(1 + x)$ term disappears, after these transformations. Furthermore, since $F_n = S^n F_0$, we have $f_n = T^n f_0$ and $f_n' = (-1)^n U^n f_0'$. Both $F_n$ and $f_n$ have bounded derivatives, by induction on $n$. Thus (34) becomes
$$(-1)^n R_n''\bigl(\lg(1 + x)\bigr) = (1 + x)(\ln 2)^2 U^n f_0'(x). \tag{35}$$

<!-- [Vol. 2 | Book Page 365 | PDF Page 377] -->
Now $F_0(x) = x$, $f_0(x) = 1 + x$, and $f_0'(x)$ is the constant function $1$. We are going to show that the operator $U^n$ takes the constant function into a function with very small values, hence $|R_n''(x)|$ must be very small for $0 \le x \le 1$. Finally we can clinch the argument by showing that $R_n(x)$ itself is small: Since we have $R_n(0) = R_n(1) = 0$, it follows from a well-known interpolation formula (see exercise 4.6.4–15 with $x_0 = 0$, $x_1 = x$, $x_2 = 1$) that
$$R_n(x) = -\frac{x(1 - x)}{2} R_n''\bigl(\xi_n(x)\bigr) \tag{36}$$
for some function $\xi_n(x)$, where $0 \le \xi_n(x) \le 1$ when $0 \le x \le 1$.

Thus everything hinges on our being able to prove that $U^n$ produces small function values, where $U$ is the linear operator defined in (31). Notice that $U$ is a *positive* operator, in the sense that $U\varphi(x) \ge 0$ for all $x$ if $\varphi(x) \ge 0$ for all $x$. It follows that $U$ is order-preserving: If $\varphi_1(x) \le \varphi_2(x)$ for all $x$ then we have $U\varphi_1(x) \le U\varphi_2(x)$ for all $x$.

One way to exploit this property is to find a function $\varphi$ for which we can calculate $U\varphi$ exactly, and to use constant multiples of this function to bound the ones that we are really interested in. First let us look for a function $g$ such that $Tg$ is easy to compute. If we consider functions defined for all $x \ge 0$, instead of only on $[0 \mathinner{.\,.} 1]$, it is easy to remove the summation from (27) by observing that
$$SG(x + 1) - SG(x) = G\left(\frac{1}{1 + x}\right) - \lim_{k \to \infty} G\left(\frac{1}{k + x}\right) = G\left(\frac{1}{1 + x}\right) - G(0) \tag{37}$$
when $G$ is continuous. Since $T\bigl((1 + x)G'\bigr) = (1 + x)(SG)'$, it follows (see exercise 20) that
$$\frac{Tg(x)}{1 + x} - \frac{Tg(1 + x)}{2 + x} = \left(\frac{1}{1 + x} - \frac{1}{2 + x}\right) g\left(\frac{1}{1 + x}\right). \tag{38}$$
If we set $Tg(x) = 1/(1 + x)$, we find that the corresponding value of $g(x)$ is $1 + x - 1/(1 + x)$. Let $\varphi(x) = g'(x) = 1 + 1/(1 + x)^2$, so that $U\varphi(x) = -(Tg)'(x) = 1/(1 + x)^2$; this is the function $\varphi$ we have been looking for.

For this choice of $\varphi$ we have $2 \le \varphi(x)/U\varphi(x) = (1 + x)^2 + 1 \le 5$ for $0 \le x \le 1$, hence
$$\tfrac{1}{5}\varphi \le U\varphi \le \tfrac{1}{2}\varphi.$$
By the positivity of $U$ and $\varphi$ we can apply $U$ to this inequality again, obtaining $\frac{1}{25}\varphi \le \frac{1}{5}U\varphi \le U^2\varphi \le \frac{1}{2}U\varphi \le \frac{1}{4}\varphi$; and after $n - 1$ applications we have
$$5^{-n}\varphi \le U^n\varphi \le 2^{-n}\varphi \tag{39}$$
for this particular $\varphi$. Let $\chi(x) = f_0'(x) = 1$ be the constant function; then for $0 \le x \le 1$ we have $\frac{5}{4}\chi \le \varphi \le 2\chi$, hence
$$\tfrac{5}{8} 5^{-n} \chi \le \tfrac{1}{2} 5^{-n} \varphi \le \tfrac{1}{2} U^n \varphi \le U^n \chi \le \tfrac{4}{5} U^n \varphi \le \tfrac{4}{5} 2^{-n} \varphi \le \tfrac{8}{5} 2^{-n} \chi.$$
It follows by (35) that
$$\tfrac{5}{8}(\ln 2)^2 5^{-n} \le (-1)^n R_n''(x) \le \tfrac{16}{5}(\ln 2)^2 2^{-n}, \qquad \text{for } 0 \le x \le 1;$$
hence by (32) and (36) we have proved the following result:

<!-- [Vol. 2 | Book Page 366 | PDF Page 378] -->
**Theorem W.** *The distribution $F_n(x)$ equals $\lg(1 + x) + O(2^{-n})$ as $n \to \infty$. In fact, $F_n(x) - \lg(1 + x)$ lies between $\frac{5}{16}(-1)^{n+1} 5^{-n}\bigl(\ln(1 + x)\bigr)\bigl(\ln 2/(1 + x)\bigr)$ and $\frac{8}{5}(-1)^{n+1} 2^{-n}\bigl(\ln(1 + x)\bigr)\bigl(\ln 2/(1 + x)\bigr)$, for $0 \le x \le 1$.* $\blacksquare$

With a slightly different choice of $\varphi$, we can obtain tighter bounds (see exercise 21). In fact, Wirsing went much further in his paper, proving that
$$F_n(x) = \lg(1 + x) + (-\lambda)^n \Psi(x) + O\bigl(x(1 - x)(\lambda - 0.031)^n\bigr), \tag{40}$$
where
$$\begin{aligned}
\lambda &= 0.30366\,30028\,98732\,65859\,74481\,21901\,55623\,31109 - \\
&= /\!/3, 3, 2, 2, 3, 13, 1, 174, 1, 1, 1, 2, 2, 2, 1, 1, 1, 2, 2, 1, \ldots/\!/
\end{aligned} \tag{41}$$
is a fundamental constant (apparently unrelated to more familiar constants), and where $\Psi$ is an interesting function that is analytic in the entire complex plane except for the negative real axis from $-1$ to $-\infty$. Wirsing's function satisfies $\Psi(0) = \Psi(1) = 0$, $\Psi'(0) < 0$, and $S\Psi = -\lambda\Psi$; thus by (37) it satisfies the identity
$$\Psi(z) - \Psi(z + 1) = \frac{1}{\lambda} \Psi\left(\frac{1}{1 + z}\right). \tag{42}$$
Furthermore, Wirsing demonstrated that
$$\Psi\left(-\frac{u}{v} + \frac{i}{N}\right) = c\lambda^{-n} \log N + O(1) \qquad \text{as } N \to \infty, \tag{43}$$
where $c$ is a constant and $n = T(u, v)$ is the number of iterations when Euclid's algorithm is applied to the integers $u > v > 0$.

A complete solution to Gauss's problem was found a few years later by K. I. Babenko [*Doklady Akad. Nauk SSSR* **238** (1978), 1021–1024], who used powerful techniques of functional analysis to prove that
$$F_n(x) = \lg(1 + x) + \sum_{j \ge 2} \lambda_j^n \Psi_j(x) \tag{44}$$
for all $0 \le x \le 1$, $n \ge 1$. Here $|\lambda_2| > |\lambda_3| \ge |\lambda_4| \ge \cdots$, and each $\Psi_j(z)$ is an analytic function in the complex plane except for a cut at $[-\infty \mathinner{.\,.} -1]$. The function $\Psi_2$ is Wirsing's $\Psi$, and $\lambda_2 = -\lambda$, while $\lambda_3 \approx 0.10088$, $\lambda_4 \approx -0.03550$, $\lambda_5 \approx 0.01284$, $\lambda_6 \approx -0.00472$, $\lambda_7 \approx 0.00175$. Babenko also established further properties of the eigenvalues $\lambda_j$, proving in particular that they are exponentially small as $j \to \infty$, and that the sum for $j \ge k$ in (44) is bounded by $(\pi^2/6)|\lambda_k|^{n-1} \min(x, 1 - x)$. [Further information appears in papers by Babenko and Yuriev, *Doklady Akad. Nauk SSSR* **240** (1978), 1273–1276; Mayer and Roepstorff, *J. Statistical Physics* **47** (1987), 149–171; **50** (1988), 331–344; D. Hensley, *J. Number Theory* **49** (1994), 142–182; Daudé, Flajolet, and Vallée, *Lecture Notes in Comp. Sci.* **877** (1994), 144–158; Flajolet and Vallée, *Theoretical Comp. Sci.* **188** (1997), to appear.] The 40-place value of $\lambda$ in (41) was computed by John Hershberger.

<!-- [Vol. 2 | Book Page 367 | PDF Page 379] -->
**From continuous to discrete.** We have now derived results about the probability distributions for continued fractions when $X$ is a real number uniformly distributed in the interval $[0 \mathinner{.\,.} 1)$. But a real number is rational with probability zero—almost all numbers are irrational—so these results do not apply directly to Euclid's algorithm. Before we can apply Theorem W to our problem, some technicalities must be overcome. Consider the following observation based on elementary measure theory:

**Lemma M.** *Let $I_1, I_2, \ldots, J_1, J_2, \ldots$ be pairwise disjoint intervals contained in the interval $[0 \mathinner{.\,.} 1)$, and let*
$$\mathcal{I} = \bigcup_{k \ge 1} I_k, \qquad \mathcal{J} = \bigcup_{k \ge 1} J_k, \qquad \mathcal{K} = [0 \mathinner{.\,.} 1] \setminus (\mathcal{I} \cup \mathcal{J}).$$
*Assume that $\mathcal{K}$ has measure zero. Let $P_n$ be the set $\{0/n, 1/n, \ldots, (n - 1)/n\}$. Then*
$$\lim_{n \to \infty} \frac{|\mathcal{I} \cap P_n|}{n} = \mu(\mathcal{I}). \tag{45}$$
Here $\mu(\mathcal{I})$ is the Lebesgue measure of $\mathcal{I}$, namely, $\sum_{k \ge 1} \text{length}(I_k)$; and $|\mathcal{I} \cap P_n|$ denotes the number of elements in the set $\mathcal{I} \cap P_n$.

*Proof.* Let $\mathcal{I}_N = \bigcup_{1 \le k \le N} I_k$ and $\mathcal{J}_N = \bigcup_{1 \le k \le N} J_k$. Given $\epsilon > 0$, find $N$ large enough so that $\mu(\mathcal{I}_N) + \mu(\mathcal{J}_N) \ge 1 - \epsilon$, and let
$$\mathcal{K}_N = \mathcal{K} \cup \bigcup_{k > N} I_k \cup \bigcup_{k > N} J_k.$$
If $I$ is an interval, having any of the forms $(a \mathinner{.\,.} b)$ or $[a \mathinner{.\,.} b)$ or $(a \mathinner{.\,.} b]$ or $[a \mathinner{.\,.} b]$, it is clear that $\mu(I) = b - a$ and
$$n\mu(I) - 1 \le |I \cap P_n| \le n\mu(I) + 1.$$
Now let $r_n = |\mathcal{I}_N \cap P_n|$, $s_n = |\mathcal{J}_N \cap P_n|$, $t_n = |\mathcal{K}_N \cap P_n|$; we have
$$\begin{gathered}
r_n + s_n + t_n = n; \\
n\mu(\mathcal{I}_N) - N \le r_n \le n\mu(\mathcal{I}_N) + N; \\
n\mu(\mathcal{J}_N) - N \le s_n \le n\mu(\mathcal{J}_N) + N.
\end{gathered}$$
Hence
$$\begin{aligned}
\mu(\mathcal{I}) - \frac{N}{n} - \epsilon \le \mu(\mathcal{I}_N) - \frac{N}{n} \le \frac{r_n}{n} &\le \frac{r_n + t_n}{n} \\
&= 1 - \frac{s_n}{n} \le 1 - \mu(\mathcal{J}_N) + \frac{N}{n} \le \mu(\mathcal{I}) + \frac{N}{n} + \epsilon.
\end{aligned}$$
This holds for all $n$ and for all $\epsilon$; hence $\lim_{n \to \infty} r_n/n = \mu(\mathcal{I})$. $\blacksquare$

Exercise 25 shows that Lemma M is not trivial, in the sense that some rather restrictive hypotheses are needed to prove (45).

**Distribution of partial quotients.** Now we put Theorem W and Lemma M together to derive some solid facts about Euclid's algorithm.

<!-- [Vol. 2 | Book Page 368 | PDF Page 380] -->
**Theorem E.** *Let $n$ and $k$ be positive integers, and let $p_k(a, n)$ be the probability that the $(k + 1)$st quotient $A_{k+1}$ in Euclid's algorithm is equal to $a$, when $v = n$ and $u$ is chosen at random. Then*
$$\lim_{n \to \infty} p_k(a, n) = F_k\left(\frac{1}{a}\right) - F_k\left(\frac{1}{a + 1}\right),$$
*where $F_k(x)$ is the distribution function (22).*

*Proof.* The set $\mathcal{I}$ of all $X$ in $[0 \mathinner{.\,.} 1)$ for which $A_{k+1} = a$ is a union of disjoint intervals, and so is the set $\mathcal{J}$ of all $X$ for which $A_{k+1} \ne a$. Lemma M therefore applies, with $\mathcal{K}$ the set of all $X$ for which $A_{k+1}$ is undefined. Furthermore, $F_k(1/a) - F_k\bigl(1/(a + 1)\bigr)$ is the probability that $1/(a + 1) < X_k \le 1/a$, which is $\mu(\mathcal{I})$, the probability that $A_{k+1} = a$. $\blacksquare$

As a consequence of Theorems E and W, we can say that a quotient equal to $a$ occurs with the approximate probability
$$\lg(1 + 1/a) - \lg\bigl(1 + 1/(a + 1)\bigr) = \lg\bigl((a + 1)^2 / ((a + 1)^2 - 1)\bigr).$$
Thus
$$\begin{aligned}
\text{a quotient of $1$ occurs about $\lg(\tfrac{4}{3}) = 41.504$ percent of the time;} \\
\text{a quotient of $2$ occurs about $\lg(\tfrac{9}{8}) = 16.993$ percent of the time;} \\
\text{a quotient of $3$ occurs about $\lg(\tfrac{16}{15}) = \phantom{0}9.311$ percent of the time;} \\
\text{a quotient of $4$ occurs about $\lg(\tfrac{25}{24}) = \phantom{0}5.889$ percent of the time.}
\end{aligned}$$
Actually, if Euclid's algorithm produces the quotients $A_1, A_2, \ldots, A_t$, the nature of the proofs above will guarantee this behavior only for $A_k$ when $k$ is comparatively small with respect to $t$; the values $A_{t-1}, A_{t-2}, \ldots$ are not covered by this proof. But we can in fact show that the distribution of the last quotients $A_{t-1}, A_{t-2}, \ldots$ is essentially the same as the first.

For example, consider the regular continued fraction expansions for the set of all proper fractions whose denominator is $29$:
$$\begin{array}{llll}
\frac{1}{29} = /\!/29/\!/ & \frac{8}{29} = /\!/3, 1, 1, 2/\!/ & \frac{15}{29} = /\!/1, 1, 14/\!/ & \frac{22}{29} = /\!/1, 3, 7/\!/ \\[3pt]
\frac{2}{29} = /\!/14, 2/\!/ & \frac{9}{29} = /\!/3, 4, 2/\!/ & \frac{16}{29} = /\!/1, 1, 4, 3/\!/ & \frac{23}{29} = /\!/1, 3, 1, 5/\!/ \\[3pt]
\frac{3}{29} = /\!/9, 1, 2/\!/ & \frac{10}{29} = /\!/2, 1, 9/\!/ & \frac{17}{29} = /\!/1, 1, 2, 2, 2/\!/ & \frac{24}{29} = /\!/1, 4, 1, 4/\!/ \\[3pt]
\frac{4}{29} = /\!/7, 4/\!/ & \frac{11}{29} = /\!/2, 1, 1, 1, 3/\!/ & \frac{18}{29} = /\!/1, 1, 1, 1, 1, 3/\!/ & \frac{25}{29} = /\!/1, 6, 4/\!/ \\[3pt]
\frac{5}{29} = /\!/5, 1, 4/\!/ & \frac{12}{29} = /\!/2, 2, 2, 2/\!/ & \frac{19}{29} = /\!/1, 1, 1, 9/\!/ & \frac{26}{29} = /\!/1, 8, 1, 2/\!/ \\[3pt]
\frac{6}{29} = /\!/4, 1, 5/\!/ & \frac{13}{29} = /\!/2, 4, 3/\!/ & \frac{20}{29} = /\!/1, 2, 4, 2/\!/ & \frac{27}{29} = /\!/1, 13, 2/\!/ \\[3pt]
\frac{7}{29} = /\!/4, 7/\!/ & \frac{14}{29} = /\!/2, 14/\!/ & \frac{21}{29} = /\!/1, 2, 1, 1, 1, 2/\!/ & \frac{28}{29} = /\!/1, 28/\!/
\end{array}$$
Several things can be observed in this table.

a) As mentioned earlier, the last quotient is always $2$ or more. Furthermore, we have the obvious identity
$$/\!/x_1, \ldots, x_{n-1}, x_n + 1/\!/ = /\!/x_1, \ldots, x_{n-1}, x_n, 1/\!/, \tag{46}$$

<!-- [Vol. 2 | Book Page 369 | PDF Page 381] -->
which shows how continued fractions whose last quotient is unity are related to regular continued fractions.

b) The values in the right-hand columns have a simple relationship to the values in the left-hand columns; can the reader see the correspondence before reading any further? The relevant identity is
$$1 - /\!/x_1, x_2, \ldots, x_n/\!/ = /\!/1, x_1 - 1, x_2, \ldots, x_n/\!/; \tag{47}$$
see exercise 9.

c) There is symmetry between left and right in the first two columns: If $/\!/A_1, A_2, \ldots, A_t/\!/$ occurs, so does $/\!/A_t, \ldots, A_2, A_1/\!/$. This will always be the case (see exercise 26).

d) If we examine all of the quotients in the table, we find that there are $96$ in all, of which $\frac{39}{96} = 40.6$ percent are equal to $1$, $\frac{21}{96} = 21.9$ percent are equal to $2$, $\frac{8}{96} = 8.3$ percent are equal to $3$; this agrees reasonably well with the probabilities listed above.

**The number of division steps.** Let us now return to our original problem and investigate $T_n$, the average number of division steps when $v = n$. (See Eq. (19).) Here are some sample values of $T_n$:
$$\begin{array}{rccccccccccc}
n = & 95 & 96 & 97 & 98 & 99 & 100 & 101 & 102 & 103 & 104 & 105 \\
T_n = & 5.0 & 4.4 & 5.3 & 4.8 & 4.7 & 4.6 & 5.3 & 4.6 & 5.3 & 4.7 & 4.6 \\[4pt]
n = & 996 & 997 & 998 & 999 & 1000 & 1001 & \cdots & 9999 & 10000 & 10001 \\
T_n = & 6.5 & 7.3 & 7.0 & 6.8 & 6.4 & 6.7 & \cdots & 8.6 & 8.3 & 9.1 \\[4pt]
n = & 49998 & 49999 & 50000 & 50001 & \cdots & 99999 & 100000 & 100001 \\
T_n = & 9.8 & 10.6 & 9.7 & 10.0 & \cdots & 10.7 & 10.3 & 11.0
\end{array}$$
Notice the somewhat erratic behavior; $T_n$ tends to be larger than its neighbors when $n$ is prime, and it is correspondingly lower when $n$ has many divisors. (In this list, $97$, $101$, $103$, $997$, and $49999$ are primes; $10001 = 73 \cdot 137$; $49998 = 2 \cdot 3 \cdot 13 \cdot 641$; $50001 = 3 \cdot 7 \cdot 2381$; $99999 = 3 \cdot 3 \cdot 41 \cdot 271$; and $100001 = 11 \cdot 9091$.) It is not difficult to understand why this happens: If $\gcd(u, v) = d$, Euclid's algorithm applied to $u$ and $v$ behaves essentially the same as if it were applied to $u/d$ and $v/d$. Therefore, when $v = n$ has several divisors, there are many choices of $u$ for which $n$ behaves as if it were smaller.

Accordingly let us consider *another* quantity, $\tau_n$, which is the average number of division steps when $v = n$ and when $u$ is *relatively prime* to $n$. Thus
$$\tau_n = \frac{1}{\varphi(n)} \sum_{\substack{0 \le m < n \\ m \perp n}} T(m, n). \tag{48}$$
It follows that
$$T_n = \frac{1}{n} \sum_{d \backslash n} \varphi(d) \tau_d. \tag{49}$$

<!-- [Vol. 2 | Book Page 370 | PDF Page 382] -->
Here is a table of $\tau_n$ for the same values of $n$ considered above:
$$\begin{array}{rccccccccccc}
n = & 95 & 96 & 97 & 98 & 99 & 100 & 101 & 102 & 103 & 104 & 105 \\
\tau_n = & 5.4 & 5.3 & 5.3 & 55.6 & 5.2 & 5.2 & 5.4 & 5.3 & 5.4 & 5.3 & 5.6 \\[4pt]
n = & 996 & 997 & 998 & 999 & 1000 & 1001 & \cdots & 9999 & 10000 & 10001 \\
\tau_n = & 7.2 & 7.3 & 7.3 & 7.3 & 7.3 & 7.4 & \cdots & 9.21 & 9.21 & 9.22 \\[4pt]
n = & 49998 & 49999 & 50000 & 50001 & \cdots & 99999 & 100000 & 100001 \\
\tau_n = & 10.59 & 10.58 & 10.57 & 10.59 & \cdots & 11.170 & 11.172 & 11.172
\end{array}$$
Clearly $\tau_n$ is much more well-behaved than $T_n$, and it should be more susceptible to analysis. Inspection of a table of $\tau_n$ for small $n$ reveals some curious anomalies; for example, $\tau_{50} = \tau_{100}$ and $\tau_{60} = \tau_{120}$. But as $n$ grows, the values of $\tau_n$ behave quite regularly indeed, as the table indicates, and they show no significant relation to the factorization properties of $n$. If these values $\tau_n$ are plotted as functions of $\ln n$ on graph paper, for the values of $\tau_n$ given above, they lie very nearly on the straight line
$$\tau_n \approx 0.843 \ln n + 1.47. \tag{50}$$

We can account for this behavior if we study the regular continued fraction process a little further. In Euclid's algorithm as expressed in (15) we have
$$\frac{V_0}{U_0} \frac{V_1}{U_1} \ldots \frac{V_{t-1}}{U_{t-1}} = \frac{V_{t-1}}{U_0},$$
since $U_{k+1} = V_k$; therefore if $U = U_0$ and $V = V_0$ are relatively prime, and if there are $t$ division steps, we have
$$X_0 X_1 \ldots X_{t-1} = 1/U.$$
Setting $U = N$ and $V = m < N$, we find that
$$\ln X_0 + \ln X_1 + \cdots + \ln X_{t-1} = -\ln N. \tag{51}$$
We know the approximate distribution of $X_0, X_1, X_2, \ldots$, so we can use this equation to estimate
$$t = T(N, m) = T(m, N) - 1.$$

Returning to the formulas preceding Theorem W, we find that the average value of $\ln X_n$, when $X_0$ is a real number uniformly distributed in $[0 \mathinner{.\,.} 1)$, is
$$\int_0^1 \ln x \, F_n'(x)\,dx = \int_0^1 \ln x \, f_n(x)\,dx / (1 + x), \tag{52}$$
where $f_n(x)$ is defined in (33). Now
$$f_n(x) = \frac{1}{\ln 2} + O(2^{-n}), \tag{53}$$

<!-- [Vol. 2 | Book Page 371 | PDF Page 383] -->
using the facts we have derived earlier (see exercise 23); hence the average value of $\ln X_n$ is very well approximated by
$$\begin{aligned}
\frac{1}{\ln 2} \int_0^1 \frac{\ln x}{1 + x}\,dx &= -\frac{1}{\ln 2} \int_0^\infty \frac{u e^{-u}}{1 + e^{-u}}\,du \\
&= -\frac{1}{\ln 2} \sum_{k \ge 1} (-1)^{k+1} \int_0^\infty u e^{-ku}\,du \\
&= -\frac{1}{\ln 2}\left(1 - \frac{1}{4} + \frac{1}{9} - \frac{1}{16} + \frac{1}{25} - \cdots\right) \\
&= -\frac{1}{\ln 2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots - 2\left(\frac{1}{4} + \frac{1}{16} + \frac{1}{36} + \cdots\right)\right) \\
&= -\frac{1}{2\ln 2}\left(1 + \frac{1}{4} + \frac{1}{9} + \cdots\right) \\
&= -\pi^2 / (12\ln 2).
\end{aligned}$$
By (51) we therefore expect to have the approximate formula
$$-t\pi^2 / (12\ln 2) \approx -\ln N;$$
that is, $t$ should be approximately equal to $\bigl((12\ln 2)/\pi^2\bigr) \ln N$. This constant $(12\ln 2)/\pi^2 = 0.842765913\ldots$ agrees perfectly with the empirical formula (50) obtained earlier, so we have good reason to believe that the formula
$$\tau_n \approx \frac{12\ln 2}{\pi^2} \ln n + 1.47 \tag{54}$$
indicates the true asymptotic behavior of $\tau_n$ as $n \to \infty$.

If we assume that (54) is valid, we obtain the formula
$$T_n \approx \frac{12\ln 2}{\pi^2}\left(\ln n - \sum_{d \backslash n} \frac{\Lambda(d)}{d}\right) + 1.47, \tag{55}$$
where $\Lambda(d)$ is *von Mangoldt's function* defined by the rules
$$\Lambda(n) = \begin{cases} \ln p, & \text{if $n = p^r$ for $p$ prime and $r \ge 1$;} \\ 0, & \text{otherwise.} \end{cases} \tag{56}$$
(See exercise 27.) For example,
$$\begin{aligned}
T_{100} &\approx \frac{12\ln 2}{\pi^2}\left(\ln 100 - \frac{\ln 2}{2} - \frac{\ln 2}{4} - \frac{\ln 5}{5} - \frac{\ln 5}{25}\right) + 1.47 \\
&\approx (0.843)(4.605 - 0.347 - 0.173 - 0.322 - 0.064) + 1.47 \\
&\approx 4.59;
\end{aligned}$$
the exact value of $T_{100}$ is $4.56$.

<!-- [Vol. 2 | Book Page 372 | PDF Page 384] -->
We can also estimate the average number of division steps when $u$ and $v$ are both uniformly distributed between $1$ and $N$, by calculating
$$\frac{1}{N} \sum_{n=1}^N T_n. \tag{57}$$
Assuming formula (55), exercise 29 shows that this sum has the form
$$\frac{12\ln 2}{\pi^2} \ln N + O(1), \tag{58}$$
and empirical calculations with the same numbers used to derive Eq. 4.5.2–(65) show good agreement with the formula
$$\frac{12\ln 2}{\pi^2} \ln N + 0.06. \tag{59}$$
Of course we have not yet *proved* anything about $T_n$ and $\tau_n$ in general; so far we have only been considering plausible reasons why certain formulas ought to hold. Fortunately it is now possible to supply rigorous proofs, based on a careful analysis by several mathematicians.

The leading coefficient $(12\ln 2)/\pi^2$ in the formulas above was established first, in independent studies by John D. Dixon and Hans A. Heilbronn. Dixon [*J. Number Theory* **2** (1970), 414–422] developed the theory of the $F_n(x)$ distributions to show that individual partial quotients are essentially independent of each other in an appropriate sense, and proved that for all positive $\epsilon$ we have $\bigl|T(m, n) - \bigl((12\ln 2)/\pi^2\bigr)\ln n\bigr| < (\ln n)^{(1/2)+\epsilon}$ except for $\exp\bigl(-c(\epsilon)(\log N)^{\epsilon/2}\bigr) N^2$ values of $m$ and $n$ in the range $1 \le m < n \le N$, where $c(\epsilon) > 0$. Heilbronn's approach was completely different, working entirely with integers instead of continuous variables. His idea, which is presented in slightly modified form in exercises 33 and 34, is based on the fact that $\tau_n$ can be related to the number of ways to represent $n$ in a certain manner. Furthermore, his paper [*Number Theory and Analysis*, edited by Paul Turán (New York: Plenum, 1969), 87–96] shows that the distribution of individual partial quotients $1, 2, \ldots$ that we have discussed above actually applies to the entire collection of partial quotients belonging to the fractions having a given denominator; this is a sharper form of Theorem E. A still sharper result was obtained several years later by J. W. Porter [*Mathematika* **22** (1975), 20–28], who established that
$$\tau_n = \frac{12\ln 2}{\pi^2} \ln n + C + O(n^{-1/6+\epsilon}), \tag{60}$$
where $C \approx 1.46707\,80794$ is the constant
$$\frac{6\ln 2}{\pi^2}\bigl(3\ln 2 + 4\gamma - 24\pi^{-2}\zeta'(2) - 2\bigr) - \frac{1}{2}; \tag{61}$$
see D. E. Knuth, *Computers and Math. with Applic.* **2** (1976), 137–139. Thus the conjecture (50) is fully proved. Using (60), Graham H. Norton [*J. Symbolic*

<!-- [Vol. 2 | Book Page 373 | PDF Page 385] -->
*Computation* **10** (1990), 53–58] extended the calculations of exercise 29 to prove that the empirical constant $0.06$ in (59) is actually
$$\frac{6\ln 2}{\pi^2}\bigl(3\ln 2 + 4\gamma - 12\pi^{-2}\zeta'(2) - 3\bigr) - 1 \approx 0.06535\,14259\ldots\,. \tag{62}$$

The average running time for Euclid's algorithm on multiple-precision integers, using classical algorithms for arithmetic, was shown to be of order
$$\bigl(1 + \log\bigl(\max(u, v)/\gcd(u, v)\bigr)\bigr) \log\min(u, v) \tag{63}$$
by G. E. Collins, in *SICOMP* **3** (1974), 1–10.

**Summary.** We have found that the worst case of Euclid's algorithm occurs when its inputs $u$ and $v$ are consecutive Fibonacci numbers (Theorem F); the number of division steps when $0 \le v < N$ will never exceed $\lceil 4.8\log_{10} N - 0.32 \rceil$. We have determined the frequency of the values of various partial quotients, showing, for example, that the division step finds $\lfloor u/v \rfloor = 1$ about $41$ percent of the time (Theorem E). And, finally, the theorems of Heilbronn and Porter prove that the average number $T_n$ of division steps when $v = n$ is approximately
$$\bigl((12\ln 2)/\pi^2\bigr) \ln n \approx 1.9405\log_{10} n,$$
minus a correction term based on the divisors of $n$ as shown in Eq. (55).

## EXERCISES

**► 1.** $[20]$ Since the quotient $\lfloor u/v \rfloor$ is equal to unity more than $40$ percent of the time in Algorithm 4.5.2A, it may be advantageous on some computers to make a test for this case and to avoid the division when the quotient is unity. Is the following `MIX` program for Euclid's algorithm more efficient than Program 4.5.2A?
```mixal
    LDX  U    rX <- u.            SRAX 5    rAX <- rA.
    JMP  2F                       JL   2F   Is u - v < v?
1H  STX  V    v <- rX.            DIV  V    rX <- rAX mod v.
    SUB  V    rA <- u - v.    2H  LDA  V    rA <- v.
    CMPA V                        JXNZ 1B   Done if rX = 0.  ■
```

**2.** $[M21]$ Evaluate the matrix product
$$\begin{pmatrix} x_1 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} x_2 & 1 \\ 1 & 0 \end{pmatrix} \ldots \begin{pmatrix} x_n & 1 \\ 1 & 0 \end{pmatrix}.$$

**3.** $[M21]$ What is the value of
$$\det \begin{pmatrix}
x_1 & 1 & 0 & \dots & 0 \\
-1 & x_2 & 1 & & 0 \\
0 & -1 & x_3 & 1 & \vdots \\
\vdots & & -1 & \ddots & 1 \\
0 & 0 & \dots & -1 & x_n
\end{pmatrix}\text{ ?}$$

**4.** $[M20]$ Prove Eq. (8).

<!-- [Vol. 2 | Book Page 374 | PDF Page 386] -->
**5.** $[HM25]$ Let $x_1, x_2, \ldots$ be a sequence of real numbers that are each greater than some positive real number $\epsilon$. Prove that the infinite continued fraction $/\!/x_1, x_2, \ldots/\!/ = \lim_{n \to \infty} /\!/x_1, \ldots, x_n/\!/$ exists. Show also that $/\!/x_1, x_2, \ldots/\!/$ need not exist if we assume only that $x_j > 0$ for all $j$.

**6.** $[M23]$ Prove that the regular continued fraction expansion of a number is *unique* in the following sense: If $B_1, B_2, \ldots$ are positive integers, then the infinite continued fraction $/\!/B_1, B_2, \ldots/\!/$ is an irrational number $X$ between $0$ and $1$ whose regular continued fraction has $A_n = B_n$ for all $n \ge 1$; and if $B_1, \ldots, B_m$ are positive integers with $B_m > 1$, then the regular continued fraction for $X = /\!/B_1, \ldots, B_m/\!/$ has $A_n = B_n$ for $1 \le n \le m$.

**7.** $[M26]$ Find all permutations $p(1)p(2)\ldots p(n)$ of the integers $\{1, 2, \ldots, n\}$ such that $K_n(x_1, x_2, \ldots, x_n) = K_n(x_{p(1)}, x_{p(2)}, \ldots, x_{p(n)})$ is an identity for all $x_1, x_2, \ldots, x_n$.

**8.** $[M20]$ Show that $-1/X_n = /\!/A_n, \ldots, A_1, -X/\!/$, whenever $X_n$ is defined, in the regular continued fraction process.

**9.** $[M21]$ Show that continued fractions satisfy the following identities:
- a) $/\!/x_1, \ldots, x_n/\!/ = /\!/x_1, \ldots, x_k + /\!/x_{k+1}, \ldots, x_n/\!/\,/\!/, \qquad 1 \le k \le n$;
- b) $/\!/0, x_1, x_2, \ldots, x_n/\!/ = x_1 + /\!/x_2, \ldots, x_n/\!/, \qquad n \ge 1$;
- c) $/\!/x_1, \ldots, x_{k-1}, x_k, 0, x_{k+1}, x_{k+2}, \ldots, x_n/\!/ = /\!/x_1, \ldots, x_{k-1}, x_k + x_{k+1}, x_{k+2}, \ldots, x_n/\!/, \quad 1 \le k < n$;
- d) $1 - /\!/x_1, x_2, \ldots, x_n/\!/ = /\!/1, x_1 - 1, x_2, \ldots, x_n/\!/, \qquad n \ge 1$.

**10.** $[M28]$ By the result of exercise 6, every irrational real number $X$ has a unique regular continued fraction representation of the form
$$X = A_0 + /\!/A_1, A_2, A_3, \ldots/\!/,$$
where $A_0$ is an integer and $A_1, A_2, A_3, \ldots$ are positive integers. Show that if $X$ has this representation then the regular continued fraction for $1/X$ is
$$1/X = B_0 + /\!/B_1, \ldots, B_m, A_5, A_6, \ldots/\!/$$
for suitable integers $B_0, B_1, \ldots, B_m$. (The case $A_0 < 0$ is, of course, the most interesting.) Explain how to determine the $B$'s in terms of $A_0, A_1, A_2, A_3$, and $A_4$.

**11.** $[M30]$ (J.-A. Serret, 1850.) Let $X = A_0 + /\!/A_1, A_2, A_3, A_4, \ldots/\!/$ and $Y = B_0 + /\!/B_1, B_2, B_3, B_4, \ldots/\!/$ be the regular continued fraction representations of two real numbers $X$ and $Y$, in the sense of exercise 10. Show that these representations "eventually agree," in the sense that $A_{m+k} = B_{n+k}$ for some $m$ and $n$ and for all $k \ge 0$, if and only if we have $X = (qY + r)/(sY + t)$ for some integers $q, r, s, t$ with $|qt - rs| = 1$. (This theorem is the analog, for continued fraction representations, of the simple result that the representations of $X$ and $Y$ in the decimal system eventually agree if and only if $X = (10^q Y + r)/10^s$ for some integers $q, r$, and $s$.)

**► 12.** $[M30]$ A *quadratic irrationality* is a number of the form $(\sqrt{D} - U)/V$, where $D$, $U$, and $V$ are integers, $D > 0$, $V \ne 0$, and $D$ is not a perfect square. We may assume without loss of generality that $V$ is a divisor of $D - U^2$, for otherwise the number may be rewritten as $(\sqrt{DV^2} - U|V|)/(V|V|)$.
- a) Prove that the regular continued fraction expansion (in the sense of exercise 10) of a quadratic irrationality $X = (\sqrt{D} - U)/V$ is obtained by the following formulas:
$$\begin{aligned}
V_0 &= V, & A_0 &= \lfloor X \rfloor, & U_0 &= U + A_0 V; \\
V_{n+1} &= (D - U_n^2)/V_n, & A_{n+1} &= \bigl\lfloor(\sqrt{D} + U_n)/V_{n+1}\bigr\rfloor, & U_{n+1} &= A_{n+1} V_{n+1} - U_n.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 375 | PDF Page 387] -->
- b) Prove that $0 < U_n < \sqrt{D}$, $0 < V_n < 2\sqrt{D}$, for all $n > N$, where $N$ is some integer depending on $X$; hence the regular continued fraction representation of every quadratic irrationality is eventually periodic. [*Hint:* Show that
$$(-\sqrt{D} - U)/V = A_0 + /\!/A_1, \ldots, A_n, -V_n/(\sqrt{D} + U_n)/\!/,$$
and use Eq. (5) to prove that $(\sqrt{D} + U_n)/V_n$ is positive when $n$ is large.]
- c) Letting $p_n = K_{n+1}(A_0, A_1, \ldots, A_n)$ and $q_n = K_n(A_1, \ldots, A_n)$, prove the identity $V p_n^2 + 2U p_n q_n + \bigl((U^2 - D)/V\bigr) q_n^2 = (-1)^{n+1} V_{n+1}$.
- d) Prove that the regular continued fraction representation of an irrational number $X$ is eventually periodic if and only if $X$ is a quadratic irrationality. (This is the continued fraction analog of the fact that the decimal expansion of a real number $X$ is eventually periodic if and only if $X$ is rational.)

**13.** $[M40]$ (J. Lagrange, 1767.) Let $f(x) = a_n x^n + \cdots + a_0$, $a_n > 0$, be a polynomial with integer coefficients, having no rational roots, and having exactly one real root $\xi > 1$. Experiment with a computer program to find the first thousand or so partial quotients of $\xi$, using the following algorithm (which essentially involves only addition):
- **L1.** Set $A \leftarrow 1$.
- **L2.** For $k = 0, 1, \ldots, n - 1$ (in this order) and for $j = n - 1, \ldots, k$ (in this order), set $a_j \leftarrow a_{j+1} + a_j$. (This step replaces $f(x)$ by $g(x) = f(x + 1)$, a polynomial whose roots are one less than those of $f$.)
- **L3.** If $a_n + a_{n-1} + \cdots + a_0 < 0$, set $A \leftarrow A + 1$ and return to L2.
- **L4.** Output $A$ (which is the value of the next partial quotient). Replace the coefficients $(a_n, a_{n-1}, \ldots, a_0)$ by $(-a_0, -a_1, \ldots, -a_n)$ and return to L1. (This step replaces $f(x)$ by a polynomial whose roots are reciprocals of those of $f$.)

For example, starting with $f(x) = x^3 - 2$, the algorithm will output "$1$" (changing $f(x)$ to $x^3 - 3x^2 - 3x - 1$); then "$3$" (changing $f(x)$ to $10x^3 - 6x^2 - 6x - 1$); etc.

**14.** $[M22]$ (A. Hurwitz, 1891.) Show that the following rules make it possible to find the regular continued fraction expansion of $2X$, given the partial quotients of $X$:
$$\begin{aligned}
2/\!/2a, b, c, \ldots/\!/ &= /\!/a, 2b + 2/\!/c, \ldots/\!/\,/\!/; \\
2/\!/2a + 1, b, c, \ldots/\!/ &= /\!/a, 1, 1 + 2/\!/b - 1, c, \ldots/\!/\,/\!/.
\end{aligned}$$
Use this idea to find the regular continued fraction expansion of $\frac{1}{2}e$, given the expansion of $e$ in (13).

**► 15.** $[M31]$ (R. W. Gosper.) Generalizing exercise 14, design an algorithm that computes the continued fraction $X_0 + /\!/X_1, X_2, \ldots/\!/$ for $(ax + b)/(cx + d)$, given the continued fraction $x_0 + /\!/x_1, x_2, \ldots/\!/$ for $x$, and given integers $a, b, c, d$ with $ad \ne bc$. Make your algorithm an "online coroutine" that outputs as many $X_k$ as possible before inputting each $x_j$. Demonstrate how your algorithm computes $(97x + 39)/(-62x - 25)$ when $x = -1 + /\!/5, 1, 1, 1, 2, 1, 2/\!/$.

**16.** $[HM30]$ (L. Euler, 1731.) Let $f_0(z) = (e^z - e^{-z})/(e^z + e^{-z}) = \tanh z$, and let $f_{n+1}(z) = 1/f_n(z) - (2n + 1)/z$. Prove that, for all $n$, $f_n(z)$ is an analytic function of the complex variable $z$ in a neighborhood of the origin, and it satisfies the differential equation $f_n'(z) = 1 - f_n(z)^2 - 2n f_n(z)/z$. Use this fact to prove that
$$\tanh z = /\!/z^{-1}, 3z^{-1}, 5z^{-1}, 7z^{-1}, \ldots/\!/;$$

<!-- [Vol. 2 | Book Page 376 | PDF Page 388] -->
then apply Hurwitz's rule (exercise 14) to prove that
$$e^{-1/n} = /\!/\overline{1, (2m + 1)n - 1, 1}/\!/, \qquad m \ge 0.$$
(This notation denotes the infinite continued fraction $/\!/1, n - 1, 1, 1, 3n - 1, 1, 1, 5n - 1, 1, \ldots/\!/$.) Also find the regular continued fraction expansion of $e^{-2/n}$ when $n > 0$ is odd.

**► 17.** $[M23]$ (a) Prove that $/\!/x_1, -x_2/\!/ = /\!/x_1 - 1, 1, x_2 - 1/\!/$. (b) Generalize this identity, obtaining a formula for $/\!/x_1, -x_2, x_3, -x_4, x_5, -x_6, \ldots, x_{2n-1}, -x_{2n}/\!/$ in which all partial quotients are positive integers when the $x$'s are large positive integers. (c) The result of exercise 16 implies that $\tan 1 = /\!/1, -3, 5, -7, \ldots/\!/$. Find the regular continued fraction expansion of $\tan 1$.

**18.** $[M25]$ Show that $/\!/a_1, a_2, \ldots, a_m, x_1, a_1, a_2, \ldots, a_m, x_2, a_1, a_2, \ldots, a_m, x_3, \ldots/\!/ - /\!/a_m, \ldots, a_2, a_1, x_1, a_m, \ldots, a_2, a_1, x_2, a_m, \ldots, a_2, a_1, x_3, \ldots/\!/$ does not depend on $x_1, x_2, x_3, \ldots$. *Hint:* Multiply both continued fractions by $K_m(a_1, a_2, \ldots, a_m)$.

**19.** $[M20]$ Prove that $F(x) = \log_b(1 + x)$ satisfies Eq. (24).

**20.** $[HM20]$ Derive (38) from (37).

**21.** $[HM29]$ (E. Wirsing.) The bounds (39) were obtained for a function $\varphi$ corresponding to $g$ with $Tg(x) = 1/(x + 1)$. Show that the function corresponding to $Tg(x) = 1/(x + c)$ yields better bounds, when $c > 0$ is an appropriate constant.

**22.** $[HM46]$ (K. I. Babenko.) Develop efficient means to calculate accurate approximations to the quantities $\lambda_j$ and $\Psi_j(x)$ in (44), for small $j \ge 3$ and for $0 \le x \le 1$.

**23.** $[HM23]$ Prove (53), using results from the proof of Theorem W.

**24.** $[M22]$ What is the average value of a partial quotient $A_n$ in the regular continued fraction expansion of a random real number?

**25.** $[HM25]$ Find an example of a set $\mathcal{I} = I_1 \cup I_2 \cup I_3 \cup \cdots \subseteq [0 \mathinner{.\,.} 1]$, where the $I$'s are disjoint intervals, for which (45) does not hold.

**26.** $[M23]$ Show that if the numbers $\{1/n, 2/n, \ldots, \lfloor n/2 \rfloor/n\}$ are expressed as regular continued fractions, the result is symmetric between left and right, in the sense that $/\!/A_t, \ldots, A_2, A_1/\!/$ appears whenever $/\!/A_1, A_2, \ldots, A_t/\!/$ does.

**27.** $[M21]$ Derive (55) from (49) and (54).

**28.** $[M23]$ Prove the following identities involving the three number-theoretic functions $\varphi(n)$, $\mu(n)$, $\Lambda(n)$:
- a) $\displaystyle \sum_{d \backslash n} \mu(d) = \delta_{n1}$.
- b) $\displaystyle \ln n = \sum_{d \backslash n} \Lambda(d), \qquad n = \sum_{d \backslash n} \varphi(d)$.
- c) $\displaystyle \Lambda(n) = \sum_{d \backslash n} \mu\left(\frac{n}{d}\right) \ln d, \qquad \varphi(n) = \sum_{d \backslash n} \mu\left(\frac{n}{d}\right) d$.

**29.** $[M23]$ Assuming that $T_n$ is given by (55), show that (57) equals (58).

**► 30.** $[HM32]$ The following "greedy" variant of Euclid's algorithm is often suggested: Instead of replacing $v$ by $u \bmod v$ during the division step, replace it by $|(u \bmod v) - v|$ if $u \bmod v > \frac{1}{2}v$. Thus, for example, if $u = 26$ and $v = 7$, we have $\gcd(26, 7) = \gcd(-2, 7) = \gcd(7, 2)$; $-2$ is the *remainder of smallest magnitude* when multiples of $7$ are subtracted from $26$. Compare this procedure with Euclid's algorithm; estimate the number of division steps this method saves, on the average.

<!-- [Vol. 2 | Book Page 377 | PDF Page 389] -->
**► 31.** $[M35]$ Find the worst case of the modification of Euclid's algorithm suggested in exercise 30: What are the smallest inputs $u > v > 0$ that require $n$ division steps?

**32.** $[20]$ (a) A Morse code sequence of length $n$ is a string of $r$ dots and $s$ dashes, where $r + 2s = n$. For example, the Morse code sequences of length $4$ are
$$\cdot\cdot\cdot\cdot\,, \quad \cdot\cdot-\,, \quad \cdot-\cdot\,, \quad -\cdot\cdot\,, \quad --\,.$$
Noting that the continuant $K_4(x_1, x_2, x_3, x_4)$ is $x_1 x_2 x_3 x_4 + x_1 x_2 + x_1 x_4 + x_3 x_4 + 1$, find and prove a simple relation between $K_n(x_1, \ldots, x_n)$ and Morse code sequences of length $n$. (b) (L. Euler, *Novi Comm. Acad. Sci. Pet.* **9** (1762), 53–69.) Prove that
$$\begin{aligned}
K_{m+n}(x_1, \ldots, x_{m+n}) &= K_m(x_1, \ldots, x_m) K_n(x_{m+1}, \ldots, x_{m+n}) \\
&\qquad + K_{m-1}(x_1, \ldots, x_{m-1}) K_{n-1}(x_{m+2}, \ldots, x_{m+n}).
\end{aligned}$$

**33.** $[M32]$ Let $h(n)$ be the number of representations of $n$ in the form
$$n = xx' + yy', \qquad x > y > 0, \qquad x' > y' > 0, \qquad x \perp y, \qquad \text{integer } x, x', y, y'.$$
- a) Show that if the conditions are relaxed to allow $x' = y'$, the number of representations is $h(n) + \lfloor(n - 1)/2\rfloor$.
- b) Show that for fixed $y > 0$ and $0 < t \le y$, where $t \perp y$, and for each fixed $x'$ in the range $0 < x' < n/(y + t)$ such that $x't \equiv n$ (modulo $y$), there is *exactly* one representation of $n$ satisfying the restrictions of (a) and the condition $x \equiv t$ (modulo $y$).
- c) Consequently, $h(n) = \sum \bigl\lceil (n/(y + t) - t') / y \bigr\rceil - \lfloor(n - 1)/2\rfloor$, where the sum is over all positive integers $y, t, t'$ such that $t \perp y$, $t \le y$, $t' \le y$, $tt' \equiv n$ (modulo $y$).
- d) Show that each of the $h(n)$ representations can be expressed uniquely in the form
$$\begin{aligned}
x &= K_m(x_1, \ldots, x_m), & y &= K_{m-1}(x_1, \ldots, x_{m-1}), \\
x' &= K_k(x_{m+1}, \ldots, x_{m+k}) d, & y' &= K_{k-1}(x_{m+2}, \ldots, x_{m+k}) d,
\end{aligned}$$
where $m, k, d$, and the $x_j$ are positive integers with $x_1 \ge 2$, $x_{m+k} \ge 2$, and $d$ is a divisor of $n$. The identity of exercise 32 now implies that $n/d = K_{m+k}(x_1, \ldots, x_{m+k})$. Conversely, any given sequence of positive integers $x_1, \ldots, x_{m+k}$ such that $x_1 \ge 2$, $x_{m+k} \ge 2$, and $K_{m+k}(x_1, \ldots, x_{m+k})$ divides $n$, corresponds in this way to $m + k - 1$ representations of $n$.
- e) Therefore $n T_n = \lfloor(5n - 3)/2\rfloor + 2h(n)$.

**34.** $[HM40]$ (H. Heilbronn.) Let $h_d(n)$ be the number of representations of $n$ as in exercise 33 such that $xd < x'$, plus half the number of representations with $xd = x'$.
- a) Let $g(n)$ be the number of representations without the requirement that $x \perp y$. Prove that
$$h(n) = \sum_{d \backslash n} \mu(d) g\left(\frac{n}{d}\right), \qquad g(n) = 2 \sum_{d \backslash n} h_d\left(\frac{n}{d}\right).$$
- b) Generalizing exercise 33(b), show that for $d \ge 1$, $h_d(n) = \sum \bigl(n/(y(y + t))\bigr) + O(n)$, where the sum is over all integers $y$ and $t$ such that $t \perp y$ and $0 < t \le y < \sqrt{n/d}$.
- c) Show that $\sum_{y=1}^n \bigl(y/(y + t)\bigr) = \varphi(y) \ln 2 + O\bigl(\sigma_{-1}(y)\bigr)$, where the sum is over the range $0 < t \le y$, $t \perp y$; and where $\sigma_{-1}(y) = \sum_{d \backslash y} (1/d)$.
- d) Show that $\sum_{y=1}^n \varphi(y)/y^2 = \sum_{d=1}^n \mu(d) H_{\lfloor n/d \rfloor} / d^2$.
- e) Hence we have the asymptotic formula
$$T_n = \bigl((12\ln 2)/\pi^2\bigr)\biggl(\ln n - \sum_{d \backslash n} \Lambda(d)/d\biggr) + O\bigl(\sigma_{-1}(n)^2\bigr).$$

<!-- [Vol. 2 | Book Page 378 | PDF Page 390] -->
**35.** $[HM41]$ (A. C. Yao and D. E. Knuth.) Prove that the sum of all partial quotients for the fractions $m/n$, for $1 \le m < n$, is equal to $2\bigl(\sum \lfloor x/y \rfloor + \lfloor n/2 \rfloor\bigr)$, where the sum is over all representations $n = xx' + yy'$ satisfying the conditions of exercise 33(a). Show that $\sum \lfloor x/y \rfloor = 3\pi^{-2} n(\ln n)^2 + O\bigl(n \log n (\log\log n)^2\bigr)$, and apply this to the "ancient" form of Euclid's algorithm that uses only subtraction instead of division.

**36.** $[M25]$ (G. H. Bradley.) What is the smallest value of $u_n$ such that the calculation of $\gcd(u_1, \ldots, u_n)$ by Algorithm 4.5.2C requires $N$ divisions, if Euclid's algorithm is used throughout? Assume that $N \ge n \ge 3$.

**37.** $[M38]$ (T. S. Motzkin and E. G. Straus.) Let $a_1, \ldots, a_n$ be positive integers. Show that $\max K_n(a_{p(1)}, \ldots, a_{p(n)})$, over all permutations $p(1)\ldots p(n)$ of $\{1, 2, \ldots, n\}$, occurs when $a_{p(1)} \ge a_{p(n)} \ge a_{p(2)} \ge a_{p(n-1)} \ge \cdots$; and the minimum occurs when $a_{p(1)} \le a_{p(n)} \le a_{p(3)} \le a_{p(n-2)} \le a_{p(5)} \le \cdots \le a_{p(6)} \le a_{p(n-3)} \le a_{p(4)} \le a_{p(n-1)} \le a_{p(2)}$.

**38.** $[M25]$ (J. Mikusiński.) Let $L(n) = \max_{m \ge 0} T(m, n)$. Theorem F shows that $L(n) \le \log_\phi(\sqrt{5}\,n + 1) - 2$; prove that $2L(n) \ge \log_\phi(\sqrt{5}\,n + 1) - 2$.

**► 39.** $[M25]$ (R. W. Gosper.) If a baseball player's batting average is $.334$, what is the smallest possible number of times he has been at bat? [Note for non-baseball-fans: $\text{Batting average} = (\text{number of hits})/(\text{times at bat})$, rounded to three decimal places.]

**► 40.** $[M28]$ (*The Stern–Brocot tree.*) Consider an infinite binary tree in which each node is labeled with the fraction $(p_l + p_r)/(q_l + q_r)$, where $p_l/q_l$ is the label of the node's nearest left ancestor and $p_r/q_r$ is the label of the node's nearest right ancestor. (A left ancestor is one that precedes a node in symmetric order, while a right ancestor follows the node. See Section 2.3.1 for the definition of symmetric order.) If the node has no left ancestors, $p_l/q_l = 0/1$; if it has no right ancestors, $p_r/q_r = 1/0$. Thus the label of the root is $1/1$; the labels of its two children are $1/2$ and $2/1$; the labels of the four nodes on level $2$ are $1/3, 2/3, 3/2$, and $3/1$, from left to right; the labels of the eight nodes on level $3$ are $1/4, 2/5, 3/5, 3/4, 4/3, 5/3, 5/2, 4/1$; and so on.

Prove that $p$ is relatively prime to $q$ in each label $p/q$; furthermore, the node labeled $p/q$ precedes the node labeled $p'/q'$ in symmetric order if and only if the labels satisfy $p/q < p'/q'$. Find a connection between the continued fraction for the label of a node and the path to that node, thereby showing that each positive rational number appears as the label of *exactly* one node in the tree.

**41.** $[M40]$ (J. Shallit, 1979.) Show that the regular continued fraction expansion of
$$\frac{1}{2^1} + \frac{1}{2^3} + \frac{1}{2^7} + \cdots = \sum_{n \ge 1} \frac{1}{2^{2^n - 1}}$$
contains only $1$s and $2$s and has a fairly simple pattern. Prove that the partial quotients of Liouville's numbers $\sum_{n \ge 1} l^{-n!}$ also have a regular pattern, when $l$ is any integer $\ge 2$. [The latter numbers, introduced by J. Liouville in *J. de Math. Pures et Appl.* **16** (1851), 133–142, were the first explicitly defined numbers to be proved *transcendental*. The former number and similar constants were first proved transcendental by A. J. Kempner, *Trans. Amer. Math. Soc.* **17** (1916), 476–482.]

**42.** $[M30]$ (J. Lagrange, 1798.) Let $X$ have the regular continued fraction expansion $/\!/A_1, A_2, \ldots/\!/$, and let $q_n = K_n(A_1, \ldots, A_n)$. Let $\|x\|$ denote the distance from $x$ to the nearest integer, namely $\min_p |x - p|$. Show that $\|qX\| \ge \|q_{n-1} X\|$ for $1 \le q < q_n$. (Thus the denominators $q_n$ of the so-called convergents $p_n/q_n = /\!/A_1, \ldots, A_n/\!/$ are the "record-breaking" integers that make $\|qX\|$ achieve new lows.)

<!-- [Vol. 2 | Book Page 379 | PDF Page 391] -->
**43.** $[M30]$ (D. W. Matula.) Show that the "mediant rounding" rule for fixed slash or floating slash numbers, Eq. 4.5.1–(1), can be implemented simply as follows, when the number $x > 0$ is not representable: Let the regular continued fraction expansion of $x$ be $a_0 + /\!/a_1, a_2, \ldots/\!/$, and let $p_n = K_{n+1}(a_0, \ldots, a_n)$, $q_n = K_n(a_1, \ldots, a_n)$. Then $\text{round}(x) = (p_i/q_i)$, where $(p_i/q_i)$ is representable but $(p_{i+1}/q_{i+1})$ is not. [*Hint:* See exercise 40.]

**44.** $[M25]$ Suppose we are doing fixed slash arithmetic with mediant rounding, where the fraction $(u/u')$ is representable if and only if $|u| < M$ and $0 \le u' < N$ and $u \perp u'$. Prove or disprove the identity $\bigl((u/u') \oplus (v/v')\bigr) \ominus (v/v') = (u/u')$ for all representable $(u/u')$ and $(v/v')$, provided that $u' < \sqrt{N}$ and no overflow occurs.

**45.** $[M25]$ Show that Euclid's algorithm (Algorithm 4.5.2A) applied to two $n$-bit binary numbers requires $O(n^2)$ units of time, as $n \to \infty$. (The same upper bound obviously holds for Algorithm 4.5.2B.)

**46.** $[M43]$ Can the upper bound $O(n^2)$ in exercise 45 be decreased, if another algorithm for calculating the greatest common divisor is used?

**47.** $[M40]$ Develop a computer program to find as many partial quotients of $x$ as possible, when $x$ is a real number given with high precision. Use your program to calculate the first several thousand partial quotients of Euler's constant $\gamma$, which can be calculated as explained by D. W. Sweeney in *Math. Comp.* **17** (1963), 170–178. (If $\gamma$ is a rational number, you might discover its numerator and denominator, thereby resolving a famous problem in mathematics. According to the theory in the text, we expect to get about $0.97$ partial quotients per decimal digit, when the given number is random. Multiprecision division is not necessary; see Algorithm 4.5.2L and the article by J. W. Wrench, Jr. and D. Shanks, *Math. Comp.* **20** (1966), 444–447.)

**48.** $[M21]$ Let $T_0 = (1, 0, u)$, $T_1 = (0, 1, v)$, $\ldots$, $T_{n+1} = \bigl((-1)^{n+1} v/d, (-1)^n u/d, 0\bigr)$ be the sequence of vectors computed by Algorithm 4.5.2X (the extended Euclidean algorithm), and let $/\!/a_1, \ldots, a_n/\!/$ be the regular continued fraction for $v/u$. Express $T_j$ in terms of continuants involving $a_1, \ldots, a_n$, for $1 < j \le n$.

**49.** $[M33]$ By adjusting the final iteration of Algorithm 4.5.2X so that $a_n$ is optionally replaced by two partial quotients $(a_n - 1, 1)$, we can assume that the number of iterations, $n$, has a given parity. Continuing the previous exercise, let $\lambda$ and $\mu$ be arbitrary positive real numbers and let $\theta = \sqrt{\lambda\mu v/d}$, where $d = \gcd(u, v)$. Prove that if $n$ is even, and if $T_j = (x_j, y_j, z_j)$, we have $\min_{j=1}^{n+1} \bigl|\lambda x_j + \mu z_j - [j\text{ even}]\,\theta\bigr| \le \theta$.

**► 50.** $[M25]$ Given an irrational number $\alpha \in (0 \mathinner{.\,.} 1)$ and real numbers $\beta$ and $\gamma$ with $0 \le \beta < \gamma < 1$, let $f(\alpha, \beta, \gamma)$ be the smallest nonnegative integer $n$ such that $\beta \le \alpha n \bmod 1 < \gamma$. (Such an integer exists because of Weyl's theorem, exercise 3.5–22.) Design an algorithm to compute $f(\alpha, \beta, \gamma)$.

**► 51.** $[M30]$ (*Rational reconstruction.*) The number $28481$ turns out to be equal to $41/316$ (modulo $199999$), in the sense that $316 \cdot 28481 \equiv 41$. How could a person discover this? Given integers $a$ and $m$ with $m > a > 1$, explain how to find integers $x$ and $y$ such that $ax \equiv y$ (modulo $m$), $x \perp y$, $0 < x \le \sqrt{m/2}$, and $|y| \le \sqrt{m/2}$, or to determine that no such $x$ and $y$ exist. Can there be more than one solution?
