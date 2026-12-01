<!-- [Vol. 2 | Book Page 10 | PDF Page 22] -->

# 3.2. GENERATING UNIFORM RANDOM NUMBERS

IN THIS SECTION we shall consider methods for generating a sequence of random fractions—random *real numbers $U_n$, uniformly distributed between zero and one*. Since a computer can represent a real number with only finite accuracy, we shall actually be generating integers $X_n$ between zero and some number $m$; the fraction

$$
U_n = X_n / m
$$

will then lie between zero and one. Usually $m$ is the word size of the computer, so $X_n$ may be regarded (conservatively) as the integer contents of a computer word with the radix point assumed at the extreme right, and $U_n$ may be regarded (liberally) as the contents of the same word with the radix point assumed at the extreme left.

## 3.2.1. The Linear Congruential Method

By far the most popular random number generators in use today are special cases of the following scheme, introduced by D. H. Lehmer in 1949. [See *Proc. 2nd Symp. on Large-Scale Digital Calculating Machinery* (Cambridge, Mass.: Harvard University Press, 1951), 141–146.] We choose four magic integers:

$$
\begin{array}{r@{\quad}l@{\quad}l}
m, & \text{the modulus;} & 0 < m. \\
a, & \text{the multiplier;} & 0 \le a < m. \\
c, & \text{the increment;} & 0 \le c < m. \\
X_0, & \text{the starting value;} & 0 \le X_0 < m.
\end{array}
\tag{1}
$$

The desired sequence of random numbers $\langle X_n \rangle$ is then obtained by setting

$$
X_{n+1} = (aX_n + c) \bmod m, \qquad n \ge 0.
\tag{2}
$$

This is called a *linear congruential sequence*. Taking the remainder $\bmod m$ is somewhat like determining where a ball will land in a spinning roulette wheel.

For example, the sequence obtained when $m = 10$ and $X_0 = a = c = 7$ is

$$
7,\ 6,\ 9,\ 0,\ 7,\ 6,\ 9,\ 0,\ \dots\,.
\tag{3}
$$

As this example shows, the sequence is not always "random" for all choices of $m$, $a$, $c$, and $X_0$; the principles of choosing the magic numbers appropriately will be investigated carefully in later parts of this chapter.

Example (3) illustrates the fact that the congruential sequences always get into a loop: There is ultimately a cycle of numbers that is repeated endlessly. This property is common to all sequences having the general form $X_{n+1} = f(X_n)$, when $f$ transforms a finite set into itself; see exercise 3.1–6. The repeating cycle is called the *period*; sequence (3) has a period of length 4. A useful sequence will of course have a relatively long period.

The special case $c = 0$ deserves explicit mention, since the number generation process is a little faster when $c = 0$ than it is when $c \ne 0$. We shall see later that the restriction $c = 0$ cuts down the length of the period of the sequence, but it is still possible to make the period reasonably long. Lehmer's original

<!-- [Vol. 2 | Book Page 11 | PDF Page 23] -->

generation method had $c = 0$, although he mentioned $c \ne 0$ as a possibility; the fact that $c \ne 0$ can lead to longer periods is due to Thomson [*Comp. J.* **1** (1958), 83, 86] and, independently, to Rotenberg [*JACM* **7** (1960), 75–77]. The terms *multiplicative congruential method* and *mixed congruential method* are used by many authors to denote linear congruential sequences with $c = 0$ and $c \ne 0$, respectively.

The letters $m$, $a$, $c$, and $X_0$ will be used throughout this chapter in the sense described above. Furthermore, we will find it useful to define

$$
b = a - 1,
\tag{4}
$$

in order to simplify many of our formulas.

We can immediately reject the case $a = 1$, for this would mean that $X_n = (X_0 + nc) \bmod m$, and the sequence would certainly not behave as a random sequence. The case $a = 0$ is even worse. Hence for practical purposes we may assume that

$$
a \ge 2, \qquad b \ge 1.
\tag{5}
$$

Now we can prove a generalization of Eq. (2),

$$
X_{n+k} = \bigl(a^k X_n + (a^k - 1)c/b\bigr) \bmod m, \qquad k \ge 0, \quad n \ge 0,
\tag{6}
$$

which expresses the $(n+k)$th term directly in terms of the $n$th term. (The special case $n = 0$ in this equation is worthy of note.) It follows that the subsequence consisting of every $k$th term of $\langle X_n \rangle$ is another linear congruential sequence, having the multiplier $a^k \bmod m$ and the increment $\bigl((a^k - 1)c/b\bigr) \bmod m$.

An important corollary of (6) is that the general sequence defined by $m$, $a$, $c$, and $X_0$ can be expressed very simply in terms of the special case where $c = 1$ and $X_0 = 0$. Let

$$
Y_0 = 0, \qquad Y_{n+1} = (aY_n + 1) \bmod m.
\tag{7}
$$

According to Eq. (6) we will have $Y_k \equiv (a^k - 1)/b \pmod m$, hence the general sequence defined in (2) satisfies

$$
X_n = (AY_n + X_0) \bmod m, \qquad \text{where } A = (X_0 b + c) \bmod m.
\tag{8}
$$

### EXERCISES

**1.** $[10]$ Example (3) shows a situation in which $X_4 = X_0$, so the sequence begins again from the beginning. Give an example of a linear congruential sequence with $m = 10$ for which $X_0$ never appears again in the sequence.

**► 2.** $[M20]$ Show that if $a$ and $m$ are relatively prime, the number $X_0$ will always appear in the period.

**3.** $[M10]$ If $a$ and $m$ are not relatively prime, explain why the sequence will be somewhat handicapped and probably not very random; hence we will generally want the multiplier $a$ to be relatively prime to the modulus $m$.

**4.** $[11]$ Prove Eq. (6).

**5.** $[M20]$ Equation (6) holds for $k \ge 0$. If possible, give a formula that expresses $X_{n+k}$ in terms of $X_n$ for *negative* values of $k$.

<!-- [Vol. 2 | Book Page 12 | PDF Page 24] -->

### 3.2.1.1. Choice of modulus.

Our current goal is to find good values for the parameters that define a linear congruential sequence. Let us first consider the proper choice of the number $m$. We want $m$ to be rather large, since the period cannot have more than $m$ elements. (Even if we intend to generate only random zeros and ones, we should *not* take $m = 2$, for then the sequence would at best have the form $\dots, 0, 1, 0, 1, 0, 1, \dots$! Methods for getting random zeros and ones from linear congruential sequences are discussed in Section 3.4.)

Another factor that influences our choice of $m$ is speed of generation: We want to pick a value so that the computation of $(aX_n + c) \bmod m$ is fast.

Consider `MIX` as an example. We can compute $y \bmod m$ by putting $y$ in registers A and X and dividing by $m$; assuming that $y$ and $m$ are positive, we see that $y \bmod m$ will then appear in register X. But division is a comparatively slow operation, and it can be avoided if we take $m$ to be a value that is especially convenient, such as the *word size* of our computer.

Let $w$ be the computer's word size, namely $2^e$ on an $e$-bit binary computer or $10^e$ on an $e$-digit decimal machine. (In this book we shall often use the letter $e$ to denote an arbitrary integer exponent, instead of the base of natural logarithms, hoping that the context will make our notation unambiguous. Physicists have a similar problem when they use $e$ for the charge on an electron.) The result of an addition operation is usually given modulo $w$, except on ones'-complement machines; and multiplication $\bmod w$ is also quite simple, since the desired result is the lower half of the product. Thus, the following program computes the quantity $(aX + c) \bmod w$ efficiently:

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{A} & \mathrm{rA} \leftarrow a. \\
\mathtt{MUL} & \mathtt{X} & \mathrm{rAX} \leftarrow (\mathrm{rA}) \cdot X. \\
\mathtt{SLAX} & \mathtt{5} & \mathrm{rA} \leftarrow \mathrm{rAX} \bmod w. \\
\mathtt{ADD} & \mathtt{C} & \mathrm{rA} \leftarrow (\mathrm{rA} + c) \bmod w.\quad \blacksquare
\end{array}
\tag{1}
$$

