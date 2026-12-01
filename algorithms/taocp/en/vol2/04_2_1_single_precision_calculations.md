<!-- [Vol. 2 | Book Page 214 | PDF Page 226] -->

## 4.2. FLOATING POINT ARITHMETIC

IN THIS SECTION we shall study the basic principles of arithmetic operations on "floating point" numbers, by analyzing the internal mechanisms underlying such calculations. Perhaps many readers will have little interest in this subject, since their computers either have built-in floating point instructions or their operating systems include suitable subroutines. But, in fact, the material of this section should not merely be the concern of computer-design engineers or of a small clique of people who write library subroutines for new machines; *every* well-rounded programmer ought to have a knowledge of what goes on during the elementary steps of floating point arithmetic. This subject is not at all as trivial as most people think, and it involves a surprising amount of interesting information.

### 4.2.1. Single-Precision Calculations

**A. Floating point notation.** We have discussed "fixed point" notation for numbers in Section 4.1; in such a case the programmer knows where the radix point is assumed to lie in the numbers being manipulated. For many purposes, however, it is considerably more convenient to let the position of the radix point be dynamically variable or "floating" as a program is running, and to carry with each number an indication of its current radix point position. This idea has been used for many years in scientific calculations, especially for expressing very large numbers like Avogadro's number $N = 6.02252 \times 10^{23}$, or very small numbers like Planck's constant $h = 6.6256 \times 10^{-27}\text{ erg sec}$.

In this section we shall work with *base $b$, excess $q$, floating point numbers with $p$ digits*: Such numbers will be represented by pairs of values $(e, f)$, denoting

$$(e, f) = f \times b^{e - q}. \tag{1}$$

Here $e$ is an integer having a specified range, and $f$ is a signed fraction. We will adopt the convention that

$$|f| < 1;$$

in other words, the radix point appears at the left of the positional representation of $f$. More precisely, the stipulation that we have $p$-digit numbers means that $b^p f$ is an integer, and that

$$-b^p < b^p f < b^p. \tag{2}$$

The term "floating binary" implies that $b = 2$, "floating decimal" implies $b = 10$, etc. Using excess-50 floating decimal numbers with 8 digits, we can write, for example,

