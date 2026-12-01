<!-- [Vol. 1 | Book Page 96 | PDF Page 112] -->

### 1.2.10. Analysis of an Algorithm

Let us now apply some of the techniques of the preceding sections to the study of a typical algorithm.

**Algorithm M** (*Find the maximum*). Given $n$ elements $X[1], X[2], \dots, X[n]$, we will find $m$ and $j$ such that $m = X[j] = \max_{1 \le i \le n} X[i]$, where $j$ is the largest index that satisfies this relation.

- **M1.** [Initialize.] Set $j \leftarrow n$, $k \leftarrow n - 1$, $m \leftarrow X[n]$. (During this algorithm we will have $m = X[j] = \max_{k < i \le n} X[i]$.)
- **M2.** [All tested?] If $k = 0$, the algorithm terminates.
- **M3.** [Compare.] If $X[k] \le m$, go to M5.
- **M4.** [Change $m$.] Set $j \leftarrow k$, $m \leftarrow X[k]$. (This value of $m$ is a new current maximum.)
- **M5.** [Decrease $k$.] Decrease $k$ by one and return to M2. $\blacksquare$

This rather obvious algorithm may seem so trivial that we shouldn't bother to analyze it in detail; but it actually makes a good demonstration of the way in which more complicated algorithms may be studied. Analysis of algorithms is quite important in computer programming, because there are usually several algorithms available for a particular application and we would like to know which is best.

<!-- [Vol. 1 | Book Page 97 | PDF Page 113] -->

![Fig. 9. Algorithm M. Labels on the arrows indicate the number of times each path is taken. Note that "Kirchhoff's first law" must be satisfied: The amount of flow into each node must equal the amount of flow going out.](../../assets/vol1/fig_01_09_algorithm_m.png)

Algorithm M requires a fixed amount of storage, so we will analyze only the time required to perform it. To do this, we will count the number of times each step is executed (see Fig. 9):

$$\begin{array}{cc}
\text{Step number} & \text{Number of times} \\
\text{M1} & 1 \\
\text{M2} & n \\
\text{M3} & n - 1 \\
\text{M4} & A \\
\text{M5} & n - 1
\end{array}$$

Knowing the number of times each step is executed gives us the information necessary to determine the running time on a particular computer.

In the table above we know everything except the quantity $A$, which is the number of times we must change the value of the current maximum. To complete the analysis, we shall study this interesting quantity $A$.

The analysis usually consists of finding the *minimum* value of $A$ (for optimistic people), the *maximum* value of $A$ (for pessimistic people), the *average* value of $A$ (for probabilistic people), and the *standard deviation* of $A$ (a quantitative indication of how close to the average we may expect the value to be).

The *minimum* value of $A$ is zero; this happens if

$$X[n] = \max_{1 \le k \le n} X[k].$$

The *maximum* value is $n - 1$; this happens in case

$$X[1] > X[2] > \dots > X[n].$$

Thus the average value lies between $0$ and $n - 1$. Is it $\frac{1}{2}n$? Is it $\sqrt{n}$? To answer this question we need to define what we mean by the average; and to define the average properly, we must make some assumptions about the characteristics of the input data $X[1], X[2], \dots, X[n]$. *We will assume that the $X[k]$ are distinct values, and that each of the $n!$ permutations of these values is equally likely.* (This is a reasonable assumption to make in most situations, but the analysis can be carried out under other assumptions, as shown in the exercises at the end of this section.)

<!-- [Vol. 1 | Book Page 98 | PDF Page 114] -->

The performance of Algorithm M does not depend on the precise values of the $X[k]$; only the relative order is involved. For example, if $n = 3$ we are assuming that each of the following six possibilities is equally probable:

$$\begin{array}{cc@{\qquad\qquad}cc}
\text{Situation} & \text{Value of } A & \text{Situation} & \text{Value of } A \\[2pt]
X[1] < X[2] < X[3] & 0 & X[2] < X[3] < X[1] & 1 \\
X[1] < X[3] < X[2] & 1 & X[3] < X[1] < X[2] & 1 \\
X[2] < X[1] < X[3] & 0 & X[3] < X[2] < X[1] & 2
\end{array}$$

The average value of $A$ when $n = 3$ comes to $(0 + 1 + 0 + 1 + 1 + 2)/6 = 5/6$.

