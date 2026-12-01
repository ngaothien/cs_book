<!-- [Vol. 2 | Book Page 265 | PDF Page 277] -->

## 4.3. MULTIPLE-PRECISION ARITHMETIC

LET US NOW consider operations on numbers that have arbitrarily high precision. For simplicity in exposition, we shall assume that we are working with integers, instead of with numbers that have an embedded radix point.

### 4.3.1. The Classical Algorithms

In this section we shall discuss algorithms for
- a) addition or subtraction of $n$-place integers, giving an $n$-place answer and a carry;
- b) multiplication of an $m$-place integer by an $n$-place integer, giving an $(m + n)$-place answer;
- c) division of an $(m + n)$-place integer by an $n$-place integer, giving an $(m + 1)$-place quotient and an $n$-place remainder.

These may be called *the classical algorithms*, since the word "algorithm" was used only in connection with these processes for several centuries. The term "$n$-place integer" means any nonnegative integer less than $b^n$, where $b$ is the radix of ordinary positional notation in which the numbers are expressed; such numbers can be written using at most $n$ "places" in this notation.

It is a straightforward matter to apply the classical algorithms for integers to numbers with embedded radix points or to extended-precision floating point numbers, in the same way that arithmetic operations defined for integers in `MIX` are applied to these more general problems.

In this section we shall study algorithms that do operations (a), (b), and (c) above for integers expressed in radix $b$ notation, where $b$ is any given integer that is $2$ or more. Thus the algorithms are quite general definitions of arithmetic processes, and as such they are unrelated to any particular computer. But the discussion in this section will also be somewhat machine-oriented, since we are chiefly concerned with efficient methods for doing high-precision calculations by computer. Although our examples are based on the mythical `MIX`, essentially the same considerations apply to nearly every other machine.

The most important fact to understand about extended-precision numbers is that they may be regarded as numbers written in radix $w$ notation, where $w$ is the computer's word size. For example, an integer that fills $10$ words on a computer whose word size is $w = 10^{10}$ has $100$ decimal digits; but we will consider it to be a $10$-place number to the base $10^{10}$. This viewpoint is justified for the same reason that we may convert, say, from binary to hexadecimal notation, simply by grouping the bits together. (See Eq. 4.1–(5).)

In these terms, we are given the following primitive operations to work with:
- $\text{a}_0$) addition or subtraction of one-place integers, giving a one-place answer and a carry;
- $\text{b}_0$) multiplication of a one-place integer by another one-place integer, giving a two-place answer;
- $\text{c}_0$) division of a two-place integer by a one-place integer, provided that the quotient is a one-place integer, and yielding also a one-place remainder.

<!-- [Vol. 2 | Book Page 266 | PDF Page 278] -->

By adjusting the word size, if necessary, nearly all computers will have these three operations available; so we will construct algorithms (a), (b), and (c) mentioned above in terms of the primitive operations ($\text{a}_0$), ($\text{b}_0$), and ($\text{c}_0$).

Since we are visualizing extended-precision integers as base $b$ numbers, it is sometimes helpful to think of the situation when $b = 10$, and to imagine that we are doing the arithmetic by hand. Then operation ($\text{a}_0$) is analogous to memorizing the addition table; ($\text{b}_0$) is analogous to memorizing the multiplication table; and ($\text{c}_0$) is essentially memorizing the multiplication table in reverse. The more complicated operations (a), (b), (c) on high-precision numbers can now be done using the simple addition, subtraction, multiplication, and long-division procedures that children are taught in elementary school. In fact, most of the algorithms we shall discuss in this section are essentially nothing more than mechanizations of familiar pencil-and-paper operations. Of course, we must state the algorithms much more precisely than they have ever been stated in the fifth grade, and we should also attempt to minimize computer memory and running time requirements.

To avoid a tedious discussion and cumbersome notations, we shall assume first that all the numbers we deal with are *nonnegative*. The additional work of computing the signs, etc., is quite straightforward, although some care is necessary when dealing with complemented numbers on computers that do not use a signed-magnitude representation. Such issues are discussed near the end of this section.

First comes addition, which of course is very simple, but it is worth careful study since the same ideas occur also in the other algorithms.

**Algorithm A** (*Addition of nonnegative integers*). Given nonnegative $n$-place integers $(u_{n-1} \dots u_1 u_0)_b$ and $(v_{n-1} \dots v_1 v_0)_b$, this algorithm forms their radix-$b$ sum, $(w_n w_{n-1} \dots w_1 w_0)_b$. Here $w_n$ is the carry, and it will always be equal to $0$ or $1$.
- **A1.** [Initialize.] Set $j \leftarrow 0$, $k \leftarrow 0$. (The variable $j$ will run through the various digit positions, and the variable $k$ will keep track of carries at each step.)
- **A2.** [Add digits.] Set $w_j \leftarrow (u_j + v_j + k) \bmod b$, and $k \leftarrow \lfloor (u_j + v_j + k)/b \rfloor$. (By induction on the computation, we will always have

$$u_j + v_j + k \le (b - 1) + (b - 1) + 1 < 2b.$$

  Thus $k$ is being set to $1$ or $0$, depending on whether a carry occurs or not; equivalently, $k \leftarrow [u_j + v_j + k \ge b]$.)
- **A3.** [Loop on $j$.] Increase $j$ by one. Now if $j < n$, go back to step A2; otherwise set $w_n \leftarrow k$ and terminate the algorithm. $\blacksquare$

For a formal proof that Algorithm A is valid, see exercise 4.

A `MIX` program for this addition process might take the following form:

**Program A** (*Addition of nonnegative integers*). Let $\operatorname{LOC}(u_j) \equiv \text{U} + j$, $\operatorname{LOC}(v_j) \equiv \text{V} + j$, $\operatorname{LOC}(w_j) \equiv \text{W} + j$, $\text{rI1} \equiv j - n$, $\text{rA} \equiv k$, $\text{word size} \equiv b$, $\text{N} \equiv n$.

<!-- [Vol. 2 | Book Page 267 | PDF Page 279] -->

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENN1` | `N` | $1$ | **A1. Initialize.** $j \leftarrow 0$. |
| *02* | | `JOV` | `OFLO` | $1$ | Ensure that overflow is off. |
| *03* | `1H` | `ENTA` | `0` | $N + 1 - K$ | $k \leftarrow 0$. |
| *04* | | `J1Z` | `3F` | $N + 1 - K$ | To A3 if $j = n$. |
| *05* | `2H` | `ADD` | `U+N,1` | $N$ | **A2. Add digits.** |
| *06* | | `ADD` | `V+N,1` | $N$ | |
| *07* | | `STA` | `W+N,1` | $N$ | |
| *08* | | `INC1` | `1` | $N$ | **A3. Loop on $j$.** $j \leftarrow j + 1$. |
| *09* | | `JNOV` | `1B` | $N$ | If no overflow, set $k \leftarrow 0$. |
| *10* | | `ENTA` | `1` | $K$ | Otherwise, set $k \leftarrow 1$. |
| *11* | | `J1N` | `2B` | $K$ | To A2 if $j < n$. |
| *12* | `3H` | `STA` | `W+N` | $1$ | Store final carry in $w_n$. $\blacksquare$ |

The running time for this program is $10N + 6$ cycles, independent of the number of carries, $K$. The quantity $K$ is analyzed in detail at the close of this section.

Many modifications of Algorithm A are possible, and only a few of these are mentioned in the exercises below. A chapter on generalizations of this algorithm might be entitled "How to design addition circuits for a digital computer."

The problem of subtraction is similar to addition, but the differences are worth noting:

**Algorithm S** (*Subtraction of nonnegative integers*). Given nonnegative $n$-place integers $(u_{n-1} \dots u_1 u_0)_b \ge (v_{n-1} \dots v_1 v_0)_b$, this algorithm forms their nonnegative radix-$b$ difference, $(w_{n-1} \dots w_1 w_0)_b$.
- **S1.** [Initialize.] Set $j \leftarrow 0$, $k \leftarrow 0$.
- **S2.** [Subtract digits.] Set $w_j \leftarrow (u_j - v_j + k) \bmod b$, and $k \leftarrow \lfloor (u_j - v_j + k)/b \rfloor$. (In other words, $k$ is set to $-1$ or $0$, depending on whether a borrow occurs or not, namely whether $u_j - v_j + k < 0$ or not. In the calculation of $w_j$, we must have $-b = 0 - (b - 1) + (-1) \le u_j - v_j + k \le (b - 1) - 0 + 0 < b$; hence $0 \le u_j - v_j + k + b < 2b$, and this suggests the method of computer implementation explained below.)
- **S3.** [Loop on $j$.] Increase $j$ by one. Now if $j < n$, go back to step S2; otherwise terminate the algorithm. (When the algorithm terminates, we should have $k = 0$; the condition $k = -1$ will occur if and only if $(v_{n-1} \dots v_1 v_0)_b > (u_{n-1} \dots u_1 u_0)_b$, contrary to the given assumptions. See exercise 12.) $\blacksquare$

In a `MIX` program to implement subtraction, it is most convenient to retain the value $1 + k$ instead of $k$ throughout the algorithm, so that we can calculate $u_j - v_j + (1 + k) + (b - 1)$ in step S2. (Recall that $b$ is the word size.) This is illustrated in the following code.

**Program S** (*Subtraction of nonnegative integers*). This program is analogous to the code in Program A, but with $\text{rA} \equiv 1 + k$. Here, as in other programs of this section, location `WM1` contains the constant $b - 1$, the largest possible value that can be stored in a `MIX` word; see Program 4.2.3D, lines 38–39.

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENN1` | `N` | $1$ | **S1. Initialize.** $j \leftarrow 0$. |
| *02* | | `JOV` | `OFLO` | $1$ | Ensure that overflow is off. |

