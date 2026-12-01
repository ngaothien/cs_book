<!-- [Vol. 1 | Book Page 27 | PDF Page 43] -->

### 1.2.3. Sums and Products

Let $a_1, a_2, \dots$ be any sequence of numbers. We are often interested in sums such as $a_1 + a_2 + \cdots + a_n$, and this sum is more compactly written using either of the following equivalent notations:

$$\sum_{j=1}^n a_j \qquad\text{or}\qquad \sum_{1 \le j \le n} a_j. \tag{1}$$

If $n$ is zero, the value of this summation is defined to be zero. In general, if $R(j)$ is any relation involving $j$, the symbol

$$\sum_{R(j)} a_j \tag{2}$$

means the sum of all $a_j$ where $j$ is an integer satisfying the condition $R(j)$. If no such integers exist, notation $(2)$ denotes zero. The letter $j$ in $(1)$ and $(2)$ is a *dummy index* or *index variable*, introduced just for the purposes of the notation. Symbols used as index variables are usually the letters $i$, $j$, $k$, $m$, $n$, $r$, $s$, $t$ (occasionally with subscripts or accent marks). Large summation signs like those in $(1)$ and $(2)$ can also be rendered more compactly as $\sum_{j=1}^n a_j$ or $\sum_{R(j)} a_j$. The use of a $\sum$ and index variables to indicate summation with definite limits was introduced by J. Fourier in 1820.

Strictly speaking, the notation $\sum_{1 \le j \le n} a_j$ is ambiguous, since it does not clarify whether the summation is taken with respect to $j$ or to $n$. In this particular case it would be rather silly to interpret it as a sum on values of $n \ge j$; but meaningful examples can be constructed in which the index variable is not clearly specified, as in $\sum_{j \le k} \binom{j+k}{2j-k}$. In such cases the context must make clear which variable is a dummy variable and which variable has a significance that extends beyond its appearance in the sum. The example in the preceding sentence would presumably be used only if either $j$ or $k$ (not both) has exterior significance.

In most cases we will use notation $(2)$ only when the sum is *finite* — that is, when only a finite number of values $j$ satisfy $R(j)$ and have $a_j \ne 0$. If an infinite sum is required, for example

$$\sum_{j=1}^\infty = \sum_{j \ge 1} a_j = a_1 + a_2 + a_3 + \cdots$$

with infinitely many nonzero terms, the techniques of calculus must be employed; the precise meaning of $(2)$ is then

$$\sum_{R(j)} a_j = \Biggl( \lim_{n \to \infty} \sum_{\substack{R(j) \\ 0 \le j \le n}} a_j \Biggr) + \Biggl( \lim_{n \to \infty} \sum_{\substack{R(j) \\ 0 \le j \le n}} a_j \Biggr), \tag{3}$$

<!-- [Vol. 1 | Book Page 28 | PDF Page 44] -->

provided that both limits exist. If either limit fails to exist, the infinite sum is *divergent*; it does not exist. Otherwise it is *convergent*.

When two or more conditions are placed under the $\sum$ sign, as in $(3)$, we mean that *all* conditions must hold.

Four simple algebraic operations on sums are very important, and familiarity with them makes the solution of many problems possible. We shall now discuss these four operations.

a) *The distributive law*, for products of sums:

$$\Biggl( \sum_{R(i)} a_i \Biggr) \Biggl( \sum_{S(j)} b_j \Biggr) = \sum_{R(i)} \Biggl( \sum_{S(j)} a_i b_j \Biggr). \tag{4}$$

To understand this law, consider for example the special case

$$\begin{aligned}
\Biggl( \sum_{i=1}^2 a_i \Biggr) \Biggl( \sum_{j=1}^3 b_j \Biggr) &= (a_1 + a_2)(b_1 + b_2 + b_3) \\
&= (a_1 b_1 + a_1 b_2 + a_1 b_3) + (a_2 b_1 + a_2 b_2 + a_2 b_3) \\
&= \sum_{i=1}^2 \Biggl( \sum_{j=1}^3 a_i b_j \Biggr).
\end{aligned}$$

It is customary to drop the parentheses on the right-hand side of $(4)$; a double summation such as $\sum_{R(i)} \bigl(\sum_{S(j)} a_{ij}\bigr)$ is written simply $\sum_{R(i)} \sum_{S(j)} a_{ij}$.

b) *Change of variable:*

$$\sum_{R(i)} a_i = \sum_{R(j)} a_j = \sum_{R(p(j))} a_{p(j)}. \tag{5}$$

This equation represents two kinds of transformations. In the first case we are simply changing the name of the index variable from $i$ to $j$. The second case is more interesting: Here $p(j)$ is a function of $j$ that represents a *permutation* of the range; more precisely, for each integer $i$ satisfying the relation $R(i)$, there must be exactly one integer $j$ satisfying the relation $p(j) = i$. This condition is always satisfied in the important cases $p(j) = c + j$ and $p(j) = c - j$, where $c$ is an integer not depending on $j$, and these are the cases used most frequently in applications. For example,

