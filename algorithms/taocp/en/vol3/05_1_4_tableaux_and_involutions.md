<!-- [Vol. 3 | Book Page 47 | PDF Page 58] -->

## \*5.1.4. Tableaux and Involutions

To complete our survey of the combinatorial properties of permutations, we will discuss some remarkable relations that connect permutations with arrays of integers called tableaux. A *Young tableau of shape* $(n_1, n_2, \ldots, n_m)$, where $n_1 \ge n_2 \ge \cdots \ge n_m > 0$, is an arrangement of $n_1 + n_2 + \cdots + n_m$ distinct integers in an array of left-justified rows, with $n_i$ elements in row $i$, such that the entries of each row are in increasing order from left to right, and the entries of each column are increasing from top to bottom. For example,

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 2 & 5 & 9 & 10 & 15 \\
\hline
3 & 6 & 7 & 13 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 8 & 12 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
11 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{1}$$

<!-- [Vol. 3 | Book Page 48 | PDF Page 59] -->

is a Young tableau of shape $(6, 4, 4, 1)$. Such arrangements were introduced by Alfred Young as an aid to the study of matrix representations of permutations [see *Proc. London Math. Soc.* (2) **28** (1928), 255–292; Bruce E. Sagan, *The Symmetric Group* (Pacific Grove, Calif.: Wadsworth & Brooks/Cole, 1991)]. For simplicity, we will simply say "tableau" instead of "Young tableau."

An *involution* is a permutation that is its own inverse. For example, there are ten involutions of $\{1, 2, 3, 4\}$,

$$\begin{gathered}
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 1 & 3 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 2 & 1 & 4 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 2 & 3 & 1 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 3 & 2 & 4 \end{pmatrix} \\[6pt]
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 4 & 3 & 2 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 4 & 3 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 1 & 4 & 3 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 4 & 1 & 2 \end{pmatrix} \quad
\begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 3 & 2 & 1 \end{pmatrix}
\end{gathered} \tag{2}$$

The term "involution" originated in classical geometry problems; involutions in the general sense considered here were first studied by H. A. Rothe when he introduced the concept of inverses (see Section 5.1.1).

It may appear strange that we should be discussing both tableaux and involutions at the same time, but there is an extraordinary connection between these two apparently unrelated concepts: *The number of involutions of $\{1, 2, \ldots, n\}$ is the same as the number of tableaux that can be formed from the elements $\{1, 2, \ldots, n\}$.* For example, exactly ten tableaux can be formed from $\{1, 2, 3, 4\}$, namely,

$$\begin{gathered}
\begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 3 & 4 \\
\hline
2 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 4 \\
\hline
2 & \multicolumn{1}{c}{} \\
\cline{1-1}
3 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 3 \\
\hline
2 & \multicolumn{1}{c}{} \\
\cline{1-1}
4 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 2 & 4 \\
\hline
3 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \\[8pt]
\begin{array}{|c|c|}
\hline
1 & 2 \\
\hline
3 & \multicolumn{1}{c}{} \\
\cline{1-1}
4 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|c|}
\hline
1 & 2 & 3 \\
\hline
4 & \multicolumn{2}{c}{} \\
\cline{1-1}
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 3 \\
\hline
2 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|c|}
\hline
1 & 2 \\
\hline
3 & 4 \\
\hline
\end{array} \qquad
\begin{array}{|c|}
\hline
1 \\
\hline
2 \\
\hline
3 \\
\hline
4 \\
\hline
\end{array}
\end{gathered} \tag{3}$$

corresponding respectively to the ten involutions $(2)$.

This connection between involutions and tableaux is by no means obvious, and there is probably no very simple way to prove it. The proof we will discuss involves an interesting tableau-construction algorithm that has several other surprising properties. It is based on a special procedure that inserts new elements into a tableau.

For example, suppose that we want to insert the element $8$ into the tableau

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 9 & 12 & 16 \\
\hline
2 & 6 & 10 & 15 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 13 & 14 & \multicolumn{3}{c}{} \\
\cline{1-3}
11 & \multicolumn{5}{c}{} \\
\cline{1-1}
17 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{4}$$

<!-- [Vol. 3 | Book Page 49 | PDF Page 60] -->

The method we will use starts by placing the $8$ into row $1$, in the spot previously occupied by $9$, since $9$ is the least element greater than $8$ in that row. Element $9$ is "bumped down" into row $2$, where it displaces the $10$. The $10$ then "bumps" the $13$ from row $3$ to row $4$; and since row $4$ contains no element greater than $13$, the process terminates by inserting $13$ at the right end of row $4$. Thus, tableau $(4)$ has been transformed into

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 8 & 12 & 16 \\
\hline
2 & 6 & 9 & 15 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 10 & 14 & \multicolumn{3}{c}{} \\
\cline{1-3}
11 & 13 & \multicolumn{4}{c}{} \\
\cline{1-2}
17 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array} \tag{5}$$

A precise description of this process, together with a proof that it always preserves the tableau properties, appears in Algorithm I.

**Algorithm I** (*Insertion into a tableau*). Let $P = (P_{ij})$ be a tableau of positive integers, and let $x$ be a positive integer not in $P$. This algorithm transforms $P$ into another tableau that contains $x$ in addition to its original elements. The new tableau has the same shape as the old, except for the addition of a new position in row $s$, column $t$, where $s$ and $t$ are quantities determined by the algorithm.

(Parenthesized remarks in this algorithm serve to prove its validity, since it is easy to verify inductively that the remarks are valid and that the array $P$ remains a tableau throughout the process. For convenience we will assume that the tableau has been bordered by zeros at the top and left and with $\infty$'s to the right and below, so that $P_{ij}$ is defined for all $i, j \ge 0$. If we define the relation

$$a \lesssim b \qquad \text{if and only if} \qquad a < b \quad \text{or} \quad a = b = 0 \quad \text{or} \quad a = b = \infty, \tag{6}$$

the tableau inequalities can be expressed in the convenient form

$$\begin{aligned}
P_{ij} &= 0 && \text{if and only if} \qquad i = 0 \quad \text{or} \quad j = 0; \\
P_{ij} &\lesssim P_{i(j+1)} && \text{and} \quad P_{ij} \lesssim P_{(i+1)j}, \qquad \text{for all } i, j \ge 0.
\end{aligned} \tag{7}$$

The statement "$x \notin P$" means that either $x = \infty$ or $x \ne P_{ij}$ for all $i, j \ge 0$.)

- **I1.** [Input $x$.] Set $i \leftarrow 1$, set $x_1 \leftarrow x$, and set $j$ to the smallest value such that $P_{1j} = \infty$.
- **I2.** [Find $x_{i+1}$.] (At this point $P_{(i-1)j} < x_i < P_{ij}$ and $x_i \notin P$.) If $x_i < P_{i(j-1)}$, decrease $j$ by $1$ and repeat this step. Otherwise set $x_{i+1} \leftarrow P_{ij}$ and set $r_i \leftarrow j$.
- **I3.** [Replace by $x_i$.] (Now $P_{i(j-1)} < x_i < x_{i+1} = P_{ij} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < x_i < x_{i+1} = P_{ij} \lesssim P_{(i+1)j}$, and $r_i = j$.) Set $P_{ij} \leftarrow x_i$.
- **I4.** [Is $x_{i+1} = \infty$?] (Now $P_{i(j-1)} < P_{ij} = x_i < x_{i+1} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < P_{ij} = x_i < x_{i+1} \lesssim P_{(i+1)j}$, $r_i = j$, and $x_{i+1} \notin P$.) If $x_{i+1} \ne \infty$, increase $i$ by $1$ and return to step I2.

<!-- [Vol. 3 | Book Page 50 | PDF Page 61] -->

- **I5.** [Determine $s$, $t$.] Set $s \leftarrow i$, $t \leftarrow j$, and terminate the algorithm. (At this point the conditions

$$P_{st} \ne \infty \quad \text{and} \quad P_{(s+1)t} = P_{s(t+1)} = \infty \tag{8}$$

are satisfied.) $\blacksquare$

Algorithm I defines a "bumping sequence"

$$x = x_1 < x_2 < \cdots < x_s < x_{s+1} = \infty, \tag{9}$$

as well as an auxiliary sequence of column indices

$$r_1 \ge r_2 \ge \cdots \ge r_s = t; \tag{10}$$

element $P_{ir_i}$ has been changed from $x_{i+1}$ to $x_i$, for $1 \le i \le s$. For example, when we inserted $8$ into $(4)$, the bumping sequence was $8, 9, 10, 13, \infty$, and the auxiliary sequence was $4, 3, 2, 2$. We could have reformulated the algorithm so that it used much less temporary storage; only the current values of $j$, $x_i$, and $x_{i+1}$ need to be remembered. But sequences $(9)$ and $(10)$ have been introduced so that we can prove interesting things about the algorithm.

The key fact we will use about Algorithm I is that it can be run backwards: Given the values of $s$ and $t$ determined in step I5, we can transform $P$ back into its original form again, determining and removing the element $x$ that was inserted. For example, consider $(5)$ and suppose we are told that element $13$ is in the position that used to be blank. Then $13$ must have been bumped down from row $3$ by the $10$, since $10$ is the greatest element less than $13$ in that row; similarly the $10$ must have been bumped from row $2$ by the $9$, and the $9$ must have been bumped from row $1$ by the $8$. Thus we can go from $(5)$ back to $(4)$. The following algorithm specifies this process in detail:

**Algorithm D** (*Deletion from a tableau*). Given a tableau $P$ and positive integers $s$, $t$ satisfying $(8)$, this algorithm transforms $P$ into another tableau, having almost the same shape, but with $\infty$ in column $t$ of row $s$. An element $x$, determined by the algorithm, is deleted from $P$.

(As in Algorithm I, parenthesized assertions are included here to facilitate a proof that $P$ remains a tableau throughout the process.)

- **D1.** [Input $s$, $t$.] Set $j \leftarrow t$, $i \leftarrow s$, $x_{s+1} \leftarrow \infty$.
- **D2.** [Find $x_i$.] (At this point $P_{ij} < x_{i+1} \lesssim P_{(i+1)j}$ and $x_{i+1} \notin P$.) If $P_{i(j+1)} < x_{i+1}$, increase $j$ by $1$ and repeat this step. Otherwise set $x_i \leftarrow P_{ij}$ and $r_i \leftarrow j$.
- **D3.** [Replace by $x_{i+1}$.] (Now $P_{i(j-1)} < P_{ij} = x_i < x_{i+1} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < P_{ij} = x_i < x_{i+1} \lesssim P_{(i+1)j}$, and $r_i = j$.) Set $P_{ij} \leftarrow x_{i+1}$.
- **D4.** [Is $i = 1$?] (Now $P_{i(j-1)} < x_i < x_{i+1} = P_{ij} \lesssim P_{i(j+1)}$, $P_{(i-1)j} < x_i < x_{i+1} = P_{ij} \lesssim P_{(i+1)j}$, and $r_i = j$.) If $i > 1$, decrease $i$ by $1$ and return to step D2.
- **D5.** [Determine $x$.] Set $x \leftarrow x_1$; the algorithm terminates. (Now $0 < x < \infty$.) $\blacksquare$

