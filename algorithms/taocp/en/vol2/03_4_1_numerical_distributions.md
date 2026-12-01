<!-- [Vol. 2 | Book Page 119 | PDF Page 131] -->

## 3.4. OTHER TYPES OF RANDOM QUANTITIES

WE HAVE NOW SEEN how to make a computer generate a sequence of numbers $U_0$, $U_1$, $U_2$, $\ldots$ that behaves as if each number were independently selected at random between zero and one with the uniform distribution. Applications of random numbers often call for other kinds of distributions, however; for example, if we want to make a random choice from among $k$ alternatives, we want a random *integer* between $1$ and $k$. If some simulation process calls for a random waiting time between occurrences of independent events, a random number with the *exponential distribution* is desired. Sometimes we don't even want random *numbers* — we want a random *permutation* (a random arrangement of $n$ objects) or a random *combination* (a random choice of $k$ objects from a collection of $n$).

In principle, any of these other random quantities can be obtained from the uniform deviates $U_0$, $U_1$, $U_2$, $\ldots$; people have devised a number of important "random tricks" for the efficient transformation of uniform deviates. A study of these techniques also gives us insight into the proper use of random numbers in any Monte Carlo application.

It is conceivable that someday somebody will invent a random number generator that produces one of these other random quantities *directly*, instead of getting it indirectly via the uniform distribution. But no direct methods have as yet proved to be practical, except for the "random bit" generator described in Section 3.2.2. (See also exercise 3.4.1–31, where the uniform distribution is used primarily for initialization, after which the method is almost entirely direct.)

The discussion in the following section assumes the existence of a random sequence of uniformly distributed real numbers between zero and one. A new uniform deviate $U$ is generated whenever we need it. These numbers are usually represented in a computer word with the radix point assumed at the left.

### 3.4.1. Numerical Distributions

This section summarizes the best techniques known for producing numbers from various important distributions. Many of the methods were originally suggested by John von Neumann in the early 1950s, and they have gradually been improved upon by other people, notably George Marsaglia, J. H. Ahrens, and U. Dieter.

**A. Random choices from a finite set.** The simplest and most common type of distribution required in practice is a random *integer*. An integer between $0$ and $7$ can be extracted from three bits of $U$ on a binary computer; in such a case, these bits should be extracted from the *most significant* (left-hand) part of the computer word, since the least significant bits produced by many random number generators are not sufficiently random. (See the discussion in Section 3.2.1.1.)

In general, to get a random integer $X$ between $0$ and $k - 1$, we can *multiply* by $k$, and let $X = \lfloor kU \rfloor$. On `MIX`, we would write
$$
\begin{aligned}
\texttt{LDA}\quad &\texttt{U} \\
\texttt{MUL}\quad &\texttt{K}
\end{aligned}
\tag{1}
$$

<!-- [Vol. 2 | Book Page 120 | PDF Page 132] -->
and after these two instructions have been executed the desired integer will appear in register A. If a random integer between $1$ and $k$ is desired, we add one to this result. (The instruction "`INCA 1`" would follow (1).)

This method gives each integer with nearly equal probability. There is a slight error because the computer word size is finite (see exercise 2); but the error is quite negligible if $k$ is small, for example if $k/m < 1/10000$.

In a more general situation we might want to give different weights to different integers. Suppose that the value $X = x_1$ is to be obtained with probability $p_1$, and $X = x_2$ with probability $p_2$, $\ldots$, $X = x_k$ with probability $p_k$. We can generate a uniform number $U$ and let
$$
X = \begin{cases}
x_1, & \text{if } 0 \le U < p_1; \\
x_2, & \text{if } p_1 \le U < p_1 + p_2; \\
\;\vdots \\
x_k, & \text{if } p_1 + p_2 + \cdots + p_{k-1} \le U < 1.
\end{cases}
\tag{2}
$$
(Note that $p_1 + p_2 + \cdots + p_k = 1$.)

There is a "best possible" way to do the comparisons of $U$ against various values of $p_1 + p_2 + \cdots + p_s$, as implied in (2); this situation is discussed in Section 2.3.4.5. Special cases can be handled by more efficient methods; for example, to obtain one of the eleven values $2, 3, \ldots, 12$ with the respective "dice" probabilities $\frac{1}{36}, \frac{2}{36}, \ldots, \frac{6}{36}, \ldots, \frac{2}{36}, \frac{1}{36}$, we could compute two independent random integers between $1$ and $6$ and add them together.

However, there is actually a faster way to select $x_1, \ldots, x_k$ with arbitrarily given probabilities, based on an ingenious approach introduced by A. J. Walker [*Electronics Letters* **10**, 8 (1974), 127–128; *ACM Trans. Math. Software* **3** (1977), 253–256]. Suppose we form $kU$ and consider the integer part $K = \lfloor kU \rfloor$ and fraction part $V = (kU) \bmod 1$ separately; for example, after the code (1) we will have $K$ in register A and $V$ in register X. Then we can always obtain the desired distribution by doing the operations
$$
\text{if}\quad V < P_K \quad\text{then}\quad X \leftarrow x_{K+1} \quad\text{otherwise}\quad X \leftarrow Y_K, \tag{3}
$$
for some appropriate tables $(P_0, \ldots, P_{k-1})$ and $(Y_0, \ldots, Y_{k-1})$. Exercise 7 shows how such tables can be computed in general. Walker's method is sometimes called the method of "aliases."

