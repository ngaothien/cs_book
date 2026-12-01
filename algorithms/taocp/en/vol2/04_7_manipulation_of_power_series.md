<!-- [Vol. 2 | Book Page 525 | PDF Page 537] -->

## \*4.7. MANIPULATION OF POWER SERIES

IF WE ARE GIVEN two power series

$$U(z) = U_0 + U_1 z + U_2 z^2 + \cdots, \qquad V(z) = V_0 + V_1 z + V_2 z^2 + \cdots, \tag{1}$$

whose coefficients belong to a field, we can form their sum, their product, and sometimes their quotient, to obtain new power series. A polynomial is obviously a special case of a power series, in which there are only finitely many terms.

Of course, only a finite number of terms can be represented and stored within a computer, so it makes sense to ask whether power series arithmetic is even possible on computers; and if it is possible, what makes it different from polynomial arithmetic? The answer is that we work with only the first $N$ coefficients of the power series, where $N$ is a parameter that may in principle be arbitrarily large; instead of ordinary polynomial arithmetic, we are essentially doing polynomial arithmetic modulo $z^N$, and this often leads to a somewhat different point of view. Furthermore, special operations like "reversion" can be performed on power series but not on polynomials, since polynomials are not closed under those operations.

Manipulation of power series has many applications to numerical analysis, but perhaps its greatest use is the determination of asymptotic expansions (as we have seen in Section 1.2.11.3), or the calculation of quantities defined by certain generating functions. The latter applications make it desirable to calculate the coefficients exactly, instead of with floating point arithmetic. All of the algorithms in this section, with obvious exceptions, can be done using rational operations only, so the techniques of Section 4.5.1 can be used to obtain exact results when desired.

The calculation of $W(z) = U(z) \pm V(z)$ is, of course, trivial, since we have $W_n = [z^n]W(z) = U_n \pm V_n$ for $n = 0, 1, 2, \dots\,$. It is also easy to calculate the coefficients of $W(z) = U(z)V(z)$, using the familiar convolution rule

$$W_n = \sum_{k=0}^n U_k V_{n-k} = U_0 V_n + U_1 V_{n-1} + \cdots + U_n V_0. \tag{2}$$

The quotient $W(z) = U(z)/V(z)$, when $V_0 \ne 0$, can be obtained by interchanging $U$ and $W$ in (2); we obtain the rule

$$\begin{aligned}
W_n &= \Biggl(U_n - \sum_{k=0}^{n-1} W_k V_{n-k}\Biggr) \Bigg/ V_0 \\
&= (U_n - W_0 V_n - W_1 V_{n-1} - \cdots - W_{n-1} V_1)/V_0.
\end{aligned} \tag{3}$$

This recurrence relation for the $W$'s makes it easy to determine $W_0, W_1, W_2, \dots$ successively, without inputting $U_n$ and $V_n$ until after $W_{n-1}$ has been computed. A power series manipulation algorithm with that property is traditionally called *online*; with an online algorithm, we can determine $N$ coefficients $W_0, W_1, \dots, W_{N-1}$ of the result without knowing $N$ in advance, so we could in principle run the algorithm indefinitely and compute the entire power series. We can also run

<!-- [Vol. 2 | Book Page 526 | PDF Page 538] -->

an online algorithm until any desired condition is met. (The opposite of "online" is "offline.")

If the coefficients $U_k$ and $V_k$ are integers but the $W_k$ are not, the recurrence relation (3) involves computation with fractions. This can be avoided by the all-integer approach described in exercise 2.

Let us now consider the operation of computing $W(z) = V(z)^\alpha$, where $\alpha$ is an "arbitrary" power. For example, we could calculate the square root of $V(z)$ by taking $\alpha = \frac{1}{2}$, or we could find $V(z)^{-10}$ or even $V(z)^\pi$. If $V_m$ is the first nonzero coefficient of $V(z)$, we have

$$\begin{aligned}
V(z) &= V_m z^m \bigl(1 + (V_{m+1}/V_m)z + (V_{m+2}/V_m)z^2 + \cdots\bigr), \\
V(z)^\alpha &= V_m^\alpha z^{\alpha m} \bigl(1 + (V_{m+1}/V_m)z + (V_{m+2}/V_m)z^2 + \cdots\bigr)^\alpha.
\end{aligned} \tag{4}$$

This will be a power series if and only if $\alpha m$ is a nonnegative integer. From (4) we can see that the problem of computing general powers can be reduced to the case that $V_0 = 1$; then the problem is to compute the coefficients of

$$W(z) = (1 + V_1 z + V_2 z^2 + V_3 z^3 + \cdots)^\alpha. \tag{5}$$

Clearly $W_0 = 1^\alpha = 1$.

The obvious way to find the coefficients of (5) is to use the binomial theorem, Eq. 1.2.9–(19), or (if $\alpha$ is a positive integer) to try repeated squaring as in Section 4.6.3. But Leonhard Euler discovered a much simpler and more efficient way to obtain power series powers [*Introductio in Analysin Infinitorum* **1** (1748), §76]: If $W(z) = V(z)^\alpha$, we have by differentiation

$$W_1 + 2W_2 z + 3W_3 z^2 + \cdots = W'(z) = \alpha V(z)^{\alpha - 1} V'(z); \tag{6}$$

therefore

$$W'(z)V(z) = \alpha W(z)V'(z). \tag{7}$$

If we now equate the coefficients of $z^{n-1}$ in (7), we find that

$$\sum_{k=0}^n k W_k V_{n-k} = \alpha \sum_{k=0}^n (n - k) W_k V_{n-k}, \tag{8}$$

and this gives us a useful computational rule valid for all $n \ge 1$:

$$\begin{aligned}
W_n &= \sum_{k=1}^n \biggl(\biggl(\frac{\alpha + 1}{n}\biggr)k - 1\biggr) V_k W_{n-k} \\
&= \bigl((\alpha + 1 - n)V_1 W_{n-1} + (2\alpha + 2 - n)V_2 W_{n-2} + \cdots + n\alpha V_n W_0\bigr)/n.
\end{aligned} \tag{9}$$