<!-- [Vol. 3 | Book Page 51 | PDF Page 62] -->

The parenthesized assertions appearing in Algorithms I and D are not only a useful way to prove that the algorithms preserve the tableau structure; they also serve to verify that *Algorithms I and D are perfect inverses of each other*. If we perform Algorithm I first, given some tableau $P$ and some positive integer $x \notin P$, it will insert $x$ and determine positive integers $s$, $t$ satisfying $(8)$; Algorithm D applied to the result will recompute $x$ and will restore $P$. Conversely, if we perform Algorithm D first, given some tableau $P$ and some positive integers $s$, $t$ satisfying $(8)$, it will modify $P$, deleting some positive integer $x$; Algorithm I applied to the result will recompute $s$, $t$ and will restore $P$. The reason is that the parenthesized assertions of steps I3 and D4 are identical, as are the assertions of steps I4 and D3, and these assertions characterize the value of $j$ uniquely. Hence the auxiliary sequences $(9)$, $(10)$ are the same in each case.

Now we are ready to prove a basic property of tableaux:

**Theorem A.** *There is a one-to-one correspondence between the set of all permutations of $\{1, 2, \ldots, n\}$ and the set of ordered pairs $(P, Q)$ of tableaux formed from $\{1, 2, \ldots, n\}$, where $P$ and $Q$ have the same shape.*

(An example of this theorem appears within the proof that follows.)

*Proof.* It is convenient to prove a slightly more general result. Given any two-line array

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}, \qquad \begin{aligned} &q_1 < q_2 < \cdots < q_n, \\ &p_1, p_2, \ldots, p_n \text{ distinct,} \end{aligned} \tag{11}$$

we will construct two corresponding tableaux $P$ and $Q$, where the elements of $P$ are $\{p_1, \ldots, p_n\}$ and the elements of $Q$ are $\{q_1, \ldots, q_n\}$ and the shape of $P$ is the shape of $Q$.

Let $P$ and $Q$ be empty initially. Then, for $i = 1, 2, \ldots, n$ (in this order), do the following operation: Insert $p_i$ into tableau $P$ using Algorithm I; then set $Q_{st} \leftarrow q_i$, where $s$ and $t$ specify the newly filled position of $P$.

For example, if the given permutation is $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$, we obtain

$$\begin{array}{l@{\qquad\qquad}c@{\qquad\qquad}c}
& P & Q \\[6pt]
\text{Insert } 7\text{:} &
\begin{array}{|c|} \hline 7 \\ \hline \end{array} &
\begin{array}{|c|} \hline 1 \\ \hline \end{array} \\[10pt]
\text{Insert } 2\text{:} &
\begin{array}{|c|} \hline 2 \\ \hline 7 \\ \hline \end{array} &
\begin{array}{|c|} \hline 1 \\ \hline 3 \\ \hline \end{array} \\[16pt]
\text{Insert } 9\text{:} &
\begin{array}{|c|c|} \hline 2 & 9 \\ \hline 7 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} \\[16pt]
\text{Insert } 5\text{:} &
\begin{array}{|c|c|} \hline 2 & 5 \\ \hline 7 & 9 \\ \hline \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & 6 \\ \hline \end{array} \\[16pt]
\text{Insert } 3\text{:} &
\begin{array}{|c|c|} \hline 2 & 3 \\ \hline 5 & 9 \\ \hline 7 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array} &
\begin{array}{|c|c|} \hline 1 & 5 \\ \hline 3 & 6 \\ \hline 8 & \multicolumn{1}{c}{} \\ \cline{1-1} \end{array}
\end{array} \tag{12}$$

<!-- [Vol. 3 | Book Page 52 | PDF Page 63] -->

so the tableaux $(P, Q)$ corresponding to $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ are

$$P = \begin{array}{|c|c|}
\hline
2 & 3 \\
\hline
5 & 9 \\
\hline
7 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|}
\hline
1 & 5 \\
\hline
3 & 6 \\
\hline
8 & \multicolumn{1}{c}{} \\
\cline{1-1}
\end{array}\,. \tag{13}$$

It is clear from this construction that $P$ and $Q$ always have the same shape; furthermore, since we always add elements on the periphery of $Q$, in increasing order, $Q$ is a tableau.

Conversely, given two equal-shape tableaux $P$ and $Q$, we can find the corresponding two-line array $(11)$ as follows. Let the elements of $Q$ be

$$q_1 < q_2 < \cdots < q_n.$$

For $i = n, \ldots, 2, 1$ (in this order), let $p_i$ be the element $x$ that is removed when Algorithm D is applied to $P$, using the values $s$ and $t$ such that $Q_{st} = q_i$.

For example, this construction will start with $(13)$ and will successively undo the calculation $(12)$ until $P$ is empty, and $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ is obtained.

Since Algorithms I and D are inverses of each other, the two constructions we have described are inverses of each other, and the one-to-one correspondence has been established. $\blacksquare$

The correspondence defined in the proof of Theorem A has many startling properties, and we will now proceed to derive some of them. The reader is urged to work out the example in exercise 1, in order to become familiar with the construction, before proceeding further.

Once an element has been bumped from row $1$ to row $2$, it doesn't affect row $1$ any longer; furthermore rows $2, 3, \ldots$ are built up from the sequence of bumped elements in exactly the same way as rows $1, 2, \ldots$ are built up from the original permutation. These facts suggest that we can look at the construction of Theorem A in another way, concentrating only on the first rows of $P$ and $Q$. For example, the permutation $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ causes the following action in row $1$, according to $(12)$:

$$\begin{aligned}
1\text{:} &\quad \text{Insert } 7\text{, set } Q_{11} \leftarrow 1. \\
3\text{:} &\quad \text{Insert } 2\text{, bump } 7. \\
5\text{:} &\quad \text{Insert } 9\text{, set } Q_{12} \leftarrow 5. \\
6\text{:} &\quad \text{Insert } 5\text{, bump } 9. \\
8\text{:} &\quad \text{Insert } 3\text{, bump } 5.
\end{aligned} \tag{14}$$

Thus the first row of $P$ is $2\ 3$, and the first row of $Q$ is $1\ 5$. Furthermore, the remaining rows of $P$ and $Q$ are the tableaux corresponding to the "bumped" two-line array

$$\begin{pmatrix} 3 & 6 & 8 \\ 7 & 9 & 5 \end{pmatrix}. \tag{15}$$

In order to study the behavior of the construction on row $1$, we can consider the elements that go into a given column of this row. Let us say that $(q_i, p_i)$ is

<!-- [Vol. 3 | Book Page 53 | PDF Page 64] -->

in *class $t$* with respect to the two-line array

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}, \qquad \begin{aligned} &q_1 < q_2 < \cdots < q_n, \\ &p_1, p_2, \ldots, p_n \text{ distinct,} \end{aligned} \tag{16}$$

if $p_i = P_{1t}$ after Algorithm I has been applied successively to $p_1, p_2, \ldots, p_i$, starting with an empty tableau $P$. (Remember that Algorithm I always inserts the given element into row $1$.)

It is easy to see that $(q_i, p_i)$ is in class $1$ if and only if $p_i$ has $i - 1$ inversions, that is, if and only if $p_i = \min\{p_1, p_2, \ldots, p_i\}$ is a "left-to-right minimum." If we cross out the columns of class $1$ in $(16)$, we obtain another two-line array

$$\begin{pmatrix} q'_1 & q'_2 & \ldots & q'_m \\ p'_1 & p'_2 & \ldots & p'_m \end{pmatrix} \tag{17}$$

such that $(q, p)$ is in class $t$ with respect to $(17)$ if and only if it is in class $t + 1$ with respect to $(16)$. The operation of going from $(16)$ to $(17)$ represents removing the leftmost position of row $1$. This gives us a systematic way to determine the classes. For example in $\binom{1\ 3\ 5\ 6\ 8}{7\ 2\ 9\ 5\ 3}$ the elements that are left-to-right minima are $7$ and $2$, so class $1$ is $\{(1, 7), (3, 2)\}$; in the remaining array $\binom{5\ 6\ 8}{9\ 5\ 3}$ all elements are minima, so class $2$ is $\{(5, 9), (6, 5), (8, 3)\}$. In the "bumped" array $(15)$, class $1$ is $\{(3, 7), (8, 5)\}$ and class $2$ is $\{(6, 9)\}$.

For any fixed value of $t$, the elements of class $t$ can be labeled

$$(q_{i_1}, p_{i_1}), \ldots, (q_{i_k}, p_{i_k})$$

in such a way that

$$\begin{aligned}
q_{i_1} &< q_{i_2} < \cdots < q_{i_k}, \\
p_{i_1} &> p_{i_2} > \cdots > p_{i_k},
\end{aligned} \tag{18}$$

since the tableau position $P_{1t}$ takes on the decreasing sequence of values $p_{i_1}, \ldots, p_{i_k}$ as the insertion algorithm proceeds. At the end of the construction we have

$$P_{1t} = p_{i_k}, \qquad Q_{1t} = q_{i_1}; \tag{19}$$

and the "bumped" two-line array that defines rows $2, 3, \ldots$ of $P$ and $Q$ contains the columns

$$\begin{pmatrix} q_{i_2} & q_{i_3} & \ldots & q_{i_k} \\ p_{i_1} & p_{i_2} & \ldots & p_{i_{k-1}} \end{pmatrix} \tag{20}$$

plus other columns formed in a similar way from the other classes.

These observations lead to a simple method for calculating $P$ and $Q$ by hand (see exercise 3), and they also provide us with the means to prove a rather unexpected result:

**Theorem B.** *If the permutation*

$$\begin{pmatrix} 1 & 2 & \ldots & n \\ a_1 & a_2 & \ldots & a_n \end{pmatrix}$$

*corresponds to tableaux $(P, Q)$ in the construction of Theorem A, then the inverse permutation corresponds to $(Q, P)$.*

<!-- [Vol. 3 | Book Page 54 | PDF Page 65] -->

This fact is quite startling, since $P$ and $Q$ are formed by such completely different methods in Theorem A, and since the inverse of a permutation is obtained by juggling the columns of the two-line array rather capriciously.

*Proof.* Suppose that we have a two-line array $(16)$; interchanging the lines and sorting the columns so that the new top line is in increasing order gives the "inverse" array

