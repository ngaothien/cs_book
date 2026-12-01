<!-- [Vol. 2 | Book Page 294 | PDF Page 306] -->

### \*4.3.3. How Fast Can We Multiply?

The conventional procedure for multiplication in positional number systems, Algorithm 4.3.1M, requires approximately $cmn$ operations to multiply an $m$-place number by an $n$-place number, where $c$ is a constant. In this section, let us assume for convenience that $m = n$, and let us consider the following question: *Does every general computer algorithm for multiplying two $n$-place numbers require an execution time proportional to $n^2$, as $n$ increases?*

(In this question, a "general" algorithm means one that accepts, as input, the number $n$ and two arbitrary $n$-place numbers in positional notation; the algorithm is supposed to output their product in positional form. Certainly if we were allowed to choose a different algorithm for each value of $n$, the question would be of no interest, since multiplication could be done for any specific value of $n$ by a "table-lookup" operation in some huge table. The term "computer algorithm" is meant to imply an algorithm that is suitable for implementation on a digital computer like `MIX`, and the execution time is to be the time it takes to perform the algorithm on such a computer.)

#### A. Digital methods

The answer to the question above is, rather surprisingly, "No," and, in fact, it is not very difficult to see why. For convenience, let us assume throughout this section that we are working with integers expressed in binary notation. If we have two $2n$-bit numbers $u = (u_{2n-1} \dots u_1 u_0)_2$ and $v = (v_{2n-1} \dots v_1 v_0)_2$, we can write

$$u = 2^n U_1 + U_0, \qquad v = 2^n V_1 + V_0, \tag{1}$$

<!-- [Vol. 2 | Book Page 295 | PDF Page 307] -->

where $U_1 = (u_{2n-1} \dots u_n)_2$ is the "most significant half" of the number $u$ and $U_0 = (u_{n-1} \dots u_0)_2$ is the "least significant half"; similarly $V_1 = (v_{2n-1} \dots v_n)_2$ and $V_0 = (v_{n-1} \dots v_0)_2$. Now we have

$$uv = (2^{2n} + 2^n) U_1 V_1 + 2^n (U_1 - U_0)(V_0 - V_1) + (2^n + 1) U_0 V_0. \tag{2}$$

This formula reduces the problem of multiplying $2n$-bit numbers to three multiplications of $n$-bit numbers, namely $U_1 V_1$, $(U_1 - U_0)(V_0 - V_1)$, and $U_0 V_0$, plus some simple shifting and adding operations.

Formula $(2)$ can be used to multiply double-precision inputs when we want a quadruple-precision result, and it will be just a little faster than the traditional method on many machines. But the main advantage of $(2)$ is that we can use it to define a recursive process for multiplication that is significantly faster than the familiar order-$n^2$ method when $n$ is large: If $T(n)$ is the time required to perform multiplication of $n$-bit numbers, we have

$$T(2n) \le 3 T(n) + cn \tag{3}$$

for some constant $c$, since the right-hand side of $(2)$ uses just three multiplications plus some additions and shifts. Relation $(3)$ implies by induction that

$$T(2^k) \le c(3^k - 2^k), \qquad k \ge 1, \tag{4}$$

if we choose $c$ to be large enough so that this inequality is valid when $k = 1$; therefore we have

$$T(n) \le T\bigl(2^{\lceil \lg n \rceil}\bigr) \le c\bigl(3^{\lceil \lg n \rceil} - 2^{\lceil \lg n \rceil}\bigr) < 3c \cdot 3^{\lg n} = 3c n^{\lg 3}. \tag{5}$$

Relation $(5)$ shows that the running time for multiplication can be reduced from order $n^2$ to order $n^{\lg 3} \approx n^{1.585}$, so the recursive method is much faster than the traditional method when $n$ is large. Exercise 18 discusses an implementation of this approach.

