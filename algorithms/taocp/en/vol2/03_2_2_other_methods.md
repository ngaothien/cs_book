<!-- [Vol. 2 | Book Page 26 | PDF Page 38] -->

## 3.2.2. Other Methods

Of course, linear congruential sequences are not the only sources of random numbers that have been proposed for computer use. In this section we shall review the most significant alternatives. Some of these methods are quite important, while others are interesting chiefly because they are not as good as a person might expect.

One of the common fallacies encountered in connection with random number generation is the idea that we can take a good generator and modify it a little, in order to get an "even more random" sequence. This is often false. For example, we know that

$$
X_{n+1} = (aX_n + c) \bmod m
\tag{1}
$$

leads to reasonably good random numbers; wouldn't the sequence produced by

$$
X_{n+1} = \bigl((aX_n) \bmod (m + 1) + c\bigr) \bmod m
\tag{2}
$$

be even *more* random? The answer is, the new sequence is probably a great deal *less* random. For the whole theory breaks down, and in the absence of any theory about the behavior of the sequence (2), we come into the area of generators of the type $X_{n+1} = f(X_n)$ with the function $f$ chosen at random; exercises 3.1–11 through 3.1–15 show that these sequences probably behave much more poorly than the sequences obtained from the more disciplined function (1).

Let us consider another approach, in an attempt to obtain a genuine improvement of sequence (1). The linear congruential method can be generalized to, say, a *quadratic congruential method*:

$$
X_{n+1} = (dX_n^2 + aX_n + c) \bmod m.
\tag{3}
$$

Exercise 8 generalizes Theorem 3.2.1.2A to obtain necessary and sufficient conditions on $a$, $c$, and $d$ such that the sequence defined by (3) has a period of the maximum length $m$; the restrictions are not much more severe than in the linear method.

An interesting quadratic method has been proposed by R. R. Coveyou when $m$ is a power of two: Let

$$
X_0 \bmod 4 = 2, \qquad X_{n+1} = X_n(X_n + 1) \bmod 2^e, \qquad n \ge 0.
\tag{4}
$$

This sequence can be computed with about the same efficiency as (1), without any worries of overflow. It has an interesting connection with von Neumann's

<!-- [Vol. 2 | Book Page 27 | PDF Page 39] -->

original middle-square method: If we let $Y_n$ be $2^e X_n$, so that $Y_n$ is a double-precision number obtained by placing $e$ zeros to the right of the binary representation of $X_n$, then $Y_{n+1}$ consists of precisely the middle $2e$ digits of $Y_n^2 + 2^e Y_n$! In other words, Coveyou's method is almost identical to a somewhat degenerate double-precision middle-square method, yet it is guaranteed to have a long period; further evidence of its randomness is proved in Coveyou's paper cited in the answer to exercise 8.

Other generalizations of Eq. (1) also suggest themselves; for example, we might try to extend the period length of the sequence. The period of a linear congruential sequence is fairly long; when $m$ is approximately the word size of the computer, we usually get periods on the order of $10^9$ or more, and typical calculations will use only a very small portion of the sequence. On the other hand, when we discuss the idea of "accuracy" in Section 3.3.4 we will see that the period length influences the degree of randomness achievable in a sequence. Therefore it can be desirable to seek a longer period, and several methods are available for this purpose. One technique is to make $X_{n+1}$ depend on both $X_n$ and $X_{n-1}$, instead of just on $X_n$; then the period length can be as high as $m^2$, since the sequence will not begin to repeat until we have $(X_{n+\lambda}, X_{n+\lambda+1}) = (X_n, X_{n+1})$. John Mauchly, in an unpublished paper presented to a statistics conference in 1949, extended the middle square method by using the recurrence $X_n = \operatorname{middle}(X_{n-1} \cdot X_{n-6})$.

The simplest sequence in which $X_{n+1}$ depends on more than one of the preceding values is the Fibonacci sequence,

$$
X_{n+1} = (X_n + X_{n-1}) \bmod m.
\tag{5}
$$

This generator was considered in the early 1950s, and it usually gives a period length greater than $m$. But tests have shown that the numbers produced by the Fibonacci recurrence are definitely *not* satisfactorily random, and so our main interest in (5) as a source of random numbers is that it makes a nice "bad example." We may also consider generators of the form

$$
X_{n+1} = (X_n + X_{n-k}) \bmod m,
\tag{6}
$$

when $k$ is a comparatively large value. This recurrence was introduced by Green, Smith, and Klem [*JACM* **6** (1959), 527–537], who reported that, when $k \le 15$, the sequence fails to pass the "gap test" described in Section 3.3.2, although when $k = 16$ the test was satisfactory.

A much better type of additive generator was devised in 1958 by G. J. Mitchell and D. P. Moore [unpublished], who suggested the somewhat unusual sequence defined by

$$
X_n = (X_{n-24} + X_{n-55}) \bmod m, \qquad n \ge 55,
\tag{7}
$$

where $m$ is even, and where $X_0, \dots, X_{54}$ are arbitrary integers not all even. The constants $24$ and $55$ in this definition were not chosen at random; they are special values that happen to define a sequence whose least significant bits, $\langle X_n \bmod 2 \rangle$, will have a period of length $2^{55} - 1$. Therefore the sequence $\langle X_n \rangle$ must have

<!-- [Vol. 2 | Book Page 28 | PDF Page 40] -->

a period at least this long. Exercise 30 proves that (7) has a period of length exactly $2^{e-1}(2^{55} - 1)$ when $m = 2^e$.

At first glance Eq. (7) may not seem to be extremely well suited to machine implementation, but in fact there is a very efficient way to generate the sequence using a cyclic list:

**Algorithm A** (*Additive number generator*). Memory cells $Y[1], Y[2], \dots, Y[55]$ are initially set to the values $X_{54}, X_{53}, \dots, X_0$, respectively; $j$ is initially equal to $24$ and $k$ is $55$. Successive performances of this algorithm will produce the numbers $X_{55}, X_{56}, \dots$ as output.

- **A1.** [Add.] (If we are about to output $X_n$ at this point, $Y[j]$ now equals $X_{n-24}$ and $Y[k]$ equals $X_{n-55}$.) Set $Y[k] \leftarrow (Y[k] + Y[j]) \bmod 2^e$, and output $Y[k]$.
- **A2.** [Advance.] Decrease $j$ and $k$ by $1$. If now $j = 0$, set $j \leftarrow 55$; otherwise if $k = 0$, set $k \leftarrow 55$. $\blacksquare$

This algorithm in `MIX` is simply the following:

**Program A** (*Additive number generator*). Assuming that index registers 5 and 6, representing $j$ and $k$, are not touched by the remainder of the program in which this routine is embedded, the following code performs Algorithm A and leaves the result in register A.

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{Y,6} & \underline{\text{A1. Add.}} \\
\mathtt{ADD} & \mathtt{Y,5} & Y_k + Y_j\ \text{(overflow possible)} \\
\mathtt{STA} & \mathtt{Y,6} & \qquad \rightarrow Y_k. \\
\mathtt{DEC5} & \mathtt{1} & \underline{\text{A2. Advance.}}\ j \leftarrow j - 1. \\
\mathtt{DEC6} & \mathtt{1} & k \leftarrow k - 1. \\
\mathtt{J5P} & \mathtt{*+2} & \\
\mathtt{ENT5} & \mathtt{55} & \text{If } j = 0,\ \text{set } j \leftarrow 55. \\
\mathtt{J6P} & \mathtt{*+2} & \\
\mathtt{ENT6} & \mathtt{55} & \text{If } k = 0,\ \text{set } k \leftarrow 55.\quad \blacksquare
\end{array}
$$

This generator is usually faster than the other methods we have been discussing, since it does not require any multiplication. Besides its speed, it has the longest period we have seen yet, except in exercise 3.2.1.2–22. Furthermore, as Richard Brent has observed, it can be made to work correctly with floating point numbers, avoiding the need to convert between integers and fractions (see exercise 23). Therefore it may well prove to be the very *best* source of random numbers for practical purposes. The main reason it is difficult to recommend sequences like (7) wholeheartedly is that there is still very little theory to prove that they do or do not have desirable randomness properties; essentially all we know for sure is that the period is very long, and this is not enough. John Reiser (Ph.D. thesis, Stanford Univ., 1977) has shown, however, that an additive sequence like (7) will be well distributed in high dimensions, provided that a certain plausible conjecture is true (see exercise 26).

The numbers $24$ and $55$ in (7) are commonly called *lags*, and the numbers $X_n$ defined by (7) are said to form a *lagged Fibonacci sequence*. Lags like $(24, 55)$ work well because of theoretical results developed in some of the exercises

<!-- [Vol. 2 | Book Page 29 | PDF Page 41] -->

**Table 1**
LAGS THAT YIELD LONG PERIODS MOD 2

| | | | | | |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $(24, 55)$ | $(37, 100)$ | $(83, 258)$ | $(273, 607)$ | $(576, 3217)$ | $(7083, 19937)$ |
| $(38, 89)$ | $(30, 127)$ | $(107, 378)$ | $(1029, 2281)$ | $(4187, 9689)$ | $(9739, 23209)$ |

For extensions of this table, see N. Zierler and J. Brillhart, *Information and Control* **13** (1968), 541–554, **14** (1969), 566–569, **15** (1969), 67–69; Y. Kurita and M. Matsumoto, *Math. Comp.* **56** (1991), 817–821; Heringa, Blöte, and Compagner, *Int. J. Mod. Phys.* **C3** (1992), 561–564.

below. It is of course better to use somewhat larger lags when an application happens to use, say, groups of $55$ values at a time; the numbers generated by (7) will never have $X_n$ lying strictly between $X_{n-24}$ and $X_{n-55}$ (see exercise 2). J.-M. Normand, H. J. Herrmann, and M. Hajjar detected slight biases in the numbers generated by (7) when they did extensive high-precision Monte Carlo studies requiring $10^{11}$ random numbers [*J. Statistical Physics* **52** (1988), 441–446]; but larger values of $k$ decreased the bad effects. Table 1 lists several useful pairs $(l, k)$ for which the sequence $X_n = (X_{n-l} + X_{n-k}) \bmod 2^e$ has period length $2^{e-1}(2^k - 1)$. The case $(l, k) = (30, 127)$ should be large enough for most applications, especially in combination with other randomness-enhancing techniques that we will discuss later.

George Marsaglia [*Comp. Sci. and Statistics: Symposium on the Interface* **16** (1984), 3–10] has suggested replacing (7) by

$$
X_n = (X_{n-24} \cdot X_{n-55}) \bmod m, \qquad n \ge 55,
\tag{7$'$}
$$

where $m$ is a multiple of $4$ and where $X_0$ through $X_{54}$ are odd, not all congruent to $1 \pmod 4$. Then the second-least significant bits have a period of $2^{55} - 1$, while the most significant bits are more thoroughly mixed than before since they depend on all bits of $X_{n-24}$ and $X_{n-55}$ in an essential way. Exercise 31 shows that the period length of sequence (7$'$) is only slightly less than that of (7).

Lagged Fibonacci generators have been used successfully in many situations since 1958, so it came as shock to discover in the 1990s that they actually fail an extremely simple, non-contrived test for randomness (see exercise 3.3.2–31). A workaround that avoids such problems by discarding appropriate elements of the sequence is described near the end of this section.

Instead of considering purely additive or purely multiplicative sequences, we can construct useful random number generators by taking general linear combinations of $X_{n-1}, \dots, X_{n-k}$ for small $k$. In this case the best results occur when the modulus $m$ is a large *prime*; for example, $m$ can be chosen to be the largest prime number that fits in a single computer word (see Table 4.5.4–2). When $m = p$ is prime, the theory of finite fields tells us that it is possible to find multipliers $a_1, \dots, a_k$ such that the sequence defined by

$$
X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod p
\tag{8}
$$

has period length $p^k - 1$; here $X_0, \dots, X_{k-1}$ may be chosen arbitrarily but not all zero. (The special case $k = 1$ corresponds to a multiplicative congruential sequence with prime modulus, with which we are already familiar.) The constants

<!-- [Vol. 2 | Book Page 30 | PDF Page 42] -->

$a_1, \dots, a_k$ in (8) have the desired property if and only if the polynomial

$$
f(x) = x^k - a_1 x^{k-1} - \dots - a_k
\tag{9}
$$

is a "primitive polynomial modulo $p$," that is, if and only if this polynomial has a root that is a primitive element of the field with $p^k$ elements (see exercise 4.6.2–16).

Of course, the mere fact that suitable constants $a_1, \dots, a_k$ *exist* giving a period of length $p^k - 1$ is not enough for practical purposes; we must be able to *find* them, and we can't simply try all $p^k$ possibilities, since $p$ is on the order of the computer's word size. Fortunately there are exactly $\varphi(p^k - 1)/k$ suitable choices of $(a_1, \dots, a_k)$, so there is a fairly good chance of hitting one after making a few random tries. But we also need a way to tell quickly whether or not (9) is a primitive polynomial modulo $p$; it is certainly unthinkable to generate up to $p^k - 1$ elements of the sequence and wait for a repetition! Methods of testing for primitivity modulo $p$ are discussed by Alanen and Knuth in *Sankhyā* **A26** (1964), 305–328. The following criteria can be used: Let $r = (p^k - 1)/(p - 1)$.

- **i)** $(-1)^{k-1}a_k$ must be a primitive root modulo $p$. (See Section 3.2.1.2.)
- **ii)** The polynomial $x^r$ must be congruent to $(-1)^{k-1}a_k$, modulo $f(x)$ and $p$.
- **iii)** The degree of $x^{r/q} \bmod f(x)$, using polynomial arithmetic modulo $p$, must be positive, for each prime divisor $q$ of $r$.