It is clear that we may take $X[1], X[2], \dots, X[n]$ to be the numbers $1, 2, \dots, n$ in some order; under our assumption we regard each of the $n!$ permutations as equally likely. The *probability* that $A$ has the value $k$ will be

$$p_{nk} = (\text{number of permutations of } n \text{ objects for which } A = k)/n!. \tag{1}$$

For example, from our table above, $p_{30} = \frac{1}{3}$, $p_{31} = \frac{1}{2}$, $p_{32} = \frac{1}{6}$.

The *average* ("mean" or "expected") value is defined, as usual, to be

$$A_n = \sum_k k p_{nk}. \tag{2}$$

The *variance* $V_n$ is defined to be the average value of $(A - A_n)^2$; we have therefore

$$\begin{aligned}
V_n = \sum_k (k - A_n)^2 p_{nk} &= \sum_k k^2 p_{nk} - 2A_n \sum_k k p_{nk} + A_n^2 \sum_k p_{nk} \\
&= \sum_k k^2 p_{nk} - 2A_n A_n + A_n^2 = \sum_k k^2 p_{nk} - A_n^2.
\end{aligned} \tag{3}$$

Finally, the *standard deviation* $\sigma_n$ is defined to be $\sqrt{V_n}$.

The significance of $\sigma_n$ can perhaps best be understood by noting that, for all $r \ge 1$, the probability that $A$ fails to lie within $r\sigma_n$ of its average value is less than $1/r^2$. For example, $|A - A_n| > 2\sigma_n$ with probability $< 1/4$. (*Proof:* Let $p$ be the stated probability. Then if $p > 0$, the average value of $(A - A_n)^2$ is more than $p \cdot (r\sigma_n)^2 + (1 - p) \cdot 0$; that is, $V_n > pr^2 V_n$.) This is usually called *Chebyshev's inequality*, although it was actually discovered first by J. Bienaymé [*Comptes Rendus Acad. Sci.* Paris **37** (1853), 320–321].

We can determine the behavior of $A$ by determining the probabilities $p_{nk}$. It is not hard to do this inductively: By Eq. $(1)$ we want to count the number of permutations on $n$ elements that have $A = k$. Let this number be $P_{nk} = n!\,p_{nk}$.

Consider the permutations $x_1 x_2 \dots x_n$ on $\{1, 2, \dots, n\}$, as in Section 1.2.5. If $x_1 = n$, the value of $A$ is *one higher* than the value obtained on $x_2 \dots x_n$; if $x_1 \ne n$, the value of $A$ is *exactly the same* as its value on $x_2 \dots x_n$. Therefore we find that $P_{nk} = P_{(n-1)(k-1)} + (n - 1)P_{(n-1)k}$, or equivalently

$$p_{nk} = \frac{1}{n} p_{(n-1)(k-1)} + \frac{n - 1}{n} p_{(n-1)k}. \tag{4}$$

<!-- [Vol. 1 | Book Page 99 | PDF Page 115] -->

![Fig. 10. Probability distribution for step M4, when n = 12. The mean is 58301/27720, or approximately 2.10. The variance is approximately 1.54.](../../assets/vol1/fig_01_10_prob_dist_step_m4.png)

This equation will determine $p_{nk}$ if we provide the initial conditions

$$p_{1k} = \delta_{0k}; \qquad p_{nk} = 0 \quad\text{if } k < 0. \tag{5}$$

We can now get information about the quantities $p_{nk}$ by using generating functions. Let

$$G_n(z) = p_{n0} + p_{n1}z + \dots = \sum_k p_{nk} z^k. \tag{6}$$

We know that $A \le n - 1$, so $p_{nk} = 0$ for large values of $k$; thus $G_n(z)$ is actually a polynomial, even though an infinite sum has been specified for convenience.

From Eq. $(5)$ we have $G_1(z) = 1$; and from Eq. $(4)$ we have

$$G_n(z) = \frac{z}{n} G_{n-1}(z) + \frac{n - 1}{n} G_{n-1}(z) = \frac{z + n - 1}{n} G_{n-1}(z). \tag{7}$$

(The reader should study the relation between Eqs. $(4)$ and $(7)$ carefully.) We can now see that

