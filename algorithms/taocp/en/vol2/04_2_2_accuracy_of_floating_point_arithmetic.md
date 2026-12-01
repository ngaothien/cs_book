<!-- [Vol. 2 | Book Page 229 | PDF Page 241] -->

> *Round numbers are always false.*
> — SAMUEL JOHNSON (1750)

> *I shall speak in round numbers, not absolutely accurate,*
> *yet not so wide from truth as to vary the result materially.*
> — THOMAS JEFFERSON (1824)

## 4.2.2. Accuracy of Floating Point Arithmetic

Floating point computation is by nature inexact, and programmers can easily misuse it so that the computed answers consist almost entirely of "noise." One of the principal problems of numerical analysis is to determine how accurate the results of certain numerical methods will be. There's a credibility gap: We don't know how much of the computer's answers to believe. Novice computer users solve this problem by implicitly trusting in the computer as an infallible authority; they tend to believe that all digits of a printed answer are significant. Disillusioned computer users have just the opposite approach; they are constantly afraid that their answers are almost meaningless. Many serious mathematicians have attempted to analyze a sequence of floating point operations rigorously, but have found the task so formidable that they have tried to be content with plausibility arguments instead.

A thorough examination of error analysis techniques is beyond the scope of this book, but in the present section we shall study some of the low-level characteristics of floating point arithmetic errors. Our goal is to discover how to perform floating point arithmetic in such a way that reasonable analyses of error propagation are facilitated as much as possible.

A rough (but reasonably useful) way to express the behavior of floating point arithmetic can be based on the concept of "significant figures" or *relative error*. If we are representing an exact real number $x$ inside a computer by using the approximation $\hat{x} = x(1 + \epsilon)$, the quantity $\epsilon = (\hat{x} - x)/x$ is called the relative error of approximation. Roughly speaking, the operations of floating point multiplication and division do not magnify the relative error by very much; but floating point subtraction of nearly equal quantities (and floating point addition, $u \oplus v$, where $u$ is nearly equal to $-v$) can very greatly increase the relative error. So we have a general rule of thumb, that a substantial loss of accuracy is expected from such additions and subtractions, but not from multiplications and divisions. On the other hand, the situation is somewhat paradoxical and needs to be understood properly, since the "bad" additions and subtractions are always performed with perfect accuracy! (See exercise 25.)

One of the consequences of the possible unreliability of floating point addition is that the associative law breaks down:

$$(u \oplus v) \oplus w \ne u \oplus (v \oplus w), \qquad \text{for many } u, v, w. \tag{1}$$

For example,

$$\begin{aligned}
(11111113. \oplus -11111111.) \oplus 7.5111111 &= 2.0000000 \oplus 7.5111111 = 9.5111111; \\
11111113. \oplus (-11111111. \oplus 7.5111111) &= 11111113. \oplus -11111103. = 10.000000.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 230 | PDF Page 242] -->

(All examples in this section are given in eight-digit floating decimal arithmetic, with exponents indicated by an explicit decimal point. Recall that, as in Section 4.2.1, the symbols $\oplus$, $\ominus$, $\otimes$, $\oslash$ are used to stand for floating point operations that correspond to the exact operations $+$, $-$, $\times$, $/$.)

In view of the failure of the associative law, the comment of Mrs. La Touche that appears at the beginning of this chapter makes a good deal of sense with respect to floating point arithmetic. Mathematical notations like "$a_1 + a_2 + a_3$" or "$\sum_{k=1}^n a_k$" are inherently based upon the assumption of associativity, so a programmer must be especially careful not to assume implicitly that the associative law is valid.

### A. An axiomatic approach.

Although the associative law is not valid, the commutative law

$$u \oplus v = v \oplus u \tag{2}$$

does hold, and this law can be a valuable conceptual asset in programming and in the analysis of programs. Equation (2) suggests that we should look for additional examples of important laws that *are* satisfied by $\oplus$, $\ominus$, $\otimes$, and $\oslash$; it is not unreasonable to say that *floating point routines should be designed to preserve as many of the ordinary mathematical laws as possible.* If more axioms are valid, it becomes easier to write good programs, and programs also become more portable from machine to machine.

Let us therefore consider some of the other basic laws that are valid for normalized floating point operations as described in the previous section. First we have

$$\begin{align}
u \ominus v &= u \oplus -v; \tag{3} \\
-(u \oplus v) &= -u \oplus -v; \tag{4} \\
u \oplus v &= 0 \qquad \text{if and only if} \qquad v = -u; \tag{5} \\
u \oplus 0 &= u. \tag{6}
\end{align}$$

From these laws we can derive further identities; for example (exercise 1),

$$u \ominus v = -(v \ominus u). \tag{7}$$

Identities (2) to (6) are easily deduced from the algorithms in Section 4.2.1. The following rule is slightly less obvious:

$$\text{if} \qquad u \le v \qquad \text{then} \qquad u \oplus w \le v \oplus w. \tag{8}$$