<!-- [Vol. 2 | Book Page 268 | PDF Page 280] -->

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *03* | `1H` | `J1Z` | `DONE` | $K + 1$ | Terminate if $j = n$. |
| *04* | | `ENTA` | `1` | $K$ | Set $k \leftarrow 0$. |
| *05* | `2H` | `ADD` | `U+N,1` | $N$ | **S2. Subtract digits.** |
| *06* | | `SUB` | `V+N,1` | $N$ | Compute $u_j - v_j + k + b$. |
| *07* | | `ADD` | `WM1` | $N$ | |
| *08* | | `STA` | `W,1` | $N$ | (May be minus zero) |
| *09* | | `INC1` | `1` | $N$ | **S3. Loop on $j$.** $j \leftarrow j + 1$. |
| *10* | | `JOV` | `1B` | $N$ | If overflow, set $k \leftarrow 0$. |
| *11* | | `ENTA` | `0` | $N - K$ | Otherwise set $k \leftarrow -1$. |
| *12* | | `J1N` | `2B` | $N - K$ | Back to S2 if $j < n$. |
| *13* | | `HLT` | `5` | | (Error, $v > u$) $\blacksquare$ |

The running time for this program is $12N + 3$ cycles, slightly longer than the corresponding amount for Program A.

The reader may wonder if it would not be worthwhile to have a combined addition-subtraction routine in place of the two algorithms A and S. But an examination of the code shows that it is generally better to use two different routines, so that the inner loops of the computations can be performed as rapidly as possible, since the programs are so short.

Our next problem is multiplication, and here we carry the ideas used in Algorithm A a little further:

**Algorithm M** (*Multiplication of nonnegative integers*). Given nonnegative integers $(u_{m-1} \dots u_1 u_0)_b$ and $(v_{n-1} \dots v_1 v_0)_b$, this algorithm forms their radix-$b$ product $(w_{m+n-1} \dots w_1 w_0)_b$. (The conventional pencil-and-paper method is based on forming the partial products $(u_{m-1} \dots u_1 u_0) \times v_j$ first, for $0 \le j < n$, and then adding these products together with appropriate scale factors; but in a computer it is best to do the addition concurrently with the multiplication, as described in this algorithm.)
- **M1.** [Initialize.] Set $w_{m-1}, w_{m-2}, \dots, w_0$ all to zero. Set $j \leftarrow 0$. (If $w_{m-1}, \dots, w_0$ were not cleared to zero in this step, it turns out that the steps below would set

$$(w_{m+n-1} \dots w_0)_b \leftarrow (u_{m-1} \dots u_0)_b \times (v_{n-1} \dots v_0)_b + (w_{m-1} \dots w_0)_b.$$

  This more general multiply-and-add operation is often useful.)
- **M2.** [Zero multiplier?] If $v_j = 0$, set $w_{j+m} \leftarrow 0$ and go to step M6. (This test might save time if there is a reasonable chance that $v_j$ is zero, but it may be omitted without affecting the validity of the algorithm.)
- **M3.** [Initialize $i$.] Set $i \leftarrow 0$, $k \leftarrow 0$.
- **M4.** [Multiply and add.] Set $t \leftarrow u_i \times v_j + w_{i+j} + k$; then set $w_{i+j} \leftarrow t \bmod b$ and $k \leftarrow \lfloor t/b \rfloor$. (Here the carry $k$ will always be in the range $0 \le k < b$; see below.)
- **M5.** [Loop on $i$.] Increase $i$ by one. Now if $i < m$, go back to step M4; otherwise set $w_{j+m} \leftarrow k$.
- **M6.** [Loop on $j$.] Increase $j$ by one. Now if $j < n$, go back to step M2; otherwise the algorithm terminates. $\blacksquare$

<!-- [Vol. 2 | Book Page 269 | PDF Page 281] -->

**Table 1**
MULTIPLICATION OF $914$ BY $84$.

| Step | $i$ | $j$ | $u_i$ | $v_j$ | $t$ | $w_4$ | $w_3$ | $w_2$ | $w_1$ | $w_0$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| M5 | $0$ | $0$ | $4$ | $4$ | $16$ | $.$ | $.$ | $0$ | $0$ | $6$ |
| M5 | $1$ | $0$ | $1$ | $4$ | $05$ | $.$ | $.$ | $0$ | $5$ | $6$ |
| M5 | $2$ | $0$ | $9$ | $4$ | $36$ | $.$ | $.$ | $6$ | $5$ | $6$ |
| M6 | $3$ | $0$ | $.$ | $4$ | $36$ | $.$ | $3$ | $6$ | $5$ | $6$ |
| M5 | $0$ | $1$ | $4$ | $8$ | $37$ | $.$ | $3$ | $6$ | $7$ | $6$ |
| M5 | $1$ | $1$ | $1$ | $8$ | $17$ | $.$ | $3$ | $7$ | $7$ | $6$ |
| M5 | $2$ | $1$ | $9$ | $8$ | $76$ | $.$ | $6$ | $7$ | $7$ | $6$ |
| M6 | $3$ | $1$ | $.$ | $8$ | $76$ | $7$ | $6$ | $7$ | $7$ | $6$ |

Algorithm M is illustrated in Table 1, assuming that $b = 10$, by showing the states of the computation at the beginning of steps M5 and M6. A proof of Algorithm M appears in the answer to exercise 14.

The two inequalities

$$0 \le t < b^2, \qquad 0 \le k < b \tag{1}$$

are crucial for an efficient implementation of this algorithm, since they point out how large a register is needed for the computations. These inequalities may be proved by induction as the algorithm proceeds, for if we have $k < b$ at the start of step M4, we have

$$u_i \times v_j + w_{i+j} + k \le (b - 1) \times (b - 1) + (b - 1) + (b - 1) = b^2 - 1 < b^2.$$

The following `MIX` program shows the considerations that are necessary when Algorithm M is implemented on a computer. The coding for step M4 would be a little simpler if our computer had a "multiply-and-add" instruction, or if it had a double-length accumulator for addition.