$$\begin{aligned}
G_n(z) = \frac{z + n - 1}{n} G_{n-1}(z) &= \frac{z + n - 1}{n} \frac{z + n - 2}{n - 1} G_{n-2}(z) = \dots \\
&= \frac{1}{n!} (z + n - 1)(z + n - 2)\dots(z + 1) \\
&= \frac{1}{z + n} \binom{z + n}{n}.
\end{aligned} \tag{8}$$

So $G_n(z)$ is essentially a binomial coefficient!

This function appears in the previous section, Eq. 1.2.9–$(27)$, where we have

$$G_n(z) = \frac{1}{n!} \sum_k \left[\begin{matrix} n \\ k \end{matrix}\right] z^{k-1}.$$

Therefore $p_{nk}$ can be expressed in terms of Stirling numbers:

$$p_{nk} = \left[\begin{matrix} n \\ k + 1 \end{matrix}\right] \Big/ n!. \tag{9}$$

Figure 10 shows the approximate sizes of $p_{nk}$ when $n = 12$.

<!-- [Vol. 1 | Book Page 100 | PDF Page 116] -->

Now all we must do is plug this value of $p_{nk}$ into Eqs. $(2)$ and $(3)$ and we have the desired average value. But this is easier said than done. It is, in fact, unusual to be able to determine the probabilities $p_{nk}$ explicitly; in most problems we will know the generating function $G_n(z)$, but we will not have any special knowledge about the actual probabilities. The important fact is that *we can determine the mean and variance easily from the generating function itself*.

To see this, let's suppose that we have a generating function whose coefficients represent probabilities:

$$G(z) = p_0 + p_1 z + p_2 z^2 + \dots.$$

Here $p_k$ is the probability that some event has a value $k$. We wish to calculate the quantities

$$\operatorname{mean}(G) = \sum_k k p_k, \qquad \operatorname{var}(G) = \sum_k k^2 p_k - \bigl(\operatorname{mean}(G)\bigr)^2. \tag{10}$$

Using differentiation, it is not hard to discover how to do this. Note that

$$G(1) = 1, \tag{11}$$

since $G(1) = p_0 + p_1 + p_2 + \dots$ is the sum of all possible probabilities. Similarly, since $G'(z) = \sum_k k p_k z^{k-1}$, we have

$$\operatorname{mean}(G) = \sum_k k p_k = G'(1). \tag{12}$$

Finally, we apply differentiation again and we obtain (see exercise 2)

$$\operatorname{var}(G) = G''(1) + G'(1) - G'(1)^2. \tag{13}$$

Equations $(12)$ and $(13)$ give the desired expressions of the mean and variance in terms of the generating function.

In our case, we wish to calculate $G'_n(1) = A_n$. From Eq. $(7)$ we have

$$\begin{aligned}
G'_n(z) &= \frac{1}{n} G_{n-1}(z) + \frac{z + n - 1}{n} G'_{n-1}(z); \\
G'_n(1) &= \frac{1}{n} + G'_{n-1}(1).
\end{aligned}$$

From the initial condition $G'_1(1) = 0$, we find therefore

$$A_n = G'_n(1) = H_n - 1. \tag{14}$$

This is the desired average number of times step M4 is executed; it is approximately $\ln n$ when $n$ is large. [*Note:* The $r$th moment of $A + 1$, namely the quantity $\sum_k (k + 1)^r p_{nk}$, is $[z^n]\,(1 - z)^{-1} \sum_k \left\{\begin{matrix} r \\ k \end{matrix}\right\} \bigl(\ln \frac{1}{1-z}\bigr)^k$, and it has the approximate value $(\ln n)^r$; see P. B. M. Roes *CACM* **9** (1966), 342. The distribution of $A$ was first studied by F. G. Foster and A. Stuart, *J. Roy. Stat. Soc.* **B16** (1954), 1–22.]

We can proceed similarly to calculate the variance $V_n$. Before doing this, let us state an important simplification:

<!-- [Vol. 1 | Book Page 101 | PDF Page 117] -->

**Theorem A.** *Let $G$ and $H$ be two generating functions with $G(1) = H(1) = 1$. If the quantities $\operatorname{mean}(G)$ and $\operatorname{var}(G)$ are defined by Eqs. $(12)$ and $(13)$, we have*

$$\operatorname{mean}(GH) = \operatorname{mean}(G) + \operatorname{mean}(H); \qquad \operatorname{var}(GH) = \operatorname{var}(G) + \operatorname{var}(H). \tag{15}$$

