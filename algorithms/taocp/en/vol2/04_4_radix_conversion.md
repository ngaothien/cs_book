<!-- [Vol. 2 | Book Page 319 | PDF Page 331] -->

# 4.4. RADIX CONVERSION

IF OUR ANCESTORS had invented arithmetic by counting with their two fists or their eight fingers, instead of their ten "digits," we would never have to worry about writing binary-decimal conversion routines. (And we would perhaps never have learned as much about number systems.) In this section, we shall discuss the conversion of numbers from positional notation with one radix into positional notation with another radix; this process is, of course, most important on binary computers when converting decimal input data into binary form, and converting binary answers into decimal form.

**A. The four basic methods.** Binary-decimal conversion is one of the most machine-dependent operations of all, since computer designers keep inventing different ways to provide for it in the hardware. Therefore we shall discuss only the general principles involved, from which programmers can select the procedures that are best suited to their machines.

We shall assume that only nonnegative numbers enter into the conversion, since the manipulation of signs is easily accounted for.

Let us assume that we are converting from radix $b$ to radix $B$. (Mixed-radix generalizations are considered in exercises 1 and 2.) Most radix-conversion routines are based on multiplication and division, using one of the four methods below. The first two methods apply to integers (radix point at the right), and the others to fractions (radix point at the left). It is often impossible to express a terminating radix-$b$ fraction $(0.u_{-1}u_{-2}\dots u_{-m})_b$ *exactly* as a terminating radix-$B$ fraction $(0.U_{-1}U_{-2}\dots U_{-M})_B$. For example, the fraction $\frac{1}{10}$ has the infinite binary representation $(0.0001100110011\dots)_2$. Therefore methods of rounding the result to $M$ places are sometimes necessary.

**Method 1a** (Division by $B$ using radix-$b$ arithmetic). Given an integer $u$, we can obtain its radix-$B$ representation $(\dots U_2 U_1 U_0)_B$ as follows:

$$
U_0 = u \bmod B, \qquad U_1 = \lfloor u/B \rfloor \bmod B, \qquad U_2 = \bigl\lfloor\lfloor u/B \rfloor / B\bigr\rfloor \bmod B, \qquad \dots,
$$

stopping when $\bigl\lfloor\dots\lfloor\lfloor u/B \rfloor / B\rfloor\dots / B\bigr\rfloor = 0$.

**Method 1b** (Multiplication by $b$ using radix-$B$ arithmetic). If $u$ has the radix-$b$ representation $(u_m \dots u_1 u_0)_b$, we can use radix-$B$ arithmetic to evaluate the polynomial $u_m b^m + \dots + u_1 b + u_0 = u$ in the form

$$
\bigl((\dots(u_m b + u_{m-1})\,b + \dots)\,b + u_1\bigr)\,b + u_0.
$$

**Method 2a** (Multiplication by $B$ using radix-$b$ arithmetic). Given a fractional number $u$, we can obtain the digits of its radix-$B$ representation $(.U_{-1}U_{-2}\dots)_B$ as follows:

$$
U_{-1} = \lfloor uB \rfloor, \qquad U_{-2} = \lfloor\{uB\}B\rfloor, \qquad U_{-3} = \bigl\lfloor\{\{uB\}B\}B\bigr\rfloor, \qquad \dots,
$$

where $\{x\}$ denotes $x \bmod 1 = x - \lfloor x \rfloor$. If it is desired to round the result to $M$ places, the computation can be stopped after $U_{-M}$ has been calculated,

<!-- [Vol. 2 | Book Page 320 | PDF Page 332] -->

and $U_{-M}$ should be increased by unity if $\{\dots\{\{uB\}B\}\dots B\}$ is greater than $\frac{1}{2}$. (Note, however, that this may cause carries to propagate, and these carries must be incorporated into the answer using radix-$B$ arithmetic. It would be simpler to add the constant $\frac{1}{2}B^{-M}$ to the original number $u$ before the calculation begins, but this may lead to an incorrect answer when $\frac{1}{2}B^{-M}$ cannot be represented exactly as a radix-$b$ number inside the computer. Note further that it is possible for the answer to round up to $(1.00\dots 0)_B$, if $b^m \ge 2B^M$.)

Exercise 3 shows how to extend this method so that $M$ is *variable*, just large enough to represent the original number to a specified accuracy. In this case the problem of carries does not occur.

**Method 2b** (Division by $b$ using radix-$B$ arithmetic). If $u$ has the radix-$b$ representation $(0.u_{-1}u_{-2}\dots u_{-m})_b$, we can use radix-$B$ arithmetic to evaluate $u_{-1}b^{-1} + u_{-2}b^{-2} + \dots + u_{-m}b^{-m}$ in the form

