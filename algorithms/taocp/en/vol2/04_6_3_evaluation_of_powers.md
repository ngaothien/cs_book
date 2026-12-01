<!-- [Vol. 2 | Book Page 461 | PDF Page 473] -->

### 4.6.3. Evaluation of Powers

In this section we shall study the interesting problem of computing $x^n$ efficiently, given $x$ and $n$, where $n$ is a positive integer. Suppose, for example, that we need to compute $x^{16}$; we could simply start with $x$ and multiply by $x$ fifteen times. But it is possible to obtain the same answer with only four multiplications, if we repeatedly take the square of each partial result, successively forming $x^2$, $x^4$, $x^8$, $x^{16}$.

The same idea applies, in general, to any value of $n$, in the following way: Write $n$ in the binary number system (suppressing zeros at the left). Then replace each “$1$” by the pair of letters $\text{SX}$, replace each “$0$” by $\text{S}$, and cross off the “$\text{SX}$” that now appears at the left. The result is a rule for computing $x^n$, if “$\text{S}$” is interpreted as the operation of *squaring*, and if “$\text{X}$” is interpreted as the operation of *multiplying by $x$*. For example, if $n = 23$, its binary representation is $10111$; so we form the sequence $\text{SX S SX SX SX}$ and remove the leading $\text{SX}$ to obtain the rule $\text{SSXSXSX}$. This rule states that we should “square, square, multiply by $x$, square, multiply by $x$, square, and multiply by $x$”; in other words, we should successively compute $x^2$, $x^4$, $x^5$, $x^{10}$, $x^{11}$, $x^{22}$, $x^{23}$.

This binary method is easily justified by a consideration of the sequence of exponents in the calculation: If we reinterpret “$\text{S}$” as the operation of multiplying by $2$ and “$\text{X}$” as the operation of adding $1$, and if we start with $1$ instead of $x$, the rule will lead to a computation of $n$ because of the properties of the binary number system. The method is quite ancient; it appeared before 200 B.C. in Piṅgala’s Hindu classic *Chandaḥ-sûtra* [see B. Datta and A. N. Singh, *History of Hindu Mathematics* **2** (Lahore: Motilal Banarsi Das, 1935), 76]. There seem to be no other references to this method outside of India during the next 1000 years, but a clear discussion of how to compute $2^n$ efficiently for arbitrary $n$ was given by al-Uqlīdisī of Damascus in A.D. 952; see *The Arithmetic of al-Uqlīdisī* by A. S. Saidan (Dordrecht: D. Reidel, 1975), 341–342, where the general ideas are illustrated for $n = 51$. See also al-Bīrūnī’s *Chronology of Ancient Nations*, edited and translated by E. Sachau (London: 1879), 132–136; this eleventh-century Arabic work had great influence.

The S-and-X binary method for obtaining $x^n$ requires no temporary storage except for $x$ and the current partial result, so it is well suited for incorporation in the hardware of a binary computer. The method can also be readily programmed; but it requires that the binary representation of $n$ be scanned from left to right. Computer programs generally prefer to go the other way, because the available operations of division by $2$ and remainder $\bmod 2$ will deduce the binary representation from right to left. Therefore the following algorithm, based on a right-to-left scan of the number, is often more convenient:

<!-- [Vol. 2 | Book Page 462 | PDF Page 474] -->

![Fig. 13. Evaluation of x^n, based on a right-to-left scan of the binary notation for n.](../../assets/vol2/fig_4_6_3_fig13.png)

**Algorithm A** (*Right-to-left binary method for exponentiation*). This algorithm evaluates $x^n$, where $n$ is a positive integer. (Here $x$ belongs to any algebraic system in which an associative multiplication, with identity element $1$, has been defined.)
- **A1.** [Initialize.] Set $N \leftarrow n$, $Y \leftarrow 1$, $Z \leftarrow x$.
- **A2.** [Halve $N$.] (At this point, $x^n = Y Z^N$.) Set $N \leftarrow \lfloor N/2 \rfloor$, and at the same time determine whether $N$ was even or odd. If $N$ was even, skip to step A5.
- **A3.** [Multiply $Y$ by $Z$.] Set $Y \leftarrow Z$ times $Y$.
- **A4.** [$N = 0$?] If $N = 0$, the algorithm terminates, with $Y$ as the answer.
- **A5.** [Square $Z$.] Set $Z \leftarrow Z$ times $Z$, and return to step A2. $\blacksquare$

As an example of Algorithm A, consider the steps in the evaluation of $x^{23}$:
$$\begin{array}{lccc}
& N & Y & Z \\[2pt]
\text{After step A1} & 23 & 1 & x \\
\text{After step A5} & 11 & x & x^2 \\
\text{After step A5} & 5 & x^3 & x^4 \\
\text{After step A5} & 2 & x^7 & x^8 \\
\text{After step A5} & 1 & x^7 & x^{16} \\
\text{After step A4} & 0 & x^{23} & x^{16}
\end{array}$$
A MIX program corresponding to Algorithm A appears in exercise 2.

The great calculator al-Kāshī stated Algorithm A in A.D. 1427 [*Istoriko-Mat. Issledovaniĭa* **7** (1954), 256–257]. The method is closely related to a procedure for multiplication that was actually used by Egyptian mathematicians as early as 2000 B.C.; for if we change step A3 to “$Y \leftarrow Y + Z$” and step A5 to “$Z \leftarrow Z + Z$”, and if we set $Y$ to zero instead of unity in step A1, the algorithm terminates with $Y = nx$. [See A. B. Chace, *The Rhind Mathematical Papyrus* (1927); W. W. Struve, *Quellen und Studien zur Geschichte der Mathematik* **A1** (1930).] This is a practical method for multiplication by hand, since it involves only the simple operations of doubling, halving, and adding. It is often called the “Russian peasant method” of multiplication, since Western visitors to Russia in the nineteenth century found the method in wide use there.

<!-- [Vol. 2 | Book Page 463 | PDF Page 475] -->

The number of multiplications required by Algorithm A is
$$\lfloor \lg n \rfloor + \nu(n),$$
where $\nu(n)$ is the number of ones in the binary representation of $n$. This is one more multiplication than the left-to-right binary method mentioned at the beginning of this section would require, due to the fact that the first execution of step A3 is simply a multiplication by unity.

Because of the bookkeeping time required by this algorithm, the binary method is usually not of importance for small values of $n$, say $n \le 10$, unless the time for a multiplication is comparatively large. If the value of $n$ is known in advance, the left-to-right binary method is preferable. In some situations, such as the calculation of $x^n \bmod u(x)$ discussed in Section 4.6.2, it is much easier to multiply by $x$ than to perform a general multiplication or to square a value, so binary methods for exponentiation are primarily suited for quite large $n$ in such cases. If we wish to calculate the exact multiple-precision value of $x^n$, when $x$ is an integer greater than the computer word size, binary methods are not much help unless $n$ is so huge that the high-speed multiplication routines of Section 4.3.3 are involved; and such applications are rare. Similarly, binary methods are usually inappropriate for raising a polynomial to a power; see R. J. Fateman, *SICOMP* **3** (1974), 196–213, for a discussion of the extensive literature on polynomial exponentiation.

The point of these remarks is that binary methods are nice, but not a panacea. They are most applicable when the time to multiply $x^j \cdot x^k$ is essentially independent of $j$ and $k$ (for example, when we are doing floating point multiplication, or multiplication $\bmod m$); in such cases the running time is reduced from order $n$ to order $\log n$.

**Fewer multiplications.** Several authors have published statements (without proof) that the binary method actually gives the *minimum* possible number of multiplications. But that is not true. The smallest counterexample is $n = 15$, when the binary method needs six multiplications, yet we can calculate $y = x^3$ in two multiplications and $x^{15} = y^5$ in three more, achieving the desired result with only five multiplications. Let us now discuss some other procedures for evaluating $x^n$, assuming that $n$ is known in advance. Such procedures are of interest, for example, when an optimizing compiler is generating machine code.

The *factor method* is based on a factorization of $n$. If $n = pq$, where $p$ is the smallest prime factor of $n$ and $q > 1$, we may calculate $x^n$ by first calculating $x^p$ and then raising this quantity to the $q$th power. If $n$ is prime, we may calculate $x^{n-1}$ and multiply by $x$. And, of course, if $n = 1$, we have $x^n$ with no calculation at all. Repeated application of these rules gives a procedure for evaluating $x^n$, given any value of $n$. For example, if we want to calculate $x^{55}$, we first evaluate $y = x^5 = x^4 x = (x^2)^2 x$; then we form $y^{11} = y^{10}y = (y^2)^5 y$. The whole process takes eight multiplications, while the binary method would have required nine. The factor method is better than the binary method on the average, but there are cases ($n = 33$ is the smallest example) where the binary method excels.

<!-- [Vol. 2 | Book Page 464 | PDF Page 476] -->

![Fig. 14. The “power tree.”](../../assets/vol2/fig_4_6_3_fig14.png)

The binary method can be generalized to an *$m$-ary method* as follows: Let $n = d_0 m^t + d_1 m^{t-1} + \cdots + d_t$, where $0 \le d_j < m$ for $0 \le j \le t$. The computation begins by forming $x, x^2, x^3, \dots, x^{m-1}$. (Actually, only those powers $x^{d_j}$ such that $d_j$ appears in the representation of $n$ are needed, and this observation often saves some of the work.) Then raise $x^{d_0}$ to the $m$th power and multiply by $x^{d_1}$; we have computed $y_1 = x^{d_0 m + d_1}$. Next, raise $y_1$ to the $m$th power and multiply by $x^{d_2}$, obtaining $y_2 = x^{d_0 m^2 + d_1 m + d_2}$. The process continues in this way until $y_t = x^n$ has been computed. Whenever $d_j = 0$, it is of course unnecessary to multiply by $x^{d_j}$. Notice that this method reduces to the left-to-right binary method discussed earlier, when $m = 2$; there is also a less obvious right-to-left $m$-ary method that takes more memory but only a few more steps (see exercise 9). If $m$ is a small prime, the $m$-ary method will be particularly efficient for calculating powers of one polynomial modulo another, when the coefficients are treated modulo $m$, because of Eq. 4.6.2–(5).

A systematic method that gives the minimum number of multiplications for all of the relatively small values of $n$ (in particular, for most $n$ that occur in practical applications) is indicated in Fig. 14. To calculate $x^n$, find $n$ in this tree; then the path from the root to $n$ indicates a sequence of exponents that occur in an efficient evaluation of $x^n$. The rule for generating this “power tree” appears in exercise 5. Computer tests have shown that the power tree gives optimum results for all of the $n$ listed in the figure. But for large enough values of $n$ the power tree method is not always optimum; the smallest examples are $n = 77$, $154$, $233$. The first case for which the power tree is superior to both the binary method and the factor method is $n = 23$. The first case for which the factor method beats the power tree method is $n = 19879 = 103 \cdot 193$; such cases are quite rare. (For $n \le 100{,}000$ the power tree method is better than the factor method $88{,}803$ times; it ties $11{,}191$ times; and it loses only $6$ times.)