$$\begin{aligned}
\text{Avogadro's number}\quad N &= (74, +.60225200); \\
\text{Planck's constant}\quad h &= (24, +.66256000).
\end{aligned} \tag{3}$$

The two components $e$ and $f$ of a floating point number are called the *exponent* and the *fraction* parts, respectively. (Other names are occasionally used for this purpose, notably "characteristic" and "mantissa"; but it is an abuse of terminology to call the fraction part a mantissa, since that term has quite a different meaning in connection with logarithms. Furthermore the English word mantissa means "a worthless addition.")

<!-- [Vol. 2 | Book Page 215 | PDF Page 227] -->

The `MIX` computer assumes that its floating point numbers have the form

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\;\pm\; & \;e\; & \;f\; & \;f\; & \;f\; & \;f\; \\
\hline
\end{array}\;. \tag{4}$$

Here we have base $b$, excess $q$, floating point notation with four bytes of precision, where $b$ is the byte size (e.g., $b = 64$ or $b = 100$), and $q$ is equal to $\lfloor \frac{1}{2} b \rfloor$. The fraction part is $\pm\,f\;f\;f\;f$, and $e$ is the exponent, which lies in the range $0 \le e < b$. This internal representation is typical of the conventions in most existing computers, although $b$ is a much larger base than usual.

**B. Normalized calculations.** A floating point number $(e, f)$ is *normalized* if the most significant digit of the representation of $f$ is nonzero, so that

$$1/b \le |f| < 1; \tag{5}$$

or if $f = 0$ and $e$ has its smallest possible value. It is possible to tell which of two normalized floating point numbers has a greater magnitude by comparing the exponent parts first, and then testing the fraction parts only if the exponents are equal.

Most floating point routines now in use deal almost entirely with normalized numbers: Inputs to the routines are assumed to be normalized, and the outputs are always normalized. Under these conventions we lose the ability to represent a few numbers of very small magnitude—for example, the value $(0, .00000001)$ can't be normalized without producing a negative exponent—but we gain in speed, uniformity, and the ability to give relatively simple bounds on the relative error in our computations. (Unnormalized floating point arithmetic is discussed in Section 4.2.2.)

Let us now study the normalized floating point operations in detail. At the same time we can consider the construction of subroutines for these operations, assuming that we have a computer without built-in floating point hardware.

Machine-language subroutines for floating point arithmetic are usually written in a very machine-dependent manner, using many of the wildest idiosyncrasies of the computer at hand. Therefore floating point addition subroutines for two different machines usually bear little superficial resemblance to each other. Yet a careful study of numerous subroutines for both binary and decimal computers reveals that these programs actually have quite a lot in common, and it is possible to discuss the topics in a machine-independent way.

The first (and by far the most difficult!) algorithm we shall discuss in this section is a procedure for floating point addition,

$$(e_u, f_u) \oplus (e_v, f_v) = (e_w, f_w). \tag{6}$$

*Since floating point arithmetic is inherently approximate, not exact, we will use "round" symbols*

$$\oplus, \quad \ominus, \quad \otimes, \quad \oslash$$

*to stand for floating point addition, subtraction, multiplication, and division, respectively, in order to distinguish approximate operations from the true ones.*

<!-- [Vol. 2 | Book Page 216 | PDF Page 228] -->

![Fig. 2. Floating point addition.](../../assets/vol2/fig_4_2_1_2_fp_addition.png)

**Fig. 2.** Floating point addition.

The basic idea involved in floating point addition is fairly simple: Assuming that $e_u \ge e_v$, we take $e_w = e_u$, $f_w = f_u + f_v / b^{e_u - e_v}$ (thereby aligning the radix points for a meaningful addition), and normalize the result. But several situations can arise that make this process nontrivial, and the following algorithm explains the method more precisely.

**Algorithm A** (*Floating point addition*). Given base $b$, excess $q$, $p$-digit, normalized floating point numbers $u = (e_u, f_u)$ and $v = (e_v, f_v)$, this algorithm forms the sum $w = u \oplus v$. The same procedure may be used for floating point subtraction, if $-v$ is substituted for $v$.
- **A1.** [Unpack.] Separate the exponent and fraction parts of the representations of $u$ and $v$.
- **A2.** [Assume $e_u \ge e_v$.] If $e_u < e_v$, interchange $u$ and $v$. (In many cases, it is best to combine step A2 with step A1 or with some of the later steps.)
- **A3.** [Set $e_w$.] Set $e_w \leftarrow e_u$.
- **A4.** [Test $e_u - e_v$.] If $e_u - e_v \ge p + 2$ (large difference in exponents), set $f_w \leftarrow f_u$ and go to step A7. (Actually, since we are assuming that $u$ is normalized, we could terminate the algorithm; but it is occasionally useful to be able to normalize a possibly unnormalized number by adding zero to it.)
- **A5.** [Scale right.] Shift $f_v$ to the right $e_u - e_v$ places; that is, divide it by $b^{e_u - e_v}$. [*Note:* This will be a shift of up to $p + 1$ places, and the next step (which adds $f_u$ to $f_v$) thereby requires an accumulator capable of holding $2p + 1$ base-$b$ digits to the right of the radix point. If such a large accumulator is not available, it is possible to shorten the requirement to $p + 2$ or $p + 3$ places if proper precautions are taken; the details are given in exercise 5.]
- **A6.** [Add.] Set $f_w \leftarrow f_u + f_v$.

<!-- [Vol. 2 | Book Page 217 | PDF Page 229] -->

![Fig. 3. Normalization of (e, f).](../../assets/vol2/fig_4_2_1_3_normalization.png)

**Fig. 3.** Normalization of $(e, f)$.

- **A7.** [Normalize.] (At this point $(e_w, f_w)$ represents the sum of $u$ and $v$, but $|f_w|$ may have more than $p$ digits, and it may be greater than unity or less than $1/b$.) Perform Algorithm N below, to normalize and round $(e_w, f_w)$ into the final answer. $\blacksquare$

**Algorithm N** (*Normalization*). A "raw exponent" $e$ and a "raw fraction" $f$ are converted to normalized form, rounding if necessary to $p$ digits. This algorithm assumes that $|f| < b$.
- **N1.** [Test $f$.] If $|f| \ge 1$ ("fraction overflow"), go to step N4. If $f = 0$, set $e$ to its lowest possible value and go to step N7.
- **N2.** [Is $f$ normalized?] If $|f| \ge 1/b$, go to step N5.
- **N3.** [Scale left.] Shift $f$ to the left by one digit position (that is, multiply it by $b$), and decrease $e$ by 1. Return to step N2.
- **N4.** [Scale right.] Shift $f$ to the right by one digit position (that is, divide it by $b$), and increase $e$ by 1.
- **N5.** [Round.] Round $f$ to $p$ places. (We take this to mean that $f$ is changed to the nearest multiple of $b^{-p}$. It is possible that $(b^p f) \bmod 1 = \frac{1}{2}$ so that there are *two* nearest multiples; if $b$ is even, we change $f$ to the nearest multiple $f'$ of $b^{-p}$ such that $b^p f' + \frac{1}{2} b$ is odd. Further discussion of rounding appears in Section 4.2.2.) It is important to note that this rounding operation can make $|f| = 1$ ("rounding overflow"); in such a case, return to step N4.
- **N6.** [Check $e$.] If $e$ is too large, that is, greater than its allowed range, an *exponent overflow* condition is sensed. If $e$ is too small, an *exponent underflow* condition is sensed. (See the discussion below; since the result cannot be expressed as a normalized floating point number in the required range, special action is necessary.)
- **N7.** [Pack.] Put $e$ and $f$ together into the desired output representation. $\blacksquare$

Some simple examples of floating point addition are given in exercise 4.

<!-- [Vol. 2 | Book Page 218 | PDF Page 230] -->

The following `MIX` subroutines, for addition and subtraction of numbers having the form (4), show how Algorithms A and N can be expressed as computer programs. The subroutines below are designed to take one input $u$ from symbolic location `ACC`, and the other input $v$ comes from register A upon entrance to the subroutine. The output $w$ appears both in register A and location `ACC`. Thus, a fixed point coding sequence

$$\texttt{LDA A; ADD B; SUB C; STA D} \tag{7}$$

would correspond to the floating point coding sequence

$$\texttt{LDA A, STA ACC; LDA B, JMP FADD; LDA C, JMP FSUB; STA D.} \tag{8}$$

**Program A** (*Addition, subtraction, and normalization*). The following program is a subroutine for Algorithm A, and it is also designed so that the normalization portion can be used by other subroutines that appear later in this section. In this program and in many others throughout this chapter, `OFLO` stands for a subroutine that prints out a message to the effect that `MIX`'s overflow toggle was unexpectedly found to be on. The byte size $b$ is assumed to be a multiple of $4$. The normalization routine `NORM` assumes that $\text{rI2} = e$ and $\text{rAX} = f$, where $\text{rA} = 0$ implies $\text{rX} = 0$ and $\text{rI2} < b$.

| Line | Loc | OP | Address | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *00* | `BYTE` | `EQU` | `1(4:4)` | Byte size $b$ |
| *01* | `EXP` | `EQU` | `1:1` | Definition of exponent field |
| *02* | `FSUB` | `STA` | `TEMP` | Floating point subtraction subroutine: |
| *03* | | `LDAN` | `TEMP` | Change sign of operand. |
| *04* | `FADD` | `STJ` | `EXITF` | Floating point addition subroutine: |
| *05* | | `JOV` | `OFLO` | Ensure that overflow is off. |
| *06* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *07* | | `LDX` | `ACC` | $\text{rX} \leftarrow u$. |
| *08* | | `CMPA` | `ACC(EXP)` | *Steps A1, A2, A3 are combined here:* |
| *09* | | `JGE` | `1F` | Jump if $e_v \ge e_u$. |
| *10* | | `STX` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *11* | | `LD2` | `ACC(EXP)` | $\text{rI2} \leftarrow e_w$. |
| *12* | | `STA` | `FV(0:4)` | |
| *13* | | `LD1N` | `TEMP(EXP)` | $\text{rI1} \leftarrow -e_v$. |
| *14* | | `JMP` | `4F` | |
| *15* | `1H` | `STA` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$ ($u, v$ interchanged). |
| *16* | | `LD2` | `TEMP(EXP)` | $\text{rI2} \leftarrow e_w$. |
| *17* | | `STX` | `FV(0:4)` | |
| *18* | | `LD1N` | `ACC(EXP)` | $\text{rI1} \leftarrow -e_v$. |
| *19* | `4H` | `INC1` | `0,2` | $\text{rI1} \leftarrow e_u - e_v$. (Step A4 unnecessary.) |
| *20* | `5H` | `LDA` | `FV` | *A5. Scale right.* |
| *21* | | `ENTX` | `0` | Clear rX. |
| *22* | | `SRAX` | `0,1` | Shift right $e_u - e_v$ places. |
| *23* | `6H` | `ADD` | `FU` | *A6. Add.* |
| *24* | | `JOV` | `N4` | *A7. Normalize.* Jump if fraction overflow. |
| *25* | | `JXZ` | `NORM` | Easy case? |

<!-- [Vol. 2 | Book Page 219 | PDF Page 231] -->

| Line | Loc | OP | Address | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *26* | | `CMPA` | `=0=(1:1)` | Is $f$ normalized? |
| *27* | | `JNE` | `N5` | If so, round it. |
| *28* | | `SRC` | `5` | $|\text{rX}| \leftrightarrow |\text{rA}|$. |
| *29* | | `DECX` | `1` | (rX is positive.) |
| *30* | | `STA` | `TEMP` | (The operands had opposite signs; |
| *31* | | `STA` | `HALF(0:0)` | $\quad$ we must adjust the registers |
| *32* | | `LDAN` | `TEMP` | $\quad$ before rounding and normalization.) |
| *33* | | `ADD` | `HALF` | |
| *34* | | `ADD` | `HALF` | Complement the least significant portion. |
| *35* | | `SRC` | `4` | Jump into normalization routine. |
| *36* | | `JMP` | `N3A` | |
| *37* | `HALF` | `CON` | `1//2` | One half the word size (Sign varies) |
| *38* | `FU` | `CON` | `0` | Fraction part $f_u$ |
| *39* | `FV` | `CON` | `0` | Fraction part $f_v$ |
| *40* | `NORM` | `JAZ` | `ZRO` | *N1. Test $f$.* |
| *41* | `N2` | `CMPA` | `=0=(1:1)` | *N2. Is $f$ normalized?* |
| *42* | | `JNE` | `N5` | To N5 if leading byte nonzero. |
| *43* | `N3` | `SLAX` | `1` | *N3. Scale left.* |
| *44* | `N3A` | `DEC2` | `1` | Decrease $e$ by 1. |
| *45* | | `JMP` | `N2` | Return to N2. |
| *46* | `N4` | `ENTX` | `1` | *N4. Scale right.* |
| *47* | | `SRC` | `1` | Shift right, insert "1" with proper sign. |
| *48* | | `INC2` | `1` | Increase $e$ by 1. |
| *49* | `N5` | `CMPA` | `=BYTE/2=(5:5)` | *N5. Round.* |
| *50* | | `JL` | `N6` | Is $|\text{tail}| < \frac{1}{2} b$? |
| *51* | | `JG` | `5F` | |
| *52* | | `JXNZ` | `5F` | Is $|\text{tail}| > \frac{1}{2} b$? |
| *53* | | `STA` | `TEMP` | $|\text{tail}| = \frac{1}{2} b$; round to odd. |
| *54* | | `LDX` | `TEMP(4:4)` | |
| *55* | | `JXO` | `N6` | To N6 if rX is odd. |
| *56* | `5H` | `STA` | `*+1(0:0)` | Store sign of rA. |
| *57* | | `INCA` | `BYTE` | Add $b^{-4}$ to $|f|$. (Sign varies) |
| *58* | | `JOV` | `N4` | Check for rounding overflow. |
| *59* | `N6` | `J2N` | `EXPUN` | *N6. Check $e$.* Underflow if $e < 0$. |
| *60* | `N7` | `ENTX` | `0,2` | *N7. Pack.* $\text{rX} \leftarrow e$. |
| *61* | | `SRC` | `1` | |
| *62* | `ZRO` | `DEC2` | `BYTE` | $\text{rI2} \leftarrow e - b$. |
| *63* | `8H` | `STA` | `ACC` | |
| *64* | `EXITF` | `J2N` | `*` | Exit, unless $e \ge b$. |
| *65* | `EXPOV` | `HLT` | `2` | Exponent overflow detected |
| *66* | `EXPUN` | `HLT` | `1` | Exponent underflow detected |
| *67* | `ACC` | `CON` | `0` | Floating point accumulator $\blacksquare$ |

The rather long section of code from lines 25 to 37 is needed because `MIX` has only a 5-byte accumulator for adding signed numbers while in general $2p + 1 = 9$ places of accuracy are required by Algorithm A. The program could be shortened to about half its present length if we were willing to sacrifice a little bit of its accuracy, but we shall see in the next section that full accuracy is important. Line 55 uses a nonstandard `MIX` instruction defined in Section 4.5.2. The running

<!-- [Vol. 2 | Book Page 220 | PDF Page 232] -->

time for floating point addition and subtraction depends on several factors that are analyzed in Section 4.2.4.

Now let us consider multiplication and division, which are simpler than addition, and somewhat similar to each other.

**Algorithm M** (*Floating point multiplication or division*). Given base $b$, excess $q$, $p$-digit, normalized floating point numbers $u = (e_u, f_u)$ and $v = (e_v, f_v)$, this algorithm forms the product $w = u \otimes v$ or the quotient $w = u \oslash v$.
- **M1.** [Unpack.] Separate the exponent and fraction parts of the representations of $u$ and $v$. (Sometimes it is convenient, but not necessary, to test the operands for zero during this step.)
- **M2.** [Operate.] Set
  $$\begin{aligned}
  e_w &\leftarrow e_u + e_v - q, & f_w &\leftarrow f_u f_v && \text{for multiplication;} \\
  e_w &\leftarrow e_u - e_v + q + 1, & f_w &\leftarrow (b^{-1} f_u)/f_v && \text{for division.}
  \end{aligned} \tag{9}$$
  (Since the input numbers are assumed to be normalized, it follows that either $f_w = 0$, or $1/b^2 \le |f_w| < 1$, or a division-by-zero error has occurred.) If necessary, the representation of $f_w$ may be reduced to $p + 2$ or $p + 3$ digits at this point, as in exercise 5.
- **M3.** [Normalize.] Perform Algorithm N on $(e_w, f_w)$ to normalize, round, and pack the result. (*Note:* Normalization is simpler in this case, since scaling left occurs at most once, and since rounding overflow cannot occur after division.) $\blacksquare$

The following `MIX` subroutines, intended to be used in connection with Program A, illustrate the machine considerations that arise in Algorithm M.

**Program M** (*Floating point multiplication and division*).

| Line | Loc | OP | Address | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *01* | `Q` | `EQU` | `BYTE/2` | $q$ is half the byte size |
| *02* | `FMUL` | `STJ` | `EXITF` | Floating point multiplication subroutine: |
| *03* | | `JOV` | `OFLO` | Ensure that overflow is off. |
| *04* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *05* | | `LDX` | `ACC` | $\text{rX} \leftarrow u$. |
| *06* | | `STX` | `FU(0:4)` | $\text{FU} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *07* | | `LD1` | `TEMP(EXP)` | |
| *08* | | `LD2` | `ACC(EXP)` | |
| *09* | | `INC2` | `-Q,1` | $\text{rI2} \leftarrow e_u + e_v - q$. |
| *10* | | `SLA` | `1` | |
| *11* | | `MUL` | `FU` | Multiply $f_u$ times $f_v$. |
| *12* | | `JMP` | `NORM` | Normalize, round, and exit. |
| *13* | `FDIV` | `STJ` | `EXITF` | Floating point division subroutine: |
| *14* | | `JOV` | `OFLO` | Ensure that overflow is off. |
| *15* | | `STA` | `TEMP` | $\text{TEMP} \leftarrow v$. |
| *16* | | `STA` | `FV(0:4)` | $\text{FV} \leftarrow \pm\,f\;f\;f\;f\;0$. |
| *17* | | `LD1` | `TEMP(EXP)` | |
| *18* | | `LD2` | `ACC(EXP)` | |
| *19* | | `DEC2` | `-Q,1` | $\text{rI2} \leftarrow e_u - e_v + q$. |

<!-- [Vol. 2 | Book Page 221 | PDF Page 233] -->

| Line | Loc | OP | Address | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *20* | | `ENTX` | `0` | |
| *21* | | `LDA` | `ACC` | |
| *22* | | `SLA` | `1` | $\text{rA} \leftarrow f_u$. |
| *23* | | `CMPA` | `FV(1:5)` | |
| *24* | | `JL` | `*+3` | Jump if $|f_u| < |f_v|$. |
| *25* | | `SRA` | `1` | Otherwise, scale $f_u$ right |
| *26* | | `INC2` | `1` | $\quad$ and increase rI2 by 1. |
| *27* | | `DIV` | `FV` | Divide. |
| *28* | | `JNOV` | `NORM` | Normalize, round, and exit. |
| *29* | `DVZRO` | `HLT` | `3` | Unnormalized or zero divisor $\blacksquare$ |

The most noteworthy feature of this program is the provision for division in lines 23–26, which is made in order to ensure enough accuracy to round the answer. If $|f_u| < |f_v|$, straightforward application of Algorithm M would leave a result of the form "$\pm\,0\;f\;f\;f\;f$" in register A, and this would not allow a proper rounding without a careful analysis of the remainder (which appears in register X). So the program computes $f_w \leftarrow f_u / f_v$ in this case, ensuring that $f_w$ is either zero or normalized in all cases; rounding can proceed with five significant bytes, possibly testing whether the remainder is zero.

We occasionally need to convert values between fixed and floating point representations. A "fix-to-float" routine is easily obtained with the help of the normalization algorithm above; for example, in `MIX`, the following subroutine converts an integer to floating point form:

| Line | Loc | OP | Address | Remarks |
| :--- | :--- | :--- | :--- | :--- |
| *01* | `FLOT` | `STJ` | `EXITF` | Assume that $\text{rA} = u$, an integer. |
| *02* | | `JOV` | `OFLO` | Ensure that overflow is off. |
| *03* | | `ENT2` | `Q+5` | Set raw exponent. |
| *04* | | `ENTX` | `0` | |
| *05* | | `JMP` | `NORM` | Normalize, round, and exit. $\blacksquare$ |

$$\tag{10}$$

A "float-to-fix" subroutine is the subject of exercise 14.

The debugging of floating point subroutines is usually a difficult job, since there are so many cases to consider. Here is a list of common pitfalls that often trap a programmer or machine designer who is preparing floating point routines:

1) *Losing the sign.* On many machines (not `MIX`), shift instructions between registers will affect the sign, and the shifting operations used in normalizing and scaling numbers must be carefully analyzed. The sign is also lost frequently when minus zero is present. (For example, Program A is careful to retain the sign of register A in lines 30–34. See also exercise 6.)

2) *Failure to treat exponent underflow or overflow properly.* The size of $e_w$ should not be checked until *after* the rounding and normalization, because preliminary tests may give an erroneous indication. Exponent underflow and overflow can occur on floating point addition and subtraction, not only during multiplication and division; and even though this is a rather rare occurrence, it must be tested each time. Enough information should be retained so that meaningful corrective actions are possible after overflow or underflow has occurred.

