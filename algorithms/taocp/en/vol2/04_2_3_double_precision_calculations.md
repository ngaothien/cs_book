<!-- [Vol. 2 | Book Page 246 | PDF Page 258] -->

## \*4.2.3. Double-Precision Calculations

Up to now we have considered "single-precision" floating point arithmetic, which essentially means that the floating point values we have dealt with can be stored in a single machine word. When single-precision floating point arithmetic does not yield sufficient accuracy for a given application, the precision can be increased by suitable programming techniques that use two or more words of memory to represent each number.

Although we shall discuss the general question of high-precision calculations in Section 4.3, it is appropriate to give a separate discussion of double-precision here. Special techniques apply to double precision that are comparatively inappropriate for higher precisions; and double precision is a reasonably important topic in its own right, since it is the first step beyond single precision and it is applicable to many problems that do not require extremely high precision.

> 🚧 *Well, that paragraph was true when the author wrote the first edition of this book in the 1960s. But computers have evolved in such a way that the old motivations for double-precision floating point have mostly disappeared; the present section is therefore primarily of historical interest. In the planned fourth edition of this book, Section 4.2.1 will be renamed "Normalized Calculations," and the present Section 4.2.3 will be replaced by a discussion of "Exceptional Numbers." The new material will focus on special aspects of ANSI/IEEE Standard 754: denormal numbers, and the so-called NaNs that represent infinite, undefined, or otherwise unusual quantities. (See the references at the end of Section 4.2.1.) Meanwhile, let us take one last look at the older ideas, in order to see what lessons they can still teach us.*

Double-precision calculations are almost always required for floating point rather than fixed point arithmetic, except perhaps in statistical work where fixed point double-precision is commonly used to calculate sums of squares and cross products; since fixed point versions of double-precision arithmetic are simpler than floating point versions, we shall confine our discussion here to the latter.

Double precision is quite frequently desired not only to extend the precision of the fraction parts of floating point numbers, but also to increase the range of the exponent part. Thus we shall deal in this section with the following two-word format for double-precision floating point numbers in the $\mathtt{MIX}$ computer:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & e & e & f & f & f \\
\hline
\end{array}
\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
\phantom{\pm} & f & f & f & f & f \\
\hline
\end{array}\,. \tag{1}$$

Here two bytes are used for the exponent and eight bytes are used for the fraction. The exponent is "excess $b^2/2$," where $b$ is the byte size. The sign will appear in the most significant word; it is convenient to ignore the sign of the other word completely.

Our discussion of double-precision arithmetic will be quite machine-oriented, because it is only by studying the problems involved in coding these routines that a person can properly appreciate the subject. A careful study of the $\mathtt{MIX}$ programs below is therefore essential to the understanding of the material.

<!-- [Vol. 2 | Book Page 247 | PDF Page 259] -->

In this section we shall depart from the idealistic goals of accuracy stated in the previous two sections; our double-precision routines will *not* round their results, and a little bit of error will sometimes be allowed to creep in. Users dare not trust these routines too much. There was ample reason to squeeze out every possible drop of accuracy in the single-precision case, but now we face a different situation: (a) The extra programming required to ensure true double-precision rounding in all cases is considerable; fully accurate routines would take, say, twice as much space and half again as much more time. It was comparatively easy to make our single-precision routines perfect, but double precision brings us face to face with our machine's limitations. A similar situation occurs with respect to other floating point subroutines; we can't expect the cosine routine to compute $\operatorname{round}(\cos x)$ exactly for all $x$, since that turns out to be virtually impossible. Instead, the cosine routine should provide the best relative error it can achieve with reasonable speed, for all reasonable values of $x$. Of course, the designer of the routine should try to make the computed function satisfy simple mathematical laws whenever possible—for example,

$$\operatorname{\text{◯}\mkern-14mu\scriptstyle\cos}(-x) = \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x; \qquad \bigl\lvert \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x \bigr\rvert \le 1; \qquad \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} x \ge \operatorname{\text{◯}\mkern-14mu\scriptstyle\cos} y \text{ for } 0 \le x \le y < \pi.$$

(b) Single-precision arithmetic is a "staple food" that everybody who wants to employ floating point arithmetic must use, but double precision is usually for situations where such clean results aren't as important. The difference between seven- and eight-place accuracy can be noticeable, but we rarely care about the difference between 15- and 16-place accuracy. Double precision is most often used for intermediate steps during the calculation of single-precision results; its full potential isn't needed. (c) It will be instructive for us to analyze these procedures in order to see how inaccurate they can be, since they typify the types of short cuts generally taken in bad single-precision routines (see exercises 7 and 8).