On a binary computer it is usually helpful to assume that $k$ is a power of $2$, so that multiplication can be replaced by shifting; this can be done without loss of generality by introducing additional $x$'s that occur with probability zero. For example, let's consider dice again; suppose we want $X = j$ to occur with the following $16$ probabilities:
$$
\begin{array}{r@{\;=\;}cccccccccccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[4pt]
p_j & 0 & 0 & \frac{1}{36} & \frac{2}{36} & \frac{3}{36} & \frac{4}{36} & \frac{5}{36} & \frac{6}{36} & \frac{5}{36} & \frac{4}{36} & \frac{3}{36} & \frac{2}{36} & \frac{1}{36} & 0 & 0 & 0
\end{array}
$$

<!-- [Vol. 2 | Book Page 121 | PDF Page 133] -->
We can do this using (3), if $k = 16$ and $x_{j+1} = j$ for $0 \le j < 16$, and if the $P$ and $Y$ tables are set up as follows:
$$
\begin{array}{r@{\;=\;}cccccccccccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[4pt]
P_j & 0 & 0 & \frac{4}{9} & \frac{8}{9} & 1 & \frac{7}{9} & 1 & 1 & 1 & \frac{7}{9} & \frac{7}{9} & \frac{8}{9} & \frac{4}{9} & 0 & 0 & 0 \\[4pt]
Y_j & 5 & 9 & 7 & 4 & * & 6 & * & * & * & 8 & 4 & 7 & 10 & 6 & 7 & 8
\end{array}
$$
(When $P_j = 1$, $Y_j$ is not used.) For example, the value $7$ occurs with probability $\frac{1}{16} \cdot ((1 - P_2) + P_7 + (1 - P_{11}) + (1 - P_{14})) = \frac{6}{36}$ as required. It is a peculiar way to throw dice, but the results are indistinguishable from the real thing.

The probabilities $p_j$ can be represented implicitly by nonnegative weights $w_1$, $w_2$, $\ldots$, $w_k$; if we denote the sum of the weights by $W$, then $p_j = w_j / W$. In many applications the individual weights vary dynamically. Matias, Vitter, and Ni [*SODA* **4** (1993), 361–370] have shown how to update a weight and generate $X$ in constant expected time.

**B. General methods for continuous distributions.** The most general real-valued distribution can be expressed in terms of its "distribution function" $F(x)$, which specifies the probability that a random quantity $X$ will not exceed $x$:
$$
F(x) = \Pr(X \le x). \tag{4}
$$
This function always increases monotonically from zero to one; that is,
$$
F(x_1) \le F(x_2), \quad \text{if } x_1 \le x_2; \qquad F(-\infty) = 0, \qquad F(+\infty) = 1. \tag{5}
$$
Examples of distribution functions are given in Section 3.3.1, Fig. 3. If $F(x)$ is continuous and strictly increasing (so that $F(x_1) < F(x_2)$ when $x_1 < x_2$), it takes on all values between zero and one, and there is an *inverse function* $F^{[-1]}(y)$ such that, for $0 < y < 1$,
$$
y = F(x) \qquad \text{if and only if} \qquad x = F^{[-1]}(y). \tag{6}
$$
In general, when $F(x)$ is continuous and strictly increasing, we can compute a random quantity $X$ with distribution $F(x)$ by setting
$$
X = F^{[-1]}(U), \tag{7}
$$
where $U$ is uniform. This works because the probability that $X \le x$ is the probability that $F^{[-1]}(U) \le x$, namely the probability that $U \le F(x)$, namely $F(x)$.

The problem now reduces to one of numerical analysis, namely to find good methods for evaluating $F^{[-1]}(U)$ to the desired accuracy. Numerical analysis lies outside the scope of this seminumerical book; yet a number of important shortcuts are available to speed up the general approach of (7), and we will consider them here.

In the first place, if $X_1$ is a random variable having the distribution $F_1(x)$ and if $X_2$ is an independent random variable with the distribution $F_2(x)$, then
$$
\begin{aligned}
\max(X_1, X_2) \quad &\text{has the distribution} \quad F_1(x)F_2(x), \\
\min(X_1, X_2) \quad &\text{has the distribution} \quad F_1(x) + F_2(x) - F_1(x)F_2(x).
\end{aligned}
\tag{8}
$$

<!-- [Vol. 2 | Book Page 122 | PDF Page 134] -->
(See exercise 4.) For example, a uniform deviate $U$ has the distribution $F(x) = x$, for $0 \le x \le 1$; if $U_1$, $U_2$, $\ldots$, $U_t$ are independent uniform deviates, then $\max(U_1, U_2, \ldots, U_t)$ has the distribution function $F(x) = x^t$, for $0 < x \le 1$. This formula is the basis of the "maximum-of-$t$ test" given in Section 3.3.2; the inverse function is $F^{[-1]}(y) = \sqrt[t]{y}$. In the special case $t = 2$, we see therefore that the two formulas
$$
X = \sqrt{U} \qquad \text{and} \qquad X = \max(U_1, U_2) \tag{9}
$$
will give equivalent distributions to the random variable $X$, although this is not obvious at first glance. We need not take the square root of a uniform deviate.

The number of tricks like this is endless: *Any* algorithm that employs random numbers as input will give a random quantity with *some* distribution as output. The problem is to find general methods for constructing the algorithm, given the distribution function of the output. Instead of discussing such methods in purely abstract terms, we shall study how they can be applied in important cases.

**C. The normal distribution.** Perhaps the most important nonuniform, continuous distribution is the *normal distribution with mean zero and standard deviation one:*
$$
F(x) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^x e^{-t^2/2}\,dt. \tag{10}
$$
The significance of this distribution was indicated in Section 1.2.10. In this case the inverse function $F^{[-1]}$ is not especially easy to compute; but we shall see that several other techniques are available.

1) *The polar method*, due to G. E. P. Box, M. E. Muller, and G. Marsaglia. (See *Annals Math. Stat.* **29** (1958), 610–611; and Boeing Scientific Res. Lab. report D1-82-0203 (1962).)

**Algorithm P** (*Polar method for normal deviates*). This algorithm calculates two independent normally distributed variables, $X_1$ and $X_2$.

- **P1.** [Get uniform variables.] Generate two independent random variables, $U_1$ and $U_2$, uniformly distributed between zero and one. Set $V_1 \leftarrow 2U_1 - 1$, $V_2 \leftarrow 2U_2 - 1$. (Now $V_1$ and $V_2$ are uniformly distributed between $-1$ and $+1$. On most computers it will be preferable to have $V_1$ and $V_2$ represented in floating point form.)
- **P2.** [Compute $S$.] Set $S \leftarrow V_1^2 + V_2^2$.
- **P3.** [Is $S \ge 1$?] If $S \ge 1$, return to step P1. (Steps P1 through P3 are executed $1.27$ times on the average, with a standard deviation of $0.587$; see exercise 6.)
- **P4.** [Compute $X_1, X_2$.] Set $X_1, X_2$ as follows:
$$
X_1 = V_1 \sqrt{\frac{-2 \ln S}{S}}, \qquad X_2 = V_2 \sqrt{\frac{-2 \ln S}{S}}. \tag{11}
$$
These are the normally distributed variables desired. $\blacksquare$

<!-- [Vol. 2 | Book Page 123 | PDF Page 135] -->
To prove the validity of this method, we use elementary analytic geometry and calculus: If $S < 1$ in step P3, the point in the plane with Cartesian coordinates $(V_1, V_2)$ is a random point uniformly distributed inside the unit circle. Transforming to polar coordinates $V_1 = R \cos \Theta$, $V_2 = R \sin \Theta$, we find
$$
S = R^2, \quad X_1 = \sqrt{-2 \ln S} \cos \Theta, \quad X_2 = \sqrt{-2 \ln S} \sin \Theta.
$$
Using also the polar coordinates $X_1 = R' \cos \Theta'$, $X_2 = R' \sin \Theta'$, we find that $\Theta' = \Theta$ and $R' = \sqrt{-2 \ln S}$. It is clear that $R'$ and $\Theta'$ are independent, since $R$ and $\Theta$ are independent inside the unit circle. Also, $\Theta'$ is uniformly distributed between $0$ and $2\pi$; and the probability that $R' \le r$ is the probability that $-2 \ln S \le r^2$, namely the probability that $S \ge e^{-r^2/2}$. This equals $1 - e^{-r^2/2}$, since $S = R^2$ is uniformly distributed between zero and one. The probability that $R'$ lies between $r$ and $r + dr$ is therefore the differential of $1 - e^{-r^2/2}$, namely $r e^{-r^2/2}\,dr$. Similarly, the probability that $\Theta'$ lies between $\theta$ and $\theta + d\theta$ is $(1/2\pi)\,d\theta$. The joint probability that $X_1 \le x_1$ and that $X_2 \le x_2$ now can be computed; it is
$$
\begin{aligned}
\int_{\{(r,\theta) \mid r\cos\theta \le x_1,\, r\sin\theta \le x_2\}} \frac{1}{2\pi} e^{-r^2/2} r\,dr\,d\theta \\
&= \frac{1}{2\pi} \int_{\{(x,y) \mid x \le x_1,\, y \le x_2\}} e^{-(x^2+y^2)/2}\,dx\,dy \\
&= \left( \sqrt{\frac{1}{2\pi}} \int_{-\infty}^{x_1} e^{-x^2/2}\,dx \right) \left( \sqrt{\frac{1}{2\pi}} \int_{-\infty}^{x_2} e^{-y^2/2}\,dy \right).
\end{aligned}
$$
This proves that $X_1$ and $X_2$ are independent and normally distributed, as desired.

2) *The rectangle-wedge-tail method*, introduced by G. Marsaglia. Here we use the function
$$
F(x) = \operatorname{erf}(x/\sqrt{2}\,) = \sqrt{\frac{2}{\pi}} \int_0^x e^{-t^2/2}\,dt, \qquad x \ge 0, \tag{12}
$$
which gives the distribution of the *absolute value* of a normal deviate. After $X$ has been computed according to distribution (12), we will attach a random sign to its value, and this will make it a true normal deviate.

The rectangle-wedge-tail approach is based on several important general techniques that we shall explore as we develop the algorithm. The first key idea is to regard $F(x)$ as a *mixture* of several other functions, namely to write
$$
F(x) = p_1 F_1(x) + p_2 F_2(x) + \cdots + p_n F_n(x), \tag{13}
$$
where $F_1$, $F_2$, $\ldots$, $F_n$ are appropriate distributions and $p_1$, $p_2$, $\ldots$, $p_n$ are nonnegative probabilities that sum to $1$. If we generate a random variable $X$ by choosing distribution $F_j$ with probability $p_j$, it is easy to see that $X$ will have distribution $F$ overall. Some of the distributions $F_j(x)$ may be rather difficult to handle, even harder than $F$ itself, but we can usually arrange things so that the

<!-- [Vol. 2 | Book Page 124 | PDF Page 136] -->

![Fig. 9. The density function divided into 31 parts. The area of each part represents the average number of times a random number with that density is to be computed.](../../assets/vol2/fig_03_09_density_31_parts.png)

**Fig. 9.** The density function divided into 31 parts. The area of each part represents the average number of times a random number with that density is to be computed.

probability $p_j$ is very small in that case. Most of the distributions $F_j(x)$ will be quite easy to accommodate, since they will be trivial modifications of the uniform distribution. The resulting method yields an extremely efficient program, since its *average* running time is very small.

It is easier to understand the method if we work with the *derivatives* of the distributions instead of the distributions themselves. Let
$$
f(x) = F'(x), \qquad f_j(x) = F_j'(x)
$$
be the *density functions* of the probability distributions. Equation (13) becomes
$$
f(x) = p_1 f_1(x) + p_2 f_2(x) + \cdots + p_n f_n(x). \tag{14}
$$
Each $f_j(x)$ is $\ge 0$, and the total area under the graph of $f_j(x)$ is $1$; so there is a convenient graphical way to display the relation (14): The area under $f(x)$ is divided into $n$ parts, with the part corresponding to $f_j(x)$ having area $p_j$. See Fig. 9, which illustrates the situation in the case of interest to us here, with $f(x) = F'(x) = \sqrt{2/\pi}\,e^{-x^2/2}$; the area under this curve has been divided into $n = 31$ parts. There are $15$ rectangles, which represent $p_1 f_1(x)$, $\ldots$, $p_{15} f_{15}(x)$; there are $15$ wedge-shaped pieces, which represent $p_{16} f_{16}(x)$, $\ldots$, $p_{30} f_{30}(x)$; and the remaining part $p_{31} f_{31}(x)$ is the "tail," namely the entire graph of $f(x)$ for $x \ge 3$.

The rectangular parts $f_1(x)$, $\ldots$, $f_{15}(x)$ represent *uniform distributions*. For example, $f_3(x)$ represents a random variable uniformly distributed between $\frac{2}{5}$ and $\frac{3}{5}$. The altitude of $p_j f_j(x)$ is $f(j/5)$, hence the area of the $j$th rectangle is
$$
p_j = \frac{1}{5} f(j/5) = \sqrt{\frac{2}{25\pi}}\,e^{-j^2/50}, \qquad \text{for } 1 \le j \le 15. \tag{15}
$$
In order to generate such rectangular portions of the distribution, we simply compute
$$
X = \tfrac{1}{5}U + S, \tag{16}
$$

<!-- [Vol. 2 | Book Page 125 | PDF Page 137] -->

![Fig. 10. Density functions for which Algorithm L may be used to generate random numbers.](../../assets/vol2/fig_03_10_nearly_linear_densities.png)

**Fig. 10.** Density functions for which Algorithm L may be used to generate random numbers.

where $U$ is uniform and $S$ takes the value $(j - 1)/5$ with probability $p_j$. Since $p_1 + \cdots + p_{15} = .9183$, we can use simple uniform deviates like this about 92 percent of the time.

In the remaining 8 percent, we will usually have to generate one of the wedge-shaped distributions $F_{16}$, $\ldots$, $F_{30}$. Typical examples of what we need to do are shown in Fig. 10. When $x < 1$, the curved part is concave downward, and when $x > 1$ it is concave upward, but in each case the curved part is reasonably close to a straight line, and it can be enclosed in two parallel lines as shown.