The result appears in register A. The overflow toggle might be on at the conclusion of these instructions; if that is undesirable, the code should be followed by, say, "`JOV *+1`" to turn it off.

A clever technique that is less commonly known can be used to perform computations modulo $w + 1$. For reasons to be explained later, we will generally want $c = 0$ when $m = w + 1$, so we merely need to compute $(aX) \bmod (w + 1)$. The following program does this:

$$
\begin{array}{rll@{\qquad}l}
\textit{01} & \mathtt{LDAN} & \mathtt{X} & \mathrm{rA} \leftarrow -X. \\
\textit{02} & \mathtt{MUL} & \mathtt{A} & \mathrm{rAX} \leftarrow (\mathrm{rA}) \cdot a. \\
\textit{03} & \mathtt{STX} & \mathtt{TEMP} & \\
\textit{04} & \mathtt{SUB} & \mathtt{TEMP} & \mathrm{rA} \leftarrow \mathrm{rA} - \mathrm{rX}. \\
\textit{05} & \mathtt{JANN} & \mathtt{*+3} & \text{Exit if } \mathrm{rA} \ge 0. \\
\textit{06} & \mathtt{INCA} & \mathtt{2} & \mathrm{rA} \leftarrow \mathrm{rA} + 2. \\
\textit{07} & \mathtt{ADD} & \mathtt{=}w-1\mathtt{=} & \mathrm{rA} \leftarrow \mathrm{rA} + w - 1.\ \text{(See exercise 3.)}\quad \blacksquare
\end{array}
\tag{2}
$$

Register A now contains the value $(aX) \bmod (w + 1)$. Of course, this value might lie anywhere between $0$ and $w$, inclusive, so the reader may legitimately wonder how we can represent so many values in the A-register! (The register obviously

<!-- [Vol. 2 | Book Page 13 | PDF Page 25] -->

cannot hold a number larger than $w - 1$.) The answer is that overflow will be on after program (2) if and only if the result equals $w$, assuming that overflow was initially off. We could represent $w$ by $0$, since (2) will not normally be used when $X = 0$; but it is most convenient simply to reject the value $w$ if it appears in the congruential sequence modulo $w + 1$. Then we can also avoid overflow, simply by changing lines 05 and 06 of (2) to "`JANN *+4; INCA 2; JAP *-5`".

To prove that code (2) actually does determine $(aX) \bmod (w + 1)$, note that in line 04 we are subtracting the lower half of the product from the upper half. No overflow can occur at this step; and if $aX = qw + r$, with $0 \le r < w$, we will have the quantity $r - q$ in register A after line 04. Now

$$
aX = q(w + 1) + (r - q),
$$

and we have $-w < r - q < w$ since $q < w$; hence $(aX) \bmod (w + 1)$ equals either $r - q$ or $r - q + (w + 1)$, depending on whether $r - q \ge 0$ or $r - q < 0$.

A similar technique can be used to get the product of two numbers modulo $(w - 1)$; see exercise 8.

In later sections we shall require a knowledge of the prime factors of $m$ in order to choose the multiplier $a$ correctly. Table 1 lists the complete factorization of $w \pm 1$ into primes for nearly every known computer word size; the methods of Section 4.5.4 can be used to extend this table if desired.

The reader may well ask why we bother to consider using $m = w \pm 1$, when the choice $m = w$ is so manifestly convenient. The reason is that *when $m = w$, the right-hand digits of $X_n$ are much less random than the left-hand digits*. If $d$ is a divisor of $m$, and if

$$
Y_n = X_n \bmod d,
\tag{3}
$$

we can easily show that

$$
Y_{n+1} = (aY_n + c) \bmod d.
\tag{4}
$$

(For $X_{n+1} = aX_n + c - qm$ for some integer $q$, and taking both sides $\bmod d$ causes the quantity $qm$ to drop out when $d$ is a factor of $m$.)

To illustrate the significance of Eq. (4), let us suppose, for example, that we have a binary computer. If $m = w = 2^e$, the low-order four bits of $X_n$ are the numbers $Y_n = X_n \bmod 2^4$. The gist of Eq. (4) is that the low-order four bits of $\langle X_n \rangle$ form a congruential sequence that has a period of length 16 or less. Similarly, the low-order five bits are periodic with a period of at most 32; and the least significant bit of $X_n$ is either constant or strictly alternating.

This situation does not occur when $m = w \pm 1$; in such a case, the low-order bits of $X_n$ will behave just as randomly as the high-order bits do. If, for example, $w = 2^{35}$ and $m = 2^{35} - 1$, the numbers of the sequence will not be very random if we consider only their remainders $\bmod 31$, $71$, $127$, or $122921$ (see Table 1); but the low-order bit, which represents the numbers of the sequence taken $\bmod 2$, should be satisfactorily random.

Another alternative is to let $m$ be the largest prime number less than $w$. This prime may be found by using the techniques of Section 4.5.4, and a table of suitably large primes appears in that section.

<!-- [Vol. 2 | Book Page 14 | PDF Page 26] -->

**Table 1**
PRIME FACTORIZATIONS OF $w \pm 1$

