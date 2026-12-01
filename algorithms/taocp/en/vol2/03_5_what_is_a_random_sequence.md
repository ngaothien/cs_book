<!-- [Vol. 2 | Book Page 149 | PDF Page 161] -->

## \*3.5. WHAT IS A RANDOM SEQUENCE?

### A. Introductory remarks.

We have seen in this chapter how to generate sequences

$$\langle U_n \rangle = U_0, \, U_1, \, U_2, \, \dots \tag{1}$$

of real numbers in the range $0 \le U_n < 1$, and we have called them "random" sequences even though they are completely deterministic in character. To justify this terminology, we claimed that the numbers "behave as if they are truly random." Such a statement may be satisfactory for practical purposes (at the present time), but it sidesteps a very important philosophical and theoretical question: Precisely what do we mean by "random behavior"? A quantitative definition is needed. It is undesirable to talk about concepts that we do not really understand, especially since many apparently paradoxical statements can be made about random numbers.

The mathematical theory of probability and statistics scrupulously avoids the issue. It refrains from making absolute statements, and instead expresses everything in terms of how much *probability* is to be attached to statements involving random sequences of events. The axioms of probability theory are set up so that abstract probabilities can be computed readily, but nothing is said about what probability really signifies, or how this concept can be applied meaningfully to the actual world. In the book *Probability, Statistics, and Truth* (New York: Macmillan, 1957), R. von Mises discusses this situation in detail, and presents the view that a proper definition of probability depends on obtaining a proper definition of a random sequence.

Let us paraphrase here some statements made by two of the many authors who have commented on the subject.

> *D. H. Lehmer* (1951): "A random sequence is a vague notion embodying the idea of a sequence in which each term is unpredictable to the uninitiated and whose digits pass a certain number of tests, traditional with statisticians and depending somewhat on the uses to which the sequence is to be put."
>
> *J. N. Franklin* (1962): "The sequence (1) is random if it has every property that is shared by all infinite sequences of independent samples of random variables from the uniform distribution."

Franklin's statement essentially generalizes Lehmer's to say that the sequence must satisfy *all* statistical tests. His definition is not completely precise, and we will see later that a reasonable interpretation of his statement leads us to conclude that there is no such thing as a random sequence! So let us begin with Lehmer's less restrictive statement and attempt to make *it* precise. What we really want is a relatively short list of mathematical properties, each of which is satisfied by our intuitive notion of a random sequence; furthermore, the list is to be complete enough so that we are willing to agree that *any* sequence satisfying these properties is "random." In this section, we will develop what seems to be an adequate definition of randomness according to these criteria, although many interesting questions remain to be answered.

<!-- [Vol. 2 | Book Page 150 | PDF Page 162] -->

Let $u$ and $v$ be real numbers, $0 \le u < v \le 1$. If $U$ is a random variable that is uniformly distributed between 0 and 1, the probability that $u \le U < v$ is equal to $v - u$. For example, the probability that $\frac{1}{5} \le U < \frac{3}{5}$ is $\frac{2}{5}$. How can we translate this property of the single number $U$ into a property of the infinite sequence $U_0, U_1, U_2, \dots$? The obvious answer is to count how many times $U_n$ lies between $u$ and $v$, and the average number of times should equal $v - u$. Our intuitive idea of probability is based in this way on the frequency of occurrence.

More precisely, let $\nu(n)$ be the number of values of $j$, $0 \le j < n$, such that $u \le U_j < v$; we want the ratio $\nu(n)/n$ to approach the value $v - u$ as $n$ approaches infinity:

$$\lim_{n \to \infty} \frac{\nu(n)}{n} = v - u. \tag{2}$$

If this condition holds for all choices of $u$ and $v$, the sequence is said to be *equidistributed*.

Let $S(n)$ be a statement about the integer $n$ and the sequence $U_0, U_1, \dots$; for example, $S(n)$ might be the statement considered above, "$u \le U_n < v$." We can generalize the idea used in the preceding paragraph to define the probability that $S(n)$ is true with respect to a particular infinite sequence.

**Definition A.** *Let $\nu(n)$ be the number of values of $j$, $0 \le j < n$, such that $S(j)$ is true. We say that $S(n)$ is true with probability $\lambda$ if the limit as $n$ tends to infinity of $\nu(n)/n$ equals $\lambda$. Symbolically: $\Pr\bigl(S(n)\bigr) = \lambda$ if $\lim_{n \to \infty} \nu(n)/n = \lambda$.*

In terms of this notation, the sequence $U_0, U_1, \dots$ is equidistributed if and only if $\Pr(u \le U_n < v) = v - u$, for all real numbers $u, v$ with $0 \le u < v \le 1$.

A sequence might be equidistributed without being random. For example, if $U_0, U_1, \dots$ and $V_0, V_1, \dots$ are equidistributed sequences, it is not hard to show that the sequence

$$W_0, W_1, W_2, W_3, \dots = \tfrac{1}{2}U_0, \, \tfrac{1}{2} + \tfrac{1}{2}V_0, \, \tfrac{1}{2}U_1, \, \tfrac{1}{2} + \tfrac{1}{2}V_1, \, \dots \tag{3}$$

is also equidistributed, since the subsequence $\frac{1}{2}U_0, \frac{1}{2}U_1, \dots$ is equidistributed between 0 and $\frac{1}{2}$, while the alternate terms $\frac{1}{2} + \frac{1}{2}V_0, \frac{1}{2} + \frac{1}{2}V_1, \dots,$ are equidistributed between $\frac{1}{2}$ and 1. But in the sequence of $W$'s, a value less than $\frac{1}{2}$ is always followed by a value greater than or equal to $\frac{1}{2}$, and conversely; hence the sequence is not random by any reasonable definition. A stronger property than equidistribution is needed.

A natural generalization of the equidistribution property, which removes the objection stated in the preceding paragraph, is to consider adjacent pairs of numbers of our sequence. We can require the sequence to satisfy the condition

$$\Pr(u_1 \le U_n < v_1 \;\text{ and }\; u_2 \le U_{n+1} < v_2) = (v_1 - u_1)(v_2 - u_2) \tag{4}$$

for any four numbers $u_1, v_1, u_2, v_2$ with $0 \le u_1 < v_1 \le 1$, $0 \le u_2 < v_2 \le 1$. And in general, for any positive integer $k$ we can require our sequence to be *$k$-distributed* in the following sense:

<!-- [Vol. 2 | Book Page 151 | PDF Page 163] -->

**Definition B.** *The sequence (1) is said to be $k$-distributed if*

$$\Pr(u_1 \le U_n < v_1, \, \dots, \, u_k \le U_{n+k-1} < v_k) = (v_1 - u_1)\dots(v_k - u_k) \tag{5}$$

*for all choices of real numbers $u_j, v_j$, with $0 \le u_j < v_j \le 1$ for $1 \le j \le k$.*

An equidistributed sequence is a 1-distributed sequence. Notice that if $k > 1$, a $k$-distributed sequence is always $(k - 1)$-distributed, since we may set $u_k = 0$ and $v_k = 1$ in Eq. (5). Thus, in particular, any sequence that is known to be 4-distributed must also be 3-distributed, 2-distributed, and equidistributed. We can investigate the largest $k$ for which a given sequence is $k$-distributed; and this leads us to formulate a stronger property:

**Definition C.** *A sequence is said to be $\infty$-distributed if it is $k$-distributed for all positive integers $k$.*

So far we have considered "$[0\,..\,1)$ sequences," that is, sequences of real numbers lying between zero and one. The same ideas apply to integer-valued sequences; let us say that the sequence $\langle X_n \rangle = X_0, X_1, X_2, \dots$ is a *$b$-ary sequence* if each $X_n$ is one of the integers $0, 1, \dots, b - 1$. Thus, a 2-ary (binary) sequence is a sequence of zeros and ones.

We also define a *$k$-digit $b$-ary number* as a string of $k$ integers $x_1 x_2 \dots x_k$, where $0 \le x_j < b$ for $1 \le j \le k$.

**Definition D.** *A $b$-ary sequence is said to be $k$-distributed if*

$$\Pr(X_n X_{n+1} \dots X_{n+k-1} = x_1 x_2 \dots x_k) = 1/b^k \tag{6}$$

*for all $b$-ary numbers $x_1 x_2 \dots x_k$.*

It is clear from this definition that if $U_0, U_1, \dots$ is a $k$-distributed $[0\,..\,1)$ sequence, then the sequence $\lfloor bU_0 \rfloor, \lfloor bU_1 \rfloor, \dots$ is a $k$-distributed $b$-ary sequence. (If we set $u_j = x_j/b$, $v_j = (x_j + 1)/b$, $X_n = \lfloor bU_n \rfloor$, Eq. (5) becomes Eq. (6).) Furthermore, every $k$-distributed $b$-ary sequence is also $(k - 1)$-distributed, if $k > 1$: We add together the probabilities for the $b$-ary numbers $x_1 \dots x_{k-1} 0$, $x_1 \dots x_{k-1} 1$, $\dots$, $x_1 \dots x_{k-1}(b - 1)$ to obtain

$$\Pr(X_n \dots X_{n+k-2} = x_1 \dots x_{k-1}) = 1/b^{k-1}.$$

(Probabilities for disjoint events are additive; see exercise 5.) It therefore is natural to speak of an $\infty$-distributed $b$-ary sequence, as in Definition C above.

The representation of a positive real number in the radix-$b$ number system may be regarded as a $b$-ary sequence; for example, $\pi$ corresponds to the 10-ary sequence $3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, \dots\,$. People have conjectured that this sequence is $\infty$-distributed, but nobody has yet been able to prove that it is even 1-distributed.

Let us analyze these concepts a little more closely in the case when $k$ equals a million. A binary sequence that is 1000000-distributed is going to have runs of a million zeros in a row! Similarly, a $[0\,..\,1)$ sequence that is 1000000-distributed is going to have runs of a million consecutive values each of which is less than $\frac{1}{2}$.

<!-- [Vol. 2 | Book Page 152 | PDF Page 164] -->

It is true that this will happen only $(\frac{1}{2})^{1000000}$ of the time, on the average, but the fact is that it *does* happen. Indeed, this phenomenon will occur in any truly random sequence, using our intuitive notion of "truly random." One can easily imagine that such a situation will have a drastic effect if this set of a million "truly random" numbers is being used in a computer-simulation experiment; there would be good reason to complain about the random number generator. However, if we have a sequence of numbers that never has runs of a million consecutive $U$'s less than $\frac{1}{2}$, the sequence is not random, and it will not be a suitable source of numbers for other conceivable applications that use extremely long blocks of $U$'s as input. In summary, *a truly random sequence will exhibit local nonrandomness*. Local nonrandomness is necessary in some applications, but it is disastrous in others. We are forced to conclude that no sequence of "random" numbers can be adequate for every application.

In a similar vein, one may argue that it is impossible to judge whether a *finite* sequence is random or not; any particular sequence is just as likely as any other one. These facts are definitely stumbling blocks if we are ever to have a useful definition of randomness, but they are not really cause for alarm. It is still possible to give a definition for the randomness of infinite sequences of real numbers in such a way that the corresponding theory (viewed properly) will give us a great deal of insight concerning the ordinary finite sequences of rational numbers that are actually generated on a computer. Furthermore, we shall see later in this section that there are several plausible definitions of randomness for finite sequences.

### B. $\infty$-distributed sequences.

Let us now make a brief study of the theory of sequences that are $\infty$-distributed. To describe the theory adequately, we will need to use a bit of higher mathematics, so we assume in the remainder of this subsection that the reader knows the material ordinarily taught in an "advanced calculus" course.

First it is convenient to generalize Definition A, since the limit appearing there does not exist for all sequences. We define

$$\overline{\Pr}\bigl(S(n)\bigr) = \limsup_{n \to \infty} \frac{\nu(n)}{n}, \qquad \underline{\Pr}\bigl(S(n)\bigr) = \liminf_{n \to \infty} \frac{\nu(n)}{n}. \tag{7}$$

Then $\Pr\bigl(S(n)\bigr)$, if it exists, is the common value of $\underline{\Pr}\bigl(S(n)\bigr)$ and $\overline{\Pr}\bigl(S(n)\bigr)$.

We have seen that a $k$-distributed $[0\,..\,1)$ sequence leads to a $k$-distributed $b$-ary sequence, if $U$ is replaced by $\lfloor bU \rfloor$. Our first theorem shows that a converse result is also true.

**Theorem A.** *Let $\langle U_n \rangle = U_0, U_1, U_2, \dots$ be a $[0\,..\,1)$ sequence. If the sequence*

$$\langle \lfloor b_j U_n \rfloor \rangle = \lfloor b_j U_0 \rfloor, \, \lfloor b_j U_1 \rfloor, \, \lfloor b_j U_2 \rfloor, \, \dots$$

*is a $k$-distributed $b_j$-ary sequence for all $b_j$ in an infinite sequence of integers $1 < b_1 < b_2 < b_3 < \cdots$, then the original sequence $\langle U_n \rangle$ is $k$-distributed.*

As an example of this theorem, suppose that $b_j = 2^j$. The sequence $\lfloor 2^j U_0 \rfloor, \lfloor 2^j U_1 \rfloor, \dots$ is essentially the sequence of the first $j$ bits of the binary

<!-- [Vol. 2 | Book Page 153 | PDF Page 165] -->

representations of $U_0, U_1, \dots\,$. If all these integer sequences are $k$-distributed, in the sense of Definition D, then the real-valued sequence $U_0, U_1, \dots$ must also be $k$-distributed in the sense of Definition B.

*Proof of Theorem A.* If the sequence $\lfloor bU_0 \rfloor, \lfloor bU_1 \rfloor, \dots$ is $k$-distributed, it follows by the addition of probabilities that Eq. (5) holds whenever each $u_j$ and $v_j$ is a rational number with denominator $b$. Now let $u_j, v_j$ be any real numbers, and let $u'_j, v'_j$ be rational numbers with denominator $b$ such that

$$u'_j \le u_j < u'_j + 1/b, \qquad v'_j \le v_j < v'_j + 1/b.$$

Let $S(n)$ be the statement that $u_1 \le U_n < v_1, \, \dots, \, u_k \le U_{n+k-1} < v_k$. We have

$$\begin{aligned}
\overline{\Pr}\bigl(S(n)\bigr) &\le \Pr\biggl(u'_1 \le U_n < v'_1 + \frac{1}{b}, \; \dots, \; u'_k \le U_{n+k-1} < v'_k + \frac{1}{b}\biggr) \\
&= \biggl(v'_1 - u'_1 + \frac{1}{b}\biggr) \dots \biggl(v'_k - u'_k + \frac{1}{b}\biggr); \\
\underline{\Pr}\bigl(S(n)\bigr) &\ge \Pr\biggl(u'_1 + \frac{1}{b} \le U_n < v'_1, \; \dots, \; u'_k + \frac{1}{b} \le U_{n+k-1} < v'_k\biggr) \\
&= \biggl(v'_1 - u'_1 - \frac{1}{b}\biggr) \dots \biggl(v'_k - u'_k - \frac{1}{b}\biggr).
\end{aligned}$$

Now $\bigl|(v'_j - u'_j \pm 1/b) - (v_j - u_j)\bigr| \le 2/b$. Since our inequalities hold for all $b = b_j$, and since $b_j \to \infty$ as $j \to \infty$, we have

$$(v_1 - u_1)\dots(v_k - u_k) \le \underline{\Pr}\bigl(S(n)\bigr) \le \overline{\Pr}\bigl(S(n)\bigr) \le (v_1 - u_1)\dots(v_k - u_k). \quad \blacksquare$$

The next theorem is our main tool for proving things about $k$-distributed sequences.

**Theorem B.** *Suppose that $\langle U_n \rangle$ is a $k$-distributed $[0\,..\,1)$ sequence, and let $f(x_1, x_2, \dots, x_k)$ be a Riemann-integrable function of $k$ variables; then*

$$\lim_{n \to \infty} \frac{1}{n} \sum_{0 \le j < n} f(U_j, U_{j+1}, \dots, U_{j+k-1}) = \int_0^1 \cdots \int_0^1 f(x_1, x_2, \dots, x_k)\,dx_1 \dots dx_k. \tag{8}$$