To handle these wedge-shaped distributions, we will rely on yet another general technique, von Neumann's *rejection method* for obtaining a complicated density from another one that "encloses" it. The polar method described above is a simple example of such an approach: Steps P1–P3 obtain a random point inside the unit circle by first generating a random point in a larger square, rejecting it and starting over again if the point was outside the circle.

The general rejection method is even more powerful than this. To generate a random variable $X$ with density $f$, let $g$ be another probability density function such that
$$
f(t) \le c g(t) \tag{17}
$$
for all $t$, where $c$ is a constant. Now generate $X$ according to density $g$, and also generate an independent uniform deviate $U$. If $U \ge f(X)/c g(X)$, reject $X$ and start again with another $X$ and $U$. When the condition $U < f(X)/c g(X)$ finally occurs, the resulting $X$ will have density $f$ as desired. [*Proof:* $X \le x$ will occur with probability $p(x) = \int_{-\infty}^x \bigl(g(t)\,dt \cdot f(t)/c g(t)\bigr) + q p(x)$, where the quantity $q = \int_{-\infty}^\infty \bigl(g(t)\,dt \cdot (1 - f(t)/c g(t))\bigr) = 1 - 1/c$ is the probability of rejection; hence $p(x) = \int_{-\infty}^x f(t)\,dt$.]

The rejection technique is most efficient when $c$ is small, since there will be $c$ iterations on the average before a value is accepted. (See exercise 6.) In some cases $f(x)/c g(x)$ is always $0$ or $1$; then $U$ need not be generated. In other cases if $f(x)/c g(x)$ is hard to compute, we may be able to "squeeze" it between two bounding functions
$$
r(x) \le f(x)/c g(x) \le s(x) \tag{18}
$$

<!-- [Vol. 2 | Book Page 126 | PDF Page 138] -->

![Fig. 11. Region of "acceptance" in Algorithm L.](../../assets/vol2/fig_03_11_acceptance_region_alg_l.png)

**Fig. 11.** Region of "acceptance" in Algorithm L.

that are much simpler, and the exact value of $f(x)/c g(x)$ need not be calculated unless $r(x) \le U < s(x)$. The following algorithm solves the wedge problem by developing the rejection method still further.

**Algorithm L** (*Nearly linear densities*). This algorithm may be used to generate a random variable $X$ for any distribution whose density $f(x)$ satisfies the following conditions (see Fig. 10):
$$
\begin{aligned}
f(x) &= 0, &&\text{for } x < s \text{ and for } x > s + h; \\
a - b(x - s)/h \le f(x) &\le b - b(x - s)/h, &&\text{for } s \le x \le s + h.
\end{aligned}
\tag{19}
$$

- **L1.** [Get $U \le V$.] Generate two independent random variables $U$ and $V$, uniformly distributed between zero and one. If $U > V$, exchange $U \leftrightarrow V$.
- **L2.** [Easy case?] If $V \le a/b$, go to L4.
- **L3.** [Try again?] If $V > U + (1/b)f(s + hU)$, go back to step L1. (If $a/b$ is close to $1$, this step of the algorithm will not be necessary very often.)
- **L4.** [Compute $X$.] Set $X \leftarrow s + hU$. $\blacksquare$

When step L4 is reached, the point $(U, V)$ is a random point in the area shaded in Fig. 11, namely, $0 \le U \le V \le U + (1/b)f(s + hU)$. Conditions (19) ensure that
$$
\frac{a}{b} \le U + \frac{1}{b}f(s + hU) \le 1.
$$
Now the probability that $X \le s + hx$, for $0 \le x \le 1$, is the area that lies to the left of the vertical line $U = x$ in Fig. 11, divided by the total area, namely
$$
\left. \int_0^x \frac{1}{b} f(s + hu)\,du \middle/ \int_0^1 \frac{1}{b} f(s + hu)\,du \right. = \int_s^{s+hx} f(v)\,dv;
$$
therefore $X$ has the correct distribution.

With appropriate constants $a_j$, $b_j$, $s_j$, Algorithm L will take care of the wedge-shaped densities $f_{j+15}$ of Fig. 9, for $1 \le j \le 15$. The final distribution, $F_{31}$, needs to be treated only about one time in $370$; it is used whenever a result $X \ge 3$ is to be computed. Exercise 11 shows that a standard rejection scheme can be used for this "tail." We are ready to consider the procedure in its entirety:

<!-- [Vol. 2 | Book Page 127 | PDF Page 139] -->

![Fig. 12. The "rectangle-wedge-tail" algorithm for generating normal deviates.](../../assets/vol2/fig_03_12_rectangle_wedge_tail.png)

**Fig. 12.** The "rectangle-wedge-tail" algorithm for generating normal deviates.

**Algorithm M** (*Rectangle-wedge-tail method for normal deviates*). For this algorithm we use auxiliary tables $(P_0, \ldots, P_{31})$, $(Q_1, \ldots, Q_{15})$, $(Y_0, \ldots, Y_{31})$, $(Z_0, \ldots, Z_{31})$, $(S_1, \ldots, S_{16})$, $(D_{16}, \ldots, D_{30})$, $(E_{16}, \ldots, E_{30})$, constructed as explained in exercise 10; examples appear in Table 1. We assume that a binary computer is being used; a similar procedure could be worked out for decimal machines.

