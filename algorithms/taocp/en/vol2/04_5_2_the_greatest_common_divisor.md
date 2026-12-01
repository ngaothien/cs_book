<!-- [Vol. 2 | Book Page 333 | PDF Page 345] -->

## 4.5.2. The Greatest Common Divisor

If $u$ and $v$ are integers, not both zero, we say that their *greatest common divisor*, $\gcd(u, v)$, is the largest integer that evenly divides both $u$ and $v$. This definition makes sense, because if $u \ne 0$ then no integer greater than $|u|$ can evenly divide $u$, but the integer $1$ does divide both $u$ and $v$; hence there must be a largest integer that divides them both. When $u$ and $v$ are both zero, every integer evenly divides zero, so the definition above does not apply; it is convenient to set

$$
\gcd(0, 0) = 0.
\tag{1}
$$

The definitions just given obviously imply that

$$
\begin{align}
\gcd(u, v) &= \gcd(v, u), \tag{2} \\
\gcd(u, v) &= \gcd(-u, v), \tag{3} \\
\gcd(u, 0) &= |u|. \tag{4}
\end{align}
$$

In the previous section, we reduced the problem of expressing a rational number in lowest terms to the problem of finding the greatest common divisor of its numerator and denominator. Other applications of the greatest common divisor have been mentioned for example in Sections 3.2.1.2, 3.3.3, 4.3.2, 4.3.3. So the concept of $\gcd(u, v)$ is important and worthy of serious study.

<!-- [Vol. 2 | Book Page 334 | PDF Page 346] -->

The *least common multiple* of two integers $u$ and $v$, written $\operatorname{lcm}(u, v)$, is a related idea that is also important. It is defined to be the smallest positive integer that is an integer multiple of both $u$ and $v$; and $\operatorname{lcm}(u, 0) = \operatorname{lcm}(0, v) = 0$. The classical method for teaching children how to add fractions $u/u' + v/v'$ is to train them to find the "least common denominator," which is $\operatorname{lcm}(u', v')$.

According to the "fundamental theorem of arithmetic" (proved in exercise 1.2.4–21), each positive integer $u$ can be expressed in the form

$$
u = 2^{u_2} 3^{u_3} 5^{u_5} 7^{u_7} 11^{u_{11}} \dots = \prod_{p\text{ prime}} p^{u_p},
\tag{5}
$$

where the exponents $u_2, u_3, \dots$ are uniquely determined nonnegative integers, and where all but a finite number of the exponents are zero. From this canonical factorization of a positive integer, we immediately obtain one way to compute the greatest common divisor of $u$ and $v$: By (2), (3), and (4), we may assume that $u$ and $v$ are positive integers, and if both of them have been canonically factored into primes we have

$$
\begin{align}
\gcd(u, v) &= \prod_{p\text{ prime}} p^{\min(u_p, v_p)}, \tag{6} \\
\operatorname{lcm}(u, v) &= \prod_{p\text{ prime}} p^{\max(u_p, v_p)}. \tag{7}
\end{align}
$$

Thus, for example, the greatest common divisor of $u = 7000 = 2^3 \cdot 5^3 \cdot 7$ and $v = 4400 = 2^4 \cdot 5^2 \cdot 11$ is $2^{\min(3, 4)} 5^{\min(3, 2)} 7^{\min(1, 0)} 11^{\min(0, 1)} = 2^3 \cdot 5^2 = 200$. The least common multiple of the same two numbers is $2^4 \cdot 5^3 \cdot 7 \cdot 11 = 154000$.

From formulas (6) and (7) we can easily prove a number of basic identities concerning the gcd and the lcm:

$$
\begin{align}
\gcd(u, v)w &= \gcd(uw, vw), && \text{if } w \ge 0; \tag{8} \\
\operatorname{lcm}(u, v)w &= \operatorname{lcm}(uw, vw), && \text{if } w \ge 0; \tag{9} \\
u \cdot v &= \gcd(u, v) \cdot \operatorname{lcm}(u, v), && \text{if } u, v \ge 0; \tag{10} \\
\gcd\bigl(\operatorname{lcm}(u, v), \operatorname{lcm}(u, w)\bigr) &= \operatorname{lcm}\bigl(u, \gcd(v, w)\bigr); && \tag{11} \\
\operatorname{lcm}\bigl(\gcd(u, v), \gcd(u, w)\bigr) &= \gcd\bigl(u, \operatorname{lcm}(v, w)\bigr). && \tag{12}
\end{align}
$$

The latter two formulas are "distributive laws" analogous to the familiar identity $uv + uw = u(v + w)$. Equation (10) reduces the calculation of $\gcd(u, v)$ to the calculation of $\operatorname{lcm}(u, v)$, and conversely.

**Euclid's algorithm.** Although Eq. (6) is useful for theoretical purposes, it is generally no help for calculating a greatest common divisor in practice, because it requires that we first determine the canonical factorization of $u$ and $v$. There is no known way to find the prime factors of an integer very rapidly (see Section 4.5.4). But fortunately the greatest common divisor of two integers can be found efficiently without factoring, and in fact such a method was discovered more than 2250 years ago; it is *Euclid's algorithm*, which we have already examined in Sections 1.1 and 1.2.1.

<!-- [Vol. 2 | Book Page 335 | PDF Page 347] -->

Euclid's algorithm is found in Book 7, Propositions 1 and 2 of his *Elements* (c. 300 B.C.), but it probably wasn't his own invention. Some scholars believe that the method was known up to 200 years earlier, at least in its subtractive form, and it was almost certainly known to Eudoxus (c. 375 B.C.); see K. von Fritz, *Ann. Math.* (2) **46** (1945), 242–264. Aristotle (c. 330 B.C.) hinted at it in his *Topics*, 158b, 29–35. However, very little hard evidence about such early history has survived [see W. R. Knorr, *The Evolution of the Euclidean Elements* (Dordrecht: 1975)].

We might call Euclid's method the granddaddy of all algorithms, because it is the oldest nontrivial algorithm that has survived to the present day. (The chief rival for this honor is perhaps the ancient Egyptian method for multiplication, which was based on doubling and adding, and which forms the basis for efficient calculation of $n$th powers as explained in Section 4.6.3. But the Egyptian manuscripts merely give examples that are not completely systematic, and the examples were certainly not stated systematically; the Egyptian method is therefore not quite deserving of the name "algorithm." Several ancient Babylonian methods, for doing such things as solving special sets of quadratic equations in two variables, are also known. Genuine algorithms are involved in this case, not just special solutions to the equations for certain input parameters; even though the Babylonians invariably presented each method in conjunction with an example worked with particular input data, they regularly explained the general procedure in the accompanying text. [See D. E. Knuth, *CACM* **15** (1972), 671–677; **19** (1976), 108.] Many of these Babylonian algorithms predate Euclid by 1500 years, and they are the earliest known instances of written procedures for mathematics. But they do not have the stature of Euclid's algorithm, since they do not involve iteration and since they have been superseded by modern algebraic methods.)

In view of the importance of Euclid's algorithm, for historical as well as practical reasons, let us now consider how Euclid himself treated it. Paraphrased into modern terminology, this is essentially what he wrote:

> **Proposition.** *Given two positive integers, find their greatest common divisor.*
>
> Let $A$ and $C$ be the two given positive integers; it is required to find their greatest common divisor. If $C$ divides $A$, then $C$ is a common divisor of $C$ and $A$, since it also divides itself. And it clearly is in fact the greatest, since no greater number than $C$ will divide $C$.
>
> But if $C$ does not divide $A$, then continually subtract the lesser of the numbers $A$, $C$ from the greater, until some number is left that divides the previous one. This will eventually happen, for if unity is left, it will divide the previous number.
>
> Now let $E$ be the positive remainder of $A$ divided by $C$; let $F$ be the positive remainder of $C$ divided by $E$; and let $F$ be a divisor of $E$. Since $F$ divides $E$ and $E$ divides $C - F$, $F$ also divides $C - F$; but it also divides itself, so it divides $C$. And $C$ divides $A - E$; therefore $F$ also divides $A - E$. But it also divides $E$; therefore it divides $A$. Hence it is a common divisor of $A$ and $C$.
>
> I now claim that it is also the greatest. For if $F$ is not the greatest common divisor of $A$ and $C$, some larger number will divide them both. Let such a number be $G$.

<!-- [Vol. 2 | Book Page 336 | PDF Page 348] -->

> Now since $G$ divides $C$ while $C$ divides $A - E$, $G$ divides $A - E$. $G$ also divides the whole of $A$, so it divides the remainder $E$. But $E$ divides $C - F$; therefore $G$ also divides $C - F$. And $G$ also divides the whole of $C$, so it divides the remainder $F$; that is, a greater number divides a smaller one. This is impossible.
>
> Therefore no number greater than $F$ will divide $A$ and $C$, so $F$ is their greatest common divisor.
>
> **Corollary.** This argument makes it evident that any number dividing two numbers divides their greatest common divisor. *Q.E.D.*

Euclid's statements have been simplified here in one nontrivial respect: Greek mathematicians did not regard unity as a "divisor" of another positive integer. Two positive integers were either both equal to unity, or they were relatively prime, or they had a greatest common divisor. In fact, unity was not even considered to be a "number," and zero was of course nonexistent. These rather awkward conventions made it necessary for Euclid to duplicate much of his discussion, and he gave two separate propositions that are each essentially like the one appearing here.

In his discussion, Euclid first suggests subtracting the smaller of the two current numbers from the larger, repeatedly, until we get two numbers where one is a multiple of the other. But in the proof he really relies on taking the remainder of one number divided by another; and since he has no simple concept of zero, he cannot speak of the remainder when one number divides the other. It is reasonable to say that he imagines each *division* (not the individual subtractions) as a single step of the algorithm, and hence an "authentic" rendition of his algorithm can be phrased as follows:

**Algorithm E** (*Original Euclidean algorithm*). Given two integers $A$ and $C$ greater than unity, this algorithm finds their greatest common divisor.

- **E1.** [Is $A$ divisible by $C$?] If $C$ divides $A$, the algorithm terminates with $C$ as the answer.
- **E2.** [Replace $A$ by remainder.] If $A \bmod C$ is equal to unity, the given numbers were relatively prime, so the algorithm terminates. Otherwise replace the pair of values $(A, C)$ by $(C, A \bmod C)$ and return to step E1. $\blacksquare$

Euclid's "proof" quoted above is especially interesting because it is not really a proof at all! He verifies the result of the algorithm only if step E1 is performed once or thrice. Surely he must have realized that step E1 could take place more than three times, although he made no mention of such a possibility. Not having the notion of a proof by mathematical induction, he could only give a proof for a finite number of cases. (In fact, he often proved only the case $n = 3$ of a theorem that he wanted to establish for general $n$.) Although Euclid is justly famous for the great advances he made in the art of logical deduction, techniques for giving valid proofs by induction were not discovered until many centuries later, and the crucial ideas for proving the validity of *algorithms* are only now becoming really clear. (See Section 1.2.1 for a complete proof of Euclid's algorithm, together with a short discussion of general proof procedures for algorithms.)

<!-- [Vol. 2 | Book Page 337 | PDF Page 349] -->

It is worth noting that this algorithm for finding the greatest common divisor was chosen by Euclid to be the very first step in his development of the theory of numbers. The same order of presentation is still in use today in modern textbooks. Euclid also gave a method (Proposition 34) to find the least common multiple of two integers $u$ and $v$, namely to divide $u$ by $\gcd(u, v)$ and to multiply the result by $v$; this is equivalent to Eq. (10).

If we avoid Euclid's bias against the numbers $0$ and $1$, we can reformulate Algorithm E in the following way.

**Algorithm A** (*Modern Euclidean algorithm*). Given nonnegative integers $u$ and $v$, this algorithm finds their greatest common divisor. (*Note:* The greatest common divisor of *arbitrary* integers $u$ and $v$ may be obtained by applying this algorithm to $|u|$ and $|v|$, because of Eqs. (2) and (3).)

- **A1.** [$v = 0$?] If $v = 0$, the algorithm terminates with $u$ as the answer.
- **A2.** [Take $u \bmod v$.] Set $r \leftarrow u \bmod v$, $u \leftarrow v$, $v \leftarrow r$, and return to A1. (The operations of this step decrease the value of $v$, but they leave $\gcd(u, v)$ unchanged.) $\blacksquare$

For example, we may calculate $\gcd(40902, 24140)$ as follows:

$$
\begin{aligned}
\gcd(40902, 24140) &= \gcd(24140, 16762) = \gcd(16762, 7378) \\
&= \gcd(7378, 2006) = \gcd(2006, 1360) = \gcd(1360, 646) \\
&= \gcd(646, 68) = \gcd(68, 34) = \gcd(34, 0) = 34.
\end{aligned}
$$

The validity of Algorithm A follows readily from Eq. (4) and the fact that

$$
\gcd(u, v) = \gcd(v, u - qv),
\tag{13}
$$

if $q$ is any integer. Equation (13) holds because any common divisor of $u$ and $v$ is a divisor of both $v$ and $u - qv$, and, conversely, any common divisor of $v$ and $u - qv$ must divide both $u$ and $v$.

The following `MIX` program illustrates the fact that Algorithm A can easily be implemented on a computer:

**Program A** (*Euclid's algorithm*). Assume that $u$ and $v$ are single-precision, nonnegative integers, stored respectively in locations `U` and `V`; this program puts $\gcd(u, v)$ into `rA`.

$$
\begin{array}{rll@{\quad}c@{\quad}l}
& \mathtt{LDX} & \mathtt{U} & 1 & \mathrm{rX} \leftarrow u. \\
& \mathtt{JMP} & \mathtt{2F} & 1 & \\
\mathtt{1H} & \mathtt{STX} & \mathtt{V} & T & v \leftarrow \mathrm{rX}. \\
& \mathtt{SRAX} & \mathtt{5} & T & \mathrm{rAX} \leftarrow \mathrm{rA}. \\
& \mathtt{DIV} & \mathtt{V} & T & \mathrm{rX} \leftarrow \mathrm{rAX} \bmod v. \\
\mathtt{2H} & \mathtt{LDA} & \mathtt{V} & 1 + T & \mathrm{rA} \leftarrow v. \\
& \mathtt{JXNZ} & \mathtt{1B} & 1 + T & \text{Done if } \mathrm{rX} = 0.\quad \blacksquare
\end{array}
$$

The running time for this program is $19T + 6$ cycles, where $T$ is the number of divisions performed. The discussion in Section 4.5.3 shows that we may take $T = 0.842766 \ln N + 0.06$ as an approximate average value, when $u$ and $v$ are independently and uniformly distributed in the range $1 \le u, v \le N$.

<!-- [Vol. 2 | Book Page 338 | PDF Page 350] -->

**A binary method.** Since Euclid's patriarchal algorithm has been used for so many centuries, it is rather surprising that it might not be the best way to find the greatest common divisor after all. A quite different gcd algorithm, primarily suited to binary arithmetic, was devised by Josef Stein in 1961 [see *J. Comp. Phys.* **1** (1967), 397–405]. This new algorithm requires no division instruction; it relies solely on the operations of subtraction, parity testing, and halving of even numbers (which corresponds to a right shift in binary notation).

The binary gcd algorithm is based on four simple facts about positive integers $u$ and $v$:

- **a)** If $u$ and $v$ are both even, then $\gcd(u, v) = 2\gcd(u/2, v/2)$. [See Eq. (8).]
- **b)** If $u$ is even and $v$ is odd, then $\gcd(u, v) = \gcd(u/2, v)$. [See Eq. (6).]
- **c)** As in Euclid's algorithm, $\gcd(u, v) = \gcd(u - v, v)$. [See Eqs. (13), (2).]
- **d)** If $u$ and $v$ are both odd, then $u - v$ is even, and $|u - v| < \max(u, v)$.

**Algorithm B** (*Binary gcd algorithm*). Given positive integers $u$ and $v$, this algorithm finds their greatest common divisor.

- **B1.** [Find power of $2$.] Set $k \leftarrow 0$, and then repeatedly set $k \leftarrow k + 1$, $u \leftarrow u/2$, $v \leftarrow v/2$, zero or more times until $u$ and $v$ are not both even.
- **B2.** [Initialize.] (Now the original values of $u$ and $v$ have been divided by $2^k$, and at least one of their present values is odd.) If $u$ is odd, set $t \leftarrow -v$ and go to B4. Otherwise set $t \leftarrow u$.
- **B3.** [Halve $t$.] (At this point, $t$ is even, and nonzero.) Set $t \leftarrow t/2$.
- **B4.** [Is $t$ even?] If $t$ is even, go back to B3.
- **B5.** [Reset $\max(u, v)$.] If $t > 0$, set $u \leftarrow t$; otherwise set $v \leftarrow -t$. (The larger of $u$ and $v$ has been replaced by $|t|$, except perhaps during the first time this step is performed.)
- **B6.** [Subtract.] Set $t \leftarrow u - v$. If $t \ne 0$, go back to B3. Otherwise the algorithm terminates with $u \cdot 2^k$ as the output. $\blacksquare$

As an example of Algorithm B, let us consider $u = 40902$, $v = 24140$, the same numbers we used when trying out Euclid's algorithm. Step B1 sets $k \leftarrow 1$, $u \leftarrow 20451$, $v \leftarrow 12070$. Then $t$ is set to $-12070$, and replaced by $-6035$; then $v$ is replaced by $6035$, and the computation proceeds as follows:

$$
\begin{array}{r@{\qquad}r@{\qquad}l}
\multicolumn{1}{c}{u} & \multicolumn{1}{c}{v} & \multicolumn{1}{c}{t} \\[2pt]
20451 & 6035 & +14416, +7208, +3604, +1802, +901; \\
901 & 6035 & -5134, -2567; \\
901 & 2567 & -1666, -833; \\
901 & 833 & +68, +34, +17; \\
17 & 833 & -816, -408, -204, -102, -51; \\
17 & 51 & -34, -17; \\
17 & 17 & 0.
\end{array}
$$

The answer is $17 \cdot 2^1 = 34$. A few more iterations were necessary here than we needed with Algorithm A, but each iteration was somewhat simpler since no division steps were used.

<!-- [Vol. 2 | Book Page 339 | PDF Page 351] -->

![Fig. 9. Binary algorithm for the greatest common divisor.](../../assets/vol2/fig_04_09_binary_gcd_algorithm.png)

**Fig. 9.** Binary algorithm for the greatest common divisor.

A `MIX` program for Algorithm B requires just a little more code than for Algorithm A. In order to make such a program fairly typical of a binary computer's representation of Algorithm B, let us assume that `MIX` is extended to include the following operators:

- `SLB` (shift left AX binary). $\mathrm{C} = 6$; $\mathrm{F} = 6$.
  The contents of registers A and X are "shifted left" $\mathrm{M}$ binary places; that is, $|\mathrm{rAX}| \leftarrow |2^M \mathrm{rAX}| \bmod B^{10}$, where $B$ is the byte size. (As with all `MIX` shift commands, the signs of `rA` and `rX` are not affected.)
- `SRB` (shift right AX binary). $\mathrm{C} = 6$; $\mathrm{F} = 7$.
  The contents of registers A and X are "shifted right" $\mathrm{M}$ binary places; that is, $|\mathrm{rAX}| \leftarrow \lfloor |\mathrm{rAX}| / 2^M \rfloor$.
- `JAE`, `JAO` (jump A even, jump A odd). $\mathrm{C} = 40$; $\mathrm{F} = 6, 7$, respectively.
  A `JMP` occurs if `rA` is even or odd, respectively.