Let us now consider addition and subtraction operations from this standpoint. Subtraction is, of course, converted to addition by changing the sign of the second operand. Addition is performed by separately adding together the least-significant halves and the most-significant halves, propagating "carries" appropriately.

A difficulty arises, however, since we are doing signed-magnitude arithmetic: it is possible to add the least-significant halves and to get the wrong sign (namely, when the signs of the operands are opposite and the least-significant half of the smaller operand is bigger than the least-significant half of the larger operand). The simplest solution is to anticipate the correct sign; so in step A2 of Algorithm 4.2.1A we will now assume not only that $e_u \ge e_v$ but also that $\lvert u \rvert \ge \lvert v \rvert$. Then we can be sure that the final sign will be the sign of $u$. In other respects, double-precision addition is very much like its single-precision counterpart, except that everything needs to be done twice.

**Program A** (*Double-precision addition*). The subroutine $\mathtt{DFADD}$ adds a double-precision floating point number $v$, having the form (1), to a double-precision

<!-- [Vol. 2 | Book Page 248 | PDF Page 260] -->

floating point number $u$, assuming that $v$ is initially in $\text{rAX}$ (registers A and X), and that $u$ is initially stored in locations $\mathtt{ACC}$ and $\mathtt{ACCX}$. The answer appears both in $\text{rAX}$ and in $(\mathtt{ACC}, \mathtt{ACCX})$. The subroutine $\mathtt{DFSUB}$ subtracts $v$ from $u$ under the same conventions.

Both input operands are assumed to be normalized, and the answer is normalized. The last portion of this program is a double-precision normalization procedure that is used by other subroutines of this section. Exercise 5 shows how to improve the program significantly.

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *01* | `ABS` | `EQU` | `1:5` | Field definition for absolute value |
| *02* | `SIGN` | `EQU` | `0:0` | Field definition for sign |
| *03* | `EXPD` | `EQU` | `1:2` | Double-precision exponent field |
| *04* | `DFSUB` | `STA` | `TEMP` | Double-precision subtraction: |
| *05* | | `LDAN` | `TEMP` | Change sign of $v$. |
| *06* | `DFADD` | `STJ` | `EXITDF` | Double-precision addition: |
| *07* | | `CMPA` | `ACC(ABS)` | Compare $\lvert v \rvert$ with $\lvert u \rvert$. |
| *08* | | `JG` | `1F` | |
| *09* | | `JL` | `2F` | |
| *10* | | `CMPX` | `ACCX(ABS)` | |
| *11* | | `JLE` | `2F` | |
| *12* | `1H` | `STA` | `ARG` | If $\lvert v \rvert > \lvert u \rvert$, interchange $u \leftrightarrow v$. |
| *13* | | `STX` | `ARGX` | |
| *14* | | `LDA` | `ACC` | |
| *15* | | `LDX` | `ACCX` | |
| *16* | | `ENT1` | `ACC` | ($\mathtt{ACC}$ and $\mathtt{ACCX}$ are in consecutive |
| *17* | | `MOVE` | `ARG(2)` | $\qquad$ locations.) |
| *18* | `2H` | `STA` | `TEMP` | |
| *19* | | `LD1N` | `TEMP(EXPD)` | $\text{rI1} \leftarrow -e_v$. |
| *20* | | `LD2` | `ACC(EXPD)` | $\text{rI2} \leftarrow e_u$. |
| *21* | | `INC1` | `0,2` | $\text{rI1} \leftarrow e_u - e_v$. |
| *22* | | `SLAX` | `2` | Remove exponent. |
| *23* | | `SRAX` | `1,1` | Scale right. |
| *24* | | `STA` | `ARG` | $0\ v_1\ v_2\ v_3\ v_4$ |
| *25* | | `STX` | `ARGX` | $\qquad\qquad\qquad v_5\ v_6\ v_7\ v_8\ v_9$ |
| *26* | | `STA` | `ARGX(SIGN)` | Store true sign of $v$ in both halves. |
| *27* | | `LDA` | `ACC` | (We know that $u$ has the sign of the answer.) |
| *28* | | `LDX` | `ACCX` | $\text{rAX} \leftarrow u$. |
| *29* | | `SLAX` | `2` | Remove exponent. |
| *30* | | `STA` | `ACC` | $u_1\ u_2\ u_3\ u_4\ u_5$ |
| *31* | | `SLAX` | `4` | |
| *32* | | `ENTX` | `1` | |
| *33* | | `STX` | `EXPO` | $\mathtt{EXPO} \leftarrow 1$ (see below). |
| *34* | | `SRC` | `1` | $1\ u_5\ u_6\ u_7\ u_8$ |
| *35* | | `STA` | `1F(SIGN)` | A trick, see comments in text. |
| *36* | | `ADD` | `ARGX(0:4)` | Add $0\ v_5\ v_6\ v_7\ v_8$. |
| *37* | | `SRAX` | `4` | |
| *38* | `1H` | `DECA` | `1` | Recover from inserted 1. (Sign varies) |
| *39* | | `ADD` | `ACC(0:4)` | Add most significant halves. |
| *40* | | `ADD` | `ARG` | (Overflow cannot occur) |