*Proof.* The definition of a $k$-distributed sequence states that this result is true in the special case that

$$f(x_1, \dots, x_k) = [u_1 \le x_1 < v_1, \; \dots, \; u_k \le x_k < v_k] \tag{9}$$

for some constants $u_1, v_1, \dots, u_k, v_k$. Therefore Eq. (8) is true whenever $f = a_1 f_1 + a_2 f_2 + \cdots + a_m f_m$ and when each $f_j$ is a function of type (9); in other words, Eq. (8) holds whenever $f$ is a "step-function" obtained by partitioning the unit $k$-dimensional cube into subcells whose faces are parallel to the coordinate axes, and assigning a constant value to $f$ on each subcell.

Now let $f$ be any Riemann-integrable function. If $\epsilon$ is any positive number, we know (by the definition of Riemann-integrability) that there exist step functions $\underline{f}$ and $\overline{f}$ such that $\underline{f}(x_1, \dots, x_k) \le f(x_1, \dots, x_k) \le \overline{f}(x_1, \dots, x_k)$, and such

<!-- [Vol. 2 | Book Page 154 | PDF Page 166] -->

that the difference of the integrals of $\underline{f}$ and $\overline{f}$ is less than $\epsilon$. Since Eq. (8) holds for $\underline{f}$ and $\overline{f}$, and since

$$\begin{aligned}
\frac{1}{n} \sum_{0 \le j < n} \underline{f}(U_j, \dots, U_{j+k-1}) &\le \frac{1}{n} \sum_{0 \le j < n} f(U_j, \dots, U_{j+k-1}) \\
&\le \frac{1}{n} \sum_{0 \le j < n} \overline{f}(U_j, \dots, U_{j+k-1}),
\end{aligned}$$

we conclude that Eq. (8) is true also for $f$. $\blacksquare$

Theorem B can be applied, for example, to the *permutation test* of Section 3.3.2. Let $(p_1, p_2, \dots, p_k)$ be any permutation of the numbers $\{1, 2, \dots, k\}$; we want to show that

$$\Pr(U_{n+p_1-1} < U_{n+p_2-1} < \cdots < U_{n+p_k-1}) = 1/k!. \tag{10}$$

To prove this, assume that the sequence $\langle U_n \rangle$ is $k$-distributed, and let

$$f(x_1, \dots, x_k) = [x_{p_1} < x_{p_2} < \cdots < x_{p_k}].$$

We have

$$\begin{aligned}
\Pr(U_{n+p_1-1} < U_{n+p_2-1} < \cdots < U_{n+p_k-1}) \\
&= \int_0^1 \cdots \int_0^1 f(x_1, \dots, x_k)\,dx_1 \dots dx_k \\
&= \int_0^1 dx_{p_k} \int_0^{x_{p_k}} \cdots \int_0^{x_{p_3}} dx_{p_2} \int_0^{x_{p_2}} dx_{p_1} = \frac{1}{k!}.
\end{aligned}$$

**Corollary P.** *If a $[0\,..\,1)$ sequence is $k$-distributed, it satisfies the permutation test of order $k$, in the sense of Eq. (10).* $\blacksquare$

We can also show that the *serial correlation test* is satisfied:

**Corollary S.** *If a $[0\,..\,1)$ sequence is $(k + 1)$-distributed, the serial correlation coefficient between $U_n$ and $U_{n+k}$ tends to zero:*

$$\lim_{n \to \infty} \frac{\frac{1}{n} \sum U_j U_{j+k} - \bigl(\frac{1}{n} \sum U_j\bigr)\bigl(\frac{1}{n} \sum U_{j+k}\bigr)}{\sqrt{\Bigl(\frac{1}{n} \sum U_j^2 - \bigl(\frac{1}{n} \sum U_j\bigr)^2\Bigr)\Bigl(\frac{1}{n} \sum U_{j+k}^2 - \bigl(\frac{1}{n} \sum U_{j+k}\bigr)^2\Bigr)}} = 0.$$

*(All summations here are for $0 \le j < n$.)*

*Proof.* By Theorem B, the quantities

$$\frac{1}{n} \sum U_j U_{j+k}, \qquad \frac{1}{n} \sum U_j^2, \qquad \frac{1}{n} \sum U_{j+k}^2, \qquad \frac{1}{n} \sum U_j, \qquad \frac{1}{n} \sum U_{j+k}$$

tend to the respective limits $\frac{1}{4}, \frac{1}{3}, \frac{1}{3}, \frac{1}{2}, \frac{1}{2}$ as $n \to \infty$. $\blacksquare$


<!-- [Vol. 2 | Book Page 155 | PDF Page 167] -->

Let us now consider some slightly more general distribution properties of sequences. We have defined the notion of $k$-distribution by considering all of the adjacent $k$-tuples; for example, a sequence is 2-distributed if and only if the points

$$(U_0, U_1), \, (U_1, U_2), \, (U_2, U_3), \, (U_3, U_4), \, (U_4, U_5), \, \dots$$

are equidistributed in the unit square. It is quite possible, however, that this can happen while alternate pairs of points $(U_1, U_2), (U_3, U_4), (U_5, U_6), \dots$ are *not* equidistributed; if the density of points $(U_{2n-1}, U_{2n})$ is deficient in some area, the other points $(U_{2n}, U_{2n+1})$ might compensate. For example, the periodic binary sequence

$$\langle X_n \rangle = 0, 0, 0, 1, \; 0, 0, 0, 1, \; 1, 1, 0, 1, \; 1, 1, 0, 1, \; 0, 0, 0, 1, \; \dots, \tag{11}$$

with a period of length 16, is seen to be 3-distributed; yet the sequence of even-numbered elements $\langle X_{2n} \rangle = 0, 0, 0, 0, 1, 0, 1, 0, \dots$ has three times as many zeros as ones, while the subsequence of odd-numbered elements $\langle X_{2n+1} \rangle = 0, 1, 0, 1, 1, 1, 1, 1, \dots$ has three times as many ones as zeros.

Suppose the sequence $\langle U_n \rangle$ is $\infty$-distributed. Example (11) shows that the subsequence of alternate terms $\langle U_{2n} \rangle = U_0, U_2, U_4, U_6, \dots$ is not obviously guaranteed to be $\infty$-distributed or even 1-distributed. But we shall see that $\langle U_{2n} \rangle$ is, in fact, $\infty$-distributed, and much more is true.

**Definition E.** *A $[0\,..\,1)$ sequence $\langle U_n \rangle$ is said to be $(m, k)$-distributed if*

$$\begin{aligned}
\Pr(u_1 \le U_{mn+j} < v_1, \; u_2 \le U_{mn+j+1} < v_2, \; \dots, \; u_k \le U_{mn+j+k-1} < v_k) \\
= (v_1 - u_1)\dots(v_k - u_k)
\end{aligned}$$

*for all choices of real numbers $u_r, v_r$ with $0 \le u_r < v_r \le 1$ for $1 \le r \le k$, and for all integers $j$ with $0 \le j < m$.*

Thus a $k$-distributed sequence is the special case $m = 1$ in Definition E; the case $m = 2$ means that the $k$-tuples starting in even positions must have the same density as the $k$-tuples starting in odd positions, etc.

The following properties of Definition E are obvious:

$$\text{\it An $(m, k)$-distributed sequence is $(m, \kappa)$-distributed for $1 \le \kappa \le k$.} \tag{12}$$

$$\text{\it An $(m, k)$-distributed sequence is $(d, k)$-distributed for all divisors $d$ of $m$.} \tag{13}$$

(See exercise 8.) We can also define the concept of an $(m, k)$-distributed $b$-ary sequence, as in Definition D; and the proof of Theorem A remains valid for $(m, k)$-distributed sequences.

The next theorem, which is in many ways rather surprising, shows that the property of being $\infty$-distributed is very strong indeed, much stronger than we imagined it to be when we first considered the definition of the concept.

**Theorem C** (Ivan Niven and H. S. Zuckerman). *An $\infty$-distributed sequence is $(m, k)$-distributed for all positive integers $m$ and $k$.*

<!-- [Vol. 2 | Book Page 156 | PDF Page 168] -->

*Proof.* It suffices to prove the theorem for $b$-ary sequences, by using the generalization of Theorem A just mentioned. Furthermore, we may assume that $m = k$, because (12) and (13) tell us that the sequence will be $(m, k)$-distributed if it is $(mk, mk)$-distributed.

So we will prove that *any $\infty$-distributed $b$-ary sequence $X_0, X_1, \dots$ is $(m, m)$-distributed for all positive integers $m$*. Our proof is a simplified version of the original one given by Niven and Zuckerman in *Pacific J. Math.* **1** (1951), 103–109.

The key idea we shall use is an important technique that applies to many situations in mathematics: "If the sum of $m$ quantities and the sum of their squares are both consistent with the hypothesis that the $m$ quantities are equal, then that hypothesis is true." In a strong form, this principle may be stated as follows:

**Lemma E.** *Given $m$ sequences of numbers $\langle y_{jn} \rangle = y_{j0}, y_{j1}, \dots$ for $1 \le j \le m$, suppose that*

$$\begin{aligned}
\lim_{n \to \infty} (y_{1n} + y_{2n} + \cdots + y_{mn}) &= m\alpha, \\
\limsup_{n \to \infty} (y_{1n}^2 + y_{2n}^2 + \cdots + y_{mn}^2) &\le m\alpha^2.
\end{aligned} \tag{14}$$

*Then for each $j$, $\lim_{n \to \infty} y_{jn}$ exists and equals $\alpha$.*

An incredibly simple proof of this lemma is given in exercise 9. $\blacksquare$

Resuming our proof of Theorem C, let $x = x_1 x_2 \dots x_m$ be a $b$-ary number, and say that $x$ *occurs* at position $p$ if $X_{p-m+1} X_{p-m+2} \dots X_p = x$. Let $\nu_j(n)$ be the number of occurrences of $x$ at position $p$ when $p < n$ and $p \bmod m = j$. Let $y_{jn} = \nu_j(n)/n$; we wish to prove that

$$\lim_{n \to \infty} y_{jn} = \frac{1}{mb^m}. \tag{15}$$

First we know that

$$\lim_{n \to \infty} \bigl(y_{0n} + y_{1n} + \cdots + y_{(m-1)n}\bigr) = \frac{1}{b^m}, \tag{16}$$

since the sequence is $m$-distributed. By Lemma E and Eq. (16), the theorem will be proved if we can show that

$$\limsup_{n \to \infty} \bigl(y_{0n}^2 + y_{1n}^2 + \cdots + y_{(m-1)n}^2\bigr) \le \frac{1}{mb^{2m}}. \tag{17}$$

This inequality is not obvious yet; some rather delicate maneuvering is necessary before we can prove it. Let $q$ be a multiple of $m$, and consider

$$C(n) = \sum_{0 \le j < m} \binom{\nu_j(n) - \nu_j(n - q)}{2}. \tag{18}$$

This is the number of pairs of occurrences of $x$ in positions $p_1$ and $p_2$ for which $n - q \le p_1 < p_2 < n$ and $p_2 - p_1$ is a multiple of $m$. Consider now the sum

$$S_N = \sum_{n=1}^{N+q} C(n). \tag{19}$$

<!-- [Vol. 2 | Book Page 157 | PDF Page 169] -->

Each pair of occurrences of $x$ in positions $p_1$ and $p_2$ with $p_1 < p_2 < p_1 + q$, where $p_2 - p_1$ is a multiple of $m$ and $p_1 \le N$, is counted exactly $p_1 + q - p_2$ times in the total $S_N$ (namely, when $p_2 < n \le p_1 + q$); and the pairs of such occurrences with $N < p_1 < p_2 < N + q$ are counted exactly $N + q - p_2$ times.

Let $d_t(n)$ be the number of pairs of occurrences of $x$ in positions $p_1$ and $p_2$ with $p_1 + t = p_2 < n$. The analysis above shows that

$$\sum_{0 < t < q/m} (q - mt) d_{mt}(N + q) \ge S_N \ge \sum_{0 < t < q/m} (q - mt) d_{mt}(N). \tag{20}$$

Since the original sequence is $q$-distributed,

$$\lim_{N \to \infty} \frac{1}{N} d_{mt}(N) = \frac{1}{b^{2m}} \tag{21}$$

for all $t$, $0 < t < q/m$, and therefore by (20) we have

$$\lim_{N \to \infty} \frac{S_N}{N} = \sum_{0 < t < q/m} \frac{q - mt}{b^{2m}} = \frac{q(q - m)}{2mb^{2m}}. \tag{22}$$

This fact will prove the theorem, after some manipulation.

By definition,

$$2S_N = \sum_{n=1}^{N+q} \sum_{0 \le j < m} \Bigl(\bigl(\nu_j(n) - \nu_j(n - q)\bigr)^2 - \bigl(\nu_j(n) - \nu_j(n - q)\bigr)\Bigr),$$

and we can remove the unsquared terms by applying (16) to get

$$\lim_{N \to \infty} \frac{T_N}{N} = \frac{q(q - m)}{mb^{2m}} + \frac{q}{b^m}, \tag{23}$$

where

$$T_N = \sum_{n=1}^{N+q} \sum_{0 \le j < m} \bigl(\nu_j(n) - \nu_j(n - q)\bigr)^2.$$

Using the inequality

$$\frac{1}{r} \biggl(\sum_{j=1}^r a_j\biggr)^2 \le \sum_{j=1}^r a_j^2$$

(see exercise 1.2.3–30), we find that

$$\limsup_{N \to \infty} \sum_{0 \le j < m} \frac{1}{N(N + q)} \biggl(\sum_{n=1}^{N+q} \bigl(\nu_j(n) - \nu_j(n - q)\bigr)\biggr)^2 \le \frac{q(q - m)}{mb^{2m}} + \frac{q}{b^m}. \tag{24}$$

We also have

$$q\,\nu_j(N) \le \sum_{N < n \le N+q} \nu_j(n) = \sum_{n=1}^{N+q} \bigl(\nu_j(n) - \nu_j(n - q)\bigr) \le q\,\nu_j(N + q),$$

<!-- [Vol. 2 | Book Page 158 | PDF Page 170] -->

and putting this into (24) gives

$$\limsup_{N \to \infty} \sum_{0 \le j < m} \biggl(\frac{\nu_j(N)}{N}\biggr)^2 \le \frac{q - m}{qmb^{2m}} + \frac{1}{qb^m}. \tag{25}$$

This formula has been established whenever $q$ is a multiple of $m$; and if we let $q \to \infty$ we obtain (17), completing the proof.

For a possibly simpler proof, see J. W. S. Cassels, *Pacific J. Math.* **2** (1952), 555–557. $\blacksquare$

Exercises 29 and 30 illustrate the nontriviality of this theorem, and they also demonstrate the fact that a $q$-distributed sequence will have probabilities deviating from the true $(m, m)$-distribution probabilities by essentially $1/\sqrt{q}$ at most. (See (25).) The full hypothesis of $\infty$-distribution is necessary for the proof of the theorem.

As a result of Theorem C, we can prove that an $\infty$-distributed sequence passes the serial test, the maximum-of-$t$ test, the collision test, the birthday spacings test, and the tests on subsequences mentioned in Section 3.3.2. It is not hard to show that the gap test, the poker test, and the run test are also satisfied (see exercises 12 through 14). The coupon collector's test is considerably more difficult to deal with, but it too is passed (see exercises 15 and 16).

The existence of $\infty$-distributed sequences of a rather simple type is guaranteed by the next theorem.

**Theorem F** (J. N. Franklin). *The $[0\,..\,1)$ sequence $U_0, U_1, U_2, \dots$ with*

$$U_n = \theta^n \bmod 1 \tag{26}$$

*is $\infty$-distributed for almost all real numbers $\theta > 1$. That is, the set*

$$\{\theta \mid \theta > 1 \text{ and (26) is not $\infty$-distributed}\}$$

*is of measure zero.*

The proofs of this theorem and some generalizations are given in *Math. Comp.* **17** (1963), 28–59. $\blacksquare$

