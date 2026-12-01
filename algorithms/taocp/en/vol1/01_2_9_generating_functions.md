<!-- [Vol. 1 | Book Page 87 | PDF Page 103] -->

### 1.2.9. Generating Functions

Whenever we want to obtain information about a sequence of numbers $\langle a_n \rangle = a_0, a_1, a_2, \dots$, we can set up an infinite sum in terms of a "parameter" $z$,

$$G(z) = a_0 + a_1 z + a_2 z^2 + \cdots = \sum_{n \ge 0} a_n z^n. \tag{1}$$

We can then try to obtain information about the function $G$. This function is a single quantity that represents the whole sequence; if the sequence $\langle a_n \rangle$ has been defined inductively (that is, if $a_n$ has been defined in terms of $a_0, a_1, \dots, a_{n-1}$) this is an important advantage. Furthermore, we can recover the individual values of $a_0, a_1, \dots$ from the function $G(z)$, assuming that the infinite sum in Eq. $(1)$ exists for some nonzero value of $z$, by using techniques of differential calculus.

We call $G(z)$ the *generating function* for the sequence $a_0, a_1, a_2, \dots$. The use of generating functions opens up a whole new range of techniques, and it broadly increases our capacity for problem solving. As mentioned in the previous section, A. De Moivre introduced generating functions in order to solve the general linear recurrence problem. De Moivre's theory was extended to slightly more complicated recurrences by James Stirling, who showed how to apply differentiation and integration as well as arithmetic operations [*Methodus Differentialis* (London: 1730), Proposition 15]. A few years later, L. Euler began to use generating functions in several new ways, for example in his papers on partitions [*Commentarii Acad. Sci. Pet.* **13** (1741), 64–93; *Novi Comment. Acad. Sci. Pet.* **3** (1750), 125–169)]. Pierre S. Laplace developed the techniques further in his classic work *Théorie Analytique des Probabilités* (Paris: 1812).

The question of convergence of the infinite sum $(1)$ is of some importance. Any textbook about the theory of infinite series will prove that:

- a) If the series converges for a particular value of $z = z_0$, then it converges for all values of $z$ with $|z| < |z_0|$.
- b) The series converges for some $z \ne 0$ if and only if the sequence $\langle \sqrt[n]{|a_n|} \rangle$ is bounded. (If this condition is not satisfied, we may be able to get a convergent series for the sequence $\langle a_n / n! \rangle$ or for some other related sequence.)

On the other hand, it often does not pay to worry about convergence of the series when we work with generating functions, since we are only exploring possible approaches to the solution of some problem. When we discover the solution by *any* means, however sloppy, we may be able to justify the solution independently. For example, in the previous section we used a generating function to deduce Eq. $(14)$; yet once such an equation has been found, it is a simple matter to prove it by induction, and we need not even mention that we used generating functions to discover it. Furthermore one can show that most (if not all) of the operations we do with generating functions can be rigorously justified without regard to the convergence of the series. See, for example, E. T. Bell, *Trans. Amer. Math. Soc.* **25** (1923), 135–154; Ivan Niven, *AMM* **76** (1969),

<!-- [Vol. 1 | Book Page 88 | PDF Page 104] -->

871–889; Peter Henrici, *Applied and Computational Complex Analysis* **1** (Wiley, 1974), Chapter 1.

Let us now study the principal techniques used with generating functions.

**A. Addition.** If $G(z)$ is the generating function for $\langle a_n \rangle = a_0, a_1, \dots$ and $H(z)$ is the generating function for $\langle b_n \rangle = b_0, b_1, \dots$, then $\alpha G(z) + \beta H(z)$ is the generating function for $\langle \alpha a_n + \beta b_n \rangle = \alpha a_0 + \beta b_0, \alpha a_1 + \beta b_1, \dots$:

$$\alpha \sum_{n \ge 0} a_n z^n + \beta \sum_{n \ge 0} b_n z^n = \sum_{n \ge 0} (\alpha a_n + \beta b_n)z^n. \tag{2}$$

**B. Shifting.** If $G(z)$ is the generating function for $\langle a_n \rangle = a_0, a_1, \dots$ then $z^m G(z)$ is the generating function for $\langle a_{n-m} \rangle = 0, \dots, 0, a_0, a_1, \dots$:

$$z^m \sum_{n \ge 0} a_n z^n = \sum_{n \ge m} a_{n-m} z^n. \tag{3}$$

The last summation may be extended over all $n \ge 0$ if we regard $a_n = 0$ for any negative value of $n$.

Similarly, $\bigl(G(z) - a_0 - a_1 z - \cdots - a_{m-1} z^{m-1}\bigr)/z^m$ is the generating function for $\langle a_{n+m} \rangle = a_m, a_{m+1}, \dots$:

$$z^{-m} \sum_{n \ge m} a_n z^n = \sum_{n \ge 0} a_{n+m} z^n. \tag{4}$$

We combined operations A and B to solve the Fibonacci problem in the previous section: $G(z)$ was the generating function for $\langle F_n \rangle$, $z G(z)$ for $\langle F_{n-1} \rangle$, $z^2 G(z)$ for $\langle F_{n-2} \rangle$, and $(1 - z - z^2)G(z)$ for $\langle F_n - F_{n-1} - F_{n-2} \rangle$. Then, since $F_n - F_{n-1} - F_{n-2}$ is zero when $n \ge 2$, we found that $(1 - z - z^2)G(z)$ is a polynomial. Similarly, given any *linearly recurrent* sequence, that is, a sequence where $a_n = c_1 a_{n-1} + \cdots + c_m a_{n-m}$, the generating function will be a polynomial divided by $(1 - c_1 z - \cdots - c_m z^m)$.

Let us consider the simplest example of all: If $G(z)$ is the generating function for the *constant* sequence $1, 1, 1, \dots$, then $z G(z)$ generates $0, 1, 1, \dots$, so $(1 - z)G(z) = 1$. This gives us the simple but very important formula

$$\frac{1}{1 - z} = 1 + z + z^2 + \cdots. \tag{5}$$

**C. Multiplication.** If $G(z)$ is the generating function for $a_0, a_1, \dots$ and $H(z)$ is the generating function for $b_0, b_1, \dots$, then

$$\begin{aligned}
G(z)H(z) &= (a_0 + a_1 z + a_2 z^2 + \cdots)(b_0 + b_1 z + b_2 z^2 + \cdots) \\
&= (a_0 b_0) + (a_0 b_1 + a_1 b_0)z + (a_0 b_2 + a_1 b_1 + a_2 b_0)z^2 + \cdots;
\end{aligned}$$

thus $G(z)H(z)$ is the generating function for the sequence $c_0, c_1, \dots$, where

$$c_n = \sum_{k=0}^n a_k b_{n-k}. \tag{6}$$

<!-- [Vol. 1 | Book Page 89 | PDF Page 105] -->

Equation $(3)$ is a very special case of this. Another important special case occurs when each $b_n$ is equal to unity:

$$\frac{1}{1 - z} G(z) = a_0 + (a_0 + a_1)z + (a_0 + a_1 + a_2)z^2 + \cdots. \tag{7}$$

Here we have the generating function for the sums of the original sequence.

The rule for a product of *three* functions follows from $(6)$; $F(z)G(z)H(z)$ generates $d_0, d_1, d_2, \dots$, where

$$d_n = \sum_{\substack{i, j, k \ge 0 \\ i+j+k=n}} a_i b_j c_k. \tag{8}$$

The general rule for products of *any number* of functions (whenever this is meaningful) is

$$\prod_{j \ge 0} \sum_{k \ge 0} a_{jk} z^k = \sum_{n \ge 0} z^n \sum_{\substack{k_0, k_1, \dots \ge 0 \\ k_0 + k_1 + \cdots = n}} a_{0 k_0} a_{1 k_1} \dots. \tag{9}$$

When the recurrence relation for some sequence involves binomial coefficients, we often want to get a generating function for a sequence $c_0, c_1, \dots$ defined by

$$c_n = \sum_k \binom{n}{k} a_k b_{n-k}. \tag{10}$$

In this case it is usually better to use generating functions for the sequences $\langle a_n / n! \rangle$, $\langle b_n / n! \rangle$, $\langle c_n / n! \rangle$, since we have

