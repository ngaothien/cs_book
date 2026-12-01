<!-- [Vol. 2 | Book Page 80 | PDF Page 92] -->

# \*3.3.3. Theoretical Tests

Although it is always possible to test a random number generator using the methods in the previous section, it is far better to have *a priori* tests: theoretical results that tell us in advance how well those tests will come out. Such theoretical results give us much more understanding about the generation methods than empirical, trial-and-error results do. In this section we shall study the linear congruential sequences in more detail; if we know what the results of certain tests will be before we actually generate the numbers, we have a better chance of choosing $a$, $m$, and $c$ properly.

The development of this kind of theory is quite difficult, although some progress has been made. The results obtained so far are generally for *statistical tests made over the entire period*. Not all statistical tests make sense when they are applied over a full period—for example, the equidistribution test will give results that are too perfect—but the serial test, gap test, permutation test, maximum test, etc., can be fruitfully analyzed in this way. Such studies will detect *global* nonrandomness of a sequence, that is, improper behavior in very large samples.

The theory we shall discuss is quite illuminating, but it does not eliminate the need for testing local nonrandomness by the methods of Section 3.3.2. Indeed, the task of proving anything useful about short subsequences appears to be very hard. Only a few theoretical results are known about the behavior of linear congruential sequences over less than a full period; they will be discussed at the end of Section 3.3.4. (See also exercise 18.)

Let us begin with a proof of a simple *a priori* law, for the least complicated case of the permutation test. The gist of our first theorem is that we have $X_{n+1} < X_n$ about half the time, provided that the sequence has high potency.

**Theorem P.** *Let $a$, $c$, and $m$ generate a linear congruential sequence with maximum period; let $b = a - 1$ and let $d$ be the greatest common divisor of $m$ and $b$. The probability that $X_{n+1} < X_n$ is equal to $\frac{1}{2} + r$, where*
$$r = (2(c \bmod d) - d)/2m; \tag{1}$$
*hence $|r| < d/2m$.*

<!-- [Vol. 2 | Book Page 81 | PDF Page 93] -->

*Proof.* The proof of this theorem involves some techniques that are of interest in themselves. First we define
$$s(x) = (ax + c) \bmod m. \tag{2}$$
Thus, $X_{n+1} = s(X_n)$, and the theorem reduces to counting the number of integers $x$ such that $0 \le x < m$ and $s(x) < x$, since every such integer occurs somewhere in the period. We want to show that this number is
$$\frac{1}{2}(m + 2(c \bmod d) - d). \tag{3}$$

The function $\lceil (x - s(x))/m \rceil$ is equal to $1$ when $x > s(x)$, and it is $0$ otherwise; hence the count we wish to obtain can be written simply as
$$\begin{aligned}
\sum_{0 \le x < m} \left\lceil \frac{x - s(x)}{m} \right\rceil &= \sum_{0 \le x < m} \left\lceil \frac{x}{m} - \left( \frac{ax + c}{m} - \left\lfloor \frac{ax + c}{m} \right\rfloor \right) \right\rceil \\
&= \sum_{0 \le x < m} \left( \left\lfloor \frac{ax + c}{m} \right\rfloor - \left\lfloor \frac{bx + c}{m} \right\rfloor \right).
\end{aligned} \tag{4}$$
(Recall that $\lceil -y \rceil = -\lfloor y \rfloor$ and $b = a - 1$.) Such sums can be evaluated by the method of exercise 1.2.4–37, where we have proved that
$$\sum_{0 \le j < k} \left\lfloor \frac{hj + c}{k} \right\rfloor = \frac{(h - 1)(k - 1)}{2} + \frac{g - 1}{2} + g\lfloor c/g \rfloor, \qquad g = \gcd(h, k), \tag{5}$$
whenever $h$ and $k$ are integers and $k > 0$. Since $a$ is relatively prime to $m$, this formula yields
$$\begin{aligned}
\sum_{0 \le x < m} \left\lfloor \frac{ax + c}{m} \right\rfloor &= \frac{(a - 1)(m - 1)}{2} + c, \\
\sum_{0 \le x < m} \left\lfloor \frac{bx + c}{m} \right\rfloor &= \frac{(b - 1)(m - 1)}{2} + \frac{d - 1}{2} + c - (c \bmod d),
\end{aligned}$$
and (3) follows immediately. $\blacksquare$

The proof of Theorem P indicates that *a priori* tests can indeed be carried out, provided that we are able to deal satisfactorily with sums involving the $\lfloor\ \rfloor$ and $\lceil\ \rceil$ functions. In many cases the most powerful technique for dealing with floor and ceiling functions is to replace them by two somewhat more symmetrical operations:
$$\begin{aligned}
\delta(x) &= \lfloor x \rfloor + 1 - \lceil x \rceil = [x\text{ is an integer}]; \\
((x)) &= x - \lfloor x \rfloor - \tfrac{1}{2} + \tfrac{1}{2}\delta(x) = x - \lceil x \rceil + \tfrac{1}{2} - \tfrac{1}{2}\delta(x) = x - \tfrac{1}{2}(\lfloor x \rfloor + \lceil x \rceil).
\end{aligned} \tag{7}$$
The latter function is a "sawtooth" function familiar in the study of Fourier series; its graph is shown in Fig. 7. The reason for choosing to work with $((x))$ rather than $\lfloor x \rfloor$ or $\lceil x \rceil$ is that $((x))$ possesses several very useful properties:
$$((-x)) = -((x)); \tag{8}$$