$$\begin{aligned}
\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix}^- &= \begin{pmatrix} p_1 & p_2 & \ldots & p_n \\ q_1 & q_2 & \ldots & q_n \end{pmatrix} \\
&= \begin{pmatrix} p'_1 & p'_2 & \ldots & p'_n \\ q'_1 & q'_2 & \ldots & q'_n \end{pmatrix}, \qquad \begin{aligned} &p'_1 < p'_2 < \cdots < p'_n; \\ &q'_1, q'_2, \ldots, q'_n \text{ distinct.} \end{aligned}
\end{aligned} \tag{21}$$

We will show that this operation corresponds to interchanging $P$ and $Q$ in the construction of Theorem A.

Exercise 2 reformulates our remarks about class determination so that the class of $(q_i, p_i)$ doesn't depend on the fact that $q_1, q_2, \ldots, q_n$ are in ascending order. Since the resulting condition is symmetrical in the $q$'s and the $p$'s, the operation $(21)$ does not destroy the class structure; if $(q, p)$ is in class $t$ with respect to $(16)$, then $(p, q)$ is in class $t$ with respect to $(21)$. If we therefore arrange the elements of the latter class $t$ as

$$\begin{aligned}
p_{i_k} &< \cdots < p_{i_2} < p_{i_1}, \\
q_{i_k} &> \cdots > q_{i_2} > q_{i_1},
\end{aligned} \tag{22}$$

by analogy with $(18)$, we have

$$P_{1t} = q_{i_1}, \qquad Q_{1t} = p_{i_k} \tag{23}$$

as in $(19)$, and the columns

$$\begin{pmatrix} p_{i_{k-1}} & \ldots & p_{i_2} & p_{i_1} \\ q_{i_k} & \ldots & q_{i_3} & q_{i_2} \end{pmatrix} \tag{24}$$

go into the "bumped" array as in $(20)$. Hence the first rows of $P$ and $Q$ are interchanged. Furthermore the "bumped" two-line array for $(21)$ is the inverse of the "bumped" two-line array for $(16)$, so the proof is completed by induction on the number of rows in the tableaux. $\blacksquare$

**Corollary.** *The number of tableaux that can be formed from $\{1, 2, \ldots, n\}$ is the number of involutions on $\{1, 2, \ldots, n\}$.*

*Proof.* If $\pi$ is an involution corresponding to $(P, Q)$, then $\pi = \pi^-$ corresponds to $(Q, P)$; hence $P = Q$. Conversely, if $\pi$ is any permutation corresponding to $(P, P)$, then $\pi^-$ also corresponds to $(P, P)$; hence $\pi = \pi^-$. So there is a one-to-one correspondence between involutions $\pi$ and tableaux $P$. $\blacksquare$

It is clear that the upper-left corner element of a tableau is always the smallest. This suggests a possible way to sort a set of numbers: First we can put the numbers into a tableau, by using Algorithm I repeatedly; this brings the smallest element to the corner. Then we delete the smallest element, rearranging

<!-- [Vol. 3 | Book Page 55 | PDF Page 66] -->

the remaining elements so that they form another tableau; then we delete the new smallest element; and so on.

Let us therefore consider what happens when we delete the corner element from the tableau

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 7 & 11 & 15 \\
\hline
2 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 9 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & 12 & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,. \tag{25}$$

If the $1$ is removed, the $2$ must come to take its place. Then we can move the $4$ up to where the $2$ was, but we can't move the $10$ to the position of the $4$; the $9$ can be moved instead, then the $12$ in place of the $9$. In general, we are led to the following procedure.

**Algorithm S** (*Delete corner element*). Given a tableau $P$, this algorithm deletes the upper left corner element of $P$ and moves other elements so that the tableau properties are preserved. The notational conventions of Algorithms I and D are used.

- **S1.** [Initialize.] Set $r \leftarrow 1$, $s \leftarrow 1$.
- **S2.** [Done?] If $P_{rs} = \infty$, the process is complete.
- **S3.** [Compare.] If $P_{(r+1)s} \lesssim P_{r(s+1)}$, go to step S5. (We examine the elements just below and to the right of the vacant cell, and we will move the smaller of the two.)
- **S4.** [Shift left.] Set $P_{rs} \leftarrow P_{r(s+1)}$, $s \leftarrow s + 1$, and return to S3.
- **S5.** [Shift up.] Set $P_{rs} \leftarrow P_{(r+1)s}$, $r \leftarrow r + 1$, and return to S2. $\blacksquare$

It is easy to prove that $P$ is still a tableau after Algorithm S has deleted its corner element (see exercise 10). So if we repeat Algorithm S until $P$ is empty, we can read out its elements in increasing order. Unfortunately this doesn't turn out to be as efficient a sorting algorithm as other methods we will see; its minimum running time is proportional to $n^{1.5}$, but similar algorithms that use trees instead of tableau structures have an execution time on the order of $n \log n$.

In spite of the fact that Algorithm S doesn't lead to a superbly efficient sorting algorithm, it has some very interesting properties.

**Theorem C** (M. P. Schützenberger). *If $P$ is the tableau formed by the construction of Theorem A from the permutation $a_1 a_2 \ldots a_n$, and if*

$$a_i = \min\{a_1, a_2, \ldots, a_n\},$$

*then Algorithm S changes $P$ to the tableau corresponding to $a_1 \ldots a_{i-1} a_{i+1} \ldots a_n$.*

*Proof.* See exercise 13. $\blacksquare$

<!-- [Vol. 3 | Book Page 56 | PDF Page 67] -->

After we apply Algorithm S to a tableau, let us put the deleted element into the newly vacated place $P_{rs}$, but in *italic type* to indicate that it isn't really part of the tableau. For example, after applying this procedure to the tableau $(25)$ we would have

$$\begin{array}{|c|c|c|c|c|c|}
\hline
2 & 3 & 5 & 7 & 11 & 15 \\
\hline
4 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
9 & 12 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,,$$

and two more applications yield

$$\begin{array}{|c|c|c|c|c|c|}
\hline
4 & 5 & 7 & 11 & 15 & \mathit{2} \\
\hline
6 & 8 & 13 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
9 & 12 & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,.$$

Continuing until all elements are removed gives

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\mathit{16} & \mathit{14} & \mathit{13} & \mathit{12} & \mathit{10} & \mathit{2} \\
\hline
\mathit{15} & \mathit{9} & \mathit{6} & \mathit{4} & \multicolumn{2}{c}{} \\
\cline{1-4}
\mathit{11} & \mathit{5} & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
\mathit{8} & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
\mathit{7} & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,, \tag{26}$$

which has the same shape as the original tableau $(25)$. This configuration may be called a *dual tableau*, since it is like a tableau except that the "dual order" has been used (reversing the roles of $<$ and $>$). Let us denote the dual tableau formed from $P$ in this way by the symbol $P^S$.

From $P^S$ we can determine $P$ uniquely; in fact, we can obtain the original tableau $P$ from $P^S$, by applying exactly the same algorithm — but reversing the order and the roles of italic and regular type, since $P^S$ is a dual tableau. For example, two steps of the algorithm applied to $(26)$ give

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\mathit{14} & \mathit{13} & \mathit{12} & \mathit{10} & \mathit{2} & 15 \\
\hline
\mathit{11} & \mathit{9} & \mathit{6} & \mathit{4} & \multicolumn{2}{c}{} \\
\cline{1-4}
\mathit{8} & \mathit{5} & \mathit{3} & \multicolumn{3}{c}{} \\
\cline{1-3}
\mathit{7} & \mathit{1} & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,,$$

and eventually $(25)$ will be reproduced again! This remarkable fact is one of the consequences of our next theorem.

<!-- [Vol. 3 | Book Page 57 | PDF Page 68] -->

**Theorem D** (C. Schensted, M. P. Schützenberger). *Let*

$$\begin{pmatrix} q_1 & q_2 & \ldots & q_n \\ p_1 & p_2 & \ldots & p_n \end{pmatrix} \tag{27}$$

*be the two-line array corresponding to the tableaux $(P, Q)$.*
- a) *Using dual (reverse) order on the $q$'s, but not on the $p$'s, the two-line array*

$$\begin{pmatrix} q_n & \ldots & q_2 & q_1 \\ p_n & \ldots & p_2 & p_1 \end{pmatrix} \tag{28}$$

*corresponds to $\bigl(P^T, (Q^S)^T\bigr)$.*

As usual, "$T$" denotes the operation of transposing rows and columns; $P^T$ is a tableau, while $(Q^S)^T$ is a dual tableau, since the order of the $q$'s is reversed.
- b) *Using dual order on the $p$'s, but not on the $q$'s, the two-line array $(27)$ corresponds to $\bigl((P^S)^T, Q^T\bigr)$.*
- c) *Using dual order on both the $p$'s and the $q$'s, the two-line array $(28)$ corresponds to $(P^S, Q^S)$.*

*Proof.* No simple proof of this theorem is known. The fact that case (a) corresponds to $(P^T, X)$ for some dual tableau $X$ is proved in exercise 5; hence by Theorem B, case (b) corresponds to $(Y, Q^T)$ for some dual tableau $Y$, and $Y$ must have the shape of $P^T$.

Let $p_i = \min\{p_1, \ldots, p_n\}$; since $p_i$ is the "largest" element in the dual order, it appears on the periphery of $Y$, and it doesn't bump any elements in the construction of Theorem A. Thus, if we successively insert $p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_n$ using the dual order, we get $Y - \{p_i\}$, that is, $Y$ with $p_i$ removed. By Theorem C if we successively insert $p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_n$ using the normal order, we get the tableau $d(P)$ obtained by applying Algorithm S to $P$. By induction on $n$, $Y - \{p_i\} = \bigl(d(P)^S\bigr)^T$. But since

$$(P^S)^T - \{p_i\} = \bigl(d(P)^S\bigr)^T, \tag{29}$$

by definition of the operation $S$, and since $Y$ has the same shape as $(P^S)^T$, we must have $Y = (P^S)^T$.

This proves part (b), and part (a) follows by an application of Theorem B. Applying parts (a) and (b) successively then shows that case (c) corresponds to $\bigl(((P^T)^S)^T, ((Q^S)^T)^T\bigr)$; and this is $(P^S, Q^S)$ since $(P^S)^T = (P^T)^S$ by the row-column symmetry of operation $S$. $\blacksquare$

In particular, this theorem establishes two surprising facts about the tableau insertion algorithm: If successive insertion of distinct elements $p_1, \ldots, p_n$ into an empty tableau yields tableau $P$, insertion in the opposite order $p_n, \ldots, p_1$ yields the *transposed* tableau $P^T$. And if we not only insert the $p$'s in this order $p_n, \ldots, p_1$ but also interchange the roles of $<$ and $>$, as well as $0$ and $\infty$, in the insertion process, we obtain the dual tableau $P^S$. The reader is urged to try out these processes on some simple examples. The unusual nature of these coincidences might lead us to suspect that some sort of witchcraft is operating