Franklin has shown that $\theta$ must be a transcendental number for (26) to be $\infty$-distributed. Early in the 1960s, the powers $\langle \pi^n \bmod 1 \rangle$ were laboriously computed for $n \le 10000$ using multiple-precision arithmetic; and the most significant 35 bits of each of these numbers, stored on a disk file, were used successfully as a source of uniform deviates. According to Theorem F, the probability that the powers $\langle \pi^n \bmod 1 \rangle$ are $\infty$-distributed is equal to 1; yet there are uncountably many real numbers, so the theorem gives us no information about whether the sequence for $\pi$ is really $\infty$-distributed or not. It is a fairly safe bet that nobody in our lifetimes will ever *prove* that this particular sequence is *not* $\infty$-distributed; but it might not be. Because of these considerations, one may legitimately wonder if there is any *explicit* sequence that is $\infty$-distributed: *Is there an algorithm to compute real numbers $U_n$ for all $n \ge 0$, such that*

<!-- [Vol. 2 | Book Page 159 | PDF Page 171] -->

*the sequence $\langle U_n \rangle$ is $\infty$-distributed?* The answer is yes, as shown for example by D. E. Knuth in *BIT* **5** (1965), 246–250. The sequence constructed there consists entirely of rational numbers; in fact, each number $U_n$ has a terminating representation in the binary number system. Another construction of an explicit $\infty$-distributed sequence, somewhat more complicated than the sequence just cited, follows from Theorem W below. See also N. M. Korobov, *Izv. Akad. Nauk SSSR* **20** (1956), 649–660.

### C. Does $\infty$-distributed = random?

In view of all the theoretical results about $\infty$-distributed sequences, we can be sure of one thing: The concept of an $\infty$-distributed sequence is an important one in mathematics. There is also a good deal of evidence that the following statement might be a valid formulation of the intuitive idea of randomness:

**Definition R1.** *A $[0\,..\,1)$ sequence is defined to be "random" if it is an $\infty$-distributed sequence.*

We have seen that sequences meeting this definition will satisfy all the statistical tests of Section 3.3.2 and many more.

Let us attempt to criticize this definition objectively. First of all, is every "truly random" sequence $\infty$-distributed? There are uncountably many sequences $U_0, U_1, \dots$ of real numbers between zero and one. If a truly random number generator is sampled to give values $U_0, U_1, \dots,$ any of the possible sequences may be considered equally likely, and some of the sequences (indeed, uncountably many of them) are not even equidistributed. On the other hand, using any reasonable definition of probability on this space of all possible sequences leads us to conclude that a random sequence is $\infty$-distributed *with probability one*. We are therefore led to formalize Franklin's definition of randomness (as given at the beginning of this section) in the following way:

**Definition R2.** *A $[0\,..\,1)$ sequence $\langle U_n \rangle$ is defined to be "random" if, whenever $P$ is a property such that $P(\langle V_n \rangle)$ holds with probability one for a sequence $\langle V_n \rangle$ of independent samples of random variables from the uniform distribution, then $P(\langle U_n \rangle)$ is true.*

Is it perhaps possible that Definition R1 is equivalent to Definition R2? Let us try out some possible objections to Definition R1, and see whether these criticisms are valid.

In the first place, Definition R1 deals only with limiting properties of the sequence as $n \to \infty$. There are $\infty$-distributed sequences in which the first million elements are all zero; should such a sequence be considered random?

This objection is not very substantial. If $\epsilon$ is any positive number, there is no reason why the first million elements of a sequence should not all be less than $\epsilon$. With probability one, a truly random sequence contains infinitely many runs of a million consecutive elements less than $\epsilon$, so why can't this happen at the beginning of the sequence?

<!-- [Vol. 2 | Book Page 160 | PDF Page 172] -->

On the other hand, consider Definition R2 and let $P$ be the property that all elements of the sequence are distinct; $P$ is true with probability one, so any sequence with a million zeros is not random by *this* criterion.

Now let $P$ be the property that *no* element of the sequence is equal to zero; again, $P$ is true with probability one, so by Definition R2 any sequence with a zero element is nonrandom. More generally, however, let $x_0$ be any fixed number between zero and one, and let $P$ be the property that no element of the sequence is equal to $x_0$; Definition R2 now says that no random sequence may contain the element $x_0$! *We can now prove that no sequence satisfies the condition of Definition R2.* (For if $U_0, U_1, \dots$ is such a sequence, take $x_0 = U_0$.)

Therefore if R1 is too weak a definition, R2 is certainly too strong. The "right" definition must be less strict than R2. We have not really shown that R1 is too weak, however, so let us continue to attack it some more. As mentioned above, an $\infty$-distributed sequence of *rational* numbers has been constructed. (Indeed, this is not so surprising; see exercise 18.) Almost all real numbers are irrational; perhaps we should insist that

$$\Pr(U_n \text{ is rational}) = 0$$

for a random sequence.

The definition of equidistribution, Eq. (2), says that $\Pr(u \le U_n < v) = v - u$. There is an obvious way to generalize this definition, using measure theory: "If $S \subseteq [0\,..\,1)$ is a set of measure $\mu$, then

$$\Pr(U_n \in S) = \mu, \tag{27}$$

for all random sequences $\langle U_n \rangle$." In particular, if $S$ is the set of rationals, it has measure zero, so no sequence of rational numbers is equidistributed in this generalized sense. It is reasonable to expect that Theorem B could be extended to Lebesgue integration instead of Riemann integration, if property (27) is stipulated. However, once again we find that definition (27) is too strict, for *no* sequence satisfies that property. If $U_0, U_1, \dots$ is any sequence, the set $S = \{U_0, U_1, \dots\}$ is of measure zero, yet $\Pr(U_n \in S) = 1$. Thus, by the force of the same argument we used to exclude rationals from random sequences, we can exclude all random sequences.

So far Definition R1 has proved to be defensible. There are, however, some quite valid objections to it. For example, if we have a random sequence in the intuitive sense, the infinite subsequence

$$U_0, \, U_1, \, U_4, \, U_9, \, \dots, \, U_{n^2}, \, \dots \tag{28}$$

should also be a random sequence. This is not always true for an $\infty$-distributed sequence. In fact, if we take any $\infty$-distributed sequence and set $U_{n^2} \leftarrow 0$ for all $n$, the counts $\nu_k(n)$ that appear in the test of $k$-distributivity are changed by at most $\sqrt{n}$, so the limits of the ratios $\nu_k(n)/n$ remain unchanged. Definition R1 unfortunately fails to satisfy this randomness criterion.

Perhaps we should strengthen R1 as follows:


<!-- [Vol. 2 | Book Page 161 | PDF Page 173] -->

**Definition R3.** *A $[0\,..\,1)$ sequence is said to be "random" if each of its infinite subsequences is $\infty$-distributed.*

Once again, however, the definition turns out to be too strict; any equidistributed sequence $\langle U_n \rangle$ has a monotonic subsequence with $U_{s_0} < U_{s_1} < U_{s_2} < \cdots\,$.

The secret is to restrict the subsequences so that they could be defined by a person who does not look at $U_n$ before deciding whether or not it is to be in the subsequence. The following definition now suggests itself:

**Definition R4.** *A $[0\,..\,1)$ sequence $\langle U_n \rangle$ is said to be "random" if, for every effective algorithm that specifies an infinite sequence of distinct nonnegative integers $s_n$ for $n \ge 0$, the subsequence $U_{s_0}, U_{s_1}, U_{s_2}, \dots$ corresponding to this algorithm is $\infty$-distributed.*

The algorithms referred to in Definition R4 are effective procedures that compute $s_n$, given $n$. (See the discussion in Section 1.1.) Thus, for example, the sequence $\langle \pi^n \bmod 1 \rangle$ will *not* satisfy R4, since it is either not equidistributed or there is an effective algorithm that determines an infinite subsequence $s_n$ with $(\pi^{s_0} \bmod 1) < (\pi^{s_1} \bmod 1) < (\pi^{s_2} \bmod 1) < \cdots\,$. Similarly, *no explicitly defined sequence can satisfy Definition R4;* this is appropriate, if we agree that no explicitly defined sequence can really be random. The explicit-looking sequence $\langle \theta^n \bmod 1 \rangle$ actually does, however, satisfy Definition R4, for almost all real numbers $\theta > 1$; this is no contradiction, since almost all $\theta$ are uncomputable by algorithms. J. F. Koksma proved that $\langle \theta^{s_n} \bmod 1 \rangle$ is 1-distributed for almost all $\theta > 1$, if $\langle s_n \rangle$ is any sequence of distinct positive integers [*Compositio Math.* **2** (1935), 250–258]; H. Niederreiter and R. F. Tichy strengthened Koksma's theorem, replacing "1-distributed" by "$\infty$-distributed" [*Mathematika* **32** (1985), 26–32]. Only countably many sequences $\langle s_n \rangle$ are effectively definable, so $\langle \theta^n \bmod 1 \rangle$ almost always satisfies R4.

Definition R4 is much stronger than Definition R1; but it is still reasonable to claim that Definition R4 is too weak. For example, let $\langle U_n \rangle$ be a truly random sequence, and define the subsequence $\langle U_{s_n} \rangle$ by the following rules: $s_0 = 0$; and if $n > 0$, $s_n$ is the smallest integer $\ge n$ for which $U_{s_n-1}, U_{s_n-2}, \dots, U_{s_n-n}$ are all less than $\frac{1}{2}$. Thus we are considering the subsequence of values following the first consecutive run of $n$ values less than $\frac{1}{2}$. Suppose that "$U_n < \frac{1}{2}$" corresponds to the value "heads" in the flipping of a coin. Gamblers tend to feel that a long run of "heads" makes the opposite condition, "tails," more probable, assuming that a true coin is being used; and the subsequence $\langle U_{s_n} \rangle$ just defined corresponds to a gambling system for a man who places his $n$th bet on the coin toss following the first run of $n$ consecutive "heads." The gambler may think that $\Pr(U_{s_n} \ge \frac{1}{2})$ is more than $\frac{1}{2}$, but of course in a truly random sequence $\langle U_{s_n} \rangle$ will be completely random. No gambling system will ever be able to beat the odds! Definition R4 says nothing about subsequences formed according to such a gambling system, so apparently we need something more.

Let us define a "subsequence rule" $\mathcal{R}$ as an infinite sequence of functions $\langle f_n(x_1, \dots, x_n) \rangle$ where, for $n \ge 0$, $f_n$ is a function of $n$ variables, and the

<!-- [Vol. 2 | Book Page 162 | PDF Page 174] -->

value of $f_n(x_1, \dots, x_n)$ is either 0 or 1. Here $x_1, \dots, x_n$ are elements of some set $S$. (Thus, in particular, $f_0$ is a constant function, either 0 or 1.) A subsequence rule $\mathcal{R}$ defines a subsequence of any infinite sequence $\langle X_n \rangle$ of elements of $S$ as follows: *The $n$th term $X_n$ is in the subsequence $\langle X_n \rangle\mathcal{R}$ if and only if $f_n(X_0, X_1, \dots, X_{n-1}) = 1$.* Note that the subsequence $\langle X_n \rangle\mathcal{R}$ thus defined is not necessarily infinite, and it may in fact contain no elements at all.

For example, the gambler's subsequence just described corresponds to the following subsequence rule: "$f_0 = 1$; and for $n > 0$, $f_n(x_1, \dots, x_n) = 1$ if and only if there is some $k$ in the range $0 < k \le n$ such that the $k$ consecutive parameters $x_m, x_{m-1}, \dots, x_{m-k+1}$ are all $< \frac{1}{2}$ when $m = n$ but not when $k \le m < n$."

A subsequence rule $\mathcal{R}$ is said to be *computable* if there is an effective algorithm that determines the value of $f_n(x_1, \dots, x_n)$, when $n$ and $x_1, \dots, x_n$ are given as input. We had better restrict ourselves to computable subsequence rules when trying to define randomness, lest we obtain an overly restrictive definition like R3 above. But effective algorithms cannot deal nicely with arbitrary real numbers as inputs; for example, if a real number $x$ is specified by an infinite radix-10 expansion, there is no algorithm to determine if $x$ is $< \frac{1}{3}$ or not, since all digits of the number $0.333\dots$ have to be examined. Therefore computable subsequence rules do not apply to all $[0\,..\,1)$ sequences, and it is convenient to base our next definition on $b$-ary sequences.

**Definition R5.** *A $b$-ary sequence is said to be "random" if every infinite subsequence defined by a computable subsequence rule is 1-distributed.*

*A $[0\,..\,1)$ sequence $\langle U_n \rangle$ is said to be "random" if the $b$-ary sequence $\langle \lfloor bU_n \rfloor \rangle$ is "random" for all integers $b \ge 2$.*

Note that Definition R5 says only "1-distributed," not "$\infty$-distributed." It is interesting to verify that this may be done without loss of generality. For we may define an obviously computable subsequence rule $\mathcal{R}(a_1 \dots a_k)$ as follows, given any $b$-ary number $a_1 \dots a_k$: Let $f_n(x_1, \dots, x_n) = 1$ if and only if $n \ge k - 1$ and $x_{n-k+1} = a_1, \dots, x_{n-1} = a_{k-1}, x_n = a_k$. Now if $\langle X_n \rangle$ is a $k$-distributed $b$-ary sequence, this rule $\mathcal{R}(a_1 \dots a_k)$ — which selects the subsequence consisting of those terms just following an occurrence of $a_1 \dots a_k$ — defines an infinite subsequence; and if this subsequence is 1-distributed, each of the $(k + 1)$-tuples $a_1 \dots a_k a_{k+1}$ for $0 \le a_{k+1} < b$ occurs with probability $1/b^{k+1}$ in $\langle X_n \rangle$. Thus we can prove that a sequence satisfying Definition R5 is $k$-distributed for all $k$, by induction on $k$. Similarly, by considering the "composition" of subsequence rules — if $\mathcal{R}_1$ defines an infinite subsequence $\langle X_n \rangle\mathcal{R}_1$, then we can define $\mathcal{R}_1\mathcal{R}_2$ to be the subsequence rule for which $\langle X_n \rangle\mathcal{R}_1\mathcal{R}_2 = (\langle X_n \rangle\mathcal{R}_1)\mathcal{R}_2$ — we find that all subsequences considered in Definition R5 are $\infty$-distributed. (See exercise 32.)

The fact that $\infty$-distribution comes out of Definition R5 as a very special case is encouraging, and it is a good indication that we may at last have found the definition of randomness we have been seeking. But alas, there still is a problem. It is not clear that sequences satisfying Definition R5 must satisfy Definition R4. The "computable subsequence rules" we have just specified always enumerate

<!-- [Vol. 2 | Book Page 163 | PDF Page 175] -->

subsequences $\langle X_{s_n} \rangle$ for which $s_0 < s_1 < \cdots$, but $\langle s_n \rangle$ does not have to be monotone in R4; it must only satisfy the condition $s_n \ne s_m$ for $n \ne m$.

To meet this objection, we may combine Definitions R4 and R5 as follows:

**Definition R6.** *A $b$-ary sequence $\langle X_n \rangle$ is said to be "random" if, for every effective algorithm that specifies an infinite sequence of distinct nonnegative integers $\langle s_n \rangle$ as a function of $n$ and the values of $X_{s_0}, \dots, X_{s_{n-1}}$, the subsequence $\langle X_{s_n} \rangle$ corresponding to this algorithm is "random" in the sense of Definition R5.*

*A $[0\,..\,1)$ sequence $\langle U_n \rangle$ is said to be "random" if the $b$-ary sequence $\langle \lfloor bU_n \rfloor \rangle$ is "random" for all integers $b \ge 2$.*

The author contends\* that this definition surely meets all reasonable philosophical requirements for randomness, so it provides an answer to the principal question posed in this section.

### D. Existence of random sequences.

We have seen that Definition R3 is too strong, in the sense that no sequence can satisfy that definition; and the formulation of Definitions R4, R5, and R6 above was carried out in an attempt to recapture the essential characteristics of Definition R3. In order to show that Definition R6 is not overly restrictive, it is still necessary for us to prove that sequences satisfying all these conditions exist. Intuitively, we feel quite sure that there is no problem, because we believe that a truly random sequence exists and satisfies R6; but a proof is really necessary to show that the definition is consistent.