$$\sum_{1 \le j \le n} a_j = \sum_{1 \le j-1 \le n} a_{j-1} = \sum_{2 \le j \le n+1} a_{j-1}. \tag{6}$$

The reader should study this example carefully.

The replacement of $j$ by $p(j)$ cannot be done for all *infinite* sums. The operation is always valid if $p(j) = c \pm j$, as above, but in other cases some care must be used. [For example, see T. M. Apostol, *Mathematical Analysis* (Reading, Mass.: Addison–Wesley, 1957), Chapter 12. A sufficient condition to

<!-- [Vol. 1 | Book Page 29 | PDF Page 45] -->

guarantee the validity of $(5)$ for any permutation of the integers, $p(j)$, is that $\sum_{R(j)} |a_j|$ exists.]

c) *Interchanging order of summation:*

$$\sum_{R(i)} \sum_{S(j)} a_{ij} = \sum_{S(j)} \sum_{R(i)} a_{ij}. \tag{7}$$

Let us consider a very simple special case of this equation:

$$\begin{aligned}
\sum_{R(i)} \sum_{j=1}^2 a_{ij} &= \sum_{R(i)} (a_{i1} + a_{i2}), \\
\sum_{j=1}^2 \sum_{R(i)} a_{ij} &= \sum_{R(i)} a_{i1} + \sum_{R(i)} a_{i2}.
\end{aligned}$$

By Eq. $(7)$, these two are equal; this says no more than

$$\sum_{R(i)} (b_i + c_i) = \sum_{R(i)} b_i + \sum_{R(i)} c_i, \tag{8}$$

where we let $b_i = a_{i1}$ and $c_i = a_{i2}$.

The operation of interchanging the order of summation is extremely useful, since it often happens that we know a simple form for $\sum_{R(i)} a_{ij}$, but not for $\sum_{S(j)} a_{ij}$. We frequently need to interchange the summation order also in a more general situation, where the relation $S(j)$ depends on $i$ as well as $j$. In such a case we can denote the relation by "$S(i, j)$." The interchange of summation can always be carried out, in theory at least, as follows:

$$\sum_{R(i)} \sum_{S(i,j)} a_{ij} = \sum_{S'(j)} \sum_{R'(i,j)} a_{ij}, \tag{9}$$

where $S'(j)$ is the relation "there is an integer $i$ such that both $R(i)$ and $S(i, j)$ are true"; and $R'(i, j)$ is the relation "both $R(i)$ and $S(i, j)$ are true." For example, if the summation is $\sum_{i=1}^n \sum_{j=1}^i a_{ij}$, then $S'(j)$ is the relation "there is an integer $i$ such that $1 \le i \le n$ and $1 \le j \le i$," that is, $1 \le j \le n$; and $R'(i, j)$ is the relation "$1 \le i \le n$ and $1 \le j \le i$," that is, $j \le i \le n$. Thus,

$$\sum_{i=1}^n \sum_{j=1}^i a_{ij} = \sum_{j=1}^n \sum_{i=j}^n a_{ij}. \tag{10}$$

[*Note:* As in case (b), the operation of interchanging order of summation is *not always valid for infinite series*. If the series is *absolutely convergent* — that is, if $\sum_{R(i)} \sum_{S(j)} |a_{ij}|$ exists — it can be shown that Eqs. $(7)$ and $(9)$ are valid. Also if *either one* of $R(i)$ or $S(j)$ specifies a *finite* sum in Eq. $(7)$, and if each infinite sum that appears is convergent, then the interchange is justified. In particular, Eq. $(8)$ is always true for convergent infinite sums.]

<!-- [Vol. 1 | Book Page 30 | PDF Page 46] -->

d) *Manipulating the domain.* If $R(j)$ and $S(j)$ are arbitrary relations, we have

$$\sum_{R(j)} a_j + \sum_{S(j)} a_j = \sum_{R(j)\text{ or }S(j)} a_j + \sum_{R(j)\text{ and }S(j)} a_j. \tag{11}$$

For example,

$$\sum_{1 \le j \le m} a_j + \sum_{m \le j \le n} a_j = \Biggl( \sum_{1 \le j \le n} a_j \Biggr) + a_m, \tag{12}$$

assuming that $1 \le m \le n$. In this case "$R(j)$ and $S(j)$" is simply "$j = m$," so we have reduced the second sum to simply "$a_m$." In most applications of Eq. $(11)$, either $R(j)$ and $S(j)$ are simultaneously satisfied for only one or two values of $j$, or else it is impossible to have both $R(j)$ and $S(j)$ true for the same $j$. In the latter case, the second sum on the right-hand side of Eq. $(11)$ simply disappears.

Now that we have seen the four basic rules for manipulating sums, let's study some further illustrations of how to apply these techniques.

