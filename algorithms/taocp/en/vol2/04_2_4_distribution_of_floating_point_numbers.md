<!-- [Vol. 2 | Book Page 253 | PDF Page 265] -->

## 4.2.4. Distribution of Floating Point Numbers

In order to analyze the average behavior of floating point arithmetic algorithms (and in particular to determine their average running time), we need some statistical information that allows us to determine how often various cases arise. The purpose of this section is to discuss the empirical and theoretical properties of the distribution of floating point numbers.

### A. Addition and subtraction routines.

The execution time for a floating point addition or subtraction depends largely on the initial difference of exponents, and also on the number of normalization steps required (to the left or to the right). No way is known to give a good theoretical model that tells what characteristics to expect, but extensive empirical investigations have been made by D. W. Sweeney [*IBM Systems J.* **4** (1965), 31–42].

By means of a special tracing routine, Sweeney ran six "typical" large-scale numerical programs, selected from several different computing laboratories, and examined each floating addition or subtraction operation very carefully. Over 250,000 floating point addition-subtractions were involved in gathering this data. About one out of every ten instructions executed by the tested programs was either $\mathtt{FADD}$ or $\mathtt{FSUB}$.

Subtraction is the same as addition preceded by negating the second operand, so we can give all the statistics as if we were merely doing addition. Sweeney's results can be summarized as follows:

One of the two operands to be added was found to be equal to zero about 9 percent of the time, and this was usually the accumulator ($\mathtt{ACC}$). The other 91 percent of the cases split about equally between operands of the same or of

<!-- [Vol. 2 | Book Page 254 | PDF Page 266] -->

### Table 1
**EMPIRICAL DATA FOR OPERAND ALIGNMENTS BEFORE ADDITION**

| $\lvert e_u - e_v \rvert$ | $b = 2$ | $b = 10$ | $b = 16$ | $b = 64$ |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0.33 | 0.47 | 0.47 | 0.56 |
| 1 | 0.12 | 0.23 | 0.26 | 0.27 |
| 2 | 0.09 | 0.11 | 0.10 | 0.04 |
| 3 | 0.07 | 0.03 | 0.02 | 0.02 |
| 4 | 0.07 | 0.01 | 0.01 | 0.02 |
| 5 | 0.04 | 0.01 | 0.02 | 0.00 |
| over 5 | 0.28 | 0.13 | 0.11 | 0.09 |
| **average** | 3.1 | 0.9 | 0.8 | 0.5 |

### Table 2
**EMPIRICAL DATA FOR NORMALIZATION AFTER ADDITION**

| | $b = 2$ | $b = 10$ | $b = 16$ | $b = 64$ |
|:---|:---:|:---:|:---:|:---:|
| Shift right 1 | 0.20 | 0.07 | 0.06 | 0.03 |
| No shift | 0.59 | 0.80 | 0.82 | 0.87 |
| Shift left 1 | 0.07 | 0.08 | 0.07 | 0.06 |
| Shift left 2 | 0.03 | 0.02 | 0.01 | 0.01 |
| Shift left 3 | 0.02 | 0.00 | 0.01 | 0.00 |
| Shift left 4 | 0.02 | 0.01 | 0.00 | 0.01 |
| Shift left $> 4$ | 0.06 | 0.02 | 0.02 | 0.02 |

opposite signs, and about equally between cases where $\lvert u \rvert \le \lvert v \rvert$ or $\lvert v \rvert \le \lvert u \rvert$. The computed answer was zero about 1.4 percent of the time.

The difference between exponents had a behavior approximately given by the probabilities shown in Table 1, for various radices $b$. (The "over 5" line of that table includes essentially all of the cases when one operand was zero, but the "average" line does not include these cases.)

When $u$ and $v$ have the same sign and are normalized, then $u + v$ either requires one shift to the *right* (for fraction overflow), or no normalization shifts whatever. When $u$ and $v$ have opposite signs, we have zero or more *left* shifts during the normalization. Table 2 gives the observed number of shifts required; the last line of that table includes all cases where the result was zero. The average number of left shifts per normalization was about 0.9 when $b = 2$; about 0.2 when $b = 10$ or $16$; and about 0.1 when $b = 64$.

### B. The fraction parts.

Further analysis of floating point routines can be based on the *statistical distribution of the fraction parts* of randomly chosen normalized floating point numbers. The facts are quite surprising, and there is an interesting theory that accounts for the unusual phenomena that are observed.

For convenience let us assume temporarily that we are dealing with floating *decimal* arithmetic (radix 10); modifications of the following discussion to any other positive integer base $b$ will be very straightforward. Suppose we are given a "random" positive normalized number $(e, f) = 10^e \cdot f$. Since $f$ is normalized, we know that its leading digit is 1, 2, 3, 4, 5, 6, 7, 8, or 9, and we might naturally