An interesting method for constructing sequences satisfying Definition R5 has been found by A. Wald, starting with a very simple 1-distributed sequence.

**Lemma T.** *Let the sequence of real numbers $\langle V_n \rangle$ be defined in terms of the binary system as follows:*

$$\begin{aligned}
V_0 &= 0, \qquad V_1 = .1, \qquad V_2 = .01, \qquad V_3 = .11, \qquad V_4 = .001, \qquad \dots \\
V_n &= .c_r \dots c_1 1 \qquad \text{if } n = 2^r + c_1 2^{r-1} + \cdots + c_r.
\end{aligned} \tag{29}$$

*Let $I_{b_1 \dots b_r}$ denote the set of all real numbers in $[0\,..\,1)$ whose binary representation begins with $0.b_1 \dots b_r$; thus*

$$I_{b_1 \dots b_r} = \bigl[(0.b_1 \dots b_r)_2 \,..\, (0.b_1 \dots b_r)_2 + 2^{-r}\bigr). \tag{30}$$

*Then if $\nu(n)$ denotes the number of $V_k$ in $I_{b_1 \dots b_r}$ for $0 \le k < n$, we have*

$$\bigl|\nu(n)/n - 2^{-r}\bigr| \le 1/n. \tag{31}$$

*Proof.* Since $\nu(n)$ is the number of $k$ for which $k \bmod 2^r = (b_r \dots b_1)_2$, we have $\nu(n) = t$ or $t + 1$ when $\lfloor n/2^r \rfloor = t$. Hence $\bigl|\nu(n) - n/2^r\bigr| \le 1$. $\blacksquare$

It follows from (31) that the sequence $\langle \lfloor 2^r V_n \rfloor \rangle$ is an equidistributed $2^r$-ary sequence; hence by Theorem A, $\langle V_n \rangle$ is an equidistributed $[0\,..\,1)$ sequence. Indeed, it is pretty clear that $\langle V_n \rangle$ is about as equidistributed as a $[0\,..\,1)$ sequence can be. (For further discussion of this and related sequences, see J. G.

> \* At least, he made such a contention when originally preparing this material in 1966.

<!-- [Vol. 2 | Book Page 164 | PDF Page 176] -->

van der Corput, *Proc. Koninklijke Nederl. Akad. Wetenschappen* **38** (1935), 813–821, 1058–1066; J. H. Halton, *Numerische Math.* **2** (1960), 84–90, 196; S. Haber, *J. Research National Bur. Standards* **B70** (1966), 127–136; R. Béjian and H. Faure, *Comptes Rendus Acad. Sci. Paris* **A285** (1977), 313–316; H. Faure, *J. Number Theory* **22** (1986), 4–20; S. Tezuka, *ACM Trans. Modeling and Comp. Simul.* **3** (1993), 99–107. L. H. Ramshaw has shown that the sequence $\langle \phi n \bmod 1 \rangle$ is slightly more equally distributed than $\langle V_n \rangle$; see *J. Number Theory* **13** (1981), 138–175.)

Now let $\mathcal{R}_1, \mathcal{R}_2, \dots$ be infinitely many subsequence rules; we seek a sequence $\langle U_n \rangle$ for which all the infinite subsequences $\langle U_n \rangle\mathcal{R}_j$ are equidistributed.

**Algorithm W** (*Wald sequence*). Given an infinite sequence of subsequence rules $\mathcal{R}_1, \mathcal{R}_2, \dots$ that define subsequences of $[0\,..\,1)$ sequences of rational numbers, this procedure defines a $[0\,..\,1)$ sequence $\langle U_n \rangle$. The computation involves infinitely many auxiliary variables $C[a_1, \dots, a_r]$, where $r \ge 1$ and where $a_j = 0$ or 1 for $1 \le j \le r$. These variables are initially all zero.

- **W1.** [Initialize $n$.] Set $n \leftarrow 0$.
- **W2.** [Initialize $r$.] Set $r \leftarrow 1$.
- **W3.** [Test $\mathcal{R}_r$.] If the element $U_n$ is to be in the subsequence defined by $\mathcal{R}_r$, based on the values of $U_k$ for $0 \le k < n$, set $a_r \leftarrow 1$; otherwise set $a_r \leftarrow 0$.
- **W4.** [Is case $[a_1, \dots, a_r]$ unfinished?] If $C[a_1, \dots, a_r] < 3 \cdot 4^{r-1}$, go to W6.
- **W5.** [Increase $r$.] Set $r \leftarrow r + 1$ and return to W3.
- **W6.** [Set $U_n$.] Increase the value of $C[a_1, \dots, a_r]$ by 1 and let $k$ be its new value. Set $U_n \leftarrow V_k$, where $V_k$ is defined in Lemma T above.
- **W7.** [Advance $n$.] Increase $n$ by 1 and return to W2. $\blacksquare$

Strictly speaking, this is not an algorithm, since it doesn't terminate; but we could of course easily modify the procedure to make it stop when $n$ reaches a given value. In order to grasp the idea of the construction, the reader is advised to try it out manually, replacing the number $3 \cdot 4^{r-1}$ of step W4 by $2^r$ during this exercise.

Algorithm W is not meant to be a practical source of random numbers. It is intended to serve only a theoretical purpose:

**Theorem W.** *Let $\langle U_n \rangle$ be the sequence of rational numbers defined by Algorithm W, and let $k$ be a positive integer. If the subsequence $\langle U_n \rangle\mathcal{R}_k$ is infinite, it is 1-distributed.*

*Proof.* Let $A[a_1, \dots, a_r]$ denote the (possibly empty) subsequence of $\langle U_n \rangle$ containing precisely those elements $U_n$ that, for all $j \le r$, belong to subsequence $\langle U_n \rangle\mathcal{R}_j$ if $a_j = 1$ and do not belong to subsequence $\langle U_n \rangle\mathcal{R}_j$ if $a_j = 0$.

It suffices to prove, for all $r \ge 1$ and all pairs of binary numbers $a_1 \dots a_r$ and $b_1 \dots b_r$, that $\Pr(U_n \in I_{b_1 \dots b_r}) = 2^{-r}$ with respect to the subsequence $A[a_1, \dots, a_r]$, whenever the latter is infinite. (See Eq. (30).) For if $r \ge k$, the infinite sequence $\langle U_n \rangle\mathcal{R}_k$ is the finite union of the disjoint subsequences

<!-- [Vol. 2 | Book Page 165 | PDF Page 177] -->

$A[a_1, \dots, a_r]$ for $a_k = 1$ and $a_j = 0$ or 1 for $1 \le j \le r$, $j \ne k$; and it follows that $\Pr(U_n \in I_{b_1 \dots b_r}) = 2^{-r}$ with respect to $\langle U_n \rangle\mathcal{R}_k$. (See exercise 33.) This is enough to show that the sequence is 1-distributed, by Theorem A.

Let $B[a_1, \dots, a_r]$ denote the subsequence of $\langle U_n \rangle$ that consists of the values for those $n$ in which $C[a_1, \dots, a_r]$ is increased by one in step W6 of the algorithm. By the algorithm, $B[a_1, \dots, a_r]$ is a finite sequence with at most $3 \cdot 4^{r-1}$ elements. All but a finite number of the members of $A[a_1, \dots, a_r]$ come from the subsequences $B[a_1, \dots, a_r, \dots, a_t]$, where $a_j = 0$ or 1 for $r < j \le t$.

Now assume that $A[a_1, \dots, a_r]$ is infinite, and let $A[a_1, \dots, a_r] = \langle U_{s_n} \rangle$, where $s_0 < s_1 < s_2 < \cdots\,$. If $N$ is a large integer, with $4^r \le 4^q < N \le 4^{q+1}$, it follows that the number of values of $k < N$ for which $U_{s_k}$ is in $I_{b_1 \dots b_r}$ is (except for finitely many elements at the beginning of the subsequence)

$$\nu(N) = \nu(N_1) + \cdots + \nu(N_m).$$

Here $m$ is the number of subsequences $B[a_1, \dots, a_t]$ listed above in which $U_{s_k}$ appears for some $k < N$; $N_j$ is the number of values of $k$ with $U_{s_k}$ in the corresponding subsequence; and $\nu(N_j)$ is the number of such values that are also in $I_{b_1 \dots b_r}$. Therefore by Lemma T,

$$\begin{aligned}
\bigl|\nu(N) - 2^{-r}N\bigr| &= \bigl|\nu(N_1) - 2^{-r}N_1 + \cdots + \nu(N_m) - 2^{-r}N_m\bigr| \\
&\le \bigl|\nu(N_1) - 2^{-r}N_1\bigr| + \cdots + \bigl|\nu(N_m) - 2^{-r}N_m\bigr| \\
&\le m \le 1 + 2 + 4 + \cdots + 2^{q-r+1} < 2^{q+1}.
\end{aligned}$$

The inequality on $m$ follows here from the fact that, by our choice of $N$, the element $U_{s_N}$ is in $B[a_1, \dots, a_t]$ for some $t \le q + 1$.

We have proved that $\bigl|\nu(N)/N - 2^{-r}\bigr| \le 2^{q+1}/N < 2/\sqrt{N}$. $\blacksquare$

To show finally that sequences satisfying Definition R5 exist, we note first that if $\langle U_n \rangle$ is a $[0\,..\,1)$ sequence of rational numbers and if $\mathcal{R}$ is a computable subsequence rule for a $b$-ary sequence, we can make $\mathcal{R}$ into a computable subsequence rule $\mathcal{R}'$ for $\langle U_n \rangle$ by letting $f'_n(x_1, \dots, x_n)$ in $\mathcal{R}'$ equal $f_n(\lfloor bx_1 \rfloor, \dots, \lfloor bx_n \rfloor)$ in $\mathcal{R}$. If the $[0\,..\,1)$ sequence $\langle U_n \rangle\mathcal{R}'$ is equidistributed, so is the $b$-ary sequence $\langle \lfloor bU_n \rfloor \rangle\mathcal{R}$. Now the set of all computable subsequence rules for $b$-ary sequences, for all values of $b$, is countable (since only countably many effective algorithms are possible), so they may be listed in some sequence $\mathcal{R}_1, \mathcal{R}_2, \dots$; therefore Algorithm W defines a $[0\,..\,1)$ sequence that is random in the sense of Definition R5.

This brings us to a somewhat paradoxical situation. As we mentioned earlier, no effective algorithm can define a sequence that satisfies Definition R4, and for the same reason there is no effective algorithm that defines a sequence satisfying Definition R5. A proof of the existence of such random sequences is necessarily nonconstructive; how then can Algorithm W construct such a sequence?

There is no contradiction here; we have merely stumbled on the fact that the set of all effective algorithms cannot be enumerated by an effective algorithm. In other words, there is no effective algorithm to select the $j$th computable

<!-- [Vol. 2 | Book Page 166 | PDF Page 178] -->

subsequence rule $\mathcal{R}_j$; this happens because there is no effective algorithm to determine if a computational method ever terminates. But important large classes of algorithms *can* be systematically enumerated; thus, for example, Algorithm W shows that it is possible to construct, with an effective algorithm, a sequence that satisfies Definition R5 if we restrict consideration to subsequence rules that are "primitive recursive."

By modifying step W6 of Algorithm W, so that it sets $U_n \leftarrow V_{k+t}$ instead of $V_k$, where $t$ is any nonnegative integer depending on $a_1, \dots, a_r$, we can show that there are *uncountably* many $[0\,..\,1)$ sequences satisfying Definition R5.

The following theorem shows still another way to prove the existence of uncountably many random sequences, using a less direct argument based on measure theory, even if the strong definition R6 is used:

**Theorem M.** *Let the real number $x$, $0 \le x < 1$, correspond to the binary sequence $\langle X_n \rangle$ if the binary representation of $x$ is $(0.X_0 X_1 \dots)_2$. Under this correspondence, almost all $x$ correspond to binary sequences that are random in the sense of Definition R6.* (In other words, the set of all real $x$ that correspond to a binary sequence that is nonrandom by Definition R6 has measure zero.)

*Proof.* Let $\mathcal{S}$ be an effective algorithm that determines an infinite sequence of distinct nonnegative integers $\langle s_n \rangle$, where the choice of $s_n$ depends only on $n$ and $X_{s_k}$ for $0 \le k < n$; and let $\mathcal{R}$ be a computable subsequence rule. Then any binary sequence $\langle X_n \rangle$ leads to a subsequence $\langle X_{s_n} \rangle\mathcal{R}$, and Definition R6 says this subsequence must either be finite or 1-distributed. It suffices to prove that for fixed $\mathcal{R}$ and $\mathcal{S}$ the set $N(\mathcal{R}, \mathcal{S})$ of all real $x$ corresponding to $\langle X_n \rangle$, such that $\langle X_{s_n} \rangle\mathcal{R}$ is infinite and not 1-distributed, has measure zero. For $x$ has a nonrandom binary representation if and only if $x$ is in $\bigcup N(\mathcal{R}, \mathcal{S})$, taken over the countably many choices of $\mathcal{R}$ and $\mathcal{S}$.

Therefore let $\mathcal{R}$ and $\mathcal{S}$ be fixed. Consider the set $T(a_1 a_2 \dots a_r)$ defined for all binary numbers $a_1 a_2 \dots a_r$ as the set of all $x$ corresponding to $\langle X_n \rangle$, such that $\langle X_{s_n} \rangle\mathcal{R}$ has $\ge r$ elements whose first $r$ elements are respectively equal to $a_1, a_2, \dots, a_r$. Our first result is that

$$T(a_1 a_2 \dots a_r) \text{ has measure } \le 2^{-r}. \tag{32}$$

To prove this, we start by observing that $T(a_1 a_2 \dots a_r)$ is a measurable set: Each element of $T(a_1 a_2 \dots a_r)$ is a real number $x = (0.X_0 X_1 \dots)_2$ for which there exists an integer $m$ such that algorithm $\mathcal{S}$ determines distinct values $s_0, s_1, \dots, s_m$, and rule $\mathcal{R}$ determines a subsequence of $X_{s_0}, X_{s_1}, \dots, X_{s_m}$ such that $X_{s_m}$ is the $r$th element of this subsequence. The set of all real $y = (0.Y_0 Y_1 \dots)_2$ such that $Y_{s_k} = X_{s_k}$ for $0 \le k \le m$ also belongs to $T(a_1 a_2 \dots a_r)$, and this is a measurable set consisting of the finite union of dyadic subintervals $I_{b_1 \dots b_t}$. Since there are only countably many such dyadic intervals, we see that $T(a_1 a_2 \dots a_r)$ is a countable union of dyadic intervals, and it is therefore measurable. Furthermore, this argument can be extended to show that the measure of $T(a_1 \dots a_{r-1} 0)$ equals the measure of $T(a_1 \dots a_{r-1} 1)$, since the latter is a union of dyadic intervals


<!-- [Vol. 2 | Book Page 167 | PDF Page 179] -->

obtained from the former by requiring that $Y_{s_k} = X_{s_k}$ for $0 \le k < m$ and $Y_{s_m} \ne X_{s_m}$. Now since

$$T(a_1 \dots a_{r-1} 0) \cup T(a_1 \dots a_{r-1} 1) \subseteq T(a_1 \dots a_{r-1}),$$

the measure of $T(a_1 a_2 \dots a_r)$ is at most one-half the measure of $T(a_1 \dots a_{r-1})$. The inequality (32) follows by induction on $r$.

Now that (32) has been established, the remainder of the proof is essentially to show that the binary representations of almost all real numbers are equidistributed. For $0 < \epsilon < 1$, let $B(r, \epsilon)$ be $\bigcup T(a_1 \dots a_r)$, where the union is taken over all binary strings $a_1 \dots a_r$ for which the number $\nu(r)$ of ones among $a_1 \dots a_r$ satisfies

$$\bigl|\nu(r) - \tfrac{1}{2}r\bigr| \ge \epsilon r.$$

