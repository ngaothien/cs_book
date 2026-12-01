<!-- [Vol. 2 | Book Page 41 | PDF Page 53] -->

## 3.3. STATISTICAL TESTS

OUR MAIN PURPOSE is to obtain sequences that behave as if they are random. So far we have seen how to make the period of a sequence so long that for practical purposes it never will repeat; this is an important criterion, but it by no means guarantees that the sequence will be useful in applications. How then are we to decide whether a sequence is sufficiently random?

If we were to give some randomly chosen man a pencil and paper and ask him to write down 100 random decimal digits, chances are very slim that he would produce a satisfactory result. People tend to avoid things that seem nonrandom, such as pairs of equal adjacent digits (although about one out of every 10 digits should equal its predecessor). And if we would show that same man a table of truly random digits, he would quite probably tell us they are not random at all; his eye would spot certain apparent regularities.

According to Dr. I. J. Matrix (as quoted by Martin Gardner in *Scientific American*, January, 1965), “Mathematicians consider the decimal expansion of $\pi$ a random series, but to a modern numerologist it is rich with remarkable patterns.” Dr. Matrix has pointed out, for example, that the first repeated two-digit number in $\pi$’s expansion is 26, and its second appearance comes in the middle of a curious repetition pattern:

![Repetition pattern in the decimal expansion of pi](../../assets/vol2/pi_pattern_3_3_eq1.png)

$$3.14159\overbrace{26}53589\underbrace{79}\underbrace{32}\underbrace{38}46\overbrace{26}43\underbrace{38}\underbrace{32}\underbrace{79}50 \tag{1}$$

After listing a dozen or so further properties of these digits, he observed that $\pi$, when correctly interpreted, conveys the entire history of the human race!

We all notice patterns in our telephone numbers, license numbers, etc., as aids to memory. The point of these remarks is that we cannot be trusted to judge by ourselves whether a sequence of numbers is random or not. Some unbiased mechanical tests must be applied.

The theory of statistics provides us with some quantitative measures for randomness. There is literally no end to the number of tests that can be conceived; we will discuss the tests that have proved to be most useful, most instructive, and most readily adapted to computer calculation.

If a sequence behaves randomly with respect to tests $T_1$, $T_2$, $\dots$, $T_n$, we cannot be *sure* in general that it will not be a miserable failure when it is subjected to a further test $T_{n+1}$. Yet each test gives us more and more confidence in the randomness of the sequence. In practice, we apply about half a dozen different kinds of statistical tests to a sequence, and if it passes them satisfactorily we consider it to be random—it is then presumed innocent until proven guilty.

Every sequence that is to be used extensively should be tested carefully, so the following sections explain how to administer the tests in an appropriate way. Two kinds of tests are distinguished: *empirical tests*, for which the computer manipulates groups of numbers of the sequence and evaluates certain statistics; and *theoretical tests*, for which we establish characteristics of the sequence by

<!-- [Vol. 2 | Book Page 42 | PDF Page 54] -->

using number-theoretic methods based on the recurrence rule used to form the sequence.

If the evidence doesn’t come out as desired, the reader may wish to try the techniques in *How to Lie With Statistics* by Darrell Huff (Norton, 1954).

### 3.3.1. General Test Procedures for Studying Random Data

**A. “Chi-square” tests.** The chi-square test ($\chi^2$ test) is perhaps the best known of all statistical tests, and it is a basic method that is used in connection with many other tests. Before considering the idea in general, let us consider a particular example of the chi-square test as it might be applied to dice throwing. Using two “true” dice (each of which, independently, is assumed to yield the values $1$, $2$, $3$, $4$, $5$, or $6$ with equal probability), the following table gives the probability of obtaining a given total, $s$, on a single throw:
$$\begin{array}{rccccccccccc}
\text{value of } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{probability, } p_s = & \frac{1}{36} & \frac{1}{18} & \frac{1}{12} & \frac{1}{9} & \frac{5}{36} & \frac{1}{6} & \frac{5}{36} & \frac{1}{9} & \frac{1}{12} & \frac{1}{18} & \frac{1}{36}
\end{array} \tag{1}$$
For example, a value of $4$ can be thrown in three ways: $1 + 3$, $2 + 2$, $3 + 1$; this constitutes $\frac{3}{36} = \frac{1}{12} = p_4$ of the $36$ possible outcomes.

If we throw the dice $n$ times, we should obtain the value $s$ approximately $np_s$ times on the average. For example, in $144$ throws we should get the value $4$ about $12$ times. The following table shows what results were *actually* obtained in a particular sequence of $144$ throws of the dice:
$$\begin{array}{rccccccccccc}
\text{value of } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{observed number, } Y_s = & 2 & 4 & 10 & 12 & 22 & 29 & 21 & 15 & 14 & 9 & 6 \\[4pt]
\text{expected number, } np_s = & 4 & 8 & 12 & 16 & 20 & 24 & 20 & 16 & 12 & 8 & 4
\end{array} \tag{2}$$
Notice that the observed number was different from the expected number in all cases; in fact, random throws of the dice will hardly ever come out with *exactly* the right frequencies. There are $36^{144}$ possible sequences of $144$ throws, all of which are equally likely. One of these sequences consists of all 2s (“snake eyes”), and anyone throwing $144$ snake eyes in a row would be convinced that the dice were loaded. Yet the sequence of all 2s is just as probable as any other particular sequence if we specify the outcome of each throw of each die.

In view of this, how can we test whether or not a given pair of dice is loaded? The answer is that we can’t make a definite yes-no statement, but we can give a *probabilistic* answer. We can say how probable or improbable certain types of events are.

A fairly natural way to proceed in the example above is to consider the squares of the differences between the observed numbers $Y_s$ and the expected numbers $np_s$. We can add these together, obtaining
$$V = (Y_2 - np_2)^2 + (Y_3 - np_3)^2 + \cdots + (Y_{12} - np_{12})^2. \tag{3}$$
A bad set of dice should result in a relatively high value of $V$; and for any given value of $V$ we can ask, “What is the probability that $V$ is this high, using true

<!-- [Vol. 2 | Book Page 43 | PDF Page 55] -->

dice?” If this probability is very small, say $\frac{1}{100}$, we would know that only about one time in $100$ would true dice give results so far away from the expected numbers, and we would have definite grounds for suspicion. (Remember, however, that even *good* dice would give such a high value of $V$ about one time in a hundred, so a cautious person would repeat the experiment to see if the high value of $V$ is repeated.)

The statistic $V$ in (3) gives equal weight to $(Y_7 - np_7)^2$ and $(Y_2 - np_2)^2$, although $(Y_7 - np_7)^2$ is likely to be a good deal higher than $(Y_2 - np_2)^2$ since 7s occur about six times as often as 2s. It turns out that the “right” statistic, at least one that has proved to be most important, will give $(Y_7 - np_7)^2$ only $\frac{1}{6}$ as much weight as $(Y_2 - np_2)^2$, and we should change (3) to the following formula:
$$V = \frac{(Y_2 - np_2)^2}{np_2} + \frac{(Y_3 - np_3)^2}{np_3} + \cdots + \frac{(Y_{12} - np_{12})^2}{np_{12}}. \tag{4}$$
This is called the “chi-square” statistic of the observed quantities $Y_2, \dots, Y_{12}$ in the dice-throwing experiment. For the data in (2), we find that
$$V = \frac{(2 - 4)^2}{4} + \frac{(4 - 8)^2}{8} + \cdots + \frac{(9 - 8)^2}{8} + \frac{(6 - 4)^2}{4} = 7\frac{7}{48}. \tag{5}$$
The important question now is, of course, “Does $7\frac{7}{48}$ constitute an improbably high value for $V$ to assume?” Before answering this question, let us consider the general application of the chi-square method.