$$
\bigl((\dots(u_{-m}/b + u_{1-m})/b + \dots + u_{-2})/b + u_{-1}\bigr)/b.
$$

Care should be taken to control errors that might occur due to truncation or rounding in the division by $b$; these are often negligible, but not always.

To summarize, Methods 1a, 1b, 2a, and 2b give us two ways to convert integers and two ways to convert fractions; and it is certainly possible to convert between integers and fractions by multiplying or dividing by an appropriate power of $b$ or $B$. Therefore there are at least four methods to choose from when trying to do radix conversion.

**B. Single-precision conversion.** To illustrate these four methods, let us assume that `MIX` is a binary computer, and suppose that we want to convert a nonnegative binary integer $u$ to a decimal integer. Thus $b = 2$ and $B = 10$. Method 1a could be programmed as follows:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{ENT1} & \mathtt{0} & \text{Set } j \leftarrow 0. \\
& \mathtt{LDX} & \mathtt{U} & \\
& \mathtt{ENTA} & \mathtt{0} & \text{Set } \mathrm{rAX} \leftarrow u. \\
\mathtt{1H} & \mathtt{DIV} & \mathtt{=10=} & (\mathrm{rA}, \mathrm{rX}) \leftarrow (\lfloor\mathrm{rAX}/10\rfloor,\, \mathrm{rAX} \bmod 10). \\
& \mathtt{STX} & \mathtt{ANSWER,1} & U_j \leftarrow \mathrm{rX}. \\
& \mathtt{INC1} & \mathtt{1} & j \leftarrow j + 1. \\
& \mathtt{SRAX} & \mathtt{5} & \mathrm{rAX} \leftarrow \mathrm{rA}. \\
& \mathtt{JXP} & \mathtt{1B} & \text{Repeat until result is zero.}\quad \blacksquare
\end{array}
\tag{1}
$$

This requires $18M + 4$ cycles to obtain $M$ digits.

Method 1a uses division by $10$; Method 2a uses *multiplication* by $10$, so it might be a little faster. But in order to use Method 2a, we must deal with fractions, and this leads to an interesting situation. Let $w$ be the word size of the computer, and assume that $u < 10^n < w$. With a single division we can find $q$ and $r$, where

$$
wu = 10^n q + r, \qquad 0 \le r < 10^n.
\tag{2}
$$

<!-- [Vol. 2 | Book Page 321 | PDF Page 333] -->

Now if we apply Method 2a to the fraction $(q + 1)/w$, we will obtain the digits of $u$ from left to right, in $n$ steps, since

$$
\left\lfloor 10^n \frac{q + 1}{w} \right\rfloor = \left\lfloor u + \frac{10^n - r}{w} \right\rfloor = u.
\tag{3}
$$

(This idea is due to P. A. Samet, *Software Practice & Experience* **1** (1971), 93–96.)

Here is the corresponding `MIX` program:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{JOV} & \mathtt{OFLO} & \text{Ensure that overflow is off.} \\
& \mathtt{LDA} & \mathtt{U} & \\
& \mathtt{LDX} & \mathtt{=10}^n\mathtt{=} & \mathrm{rAX} \leftarrow wu + 10^n. \\
& \mathtt{DIV} & \mathtt{=10}^n\mathtt{=} & \mathrm{rA} \leftarrow q + 1,\ \mathrm{rX} \leftarrow r. \\
& \mathtt{JOV} & \mathtt{ERROR} & \text{Jump if } u \ge 10^n. \\
& \mathtt{ENT1} & n\mathtt{-1} & \text{Set } j \leftarrow n - 1. \\
\mathtt{2H} & \mathtt{MUL} & \mathtt{=10=} & \text{Now imagine the radix point at the left, } \mathrm{rA} = x. \\
& \mathtt{STA} & \mathtt{ANSWER,1} & \text{Set } U_j \leftarrow \lfloor 10x \rfloor. \\
& \mathtt{SLAX} & \mathtt{5} & x \leftarrow \{10x\}. \\
& \mathtt{DEC1} & \mathtt{1} & j \leftarrow j - 1. \\
& \mathtt{J1NN} & \mathtt{2B} & \text{Repeat for } n > j \ge 0.\quad \blacksquare
\end{array}
\tag{4}
$$

This slightly longer routine requires $16n + 19$ cycles, so it is a little faster than program (1) if $n = M \ge 8$; when leading zeros are present, (1) will be faster.

Program (4) as it stands cannot be used to convert integers $u \ge 10^m$ when $10^m < w < 10^{m+1}$, since we would need to take $n = m + 1$. In this case we can obtain the leading digit of $u$ by computing $\lfloor u/10^m \rfloor$; then $u \bmod 10^m$ can be converted as above with $n = m$.

