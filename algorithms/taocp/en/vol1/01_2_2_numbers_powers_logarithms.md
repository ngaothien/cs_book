<!-- [Vol. 1 | Book Page 21 | PDF Page 37] -->

### 1.2.2. Numbers, Powers, and Logarithms

Let us now begin our study of numerical mathematics by taking a good look at the numbers we are dealing with. The *integers* are the whole numbers

$$\dots, -3, -2, -1, 0, 1, 2, 3, \dots$$

(negative, zero, or positive). A *rational number* is the ratio (quotient) of two integers, $p/q$, where $q$ is positive. A *real number* is a quantity $x$ that has a *decimal expansion*

$$x = n + 0.d_1 d_2 d_3 \dots, \tag{1}$$

where $n$ is an integer, each $d_i$ is a digit between $0$ and $9$, and the sequence of digits doesn't end with infinitely many $9$s. The representation $(1)$ means that

$$n + \frac{d_1}{10} + \frac{d_2}{100} + \dots + \frac{d_k}{10^k} \le x < n + \frac{d_1}{10} + \frac{d_2}{100} + \dots + \frac{d_k}{10^k} + \frac{1}{10^k}, \tag{2}$$

for all positive integers $k$. Examples of real numbers that are not rational are

$$\begin{aligned}
\pi &= 3.14159265358979\dots, && \text{the ratio of circumference to diameter in a circle;} \\
\phi &= 1.61803398874989\dots, && \text{the \textit{golden ratio} $(1 + \sqrt{5})/2$ (see Section 1.2.8).}
\end{aligned}$$

A table of important constants, to forty decimal places of accuracy, appears in Appendix A. We need not discuss the familiar properties of addition, subtraction, multiplication, division, and comparison of real numbers.

Difficult problems about integers are often solved by working with real numbers, and difficult problems about real numbers are often solved by working with a still more general class of values called complex numbers. A *complex number* is a quantity $z$ of the form $z = x + iy$, where $x$ and $y$ are real and $i$ is a special quantity that satisfies the equation $i^2 = -1$. We call $x$ and $y$ the *real part* and the *imaginary part* of $z$, and we define the absolute value of $z$ to be

$$|z| = \sqrt{x^2 + y^2}. \tag{3}$$

The *complex conjugate* of $z$ is $\bar{z} = x - iy$, and we have $z\bar{z} = x^2 + y^2 = |z|^2$. The theory of complex numbers is in many ways simpler and more beautiful than the theory of real numbers, but it is usually considered to be an advanced topic. Therefore we shall concentrate on real numbers in this book, except when real numbers turn out to be unnecessarily complicated.

If $u$ and $v$ are real numbers with $u \le v$, the *closed interval* $[u \mathinner{..} v]$ is the set of real numbers $x$ such that $u \le x \le v$. The *open interval* $(u \mathinner{..} v)$ is, similarly, the set of $x$ such that $u < x < v$. And *half-open intervals* $[u \mathinner{..} v)$ or $(u \mathinner{..} v]$ are defined in an analogous way. We also allow $u$ to be $-\infty$ or $v$ to be $\infty$ at an open endpoint, meaning that there is no lower or upper bound; thus $(-\infty \mathinner{..} \infty)$ stands for the set of all real numbers, and $[0 \mathinner{..} \infty)$ denotes the nonnegative reals.

<!-- [Vol. 1 | Book Page 22 | PDF Page 38] -->

Throughout this section, let the letter $b$ stand for a positive real number. If $n$ is an integer, then $b^n$ is defined by the familiar rules

$$b^0 = 1, \qquad b^n = b^{n-1}b \quad\text{if}\quad n > 0, \qquad b^n = b^{n+1}/b \quad\text{if}\quad n < 0. \tag{4}$$

It is easy to prove by induction that the *laws of exponents* are valid:

$$b^{x+y} = b^x b^y, \qquad (b^x)^y = b^{xy}, \tag{5}$$

whenever $x$ and $y$ are integers.