**Example 1.**

$$\begin{aligned}
\sum_{0 \le j \le n} a_j &= \sum_{\substack{0 \le j \le n \\ j\text{ even}}} a_j + \sum_{\substack{0 \le j \le n \\ j\text{ odd}}} a_j && \text{by rule (d)} \\
&= \sum_{\substack{0 \le 2j \le n \\ 2j\text{ even}}} a_{2j} + \sum_{\substack{0 \le 2j+1 \le n \\ 2j+1\text{ odd}}} a_{2j+1} && \text{by rule (b)} \\
&= \sum_{0 \le j \le n/2} a_{2j} + \sum_{0 \le j < n/2} a_{2j+1}.
\end{aligned}$$

The last step merely consists of simplifying the relations below the $\sum$'s.

**Example 2.** Let

$$\begin{aligned}
S_1 = \sum_{i=0}^n \sum_{j=0}^i a_i a_j &= \sum_{j=0}^n \sum_{i=j}^n a_i a_j && \text{by rule (c) [see Eq. (10)]} \\
&= \sum_{i=0}^n \sum_{j=i}^n a_i a_j && \text{by rule (b)},
\end{aligned}$$

interchanging the names $i$ and $j$ and recognizing that $a_j a_i = a_i a_j$. If we denote the latter sum by $S_2$, we have

$$\begin{aligned}
2S_1 = S_1 + S_2 &= \sum_{i=0}^n \Biggl( \sum_{j=0}^i a_i a_j + \sum_{j=i}^n a_i a_j \Biggr) && \text{by Eq. (8)} \\
&= \sum_{i=0}^n \Biggl( \Biggl( \sum_{j=0}^n a_i a_j \Biggr) + a_i a_i \Biggr) && \begin{aligned}&\text{by rule (d)} \\ &\text{ [see Eq. (12)]}\end{aligned}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 31 | PDF Page 47] -->

$$\begin{aligned}
\phantom{2S_1 = S_1 + S_2} &= \sum_{i=0}^n \sum_{j=0}^n a_i a_j + \sum_{i=0}^n a_i a_i && \text{by Eq. (8)} \\
&= \Biggl( \sum_{i=0}^n a_i \Biggr) \Biggl( \sum_{j=0}^n a_j \Biggr) + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) && \text{by rule (a)} \\
&= \Biggl( \sum_{i=0}^n a_i \Biggr)^2 + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) && \text{by rule (b).}
\end{aligned}$$

Thus we have derived the important identity

$$\sum_{i=0}^n \sum_{j=0}^i a_i a_j = \frac{1}{2} \Biggl( \Biggl( \sum_{i=0}^n a_i \Biggr)^2 + \Biggl( \sum_{i=0}^n a_i^2 \Biggr) \Biggr). \tag{13}$$

**Example 3** (*The sum of a geometric progression*). Assume that $x \ne 1$, $n \ge 0$. Then

$$\begin{aligned}
a + ax + \cdots + ax^n &= \sum_{0 \le j \le n} ax^j && \text{by definition (2)} \\
&= a + \sum_{1 \le j \le n} ax^j && \text{by rule (d)} \\
&= a + x \sum_{1 \le j \le n} ax^{j-1} && \text{by a very special case of (a)} \\
&= a + x \sum_{0 \le j \le n-1} ax^j && \text{by rule (b) [see Eq. (6)]} \\
&= a + x \sum_{0 \le j \le n} ax^j - ax^{n+1} && \text{by rule (d).}
\end{aligned}$$

Comparing the first relation with the last, we have

$$(1 - x) \sum_{0 \le j \le n} ax^j = a - ax^{n+1};$$

hence we obtain the basic formula

$$\sum_{0 \le j \le n} ax^j = a\biggl(\frac{1 - x^{n+1}}{1 - x}\biggr). \tag{14}$$

**Example 4** (*The sum of an arithmetic progression*). Assume that $n \ge 0$. Then

$$\begin{aligned}
a + (a + b) + \cdots + (a + nb) \\
&= \sum_{0 \le j \le n} (a + bj) && \text{by definition (2)}
\end{aligned}$$

<!-- [Vol. 1 | Book Page 32 | PDF Page 48] -->

$$\begin{aligned}
\phantom{a + (a + b) + \cdots + (a + nb)} &= \sum_{0 \le n-j \le n} \bigl(a + b(n - j)\bigr) && \text{by rule (b)} \\
&= \sum_{0 \le j \le n} (a + bn - bj) && \text{by simplification} \\
&= \sum_{0 \le j \le n} (2a + bn) - \sum_{0 \le j \le n} (a + bj) && \text{by Eq. (8)} \\
&= (n + 1)(2a + bn) - \sum_{0 \le j \le n} (a + bj),
\end{aligned}$$

since the first sum simply adds together $(n + 1)$ terms that do not depend on $j$. Now by equating the first and last expressions and dividing by $2$, we obtain