We will prove this theorem later. It tells us that the mean and variance of a product of generating functions may be reduced to a sum. $\blacksquare$

Letting $Q_n(z) = (z + n - 1)/n$, we have $Q'_n(1) = 1/n$, $Q''_n(1) = 0$; hence

$$\operatorname{mean}(Q_n) = \frac{1}{n}, \qquad \operatorname{var}(Q_n) = \frac{1}{n} - \frac{1}{n^2}.$$

Finally, since $G_n(z) = \prod_{k=2}^n Q_k(z)$, it follows that

$$\begin{aligned}
\operatorname{mean}(G_n) &= \sum_{k=2}^n \operatorname{mean}(Q_k) = \sum_{k=2}^n \frac{1}{k} = H_n - 1 \\[4pt]
\operatorname{var}(G_n) &= \sum_{k=2}^n \operatorname{var}(Q_k) = \sum_{k=1}^n \left(\frac{1}{k} - \frac{1}{k^2}\right) = H_n - H_n^{(2)}.
\end{aligned}$$

Summing up, we have found the desired statistics related to quantity $A$:

$$A = \left(\text{min } 0, \quad \text{ave } H_n - 1, \quad \text{max } n - 1, \quad \text{dev } \sqrt{H_n - H_n^{(2)}}\right). \tag{16}$$

The notation used in Eq. $(16)$ will be used to describe the statistical characteristics of other probabilistic quantities throughout this book.

We have completed the analysis of Algorithm M; the new feature that has appeared in this analysis is the introduction of probability theory. Elementary probability theory is sufficient for most of the applications in this book: The simple counting techniques and the definitions of mean, variance, and standard deviation already given will answer most of the questions we want to ask. More complicated algorithms will help us develop an ability to reason fluently about probabilities.

Let us consider some simple probability problems, to get a little more practice using these methods. In all probability the first question that comes to mind is a coin-tossing problem: Suppose we flip a coin $n$ times and there is a probability $p$ that heads turns up after any particular toss; what is the average number of heads that will occur? What is the standard deviation?

We will consider our coin to be biased; that is, we will not assume that $p = \frac{1}{2}$. This makes the problem more interesting, and, furthermore, every real coin is biased (or we could not tell one side from the other).

Proceeding as before, we let $p_{nk}$ be the probability that $k$ heads will occur, and let $G_n(z)$ be the corresponding generating function. We have clearly

$$p_{nk} = p\,p_{(n-1)(k-1)} + q\,p_{(n-1)k}, \tag{17}$$

where $q = 1 - p$ is the probability that tails turns up. As before, we argue from Eq. $(17)$ that $G_n(z) = (q + pz)G_{n-1}(z)$; and from the obvious initial condition

<!-- [Vol. 1 | Book Page 102 | PDF Page 118] -->

$G_1(z) = q + pz$ we have

$$G_n(z) = (q + pz)^n. \tag{18}$$

Hence, by Theorem A,

$$\begin{aligned}
\operatorname{mean}(G_n) &= n\operatorname{mean}(G_1) = pn; \\
\operatorname{var}(G_n) &= n\operatorname{var}(G_1) = (p - p^2)n = pqn.
\end{aligned}$$

For the number of heads, we have therefore

$$\left(\text{min } 0, \quad \text{ave } pn, \quad \text{max } n, \quad \text{dev } \sqrt{pqn}\right). \tag{19}$$

Figure 11 shows the values of $p_{nk}$ when $p = \frac{3}{5}$, $n = 12$. When the standard deviation is proportional to $\sqrt{n}$ and the difference between maximum and minimum is proportional to $n$, we may consider the situation "stable" about the average.

![Fig. 11. Probability distribution for coin-tossing: 12 independent tosses with a chance of success equal to 3/5 at each toss.](../../assets/vol1/fig_01_11_prob_dist_coin_tossing.png)

Let us work one more simple problem. Suppose that in some process there is *equal* probability of obtaining the values $1, 2, \dots, n$. The generating function for this situation is

$$G(z) = \frac{1}{n}z + \frac{1}{n}z^2 + \dots + \frac{1}{n}z^n = \frac{1}{n}\frac{z^{n+1} - z}{z - 1}. \tag{20}$$

We find after some rather laborious calculation that