<!-- [Vol. 3 | Book Page 58 | PDF Page 69] -->

behind the scenes! No simple explanation for these phenomena is yet known; there seems to be no obvious way to prove even that case (c) corresponds to tableaux having the same *shape* as $P$ and $Q$, although the characterization of classes in exercise 2 does provide a significant clue.

The correspondence of Theorem A was given by G. de B. Robinson [*American J. Math.* **60** (1938), 745–760, §5], in a somewhat vague and different form, as part of his solution to a rather difficult problem in group theory. Robinson stated Theorem B without proof. Many years later, C. Schensted independently rediscovered the correspondence, which he described in terms of "bumping" as we have done in Algorithm I; Schensted also proved the "$P$" part of Theorem D(a) [see *Canadian J. Math.* **13** (1961), 179–191]. M. P. Schützenberger [*Math. Scand.* **12** (1963), 117–128] proved Theorem C and the "$Q$" part of Theorem D(a), from which (b) and (c) follow. It is possible to extend the correspondence to permutations of *multisets*; the case that $p_1, \ldots, p_n$ need not be distinct was considered by Schensted, and the "ultimate" generalization to the case that both the $p$'s and the $q$'s may contain repeated elements was investigated by Knuth [*Pacific J. Math.* **34** (1970), 709–727].

Let us now turn to a related question: *How many tableaux formed from $\{1, 2, \ldots, n\}$ have a given shape $(n_1, n_2, \ldots, n_m)$, where $n_1 + n_2 + \cdots + n_m = n$?* If we denote this number by $f(n_1, n_2, \ldots, n_m)$, and if we allow the parameters $n_j$ to be arbitrary integers, the function $f$ must satisfy the relations

$$\begin{aligned}
f(n_1, n_2, \ldots, n_m) &= 0 \qquad \text{unless} \qquad n_1 \ge n_2 \ge \cdots \ge n_m \ge 0; \tag{30} \\
f(n_1, n_2, \ldots, n_m, 0) &= f(n_1, n_2, \ldots, n_m); \tag{31} \\
f(n_1, n_2, \ldots, n_m) &= f(n_1 - 1, n_2, \ldots, n_m) + f(n_1, n_2 - 1, \ldots, n_m) \\
&\qquad\qquad\qquad\qquad\qquad + \cdots + f(n_1, n_2, \ldots, n_m - 1), \\
&\qquad\qquad \text{if} \quad n_1 \ge n_2 \ge \cdots \ge n_m \ge 1. \tag{32}
\end{aligned}$$

Recurrence $(32)$ comes from the fact that a tableau with its largest element removed is always another tableau; for example, the number of tableaux of shape $(6, 4, 4, 1)$ is $f(5, 4, 4, 1) + f(6, 3, 4, 1) + f(6, 4, 3, 1) + f(6, 4, 4, 0) = f(5, 4, 4, 1) + f(6, 4, 3, 1) + f(6, 4, 4)$, since every tableau of shape $(6, 4, 4, 1)$ on $\{1, 2, \ldots, 15\}$ is formed by inserting the element $15$ into the appropriate place in a tableau of shape $(5, 4, 4, 1)$, $(6, 4, 3, 1)$, or $(6, 4, 4)$. Schematically,

![Equation (33): Schematic tableau recurrence](../../assets/vol3/fig_05_01_4_eq33.png)

$$\tag{33}$$

The function $f(n_1, n_2, \ldots, n_m)$ that satisfies these relations has a fairly simple form,

$$f(n_1, n_2, \ldots, n_m) = \frac{\Delta(n_1 + m - 1, n_2 + m - 2, \ldots, n_m)\,n!}{(n_1 + m - 1)!\,(n_2 + m - 2)!\,\ldots\,n_m!}, \tag{34}$$

<!-- [Vol. 3 | Book Page 59 | PDF Page 70] -->

provided that the relatively mild conditions

$$n_1 + m - 1 \ge n_2 + m - 2 \ge \cdots \ge n_m$$

are satisfied; here $\Delta$ denotes the "square root of the discriminant" function

$$\Delta(x_1, x_2, \ldots, x_m) = \det \begin{pmatrix}
x_1^{m-1} & x_2^{m-1} & \ldots & x_m^{m-1} \\
\vdots & \vdots & & \vdots \\
x_1^2 & x_2^2 & & x_m^2 \\
x_1 & x_2 & & x_m \\
1 & 1 & \ldots & 1
\end{pmatrix} = \prod_{1 \le i < j \le m} (x_i - x_j). \tag{35}$$

Formula $(34)$ was derived by G. Frobenius [*Sitzungsberichte preuß. Akad. der Wissenschaften* (1900), 516–534, §3], in connection with an equivalent problem in group theory, using a rather deep group-theoretical argument; a combinatorial proof was given independently by MacMahon [*Philosophical Trans.* **A209** (1909), 153–175]. The formula can be established by induction, since relations $(30)$ and $(31)$ are readily proved and $(32)$ follows by setting $y = -1$ in the identity of exercise 17.

Theorem A gives a remarkable identity in connection with this formula for the number of tableaux. If we sum over all shapes, we have

$$\begin{aligned}
n! &= \sum_{\substack{k_1 \ge k_2 \ge \cdots \ge k_n \ge 0 \\ k_1 + k_2 + \cdots + k_n = n}} f(k_1, k_2, \ldots, k_n)^2 \\
&= n!^2 \sum_{\substack{k_1 \ge k_2 \ge \cdots \ge k_n \ge 0 \\ k_1 + k_2 + \cdots + k_n = n}} \frac{\Delta(k_1 + n - 1, k_2 + n - 2, \ldots, k_n)^2}{(k_1 + n - 1)!^2\,(k_2 + n - 2)!^2\,\ldots\,k_n!^2} \\
&= n!^2 \sum_{\substack{q_1 > q_2 > \cdots > q_n \ge 0 \\ q_1 + q_2 + \cdots + q_n = (n+1)n/2}} \frac{\Delta(q_1, q_2, \ldots, q_n)^2}{q_1!^2\,q_2!^2\,\ldots\,q_n!^2};
\end{aligned}$$

hence

$$\sum_{\substack{q_1 + q_2 + \cdots + q_n = (n+1)n/2 \\ q_1, q_2, \ldots, q_n \ge 0}} \frac{\Delta(q_1, q_2, \ldots, q_n)^2}{q_1!^2\,q_2!^2\,\ldots\,q_n!^2} = 1. \tag{36}$$

The inequalities $q_1 > q_2 > \cdots > q_n$ have been removed in the latter sum, since the summand is a symmetric function of the $q$'s that vanishes when $q_i = q_j$. A similar identity appears in exercise 24.

The formula for the number of tableaux can also be expressed in much more interesting way, based on the idea of "hooks." The *hook* corresponding to a cell in a tableau is defined to be the cell itself plus the cells lying below and to its right. For example, the shaded area in Fig. 5 is the hook corresponding to cell $(2, 3)$ in row $2$, column $3$; it contains six cells. Each cell of Fig. 5 has been filled in with the length of its hook.

<!-- [Vol. 3 | Book Page 60 | PDF Page 71] -->

![Fig. 5. Hooks and hook lengths.](../../assets/vol3/fig_05_05_hooks_and_hook_lengths.png)

If the shape of the tableau is $(n_1, n_2, \ldots, n_m)$, the longest hook has length $n_1 + m - 1$. Further examination of the hook lengths shows that row $1$ contains all the lengths $n_1 + m - 1$, $n_1 + m - 2$, $\ldots$, $1$ *except* for $(n_1 + m - 1) - (n_m)$, $(n_1 + m - 1) - (n_{m-1} + 1)$, $\ldots$, $(n_1 + m - 1) - (n_2 + m - 1)$. In Fig. 5, for example, the hook lengths in row $1$ are $12, 11, 10, \ldots, 1$ except for $10, 9, 6, 3, 2$; the exceptions correspond to five nonexistent hooks, from nonexistent cells $(6, 3)$, $(5, 3)$, $(4, 5)$, $(3, 7)$, $(2, 7)$ leading up to cell $(1, 7)$. Similarly, row $j$ contains all lengths $n_j + m - j, \ldots, 1$, except for $(n_j + m - j) - (n_m)$, $\ldots$, $(n_j + m - j) - (n_{j+1} + m - j - 1)$. It follows that the product of all the hook lengths is equal to

$$\frac{(n_1 + m - 1)!\,(n_2 + m - 2)!\,\ldots\,n_m!}{\Delta(n_1 + m - 1, n_2 + m - 2, \ldots, n_m)}.$$

This is just what happens in Eq. $(34)$, so we have derived the following celebrated result due to J. S. Frame, G. de B. Robinson, and R. M. Thrall [*Canadian J. Math.* **6** (1954), 316–318]:

**Theorem H.** *The number of tableaux on $\{1, 2, \ldots, n\}$ having a specified shape is $n!$ divided by the product of the hook lengths.* $\blacksquare$

Since this is such a simple rule, it deserves a simple proof; a heuristic argument runs as follows: Each element of the tableau is the smallest in its hook. If we fill the tableau shape at random, the probability that cell $(i, j)$ will contain the minimum element of the corresponding hook is the reciprocal of the hook length; multiplying these probabilities over all $i$ and $j$ gives Theorem H. But unfortunately this argument is fallacious, since the probabilities are far from independent! No direct proof of Theorem H, based on combinatorial properties of hooks used correctly, was known until 1992 (see exercise 39), although researchers did discover several instructive indirect proofs (exercises 35, 36, and 38).

Theorem H has an interesting connection with the enumeration of trees, which we considered in Chapter 2. We observed that binary trees with $n$ nodes correspond to permutations that can be obtained with a stack, and that such permutations correspond to sequences $a_1 a_2 \ldots a_{2n}$ of $n$ $\text{S}$'s and $n$ $\text{X}$'s, where the number of $\text{S}$'s is never less than the number of $\text{X}$'s as we read from left to right. (See exercises 2.2.1–3 and 2.3.1–6.) The latter sequences correspond in a natural way to tableaux of shape $(n, n)$; we place in row $1$ the indices $i$ such that $a_i = \text{S}$, and in row $2$ we put those indices with $a_i = \text{X}$. For example, the sequence

$$\text{S S S X X S S X X S X X}$$

<!-- [Vol. 3 | Book Page 61 | PDF Page 72] -->

corresponds to the tableau

$$\begin{array}{|c|c|c|c|c|c|}
\hline
1 & 2 & 3 & 6 & 7 & 10 \\
\hline
4 & 5 & 8 & 9 & 11 & 12 \\
\hline
\end{array}\,. \tag{37}$$

