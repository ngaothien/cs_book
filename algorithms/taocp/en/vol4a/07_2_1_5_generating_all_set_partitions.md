<!-- [Vol. 4A | Book Page 415 | PDF Page 432] -->
<a id="page-415"></a>

#### 7.2.1.5. Generating all set partitions

Now let's shift gears and concentrate on a rather different kind of partition. The *partitions of a set* are the ways to regard that set as a union of nonempty, disjoint subsets called *blocks*. For example, we listed the five essentially different partitions of $\{1, 2, 3\}$ at the beginning of the previous section, in 7.2.1.4–(2) and 7.2.1.4–(4). Those five partitions can also be written more compactly in the form

$$123, \quad 12|3, \quad 13|2, \quad 1|23, \quad 1|2|3, \tag{1}$$

using a vertical line to separate one block from another. In this list the elements of each block could have been written in any order, and so could the blocks themselves, because '$13|2$' and '$31|2$' and '$2|13$' and '$2|31$' all represent the same partition. But we can standardize the representation by agreeing, for example,

<!-- [Vol. 4A | Book Page 416 | PDF Page 433] -->
<a id="page-416"></a>

to list the elements of each block in increasing order, and to arrange the blocks in increasing order of their smallest elements. With this convention the partitions of $\{1, 2, 3, 4\}$ are

$$\begin{gathered}
1234,\;\; 123|4,\;\; 124|3,\;\; 12|34,\;\; 12|3|4,\;\; 134|2,\;\; 13|24,\;\; 13|2|4, \\
14|23,\;\; 1|234,\;\; 1|23|4,\;\; 14|2|3,\;\; 1|24|3,\;\; 1|2|34,\;\; 1|2|3|4,
\end{gathered} \tag{2}$$

obtained by placing $4$ among the blocks of (1) in all possible ways.

Set partitions arise in many different contexts. Political scientists and economists, for example, often see them as "coalitions"; computer system designers may consider them to be "cache hit patterns" for memory accesses; poets know them as "rhyme schemes" (see exercises 34–37). We saw in Section 2.3.3 that any *equivalence relation* between objects — namely any binary relation that is reflexive, symmetric, and transitive — defines a partition of those objects into so-called "equivalence classes." Conversely, every set partition defines an equivalence relation: If $\Pi$ is a partition of $\{1, 2, \dots, n\}$ we can write

$$j \equiv k \quad (\text{modulo } \Pi) \tag{3}$$

whenever $j$ and $k$ belong to the same block of $\Pi$.

One of the most convenient ways to represent a set partition inside a computer is to encode it as a *restricted growth string*, namely as a string $a_1 a_2 \dots a_n$ of nonnegative integers in which we have

$$a_1 = 0 \quad\text{and}\quad a_{j+1} \le 1 + \max(a_1, \dots, a_j) \text{ for } 1 \le j < n. \tag{4}$$

The idea is to set $a_j = a_k$ if and only if $j \equiv k$, and to choose the smallest available number for $a_j$ whenever $j$ is smallest in its block. For example, the restricted growth strings for the fifteen partitions in (2) are respectively

$$\begin{gathered}
0000,\;\; 0001,\;\; 0010,\;\; 0011,\;\; 0012,\;\; 0100,\;\; 0101,\;\; 0102, \\
0110,\;\; 0111,\;\; 0112,\;\; 0120,\;\; 0121,\;\; 0122,\;\; 0123.
\end{gathered} \tag{5}$$

This convention suggests the following simple generation scheme, due to George Hutchinson [*CACM* **6** (1963), 613–614]:

**Algorithm H** (*Restricted growth strings in lexicographic order*). Given $n \ge 2$, this algorithm generates all partitions of $\{1, 2, \dots, n\}$ by visiting all strings $a_1 a_2 \dots a_n$ that satisfy the restricted growth condition (4). We maintain an auxiliary array $b_1 b_2 \dots b_n$, where $b_{j+1} = 1 + \max(a_1, \dots, a_j)$; the value of $b_n$ is actually kept in a separate variable, $m$, for efficiency.

- **H1.** [Initialize.] Set $a_1 \dots a_n \leftarrow 0\dots 0$, $b_1 \dots b_{n-1} \leftarrow 1\dots 1$, and $m \leftarrow 1$.
- **H2.** [Visit.] Visit the restricted growth string $a_1 \dots a_n$, which represents a partition into $m + [a_n = m]$ blocks. Then go to H4 if $a_n = m$.
- **H3.** [Increase $a_n$.] Set $a_n \leftarrow a_n + 1$ and return to H2.
- **H4.** [Find $j$.] Set $j \leftarrow n - 1$; then, while $a_j = b_j$, set $j \leftarrow j - 1$.

<!-- [Vol. 4A | Book Page 417 | PDF Page 434] -->
<a id="page-417"></a>

- **H5.** [Increase $a_j$.] Terminate if $j = 1$. Otherwise set $a_j \leftarrow a_j + 1$.
- **H6.** [Zero out $a_{j+1} \dots a_n$.] Set $m \leftarrow b_j + [a_j = b_j]$ and $j \leftarrow j + 1$. Then, while $j < n$, set $a_j \leftarrow 0$, $b_j \leftarrow m$, and $j \leftarrow j + 1$. Finally set $a_n \leftarrow 0$ and go back to H2. $\blacksquare$

Exercise 47 proves that steps H4–H6 are rarely necessary, and that the loops in H4 and H6 are almost always short. A linked-list variant of this algorithm appears in exercise 2.

**Gray codes for set partitions.** One way to pass quickly through all set partitions is to change just one digit of the restricted growth string $a_1 \dots a_n$ at each step, because a change to $a_j$ simply means that element $j$ moves from one block to another. An elegant way to arrange such a list was proposed by Gideon Ehrlich [*JACM* **20** (1973), 507–508]: We can successively append the digits

$$0,\; m,\; m - 1,\; \dots,\; 1 \qquad\text{or}\qquad 1,\; \dots,\; m - 1,\; m,\; 0 \tag{6}$$

to each string $a_1 \dots a_{n-1}$ in the list for partitions of $n - 1$ elements, where $m = 1 + \max(a_1, \dots, a_{n-1})$, alternating between the two cases. Thus the list '$00$, $01$' for $n = 2$ becomes '$000$, $001$, $011$, $012$, $010$' for $n = 3$; and that list becomes

$$\begin{gathered}
0000,\;\; 0001,\;\; 0011,\;\; 0012,\;\; 0010,\;\; 0110,\;\; 0112,\;\; 0111, \\
0121,\;\; 0122,\;\; 0123,\;\; 0120,\;\; 0100,\;\; 0102,\;\; 0101
\end{gathered} \tag{7}$$

when we extend it to the case $n = 4$. Exercise 14 shows that Ehrlich's scheme leads to a simple algorithm that achieves this Gray-code order without doing much more work than Algorithm H.

Suppose, however, that we aren't interested in *all* of the partitions; we might want only the ones that have exactly $m$ blocks. Can we run through this smaller collection of restricted growth strings, still changing only one digit at a time? Yes; a very pretty way to generate such a list has been discovered by Frank Ruskey [*Lecture Notes in Comp. Sci.* **762** (1993), 205–206]. He defined two such sequences, $A_{mn}$ and $A'_{mn}$, both of which start with the lexicographically smallest $m$-block string $0^{n-m}01\dots(m-1)$. The difference between them, if $n > m + 1$, is that $A_{mn}$ ends with $01\dots(m-1)0^{n-m}$ while $A'_{mn}$ ends with $0^{n-m-1}01\dots(m-1)0$. Here are Ruskey's recursive rules, when $1 < m < n$:

$$A_{m(n+1)} = \begin{cases}
A_{(m-1)n}(m - 1),\, A_{mn}^R(m - 1),\, \dots,\, A_{mn}^R 1,\, A_{mn}0, & \text{if } m \text{ is even;} \\
A'_{(m-1)n}(m - 1),\, A_{mn}(m - 1),\, \dots,\, A_{mn}^R 1,\, A_{mn}0, & \text{if } m \text{ is odd;}
\end{cases} \tag{8}$$

$$A'_{m(n+1)} = \begin{cases}
A'_{(m-1)n}(m - 1),\, A_{mn}(m - 1),\, \dots,\, A_{mn} 1,\, A_{mn}^R 0, & \text{if } m \text{ is even;} \\
A_{(m-1)n}(m - 1),\, A_{mn}^R(m - 1),\, \dots,\, A_{mn} 1,\, A_{mn}^R 0, & \text{if } m \text{ is odd.}
\end{cases} \tag{9}$$