The fact that the answer digits are obtained from left to right may be an advantage in some applications (for example, when typing out an answer one digit at a time). Thus we see that a fractional method can be used for conversion of integers, although the use of inexact division makes a little bit of numerical analysis necessary.

We can avoid the division by $10$ in Method 1a if we do two multiplications instead. This alternative can be important, because radix conversion is often done by "satellite" computers that have no built-in division capability. If we let $x$ be an approximation to $\frac{1}{10}$, so that

$$
\frac{1}{10} < x < \frac{1}{10} + \frac{1}{w},
$$

it is easy to prove (see exercise 7) that $\lfloor ux \rfloor = \lfloor u/10 \rfloor$ or $\lfloor u/10 \rfloor + 1$, so long as $0 \le u < w$. Therefore, if we compute $u - 10\lfloor ux \rfloor$, we will be able to determine the value of $\lfloor u/10 \rfloor$:

$$
\lfloor u/10 \rfloor = \lfloor ux \rfloor - \bigl[u < 10\lfloor ux \rfloor\bigr].
\tag{5}
$$

At the same time we will have determined $u \bmod 10$. A `MIX` program for conversion using (5) appears in exercise 8; it requires about $33$ cycles per digit.

<!-- [Vol. 2 | Book Page 322 | PDF Page 334] -->

If the computer has neither division nor multiplication in its repertoire of built-in instructions, we can still use Method 1a for conversion by judiciously shifting and adding, as explained in exercise 9.

Another way to convert from binary to decimal is to use Method 1b, but to do this we need to simulate doubling in a *decimal* number system. This approach is generally most suitable for incorporation into computer hardware; however, it is possible to program the doubling process for decimal numbers, using binary addition, binary shifting, and binary extraction or masking (bitwise `AND`) as shown in Table 1, which was suggested by Peter L. Montgomery.

**Table 1**
DOUBLING A BINARY-CODED DECIMAL NUMBER

| Operation | General form | Example |
|:---|:---:|:---|
| 1. Given number | $u_{11}\,u_{10}\,u_9\,u_8\ u_7\,u_6\,u_5\,u_4\ u_3\,u_2\,u_1\,u_0$ | $0011\,0110\,1001 = 3\,6\,9$ |
| 2. Add 3 to each digit | $v_{11}\,v_{10}\,v_9\,v_8\ v_7\,v_6\,v_5\,v_4\ v_3\,v_2\,v_1\,v_0$ | $0110\,1001\,1100$ |
| 3. Extract each high bit | $v_{11}\ 0\ 0\ 0\ v_7\ 0\ 0\ 0\ v_3\ 0\ 0\ 0$ | $0000\,1000\,1000$ |
| 4. Shift right 2 and subtract | $0\ v_{11}\,v_{11}\,0\ 0\ v_7\,v_7\,0\ 0\ v_3\,v_3\,0$ | $0000\,0110\,0110$ |
| 5. Add original number | $w_{11}w_{10}w_9w_8\,w_7w_6w_5w_4\,w_3w_2w_1w_0$ | $0011\,1100\,1111$ |
| 6. Add original number | $x_{12}\,x_{11}\,x_{10}\,x_9\,x_8\ x_7\,x_6\,x_5\,x_4\ x_3\,x_2\,x_1\,x_0$ | $0\,0111\,0011\,1000 = 7\,3\,8$ |

This method changes each individual digit $d$ into $2d$ when $0 \le d \le 4$, and into $6 + 2d = (2d - 10) + 2^4$ when $5 \le d \le 9$; and that is just what is needed to double decimal numbers encoded with $4$ bits per digit.

Another related idea is to keep a table of the powers of two in decimal form, and to add the appropriate powers together by simulating decimal addition. A survey of bit-manipulation techniques appears in Section 7.1.

Finally, even Method 2b can be used for the conversion of binary integers to decimal integers. We can find $q$ as in (2), and then we can simulate the decimal division of $q + 1$ by $w$, using a "halving" process (exercise 10) that is similar to the doubling process just described, retaining only the first $n$ digits to the right of the radix point in the answer. In this situation, Method 2b does not seem to offer advantages over the other three methods already discussed, but we have confirmed the remark made earlier that at least four distinct methods are available for converting integers from one radix to another.

Now let us consider decimal-to-binary conversion (so that $b = 10$, $B = 2$). Method 1a simulates a decimal division by $2$; this is feasible (see exercise 10), but it is primarily suitable for incorporation in hardware instead of programs.

Method 1b is the most practical method for decimal-to-binary conversion in the great majority of cases. The following `MIX` code assumes that there

<!-- [Vol. 2 | Book Page 323 | PDF Page 335] -->