In general, suppose that every observation can fall into one of $k$ categories. We take $n$ *independent observations*; this means that the outcome of one observation has absolutely no effect on the outcome of any of the others. Let $p_s$ be the probability that each observation falls into category $s$, and let $Y_s$ be the number of observations that actually *do* fall into category $s$. We form the statistic
$$V = \sum_{s=1}^k \frac{(Y_s - np_s)^2}{np_s}. \tag{6}$$
In our example above, there are eleven possible outcomes of each throw of the dice, so $k = 11$. (Eq. (6) is a slight change of notation from Eq. (4), since we are numbering the possibilities from $1$ to $k$ instead of from $2$ to $12$.)

By expanding $(Y_s - np_s)^2 = Y_s^2 - 2np_s Y_s + n^2 p_s^2$ in (6), and using the facts that
$$\begin{aligned}
Y_1 + Y_2 + \cdots + Y_k &= n, \\
p_1 + p_2 + \cdots + p_k &= 1,
\end{aligned} \tag{7}$$
we arrive at the formula
$$V = \frac{1}{n} \sum_{s=1}^k \left(\frac{Y_s^2}{p_s}\right) - n, \tag{8}$$
which often makes the computation of $V$ somewhat easier.

<!-- [Vol. 2 | Book Page 44 | PDF Page 56] -->

**Table 1**
SELECTED PERCENTAGE POINTS OF THE CHI-SQUARE DISTRIBUTION

| | $p = 1\%$ | $p = 5\%$ | $p = 25\%$ | $p = 50\%$ | $p = 75\%$ | $p = 95\%$ | $p = 99\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\nu = 1$ | $0.00016$ | $0.00393$ | $0.1015$ | $0.4549$ | $1.323$ | $3.841$ | $6.635$ |
| $\nu = 2$ | $0.02010$ | $0.1026$ | $0.5754$ | $1.386$ | $2.773$ | $5.991$ | $9.210$ |
| $\nu = 3$ | $0.1148$ | $0.3518$ | $1.213$ | $2.366$ | $4.108$ | $7.815$ | $11.34$ |
| $\nu = 4$ | $0.2971$ | $0.7107$ | $1.923$ | $3.357$ | $5.385$ | $9.488$ | $13.28$ |
| $\nu = 5$ | $0.5543$ | $1.1455$ | $2.675$ | $4.351$ | $6.626$ | $11.07$ | $15.09$ |
| $\nu = 6$ | $0.8721$ | $1.635$ | $3.455$ | $5.348$ | $7.841$ | $12.59$ | $16.81$ |
| $\nu = 7$ | $1.239$ | $2.167$ | $4.255$ | $6.346$ | $9.037$ | $14.07$ | $18.48$ |
| $\nu = 8$ | $1.646$ | $2.733$ | $5.071$ | $7.344$ | $10.22$ | $15.51$ | $20.09$ |
| $\nu = 9$ | $2.088$ | $3.325$ | $5.899$ | $8.343$ | $11.39$ | $16.92$ | $21.67$ |
| $\nu = 10$ | $2.558$ | $3.940$ | $6.737$ | $9.342$ | $12.55$ | $18.31$ | $23.21$ |
| $\nu = 11$ | $3.053$ | $4.575$ | $7.584$ | $10.34$ | $13.70$ | $19.68$ | $24.72$ |
| $\nu = 12$ | $3.571$ | $5.226$ | $8.438$ | $11.34$ | $14.85$ | $21.03$ | $26.22$ |
| $\nu = 15$ | $5.229$ | $7.261$ | $11.04$ | $14.34$ | $18.25$ | $25.00$ | $30.58$ |
| $\nu = 20$ | $8.260$ | $10.85$ | $15.45$ | $19.34$ | $23.83$ | $31.41$ | $37.57$ |
| $\nu = 30$ | $14.95$ | $18.49$ | $24.48$ | $29.34$ | $34.80$ | $43.77$ | $50.89$ |
| $\nu = 50$ | $29.71$ | $34.76$ | $42.94$ | $49.33$ | $56.33$ | $67.50$ | $76.15$ |
| $\nu > 30$ | \multicolumn{7}{c}{$\nu + \sqrt{2\nu}\,x_p + \frac{2}{3}x_p^2 - \frac{2}{3} + O(1/\sqrt{\nu}\,)$} |
| $x_p =$ | $-2.33$ | $-1.64$ | $-.674$ | $0.00$ | $0.674$ | $1.64$ | $2.33$ |

*(For further values, see* Handbook of Mathematical Functions*, edited by M. Abramowitz and I. A. Stegun (Washington, D.C.: U.S. Government Printing Office, 1964), Table 26.8. See also Eq. (22) and exercise 16.)*

Now we turn to the important question, “What constitutes a reasonable value of $V$?” This is found by referring to a table such as Table 1, which gives values of “the chi-square distribution with $\nu$ degrees of freedom” for various values of $\nu$. The line of the table with $\nu = k - 1$ is to be used; *the number of “degrees of freedom” is $k - 1$, one less than the number of categories.* (Intuitively, this means that $Y_1, Y_2, \dots, Y_k$ are not completely independent, since Eq. (7) shows that $Y_k$ can be computed if $Y_1, \dots, Y_{k-1}$ are known; hence, $k - 1$ degrees of freedom are present. This argument is not rigorous, but the theory below justifies it.)

If the table entry in row $\nu$ under column $p$ is $x$, it means, “The quantity $V$ in Eq. (8) will be less than or equal to $x$ with approximate probability $p$, if $n$ is large enough.” For example, the $95$ percent entry in row $10$ is $18.31$; we will have $V > 18.31$ only about $5$ percent of the time.

<!-- [Vol. 2 | Book Page 45 | PDF Page 57] -->

Let us assume that our dice-throwing experiment has been simulated on a computer using some sequence of supposedly random numbers, with the following results:
$$\begin{array}{rccccccccccc}
\text{value of } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[4pt]
\text{Experiment 1,}\quad Y_s = & 4 & 10 & 10 & 13 & 20 & 18 & 18 & 11 & 13 & 14 & 13 \\[4pt]
\text{Experiment 2,}\quad Y_s = & 3 & 7 & 11 & 15 & 19 & 24 & 21 & 17 & 13 & 9 & 5
\end{array} \tag{9}$$
We can compute the chi-square statistic in the first case, getting the value $V_1 = 29\frac{59}{120}$, and in the second case we get $V_2 = 1\frac{17}{120}$. Referring to the table entries for $10$ degrees of freedom, we see that $V_1$ is *much too high*; $V$ will be greater than $23.21$ only about one percent of the time! (By using more extensive tables, we find in fact that $V$ will be as high as $V_1$ only $0.1$ percent of the time.) Therefore Experiment 1 represents a significant departure from random behavior.

On the other hand, $V_2$ is quite low, since the observed values $Y_s$ in Experiment 2 are quite close to the expected values $np_s$ in (2). The chi-square table tells us, in fact, that $V_2$ is *much too low*: The observed values are so close to the expected values, we cannot consider the result to be random! (Indeed, reference to other tables shows that such a low value of $V$ occurs only $0.03$ percent of the time when there are $10$ degrees of freedom.) Finally, the value $V = 7\frac{7}{48}$ computed in (5) can also be checked with Table 1. It falls between the entries for $25$ percent and $50$ percent, so we cannot consider it to be significantly high or significantly low; thus the observations in (2) are satisfactorily random with respect to this test.

