<!-- [Vol. 1 | Book Page 79 | PDF Page 95] -->

### 1.2.8. Fibonacci Numbers

The sequence

$$0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \dots, \tag{1}$$

in which each number is the sum of the preceding two, plays an important role in at least a dozen seemingly unrelated algorithms that we will study later. The numbers in the sequence are denoted by $F_n$, and we formally define them as

$$F_0 = 0; \qquad F_1 = 1; \qquad F_{n+2} = F_{n+1} + F_n, \quad n \ge 0. \tag{2}$$

This famous sequence was published in 1202 by Leonardo Pisano (Leonardo of Pisa), who is sometimes called Leonardo Fibonacci (*Filius Bonaccii*, son of Bonaccio). His *Liber Abaci* (Book of the Abacus) contains the following exercise: "How many pairs of rabbits can be produced from a single pair in a year's time?" To solve this problem, we are told to assume that each pair produces a new pair of offspring every month, and that each new pair becomes fertile at the age of one month. Furthermore, the rabbits never die. After one month there will be $2$ pairs of rabbits; after two months, there will be $3$; the following month the original pair and the pair born during the first month will both usher in a new pair and there will be $5$ in all; and so on.

Fibonacci was by far the greatest European mathematician of the Middle Ages. He studied the work of al-Khwārizmī (after whom "algorithm" is named, see Section 1.1) and he added numerous original contributions to arithmetic and geometry. The writings of Fibonacci were reprinted in 1857 [B. Boncompagni, *Scritti di Leonardo Pisano* (Rome, 1857–1862), 2 vols.; $F_n$ appears in Vol. 1, 283–285]. His rabbit problem was, of course, not posed as a practical application to biology and the population explosion; it was an exercise in addition. In fact, it still makes a rather good computer exercise about addition (see exercise 3);

<!-- [Vol. 1 | Book Page 80 | PDF Page 96] -->

Fibonacci wrote: "It is possible to do [the addition] in this order for an infinite number of months."

Before Fibonacci wrote his work, the sequence $F_n$ had already been discussed by Indian scholars, who had long been interested in rhythmic patterns that are formed from one-beat and two-beat notes or syllables. The number of such rhythms having $n$ beats altogether is $F_{n+1}$; therefore both Gopāla (before 1135) and Hemachandra (c. 1150) mentioned the numbers $1, 2, 3, 5, 8, 13, 21, \dots$ explicitly. [See P. Singh, *Historia Math.* **12** (1985), 229–244; see also exercise 4.5.3–32.]

The same sequence also appears in the work of Johann Kepler, 1611, who was musing about the numbers he saw around him [J. Kepler, *The Six-Cornered Snowflake* (Oxford: Clarendon Press, 1966), 21]. Kepler was presumably unaware of Fibonacci's brief mention of the sequence. Fibonacci numbers have often been observed in nature, probably for reasons similar to the original assumptions of the rabbit problem. [See Conway and Guy, *The Book of Numbers* (New York: Copernicus, 1996), 113–126, for an especially lucid explanation.]

A first indication of the intimate connections between $F_n$ and algorithms came to light in 1837, when É. Léger used Fibonacci's sequence to study the efficiency of Euclid's algorithm. He observed that if the numbers $m$ and $n$ in Algorithm 1.1E are not greater than $F_k$, step E2 will be executed at most $k + 1$ times. This was the first practical application of Fibonacci's sequence. (See Theorem 4.5.3F.) During the 1870s the mathematician É. Lucas obtained very profound results about the Fibonacci numbers, and in particular he used them to prove that the 39-digit number $2^{127} - 1$ is prime. Lucas gave the name "Fibonacci numbers" to the sequence $\langle F_n \rangle$, and that name has been used ever since.

We already have examined the Fibonacci sequence briefly in Section 1.2.1 (Eq. $(3)$ and exercise 4), where we found that $\phi^{n-2} \le F_n \le \phi^{n-1}$ if $n$ is a positive integer and if