are at least two digits in the number $(u_m \dots u_1 u_0)_{10}$ being converted, and that $10^{m+1} < w$ so that overflow is not an issue:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{ENT1} & \mathtt{M-1} & \text{Set } j \leftarrow m - 1. \\
& \mathtt{LDA} & \mathtt{INPUT+M} & \text{Set } U \leftarrow u_m. \\
\mathtt{1H} & \mathtt{MUL} & \mathtt{=10=} & \\
& \mathtt{SLAX} & \mathtt{5} & \\
& \mathtt{ADD} & \mathtt{INPUT,1} & U \leftarrow 10U + u_j. \\
& \mathtt{DEC1} & \mathtt{1} & \\
& \mathtt{J1NN} & \mathtt{1B} & \text{Repeat for } m > j \ge 0.\quad \blacksquare
\end{array}
\tag{6}
$$

The multiplication by $10$ could be replaced by shifting and adding.

A trickier but perhaps faster method, which uses about $\lg m$ multiplications, extractions, and additions instead of $m - 1$ multiplications and additions, is described in exercise 19.

For the conversion of decimal fractions $(0.u_{-1}u_{-2}\dots u_{-m})_{10}$ to binary form, we can use Method 2b; or, more commonly, we can first convert the integer $(u_{-1}u_{-2}\dots u_{-m})_{10}$ by Method 1b and then divide by $10^m$.

**C. Hand calculation.** It is occasionally necessary for computer programmers to convert numbers by hand, and since this is a subject not yet taught in elementary schools, it may be worthwhile to examine it briefly here. There are simple pencil-and-paper methods for converting between decimal and octal notations, and these methods are easily learned, so they should be more widely known.

**Converting octal integers to decimal.** The simplest conversion is from octal to decimal; this technique was apparently first published by Walter Soden, *Math. Comp.* **7** (1953), 273–274. To do the conversion, write down the given octal number; then at the $k$th step, double the $k$ leading digits using decimal arithmetic, and subtract this from the $k + 1$ leading digits using decimal arithmetic. The process terminates in $m$ steps if the given number has $m + 1$ digits. It is a good idea to insert a radix point to show which digits are being doubled, as shown in the following example, in order to prevent embarrassing mistakes.

**Example 1.** Convert $(5325121)_8$ to decimal.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r}
& 5. & 3\phantom{.} & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & 1\phantom{.} & 0\phantom{.} & & & & & \\ \cline{2-3}
& 4\phantom{.} & 3. & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 8\phantom{.} & 6\phantom{.} & & & & \\ \cline{2-4}
& 3\phantom{.} & 4\phantom{.} & 6. & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 6\phantom{.} & 9\phantom{.} & 2\phantom{.} & & & \\ \cline{2-5}
& 2\phantom{.} & 7\phantom{.} & 7\phantom{.} & 3. & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 5\phantom{.} & 5\phantom{.} & 4\phantom{.} & 6\phantom{.} & & \\ \cline{2-6}
& 2\phantom{.} & 2\phantom{.} & 1\phantom{.} & 8\phantom{.} & 5. & 2\phantom{.} & 1 \\
-\; & & 4\phantom{.} & 4\phantom{.} & 3\phantom{.} & 7\phantom{.} & 0\phantom{.} & \\ \cline{2-7}
& 1\phantom{.} & 7\phantom{.} & 7\phantom{.} & 4\phantom{.} & 8\phantom{.} & 2. & 1 \\
-\; & & 3\phantom{.} & 5\phantom{.} & 4\phantom{.} & 9\phantom{.} & 6\phantom{.} & 4 \\ \cline{2-8}
& 1\phantom{.} & 4\phantom{.} & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7
\end{array}
\qquad\qquad \textit{Answer: } (1419857)_{10}.
$$

<!-- [Vol. 2 | Book Page 324 | PDF Page 336] -->

A reasonably good check on the computations may be had by "casting out nines": The sum of the digits of the decimal number must be congruent modulo $9$ to the alternating sum and difference of the digits of the octal number, with the rightmost digit of the latter given a plus sign. In the example above, we have $1 + 4 + 1 + 9 + 8 + 5 + 7 = 35$, and $1 - 2 + 1 - 5 + 2 - 3 + 5 = -1$; the difference is $36$ (a multiple of $9$). If this test fails, it can be applied to the $k + 1$ leading digits after the $k$th step, and the error can be located using a "binary search" procedure; in other words, we can locate the error by first checking the middle result, then using the same procedure on the first or second half of the calculation, depending on whether the middle result is incorrect or correct.

The "casting-out-nines" process is only about $89$ percent reliable, because there is one chance in nine that two *random* integers will differ by a multiple of nine. An even better check is to convert the answer back to octal by using an inverse method, which we shall now consider.