$$\sum_{0 \le j \le n} (a + bj) = a(n + 1) + \frac{1}{2}bn(n + 1). \tag{15}$$

This is $n + 1$ times $\frac{1}{2}\bigl(a + (a + bn)\bigr)$, which can be understood as the number of terms times the average of the first and last terms.

Notice that we have derived the important equations $(13)$, $(14)$, and $(15)$ purely by using simple manipulations of sums. Most textbooks would simply *state* those formulas, and prove them by *induction*. Induction is, of course, a perfectly valid procedure; but it does not give any insight into how on earth a person would ever have dreamed the formula up in the first place, except by some lucky guess. In the analysis of algorithms we are confronted with hundreds of sums that do not conform to any apparent pattern; by manipulating those sums, as above, we can often get the answer without the need for ingenious guesses.

Many manipulations of sums and other formulas become considerably simpler if we adopt the following *bracket notation*:

$$[\text{statement}] = \begin{cases} 1, & \text{if the statement is true;} \\ 0, & \text{if the statement is false.} \end{cases} \tag{16}$$

Then we can write, for example,

$$\sum_{R(j)} a_j = \sum_j a_j \bigl[R(j)\bigr], \tag{17}$$

where the sum on the right is over *all* integers $j$, because the terms of that infinite sum are zero when $R(j)$ is false. (We assume that $a_j$ is defined for all $j$.)

With bracket notation we can derive rule (b) from rules (a) and (c) in an interesting way:

$$\begin{aligned}
\sum_{R(p(j))} a_{p(j)} &= \sum_j a_{p(j)} \bigl[R(p(j))\bigr] \\
&= \sum_j \sum_i a_i \bigl[R(i)\bigr] \bigl[i = p(j)\bigr]
\end{aligned}$$

<!-- [Vol. 1 | Book Page 33 | PDF Page 49] -->

$$= \sum_i a_i \bigl[R(i)\bigr] \sum_j \bigl[i = p(j)\bigr]. \tag{18}$$

The remaining sum on $j$ is equal to $1$ when $R(i)$ is true, if we assume that $p$ is a permutation of the range as required in $(5)$; hence we are left with $\sum_i a_i [R(i)]$, which is $\sum_{R(i)} a_i$. This proves $(5)$. If $p$ is *not* a permutation of the range, $(18)$ tells us the true value of $\sum_{R(p(j))} a_{p(j)}$.

The most famous special case of bracket notation is the so-called *Kronecker delta* symbol,

$$\delta_{ij} = [i = j] = \begin{cases} 1, & \text{if } i = j, \\ 0, & \text{if } i \ne j, \end{cases} \tag{19}$$

introduced by Leopold Kronecker in 1868. More general notations such as $(16)$ were introduced by K. E. Iverson in 1962; therefore $(16)$ is often called *Iverson's convention*. [See D. E. Knuth, *AMM* **99** (1992), 403–422.]

There is a notation for products, analogous to our notation for sums: The symbols

$$\prod_{R(j)} a_j \tag{20}$$

stand for the product of all $a_j$ for which the integer $j$ satisfies $R(j)$. If no such integer $j$ exists, the product is defined to have the value $1$ (*not* $0$).

Operations (b), (c), and (d) are valid for the $\prod$-notation as well as for the $\sum$-notation, with suitable simple modifications. The exercises at the end of this section give a number of examples of product notation in use.

We conclude this section by mentioning another notation for multiple summation that is often convenient: A single $\sum$-sign may be used with one or more relations in *several* index variables, meaning that the sum is taken over all combinations of variables that meet the conditions. For example,

$$\sum_{0 \le i \le n} \sum_{0 \le j \le n} a_{ij} = \sum_{0 \le i, j \le n} a_{ij}; \qquad \sum_{0 \le i \le n} \sum_{0 \le j \le i} a_{ij} = \sum_{0 \le j \le i \le n} a_{ij}.$$

This notation gives no preference to one index of summation over any other, so it allows us to derive $(10)$ in a new way:

$$\begin{aligned}
\sum_{i=1}^n \sum_{j=1}^i a_{ij} = \sum_{i,j} a_{ij} [1 \le i \le n][1 \le j \le n] &= \sum_{i,j} a_{ij} [1 \le j \le n][j \le i \le n] \\
&= \sum_{j=1}^n \sum_{i=j}^n a_{ij},
\end{aligned}$$

using the fact that $[1 \le i \le n][1 \le j \le i] = [1 \le j \le i \le n] = [1 \le j \le n][j \le i \le n]$. The more general equation $(9)$ follows in a similar way from the identity

$$\bigl[R(i)\bigr] \bigl[S(i, j)\bigr] = \bigl[R(i)\text{ and }S(i, j)\bigr] = \bigl[S'(j)\bigr] \bigl[R'(i, j)\bigr]. \tag{21}$$

<!-- [Vol. 1 | Book Page 34 | PDF Page 50] -->