- `JXE`, `JXO` (jump X even, jump X odd). $\mathrm{C} = 47$; $\mathrm{F} = 6, 7$, respectively.
  Analogous to `JAE`, `JAO`.

**Program B** (*Binary gcd algorithm*). Assume that $u$ and $v$ are single-precision positive integers, stored respectively in locations `U` and `V`; this program uses Algorithm B to put $\gcd(u, v)$ into `rA`. Register assignments: $\mathrm{rA} \equiv t$, $\mathrm{rI1} \equiv k$.

$$
\begin{array}{rlll@{\qquad}c@{\qquad}l}
\textit{01} & \mathtt{ABS} & \mathtt{EQU} & \mathtt{1:5} & & \\
\textit{02} & \mathtt{B1} & \mathtt{ENT1} & \mathtt{0} & 1 & \underline{\text{B1. Find power of }2.} \\
\textit{03} & & \mathtt{LDX} & \mathtt{U} & 1 & \mathrm{rX} \leftarrow u. \\
\textit{04} & & \mathtt{LDAN} & \mathtt{V} & 1 & \mathrm{rA} \leftarrow -v. \\
\textit{05} & & \mathtt{JMP} & \mathtt{1F} & 1 & \\
\textit{06} & \mathtt{2H} & \mathtt{SRB} & \mathtt{1} & A & \text{Halve }\mathrm{rA}, \mathrm{rX}. \\
\textit{07} & & \mathtt{INC1} & \mathtt{1} & A & k \leftarrow k + 1. \\
\textit{08} & & \mathtt{STX} & \mathtt{U} & A & u \leftarrow u/2. \\
\textit{09} & & \mathtt{STA} & \mathtt{V(ABS)} & A & v \leftarrow v/2. \\
\textit{10} & \mathtt{1H} & \mathtt{JXO} & \mathtt{B4} & 1 + A & \text{To B4 with }t \leftarrow -v\text{ if }u\text{ is odd.} \\
\textit{11} & \mathtt{B2} & \mathtt{JAE} & \mathtt{2B} & B + A & \underline{\text{B2. Initialize.}}
\end{array}
$$

<!-- [Vol. 2 | Book Page 340 | PDF Page 352] -->

$$
\begin{array}{rlll@{\qquad}c@{\qquad}l}
\textit{12} & & \mathtt{LDA} & \mathtt{U} & B & t \leftarrow u. \\
\textit{13} & \mathtt{B3} & \mathtt{SRB} & \mathtt{1} & D & \underline{\text{B3. Halve }t.} \\
\textit{14} & \mathtt{B4} & \mathtt{JAE} & \mathtt{B3} & 1 - B + D & \underline{\text{B4. Is }t\text{ even?}} \\
\textit{15} & \mathtt{B5} & \mathtt{JAN} & \mathtt{1F} & C & \underline{\text{B5. Reset }\max(u, v).} \\
\textit{16} & & \mathtt{STA} & \mathtt{U} & E & \text{If }t > 0,\text{ set }u \leftarrow t. \\
\textit{17} & & \mathtt{SUB} & \mathtt{V} & E & t \leftarrow u - v. \\
\textit{18} & & \mathtt{JMP} & \mathtt{2F} & E & \\
\textit{19} & \mathtt{1H} & \mathtt{STA} & \mathtt{V(ABS)} & C - E & \text{If }t < 0,\text{ set }v \leftarrow -t. \\
\textit{20} & \mathtt{B6} & \mathtt{ADD} & \mathtt{U} & C - E & \underline{\text{B6. Subtract.}} \\
\textit{21} & \mathtt{2H} & \mathtt{JANZ} & \mathtt{B3} & C & \text{To B3 if }t \ne 0. \\
\textit{22} & & \mathtt{LDA} & \mathtt{U} & 1 & \mathrm{rA} \leftarrow u. \\
\textit{23} & & \mathtt{ENTX} & \mathtt{0} & 1 & \mathrm{rX} \leftarrow 0. \\
\textit{24} & & \mathtt{SLB} & \mathtt{0,1} & 1 & \mathrm{rA} \leftarrow 2^k \cdot \mathrm{rA}.\quad \blacksquare
\end{array}
$$

The running time of this program is

$$
9A + 2B + 6C + 3D + E + 13
$$

units, where $A = k$, $B = 1$ if $t \leftarrow u$ in step B2 (otherwise $B = 0$), $C$ is the number of subtraction steps, $D$ is the number of halvings in step B3, and $E$ is the number of times $t > 0$ in step B5. Calculations discussed later in this section imply that we may take $A = \frac{1}{3}$, $B = \frac{1}{3}$, $C = 0.71N - 0.5$, $D = 1.41N - 2.7$, and $E = 0.35N - 0.4$ as average values for these quantities, assuming random inputs $u$ and $v$ in the range $1 \le u, v < 2^N$. The total running time is therefore about $8.8N + 5.2$ cycles, compared to about $11.1N + 7.1$ for Program A under the same assumptions. The worst possible running time for $u$ and $v$ in this range occurs when $A = 0$, $B = 1$, $C = N$, $D = 2N - 2$, $E = N - 1$; this amounts to $13N + 8$ cycles. (The corresponding value for Program A is $26.8N + 19$.)

Thus the greater speed of the iterations in Program B, due to the simplicity of the operations, compensates for the greater number of iterations required. We have found that the binary algorithm is about $20$ percent faster than Euclid's algorithm on the `MIX` computer. Of course, the situation may be different on other computers, and in any event both programs are quite efficient; but it appears that not even a procedure as venerable as Euclid's algorithm can withstand progress.

The binary gcd algorithm itself might have a distinguished pedigree, since it may well have been known in ancient China. Chapter 1, Section 6 of a classic text called *Chiu Chang Suan Shu*, the "Nine Chapters on Arithmetic" (c. 1st century A.D.), gives the following method for reducing a fraction to lowest terms:

> If halving is possible, take half.
> Otherwise write down the denominator and the numerator, and subtract the smaller from the greater.
> Repeat until both numbers are equal.
> Simplify with this common value.

If the repeat instruction means to go back to the halving step instead of to repeat the subtraction step—this point isn't clear—the method is essentially Algorithm B. [See Y. Mikami, *The Development of Mathematics in China*

<!-- [Vol. 2 | Book Page 341 | PDF Page 353] -->

*and Japan* (Leipzig: 1913), 11; K. Vogel, *Neun Bücher arithmetischer Technik* (Braunschweig: Vieweg, 1968), 8.]

V. C. Harris [*Fibonacci Quarterly* **8** (1970), 102–103; see also V. A. Lebesgue, *J. Math. Pures Appl.* **12** (1847), 497–520] has suggested an interesting cross between Euclid's algorithm and the binary algorithm. If $u$ and $v$ are odd, with $u \ge v > 0$, we can always write

$$
u = qv \pm r
$$

where $0 \le r < v$ and $r$ is even; if $r \ne 0$ we set $r \leftarrow r/2$ until $r$ is odd, then set $u \leftarrow v$, $v \leftarrow r$ and repeat the process. In subsequent iterations, $q \ge 3$.

**Extensions.** We can extend the methods used to calculate $\gcd(u, v)$ in order to solve some slightly more difficult problems. For example, assume that we want to compute the greatest common divisor of $n$ integers $u_1, u_2, \dots, u_n$.

One way to calculate $\gcd(u_1, u_2, \dots, u_n)$, assuming that the $u$'s are all nonnegative, is to extend Euclid's algorithm in the following way: If all $u_j$ are zero, the greatest common divisor is taken to be zero; otherwise if only one $u_j$ is nonzero, it is the greatest common divisor; otherwise replace $u_k$ by $u_k \bmod u_j$ for all $k \ne j$, where $u_j$ is the minimum of the nonzero $u$'s, and repeat the process.

The algorithm sketched in the preceding paragraph is a natural generalization of Euclid's method, and it can be justified in a similar manner. But there is a simpler method available, based on the easily verified identity

$$
\gcd(u_1, u_2, \dots, u_n) = \gcd\bigl(u_1, \gcd(u_2, \dots, u_n)\bigr).
\tag{14}
$$

To calculate $\gcd(u_1, u_2, \dots, u_n)$, we may therefore proceed as follows:

**Algorithm C** (*Greatest common divisor of $n$ integers*). Given integers $u_1, u_2, \dots, u_n$, where $n \ge 1$, this algorithm computes their greatest common divisor, using an algorithm for the case $n = 2$ as a subroutine.

- **C1.** Set $d \leftarrow u_n$, $k \leftarrow n - 1$.
- **C2.** If $d \ne 1$ and $k > 0$, set $d \leftarrow \gcd(u_k, d)$ and $k \leftarrow k - 1$ and repeat this step. Otherwise $d = \gcd(u_1, \dots, u_n)$. $\blacksquare$

This method reduces the calculation of $\gcd(u_1, \dots, u_n)$ to repeated calculations of the greatest common divisor of two numbers at a time. It makes use of the fact that $\gcd(u_1, \dots, u_k, 1) = 1$; and this will be helpful, since we will already have $\gcd(u_{n-1}, u_n) = 1$ more than $60$ percent of the time, if $u_{n-1}$ and $u_n$ are chosen at random. In most cases the value of $d$ will decrease rapidly during the first few stages of the calculation, and this will make the remainder of the computation quite fast. Here Euclid's algorithm has an advantage over Algorithm B, because its running time is primarily governed by the value of $\min(u, v)$, while the running time for Algorithm B is primarily governed by $\max(u, v)$; it would be reasonable to perform one iteration of Euclid's algorithm, replacing $u$ by $u \bmod v$ if $u$ is much larger than $v$, and then to continue with Algorithm B.

<!-- [Vol. 2 | Book Page 342 | PDF Page 354] -->