<!-- [Vol. 2 | Book Page 82 | PDF Page 94] -->

![Fig. 7. The sawtooth function $((x))$.](../../assets/vol2/fig_03_07_sawtooth_function.png)

$$\begin{aligned}
((x + n)) &= ((x)), \qquad \text{integer } n; \tag{9} \\
((nx)) &= ((x)) + \left(\left(x + \frac{1}{n}\right)\right) + \cdots + \left(\left(x + \frac{n - 1}{n}\right)\right), \qquad \text{integer } n \ge 1. \tag{10}
\end{aligned}$$
(See exercise 2.)

In order to get some practice working with these functions, let us prove Theorem P again, this time without relying on exercise 1.2.4–37. With the help of Eqs. (7), (8), (9), we can show that
$$\begin{aligned}
\left\lceil \frac{x - s(x)}{m} \right\rceil &= \frac{x - s(x)}{m} - \left(\left(\frac{x - s(x)}{m}\right)\right) + \frac{1}{2} - \frac{1}{2}\delta\left(\frac{x - s(x)}{m}\right) \\
&= \frac{x - s(x)}{m} - \left(\left(\frac{x - (ax + c)}{m}\right)\right) + \frac{1}{2} \\
&= \frac{x - s(x)}{m} + \left(\left(\frac{bx + c}{m}\right)\right) + \frac{1}{2}
\end{aligned} \tag{11}$$
since $(x - s(x))/m$ is never an integer. Now
$$\sum_{0 \le x < m} \frac{x - s(x)}{m} = 0$$
since both $x$ and $s(x)$ take on each value of $\{0, 1, \ldots, m - 1\}$ exactly once; hence (11) yields
$$\sum_{0 \le x < m} \left\lceil \frac{x - s(x)}{m} \right\rceil = \sum_{0 \le x < m} \left(\left(\frac{bx + c}{m}\right)\right) + \frac{m}{2}. \tag{12}$$
Let $b = b_0 d$, $m = m_0 d$, where $b_0$ and $m_0$ are relatively prime. We know that $(b_0 x) \bmod m_0$ takes on the values $\{0, 1, \ldots, m_0 - 1\}$ in some order as $x$ varies from $0$ to $m_0 - 1$. By (9) and (10) and the fact that
$$\left(\left(\frac{b(x + m_0) + c}{m}\right)\right) = \left(\left(\frac{bx + c}{m}\right)\right)$$
we have
$$\sum_{0 \le x < m} \left(\left(\frac{bx + c}{m}\right)\right) = d \sum_{0 \le x < m_0} \left(\left(\frac{bx + c}{m}\right)\right)$$

<!-- [Vol. 2 | Book Page 83 | PDF Page 95] -->

$$= d \sum_{0 \le x < m_0} \left(\left(\frac{c}{m} + \frac{b_0 x}{m_0}\right)\right) = d \left(\left(\frac{c}{d}\right)\right). \tag{13}$$
Theorem P follows immediately from (12) and (13).

One consequence of Theorem P is that practically *any* choice of $a$ and $c$ will give a reasonable probability that $X_{n+1} < X_n$, at least over the entire period, except those that have large $d$. A large value of $d$ corresponds to low potency, and we already know that generators of low potency are undesirable.

The next theorem gives us a more stringent condition for the choice of $a$ and $c$; we will consider the *serial correlation test* applied over the entire period. The quantity $C$ defined in Section 3.3.2, Eq. (23), is
$$C = \left( m \sum_{0 \le x < m} x s(x) - \left( \sum_{0 \le x < m} x \right)^2 \right) \bigg/ \left( m \sum_{0 \le x < m} x^2 - \left( \sum_{0 \le x < m} x \right)^2 \right). \tag{14}$$
Let $x'$ be the element such that $s(x') = 0$. We have
$$s(x) = m \left(\left(\frac{ax + c}{m}\right)\right) + \frac{m}{2}[x \ne x']. \tag{15}$$
The formulas we are about to derive can be expressed most easily in terms of the sum
$$\sigma(h, k, c) = 12 \sum_{0 \le j < k} \left(\left(\frac{j}{k}\right)\right) \left(\left(\frac{hj + c}{k}\right)\right), \tag{16}$$
an important function that arises in several mathematical problems. It is called a *generalized Dedekind sum*, since Richard Dedekind introduced the function $\sigma(h, k, 0)$ in 1876 when commenting on one of Riemann's incomplete manuscripts. [See B. Riemann's *Gesammelte math. Werke*, 2nd ed. (1892), 466–478.]

