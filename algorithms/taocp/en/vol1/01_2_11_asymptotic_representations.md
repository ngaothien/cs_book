<!-- [Vol. 1 | Book Page 107 | PDF Page 123] -->

### \*1.2.11. Asymptotic Representations

We often want to know a quantity approximately, instead of exactly, in order to compare it to another. For example, Stirling's approximation to $n!$ is a useful representation of this type, when $n$ is large, and we have also made use of the fact that $H_n \approx \ln n + \gamma$. The derivations of such *asymptotic formulas* generally involve higher mathematics, although in the following subsections we will use nothing more than elementary calculus to get the results we need.

---

#### \*1.2.11.1. The $O$-notation.

Paul Bachmann introduced a very convenient notation for approximations in his book *Analytische Zahlentheorie* (1894). It is the $O$-notation, which allows us to replace the "$\approx$" sign by "$=$" and to quantify the degree of accuracy; for example,

$$H_n = \ln n + \gamma + O\left(\frac{1}{n}\right). \tag{1}$$

(Read, "$H$ sub $n$ equals the natural log of $n$ plus Oiler's constant plus big-oh of one over $n$.")

In general, the notation $O\bigl(f(n)\bigr)$ may be used whenever $f(n)$ is a function of the positive integer $n$; it stands for a *quantity that is not explicitly known*, except that its magnitude isn't too large. Every appearance of $O\bigl(f(n)\bigr)$ means precisely this: There are positive constants $M$ and $n_0$ such that the number $x_n$ represented by $O\bigl(f(n)\bigr)$ satisfies the condition $|x_n| \le M|f(n)|$, for all integers $n \ge n_0$. We do not say *what* the constants $M$ and $n_0$ are, and indeed those constants are usually different for each appearance of $O$.

For example, Eq. $(1)$ means that $|H_n - \ln n - \gamma| \le M/n$ when $n \ge n_0$. Although the constants $M$ and $n_0$ are not stated, we can be sure that the quantity $O(1/n)$ will be arbitrarily small if $n$ is large enough.

Let's look at some more examples. We know that

$$1^2 + 2^2 + \dots + n^2 = \frac{1}{3}n\left(n + \frac{1}{2}\right)(n + 1) = \frac{1}{3}n^3 + \frac{1}{2}n^2 + \frac{1}{6}n;$$

so it follows that

$$\begin{aligned}
1^2 + 2^2 + \dots + n^2 &= O(n^4), \tag{2} \\
1^2 + 2^2 + \dots + n^2 &= O(n^3), \tag{3} \\
1^2 + 2^2 + \dots + n^2 &= \frac{1}{3}n^3 + O(n^2). \tag{4}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 108 | PDF Page 124] -->

Equation $(2)$ is rather crude, but not incorrect; Eq. $(3)$ is a stronger statement; and Eq. $(4)$ is stronger yet. To justify these equations we shall prove that *if $P(n) = a_0 + a_1 n + \dots + a_m n^m$ is any polynomial of degree $m$ or less, $P(n) = O(n^m)$*. This follows because

$$\begin{aligned}
|P(n)| \le |a_0| + |a_1|n + \dots + |a_m|n^m &= \bigl(|a_0|/n^m + |a_1|/n^{m-1} + \dots + |a_m|\bigr)n^m \\
&\le \bigl(|a_0| + |a_1| + \dots + |a_m|\bigr)n^m,
\end{aligned}$$

when $n \ge 1$. So we may take $M = |a_0| + |a_1| + \dots + |a_m|$ and $n_0 = 1$. Or we could take, say, $M = |a_0|/2^m + |a_1|/2^{m-1} + \dots + |a_m|$ and $n_0 = 2$.

The $O$-notation is a big help in approximation work, since it describes briefly a concept that occurs often and it suppresses detailed information that is usually irrelevant. Furthermore, it can be manipulated algebraically in familiar ways, although certain important differences need to be kept in mind. The most important consideration is the idea of *one-way equalities*: We write $\frac{1}{2}n^2 + n = O(n^2)$, but we *never* write $O(n^2) = \frac{1}{2}n^2 + n$. (Or else, since $\frac{1}{4}n^2 = O(n^2)$, we might come up with the absurd relation $\frac{1}{4}n^2 = \frac{1}{2}n^2 + n$.) We always use the convention that *the right-hand side of an equation does not give more information than the left-hand side*; the right-hand side is a "crudification" of the left.

This convention about the use of "$=$" may be stated more precisely as follows: Formulas that involve the $O\bigl(f(n)\bigr)$-notation may be regarded as sets of functions of $n$. The symbol $O\bigl(f(n)\bigr)$ stands for the set of all functions $g$ of integers such that there exist constants $M$ and $n_0$ with $|g(n)| \le M|f(n)|$ for all integers $n \ge n_0$. If $S$ and $T$ are sets of functions, then $S + T$ denotes the set $\{g + h \mid g \in S \text{ and } h \in T\}$; we define $S + c$, $S - T$, $S \cdot T$, $\log S$, etc., in a similar way. If $\alpha(n)$ and $\beta(n)$ are formulas that involve the $O$-notation, then the notation $\alpha(n) = \beta(n)$ means that the set of functions denoted by $\alpha(n)$ is *contained in* the set denoted by $\beta(n)$.

Consequently we may perform most of the operations we are accustomed to doing with the "$=$" sign: If $\alpha(n) = \beta(n)$ and $\beta(n) = \gamma(n)$, then $\alpha(n) = \gamma(n)$. Also, if $\alpha(n) = \beta(n)$ and if $\delta(n)$ is a formula resulting from the substitution of $\beta(n)$ for some occurrence of $\alpha(n)$ in a formula $\gamma(n)$, then $\gamma(n) = \delta(n)$. These two statements imply, for example, that if $g(x_1, x_2, \dots, x_m)$ is any real function whatever, and if $\alpha_k(n) = \beta_k(n)$ for $1 \le k \le m$, then $g\bigl(\alpha_1(n), \alpha_2(n), \dots, \alpha_m(n)\bigr) = g\bigl(\beta_1(n), \beta_2(n), \dots, \beta_m(n)\bigr)$.

Here are some of the simple operations we can do with the $O$-notation:

$$\begin{aligned}
f(n) &= O\bigl(f(n)\bigr), \tag{5} \\
c \cdot O\bigl(f(n)\bigr) &= O\bigl(f(n)\bigr), \qquad\text{if } c \text{ is a constant,} \tag{6} \\
O\bigl(f(n)\bigr) + O\bigl(f(n)\bigr) &= O\bigl(f(n)\bigr), \tag{7} \\
O\bigl(O\bigl(f(n)\bigr)\bigr) &= O\bigl(f(n)\bigr), \tag{8} \\
O\bigl(f(n)\bigr)O\bigl(g(n)\bigr) &= O\bigl(f(n)g(n)\bigr), \tag{9} \\
O\bigl(f(n)g(n)\bigr) &= f(n)O\bigl(g(n)\bigr). \tag{10}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 109 | PDF Page 125] -->

The $O$-notation is also frequently used with functions of a complex variable $z$, in the neighborhood of $z = 0$. We write $O\bigl(f(z)\bigr)$ to stand for any quantity $g(z)$ such that $|g(z)| \le M|f(z)|$ whenever $|z| < r$. (As before, $M$ and $r$ are unspecified constants, although we could specify them if we wanted to.) The context of $O$-notation should always identify the variable that is involved and the range of that variable. When the variable is called $n$, we implicitly assume that $O\bigl(f(n)\bigr)$ refers to functions of a large integer $n$; when the variable is called $z$, we implicitly assume that $O\bigl(f(z)\bigr)$ refers to functions of a small complex number $z$.