(In other words, we begin with either $A_{(m-1)n}(m - 1)$ or $A'_{(m-1)n}(m - 1)$ and then use either $A_{mn}^R j$ or $A_{mn} j$, alternately, as $j$ decreases from $m - 1$ to $0$.) Of course the base cases are simply one-element lists,

$$A_{1n} = A'_{1n} = \{0^n\} \qquad\text{and}\qquad A_{nn} = \{01\dots(n - 1)\}. \tag{10}$$

<!-- [Vol. 4A | Book Page 418 | PDF Page 435] -->
<a id="page-418"></a>

With these definitions the $\left\{\begin{smallmatrix} 5 \\ 3 \end{smallmatrix}\right\} = 25$ partitions of $\{1, 2, 3, 4, 5\}$ into three blocks are

$$\begin{gathered}
00012,\;\; 00112,\;\; 01112,\;\; 01012,\;\; 01002,\;\; 01102,\;\; 00102, \\
00122,\;\; 01122,\;\; 01022,\;\; 01222,\;\; 01212,\;\; 01202, \\
01201,\;\; 01211,\;\; 01221,\;\; 01021,\;\; 01121,\;\; 00121, \\
00120,\;\; 01120,\;\; 01020,\;\; 01220,\;\; 01210,\;\; 01200.
\end{gathered} \tag{11}$$

(See exercise 17 for an efficient implementation.)

In Ehrlich's scheme (7) the rightmost digits of $a_1 \dots a_n$ vary most rapidly, but in Ruskey's scheme most of the changes occur near the left. In both cases, however, each step affects just one digit $a_j$, and the changes are quite simple: Either $a_j$ changes by $\pm 1$, or it jumps between the two extreme values $0$ and $1 + \max(a_1, \dots, a_{j-1})$. Under the same constraints, the sequence $A'_{1n}$, $A'_{2n}$, $\dots$, $A'_{nn}$ runs through *all* partitions, in increasing order of the number of blocks.

**The number of set partitions.** We've seen that there are $5$ partitions of $\{1, 2, 3\}$ and $15$ of $\{1, 2, 3, 4\}$. A quick way to compute these counts was discovered by C. S. Peirce, who presented the following triangle of numbers in the *American Journal of Mathematics* **3** (1880), page 48:

$$\begin{array}{cccccc}
1 \\
2 & 1 \\
5 & 3 & 2 \\
15 & 10 & 7 & 5 \\
52 & 37 & 27 & 20 & 15 \\
203 & 151 & 114 & 87 & 67 & 52
\end{array} \tag{12}$$

Here the entries $\varpi_{n1}$, $\varpi_{n2}$, $\dots$, $\varpi_{nn}$ of the $n$th row obey the simple recurrence

$$\varpi_{nk} = \varpi_{(n-1)k} + \varpi_{n(k+1)} \text{ if } 1 \le k < n; \qquad \varpi_{nn} = \varpi_{(n-1)1} \text{ if } n > 1; \tag{13}$$

and $\varpi_{11} = 1$. Peirce's triangle has many remarkable properties, some of which are surveyed in exercises 26–31. For example, $\varpi_{nk}$ is the number of partitions of $\{1, 2, \dots, n\}$ in which $k$ is the smallest of its block.

The entries on the diagonal and in the first column of Peirce's triangle, which tell us the total number of set partitions, are commonly known as *Bell numbers*, because E. T. Bell wrote several influential papers about them [*AMM* **41** (1934), 411–419; *Annals of Math.* (2) **35** (1934), 258–277; **39** (1938), 539–557]. We shall denote Bell numbers by $\varpi_n$, following the lead of Louis Comtet, in order to avoid confusion with the Bernoulli numbers $B_n$. The first few cases are

$$\begin{array}{rccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
\varpi_n = & 1 & 1 & 2 & 5 & 15 & 52 & 203 & 877 & 4140 & 21147 & 115975 & 678570 & 4213597
\end{array}$$

Notice that this sequence grows rapidly, but not as fast as $n!$; we will prove below that $\varpi_n = \Theta(n / \log n)^n$.

The Bell numbers $\varpi_n = \varpi_{n1}$ for $n \ge 0$ must satisfy the recurrence formula

$$\varpi_{n+1} = \varpi_n + \binom{n}{1}\varpi_{n-1} + \binom{n}{2}\varpi_{n-2} + \cdots = \sum_k \binom{n}{k}\varpi_{n-k}, \tag{14}$$

<!-- [Vol. 4A | Book Page 419 | PDF Page 436] -->
<a id="page-419"></a>

because every partition of $\{1, \dots, n + 1\}$ is obtained by choosing $k$ elements of $\{1, \dots, n\}$ to put in the block containing $n + 1$ and by partitioning the remaining elements in $\varpi_{n-k}$ ways, for some $k$. This recurrence, found by Yoshisuke Matsunaga in the 18th century (see Section 7.2.1.7), leads to a nice generating function,

$$\Pi(z) = \sum_{n=0}^\infty \varpi_n \frac{z^n}{n!} = e^{e^z - 1}, \tag{15}$$

discovered by W. A. Whitworth [*Choice and Chance*, 3rd edition (1878), 3.XXIV]. For if we multiply both sides of (14) by $z^n/n!$ and sum on $n$ we get

$$\Pi'(z) = \sum_{n=0}^\infty \varpi_{n+1} \frac{z^n}{n!} = \left(\sum_{k=0}^\infty \frac{z^k}{k!}\right)\left(\sum_{m=0}^\infty \varpi_m \frac{z^m}{m!}\right) = e^z \Pi(z),$$

and (15) is the solution to this differential equation with $\Pi(0) = 1$.

The numbers $\varpi_n$ had been studied for many years because of their curious properties related to this formula, long before Whitworth pointed out their combinatorial connection with set partitions. For example, we have

$$\varpi_n = \frac{n!}{e}\,[z^n]\,e^{e^z} = \frac{n!}{e}\,[z^n]\sum_{k=0}^\infty \frac{e^{kz}}{k!} = \frac{1}{e}\sum_{k=0}^\infty \frac{k^n}{k!} \tag{16}$$

[*Mat. Sbornik* **3** (1868), 62; **4** (1869), 39; G. Dobiński, *Archiv der Math. und Physik* **61** (1877), 333–336; **63** (1879), 108–110]. Christian Kramp discussed the expansion of $e^{e^z}$ in *Der polynomische Lehrsatz*, ed. by C. F. Hindenburg (Leipzig: 1796), 112–113; he mentioned two ways to compute the coefficients, namely either to use (14) or to use a summation of $p(n)$ terms, one for each ordinary partition of $n$. (See Arbogast's formula, exercise 1.2.5–21. Kramp, who came close to discovering that formula, seemed to prefer his partition-based method, not realizing that it would require more than polynomial time as $n$ got larger and larger; and he computed $116015$, not $115975$, for the coefficient of $z^{10}$.)

**\*Asymptotic estimates.** We can learn how fast $\varpi_n$ grows by using one of the most basic principles of complex residue theory: If the power series $\sum_{k=0}^\infty a_k z^k$ converges whenever $|z| < r$, then

$$a_{n-1} = \frac{1}{2\pi i} \oint \frac{a_0 + a_1 z + a_2 z^2 + \cdots}{z^n}\,dz, \tag{17}$$

if the integral is taken along a simple closed path that goes counterclockwise around the origin and stays inside the circle $|z| = r$. Let $f(z) = \sum_{k=0}^\infty a_k z^{k-n}$ be the integrand. We're free to choose any such path, but special techniques often apply when the path goes through a point $z_0$ at which the derivative $f'(z_0)$ is zero, because we have

$$f(z_0 + \epsilon e^{i\theta}) = f(z_0) + \frac{f''(z_0)}{2} \epsilon^2 e^{2i\theta} + O(\epsilon^3) \tag{18}$$

in the vicinity of such a point. If, for example, $f(z_0)$ and $f''(z_0)$ are real and positive, say $f(z_0) = u$ and $f''(z_0) = 2v$, this formula says that the value of

<!-- [Vol. 4A | Book Page 420 | PDF Page 437] -->
<a id="page-420"></a>

![Fig. 53. The behavior of an analytic function near a saddle point.](../../assets/vol4a/fig_07_53_saddle_point.png)

**Fig. 53.** The behavior of an analytic function near a saddle point.

$f(z_0 \pm \epsilon)$ is approximately $u + v\epsilon^2$ while $f(z_0 \pm i\epsilon)$ is approximately $u - v\epsilon^2$. If $z$ moves from $z_0 - i\epsilon$ to $z_0 + i\epsilon$, the value of $f(z)$ rises to a maximum value $u$, then falls again; but the larger value $u + v\epsilon^2$ occurs both to the left and to the right of this path. In other words, a mountaineer who goes hiking on the complex plane, when the altitude at point $z$ is $\Re f(z)$, encounters a "pass" at $z_0$; the terrain looks like a saddle at that point. The overall integral of $f(z)$ will be the same if taken around any path, but a path that doesn't go through the pass won't be as nice because it will have to cancel out some higher values of $f(z)$ that could have been avoided. Therefore we tend to get best results by choosing a path that goes through $z_0$, in the direction of increasing imaginary part. This important technique, due to P. Debye [*Math. Annalen* **67** (1909), 535–558], is called the "saddle point method."

Let's get familiar with the saddle point method by starting with an example for which we already know the answer:

$$\frac{1}{(n - 1)!} = \frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz. \tag{19}$$

Our goal is to find a good approximation for the value of the integral on the right when $n$ is large. It will be convenient to deal with $f(z) = e^z / z^n$ by writing it as $e^{g(z)}$ where $g(z) = z - n \ln z$; then the saddle point occurs where $g'(z_0) = 1 - n/z_0$ is zero, namely at $z_0 = n$. If $z = n + it$ we have

$$\begin{aligned}
g(z) &= g(n) + \sum_{k=2}^\infty \frac{g^{(k)}(n)}{k!} (it)^k \\
&= n - n \ln n - \frac{t^2}{2n} + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{it^5}{5n^4} + \cdots
\end{aligned}$$

because $g^{(k)}(z) = (-1)^k (k - 1)!\,n / z^k$ when $k \ge 2$. Let's integrate $f(z)$ on a rectangular path from $n - im$ to $n + im$ to $-n + im$ to $-n - im$ to $n - im$:

$$\begin{aligned}
\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz &= \frac{1}{2\pi} \int_{-m}^m f(n + it)\,dt + \frac{1}{2\pi i} \int_n^{-n} f(t + im)\,dt \\
&\qquad\qquad + \frac{1}{2\pi} \int_m^{-m} f(-n + it)\,dt + \frac{1}{2\pi i} \int_{-n}^n f(t - im)\,dt.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 421 | PDF Page 438] -->
<a id="page-421"></a>

Clearly $|f(z)| \le 2^{-n} f(n)$ on the last three sides of this path if we choose $m = 2n$, because $|e^z| = e^{\Re z}$ and $|z| \ge \max(|\Re z|, |\Im z|)$; so we're left with

$$\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz = \frac{1}{2\pi} \int_{-m}^m e^{g(n + it)}\,dt + O\!\left(\frac{n e^n}{2^n n^n}\right).$$

Now we fall back on a technique that we've used several times before — for example to derive Eq. 5.1.4–(53): If $\hat{f}(t)$ is a good approximation to $f(t)$ when $t \in A$, and if the sums $\sum_{t \in B} |f(t)|$ and $\sum_{t \in C} |\hat{f}(t)|$ are both small, then $\sum_{t \in A \cup C} \hat{f}(t)$ is a good approximation to $\sum_{t \in A \cup B} f(t)$. The same idea applies to integrals as well as sums. [This general method, introduced by Laplace in 1782, is often called "trading tails"; see *CMath* §9.4.] If $|t| \le n^{1/2+\epsilon}$ we have

$$\begin{aligned}
e^{g(n + it)} &= \exp\!\left(g(n) - \frac{t^2}{2n} + \frac{it^3}{3n^2} + \cdots\right) \\
&= \frac{e^n}{n^n} \exp\!\left(-\frac{t^2}{2n} + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} + O(n^{5\epsilon - 3/2})\right) \\
&= \frac{e^n}{n^n} e^{-t^2/(2n)} \left(1 + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{t^6}{18n^4} + O(n^{9\epsilon - 3/2})\right).
\end{aligned}$$

And when $|t| > n^{1/2+\epsilon}$ we have

$$|e^{g(n + it)}| < |f(n + i n^{1/2+\epsilon})| = \frac{e^n}{n^n} \exp\!\left(-\frac{n}{2} \ln(1 + n^{2\epsilon - 1})\right) = O\!\left(\frac{e^{n - n^{2\epsilon}/2}}{n^n}\right).$$

Furthermore the incomplete gamma function

$$\int_{n^{1/2+\epsilon}}^\infty e^{-t^2/(2n)} t^k\,dt = 2^{(k-1)/2} n^{(k+1)/2}\,\Gamma\!\left(\frac{k + 1}{2},\, \frac{n^{2\epsilon}}{2}\right) = O(n^{O(1)} e^{-n^{2\epsilon}/2})$$

is negligible. Thus we can trade tails and obtain the approximation

$$\begin{aligned}
\frac{1}{2\pi i} \oint \frac{e^z}{z^n}\,dz &= \frac{e^n}{2\pi n^n} \int_{-\infty}^\infty e^{-t^2/(2n)} \left(1 + \frac{it^3}{3n^2} + \frac{t^4}{4n^3} - \frac{t^6}{18n^4} + O(n^{9\epsilon - 3/2})\right) dt \\
&= \frac{e^n}{2\pi n^n} \left(I_0 + \frac{i}{3n^2} I_3 + \frac{1}{4n^3} I_4 - \frac{1}{18n^4} I_6 + O(n^{9\epsilon - 3/2})\right),
\end{aligned}$$

where $I_k = \int_{-\infty}^\infty e^{-t^2/(2n)} t^k\,dt$. Of course $I_k = 0$ when $k$ is odd. Otherwise we can evaluate $I_k$ by using the well-known fact that

$$\int_{-\infty}^\infty e^{-at^2} t^{2l}\,dt = \frac{\Gamma\bigl((2l + 1)/2\bigr)}{a^{(2l+1)/2}} = \frac{\sqrt{2\pi}}{(2a)^{(2l+1)/2}} \prod_{j=1}^l (2j - 1) \tag{20}$$

when $a > 0$; see exercise 39. Putting everything together gives us, for all $\epsilon > 0$, the asymptotic estimate

$$\frac{1}{(n - 1)!} = \frac{e^n}{\sqrt{2\pi}\,n^{n-1/2}} \left(1 + 0 + \frac{3}{4n} - \frac{15}{18n} + O(n^{9\epsilon - 2})\right); \tag{21}$$

this result agrees perfectly with Stirling's approximation, which we derived by quite different methods in 1.2.11.2–(19). Further terms in the expansion of

<!-- [Vol. 4A | Book Page 422 | PDF Page 439] -->
<a id="page-422"></a>

$g(n + it)$ would allow us to prove that the true error in (21) is only $O(n^{-2})$, because the same procedure yields an asymptotic series of the general form $e^n / (\sqrt{2\pi}\,n^{n-1/2})\bigl(1 + c_1/n + c_2/n^2 + \cdots + c_m/n^m + O(n^{-m-1})\bigr)$ for all $m$.

Our derivation of this result has glossed over an important technicality: The function $\ln z$ is not single-valued along the path of integration, because it grows by $2\pi i$ when we loop around the origin. Indeed, this fact underlies the basic mechanism that makes the residue theorem work. But our reasoning was valid because the ambiguity of the logarithm does not affect the integrand $f(z) = e^z / z^n$ when $n$ is an integer. Furthermore, if $n$ were not an integer, we could have adapted the argument and kept it rigorous by choosing to carry out the integral (19) along a path that starts at $-\infty$, circles the origin counterclockwise and returns to $-\infty$. That would have given us Hankel's integral for the gamma function, Eq. 1.2.5–(17); we could thereby have derived the asymptotic formula

$$\frac{1}{\Gamma(x)} = \frac{1}{2\pi i} \oint \frac{e^z}{z^x}\,dz = \frac{e^x}{\sqrt{2\pi}\,x^{x-1/2}} \left(1 - \frac{1}{12x} + O(x^{-2})\right), \tag{22}$$

valid for all real $x$ as $x \to \infty$.

So the saddle point method seems to work — although it isn't the simplest way to get this particular result. Let's apply it now to deduce the approximate size of the Bell numbers:

$$\frac{\varpi_{n-1}}{(n - 1)!} = \frac{1}{2\pi i e} \oint e^{g(z)}\,dz, \qquad g(z) = e^z - n \ln z. \tag{23}$$

A saddle point for the new integrand occurs at the point $z_0 = \xi > 0$, where

$$\xi e^\xi = n. \tag{24}$$

(We should actually write $\xi(n)$ to indicate that $\xi$ depends on $n$; but that would clutter up the formulas below.) Let's assume for the moment that a little bird has told us the value of $\xi$. Then we want to integrate on a path where $z = \xi + it$, and we have

$$g(\xi + it) = e^\xi - n\left(\ln\xi - \frac{(it)^2}{2!} \frac{\xi + 1}{\xi^2} - \frac{(it)^3}{3!} \frac{\xi^2 - 2!}{\xi^3} - \frac{(it)^4}{4!} \frac{\xi^3 + 3!}{\xi^4} + \cdots\right).$$

By integrating on a suitable rectangular path, we can prove as above that the integral in (23) is well approximated by

$$\int_{-n^{\epsilon - 1/2}}^{n^{\epsilon - 1/2}} e^{g(\xi) - na_2 t^2 - nia_3 t^3 + na_4 t^4 + \cdots}\,dt, \qquad a_k = \frac{\xi^{k-1} + (-1)^k (k - 1)!}{k!\,\xi^k}; \tag{25}$$

see exercise 43. Noting that $a_k t^k$ is $O(n^{k\epsilon - k/2})$ inside this integral, we obtain an asymptotic expansion of the form

$$\varpi_{n-1} = \frac{e^{e^\xi - 1}(n - 1)!}{\xi^{n-1}\sqrt{2\pi n(\xi + 1)}} \left(1 + \frac{b_1}{n} + \frac{b_2}{n^2} + \cdots + \frac{b_m}{n^m} + O\!\left(\frac{\log n}{n}\right)^{m+1}\right), \tag{26}$$

<!-- [Vol. 4A | Book Page 423 | PDF Page 440] -->
<a id="page-423"></a>

where $(\xi + 1)^{3k} b_k$ is a polynomial of degree $4k$ in $\xi$. (See exercise 44.) For example,

$$b_1 = -\frac{2\xi^4 - 3\xi^3 - 20\xi^2 - 18\xi + 2}{24(\xi + 1)^3}; \tag{27}$$

$$b_2 = \frac{4\xi^8 - 156\xi^7 - 695\xi^6 - 696\xi^5 + 1092\xi^4 + 2916\xi^3 + 1972\xi^2 - 72\xi + 4}{1152(\xi + 1)^6}. \tag{28}$$

Stirling's approximation (21) can be used in (26) to prove that

$$\varpi_{n-1} = \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \xi - \frac{1}{2}\ln(\xi + 1) - 1 - \frac{\xi}{12n} + O\!\left(\frac{\log n}{n}\right)^2\right); \tag{29}$$