Instead of attempting to prove this rule by analyzing Algorithm 4.2.1A, let us go back to the basic principle by which that algorithm was designed. (Algorithmic proofs aren't always easier than mathematical ones.) Our idea was that the floating point operations should satisfy

$$\begin{aligned}
u \oplus v &= \operatorname{round}(u + v), &\qquad u \ominus v &= \operatorname{round}(u - v), \\
u \otimes v &= \operatorname{round}(u \times v), &\qquad u \oslash v &= \operatorname{round}(u / v),
\end{aligned} \tag{9}$$

<!-- [Vol. 2 | Book Page 231 | PDF Page 243] -->

where $\operatorname{round}(x)$ denotes the best floating point approximation to $x$ as defined in Algorithm 4.2.1N. We have

$$\begin{align}
\operatorname{round}(-x) &= -\operatorname{round}(x), \tag{10} \\
x \le y \qquad &\text{implies} \qquad \operatorname{round}(x) \le \operatorname{round}(y), \tag{11}
\end{align}$$

and these fundamental relations yield properties (2) through (8) immediately. We can also write down several more identities:

$$\begin{gathered}
u \otimes v = v \otimes u, \qquad (-u) \otimes v = -(u \otimes v), \qquad 1 \otimes v = v; \\
u \otimes v = 0 \qquad \text{if and only if} \qquad u = 0 \text{ or } v = 0; \\
(-u) \oslash v = u \oslash (-v) = -(u \oslash v); \\
0 \oslash v = 0, \qquad u \oslash 1 = u, \qquad u \oslash u = 1.
\end{gathered}$$

If $u \le v$ and $w > 0$, then $u \otimes w \le v \otimes w$ and $u \oslash w \le v \oslash w$; also $w \oslash u \ge w \oslash v$ when $v \ge u > 0$. If $u \oplus v = u + v$, then $(u \oplus v) \ominus v = u$; and if $u \otimes v = u \times v \ne 0$, then $(u \otimes v) \oslash v = u$. We see that a good deal of regularity is present in spite of the inexactness of the floating point operations, when things have been defined properly.

Several familiar rules of algebra are still, of course, conspicuously absent from the collection of identities above. The associative law for floating point multiplication is not strictly true, as shown in exercise 3, and the distributive law between $\otimes$ and $\oplus$ can fail rather badly: Let $u = 20000.000$, $v = -6.0000000$, and $w = 6.0000003$; then

$$\begin{aligned}
(u \otimes v) \oplus (u \otimes w) &= -120000.00 \oplus 120000.01 = .010000000 \\
u \otimes (v \oplus w) &= 20000.000 \otimes .00000030000000 = .0060000000
\end{aligned}$$

so

$$u \otimes (v \oplus w) \ne (u \otimes v) \oplus (u \otimes w). \tag{12}$$

On the other hand we do have $b \otimes (v \oplus w) = (b \otimes v) \oplus (b \otimes w)$, when $b$ is the floating point radix, since

$$\operatorname{round}(bx) = b\operatorname{round}(x). \tag{13}$$

(Strictly speaking, the identities and inequalities we are considering in this section implicitly assume that exponent underflow and overflow do not occur. The function $\operatorname{round}(x)$ is undefined when $\lvert x \rvert$ is too small or too large, and equations such as (13) hold only when both sides are defined.)

The failure of Cauchy's fundamental inequality

$$(x_1^2 + \dots + x_n^2)(y_1^2 + \dots + y_n^2) \ge (x_1 y_1 + \dots + x_n y_n)^2$$

is another important example of the breakdown of traditional algebra in the presence of floating point arithmetic. Exercise 7 shows that Cauchy's inequality can fail even in the simple case $n = 2$, $x_1 = x_2 = 1$. Novice programmers who

<!-- [Vol. 2 | Book Page 232 | PDF Page 244] -->

calculate the standard deviation of some observations by using the textbook formula

$$\sigma = \sqrt{\biggl( n \sum_{1 \le k \le n} x_k^2 - \biggl(\sum_{1 \le k \le n} x_k\biggr)^2 \biggr) \bigg/ n(n - 1)} \tag{14}$$

often find themselves taking the square root of a negative number! A much better way to calculate means and standard deviations with floating point arithmetic is to use the recurrence formulas

$$\begin{align}
M_1 &= x_1, &\qquad M_k &= M_{k-1} \oplus (x_k \ominus M_{k-1}) \oslash k, \tag{15} \\
S_1 &= 0, &\qquad S_k &= S_{k-1} \oplus (x_k \ominus M_{k-1}) \otimes (x_k \ominus M_k), \tag{16}
\end{align}$$

for $2 \le k \le n$, where $\sigma = \sqrt{S_n / (n - 1)}$. [See B. P. Welford, *Technometrics* **4** (1962), 419–420.] With this method $S_n$ can never be negative, and we avoid other serious problems encountered by the naïve method of accumulating sums, as shown in exercise 16. (See exercise 19 for a summation technique that provides an even better guarantee on the accuracy.)

Although algebraic laws do not always hold exactly, we can often show that they aren't too far off base. When $b^{e-1} \le x < b^e$ we have $\operatorname{round}(x) = x + \rho(x)$, where $\lvert \rho(x) \rvert \le \frac{1}{2}b^{e-p}$; hence

$$\operatorname{round}(x) = x\bigl(1 + \delta(x)\bigr), \tag{17}$$

where the relative error is bounded independently of $x$:

$$\lvert \delta(x) \rvert = \frac{\lvert \rho(x) \rvert}{\lvert x \rvert} \le \frac{\lvert \rho(x) \rvert}{b^{e-1} + \lvert \rho(x) \rvert} \le \frac{\frac{1}{2}b^{e-p}}{b^{e-1} + \frac{1}{2}b^{e-p}} < \tfrac{1}{2}b^{1-p}. \tag{18}$$

We can use this inequality to estimate the relative error of normalized floating point calculations in a simple way, since $u \oplus v = (u + v)(1 + \delta(u + v))$, etc.

As an example of typical error-estimation procedures, let us consider the associative law for multiplication. Exercise 3 shows that $(u \otimes v) \otimes w$ is not in general equal to $u \otimes (v \otimes w)$; but the situation in this case is much better than it was with respect to the associative law of addition (1) and the distributive law (12). In fact, we have

$$\begin{aligned}
(u \otimes v) \otimes w &= \bigl((uv)(1 + \delta_1)\bigr) \otimes w = uvw(1 + \delta_1)(1 + \delta_2), \\
u \otimes (v \otimes w) &= u \otimes \bigl((vw)(1 + \delta_3)\bigr) = uvw(1 + \delta_3)(1 + \delta_4),
\end{aligned}$$

for some $\delta_1, \delta_2, \delta_3, \delta_4$, provided that no exponent underflow or overflow occurs, where $\lvert \delta_j \rvert < \frac{1}{2}b^{1-p}$ for each $j$. Hence

$$\frac{(u \otimes v) \otimes w}{u \otimes (v \otimes w)} = \frac{(1 + \delta_1)(1 + \delta_2)}{(1 + \delta_3)(1 + \delta_4)} = 1 + \delta,$$

where

$$\lvert \delta \rvert < 2b^{1-p} / \bigl(1 - \tfrac{1}{2}b^{1-p}\bigr)^2. \tag{19}$$

The number $b^{1-p}$ occurs so often in such analyses, it has been given a special name, one *ulp*, meaning one unit in the last place of the fraction part. Floating

<!-- [Vol. 2 | Book Page 233 | PDF Page 245] -->

point operations are correct to within half an ulp, and the calculation of $uvw$ by two floating point multiplications will be correct within about one ulp (ignoring second-order terms). Hence the associative law for multiplication holds to within about two ulps of relative error.

We have shown that $(u \otimes v) \otimes w$ is approximately equal to $u \otimes (v \otimes w)$, except when exponent overflow or underflow is a problem. It is worthwhile to study this intuitive idea of approximate equality in more detail; can we make such a statement more precise in a reasonable way?

Programmers who use floating point arithmetic almost never want to test if two computed values are exactly equal to each other (or at least they hardly ever should try to do so), because this is an extremely improbable occurrence. For example, if a recurrence relation

$$x_{n+1} = f(x_n)$$

is being used, where the theory in some textbook says that $x_n$ approaches a limit as $n \to \infty$, it is usually a mistake to wait until $x_{n+1} = x_n$ for some $n$, since the sequence $x_n$ might be periodic with a longer period due to the rounding of intermediate results. The proper procedure is to wait until $\lvert x_{n+1} - x_n \rvert < \delta$, for some suitably chosen number $\delta$; but since we don't necessarily know the order of magnitude of $x_n$ in advance, it is even better to wait until

$$\lvert x_{n+1} - x_n \rvert \le \epsilon\lvert x_n \rvert; \tag{20}$$

now $\epsilon$ is a number that is much easier to select. Relation (20) is another way of saying that $x_{n+1}$ and $x_n$ are approximately equal; and our discussion indicates that a relation of "approximately equal" would be more useful than the traditional relation of equality, when floating point computations are involved, if we could only define a suitable approximation relation.

In other words, the fact that strict equality of floating point values is of little importance implies that we ought to have a new operation, *floating point comparison*, which is intended to help assess the relative values of two floating point quantities. The following definitions seem to be appropriate for base $b$, excess $q$, floating point numbers $u = (e_u, f_u)$ and $v = (e_v, f_v)$:

$$\begin{align}
u &\prec v \quad (\epsilon) \qquad \text{if and only if} \qquad v - u > \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{21} \\
u &\sim v \quad (\epsilon) \qquad \text{if and only if} \qquad \lvert v - u \rvert \le \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{22} \\
u &\succ v \quad (\epsilon) \qquad \text{if and only if} \qquad u - v > \epsilon \max(b^{e_u - q}, b^{e_v - q}); \tag{23} \\
u &\approx v \quad (\epsilon) \qquad \text{if and only if} \qquad \lvert v - u \rvert \le \epsilon \min(b^{e_u - q}, b^{e_v - q}). \tag{24}
\end{align}$$

These definitions apply to unnormalized values as well as to normalized ones. Notice that exactly one of the conditions $u \prec v$ (definitely less than), $u \sim v$ (approximately equal to), or $u \succ v$ (definitely greater than) must always hold for any given pair of values $u$ and $v$. The relation $u \approx v$ is somewhat stronger than $u \sim v$, and it might be read "$u$ is essentially equal to $v$." All of the relations are specified in terms of a positive real number $\epsilon$ that measures the degree of approximation being considered.

<!-- [Vol. 2 | Book Page 234 | PDF Page 246] -->

One way to view the definitions above is to associate a "neighborhood" set $N(u) = \{x \mid \lvert x - u \rvert \le \epsilon b^{e_u - q}\}$ with each floating point number $u$; thus, $N(u)$ represents a set of values near $u$ based on the exponent of $u$'s floating point representation. In these terms, we have $u \prec v$ if and only if $N(u) < v$ and $u < N(v)$; $u \sim v$ if and only if $u \in N(v)$ or $v \in N(u)$; $u \succ v$ if and only if $u > N(v)$ and $N(u) > v$; $u \approx v$ if and only if $u \in N(v)$ and $v \in N(u)$. (Here we are assuming that the parameter $\epsilon$, which measures the degree of approximation, is a constant; a more complete notation would indicate the dependence of $N(u)$ upon $\epsilon$.)

Here are some simple consequences of definitions (21)–(24):

$$\begin{align}
\text{if} \qquad u \prec v \quad (\epsilon) \qquad &\text{then} \qquad v \succ u \quad (\epsilon); \tag{25} \\
\text{if} \qquad u \approx v \quad (\epsilon) \qquad &\text{then} \qquad u \sim v \quad (\epsilon); \tag{26} \\
u &\approx u \quad (\epsilon); \tag{27} \\
\text{if} \qquad u \prec v \quad (\epsilon) \qquad &\text{then} \qquad u < v; \tag{28} \\
\text{if} \qquad u \prec v \quad (\epsilon_1) \quad \text{and} \quad \epsilon_1 \ge \epsilon_2 \qquad &\text{then} \qquad u \prec v \quad (\epsilon_2); \tag{29} \\
\text{if} \qquad u \sim v \quad (\epsilon_1) \quad \text{and} \quad \epsilon_1 \le \epsilon_2 \qquad &\text{then} \qquad u \sim v \quad (\epsilon_2); \tag{30} \\
\text{if} \qquad u \approx v \quad (\epsilon_1) \quad \text{and} \quad \epsilon_1 \le \epsilon_2 \qquad &\text{then} \qquad u \approx v \quad (\epsilon_2); \tag{31} \\
\text{if} \qquad u \prec v \quad (\epsilon_1) \quad \text{and} \quad v \prec w \quad (\epsilon_2) \qquad &\text{then} \qquad u \prec w \quad \bigl(\min(\epsilon_1, \epsilon_2)\bigr); \tag{32} \\
\text{if} \qquad u \approx v \quad (\epsilon_1) \quad \text{and} \quad v \approx w \quad (\epsilon_2) \qquad &\text{then} \qquad u \sim w \quad (\epsilon_1 + \epsilon_2). \tag{33}
\end{align}$$

Moreover, we can prove without difficulty that

$$\begin{align}
\lvert u - v \rvert &\le \epsilon \lvert u \rvert \quad \text{and} \quad \lvert u - v \rvert \le \epsilon \lvert v \rvert \qquad \text{implies} \qquad u \approx v \quad (\epsilon); \tag{34} \\
\lvert u - v \rvert &\le \epsilon \lvert u \rvert \quad \text{or} \quad \lvert u - v \rvert \le \epsilon \lvert v \rvert \qquad \text{implies} \qquad u \sim v \quad (\epsilon); \tag{35}
\end{align}$$

and conversely, for *normalized* floating point numbers $u$ and $v$, when $\epsilon < 1$,

$$\begin{align}
u \approx v \quad (\epsilon) \qquad &\text{implies} \qquad \lvert u - v \rvert \le b\epsilon \lvert u \rvert \quad \text{and} \quad \lvert u - v \rvert \le b\epsilon \lvert v \rvert; \tag{36} \\
u \sim v \quad (\epsilon) \qquad &\text{implies} \qquad \lvert u - v \rvert \le b\epsilon \lvert u \rvert \quad \text{or} \quad \lvert u - v \rvert \le b\epsilon \lvert v \rvert. \tag{37}
\end{align}$$

Let $\epsilon_0 = b^{1-p}$ be one ulp. The derivation of (17) establishes the inequality $\lvert x - \operatorname{round}(x) \rvert = \lvert \rho(x) \rvert < \frac{1}{2}\epsilon_0 \min(\lvert x \rvert, \lvert \operatorname{round}(x) \rvert)$, hence

$$x \approx \operatorname{round}(x) \quad (\tfrac{1}{2}\epsilon_0); \tag{38}$$

it follows that $u \oplus v \approx u + v \quad (\tfrac{1}{2}\epsilon_0)$, etc. The approximate associative law for multiplication derived above can be recast as follows: We have

$$\bigl\lvert (u \otimes v) \otimes w - u \otimes (v \otimes w) \bigr\rvert < \frac{2\epsilon_0}{(1 - \frac{1}{2}\epsilon_0)^2} \bigl\lvert u \otimes (v \otimes w) \bigr\rvert$$

by (19), and the same inequality is valid with $(u \otimes v) \otimes w$ and $u \otimes (v \otimes w)$ interchanged. Hence by (34),

$$(u \otimes v) \otimes w \approx u \otimes (v \otimes w) \quad (\epsilon) \tag{39}$$

whenever $\epsilon \ge 2\epsilon_0 / (1 - \frac{1}{2}\epsilon_0)^2$. For example, if $b = 10$ and $p = 8$ we may take $\epsilon = 0.00000021$.

<!-- [Vol. 2 | Book Page 235 | PDF Page 247] -->

The relations $\prec$, $\sim$, $\succ$, and $\approx$ are useful within numerical algorithms, and it is therefore a good idea to provide routines for comparing floating point numbers as well as for doing arithmetic on them.

Let us now shift our attention back to the question of finding *exact* relations that are satisfied by the floating point operations. It is interesting to note that floating point addition and subtraction are not completely intractable from an axiomatic standpoint, since they do satisfy the nontrivial identities stated in the following theorems.

**Theorem A.** *Let $u$ and $v$ be normalized floating point numbers. Then*

$$\bigl((u \oplus v) \ominus u\bigr) + \Bigl((u \oplus v) \ominus \bigl((u \oplus v) \ominus u\bigr)\Bigr) = u \oplus v, \tag{40}$$

*provided that no exponent overflow or underflow occurs.*

This rather cumbersome-looking identity can be rewritten in a simpler manner: Let

$$\begin{aligned}
u' &= (u \oplus v) \ominus v, &\qquad v' &= (u \oplus v) \ominus u; \\
u'' &= (u \oplus v) \ominus v', &\qquad v'' &= (u \oplus v) \ominus u'.
\end{aligned} \tag{41}$$

Intuitively, $u'$ and $u''$ should be approximations to $u$, and $v'$ and $v''$ should be approximations to $v$. Theorem A tells us that

$$u \oplus v = u' + v'' = u'' + v'. \tag{42}$$

This is a stronger statement than the identity

$$u \oplus v = u' \oplus v'' = u'' \oplus v', \tag{43}$$

which follows by rounding (42).

*Proof.* Let us say that $t$ is a *tail* of $x$ modulo $b^e$ if

$$t \equiv x \pmod{b^e}, \qquad \lvert t \rvert \le \tfrac{1}{2}b^e; \tag{44}$$

thus, $x - \operatorname{round}(x)$ is always a tail of $x$. The proof of Theorem A rests largely on the following simple fact proved in exercise 11:

**Lemma T.** *If $t$ is a tail of the floating point number $x$, then $x \ominus t = x - t$.* $\blacksquare$

Let $w = u \oplus v$. Theorem A holds trivially when $w = 0$. By multiplying all variables by a suitable power of $b$, we may assume without loss of generality that $e_w = p$. Then $u + v = w + r$, where $r$ is a tail of $u + v$ modulo $1$. Furthermore $u' = \operatorname{round}(w - v) = \operatorname{round}(u - r) = u - r - t$, where $t$ is a tail of $u - r$ modulo $b^e$ and $e = e_{u'} - p$.