Suppose that $g(z)$ is a function given by an infinite power series

$$g(z) = \sum_{k \ge 0} a_k z^k$$

that converges for $z = z_0$. Then the sum of absolute values $\sum_{k \ge 0} |a_k z^k|$ also converges whenever $|z| < |z_0|$. If $z_0 \ne 0$, we can therefore always write

$$g(z) = a_0 + a_1 z + \dots + a_m z^m + O(z^{m+1}). \tag{11}$$

For we have $g(z) = a_0 + a_1 z + \dots + a_m z^m + z^{m+1}(a_{m+1} + a_{m+2}z + \dots)$; we need only show that the parenthesized quantity is bounded when $|z| \le r$, for some positive $r$, and it is easy to see that $|a_{m+1}| + |a_{m+2}|r + |a_{m+3}|r^2 + \dots$ is an upper bound whenever $|z| \le r < |z_0|$.

For example, the generating functions listed in Section 1.2.9 give us many important asymptotic formulas valid when $z$ is sufficiently small, including

$$\begin{aligned}
e^z &= 1 + z + \frac{1}{2!}z^2 + \dots + \frac{1}{m!}z^m + O(z^{m+1}), \tag{12} \\
\ln(1 + z) &= z - \frac{1}{2}z^2 + \dots + \frac{(-1)^{m+1}}{m}z^m + O(z^{m+1}), \tag{13} \\
(1 + z)^\alpha &= 1 + \alpha z + \binom{\alpha}{2}z^2 + \dots + \binom{\alpha}{m}z^m + O(z^{m+1}), \tag{14} \\
\frac{1}{1 - z}\ln\frac{1}{1 - z} &= z + H_2 z^2 + \dots + H_m z^m + O(z^{m+1}), \tag{15}
\end{aligned}$$

for all nonnegative integers $m$. It is important to note that the hidden constants $M$ and $r$ implied by any particular $O$ are related to each other. For example, the function $e^z$ is obviously $O(1)$ when $|z| \le r$, for any fixed $r$, since $|e^z| \le e^{|z|}$; but there is no constant $M$ such that $|e^z| \le M$ for all value of $z$. Therefore we need to use larger and larger bounds $M$ as the range $r$ increases.

Sometimes an asymptotic series is correct although it does not correspond to a convergent infinite series. For example, the basic formulas that express factorial powers in terms of ordinary powers,

$$\begin{aligned}
n^{\overline{r}} &= \sum_{k=0}^m \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k} + O(n^{r-m-1}), \tag{16} \\
n^{\underline{r}} &= \sum_{k=0}^m (-1)^k \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k} + O(n^{r-m-1}), \tag{17}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 110 | PDF Page 126] -->

are asymptotically valid for any real $r$ and any fixed integer $m \ge 0$, yet the sum

$$\sum_{k=0}^\infty \left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] n^{1/2 - k}$$

diverges for all $n$. (See exercise 12.) Of course, when $r$ is a nonnegative integer, $n^{\overline{r}}$ and $n^{\underline{r}}$ are simply polynomials of degree $r$, and $(17)$ is essentially the same as 1.2.6–$(44)$. When $r$ is a negative integer and $|n| > |r|$, the infinite sum $\sum_{k=0}^\infty \left[\begin{matrix} r \\ r - k \end{matrix}\right] n^{r-k}$ does converge to $n^{\overline{r}} = 1/(n - 1)^{\underline{-r}}$; this sum can also be written in the more natural form $\sum_{k=0}^\infty \left\{\begin{matrix} k - r \\ -r \end{matrix}\right\} n^{r-k}$, using Eq. 1.2.6–$(58)$.

Let us give one simple example of the concepts we have introduced so far. Consider the quantity $\sqrt[n]{n}$; as $n$ gets large, the operation of taking an $n$th root tends to decrease the value, but it is not immediately obvious whether $\sqrt[n]{n}$ decreases or increases. It turns out that $\sqrt[n]{n}$ decreases to unity. Let us consider the slightly more complicated quantity $n(\sqrt[n]{n} - 1)$. Now $(\sqrt[n]{n} - 1)$ gets smaller as $n$ gets bigger; what happens to $n(\sqrt[n]{n} - 1)$?

This problem is easily solved by applying the formulas above. We have

$$\sqrt[n]{n} = e^{\ln n / n} = 1 + (\ln n / n) + O\bigl((\ln n / n)^2\bigr), \tag{18}$$

because $\ln n / n \to 0$ as $n \to \infty$; see exercises 8 and 11. This equation proves our previous contention that $\sqrt[n]{n} \to 1$. Furthermore, it tells us that

$$n(\sqrt[n]{n} - 1) = n\bigl(\ln n / n + O\bigl((\ln n / n)^2\bigr)\bigr) = \ln n + O\bigl((\ln n)^2 / n\bigr). \tag{19}$$

In other words, $n(\sqrt[n]{n} - 1)$ is approximately equal to $\ln n$; the difference is $O\bigl((\ln n)^2 / n\bigr)$, which approaches zero as $n$ approaches infinity.

People often abuse $O$-notation by assuming that it gives an exact order of growth; they use it as if it specifies a lower bound as well as an upper bound. For example, an algorithm to sort $n$ numbers might be called inefficient "because its running time is $O(n^2)$." But a running time of $O(n^2)$ does not necessarily imply that the running time is not also $O(n)$. There's another notation, Big Omega, for lower bounds: The statement

$$g(n) = \Omega\bigl(f(n)\bigr) \tag{20}$$

means that there are positive constants $L$ and $n_0$ such that

$$|g(n)| \ge L|f(n)| \quad\text{for all } n \ge n_0.$$

Using this notation we can correctly conclude that a sorting algorithm whose running time is $\Omega(n^2)$ will not be as efficient as one whose running time is $O(n\log n)$, if $n$ is large enough. However, without knowing the constant factors implied by $O$ and $\Omega$, we cannot say anything about how large $n$ must be before the $O(n\log n)$ method will begin to win.

Finally, if we want to state an exact order of growth without being precise about constant factors, we can use Big Theta notation:

$$g(n) = \Theta\bigl(f(n)\bigr) \qquad\Longleftrightarrow\qquad g(n) = O\bigl(f(n)\bigr) \text{ and } g(n) = \Omega\bigl(f(n)\bigr). \tag{21}$$

<!-- [Vol. 1 | Book Page 111 | PDF Page 127] -->

##### EXERCISES

**1.** $[HM01]$ What is $\lim_{n \to \infty} O(n^{-1/3})$?

**► 2.** $[M10]$ Mr. B. C. Dull obtained astonishing results by using the "self-evident" formula $O\bigl(f(n)\bigr) - O\bigl(f(n)\bigr) = 0$. What was his mistake, and what should the right-hand side of his formula have been?

**3.** $[M15]$ Multiply $\bigl(\ln n + \gamma + O(1/n)\bigr)$ by $\bigl(n + O(\sqrt{n})\bigr)$, and express your answer in $O$-notation.

**► 4.** $[M15]$ Give an asymptotic expansion of $n(\sqrt[n]{a} - 1)$, if $a > 0$, to terms $O(1/n^3)$.