A further example that demonstrates the usefulness of summation with several indices is

$$\sum_{\substack{j_1 + \cdots + j_n = n \\ j_1 \ge \cdots \ge j_n \ge 0}} a_{j_1 \dots j_n}, \tag{22}$$

where $a$ is an $n$-tuply subscripted variable; for example, if $n = 5$ this notation stands for

$$a_{11111} + a_{21110} + a_{22100} + a_{31100} + a_{32000} + a_{41000} + a_{50000}.$$

(See the remarks on partitions of a number in Section 1.2.1.)

---

### EXERCISES — First Set

**1.** $[01]$ What does the notation $\sum_{1 \le j \le n} a_j$ mean, if $n = 3.14$?

**2.** $[10]$ Without using the $\sum$-notation, write out the equivalent of

$$\sum_{0 \le n \le 5} \frac{1}{2n + 1},$$

and also the equivalent of

$$\sum_{0 \le n^2 \le 5} \frac{1}{2n^2 + 1}.$$

**► 3.** $[13]$ Explain why the two results of the previous exercise are different, in spite of rule (b).

**4.** $[10]$ Without using the $\sum$-notation, write out the equivalent of each side of Eq. $(10)$ as a sum of sums for the case $n = 3$.

**► 5.** $[HM20]$ Prove that rule (a) is valid for arbitrary infinite series, provided that the series converge.

**6.** $[HM20]$ Prove that rule (d) is valid for an arbitrary infinite series, provided that any three of the four sums exist.

**7.** $[HM23]$ Given that $c$ is an integer, show that $\sum_{R(j)} a_j = \sum_{R(c-j)} a_{c-j}$, even if both series are infinite.

**8.** $[HM25]$ Find an example of infinite series in which Eq. $(7)$ is false.

**► 9.** $[05]$ Is the derivation of Eq. $(14)$ valid even if $n = -1$?

**10.** $[05]$ Is the derivation of Eq. $(14)$ valid even if $n = -2$?

**11.** $[03]$ What should the right-hand side of Eq. $(14)$ be if $x = 1$?

**12.** $[10]$ What is $1 + \frac{1}{7} + \frac{1}{49} + \frac{1}{343} + \cdots + \bigl(\frac{1}{7}\bigr)^n$?

**13.** $[10]$ Using Eq. $(15)$ and assuming that $m \le n$, evaluate $\sum_{j=m}^n j$.

**14.** $[11]$ Using the result of the previous exercise, evaluate $\sum_{j=m}^n \sum_{k=r}^s jk$.

**► 15.** $[M22]$ Compute the sum $1 \times 2 + 2 \times 2^2 + 3 \times 2^3 + \cdots + n2^n$ for small values of $n$. Do you see the pattern developing in these numbers? If not, discover it by manipulations similar to those leading up to Eq. $(14)$.

<!-- [Vol. 1 | Book Page 35 | PDF Page 51] -->

**16.** $[M22]$ Prove that

$$\sum_{j=0}^n jx^j = \frac{nx^{n+2} - (n + 1)x^{n+1} + x}{(x - 1)^2},$$

if $x \ne 1$, without using mathematical induction.

**► 17.** $[M00]$ Let $S$ be a set of integers. What is $\sum_{j \in S} 1$?

**18.** $[M20]$ Show how to interchange the order of summation as in Eq. $(9)$ given that $R(i)$ is the relation "$n$ is a multiple of $i$" and $S(i, j)$ is the relation "$1 \le j < i$."

**19.** $[20]$ What is $\sum_{j=m}^n (a_j - a_{j-1})$?

**► 20.** $[25]$ Dr. I. J. Matrix has observed a remarkable sequence of formulas:

$$9 \times 1 + 2 = 11,\ 9 \times 12 + 3 = 111,\ 9 \times 123 + 4 = 1111,\ 9 \times 1234 + 5 = 11111.$$

- a) Write the good doctor's great discovery in terms of the $\sum$-notation.
- b) Your answer to part (a) undoubtedly involves the number $10$ as base of the decimal system; generalize this formula so that you get a formula that will perhaps work in any base $b$.
- c) Prove your formula from part (b) by using formulas derived in the text or in exercise 16 above.

**► 21.** $[M25]$ Derive rule (d) from rule (a), using the bracket notation $(16)$.

**► 22.** $[20]$ State the appropriate analogs of Eqs. $(5)$, $(7)$, $(8)$, and $(11)$ for *products* instead of sums.

**23.** $[10]$ Explain why it is a good idea to define $\sum_{R(j)} a_j$ and $\prod_{R(j)} a_j$ as zero and one, respectively, when no integers satisfy $R(j)$.

**24.** $[20]$ Suppose that $R(j)$ is true for only finitely many $j$. By induction on the number of integers satisfying $R(j)$, prove that $\log_b \prod_{R(j)} a_j = \sum_{R(j)} (\log_b a_j)$, assuming that all $a_j > 0$.