<!-- [Vol. 2 | Book Page 222 | PDF Page 234] -->

It has unfortunately become customary in many instances to ignore exponent underflow and simply to set underflowed results to zero with no indication of error. This causes a serious loss of accuracy in most cases (indeed, it is the loss of *all* the significant digits), and the assumptions underlying floating point arithmetic have broken down; so the programmer really must be told when underflow has occurred. Setting the result to zero is appropriate only in certain cases when the result is later to be added to a significantly larger quantity. When exponent underflow is not detected, we find mysterious situations in which $(u \otimes v) \otimes w$ is zero, but $u \otimes (v \otimes w)$ is not, since $u \otimes v$ results in exponent underflow but $u \otimes (v \otimes w)$ can be calculated without any exponents falling out of range. Similarly, we can find positive numbers $a$, $b$, $c$, $d$, and $y$ such that

$$\begin{aligned}
(a \otimes y \oplus b) \oslash (c \otimes y \oplus d) &\approx \tfrac{2}{3}, \\
(a \oplus b \oslash y) \oslash (c \oplus d \oslash y) &= 1
\end{aligned} \tag{11}$$

if exponent underflow is not detected. (See exercise 9.) Even though floating point routines are not precisely accurate, such a disparity as (11) is certainly unexpected when $a$, $b$, $c$, $d$, and $y$ are all *positive*! Exponent underflow is usually not anticipated by a programmer, so it needs to be reported.\*