<!-- [Vol. 2 | Book Page 255 | PDF Page 267] -->

expect each of these nine possible leading digits to occur about one-ninth of the time. But, in fact, the behavior in practice is quite different. For example, the leading digit tends to be equal to 1 more than 30 percent of the time!

One way to test the assertion just made is to take a table of physical constants (like the speed of light or the acceleration of gravity) from some standard reference. If we look at the *Handbook of Mathematical Functions* (U.S. Dept of Commerce, 1964), for example, we find that 8 of the 28 different physical constants given in Table 2.3, roughly 29 percent, have leading digit equal to 1. The decimal values of $n!$ for $1 \le n \le 100$ include exactly 30 entries beginning with 1; so do the decimal values of $2^n$ and of $F_n$, for $1 \le n \le 100$. We might also try looking at census reports, or a Farmer's Almanack (but not a telephone directory).

In the days before pocket calculators, the pages in well-used tables of logarithms tended to get quite dirty in the front, while the last pages stayed relatively clean and neat. This phenomenon was apparently first mentioned in print by the astronomer Simon Newcomb [*Amer. J. Math.* **4** (1881), 39–40], who gave good grounds for believing that the leading digit $d$ occurs with probability $\log_{10}(1 + 1/d)$. The same distribution was discovered empirically, many years later, by Frank Benford, who reported the results of 20,229 observations taken from different sources [*Proc. Amer. Philosophical Soc.* **78** (1938), 551–572].

In order to account for this leading-digit law, let's take a closer look at the way we write numbers in floating point notation. If we take any positive number $u$, its fraction part is determined by the formula $10f_u = 10^{(\log_{10} u) \bmod 1}$; hence its leading digit is less than $d$ if and only if

$$(\log_{10} u) \bmod 1 < \log_{10} d. \tag{1}$$

Now if we have a "random" positive number $U$, chosen from some reasonable distribution that might occur in nature, we might expect that $(\log_{10} U) \bmod 1$ would be uniformly distributed between zero and one, at least to a very good approximation. (Similarly, we expect $U \bmod 1$, $U^2 \bmod 1$, $\sqrt{U + \pi} \bmod 1$, etc., to be uniformly distributed. We expect a roulette wheel to be unbiased, for essentially the same reason.) Therefore by (1) the leading digit will be 1 with probability $\log_{10} 2 \approx 30.103$ percent; it will be 2 with probability $\log_{10} 3 - \log_{10} 2 \approx 17.609$ percent; and, in general, if $r$ is any real value between 1 and 10, we ought to have $10f_U \le r$ approximately $\log_{10} r$ of the time.

The fact that leading digits tend to be small makes the most obvious techniques of "average error" estimation for floating point calculations invalid. The relative error due to rounding is usually a little more than expected.

Of course, it may justly be said that the heuristic argument above does not prove the stated law. It merely shows us a plausible reason why the leading digits behave the way they do. An interesting approach to the analysis of leading digits has been suggested by R. Hamming: Let $p(r)$ be the probability that $10f_U \le r$, where $1 \le r \le 10$ and $f_U$ is the normalized fraction part of a random normalized floating point number $U$. If we think of random quantities in the real world, we observe that they are measured in terms of arbitrary units; and if we were to change the definition of a meter or a gram, many of the fundamental

<!-- [Vol. 2 | Book Page 256 | PDF Page 268] -->

physical constants would have different values. Suppose then that all of the numbers in the universe are suddenly multiplied by a constant factor $c$; our universe of random floating point quantities should be essentially unchanged by this transformation, so $p(r)$ should not be affected.

Multiplying everything by $c$ has the effect of transforming $(\log_{10} U) \bmod 1$ into $(\log_{10} U + \log_{10} c) \bmod 1$. It is now time to set up formulas that describe the desired behavior; we may assume that $1 \le c \le 10$. By definition,

$$p(r) = \Pr\bigl((\log_{10} U) \bmod 1 \le \log_{10} r\bigr).$$

By our assumption, we should also have

$$\begin{aligned}
p(r) &= \Pr\bigl((\log_{10} U + \log_{10} c) \bmod 1 \le \log_{10} r\bigr) \\
&= \begin{cases}
\Pr\bigl((\log_{10} U \bmod 1) \le \log_{10} r - \log_{10} c \\
\qquad\qquad \text{or } (\log_{10} U \bmod 1) \ge 1 - \log_{10} c\bigr), & \text{if } c \le r; \\[4pt]
\Pr\bigl((\log_{10} U \bmod 1) \le \log_{10} r + 1 - \log_{10} c \\
\qquad\qquad \text{and } (\log_{10} U \bmod 1) \ge 1 - \log_{10} c\bigr), & \text{if } c \ge r;
\end{cases} \\
&= \begin{cases}
p(r/c) + 1 - p(10/c), & \text{if } c \le r; \\
p(10r/c) - p(10/c), & \text{if } c \ge r.
\end{cases}
\end{aligned} \tag{2}$$