**Program M** (*Multiplication of nonnegative integers*). This program is analogous to Program A. $\text{rI1} \equiv i - m$, $\text{rI2} \equiv j - n$, $\text{rI3} \equiv i + j$, $\text{CONTENTS(CARRY)} \equiv k$.

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENT1` | `M-1` | $1$ | **M1. Initialize.** |
| *02* | | `JOV` | `OFLO` | $1$ | Ensure that overflow is off. |
| *03* | | `STZ` | `W,1` | $M$ | $w_{\text{rI1}} \leftarrow 0$. |
| *04* | | `DEC1` | `1` | $M$ | |
| *05* | | `J1NN` | `*-2` | $M$ | Repeat for $m > \text{rI1} \ge 0$. |
| *06* | | `ENN2` | `N` | $1$ | $j \leftarrow 0$. |
| *07* | `1H` | `LDX` | `V+N,2` | $N$ | **M2. Zero multiplier?** |
| *08* | | `JXZ` | `8F` | $N$ | If $v_j = 0$, set $w_{j+m} \leftarrow 0$ and go to M6. |
| *09* | | `ENN1` | `M` | $N - Z$ | **M3. Initialize $i$.** $i \leftarrow 0$. |
| *10* | | `ENT3` | `N,2` | $N - Z$ | $(i + j) \leftarrow j$. |
| *11* | | `ENTX` | `0` | $N - Z$ | $k \leftarrow 0$. |
| *12* | `2H` | `STX` | `CARRY` | $(N - Z)M$ | **M4. Multiply and add.** |
| *13* | | `LDA` | `U+M,1` | $(N - Z)M$ | |
| *14* | | `MUL` | `V+N,2` | $(N - Z)M$ | $\text{rAX} \leftarrow u_i \times v_j$. |
| *15* | | `SLC` | `5` | $(N - Z)M$ | Interchange $\text{rA} \leftrightarrow \text{rX}$. |
| *16* | | `ADD` | `W,3` | $(N - Z)M$ | Add $w_{i+j}$ to lower half. |

<!-- [Vol. 2 | Book Page 270 | PDF Page 282] -->

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *17* | | `JNOV` | `*+2` | $(N - Z)M$ | Did overflow occur? |
| *18* | | `INCX` | `1` | $K$ | If so, carry $1$ into upper half. |
| *19* | | `ADD` | `CARRY` | $(N - Z)M$ | Add $k$ to lower half. |
| *20* | | `JNOV` | `*+2` | $(N - Z)M$ | Did overflow occur? |
| *21* | | `INCX` | `1` | $K'$ | If so, carry $1$ into upper half. |
| *22* | | `STA` | `W,3` | $(N - Z)M$ | $w_{i+j} \leftarrow t \bmod b$. |
| *23* | | `INC1` | `1` | $(N - Z)M$ | **M5. Loop on $i$.** $i \leftarrow i + 1$. |
| *24* | | `INC3` | `1` | $(N - Z)M$ | $(i + j) \leftarrow (i + j) + 1$. |
| *25* | | `J1N` | `2B` | $(N - Z)M$ | Back to M4 with $\text{rX} = \lfloor t/b \rfloor$ if $i < m$. |
| *26* | `8H` | `STX` | `W+M+N,2` | $N$ | Set $w_{j+m} \leftarrow k$. |
| *27* | | `INC2` | `1` | $N$ | **M6. Loop on $j$.** $j \leftarrow j + 1$. |
| *28* | | `J2N` | `1B` | $N$ | Repeat until $j = n$. $\blacksquare$ |

The execution time of Program M depends on the number of places, $M$, in the multiplicand $u$; the number of places, $N$, in the multiplier $v$; the number of zeros, $Z$, in the multiplier; and the number of carries, $K$ and $K'$, that occur during the addition to the lower half of the product in the computation of $t$. If we approximate both $K$ and $K'$ by the reasonable (although somewhat pessimistic) values $\frac{1}{2}(N - Z)M$, we find that the total running time comes to $28MN + 4M + 10N + 3 - Z(28M + 3)$ cycles. If step M2 were deleted, the running time would be $28MN + 4M + 7N + 3$ cycles, so that step is advantageous only if the density of zero positions within the multiplier is $Z/N > 3/(28M + 3)$. If the multiplier is chosen completely at random, the ratio $Z/N$ is expected to be only about $1/b$, which is extremely small. We conclude that step M2 is usually *not* worthwhile, unless $b$ is small.

Algorithm M is not the fastest way to multiply when $m$ and $n$ are large, although it has the advantage of simplicity. Speedier but more complicated methods are discussed in Section 4.3.3; it is possible to multiply numbers faster than Algorithm M even when $m = n = 4$.

The final algorithm of concern to us in this section is long division, in which we want to divide $(m + n)$-place integers by $n$-place integers. Here the ordinary pencil-and-paper method involves a certain amount of guesswork and ingenuity on the part of the person doing the division; we must either eliminate this guesswork from the algorithm or develop some theory to explain it more carefully.

A moment's reflection about the ordinary process of long division shows that the general problem breaks down into simpler steps, each of which is the division of an $(n + 1)$-place dividend $u$ by the $n$-place divisor $v$, where $0 \le u/v < b$; the remainder $r$ after each step is less than $v$, so we may use the quantity $rb + (\text{next place of dividend})$ as the new $u$ in the succeeding step. For example, if we are asked to divide $3142$ by $53$, we first divide $314$ by $53$, getting $5$ and a remainder of $49$; then we divide $492$ by $53$, getting $9$ and a remainder of $15$; thus we have a quotient of $59$ and a remainder of $15$. It is clear that this same idea works in general, and so our search for an appropriate division algorithm reduces to the following problem (Fig. 6):

> *Let $u = (u_n u_{n-1} \dots u_1 u_0)_b$ and $v = (v_{n-1} \dots v_1 v_0)_b$ be nonnegative integers in radix-$b$ notation, where $u/v < b$. Find an algorithm to determine $q = \lfloor u/v \rfloor$.*

<!-- [Vol. 2 | Book Page 271 | PDF Page 283] -->

![Fig. 6. Wanted: a way to determine q rapidly.](../../assets/vol2/fig_04_06_wanted_q_rapidly.png)

We may observe that the condition $u/v < b$ is equivalent to the condition that $u/b < v$, which is the same as $\lfloor u/b \rfloor < v$. This is simply the condition that $(u_n u_{n-1} \dots u_1)_b < (v_{n-1} v_{n-2} \dots v_0)_b$. Furthermore, if we write $r = u - qv$, then $q$ is the unique integer such that $0 \le r < v$.

The most obvious approach to this problem is to make a guess about $q$, based on the most significant digits of $u$ and $v$. It isn't obvious that such a method will be reliable enough, but it is worth investigating; let us therefore set

$$\hat{q} = \min\left(\left\lfloor \frac{u_n b + u_{n-1}}{v_{n-1}} \right\rfloor,\, b - 1\right). \tag{2}$$

This formula says that $\hat{q}$ is obtained by dividing the two leading digits of $u$ by the leading digit of $v$; and if the result is $b$ or more we can replace it by $(b - 1)$.

It is a remarkable fact, which we will now investigate, that this value $\hat{q}$ is always a very good approximation to the desired answer $q$, so long as $v_{n-1}$ is reasonably large. In order to analyze how close $\hat{q}$ comes to $q$, we will first prove that $\hat{q}$ is never too small.

**Theorem A.** *In the notation above, $\hat{q} \ge q$.*

*Proof.* Since $q \le b - 1$, the theorem is certainly true if $\hat{q} = b - 1$. Otherwise we have $\hat{q} = \lfloor (u_n b + u_{n-1})/v_{n-1} \rfloor$, hence $\hat{q} v_{n-1} \ge u_n b + u_{n-1} - v_{n-1} + 1$. It follows that

$$\begin{aligned}
u - \hat{q}v &\le u - \hat{q}v_{n-1} b^{n-1} \\
&\le u_n b^n + \dots + u_0 - (u_n b^n + u_{n-1} b^{n-1} - v_{n-1} b^{n-1} + b^{n-1}) \\
&= u_{n-2} b^{n-2} + \dots + u_0 - b^{n-1} + v_{n-1} b^{n-1} < v_{n-1} b^{n-1} \le v.
\end{aligned}$$

Since $u - \hat{q}v < v$, we must have $\hat{q} \ge q$. $\blacksquare$

We will now prove that $\hat{q}$ cannot be much larger than $q$ in practical situations. Assume that $\hat{q} \ge q + 3$. We have

$$\hat{q} \le \frac{u_n b + u_{n-1}}{v_{n-1}} = \frac{u_n b^n + u_{n-1} b^{n-1}}{v_{n-1} b^{n-1}} \le \frac{u}{v_{n-1} b^{n-1}} < \frac{u}{v - b^{n-1}}.$$

(The case $v = b^{n-1}$ is impossible, for if $v = (100 \dots 0)_b$ then $q = \hat{q}$.) Furthermore, the relation $q > (u/v) - 1$ implies that

$$3 \le \hat{q} - q < \frac{u}{v - b^{n-1}} - \frac{u}{v} + 1 = \frac{u}{v}\left(\frac{b^{n-1}}{v - b^{n-1}}\right) + 1.$$

Therefore

$$\frac{u}{v} > 2\left(\frac{v - b^{n-1}}{b^{n-1}}\right) \ge 2(v_{n-1} - 1).$$

<!-- [Vol. 2 | Book Page 272 | PDF Page 284] -->

Finally, since $b - 4 \ge \hat{q} - 3 \ge q = \lfloor u/v \rfloor \ge 2(v_{n-1} - 1)$, we have $v_{n-1} < \lfloor b/2 \rfloor$. This proves the result we seek:

**Theorem B.** *If $v_{n-1} \ge \lfloor b/2 \rfloor$, then $\hat{q} - 2 \le q \le \hat{q}$.* $\blacksquare$

The most important part of this theorem is that *the conclusion is independent of $b$*; no matter how large the radix is, the trial quotient $\hat{q}$ will never be more than $2$ in error.

The condition that $v_{n-1} \ge \lfloor b/2 \rfloor$ is very much like a normalization requirement; in fact, it is exactly the condition of floating-binary normalization in a binary computer. One simple way to ensure that $v_{n-1}$ is sufficiently large is to multiply both $u$ and $v$ by $\lfloor (b - 1)/v_{n-1} \rfloor$; this does not change the value of $u/v$, nor does it increase the number of places in $v$, and exercise 23 proves that it will always make the new value of $v_{n-1}$ large enough. (Another way to normalize the divisor is discussed in exercise 28.)

Now that we have armed ourselves with all of these facts, we are in a position to write the desired long-division algorithm. This algorithm uses a slightly improved choice of $\hat{q}$ in step D3, which guarantees that $q = \hat{q}$ or $\hat{q} - 1$; in fact, the improved choice of $\hat{q}$ made here is almost always accurate.

**Algorithm D** (*Division of nonnegative integers*). Given nonnegative integers $u = (u_{m+n-1} \dots u_1 u_0)_b$ and $v = (v_{n-1} \dots v_1 v_0)_b$, where $v_{n-1} \ne 0$ and $n > 1$, we form the radix-$b$ quotient $\lfloor u/v \rfloor = (q_m q_{m-1} \dots q_0)_b$ and the remainder $u \bmod v = (r_{n-1} \dots r_1 r_0)_b$. (When $n = 1$, the simpler algorithm of exercise 16 should be used.)
- **D1.** [Normalize.] Set $d \leftarrow \lfloor (b - 1)/v_{n-1} \rfloor$. Then set $(u_{m+n} u_{m+n-1} \dots u_1 u_0)_b$ equal to $(u_{m+n-1} \dots u_1 u_0)_b$ times $d$; similarly, set $(v_{n-1} \dots v_1 v_0)_b$ equal to $(v_{n-1} \dots v_1 v_0)_b$ times $d$. (Notice the introduction of a new digit position $u_{m+n}$ at the left of $u_{m+n-1}$; if $d = 1$, all we need to do in this step is to set $u_{m+n} \leftarrow 0$. On a binary computer it may be preferable to choose $d$ to be a power of $2$ instead of using the value suggested here; any value of $d$ that results in $v_{n-1} \ge \lfloor b/2 \rfloor$ will suffice. See also exercise 37.)
- **D2.** [Initialize $j$.] Set $j \leftarrow m$. (The loop on $j$, steps D2 through D7, will be essentially a division of $(u_{j+n} \dots u_{j+1} u_j)_b$ by $(v_{n-1} \dots v_1 v_0)_b$ to get a single quotient digit $q_j$; see Fig. 6.)
- **D3.** [Calculate $\hat{q}$.] Set $\hat{q} \leftarrow \lfloor (u_{j+n} b + u_{j+n-1})/v_{n-1} \rfloor$ and let $\hat{r}$ be the remainder, $(u_{j+n} b + u_{j+n-1}) \bmod v_{n-1}$. Now test if $\hat{q} = b$ or $\hat{q} v_{n-2} > b\hat{r} + u_{j+n-2}$; if so, decrease $\hat{q}$ by $1$, increase $\hat{r}$ by $v_{n-1}$, and repeat this test if $\hat{r} < b$. (The test on $v_{n-2}$ determines at high speed most of the cases in which the trial value $\hat{q}$ is one too large, and it eliminates *all* cases where $\hat{q}$ is two too large; see exercises 19, 20, 21.)
- **D4.** [Multiply and subtract.] Replace $(u_{j+n} u_{j+n-1} \dots u_j)_b$ by

$$(u_{j+n} u_{j+n-1} \dots u_j)_b \;-\; \hat{q}\,(v_{n-1} \dots v_1 v_0)_b.$$

  This computation (analogous to steps M3, M4, and M5 of Algorithm M) consists of a simple multiplication by a one-place number, combined with

<!-- [Vol. 2 | Book Page 273 | PDF Page 285] -->

![Fig. 7. Long division.](../../assets/vol2/fig_04_07_long_division.png)

  a subtraction. The digits $(u_{j+n}, u_{j+n-1}, \dots, u_j)$ should be kept positive; if the result of this step is actually negative, $(u_{j+n} u_{j+n-1} \dots u_j)_b$ should be left as the true value plus $b^{n+1}$, namely as the $b$'s complement of the true value, and a "borrow" to the left should be remembered.
- **D5.** [Test remainder.] Set $q_j \leftarrow \hat{q}$. If the result of step D4 was negative, go to step D6; otherwise go on to step D7.
- **D6.** [Add back.] (The probability that this step is necessary is very small, on the order of only $2/b$, as shown in exercise 21; test data to activate this step should therefore be specifically contrived when debugging.) Decrease $q_j$ by $1$, and add $(0 v_{n-1} \dots v_1 v_0)_b$ to $(u_{j+n} u_{j+n-1} \dots u_{j+1} u_j)_b$. (A carry will occur to the left of $u_{j+n}$, and it should be ignored since it cancels with the borrow that occurred in D4.)
- **D7.** [Loop on $j$.] Decrease $j$ by one. Now if $j \ge 0$, go back to D3.
- **D8.** [Unnormalize.] Now $(q_m \dots q_1 q_0)_b$ is the desired quotient, and the desired remainder may be obtained by dividing $(u_{n-1} \dots u_1 u_0)_b$ by $d$. $\blacksquare$

The representation of Algorithm D as a `MIX` program has several points of interest:

**Program D** (*Division of nonnegative integers*). The conventions of this program are analogous to Program A; $\text{rI1} \equiv i - n$, $\text{rI2} \equiv j$, $\text{rI3} \equiv i + j$.

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *001* | `D1` | `JOV` | `OFLO` | $1$ | **D1. Normalize.** |
| $\dots$ | | | | | (See exercise 25) |
| *035* | `D2` | `ENT2` | `M` | $1$ | **D2. Initialize $j$.** $j \leftarrow m$. |
| *036* | | `STZ` | `V+N` | $1$ | Set $v_n \leftarrow 0$, for convenience in D4. |
| *037* | `D3` | `LDA` | `U+N,2(1:5)` | $M + 1$ | **D3. Calculate $\hat{q}$.** |
| *038* | | `LDX` | `U+N-1,2` | $M + 1$ | $\text{rAX} \leftarrow u_{j+n} b + u_{j+n-1}$. |
| *039* | | `DIV` | `V+N-1` | $M + 1$ | $\text{rA} \leftarrow \lfloor \text{rAX} / v_{n-1} \rfloor$. |
| *040* | | `JOV` | `1F` | $M + 1$ | Jump if $\text{quotient} = b$. |
| *041* | | `STA` | `QHAT` | $M + 1$ | $\hat{q} \leftarrow \text{rA}$. |
| *042* | | `STX` | `RHAT` | $M + 1$ | $\hat{r} \leftarrow u_{j+n} b + u_{j+n-1} - \hat{q} v_{n-1}$ |
| *043* | | `JMP` | `2F` | $M + 1$ | $\quad = (u_{j+n} b + u_{j+n-1}) \bmod v_{n-1}$. |

<!-- [Vol. 2 | Book Page 274 | PDF Page 286] -->

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *044* | `1H` | `LDX` | `WM1` | | $\text{rX} \leftarrow b - 1$. |
| *045* | | `LDA` | `U+B-1,2` | | $\text{rA} \leftarrow u_{j+n-1}$. (Here $u_{j+n} = v_{n-1}$.) |
| *046* | | `JMP` | `4F` | | |
| *047* | `3H` | `LDX` | `QHAT` | $E$ | |
| *048* | | `DECX` | `1` | $E$ | Decrease $\hat{q}$ by one. |
| *049* | | `LDA` | `RHAT` | $E$ | Adjust $\hat{r}$ accordingly: |
| *050* | `4H` | `STX` | `QHAT` | $E$ | $\hat{q} \leftarrow \text{rX}$. |
| *051* | | `ADD` | `V+N-1` | $E$ | $\text{rA} \leftarrow \hat{r} + v_{n-1}$. |
| *052* | | `JOV` | `D4` | $E$ | (If $\hat{r}$ will be $\ge b$, $\hat{q} v_{n-2}$ will be $< \hat{r} b$.) |
| *053* | | `STA` | `RHAT` | $E$ | $\hat{r} \leftarrow \text{rA}$. |
| *054* | | `LDA` | `QHAT` | $E$ | |
| *055* | `2H` | `MUL` | `V+N-2` | $M + E + 1$ | |
| *056* | | `CMPA` | `RHAT` | $M + E + 1$ | Test if $\hat{q} v_{n-2} \le \hat{r} b + u_{j+n-2}$. |
| *057* | | `JL` | `D4` | $M + E + 1$ | |
| *058* | | `JG` | `3B` | $E$ | |
| *059* | | `CMPX` | `U+N-2,2` | | |
| *060* | | `JG` | `3B` | | If not, $\hat{q}$ is too large. |
| *061* | `D4` | `ENTX` | `1` | $M + 1$ | **D4. Multiply and subtract.** |
| *062* | | `ENN1` | `N` | $M + 1$ | $i \leftarrow 0$. |
| *063* | | `ENT3` | `0,2` | $M + 1$ | $(i + j) \leftarrow j$. |
| *064* | `2H` | `STX` | `CARRY` | $(M + 1)(N + 1)$ | (Here $1 - b < \text{rX} \le +1$.) |
| *065* | | `LDAN` | `V+N,1` | $(M + 1)(N + 1)$ | |
| *066* | | `MUL` | `QHAT` | $(M + 1)(N + 1)$ | $\text{rAX} \leftarrow -\hat{q} v_i$. |
| *067* | | `SLC` | `5` | $(M + 1)(N + 1)$ | Interchange $\text{rA} \leftrightarrow \text{rX}$. |
| *068* | | `ADD` | `CARRY` | $(M + 1)(N + 1)$ | Add the contribution from the |
| *069* | | `JNOV` | `*+2` | $(M + 1)(N + 1)$ | $\quad$ digit to the right, plus $1$. |
| *070* | | `DECX` | `1` | $K$ | If sum is $\le -b$, carry $-1$. |
| *071* | | `ADD` | `U,3` | $(M + 1)(N + 1)$ | Add $u_{i+j}$. |
| *072* | | `ADD` | `WM1` | $(M + 1)(N + 1)$ | Add $b - 1$ to force $+$ sign. |
| *073* | | `JNOV` | `*+2` | $(M + 1)(N + 1)$ | If no overflow, carry $-1$. |
| *074* | | `INCX` | `1` | $K'$ | $\text{rX} \equiv \text{carry} + 1$. |
| *075* | | `STA` | `U,3` | $(M + 1)(N + 1)$ | $u_{i+j} \leftarrow \text{rA}$ (may be minus zero). |
| *076* | | `INC1` | `1` | $(M + 1)(N + 1)$ | |
| *077* | | `INC3` | `1` | $(M + 1)(N + 1)$ | |
| *078* | | `J1NP` | `2B` | $(M + 1)(N + 1)$ | Repeat for $0 \le i \le n$. |
| *079* | `D5` | `LDA` | `QHAT` | $M + 1$ | **D5. Test remainder.** |
| *080* | | `STA` | `Q,2` | $M + 1$ | Set $q_j \leftarrow \hat{q}$. |
| *081* | | `JXP` | `D7` | $M + 1$ | (Here $\text{rX} = 0$ or $1$, since $v_n = 0$.) |
| *082* | `D6` | `DECA` | `1` | | **D6. Add back.** |
| *083* | | `STA` | `Q,2` | | Set $q_j \leftarrow \hat{q} - 1$. |
| *084* | | `ENN1` | `N` | | $i \leftarrow 0$. |
| *085* | | `ENT3` | `0,2` | | $(i + j) \leftarrow j$. |
| *086* | `1H` | `ENTA` | `0` | | (This is essentially Program A.) |
| *087* | `2H` | `ADD` | `U,3` | | |
| *088* | | `ADD` | `V+N,1` | | |
| *089* | | `STA` | `U,3` | | |
| *090* | | `INC1` | `1` | | |
| *091* | | `INC3` | `1` | | |
| *092* | | `JNOV` | `1B` | | |

<!-- [Vol. 2 | Book Page 275 | PDF Page 287] -->

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *093* | | `ENTA` | `1` | | |
| *094* | | `J1NP` | `2B` | | |
| *095* | `D7` | `DEC2` | `1` | $M + 1$ | **D7. Loop on $j$.** |
| *096* | | `J2NN` | `D3` | $M + 1$ | Repeat for $m \ge j \ge 0$. |
| *097* | `D8` | $\dots$ | | | (See exercise 26) $\blacksquare$ |

Note how easily the rather complex-appearing calculations and decisions of step D3 can be handled inside the machine. Notice also that the program for step D4 is analogous to Program M, except that the ideas of Program S have also been incorporated.

The running time for Program D can be estimated by considering the quantities $M$, $N$, $E$, $K$, and $K'$ shown in the program. (These quantities ignore several situations that occur only with very low probability; for example, we may assume that lines 044–046, 059–060, and step D6 are never executed.) Here $M + 1$ is the number of words in the quotient; $N$ is the number of words in the divisor; $E$ is the number of times $\hat{q}$ is adjusted downwards in step D3; $K$ and $K'$ are the number of times certain carry adjustments are made during the multiply-subtract loop. If we assume that $K + K'$ is approximately $(N + 1)(M + 1)$, and that $E$ is approximately $\frac{1}{2}M$, we get a total running time of approximately $30MN + 30N + 89M + 106$ cycles, plus $67N + 235M + 4$ more if $d > 1$. (The program segments of exercises 25 and 26 are included in these totals.) When $M$ and $N$ are large, this is only about seven percent longer than the time needed by Program M to multiply the quotient by the divisor.

When the radix $b$ is comparatively small, so that $b^2$ is less than the computer's word size, multiprecision division can be speeded up by not reducing individual digits of intermediate results to the range $[0 \mathinner{\ldotp\ldotp} b)$; see D. M. Smith, *Math. Comp.* **65** (1996), 157–163. Further commentary on Algorithm D appears in the exercises at the close of this section.

It is possible to debug programs for multiple-precision arithmetic by using the multiplication and addition routines to check the result of the division routine, etc. The following type of test data is occasionally useful:

$$(t^m - 1)(t^n - 1) = t^{m+n} - t^n - t^m + 1.$$

If $m < n$, this number has the radix-$t$ expansion

$$\underbrace{(t - 1) \quad \dots \quad (t - 1)}_{m - 1 \text{ places}} \quad (t - 2) \quad \underbrace{(t - 1) \quad \dots \quad (t - 1)}_{n - m \text{ places}} \quad \underbrace{0 \quad \dots \quad 0}_{m - 1 \text{ places}} \quad 1;$$

for example, $(10^3 - 1)(10^8 - 1) = 99899999001$. In the case of Program D, it is also necessary to find some test cases that cause the rarely executed parts of the program to be exercised; some portions of that program would probably never get tested even if a million random test cases were tried. (See exercise 22.)

Now that we have seen how to operate with signed-magnitude numbers, let us consider what approach should be taken to the same problems when a computer with complement notation is being used. For two's complement and ones' complement notations, it is usually best to let the radix $b$ be *one half* of the

<!-- [Vol. 2 | Book Page 276 | PDF Page 288] -->

word size; thus for a $32$-bit computer word we would use $b = 2^{31}$ in the algorithms above. The sign bit of all but the most significant word of a multiple-precision number will be zero, so that no anomalous sign correction takes place during the computer's multiplication and division operations. In fact, the basic meaning of complement notation requires that we consider all but the most significant word to be nonnegative. For example, assuming an $8$-bit word, the two's complement number

$$11011111 \quad 11111110 \quad 11010111$$

(where the sign bit is shown only in the most significant word) is properly thought of as

$$-2^{21} + (1011111)_2 \cdot 2^{14} + (1111110)_2 \cdot 2^7 + (1101011)_2.$$

On the other hand, some binary computers that work with two's complement notation also provide true unsigned arithmetic as well. For example, let $x$ and $y$ be $32$-bit operands. A computer might regard them as two's complement numbers in the range $-2^{31} \le x, y < 2^{31}$, or as unsigned numbers in the range $0 \le x, y < 2^{32}$. If we ignore overflow, the $32$-bit sum $(x + y) \bmod 2^{32}$ is the same under either interpretation; but overflow occurs in different circumstances when we change the assumed range. If the computer allows easy computation of the carry bit $\lfloor (x + y)/2^{32} \rfloor$ in the unsigned interpretation, and if it provides a full $64$-bit product of unsigned $32$-bit integers, we can use $b = 2^{32}$ instead of $b = 2^{31}$ in our high-precision algorithms.

Addition of signed numbers is slightly easier when complement notations are being used, since the routine for adding $n$-place nonnegative integers can be used for arbitrary $n$-place integers; the sign appears only in the first word, so the less significant words may be added together irrespective of the actual sign. (Special attention must be given to the leftmost carry when ones' complement notation is being used, however; it must be added into the least significant word, and possibly propagated further to the left.) Similarly, we find that subtraction of signed numbers is slightly simpler with complement notation. On the other hand, multiplication and division seem to be done most easily by working with nonnegative quantities and doing suitable complementation operations beforehand to make sure that both operands are nonnegative. It may be possible to avoid this complementation by devising some tricks for working directly with negative numbers in a complement notation, and it is not hard to see how this could be done in double-precision multiplication; but care should be taken not to slow down the inner loops of the subroutines when high precision is required.

Let us now turn to an analysis of the quantity $K$ that arises in Program A, namely the number of carries that occur when two $n$-place numbers are being added together. Although $K$ has no effect on the total running time of Program A, it does affect the running time of the Program A's counterparts that deal with complement notations, and its analysis is interesting in itself as a significant application of generating functions.

Suppose that $u$ and $v$ are independent random $n$-place integers, uniformly distributed in the range $0 \le u, v < b^n$. Let $p_{nk}$ be the probability that exactly $k$ carries occur in the addition of $u$ to $v$, *and* that one of these carries occurs

<!-- [Vol. 2 | Book Page 277 | PDF Page 289] -->

in the most significant position (so that $u + v \ge b^n$). Similarly, let $q_{nk}$ be the probability that exactly $k$ carries occur, but that there is no carry in the most significant position. Then it is not hard to see that, for all $k$ and $n$,

$$\begin{aligned}
p_{0k} &= 0, & p_{(n+1)(k+1)} &= \frac{b + 1}{2b} p_{nk} + \frac{b - 1}{2b} q_{nk}, \\
q_{0k} &= \delta_{0k}, & q_{(n+1)k} &= \frac{b - 1}{2b} p_{nk} + \frac{b + 1}{2b} q_{nk};
\end{aligned} \tag{3}$$

this happens because $(b - 1)/2b$ is the probability that $u_{n-1} + v_{n-1} \ge b$ and $(b + 1)/2b$ is the probability that $u_{n-1} + v_{n-1} + 1 \ge b$, when $u_{n-1}$ and $v_{n-1}$ are independently and uniformly distributed integers in the range $0 \le u_{n-1}, v_{n-1} < b$.

To obtain further information about these quantities $p_{nk}$ and $q_{nk}$, we set up the generating functions

$$P(z, t) = \sum_{k, n} p_{nk} z^k t^n, \qquad Q(z, t) = \sum_{k, n} q_{nk} z^k t^n. \tag{4}$$

From $(3)$ we have the basic relations

$$\begin{aligned}
P(z, t) &= zt \left(\frac{b + 1}{2b} P(z, t) + \frac{b - 1}{2b} Q(z, t)\right), \\
Q(z, t) &= 1 + t \left(\frac{b - 1}{2b} P(z, t) + \frac{b + 1}{2b} Q(z, t)\right).
\end{aligned}$$

These two equations are readily solved for $P(z, t)$ and $Q(z, t)$; and if we let

$$G(z, t) = P(z, t) + Q(z, t) = \sum_n G_n(z) t^n,$$

where $G_n(z)$ is the generating function for the total number of carries when $n$-place numbers are added, we find that

$$G(z, t) = (b - zt) / p(z, t), \qquad \text{where } p(z, t) = b - \frac{1}{2}(1 + b)(1 + z)t + zt^2. \tag{5}$$

Note that $G(1, t) = 1/(1 - t)$, and this checks with the fact that $G_n(1)$ must equal $1$ (it is the sum of all the possible probabilities). Taking partial derivatives of $(5)$ with respect to $z$, we find that

$$\begin{aligned}
\frac{\partial G}{\partial z} &= \sum_n G'_n(z) t^n = \frac{-t}{p(z, t)} + \frac{t(b - zt)(b + 1 - 2t)}{2 p(z, t)^2}; \\
\frac{\partial^2 G}{\partial z^2} &= \sum_n G''_n(z) t^n = \frac{-t^2(b + 1 - 2t)}{p(z, t)^2} + \frac{t^2(b - zt)(b + 1 - 2t)^2}{2 p(z, t)^3}.
\end{aligned}$$

Now let us put $z = 1$ and expand in partial fractions:

$$\begin{aligned}
\sum_n G'_n(1) t^n &= \frac{t}{2} \left(\frac{1}{(1 - t)^2} - \frac{1}{(b - 1)(1 - t)} + \frac{1}{(b - 1)(b - t)}\right), \\
\sum_n G''_n(1) t^n &= \frac{t^2}{2} \left(\frac{1}{(1 - t)^3} - \frac{1}{(b - 1)^2(1 - t)} + \frac{1}{(b - 1)^2(b - t)} + \frac{1}{(b - 1)(b - t)^2}\right).
\end{aligned}$$

<!-- [Vol. 2 | Book Page 278 | PDF Page 290] -->

It follows that the average number of carries, the mean value of $K$, is

$$G'_n(1) = \frac{1}{2}\left(n - \frac{1}{b - 1}\left(1 - \left(\frac{1}{b}\right)^n\right)\right); \tag{6}$$

the variance is

$$\begin{aligned}
G''_n(1) &+ G'_n(1) - G'_n(1)^2 \\
&= \frac{1}{4}\left(n + \frac{2n}{b - 1} - \frac{2b + 1}{(b - 1)^2} + \frac{2b + 2}{(b - 1)^2}\left(\frac{1}{b}\right)^n - \frac{1}{(b - 1)^2}\left(\frac{1}{b}\right)^{2n}\right).
\end{aligned} \tag{7}$$

So the number of carries is just slightly less than $\frac{1}{2}n$ under these assumptions.

#### History and bibliography

The early history of the classical algorithms described in this section is left as an interesting project for the reader, and only the history of their implementation on computers will be traced here.

The use of $10^n$ as an assumed radix when multiplying large numbers on a desk calculator was discussed by D. N. Lehmer and J. P. Ballantine, *AMM* **30** (1923), 67–69.

Double-precision arithmetic on digital computers was first treated by J. von Neumann and H. H. Goldstine in their introductory notes on programming, originally published in 1947 [J. von Neumann, *Collected Works* **5**, 142–151]. Theorems A and B above are due to D. A. Pope and M. L. Stein [*CACM* **3** (1960), 652–654], whose paper also contains a bibliography of earlier work on double-precision routines. Other ways of choosing the trial quotient $\hat{q}$ have been discussed by A. G. Cox and H. A. Luther, *CACM* **4** (1961), 353 [divide by $v_{n-1} + 1$ instead of $v_{n-1}$], and by M. L. Stein, *CACM* **7** (1964), 472–474 [divide by $v_{n-1}$ or $v_{n-1} + 1$ according to the magnitude of $v_{n-2}$]; E. V. Krishnamurthy [*CACM* **8** (1965), 179–181] showed that examination of the single-precision remainder in the latter method leads to an improvement over Theorem B. Krishnamurthy and Nandi [*CACM* **10** (1967), 809–813] suggested a way to replace the normalization and unnormalization operations of Algorithm D by a calculation of $\hat{q}$ based on several leading digits of the operands. G. E. Collins and D. R. Musser have carried out an interesting analysis of the original Pope and Stein algorithm [*Information Processing Letters* **6** (1977), 151–155].

Several alternative approaches to division have also been suggested:
- 1) "Fourier division" [J. Fourier, *Analyse des Équations Déterminées* (Paris: 1831), §2.21]. This method, which was often used on desk calculators, essentially obtains each new quotient digit by increasing the precision of the divisor and the dividend at each step. Some rather extensive tests by the author have indicated that such a method is inferior to the divide-and-correct technique above, but there may be some applications in which Fourier division is practical. See D. H. Lehmer, *AMM* **33** (1926), 198–206; J. V. Uspensky, *Theory of Equations* (New York: McGraw–Hill, 1948), 159–164.
- 2) "Newton's method" for evaluating the reciprocal of a number was extensively used in early computers when there was no single-precision division instruction. The idea is to find some initial approximation $x_0$ to the number $1/v$, then to let

<!-- [Vol. 2 | Book Page 279 | PDF Page 291] -->

  $x_{n+1} = 2x_n - v x_n^2$. This method converges rapidly to $1/v$, since $x_n = (1 - \epsilon)/v$ implies that $x_{n+1} = (1 - \epsilon^2)/v$. Convergence to third order, with $\epsilon$ replaced by $O(\epsilon^3)$ at each step, can be obtained using the formula

$$\begin{aligned}
x_{n+1} &= x_n + x_n(1 - vx_n) + x_n(1 - vx_n)^2 \\
&= x_n\bigl(1 + (1 - vx_n)\bigl(1 + (1 - vx_n)\bigr)\bigr),
\end{aligned}$$

  and similar formulas hold for fourth-order convergence, etc.; see P. Rabinowitz, *CACM* **4** (1961), 98. For calculations on extremely large numbers, Newton's second-order method and subsequent multiplication by $u$ can actually be considerably faster than Algorithm D, if we increase the precision of $x_n$ at each step and if we also use the fast multiplication routines of Section 4.3.3. (See Algorithm 4.3.3R for details.) Some related iterative schemes have been discussed by E. V. Krishnamurthy, *IEEE Trans.* **C-19** (1970), 227–231.
- 3) Division methods have also been based on the evaluation of

$$\frac{u}{v + \epsilon} = \frac{u}{v}\left(1 - \left(\frac{\epsilon}{v}\right) + \left(\frac{\epsilon}{v}\right)^2 - \left(\frac{\epsilon}{v}\right)^3 + \dots\right).$$

  See H. H. Laughlin, *AMM* **37** (1930), 287–293. We have used this idea in the double-precision case (Eq. 4.2.3–(2)).

Besides the references just cited, the following early articles concerning multiple-precision arithmetic are also of interest: High-precision routines for floating point calculations using ones' complement arithmetic were described by A. H. Stroud and D. Secrest, *Comp. J.* **6** (1963), 62–66. Extended-precision subroutines for use in FORTRAN programs were described by B. I. Blum, *CACM* **8** (1965), 318–320, and for use in ALGOL by M. Tienari and V. Suokonautio, *BIT* **6** (1966), 332–338. Arithmetic on integers with *unlimited* precision, making use of linked memory allocation techniques, was elegantly introduced by G. E. Collins, *CACM* **9** (1966), 578–589. For a much larger repertoire of multiple-precision operations, including logarithms and trigonometric functions, see R. P. Brent, *ACM Trans. Math. Software* **4** (1978), 57–81; D. M. Smith, *ACM Trans. Math. Software* **17** (1991), 273–283.

Human progress in calculation has traditionally been measured by the number of decimal digits of $\pi$ that were known at a given point in history. Section 4.1 mentions some of the early developments; by 1719, Thomas Fantet de Lagny had computed $\pi$ to $127$ decimal places [*Mémoires Acad. Sci. Paris* (1719), 135–145; a typographical error affected the $113$th digit]. After better formulas were discovered, a famous mental calculator from Hamburg named Zacharias Dase needed less than two months to calculate $200$ decimal digits correctly in 1844 [*Crelle* **27** (1844), 198]. Then William Shanks published $607$ decimals of $\pi$ in 1853, and continued to extend his calculations until he had obtained $707$ digits in 1873. [See W. Shanks, *Contributions to Mathematics* (London: 1853); *Proc. Royal Soc. London* **21** (1873), 318–319; **22** (1873), 45–46; J. C. V. Hoffmann, *Zeit. für math. und naturwiss. Unterricht* **26** (1895), 261–264.] Shanks's $707$-place value was widely quoted in mathematical reference books for many years,

<!-- [Vol. 2 | Book Page 280 | PDF Page 292] -->

but D. F. Ferguson noticed in 1945 that it contained several mistakes beginning at the $528$th decimal place [*Math. Gazette* **30** (1946), 89–90]. G. Reitwiesner and his colleagues used $70$ hours of computing time on ENIAC during Labor Day weekend in 1949 to obtain $2037$ correct decimals [*Math. Tables and Other Aids to Comp.* **4** (1950), 11–15]. F. Genuys reached $10,000$ digits in 1958, after $100$ minutes on an IBM 704 [*Chiffres* **1** (1958), 17–22]; shortly afterwards, the first $100,000$ digits were published by D. Shanks [no relation to William] and J. W. Wrench, Jr. [*Math. Comp.* **16** (1962), 76–99], after about $8$ hours on an IBM 7090 and another $4.5$ hours for checking. Their check actually revealed a transient hardware error, which went away when the computation was repeated. One million digits of $\pi$ were computed by Jean Guilloud and Martine Bouyer of the French Atomic Energy Commission in 1973, after nearly $24$ hours of computer time on a CDC 7600 [see A. Shibata, *Surikagaku* **20** (1982), 65–73]. Amazingly, Dr. I. J. Matrix had correctly predicted seven years earlier that the millionth digit would turn out to be "$5$" [Martin Gardner, *New Mathematical Diversions* (Simon and Schuster, 1966), addendum to Chapter 8]. The billion-digit barrier was passed in 1989 by Gregory V. Chudnovsky and David V. Chudnovsky, and independently by Yasumasa Kanada and Yoshiaki Tamura; the Chudnovskys extended their calculation to two billion digits in 1991, after $250$ hours of computation on a home-built parallel machine. [See Richard Preston, *The New Yorker* **68**, 2 (2 March 1992), 36–67. The novel formula used by the Chudnovskys is described in *Proc. Nat. Acad. Sci.* **86** (1989), 8178–8182.] Yasumasa Kanada and Daisuke Takahashi obtained more than $51.5$ billion digits in July, 1997, using two independent methods that required respectively $29.0$ and $37.1$ hours on a HITACHI SR2201 computer with $1024$ processing elements. Stay tuned for new records as we move into a new millenium.

We have restricted our discussion in this section to arithmetic techniques for use in computer programming. Many algorithms for *hardware* implementation of arithmetic operations are also quite interesting, but they appear to be inapplicable to high-precision software routines; see, for example, G. W. Reitwiesner, "Binary Arithmetic," *Advances in Computers* **1** (New York: Academic Press, 1960), 231–308; O. L. MacSorley, *Proc. IRE* **49** (1961), 67–91; G. Metze, *IRE Trans.* **EC-11** (1962), 761–764; H. L. Garner, "Number Systems and Arithmetic," *Advances in Computers* **6** (New York: Academic Press, 1965), 131–194. An infamous but very instructive bug in the division routine of the 1994 Pentium chip is discussed by A. Edelman in *SIAM Review* **39** (1997), 54–67. The minimum achievable execution time for hardware addition and multiplication operations has been investigated by S. Winograd, *JACM* **12** (1965), 277–285, **14** (1967), 793–802; by R. P. Brent, *IEEE Trans.* **C-19** (1970), 758–759; and by R. W. Floyd, *FOCS* **16** (1975), 3–5. See also Section 4.3.3E.

#### EXERCISES

**1.** $[42]$ Study the early history of the classical algorithms for arithmetic by looking up the writings of, say, Sun Tsŭ, al-Khwārizmī, al-Uqlīdisī, Fibonacci, and Robert

<!-- [Vol. 2 | Book Page 281 | PDF Page 293] -->

Recorde, and by translating their methods as faithfully as possible into precise algorithmic notation.

**2.** $[15]$ Generalize Algorithm A so that it does "column addition," obtaining the sum of $m$ nonnegative $n$-place integers. (Assume that $m \le b$.)

**3.** $[21]$ Write a `MIX` program for the algorithm of exercise 2, and estimate its running time as a function of $m$ and $n$.

**4.** $[M21]$ Give a formal proof of the validity of Algorithm A, using the method of inductive assertions explained in Section 1.2.1.

**5.** $[21]$ Algorithm A adds the two inputs by going from right to left, but sometimes the data is more readily accessible from left to right. Design an algorithm that produces the same answer as Algorithm A, but that generates the digits of the answer from left to right, going back to change previous values if a carry occurs to make a previous value incorrect. [*Note:* Early Hindu and Arabic manuscripts dealt with addition from left to right in this way, probably because it was customary to work from left to right on an abacus; the right-to-left addition algorithm was a refinement due to al-Uqlīdisī, perhaps because Arabic is written from right to left.]

**► 6.** $[22]$ Design an algorithm that adds from left to right (as in exercise 5), but never stores a digit of the answer until this digit cannot possibly be affected by future carries; there is to be no changing of any answer digit once it has been stored. [*Hint:* Keep track of the number of consecutive $(b - 1)$'s that have not yet been stored in the answer.] This sort of algorithm would be appropriate, for example, in a situation where the input and output numbers are to be read and written from left to right on magnetic tapes, or if they appear in straight linear lists.

**7.** $[M26]$ Determine the average number of times the algorithm of exercise 5 will find that a carry makes it necessary to go back and change $k$ digits of the partial answer, for $k = 1, 2, \dots, n$. (Assume that both inputs are independently and uniformly distributed between $0$ and $b^n - 1$.)

**8.** $[M26]$ Write a `MIX` program for the algorithm of exercise 5, and determine its average running time based on the expected number of carries as computed in the text.

**► 9.** $[21]$ Generalize Algorithm A to obtain an algorithm that adds two $n$-place numbers in a *mixed-radix* number system, with bases $b_0, b_1, \dots$ (from right to left). Thus the least significant digits lie between $0$ and $b_0 - 1$, the next digits lie between $0$ and $b_1 - 1$, etc.; see Eq. 4.1–(9).

**10.** $[18]$ Would Program S work properly if the instructions on lines 06 and 07 were interchanged? If the instructions on lines 05 and 06 were interchanged?

**11.** $[10]$ Design an algorithm that compares two nonnegative $n$-place integers $u = (u_{n-1} \dots u_1 u_0)_b$ and $v = (v_{n-1} \dots v_1 v_0)_b$, to determine whether $u < v$, $u = v$, or $u > v$.

**12.** $[16]$ Algorithm S assumes that we know which of the two input operands is the larger; if this information is not known, we could go ahead and perform the subtraction anyway, and we would find that an extra borrow is still present at the end of the algorithm. Design another algorithm that could be used (if there is a borrow present at the end of Algorithm S) to complement $(w_{n-1} \dots w_1 w_0)_b$ and therefore to obtain the absolute value of the difference of $u$ and $v$.

**13.** $[21]$ Write a `MIX` program that multiplies $(u_{n-1} \dots u_1 u_0)_b$ by $v$, where $v$ is a single-precision number (that is, $0 \le v < b$), producing the answer $(w_n \dots w_1 w_0)_b$. How much running time is required?

<!-- [Vol. 2 | Book Page 282 | PDF Page 294] -->

**► 14.** $[M22]$ Give a formal proof of the validity of Algorithm M, using the method of inductive assertions explained in Section 1.2.1. (See exercise 4.)

**15.** $[M20]$ If we wish to form the product of two $n$-place fractions, $(.u_1 u_2 \dots u_n)_b \times (.v_1 v_2 \dots v_n)_b$, and to obtain only an $n$-place approximation $(.w_1 w_2 \dots w_n)_b$ to the result, Algorithm M could be used to obtain a $2n$-place answer that is subsequently rounded to the desired approximation. But this involves about twice as much work as is necessary for reasonable accuracy, since the products $u_i v_j$ for $i + j > n + 2$ contribute very little to the answer.

Give an estimate of the maximum error that can occur, if these products $u_i v_j$ for $i + j > n + 2$ are not computed during the multiplication, but are assumed to be zero.

**► 16.** $[20]$ (*Short division.*) Design an algorithm that divides a nonnegative $n$-place integer $(u_{n-1} \dots u_1 u_0)_b$ by $v$, where $v$ is a single-precision number (that is, $0 < v < b$), producing the quotient $(w_{n-1} \dots w_1 w_0)_b$ and remainder $r$.

**17.** $[M20]$ In the notation of Fig. 6, assume that $v_{n-1} \ge \lfloor b/2 \rfloor$; show that if $u_n = v_{n-1}$, we must have $q = b - 1$ or $b - 2$.

**18.** $[M20]$ In the notation of Fig. 6, show that if $q' = \lfloor (u_n b + u_{n-1})/(v_{n-1} + 1) \rfloor$, then $q' \le q$.

**► 19.** $[M21]$ In the notation of Fig. 6, let $\hat{q}$ be an approximation to $q$, and let $\hat{r} = u_n b + u_{n-1} - \hat{q} v_{n-1}$. Assume that $v_{n-1} > 0$. Show that if $\hat{q} v_{n-2} > b\hat{r} + u_{n-2}$, then $q < \hat{q}$. [*Hint:* Strengthen the proof of Theorem A by examining the influence of $v_{n-2}$.]

**20.** $[M22]$ Using the notation and assumptions of exercise 19, show that if $\hat{q} v_{n-2} \le b\hat{r} + u_{n-2}$, then $\hat{q} = q$ or $q = \hat{q} - 1$.

**► 21.** $[M23]$ Show that if $v_{n-1} \ge \lfloor b/2 \rfloor$, and if $\hat{q} v_{n-2} \le b\hat{r} + u_{n-2}$ but $\hat{q} \ne q$ in the notation of exercises 19 and 20, then $u \bmod v \ge (1 - 2/b)v$. (The latter event occurs with approximate probability $2/b$, so that when $b$ is the word size of a computer we must have $q_j = \hat{q}$ in Algorithm D except in very rare circumstances.)

**► 22.** $[24]$ Find an example of a four-digit number divided by a three-digit number for which step D6 is necessary in Algorithm D, when the radix $b$ is $10$.

**23.** $[M23]$ Given that $v$ and $b$ are integers, and that $1 \le v < b$, prove that we always have $\lceil b/2 \rceil \le v \lfloor (b - 1)/v \rfloor < b$.

**24.** $[M20]$ Using the law of the distribution of leading digits explained in Section 4.2.4, give an approximate formula for the probability that $d = 1$ in Algorithm D. (When $d = 1$, we can omit most of the calculation in steps D1 and D8.)

**25.** $[26]$ Write a `MIX` routine for step D1, which is needed to complete Program D.

**26.** $[21]$ Write a `MIX` routine for step D8, which is needed to complete Program D.

**27.** $[M20]$ Prove that at the beginning of step D8 in Algorithm D, the unnormalized remainder $(u_{n-1} \dots u_1 u_0)_b$ is always an exact multiple of $d$.

**28.** $[M30]$ (A. Svoboda, *Stroje na Zpracování Informací* **9** (1963), 25–32.) Let $v = (v_{n-1} \dots v_1 v_0)_b$ be any radix $b$ integer, where $v_{n-1} \ne 0$. Perform the following operations:
- **N1.** If $v_{n-1} < b/2$, multiply $v$ by $\lfloor (b + 1)/(v_{n-1} + 1) \rfloor$. Let the result of this step be $(v_n v_{n-1} \dots v_1 v_0)_b$.
- **N2.** If $v_n = 0$, set $v \leftarrow v + (1/b)\lfloor b(b - v_{n-1})/(v_{n-1} + 1) \rfloor v$; let the result of this step be $(v_n v_{n-1} \dots v_0 . v_{-1} \dots)_b$. Repeat step N2 until $v_n \ne 0$.

<!-- [Vol. 2 | Book Page 283 | PDF Page 295] -->

Prove that step N2 will be performed at most three times, and that we must always have $v_n = 1$, $v_{n-1} = 0$ at the end of the calculations.

[*Note:* If $u$ and $v$ are both multiplied by the constants above, we do not change the value of the quotient $u/v$, and the divisor has been converted into the form $(1 0 v_{n-2} \dots v_0 . v_{-1} v_{-2} v_{-3})_b$. This form of the divisor is very convenient because, in the notation of Algorithm D, we may simply take $\hat{q} = u_{j+n}$ as a trial divisor at the beginning of step D3, or $\hat{q} = b - 1$ when $(u_{j+n+1}, u_{j+n}) = (1, 0)$.]

**29.** $[15]$ Prove or disprove: At the beginning of step D7 of Algorithm D, we always have $u_{j+n} = 0$.

**► 30.** $[22]$ If memory space is limited, it may be desirable to use the same storage locations for both input and output during the performance of some of the algorithms in this section. Is it possible to have $w_0, w_1, \dots, w_{n-1}$ stored in the same respective locations as $u_0, \dots, u_{n-1}$ or $v_0, \dots, v_{n-1}$ during Algorithm A or S? Is it possible to have the quotient $q_0, \dots, q_m$ occupy the same locations as $u_n, \dots, u_{m+n}$ in Algorithm D? Is there any permissible overlap of memory locations between input and output in Algorithm M?

**31.** $[28]$ Assume that $b = 3$ and that $u = (u_{m+n-1} \dots u_1 u_0)_3$, $v = (v_{n-1} \dots v_1 v_0)_3$ are integers in *balanced ternary* notation (see Section 4.1), $v_{n-1} \ne 0$. Design a long-division algorithm that divides $u$ by $v$, obtaining a remainder whose absolute value does not exceed $\frac{1}{2}|v|$. Try to find an algorithm that would be efficient if incorporated into the arithmetic circuitry of a balanced ternary computer.

**32.** $[M40]$ Assume that $b = 2i$ and that $u$ and $v$ are complex numbers expressed in the quater-imaginary number system. Design algorithms that divide $u$ by $v$, perhaps obtaining a suitable remainder of some sort, and compare their efficiency.

**33.** $[M40]$ Design an algorithm for taking square roots, analogous to Algorithm D and to the traditional pencil-and-paper method for extracting square roots.

**34.** $[40]$ Develop a set of computer subroutines for doing the four arithmetic operations on arbitrary integers, putting no constraint on the size of the integers except for the implicit assumption that the total memory capacity of the computer should not be exceeded. (Use linked memory allocation, so that no time is wasted in finding room to put the results.)

**35.** $[40]$ Develop a set of computer subroutines for "decuple-precision floating point" arithmetic, using excess $0$, base $b$, nine-place floating point number representation, where $b$ is the computer word size, and allowing a full word for the exponent. (Thus each floating point number is represented in $10$ words of memory, and all scaling is done by moving full words instead of by shifting within the words.)

**36.** $[M25]$ Explain how to compute $\ln \phi$ to high precision, given a suitably precise approximation to $\phi$, using only multiprecision addition, subtraction, and division by small numbers.

**► 37.** $[20]$ (E. Salamin.) Explain how to avoid the normalization and unnormalization steps of Algorithm D, when $d$ is a power of $2$ on a binary computer, without changing the sequence of trial quotient digits computed by that algorithm. (How can $\hat{q}$ be computed in step D3 if the normalization of step D1 hasn't been done?)

**38.** $[M35]$ Suppose $u$ and $v$ are integers in the range $0 \le u, v < 2^n$. Devise a way to compute the geometric mean $\lfloor \sqrt{uv} + \frac{1}{2} \rfloor$ by doing $O(n)$ operations of addition, subtraction, and comparison of $(n + 2)$-bit numbers. [*Hint:* Use a "pipeline" to combine the classical methods of multiplication and square rooting.]

<!-- [Vol. 2 | Book Page 284 | PDF Page 296] -->

**39.** $[25]$ (D. Bailey, P. Borwein, and S. Plouffe, 1996.) Explain how to compute the $n$th bit of the binary representation of $\pi$ without knowing the previous $n - 1$ bits, by using the identity

$$\pi = \sum_{k \ge 0} \frac{1}{16^k} \left(\frac{4}{8k + 1} - \frac{2}{8k + 4} - \frac{1}{8k + 5} - \frac{1}{8k + 6}\right)$$

and doing $O(n \log n)$ arithmetic operations on $O(\log n)$-bit integers. (Assume that the binary digits of $\pi$ do not have surprisingly long stretches of consecutive $0$s or $1$s.)

**40.** $[M24]$ Sometimes we want to divide $u$ by $v$ when we know that the remainder will be zero. Show that if $u$ is a $2n$-place number and $v$ is an $n$-place number with $u \bmod v = 0$, we can save about $75\%$ of the work of Algorithm D if we compute half of the quotient from left to right and the other half from right to left.

**► 41.** $[M26]$ Many applications of high-precision arithmetic require repeated calculations modulo a fixed $n$-place number $w$, where $w$ is relatively prime to the base $b$. We can speed up such calculations by using a trick due to Peter L. Montgomery [*Math. Comp.* **44** (1985), 519–521], which streamlines the remaindering process by essentially working from right to left instead of left to right.
- **a)** Given $u = \pm(u_{m+n-1} \dots u_1 u_0)_b$, $w = (w_{n-1} \dots w_1 w_0)_b$, and a number $w'$ such that $w_0 w' \bmod b = 1$, show how to compute $v = \pm(v_{n-1} \dots v_1 v_0)_b$ such that $b^m v \bmod w = u \bmod w$.
- **b)** Given $n$-place signed integers $u$, $v$, $w$ with $|u|, |v| < w$, and given $w'$ as in (a), show how to calculate an $n$-place integer $t$ such that $|t| < w$ and $b^n t \equiv uv$ (modulo $w$).
- **c)** How do the algorithms of (a) and (b) facilitate arithmetic $\bmod w$?

**42.** $[HM35]$ Given $m$ and $b$, let $P_{nk}$ be the probability that $\lfloor (u_1 + \dots + u_m)/b^n \rfloor = k$, when $u_1, \dots, u_m$ are random $n$-place integers in radix $b$. (This is the distribution of $w_n$ in the column addition algorithm of exercise 2.) Show that $P_{nk} = \frac{1}{m!} \left\langle \begin{matrix} m \\ k \end{matrix} \right\rangle + O(b^{-n})$, where $\left\langle \begin{matrix} m \\ k \end{matrix} \right\rangle$ is an Eulerian number (see Section 5.1.3).

**► 43.** $[22]$ Shades of gray or components of color values in digitized images are usually represented as $8$-bit numbers $u$ in the range $[0 \mathinner{\ldotp\ldotp} 255]$, denoting the fraction $u/255$. Given two such fractions $u/255$ and $v/255$, graphical algorithms often need to compute their approximate product $w/255$, where $w$ is the nearest integer to $uv/255$. Prove that $w$ can be obtained from the efficient formula

$$t = uv + 128, \qquad w = \lfloor (\lfloor t/256 \rfloor + t)/256 \rfloor.$$