$$\phi = \frac{1}{2}(1 + \sqrt{5}). \tag{3}$$

We will see shortly that this quantity, $\phi$, is intimately connected with the Fibonacci numbers.

The number $\phi$ itself has a very interesting history. Euclid called it the "extreme and mean ratio"; the ratio of $A$ to $B$ is the ratio of $A + B$ to $A$, if the ratio of $A$ to $B$ is $\phi$. Renaissance writers called it the "divine proportion"; and in the last century it has commonly been called the "golden ratio." Many artists and writers have said that the ratio of $\phi$ to $1$ is the most aesthetically pleasing proportion, and their opinion is confirmed from the standpoint of computer programming aesthetics as well. For the story of $\phi$, see the excellent article "The Golden Section, Phyllotaxis, and Wythoff's Game," by H. S. M. Coxeter, *Scripta Math.* **19** (1953), 135–143; see also Chapter 8 of *The 2nd Scientific American Book of Mathematical Puzzles and Diversions*, by Martin Gardner (New York: Simon and Schuster, 1961). Several popular myths about $\phi$ have been debunked by George Markowsky in *College Math. J.* **23** (1992), 2–19. The fact that the ratio $F_{n+1}/F_n$ approaches $\phi$ was known to the early European reckoning master

<!-- [Vol. 1 | Book Page 81 | PDF Page 97] -->

Simon Jacob, who died in 1564 [see P. Schreiber, *Historia Math.* **22** (1995), 422–424].

The notations we are using in this section are a little undignified. In much of the sophisticated mathematical literature, $F_n$ is called $u_n$ instead, and $\phi$ is called $\tau$. Our notations are almost universally used in recreational mathematics (and some crank literature!) and they are rapidly coming into wider use. The designation $\phi$ comes from the name of the Greek artist Phidias who is said to have used the golden ratio frequently in his sculpture. The notation $F_n$ is in accordance with that used in the *Fibonacci Quarterly*, where the reader may find numerous facts about the Fibonacci sequence. A good reference to the classical literature about $F_n$ is Chapter 17 of L. E. Dickson's *History of the Theory of Numbers* **1** (Carnegie Inst. of Washington, 1919).

The Fibonacci numbers satisfy many interesting identities, some of which appear in the exercises at the end of this section. One of the most commonly discovered relations, mentioned by Kepler in a letter he wrote in 1608 but first published by J. D. Cassini [*Histoire Acad. Roy. Paris* **1** (1680), 201], is

$$F_{n+1}F_{n-1} - F_n^2 = (-1)^n, \tag{4}$$

which is easily proved by induction. A more esoteric way to prove the same formula starts with a simple inductive proof of the matrix identity

$$\begin{pmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}^n. \tag{5}$$

We can then take the determinant of both sides of this equation.

Relation $(4)$ shows that $F_n$ and $F_{n+1}$ are relatively prime, since any common divisor would have to be a divisor of $(-1)^n$.

From the definition $(2)$ we find immediately that

$$F_{n+3} = F_{n+2} + F_{n+1} = 2F_{n+1} + F_n; \qquad F_{n+4} = 3F_{n+1} + 2F_n;$$

and, in general, by induction that

$$F_{n+m} = F_m F_{n+1} + F_{m-1} F_n \tag{6}$$

for any positive integer $m$.

If we take $m$ to be a multiple of $n$ in Eq. $(6)$, we find inductively that

$$F_{nk}\text{ is a multiple of }F_k.$$

Thus every third number is even, every fourth number is a multiple of $3$, every fifth is a multiple of $5$, and so on.

In fact, much more than this is true. If we write $\gcd(m, n)$ to stand for the greatest common divisor of $m$ and $n$, a rather surprising theorem emerges:

**Theorem A** (É. Lucas, 1876). *A number divides both $F_m$ and $F_n$ if and only if it is a divisor of $F_d$, where $d = \gcd(m, n)$; in particular,*