(A similar but slightly more complicated method for doing multiplication with running time of order $n^{\lg 3}$ was apparently first suggested by A. Karatsuba in *Doklady Akad. Nauk SSSR* **145** (1962), 293–294 [English translation in *Soviet Physics–Doklady* **7** (1963), 595–596]. Curiously, this idea does not seem to have been discovered before 1962; none of the "calculating prodigies" who have become famous for their ability to multiply large numbers mentally have been reported to use any such method, although formula $(2)$ adapted to decimal notation would seem to lead to a reasonably easy way to multiply eight-digit numbers in one's head.)

The running time can be reduced still further, in the limit as $n$ approaches infinity, if we observe that the method just used is essentially the special case $r = 1$ of a more general method that yields

$$T\bigl((r + 1)n\bigr) \le (2r + 1) T(n) + cn \tag{6}$$

for any fixed $r$. This more general method can be obtained as follows: Let

$$u = (u_{(r+1)n-1} \dots u_1 u_0)_2 \qquad \text{and} \qquad v = (v_{(r+1)n-1} \dots v_1 v_0)_2$$

<!-- [Vol. 2 | Book Page 296 | PDF Page 308] -->

be broken into $r + 1$ pieces,

$$u = U_r 2^{rn} + \dots + U_1 2^n + U_0, \qquad v = V_r 2^{rn} + \dots + V_1 2^n + V_0, \tag{7}$$

where each $U_j$ and each $V_j$ is an $n$-bit number. Consider the polynomials

$$U(x) = U_r x^r + \dots + U_1 x + U_0, \qquad V(x) = V_r x^r + \dots + V_1 x + V_0, \tag{8}$$

and let

$$W(x) = U(x) V(x) = W_{2r} x^{2r} + \dots + W_1 x + W_0. \tag{9}$$

Since $u = U(2^n)$ and $v = V(2^n)$, we have $uv = W(2^n)$, so we can easily compute $uv$ if we know the coefficients of $W(x)$. The problem is to find a good way to compute the coefficients of $W(x)$ by using only $2r + 1$ multiplications of $n$-bit numbers plus some further operations that involve only an execution time proportional to $n$. This can be done by computing

$$U(0) V(0) = W(0), \quad U(1) V(1) = W(1), \quad \dots, \quad U(2r) V(2r) = W(2r). \tag{10}$$

The coefficients of a polynomial of degree $2r$ can be written as a linear combination of the values of that polynomial at $2r + 1$ distinct points; computing such a linear combination requires an execution time at most proportional to $n$. (Actually, the products $U(j) V(j)$ are not strictly products of $n$-bit numbers, but they are products of at most $(n + t)$-bit numbers, where $t$ is a fixed value depending on $r$. It is easy to design a multiplication routine for $(n + t)$-bit numbers that requires only $T(n) + c_1 n$ operations, where $T(n)$ is the number of operations needed for $n$-bit multiplications, since two products of $t$-bit by $n$-bit numbers can be done in $c_2 n$ operations when $t$ is fixed.) Therefore we obtain a method of multiplication satisfying $(6)$.

Relation $(6)$ implies that $T(n) \le c_3 n^{\log_{r+1}(2r+1)} < c_3 n^{1 + \log_{r+1} 2}$, if we argue as in the derivation of $(5)$, so we have now proved the following result:

**Theorem A.** *Given $\epsilon > 0$, there exists a multiplication algorithm such that the number of elementary operations $T(n)$ needed to multiply two $n$-bit numbers satisfies*

$$T(n) < c(\epsilon) n^{1+\epsilon}, \tag{11}$$

*for some constant $c(\epsilon)$ independent of $n$.* $\blacksquare$

This theorem is still not the result we are after. It is unsatisfactory for practical purposes because the method becomes quite complicated as $\epsilon \to 0$ (and therefore as $r \to \infty$), causing $c(\epsilon)$ to grow so rapidly that extremely huge values of $n$ are needed before we have any significant improvement over $(5)$. And it is unsatisfactory for theoretical purposes because it does not make use of the full power of the polynomial method on which it is based. We can obtain a better result if we let $r$ *vary* with $n$, choosing larger and larger values of $r$ as $n$ increases. This idea is due to A. L. Toom [*Doklady Akad. Nauk SSSR* **150** (1963), 496–498, English translation in *Soviet Mathematics* **4** (1963), 714–716], who used it to show that computer circuitry for the multiplication of $n$-bit numbers can be

<!-- [Vol. 2 | Book Page 297 | PDF Page 309] -->

constructed with a fairly small number of components as $n$ grows. S. A. Cook [*On the Minimum Computation Time of Functions* (Thesis, Harvard University, 1966), 51–77] showed later that Toom's method can be adapted to fast computer programs.

Before we discuss the Toom–Cook algorithm any further, let us study a small example of the transition from $U(x)$ and $V(x)$ to the coefficients of $W(x)$. This example will not demonstrate the efficiency of the method, since the numbers are too small, but it reveals some useful simplifications that we can make in the general case. Suppose that we want to multiply $u = 1234$ times $v = 2341$; in binary notation this is

$$u = (0100\;1101\;0010)_2 \quad \text{times} \quad v = (1001\;0010\;0101)_2. \tag{12}$$

Let $r = 2$; the polynomials $U(x)$ and $V(x)$ in $(8)$ are

$$U(x) = 4x^2 + 13x + 2, \qquad V(x) = 9x^2 + 2x + 5.$$

Hence we find, for $W(x) = U(x)V(x)$,

$$\begin{alignedat}{5}
U(0) &= 2, &\quad U(1) &= 19, &\quad U(2) &= 44, &\quad U(3) &= 77, &\quad U(4) &= 118; \\
V(0) &= 5, &\quad V(1) &= 16, &\quad V(2) &= 45, &\quad V(3) &= 92, &\quad V(4) &= 157; \\
W(0) &= 10, &\quad W(1) &= 304, &\quad W(2) &= 1980, &\quad W(3) &= 7084, &\quad W(4) &= 18526.
\end{alignedat} \tag{13}$$

Our job is to compute the five coefficients of $W(x)$ from the latter five values.

An attractive little algorithm can be used to compute the coefficients of a polynomial $W(x) = W_{m-1} x^{m-1} + \dots + W_1 x + W_0$ when the values $W(0), W(1), \dots, W(m - 1)$ are given. Let us first write

$$W(x) = a_{m-1} x^{\underline{m-1}} + a_{m-2} x^{\underline{m-2}} + \dots + a_1 x^{\underline{1}} + a_0, \tag{14}$$

where $x^{\underline{k}} = x(x - 1)\dots(x - k + 1)$, and where the coefficients $a_j$ are unknown. The falling factorial powers have the important property that

$$W(x + 1) - W(x) = (m - 1) a_{m-1} x^{\underline{m-2}} + (m - 2) a_{m-2} x^{\underline{m-3}} + \dots + a_1;$$

hence by induction we find that, for all $k \ge 0$,

$$\begin{aligned}
\frac{1}{k!} \left(W(x + k) - \binom{k}{1} W(x + k - 1) + \binom{k}{2} W(x + k - 2) - \dots + (-1)^k W(x)\right) \\
= \binom{m - 1}{k} a_{m-1} x^{\underline{m-1-k}} + \binom{m - 2}{k} a_{m-2} x^{\underline{m-2-k}} + \dots + \binom{k}{k} a_k.
\end{aligned} \tag{15}$$

Denoting the left-hand side of $(15)$ by $(1/k!)\,\Delta^k W(x)$, we see that

$$\frac{1}{k!}\,\Delta^k W(x) = \frac{1}{k} \left(\frac{1}{(k - 1)!}\,\Delta^{k-1} W(x + 1) - \frac{1}{(k - 1)!}\,\Delta^{k-1} W(x)\right)$$

<!-- [Vol. 2 | Book Page 298 | PDF Page 310] -->

and $(1/k!)\,\Delta^k W(0) = a_k$. So the coefficients $a_j$ can be evaluated using a very simple method, illustrated here for the polynomial $W(x)$ in $(13)$:

$$\begin{array}{rcrcrcrcr}
10 & & & & & & & & \\
& 294 & & & & & & & \\
304 & & 1382/2 = \phantom{1}691 & & & & & & \\
& 1676 & & 1023/3 = 341 & & & & & \\
1980 & & 3428/2 = 1714 & & 144/4 = 36 \\
& 5104 & & 1455/3 = 485 & & & & & \\
7084 & & 6338/2 = 3169 & & & & & & \\
& 11442 & & & & & & & \\
18526 & & & & & & & &
\end{array} \tag{16}$$

The leftmost column of this tableau is a listing of the given values of $W(0), W(1), \dots, W(4)$; the $k$th succeeding column is obtained by computing the difference between successive values of the preceding column and dividing by $k$. The coefficients $a_j$ appear at the top of the columns, so that $a_0 = 10$, $a_1 = 294$, $\dots$, $a_4 = 36$, and we have

$$\begin{aligned}
W(x) &= 36 x^{\underline{4}} + 341 x^{\underline{3}} + 691 x^{\underline{2}} + 294 x^{\underline{1}} + 10 \\
&= \bigl(\bigl((36(x - 3) + 341)(x - 2) + 691\bigr)(x - 1) + 294\bigr)x + 10.
\end{aligned} \tag{17}$$

In general, we can write

$$W(x) = \bigl(\dots\bigl((a_{m-1}(x - m + 2) + a_{m-2})(x - m + 3) + a_{m-3}\bigr)(x - m + 4) + \dots + a_1\bigr)x + a_0,$$

and this formula shows how the coefficients $W_{m-1}, \dots, W_1, W_0$ can be obtained from the $a$'s:

$$\begin{array}{r|r|r|r|r}
\hline
36 & 341 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
& -3 \cdot 36 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
\cline{1-2}
36 & 233 & 691 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
& -2 \cdot 36 & -2 \cdot 233 & \multicolumn{1}{r}{} & \multicolumn{1}{r}{} \\
\cline{1-3}
36 & 161 & 225 & 294 & \multicolumn{1}{r}{} \\
& -1 \cdot 36 & -1 \cdot 161 & -1 \cdot 225 & \multicolumn{1}{r}{} \\
\cline{1-4}
\multicolumn{1}{r}{36} & \multicolumn{1}{r}{125} & \multicolumn{1}{r}{64} & \multicolumn{1}{r|}{69} & 10
\end{array} \tag{18}$$

Here the numbers below the horizontal lines successively show the coefficients of the polynomials

$$\begin{aligned}
&a_{m-1}, \\
&a_{m-1}(x - m + 2) + a_{m-2}, \\
&\bigl(a_{m-1}(x - m + 2) + a_{m-2}\bigr)(x - m + 3) + a_{m-3}, \qquad \text{etc.}
\end{aligned}$$

From this tableau we have

$$W(x) = 36x^4 + 125x^3 + 64x^2 + 69x + 10, \tag{19}$$

so the answer to our original problem is $1234 \cdot 2341 = W(16) = 2888794$, where $W(16)$ is obtained by adding and shifting. A generalization of this method for obtaining coefficients is discussed in Section 4.6.4.

The basic Stirling number identity of Eq. 1.2.6–(45),

$$x^n = \left\{ \begin{matrix} n \\ n \end{matrix} \right\} x^{\underline{n}} + \dots + \left\{ \begin{matrix} n \\ 1 \end{matrix} \right\} x^{\underline{1}} + \left\{ \begin{matrix} n \\ 0 \end{matrix} \right\},$$

<!-- [Vol. 2 | Book Page 299 | PDF Page 311] -->

shows that if the coefficients of $W(x)$ are nonnegative, so are the numbers $a_j$, and in such a case *all of the intermediate results in the computation above are nonnegative.* This further simplifies the Toom–Cook multiplication algorithm, which we will now consider in detail. (Impatient readers should, however, skip to subsection C below.)

**Algorithm T** (*High-precision multiplication of binary numbers*). Given a positive integer $n$ and two nonnegative $n$-bit integers $u$ and $v$, this algorithm forms their $2n$-bit product, $w$. Four auxiliary stacks are used to hold the long numbers that are manipulated during the procedure:

$$\begin{aligned}
&\text{Stacks } U, V\text{:} && \text{Temporary storage of } U(j) \text{ and } V(j) \text{ in step T4.} \\
&\text{Stack } C\text{:} && \text{Numbers to be multiplied, and control codes.} \\
&\text{Stack } W\text{:} && \text{Storage of } W(j).
\end{aligned}$$

These stacks may contain either binary numbers or special control symbols called $\text{code-1}$, $\text{code-2}$, and $\text{code-3}$. The algorithm also constructs an auxiliary table of numbers $q_k$, $r_k$; this table is maintained in such a manner that it may be stored as a linear list, where a single pointer that traverses the list (moving back and forth) can be used to access the current table entry of interest.

(Stacks $C$ and $W$ are used to control the recursive mechanism of this multiplication algorithm in a reasonably straightforward manner that is a special case of general procedures discussed in Chapter 8.)
- **T1.** [Compute $q, r$ tables.] Set stacks $U$, $V$, $C$, and $W$ empty. Set

$$k \leftarrow 1, \qquad q_0 \leftarrow q_1 \leftarrow 16, \qquad r_0 \leftarrow r_1 \leftarrow 4, \qquad Q \leftarrow 4, \qquad R \leftarrow 2.$$

  Now if $q_{k-1} + q_k < n$, set

$$k \leftarrow k + 1, \qquad Q \leftarrow Q + R, \qquad R \leftarrow \lfloor \sqrt{Q} \rfloor, \qquad q_k \leftarrow 2^Q, \qquad r_k \leftarrow 2^R,$$

  and repeat this operation until $q_{k-1} + q_k \ge n$. (*Note:* The calculation of $R \leftarrow \lfloor \sqrt{Q} \rfloor$ does not require a square root to be taken, since we may simply set $R \leftarrow R + 1$ if $(R + 1)^2 \le Q$ and leave $R$ unchanged if $(R + 1)^2 > Q$; see exercise 2. In this step we build the sequences

$$\begin{array}{rcccccccc}
k = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & \dots \\
q_k = & 2^4 & 2^4 & 2^6 & 2^8 & 2^{10} & 2^{13} & 2^{16} & \dots \\
r_k = & 2^2 & 2^2 & 2^2 & 2^2 & 2^3 & 2^3 & 2^4 & \dots
\end{array}$$

  The multiplication of $70000$-bit numbers would cause this step to terminate with $k = 6$, since $70000 < 2^{13} + 2^{16}$.)
- **T2.** [Put $u, v$ on stack.] Put $\text{code-1}$ on stack $C$, then place $u$ and $v$ onto stack $C$ as numbers of exactly $q_{k-1} + q_k$ bits each.
- **T3.** [Check recursion level.] Decrease $k$ by $1$. If $k = 0$, the top of stack $C$ now contains two $32$-bit numbers, $u$ and $v$; remove them, set $w \leftarrow uv$ using a built-in routine for multiplying $32$-bit numbers, and go to step T10. If $k > 0$, set $r \leftarrow r_k$, $q \leftarrow q_k$, $p \leftarrow q_{k-1} + q_k$, and go on to step T4.

<!-- [Vol. 2 | Book Page 300 | PDF Page 312] -->

![Fig. 8. The Toom–Cook algorithm for high-precision multiplication.](../../assets/vol2/fig_04_08_toom_cook.png)

- **T4.** [Break into $r + 1$ parts.] Let the number at the top of stack $C$ be regarded as a list of $r + 1$ numbers with $q$ bits each, $(U_r \dots U_1 U_0)_{2^q}$. (The top of stack $C$ now contains an $(r + 1)q = (q_k + q_{k+1})$-bit number.) For $j = 0, 1, \dots, 2r$, compute the $p$-bit numbers

$$\bigl(\dots(U_r j + U_{r-1})j + \dots + U_1\bigr)j + U_0 = U(j)$$

  and successively put these values onto stack $U$. (The bottom of stack $U$ now contains $U(0)$, then comes $U(1)$, etc., with $U(2r)$ on top. We have

$$U(j) \le U(2r) < 2^q \bigl((2r)^r + (2r)^{r-1} + \dots + 1\bigr) < 2^{q+1}(2r)^r \le 2^p,$$

  by exercise 3.) Then remove $U_r \dots U_1 U_0$ from stack $C$.

  Now the top of stack $C$ contains another list of $r + 1$ $q$-bit numbers, $V_r \dots V_1 V_0$, and the $p$-bit numbers

$$\bigl(\dots(V_r j + V_{r-1})j + \dots + V_1\bigr)j + V_0 = V(j)$$

  should be put onto stack $V$ in the same way. After this has been done, remove $V_r \dots V_1 V_0$ from stack $C$.
- **T5.** [Recurse.] Successively put the following items onto stack $C$, at the same time emptying stacks $U$ and $V$:

$$\begin{aligned}
\text{code-2},\; V(2r),\; U(2r),\; &\text{code-3},\; V(2r - 1),\; U(2r - 1),\; \dots, \\
&\text{code-3},\; V(1),\; U(1),\; \text{code-3},\; V(0),\; U(0).
\end{aligned}$$

  Go back to step T3.
- **T6.** [Save one product.] (At this point the multiplication algorithm has set $w$ to one of the products $W(j) = U(j)V(j)$.) Put $w$ onto stack $W$. (This number $w$ contains $2(q_k + q_{k-1})$ bits.) Go back to step T3.
- **T7.** [Find $a$'s.] Set $r \leftarrow r_k$, $q \leftarrow q_k$, $p \leftarrow q_{k-1} + q_k$. (At this point stack $W$ contains a sequence of numbers ending with $W(0), W(1), \dots, W(2r)$ from bottom to top, where each $W(j)$ is a $2p$-bit number.)

<!-- [Vol. 2 | Book Page 301 | PDF Page 313] -->

  Now for $j = 1, 2, 3, \dots, 2r$, perform the following loop: For $t = 2r, 2r - 1, 2r - 2, \dots, j$, set $W(t) \leftarrow \bigl(W(t) - W(t - 1)\bigr)/j$. (Here $j$ must increase and $t$ must decrease. The quantity $\bigl(W(t) - W(t - 1)\bigr)/j$ will always be a nonnegative integer that fits in $2p$ bits; see $(16)$.)
- **T8.** [Find $W$'s.] For $j = 2r - 1, 2r - 2, \dots, 1$, perform the following loop: For $t = j, j + 1, \dots, 2r - 1$, set $W(t) \leftarrow W(t) - j W(t + 1)$. (Here $j$ must decrease and $t$ must increase. The result of this operation will again be a nonnegative $2p$-bit integer; see $(18)$.)
- **T9.** [Set answer.] Set $w$ to the $2(q_k + q_{k+1})$-bit integer

$$\bigl(\dots\bigl(W(2r) 2^q + W(2r - 1)\bigr) 2^q + \dots + W(1)\bigr) 2^q + W(0).$$

  Remove $W(2r), \dots, W(0)$ from stack $W$.
- **T10.** [Return.] Set $k \leftarrow k + 1$. Remove the top of stack $C$. If it is $\text{code-3}$, go to step T6. If it is $\text{code-2}$, put $w$ onto stack $W$ and go to step T7. And if it is $\text{code-1}$, terminate the algorithm ($w$ is the answer). $\blacksquare$

Let us now estimate the running time, $T(n)$, for Algorithm T, in terms of some things we shall call "cycles," that is, elementary machine operations. Step T1 takes $O(q_k)$ cycles, even if we represent the number $q_k$ internally as a long string of $q_k$ bits followed by some delimiter, since $q_k + q_{k-1} + \dots + q_0$ will be $O(q_k)$. Step T2 obviously takes $O(q_k)$ cycles.

Now let $t_k$ denote the amount of computation required to get from step T3 to step T10 for a particular value of $k$ (after $k$ has been decreased at the beginning of step T3). Step T3 requires $O(q)$ cycles at most. Step T4 involves $r$ multiplications of $p$-bit numbers by $(\lg 2r)$-bit numbers, and $r$ additions of $p$-bit numbers, all repeated $4r + 2$ times. Thus we need a total of $O(r^2 q \log r)$ cycles. Step T5 requires moving $4r + 2$ $p$-bit numbers, so it involves $O(rq)$ cycles. Step T6 requires $O(q)$ cycles, and it is done $2r + 1$ times per iteration. The recursion involved when the algorithm essentially invokes itself (by returning to step T3) requires $t_{k-1}$ cycles, $2r + 1$ times. Step T7 requires $O(r^2)$ subtractions of $p$-bit numbers and divisions of $2p$-bit by $(\lg 2r)$-bit numbers, so it requires $O(r^2 q \log r)$ cycles. Similarly, step T8 requires $O(r^2 q \log r)$ cycles. Step T9 involves $O(rq)$ cycles, and T10 takes hardly any time at all.

Summing up, we have $T(n) = O(q_k) + O(q_k) + t_{k-1}$, where (if $q = q_k$ and $r = r_k$) the main contribution to the running time satisfies

$$\begin{aligned}
t_k &= O(q) + O(r^2 q \log r) + O(rq) + (2r + 1)O(q) + O(r^2 q \log r) \\
&\qquad\qquad\qquad\qquad\qquad\quad + O(r^2 q \log r) + O(rq) + O(q) + (2r + 1) t_{k-1} \\
&= O(r^2 q \log r) + (2r + 1) t_{k-1}.
\end{aligned}$$

Thus there is a constant $c$ such that

$$t_k \le c r_k^2 q_k \lg r_k + (2r_k + 1) t_{k-1}.$$

To complete the estimation of $t_k$ we can prove by brute force that

$$t_k \le C q_{k+1} 2^{2.5\sqrt{\lg q_{k+1}}} \tag{20}$$

<!-- [Vol. 2 | Book Page 302 | PDF Page 314] -->

for some constant $C$. Let us choose $C > 20c$, and let us also take $C$ large enough so that $(20)$ is valid for $k \le k_0$, where $k_0$ will be specified below. Then when $k > k_0$, let $Q_k = \lg q_k$, $R_k = \lg r_k$; we have by induction

$$t_k \le c q_k r_k^2 \lg r_k + (2r_k + 1) C q_k 2^{2.5\sqrt{Q_k}} = C q_{k+1} 2^{2.5\sqrt{\lg q_{k+1}}} (\eta_1 + \eta_2),$$

where

$$\begin{aligned}
\eta_1 &= \frac{c}{C} R_k 2^{R_k - 2.5\sqrt{Q_{k+1}}} < \frac{1}{20} R_k 2^{-R_k} < 0.05, \\[4pt]
\eta_2 &= \left(2 + \frac{1}{r_k}\right) 2^{2.5(\sqrt{Q_k} - \sqrt{Q_{k+1}})} \to 2^{-1/4} < 0.85,
\end{aligned}$$

since

$$\sqrt{Q_{k+1}} - \sqrt{Q_k} = \sqrt{Q_k + \lfloor \sqrt{Q_k} \rfloor} - \sqrt{Q_k} \to \tfrac{1}{2}$$

as $k \to \infty$. It follows that we can find $k_0$ such that $\eta_2 < 0.95$ for all $k > k_0$, and this completes the proof of $(20)$ by induction.

Finally, therefore, we are ready to estimate $T(n)$. Since $n > q_{k-1} + q_{k-2}$, we have $q_{k-1} < n$; hence

$$r_{k-1} = 2^{\lfloor \sqrt{\lg q_{k-1}} \rfloor} < 2^{\sqrt{\lg n}}, \qquad \text{and} \qquad q_k = r_{k-1} q_{k-1} < n 2^{\sqrt{\lg n}}.$$

Thus

$$t_{k-1} \le C q_k 2^{2.5\sqrt{\lg q_k}} < C n 2^{\sqrt{\lg n} + 2.5(\sqrt{\lg n} + 1)},$$

and, since $T(n) = O(q_k) + t_{k-1}$, we have derived the following theorem:

**Theorem B.** *There is a constant $c_0$ such that the execution time of Algorithm T is less than $c_0 n 2^{3.5\sqrt{\lg n}}$ cycles.* $\blacksquare$

Since $n 2^{3.5\sqrt{\lg n}} = n^{1 + 3.5/\sqrt{\lg n}}$, this result is noticeably stronger than Theorem A. By adding a few complications to the algorithm, pushing the ideas to their apparent limits (see exercise 5), we can improve the estimated execution time to

$$T(n) = O\bigl(n 2^{\sqrt{2\lg n}} \log n\bigr). \tag{21}$$

#### \*B. A modular method

There is another way to multiply large numbers very rapidly, based on the ideas of modular arithmetic as presented in Section 4.3.2. It is very hard to believe at first that this method can be of advantage, since a multiplication algorithm based on modular arithmetic must include the choice of moduli and the conversion of numbers into and out of modular representation, besides the actual multiplication operation itself. In spite of these formidable difficulties, A. Schönhage discovered that all of these operations can be carried out quite rapidly.

In order to understand the essential mechanism of Schönhage's method, we shall look at a special case. Consider the sequence defined by the rules

$$q_0 = 1, \qquad q_{k+1} = 3q_k - 1, \tag{22}$$

so that $q_k = 3^k - 3^{k-1} - \dots - 1 = \frac{1}{2}(3^k + 1)$. We will study a procedure that multiplies $p_k$-bit numbers, where $p_k = (18q_k + 8)$, in terms of a method

<!-- [Vol. 2 | Book Page 303 | PDF Page 315] -->

for multiplying $p_{k-1}$-bit numbers. Thus, if we know how to multiply numbers having $p_0 = 26$ bits, the procedure to be described will show us how to multiply numbers of $p_1 = 44$ bits, then $98$ bits, then $260$ bits, etc., eventually increasing the number of bits by almost a factor of $3$ at each step.

When multiplying $p_k$-bit numbers, the idea is to use the six moduli

$$\begin{aligned}
m_1 &= 2^{6q_k - 1} - 1, &\quad m_2 &= 2^{6q_k + 1} - 1, &\quad m_3 &= 2^{6q_k + 2} - 1, \\
m_4 &= 2^{6q_k + 3} - 1, &\quad m_5 &= 2^{6q_k + 5} - 1, &\quad m_6 &= 2^{6q_k + 7} - 1.
\end{aligned} \tag{23}$$

These moduli are relatively prime, by Eq. 4.3.2–(19), since the exponents

$$6q_k - 1, \quad 6q_k + 1, \quad 6q_k + 2, \quad 6q_k + 3, \quad 6q_k + 5, \quad 6q_k + 7 \tag{24}$$

are always relatively prime (see exercise 6). The six moduli in $(23)$ are capable of representing numbers up to $m = m_1 m_2 m_3 m_4 m_5 m_6 > 2^{36q_k + 16} = 2^{2p_k}$, so there is no chance of overflow in the multiplication of $p_k$-bit numbers $u$ and $v$. Thus we can use the following method, when $k > 0$:
- a) Compute $u_1 = u \bmod m_1$, $\dots$, $u_6 = u \bmod m_6$; and $v_1 = v \bmod m_1$, $\dots$, $v_6 = v \bmod m_6$.
- b) Multiply $u_1$ by $v_1$, $u_2$ by $v_2$, $\dots$, $u_6$ by $v_6$. These are numbers of at most $6q_k + 7 = 18q_{k-1} + 1 < p_{k-1}$ bits, so the multiplications can be performed by using the assumed $p_{k-1}$-bit multiplication procedure.
- c) Compute $w_1 = u_1 v_1 \bmod m_1$, $w_2 = u_2 v_2 \bmod m_2$, $\dots$, $w_6 = u_6 v_6 \bmod m_6$.
- d) Compute $w$ such that $0 \le w < m$, $w \bmod m_1 = w_1$, $\dots$, $w \bmod m_6 = w_6$.