<!-- [Vol. 2 | Book Page 465 | PDF Page 477] -->

![Fig. 15. A tree that minimizes the number of multiplications, for n <= 100.](../../assets/vol2/fig_4_6_3_fig15.png)

**Addition chains.** The most economical way to compute $x^n$ by multiplication is a mathematical problem with an interesting history. We shall now examine it in detail, not only because it is classical and interesting in its own right, but because it is an excellent example of the theoretical questions that arise in the study of optimum methods of computation.

Although we are concerned with multiplication of powers of $x$, the problem can easily be reduced to addition, since the exponents are additive. This leads us to the following abstract formulation: An *addition chain for $n$* is a sequence of integers
$$1 = a_0,\quad a_1,\quad a_2,\quad \dots,\quad a_r = n \tag{1}$$
with the property that
$$a_i = a_j + a_k, \qquad \text{for some } k \le j < i, \tag{2}$$
for all $i = 1, 2, \dots, r$. One way of looking at this definition is to consider a simple computer that has an accumulator and is capable of the three operations `LDA`, `STA`, and `ADD`; the machine begins with the number $1$ in its accumulator, and it proceeds to compute the number $n$ by adding together previous results. Notice that $a_1$ must equal $2$, and $a_2$ is either $2$, $3$, or $4$.

The shortest length, $r$, for which there exists an addition chain for $n$ is denoted by $l(n)$. Our goal in the remainder of this section is to discover as much as we can about this function $l(n)$. The values of $l(n)$ for small $n$ are displayed in tree form in Fig. 15, which shows how to calculate $x^n$ with the fewest possible multiplications for all $n \le 100$.

The problem of determining $l(n)$ was apparently first raised by H. Dellac in 1894, and a partial solution by E. de Jonquières mentioned the factor method

<!-- [Vol. 2 | Book Page 466 | PDF Page 478] -->

[see *L’Intermédiaire des Mathématiciens* **1** (1894), 20, 162–164]. In his solution, de Jonquières listed what he felt were the values of $l(p)$ for all prime numbers $p < 200$, but his table entries for $p = 107$, $149$, $163$, $179$ were one too high.

The factor method tells us immediately that
$$l(mn) \le l(m) + l(n), \tag{3}$$
since we can take the chains $1, a_1, \dots, a_r = m$ and $1, b_1, \dots, b_s = n$ and form the chain $1, a_1, \dots, a_r, a_r b_1, \dots, a_r b_s = mn$.

We can also recast the $m$-ary method into addition-chain terminology. Consider the case $m = 2^k$, and write $n = d_0 m^t + d_1 m^{t-1} + \cdots + d_t$ in the $m$-ary number system; the corresponding addition chain takes the form
$$\begin{aligned}
&1, 2, 3, \dots, m - 2, m - 1, \\
&\qquad 2d_0, 4d_0, \dots, md_0, md_0 + d_1, \\
&\qquad\qquad 2(md_0 + d_1), 4(md_0 + d_1), \dots, m(md_0 + d_1), m^2 d_0 + md_1 + d_2, \\
&\qquad\qquad\qquad \dots,\qquad\qquad m^t d_0 + m^{t-1}d_1 + \cdots + d_t.
\end{aligned} \tag{4}$$
The length of this chain is $m - 2 + (k + 1)t$; and it can often be reduced by deleting certain elements of the first row that do not occur among the coefficients $d_j$, plus elements among $2d_0, 4d_0, \dots$ that already appear in the first row. Whenever digit $d_j$ is zero, the step at the right end of the corresponding line may, of course, be dropped. Furthermore, as E. G. Thurber has observed [*Duke Math. J.* **40** (1973), 907–913], we can omit all the even numbers (except $2$) in the first row, if we bring values of the form $d_j / 2^e$ into the computation $e$ steps earlier.

The simplest case of the $m$-ary method is the binary method ($m = 2$), when the general scheme (4) simplifies to the “$\text{S}$” and “$\text{X}$” rule mentioned at the beginning of this section: The binary addition chain for $2n$ is the binary chain for $n$ followed by $2n$; for $2n + 1$ it is the binary chain for $2n$ followed by $2n + 1$. From the binary method we conclude that
$$l(2^{e_0} + 2^{e_1} + \cdots + 2^{e_t}) \le e_0 + t, \qquad \text{if } e_0 > e_1 > \cdots > e_t \ge 0. \tag{5}$$
Let us now define two auxiliary functions for convenience in our subsequent discussion:
$$\begin{aligned}
\lambda(n) &= \lfloor \lg n \rfloor; \tag{6} \\
\nu(n) &= \text{number of 1s in the binary representation of } n. \tag{7}
\end{aligned}$$
Thus $\lambda(17) = 4$, $\nu(17) = 2$; these functions may be defined by the recurrence relations
$$\begin{aligned}
\lambda(1) &= 0, \qquad \lambda(2n) = \lambda(2n + 1) = \lambda(n) + 1; \tag{8} \\
\nu(1) &= 1, \qquad \nu(2n) = \nu(n), \qquad \nu(2n + 1) = \nu(n) + 1. \tag{9}
\end{aligned}$$
In terms of these functions, the binary addition chain for $n$ requires exactly $\lambda(n) + \nu(n) - 1$ steps, and (5) becomes
$$l(n) \le \lambda(n) + \nu(n) - 1. \tag{10}$$

<!-- [Vol. 2 | Book Page 467 | PDF Page 479] -->

**Special classes of chains.** We may assume without any loss of generality that an addition chain is *ascending*,
$$1 = a_0 < a_1 < a_2 < \cdots < a_r = n. \tag{11}$$
For if any two $a$’s are equal, one of them may be dropped; and we can also rearrange the sequence (1) into ascending order and remove terms $> n$ without destroying the addition chain property (2). *From now on we shall consider only ascending chains*, without explicitly mentioning this assumption.

It is convenient at this point to define a few special terms relating to addition chains. By definition we have, for $1 \le i \le r$,
$$a_i = a_j + a_k \tag{12}$$
for some $j$ and $k$, $0 \le k \le j < i$. If this relation holds for more than one pair $(j, k)$, we let $j$ be as large as possible. Let us say that step $i$ of (11) is a *doubling*, if $j = k = i - 1$; then $a_i$ has the maximum possible value $2a_{i-1}$ that can follow the ascending chain $1, a_1, \dots, a_{i-1}$. If $j$ (but not necessarily $k$) equals $i - 1$, let us say that step $i$ is a *star step*. The importance of star steps is explained below. Finally let us say that step $i$ is a *small step* if $\lambda(a_i) = \lambda(a_{i-1})$. Since $a_{i-1} < a_i \le 2a_{i-1}$, the quantity $\lambda(a_i)$ is always equal to either $\lambda(a_{i-1})$ or $\lambda(a_{i-1}) + 1$; it follows that, in any chain (11), *the length $r$ is equal to $\lambda(n)$ plus the number of small steps*.

Several elementary relations hold between these types of steps: Step $1$ is always a doubling. A doubling obviously is a star step, but never a small step. A doubling must be followed by a star step. Furthermore if step $i$ is *not* a small step, then step $i + 1$ is either a small step or a star step, or both; putting this another way, if step $i + 1$ is neither small nor star, step $i$ must have been small.

A *star chain* is an addition chain that involves only star steps. This means that each term $a_i$ is the sum of $a_{i-1}$ and a previous $a_k$; the simple “computer” discussed above after Eq. (2) makes use only of the two operations `STA` and `ADD` (not `LDA`) in a star chain, since each new term of the sequence utilizes the preceding result in the accumulator. Most of the addition chains we have discussed so far are star chains. The minimum length of a star chain for $n$ is denoted by $l^*(n)$; clearly
$$l(n) \le l^*(n). \tag{13}$$
We are now ready to derive some nontrivial facts about addition chains. First we can show that there must be fairly many doublings if $r$ is not far from $\lambda(n)$.

**Theorem A.** *If the addition chain (11) includes $d$ doublings and $f = r - d$ nondoublings, then*
$$n \le 2^{d-1}F_{f+3}. \tag{14}$$

*Proof.* By induction on $r = d + f$, we see that (14) is certainly true when $r = 1$. When $r > 1$, there are three cases: If step $r$ is a doubling, then $\frac{1}{2}n = a_{r-1} \le 2^{d-2}F_{f+3}$; hence (14) follows. If steps $r$ and $r - 1$ are both nondoublings, then $a_{r-1} \le 2^{d-1}F_{f+2}$ and $a_{r-2} \le 2^{d-1}F_{f+1}$; hence $n = a_r \le$

<!-- [Vol. 2 | Book Page 468 | PDF Page 480] -->

$a_{r-1} + a_{r-2} \le 2^{d-1}(F_{f+2} + F_{f+1}) = 2^{d-1}F_{f+3}$ by the definition of the Fibonacci sequence. Finally, if step $r$ is a nondoubling but step $r - 1$ is a doubling, then $a_{r-2} \le 2^{d-2}F_{f+2}$ and $n = a_r \le a_{r-1} + a_{r-2} = 3a_{r-2}$. Now $2F_{f+3} - 3F_{f+2} = F_{f+1} - F_f \ge 0$; hence $n \le 2^{d-1}F_{f+3}$ in all cases. $\blacksquare$

The method of proof we have used shows that inequality (14) is “best possible” under the stated assumptions; the addition chain
$$1,\, 2,\, \dots,\, 2^{d-1},\, 2^{d-1}F_3,\, 2^{d-1}F_4,\, \dots,\, 2^{d-1}F_{f+3} \tag{15}$$
has $d$ doublings and $f$ nondoublings.

**Corollary.** *If the addition chain (11) includes $f$ nondoublings and $s$ small steps, then*
$$s \le f \le 3.271s. \tag{16}$$

*Proof.* Obviously $s \le f$. We have $2^{\lambda(n)} \le n \le 2^{d-1}F_{f+3} \le 2^d \phi^f = 2^{\lambda(n)+s}(\phi/2)^f$, since $d + f = \lambda(n) + s$, and since $F_{f+3} \le 2\phi^f$ when $f \ge 0$. Hence $0 \le s\ln 2 + f\ln(\phi/2)$, and (16) follows from the fact that $\ln 2/\ln(2/\phi) \approx 3.2706$. $\blacksquare$

**Values of $l(n)$ for special $n$.** It is easy to show by induction that $a_i \le 2^i$, and therefore $\lg n \le r$ in any addition chain (11). Hence
$$l(n) \ge \lceil \lg n \rceil. \tag{17}$$
This lower bound, together with the upper bound (10) given by the binary method, gives us the values
$$\begin{aligned}
l(2^A) &= A; \tag{18} \\
l(2^A + 2^B) &= A + 1, \qquad \text{if } A > B. \tag{19}
\end{aligned}$$
In other words, the binary method is optimum when $\nu(n) \le 2$. With some further calculation we can extend these formulas to the case $\nu(n) = 3$:

**Theorem B.** $l(2^A + 2^B + 2^C) = A + 2$, *if* $A > B > C$. $\tag{20}$

*Proof.* We can, in fact, prove a stronger result that will be of use to us later in this section: *All addition chains with exactly one small step have one of the following six types* (where all steps indicated by “$\dots$” represent doublings):
- **Type 1.** $1, \dots, 2^A, 2^A + 2^B, \dots, 2^{A+C} + 2^{B+C}$; $A > B \ge 0$, $C \ge 0$.
- **Type 2.** $1, \dots, 2^A, 2^A + 2^B, 2^{A+1} + 2^B, \dots, 2^{A+C+1} + 2^{B+C}$; $A > B \ge 0$, $C \ge 0$.
- **Type 3.** $1, \dots, 2^A, 2^A + 2^{A-1}, 2^{A+1} + 2^{A-1}, 2^{A+2}, \dots, 2^{A+C}$; $A > 0$, $C \ge 2$.
- **Type 4.** $1, \dots, 2^A, 2^A + 2^{A-1}, 2^{A+1} + 2^A, 2^{A+2}, \dots, 2^{A+C}$; $A > 0$, $C \ge 2$.
- **Type 5.** $1, \dots, 2^A, 2^A + 2^{A-1}, \dots, 2^{A+C} + 2^{A+C-1}, 2^{A+C+1} + 2^{A+C-2}, \dots, 2^{A+C+D+1} + 2^{A+C+D-2}$; $A > 0$, $C > 0$, $D \ge 0$.
- **Type 6.** $1, \dots, 2^A, 2^A + 2^B, 2^{A+1}, \dots, 2^{A+C}$; $A > B \ge 0$, $C \ge 1$.

<!-- [Vol. 2 | Book Page 469 | PDF Page 481] -->

A straightforward hand calculation shows that these six types exhaust all possibilities. By the corollary to Theorem A, there are at most three nondoublings when there is one small step; this maximum occurs only in sequences of Type 3. All of the above are star chains, except Type 6 when $B < A - 1$.

The theorem now follows from the observation that
$$l(2^A + 2^B + 2^C) \le A + 2;$$
and $l(2^A + 2^B + 2^C)$ must be greater than $A + 1$, since none of the six possible types have $\nu(n) > 2$. $\blacksquare$

(E. de Jonquières stated without proof in 1894 that $l(n) \ge \lambda(n) + 2$ when $\nu(n) > 2$. The first published demonstration of Theorem B was by A. A. Gioia, M. V. Subbarao, and M. Sugunamma in *Duke Math. J.* **29** (1962), 481–487.)

The calculation of $l(2^A + 2^B + 2^C + 2^D)$, when $A > B > C > D$, is more involved. By the binary method it is at most $A + 3$, and by the proof of Theorem B it is at least $A + 2$. The value $A + 2$ is possible, since we know that the binary method is not optimal when $n = 15$ or $n = 23$. The complete behavior when $\nu(n) = 4$ can be determined, as we shall now see.

**Theorem C.** *If $\nu(n) \ge 4$ then $l(n) \ge \lambda(n) + 3$, except in the following circumstances when $A > B > C > D$ and $l(2^A + 2^B + 2^C + 2^D)$ equals $A + 2$:*
- **Case 1.** $A - B = C - D$. (Example: $n = 15$.)
- **Case 2.** $A - B = C - D + 1$. (Example: $n = 23$.)
- **Case 3.** $A - B = 3$, $C - D = 1$. (Example: $n = 39$.)
- **Case 4.** $A - B = 5$, $B - C = C - D = 1$. (Example: $n = 135$.)

*Proof.* When $l(n) = \lambda(n) + 2$, there is an addition chain for $n$ having just two small steps; such an addition chain starts out as one of the six types in the proof of Theorem B, followed by a small step, followed by a sequence of nonsmall steps. Let us say that $n$ is “special” if $n = 2^A + 2^B + 2^C + 2^D$ for one of the four cases listed in the theorem. We can obtain addition chains of the required form for each special $n$, as shown in exercise 13; therefore it remains for us to prove that no chain with exactly two small steps contains any elements with $\nu(a_i) \ge 4$ except when $a_i$ is special.

Let a “counterexample chain” be an addition chain with two small steps such that $\nu(a_r) \ge 4$, but $a_r$ is not special. If counterexample chains exist, let $1 = a_0 < a_1 < \cdots < a_r = n$ be a counterexample chain of shortest possible length. Then step $r$ is not a small step, since none of the six types in the proof of Theorem B can be followed by a small step with $\nu(n) \ge 4$ except when $n$ is special. Furthermore, step $r$ is not a doubling, otherwise $a_0, \dots, a_{r-1}$ would be a shorter counterexample chain; and step $r$ is a star step, otherwise $a_0, \dots, a_{r-2}, a_r$ would be a shorter counterexample chain. Thus
$$a_r = a_{r-1} + a_{r-k}, \qquad k \ge 2; \qquad \text{and }\, \lambda(a_r) = \lambda(a_{r-1}) + 1. \tag{21}$$

<!-- [Vol. 2 | Book Page 470 | PDF Page 482] -->

Let $c$ be the number of carries that occur when $a_{r-1}$ is added to $a_{r-k}$ in the binary number system by Algorithm 4.3.1A. Using the fundamental relation
$$\nu(a_r) = \nu(a_{r-1}) + \nu(a_{r-k}) - c, \tag{22}$$
we can prove that *step $r - 1$ is not a small step* (see exercise 14).

Let $m = \lambda(a_{r-1})$. Since neither $r$ nor $r - 1$ is a small step, $c \ge 2$; and $c = 2$ can hold only when $a_{r-1} \ge 2^m + 2^{m-1}$.

Now let us suppose that $r - 1$ is not a star step. Then $r - 2$ is a small step, and $a_0, \dots, a_{r-3}, a_{r-1}$ is a chain with only one small step; hence $\nu(a_{r-1}) \le 2$ and $\nu(a_{r-2}) \le 4$. The relation (22) can now hold only if $\nu(a_r) = 4$, $\nu(a_{r-1}) = 2$, $k = 2$, $c = 2$, $\nu(a_{r-2}) = 4$. From $c = 2$ we conclude that $a_{r-1} = 2^m + 2^{m-1}$; hence $a_0, a_1, \dots, a_{r-3} = 2^{m-1} + 2^{m-2}$ is an addition chain with only one small step, and it must be of Type 1, so $a_r$ belongs to Case 3. Thus *$r - 1$ is a star step*.

Now assume that $a_{r-1} = 2^t a_{r-k}$ for some $t$. If $\nu(a_{r-1}) \le 3$, then by (22), $c = 2$, $k = 2$, and we see that $a_r$ must belong to Case 3. On the other hand, if $\nu(a_{r-1}) = 4$ then $a_{r-1}$ is special, and it is easy to see by considering each case that $a_r$ also belongs to one of the four cases. (Case 4 arises, for example, when $a_{r-1} = 90$, $a_{r-k} = 45$; or $a_{r-1} = 120$, $a_{r-k} = 15$.) Therefore we may conclude that $a_{r-1} \ne 2^t a_{r-k}$ for any $t$.

We have proved that $a_{r-1} = a_{r-2} + a_{r-q}$ for some $q \ge 2$. If $k = 2$, then $q > 2$, and $a_0, a_1, \dots, a_{r-2}, 2a_{r-2}, 2a_{r-2} + a_{r-q} = a_r$ is a counterexample sequence in which $k > 2$; therefore we may assume that $k > 2$.

Let us now suppose that $\lambda(a_{r-k}) = m - 1$; the case $\lambda(a_{r-k}) < m - 1$ may be ruled out by similar arguments, as shown in exercise 14. If $k = 4$, both $r - 2$ and $r - 3$ are small steps; hence $a_{r-4} = 2^{m-1}$, and (22) is impossible. Therefore $k = 3$; step $r - 2$ is small, $\nu(a_{r-3}) = 2$, $c = 2$, $a_{r-1} \ge 2^m + 2^{m-1}$, and $\nu(a_{r-1}) = 4$. There must be at least two carries when $a_{r-2}$ is added to $a_{r-1} - a_{r-2}$; hence $\nu(a_{r-2}) = 4$, and $a_{r-2}$ (being special and $\ge \frac{1}{2}a_{r-1}$) has the form $2^{m-1} + 2^{m-2} + 2^{d+1} + 2^d$ for some $d$. Now $a_{r-1}$ is either $2^m + 2^{m+1} + 2^{d+1} + 2^d$ or $2^m + 2^{m-1} + 2^{d+2} + 2^{d+1}$, and in both cases $a_{r-3}$ must be $2^{m-1} + 2^{m-2}$, so $a_r$ belongs to Case 3. $\blacksquare$

E. G. Thurber [*Pacific J. Math.* **49** (1973), 229–242] has extended Theorem C to show that $l(n) \ge \lambda(n) + 4$ when $\nu(n) > 8$. It seems reasonable to conjecture that $l(n) \ge \lambda(n) + \lg \nu(n)$ in general, since A. Schönhage has come very close to proving this (see exercise 28).

**\*Asymptotic values.** Theorem C indicates that it is probably quite difficult to get exact values of $l(n)$ for large $n$, when $\nu(n) > 4$; however, we can determine the approximate behavior in the limit as $n \to \infty$.

**Theorem D** (A. Brauer, *Bull. Amer. Math. Soc.* **45** (1939), 736–739).
$$\lim_{n\to\infty} l^*(n)/\lambda(n) = \lim_{n\to\infty} l(n)/\lambda(n) = 1. \tag{23}$$

*Proof.* The addition chain (4) for the $2^k$-ary method is a star chain if we delete the second occurrence of any element that appears twice in the chain; for if $a_i$
<!-- [Vol. 2 | Book Page 471 | PDF Page 483] -->
is the first element among $2d_0$, $4d_0$, $\dots$ of the second line that is not present in the first line, we have $a_i \le 2(m - 1)$; hence $a_i = (m - 1) + a_j$ for some $a_j$ in the first line. By totaling up the length of the chain, we have
$$\lambda(n) \le l(n) \le l^*(n) < (1 + 1/k)\lg n + 2^k \tag{24}$$
for all $k \ge 1$. The theorem follows if we choose, say, $k = \lfloor \frac{1}{2}\lg \lambda(n) \rfloor$. $\blacksquare$