3) *Inserted garbage.* When scaling to the left it is important to keep from introducing anything but zeros at the right. For example, note the "`ENTX 0`" instruction in line 21 of Program A, and the all-too-easily-forgotten "`ENTX 0`" instruction in line 04 of the `FLOT` subroutine (10). (But it would be a mistake to clear register X after line 27 in the division subroutine.)

4) *Unforeseen rounding overflow.* When a number like $.999999997$ is rounded to 8 digits, a carry will occur to the left of the decimal point, and the result must be scaled to the right. Many people have mistakenly concluded that rounding overflow is impossible during multiplication, since they look at the maximum value of $|f_u f_v|$, which is $1 - 2b^{-p} + b^{-2p}$; and this cannot round up to 1. The fallacy in this reasoning is exhibited in exercise 11. Curiously, it turns out that the phenomenon of rounding overflow *is* impossible during floating point division (see exercise 12).

> \* On the other hand, we must admit that today's high-level programming languages give the programmer little or no satisfactory way to make use of the information that a floating point routine wants to provide; and the `MIX` programs in this section, which simply halt when errors are detected, are even worse. There are numerous important applications in which exponent underflow is relatively harmless, and it is desirable to find a way for programmers to cope with such situations easily and safely. The practice of silently replacing underflows by zero has been thoroughly discredited, but there is another alternative that has recently been gaining much favor, namely to modify the definition that we have given for floating point numbers, allowing an unnormalized fraction part when the exponent has its smallest possible value. This idea of "gradual underflow," which was first embodied in the hardware of the Electrologica X8 computer, adds only a small amount of complexity to the algorithms, and it makes exponent underflow impossible during addition or subtraction. The simple formulas for relative error in Section 4.2.2 no longer hold in the presence of gradual underflow, so the topic is beyond the scope of this book. However, by using formulas like $\text{round}(x) = x(1 - \delta) + \epsilon$, where $|\delta| < b^{1-p}/2$ and $|\epsilon| < b^{-p-q}/2$, one can show that gradual underflow succeeds in many important cases. See W. M. Kahan and J. Palmer, *ACM SIGNUM Newsletter* (October 1979), 13–21.