$$\biggl( \frac{a_0}{0!} + \frac{a_1}{1!} z + \frac{a_2}{2!} z^2 + \cdots \biggr) \biggl( \frac{b_0}{0!} + \frac{b_1}{1!} z + \frac{b_2}{2!} z^2 + \cdots \biggr) = \biggl( \frac{c_0}{0!} + \frac{c_1}{1!} z + \frac{c_2}{2!} z^2 + \cdots \biggr), \tag{11}$$

where $c_n$ is given by Eq. $(10)$.

**D. Change of $z$.** Clearly $G(cz)$ is the generating function for the sequence $a_0, ca_1, c^2 a_2, \dots$. As a particular case, the generating function for $1, c, c^2, c^3, \dots$ is $1/(1 - cz)$.

There is a familiar trick for extracting alternate terms of a series:

$$\begin{aligned}
\frac{1}{2}\bigl(G(z) + G(-z)\bigr) &= a_0 \phantom{{} + a_1 z} + a_2 z^2 \phantom{{} + a_3 z^3} + a_4 z^4 \phantom{{} + a_5 z^5} + \cdots, \\
\frac{1}{2}\bigl(G(z) - G(-z)\bigr) &= \phantom{a_0 + {}} a_1 z \phantom{{} + a_2 z^2} + a_3 z^3 \phantom{{} + a_4 z^4} + a_5 z^5 + \cdots.
\end{aligned} \tag{12}$$

Using complex roots of unity, we can extend this idea and extract every $m$th term: Let $\omega = e^{2\pi i/m} = \cos(2\pi/m) + i\sin(2\pi/m)$; we have

$$\sum_{n \bmod m = r} a_n z^n = \frac{1}{m} \sum_{0 \le k < m} \omega^{-kr} G(\omega^k z), \quad 0 \le r < m. \tag{13}$$

(See exercise 14.) For example, if $m = 3$ and $r = 1$, we have $\omega = -\frac{1}{2} + \frac{\sqrt{3}}{2}i$, a complex cube root of unity; it follows that

$$a_1 z + a_4 z^4 + a_7 z^7 + \cdots = \frac{1}{3}\bigl(G(z) + \omega^{-1}G(\omega z) + \omega^{-2}G(\omega^2 z)\bigr).$$

<!-- [Vol. 1 | Book Page 90 | PDF Page 106] -->

**E. Differentiation and integration.** The techniques of calculus give us further operations. If $G(z)$ is given by Eq. $(1)$, the derivative is

$$G'(z) = a_1 + 2a_2 z + 3a_3 z^2 + \cdots = \sum_{k \ge 0} (k + 1)a_{k+1} z^k. \tag{14}$$

The generating function for the sequence $\langle n a_n \rangle$ is $z G'(z)$. Hence we can combine the $n$th term of a sequence with polynomials in $n$ by manipulating the generating function.

Reversing the process, integration gives another useful operation:

$$\int_0^z G(t) \, dt = a_0 z + \frac{1}{2} a_1 z^2 + \frac{1}{3} a_2 z^3 + \cdots = \sum_{k \ge 1} \frac{1}{k} a_{k-1} z^k. \tag{15}$$

As special cases, we have the derivative and integral of $(5)$:

$$\begin{aligned}
\frac{1}{(1 - z)^2} &= 1 + 2z + 3z^2 + \cdots = \sum_{k \ge 0} (k + 1)z^k. \tag{16} \\[4pt]
\ln \frac{1}{1 - z} &= z + \frac{1}{2} z^2 + \frac{1}{3} z^3 + \cdots = \sum_{k \ge 1} \frac{1}{k} z^k. \tag{17}
\end{aligned}$$

We can combine the second formula with Eq. $(7)$ to get the generating function for the harmonic numbers:

$$\frac{1}{1 - z} \ln \frac{1}{1 - z} = z + \frac{3}{2} z^2 + \frac{11}{6} z^3 + \cdots = \sum_{k \ge 0} H_k z^k. \tag{18}$$