<!-- [Vol. 2 | Book Page 249 | PDF Page 261] -->

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *41* | `DNORM` | `JANZ` | `1F` | Normalization routine: |
| *42* | | `JXNZ` | `1F` | $f_w$ in $\text{rAX}$, $e_w = \mathtt{EXPO} + \text{rI2}$. |
| *43* | `DZERO` | `STA` | `ACC` | If $f_w = 0$, set $e_w \leftarrow 0$. |
| *44* | | `JMP` | `9F` | |
| *45* | `2H` | `SLAX` | `1` | Normalize to the left. |
| *46* | | `DEC2` | `1` | |
| *47* | `1H` | `CMPA` | `=0=(1:1)` | Is the leading byte zero? |
| *48* | | `JE` | `2B` | |
| *49* | | `SRAX` | `2` | (Rounding omitted) |
| *50* | | `STA` | `ACC` | |
| *51* | | `LDA` | `EXPO` | Compute final exponent. |
| *52* | | `INCA` | `0,2` | |
| *53* | | `JAN` | `EXPUND` | Is it negative? |
| *54* | | `STA` | `ACC(EXPD)` | |
| *55* | | `CMPA` | `=1(3:3)=` | Is it more than two bytes? |
| *56* | | `JL` | `8F` | |
| *57* | `EXPOVD` | `HLT` | `20` | |
| *58* | `EXPUND` | `HLT` | `10` | |
| *59* | `8H` | `LDA` | `ACC` | Bring answer into $\text{rA}$. |
| *60* | `9H` | `STX` | `ACCX` | |
| *61* | `EXITDF` | `JMP` | `*` | Exit from subroutine. |
| *62* | `ARG` | `CON` | `0` | |
| *63* | `ARGX` | `CON` | `0` | |
| *64* | `ACC` | `CON` | `0` | Floating point accumulator |
| *65* | `ACCX` | `CON` | `0` | |
| *66* | `EXPO` | `CON` | `0` | Part of "raw exponent" $\quad\blacksquare$ |

When the least-significant halves are added together in this program, an extra digit "1" is inserted at the left of the word that is known to have the correct sign. After the addition, this byte can be 0, 1, or 2, depending on the circumstances, and all three cases are handled simultaneously in this way. (Compare this with the rather cumbersome method of complementation that is used in Program 4.2.1A.)

It is worth noting that register A can be zero after the instruction on line 40 has been performed; and, because of the way $\mathtt{MIX}$ defines the sign of a zero result, the accumulator contains the correct sign that is to be attached to the result if register X is nonzero. If lines 39 and 40 were interchanged, the program would be incorrect, even though both instructions are "$\mathtt{ADD}$"!

Now let us consider double-precision multiplication. The product has four components, shown schematically in Fig. 4. Since we need only the leftmost eight bytes, it is convenient to ignore the digits to the right of the vertical line in the diagram; in particular, we need not even compute the product of the two least-significant halves.

**Program M** (*Double-precision multiplication*). The input and output conventions for this subroutine are the same as for Program A.

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *01* | `BYTE` | `EQU` | `1(4:4)` | Byte size |
| *02* | `QQ` | `EQU` | `BYTE*BYTE/2` | Excess of double-precision exponent |

<!-- [Vol. 2 | Book Page 250 | PDF Page 262] -->

![Fig. 4. Double-precision multiplication of eight-byte fraction parts.](../../assets/vol2/fig4_double_precision_mult.png)