**5.** $[M20]$ Prove or disprove: $O\bigl(f(n) + g(n)\bigr) = f(n) + O\bigl(g(n)\bigr)$, if $f(n)$ and $g(n)$ are positive for all $n$. (Compare with $(10)$.)

**► 6.** $[M20]$ What is wrong with the following argument? "Since $n = O(n)$, and $2n = O(n)$, $\dots$, we have

$$\sum_{k=1}^n kn = \sum_{k=1}^n O(n) = O(n^2).\text{"}$$

**7.** $[HM15]$ Prove that if $m$ is any integer, there is no $M$ such that $e^x \le Mx^m$ for arbitrarily large values of $x$.

**8.** $[HM20]$ Prove that as $n \to \infty$, $(\ln n)^m / n \to 0$.

**9.** $[HM20]$ Show that $e^{O(z^m)} = 1 + O(z^m)$, for all fixed $m \ge 0$.

**10.** $[HM22]$ Make a statement similar to that in exercise 9 about $\ln\bigl(1 + O(z^m)\bigr)$.

**► 11.** $[M11]$ Explain why Eq. $(18)$ is true.

**12.** $[HM25]$ Prove that $\left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] n^{-k}$ does not approach zero as $k \to \infty$ for any integer $n$, using the fact that $\left[\begin{matrix} 1/2 \\ 1/2 - k \end{matrix}\right] = \bigl(-\frac{1}{2}\bigr)^{\underline{k}} [z^k]\,\bigl(ze^z / (e^z - 1)\bigr)^{1/2}$.

**► 13.** $[M10]$ Prove or disprove: $g(n) = \Omega\bigl(f(n)\bigr)$ if and only if $f(n) = O\bigl(g(n)\bigr)$.

---

#### \*1.2.11.2. Euler's summation formula.

One of the most useful ways to obtain good approximations to a sum is an approach due to Leonhard Euler. His method approximates a finite sum by an integral, and gives us a means to get better and better approximations in many cases. [*Commentarii Academiæ Scientiarum Petropolitanæ* **6** (1732), 68–97.]

![Fig. 12. Comparing a sum with an integral.](../../assets/vol1/fig_01_12_sum_and_integral.png)

Figure 12 shows a comparison of $\int_1^n f(x)\,dx$ and $\sum_{k=1}^{n-1} f(k)$, when $n = 7$. Euler's strategy leads to a useful formula for the difference between these two quantities, assuming that $f(x)$ is a differentiable function.

<!-- [Vol. 1 | Book Page 112 | PDF Page 128] -->

For convenience we shall use the notation

$$\{x\} = x \bmod 1 = x - \lfloor x \rfloor. \tag{1}$$

Our derivation starts with the following identity:

$$\begin{aligned}
\int_k^{k+1} \left(\{x\} - \tfrac{1}{2}\right) f'(x)\,dx &= \left.\left(x - k - \tfrac{1}{2}\right) f(x)\right|_k^{k+1} - \int_k^{k+1} f(x)\,dx \\
&= \tfrac{1}{2}\bigl(f(k + 1) + f(k)\bigr) - \int_k^{k+1} f(x)\,dx.
\end{aligned} \tag{2}$$

(This follows from integration by parts.) Adding both sides of this equation for $1 \le k < n$, we find that

$$\int_1^n \left(\{x\} - \tfrac{1}{2}\right) f'(x)\,dx = \sum_{1 \le k < n} f(k) + \tfrac{1}{2}\bigl(f(n) - f(1)\bigr) - \int_1^n f(x)\,dx;$$

that is,

$$\sum_{1 \le k < n} f(k) = \int_1^n f(x)\,dx - \tfrac{1}{2}\bigl(f(n) - f(1)\bigr) + \int_1^n B_1(\{x\}) f'(x)\,dx, \tag{3}$$

where $B_1(x)$ is the polynomial $x - \frac{1}{2}$. This is the desired connection between the sum and the integral.

The approximation can be carried further if we continue to integrate by parts. Before doing this, however, we shall discuss the *Bernoulli numbers*, which are the coefficients in the following infinite series:

$$\frac{z}{e^z - 1} = B_0 + B_1 z + \frac{B_2 z^2}{2!} + \dots = \sum_{k \ge 0} \frac{B_k z^k}{k!}. \tag{4}$$