The assertion that $\gcd(u_{n-1}, u_n)$ will be equal to unity more than $60$ percent of the time for random inputs is a consequence of the following well-known result of number theory:

**Theorem D** (G. Lejeune Dirichlet, *Abhandlungen Königlich Preuß. Akad. Wiss.* (1849), 69–83). *If $u$ and $v$ are integers chosen at random, the probability that $\gcd(u, v) = 1$ is $6/\pi^2 \approx .60793$.*

A precise formulation of this theorem, which defines carefully what is meant by being "chosen at random," appears in exercise 10 with a rigorous proof. Let us content ourselves here with a heuristic argument that shows why the theorem is plausible.

If we assume, without proof, the existence of a well-defined probability $p$ that $u \perp v$, then we can determine the probability that $\gcd(u, v) = d$ for any positive integer $d$, because $\gcd(u, v) = d$ if and only if $u$ is a multiple of $d$ and $v$ is a multiple of $d$ and $u/d \perp v/d$. Thus the probability that $\gcd(u, v) = d$ is equal to $1/d$ times $1/d$ times $p$, namely $p/d^2$. Now let us sum these probabilities over all possible values of $d$; we should get

$$
1 = \sum_{d \ge 1} p/d^2 = p\left(1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \dots\right).
$$

Since the sum $1 + \frac{1}{4} + \frac{1}{9} + \dots = H_\infty^{(2)}$ is equal to $\pi^2/6$ by Eq. 1.2.7–(7), we need $p = 6/\pi^2$ in order to make this equation come out right. $\blacksquare$

Euclid's algorithm can be extended in another important way: We can calculate integers $u'$ and $v'$ such that

$$
uu' + vv' = \gcd(u, v)
\tag{15}
$$

at the same time $\gcd(u, v)$ is being calculated. This extension of Euclid's algorithm can be described conveniently in vector notation:

**Algorithm X** (*Extended Euclid's algorithm*). Given nonnegative integers $u$ and $v$, this algorithm determines a vector $(u_1, u_2, u_3)$ such that $uu_1 + vu_2 = u_3 = \gcd(u, v)$. The computation makes use of auxiliary vectors $(v_1, v_2, v_3)$, $(t_1, t_2, t_3)$; all vectors are manipulated in such a way that the relations

$$
ut_1 + vt_2 = t_3, \qquad uu_1 + vu_2 = u_3, \qquad uv_1 + vv_2 = v_3
\tag{16}
$$

hold throughout the calculation.

- **X1.** [Initialize.] Set $(u_1, u_2, u_3) \leftarrow (1, 0, u)$, $(v_1, v_2, v_3) \leftarrow (0, 1, v)$.
- **X2.** [Is $v_3 = 0$?] If $v_3 = 0$, the algorithm terminates.
- **X3.** [Divide, subtract.] Set $q \leftarrow \lfloor u_3 / v_3 \rfloor$, and then set

$$
\begin{gathered}
(t_1, t_2, t_3) \leftarrow (u_1, u_2, u_3) - (v_1, v_2, v_3)q, \\
(u_1, u_2, u_3) \leftarrow (v_1, v_2, v_3), \qquad (v_1, v_2, v_3) \leftarrow (t_1, t_2, t_3).
\end{gathered}
$$

  Return to step X2. $\blacksquare$

<!-- [Vol. 2 | Book Page 343 | PDF Page 355] -->

For example, let $u = 40902$, $v = 24140$. At step X2 we have

$$
\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad\quad}r@{\qquad}r@{\qquad}r}
q & u_1 & u_2 & u_3 & v_1 & v_2 & v_3 \\[2pt]
\text{---} & 1 & 0 & 40902 & 0 & 1 & 24140 \\
1 & 0 & 1 & 24140 & 1 & -1 & 16762 \\
1 & 1 & -1 & 16762 & -1 & 2 & 7378 \\
2 & -1 & 2 & 7378 & 3 & -5 & 2006 \\
3 & 3 & -5 & 2006 & -10 & 17 & 1360 \\
1 & -10 & 17 & 1360 & 13 & -22 & 646 \\
2 & 13 & -22 & 646 & -36 & 61 & 68 \\
9 & -36 & 61 & 68 & 337 & -571 & 34 \\
2 & 337 & -571 & 34 & -710 & 1203 & 0
\end{array}
$$

The solution is therefore $337 \cdot 40902 - 571 \cdot 24140 = 34 = \gcd(40902, 24140)$.

Algorithm X can be traced to the *Aryabhatiya* (A.D. 499) by Aryabhata of northern India. His description was rather cryptic, but later commentators such as Bháscara I in the sixth century clarified the rule, which was called *kuṭṭaka* ("the pulverizer"). [See B. Datta and A. N. Singh, *History of Hindu Mathematics* **2** (Lahore: Motilal Banarsi Das, 1938), 89–116.] Its validity follows from (16) and the fact that the algorithm is identical to Algorithm A with respect to its manipulation of $u_3$ and $v_3$; a detailed proof of Algorithm X is discussed in Section 1.2.1. Gordon H. Bradley has observed that we can avoid a good deal of the calculation in Algorithm X by suppressing $u_2$, $v_2$, and $t_2$; then $u_2$ can be determined afterwards using the relation $uu_1 + vu_2 = u_3$.

Exercise 15 shows that the values of $|u_1|$, $|u_2|$, $|v_1|$, and $|v_2|$ remain bounded by the size of the inputs $u$ and $v$. Algorithm B, which computes the greatest common divisor using properties of binary notation, can be extended in a similar way; see exercise 39. For some instructive extensions to Algorithm X, see exercises 18 and 19 in Section 4.6.1.

The ideas underlying Euclid's algorithm can also be applied to find a *general solution in integers* of any set of linear equations with integer coefficients. For example, suppose that we want to find all integers $w$, $x$, $y$, $z$ that satisfy the two equations

$$
\begin{align}
10w + 3x + 3y + 8z &= 1, \tag{17} \\
6w - 7x \phantom{{} + 3y} - 5z &= 2. \tag{18}
\end{align}
$$

We can introduce a new variable

$$
\lfloor 10/3 \rfloor w + \lfloor 3/3 \rfloor x + \lfloor 3/3 \rfloor y + \lfloor 8/3 \rfloor z = 3w + x + y + 2z = t_1,
$$

and use it to eliminate $y$; Eq. (17) becomes

$$
(10 \bmod 3)w + (3 \bmod 3)x + 3t_1 + (8 \bmod 3)z = w + 3t_1 + 2z = 1,
\tag{19}
$$

and Eq. (18) remains unchanged. The new equation (19) may be used to eliminate $w$, and (18) becomes

$$
6(1 - 3t_1 - 2z) - 7x - 5z = 2;
$$

<!-- [Vol. 2 | Book Page 344 | PDF Page 356] -->

that is,

$$
7x + 18t_1 + 17z = 4.
\tag{20}
$$

Now as before we introduce a new variable

$$
x + 2t_1 + 2z = t_2
$$

and eliminate $x$ from (20):

$$
7t_2 + 4t_1 + 3z = 4.
\tag{21}
$$

Another new variable can be introduced in the same fashion, in order to eliminate the variable $z$, which has the smallest coefficient:

$$
2t_2 + t_1 + z = t_3.
$$

Eliminating $z$ from (21) yields

$$
t_2 + t_1 + 3t_3 = 4,
\tag{22}
$$

and this equation, finally, can be used to eliminate $t_2$. We are left with two independent variables, $t_1$ and $t_3$; substituting back for the original variables, we obtain the general solution

$$
\begin{aligned}
w &= \phantom{-}17 - \phantom{0}5t_1 - 14t_3, \\
x &= \phantom{-}20 - \phantom{0}5t_1 - 17t_3, \\
y &= -55 + 19t_1 + 45t_3, \\
z &= \phantom{0}{-8} + \phantom{00}t_1 + \phantom{0}7t_3.
\end{aligned}
\tag{23}
$$

In other words, all integer solutions $(w, x, y, z)$ to the original equations (17) and (18) are obtained from (23) by letting $t_1$ and $t_3$ independently run through all integers.

The general method that has just been illustrated is based on the following procedure: Find a nonzero coefficient $c$ of smallest absolute value in the system of equations. Suppose that this coefficient appears in an equation having the form

$$
cx_0 + c_1 x_1 + \dots + c_k x_k = d;
\tag{24}
$$

and assume for simplicity that $c > 0$. If $c = 1$, use this equation to eliminate the variable $x_0$ from the other equations remaining in the system; then repeat the procedure on the remaining equations. (If no more equations remain, the computation stops, and a general solution in terms of the variables not yet eliminated has essentially been obtained.) If $c > 1$, then if $c_1 \bmod c = \dots = c_k \bmod c = 0$ check that $d \bmod c = 0$, otherwise there is no integer solution; then divide both sides of (24) by $c$ and eliminate $x_0$ as in the case $c = 1$. Finally, if $c > 1$ and not all of $c_1 \bmod c, \dots, c_k \bmod c$ are zero, then introduce a new variable

$$
\lfloor c/c \rfloor x_0 + \lfloor c_1/c \rfloor x_1 + \dots + \lfloor c_k/c \rfloor x_k = t;
\tag{25}
$$

<!-- [Vol. 2 | Book Page 345 | PDF Page 357] -->

eliminate the variable $x_0$ from the other equations, in favor of $t$, and replace the original equation (24) by

$$
ct + (c_1 \bmod c)x_1 + \dots + (c_k \bmod c)x_k = d.
\tag{26}
$$

(See (19) and (21) in the example above.)

This process must terminate, since each step reduces either the number of equations or the size of the smallest nonzero coefficient in the system. When this procedure is applied to the equation $ux + vy = 1$, for specific integers $u$ and $v$, it runs through essentially the steps of Algorithm X.