- **M1.** [Get $U$.] Generate a uniform random number $U = (.b_0 b_1 b_2 \ldots b_t)_2$. (Here the $b$'s are the bits in the binary representation of $U$. For reasonable accuracy, $t$ should be at least $24$.) Set $\psi \leftarrow b_0$. (Later, $\psi$ will be used to determine the sign of the result.)
- **M2.** [Rectangle?] Set $j \leftarrow (b_1 b_2 b_3 b_4 b_5)_2$, a binary number determined by the leading bits of $U$, and set $f \leftarrow (.b_6 b_7 \ldots b_t)_2$, the fraction determined by the remaining bits. If $f \ge P_j$, set $X \leftarrow Y_j + f Z_j$ and go to M9. Otherwise if $j \le 15$ (that is, $b_1 = 0$), set $X \leftarrow S_j + f Q_j$ and go to M9. (This is an adaptation of Walker's alias method (3).)
- **M3.** [Wedge or tail?] (Now $15 \le j \le 31$, and each particular value $j$ occurs with probability $p_j$.) If $j = 31$, go to M7.
- **M4.** [Get $U \le V$.] Generate two new uniform deviates, $U$ and $V$; if $U > V$, exchange $U \leftrightarrow V$. (We are now performing Algorithm L.) Set $X \leftarrow S_{j-15} + \frac{1}{5}U$.
- **M5.** [Easy case?] If $V \le D_j$, go to M9.

<!-- [Vol. 2 | Book Page 128 | PDF Page 140] -->

**Table 1**
EXAMPLE OF TABLES USED WITH ALGORITHM M*

| $j$ | $P_j$ | $P_{j+16}$ | $Q_j$ | $Y_j$ | $Y_{j+16}$ | $Z_j$ | $Z_{j+16}$ | $S_{j+1}$ | $D_{j+15}$ | $E_{j+15}$ |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | .000 | .067 | | 0.00 | 0.59 | 0.20 | 0.21 | 0.0 | | |
| 1 | .849 | .161 | .236 | $-0.92$ | 0.96 | 1.32 | 0.24 | 0.2 | .505 | 25.00 |
| 2 | .970 | .236 | .206 | $-5.86$ | $-0.06$ | 6.66 | 0.26 | 0.4 | .773 | 12.50 |
| 3 | .855 | .285 | .234 | $-0.58$ | 0.12 | 1.38 | 0.28 | 0.6 | .876 | 8.33 |
| 4 | .994 | .308 | .201 | $-33.13$ | 1.31 | 34.93 | 0.29 | 0.8 | .939 | 6.25 |
| 5 | .995 | .304 | .201 | $-39.55$ | 0.31 | 41.35 | 0.29 | 1.0 | .986 | 5.00 |
| 6 | .933 | .280 | .214 | $-2.57$ | 1.12 | 2.97 | 0.28 | 1.2 | .995 | 4.06 |
| 7 | .923 | .241 | .217 | $-1.61$ | 0.54 | 2.61 | 0.26 | 1.4 | .987 | 3.37 |
| 8 | .727 | .197 | .275 | 0.67 | 0.75 | 0.73 | 0.25 | 1.6 | .979 | 2.86 |
| 9 | 1.000 | .152 | .200 | 0.00 | 0.56 | 0.00 | 0.24 | 1.8 | .972 | 2.47 |
| 10 | .691 | .112 | .289 | 0.35 | 0.17 | 0.65 | 0.23 | 2.0 | .966 | 2.16 |
| 11 | .454 | .079 | .440 | $-0.17$ | 0.38 | 0.37 | 0.22 | 2.2 | .960 | 1.92 |
| 12 | .287 | .052 | .698 | 0.92 | $-0.01$ | 0.28 | 0.21 | 2.4 | .954 | 1.71 |
| 13 | .174 | .033 | 1.150 | 0.36 | 0.39 | 0.24 | 0.21 | 2.6 | .948 | 1.54 |
| 14 | .101 | .020 | 1.974 | $-0.02$ | 0.20 | 0.22 | 0.20 | 2.8 | .942 | 1.40 |
| 15 | .057 | .086 | 3.526 | 0.19 | 0.78 | 0.21 | 0.22 | 3.0 | .936 | 1.27 |

\*In practice, this data would be given with much greater precision; the table shows only enough figures so that interested readers will be able to test their own algorithms for computing the values more accurately.

- **M6.** [Another try?] If $V > U + E_j(e^{(S_{j-14}^2 - X^2)/2} - 1)$, go back to step M4; otherwise go to M9. (This step is executed with low probability.)
- **M7.** [Get supertail deviate.] Generate two new independent uniform deviates, $U$ and $V$, and set $X \leftarrow \sqrt{9 - 2 \ln V}$.
- **M8.** [Reject?] If $UX \ge 3$, go back to step M7. (This will occur only about one-twelfth as often as we reach step M8.)
- **M9.** [Attach sign.] If $\psi = 1$, set $X \leftarrow -X$. $\blacksquare$

This algorithm is a very pretty example of mathematical theory intimately interwoven with programming ingenuity — a fine illustration of the art of computer programming! Only steps M1, M2, and M9 need to be performed most of the time, and the other steps aren't terribly slow either. The first publications of the rectangle-wedge-tail method were by G. Marsaglia, *Annals Math. Stat.* **32** (1961), 894–899; G. Marsaglia, M. D. MacLaren, and T. A. Bray, *CACM* **7** (1964), 4–10. Further refinements of Algorithm M have been developed by G. Marsaglia, K. Ananthanarayanan, and N. J. Paul, *Inf. Proc. Letters* **5** (1976), 27–30.

3) *The odd-even method*, due to G. E. Forsythe. An amazingly simple technique for generating random deviates with a density of the general exponential form
$$
f(x) = C e^{-h(x)} [a \le x < b], \tag{20}
$$
when
$$
0 \le h(x) \le 1 \qquad \text{for } a \le x < b, \tag{21}
$$
was discovered by John von Neumann and G. E. Forsythe about 1950. The idea is based on the rejection method described earlier, letting $g(x)$ be the uniform

<!-- [Vol. 2 | Book Page 129 | PDF Page 141] -->
distribution on $[a\,..\,b)$: We set $X \leftarrow a + (b - a)U$, where $U$ is a uniform deviate, and then we want to accept $X$ with probability $e^{-h(X)}$. The latter operation could be done by comparing $e^{-h(X)}$ to $V$, or $h(X)$ to $-\ln V$, when $V$ is another uniform deviate, but the job can be done without applying any transcendental functions in the following interesting way. Set $V_0 \leftarrow h(X)$, then generate uniform deviates $V_1, V_2, \ldots$ until finding some $K \ge 1$ with $V_{K-1} < V_K$. For fixed $X$ and $k$, the probability that $h(X) \ge V_1 \ge \cdots \ge V_k$ is $1/k!$ times the probability that $\max(V_1, \ldots, V_k) \le h(X)$, namely $h(X)^k / k!$; hence the probability that $K = k$ is $h(X)^{k-1}/(k-1)! - h(X)^k/k!$, and the probability that $K$ is odd is
$$
\sum_{k\text{ odd},\, k \ge 1} \left( \frac{h(X)^{k-1}}{(k-1)!} - \frac{h(X)^k}{k!} \right) = e^{-h(X)}. \tag{22}
$$
Therefore we reject $X$ and try again if $K$ is even; we accept $X$ as a random variable with density (20) if $K$ is odd. We usually won't have to generate many $V$'s in order to determine $K$, since the average value of $K$ (given $X$) is $\sum_{k \ge 0} \Pr(K > k) = \sum_{k \ge 0} h(X)^k / k! = e^{h(X)} \le e$.

Forsythe realized some years later that this approach leads to an efficient method for calculating normal deviates, without the need for any auxiliary routines to calculate square roots or logarithms as in Algorithms P and M. His procedure, with an improved choice of intervals $[a\,..\,b)$ due to J. H. Ahrens and U. Dieter, can be summarized as follows.

**Algorithm F** (*Odd-even method for normal deviates*). This algorithm generates normal deviates on a binary computer, assuming approximately $t + 1$ bits of accuracy. It requires a table of values $d_j = a_j - a_{j-1}$, for $1 \le j \le t + 1$, where $a_j$ is defined by the relation
$$
\sqrt{\frac{2}{\pi}} \int_{a_j}^\infty e^{-x^2/2}\,dx = \frac{1}{2^j}. \tag{23}
$$

- **F1.** [Get $U$.] Generate a uniform random number $U = (.b_0 b_1 \ldots b_t)_2$, where $b_0$, $b_1$, $\ldots$, $b_t$ denote the bits in binary notation. Set $\psi \leftarrow b_0$, $j \leftarrow 1$, and $a \leftarrow 0$.
- **F2.** [Find first zero $b_j$.] If $b_j = 1$, set $a \leftarrow a + d_j$, $j \leftarrow j + 1$, and repeat this step. (If $j = t + 1$, treat $b_j$ as zero.)
- **F3.** [Generate candidate.] (Now $a = a_{j-1}$, and the current value of $j$ occurs with probability $\approx 2^{-j}$. We will generate $X$ in the range $[a_{j-1}\,..\,a_j)$, using the rejection method above, with $h(x) = x^2/2 - a^2/2 = y^2/2 + ay$ where $y = x - a$. Exercise 12 proves that $h(x) \le 1$ as required in (21).) Set $Y \leftarrow d_j$ times $(.b_{j+1} \ldots b_t)_2$ and $V \leftarrow (\frac{1}{2}Y + a)Y$. (Since the average value of $j$ is $2$, there will usually be enough significant bits in $(.b_{j+1} \ldots b_t)_2$ to provide decent accuracy. The calculations are readily done in fixed point arithmetic.)
- **F4.** [Reject?] Generate a uniform deviate $U$. If $V < U$, go on to step F5. Otherwise set $V$ to a new uniform deviate; and if now $U < V$ (that is, if $K$ is even, in the discussion above), go back to F3, otherwise repeat step F4.
- **F5.** [Return $X$.] Set $X \leftarrow a + Y$. If $\psi = 1$, set $X \leftarrow -X$. $\blacksquare$

<!-- [Vol. 2 | Book Page 130 | PDF Page 142] -->

![Fig. 13. Region of "acceptance" in the ratio-of-uniforms method for normal deviates. Lengths of lines with coordinate ratio x have the normal distribution.](../../assets/vol2/fig_03_13_ratio_of_uniforms_acceptance.png)

**Fig. 13.** Region of "acceptance" in the ratio-of-uniforms method for normal deviates. Lengths of lines with coordinate ratio $x$ have the normal distribution.

Values of $d_j$ for $1 \le j \le 47$ appear in a paper by Ahrens and Dieter, *Math. Comp.* **27** (1973), 927–937; their paper discusses refinements of the algorithm that improve its speed at the expense of more tables. Algorithm F is attractive since it is almost as fast as Algorithm M and it is easier to implement. The average number of uniform deviates per normal deviate is $2.53947$; R. P. Brent [*CACM* **17** (1974), 704–705] has shown how to reduce this number to $1.37446$ at the expense of two subtractions and one division per uniform deviate saved.

4) *Ratios of uniform deviates*. There is yet another good way to generate normal deviates, discovered by A. J. Kinderman and J. F. Monahan in 1976. Their idea is to generate a random point $(U, V)$ in the region defined by
$$
0 < u \le 1, \qquad -2u\sqrt{\ln(1/u)} \le v \le 2u\sqrt{\ln(1/u)}, \tag{24}
$$
and then to output the ratio $X \leftarrow V/U$. The shaded area of Fig. 13 is the magic region (24) that makes this all work. Before we study the associated theory, let us first state the algorithm so that its efficiency and simplicity are manifest:

**Algorithm R** (*Ratio method for normal deviates*). This algorithm generates normal deviates $X$.

- **R1.** [Get $U, V$.] Generate two independent uniform deviates $U$ and $V$, where $U$ is nonzero, and set $X \leftarrow \sqrt{8/e}\,(V - \frac{1}{2})/U$. (Now $X$ is the ratio of the coordinates $(U, \sqrt{8/e}\,(V - \frac{1}{2}))$ of a random point in the rectangle that encloses the shaded region in Fig. 13. We will accept $X$ if the corresponding point actually lies "in the shade," otherwise we will try again.)

<!-- [Vol. 2 | Book Page 131 | PDF Page 143] -->
- **R2.** [Optional upper bound test.] If $X^2 \le 5 - 4e^{1/4}U$, output $X$ and terminate the algorithm. (This step can be omitted if desired; it tests whether or not the selected point is in the interior region of Fig. 13, making it unnecessary to calculate a logarithm.)
- **R3.** [Optional lower bound test.] If $X^2 \ge 4e^{-1.35}/U + 1.4$, go back to R1. (This step could also be omitted; it tests whether or not the selected point is outside the exterior region of Fig. 13, making it unnecessary to calculate a logarithm.)
- **R4.** [Final test.] If $X^2 \le -4 \ln U$, output $X$ and terminate the algorithm. Otherwise go back to R1. $\blacksquare$

Exercises 20 and 21 work out the timing analysis; four different algorithms are analyzed, since steps R2 and R3 can be included or omitted depending on one's preference. The following table shows how many times each step will be performed, on the average, depending on which of the optional tests is applied:
$$
\begin{array}{ccccc}
\text{Step} & \text{Neither} & \text{R2 only} & \text{R3 only} & \text{Both} \\[2pt]
\text{R1} & 1.369 & 1.369 & 1.369 & 1.369 \\
\text{R2} & 0 & 1.369 & 0 & 1.369 \\
\text{R3} & 0 & 0 & 1.369 & 0.467 \\
\text{R4} & 1.369 & 0.467 & 1.134 & 0.232
\end{array}
\tag{25}
$$
Thus it pays to omit the optional tests if there is a very fast logarithm operation, but if the log routine is rather slow it pays to include them.

But why does it work? One reason is that we can calculate the probability that $X \le x$, and it turns out to be the correct value (10). But such a calculation isn't very easy unless one happens to hit on the right trick, and anyway it is better to understand how the algorithm might have been discovered in the first place. Kinderman and Monahan derived it by working out the following theory that can be used with any well-behaved density function $f(x)$ [see *ACM Trans. Math. Software* **3** (1977), 257–260].