**► 25.** $[15]$ Consider the following derivation; is anything amiss?

$$\Biggl( \sum_{i=1}^n a_i \Biggr) \Biggl( \sum_{j=1}^n \frac{1}{a_j} \Biggr) = \sum_{1 \le i \le n} \sum_{1 \le j \le n} \frac{a_i}{a_j} = \sum_{1 \le i \le n} \sum_{1 \le i \le n} \frac{a_i}{a_i} = \sum_{i=1}^n 1 = n.$$

**26.** $[25]$ Show that $\prod_{i=0}^n \prod_{j=0}^i a_i a_j$ may be expressed in terms of $\prod_{i=0}^n a_i$ by manipulating the $\prod$-notation as stated in exercise 22.

**27.** $[M20]$ Generalize the result of exercise 1.2.1–9 by proving that

$$\prod_{j=1}^n (1 - a_j) \ge 1 - \sum_{j=1}^n a_j,$$

assuming that $0 < a_j < 1$.

**28.** $[M22]$ Find a simple formula for $\prod_{j=2}^n (1 - 1/j^2)$.

**► 29.** $[M30]$ (a) Express $\sum_{i=0}^n \sum_{j=0}^i \sum_{k=0}^j a_i a_j a_k$ in terms of the multiple-sum notation explained at the end of the section. (b) Express the same sum in terms of $\sum_{i=0}^n a_i$, $\sum_{i=0}^n a_i^2$, and $\sum_{i=0}^n a_i^3$ [see Eq. $(13)$].

<!-- [Vol. 1 | Book Page 36 | PDF Page 52] -->

**► 30.** $[M23]$ (J. Binet, 1812.) Without using induction, prove the identity

$$\Biggl( \sum_{j=1}^n a_j x_j \Biggr) \Biggl( \sum_{j=1}^n b_j y_j \Biggr) = \Biggl( \sum_{j=1}^n a_j y_j \Biggr) \Biggl( \sum_{j=1}^n b_j x_j \Biggr) + \sum_{1 \le j < k \le n} (a_j b_k - a_k b_j)(x_j y_k - x_k y_j).$$