$$\gcd(F_m, F_n) = F_{\gcd(m,n)}. \tag{7}$$

<!-- [Vol. 1 | Book Page 82 | PDF Page 98] -->

*Proof.* This result is proved by using Euclid's algorithm. We observe that because of Eq. $(6)$ any common divisor of $F_m$ and $F_n$ is also a divisor of $F_{n+m}$; and, conversely, any common divisor of $F_{n+m}$ and $F_n$ is a divisor of $F_m F_{n+1}$. Since $F_{n+1}$ is relatively prime to $F_n$, a common divisor of $F_{n+m}$ and $F_n$ also divides $F_m$. Thus we have proved that, for any number $d$,

$$d\text{ divides }F_m\text{ and }F_n\text{ if and only if }d\text{ divides }F_{m+n}\text{ and }F_n. \tag{8}$$

We will now show that *any* sequence, $F_n$, for which statement $(8)$ holds and for which $F_0 = 0$, satisfies Theorem A.

First it is clear that statement $(8)$ may be extended by induction on $k$ to the rule

$$d\text{ divides }F_m\text{ and }F_n\text{ if and only if }d\text{ divides }F_{m+kn}\text{ and }F_n,$$

where $k$ is any nonnegative integer. This result may be stated more succinctly:

$$d\text{ divides }F_{m \bmod n}\text{ and }F_n\text{ if and only if }d\text{ divides }F_m\text{ and }F_n. \tag{9}$$

Now if $r$ is the remainder after division of $m$ by $n$, that is, if $r = m \bmod n$, then the common divisors of $\{F_m, F_n\}$ are the common divisors of $\{F_n, F_r\}$. It follows that throughout the manipulations of Algorithm 1.1E the set of common divisors of $\{F_m, F_n\}$ remains unchanged as $m$ and $n$ change; finally, when $r = 0$, the common divisors are simply the divisors of $F_0 = 0$ and $F_{\gcd(m,n)}$. $\blacksquare$

Most of the important results involving Fibonacci numbers can be deduced from the representation of $F_n$ in terms of $\phi$, which we now proceed to derive. The method we shall use in the following derivation is extremely important, and the mathematically oriented reader should study it carefully; we will study the same method in detail in the next section.

We start by setting up the infinite series

$$\begin{aligned}
G(z) &= F_0 + F_1 z + F_2 z^2 + F_3 z^3 + F_4 z^4 + \cdots \\
&= z + z^2 + 2z^3 + 3z^4 + \cdots.
\end{aligned} \tag{10}$$

We have no *a priori* reason to expect that this infinite sum exists or that the function $G(z)$ is at all interesting — but let us be optimistic and see what we can conclude about the function $G(z)$ if it does exist. The advantage of such a procedure is that $G(z)$ is a single quantity that represents the *entire* Fibonacci sequence at once; and if we find out that $G(z)$ is a "known" function, its coefficients can be determined. We call $G(z)$ the *generating function* for the sequence $\langle F_n \rangle$.

We can now proceed to investigate $G(z)$ as follows:

$$\begin{aligned}
z G(z) &= F_0 z + F_1 z^2 + F_2 z^3 + F_3 z^4 + \cdots, \\
z^2 G(z) &= \phantom{F_0 z + {}} F_0 z^2 + F_1 z^3 + F_2 z^4 + \cdots;
\end{aligned}$$

by subtraction, therefore,

$$\begin{aligned}
(1 - z - z^2)G(z) = F_0 + (F_1 - F_0)z &+ (F_2 - F_1 - F_0)z^2 \\
&+ (F_3 - F_2 - F_1)z^3 + (F_4 - F_3 - F_2)z^4 + \cdots.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 83 | PDF Page 99] -->

All terms but the second vanish because of the definition of $F_n$, so this expression equals $z$. Therefore we see that, if $G(z)$ exists,