Let $t_k$ be the amount of time needed for this process. It is not hard to see that operation (a) takes $O(p_k)$ cycles, since the determination of $u \bmod (2^e - 1)$ is quite simple (like "casting out nines"), as shown in Section 4.3.2. Similarly, operation (c) takes $O(p_k)$ cycles. Operation (b) requires essentially $6 t_{k-1}$ cycles. This leaves us with operation (d), which seems to be quite a difficult computation; but Schönhage has found an ingenious way to perform step (d) in $O(p_k \log p_k)$ cycles, and this is the crux of the method. As a consequence, we have

$$t_k = 6 t_{k-1} + O(p_k \log p_k).$$

Since $p_k = 3^{k+2} + 17$, we can show that the time for $n$-bit multiplication is

$$T(n) = O(n^{\log_3 6}) = O(n^{1.63}). \tag{25}$$

(See exercise 7.)

Although the modular method is more complicated than the $O(n^{\lg 3})$ procedure discussed at the beginning of this section, Eq. $(25)$ shows that it does, in fact, lead to an execution time substantially better than $O(n^2)$ for the multiplication of $n$-bit numbers. Thus we have seen how to improve on the classical method by using either of two completely different approaches.

Let us now analyze operation (d) above. Assume that we are given a set of positive integers $e_1 < e_2 < \dots < e_r$, relatively prime in pairs; let