It is somewhat remarkable that the same table entries are used no matter what the value of $n$ is, and no matter what the probabilities $p_s$ are. Only the number $\nu = k - 1$ affects the results. In actual fact, however, the table entries are not exactly correct: *The chi-square distribution is an approximation that is valid only for large enough values of $n$.* How large should $n$ be? A common rule of thumb is to take $n$ large enough so that each of the expected values $np_s$ is five or more; preferably, however, take $n$ much larger than this, to get a more powerful test. In our examples above we took $n = 144$, so $np_2$ was only $4$, violating the stated rule of thumb. This was done only because the author tired of throwing the dice; it makes the entries in Table 1 less accurate for our application. Experiments run on a computer, with $n = 1000$, or $10000$, or even $100000$, would be much better than this. We could also combine the data for $s = 2$ and $s = 12$; then the test would have only nine degrees of freedom but the chi-square approximation would be more accurate.

We can get an idea of how crude an approximation is involved by considering the case when there are only two categories, having probabilities $p_1$ and $p_2$. Suppose $p_1 = \frac{1}{4}$ and $p_2 = \frac{3}{4}$. According to the stated rule of thumb, we should have $n \ge 20$ to have a satisfactory approximation, so let’s check that out. When $n = 20$, the possible values of $V$ are $(Y_1 - 5)^2/5 + (5 - Y_1)^2/15 = \frac{4}{15}r^2$ for $-5 \le r \le 15$; we wish to know how well the row $\nu = 1$ of Table 1 describes the distribution of $V$. The chi-square distribution varies continuously, while the actual distribution of $V$ has rather big jumps, so we need some convention for

<!-- [Vol. 2 | Book Page 46 | PDF Page 58] -->

representing the exact distribution. If the distinct possible outcomes of the experiment lead to the values $V_0 \le V_1 \le \cdots \le V_n$ with respective probabilities $\pi_0, \pi_1, \dots, \pi_n$, suppose that a given percentage $p$ falls in the range $\pi_0 + \cdots + \pi_{j-1} < p < \pi_0 + \cdots + \pi_{j-1} + \pi_j$. We would like to represent $p$ by a “percentage point” $x$ such that $V$ is less than $x$ with probability $\le p$ and $V$ is greater than $x$ with probability $\le 1 - p$. It is not difficult to see that the only such number is $x = V_j$. In our example for $n = 20$ and $\nu = 1$, it turns out that the percentage points of the exact distribution, corresponding to the approximations in Table 1 for $p = 1\%, 5\%, 25\%, 50\%, 75\%, 95\%$, and $99\%$, respectively, are
$$0,\quad 0,\quad .27,\quad .27,\quad 1.07,\quad 4.27,\quad 6.67$$
(to two decimal places). For example, the percentage point for $p = 95\%$ is $4.27$, while Table 1 gives the estimate $3.841$. The latter value is too low; it tells us (incorrectly) to reject the value $V = 4.27$ at the $95\%$ level, while in fact the probability that $V \ge 4.27$ is more than $6.5\%$. When $n = 21$, the situation changes slightly because the expected values $np_1 = 5.25$ and $np_2 = 15.75$ can never be obtained exactly; the percentage points for $n = 21$ are
$$.02,\quad .02,\quad .14,\quad .40,\quad 1.29,\quad 3.57,\quad 5.73.$$
We would expect Table 1 to be a better approximation when $n = 50$, but the corresponding tableau actually turns out to be further from Table 1 in some respects than it was for $n = 20$:
$$.03,\quad .03,\quad .03,\quad .67,\quad 1.31,\quad 3.23,\quad 6.$$
Here are the values when $n = 300$:
$$0,\quad 0,\quad .07,\quad .44,\quad 1.44,\quad 4,\quad 6.42.$$
Even in this case, when $np_s$ is $\ge 75$ in each category, the entries in Table 1 are good to only about one significant digit.

The proper choice of $n$ is somewhat obscure. If the dice are actually biased, the fact will be detected as $n$ gets larger and larger. (See exercise 12.) But large values of $n$ will tend to smooth out *locally* nonrandom behavior, when blocks of numbers with a strong bias are followed by blocks of numbers with the opposite bias. Locally nonrandom behavior is not an issue when actual dice are rolled, since the same dice are used throughout the test, but a sequence of numbers generated by computer might very well display such anomalies. Perhaps a chi-square test should be made for several different values of $n$. At any rate, $n$ should always be rather large.

We can summarize the chi-square test as follows. A fairly large number, $n$, of independent observations is made. (It is important to avoid using the chi-square method unless the observations are independent. See, for example, exercise 10, which considers the case when half of the observations depend on the other half.) We count the number of observations falling into each of $k$ categories and compute the quantity $V$ given in Eqs. (6) and (8). Then $V$ is compared with the numbers in Table 1, with $\nu = k - 1$. If $V$ is less than the $1\%$ entry or greater than the $99\%$ entry, we reject the numbers as not sufficiently random. If $V$ lies

<!-- [Vol. 2 | Book Page 47 | PDF Page 59] -->

![Fig. 2. Indications of “significant” deviations in 90 chi-square tests (see also Fig. 5).](../../assets/vol2/fig_3_3_1_fig2.png)

between the $1\%$ and $5\%$ entries or between the $95\%$ and $99\%$ entries, the numbers are “suspect”; if (by interpolation in the table) $V$ lies between the $5\%$ and $10\%$ entries, or the $90\%$ and $95\%$ entries, the numbers might be “almost suspect.” The chi-square test is often done at least three times on different sets of data, and if at least two of the three results are suspect the numbers are regarded as not sufficiently random.

For example, see Fig. 2, which shows schematically the results of applying five different types of chi-square tests on each of six sequences of random numbers. Each test in this illustration was applied to three different blocks of numbers of the sequence. Generator A is the MacLaren–Marsaglia method (Algorithm 3.2.2M applied to the sequences in 3.2.2–(13)); Generator E is the Fibonacci method, 3.2.2–(5); and the other generators are linear congruential sequences with the following parameters:
$$\begin{aligned}
\text{Generator B:}\quad & X_0 = 0,\quad a = 3141592653,\quad c = 2718281829,\quad m = 2^{35}. \\
\text{Generator C:}\quad & X_0 = 0,\quad a = 2^7 + 1,\quad c = 1,\quad m = 2^{35}. \\
\text{Generator D:}\quad & X_0 = 47594118,\quad a = 23,\quad c = 0,\quad m = 10^8 + 1. \\
\text{Generator F:}\quad & X_0 = 314159265,\quad a = 2^{18} + 1,\quad c = 1,\quad m = 2^{35}.
\end{aligned}$$
From Fig. 2 we conclude that (so far as these tests are concerned) Generators A, B, D are satisfactory, Generator C is on the borderline and should probably be rejected, Generators E and F are definitely unsatisfactory. Generator F has, of course, low potency; Generators C and D have been discussed in the literature, but their multipliers are too small. (Generator D is the original multiplicative generator proposed by Lehmer in 1948; Generator C is the original linear congruential generator with $c \ne 0$ proposed by Rotenberg in 1960.)

Instead of using the “suspect,” “almost suspect,” etc., criteria for judging the results of chi-square tests, one can employ a less *ad hoc* procedure discussed later in this section.

<!-- [Vol. 2 | Book Page 48 | PDF Page 60] -->

![Fig. 3. Examples of distribution functions.](../../assets/vol2/fig_3_3_1_fig3.png)

**B. The Kolmogorov–Smirnov test.** As we have seen, the chi-square test applies to the situation when observations can fall into a finite number of categories. It is not unusual, however, to consider random quantities that range over infinitely many values, such as a random fracton (a random real number between $0$ and $1$). Even though only finitely many real numbers can be represented in a computer, we want our random values to behave essentially as if all real numbers in $[0\,..\,1)$ were equally likely.