| $2^e - 1$ | $e$ | $2^e + 1$ |
|---:|:---:|:---|
| $7 \cdot 31 \cdot 151$ | 15 | $3^2 \cdot 11 \cdot 331$ |
| $3 \cdot 5 \cdot 17 \cdot 257$ | 16 | $65537$ |
| $131071$ | 17 | $3 \cdot 43691$ |
| $3^3 \cdot 7 \cdot 19 \cdot 73$ | 18 | $5 \cdot 13 \cdot 37 \cdot 109$ |
| $524287$ | 19 | $3 \cdot 174763$ |
| $3 \cdot 5^2 \cdot 11 \cdot 31 \cdot 41$ | 20 | $17 \cdot 61681$ |
| $7^2 \cdot 127 \cdot 337$ | 21 | $3^2 \cdot 43 \cdot 5419$ |
| $3 \cdot 23 \cdot 89 \cdot 683$ | 22 | $5 \cdot 397 \cdot 2113$ |
| $47 \cdot 178481$ | 23 | $3 \cdot 2796203$ |
| $3^2 \cdot 5 \cdot 7 \cdot 13 \cdot 17 \cdot 241$ | 24 | $97 \cdot 257 \cdot 673$ |
| $31 \cdot 601 \cdot 1801$ | 25 | $3 \cdot 11 \cdot 251 \cdot 4051$ |
| $3 \cdot 2731 \cdot 8191$ | 26 | $5 \cdot 53 \cdot 157 \cdot 1613$ |
| $7 \cdot 73 \cdot 262657$ | 27 | $3^4 \cdot 19 \cdot 87211$ |
| $3 \cdot 5 \cdot 29 \cdot 43 \cdot 113 \cdot 127$ | 28 | $17 \cdot 15790321$ |
| $233 \cdot 1103 \cdot 2089$ | 29 | $3 \cdot 59 \cdot 3033169$ |
| $3^2 \cdot 7 \cdot 11 \cdot 31 \cdot 151 \cdot 331$ | 30 | $5^2 \cdot 13 \cdot 41 \cdot 61 \cdot 1321$ |
| $2147483647$ | 31 | $3 \cdot 715827883$ |
| $3 \cdot 5 \cdot 17 \cdot 257 \cdot 65537$ | 32 | $641 \cdot 6700417$ |
| $7 \cdot 23 \cdot 89 \cdot 599479$ | 33 | $3^2 \cdot 67 \cdot 683 \cdot 20857$ |
| $3 \cdot 43691 \cdot 131071$ | 34 | $5 \cdot 137 \cdot 953 \cdot 26317$ |
| $31 \cdot 71 \cdot 127 \cdot 122921$ | 35 | $3 \cdot 11 \cdot 43 \cdot 281 \cdot 86171$ |
| $3^3 \cdot 5 \cdot 7 \cdot 13 \cdot 19 \cdot 37 \cdot 73 \cdot 109$ | 36 | $17 \cdot 241 \cdot 433 \cdot 38737$ |
| $223 \cdot 616318177$ | 37 | $3 \cdot 1777 \cdot 25781083$ |
| $3 \cdot 174763 \cdot 524287$ | 38 | $5 \cdot 229 \cdot 457 \cdot 525313$ |
| $7 \cdot 79 \cdot 8191 \cdot 121369$ | 39 | $3^2 \cdot 2731 \cdot 22366891$ |
| $3 \cdot 5^2 \cdot 11 \cdot 17 \cdot 31 \cdot 41 \cdot 61681$ | 40 | $257 \cdot 4278255361$ |
| $13367 \cdot 164511353$ | 41 | $3 \cdot 83 \cdot 8831418697$ |
| $3^2 \cdot 7^2 \cdot 43 \cdot 127 \cdot 337 \cdot 5419$ | 42 | $5 \cdot 13 \cdot 29 \cdot 113 \cdot 1429 \cdot 14449$ |
| $431 \cdot 9719 \cdot 2099863$ | 43 | $3 \cdot 2932031007403$ |
| $3 \cdot 5 \cdot 23 \cdot 89 \cdot 397 \cdot 683 \cdot 2113$ | 44 | $17 \cdot 353 \cdot 2931542417$ |
| $7 \cdot 31 \cdot 73 \cdot 151 \cdot 631 \cdot 23311$ | 45 | $3^3 \cdot 11 \cdot 19 \cdot 331 \cdot 18837001$ |
| $3 \cdot 47 \cdot 178481 \cdot 2796203$ | 46 | $5 \cdot 277 \cdot 1013 \cdot 1657 \cdot 30269$ |
| $2351 \cdot 4513 \cdot 13264529$ | 47 | $3 \cdot 283 \cdot 165768537521$ |
| $3^2 \cdot 5 \cdot 7 \cdot 13 \cdot 17 \cdot 97 \cdot 241 \cdot 257 \cdot 673$ | 48 | $193 \cdot 65537 \cdot 22253377$ |
| $179951 \cdot 3203431780337$ | 59 | $3 \cdot 2833 \cdot 37171 \cdot 1824726041$ |
| $3^2 \cdot 5^2 \cdot 7 \cdot 11 \cdot 13 \cdot 31 \cdot 41 \cdot 61 \cdot 151 \cdot 331 \cdot 1321$ | 60 | $17 \cdot 241 \cdot 61681 \cdot 4562284561$ |
| $7^2 \cdot 73 \cdot 127 \cdot 337 \cdot 92737 \cdot 649657$ | 63 | $3^3 \cdot 19 \cdot 43 \cdot 5419 \cdot 77158673929$ |
| $3 \cdot 5 \cdot 17 \cdot 257 \cdot 641 \cdot 65537 \cdot 6700417$ | 64 | $274177 \cdot 67280421310721$ |

| $10^e - 1$ | $e$ | $10^e + 1$ |
|---:|:---:|:---|
| $3^3 \cdot 7 \cdot 11 \cdot 13 \cdot 37$ | 6 | $101 \cdot 9901$ |
| $3^2 \cdot 239 \cdot 4649$ | 7 | $11 \cdot 909091$ |
| $3^2 \cdot 11 \cdot 73 \cdot 101 \cdot 137$ | 8 | $17 \cdot 5882353$ |
| $3^4 \cdot 37 \cdot 333667$ | 9 | $7 \cdot 11 \cdot 13 \cdot 19 \cdot 52579$ |
| $3^2 \cdot 11 \cdot 41 \cdot 271 \cdot 9091$ | 10 | $101 \cdot 3541 \cdot 27961$ |
| $3^2 \cdot 21649 \cdot 513239$ | 11 | $11^2 \cdot 23 \cdot 4093 \cdot 8779$ |
| $3^3 \cdot 7 \cdot 11 \cdot 13 \cdot 37 \cdot 101 \cdot 9901$ | 12 | $73 \cdot 137 \cdot 99990001$ |
| $3^2 \cdot 11 \cdot 17 \cdot 73 \cdot 101 \cdot 137 \cdot 5882353$ | 16 | $353 \cdot 449 \cdot 641 \cdot 1409 \cdot 69857$ |

<!-- [Vol. 2 | Book Page 15 | PDF Page 27] -->

In most applications, the low-order bits are insignificant, and the choice $m = w$ is quite satisfactory—provided that the programmer using the random numbers does so wisely.

Our discussion so far has been based on a "signed magnitude" computer like `MIX`. Similar ideas apply to machines that use complement notations, although there are some instructive variations. For example, a DECsystem 20 computer has 36 bits with two's complement arithmetic; when it computes the product of two nonnegative integers, the lower half contains the least significant 35 bits with a plus sign. On this machine we should therefore take $w = 2^{35}$, not $2^{36}$. The 32-bit two's complement arithmetic on IBM System/370 computers is different: The lower half of a product contains a full 32 bits. Some programmers have felt that this is a disadvantage, since the lower half can be negative when the operands are positive, and it is a nuisance to correct this; but actually it is a distinct *advantage* from the standpoint of random number generation, since we can take $m = 2^{32}$ instead of $2^{31}$ (see exercise 4).

### EXERCISES

**1.** $[M12]$ In exercise 3.2.1–3 we concluded that the best congruential generators will have the multiplier $a$ relatively prime to $m$. Show that when $m = w$ in this case it is possible to compute $(aX + c) \bmod w$ in just *three* `MIX` instructions, rather than the four in (1), with the result appearing in register X.

**2.** $[16]$ Write a `MIX` subroutine having the following characteristics:

$$
\begin{array}{ll}
\text{Calling sequence:} & \mathtt{JMP\ RANDM} \\[4pt]
\text{Entry conditions:} & \text{Location }\mathtt{XRAND}\text{ contains an integer }X. \\[4pt]
\text{Exit conditions:} & X \leftarrow \mathrm{rA} \leftarrow (aX + c) \bmod w,\ \mathrm{rX} \leftarrow 0,\ \text{overflow off.}
\end{array}
$$

(Thus a call on this subroutine will produce the next random number of a linear congruential sequence.)

**► 3.** $[M25]$ Many computers do not provide the ability to divide a two-word number by a one-word number; they provide only operations on single-word numbers, such as $\operatorname{himult}(x, y) = \lfloor xy/w \rfloor$ and $\operatorname{lomult}(x, y) = xy \bmod w$, when $x$ and $y$ are nonnegative integers less than the word size $w$. Explain how to evaluate $ax \bmod m$ in terms of $\operatorname{himult}$ and $\operatorname{lomult}$, assuming that $0 \le a, x < m < w$ and that $m \perp w$. You may use precomputed constants that depend on $a$, $m$, and $w$.