Let us now extend the function $p(r)$ to values outside the range $1 \le r \le 10$, by defining $p(10^n r) = p(r) + n$; then if we replace $10/c$ by $d$, the last equation of (2) may be written

$$p(rd) = p(r) + p(d). \tag{3}$$

If our assumption about invariance of the distribution under multiplication by a constant factor is valid, then Eq. (3) must hold for all $r > 0$ and $1 \le d \le 10$. The facts that $p(1) = 0$ and $p(10) = 1$ now imply that

$$1 = p(10) = p\bigl((\sqrt[n]{10})^n\bigr) = p(\sqrt[n]{10}) + p\bigl((\sqrt[n]{10})^{n-1}\bigr) = \dots = np(\sqrt[n]{10});$$

hence we deduce that $p(10^{m/n}) = m/n$ for all positive integers $m$ and $n$. If we now decide to require that $p$ is continuous, we are forced to conclude that $p(r) = \log_{10} r$, and this is the desired law.

Although this argument may be more convincing than the first one, it doesn't really hold up under scrutiny if we stick to conventional notions of probability. The traditional way to make the argument above rigorous is to assume that there is some underlying distribution of numbers $F(u)$ such that a given positive number $U$ is $\le u$ with probability $F(u)$; then the probability of concern to us is

$$p(r) = \sum_m \bigl(F(10^m r) - F(10^m)\bigr), \tag{4}$$

summed over all values $-\infty < m < \infty$. Our assumptions about scale invariance and continuity have led us to conclude that

$$p(r) = \log_{10} r.$$

<!-- [Vol. 2 | Book Page 257 | PDF Page 269] -->

Using the same argument, we could "prove" that

$$\sum_m \bigl(F(b^m r) - F(b^m)\bigr) = \log_b r, \tag{5}$$

for each integer $b \ge 2$, when $1 \le r \le b$. But there *is* no distribution function $F$ that satisfies this equation for all such $b$ and $r$! (See exercise 7.)

One way out of the difficulty is to regard the logarithm law $p(r) = \log_{10} r$ as only a very close *approximation* to the true distribution. The true distribution itself may perhaps be changing as the universe expands, becoming a better and better approximation as time goes on; and if we replace 10 by an arbitrary base $b$, the approximation might be less accurate (at any given time) as $b$ gets larger. Another rather appealing way to resolve the dilemma, by abandoning the traditional idea of a distribution function, has been suggested by R. A. Raimi, *AMM* **76** (1969), 342–348.

The hedging in the last paragraph is probably a very unsatisfactory explanation, and so the following further calculation (which sticks to rigorous mathematics and avoids any intuitive, yet paradoxical, notions of probability) should be welcome. Let us consider the distribution of the leading digits of the *positive integers*, instead of the distribution for some imagined set of real numbers. The investigation of this topic is quite interesting, not only because it sheds some light on the probability distributions of floating point data, but also because it makes a particularly instructive example of how to combine the methods of discrete mathematics with the methods of infinitesimal calculus.

In the following discussion, let $r$ be a fixed real number, $1 \le r \le 10$; we will attempt to make a reasonable definition of $p(r)$, the "probability" that the representation $10^{e_N} \cdot f_N$ of a "random" positive integer $N$ has $10f_N < r$, assuming infinite precision.

To start, let us try to find the probability using a limiting method like the definition of "$\Pr$" in Section 3.5. One nice way to rephrase that definition is to define

$$P_0(n) = \bigl[n = 10^e \cdot f \text{ where } 10f < r\bigr] = \bigl[(\log_{10} n) \bmod 1 < \log_{10} r\bigr]. \tag{6}$$

Now $P_0(1), P_0(2), \dots$ is an infinite sequence of zeros and ones, with ones to represent the cases that contribute to the probability we are seeking. We can try to "average out" this sequence, by defining

$$P_1(n) = \frac{1}{n} \sum_{k=1}^n P_0(k). \tag{7}$$

Thus if we generate a random integer between $1$ and $n$ using the techniques of Chapter 3, and convert it to floating decimal form $(e, f)$, the probability that $10f < r$ is exactly $P_1(n)$. It is natural to let $\lim_{n\to\infty} P_1(n)$ be the "probability" $p(r)$ we are after, and that is just what we did in Definition 3.5A.