A general notation for specifying probability distributions, whether they are finite or infinite, is commonly used in the study of probability and statistics. Suppose we want to specify the distribution of the values of a random quantity, $X$; we do this in terms of the *distribution function* $F(x)$, where
$$F(x) = \Pr(X \le x) = \text{probability that }(X \le x).$$
Three examples are shown in Fig. 3. First we see the distribution function for a *random bit*, namely for the case when $X$ takes on only the two values $0$ and $1$, each with probability $\frac{1}{2}$. Part (b) of the figure shows the distribution function for a *uniformly distributed random real number* between zero and one; here the probability that $X \le x$ is simply equal to $x$ when $0 \le x \le 1$. For example, the probability that $X \le \frac{2}{3}$ is, naturally, $\frac{2}{3}$. And part (c) shows the limiting distribution of the value $V$ in the chi-square test (shown here with $10$ degrees of freedom); this is a distribution that we have already seen represented in another way in Table 1. Notice that $F(x)$ always increases from $0$ to $1$ as $x$ increases from $-\infty$ to $+\infty$.

<!-- [Vol. 2 | Book Page 49 | PDF Page 61] -->

If we make $n$ independent observations of the random quantity $X$, thereby obtaining the values $X_1, X_2, \dots, X_n$, we can form the *empirical distribution function* $F_n(x)$, where
$$F_n(x) = \frac{\text{number of } X_1, X_2, \dots, X_n \text{ that are } \le x}{n}. \tag{10}$$
Figure 4 illustrates three empirical distribution functions (shown as zigzag lines, although strictly speaking the vertical lines are not part of the graph of $F_n(x)$), superimposed on a graph of the assumed actual distribution function $F(x)$. As $n$ gets large, $F_n(x)$ should be a better and better approximation to $F(x)$.

![Fig. 4. Examples of empirical distributions.](../../assets/vol2/fig_3_3_1_fig4.png)

The Kolmogorov–Smirnov test (KS test) may be used when $F(x)$ has no jumps. It is based on the *difference between $F(x)$ and $F_n(x)$*. A bad source of random numbers will give empirical distribution functions that do not approximate $F(x)$ sufficiently well. Figure 4(b) shows an example in which the $X_i$ are consistently too high, so the empirical distribution function is too low. Part (c) of the figure shows an even worse example; it is plain that such great deviations between $F_n(x)$ and $F(x)$ are extremely improbable, and the KS test is used to tell us how improbable they are.

<!-- [Vol. 2 | Book Page 50 | PDF Page 62] -->

To make the KS test, we form the following statistics:
$$\begin{aligned}
K_n^+ &= \sqrt{n} \max_{-\infty < x < +\infty} \bigl(F_n(x) - F(x)\bigr); \\
K_n^- &= \sqrt{n} \max_{-\infty < x < +\infty} \bigl(F(x) - F_n(x)\bigr).
\end{aligned} \tag{11}$$
Here $K_n^+$ measures the greatest amount of deviation when $F_n$ is greater than $F$, and $K_n^-$ measures the maximum deviation when $F_n$ is less than $F$. The statistics for the examples of Fig. 4 are
$$\begin{array}{cccc}
& \text{Fig. 4(a)} & \text{Fig. 4(b)} & \text{Fig. 4(c)} \\[4pt]
K_{20}^+ & 0.492 & 0.134 & 0.313 \\[2pt]
K_{20}^- & 0.536 & 1.027 & 2.101
\end{array} \tag{12}$$
(*Note:* The factor $\sqrt{n}$ that appears in Eqs. (11) may seem puzzling at first. Exercise 6 shows that, for fixed $x$, the standard deviation of $F_n(x)$ is proportional to $1/\sqrt{n}$; hence the factor $\sqrt{n}$ magnifies the statistics $K_n^+$ and $K_n^-$ in such a way that this standard deviation is independent of $n$.)

As in the chi-square test, we may now look up the values $K_n^+$, $K_n^-$ in a percentile table to determine if they are significantly high or low. Table 2 may be used for this purpose, both for $K_n^+$ and $K_n^-$. For example, the probability is $75$ percent that $K_{20}^-$ will be $0.7975$ or less. Unlike the chi-square test, the table entries are *not* merely approximations that hold for large values of $n$; Table 2 gives exact values (except, of course, for roundoff error), and the KS test may be used reliably for any value of $n$.

As they stand, formulas (11) are not readily adapted to computer calculation, since we are asking for a maximum over infinitely many values of $x$. But from the fact that $F(x)$ is increasing and the fact that $F_n(x)$ increases only in finite steps, we can derive a simple procedure for evaluating the statistics $K_n^+$ and $K_n^-$:

- **Step 1.** Obtain independent observations $X_1, X_2, \dots, X_n$.
- **Step 2.** Rearrange the observations so that they are sorted into ascending order, $X_1 \le X_2 \le \cdots \le X_n$. (Efficient sorting algorithms are the subject of Chapter 5. But it is possible to avoid sorting in this case, as shown in exercise 23.)
- **Step 3.** The desired statistics are now given by the formulas
$$\begin{aligned}
K_n^+ &= \sqrt{n} \max_{1 \le j \le n} \left(\frac{j}{n} - F(X_j)\right); \\
K_n^- &= \sqrt{n} \max_{1 \le j \le n} \left(F(X_j) - \frac{j - 1}{n}\right).
\end{aligned} \tag{13}$$

An appropriate choice of the number of observations, $n$, is slightly easier to make for this test than it is for the $\chi^2$ test, although some of the considerations are similar. If the random variables $X_j$ actually belong to the probability distribution $G(x)$, while they were assumed to belong to the distribution given by $F(x)$, we want $n$ to be comparatively large, in order to reject the hypothesis that $G(x) = F(x)$; for we need $n$ large enough that the empirical distributions

<!-- [Vol. 2 | Book Page 51 | PDF Page 63] -->

**Table 2**
SELECTED PERCENTAGE POINTS OF THE DISTRIBUTIONS $K_n^+$ AND $K_n^-$

| | $p = 1\%$ | $p = 5\%$ | $p = 25\%$ | $p = 50\%$ | $p = 75\%$ | $p = 95\%$ | $p = 99\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $n = 1$ | $0.01000$ | $0.05000$ | $0.2500$ | $0.5000$ | $0.7500$ | $0.9500$ | $0.9900$ |
| $n = 2$ | $0.01400$ | $0.06749$ | $0.2929$ | $0.5176$ | $0.7071$ | $1.0980$ | $1.2728$ |
| $n = 3$ | $0.01699$ | $0.07919$ | $0.3112$ | $0.5147$ | $0.7539$ | $1.1017$ | $1.3589$ |
| $n = 4$ | $0.01943$ | $0.08789$ | $0.3202$ | $0.5110$ | $0.7642$ | $1.1304$ | $1.3777$ |
| $n = 5$ | $0.02152$ | $0.09471$ | $0.3249$ | $0.5245$ | $0.7674$ | $1.1392$ | $1.4024$ |
| $n = 6$ | $0.02336$ | $0.1002$ | $0.3272$ | $0.5319$ | $0.7703$ | $1.1463$ | $1.4144$ |
| $n = 7$ | $0.02501$ | $0.1048$ | $0.3280$ | $0.5364$ | $0.7755$ | $1.1537$ | $1.4246$ |
| $n = 8$ | $0.02650$ | $0.1086$ | $0.3280$ | $0.5392$ | $0.7797$ | $1.1586$ | $1.4327$ |
| $n = 9$ | $0.02786$ | $0.1119$ | $0.3274$ | $0.5411$ | $0.7825$ | $1.1624$ | $1.4388$ |
| $n = 10$ | $0.02912$ | $0.1147$ | $0.3297$ | $0.5426$ | $0.7845$ | $1.1658$ | $1.4440$ |
| $n = 11$ | $0.03028$ | $0.1172$ | $0.3330$ | $0.5439$ | $0.7863$ | $1.1688$ | $1.4484$ |
| $n = 12$ | $0.03137$ | $0.1193$ | $0.3357$ | $0.5453$ | $0.7880$ | $1.1714$ | $1.4521$ |
| $n = 15$ | $0.03424$ | $0.1244$ | $0.3412$ | $0.5500$ | $0.7926$ | $1.1773$ | $1.4606$ |
| $n = 20$ | $0.03807$ | $0.1298$ | $0.3461$ | $0.5547$ | $0.7975$ | $1.1839$ | $1.4698$ |
| $n = 30$ | $0.04354$ | $0.1351$ | $0.3509$ | $0.5605$ | $0.8036$ | $1.1916$ | $1.4801$ |
| $n > 30$ | \multicolumn{7}{c}{$y_p - \frac{1}{6}n^{-1/2} + O(1/n),\text{ where } y_p^2 = \frac{1}{2}\ln(1/(1 - p))$} |
| $y_p =$ | $0.07089$ | $0.1601$ | $0.3793$ | $0.5887$ | $0.8326$ | $1.2239$ | $1.5174$ |

