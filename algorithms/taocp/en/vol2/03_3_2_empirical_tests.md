<!-- [Vol. 2 | Book Page 61 | PDF Page 73] -->

> *The equanimity of your average tosser of coins*
> *depends upon a law ... which ensures that*
> *he will not upset himself by losing too much*
> *nor upset his opponent by winning too often.*
> — TOM STOPPARD, *Rosencrantz & Guildenstern are Dead* (1966)

### 3.3.2. Empirical Tests

In this section we shall discuss eleven kinds of specific tests that have traditionally been applied to sequences in order to investigate their randomness. The discussion of each test has two parts: (a) a “plug-in” description of how to perform the test; and (b) a study of the theoretical basis for the test. (Readers who lack mathematical training may wish to skip over the theoretical discussions. Conversely, mathematically inclined readers may find the associated theory quite interesting, even if they never intend to test random number generators, since some instructive combinatorial questions are involved here. Indeed, this section introduces several topics that will be important to us later in quite different contexts.)

Each test is applied to a sequence
$$\langle U_n \rangle = U_0, U_1, U_2, \dots \tag{1}$$
of real numbers, which purports to be independently and uniformly distributed between zero and one. Some of the tests are designed primarily for integer-valued sequences, instead of the real-valued sequence (1). In this case, the auxiliary sequence
$$\langle Y_n \rangle = Y_0, Y_1, Y_2, \dots \tag{2}$$
defined by the rule
$$Y_n = \lfloor dU_n \rfloor \tag{3}$$
is used instead. This is a sequence of integers that purports to be independently and uniformly distributed between $0$ and $d - 1$. The number $d$ is chosen for convenience; for example, we might have $d = 64 = 2^6$ on a binary computer, so that $Y_n$ represents the six most significant bits of the binary representation of $U_n$. The value of $d$ should be large enough so that the test is meaningful, but not so large that the test becomes impracticably difficult to carry out.

The quantities $U_n$, $Y_n$, and $d$ will have the significance stated above throughout this section, although the value of $d$ will probably be different in different tests.

**A. Equidistribution test (Frequency test).** The first requirement that sequence (1) must meet is that its numbers are, in fact, uniformly distributed between zero and one. There are two ways to make this test: (a) Use the Kolmogorov–Smirnov test, with $F(x) = x$ for $0 \le x \le 1$. (b) Let $d$ be a convenient number, such as $100$ on a decimal computer, $64$ or $128$ on a binary computer, and use the sequence (2) instead of (1). For each integer $r$, $0 \le r < d$, count the number of times that $Y_j = r$ for $0 \le j < n$, and then apply the chi-square test using $k = d$ and probability $p_s = 1/d$ for each category.

The theory behind this test has been covered in Section 3.3.1.

<!-- [Vol. 2 | Book Page 62 | PDF Page 74] -->

**B. Serial test.** More generally, we want pairs of successive numbers to be uniformly distributed in an independent manner. The sun comes up just about as often as it goes down, in the long run, but that doesn’t make its motion random.

To carry out the serial test, we simply count the number of times that the pair $(Y_{2j}, Y_{2j+1}) = (q, r)$ occurs, for $0 \le j < n$; these counts are to be made for each pair of integers $(q, r)$ with $0 \le q, r < d$, and the chi-square test is applied to these $k = d^2$ categories with probability $1/d^2$ in each category. As with the equidistribution test, $d$ may be any convenient number, but it will be somewhat smaller than the values suggested above since a valid chi-square test should have $n$ large compared to $k$ (say $n \ge 5d^2$ at least).

Clearly we can generalize this test to triples, quadruples, etc., instead of pairs (see exercise 2); however, the value of $d$ must then be severely reduced in order to avoid having too many categories. When quadruples and larger numbers of adjacent elements are considered, we therefore make use of less exact tests such as the poker test or the maximum test described below.

Notice that $2n$ numbers of the sequence (2) are used in this test in order to make $n$ observations. It would be a mistake to perform the serial test on the pairs $(Y_0, Y_1), (Y_1, Y_2), \dots, (Y_{n-1}, Y_n)$; can the reader see why? We might perform another serial test on the pairs $(Y_{2j+1}, Y_{2j+2})$, and expect the sequence to pass both tests, remembering that the tests aren’t independent of each other. Alternatively, George Marsaglia has proved that, if the pairs $(Y_0, Y_1)$, $(Y_1, Y_2), \dots, (Y_{n-1}, Y_n)$ are used, and if we use the usual chi-square method to compute both the statistics $V_2$ for the serial test and $V_1$ for the frequency test on $Y_0, \dots, Y_{n-1}$ with the same value of $d$, then $V_2 - V_1$ should have the chi-square distribution with $d(d - 1)$ degrees of freedom when $n$ is large. (See exercise 24.)

**C. Gap test.** Another test is used to examine the length of “gaps” between occurrences of $U_j$ in a certain range. If $\alpha$ and $\beta$ are two real numbers with $0 \le \alpha < \beta \le 1$, we want to consider the lengths of consecutive subsequences $U_j$, $U_{j+1}, \dots, U_{j+r}$ in which $U_{j+r}$ lies between $\alpha$ and $\beta$ but the other $U$’s do not. (This subsequence of $r + 1$ numbers represents a gap of length $r$.)

**Algorithm G** (*Data for gap test*). The following algorithm, applied to the sequence (1) for any given values of $\alpha$ and $\beta$, counts the number of gaps of lengths $0, 1, \dots, t - 1$ and the number of gaps of length $\ge t$, until $n$ gaps have been tabulated.
- **G1.** [Initialize.] Set $j \leftarrow -1$, $s \leftarrow 0$, and set $\texttt{COUNT}[r] \leftarrow 0$ for $0 \le r \le t$.
- **G2.** [Set $r$ zero.] Set $r \leftarrow 0$.
- **G3.** [$\alpha \le U_j < \beta$?] Increase $j$ by $1$. If $U_j \ge \alpha$ and $U_j < \beta$, go to step G5.
- **G4.** [Increase $r$.] Increase $r$ by one, and return to step G3.
- **G5.** [Record the gap length.] (A gap of length $r$ has now been found.) If $r \ge t$, increase $\texttt{COUNT}[t]$ by one, otherwise increase $\texttt{COUNT}[r]$ by one.
- **G6.** [$n$ gaps found?] Increase $s$ by one. If $s < n$, return to step G2. $\blacksquare$

<!-- [Vol. 2 | Book Page 63 | PDF Page 75] -->

![Fig. 6. Gathering data for the gap test. (Algorithms for the “coupon-collector’s test” and the “run test” are similar.)](../../assets/vol2/fig_3_3_2_fig6.png)

After Algorithm G has been performed, the chi-square test is applied to the $k = t + 1$ values of $\texttt{COUNT}[0], \texttt{COUNT}[1], \dots, \texttt{COUNT}[t]$, using the following probabilities:
$$p_r = p(1 - p)^r, \quad \text{for } 0 \le r \le t - 1; \qquad p_t = (1 - p)^t. \tag{4}$$
Here $p = \beta - \alpha$ is the probability that $\alpha \le U_j < \beta$. The values of $n$ and $t$ are to be chosen, as usual, so that each of the values of $\texttt{COUNT}[r]$ is expected to be $5$ or more, preferably more.

The gap test is often applied with $\alpha = 0$ or $\beta = 1$ in order to omit one of the comparisons in step G3. The special cases $(\alpha, \beta) = (0, \frac{1}{2})$ or $(\frac{1}{2}, 1)$ give rise to tests that are sometimes called “runs above the mean” and “runs below the mean,” respectively.

The probabilities in Eq. (4) are easily deduced, so this derivation is left to the reader. Notice that the gap test as described above observes the lengths of $n$ *gaps*; it does not observe the gap lengths among $n$ *numbers*. If the sequence $\langle U_n \rangle$ is sufficiently nonrandom, Algorithm G might not terminate. Other gap tests that examine a fixed number of $U$’s have also been proposed (see exercise 5).

**D. Poker test (Partition test).** The “classical” poker test considers $n$ groups of five successive integers, $\{Y_{5j}, Y_{5j+1}, \dots, Y_{5j+4}\}$ for $0 \le j < n$, and observes which of the following seven patterns is matched by each (orderless) quintuple:
$$\begin{aligned}
\text{All different:} &\quad abcde \\
\text{One pair:} &\quad aabcd \\
\text{Two pairs:} &\quad aabbc \\
\text{Three of a kind:} &\quad aaabc \\
\text{Full house:} &\quad aaabb \\
\text{Four of a kind:} &\quad aaaab \\
\text{Five of a kind:} &\quad aaaaa
\end{aligned}$$
A chi-square test is based on the number of quintuples in each category.

It is reasonable to ask for a somewhat simpler version of this test, to facilitate the programming involved. A good compromise would simply be to count the