But in this case the limit does not exist. For example, let us consider the subsequence

$$P_1(s),\, P_1(10s),\, P_1(100s),\, \dots,\, P_1(10^n s),\, \dots,$$

<!-- [Vol. 2 | Book Page 258 | PDF Page 270] -->

where $s$ is a real number, $1 \le s \le 10$. If $s \le r$, we find that

$$\begin{aligned}
P_1(10^n s) &= \frac{1}{10^n s} \bigl(\lceil r \rceil - 1 + \lceil 10r \rceil - 10 + \dots + \lceil 10^{n-1}r \rceil - 10^{n-1} + \lfloor 10^n s \rfloor + 1 - 10^n\bigr) \\
&= \frac{1}{10^n s} \bigl(r(1 + 10 + \dots + 10^{n-1}) + O(n) + \lfloor 10^n s \rfloor - 1 - 10 - \dots - 10^n\bigr) \\
&= \frac{1}{10^n s} \bigl(\tfrac{1}{9}(10^n r - 10^{n+1}) + \lfloor 10^n s \rfloor + O(n)\bigr).
\end{aligned} \tag{8}$$

As $n \to \infty$, $P_1(10^n s)$ therefore approaches the limiting value $1 + (r - 10)/9s$. The same calculation is valid for the case $s > r$ if we replace $\lfloor 10^n s \rfloor + 1$ by $\lceil 10^n r \rceil$; thus we obtain the limiting value $10(r - 1)/9s$ when $s \ge r$. [See J. Franel, *Naturforschende Gesellschaft, Vierteljahrsschrift* **62** (Zürich: 1917), 286–295.]

In other words, the sequence $\langle P_1(n) \rangle$ has subsequences $\langle P_1(10^n s) \rangle$ whose limit goes from $(r - 1)/9$ up to $10(r - 1)/9r$ and down again to $(r - 1)/9$, as $s$ goes from $1$ to $r$ to $10$. We see that $P_1(n)$ has no limit as $n \to \infty$; and the values of $P_1(n)$ for large $n$ are not particularly good approximations to our conjectured limit $\log_{10} r$ either!

Since $P_1(n)$ doesn't approach a limit, we can try to use the same idea as (7) once again, to "average out" the anomalous behavior. In general, let

$$P_{m+1}(n) = \frac{1}{n} \sum_{k=1}^n P_m(k). \tag{9}$$

Then $P_{m+1}(n)$ will tend to be a more well-behaved sequence than $P_m(n)$. Let us try to confirm this with quantitative calculations; our experience with the special case $m = 0$ indicates that it might be worthwhile to consider the subsequence $P_{m+1}(10^n s)$. The following results can, in fact, be derived:

**Lemma Q.** *For any integer $m \ge 1$ and any real number $\epsilon > 0$, there are functions $Q_m(s)$, $R_m(s)$ and an integer $N_m(\epsilon)$, such that whenever $n > N_m(\epsilon)$ and $1 \le s \le 10$, we have*

$$\bigl\lvert P_m(10^n s) - Q_m(s) - R_m(s)[s > r] \bigr\rvert < \epsilon. \tag{10}$$

*Furthermore the functions $Q_m(s)$ and $R_m(s)$ satisfy the relations*

$$\begin{aligned}
Q_m(s) &= \frac{1}{s} \left(\frac{1}{9} \int_1^{10} Q_{m-1}(t)\, dt + \int_1^s Q_{m-1}(t)\, dt + \frac{1}{9} \int_r^{10} R_{m-1}(t)\, dt\right); \\
R_m(s) &= \frac{1}{s} \int_r^s R_{m-1}(t)\, dt; \\
Q_0(s) &= 1, \qquad R_0(s) = -1.
\end{aligned} \tag{11}$$

*Proof.* Consider the functions $Q_m(s)$ and $R_m(s)$ defined by (11), and let

$$S_m(t) = Q_m(t) + R_m(t)[t > r]. \tag{12}$$

We will prove the lemma by induction on $m$.

<!-- [Vol. 2 | Book Page 259 | PDF Page 271] -->

First note that $Q_1(s) = \bigl(1 + (s - 1) - (10 - r)/9\bigr)/s = 1 + (r - 10)/9s$, and $R_1(s) = (r - s)/s$. From (8) we find that $\lvert P_1(10^n s) - S_1(s) \rvert = O(n)/10^n$; this establishes the lemma when $m = 1$.

Now for $m > 1$, we have

$$P_m(10^n s) = \frac{1}{s} \Biggl(\sum_{0 \le j < n} \frac{1}{10^{n-j}} \sum_{10^j \le k < 10^{j+1}} \frac{1}{10^j} P_{m-1}(k) + \sum_{10^n \le k \le 10^n s} \frac{1}{10^n} P_{m-1}(k)\Biggr),$$