The column constraint is satisfied in this tableau if and only if the number of $\text{X}$'s never exceeds the number of $\text{S}$'s from left to right. By Theorem H, the number of tableaux of shape $(n, n)$ is

$$\frac{(2n)!}{(n + 1)!\,n!};$$

so this is the number of binary trees, in agreement with Eq. 2.3.4.4–(14). Furthermore, this argument solves the more general "ballot problem" considered in the answer to exercise 2.2.1–4, if we use tableaux of shape $(n, m)$ for $n \ge m$. So Theorem H includes some rather complex enumeration problems as simple special cases.

Any tableau $A$ of shape $(n, n)$ on the elements $\{1, 2, \ldots, 2n\}$ corresponds to two tableaux $(P, Q)$ of the same shape, in the following way suggested by MacMahon [*Combinatory Analysis* **1** (1915), 130–131]: Let $P$ consist of the elements $\{1, \ldots, n\}$ as they appear in $A$; then $Q$ is formed by taking the remaining elements, rotating the configuration by $180^\circ$, and replacing $n + 1, n + 2, \ldots, 2n$ by $n, n - 1, \ldots, 1$, respectively. For example, $(37)$ splits into

$$\begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 6 \\
\hline
4 & 5 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}
\qquad \text{and} \qquad
\begin{array}{c c|c|c|}
\cline{3-4}
& & 7 & 10 \\
\hline
\multicolumn{1}{|c|}{8} & 9 & 11 & 12 \\
\hline
\end{array}\,;$$

rotation and renaming of the latter yields

$$P = \begin{array}{|c|c|c|c|}
\hline
1 & 2 & 3 & 6 \\
\hline
4 & 5 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|c|}
\hline
1 & 2 & 4 & 5 \\
\hline
3 & 6 & \multicolumn{2}{c}{} \\
\cline{1-2}
\end{array}\,. \tag{38}$$

Conversely, any pair of equal-shape tableaux of at most two rows, each containing $n$ cells, corresponds in this way to a tableau of shape $(n, n)$. Hence by exercise 7 *the number of permutations $a_1 a_2 \ldots a_n$ of $\{1, 2, \ldots, n\}$ containing no decreasing subsequence $a_i > a_j > a_k$ for $i < j < k$ is the number of binary trees with $n$ nodes.* An interesting one-to-one correspondence between such permutations and binary trees, more direct than the roundabout method via Algorithm I that we have used here, has been found by D. Rotem [*Inf. Proc. Letters* **4** (1975), 58–61]; similarly there is a rather direct correspondence between binary trees and permutations having no instances of $a_j > a_k > a_i$ for $i < j < k$ (see exercise 2.2.1–5).

The number of ways to fill a tableau of shape $(6, 4, 4, 1)$ is obviously the number of ways to put the labels $\{1, 2, \ldots, 15\}$ onto the vertices of the directed graph

![Equation (39): Directed graph for tableau of shape (6,4,4,1)](../../assets/vol3/fig_05_01_4_eq39_digraph.png)

$$\tag{39}$$

<!-- [Vol. 3 | Book Page 62 | PDF Page 73] -->

in such a way that the label of vertex $u$ is less than the label of vertex $v$ whenever $u \to v$. In other words, it is the number of ways to sort the partial ordering $(39)$ topologically, in the sense of Section 2.2.3.

In general, we can ask the same question for any directed graph that contains no oriented cycles. It would be nice if there were some simple formula generalizing Theorem H to the case of an arbitrary directed graph; but not all graphs have such pleasant properties as the graphs corresponding to tableaux. Some other classes of directed graphs for which the labeling problem has a simple solution are discussed in the exercises at the close of this section. Other exercises show that some directed graphs have *no* simple formula corresponding to Theorem H. For example, the number of ways to do the labeling is not always a divisor of $n!$.

To complete our investigations, let us count the total number of tableaux that can be formed from $n$ distinct elements; we will denote this number by $t_n$. By the corollary to Theorem B, $t_n$ is the number of involutions of $\{1, 2, \ldots, n\}$. A permutation is its own inverse if and only if its cycle form consists solely of one-cycles (fixed points) and two-cycles (transpositions). Since $t_{n-1}$ of the $t_n$ involutions have $(n)$ as a one-cycle, and since $t_{n-2}$ of them have $(j\ n)$ as a two-cycle, for fixed $j < n$, we obtain the formula

$$t_n = t_{n-1} + (n - 1)t_{n-2}, \tag{40}$$

which Rothe devised in 1800 to tabulate $t_n$ for small $n$. The values for $n \ge 0$ are $1, 1, 2, 4, 10, 26, 76, 232, 764, 2620, 9496, \ldots\,$.

Counting another way, let us suppose that there are $k$ two-cycles and $(n - 2k)$ one-cycles. There are $\binom{n}{2k}$ ways to choose the fixed points, and the multinomial coefficient $(2k)!/(2!)^k$ is the number of ways to arrange the other elements into $k$ distinguishable transpositions; dividing by $k!$ to make the transpositions indistinguishable we therefore obtain

$$t_n = \sum_{k=0}^{\lfloor n/2\rfloor} t_n(k), \qquad t_n(k) = \frac{n!}{(n - 2k)!\,2^k k!}. \tag{41}$$

Unfortunately, this sum has no simple closed form (unless we choose to regard the Hermite polynomial $i^n 2^{-n/2} H_n(-i/\sqrt{2})$ as simple), so we resort to two indirect approaches in order to understand $t_n$ better:
- a) We can find the generating function

$$\sum_n t_n z^n / n! = e^{z + z^2/2}; \tag{42}$$

see exercise 25.
- b) We can determine the asymptotic behavior of $t_n$. This is an instructive problem, because it involves some general techniques that will be useful to us in other connections, so we will conclude this section with an analysis of the asymptotic behavior of $t_n$.

<!-- [Vol. 3 | Book Page 63 | PDF Page 74] -->

The first step in analyzing the asymptotic behavior of $(41)$ is to locate the main contribution to the sum. Since

$$\frac{t_n(k + 1)}{t_n(k)} = \frac{(n - 2k)(n - 2k - 1)}{2(k + 1)}, \tag{43}$$

we can see that the terms gradually increase from $k = 0$ until $t_n(k + 1) \approx t_n(k)$ when $k$ is approximately $\frac{1}{2}(n - \sqrt{n})$; then they decrease to zero when $k$ exceeds $\frac{1}{2}n$. The main contribution clearly comes from the vicinity of $k = \frac{1}{2}(n - \sqrt{n})$. It is usually preferable to have the main contribution at the value $0$, so we write

$$k = \frac{1}{2}(n - \sqrt{n}) + x, \tag{44}$$

and we will investigate the size of $t_n(k)$ as a function of $x$.

One useful way to get rid of the factorials in $t_n(k)$ is to use Stirling's approximation, Eq. 1.2.11.2–(18). For this purpose it is convenient (as we shall see in a moment) to restrict $x$ to the range

$$-n^{\epsilon + 1/4} \le x \le n^{\epsilon + 1/4}, \tag{45}$$

where $\epsilon = 0.001$, say, so that an error term can be included. A somewhat laborious calculation, which the author did by hand in the 60s but which is now easily done with the help of computer algebra, yields the formula

$$\begin{aligned}
t_n(k) = \exp\bigl(&\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - 2x^2/\sqrt{n} - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi \\
&- \tfrac{4}{3}x^3/n + 2x/\sqrt{n} + \tfrac{1}{3}/\sqrt{n} - \tfrac{4}{3}x^4/n\sqrt{n} + O(n^{5\epsilon - 3/4})\bigr).
\end{aligned} \tag{46}$$

The restriction on $x$ in $(45)$ can be justified by the fact that we may set $x = \pm n^{\epsilon + 1/4}$ to get an upper bound for all of the discarded terms, namely

$$e^{-2n^{2\epsilon}} \exp\bigl(\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi + O(n^{3\epsilon - 1/4})\bigr), \tag{47}$$

and if we multiply this by $n$ we get an upper bound for the sum of the excluded terms. The upper bound is of lesser order than the terms we will compute for $x$ in the restricted range $(45)$, because of the factor $\exp(-2n^{2\epsilon})$, which is much smaller than any polynomial in $n$.

We can evidently remove the factor

$$\exp\bigl(\tfrac{1}{2}n \ln n - \tfrac{1}{2}n + \sqrt{n} - \tfrac{1}{4}\ln n - \tfrac{1}{4} - \tfrac{1}{2}\ln \pi + \tfrac{1}{3}/\sqrt{n}\bigr) \tag{48}$$

from the sum, and this leaves us with the task of summing

$$\begin{aligned}
\exp\bigl(&{-2x^2}/\sqrt{n} - \tfrac{4}{3}x^3/n + 2x/\sqrt{n} - \tfrac{4}{3}x^4/n\sqrt{n} + O(n^{5\epsilon - 3/4})\bigr) \\
&= \exp\left(\frac{-2x^2}{\sqrt{n}}\right)\left(1 - \frac{4}{3}\frac{x^3}{n} + \frac{x^6}{n^2}\right)\left(1 + 2\frac{x}{\sqrt{n}} + 2\frac{x^2}{n}\right) \\
&\qquad\qquad\qquad\qquad \times \left(1 - \frac{4}{3}\frac{x^4}{n\sqrt{n}}\right)\bigl(1 + O(n^{9\epsilon - 3/4})\bigr)
\end{aligned} \tag{49}$$

<!-- [Vol. 3 | Book Page 64 | PDF Page 75] -->

over the range $x = \alpha, \alpha + 1, \ldots, \beta - 2, \beta - 1$, where $-\alpha$ and $\beta$ are approximately equal to $n^{\epsilon + 1/4}$ (and not necessarily integers). Euler's summation formula, Eq. 1.2.11.2–(10), can be written