$$m_1 = 2^{e_1} - 1, \qquad m_2 = 2^{e_2} - 1, \qquad \dots, \qquad m_r = 2^{e_r} - 1. \tag{26}$$

<!-- [Vol. 2 | Book Page 304 | PDF Page 316] -->

We are also given numbers $w_1, \dots, w_r$ such that $0 \le w_j \le m_j$. Our job is to determine the binary representation of the number $w$ that satisfies the conditions

$$\begin{gather}
0 \le w < m_1 m_2 \dots m_r, \\
w \equiv w_1 \pmod{m_1}, \qquad \dots, \qquad w \equiv w_r \pmod{m_r}.
\end{gather} \tag{27}$$

The method is based on $(24)$ and $(25)$ of Section 4.3.2. First we compute

$$w'_j = \bigl(\dots\bigl((w_j - w'_1)\,c_{1j} - w'_2\bigr)\,c_{2j} - \dots - w'_{j-1}\bigr)\,c_{(j-1)j} \bmod m_j, \tag{28}$$

for $j = 2, \dots, r$, where $w'_1 = w_1 \bmod m_1$; then we compute

$$w = \bigl(\dots(w'_r m_{r-1} + w'_{r-1}) m_{r-2} + \dots + w'_2\bigr) m_1 + w'_1. \tag{29}$$

Here $c_{ij}$ is a number such that $c_{ij} m_i \equiv 1 \pmod{m_j}$; these numbers $c_{ij}$ are not given, they must be determined from the $e_j$'s.

The calculation of $(28)$ for all $j$ involves $\binom{r}{2}$ additions modulo $m_j$, each of which takes $O(e_r)$ cycles, plus $\binom{r}{2}$ multiplications by $c_{ij}$, modulo $m_j$. The calculation of $w$ by formula $(29)$ involves $r$ additions and $r$ multiplications by $m_j$; it is easy to multiply by $m_j$, since this is just adding, shifting, and subtracting, so it is clear that the evaluation of Eq. $(29)$ takes $O(r^2 e_r)$ cycles. We will soon see that each of the multiplications by $c_{ij}$, modulo $m_j$, requires only $O(e_r \log e_r)$ cycles, and therefore *it is possible to complete the entire job of conversion in $O(r^2 e_r \log e_r)$ cycles.*

These observations leave us with the following problem to solve: Given positive integers $e$ and $f$ with $e < f$, and a nonnegative integer $u < 2^f$, compute the value of $(cu) \bmod (2^f - 1)$, where $c$ is the number such that $(2^e - 1)c \equiv 1 \pmod{2^f - 1}$; this entire computation must be done in $O(f \log f)$ cycles. The result of exercise 4.3.2–6 gives a formula for $c$ that suggests a suitable procedure. First we find the least positive integer $b$ such that

$$be \equiv 1 \pmod{f}. \tag{30}$$

Euclid's algorithm will discover $b$ in $O\bigl((\log f)^3\bigr)$ cycles, since it requires $O(\log f)$ iterations when applied to $e$ and $f$, and each iteration requires $O\bigl((\log f)^2\bigr)$ cycles. Alternatively, we could be very sloppy here without violating the total time constraint, by simply trying $b = 1, 2, \text{etc.}$, until $(30)$ is satisfied; such a process would take $O(f \log f)$ cycles in all. Once $b$ has been found, exercise 4.3.2–6 tells us that

$$c = c[b] = \left(\sum_{0 \le j < b} 2^{je}\right) \bmod (2^f - 1). \tag{31}$$

A brute-force multiplication of $(cu) \bmod (2^f - 1)$ would not be good enough to solve the problem, since we do not know how to multiply general $f$-bit numbers in $O(f \log f)$ cycles. But the special form of $c$ provides a clue: The binary representation of $c$ is composed of bits in a regular pattern, and Eq. $(31)$ shows that the number $c[2b]$ can be obtained in a simple way from $c[b]$. This suggests

<!-- [Vol. 2 | Book Page 305 | PDF Page 317] -->

that we can rapidly multiply a number $u$ by $c[b]$ if we build $c[b]u$ up in $\lg b$ steps in a suitably clever manner, such as the following: Suppose $b$ is

$$b = (b_s \dots b_2 b_1 b_0)_2$$

in binary notation; we can calculate four sequences $a_k$, $d_k$, $u_k$, $v_k$ defined by

$$\begin{aligned}
a_0 &= e, &\qquad a_k &= 2 a_{k-1} \bmod f; \\
d_0 &= b_0 e, &\qquad d_k &= (d_{k-1} + b_k a_k) \bmod f; \\
u_0 &= u, &\qquad u_k &= (u_{k-1} + 2^{a_{k-1}} u_{k-1}) \bmod (2^f - 1); \\
v_0 &= b_0 u, &\qquad v_k &= (v_{k-1} + b_k 2^{d_{k-1}} u_k) \bmod (2^f - 1).
\end{aligned} \tag{32}$$

It is easy to prove by induction on $k$ that

$$\begin{aligned}
a_k &= (2^k e) \bmod f; &\qquad u_k &= (c[2^k] u) \bmod (2^f - 1); \\
d_k &= \bigl((b_k \dots b_1 b_0)_2\, e\bigr) \bmod f; &\qquad v_k &= \bigl(c[(b_k \dots b_1 b_0)_2] u\bigr) \bmod (2^f - 1).
\end{aligned} \tag{33}$$

Hence the desired result, $(c[b]u) \bmod (2^f - 1)$, is $v_s$. The calculation of $a_k$, $d_k$, $u_k$, and $v_k$ from $a_{k-1}$, $d_{k-1}$, $u_{k-1}$, $v_{k-1}$ takes $O(\log f) + O(\log f) + O(f) + O(f) = O(f)$ cycles; consequently the entire calculation can be done in $s\,O(f) = O(f \log f)$ cycles as desired.

The reader will find it instructive to study the ingenious method represented by $(32)$ and $(33)$ very carefully. Similar techniques are discussed in Section 4.6.3.

Schönhage's paper [*Computing* **1** (1966), 182–196] shows that these ideas can be extended to the multiplication of $n$-bit numbers using $r \approx 2^{\sqrt{2\lg n}}$ moduli, obtaining a method analogous to Algorithm T. We shall not dwell on the details here, since Algorithm T is always superior; in fact, an even better method is next on our agenda.

#### C. Discrete Fourier transforms

The critical problem in high-precision multiplication is the determination of "convolution products" such as

$$u_r v_0 + u_{r-1} v_1 + \dots + u_0 v_r, \tag{34}$$

and there is an intimate relation between convolutions and an important mathematical concept called "Fourier transformation." If $\omega = \exp(2\pi i/K)$ is a $K$th root of unity, the one-dimensional Fourier transform of the sequence of complex numbers $(u_0, u_1, \dots, u_{K-1})$ is defined to be the sequence $(\hat{u}_0, \hat{u}_1, \dots, \hat{u}_{K-1})$, where

$$\hat{u}_s = \sum_{0 \le t < K} \omega^{st} u_t, \qquad 0 \le s < K. \tag{35}$$

Letting $(\hat{v}_0, \hat{v}_1, \dots, \hat{v}_{K-1})$ be defined in the same way, as the Fourier transform of $(v_0, v_1, \dots, v_{K-1})$, it is not difficult to see that $(\hat{u}_0 \hat{v}_0, \hat{u}_1 \hat{v}_1, \dots, \hat{u}_{K-1} \hat{v}_{K-1})$ is the transform of $(w_0, w_1, \dots, w_{K-1})$, where

$$\begin{aligned}
w_r &= u_r v_0 + u_{r-1} v_1 + \dots + u_0 v_r + u_{K-1} v_{r+1} + \dots + u_{r+1} v_{K-1} \\
&= \sum_{i + j \equiv r \pmod K} u_i v_j.
\end{aligned} \tag{36}$$

<!-- [Vol. 2 | Book Page 306 | PDF Page 318] -->

When $K \ge 2n - 1$ and $u_n = u_{n+1} = \dots = u_{K-1} = v_n = v_{n+1} = \dots = v_{K-1} = 0$, the $w$'s are just what we need for multiplication, since the terms $u_{K-1} v_{r+1} + \dots + u_{r+1} v_{K-1}$ vanish when $0 \le r \le 2n - 2$. In other words, *the transform of a convolution product is the ordinary product of the transforms.* This idea is actually a special case of Toom's use of polynomials (see $(10)$), with $x$ replaced by roots of unity.

If $K$ is a power of $2$, the discrete Fourier transform $(35)$ can be obtained quite rapidly when the computations are arranged in a certain way, and so can the inverse transform (determining the $w$'s from the $\hat{w}$'s). This property of Fourier transforms was exploited by V. Strassen in 1968, who discovered how to multiply large numbers faster than was possible under all previously known schemes. He and A. Schönhage later refined the method and published improved procedures in *Computing* **7** (1971), 281–292. Similar ideas, but with all-integer methods, had been worked out independently by J. M. Pollard [*Math. Comp.* **25** (1971), 365–374]. In order to understand their approach to the problem, let us first take a look at the mechanism of fast Fourier transforms.

Given a sequence of $K = 2^k$ complex numbers $(u_0, \dots, u_{K-1})$, and given the complex number

$$\omega = \exp(2\pi i/K), \tag{37}$$

the sequence $(\hat{u}_0, \dots, \hat{u}_{K-1})$ defined in $(35)$ can be calculated rapidly by carrying out the following scheme. (In these formulas the parameters $s_j$ and $t_j$ are either $0$ or $1$, so that each "pass" represents $2^k$ elementary computations.)

$$\begin{aligned}
&\textbf{Pass 0.} \;\; \text{Let } A^{[0]}(t_{k-1}, \dots, t_0) = u_t, \text{ where } t = (t_{k-1} \dots t_0)_2. \\
&\textbf{Pass 1.} \;\; \text{Set } A^{[1]}(s_{k-1}, t_{k-2}, \dots, t_0) \leftarrow \\
&\qquad\qquad\qquad\qquad A^{[0]}(0, t_{k-2}, \dots, t_0) + \omega^{2^{k-1} s_{k-1}} A^{[0]}(1, t_{k-2}, \dots, t_0). \\
&\textbf{Pass 2.} \;\; \text{Set } A^{[2]}(s_{k-1}, s_{k-2}, t_{k-3}, \dots, t_0) \leftarrow \\
&\qquad\qquad A^{[1]}(s_{k-1}, 0, t_{k-3}, \dots, t_0) + \omega^{2^{k-2}(s_{k-2} s_{k-1})_2} A^{[1]}(s_{k-1}, 1, t_{k-3}, \dots, t_0). \\
&\qquad\dots \\
&\textbf{Pass } \boldsymbol{k}\textbf{.} \;\; \text{Set } A^{[k]}(s_{k-1}, \dots, s_1, s_0) \leftarrow \\
&\qquad\qquad\qquad A^{[k-1]}(s_{k-1}, \dots, s_1, 0) + \omega^{(s_0 s_1 \dots s_{k-1})_2} A^{[k-1]}(s_{k-1}, \dots, s_1, 1).
\end{aligned}$$

It is fairly easy to prove by induction that we have

$$A^{[j]}(s_{k-1}, \dots, s_{k-j}, t_{k-j-1}, \dots, t_0) = \sum_{0 \le t_{k-1}, \dots, t_{k-j} \le 1} \omega^{2^{k-j}(s_{k-j} \dots s_{k-1})_2 (t_{k-1} \dots t_{k-j})_2} u_t, \tag{38}$$

where $t = (t_{k-1} \dots t_1 t_0)_2$, so that

$$A^{[k]}(s_{k-1}, \dots, s_1, s_0) = \hat{u}_s, \qquad \text{where } s = (s_0 s_1 \dots s_{k-1})_2. \tag{39}$$

(It is important to notice that the binary digits of $s$ are reversed in the final result $(39)$. Section 4.6.4 contains further discussion of transforms such as this.)

<!-- [Vol. 2 | Book Page 307 | PDF Page 319] -->

To get the inverse Fourier transform $(u_0, \dots, u_{K-1})$ from the values of $(\hat{u}_0, \dots, \hat{u}_{K-1})$, notice that the "double transform" is

$$\begin{aligned}
\hat{\hat{u}}_r = \sum_{0 \le s < K} \omega^{rs} \hat{u}_s &= \sum_{0 \le s, t < K} \omega^{rs} \omega^{st} u_t \\
&= \sum_{0 \le t < K} u_t \left(\sum_{0 \le s < K} \omega^{s(t+r)}\right) = K u_{(-r) \bmod K},
\end{aligned} \tag{40}$$

since the geometric series $\sum_{0 \le s < K} \omega^{sj}$ sums to zero unless $j$ is a multiple of $K$. Therefore the inverse transform can be computed in the same way as the transform itself, except that the final results must be divided by $K$ and shuffled slightly.

Returning to the problem of integer multiplication, suppose we wish to compute the product of two $n$-bit integers $u$ and $v$. As in Algorithm T we shall work with groups of bits; let

$$2n \le 2^k l < 4n, \qquad K = 2^k, \qquad L = 2^l, \tag{41}$$

and write

$$u = (U_{K-1} \dots U_1 U_0)_L, \qquad v = (V_{K-1} \dots V_1 V_0)_L, \tag{42}$$

regarding $u$ and $v$ as $K$-place numbers in radix $L$ so that each digit $U_j$ or $V_j$ is an $l$-bit integer. Actually the leading digits $U_j$ and $V_j$ are zero for all $j \ge K/2$, because $2^{k-1} l \ge n$. We will select appropriate values for $k$ and $l$ later; at the moment our goal is to see what happens in general, so that we can choose $k$ and $l$ intelligently when all the facts are before us.

The next step of the multiplication procedure is to compute the Fourier transforms $(\hat{u}_0, \dots, \hat{u}_{K-1})$ and $(\hat{v}_0, \dots, \hat{v}_{K-1})$ of the sequences $(u_0, \dots, u_{K-1})$ and $(v_0, \dots, v_{K-1})$, where we define

$$u_t = U_t / 2^{k+l}, \qquad v_t = V_t / 2^{k+l}. \tag{43}$$

This scaling is done for convenience so that each $u_t$ and $v_t$ is less than $2^{-k}$, ensuring that the absolute values $|\hat{u}_s|$ and $|\hat{v}_s|$ will be less than $1$ for all $s$.

An obvious problem arises here, since the complex number $\omega$ can't be represented exactly in binary notation. How are we going to compute a reliable Fourier transform? By a stroke of good luck, it turns out that everything will work properly if we do the calculations with only a modest amount of precision. For the moment let us bypass this question and assume that infinite-precision calculations are being performed; we shall analyze later how much accuracy is actually needed.

Once the $\hat{u}_s$ and $\hat{v}_s$ have been found, we let $\hat{w}_s = \hat{u}_s \hat{v}_s$ for $0 \le s < K$ and determine the inverse Fourier transform $(w_0, \dots, w_{K-1})$. As explained above, we now have

$$w_r = \sum_{i+j=r} u_i v_j = \sum_{i+j=r} U_i V_j / 2^{2k+2l},$$

<!-- [Vol. 2 | Book Page 308 | PDF Page 320] -->

**Table 1**
MULTIPLICATION VIA DISCRETE FOURIER TRANSFORMATION

| $s$ | $2^7 \hat{u}_s$ | $2^7 \hat{v}_s$ | $2^{14} \hat{w}_s$ | $2^{14} \hat{\hat{w}}_s$ | $2^{14} w_s = W_s$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| $0$ | $19$ | $16$ | $304$ | $80$ | $10$ |
| $1$ | $2 + 4i + 13\omega$ | $5 + 9i + 2\omega$ | $-26 + 64i + 69\omega - 125\bar{\omega}$ | $0$ | $69$ |
| $2$ | $-2 + 13i$ | $-4 + 2i$ | $-18 - 56i$ | $0$ | $64$ |
| $3$ | $2 - 4i - 13\bar{\omega}$ | $5 - 9i - 2\bar{\omega}$ | $-26 - 64i + 125\omega - 69\bar{\omega}$ | $0$ | $125$ |
| $4$ | $-7$ | $12$ | $-84$ | $288$ | $36$ |
| $5$ | $2 + 4i - 13\omega$ | $5 + 9i - 2\omega$ | $-26 + 64i - 69\omega + 125\bar{\omega}$ | $1000$ | $0$ |
| $6$ | $-2 - 13i$ | $-4 - 2i$ | $-18 + 56i$ | $512$ | $0$ |
| $7$ | $2 - 4i + 13\bar{\omega}$ | $5 - 9i + 2\bar{\omega}$ | $-26 - 64i - 125\omega + 69\bar{\omega}$ | $552$ | $0$ |

so the integers $W_r = 2^{2k+2l} w_r$ are the coefficients in the desired product

$$u \cdot v = W_{K-2} L^{K-2} + \dots + W_1 L + W_0. \tag{44}$$

Since $0 \le W_r < (r + 1)L^2 < KL^2$, each $W_r$ has at most $k + 2l$ bits, so it will not be difficult to compute the binary representation when the $W$'s are known unless $k$ is large compared to $l$.

For example, suppose we want to multiply $u = 1234$ times $v = 2341$ when the parameters are $k = 3$ and $l = 4$. The computation of $(\hat{u}_0, \dots, \hat{u}_7)$ from $u$ proceeds as follows (see $(12)$):

$$\begin{array}{rcccccccc}
(r, s, t) = & (0, 0, 0) & (0, 0, 1) & (0, 1, 0) & (0, 1, 1) & (1, 0, 0) & (1, 0, 1) & (1, 1, 0) & (1, 1, 1) \\
2^7 A^{[0]}(r, s, t) = & 2 & 13 & 4 & 0 & 0 & 0 & 0 & 0 \\
2^7 A^{[1]}(r, s, t) = & 2 & 13 & 4 & 0 & 2 & 13 & 4 & 0 \\
2^7 A^{[2]}(r, s, t) = & 6 & 13 & -2 & 13 & 2 + 4i & 13 & 2 - 4i & 13 \\
2^7 A^{[3]}(r, s, t) = & 19 & -7 & -2 + 13i & -2 - 13i & \alpha + \beta & \alpha - \beta & \bar{\alpha} - \bar{\beta} & \bar{\alpha} + \bar{\beta}
\end{array}$$

Here $\alpha = 2 + 4i$, $\beta = 13\omega$, and $\omega = (1 + i)/\sqrt{2}$; this gives us the column headed $\hat{u}_s$ in Table 1. The $\hat{v}_s$ column is obtained from $v$ in the same way; then we multiply $\hat{u}_s$ by $\hat{v}_s$ to get $\hat{w}_s$. Transforming again gives us $w_s$ and $W_s$, using relation $(40)$. Once again we obtain the convolution products in $(19)$, this time using complex numbers instead of sticking to an all-integer method.

Let us try to estimate how much time this method takes on large numbers, if $m$-bit fixed point arithmetic is used in calculating the Fourier transforms. Exercise 10 shows that all of the quantities $A^{[j]}$ during all the passes of the transform calculations will be less than $1$ in magnitude because of the scaling $(43)$, hence it suffices to deal with $m$-bit fractions $(.a_{-1} \dots a_{-m})_2$ for the real and imaginary parts of all the intermediate quantities. Simplifications are possible because the inputs $u_t$ and $v_t$ are real-valued; only $K$ real values instead of $2K$ need to be carried in each step (see exercise 4.6.4–14). We will ignore such refinements in order to keep complications to a minimum.

The first job is to compute $\omega$ and its powers. For simplicity we shall make a table of the values $\omega^0, \dots, \omega^{K-1}$. Let

$$\omega_r = \exp(2\pi i / 2^r), \tag{45}$$

<!-- [Vol. 2 | Book Page 309 | PDF Page 321] -->

so that $\omega_1 = -1$, $\omega_2 = i$, $\omega_3 = (1 + i)/\sqrt{2}$, $\dots$, $\omega_k = \omega$. If $\omega_r = x_r + i y_r$, we have $\omega_{r+1} = x_{r+1} + i y_{r+1}$ where

$$x_{r+1} = \sqrt{\frac{1 + x_r}{2}}, \qquad y_{r+1} = \frac{y_r}{2 x_{r+1}}. \tag{46}$$

[See S. R. Tate, *IEEE Transactions* **SP-43** (1995), 1709–1711.] The calculation of $\omega_1, \omega_2, \dots, \omega_k$ takes negligible time compared with the other computations we need, so we can use any straightforward algorithm for square roots. Once the $\omega_r$ have been calculated we can compute all of the powers $\omega^j$ by noting that

$$\omega^j = \omega_1^{j_{k-1}} \dots \omega_{k-1}^{j_1} \omega_k^{j_0} \qquad \text{if } j = (j_{k-1} \dots j_1 j_0)_2. \tag{47}$$

This method of calculation keeps errors from propagating, since each $\omega^j$ is a product of at most $k$ of the $\omega_r$'s. The total time to calculate all the $\omega^j$ is $O(KM)$, where $M$ is the time to do an $m$-bit complex multiplication, because only one multiplication is needed to obtain each $\omega^j$ from a previously computed value. The subsequent steps will require more than $O(KM)$ cycles, so the powers of $\omega$ have been computed at negligible cost.

Each of the three Fourier transformations comprises $k$ passes, each of which involves $K$ operations of the form $a \leftarrow b + \omega^j c$, so the total time to calculate the Fourier transforms is

$$O(kKM) = O(Mnk/l).$$

Finally, the work involved in computing the binary digits of $u \cdot v$ using $(44)$ is $O\bigl(K(k + l)\bigr) = O(n + nk/l)$. Summing over all operations, we find that the total time to multiply $n$-bit numbers $u$ and $v$ will be $O(n) + O(Mnk/l)$.

Now let's see how large the intermediate precision $m$ needs to be, so that we know how large $M$ needs to be. For simplicity we shall be content with safe estimates of the accuracy, instead of finding the best possible bounds. It will be convenient to compute all the $\omega^j$ in such a way that our approximations $(\omega^j)'$ will satisfy $|(\omega^j)'| \le 1$; this condition is easy to guarantee if we truncate towards zero instead of rounding, because $x_{r+1}^2 + y_{r+1}^2 = (1 + x_r^2 + y_r^2 + 2x_r)/(2 + 2x_r)$ in $(46)$. The operations we need to perform with $m$-bit fixed point complex arithmetic are all obtained by replacing an exact computation of the form $a \leftarrow b + \omega^j c$ by the approximate computation

$$a' \leftarrow \operatorname{truncate}\bigl(b' + (\omega^j)' c'\bigr), \tag{48}$$