<!-- [Vol. 2 | Book Page 223 | PDF Page 235] -->

There is a school of thought that says it is harmless to "round" a value like $.999999997$ to $.99999999$ instead of to $1.0000000$, since this does not increase the worst-case bounds on relative error. The floating decimal number $1.0000000$ may be said to represent all real values in the interval

$$[1.0000000 - 5 \times 10^{-8} \mathrel{..} 1.0000000 + 5 \times 10^{-8}],$$

while $.99999999$ represents all values in the much smaller interval

$$(.99999999 - 5 \times 10^{-9} \mathrel{..} .99999999 + 5 \times 10^{-9}).$$

Even though the latter interval does not contain the original value $.999999997$, each number of the second interval is contained in the first, so subsequent calculations with the second interval are no less accurate than with the first. This ingenious argument is, however, incompatible with the mathematical philosophy of floating point arithmetic expressed in Section 4.2.2.

5) *Rounding before normalizing.* Inaccuracies are caused by premature rounding in the wrong digit position. This error is obvious when rounding is being done to the left of the appropriate position; but it is also dangerous in the less obvious cases where rounding is first done too far to the right, followed by rounding in the true position. For this reason it is a mistake to round during the "scaling-right" operation in step A5, except as prescribed in exercise 5. (The special case of rounding in step N5, then rounding again after rounding overflow has occurred, is harmless, however, because rounding overflow always yields $\pm 1.0000000$ and such values are unaffected by the subsequent rounding process.)