If $e \le 0$, then $t \equiv u - r \equiv -v \pmod{b^e}$, hence $t$ is a tail of $-v$ and $v'' = \operatorname{round}(w - u') = \operatorname{round}(v + t) = v + t$; this proves (40). If $e > 0$, then $\lvert u - r \rvert \ge b^p - \frac{1}{2}$; and since $\lvert r \rvert \le \frac{1}{2}$, we have $\lvert u \rvert \ge b^p - 1$. It follows that $u$ is an integer, so $r$ is a tail of $v$ modulo $1$. If $u' = u$, then $t = -r$ is a tail of $-v$. Otherwise the relation $\operatorname{round}(u - r) \ne u$ implies that $\lvert u \rvert = b^p - 1$, $\lvert r \rvert = \frac{1}{2}$, $\lvert u' \rvert = b^p$, $t = r$; again $t$ is a tail of $-v$. $\blacksquare$

<!-- [Vol. 2 | Book Page 236 | PDF Page 248] -->

Theorem A exhibits a regularity property of floating point addition, but it doesn't seem to be an especially useful result. The following identity is more significant:

**Theorem B.** *Under the hypotheses of Theorem A and* (41),

$$u + v = (u \oplus v) + \bigl((u \ominus u') \oplus (v \ominus v'')\bigr). \tag{45}$$

*Proof.* In fact, we can show that $u \ominus u' = u - u'$, $v \ominus v'' = v - v''$, and $(u - u') \oplus (v - v'') = (u - u') + (v - v'')$, hence (45) will follow from Theorem A. Using the notation of the preceding proof, these relations are respectively equivalent to

$$\operatorname{round}(t + r) = t + r, \qquad \operatorname{round}(t) = t, \qquad \operatorname{round}(r) = r. \tag{46}$$

Exercise 12 establishes the theorem in the special case $\lvert e_u - e_v \rvert \ge p$. Otherwise $u + v$ has at most $2p$ significant digits and it is easy to see that $\operatorname{round}(r) = r$. If now $e > 0$, the proof of Theorem A shows that $t = -r$ or $t = r = \pm\frac{1}{2}$. If $e \le 0$ we have $t + r \equiv u$ and $t \equiv -v \pmod{b^e}$; this is enough to prove that $t + r$ and $t$ round to themselves, provided that $e_u \ge e$ and $e_v \ge e$. But either $e_u < 0$ or $e_v < 0$ would contradict our hypothesis that $\lvert e_u - e_v \rvert < p$, since $e_w = p$. $\blacksquare$

Theorem B gives *an explicit formula for the difference* between $u + v$ and $u \oplus v$, in terms of quantities that can be calculated directly using five operations of floating point arithmetic. If the radix $b$ is 2 or 3, we can improve on this result, obtaining the exact value of the correction term with only two floating point operations and one (fixed point) comparison of absolute values:

**Theorem C.** *If $b \le 3$ and $\lvert u \rvert \ge \lvert v \rvert$, then*

$$u + v = (u \oplus v) + \bigl(u \ominus (u \oplus v)\bigr) \oplus v. \tag{47}$$

*Proof.* Following the conventions of preceding proofs again, we wish to show that $v \ominus v' = r$. It suffices to show that $v' = w - u$, because (46) will then yield $v \ominus v' = \operatorname{round}(v - v') = \operatorname{round}(u + v - w) = \operatorname{round}(r) = r$.

We shall in fact prove (47) whenever $b \le 3$ and $e_u \ge e_v$. If $e_u \ge p$, then $r$ is a tail of $v$ modulo $1$, hence $v' = w \ominus u = v \ominus r = v - r = w - u$ as desired. If $e_u < p$, then we must have $e_u = p - 1$, and $w - u$ is a multiple of $b^{-1}$; it will therefore round to itself if its magnitude is less than $b^{p-1} + b^{-1}$. Since $b \le 3$, we have indeed $\lvert w - u \rvert \le \lvert w - u - v \rvert + \lvert v \rvert \le \frac{1}{2} + (b^{p-1} - b^{-1}) < b^{p-1} + b^{-1}$. This completes the proof. $\blacksquare$

The proofs of Theorems A, B, and C do not rely on the precise definitions of $\operatorname{round}(x)$ in the ambiguous cases when $x$ is exactly midway between consecutive floating point numbers; any way of resolving the ambiguity will suffice for the validity of everything we have proved so far.

No rounding rule can be best for every application. For example, we generally want a special rule when computing our income tax. But for most numerical calculations the best policy appears to be the rounding scheme specified in Algorithm 4.2.1N, which insists that the least significant digit should always

<!-- [Vol. 2 | Book Page 237 | PDF Page 249] -->

be made even (or always odd) when an ambiguous value is rounded. This is not a trivial technicality, of interest only to nit-pickers; it is an important practical consideration, since the ambiguous case arises surprisingly often and a biased rounding rule produces significantly poor results. For example, consider decimal arithmetic and assume that remainders of 5 are always rounded upwards. Then if $u = 1.0000000$ and $v = 0.55555555$ we have $u \oplus v = 1.5555556$; and if we floating-subtract $v$ from this result we get $u' = 1.0000001$. Adding and subtracting $v$ from $u'$ gives $1.0000002$, and the next time we get $1.0000003$, etc.; the result keeps growing although we are adding and subtracting the same value.

This phenomenon, called *drift*, will not occur when we use a stable rounding rule based on the parity of the least significant digit. More precisely:

**Theorem D.** $\Bigl(\bigl((u \oplus v) \ominus v\bigr) \oplus v\Bigr) \ominus v = (u \oplus v) \ominus v$.

For example, if $u = 1.2345679$ and $v = -0.23456785$, we find

$$\begin{aligned}
u \oplus v &= 1.0000000, &\qquad (u \oplus v) \ominus v &= 1.2345678, \\
\bigl((u \oplus v) \ominus v\bigr) \oplus v &= 0.99999995, &\qquad \Bigl(\bigl((u \oplus v) \ominus v\bigr) \oplus v\Bigr) \ominus v &= 1.2345678.
\end{aligned}$$

The proof for general $u$ and $v$ seems to require a case analysis even more detailed than that in the theorems above; see the references below. $\blacksquare$

Theorem D is valid both for "round to even" and "round to odd"; how should we choose between these possibilities? When the radix $b$ is odd, ambiguous cases never arise except during floating point division, and the rounding in such cases is comparatively unimportant. For *even* radices, there is reason to prefer the following rule: "Round to even when $b/2$ is odd, round to odd when $b/2$ is even." The least significant digit of a floating point fraction occurs frequently as a remainder to be rounded off in subsequent calculations, and this rule avoids generating the digit $b/2$ in the least significant position whenever possible; its effect is to provide some memory of an ambiguous rounding so that subsequent rounding will tend to be unambiguous. For example, if we were to round to odd in the decimal system, repeated rounding of the number 2.44445 to one less place each time leads to the sequence 2.4445, 2.445, 2.45, 2.5, 3; if we round to even, such situations do not occur, although repeated rounding of a number like 2.5454 will lead to almost as much error. [See Roy A. Keir, *Inf. Proc. Letters* **3** (1975), 188–189.] Some people prefer rounding to even in all cases, so that the least significant digit will tend to be 0 more often. Exercise 23 demonstrates this advantage of round-to-even. Neither alternative conclusively dominates the other; fortunately the base is usually $b = 2$ or $b = 10$, when everyone agrees that round-to-even is best.

A reader who has checked some of the details of the proofs above will realize the immense simplification that has been afforded by the simple rule $u \oplus v = \operatorname{round}(u + v)$. If our floating point addition routine would fail to give this result even in a few rare cases, the proofs would become enormously more complicated and perhaps they would even break down completely.

Theorem B fails if truncation arithmetic is used in place of rounding, that is, if we let $u \oplus v = \operatorname{trunc}(u + v)$ and $u \ominus v = \operatorname{trunc}(u - v)$, where $\operatorname{trunc}(x)$ for a

<!-- [Vol. 2 | Book Page 238 | PDF Page 250] -->

positive real $x$ is the largest floating point number $\le x$. An exception to Theorem B would then occur for cases such as $(20, +.10000001) \oplus (10, -.10000001) = (20, +.10000000)$, when the difference between $u + v$ and $u \oplus v$ cannot be expressed exactly as a floating point number; and also for cases such as $12345678 \oplus .012345678$, when it can be.

Many people feel that, since floating point arithmetic is inexact by nature, there is no harm in making it just a little bit less exact in certain rather rare cases, if it is convenient to do so. This policy saves a few cents in the design of computer hardware, or a small percentage of the average running time of a subroutine. But our discussion shows that such a policy is mistaken. We could save about five percent of the running time of the $\mathtt{FADD}$ subroutine, Program 4.2.1A, and about 25 percent of its space, if we took the liberty of rounding incorrectly in a few cases, but we are much better off leaving it as it is. The reason is not to glorify "bit chasing"; a more fundamental issue is at stake here: *Numerical subroutines should deliver results that satisfy simple, useful mathematical laws whenever possible.* The crucial formula $u \oplus v = \operatorname{round}(u + v)$ is a regularity property that makes a great deal of difference between whether mathematical analysis of computational algorithms is worth doing or worth avoiding. Without any underlying symmetry properties, the job of proving interesting results becomes extremely unpleasant. *The enjoyment of one's tools is an essential ingredient of successful work.*

### B. Unnormalized floating point arithmetic.

The policy of normalizing all floating point numbers may be construed in two ways: We may look on it favorably by saying that it is an attempt to get the maximum possible accuracy obtainable with a given degree of precision, or we may consider it to be potentially dangerous since it tends to imply that the results are more accurate than they really are. When we normalize the result of $(1, +.31428571) \ominus (1, +.31415927)$ to $(-2, +.12644000)$, we are suppressing information about the possibly greater inaccuracy of the latter quantity. Such information would be retained if the answer were left as $(1, +.00012644)$.

The input data to a problem is frequently not known as precisely as the floating point representation allows. For example, the values of Avogadro's number and Planck's constant are not known to eight significant digits, and it might be more appropriate to denote them, respectively, by

$$(27, +.00060225) \qquad \text{and} \qquad (-23, +.00066256)$$

instead of by $(24, +.60225200)$ and $(-26, +.66256000)$. It would be nice if we could give our input data for each problem in an unnormalized form that expresses how much precision is assumed, and if the output would indicate just how much precision is known in the answer. Unfortunately, this is a terribly difficult problem, although the use of unnormalized arithmetic can help to give some indication. For example, we can say with a fair degree of certainty that the product of Avogadro's number by Planck's constant is $(1, +.00039903)$, and that their sum is $(27, +.00060225)$. (The purpose of this example is not to suggest that

<!-- [Vol. 2 | Book Page 239 | PDF Page 251] -->

any important physical significance should be attached to the sum and product of these fundamental constants; the point is that it is possible to preserve a little of the information about precision in the result of calculations with imprecise quantities, when the original operands are independent of each other.)

The rules for unnormalized arithmetic are simply this: Let $l_u$ be the number of leading zeros in the fraction part of $u = (e_u, f_u)$, so that $l_u$ is the largest integer $\le p$ with $\lvert f_u \rvert < b^{-l_u}$. Then addition and subtraction are performed just as in Algorithm 4.2.1A, except that all scaling to the left is suppressed. Multiplication and division are performed as in Algorithm 4.2.1M, except that the answer is scaled right or left so that precisely $\max(l_u, l_v)$ leading zeros appear. Essentially the same rules have been used in manual calculation for many years.

It follows that, for unnormalized computations,

$$\begin{align}
e_{u\oplus v},\, e_{u\ominus v} &= \max(e_u, e_v) + (0 \text{ or } 1) \tag{48} \\
e_{u\otimes v} &= e_u + e_v - q - \min(l_u, l_v) - (0 \text{ or } 1) \tag{49} \\
e_{u\oslash v} &= e_u - e_v + q - l_u + l_v + \max(l_u, l_v) + (0 \text{ or } 1). \tag{50}
\end{align}$$

When the result of a calculation is zero, an unnormalized zero (often called an "order of magnitude zero") is given as the answer; this indicates that the answer may not truly be zero, we just don't know any of its significant digits.

Error analysis takes a somewhat different form with unnormalized floating point arithmetic. Let us define

$$\delta_u = \tfrac{1}{2}b^{e_u - q - p} \qquad \text{if } u = (e_u, f_u). \tag{51}$$

This quantity depends on the representation of $u$, not just on the value $b^{e_u - q} f_u$. Our rounding rule tells us that

$$\begin{aligned}
\bigl\lvert u \oplus v - (u + v) \bigr\rvert &\le \delta_{u\oplus v}, &\qquad \bigl\lvert u \ominus v - (u - v) \bigr\rvert &\le \delta_{u\ominus v}, \\
\bigl\lvert u \otimes v - (u \times v) \bigr\rvert &\le \delta_{u\otimes v}, &\qquad \bigl\lvert u \oslash v - (u / v) \bigr\rvert &\le \delta_{u\oslash v}.
\end{aligned}$$

These inequalities apply to normalized as well as unnormalized arithmetic; the main difference between the two types of error analysis is the definition of the exponent of the result of each operation (Eqs. (48) to (50)).

We have remarked that the relations $\prec$, $\sim$, $\succ$, and $\approx$ defined earlier in this section are valid and meaningful for unnormalized numbers as well as for normalized numbers. As an example of the use of these relations, let us prove an approximate associative law for unnormalized addition, analogous to (39):

$$(u \oplus v) \oplus w \approx u \oplus (v \oplus w) \quad (\epsilon), \tag{52}$$

for suitable $\epsilon$. We have

$$\begin{aligned}
\bigl\lvert (u \oplus v) \oplus w - (u + v + w) \bigr\rvert &\le \Bigl\lvert (u \oplus v) \oplus w - \bigl((u \oplus v) + w\bigr) \Bigr\rvert + \bigl\lvert u \oplus v - (u + v) \bigr\rvert \\
&\le \delta_{(u\oplus v)\oplus w} + \delta_{u\oplus v} \\
&\le 2\delta_{(u\oplus v)\oplus w}.
\end{aligned}$$

A similar formula holds for $\lvert u \oplus (v \oplus w) - (u + v + w) \rvert$. Now since $e_{(u\oplus v)\oplus w} = \max(e_u, e_v, e_w) + (0, 1, \text{ or } 2)$, we have $\delta_{(u\oplus v)\oplus w} \le b^2 \delta_{u\oplus(v\oplus w)}$. Therefore we

<!-- [Vol. 2 | Book Page 240 | PDF Page 252] -->

find that (52) is valid when $\epsilon \ge b^{2-p} + b^{-p}$; unnormalized addition is not as erratic as normalized addition with respect to the associative law.

It should be emphasized that unnormalized arithmetic is by no means a panacea. There are examples where it indicates greater accuracy than is present (for example, addition of a great many small quantities of about the same magnitude, or evaluation of $x^n$ for large $n$); and there are many more examples when it indicates poor accuracy while normalized arithmetic actually does produce good results. There is an important reason why no straightforward one-operation-at-a-time method of error analysis can be completely satisfactory, namely the fact that operands are usually not independent of each other. This means that errors tend to cancel or reinforce each other in strange ways. For example, suppose that $x$ is approximately $1/2$, and suppose that we have an approximation $y = x + \delta$ with absolute error $\delta$. If we now wish to compute $x(1 - x)$, we can form $y(1 - y)$; if $x = \frac{1}{2} + \epsilon$ we find $y(1 - y) = x(1 - x) - 2\epsilon\delta - \delta^2$, so the absolute error has decreased substantially: It has been multiplied by a factor of $2\epsilon + \delta$. This is just one case where multiplication of imprecise quantities can lead to a quite accurate result when the operands are not independent of each other. A more obvious example is the computation of $x \ominus x$, which can be obtained with perfect accuracy regardless of how bad an approximation to $x$ we begin with.

The extra information that unnormalized arithmetic gives us can often be more important than the information it destroys during an extended calculation, but (as usual) we must use it with care. Examples of the proper use of unnormalized arithmetic are discussed by R. L. Ashenhurst and N. Metropolis in *Computers and Computing*, *AMM*, Slaught Memorial Papers **10** (February 1965), 47–59; by N. Metropolis in *Numer. Math.* **7** (1965), 104–112; and by R. L. Ashenhurst in *Error in Digital Computation* **2**, edited by L. B. Rall (New York: Wiley, 1965), 3–37. Appropriate methods for computing standard mathematical functions with both input and output in unnormalized form are given by R. L. Ashenhurst in *JACM* **11** (1964), 168–187. An extension of unnormalized arithmetic, which remembers that certain values are known to be *exact*, has been discussed by N. Metropolis in *IEEE Trans.* **C-22** (1973), 573–576.

### C. Interval arithmetic.

Another approach to the problem of error determination is the so-called interval or range arithmetic, in which rigorous upper and lower bounds on each number are maintained during the calculations. Thus, for example, if we know that $u_0 \le u \le u_1$ and $v_0 \le v \le v_1$, we represent this by the interval notation $u = [u_0 \mathinner{.\,.} u_1]$, $v = [v_0 \mathinner{.\,.} v_1]$. The sum $u \oplus v$ is $[u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle+$}} v_0 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle+$}} v_1]$, where $\mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle+$}}$ denotes "lower floating point addition," the greatest representable number less than or equal to the true sum, and $\mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle+$}}$ is defined similarly (see exercise 4.2.1–13). Furthermore $u \ominus v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle-$}} v_1 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle-$}} v_0]$; and if $u_0$ and $v_0$ are positive, we have $u \otimes v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle\times$}} v_0, u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle\times$}} v_1]$, $u \oslash v = [u_0 \mathbin{\triangledown\mkern-14.5mu\raise0.15ex\hbox{$\scriptstyle/$}} v_1 \mathinner{.\,.} u_1 \mathbin{\vartriangle\mkern-14.5mu\lower0.15ex\hbox{$\scriptstyle/$}} v_0]$. For example, we might represent Avogadro's number and Planck's constant as