The coefficients of this series, which occur in a wide variety of problems, were introduced by Jacques Bernoulli in his *Ars Conjectandi*, published posthumously in 1713. Curiously, they were also discovered at about the same time by Takakazu Seki in Japan — and first published in 1712, shortly after *his* death. [See *Takakazu Seki's Collected Works* (Osaka: 1974), 39–42.]

We have

$$B_0 = 1, \quad B_1 = -\tfrac{1}{2}, \quad B_2 = \tfrac{1}{6}, \quad B_3 = 0, \quad B_4 = -\tfrac{1}{30}; \tag{5}$$

further values appear in Appendix A. Since

$$\frac{z}{e^z - 1} + \frac{z}{2} = \frac{z}{2}\frac{e^z + 1}{e^z - 1} = -\frac{z}{2}\frac{e^{-z} + 1}{e^{-z} - 1}$$

is an even function, we see that

$$B_3 = B_5 = B_7 = B_9 = \dots = 0. \tag{6}$$

<!-- [Vol. 1 | Book Page 113 | PDF Page 129] -->

If we multiply both sides of the defining equation $(4)$ by $e^z - 1$, and equate coefficients of equal powers of $z$, we obtain the formula

$$\sum_k \binom{n}{k} B_k = B_n + \delta_{n1}. \tag{7}$$

(See exercise 1.) We now define the *Bernoulli polynomial*

$$B_m(x) = \sum_k \binom{m}{k} B_k x^{m-k}. \tag{8}$$

If $m = 1$, then $B_1(x) = B_0 x + B_1 = x - \frac{1}{2}$, corresponding to the polynomial used above in Eq. $(3)$. If $m > 1$, we have $B_m(1) = B_m = B_m(0)$, by $(7)$; in other words, $B_m(\{x\})$ has no discontinuities at integer points $x$.

The relevance of Bernoulli polynomials and Bernoulli numbers to our problem will soon be clear. We find by differentiating Eq. $(8)$ that

$$\begin{aligned}
B'_m(x) &= \sum_k \binom{m}{k} (m - k) B_k x^{m-k-1} \\
&= m \sum_k \binom{m - 1}{k} B_k x^{m-1-k} \\
&= m B_{m-1}(x),
\end{aligned} \tag{9}$$

and therefore when $m \ge 1$, we can integrate by parts as follows:

$$\begin{aligned}
\frac{1}{m!} \int_1^n B_m(\{x\}) f^{(m)}(x)\,dx &= \frac{1}{(m + 1)!}\bigl(B_{m+1}(1) f^{(m)}(n) - B_{m+1}(0) f^{(m)}(1)\bigr) \\
&\qquad - \frac{1}{(m + 1)!} \int_1^n B_{m+1}(\{x\}) f^{(m+1)}(x)\,dx.
\end{aligned}$$

From this result we can continue to improve the approximation, Eq. $(3)$, and we obtain Euler's general formula:

$$\begin{aligned}
\sum_{1 \le k < n} f(k) &= \int_1^n f(x)\,dx - \frac{1}{2}\bigl(f(n) - f(1)\bigr) + \frac{B_2}{2!}\bigl(f'(n) - f'(1)\bigr) + \dots \\
&\qquad + \frac{(-1)^m B_m}{m!}\bigl(f^{(m-1)}(n) - f^{(m-1)}(1)\bigr) + R_{mn} \\
&= \int_1^n f(x)\,dx + \sum_{k=1}^m \frac{B_k}{k!}\bigl(f^{(k-1)}(n) - f^{(k-1)}(1)\bigr) + R_{mn},
\end{aligned} \tag{10}$$

using $(6)$, where

$$R_{mn} = \frac{(-1)^{m+1}}{m!} \int_1^n B_m(\{x\}) f^{(m)}(x)\,dx. \tag{11}$$

The remainder $R_{mn}$ will be small when $B_m(\{x\}) f^{(m)}(x) / m!$ is very small, and in fact, one can show that

$$\left|\frac{B_m(\{x\})}{m!}\right| \le \frac{|B_m|}{m!} < \frac{4}{(2\pi)^m} \tag{12}$$

<!-- [Vol. 1 | Book Page 114 | PDF Page 130] -->

when $m$ is even. [See *CMath*, §9.5.] On the other hand, it usually turns out that the magnitude of $f^{(m)}(x)$ gets large as $m$ increases, so there is a "best" value of $m$ at which $|R_{mn}|$ has its least value when $n$ is given.

It is known that, when $m$ is even, there is a number $\theta$ such that

$$R_{mn} = \theta \frac{B_{m+2}}{(m + 2)!}\bigl(f^{(m+1)}(n) - f^{(m+1)}(1)\bigr), \qquad 0 < \theta < 1, \tag{13}$$

*provided that* $f^{(m+2)}(x) f^{(m+4)}(x) > 0$ for $1 < x < n$. So in these circumstances the remainder has the same sign as, and is less than, the first discarded term. A simpler version of this result is proved in exercise 3.

Let us now apply Euler's formula to some important examples. First, we set $f(x) = 1/x$. The derivatives are $f^{(m)} = (-1)^m m! / x^{m+1}$, so we have, by Eq. $(10)$,

$$H_{n-1} = \ln n + \sum_{k=1}^m \frac{B_k}{k} (-1)^{k-1}\left(\frac{1}{n^k} - 1\right) + R_{mn}. \tag{14}$$

Now we find

$$\gamma = \lim_{n \to \infty} (H_{n-1} - \ln n) = \sum_{k=1}^m \frac{B_k}{k} (-1)^k + \lim_{n \to \infty} R_{mn}. \tag{15}$$

The fact that $\lim_{n \to \infty} R_{mn} = \pm \int_1^\infty B_m(\{x\})\,dx / x^{m+1}$ exists proves that the constant $\gamma$ does in fact exist. We can therefore put Eqs. $(14)$ and $(15)$ together, to deduce a general approximation for the harmonic numbers:

$$\begin{aligned}
H_{n-1} &= \ln n + \gamma + \sum_{k=1}^m \frac{(-1)^{k-1} B_k}{kn^k} + \int_n^\infty \frac{B_m(\{x\})\,dx}{x^{m+1}} \\
&= \ln n + \gamma + \sum_{k=1}^{m-1} \frac{(-1)^{k-1} B_k}{kn^k} + O\left(\frac{1}{n^m}\right).
\end{aligned}$$

Replacing $m$ by $m + 1$ yields

$$H_{n-1} = \ln n + \gamma + \sum_{k=1}^m \frac{(-1)^{k-1} B_k}{kn^k} + O\left(\frac{1}{n^{m+1}}\right). \tag{16}$$

Furthermore, by Eq. $(13)$ we see that the error is less than the first term discarded. As a particular case we have (adding $1/n$ to both sides)

$$H_n = \ln n + \gamma + \frac{1}{2n} - \frac{1}{12n^2} + \frac{1}{120n^4} - \epsilon, \qquad 0 < \epsilon < \frac{B_6}{6n^6} = \frac{1}{252n^6}.$$

This is Eq. 1.2.7–$(3)$. The Bernoulli numbers $B_k$ for large $k$ get very large (approximately $(-1)^{1+k/2} 2\bigl(k! / (2\pi)^k\bigr)$ when $k$ is even), so Eq. $(16)$ cannot be extended to a convergent infinite series for any fixed value of $n$.

<!-- [Vol. 1 | Book Page 115 | PDF Page 131] -->

The same technique can be applied to deduce Stirling's approximation. This time we set $f(x) = \ln x$, and Eq. $(10)$ yields

$$\ln(n - 1)! = n\ln n - n + 1 - \tfrac{1}{2}\ln n + \sum_{1 < k \le m} \frac{B_k (-1)^k}{k(k - 1)}\left(\frac{1}{n^{k-1}} - 1\right) + R_{mn}. \tag{17}$$

Proceeding as above, we find that the limit

$$\lim_{n \to \infty}\left(\ln n! - n\ln n + n - \tfrac{1}{2}\ln n\right) = 1 + \sum_{1 < k \le m} \frac{B_k (-1)^{k+1}}{k(k - 1)} + \lim_{n \to \infty} R_{mn}$$

exists; let it be called $\sigma$ ("Stirling's constant") temporarily. We get Stirling's result

$$\ln n! = \left(n + \tfrac{1}{2}\right)\ln n - n + \sigma + \sum_{1 < k \le m} \frac{B_k (-1)^k}{k(k - 1)n^{k-1}} + O\left(\frac{1}{n^m}\right). \tag{18}$$

In particular, let $m = 5$; we have

$$\ln n! = \left(n + \tfrac{1}{2}\right)\ln n - n + \sigma + \frac{1}{12n} - \frac{1}{360n^3} + O\left(\frac{1}{n^5}\right).$$

Now we can take the exponential of both sides:

$$n! = e^\sigma \sqrt{n}\left(\frac{n}{e}\right)^n \exp\left(\frac{1}{12n} - \frac{1}{360n^3} + O\left(\frac{1}{n^5}\right)\right).$$

Using the fact that $e^\sigma = \sqrt{2\pi}$ (see exercise 5), and expanding the exponential, we get our final result:

$$n! = \sqrt{2\pi n}\left(\frac{n}{e}\right)^n \left(1 + \frac{1}{12n} + \frac{1}{288n^2} - \frac{139}{51840n^3} - \frac{571}{2488320n^4} + O\left(\frac{1}{n^5}\right)\right). \tag{19}$$

##### EXERCISES

**1.** $[M18]$ Prove Eq. $(7)$.

**2.** $[HM20]$ Note that Eq. $(9)$ follows from Eq. $(8)$ for *any* sequence $B_n$, not only for the sequence defined by Eq. $(4)$. Explain why the latter sequence is necessary for the validity of Eq. $(10)$.

**3.** $[HM20]$ Let $C_{mn} = \bigl((-1)^m B_m / m!\bigr)\bigl(f^{(m-1)}(n) - f^{(m-1)}(1)\bigr)$ be the $m$th correction term in Euler's summation formula. Assuming that $f^{(m)}(x)$ has a constant sign for $1 \le x \le n$, prove that $|R_{mn}| \le |C_{mn}|$ when $m = 2k > 0$; in other words, show that the remainder is not larger in absolute value than the last term computed.

**► 4.** $[HM20]$ (*Sums of powers.*) When $f(x) = x^m$, the high-order derivatives of $f$ are all zero, so Euler's summation formula gives an *exact* value for the sum

$$S_m(n) = \sum_{0 \le k < n} k^m$$

in terms of Bernoulli numbers. (It was the study of $S_m(n)$ for $m = 1, 2, 3, \dots$ that led Bernoulli and Seki to discover those numbers in the first place.) Express $S_m(n)$ in terms of Bernoulli *polynomials*. Check your answer for $m = 0$, $1$, and $2$. (Note that the desired sum is performed for $0 \le k < n$ instead of $1 \le k < n$; Euler's summation formula may be applied with $0$ replacing $1$ throughout.)

<!-- [Vol. 1 | Book Page 116 | PDF Page 132] -->

**5.** $[HM30]$ Given that

$$n! = \kappa\sqrt{n}\left(\frac{n}{e}\right)^n \left(1 + O\left(\frac{1}{n}\right)\right),$$

show that $\kappa = \sqrt{2\pi}$ by using Wallis's product (exercise 1.2.5–18). [*Hint:* Consider $\binom{2n}{n}$ for large values of $n$.]

**► 6.** $[HM30]$ Show that Stirling's approximation holds for noninteger $n$ as well:

$$\Gamma(x + 1) = \sqrt{2\pi x}\left(\frac{x}{e}\right)^x \left(1 + O\left(\frac{1}{x}\right)\right), \qquad x \ge a > 0.$$

[*Hint:* Let $f(x) = \ln(x + c)$ in Euler's summation formula, and apply the definition of $\Gamma(x)$ given in Section 1.2.5.]

**► 7.** $[HM32]$ What is the approximate value of $1^1 2^2 3^3 \dots n^n$?

**8.** $[M23]$ Find the asymptotic value of $\ln(an^2 + bn)!$ with absolute error $O(n^{-2})$. Use it to compute the asymptotic value of $\binom{cn^2}{n} / c^n \binom{n^2}{n}$ with relative error $O(n^{-2})$, when $c$ is a positive constant. Here *absolute error* $\epsilon$ means that $(\text{truth}) = (\text{approximation}) + \epsilon$; *relative error* $\epsilon$ means that $(\text{truth}) = (\text{approximation})(1 + \epsilon)$.

**► 9.** $[M25]$ Find the asymptotic value of $\binom{2n}{n}$ with a relative error of $O(n^{-3})$, in two ways: (a) via Stirling's approximation; (b) via exercise 1.2.6–47 and Eq. 1.2.11.1–$(16)$.

---

#### \*1.2.11.3. Some asymptotic calculations.

In this subsection we shall investigate the following three intriguing sums, in order to deduce their approximate values:

$$\begin{aligned}
P(n) &= 1 + \frac{n - 1}{n} + \frac{n - 2}{n}\frac{n - 2}{n - 1} + \dots = \sum_{k=0}^n \frac{(n - k)^k (n - k)!}{n!}, \tag{1} \\
Q(n) &= 1 + \frac{n - 1}{n} + \frac{n - 1}{n}\frac{n - 2}{n} + \dots = \sum_{k=1}^n \frac{n!}{(n - k)!\,n^k}, \tag{2} \\
R(n) &= 1 + \frac{n}{n + 1} + \frac{n}{n + 1}\frac{n}{n + 2} + \dots = \sum_{k \ge 0} \frac{n!\,n^k}{(n + k)!}. \tag{3}
\end{aligned}$$

These functions, which are similar in appearance yet intrinsically different, arise in several algorithms that we shall encounter later. Both $P(n)$ and $Q(n)$ are finite sums, while $R(n)$ is an infinite sum. It seems that when $n$ is large, all three sums will be nearly equal, although it is not obvious what the approximate value of *any* of them will be. Our quest for approximate values of these functions will lead us through a number of very instructive side results. (You may wish to stop reading temporarily and try your hand at studying these functions before going on to see how they are attacked here.)

First, we observe an important connection between $Q(n)$ and $R(n)$:

$$\begin{aligned}
Q(n) + R(n) &= \frac{n!}{n^n}\left(\left(1 + n + \dots + \frac{n^{n-1}}{(n - 1)!}\right) + \left(\frac{n^n}{n!} + \frac{n^{n+1}}{(n + 1)!} + \dots\right)\right) \\
&= \frac{n!\,e^n}{n^n}.
\end{aligned} \tag{4}$$

<!-- [Vol. 1 | Book Page 117 | PDF Page 133] -->

Stirling's formula tells us that $n!\,e^n / n^n$ is approximately $\sqrt{2\pi n}$, so we can guess that $Q(n)$ and $R(n)$ will each turn out to be roughly equal to $\sqrt{\pi n / 2}$.

To get any further we must consider the partial sums of the series for $e^n$. By using Taylor's formula with remainder,

$$f(x) = f(0) + f'(0)x + \dots + \frac{f^{(n)}(0)x^n}{n!} + \int_0^x \frac{t^n}{n!} f^{(n+1)}(x - t)\,dt, \tag{5}$$

we are soon led to an important function known as the *incomplete gamma function*:

$$\gamma(a, x) = \int_0^x e^{-t} t^{a-1}\,dt. \tag{6}$$

We shall assume that $a > 0$. By exercise 1.2.5–20, we have $\gamma(a, \infty) = \Gamma(a)$; this accounts for the name "incomplete gamma function." It has two useful series expansions in powers of $x$ (see exercises 2 and 3):

$$\begin{aligned}
\gamma(a, x) &= \frac{x^a}{a} - \frac{x^{a+1}}{a + 1} + \frac{x^{a+2}}{2!\,(a + 2)} - \dots &&= \sum_{k \ge 0} \frac{(-1)^k x^{k+a}}{k!\,(k + a)}, \tag{7} \\
e^x \gamma(a, x) &= \frac{x^a}{a} + \frac{x^{a+1}}{a(a + 1)} + \frac{x^{a+2}}{a(a + 1)(a + 2)} + \dots &&= \sum_{k \ge 0} \frac{x^{k+a}}{a(a + 1)\dots(a + k)}. \tag{8}
\end{aligned}$$

From the second formula we see the connection with $R(n)$:

$$R(n) = \frac{n!\,e^n}{n^n}\left(\frac{\gamma(n, n)}{(n - 1)!}\right). \tag{9}$$

This equation has purposely been written in a more complicated form than necessary, since $\gamma(n, n)$ is a fraction of $\gamma(n, \infty) = \Gamma(n) = (n - 1)!$, and $n!\,e^n / n^n$ is the quantity in $(4)$.

The problem boils down to getting good estimates of $\gamma(n, n) / (n - 1)!$. We shall now determine the approximate value of $\gamma(x + 1, x + y) / \Gamma(x + 1)$, when $y$ is fixed and $x$ is large. The methods to be used here are more important than the results, so the reader should study the following derivation carefully.

By definition, we have

$$\begin{aligned}
\frac{\gamma(x + 1, x + y)}{\Gamma(x + 1)} &= \frac{1}{\Gamma(x + 1)} \int_0^{x+y} e^{-t} t^x\,dt \\
&= 1 - \frac{1}{\Gamma(x + 1)} \int_x^\infty e^{-t} t^x\,dt + \frac{1}{\Gamma(x + 1)} \int_x^{x+y} e^{-t} t^x\,dt.
\end{aligned} \tag{10}$$

Let us set

$$\begin{aligned}
I_1 &= \int_x^\infty e^{-t} t^x\,dt, \\
I_2 &= \int_x^{x+y} e^{-t} t^x\,dt,
\end{aligned}$$

and consider each integral in turn.

<!-- [Vol. 1 | Book Page 118 | PDF Page 134] -->

*Estimate of $I_1$:* We convert $I_1$ to an integral from $0$ to infinity by substituting $t = x(1 + u)$; we further substitute $v = u - \ln(1 + u)$, $dv = \bigl(1 - 1/(1 + u)\bigr)\,du$, which is legitimate since $v$ is a monotone function of $u$:

$$I_1 = e^{-x} x^x \int_0^\infty x e^{-xu} (1 + u)^x\,du = e^{-x} x^x \int_0^\infty x e^{-xv} \left(1 + \frac{1}{u}\right) dv. \tag{11}$$

In the last integral we will replace $1 + 1/u$ by a power series in $v$. We have

$$v = \tfrac{1}{2}u^2 - \tfrac{1}{3}u^3 + \tfrac{1}{4}u^4 - \tfrac{1}{5}u^5 + \dots = (u^2/2)\bigl(1 - \tfrac{2}{3}u + \tfrac{1}{2}u^2 - \tfrac{2}{5}u^3 + \dots\bigr).$$

Setting $w = \sqrt{2v}$, we have therefore

$$w = u\bigl(1 - \tfrac{2}{3}u + \tfrac{1}{2}u^2 - \tfrac{2}{5}u^3 + \dots\bigr)^{1/2} = u - \tfrac{1}{3}u^2 + \tfrac{7}{36}u^3 - \tfrac{73}{540}u^4 + \tfrac{1331}{12960}u^5 + O(u^6).$$

(This expansion may be obtained by the binomial theorem; efficient methods for performing such transformations, and for doing the other power series manipulations needed below, are considered in Section 4.7.) We can now solve for $u$ as a power series in $w$:

$$\begin{aligned}
u &= w + \frac{1}{3}w^2 + \frac{1}{36}w^3 - \frac{1}{270}w^4 + \frac{1}{4320}w^5 + O(w^6); \\
1 + \frac{1}{u} &= 1 + \frac{1}{w} - \frac{1}{3} + \frac{1}{12}w - \frac{2}{135}w^2 + \frac{1}{864}w^3 + O(w^4) \\
&= \frac{1}{\sqrt{2}}v^{-1/2} + \frac{2}{3} + \frac{\sqrt{2}}{12}v^{1/2} - \frac{4}{135}v + \frac{\sqrt{2}}{432}v^{3/2} + O(v^2).
\end{aligned} \tag{12}$$

In all of these formulas, the $O$-notation refers to small values of the argument, that is, $|u| \le r$, $|v| \le r$, $|w| \le r$ for sufficiently small positive $r$. Is this good enough? The substitution of $1 + 1/u$ in terms of $v$ in Eq. $(11)$ is supposed to be valid for $0 \le v < \infty$, not only for $|v| \le r$. Fortunately, it turns out that the value of the integral from $0$ to $\infty$ depends almost entirely on the values of the integrand near zero. In fact, we have (see exercise 4)

$$\int_r^\infty x e^{-xv} \left(1 + \frac{1}{u}\right) dv = O(e^{-rx}) \tag{13}$$

for any fixed $r > 0$ and for large $x$. We are interested in an approximation up to terms $O(x^{-m})$, and since $O\bigl((1/e^r)^x\bigr)$ is much smaller than $O(x^{-m})$ for any positive $r$ and $m$, we need integrate only from $0$ to $r$, for any fixed positive $r$. We therefore take $r$ to be small enough so that all the power series manipulations done above are justified (see Eqs. 1.2.11.1–$(11)$ and 1.2.11.3–$(13)$).

Now

$$\int_0^\infty x e^{-xv} v^\alpha\,dv = \frac{1}{x^\alpha} \int_0^\infty e^{-q} q^\alpha\,dq = \frac{1}{x^\alpha} \Gamma(\alpha + 1), \qquad\text{if } \alpha > -1; \tag{14}$$

so by plugging the series $(12)$ into the integral $(11)$ we have finally

$$I_1 = e^{-x} x^x \left(\sqrt{\frac{\pi}{2}}x^{1/2} + \frac{2}{3} + \frac{\sqrt{2\pi}}{24}x^{-1/2} - \frac{4}{135}x^{-1} + \frac{\sqrt{2\pi}}{576}x^{-3/2} + O(x^{-2})\right). \tag{15}$$

<!-- [Vol. 1 | Book Page 119 | PDF Page 135] -->

*Estimate of $I_2$:* In the integral $I_2$, we substitute $t = u + x$ and obtain

$$I_2 = e^{-x} x^x \int_0^y e^{-u} \left(1 + \frac{u}{x}\right)^x du. \tag{16}$$

Now

$$\begin{aligned}
e^{-u}\left(1 + \frac{u}{x}\right)^x = \exp\left(-u + x\ln\left(1 + \frac{u}{x}\right)\right) &= \exp\left(\frac{-u^2}{2x} + \frac{u^3}{3x^2} + O(x^{-3})\right) \\
&= 1 - \frac{u^2}{2x} + \frac{u^4}{8x^2} + \frac{u^3}{3x^2} + O(x^{-3})
\end{aligned}$$

for $0 \le u \le y$ and large $x$. Therefore we find that

$$I_2 = e^{-x} x^x \left(y - \frac{y^3}{6}x^{-1} + \left(\frac{y^4}{12} + \frac{y^5}{40}\right)x^{-2} + O(x^{-3})\right). \tag{17}$$

Finally, we analyze the coefficient $e^{-x} x^x / \Gamma(x + 1)$ that appears when we multiply Eqs. $(15)$ and $(17)$ by the factor $1 / \Gamma(x + 1)$ in $(10)$. By Stirling's approximation, which is valid for the gamma function by exercise 1.2.11.2–6, we have

$$\begin{aligned}
\frac{e^{-x} x^x}{\Gamma(x + 1)} &= \frac{e^{-1/12x + O(x^{-3})}}{\sqrt{2\pi x}} \\
&= \frac{1}{\sqrt{2\pi}}x^{-1/2} - \frac{1}{12\sqrt{2\pi}}x^{-3/2} + \frac{1}{288\sqrt{2\pi}}x^{-5/2} + O(x^{-7/2}).
\end{aligned} \tag{18}$$

And now the grand summing up: Equations $(10)$, $(15)$, $(17)$, and $(18)$ yield

**Theorem A.** *For large values of $x$, and fixed $y$,*

$$\begin{aligned}
\frac{\gamma(x + 1, x + y)}{\Gamma(x + 1)} &= \frac{1}{2} + \left(\frac{y - 2/3}{\sqrt{2\pi}}\right)x^{-1/2} + \frac{1}{\sqrt{2\pi}}\left(\frac{23}{270} - \frac{y}{12} - \frac{y^3}{6}\right)x^{-3/2} \\
&\qquad + O(x^{-5/2}). \quad \blacksquare
\end{aligned} \tag{19}$$

The method we have used shows how this approximation could be extended to further powers of $x$ as far as we please.

Theorem A can be used to obtain the approximate values of $R(n)$ and $Q(n)$, by using Eqs. $(4)$ and $(9)$, but we shall defer that calculation until later. Let us now turn to $P(n)$, for which somewhat different methods seem to be required. We have

$$P(n) = \sum_{k=0}^n \frac{k^{n-k} k!}{n!} = \frac{\sqrt{2\pi}}{n!} \sum_{k=0}^n k^{n+1/2} e^{-k} \left(1 + \frac{1}{12k} + O(k^{-2})\right). \tag{20}$$

Thus to get the values of $P(n)$, we must study sums of the form

$$\sum_{k=0}^n k^{n+1/2} e^{-k}.$$

<!-- [Vol. 1 | Book Page 120 | PDF Page 136] -->

Let $f(x) = x^{n+1/2} e^{-x}$ and apply Euler's summation formula:

$$\sum_{k=0}^n k^{n+1/2} e^{-k} = \int_0^n x^{n+1/2} e^{-x}\,dx + \tfrac{1}{2}n^{n+1/2} e^{-n} + \tfrac{1}{24}n^{n-1/2} e^{-n} - R. \tag{21}$$

A crude analysis of the remainder (see exercise 5) shows that $R = O(n^n e^{-n})$; and since the integral is an incomplete gamma function, we have

$$\sum_{k=0}^n k^{n+1/2} e^{-k} = \gamma\left(n + \tfrac{3}{2}, n\right) + \tfrac{1}{2}n^{n+1/2} e^{-n} + O(n^n e^{-n}). \tag{22}$$

Our formula, Eq. $(20)$, also requires an estimate of the sum

$$\sum_{k=0}^n k^{n-1/2} e^{-k} = \sum_{0 \le k \le n-1} k^{(n-1)+1/2} e^{-k} + n^{n-1/2} e^{-n},$$

and this can also be obtained by Eq. $(22)$.

We now have enough formulas at our disposal to determine the approximate values of $P(n)$, $Q(n)$, and $R(n)$, and it is only a matter of substituting and multiplying, etc. In this process we shall have occasion to use the expansion

$$(n + \alpha)^{n+\beta} = n^{n+\beta} e^\alpha \left(1 + \alpha\left(\beta - \frac{\alpha}{2}\right)\frac{1}{n} + O(n^{-2})\right), \tag{23}$$

which is proved in exercise 6. The method of $(21)$ yields only the first two terms in the asymptotic series for $P(n)$; further terms can be obtained by using the instructive technique described in exercise 14.

The result of all these calculations gives us the desired asymptotic formulas:

$$\begin{aligned}
P(n) &= \sqrt{\frac{\pi n}{2}} - \frac{2}{3} + \frac{11}{24}\sqrt{\frac{\pi}{2n}} + \frac{4}{135n} - \frac{71}{1152}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}), \tag{24} \\
Q(n) &= \sqrt{\frac{\pi n}{2}} - \frac{1}{3} + \frac{1}{12}\sqrt{\frac{\pi}{2n}} - \frac{4}{135n} + \frac{1}{288}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}), \tag{25} \\
R(n) &= \sqrt{\frac{\pi n}{2}} + \frac{1}{3} + \frac{1}{12}\sqrt{\frac{\pi}{2n}} + \frac{4}{135n} + \frac{1}{288}\sqrt{\frac{\pi}{2n^3}} + O(n^{-2}). \tag{26}
\end{aligned}$$