where $b'$, $(\omega^j)'$, and $c'$ are previously computed approximations; all of these complex numbers and their approximations are bounded by $1$ in absolute value. If $|b' - b| \le \delta_1$, $|(\omega^j)' - \omega^j| \le \delta_2$, and $|c' - c| \le \delta_3$, it is not difficult to see that we will have $|a' - a| < \delta + \delta_1 + \delta_2 + \delta_3$, where

$$\delta = |2^{-m} + 2^{-m} i| = 2^{1/2 - m}, \tag{49}$$

because we have $\bigl|(\omega^j)' c' - \omega^j c\bigr| = \bigl|\bigl((\omega^j)' - \omega^j\bigr) c' + \omega^j (c' - c)\bigr| \le \delta_2 + \delta_3$, and $\delta$ exceeds the maximum truncation error. The approximations $(\omega^j)'$ are obtained by starting with approximations $\omega'_r$ to the numbers defined in $(46)$, and we may

<!-- [Vol. 2 | Book Page 310 | PDF Page 322] -->
assume that $(46)$ is performed with sufficient precision to make $|\omega'_r - \omega_r| < \delta$. Then $(47)$ implies that $\bigl|(\omega^j)' - \omega^j\bigr| < (2k - 1)\delta$ for all $j$, because the error is due to at most $k$ approximations and $k - 1$ truncations.

If we have errors of at most $\epsilon$ before any pass of the fast Fourier transform, the operations of that pass therefore have the form $(48)$ where $\delta_1 = \delta_3 = \epsilon$ and $\delta_2 = (2k - 1)\delta$; the errors after the pass will then be at most $2\epsilon + 2k\delta$. There is no error in Pass 0, so we find by induction on $j$ that the maximum error after Pass $j$ is bounded by $(2^j - 1) \cdot 2k\delta$, and the computed values of $\hat{u}_s$ will satisfy $\bigl|(\hat{u}_s)' - \hat{u}_s\bigr| < (2^k - 1) \cdot 2k\delta$. A similar formula will hold for $(\hat{v}_s)'$; and we will have

$$\bigl|(\hat{w}_s)' - \hat{w}_s\bigr| < 2(2^k - 1) \cdot 2k\delta + \delta < (4k 2^k - 2k)\delta.$$

During the inverse transformation there is an additional accumulation of errors, but the division by $K = 2^k$ ameliorates most of this; by the same argument we find that the computed values $w'_r$ will satisfy

$$\bigl|(\hat{\hat{w}}_r)' - \hat{\hat{w}}_r\bigr| < 2^k (4k 2^k - 2k)\delta + (2^k - 1) 2k\delta; \qquad |w'_r - w_r| < 4k 2^k \delta.$$

We need enough precision to make $2^{2k+2l} w'_r$ round to the correct integer $W_r$, hence we need

$$2^{2k + 2l + 2 + \lg k + k + 1/2 - m} \le \frac{1}{2}; \tag{50}$$

that is, $m \ge 3k + 2l + \lg k + 7/2$. This will hold if we simply require that

$$k \ge 7 \qquad \text{and} \qquad m \ge 4k + 2l. \tag{51}$$

Relations $(41)$ and $(51)$ can be used to determine parameters $k$, $l$, $m$ so that multiplication takes $O(n) + O(Mnk/l)$ units of time, where $M$ is the time to multiply $m$-bit fractions.

If we are using MIX, for example, suppose we want to multiply binary numbers having $n = 2^{13} = 8192$ bits each. We can choose $k = 11$, $l = 8$, $m = 60$, so that the necessary $m$-bit operations are nothing more than double precision arithmetic. The running time $M$ needed to do fixed point $m$-bit complex multiplication will therefore be comparatively small. With triple-precision operations we can go up for example to $k = l = 15$, $n \le 15 \cdot 2^{14}$, which takes us way beyond MIX's memory capacity. On a larger machine we could multiply a pair of gigabit numbers if we took $k = l = 27$ and $m = 44$.

Further study of the choice of $k$, $l$, and $m$ leads in fact to a rather surprising conclusion: *For all practical purposes we can assume that $M$ is constant, and the Schönhage–Strassen multiplication technique will have a running time linearly proportional to $n$.* The reason is that we can choose $k = l$ and $m = 6k$; this choice of $k$ is always less than $\lg n$, so we will never need to use more than sextuple precision unless $n$ is larger than the word size of our computer. (In particular, $n$ would have to be larger than the capacity of an index register, so we probably couldn't fit the numbers $u$ and $v$ in main memory.)

The practical problem of fast multiplication is therefore solved, except for improvements in the constant factor. In fact, the all-integer convolution algorithm of exercise 4.6.4–59 is probably a better choice for practical high-precision

<!-- [Vol. 2 | Book Page 311 | PDF Page 323] -->

multiplication. Our interest in multiplying large numbers is partly theoretical, however, because it is interesting to explore the ultimate limits of computational complexity. So let's forget practical considerations momentarily and suppose that $n$ is extremely huge, perhaps much larger than the number of atoms in the universe. We can let $m$ be approximately $6 \lg n$, and use the same algorithm recursively to do the $m$-bit multiplications. The running time will satisfy $T(n) = O\bigl(n T(\log n)\bigr)$; hence

$$T(n) \le C n (C \lg n)(C \lg \lg n)(C \lg \lg \lg n)\ldots, \tag{52}$$

where the product continues until reaching a factor with $\lg \ldots \lg n \le 1$.

Schönhage and Strassen showed how to improve this theoretical upper bound to $O(n \log n \log \log n)$ in their paper, by using *integer* numbers $\omega$ to carry out fast Fourier transforms on integers, modulo numbers of the form $2^e + 1$. This upper bound applies to Turing machines, namely to computers with bounded memory and a finite number of arbitrarily long tapes.

If we allow ourselves a more powerful computer, with random access to any number of words of bounded size, Schönhage has pointed out that the upper bound drops to $O(n \log n)$. For we can choose $k = l$ and $m = 6k$, and we have time to build a complete multiplication table of all possible products $xy$ for $0 \le x, y < 2^{\lceil m/12 \rceil}$. (The number of such products is $2^k$ or $2^{k+1}$, and we can compute each table entry by addition from one of its predecessors in $O(k)$ steps, hence $O(k 2^k) = O(n)$ steps will suffice for the calculation.) In this case $M$ is the time needed to do $12$-place arithmetic in radix $2^{\lceil m/12 \rceil}$, and it follows that $M = O(k) = O(\log n)$ because $1$-place multiplication can be done by table lookup. (The time to access a word of memory is assumed to be proportional to the number of bits in the address of that word.)

Moreover, Schönhage discovered in 1979 that a *pointer machine* can carry out $n$-bit multiplication in $O(n)$ steps; see exercise 12. Such devices (which are also called "storage modification machines" and "linking automata") seem to provide the best models of computation when $n \to \infty$, as discussed at the end of Section 2.6. So we can conclude that multiplication in $O(n)$ steps is possible for theoretical purposes as well as in practice.

An unusual general-purpose computer called Little Fermat, with a special ability to multiply large integers rapidly, was designed in 1986 by D. V. Chudnovsky, G. V. Chudnovsky, M. M. Denneau, and S. G. Younis. Its hardware featured fast arithmetic modulo $2^{256} + 1$ on $257$-bit words; a convolution of $256$-word arrays could than be done using $256$ single-word multiplications, together with three discrete transforms that required only addition, subtraction, and shifting. This made it possible to multiply two $10^6$-bit integers in less than $0.1$ second, based on a pipelined cycle time of approximately $60$ nanoseconds [*Proc. Third Int. Conf. on Supercomputing* **2** (1988), 498–499; *Contemporary Math.* **143** (1993), 136].

### D. Division

Now that we have efficient routines for multiplication, let's consider the inverse problem. It turns out that division can be performed just as fast as multiplication, except for a constant factor.

<!-- [Vol. 2 | Book Page 312 | PDF Page 324] -->

To divide an $n$-bit number $u$ by an $n$-bit number $v$, we can first find an $n$-bit approximation to $1/v$, then multiply by $u$ to get an approximation $\hat{q}$ to $u/v$; finally, we can make the slight correction necessary to $\hat{q}$ to ensure that $0 \le u - qv < v$ by using another multiplication. From this reasoning, we see that it suffices to have an efficient way to approximate the reciprocal of an $n$-bit number. The following algorithm does this, using "Newton's method" as explained at the end of Section 4.3.1.

**Algorithm R** (*High-precision reciprocal*). Let $v$ have the binary representation $v = (0.v_1 v_2 v_3 \ldots)_2$, where $v_1 = 1$. This algorithm computes an approximation $z$ to $1/v$, such that

$$|z - 1/v| \le 2^{-n}. \tag{54}$$

- **R1.** [Initial approximation.] Set $z \leftarrow \frac{1}{4}\lfloor 32/(4v_1 + 2v_2 + v_3)\rfloor$ and $k \leftarrow 0$.
- **R2.** [Newtonian iteration.] (At this point we have a number $z$ of the binary form $(xx.xx \ldots x)_2$ with $2^k + 1$ places after the radix point, and $z \le 2$.) Calculate $z^2 = (xxx.xx \ldots x)_2$ exactly, using a high-speed multiplication routine. Then calculate $V_k z^2$ exactly, where $V_k = (0.v_1 v_2 \ldots v_{2^{k+1}+3})_2$. Then set $z \leftarrow 2z - V_k z^2 + r$, where $0 \le r < 2^{-2^{k+1}-1}$ is added if necessary to round $z$ up so that it is a multiple of $2^{-2^{k+1}-1}$. Finally, set $k \leftarrow k + 1$.
- **R3.** [Test for end.] If $2^k < n$, go back to step R2; otherwise the algorithm terminates. $\blacksquare$

This algorithm is based on a suggestion by S. A. Cook. A similar technique has been used in computer hardware [see Anderson, Earle, Goldschmidt, and Powers, *IBM J. Res. Dev.* **11** (1967), 48–52]. Of course, it is necessary to check the accuracy of Algorithm R quite carefully, because it comes very close to being inaccurate. We will prove by induction that

$$z \le 2 \qquad \text{and} \qquad |z - 1/v| \le 2^{-2^k} \tag{55}$$

at the beginning and end of step R2.

For this purpose, let $\delta_k = 1/v - z_k$, where $z_k$ is the value of $z$ after $k$ iterations of step R2. To start the induction on $k$, we have

$$\delta_0 = 1/v - 8/v' + (32/v' - \lfloor 32/v'\rfloor)/4 = \eta_1 + \eta_2,$$

where $v' = (v_1 v_2 v_3)_2$ and $\eta_1 = (v' - 8v)/vv'$, so that we have $-\frac{1}{2} < \eta_1 \le 0$ and $0 \le \eta_2 < \frac{1}{4}$. Hence $|\delta_0| < \frac{1}{2}$. Now suppose that $(55)$ has been verified for $k$; then

$$\begin{aligned}
\delta_{k+1} = 1/v - z_{k+1} &= 1/v - z_k - z_k(1 - z_k V_k) - r \\
&= \delta_k - z_k(1 - z_k v) - z_k^2(v - V_k) - r \\
&= \delta_k - (1/v - \delta_k)v \delta_k - z_k^2(v - V_k) - r \\
&= v\delta_k^2 - z_k^2(v - V_k) - r.
\end{aligned}$$

Now $0 \le v\delta_k^2 < \delta_k^2 \le (2^{-2^k})^2 = 2^{-2^{k+1}}$, and

$$0 \le z^2(v - V_k) + r < 4(2^{-2^{k+1}-3}) + 2^{-2^{k+1}-1} = 2^{-2^{k+1}},$$

<!-- [Vol. 2 | Book Page 313 | PDF Page 325] -->

so $|\delta_{k+1}| \le 2^{-2^{k+1}}$. We must still verify the first inequality of $(55)$; to show that $z_{k+1} \le 2$, there are three cases:
- a) $V_k = \frac{1}{2}$; then $z_{k+1} = 2$.
- b) $V_k \ne \frac{1}{2} = V_{k-1}$; then $z_k = 2$, so $2z_k - z_k^2 V_k \le 2 - 2^{-2^{k+1}-1}$.
- c) $V_{k-1} \ne \frac{1}{2}$; then $z_{k+1} = 1/v - \delta_{k+1} < 2 - 2^{-2^{k+1}} \le 2$, since $k > 0$.