**Converting decimal integers to octal.** A similar procedure can be used for the opposite conversion: Write down the given decimal number; then at the $k$th step, double the $k$ leading digits using *octal* arithmetic, and *add* these to the $k + 1$ leading digits using *octal* arithmetic. The process terminates in $m$ steps if the given number has $m + 1$ digits.

**Example 2.** Convert $(1419857)_{10}$ to octal.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r}
& 1. & 4\phantom{.} & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 2\phantom{.} & & & & & \\ \cline{2-3}
& 1\phantom{.} & 6. & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 3\phantom{.} & 4\phantom{.} & & & & \\ \cline{2-4}
& 2\phantom{.} & 1\phantom{.} & 5. & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 4\phantom{.} & 3\phantom{.} & 2\phantom{.} & & & \\ \cline{2-5}
& 2\phantom{.} & 6\phantom{.} & 1\phantom{.} & 3. & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 5\phantom{.} & 4\phantom{.} & 2\phantom{.} & 6\phantom{.} & & \\ \cline{2-6}
& 3\phantom{.} & 3\phantom{.} & 5\phantom{.} & 6\phantom{.} & 6. & 5\phantom{.} & 7 \\
+\; & & 6\phantom{.} & 7\phantom{.} & 3\phantom{.} & 5\phantom{.} & 4\phantom{.} & \\ \cline{2-7}
& 4\phantom{.} & 2\phantom{.} & 5\phantom{.} & 2\phantom{.} & 4\phantom{.} & 1. & 7 \\
+\; & 1\phantom{.} & 0\phantom{.} & 5\phantom{.} & 2\phantom{.} & 5\phantom{.} & 0\phantom{.} & 2 \\ \cline{2-8}
& 5\phantom{.} & 3\phantom{.} & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1
\end{array}
\qquad\qquad \textit{Answer: } (5325121)_8.
$$

(Notice that the nonoctal digits $8$ and $9$ enter into this octal computation.) The answer can be checked as discussed above. This method was published by Charles P. Rozier, *IEEE Trans.* **CE-11** (1962), 708–709.

The two procedures just given are essentially Method 1b of the general radix-conversion procedures. Doubling and subtracting in decimal notation is like multiplying by $10 - 2 = 8$; doubling and adding in octal notation is like multiplying by $8 + 2 = 10$. There is a similar method for hexadecimal/decimal conversions, but it is a little more difficult since it involves multiplication by $6$ instead of by $2$.

<!-- [Vol. 2 | Book Page 325 | PDF Page 337] -->

To keep these two methods straight in our minds, it is not hard to remember that we must subtract to go from octal to decimal, since the decimal representation of a number is smaller; similarly we must add to go from decimal to octal. The computations are performed using the radix of the *answer*, not the radix of the given number, otherwise we couldn't get the desired answer.

**Converting fractions.** No equally fast method of converting fractions manually is known. The best way seems to be Method 2a, with doubling and adding or subtracting to simplify the multiplications by $10$ or by $8$. In this case, we reverse the addition-subtraction criterion, adding when we convert to decimal and subtracting when we convert to octal; we also use the radix of the given input number, *not* the radix of the answer, in this computation (see Examples 3 and 4). The process is about twice as hard as the method that we used for integers.

**Example 3.** Convert $(.14159)_{10}$ to octal.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}l}
& .1 & 4 & 1 & 5 & 9 & & & & & & \\
& & 2 & 8 & 3 & 1 & 8 & - & & & & \\ \cline{2-7}
& 1.1 & 3 & 2 & 7 & 2 & & & & & & \\
& & & 2 & 6 & 5 & 4 & 4 & - & & & \\ \cline{2-8}
& & 1.0 & 6 & 1 & 7 & 6 & & & & & \\
& & & & 1 & 2 & 3 & 5 & 2 & - & & \\ \cline{3-9}
& & & 0.4 & 9 & 4 & 0 & 8 & & & & \\
& & & & & 9 & 8 & 8 & 1 & 6 & - & \\ \cline{4-10}
& & & & 3.9 & 5 & 2 & 4 & 6 & & & \\
& & & & & 1 & 9 & 0 & 5 & 2 & 8 & - \\ \cline{5-11}
& & & & & 7.6 & 2 & 1 & 1 & 2 & & \\
& & & & & & 1 & 2 & 4 & 2 & 2 & 4 - \\ \cline{6-12}
& & & & & & 4.9 & 6 & 8 & 9 & 6 &
\end{array}
\qquad \textit{Answer: } (.110374\dots)_8.
$$