**F. Known generating functions.** Whenever it is possible to determine the power series expansion of a function, we have implicitly found the generating function for a particular sequence. These special functions can be quite useful in conjunction with the operations described above. The most important power series expansions are given in the following list.

i) *Binomial theorem.*

$$(1 + z)^r = 1 + rz + \frac{r(r - 1)}{2} z^2 + \cdots = \sum_{k \ge 0} \binom{r}{k} z^k. \tag{19}$$

When $r$ is a negative integer, we get a special case already reflected in Eqs. $(5)$ and $(16)$:

$$\frac{1}{(1 - z)^{n+1}} = \sum_{k \ge 0} \binom{-n - 1}{k} (-z)^k = \sum_{k \ge 0} \binom{n + k}{n} z^k. \tag{20}$$

There is also a generalization, which was proved in exercise 1.2.6–25:

$$x^r = 1 + rz + \frac{r(r - 2t - 1)}{2} z^2 + \cdots = \sum_{k \ge 0} \binom{r - kt}{k} \frac{r}{r - kt} z^k, \tag{21}$$

if $x$ is the continuous function of $z$ that solves the equation $x^{t+1} = x^t + z$, where $x = 1$ when $z = 0$.

<!-- [Vol. 1 | Book Page 91 | PDF Page 107] -->

ii) *Exponential series.*

$$\exp z = e^z = 1 + z + \frac{1}{2!} z^2 + \cdots = \sum_{k \ge 0} \frac{1}{k!} z^k. \tag{22}$$

In general, we have the following formula involving Stirling numbers:

$$(e^z - 1)^n = z^n + \frac{1}{n + 1} \left\{ \begin{matrix} n + 1 \\ n \end{matrix} \right\} z^{n+1} + \cdots = n! \sum_k \left\{ \begin{matrix} k \\ n \end{matrix} \right\} z^k / k!. \tag{23}$$

iii) *Logarithm series* (see $(17)$ and $(18)$).

$$\ln(1 + z) = z - \frac{1}{2} z^2 + \frac{1}{3} z^3 - \cdots = \sum_{k \ge 1} \frac{(-1)^{k+1}}{k} z^k, \tag{24}$$

$$\frac{1}{(1 - z)^{m+1}} \ln\biggl(\frac{1}{1 - z}\biggr) = \sum_{k \ge 1} (H_{m+k} - H_m) \binom{m + k}{k} z^k. \tag{25}$$

Stirling numbers, as in $(23)$, give us a more general equation:

$$\biggl( \ln \frac{1}{1 - z} \biggr)^n = z^n + \frac{1}{n + 1} \left[ \begin{matrix} n + 1 \\ n \end{matrix} \right] z^{n+1} + \cdots = n! \sum_k \left[ \begin{matrix} k \\ n \end{matrix} \right] z^k / k!. \tag{26}$$

Further generalizations, including many sums of harmonic numbers, appear in papers by D. A. Zave, *Inf. Proc. Letters* **5** (1976), 75–77; J. Spieß, *Math. Comp.* **55** (1990), 839–863.

iv) *Miscellaneous.*

$$\begin{aligned}
z(z + 1)\dots(z + n - 1) &= \sum_k \left[ \begin{matrix} n \\ k \end{matrix} \right] z^k, \tag{27} \\[4pt]
\frac{z^n}{(1 - z)(1 - 2z)\dots(1 - nz)} &= \sum_k \left\{ \begin{matrix} k \\ n \end{matrix} \right\} z^k, \tag{28} \\[4pt]
\frac{z}{e^z - 1} = 1 - \frac{1}{2} z + \frac{1}{12} z^2 + \cdots &= \sum_{k \ge 0} \frac{B_k z^k}{k!}. \tag{29}
\end{aligned}$$

The coefficients $B_k$ that appear in the last formula are the *Bernoulli numbers*; they will be examined further in Section 1.2.11.2. A table of Bernoulli numbers appears in Appendix A.

The next identity, analogous to $(21)$, will be proved in exercise 2.3.4.4–29:

$$x^r = 1 + rz + \frac{r(r + 2t)}{2} z^2 + \cdots = \sum_{k \ge 0} \frac{r(r + kt)^{k-1}}{k!} z^k, \tag{30}$$