The functions studied here have received only light treatment in the published literature. The first term $\sqrt{\pi n / 2}$ in the expansion of $P(n)$ was given by H. B. Demuth [Ph.D. thesis (Stanford University, October 1956), 67–68]. Using this result, a table of $P(n)$ for $n \le 2000$, and a good slide rule, the author proceeded in 1963 to deduce the empirical estimate $P(n) \approx \sqrt{\pi n / 2} - 0.6667 + 0.575/\sqrt{n}$. It was natural to conjecture that $0.6667$ was really an approximation to $2/3$, and that $0.575$ would perhaps turn out to be an approximation to $\gamma = 0.57721\dots$ (why not be optimistic?). Later, as this section was being written, the correct expansion of $P(n)$ was developed, and the conjecture $2/3$ was verified; for the other coefficient $0.575$ we have not $\gamma$ but $\frac{11}{24}\sqrt{\pi/2} \approx 0.5744$. This nicely confirms both the theory and the empirical estimates.

<!-- [Vol. 1 | Book Page 121 | PDF Page 137] -->

Formulas equivalent to the asymptotic values of $Q(n)$ and $R(n)$ were first determined by the brilliant self-taught Indian mathematician S. Ramanujan, who posed the problem of estimating $n!\,e^n / 2n^n - Q(n)$ in *J. Indian Math. Soc.* **3** (1911), 128; **4** (1912), 151–152. In his answer to the problem, he gave the asymptotic series $\frac{1}{3} + \frac{4}{135}n^{-1} - \frac{8}{2835}n^{-2} - \frac{1}{8505}n^{-3} + \dots$, which goes considerably beyond Eq. $(25)$. His derivation was somewhat more elegant than the method described above; to estimate $I_1$, he substituted $t = x + u\sqrt{2x}$, and expressed the integrand as a sum of terms of the form $c_{jk} \int_0^\infty \exp(-u^2) u^j x^{-k/2}\,du$. The integral $I_2$ can be avoided completely, since $a\gamma(a, x) = x^a e^{-x} + \gamma(a + 1, x)$ when $a > 0$; see $(8)$. An even simpler approach to the asymptotics of $Q(n)$, perhaps the simplest possible, appears in exercise 20. The derivation we have used, which is instructive in spite of its unnecessary complications, is due to R. Furch [*Zeitschrift für Physik* **112** (1939), 92–95], who was primarily interested in the value of $y$ that makes $\gamma(x + 1, x + y) = \Gamma(x + 1)/2$. The asymptotic properties of the incomplete gamma function were later extended to complex arguments by F. G. Tricomi [*Math. Zeitschrift* **53** (1950), 136–148]. See also N. M. Temme, *Math. Comp.* **29** (1975), 1109–1114; *SIAM J. Math. Anal.* **10** (1979), 757–766. H. W. Gould has listed references to several other investigations of $Q(n)$ in *AMM* **75** (1968), 1019–1021.