**Example 4.** Convert $(.110374)_8$ to decimal.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}l}
& .1 & 1 & 0 & 3 & 7 & 4 & & & & & \\
& & 2 & 2 & 0 & 7 & 7 & 0 & + & & & \\ \cline{2-8}
& 1.3 & 2 & 4 & 7 & 3 & 0 & & & & & \\
& & & 6 & 5 & 1 & 6 & 6 & 0 & + & & \\ \cline{2-9}
& & 4.1 & 2 & 1 & 1 & 6 & 0 & & & & \\
& & & & 2 & 4 & 2 & 3 & 4 & 0 & + & \\ \cline{3-10}
& & & 1.4 & 5 & 4 & 1 & 4 & 0 & & & \\
& & & & 1 & 1 & 3 & 0 & 3 & 0 & 0 & + \\ \cline{4-11}
& & & & 5.6 & 7 & 1 & 7 & 0 & 0 & & \\
& & & & & 1 & 5 & 6 & 3 & 6 & 0 & 0 + \\ \cline{5-12}
& & & & & 8.5 & 0 & 2 & 6 & 0 & 0 & \\
& & & & & & 1 & 2 & 0 & 5 & 4 & 0\ 0 + \\ \cline{6-12}
& & & & & & 6.2 & 3 & 3 & 4 & 0 & 0
\end{array}
\qquad \textit{Answer: } (.141586\dots)_{10}.
$$

<!-- [Vol. 2 | Book Page 326 | PDF Page 338] -->

**D. Floating point conversion.** When floating point values are to be converted, it is necessary to deal with both the exponent and the fraction parts simultaneously, since conversion of the exponent will affect the fraction part. Given the number $f \cdot 2^e$ to be converted to decimal, we may express $2^e$ in the form $F \cdot 10^E$ (usually by means of auxiliary tables), and then convert $Ff$ to decimal. Alternatively, we can multiply $e$ by $\log_{10} 2$ and round this to the nearest integer $E$; then divide $f \cdot 2^e$ by $10^E$ and convert the result. Conversely, given the number $F \cdot 10^E$ to be converted to binary, we may convert $F$ and then multiply it by the floating point number $10^E$ (again by using auxiliary tables). Obvious techniques can be used to reduce the maximum size of the auxiliary tables by using several multiplications and/or divisions, although this can cause rounding errors to propagate. Exercise 17 considers the minimization of error.

**E. Multiple-precision conversion.** When converting extremely long numbers, it is most convenient to start by converting blocks of digits, which can be handled by single-precision techniques, and then to combine these blocks by using simple multiple-precision techniques. For example, suppose that $10^n$ is the highest power of $10$ less than the computer word size. Then:

- **a)** To convert a multiple-precision *integer* from binary to decimal, divide it repeatedly by $10^n$ (thus converting from binary to radix $10^n$ by Method 1a). Single-precision operations will give the $n$ decimal digits for each place of the radix-$10^n$ representation.
- **b)** To convert a multiple-precision *fraction* from binary to decimal, proceed similarly, multiplying by $10^n$ (that is, using Method 2a with $B = 10^n$).
- **c)** To convert a multiple-precision integer from decimal to binary, convert blocks of $n$ digits first; then use Method 1b to convert from radix $10^n$ to binary.
- **d)** To convert a multiple-precision fraction from decimal to binary, convert first to radix $10^n$ as in (c), then use Method 2b.

**F. History and Bibliography.** Radix-conversion techniques implicitly originated in ancient problems dealing with weights, measures, and currencies, where mixed-radix systems were generally involved. Auxiliary tables were usually prepared to help people make the conversions. During the seventeenth century, when sexagesimal fractions were being supplanted by decimal fractions, it was necessary to convert between the two systems in order to use existing books of astronomical tables; a systematic method to transform fractions from radix $60$ to radix $10$ and vice versa was given in the 1667 edition of William Oughtred's *Clavis Mathematicæ*, Chapter 6, Section 18. (This material was not present in the original 1631 edition of Oughtred's book.) Conversion rules had already been given by al-Kāshī of Samarkand in his *Key to Arithmetic* (1427), where Methods 1a, 1b, and 2a are clearly explained [*Istoriko-Mat. Issled.* **7** (1954), 126–135], but his work was unknown in Europe. The 18th century American mathematician Hugh Jones used the words "octavation" and "decimation" to describe octal/decimal conversions, but his methods were not as clever as his terminology. A. M. Legendre [*Théorie des Nombres* (Paris: 1798), 229] noted

<!-- [Vol. 2 | Book Page 327 | PDF Page 339] -->

that positive integers may be conveniently converted to binary form if they are repeatedly divided by $64$.