*(To extend this table, see Eqs. (25) and (26), and the answer to exercise 20.)*

$G_n(x)$ and $F_n(x)$ are expected to be observably different. On the other hand, large values of $n$ will tend to average out locally nonrandom behavior, and such undesirable behavior is a significant danger in most computer applications of random numbers; this makes a case for *smaller* values of $n$. A good compromise would be to take $n$ equal to, say, $1000$, and to make a fairly large number of calculations of $K_{1000}^+$ on different parts of a random sequence, thereby obtaining values
$$K_{1000}^+(1),\qquad K_{1000}^+(2),\qquad \dots,\qquad K_{1000}^+(r). \tag{14}$$
We can also apply the KS test *again* to *these* results: Let $F(x)$ now be the distribution function for $K_{1000}^+$, and determine the empirical distribution $F_r(x)$ obtained from the observed values in (14). Fortunately, the function $F(x)$ in this case is very simple; for a large value of $n$ like $n = 1000$, the distribution of $K_n^+$ is closely approximated by
$$F_\infty(x) = 1 - e^{-2x^2}, \qquad x \ge 0. \tag{15}$$

<!-- [Vol. 2 | Book Page 52 | PDF Page 64] -->

The same remarks apply to $K_n^-$, since $K_n^+$ and $K_n^-$ have the same expected behavior. *This method of using several tests for moderately large $n$, then combining the observations later in another KS test, will tend to detect both local and global nonrandom behavior.*

For example, the author conducted the following simple experiment while writing this chapter: The “maximum-of-5” test described in the next section was applied to a set of $1000$ uniform random numbers, yielding $200$ observations $X_1$, $X_2$, $\dots$, $X_{200}$ that were supposed to belong to the distribution $F(x) = x^5$ for $0 \le x \le 1$. The observations were divided into $20$ groups of $10$ each, and the statistic $K_{10}^+$ was computed for each group. The $20$ values of $K_{10}^+$ thus obtained led to the empirical distributions shown in Fig. 4. The smooth curve shown in each of the diagrams in Fig. 4 is the actual distribution the statistic $K_{10}^+$ should have. Figure 4(a) shows the empirical distribution of $K_{10}^+$ obtained from the sequence
$$Y_{n+1} = (3141592653Y_n + 2718281829) \bmod 2^{35}, \qquad U_n = Y_n / 2^{35},$$
and it is satisfactorily random. Part (b) of the figure came from the Fibonacci method; this sequence has *globally* nonrandom behavior—that is, it can be shown that the observations $X_n$ in the maximum-of-5 test do not have the correct distribution $F(x) = x^5$. Part (c) came from the notorious and impotent linear congruential sequence $Y_{n+1} = \bigl((2^{18} + 1)Y_n + 1\bigr) \bmod 2^{35}$, $U_n = Y_n / 2^{35}$.

The KS test applied to the data in Fig. 4 gives the results shown in (12). Referring to Table 2 for $n = 20$, we see that the values of $K_{20}^+$ and $K_{20}^-$ for Fig. 4(b) are almost suspect (they lie at about the $5$ percent and $88$ percent levels), but they are not quite bad enough to be rejected outright. The value of $K_{20}^-$ for Fig. 4(c) is, of course, completely out of line, so the maximum-of-5 test shows a definite failure of that random number generator.

We would expect the KS test in this experiment to have more difficulty locating global nonrandomness than local nonrandomness, since the basic observations in Fig. 4 were made on samples of only $10$ numbers each. If we were to take $20$ groups of $1000$ numbers each, part (b) would show a much more significant deviation. To illustrate this point, a *single* KS test was applied to all $200$ of the observations that led to Fig. 4, and the following results were obtained:
$$\begin{array}{cccc}
& \text{Fig. 4(a)} & \text{Fig. 4(b)} & \text{Fig. 4(c)} \\[4pt]
K_{200}^+ & 0.477 & 1.537 & 2.819 \\[2pt]
K_{200}^- & 0.817 & 0.194 & 0.058
\end{array} \tag{16}$$
The global nonrandomness of the Fibonacci generator has definitely been detected here.

We may summarize the Kolmogorov–Smirnov test as follows. We are given $n$ *independent observations* $X_1, \dots, X_n$ taken from some distribution specified by a *continuous* function $F(x)$. That is, $F(x)$ must be like the functions shown in Fig. 3(b) and 3(c), having no jumps like those in Fig. 3(a). The procedure explained just before Eqs. (13) is carried out on these observations, and we obtain

<!-- [Vol. 2 | Book Page 53 | PDF Page 65] -->

the statistics $K_n^+$ and $K_n^-$. These statistics should be distributed according to Table 2.

Some comparisons between the KS test and the $\chi^2$ test can now be made. In the first place, we should observe that the KS test may be used in conjunction with the $\chi^2$ test, to give a better procedure than the *ad hoc* method we mentioned when summarizing the $\chi^2$ test. (That is, there is a better way to proceed than to make three tests and to consider how many of the results were “suspect.”) Suppose we have made, say, $10$ independent $\chi^2$ tests on different parts of a random sequence, so that values $V_1, V_2, \dots, V_{10}$ have been obtained. It is not a good policy simply to count how many of the $V$’s are suspiciously large or small. This procedure will work in extreme cases, and very large or very small values may mean that the sequence has too much local nonrandomness; but a better general method would be to plot the empirical distribution of these $10$ values and to compare it to the correct distribution, which may be obtained from Table 1. The empirical distribution gives a clearer picture of the results of the $\chi^2$ tests, and in fact the statistics $K_{10}^+$ and $K_{10}^-$ could be determined from the empirical $\chi^2$ values as an indication of success or failure. With only $10$ values or even as many as $100$ this could all be done easily by hand, using graphical methods; with a larger number of $V$’s, a computer subroutine for calculating the chi-square distribution would be necessary. Notice that *all 20 of the observations in Fig. 4(c) fall between the 5 and 95 percent levels*, so we would not have regarded *any* of them as suspicious, individually; yet collectively the empirical distribution shows that these observations are not at all right.

An important difference between the KS test and the chi-square test is that the KS test applies to distributions $F(x)$ having no jumps, while the chi-square test applies to distributions having nothing but jumps (since all observations are divided into $k$ categories). The two tests are thus intended for different sorts of applications. Yet it is possible to apply the $\chi^2$ test even when $F(x)$ is continuous, if we divide the domain of $F(x)$ into $k$ parts and ignore all variations within each part. For example, if we want to test whether or not $U_1, U_2, \dots, U_n$ can be considered to come from the uniform distribution between zero and one, we want to test if they have the distribution $F(x) = x$ for $0 \le x \le 1$. This is a natural application for the KS test. But we might also divide up the interval from $0$ to $1$ into $k = 100$ equal parts, count how many $U$’s fall into each part, and apply the chi-square test with $99$ degrees of freedom. There are not many theoretical results available at the present time to compare the effectiveness of the KS test versus the chi-square test. The author has found some examples in which the KS test pointed out nonrandomness more clearly than the $\chi^2$ test, and others in which the $\chi^2$ test gave a more significant result. If, for example, the $100$ categories mentioned above are numbered $0, 1, \dots, 99$, and if the deviations from the expected values are positive in compartments $0$ to $49$ but negative in compartments $50$ to $99$, then the empirical distribution function will be much further from $F(x)$ than the $\chi^2$ value would indicate; but if the positive deviations occur in compartments $0, 2, \dots, 98$ and the negative ones occur in $1, 3, \dots, 99$, the empirical distribution function will tend to hug $F(x)$ much more closely. The