Efficient ways to compute the polynomial $x^n \bmod f(x)$, using polynomial arithmetic modulo a given prime $p$, are discussed in Section 4.6.2.

In order to carry out this test, we need to know the prime factorization of $r = (p^k - 1)/(p - 1)$, and this is the limiting factor in the calculation; $r$ can be factored in a reasonable amount of time when $k = 2$, $3$, and perhaps $4$, but higher values of $k$ are difficult to handle when $p$ is large. Even $k = 2$ essentially doubles the number of "significant random digits" over what is achievable with $k = 1$, so larger values of $k$ will rarely be necessary.

An adaptation of the spectral test (Section 3.3.4) can be used to rate the sequence of numbers generated by (8); see exercise 3.3.4–24. The considerations of that section show that we should *not* make the obvious choice of $a_1 = +1$ or $-1$ when a primitive polynomial of that form exists; it is better to pick large, essentially "random" values of $a_1, \dots, a_k$ that satisfy the conditions, and to verify the choice by applying the spectral test. A significant amount of computation is involved in finding $a_1, \dots, a_k$, but all known evidence indicates that the result will be a very satisfactory source of random numbers. We essentially achieve the randomness of a linear congruential generator with $k$-tuple precision, using only single precision operations.

The special case $p = 2$ is of independent interest. Sometimes a random number generator is desired that merely produces a random sequence of *bits*—zeros and ones—instead of fractions between zero and one. There is a simple way to generate a highly random bit sequence on a binary computer, manipulating $k$-bit words: Start with an arbitrary nonzero binary word `X`. To get the next random bit of the sequence, do the following operations, shown in `MIX`'s language

<!-- [Vol. 2 | Book Page 31 | PDF Page 43] -->

(see exercise 16):

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{X} & \text{(Assume that overflow is now ``off.'')} \\
\mathtt{ADD} & \mathtt{X} & \text{Shift left one bit.} \\
\mathtt{JNOV} & \mathtt{*+2} & \text{Jump if the high bit was originally zero.} \\
\mathtt{XOR} & \mathtt{A} & \text{Otherwise adjust the number with ``exclusive or.''} \\
\mathtt{STA} & \mathtt{X} & \blacksquare
\end{array}
\tag{10}
$$

The fourth instruction here is the "exclusive or" operation found on nearly all binary computers (see exercise 2.5–28 and Section 7.1); it changes each bit position of `rA` in which location `A` has a "$1$" bit. The value in location `A` is the binary constant $(a_1 \dots a_k)_2$, where $x^k - a_1 x^{k-1} - \dots - a_k$ is a primitive polynomial modulo $2$ as above. After the code (10) has been executed, the next bit of the generated sequence may be taken as the least significant bit of word `X`. Alternatively, we could consistently use the most significant bit of `X`, if the most significant bit is more convenient.

![Fig. 1. Successive contents of the computer word X in the binary method.](../../assets/vol2/fig_03_01_binary_method_word_x.png)

$$
\begin{array}{l@{\qquad\qquad}l}
\begin{array}{c}
\mathtt{1011} \\
\mathtt{0101} \\
\mathtt{1010} \\
\mathtt{0111} \\
\mathtt{1110} \\
\mathtt{1111} \\
\mathtt{1101} \\
\mathtt{1001} \\
\mathtt{0001} \\
\mathtt{0010} \\
\mathtt{0100} \\
\mathtt{1000} \\
\mathtt{0011} \\
\mathtt{0110} \\
\mathtt{1100} \\
\mathtt{1011}
\end{array}
&
\begin{array}{l}
\\[110pt]
\textbf{Fig. 1.}\ \text{Successive contents of the computer word }\mathtt{X}\text{ in the binary} \\
\text{method, assuming that }k = 4\text{ and }\mathtt{CONTENTS(A)} = (0011)_2.
\end{array}
\end{array}
$$

For example, consider Fig. 1, which illustrates the sequence generated for $k = 4$ and $\mathtt{CONTENTS(A)} = (0011)_2$. This is, of course, an unusually small value for $k$. The right-hand column shows the sequence of bits of the sequence, namely $1101011110001001\dots$, repeating in a period of length $2^k - 1 = 15$. This sequence is quite random, considering that it was generated with only four bits of memory; to see this, consider the adjacent sets of four bits occurring in the period, namely $1101$, $1010$, $0101$, $1011$, $0111$, $1111$, $1110$, $1100$, $1000$, $0001$, $0010$, $0100$, $1001$, $0011$, $0110$. In general, every possible adjacent set of $k$ bits occurs exactly once in the period, except the set of all zeros, since the period length is $2^k - 1$; thus, adjacent sets of $k$ bits are essentially independent. We shall see in Section 3.5 that this is a very strong criterion for randomness when $k$ is, say, $30$ or more. Theoretical results illustrating the randomness of this sequence are given in an article by R. C. Tausworthe, *Math. Comp.* **19** (1965), 201–209.

Primitive polynomials modulo $2$ of degree $\le 168$ have been tabulated by W. Stahnke, *Math. Comp.* **27** (1973), 977–980. When $k = 35$, we may take

$$
\mathtt{CONTENTS(A)} = (00000000000000000000000000000000101)_2,
$$

but the considerations of exercises 18 and 3.3.4–24 imply that it would be better to find "random" constants that define primitive polynomials modulo $2$.

<!-- [Vol. 2 | Book Page 32 | PDF Page 44] -->

*Caution:* Several people have been trapped into believing that this random bit-generation technique can be used to generate random whole-word fractions $(.X_0 X_1 \dots X_{k-1})_2$, $(.X_k X_{k+1} \dots X_{2k-1})_2$, $\dots$; but it is actually a poor source of random fractions, even though the bits are individually quite random. Exercise 18 explains why.

Mitchell and Moore's additive generator (7) is essentially based on the concept of primitive polynomials: The polynomial $x^{55} + x^{24} + 1$ is primitive, and Table 1 is essentially a listing of certain primitive trinomials modulo $2$. A generator almost identical to that of Mitchell and Moore was independently discovered in 1971 by T. G. Lewis and W. H. Payne [*JACM* **20** (1973), 456–468], but using "exclusive or" instead of addition; this makes the period length exactly $2^{55} - 1$. Each bit position in the sequence of Lewis and Payne runs through the same periodic sequence, but has its own starting point. Experience has shown that (7) gives better results.

We have now seen that sequences with $0 \le X_n < m$ and period $m^k - 1$ can be constructed without great difficulty, when $X_n$ is a suitable function of $X_{n-1}, \dots, X_{n-k}$ and when $m$ is prime. The highest conceivable period for *any* sequence defined by a relation of the form

$$
X_n = f(X_{n-1}, \dots, X_{n-k}), \qquad 0 \le X_n < m,
\tag{11}
$$