if $x$ is the continuous function of $z$ that solves the equation $x = e^{z x^t}$, where $x = 1$ when $z = 0$. Significant generalizations of $(21)$ and $(30)$ are discussed in exercise 4.7–22.

<!-- [Vol. 1 | Book Page 92 | PDF Page 108] -->

**G. Extracting a coefficient.** It is often convenient to use the notation

$$[z^n]\, G(z) \tag{31}$$

for the coefficient of $z^n$ in $G(z)$. For example, if $G(z)$ is the generating function in $(1)$ we have $[z^n]\, G(z) = a_n$ and $[z^n]\, G(z)/(1 - z) = \sum_{k=0}^n a_k$. One of the most fundamental results in the theory of complex variables is a formula of A. L. Cauchy [*Exercices de Math.* **1** (1826), 95–113 = *Œuvres* (2) **6**, 124–145, Eq. (11)], by which we can extract any desired coefficient with the help of a contour integral:

$$[z^n]\, G(z) = \frac{1}{2\pi i} \oint_{|z|=r} \frac{G(z) \, dz}{z^{n+1}}, \tag{32}$$

if $G(z)$ converges for $z = z_0$ and $0 < r < |z_0|$. The basic idea is that $\oint_{|z|=r} z^m \, dz$ is zero for all integers $m$ except $m = -1$, when the integral is

$$\int_{-\pi}^\pi (re^{i\theta})^{-1} \, d(re^{i\theta}) = i \int_{-\pi}^\pi d\theta = 2\pi i.$$

Equation $(32)$ is of importance primarily when we want to study the approximate value of a coefficient.

We conclude this section by returning to a problem that was only partially solved in Section 1.2.3. We saw in Eq. 1.2.3–$(13)$ and exercise 1.2.3–29 that

$$\begin{aligned}
\sum_{1 \le i \le j \le n} x_i x_j &= \frac{1}{2} \Biggl( \sum_{k=1}^n x_k \Biggr)^2 + \frac{1}{2} \Biggl( \sum_{k=1}^n x_k^2 \Biggr); \\[4pt]
\sum_{1 \le i \le j \le k \le n} x_i x_j x_k &= \frac{1}{6} \Biggl( \sum_{k=1}^n x_k \Biggr)^3 + \frac{1}{2} \Biggl( \sum_{k=1}^n x_k \Biggr) \Biggl( \sum_{k=1}^n x_k^2 \Biggr) + \frac{1}{3} \Biggl( \sum_{k=1}^n x_k^3 \Biggr).
\end{aligned}$$

In general, suppose that we have $n$ numbers $x_1, x_2, \dots, x_n$ and we want the sum

$$h_m = \sum_{1 \le j_1 \le \cdots \le j_m \le n} x_{j_1} \dots x_{j_m}. \tag{33}$$

If possible, this sum should be expressed in terms of $S_1, S_2, \dots, S_m$, where

$$S_j = \sum_{k=1}^n x_k^j, \tag{34}$$

the sum of $j$th powers. Using this more compact notation, the formulas above become $h_2 = \frac{1}{2} S_1^2 + \frac{1}{2} S_2$; $h_3 = \frac{1}{6} S_1^3 + \frac{1}{2} S_1 S_2 + \frac{1}{3} S_3$.

We can attack this problem by setting up the generating function

$$G(z) = 1 + h_1 z + h_2 z^2 + \cdots = \sum_{k \ge 0} h_k z^k. \tag{35}$$

<!-- [Vol. 1 | Book Page 93 | PDF Page 109] -->

By our rules for multiplying series, we find that

$$\begin{aligned}
G(z) &= (1 + x_1 z + x_1^2 z^2 + \cdots)(1 + x_2 z + x_2^2 z^2 + \cdots)\dots(1 + x_n z + x_n^2 z^2 + \cdots) \\
&= \frac{1}{(1 - x_1 z)(1 - x_2 z)\dots(1 - x_n z)}.
\end{aligned} \tag{36}$$

So $G(z)$ is the reciprocal of a polynomial. It often helps to take the logarithm of a product, and we find from $(17)$ that