and exercise 45 proves the similar formula

$$\varpi_n = \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{1}{2}\ln(\xi + 1) - 1 - \frac{\xi}{12n} + O\!\left(\frac{\log n}{n}\right)^2\right). \tag{30}$$

Consequently we have $\varpi_n / \varpi_{n-1} \approx e^\xi = n/\xi$. More precisely,

$$\frac{\varpi_{n-1}}{\varpi_n} = \frac{\xi}{n}\left(1 + O\!\left(\frac{1}{n}\right)\right). \tag{31}$$

But what is the asymptotic value of $\xi$? The definition (24) implies that

$$\begin{aligned}
\xi = \ln n - \ln\xi &= \ln n - \ln(\ln n - \ln\xi) \\
&= \ln n - \ln\ln n + O\!\left(\frac{\log\log n}{\log n}\right);
\end{aligned} \tag{32}$$

and we can go on in this vein, as shown in exercise 49. But the asymptotic series for $\xi$ developed in this way never gives better accuracy than $O\bigl(1/(\log n)^m\bigr)$ for larger and larger $m$; so it is hugely inaccurate when multiplied by $n$ in formula (29) for $\varpi_{n-1}$ or formula (30) for $\varpi_n$.

Thus if we want to use (29) or (30) to calculate good numerical approximations to Bell numbers, our best strategy is to start by computing a good numerical value for $\xi$, without using a slowly convergent series. Newton's rootfinding method, discussed in the remarks preceding Algorithm 4.7N, yields the efficient iterative scheme

$$\xi_0 = \ln n, \qquad \xi_{k+1} = \frac{\xi_k}{\xi_k + 1}(1 + \xi_0 - \ln\xi_k), \tag{33}$$

which converges rapidly to the correct value. For example, when $n = 100$ the fifth iterate

$$\xi_5 = 3.38563\,01402\,90050\,18488\,82443\,64529\,72686\,74917- \tag{34}$$

is already correct to 40 decimal places. Using this value in (29) gives us successive approximations

$$(1.6176088053\dots,\, 1.6187421339\dots,\, 1.6187065391\dots,\, 1.6187060254\dots) \times 10^{114}$$

when we take terms up to $1$, $b_1/n$, $b_2/n^2$, $b_3/n^3$ into account; the true value of $\varpi_{99}$ is the 115-digit integer $16187060274460\dots 20741$.

<!-- [Vol. 4A | Book Page 424 | PDF Page 441] -->
<a id="page-424"></a>

![Fig. 54. The Stirling numbers {100 m} are greatest near m = 28 and m = 29.](../../assets/vol4a/fig_07_54_stirling_histogram.png)

**Fig. 54.** The Stirling numbers $\left\{\begin{smallmatrix} 100 \\ m \end{smallmatrix}\right\}$ are greatest near $m = 28$ and $m = 29$.

Now that we know the number of set partitions $\varpi_n$, let's try to figure out how many of them have exactly $m$ blocks. It turns out that nearly all partitions of $\{1, \dots, n\}$ have roughly $n/\xi = e^\xi$ blocks, with about $\xi$ elements per block. For example, Fig. 54 shows a histogram of the Stirling numbers $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ when $n = 100$; in that case $e^\xi \approx 29.54$.

We can investigate the size of $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ by applying the saddle point method to formula 1.2.9–(23), which states that

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{n!}{m!}\,[z^n]\,(e^z - 1)^m = \frac{n!}{m!} \frac{1}{2\pi i} \oint e^{m \ln(e^z - 1) - (n + 1)\ln z}\,dz. \tag{35}$$

Let $\alpha = (n + 1)/m$. The function $g(z) = \alpha^{-1}\ln(e^z - 1) - \ln z$ has a saddle point at $\sigma > 0$ when

$$\frac{\sigma}{1 - e^{-\sigma}} = \alpha. \tag{36}$$

Notice that $\alpha > 1$ for $1 \le m \le n$. This special value $\sigma$ is given by

$$\sigma = \alpha - \beta, \qquad \beta = T(\alpha e^{-\alpha}), \tag{37}$$

where $T$ is the tree function of Eq. 2.3.4.4–(30). Indeed, $\beta$ is the value between $0$ and $1$ for which we have

$$\beta e^{-\beta} = \alpha e^{-\alpha}; \tag{38}$$

the function $x e^{-x}$ increases from $0$ to $e^{-1}$ when $x$ increases from $0$ to $1$, then it decreases to $0$ again. Therefore $\beta$ is uniquely defined, and we have

$$e^\sigma = \frac{\alpha}{\beta}. \tag{39}$$

All such pairs $\alpha$ and $\beta$ are obtainable by using the inverse formulas

$$\alpha = \frac{\sigma e^\sigma}{e^\sigma - 1}, \qquad \beta = \frac{\sigma}{e^\sigma - 1}; \tag{40}$$

for example, the values $\alpha = \ln 4$ and $\beta = \ln 2$ correspond to $\sigma = \ln 2$.

We can show as above that the integral in (35) is asymptotically equivalent to an integral of $e^{(n+1)g(z)}\,dz$ over the path $z = \sigma + it$. (See exercise 58.) Exercise 56

<!-- [Vol. 4A | Book Page 425 | PDF Page 442] -->
<a id="page-425"></a>

proves that the Taylor series about $z = \sigma$,

$$g(\sigma + it) = g(\sigma) - \frac{t^2(1 - \beta)}{2\sigma^2} - \sum_{k=3}^\infty \frac{(it)^k}{k!} g^{(k)}(\sigma), \tag{41}$$

has the property that

$$|g^{(k)}(\sigma)| < 2(k - 1)!\,(1 - \beta)/\sigma^k \qquad \text{for all } k > 0. \tag{42}$$

Therefore we can conveniently remove a factor of $N = (n + 1)(1 - \beta)$ from the power series $(n + 1)g(z)$, and the saddle point method leads to the formula

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{n!}{m!} \frac{1}{(\alpha - \beta)^{n-m} \beta^m \sqrt{2\pi N}} \left(1 + \frac{b_1}{N} + \frac{b_2}{N^2} + \cdots + \frac{b_l}{N^l} + O\!\left(\frac{1}{N^{l+1}}\right)\right) \tag{43}$$

as $N \to \infty$, where $(1 - \beta)^{2k} b_k$ is a polynomial in $\alpha$ and $\beta$. (The quantity $(\alpha - \beta)^{n-m}\beta^m$ in the denominator comes from the fact that $(e^\sigma - 1)^m / \sigma^n = (\alpha/\beta - 1)^m / (\alpha - \beta)^n$, by (37) and (39).) For example,

$$b_1 = \frac{6 - \beta^3 - 4\alpha\beta^2 - \alpha^2\beta}{8(1 - \beta)} - \frac{5(2 - \beta^2 - \alpha\beta)^2}{24(1 - \beta)^2}. \tag{44}$$

Exercise 57 proves that $N \to \infty$ if and only if $n - m \to \infty$. An asymptotic expansion for $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ similar to (43), but somewhat more complicated, was first obtained by Leo Moser and Max Wyman, *Duke Math. J.* **25** (1957), 29–43.

Formula (43) looks a bit scary because it is designed to apply over the entire range of block counts $m$. Significant simplifications are possible when $m$ is relatively small or relatively large (see exercises 60 and 61); but the simplified formulas don't give accurate results in the important cases when $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ is largest. Let's look at those crucial cases more closely now, so that we can account for the sharp peak illustrated in Fig. 54.

Let $\xi e^\xi = n$ as in (24), and suppose $m = \exp(\xi + r/\sqrt{n}) = n e^{r/\sqrt{n}}/\xi$; we will assume that $|r| \le n^\epsilon$, so that $m$ is near $e^\xi$. The leading term of (43) can be rewritten

$$\begin{aligned}
&\frac{n!}{m!} \frac{1}{(\alpha - \beta)^{n-m} \beta^m \sqrt{2\pi(n + 1)(1 - \beta)}} = \\
&\qquad\qquad\qquad \frac{m^n}{m!} \frac{(n + 1)!}{(n + 1)^{n+1}} \frac{e^{n+1}}{\sqrt{2\pi(n + 1)}} \left(1 - \frac{\beta}{\alpha}\right)^{m-n} \frac{e^{-\beta m}}{\sqrt{1 - \beta}},
\end{aligned} \tag{45}$$

and Stirling's approximation for $(n + 1)!$ is evidently ripe for cancellation in the midst of this expression. With the help of computer algebra we find

$$\begin{aligned}
\frac{m^n}{m!} &= \frac{1}{\sqrt{2\pi}} \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{1}{2}\left(\xi + r^2 + \frac{r^2}{\xi}\right)\right. \\
&\qquad\qquad\qquad\qquad\qquad \left. - \left(\frac{r}{2} + \frac{r^3}{6} + \frac{r^3}{3\xi}\right)\frac{1}{\sqrt{n}} + O(n^{4\epsilon - 1})\right);
\end{aligned}$$

<!-- [Vol. 4A | Book Page 426 | PDF Page 443] -->
<a id="page-426"></a>

and the relevant quantities related to $\alpha$ and $\beta$ are

$$\begin{aligned}
\frac{\beta}{\alpha} &= \frac{\xi}{n} + \frac{r\xi^2}{n\sqrt{n}} + O(\xi^3 n^{2\epsilon - 2}); \\
e^{-\beta m} &= \exp\!\left(-\xi - \frac{r\xi^2}{\sqrt{n}} + O(\xi^3 n^{2\epsilon - 1})\right); \\
\left(1 - \frac{\beta}{\alpha}\right)^{m-n} &= \exp\!\left(\xi - 1 + \frac{r(\xi^2 - \xi - 1)}{\sqrt{n}} + O(\xi^3 n^{2\epsilon - 1})\right).
\end{aligned}$$

Therefore the overall result is

$$\begin{aligned}
\left\{ \begin{matrix} n \\ e^{\xi + r/\sqrt{n}} \end{matrix} \right\} &= \frac{1}{\sqrt{2\pi}} \exp\!\left(n\left(\xi - 1 + \frac{1}{\xi}\right) - \frac{\xi}{2} - 1\right. \\
&\qquad \left. - \frac{\xi + 1}{2\xi} \left(r + \frac{3\xi(2\xi + 3) + (\xi + 2)r^2}{6(\xi + 1)\sqrt{n}}\right)^2 + O(\xi^3 n^{4\epsilon - 1})\right).
\end{aligned} \tag{46}$$