$$\begin{aligned}
N &= \bigl[(24, +.60222400),\, (24, +.60228000)\bigr], \\
h &= \bigl[(-26, +.66252000),\, (-26, +.66261000)\bigr];
\end{aligned}$$

<!-- [Vol. 2 | Book Page 241 | PDF Page 253] -->

their sum and product would then turn out to be

$$\begin{aligned}
N \oplus h &= \bigl[(24, +.60222400) \mathinner{.\,.} (24, +.60228001)\bigr], \\
N \otimes h &= \bigl[(-2, +.39898544) \mathinner{.\,.} (-2, +.39907676)\bigr].
\end{aligned}$$

If we try to divide by $[v_0 \mathinner{.\,.} v_1]$ when $v_0 < 0 < v_1$, there is a possibility of division by zero. Since the philosophy underlying interval arithmetic is to provide rigorous error estimates, a divide-by-zero error should be signalled in this case. However, overflow and underflow need not be treated as fatal errors in interval arithmetic, if special conventions are introduced as discussed in exercise 24.

Interval arithmetic takes only about twice as long as ordinary arithmetic, and it provides truly reliable error estimates. Considering the difficulty of mathematical error analyses, this is indeed a small price to pay. Since the intermediate values in a calculation often depend on each other, as explained above, the final estimates obtained with interval arithmetic will tend to be pessimistic; and iterative numerical methods often have to be redesigned if we want to deal with intervals. However, the prospects for effective use of interval arithmetic look very good, so efforts should be made to increase its availability and to make it as user-friendly as possible.