$$G(z) = z/(1 - z - z^2). \tag{11}$$

In fact, this function *can* be expanded in an infinite series in $z$ (a Taylor series); working backwards we find that the coefficients of the power series expansion of Eq. $(11)$ must be the Fibonacci numbers.

We can now manipulate $G(z)$ and find out more about the Fibonacci sequence. The denominator $1 - z - z^2$ is a quadratic equation with the two roots $\frac{1}{2}(-1 \pm \sqrt{5})$; after a little calculation we find that $G(z)$ can be expanded by the method of partial fractions into the form

$$G(z) = \frac{1}{\sqrt{5}} \biggl( \frac{1}{1 - \phi z} - \frac{1}{1 - \hat{\phi}z} \biggr), \tag{12}$$

where

$$\hat{\phi} = 1 - \phi = \frac{1}{2}(1 - \sqrt{5}). \tag{13}$$

The quantity $1/(1 - \phi z)$ is the sum of the infinite geometric series $1 + \phi z + \phi^2 z^2 + \cdots$, so we have

$$G(z) = \frac{1}{\sqrt{5}} (1 + \phi z + \phi^2 z^2 + \cdots - 1 - \hat{\phi}z - \hat{\phi}^2 z^2 - \cdots).$$

We now look at the coefficient of $z^n$, which must be equal to $F_n$, and we find that

$$F_n = \frac{1}{\sqrt{5}} (\phi^n - \hat{\phi}^n). \tag{14}$$

This is an important closed form expression for the Fibonacci numbers, first discovered by A. De Moivre early in the eighteenth century. (See De Moivre's *Miscellanea Analytica* (London: 1730), 26–42, where the solution to general linear recurrences is obtained in essentially the way we have derived $(14)$.)

We could have merely stated Eq. $(14)$ and proved it by induction. However, the point of the rather long derivation above was to show how it would be possible to *discover* the equation in the first place, using the important method of generating functions, which is a valuable technique for solving a wide variety of problems.

Many things can be proved from Eq. $(14)$. First we observe that $\hat{\phi}$ is a *negative* number ($-0.61803\dots$) whose magnitude is less than unity, so $\hat{\phi}^n$ gets very small as $n$ gets large. In fact, the quantity $\hat{\phi}^n / \sqrt{5}$ is always small enough so that we have

$$F_n = \phi^n / \sqrt{5} \text{ rounded to the nearest integer.} \tag{15}$$

Other results can be obtained directly from $G(z)$; for example,

$$G(z)^2 = \frac{1}{5} \biggl( \frac{1}{(1 - \phi z)^2} + \frac{1}{(1 - \hat{\phi}z)^2} - \frac{2}{1 - z - z^2} \biggr), \tag{16}$$

<!-- [Vol. 1 | Book Page 84 | PDF Page 100] -->

and the coefficient of $z^n$ in $G(z)^2$ is $\sum_{k=0}^n F_k F_{n-k}$. We deduce therefore that

$$\begin{aligned}
\sum_{k=0}^n F_k F_{n-k} &= \frac{1}{5} \bigl( (n + 1)(\phi^n + \hat{\phi}^n) - 2F_{n+1} \bigr) \\
&= \frac{1}{5} \bigl( (n + 1)(F_n + 2F_{n-1}) - 2F_{n+1} \bigr) \\
&= \frac{1}{5}(n - 1)F_n + \frac{2}{5}n F_{n-1}.
\end{aligned} \tag{17}$$

(The second step in this derivation follows from the result of exercise 11.)

---

### EXERCISES

**1.** $[10]$ What is the answer to Leonardo Fibonacci's original problem: How many pairs of rabbits are present after a year?

**► 2.** $[20]$ In view of Eq. $(15)$, what is the approximate value of $F_{1000}$? (Use logarithms found in Appendix A.)

**3.** $[25]$ Write a computer program that calculates and prints $F_1$ through $F_{1000}$ in decimal notation. (The previous exercise determines the size of numbers that must be handled.)

**► 4.** $[14]$ Find all $n$ for which $F_n = n$.

**5.** $[20]$ Find all $n$ for which $F_n = n^2$.

**6.** $[HM10]$ Prove Eq. $(5)$.

**► 7.** $[15]$ If $n$ is not a prime number, $F_n$ is not a prime number (with one exception). Prove this and find the exception.

**8.** $[15]$ In many cases it is convenient to define $F_n$ for *negative* $n$, by assuming that $F_{n+2} = F_{n+1} + F_n$ for *all* integers $n$. Explore this possibility: What is $F_{-1}$? What is $F_{-2}$? Can $F_{-n}$ be expressed in a simple way in terms of $F_n$?

**9.** $[M20]$ Using the conventions of exercise 8, determine whether Eqs. $(4)$, $(6)$, $(14)$, and $(15)$ still hold when the subscripts are allowed to be *any* integers.

**10.** $[15]$ Is $\phi^n / \sqrt{5}$ greater than $F_n$ or less than $F_n$?

**11.** $[M20]$ Show that $\phi^n = F_n \phi + F_{n-1}$ and $\hat{\phi}^n = F_n \hat{\phi} + F_{n-1}$, for *all* integers $n$.

**► 12.** $[M26]$ The "second order" Fibonacci sequence is defined by the rule

$$\mathcal{F}_0 = 0, \qquad \mathcal{F}_1 = 1, \qquad \mathcal{F}_{n+2} = \mathcal{F}_{n+1} + \mathcal{F}_n + F_n.$$

Express $\mathcal{F}_n$ in terms of $F_n$ and $F_{n+1}$. [*Hint:* Use generating functions.]

**► 13.** $[M22]$ Express the following sequences in terms of the Fibonacci numbers, when $r$, $s$, and $c$ are given constants:

- a) $a_0 = r$, $a_1 = s$; $a_{n+2} = a_{n+1} + a_n$, for $n \ge 0$.
- b) $b_0 = 0$, $b_1 = 1$; $b_{n+2} = b_{n+1} + b_n + c$, for $n \ge 0$.