In general, suppose that a point $(U, V)$ has been generated uniformly over the region of the $(u, v)$-plane defined by
$$
u > 0, \qquad u^2 \le g(v/u) \tag{26}
$$
for some nonnegative integrable function $g$. If we set $X \leftarrow V/U$, the probability that $X \le x$ can be calculated by integrating $du\,dv$ over the region defined by the two relations in (26) plus the auxiliary condition $v/u \le x$, then dividing by the same integral without this extra condition. Letting $v = tu$, so that $dv = u\,dt$, the integral becomes
$$
\int_{-\infty}^x dt \int_0^{\sqrt{g(t)}} u\,du = \frac{1}{2} \int_{-\infty}^x g(t)\,dt.
$$
Hence the probability that $X \le x$ is
$$
\left. \int_{-\infty}^x g(t)\,dt \middle/ \int_{-\infty}^{+\infty} g(t)\,dt. \right. \tag{27}
$$

<!-- [Vol. 2 | Book Page 132 | PDF Page 144] -->
The normal distribution comes out when $g(t) = e^{-t^2/2}$; and the condition $u^2 \le g(v/u)$ simplifies in this case to $(v/u)^2 \le -4 \ln u$. It is easy to see that the set of all $(u, v)$ satisfying this relation is entirely contained in the rectangle of Fig. 13.

The bounds in steps R2 and R3 define interior and exterior regions with simpler boundary equations. The well-known inequality
$$
e^x \ge 1 + x,
$$
which holds for all real numbers $x$, can be used to show that
$$
1 + \ln c - cu \;\le\; -\ln u \;\le\; 1/(cu) - 1 + \ln c \tag{28}
$$
for any constant $c > 0$. Exercise 21 proves that $c = e^{1/4}$ is the best possible constant to use in step R2. The situation is more complicated in step R3, and there doesn't seem to be a simple expression for the optimum $c$ in that case, but computational experiments show that the best value for R3 is approximately $e^{1.35}$. The approximating curves (28) are tangent to the true boundary when $u = 1/c$.

It is possible to obtain a faster method by partitioning the region into subregions, most of which can be handled more quickly. Of course, this means that auxiliary tables will be needed, as in Algorithms M and F. An interesting alternative that requires fewer auxiliary table entries has been suggested by Ahrens and Dieter in *CACM* **31** (1988), 1330–1337.

5) *Normal deviates from normal deviates*. Exercise 31 discusses an interesting approach that saves time by working directly with normal deviates instead of basing everything on uniform deviates. This method, introduced by C. S. Wallace in 1996, has comparatively little theoretical support at the present time, but it has successfully passed a number of empirical tests.

6) *Variations of the normal distribution*. So far we have considered the normal distribution with mean zero and standard deviation one. If $X$ has this distribution, then
$$
Y = \mu + \sigma X \tag{29}
$$
has the normal distribution with mean $\mu$ and standard deviation $\sigma$. Furthermore, if $X_1$ and $X_2$ are independent normal deviates with mean zero and standard deviation one, and if
$$
Y_1 = \mu_1 + \sigma_1 X_1, \qquad Y_2 = \mu_2 + \sigma_2 \bigl(\rho X_1 + \sqrt{1 - \rho^2}\,X_2\bigr), \tag{30}
$$
then $Y_1$ and $Y_2$ are *dependent* random variables, normally distributed with means $\mu_1$, $\mu_2$ and standard deviations $\sigma_1$, $\sigma_2$, and with correlation coefficient $\rho$. (For a generalization to $n$ variables, see exercise 13.)

**D. The exponential distribution.** After uniform deviates and normal deviates, the next most important random quantity is an *exponential deviate*. Such numbers occur in "arrival time" situations; for example, if a radioactive substance emits alpha particles at a rate such that one particle is emitted every

<!-- [Vol. 2 | Book Page 133 | PDF Page 145] -->
$\mu$ seconds on the average, then the time between two successive emissions has the exponential distribution with mean $\mu$. This distribution is defined by the formula
$$
F(x) = 1 - e^{-x/\mu}, \qquad x \ge 0. \tag{31}
$$

1) *Logarithm method*. Clearly, if $y = F(x) = 1 - e^{-x/\mu}$, then $x = F^{[-1]}(y) = -\mu \ln(1 - y)$. Therefore $-\mu \ln(1 - U)$ has the exponential distribution by Eq. (7). Since $1 - U$ is uniformly distributed when $U$ is, we conclude that
$$
X = -\mu \ln U \tag{32}
$$
is exponentially distributed with mean $\mu$. (The case $U = 0$ must be treated specially; we can substitute any convenient value $\epsilon$ for $0$, since the probability of this case is extremely small.)

2) *Random minimization method*. We saw in Algorithm F that there are simple and fast alternatives to calculating the logarithm of a uniform deviate. The following especially efficient approach has been developed by G. Marsaglia, M. Sibuya, and J. H. Ahrens [see *CACM* **15** (1972), 876–877]:

**Algorithm S** (*Exponential distribution with mean $\mu$*). This algorithm produces exponential deviates on a binary computer, using uniform deviates with $(t + 1)$-bit accuracy. The constants
$$
Q[k] = \frac{\ln 2}{1!} + \frac{(\ln 2)^2}{2!} + \cdots + \frac{(\ln 2)^k}{k!}, \qquad k \ge 1, \tag{33}
$$
should be precomputed, extending until $Q[k] > 1 - 2^{-t}$.

- **S1.** [Get $U$ and shift.] Generate a $(t + 1)$-bit uniform random binary fraction $U = (.b_0 b_1 b_2 \ldots b_t)_2$; locate the first zero bit $b_j$, and shift off the leading $j + 1$ bits, setting $U \leftarrow (.b_{j+1} \ldots b_t)_2$. (As in Algorithm F, the average number of discarded bits is $2$.)
- **S2.** [Immediate acceptance?] If $U < \ln 2$, set $X \leftarrow \mu(j \ln 2 + U)$ and terminate the algorithm. (Note that $Q[1] = \ln 2$.)
- **S3.** [Minimize.] Find the least $k \ge 2$ such that $U < Q[k]$. Generate $k$ new uniform deviates $U_1$, $\ldots$, $U_k$ and set $V \leftarrow \min(U_1, \ldots, U_k)$.
- **S4.** [Deliver the answer.] Set $X \leftarrow \mu(j + V) \ln 2$. $\blacksquare$

Alternative ways to generate exponential deviates (for example, a ratio of uniforms as in Algorithm R) might also be used.

**E. Other continuous distributions.** Let us now consider briefly how to handle some other distributions that arise reasonably often in practice.

1) *The gamma distribution* of order $a > 0$ is defined by
$$
F(x) = \frac{1}{\Gamma(a)} \int_0^x t^{a-1} e^{-t}\,dt, \qquad x \ge 0. \tag{34}
$$

<!-- [Vol. 2 | Book Page 134 | PDF Page 146] -->
When $a = 1$, this is the exponential distribution with mean $1$; when $a = \frac{1}{2}$, it is the distribution of $\frac{1}{2}Z^2$, where $Z$ has the normal distribution (mean $0$, variance $1$). If $X$ and $Y$ are independent gamma-distributed random variables, of order $a$ and $b$, respectively, then $X + Y$ has the gamma distribution of order $a + b$. Thus, for example, the sum of $k$ independent exponential deviates with mean $1$ has the gamma distribution of order $k$. If the logarithm method (32) is being used to generate these exponential deviates, we need compute only one logarithm: $X \leftarrow -\ln(U_1 \ldots U_k)$, where $U_1$, $\ldots$, $U_k$ are nonzero uniform deviates. This technique handles all integer orders $a$; to complete the picture, a suitable method for $0 < a < 1$ appears in exercise 16.

The simple logarithm method is much too slow when $a$ is large, since it requires $\lfloor a \rfloor$ uniform deviates. Moreover, there is a substantial risk that the product $U_1 \ldots U_{\lfloor a \rfloor}$ will cause floating point underflow. For large $a$, the following algorithm due to J. H. Ahrens is reasonably efficient, and it is easy to write in terms of standard subroutines. [See *Ann. Inst. Stat. Math.* **13** (1962), 231–237.]

**Algorithm A** (*Gamma distribution of order $a > 1$*).

- **A1.** [Generate candidate.] Set $Y \leftarrow \tan(\pi U)$, where $U$ is a uniform deviate, and set $X \leftarrow \sqrt{2a - 1}\,Y + a - 1$. (In place of $\tan(\pi U)$ we could use a polar method, calculating a ratio $V_2/V_1$ as in step P4 of Algorithm P.)
- **A2.** [Accept?] If $X \le 0$, return to A1. Otherwise generate a uniform deviate $V$, and return to A1 if $V > (1 + Y^2) \exp\bigl((a - 1) \ln(X/(a - 1)) - \sqrt{2a - 1}\,Y\bigr)$. Otherwise accept $X$. $\blacksquare$

The average number of times step A1 is performed is $< 1.902$ when $a \ge 3$.

There is also an attractive approach for large $a$ based on the remarkable fact that gamma deviates are approximately equal to $aX^3$, where $X$ is normally distributed with mean $1 - 1/(9a)$ and standard deviation $1/\sqrt{9a}$; see E. B. Wilson and M. M. Hilferty, *Proc. Nat. Acad. Sci.* **17** (1931), 684–688; G. Marsaglia, *Computers and Math.* **3** (1977), 321–325.\*

For a somewhat complicated but significantly faster algorithm, which generates a gamma deviate in about twice the time to generate a normal deviate, see J. H. Ahrens and U. Dieter, *CACM* **25** (1982), 47–54. This article contains an instructive discussion of the design principles used to construct the algorithm.