The transformation-of-variables procedure just explained is a simple and straightforward way to solve linear equations when the variables are allowed to take on integer values only, but it isn't the best method available for this problem. Substantial refinements are possible, but beyond the scope of this book. [See Henri Cohen, *A Course in Computational Algebraic Number Theory* (New York: Springer, 1993), Chapter 2.]

Variants of Euclid's algorithm can be used also with Gaussian integers $u + iu'$ and in certain other quadratic number fields. See, for example, A. Hurwitz, *Acta Math.* **11** (1887), 187–200; E. Kaltofen and H. Rolletschek, *Math. Comp.* **53** (1989), 697–720; A. Knopfmacher and J. Knopfmacher, *BIT* **31** (1991), 286–292.

**High-precision calculation.** If $u$ and $v$ are very large integers, requiring a multiple-precision representation, the binary method (Algorithm B) is a simple and fairly efficient means of calculating their greatest common divisor, since it involves only subtractions and shifting.

By contrast, Euclid's algorithm seems much less attractive, since step A2 requires a multiple-precision division of $u$ by $v$. But this difficulty is not really as bad as it seems, since we will prove in Section 4.5.3 that the quotient $\lfloor u/v \rfloor$ is almost always very small. For example, assuming random inputs, the quotient $\lfloor u/v \rfloor$ will be less than $1000$ approximately $99.856$ percent of the time. Therefore it is almost always possible to find $\lfloor u/v \rfloor$ and $(u \bmod v)$ using single-precision calculations, together with the comparatively simple operation of calculating $u - qv$ where $q$ is a single-precision number. Furthermore, if it does turn out that $u$ is much larger than $v$ (for instance, the initial input data might have this form), we don't really mind having a large quotient $q$, since Euclid's algorithm makes a great deal of progress when it replaces $u$ by $u \bmod v$ in such a case.

A significant improvement in the speed of Euclid's algorithm when high-precision numbers are involved can be achieved by using a method due to D. H. Lehmer [*AMM* **45** (1938), 227–233]. Working only with the leading digits of large numbers, it is possible to do most of the calculations with single-precision arithmetic, and to make a substantial reduction in the number of multiple-precision operations involved. The idea is to save time by doing a "virtual" calculation instead of the actual one.

For example, let us consider the pair of eight-digit numbers $u = 27182818$, $v = 10000000$, assuming that we are using a machine with only four-digit words.

<!-- [Vol. 2 | Book Page 346 | PDF Page 358] -->

Let $u' = 2718$, $v' = 1001$, $u'' = 2719$, $v'' = 1000$; then $u'/v'$ and $u''/v''$ are approximations to $u/v$, with

$$
u'/v' < u/v < u''/v''.
\tag{27}
$$

The ratio $u/v$ determines the sequence of quotients obtained in Euclid's algorithm. If we perform Euclid's algorithm simultaneously on the single-precision values $(u', v')$ and $(u'', v'')$ until we get a different quotient, it is not difficult to see that the same sequence of quotients would have appeared to this point if we had worked with the multiple-precision numbers $(u, v)$. Thus, consider what happens when Euclid's algorithm is applied to $(u', v')$ and to $(u'', v'')$:

$$
\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad\qquad\qquad}r@{\qquad}r@{\qquad}r}
u' & v' & q' & u'' & v'' & q'' \\[2pt]
2718 & 1001 & 2 & 2719 & 1000 & 2 \\
1001 & 716 & 1 & 1000 & 719 & 1 \\
716 & 285 & 2 & 719 & 281 & 2 \\
285 & 146 & 1 & 281 & 157 & 1 \\
146 & 139 & 1 & 157 & 124 & 1 \\
139 & 7 & 19 & 124 & 33 & 3
\end{array}
$$

The first five quotients are the same in both cases, so they must be the true ones. But on the sixth step we find that $q' \ne q''$, so the single-precision calculations are suspended. We have gained the knowledge that the calculation would have proceeded as follows if we had been working with the original multiple-precision numbers:

$$
\begin{array}{r@{\qquad}r@{\qquad}c}
\multicolumn{1}{c}{u} & \multicolumn{1}{c}{v} & q \\[2pt]
u_0 & v_0 & 2 \\
v_0 & u_0 - 2v_0 & 1 \\
u_0 - 2v_0 & -u_0 + 3v_0 & 2 \\
-u_0 + 3v_0 & 3u_0 - 8v_0 & 1 \\
3u_0 - 8v_0 & -4u_0 + 11v_0 & 1 \\
-4u_0 + 11v_0 & 7u_0 - 19v_0 & ?
\end{array}
\tag{28}
$$

(The next quotient lies somewhere between $3$ and $19$.) No matter how many digits are in $u$ and $v$, the first five steps of Euclid's algorithm would be the same as (28), so long as (27) holds. We can therefore avoid the multiple-precision operations of the first five steps, and replace them all by a multiple-precision calculation of $-4u_0 + 11v_0$ and $7u_0 - 19v_0$. In this case we obtain $u = 1268728$, $v = 279726$; the calculation can now continue in a similar manner with $u' = 1268$, $v' = 280$, $u'' = 1269$, $v'' = 279$, etc. If we had a larger accumulator, more steps could be done by single-precision calculations. Our example showed that only five cycles of Euclid's algorithm were combined into one multiple step,^* but with (say) a word size of $10$ digits we could do about twelve cycles at a time. Results proved in Section 4.5.3 imply that the number of multiple-precision cycles that can be replaced at each iteration is essentially proportional to the number of digits used in the single-precision calculations.

Lehmer's method can be formulated as follows:

<!-- [Vol. 2 | Book Page 347 | PDF Page 359] -->