and we want to approximate this quantity. By induction, the difference

$$\Biggl\lvert \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} P_{m-1}(k) - \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} S_{m-1}\left(\frac{k}{10^j}\right) \Biggr\rvert \tag{13}$$

is less than $q\epsilon$ when $1 \le q \le 10$ and $j > N_{m-1}(\epsilon)$. Since $S_{m-1}(t)$ is continuous, it is a Riemann-integrable function; and the difference

$$\Biggl\lvert \sum_{10^j \le k \le 10^j q} \frac{1}{10^j} S_{m-1}\left(\frac{k}{10^j}\right) - \int_1^q S_{m-1}(t)\, dt \Biggr\rvert \tag{14}$$

is less than $\epsilon$ for all $j$ greater than some number $N$, independent of $q$, by the definition of integration. We may choose $N$ to be $> N_{m-1}(\epsilon)$. Therefore for $n > N$, the difference

$$\Biggl\lvert P_m(10^n s) - \frac{1}{s} \Biggl(\sum_{0 \le j < n} \frac{1}{10^{n-j}} \int_1^{10} S_{m-1}(t)\, dt + \int_1^s S_{m-1}(t)\, dt\Biggr) \Biggr\rvert \tag{15}$$

is bounded by $\sum_{j=0}^N (M / 10^{n-j}) + \sum_{N < j < n} (11\epsilon / 10^{n-j}) + 11\epsilon$, if $M$ is an upper bound for $(13) + (14)$ that is valid for all positive integers $j$. Finally, the sum $\sum_{0 \le j < n} (1 / 10^{n-j})$, which appears in (15), is equal to $(1 - 1/10^n)/9$; so

$$\Biggl\lvert P_m(10^n s) - \frac{1}{s} \left(\frac{1}{9} \int_1^{10} S_{m-1}(t)\, dt + \int_1^s S_{m-1}(t)\, dt\right) \Biggr\rvert$$

can be made smaller than, say, $20\epsilon$, if $n$ is taken large enough. Comparing this with (10) and (11) completes the proof. $\blacksquare$

The gist of Lemma Q is that we have the limiting relationship

$$\lim_{n\to\infty} P_m(10^n s) = S_m(s). \tag{16}$$

Also, since $S_m(s)$ is not constant as $s$ varies, the limit

$$\lim_{n\to\infty} P_m(n)$$

(which would be our desired "probability") does not exist for any $m$. The situation is shown in Fig. 5, which shows the values of $S_m(s)$ when $m$ is small and $r = 2$.

<!-- [Vol. 2 | Book Page 260 | PDF Page 272] -->

![Fig. 5. The probability that the leading digit is 1.](../../assets/vol2/fig5_leading_digit_prob.png)

Even though $S_m(s)$ is not a constant, so that we do not have a definite limit for $P_m(n)$, notice that already for $m = 3$ in Fig. 5 the value of $S_m(s)$ stays very close to $\log_{10} 2 \approx 0.30103$. Therefore we have good reason to suspect that $S_m(s)$ is very close to $\log_{10} r$ for all large $m$, and, in fact, that the sequence of functions $\langle S_m(s) \rangle$ converges uniformly to the constant function $\log_{10} r$.

It is interesting to prove this conjecture by explicitly calculating $Q_m(s)$ and $R_m(s)$ for all $m$, as in the proof of the following theorem:

**Theorem F.** *Let $S_m(s)$ be the limit defined in* (16). *For all $\epsilon > 0$, there exists a number $N(\epsilon)$ such that*

$$\bigl\lvert S_m(s) - \log_{10} r \bigr\rvert < \epsilon, \qquad \text{for } 1 \le s \le 10, \tag{17}$$

*whenever $m > N(\epsilon)$.*

*Proof.* In view of Lemma Q, we can prove this result if we can show that there is a number $M$ depending on $\epsilon$ such that, for $1 \le s \le 10$ and for all $m > M$, we have

$$\bigl\lvert Q_m(s) - \log_{10} r \bigr\rvert < \epsilon \qquad \text{and} \qquad \bigl\lvert R_m(s) \bigr\rvert < \epsilon. \tag{18}$$

It is not difficult to solve the recurrence formula (11) for $R_m$: We have $R_0(s) = -1$, $R_1(s) = -1 + r/s$, $R_2(s) = -1 + (r/s)\bigl(1 + \ln(s/r)\bigr)$, and in general

$$R_m(s) = -1 + \frac{r}{s} \left(1 + \frac{1}{1!} \ln\frac{s}{r} + \dots + \frac{1}{(m - 1)!} \left(\ln\frac{s}{r}\right)^{m-1}\right). \tag{19}$$