2) *The beta distribution* with positive parameters $a$ and $b$ is defined by
$$
F(x) = \frac{\Gamma(a + b)}{\Gamma(a)\,\Gamma(b)} \int_0^x t^{a-1} (1 - t)^{b-1}\,dt, \qquad 0 \le x \le 1. \tag{35}
$$
Let $X_1$ and $X_2$ be independent gamma deviates of order $a$ and $b$, respectively, and set $X \leftarrow X_1/(X_1 + X_2)$. Another method, useful for small $a$ and $b$, is to set
$$
Y_1 \leftarrow U_1^{1/a} \qquad \text{and} \qquad Y_2 \leftarrow U_2^{1/b}
$$
repeatedly until $Y_1 + Y_2 \le 1$; then $X \leftarrow Y_1/(Y_1 + Y_2)$. [See M. D. Jöhnk, *Metrika* **8** (1964), 5–15.] Still another approach, if $a$ and $b$ are integers and not

> \* Change "$+(3a - 1)$" to "$-(3a - 1)$" in Step 3 of the algorithm on page 323.

<!-- [Vol. 2 | Book Page 135 | PDF Page 147] -->
too large, is to set $X$ to the $b$th largest of $a + b - 1$ independent uniform deviates (see exercise 9 at the beginning of Chapter 5). See also the more direct method described by R. C. H. Cheng, *CACM* **21** (1978), 317–322.

3) *The chi-square distribution* with $\nu$ degrees of freedom (Eq. 3.3.1–(22)) is obtained by setting $X \leftarrow 2Y$, where $Y$ is a random variable having the gamma distribution of order $\nu/2$.

4) *The F-distribution* (variance-ratio distribution) with $\nu_1$ and $\nu_2$ degrees of freedom is defined by
$$
F(x) = \frac{\nu_1^{\nu_1/2} \nu_2^{\nu_2/2}\,\Gamma((\nu_1 + \nu_2)/2)}{\Gamma(\nu_1/2)\,\Gamma(\nu_2/2)} \int_0^x t^{\nu_1/2 - 1} (\nu_2 + \nu_1 t)^{-\nu_1/2 - \nu_2/2}\,dt, \tag{36}
$$
where $x \ge 0$. Let $Y_1$ and $Y_2$ be independent, having the chi-square distribution with $\nu_1$ and $\nu_2$ degrees of freedom, respectively; set $X \leftarrow Y_1 \nu_2 / Y_2 \nu_1$. Or set $X \leftarrow \nu_2 Y / \nu_1 (1 - Y)$, where $Y$ is a beta variate with parameters $\nu_1/2$ and $\nu_2/2$.

5) *The t-distribution* with $\nu$ degrees of freedom is defined by
$$
F(x) = \frac{\Gamma((\nu + 1)/2)}{\sqrt{\pi\nu}\,\Gamma(\nu/2)} \int_{-\infty}^x (1 + t^2/\nu)^{-(\nu+1)/2}\,dt. \tag{37}
$$
Let $Y_1$ be a normal deviate (mean $0$, variance $1$) and let $Y_2$ be independent of $Y_1$, having the chi-square distribution with $\nu$ degrees of freedom; set $X \leftarrow Y_1 / \sqrt{Y_2/\nu}$. Alternatively, when $\nu > 2$, let $Y_1$ be a normal deviate and let $Y_2$ independently have the exponential distribution with mean $2/(\nu - 2)$; set $Z \leftarrow Y_1^2 / (\nu - 2)$ and reject $(Y_1, Y_2)$ if $e^{-Y_2 - Z} \ge 1 - Z$, otherwise set
$$
X \leftarrow Y_1 / \sqrt{(1 - 2\nu)(1 - Z)}.
$$
The latter method is due to George Marsaglia, *Math. Comp.* **34** (1980), 235–236. [See also A. J. Kinderman, J. F. Monahan, and J. G. Ramage, *Math. Comp.* **31** (1977), 1009–1018.]

6) *Random point on an $n$-dimensional sphere with radius one*. Let $X_1$, $X_2$, $\ldots$, $X_n$ be independent normal deviates (mean $0$, variance $1$); the desired point on the unit sphere is
$$
(X_1/r, X_2/r, \ldots, X_n/r), \qquad \text{where } r = \sqrt{X_1^2 + X_2^2 + \cdots + X_n^2}. \tag{38}
$$
If the $X$'s are calculated using the polar method, Algorithm P, we compute two independent $X$'s each time, and we have $X_1^2 + X_2^2 = -2 \ln S$ in the notation of that algorithm; this saves a little of the time needed to evaluate $r$. The validity of (38) comes from the fact that the distribution function for the point $(X_1, \ldots, X_n)$ has a density that depends only on its distance from the origin, so when it is projected onto the unit sphere it has the uniform distribution. This method was first suggested by G. W. Brown, in *Modern Mathematics for the Engineer*, First series, edited by E. F. Beckenbach (New York: McGraw–Hill,

<!-- [Vol. 2 | Book Page 136 | PDF Page 148] -->
1956), 302. To get a random point *inside* the $n$-sphere, R. P. Brent suggests taking a point on the surface and multiplying it by $U^{1/n}$.

In three dimensions a significantly simpler method can be used, since each individual coordinate is uniformly distributed between $-1$ and $1$: Find $V_1$, $V_2$, and $S$ by steps P1–P3 of Algorithm P; then the desired random point on the surface of a globe is $(\alpha V_1, \alpha V_2, 2S - 1)$, where $\alpha = 2\sqrt{1 - S}$. [Robert E. Knop, *CACM* **13** (1970), 326.]

**F. Important integer-valued distributions.** A probability distribution that consists only of integer values can essentially be handled by the techniques described at the beginning of this section; but some of these distributions are so important in practice, they deserve special mention here.

1) *The geometric distribution*. If some event occurs with probability $p$, the number $N$ of independent trials needed between occurrences of the event (or until the event occurs for the first time) has the geometric distribution. We have $N = 1$ with probability $p$, $N = 2$ with probability $(1 - p)p$, $\ldots$, $N = n$ with probability $(1 - p)^{n-1}p$. This is essentially the situation we have already considered in the gap test of Section 3.3.2; it is also directly related to the number of times certain loops in the algorithms of this section are executed, like steps P1–P3 of the polar method.

A convenient way to generate a variable with this distribution is to set
$$
N \leftarrow \lceil \ln U / \ln(1 - p) \rceil. \tag{39}
$$
To check this formula, we observe that $\lceil \ln U / \ln(1 - p) \rceil = n$ if and only if $n - 1 < \ln U / \ln(1 - p) \le n$, that is, $(1 - p)^{n-1} > U \ge (1 - p)^n$, and this happens with probability $(1 - p)^{n-1}p$ as required. The quantity $\ln U$ can optionally be replaced by $-Y$, where $Y$ has the exponential distribution with mean $1$.

The special case $p = \frac{1}{2}$ is quite simple on a binary computer, since formula (39) reduces to setting $N \leftarrow \lceil -\lg U \rceil$; that is, $N$ is one more than the number of leading zero bits in the binary representation of $U$.

2) *The binomial distribution $(t, p)$*. If some event occurs with probability $p$, and if we carry out $t$ independent trials, the total number $N$ of occurrences equals $n$ with probability $\binom{t}{n} p^n (1 - p)^{t-n}$. (See Section 1.2.10.) In other words if we generate $U_1$, $\ldots$, $U_t$, we want to count how many of these are $< p$. For small $t$ we can obtain $N$ in exactly this way.

For large $t$, we can generate a beta variate $X$ with integer parameters $a$ and $b$ where $a + b - 1 = t$; this effectively gives us the $b$th largest of $t$ elements, without bothering to generate the other elements. Now if $X \ge p$, we set $N \leftarrow N_1$ where $N_1$ has the binomial distribution $(a - 1, p/X)$, since this tells us how many of $a - 1$ random numbers in the range $[0\,..\,X)$ are $< p$; and if $X < p$, we set $N \leftarrow a + N_1$ where $N_1$ has the binomial distribution $\bigl(b - 1, (p - X)/(1 - X)\bigr)$, since $N_1$ tells us how many of $b - 1$ random numbers in the range $[X\,..\,1)$ are $< p$. By choosing $a = 1 + \lfloor t/2 \rfloor$, the parameter $t$ will be reduced to a reasonable size after about $\lg t$ reductions of this kind. (This approach is due to J. H. Ahrens, who has also suggested an alternative for medium-sized $t$; see exercise 27.)

<!-- [Vol. 2 | Book Page 137 | PDF Page 149] -->
3) *The Poisson distribution* with mean $\mu$. The Poisson distribution is related to the exponential distribution as the binomial distribution is related to the geometric: It represents the number of occurrences, per unit time, of an event that can occur at any instant of time. For example, the number of alpha particles emitted by a radioactive substance in a single second has a Poisson distribution.

According to this principle, we can produce a Poisson deviate $N$ by generating independent exponential deviates $X_1$, $X_2$, $\ldots$ with mean $1/\mu$, stopping as soon as $X_1 + \cdots + X_m \ge 1$; then $N \leftarrow m - 1$. The probability that $X_1 + \cdots + X_m \ge 1$ is the probability that a gamma deviate of order $m$ is $\ge \mu$, and this comes to $\int_\mu^\infty t^{m-1} e^{-t}\,dt / (m - 1)!$; hence the probability that $N = n$ is
$$
\frac{1}{n!} \int_\mu^\infty t^n e^{-t}\,dt - \frac{1}{(n - 1)!} \int_\mu^\infty t^{n-1} e^{-t}\,dt = e^{-\mu} \frac{\mu^n}{n!}, \qquad n \ge 0. \tag{40}
$$
If we generate exponential deviates by the logarithm method, the recipe above tells us to stop when $-(\ln U_1 + \cdots + \ln U_m)/\mu \ge 1$. Simplifying this expression, we see that the desired Poisson deviate can be obtained by calculating $e^{-\mu}$, converting it to a fixed point representation, then generating one or more uniform deviates $U_1$, $U_2$, $\ldots$ until the product satisfies $U_1 \ldots U_m \le e^{-\mu}$, finally setting $N \leftarrow m - 1$. On the average this requires the generation of $\mu + 1$ uniform deviates, so it is a very useful approach when $\mu$ is not too large.