If we let $k = \lambda\lambda(n) - 2\lambda\lambda\lambda(n)$ in (24) for large $n$, where $\lambda\lambda(n)$ denotes $\lambda(\lambda(n))$, we obtain the stronger asymptotic bound
$$l(n) \le l^*(n) \le \lambda(n) + \lambda(n)/\lambda\lambda(n) + O\bigl(\lambda(n)\lambda\lambda\lambda(n)/\lambda\lambda(n)^2\bigr). \tag{25}$$
The second term $\lambda(n)/\lambda\lambda(n)$ is essentially the best that can be obtained from (24). A much deeper analysis of lower bounds can be carried out, to show that this term $\lambda(n)/\lambda\lambda(n)$ is, in fact, essential in (25). In order to see why this is so, let us consider the following fact:

**Theorem E** (Paul Erdős, *Acta Arithmetica* **6** (1960), 77–81). *Let $\epsilon$ be a positive real number. The number of addition chains* (11) *such that*
$$\lambda(n) = m, \qquad r \le m + (1 - \epsilon)m/\lambda(m) \tag{26}$$
*is less than $\alpha^m$, for some $\alpha < 2$, for all suitably large $m$.* (In other words, the number of addition chains so short that (26) is satisfied is substantially less than the number of values of $n$ such that $\lambda(n) = m$, when $m$ is large.)

*Proof.* We want to estimate the number of possible addition chains, and for this purpose our first goal is to get an improvement of Theorem A that enables us to deal more satisfactorily with nondoublings.

**Lemma P.** *Let $\delta < \sqrt{2} - 1$ be a fixed positive real number. Call step $i$ of an addition chain a "ministep" if it is not a doubling and if $a_i < a_j(1 + \delta)^{i - j}$ for some $j$, where $0 \le j < i$. If the addition chain contains $s$ small steps and $t$ ministeps, then*
$$t \le s/(1 - \theta), \qquad \text{where } (1 + \delta)^2 = 2^\theta. \tag{27}$$

*Proof.* For each ministep $i_k$, $1 \le k \le t$, we have $a_{i_k} < a_{j_k}(1 + \delta)^{i_k - j_k}$ for some $j_k < i_k$. Let $I_1$, $\dots$, $I_t$ be the intervals $(j_1 \mathinner{.\,.} i_1]$, $\dots$, $(j_t \mathinner{.\,.} i_t]$, where the notation $(j \mathinner{.\,.} i]$ stands for the set of all integers $k$ such that $j < k \le i$. It is possible (see exercise 17) to find nonoverlapping intervals $J_1$, $\dots$, $J_h = (j'_1 \mathinner{.\,.} i'_1]$, $\dots$, $(j'_h \mathinner{.\,.} i'_h]$ such that
$$\begin{aligned}
I_1 \cup \dots \cup I_t &= J_1 \cup \dots \cup J_h, \\
a_{i'_k} &< a_{j'_k}(1 + \delta)^{2(i'_k - j'_k)}, \qquad \text{for } 1 \le k \le h.
\end{aligned} \tag{28}$$
Now for all steps $i$ outside of the intervals $J_1$, $\dots$, $J_h$ we have $a_i \le 2a_{i-1}$; hence if we let
$$q = (i'_1 - j'_1) + \dots + (i'_h - j'_h),$$
we have $2^{\lambda(n)} \le n \le 2^{r - q}(1 + \delta)^{2q} = 2^{\lambda(n) + s - (1 - \theta)q} \le 2^{\lambda(n) + s - (1 - \theta)t}$. $\blacksquare$

<!-- [Vol. 2 | Book Page 472 | PDF Page 484] -->
Returning to the proof of Theorem E, let us choose $\delta = 2^{\epsilon/4} - 1$, and let us divide the $r$ steps of each addition chain into three classes:
$$t \text{ ministeps}, \qquad u \text{ doublings}, \qquad v \text{ other steps}, \qquad t + u + v = r. \tag{29}$$
Counting another way, we have $s$ small steps, where $s + m = r$. By the hypotheses, Theorem A, and Lemma P, we obtain the relations
$$s \le (1 - \epsilon)m/\lambda(m), \qquad t + v \le 3.271s, \qquad t \le s/(1 - \epsilon/2). \tag{30}$$
Given $s$, $t$, $u$, $v$ satisfying these conditions, there are
$$\binom{r}{t, u, v} = \binom{r}{t + v}\binom{t + v}{v} \tag{31}$$
ways to assign the steps to the specified classes. Given such a distribution of the steps, let us consider how the non-ministeps can be selected: If step $i$ is one of the "other" steps in (29), $a_i \ge (1 + \delta)a_{i-1}$, so $a_i = a_j + a_k$, where $\delta a_{i-1} \le a_k \le a_j \le a_{i-1}$. Also $a_j \le a_i/(1 + \delta)^{i - j} \le 2a_{i-1}/(1 + \delta)^{i - j}$, so $\delta \le 2/(1 + \delta)^{i - j}$. This gives at most $\beta$ choices for $j$, where $\beta$ is a constant that depends only on $\delta$. There are also at most $\beta$ choices for $k$, so the number of ways to assign $j$ and $k$ for each of the non-ministeps is at most
$$\beta^{2v}. \tag{32}$$

Finally, once the "$j$" and "$k$" have been selected for each of the non-ministeps, there are fewer than
$$\binom{r^2}{t} \tag{33}$$
ways to choose the $j$ and the $k$ for the ministeps: We select $t$ distinct pairs $(j_1, k_1)$, $\dots$, $(j_t, k_t)$ of indices in the range $0 \le k_h \le j_h < r$, in fewer than (33) ways. Then for each ministep $i$, in turn, we use a pair of indices $(j_h, k_h)$ such that
- a) $j_h < i$;
- b) $a_{j_h} + a_{k_h}$ is as small as possible among the pairs not already used for smaller ministeps $i$;
- c) $a_i = a_{j_h} + a_{k_h}$ satisfies the definition of ministep.

If no such pair $(j_h, k_h)$ exists, we get no addition chain; on the other hand, any addition chain with ministeps in the designated places must be selected in one of these ways, so (33) is an upper bound on the possibilities.

Thus the total number of possible addition chains satisfying (26) is bounded by (31) times (32) times (33), summed over all relevant $s$, $t$, $u$, and $v$. The proof of Theorem E can now be completed by means of a rather standard estimation of these functions (exercise 18). $\blacksquare$

**Corollary.** *The value of $l(n)$ is asymptotically $\lambda(n) + \lambda(n)/\lambda\lambda(n)$, for almost all $n$. More precisely, there is a function $f(n)$ such that $f(n) \to 0$ as $n \to \infty$, and*
$$\Pr\bigl(|l(n) - \lambda(n) - \lambda(n)/\lambda\lambda(n)| \ge f(n)\lambda(n)/\lambda\lambda(n)\bigr) = 0. \tag{34}$$
(See Section 3.5 for the definition of this probability "Pr".)

<!-- [Vol. 2 | Book Page 473 | PDF Page 485] -->
*Proof.* The upper bound (25) shows that (34) holds without the absolute value signs. The lower bound comes from Theorem E, if we let $f(n)$ decrease to zero slowly enough so that, when $f(n) \le \epsilon$, the value $N$ is so large that at most $\epsilon N$ values $n \le N$ have $l(n) \le \lambda(n) + (1 - \epsilon)\lambda(n)/\lambda\lambda(n)$. $\blacksquare$

**\*Star chains.** Optimistic people find it reasonable to suppose that $l(n) = l^*(n)$; given an addition chain of minimal length $l(n)$, it appears hard to believe that we cannot find one of the same length that satisfies the (apparently mild) star condition. But in 1958 Walter Hansen proved the remarkable theorem that, for certain large values of $n$, the value of $l(n)$ is definitely less than $l^*(n)$, and he also proved several related theorems that we shall now investigate.

Hansen's theorems begin with an investigation of the detailed structure of a star chain. Let $n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t}$, where $e_0 > e_1 > \dots > e_t \ge 0$, and let $1 = a_0 < a_1 < \dots < a_r = n$ be a star chain for $n$. If there are $d$ doublings in this chain, we define the auxiliary sequence
$$0 = d_0 \le d_1 \le d_2 \le \dots \le d_r = d, \tag{35}$$
where $d_i$ is the number of doublings among steps $1$, $2$, $\dots$, $i$. We also define a sequence of "multisets" $S_0$, $S_1$, $\dots$, $S_r$, which keep track of the powers of $2$ present in the chain. (A *multiset* is a mathematical entity that is like a set, but it is allowed to contain repeated elements; an object may be an element of a multiset several times, and its multiplicity of occurrences is relevant. See exercise 19 for familiar examples of multisets.) The multisets $S_i$ are defined by the rules
- a) $S_0 = \{0\}$;
- b) If $a_{i+1} = 2a_i$, then $S_{i+1} = S_i + 1 = \{x + 1 \mid x \in S_i\}$;
- c) If $a_{i+1} = a_i + a_k$, $k < i$, then $S_{i+1} = S_i \uplus S_k$.

(The symbol $\uplus$ means that the multisets are combined, adding the multiplicities.) From this definition it follows that
$$a_i = \sum_{x \in S_i} 2^x, \tag{36}$$
where the terms in this sum are not necessarily distinct. In particular,
$$n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t} = \sum_{x \in S_r} 2^x. \tag{37}$$
The number of elements in the latter sum is at most $2^f$, where $f = r - d$ is the number of nondoublings.

Since $n$ has two different binary representations in (37), we can partition the multiset $S_r$ into multisets $M_0$, $M_1$, $\dots$, $M_t$ such that
$$2^{e_j} = \sum_{x \in M_j} 2^x, \qquad 0 \le j \le t. \tag{38}$$
This can be done by arranging the elements of $S_r$ into nondecreasing order $x_1 \le x_2 \le \dots$ and taking $M_t = \{x_1, x_2, \dots, x_k\}$, where $2^{x_1} + \dots + 2^{x_k} = 2^{e_t}$.

<!-- [Vol. 2 | Book Page 474 | PDF Page 486] -->
This must be possible, since $e_t$ is the smallest of the $e$'s. Similarly, $M_{t-1} = \{x_{k+1}, x_{k+2}, \dots, x_{k'}\}$, and so on; the process is easily visualized in binary notation. An example appears below.

Let $M_j$ contain $m_j$ elements (counting multiplicities); then $m_j \le 2^f - t$, since $S_r$ has at most $2^f$ elements and it has been partitioned into $t + 1$ nonempty multisets. By Eq. (38), we can see that
$$e_j \ge x > e_j - m_j, \qquad \text{for all } x \in M_j. \tag{39}$$