### D. History and bibliography.

Jules Tannery's classic treatise on decimal calculations, *Leçons d'Arithmétique* (Paris: Colin, 1894), stated that positive numbers should be rounded upwards if the first discarded digit is 5 or more; since exactly half of the decimal digits are 5 or more, he felt that this rule would round upwards exactly half of the time, on the average, so it would produce compensating errors. The idea of "round to even" in the ambiguous cases seems to have been mentioned first by James B. Scarborough in the first edition of his pioneering book *Numerical Mathematical Analysis* (Baltimore: Johns Hopkins Press, 1930), 2; in the second (1950) edition he amplified his earlier remarks, stating that "It should be obvious to any thinking person that when a 5 is cut off, the preceding digit should be increased by 1 in only *half* the cases," and he recommended round-to-even in order to achieve this.

The first analysis of floating point arithmetic was given by F. L. Bauer and K. Samelson, *Zeitschrift für angewandte Math. und Physik* **4** (1953), 312–316. The next publication was not until over five years later: J. W. Carr III, *CACM* **2**, 5 (May 1959), 10–15. See also P. C. Fischer, *Proc. ACM Nat. Meeting* **13** (1958), Paper 39. The book *Rounding Errors in Algebraic Processes* (Englewood Cliffs: Prentice–Hall, 1963), by J. H. Wilkinson, shows how to apply error analysis of the individual arithmetic operations to the error analysis of large-scale problems; see also his treatise on *The Algebraic Eigenvalue Problem* (Oxford: Clarendon Press, 1965).