Using the well-known formulas
$$\sum_{0 \le x < m} x = \frac{m(m - 1)}{2} \qquad\text{and}\qquad \sum_{0 \le x < m} x^2 = \frac{m(m - \frac{1}{2})(m - 1)}{3},$$
it is a straightforward matter to transform Eq. (14) into
$$C = \frac{m\sigma(a, m, c) - 3 + 6(m - x' - c)}{m^2 - 1}. \tag{17}$$
(See exercise 5.) Since $m$ is usually very large, we may discard terms of order $1/m$, and we have the approximation
$$C \approx \sigma(a, m, c)/m, \tag{18}$$
with an error of less than $6/m$ in absolute value.

The serial correlation test now reduces to determining the value of the Dedekind sum $\sigma(a, m, c)$. Evaluating $\sigma(a, m, c)$ directly from its definition (16) is hardly any easier than evaluating the correlation coefficient itself directly, but fortunately there are simple methods available for computing Dedekind sums quite rapidly.

<!-- [Vol. 2 | Book Page 84 | PDF Page 96] -->

**Lemma B** ("Reciprocity law" for Dedekind sums). *Let $h$, $k$, $c$ be integers. If $0 \le c < k$, $0 < h \le k$, and if $h$ is relatively prime to $k$, then*
$$\sigma(h, k, c) + \sigma(k, h, c) = \frac{h}{k} + \frac{k}{h} + \frac{1}{hk} + \frac{6c^2}{hk} - 6\left\lfloor \frac{c}{h} \right\rfloor - 3e(h, c), \tag{19}$$
*where*
$$e(h, c) = [c = 0] + [c \bmod h \ne 0]. \tag{20}$$

*Proof.* We leave it to the reader to prove that, under these hypotheses,
$$\sigma(h, k, c) + \sigma(k, h, c) = \sigma(h, k, 0) + \sigma(k, h, 0) + \frac{6c^2}{hk} - 6\left\lfloor \frac{c}{h} \right\rfloor - 3e(h, c) + 3. \tag{21}$$
(See exercise 6.) The lemma now must be proved only in the case $c = 0$.

The proof we will give, based on complex roots of unity, is essentially due to L. Carlitz. There is actually a simpler proof that uses only elementary manipulations of sums (see exercise 7)—but the following method reveals more of the mathematical tools that are available for problems of this kind and it is therefore much more instructive.

Let $f(x)$ and $g(x)$ be polynomials defined as follows:
$$\begin{aligned}
f(x) &= 1 + x + \cdots + x^{k-1} = (x^k - 1)/(x - 1) \\
g(x) &= x + 2x^2 + \cdots + (k - 1)x^{k-1} \\
&= x f'(x) = k x^k/(x - 1) - x(x^k - 1)/(x - 1)^2.
\end{aligned} \tag{22}$$
If $\omega$ is the complex $k$th root of unity $e^{2\pi i/k}$, we have by Eq. 1.2.9–(13)
$$\frac{1}{k} \sum_{0 \le j < k} \omega^{-jr} g(\omega^j x) = r x^r, \qquad \text{if } 0 \le r < k. \tag{23}$$
Set $x = 1$; then $g(\omega^j x) = k/(\omega^j - 1)$ if $j \ne 0$, otherwise it equals $k(k - 1)/2$. Therefore
$$r \bmod k = \sum_{0 < j < k} \frac{\omega^{-jr}}{\omega^j - 1} + \frac{1}{2}(k - 1), \qquad \text{if } r \text{ is an integer}.$$
(Eq. (23) shows that the right-hand side equals $r$ when $0 \le r < k$, and it is unchanged when multiples of $k$ are added to $r$.) Hence
$$\left(\left(\frac{r}{k}\right)\right) = \frac{1}{k} \sum_{0 < j < k} \frac{\omega^{-jr}}{\omega^j - 1} - \frac{1}{2k} + \frac{1}{2}\delta\left(\frac{r}{k}\right). \tag{24}$$
This important formula, which holds whenever $r$ is an integer, allows us to reduce many calculations involving $((r/k))$ to sums involving $k$th roots of unity, and it brings a whole new range of techniques into the picture. In particular, we get the following formula when $h \perp k$:
$$\sigma(h, k, 0) + \frac{3(k - 1)}{k^2} = \frac{12}{k^2} \sum_{0 < r < k} \sum_{0 < i < k} \sum_{0 < j < k} \frac{\omega^{-ir}}{\omega^i - 1} \frac{\omega^{-jhr}}{\omega^j - 1}. \tag{25}$$

<!-- [Vol. 2 | Book Page 85 | PDF Page 97] -->

The right-hand side of this formula may be simplified by carrying out the sum on $r$; we have $\sum_{0 \le r < k} \omega^{rs} = f(\omega^s) = 0$ if $s \bmod k \ne 0$. Equation (25) now reduces to
$$\sigma(h, k, 0) + \frac{3(k - 1)}{k} = \frac{12}{k} \sum_{0 < j < k} \frac{1}{(\omega^{-jh} - 1)(\omega^j - 1)}. \tag{26}$$
A similar formula is obtained for $\sigma(k, h, 0)$, with $\zeta = e^{2\pi i/h}$ replacing $\omega$.

It is not obvious what we can do with the sum in (26), but there is an elegant way to proceed, based on the fact that each term of the sum is a function of $\omega^j$, where $0 < j < k$; hence the sum is essentially taken over the $k$th roots of unity other than $1$. Whenever $x_1, x_2, \ldots, x_n$ are distinct complex numbers, we have the identity
$$\sum_{j=1}^n \frac{1}{(x_j - x_1)\ldots(x_j - x_{j-1})(x - x_j)(x_j - x_{j+1})\ldots(x_j - x_n)} = \frac{1}{(x - x_1)\ldots(x - x_n)}, \tag{27}$$
which follows from the usual method of expanding the right-hand side into partial fractions. Moreover, if $q(x) = (x - y_1)(x - y_2)\ldots(x - y_m)$, we have
$$q'(y_j) = (y_j - y_1)\ldots(y_j - y_{j-1})(y_j - y_{j+1})\ldots(y_j - y_m); \tag{28}$$
this identity may often be used to simplify expressions like those in the left-hand side of (27). When $h$ and $k$ are relatively prime, the numbers $\omega, \omega^2, \ldots, \omega^{k-1}, \zeta, \zeta^2, \ldots, \zeta^{h-1}$ are all distinct; we can therefore consider formula (27) in the special case of the polynomial $(x - \omega)\ldots(x - \omega^{k-1})(x - \zeta)\ldots(x - \zeta^{h-1}) = (x^k - 1)(x^h - 1)/(x - 1)^2$, obtaining the following identity in $x$:
$$\frac{1}{h} \sum_{0 < j < h} \frac{\zeta^j(\zeta^j - 1)^2}{(\zeta^{jk} - 1)(x - \zeta^j)} + \frac{1}{k} \sum_{0 < j < k} \frac{\omega^j(\omega^j - 1)^2}{(\omega^{jh} - 1)(x - \omega^j)} = \frac{(x - 1)^2}{(x^h - 1)(x^k - 1)}. \tag{29}$$
This identity has many interesting consequences, and it leads to numerous reciprocity formulas for sums of the type given in Eq. (26). For example, if we differentiate (29) twice with respect to $x$ and let $x \to 1$, we find that
$$\frac{2}{h} \sum_{0 < j < h} \frac{\zeta^j(\zeta^j - 1)^2}{(\zeta^{jk} - 1)(1 - \zeta^j)^3} + \frac{2}{k} \sum_{0 < j < k} \frac{\omega^j(\omega^j - 1)^2}{(\omega^{jh} - 1)(1 - \omega^j)^3} = \frac{1}{6}\left(\frac{h}{k} + \frac{k}{h} + \frac{1}{hk}\right) + \frac{1}{2} - \frac{1}{2h} - \frac{1}{2k}.$$
Replace $j$ by $h - j$ and by $k - j$ in these sums and use (26) to get
$$\frac{1}{6}\left(\sigma(k, h, 0) + \frac{3(h - 1)}{h}\right) + \frac{1}{6}\left(\sigma(h, k, 0) + \frac{3(k - 1)}{k}\right) = \frac{1}{6}\left(\frac{h}{k} + \frac{k}{h} + \frac{1}{hk}\right) + \frac{1}{2} - \frac{1}{2h} - \frac{1}{2k},$$
which is equivalent to the desired result. $\blacksquare$

<!-- [Vol. 2 | Book Page 86 | PDF Page 98] -->

Lemma B gives us an explicit function $f(h, k, c)$ such that
$$\sigma(h, k, c) = f(h, k, c) - \sigma(k, h, c) \tag{30}$$
whenever $0 < h \le k$, $0 \le c < k$, and $h$ is relatively prime to $k$. From the definition (16) it is clear that
$$\sigma(k, h, c) = \sigma(k \bmod h,\, h,\, c \bmod h). \tag{31}$$
Therefore we can use (30) iteratively to evaluate $\sigma(h, k, c)$, using a process that reduces the parameters as in Euclid's algorithm.

Further simplifications occur when we examine this iterative procedure more closely. Let us set $m_1 = k$, $m_2 = h$, $c_1 = c$, and form the following tableau:
$$\begin{aligned}
m_1 &= a_1 m_2 + m_3 & c_1 &= b_1 m_2 + c_2 \\
m_2 &= a_2 m_3 + m_4 & c_2 &= b_2 m_3 + c_3 \\
m_3 &= a_3 m_4 + m_5 & c_3 &= b_3 m_4 + c_4 \\
m_4 &= a_4 m_5 & c_4 &= b_4 m_5 + c_5
\end{aligned} \tag{32}$$
Here
$$\begin{aligned}
a_j &= \lfloor m_j / m_{j+1} \rfloor, & b_j &= \lfloor c_j / m_{j+1} \rfloor, \\
m_{j+2} &= m_j \bmod m_{j+1}, & c_{j+1} &= c_j \bmod m_{j+1},
\end{aligned} \tag{33}$$
and it follows that
$$0 \le m_{j+1} < m_j, \qquad 0 \le c_j < m_j. \tag{34}$$
We have assumed for convenience that Euclid's algorithm terminates in (32) after four iterations; this assumption will reveal the pattern that holds in the general case. Since $h$ and $k$ were relatively prime to start with, we must have $m_5 = 1$ and $c_5 = 0$ in (32).

Let us assume also that $c_3 \ne 0$ but $c_4 = 0$, in order to get a feeling for the effect this has on the recurrence. Equations (30) and (31) yield
$$\begin{aligned}
\sigma(h, k, c) &= \sigma(m_2, m_1, c_1) \\
&= f(m_2, m_1, c_1) - \sigma(m_3, m_2, c_2) \\
&= \cdots \\
&= f(m_2, m_1, c_1) - f(m_3, m_2, c_2) + f(m_4, m_3, c_3) - f(m_5, m_4, c_4).
\end{aligned}$$
The first part, $h/k + k/h$, of the formula for $f(h, k, c)$ in (19) contributes
$$\frac{m_2}{m_1} + \frac{m_1}{m_2} - \frac{m_3}{m_2} - \frac{m_2}{m_3} + \frac{m_4}{m_3} + \frac{m_3}{m_4} - \frac{m_5}{m_4} - \frac{m_4}{m_5}$$
to the total, and this simplifies to
$$\frac{h}{k} + \frac{m_1 - m_3}{m_2} - \frac{m_2 - m_4}{m_3} + \frac{m_3 - m_5}{m_4} - \frac{m_4}{m_5} = \frac{h}{k} + a_1 - a_2 + a_3 - a_4.$$
The next part of (19), $1/hk$, also leads to a simple contribution; according to Eq. 4.5.3–(9) and other formulas in Section 4.5.3, we have
$$\frac{1}{m_1 m_2} - \frac{1}{m_2 m_3} + \frac{1}{m_3 m_4} - \frac{1}{m_4 m_5} = \frac{h'}{k} - 1, \tag{35}$$

<!-- [Vol. 2 | Book Page 87 | PDF Page 99] -->

where $h'$ is the unique integer satisfying
$$h'h \equiv 1 \ (\text{modulo } k), \qquad 0 < h' \le k. \tag{36}$$
Adding up all the contributions, and remembering our assumption that $c_4 = 0$ (so that $e(m_4, c_3) = 0$, see (20)), we find that
$$\begin{aligned}
\sigma(h, k, c) &= \frac{h + h'}{k} + (a_1 - a_2 + a_3 - a_4) - 6(b_1 - b_2 + b_3 - b_4) \\
&\qquad + 6\left(\frac{c_1^2}{m_1 m_2} - \frac{c_2^2}{m_2 m_3} + \frac{c_3^2}{m_3 m_4} - \frac{c_4^2}{m_4 m_5}\right) + 2,
\end{aligned}$$
in terms of the assumed tableau (32). Similar results hold in general:

**Theorem D.** *Let $h$, $k$, $c$ be integers with $0 < h \le k$, $0 \le c < k$, and $h$ relatively prime to $k$. Form the "Euclidean tableau" as defined in (33) above, and assume that the process stops after $t$ steps with $m_{t+1} = 1$. Let $s$ be the smallest subscript such that $c_s = 0$, and let $h'$ be defined by (36). Then*
$$\begin{aligned}
\sigma(h, k, c) &= \frac{h + h'}{k} + \sum_{1 \le j \le t} (-1)^{j+1} \left(a_j - 6b_j + 6\frac{c_j^2}{m_j m_{j+1}}\right) \\
&\qquad\qquad\qquad\qquad + 3\big((-1)^s + \delta_{s1}\big) - 2 + (-1)^t. \quad \blacksquare
\end{aligned}$$

Euclid's algorithm is analyzed carefully in Section 4.5.3; the quantities $a_1, a_2, \ldots, a_t$ are called the *partial quotients* of $h/k$. Theorem 4.5.3F tells us that the number of iterations, $t$, will never exceed $\log_\phi k$; hence Dedekind sums can be evaluated rapidly. The terms $c_j^2 / m_j m_{j+1}$ can be simplified further, and an efficient algorithm for evaluating $\sigma(h, k, c)$ appears in exercise 17.

Now that we have analyzed generalized Dedekind sums, let us apply our knowledge to the determination of serial correlation coefficients.

**Example 1.** *Find the serial correlation when $m = 2^{35}$, $a = 2^{34} + 1$, $c = 1$.*

*Solution.* We have
$$C = \big(2^{35}\sigma(2^{34} + 1, 2^{35}, 1) - 3 + 6(2^{35} - (2^{34} - 1) - 1)\big)/(2^{70} - 1),$$
by Eq. (17). To evaluate $\sigma(2^{34} + 1, 2^{35}, 1)$, we can form the tableau
$$\begin{array}{llll}
m_1 = 2^{35} & & c_1 = 1 & \\
m_2 = 2^{34} + 1 & a_1 = 1 & c_2 = 1 & b_1 = 0 \\
m_3 = 2^{34} - 1 & a_2 = 1 & c_3 = 1 & b_2 = 0 \\
m_4 = 2 & a_3 = 2^{33} - 1 & c_4 = 1 & b_3 = 0 \\
m_5 = 1 & a_4 = 2 & c_5 = 0 & b_4 = 1
\end{array}$$
Since $h' = 2^{34} + 1$, the value according to Theorem D comes to $2^{33} - 3 + 2^{-32}$. Thus
$$C = (2^{68} + 5)/(2^{70} - 1) = \tfrac{1}{4} + \epsilon, \qquad |\epsilon| < 2^{-67}. \tag{37}$$
Such a correlation is much, much too high for randomness. Of course, this generator has very low potency, and we have already rejected it as nonrandom.

<!-- [Vol. 2 | Book Page 88 | PDF Page 100] -->

**Example 2.** *Find the approximate serial correlation when $m = 10^{10}$, $a = 10001$, $c = 2113248653$.*

*Solution.* We have $C \approx \sigma(a, m, c)/m$, and the computation proceeds as follows:
$$\begin{array}{r@{\;=\;}lr@{\;=\;}lr@{\;=\;}lr@{\;=\;}l}
m_1 & 10000000000 & \multicolumn{2}{l}{} & c_1 & 2113248653 & \multicolumn{2}{l}{} \\
m_2 & 10001 & a_1 & 999900 & c_2 & 7350 & b_1 & 211303 \\
m_3 & 100 & a_2 & 100 & c_3 & 50 & b_2 & 73 \\
m_4 & 1 & a_3 & 100 & c_4 & 0 & b_3 & 50
\end{array}$$
$$\sigma(m_2, m_1, c_1) = -31.6926653544; \qquad C \approx -3 \cdot 10^{-9}. \tag{38}$$
This is a very respectable value of $C$ indeed. But the generator has a potency of only $3$, *so it is not really a very good source of random numbers in spite of the fact that it has low serial correlation*. It is necessary to have a low serial correlation, but not sufficient.

**Example 3.** *Estimate the serial correlation for general $a$, $m$, and $c$.*

*Solution.* If we consider just one application of (30), we have
$$\sigma(a, m, c) \approx \frac{m}{a} + 6\frac{c^2}{am} - 6\frac{c}{a} - \sigma(m, a, c).$$
Now $|\sigma(m, a, c)| < a$ by exercise 12, and therefore
$$C \approx \frac{\sigma(a, m, c)}{m} \approx \frac{1}{a}\left(1 - 6\frac{c}{m} + 6\left(\frac{c}{m}\right)^2\right). \tag{39}$$
The error in this approximation is less than $(a + 6)/m$ in absolute value.

The estimate in (39) was the first theoretical result known about the randomness of congruential generators. R. R. Coveyou [*JACM* **7** (1960), 72–74] obtained it by averaging over all *real* numbers $x$ between $0$ and $m$ instead of considering only the integer values (see exercise 21); then Martin Greenberger [*Math. Comp.* **15** (1961), 383–389] gave a rigorous derivation including an estimate of the error term.

So began one of the saddest chapters in the history of computer science! Although the approximation above is quite correct, it has been grievously misapplied in practice; people abandoned the perfectly good generators they had been using and replaced them by terrible generators that looked good from the standpoint of (39). For more than a decade, the most common random number generators in daily use were seriously deficient, solely because of a theoretical advance.

> *A little Learning is a dang'rous Thing.*
> — ALEXANDER POPE, *An Essay on Criticism*, 215 (1711)

If we are to learn by past mistakes, we had better look carefully at how (39) has been misused. In the first place people assumed uncritically that a small serial correlation over the whole period would be a pretty good guarantee of

<!-- [Vol. 2 | Book Page 89 | PDF Page 101] -->

randomness; but in fact it doesn't even ensure a small serial correlation for $1000$ consecutive elements of the sequence (see exercise 14).

Secondly, (39) and its error term will ensure a relatively small value of $C$ only when $a \approx \sqrt{m}$; therefore people suggested choosing multipliers near $\sqrt{m}$. In fact, we shall see that nearly all multipliers give a value of $C$ that is substantially less than $1/\sqrt{m}$, hence (39) is not a very good approximation to the true behavior. Minimizing a crude upper bound for $C$ does not minimize $C$.

In the third place, people observed that (39) yields its best estimate when
$$c/m \approx \tfrac{1}{2} \pm \tfrac{1}{6}\sqrt{3}, \tag{40}$$
since these values are the roots of $1 - 6x + 6x^2 = 0$. "In the absence of any other criterion for choosing $c$, we might as well use this one." The latter statement is not incorrect, but it is misleading at best, since experience has shown that the value of $c$ has hardly any influence on the true value of the serial correlation when $a$ is a good multiplier; the choice (40) reduces $C$ substantially only in cases like Example 2 above. And we are fooling ourselves in such cases, since the bad multiplier will reveal its deficiencies in other ways.

Clearly we need a better estimate than (39); and such an estimate is now available thanks to Theorem D, which stems principally from the work of Ulrich Dieter [*Math. Comp.* **25** (1971), 855–883]. Theorem D implies that $\sigma(a, m, c)$ *will be small if the partial quotients of $a/m$ are small*. Indeed, by analyzing generalized Dedekind sums still more closely, it is possible to obtain quite a sharp estimate:

**Theorem K.** *Under the assumptions of Theorem D, we always have*
$$-\frac{1}{2}\sum_{\substack{1 \le j \le t \\ j\text{ odd}}} a_j - \sum_{\substack{1 \le j \le t \\ j\text{ even}}} a_j \le \sigma(h, k, c) \le \sum_{\substack{1 \le j \le t \\ j\text{ odd}}} a_j + \frac{1}{2}\sum_{\substack{1 \le j \le t \\ j\text{ even}}} a_j - \frac{1}{2}. \tag{41}$$

*Proof.* See D. E. Knuth, *Acta Arithmetica* **33** (1978), 297–325, where it is shown further that these bounds are essentially the best possible when large partial quotients are present. $\blacksquare$

**Example 4.** *Estimate the serial correlation for $a = 3141592621$, $m = 2^{35}$, $c$ odd.*

*Solution.* The partial quotients of $a/m$ are $10, 1, 14, 1, 7, 1, 1, 1, 3, 3, 3, 5, 2, 1, 8, 7, 1, 4, 1, 2, 4, 2$; hence by Theorem K
$$-55 \le \sigma(a, m, c) \le 67.5,$$
and the serial correlation is guaranteed to be extremely low for all $c$.

Note that this bound is considerably better than we could obtain from (39), since the error in (39) is of order $a/m$; our "random" multiplier has turned out to be much better than one specifically chosen to look good on the basis of (39). In fact, it is possible to show that the *average* value of $\sum_{j=1}^t a_j$, taken over all

<!-- [Vol. 2 | Book Page 90 | PDF Page 102] -->

multipliers $a$ relatively prime to $m$, is
$$\frac{6}{\pi^2}(\ln m)^2 + O\big((\log m)(\log\log m)^4\big)$$
(see exercise 4.5.3–35). Therefore the probability that a random multiplier has large $\sum_{j=1}^t a_j$, say larger than $(\log m)^{2+\epsilon}$ for some fixed $\epsilon > 0$, approaches zero as $m \to \infty$. This substantiates the empirical evidence that almost all linear congruential sequences have extremely low serial correlation over the entire period.

The exercises below show that other *a priori* tests, such as the serial test over the entire period, can also be expressed in terms of a few generalized Dedekind sums. It follows from Theorem K that linear congruential sequences will pass those tests provided that certain specified fractions (depending on $a$ and $m$ but not on $c$) have small partial quotients. In particular, the result of exercise 19 implies that *the serial test on pairs will be passed satisfactorily if and only if $a/m$ has no large partial quotients*.

The book *Dedekind Sums* by Hans Rademacher and Emil Grosswald (Math. Assoc. of America, Carus Monograph No. 16, 1972) discusses the history and properties of Dedekind sums and their generalizations. Further theoretical tests, including the serial test in higher dimensions, are discussed in Section 3.3.4.

## EXERCISES — First Set

**1.** [*M10*] Express $x \bmod y$ in terms of the sawtooth and $\delta$ functions.

**2.** [*M20*] Prove the "replicative law," Eq. (10).

**3.** [*HM22*] What is the Fourier series expansion (in terms of sines and cosines) of the function $((x))$?

► **4.** [*M19*] If $m = 10^{10}$, what is the highest possible value of $d$ (in the notation of Theorem P), given that the potency of the generator is $10$?

**5.** [*M21*] Carry out the derivation of Eq. (17).

**6.** [*M27*] Assume that $hh' + kk' = 1$.
- a) Show, without using Lemma B, that
$$\sigma(h, k, c) = \sigma(h, k, 0) + 12 \sum_{0 < j < c} \left(\left(\frac{h'j}{k}\right)\right) + 6\left(\left(\frac{h'c}{k}\right)\right)$$
for all integers $c \ge 0$.
- b) Show that $\left(\left(\dfrac{h'j}{k}\right)\right) + \left(\left(\dfrac{k'j}{h}\right)\right) = \dfrac{j}{hk} - \dfrac{1}{2}\delta\left(\dfrac{j}{h}\right)$ if $0 < j < k$.
- c) Under the assumptions of Lemma B, prove Eq. (21).

► **7.** [*M24*] Give a proof of the reciprocity law (19), when $c = 0$, by using the general reciprocity law of exercise 1.2.4–45.

► **8.** [*M34*] (L. Carlitz.) Let
$$\rho(p, q, r) = 12 \sum_{0 \le j < r} \left(\left(\frac{jp}{r}\right)\right) \left(\left(\frac{jq}{r}\right)\right).$$

<!-- [Vol. 2 | Book Page 91 | PDF Page 103] -->

By generalizing the method of proof used in Lemma B, prove the following beautiful identity due to H. Rademacher: If each of $p, q, r$ is relatively prime to the other two,
$$\rho(p, q, r) + \rho(q, r, p) + \rho(r, p, q) = \frac{p}{qr} + \frac{q}{rp} + \frac{r}{pq} - 3.$$
(The reciprocity law for Dedekind sums, with $c = 0$, is the special case $r = 1$.)

**9.** [*M40*] Is there a simple proof of Rademacher's identity (exercise 8) along the lines of the proof in exercise 7 of a special case?

**10.** [*M20*] Show that when $0 < h < k$ it is possible to express $\sigma(k - h, k, c)$ and $\sigma(h, k, -c)$ easily in terms of $\sigma(h, k, c)$.

**11.** [*M30*] The formulas given in the text show us how to evaluate $\sigma(h, k, c)$ when $h$ and $k$ are relatively prime and $c$ is an integer. For the general case, prove that
- a) $\sigma(dh, dk, dc) = \sigma(h, k, c)$, for integer $d > 0$;
- b) $\sigma(h, k, c + \theta) = \sigma(h, k, c) + 6((h'c/k))$, for integer $c$, real $0 < \theta < 1$, $h \perp k$, and $hh' \equiv 1$ (modulo $k$).

**12.** [*M24*] Show that if $h$ is relatively prime to $k$ and $c$ is an integer, $|\sigma(h, k, c)| \le (k - 1)(k - 2)/k$.

**13.** [*M24*] Generalize Eq. (26) so that it gives an expression for $\sigma(h, k, c)$.

► **14.** [*M20*] The linear congruential generator that has $m = 2^{35}$, $a = 2^{18} + 1$, $c = 1$, was given the serial correlation test on three batches of $1000$ consecutive numbers, and the result was a very high correlation, between $0.2$ and $0.3$, in each case. What is the serial correlation of this generator, taken over all $2^{35}$ numbers of the period?

**15.** [*M21*] Generalize Lemma B so that it applies to all *real* values of $c$, $0 \le c < k$.

**16.** [*M24*] Given the Euclidean tableau defined in (33), let $p_0 = 1$, $p_1 = a_1$, and $p_j = a_j p_{j-1} + p_{j-2}$ for $1 < j \le t$. Show that the complicated portion of the sum in Theorem D can be rewritten as follows, making it possible to avoid noninteger computations:
$$\sum_{1 \le j \le t} (-1)^{j+1} \frac{c_j^2}{m_j m_{j+1}} = \frac{1}{m_1} \sum_{1 \le j \le t} (-1)^{j+1} b_j (c_j + c_{j+1}) p_{j-1}.$$
[*Hint:* Prove that $\sum_{1 \le j \le r} (-1)^{j+1} / m_j m_{j+1} = (-1)^{r+1} p_{r-1} / m_1 m_{r+1}$ for $1 \le r \le t$.]

**17.** [*M22*] Design an algorithm that evaluates $\sigma(h, k, c)$ for integers $h, k, c$ satisfying the hypotheses of Theorem D. Your algorithm should use only integer arithmetic (of unlimited precision), and it should produce the answer in the form $A + B/k$ where $A$ and $B$ are integers. (See exercise 16.) If possible, use only a finite number of variables for temporary storage, instead of maintaining arrays such as $a_1, a_2, \ldots, a_t$.

► **18.** [*M23*] (U. Dieter.) Given positive integers $h, k, z$, let
$$S(h, k, c, z) = \sum_{0 \le j < z} \left(\left(\frac{hj + c}{k}\right)\right).$$
Show that this sum can be evaluated in closed form, in terms of generalized Dedekind sums and the sawtooth function. [*Hint:* When $z \le k$, the quantity $\lfloor j/k \rfloor - \lfloor (j - z)/k \rfloor$ equals $1$ for $0 \le j < z$, and it equals $0$ for $z \le j < k$, so we can introduce this factor and sum over $0 \le j < k$.]

<!-- [Vol. 2 | Book Page 92 | PDF Page 104] -->

► **19.** [*M23*] Show that the *serial test* can be analyzed over the full period, in terms of generalized Dedekind sums, by finding a formula for the probability that $\alpha \le X_n < \beta$ and $\alpha' \le X_{n+1} < \beta'$ when $\alpha, \beta, \alpha', \beta'$ are given integers with $0 \le \alpha < \beta \le m$ and $0 \le \alpha' < \beta' \le m$. [*Hint:* Consider the quantity $\lfloor (x - \alpha)/m \rfloor - \lfloor (x - \beta)/m \rfloor$.]

**20.** [*M29*] (U. Dieter.) Extend Theorem P by obtaining a formula for the probability that $X_n > X_{n+1} > X_{n+2}$, in terms of generalized Dedekind sums.

## EXERCISES — Second Set

In many cases, exact computations with integers are quite difficult to carry out, but we can attempt to study the probabilities that arise when we take the average over all real values of $x$ instead of restricting the calculation to integer values. Although these results are only approximate, they shed some light on the subject.

It is convenient to deal with numbers $U_n$ between zero and one; for linear congruential sequences, $U_n = X_n/m$, and we have $U_{n+1} = \{a U_n + \theta\}$, where $\theta = c/m$ and $\{x\}$ denotes $x \bmod 1$. For example, the formula for serial correlation now becomes
$$C = \left(\int_0^1 x\{ax + \theta\}\,dx - \left(\int_0^1 x\,dx\right)^2\right) \bigg/ \left(\int_0^1 x^2\,dx - \left(\int_0^1 x\,dx\right)^2\right).$$

► **21.** [*HM23*] (R. R. Coveyou.) What is the value of $C$ in the formula just given?

► **22.** [*M22*] Let $a$ be an integer, and let $0 \le \theta < 1$. If $x$ is a real number between $0$ and $1$, and if $s(x) = \{ax + \theta\}$, what is the probability that $s(x) < x$? (This is the "real number" analog of Theorem P.)

**23.** [*28*] The previous exercise gives the probability that $U_{n+1} < U_n$. What is the probability that $U_{n+2} < U_{n+1} < U_n$, assuming that $U_n$ is a random real number between zero and one?

**24.** [*M29*] Under the assumptions of the preceding problem, except with $\theta = 0$, show that $U_n > U_{n+1} > \cdots > U_{n+t-1}$ occurs with probability
$$\frac{1}{t!}\left(1 + \frac{1}{a}\right)\ldots\left(1 + \frac{t - 2}{a}\right).$$
What is the average length of a descending run starting at $U_n$, assuming that $U_n$ is selected at random between zero and one?

► **25.** [*M25*] Let $\alpha, \beta, \alpha', \beta'$ be real numbers with $0 \le \alpha < \beta \le 1$, $0 \le \alpha' < \beta' \le 1$. Under the assumptions of exercise 22, what is the probability that $\alpha \le x < \beta$ and $\alpha' \le s(x) < \beta'$? (This is the "real number" analog of exercise 19.)

**26.** [*M21*] Consider a "Fibonacci" generator, where $U_{n+1} = \{U_n + U_{n-1}\}$. Assuming that $U_1$ and $U_2$ are independently chosen at random between $0$ and $1$, find the probability that $U_1 < U_2 < U_3$, $U_1 < U_3 < U_2$, $U_2 < U_1 < U_3$, etc. [*Hint:* Divide the unit square $\{(x, y) \mid 0 \le x, y < 1\}$ into six parts, depending on the relative order of $x$, $y$, and $\{x + y\}$, and determine the area of each part.]

**27.** [*M32*] In the Fibonacci generator of the preceding exercise, let $U_0$ and $U_1$ be chosen independently in the unit square except that $U_0 > U_1$. Determine the probability that $U_1$ is the beginning of an upward run of length $k$, so that $U_0 > U_1 < \cdots < U_k > U_{k+1}$. Compare this with the corresponding probabilities for a random sequence.

**28.** [*M35*] According to Eq. 3.2.1.3–(5), a linear congruential generator with potency $2$ satisfies the condition $X_{n-1} - 2X_n + X_{n+1} \equiv (a - 1)c$ (modulo $m$). Consider a generator

<!-- [Vol. 2 | Book Page 93 | PDF Page 105] -->

that abstracts this situation: Let $U_{n+1} = \{\alpha + 2U_n - U_{n-1}\}$. As in exercise 26, divide the unit square into parts that show the relative order of $U_1$, $U_2$, and $U_3$ for each pair $(U_1, U_2)$. Are there any values of $\alpha$ for which all six possible orders are achieved with probability $\frac{1}{6}$, assuming that $U_1$ and $U_2$ are chosen at random in the unit square?