When $\mu$ is large, we can obtain a method of order $\log \mu$ by using the fact that we know how to handle the gamma and binomial distributions for large orders: First generate $X$ with the gamma distribution of order $m = \lfloor \alpha\mu \rfloor$, where $\alpha$ is a suitable constant. (Since $X$ is equivalent to $-\ln(U_1 \ldots U_m)$, we are essentially bypassing $m$ steps of the previous method.) If $X < \mu$, set $N \leftarrow m + N_1$, where $N_1$ is a Poisson deviate with mean $\mu - X$; and if $X \ge \mu$, set $N \leftarrow N_1$, where $N_1$ has the binomial distribution $(m - 1, \mu/X)$. This method is due to J. H. Ahrens and U. Dieter, whose experiments suggest that $\frac{7}{8}$ is a good choice for $\alpha$.

The validity of the stated reduction when $X \ge \mu$ is a consequence of the following important principle: "Let $X_1$, $\ldots$, $X_m$ be independent exponential deviates with the same mean; let $S_j = X_1 + \cdots + X_j$ and let $V_j = S_j / S_m$ for $1 \le j \le m$. Then the distribution of $V_1$, $V_2$, $\ldots$, $V_{m-1}$ is the same as the distribution of $m - 1$ independent uniform deviates sorted into increasing order." To establish this principle formally, we compute the probability that $V_1 \le v_1$, $\ldots$, $V_{m-1} \le v_{m-1}$, given the value of $S_m = s$, for arbitrary values $0 \le v_1 \le \cdots \le v_{m-1} \le 1$: Let $f(v_1, v_2, \ldots, v_{m-1})$ be the $(m - 1)$-fold integral
$$
\begin{aligned}
\int_0^{v_1 s} \mu e^{-t_1/\mu}\,dt_1 \int_0^{v_2 s - t_1} &\mu e^{-t_2/\mu}\,dt_2 \ldots \\
&\times \int_0^{v_{m-1} s - t_1 - \cdots - t_{m-2}} \mu e^{-t_{m-1}/\mu}\,dt_{m-1} \cdot \mu e^{-(s - t_1 - \cdots - t_{m-1})/\mu};
\end{aligned}
$$
then
$$
\frac{f(v_1, v_2, \ldots, v_{m-1})}{f(1, 1, \ldots, 1)} = \frac{\int_0^{v_1} du_1 \int_{u_1}^{v_2} du_2 \ldots \int_{u_{m-2}}^{v_{m-1}} du_{m-1}}{\int_0^1 du_1 \int_{u_1}^1 du_2 \ldots \int_{u_{m-2}}^1 du_{m-1}},
$$

<!-- [Vol. 2 | Book Page 138 | PDF Page 150] -->
by making the substitution $t_1 = su_1$, $t_1 + t_2 = su_2$, $\ldots$, $t_1 + \cdots + t_{m-1} = su_{m-1}$. The latter ratio is the corresponding probability that uniform deviates $U_1$, $\ldots$, $U_{m-1}$ satisfy $U_1 \le v_1$, $\ldots$, $U_{m-1} \le v_{m-1}$, given that they also satisfy $U_1 \le \cdots \le U_{m-1}$.

A more efficient but somewhat more complicated technique for binomial and Poisson deviates is sketched in exercise 22.

**G. For further reading.** A facsimile of a letter from von Neumann dated May 21, 1947, in which the rejection method first saw the light of day, appears in *Stanislaw Ulam 1909–1984*, a special issue of *Los Alamos Science* (Los Alamos National Lab., 1987), 135–136. The book *Non-Uniform Random Variate Generation* by L. Devroye (Springer, 1986) discusses many more algorithms for the generation of random variables with nonuniform distributions, together with a careful consideration of the efficiency of each technique on typical computers.

W. Hörmann and G. Derflinger [*ACM Trans. Math. Software* **19** (1993), 489–495] have pointed out that it can be dangerous to use the rejection method in connection with linear congruential generators that have small multipliers $a \approx \sqrt{m}$.

From a theoretical point of view it is interesting to consider *optimal* ways to generate random variables with a given distribution, in the sense that the method produces the desired result from the minimum possible number of random bits. For the beginnings of a theory dealing with such questions, see D. E. Knuth and A. C. Yao, *Algorithms and Complexity*, edited by J. F. Traub (New York: Academic Press, 1976), 357–428.

Exercise 16 is recommended as a review of many of the techniques in this section.

### EXERCISES

**1.** $[10]$ If $\alpha$ and $\beta$ are real numbers with $\alpha < \beta$, how would you generate a random real number uniformly distributed between $\alpha$ and $\beta$?

**2.** $[M16]$ Assuming that $mU$ is a random integer between $0$ and $m - 1$, what is the *exact* probability that $\lfloor kU \rfloor = r$, if $0 \le r < k$? Compare this with the desired probability $1/k$.

**► 3.** $[14]$ Discuss treating $U$ as an integer and *dividing* by $k$ to get a random integer between $0$ and $k - 1$, instead of multiplying as suggested in the text. Thus (1) would be changed to
$$
\texttt{ENTA 0;}\quad \texttt{LDX U;}\quad \texttt{DIV K,}
$$
with the result appearing in register X. Is this a good method?

**4.** $[M20]$ Prove the two relations in (8).

**► 5.** $[21]$ Suggest an efficient way to compute a random variable with the distribution $F(x) = px + qx^2 + rx^3$, where $p \ge 0$, $q \ge 0$, $r \ge 0$, and $p + q + r = 1$.

**6.** $[HM21]$ A quantity $X$ is computed by the following method:
- **Step 1.** Generate two independent uniform deviates $U$ and $V$.
- **Step 2.** If $U^2 + V^2 \ge 1$, return to step 1; otherwise set $X \leftarrow U$.

<!-- [Vol. 2 | Book Page 139 | PDF Page 151] -->
What is the distribution function of $X$? How many times will step 1 be performed? (Give the mean and standard deviation.)

**► 7.** $[20]$ (A. J. Walker.) Suppose we have a bunch of cubes of $k$ different colors, say $n_j$ cubes of color $C_j$ for $1 \le j \le k$, and we also have $k$ boxes $\{B_1, \ldots, B_k\}$ each of which can hold exactly $n$ cubes. Furthermore $n_1 + \cdots + n_k = kn$, so the cubes will just fit in the boxes. Prove (constructively) that there is always a way to put the cubes into the boxes so that each box contains at most two different colors of cubes; in fact, there is a way to do it so that, whenever box $B_j$ contains two colors, one of those colors is $C_j$. Show how to use this principle to compute the $P$ and $Y$ tables required in (3), given a probability distribution $(p_1, \ldots, p_k)$.

**8.** $[M15]$ Show that operation (3) could be changed to
$$
\text{if}\quad U < P_K \quad\text{then}\quad X \leftarrow x_{K+1} \quad\text{otherwise}\quad X \leftarrow Y_K
$$
(thus using the original value of $U$ instead of $V$) if this were more convenient, by suitably modifying $P_0$, $P_1$, $\ldots$, $P_{k-1}$.

**9.** $[HM10]$ Why is the curve $f(x)$ of Fig. 9 concave downward for $x < 1$, concave upward for $x > 1$?

**► 10.** $[HM24]$ Explain how to calculate auxiliary constants $P_j$, $Q_j$, $Y_j$, $Z_j$, $S_j$, $D_j$, $E_j$ so that Algorithm M delivers answers with the correct distribution.

**► 11.** $[HM27]$ Prove that steps M7–M8 of Algorithm M generate a random variable with the appropriate tail of the normal distribution; in other words, the probability that $X \le x$ should be exactly
$$
\left. \int_3^x e^{-t^2/2}\,dt \middle/ \int_3^\infty e^{-t^2/2}\,dt, \right. \qquad x \ge 3.
$$
[*Hint:* Show that it is a special case of the rejection method, with $g(t) = Ct e^{-t^2/2}$ for some $C$.]

**12.** $[HM23]$ (R. P. Brent.) Prove that the numbers $a_j$ defined in (23) satisfy the relation
$$
a_j^2 - a_{j-1}^2 < 2 \ln 2 \qquad \text{for all } j \ge 1.
$$
[*Hint:* If $f(x) = e^{x^2/2} \int_x^\infty e^{-t^2/2}\,dt$, show that $f(x) < f(y)$ for $0 \le x < y$.]

**13.** $[HM25]$ Given a set of $n$ independent normal deviates, $X_1$, $X_2$, $\ldots$, $X_n$, with mean $0$ and variance $1$, show how to find constants $b_j$ and $a_{ij}$, $1 \le j \le i \le n$, so that if
$$
Y_1 = b_1 + a_{11} X_1, \quad Y_2 = b_2 + a_{21} X_1 + a_{22} X_2, \quad \ldots, \quad Y_n = b_n + a_{n1} X_1 + \cdots + a_{nn} X_n,
$$
then $Y_1$, $Y_2$, $\ldots$, $Y_n$ are dependent normally distributed variables, $Y_j$ has mean $\mu_j$, and the $Y$'s have a given covariance matrix $(c_{ij})$. (The covariance, $c_{ij}$, of $Y_i$ and $Y_j$ is defined to be the average value of $(Y_i - \mu_i)(Y_j - \mu_j)$. In particular, $c_{jj}$ is the variance of $Y_j$, the square of its standard deviation. Not all matrices $(c_{ij})$ can be covariance matrices, and your construction is, of course, only supposed to work whenever a solution to the given conditions is possible.)