In 1946, H. H. Goldstine and J. von Neumann gave prominent consideration to radix conversion in their classic memoir, *Planning and Coding Problems for an Electronic Computing Instrument*, because it was necessary to justify the use of binary arithmetic; see John von Neumann, *Collected Works* **5** (New York: Macmillan, 1963), 127–142. Another early discussion of radix conversion on binary computers was published by F. Koons and S. Lubkin, *Math. Comp.* **3** (1949), 427–431, who suggested a rather unusual method. The first discussion of floating point conversion was given somewhat later by F. L. Bauer and K. Samelson [*Zeit. für angewandte Math. und Physik* **4** (1953), 312–316].

The following articles are, similarly, of historic interest: A note by G. T. Lake [*CACM* **5** (1962), 468–469] mentioned some hardware techniques for conversion and gave clear examples. A. H. Stroud and D. Secrest [*Comp. J.* **6** (1963), 62–66] discussed conversion of multiple-precision floating point numbers. The conversion of *unnormalized* floating point numbers, preserving the amount of "significance" implied by the representation, was discussed by H. Kanner [*JACM* **12** (1965), 242–246] and by N. Metropolis and R. L. Ashenhurst [*Math. Comp.* **19** (1965), 435–441]. See also K. Sikdar, *Sankhyā* **B30** (1968), 315–334, and the references cited in his paper.

Detailed subroutines for formatted input and output of integers and floating point numbers in the C programming language have been given by P. J. Plauger in *The Standard C Library* (Prentice–Hall, 1992), 301–331.

## EXERCISES

**► 1.** $[25]$ Generalize Method 1b so that it works with arbitrary mixed-radix notations, converting

$$
a_m b_{m-1}\dots b_1 b_0 + \dots + a_1 b_0 + a_0 \quad \text{into} \quad A_M B_{M-1}\dots B_1 B_0 + \dots + A_1 B_0 + A_0,
$$

where $0 \le a_j < b_j$ and $0 \le A_J < B_J$ for $0 \le j < m$ and $0 \le J < M$.

Give an example of your generalization by manually converting "3 days, 9 hours, 12 minutes, and 37 seconds" into long tons, hundredweights, stones, pounds, and ounces. (Let one second equal one ounce. The British system of weights has $\text{1 stone} = \text{14 pounds}$, $\text{1 hundredweight} = \text{8 stone}$, $\text{1 long ton} = \text{20 hundredweight}$.) In other words, let $b_0 = 60$, $b_1 = 60$, $b_2 = 24$, $m = 3$, $B_0 = 16$, $B_1 = 14$, $B_2 = 8$, $B_3 = 20$, $M = 4$; the problem is to find $A_4, \dots, A_0$ in the proper ranges such that $3b_2 b_1 b_0 + 9b_1 b_0 + 12b_0 + 37 = A_4 B_3 B_2 B_1 B_0 + A_3 B_2 B_1 B_0 + A_2 B_1 B_0 + A_1 B_0 + A_0$, using a systematic method that generalizes Method 1b. (All arithmetic is to be done in a mixed-radix system.)

**2.** $[25]$ Generalize Method 1a so that it works with mixed-radix notations, as in exercise 1, and give an example of your generalization by manually solving the same conversion problem stated in exercise 1.

**► 3.** $[25]$ (D. Taranto.) When fractions are being converted, there is no obvious way to decide how many digits to give in the answer. Design a simple generalization of Method 2a that, given two positive radix-$b$ fractions $u$ and $\epsilon$ between $0$ and $1$, converts $u$ to a rounded radix-$B$ equivalent $U$ that has just enough places $M$ to the right of the radix

<!-- [Vol. 2 | Book Page 328 | PDF Page 340] -->

point to ensure that $|U - u| < \epsilon$. (In particular if $u$ is a multiple of $b^{-m}$ and $\epsilon = b^{-m}/2$, the value of $U$ will have just enough digits so that $u$ can be recomputed exactly, given $U$ and $m$. Note that $M$ might be zero; for example, if $\epsilon \le \frac{1}{2}$ and $u > 1 - \epsilon$, the proper answer is $U = 1$.)

**4.** $[M21]$ (a) Prove that every real number with a terminating *binary* representation also has a terminating *decimal* representation. (b) Find a simple condition on the positive integers $b$ and $B$ that is satisfied if and only if every real number that has a terminating radix-$b$ representation also has a terminating radix-$B$ representation.

**5.** $[M20]$ Show that program (4) would still work if the instruction "`LDX =10^n=`" were replaced by "`LDX =c=`" for certain other constants $c$.

**6.** $[30]$ Discuss using Methods 1a, 1b, 2a, and 2b when $b$ or $B$ is $-2$.