Additional early work on floating point accuracy is summarized in two important papers that can be especially recommended for further study: W. M. Kahan, *Proc. IFIP Congress* (1971), **2**, 1214–1239; R. P. Brent, *IEEE Trans.* **C-22** (1973), 601–607. Both papers include useful theory and demonstrate that it pays off in practice.

<!-- [Vol. 2 | Book Page 242 | PDF Page 254] -->

The relations $\prec$, $\sim$, $\succ$, $\approx$ introduced in this section are similar to ideas published by A. van Wijngaarden in *BIT* **6** (1966), 66–81. Theorems A and B above were inspired by some related work of Ole Møller, *BIT* **5** (1965), 37–50, 251–255; Theorem C is due to T. J. Dekker, *Numer. Math.* **18** (1971), 224–242. Extensions and refinements of all three theorems have been published by S. Linnainmaa, *BIT* **14** (1974), 167–202. W. M. Kahan introduced Theorem D in some unpublished notes; for a complete proof and further commentary, see J. F. Reiser and D. E. Knuth, *Inf. Proc. Letters* **3** (1975), 84–87, 164.

Unnormalized floating point arithmetic was recommended by F. L. Bauer and K. Samelson in the article cited above, and it was independently used by J. W. Carr III at the University of Michigan in 1953. Several years later, the MANIAC III computer was designed to include both kinds of arithmetic in its hardware; see R. L. Ashenhurst and N. Metropolis, *JACM* **6** (1959), 415–428, *IEEE Trans.* **EC-12** (1963), 896–901; R. L. Ashenhurst, *Proc. Spring Joint Computer Conf.* **21** (1962), 195–202. See also H. L. Gray and C. Harrison, Jr., *Proc. Eastern Joint Computer Conf.* **16** (1959), 244–248, and W. G. Wadey, *JACM* **7** (1960), 129–139, for further early discussions of unnormalized arithmetic.