**Algorithm L** (*Euclid's algorithm for large numbers*). Let $u$ and $v$ be nonnegative integers, with $u \ge v$, represented in multiple precision. This algorithm computes the greatest common divisor of $u$ and $v$, making use of auxiliary single-precision $p$-digit variables $\hat{u}$, $\hat{v}$, $A$, $B$, $C$, $D$, $T$, $q$, and auxiliary multiple-precision variables $t$ and $w$.

- **L1.** [Initialize.] If $v$ is small enough to be represented as a single-precision value, calculate $\gcd(u, v)$ by Algorithm A and terminate the computation. Otherwise, let $\hat{u}$ be the $p$ leading digits of $u$, and let $\hat{v}$ be the corresponding digits of $v$; in other words, if radix-$b$ notation is being used, $\hat{u} \leftarrow \lfloor u/b^k \rfloor$ and $\hat{v} \leftarrow \lfloor v/b^k \rfloor$, where $k$ is as small as possible consistent with the condition $\hat{u} < b^p$.
  Set $A \leftarrow 1$, $B \leftarrow 0$, $C \leftarrow 0$, $D \leftarrow 1$. (These variables represent the coefficients in (28), where

$$
u = Au_0 + Bv_0, \qquad \text{and} \qquad v = Cu_0 + Dv_0,
\tag{29}
$$

  in the equivalent actions of Algorithm A on multiple-precision numbers. We also have

$$
u' = \hat{u} + B, \qquad v' = \hat{v} + D, \qquad u'' = \hat{u} + A, \qquad v'' = \hat{v} + C
\tag{30}
$$

  in terms of the notation in the example worked above.)
- **L2.** [Test quotient.] Set $q \leftarrow \lfloor(\hat{u} + A)/(\hat{v} + C)\rfloor$. If $q \ne \lfloor(\hat{u} + B)/(\hat{v} + D)\rfloor$, go to step L4. (This step tests if $q' \ne q''$, in the notation of the example above. Single-precision overflow can occur in special circumstances during the computation in this step, but only when $\hat{u} = b^p - 1$ and $A = 1$ or when $\hat{v} = b^p - 1$ and $D = 1$; the conditions

$$
\begin{aligned}
0 \le \hat{u} + A &\le b^p, &\qquad 0 \le \hat{v} + C &< b^p, \\
0 \le \hat{u} + B &< b^p, &\qquad 0 \le \hat{v} + D &\le b^p
\end{aligned}
\tag{31}
$$

  will always hold, because of (30). It is possible to have $\hat{v} + C = 0$ or $\hat{v} + D = 0$, but not both simultaneously; therefore division by zero in this step is taken to mean "Go directly to L4.")
- **L3.** [Emulate Euclid.] Set $T \leftarrow A - qC$, $A \leftarrow C$, $C \leftarrow T$, $T \leftarrow B - qD$, $B \leftarrow D$, $D \leftarrow T$, $T \leftarrow \hat{u} - q\hat{v}$, $\hat{u} \leftarrow \hat{v}$, $\hat{v} \leftarrow T$, and go back to step L2. (These single-precision calculations are the equivalent of multiple-precision operations, as in (28), under the conventions of (29).)
- **L4.** [Multiprecision step.] If $B = 0$, set $t \leftarrow u \bmod v$, $u \leftarrow v$, $v \leftarrow t$, using multiple-precision division. (This happens only if the single-precision operations cannot simulate any of the multiple-precision ones. It implies that Euclid's algorithm requires a very large quotient, and this is an extremely rare occurrence.) Otherwise, set $t \leftarrow Au$, $t \leftarrow t + Bv$, $w \leftarrow Cu$, $w \leftarrow w + Dv$, $u \leftarrow t$, $v \leftarrow w$ (using straightforward multiple-precision operations). Go back to step L1. $\blacksquare$

<!-- [Vol. 2 | Book Page 348 | PDF Page 360] -->

The values of $A$, $B$, $C$, $D$ remain as single-precision numbers throughout this calculation, because of (31).

Algorithm L requires a somewhat more complicated program than Algorithm B, but with large numbers it will be faster on many computers. The binary technique of Algorithm B can, however, be speeded up in a similar way (see exercise 38), to the point where it continues to win. Algorithm L has the advantage that it determines the sequence of quotients obtained in Euclid's algorithm, and this has numerous applications (see, for example, exercises 43, 47, 49, and 51 in Section 4.5.3). See also exercise 4.5.3–46.

***Analysis of the binary algorithm.** Let us conclude this section by studying the running time of Algorithm B, in order to justify the formulas stated earlier.

An exact determination of the Algorithm B's behavior appears to be exceedingly difficult to derive, but we can begin to study it by means of an approximate model. Suppose that $u$ and $v$ are odd numbers, with $u > v$ and

$$
\lfloor\lg u\rfloor = m, \qquad \lfloor\lg v\rfloor = n.
\tag{32}
$$

(Thus, $u$ is an $(m + 1)$-bit number, and $v$ is an $(n + 1)$-bit number.) Consider a subtract-and-shift cycle of Algorithm B, namely an operation that starts at step B6 and then stops after step B5 is finished. Every subtract-and-shift cycle with $u > v$ forms $u - v$ and shifts this quantity right until obtaining an odd number $u'$ that replaces $u$. Under random conditions, we would expect to have $u' = (u - v)/2$ about one-half of the time, $u' = (u - v)/4$ about one-fourth of the time, $u' = (u - v)/8$ about one-eighth of the time, and so on. We have

$$
\lfloor\lg u'\rfloor = m - k - r,
\tag{33}
$$

where $k$ is the number of places that $u - v$ is shifted right, and where $r$ is $\lfloor\lg u\rfloor - \lfloor\lg(u - v)\rfloor$, the number of bits lost at the left during the subtraction of $v$ from $u$. Notice that $r \le 1$ when $m \ge n + 2$, and $r \ge 1$ when $m = n$.

The interaction between $k$ and $r$ is quite messy (see exercise 20), but Richard Brent has discovered a nice way to analyze the approximate behavior by assuming that $u$ and $v$ are large enough that a continuous distribution describes the ratio $v/u$, while $k$ varies discretely. [See *Algorithms and Complexity*, edited by J. F. Traub (New York: Academic Press, 1976), 321–355.] Let us assume that $u$ and $v$ are large integers that are essentially random, except that they are odd and their ratio has a certain probability distribution. Then the least significant bits of the quantity $t = u - v$ in step B6 will be essentially random, except that $t$ will be even. Hence $t$ will be an odd multiple of $2^k$ with probability $2^{-k}$; this is the approximate probability that $k$ right shifts will be needed in the subtract-and-shift cycle. In other words, we obtain a reasonable approximation to the behavior of Algorithm B if we assume that step B4 always branches to B3 with probability $1/2$.

Let $G_n(x)$ be the probability that $\min(u, v)/\max(u, v)$ is $\ge x$ after $n$ subtract-and-shift cycles have been performed under this assumption. If $u \ge v$ and if exactly $k$ right shifts are performed, the ratio $X = v/u$ is changed to $X' =$

<!-- [Vol. 2 | Book Page 349 | PDF Page 361] -->

$\min\bigl(2^k v/(u - v), (u - v)/2^k v\bigr) = \min\bigl(2^k X/(1 - X), (1 - X)/2^k X\bigr)$. Thus we will have $X' \ge x$ if and only if $2^k X/(1 - X) \ge x$ and $(1 - X)/2^k X \ge x$; and this is the same as

$$
\frac{1}{1 + 2^k/x} \le X \le \frac{1}{1 + 2^k x}.
\tag{34}
$$

Therefore $G_n(x)$ satisfies the interesting recurrence

$$
G_{n+1}(x) = \sum_{k \ge 1} 2^{-k}\left(G_n\left(\frac{1}{1 + 2^k/x}\right) - G_n\left(\frac{1}{1 + 2^k x}\right)\right),
\tag{35}
$$

where $G_0(x) = 1 - x$ for $0 \le x \le 1$. Computational experiments indicate that $G_n(x)$ converges rapidly to a limiting distribution $G_\infty(x) = G(x)$, although a formal proof of convergence seems to be difficult. We shall assume that $G(x)$ exists; hence it satisfies

$$
\begin{gather}
G(x) = \sum_{k \ge 1} 2^{-k}\left(G\left(\frac{1}{1 + 2^k/x}\right) - G\left(\frac{1}{1 + 2^k x}\right)\right), \qquad \text{for } 0 \le x \le 1; \tag{36} \\
G(0) = 1; \qquad\qquad\qquad\qquad G(1) = 0. \tag{37}
\end{gather}
$$

Let

$$
\begin{aligned}
S(x) &= \frac{1}{2}G\left(\frac{1}{1 + 2x}\right) + \frac{1}{4}G\left(\frac{1}{1 + 4x}\right) + \frac{1}{8}G\left(\frac{1}{1 + 8x}\right) + \dots \\
&= \sum_{k \ge 1} 2^{-k} G\left(\frac{1}{1 + 2^k x}\right);
\end{aligned}
\tag{38}
$$

then we have

$$
G(x) = S(1/x) - S(x).
\tag{39}
$$

It is convenient to define

$$
G(1/x) = -G(x),
\tag{40}
$$

so that (39) holds for all $x > 0$. As $x$ runs from $0$ to $\infty$, $S(x)$ increases from $0$ to $1$, hence $G(x)$ decreases from $+1$ to $-1$. Of course $G(x)$ is no longer a probability when $x > 1$; but it is meaningful nevertheless (see exercise 23).

We will assume that there are power series $\alpha(x)$, $\beta(x)$, $\gamma_m(x)$, $\delta_m(x)$, $\lambda(x)$, $\mu(x)$, $\sigma_m(x)$, $\tau_m(x)$, and $\rho(x)$ such that

$$
\begin{align}
G(x) &= \alpha(x)\lg x + \beta(x) + \sum_{m=1}^\infty \bigl(\gamma_m(x)\cos 2\pi m\lg x + \delta_m(x)\sin 2\pi m\lg x\bigr), \tag{41} \\
S(x) &= \lambda(x)\lg x + \mu(x) + \sum_{m=1}^\infty \bigl(\sigma_m(x)\cos 2\pi m\lg x + \tau_m(x)\sin 2\pi m\lg x\bigr), \tag{42} \\
\rho(x) &= G(1 + x) = \rho_1 x + \rho_2 x^2 + \rho_3 x^3 + \rho_4 x^4 + \rho_5 x^5 + \rho_6 x^6 + \dots\,, \tag{43}
\end{align}
$$

because it can be shown that the solutions $G_n(x)$ to (35) have this property for $n \ge 1$. (See, for example, exercise 30.) The power series converge for $|x| < 1$.

<!-- [Vol. 2 | Book Page 350 | PDF Page 362] -->

![Fig. 10. The limiting distribution of ratios in the binary gcd algorithm.](../../assets/vol2/fig_04_10_binary_gcd_limiting_distribution.png)

**Fig. 10.** The limiting distribution of ratios in the binary gcd algorithm.

What can we deduce about $\alpha(x), \dots, \rho(x)$ from equations (36)–(43)? In the first place we have

$$
2S(x) = G\bigl(1/(1 + 2x)\bigr) + S(2x) = S(2x) - \rho(2x)
\tag{44}
$$

from (38), (40), and (43). Consequently Eq. (42) holds if and only if

$$
\begin{align}
2\lambda(x) &= \lambda(2x); \tag{45} \\
2\mu(x) &= \mu(2x) + \lambda(2x) - \rho(2x); \tag{46} \\
2\sigma_m(x) &= \sigma_m(2x), \qquad 2\tau_m(x) = \tau_m(2x), \qquad \text{for } m \ge 1. \tag{47}
\end{align}
$$

Relation (45) tells us that $\lambda(x)$ is simply a constant multiple of $x$; we will write

$$
\lambda(x) = -\lambda x
\tag{48}
$$

because the constant is negative. (The relevant coefficient turns out to be

$$
\lambda = 0.39792\,26811\,88316\,64407\,67071\,61142\,65498\,23098+,
\tag{49}
$$

but no easy way to compute it is known.) Relation (46) tells us that $\rho_1 = -\lambda$, and that $2\mu_k = 2^k \mu_k - 2^k \rho_k$ when $k > 1$; in other words,

$$
\mu_k = \rho_k / (1 - 2^{1-k}), \qquad \text{for } k \ge 2.
\tag{50}
$$

We also know from (47) that the two families of power series

$$
\sigma_m(x) = \sigma_m x, \qquad\qquad \tau_m(x) = \tau_m x
\tag{51}
$$

are simply linear functions. (This is not true for $\gamma_m(x)$ and $\delta_m(x)$.)

Replacing $x$ by $1/2x$ in (44) yields

$$
2S(1/2x) = S(1/x) + G\bigl(x/(1 + x)\bigr),
\tag{52}
$$

and (39) converts this equation to a relation between $G$ and $S$ when $x$ is near $0$:

$$
2G(2x) + 2S(2x) = G(x) + S(x) + G\bigl(x/(1 + x)\bigr).
\tag{53}
$$

<!-- [Vol. 2 | Book Page 351 | PDF Page 363] -->

The coefficients of $\lg x$ must agree when both sides of this equation are expanded in power series, hence

$$
2\alpha(2x) - 4\lambda x = \alpha(x) - \lambda x + \alpha\bigl(x/(1 + x)\bigr).
\tag{54}
$$

Equation (54) is a recurrence that defines $\alpha(x)$. In fact, let us consider the function $\psi(z)$ that satisfies

$$
\psi(z) = \frac{1}{2}\left(z + \psi\left(\frac{z}{2}\right) + \psi\left(\frac{z}{2 + z}\right)\right), \qquad \psi(0) = 0, \quad \psi'(0) = 1.
\tag{55}
$$

Then (54) says that

$$
\alpha(x) = \frac{3}{2}\lambda\psi(x).
\tag{56}
$$

Moreover, iteration of (55) yields

$$
\begin{aligned}
\psi(z) &= \frac{z}{2}\left(\frac{1}{1} + \frac{1}{2}\left(\frac{1}{2} + \frac{1}{2 + z}\right) + \frac{1}{4}\left(\frac{1}{4} + \frac{1}{4 + z} + \frac{1}{4 + 2z} + \frac{1}{4 + 3z}\right) + \dots\right) \\
&= \frac{z}{2}\sum_{k \ge 0} \frac{1}{2^k} \sum_{0 \le j < 2^k} \frac{1}{2^k + jz}.
\end{aligned}
\tag{57}
$$

It follows that the power series expansion of $\psi(z)$ is

$$
\psi(z) = \sum_{n \ge 1} (-1)^{n-1} \psi_n z^n, \qquad \psi_n = \frac{1}{2n}\sum_{k=0}^{n-1} \frac{B_k}{2^{k+1} - 1}\binom{n}{k} + \frac{\delta_{n1}}{2};
\tag{58}
$$

see exercise 27. This formula for $\psi_n$ is surprisingly similar to an expression that arises in connection with digital search tree algorithms, Eq. 6.3–(18). Exercise 28 proves that $\psi_n = \Theta(n^{-2})$.

We now know $\alpha(x)$, except for the constant $\lambda = -\rho_1$, and (50) relates $\mu(x)$ to $\rho(x)$ except for the coefficient $\mu_1$. The answer to exercise 25 shows that the coefficients of $\rho(x)$ can all be expressed in terms of $\rho_1, \rho_3, \rho_5, \dots$; moreover, the constants $\sigma_m$ and $\tau_m$ can be computed by the method used to solve exercise 29, and complicated relations also hold between the coefficients of the functions $\gamma_m(x)$ and $\delta_m(x)$. However, there seems to be no way to compute all the coefficients of the various functions that enter into $G(x)$ except to iterate the recurrence (36) by elaborate numerical methods.

Once we have computed a good approximation to $G(x)$, we can estimate the asymptotic average running time of Algorithm B as follows: If $u \ge v$ and if $k$ right shifts are performed, the quantity $Y = uv$ is changed to $Y' = (u - v)v/2^k$; hence the ratio $Y/Y'$ is $2^k/(1 - X)$, where $X = v/u$ is $\ge x$ with probability $G(x)$. Therefore the number of bits in $uv$ decreases on the average by the constant

$$
b = \mathrm{E}\lg(Y/Y') = \sum_{k \ge 1} 2^{-k}\left(f_k(0) + \int_0^1 G(x)f_k'(x)\,dx\right),
$$

<!-- [Vol. 2 | Book Page 352 | PDF Page 364] -->

where $f_k(x) = \lg\bigl(2^k/(1 - x)\bigr)$; we have

$$
b = \sum_{k \ge 1} 2^{-k}\left(k + \int_0^1 \frac{G(x)\,dx}{(1 - x)\ln 2}\right) = 2 + \int_0^1 \frac{G(x)\,dx}{(1 - x)\ln 2}.
\tag{59}
$$

When eventually $u = v$, the expected value of $\lg uv$ will be approximately $0.9779$ (see exercise 14); therefore the total number of subtract-and-shift cycles of Algorithm B will be approximately $1/b$ times the initial value of $\lg uv$. By symmetry, this is about $2/b$ times the initial value of $\lg u$. Numerical computations carried out by Richard Brent in 1997 give the value

$$
2/b = 0.70597\,12461\,01916\,39152\,93141\,35852\,88176\,66677+
\tag{60}
$$

for this fundamental constant.

A deeper study of these functions by Brigitte Vallée [work in progress] has led her to suspect that the constants $\lambda$ and $b$ might be related by the remarkable formula

$$
\frac{\lambda}{b} = \frac{2\ln 2}{\pi^2}.
\tag{61}
$$

Sure enough, the values computed by Brent agree perfectly with this tantalizing conjecture.

Let us return to our assumption in (32) that $u$ and $v$ are odd and in the ranges $2^m \le u < 2^{m+1}$ and $2^n \le v < 2^{n+1}$. Empirical tests of Algorithm B with several million random inputs and with various values of $m$ and $n$ in the range $29 \le m, n \le 37$ indicate that the actual average behavior of the algorithm is given by

$$
\begin{aligned}
C &\approx \tfrac{1}{2}m + 0.203n + 1.9 - 0.4(0.6)^{m-n}, \\
D &\approx \phantom{\tfrac{1}{2}}m + 0.41n\phantom{0} - 0.5 - 0.7(0.6)^{m-n},
\end{aligned}
\qquad m \ge n,
\tag{62}
$$

with a rather small standard deviation from these observed average values. The coefficients $\frac{1}{2}$ and $1$ of $m$ in (62) can be verified rigorously (see exercise 21).

If we assume instead that $u$ and $v$ are to be *any* integers, independently and uniformly distributed over the ranges

$$
1 \le u < 2^N, \qquad 1 \le v < 2^N,
\tag{63}
$$

then we can calculate the average values of $C$ and $D$ from the data already given:

$$
C \approx 0.70N + O(1), \qquad D \approx 1.41N + O(1).
\tag{64}
$$

(See exercise 22.) This agrees perfectly with the results of further empirical tests, made on several million random inputs for $N \le 30$; the latter tests show that we may take

$$
C = 0.70N - 0.5, \qquad D = 1.41N - 2.7
\tag{65}
$$

as decent estimates of the values, given this distribution of the inputs $u$ and $v$.

The theoretical analysis in Brent's continuous model of Algorithm B predicts that $C$ and $D$ will be asymptotically equal to $2N/b$ and $4N/b$ under assumption (63), where $2/b \approx 0.70597$ is the constant in (60). The agreement with

<!-- [Vol. 2 | Book Page 353 | PDF Page 365] -->

experiment is so good that Brent's constant $2/b$ must be the true value of the number "$0.70$" in (65), and we should replace $0.203$ by $0.206$ in (62).

This completes our study of the average values of $C$ and $D$. The other three quantities that appear in the running time of Algorithm B are quite easy to analyze; see exercises 6, 7, and 8.

Now that we know approximately how Algorithm B behaves on the average, let's consider a "worst case" scenario: What values of $u$ and $v$ are in some sense the hardest to handle? If we assume as before that

$$
\lfloor\lg u\rfloor = m \qquad \text{and} \qquad \lfloor\lg v\rfloor = n,
$$

we want to find $u$ and $v$ that make the algorithm run most slowly. The subtractions take somewhat longer than the shifts, when the auxiliary bookkeeping is considered, so this question may be rephrased by asking for the inputs $u$ and $v$ that require the most subtractions. The answer is somewhat surprising; the maximum value of $C$ is exactly

$$
\max(m, n) + 1,
\tag{66}
$$

although a naïve analysis would predict that substantially higher values of $C$ are possible (see exercise 35). The derivation of the worst case (66) is quite interesting, so it has been left as an amusing problem for readers to work out for themselves (see exercises 36 and 37).

### EXERCISES

**1.** $[M21]$ How can (8), (9), (10), (11), and (12) be derived easily from (6) and (7)?

**2.** $[M22]$ Given that $u$ divides $v_1 v_2 \dots v_n$, prove that $u$ divides

$$
\gcd(u, v_1)\gcd(u, v_2)\dots\gcd(u, v_n).
$$

**3.** $[M23]$ Show that the number of ordered pairs of positive integers $(u, v)$ such that $\operatorname{lcm}(u, v) = n$ is the number of divisors of $n^2$.

**4.** $[M21]$ Given positive integers $u$ and $v$, show that there are divisors $u'$ of $u$ and $v'$ of $v$ such that $u' \perp v'$ and $u'v' = \operatorname{lcm}(u, v)$.

**► 5.** $[M26]$ Invent an algorithm (analogous to Algorithm B) for calculating the greatest common divisor of two integers based on their *balanced ternary* representation. Demonstrate your algorithm by applying it to the calculation of $\gcd(40902, 24140)$.

**6.** $[M22]$ Given that $u$ and $v$ are random positive integers, find the mean and the standard deviation of the quantity $A$ that enters into the timing of Program B. (This is the number of right shifts applied to both $u$ and $v$ during the preparatory phase.)

**7.** $[M20]$ Analyze the quantity $B$ that enters into the timing of Program B.

**► 8.** $[M25]$ Show that in Program B, the average value of $E$ is approximately equal to $\frac{1}{2}C_{\text{ave}}$, where $C_{\text{ave}}$ is the average value of $C$.

**9.** $[18]$ Using Algorithm B and hand calculation, find $\gcd(31408, 2718)$. Also find integers $m$ and $n$ such that $31408m + 2718n = \gcd(31408, 2718)$, using Algorithm X.

<!-- [Vol. 2 | Book Page 354 | PDF Page 366] -->

**► 10.** $[HM24]$ Let $q_n$ be the number of ordered pairs of integers $(u, v)$ lying in the range $1 \le u, v \le n$ such that $u \perp v$. The object of this exercise is to prove that we have $\lim_{n\to\infty} q_n/n^2 = 6/\pi^2$, thereby establishing Theorem D.
- **a)** Use the principle of inclusion and exclusion (Section 1.3.3) to show that

$$
q_n = n^2 - \sum_{p_1} \lfloor n/p_1 \rfloor^2 + \sum_{p_1 < p_2} \lfloor n/p_1 p_2 \rfloor^2 - \dots\,,
$$

  where the sums are taken over all *prime* numbers $p_i$.
- **b)** The *Möbius function* $\mu(n)$ is defined by the rules $\mu(1) = 1$, $\mu(p_1 p_2 \dots p_r) = (-1)^r$ if $p_1, p_2, \dots, p_r$ are distinct primes, and $\mu(n) = 0$ if $n$ is divisible by the square of a prime. Show that $q_n = \sum_{k \ge 1} \mu(k)\lfloor n/k \rfloor^2$.
- **c)** As a consequence of (b), prove that $\lim_{n\to\infty} q_n/n^2 = \sum_{k \ge 1} \mu(k)/k^2$.
- **d)** Prove that $\bigl(\sum_{k \ge 1} \mu(k)/k^z\bigr)\bigl(\sum_{m \ge 1} 1/m^z\bigr) = 1$. *Hint:* When the series are absolutely convergent we have