For the stated range of $s$, this converges uniformly to $-1 + (r/s)\exp\bigl(\ln(s/r)\bigr) = 0$.

The recurrence (11) for $Q_m$ takes the form

$$Q_m(s) = \frac{1}{s} \left(c_m + 1 + \int_1^s Q_{m-1}(t)\, dt\right), \tag{20}$$

where

$$c_m = \frac{1}{9} \left(\int_1^{10} Q_{m-1}(t)\, dt + \int_r^{10} R_{m-1}(t)\, dt\right) - 1. \tag{21}$$

<!-- [Vol. 2 | Book Page 261 | PDF Page 273] -->

And the solution to recurrence (20) is easily found by trying out the first few cases and guessing at a formula that can be proved by induction; we find that

$$Q_m(s) = 1 + \frac{1}{s} \left(c_m + \frac{1}{1!} c_{m-1} \ln s + \dots + \frac{1}{(m - 1)!} c_1 (\ln s)^{m-1}\right). \tag{22}$$

It remains for us to calculate the coefficients $c_m$, which by (19), (21), and (22) satisfy the relations

$$\begin{aligned}
c_1 &= (r - 10)/9; \\
c_{m+1} &= \frac{1}{9} \Biggl(c_m \ln 10 + \frac{1}{2!} c_{m-1} (\ln 10)^2 + \dots + \frac{1}{m!} c_1 (\ln 10)^m \\
&\qquad\qquad + r\left(1 + \frac{1}{1!} \ln\frac{10}{r} + \dots + \frac{1}{m!} \left(\ln\frac{10}{r}\right)^m\right) - 10\Biggr).
\end{aligned} \tag{23}$$

This sequence appears at first to be very complicated, but actually we can analyze it without difficulty with the help of generating functions. Let

$$C(z) = c_1 z + c_2 z^2 + c_3 z^3 + \dots;$$

then since $10^z = 1 + z\ln 10 + (1/2!)(z\ln 10)^2 + \dots$, we deduce that

$$\begin{aligned}
c_{m+1} &= \frac{1}{10} c_{m+1} + \frac{9}{10} c_{m+1} \\
&= \frac{1}{10} \left(c_{m+1} + c_m \ln 10 + \dots + \frac{1}{m!} c_1 (\ln 10)^m\right) + \frac{r}{10} \left(1 + \dots + \frac{1}{m!} \left(\ln\frac{10}{r}\right)^m\right) - 1
\end{aligned}$$

is the coefficient of $z^{m+1}$ in the function

$$\frac{1}{10} C(z) 10^z + \frac{r}{10} \left(\frac{10}{r}\right)^z \left(\frac{z}{1 - z}\right) - \frac{z}{1 - z}. \tag{24}$$

This condition holds for all values of $m$, so (24) must equal $C(z)$, and we obtain the explicit formula

$$C(z) = \frac{-z}{1 - z} \left(\frac{(10/r)^{z-1} - 1}{10^{z-1} - 1}\right). \tag{25}$$

We want to study asymptotic properties of the coefficients of $C(z)$, to complete our analysis. The large parenthesized factor in (25) approaches $\ln(10/r) / \ln 10 = 1 - \log_{10} r$ as $z \to 1$, so we see that

$$C(z) + \frac{1 - \log_{10} r}{1 - z} = R(z) \tag{26}$$

is an analytic function of the complex variable $z$ in the circle

$$\lvert z \rvert < \left\lvert 1 + \frac{2\pi i}{\ln 10} \right\rvert.$$

<!-- [Vol. 2 | Book Page 262 | PDF Page 274] -->

In particular, $R(z)$ converges for $z = 1$, so its coefficients approach zero. This proves that the coefficients of $C(z)$ behave like those of $(\log_{10} r - 1)/(1 - z)$, that is,

$$\lim_{m\to\infty} c_m = \log_{10} r - 1.$$

Finally, we may combine this with (22), to show that $Q_m(s)$ approaches

$$1 + \frac{\log_{10} r - 1}{s} \left(1 + \ln s + \frac{1}{2!} (\ln s)^2 + \dots\right) = \log_{10} r$$

uniformly for $1 \le s \le 10$. $\blacksquare$

Therefore we have established the logarithmic law for integers by direct calculation, at the same time seeing that it is an extremely good approximation to the average behavior although it is never precisely achieved.

The proofs of Lemma Q and Theorem F given above are slight simplifications and amplifications of methods due to B. J. Flehinger, *AMM* **73** (1966), 1056–1061. Many authors have written about the distribution of initial digits, showing that the logarithmic law is a good approximation for many underlying distributions; see the surveys by Ralph A. Raimi, *AMM* **83** (1976), 521–538, and Peter Schatte, *J. Information Processing and Cybernetics* **24** (1988), 443–455, for a comprehensive review of the literature.