The number of such binary strings is $C(r, \epsilon) = \sum \binom{r}{k}$ summed over all values of $k$ with $\bigl|k - \frac{1}{2}r\bigr| \ge \epsilon r$. Exercise 1.2.10–21 proves that $C(r, \epsilon) \le 2^{r+1} e^{-\epsilon^2 r}$; hence by (32),

$$B(r, \epsilon) \text{ has measure } \le 2^{-r} C(r, \epsilon) \le 2 e^{-\epsilon^2 r}. \tag{33}$$

The next step is to define

$$B^*(r, \epsilon) = B(r, \epsilon) \cup B(r + 1, \epsilon) \cup B(r + 2, \epsilon) \cup \cdots\,.$$

The measure of $B^*(r, \epsilon)$ is at most $\sum_{k \ge r} 2 e^{-\epsilon^2 k}$, and this is the remainder of a convergent series, so

$$\lim_{r \to \infty} \bigl(\text{measure of } B^*(r, \epsilon)\bigr) = 0. \tag{34}$$

Now if $x$ is a real number whose binary expansion $(0.X_0 X_1 \dots)_2$ leads to an infinite sequence $\langle X_{s_n} \rangle\mathcal{R}$ that is not 1-distributed, and if $\nu(r)$ denotes the number of ones in the first $r$ elements of the latter sequence, then

$$\bigl|\nu(r)/r - \tfrac{1}{2}\bigr| \ge \epsilon,$$

for some $\epsilon > 0$ and infinitely many $r$. This means $x$ is in $B^*(r, \epsilon)$ for all $r$. So finally we find that

$$N(\mathcal{R}, \mathcal{S}) = \bigcup_{t \ge 2} \bigcap_{r \ge 1} B^*(r, 1/t);$$

and, by (34), $\bigcap_{r \ge 1} B^*(r, 1/t)$ has measure zero for all $t$. Hence $N(\mathcal{R}, \mathcal{S})$ has measure zero. $\blacksquare$

From the existence of *binary* sequences satisfying Definition R6, we can show the existence of $[0\,..\,1)$ sequences that are random in this sense. For details, see exercise 36. The consistency of Definition R6 is thereby established.

### E. Random finite sequences.

An argument was given above to indicate that it is impossible to define the concept of randomness for finite sequences: Any given finite sequence is as likely as any other. Still, nearly everyone would agree that the sequence 011101001 is "more random" than 101010101, and even the latter sequence is "more random" than 000000000. Although it is true that truly

<!-- [Vol. 2 | Book Page 168 | PDF Page 180] -->

random sequences will exhibit locally nonrandom behavior, we would expect such behavior only in a long finite sequence, not in a short one.

Several ways to define the randomness of a finite sequence have been proposed, and only a few of the ideas will be sketched here. For simplicity, we shall restrict our consideration to the case of $b$-ary sequences.

Given a $b$-ary sequence $X_0, X_1, \dots, X_{N-1}$, we can say that

$$\Pr\bigl(S(n)\bigr) \approx p, \qquad \text{if }\; \bigl|\nu(N)/N - p\bigr| \le 1/\sqrt{N}, \tag{35}$$

where $\nu(n)$ is the quantity appearing in Definition A at the beginning of this section. The sequence above can be called "$k$-distributed" if

$$\Pr(X_n X_{n+1} \dots X_{n+k-1} = x_1 x_2 \dots x_k) \approx 1/b^k \tag{36}$$

for all $b$-ary numbers $x_1 x_2 \dots x_k$. (Compare with Definition D. Unfortunately a sequence might turn out to be $k$-distributed by this new definition when it is not $(k - 1)$-distributed.)

A definition of randomness may now be given analogous to Definition R1, as follows:

**Definition Q1.** *A $b$-ary sequence of length $N$ is "random" if it is $k$-distributed (in the sense above) for all positive integers $k \le \log_b N$.*

According to this definition, for example, there are 178 nonrandom binary sequences of length 11:

```text
00000001111   10000000111   11000000011   11100000001   11110000000
00000001110   10000000110   11000000010   11100000000   11010000000
00000001101   10000000101   11000000001   10100000001   10110000000
00000001011   10000000011   01000000011   01100000001   01110000000
00000000111
```

plus `01010101010` and all sequences with nine or more zeros, plus all sequences obtained from the preceding sequences by interchanging ones and zeros.

Similarly, we can formulate a definition for finite sequences analogous to Definition R6. Let $\mathbf{A}$ be a set of algorithms, each of which is a selection-and-choice procedure that gives a subsequence $\langle X_{s_n} \rangle\mathcal{R}$ as in the proof of Theorem M.

**Definition Q2.** *The $b$-ary sequence $X_0, X_1, \dots, X_{N-1}$ is $(n, \epsilon)$-random with respect to a set of algorithms $\mathbf{A}$, if for every subsequence $X_{t_1}, X_{t_2}, \dots, X_{t_m}$ determined by an algorithm of $\mathbf{A}$ we have either $m < n$ or*

$$\biggl|\frac{1}{m} \nu_a(X_{t_1}, \dots, X_{t_m}) - \frac{1}{b}\biggr| \le \epsilon \qquad \text{for } 0 \le a < b.$$

*Here $\nu_a(x_1, \dots, x_m)$ is the number of $a$'s in the sequence $x_1, \dots, x_m$.*

(In other words, every sufficiently long subsequence determined by an algorithm of $\mathbf{A}$ must be approximately equidistributed.) The basic idea in this case is to let $\mathbf{A}$ be a set of "simple" algorithms; the number (and the complexity) of the algorithms in $\mathbf{A}$ can grow as $N$ grows.

<!-- [Vol. 2 | Book Page 169 | PDF Page 181] -->

As an example of Definition Q2, let us consider binary sequences, and let $\mathbf{A}$ be just the following four algorithms:

- **a)** Take the whole sequence.
- **b)** Take alternate terms of the sequence, starting with the first.
- **c)** Take the terms of the sequence following a zero.
- **d)** Take the terms of the sequence following a one.

Now a sequence $X_0, X_1, \dots, X_7$ is $(4, \frac{1}{8})$-random with respect to $\mathbf{A}$ if:

- by **(a)**, $\bigl|\frac{1}{8}(X_0 + X_1 + \cdots + X_7) - \frac{1}{2}\bigr| \le \frac{1}{8}$, that is, if there are 3, 4, or 5 ones;
- by **(b)**, $\bigl|\frac{1}{4}(X_0 + X_2 + X_4 + X_6) - \frac{1}{2}\bigr| \le \frac{1}{8}$, that is, if there are exactly 2 ones in even-numbered positions;
- by **(c)**, there are three possibilities depending on how many zeros occupy positions $X_0, \dots, X_6$: If there are 2 or 3 zeros here, there is no condition to test (since $n = 4$); if there are 4 zeros, they must respectively be followed by two zeros and two ones; and if there are 5 zeros, they must respectively be followed by two or three zeros;
- by **(d)**, we get conditions similar to those implied by (c).

It turns out that only the following binary sequences of length 8 are $(4, \frac{1}{8})$-random with respect to these rules:

```text
00001011   00101001   01001110   01101000
00011010   00101100   01011011   01101100
00011011   00110010   01011110   01101101
00100011   00110011   01100010   01110010
00100110   00110110   01100011   01110110
00100111   00111001   01100110
```

plus those obtained by interchanging 0 and 1 consistently.

It is clear that we could make the set of algorithms so large that no sequences satisfy the definition, when $n$ and $\epsilon$ are reasonably small. A. N. Kolmogorov has proved that an $(n, \epsilon)$-random binary sequence *will* always exist, for any given $N$, if the number of algorithms in $\mathbf{A}$ does not exceed

$$\tfrac{1}{2} e^{2n\epsilon^2(1-\epsilon)}. \tag{37}$$

This result is not nearly strong enough to show that sequences satisfying Definition Q1 will exist, but the latter can be constructed efficiently using the procedure of Rees in exercise 3.2.2–21. A generalized spectral test, based on discrete Fourier transforms, can be used to test how well a sequence measures up to Definition Q1 [see A. Compagner, *Physical Rev.* **E52** (1995), 5634–5645].

Still another interesting approach to a definition of randomness has been taken by Per Martin-Löf [*Information and Control* **9** (1966), 602–619]. Given a finite $b$-ary sequence $X_1, \dots, X_N$, let $l(X_1, \dots, X_N)$ be the length of the shortest Turing machine program that generates this sequence. (Alternatively, we could use other classes of effective algorithms, such as those discussed in Section 1.1.) Then $l(X_1, \dots, X_N)$ is a measure of the "patternlessness" of

<!-- [Vol. 2 | Book Page 170 | PDF Page 182] -->

the sequence, and we may equate this idea with randomness. The sequences of length $N$ that maximize $l(X_1, \dots, X_N)$ may be called random. (From the standpoint of practical random number generation by computer, this is, of course, the worst definition of "randomness" that can be imagined!)

Essentially the same definition of randomness was given independently by G. Chaitin at about the same time; see *JACM* **16** (1969), 145–159. It is interesting to note that even though this definition makes no reference to equidistribution properties as our other definitions have, Martin-Löf and Chaitin have proved that random sequences of this type also have the expected equidistribution properties. In fact, Martin-Löf has demonstrated that such sequences satisfy *all* computable statistical tests for randomness, in an appropriate sense.

For further developments in the definition of random finite sequences, see A. K. Zvonkin and L. A. Levin, *Uspekhi Mat. Nauk* **25**, 6 (November 1970), 85–127 [English translation in *Russian Math. Surveys* **25**, 6 (November 1970), 83–124]; L. A. Levin, *Doklady Akad. Nauk SSSR* **212** (1973), 548–550; L. A. Levin, *Information and Control* **61** (1984), 15–37.

### F. Pseudorandom numbers.

It is comforting from a theoretical standpoint to know that random finite sequences of various flavors exist, but such theorems don't answer the questions faced by real-world programmers. More recent developments have led to a more relevant theory, based on the study of *sets* of finite sequences. More precisely, we consider *multisets* in which sequences may appear more than once.

Let $S$ be a multiset containing bit strings (binary sequences) of length $N$; we call $S$ an *$N$-source*. Let $\$_N$ denote the special $N$-source that contains all $2^N$ possible $N$-bit strings. Each element of $S$ represents a sequence that we might use as a source of pseudorandom bits; choosing different "seed" values leads to different elements of $S$. For example, $S$ might be

$$\{B_1 B_2 \dots B_N \mid B_j \text{ is the most significant bit of } X_j\} \tag{38}$$

in the linear congruential sequence defined by $X_{j+1} = (aX_j + c) \bmod 2^e$, where there is one string $B_1 B_2 \dots B_N$ for each of the $2^e$ starting values $X_0$.

The basic idea of pseudorandom sequences, as we have seen throughout this chapter, is to get $N$ bits that appear to be random, although we rely only on a few "truly random" bits when we choose the seed value. In the example just considered, we need $e$ truly random bits to select $X_0$; in general, selecting a member of $S$ amounts to using $\lg |S|$ truly random bits, after which we proceed deterministically. If $N = 10^6$ and $|S| = 2^{32}$, we are getting more than 30,000 "apparently random" bits for each truly random bit expended. With $\$_N$ instead of $S$, we get no such amplification, because $\lg |\$_N| = N$.

What does it mean to be "apparently random"? A. C. Yao proposed a good definition in 1982: Consider any algorithm $A$ that looks at a bit string $B = B_1 \dots B_N$ and outputs the value $A(B) = 0$ or 1. We may think of $A$ as a test for randomness; for example, $A$ might compute the distribution of runs of consecutive 0s and 1s, outputting 1 if the run lengths differ significantly from

<!-- [Vol. 2 | Book Page 171 | PDF Page 183] -->

the expected distribution. Whatever $A$ does, we can consider the probability $P(A, S)$ that $A(B) = 1$ when $B$ is a randomly chosen element of $S$, and we can compare it to the probability $P(A, \$_N)$ that $A(B) = 1$ when $B$ is a truly random bit string of length $N$. If $P(A, S)$ is extremely close to $P(A, \$_N)$ for all statistical tests $A$, we cannot tell the difference between the sequences of $S$ and truly random binary sequences.

**Definition P.** *We say that an $N$-source $S$ passes statistical test $A$ with tolerance $\epsilon$ if $\bigl|P(A, S) - P(A, \$_N)\bigr| < \epsilon$. It fails the test if $\bigl|P(A, S) - P(A, \$_N)\bigr| \ge \epsilon$.*

The algorithm $A$ need not be designed by statisticians. *Any* algorithm can be considered a statistical test for randomness, according to Definition P. We allow $A$ to flip coins (that is, to use truly random bits) as it performs its calculations. The only requirement is that $A$ must output 0 or 1.

Well, actually there is another requirement: We insist that $A$ must deliver its output in a reasonable time, at least on the average. We're not interested in algorithms that will take many years to run, because we will never notice any disparities between $S$ and $\$_N$ if our computers cannot detect them during our lifetime. The sequences of $S$ contain only $\lg |S|$ bits of information, so there surely are algorithms that will eventually detect the redundancy; but we don't care, as long as $S$ is able to pass all the tests that really matter.

These qualitative ideas can be quantified, as we will now see. The theory is rather subtle, but it is sufficiently beautiful and important that readers who take the time to study the details carefully will be amply rewarded.

In the following discussion, the *running time* $T(A)$ of an algorithm $A$ on $N$-bit strings is defined to be the maximum of the expected number of steps needed to output $A(B)$, maximized over all $B \in \$_N$; the expected number is averaged over all coin flips made by the algorithm.

The first step in our quantitative analysis is to show that we may restrict the tests to be of a very special kind. Let $A_k$ be an algorithm that depends only on the first $k$ bits of the input string $B = B_1 \dots B_N$, where $0 \le k < N$, and let $A_k^P(B) = \bigl(A_k(B) + B_{k+1} + 1\bigr) \bmod 2$. Thus $A_k^P$ outputs 1 if and only if $A_k$ has successfully predicted $B_{k+1}$; we call $A_k^P$ a *prediction test*.

**Lemma P1.** *Let $S$ be an $N$-source. If $S$ fails test $A$ with tolerance $\epsilon$, there is an integer $k \in \{0, 1, \dots, N - 1\}$ and a prediction test $A_k^P$ with $T(A_k^P) \le T(A) + O(N)$ such that $S$ fails $A_k^P$ with tolerance $\epsilon/N$.*

*Proof.* By complementing the output of $A$, if necessary, we may assume that $P(A, S) - P(A, \$_N) \ge \epsilon$. Consider the algorithms $F_k$ that begin by flipping $N - k$ coins and replacing $B_{k+1} \dots B_N$ by random bits $B'_{k+1} \dots B'_N$ before executing $A$. Algorithm $F_N$ is the same as $A$, while $F_0$ acts on $S$ as if $A$ were acting on $\$_N$. Let $p_k = P(F_k, S)$. Since $\sum_{k=0}^{N-1} (p_{k+1} - p_k) = p_N - p_0 = P(A, S) - P(A, \$_N) \ge \epsilon$, there is some $k$ such that $p_{k+1} - p_k \ge \epsilon/N$.

Let $A_k^P$ be the algorithm that performs the computations of $F_k$ and predicts the value $\bigl(F_k(B) + B'_{k+1} + 1\bigr) \bmod 2$; in other words, it outputs

$$A_k^P(B) = \bigl(F_k(B) + B_{k+1} + B'_{k+1}\bigr) \bmod 2. \tag{39}$$

<!-- [Vol. 2 | Book Page 172 | PDF Page 184] -->

A careful analysis of probabilities shows that $P(A_k^P, S) - P(A_k^P, \$_N) = p_{k+1} - p_k$. (See exercise 40.) $\blacksquare$

Most $N$-sources $S$ of practical interest are *shift-symmetric* in the sense that every substring $B_1 \dots B_k$, $B_2 \dots B_{k+1}$, $\dots$, $B_{N-k+1} \dots B_N$ of length $k$ has the same probability distribution. This holds, for example, when $S$ corresponds to a linear congruential sequence as in (38). In such cases we can improve on Lemma P1 by taking $k = N - 1$:

**Lemma P2.** *If $S$ is a shift-symmetric $N$-source that fails test $A$ with tolerance $\epsilon$, there is an algorithm $A'$ with $T(A') \le T(A) + O(N)$ that predicts $B_N$ from $B_1 \dots B_{N-1}$ with probability at least $\frac{1}{2} + \epsilon/N$.*

*Proof.* If $P(A, S) > P(A, \$_N)$, let $A'$ be the $A_k^P$ in the proof of Lemma P1, but applied to $B_{N-k} \dots B_{N-1} 0 \dots 0$ instead of $B_1 \dots B_N$. Then $A'$ has the same average behavior, because of shift-symmetry. If $P(A, S) < P(A, \$_N)$, let $A'$ be $1 - A_k^P$ in the same fashion. Clearly $P(A', \$_N) = \frac{1}{2}$. $\blacksquare$