is easily seen to be $m^k$. M. H. Martin [*Bull. Amer. Math. Soc.* **40** (1934), 859–864] was the first person to show that functions achieving this maximum period are possible for all $m$ and $k$. His method is easy to state (exercise 17) and reasonably efficient to program (exercise 29), but it is unsuitable for random number generation because it changes the value of $X_{n-1} + \dots + X_{n-k}$ very slowly: All $k$-tuples occur, but not in a very random order. A better class of functions $f$ that yield the maximum period $m^k$ is considered in exercise 21. The corresponding programs are, in general, not as efficient for random number generation as other methods we have described, but they do give demonstrable randomness when the period as a whole is considered.

Many other schemes have been proposed for random number generation. The most interesting of these alternative methods may well be the *inversive congruential sequences* suggested by Eichenauer and Lehn [*Statistische Hefte* **27** (1986), 315–326]:

$$
X_{n+1} = (aX_n^{-1} + c) \bmod p.
\tag{12}
$$

Here $p$ is prime, $X_n$ ranges over the set $\{0, 1, \dots, p - 1, \infty\}$, and inverses are defined by $0^{-1} = \infty$, $\infty^{-1} = 0$, otherwise $X^{-1}X \equiv 1 \pmod p$. Since $0$ is always followed by $\infty$ and then by $c$ in this sequence, we could simply define $0^{-1} = 0$ for purposes of implementation; but the theory is cleaner and easier to develop when $0^{-1} = \infty$. Efficient algorithms suitable for hardware implementation are available for computing $X^{-1}$ modulo $p$; see, for example, exercise 4.5.2–39. Unfortunately, however, this operation is not in the repertoire of most computers. Exercise 35 shows that many choices of $a$ and $c$ yield the maximum period length $p + 1$. Exercise 37 demonstrates the most important

<!-- [Vol. 2 | Book Page 33 | PDF Page 45] -->

property: Inversive congruential sequences are completely free of the lattice structure that is characteristic of linear congruential sequences.

Another important class of techniques deals with the *combination* of random number generators. There will always be people who feel that the linear congruential methods, additive methods, etc., are all too simple to give sufficiently random sequences; and it may never be possible to *prove* that their skepticism is unjustified—indeed, they may be right—so it is pretty useless to argue the point. There are reasonably efficient ways to combine two sequences into a third one that should be haphazard enough to satisfy all but the most hardened skeptic.

Suppose we have two sequences $X_0, X_1, \dots$ and $Y_0, Y_1, \dots$ of random numbers between $0$ and $m - 1$, preferably generated by two unrelated methods. Then we can, for example, use one random sequence to permute the elements of another, as suggested by M. D. MacLaren and G. Marsaglia [*JACM* **12** (1965), 83–89; see also Marsaglia and Bray, *CACM* **11** (1968), 757–759]:

**Algorithm M** (*Randomizing by shuffling*). Given methods for generating two sequences $\langle X_n \rangle$ and $\langle Y_n \rangle$, this algorithm will successively output the terms of a "considerably more random" sequence. We use an auxiliary table $V[0], V[1], \dots, V[k - 1]$, where $k$ is some number chosen for convenience, usually in the neighborhood of $100$. Initially, the $V$-table is filled with the first $k$ values of the $X$-sequence.

- **M1.** [Generate $X, Y$.] Set $X$ and $Y$ equal to the next members of the sequences $\langle X_n \rangle$ and $\langle Y_n \rangle$, respectively.
- **M2.** [Extract $j$.] Set $j \leftarrow \lfloor kY/m \rfloor$, where $m$ is the modulus used in the sequence $\langle Y_n \rangle$; that is, $j$ is a random value, $0 \le j < k$, determined by $Y$.
- **M3.** [Exchange.] Output $V[j]$ and then set $V[j] \leftarrow X$. $\blacksquare$

As an example, assume that Algorithm M is applied to the following two sequences, with $k = 64$:

$$
\begin{aligned}
X_0 &= 5772156649, &\qquad X_{n+1} &= (3141592653X_n + 2718281829) \bmod 2^{35}; \\
Y_0 &= 1781072418, &\qquad Y_{n+1} &= (2718281829Y_n + 3141592653) \bmod 2^{35}.
\end{aligned}
\tag{13}
$$

On intuitive grounds it appears safe to predict that the sequence obtained by applying Algorithm M to (13) will satisfy virtually *anyone's* requirements for randomness in a computer-generated sequence, because the relationship between nearby terms of the output has been almost entirely obliterated. Furthermore, the time required to generate this sequence is only slightly more than twice as long as it takes to generate the sequence $\langle X_n \rangle$ alone.

Exercise 15 proves that the period length of Algorithm M's output will be the least common multiple of the period lengths of $\langle X_n \rangle$ and $\langle Y_n \rangle$, in most situations of practical interest. In particular, if we reject the value $0$ when it occurs in the $Y$-sequence, so that $\langle Y_n \rangle$ has period length $2^{35} - 1$, the numbers generated by Algorithm M from (12) [*(13)*] will have a period of length $2^{70} - 2^{35}$. [See J. Arthur Greenwood, *Comp. Sci. and Statistics: Symp. on the Interface* **9** (1976), 222.]

<!-- [Vol. 2 | Book Page 34 | PDF Page 46] -->

However, there is an even better way to shuffle the elements of a sequence, discovered by Carter Bays and S. D. Durham [*ACM Trans. Math. Software* **2** (1976), 59–64]. Their approach, although it appears to be superficially similar to Algorithm M, can give surprisingly better performance even though it requires only one input sequence $\langle X_n \rangle$ instead of two:

**Algorithm B** (*Randomizing by shuffling*). Given a method for generating a sequence $\langle X_n \rangle$, this algorithm will successively output the terms of a "considerably more random" sequence, using an auxiliary table $V[0], V[1], \dots, V[k - 1]$ as in Algorithm M. Initially the $V$-table is filled with the first $k$ values of the $X$-sequence, and an auxiliary variable $Y$ is set equal to the $(k + 1)$st value.

- **B1.** [Extract $j$.] Set $j \leftarrow \lfloor kY/m \rfloor$, where $m$ is the modulus used in the sequence $\langle X_n \rangle$; that is, $j$ is a random value, $0 \le j < k$, determined by $Y$.
- **B2.** [Exchange.] Set $Y \leftarrow V[j]$, output $Y$, and then set $V[j]$ to the next member of the sequence $\langle X_n \rangle$. $\blacksquare$

The reader is urged to work exercises 3 and 5, in order to get a feeling for the difference between Algorithms M and B.