Our derivations of the asymptotic series for $P(n)$, $Q(n)$, and $R(n)$ use only simple techniques of elementary calculus; notice that we have used different methods for each function! Actually we could have solved all three problems using the techniques of exercise 14, which are explained further in Sections 5.1.4 and 5.2.2. That would have been more elegant but less instructive.

For additional information, interested readers should consult the beautiful book *Asymptotic Methods in Analysis* by N. G. de Bruijn (Amsterdam: North-Holland, 1961). See also the more recent survey by A. M. Odlyzko [*Handbook of Combinatorics* **2** (MIT Press, 1995), 1063–1229], which includes 65 detailed examples and an extensive bibliography.

##### EXERCISES

**1.** $[HM20]$ Prove Eq. $(5)$ by induction on $n$.

**2.** $[HM20]$ Obtain Eq. $(7)$ from Eq. $(6)$.

**3.** $[M20]$ Derive Eq. $(8)$ from Eq. $(7)$.

**► 4.** $[HM10]$ Prove Eq. $(13)$.

**5.** $[HM24]$ Show that $R$ in Eq. $(21)$ is $O(n^n e^{-n})$.

**► 6.** $[HM20]$ Prove Eq. $(23)$.

**► 7.** $[HM30]$ In the evaluation of $I_2$, we had to consider $\int_0^y e^{-u}\bigl(1 + \frac{u}{x}\bigr)^x\,du$. Give an asymptotic representation of