<!-- [Vol. 2 | Book Page 64 | PDF Page 76] -->

number of *distinct* values in the set of five. We would then have five categories:
$$\begin{aligned}
\text{5 values} &= \text{all different}; \\
\text{4 values} &= \text{one pair}; \\
\text{3 values} &= \text{two pairs, or three of a kind}; \\
\text{2 values} &= \text{full house, or four of a kind}; \\
\text{1 value} &= \text{five of a kind}.
\end{aligned}$$
This breakdown is easier to determine systematically, and the test is nearly as good.

In general we can consider $n$ groups of $k$ successive numbers, and we can count the number of $k$-tuples with $r$ different values. A chi-square test is then made, using the probability
$$p_r = \frac{d(d - 1)\dots(d - r + 1)}{d^k} \left\{\begin{matrix} k \\ r \end{matrix}\right\} \tag{5}$$
that there are $r$ different. (The Stirling numbers $\left\{\begin{matrix} k \\ r \end{matrix}\right\}$ are defined in Section 1.2.6, and they can readily be computed using the formulas given there.) Since the probability $p_r$ is very small when $r = 1$ or $2$, we generally lump a few categories of low probability together before the chi-square test is applied.

To derive the proper formula for $p_r$, we must count how many of the $d^k$ $k$-tuples of numbers between $0$ and $d - 1$ have exactly $r$ different elements, and divide the total by $d^k$. Since $d(d - 1)\dots(d - r + 1)$ is the number of ordered choices of $r$ things from a set of $d$ objects, we need only show that $\left\{\begin{matrix} k \\ r \end{matrix}\right\}$ is the number of ways to partition a set of $k$ elements into exactly $r$ parts. Therefore exercise 1.2.6–64 completes the derivation of Eq. (5).

**E. Coupon collector’s test.** The next test is related to the poker test somewhat as the gap test is related to the frequency test. We use the sequence $Y_0$, $Y_1, \dots$, and we observe the lengths of segments $Y_{j+1}, Y_{j+2}, \dots, Y_{j+r}$ that are required to get a “complete set” of integers from $0$ to $d - 1$. Algorithm C describes this precisely:

**Algorithm C** (*Data for coupon collector’s test*). Given a sequence of integers $Y_0, Y_1, \dots$, with $0 \le Y_j < d$, this algorithm counts the lengths of $n$ consecutive “coupon collector” segments. At the conclusion of the algorithm, $\texttt{COUNT}[r]$ is the number of segments with length $r$, for $d \le r < t$, and $\texttt{COUNT}[t]$ is the number of segments with length $\ge t$.
- **C1.** [Initialize.] Set $j \leftarrow -1$, $s \leftarrow 0$, and set $\texttt{COUNT}[r] \leftarrow 0$ for $d \le r \le t$.
- **C2.** [Set $q, r$ zero.] Set $q \leftarrow r \leftarrow 0$, and set $\texttt{OCCURS}[k] \leftarrow 0$ for $0 \le k < d$.
- **C3.** [Next observation.] Increase $r$ and $j$ by $1$. If $\texttt{OCCURS}[Y_j] \ne 0$, repeat this step.
- **C4.** [Complete set?] Set $\texttt{OCCURS}[Y_j] \leftarrow 1$ and $q \leftarrow q + 1$. (The subsequence observed so far contains $q$ distinct values; if $q = d$, we therefore have a complete set.) If $q < d$, return to step C3.

<!-- [Vol. 2 | Book Page 65 | PDF Page 77] -->

- **C5.** [Record the length.] If $r \ge t$, increase $\texttt{COUNT}[t]$ by one, otherwise increase $\texttt{COUNT}[r]$ by one.
- **C6.** [$n$ found?] Increase $s$ by one. If $s < n$, return to step C2. $\blacksquare$

For an example of this algorithm, see exercise 7. We may think of a boy collecting $d$ types of coupons, which are randomly distributed in his breakfast cereal boxes; he must keep eating more cereal until he has one coupon of each type.

A chi-square test is to be applied to $\texttt{COUNT}[d], \texttt{COUNT}[d + 1], \dots, \texttt{COUNT}[t]$, with $k = t - d + 1$, after Algorithm C has counted $n$ lengths. The corresponding probabilities are
$$p_r = \frac{d!}{d^r}\left\{\begin{matrix} r - 1 \\ d - 1 \end{matrix}\right\}, \qquad d \le r < t; \qquad p_t = 1 - \frac{d!}{d^{t-1}}\left\{\begin{matrix} t - 1 \\ d \end{matrix}\right\}. \tag{6}$$
To derive these probabilities, we simply note that if $q_r$ denotes the probability that a subsequence of length $r$ is *incomplete*, then
$$q_r = 1 - \frac{d!}{d^r}\left\{\begin{matrix} r \\ d \end{matrix}\right\}$$
by Eq. (5); for this means we have an $r$-tuple of elements that do not have all $d$ different values. Then (6) follows from the relations $p_t = q_{t-1}$ and
$$p_r = q_{r-1} - q_r \qquad \text{for } d \le r < t.$$

For formulas that arise in connection with *generalizations* of the coupon collector’s test, see exercises 9 and 10 and also the papers by George Pólya, *Zeitschrift für angewandte Math. und Mech.* **10** (1930), 96–97; Hermann von Schelling, *AMM* **61** (1954), 306–311.

**F. Permutation test.** Divide the input sequence into $n$ groups of $t$ elements each, that is, $(U_{jt}, U_{jt+1}, \dots, U_{jt+t-1})$ for $0 \le j < n$. The elements in each group can have $t!$ possible relative orderings; the number of times each ordering appears is counted, and a chi-square test is applied with $k = t!$ and with probability $1/t!$ for each ordering.

For example, if $t = 3$ we would have six possible categories, according to whether $U_{3j} < U_{3j+1} < U_{3j+2}$ or $U_{3j} < U_{3j+2} < U_{3j+1}$ or $\cdots$ or $U_{3j+2} < U_{3j+1} < U_{3j}$. We assume in this test that equality between $U$’s does not occur; such an assumption is justified, for the probability that two $U$’s are equal is zero.

A convenient way to perform the permutation test on a computer makes use of the following algorithm, which is of interest in itself:

**Algorithm P** (*Analyze a permutation*). Given a sequence of distinct elements $(U_1, \dots, U_t)$, we compute an integer $f(U_1, \dots, U_t)$ such that
$$0 \le f(U_1, \dots, U_t) < t!,$$
and $f(U_1, \dots, U_t) = f(V_1, \dots, V_t)$ if and only if $(U_1, \dots, U_t)$ and $(V_1, \dots, V_t)$ have the same relative ordering.

<!-- [Vol. 2 | Book Page 66 | PDF Page 78] -->

- **P1.** [Initialize.] Set $r \leftarrow t$, $f \leftarrow 0$. (During this algorithm we will have $0 \le f < t!/r!$.)
- **P2.** [Find maximum.] Find the maximum of $\{U_1, \dots, U_r\}$, and suppose that $U_s$ is the maximum. Set $f \leftarrow r \cdot f + s - 1$.
- **P3.** [Exchange.] Exchange $U_r \leftrightarrow U_s$.
- **P4.** [Decrease $r$.] Decrease $r$ by one. If $r > 1$, return to step P2. $\blacksquare$

The sequence $(U_1, \dots, U_t)$ will have been sorted into ascending order when this algorithm stops. To prove that the result $f$ uniquely characterizes the *initial* order of $(U_1, \dots, U_t)$, we note that Algorithm P can be run backwards:
$$\begin{aligned}
&\text{For } r = 2, 3, \dots, t, \\
&\quad \text{set } s \leftarrow f \bmod r,\; f \leftarrow \lfloor f/r \rfloor, \\
&\quad \text{and exchange } U_r \leftrightarrow U_{s+1}.
\end{aligned}$$
It is easy to see that this will undo the effects of steps P2–P4; hence no two permutations can yield the same value of $f$, and Algorithm P performs as advertised.

The essential idea that underlies Algorithm P is a mixed-radix representation called the “factorial number system”: Every integer in the range $0 \le f < t!$ can be uniquely written in the form
$$\begin{aligned}
f &= \bigl(\dots(c_{t-1} \times (t - 1) + c_{t-2}) \times (t - 2) + \cdots + c_2\bigr) \times 2 + c_1 \\
&= (t - 1)!\,c_{t-1} + (t - 2)!\,c_{t-2} + \cdots + 2!\,c_2 + 1!\,c_1
\end{aligned} \tag{7}$$
where the “digits” $c_j$ are integers satisfying
$$0 \le c_j \le j, \qquad \text{for }\, 1 \le j < t. \tag{8}$$
In Algorithm P, $c_{r-1} = s - 1$ when step P2 is performed for a given value of $r$.