**► 4.** $[21]$ Discuss the calculation of linear congruential sequences with $m = 2^{32}$ on two's-complement machines such as the System/370 series.

**5.** $[20]$ Given that $m$ is less than the word size, and that $x$ and $y$ are nonnegative integers less than $m$, show that the difference $(x - y) \bmod m$ may be computed in just four `MIX` instructions, without requiring any division. What is the best code for the sum $(x + y) \bmod m$?

**► 6.** $[20]$ The previous exercise suggests that subtraction $\bmod m$ is easier to perform than addition $\bmod m$. Discuss sequences generated by the rule

$$
X_{n+1} = (aX_n - c) \bmod m.
$$

Are these sequences essentially different from linear congruential sequences as defined in the text? Are they more suited to efficient computer calculation?

<!-- [Vol. 2 | Book Page 16 | PDF Page 28] -->

**7.** $[M24]$ What patterns can you spot in Table 1?

**► 8.** $[20]$ Write a `MIX` program analogous to (2) that computes $(aX) \bmod (w - 1)$. The values $0$ and $w - 1$ are to be treated as equivalent in the input and output of your program.

**► 9.** $[M25]$ Most high-level programming languages do not to provide a good way to divide a two-word integer by a one-word integer, nor do they provide the $\operatorname{himult}$ operation of exercise 3. The purpose of this exercise is to find a reasonable way to cope with such limitations when we wish to evaluate $ax \bmod m$ for variable $x$ and for constants $0 < a < m$.
- **a)** Prove that if $q = \lfloor m/a \rfloor$, we have $a(x - (x \bmod q)) = \lfloor x/q \rfloor(m - (m \bmod a))$.
- **b)** Use the identity of (a) to evaluate $ax \bmod m$ without computing any numbers that exceed $m$ in absolute value, assuming that $a^2 \le m$.

**10.** $[M26]$ The solution to exercise 9(b) sometimes works also when $a^2 > m$. Exactly how many multipliers $a$ are there for which the intermediate results in that method never exceed $m$, for all $x$ between $0$ and $m$?

**11.** $[M30]$ Continuing exercise 9, show that it is possible to evaluate $ax \bmod m$ using only the following basic operations:
- **i)** $u \times v$, where $u \ge 0$, $v \ge 0$, and $uv < m$;
- **ii)** $\lfloor u/v \rfloor$, where $0 < v \le u < m$;
- **iii)** $(u - v) \bmod m$, where $0 \le u, v < m$.

In fact, it is always possible to do this with at most 12 operations of types (i) and (ii), and with a bounded number of operations of type (iii), not counting the precomputation of constants that depend on $a$ and $m$. For example, explain how to proceed when $a$ is $62089911$ and $m$ is $2^{31} - 1$. (These constants appear in Table 3.3.4–1.)

**► 12.** $[M28]$ Consider computations by pencil and paper or an abacus.
- **a)** What's a good way to multiply a given 10-digit number by $10$, modulo $9999998999$?
- **b)** Same question, but multiply instead by $999999900$ (modulo $9999998999$).
- **c)** Explain how to compute the powers $999999900^n \bmod 9999998999$, for $n = 1, 2, 3, \dots\,$.
- **d)** Relate such computations to the decimal expansion of $1/9999998999$.
- **e)** Show that these ideas make it possible to implement certain kinds of linear congruential generators that have extremely large moduli, using only a few operations per generated number.

**13.** $[M24]$ Repeat the previous exercise, but with modulus $9999999001$ and with multipliers $10$ and $8999999101$.

**14.** $[M25]$ Generalize the ideas of the previous two exercises, obtaining a large family of linear congruential generators with extremely large moduli.

### 3.2.1.2. Choice of multiplier.

In this section we shall consider how to choose the multiplier $a$ so as to produce a *period of maximum length*. A long period is essential for any sequence that is to be used as a source of random numbers; indeed, we would hope that the period contains considerably more numbers than will ever be used in a single application. Therefore we shall concern ourselves in this section with the question of period length. The reader should keep in mind, however, that a long period is only one desirable criterion for the randomness of

<!-- [Vol. 2 | Book Page 17 | PDF Page 29] -->

a linear congruential sequence. For example, when $a = c = 1$, the sequence is simply $X_{n+1} = (X_n + 1) \bmod m$, and this obviously has a period of length $m$, yet it is anything but random. Other considerations affecting the choice of a multiplier will be given later in this chapter.

Since only $m$ different values are possible, the period surely cannot be longer than $m$. Can we achieve the maximum length, $m$? The example above shows that it is always possible, although the choice $a = c = 1$ does not yield a desirable sequence. Let us investigate *all* possible choices of $a$, $c$, and $X_0$ that give a period of length $m$. It turns out that all such values of the parameters can be characterized very simply; when $m$ is the product of distinct primes, only $a = 1$ will produce the full period, but when $m$ is divisible by a high power of some prime there is considerable latitude in the choice of $a$. The following theorem makes it easy to tell if the maximum period is achieved.

**Theorem A.** *The linear congruential sequence defined by $m$, $a$, $c$, and $X_0$ has period length $m$ if and only if*
- **i)** *$c$ is relatively prime to $m$;*
- **ii)** *$b = a - 1$ is a multiple of $p$, for every prime $p$ dividing $m$;*
- **iii)** *$b$ is a multiple of $4$, if $m$ is a multiple of $4$.*

The ideas used in the proof of this theorem go back at least a hundred years. But the first proof of the theorem in this particular form was given by M. Greenberger in the special case $m = 2^e$ [see *JACM* **8** (1961), 383–389], and the sufficiency of conditions (i), (ii), and (iii) in the general case was shown by Hull and Dobell [see *SIAM Review* **4** (1962), 230–254]. To prove the theorem we will first consider some auxiliary number-theoretic results that are of interest in themselves.

**Lemma P.** *Let $p$ be a prime number, and let $e$ be a positive integer, where $p^e > 2$. If*

$$
x \equiv 1 \pmod{p^e}, \qquad x \not\equiv 1 \pmod{p^{e+1}},
\tag{1}
$$

*then*

$$
x^p \equiv 1 \pmod{p^{e+1}}, \qquad x^p \not\equiv 1 \pmod{p^{e+2}}.
\tag{2}
$$

*Proof.* We have $x = 1 + qp^e$ for some integer $q$ that is not a multiple of $p$. By the binomial formula

$$
\begin{aligned}
x^p &= 1 + \binom{p}{1}qp^e + \dots + \binom{p}{p-1}q^{p-1}p^{(p-1)e} + q^p p^{pe} \\
&= 1 + qp^{e+1}\left(1 + \frac{1}{p}\binom{p}{2}qp^e + \frac{1}{p}\binom{p}{3}q^2p^{2e} + \dots + \frac{1}{p}\binom{p}{p}q^{p-1}p^{(p-1)e}\right).
\end{aligned}
$$

The quantity in parentheses is an integer, and, in fact, every term inside the parentheses is a multiple of $p$ except the first term. For if $1 < k < p$, the binomial coefficient $\binom{p}{k}$ is divisible by $p$ (see exercise 1.2.6–10); hence

$$
\frac{1}{p}\binom{p}{k}q^{k-1}p^{(k-1)e}
$$

<!-- [Vol. 2 | Book Page 18 | PDF Page 30] -->

is divisible by $p^{(k-1)e}$. And the last term is $q^{p-1}p^{(p-1)e-1}$, which is divisible by $p$ since $(p - 1)e > 1$ when $p^e > 2$. So $x^p \equiv 1 + qp^{e+1} \pmod{p^{e+2}}$, and this completes the proof. (*Note:* A generalization of this result appears in exercise 3.2.2–11(a).) $\blacksquare$