Now let's specialize $S$ even more, by supposing that each of the sequences $B_1 B_2 \dots B_N$ has the form $f\bigl(g(X_0)\bigr) f\bigl(g(g(X_0))\bigr) \dots f\bigl(g^{[N]}(X_0)\bigr)$ as $X_0$ ranges over some set $X$, where $g$ is a permutation of $X$ and $f(x)$ is 0 or 1 for all $x \in X$. Our linear congruential example satisfies this restriction, with $X = \{0, 1, \dots, 2^e - 1\}$, $g(x) = (ax + c) \bmod 2^e$, and $f(x) = \text{most significant bit of } x$. Such $N$-sources will be called *iterative*.

**Lemma P3.** *If $S$ is an iterative $N$-source that fails test $A$ with tolerance $\epsilon$, there is an algorithm $A'$ with $T(A') \le T(A) + O(N)$ that predicts $B_1$ from $B_2 \dots B_N$ with probability at least $\frac{1}{2} + \epsilon/N$.*

*Proof.* An iterative $N$-source is shift-symmetric, and so is its reflection $S^R = \{B_N \dots B_1 \mid B_1 \dots B_N \in S\}$. Therefore Lemma P2 applies to $S^R$. $\blacksquare$

The permutation $g(x) = (ax + c) \bmod 2^e$ is easy to invert, in the sense that we can determine $x$ from $g(x)$ whenever $a$ is odd. But many easily computed permutation functions are "one-way" — hard to invert — and we will see that this makes them provably good sources of pseudorandom numbers.

**Lemma P4.** *Let $S$ be an iterative $N$-source corresponding to $f$, $g$, and $X$. If $S$ fails test $A$ with tolerance $\epsilon$, there is an algorithm $G$ that correctly guesses $f(x)$, given $g(x)$, with probability $\ge \frac{1}{2} + \epsilon/N$, when $x$ is a random element of $X$. The running time $T(G)$ is at most $T(A) + O(N)\bigl(T(f) + T(g)\bigr)$.*

*Proof.* Given $y = g(x)$, the desired algorithm $G$ computes $B_2 = f\bigl(g(x)\bigr)$, $B_3 = f\bigl(g(g(x))\bigr)$, $\dots$, $B_N = f\bigl(g^{[N-1]}(x)\bigr)$ and applies the algorithm $A'$ of Lemma P3. It guesses $f(x) = B_1$ with probability $\ge \frac{1}{2} + \epsilon/N$, because $g$ is a permutation of $X$, and $B_1 \dots B_N$ is the element of $S$ corresponding to the seed value $X_0$ for which we have $g(X_0) = x$. $\blacksquare$

In order to use Lemma P4, we need to amplify the ability to guess a single bit $f(x)$ to an ability to guess $x$ itself, given only the value of $g(x)$. There is


<!-- [Vol. 2 | Book Page 173 | PDF Page 185] -->

a nice general way to do this, using the properties of Boolean functions, if we extend $S$ so that many different functions $f(x)$ need to be guessed. (However, the method is somewhat technical, so the first-time reader may want to skip down to Theorem G before looking closely at the details that follow.)

Suppose $G(z_1 \dots z_R)$ is a binary-valued function on $R$-bit strings that is good at guessing a function of the form $f(z_1 \dots z_R) = (x_1 z_1 + \cdots + x_R z_R) \bmod 2$ for some fixed $x = x_1 \dots x_R$. It is convenient to measure the success of $G$ by computing the expected value

$$s = \operatorname{E}\bigl((-1)^{G(z_1 \dots z_R) + x_1 z_1 + \cdots + x_R z_R}\bigr), \tag{40}$$

averaged over all possibilities for $z_1 \dots z_R$. This is the sum of correct guesses minus incorrect guesses, divided by $2^R$; so if $p$ is the probability that $G$ is correct, we have $s = p - (1 - p)$, or $p = \frac{1}{2} + \frac{1}{2}s$.

For example, suppose $R = 4$ and $G(z_1 z_2 z_3 z_4) = [z_1 \ne z_2][z_3 + z_4 < 2]$. This function has success rate $s = \frac{3}{4}$ (and $p = \frac{7}{8}$) if $x = 1100$, because it equals $x \cdot z \bmod 2 = (z_1 + z_2) \bmod 2$ for all 4-bit strings $z$ except 0111 or 1011. It also has success rate $\frac{1}{4}$ when $x = 0000$, 0001, 1101, or 1110; so there are five plausible possibilities for $x$. The other eleven $x$'s make $s \le 0$.

The following algorithm magically discovers $x$ in most cases when $G$ is a successful guesser in the sense just described. More precisely, the algorithm constructs a short list that has a good chance of containing $x$.

**Algorithm L** (*Amplification of linear guesses*). Given a binary-valued function $G(z_1 \dots z_R)$ and a positive integer $k$, this algorithm outputs a list of $2^k$ binary sequences $x = x_1 \dots x_R$ with the property that $x$ is likely to be output when $G(z_1 \dots z_R)$ is a good approximation to the function $(x_1 z_1 + \cdots + x_R z_R) \bmod 2$.

- **L1.** [Construct a random matrix.] Generate random bits $B_{ij}$ for $1 \le i \le k$ and $1 \le j \le R$.
- **L2.** [Compute signs.] For $1 \le i \le R$, and for all bit strings $b = b_1 \dots b_k$, compute
  $$h_i(b) = \sum_{c \ne 0} (-1)^{b \cdot c + G(cB + e_i)} \tag{41}$$
  where $e_i$ is the $R$-bit string $0 \dots 010 \dots 0$ having 1 in position $i$, and where $cB$ is the string $d_1 \dots d_R$ with $d_j = (B_{1j} c_1 + \cdots + B_{kj} c_k) \bmod 2$. (In other words the binary vector $c_1 \dots c_k$ is multiplied by the $k \times R$ binary matrix $B$.) The sum is taken over all $2^k - 1$ bit strings $c_1 \dots c_k \ne 0 \dots 0$. It can be evaluated for each $i$ with $k \cdot 2^k$ additions and subtractions, using Yates's method for the Walsh transform; see the remarks following Eq. 4.6.4–(38).
- **L3.** [Output the guesses.] For all $2^k$ choices of $b = b_1 \dots b_k$, output the string $x(b) = [h_1(b) < 0] \dots [h_R(b) < 0]$. $\blacksquare$

To prove that Algorithm L works properly, we must show that a given string $x$ will probably be output whenever it deserves to be. Notice first that if we change $G$ to $G'$, where $G'(z) = \bigl(G(z) + z_j\bigr) \bmod 2$, the original $G(z)$ is a good approximation to $x \cdot z \bmod 2$ if and only if the new $G'(z)$ is a good

<!-- [Vol. 2 | Book Page 174 | PDF Page 186] -->

approximation to $(x + e_j) \cdot z \bmod 2$, where $e_j$ is the unit-vector string defined in step L2. Moreover, if we apply the algorithm to $G'$ instead of $G$, we get

$$h'_i(b) = \sum_{c \ne 0} (-1)^{b \cdot c + G(cB + e_i) + (cB + e_i) \cdot e_j} = (-1)^{\delta_{ij}} h_i\bigl((b + B_j) \bmod 2\bigr),$$

where $B_j$ is column $j$ of $B$. Therefore step L3 outputs the vectors $x'(b) = x\bigl((b + B_j) \bmod 2\bigr) + e_j$, modulo 2. As $b$ runs through all $k$-bit strings, so does $(b + B_j) \bmod 2$, and the effect is to complement bit $j$ of every $x$ in the output.

We need therefore prove only that the vector $x = 0 \dots 0$ is likely to be output whenever $G(z)$ is a good approximation to the constant function 0. We will show, in fact, that $x(0 \dots 0)$ equals $0 \dots 0$ in step L3 with high probability, whenever $G(z)$ is a lot more likely to be 0 than 1 and $k$ is sufficiently large. More precisely, the condition

$$\sum_{c \ne 0} (-1)^{G(cB + e_i)} > 0$$

holds for $1 \le i \le R$ with probability $> \frac{1}{2}$, if $s = \operatorname{E}\bigl((-1)^{G(z)}\bigr)$ is positive when averaged over all $2^R$ possibilities for $z$ and if $k$ is large enough.

The key observation is that, for each fixed $c = c_1 \dots c_k \ne 0 \dots 0$, the string $d = cB$ is uniformly distributed: Every value of $d$ occurs with probability $1/2^R$, because the bits of $B$ are random. Furthermore, when $c \ne c' = c'_1 \dots c'_k$, the strings $d = cB$ and $d' = c'B$ are *independent*: Every value of the pair $(d, d')$ occurs with probability $1/2^{2R}$. Therefore we can argue as in the proof of Chebyshev's inequality that, for any fixed $i$, the sum $\sum_{c \ne 0} (-1)^{G(cB + e_i)}$ is negative with probability at most $1/\bigl((2^k - 1)s^2\bigr)$. (Exercise 42 contains the details.) It follows that $R/\bigl((2^k - 1)s^2\bigr)$ is an upper bound on the probability that $x(0)$ is nonzero in step L3.

**Theorem G.** *If $s = \operatorname{E}\bigl((-1)^{G(z) + x \cdot z}\bigr) > 0$ and $2^k > \lceil 2R/s^2 \rceil$, Algorithm L outputs $x$ with probability $\ge \frac{1}{2}$. The running time is $O(k 2^k R)$ plus the time to make $2^k R$ evaluations of $G$.* $\blacksquare$

Now we are ready to prove that the muddle-square sequence of Eq. 3.2.2–(17) is a good source of (pseudo)random numbers. Suppose $2^{R-1} < M = PQ < 2^R$, where $P$ and $Q$ are prime numbers of the form $4k + 3$ in the respective ranges $2^{(R-2)/2} < P < 2^{(R-1)/2}$, $2^{R/2} < Q < 2^{(R+1)/2}$. We will call $M$ an $R$-bit *Blum integer*, because the importance of such numbers for cryptography was first pointed out by Manuel Blum [*COMPCON* **24** (Spring 1982), 133–137]. Blum originally suggested that $P$ and $Q$ both have $R/2$ bits, but Algorithm 4.5.4D shows that it is better to choose $P$ and $Q$ as stated here so that $Q - P > .29 \times 2^{R/2}$.

Choose $X_0$ at random in the range $0 < X_0 < M$, with $X_0 \perp M$; also let $Z$ be a random $R$-bit mask. We can construct an iterative $N$-source $S$ by letting $X$ be the set of all $(x, z, m)$ that are possibilities for $(X_0, Z, M)$, with the further restriction that $x \equiv a^2 \pmod m$ for some $a$. The function $g(x, z, m) = (x^2 \bmod m, z, m)$ is easily shown to be a permutation of $X$ (see, for example, exercise 4.5.4–35). The function $f(x, z, m)$ that extracts bits in this

<!-- [Vol. 2 | Book Page 175 | PDF Page 187] -->

iterative source is $x \cdot z \bmod 2$. Our starting value $(X_0, Z, M)$ isn't necessarily in $X$, but $g(X_0, Z, M)$ is uniformly distributed in $X$, because exactly four values of $X_0$ have a given square $X_0^2 \bmod M$.

**Theorem P.** *Let $S$ be the $N$-source defined by the muddle-square method on $R$-bit moduli, and suppose $S$ fails some statistical test $A$ with tolerance $\epsilon \ge 1/2^N$. Then we can construct an algorithm $F$ that finds factors of random $R$-bit Blum integers $M = PQ$ having the form described above, with success probability at least $\epsilon/(4N)$ and with running time $T(F) = O\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$.*

*Proof.* Multiplication mod $M$ can be done in $O(R^2)$ steps; hence $T(f) + T(g) = O(R^2)$. Lemma P4 therefore asserts the existence of a guessing algorithm $G$ with success rate $\epsilon/N$ and $T(G) \le T(A) + O(N R^2)$. We can construct $G$ from $A$ using the method of exercise 41. This algorithm $G$ has the property that $s = \operatorname{E}\bigl((-1)^{G(y,z,m) + z \cdot x}\bigr) \ge (\frac{1}{2} + \epsilon/N) - (\frac{1}{2} - \epsilon/N) = 2\epsilon/N$, where the expected value is taken over all $(x, z, m) \in X$, and where $(y, z, m) = g(x, z, m)$.