$$\begin{aligned}
\sum_{\alpha \le x < \beta} f(x) &= \int_\alpha^\beta f(x)\,dx - \frac{1}{2}f(x)\Big|_\alpha^\beta \\
&\quad + \frac{1}{2}B_2 \frac{f'(x)}{1!}\Big|_\alpha^\beta + \cdots + \frac{1}{m + 1}B_{m+1}\frac{f^{(m)}(x)}{m!}\Big|_\alpha^\beta + R_{m+1},
\end{aligned} \tag{50}$$

by translation of the summation interval. Here $|R_m| \le \bigl(4/(2\pi)^m\bigr)\int_\alpha^\beta |f^{(m)}(x)|\,dx$. If we let $f(x) = x^t \exp(-2x^2/\sqrt{n})$, where $t$ is a fixed nonnegative integer, Euler's summation formula will give an asymptotic series for $\sum f(x)$ as $n \to \infty$, since

$$f^{(m)}(x) = n^{(t-m)/4} g^{(m)}(n^{-1/4}x), \qquad g(y) = y^t e^{-2y^2}, \tag{51}$$

and $g(y)$ is a well-behaved function independent of $n$. The derivative $g^{(m)}(y)$ is $e^{-2y^2}$ times a polynomial in $y$, hence $R_m = O(n^{(t+1-m)/4})\int_{-\infty}^{+\infty} |g^{(m)}(y)|\,dy = O(n^{(t+1-m)/4})$. Furthermore if we replace $\alpha$ and $\beta$ by $-\infty$ and $+\infty$ in the right-hand side of $(50)$, we make an error of at most $O\bigl(\exp(-2n^\epsilon)\bigr)$ in each term. Thus

$$\sum_{\alpha \le x < \beta} f(x) = \int_{-\infty}^\infty f(x)\,dx + O(n^{-m}), \qquad \text{for all } m \ge 0; \tag{52}$$

only the integral is really significant, given this particular choice of $f(x)$! The integral is not difficult to evaluate (see exercise 26), so we can multiply out and sum formula $(49)$, giving $\sqrt{\pi/2}\bigl(n^{1/4} - \frac{1}{24}n^{-1/4} + O(n^{-1/2})\bigr)$. Thus

$$t_n = \frac{1}{\sqrt{2}}n^{n/2} e^{-n/2 + \sqrt{n} - 1/4}\bigl(1 + \tfrac{7}{24}n^{-1/2} + O(n^{-3/4})\bigr). \tag{53}$$

Actually the $O$ terms here should have an extra $9\epsilon$ in the exponent, but our manipulations make it clear that this $9\epsilon$ would disappear if we had carried further accuracy in the intermediate calculations. In principle, the method we have used could be extended to obtain $O(n^{-k})$ for any $k$, instead of $O(n^{-3/4})$. This asymptotic series for $t_n$ was first determined (using a different method) by Moser and Wyman, *Canadian J. Math.* **7** (1955), 159–168.

The method we have used to derive $(53)$ is an extremely useful technique for asymptotic analysis that was introduced by P. S. Laplace [*Mémoires Acad. Sci.* Paris (1782), 1–88]; it is discussed under the name "trading tails" in *CMath*, §9.4. For further examples and extensions of tail-trading, see the conclusion of Section 5.2.2.

### EXERCISES

**1.** $[16]$ What tableaux $(P, Q)$ correspond to the two-line array

$$\begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\ 6 & 4 & 9 & 5 & 7 & 1 & 2 & 8 & 3 \end{pmatrix},$$

<!-- [Vol. 3 | Book Page 65 | PDF Page 76] -->

in the construction of Theorem A? What two-line array corresponds to the tableaux

$$P = \begin{array}{|c|c|c|}
\hline
1 & 4 & 7 \\
\hline
2 & 8 & \multicolumn{1}{c}{} \\
\cline{1-2}
5 & 9 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|}
\hline
1 & 3 & 7 \\
\hline
4 & 5 & \multicolumn{1}{c}{} \\
\cline{1-2}
8 & 9 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\quad ?$$

**2.** $[M21]$ Prove that $(q, p)$ belongs to class $t$ with respect to $(16)$ if and only if $t$ is the largest number of indices $i_1, \ldots, i_t$ such that

$$p_{i_1} < p_{i_2} < \cdots < p_{i_t} = p, \qquad q_{i_1} < q_{i_2} < \cdots < q_{i_t} = q.$$

► **3.** $[M24]$ Show that the correspondence defined in the proof of Theorem A can also be carried out by constructing a table such as this:

$$\begin{array}{lccccc}
\text{Line } 0 & 1 & 3 & 5 & 6 & 8 \\
\text{Line } 1 & 7 & 2 & 9 & 5 & 3 \\
\text{Line } 2 & \infty & 7 & \infty & 9 & 5 \\
\text{Line } 3 & & \infty & & \infty & 7 \\
\text{Line } 4 & & & & & \infty
\end{array}$$

Here lines $0$ and $1$ constitute the given two-line array. For $k \ge 1$, line $k + 1$ is formed from line $k$ by the following procedure:
- a) Set $p \leftarrow \infty$.
- b) Let column $j$ be the leftmost column in which line $k$ contains an integer $< p$, but line $k + 1$ is blank. If no such columns exist, and if $p = \infty$, line $k + 1$ is complete; if no such columns exist and $p < \infty$, return to (a).
- c) Insert $p$ into column $j$ in line $k + 1$, then set $p$ equal to the entry in column $j$ of line $k$ and return to (b).

Once the table has been constructed in this way, row $k$ of $P$ consists of those integers in line $k$ that are not in line $(k + 1)$; row $k$ of $Q$ consists of those integers in line $0$ that appear in a column containing $\infty$ in line $k + 1$.

► **4.** $[M30]$ Let $a_1 \ldots a_{j-1} a_j \ldots a_n$ be a permutation of distinct elements, and assume that $1 < j \le n$. The permutation $a_1 \ldots a_{j-2} a_j a_{j-1} a_{j+1} \ldots a_n$, obtained by interchanging $a_{j-1}$ with $a_j$, is called "admissible" if either
- i) $j \ge 3$ and $a_{j-2}$ lies between $a_{j-1}$ and $a_j$; or
- ii) $j < n$ and $a_{j+1}$ lies between $a_{j-1}$ and $a_j$.

For example, exactly three admissible interchanges can be performed on the permutation $1\ 5\ 4\ 6\ 8\ 3\ 7$; we can interchange the $1$ and the $5$ since $1 < 4 < 5$; we can interchange the $8$ and the $3$ since $3 < 6 < 8$ (or since $3 < 7 < 8$); but we cannot interchange the $5$ and the $4$, or the $3$ and the $7$.
- a) Prove that an admissible interchange does not change the tableau $P$ formed from the permutation by successive insertion of the elements $a_1, a_2, \ldots, a_n$ into an initially empty tableau.
- b) Conversely, prove that any two permutations that have the same $P$ tableau can be transformed into each other by a sequence of one or more admissible interchanges. [*Hint:* Given that the shape of $P$ is $(n_1, n_2, \ldots, n_m)$, show that any permutation that corresponds to $P$ can be transformed into the "canonical permutation" $P_{m1} \ldots P_{mn_m} \ldots P_{21} \ldots P_{2n_2} P_{11} \ldots P_{1n_1}$ by a sequence of admissible interchanges.]

► **5.** $[M22]$ Let $P$ be the tableau corresponding to the permutation $a_1 a_2 \ldots a_n$; use exercise 4 to prove that $P^T$ is the tableau corresponding to $a_n \ldots a_2 a_1$.

<!-- [Vol. 3 | Book Page 66 | PDF Page 77] -->

**6.** $[M26]$ (M. P. Schützenberger.) Let $\pi$ be an involution with $k$ fixed points. Prove that the tableau corresponding to $\pi$, in the proof of the corollary to Theorem B, has exactly $k$ columns of odd length.

**7.** $[M20]$ (C. Schensted.) Let $P$ be the tableau corresponding to the permutation $a_1 a_2 \ldots a_n$. Prove that the number of *columns* in $P$ is the longest length $c$ of an increasing subsequence $a_{i_1} < a_{i_2} < \cdots < a_{i_c}$, where $i_1 < i_2 < \cdots < i_c$; the number of *rows* in $P$ is the longest length $r$ of a decreasing subsequence $a_{j_1} > a_{j_2} > \cdots > a_{j_r}$ where $j_1 < j_2 < \cdots < j_r$.

**8.** $[M18]$ (P. Erdős, G. Szekeres.) Prove that any permutation containing more than $n^2$ elements has a monotonic subsequence of length greater than $n$; but there are permutations of $n^2$ elements with no monotonic subsequences of length greater than $n$. [*Hint:* See the previous exercise.]

**9.** $[M24]$ Continuing exercise 8, find a "simple" formula for the exact number of permutations of $\{1, 2, \ldots, n^2\}$ that have no monotonic subsequences of length greater than $n$.

**10.** $[M20]$ Prove that $P$ is a tableau when Algorithm S terminates, if it was a tableau initially.

**11.** $[20]$ Given only the values of $r$ and $s$ after Algorithm S terminates, is it possible to restore $P$ to its original condition?

**12.** $[M24]$ How many times is step S3 performed, if Algorithm S is used repeatedly to delete all elements of a tableau $P$ whose shape is $(n_1, n_2, \ldots, n_m)$? What is the minimum of this quantity, taken over all shapes with $n_1 + n_2 + \cdots + n_m = n$?

**13.** $[M28]$ Prove Theorem C.

**14.** $[M43]$ Find a more direct proof of Theorem D, part (c).

**15.** $[M20]$ How many permutations of the multiset $\{l \cdot a, m \cdot b, n \cdot c\}$ have the property that, as we read the permutation from left to right, the number of $c$'s never exceeds the number of $b$'s, and the number of $b$'s never exceeds the number of $a$'s? (For example, $a\ a\ b\ c\ a\ b\ b\ c\ a\ c\ a$ is such a permutation.)

**16.** $[M08]$ In how many ways can the partial ordering represented by $(39)$ be sorted topologically?

**17.** $[HM25]$ Let

$$\begin{aligned}
g(x_1, x_2, \ldots, x_n; y) &= x_1\,\Delta(x_1 + y, x_2, \ldots, x_n) + x_2\,\Delta(x_1, x_2 + y, \ldots, x_n) \\
&\qquad\qquad\qquad\qquad\qquad\qquad + \cdots + x_n\,\Delta(x_1, x_2, \ldots, x_n + y).
\end{aligned}$$

Prove that

$$g(x_1, x_2, \ldots, x_n; y) = \left(x_1 + x_2 + \cdots + x_n + \binom{n}{2}y\right)\Delta(x_1, x_2, \ldots, x_n).$$