**14.** $[M28]$ Let $m$ be a fixed positive integer. Find $a_n$, given that

$$a_0 = 0, \qquad a_1 = 1; \qquad a_{n+2} = a_{n+1} + a_n + \binom{n}{m}, \quad \text{for } n \ge 0.$$

**15.** $[M22]$ Let $f(n)$ and $g(n)$ be arbitrary functions, and for $n \ge 0$ let

$$\begin{aligned}
a_0 &= 0, & a_1 &= 1, & a_{n+2} &= a_{n+1} + a_n + f(n); \\
b_0 &= 0, & b_1 &= 1, & b_{n+2} &= b_{n+1} + b_n + g(n); \\
c_0 &= 0, & c_1 &= 1, & c_{n+2} &= c_{n+1} + c_n + xf(n) + yg(n).
\end{aligned}$$

Express $c_n$ in terms of $x$, $y$, $a_n$, $b_n$, and $F_n$.

<!-- [Vol. 1 | Book Page 85 | PDF Page 101] -->

**16.** $[M20]$ Fibonacci numbers appear implicitly in Pascal's triangle if it is viewed from the right angle. Show that the following sum of binomial coefficients is a Fibonacci number:

$$\sum_{k=0}^n \binom{n - k}{k}.$$

**17.** $[M24]$ Using the conventions of exercise 8, prove the following generalization of Eq. $(4)$: $F_{n+k}F_{m-k} - F_n F_m = (-1)^n F_{m-n-k}F_k$.

**18.** $[20]$ Is $F_n^2 + F_{n+1}^2$ always a Fibonacci number?

**19.** $[M27]$ What is $\cos 36^\circ$?

**20.** $[M16]$ Express $\sum_{k=0}^n F_k$ in terms of Fibonacci numbers.