$$\begin{aligned}
\ln G(z) &= \ln \frac{1}{1 - x_1 z} + \cdots + \ln \frac{1}{1 - x_n z} \\
&= \Biggl( \sum_{k \ge 1} \frac{x_1^k z^k}{k} \Biggr) + \cdots + \Biggl( \sum_{k \ge 1} \frac{x_n^k z^k}{k} \Biggr) = \sum_{k \ge 1} \frac{S_k z^k}{k}.
\end{aligned} \tag{37}$$

Now $\ln G(z)$ has been expressed in terms of the $S$'s; so all we must do to obtain the answer to our problem is to compute the power series expansion of $G(z)$ again, with the help of $(22)$ and $(9)$:

$$\begin{aligned}
G(z) = e^{\ln G(z)} = \exp\Biggl( \sum_{k \ge 1} \frac{S_k z^k}{k} \Biggr) &= \prod_{k \ge 1} e^{S_k z^k / k} \\
&= \biggl( 1 + S_1 z + \frac{S_1^2 z^2}{2!} + \cdots \biggr) \biggl( 1 + \frac{S_2 z^2}{2} + \frac{S_2^2 z^4}{2^2 \cdot 2!} + \cdots \biggr) \dots \\
&= \sum_{m \ge 0} \Biggl( \sum_{\substack{k_1, k_2, \dots, k_m \ge 0 \\ k_1 + 2k_2 + \cdots + m k_m = m}} \frac{S_1^{k_1}}{1^{k_1} k_1!} \frac{S_2^{k_2}}{2^{k_2} k_2!} \dots \frac{S_m^{k_m}}{m^{k_m} k_m!} \Biggr) z^m.
\end{aligned} \tag{38}$$

The parenthesized quantity is $h_m$. This rather imposing sum is really not complicated when it is examined carefully. The number of terms for a particular value of $m$ is $p(m)$, the number of partitions of $m$ (Section 1.2.1). For example, one partition of $12$ is

$$12 = 5 + 2 + 2 + 2 + 1;$$

this corresponds to a solution of the equation $k_1 + 2k_2 + \cdots + 12k_{12} = 12$, where $k_j$ is the number of $j$'s in the partition. In our example $k_1 = 1$, $k_2 = 3$, $k_5 = 1$, and the other $k$'s are zero; so we get the term

$$\frac{S_1}{1^1 1!} \frac{S_2^3}{2^3 3!} \frac{S_5}{5^1 1!} = \frac{1}{240} S_1 S_2^3 S_5$$

as part of the expression for $h_{12}$. By differentiating $(37)$ it is not difficult to derive the recurrence

$$h_n = \frac{1}{n}(S_1 h_{n-1} + S_2 h_{n-2} + \cdots + S_n h_0), \quad n \ge 1. \tag{39}$$

An enjoyable introduction to the applications of generating functions has been given by G. Pólya, "On picture writing," *AMM* **63** (1956), 689–697; his approach is continued in *CMath*, Chapter 7. See also the book *generatingfunctionology* by H. S. Wilf, second edition (Academic Press, 1994).

<!-- [Vol. 1 | Book Page 94 | PDF Page 110] -->

> *A generating function is a clothesline on which we hang up a sequence of numbers for display.*
> — H. S. WILF (1989)

---

### EXERCISES

**1.** $[M12]$ What is the generating function for the sequence $2, 5, 13, 35, \dots = \langle 2^n + 3^n \rangle$?

**► 2.** $[M13]$ Prove Eq. $(11)$.

**3.** $[HM21]$ Differentiate the generating function $(18)$ for $\langle H_n \rangle$, and compare this with the generating function for $\langle \sum_{k=0}^n H_k \rangle$. What relation can you deduce?

**4.** $[M01]$ Explain why Eq. $(19)$ is a special case of Eq. $(21)$.

**5.** $[M20]$ Prove Eq. $(23)$ by induction on $n$.

**► 6.** $[HM15]$ Find the generating function for

$$\Biggl\langle \sum_{0 < k < n} \frac{1}{k(n - k)} \Biggr\rangle;$$

differentiate it and express the coefficients in terms of harmonic numbers.

**7.** $[M15]$ Verify all the steps leading to Eq. $(38)$.