On `MIX` we may implement Algorithm B by taking $k$ equal to the byte size, obtaining the following simple generation scheme once the initialization has been done:

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LD6} & \mathtt{Y(1:1)} & j \leftarrow \text{high-order byte of }Y. \\
\mathtt{LDA} & \mathtt{X} & \mathrm{rA} \leftarrow X_n. \\
\mathtt{INCA} & \mathtt{1} & \text{(see exercise 3.2.1.1–1)} \\
\mathtt{MUL} & \mathtt{A} & \mathrm{rX} \leftarrow X_{n+1}. \\
\mathtt{STX} & \mathtt{X} & \text{``}n \leftarrow n + 1.\text{''} \\
\mathtt{LDA} & \mathtt{V,6} & \\
\mathtt{STA} & \mathtt{Y} & Y \leftarrow V[j]. \\
\mathtt{STX} & \mathtt{V,6} & V[j] \leftarrow X_n.\quad \blacksquare
\end{array}
\tag{14}
$$

The output appears in register A. Notice that Algorithm B requires only four instructions of overhead per generated number.

F. Gebhardt [*Math. Comp.* **21** (1967), 708–709] found that satisfactory random sequences were produced by Algorithm M even when it was applied to a sequence as nonrandom as the Fibonacci sequence, with $X_n = F_{2n} \bmod m$ and $Y_n = F_{2n+1} \bmod m$. However, it is also possible for Algorithm M to produce a sequence *less* random than the original sequences, if $\langle X_n \rangle$ and $\langle Y_n \rangle$ are strongly related, as shown in exercise 3. Such problems do not seem to arise with Algorithm B. Since Algorithm B won't make a sequence any less random, and since it enhances the randomness with very little extra cost, it can be recommended for use in combination with any other random number generator.

Shuffling methods have an inherent defect, however: They change only the order of the generated numbers, not the numbers themselves. For most purposes the order is the critical thing, but if a random number generator fails the "birthday spacings" test discussed in Section 3.3.2 or the random-walk test of exercise 3.3.2–31 it will not fare much better after it has been shuffled. Shuffling

<!-- [Vol. 2 | Book Page 35 | PDF Page 47] -->

also has the comparative disadvantage that it does not allow us to start at a given place in the period, or to skip quickly from $X_n$ to $X_{n+k}$ for large $k$.

Many people have therefore suggested combining two sequences $\langle X_n \rangle$ and $\langle Y_n \rangle$ in a much simpler way, which avoids both of the defects of shuffling: We can use a combination like

$$
Z_n = (X_n - Y_n) \bmod m
\tag{15}
$$

when $0 \le X_n < m$ and $0 \le Y_n < m' \le m$. Exercises 13 and 14 discuss the period length of such sequences; exercise 3.3.2–23 shows that (15) tends to enhance the randomness when the seeds $X_0$ and $Y_0$ are chosen independently.

An even simpler way to remove the structural biases of arithmetically generated numbers was proposed already in the early days of computing by J. Todd and O. Taussky Todd [*Symp. on Monte Carlo Methods* (Wiley, 1956), 15–28]: We can just throw away some numbers of the sequence. Their suggestion was of little use with linear congruential generators, but it has become quite appropriate nowadays in connection with generators like (7) that have extremely long periods, because we have plenty of numbers to discard.

The simplest way to improve the randomness of (7) is to use only every $j$th term, for some small $j$. But a better scheme, which may be even simpler, is to use (7) to produce, say, $500$ random numbers in an array and to use only the first $55$ of them. After those $55$ have been consumed, we generate $500$ more in the same way. This idea was proposed by Martin Lüscher [*Computer Physics Communications* **79** (1994), 100–110], motivated by the theory of chaos in dynamical systems: We can regard (7) as a process that maps $55$ values $(X_{n-55}, \dots, X_{n-1})$ into another vector of $55$ values $(X_{n+t-55}, \dots, X_{n+t-1})$. Suppose we generate $t \ge 55$ values and use the first $55$ of them. Then if $t = 55$ the new vector of values is rather close to the old; but if $t \approx 500$ there is almost no correlation between old and new (see exercise 33). For the analogous case of add-with-carry or subtract-with-borrow generators (exercise 3.2.1.1–14), the vectors are in fact known to be the radix-$b$ representation of numbers in a linear congruential generator, and the relevant multiplier when we generate $t$ numbers at a time is $b^{-t}$. Lüscher's theory for this case can therefore be confirmed with the spectral test of Section 3.3.4. A portable random number generator, based on a lagged Fibonacci sequence enhanced with Lüscher's approach, appears in Section 3.6, together with further commentary.

Random number generators typically do only a few multiplications and/or additions to get from one element of the sequence to the next. When such generators are combined as suggested above, common sense tells us that the resulting sequences ought to be indistinguishable from truly random numbers. But intuitive hunches are no substitute for rigorous mathematical proof. If we are willing to do more work—say $1000$ or $1000000$ times as much—we can obtain sequences for which substantially better theoretical guarantees of randomness are available.

For example, consider the sequence of bits $B_1, B_2, \dots$ generated by

$$
X_{n+1} = X_n^2 \bmod M, \qquad B_n = X_n \bmod 2,
\tag{16}
$$

<!-- [Vol. 2 | Book Page 36 | PDF Page 48] -->

[Blum, Blum, and Shub, *SICOMP* **15** (1986), 364–383], or the more elaborate sequence generated by

$$
X_{n+1} = X_n^2 \bmod M, \qquad B_n = X_n \cdot Z \bmod 2,
\tag{17}
$$

where the dot product of $r$-bit binary numbers $(x_{r-1} \dots x_0)_2$ and $(z_{r-1} \dots z_0)_2$ is $x_{r-1}z_{r-1} + \dots + x_0z_0$; here $Z$ is an $r$-bit "mask," and $r$ is the number of bits in $M$. The modulus $M$ should be the product of two large primes of the form $4k + 3$, and the starting value $X_0$ should be relatively prime to $M$. Rule (17), suggested by Leonid Levin, is a take-off on von Neumann's original middle-square method; we will call it the *muddle-square method*, because it jumbles the bits of the squares. Rule (16) is, of course, the special case $Z = 1$.

Section 3.5F contains a proof that, when $X_0$, $Z$, and $M$ are chosen at random, the sequences generated by (16) and (17) pass all statistical tests for randomness that require no more work than factoring large numbers. In other words, the bits cannot be distinguished from truly random numbers by any computation lasting less than $100$ years on today's fastest computers, when $M$ is suitably large, unless it is possible to find the factors of a nontrivial fraction of such numbers much more rapidly than is presently known. Formula (16) is simpler than (17), but the modulus $M$ in (16) has to be somewhat larger than it does in (17) if we want to achieve the same statistical guarantees.

### EXERCISES

**► 1.** $[12]$ In practice, we form random numbers using $X_{n+1} = (aX_n + c) \bmod m$, where the $X$'s are *integers*, afterwards treating them as the *fractions* $U_n = X_n/m$. The recurrence relation for $U_n$ is actually

$$
U_{n+1} = (aU_n + c/m) \bmod 1.
$$

Discuss the generation of random sequences using this relation *directly*, by making use of floating point arithmetic on the computer.