**21.** $[M25]$ What is $\sum_{k=0}^n F_k x^k$?

**► 22.** $[M20]$ Show that $\sum_k \binom{n}{k} F_{m+k}$ is a Fibonacci number.

**23.** $[M23]$ Generalizing the preceding exercise, show that $\sum_k \binom{n}{k} F_t^k F_{t-1}^{n-k} F_{m+k}$ is always a Fibonacci number.

**24.** $[HM20]$ Evaluate the $n \times n$ determinant

$$\begin{pmatrix}
1 & -1 & 0 & 0 & \dots & 0 & 0 & 0 \\
1 & 1 & -1 & 0 & \dots & 0 & 0 & 0 \\
0 & 1 & 1 & -1 & \dots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & 0 & \dots & 1 & 1 & -1 \\
0 & 0 & 0 & 0 & \dots & 0 & 1 & 1
\end{pmatrix}.$$

**25.** $[M21]$ Show that

$$2^n F_n = 2 \sum_{k\text{ odd}} \binom{n}{k} 5^{(k-1)/2}.$$

**► 26.** $[M20]$ Using the previous exercise, show that $F_p \equiv 5^{(p-1)/2}$ (modulo $p$) if $p$ is an odd prime.

**27.** $[M20]$ Using the previous exercise, show that if $p$ is a prime different from $5$, then either $F_{p-1}$ or $F_{p+1}$ (not both) is a multiple of $p$.

**28.** $[M21]$ What is $F_{n+1} - \phi F_n$?

**► 29.** $[M23]$ (*Fibonomial coefficients.*) Édouard Lucas defined the quantities

$$\binom{n}{k}_{\mathcal{F}} = \frac{F_n F_{n-1} \dots F_{n-k+1}}{F_k F_{k-1} \dots F_1} = \prod_{j=1}^k \biggl( \frac{F_{n-k+j}}{F_j} \biggr)$$

in a manner analogous to binomial coefficients. (a) Make a table of $\binom{n}{k}_{\mathcal{F}}$ for $0 \le k \le n \le 6$. (b) Show that $\binom{n}{k}_{\mathcal{F}}$ is always an integer because we have

$$\binom{n}{k}_{\mathcal{F}} = F_{k-1} \binom{n - 1}{k}_{\mathcal{F}} + F_{n-k+1} \binom{n - 1}{k - 1}_{\mathcal{F}}.$$

**► 30.** $[M38]$ (D. Jarden, T. Motzkin.) The sequence of $m$th powers of Fibonacci numbers satisfies a recurrence relation in which each term depends on the preceding $m + 1$ terms. Show that

$$\sum_k \binom{m}{k}_{\mathcal{F}} (-1)^{\lceil (m-k)/2 \rceil} F_{n+k}^{m-1} = 0, \quad \text{if } m > 0.$$

For example, when $m = 3$ we get the identity $F_n^2 - 2F_{n+1}^2 - 2F_{n+2}^2 + F_{n+3}^2 = 0$.

<!-- [Vol. 1 | Book Page 86 | PDF Page 102] -->

**31.** $[M20]$ Show that $F_{2n}\phi \bmod 1 = 1 - \phi^{-2n}$ and $F_{2n+1}\phi \bmod 1 = \phi^{-2n-1}$.

**32.** $[M24]$ The remainder of one Fibonacci number divided by another is $\pm$ a Fibonacci number: Show that, modulo $F_n$,

$$F_{mn+r} \equiv \begin{cases}
F_r, & \text{if } m \bmod 4 = 0; \\
(-1)^{r+1} F_{n-r}, & \text{if } m \bmod 4 = 1; \\
(-1)^n F_r, & \text{if } m \bmod 4 = 2; \\
(-1)^{r+1+n} F_{n-r}, & \text{if } m \bmod 4 = 3.
\end{cases}$$