$$\int_0^{yx^{1/4}} e^{-u}\left(1 + \frac{u}{x}\right)^x du$$

to terms of order $O(x^{-2})$, when $y$ is fixed and $x$ is large.

<!-- [Vol. 1 | Book Page 122 | PDF Page 138] -->

**8.** $[HM30]$ If $f(x) = O(x^r)$ as $x \to \infty$ and $0 \le r < 1$, show that

$$\int_0^{f(x)} e^{-u}\left(1 + \frac{u}{x}\right)^x du = \int_0^{f(x)} \exp\left(\frac{-u^2}{2x} + \frac{u^3}{3x^2} - \dots + \frac{(-1)^{m-1} u^m}{mx^{m-1}}\right) du + O(x^{-s})$$

if $m = \lceil (s + 2r)/(1 - r) \rceil$. [This proves in particular a result due to Tricomi: If $f(x) = O(\sqrt{x})$, then

$$\int_0^{f(x)} e^{-u}\left(1 + \frac{u}{x}\right)^x du = \sqrt{2x} \int_0^{f(x)/\sqrt{2x}} e^{-t^2}\,dt + O(1).\text{]}$$

**► 9.** $[HM36]$ What is the behavior of $\gamma(x + 1, px) / \Gamma(x + 1)$ for large $x$? (Here $p$ is a real constant; and if $p < 0$, we assume that $x$ is an integer, so that $t^x$ is well defined for negative $t$.) Obtain at least two terms of the asymptotic expansion, before resorting to $O$-terms.