Exercise 17 discusses an approach to the definition of probability under which the logarithmic law holds exactly, over the integers. Furthermore, exercise 18 demonstrates that *any* reasonable definition of probability over the integers must lead to the logarithmic law, if it assigns a value to the probability of leading digits.

Floating point computations operate primarily on noninteger numbers, of course; we have studied integers because of their familiarity and their simplicity. When arbitrary real numbers are considered, theoretical results are more difficult to obtain, but evidence is accumulating that the same statistics apply, in the sense that repeated calculations with real numbers will nearly always tend to yield better and better approximations to a logarithmic distribution of fraction parts. For example, Peter Schatte [*Zeitschrift für angewandte Math. und Mechanik* **53** (1973), 553–565] showed that, under mild restrictions, the products of independent, identically distributed random real variables approach the logarithmic distribution. The sums of such variables do too, but only in the sense of repeated averaging. Similar results have been obtained by J. L. Barlow and E. H. Bareiss, *Computing* **34** (1985), 325–347.

## EXERCISES

**1.** [*13*] Given that $u$ and $v$ are nonzero floating decimal numbers *with the same sign*, what is the approximate probability that fraction overflow occurs during the calculation of $u \oplus v$, according to Tables 1 and 2?

**2.** [*42*] Make further tests of floating point addition and subtraction, to confirm or improve on the accuracy of Tables 1 and 2.

<!-- [Vol. 2 | Book Page 263 | PDF Page 275] -->

**3.** [*15*] What is the probability that the two leading digits of a floating decimal number are "23", according to the logarithmic law?

**4.** [*M18*] The text points out that the front pages of a well-used table of logarithms get dirtier than the back pages do. What if we had an *antilogarithm* table instead, namely a table that tells us the value of $x$ when $\log_{10} x$ is given; which pages of such a table would be the dirtiest?

► **5.** [*M20*] Let $U$ be a random real number that is uniformly distributed in the interval $0 < U < 1$. What is the distribution of the leading digits of $U$?

**6.** [*23*] If we have binary computer words containing $n + 1$ bits, we might use $p$ bits for the fraction part of floating binary numbers, one bit for the sign, and $n - p$ bits for the exponent. This means that the range of values representable, namely the ratio of the largest positive normalized value to the smallest, is essentially $2^{2^{n-p}}$. The same computer word could be used to represent floating *hexadecimal* numbers, that is, floating point numbers with radix 16, with $p + 2$ bits for the fraction part ($(p + 2)/4$ hexadecimal digits) and $n - p - 2$ bits for the exponent; then the range of values would be $16^{2^{n-p-2}} = 2^{2^{n-p}}$, the same as before, and with more bits in the fraction part. This may sound as if we are getting something for nothing, but the normalization condition for base 16 is weaker in that there may be up to three leading zero bits in the fraction part; thus not all of the $p + 2$ bits are "significant."

On the basis of the logarithmic law, what are the probabilities that the fraction part of a positive normalized radix 16 floating point number has exactly 0, 1, 2, and 3 leading zero bits? Discuss the desirability of hexadecimal versus binary.

**7.** [*HM28*] Prove that there is no distribution function $F(u)$ that satisfies (5) for each integer $b \ge 2$, and for all real values $r$ in the range $1 \le r \le b$.

**8.** [*HM23*] Does (10) hold when $m = 0$ for suitable $N_0(\epsilon)$?

**9.** [*HM25*] (P. Diaconis.) Let $P_1(n), P_2(n), \dots$ be any sequence of functions defined by repeatedly averaging a given function $P_0(n)$ according to Eq. (9). Prove that $\lim_{m\to\infty} P_m(n) = P_0(1)$ for all fixed $n$.

► **10.** [*HM28*] The text shows that $c_m = \log_{10} r - 1 + \epsilon_m$, where $\epsilon_m$ approaches zero as $m \to \infty$. Obtain the next term in the asymptotic expansion of $c_m$.

**11.** [*M15*] Given that $U$ is a random variable distributed according to the logarithmic law, prove that $1/U$ is also.

**12.** [*HM25*] (R. W. Hamming.) The purpose of this exercise is to show that the result of floating point multiplication tends to obey the logarithmic law more perfectly than the operands do. Let $U$ and $V$ be random, normalized, positive floating point numbers, whose fraction parts are independently distributed with the respective density functions $f(x)$ and $g(x)$. Thus, $f_u \le r$ and $f_v \le s$ with probability $\int_{1/b}^r \int_{1/b}^s f(x)g(y)\, dy\, dx$, for $1/b \le r, s \le 1$. Let $h(x)$ be the density function of the fraction part of $U \times V$ (unrounded). Define the *abnormality* $A(f)$ of a density function $f$ to be the maximum relative error,