$$\begin{aligned}
G'(z) &= \frac{nz^{n+1} - (n + 1)z^n + 1}{n(z - 1)^2}; \\
G''(z) &= \frac{n(n - 1)z^{n+1} - 2(n + 1)(n - 1)z^n + n(n + 1)z^{n-1} - 2}{n(z - 1)^3}.
\end{aligned}$$

Now to calculate the mean and variance, we need to know $G'(1)$ and $G''(1)$; but the form in which we have expressed these equations reduces to $0/0$ when we substitute $z = 1$. This makes it necessary to find the limit as $z$ approaches unity, and that is a nontrivial task.

Fortunately there is a much simpler way to proceed. By Taylor's theorem we have

$$G(1 + z) = G(1) + G'(1)z + \frac{G''(1)}{2!}z^2 + \dots; \tag{21}$$

<!-- [Vol. 1 | Book Page 103 | PDF Page 119] -->

therefore we merely have to replace $z$ by $z + 1$ in $(20)$ and read off the coefficients:

$$G(1 + z) = \frac{1}{n}\frac{(1 + z)^{n+1} - 1 - z}{z} = 1 + \frac{n + 1}{2}z + \frac{(n + 1)(n - 1)}{6}z^2 + \dots.$$

It follows that $G'(1) = \frac{1}{2}(n + 1)$, $G''(1) = \frac{1}{3}(n + 1)(n - 1)$, and the statistics for the uniform distribution are

$$\left(\text{min } 1, \quad \text{ave } \frac{n + 1}{2}, \quad \text{max } n, \quad \text{dev } \sqrt{\frac{(n + 1)(n - 1)}{12}}\right). \tag{22}$$

In this case the deviation of approximately $0.289n$ gives us a recognizably *unstable* situation.

We conclude this section by proving Theorem A and relating our notions to classical probability theory. Suppose $X$ is a random variable that takes on only nonnegative integer values, where $X = k$ with probability $p_k$. Then $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$ is called the *probability generating function* for $X$, and the quantity $G(e^{it}) = p_0 + p_1 e^{it} + p_2 e^{2it} + \dots$ is conventionally called the *characteristic function* of this distribution. The distribution given by the product of two such generating functions is called the *convolution* of the two distributions, and it represents the sum of two independent random variables belonging to those respective distributions.

The mean or average value of a random quantity $X$ is often called its *expected value*, and denoted by $\operatorname{E} X$. The variance of $X$ is then $\operatorname{E} X^2 - (\operatorname{E} X)^2$. In this notation, the probability generating function for $X$ is $G(z) = \operatorname{E} z^X$, the expected value of $z^X$, in cases when $X$ takes only nonnegative integer values. Similarly, if $X$ is a statement that is either true or false, the probability that $X$ is true is $\operatorname{Pr}(X) = \operatorname{E}[X]$, using Iverson's convention (Eq. 1.2.3–$(16)$).

The mean and variance are just two of the so-called *semi-invariants* or *cumulants* introduced by Thiele in 1903. The semi-invariants $\kappa_1, \kappa_2, \kappa_3, \dots$ are defined by the rule

$$\frac{\kappa_1 t}{1!} + \frac{\kappa_2 t^2}{2!} + \frac{\kappa_3 t^3}{3!} + \dots = \ln G(e^t). \tag{23}$$

We have

$$\kappa_n = \left.\frac{d^n}{dt^n} \ln G(e^t)\right|_{t=0};$$

in particular,