**► 2.** $[M20]$ A good source of random numbers will have $X_{n-1} < X_{n+1} < X_n$ about one-sixth of the time, since each of the six possible relative orders of $X_{n-1}$, $X_n$, and $X_{n+1}$ should be equally probable. However, show that the ordering above *never* occurs if the Fibonacci sequence (5) is used.

**3.** $[23]$ (a) What sequence comes from Algorithm M if

$$
X_0 = 0,\quad X_{n+1} = (5X_n + 3) \bmod 8,\qquad Y_0 = 0,\quad Y_{n+1} = (5Y_n + 1) \bmod 8,
$$

and $k = 4$? (Note that the potency is two, so $\langle X_n \rangle$ and $\langle Y_n \rangle$ aren't extremely random to start with.) (b) What happens if Algorithm B is applied to this same sequence $\langle X_n \rangle$ with $k = 4$?

**4.** $[00]$ Why is the most significant byte used in the first line of program (14), instead of some other byte?

**► 5.** $[20]$ Discuss using $X_n = Y_n$ in Algorithm M, in order to improve the speed of generation. Is the result analogous to Algorithm B?

**6.** $[10]$ In the binary method (10), the text states that the low-order bit of `X` is random, if the code is performed repeatedly. Why isn't the entire *word* `X` random?

<!-- [Vol. 2 | Book Page 37 | PDF Page 49] -->

**7.** $[20]$ Show that a complete sequence of length $2^e$ (that is, a sequence in which each of the $2^e$ possible sets of $e$ adjacent bits occurs just once in the period) may be obtained if program (10) is changed to the following:

$$
\begin{array}{ll@{\qquad}ll@{\qquad}ll@{\qquad}ll}
\mathtt{LDA} & \mathtt{X} & \mathtt{LDA} & \mathtt{A} & \mathtt{JNOV} & \mathtt{*+3} & \mathtt{XOR} & \mathtt{A} \\
\mathtt{JANZ} & \mathtt{*+2} & \mathtt{ADD} & \mathtt{X} & \mathtt{JAZ} & \mathtt{*+2} & \mathtt{STA} & \mathtt{X} \quad \blacksquare
\end{array}
$$

**8.** $[M39]$ Prove that the quadratic congruential sequence (3) has period length $m$ if and only if the following conditions are satisfied:
- **i)** $c$ is relatively prime to $m$;
- **ii)** $d$ and $a - 1$ are both multiples of $p$, for all odd primes $p$ dividing $m$;
- **iii)** $d$ is even, and $d \equiv a - 1 \pmod 4$, if $m$ is a multiple of $4$;
  $d \equiv a - 1 \pmod 2$, if $m$ is a multiple of $2$;
- **iv)** $d \not\equiv 3c \pmod 9$, if $m$ is a multiple of $9$.

[*Hint:* The sequence defined by $X_0 = 0$, $X_{n+1} = dX_n^2 + aX_n + c$ modulo $m$ has a period of length $m$ only if the same sequence modulo any divisor $r$ of $m$ has period length $r$.]

**► 9.** $[M24]$ (R. R. Coveyou.) Use the result of exercise 8 to prove that the modified middle-square method (4) has a period of length $2^{e-2}$.

**10.** $[M29]$ Show that if $X_0$ and $X_1$ are not both even and if $m = 2^e$, the period of the Fibonacci sequence (5) is $3 \cdot 2^{e-1}$.

**11.** $[M36]$ The purpose of this exercise is to analyze certain properties of integer sequences satisfying the recurrence relation

$$
X_n = a_1 X_{n-1} + \dots + a_k X_{n-k}, \qquad n \ge k.
$$

If we can calculate the period length of this sequence modulo $m = p^e$, when $p$ is prime, the period length with respect to an arbitrary modulus $m$ is the least common multiple of the period lengths for the prime power factors of $m$.
- **a)** If $f(z)$, $a(z)$, $b(z)$ are polynomials with integer coefficients, let us write $a(z) \equiv b(z) \pmod{f(z)\text{ and }m}$ if $a(z) = b(z) + f(z)u(z) + mv(z)$ for some polynomials $u(z)$ and $v(z)$ with integer coefficients. Prove that the following statement holds when $f(0) = 1$ and $p^e > 2$: If $z^\lambda \equiv 1 \pmod{f(z)\text{ and }p^e}$ and $z^\lambda \not\equiv 1 \pmod{f(z)\text{ and }p^{e+1}}$, then $z^{p\lambda} \equiv 1 \pmod{f(z)\text{ and }p^{e+1}}$ and $z^{p\lambda} \not\equiv 1 \pmod{f(z)\text{ and }p^{e+2}}$.
- **b)** Let $f(z) = 1 - a_1 z - \dots - a_k z^k$, and let

$$
G(z) = 1/f(z) = A_0 + A_1 z + A_2 z^2 + \dots\,.
$$

Let $\lambda(m)$ denote the period length of $\langle A_n \bmod m \rangle$. Prove that $\lambda(m)$ is the smallest positive integer $\lambda$ such that $z^\lambda \equiv 1 \pmod{f(z)\text{ and }m}$.
- **c)** Given that $p$ is prime, $p^e > 2$, and $\lambda(p^e) \ne \lambda(p^{e+1})$, prove that $\lambda(p^{e+r}) = p^r \lambda(p^e)$ for all $r \ge 0$. (Thus, to find the period length of the sequence $\langle A_n \bmod 2^e \rangle$, we can compute $\lambda(4)$, $\lambda(8)$, $\lambda(16)$, $\dots$ until we find the smallest $e \ge 3$ such that $\lambda(2^e) \ne \lambda(4)$; then the period length is determined $\bmod 2^e$ for all $e$. Exercise 4.6.3–26 explains how to calculate $X_n$ for large $n$ in $O(\log n)$ operations.)
- **d)** Show that any sequence of integers satisfying the recurrence stated at the beginning of this exercise has the generating function $g(z)/f(z)$, for some polynomial $g(z)$ with integer coefficients.
- **e)** Given that the polynomials $f(z)$ and $g(z)$ in part (d) are relatively prime modulo $p$ (see Section 4.6.1), prove that the sequence $\langle X_n \bmod p^e \rangle$ has exactly the same

<!-- [Vol. 2 | Book Page 38 | PDF Page 50] -->