$$\begin{array}{r@{\;}c@{\;}r@{\;}l}
& u\ u\ u\ u\ u & u\ u\ u\ 0\ 0 &= u_m + \epsilon u_l \\
& v\ v\ v\ v\ v & v\ v\ v\ 0\ 0 &= v_m + \epsilon v_l \\
\cline{2-3}
\multicolumn{1}{r|}{} & x\ x\ x\ x\ x & x\ 0\ 0\ 0\ 0 &= \epsilon^2 u_l \times v_l \\
\multicolumn{1}{r|}{x\ x\ x\ x} & x\ \ \ x\ x\ x\ 0\ 0 & &= \epsilon u_m \times v_l \\
\multicolumn{1}{r|}{x\ x\ x\ x} & x\ \ \ x\ x\ x\ 0\ 0 & &= \epsilon u_l \times v_m \\
\multicolumn{1}{r|}{x\ x\ x\ x\ x\ \ \ \ x\ x\ x\ x} & x\phantom{\ \ \ x\ x\ x\ 0\ 0} & &= u_m \times v_m \\
\hline
\multicolumn{1}{r|}{w\ w\ w\ w\ w\ \ \ \ w\ w\ w\ w} & w\ \ \ w\ w\ w\ w\ w & w\ 0\ 0\ 0\ 0 &
\end{array}$$

**Fig. 4.** Double-precision multiplication of eight-byte fraction parts.

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *03* | `DFMUL` | `STJ` | `EXITDF` | Double-precision multiplication: |
| *04* | | `STA` | `TEMP` | |
| *05* | | `SLAX` | `2` | Remove exponent. |
| *06* | | `STA` | `ARG` | $v_m$ |
| *07* | | `STX` | `ARGX` | $v_l$ |
| *08* | | `LDA` | `TEMP(EXPD)` | |
| *09* | | `ADD` | `ACC(EXPD)` | |
| *10* | | `STA` | `EXPO` | $\mathtt{EXPO} \leftarrow e_u + e_v$. |
| *11* | | `ENT2` | `-QQ` | $\text{rI2} \leftarrow -\mathtt{QQ}$. |
| *12* | | `LDA` | `ACC` | |
| *13* | | `LDX` | `ACCX` | |
| *14* | | `SLAX` | `2` | Remove exponent. |
| *15* | | `STA` | `ACC` | $u_m$ |
| *16* | | `STX` | `ACCX` | $u_l$ |
| *17* | | `MUL` | `ARGX` | $u_m \times v_l$ |
| *18* | | `STA` | `TEMP` | |
| *19* | | `LDA` | `ARG(ABS)` | |
| *20* | | `MUL` | `ACCX(ABS)` | $\lvert v_m \times u_l \rvert$ |
| *21* | | `SRA` | `1` | $0\ x\ x\ x\ x$ |
| *22* | | `ADD` | `TEMP(1:4)` | (Overflow cannot occur) |
| *23* | | `STA` | `TEMP` | |
| *24* | | `LDA` | `ARG` | |
| *25* | | `MUL` | `ACC` | $v_m \times u_m$ |
| *26* | | `STA` | `TEMP(SIGN)` | Store true sign of result. |
| *27* | | `STA` | `ACC` | Now prepare to add all the |
| *28* | | `STX` | `ACCX` | $\qquad$ partial products together. |
| *29* | | `LDA` | `ACCX(0:4)` | $0\ x\ x\ x\ x$ |
| *30* | | `ADD` | `TEMP` | (Overflow cannot occur) |
| *31* | | `SRAX` | `4` | |
| *32* | | `ADD` | `ACC` | (Overflow cannot occur) |
| *33* | | `JMP` | `DNORM` | Normalize and exit. $\quad\blacksquare$ |

Notice the careful treatment of signs in this program, and note also the fact that the range of exponents makes it impossible to compute the final exponent using an index register. Program M is perhaps too slipshod in accuracy, since it uses only the information to the left of the vertical line in Fig. 4; this can make the least significant byte as much as 2 in error. A little more accuracy can be achieved as discussed in exercise 4.

<!-- [Vol. 2 | Book Page 251 | PDF Page 263] -->

Double-precision floating division is the most difficult routine, or at least the most frightening prospect we have encountered so far in this chapter. Actually, it is not terribly complicated, once we see how to do it; let us write the numbers to be divided in the form $(u_m + \epsilon u_l)/(v_m + \epsilon v_l)$, where $\epsilon$ is the reciprocal of the word size of the computer, and where $v_m$ is assumed to be normalized. The fraction can now be expanded as follows:

$$\begin{aligned}
\frac{u_m + \epsilon u_l}{v_m + \epsilon v_l} &= \frac{u_m + \epsilon u_l}{v_m} \left(\frac{1}{1 + \epsilon(v_l / v_m)}\right) \\
&= \frac{u_m + \epsilon u_l}{v_m} \left(1 - \epsilon\left(\frac{v_l}{v_m}\right) + \epsilon^2\left(\frac{v_l}{v_m}\right)^2 - \dots\right).
\end{aligned} \tag{2}$$

Since $0 \le \lvert v_l \rvert < 1$ and $1/b \le \lvert v_m \rvert < 1$, we have $\lvert v_l / v_m \rvert < b$, and the error from dropping terms involving $\epsilon^2$ can be disregarded. Our method therefore is to compute $w_m + \epsilon w_l = (u_m + \epsilon u_l)/v_m$, and then to subtract $\epsilon$ times $w_m v_l / v_m$ from the result.

In the following program, lines 27–32 do the lower half of a double-precision addition, using another method for forcing the appropriate sign as an alternative to the trick of Program A.

**Program D** (*Double-precision division*). This program adheres to the same conventions as Programs A and M.

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *01* | `DFDIV` | `STJ` | `EXITDF` | Double-precision division: |
| *02* | | `JOV` | `OFLO` | Ensure that overflow is off. |
| *03* | | `STA` | `TEMP` | |
| *04* | | `SLAX` | `2` | Remove exponent. |
| *05* | | `STA` | `ARG` | $v_m$ |
| *06* | | `STX` | `ARGX` | $v_l$ |
| *07* | | `LDA` | `ACC(EXPD)` | |
| *08* | | `SUB` | `TEMP(EXPD)` | |
| *09* | | `STA` | `EXPO` | $\mathtt{EXPO} \leftarrow e_u - e_v$. |
| *10* | | `ENT2` | `QQ+1` | $\text{rI2} \leftarrow \mathtt{QQ} + 1$. |
| *11* | | `LDA` | `ACC` | |
| *12* | | `LDX` | `ACCX` | |
| *13* | | `SLAX` | `2` | Remove exponent. |
| *14* | | `SRAX` | `1` | (See Algorithm 4.2.1M) |
| *15* | | `DIV` | `ARG` | If overflow, it is detected below. |
| *16* | | `STA` | `ACC` | $w_m$ |
| *17* | | `SLAX` | `5` | Use remainder in further division. |
| *18* | | `DIV` | `ARG` | |
| *19* | | `STA` | `ACCX` | $\pm w_l$ |
| *20* | | `LDA` | `ARGX(1:4)` | |
| *21* | | `ENTX` | `0` | |
| *22* | | `DIV` | `ARG(ABS)` | $\text{rA} \leftarrow \lfloor \lvert b^4 v_l / v_m \rvert \rfloor / b^5$. |
| *23* | | `JOV` | `DVZROD` | Did division cause overflow? |
| *24* | | `MUL` | `ACC(ABS)` | $\text{rAX} \leftarrow \lvert w_m v_l / b v_m \rvert$, approximately. |
| *25* | | `SRAX` | `4` | Multiply by $b$, and save |
| *26* | | `SLC` | `5` | $\qquad$ the leading byte in $\text{rX}$. |

<!-- [Vol. 2 | Book Page 252 | PDF Page 264] -->

| Line | Loc | OP | ADDRESS | Comment |
|---:|:---|:---|:---|:---|
| *27* | | `SUB` | `ACCX(ABS)` | Subtract $\lvert w_l \rvert$. |
| *28* | | `DECA` | `1` | Force minus sign. |
| *29* | | `SUB` | `WM1` | |
| *30* | | `JOV` | `*+2` | If no overflow, carry one more |
| *31* | | `INCX` | `1` | $\qquad$ to upper half. |
| *32* | | `SLC` | `5` | (Now $\text{rA} \le 0$) |
| *33* | | `ADD` | `ACC(ABS)` | $\text{rA} \leftarrow \lvert w_m \rvert - \lvert \text{rA} \rvert$. |
| *34* | | `STA` | `ACC(ABS)` | (Now $\text{rA} \ge 0$) |
| *35* | | `LDA` | `ACC` | $\text{rA} \leftarrow w_m$ with correct sign. |
| *36* | | `JMP` | `DNORM` | Normalize and exit. |
| *37* | `DVZROD` | `HLT` | `30` | Unnormalized or zero divisor |
| *38* | `1H` | `EQU` | `1(1:1)` | |
| *39* | `WM1` | `CON` | `1B-1,BYTE-1(1:1)` | Word size minus one $\quad\blacksquare$ |