$$
\left(\sum_{k \ge 1} a_k/k^z\right)\left(\sum_{m \ge 1} b_m/m^z\right) = \sum_{n \ge 1} \left(\sum_{d \backslash n} a_d b_{n/d}\right) \bigg/ n^z.
$$

**11.** $[M22]$ What is the probability that $\gcd(u, v) \le 3$? (See Theorem D.) What is the *average* value of $\gcd(u, v)$?

**12.** $[M24]$ (E. Cesàro.) If $u$ and $v$ are random positive integers, what is the average number of (positive) divisors they have in common? [*Hint:* See the identity in exercise 10(d), with $a_k = b_m = 1$.]

**13.** $[HM23]$ Given that $u$ and $v$ are random *odd* positive integers, show that they are relatively prime with probability $8/\pi^2$.

**► 14.** $[HM25]$ What is the expected value of $\ln\gcd(u, v)$ when $u$ and $v$ are (a) random positive integers? (b) random positive odd integers?

**15.** $[M21]$ What are the values of $v_1$ and $v_2$ when Algorithm X terminates?

**► 16.** $[M22]$ Design an algorithm to *divide $u$ by $v$ modulo $m$*, given positive integers $u$, $v$, and $m$, with $v$ relatively prime to $m$. In other words, your algorithm should find $w$, in the range $0 \le w < m$, such that $u \equiv vw \pmod m$.

