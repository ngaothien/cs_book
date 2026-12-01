<!-- [Vol. 3 | Book Page 22 | PDF Page 33] -->

## \*5.1.2. Permutations of a Multiset

So far we have been discussing permutations of a *set* of elements; this is just a special case of the concept of permutations of a *multiset*. (A multiset is like a set except that it can have repetitions of identical elements. Some basic properties of multisets have been discussed in exercise 4.6.3–19.)

For example, consider the multiset
$$M = \{a, a, a, b, b, c, d, d, d, d\}, \tag{1}$$
which contains $3$ $a$'s, $2$ $b$'s, $1$ $c$, and $4$ $d$'s. We may also indicate the multiplicities of elements in another way, namely
$$M = \{3 \cdot a, \, 2 \cdot b, \, c, \, 4 \cdot d\}. \tag{2}$$
A permutation\* of $M$ is an arrangement of its elements into a row; for example,
$$c \; a \; b \; d \; d \; a \; b \; d \; a \; d.$$
From another point of view we would call this a string of letters, containing $3$ $a$'s, $2$ $b$'s, $1$ $c$, and $4$ $d$'s.

How many permutations of $M$ are possible? If we regarded the elements of $M$ as distinct, by subscripting them $a_1$, $a_2$, $a_3$, $b_1$, $b_2$, $c_1$, $d_1$, $d_2$, $d_3$, $d_4$,

---
\* Sometimes called a "permatution."

<!-- [Vol. 3 | Book Page 23 | PDF Page 34] -->
we would have $10! = 3{,}628{,}800$ permutations, but many of those permutations would actually be the same when we removed the subscripts. In fact, each permutation of $M$ would occur exactly $3!\,2!\,1!\,4! = 288$ times, since we can start with any permutation of $M$ and put subscripts on the $a$'s in $3!$ ways, on the $b$'s (independently) in $2!$ ways, on the $c$ in $1$ way, and on the $d$'s in $4!$ ways. Therefore the true number of permutations of $M$ is
$$\frac{10!}{3!\,2!\,1!\,4!} = 12{,}600.$$
In general, we can see by this same argument that the number of permutations of any multiset is the multinomial coefficient
$$\binom{n}{n_1, n_2, \dots} = \frac{n!}{n_1!\,n_2!\dots}, \tag{3}$$
where $n_1$ is the number of elements of one kind, $n_2$ is the number of another kind, etc., and $n = n_1 + n_2 + \dots$ is the total number of elements.

The number of permutations of a set has been known for more than $1500$ years. The Hebrew *Book of Creation* (c. A.D. 400), which was the earliest literary product of Jewish philosophical mysticism, gives the correct values of the first seven factorials, after which it says "Go on and compute what the mouth cannot express and the ear cannot hear." [*Sefer Yetzirah*, end of Chapter 4. See Solomon Gandz, *Studies in Hebrew Astronomy and Mathematics* (New York: Ktav, 1970), 494–496; Aryeh Kaplan, *Sefer Yetzirah* (York Beach, Maine: Samuel Weiser, 1993).] This is the first known enumeration of permutations in history. The second occurs in the Indian classic *Anuyogadvāra-sutra* (c. 500), rule 97, which gives the formula
$$6 \times 5 \times 4 \times 3 \times 2 \times 1 - 2$$
for the number of permutations of six elements that are neither in ascending nor descending order. [See G. Chakravarti, *Bull. Calcutta Math. Soc.* **24** (1932), 79–88. The *Anuyogadvāra-sutra* is one of the books in the canon of Jainism, a religious sect that flourishes in India.]

The corresponding formula for permutations of multisets seems to have appeared first in the *Lílávatí* of Bháscara Áchárya (c. 1150), sections 270–271. Bháscara stated the rule rather tersely, and illustrated it only with two simple examples $\{2, 2, 1, 1\}$ and $\{4, 8, 5, 5, 5\}$. Consequently the English translations of his work do not all state the rule correctly, although there is little doubt that Bháscara knew what he was talking about. He went on to give the interesting formula
$$\frac{(4 + 8 + 5 + 5 + 5) \times 120 \times 11111}{5 \times 6}$$
for the sum of the $20$ numbers $48555 + 45855 + \dots\,$.

The correct rule for counting permutations when there is only one repeated element was found independently by the German Jesuit scholar Athanasius Kircher in his voluminous treatise on music [*Musurgia Universalis* **2** (Rome: 1650), 5–7.] Kircher was interested in the number of tunes that could be made from

<!-- [Vol. 3 | Book Page 24 | PDF Page 35] -->
a given collection of notes, so he devised what he called "musarithmetic." On pages 18–21 of his treatise he correctly gave the number of permutations of the multiset $\{m \cdot C, \, n \cdot D\}$ for several values of $m$ and $n$, although he didn't reveal his method of calculation except when $n = 1$.

The general rule (3) then appeared in Jean Prestet's *Elémens de Mathématiques* (Paris: 1675), 351–352, one of the very first expositions of combinatorial mathematics to be written in the Western world. Prestet stated the rule correctly for a general multiset, but illustrated it only in the simple case $\{a, a, b, b, c, c\}$. He specifically pointed out that division by the *sum* of the factorials, which he considered to be the natural generalization of Kircher's rule, did not work properly. A few years later, John Wallis's *Discourse of Combinations* (Oxford: 1685), Chapter 2 (published with his *Treatise of Algebra*) gave a clearer and somewhat more detailed discussion of the rule.