The running time of Algorithm R is bounded by

$$2T(4n) + 2T(2n) + 2T(n) + 2T(\tfrac{1}{2}n) + \cdots + O(n)$$

steps, where $T(n)$ is an upper bound on the time needed to do a multiplication of $n$-bit numbers. If $T(n)$ has the form $n f(n)$ for some monotonically nondecreasing function $f(n)$, we have

$$T(4n) + T(2n) + T(n) + \cdots < T(8n), \tag{56}$$

so division can be done with a speed comparable to that of multiplication except for a constant factor.

R. P. Brent has shown that functions such as $\log x$, $\exp x$, and $\arctan x$ can be evaluated to $n$ significant bits in $O\bigl(M(n)\log n\bigr)$ steps, if it takes $M(n)$ units of time to multiply $n$-bit numbers [*JACM* **23** (1976), 242–251].

### E. Multiplication in real time

It is natural to wonder if multiplication of $n$-bit numbers can be accomplished in just $n$ steps. We have come from order $n^2$ down to order $n$, so perhaps we can squeeze the time down to the absolute minimum. In fact, it is actually possible to output the answer as fast as we input the digits, if we leave the domain of conventional computer programming and allow ourselves to build a computer that has an unlimited number of components all acting at once.

A *linear iterative array* of automata is a set of devices $M_1$, $M_2$, $M_3$, $\ldots$ that can each be in a finite set of "states" at each step of a computation. The machines $M_2$, $M_3$, $\ldots$ all have *identical* circuitry, and their state at time $t + 1$ is a function of their own state at time $t$ as well as the states of their left and right neighbors at time $t$. The first machine $M_1$ is slightly different: Its state at time $t + 1$ is a function of its own state and that of $M_2$, at time $t$, and also of the *input* at time $t$. The *output* of a linear iterative array is a function defined on the states of $M_1$.