$$\kappa_1 = \left.\frac{e^t G'(e^t)}{G(e^t)}\right|_{t=0} = G'(1)$$

because $G(1) = \sum_k p_k = 1$, and

$$\kappa_2 = \left.\frac{e^{2t} G''(e^t)}{G(e^t)} + \frac{e^t G'(e^t)}{G(e^t)} - \frac{e^{2t} G'(e^t)^2}{G(e^t)^2}\right|_{t=0} = G''(1) + G'(1) - G'(1)^2.$$

Since the semi-invariants are defined in terms of the *logarithm* of a generating function, Theorem A is obvious, and, in fact, it can be generalized to apply to all of the semi-invariants.

<!-- [Vol. 1 | Book Page 104 | PDF Page 120] -->

A *normal distribution* is one for which all semi-invariants are zero except the mean and variance. In a normal distribution, we can improve significantly on Chebyshev's inequality: The probability that a normally distributed random value differs from the mean by less than the standard deviation is

$$\frac{1}{\sqrt{2\pi}} \int_{-1}^{+1} e^{-t^2/2}\,dt,$$

that is, about $68.268949213709\%$ of the time. The difference is less than twice the standard deviation about $95.449973610364\%$ of the time, and it is less than three times the standard deviation about $99.730020393674\%$ of the time. The distributions specified by Eqs. $(8)$ and $(18)$ are *approximately* normal when $n$ is large (see exercises 13 and 14).

We often need to know that a random variable is unlikely to be much larger or smaller than its mean value. Two extremely simple yet powerful formulas, called the *tail inequalities*, provide convenient estimates of such probabilities. If $X$ has the probability generating function $G(z)$, then

$$\begin{aligned}
\operatorname{Pr}(X \le r) &\le x^{-r} G(x) && \text{for } 0 < x \le 1; \tag{24} \\
\operatorname{Pr}(X \ge r) &\le x^{-r} G(x) && \text{for } x \ge 1. \tag{25}
\end{aligned}$$

The proofs are easy: If $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$, we have

$$\operatorname{Pr}(X \le r) = p_0 + p_1 + \dots + p_{\lfloor r \rfloor} \le x^{-r} p_0 + x^{1-r} p_1 + \dots + x^{\lfloor r \rfloor - r} p_{\lfloor r \rfloor} \le x^{-r} G(x)$$

when $0 < x \le 1$, and

$$\operatorname{Pr}(X \ge r) = p_{\lceil r \rceil} + p_{\lceil r \rceil + 1} + \dots \le x^{\lceil r \rceil - r} p_{\lceil r \rceil} + x^{\lceil r \rceil + 1 - r} p_{\lceil r \rceil + 1} + \dots \le x^{-r} G(x)$$

when $x \ge 1$. By choosing values of $x$ that minimize or approximately minimize the right-hand sides of $(24)$ and $(25)$, we often obtain upper bounds that are fairly close to the true tail probabilities on the left-hand sides.

Exercises 21–23 illustrate the tail inequalities in several important cases. These inequalities are special cases of a more general principle first pointed out by A. N. Kolmogorov in his book *Grundbegriffe der Wahrscheinlichkeitsrechnung* (Springer, 1933): If $f(t) \ge s > 0$ for all $t \ge r$, then $\operatorname{Pr}(X \ge r) \le s^{-1}\operatorname{E} f(X)$ whenever $\operatorname{E} f(X)$ exists. We obtain $(25)$ when $f(t) = x^t$ and $s = x^r$.

---

#### EXERCISES

**1.** $[10]$ Determine the value of $p_{n0}$ from Eqs. $(4)$ and $(5)$ and interpret this result from the standpoint of Algorithm M.

**2.** $[HM16]$ Derive Eq. $(13)$ from Eq. $(10)$.

**3.** $[M15]$ What are the minimum, maximum, average, and standard deviation of the number of times step M4 is executed, if we are using Algorithm M to find the maximum of $1000$ randomly ordered, distinct items? (Give your answer as decimal approximations to these quantities.)

**4.** $[M10]$ Give an explicit, closed formula for the values of $p_{nk}$ in the coin-tossing experiment, Eq. $(17)$.

**5.** $[M13]$ What are the mean and standard deviation of the distribution in Fig. 11?

<!-- [Vol. 1 | Book Page 105 | PDF Page 121] -->

**6.** $[HM27]$ We have computed the mean and the variance of the important probability distributions $(8)$, $(18)$, $(20)$. What is the *third* semi-invariant, $\kappa_3$, in each of those cases?

**► 7.** $[M27]$ In our analysis of Algorithm M, we assumed that all the $X[k]$ were distinct. Suppose, instead, that we make only the weaker assumption that $X[1], X[2], \dots, X[n]$ contain precisely $m$ distinct values; the values are otherwise random, subject to this constraint. What is the probability distribution of $A$ in this case?

**► 8.** $[M20]$ Suppose that each $X[k]$ is taken at random from a set of $M$ distinct elements, so that each of the $M^n$ possible choices for $X[1], X[2], \dots, X[n]$ is considered equally likely. What is the probability that all the $X[k]$ will be distinct?

**9.** $[M25]$ Generalize the result of the preceding exercise to find a formula for the probability that exactly $m$ distinct values occur among the $X$'s. Express your answer in terms of Stirling numbers.

**10.** $[M20]$ Combine the results of the preceding three exercises to obtain a formula for the probability that $A = k$ under the assumption that each $X$ is selected at random from a set of $M$ objects.

**► 11.** $[M15]$ What happens to the semi-invariants of a distribution if we change $G(z)$ to $F(z) = z^n G(z)$?

**12.** $[HM21]$ When $G(z) = p_0 + p_1 z + p_2 z^2 + \dots$ represents a probability distribution, the quantities $M_n = \sum_k k^n p_k$ and $m_n = \sum_k (k - M_1)^n p_k$ are called the "$n$th moment" and "$n$th central moment," respectively. Show that $G(e^t) = 1 + M_1 t + M_2 t^2/2! + \dots$; then use Arbogast's formula (exercise 1.2.5–21) to show that

$$\kappa_n = \sum_{\substack{k_1, k_2, \dots, k_n \ge 0 \\ k_1 + 2k_2 + \dots = n}} \frac{(-1)^{k_1 + k_2 + \dots + k_n - 1} n!\,(k_1 + k_2 + \dots + k_n - 1)!}{k_1!\,1!^{k_1} k_2!\,2!^{k_2} \dots k_n!\,n!^{k_n}} M_1^{k_1} M_2^{k_2} \dots M_n^{k_n}.$$

In particular, $\kappa_1 = M_1$, $\kappa_2 = M_2 - M_1^2$ (as we already knew), $\kappa_3 = M_3 - 3M_1 M_2 + 2M_1^3$, and $\kappa_4 = M_4 - 4M_1 M_3 + 12M_1^2 M_2 - 3M_2^2 - 6M_1^4$. What are the analogous expressions for $\kappa_n$ in terms of the central moments $m_2, m_3, \dots$, when $n \ge 2$?

**13.** $[HM38]$ A sequence of probability generating functions $G_n(z)$ with means $\mu_n$ and deviations $\sigma_n$ is said to *approach a normal distribution* if

$$\lim_{n \to \infty} e^{-it\mu_n/\sigma_n} G_n\bigl(e^{it/\sigma_n}\bigr) = e^{-t^2/2}$$

for all real values of $t$. Using $G_n(z)$ as given by Eq. $(8)$, show that $G_n(z)$ approaches a normal distribution.

*Note:* "Approaching the normal distribution," as defined here, can be shown to be equivalent to the fact that

$$\lim_{n \to \infty} \text{probability }\left(\frac{X_n - \mu_n}{\sigma_n} \le x\right) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^x e^{-t^2/2}\,dt,$$

where $X_n$ is a random quantity whose probabilities are specified by $G_n(z)$. This is a special case of P. Lévy's important "continuity theorem," a basic result in mathematical probability theory. A proof of Lévy's theorem would take us rather far afield, although it is not extremely difficult [for example, see *Limit Distributions for Sums of Independent Random Variables* by B. V. Gnedenko and A. N. Kolmogorov, tr. by K. L. Chung (Reading, Mass.: Addison–Wesley, 1954)].

<!-- [Vol. 1 | Book Page 106 | PDF Page 122] -->

**14.** $[HM30]$ (A. De Moivre.) Using the conventions of the previous exercise, show that the binomial distribution $G_n(z)$ given by Eq. $(18)$ approaches the normal distribution.

**15.** $[HM23]$ When the probability that some quantity has the value $k$ is $e^{-\mu}(\mu^k/k!)$, it is said to have the *Poisson distribution with mean $\mu$*.
- a) What is the generating function for this set of probabilities?
- b) What are the values of the semi-invariants?
- c) Show that as $n \to \infty$ the Poisson distribution with mean $np$ approaches the normal distribution in the sense of exercise 13.