The squared expression on the last line is zero when

$$r = -\frac{\xi(2\xi + 3)}{2(\xi + 1)\sqrt{n}} + O(\xi^2 n^{-3/2});$$

thus the maximum occurs when the number of blocks is

$$m = \frac{n}{\xi} - \frac{3 + 2\xi}{2 + 2\xi} + O\!\left(\frac{\xi}{n}\right). \tag{47}$$

By comparing (46) to (30) we see that the largest Stirling number $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ for a given value of $n$ is approximately equal to $\xi \varpi_n / \sqrt{2\pi n}$.

The saddle point method applies to problems that are considerably more difficult than the ones we have considered here. Excellent expositions of advanced techniques can be found in several books: N. G. de Bruijn, *Asymptotic Methods in Analysis* (1958), Chapters 5 and 6; F. W. J. Olver, *Asymptotics and Special Functions* (1974), Chapter 4; R. Wong, *Asymptotic Approximations of Integrals* (2001), Chapters 2 and 7.

**\*Random set partitions.** The sizes of blocks in a partition of $\{1, \dots, n\}$ constitute by themselves an ordinary partition of the number $n$. Therefore we might wonder what sort of partition they are likely to be. Figure 50 in Section 7.2.1.4 showed the result of superimposing the Ferrers diagrams of all $p(25) = 1958$ partitions of $25$; those partitions tended to follow the symmetrical curve of Eq. 7.2.1.4–(49). By contrast, Fig. 55 shows what happens when we superimpose the corresponding diagrams of all $\varpi_{25} \approx 4.6386 \times 10^{18}$ partitions of the set $\{1, \dots, 25\}$. Evidently the "shape" of a random set partition is quite different from the shape of a random integer partition.

This change is due to the fact that some integer partitions occur only a few times as block sizes of set partitions, while others are extremely common. For example, the partition $n = 1 + 1 + \cdots + 1$ arises in only one way, but if $n$ is

<!-- [Vol. 4A | Book Page 427 | PDF Page 444] -->
<a id="page-427"></a>

![Fig. 55. The shape of a random set partition when n = 25.](../../assets/vol4a/fig_07_55_random_set_partition_shape.png)

**Fig. 55.** The shape of a random set partition when $n = 25$.

even the partition $n = 2 + 2 + \cdots + 2$ arises in $(n - 1)(n - 3)\dots(1)$ ways. When $n = 25$, the integer partition

$$25 = 4 + 4 + 3 + 3 + 3 + 2 + 2 + 2 + 1 + 1$$

actually occurs in more than $2\%$ of all possible set partitions. (This particular partition turns out to be most common in the case $n = 25$. The answer to exercise 1.2.5–21 explains that exactly

$$\frac{n!}{c_1!\,1!^{c_1}\,c_2!\,2!^{c_2}\dots c_n!\,n!^{c_n}} \tag{48}$$

set partitions correspond to the integer partition $n = c_1 \cdot 1 + c_2 \cdot 2 + \cdots + c_n \cdot n$.)

We can easily determine the average number of $k$-blocks in a random partition of $\{1, \dots, n\}$: If we write out all $\varpi_n$ of the possibilities, every particular $k$-element block occurs exactly $\varpi_{n-k}$ times. Therefore the average number is

$$\binom{n}{k} \frac{\varpi_{n-k}}{\varpi_n}. \tag{49}$$

An extension of Eq. (31) above, proved in exercise 64, shows moreover that

$$\frac{\varpi_{n-k}}{\varpi_n} = \left(\frac{\xi}{n}\right)^k \left(1 + \frac{k\xi(k\xi + k + 1)}{2(\xi + 1)^2 n} + O\!\left(\frac{k^3}{n^2}\right)\right) \qquad \text{if } k \le n^{2/3}, \tag{50}$$

where $\xi$ is defined in (24). Therefore if, say, $k \le n^\epsilon$, formula (49) simplifies to

$$\frac{n^{\underline{k}}}{k!} \left(\frac{\xi}{n}\right)^k \left(1 + O\!\left(\frac{1}{n}\right)\right) = \frac{\xi^k}{k!} \bigl(1 + O(n^{2\epsilon - 1})\bigr). \tag{51}$$

There are, on average, about $\xi$ blocks of size $1$, and $\xi^2/2!$ blocks of size $2$, etc.

The variance of these quantities is small (see exercise 65), and it turns out that a random partition behaves essentially as if the number of $k$-blocks were a Poisson deviate with mean $\xi^k/k!$. The smooth curve shown in Fig. 55 runs through the points $\bigl(f(k), k\bigr)$ in Ferrers-like coordinates, where

$$f(k) = \xi^{k+1}/(k + 1)! + \xi^{k+2}/(k + 2)! + \xi^{k+3}/(k + 3)! + \cdots \tag{52}$$

<!-- [Vol. 4A | Book Page 428 | PDF Page 445] -->
<a id="page-428"></a>

is the approximate distance from the top line corresponding to block size $k \ge 0$. (This curve becomes more nearly vertical when $n$ is larger.)

The largest block tends to contain approximately $e\xi$ elements. Furthermore, the probability that the block containing element $1$ has size less than $\xi + a\sqrt{\xi}$ approaches the probability that a normal deviate is less than $a$. [See John Haigh, *J. Combinatorial Theory* **A13** (1972), 287–295; V. N. Sachkov, *Probabilistic Methods in Combinatorial Analysis* (1997), Chapter 4, translated from a Russian book published in 1978; Yu. Yakubovich, *J. Mathematical Sciences* **87** (1997), 4124–4137, translated from a Russian paper published in 1995; B. Pittel, *J. Combinatorial Theory* **A79** (1997), 326–359.]

A nice way to generate random partitions of $\{1, 2, \dots, n\}$ was introduced by A. J. Stam in the *Journal of Combinatorial Theory* **A35** (1983), 231–240: Let $M$ be a random integer that takes the value $m$ with probability

$$p_m = \frac{m^n}{e\,m!\,\varpi_n}; \tag{53}$$

these probabilities sum to $1$ because of (16). Once $M$ has been chosen, generate a random $n$-tuple $X_1 X_2 \dots X_n$, where each $X_j$ is uniformly and independently distributed between $0$ and $M - 1$. Then let $i \equiv j$ in the partition if and only if $X_i = X_j$. This procedure works because each set partition that has $k$ blocks is obtained with probability $\sum_{m \ge 0} (m^{\underline{k}} / m^n) p_m = 1/\varpi_n$.

For example, if $n = 25$ we have

$$\begin{array}{llll}
p_4 \approx .00000372 & p_9 \approx .15689865 & p_{14} \approx .04093663 & p_{19} \approx .00006068 \\
p_5 \approx .00019696 & p_{10} \approx .21855285 & p_{15} \approx .01531445 & p_{20} \approx .00001094 \\
p_6 \approx .00313161 & p_{11} \approx .21526871 & p_{16} \approx .00480507 & p_{21} \approx .00000176 \\
p_7 \approx .02110279 & p_{12} \approx .15794784 & p_{17} \approx .00128669 & p_{22} \approx .00000026 \\
p_8 \approx .07431024 & p_{13} \approx .08987171 & p_{18} \approx .00029839 & p_{23} \approx .00000003
\end{array}$$

and the other probabilities are negligible. So we can usually get a random partition of $25$ elements by looking at a random 25-digit integer in radix $9$, $10$, $11$, or $12$. The number $M$ can be generated using 3.4.1–(3); it tends to be approximately $n/\xi = e^\xi$ (see exercise 67).

**\*Partitions of a multiset.** The partitions of an integer and the partitions of a set are just the extreme cases of a far more general problem, the partitions of a multiset. Indeed, the partitions of $n$ are essentially the same as the partitions of $\{1, 1, \dots, 1\}$, where there are $n$ $1\text{s}$.

From this standpoint there are essentially $p(n)$ types of multisets with $n$ elements. For example, five different cases of multiset partitions arise when $n = 4$:

$$\begin{aligned}
&1234,\ 123|4,\ 124|3,\ 12|34,\ 12|3|4,\ 134|2,\ 13|24,\ 13|2|4, \\
&\qquad\qquad\qquad\qquad\qquad\qquad 14|23,\ 14|2|3,\ 1|234,\ 1|23|4,\ 1|24|3,\ 1|2|34,\ 1|2|3|4; \\
&1123,\ 112|3,\ 113|2,\ 11|23,\ 11|2|3,\ 123|1,\ 12|13,\ 12|1|3,\ 13|1|2,\ 1|1|23,\ 1|1|2|3; \\
&\qquad\qquad 1122,\ 112|2,\ 11|22,\ 11|2|2,\ 122|1,\ 12|12,\ 12|1|2,\ 1|1|22,\ 1|1|2|2; \\
&\qquad\qquad\qquad\qquad 1112,\ 111|2,\ 112|1,\ 11|12,\ 11|1|2,\ 12|1|1,\ 1|1|1|2; \\
&\qquad\qquad\qquad\qquad\qquad\qquad 1111,\ 111|1,\ 11|11,\ 11|1|1,\ 1|1|1|1.
\end{aligned} \tag{54}$$

<!-- [Vol. 4A | Book Page 429 | PDF Page 446] -->
<a id="page-429"></a>

When the multiset contains $m$ distinct elements, with $n_1$ of one kind, $n_2$ of another, $\dots$, and $n_m$ of the last, we write $p(n_1, n_2, \dots, n_m)$ for the total number of partitions. Thus the examples in (54) show that

$$p(1, 1, 1, 1) = 15, \quad p(2, 1, 1) = 11, \quad p(2, 2) = 9, \quad p(3, 1) = 7, \quad p(4) = 5. \tag{55}$$

Partitions with $m = 2$ are often called "bipartitions"; those with $m = 3$ are "tripartitions"; and in general these combinatorial objects are known as *multipartitions*. The study of multipartitions was inaugurated long ago by P. A. MacMahon [*Philosophical Transactions* **181** (1890), 481–536; **217** (1917), 81–113; *Proc. Cambridge Philos. Soc.* **22** (1925), 951–963]; but the subject is so vast that many unsolved problems remain. In the remainder of this section and in the exercises below we shall take a glimpse at some of the most interesting and instructive aspects of the theory that have been discovered so far.

In the first place it is important to notice that multipartitions are essentially the partitions of *vectors* with nonnegative integer components, namely the ways to decompose such a vector as a sum of such vectors. For example, the nine partitions of $\{1, 1, 2, 2\}$ listed in (54) are the same as the nine partitions of the bipartite column vector $\begin{smallmatrix} 2 \\ 2 \end{smallmatrix}$, namely

$$\begin{matrix} 2 \\ 2 \end{matrix},\quad \begin{matrix} 2\,0 \\ 1\,1 \end{matrix},\quad \begin{matrix} 2\,0 \\ 0\,2 \end{matrix},\quad \begin{matrix} 2\,0\,0 \\ 0\,1\,1 \end{matrix},\quad \begin{matrix} 1\,1 \\ 2\,0 \end{matrix},\quad \begin{matrix} 1\,1 \\ 1\,1 \end{matrix},\quad \begin{matrix} 1\,1\,0 \\ 1\,0\,1 \end{matrix},\quad \begin{matrix} 1\,1\,0 \\ 0\,0\,2 \end{matrix},\quad \begin{matrix} 1\,1\,0\,0 \\ 0\,0\,1\,1 \end{matrix}. \tag{56}$$

(We drop the $+$ signs for brevity, as in the case of one-dimensional integer partitions.) Each partition can be written in canonical form if we list its parts in nonincreasing lexicographic order.

A fairly simple algorithm suffices to generate the partitions of any given multiset. In the following procedure we represent partitions on a stack that contains triples of elements $(c, u, v)$, where $c$ denotes a component number, $u > 0$ denotes the yet-unpartitioned amount remaining in component $c$, and $v$ denotes the $c$ component of the current part, where $0 \le v \le u$. Triples are actually kept in three arrays $(c_0, c_1, \dots)$, $(u_0, u_1, \dots)$, and $(v_0, v_1, \dots)$ for convenience, and a "stack frame" array $(f_0, f_1, \dots)$ is also maintained so that the $(l + 1)$st vector of the partition consists of elements $f_l$ through $f_{l+1} - 1$ in the $c$, $u$, and $v$ arrays. For example, the following arrays would represent the bipartition $\begin{smallmatrix} 3 & 2 & 2 & 1 & 1 & 0 & 0 \\ 1 & 2 & 0 & 1 & 1 & 3 & 1 \end{smallmatrix}$:

$$\begin{array}{r|cc|cc|cc|cc|cc|c|c|c}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & \\
c_j & 1 & 2 & 1 & 2 & 1 & 2 & 1 & 2 & 1 & 2 & 2 & 2 & \\
u_j & 9 & 9 & 6 & 8 & 4 & 6 & 2 & 6 & 1 & 5 & 4 & 1 & \\
v_j & 3 & 1 & 2 & 2 & 2 & 0 & 1 & 1 & 1 & 1 & 3 & 1 & \\[4pt]
& \multicolumn{2}{|l|}{f_0 = 0} & \multicolumn{2}{l|}{f_1 = 2} & \multicolumn{2}{l|}{f_2 = 4} & \multicolumn{2}{l|}{f_3 = 6} & \multicolumn{2}{l|}{f_4 = 8} & f_5 = 10 & f_6 = 11 & f_7 = 12
\end{array} \tag{57}$$

**Algorithm M** (*Multipartitions in decreasing lexicographic order*). Given a multiset $\{n_1 \cdot 1, \dots, n_m \cdot m\}$, this algorithm visits all of its partitions using arrays $f_0 f_1 \dots f_n$, $c_0 c_1 \dots c_{mn}$, $u_0 u_1 \dots u_{mn}$, and $v_0 v_1 \dots v_{mn}$ as described above, where $n = n_1 + \cdots + n_m$. We assume that $m > 0$ and $n_1, \dots, n_m > 0$.

<!-- [Vol. 4A | Book Page 430 | PDF Page 447] -->
<a id="page-430"></a>

- **M1.** [Initialize.] Set $c_j \leftarrow j + 1$ and $u_j \leftarrow v_j \leftarrow n_{j+1}$ for $0 \le j < m$; also set $f_0 \leftarrow a \leftarrow l \leftarrow 0$ and $f_1 \leftarrow b \leftarrow m$. (In the following steps, the current stack frame runs from $a$ to $b - 1$, inclusive.)
- **M2.** [Subtract $v$ from $u$.] (At this point we want to find all partitions of the vector $u$ in the current frame, into parts that are lexicographically $\le v$. First we will use $v$ itself.) Set $j \leftarrow a$, $k \leftarrow b$, and $x \leftarrow 0$. Then while $j < b$ do the following: Set $u_k \leftarrow u_j - v_j$. If $u_k = 0$, just set $x \leftarrow 1$ and $j \leftarrow j + 1$. Otherwise if $x = 0$, set $c_k \leftarrow c_j$, $v_k \leftarrow \min(v_j, u_k)$, $x \leftarrow [u_k < v_j]$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. Otherwise set $c_k \leftarrow c_j$, $v_k \leftarrow u_k$, $k \leftarrow k + 1$, $j \leftarrow j + 1$. (Notice that $x = [v \text{ has changed}]$.)
- **M3.** [Push if nonzero.] If $k > b$, set $a \leftarrow b$, $b \leftarrow k$, $l \leftarrow l + 1$, $f_{l+1} \leftarrow b$, and return to M2.
- **M4.** [Visit a partition.] Visit the partition represented by the $l + 1$ vectors currently in the stack. (For $0 \le k \le l$, the vector has $v_j$ in component $c_j$, for $f_k \le j < f_{k+1}$.)
- **M5.** [Decrease $v$.] Set $j \leftarrow b - 1$; while $v_j = 0$, set $j \leftarrow j - 1$. Then if $j = a$ and $v_j = 1$, go to M6. Otherwise set $v_j \leftarrow v_j - 1$, and $v_k \leftarrow u_k$ for $j < k < b$. Return to M2.
- **M6.** [Backtrack.] Terminate if $l = 0$. Otherwise set $l \leftarrow l - 1$, $b \leftarrow a$, $a \leftarrow f_l$, and return to M5. $\blacksquare$

The key to this algorithm is step M2, which decreases the current residual vector, $u$, by the largest permissible part, $v$; that step also decreases $v$, if necessary, to the lexicographically largest vector $\le v$ that is less than or equal to the new residual amount in every component. (See exercise 68.)

Let us conclude this section by discussing an amusing connection between multipartitions and the least-significant-digit-first procedure for radix sorting (Algorithm 5.2.5R). The idea is best understood by considering an example. See Table 1, where Step (0) shows nine 4-partite column vectors in lexicographic order. Serial numbers $\textcircled{\scriptsize 1}$–$\textcircled{\scriptsize 9}$ have been attached at the bottom for identification. Step (1) performs a stable sort of the vectors, bringing their fourth (least significant) entries into decreasing order; similarly, Steps (2), (3), and (4) do a stable sort on the third, second, and top rows. The theory of radix sorting tells us that the original lexicographic order is thereby restored.

Suppose the serial number sequences after these stable sorting operations are respectively $\alpha_4$, $\alpha_3\alpha_4$, $\alpha_2\alpha_3\alpha_4$, and $\alpha_1\alpha_2\alpha_3\alpha_4$, where the $\alpha\text{'s}$ are permutations; Table 1 shows the values of $\alpha_4$, $\alpha_3$, $\alpha_2$, and $\alpha_1$ in parentheses. And now comes the point: Wherever the permutation $\alpha_j$ has a descent, the numbers in row $j$ after sorting must also have a descent, because the sorting is stable. (These descents are indicated by caret marks in the table.) For example, where $\alpha_3$ has $8$ followed by $7$, we have $5$ followed by $3$ in row $3$. Therefore the entries $a_1 \dots a_9$ in row $3$ after Step (2) are not an arbitrary partition of their sum; they must satisfy

$$a_1 \ge a_2 \ge a_3 \ge a_4 > a_5 \ge a_6 > a_7 \ge a_8 \ge a_9. \tag{58}$$


<!-- [Vol. 4A | Book Page 431 | PDF Page 448] -->
<a id="page-431"></a>

**Table 1**
RADIX SORTING AND MULTIPARTITIONS

$$\begin{array}{ccc}
\text{Step (0): Original partition} & \text{Step (1): Sort row 4} & \text{Step (2): Sort row 3} \\
\begin{array}{ccccccccc}
6 & 5 & 5 & 4 & 3 & 2 & 1 & 0 & 0 \\
3 & 2 & 1 & 0 & 4 & 5 & 6 & 4 & 2 \\
6 & 6 & 3 & 1 & 1 & 5 & 2 & 0 & 7 \\
4 & 2 & 1 & 3 & 3 & 1 & 1 & 2 & 5 \\
\textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 9}
\end{array} &
\begin{array}{ccccccccc}
0 & 6 & 4 & 3 & 5 & 0 & 5 & 2 & 1 \\
2 & 3 & 0 & 4 & 2 & 4 & 1 & 5 & 6 \\
7 & 6 & 1 & 1 & 6 & 0 & 3 & 5 & 2 \\
5_{\land} & 4 & 3 & 3_{\land} & 2 & 2_{\land} & 1 & 1 & 1 \\
\textcircled{\scriptsize 9} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7}
\end{array} &
\begin{array}{ccccccccc}
0 & 6 & 5 & 2 & 5 & 1 & 4 & 3 & 0 \\
2 & 3 & 2 & 5 & 1 & 6 & 0 & 4 & 4 \\
7 & 6 & 6 & 5_{\land} & 3 & 2_{\land} & 1 & 1 & 0 \\
5 & 4 & 2 & 1 & 1 & 1 & 3 & 3 & 2 \\
\textcircled{\scriptsize 9} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 8}
\end{array} \\
& \alpha_4 = (\;9_{\land} 1\;\; 4\;\; 5_{\land} 2\;\; 8_{\land} 3\;\; 6\;\; 7\;) & \alpha_3 = (\;1\;\; 2\;\; 5\;\; 8_{\land} 7\;\; 9_{\land} 3\;\; 4\;\; 6\;)
\end{array}$$

$$\begin{array}{cc}
\text{Step (3): Sort row 2} & \text{Step (4): Sort row 1} \\
\begin{array}{ccccccccc}
1 & 2 & 3 & 0 & 6 & 0 & 5 & 5 & 4 \\
6_{\land} & 5 & 4 & 4_{\land} & 3_{\land} & 2 & 2 & 1 & 0 \\
2 & 5 & 1 & 0 & 6 & 7 & 6 & 3 & 1 \\
1 & 1 & 3 & 2 & 4 & 5 & 2 & 1 & 3 \\
\textcircled{\scriptsize 7} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 1} & \textcircled{\scriptsize 9} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4}
\end{array} &
\begin{array}{ccccccccc}
6 & 5 & 5 & 4_{\land} & 3_{\land} & 2_{\land} & 1 & 0 & 0 \\
3 & 2 & 1 & 0 & 4 & 5 & 6 & 4 & 2 \\
6 & 6 & 3 & 1 & 1 & 5 & 2 & 0 & 7 \\
4 & 2 & 1 & 3 & 3 & 1 & 1 & 2 & 5 \\
\textcircled{\scriptsize 1} & \textcircled{\scriptsize 2} & \textcircled{\scriptsize 3} & \textcircled{\scriptsize 4} & \textcircled{\scriptsize 5} & \textcircled{\scriptsize 6} & \textcircled{\scriptsize 7} & \textcircled{\scriptsize 8} & \textcircled{\scriptsize 9}
\end{array} \\
\alpha_2 = (\;6_{\land} 4\;\; 8\;\; 9_{\land} 2_{\land} 1\;\; 3\;\; 5\;\; 7\;) & \alpha_1 = (\;5\;\; 7\;\; 8\;\; 9_{\land} 3_{\land} 2_{\land} 1\;\; 4\;\; 6\;)
\end{array}$$

But the numbers $(a_1 - 2, a_2 - 2, a_3 - 2, a_4 - 2, a_5 - 1, a_6 - 1, a_7, a_8, a_9)$ do form an essentially arbitrary partition of the original sum, minus $(4 + 6)$. The amount of decrease, $4 + 6$, is the sum of the indices where descents occur; this number is what we called $\operatorname{ind}\alpha_3$, the "index" of $\alpha_3$, in Section 5.1.1.

Thus we see that any given partition of an $m$-partite number into at most $r$ parts, with extra zeros added so that the number of columns is exactly $r$, can be encoded as a sequence of permutations $\alpha_1$, $\dots$, $\alpha_m$ of $\{1, \dots, r\}$ such that the product $\alpha_1 \dots \alpha_m$ is the identity, together with a sequence of ordinary one-dimensional partitions of the numbers $(n_1 - \operatorname{ind}\alpha_1, \dots, n_m - \operatorname{ind}\alpha_m)$ into at most $r$ parts. For example, the vectors in Table 1 represent a partition of $(26, 27, 31, 22)$ into $9$ parts; the permutations $\alpha_1$, $\dots$, $\alpha_4$ appear in the table, and we have $(\operatorname{ind}\alpha_1, \dots, \operatorname{ind}\alpha_4) = (15, 10, 10, 11)$; the partitions are respectively

$$\begin{aligned}
26 - 15 &= (322111100), & 27 - 10 &= (332222210), \\
31 - 10 &= (544321110), & 22 - 11 &= (221111111).
\end{aligned}$$

Conversely, any such permutations and partitions will yield a multipartition of $(n_1, \dots, n_m)$. If $r$ and $m$ are small, it can be helpful to consider these $r!^{m-1}$ sequences of one-dimensional partitions when listing or reasoning about multipartitions, especially in the bipartite case. [This construction is due to Basil Gordon, *J. London Math. Soc.* **38** (1963), 459–464.]

A good summary of early work on multipartitions, including studies of partitions into distinct parts and/or strictly positive parts, appears in a paper by M. S. Cheema and T. S. Motzkin, *Proc. Symp. Pure Math.* **19** (Amer. Math. Soc., 1971), 39–70.

### EXERCISES

- **1.** [*20*] (G. Hutchinson.) Show that a simple modification to Algorithm H will generate all partitions of $\{1, \dots, n\}$ into *at most* $r$ blocks, given $n$ and $r \ge 2$.

<!-- [Vol. 4A | Book Page 432 | PDF Page 449] -->
<a id="page-432"></a>

- **► 2.** [*22*] When set partitions are used in practice, we often want to link the elements of each block together. Thus it is convenient to have an array of links $l_1 \dots l_n$ and an array of headers $h_1 \dots h_t$ so that the elements of the $j$th block of a $t$-block partition are $i_1 > \cdots > i_k$, where

$$i_1 = h_j, \quad i_2 = l_{i_1}, \quad \dots, \quad i_k = l_{i_{k-1}}, \quad\text{and}\quad l_{i_k} = 0.$$

For example, the representation of $137|25|489|6$ would have $t = 4$, $l_1 \dots l_9 = 001020348$, and $h_1 \dots h_4 = 7596$.
  Design a variant of Algorithm H that generates partitions using this representation.