If $u$ is a positive real number and if $m$ is a positive integer, there is always a unique positive real number $v$ such that $v^m = u$; it is called the *$m$th root* of $v$, and denoted $v = \sqrt[m]{u}$.

We now define $b^r$ for rational numbers $r$ as follows:

$$b^{p/q} = \sqrt[q]{b^p}. \tag{6}$$

This definition, due to Oresme (c. 1360), is a good one, since $b^{ap/aq} = b^{p/q}$, and since the laws of exponents are still correct even when $x$ and $y$ are arbitrary rational numbers (see exercise 9).

Finally, we define $b^x$ for all real values of $x$. Suppose first that $b > 1$; if $x$ is given by Eq. $(1)$, we want

$$b^{n + d_1/10 + \dots + d_k/10^k} \le b^x < b^{n + d_1/10 + \dots + d_k/10^k + 1/10^k}. \tag{7}$$

This *defines* $b^x$ as a unique positive real number, since the difference between the right and left extremes in Eq. $(7)$ is $b^{n + d_1/10 + \dots + d_k/10^k}(b^{1/10^k} - 1)$; by exercise 13 below, this difference is less than $b^{n+1}(b - 1)/10^k$, and if we take $k$ large enough, we can therefore get any desired accuracy for $b^x$.

For example, we find that

$$10^{0.30102999} = 1.9999999739\dots, \qquad 10^{0.30103000} = 2.0000000199\dots; \tag{8}$$