**G. Run test.** A sequence may also be tested for “runs up” and “runs down.” This means that we examine the length of *monotone* portions of the original sequence (segments that are increasing or decreasing).

As an example of the precise definition of a run, consider the sequence of ten digits “$1298536704$”. Putting a vertical line at the left and right and between $X_j$ and $X_{j+1}$ whenever $X_j > X_{j+1}$, we obtain
$$|\,1\;\;2\;\;9\,|\,8\,|\,5\,|\,3\;\;6\;\;7\,|\,0\;\;4\,|, \tag{9}$$
which displays the “runs up”: There is a run of length $3$, followed by two runs of length $1$, followed by another run of length $3$, followed by a run of length $2$. The algorithm of exercise 12 shows how to tabulate the length of “runs up.”

Unlike the gap test and the coupon collector’s test (which are in many other respects similar to this test), *we should not apply a chi-square test to the run counts*, since adjacent runs are *not* independent. A long run will tend to be followed by a short run, and conversely. This lack of independence is enough to

<!-- [Vol. 2 | Book Page 67 | PDF Page 79] -->

invalidate a straightforward chi-square test. Instead, the following statistic may be computed, when the run lengths have been determined as in exercise 12:
$$V = \frac{1}{n - 6} \sum_{1 \le i,j \le 6} (\texttt{COUNT}[i] - nb_i)(\texttt{COUNT}[j] - nb_j)a_{ij}, \tag{10}$$
where $n$ is the length of the sequence, and the matrices of coefficients $A = (a_{ij})_{1 \le i,j \le 6}$ and $B = (b_i)_{1 \le i \le 6}$ are given by
$$A = \begin{pmatrix}
4529.4 & 9044.9 & 13568 & 18091 & 22615 & 27892 \\
9044.9 & 18097 & 27139 & 36187 & 45234 & 55789 \\
13568 & 27139 & 40721 & 54281 & 67852 & 83685 \\
18091 & 36187 & 54281 & 72414 & 90470 & 111580 \\
22615 & 45234 & 67852 & 90470 & 113262 & 139476 \\
27892 & 55789 & 83685 & 111580 & 139476 & 172860
\end{pmatrix}, \qquad B = \begin{pmatrix}
\frac{1}{6} \\[3pt]
\frac{5}{24} \\[3pt]
\frac{11}{120} \\[3pt]
\frac{19}{720} \\[3pt]
\frac{29}{5040} \\[3pt]
\frac{1}{840}
\end{pmatrix}. \tag{11}$$
(The values of $a_{ij}$ shown here are approximate only; exact values can be obtained from formulas derived below.) *The statistic $V$ in (10) should have the chi-square distribution with six, not five, degrees of freedom, when $n$ is large.* The value of $n$ should be, say, $4000$ or more. The same test can be applied to “runs down.”

A vastly simpler and more practical run test appears in exercise 14, so a reader who is interested only in testing random number generators should skip the next few pages and go on to the “maximum-of-$t$ test” after looking at exercise 14. On the other hand it is instructive from a mathematical standpoint to see how a complicated run test with interdependent runs can be treated, so we shall now digress for a moment.

Given any permutation of $n$ elements, let $Z_{pi} = 1$ if position $i$ is the beginning of an ascending run of length $p$ or more, and let $Z_{pi} = 0$ otherwise. For example, consider the permutation (9) with $n = 10$; we have
$$Z_{11} = Z_{21} = Z_{31} = Z_{14} = Z_{15} = Z_{16} = Z_{26} = Z_{36} = Z_{19} = Z_{29} = 1,$$
and all other $Z$’s are zero. With this notation,
$$R_p' = Z_{p1} + Z_{p2} + \cdots + Z_{pn} \tag{12}$$
is the number of runs of length $\ge p$, and
$$R_p = R_p' - R_{p+1}' \tag{13}$$
is the number of runs of length $p$ exactly. Our goal is to compute the mean value of $R_p$, and also the *covariance*
$$\operatorname{covar}(R_p, R_q) = \operatorname{mean}\Bigl(\bigl(R_p - \operatorname{mean}(R_p)\bigr)\bigl(R_q - \operatorname{mean}(R_q)\bigr)\Bigr),$$
which measures the interdependence of $R_p$ and $R_q$. These mean values are to be computed as the average over the set of all $n!$ permutations.

<!-- [Vol. 2 | Book Page 68 | PDF Page 80] -->

Equations (12) and (13) show that the answers can be expressed in terms of the mean values of $Z_{pi}$ and of $Z_{pi}Z_{qj}$, so as the first step of the derivation we obtain the following results (assuming that $i < j$):
$$\begin{aligned}
\frac{1}{n!} \sum Z_{pi} &= \begin{cases}
\dfrac{p + \delta_{i1}}{(p + 1)!}, & \text{if } i \le n - p + 1; \\[6pt]
0, & \text{otherwise.}
\end{cases} \\[8pt]
\frac{1}{n!} \sum Z_{pi}Z_{qj} &= \begin{cases}
\dfrac{(p + \delta_{i1})q}{(p + 1)!\,(q + 1)!}, & \text{if } i + p < j \le n - q + 1; \\[8pt]
\dfrac{p + \delta_{i1}}{(p + 1)!\,q!} - \dfrac{p + q + \delta_{i1}}{(p + q + 1)!}, & \text{if } i + p = j \le n - q + 1; \\[8pt]
0, & \text{otherwise.}
\end{cases}
\end{aligned} \tag{14}$$
The $\sum$-signs stand for summation over all possible permutations. To illustrate the calculations involved here, we will work the most difficult case, when $i + p = j \le n - q + 1$, and when $i > 1$. The quantity $Z_{pi}Z_{qj}$ is either zero or one, so the summation consists of counting all permutations $U_1 U_2 \dots U_n$ for which $Z_{pi} = Z_{qj} = 1$, that is, all permutations such that
$$U_{i-1} > U_i < \cdots < U_{i+p-1} > U_{i+p} < \cdots < U_{i+p+q-1}. \tag{15}$$
The number of such permutations may be enumerated as follows: There are $\binom{n}{p+q+1}$ ways to choose the elements for the positions indicated in (15); there are
$$(p + q + 1)\binom{p + q}{p} - \binom{p + q + 1}{p + 1} - \binom{p + q + 1}{1} + 1 \tag{16}$$
ways to arrange them in the order (15), as shown in exercise 13; and there are $(n - p - q - 1)!$ ways to arrange the remaining elements. Thus there are $\binom{n}{p+q+1}(n - p - q - 1)!$ times (16) ways in all, and we divide by $n!$ to get the desired formula.