The desired algorithm $F$ proceeds as follows. Given a random $M = PQ$ with unknown $P$ and $Q$, it computes a random $X_0$ between 0 and $M$, and stops immediately with a known factorization if $\gcd(X_0, M) \ne 1$. Otherwise it applies Algorithm L with $G(z) = G(X_0^2 \bmod M, z, M)$ and $k = \lceil \lg(1 + 2N^2 R/\epsilon^2) \rceil$. If one of the $2^k$ values $x$ output by that algorithm satisfies $x^2 \equiv X_0^2 \pmod M$, there is a 50:50 chance that $x \not\equiv \pm X_0$; then $\gcd(X_0 - x, M)$ and $\gcd(X_0 + x, M)$ are the prime factors of $M$. (See Rabin's "SQRT box" in Section 4.5.4.)

The running time of this algorithm is clearly $O\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$, since $\epsilon \ge 2^{-N}$. The probability that it succeeds in factoring $M$ can be estimated as follows. Let $n = |X|/2^R$ be the number of choices of $(x, m)$, and let $s_{xm} = 2^{-R} \sum (-1)^{G(y,z,m) + z \cdot x}$ summed over all $R$-bit numbers $z$; thus $s = \sum_{x,m} s_{xm}/n \ge 2\epsilon/N$. Let $t$ be the number of $(x, m)$ such that $s_{xm} \ge \epsilon/N$. The probability that our algorithm deals with such a pair $(x, m)$ is

$$\begin{aligned}
\frac{t}{n} \ge \sum_{x,m} [s_{xm} \ge \epsilon/N] \frac{s_{xm}}{n} &= \sum_{x,m} \bigl(1 - [s_{xm} < \epsilon/N]\bigr) \frac{s_{xm}}{n} \\
&\ge \frac{2\epsilon}{N} - \sum_{x,m} [s_{xm} < \epsilon/N] \frac{s_{xm}}{n} \ge \frac{\epsilon}{N}.
\end{aligned}$$

And in such a case it finds $x$ with probability $\ge \frac{1}{2}$, by Theorem G, since we have $2^k > \lceil 2R/s_{xm}^2 \rceil$; so it finds a factor with probability $\ge \frac{1}{4}$. $\blacksquare$

What does Theorem P imply, from a practical standpoint? Our proof shows that the constant implied by the $O$ is small; let us assume that the running time for factoring is at most $10\bigl(N^2 R^2 \epsilon^{-2} T(A) + N^3 R^4 \epsilon^{-2}\bigr)$. Many of the world's greatest mathematicians have worked on the problem of factoring large numbers, especially after factoring was shown to be highly relevant to cryptography in the late 1970s. Since they haven't found a good solution, we have excellent reason to believe that factoring is hard; hence Theorem P will show that $T(A)$ must be large on all algorithms that detect nonrandomness of muddle-square bits.

<!-- [Vol. 2 | Book Page 176 | PDF Page 188] -->

Long computations are conveniently measured in MIP-years, the number of instructions executed per year by a machine that performs a million instructions per second — namely $31{,}556{,}952{,}000{,}000 \approx 3.16 \times 10^{13}$. In 1995, the time to factor a number of 120 decimal digits (400 bits), using the most highly tuned algorithms, was more than 250 MIP-years. The most optimistic researchers who have worked on factorization would be astonished if an algorithm were discovered that requires only $\exp\bigl(R^{1/4} (\ln R)^{3/4}\bigr)$ instructions as $R \to \infty$. But let us assume that such a breakthrough has been achieved, for at least a not-too-small fraction of the $R$-bit Blum integers $M$. Then we could factor many numbers of about 50000 bits (15000 digits) in $2 \times 10^{25}$ MIP-years. If we generate $N = 1000$ random bits by muddle-square with $R = 50000$, and if we assume that all algorithms that are good enough to factor at least $\frac{1}{400000}$ of the 50000-bit Blum integers must run at least $2 \times 10^{25}$ MIP-years, Theorem P tells us that every such set of 1000 bits will pass all statistical tests for randomness whose running time $T(A)$ is less than 70000 MIP-years: No such algorithm $A$ will be able to distinguish such bits from a truly random sequence with probability $\ge \epsilon = \frac{1}{100}$.

Impressive? No. Such a result is hardly surprising, since we need to specify about 150000 truly random bits just to start up the muddle-square method with $X_0, Z$, and $M$ when $R = 50000$. Of *course* we should be able to get 1000 random bits back from such an investment!

But in general, the formula becomes

$$T(A) \ge \frac{1}{100000} N^{-2} R^{-2} \exp\bigl(R^{1/4} (\ln R)^{3/4}\bigr) - N R^2,$$

under our conservative assumptions, when $\epsilon = \frac{1}{100}$; the $N R^2$ term is negligible when $R$ is large. So let's set $R = 200000$ and $N = 10^{10}$. Then we get ten billion pseudorandom muddle-bits from $3R \approx 600000$ truly random bits, passing all statistical tests that require fewer than $7.486 \times 10^{10}$ MIP-years $= 74.86$ gigaMIP-years. With $N = 10^{13}$ and $R = 333333$ the computation time needed to detect any statistical bias increases to 53.5 teraMIP-years.

The simple pseudorandom generator 3.2.2–(16), which avoids the random mask $Z$, can also be shown to pass all polynomial-time tests for randomness if factoring is intractable. (See exercise 4.5.4–43.) But the known performance guarantees for the simpler method are somewhat weaker than for muddle-square; currently they are $O\bigl(N^4 R \epsilon^{-4} \log(N R \epsilon^{-1})\bigr)$ versus the $O(N^2 R^2 \epsilon^{-2})$ of Theorem P.

Everyone believes that there is no factoring algorithm for $R$-bit numbers whose running time is polynomial in $R$. If that conjecture is true in a stronger form, so that we cannot even factor $1/R^k$ of the $R$-bit Blum integers in polynomial time for any fixed $k$, Theorem P proves that the muddle-square method generates pseudorandom numbers that pass all polynomial-time statistical tests for randomness.

Stating this another way: If you generate random bits with the muddle-square method for suitably chosen $N$ and $R$, you either get numbers that pass all reasonable statistical tests, or you get fame and fortune for discovering a new factorization algorithm.

<!-- [Vol. 2 | Book Page 177 | PDF Page 189] -->

### G. Summary, history, and bibliography.

We have defined several degrees of randomness that a sequence might possess.

An infinite sequence that is $\infty$-distributed satisfies a great many useful properties that are expected of random sequences, and there is a rich theory concerning $\infty$-distributed sequences. (The exercises below develop several important properties of such sequences that have not been mentioned in the text.) Definition R1 is therefore an appropriate basis for theoretical studies of randomness.

The concept of an $\infty$-distributed $b$-ary sequence was introduced in 1909 by Emile Borel. He essentially defined the concept of an $(m, k)$-distributed sequence, and showed that the $b$-ary representations of almost all real numbers are $(m, k)$-distributed for all $m$ and $k$. He called such numbers *normal* to base $b$. An excellent discussion of this topic appears in his well-known book, *Leçons sur la Théorie des Fonctions*, 2nd edition (1914), 182–216.

The notion of an $\infty$-distributed sequence of *real* numbers, also called a *completely equidistributed sequence*, first appeared in a note by N. M. Korobov in *Doklady Akad. Nauk SSSR* **62** (1948), 21–22. Korobov and several of his colleagues developed the theory of such sequences quite extensively in a series of papers during the 1950s. Completely equidistributed sequences were independently studied by Joel N. Franklin, *Math. Comp.* **17** (1963), 28–59, in a paper that is particularly noteworthy because it was inspired by the problem of random number generation. The book *Uniform Distribution of Sequences* by L. Kuipers and H. Niederreiter (New York: Wiley, 1974) is an extraordinarily complete source of information about the rich mathematical literature concerning $k$-distributed sequences of all kinds.

We have seen, however, that $\infty$-distributed sequences need not be sufficiently haphazard to qualify completely as "random." Three definitions, R4, R5, and R6, were formulated above to provide the additional conditions; and Definition R6, in particular, seems to be an appropriate way to define the concept of an infinite random sequence. It is a precise, quantitative statement that may well coincide with the intuitive idea of true randomness.

Historically, the development of these definitions was primarily influenced by the quest of R. von Mises for a good definition of "probability." In *Math. Zeitschrift* **5** (1919), 52–99, von Mises proposed a definition similar in spirit to Definition R5, although stated too strongly (like our Definition R3) so that no sequences satisfying the conditions could possibly exist. Many people noticed this discrepancy, and A. H. Copeland [*Amer. J. Math.* **50** (1928), 535–552] suggested weakening von Mises's definition by substituting what he called "admissible numbers" (or Bernoulli sequences). These are equivalent to $\infty$-distributed $[0\,..\,1)$ sequences in which all entries $U_n$ have been replaced by 1 if $U_n < p$ or by 0 if $U_n \ge p$, for a given probability $p$. Thus Copeland was essentially suggesting a return to Definition R1. Then Abraham Wald showed that it is not necessary to weaken von Mises's definition so drastically, and he proposed substituting a countable set of subsequence rules. In an important paper [*Ergebnisse eines math. Kolloquiums* **8** (Vienna: 1937), 38–72], Wald essentially proved Theorem W, although he made the erroneous assertion that

<!-- [Vol. 2 | Book Page 178 | PDF Page 190] -->

the sequence constructed by Algorithm W also satisfies the stronger condition that $\Pr(U_n \in A) = \text{measure of } A$, for all Lebesgue measurable $A \subseteq [0\,..\,1)$. We have observed that no sequence can satisfy this property.

The concept of "computability" was still very much in its infancy when Wald wrote his paper, and A. Church [*Bull. Amer. Math. Soc.* **46** (1940), 130–135] showed how the precise notion of "effective algorithm" could be added to Wald's theory to make his definitions completely rigorous. The extension to Definition R6 was due essentially to A. N. Kolmogorov [*Sankhyā* **A25** (1963), 369–376], who proposed Definition Q2 for finite sequences at the same time. Another definition of randomness for finite sequences, somewhere "between" Definitions Q1 and Q2, had been formulated many years earlier by A. S. Besicovitch [*Math. Zeitschrift* **39** (1934), 146–156].

The publications of Church and Kolmogorov considered only binary sequences for which $\Pr(X_n = 1) = p$ for a given probability $p$. Our discussion in this section has been slightly more general, since a $[0\,..\,1)$ sequence essentially represents all $p$ at once. The von Mises–Wald–Church definition has been refined in yet another interesting way by J. V. Howard, *Zeitschr. für math. Logik und Grundlagen der Math.* **21** (1975), 215–224.

Another important contribution was made by Donald W. Loveland [*Zeitschr. für math. Logik und Grundlagen der Math.* **12** (1966), 279–294], who discussed Definitions R4, R5, R6, and several intermediate concepts. Loveland proved that there are R5-random sequences that do not satisfy R4, thereby establishing the need for a stronger definition such as R6. In fact, he defined a rather simple permutation $\langle f(n) \rangle$ of the nonnegative integers, and an Algorithm $\text{W}'$ analogous to Algorithm W, such that

$$\overline{\Pr}(U_{f(n)} \ge \tfrac{1}{2}) - \underline{\Pr}(U_{f(n)} \ge \tfrac{1}{2}) \ge \tfrac{1}{2}$$

for every R5-random sequence $\langle U_n \rangle$ produced by Algorithm $\text{W}'$ when it is given an infinite set of subsequence rules $\mathcal{R}_k$.

Although Definition R6 is intuitively much stronger than R4, it is apparently not a simple matter to prove this rigorously, and for several years it was an open question whether or not R4 implies R6. Finally Thomas Herzog and James C. Owings, Jr., discovered how to construct a large family of sequences that satisfy R4 but not R6. [See *Zeitschr. für math. Logik und Grundlagen der Math.* **22** (1976), 385–389.]

Kolmogorov wrote another significant paper [*Problemy Peredači Informatsii* **1** (1965), 3–11] in which he considered the problem of defining the "information content" of a sequence, and this work led to Chaitin and Martin-Löf's interesting definition of finite random sequences via "patternlessness." [See *IEEE Trans.* **IT-14** (1968), 662–664.] The ideas can also be traced to R. J. Solomonoff, *Information and Control* **7** (1964), 1–22, 224–254; *IEEE Trans.* **IT-24** (1978), 422–432; *J. Comp. System Sci.* **55** (1997), 73–88.

For a philosophical discussion of random sequences, see K. R. Popper, *The Logic of Scientific Discovery* (London, 1959), especially the interesting construction on pages 162–163, which he first published in 1934.


<!-- [Vol. 2 | Book Page 179 | PDF Page 191] -->

Further connections between random sequences and recursive function theory have been explored by D. W. Loveland, *Trans. Amer. Math. Soc.* **125** (1966), 497–510. See also C.-P. Schnorr [*Zeitschr. Wahr. verw. Geb.* **14** (1969), 27–35], who found strong relations between random sequences and the "species of measure zero" defined by L. E. J. Brouwer in 1919. Schnorr's subsequent book *Zufälligkeit und Wahrscheinlichkeit* [*Lecture Notes in Math.* **218** (Berlin: Springer, 1971)] gives a detailed treatment of the entire subject of randomness and makes an excellent introduction to the ever-growing advanced literature on the topic. Important developments during the next two decades are surveyed in *An Introduction to Kolmogorov Complexity and Its Applications* (Springer, 1993), by Ming Li and Paul M. B. Vitányi.

The foundations of the theory of pseudorandom sequences and effective information were laid by Manuel Blum, Silvio Micali, and Andrew Yao [*FOCS* **23** (1982), 80–91, 112–117; *SICOMP* **13** (1984), 850–864], who constructed the first explicit sequences that pass all feasible statistical tests. Blum and Micali introduced the notion of a "hard-core bit," a Boolean function $f$ such that $f(x)$ and $g(x)$ are easily computed although $f\bigl(g^{[-1]}(x)\bigr)$ is not; their paper was the origin of Lemma P4. Leonid Levin developed the theory further [*Combinatorica* **7** (1987), 357–363], then he and Oded Goldreich [*STOC* **21** (1989), 25–32] analyzed algorithms such as the muddle-square method and showed that similar use of a mask yields hard-core bits in many further cases. Finally Levin [*J. Symbolic Logic* **58** (1993), 1102–1103] refined the methods of that paper by introducing and analyzing Algorithm L.

Many other authors have contributed to the theory — notably Impagliazzo, Levin, Luby, and Håstad, who showed [*STOC* **21** (1989), 12–24; **22** (1990), 395–404] that pseudorandom sequences can be constructed from any one-way function — but such results are not surveyed here because they apply primarily to abstract complexity theory rather than to practical random number generation. The practical implications of theoretical work on pseudorandomness were first investigated empirically by P. L'Ecuyer and R. Proulx, *Proc. Winter Simulation Conf.* **22** (1989), 467–476.

> *If the numbers are not random,*  
> *they are at least higgledy-piggledy.*  
> — GEORGE MARSAGLIA (1984)

## EXERCISES

- **1.** $[10]$ Can a periodic sequence be equidistributed?

- **2.** $[10]$ Consider the periodic binary sequence $0, 0, 1, 1, 0, 0, 1, 1, \dots\,$. Is it 1-distributed? Is it 2-distributed? Is it 3-distributed?

- **3.** $[M22]$ Construct a periodic ternary sequence that is 3-distributed.

- **4.** $[HM14]$ Prove that $\Pr\bigl(S(n) \text{ and } T(n)\bigr) + \Pr\bigl(S(n) \text{ or } T(n)\bigr) = \Pr\bigl(S(n)\bigr) + \Pr\bigl(T(n)\bigr)$, for any two statements $S(n)$ and $T(n)$, provided that at least three of the limits exist. For example, if a sequence is 2-distributed, we would find that
  $$\Pr(u_1 \le U_n < v_1 \text{ or } u_2 \le U_{n+1} < v_2) = v_1 - u_1 + v_2 - u_2 - (v_1 - u_1)(v_2 - u_2).$$

<!-- [Vol. 2 | Book Page 180 | PDF Page 192] -->

- ► **5.** $[HM22]$ Let $U_n = \bigl(2^{\lfloor \lg(n+1) \rfloor}/3\bigr) \bmod 1$. What is $\Pr(U_n < \frac{1}{2})$?

- **6.** $[HM23]$ Let $S_1(n), S_2(n), \dots$ be an infinite sequence of statements about mutually disjoint events; that is, $S_i(n)$ and $S_j(n)$ cannot simultaneously be true if $i \ne j$. Assume that $\Pr\bigl(S_j(n)\bigr)$ exists for each $j \ge 1$. Show that $\underline{\Pr}\bigl(S_j(n) \text{ is true for some } j \ge 1\bigr) \ge \sum_{j \ge 1} \Pr\bigl(S_j(n)\bigr)$, and give an example to show that equality need not hold.

- **7.** $[HM27]$ Let $\{S_{ij}(n)\}$ be a family of statements such that $\Pr\bigl(S_{ij}(n)\bigr)$ exists for all $i, j \ge 1$. Assume that for all $n > 0$, $S_{ij}(n)$ is true for exactly one pair of integers $i, j$. If $\sum_{i,j \ge 1} \Pr\bigl(S_{ij}(n)\bigr) = 1$, does it follow that "$\Pr\bigl(S_{ij}(n) \text{ is true for some } j \ge 1\bigr)$" exists for all $i \ge 1$, and that it equals $\sum_{j \ge 1} \Pr\bigl(S_{ij}(n)\bigr)$?

- **8.** $[M15]$ Prove (13).

- **9.** $[HM20]$ Prove Lemma E. [*Hint:* Consider $\sum_{j=1}^m (y_{jn} - \alpha)^2$.]

- ► **10.** $[HM22]$ Where was the fact that $m$ divides $q$ used in the proof of Theorem C?

- **11.** $[M10]$ Use Theorem C to prove that if a sequence $\langle U_n \rangle$ is $\infty$-distributed, so is the subsequence $\langle U_{2n} \rangle$.

- **12.** $[HM20]$ Show that a $k$-distributed sequence passes the "maximum-of-$k$ test," in the following sense: $\Pr\bigl(u \le \max(U_n, U_{n+1}, \dots, U_{n+k-1}) < v\bigr) = v^k - u^k$.

- ► **13.** $[HM27]$ Show that an $\infty$-distributed $[0\,..\,1)$ sequence passes the "gap test" in the following sense: If $0 \le \alpha < \beta \le 1$ and $p = \beta - \alpha$, let $f(0) = 0$, and for $n \ge 1$ let $f(n)$ be the smallest integer $m > f(n - 1)$ such that $\alpha \le U_m < \beta$; then
  $$\Pr\bigl(f(n) - f(n - 1) = k\bigr) = p(1 - p)^{k-1}.$$

- **14.** $[HM25]$ Show that an $\infty$-distributed sequence passes the "run test" in the following sense: If $f(0) = 0$ and if, for $n \ge 1$, $f(n)$ is the smallest integer $m > f(n - 1)$ such that $U_{m-1} > U_m$, then
  $$\Pr\bigl(f(n) - f(n - 1) = k\bigr) = 2k/(k + 1)! - 2(k + 1)/(k + 2)!.$$

- ► **15.** $[HM30]$ Show that an $\infty$-distributed sequence passes the "coupon-collector's test" when there are only two kinds of coupons, in the following sense: Let $X_1, X_2, \dots$ be an $\infty$-distributed binary sequence. Let $f(0) = 0$, and for $n \ge 1$ let $f(n)$ be the smallest integer $m > f(n - 1)$ such that $\{X_{f(n-1)+1}, \dots, X_m\}$ is the set $\{0, 1\}$. Prove that $\Pr\bigl(f(n) - f(n - 1) = k\bigr) = 2^{1-k}$, for $k \ge 2$. (See exercise 7.)

- **16.** $[HM38]$ Does the coupon-collector's test hold for $\infty$-distributed sequences when there are more than two kinds of coupons? (See the previous exercise.)

- **17.** $[HM50]$ If $r$ is any given rational number, Franklin has proved that the sequence $\langle r^n \bmod 1 \rangle$ is not 2-distributed. But is there any rational number $r$ for which this sequence is equidistributed? In particular, is the sequence equidistributed when $r = \frac{3}{2}$? [See K. Mahler, *Mathematika* **4** (1957), 122–124.]

- ► **18.** $[HM22]$ Prove that if $U_0, U_1, \dots$ is $k$-distributed, so is the sequence $V_0, V_1, \dots,$ where $V_n = \lfloor nU_n \rfloor/n$.

- **19.** $[HM35]$ Consider a modification of Definition R4 that requires the subsequences to be only 1-distributed instead of $\infty$-distributed. Is there a sequence that satisfies this weaker definition, but that is not $\infty$-distributed? (Is the weaker definition really weaker?)

<!-- [Vol. 2 | Book Page 181 | PDF Page 193] -->

- ► **20.** $[HM36]$ (N. G. de Bruijn and P. Erdős.) The first $n$ points of any $[0\,..\,1)$ sequence $\langle U_n \rangle$ with $U_0 = 0$ divide the interval $[0\,..\,1)$ into $n$ subintervals; let those subintervals have lengths $l_n^{(1)} \ge l_n^{(2)} \ge \cdots \ge l_n^{(n)}$. Clearly $l_n^{(1)} \ge \frac{1}{n} \ge l_n^{(n)}$, because $l_n^{(1)} + \cdots + l_n^{(n)} = 1$. One way to measure the equitability of the distribution of $\langle U_n \rangle$ is to consider
  $$\overline{L} = \limsup_{n \to \infty} n l_n^{(1)} \qquad \text{and} \qquad \underline{L} = \liminf_{n \to \infty} n l_n^{(n)}.$$
  - **a)** What are $\overline{L}$ and $\underline{L}$ for van der Corput's sequence (29)?
  - **b)** Show that $l_{n+k-1}^{(1)} \ge l_n^{(k)}$ for $1 \le k \le n$. Use this result to prove that $\overline{L} \ge 1/\ln 2$.
  - **c)** Prove that $\underline{L} \le 1/\ln 4$. [*Hint:* For each $n$ there are numbers $a_1, \dots, a_{2n}$ such that $l_{2n}^{(k)} \ge l_{n+a_k}^{(n+a_k)}$ for $1 \le k \le 2n$. Moreover, each integer $2, \dots, n$ occurs at most twice in $\{a_1, \dots, a_{2n}\}$.]
  - **d)** Show that the sequence $\langle W_n \rangle$ defined by $W_n = \lg(2n + 1) \bmod 1$ satisfies $1/\ln 2 > n l_n^{(1)} \ge n l_n^{(n)} > 1/\ln 4$ for all $n$; hence it achieves the optimum $\overline{L}$ and $\underline{L}$.