Equation (9) leads to a simple online algorithm by which we can successively determine $W_1, W_2, \dots,$ using approximately $2n$ multiplications to compute the $n$th coefficient. Notice the special case $\alpha = -1$, in which (9) becomes the special case $U(z) = V_0 = 1$ of (3).

A similar technique can be used to form $f\bigl(V(z)\bigr)$ when $f$ is any function that satisfies a simple differential equation. (For example, see exercise 4.) A comparatively straightforward "power series method" is often used to obtain

<!-- [Vol. 2 | Book Page 527 | PDF Page 539] -->

![Fig. 17. Power series reversion by Algorithm L.](../../assets/vol2/fig_04_17_power_series_reversion.png)

the solution of differential equations; this technique is explained in nearly all textbooks about differential equations.

### Reversion of series.

The transformation of power series that is perhaps of greatest interest is called "reversion of series." This problem is to solve the equation

$$z = t + V_2 t^2 + V_3 t^3 + V_4 t^4 + \cdots \tag{10}$$

for $t$, obtaining the coefficients of the power series

$$t = z + W_2 z^2 + W_3 z^3 + W_4 z^4 + \cdots. \tag{11}$$

Several interesting ways to achieve such a reversion are known. We might say that the "classical" method is one based on Lagrange's remarkable inversion formula [*Mémoires Acad. Royale des Sciences et Belles-Lettres de Berlin* **24** (1768), 251–326], which states that

$$W_n = \frac{1}{n}[t^{n-1}]\,(1 + V_2 t + V_3 t^2 + \cdots)^{-n}. \tag{12}$$

For example, we have $(1 - t)^{-5} = \binom{4}{4} + \binom{5}{4}t + \binom{6}{4}t^2 + \cdots$; hence the fifth coefficient, $W_5$, in the reversion of $z = t - t^2$ is equal to $\binom{8}{4}/5 = 14$. This checks with the formulas for enumerating binary trees in Section 2.3.4.4.

Relation (12), which has a simple algorithmic proof (see exercise 16), shows that we can revert the series (10) if we successively compute the negative powers $(1 + V_2 t + V_3 t^2 + \cdots)^{-n}$ for $n = 1, 2, 3, \dots\,$. A straightforward application of this idea would lead to an online reversion algorithm that uses approximately $N^3/2$ multiplications to find $N$ coefficients, but Eq. (9) makes it possible to work with only the first $n$ coefficients of $(1 + V_2 t + V_3 t^2 + \cdots)^{-n}$, obtaining an online algorithm that requires only about $N^3/6$ multiplications.

**Algorithm L** (*Lagrangian power series reversion*). This online algorithm inputs the value of $V_n$ in (10) and outputs the value of $W_n$ in (11), for $n = 2, 3, 4, \dots, N$. (The number $N$ need not be specified in advance; any desired termination criterion may be substituted.)

- **L1.** [Initialize.] Set $n \leftarrow 1$, $U_0 \leftarrow 1$. (The relation
  $$(1 + V_2 t + V_3 t^2 + \cdots)^{-n} = U_0 + U_1 t + \cdots + U_{n-1} t^{n-1} + O(t^n) \tag{13}$$
  will be maintained throughout this algorithm.)

<!-- [Vol. 2 | Book Page 528 | PDF Page 540] -->

- **L2.** [Input $V_n$.] Increase $n$ by 1. If $n > N$, the algorithm terminates; otherwise input the next coefficient, $V_n$.
- **L3.** [Divide.] Set $U_k \leftarrow U_k - U_{k-1} V_2 - \cdots - U_1 V_k - U_0 V_{k+1}$, for $k = 1, 2, \dots, n - 2$ (in this order); then set
  $$U_{n-1} \leftarrow -2U_{n-2} V_2 - 3U_{n-3} V_3 - \cdots - (n - 1)U_1 V_{n-1} - nU_0 V_n.$$
  (We have thereby divided $U(z)$ by $V(z)/z$; see (3) and (9).)
- **L4.** [Output $W_n$.] Output $U_{n-1}/n$ (which is $W_n$) and return to L2. $\blacksquare$

When applied to the example $z = t - t^2$, Algorithm L computes

$$\begin{array}{crrrrrrrr}
n & V_n & U_0 & U_1 & U_2 & U_3 & U_4 & W_n \\
1 & 1 & 1 & & & & & 1 \\
2 & -1 & 1 & 2 & & & & 1 \\
3 & 0 & 1 & 3 & 6 & & & 2 \\
4 & 0 & 1 & 4 & 10 & 20 & & 5 \\
5 & 0 & 1 & 5 & 15 & 35 & 70 & 14
\end{array}$$

Exercise 8 shows that a slight modification of Algorithm L will solve a considerably more general problem with only a little more effort.

Let us now consider solving the equation

$$U_1 z + U_2 z^2 + U_3 z^3 + \cdots = t + V_2 t^2 + V_3 t^3 + \cdots \tag{14}$$

for $t$, obtaining the coefficients of the power series

$$t = W_1 z + W_2 z^2 + W_3 z^3 + W_4 z^4 + \cdots. \tag{15}$$

Eq. (10) is the special case $U_1 = 1$, $U_2 = U_3 = \cdots = 0$. If $U_1 \ne 0$, we may assume that $U_1 = 1$, if we replace $z$ by $(U_1 z)$; but we shall consider the general equation (14), since $U_1$ might equal zero.

**Algorithm T** (*General power series reversion*). This online algorithm inputs the values of $U_n$ and $V_n$ in (14) and outputs the value of $W_n$ in (15), for $n = 1, 2, 3, \dots, N$. An auxiliary matrix $T_{mn}$, $1 \le m \le n \le N$, is used in the calculations.