**16.** $[M25]$ Suppose $X$ is a random variable whose values are a *mixture* of the probability distributions generated by $g_1(z), g_2(z), \dots, g_r(z)$, in the sense that it uses $g_k(z)$ with probability $p_k$, where $p_1 + p_2 + \dots + p_r = 1$. What is the generating function for $X$? Express the mean and variance of $X$ in terms of the means and variances of $g_1, g_2, \dots, g_r$.

**► 17.** $[M27]$ Let $f(z)$ and $g(z)$ be generating functions that represent probability distributions.
- a) Show that $h(z) = g\bigl(f(z)\bigr)$ is also a generating function representing a probability distribution.
- b) Interpret the significance of $h(z)$ in terms of $f(z)$ and $g(z)$. (What is the *meaning* of the probabilities represented by the coefficients of $h(z)$?)
- c) Give formulas for the mean and variance of $h$ in terms of those for $f$ and $g$.

**18.** $[M28]$ Suppose that the distinct values taken on by $X[1], X[2], \dots, X[n]$ in Algorithm M include exactly $k_1$ ones, $k_2$ twos, $\dots$, $k_n$ $n$'s, arranged in random order. (Here

$$k_1 + k_2 + \dots + k_n = n.$$

The assumption in the text is that $k_1 = k_2 = \dots = k_n = 1$.) Show that in this generalized situation, the generating function $(8)$ becomes