In 1965, Dominique Foata introduced an ingenious idea called the "intercalation product," which makes it possible to extend many of the known results about ordinary permutations to the general case of multiset permutations. [See *Publ. Inst. Statistique*, Univ. Paris, **14** (1965), 81–241; also *Lecture Notes in Math.* **85** (Springer, 1969).] Assuming that the elements of a multiset have been linearly ordered in some way, we may consider a *two-line notation* such as
$$\begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix}, \tag{4}$$
where the top line contains the elements of $M$ sorted into nondecreasing order and the bottom line is the permutation itself. The *intercalation product* $\alpha \top \beta$ of two multiset permutations $\alpha$ and $\beta$ is obtained by (a) expressing $\alpha$ and $\beta$ in the two-line notation, (b) juxtaposing these two-line representations, and (c) sorting the columns into nondecreasing order of the top line. The sorting is supposed to be stable, in the sense that left-to-right order of elements in the bottom line is preserved when the corresponding top line elements are equal. For example, $c\;a\;d\;a\;b \top b\;d\;d\;a\;d = c\;a\;b\;d\;d\;a\;b\;d\;a\;d$, since
$$\begin{pmatrix} a & a & b & c & d \\ c & a & d & a & b \end{pmatrix} \top \begin{pmatrix} a & b & d & d & d \\ b & d & d & a & d \end{pmatrix} = \begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix}. \tag{5}$$

It is easy to see that the intercalation product is associative:
$$(\alpha \top \beta) \top \gamma = \alpha \top (\beta \top \gamma); \tag{6}$$
it also satisfies two cancellation laws:
$$\begin{aligned}
\pi \top \alpha = \pi \top \beta \qquad &\text{implies} \qquad \alpha = \beta, \\
\alpha \top \pi = \beta \top \pi \qquad &\text{implies} \qquad \alpha = \beta.
\end{aligned} \tag{7}$$
There is an identity element,
$$\alpha \top \epsilon = \epsilon \top \alpha = \alpha, \tag{8}$$

<!-- [Vol. 3 | Book Page 25 | PDF Page 36] -->
where $\epsilon$ is the null permutation, the "arrangement" of the empty set. Although the commutative law is not valid in general (see exercise 2), we do have
$$\alpha \top \beta = \beta \top \alpha \qquad \text{if $\alpha$ and $\beta$ have no letters in common.} \tag{9}$$

In an analogous fashion we can extend the concept of *cycles* in permutations to cases where elements are repeated; we let
$$(x_1 \quad x_2 \quad \dots \quad x_n) \tag{10}$$
stand for the permutation obtained in two-line form by sorting the columns of
$$\begin{pmatrix} x_1 & x_2 & \dots & x_n \\ x_2 & x_3 & \dots & x_1 \end{pmatrix} \tag{11}$$
by their top elements in a stable manner. For example, we have
$$(d \; b \; d \; d \; a \; c \; a \; a \; b \; d) = \begin{pmatrix} d & b & d & d & a & c & a & a & b & d \\ b & d & d & a & c & a & a & b & d & d \end{pmatrix} = \begin{pmatrix} a & a & a & b & b & c & d & d & d & d \\ c & a & b & d & d & a & b & d & a & d \end{pmatrix},$$
so the permutation (4) is actually a cycle. We might render this cycle in words by saying something like "$d$ goes to $b$ goes to $d$ goes to $d$ goes $\dots$ goes to $d$ goes back." Note that these general cycles do not share all of the properties of ordinary cycles; $(x_1\,x_2\dots x_n)$ is not always the same as $(x_2\dots x_n\,x_1)$.

We observed in Section 1.3.3 that every permutation of a set has a unique representation (up to order) as a product of disjoint cycles, where the "product" of permutations is defined by a law of composition. It is easy to see that *the product of disjoint cycles is exactly the same as their intercalation*; this suggests that we might be able to generalize the previous results, obtaining a unique representation (in some sense) for any permutation of a multiset, as the intercalation of cycles. In fact there are at least two natural ways to do this, each of which has important applications.

Equation (5) shows one way to factor $c\;a\;b\;d\;d\;a\;b\;d\;a\;d$ as the intercalation of shorter permutations; let us consider the general problem of finding all factorizations $\pi = \alpha \top \beta$ of a given permutation $\pi$. It will be helpful to consider a particular permutation, such as
$$\pi = \begin{pmatrix} a & a & b & b & b & b & c & c & c & d & d & d & d & d \\ d & b & c & b & c & a & c & d & a & d & d & b & b & d \end{pmatrix}, \tag{12}$$
as we investigate the factorization problem.

If we can write this permutation $\pi$ in the form $\alpha \top \beta$, where $\alpha$ contains the letter $a$ at least once, then the leftmost $a$ in the top line of the two-line notation for $\alpha$ must appear over the letter $d$, so $\alpha$ must also contain at least one occurrence of the letter $d$. If we now look at the leftmost $d$ in the top line of $\alpha$, we see in the same way that it must appear over the letter $d$, so $\alpha$ must contain at least *two* $d$'s. Looking at the second $d$, we see that $\alpha$ also contains at least one $b$. We have deduced the partial result
$$\alpha = \begin{pmatrix} a & & b & & d & d & \\ d & \dots & & \dots & d & b & \dots \end{pmatrix} \tag{13}$$

<!-- [Vol. 3 | Book Page 26 | PDF Page 37] -->
on the sole assumption that $\alpha$ is a left factor of $\pi$ containing the letter $a$. Proceeding in the same manner, we find that the $b$ in the top line of (13) must appear over the letter $c$, etc. Eventually this process will reach the letter $a$ again, and we can identify this $a$ with the first $a$ if we choose to do so. The argument we have just made essentially proves that any left factor $\alpha$ of (12) that contains the letter $a$ has the form $(d\;d\;b\;c\;d\;b\;b\;c\;a) \top \alpha'$, for some permutation $\alpha'$. (It is convenient to write the $a$ last in the cycle, instead of first; this is permissible since there is only one $a$.) Similarly, if we had assumed that $\alpha$ contains the letter $b$, we would have deduced that $\alpha = (c\;d\;d\;b) \top \alpha''$ for some $\alpha''$.

In general, this argument shows that, if we have any factorization $\alpha \top \beta = \pi$, where $\alpha$ contains a given letter $y$, exactly one cycle of the form
$$(x_1 \; \dots \; x_n \; y), \qquad n \ge 0, \qquad x_1, \dots, x_n \ne y, \tag{14}$$
*is a left factor of $\alpha$.* This cycle is easily determined when $\pi$ and $y$ are given; it is the shortest left factor of $\pi$ that contains the letter $y$. One of the consequences of this observation is the following theorem:

**Theorem A.** *Let the elements of the multiset $M$ be linearly ordered by the relation "$<$". Every permutation $\pi$ of $M$ has a unique representation as the intercalation*
$$\pi = (x_{11}\dots x_{1n_1}y_1) \top (x_{21}\dots x_{2n_2}y_2) \top \dots \top (x_{t1}\dots x_{tn_t}y_t), \qquad t \ge 0, \tag{15}$$
*where the following two conditions are satisfied:*
$$y_1 \le y_2 \le \dots \le y_t \qquad \text{and} \qquad y_i < x_{ij} \quad \text{for } 1 \le j \le n_i, \; 1 \le i \le t. \tag{16}$$
(In other words, the last element in each cycle is smaller than every other element, and the sequence of last elements is in nondecreasing order.)

*Proof.* If $\pi = \epsilon$, we obtain such a factorization by letting $t = 0$. Otherwise we let $y_1$ be the smallest element permuted; and we determine $(x_{11}\dots x_{1n_1}y_1)$, the shortest left factor of $\pi$ containing $y_1$, as in the example above. Now $\pi = (x_{11} \; \dots \; x_{1n_1} \; y_1) \top \rho$ for some permutation $\rho$; by induction on the length, we can write
$$\rho = (x_{21} \; \dots \; x_{2n_2} \; y_2) \top \dots \top (x_{t1} \; \dots \; x_{tn_t} \; y_t), \qquad t \ge 1,$$
where (16) is satisfied. This proves the existence of such a factorization.

Conversely, to prove that the representation (15) satisfying (16) is unique, clearly $t = 0$ if and only if $\pi$ is the null permutation $\epsilon$. When $t > 0$, (16) implies that $y_1$ is the smallest element permuted, and that $(x_{11} \; \dots \; x_{1n_1} \; y_1)$ is the shortest left factor containing $y_1$. Therefore $(x_{11} \; \dots \; x_{1n_1} \; y_1)$ is uniquely determined; by the cancellation law (7) and induction, the representation is unique. $\blacksquare$

For example, the "canonical" factorization of (12), satisfying the given conditions, is
$$(d\;d\;b\;c\;d\;b\;b\;c\;a) \top (b\;a) \top (c\;d\;b) \top (d), \tag{17}$$
if $a < b < c < d$.

<!-- [Vol. 3 | Book Page 27 | PDF Page 38] -->
It is important to note that we can actually drop the parentheses and the $\top$'s in this representation, without ambiguity! Each cycle ends just after the first appearance of the smallest remaining element. So this construction associates the permutation
$$\pi' = d \; d \; b \; c \; d \; b \; b \; c \; a \; b \; a \; c \; d \; b \; d$$
with the original permutation
$$\pi = d \; b \; c \; b \; c \; a \; c \; d \; a \; d \; d \; b \; b \; b \; d.$$
Whenever the two-line representation of $\pi$ had a column of the form $\begin{smallmatrix} y \\ x \end{smallmatrix}$, where $x < y$, the associated permutation $\pi'$ has a corresponding pair of adjacent elements $\dots y\,x \dots\,$. Thus our example permutation $\pi$ has three columns of the form $\begin{smallmatrix} d \\ b \end{smallmatrix}$, and $\pi'$ has three occurrences of the pair $d\,b$. In general this construction establishes the following remarkable theorem:

**Theorem B.** *Let $M$ be a multiset. There is a one-to-one correspondence between the permutations of $M$ such that, if $\pi$ corresponds to $\pi'$, the following conditions hold:*
- *a) The leftmost element of $\pi'$ equals the leftmost element of $\pi$.*
- *b) For all pairs of permuted elements $(x, y)$ with $x < y$, the number of occurrences of the column $\begin{smallmatrix} y \\ x \end{smallmatrix}$ in the two-line notation of $\pi$ is equal to the number of times $x$ is immediately preceded by $y$ in $\pi'$.* $\blacksquare$

When $M$ is a set, this is essentially the same as the "unusual correspondence" we discussed near the end of Section 1.3.3, with unimportant changes. The more general result in Theorem B is quite useful for enumerating special kinds of permutations, since we can often solve a problem based on a two-line constraint more easily than the equivalent problem based on an adjacent-pair constraint.

P. A. MacMahon considered problems of this type in his extraordinary book *Combinatory Analysis* **1** (Cambridge Univ. Press, 1915), 168–186. He gave a constructive proof of Theorem B in the special case that $M$ contains only two different kinds of elements, say $a$ and $b$; his construction for this case is essentially the same as that given here, although he expressed it quite differently. For the case of three different elements $a$, $b$, $c$, MacMahon gave a complicated nonconstructive proof of Theorem B; the general case was first proved constructively by Foata [*Comptes Rendus Acad. Sci.* Paris **258** (1964), 1672–1675].

As a nontrivial example of Theorem B, let us find the number of strings of letters $a$, $b$, $c$ containing exactly
$$\begin{aligned}
A \quad &\text{occurrences of the letter $a$;} \\
B \quad &\text{occurrences of the letter $b$;} \\
C \quad &\text{occurrences of the letter $c$;} \\
k \quad &\text{occurrences of the adjacent pair of letters $ca$;} \\
l \quad &\text{occurrences of the adjacent pair of letters $cb$;} \\
m \quad &\text{occurrences of the adjacent pair of letters $ba$.}
\end{aligned} \tag{18}$$