6) *Failure to retain enough precision in intermediate calculations.* Detailed analyses of the accuracy of floating point arithmetic, made in the next section, suggest strongly that normalizing floating point routines should always deliver a properly rounded result to the maximum possible accuracy. There should be no exceptions to this dictum, even in cases that occur with extremely low probability; the appropriate number of significant digits should be retained throughout the computations, as stated in Algorithms A and M.

**C. Floating point hardware.** Nearly every large computer intended for scientific calculations includes floating point arithmetic as part of its repertoire of built-in operations. Unfortunately, the design of such hardware usually includes some anomalies that result in dismally poor behavior in certain circumstances, and we hope that future computer designers will pay more attention to providing the proper behavior than they have in the past. It costs only a little more to build the machine right, and considerations in the following section show that substantial benefits will be gained. Yesterday's compromises are no longer appropriate for modern machines, based on what we know now.

The `MIX` computer, which is being used as an example of a "typical" machine in this series of books, has an optional "floating point attachment" (available at extra cost) that includes the following seven operations:
- `FADD`, `FSUB`, `FMUL`, `FDIV`, `FLOT`, `FCMP` ($\text{C} = 1, 2, 3, 4, 5, 56$, respectively; $\text{F} = 6$). The contents of rA after the operation "`FADD V`" are precisely the same as the

<!-- [Vol. 2 | Book Page 224 | PDF Page 236] -->

contents of rA after the operations

$$\texttt{STA ACC; LDA V; JMP FADD}$$

where `FADD` is the subroutine that appears earlier in this section, except that both operands are automatically normalized before entry to the subroutine if they were not already in normalized form. (If exponent underflow occurs during this pre-normalization, but not during the normalization of the answer, no underflow is signalled.) Similar remarks apply to `FSUB`, `FMUL`, and `FDIV`. The contents of rA after the operation "`FLOT`" are the contents after "`JMP FLOT`" in the subroutine (10) above.

The contents of rA are unchanged by the operation "`FCMP V`". This instruction sets the comparison indicator to `LESS`, `EQUAL`, or `GREATER`, depending on whether the contents of rA are "definitely less than," "approximately equal to," or "definitely greater than" `V`, as discussed in the next section. The precise action is defined by the subroutine `FCMP` of exercise 4.2.2–17 with `EPSILON` in location 0.

No register other than rA is affected by any of the floating point operations. If exponent overflow or underflow occurs, the overflow toggle is turned on and the exponent of the answer is given modulo the byte size. Division by zero leaves undefined garbage in rA. Execution times: $4u$, $4u$, $9u$, $11u$, $3u$, $4u$, respectively.

- `FIX` ($\text{C} = 5$; $\text{F} = 7$). The contents of rA are replaced by the integer "$\text{round(rA)}$", rounding to the nearest integer as in step N5 of Algorithm N. However, if this answer is too large to fit in the register, the overflow toggle is set on and the result is undefined. Execution time: $3u$.

Sometimes it is helpful to use floating point operators in a nonstandard way. For example, if the operation `FLOT` had not been included as part of `MIX`'s floating point attachment, we could easily achieve its effect on 4-byte numbers by writing

$$\begin{array}{lll}
\texttt{FLOT} & \texttt{STJ} & \texttt{9F} \\
& \texttt{SLA} & \texttt{1} \\
& \texttt{ENTX} & \texttt{Q+4} \\
& \texttt{SRC} & \texttt{1} \\
& \texttt{FADD} & \texttt{=0=} \\
\texttt{9H} & \texttt{JMP} & \texttt{*} \qquad \blacksquare
\end{array} \tag{12}$$

This routine is not strictly equivalent to the `FLOT` operator, since it assumes that the `1:1` byte of rA is zero, and it destroys rX. The handling of more general situations is a little tricky, because rounding overflow can occur even during a `FLOT` operation.

Similarly, suppose `MIX` had a `FADD` operation but not `FIX`. If we wanted to round a number $u$ from floating point form to the nearest fixed point integer, and if we knew that the number was nonnegative and would fit in at most three bytes, we could write

$$\texttt{FADD FUDGE}$$

<!-- [Vol. 2 | Book Page 225 | PDF Page 237] -->

where location `FUDGE` contains the constant

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\;+\; & \;\texttt{Q+4}\; & \;1\; & \;0\; & \;0\; & \;0\; \\
\hline
\end{array}\;;$$

the result in rA would be

$$\begin{array}{|c|c|c|c|}
\hline
\;+\; & \;\texttt{Q+4}\; & \;1\; & \quad\text{round}(u)\quad \\
\hline
\end{array}\;. \tag{13}$$