**10.** $[HM34]$ Under the assumptions of the preceding problem, with $p \ne 1$, obtain the asymptotic expansion of $\gamma\bigl(x + 1, px + py/(p - 1)\bigr) - \gamma(x + 1, px)$, for fixed $y$, to terms of the same order as obtained in the previous exercise.

**► 11.** $[HM35]$ Let us generalize the functions $Q(n)$ and $R(n)$ by introducing a parameter $x$:

$$\begin{aligned}
Q_x(n) &= 1 + \frac{n - 1}{n}x + \frac{n - 1}{n}\frac{n - 2}{n}x^2 + \dots, \\
R_x(n) &= 1 + \frac{n}{n + 1}x + \frac{n}{n + 1}\frac{n}{n + 2}x^2 + \dots.
\end{aligned}$$

Explore this situation and find asymptotic formulas when $x \ne 1$.

**12.** $[HM20]$ The function $\int_0^x e^{-t^2/2}\,dt$ that appeared in connection with the normal distribution (see Section 1.2.10) can be expressed as a special case of the incomplete gamma function. Find values of $a$, $b$, and $y$ such that $b\gamma(a, y)$ equals $\int_0^x e^{-t^2/2}\,dt$.

**13.** $[HM42]$ (S. Ramanujan.) Prove that $R(n) - Q(n) = \frac{2}{3} + 8/\bigl(135(n + \theta(n))\bigr)$, where $\frac{2}{21} \le \theta(n) \le \frac{8}{45}$. (This implies the much weaker result $R(n + 1) - Q(n + 1) < R(n) - Q(n)$.)

**► 14.** $[HM39]$ (N. G. de Bruijn.) The purpose of this exercise is to find the asymptotic expansion of $\sum_{k=0}^n k^{n+\alpha} e^{-k}$ for fixed $\alpha$, as $n \to \infty$.
- a) Replacing $k$ by $n - k$, show that the given sum equals $n^{n+\alpha} e^{-n} \sum_{k=0}^n e^{-k^2/2n} f(k, n)$, where

$$f(k, n) = \left(1 - \frac{k}{n}\right)^\alpha \exp\left(-\frac{k^3}{3n^2} - \frac{k^4}{4n^3} - \dots\right).$$

- b) Show that for all $m \ge 0$ and $\epsilon > 0$, the quantity $f(k, n)$ can be written in the form

$$\sum_{0 \le i \le j \le m} c_{ij} k^{2i+j} n^{-i-j} + O\bigl(n^{(m+1)(-1/2 + 3\epsilon)}\bigr), \qquad\text{if } 0 \le k \le n^{1/2 + \epsilon}.$$

- c) Prove that as a consequence of (b), we have

$$\sum_{k=0}^n e^{-k^2/2n} f(k, n) = \sum_{0 \le i \le j \le m} c_{ij} n^{-i-j} \sum_{k \ge 0} k^{2i+j} e^{-k^2/2n} + O(n^{-m/2 + \delta}),$$

for all $\delta > 0$. [*Hint:* The sums over the range $n^{1/2+\epsilon} < k < \infty$ are $O(n^{-r})$ for all $r$.]

<!-- [Vol. 1 | Book Page 123 | PDF Page 139] -->

- d) Show that the asymptotic expansion of $\sum_{k \ge 0} k^t e^{-k^2/2n}$ for fixed $t \ge 0$ can be obtained by Euler's summation formula.
- e) Finally therefore

$$\sum_{k=0}^n k^{n+\alpha} e^{-k} = n^{n+\alpha} e^{-n}\left(\sqrt{\frac{\pi n}{2}} - \frac{1}{6} - \alpha + \left(\frac{1}{12} + \frac{1}{2}\alpha + \frac{1}{2}\alpha^2\right)\sqrt{\frac{\pi}{2n}} + O(n^{-1})\right);$$

this computation can in principle be extended to $O(n^{-r})$ for any desired $r$.

**15.** $[HM20]$ Show that the following integral is related to $Q(n)$:

$$\int_0^\infty \left(1 + \frac{z}{n}\right)^n e^{-z}\,dz.$$

**16.** $[M24]$ Prove the identity

$$\sum_k (-1)^k \binom{n}{k} k^{n-1} Q(k) = (-1)^n (n - 1)!, \qquad\text{when } n > 0.$$

**17.** $[HM29]$ (K. W. Miller.) Symmetry demands that we consider also a fourth series, which is to $P(n)$ as $R(n)$ is to $Q(n)$:

$$S(n) = 1 + \frac{n}{n + 1} + \frac{n}{n + 2}\frac{n + 1}{n + 2} + \dots = \sum_{0 \le k} \frac{(n + k - 1)!}{(n - 1)!\,(n + k)^k}.$$

What is the asymptotic behavior of this function?

**18.** $[M25]$ Show that the sums $\sum \binom{n}{k} k^k (n - k)^{n-k}$ and $\sum \binom{n}{k} (k + 1)^k (n - k)^{n-k}$ can be expressed very simply in terms of the $Q$ function.

**19.** $[HM30]$ (*Watson's lemma.*) Show that if the integral $C_n = \int_0^\infty e^{-nx} f(x)\,dx$ exists for all large $n$, and if $f(x) = O(x^\alpha)$ for $0 \le x \le r$, where $r > 0$ and $\alpha > -1$, then $C_n = O(n^{-1-\alpha})$.

**► 20.** $[HM30]$ Let $u = w + \frac{1}{3}w^2 + \frac{1}{36}w^3 - \frac{1}{270}w^4 + \dots = \sum_{k=1}^\infty c_k w^k$ be the power series solution to the equation $w = \bigl(u^2 - \frac{2}{3}u^3 + \frac{2}{4}u^4 - \frac{2}{5}u^5 + \dots\bigr)^{1/2}$, as in $(12)$. Show that

$$Q(n) + 1 = \sum_{k=1}^{m-1} k c_k \Gamma(k/2)\left(\frac{n}{2}\right)^{1 - k/2} + O(n^{1 - m/2})$$

for all $m \ge 1$. [*Hint:* Apply Watson's lemma to the identity of exercise 15.]

> *I feel as if I should succeed in doing something in mathematics, although I cannot see why it is so very important.*
> — HELEN KELLER (1898)