**Lemma Q.** *Let the decomposition of $m$ into prime factors be*

$$
m = p_1^{e_1} \dots p_t^{e_t}.
\tag{3}
$$

*The length $\lambda$ of the period of the linear congruential sequence determined by $(X_0, a, c, m)$ is the least common multiple of the lengths $\lambda_j$ of the periods of the linear congruential sequences $(X_0 \bmod p_j^{e_j},\, a \bmod p_j^{e_j},\, c \bmod p_j^{e_j},\, p_j^{e_j})$, $1 \le j \le t$.*

*Proof.* By induction on $t$, it suffices to prove that if $m_1$ and $m_2$ are relatively prime, the length $\lambda$ of the linear congruential sequence determined by the parameters $(X_0, a, c, m_1 m_2)$ is the least common multiple of the lengths $\lambda_1$ and $\lambda_2$ of the periods of the sequences determined by $(X_0 \bmod m_1,\, a \bmod m_1,\, c \bmod m_1,\, m_1)$ and $(X_0 \bmod m_2,\, a \bmod m_2,\, c \bmod m_2,\, m_2)$. We observed in the previous section, Eq. (4), that if the elements of these three sequences are respectively denoted by $X_n$, $Y_n$, and $Z_n$, we will have

$$
Y_n = X_n \bmod m_1 \qquad \text{and} \qquad Z_n = X_n \bmod m_2, \qquad \text{for all } n \ge 0.
$$

Therefore, by Law D of Section 1.2.4, we find that

$$
X_n = X_k \qquad \text{if and only if} \qquad Y_n = Y_k \quad \text{and} \quad Z_n = Z_k.
\tag{4}
$$

Let $\lambda'$ be the least common multiple of $\lambda_1$ and $\lambda_2$; we wish to prove that $\lambda' = \lambda$. Since $X_n = X_{n+\lambda}$ for all suitably large $n$, we have $Y_n = Y_{n+\lambda}$ (hence $\lambda$ is a multiple of $\lambda_1$) and $Z_n = Z_{n+\lambda}$ (hence $\lambda$ is a multiple of $\lambda_2$), so we must have $\lambda \ge \lambda'$. Furthermore, we know that $Y_n = Y_{n+\lambda'}$ and $Z_n = Z_{n+\lambda'}$ for all suitably large $n$; therefore, by (4), $X_n = X_{n+\lambda'}$. This proves $\lambda \le \lambda'$. $\blacksquare$

Now we are ready to prove Theorem A. Lemma Q tells us that it suffices to prove the theorem when $m$ is a power of a prime number, because

$$
p_1^{e_1} \dots p_t^{e_t} = \lambda = \operatorname{lcm}(\lambda_1, \dots, \lambda_t) \le \lambda_1 \dots \lambda_t \le p_1^{e_1} \dots p_t^{e_t}
$$

will be true if and only if $\lambda_j = p_j^{e_j}$ for $1 \le j \le t$.

Assume therefore that $m = p^e$, where $p$ is prime and $e$ is a positive integer. The theorem is obviously true when $a = 1$, so we may take $a > 1$. The period can be of length $m$ if and only if each possible integer $0 \le x < m$ occurs in the period, since no value occurs in the period more than once. Therefore the period is of length $m$ if and only if the period of the sequence with $X_0 = 0$ is of length $m$, and we are justified in supposing that $X_0 = 0$. By formula 3.2.1–(6) we have

$$
X_n = \left(\frac{a^n - 1}{a - 1}\right) c \bmod m.
\tag{5}
$$

If $c$ is not relatively prime to $m$, this value $X_n$ could never be equal to $1$, so condition (i) of the theorem is necessary. The period has length $m$ if and only

<!-- [Vol. 2 | Book Page 19 | PDF Page 31] -->

if the smallest positive value of $n$ for which $X_n = X_0 = 0$ is $n = m$. By (5) and condition (i), our theorem now reduces to proving the following fact:

**Lemma R.** *Assume that $1 < a < p^e$, where $p$ is prime. If $\lambda$ is the smallest positive integer for which $(a^\lambda - 1)/(a - 1) \equiv 0 \pmod{p^e}$, then*

$$
\lambda = p^e \qquad \text{*if and only if*} \qquad
\begin{cases}
a \equiv 1 \pmod p & \text{*when* } p > 2, \\
a \equiv 1 \pmod 4 & \text{*when* } p = 2.
\end{cases}
$$

*Proof.* Assume that $\lambda = p^e$. If $a \not\equiv 1 \pmod p$, then $(a^n - 1)/(a - 1) \equiv 0 \pmod{p^e}$ if and only if $a^n - 1 \equiv 0 \pmod{p^e}$. The condition $a^{p^e} - 1 \equiv 0 \pmod{p^e}$ then implies that $a^{p^e} \equiv 1 \pmod p$; but by Theorem 1.2.4F we have $a^{p^e} \equiv a \pmod p$, hence $a \not\equiv 1 \pmod p$ leads to a contradiction. And if $p = 2$ and $a \equiv 3 \pmod 4$, we have

$$
(a^{2^{e-1}} - 1)/(a - 1) \equiv 0 \pmod{2^e}
$$

by exercise 8. These arguments show that it is necessary in general to have $a = 1 + qp^f$, where $p^f > 2$ and $q$ is not a multiple of $p$, whenever $\lambda = p^e$.

It remains to be shown that this condition is *sufficient* to make $\lambda = p^e$. By repeated application of Lemma P, we find that

$$
a^{p^g} \equiv 1 \pmod{p^{f+g}}, \qquad a^{p^g} \not\equiv 1 \pmod{p^{f+g+1}},
$$

for all $g \ge 0$, and therefore

$$
\begin{aligned}
(a^{p^g} - 1)/(a - 1) &\equiv 0 \pmod{p^g}, \\
(a^{p^g} - 1)/(a - 1) &\not\equiv 0 \pmod{p^{g+1}}.
\end{aligned}
\tag{6}
$$

In particular, $(a^{p^e} - 1)/(a - 1) \equiv 0 \pmod{p^e}$. Now the congruential sequence $(0, a, 1, p^e)$ has $X_n = (a^n - 1)/(a - 1) \bmod p^e$; therefore it has a period of length $\lambda$, that is, $X_n = 0$ if and only if $n$ is a multiple of $\lambda$. Hence $p^e$ is a multiple of $\lambda$. This can happen only if $\lambda = p^g$ for some $g$, and the relations in (6) imply that $\lambda = p^e$, completing the proof. $\blacksquare$

The proof of Theorem A is now complete. $\blacksquare$

We will conclude this section by considering the special case of pure multiplicative generators, when $c = 0$. Although the random number generation process is slightly faster in this case, Theorem A shows us that the maximum period length cannot be achieved. In fact, this is quite obvious, since the sequence now satisfies the relation

$$
X_{n+1} = aX_n \bmod m,
\tag{7}
$$

and the value $X_n = 0$ should never appear, lest the sequence degenerate to zero. In general, if $d$ is any divisor of $m$ and if $X_n$ is a multiple of $d$, all succeeding elements $X_{n+1}, X_{n+2}, \dots$ of the multiplicative sequence will be multiples of $d$. So when $c = 0$, we will want $X_n$ to be relatively prime to $m$ for all $n$, and this limits the length of the period to at most $\varphi(m)$, the number of integers between $0$ and $m$ that are relatively prime to $m$.

<!-- [Vol. 2 | Book Page 20 | PDF Page 32] -->

It may be possible to achieve an acceptably long period even if we stipulate that $c = 0$. Let us now try to find conditions on the multiplier so that the period is as long as possible in this special case.