**► 17.** $[M20]$ Given two integers $u$ and $v$ such that $uv \equiv 1 \pmod{2^e}$, explain how to compute an integer $u'$ such that $u'v \equiv 1 \pmod{2^{2e}}$. [This leads to a fast algorithm for computing the reciprocal of an odd number modulo a power of $2$, since we can start with a table of all such reciprocals for $e = 8$ or $e = 16$.]

**► 18.** $[M24]$ Show how Algorithm L can be extended (as Algorithm A was extended to Algorithm X) to obtain solutions of (15) when $u$ and $v$ are large.

**19.** $[21]$ Use the text's method to find a general solution in integers to the following sets of equations:

$$
\begin{array}{r@{\ }l@{\qquad\qquad\qquad}r@{\ }l}
\text{a)} & \begin{aligned}
3x + 7y + 11z &= 1 \\
5x + 7y - \phantom{0}5z &= 3
\end{aligned}
&
\text{b)} & \begin{aligned}
3x + 7y + 11z &= \phantom{-}1 \\
5x + 7y - \phantom{0}5z &= -3
\end{aligned}
\end{array}
$$

**20.** $[M37]$ Let $u$ and $v$ be odd integers, independently and uniformly distributed in the ranges $2^m \le u < 2^{m+1}$, $2^n \le v < 2^{n+1}$. What is the *exact* probability that a single subtract-and-shift cycle in Algorithm B reduces $u$ and $v$ to the ranges $2^{m'} \le u < 2^{m'+1}$, $2^{n'} \le v < 2^{n'+1}$, as a function of $m$, $n$, $m'$, and $n'$?

<!-- [Vol. 2 | Book Page 355 | PDF Page 367] -->

**21.** $[HM26]$ Let $C_{mn}$ and $D_{mn}$ be the average number of subtraction steps and shift steps, respectively, in Algorithm B, when $u$ and $v$ are odd, $\lfloor\lg u\rfloor = m$, $\lfloor\lg v\rfloor = n$. Show that for fixed $n$, $C_{mn} = \frac{1}{2}m + O(1)$ and $D_{mn} = m + O(1)$ as $m \to \infty$.

**22.** $[M28]$ Continuing the previous exercise, show that if $C_{mn} = \alpha m + \beta n + \gamma$ for some constants $\alpha$, $\beta$, and $\gamma$, then

$$
\begin{aligned}
\sum_{1 \le n < m \le N} (N - m)(N - n) 2^{m+n-2} C_{mn} &= 2^{2N}\bigl(\tfrac{11}{27}(\alpha + \beta)N + O(1)\bigr), \\
\sum_{1 \le n \le N} (N - n)^2 2^{2n-2} C_{nn} &= 2^{2N}\bigl(\tfrac{5}{27}(\alpha + \beta)N + O(1)\bigr).
\end{aligned}
$$

**23.** $[M20]$ What is the probability that $v/u \le x$ after $n$ subtract-and-shift cycles of Algorithm B, when the algorithm begins with large random integers? (Here $x$ is any real number $\ge 0$; we do not assume that $u \ge v$.)

**24.** $[M20]$ Suppose $u > v$ in step B6, and assume that the ratio $v/u$ has Brent's limiting distribution $G$. What is the probability that $u < v$ the next time step B6 is encountered?

**25.** $[M21]$ Eq. (46) implies that $\rho_1 = -\lambda$; prove that $\rho_2 = \lambda/2$.

**26.** $[M22]$ Prove that when $G(x)$ satisfies (36)–(40) we have

$$
2G(x) - 5G(2x) + 2G(4x) = G(1 + 2x) - 2G(1 + 4x) + 2G(1 + 1/x) - G(1 + 1/2x).
$$

**27.** $[M22]$ Prove (58), which expresses $\psi_n$ in terms of Bernoulli numbers.

**28.** $[HM36]$ Study the asymptotic behavior of $\psi_n$. *Hint:* See exercise 6.3–34.

**29.** $[HM26]$ (R. P. Brent.) Find $G_1(x)$, the distribution of $\min(u, v)/\max(u, v)$ after the first subtract-and-shift cycle of Algorithm B as defined in (35). *Hint:* Let $S_{n+1}(x) = \sum_{k=1}^\infty 2^{-k} G_n\bigl(1/(1 + 2^k x)\bigr)$, and use the method of Mellin transforms for harmonic sums [see P. Flajolet, X. Gourdon, and P. Dumas, *Theor. Comp. Sci.* **144** (1995), 3–58].

**30.** $[HM39]$ Continuing the previous exercise, determine $G_2(x)$.

**31.** $[HM46]$ Prove or disprove Vallée's conjecture (61).

**32.** $[HM47]$ Is there a unique continuous function $G(x)$ that satisfies (36) and (37)?

**33.** $[M46]$ Analyze Harris's "binary Euclidean algorithm," stated after Program B.

**34.** $[HM49]$ Find a rigorous proof that Brent's model describes the asymptotic behavior of Algorithm B.

**35.** $[M23]$ Consider a directed graph with vertices $(m, n)$ for all nonnegative integers $m, n \ge 0$, having arcs from $(m, n)$ to $(m', n')$ whenever it is possible for a subtract-and-shift cycle of Algorithm B to transform integers $u$ and $v$ with $\lfloor\lg u\rfloor = m$ and $\lfloor\lg v\rfloor = n$ into integers $u'$ and $v'$ with $\lfloor\lg u'\rfloor = m'$ and $\lfloor\lg v'\rfloor = n'$; there also is a special "Stop" vertex, with arcs from $(n, n)$ to Stop for all $n \ge 0$. What is the length of the longest path from $(m, n)$ to Stop? (This gives an upper bound on the maximum running time of Algorithm B.)

**► 36.** $[M28]$ Given $m \ge n \ge 1$, find values of $u$ and $v$ with $\lfloor\lg u\rfloor = m$ and $\lfloor\lg v\rfloor = n$ such that Algorithm B requires $m + 1$ subtraction steps.

**37.** $[M32]$ Prove that the subtraction step B6 of Algorithm B is never executed more than $1 + \lfloor\lg\max(u, v)\rfloor$ times.

**► 38.** $[M32]$ (R. W. Gosper.) Demonstrate how to modify Algorithm B for large numbers, using ideas analogous to those in Algorithm L.

<!-- [Vol. 2 | Book Page 356 | PDF Page 368] -->

**► 39.** $[M28]$ (V. R. Pratt.) Extend Algorithm B to an Algorithm Y that is analogous to Algorithm X.

**► 40.** $[M25]$ (R. P. Brent and H. T. Kung.) The following variant of the binary gcd algorithm is better than Algorithm B from the standpoint of hardware implementation, because it does not require testing the sign of $u - v$. Assume that $u$ is odd; $u$ and $v$ can be either positive or negative.

- **K1.** [Initialize.] Set $c \leftarrow 0$. (This counter estimates the difference between $\lg|u|$ and $\lg|v|$.)
- **K2.** [Done?] If $v = 0$, terminate with $|u|$ as the answer.
- **K3.** [Make $v$ odd.] Set $v \leftarrow v/2$ and $c \leftarrow c + 1$ zero or more times, until $v$ is odd.
- **K4.** [Make $c \le 0$.] If $c > 0$, interchange $u \leftrightarrow v$ and set $c \leftarrow -c$.
- **K5.** [Reduce.] Set $w \leftarrow (u + v)/2$. If $w$ is even, set $v \leftarrow w$; otherwise set $v \leftarrow w - v$. Return to step K2. $\blacksquare$

Prove that step K2 is performed at most $2 + 2\lg\max(|u|, |v|)$ times.

**41.** $[M22]$ Use Euclid's algorithm to find a simple formula for $\gcd(10^m - 1, 10^n - 1)$ when $m$ and $n$ are nonnegative integers.

**42.** $[M30]$ Evaluate the determinant

$$
\left|\begin{matrix}
\gcd(1, 1) & \gcd(1, 2) & \dots & \gcd(1, n) \\
\gcd(2, 1) & \gcd(2, 2) & \dots & \gcd(2, n) \\
\vdots & \vdots & & \vdots \\
\gcd(n, 1) & \gcd(n, 2) & \dots & \gcd(n, n)
\end{matrix}\right|.
$$