- **T1.** [Initialize.] Set $n \leftarrow 1$. Let the first two inputs (namely, $U_1$ and $V_1$) be stored in $T_{11}$ and $V_1$, respectively. (We must have $V_1 = 1$.)
- **T2.** [Output $W_n$.] Output the value of $T_{1n}$ (which is $W_n$).
- **T3.** [Input $U_n, V_n$.] Increase $n$ by 1. If $n > N$, the algorithm terminates; otherwise store the next two inputs (namely, $U_n$ and $V_n$) in $T_{1n}$ and $V_n$.
- **T4.** [Multiply.] Set
  $$T_{mn} \leftarrow T_{11} T_{m-1,n-1} + T_{12} T_{m-1,n-2} + \cdots + T_{1,n-m+1} T_{m-1,m-1}$$
  and $T_{1n} \leftarrow T_{1n} - V_m T_{mn}$, for $2 \le m \le n$. (After this step we have
  $$t^m = T_{mm} z^m + T_{m,m+1} z^{m+1} + \cdots + T_{mn} z^n + O(z^{n+1}), \tag{16}$$
  for $1 \le m \le n$. It is easy to verify (16) by induction for $m \ge 2$, and when $m = 1$, we have $U_n = T_{1n} + V_2 T_{2n} + \cdots + V_n T_{nn}$ by (14) and (16).) Return to step T2. $\blacksquare$

<!-- [Vol. 2 | Book Page 529 | PDF Page 541] -->

Equation (16) explains the mechanism of this algorithm, which is due to Henry C. Thacher, Jr. [*CACM* **9** (1966), 10–11]. The running time is essentially the same as Algorithm L, but considerably more storage space is required. An example of this algorithm is worked out in exercise 9.