- **3.** [*M23*] What is the millionth partition of $\{1, \dots, 12\}$ generated by Algorithm H?
- **► 4.** [*21*] If $x_1 \dots x_n$ is any string, let $\rho(x_1 \dots x_n)$ be the restricted growth string that corresponds to the equivalence relation $j \equiv k \iff x_j = x_k$. Classify each of the five-letter English words in the Stanford GraphBase by applying this $\rho$ function; for example, $\rho(\text{\tt tooth}) = 01102$. How many of the $52$ set partitions of five elements are representable by English words in this way? What's the most common word of each type?
- **5.** [*22*] Guess the next elements of the following two sequences: (a) $0$, $1$, $1$, $1$, $12$, $12$, $12$, $12$, $12$, $12$, $100$, $121$, $122$, $123$, $123$, $\dots$; (b) $0$, $1$, $12$, $100$, $112$, $121$, $122$, $123$, $\dots$.
- **► 6.** [*25*] Suggest an algorithm to generate all partitions of $\{1, \dots, n\}$ in which there are exactly $c_1$ blocks of size $1$, $c_2$ blocks of size $2$, etc.
- **7.** [*M20*] How many permutations $a_1 \dots a_n$ of $\{1, \dots, n\}$ have the property that $a_{k-1} > a_k > a_j$ implies $j > k$?
- **8.** [*20*] Suggest a way to generate all permutations of $\{1, \dots, n\}$ that have exactly $m$ left-to-right minima.
- **9.** [*M20*] How many restricted growth strings $a_1 \dots a_n$ contain exactly $k_j$ occurrences of $j$, given the integers $k_0$, $k_1$, $\dots$, $k_{n-1}$?
- **10.** [*25*] A *semilabeled tree* is an oriented tree in which the leaves are labeled with the integers $\{1, \dots, k\}$, but the other nodes are unlabeled. Thus there are $15$ semilabeled trees with $5$ vertices:

![15 semilabeled trees with 5 vertices](../../assets/vol4a/ex_07_2_1_5_10_semilabeled_trees.png)

Find a one-to-one correspondence between partitions of $\{1, \dots, n\}$ and semilabeled trees with $n + 1$ vertices.

- **► 11.** [*28*] We observed in Section 7.2.1.2 that Dudeney's famous problem $\text{\tt send} + \text{\tt more} = \text{\tt money}$ is a "pure" alphametic, namely an alphametic with a unique solution. His puzzle corresponds to a set partition on $13$ digit positions, for which the restricted growth string $\rho(\text{\tt sendmoremoney})$ is $0123456145217$; and we might wonder how lucky he had to be in order to come up with such a construction. How many restricted growth strings of length $13$ define pure alphametics of the form $a_1 a_2 a_3 a_4 + a_5 a_6 a_7 a_8 = a_9 a_{10} a_{11} a_{12} a_{13}$?
- **12.** [*M31*] (*The partition lattice.*) If $\Pi$ and $\Pi'$ are partitions of the same set, we write $\Pi \preceq \Pi'$ if $x \equiv y\ (\text{modulo }\Pi)$ whenever $x \equiv y\ (\text{modulo }\Pi')$. In other words, $\Pi \preceq \Pi'$ means that $\Pi'$ is a "refinement" of $\Pi$, obtained by partitioning zero or more of the latter's blocks; and $\Pi$ is a "crudification" or *coalescence* of $\Pi'$, obtained by merging zero or more blocks together. This partial ordering is easily seen to be a lattice, with

<!-- [Vol. 4A | Book Page 433 | PDF Page 450] -->
<a id="page-433"></a>

$\Pi \lor \Pi'$ the greatest common refinement of $\Pi$ and $\Pi'$, and with $\Pi \land \Pi'$ their least common coalescence. For example, the lattice of partitions of $\{1, 2, 3, 4\}$ is

![The lattice of partitions of {1, 2, 3, 4}](../../assets/vol4a/ex_07_2_1_5_12_partition_lattice.png)

if we represent partitions by restricted growth strings $a_1 a_2 a_3 a_4$; upward paths in this diagram take each partition into its refinements. Partitions with $t$ blocks appear on level $t$ from the bottom, and their descendants form the partition lattice of $\{1, \dots, t\}$.
  - a) Explain how to compute $\Pi \lor \Pi'$, given $a_1 \dots a_n$ and $a'_1 \dots a'_n$.
  - b) Explain how to compute $\Pi \land \Pi'$, given $a_1 \dots a_n$ and $a'_1 \dots a'_n$.
  - c) When does $\Pi'$ cover $\Pi$ in this lattice? (See exercise 7.2.1.4–55.)
  - d) If $\Pi$ has $t$ blocks of sizes $s_1$, $\dots$, $s_t$, how many partitions does it cover?
  - e) If $\Pi$ has $t$ blocks of sizes $s_1$, $\dots$, $s_t$, how many partitions cover it?
  - f) True or false: If $\Pi \lor \Pi'$ covers $\Pi$, then $\Pi'$ covers $\Pi \land \Pi'$.
  - g) True or false: If $\Pi'$ covers $\Pi \land \Pi'$, then $\Pi \lor \Pi'$ covers $\Pi$.
  - h) Let $b(\Pi)$ denote the number of blocks of $\Pi$. Prove that

$$b(\Pi) + b(\Pi') \le b(\Pi \lor \Pi') + b(\Pi \land \Pi').$$

- **13.** [*M28*] (Stephen C. Milne, 1977.) If $A$ is a set of partitions of $\{1, \dots, n\}$, its *shadow* $\partial A$ is the set of all partitions $\Pi'$ such that $\Pi$ covers $\Pi'$ for some $\Pi \in A$. (We considered the analogous concept for the subset lattice in 7.2.1.3–(54).)
  Let $\Pi_1$, $\Pi_2$, $\dots$ be the partitions of $\{1, \dots, n\}$ into $t$ blocks, in lexicographic order of their restricted growth strings; and let $\Pi'_1$, $\Pi'_2$, $\dots$ be the $(t - 1)$-block partitions, also in lexicographic order. Prove that there is a function $f_{nt}(N)$ such that

$$\partial\{\Pi_1, \dots, \Pi_N\} = \{\Pi'_1, \dots, \Pi'_{f_{nt}(N)}\} \qquad \text{for } 0 \le N \le \left\{ \begin{matrix} n \\ t \end{matrix} \right\}.$$

*Hint:* The diagram in exercise 12 shows that $\bigl(f_{43}(0), \dots, f_{43}(6)\bigr) = (0, 3, 5, 7, 7, 7, 7)$.

- **14.** [*23*] Design an algorithm to generate set partitions in Gray-code order like (7).
- **15.** [*M21*] What is the final partition generated by the algorithm of exercise 14?
- **16.** [*16*] The list (11) is Ruskey's $A_{35}$; what is $A'_{35}$?
- **17.** [*26*] Implement Ruskey's Gray code (8) for all $m$-block partitions of $\{1, \dots, n\}$.
- **18.** [*M46*] For which $n$ is it possible to generate all restricted growth strings $a_1 \dots a_n$ in such a way that some $a_j$ changes by $\pm 1$ at each step?
- **19.** [*28*] Prove that there's a Gray code for restricted growth strings in which, at each step, some $a_j$ changes by either $\pm 1$ or $\pm 2$, when (a) we want to generate all $\varpi_n$ strings $a_1 \dots a_n$; or (b) we want to generate only the $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ cases with $\max(a_1, \dots, a_n) = m - 1$.

<!-- [Vol. 4A | Book Page 434 | PDF Page 451] -->
<a id="page-434"></a>

- **20.** [*17*] If $\Pi$ is a partition of $\{1, \dots, n\}$, its conjugate $\Pi^T$ is defined by the rule

$$j \equiv k \quad (\text{modulo }\Pi^T) \qquad\Longleftrightarrow\qquad n + 1 - j \equiv n + 1 - k \quad (\text{modulo }\Pi).$$

Suppose $\Pi$ has the restricted growth string $001010202013$; what is the restricted growth string of $\Pi^T$?

- **21.** [*M27*] How many partitions of $\{1, \dots, n\}$ are self-conjugate?
- **22.** [*M23*] If $X$ is a random variable with a given distribution, the expected value of $X^n$ is called the $n$th *moment* of that distribution. What is the $n$th moment when $X$ is (a) a Poisson deviate with mean $1$ (Eq. 3.4.1–(40))? (b) the number of fixed points of a random permutation of $\{1, \dots, m\}$, when $m \ge n$ (Eq. 1.3.3–(27))?
- **23.** [*HM30*] If $f(x) = \sum a_k x^k$ is a polynomial, let $f(\varpi)$ stand for $\sum a_k \varpi_k$.
  - a) Prove the symbolic formula $f(\varpi + 1) = \varpi f(\varpi)$. (For example, if $f(x)$ is the polynomial $x^2$, this formula states that $\varpi_2 + 2\varpi_1 + \varpi_0 = \varpi_3$.)
  - b) Similarly, prove that $f(\varpi + k) = \varpi^{\underline{k}} f(\varpi)$ for all positive integers $k$.
  - c) If $p$ is prime, prove that $\varpi_{n+p} \equiv \varpi_n + \varpi_{n+1}\ (\text{modulo }p)$. *Hint:* Show first that $x^{\underline{p}} \equiv x^p - x$.
  - d) Consequently $\varpi_{n+N} \equiv \varpi_n\ (\text{modulo }p)$ when $N = p^{p-1} + p^{p-2} + \cdots + p + 1$.
- **24.** [*HM35*] Continuing the previous exercise, prove that the Bell numbers satisfy the periodic law $\varpi_{n + p^{e-1}N} \equiv \varpi_n\ (\text{modulo }p^e)$, if $p$ is an odd prime. *Hint:* Show that

$$x^{\underline{p^e}} \equiv g_e(x) + 1 \quad\bigl(\text{modulo } p^e,\, p^{e-1}g_1(x),\, \dots,\, \text{and } pg_{e-1}(x)\bigr), \quad\text{where } g_j(x) = (x^p - x - 1)^{p^j}.$$

- **25.** [*M27*] Prove that $\varpi_n / \varpi_{n-1} \le \varpi_{n+1} / \varpi_n \le \varpi_n / \varpi_{n-1} + 1$.
- **► 26.** [*M22*] According to the recurrence equations (13), the numbers $\varpi_{nk}$ in Peirce's triangle count the paths from $\textcircled{\scriptsize $nk$}$ to $\textcircled{\scriptsize $11$}$ in the infinite directed graph

![Infinite directed graph for Peirce's triangle](../../assets/vol4a/ex_07_2_1_5_26_peirce_digraph.png)

Explain why each path from $\textcircled{\scriptsize $n1$}$ to $\textcircled{\scriptsize $11$}$ corresponds to a partition of $\{1, \dots, n\}$.

- **► 27.** [*M35*] A "vacillating tableau loop" of order $n$ is a sequence of integer partitions $\lambda_k = a_{k1} a_{k2} a_{k3}\dots$ with $a_{k1} \ge a_{k2} \ge a_{k3} \ge \cdots$ for $0 \le k \le 2n$, such that $\lambda_0 = \lambda_{2n} = e_0$ and $\lambda_k = \lambda_{k-1} + (-1)^k e_{t_k}$ for $1 \le k \le 2n$ and for some $t_k$ with $0 \le t_k \le n$; here $e_t$ denotes the unit vector $0^{t-1} 1 0^{n-t}$ when $0 < t \le n$, and $e_0$ is all zeros.
  - a) List all the vacillating tableau loops of order $4$. [*Hint:* There are $15$ altogether.]
  - b) Prove that exactly $\varpi_{nk}$ vacillating tableau loops of order $n$ have $t_{2k-1} = 0$.
- **► 28.** [*M25*] (*Generalized rook polynomials.*) Consider an arrangement of $a_1 + \cdots + a_m$ square cells in rows and columns, where row $k$ contains cells in columns $1$, $\dots$, $a_k$. Place zero or more "rooks" into the cells, with at most one rook in each row and at most one in each column. An empty cell is called "free" if there is no rook to its right and no rook below. For example, Fig. 56 shows two such placements, one with four rooks in rows of lengths $(3, 1, 4, 1, 5, 9, 2, 6, 5)$, and another with nine on a $9 \times 9$ square board. Rooks are indicated by solid circles; hollow circles have been placed above and

<!-- [Vol. 4A | Book Page 435 | PDF Page 452] -->
<a id="page-435"></a>

to the left of each rook, thereby leaving the free cells blank.

![Fig. 56. Rook placements and free cells.](../../assets/vol4a/fig_07_56_rook_placements.png)