**D. History and bibliography.** The origins of floating point notation can be traced back to Babylonian mathematicians (1800 B.C. or earlier), who made extensive use of radix-60 floating point arithmetic but did not have a notation for the exponents. The appropriate exponent was always somehow "understood" by whoever was doing the calculations. At least one case has been found in which the wrong answer was given because addition was performed with improper alignment of the operands, but such examples are very rare; see O. Neugebauer, *The Exact Sciences in Antiquity* (Princeton, N. J.: Princeton University Press, 1952), 26–27. Another early contribution to floating point notation is due to the Greek mathematician Apollonius (3rd century B.C.), who apparently was the first to explain how to simplify multiplication by collecting powers of 10 separately from their coefficients, at least in simple cases. [For a discussion of Apollonius's method, see Pappus, *Mathematical Collections* (4th century A.D.).] After the Babylonian civilization died out, the first significant uses of floating point notation for products and quotients did not emerge until much later, about the time logarithms were invented (1600) and shortly afterwards when Oughtred invented the slide rule (1630). The modern notation "$x^n$" for exponents was being introduced at about the same time; separate symbols for $x$ squared, $x$ cubed, etc., had been in use before this.

Floating point arithmetic was incorporated into the design of some of the earliest computers. It was independently proposed by Leonardo Torres y Quevedo in Madrid, 1914; by Konrad Zuse in Berlin, 1936; and by George Stibitz in New Jersey, 1939. Zuse's machines used a floating binary representation that he called "semi-logarithmic notation"; he also incorporated conventions for dealing with special quantities like "$\infty$" and "undefined." The first American computers to operate with floating point arithmetic hardware were the Bell Laboratories' Model V and the Harvard Mark II, both of which were relay calculators designed in 1944. [See B. Randell, *The Origins of Digital Computers* (Berlin: Springer, 1973), 100, 155, 163–164, 259–260; *Proc. Symp. Large-Scale Digital Calculating Machinery* (Harvard, 1947), 41–68, 69–79; *Datamation* **13** (April 1967), 35–44 (May 1967), 45–49; *Zeit. für angew. Math. und Physik* **1** (1950), 345–346.]

The use of floating binary arithmetic was seriously considered in 1944–1946 by researchers at the Moore School in their plans for the first *electronic* digital computers, but they found that floating point circuitry was much harder to implement with tubes than with relays. The group realized that scaling was a problem in programming; but they knew that it was only a very small part of a total programming job in those days. Indeed, explicit fixed-point scaling seemed to be well worth the time and trouble it took, since it tended to keep programmers

<!-- [Vol. 2 | Book Page 226 | PDF Page 238] -->

aware of the numerical accuracy they were getting. Furthermore, the machine designers argued that floating point representation would consume valuable memory space, since the exponents must be stored; and they noted that floating point hardware was not readily adapted to multiple-precision calculations. [See von Neumann's *Collected Works* **5** (New York: Macmillan, 1963), 43, 73–74.] At that time, of course, they were designing the first stored-program computer and the second electronic computer, and their choice had to be *either* fixed point *or* floating point arithmetic, not both. They anticipated the coding of floating binary subroutines, and in fact "shift left" and "shift right" instructions were put into their design primarily to make such routines more efficient. The first machine to have both kinds of arithmetic in its hardware was apparently a computer developed at General Electric Company [see *Proc. 2nd Symp. Large-Scale Digital Calculating Machinery* (Cambridge, Mass.: Harvard University Press, 1951), 65–69].

Floating point subroutines and interpretive systems for early machines were coded by D. J. Wheeler and others, and the first publication of such routines was in *The Preparation of Programs for an Electronic Digital Computer* by Wilkes, Wheeler, and Gill (Reading, Mass.: Addison–Wesley, 1951), subroutines A1–A11, pages 35–37 and 105–117. It is interesting to note that floating *decimal* subroutines are described here, although a binary computer was being used; in other words, the numbers were represented as $10^e f$, not $2^e f$, and therefore the scaling operations required multiplication or division by 10. On this particular machine such decimal scaling was almost as easy as shifting, and the decimal approach greatly simplified input/output conversions.

Most published references to the details of floating point arithmetic routines are scattered in technical memorandums distributed by various computer manufacturers, but there have been occasional appearances of these routines in the open literature. Besides the reference above, the following are of historical interest: R. H. Stark and D. B. MacMillan, *Math. Comp.* **5** (1951), 86–92, where a plugboard-wired program is described; D. McCracken, *Digital Computer Programming* (New York: Wiley, 1957), 121–131; J. W. Carr III, *CACM* **2**, 5 (May 1959), 10–15; W. G. Wadey, *JACM* **7** (1960), 129–139; D. E. Knuth, *JACM* **8** (1961), 119–128; O. Kesner, *CACM* **5** (1962), 269–271; F. P. Brooks and K. E. Iverson, *Automatic Data Processing* (New York: Wiley, 1963), 184–199. For a discussion of floating point arithmetic from a computer designer's standpoint, see "Floating point operation" by S. G. Campbell, in *Planning a Computer System*, edited by W. Buchholz (New York: McGraw–Hill, 1962), 92–121; A. Padegs, *IBM Systems J.* **7** (1968), 22–29. Additional references, which deal primarily with the accuracy of floating point methods, are given in Section 4.2.2.

A revolutionary change in floating point hardware took place when most manufacturers began to adopt ANSI/IEEE Standard 754 during the late 1980s. Relevant references are: *IEEE Micro* **4** (1984), 86–100; W. J. Cody, *Comp. Sci. and Statistics: Symp. on the Interface* **15** (1983), 133–139; W. M. Kahan, *Mini/Micro West-83 Conf. Record* (1983), Paper 16/1; D. Goldberg, *Computing Surveys* **23** (1991), 5–48, 413; W. J. Cody and J. T. Coonen, *ACM Trans. Math. Software* **19** (1993), 443–451.

<!-- [Vol. 2 | Book Page 227 | PDF Page 239] -->

> *The `MMIX` computer, which will replace `MIX` in the next edition of this book, will naturally conform to the new standard.*

### EXERCISES

**1.** $[10]$ How would Avogadro's number and Planck's constant (3) be represented in base 100, excess 50, four-digit floating point notation? (This would be the representation used by `MIX`, as in (4), when the byte size is 100.)

**2.** $[12]$ Assume that the exponent $e$ is constrained to lie in the range $0 \le e \le E$; what are the largest and smallest positive values that can be written as base $b$, excess $q$, $p$-digit floating point numbers? What are the largest and smallest positive values that can be written as *normalized* floating point numbers with these specifications?

**3.** $[11]$ (K. Zuse, 1936.) Show that if we are using normalized floating binary arithmetic, there is a way to increase the precision slightly without loss of memory space: A $p$-bit fraction part can be represented using only $p - 1$ bit positions of a computer word, if the range of exponent values is decreased very slightly.

**4.** $[16]$ Assume that $b = 10$, $p = 8$. What result does Algorithm A give for $(50, +.98765432) \oplus (49, +.33333333)$? For $(53, -.99987654) \oplus (54, +.10000000)$? For $(45, -.50000001) \oplus (54, +.10000000)$?

**5.** $[24]$ Let us say that $x \sim y$ (with respect to a given radix $b$) if $x$ and $y$ are real numbers satisfying the following conditions:

$$\begin{aligned}
\lfloor x/b \rfloor &= \lfloor y/b \rfloor; \\
x \bmod b = 0 &\iff y \bmod b = 0; \\
0 < x \bmod b < \tfrac{1}{2} b &\iff 0 < y \bmod b < \tfrac{1}{2} b; \\
x \bmod b = \tfrac{1}{2} b &\iff y \bmod b = \tfrac{1}{2} b; \\
\tfrac{1}{2} b < x \bmod b < b &\iff \tfrac{1}{2} b < y \bmod b < b.
\end{aligned}$$

Prove that if $f_v$ is replaced by $b^{-p-2} F_v$ between steps A5 and A6 of Algorithm A, where $F_v \sim b^{p+2} f_v$, the result of that algorithm will be unchanged. (If $F_v$ is an integer and $b$ is even, this operation essentially truncates $f_v$ to $p + 2$ places while remembering whether any nonzero digits have been dropped, thereby minimizing the length of register that is needed for the addition in step A6.)

**6.** $[20]$ If the result of a `FADD` instruction is zero, what will be the sign of rA, according to the definitions of `MIX`'s floating point attachment given in this section?

**7.** $[27]$ Discuss floating point arithmetic using balanced ternary notation.

**8.** $[20]$ Give examples of normalized eight-digit floating decimal numbers $u$ and $v$ for which addition yields (a) exponent underflow, (b) exponent overflow, assuming that exponents must satisfy $0 \le e < 100$.

**9.** $[M24]$ (W. M. Kahan.) Assume that the occurrence of exponent underflow causes the result to be replaced by zero, with no error indication given. Using excess zero, eight-digit floating decimal numbers with $e$ in the range $-50 \le e < 50$, find positive values of $a$, $b$, $c$, $d$, and $y$ such that (11) holds.

**10.** $[12]$ Give an example of normalized eight-digit floating decimal numbers $u$ and $v$ for which rounding overflow occurs in addition.

**11.** $[M20]$ Give an example of normalized, excess 50, eight-digit floating decimal numbers $u$ and $v$ for which rounding overflow occurs in multiplication.

<!-- [Vol. 2 | Book Page 228 | PDF Page 240] -->

**12.** $[M25]$ Prove that rounding overflow cannot occur during the normalization phase of floating point division.

**13.** $[30]$ When doing "interval arithmetic" we don't want to round the results of a floating point computation; we want rather to implement operations such as $\mathbin{\triangledown}$ and $\mathbin{\vartriangle}$, which give the tightest possible representable bounds on the true sum:

$$u \mathbin{\triangledown} v \le u + v \le u \mathbin{\vartriangle} v.$$

How should the algorithms of this section be modified for such a purpose?

**14.** $[25]$ Write a `MIX` subroutine that begins with an arbitrary floating point number in register A, not necessarily normalized, and converts it to the nearest fixed point integer (or determines that the number is too large in absolute value to make such a conversion possible).

**► 15.** $[28]$ Write a `MIX` subroutine, to be used in connection with the other subroutines of this section, that calculates $u \mathbin{\text{mod\kern-.8em}\bigcirc} 1$, namely $u - \lfloor u \rfloor$ rounded to the nearest floating point number, given a floating point number $u$. Notice that when $u$ is a very small negative number, $u \mathbin{\text{mod\kern-.8em}\bigcirc} 1$ should be rounded so that the result is unity (even though $u \bmod 1$ has been defined to be always *less* than unity, as a real number).

**16.** $[HM21]$ (Robert L. Smith.) Design an algorithm to compute the real and imaginary parts of the complex number $(a + bi)/(c + di)$, given real floating point values $a$, $b$, $c$, and $d$. Avoid the computation of $c^2 + d^2$, since it would cause floating point overflow even when $|c|$ or $|d|$ is approximately the square root of the maximum allowable floating point value.

**17.** $[40]$ (John Cocke.) Explore the idea of extending the range of floating point numbers by defining a single-word representation in which the precision of the fraction decreases as the magnitude of the exponent increases.

**18.** $[25]$ Consider a binary computer with 36-bit words, on which positive floating binary numbers are represented as $(0 e_1 e_2 \dots e_8 f_1 f_2 \dots f_{27})_2$; here $(e_1 e_2 \dots e_8)_2$ is an excess $(10000000)_2$ exponent and $(f_1 f_2 \dots f_{27})_2$ is a 27-bit fraction. Negative floating point numbers are represented by the *two's complement* of the corresponding positive representation (see Section 4.1). Thus, $1.5$ is $201|600000000$ in octal notation, while $-1.5$ is $576|200000000$; the octal representations of $1.0$ and $-1.0$ are $201|400000000$ and $576|400000000$, respectively. (A vertical line is used here to show the boundary between exponent and fraction.) Note that bit $f_1$ of a normalized positive number is always 1, while it is almost always zero for negative numbers; the exceptional cases are representations of $-2^k$.

Suppose that the exact result of a floating point operation has the octal code $572|740000000|01$; this (negative) 33-bit fraction must be normalized and rounded to 27 bits. If we shift left until the leading fraction bit is zero, we get $576|000000000|20$, but this rounds to the illegal value $576|000000000$; we have over-normalized, since the correct answer is $575|400000000$. On the other hand if we start (in some other problem) with the value $572|740000000|05$ and stop before over-normalizing it, we get $575|400000000|50$, which rounds to the unnormalized number $575|400000001$; subsequent normalization yields $576|000000002$ while the correct answer is $576|000000001$.

Give a simple, correct rounding rule that resolves this dilemma on such a machine (without abandoning two's complement notation).

**19.** $[24]$ What is the running time for the `FADD` subroutine in Program A, in terms of relevant characteristics of the data? What is the maximum running time, over all inputs that do not cause exponent overflow or underflow?