Our examination of the star chain's structure is completed by forming the multisets $M_{ij}$ that record the ancestral history of $M_j$. The multiset $S_i$ is partitioned into $t + 1$ multisets as follows:
- a) $M_{rj} = M_j$;
- b) If $a_{i+1} = 2a_i$, then $M_{ij} = M_{(i+1)j} - 1 = \{x - 1 \mid x \in M_{(i+1)j}\}$;
- c) If $a_{i+1} = a_i + a_k$, $k < i$, then (since $S_{i+1} = S_i \uplus S_k$) we let $M_{ij} = M_{(i+1)j}$ minus $S_k$, that is, we remove the elements of $S_k$ from $M_{(i+1)j}$. If some element of $S_k$ appears in two or more different multisets $M_{(i+1)j}$, we remove it from the set with the largest possible value of $j$; this rule uniquely defines $M_{ij}$ for each $j$, when $i$ is fixed.

From this definition it follows that
$$e_j + d_i - d \ge x > e_j + d_i - d - m_j, \qquad \text{for all } x \in M_{ij}. \tag{40}$$

As an example of this detailed construction, let us consider the star chain $1$, $2$, $3$, $5$, $10$, $20$, $23$, for which $t = 3$, $r = 6$, $d = 3$, $f = 3$. We obtain the following array of multisets:

$$\begin{array}{r|c|c|c|c|c|c|c|l}
\cline{2-8}
(d_0, d_1, \dots, d_6): & 0 & 1 & 1 & 1 & 2 & 3 & 3 & \\
\cline{2-8}
(a_0, a_1, \dots, a_6): & 1 & 2 & 3 & 5 & 10 & 20 & 23 & \\
\cline{2-8}
(M_{03}, M_{13}, \dots, M_{63}): & & & & & & & 0 & M_3 \quad e_3 = 0,\, m_3 = 1 \\
\cline{2-8}
(M_{02}, M_{12}, \dots, M_{62}): & & & & & & & 1 & M_2 \quad e_2 = 1,\, m_2 = 1 \\
\cline{2-8}
(M_{01}, M_{11}, \dots, M_{61}): & & & 0 & 0 & 1 & 2 & 2 & M_1 \quad e_1 = 2,\, m_1 = 1 \\
\cline{2-8}
\smash{\raisebox{-0.6em}{$(M_{00}, M_{10}, \dots, M_{60}):\left\{\rule{0pt}{1.3em}\right.$}} & 0 & 1 & 1 & 1 & 2 & 3 & 3 & \smash{\raisebox{-0.6em}{$\left.\rule{0pt}{1.3em}\right\} M_0 \quad e_0 = 4,\, m_0 = 2$}} \\
\cline{2-8}
 & & & & 1 & 2 & 3 & 3 & \\
\cline{2-8}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{S_0} & \multicolumn{1}{c}{S_1} & \multicolumn{1}{c}{S_2} & \multicolumn{1}{c}{S_3} & \multicolumn{1}{c}{S_4} & \multicolumn{1}{c}{S_5} & \multicolumn{1}{c}{S_6} &
\end{array}$$

Thus $M_{40} = \{2, 2\}$, etc. From the construction we can see that $d_i$ is the largest element of $S_i$; hence
$$d_i \in M_{i0}. \tag{41}$$

The most important part of this structure comes from Eq. (40); one of its immediate consequences is

**Lemma K.** *If $M_{ij}$ and $M_{uv}$ both contain a common integer $x$, then*
$$-m_v < (e_j - e_v) - (d_u - d_i) < m_j. \quad \blacksquare \tag{42}$$

Although Lemma K may not look extremely powerful, it says (when $m_j$ and $m_v$ are reasonably small and when $M_{ij}$ contains an element in common

<!-- [Vol. 2 | Book Page 475 | PDF Page 487] -->
with $M_{uv}$) that the number of doublings between steps $u$ and $i$ is approximately equal to the difference between the exponents $e_v$ and $e_j$. This imposes a certain amount of regularity on the addition chain; and it suggests that we might be able to prove a result analogous to Theorem B above, that $l^*(n) = e_0 + t$, if the exponents $e_j$ are far enough apart. The next theorem shows how this can in fact be done.

**Theorem H** (W. Hansen, *Crelle* **202** (1959), 129–136). *Let $n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t}$, where $e_0 > e_1 > \dots > e_t \ge 0$. If*
$$e_0 > 2e_1 + 2.271(t - 1) \qquad \text{and} \qquad e_{i-1} \ge e_i + 2m \quad \text{for } 1 \le i \le t, \tag{43}$$
*where $m = 2^{\lfloor 3.271(t-1) \rfloor} - t$, then $l^*(n) = e_0 + t$.*

*Proof.* We may assume that $t > 2$, since the result of the theorem is true without restriction on the $e$'s when $t \le 2$. Suppose that we have a star chain $1 = a_0 < a_1 < \dots < a_r = n$ for $n$ with $r \le e_0 + t - 1$. Let the integers $d$, $f$, $d_0$, $\dots$, $d_r$, and the multisets $M_{ij}$ and $S_i$, reflect the structure of this chain, as defined above. By the corollary to Theorem A, we know that $f \le \lfloor 3.271(t - 1) \rfloor$; therefore the value of $m$ is a bona fide upper bound for the number $m_j$ of elements in each multiset $M_j$.

In the summation
$$a_i = \biggl(\sum_{x \in M_{i0}} 2^x\biggr) + \biggl(\sum_{x \in M_{i1}} 2^x\biggr) + \dots + \biggl(\sum_{x \in M_{it}} 2^x\biggr),$$
no carries propagate from the term corresponding to $M_{ij}$ to the term corresponding to $M_{i(j-1)}$, if we think of this sum as being carried out in the binary number system, since the $e$'s are so far apart. (See (40).) In particular, the sum of all the terms for $j \ne 0$ will not carry up to affect the terms for $j = 0$, so we must have
$$a_i \ge \sum_{x \in M_{i0}} 2^x \ge 2^{\lambda(a_i)}, \qquad 0 \le i \le r. \tag{44}$$

In order to prove Theorem H, we would like to show that in some sense the $t$ extra powers of $n$ must be put in "one at a time," so we want to find a way to tell at which step each of these terms essentially enters the addition chain.

Let $j$ be a number between $1$ and $t$. Since $M_{0j}$ is empty and $M_{rj} = M_j$ is nonempty, we can find the *first* step $i$ for which $M_{ij}$ is not empty.

From the way in which the $M_{ij}$ are defined, we know that step $i$ is a nondoubling: $a_i = a_{i-1} + a_u$ for some $u < i - 1$. We also know that all the elements of $M_{ij}$ are elements of $S_u$. We will prove that $a_u$ must be relatively small compared to $a_i$.

Let $x_j$ be an element of $M_{ij}$. Then since $x_j \in S_u$, there is some $v$ for which $x_j \in M_{uv}$. It follows that
$$d_i - d_u > m, \tag{45}$$
that is, at least $m + 1$ doublings occur between steps $u$ and $i$. For if $d_i - d_u \le m$, Lemma K tells us that $|e_j - e_v| < 2m$; hence $v = j$. But this is impossible, because $M_{uj}$ is empty by our choice of step $i$.

<!-- [Vol. 2 | Book Page 476 | PDF Page 488] -->
All elements of $S_u$ are less than or equal to $e_1 + d_i - d$. For if $x \in S_u \subseteq S_i$ and $x > e_1 + d_i - d$, then $x \in M_{u0}$ and $x \in M_{i0}$ by (40); so Lemma K implies that $|d_i - d_u| < m$, contradicting (45). In fact, this argument proves that $M_{i0}$ has no elements in common with $S_u$, so $M_{(i-1)0} = M_{i0}$. From (44) we have $a_{i-1} \ge 2^{\lambda(a_i)}$, and therefore *step $i$ is a small step*.

We can now deduce what is probably the key fact in this entire proof: *All elements of $S_u$ are in $M_{u0}$.* For if not, let $x$ be an element of $S_u$ with $x \notin M_{u0}$. Since $x \ge 0$, (40) implies that $e_1 \ge d - d_u$, hence
$$e_0 = f + d - s \le 2.271s + d \le 2.271(t - 1) + e_1 + d_u.$$
By hypothesis (43), this implies $d_u > e_1$. But $d_u \in S_u$ by (41), and it cannot be in $M_{i0}$, hence $d_u \le e_1 + d_i - d \le e_1$, a contradiction.

Going back to our element $x_j$ in $M_{ij}$, we have $x_j \in M_{uv}$; and we have proved that $v = 0$. Therefore, by equation (40) again,
$$e_0 + d_u - d \ge x_j > e_0 + d_u - d - m_0. \tag{46}$$