For early developments in interval arithmetic, and some modifications, see A. Gibb, *CACM* **4** (1961), 319–320; B. A. Chartres, *JACM* **13** (1966), 386–403; and the book *Interval Analysis* by Ramon E. Moore (Prentice–Hall, 1966). The subsequent flourishing of this subject is described in Moore's later book, *Methods and Applications of Interval Analysis* (SIAM, 1979).

An extension of the Pascal language that allows variables to be of type "interval" was developed at the University of Karlsruhe in the early 1980s. For a description of this language, which also includes numerous other features for scientific computing, see *Pascal-SC* by Bohlender, Ullrich, Wolff von Gudenberg, and Rall (Academic Press, 1987).

The book *Grundlagen des numerischen Rechnens: Mathematische Begründung der Rechnerarithmetik* by Ulrich Kulisch (Mannheim: Bibl. Inst., 1976) is entirely devoted to the study of floating point arithmetic systems. See also Kulisch's article in *IEEE Trans.* **C-26** (1977), 610–621, and his more recent book written jointly with W. L. Miranker, entitled *Computer Arithmetic in Theory and Practice* (New York: Academic Press, 1981).

An excellent summary of more recent work on floating point error analysis appears in the book *Accuracy and Stability of Numerical Algorithms* by N. J. Higham (Philadelphia: SIAM, 1996).

## EXERCISES

*Note:* Normalized floating point arithmetic is assumed unless the contrary is specified.

**1.** [*M18*] Prove that identity (7) is a consequence of (2) through (6).

**2.** [*M20*] Use identities (2) through (8) to prove that $(u \oplus x) \oplus (v \oplus y) \ge u \oplus v$ whenever $x \ge 0$ and $y \ge 0$.

**3.** [*M20*] Find eight-digit floating decimal numbers $u$, $v$, and $w$ such that

$$u \otimes (v \otimes w) \ne (u \otimes v) \otimes w,$$

and such that no exponent overflow or underflow occurs during the computations.

<!-- [Vol. 2 | Book Page 243 | PDF Page 255] -->

**4.** [*10*] Is it possible to have floating point numbers $u$, $v$, and $w$ for which exponent overflow occurs during the calculation of $u \otimes (v \otimes w)$ but not during the calculation of $(u \otimes v) \otimes w$?

**5.** [*M20*] Is $u \oslash v = u \otimes (1 \oslash v)$ an identity, for all floating point numbers $u$ and $v \ne 0$ such that no exponent overflow or underflow occurs?

**6.** [*M22*] Are either of the following two identities valid for all floating point numbers $u$? (a) $0 \ominus (0 \ominus u) = u$; (b) $1 \oslash (1 \oslash u) = u$.

**7.** [*M21*] Let $u^{\text{②}}$ stand for $u \otimes u$. Find floating binary numbers $u$ and $v$ such that $(u \oplus v)^{\text{②}} > 2(u^{\text{②}} + v^{\text{②}})$.

► **8.** [*20*] Let $\epsilon = 0.0001$; which of the relations

$$u \prec v \quad (\epsilon), \qquad u \sim v \quad (\epsilon), \qquad u \succ v \quad (\epsilon), \qquad u \approx v \quad (\epsilon)$$

hold for the following pairs of base 10, excess 0, eight-digit floating point numbers?
- a) $u = (1, +.31415927)$, $v = (1, +.31416000)$;
- b) $u = (0, +.99997000)$, $v = (1, +.10000039)$;
- c) $u = (24, +.60225200)$, $v = (27, +.00060225)$;
- d) $u = (24, +.60225200)$, $v = (31, +.00000006)$;
- e) $u = (24, +.60225200)$, $v = (32, +.00000000)$.

**9.** [*M22*] Prove (33), and explain why the conclusion cannot be strengthened to the relation $u \approx w \quad (\epsilon_1 + \epsilon_2)$.

► **10.** [*M25*] (W. M. Kahan.) A certain computer performs floating point arithmetic without proper rounding, and, in fact, its floating point multiplication routine ignores all but the first $p$ most significant digits of the $2p$-digit product $f_u f_v$. (Thus when $f_u f_v < 1/b$, the least-significant digit of $u \otimes v$ always comes out to be zero, due to subsequent normalization.) Show that this causes the monotonicity of multiplication to fail; in other words, exhibit positive normalized floating point numbers $u$, $v$, and $w$ such that $u < v$ but $u \otimes w > v \otimes w$ on this machine.

**11.** [*M20*] Prove Lemma T.

**12.** [*M24*] Carry out the proof of Theorem B and (46) when $\lvert e_u - e_v \rvert \ge p$.

► **13.** [*M25*] Some programming languages (and even some computers) make use of floating point arithmetic only, with no provision for exact calculations with integers. If operations on integers are desired, we can, of course, represent an integer as a floating point number; and when the floating point operations satisfy the basic definitions in (9), we know that all floating point operations will be exact, provided that the operands and the answer can each be represented exactly with $p$ significant digits. Therefore—so long as we know that the numbers aren't too large—we can add, subtract, or multiply integers with no inaccuracy due to rounding errors.

But suppose that a programmer wants to determine if $m$ is an exact multiple of $n$, when $m$ and $n \ne 0$ are integers. Suppose further that a subroutine is available to calculate the quantity $\operatorname{round}(u \bmod 1) = u \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1$ for any given floating point number $u$, as in exercise 4.2.1–15. One good way to determine whether or not $m$ is a multiple of $n$ might be to test whether or not $(m \oslash n) \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1 = 0$, using the assumed subroutine; but perhaps rounding errors in the floating point calculations will invalidate this test in certain cases.

Find suitable conditions on the range of integer values $n \ne 0$ and $m$, such that $m$ is a multiple of $n$ if and only if $(m \oslash n) \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1 = 0$. In other words, show that if $m$ and $n$ are not too large, this test is valid.

<!-- [Vol. 2 | Book Page 244 | PDF Page 256] -->

**14.** [*M27*] Find a suitable $\epsilon$ such that $(u \otimes v) \otimes w \approx u \otimes (v \otimes w) \quad (\epsilon)$, when *unnormalized* multiplication is being used. (This generalizes (39), since unnormalized multiplication is exactly the same as normalized multiplication when the input operands $u$, $v$, and $w$ are normalized.)

► **15.** [*M24*] (H. Björk.) Does the computed midpoint of an interval always lie between the endpoints? (In other words, does $u \le v$ imply that $u \le (u \oplus v) \oslash 2 \le v$?)

**16.** [*M28*] (a) What is $\bigl(\dots((x_1 \oplus x_2) \oplus x_3) \oplus \dots \oplus x_n\bigr)$ when $n = 10^6$ and $x_k = 1.1111111$ for all $k$, using eight-digit floating decimal arithmetic? (b) What happens when Eq. (14) is used to calculate the standard deviation of these particular values $x_k$? What happens when Eqs. (15) and (16) are used instead? (c) Prove that $S_k \ge 0$ in (16), for all choices of $x_1, \dots, x_k$.

**17.** [*28*] Write a $\mathtt{MIX}$ subroutine, $\mathtt{FCMP}$, that compares the floating point number $u$ in location $\mathtt{ACC}$ with the floating point number $v$ in register A, setting the comparison indicator to $\mathtt{LESS}$, $\mathtt{EQUAL}$, or $\mathtt{GREATER}$ according as $u \prec v$, $u \sim v$, or $u \succ v \quad (\epsilon)$; here $\epsilon$ is stored in location $\mathtt{EPSILON}$ as a nonnegative fixed point quantity with the radix point assumed at the left of the word. Assume normalized inputs.