<!-- [Vol. 2 | Book Page 54 | PDF Page 66] -->

![Fig. 5. The KS tests applied to the same data as Fig. 2.](../../assets/vol2/fig_3_3_1_fig5.png)

kinds of deviations measured are therefore somewhat different. A $\chi^2$ test was applied to the $200$ observations that led to Fig. 4, with $k = 10$, and the respective values of $V$ were $9.4$, $17.7$, and $39.3$; so in this particular case the values were quite comparable to the KS values given in (16). Since the $\chi^2$ test is intrinsically less accurate, and since it requires comparatively large values of $n$, the KS test has several advantages when a continuous distribution is to be tested.

A further example will also be of interest. The data that led to Fig. 2 were chi-square statistics based on $n = 200$ observations of the maximum-of-$t$ criterion for $1 \le t \le 5$, with the range divided into $10$ equally probable parts. KS statistics $K_{200}^+$ and $K_{200}^-$ can be computed from exactly the same sets of $200$ observations, and the results can be tabulated in just the same way as we did in Fig. 2 (showing which KS values are beyond the $99$-percent level, etc.); the results in this case are shown in Fig. 5. Notice that Generator D (Lehmer’s original method) shows up very badly in Fig. 5, while chi-square tests *on the very same data* revealed no difficulty in Fig. 2; contrariwise, Generator E (the Fibonacci method) does not look so bad in Fig. 5. The good generators, A and B, passed all tests satisfactorily. The reasons for the discrepancies between Fig. 2 and Fig. 5 are primarily that (a) the number of observations, $200$, is really not large enough for a powerful test, and (b) the “reject,” “suspect,” “almost suspect” ranking criterion is itself suspect.

(Incidentally, it is not fair to blame Lehmer for using a “bad” random number generator in the 1940s, since his actual use of Generator D was quite valid. The ENIAC computer was a highly parallel machine, programmed by means of a plugboard; Lehmer set it up so that one of its accumulators was repeatedly multiplying its own contents by $23$ (modulo $10^8 + 1$), yielding a new value every few microseconds. Since this multiplier $23$ is too small, we

<!-- [Vol. 2 | Book Page 55 | PDF Page 67] -->

know that each value obtained by such a process is too strongly related to the preceding value to be considered sufficiently random; but the durations of time between actual *uses* of the values in the special accumulator by the accompanying program were comparatively long and subject to some fluctuation. So the effective multiplier was $23^k$ for large, *varying* values of $k$.)

**C. History, bibliography, and theory.** The chi-square test was introduced by Karl Pearson in 1900 [*Philosophical Magazine*, Series 5, **50**, 157–175]. Pearson’s important paper is regarded as one of the foundations of modern statistics, since before that time people would simply plot experimental results graphically and assert that they were correct. In his paper, Pearson gave several interesting examples of the previous misuse of statistics; and he also proved that certain runs at roulette (which he had experienced during two weeks at Monte Carlo in 1892) were so far from the expected frequencies that odds against the assumption of an honest wheel were some $10^{29}$ to one! A general discussion of the chi-square test and an extensive bibliography appear in the survey article by William G. Cochran, *Annals Math. Stat.* **23** (1952), 315–345.

Let us now consider a brief derivation of the theory behind the chi-square test. The exact probability that $Y_1 = y_1, \dots, Y_k = y_k$ is easily seen to be
$$\frac{n!}{y_1!\dots y_k!} p_1^{y_1}\dots p_k^{y_k}. \tag{17}$$
If we assume that $Y_s$ has the value $y_s$ with the Poisson probability
$$\frac{e^{-np_s}(np_s)^{y_s}}{y_s!},$$
and that the $Y$’s are independent, then $(Y_1, \dots, Y_k)$ will equal $(y_1, \dots, y_k)$ with probability
$$\prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!},$$
and $Y_1 + \cdots + Y_k$ will equal $n$ with probability
$$\sum_{\substack{y_1 + \cdots + y_k = n \\ y_1, \dots, y_k \ge 0}} \prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!} = \frac{e^{-n}n^n}{n!}.$$
If we assume that they are independent *except* for the condition $Y_1 + \cdots + Y_k = n$, the probability that $(Y_1, \dots, Y_k) = (y_1, \dots, y_k)$ is the quotient
$$\left(\prod_{s=1}^k \frac{e^{-np_s}(np_s)^{y_s}}{y_s!}\right) \bigg/ \left(\frac{e^{-n}n^n}{n!}\right),$$
which equals (17). *We may therefore regard the $Y$’s as independently Poisson distributed, except for the fact that they have a fixed sum.*

<!-- [Vol. 2 | Book Page 56 | PDF Page 68] -->

It is convenient to make a change of variables,
$$Z_s = \frac{Y_s - np_s}{\sqrt{np_s}}, \tag{18}$$
so that $V = Z_1^2 + \cdots + Z_k^2$. The condition $Y_1 + \cdots + Y_k = n$ is equivalent to requiring that
$$\sqrt{p_1}\,Z_1 + \cdots + \sqrt{p_k}\,Z_k = 0. \tag{19}$$
Let us consider the $(k - 1)$-dimensional space $S$ of all vectors $(Z_1, \dots, Z_k)$ such that (19) holds. For large values of $n$, each $Z_s$ has approximately the normal distribution (see exercise 1.2.10–15); therefore points in a differential volume $dz_2\dots dz_k$ of $S$ occur with probability *approximately* proportional to $\exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)$. (It is at this point in the derivation that the chi-square method becomes only an approximation for large $n$.) The probability that $V \le v$ is now
$$\frac{\int_{(z_1, \dots, z_k)\text{ in }S\text{ and }z_1^2 + \cdots + z_k^2 \le v} \exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)\,dz_2\dots dz_k}{\int_{(z_1, \dots, z_k)\text{ in }S} \exp\bigl(-(z_1^2 + \cdots + z_k^2)/2\bigr)\,dz_2\dots dz_k}. \tag{20}$$
Since the hyperplane (19) passes through the origin of $k$-dimensional space, the numerator in (20) is an integration over the interior of a $(k - 1)$-dimensional hypersphere centered at the origin. An appropriate transformation to generalized polar coordinates with radius $\chi$ and angles $\omega_1, \dots, \omega_{k-2}$ transforms (20) into
$$\frac{\int_{\chi^2 \le v} e^{-\chi^2/2} \chi^{k-2} f(\omega_1, \dots, \omega_{k-2})\,d\chi\,d\omega_1\dots d\omega_{k-2}}{\int e^{-\chi^2/2} \chi^{k-2} f(\omega_1, \dots, \omega_{k-2})\,d\chi\,d\omega_1\dots d\omega_{k-2}}$$
for some function $f$ (see exercise 15); then integration over the angles $\omega_1, \dots, \omega_{k-2}$ gives a constant factor that cancels from numerator and denominator. We finally obtain the formula
$$\frac{\int_0^{\sqrt{v}} e^{-\chi^2/2} \chi^{k-2}\,d\chi}{\int_0^\infty e^{-\chi^2/2} \chi^{k-2}\,d\chi} \tag{21}$$
for the approximate probability that $V \le v$.