**Fig. 56.** Rook placements and free cells.

  Let $R(a_1, \dots, a_m)$ be the polynomial in $x$ and $y$ obtained by summing $x^r y^f$ over all legal rook placements, where $r$ is the number of rooks and $f$ is the number of free cells; for example, the left-hand placement in Fig. 56 contributes $x^4 y^{17}$ to the polynomial $R(3, 1, 4, 1, 5, 9, 2, 6, 5)$.
  - a) Prove that we have $R(a_1, \dots, a_m) = R(a_1, \dots, a_{j-1}, a_{j+1}, a_j, a_{j+2}, \dots, a_m)$; in other words, the order of the row lengths is irrelevant, and we can assume that $a_1 \ge \cdots \ge a_m$ as in a tableau shape like 7.2.1.4–(13).
  - b) If $a_1 \ge \cdots \ge a_m$ and if $b_1 \dots b_n = (a_1 \dots a_m)^T$ is the conjugate partition, prove that $R(a_1, \dots, a_m) = R(b_1, \dots, b_n)$.
  - c) Find a recurrence for evaluating $R(a_1, \dots, a_m)$ and use it to compute $R(3, 2, 1)$.
  - d) Generalize Peirce's triangle (12) by changing the addition rule (13) to

$$\varpi_{nk}(x, y) = x\varpi_{(n-1)k}(x, y) + y\varpi_{n(k+1)}(x, y), \qquad 1 \le k < n.$$

    Thus $\varpi_{21}(x, y) = x + y$, $\varpi_{32}(x, y) = x + xy + y^2$, $\varpi_{31}(x, y) = x^2 + 2xy + xy^2 + y^3$, etc. Prove that the resulting quantity $\varpi_{nk}(x, y)$ is the rook polynomial $R(a_1, \dots, a_{n-1})$ where $a_j = n - j - [j < k]$.
  - e) The polynomial $\varpi_{n1}(x, y)$ in part (d) can be regarded as a generalized Bell number $\varpi_n(x, y)$, representing paths from $\textcircled{\scriptsize $n1$}$ to $\textcircled{\scriptsize $11$}$ in the digraph of exercise 26 that have a given number of "$x$ steps" to the northeast and a given number of "$y$ steps" to the east. Prove that

$$\varpi_n(x, y) = \sum_{a_1 \dots a_n} x^{n - 1 - \max(a_1, \dots, a_n)} y^{a_1 + \cdots + a_n}$$

    summed over all restricted growth strings $a_1 \dots a_n$ of length $n$.

- **29.** [*M26*] Continuing the previous exercise, let $R_r(a_1, \dots, a_m) = [x^r]\,R(a_1, \dots, a_m)$ be the polynomial in $y$ that enumerates free cells when $r$ rooks are placed.
  - a) Show that the number of ways to place $n$ rooks on an $n \times n$ board, leaving $f$ cells free, is the number of permutations of $\{1, \dots, n\}$ that have $f$ inversions. Thus, by Eq. 5.1.1–(8) and exercise 5.1.2–16, we have

$$R_n(\overbrace{n, \dots, n}^n) = n!_y = \prod_{k=1}^n (1 + y + \cdots + y^{k-1}).$$

  - b) What is $R_r(\overbrace{n, \dots, n}^m)$, the generating function for $r$ rooks on an $m \times n$ board?
  - c) If $a_1 \ge \cdots \ge a_m \ge 0$ and $t$ is a nonnegative integer, prove the general formula

$$\prod_{j=1}^m \frac{1 - y^{a_j + j - m + t}}{1 - y} = \sum_{k=0}^m \frac{t!_y}{(t - k)!_y} R_{m-k}(a_1, \dots, a_m).$$

<!-- [Vol. 4A | Book Page 436 | PDF Page 453] -->
<a id="page-436"></a>

    [*Note:* The quantity $t!_y / (t - k)!_y = \prod_{j=0}^{k-1} \bigl((1 - y^{t-j})/(1 - y)\bigr)$ is zero when $k > t \ge 0$. Thus, for example, when $t = 0$ the right-hand side reduces to $R_m(a_1, \dots, a_m)$. We can compute $R_m$, $R_{m-1}$, $\dots$, $R_0$ by successively setting $t = 0$, $1$, $\dots$, $m$.]
  - d) If $a_1 \ge a_2 \ge \cdots \ge a_m \ge 0$ and $a'_1 \ge a'_2 \ge \cdots \ge a'_m \ge 0$, show that we have $R(a_1, a_2 \dots, a_m) = R(a'_1, a'_2, \dots, a'_m)$ if and only if the associated multisets $\{a_1 + 1, a_2 + 2, \dots, a_m + m\}$ and $\{a'_1 + 1, a'_2 + 2, \dots, a'_m + m\}$ are the same.

- **30.** [*HM30*] The generalized Stirling number $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$ is defined by the recurrence

$$\left\{ \begin{matrix} n + 1 \\ m \end{matrix} \right\}_q = (1 + q + \cdots + q^{m-1}) \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_q + \left\{ \begin{matrix} n \\ m - 1 \end{matrix} \right\}_q; \qquad \left\{ \begin{matrix} 0 \\ m \end{matrix} \right\}_q = \delta_{m0}.$$

Thus $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$ is a polynomial in $q$; and $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_1$ is the ordinary Stirling number $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$, because it satisfies the recurrence relation in Eq. 1.2.6–(46).
  - a) Prove that the generalized Bell number $\varpi_n(x, y) = R(n - 1, \dots, 1)$ of exercise 28(e) has the explicit form

$$\varpi_n(x, y) = \sum_{m=0}^n x^{n-m} y^{\binom{m}{2}} \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_y.$$

  - b) Show that generalized Stirling numbers also obey the recurrence

$$q^m \left\{ \begin{matrix} n + 1 \\ m + 1 \end{matrix} \right\}_q = q^n \left\{ \begin{matrix} n \\ m \end{matrix} \right\}_q + \binom{n}{1} q^{n-1} \left\{ \begin{matrix} n - 1 \\ m \end{matrix} \right\}_q + \cdots = \sum_k \binom{n}{k} q^k \left\{ \begin{matrix} k \\ m \end{matrix} \right\}_q.$$

  - c) Find generating functions for $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}_q$, generalizing 1.2.9–(23) and 1.2.9–(28).

- **31.** [*HM23*] Generalizing (15), show that the elements of Peirce's triangle have a simple generating function, if we compute the sum

$$\sum_{n, k} \varpi_{nk} \frac{w^{n-k}}{(n - k)!} \frac{z^{k-1}}{(k - 1)!}.$$

- **32.** [*M22*] Let $\delta_n$ be the number of restricted growth strings $a_1 \dots a_n$ for which the sum $a_1 + \cdots + a_n$ is even minus the number for which $a_1 + \cdots + a_n$ is odd. Prove that

$$\delta_n = (1, 0, -1, -1, 0, 1) \qquad \text{when} \qquad n \bmod 6 = (1, 2, 3, 4, 5, 0).$$

*Hint:* See exercise 28(e).

- **33.** [*M21*] How many partitions of $\{1, 2, \dots, n\}$ have $1 \not\equiv 2$, $2 \not\equiv 3$, $\dots$, $k - 1 \not\equiv k$?
- **34.** [*14*] Many poetic forms involve *rhyme schemes*, which are partitions of the lines of a stanza with the property that $j \equiv k$ if and only if line $j$ rhymes with line $k$. For example, a "limerick" is generally a 5-line poem with certain rhythmic constraints and with a rhyme scheme described by the restricted growth string $00110$.
  What rhyme schemes were used in the classical *sonnets* by (a) Guittone d'Arezzo (c. 1270)? (b) Petrarch (c. 1350)? (c) Spenser (1595)? (d) Shakespeare (1609)? (e) Elizabeth Barrett Browning (1850)?
- **35.** [*M21*] Let $\varpi'_n$ be the number of schemes for $n$-line poems that are "completely rhymed," in the sense that every line rhymes with at least one other. Thus we have $\langle \varpi'_0, \varpi'_1, \varpi'_2, \dots \rangle = \langle 1, 0, 1, 1, 4, 11, 41, \dots \rangle$. Give a combinatorial proof of the fact that $\varpi'_n + \varpi'_{n+1} = \varpi_n$.
- **36.** [*M22*] Continuing exercise 35, what is the generating function $\sum_n \varpi'_n z^n / n!$?

<!-- [Vol. 4A | Book Page 437 | PDF Page 454] -->
<a id="page-437"></a>

- **37.** [*M18*] Alexander Pushkin adopted an elaborate structure in his poetic novel *Eugene Onegin* (1833), based not only on "masculine" rhymes in which the sounds of accented final syllables agree with each other (pain–gain, form–warm, pun–fun, bucks–crux), but also on "feminine" rhymes in which one or two unstressed syllables also participate (humor–tumor, tetrameter–pentameter, lecture–conjecture, iguana–piranha). Every stanza of *Eugene Onegin* is a sonnet with the strict scheme $01012233455477$, where the rhyme is feminine or masculine according as the digit is even or odd. Several modern translators of Pushkin's novel have also succeeded in retaining the same form in English and German.

> *How do I justify this stanza? / These feminine rhymes? My wrinkled muse?*
> *This whole passe extravaganza? / How can I (careless of time) use*
> *The dusty bread molds of Onegin / In the brave bakery of Reagan?*
> *The loaves will surely fail to rise / Or else go stale before my eyes.*
> *The truth is, I can't justify it. / But as no shroud of critical terms*
> *Can save my corpse from boring worms, / I may as well have fun and try it.*
> *If it works, good; and if not, well, / A theory won't postpone its knell.*
> — VIKRAM SETH, *The Golden Gate* (1986)

  A 14-line poem might have any of $\varpi'_{14} = 24{,}011{,}157$ complete rhyme schemes, according to exercise 35. But how many schemes are possible if we are allowed to specify, for each block, whether its rhyme is to be feminine or masculine?

- **► 38.** [*M30*] Let $\sigma_k$ be the cyclic permutation $(1, 2, \dots, k)$. The object of this exercise is to study the sequences $k_1 k_2 \dots k_n$, called *$\sigma$-cycles*, for which $\sigma_{k_1}\sigma_{k_2}\dots\sigma_{k_n}$ is the identity permutation. For example, when $n = 4$ there are exactly $15$ $\sigma$-cycles, namely

$$1111,\ 1122,\ 1212,\ 1221,\ 1333,\ 2112,\ 2121,\ 2211,\ 2222,\ 2323,\ 3133,\ 3232,\ 3313,\ 3331,\ 4444.$$

  - a) Find a one-to-one correspondence between partitions of $\{1, 2, \dots, n\}$ and $\sigma$-cycles of length $n$.
  - b) How many $\sigma$-cycles of length $n$ have $1 \le k_1, \dots, k_n \le m$, given $m$ and $n$?
  - c) How many $\sigma$-cycles of length $n$ have $k_i = j$, given $i$, $j$, and $n$?
  - d) How many $\sigma$-cycles of length $n$ have $k_1, \dots, k_n \ge 2$?
  - e) How many partitions of $\{1, \dots, n\}$ have $1 \not\equiv 2$, $2 \not\equiv 3$, $\dots$, $n - 1 \not\equiv n$, and $n \not\equiv 1$?

- **39.** [*HM16*] Evaluate $\int_0^\infty e^{-t^{p+1}} t^q\,dt$ when $p$ and $q$ are nonnegative integers. *Hint:* See exercise 1.2.5–20.
- **40.** [*HM20*] Suppose the saddle point method is used to estimate $[z^{n-1}]\,e^{cz}$. The text's derivation of (21) from (19) deals with the case $c = 1$; how should that derivation change if $c$ is an arbitrary positive constant?
- **41.** [*HM21*] Solve the previous exercise when $c = -1$.
- **42.** [*HM23*] Use the saddle point method to estimate $[z^{n-1}]\,e^{z^2}$ with relative error $O(1/n^2)$.
- **43.** [*HM22*] Justify replacing the integral in (23) by (25).
- **44.** [*HM22*] Explain how to compute $b_1$, $b_2$, $\dots$ in (26) from $a_2$, $a_3$, $\dots$ in (25).
- **► 45.** [*HM23*] Show that, in addition to (26), we also have the expansion

