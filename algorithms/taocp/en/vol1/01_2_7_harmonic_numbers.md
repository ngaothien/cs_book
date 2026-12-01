<!-- [Vol. 1 | Book Page 75 | PDF Page 91] -->

### 1.2.7. Harmonic Numbers

The following sum will be of great importance in our later work:

$$H_n = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n} = \sum_{k=1}^n \frac{1}{k}, \quad n \ge 0. \tag{1}$$

This sum does not occur very frequently in classical mathematics, and there is no standard notation for it; but in the analysis of algorithms it pops up nearly every time we turn around, and we will consistently call it $H_n$. (Besides $H_n$, the notations $h_n$ and $S_n$ and $\psi(n + 1) + \gamma$ are found in mathematical literature. The letter $H$ stands for "harmonic," and we speak of $H_n$ as a *harmonic number* because $(1)$ is customarily called the harmonic series.)

It may seem at first that $H_n$ does not get too large when $n$ has a large value, since we are always adding smaller and smaller numbers. But actually it is not hard to see that $H_n$ will get as large as we please if we take $n$ to be big enough, because

$$H_{2^m} \ge 1 + \frac{m}{2}. \tag{2}$$

This lower bound follows from the observation that, for $m \ge 0$, we have

$$\begin{aligned}
H_{2^{m+1}} &= H_{2^m} + \frac{1}{2^m + 1} + \frac{1}{2^m + 2} + \cdots + \frac{1}{2^{m+1}} \\
&\ge H_{2^m} + \frac{1}{2^{m+1}} + \frac{1}{2^{m+1}} + \cdots + \frac{1}{2^{m+1}} = H_{2^m} + \frac{1}{2}.
\end{aligned}$$

So as $m$ increases by $1$, the left-hand side of $(2)$ increases by at least $\frac{1}{2}$.

It is important to have more detailed information about the value of $H_n$ than is given in Eq. $(2)$. The approximate size of $H_n$ is a well-known quantity (at least in mathematical circles) that may be expressed as follows:

$$H_n = \ln n + \gamma + \frac{1}{2n} - \frac{1}{12n^2} + \frac{1}{120n^4} - \epsilon, \quad 0 < \epsilon < \frac{1}{252n^6}. \tag{3}$$

Here $\gamma = 0.5772156649\dots$ is *Euler's constant*, introduced by Leonhard Euler in *Commentarii Acad. Sci. Imp. Pet.* **7** (1734), 150–161. Exact values of $H_n$ for small $n$, and a 40-place value for $\gamma$, are given in the tables in Appendix A. We shall derive Eq. $(3)$ in Section 1.2.11.2.

Thus $H_n$ is reasonably close to the natural logarithm of $n$. Exercise 7(a) demonstrates in a simple way that $H_n$ has a somewhat logarithmic behavior.

In a sense, $H_n$ just barely goes to infinity as $n$ gets large, because the similar sum

$$1 + \frac{1}{2^r} + \frac{1}{3^r} + \cdots + \frac{1}{n^r} \tag{4}$$

stays bounded for all $n$, when $r$ is any real-valued exponent *greater* than unity. (See exercise 3.) We denote the sum in Eq. $(4)$ by $H_n^{(r)}$.

When the exponent $r$ in Eq. $(4)$ is at least $2$, the value of $H_n^{(r)}$ is fairly close to its maximum value $H_\infty^{(r)}$, except for very small $n$. The quantity $H_\infty^{(r)}$ is very

<!-- [Vol. 1 | Book Page 76 | PDF Page 92] -->

well known in mathematics as *Riemann's zeta function*:

$$H_\infty^{(r)} = \zeta(r) = \sum_{k \ge 1} \frac{1}{k^r}. \tag{5}$$

If $r$ is an even integer, the value of $\zeta(r)$ is known to be equal to

$$H_\infty^{(r)} = \frac{1}{2} |B_r| \frac{(2\pi)^r}{r!}, \qquad \text{integer } r/2 \ge 1, \tag{6}$$

where $B_r$ is a Bernoulli number (see Section 1.2.11.2 and Appendix A). In particular,

$$H_\infty^{(2)} = \frac{\pi^2}{6}, \qquad H_\infty^{(4)} = \frac{\pi^4}{90}, \qquad H_\infty^{(6)} = \frac{\pi^6}{945}, \qquad H_\infty^{(8)} = \frac{\pi^8}{9450}. \tag{7}$$

These results are due to Euler; for discussion and proof, see *CMath*, §6.5.

Now we will consider a few important sums that involve harmonic numbers. First,

$$\sum_{k=1}^n H_k = (n + 1)H_n - n. \tag{8}$$

This follows from a simple interchange of summation:

$$\sum_{k=1}^n \sum_{j=1}^k \frac{1}{j} = \sum_{j=1}^n \sum_{k=j}^n \frac{1}{j} = \sum_{j=1}^n \frac{n + 1 - j}{j}.$$

Formula $(8)$ is a special case of the sum $\sum_{k=1}^n \binom{k}{m} H_k$, which we will now determine using an important technique called summation by parts (see exercise 10). Summation by parts is a useful way to evaluate $\sum a_k b_k$ whenever the quantities $\sum a_k$ and $(b_{k+1} - b_k)$ have simple forms. We observe in this case that

$$\binom{k}{m} = \binom{k + 1}{m + 1} - \binom{k}{m + 1},$$

and therefore

$$\binom{k}{m} H_k = \binom{k + 1}{m + 1} \biggl( H_{k+1} - \frac{1}{k + 1} \biggr) - \binom{k}{m + 1} H_k;$$

hence

$$\begin{aligned}
\sum_{k=1}^n \binom{k}{m} H_k &= \Biggl( \binom{2}{m + 1} H_2 - \binom{1}{m + 1} H_1 \Biggr) + \cdots \\
&\qquad + \Biggl( \binom{n + 1}{m + 1} H_{n+1} - \binom{n}{m + 1} H_n \Biggr) - \sum_{k=1}^n \binom{k + 1}{m + 1} \frac{1}{k + 1} \\
&= \binom{n + 1}{m + 1} H_{n+1} - \binom{1}{m + 1} H_1 - \frac{1}{m + 1} \sum_{k=0}^n \binom{k}{m} + \frac{1}{m + 1} \binom{0}{m}.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 77 | PDF Page 93] -->

Applying Eq. 1.2.6–$(11)$ yields the desired formula:

$$\sum_{k=1}^n \binom{k}{m} H_k = \binom{n + 1}{m + 1} \biggl( H_{n+1} - \frac{1}{m + 1} \biggr). \tag{9}$$

(This derivation and its final result are analogous to the evaluation of

$$\int_1^n x^m \ln x \, dx = \frac{n^{m+1}}{m + 1} \biggl( \ln n - \frac{1}{m + 1} \biggr) + \frac{1}{(m + 1)^2}$$

using what calculus books call integration by parts.)

We conclude this section by considering a different kind of sum, $\sum_k \binom{n}{k} x^k H_k$, which we will temporarily denote by $S_n$ for brevity. We find that

$$\begin{aligned}
S_{n+1} = \sum_k \biggl( \binom{n}{k} + \binom{n}{k - 1} \biggr) x^k H_k &= S_n + x \sum_{k \ge 1} \binom{n}{k - 1} x^{k-1} \biggl( H_{k-1} + \frac{1}{k} \biggr) \\
&= S_n + x S_n + \frac{1}{n + 1} \sum_{k \ge 1} \binom{n + 1}{k} x^k.
\end{aligned}$$

Hence $S_{n+1} = (x + 1)S_n + \bigl((x + 1)^{n+1} - 1\bigr)/(n + 1)$, and we have

$$\frac{S_{n+1}}{(x + 1)^{n+1}} = \frac{S_n}{(x + 1)^n} + \frac{1}{n + 1} - \frac{1}{(n + 1)(x + 1)^{n+1}}.$$

This equation, together with the fact that $S_1 = x$, shows us that

$$\frac{S_n}{(x + 1)^n} = H_n - \sum_{k=1}^n \frac{1}{k(x + 1)^k}. \tag{10}$$

The remaining sum is part of the infinite series for $\ln\bigl(1/\bigl(1 - 1/(x + 1)\bigr)\bigr) = \ln(1 + 1/x)$, and when $x > 0$, the series is convergent; the difference is

$$\sum_{k > n} \frac{1}{k(x + 1)^k} < \frac{1}{(n + 1)(x + 1)^{n+1}} \sum_{k \ge 0} \frac{1}{(x + 1)^k} = \frac{1}{(n + 1)(x + 1)^n x}.$$

This proves the following theorem:

**Theorem A.** *If $x > 0$, then*

$$\sum_{k=1}^n \binom{n}{k} x^k H_k = (x + 1)^n \biggl( H_n - \ln\biggl(1 + \frac{1}{x}\biggr) \biggr) + \epsilon,$$

*where $0 < \epsilon < 1/\bigl(x(n + 1)\bigr)$.* $\blacksquare$

---

### EXERCISES

**1.** $[01]$ What are $H_0$, $H_1$, and $H_2$?

**2.** $[13]$ Show that the simple argument used in the text to prove that $H_{2^m} \ge 1 + m/2$ can be slightly modified to prove that $H_{2^m} \le 1 + m$.