**14.** $[M21]$ If $X$ is a random variable with the continuous distribution $F(x)$, and if $c$ is a (possibly negative) constant, what is the distribution of $cX$?

**15.** $[HM21]$ If $X_1$ and $X_2$ are independent random variables with the respective distributions $F_1(x)$ and $F_2(x)$, and with densities $f_1(x) = F_1'(x)$, $f_2(x) = F_2'(x)$, what are the distribution and density functions of the quantity $X_1 + X_2$?

<!-- [Vol. 2 | Book Page 140 | PDF Page 152] -->

**► 16.** $[HM22]$ (J. H. Ahrens.) Develop an algorithm for gamma deviates of order $a$ when $0 < a \le 1$, using the rejection method with $c g(t) = t^{a-1}/\Gamma(a)$ for $0 < t < 1$, and with $c g(t) = e^{-t}/\Gamma(a)$ for $t \ge 1$.

**► 17.** $[M24]$ What is the *distribution function* $F(x)$ for the geometric distribution with probability $p$? What is the *generating function* $G(z)$? What are the mean and standard deviation of this distribution?

**18.** $[M24]$ Suggest a method to compute a random integer $N$ for which $N$ takes the value $n$ with probability $np^2(1 - p)^{n-1}$, $n \ge 0$. (The case of particular interest is when $p$ is rather small.)

**19.** $[22]$ The *negative binomial distribution* $(t, p)$ has integer values $N = n$ with probability $\binom{t-1+n}{n} p^t (1 - p)^n$. (Unlike the ordinary binomial distribution, $t$ need not be an integer, since this quantity is nonnegative for all $n$ whenever $t > 0$.) Generalizing exercise 18, explain how to generate integers $N$ with this distribution when $t$ is a small positive integer. What method would you suggest if $t = p = \frac{1}{2}$?

**20.** $[M20]$ Let $A$ be the area of the shaded region in Fig. 13, and let $R$ be the area of the enclosing rectangle. Let $I$ be the area of the interior region recognized by step R2, and let $E$ be the area between the exterior region rejected in step R3 and the outer rectangle. Determine the number of times each step of Algorithm R is performed, for each of its four variants as in (25), in terms of $A$, $R$, $I$, and $E$.

**21.** $[HM29]$ Derive formulas for the quantities $A$, $R$, $I$, and $E$ defined in exercise 20. (For $I$ and especially $E$ you may wish to use an interactive computer algebra system.) Show that $c = e^{1/4}$ is the best possible constant in step R2 for tests of the form "$X^2 \le 4(1 + \ln c) - 4cU$."

**22.** $[HM40]$ Can the exact Poisson distribution for large $\mu$ be obtained by generating an appropriate normal deviate, converting it to an integer in some convenient way, and applying a (possibly complicated) correction a small percent of the time?

**23.** $[HM23]$ (J. von Neumann.) Are the following two ways to generate a random quantity $X$ equivalent (that is, does the quantity $X$ have the same distribution)?
- **Method 1:** Set $X \leftarrow \sin((\pi/2)U)$, where $U$ is uniform.
- **Method 2:** Generate two uniform deviates, $U$ and $V$; if $U^2 + V^2 \ge 1$, repeat until $U^2 + V^2 < 1$. Then set $X \leftarrow |U^2 - V^2|/(U^2 + V^2)$.

**24.** $[HM40]$ (S. Ulam, J. von Neumann.) Let $V_0$ be a randomly selected real number between $0$ and $1$, and define the sequence $\langle V_n \rangle$ by the rule $V_{n+1} = 4V_n(1 - V_n)$. If this computation is done with perfect accuracy, the result should be a sequence with the distribution $\sin^2 \pi U$, where $U$ is uniform, that is, with distribution function $F(x) = \int_0^x dx / \sqrt{2\pi x(1 - x)}$. For if we write $V_n = \sin^2 \pi U_n$, we find that $U_{n+1} = (2U_n) \bmod 1$; and by the fact that almost all real numbers have a random binary expansion (see Section 3.5), this sequence $U_n$ is equidistributed. But if the computation of $V_n$ is done with only finite accuracy, the argument breaks down because we soon are dealing with noise from the roundoff error. [See von Neumann's *Collected Works* **5**, 768–770.]

Analyze the sequence $\langle V_n \rangle$ defined in the preceding paragraph, when only finite accuracy is present, both empirically (for various different choices of $V_0$) and theoretically. Does the sequence have a distribution resembling the expected distribution?

**25.** $[M25]$ Let $X_1$, $X_2$, $\ldots$, $X_5$ be binary words each of whose bits is independently $0$ or $1$ with probability $\frac{1}{2}$. What is the probability that a given bit position of $X_1 \lor \bigl(X_2 \land (X_3 \lor (X_4 \land X_5))\bigr)$ contains a $1$? Generalize.

<!-- [Vol. 2 | Book Page 141 | PDF Page 153] -->

**26.** $[M18]$ Let $N_1$ and $N_2$ be independent Poisson deviates with means $\mu_1$ and $\mu_2$, where $\mu_1 > \mu_2 \ge 0$. Prove or disprove: (a) $N_1 + N_2$ has the Poisson distribution with mean $\mu_1 + \mu_2$. (b) $N_1 - N_2$ has the Poisson distribution with mean $\mu_1 - \mu_2$.

**27.** $[22]$ (J. H. Ahrens.) On most binary computers there is an efficient way to count the number of $1$s in a binary word (see Section 7.1). Hence there is a nice way to obtain the binomial distribution $(t, p)$ when $p = \frac{1}{2}$, simply by generating $t$ random bits and counting the number of $1$s.

Design an algorithm that produces the binomial distribution $(t, p)$ for *arbitrary* $p$, using only a subroutine for the special case $p = \frac{1}{2}$ as a source of random data. [*Hint:* Simulate a process that first looks at the most significant bits of $t$ uniform deviates, then at the second bit of those deviates whose leading bit is not sufficient to determine whether or not their value is $< p$, etc.]

**28.** $[HM35]$ (R. P. Brent.) Develop a method to generate a random point on the surface of the ellipsoid defined by $\sum a_k x_k^2 = 1$, where $a_1 \ge \cdots \ge a_n > 0$.

**29.** $[M20]$ (J. L. Bentley and J. B. Saxe.) Find a simple way to generate $n$ numbers $X_1$, $\ldots$, $X_n$ that are uniform between $0$ and $1$ except for the fact that they are sorted: $X_1 \le \cdots \le X_n$. Your algorithm should take only $O(n)$ steps.

**30.** $[M30]$ Explain how to generate a set of random points $(X_j, Y_j)$ such that, if $R$ is any rectangle of area $\alpha$ contained in the unit square, the number of $(X_j, Y_j)$ lying in $R$ has the Poisson distribution with mean $\alpha\mu$.

**31.** $[HM39]$ (*Direct generation of normal deviates.*)
- **a)** Prove that if $a_1^2 + \cdots + a_k^2 = 1$ and if $X_1$, $\ldots$, $X_k$ are independent normal deviates with mean $0$ and variance $1$, then $a_1 X_1 + \cdots + a_k X_k$ is a normal deviate with mean $0$ and variance $1$.
- **b)** The result of (a) suggests that we can generate new normal deviates from old ones, just as we obtain new uniform deviates from old ones. For example, we might use the idea of 3.2.2–(7), but with a recurrence like
$$
X_n = (X_{n-24} + X_{n-55})/\sqrt{2} \qquad \text{or} \qquad X_n = \tfrac{3}{5} X_{n-24} + \tfrac{4}{5} X_{n-55},
$$
after a set of normal deviates $X_0$, $\ldots$, $X_{54}$ has been computed initially. Explain why this is *not* a good idea.
- **c)** Show, however, that there *is* a suitable way to generate normal deviates quickly from other normal deviates, by using a refinement of the idea in (a) and (b). [*Hint:* If $X$ and $Y$ are independent normal deviates, so are $X' = X \cos \theta + Y \sin \theta$ and $Y' = -X \sin \theta + Y \cos \theta$, for any angle $\theta$.]

**32.** $[HM30]$ (C. S. Wallace.) Let $X$ and $Y$ be independent exponential deviates with mean $1$. Show that $X'$ and $Y'$ are, likewise, independent exponential deviates with mean $1$, if we obtain them from $X$ and $Y$ in any of the following ways:
- **a)** Given $0 < \lambda < 1$,
$$
X' = (1 - \lambda)X - \lambda Y + (X + Y)[(1 - \lambda)X < \lambda Y], \qquad Y' = X + Y - X'.
$$
- **b)** $(X', Y') = \begin{cases} (2X, Y - X), & \text{if } X \le Y; \\ (2Y, X - Y), & \text{if } X > Y. \end{cases}$
- **c)** If $X = (\ldots x_2 x_1 x_0 . x_{-1} x_{-2} x_{-3} \ldots)_2$ and $Y = (\ldots y_2 y_1 y_0 . y_{-1} y_{-2} y_{-3} \ldots)_2$ in binary notation, then $X'$ and $Y'$ have the "shuffled" values
$$
X' = (\ldots x_2 y_1 x_0 . y_{-1} x_{-2} y_{-3} \ldots)_2, \qquad Y' = (\ldots y_2 x_1 y_0 . x_{-1} y_{-2} x_{-3} \ldots)_2.
$$

<!-- [Vol. 2 | Book Page 142 | PDF Page 154] -->

**33.** $[20]$ Algorithms P, M, F, and R generate normal deviates by consuming an unknown number of uniform random variables $U_1, U_2, \ldots\,$. How can they be modified so that the output is a function of just one $U$?