From relations (14) a rather lengthy calculation leads to
$$\begin{aligned}
\operatorname{mean}(R_p') &= (n + 1)p/(p + 1)! - (p - 1)/p!, \qquad 1 \le p \le n; \tag{17} \\[6pt]
\operatorname{covar}(R_p', R_q') &= \operatorname{mean}(R_p' R_q') - \operatorname{mean}(R_p')\operatorname{mean}(R_q') \\
&= \sum_{1 \le i,j \le n} \frac{1}{n!} \sum Z_{pi}Z_{qj} - \operatorname{mean}(R_p')\operatorname{mean}(R_q') \\
&= \begin{cases}
\operatorname{mean}(R_t') + f(p, q, n), & \text{if } p + q \le n, \\
\operatorname{mean}(R_t') - \operatorname{mean}(R_p')\operatorname{mean}(R_q'), & \text{if } p + q > n,
\end{cases} \tag{18}
\end{aligned}$$
where $t = \max(p, q)$, $s = p + q$, and
$$\begin{aligned}
f(p, q, n) &= (n + 1)\left(\frac{s(1 - pq) + pq}{(p + 1)!\,(q + 1)!} - \frac{2s}{(s + 1)!}\right) + 2\left(\frac{s - 1}{s!}\right) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + \frac{(s^2 - s - 2)pq - s^2 - p^2 q^2 + 1}{(p + 1)!\,(q + 1)!}.
\end{aligned} \tag{19}$$

<!-- [Vol. 2 | Book Page 69 | PDF Page 81] -->

This expression for the covariance is unfortunately quite complicated, but it is necessary for a successful run test as described above. From these formulas it is easy to compute
$$\begin{aligned}
\operatorname{mean}(R_p) &= \operatorname{mean}(R_p') - \operatorname{mean}(R_{p+1}'), \\
\operatorname{covar}(R_p, R_q') &= \operatorname{covar}(R_p', R_q') - \operatorname{covar}(R_{p+1}', R_q'), \\
\operatorname{covar}(R_p, R_q) &= \operatorname{covar}(R_p, R_q') - \operatorname{covar}(R_p, R_{q+1}').
\end{aligned} \tag{20}$$
In *Annals Math. Stat.* **15** (1944), 163–165, J. Wolfowitz proved that the quantities $R_1, R_2, \dots, R_{t-1}, R_t'$ become normally distributed as $n \to \infty$, subject to the mean and covariance expressed above; this implies that the following test for runs is valid: Given a sequence of $n$ random numbers, compute the number of runs $R_p$ of length $p$ for $1 \le p < t$, and also the number of runs $R_t'$ of length $t$ or more. Let
$$\begin{gathered}
Q_1 = R_1 - \operatorname{mean}(R_1), \quad \dots, \quad Q_{t-1} = R_{t-1} - \operatorname{mean}(R_{t-1}), \\
Q_t = R_t' - \operatorname{mean}(R_t').
\end{gathered} \tag{21}$$
Form the matrix $C$ of the covariances of the $R$’s; for example, $C_{13} = \operatorname{covar}(R_1, R_3)$, while $C_{1t} = \operatorname{covar}(R_1, R_t')$. When $t = 6$, we have
$$C = nC_1 + C_2, \tag{22}$$
where
$$\begin{aligned}
C_1 &= \begin{pmatrix}
\frac{23}{180} & \frac{-7}{360} & \frac{-5}{336} & \frac{-433}{60480} & \frac{-13}{5670} & \frac{-121}{181440} \\[4pt]
\frac{-7}{360} & \frac{2843}{20160} & \frac{-989}{20160} & \frac{-7159}{362880} & \frac{-10019}{1814400} & \frac{-1303}{907200} \\[4pt]
\frac{-5}{336} & \frac{-989}{20160} & \frac{54563}{907200} & \frac{-21311}{1814400} & \frac{-62369}{19958400} & \frac{-7783}{9979200} \\[4pt]
\frac{-433}{60480} & \frac{-7159}{362880} & \frac{-21311}{1814400} & \frac{886657}{39916800} & \frac{-257699}{239500800} & \frac{-62611}{239500800} \\[4pt]
\frac{-13}{5670} & \frac{-10019}{1814400} & \frac{-62369}{19958400} & \frac{-257699}{239500800} & \frac{29874811}{5448643200} & \frac{-1407179}{21794572800} \\[4pt]
\frac{-121}{181440} & \frac{-1303}{907200} & \frac{-7783}{9979200} & \frac{-62611}{239500800} & \frac{-1407179}{21794572800} & \frac{2134697}{1816214400}
\end{pmatrix}, \\[8pt]
C_2 &= \begin{pmatrix}
\frac{83}{180} & \frac{-29}{180} & \frac{-11}{210} & \frac{-41}{12096} & \frac{91}{25920} & \frac{41}{18144} \\[4pt]
\frac{-29}{180} & \frac{-305}{4032} & \frac{319}{20160} & \frac{2557}{72576} & \frac{10177}{604800} & \frac{413}{64800} \\[4pt]
\frac{-11}{210} & \frac{319}{20160} & \frac{-58747}{907200} & \frac{19703}{604800} & \frac{239471}{19958400} & \frac{39517}{9979200} \\[4pt]
\frac{-41}{12096} & \frac{2557}{72576} & \frac{19703}{604800} & \frac{-220837}{4435200} & \frac{1196401}{239500800} & \frac{360989}{239500800} \\[4pt]
\frac{91}{25920} & \frac{10177}{604800} & \frac{239471}{19958400} & \frac{1196401}{239500800} & \frac{-139126639}{7264857600} & \frac{4577641}{10897286400} \\[4pt]
\frac{41}{18144} & \frac{413}{64800} & \frac{39517}{9979200} & \frac{360989}{239500800} & \frac{4577641}{10897286400} & \frac{-122953057}{21794572800}
\end{pmatrix}
\end{aligned}$$
if $n \ge 12$. Now form $A = (a_{ij})$, the inverse of the matrix $C$, and compute $\sum_{i,j=1}^t Q_i Q_j a_{ij}$. The result for large $n$ should have approximately the chi-square distribution with $t$ degrees of freedom.

The matrix $A$ given earlier in (11) is the inverse of $C_1$ to five significant figures. The true inverse, $A$, is $n^{-1}C_1^{-1} - n^{-2}C_1^{-1}C_2 C_1^{-1} + n^{-3}C_1^{-1}C_2 C_1^{-1}C_2 C_1^{-1} - \cdots$, and it turns out that $C_1^{-1}C_2 C_1^{-1}$ is very nearly equal to $-6C^{-1}$. Therefore $V \approx Q^T C_1^{-1}Q/(n - 6)$.

<!-- [Vol. 2 | Book Page 70 | PDF Page 82] -->

**H. Maximum-of-$t$ test.** For $0 \le j < n$, let $V_j = \max(U_{tj}, U_{tj+1}, \dots, U_{tj+t-1})$. Now apply the Kolmogorov–Smirnov test to the sequence $V_0, V_1, \dots, V_{n-1}$, with the distribution function $F(x) = x^t$, $0 \le x \le 1$. Alternatively, apply the equidistribution test to the sequence $V_0^t, V_1^t, \dots, V_{n-1}^t$.

To verify this test, we must show that the distribution function for the $V_j$ is $F(x) = x^t$. The probability that $\max(U_1, U_2, \dots, U_t) \le x$ is the probability that $U_1 \le x$ and $U_2 \le x$ and $\dots$ and $U_t \le x$, which is the product of the individual probabilities, namely $xx\dots x = x^t$.

**I. Collision test.** Chi-square tests can be made only when a nontrivial number of items are expected in each category. But another kind of test can be used when the number of categories is much larger than the number of observations; this test is related to “hashing,” an important method for information retrieval that we shall study in Section 6.4.

Suppose we have $m$ urns and we throw $n$ balls at random into those urns, where $m$ is much greater than $n$. Most of the balls will land in urns that were previously empty, but if a ball falls into an urn that already contains at least one ball we say that a “collision” has occurred. The collision test counts the number of collisions, and a generator passes this test if it doesn’t induce too many or too few collisions.

To fix the ideas, suppose $m = 2^{20}$ and $n = 2^{14}$. Then each urn will receive only one $64$th of a ball, on the average. The probability that a given urn will contain exactly $k$ balls is $p_k = \binom{n}{k}m^{-k}(1 - m^{-1})^{n-k}$, so the expected number of collisions per urn is
$$\sum_{k \ge 1} (k - 1)p_k = \sum_{k \ge 0} kp_k - \sum_{k \ge 1} p_k = \frac{n}{m} - 1 + p_0.$$
Since $p_0 = (1 - m^{-1})^n = 1 - nm^{-1} + \binom{n}{2}m^{-2} - \text{smaller terms}$, we find that the average total number of collisions taken over all $m$ urns is slightly less than $n^2/(2m) = 128$. (The actual value is $\approx 127.33$.)

We can use the collision test to rate a random number generator in a large number of dimensions. For example, when $m = 2^{20}$ and $n = 2^{14}$ we can test the $20$-dimensional randomness of a number generator by letting $d = 2$ and forming $20$-dimensional vectors $V_j = (Y_{20j}, Y_{20j+1}, \dots, Y_{20j+19})$ for $0 \le j < n$. We keep a table of $m = 2^{20}$ bits to determine collisions, one bit for each possible value of the vector $V_j$; on a computer with $32$ bits per word, this amounts to $2^{15}$ words. Initially all $2^{20}$ bits of this table are cleared to zero; then for each $V_j$, if the corresponding bit is already $1$ we record a collision, otherwise we set the bit to $1$. This test can also be used in $10$ dimensions with $d = 4$, and so on.

To decide if the test is passed, we can use the following table of percentage points when $m = 2^{20}$ and $n = 2^{14}$:
$$\begin{array}{rccccccc}
\text{collisions } \le & 101 & 108 & 119 & 126 & 134 & 145 & 153 \\[2pt]
\text{with probability} & .009 & .043 & .244 & .476 & .742 & .946 & .989
\end{array}$$
The theory underlying these probabilities is the same we used in the poker test, Eq. (5); the probability that $c$ collisions occur is the probability that $n - c$ urns

<!-- [Vol. 2 | Book Page 71 | PDF Page 83] -->

are occupied, namely
$$\frac{m(m - 1)\dots(m - n + c + 1)}{m^n} \left\{\begin{matrix} n \\ n - c \end{matrix}\right\}.$$
Although $m$ and $n$ are very large, it is not difficult to compute these probabilities using the following method:

**Algorithm S** (*Percentage points for collision test*). Given $m$ and $n$, this algorithm determines the distribution of the number of collisions that occur when $n$ balls are scattered into $m$ urns. An auxiliary array $A[0], A[1], \dots, A[n]$ of floating point numbers is used for the computation; actually $A[j]$ will be nonzero only for $j_0 \le j \le j_1$, and $j_1 - j_0$ will be at most of order $\log n$, so it would be possible to get by with considerably less storage.
- **S1.** [Initialize.] Set $A[j] \leftarrow 0$ for $0 \le j \le n$; then set $A[1] \leftarrow 1$ and $j_0 \leftarrow j_1 \leftarrow 1$. Then do step S2 exactly $n - 1$ times and go on to step S3.
- **S2.** [Update probabilities.] (Performing this step once corresponds to tossing a ball into an urn; $A[j]$ represents the probability that exactly $j$ of the urns are occupied.) Set $j_1 \leftarrow j_1 + 1$. Then for $j \leftarrow j_1, j_1 - 1, \dots, j_0$ (in this order), set $A[j] \leftarrow (j/m)A[j] + \bigl((1 + 1/m) - (j/m)\bigr)A[j - 1]$. If $A[j]$ has become very small as a result of this calculation, say $A[j] < 10^{-20}$, set $A[j] \leftarrow 0$; and in such a case, decrease $j_1$ by $1$ if $j = j_1$, or increase $j_0$ by $1$ if $j = j_0$.
- **S3.** [Compute the answers.] In this step we make use of an auxiliary table $(T_1, T_2, \dots, T_{\text{tmax}}) = (.01, .05, .25, .50, .75, .95, .99, 1.00)$ containing the specified percentage points of interest. Set $p \leftarrow 0$, $t \leftarrow 1$, and $j \leftarrow j_0 - 1$. Do the following iteration until $t = \text{tmax}$: Increase $j$ by $1$, and set $p \leftarrow p + A[j]$; then if $p > T_t$, output $n - j - 1$ and $1 - p$ (meaning that with probability $1 - p$ there are at most $n - j - 1$ collisions) and repeatedly increase $t$ by $1$ until $p \le T_t$. $\blacksquare$

**J. Birthday spacings test.** George Marsaglia introduced a new kind of test in 1984: We throw $n$ balls into $m$ urns, as in the collision test, but now we think of the urns as “days of a year” and the balls as “birthdays.” Suppose the birthdays are $(Y_1, \dots, Y_n)$, where $0 \le Y_k < m$. Sort them into nondecreasing order $Y_{(1)} \le \cdots \le Y_{(n)}$; then define $n$ “spacings” $S_1 = Y_{(2)} - Y_{(1)}$, $\dots$, $S_{n-1} = Y_{(n)} - Y_{(n-1)}$, $S_n = Y_{(1)} + m - Y_{(n)}$; finally sort the spacings into order, $S_{(1)} \le \cdots \le S_{(n)}$. Let $R$ be the number of equal spacings, namely the number of indices $j$ such that $1 < j \le n$ and $S_{(j)} = S_{(j-1)}$. When $m = 2^{25}$ and $n = 512$, we should have
$$\begin{array}{rcccc}
R = & 0 & 1 & 2 & \text{3 or more} \\[2pt]
\text{with probability} & .368801577 & .369035243 & .183471182 & .078691997
\end{array}$$
(The average number of equal spacings for this choice of $m$ and $n$ should be approximately $1$.) Repeat the test $1000$ times, say, and do a chi-square test with $3$ degrees of freedom to compare the empirical $R$’s with the correct distribution; this will tell whether or not the generator produces reasonably random birthday spacings. Exercises 28–30 develop the theory behind this test and formulas for other values of $m$ and $n$.

<!-- [Vol. 2 | Book Page 72 | PDF Page 84] -->

Such a test of birthday spacings is important primarily because of the remarkable fact that lagged Fibonacci generators consistently *fail* it, although they pass the other traditional tests quite nicely. [Dramatic examples of such failures were reported by Marsaglia, Zaman, and Tsang in *Stat. and Prob. Letters* **8** (1990), 35–39.] Consider, for example, the sequence
$$X_n = (X_{n-24} + X_{n-55}) \bmod m$$
of Eq. 3.2.2–(7). The numbers of this sequence satisfy
$$X_n + X_{n-86} \equiv X_{n-24} + X_{n-31} \pmod m$$
because both sides are congruent to $X_{n-24} + X_{n-55} + X_{n-86}$. Therefore two pairs of differences are equal:
$$X_n - X_{n-24} \equiv X_{n-31} - X_{n-86},$$
and
$$X_n - X_{n-31} \equiv X_{n-24} - X_{n-86}.$$
Whenever $X_n$ is reasonably close to $X_{n-24}$ or $X_{n-31}$ (as it should be in a truly random sequence), the difference has a good chance of showing up in two of the spacings. So we get significantly more cases of equality—typically $R \approx 2$ on the average, not $1$. But if we discount from $R$ any equal spacings that arise from the stated congruence, the resulting statistic $R'$ usually does pass the birthday test. (One way to avoid failure is to discard certain elements of the sequence, using for example only $X_0, X_2, X_4, \dots$ as random numbers; then we never get all four elements of the set $\{X_n, X_{n-24}, X_{n-31}, X_{n-86}\}$, and the birthday spacings are no problem. An even better way to avoid the problem is to discard consecutive batches of numbers, as suggested by Lüscher; see Section 3.2.2.) Similar remarks apply to the subtract-with-borrow and add-with-carry generators of exercise 3.2.1.1–14.

**K. Serial correlation test.** We may also compute the following statistic:
$$C = \frac{n(U_0 U_1 + U_1 U_2 + \cdots + U_{n-2}U_{n-1} + U_{n-1}U_0) - (U_0 + U_1 + \cdots + U_{n-1})^2}{n(U_0^2 + U_1^2 + \cdots + U_{n-1}^2) - (U_0 + U_1 + \cdots + U_{n-1})^2}. \tag{23}$$
This is the “serial correlation coefficient,” a measure of the extent to which $U_{j+1}$ depends on $U_j$.

Correlation coefficients appear frequently in statistical work. If we have $n$ quantities $U_0, U_1, \dots, U_{n-1}$ and $n$ others $V_0, V_1, \dots, V_{n-1}$, the correlation coefficient between them is defined to be
$$C = \frac{n\sum (U_j V_j) - \bigl(\sum U_j\bigr)\bigl(\sum V_j\bigr)}{\sqrt{\Bigl(n\sum U_j^2 - \bigl(\sum U_j\bigr)^2\Bigr)\Bigl(n\sum V_j^2 - \bigl(\sum V_j\bigr)^2\Bigr)}}. \tag{24}$$
All summations in this formula are to be taken over the range $0 \le j < n$; Eq. (23) is the special case $V_j = U_{(j+1) \bmod n}$. The denominator of (24) is zero when $U_0 = U_1 = \cdots = U_{n-1}$ or $V_0 = V_1 = \cdots = V_{n-1}$; we exclude that case from discussion.

<!-- [Vol. 2 | Book Page 73 | PDF Page 85] -->

A correlation coefficient always lies between $-1$ and $+1$. When it is zero or very small, it indicates that the quantities $U_j$ and $V_j$ are (relatively speaking) independent of each other, whereas a value of $\pm 1$ indicates total linear dependence. In fact, $V_j = \alpha \pm \beta U_j$ for all $j$ in the latter case, for some constants $\alpha$ and $\beta$. (See exercise 17.)

Therefore it is desirable to have $C$ in Eq. (23) close to zero. In actual fact, since $U_0 U_1$ is not completely independent of $U_1 U_2$, the serial correlation coefficient is not expected to be *exactly* zero. (See exercise 18.) A “good” value of $C$ will be between $\mu_n - 2\sigma_n$ and $\mu_n + 2\sigma_n$, where
$$\mu_n = \frac{-1}{n - 1}, \qquad \sigma_n^2 = \frac{n^2}{(n - 1)^2(n - 2)}, \qquad n > 2. \tag{25}$$
We expect $C$ to be between these limits about $95$ percent of the time.

The formula for $\sigma_n^2$ in (25) is an upper bound, valid for serial correlations between independent random variables from an arbitrary distribution. When the $U$’s are uniformly distributed, the true variance is obtained by subtracting $\frac{24}{5}n^{-2} + O(n^{-7/3}\log n)$. (See exercise 20.)

Instead of simply computing the correlation coefficient between the observations $(U_0, U_1, \dots, U_{n-1})$ and their immediate successors $(U_1, \dots, U_{n-1}, U_0)$, we can also compute it between $(U_0, U_1, \dots, U_{n-1})$ and any cyclically shifted sequence $(U_q, \dots, U_{n-1}, U_0, \dots, U_{q-1})$; the cyclic correlations should be small for $0 < q < n$. A straightforward computation of Eq. (24) for all $q$ would require about $n^2$ multiplications, but it is actually possible to compute all the correlations in only $O(n\log n)$ steps by using “fast Fourier transforms.” (See Section 4.6.4; see also L. P. Schmid, *CACM* **8** (1965), 115.)

**L. Tests on subsequences.** External programs often call for random numbers in batches. For example, if a program works with three random variables $X$, $Y$, and $Z$, it may consistently invoke the generation of three random numbers at a time. In such applications it is important that the subsequences consisting of every *third* term of the original sequence be random. If the program requires $q$ numbers at a time, the sequences
$$U_0, U_q, U_{2q}, \dots; \quad U_1, U_{q+1}, U_{2q+1}, \dots; \quad \dots; \quad U_{q-1}, U_{2q-1}, U_{3q-1}, \dots$$
can each be put through the tests described above for the original sequence $U_0$, $U_1$, $U_2$, $\dots\,$.

Experience with linear congruential sequences has shown that these derived sequences rarely if ever behave less randomly than the original sequence, unless $q$ has a large factor in common with the period length. On a binary computer with $m$ equal to the word size, for example, a test of the subsequences for $q = 8$ will tend to give the poorest randomness for all $q < 16$; and on a decimal computer, $q = 10$ yields the subsequences most likely to be unsatisfactory. (This can be explained somewhat on the grounds of potency, since such values of $q$ will tend to lower the potency. Exercise 3.2.1.2–20 provides a more detailed explanation.)

<!-- [Vol. 2 | Book Page 74 | PDF Page 86] -->

**M. Historical remarks and further discussion.** Statistical tests arose naturally in the course of scientists’ efforts to “prove” or “disprove” hypotheses about various observed data. The best-known early papers dealing with the testing of artificially generated numbers for randomness are two articles by M. G. Kendall and B. Babington-Smith in the *Journal of the Royal Statistical Society* **101** (1938), 147–166, and in the supplement to that journal, **6** (1939), 51–61. Those papers were concerned with the testing of random digits between $0$ and $9$, rather than random real numbers; for this purpose, the authors discussed the frequency test, serial test, gap test, and poker test, although they misapplied the serial test. Kendall and Babington-Smith also used a variant of the coupon collector’s test; the method described in this section was introduced by R. E. Greenwood in *Math. Comp.* **9** (1955), 1–5.

The run test has a rather interesting history. Originally, tests were made on runs up and down at once: A run up would be followed by a run down, then another run up, and so on. Note that the run test and the permutation test do not depend on the uniform distribution of the $U$’s, but only on the fact that $U_i = U_j$ occurs with probability zero when $i \ne j$; therefore these tests can be applied to many types of random sequences. The run test in primitive form was originated by J. Bienaymé [*Comptes Rendus Acad. Sci.* Paris **81** (1875), 417–423]. Some sixty years later, W. O. Kermack and A. G. McKendrick published two extensive papers on the subject (*Proc. Royal Society Edinburgh* **57** (1937), 228–240, 332–376]; as an example they stated that Edinburgh rainfall between the years 1785 and 1930 was “entirely random in character” with respect to the run test (although they examined only the mean and standard deviation of the run lengths). Several other people began using the test, but it was not until 1944 that the use of the chi-square method in connection with this test was shown to be incorrect. A paper by H. Levene and J. Wolfowitz in *Annals Math. Stat.* **15** (1944), 58–69, introduced the correct run test (for runs up and down, alternately) and discussed the fallacies in earlier misuses of that test. Separate tests for runs up and runs down, as proposed in the text above, are more suited to computer application, so we have not given the more complex formulas for the alternate-up-and-down case. See the survey paper by D. E. Barton and C. L. Mallows, *Annals Math. Stat.* **36** (1965), 236–260.

Of all the tests we have discussed, the frequency test and the serial correlation test seem to be the weakest, in the sense that nearly all random number generators pass them. Theoretical grounds for the weakness of these tests are discussed briefly in Section 3.5 (see exercise 3.5–26). The run test, on the other hand, is rather strong: The results of exercises 3.3.3–23 and 24 suggest that linear congruential generators tend to have runs somewhat longer than normal if the multiplier is not large enough, so the run test of exercise 14 is definitely to be recommended.

The collision test is also highly recommended, since it has been specially designed to detect the deficiencies of many poor generators that have unfortunately become widespread. Based on ideas of H. Delgas Christiansen [Inst. Math. Stat. and Oper. Res., Tech. Univ. Denmark (October 1975), unpublished], this

<!-- [Vol. 2 | Book Page 75 | PDF Page 87] -->

test was the first to be developed after the advent of computers; it is specifically intended for computer use, and unsuitable for hand calculation.

The reader probably wonders, *“Why are there so many tests?”* It has been said that more computer time is spent testing random numbers than using them in applications! This is untrue, although it is possible to go overboard in testing.

The need for making several tests has been amply documented. People have found, for example, that some numbers generated by a variant of the middle-square method have passed the frequency test, gap test, and poker test, yet flunked the serial test. Linear congruential sequences with small multipliers have been known to pass many tests, yet fail on the run test because there are too few runs of length one. The maximum-of-$t$ test has also been used to ferret out some bad generators that otherwise seemed to perform respectably. A subtract-with-borrow generator fails the gap test when the maximum gap length exceeds the largest lag; see Vattulainen, Kankaala, Saarinen, and Ala-Nissila, *Computer Physics Communications* **86** (1995), 209–226, where a variety of other tests are also reported. Lagged Fibonacci generators, which are theoretically guaranteed to have equally distributed least-significant bits, still fail some simple variants of the $1$-bit equidistribution test (see exercises 31 and 35, also 3.6–14).

Perhaps the main reason for doing extensive testing on random number generators is that people misusing Mr. X’s random number generator will hardly ever admit that their programs are at fault: They will blame the generator, until Mr. X can *prove* to them that his numbers are sufficiently random. On the other hand, if the source of random numbers is only for Mr. X’s personal use, he might decide not to bother to test them, since the techniques recommended in this chapter have a high probability of being satisfactory.

As computers become faster, more random numbers are consumed than ever before, and random number generators that once were satisfactory are no longer good enough for sophisticated applications in physics, combinatorics, stochastic geometry, etc. George Marsaglia has therefore introduced a number of *stringent tests*, which go well beyond classical methods like the gap and poker tests, in order to meet the new challenges. For example, he found that the sequence $X_{n+1} = (62605X_n + 113218009) \bmod 2^{29}$ had a noticeable bias in the following experiment: Generate $2^{21}$ random numbers $X_n$ and extract their $10$ leading bits $Y_n = \lfloor X_n / 2^{19} \rfloor$. Count how many of the $2^{20}$ possible pairs $(y, y')$ of $10$-bit numbers do *not* occur among $(Y_1, Y_2), (Y_2, Y_3), \dots, (Y_{2^{21}-1}, Y_{2^{21}})$. There ought to be about $141909.33$ missing pairs, with standard deviation $\approx 290.46$ (see exercise 34). But six consecutive trials, starting with $X_1 = 1234567$, produced counts that were all between $1.5$ and $3.5$ standard deviations too low. The distribution was a bit too “flat” to be random—probably because $2^{21}$ numbers is a significant fraction, $1/256$, of the entire period. A similar generator with multiplier $69069$ and modulus $2^{30}$ proved to be better. Marsaglia and Zaman call this procedure a “monkey test,” because it counts the number of two-character combinations that a monkey will miss after typing randomly on a keyboard with $1024$ keys; see *Computers and Math.* **26**, 9 (November 1993), 1–10, for the analysis of several monkey tests.

<!-- [Vol. 2 | Book Page 76 | PDF Page 88] -->

### EXERCISES

**1.** [*10*] Why should the serial test described in part B be applied to $(Y_0, Y_1)$, $(Y_2, Y_3)$, $\dots$, $(Y_{2n-2}, Y_{2n-1})$ instead of to $(Y_0, Y_1)$, $(Y_1, Y_2)$, $\dots$, $(Y_{n-1}, Y_n)$?

**2.** [*10*] State an appropriate way to generalize the serial test to triples, quadruples, etc., instead of pairs.

▶ **3.** [*M20*] How many $U$’s need to be examined in the gap test (Algorithm G) before $n$ gaps have been found, on the average, assuming that the sequence is random? What is the standard deviation of this quantity?

**4.** [*M12*] Prove that the probabilities in (4) are correct for the gap test.

**5.** [*M23*] The “classical” gap test used by Kendall and Babington-Smith considers the numbers $U_0, U_1, \dots, U_{N-1}$ to be a cyclic sequence with $U_{N+j}$ identified with $U_j$. Here $N$ is a fixed number of $U$’s that are to be subjected to the test. If $n$ of the numbers $U_0, \dots, U_{N-1}$ fall into the range $\alpha \le U_j < \beta$, there are $n$ gaps in the cyclic sequence. Let $Z_r$ be the number of gaps of length $r$, for $0 \le r < t$, and let $Z_t$ be the number of gaps of length $\ge t$; show that the quantity $V = \sum_{0 \le r \le t} (Z_r - np_r)^2/np_r$ should have the chi-square distribution with $t$ degrees of freedom, in the limit as $N$ goes to infinity, where $p_r$ is given in Eq. (4).

**6.** [*40*] (H. Geiringer.) A frequency count of the first $2000$ decimal digits in the representation of $e = 2.71828\dots$ gave a $\chi^2$ value of $1.06$, indicating that the actual frequencies of the digits $0, 1, \dots, 9$ are much too close to their expected values to be considered randomly distributed. (In fact, $\chi^2 \ge 1.15$ with probability $99.9$ percent.) The same test applied to the first $10{,}000$ digits of $e$ gives the reasonable value $\chi^2 = 8.61$; but the fact that the first $2000$ digits are so evenly distributed is still surprising. Does the same phenomenon occur in the representation of $e$ to other bases? [See *AMM* **72** (1965), 483–500.]

**7.** [*08*] Apply the coupon collector’s test procedure (Algorithm C), with $d = 3$ and $n = 7$, to the sequence $1101221022120202001212201010201121$. What lengths do the seven subsequences have?

▶ **8.** [*M22*] How many $U$’s need to be examined in the coupon collector’s test, on the average, before $n$ complete sets have been found by Algorithm C, assuming that the sequence is random? What is the standard deviation? [*Hint:* See Eq. 1.2.9–(28).]

**9.** [*M21*] Generalize the coupon collector’s test so that the search stops as soon as $w$ distinct values have been found, where $w$ is a fixed positive integer less than or equal to $d$. What probabilities should be used in place of (6)?

**10.** [*M23*] Solve exercise 8 for the more general coupon collector’s test described in exercise 9.

**11.** [*00*] The “runs up” in a particular permutation are displayed in (9); what are the “runs down” in that permutation?

**12.** [*20*] Let $U_0, U_1, \dots, U_{n-1}$ be $n$ distinct numbers. Write an algorithm that determines the lengths of all ascending runs in the sequence. When your algorithm terminates, $\texttt{COUNT}[r]$ should be the number of runs of length $r$, for $1 \le r \le 5$, and $\texttt{COUNT}[6]$ should be the number of runs of length $6$ or more.

**13.** [*M23*] Show that (16) is the number of permutations of $p + q + 1$ distinct elements having the pattern (15).

<!-- [Vol. 2 | Book Page 77 | PDF Page 89] -->

▶ **14.** [*M15*] If we “throw away” the element that immediately follows a run, so that when $X_j$ is greater than $X_{j+1}$ we start the next run with $X_{j+2}$, the run lengths are independent, and a simple chi-square test may be used (instead of the horribly complicated method derived in the text). What are the appropriate run-length probabilities for this simple run test?

**15.** [*M10*] In the maximum-of-$t$ test, why are $V_0^t, V_1^t, \dots, V_{n-1}^t$ supposed to be uniformly distributed between zero and one?

▶ **16.** [*15*] Mr. J. H. Quick (a student) wanted to perform the maximum-of-$t$ test for several different values of $t$.
- a) Letting $Z_{jt} = \max(U_j, U_{j+1}, \dots, U_{j+t-1})$, he found a clever way to go from the sequence $Z_{0(t-1)}, Z_{1(t-1)}, \dots$, to the sequence $Z_{0t}, Z_{1t}, \dots$, using very little time and space. What was his bright idea?
- b) He decided to modify the maximum-of-$t$ method so that the $j$th observation would be $\max(U_j, \dots, U_{j+t-1})$; in other words, he took $V_j = Z_{jt}$ instead of $V_j = Z_{(tj)t}$ as the text says. He reasoned that *all* of the $Z$’s should have the same distribution, so the test is even stronger if each $Z_{jt}$, $0 \le j < n$, is used instead of just every $t$th one. But when he tried a chi-square equidistribution test on the values of $V_j^t$, he got extremely high values of the statistic $V$, which got even higher as $t$ increased. Why did this happen?

**17.** [*M25*] Given any numbers $U_0, \dots, U_{n-1}, V_0, \dots, V_{n-1}$, let their mean values be
$$\bar{u} = \frac{1}{n} \sum_{0 \le k < n} U_k, \qquad \bar{v} = \frac{1}{n} \sum_{0 \le k < n} V_k.$$
- a) Let $U_k' = U_k - \bar{u}$, $V_k' = V_k - \bar{v}$. Show that the correlation coefficient $C$ given in Eq. (24) is equal to
$$\sum_{0 \le k < n} U_k' V_k' \Bigg/ \sqrt{\sum_{0 \le k < n} U_k'^2} \sqrt{\sum_{0 \le k < n} V_k'^2}.$$
- b) Let $C = N/D$, where $N$ and $D$ denote the numerator and denominator of the expression in part (a). Show that $N^2 \le D^2$, hence $-1 \le C \le 1$; and obtain a formula for the difference $D^2 - N^2$. [*Hint:* See exercise 1.2.3–30.]
- c) If $C = \pm 1$, show that $\alpha U_k + \beta V_k = \tau$, $0 \le k < n$, for some constants $\alpha$, $\beta$, and $\tau$, not all zero.