For all $j = 1$, $2$, $\dots$, $t$ we have determined a number $x_j$ satisfying (46), and a small step $i$ at which the term $2^{e_j}$ may be said to have entered into the addition chain. If $j \ne j'$, the step $i$ at which this occurs cannot be the same for both $j$ and $j'$; for (46) would tell us that $|x_j - x_{j'}| < m$, while elements of $M_{ij}$ and $M_{ij'}$ must differ by more than $m$, since $e_j$ and $e_{j'}$ are so far apart. We are forced to conclude that the chain contains at least $t$ small steps; but this is a contradiction. $\blacksquare$

**Theorem F** (W. Hansen).
$$l(2^A + xy) \le A + \nu(x) + \nu(y) - 1, \qquad \text{if } \lambda(x) + \lambda(y) \le A. \tag{47}$$

*Proof.* An addition chain (which is *not* a star chain in general) may be constructed by combining the binary and factor methods. Let $x = 2^{x_1} + \dots + 2^{x_u}$ and $y = 2^{y_1} + \dots + 2^{y_v}$, where $x_1 > \dots > x_u \ge 0$ and $y_1 > \dots > y_v \ge 0$.

The first steps of the chain form successive powers of $2$, until $2^{A - y_1}$ is reached; in between these steps, the additional values $2^{x_{u-1}} + 2^{x_u}$, $2^{x_{u-2}} + 2^{x_{u-1}} + 2^{x_u}$, $\dots$, and $x$ are inserted in the appropriate places. After a chain up to $2^{A - y_i} + x(2^{y_1 - y_i} + \dots + 2^{y_{i-1} - y_i})$ has been formed, we continue by adding $x$ and doubling the resulting sum $y_i - y_{i+1}$ times; this yields
$$2^{A - y_{i+1}} + x(2^{y_1 - y_{i+1}} + \dots + 2^{y_i - y_{i+1}}).$$
If this construction is done for $i = 1$, $2$, $\dots$, $v$, assuming for convenience that $y_{v+1} = 0$, we have an addition chain for $2^A + xy$ as desired. $\blacksquare$

Theorem F enables us to find values of $n$ for which $l(n) < l^*(n)$, since Theorem H gives an explicit value of $l^*(n)$ in certain cases. For example, let $x = 2^{1016} + 1$, $y = 2^{2032} + 1$, and let
$$n = 2^{6103} + xy = 2^{6103} + 2^{3048} + 2^{2032} + 2^{1016} + 1.$$

<!-- [Vol. 2 | Book Page 477 | PDF Page 489] -->
According to Theorem F, we have $l(n) \le 6106$. But Theorem H also applies, with $m = 508$, and this proves that $l^*(n) = 6107$.

Extensive computer calculations have shown that $n = 12509$ is the smallest value with $l(n) < l^*(n)$. No star chain for this value of $n$ is as short as the sequence $1$, $2$, $4$, $8$, $16$, $17$, $32$, $64$, $128$, $256$, $512$, $1024$, $1041$, $2082$, $4164$, $8328$, $8345$, $12509$. The smallest $n$ with $\nu(n) = 5$ and $l(n) \ne l^*(n)$ is $16537 = 2^{14} + 9 \cdot 17$ (see exercise 15).

Jan van Leeuwen has generalized Theorem H to show that
$$l^*(k 2^{e_0}) + t \le l^*(kn) \le l^*(k 2^{e_t}) + e_0 - e_t + t$$
for all fixed $k \ge 1$, if the exponents $e_0 > \dots > e_t$ are far enough apart [*Crelle* **295** (1977), 202–207].

**Some conjectures.** Although it was reasonable to guess at first glance that $l(n) = l^*(n)$, we have now seen that this is false. Another plausible conjecture [first made by A. Goulard, and supposedly "proved" by E. de Jonquières in *L'Interméd. des math.* **2** (1895), 125–126] is that $l(2n) = l(n) + 1$; a doubling step is so efficient, it seems unlikely that there could be any shorter chain for $2n$ than to add a doubling step to the shortest chain for $n$. But computer calculations show that this conjecture also fails, since $l(191) = l(382) = 11$. (A star chain of length $11$ for $382$ is not hard to find; for example, $1$, $2$, $4$, $5$, $9$, $14$, $23$, $46$, $92$, $184$, $198$, $382$. The number $191$ is minimal such that $l(n) = 11$, and it seems to be nontrivial to prove by hand that $l(191) > 10$. The author's computer-generated proof of this fact, using a backtrack method that will be sketched in Section 7.2.2, involved a detailed examination of $948$ cases.) The smallest four values of $n$ such that $l(2n) = l(n)$ are $n = 191$, $701$, $743$, $1111$; E. G. Thurber proved in *Pacific J. Math.* **49** (1973), 229–242, that the third of these is a member of an infinite family of such $n$, namely $23 \cdot 2^k + 7$ for all $k \ge 5$. It seems reasonable to conjecture that $l(2n) \ge l(n)$, but even this may be false. Kevin R. Hebb has shown that $l(n) - l(mn)$ can get arbitrarily large, for all fixed integers $m$ not a power of $2$ [*Notices Amer. Math. Soc.* **21** (1974), A-294]. The smallest case in which $l(mn) < l(n)$ is $l\bigl((2^{13} + 1)/3\bigr) = 15$.

Let $c(r)$ be the smallest value of $n$ such that $l(n) = r$. The computation of $l(n)$ seems to be hardest for this sequence of $n$'s, which begins as follows:

$$\begin{array}{rr@{\qquad\qquad}rr@{\qquad\qquad}rr}
r & c(r) & r & c(r) & r & c(r) \\[2pt]
1 & 2 & 10 & 127 & 19 & 18287 \\
2 & 3 & 11 & 191 & 20 & 34303 \\
3 & 5 & 12 & 379 & 21 & 65131 \\
4 & 7 & 13 & 607 & 22 & 110591 \\
5 & 11 & 14 & 1087 & 23 & 196591 \\
6 & 19 & 15 & 1903 & 24 & 357887 \\
7 & 29 & 16 & 3583 & 25 & 685951 \\
8 & 47 & 17 & 6271 & 26 & 1176431 \\
9 & 71 & 18 & 11231 & 27 & 2211837
\end{array}$$

<!-- [Vol. 2 | Book Page 478 | PDF Page 490] -->
For $r \le 11$, the value of $c(r)$ is approximately equal to $c(r - 1) + c(r - 2)$, and this fact led to speculation by several people that $c(r)$ grows like the function $\phi^r$; but the result of Theorem D $\bigl($with $n = c(r)\bigr)$ implies that $r/\lg c(r) \to 1$ as $r \to \infty$. [The values listed here for $r > 18$ have been computed by Achim Flammenkamp, except that $c(24)$ was first computed by Daniel Bleichenbacher. Flammenkamp notes that $c(r)$ is fairly well approximated by the formula $2^r \exp(-\theta r/\lg r)$ for $10 \le r \le 27$, where $\theta$ is near $\ln 2$; this agrees nicely with the upper bound (25). Several people had conjectured at one time that $c(r)$ would always be a prime number, in view of the factor method; but $c(15)$, $c(18)$, and $c(21)$ are all divisible by $11$. Perhaps no conjecture about addition chains is safe!

Tabulated values of $l(n)$ show that this function is surprisingly smooth; for example, $l(n) = 13$ for all $n$ in the range $1125 \le n \le 1148$. The computer calculations show that a table of $l(n)$ may be prepared for $2 \le n \le 1000$ by using the formula
$$l(n) = \min\bigl(l(n - 1) + 1, \, l_n\bigr) - \delta_n, \tag{48}$$
where $l_n = \infty$ if $n$ is prime, otherwise $l_n = l(p) + l(n/p)$ if $p$ is the smallest prime dividing $n$; and $\delta_n = 1$ for $n$ in Table 1, $\delta_n = 0$ otherwise.

Let $d(r)$ be the number of solutions $n$ to the equation $l(n) = r$. The following table lists the first few values of this function, according to Flammenkamp:

$$\begin{array}{rr@{\qquad}rr@{\qquad}rr@{\qquad}rr@{\qquad}rr}
r & d(r) & r & d(r) & r & d(r) & r & d(r) & r & d(r) \\[2pt]
1 & 1 & 6 & 15 & 11 & 246 & 16 & 4490 & 21 & 90371 \\
2 & 2 & 7 & 26 & 12 & 432 & 17 & 8170 & 22 & 165432 \\
3 & 3 & 8 & 44 & 13 & 772 & 18 & 14866 & 23 & 303475 \\
4 & 5 & 9 & 78 & 14 & 1382 & 19 & 27128 & 24 & 558275 \\
5 & 9 & 10 & 136 & 15 & 2481 & 20 & 49544 & 25 & 1028508
\end{array}$$

Surely $d(r)$ must be an increasing function of $r$, but there is no evident way to prove this seemingly simple assertion, much less to determine the asymptotic growth of $d(r)$ for large $r$.

The most famous problem about addition chains that is still outstanding is the *Scholz–Brauer conjecture*, which states that
$$l(2^n - 1) \le n - 1 + l(n). \tag{49}$$
Computer calculations show, in fact, that equality holds in (49) for $1 \le n \le 24$; and hand calculations by E. G. Thurber [*Discrete Math.* **16** (1976), 279–289] have shown that equality holds also for $n = 32$. Much of the research on addition chains has been devoted to attempts to prove (49); addition chains for the number $2^n - 1$, which has so many ones in its binary representation, are of special interest, since this is the worst case for the binary method. Arnold Scholz coined the name "addition chain" (in German) and posed (49) as a problem in 1937 [*Jahresbericht der deutschen Mathematiker-Vereinigung*, Abteilung II, **47** (1937), 41–42]; Alfred Brauer proved in 1939 that
$$l^*(2^n - 1) \le n - 1 + l^*(n). \tag{50}$$

<!-- [Vol. 2 | Book Page 479 | PDF Page 491] -->

**Table 1**
VALUES OF $n$ FOR SPECIAL ADDITION CHAINS

| | | | | | | | | | | | | | | |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 23 | 163 | 229 | 319 | 371 | 413 | 453 | 553 | 599 | 645 | 707 | 741 | 813 | 849 | 903 |
| 43 | 165 | 233 | 323 | 373 | 419 | 455 | 557 | 611 | 659 | 709 | 749 | 825 | 863 | 905 |
| 59 | 179 | 281 | 347 | 377 | 421 | 457 | 561 | 619 | 667 | 711 | 759 | 835 | 869 | 923 |
| 77 | 203 | 283 | 349 | 381 | 423 | 479 | 569 | 623 | 669 | 713 | 779 | 837 | 887 | 941 |
| 83 | 211 | 293 | 355 | 382 | 429 | 503 | 571 | 631 | 677 | 715 | 787 | 839 | 893 | 947 |
| 107 | 213 | 311 | 359 | 395 | 437 | 509 | 573 | 637 | 683 | 717 | 803 | 841 | 899 | 955 |
| 149 | 227 | 317 | 367 | 403 | 451 | 551 | 581 | 643 | 691 | 739 | 809 | 845 | 901 | 983 |

Hansen's theorems show that $l(n)$ can be less than $l^*(n)$, so more work is definitely necessary in order to prove or disprove (49). As a step in this direction, Hansen has defined the concept of an *$l^0$-chain*, which lies "between" $l$-chains and $l^*$-chains. In an $l^0$-chain, certain of the elements are underlined; the condition is that $a_i = a_j + a_k$, where $a_j$ is the largest underlined element less than $a_i$.

As an example of an $l^0$-chain (certainly not a minimum one), consider
$$\underline{1}, \underline{2}, \underline{4}, 5, \underline{8}, 10, 12, \underline{18}; \tag{51}$$
it is easy to verify that the difference between each element and the previous underlined element is in the chain. We let $l^0(n)$ denote the minimum length of an $l^0$-chain for $n$. Clearly $l(n) \le l^0(n) \le l^*(n)$.

The chain constructed in Theorem F is an $l^0$-chain (see exercise 22); hence we have $l^0(n) < l^*(n)$ for certain $n$. It is not known whether or not $l(n) = l^0(n)$ in all cases; if this equation were true, the Scholz–Brauer conjecture would be settled, because of another theorem due to Hansen:

**Theorem G.** $l^0(2^n - 1) \le n - 1 + l^0(n)$.

*Proof.* Let $1 = a_0, a_1, \dots, a_r = n$ be an $l^0$-chain of minimum length for $n$, and let $1 = b_0, b_1, \dots, b_t = n$ be the subsequence of underlined elements. (We may assume that $n$ is underlined.) Then we can get an $l^0$-chain for $2^n - 1$ as follows:
- a) Include the $l^0(n) + 1$ numbers $2^{a_i} - 1$, for $0 \le i \le r$, underlined if and only if $a_i$ is underlined.
- b) Include the numbers $2^i(2^{b_j} - 1)$, for $0 \le j < t$ and for $0 < i \le b_{j+1} - b_j$, all underlined. (This is a total of $b_1 - b_0 + \dots + b_t - b_{t-1} = n - 1$ numbers.)
- c) Sort the numbers from (a) and (b) into ascending order.