Our derivation of (21) uses the symbol $\chi$ to stand for the radial length, just as Pearson did in his original paper; this is how the $\chi^2$ test got its name. Substituting $t = \chi^2/2$, the integrals can be expressed in terms of the incomplete gamma function, which we discussed in Section 1.2.11.3:
$$\lim_{n\to\infty} \Pr(V \le v) = \gamma\Bigl(\frac{k - 1}{2}, \frac{v}{2}\Bigr) \Big/ \Gamma\Bigl(\frac{k - 1}{2}\Bigr). \tag{22}$$
This is the definition of the chi-square distribution with $k - 1$ degrees of freedom.

We now turn to the KS test. In 1933, A. N. Kolmogorov proposed a test based on the statistic
$$K_n = \sqrt{n} \max_{-\infty < x < +\infty} \bigl|F_n(x) - F(x)\bigr| = \max(K_n^+, K_n^-). \tag{23}$$

<!-- [Vol. 2 | Book Page 57 | PDF Page 69] -->

N. V. Smirnov discussed several modifications of this test in 1939, including the individual examination of $K_n^+$ and $K_n^-$ as we have suggested above. There is a large family of similar tests, but the $K_n^+$ and $K_n^-$ statistics seem to be most convenient for computer application. A comprehensive review of the literature concerning KS tests and their generalizations, including an extensive bibliography, appears in a monograph by J. Durbin, *Regional Conf. Series on Applied Math.* **9** (SIAM, 1973).

To study the distribution of $K_n^+$ and $K_n^-$, we begin with the following basic fact: *If $X$ is a random variable with the continuous distribution $F(x)$, then $F(X)$ is a uniformly distributed real number between $0$ and $1$.* To prove this, we need only verify that if $0 \le y \le 1$ we have $F(X) \le y$ with probability $y$. Since $F$ is continuous, $F(x_0) = y$ for some $x_0$; thus the probability that $F(X) \le y$ is the probability that $X \le x_0$. By definition, the latter probability is $F(x_0)$, that is, it is $y$.

Let $Y_j = nF(X_j)$, for $1 \le j \le n$, where the $X$’s have been sorted as in Step 2 preceding Eq. (13). Then the variables $Y_j$ are essentially the same as independent, uniformly distributed random numbers between $0$ and $n$ that have been sorted into nondecreasing order, $Y_1 \le Y_2 \le \cdots \le Y_n$; and the first equation of (13) may be transformed into
$$K_n^+ = \frac{1}{\sqrt{n}} \max(1 - Y_1, 2 - Y_2, \dots, n - Y_n).$$
If $0 \le t \le n$, the probability that $K_n^+ \le t/\sqrt{n}$ is therefore the probability that $Y_j \ge j - t$ for $1 \le j \le n$. This is not hard to express in terms of $n$-dimensional integrals,
$$\frac{\int_{\alpha_n}^n dy_n \int_{\alpha_{n-1}}^{y_n} dy_{n-1} \dots \int_{\alpha_1}^{y_2} dy_1}{\int_0^n dy_n \int_0^{y_n} dy_{n-1} \dots \int_0^{y_2} dy_1}, \qquad \text{where} \qquad \alpha_j = \max(j - t, 0). \tag{24}$$
The denominator here is immediately evaluated: It is found to be $n^n / n!$, which makes sense since the hypercube of all vectors $(y_1, y_2, \dots, y_n)$ with $0 \le y_j < n$ has volume $n^n$, and it can be divided into $n!$ equal parts corresponding to each possible ordering of the $y$’s. The integral in the numerator is a little more difficult, but it yields to the attack suggested in exercise 17, and we get the general formulas
$$\begin{aligned}
\Pr\Bigl(K_n^+ \le \frac{t}{\sqrt{n}}\Bigr) &= \frac{t}{n^n} \sum_{0 \le k \le t} \binom{n}{k} (k - t)^k (t + n - k)^{n-k-1} \tag{25} \\[4pt]
&= 1 - \frac{t}{n^n} \sum_{t < k \le n} \binom{n}{k} (k - t)^k (t + n - k)^{n-k-1}. \tag{26}
\end{aligned}$$
The distribution of $K_n^-$ is exactly the same. Equation (26) was first obtained by N. V. Smirnov [*Uspekhi Mat. Nauk* **10** (1944), 176–206]; see also Z. W. Birnbaum and Fred H. Tingey, *Annals Math. Stat.* **22** (1951), 592–596. Smirnov

<!-- [Vol. 2 | Book Page 58 | PDF Page 70] -->

derived the asymptotic formula
$$\Pr(K_n^+ \le s) = 1 - e^{-2s^2}\Bigl(1 - \frac{2}{3}s/\sqrt{n} + O(1/n)\Bigr) \tag{27}$$
for all fixed $s \ge 0$; this yields the approximations for large $n$ that appear in Table 2.

Abel’s binomial theorem, Eq. 1.2.6–(16), shows the equivalence of (25) and (26). We can extend Table 2 using either formula, but there is an interesting tradeoff: Although the sum in (25) has only about $s\sqrt{n}$ terms, when $s = t/\sqrt{n}$ is given, it must be evaluated with multiple-precision arithmetic, because the terms are large and their leading digits cancel out. No such problem arises in (26), since its terms are all positive; but (26) has $n - s\sqrt{n}$ terms.

### EXERCISES

**1.** [*00*] What line of the chi-square table should be used to check whether or not the value $V = 7\frac{7}{48}$ of Eq. (5) is improbably high?

**2.** [*20*] If two dice are “loaded” so that, on one die, the value $1$ will turn up exactly twice as often as any of the other values, and the other die is similarly biased towards $6$, compute the probability $p_s$ that a total of exactly $s$ will appear on the two dice, for $2 \le s \le 12$.

▶ **3.** [*23*] Some dice that were loaded as described in the previous exercise were rolled $144$ times, and the following values were observed:
$$\begin{array}{rccccccccccc}
\text{value of } s = & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\[2pt]
\text{observed number, } Y_s = & 2 & 6 & 10 & 16 & 18 & 32 & 20 & 13 & 16 & 9 & 2
\end{array}$$
Apply the chi-square test to *these* values, using the probabilities in (1), pretending that the dice are not in fact known to be faulty. Does the chi-square test detect the bad dice? If not, explain why not.

▶ **4.** [*23*] The author actually obtained the data in experiment 1 of (9) by simulating dice in which one was normal, the other was loaded so that it always turned up $1$ or $6$. (The latter two possibilities were equally probable.) Compute the probabilities that replace (1) in this case, and by using a chi-square test decide if the results of that experiment are consistent with the dice being loaded in this way.

**5.** [*22*] Let $F(x)$ be the uniform distribution, Fig. 3(b). Find $K_{20}^+$ and $K_{20}^-$ for the following $20$ observations:
$$\begin{array}{cccccccccc}
0.414, & 0.732, & 0.236, & 0.162, & 0.259, & 0.442, & 0.189, & 0.693, & 0.098, & 0.302, \\
0.442, & 0.434, & 0.141, & 0.017, & 0.318, & 0.869, & 0.772, & 0.678, & 0.354, & 0.718,
\end{array}$$
and state whether these observations are significantly different from the expected behavior with respect to either of these two tests.

**6.** [*M20*] Consider $F_n(x)$, as given in Eq. (10), for fixed $x$. What is the probability that $F_n(x) = s/n$, given an integer $s$? What is the mean value of $F_n(x)$? What is the standard deviation?

**7.** [*M15*] Show that $K_n^+$ and $K_n^-$ can never be negative. What is the largest possible value $K_n^+$ can have?

**8.** [*00*] The text describes an experiment in which $20$ values of the statistic $K_{10}^+$ were obtained in the study of a random sequence. These values were plotted, to obtain

<!-- [Vol. 2 | Book Page 59 | PDF Page 71] -->