**7.** $[M18]$ Given that $0 < \alpha \le x \le \alpha + 1/w$ and $0 \le u \le w$, where $u$ is an integer, prove that $\lfloor ux \rfloor$ is equal to either $\lfloor \alpha u \rfloor$ or $\lfloor \alpha u \rfloor + 1$. Furthermore $\lfloor ux \rfloor = \lfloor \alpha u \rfloor$ exactly, if $u < \alpha w$ and $\alpha^{-1}$ is an integer.

**8.** $[24]$ Write a `MIX` program analogous to (1) that uses (5) and includes no division instructions.

**► 9.** $[M29]$ The purpose of this exercise is to compute $\lfloor u/10 \rfloor$ and $u \bmod 10$ with binary shifting, masking, and addition operations only, when $u$ is a nonnegative integer. Let $k$ be a fixed integer $\ge 2$, and consider the computation

$$
\begin{gathered}
v \leftarrow u + 1,\ v \leftarrow v + \left\lfloor\frac{v}{2}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{16}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{256}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{2^{2^k}}\right\rfloor; \\[4pt]
q \leftarrow \left\lfloor\frac{v}{16}\right\rfloor,\ r \leftarrow v \bmod 16,\ r \leftarrow r + \left\lfloor\frac{r}{4}\right\rfloor,\ r \leftarrow \left\lfloor\frac{r}{2}\right\rfloor.
\end{gathered}
$$

What is the smallest positive integer $u$ such that $q \ne \lfloor u/10 \rfloor$ or $r \ne u \bmod 10$?

**10.** $[22]$ Table 1 shows how a binary-coded decimal number can be doubled by using various shifting, extracting, and addition operations on a binary computer. Give an analogous method that computes *half* of a binary-coded decimal number (throwing away the remainder if the number is odd).

**11.** $[16]$ Convert $(57721)_8$ to decimal.

**► 12.** $[22]$ Invent a rapid pencil-and-paper method for converting integers from ternary notation to decimal, and illustrate your method by converting $(1212011210210)_3$ into decimal. How would you go from decimal to ternary?

**► 13.** $[25]$ Assume that locations $\mathtt{U} + 1, \mathtt{U} + 2, \dots, \mathtt{U} + m$ contain a multiple-precision fraction $(.u_{-1}u_{-2}\dots u_{-m})_b$, where $b$ is the word size of `MIX`. Write a `MIX` routine that converts this fraction to decimal notation, truncating it to $180$ decimal digits. The answer should be printed on two lines, with the digits grouped into $20$ blocks of nine each separated by blanks. (Use the `CHAR` instruction.)

**► 14.** $[M27]$ (A. Schönhage.) The text's method of converting multiple-precision integers requires an execution time of order $n^2$ to convert an $n$-place integer, when $n$ is large. Show that it is possible to convert $n$-digit decimal integers into binary notation in $O(M(n)\log n)$ steps, where $M(n)$ is an upper bound on the number of steps needed to multiply $n$-bit binary numbers that satisfies the "smoothness condition" $M(2n) \ge 2M(n)$.

**15.** $[M47]$ Can the upper bound on the time to convert large integers given in the preceding exercise be substantially lowered? (See exercise 4.3.3–12.)

<!-- [Vol. 2 | Book Page 329 | PDF Page 341] -->

**16.** $[41]$ Construct a fast linear iterative array for radix conversion from decimal to binary (see Section 4.3.3E).

**17.** $[M40]$ Design "ideal" floating point conversion subroutines, taking $p$-digit decimal numbers into $P$-digit binary numbers and vice versa, in both cases producing a true rounded result in the sense of Section 4.2.2.

**18.** $[HM34]$ (David W. Matula.) Let $\operatorname{round}_b(u, p)$ be the function of $b$, $u$, and $p$ that represents the best $p$-digit base $b$ floating point approximation to $u$, in the sense of Section 4.2.2. Under the assumption that $\log_B b$ is irrational and that the range of exponents is unlimited, prove that

$$
u = \operatorname{round}_b(\operatorname{round}_B(u, P), p)
$$

holds for all $p$-digit base $b$ floating point numbers $u$ if and only if $B^{P-1} \ge b^p$. (In other words, an "ideal" input conversion of $u$ into an independent base $B$, followed by an "ideal" output conversion of this result, will always yield $u$ again if and only if the intermediate precision $P$ is suitably large, as specified by the formula above.)

**19.** $[M23]$ Let the decimal number $u = (u_7 \dots u_1 u_0)_{10}$ be represented as the binary-coded decimal number $U = (u_7 \dots u_1 u_0)_{16}$. Find appropriate constants $c_i$ and masks $m_i$ so that the operation $U \leftarrow U - c_i(U \wedge m_i)$, repeated for $i = 1, 2, 3$, will convert $U$ to the binary representation of $u$, where "$\wedge$" denotes extraction (bitwise `AND`).