**8.** $[M23]$ Find the generating function for $p(n)$, the number of partitions of $n$.

**9.** $[M11]$ In the notation of Eqs. $(34)$ and $(35)$, what is $h_4$ in terms of $S_1$, $S_2$, $S_3$, and $S_4$?

**► 10.** $[M25]$ An *elementary symmetric function* is defined by the formula

$$a_m = \sum_{1 \le j_1 < \cdots < j_m \le n} x_{j_1} \dots x_{j_m}.$$

(This is the same as $h_m$ of Eq. $(33)$, except that equal subscripts are not allowed.) Find the generating function for $a_m$, and express $a_m$ in terms of the $S_j$ in Eq. $(34)$. Write out the formulas for $a_1$, $a_2$, $a_3$, and $a_4$.

**► 11.** $[M25]$ Equation $(39)$ can also be used to express the $S$'s in terms of the $h$'s: We find $S_1 = h_1$, $S_2 = 2h_2 - h_1^2$, $S_3 = 3h_3 - 3h_1 h_2 + h_1^3$, etc. What is the coefficient of $h_1^{k_1} h_2^{k_2} \dots h_m^{k_m}$ in this representation of $S_m$, when $k_1 + 2k_2 + \cdots + m k_m = m$?

**► 12.** $[M20]$ Suppose we have a doubly subscripted sequence $a_{mn}$ for $m, n = 0, 1, \dots$; show how this double sequence can be represented by a *single* generating function of two variables, and determine the generating function for the sequence $a_{mn} = \binom{n}{m}$.

**13.** $[HM22]$ The *Laplace transform* of a function $f(x)$ is the function

$$\mathbf{L}f(s) = \int_0^\infty e^{-st} f(t) \, dt.$$

Given that $a_0, a_1, a_2, \dots$ is an infinite sequence having a convergent generating function, let $f(x)$ be the step function $\sum_k a_k [0 \le k \le x]$. Express the Laplace transform of $f(x)$ in terms of the generating function $G$ for this sequence.

**14.** $[HM21]$ Prove Eq. $(13)$.

<!-- [Vol. 1 | Book Page 95 | PDF Page 111] -->

**15.** $[M28]$ By considering $H(w) = \sum_{n \ge 0} G_n(z) w^n$, find a closed form for the generating function

$$G_n(z) = \sum_{k=0}^n \binom{n - k}{k} z^k = \sum_{k=0}^n \binom{2k - n - 1}{k} (-z)^k.$$

**16.** $[M22]$ Give a simple formula for the generating function $G_{nr}(z) = \sum_k a_{nkr} z^k$, where $a_{nkr}$ is the number of ways to choose $k$ out of $n$ objects, subject to the condition that each object may be chosen at most $r$ times. (If $r = 1$, we have $\binom{n}{k}$ ways, and if $r \ge k$, we have the number of combinations with repetitions as in exercise 1.2.6–60.)

**17.** $[M25]$ What are the coefficients of $1/(1 - z)^w$ if this function is expanded into a *double* power series in terms of both $z$ and $w$?

**► 18.** $[M25]$ Given positive integers $n$ and $r$, find a simple formula for the value of the following sums: (a) $\sum_{1 \le k_1 < k_2 < \cdots < k_r \le n} k_1 k_2 \dots k_r$; (b) $\sum_{1 \le k_1 \le k_2 \le \cdots \le k_r \le n} k_1 k_2 \dots k_r$. (For example, when $n = 3$ and $r = 2$ the sums are, respectively, $1 \cdot 2 + 1 \cdot 3 + 2 \cdot 3$ and $1 \cdot 1 + 1 \cdot 2 + 1 \cdot 3 + 2 \cdot 2 + 2 \cdot 3 + 3 \cdot 3$.)

**19.** $[HM32]$ (C. F. Gauss, 1812.) The sums of the following infinite series are well known:

$$\begin{gathered}
1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots = \ln 2; \qquad 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots = \frac{\pi}{4}; \\
1 - \frac{1}{4} + \frac{1}{7} - \frac{1}{10} + \cdots = \frac{\pi\sqrt{3}}{9} + \frac{1}{3}\ln 2.
\end{gathered}$$