Still another approach to power series reversion has been proposed by R. P. Brent and H. T. Kung [*JACM* **25** (1978), 581–595], based on the fact that standard iterative procedures used to find roots of equations over the real numbers can also be applied to equations over power series. In particular, we can consider Newton's method for computing approximations to a real number $t$ such that $f(t) = 0$, given a function $f$ that is well-behaved near $t$: If $x$ is a good approximation to $t$, then $\phi(x) = x - f(x)/f'(x)$ will be even better, for if we write $x = t + \epsilon$ we have $f(x) = f(t) + \epsilon f'(t) + O(\epsilon^2)$, $f'(x) = f'(t) + O(\epsilon)$; consequently $\phi(x) = t + \epsilon - \bigl(0 + \epsilon f'(t) + O(\epsilon^2)\bigr)/\bigl(f'(t) + O(\epsilon)\bigr) = t + O(\epsilon^2)$. Applying this idea to power series, let $f(x) = V(x) - U(z)$, where $U$ and $V$ are the power series in Eq. (14). We wish to find the power series $t$ in $z$ such that $f(t) = 0$. Let $x = W_1 z + \cdots + W_{n-1} z^{n-1} = t + O(z^n)$ be an "approximation" to $t$ of order $n$; then $\phi(x) = x - f(x)/f'(x)$ will be an approximation of order $2n$, since the assumptions of Newton's method hold for this $f$ and $t$.

In other words, we can use the following procedure:

**Algorithm N** (*General power series reversion by Newton's method*). This "semi-online" algorithm inputs the values of $U_n$ and $V_n$ in (14) for $2^k \le n < 2^{k+1}$ and then outputs the values of $W_n$ in (15) for $2^k \le n < 2^{k+1}$, thereby producing its answers in batches of $2^k$ at a time, for $k = 0, 1, 2, \dots, K$.

- **N1.** [Initialize.] Set $N \leftarrow 1$. (We will have $N = 2^k$.) Input the first coefficients $U_1$ and $V_1$ (where $V_1 = 1$), and set $W_1 \leftarrow U_1$.
- **N2.** [Output.] Output $W_n$ for $N \le n < 2N$.
- **N3.** [Input.] Set $N \leftarrow 2N$. If $N > 2^K$, the algorithm terminates; otherwise input the values $U_n$ and $V_n$ for $N \le n < 2N$.
- **N4.** [Newtonian step.] Use an algorithm for power series composition (see exercise 11) to evaluate the coefficients $Q_j$ and $R_j$ ($0 \le j < N$) in the power series
  $$\begin{aligned}
  U_1 z + \cdots + U_{2N-1} z^{2N-1} - V(W_1 z + \cdots + W_{N-1} z^{N-1}) \\
  &= R_0 z^N + R_1 z^{N+1} + \cdots + R_{N-1} z^{2N-1} + O(z^{2N}), \\
  V'(W_1 z + \cdots + W_{N-1} z^{N-1}) &= Q_0 + Q_1 z + \cdots + Q_{N-1} z^{N-1} + O(z^N),
  \end{aligned}$$
  where $V(x) = x + V_2 x^2 + \cdots$ and $V'(x) = 1 + 2V_2 x + \cdots\,$. Then set $W_N, \dots, W_{2N-1}$ to the coefficients in the power series
  $$\frac{R_0 + R_1 z + \cdots + R_{N-1} z^{N-1}}{Q_0 + Q_1 z + \cdots + Q_{N-1} z^{N-1}} = W_N + \cdots + W_{2N-1} z^{N-1} + O(z^N)$$
  and return to step N2. $\blacksquare$

<!-- [Vol. 2 | Book Page 530 | PDF Page 542] -->

The running time for this algorithm to obtain the coefficients up to $N = 2^K$ is $T(N)$, where

$$T(2N) = T(N) + (\text{time to do step N4}) + O(N). \tag{17}$$

Straightforward algorithms for composition and division in step N4 will take order $N^3$ steps, so Algorithm N will run slower than Algorithm T. However, Brent and Kung have found a way to do the required composition of power series with $O(N \log N)^{3/2}$ arithmetic operations, and exercise 6 gives an even faster algorithm for division; hence (17) shows that power series reversion can be achieved by doing only $O(N \log N)^{3/2}$ operations as $N \to \infty$. (On the other hand the constant of proportionality is such that $N$ must be really large before Algorithms L and T lose out to this "high-speed" method.)

*Historical note:* J. N. Bramhall and M. A. Chapple published the first $O(N^3)$ method for power series reversion in *CACM* **4** (1961), 317–318, 503. It was an offline algorithm essentially equivalent to the method of exercise 16, with running time approximately the same as that of Algorithms L and T.

### Iteration of series.

If we want to study the behavior of an iterative process $x_n \leftarrow f(x_{n-1})$, we are interested in studying the $n$-fold composition of a given function $f$ with itself, namely $x_n = f\bigl(f(\dots f(x_0)\dots)\bigr)$. Let us define $f^{[0]}(x) = x$ and $f^{[n]}(x) = f\bigl(f^{[n-1]}(x)\bigr)$, so that

$$f^{[m+n]}(x) = f^{[m]}\bigl(f^{[n]}(x)\bigr) \tag{18}$$

for all integers $m, n \ge 0$. In many cases the notation $f^{[n]}(x)$ makes sense also when $n$ is a negative integer, namely if $f^{[n]}$ and $f^{[-n]}$ are inverse functions such that $x = f^{[n]}\bigl(f^{[-n]}(x)\bigr)$; if inverse functions are unique, (18) holds for *all* integers $m$ and $n$. Reversion of series is essentially the operation of finding the inverse power series $f^{[-1]}(x)$; for example, Eqs. (10) and (11) essentially state that $z = V\bigl(W(z)\bigr)$ and that $t = W\bigl(V(t)\bigr)$, so $W = V^{[-1]}$.

Suppose we are given two power series $V(z) = z + V_2 z^2 + \cdots$ and $W(z) = z + W_2 z^2 + \cdots$ such that $W = V^{[-1]}$. Let $u$ be any nonzero constant, and consider the function

$$U(z) = W\bigl(u V(z)\bigr). \tag{19}$$

It is easy to see that $U\bigl(U(z)\bigr) = W\bigl(u^2 V(z)\bigr)$, and in general that

$$U^{[n]}(z) = W\bigl(u^n V(z)\bigr) \tag{20}$$

for all integers $n$. Therefore we have a simple expression for the $n$th iterate $U^{[n]}$, which can be calculated with roughly the same amount of work for all $n$. Furthermore, we can even use (20) to define $U^{[n]}$ for noninteger values of $n$; the "half iterate" $U^{[1/2]}$, for example, is a function such that $U^{[1/2]}\bigl(U^{[1/2]}(z)\bigr) = U(z)$. (There are two such functions $U^{[1/2]}$, obtained by using $\sqrt{u}$ and $-\sqrt{u}$ as the value of $u^{1/2}$ in (20).)

We obtained the simple state of affairs in (20) by starting with $V$ and $u$, then defining $U$. But in practice we generally want to go the other way: Starting with

<!-- [Vol. 2 | Book Page 531 | PDF Page 543] -->

some given function $U$, we want to find $V$ and $u$ such that (19) holds, namely such that

$$V\bigl(U(z)\bigr) = u V(z). \tag{21}$$

Such a function $V$ is called the *Schröder function* of $U$, because it was introduced by Ernst Schröder in *Math. Annalen* **3** (1871), 296–322. Let us now look at the problem of finding the Schröder function $V(z) = z + V_2 z^2 + \cdots$ of a given power series $U = U_1 z + U_2 z^2 + \cdots\,$. Clearly $u = U_1$ if (21) is to hold.

Expanding (21) with $u = U_1$ and equating coefficients of $z$ leads to a sequence of equations that begins

$$\begin{aligned}
U_1^2 V_2 + U_2 &= U_1 V_2 \\
U_1^3 V_3 + 2U_1 U_2 V_2 + U_3 &= U_1 V_3 \\
U_1^4 V_4 + 3U_1^2 U_2 V_3 + 2U_1 U_3 V_2 + U_2^2 V_2 + U_4 &= U_1 V_4
\end{aligned}$$

and so on. Clearly there is no solution when $U_1 = 0$ (unless trivially $U_2 = U_3 = \cdots = 0$); otherwise there is a unique solution unless $U_1$ is a root of unity. We might have expected that something funny would happen when $U_1^n = 1$, since Eq. (20) tells us that $U^{[n]}(z) = z$ if the Schröder function exists in that case. For the moment let us assume that $U_1$ is nonzero and not a root of unity; then the Schröder function does exist, and the next question is how to compute it without doing too much work.

The following procedure has been suggested by R. P. Brent and J. F. Traub. Equation (21) leads to subproblems of a similar but more complicated form, so we set ourselves a more general task whose subtasks have the same form: Let us try to find $V(z) = V_0 + V_1 z + \cdots + V_{n-1} z^{n-1}$ such that

$$V\bigl(U(z)\bigr) = W(z)V(z) + S(z) + O(z^n), \tag{22}$$

given $U(z)$, $W(z)$, $S(z)$, and $n$, where $n$ is a power of 2 and $U(0) = 0$. If $n = 1$ we simply let $V_0 = S(0)/\bigl(1 - W(0)\bigr)$, with $V_0 = 1$ if $S(0) = 0$ and $W(0) = 1$. Furthermore it is possible to go from $n$ to $2n$: First we find $R(z)$ such that

$$V\bigl(U(z)\bigr) = W(z)V(z) + S(z) - z^n R(z) + O(z^{2n}). \tag{23}$$

Then we compute

$$\hat{W}(z) = W(z)\bigl(z/U(z)\bigr)^n + O(z^n), \qquad \hat{S}(z) = R(z)\bigl(z/U(z)\bigr)^n + O(z^n), \tag{24}$$

and find $\hat{V}(z) = V_n + V_{n+1} z + \cdots + V_{2n-1} z^{n-1}$ such that

$$\hat{V}\bigl(U(z)\bigr) = \hat{W}(z)\hat{V}(z) + \hat{S}(z) + O(z^n). \tag{25}$$

It follows that the function $V^*(z) = V(z) + z^n \hat{V}(z)$ satisfies

$$V^*\bigl(U(z)\bigr) = W(z)V^*(z) + S(z) + O(z^{2n}),$$

as desired.

The running time $T(n)$ of this procedure satisfies

$$T(2n) = 2T(n) + C(n), \tag{26}$$

<!-- [Vol. 2 | Book Page 532 | PDF Page 544] -->

where $C(n)$ is the time to compute $R(z)$, $\hat{W}(z)$, and $\hat{S}(z)$. The function $C(n)$ is dominated by the time to compute $V\bigl(U(z)\bigr)$ modulo $z^{2n}$, and $C(n)$ presumably grows faster than order $n^{1+\epsilon}$; therefore the solution $T(n)$ to (26) will be of order $C(n)$. For example, if $C(n) = cn^3$ we have $T(n) \approx \frac{4}{3}cn^3$; or if $C(n)$ is $O(n \log n)^{3/2}$ using "fast" composition, we have $T(n) = O(n \log n)^{3/2}$.

The procedure breaks down when $W(0) = 1$ and $S(0) \ne 0$, so we need to investigate when this can happen. It is easy to prove by induction on $n$ that the solution of (22) by the Brent–Traub method entails consideration of exactly $n$ subproblems, in which the coefficient of $V(z)$ on the right-hand side takes the respective values $W(z)\bigl(z/U(z)\bigr)^j + O(z^n)$ for $0 \le j < n$ in some order. If $W(0) = U_1$ and if $U_1$ is not a root of unity, we therefore have $W(0) = 1$ only when $j = 1$; the procedure will fail in this case only if (22) has no solution for $n = 2$.

Consequently the Schröder function for $U$ can be found by solving (22) for $n = 2, 4, 8, 16, \dots,$ with $W(z) = U_1$ and $S(z) = 0$, whenever $U_1$ is nonzero and not a root of unity.

If $U_1 = 1$, there is no Schröder function unless $U(z) = z$. But Brent and Traub have found a fast way to compute $U^{[n]}(z)$ even when $U_1 = 1$, by making use of a function $V(z)$ such that

$$V\bigl(U(z)\bigr) = U'(z)V(z). \tag{27}$$

If two functions $U(z)$ and $\hat{U}(z)$ both satisfy (27), for the same $V$, it is easy to check that their composition $U\bigl(\hat{U}(z)\bigr)$ does too; therefore all iterates of $U(z)$ are solutions of (27). Suppose we have $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ where $k \ge 2$ and $U_k \ne 0$. Then it can be shown that there is a unique power series of the form $V(z) = z^k + V_{k+1} z^{k+1} + V_{k+2} z^{k+2} + \cdots$ satisfying (27). Conversely if such a function $V(z)$ is given, and if $k \ge 2$ and $U_k$ are given, then there is a unique power series of the form $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ satisfying (27). The desired iterate $U^{[n]}(z)$ is the unique power series $P(z)$ satisfying

$$V\bigl(P(z)\bigr) = P'(z)V(z) \tag{28}$$

such that $P(z) = z + nU_k z^k + \cdots\,$. Both $V(z)$ and $P(z)$ can be found by appropriate algorithms (see exercise 14).

If $U_1$ is a $k$th root of unity, but not equal to 1, the same method can be applied to the function $U^{[k]}(z) = z + \cdots$, and $U^{[k]}(z)$ can be found from $U(z)$ by doing $l(k)$ composition operations (see Section 4.6.3). We can also handle the case $U_1 = 0$: If $U(z) = U_k z^k + U_{k+1} z^{k+1} + \cdots$ where $k \ge 2$ and $U_k \ne 0$, the idea is to find a solution to the equation $V\bigl(U(z)\bigr) = U_k V(z)^k$; then

$$U^{[n]}(z) = V^{[-1]}\bigl(U_k^{[(k^n - 1)/(k - 1)]} V(z)^{k^n}\bigr). \tag{29}$$

Finally, if $U(z) = U_0 + U_1 z + \cdots$ where $U_0 \ne 0$, let $\alpha$ be a "fixed point" such that $U(\alpha) = \alpha$, and let

$$\hat{U}(z) = U(\alpha + z) - \alpha = z U'(\alpha) + z^2 U''(\alpha)/2! + \cdots; \tag{30}$$

<!-- [Vol. 2 | Book Page 533 | PDF Page 545] -->

then $U^{[n]}(z) = \hat{U}^{[n]}(z - \alpha) + \alpha$. Further details can be found in Brent and Traub's paper [*SICOMP* **9** (1980), 54–66]. The $V$ function of (27) had previously been considered by M. Kuczma, *Functional Equations in a Single Variable* (Warsaw: PWN–Polish Scientific, 1968), Lemma 9.4, and implicitly by E. Jabotinsky a few years earlier (see exercise 23).

### Algebraic functions.

The coefficients of each power series $W(z)$ that satisfies a general equation of the form

$$A_n(z)W(z)^n + \cdots + A_1(z)W(z) + A_0(z) = 0, \tag{31}$$

where each $A_i(z)$ is a polynomial, can be computed efficiently by using methods due to H. T. Kung and J. F. Traub; see *JACM* **25** (1978), 245–260. See also D. V. Chudnovsky and G. V. Chudnovsky, *J. Complexity* **2** (1986), 271–294; **3** (1987), 1–25.

## EXERCISES

- **1.** $[M10]$ The text explains how to divide $U(z)$ by $V(z)$ when $V_0 \ne 0$; how should the division be done when $V_0 = 0$?

- **2.** $[20]$ If the coefficients of $U(z)$ and $V(z)$ are integers and $V_0 \ne 0$, find a recurrence relation for the integers $V_0^{n+1} W_n$, where $W_n$ is defined by (3). How could you use this for power series division?

- **3.** $[M15]$ Does formula (9) give the right results when $\alpha = 0$? When $\alpha = 1$?

- ► **4.** $[HM23]$ Show that simple modifications of (9) can be used to calculate $e^{V(z)}$ when $V_0 = 0$, and $\ln V(z)$ when $V_0 = 1$.

- **5.** $[M00]$ What happens when a power series is reverted twice — that is, if the output of Algorithm L or T is reverted again?

- ► **6.** $[M21]$ (H. T. Kung.) Apply Newton's method to the computation of $W(z) = 1/V(z)$, when $V(0) \ne 0$, by finding the power series root of the equation $f(x) = 0$, where $f(x) = x^{-1} - V(z)$.

- **7.** $[M23]$ Use Lagrange's inversion formula (12) to find a simple expression for the coefficient $W_n$ in the reversion of $z = t - t^m$.

- ► **8.** $[M25]$ If $W(z) = W_1 z + W_2 z^2 + W_3 z^3 + \cdots = G_1 t + G_2 t^2 + G_3 t^3 + \cdots = G(t)$, where $z = V_1 t + V_2 t^2 + V_3 t^3 + \cdots$ and $V_1 \ne 0$, Lagrange proved that
  $$W_n = \frac{1}{n}[t^{n-1}]\,G'(t)/(V_1 + V_2 t + V_3 t^2 + \cdots)^n.$$
  (Equation (12) is the special case $G_1 = V_1 = 1$, $G_2 = G_3 = \cdots = 0$.) Extend Algorithm L so that it obtains the coefficients $W_1, W_2, \dots$ in this more general situation, without substantially increasing its running time.

- **9.** $[11]$ Find the values of $T_{mn}$ computed by Algorithm T as it determines the first five coefficients in the reversion of $z = t - t^2$.

- **10.** $[M20]$ Given that $y = x^\alpha + a_1 x^{\alpha+1} + a_2 x^{\alpha+2} + \cdots$, $\alpha \ne 0$, show how to compute the coefficients in the expansion $x = y^{1/\alpha} + b_2 y^{2/\alpha} + b_3 y^{3/\alpha} + \cdots\,$.

- ► **11.** $[M25]$ (*Composition of power series.*) Let
  $$U(z) = U_0 + U_1 z + U_2 z^2 + \cdots \quad \text{and} \quad V(z) = V_1 z + V_2 z^2 + V_3 z^3 + \cdots.$$
  Design an algorithm that computes the first $N$ coefficients of $U\bigl(V(z)\bigr)$.

<!-- [Vol. 2 | Book Page 534 | PDF Page 546] -->

- **12.** $[M20]$ Find a connection between polynomial division and power series division: Given polynomials $u(x)$ and $v(x)$ of respective degrees $m$ and $n$ over a field, show how to find the polynomials $q(x)$ and $r(x)$ such that $u(x) = q(x)v(x) + r(x)$ and $\deg(r) < n$, using only operations on power series.

- **13.** $[M27]$ (*Rational function approximation.*) It is occasionally desirable to find polynomials whose quotient has the same initial terms as a given power series. For example, if $W(z) = 1 + z + 3z^2 + 7z^3 + \cdots,$ there are essentially four different ways to express $W(z)$ as $w_1(z)/w_2(z) + O(z^4)$ where $w_1(z)$ and $w_2(z)$ are polynomials with $\deg(w_1) + \deg(w_2) < 4$:
  $$\begin{aligned}
  (1 + z + 3z^2 + 7z^3)/1 &= 1 + z + 3z^2 + 7z^3 + 0z^4 + \cdots, \\
  (3 - 4z + 2z^2)/(3 - 7z) &= 1 + z + 3z^2 + 7z^3 + \tfrac{49}{3}z^4 + \cdots, \\
  (1 - z)/(1 - 2z - z^2) &= 1 + z + 3z^2 + 7z^3 + 17z^4 + \cdots, \\
  1/(1 - z - 2z^2 - 2z^3) &= 1 + z + 3z^2 + 7z^3 + 15z^4 + \cdots.
  \end{aligned}$$
  Rational functions of this kind are commonly called *Padé approximations*, since they were studied extensively by H. E. Padé [*Annales Scient. de l'École Normale Supérieure* (3) **9** (1892), S1–S93; (3) **16** (1899), 395–426].

  Show that all Padé approximations $W(z) = w_1(z)/w_2(z) + O(z^N)$ with $\deg(w_1) + \deg(w_2) < N$ can be obtained by applying an extended Euclidean algorithm to the polynomials $z^N$ and $W_0 + W_1 z + \cdots + W_{N-1} z^{N-1}$; and design an all-integer algorithm for the case that each $W_i$ is an integer. [*Hint:* See exercise 4.6.1–26.]

- ► **14.** $[HM30]$ Fill in the details of Brent and Traub's method for calculating $U^{[n]}(z)$ when $U(z) = z + U_k z^k + \cdots,$ using (27) and (28).

- **15.** $[HM20]$ For what functions $U(z)$ does $V(z)$ have the simple form $z^k$ in (27)? What do you deduce about the iterates of $U(z)$?

- **16.** $[HM21]$ Let $W(z) = G(t)$ as in exercise 8. The "obvious" way to find the coefficients $W_1, W_2, W_3, \dots$ is to proceed as follows: Set $n \leftarrow 1$ and $R_1(t) \leftarrow G(t)$. Then preserve the relation $W_n V(t) + W_{n+1} V(t)^2 + \cdots = R_n(t)$ by repeatedly setting $W_n \leftarrow [t]\,R_n(t)/V_1$, $R_{n+1}(t) \leftarrow R_n(t)/V(t) - W_n$, $n \leftarrow n + 1$.

  Prove Lagrange's formula of exercise 8 by showing that
  $$\frac{1}{n}[t^{n-1}]\,R'_{k+1}(t)\,t^n / V(t)^n = \frac{1}{n + 1}[t^n]\,R'_k(t)\,t^{n+1} / V(t)^{n+1}, \quad \text{for all } n \ge 1 \text{ and } k \ge 1.$$

- ► **17.** $[M20]$ Given the power series $V(z) = V_1 z + V_2 z^2 + V_3 z^3 + \cdots,$ we define the *power matrix* of $V$ as the infinite array of coefficients $v_{nk} = \frac{n!}{k!}[z^n]V(z)^k$; the $n$th *poweroid* of $V$ is then defined to be $V_n(x) = v_{n0} + v_{n1} x + \cdots + v_{nn} x^n$. Prove that poweroids satisfy the general convolution law
  $$V_n(x + y) = \sum_k \binom{n}{k} V_k(x) V_{n-k}(y).$$
  (For example, when $V(z) = z$ we have $V_n(x) = x^n$, and this is the binomial theorem. When $V(z) = \ln\bigl(1/(1 - z)\bigr)$ we have $v_{nk} = \left[\begin{matrix} n \\ k \end{matrix}\right]$ by Eq. 1.2.9–(26); hence the poweroid $V_n(x)$ is $x^{\overline{n}}$, and the identity is the result proved in exercise 1.2.6–33. When $V(z) = e^z - 1$ we have $V_n(x) = \sum_k \left\{\begin{matrix} n \\ k \end{matrix}\right\} x^k$ and the formula is equivalent to
  $$\binom{l + m}{m} \left\{\begin{matrix} n \\ l + m \end{matrix}\right\} = \sum_k \binom{n}{k} \left\{\begin{matrix} k \\ l \end{matrix}\right\} \left\{\begin{matrix} n - k \\ m \end{matrix}\right\},$$

<!-- [Vol. 2 | Book Page 535 | PDF Page 547] -->

  an identity we haven't seen before. Several other triangular arrays of coefficients that arise in combinatorial mathematics and the analysis of algorithms also turn out to be the power matrices of power series.)

- **18.** $[HM22]$ Continuing exercise 17, prove that poweroids also satisfy
  $$x V_n(x + y) = (x + y) \sum_k \binom{n - 1}{k - 1} V_k(x) V_{n-k}(y).$$
  [*Hint:* Consider the derivative of $e^{x V(z)}$.]

- **19.** $[M25]$ Continuing exercise 17, express all the numbers $v_{nk}$ in terms of the numbers $v_n = v_{n1} = n!\,V_n$ of the first column, and find a simple recurrence by which all columns can be computed from the sequence $v_1, v_2, \dots\,$. Show in particular that if all the $v_n$ are integers, then all the $v_{nk}$ are integers.

- **20.** $[HM20]$ Continuing exercise 17, suppose we have $W(z) = U\bigl(V(z)\bigr)$ and $U_0 = 0$. Prove that the power matrix of $W$ is the product of the power matrices of $V$ and $U$: $w_{nk} = \sum_j v_{nj} u_{jk}$.

- ► **21.** $[HM27]$ Continuing the previous exercises, suppose $V_1 \ne 0$ and let $W(z) = -V^{[-1]}(-z)$. The purpose of this exercise is to show that the power matrices of $V$ and $W$ are "dual" to each other; for example, when $V(z) = \ln\bigl(1/(1 - z)\bigr)$ we have $V^{[-1]}(z) = 1 - e^{-z}$, $W(z) = e^z - 1$, and the corresponding power matrices are the well-known Stirling triangles $v_{nk} = \left[\begin{matrix} n \\ k \end{matrix}\right]$, $w_{nk} = \left\{\begin{matrix} n \\ k \end{matrix}\right\}$.
  - **a)** Prove that the inversion formulas 1.2.6–(47) for Stirling numbers hold in general:
    $$\sum_k v_{nk} w_{km} (-1)^{n-k} = \sum_k w_{nk} v_{km} (-1)^{n-k} = \delta_{mn}.$$
  - **b)** The relation $v_{n(n-k)} = n^{\underline{k}}[z^k]\bigl(V(z)/z\bigr)^{n-k}$ shows that, for fixed $k$, the quantity $v_{n(n-k)}/V_1^n$ is a polynomial in $n$ of degree $\le 2k$. We can therefore define
    $$v_{\alpha(\alpha-k)} = \alpha^{\underline{k}}[z^k]\bigl(V(z)/z\bigr)^{\alpha-k}$$
    for arbitrary $\alpha$ when $k$ is a nonnegative integer, as we did for Stirling numbers in Section 1.2.6. Prove that $v_{(-k)(-n)} = w_{nk}$. (This generalizes Eq. 1.2.6–(58).)

- ► **22.** $[HM27]$ Given $U(z) = U_0 + U_1 z + U_2 z^2 + \cdots$ with $U_0 \ne 0$, the $\alpha$th *induced function* $U^{\{\alpha\}}(z)$ is the power series $V(z)$ defined implicitly by the equation
  $$V(z) = U\bigl(z V(z)^\alpha\bigr).$$
  - **a)** Prove that $U^{\{0\}}(z) = U(z)$ and $U^{\{\alpha\}\{\beta\}}(z) = U^{\{\alpha+\beta\}}(z)$.
  - **b)** Let $B(z)$ be the simple binomial series $1 + z$. Where have we seen $B^{\{2\}}(z)$ before?
  - **c)** Prove that $[z^n]\,U^{\{\alpha\}}(z)^x = \frac{x}{x + n\alpha}[z^n]\,U(z)^{x+n\alpha}$. *Hint:* If $W(z) = z/U(z)^\alpha$, we have $U^{\{\alpha\}}(z) = \bigl(W^{[-1]}(z)/z\bigr)^{1/\alpha}$.
  - **d)** Consequently any poweroid $V_n(x)$ satisfies not only the identities of exercises 17 and 18, but also
    $$\begin{aligned}
    \frac{(x + y) V_n(x + y + n\alpha)}{x + y + n\alpha} &= \sum_k \binom{n}{k} \frac{x V_k(x + k\alpha)}{x + k\alpha} \frac{y V_{n-k}\bigl(y + (n - k)\alpha\bigr)}{y + (n - k)\alpha}; \\
    \frac{V_n(x + y)}{y - n\alpha} &= (x + y) \sum_k \binom{n - 1}{k - 1} \frac{V_k(x + k\alpha)}{x + k\alpha} \frac{V_{n-k}(y - k\alpha)}{y - k\alpha}.
    \end{aligned}$$
    [Special cases include Abel's binomial theorem, Eq. 1.2.6–(16); Rothe's identities 1.2.6–(26) and 1.2.6–(30); Torelli's sum, exercise 1.2.6–34.]

<!-- [Vol. 2 | Book Page 536 | PDF Page 548] -->

- **23.** $[HM35]$ (E. Jabotinsky.) Continuing in the same vein, suppose that $U = (u_{nk})$ is the power matrix of $U(z) = z + U_2 z^2 + \cdots\,$. Let $u_n = u_{n1} = n!\,U_n$.
  - **a)** Explain how to compute a matrix $\ln U$ so that the power matrix of $U^{[\alpha]}(z)$ is $\exp(\alpha \ln U) = I + \alpha \ln U + (\alpha \ln U)^2/2! + \cdots\,$.
  - **b)** Let $l_{nk}$ be the entry in row $n$ and column $k$ of $\ln U$, and let
    $$l_n = l_{n1}, \qquad L(z) = l_2 \frac{z^2}{2!} + l_3 \frac{z^3}{3!} + l_4 \frac{z^4}{4!} + \cdots.$$
    Prove that $l_{nk} = \binom{n}{k-1} l_{n+1-k}$ for $1 \le k \le n$. [*Hint:* $U^{[\epsilon]}(z) = z + \epsilon L(z) + O(\epsilon^2)$.]
  - **c)** Considering $U^{[\alpha]}(z)$ as a function of both $\alpha$ and $z$, prove that
    $$\frac{\partial}{\partial \alpha} U^{[\alpha]}(z) = L(z) \frac{\partial}{\partial z} U^{[\alpha]}(z) = L\bigl(U^{[\alpha]}(z)\bigr).$$
    (Consequently $L(z) = (l_k/k!)V(z)$, where $V(z)$ is the function in (27) and (28).)
  - **d)** Show that if $u_2 \ne 0$, the numbers $l_n$ can be computed from the recurrence
    $$l_2 = u_2, \qquad \sum_{k=2}^n \binom{n}{k} l_k u_{n+1-k} = \sum_{k=2}^n l_k u_{nk}.$$
    How would you use this recurrence when $u_2 = 0$?
  - **e)** Prove the identity
    $$u_n = \sum_{m=0}^{n-1} \frac{n!}{m!} \sum_{\substack{k_1 + \cdots + k_m = n + m - 1 \\ k_1, \dots, k_m \ge 2}} \frac{n_0}{k_1!} \frac{n_1}{k_2!} \cdots \frac{n_{m-1}}{k_m!} l_{k_1} l_{k_2} \dots l_{k_m},$$
    where $n_j = 1 + k_1 + \cdots + k_j - j$.