According to Lemma Q, the period of the sequence depends entirely on the periods of the sequences when $m = p^e$, so let us consider that situation. We have $X_n = a^n X_0 \bmod p^e$, and it is clear that the period will be of length $1$ if $a$ is a multiple of $p$, so we take $a$ to be relatively prime to $p$. Then the period is the smallest integer $\lambda$ such that $X_0 = a^\lambda X_0 \bmod p^e$. If the greatest common divisor of $X_0$ and $p^e$ is $p^f$, this condition is equivalent to

$$
a^\lambda \equiv 1 \pmod{p^{e-f}}.
\tag{8}
$$

By Euler's theorem (exercise 1.2.4–28), $a^{\varphi(p^{e-f})} \equiv 1 \pmod{p^{e-f}}$; hence $\lambda$ is a divisor of

$$
\varphi(p^{e-f}) = p^{e-f-1}(p - 1).
$$

When $a$ is relatively prime to $m$, the smallest integer $\lambda$ for which $a^\lambda \equiv 1 \pmod m$ is conventionally called *the order of $a$ modulo $m$*. Any such value of $a$ that has the *maximum* possible order modulo $m$ is called a *primitive element* modulo $m$.

Let $\lambda(m)$ denote the order of a primitive element, namely the maximum possible order, modulo $m$. The remarks above show that $\lambda(p^e)$ is a divisor of $p^{e-1}(p - 1)$; with a little care (see exercises 11 through 16 below) we can give the precise value of $\lambda(m)$ in all cases as follows:

$$
\begin{gathered}
\lambda(2) = 1, \qquad \lambda(4) = 2, \qquad \lambda(2^e) = 2^{e-2} \quad \text{if } e \ge 3; \\
\lambda(p^e) = p^{e-1}(p - 1), \qquad \text{if } p > 2; \\
\lambda(p_1^{e_1} \dots p_t^{e_t}) = \operatorname{lcm}\bigl(\lambda(p_1^{e_1}), \dots, \lambda(p_t^{e_t})\bigr).
\end{gathered}
\tag{9}
$$

Our remarks may be summarized in the following theorem:

**Theorem B.** [C. F. Gauss, *Disquisitiones Arithmeticæ* (1801), §90–92.] *The maximum period possible when $c = 0$ is $\lambda(m)$, where $\lambda(m)$ is defined in (9). This period is achieved if*
- **i)** *$X_0$ is relatively prime to $m$;*
- **ii)** *$a$ is a primitive element modulo $m$.* $\blacksquare$

Notice that we can obtain a period of length $m - 1$ if $m$ is prime; this is just one less than the maximum length, so for all practical purposes such a period is as long as we want.

The question now is, how can we find primitive elements modulo $m$? The exercises at the close of this section tell us that there is a fairly simple answer when $m$ is prime or a power of a prime, namely the results stated in our next theorem.

**Theorem C.** *The number $a$ is a primitive element modulo $p^e$ if and only if one of the following cases applies:*
- **i)** *$p = 2$, $e = 1$, and $a$ is odd;*

<!-- [Vol. 2 | Book Page 21 | PDF Page 33] -->

- **ii)** *$p = 2$, $e = 2$, and $a \bmod 4 = 3$;*
- **iii)** *$p = 2$, $e = 3$, and $a \bmod 8 = 3, 5,$ or $7$;*
- **iv)** *$p = 2$, $e \ge 4$, and $a \bmod 8 = 3$ or $5$;*
- **v)** *$p$ is odd, $e = 1$, $a \not\equiv 0 \pmod p$, and $a^{(p-1)/q} \not\equiv 1 \pmod p$ for any prime divisor $q$ of $p - 1$;*
- **vi)** *$p$ is odd, $e > 1$, $a$ satisfies the conditions of (v), and $a^{p-1} \not\equiv 1 \pmod{p^2}$.* $\blacksquare$

Conditions (v) and (vi) of this theorem are readily tested on a computer for large values of $p$, by using the efficient methods for evaluating powers discussed in Section 4.6.3, if we know the factors of $p - 1$.

Theorem C applies to powers of primes only. But if we are given values $a_j$ that are primitive modulo $p_j^{e_j}$, it is possible to find a single value $a$ such that $a \equiv a_j \pmod{p_j^{e_j}}$, for $1 \le j \le t$, using the Chinese remainder algorithm discussed in Section 4.3.2; this number $a$ will be a primitive element modulo $p_1^{e_1} \dots p_t^{e_t}$. Hence there is a reasonably efficient way to construct multipliers satisfying the condition of Theorem B, for any modulus $m$ of moderate size, although the calculations can be somewhat lengthy in the general case.

In the common case $m = 2^e$, with $e \ge 4$, the conditions above simplify to the single requirement that $a \equiv 3$ or $5 \pmod 8$. In this case, one-fourth of all possible multipliers will make the period length equal to $m/4$, and $m/4$ is the maximum possible when $c = 0$.

The second most common case is when $m = 10^e$. Using Lemmas P and Q, it is not difficult to obtain necessary and sufficient conditions for the achievement of the maximum period in the case of a decimal computer (see exercise 18):

**Theorem D.** *If $m = 10^e$, $e \ge 5$, $c = 0$, and $X_0$ is not a multiple of $2$ or $5$, the period of the linear congruential sequence is $5 \times 10^{e-2}$ if and only if $a \bmod 200$ equals one of the following $32$ values:*

$$
\begin{array}{r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
3, & 11, & 13, & 19, & 21, & 27, & 29, & 37, & 53, & 59, & 61, & 67, & 69, & 77, & 83, & 91, \ 109, \ 117, \\
123, & 131, & 133, & 139, & 141, & 147, & 163, & 171, & 173, & 179, & 181, & 187, & 189, & 197.\quad \blacksquare
\end{array}
\tag{10}
$$

### EXERCISES

**1.** $[10]$ What is the length of the period of the linear congruential sequence with $X_0 = 5772156648$, $a = 3141592621$, $c = 2718281829$, and $m = 10000000000$?

**2.** $[10]$ Are the following two conditions sufficient to guarantee the maximum length period, when $m$ is a power of $2$? "(i) $c$ is odd; (ii) $a \bmod 4 = 1$."

**3.** $[13]$ Suppose that $m = 10^e$, where $e \ge 2$, and suppose further that $c$ is odd and not a multiple of $5$. Show that the linear congruential sequence will have the maximum length period if and only if $a \bmod 20 = 1$.

**4.** $[M20]$ Assume that $m = 2^e$ and $X_0 = 0$. If the numbers $a$ and $c$ satisfy the conditions of Theorem A, what is the value of $X_{2^{e-1}}$?

**5.** $[14]$ Find all multipliers $a$ that satisfy the conditions of Theorem A when $m = 2^{35} + 1$. (The prime factors of $m$ may be found in Table 3.2.1.1–1.)

<!-- [Vol. 2 | Book Page 22 | PDF Page 34] -->

**► 6.** $[20]$ Find all multipliers $a$ that satisfy the conditions of Theorem A when $m = 10^6 - 1$. (See Table 3.2.1.1–1.)

**► 7.** $[M23]$ The period of a congruential sequence need not start with $X_0$, but we can always find indices $\mu \ge 0$ and $\lambda > 0$ such that $X_{n+\lambda} = X_n$ whenever $n \ge \mu$, and for which $\mu$ and $\lambda$ are the smallest possible values with this property. (See exercises 3.1–6 and 3.2.1–1.) If $\mu_j$ and $\lambda_j$ are the indices corresponding to the sequences

$$
(X_0 \bmod p_j^{e_j},\, a \bmod p_j^{e_j},\, c \bmod p_j^{e_j},\, p_j^{e_j}),
$$

and if $\mu$ and $\lambda$ correspond to the composite sequence $(X_0, a, c, p_1^{e_1} \dots p_t^{e_t})$, Lemma Q states that $\lambda$ is the least common multiple of $\lambda_1, \dots, \lambda_t$. What is the value of $\mu$ in terms of the values of $\mu_1, \dots, \mu_t$? What is the maximum possible value of $\mu$ obtainable by varying $X_0$, $a$, and $c$, when $m = p_1^{e_1} \dots p_t^{e_t}$ is fixed?

**8.** $[M20]$ Show that if $a \bmod 4 = 3$, we have $(a^{2^{e-1}} - 1)/(a - 1) \equiv 0 \pmod{2^e}$ when $e > 1$. (Use Lemma P.)

**► 9.** $[M22]$ (W. E. Thomson.) When $c = 0$ and $m = 2^e \ge 16$, Theorems B and C say that the period has length $2^{e-2}$ if and only if the multiplier $a$ satisfies $a \bmod 8 = 3$ or $a \bmod 8 = 5$. Show that every such sequence is essentially a linear congruential sequence with $m = 2^{e-2}$, having *full* period, in the following sense:
- **a)** If $X_{n+1} = (4c + 1)X_n \bmod 2^e$, and $X_n = 4Y_n + 1$, then