Here is a table of the approximate average computation times for these double-precision subroutines, compared to the single-precision subroutines that appear in Section 4.2.1:

| Operation | Single precision | Double precision |
|:---|:---:|:---:|
| Addition | $45.5u$ | $84u$ |
| Subtraction | $49.5u$ | $88u$ |
| Multiplication | $48u$ | $109u$ |
| Division | $52u$ | $126.5u$ |

For extension of the methods of this section to triple-precision floating point fraction parts, see Y. Ikebe, *CACM* **8** (1965), 175–177.

## EXERCISES

**1.** [*16*] Try the double-precision division technique by hand, with $\epsilon = \frac{1}{1000}$, when dividing $180000$ by $314159$. (Thus, let $(u_m, u_l) = (.180, .000)$ and $(v_m, v_l) = (.314, .159)$, and find the quotient using the method suggested in the text following (2).)

**2.** [*20*] Would it be a good idea to insert the instruction "`ENTX 0`" between lines 30 and 31 of Program M, in order to keep unwanted information left over in register X from interfering with the accuracy of the results?

**3.** [*M20*] Explain why overflow cannot occur during Program M.

**4.** [*22*] How should Program M be changed so that extra accuracy is achieved, essentially by moving the vertical line in Fig. 4 over to the right one position? Specify all changes that are required, and determine the difference in execution time caused by these changes.

► **5.** [*24*] How should Program A be changed so that extra accuracy is achieved, essentially by working with a nine-byte accumulator instead of an eight-byte accumulator to the right of the radix point? Specify all changes that are required, and determine the difference in execution time caused by these changes.

**6.** [*23*] Assume that the double-precision subroutines of this section and the single-precision subroutines of Section 4.2.1 are being used in the same main program. Write a subroutine that converts a single-precision floating point number into double-precision form (1), and write another subroutine that converts a double-precision floating point

<!-- [Vol. 2 | Book Page 253 | PDF Page 265] -->

number into single-precision form (reporting exponent overflow or underflow if the conversion is impossible).

► **7.** [*M30*] Estimate the accuracy of the double-precision subroutines in this section, by finding bounds $\delta_1$, $\delta_2$, and $\delta_3$ on the relative errors

$$\begin{gathered}
\bigl\lvert \bigl((u \oplus v) - (u + v)\bigr) / (u + v) \bigr\rvert\,, \qquad \bigl\lvert \bigl((u \otimes v) - (u \times v)\bigr) / (u \times v) \bigr\rvert\,, \\
\bigl\lvert \bigl((u \oslash v) - (u / v)\bigr) / (u / v) \bigr\rvert\,.
\end{gathered}$$

**8.** [*M28*] Estimate the accuracy of the "improved" double-precision subroutines of exercises 4 and 5, in the sense of exercise 7.

**9.** [*M42*] T. J. Dekker [*Numer. Math.* **18** (1971), 224–242] has suggested an alternative approach to double precision, based entirely on single-precision floating binary calculations. For example, Theorem 4.2.2C states that $u + v = w + r$, where $w = u \oplus v$ and $r = (u \ominus w) \oplus v$, if $\lvert u \rvert \ge \lvert v \rvert$ and the radix is 2; here $\lvert r \rvert \le \lvert w \rvert / 2^p$, so the pair $(w, r)$ may be considered a double-precision version of $u + v$. To add two such pairs $(u, u') \oplus (v, v')$, where $\lvert u' \rvert \le \lvert u \rvert / 2^p$ and $\lvert v' \rvert \le \lvert v \rvert / 2^p$ and $\lvert u \rvert \ge \lvert v \rvert$, Dekker suggests computing $u + v = w + r$ (exactly), then $s = (r \oplus v') \oplus u'$ (an approximate remainder), and finally returning the value $\bigl(w \oplus s,\, (w \ominus (w \oplus s)) \oplus s\bigr)$.

Study the accuracy and efficiency of this approach when it is used recursively to produce quadruple-precision calculations.