**18.** [*M20*] (a) Show that if $n = 2$, the serial correlation coefficient (23) is always equal to $-1$ (unless the denominator is zero). (b) Similarly, show that when $n = 3$, the serial correlation coefficient always equals $-\frac{1}{2}$. (c) Show that the denominator in (23) is zero if and only if $U_0 = U_1 = \cdots = U_{n-1}$.

**19.** [*M30*] (J. P. Butler.) Let $U_0, \dots, U_{n-1}$ be independent random variables having the same distribution. Prove that the expected value of the serial correlation coefficient (23), averaged over all cases with nonzero denominator, is $-1/(n - 1)$.

**20.** [*HM41*] Continuing the previous exercise, prove that the variance of (23) is equal to $n^2/(n - 1)^2(n - 2) - n^3\,\text{E}\bigl((U_0 - U_1)^4/D^2\bigr)/2(n - 2)$, where $D$ is the denominator of (23) and $\text{E}$ denotes the expected value over all cases with $D \ne 0$. What is the asymptotic value of $\text{E}\bigl((U_0 - U_1)^4/D^2\bigr)$ when each $U_j$ is uniformly distributed?

**21.** [*19*] What value of $f$ is computed by Algorithm P if it is presented with the permutation $(1, 2, 9, 8, 5, 3, 6, 7, 0, 4)$?