**33.** $[HM24]$ Given that $z = \pi/2 + i\ln\phi$, show that $\sin nz / \sin z = i^{1-n} F_n$.

**► 34.** $[M24]$ (*The Fibonacci number system.*) Let the notation $k \gg m$ mean that $k \ge m + 2$. Show that every positive integer $n$ has a *unique* representation $n = F_{k_1} + F_{k_2} + \cdots + F_{k_r}$, where $k_1 \gg k_2 \gg \cdots \gg k_r \gg 0$.

**35.** $[M24]$ (*A phi number system.*) Consider real numbers written with the digits $0$ and $1$ using base $\phi$; thus $(100.1)_\phi = \phi^2 + \phi^{-1}$. Show that there are infinitely many ways to represent the number $1$; for example, $1 = (.11)_\phi = (.011111\dots)_\phi$. But if we require that no two adjacent $1$s occur and that the representation does not end with the infinite sequence $01010101\dots$, then every nonnegative number has a unique representation. What are the representations of integers?

**► 36.** $[M32]$ (*Fibonacci strings.*) Let $S_1 = \text{``}a\text{''}$, $S_2 = \text{``}b\text{''}$, and $S_{n+2} = S_{n+1}S_n$, $n > 0$; in other words, $S_{n+2}$ is formed by placing $S_n$ at the right of $S_{n+1}$. We have $S_3 = \text{``}ba\text{''}$, $S_4 = \text{``}bab\text{''}$, $S_5 = \text{``}babba\text{''}$, etc. Clearly $S_n$ has $F_n$ letters. Explore the properties of $S_n$. (Where do double letters occur? Can you predict the value of the $k$th letter of $S_n$? What is the density of the $b$'s? And so on.)

**► 37.** $[M35]$ (R. E. Gaskell, M. J. Whinihan.) Two players compete in the following game: There is a pile containing $n$ chips; the first player removes any number of chips except that he cannot take the whole pile. From then on, the players alternate moves, each person removing one or more chips but *not more than twice as many chips as the preceding player has taken*. The player who removes the last chip wins. (For example, suppose that $n = 11$; player $A$ removes $3$ chips; player $B$ may remove up to $6$ chips, and he takes $1$. There remain $7$ chips; player $A$ may take $1$ or $2$ chips, and he takes $2$; player $B$ may remove up to $4$, and he picks up $1$. There remain $4$ chips; player $A$ now takes $1$; player $B$ must take at least one chip and player $A$ wins in the following turn.)

What is the best move for the first player to make if there are initially $1000$ chips?

**38.** $[35]$ Write a computer program that plays the game described in the previous exercise and that plays optimally.

**39.** $[M24]$ Find a closed form expression for $a_n$, given that $a_0 = 0$, $a_1 = 1$, and $a_{n+2} = a_{n+1} + 6a_n$ for $n \ge 0$.

**40.** $[M25]$ Solve the recurrence

$$f(1) = 0; \qquad f(n) = \min_{0 < k < n} \max\bigl(1 + f(k), 2 + f(n - k)\bigr), \quad \text{for } n > 1.$$

**► 41.** $[M25]$ (Yuri Matiyasevich, 1990.) Let $f(x) = \lfloor x + \phi^{-1} \rfloor$. Prove that if $n = F_{k_1} + \cdots + F_{k_r}$ is the representation of $n$ in the Fibonacci number system of exercise 34, then $F_{k_1+1} + \cdots + F_{k_r+1} = f(\phi n)$. Find a similar formula for $F_{k_1-1} + \cdots + F_{k_r-1}$.

**42.** $[M26]$ (D. A. Klarner.) Show that if $m$ and $n$ are nonnegative integers, there is a unique sequence of indices $k_1 \gg k_2 \gg \cdots \gg k_r$ such that

$$m = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad n = F_{k_1+1} + F_{k_2+1} + \cdots + F_{k_r+1}.$$

(The $k$'s may be negative, and $r$ may be zero.)