$$A(f) = \max_{1/b \le x \le 1} \left\lvert \frac{f(x) - l(x)}{l(x)} \right\rvert,$$

where $l(x) = 1/(x\ln b)$ is the density of the logarithmic distribution.

Prove that $A(h) \le \min\bigl(A(f), A(g)\bigr)$. (In particular, if either factor has logarithmic distribution the product does also.)

<!-- [Vol. 2 | Book Page 264 | PDF Page 276] -->

► **13.** [*M20*] The floating point multiplication routine, Algorithm 4.2.1M, requires zero or one left shifts during normalization, depending on whether $f_u f_v \ge 1/b$ or not. Assuming that the input operands are independently distributed according to the logarithmic law, what is the probability that no left shift is needed for normalization of the result?

► **14.** [*HM30*] Let $U$ and $V$ be random, normalized, positive floating point numbers whose fraction parts are independently distributed according to the logarithmic law, and let $p_k$ be the probability that the difference in their exponents is $k$. Assuming that the distribution of the exponents is independent of the fraction parts, give an equation for the probability that "fraction overflow" occurs during the floating point addition of $U \oplus V$, in terms of the base $b$ and the quantities $p_0, p_1, p_2, \dots$. Compare this result with exercise 1. (Ignore rounding.)

**15.** [*HM28*] Let $U, V, p_0, p_1, \dots$ be as in exercise 14, and assume that radix 10 arithmetic is being used. Show that regardless of the values of $p_0, p_1, p_2, \dots$, the sum $U \oplus V$ will *not* obey the logarithmic law exactly, and in fact the probability that $U \oplus V$ has leading digit 1 is always strictly *less* than $\log_{10} 2$.

**16.** [*HM28*] (P. Diaconis.) Let $P_0(n)$ be 0 or 1 for each $n$, and define "probabilities" $P_{m+1}(n)$ by repeated averaging, as in (9). Show that if $\lim_{n\to\infty} P_1(n)$ does not exist, neither does $\lim_{n\to\infty} P_m(n)$ for any $m$. [*Hint:* Prove that $a_n \to 0$ whenever we have $(a_1 + \dots + a_n)/n \to 0$ and $a_{n+1} \le a_n + M/n$, for some fixed constant $M > 0$.]

► **17.** [*HM25*] (M. Tsuji.) Another way to define the value of $\Pr(S(n))$ is to evaluate the quantity $\lim_{n\to\infty} \bigl(H_n^{-1} \sum_{k=1}^n [S(k)]/k\bigr)$; it can be shown that this *harmonic probability* exists and is equal to $\Pr(S(n))$, whenever the latter exists according to Definition 3.5A. Prove that the harmonic probability of the statement "$(\log_{10} n) \bmod 1 < r$" exists and equals $r$. (Thus, initial digits of integers satisfy the logarithmic law *exactly* in this sense.)

► **18.** [*HM30*] Let $P(S)$ be any real-valued function defined on sets $S$ of positive integers, but not necessarily on all such sets, satisfying the following rather weak axioms:
- i) If $P(S)$ and $P(T)$ are defined and $S \cap T = \emptyset$, then $P(S \cup T) = P(S) + P(T)$.
- ii) If $P(S)$ is defined, then $P(S + 1) = P(S)$, where $S + 1 = \{n + 1 \mid n \in S\}$.
- iii) If $P(S)$ is defined, then $P(2S) = \frac{1}{2}P(S)$, where $2S = \{2n \mid n \in S\}$.
- iv) If $S$ is the set of *all* positive integers, then $P(S) = 1$.
- v) If $P(S)$ is defined, then $P(S) \ge 0$.

Assume furthermore that $P(L_a)$ is defined for all positive integers $a$, where $L_a$ is the set of all integers whose decimal representation begins with $a$:

$$L_a = \{n \mid 10^m a \le n < 10^m(a + 1) \text{ for some integer } m\}.$$

(In this definition, $m$ may be negative; for example, 1 is an element of $L_{10}$, but not of $L_{11}$.) Prove that $P(L_a) = \log_{10}(1 + 1/a)$ for all integers $a \ge 1$.

**19.** [*HM25*] (R. L. Duncan.) Prove that the leading digits of Fibonacci numbers obey the logarithmic law of fraction parts: $\Pr(10f_{F_n} < r) = \log_{10} r$.

**20.** [*HM40*] Sharpen (16) by finding the asymptotic behavior of $P_m(10^n s) - S_m(s)$ as $n \to \infty$.