<!-- [Vol. 2 | Book Page 78 | PDF Page 90] -->

**22.** [*18*] For what permutation of $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$ will Algorithm P produce the value $f = 1024$?

**23.** [*M22*] Let $\langle Y_n \rangle$ and $\langle Y_n' \rangle$ be integer sequences having period lengths $\lambda$ and $\lambda'$, respectively, with $0 \le Y_n, Y_n' < d$; also let $Z_n = (Y_n + Y_{n+r}') \bmod d$, where $r$ is chosen at random between $0$ and $\lambda' - 1$. Show that $\langle Z_n \rangle$ passes the $t$-dimensional serial test at least as well as $\langle Y_n \rangle$ does, in the following sense: Let $P(x_1, \dots, x_t)$ and $Q(x_1, \dots, x_t)$ be the probabilities that the $t$-tuple $(x_1, \dots, x_t)$ occurs in $\langle Y_n \rangle$ and $\langle Z_n \rangle$:
$$\begin{aligned}
P(x_1, \dots, x_t) &= \frac{1}{\lambda} \sum_{n=0}^{\lambda-1} \bigl[(Y_n, \dots, Y_{n+t-1}) = (x_1, \dots, x_t)\bigr]; \\
Q(x_1, \dots, x_t) &= \frac{1}{\lambda\lambda'} \sum_{n=0}^{\lambda-1} \sum_{r=0}^{\lambda'-1} \bigl[(Z_n, \dots, Z_{n+t-1}) = (x_1, \dots, x_t)\bigr].
\end{aligned}$$
Then $\displaystyle \sum_{(x_1, \dots, x_t)} \bigl(Q(x_1, \dots, x_t) - d^{-t}\bigr)^2 \le \sum_{(x_1, \dots, x_t)} \bigl(P(x_1, \dots, x_t) - d^{-t}\bigr)^2$.