$$\left(\frac{k_{n-1}z + k_n}{k_{n-1} + k_n}\right)\left(\frac{k_{n-2}z + k_{n-1} + k_n}{k_{n-2} + k_{n-1} + k_n}\right)\dots\left(\frac{k_1 z + k_2 + \dots + k_n}{k_1 + k_2 + \dots + k_n}\right),$$

using the convention $0/0 = 1$.

**19.** $[M21]$ If $a_k > a_j$ for $1 \le j < k$, we say that $a_k$ is a *left-to-right maximum* of the sequence $a_1 a_2 \dots a_n$. Suppose $a_1 a_2 \dots a_n$ is a permutation of $\{1, 2, \dots, n\}$, and let $b_1 b_2 \dots b_n$ be the inverse permutation, so that $a_k = l$ if and only if $b_l = k$. Show that $a_k$ is a left-to-right maximum of $a_1 a_2 \dots a_n$ if and only if $k$ is a right-to-left minimum of $b_1 b_2 \dots b_n$.

**► 20.** $[M22]$ Suppose we want to calculate $\max\bigl\{|a_1 - b_1|, |a_2 - b_2|, \dots, |a_n - b_n|\bigr\}$ when $b_1 \le b_2 \le \dots \le b_n$. Show that it is sufficient to calculate $\max\{m_L, m_R\}$, where

$$\begin{aligned}
m_L &= \max\bigl\{a_k - b_k \mid a_k \text{ is a left-to-right maximum of } a_1, a_2 \dots a_n\bigr\}, \\
m_R &= \max\bigl\{b_k - a_k \mid a_k \text{ is a right-to-left minimum of } a_1, a_2 \dots a_n\bigr\}.
\end{aligned}$$

[Thus, if the $a$'s are in random order, the number of $k$'s for which a subtraction must be performed is only about $2\ln n$.]

**► 21.** $[HM21]$ Let $X$ be the number of heads that occur when a random coin is flipped $n$ times, with generating function $(18)$. Use $(25)$ to prove that

$$\operatorname{Pr}\bigl(X \ge n(p + \epsilon)\bigr) \le e^{-\epsilon^2 n / (2q)}$$

when $\epsilon \ge 0$, and obtain a similar estimate for $\operatorname{Pr}\bigl(X \le n(p - \epsilon)\bigr)$.

<!-- [Vol. 1 | Book Page 107 | PDF Page 123] -->

**► 22.** $[HM22]$ Suppose $X$ has the generating function $(q_1 + p_1 z)(q_2 + p_2 z)\dots(q_n + p_n z)$, where $p_k + q_k = 1$ for $1 \le k \le n$. Let $\mu = \operatorname{E} X = p_1 + p_2 + \dots + p_n$. (a) Prove that

$$\begin{aligned}
\operatorname{Pr}(X \le \mu r) &\le (r^{-r} e^{r-1})^\mu, && \text{when } 0 < r \le 1; \\
\operatorname{Pr}(X \ge \mu r) &\le (r^{-r} e^{r-1})^\mu, && \text{when } r \ge 1.
\end{aligned}$$

(b) Express the right-hand sides of these estimates in convenient form when $r \approx 1$.
(c) Show that if $r$ is sufficiently large we have $\operatorname{Pr}(X \ge \mu r) \le 2^{-\mu r}$.

**23.** $[HM23]$ Estimate the tail probabilities for a random variable that has the *negative binomial distribution* generated by $(q - pz)^{-n}$, where $q = p + 1$.