We may easily verify that this gives an $l^0$-chain: The numbers of (b) are all equal to twice some other element of (a) or (b); furthermore, this element is the preceding underlined element. If $a_i = b_j + a_k$, where $b_j$ is the largest underlined element less than $a_i$, then $a_k = a_i - b_j \le b_{j+1} - b_j$, so $2^{a_k}(2^{b_j} - 1) = 2^{a_i} - 2^{a_k}$ appears underlined in the chain, just preceding $2^{a_i} - 1$. Since $2^{a_i} - 1$ is equal to $(2^{a_i} - 2^{a_k}) + (2^{a_k} - 1)$, where both of these values appear in the chain, we have an addition chain with the $l^0$ property. $\blacksquare$

The chain corresponding to (51), constructed in the proof of Theorem G, is
$$\begin{aligned}
\underline{1}, \underline{2}, \underline{3}, \underline{6}, \underline{12}, \underline{15}, \underline{30}, 31, \underline{60}, \underline{120}, \underline{240}, \underline{255}, \underline{510}, \underline{1020}, 1023, \underline{2040}, \qquad\qquad\qquad \\
\underline{4080}, 4095, \underline{8160}, \underline{16320}, \underline{32640}, \underline{65280}, \underline{130560}, \underline{261120}, \underline{262143}.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 480 | PDF Page 492] -->
**Graphical representation.** An addition chain (1) corresponds in a natural way to a directed graph, where the vertices are labeled $a_i$ for $0 \le i \le r$, and where we draw arcs from $a_j$ to $a_i$ and from $a_k$ to $a_i$ as a representation of each step $a_i = a_j + a_k$ in (2). For example, the addition chain $1$, $2$, $3$, $6$, $12$, $15$, $27$, $39$, $78$, $79$ that appears in Fig. 15 corresponds to the directed graph

![Directed graph representation of the addition chain 1, 2, 3, 6, 12, 15, 27, 39, 78, 79](../../assets/vol2/fig_4_6_3_p480_graph1.png)

If $a_i = a_j + a_k$ for more than one pair of indices $(j, k)$, we choose a definite $j$ and $k$ for purposes of this construction.

In general, all but the first vertex of such a directed graph will be at the head of exactly two arcs; however, this is not really an important property of the graph, because it conceals the fact that many different addition chains can be essentially equivalent. If a vertex has out-degree $1$, it is used in only one later step, hence the later step is essentially a sum of three inputs $a_j + a_k + a_m$ that might be computed either as $(a_j + a_k) + a_m$ or as $a_j + (a_k + a_m)$ or as $a_k + (a_j + a_m)$. These three choices are immaterial, but the addition-chain conventions force us to distinguish between them. We can avoid such redundancy by deleting any vertex whose out-degree is $1$ and attaching the arcs from its predecessors to its successor. For example, the graph above would become

![Reduced directed graph (52) for the addition chain](../../assets/vol2/fig_4_6_3_eq52.png)
$$\tag{52}$$

We can also delete any vertex whose out-degree is $0$, except of course the final vertex $a_r$, since such a vertex corresponds to a useless step in the addition chain.

In this way every addition chain leads to a reduced directed graph that contains one "source" vertex (labeled $1$) and one "sink" vertex (labeled $n$); every vertex but the source has in-degree $\ge 2$ and every vertex but the sink has out-degree $\ge 2$. Conversely, any such directed graph without oriented cycles corresponds to at least one addition chain, since we can topologically sort the vertices and write down $d - 1$ addition steps for each vertex of in-degree $d > 0$. The length of the addition chain, exclusive of useless steps, can be reconstructed by looking at the reduced graph; it is
$$(\text{number of arcs}) - (\text{number of vertices}) + 1, \tag{53}$$
since deletion of a vertex of out-degree $1$ also deletes one arc.

We say that two addition chains are *equivalent* if they have the same reduced directed graph. For example, the addition chain $1$, $2$, $3$, $6$, $12$, $15$, $24$, $39$, $40$, $79$ is equivalent to the chain we began with, since it also leads to (52). This example shows that a non-star chain can be equivalent to a star chain. An addition chain is equivalent to a star chain if and only if its reduced directed graph can be topologically sorted in only one way.

<!-- [Vol. 2 | Book Page 481 | PDF Page 493] -->
An important property of this graph representation has been pointed out by N. Pippenger: The label of each vertex is exactly equal to the number of oriented paths from the source to that vertex. Thus, the problem of finding an optimal addition chain for $n$ is equivalent to minimizing the quantity (53) over all directed graphs that have one source vertex and one sink vertex and exactly $n$ oriented paths from the source to the sink.

This characterization has a surprising corollary, because of the symmetry of the directed graph. If we reverse the directions of all the arcs, the source and the sink exchange roles, and we obtain another directed graph corresponding to a set of addition chains for the same $n$; these addition chains have the same length (53) as the chain we started with. For example, if we make the arrows in (52) run from right to left, and if we relabel the vertices according to the number of paths from the right-hand vertex, we get

![Dual reduced directed graph (54)](../../assets/vol2/fig_4_6_3_eq54.png)
$$\tag{54}$$

One of the star chains corresponding to this reduced directed graph is
$$1, 2, 4, 6, 12, 24, 26, 52, 78, 79;$$
we may call this a *dual* of the original addition chain.

Exercises 39 and 40 discuss important consequences of this graphical representation and the duality principle.

### EXERCISES

**1.** $[15]$ What is the value of $Z$ when Algorithm A terminates?

**2.** $[24]$ Write a `MIX` program for Algorithm A, to calculate $x^n \bmod w$ given integers $n$ and $x$, where $w$ is the word size. Assume that `MIX` has the binary operations `SRB`, `JAE`, etc., that are described in Section 4.5.2. Write another program that computes $x^n \bmod w$ in a serial manner (multiplying repeatedly by $x$), and compare the running times of these programs.

▶ **3.** $[22]$ How is $x^{975}$ calculated by (a) the binary method? (b) the ternary method? (c) the quaternary method? (d) the factor method?

**4.** $[M20]$ Find a number $n$ for which the octal ($2^3$-ary) method gives ten fewer multiplications than the binary method.

▶ **5.** $[24]$ Figure 14 shows the first eight levels of the "power tree." The $(k + 1)$-st level of this tree is defined as follows, assuming that the first $k$ levels have been constructed: Take each node $n$ of the $k$th level, from left to right in turn, and attach below it the nodes
$$n + 1, \; n + a_1, \; n + a_2, \; \dots, \; n + a_{k-1} = 2n$$
(in this order), where $1, a_1, a_2, \dots, a_{k-1}$ is the path from the root of the tree to $n$; but discard any node that duplicates a number that has already appeared in the tree.

Design an efficient algorithm that constructs the first $r + 1$ levels of the power tree. [*Hint:* Make use of two sets of variables `LINKU[j]`, `LINKR[j]` for $0 \le j \le 2^r$; these point upwards and to the right, respectively, if $j$ is a number in the tree.]

<!-- [Vol. 2 | Book Page 482 | PDF Page 494] -->
**6.** $[M26]$ If a slight change is made to the definition of the power tree that is given in exercise 5, so that the nodes below $n$ are attached in *decreasing* order
$$n + a_{k-1}, \; \dots, \; n + a_2, \; n + a_1, \; n + 1$$
instead of increasing order, we get a tree whose first five levels are

![First five levels of the modified power tree in Exercise 6](../../assets/vol2/fig_4_6_3_ex6.png)

Show that this tree gives a method of computing $x^n$ that requires exactly as many multiplications as the binary method; therefore it is not as good as the power tree, although it has been constructed in almost the same way.

**7.** $[M21]$ Prove that there are infinitely many values of $n$
- a) for which the factor method is better than the binary method;
- b) for which the binary method is better than the factor method;
- c) for which the power tree method is better than both the binary and factor methods.

(Here the "better" method is the one that computes $x^n$ using fewer multiplications.)

**8.** $[M21]$ Prove that the power tree (exercise 5) never gives more multiplications for the computation of $x^n$ than the binary method.

▶ **9.** $[25]$ Design an exponentiation procedure that is analogous to Algorithm A, but based on radix $m = 2^e$. Your method should perform approximately $\lg n + \nu + m$ multiplications, where $\nu$ is the number of nonzero digits in the $m$-ary representation of $n$.

**10.** $[10]$ Figure 15 shows a tree that indicates one way to compute $x^n$ with the fewest possible multiplications, for all $n \le 100$. How can this tree be conveniently represented within a computer, in just $100$ memory locations?

▶ **11.** $[M26]$ The tree of Fig. 15 depicts addition chains $a_0, a_1, \dots, a_r$ having $l(a_i) = i$ for all $i$ in the chain. Find all addition chains for $n$ that have this property, when $n = 43$ and when $n = 77$. Show that any tree such as Fig. 15 must include either the path $1, 2, 4, 8, 9, 17, 34, 43, 77$ or the path $1, 2, 4, 8, 9, 17, 34, 68, 77$.

**12.** $[M10]$ Is it possible to extend the tree shown in Fig. 15 to an infinite tree that yields a minimum-multiplication rule for computing $x^n$, for all positive integers $n$?

**13.** $[M21]$ Find a star chain of length $A + 2$ for each of the four cases listed in Theorem C. (Consequently Theorem C holds also with $l$ replaced by $l^*$.)

**14.** $[M29]$ Complete the proof of Theorem C, by demonstrating that (a) step $r - 1$ is not a small step; and (b) $\lambda(a_{r-k})$ cannot be less than $m - 1$.

**15.** $[M43]$ Write a computer program to extend Theorem C, characterizing all $n$ such that $l(n) = \lambda(n) + 3$ and characterizing all $n$ such that $l^*(n) = \lambda(n) + 3$.

**16.** $[HM15]$ Show that Theorem D is not trivially true just because of the binary method; if $l^B(n)$ denotes the length of the addition chain for $n$ produced by the binary S-and-X method, the ratio $l^B(n)/\lambda(n)$ does not approach a limit as $n \to \infty$.

<!-- [Vol. 2 | Book Page 483 | PDF Page 495] -->
**17.** $[M25]$ Explain how to find the intervals $J_1, \dots, J_h$ that are required in the proof of Lemma P.

**18.** $[HM24]$ Let $\beta$ be a positive constant. Show that there is a constant $\alpha < 2$ such that
$$\sum \binom{m + s}{t + v}\binom{t + v}{v} \beta^{2v} \binom{(m + s)^2}{t} < \alpha^m$$
for all large $m$, where the sum is over all $s, t, v$ satisfying (30).