period length as the special sequence $\langle A_n \bmod p^e \rangle$ in (b). (No longer period could be obtained by *any* choice of $X_0, \dots, X_{k-1}$, since the general sequence is a linear combination of "shifts" of the special sequence.) [*Hint:* By exercise 4.6.2–22 (Hensel's lemma), there exist polynomials such that $a(z)f(z) + b(z)g(z) \equiv 1 \pmod{p^e}$.]

**► 12.** $[M28]$ Find integers $X_0$, $X_1$, $a$, $b$, and $c$ such that the sequence

$$
X_{n+1} = (aX_n + bX_{n-1} + c) \bmod 2^e, \qquad n \ge 1,
$$

has the longest period length of all sequences of this type. [*Hint:* It follows that $X_{n+2} = \bigl((a + 1)X_{n+1} + (b - a)X_n - bX_{n-1}\bigr) \bmod 2^e$; see exercise 11(c).]

**13.** $[M20]$ Let $\langle X_n \rangle$ and $\langle Y_n \rangle$ be sequences of integers $\bmod m$ with periods of lengths $\lambda_1$ and $\lambda_2$, and combine them by letting $Z_n = (X_n + Y_n) \bmod m$. Show that if $\lambda_1$ and $\lambda_2$ are relatively prime, the sequence $\langle Z_n \rangle$ has a period of length $\lambda_1\lambda_2$.

**14.** $[M24]$ Let $X_n$, $Y_n$, $Z_n$, $\lambda_1$, $\lambda_2$ be as in the previous exercise. Suppose that the prime factorization of $\lambda_1$ is $2^{e_2}3^{e_3}5^{e_5}\dots$, and similarly suppose that $\lambda_2 = 2^{f_2}3^{f_3}5^{f_5}\dots\,$. Let $g_p = (\max(e_p, f_p)$ if $e_p \ne f_p$, otherwise $0)$, and let $\lambda_0 = 2^{g_2}3^{g_3}5^{g_5}\dots\,$. Show that the period length $\lambda'$ of the sequence $\langle Z_n \rangle$ is a multiple of $\lambda_0$, and it is a divisor of $\lambda = \operatorname{lcm}(\lambda_1, \lambda_2)$. In particular, $\lambda' = \lambda$ if $(e_p \ne f_p$ or $e_p = f_p = 0)$ for each prime $p$.

**15.** $[M27]$ Let the sequence $\langle X_n \rangle$ in Algorithm M have period length $\lambda_1$, and assume that all elements of its period are distinct. Let $q_n = \min\{r \mid r > 0\text{ and }\lfloor kY_{n-r}/m \rfloor = \lfloor kY_n/m \rfloor\}$. Assume that $q_n < \frac{1}{2}\lambda_1$ for all $n \ge n_0$, and that the sequence $\langle q_n \rangle$ has period length $\lambda_2$. Let $\lambda$ be the least common multiple of $\lambda_1$ and $\lambda_2$. Prove that the output sequence $\langle Z_n \rangle$ produced by Algorithm M has a period of length $\lambda$.

**► 16.** $[M28]$ Let $\mathtt{CONTENTS(A)}$ in method (10) be $(a_1 a_2 \dots a_k)_2$ in binary notation. Show that the generated sequence of low-order bits $X_0, X_1, \dots$ satisfies the relation

$$
X_n = (a_1 X_{n-1} + a_2 X_{n-2} + \dots + a_k X_{n-k}) \bmod 2.
$$

[This may be regarded as another way to define the sequence, although the connection between this relation and the efficient code (10) is not apparent at first glance!]

**17.** $[M33]$ (M. H. Martin, 1934.) Let $m$ and $k$ be positive integers, and let $X_1 = X_2 = \dots = X_k = 0$. For all $n > 0$, set $X_{n+k}$ equal to the largest nonnegative value $y < m$ such that the $k$-tuple $(X_{n+1}, \dots, X_{n+k-1}, y)$ has not already occurred in the sequence; in other words, $(X_{n+1}, \dots, X_{n+k-1}, y)$ must differ from $(X_{r+1}, \dots, X_{r+k})$ for $0 \le r < n$. In this way, each possible $k$-tuple will occur at most once in the sequence. Eventually the process will terminate, when we reach a value of $n$ such that $(X_{n+1}, \dots, X_{n+k-1}, y)$ has already occurred in the sequence for all nonnegative $y < m$. For example, if $m = k = 3$ the sequence is $00022212202112102012001110100$, and the process terminates at this point. (a) Prove that when the sequence terminates, we have $X_{n+1} = \dots = X_{n+k-1} = 0$. (b) Prove that *every* $k$-tuple $(a_1, a_2, \dots, a_k)$ of elements with $0 \le a_j < m$ occurs in the sequence; hence the sequence terminates when $n = m^k$. [*Hint:* Prove that the $k$-tuple $(a_1, \dots, a_s, 0, \dots, 0)$ appears, when $a_s \ne 0$, by induction on $s$.] Note that if we now define $f(X_n, \dots, X_{n+k-1}) = X_{n+k}$ for $1 \le n \le m^k$, setting $X_{m^k+k} = 0$, we obtain a function of maximum possible period.

**18.** $[M22]$ Let $\langle X_n \rangle$ be the sequence of bits generated by method (10), with $k = 35$ and $\mathtt{CONTENTS(A)} = (00000000000000000000000000000000101)_2$. Let $U_n$ be the binary fraction $(.X_{nk} X_{nk+1} \dots X_{nk+k-1})_2$; show that this sequence $\langle U_n \rangle$ fails the serial test on pairs (Section 3.3.2B) when $d = 8$.

<!-- [Vol. 2 | Book Page 39 | PDF Page 51] -->

**19.** $[M41]$ For each prime $p$ specified in the first column of Table 2 in Section 4.5.4, find suitable constants $a_1$ and $a_2$ as suggested in the text, such that the period length of (8), when $k = 2$, is $p^2 - 1$. (See Eq. 3.3.4–(39) for an example.)

**20.** $[M40]$ Calculate constants suitable for use as $\mathtt{CONTENTS(A)}$ in method (10), having approximately the same number of zeros as ones, for $2 \le k \le 64$.

**21.** $[M35]$ (D. Rees.) The text explains how to find functions $f$ such that the sequence (11) has period length $m^k - 1$, provided that $m$ is prime and $X_0, \dots, X_{k-1}$ are not all zero. Show that such functions can be modified to obtain sequences of type (11) with period length $m^k$, for *all* integers $m$. [*Hints:* Consider Lemma 3.2.1.2Q, the trick of exercise 7, and sequences such as $\langle pX_{2n} + X_{2n+1} \rangle$.]

**► 22.** $[M24]$ The text restricts discussion of the extended linear sequences (8) to the case that $m$ is prime. Prove that reasonably long periods can also be obtained when $m$ is "squarefree," that is, the product of distinct primes. (Examination of Table 3.2.1.1–1 shows that $m = w \pm 1$ often satisfies this hypothesis; many of the results of the text can therefore be carried over to that case, which is somewhat more convenient for calculation.)

**► 23.** $[20]$ Discuss the sequence defined by $X_n = (X_{n-55} - X_{n-24}) \bmod m$ as an alternative to (7).

**24.** $[M20]$ Let $0 < l < k$. Prove that the sequence of bits defined by the recurrence $X_n = (X_{n-k+l} + X_{n-k}) \bmod 2$ has period length $2^k - 1$ whenever the sequence defined by $Y_n = (Y_{n-l} + Y_{n-k}) \bmod 2$ does.

**25.** $[26]$ Discuss the alternative to Program A that changes all $55$ entries of the $Y$ table every $55$th time a random number is required.

**26.** $[M48]$ (J. F. Reiser.) Let $p$ be prime and let $k$ be a positive integer. Given integers $a_1, \dots, a_k$ and $x_1, \dots, x_k$, let $\lambda_\alpha$ be the period of the sequence $\langle X_n \rangle$ generated by the recurrence

$$
X_n = x_n \bmod p^\alpha,\quad 0 \le n < k;\qquad X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod p^\alpha,\quad n \ge k;
$$

and let $N_\alpha$ be the number of $0$s that occur in the period (the number of indices $j$ such that $\mu_\alpha \le j < \mu_\alpha + \lambda_\alpha$ and $X_j = 0$). Prove or disprove the following conjecture: There exists a constant $c$ (depending possibly on $p$ and $k$ and $a_1, \dots, a_k$) such that $N_\alpha \le c p^{\alpha(k-2)/(k-1)}$ for all $\alpha$ and all $x_1, \dots, x_k$.

[*Notes:* Reiser has proved that if the recurrence has maximum period length $\bmod p$ (that is, if $\lambda_1 = p^k - 1$), and if the conjecture holds, then the $k$-dimensional discrepancy of $\langle X_n \rangle$ will be $O(\alpha^k p^{-\alpha/(k-1)})$ as $\alpha \to \infty$; thus an additive generator like (7) would be well distributed in $55$ dimensions, when $m = 2^e$ and the entire period is considered. (See Section 3.3.4 for the definition of discrepancy in $k$ dimensions.) The conjecture is a very weak condition, for if $\langle X_n \rangle$ takes on each value about equally often and if $\lambda_\alpha = p^{\alpha-1}(p^k - 1)$, the quantity $N_\alpha \approx (p^k - 1)/p$ does not grow at all as $\alpha$ increases. Reiser has verified the conjecture for $k = 3$. On the other hand he has shown that it is possible to find unusually bad starting values $x_1, \dots, x_k$ (depending on $\alpha$) so that $N_{2\alpha} \ge p^\alpha$, provided that $\lambda_\alpha = p^{\alpha-1}(p^k - 1)$ and $k \ge 3$ and $\alpha$ is sufficiently large.]

**27.** $[M30]$ Suppose Algorithm B is being applied to a sequence $\langle X_n \rangle$ whose period length is $\lambda$, where $\lambda \gg k$. Show that for fixed $k$ and all sufficiently large $\lambda$, the output of the sequence will eventually be periodic with the same period length $\lambda$, unless $\langle X_n \rangle$ isn't very random to start with. [*Hint:* Find a pattern of consecutive values of $\lfloor kX_n/m \rfloor$ that causes Algorithm B to "synchronize" its subsequent behavior.]

<!-- [Vol. 2 | Book Page 40 | PDF Page 52] -->

**28.** $[40]$ (A. G. Waterman.) Experiment with linear congruential sequences with $m$ the square or cube of the computer word size, while $a$ and $c$ are single-precision numbers.

**► 29.** $[40]$ Find a good way to compute the function $f(x_1, \dots, x_k)$ defined by Martin's sequence in exercise 17, given only the $k$-tuple $(x_1, \dots, x_k)$.

**30.** $[M37]$ (R. P. Brent.) Let $f(x) = x^k - a_1 x^{k-1} - \dots - a_k$ be a primitive polynomial modulo $2$, and suppose that $X_0, \dots, X_{k-1}$ are integers not all even.
- **a)** Prove that the period of the recurrence $X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod 2^e$ is $2^{e-1}(2^k - 1)$ for all $e \ge 1$ if and only if $f(x)^2 + f(-x)^2 \not\equiv 2f(x^2)$ and $f(x)^2 + f(-x)^2 \not\equiv 2(-1)^k f(-x^2) \pmod 8$. [*Hint:* We have $x^{2^k} \equiv -x \pmod{4\text{ and }f(x)}$ if and only if $f(x)^2 + f(-x)^2 \equiv 2f(x^2) \pmod 8$.]
- **b)** Prove that this condition always holds when the polynomial $f(x) = x^k \pm x^l \pm 1$ is primitive modulo $2$ and $k > 2$.