- **24.** $[HM25]$ Given the power series $U(z) = U_1 z + U_2 z^2 + \cdots,$ where $U_1$ is not a root of unity, let $U = (u_{nk})$ be the power matrix of $U(z)$.
  - **a)** Explain how to compute a matrix $\ln U$ so that the power matrix of $U^{[\alpha]}(z)$ is $\exp(\alpha \ln U) = I + \alpha \ln U + (\alpha \ln U)^2/2! + \cdots\,$.
  - **b)** Show that if $W(z)$ is not identically zero and if $U\bigl(W(z)\bigr) = W\bigl(U(z)\bigr)$, then $W(z) = U^{[\alpha]}(z)$ for some complex number $\alpha$.

- **25.** $[M24]$ If $U(z) = z + U_k z^k + U_{k+1} z^{k+1} + \cdots$ and $V(z) = z + V_l z^l + V_{l+1} z^{l+1} + \cdots,$ where $k \ge 2$, $l \ge 2$, $U_k \ne 0$, $V_l \ne 0$, and $U\bigl(V(z)\bigr) = V\bigl(U(z)\bigr)$, prove that we must have $k = l$ and $V(z) = U^{[\alpha]}(z)$ for $\alpha = V_k/U_k$.

- **26.** $[M22]$ Show that if $U(z) = U_0 + U_1 z + U_2 z^2 \cdots$ and $V(z) = V_1 z + V_2 z^2 + \cdots$ are power series with all coefficients 0 or 1, we can obtain the first $N$ coefficients of $U\bigl(V(z)\bigr) \bmod 2$ in $O(N^{1+\epsilon})$ steps, for any $\epsilon > 0$.