**18.** [*M40*] In unnormalized arithmetic is there a suitable number $\epsilon$ such that

$$u \otimes (v \oplus w) \approx (u \otimes v) \oplus (u \otimes w) \quad (\epsilon)\,?$$

► **19.** [*M30*] (W. M. Kahan.) Consider the following procedure for floating point summation of $x_1, \dots, x_n$:

$$\begin{aligned}
s_0 &= c_0 = 0; \\
y_k &= x_k \ominus c_{k-1}, \qquad s_k = s_{k-1} \oplus y_k, \qquad c_k = (s_k \ominus s_{k-1}) \ominus y_k, \qquad \text{for } 1 \le k \le n.
\end{aligned}$$

Let the relative errors in these operations be defined by the equations

$$\begin{gathered}
y_k = (x_k - c_{k-1})(1 + \eta_k), \qquad s_k = (s_{k-1} + y_k)(1 + \sigma_k), \\
c_k = \bigl((s_k - s_{k-1})(1 + \gamma_k) - y_k\bigr)(1 + \delta_k),
\end{gathered}$$

where $\lvert \eta_k \rvert, \lvert \sigma_k \rvert, \lvert \gamma_k \rvert, \lvert \delta_k \rvert \le \epsilon$. Prove that $s_n = \sum_{k=1}^n (1 + \theta_k) x_k$, where $\lvert \theta_k \rvert \le 2\epsilon + O(n\epsilon^2)$. [Theorem C says that if $b = 2$ and $\lvert s_{k-1} \rvert \ge \lvert y_k \rvert$ we have $s_{k-1} + y_k = s_k - c_k$ exactly. But in this exercise we want to obtain an estimate that is valid *even when floating point operations are not carefully rounded*, assuming only that each operation has bounded relative error.]

**20.** [*25*] (S. Linnainmaa.) Find all $u$ and $v$ for which $\lvert u \rvert \ge \lvert v \rvert$ and (47) fails.

**21.** [*M35*] (T. J. Dekker.) Theorem C shows how to do exact addition of floating binary numbers. Explain how to do *exact multiplication*: Express the product $uv$ in the form $w + w'$, where $w$ and $w'$ are computed from two given floating binary numbers $u$ and $v$, using only the operations $\oplus$, $\ominus$, and $\otimes$.

**22.** [*M30*] Can drift occur in floating point multiplication/division? Consider the sequence $x_0 = u$, $x_{2n+1} = x_{2n} \otimes v$, $x_{2n+2} = x_{2n+1} \oslash v$, given $u$ and $v \ne 0$; what is the largest subscript $k$ such that $x_k \ne x_{k+2}$ is possible?

► **23.** [*M26*] Prove or disprove: $u \ominus (u \mathbin{\text{◯}\mkern-16mu\scriptstyle\bmod} 1) = \lfloor u \rfloor$, for all floating point $u$.

**24.** [*M27*] Consider the set of all intervals $[u_l \mathinner{.\,.} u_r]$, where $u_l$ and $u_r$ are either nonzero floating point numbers or the special symbols $+0$, $-0$, $+\infty$, $-\infty$; each interval must

<!-- [Vol. 2 | Book Page 245 | PDF Page 257] -->

have $u_l \le u_r$, and $u_l = u_r$ is allowed only when $u_l$ is finite and nonzero. The interval $[u_l \mathinner{.\,.} u_r]$ stands for all floating point $x$ such that $u_l \le x \le u_r$, where we agree that

$$-\infty < -x < -0 < +0 < +x < +\infty$$

for all positive $x$. (Thus, $[1 \mathinner{.\,.} 2]$ means $1 \le x \le 2$; $[+0 \mathinner{.\,.} 1]$ means $0 < x \le 1$; $[-0 \mathinner{.\,.} 1]$ means $0 \le x \le 1$; $[-0 \mathinner{.\,.} +0]$ denotes the single value $0$; and $[-\infty \mathinner{.\,.} +\infty]$ stands for everything.) Show how to define appropriate arithmetic operations on all such intervals, without resorting to overflow or underflow or other anomalous indications except when dividing by an interval that includes zero.

► **25.** [*15*] When people speak about inaccuracy in floating point arithmetic they often ascribe errors to "cancellation" that occurs during the subtraction of nearly equal quantities. But when $u$ and $v$ are approximately equal, the difference $u \ominus v$ is obtained *exactly*, with no error. What do these people really mean?

**26.** [*M21*] Given that $u$, $u'$, $v$, and $v'$ are positive floating point numbers with $u \sim u' \quad (\epsilon)$ and $v \sim v' \quad (\epsilon)$, prove that there's a small $\epsilon'$ such that $u \oplus v \sim u' \oplus v' \quad (\epsilon')$, assuming normalized arithmetic.

**27.** [*M27*] (W. M. Kahan.) Prove that $1 \oslash \bigl(1 \oslash (1 \oslash u)\bigr) = 1 \oslash u$ for all $u \ne 0$.

**28.** [*HM30*] (H. G. Diamond.) Suppose $f(x)$ is a strictly increasing function on some interval $[x_0 \mathinner{.\,.} x_1]$, and let $g(x)$ be the inverse function. (For example, $f$ and $g$ might be "$\exp$" and "$\ln$", or "$\tan$" and "$\arctan$".) If $x$ is a floating point number such that $x_0 \le x \le x_1$, let $\hat{f}(x) = \operatorname{round}(f(x))$, and if $y$ is another such that $f(x_0) \le y \le f(x_1)$, let $\hat{g}(y) = \operatorname{round}(g(y))$; furthermore, let $h(x) = \hat{g}(\hat{f}(x))$, whenever this is defined. Although $h(x)$ won't always be equal to $x$, due to rounding, we expect $h(x)$ to be fairly near $x$.

Prove that if the precision $b^p$ is at least 3, and if $f$ is strictly concave or strictly convex (that is, $f''(x)$ has the same sign for all $x$ in $[x_0 \mathinner{.\,.} x_1]$), then repeated application of $h$ will be *stable* in the sense that

$$h\bigl(h(h(x))\bigr) = h\bigl(h(x)\bigr),$$

for all $x$ such that both sides of this equation are defined. In other words, there will be no "drift" if the subroutines are properly implemented.

► **29.** [*M25*] Give an example to show that the condition $b^p \ge 3$ is necessary in the previous exercise.

► **30.** [*M30*] (W. M. Kahan.) Let $f(x) = 1 + x + \dots + x^{106} = (1 - x^{107}) / (1 - x)$ for $x < 1$, and let $g(y) = f\bigl((\frac{1}{3} - y^2)(3 + 3.45y^2)\bigr)$ for $0 < y < 1$. Evaluate $g(y)$ on one or more pocket calculators, for $y = 10^{-3}$, $10^{-4}$, $10^{-5}$, $10^{-6}$, and explain all inaccuracies in the results you obtain. (Since most present-day calculators do not round correctly, the results are often surprising. Note that $g(\epsilon) = 107 - 10491.35\epsilon^2 + 659749.9625\epsilon^4 - 30141386.26625\epsilon^6 + O(\epsilon^8)$.)

**31.** [*M25*] (U. Kulisch.) When the polynomial $2y^2 + 9x^4 - y^4$ is evaluated for $x = 408855776$ and $y = 708158977$ using standard 53-bit double-precision floating point arithmetic, the result is $\approx -3.7 \times 10^{19}$. Evaluating it in the alternative form $2y^2 + (3x^2 - y^2)(3x^2 + y^2)$ gives $\approx +1.0 \times 10^{18}$. The true answer, however, is $1.0$ (exactly). Explain how to construct similar examples of numerical instability.