Fig. 4, and a KS statistic was computed from the resulting graph. Why were the table entries for $n = 20$ used to study the resulting statistic, instead of the table entries for $n = 10$?

▶ **9.** [*20*] The experiment described in the text consisted of plotting $20$ values of $K_{10}^+$, computed from the maximum-of-5 test applied to different parts of a random sequence. We could have computed also the corresponding $20$ values of $K_{10}^-$; since $K_{10}^-$ has the same distribution as $K_{10}^+$, we could lump together the $40$ values thus obtained (that is, $20$ of the $K_{10}^+$’s and $20$ of the $K_{10}^-$’s), and a KS test could be applied so that we would get new values $K_{40}^+$, $K_{40}^-$. Discuss the merits of this idea.

▶ **10.** [*20*] Suppose a chi-square test is done by making $n$ observations, and the value $V$ is obtained. Now we repeat the test on these same $n$ observations over again (getting, of course, the same results), and we put together the data from both tests, regarding it as a single chi-square test with $2n$ observations. (This procedure violates the text’s stipulation that all of the observations must be independent of one another.) How is the second value of $V$ related to the first one?

**11.** [*10*] Solve exercise 10 substituting the KS test for the chi-square test.

**12.** [*M28*] Suppose a chi-square test is made on a set of $n$ observations, assuming that $p_s$ is the probability that each observation falls into category $s$; but suppose that in actual fact the observations have probability $q_s \ne p_s$ of falling into category $s$. (See exercise 3.) We would, of course, like the chi-square test to detect the fact that the $p_s$ assumption was incorrect. Show that this *will* happen, if $n$ is large enough. Prove also the analogous result for the KS test.

**13.** [*M24*] Prove that Eqs. (13) are equivalent to Eqs. (11).

▶ **14.** [*HM26*] Let $Z_s$ be given by Eq. (18). Show directly by using Stirling’s approximation that the multinomial probability
$$n!\,p_1^{Y_1}\dots p_k^{Y_k}/Y_1!\dots Y_k! = e^{-V/2}/\sqrt{(2n\pi)^{k-1}p_1\dots p_k} + O(n^{-k/2}),$$
if $Z_1, Z_2, \dots, Z_k$ are bounded as $n \to \infty$. (This idea leads to a proof of the chi-square test that is much closer to “first principles,” and requires less handwaving, than the derivation in the text.)

**15.** [*HM24*] Polar coordinates in two dimensions are conventionally defined by the equations $x = r\cos\theta$ and $y = r\sin\theta$. For the purposes of integration, we have $dx\,dy = r\,dr\,d\theta$. More generally, in $n$-dimensional space we can let
$$x_k = r\sin\theta_1\dots\sin\theta_{k-1}\cos\theta_k, \quad 1 \le k < n, \qquad \text{and} \qquad x_n = r\sin\theta_1\dots\sin\theta_{n-1}.$$
Show that in this case
$$dx_1\,dx_2\dots dx_n = |r^{n-1}\sin^{n-2}\theta_1\dots\sin\theta_{n-2}\,dr\,d\theta_1\dots d\theta_{n-1}|.$$

▶ **16.** [*HM35*] Generalize Theorem 1.2.11.3A to find the value of
$$\gamma(x + 1, x + z\sqrt{2x} + y)/\Gamma(x + 1),$$
for large $x$ and fixed $y, z$. Disregard terms of the answer that are $O(1/x)$. Use this result to find the approximate solution, $t$, to the equation
$$\gamma\Bigl(\frac{\nu}{2}, \frac{t}{2}\Bigr) \Big/ \Gamma\Bigl(\frac{\nu}{2}\Bigr) = p,$$
for large $\nu$ and fixed $p$, thereby accounting for the asymptotic formulas indicated in Table 1. [*Hint:* See exercise 1.2.11.3–8.]

<!-- [Vol. 2 | Book Page 60 | PDF Page 72] -->

**17.** [*HM26*] Let $t$ be a fixed real number. For $0 \le k \le n$, let
$$P_{nk}(x) = \int_{n-t}^x dx_n \int_{n-1-t}^{x_n} dx_{n-1} \dots \int_{k+1-t}^{x_{k+2}} dx_{k+1} \int_0^{x_{k+1}} dx_k \dots \int_0^{x_2} dx_1;$$
by convention, let $P_{00}(x) = 1$. Prove the following relations:
- a) $\displaystyle P_{nk}(x) = \int_n^{x+t} dx_n \int_{n-1}^{x_n} dx_{n-1} \dots \int_{k+1}^{x_{k+2}} dx_{k+1} \int_t^{x_{k+1}} dx_k \dots \int_t^{x_2} dx_1$.
- b) $P_{n0}(x) = (x + t)^n/n! - (x + t)^{n-1}/(n - 1)!$.
- c) $\displaystyle P_{nk}(x) - P_{n(k-1)}(x) = \frac{(k - t)^k}{k!} P_{(n-k)0}(x - k)$, if $1 \le k \le n$.
- d) Obtain a general formula for $P_{nk}(x)$, and apply it to the evaluation of Eq. (24).

**18.** [*M20*] Give a “simple” reason why $K_n^-$ has the same probability distribution as $K_n^+$.

**19.** [*HM48*] Develop tests, analogous to the Kolmogorov–Smirnov test, for use with multivariate distributions $F(x_1, \dots, x_r) = \Pr(X_1 \le x_1, \dots, X_r \le x_r)$. (Such procedures could be used, for example, in place of the “serial test” in the next section.)

**20.** [*HM41*] Deduce further terms of the asymptotic behavior of the KS distribution, extending (27).

**21.** [*M40*] Although the text states that the KS test should be applied only when $F(x)$ is a continuous distribution function, it is, of course, possible to try to compute $K_n^+$ and $K_n^-$ even when the distribution has jumps. Analyze the probable behavior of $K_n^+$ and $K_n^-$ for various discontinuous distributions $F(x)$. Compare the effectiveness of the resulting statistical test with the chi-square test on several samples of random numbers.

**22.** [*HM46*] Investigate the “improved” KS test suggested in the answer to exercise 6.

**23.** [*M22*] (T. Gonzalez, S. Sahni, and W. R. Franta.) (a) Suppose that the maximum value in formula (13) for the KS statistic $K_n^+$ occurs at a given index $j$ where $\lfloor nF(X_j) \rfloor = k$. Prove that $F(X_j) = \max_{1 \le i \le n}\{F(X_i) \mid \lfloor nF(X_i) \rfloor = k\}$. (b) Design an algorithm that calculates $K_n^+$ and $K_n^-$ in $O(n)$ steps (without sorting).

▶ **24.** [*40*] Experiment with various probability distributions $(p, q, r)$ on three categories, where $p + q + r = 1$, by computing the exact distribution of the chi-square statistic $V$ for various $n$, thereby determining how accurate an approximation the chi-square distribution with two degrees of freedom really is.

**25.** [*HM26*] Suppose $Y_i = \sum_{j=1}^n a_{ij}X_j + \mu_i$ for $1 \le i \le m$, where $X_1, \dots, X_n$ are independent random variables with mean zero and unit variance, and the matrix $A = (a_{ij})$ has rank $n$.
- a) Express the covariance matrix $C = (c_{ij})$, where $c_{ij} = \text{E}(Y_i - \mu_i)(Y_j - \mu_j)$, in terms of the matrix $A$.
- b) Prove that if $\bar{C} = (\bar{c}_{ij})$ is any matrix such that $C\bar{C}C = C$, the statistic
$$W = \sum_{i=1}^m \sum_{j=1}^m (Y_i - \mu_i)(Y_j - \mu_j)\bar{c}_{ij}$$
is equal to $X_1^2 + \cdots + X_n^2$. [Consequently, if the $X_j$ have the normal distribution, $W$ has the chi-square distribution with $n$ degrees of freedom.]