- **27.** $[M22]$ (D. Zeilberger.) Find a recurrence analogous to (9) for computing the coefficients of $W(z) = V(z)V(qz)\dots V(q^{m-1}z)$, given $q$, $m$, and the coefficients of $V(z) = 1 + V_1 z + V_2 z^2 + \cdots\,$. Assume that $q$ is not a root of unity.

- ► **28.** $[HM26]$ A *Dirichlet series* is a sum of the form $V(z) = V_1/1^z + V_2/2^z + V_3/3^z + \cdots$; the product $U(z)V(z)$ of two such series is the Dirichlet series $W(z)$ where
  $$W_n = \sum_{d \backslash n} U_d V_{n/d}.$$

<!-- [Vol. 2 | Book Page 537 | PDF Page 549] -->

  Ordinary power series are special cases of Dirichlet series, since we have $V_0 + V_1 z + V_2 z^2 + V_3 z^3 + \cdots = V_0/1^s + V_1/2^s + V_2/4^s + V_3/8^s + \cdots$ when $z = 2^{-s}$. In fact, Dirichlet series are essentially equivalent to power series $V(z_1, z_2, \dots)$ in arbitrarily many variables, where $z_k = p_k^{-s}$ and $p_k$ is the $k$th prime number.

  Find recurrence relations that generalize (9) and the formulas of exercise 4, assuming that a Dirichlet series $V(z)$ is given and that we want to calculate (a) $W(z) = V(z)^\alpha$ when $V_1 = 1$; (b) $W(z) = \exp V(z)$ when $V_1 = 0$; (c) $W(z) = \ln V(z)$ when $V_1 = 1$. [*Hint:* Let $t(n)$ be the total number of prime factors of $n$, including multiplicity, and let $\delta \sum_n V_n/n^z = \sum_n t(n)V_n/n^z$. Show that $\delta$ is analogous to a derivative; for example, $\delta e^{V(z)} = e^{V(z)} \delta V(z)$.]

> *It seems impossible that any thing*  
> *should really alter the series of things,*  
> *without the same power which first produced them.*  
> — EDWARD STILLINGFLEET, *Origines Sacræ*, 2:3:2 (1662)