therefore if $b = 10$ and $x = 0.30102999\dots$, we know the value of $10^x$ with an accuracy of better than one part in 10 million (although we still don't even know whether the decimal expansion of $10^x$ is $1.999\dots$ or $2.000\dots$).

When $b < 1$, we define $b^x = (1/b)^{-x}$; and when $b = 1$, $1^x = 1$. With these definitions, it can be proved that the laws of exponents $(5)$ hold for any *real* values of $x$ and $y$. These ideas for defining $b^x$ were first formulated by John Wallis (1655) and Isaac Newton (1669).

Now we come to an important question. Suppose that a positive real number $y$ is given; can we find a real number $x$ such that $y = b^x$? The answer is "yes" (provided that $b \ne 1$), for we simply use Eq. $(7)$ *in reverse* to determine $n$ and $d_1, d_2, \dots$ when $b^x = y$ is given. The resulting number $x$ is called the *logarithm of $y$ to the base $b$*, and we write this as $x = \log_b y$. By this definition we have

$$x = b^{\log_b x} = \log_b(b^x). \tag{9}$$

As an example, Eqs. $(8)$ show that

$$\log_{10} 2 = 0.30102999\dots\,. \tag{10}$$

<!-- [Vol. 1 | Book Page 23 | PDF Page 39] -->

From the laws of exponents it follows that

$$\log_b(xy) = \log_b x + \log_b y, \quad\text{if}\quad x > 0,\; y > 0 \tag{11}$$

and

$$\log_b(c^y) = y \log_b c, \quad\text{if}\quad c > 0. \tag{12}$$

Equation $(10)$ illustrates the so-called *common logarithms*, which we get when the base is $10$. One might expect that in computer work *binary logarithms* (to the base $2$) would be more useful, since most computers do binary arithmetic. Actually, we will see that binary logarithms are indeed very useful, but not only for that reason; the reason is primarily that a computer algorithm often makes two-way branches. Binary logarithms arise so frequently, it is wise to have a shorter notation for them. Therefore we shall write

$$\lg x = \log_2 x, \tag{13}$$

following a suggestion of Edward M. Reingold.

The question now arises as to whether or not there is any relationship between $\lg x$ and $\log_{10} x$; fortunately there is,

$$\log_{10} x = \log_{10}(2^{\lg x}) = (\lg x)(\log_{10} 2),$$

by Eqs. $(9)$ and $(12)$. Hence $\lg x = \log_{10} x / \log_{10} 2$, and in general we find that

$$\log_c x = \frac{\log_b x}{\log_b c}. \tag{14}$$

Equations $(11)$, $(12)$, and $(14)$ are the fundamental rules for manipulating logarithms.

It turns out that neither base $10$ nor base $2$ is really the most convenient base to work with in most cases. There is a real number, denoted by $e = 2.718281828459045\dots$, for which the logarithms have simpler properties. Logarithms to the base $e$ are conventionally called *natural logarithms*, and we write

$$\ln x = \log_e x. \tag{15}$$

![Fig. 6. Natural logarithm.](../../assets/vol1/fig_01_06_natural_logarithm.png)

This rather arbitrary definition (in fact, we haven't really defined $e$) probably doesn't strike the reader as being a very "natural" logarithm; yet we'll find that $\ln x$ seems more and more natural, the more we work with it. John Napier actually discovered natural logarithms (with slight modifications, and without connecting them with powers) before the year 1590, many years before any other kind of logarithm was known. The following two examples, proved in every calculus text, shed some light on why Napier's logarithms deserve to be called "natural": (a) In Fig. 6 the area of the shaded portion is $\ln x$. (b) If a bank pays compound interest at rate $r$, compounded semiannually, the return on each dollar is $(1 + r/2)^2$

<!-- [Vol. 1 | Book Page 24 | PDF Page 40] -->

dollars; if it is compounded quarterly, you get $(1 + r/4)^4$ dollars; and if it is compounded daily you probably get $(1 + r/365)^{365}$ dollars. Now if the interest were compounded *continuously*, you would get exactly $e^r$ dollars for every dollar (ignoring roundoff error). In this age of computers, many bankers have now actually reached the limiting formula.

The interesting history of the concepts of logarithm and exponential has been told in a series of articles by F. Cajori, *AMM* **20** (1913), 5–14, 35–47, 75–84, 107–117, 148–151, 173–182, 205–210.

We conclude this section by considering how to *compute* logarithms. One method is suggested immediately by Eq. $(7)$: If we let $b^x = y$ and raise all parts of that equation to the $10^k$-th power, we find that

$$b^m \le y^{10^k} < b^{m+1}, \tag{16}$$

for some integer $m$. All we have to do to get the logarithm of $y$ is to raise $y$ to this huge power and find which powers $(m, m + 1)$ of $b$ the result lies between; then $m/10^k$ is the answer to $k$ decimal places.

A slight modification of this apparently impractical method leads to a simple and reasonable procedure. We will show how to calculate $\log_{10} x$ and to express the answer in the *binary* system, as

$$\log_{10} x = n + b_1/2 + b_2/4 + b_3/8 + \dots\,. \tag{17}$$

First we shift the decimal point of $x$ to the left or to the right so that we have $1 \le x/10^n < 10$; this determines the integer part, $n$. To obtain $b_1, b_2, \dots$, we now set $x_0 = x/10^n$ and, for $k \ge 1$,

$$\begin{aligned}
b_k &= 0, & x_k &= x_{k-1}^2, && \text{if}\quad x_{k-1}^2 < 10; \\
b_k &= 1, & x_k &= x_{k-1}^2/10, && \text{if}\quad x_{k-1}^2 \ge 10.
\end{aligned} \tag{18}$$

The validity of this procedure follows from the fact that

$$1 \le x_k = x^{2^k} / 10^{2^k(n + b_1/2 + \dots + b_k/2^k)} < 10, \tag{19}$$

for $k = 0, 1, 2, \dots$, as is easily proved by induction.

In practice, of course, we must work with only finite accuracy, so we cannot set $x_k = x_{k-1}^2$ exactly. Instead, we set $x_k = x_{k-1}^2$ *rounded* or *truncated* to a certain number of decimal places. For example, here is the evaluation of $\log_{10} 2$ rounded to four significant figures:

$$\begin{aligned}
x_0 &= 2.000; \\
x_1 &= 4.000, & b_1 &= 0; \qquad & x_6 &= 1.845, & b_6 &= 1; \\
x_2 &= 1.600, & b_2 &= 1; \qquad & x_7 &= 3.404, & b_7 &= 0; \\
x_3 &= 2.560, & b_3 &= 0; \qquad & x_8 &= 1.159, & b_8 &= 1; \\
x_4 &= 6.554, & b_4 &= 0; \qquad & x_9 &= 1.343, & b_9 &= 0; \\
x_5 &= 4.295, & b_5 &= 1; \qquad & x_{10} &= 1.804, & b_{10} &= 0; \qquad \text{etc.}
\end{aligned}$$

Computational error has caused errors to propagate; the true rounded value of $x_{10}$ is $1.798$. This will eventually cause $b_{19}$ to be computed incorrectly, and

<!-- [Vol. 1 | Book Page 25 | PDF Page 41] -->

we get the binary value $0.0100110100010000011\dots$, which corresponds to the decimal equivalent $0.301031\dots$ rather than the true value given in Eq. $(10)$.

With any method such as this it is necessary to examine the amount of computational error due to the limitations imposed. Exercise 27 derives an upper bound for the error; working to four figures as above, we find that the error in the value of the logarithm is guaranteed to be less than $0.00044$. Our answer above was more accurate than this primarily because $x_0$, $x_1$, $x_2$, and $x_3$ were obtained *exactly*.

This method is simple and quite interesting, but it is probably not the best way to calculate logarithms on a computer. Another method is given in exercise 25.

---

### EXERCISES

**1.** $[00]$ What is the smallest positive rational number?

**2.** $[00]$ Is $1 + 0.239999999\dots$ a decimal expansion?

**3.** $[02]$ What is $(-3)^{-3}$?

**► 4.** $[05]$ What is $(0.125)^{-2/3}$?

**5.** $[05]$ We defined real numbers in terms of a decimal expansion. Discuss how we could have defined them in terms of a binary expansion instead, and give a definition to replace Eq. $(2)$.

**6.** $[10]$ Let $x = m + 0.d_1 d_2 \dots$ and $y = n + 0.e_1 e_2 \dots$ be real numbers. Give a rule for determining whether $x = y$, $x < y$, or $x > y$, based on the decimal representation.

**7.** $[M23]$ Given that $x$ and $y$ are integers, prove the laws of exponents, starting from the definition given by Eq. $(4)$.

**8.** $[25]$ Let $m$ be a positive integer. *Prove* that every positive real number $u$ has a unique positive $m$th root, by giving a method to construct successively the values $n, d_1, d_2, \dots$ in the decimal expansion of the root.

**9.** $[M23]$ Given that $x$ and $y$ are rational, prove the laws of exponents under the assumption that the laws hold when $x$ and $y$ are integers.

**10.** $[18]$ Prove that $\log_{10} 2$ is not a rational number.

**► 11.** $[10]$ If $b = 10$ and $x \approx \log_{10} 2$, to how many decimal places of accuracy will we need to know the value of $x$ in order to determine the first three decimal places of the decimal expansion of $b^x$? (*Note:* You may use the result of exercise 10 in your discussion.)

**12.** $[02]$ Explain why Eq. $(10)$ follows from Eqs. $(8)$.

**► 13.** $[M23]$ (a) Given that $x$ is a positive real number and $n$ is a positive integer, prove the inequality $\sqrt[n]{1 + x} - 1 \le x/n$. (b) Use this fact to justify the remarks following $(7)$.

**14.** $[15]$ Prove Eq. $(12)$.

**15.** $[10]$ Prove or disprove:

$$\log_b x/y = \log_b x - \log_b y, \quad\text{if}\quad x, y > 0.$$

**16.** $[00]$ How can $\log_{10} x$ be expressed in terms of $\ln x$ and $\ln 10$?

**► 17.** $[05]$ What is $\lg 32$? $\log_\pi \pi$? $\ln e$? $\log_b 1$? $\log_b(-1)$?

<!-- [Vol. 1 | Book Page 26 | PDF Page 42] -->

**18.** $[10]$ Prove or disprove: $\log_8 x = \frac{1}{2}\lg x$.

**► 19.** $[20]$ If $n$ is an integer whose decimal representation is $14$ digits long, will the value of $n$ fit in a computer word with a capacity of $47$ bits and a sign bit?

**20.** $[10]$ Is there any simple relation between $\log_{10} 2$ and $\log_2 10$?

**21.** $[15]$ (*Logs of logs.*) Express $\log_b \log_b x$ in terms of $\ln \ln x$, $\ln \ln b$, and $\ln b$.

**► 22.** $[20]$ (R. W. Hamming.) Prove that

$$\lg x \approx \ln x + \log_{10} x,$$

with less than $1\%$ error! (Thus a table of natural logarithms and of common logarithms can be used to get approximate values of binary logarithms as well.)

**23.** $[M25]$ Give a *geometric* proof that $\ln xy = \ln x + \ln y$, based on Fig. 6.

**24.** $[15]$ Explain how the method used for calculating logarithms to the base $10$ at the end of this section can be modified to produce logarithms to base $2$.

**25.** $[22]$ Suppose that we have a binary computer and a number $x$, $1 \le x < 2$. Show that the following algorithm, which uses only shifting, addition, and subtraction operations proportional to the number of places of accuracy desired, may be used to calculate an approximation to $y = \log_b x$:

- **L1.** [Initialize.] Set $y \leftarrow 0$, $z \leftarrow x$ shifted right $1$, $k \leftarrow 1$.
- **L2.** [Test for end.] If $x = 1$, stop.
- **L3.** [Compare.] If $x - z < 1$, set $z \leftarrow z$ shifted right $1$, $k \leftarrow k + 1$, and repeat this step.
- **L4.** [Reduce values.] Set $x \leftarrow x - z$, $z \leftarrow x$ shifted right $k$, $y \leftarrow y + \log_b(2^k/(2^k - 1))$, and go to L2. $\blacksquare$

[*Notes:* This method is very similar to the method used for division in computer hardware. The idea goes back in essence to Henry Briggs, who used it (in decimal rather than binary form) to compute logarithm tables, published in 1624. We need an auxiliary table of the constants $\log_b 2$, $\log_b(4/3)$, $\log_b(8/7)$, etc., to as many values as the precision of the computer. The algorithm involves intentional computational errors, as numbers are shifted to the right, so that eventually $x$ will be reduced to $1$ and the algorithm will terminate. The purpose of this exercise is to explain why it will terminate and why it computes an approximation to $\log_b x$.]

**26.** $[M27]$ Determine upper bounds on the accuracy of the algorithm in the previous exercise, based on the precision used in the arithmetic operations.

**► 27.** $[M25]$ Consider the method for calculating $\log_{10} x$ discussed in the text. Let $x'_k$ denote the computed approximation to $x_k$, determined as follows: $x(1 - \delta) \le 10^n x'_0 \le x(1 + \epsilon)$; and in the determination of $x'_k$ by Eqs. $(18)$, the quantity $y_k$ is used in place of $(x'_{k-1})^2$, where $(x'_{k-1})^2(1 - \delta) \le y_k \le (x'_{k-1})^2(1 + \epsilon)$ and $1 \le y_k < 100$. Here $\delta$ and $\epsilon$ are small constants that reflect the upper and lower errors due to rounding or truncation. If $\log' x$ denotes the result of the calculations, show that after $k$ steps we have

$$\log_{10} x + 2\log_{10}(1 - \delta) - 1/2^k < \log' x \le \log_{10} x + 2\log_{10}(1 + \epsilon).$$

**28.** $[M30]$ (R. Feynman.) Develop a method for computing $b^x$ when $0 \le x < 1$, using only shifting, addition, and subtraction (similar to the algorithm in exercise 25), and analyze its accuracy.

<!-- [Vol. 1 | Book Page 27 | PDF Page 43] -->

**29.** $[HM20]$ Let $x$ be a real number greater than $1$. (a) For what real number $b > 1$ is $b \log_b x$ a minimum? (b) For what *integer* $b > 1$ is it a minimum? (c) For what integer $b > 1$ is $(b + 1)\log_b x$ a minimum?