<!-- [Vol. 1 | Book Page 78 | PDF Page 94] -->

**3.** $[M21]$ Generalize the argument used in the previous exercise to show that, for $r > 1$, the sum $H_n^{(r)}$ remains bounded for all $n$. Find an upper bound.

**► 4.** $[10]$ Decide which of the following statements are true for all positive integers $n$: (a) $H_n < \ln n$. (b) $H_n > \ln n$. (c) $H_n > \ln n + \gamma$.

**5.** $[15]$ Give the value of $H_{10000}$ to $15$ decimal places, using the tables in Appendix A.

**6.** $[M15]$ Prove that the harmonic numbers are directly related to Stirling's numbers, which were introduced in the previous section; in fact,

$$H_n = \left[ \begin{matrix} n + 1 \\ 2 \end{matrix} \right] \bigg/ n!.$$

**7.** $[M21]$ Let $T(m, n) = H_m + H_n - H_{mn}$. (a) Show that when $m$ or $n$ increases, $T(m, n)$ never increases (assuming that $m$ and $n$ are positive). (b) Compute the minimum and maximum values of $T(m, n)$ for $m, n > 0$.

**8.** $[HM18]$ Compare Eq. $(8)$ with $\sum_{k=1}^n \ln k$; estimate the difference as a function of $n$.

**► 9.** $[M18]$ Theorem A applies only when $x > 0$; what is the value of the sum considered when $x = -1$?

**10.** $[M20]$ (*Summation by parts.*) We have used special cases of the general method of summation by parts in exercise 1.2.4–42 and in the derivation of Eq. $(9)$. Prove the general formula

$$\sum_{1 \le k < n} (a_{k+1} - a_k)b_k = a_n b_n - a_1 b_1 - \sum_{1 \le k < n} a_{k+1}(b_{k+1} - b_k).$$

**► 11.** $[M21]$ Using summation by parts, evaluate

$$\sum_{1 < k \le n} \frac{1}{k(k - 1)} H_k.$$

**► 12.** $[M10]$ Evaluate $H_\infty^{(1000)}$ correct to at least $100$ decimal places.

**13.** $[M22]$ Prove the identity

$$\sum_{k=1}^n \frac{x^k}{k} = H_n + \sum_{k=1}^n \binom{n}{k} \frac{(x - 1)^k}{k}.$$

(Note in particular the special case $x = 0$, which gives us an identity related to exercise 1.2.6–48.)

**14.** $[M22]$ Show that $\sum_{k=1}^n H_k / k = \frac{1}{2}(H_n^2 + H_n^{(2)})$, and evaluate $\sum_{k=1}^n H_k / (k + 1)$.

**► 15.** $[M23]$ Express $\sum_{k=1}^n H_k^2$ in terms of $n$ and $H_n$.

**16.** $[18]$ Express the sum $1 + \frac{1}{3} + \cdots + \frac{1}{2n - 1}$ in terms of harmonic numbers.

**17.** $[M24]$ (E. Waring, 1782.) Let $p$ be an odd prime. Show that the numerator of $H_{p-1}$ is divisible by $p$.

**18.** $[M33]$ (J. Selfridge.) What is the highest power of $2$ that divides the numerator of $1 + \frac{1}{3} + \cdots + \frac{1}{2n - 1}$?

**► 19.** $[M30]$ List all nonnegative integers $n$ for which $H_n$ is an integer. [*Hint:* If $H_n$ has odd numerator and even denominator, it cannot be an integer.]

<!-- [Vol. 1 | Book Page 79 | PDF Page 95] -->

**20.** $[HM22]$ There is an analytic way to approach summation problems such as the one leading to Theorem A in this section: If $f(x) = \sum_{k \ge 0} a_k x^k$, and this series converges for $x = x_0$, prove that

$$\sum_{k \ge 0} a_k x_0^k H_k = \int_0^1 \frac{f(x_0) - f(x_0 y)}{1 - y} \, dy.$$

**21.** $[M24]$ Evaluate $\sum_{k=1}^n H_k / (n + 1 - k)$.

**22.** $[M28]$ Evaluate $\sum_{k=0}^n H_k H_{n-k}$.

**23.** $[HM20]$ By considering the function $\Gamma'(x)/\Gamma(x)$, show how we can get a natural generalization of $H_n$ to noninteger values of $n$. You may use the fact that $\Gamma'(1) = -\gamma$, anticipating the next exercise.

**24.** $[HM21]$ Show that

$$x e^{\gamma x} \prod_{k \ge 1} \biggl( \biggl(1 + \frac{x}{k}\biggr) e^{-x/k} \biggr) = \frac{1}{\Gamma(x)}.$$

(Consider the partial products of this infinite product.)