Using the definition

$$H_x = \sum_{n \ge 1} \biggl( \frac{1}{n} - \frac{1}{n + x} \biggr)$$

found in the answer to exercise 1.2.7–24, these series may be written respectively as

$$1 - \frac{1}{2} H_{1/2}; \qquad \frac{2}{3} - \frac{1}{4} H_{1/4} + \frac{1}{4} H_{3/4}; \qquad \frac{3}{4} - \frac{1}{6} H_{1/6} + \frac{1}{6} H_{2/3}.$$

Prove that, in general, $H_{p/q}$ has the value

$$\frac{q}{p} - \frac{\pi}{2} \cot \frac{p}{q}\pi - \ln 2q + 2 \sum_{0 < k < q/2} \cos \frac{2pk}{q}\pi \cdot \ln \sin \frac{k}{q}\pi,$$

when $p$ and $q$ are integers with $0 < p < q$. [*Hint:* By Abel's limit theorem the sum is

$$\lim_{x \to 1-} \sum_{n \ge 1} \biggl( \frac{1}{n} - \frac{1}{n + p/q} \biggr) x^{p+nq}.$$

Use Eq. $(13)$ to express this power series in such a way that the limit can be evaluated.]

**20.** $[M21]$ For what coefficients $c_{mk}$ is $\sum_{n \ge 0} n^m z^n = \sum_{k=0}^m c_{mk} z^k / (1 - z)^{k+1}$?

**21.** $[HM30]$ Set up the generating function for the sequence $\langle n! \rangle$ and study properties of this function.

**22.** $[M21]$ Find a generating function $G(z)$ for which

$$[z^n]\, G(z) = \sum_{k_0 + 2k_1 + 4k_2 + 8k_3 + \cdots = n} \binom{r}{k_0} \binom{r}{k_1} \binom{r}{k_2} \binom{r}{k_3} \dots.$$

<!-- [Vol. 1 | Book Page 96 | PDF Page 112] -->

**23.** $[M33]$ (L. Carlitz.) (a) Prove that for all integers $m \ge 1$ there are polynomials $f_m(z_1, \dots, z_m)$ and $g_m(z_1, \dots, z_m)$ such that the formula

$$\begin{aligned}
\sum_{k_1, \dots, k_m \ge 0} \binom{r}{n - k_1} \binom{k_1}{n - k_2} \dots \binom{k_{m-1}}{n - k_m} z_1^{k_1} \dots z_m^{k_m} \\
= f_m(z_1, \dots, z_m)^{n-r} g_m(z_1, \dots, z_m)^r
\end{aligned}$$

is an identity for all integers $n \ge r \ge 0$.

(b) Generalizing exercise 15, find a closed form for the sum

$$S_n(z_1, \dots, z_m) = \sum_{k_1, \dots, k_m \ge 0} \binom{k_1}{n - k_2} \binom{k_2}{n - k_3} \dots \binom{k_m}{n - k_1} z_1^{k_1} \dots z_m^{k_m}$$

in terms of the functions $f_m$ and $g_m$ in part (a).

(c) Find a simple expression for $S_n(z_1, \dots, z_m)$ when $z_1 = \cdots = z_m = z$.

**24.** $[M22]$ Prove that, if $G(z)$ is any generating function, we have

$$\sum_k \binom{m}{k} [z^{n-k}]\, G(z)^k = [z^n]\, \bigl(1 + zG(z)\bigr)^m.$$

Evaluate both sides of this identity when $G(z)$ is (a) $1/(1 - z)$; (b) $(e^z - 1)/z$.

**► 25.** $[M23]$ Evaluate the sum $\sum_k \binom{n}{k} \binom{2n-2k}{n-k} (-2)^k$ by simplifying the equivalent formula $\sum_k [w^k]\,(1 - 2w)^n [z^{n-k}]\,(1 + z)^{2n-2k}$.

**26.** $[M40]$ Explore a generalization of the notation $(31)$ according to which we might write, for example, $[z^2 - 2z^5]\, G(z) = a_2 - 2a_5$ when $G(z)$ is given by $(1)$.