- **21.** $[HM40]$ (L. H. Ramshaw.)
  - **a)** Continuing the previous exercise, is the sequence $\langle W_n \rangle$ equidistributed?
  - **b)** Show that $\langle W_n \rangle$ is the only $[0\,..\,1)$ sequence for which we have $\sum_{j=1}^k l_n^{(j)} \le \lg(1 + k/n)$ whenever $1 \le k \le n$.
  - **c)** Let $\langle f_n(l_1, \dots, l_n) \rangle$ be any sequence of continuous functions on the sets of $n$-tuples $\{(l_1, \dots, l_n) \mid l_1 \ge \cdots \ge l_n \text{ and } l_1 + \cdots + l_n = 1\}$, satisfying the following two properties:
    $$f_{mn}(\tfrac{1}{m} l_1, \dots, \tfrac{1}{m} l_1, \, \dots, \, \tfrac{1}{m} l_n, \dots, \tfrac{1}{m} l_n) = f_n(l_1, \dots, l_n);$$
    $$\text{if } \sum_{j=1}^k l_j \ge \sum_{j=1}^k l'_j \text{ for } 1 \le k \le n \quad \text{then} \quad f_n(l_1, \dots, l_n) \ge f_n(l'_1, \dots, l'_n).$$
    [Examples are: $n l_n^{(1)}$; $-n l_n^{(n)}$; $l_n^{(1)}/l_n^{(n)}$; $n(l_n^{(1)2} + \cdots + l_n^{(n)2})$.] Let
    $$\overline{F} = \limsup_{n \to \infty} f_n(l_n^{(1)}, \dots, l_n^{(n)})$$
    for the sequence $\langle W_n \rangle$. Show that $f_n(l_n^{(1)}, \dots, l_n^{(n)}) \le \overline{F}$ for all $n$, with respect to $\langle W_n \rangle$; also $\limsup_{n \to \infty} f_n(l_n^{(1)}, \dots, l_n^{(n)}) \ge \overline{F}$ with respect to every other $[0\,..\,1)$ sequence.

- ► **22.** $[HM30]$ (Hermann Weyl.) Show that the $[0\,..\,1)$ sequence $\langle U_n \rangle$ is $k$-distributed if and only if
  $$\lim_{N \to \infty} \frac{1}{N} \sum_{0 \le n < N} \exp\bigl(2\pi i(c_1 U_n + \cdots + c_k U_{n+k-1})\bigr) = 0$$
  for every set of integers $c_1, c_2, \dots, c_k$ not all zero.

- **23.** $[M32]$ (a) Show that a $[0\,..\,1)$ sequence $\langle U_n \rangle$ is $k$-distributed if and only if all of the sequences $\langle (c_1 U_n + c_2 U_{n+1} + \cdots + c_k U_{n+k-1}) \bmod 1 \rangle$ are 1-distributed, whenever $c_1, c_2, \dots, c_k$ are integers not all zero. (b) Show that a $b$-ary sequence $\langle X_n \rangle$ is $k$-distributed if and only if all of the sequences $\langle (c_1 X_n + c_2 X_{n+1} + \cdots + c_k X_{n+k-1}) \bmod b \rangle$ are 1-distributed, whenever $c_1, c_2, \dots, c_k$ are integers with $\gcd(c_1, \dots, c_k) = 1$.

- ► **24.** $[M35]$ (J. G. van der Corput.) (a) Prove that the $[0\,..\,1)$ sequence $\langle U_n \rangle$ is equidistributed whenever the sequences $\langle (U_{n+k} - U_n) \bmod 1 \rangle$ are equidistributed for all $k > 0$. (b) Consequently $\langle (\alpha_d n^d + \cdots + \alpha_1 n + \alpha_0) \bmod 1 \rangle$ is equidistributed, when $d > 0$ and $\alpha_d$ is irrational.

<!-- [Vol. 2 | Book Page 182 | PDF Page 194] -->

- **25.** $[HM20]$ A sequence is called a "white sequence" if all serial correlations are zero; that is, if the equation in Corollary S is true for *all* $k \ge 1$. (By Corollary S, an $\infty$-distributed sequence is white.) Show that if a $[0\,..\,1)$ sequence is equidistributed, it is white if and only if
  $$\lim_{n \to \infty} \frac{1}{n} \sum_{0 \le j < n} (U_j - \tfrac{1}{2})(U_{j+k} - \tfrac{1}{2}) = 0, \qquad \text{for all } k \ge 1.$$

- **26.** $[HM34]$ (J. Franklin.) A white sequence, as defined in the previous exercise, can definitely fail to be random. Let $U_0, U_1, \dots$ be an $\infty$-distributed sequence, and define the sequence $V_0, V_1, \dots$ as follows:
  $$\begin{aligned}
  (V_{2n-1}, V_{2n}) &= (U_{2n-1}, U_{2n}) \qquad \text{if } (U_{2n-1}, U_{2n}) \in G, \\
  (V_{2n-1}, V_{2n}) &= (U_{2n}, U_{2n-1}) \qquad \text{if } (U_{2n-1}, U_{2n}) \notin G,
  \end{aligned}$$
  where $G$ is the set
  $$\{(x, y) \mid x - \tfrac{1}{2} \le y \le x \text{ or } x + \tfrac{1}{2} \le y\}.$$
  Show that (a) $V_0, V_1, \dots$ is equidistributed and white; (b) $\Pr(V_n > V_{n+1}) = \frac{5}{8}$. (This points out the weakness of the serial correlation test.)

- **27.** $[HM48]$ What is the highest possible value for $\Pr(V_n > V_{n+1})$ in an equidistributed, white sequence? (D. Coppersmith has constructed such a sequence achieving the value $\frac{7}{8}$.)

- ► **28.** $[HM21]$ Use the sequence (11) to construct a $[0\,..\,1)$ sequence that is 3-distributed, for which $\Pr(U_{2n} \ge \frac{1}{2}) = \frac{3}{4}$.

- **29.** $[HM34]$ Let $X_0, X_1, \dots$ be a $(2k)$-distributed binary sequence. Show that
  $$\overline{\Pr}(X_{2n} = 0) \le \frac{1}{2} + \binom{2k - 1}{k} \Big/ 2^{2k}.$$

- ► **30.** $[M39]$ Construct a binary sequence that is $(2k)$-distributed, and for which
  $$\Pr(X_{2n} = 0) = \frac{1}{2} + \binom{2k - 1}{k} \Big/ 2^{2k}.$$
  (Therefore the inequality in the previous exercise is the best possible.)

- **31.** $[M30]$ Show that $[0\,..\,1)$ sequences exist that satisfy Definition R5, yet $\nu_n/n \ge \frac{1}{2}$ for all $n > 0$, where $\nu_n$ is the number of $j < n$ for which $U_n < \frac{1}{2}$. (This might be considered a nonrandom property of the sequence.)

- **32.** $[M24]$ Given that $\langle X_n \rangle$ is a "random" $b$-ary sequence according to Definition R5, and that $\mathcal{R}$ is a computable subsequence rule that specifies an infinite subsequence $\langle X_n \rangle\mathcal{R}$, show that the latter subsequence is not only 1-distributed, it is "random" by Definition R5.

- **33.** $[HM22]$ Let $\langle U_{r_n} \rangle$ and $\langle U_{s_n} \rangle$ be infinite disjoint subsequences of a sequence $\langle U_n \rangle$. (Thus, $r_0 < r_1 < r_2 < \cdots$ and $s_0 < s_1 < s_2 < \cdots$ are increasing sequences of integers and $r_m \ne s_n$ for any $m, n$.) Let $\langle U_{t_n} \rangle$ be the combined subsequence, so that $t_0 < t_1 < t_2 < \cdots$ and the set $\{t_n\} = \{r_n\} \cup \{s_n\}$. Show that if $\Pr(U_{r_n} \in A) = \Pr(U_{s_n} \in A) = p$, then $\Pr(U_{t_n} \in A) = p$.

- ► **34.** $[M25]$ Define subsequence rules $\mathcal{R}_1, \mathcal{R}_2, \mathcal{R}_3, \dots$ such that Algorithm W can be used with these rules to give an effective algorithm to construct a $[0\,..\,1)$ sequence satisfying Definition R1.

<!-- [Vol. 2 | Book Page 183 | PDF Page 195] -->

- ► **35.** $[HM35]$ (D. W. Loveland.) Show that if a binary sequence $\langle X_n \rangle$ is R5-random, and if $\langle s_n \rangle$ is any computable sequence as in Definition R4, then $\overline{\Pr}(X_{s_n} = 1) \ge \frac{1}{2}$ and $\underline{\Pr}(X_{s_n} = 1) \le \frac{1}{2}$.

- **36.** $[HM30]$ Let $\langle X_n \rangle$ be a binary sequence that is "random" according to Definition R6. Show that the $[0\,..\,1)$ sequence $\langle U_n \rangle$ defined in binary notation by the scheme
  $$U_0 = (0.X_0)_2, \quad U_1 = (0.X_1 X_2)_2, \quad U_2 = (0.X_3 X_4 X_5)_2, \quad U_3 = (0.X_6 X_7 X_8 X_9)_2, \quad \dots$$
  is random in the sense of Definition R6.

- **37.** $[M37]$ (D. Coppersmith.) Define a sequence that satisfies Definition R4 but not Definition R5. [*Hint:* Consider changing $U_0, U_1, U_4, U_9, \dots$ in a truly random sequence.]

- **38.** $[M49]$ (A. N. Kolmogorov.) Given $N, n$ and $\epsilon$, what is the smallest number of algorithms in a set $\mathbf{A}$ such that no $(n, \epsilon)$-random binary sequences of length $N$ exist with respect to $\mathbf{A}$? (If exact formulas cannot be given, can asymptotic formulas be found? The point of this problem is to discover how close the bound (37) comes to being "best possible.")

- **39.** $[HM45]$ (W. M. Schmidt.) Let $U_n$ be a $[0\,..\,1)$ sequence, and let $\nu_n(u)$ be the number of nonnegative integers $j \le n$ such that $0 \le U_j < u$. Prove that there is a positive constant $c$ such that, for any $N$ and for any $[0\,..\,1)$ sequence $\langle U_n \rangle$, we have
  $$\bigl|\nu_n(u) - un\bigr| > c \ln N$$
  for some $n$ and $u$ with $0 \le n < N$, $0 \le u < 1$. (In other words, no $[0\,..\,1)$ sequence can be *too* equidistributed.)

- **40.** $[M28]$ Complete the proof of Lemma P1.

- **41.** $[M21]$ Lemma P2 shows the existence of a prediction test, but its proof relies on the existence of a suitable $k$ without explaining how we could find $k$ constructively from $A$. Show that any algorithm $A$ can be converted into an algorithm $A'$ with $T(A') \le T(A) + O(N)$ that predicts $B_N$ from $B_1 \dots B_{N-1}$ with probability at least $\frac{1}{2} + \bigl(P(A, S) - P(A, \$_N)\bigr)/N$ on any shift-symmetric $N$-source $S$.

- ► **42.** $[M28]$ (*Pairwise independence.*)
  - **a)** Let $X_1, \dots, X_n$ be random variables having mean value $\mu = \operatorname{E} X_j$ and variance $\sigma^2 = \operatorname{E} X_j^2 - (\operatorname{E} X_j)^2$ for $1 \le j \le n$. Prove Chebyshev's inequality
    $$\Pr\bigl((X_1 + \cdots + X_n - n\mu)^2 \ge tn\sigma^2\bigr) \le 1/t,$$
    under the additional assumption that $\operatorname{E}(X_i X_j) = (\operatorname{E} X_i)(\operatorname{E} X_j)$ whenever $i \ne j$.
  - **b)** Let $B$ be a random $k \times R$ binary matrix. Prove that if $c$ and $c'$ are fixed nonzero $k$-bit vectors, the vectors $cB$ and $c'B$ are independent random $R$-bit vectors (modulo 2).
  - **c)** Apply (a) and (b) to the analysis of Algorithm L.

- **43.** $[20]$ It seems just as difficult to find the factors of any *fixed* $R$-bit Blum integer $M$ as to find the factors of a *random* $R$-bit integer. Why then is Theorem P stated for random $M$ instead of fixed $M$?

- ► **44.** $[16]$ (I. J. Good.) Can a valid table of random digits contain just one misprint?