Let $u = (u_{n-1} \ldots u_1 u_0)_2$, $v = (v_{n-1} \ldots v_1 v_0)_2$, and $q = (q_{n-1} \ldots q_1 q_0)_2$ be binary numbers, and let $uv + q = w = (w_{2n-1} \ldots w_1 w_0)_2$. It is a remarkable fact that a linear iterative array can be constructed, independent of $n$, that will output $w_0$, $w_1$, $w_2$, $\ldots$ at times $1$, $2$, $3$, $\ldots$, if it is given the inputs $(u_0, v_0, q_0)$, $(u_1, v_1, q_1)$, $(u_2, v_2, q_2)$, $\ldots$ at times $0$, $1$, $2$, $\ldots$.

We can state this phenomenon in the language of computer hardware by saying that it is possible to design a single integrated circuit module with the following property: If we wire together sufficiently many of these chips in a straight line, with each module communicating only with its left and right neighbors, the resulting circuitry will produce the $2n$-bit product of $n$-bit numbers in exactly $2n$ clock pulses.

<!-- [Vol. 2 | Book Page 314 | PDF Page 326] -->

**Table 2**
MULTIPLICATION IN A LINEAR ITERATIVE ARRAY

$$\begin{array}{c@{\quad}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c@{\quad}c@{\;}c@{\;}c@{\;}c@{\;}c}
\hline
\text{Time} & \multicolumn{2}{c}{\text{Input}} & \multicolumn{5}{c}{\text{Module } M_1} & \multicolumn{5}{c}{\text{Module } M_2} & \multicolumn{5}{c}{\text{Module } M_3} \\
\hline
& \begin{matrix} u_j \\ v_j \end{matrix} & q_j & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} & c & \begin{matrix} x_0 \\ y_0 \end{matrix} & \begin{matrix} x_1 \\ y_1 \end{matrix} & \begin{matrix} x \\ y \end{matrix} & \begin{matrix} z_2 \\ z_1 \\ z_0 \end{matrix} \\
\hline
0 & \begin{matrix} 1 \\ 1 \end{matrix} & 1 & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
1 & \begin{matrix} 1 \\ 1 \end{matrix} & 1 & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
2 & \begin{matrix} 1 \\ 1 \end{matrix} & 0 & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
3 & \begin{matrix} 0 \\ 0 \end{matrix} & 1 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
4 & \begin{matrix} 1 \\ 1 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 1 \end{matrix} & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
5 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 1 \end{matrix} & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
6 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 0 & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
7 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 1 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} \\[10pt]
8 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 1 \\ 0 \end{matrix} & 2 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
9 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
10 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 1 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\[10pt]
11 & \begin{matrix} 0 \\ 0 \end{matrix} & 0 & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} & 3 & \begin{matrix} 1 \\ 1 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \end{matrix} & \begin{matrix} 0 \\ 0 \\ 0 \end{matrix} \\
\hline
\end{array}$$

<!-- [Vol. 2 | Book Page 315 | PDF Page 327] -->

The basic idea can be understood as follows. At time $0$, machine $M_1$ senses $(u_0, v_0, q_0)$ and it therefore is able to output $(u_0 v_0 + q_0) \bmod 2$ at time $1$. Then it sees $(u_1, v_1, q_1)$ and it can output $(u_0 v_1 + u_1 v_0 + q_1 + k_1) \bmod 2$, where $k_1$ is the "carry" left over from the previous step, at time $2$. Next it sees $(u_2, v_2, q_2)$ and outputs $(u_0 v_2 + u_1 v_1 + u_2 v_0 + q_2 + k_2) \bmod 2$; furthermore, its state holds the values of $u_2$ and $v_2$ so that machine $M_2$ will be able to sense these values at time $3$, and $M_2$ will be able to compute $u_2 v_2$ for the benefit of $M_1$ at time $4$. Machine $M_1$ essentially arranges to start $M_2$ multiplying the sequence $(u_2, v_2)$, $(u_3, v_3)$, $\ldots$, and $M_2$ will ultimately give $M_3$ the job of multiplying $(u_4, v_4)$, $(u_5, v_5)$, etc. Fortunately, things just work out so that no time is lost. The reader will find it interesting to deduce further details from the formal description that follows.

Each automaton has $2^{11}$ states $(c, x_0, y_0, x_1, y_1, x, y, z_2, z_1, z_0)$, where $0 \le c < 4$ and each of the $x$'s, $y$'s, and $z$'s is either $0$ or $1$. Initially, all the devices are in state $(0, 0, 0, 0, 0, 0, 0, 0, 0, 0)$. Suppose that a machine $M_j$, for $j > 1$, is in state $(c, x_0, y_0, x_1, y_1, x, y, z_2, z_1, z_0)$ at time $t$, and its left neighbor $M_{j-1}$ is in state $(c^l, x_0^l, y_0^l, x_1^l, y_1^l, x^l, y^l, z_2^l, z_1^l, z_0^l)$ while its right neighbor $M_{j+1}$ is in state $(c^r, x_0^r, y_0^r, x_1^r, y_1^r, x^r, y^r, z_2^r, z_1^r, z_0^r)$ at that time. Then machine $M_j$ will go into state $(c', x'_0, y'_0, x'_1, y'_1, x', y', z'_2, z'_1, z'_0)$ at time $t + 1$, where

$$\begin{aligned}
c' &= \min(c + 1, 3) &&\text{if } c^l = 3, & 0 \qquad &\text{otherwise;} \\
(x'_0, y'_0) &= (x^l, y^l) &&\text{if } c = 0, & (x_0, y_0) \quad &\text{otherwise;} \\
(x'_1, y'_1) &= (x^l, y^l) &&\text{if } c = 1, & (x_1, y_1) \quad &\text{otherwise;} \\
(x', y') &= (x^l, y^l) &&\text{if } c \ge 2, & (x, y) \qquad &\text{otherwise;}
\end{aligned} \tag{57}$$