**24.** [*HM35*] (G. Marsaglia.) Show that the serial test on $n$ overlapping $t$-tuples $(Y_1, Y_2, \dots, Y_t)$, $(Y_2, Y_3, \dots, Y_{t+1})$, $\dots$, $(Y_n, Y_1, \dots, Y_{t-1})$ can be carried out as follows: For each string $\alpha = a_1\dots a_m$ with $0 \le a_i < d$, let $N(\alpha)$ be the number of times $\alpha$ occurs as a substring of $Y_1 Y_2\dots Y_n Y_1\dots Y_{m-1}$, and let $P(\alpha) = P(a_1)\dots P(a_m)$ be the probability that $\alpha$ occurs at any given position; individual digits may occur with differing probabilities $P(0), P(1), \dots, P(d - 1)$. Compute the statistic
$$V = \frac{1}{n} \sum_{|\alpha| = t} \frac{N(\alpha)}{P(\alpha)} - \frac{1}{n} \sum_{|\alpha| = t - 1} \frac{N(\alpha)}{P(\alpha)}.$$
Then $V$ should have the chi-square distribution with $d^t - d^{t-1}$ degrees of freedom when $n$ is large. [*Hint:* Use exercise 3.3.1–25.]

**25.** [*M46*] Why is $C_1^{-1}C_2 C_1^{-1} \approx -6C_1^{-1}$, when $C_1$ and $C_2$ are the matrices defined after (22)?