[*Hint:* The polynomial $g$ is homogeneous (all terms have the same total degree); and it is antisymmetric in the $x$'s (interchanging $x_i$ and $x_j$ changes the sign of $g$).]

**18.** $[HM30]$ Generalizing exercise 17, evaluate the sum

$$x_1^m\,\Delta(x_1 + y, x_2, \ldots, x_n) + x_2^m\,\Delta(x_1, x_2 + y, \ldots, x_n) + \cdots + x_n^m\,\Delta(x_1, x_2, \ldots, x_n + y),$$

when $m \ge 0$.

<!-- [Vol. 3 | Book Page 67 | PDF Page 78] -->

**19.** $[M40]$ Find a formula for the number of ways to fill an array that is like a tableau but with two boxes removed at the left of row $1$; for example,

![Exercise 19 diagram](../../assets/vol3/fig_05_01_4_ex19.png)

is such a shape. (The rows and columns are to be in increasing order, as in ordinary tableaux.)

In other words, how many tableaux of shape $(n_1, n_2, \ldots, n_m)$ on the elements $\{1, 2, \ldots, n_1 + \cdots + n_m\}$ have both of the elements $1$ and $2$ in the first row?

**20.** $[M24]$ Prove that the number of ways to label the nodes of a given tree with the elements $\{1, 2, \ldots, n\}$, such that the label of each node is less than that of its descendants, is $n!$ divided by the product of the subtree sizes (the number of nodes in each subtree). For example, the number of ways to label the nodes of

![Exercise 20 tree diagram](../../assets/vol3/fig_05_01_4_ex20_tree.png)

is $11! / 11 \cdot 4 \cdot 1 \cdot 5 \cdot 1 \cdot 2 \cdot 3 \cdot 1 \cdot 1 \cdot 1 \cdot 1 = 10 \cdot 9 \cdot 8 \cdot 7 \cdot 6$. (Compare with Theorem H.)

**21.** $[HM31]$ (R. M. Thrall.) Let $n_1 > n_2 > \cdots > n_m$ specify the shape of a "shifted tableau" where row $i + 1$ starts one position to the right of row $i$; for example, a shifted tableau of shape $(7, 5, 4, 1)$ has the form of the diagram

![Exercise 21 shifted tableau diagram](../../assets/vol3/fig_05_01_4_ex21_shifted_tableau.png)

Prove that the number of ways to put the integers $1, 2, \ldots, n = n_1 + n_2 + \cdots + n_m$ into shifted tableaux of shape $(n_1, n_2, \ldots, n_m)$, so that rows and columns are in increasing order, is $n!$ divided by the product of the "generalized hook lengths"; a generalized hook of length $11$, corresponding to the cell in row $1$ column $2$, has been shaded in the diagram above. (Hooks in the "inverted staircase" portion of the array, at the left, have a U-shape, tilted $90^\circ$, instead of an L-shape.) Thus there are

$$17! / 12 \cdot 11 \cdot 8 \cdot 7 \cdot 5 \cdot 4 \cdot 1 \cdot 9 \cdot 6 \cdot 5 \cdot 3 \cdot 2 \cdot 5 \cdot 4 \cdot 2 \cdot 1 \cdot 1$$

ways to fill the shape with rows and columns in increasing order.

**22.** $[M39]$ In how many ways can an array of shape $(n_1, n_2, \ldots, n_m)$ be filled with elements from the set $\{1, 2, \ldots, N\}$ *with repetitions allowed*, so that the rows are

<!-- [Vol. 3 | Book Page 68 | PDF Page 79] -->

nondecreasing and the columns are strictly increasing? For example, the simple $m$-rowed shape $(1, 1, \ldots, 1)$ can be filled in $\binom{N}{m}$ ways; the $1$-rowed shape $(m)$ can be filled in $\binom{m+N-1}{m}$ ways; the small square shape $(2, 2)$ in $\frac{1}{3}\binom{N+1}{2}\binom{N}{2}$ ways.

► **23.** $[HM30]$ (D. André.) In how many ways, $A_n$, can the numbers $\{1, 2, \ldots, n\}$ be placed into the array of $n$ cells

![Exercise 23 staircase diagram](../../assets/vol3/fig_05_01_4_ex23_staircase.png)

in such a way that the rows and columns are in increasing order? Find the generating function $g(z) = \sum A_n z^n / n!$.

**24.** $[M28]$ Prove that

$$\begin{aligned}
\sum_{\substack{q_1 + \cdots + q_n = t \\ 0 \le q_1, \ldots, q_n \le m}} &\binom{m}{q_1} \ldots \binom{m}{q_n} \Delta(q_1, \ldots, q_n)^2 \\
&= n! \binom{nm - (n^2 - n)}{t - \frac{1}{2}(n^2 - n)} \binom{m}{n - 1} \binom{m}{n - 2} \ldots \binom{m}{0} \Delta(n - 1, \ldots, 0)^2.
\end{aligned}$$

[*Hints:* Prove that $\Delta(k_1 + n - 1, \ldots, k_n) = \Delta(m - k_n + n - 1, \ldots, m - k_1)$; decompose an $n \times (m - n + 1)$ tableau in a fashion analogous to $(38)$; and manipulate the sum as in the derivation of $(36)$.]

**25.** $[M20]$ Why is $(42)$ the generating function for involutions?

**26.** $[HM21]$ Evaluate $\int_{-\infty}^\infty x^t \exp(-2x^2/\sqrt{n})\,dx$ when $t$ is a nonnegative integer.

**27.** $[M24]$ Let $Q$ be a Young tableau on $\{1, 2, \ldots, n\}$; let the element $i$ be in row $r_i$ and column $c_i$. We say that $i$ is "above" $j$ when $r_i < r_j$.
- a) Prove that, for $1 \le i < n$, $i$ is above $i + 1$ if and only if $c_i \ge c_{i+1}$.
- b) Given that $Q$ is such that $(P, Q)$ corresponds to the permutation

$$\begin{pmatrix} 1 & 2 & \ldots & n \\ a_1 & a_2 & \ldots & a_n \end{pmatrix},$$

prove that $i$ is above $i + 1$ if and only if $a_i > a_{i+1}$. (Therefore we can determine the number of runs in the permutation, knowing only $Q$. This result is due to M. P. Schützenberger.)
- c) Prove that, for $1 \le i < n$, $i$ is above $i + 1$ in $Q$ if and only if $i + 1$ is above $i$ in $Q^S$.

**28.** $[M43]$ Prove that the average length of the longest increasing subsequence of a random permutation of $\{1, 2, \ldots, n\}$ is asymptotically $2\sqrt{n}$. (This is the average length of row $1$ in the correspondence of Theorem A.)

**29.** $[HM25]$ Prove that a random permutation of $n$ elements has an increasing subsequence of length $\ge l$ with probability $\le \binom{n}{l}/l!$. This probability is $O(1/\sqrt{n})$ when $l = e\sqrt{n} + O(1)$, and $O\bigl(\exp(-c\sqrt{n})\bigr)$ when $l = 3\sqrt{n}$, $c = 6\ln 3 - 6$.

**30.** $[M41]$ (M. P. Schützenberger.) Show that the operation of going from $P$ to $P^S$ is a special case of an operation applicable in connection with *any* finite partially ordered set, not merely a tableau: Label the elements of a partially ordered set with the integers

<!-- [Vol. 3 | Book Page 69 | PDF Page 80] -->

$\{1, 2, \ldots, n\}$ in such a way that the partial order is consistent with the labeling. Find a dual labeling analogous to $(26)$, by successively deleting the labels $1, 2, \ldots$ while moving the other labels in a fashion analogous to Algorithm S and placing $\mathit{1}, \mathit{2}, \ldots$ in the vacated places. Show that this operation, when repeated on the dual labeling in reverse numerical order, yields the original labeling; and explore other properties of the operation.

**31.** $[HM30]$ Let $x_n$ be the number of ways to place $n$ mutually nonattacking rooks on an $n \times n$ chessboard, where each arrangement is unchanged by reflection about both diagonals. Thus, $x_4 = 6$. (Involutions are required to be symmetrical about only one diagonal. Exercise 5.1.3–19 considers a related problem.) Find the asymptotic behavior of $x_n$.

**32.** $[HM21]$ Prove that $t_n$ is the expected value of $X^n$, when $X$ is a normal deviate with mean $1$ and variance $1$.

**33.** $[M25]$ (O. H. Mitchell, 1881.) True or false: $\Delta(a_1, a_2, \ldots, a_m)/\Delta(1, 2, \ldots, m)$ is an integer when $a_1, a_2, \ldots, a_m$ are integers.

**34.** $[25]$ (T. Nakayama, 1940.) Prove that if a tableau shape contains a hook of length $ab$, it contains a hook of length $a$.

► **35.** $[30]$ (A. P. Hillman and R. M. Grassl, 1976.) An arrangement of nonnegative integers $p_{ij}$ in a tableau shape is called a *plane partition of $m$* if $\sum p_{ij} = m$ and

$$p_{i1} \ge \cdots \ge p_{in_i}, \qquad p_{1j} \ge \cdots \ge p_{n'_j j}, \qquad \text{for } 1 \le i \le n'_1,\ 1 \le j \le n_1,$$

when there are $n_i$ cells in row $i$ and $n'_j$ cells in column $j$. It is called a *reverse plane partition* if instead

$$p_{i1} \le \cdots \le p_{in_i}, \qquad p_{1j} \le \cdots \le p_{n'_j j}, \qquad \text{for } 1 \le i \le n'_1,\ 1 \le j \le n_1.$$

Consider the following algorithm, which operates on reverse plane partitions of a given shape and constructs another array of numbers $q_{ij}$ having the same shape:
- **G1.** [Initialize.] Set $q_{ij} \leftarrow 0$ for $1 \le j \le n_i$ and $1 \le i \le n'_1$. Then set $j \leftarrow 1$.
- **G2.** [Find nonzero cell.] If $p_{n'_j j} > 0$, set $i \leftarrow n'_j$, $k \leftarrow j$, and go on to step G3. Otherwise if $j < n_1$, increase $j$ by $1$ and repeat this step. Otherwise stop (the $p$ array is now zero).
- **G3.** [Decrease $p$.] Decrease $p_{ik}$ by $1$.
- **G4.** [Move up or right.] If $i > 1$ and $p_{(i-1)k} > p_{ik}$, decrease $i$ by $1$ and return to G3. Otherwise if $k < n_i$, increase $k$ by $1$ and return to G3.
- **G5.** [Increase $q$.] Increase $q_{ij}$ by $1$ and return to G2. $\blacksquare$

Prove that this construction defines a one-to-one correspondence between reverse plane partitions of $m$ and solutions of the equation

$$m = \sum h_{ij} q_{ij},$$

where the numbers $h_{ij}$ are the hook lengths of the shape, by designing an algorithm that recomputes the $p$'s from the $q$'s.

**36.** $[HM27]$ (R. P. Stanley, 1971.) (a) Prove that the number of reverse plane partitions of $m$ in a given shape is $[z^m]\,1 / \prod (1 - z^{h_{ij}})$, where the numbers $h_{ij}$ are the hook lengths of the shape. (b) Derive Theorem H from this result. [*Hint:* What is the asymptotic number of partitions as $m \to \infty$?]

<!-- [Vol. 3 | Book Page 70 | PDF Page 81] -->

**37.** $[M20]$ (P. A. MacMahon, 1912.) What is the generating function for all plane partitions? (The coefficient of $z^m$ should be the total number of plane partitions of $m$ when the tableau shape is unbounded.)

► **38.** $[M30]$ (Greene, Nijenhuis, and Wilf, 1979.) We can construct a directed acyclic graph on the cells $T$ of any given tableau shape by letting arcs run from each cell to the other cells in its hook; the outdegree of cell $(i, j)$ will then be $d_{ij} = h_{ij} - 1$, where $h_{ij}$ is the hook length. Suppose we generate a random path in this digraph by choosing a random starting cell $(i, j)$ and choosing further arcs at random, until coming to a corner cell from which there is no exit. Each random choice is made uniformly.
- a) Let $(a, b)$ be a corner cell of $T$, and let $I = \{i_0, \ldots, i_k\}$ and $J = \{j_0, \ldots, j_l\}$ be sets of rows and columns with $i_0 < \cdots < i_k = a$ and $j_0 < \cdots < j_l = b$. The digraph contains $\binom{k+l}{k}$ paths whose row and columns sets are respectively $I$ and $J$; let $P(I, J)$ be the probability that the random path is one of these. Prove that $P(I, J) = 1 / (n\,d_{i_0 b} \ldots d_{i_{k-1} b}\,d_{a j_0} \ldots d_{a j_{l-1}})$, where $n = |T|$.
- b) Let $f(T) = n! / \prod h_{ij}$. Prove that the random path ends at corner $(a, b)$ with probability $f\bigl(T \setminus \{(a, b)\}\bigr)/f(T)$.
- c) Show that the result of (b) proves Theorem H and also gives us a way to generate a random tableau of shape $T$, with all $f(T)$ tableaux equally likely.