$$
Y_{n+1} = \bigl((4c + 1)Y_n + c\bigr) \bmod 2^{e-2}.
$$

- **b)** If $X_{n+1} = (4c - 1)X_n \bmod 2^e$, and $X_n = \bigl((-1)^n(4Y_n + 1)\bigr) \bmod 2^e$, then

$$
Y_{n+1} = \bigl((1 - 4c)Y_n - c\bigr) \bmod 2^{e-2}.
$$

[*Note:* In these formulas, $c$ is an odd integer. The literature contains several statements to the effect that sequences with $c = 0$ satisfying Theorem B are somehow more random than sequences satisfying Theorem A, in spite of the fact that the period is only one-fourth as long in the case of Theorem B. This exercise refutes such statements; in essence, we must give up two bits of the word length in order to save the addition of $c$, when $m$ is a power of $2$.]

**10.** $[M21]$ For what values of $m$ is $\lambda(m) = \varphi(m)$?

**► 11.** $[M28]$ Let $x$ be an odd integer greater than $1$. (a) Show that there exists a unique integer $f > 1$ such that $x \equiv 2^f \pm 1 \pmod{2^{f+1}}$. (b) Given that $1 < x < 2^e - 1$ and that $f$ is the corresponding integer from part (a), show that the order of $x$ modulo $2^e$ is $2^{e-f}$. (c) In particular, this proves parts (i)–(iv) of Theorem C.

**12.** $[M26]$ Let $p$ be an odd prime. If $e > 1$, prove that $a$ is a primitive element modulo $p^e$ if and only if $a$ is a primitive element modulo $p$ and $a^{p-1} \not\equiv 1 \pmod{p^2}$. (For the purposes of this exercise, assume that $\lambda(p^e) = p^{e-1}(p - 1)$. This fact is proved in exercises 14 and 16 below.)

**13.** $[M22]$ Let $p$ be prime. Given that $a$ is not a primitive element modulo $p$, show that either $a$ is a multiple of $p$ or $a^{(p-1)/q} \equiv 1 \pmod p$ for some prime number $q$ that divides $p - 1$.

**14.** $[M18]$ If $e > 1$ and $p$ is an odd prime, and if $a$ is a primitive element modulo $p$, prove that either $a$ or $a + p$ is a primitive element modulo $p^e$. [*Hint:* See exercise 12.]

<!-- [Vol. 2 | Book Page 23 | PDF Page 35] -->

**15.** $[M29]$ (a) Let $a_1$ and $a_2$ be relatively prime to $m$, and let their orders modulo $m$ be $\lambda_1$ and $\lambda_2$, respectively. If $\lambda$ is the least common multiple of $\lambda_1$ and $\lambda_2$, prove that $a_1^{\kappa_1} a_2^{\kappa_2}$ has order $\lambda$ modulo $m$, for suitable integers $\kappa_1$ and $\kappa_2$. [*Hint:* Consider first the case that $\lambda_1$ is relatively prime to $\lambda_2$.] (b) Let $\lambda(m)$ be the maximum order of any element modulo $m$. Prove that $\lambda(m)$ is a multiple of the order of each element modulo $m$; that is, prove that $a^{\lambda(m)} \equiv 1 \pmod m$ whenever $a$ is relatively prime to $m$. (Do not use Theorem B.)

**► 16.** $[M24]$ (*Existence of primitive roots.*) Let $p$ be a prime number.
- **a)** Consider the polynomial $f(x) = x^n + c_1 x^{n-1} + \dots + c_n$, where the $c$'s are integers. Given that $a$ is an integer for which $f(a) \equiv 0 \pmod p$, show that there exists a polynomial

$$
q(x) = x^{n-1} + q_1 x^{n-2} + \dots + q_{n-1}
$$

with integer coefficients such that $f(x) \equiv (x - a)q(x) \pmod p$ for all integers $x$.
- **b)** Let $f(x)$ be a polynomial as in (a). Show that $f(x)$ has at most $n$ distinct "roots" modulo $p$; that is, there are at most $n$ integers $a$, with $0 \le a < p$, such that $f(a) \equiv 0 \pmod p$.
- **c)** Because of exercise 15(b), the polynomial $f(x) = x^{\lambda(p)} - 1$ has $p - 1$ distinct roots; hence there is an integer $a$ with order $p - 1$.

**17.** $[M26]$ Not all of the values listed in Theorem D would be found by the text's construction; for example, $11$ is not primitive modulo $5^e$. How can this be possible, when $11$ *is* primitive modulo $10^e$, according to Theorem D? Which of the values listed in Theorem D are primitive elements modulo *both* $2^e$ and $5^e$?

**18.** $[M25]$ Prove Theorem D. (See the previous exercise.)

**19.** $[40]$ Make a table of some suitable multipliers, $a$, for each of the values of $m$ listed in Table 3.2.1.1–1, assuming that $c = 0$.

**► 20.** $[M24]$ (G. Marsaglia.) The purpose of this exercise is to study the period length of an *arbitrary* linear congruential sequence. Let $Y_n = 1 + a + \dots + a^{n-1}$, so that $X_n = (AY_n + X_0) \bmod m$ for some constant $A$ by Eq. 3.2.1–(8).
- **a)** Prove that the period length of $\langle X_n \rangle$ is the period length of $\langle Y_n \bmod m' \rangle$, where $m' = m/\gcd(A, m)$.
- **b)** Prove that the period length of $\langle Y_n \bmod p^e \rangle$ satisfies the following when $p$ is prime: (i) If $a \bmod p = 0$, it is $1$. (ii) If $a \bmod p = 1$, it is $p^e$, except when $p = 2$ and $e \ge 2$ and $a \bmod 4 = 3$. (iii) If $p = 2$, $e \ge 2$, and $a \bmod 4 = 3$, it is twice the order of $a$ modulo $p^e$ (see exercise 11), unless $a \equiv -1 \pmod{2^e}$ when it is $2$. (iv) If $a \bmod p > 1$, it is the order of $a$ modulo $p^e$.

**21.** $[M25]$ In a linear congruential sequence of maximum period, let $X_0 = 0$ and let $s$ be the least positive integer such that $a^s \equiv 1 \pmod m$. Prove that $\gcd(X_s, m) = s$.