**26.** [*HM30*] Let $U_1, U_2, \dots, U_n$ be independent uniform deviates in $[0\,..\,1)$, and let $U_{(1)} \le U_{(2)} \le \cdots \le U_{(n)}$ be their values after sorting; also define the spacings $S_1 = U_{(2)} - U_{(1)}$, $\dots$, $S_{n-1} = U_{(n)} - U_{(n-1)}$, $S_n = U_{(1)} + 1 - U_{(n)}$ and sorted spacings $S_{(1)} \le \cdots \le S_{(n)}$ as in the birthday spacings test. It is convenient in the following calculations to use the notation $x_+^n$ as an abbreviation for the expression $x^n[x \ge 0]$.
- a) Given any real numbers $s_1, s_2, \dots, s_n$, prove that the simultaneous inequalities $S_1 \ge s_1, S_2 \ge s_2, \dots, S_n \ge s_n$ occur with probability $(1 - s_1 - s_2 - \cdots - s_n)_+^{n-1}$.
- b) Consequently the smallest spacing $S_{(1)}$ is $\le s$ with probability $1 - (1 - ns)_+^{n-1}$.
- c) What are the distribution functions $F_k(s) = \Pr(S_{(k)} \le s)$, for $1 \le k \le n$?
- d) Calculate the mean and variance of each $S_{(k)}$.

▶ **27.** [*HM26*] (*Iterated spacings.*) In the notation of the previous exercise, show that the numbers $S_1' = nS_{(1)}$, $S_2' = (n - 1)(S_{(2)} - S_{(1)})$, $\dots$, $S_n' = 1(S_{(n)} - S_{(n-1)})$ have the same joint probability distribution as the original spacings $S_1, \dots, S_n$ of $n$ uniform deviates. Therefore we can sort them into order, $S_{(1)}' \le \cdots \le S_{(n)}'$, and repeat this transformation to get yet another set of random spacings $S_1'', \dots, S_n''$, etc. Each successive set of spacings $S_1^{(k)}, \dots, S_n^{(k)}$ can be subjected to the Kolmogorov–Smirnov

<!-- [Vol. 2 | Book Page 79 | PDF Page 91] -->

test, using
$$\begin{aligned}
K_{n-1}^+ &= \sqrt{n - 1} \max_{1 \le j < n} \left(\frac{j}{n - 1} - S_1^{(k)} - \cdots - S_j^{(k)}\right), \\
K_{n-1}^- &= \sqrt{n - 1} \max_{1 \le j < n} \left(S_1^{(k)} + \cdots + S_j^{(k)} - \frac{j - 1}{n - 1}\right).
\end{aligned}$$
Examine the transformation from $(S_1, \dots, S_n)$ to $(S_1', \dots, S_n')$ in detail in the cases $n = 2$ and $n = 3$; explain why continued repetition of this process will break down eventually when it is applied to computer-generated numbers with finite precision. (One way to compare random number generators is to see how long they can continue to survive such a torture test.)

**28.** [*M26*] Let $b_{nrs}(m)$ be the number of $n$-tuples $(y_1, \dots, y_n)$ with $0 \le y_j < m$ that have exactly $r$ equal spacings and $s$ zero spacings. Thus, the probability that $R = r$ in the birthday spacings test is $\sum_{s=0}^{r+1} b_{nrs}(m)/m^n$. Also let $p_n(m)$ be the number of partitions of $m$ into at most $n$ parts (exercise 5.1.1–15). (a) Express $b_{n00}(m)$ in terms of partitions. [*Hint:* Consider cases with small $m$ and $n$.] (b) Show that there is a simple relation between $b_{nrs}(m)$ and $b_{(n-s)(r+1-s)0}(m)$ when $s > 0$. (c) Deduce an explicit formula for the probability that no spacings are equal.

**29.** [*M35*] Continuing exercise 28, find simple expressions for the generating functions $b_{nr}(z) = \sum_{m \ge 0} b_{nr0}(m)z^m/m$, when $r = 0, 1$, and $2$.

**30.** [*HM41*] Continuing the previous exercises, prove that if $m = n^3/\alpha$ we have
$$p_n(m) = \frac{m^{n-1}e^{\alpha/4}}{n!\,(n - 1)!}\left(1 - \frac{13\alpha^2}{288n} + \frac{169\alpha^4 + 2016\alpha^3 - 1728\alpha^2 - 41472\alpha}{165888n^2} + O(n^{-3})\right)$$
for fixed $\alpha$ as $n \to \infty$. Find a similar formula for $q_n(m)$, the number of partitions of $m$ into $n$ *distinct* positive parts. Deduce the asymptotic probabilities that the birthday spacings test finds $R$ equal to $0$, $1$, and $2$, to within $O(1/n)$.

▶ **31.** [*M21*] The recurrence $Y_n = (Y_{n-24} + Y_{n-55}) \bmod 2$, which describes the least significant bits of the lagged Fibonacci generator 3.2.2–(7) as well as the second-least significant bits of 3.2.2–($7'$), is known to have period length $2^{55} - 1$; hence every possible nonzero pattern of bits $(Y_n, Y_{n+1}, \dots, Y_{n+54})$ occurs equally often. Nevertheless, prove that if we generate $79$ consecutive random bits $Y_n, \dots, Y_{n+78}$ starting at a random point in the period, the probability is more than $51\%$ that there are more 1s than 0s. If we use such bits to define a “random walk” that moves to the right when the bit is $1$ and to the left when the bit is $0$, we’ll finish to the right of our starting point significantly more than half of the time. [*Hint:* Find the generating function $\sum_{k=0}^{79} \Pr(Y_n + \cdots + Y_{n+78} = k)\,z^k$.]

**32.** [*M20*] True or false: If $X$ and $Y$ are independent, identically distributed random variables with mean $0$, and if they are more likely to be positive than negative, then $X + Y$ is more likely to be positive than negative.

**33.** [*HM32*] Find the asymptotic value of the probability that $k + l$ consecutive bits generated by the recurrence $Y_n = (Y_{n-l} + Y_{n-k}) \bmod 2$ have more 1s than 0s, when $k > 2l$ and the period length of this recurrence is $2^k - 1$, assuming that $k$ is large.

**34.** [*HM29*] Explain how to estimate the mean and variance of the number of two-letter combinations that do not occur consecutively in a random string of length $n$ on an $m$-letter alphabet. Assume that $m$ is large and $n \approx 2m^2$.

▶ **35.** [*HM32*] (J. H. Lindholm, 1968.) Suppose we generate random bits $\langle Y_n \rangle$ using the recurrence
$$Y_n = (a_1 Y_{n-1} + a_2 Y_{n-2} + \cdots + a_k Y_{n-k}) \bmod 2,$$

<!-- [Vol. 2 | Book Page 80 | PDF Page 92] -->

for some choice of $a_1, \dots, a_k$ such that the period length is $2^k - 1$; start with $Y_0 = 1$ and $Y_1 = \cdots = Y_{k-1} = 0$. Let $Z_n = (-1)^{Y_n + 1} = 2Y_n - 1$ be a random sign, and consider the statistic $S_m = Z_n + Z_{n+1} + \cdots + Z_{n+m-1}$, where $n$ is a random point in the period.
- a) Prove that $\text{E}\,S_m = m/N$, where $N = 2^k - 1$.
- b) What is $\text{E}\,S_m^2$? Assume that $m \le N$. *Hint:* See exercise 3.2.2–16.
- c) What would $\text{E}\,S_m$ and $\text{E}\,S_m^2$ be if the $Z$’s were truly random?
- d) Assuming that $m \le N$, prove that $\text{E}\,S_m^3 = m^3/N - 6B(N + 1)/N$, where
$$B = \sum_{0 < i < j < m} \bigl[(Y_{i+1}Y_{i+2}\dots Y_{i+k-1})_2 = (Y_{j+1}Y_{j+2}\dots Y_{j+k-1})_2\bigr](m - j).$$
- e) Evaluate $B$ in the special case considered in exercise 31: $m = 79$ and $Y_n = (Y_{n-24} + Y_{n-55}) \bmod 2$.