**39.** $[M38]$ (I. M. Pak and A. V. Stoyanovskii, 1992.) Let $P$ be an array of shape $(n_1, \ldots, n_m)$ that has been filled with any permutation of the integers $\{1, \ldots, n\}$, where $n = n_1 + \cdots + n_m$. The following procedure, which is analogous to the "siftup" algorithm in Section 5.2.3, can be used to convert $P$ to a tableau. It also defines an array $Q$ of the same shape, which can be used to provide a combinatorial proof of Theorem H.
- **P1.** [Loop on $(i, j)$.] Perform steps P2 and P3 for all cells $(i, j)$ of the array, in reverse lexicographic order (that is, from bottom to top, and from right to left in each row); then stop.
- **P2.** [Fix $P$ at $(i, j)$.] Set $K \leftarrow P_{ij}$ and perform Algorithm $\text{S}'$ (see below).
- **P3.** [Adjust $Q$.] Set $Q_{ik} \leftarrow Q_{i(k+1)} + 1$ for $j \le k < s$, and set $Q_{is} \leftarrow i - r$. $\blacksquare$

Here Algorithm $\text{S}'$ is the same as Schützenberger's Algorithm S, except that steps S1 and S2 are generalized slightly:
- **$\text{S1}'$.** [Initialize.] Set $r \leftarrow i$, $s \leftarrow j$.
- **$\text{S2}'$.** [Done?] If $K \lesssim P_{(r+1)s}$ and $K \lesssim P_{r(s+1)}$, set $P_{rs} \leftarrow K$ and terminate.

(Algorithm S is essentially the special case $i = 1$, $j = 1$, $K = \infty$.)

For example, Algorithm P straightens out one particular array of shape $(3, 3, 2)$ in the following way, if we view the contents of arrays $P$ and $Q$ at the beginning of step P2, with $P_{ij}$ in boldface type:

$$\begin{aligned}
P &=
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & 4 \\ \hline 3 & \mathbf{2} & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & 4 \\ \hline \mathbf{3} & 2 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & 6 & \mathbf{4} \\ \hline 2 & 3 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline 1 & \mathbf{6} & 4 \\ \hline 2 & 3 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & 5 \\ \hline \mathbf{1} & 3 & 4 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & 8 & \mathbf{5} \\ \hline 1 & 3 & 4 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline 7 & \mathbf{8} & 4 \\ \hline 1 & 3 & 5 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \mathbf{7} & 3 & 4 \\ \hline 1 & 5 & 8 \\ \hline 2 & 6 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array} \\[8pt]
Q &=
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & \phantom{0} & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline \phantom{0} & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & \phantom{0} \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & \phantom{0} & -1 \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}\ \ 
\begin{array}{|c|c|c|} \hline \phantom{0} & 0 & -1 \\ \hline 0 & -1 & 0 \\ \hline 1 & 0 & \multicolumn{1}{c}{} \\ \cline{1-2} \end{array}
\end{aligned}$$

<!-- [Vol. 3 | Book Page 71 | PDF Page 82] -->

The final result is

$$P = \begin{array}{|c|c|c|}
\hline
1 & 3 & 4 \\
\hline
2 & 5 & 8 \\
\hline
6 & 7 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|}
\hline
1 & -2 & -1 \\
\hline
0 & -1 & 0 \\
\hline
1 & 0 & \multicolumn{1}{c}{} \\
\cline{1-2}
\end{array}\,.$$

- a) If $P$ is simply a $1 \times n$ array, Algorithm P sorts it into $\begin{array}{|c|c|c|}\hline 1 & \ldots & n \\ \hline\end{array}\,$. Explain what the $Q$ array will contain in that case.
- b) Answer the same question if $P$ is $n \times 1$ instead of $1 \times n$.
- c) Prove that, in general, we will have

$$-b_{ij} \le Q_{ij} \le r_{ij},$$

where $b_{ij}$ is the number of cells below $(i, j)$ and $r_{ij}$ is the number of cells to the right. Thus, the number of possible values for $Q_{ij}$ is exactly $h_{ij}$, the size of the $(i, j)$th hook.
- d) Theorem H will be proved constructively if we can show that Algorithm P defines a one-to-one correspondence between the $n!$ ways to fill the original shape and the pairs of output arrays $(P, Q)$, where $P$ is a tableau and the elements of $Q$ satisfy the condition of part (c). Therefore we want to find an inverse of Algorithm P. For what initial permutations does Algorithm P produce the $2 \times 2$ array $Q = \binom{0\ -1}{0\ \phantom{-}0}$?
- e) What initial permutation does Algorithm P convert into the arrays

$$P = \begin{array}{|c|c|c|c|c|c|}
\hline
1 & 3 & 5 & 7 & 11 & 15 \\
\hline
2 & 6 & 8 & 14 & \multicolumn{2}{c}{} \\
\cline{1-4}
4 & 9 & 13 & \multicolumn{3}{c}{} \\
\cline{1-3}
10 & 12 & \multicolumn{4}{c}{} \\
\cline{1-2}
16 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}\,, \qquad
Q = \begin{array}{|c|c|c|c|c|c|}
\hline
-2 & -3 & -1 & -1 & 1 & 0 \\
\hline
3 & -2 & -1 & 0 & \multicolumn{2}{c}{} \\
\cline{1-4}
0 & -1 & 0 & \multicolumn{3}{c}{\qquad ?} \\
\cline{1-3}
-1 & 0 & \multicolumn{4}{c}{} \\
\cline{1-2}
0 & \multicolumn{5}{c}{} \\
\cline{1-1}
\end{array}$$

- f) Design an algorithm that inverts Algorithm P, given any pair of arrays $(P, Q)$ such that $P$ is a tableau and $Q$ satisfies the condition of part (c). [*Hint:* Construct an oriented tree whose vertices are the cells $(i, j)$, with arcs

$$\begin{aligned}
(i, j) &\to (i, j - 1) \quad \text{if } P_{i(j-1)} > P_{(i-1)j}; \\
(i, j) &\to (i - 1, j) \quad \text{if } P_{i(j-1)} < P_{(i-1)j}.
\end{aligned}$$

In the example of part (e) we have the tree

![Exercise 39(f) oriented tree](../../assets/vol3/fig_05_01_4_ex39f_tree.png)

The paths of this tree hold the key to inverting Algorithm P.]

**40.** $[HM43]$ Suppose a random Young tableau has been constructed by successively placing the numbers $1, 2, \ldots, n$ in such a way that each possibility is equally likely when a new number is placed. For example, the tableau $(1)$ would be obtained with probability $\frac{1}{1} \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{4} \cdot \frac{1}{3} \cdot \frac{1}{3} \cdot \frac{1}{4} \cdot \frac{1}{4} \cdot \frac{1}{5} \cdot \frac{1}{4} \cdot \frac{1}{5} \cdot \frac{1}{4}$ using this procedure.

Prove that, with high probability, the resulting shape $(n_1, n_2, \ldots, n_m)$ will have $m \approx \sqrt{6n}$ and $\sqrt{k} + \sqrt{n_{k+1}} \approx \sqrt{m}$ for $0 \le k \le m$.

<!-- [Vol. 3 | Book Page 72 | PDF Page 83] -->

**41.** $[25]$ (*Disorder in a library.*) Casual users of a library often put books back on the shelves in the wrong place. One way to measure the amount of disorder present in a library is to consider the minimum number of times we would have to take a book out of one place and insert it in another, before all books are restored to the correct order.

Thus let $\pi = a_1 a_2 \ldots a_n$ be a permutation of $\{1, 2, \ldots, n\}$. A "deletion-insertion operation" changes $\pi$ to

$$a_1 \ldots a_{i-1} a_{i+1} \ldots a_j a_i a_{j+1} \ldots a_n \qquad \text{or} \qquad a_1 \ldots a_j a_i a_{j+1} \ldots a_{i-1} a_{i+1} \ldots a_n,$$

for some $i$ and $j$. Let $\operatorname{dis}(\pi)$ be the minimum number of deletion-insertion operations that will sort $\pi$ into order. Can $\operatorname{dis}(\pi)$ be expressed in terms of simpler characteristics of $\pi$?

► **42.** $[30]$ (*Disorder in a genome.*) The DNA of *Lobelia fervens* has genes occurring in the sequence $g_7^R g_1 g_2 g_4 g_5 g_3 g_6^R$, where $g_7^R$ stands for the left-right reflection of $g_7$; the same genes occur in tobacco plants, but in the order $g_1 g_2 g_3 g_4 g_5 g_6 g_7$. Show that five "flip" operations on substrings are needed to get from $g_1 g_2 g_3 g_4 g_5 g_6 g_7$ to $g_7^R g_1 g_2 g_4 g_5 g_3 g_6^R$. (A flip takes $\alpha \beta \gamma$ to $\alpha \beta^R \gamma$, when $\alpha$, $\beta$, and $\gamma$ are strings.)

**43.** $[35]$ Continuing the previous exercise, show that at most $n + 1$ flips are needed to sort any rearrangement of $g_1 g_2 \ldots g_n$. Construct examples that require $n + 1$ flips, for all $n > 3$.

**44.** $[M37]$ Show that the average number of flips required to sort a random arrangement of $n$ genes is greater than $n - H_n$, if all $2^n n!$ genome rearrangements are equally likely.