and $(z'_2 z'_1 z'_0)_2$ is the binary notation for

$$z_0^r + z_1 + z_2^l + \begin{cases}
x^l y^l & \text{if } c = 0; \\
x_0 y^l + x^l y_0 & \text{if } c = 1; \\
x_0 y^l + x_1 y_1 + x^l y_0 & \text{if } c = 2; \\
x_0 y^l + x_1 y + x y_1 + x^l y_0 & \text{if } c = 3.
\end{cases} \tag{58}$$

The leftmost machine $M_1$ behaves in almost the same way as the others; it acts exactly as if there were a machine to its left in state $(3, 0, 0, 0, 0, u, v, q, 0, 0)$ when it is receiving the inputs $(u, v, q)$. The output of the array is the $z_0$ component of $M_1$.

Table 2 shows an example of this array acting on the inputs

$$u = v = (\ldots 00010111)_2, \qquad q = (\ldots 00001011)_2.$$

The output sequence appears in the lower right portion of the states of $M_1$:

$$0, 0, 1, 1, 1, 0, 0, 0, 0, 1, 0, \ldots,$$

representing the number $(\ldots 01000011100)_2$ from right to left.

This construction is based on a similar one first published by A. J. Atrubin, *IEEE Trans.* **EC-14** (1965), 394–399.

Fast as it is, the iterative array is optimum only when the input bits arrive one at a time. If the input bits are all present simultaneously, we prefer parallel circuitry that will obtain the product of two $n$-bit numbers after $O(\log n)$ levels

<!-- [Vol. 2 | Book Page 316 | PDF Page 328] -->

of delay. Efficient circuits of that kind have been described, for example, by C. S. Wallace, *IEEE Trans.* **EC-13** (1964), 14–17; D. E. Knuth, *The Stanford GraphBase* (New York: ACM Press, 1994), 270–279.

S. Winograd [*JACM* **14** (1967), 793–802] has investigated the minimum multiplication time achievable in a logical circuit when $n$ is given and when the inputs are available all at once in arbitrarily coded form. For similar questions when multiplication and addition must both be supported simultaneously, see A. C. Yao, *STOC* **13** (1981), 308–311; Mansour, Nisan, and Tiwari, *STOC* **22** (1990), 235–243.

> *Multiplication is mie vexation,*
> *And Division is quite as bad:*
> *The Golden Rule is mie stumbling stule,*
> *And Practice drives me mad.*
> — MANUSCRIPT COLLECTED BY J. O. HALLIWELL (c. 1570)

### EXERCISES

**1.** $[22]$ The idea expressed in $(2)$ can be generalized to the decimal system, if the radix $2$ is replaced by $10$. Using this generalization, calculate $1234$ times $2341$ (reducing this product of four-digit numbers to three products of two-digit numbers, and reducing each of the latter to products of one-digit numbers).

**2.** $[M22]$ Prove that, in step T1 of Algorithm T, the value of $R$ either stays the same or increases by one when we set $R \leftarrow \lfloor\sqrt{Q}\rfloor$. (Therefore, as observed in that step, we need not calculate a square root.)

**3.** $[M22]$ Prove that the sequences $q_k$ and $r_k$ defined in Algorithm T satisfy the inequality $2^{q_k + 1} (2r_k)^{r_k} \le 2^{q_{k-1} + q_k}$, when $k > 0$.

► **4.** $[28]$ (K. Baker.) Show that it is advantageous to evaluate the polynomial $W(x)$ at the points $x = -r, \ldots, 0, \ldots, r$ instead of at the nonnegative points $x = 0, 1, \ldots, 2r$ as in Algorithm T. The polynomial $U(x)$ can be written

$$U(x) = U_e(x^2) + x U_o(x^2),$$

and similarly $V(x)$ and $W(x)$ can be expanded in this way; show how to exploit this idea, obtaining faster calculations in steps T7 and T8.

► **5.** $[35]$ Show that if in step T1 of Algorithm T we set $R \leftarrow \lceil\sqrt{2Q}\rceil + 1$ instead of setting $R \leftarrow \lfloor\sqrt{Q}\rfloor$, with suitable initial values of $q_0$, $q_1$, $r_0$, and $r_1$, then $(21)$ can be improved to $t_k \le q_{k+1} 2^{\sqrt{2 \lg q_{k+1}}} (\lg q_{k+1})$.

**6.** $[M23]$ Prove that the six numbers in $(24)$ are relatively prime in pairs.

**7.** $[M23]$ Prove $(25)$.

**8.** $[M20]$ True or false: We can ignore the bit reversal $(s_{k-1}, \ldots, s_0) \to (s_0, \ldots, s_{k-1})$ in $(39)$, because the inverse Fourier transform will reverse the bits again anyway.

**9.** $[M15]$ Suppose the Fourier transformation method of the text is applied with all occurrences of $\omega$ replaced by $\omega^q$, where $q$ is some fixed integer. Find a simple relation between the numbers $(\tilde{u}_0, \tilde{u}_1, \ldots, \tilde{u}_{K-1})$ obtained by this general procedure and the numbers $(\hat{u}_0, \hat{u}_1, \ldots, \hat{u}_{K-1})$ obtained when $q = 1$.

<!-- [Vol. 2 | Book Page 317 | PDF Page 329] -->

**10.** $[M26]$ The scaling in $(43)$ makes it clear that all the complex numbers $A^{[j]}$ computed by pass $j$ of the transformation subroutine will be less than $2^{j-k}$ in absolute value, during the calculations of $\hat{u}_s$ and $\hat{v}_s$ in the Schönhage–Strassen multiplication algorithm. Show that all of the $A^{[j]}$ will be less than $1$ in absolute value during the *third* Fourier transformation (the calculation of $\hat{\hat{w}}_r$).

► **11.** $[M26]$ If $n$ is fixed, how many of the automata in the linear iterative array defined by $(57)$ and $(58)$ are needed to compute the product of $n$-bit numbers? (Notice that the automaton $M_j$ is influenced only by the component $z_0^r$ of the machine on its right, so we may remove all automata whose $z_0$ component is always zero whenever the inputs are $n$-bit numbers.)

► **12.** $[M41]$ (A. Schönhage.) The purpose of this exercise is to prove that a simple form of pointer machine can multiply $n$-bit numbers in $O(n)$ steps. The machine has no built-in facilities for arithmetic; all it does is work with nodes and pointers. Each node has the same finite number of link fields, and there are finitely many link registers. The only operations this machine can do are:
- i) read one bit of input and jump if that bit is $0$;
- ii) output $0$ or $1$;
- iii) load a register with the contents of another register or with the contents of a link field in a node pointed to by a register;
- iv) store the contents of a register into a link field in a node pointed to by a register;
- v) jump if two registers are equal;
- vi) create a new node and make a register point to it;
- vii) halt.

Implement the Fourier-transform multiplication method efficiently on such a machine. [*Hints:* First show that if $N$ is any positive integer, it is possible to create $N$ nodes representing the integers $\{0, 1, \ldots, N - 1\}$, where the node representing $p$ has pointers to the nodes representing $p + 1$, $\lfloor p/2\rfloor$, and $2p$. These nodes can be created in $O(N)$ steps. Show that arithmetic with radix $N$ can now be simulated without difficulty: For example, it takes $O(\log N)$ steps to find the node for $(p + q) \bmod N$ and to determine if $p + q \ge N$, given pointers to $p$ and $q$; and multiplication can be simulated in $O(\log N)^2$ steps. Now consider the algorithm in the text, with $k = l$ and $m = 6k$ and $N = 2^{\lceil m/13\rceil}$, so that all quantities in the fixed point arithmetic calculations are $13$-place integers with radix $N$. Finally, show that each pass of the fast Fourier transformations can be done in $O\bigl(K + (N \log N)^2\bigr) = O(K)$ steps, using the following idea: Each of the $K$ necessary assignments can be "compiled" into a bounded list of instructions for a simulated MIX-like computer whose word size is $N$, and instructions for $K$ such machines acting in parallel can be simulated in $O\bigl(K + (N \log N)^2\bigr)$ steps if they are first sorted so that all identical instructions are performed together. (Two instructions are identical if they have the same operation code, the same register contents, and the same memory operand contents.) Note that $N^2 = O(n^{12/13})$, so $(N \log N)^2 = O(K)$.]

**13.** $[M25]$ (A. Schönhage.) What is a good upper bound on the time needed to multiply an $m$-bit number by an $n$-bit number, when both $m$ and $n$ are very large but $n$ is much larger than $m$, based on the results discussed in this section for the case $m = n$?

**14.** $[M42]$ Write a program for Algorithm T, incorporating the improvements of exercise 4. Compare it with a program for Algorithm 4.3.1M and with a program based on $(2)$, to see how large $n$ must be before Algorithm T is an improvement.

<!-- [Vol. 2 | Book Page 318 | PDF Page 330] -->

**15.** $[M49]$ (S. A. Cook.) A multiplication algorithm is said to be *online* if the $(k + 1)$st input bits of the operands, from right to left, are not read until the $k$th output bit has been produced. What are the fastest possible online multiplication algorithms achievable on various species of automata?

► **16.** $[25]$ Prove that it takes only $O(K \log K)$ arithmetic operations to evaluate the discrete Fourier transform $(35)$, even when $K$ is not a power of $2$. [*Hint:* Rewrite $(35)$ in the form

$$\hat{u}_s = \omega^{-s^2/2} \sum_{0 \le t < K} \omega^{(s+t)^2/2} \omega^{-t^2/2} u_t$$

and express this sum as a convolution product.]

**17.** $[M26]$ Karatsuba's multiplication scheme $(2)$ does $K_n$ $1$-place multiplications when it forms the product of $n$-place numbers, where $K_1 = 1$, $K_{2n} = 3K_n$, and $K_{2n+1} = 2K_{n+1} + K_n$ for $n \ge 1$. "Solve" this recurrence by finding an explicit formula for $K_n$ when $n = 2^{e_1} + 2^{e_2} + \cdots + 2^{e_t}$, $e_1 > e_2 > \cdots > e_t \ge 0$.

► **18.** $[M30]$ Devise a scheme to allocate memory for the intermediate results when multiplication is performed by a recursive algorithm based on $(2)$: Given two $N$-place integers $u$ and $v$, each in $N$ consecutive places of memory, show how to arrange the computation so that the product $uv$ appears in the least significant $2N$ places of a $\bigl(3N + O(\log N)\bigr)$-place area of working storage.

► **19.** $[M23]$ Show how to compute $uv \bmod m$ with a bounded number of operations that meet the ground rules of exercise 3.2.1.1–11, if you are also allowed to test whether one operand is less than another. Both $u$ and $v$ are variable, but $m$ is constant. *Hint:* Consider the decomposition in $(2)$.