**19.** $[M23]$ A "multiset" is like a set, but it may contain identical elements repeated a finite number of times. If $A$ and $B$ are multisets, we define new multisets $A \uplus B$, $A \cup B$, and $A \cap B$ in the following way: An element occurring exactly $a$ times in $A$ and $b$ times in $B$ occurs exactly $a + b$ times in $A \uplus B$, exactly $\max(a, b)$ times in $A \cup B$, and exactly $\min(a, b)$ times in $A \cap B$. (A "set" is a multiset that contains no elements more than once; if $A$ and $B$ are sets, so are $A \cup B$ and $A \cap B$, and the definitions given in this exercise agree with the customary definitions of set union and intersection.)
- a) The prime factorization of a positive integer $n$ is a multiset $N$ whose elements are primes, where $\prod_{p \in N} p = n$. The fact that every positive integer can be uniquely factored into primes gives us a one-to-one correspondence between the positive integers and the finite multisets of prime numbers; for example, if $n = 2^2 \cdot 3^3 \cdot 17$, the corresponding multiset is $N = \{2, 2, 3, 3, 3, 17\}$. If $M$ and $N$ are the multisets corresponding respectively to $m$ and $n$, what multisets correspond to $\gcd(m, n)$, $\operatorname{lcm}(m, n)$, and $mn$?
- b) Every monic polynomial $f(z)$ over the complex numbers corresponds in a natural way to the multiset $F$ of its "roots"; we have $f(z) = \prod_{\zeta \in F} (z - \zeta)$. If $f(z)$ and $g(z)$ are the polynomials corresponding to the finite multisets $F$ and $G$ of complex numbers, what polynomials correspond to $F \uplus G$, $F \cup G$, and $F \cap G$?
- c) Find as many interesting identities as you can that hold between multisets, with respect to the three operations $\uplus$, $\cup$, $\cap$.

**20.** $[M20]$ What are the sequences $S_i$ and $M_{ij}$ ($0 \le i \le r$, $0 \le j \le t$) arising in Hansen's structural decomposition of star chains (a) of Type 3? (b) of Type 5? (The six "types" are defined in the proof of Theorem B.)

▶ **21.** $[M26]$ (W. Hansen.) Let $q$ be any positive integer. Find a value of $n$ such that $l(n) \le l^*(n) - q$.

**22.** $[M20]$ Prove that the addition chain constructed in the proof of Theorem F is an $l^0$-chain.

**23.** $[M20]$ Prove Brauer's inequality (50).

▶ **24.** $[M22]$ Generalize the proof of Theorem G to show that $l^0\bigl((B^n - 1)/(B - 1)\bigr) \le (n - 1)\,l^0(B) + l^0(n)$, for any integer $B > 1$; and prove that $l(2^{mn} - 1) \le l(2^m - 1) + mn - m + l^0(n)$.

**25.** $[20]$ Let $y$ be a fraction, $0 < y < 1$, expressed in the binary number system as $y = (.d_1 \dots d_k)_2$. Design an algorithm to compute $x^y$ using the operations of multiplication and square-root extraction.

▶ **26.** $[M25]$ Design an efficient algorithm that computes the $n$th Fibonacci number $F_n$, modulo $m$, given large integers $n$ and $m$.

**27.** $[M21]$ (A. Flammenkamp.) What is the smallest $n$ for which every addition chain contains at least six small steps?

<!-- [Vol. 2 | Book Page 484 | PDF Page 496] -->
**28.** $[HM33]$ (A. Schönhage.) The object of this exercise is to give a fairly short proof that $l(n) \ge \lambda(n) + \lg \nu(n) - O\bigl(\log\log(\nu(n) + 1)\bigr)$.
- a) When $x = (x_k \dots x_0 . x_{-1} \dots)_2$ and $y = (y_k \dots y_0 . y_{-1} \dots)_2$ are real numbers written in binary notation, let us write $x \subseteq y$ if $x_j \le y_j$ for all $j$. Give a simple rule for constructing the smallest number $z$ with the property that $x' \subseteq x$ and $y' \subseteq y$ implies $x' + y' \subseteq z$. Denoting this number by $x \nabla y$, prove that $\nu(x \nabla y) \le \nu(x) + \nu(y)$.
- b) Given any addition chain (11) with $r = l(n)$, let the sequence $d_0, d_1, \dots, d_r$ be defined as in (35), and define the sequence $A_0, A_1, \dots, A_r$ by the following rules: $A_0 = 1$; if $a_i = 2a_{i-1}$ then $A_i = 2A_{i-1}$; otherwise if $a_i = a_j + a_k$ for some $0 \le k \le j < i$, then $A_i = A_{i-1} \nabla (A_{i-1}/2^{d_j - d_k})$. Prove that this sequence "covers" the given chain, in the sense that $a_i \subseteq A_i$ for $0 \le i \le r$.
- c) Let $\delta$ be a positive integer (to be selected later). Call the nondoubling step $a_i = a_j + a_k$ a "baby step" if $d_j - d_k \ge \delta$, otherwise call it a "close step." Let $B_0 = 1$; $B_i = 2B_{i-1}$ if $a_i = 2a_{i-1}$; $B_i = B_{i-1} \nabla (B_{i-1}/2^{d_j - d_k})$ if $a_i = a_j + a_k$ is a baby step; and $B_i = \rho(2B_{i-1})$ otherwise, where $\rho(x)$ is the least number $y$ such that $x/2^e \subseteq y$ for $0 \le e \le \delta$. Show that $A_i \subseteq B_i$ and $\nu(B_i) \le (1 + \delta c_i)2^{b_i}$ for $0 \le i \le r$, where $b_i$ and $c_i$ respectively denote the number of baby steps and close steps $\le i$. [*Hint:* Show that the $1$s in $B_i$ appear in consecutive blocks of size $\ge 1 + \delta c_i$.]
- d) We now have $l(n) = r = b_r + c_r + d_r$ and $\nu(n) \le \nu(B_r) \le (1 + \delta c_r)2^{b_r}$. Explain how to choose $\delta$ in order to obtain the inequality stated at the beginning of this exercise. [*Hint:* See (16), and note that $n \le 2^r \alpha^{b_r}$ for some $\alpha < 1$ depending on $\delta$.]

**29.** $[M49]$ Is $\nu(n) \le 2^{l(n) - \lambda(n)}$ for all positive integers $n$? (If so, we have the lower bound $l(2^n - 1) \ge n - 1 + \lceil \lg n \rceil$; see (17) and (49).)

**30.** $[20]$ An *addition-subtraction chain* has the rule $a_i = a_j \pm a_k$ in place of (2); the imaginary computer described in the text has a new operation code, `SUB`. (This corresponds in practice to evaluating $x^n$ using both multiplications and divisions.) Find an addition-subtraction chain, for some $n$, that has fewer than $l(n)$ steps.

**31.** $[M46]$ (D. H. Lehmer.) Explore the problem of minimizing $\epsilon q + (r - q)$ in an addition chain (1), where $q$ is the number of "simple" steps in which $a_i = a_{i-1} + 1$, given a small positive "weight" $\epsilon$. (This problem comes closer to reality for many calculations of $x^n$, if multiplication by $x$ is simpler than a general multiplication; see the applications in Section 4.6.2.)

**32.** $[M30]$ (A. C. Yao, F. F. Yao, R. L. Graham.) Associate the "cost" $a_j a_k$ with each step $a_i = a_j + a_k$ of an addition chain (1). Show that the left-to-right binary method yields a chain of minimum total cost, for all positive integers $n$.

**33.** $[15]$ How many addition chains of length $9$ have (52) as their reduced directed graph?

**34.** $[M23]$ The binary addition chain for $n = 2^{e_0} + \dots + 2^{e_t}$, when $e_0 > \dots > e_t \ge 0$, is $1, 2, \dots, 2^{e_0 - e_1}, 2^{e_0 - e_1} + 1, \dots, 2^{e_0 - e_2} + 2^{e_1 - e_2}, 2^{e_0 - e_2} + 2^{e_1 - e_2} + 1, \dots, n$. This corresponds to the S-and-X method described at the beginning of this section, while Algorithm A corresponds to the addition chain obtained by sorting the two sequences $(1, 2, 4, \dots, 2^{e_0})$ and $(2^{e_{t-1}} + 2^{e_t}, 2^{e_{t-2}} + 2^{e_{t-1}} + 2^{e_t}, \dots, n)$ into increasing order. Prove or disprove: Each of these addition chains is a dual of the other.

**35.** $[M27]$ How many addition chains without useless steps are equivalent to each of the addition chains discussed in exercise 34, when $e_0 > e_1 + 1$?

<!-- [Vol. 2 | Book Page 485 | PDF Page 497] -->
▶ **36.** $[25]$ (E. G. Straus.) Find a way to compute a general *monomial* $x_1^{n_1} x_2^{n_2} \dots x_m^{n_m}$ in at most $2\lambda\bigl(\max(n_1, n_2, \dots, n_m)\bigr) + 2^m - m - 1$ multiplications.

**37.** $[HM30]$ (A. C. Yao.) Let $l(n_1, \dots, n_m)$ be the length of the shortest addition chain that contains $m$ given numbers $n_1 < \dots < n_m$. Prove that $l(n_1, \dots, n_m) \le \lambda(n_m) + m\lambda(n_m)/\lambda\lambda(n_m) + O\bigl(\lambda(n_m)\lambda\lambda\lambda(n_m)/\lambda\lambda(n_m)^2\bigr)$, thereby generalizing (25).

**38.** $[M47]$ What is the asymptotic value of $l(1, 4, 9, \dots, m^2) - m$, as $m \to \infty$, in the notation of exercise 37?

▶ **39.** $[M25]$ (J. Olivos, 1979.) Let $l([n_1, n_2, \dots, n_m])$ be the minimum number of multiplications needed to evaluate the monomial $x_1^{n_1} x_2^{n_2} \dots x_m^{n_m}$ in the sense of exercise 36, where each $n_i$ is a positive integer. Prove that this problem is equivalent to the problem of exercise 37, by showing that $l([n_1, n_2, \dots, n_m]) = l(n_1, n_2, \dots, n_m) + m - 1$. [*Hint:* Generalize the directed graph construction by considering graphs with more than one source vertex.]

▶ **40.** $[M21]$ (J. Olivos.) Generalizing the factor method and Theorem F, prove that
$$l(m_1 n_1 + \dots + m_t n_t) \le l(m_1, \dots, m_t) + l(n_1, \dots, n_t) + t - 1,$$
where $l(n_1, \dots, n_t)$ is defined in exercise 37.

**41.** $[M40]$ (P. Downey, B. Leong, R. Sethi.) Let $G$ be a connected graph with $n$ vertices $\{1, \dots, n\}$ and $m$ edges, where the edges join $u_j$ to $v_j$ for $1 \le j \le m$. Prove that $l(1, 2, \dots, 2^{An}, 2^{Au_1} + 2^{Av_1} + 1, \dots, 2^{Au_m} + 2^{Av_m} + 1) = An + m + k$ for all sufficiently large $A$, where $k$ is the minimum number of vertices in a vertex cover for $G$ (namely a set that contains either $u_j$ or $v_j$ for $1 \le j \le m$).

**42.** $[M50]$ Is $l(2^n - 1) \le n - 1 + l(n)$ for all positive integers $n$? Does equality always hold? Does $l(n) = l^0(n)$?