<!-- [Vol. 3 | Book Page 28 | PDF Page 39] -->
The theorem tells us that this is the same as the number of two-line arrays of the form
$$\begin{array}{c}
\overbrace{\begin{matrix} a & \dots & a \end{matrix}}^{A} \quad \overbrace{\begin{matrix} b & \dots & b \end{matrix}}^{B} \quad \overbrace{\begin{matrix} c & \dots & c \end{matrix}}^{C} \\
\left(\!\! \begin{array}{c}
\underbrace{\begin{matrix} \phantom{a} & \phantom{\dots} & \phantom{a} \\ \sqcup & \dots & \sqcup \end{matrix}}_{A-k-m\text{ $a$'s}} \quad
\underbrace{\begin{matrix} \phantom{b} & \phantom{\dots} & \phantom{b} \\ \sqcup & \dots & \sqcup \end{matrix}}_{m\text{ $a$'s}} \quad
\underbrace{\begin{matrix} \phantom{c} & \phantom{\dots} & \phantom{c} \\ \sqcup & \dots & \sqcup \end{matrix}}_{k\text{ $a$'s}}
\end{array} \!\!\right) \\
\underbrace{\phantom{\begin{matrix} a & \dots & a \end{matrix} \quad \begin{matrix} b & \dots & b \end{matrix}}}_{B-l\text{ $b$'s}} \quad
\underbrace{\phantom{\begin{matrix} c & \dots & c \end{matrix}}}_{l\text{ $b$'s}} \\
\underbrace{\phantom{\begin{matrix} a & \dots & a \end{matrix} \quad \begin{matrix} b & \dots & b \end{matrix} \quad \begin{matrix} c & \dots & c \end{matrix}}}_{C\text{ $c$'s}}
\end{array} \tag{19}$$

The $a$'s can be placed in the second line in
$$\binom{A}{A - k - m}\binom{B}{m}\binom{C}{k} \qquad \text{ways;}$$
then the $b$'s can be placed in the remaining positions in
$$\binom{B + k}{B - l}\binom{C - k}{l} \qquad \text{ways.}$$
The positions that are still vacant must be filled by $c$'s; hence the desired number is
$$\binom{A}{A - k - m}\binom{B}{m}\binom{C}{k}\binom{B + k}{B - l}\binom{C - k}{l}. \tag{20}$$

Let us return to the question of finding all factorizations of a given permutation. Is there such a thing as a "prime" permutation, one that has no intercalation factors except itself and $\epsilon$? The discussion preceding Theorem A leads us quickly to conclude that *a permutation is prime if and only if it is a cycle with no repeated elements.* For if it is such a cycle, our argument proves that there are no left factors except $\epsilon$ and the cycle itself. And if a permutation contains a repeated element $y$, it has a nontrivial cyclic left factor in which $y$ appears only once.

A nonprime permutation can be factored into smaller and smaller pieces until it has been expressed as a product of primes. Furthermore we can show that the factorization is unique, if we neglect the order of factors that commute:

**Theorem C.** *Every permutation of a multiset can be written as a product*
$$\sigma_1 \top \sigma_2 \top \dots \top \sigma_t, \qquad t \ge 0, \tag{21}$$
*where each $\sigma_j$ is a cycle having no repeated elements. This representation is unique, in the sense that any two such representations of the same permutation may be transformed into each other by successively interchanging pairs of adjacent disjoint cycles.*

<!-- [Vol. 3 | Book Page 29 | PDF Page 40] -->
The term "disjoint cycles" means cycles having no elements in common. As an example of this theorem, we can verify that the permutation
$$\begin{pmatrix} a & a & b & b & c & c & d \\ b & a & a & c & d & b & c \end{pmatrix}$$
has exactly five factorizations into primes, namely
$$\begin{aligned}
(a\;b) \top (a) \top (c\;d) \top (b\;c) &= (a\;b) \top (c\;d) \top (a) \top (b\;c) \\
&= (a\;b) \top (c\;d) \top (b\;c) \top (a) \\
&= (c\;d) \top (a\;b) \top (b\;c) \top (a) \\
&= (c\;d) \top (a\;b) \top (a) \top (b\;c).
\end{aligned} \tag{22}$$

*Proof.* We must show that the stated uniqueness property holds. By induction on the length of the permutation, it suffices to prove that if $\rho$ and $\sigma$ are unequal cycles having no repeated elements, and if
$$\rho \top \alpha = \sigma \top \beta,$$
then $\rho$ and $\sigma$ are disjoint, and
$$\alpha = \sigma \top \theta, \qquad \beta = \rho \top \theta,$$
for some permutation $\theta$.

If $y$ is any element of the cycle $\rho$, then any left factor of $\sigma \top \beta$ containing the element $y$ must have $\rho$ as a left factor. So if $\rho$ and $\sigma$ have an element in common, $\sigma$ is a multiple of $\rho$; hence $\sigma = \rho$ (since they are primes), contradicting our assumption. Therefore the cycle containing $y$, having no elements in common with $\sigma$, must be a left factor of $\beta$. The proof is completed by using the cancellation law (7). $\blacksquare$

As an example of Theorem C, let us consider permutations of the multiset $M = \{A \cdot a, \, B \cdot b, \, C \cdot c\}$ consisting of $A$ $a$'s, $B$ $b$'s, and $C$ $c$'s. Let $N(A, B, C, m)$ be the number of permutations of $M$ whose two-line representation contains *no* columns of the forms $\begin{smallmatrix} a \\ a \end{smallmatrix}$, $\begin{smallmatrix} b \\ b \end{smallmatrix}$, $\begin{smallmatrix} c \\ c \end{smallmatrix}$, and exactly $m$ columns of the form $\begin{smallmatrix} a \\ b \end{smallmatrix}$. It follows that there are exactly $A - m$ columns of the form $\begin{smallmatrix} a \\ c \end{smallmatrix}$, $B - m$ of the form $\begin{smallmatrix} c \\ b \end{smallmatrix}$, $C - B + m$ of the form $\begin{smallmatrix} c \\ a \end{smallmatrix}$, $C - A + m$ of the form $\begin{smallmatrix} b \\ c \end{smallmatrix}$, and $A + B - C - m$ of the form $\begin{smallmatrix} b \\ a \end{smallmatrix}$. Hence
$$N(A, B, C, m) = \binom{A}{m}\binom{B}{C - A + m}\binom{C}{B - m}. \tag{23}$$

Theorem C tells us that we can count these permutations in another way: Since columns of the form $\begin{smallmatrix} a \\ a \end{smallmatrix}$, $\begin{smallmatrix} b \\ b \end{smallmatrix}$, $\begin{smallmatrix} c \\ c \end{smallmatrix}$ are excluded, the only possible prime factors of the permutation are
$$(a\;b), \qquad (a\;c), \qquad (b\;c), \qquad (a\;b\;c), \qquad (a\;c\;b). \tag{24}$$
Each pair of these cycles has at least one letter in common, so the factorization into primes is completely unique. If the cycle $(a\;b\;c)$ occurs $k$ times in the factorization, our previous assumptions imply that $(a\;b)$ occurs $m - k$ times,

<!-- [Vol. 3 | Book Page 30 | PDF Page 41] -->
$(b\;c)$ occurs $C - A + m - k$ times, $(a\;c)$ occurs $C - B + m - k$ times, and $(a\;c\;b)$ occurs $A + B - C - 2m + k$ times. Hence $N(A, B, C, m)$ is the number of permutations of these cycles (a multinomial coefficient), summed over $k$:
$$\begin{aligned}
N(A, B, C, m) \\
&= \sum_k \frac{(C + m - k)!}{(m - k)!\,(C - A + m - k)!\,(C - B + m - k)!\,k!\,(A + B - C - 2m + k)!} \\
&= \sum_k \binom{m}{k}\binom{A}{m}\binom{A - m}{C - B + m - k}\binom{C + m - k}{A}.
\end{aligned} \tag{25}$$
Comparing this with (23), we find that the following identity must be valid:
$$\sum_k \binom{m}{k}\binom{A - m}{C - B + m - k}\binom{C + m - k}{A} = \binom{B}{C - A + m}\binom{C}{B - m}. \tag{26}$$
This turns out to be the identity we met in exercise 1.2.6–31, namely
$$\sum_j \binom{M - R + S}{j}\binom{N + R - S}{N - j}\binom{R + j}{M + N} = \binom{R}{M}\binom{S}{N}, \tag{27}$$
with $M = A + B - C - m$, $N = C - B + m$, $R = B$, $S = C$, and $j = C - B + m - k$.

Similarly we can count the number of permutations of $\{A \cdot a, \, B \cdot b, \, C \cdot c, \, D \cdot d\}$ such that the number of columns of various types is specified as follows:
$$\begin{array}{lcccccccc}
\text{Column} & a & a & b & b & c & c & d & d \\[-3pt]
\text{type:} & d & b & a & c & b & d & a & c \\[4pt]
\text{Frequency:} & r & A - r & q & B - q & B - A + r & D - r & A - q & D - A + q
\end{array} \tag{28}$$
(Here $A + C = B + D$.) The possible cycles occurring in a prime factorization of such permutations are then
$$\begin{array}{lcccccc}
\text{Cycle:} & (a\;b) & (b\;c) & (c\;d) & (d\;a) & (a\;b\;c\;d) & (d\;c\;b\;a) \\[4pt]
\text{Frequency:} & A - r - s & B - q - s & D - r - s & A - q - s & s & q - A + r + s
\end{array} \tag{29}$$
for some $s$ (see exercise 12). In this case the cycles $(a\;b)$ and $(c\;d)$ commute with each other, and so do $(b\;c)$ and $(d\;a)$, so we must count the number of distinct prime factorizations. It turns out (see exercise 10) that there is always a unique factorization such that no $(c\;d)$ is immediately followed by $(a\;b)$, and no $(d\;a)$ is immediately followed by $(b\;c)$. Hence by the result of exercise 13, we have
$$\begin{aligned}
\sum_{s, t} \binom{B}{t}\binom{A - q - s}{A - r - s - t}\binom{B + D - r - s - t}{B - q - s} \qquad\qquad\qquad\qquad\qquad\qquad \\
\times \frac{D!}{(D - r - s)!\,(A - q - s)!\,s!\,(q - A + r + s)!} \qquad\qquad \\
= \binom{A}{r}\binom{B + D - A}{D - r}\binom{B}{q}\binom{D}{A - q}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 31 | PDF Page 42] -->
Taking out the factor $\binom{D}{A - q}$ from both sides and simplifying the factorials slightly leaves us with the complicated-looking five-parameter identity
$$\begin{aligned}
\sum_{s, t} \binom{B}{t}\binom{A - r - t}{s}\binom{B + D - r - s - t}{D + q - r - t}\binom{D - A + q}{D - r - s}\binom{A - q}{r + t - q} \qquad\qquad \\
= \binom{A}{r}\binom{B + D - A}{D - r}\binom{B}{q}.
\end{aligned} \tag{30}$$
The sum on $s$ can be performed using (27), and the resulting sum on $t$ is easily evaluated; so, after all this work, we were not fortunate enough to discover any identities that we didn't already know how to derive. But at least we have learned how to count certain kinds of permutations, in two different ways, and these counting techniques are good training for the problems that lie ahead.

### EXERCISES

**1.** $[M05]$ *True or false:* Let $M_1$ and $M_2$ be multisets. If $\alpha$ is a permutation of $M_1$ and $\beta$ is a permutation of $M_2$, then $\alpha \top \beta$ is a permutation of $M_1 \cup M_2$.

**2.** $[10]$ The intercalation of $c\;a\;d\;a\;b$ and $b\;d\;d\;a\;d$ is computed in (5); find the intercalation $b\;d\;d\;a\;d \top c\;a\;d\;a\;b$ that is obtained when the factors are interchanged.

**3.** $[M13]$ Is the converse of (9) valid? In other words, if $\alpha$ and $\beta$ commute under intercalation, must they have no letters in common?

**4.** $[M11]$ The canonical factorization of (12), in the sense of Theorem A, is given in (17) when $a < b < c < d$. Find the corresponding canonical factorization when $d < c < b < a$.

**5.** $[M23]$ Condition (b) of Theorem B requires $x < y$; what would happen if we weakened the relation to $x \le y$?

**6.** $[M15]$ How many strings are there that contain exactly $m$ $a$'s, $n$ $b$'s, and no other letters, with exactly $k$ of the $a$'s preceded immediately by a $b$?

**7.** $[M21]$ How many strings on the letters $a$, $b$, $c$ satisfying conditions (18) begin with the letter $a$? with the letter $b$? with $c$?

▶ **8.** $[20]$ Find all factorizations of (12) into two factors $\alpha \top \beta$.

**9.** $[33]$ Write computer programs that perform the factorizations of a given multiset permutation into the forms mentioned in Theorems A and C.

▶ **10.** $[M30]$ *True or false:* Although the factorization into primes isn't quite unique, according to Theorem C, we can insure uniqueness in the following way: "There is a linear ordering $\prec$ of the set of primes such that every permutation of a multiset has a unique factorization $\sigma_1 \top \sigma_2 \top \dots \top \sigma_n$ into primes subject to the condition that $\sigma_i \preceq \sigma_{i+1}$ whenever $\sigma_i$ commutes with $\sigma_{i+1}$, for $1 \le i < n$."

▶ **11.** $[M26]$ Let $\sigma_1, \sigma_2, \dots, \sigma_t$ be cycles without repeated elements. Define a partial ordering $\prec$ on the $t$ objects $\{x_1, \dots, x_t\}$ by saying that $x_i \prec x_j$ if $i < j$ and $\sigma_i$ has at least one letter in common with $\sigma_j$. Prove the following connection between Theorem C and the notion of (Section 2.2.3): *The number of distinct prime factorizations of $\sigma_1 \top \sigma_2 \top \dots \top \sigma_t$ is the number of ways to sort the given partial ordering topologically.* (For example, corresponding to (22) we find that there are five ways to sort the ordering $x_1 \prec x_2$, $x_3 \prec x_4$, $x_1 \prec x_4$ topologically.) Conversely, given any partial ordering on $t$ elements, there is a set of cycles $\{\sigma_1, \sigma_2, \dots, \sigma_t\}$ that defines it in the stated way.

<!-- [Vol. 3 | Book Page 32 | PDF Page 43] -->
**12.** $[M16]$ Show that (29) is a consequence of the assumptions of (28).

**13.** $[M21]$ Prove that the number of permutations of the multiset
$$\{A \cdot a, \, B \cdot b, \, C \cdot c, \, D \cdot d, \, E \cdot e, \, F \cdot f\}$$
containing no occurrences of the adjacent pairs of letters $ca$ and $db$ is
$$\sum_t \binom{D}{A - t}\binom{A + B + E + F}{t}\binom{A + B + C + E + F - t}{B}\binom{C + D + E + F}{C, D, E, F}.$$

**14.** $[M30]$ One way to define the inverse $\pi^-$ of a general permutation $\pi$, suggested by other definitions in this section, is to interchange the lines of the two-line representation of $\pi$ and then to do a stable sort of the columns in order to bring the top row into nondecreasing order. For example, if $a < b < c < d$, this definition implies that the inverse of $c\;a\;b\;d\;d\;a\;b\;d\;a\;d$ is $a\;c\;d\;a\;d\;a\;b\;b\;d\;d$.

Explore properties of this inversion operation; for example, does it have any simple relation with intercalation products? Can we count the number of permutations such that $\pi = \pi^-$?

▶ **15.** $[M25]$ Prove that the permutation $a_1 \dots a_n$ of the multiset
$$\{n_1 \cdot x_1, \, n_2 \cdot x_2, \dots, n_m \cdot x_m\},$$
where $x_1 < x_2 < \dots < x_n$ and $n_1 + n_2 + \dots + n_m = m$, is a cycle if and only if the directed graph with vertices $\{x_1, x_2, \dots, x_m\}$ and arcs from $x_j$ to $a_{n_1 + \dots + n_j}$ contains precisely one oriented cycle. In the latter case, the number of ways to represent the permutation in cycle form is the length of the oriented cycle. For example, the directed graph corresponding to

![Directed graph in Exercise 15](../../assets/vol3/fig_5_1_2_ex15.png)

and the two ways to represent the permutation as a cycle are $(b\;a\;d\;d\;c\;a\;c\;a\;b\;c)$ and $(c\;a\;d\;d\;c\;a\;c\;b\;a\;b)$.

**16.** $[M35]$ We found the generating function for *inversions* of permutations in the previous section, Eq. 5.1.1–(8), in the special case that a set was being permuted. Show that, in general, if a *multiset* is permuted, the generating function for inversions of $\{n_1 \cdot x_1, n_2 \cdot x_2, \dots\}$ is the "$z$-multinomial coefficient"
$$\binom{n}{n_1, n_2, \dots}_{\!z} = \frac{n!_z}{n_1!_z \, n_2!_z \dots}, \qquad \text{where} \quad m!_z = \prod_{k=1}^m (1 + z + \dots + z^{k-1}).$$
[Compare with (3) and with the definition of $z$-nomial coefficients in Eq. 1.2.6–(40).]

**17.** $[M24]$ Find the average and standard deviation of the number of inversions in a random permutation of a given multiset, using the generating function found in exercise 16.

**18.** $[M30]$ (P. A. MacMahon.) The *index* of a permutation $a_1\,a_2\dots a_n$ was defined in the previous section; and we proved that the number of permutations of a given set that have a given index $k$ is the same as the number of permutations that have $k$ inversions. Does the same result hold for permutations of a given multiset?

<!-- [Vol. 3 | Book Page 33 | PDF Page 44] -->
**19.** $[HM28]$ Define the *Möbius function* $\mu(\pi)$ of a permutation $\pi$ to be $0$ if $\pi$ contains repeated elements, otherwise $(-1)^k$ if $\pi$ is the product of $k$ primes. (Compare with the definition of the ordinary Möbius function, exercise 4.5.2–10.)
- a) Prove that if $\pi \ne \epsilon$, we have
$$\sum \mu(\lambda) = 0,$$
summed over all permutations $\lambda$ that are left factors of $\pi$ (namely all $\lambda$ such that $\pi = \lambda \top \rho$ for some $\rho$).
- b) Given that $x_1 < x_2 < \dots < x_m$ and $\pi = x_{j_1}\,x_{j_2}\dots x_{j_n}$, where $1 \le j_k \le m$ for $1 \le k \le n$, prove that
$$\mu(\pi) = (-1)^n \epsilon(i_1\,i_2\dots i_n), \qquad \text{where} \quad \epsilon(i_1\,i_2\dots i_n) = \operatorname{sign} \prod_{1 \le j < k \le n} (i_k - i_j).$$

▶ **20.** $[HM33]$ (D. Foata.) Let $(a_{ij})$ be any matrix of real numbers. In the notation of exercise 19(b), define $\nu(\pi) = a_{i_1 j_1}\dots a_{i_n j_n}$, where the two-line notation for $\pi$ is
$$\begin{pmatrix} x_{i_1} & x_{i_2} & \dots & x_{i_n} \\ x_{j_1} & x_{j_2} & \dots & x_{j_n} \end{pmatrix}.$$
This function is useful in the computation of generating functions for permutations of a multiset, because $\sum \nu(\pi)$, summed over all permutations $\pi$ of the multiset
$$\{n_1 \cdot x_1, \dots, n_m \cdot x_m\},$$
will be the generating function for the number of permutations satisfying certain restrictions. For example, if we take $a_{ij} = z$ for $i = j$, and $a_{ij} = 1$ for $i \ne j$, then $\sum \nu(\pi)$ is the generating function for the number of "fixed points" (columns in which the top and bottom entries are equal). In order to study $\sum \nu(\pi)$ for all multisets simultaneously, we consider the function
$$G = \sum \pi \nu(\pi)$$
summed over all $\pi$ in the set $\{x_1, \dots, x_m\}^*$ of all permutations of multisets involving the elements $x_1, \dots, x_m$, and we look at the coefficient of $x_1^{n_1}\dots x_m^{n_m}$ in $G$.

In this formula for $G$ we are treating $\pi$ as the product of the $x$'s. For example, when $m = 2$ we have
$$\begin{aligned}
G &= 1 + x_1\nu(x_1) + x_2\nu(x_2) + x_1 x_1\nu(x_1 x_1) + x_1 x_2\nu(x_1 x_2) + x_2 x_1\nu(x_2 x_1) + x_2 x_2\nu(x_2 x_2) + \dots \\
&= 1 + x_1 a_{11} + x_2 a_{22} + x_1^2 a_{11}^2 + x_1 x_2 a_{11} a_{22} + x_1 x_2 a_{21} a_{12} + x_2^2 a_{22}^2 + \dots\,.
\end{aligned}$$
Thus the coefficient of $x_1^{n_1}\dots x_m^{n_m}$ in $G$ is $\sum \nu(\pi)$ summed over all permutations $\pi$ of $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$. It is not hard to see that this coefficient is also the coefficient of $x_1^{n_1}\dots x_m^{n_m}$ in the expression
$$(a_{11}x_1 + \dots + a_{1m}x_m)^{n_1}(a_{21}x_1 + \dots + a_{2m}x_m)^{n_2} \dots (a_{m1}x_1 + \dots + a_{mm}x_m)^{n_m}.$$

The purpose of this exercise is to prove what P. A. MacMahon called a "Master Theorem" in his *Combinatory Analysis* **1** (1915), Section 3, namely the formula
$$G = 1/D, \quad \text{where} \quad D = \det \begin{pmatrix} 1 - a_{11}x_1 & -a_{12}x_2 & \dots & -a_{1m}x_m \\ -a_{21}x_1 & 1 - a_{22}x_2 & & -a_{2m}x_m \\ \vdots & & & \vdots \\ -a_{m1}x_1 & -a_{m2}x_2 & \dots & 1 - a_{mm}x_m \end{pmatrix}.$$

<!-- [Vol. 3 | Book Page 34 | PDF Page 45] -->
For example, if $a_{ij} = 1$ for all $i$ and $j$, this formula gives
$$G = 1/\bigl(1 - (x_1 + x_2 + \dots + x_m)\bigr),$$
and the coefficient of $x_1^{n_1}\dots x_m^{n_m}$ turns out to be $(n_1 + \dots + n_m)!/n_1!\dots n_m!$, as it should. To prove the Master Theorem, show that
- a) $\nu(\pi \top \rho) = \nu(\pi)\nu(\rho)$;
- b) $D = \sum \pi \mu(\pi)\nu(\pi)$, in the notation of exercise 19, summed over all permutations $\pi$ in $\{x_1, \dots, x_m\}^*$;
- c) therefore $D \cdot G = 1$.

**21.** $[M21]$ Given $n_1, \dots, n_m$, and $d \ge 0$, how many permutations $a_1\,a_2\dots a_n$ of the multiset $\{n_1 \cdot 1, \dots, n_m \cdot m\}$ satisfy $a_{j+1} \ge a_j - d$ for $1 \le j < n = n_1 + \dots + n_m$?

**22.** $[M30]$ Let $P(x_1^{n_1}\dots x_m^{n_m})$ denote the set of all possible permutations of the multiset $\{n_1 \cdot x_1, \dots, n_m \cdot x_m\}$, and let $P_0(x_0^{n_0}x_1^{n_1}\dots x_m^{n_m})$ be the subset of $P(x_0^{n_0}x_1^{n_1}\dots x_m^{n_m})$ in which the first $n_0$ elements are $\ne x_0$.
- a) Given a number $t$ with $1 \le t < m$, find a one-to-one correspondence between $P(1^{n_1}\dots m^{n_m})$ and the set of all ordered pairs of permutations that belong respectively to $P_0(0^k 1^{n_1}\dots t^{n_t})$ and $P_0(0^k (t+1)^{n_{t+1}}\dots m^{n_m})$, for some $k \ge 0$. [*Hint:* For each $\pi = a_1\dots a_n \in P(1^{n_1}\dots m^{n_m})$, let $l(\pi)$ be the permutation obtained by replacing $t + 1, \dots, m$ by $0$ and erasing all $0$s in the last $n_{t+1} + \dots + n_m$ positions; similarly, let $r(\pi)$ be the permutation obtained by replacing $1, \dots, t$ by $0$ and erasing all $0$s in the first $n_1 + \dots + n_t$ positions.]
- b) Prove that the number of permutations of $P_0(0^{n_0} 1^{n_1}\dots m^{n_m})$ whose two-line form has $p_j$ columns $\begin{smallmatrix} 0 \\ j \end{smallmatrix}$ and $q_j$ columns $\begin{smallmatrix} j \\ 0 \end{smallmatrix}$ is
$$\frac{\bigl|P(x_1^{p_1}\dots x_m^{p_m} y_1^{n_1-p_1}\dots y_m^{n_m-p_m})\bigr|\,\bigl|P(x_1^{q_1}\dots x_m^{q_m} y_1^{n_1-q_1}\dots y_m^{n_m-q_m})\bigr|}{\bigl|P_0(0^{n_0} 1^{n_1}\dots m^{n_m})\bigr|}.$$
- c) Let $w_1, \dots, w_m, z_1, \dots, z_m$ be complex numbers on the unit circle. Define the weight $w(\pi)$ of a permutation $\pi \in P(1^{n_1}\dots m^{n_m})$ as the product of the weights of its columns in two-line form, where the weight of $\begin{smallmatrix} j \\ k \end{smallmatrix}$ is $w_j/w_k$ if $j$ and $k$ are both $\le t$ or both $> t$, otherwise it is $z_j/z_k$. Prove that the sum of $w(\pi)$ over all $\pi \in P(1^{n_1}\dots m^{n_m})$ is
$$\sum_{k \ge 0} \frac{k!^2 (n_{\le t} - k)!\,(n_{> t} - k)!}{n_1!\dots n_m!} \left| \sum \binom{n_1}{p_1}\dots \binom{n_m}{p_m} \left(\frac{w_1}{z_1}\right)^{p_1} \dots \left(\frac{w_m}{z_m}\right)^{p_m} \right|^2,$$
where $n_{\le t}$ is $n_1 + \dots + n_t$, $n_{> t}$ is $n_{t+1} + \dots + n_m$, and the inner sum is over all $(p_1, \dots, p_m)$ such that $p_{\le t} = p_{> t} = k$.

**23.** $[M23]$ A strand of DNA can be thought of as a word on a four-letter alphabet. Suppose we copy a strand of DNA and break it completely into one-letter bases, then recombine those bases at random. If the resulting strand is placed next to the original, prove that the number of places in which they differ is more likely to be even than odd. [*Hint:* Apply the previous exercise.]

**24.** $[27]$ Consider any relation $R$ that might hold between two unordered pairs of letters; if $\{w, x\}R\{y, z\}$ we say $\{w, x\}$ *preserves* $\{y, z\}$, otherwise $\{w, x\}$ *moves* $\{y, z\}$.

The operation of *transposing* $\begin{smallmatrix} w & x \\ y & z \end{smallmatrix}$ with respect to $R$ replaces $\begin{smallmatrix} w & x \\ y & z \end{smallmatrix}$ by $\begin{smallmatrix} x & w \\ y & z \end{smallmatrix}$ or $\begin{smallmatrix} x & w \\ z & y \end{smallmatrix}$, according as the pair $\{w, x\}$ preserves or moves the pair $\{y, z\}$, assuming that $w \ne x$ and $y \ne z$; if $w = x$ or $y = z$ the transposition always produces $\begin{smallmatrix} x & w \\ z & y \end{smallmatrix}$.

<!-- [Vol. 3 | Book Page 35 | PDF Page 46] -->
The operation of *sorting* a two-line array $\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr)$ with respect to $R$ repeatedly finds the largest $x_j$ such that $x_j > x_{j+1}$ and transposes columns $j$ and $j + 1$, until eventually $x_1 \le \dots \le x_n$. (We do not require $y_1 \dots y_n$ to be a permutation of $x_1 \dots x_n$.)
- a) Given $\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr)$, prove that for every $x \in \{x_1, \dots, x_n\}$ there is a unique $y \in \{y_1, \dots, y_n\}$ such that $\operatorname{sort}\bigl(\begin{smallmatrix} x_1 & \dots & x_n \\ y_1 & \dots & y_n \end{smallmatrix}\bigr) = \operatorname{sort}\bigl(\begin{smallmatrix} x & x'_2 & \dots & x'_n \\ y & y'_2 & \dots & y'_n \end{smallmatrix}\bigr)$ for some $x'_2, y'_2, \dots, x'_n, y'_n$.
- b) Let $\bigl(\begin{smallmatrix} w_1 & \dots & w_k \\ y_1 & \dots & y_k \end{smallmatrix}\bigr) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl(\begin{smallmatrix} x_1 & \dots & x_l \\ z_1 & \dots & z_l \end{smallmatrix}\bigr)$ denote the result of sorting $\bigl(\begin{smallmatrix} w_1 & \dots & w_k & x_1 & \dots & x_l \\ y_1 & \dots & y_k & z_1 & \dots & z_l \end{smallmatrix}\bigr)$ with respect to $R$. For example, if $R$ is always true, $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ is simply juxtaposition; if $R$ is always false, $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ is the intercalation product $\top$. Generalize Theorem A by proving that every permutation $\pi$ of a multiset $M$ has a unique representation of the form
$$\pi = (x_{11}\dots x_{1n_1}\,y_1) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl((x_{21}\dots x_{2n_2}\,y_2) \mathbin{\text{\textcircled{\scriptsize$R$}}} \dots \mathbin{\text{\textcircled{\scriptsize$R$}}} (x_{t1}\dots x_{tn_t}\,y_t)\bigr)$$
satisfying (16), if we redefine cycle notation by letting (11) stand for $(x_2 \dots x_n\,x_1)$ instead of $(x_1\,x_2 \dots x_n)$. For example, suppose $\{w, x\}R\{y, z\}$ means that $w$, $x$, $y$, and $z$ are distinct; then it turns out that the factorization of (12) analogous to (17) is
$$(d\,d\,b\,c\,a) \mathbin{\text{\textcircled{\scriptsize$R$}}} \Bigl((c\,b\,b\,a) \mathbin{\text{\textcircled{\scriptsize$R$}}} \bigl((c\,d\,b) \mathbin{\text{\textcircled{\scriptsize$R$}}} ((d\,b) \mathbin{\text{\textcircled{\scriptsize$R$}}} (d))\bigr)\Bigr).$$
(The operation $\mathbin{\text{\textcircled{\scriptsize$R$}}}$ does not always obey the associative law; parentheses in the generalized factorization should be nested from right to left.)