[An important special case arises when $w_1, \dots, w_n, z_1, \dots, z_n$ are arbitrary complex numbers and we set $a_j = w_j$, $b_j = \bar{z}_j$, $x_j = \bar{w}_j$, $y_j = z_j$:

$$\Biggl( \sum_{j=1}^n |w_j|^2 \Biggr) \Biggl( \sum_{j=1}^n |z_j|^2 \Biggr) = \Biggl| \sum_{j=1}^n w_j z_j \Biggr|^2 + \sum_{1 \le j < k \le n} |w_j \bar{z}_k - w_k \bar{z}_j|^2.$$

The terms $|w_j \bar{z}_k - w_k \bar{z}_j|^2$ are nonnegative, so the famous *Cauchy–Schwarz inequality*

$$\Biggl( \sum_{j=1}^n |w_j|^2 \Biggr) \Biggl( \sum_{j=1}^n |z_j|^2 \Biggr) \ge \Biggl| \sum_{j=1}^n w_j z_j \Biggr|^2$$

is a consequence of Binet's formula.]

**31.** $[M20]$ Use Binet's formula to express the sum $\sum_{1 \le j < k \le n} (u_j - u_k)(v_j - v_k)$ in terms of $\sum_{j=1}^n u_j v_j$, $\sum_{j=1}^n u_j$, and $\sum_{j=1}^n v_j$.

**32.** $[M20]$ Prove that

$$\prod_{j=1}^n \sum_{i=1}^m a_{ij} = \sum_{1 \le i_1, \dots, i_n \le m} a_{i_1 1} \dots a_{i_n n}.$$

**► 33.** $[M30]$ One evening Dr. Matrix discovered some formulas that might even be classed as more remarkable than those of exercise 20:

$$\begin{aligned}
\frac{1}{(a - b)(a - c)} + \frac{1}{(b - a)(b - c)} + \frac{1}{(c - a)(c - b)} &= 0, \\
\frac{a}{(a - b)(a - c)} + \frac{b}{(b - a)(b - c)} + \frac{c}{(c - a)(c - b)} &= 0, \\
\frac{a^2}{(a - b)(a - c)} + \frac{b^2}{(b - a)(b - c)} + \frac{c^2}{(c - a)(c - b)} &= 1, \\
\frac{a^3}{(a - b)(a - c)} + \frac{b^3}{(b - a)(b - c)} + \frac{c^3}{(c - a)(c - b)} &= a + b + c.
\end{aligned}$$

Prove that these formulas are a special case of a general law; let $x_1, x_2, \dots, x_n$ be distinct numbers, and show that

$$\sum_{j=1}^n \Biggl( x_j^r \bigg/ \prod_{\substack{1 \le k \le n \\ k \ne j}} (x_j - x_k) \Biggr) = \begin{cases} 0, & \text{if } 0 \le r < n - 1; \\ 1, & \text{if } r = n - 1; \\ \sum_{j=1}^n x_j, & \text{if } r = n. \end{cases}$$

**34.** $[M25]$ Prove that

$$\sum_{k=1}^n \frac{\prod_{1 \le r \le n,\, r \ne m} (x + k - r)}{\prod_{1 \le r \le n,\, r \ne k} (k - r)} = 1,$$

<!-- [Vol. 1 | Book Page 37 | PDF Page 53] -->

provided that $1 \le m \le n$ and $x$ is arbitrary. For example, if $n = 4$ and $m = 2$, then

$$\frac{x(x - 2)(x - 3)}{(-1)(-2)(-3)} + \frac{(x + 1)(x - 1)(x - 2)}{(1)(-1)(-2)} + \frac{(x + 2)x(x - 1)}{(2)(1)(-1)} + \frac{(x + 3)(x + 1)x}{(3)(2)(1)} = 1.$$

**35.** $[HM20]$ The notation $\sup_{R(j)} a_j$ is used to denote the least upper bound of the elements $a_j$, in a manner exactly analogous to the $\sum$- and $\prod$-notations. (When $R(j)$ is satisfied for only finitely many $j$, the notation $\max_{R(j)} a_j$ is often used to denote the same quantity.) Show how rules (a), (b), (c), and (d) can be adapted for manipulation of *this* notation. In particular discuss the following analog of rule (a):

$$\bigl(\sup_{R(i)} a_i\bigr) + \bigl(\sup_{S(j)} b_j\bigr) = \sup_{R(i)} \bigl(\sup_{S(j)} (a_i + b_j)\bigr),$$

and give a suitable definition for the notation when $R(j)$ is satisfied for *no* $j$.

---

### EXERCISES — Second Set

*Determinants and matrices.* The following interesting problems are for the reader who has experienced at least an introduction to determinants and elementary matrix theory. A determinant may be evaluated by astutely combining the operations of: (a) factoring a quantity out of a row or column; (b) adding a multiple of one row (or column) to another row (or column); (c) expanding by cofactors. The simplest and most often used version of operation (c) is to simply delete the entire first row and column, provided that the element in the upper left corner is $+1$ and the remaining elements in either the entire first row or the entire first column are zero; then evaluate the resulting smaller determinant. In general, the *cofactor* of an element $a_{ij}$ in an $n \times n$ determinant is $(-1)^{i+j}$ times the $(n - 1) \times (n - 1)$ determinant obtained by deleting the row and column in which $a_{ij}$ appeared. The value of a determinant is equal to $\sum a_{ij} \cdot \text{cofactor}(a_{ij})$ summed with either $i$ or $j$ held constant and with the other subscript varying from $1$ to $n$.

If $(b_{ij})$ is the *inverse* of matrix $(a_{ij})$, then $b_{ij}$ equals the cofactor of $a_{ji}$ (*not* $a_{ij}$), divided by the determinant of the whole matrix.

The following types of matrices are of special importance:

$$\begin{array}{c@{\qquad\qquad}c}
\textit{Vandermonde's matrix,} & \textit{Combinatorial matrix,} \\[4pt]
a_{ij} = x_j^i & a_{ij} = y + \delta_{ij}x \\[6pt]
\begin{pmatrix}
x_1 & x_2 & \dots & x_n \\
x_1^2 & x_2^2 & \dots & x_n^2 \\
\vdots & & & \vdots \\
x_1^n & x_2^n & \dots & x_n^n
\end{pmatrix}
&
\begin{pmatrix}
x + y & y & \dots & y \\
y & x + y & \dots & y \\
\vdots & & & \vdots \\
y & y & \dots & x + y
\end{pmatrix}
\end{array}$$

$$\begin{array}{c}
\textit{Cauchy's matrix,} \\[4pt]
a_{ij} = 1/(x_i + y_j) \\[6pt]
\begin{pmatrix}
1/(x_1 + y_1) & 1/(x_1 + y_2) & \dots & 1/(x_1 + y_n) \\
1/(x_2 + y_1) & 1/(x_2 + y_2) & \dots & 1/(x_2 + y_n) \\
\vdots & & & \vdots \\
1/(x_n + y_1) & 1/(x_n + y_2) & \dots & 1/(x_n + y_n)
\end{pmatrix}
\end{array}$$

<!-- [Vol. 1 | Book Page 38 | PDF Page 54] -->

**36.** $[M23]$ Show that the determinant of the combinatorial matrix is $x^{n-1}(x + ny)$.

**► 37.** $[M24]$ Show that the determinant of Vandermonde's matrix is

$$\prod_{1 \le j \le n} x_j \prod_{1 \le i < j \le n} (x_j - x_i).$$

**► 38.** $[M25]$ Show that the determinant of Cauchy's matrix is

$$\prod_{1 \le i < j \le n} (x_j - x_i)(y_j - y_i) \bigg/ \prod_{1 \le i, j \le n} (x_i + y_j).$$

**39.** $[M23]$ Show that the inverse of a combinatorial matrix is a combinatorial matrix with the entries $b_{ij} = \bigl(-y + \delta_{ij}(x + ny)\bigr) / x(x + ny)$.

**40.** $[M24]$ Show that the inverse of Vandermonde's matrix is given by

$$b_{ij} = \Biggl( \sum_{\substack{1 \le k_1 < \cdots < k_{n-j} \le n \\ k_1, \dots, k_{n-j} \ne i}} (-1)^{j-1} x_{k_1} \dots x_{k_{n-j}} \Biggr) \bigg/ x_i \prod_{\substack{1 \le k \le n \\ k \ne i}} (x_k - x_i).$$

Don't be dismayed by the complicated sum in the numerator — it is just the coefficient of $x^{j-1}$ in the polynomial $(x_1 - x) \dots (x_n - x)/(x_i - x)$.

**41.** $[M26]$ Show that the inverse of Cauchy's matrix is given by

$$b_{ij} = \Biggl( \prod_{1 \le k \le n} (x_j + y_k)(x_k + y_i) \Biggr) \bigg/ (x_j + y_i) \Biggl( \prod_{\substack{1 \le k \le n \\ k \ne j}} (x_j - x_k) \Biggr) \Biggl( \prod_{\substack{1 \le k \le n \\ k \ne i}} (y_i - y_k) \Biggr).$$

**42.** $[M18]$ What is the sum of all $n^2$ elements in the inverse of the combinatorial matrix?

**43.** $[M24]$ What is the sum of all $n^2$ elements in the inverse of Vandermonde's matrix? [*Hint:* Use exercise 33.]

**► 44.** $[M26]$ What is the sum of all $n^2$ elements in the inverse of Cauchy's matrix?

**► 45.** $[M25]$ A *Hilbert matrix*, sometimes called an $n \times n$ segment of the (infinite) Hilbert matrix, is a matrix for which $a_{ij} = 1/(i + j - 1)$. Show that this is a special case of Cauchy's matrix, find its inverse, show that each element of the inverse is an integer, and show that the sum of all elements of the inverse is $n^2$. (*Note:* Hilbert matrices have often been used to test various matrix manipulation algorithms, because they are numerically unstable, and they have known inverses. However, it is a mistake to compare the *known* inverse, given in this exercise, to the *computed* inverse of a Hilbert matrix, since the matrix to be inverted must be expressed in rounded numbers beforehand; the inverse of an approximate Hilbert matrix will be somewhat different from the inverse of an exact one, due to the instability present. Since the elements of the inverse are integers, and since the inverse matrix is just as unstable as the original, the inverse can be specified exactly, and one could try to invert the inverse. The integers that appear in the inverse are, however, quite large.) The solution to this problem requires an elementary knowledge of factorials and binomial coefficients, which are discussed in Sections 1.2.5 and 1.2.6.

**► 46.** $[M30]$ Let $A$ be an $m \times n$ matrix, and let $B$ be an $n \times m$ matrix. Given that $1 \le j_1, j_2, \dots, j_m \le n$, let $A_{j_1 j_2 \dots j_m}$ denote the $m \times m$ matrix consisting of columns

<!-- [Vol. 1 | Book Page 39 | PDF Page 55] -->

$j_1, \dots, j_m$ of $A$, and let $B_{j_1 j_2 \dots j_m}$ denote the $m \times m$ matrix consisting of rows $j_1, \dots, j_m$ of $B$. Prove the *Binet–Cauchy identity*

$$\det(AB) = \sum_{1 \le j_1 < j_2 < \cdots < j_m \le n} \det(A_{j_1 j_2 \dots j_m}) \det(B_{j_1 j_2 \dots j_m}).$$

(Note the special cases: (i) $m = n$, (ii) $m = 1$, (iii) $B = A^T$, (iv) $m > n$, (v) $m = 2$.)

**47.** $[M27]$ (C. Krattenthaler.) Prove that

$$\det \begin{pmatrix}
(x + q_2)(x + q_3) & (x + p_1)(x + q_3) & (x + p_1)(x + p_2) \\
(y + q_2)(y + q_3) & (y + p_1)(y + q_3) & (y + p_1)(y + p_2) \\
(z + q_2)(z + q_3) & (z + p_1)(z + q_3) & (z + p_1)(z + p_2)
\end{pmatrix} = (x - y)(x - z)(y - z)(p_1 - q_2)(p_1 - q_3)(p_2 - q_3),$$

and generalize this equation to an identity for an $n \times n$ determinant in $3n - 2$ variables $x_1, \dots, x_n, p_1, \dots, p_{n-1}, q_2, \dots, q_n$. Compare your formula to the result of exercise 38.