**► 22.** $[M25]$ Discuss the problem of finding moduli $m = b^k \pm b^l \pm 1$ so that the subtract-with-borrow and add-with-carry generators of exercise 3.2.1.1–14 will have very long periods.

### 3.2.1.3. Potency.

In the preceding section, we showed that the maximum period can be obtained when $b = a - 1$ is a multiple of each prime dividing $m$; and $b$ must also be a multiple of $4$ if $m$ is a multiple of $4$. If $z$ is the radix of the machine being used—so that $z = 2$ for a binary computer, and $z = 10$ for a

<!-- [Vol. 2 | Book Page 24 | PDF Page 36] -->

decimal computer—and if $m$ is the word size $z^e$, the multiplier

$$
a = z^k + 1, \qquad 2 \le k < e
\tag{1}
$$

satisfies these conditions. Theorem 3.2.1.2A also says that we may take $c = 1$. The recurrence relation now has the form

$$
X_{n+1} = \bigl((z^k + 1)X_n + 1\bigr) \bmod z^e,
\tag{2}
$$

and this equation suggests that we can avoid the multiplication; merely shifting and adding will suffice.

For example, suppose we choose $a = B^2 + 1$, where $B$ is the byte size of `MIX`. The code

$$
\mathtt{LDA\ X;\quad SLA\ 2;\quad ADD\ X;\quad INCA\ 1}
\tag{3}
$$

can be used in place of the instructions given in Section 3.2.1.1, and the execution time decreases from $16u$ to $7u$.

For this reason, multipliers having form (1) have been widely discussed in the literature, and indeed they have been recommended by many authors. However, the early years of experimentation with this method showed conclusively that *multipliers having the simple form in (1) should be avoided*. The generated numbers just aren't random enough.

Later in this chapter we shall be discussing some rather sophisticated theory that accounts for the badness of all the linear congruential random number generators known to be bad. However, some generators (such as (2)) are sufficiently awful that a comparatively simple theory can be used to rule them out. This simple theory is related to the concept of "potency," which we shall now discuss.

The *potency* of a linear congruential sequence with maximum period is defined to be the least integer $s$ such that

$$
b^s \equiv 0 \pmod m.
\tag{4}
$$

(Such an integer $s$ will always exist when the multiplier satisfies the conditions of Theorem 3.2.1.2A, since $b$ is a multiple of every prime dividing $m$.)

We may analyze the randomness of the sequence by taking $X_0 = 0$, since $0$ occurs somewhere in the period. With this assumption, Eq. 3.2.1–(6) reduces to

$$
X_n = \bigl((a^n - 1)c/b\bigr) \bmod m;
$$

and if we expand $a^n - 1 = (b + 1)^n - 1$ by the binomial theorem, we find that

$$
X_n = c\left(n + \binom{n}{2}b + \dots + \binom{n}{s}b^{s-1}\right) \bmod m.
\tag{5}
$$

All terms in $b^s$, $b^{s+1}$, etc., may be ignored, since they are multiples of $m$.

Equation (5) can be instructive, so we shall consider some special cases. If $a = 1$, the potency is $1$; and $X_n \equiv cn \pmod m$, as we have already observed, so the sequence is surely not random. If the potency is $2$, we have $X_n \equiv cn + cb\binom{n}{2}$, and again the sequence is not very random; indeed,

$$
X_{n+1} - X_n \equiv c + cbn
$$

<!-- [Vol. 2 | Book Page 25 | PDF Page 37] -->

in this case, so the differences between consecutively generated numbers change in a simple way from one value of $n$ to the next. The point $(X_n, X_{n+1}, X_{n+2})$ always lies on one of the four planes

$$
\begin{aligned}
x - 2y + z &= d + m, &\qquad x - 2y + z &= d - m, \\
x - 2y + z &= d, &\qquad x - 2y + z &= d - 2m,
\end{aligned}
$$

in three-dimensional space, where $d = cb \bmod m$.

If the potency is $3$, the sequence begins to look somewhat more random, but there is a high degree of dependency between $X_n$, $X_{n+1}$, and $X_{n+2}$; tests show that sequences with potency $3$ are still not sufficiently good. Reasonable results have been reported when the potency is $4$ or more, but they have been disputed by other people. A potency of at least $5$ would seem to be required for sufficiently random values.

Suppose, for example, that $m = 2^{35}$ and $a = 2^k + 1$. Then $b = 2^k$, so we find that the value $b^2 = 2^{2k}$ is a multiple of $m$ when $k \ge 18$: The potency is $2$. If $k = 17, 16, \dots, 12$, the potency is $3$, and a potency of $4$ is achieved for $k = 11, 10, 9$. The only acceptable multipliers, from the standpoint of potency, therefore have $k \le 8$. This means $a \le 257$, and we shall see later that *small* multipliers are also to be avoided. We have now eliminated all multipliers of the form $2^k + 1$ when $m = 2^{35}$.

When $m$ is equal to $w \pm 1$, where $w$ is the word size, $m$ is generally not divisible by high powers of primes, and a high potency is impossible (see exercise 6). So in this case, the maximum-period method should *not* be used; the pure-multiplication method with $c = 0$ should be applied instead.

It must be emphasized that high potency is necessary but not sufficient for randomness; we use the concept of potency only to reject impotent generators, not to accept the potent ones. Linear congruential sequences should pass the "spectral test" discussed in Section 3.3.4 before they are considered to be acceptably random.

### EXERCISES

**1.** $[M10]$ Show that, no matter what the byte size $B$ of `MIX` happens to be, the code (3) yields a random number generator of maximum period.

**2.** $[10]$ What is the potency of the generator represented by the `MIX` code (3)?

**3.** $[11]$ When $m = 2^{35}$, what is the potency of the linear congruential sequence with $a = 3141592621$? What is the potency if the multiplier is $a = 2^{23} + 2^{13} + 2^2 + 1$?

**4.** $[15]$ Show that if $m = 2^e \ge 8$, maximum potency is achieved when $a \bmod 8 = 5$.

**5.** $[M20]$ Given that $m = p_1^{e_1} \dots p_t^{e_t}$ and $a = 1 + kp_1^{f_1} \dots p_t^{f_t}$, where $a$ satisfies the conditions of Theorem 3.2.1.2A and $k$ is relatively prime to $m$, show that the potency is $\max\bigl(\lceil e_1/f_1 \rceil, \dots, \lceil e_t/f_t \rceil\bigr)$.

**► 6.** $[20]$ Which of the values of $m = w \pm 1$ in Table 3.2.1.1–1 can be used in a linear congruential sequence of maximum period whose potency is $4$ or more? (Use the result of exercise 5.)

<!-- [Vol. 2 | Book Page 26 | PDF Page 38] -->

**7.** $[M20]$ When $a$ satisfies the conditions of Theorem 3.2.1.2A, it is relatively prime to $m$; hence there is a number $a'$ such that $aa' \equiv 1 \pmod m$. Show that $a'$ can be expressed simply in terms of $b$.

**► 8.** $[M26]$ A random number generator defined by $X_{n+1} = (2^{17} + 3)X_n \bmod 2^{35}$ and $X_0 = 1$ was subjected to the following test: Let $Y_n = \lfloor 10X_n/2^{35} \rfloor$; then $Y_n$ should be a random digit between $0$ and $9$, and the triples $(Y_{3n}, Y_{3n+1}, Y_{3n+2})$ should take on each of the $1000$ possible values from $(0, 0, 0)$ to $(9, 9, 9)$ with nearly equal frequency. But with $30000$ values of $n$ tested, some triples hardly ever occurred, and others occurred much more often than they should have. Can you account for this failure?