**31.** $[M30]$ (G. Marsaglia.) What is the period length of the sequence (7$'$) when $m = 2^e \ge 8$? Assume that $X_0, \dots, X_{54}$ are not all $\equiv \pm 1 \pmod 8$.

**32.** $[M21]$ What recurrences are satisfied by the elements of the subsequences $\langle X_{2n} \rangle$ and $\langle X_{3n} \rangle$, when $X_n = (X_{n-24} + X_{n-55}) \bmod m$?

**► 33.** $[M23]$ (a) Let $g_n(z) = X_{n+30} + X_{n+29}z + \dots + X_n z^{30} + X_{n+54}z^{31} + \dots + X_{n+31}z^{54}$, where the $X$'s satisfy the lagged Fibonacci recurrence (7). Find a simple relation between $g_n(z)$ and $g_{n+t}(z)$. (b) Express $X_{500}$ in terms of $X_0, \dots, X_{54}$.

**34.** $[M25]$ Prove that the inversive congruential sequence (12) has period $p + 1$ if and only if the polynomial $f(x) = x^2 - cx - a$ has the following two properties: (i) $x^{p+1} \bmod f(x)$ is a nonzero constant, when computed with polynomial arithmetic modulo $p$; (ii) $x^{(p+1)/q} \bmod f(x)$ has degree $1$ for every prime $q$ that divides $p + 1$. [*Hint:* Consider powers of the matrix $\bigl(\begin{smallmatrix} 0 & 1 \\ a & c \end{smallmatrix}\bigr)$.]

**35.** $[HM35]$ How many pairs $(a, c)$ satisfy the conditions of exercise 34?

**36.** $[M25]$ Prove that the inversive congruential sequence $X_{n+1} = (aX_n^{-1} + c) \bmod 2^e$, $X_0 = 1$, $e \ge 3$, has period length $2^{e-1}$ whenever $a \bmod 4 = 1$ and $c \bmod 4 = 2$.

**► 37.** $[HM32]$ Let $p$ be prime and assume that $X_{n+1} = (aX_n^{-1} + c) \bmod p$ defines an inversive congruential sequence of period $p + 1$. Also let $0 \le b_1 < \dots < b_d \le p$, and consider the set

$$
V = \{(X_{n+b_1}, X_{n+b_2}, \dots, X_{n+b_d}) \mid 0 \le n \le p\text{ and }X_{n+b_j} \ne \infty\text{ for }1 \le j \le d\}.
$$

This set contains $p + 1 - d$ vectors, any $d$ of which lie in some $(d - 1)$-dimensional hyperplane $H = \{(v_1, \dots, v_d) \mid r_1 v_1 + \dots + r_d v_d \equiv r_0 \pmod p\}$, where $(r_1, \dots, r_d) \not\equiv (0, \dots, 0)$. Prove that no $d + 1$ vectors of $V$ lie in the same hyperplane.