$$\varpi_n = \frac{e^{e^\xi - 1} n!}{\xi^n \sqrt{2\pi n(\xi + 1)}} \left(1 + \frac{b'_1}{n} + \frac{b'_2}{n^2} + \cdots + \frac{b'_m}{n^m} + O\!\left(\frac{1}{n^{m+1}}\right)\right),$$

where $b'_1 = -(2\xi^4 + 9\xi^3 + 16\xi^2 + 6\xi + 2)/\bigl(24(\xi + 1)^3\bigr)$.

<!-- [Vol. 4A | Book Page 438 | PDF Page 455] -->
<a id="page-438"></a>

- **46.** [*HM25*] Estimate the value of $\varpi_{nk}$ in Peirce's triangle when $n \to \infty$.
- **47.** [*M21*] Analyze the running time of Algorithm H.
- **48.** [*HM25*] If $n$ is not an integer, the integral in (23) can be taken over a Hankel contour to define a generalized Bell number $\varpi_x$ for all real $x > 0$. Show that, as in (16),

$$\varpi_x = \frac{1}{e}\sum_{k=0}^\infty \frac{k^x}{k!}.$$

- **► 49.** [*HM35*] Prove that, for large $n$, the number $\xi$ defined in Eq. (24) is equal to

$$\ln n - \ln\ln n + \sum_{j, k \ge 0} \left[ \begin{matrix} j + k \\ j + 1 \end{matrix} \right] \alpha^j \frac{\beta^k}{k!}, \qquad \alpha = -\frac{1}{\ln n}, \quad \beta = \frac{\ln\ln n}{\ln n}.$$

- **► 50.** [*HM21*] If $\xi(n) e^{\xi(n)} = n$ and $\xi(n) > 0$, how does $\xi(n + k)$ relate to $\xi(n)$?
- **51.** [*HM27*] Use the saddle point method to estimate $t_n = n!\,[z^n]\,e^{z + z^2/2}$, the number of *involutions* on $n$ elements (aka partitions of $\{1, \dots, n\}$ into blocks of sizes $\le 2$).
- **52.** [*HM22*] The *cumulants* of a probability distribution are defined in Eq. 1.2.10–(23). What are the cumulants, when the probability that a random integer equals $k$ is (a) $e^{1 - e^\xi} \varpi_k \xi^k / k!$? (b) $\sum_j \left\{\begin{smallmatrix} k \\ j \end{smallmatrix}\right\} e^{e^{-1} - 1 - j} / k!$?
- **► 53.** [*HM30*] Let $G(z) = \sum_{k=0}^\infty p_k z^k$ be the generating function for a discrete probability distribution, converging for $|z| < 1 + \delta$; thus the coefficients $p_k$ are nonnegative, $G(1) = 1$, and the mean and variance are respectively $\mu = G'(1)$ and $\sigma^2 = G''(1) + G'(1) - G'(1)^2$. If $X_1$, $\dots$, $X_n$ are independent random variables having this distribution, the probability that $X_1 + \cdots + X_n = m$ is $[z^m]\,G(z)^n$, and we often want to estimate this probability when $m$ is near the mean value $\mu n$.
  Assume that $p_0 \ne 0$ and that no integer $d > 1$ is a common divisor of all subscripts $k$ with $p_k \ne 0$; this assumption means that $m$ does not have to satisfy any special congruence conditions $\bmod d$ when $n$ is large. Prove that

$$[z^{\mu n + r}]\,G(z)^n = \frac{e^{-r^2 / (2\sigma^2 n)}}{\sigma\sqrt{2\pi n}} + O\!\left(\frac{1}{n}\right) \qquad \text{as } n \to \infty,$$

when $\mu n + r$ is an integer. *Hint:* Integrate $G(z)^n / z^{\mu n + r}$ on the circle $|z| = 1$.

- **54.** [*HM20*] If $\alpha$ and $\beta$ are defined by (40), show that their arithmetic and geometric means are respectively $\frac{\alpha + \beta}{2} = s \coth s$ and $\sqrt{\alpha\beta} = s \operatorname{csch} s$, where $s = \sigma/2$.
- **55.** [*HM20*] Suggest a good way to compute the number $\beta$ needed in (43).
- **► 56.** [*HM26*] Let $g(z) = \alpha^{-1}\ln(e^z - 1) - \ln z$ and $\sigma = \alpha - \beta$ as in (37).
  - a) Prove that $(-\sigma)^{n+1} g^{(n+1)}(\sigma) = n! - \sum_{k=0}^n \left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle \alpha^k \beta^{n-k}$, where the Eulerian numbers $\left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle$ are defined in Section 5.1.3.
  - b) Prove that $\frac{\beta}{\alpha} n! < \sum_{k=0}^n \left\langle\begin{smallmatrix} n \\ k \end{smallmatrix}\right\rangle \alpha^k \beta^{n-k} < n!$ for all $\sigma > 0$. *Hint:* See exercise 5.1.3–25.
  - c) Now verify the inequality (42).
- **57.** [*HM22*] In the notation of (43), prove that (a) $n + 1 - m < 2N$; (b) $N < 2(n + 1 - m)$.
- **58.** [*HM31*] Complete the proof of (43) as follows.
  - a) Show that for all $\sigma > 0$ there is a number $\tau \ge 2\sigma$ such that $\tau$ is a multiple of $2\pi$ and $|e^{\sigma + it} - 1| / |\sigma + it|$ is monotone decreasing for $0 \le t \le \tau$.
  - b) Prove that $\int_{-\tau}^\tau \exp\bigl((n + 1)g(\sigma + it)\bigr)\,dt$ leads to (43).
  - c) Show that the corresponding integrals over the straight-line paths $z = t \pm i\tau$ for $-n \le t \le \sigma$ and $z = -n \pm it$ for $-\tau \le t \le \tau$ are negligible.

<!-- [Vol. 4A | Book Page 439 | PDF Page 456] -->
<a id="page-439"></a>

- **► 59.** [*HM23*] What does (43) predict for the approximate value of $\left\{\begin{smallmatrix} n \\ n \end{smallmatrix}\right\}$?
- **60.** [*HM25*] (a) Show that the partial sums in the identity

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{m^n}{m!} - \frac{(m - 1)^n}{1!\,(m - 1)!} + \frac{(m - 2)^n}{2!\,(m - 2)!} - \cdots + (-1)^m \frac{0^n}{m!\,0!}$$

alternately overestimate and underestimate the final value. (b) Conclude that

$$\left\{ \begin{matrix} n \\ m \end{matrix} \right\} = \frac{m^n}{m!} \bigl(1 - O(n e^{-n^\epsilon})\bigr) \qquad \text{when } m \le n^{1-\epsilon}.$$

  (c) Derive a similar result from (43).

- **61.** [*HM26*] Prove that if $m = n - r$ where $r \le n^\epsilon$ and $\epsilon \le n^{1/2}$, Eq. (43) yields

$$\left\{ \begin{matrix} n \\ n - r \end{matrix} \right\} = \frac{n^{2r}}{2^r r!} \left(1 + O(n^{2\epsilon - 1}) + O\!\left(\frac{1}{r}\right)\right).$$

- **62.** [*HM40*] Prove rigorously that if $\xi e^\xi = n$, the maximum $\left\{\begin{smallmatrix} n \\ m \end{smallmatrix}\right\}$ occurs either when $m = \lfloor e^\xi - 1 \rfloor$ or when $m = \lceil e^\xi - 1 \rceil$.
- **► 63.** [*M35*] (J. Pitman.) Prove that there is an elementary way to locate the maximum Stirling numbers, and many similar quantities, as follows: Suppose $0 \le p_j \le 1$.
  - a) Let $f(z) = \bigl(1 + p_1(z - 1)\bigr)\dots\bigl(1 + p_n(z - 1)\bigr)$ and $a_k = [z^k]\,f(z)$; thus $a_k$ is the probability that $k$ heads turn up after $n$ independent coin flips with the respective probabilities $p_1$, $\dots$, $p_n$. Prove that $a_{k-1} < a_k$ whenever $k \le \mu = p_1 + \cdots + p_n$, $a_k \ne 0$.
  - b) Similarly, prove that $a_{k+1} < a_k$ whenever $k \ge \mu$ and $a_k \ne 0$.
  - c) If $f(x) = a_0 + a_1 x + \cdots + a_n x^n$ is any nonzero polynomial with nonnegative coefficients and with $n$ real roots, prove that $a_{k-1} < a_k$ when $k \le \mu$ and $a_{k+1} < a_k$ when $k \ge \mu$, where $\mu = f'(1)/f(1)$. Therefore if $a_m = \max(a_0, \dots, a_n)$ we must have either $m = \lfloor\mu\rfloor$ or $m = \lceil\mu\rceil$.
  - d) Under the hypotheses of (c), and with $a_j = 0$ when $j < 0$ or $j > n$, show that there are indices $s \le t$, such that $a_{k+1} - a_k < a_k - a_{k-1}$ if and only if $s \le k \le t$. (Thus, a histogram of the sequence $(a_0, a_1, \dots, a_n)$ is always "bell-shaped.")
  - e) What do these results tell us about Stirling numbers?
- **64.** [*HM21*] Prove the approximate ratio (50), using (30) and exercise 50.
- **► 65.** [*HM22*] What is the variance of the number of blocks of size $k$ in a random partition of $\{1, \dots, n\}$?
- **66.** [*M46*] What partition of $n$ leads to the most partitions of $\{1, \dots, n\}$?
- **67.** [*HM20*] What are the mean and variance of $M$ in Stam's method (53)?
- **68.** [*21*] How large can variables $l$ and $b$ get in Algorithm M, when that algorithm is generating all $p(n_1, \dots, n_m)$ partitions of $\{n_1 \cdot 1, \dots, n_m \cdot m\}$?
- **► 69.** [*22*] Modify Algorithm M so that it produces only partitions into at most $r$ parts.
- **► 70.** [*M22*] Analyze the number of $r$-block partitions possible in the $n$-element multisets (a) $\{0, \dots, 0, 1\}$; (b) $\{1, 2, \dots, n - 1, n - 1\}$. What is the total, summed over $r$?
- **71.** [*M20*] How many partitions of $\{n_1 \cdot 1, \dots, n_m \cdot m\}$ have exactly $2$ parts?
- **72.** [*M26*] Can $p(n, n)$ be evaluated in polynomial time?
- **► 73.** [*M32*] Can $p(2, \dots, 2)$ be evaluated in polynomial time when there are $n$ $2\text{s}$?
- **74.** [*M46*] Can $p(n, \dots, n)$ be evaluated in polynomial time when there are $n$ $n\text{s}$?
- **75.** [*HM41*] Find the asymptotic value of $p(n, n)$.
- **76.** [*HM36*] Find the asymptotic value of $p(2, \dots, 2)$ when there are $n$ $2\text{s}$.
- **77.** [*HM46*] Find the asymptotic value of $p(n, \dots, n)$ when there are $n$ $n\text{s}$.

<!-- [Vol. 4A | Book Page 440 | PDF Page 457] -->
<a id="page-440"></a>

- **78.** [*20*] What partition of $(15, 10, 10, 11)$ leads to the permutations $\alpha_1$, $\alpha_2$, $\alpha_3$, and $\alpha_4$ shown in Table 1?
- **79.** [*22*] A sequence $u_1$, $u_2$, $u_3$, $\dots$ is called *universal* for partitions of $\{1, \dots, n\}$ if its subsequences $(u_{m+1}, u_{m+2}, \dots, u_{m+n})$ for $0 \le m < \varpi_n$ represent all possible set partitions under the convention "$j \equiv k$ if and only if $u_{m+j} = u_{m+k}$." For example, $(0, 0, 0, 1, 0, 2, 2)$ is a universal sequence for partitions of $\{1, 2, 3\}$.
  Write a program to find all universal sequences for partitions of $\{1, 2, 3, 4\}$ with the properties that (i) $u_1 = u_2 = u_3 = u_4 = 0$; (ii) the sequence has restricted growth; (iii) $0 \le u_j \le 3$; and (iv) $u_{16} = u_{17} = u_{18} = 0$ (hence the sequence is essentially *cyclic*).
- **80.** [*M28*] Prove that universal cycles for partitions of $\{1, 2, \dots, n\}$ exist in the sense of the previous exercise whenever $n \ge 4$.
- **81.** [*29*] Find a way to arrange an ordinary deck of $52$ playing cards so that the following trick is possible: Five players each cut the deck (applying a cyclic permutation) as often as they like. Then each player takes a card from the top. A magician tells them to look at their cards and to form affinity groups, joining with others who hold the same suit: Everybody with clubs gets together, everybody with diamonds forms another group, and so on. (The Jack of Spades is, however, considered to be a "joker"; its holder, if any, should remain aloof.)
  Observing the affinity groups, but not being told any of the suits, the magician can name all five cards, if the cards were suitably arranged in the first place.
- **82.** [*22*] In how many ways can the following $15$ dominoes, optionally rotated, be partitioned into three sets of five having the same sum when regarded as fractions?

![15 dominoes equation](../../assets/vol4a/ex_07_2_1_5_82_dominoes.png)

> *Just as in a single body there are pairs of individual members,*
> *called by the same name but distinguished as right and left,*
> *so when my speeches had postulated the notion of madness,*
> *as a single generic aspect of human nature,*
> *the speech that divided the left-hand portion*
> *repeatedly broke it down into smaller and smaller parts.*
> — SOCRATES, *Phædrus* 266A (c. 370 B.C.)
