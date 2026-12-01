<!-- [Vol. 3 | Book Page 11 | PDF Page 22] -->

# \*5.1. COMBINATORIAL PROPERTIES OF PERMUTATIONS

A PERMUTATION of a finite set is an arrangement of its elements into a row. Permutations are of special importance in the study of sorting algorithms, since they represent the unsorted input data. In order to study the efficiency of different sorting methods, we will want to be able to count the number of permutations that cause a certain step of a sorting procedure to be executed a certain number of times.

We have, of course, met permutations frequently in previous chapters. For example, in Section 1.2.5 we discussed two basic theoretical methods of constructing the $n!$ permutations of $n$ objects; in Section 1.3.3 we analyzed some algorithms dealing with the cycle structure and multiplicative properties of permutations; in Section 3.3.2 we studied their "runs up" and "runs down." The purpose of the present section is to study several other properties of permutations, and to consider the general case where equal elements are allowed to appear. In the course of this study we will learn a good deal about combinatorial mathematics.

The properties of permutations are sufficiently pleasing to be interesting in their own right, and it is convenient to develop them systematically in one place instead of scattering the material throughout this chapter. But readers who are not mathematically inclined and readers who are anxious to dive right into sorting techniques are advised to go on to Section 5.2 immediately, since the present section actually has little *direct* connection to sorting.

## \*5.1.1. Inversions

Let $a_1 a_2 \dots a_n$ be a permutation of the set $\{1, 2, \dots, n\}$. If $i < j$ and $a_i > a_j$, the pair $(a_i, a_j)$ is called an *inversion* of the permutation; for example, the permutation $3\,1\,4\,2$ has three inversions: $(3, 1)$, $(3, 2)$, and $(4, 2)$. Each inversion is a pair of elements that is out of sort, so the only permutation with no inversions is the sorted permutation $1\,2\dots n$. This connection with sorting is the chief reason why we will be so interested in inversions, although we have already used the concept to analyze a dynamic storage allocation algorithm (see exercise 2.2.2–9).

The concept of inversions was introduced by G. Cramer in 1750 [*Intr. à l'Analyse des Lignes Courbes Algébriques* (Geneva: 1750), 657–659; see Thomas Muir, *Theory of Determinants* **1** (1906), 11–14], in connection with his famous rule for solving linear equations. In essence, Cramer defined the determinant of an $n \times n$ matrix in the following way:

$$\det \begin{pmatrix} x_{11} & x_{12} & \dots & x_{1n} \\ \vdots & \vdots & & \vdots \\ x_{n1} & x_{n2} & \dots & x_{nn} \end{pmatrix} = \sum (-1)^{\operatorname{inv}(a_1 a_2 \dots a_n)} x_{1 a_1} x_{2 a_2} \dots x_{n a_n},$$

summed over all permutations $a_1 a_2 \dots a_n$ of $\{1, 2, \dots, n\}$, where $\operatorname{inv}(a_1 a_2 \dots a_n)$ is the number of inversions of the permutation.

The *inversion table* $b_1 b_2 \dots b_n$ of the permutation $a_1 a_2 \dots a_n$ is obtained by letting $b_j$ be the number of elements to the left of $j$ that are greater than $j$.

<!-- [Vol. 3 | Book Page 12 | PDF Page 23] -->

In other words, $b_j$ is the number of inversions whose second component is $j$. It follows, for example, that the permutation

$$5\,9\,1\,8\,2\,6\,4\,7\,3 \tag{1}$$

has the inversion table

$$2\,3\,6\,4\,0\,2\,2\,1\,0, \tag{2}$$

since $5$ and $9$ are to the left of $1$; $5, 9, 8$ are to the left of $2$; etc. This permutation has $20$ inversions in all. By definition the numbers $b_j$ will always satisfy

$$0 \le b_1 \le n - 1, \quad 0 \le b_2 \le n - 2, \quad \dots, \quad 0 \le b_{n-1} \le 1, \quad b_n = 0. \tag{3}$$

Perhaps the most important fact about inversions is Marshall Hall's observation that *an inversion table uniquely determines the corresponding permutation*. [See *Proc. Symp. Applied Math.* **6** (American Math. Society, 1956), 203.] We can go back from any inversion table $b_1 b_2 \dots b_n$ satisfying $(3)$ to the unique permutation that produces it, by successively determining the relative placement of the elements $n, n - 1, \dots, 1$ (in this order). For example, we can construct the permutation corresponding to $(2)$ as follows: Write down the number $9$; then place $8$ after $9$, since $b_8 = 1$. Similarly, put $7$ after both $8$ and $9$, since $b_7 = 2$. Then $6$ must follow two of the numbers already written down, because $b_6 = 2$; the partial result so far is therefore

$$9\,8\,6\,7.$$

Continue by placing $5$ at the left, since $b_5 = 0$; put $4$ after four of the numbers; and put $3$ after six numbers (namely at the extreme right), giving

$$5\,9\,8\,6\,4\,7\,3.$$

The insertion of $2$ and $1$ in an analogous way yields $(1)$.

This correspondence is important because we can often translate a problem stated in terms of permutations into an equivalent problem stated in terms of inversion tables, and the latter problem may be easier to solve. For example, consider the simplest question of all: How many permutations of $\{1, 2, \dots, n\}$ are possible? The answer must be the number of possible inversion tables, and they are easily enumerated since there are $n$ choices for $b_1$, independently $n - 1$ choices for $b_2$, $\dots$, $1$ choice for $b_n$, making $n(n - 1)\dots 1 = n!$ choices in all. Inversions are easy to count, because the $b$'s are completely independent of each other, while the $a$'s must be mutually distinct.

In Section 1.2.10 we analyzed the number of local maxima that occur when a permutation is read from right to left; in other words, we counted how many elements are larger than any of their successors. (The right-to-left maxima in $(1)$, for example, are $3$, $7$, $8$, and $9$.) This is the number of $j$ such that $b_j$ has its maximum value, $n - j$. Since $b_1$ will equal $n - 1$ with probability $1/n$, and (independently) $b_2$ will be equal to $n - 2$ with probability $1/(n - 1)$, etc., it is clear by consideration of the inversions that the average number of right-to-left

<!-- [Vol. 3 | Book Page 13 | PDF Page 24] -->

![Fig. 1. The truncated octahedron, which shows the change in inversions when adjacent elements of a permutation are interchanged.](../../assets/vol3/fig_5_1_1_1.png)

**Fig. 1.** The truncated octahedron, which shows the change in inversions when adjacent elements of a permutation are interchanged.

maxima is

$$\frac{1}{n} + \frac{1}{n - 1} + \dots + \frac{1}{1} = H_n.$$

The corresponding generating function is also easily derived in a similar way.

If we interchange two *adjacent* elements of a permutation, it is easy to see that the total number of inversions will increase or decrease by unity. Figure 1 shows the 24 permutations of $\{1, 2, 3, 4\}$, with lines joining permutations that differ by an interchange of adjacent elements; following any line downward inverts exactly one new pair. Hence the number of inversions of a permutation $\pi$ is the length of a downward path from $1234$ to $\pi$ in Fig. 1; all such paths must have the same length.

Incidentally, the diagram in Fig. 1 may be viewed as a three-dimensional solid, the "truncated octahedron," which has 8 hexagonal faces and 6 square faces. This is one of the classical uniform polyhedra attributed to Archimedes (see exercise 10).

The reader should not confuse inversions of a permutation with the *inverse* of a permutation. Recall that we can write a permutation in two-line form

$$\begin{pmatrix} 1 & 2 & 3 & \dots & n \\ a_1 & a_2 & a_3 & \dots & a_n \end{pmatrix}; \tag{4}$$

the inverse $a'_1 a'_2 a'_3 \dots a'_n$ of this permutation is the permutation obtained by interchanging the two rows and then sorting the columns into increasing order

<!-- [Vol. 3 | Book Page 14 | PDF Page 25] -->

of the new top row:

$$\begin{pmatrix} a_1 & a_2 & a_3 & \dots & a_n \\ 1 & 2 & 3 & \dots & n \end{pmatrix} = \begin{pmatrix} 1 & 2 & 3 & \dots & n \\ a'_1 & a'_2 & a'_3 & \dots & a'_n \end{pmatrix}. \tag{5}$$

For example, the inverse of $5\,9\,1\,8\,2\,6\,4\,7\,3$ is $3\,5\,9\,7\,1\,6\,8\,4\,2$, since

$$\begin{pmatrix} 5 & 9 & 1 & 8 & 2 & 6 & 4 & 7 & 3 \\ 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \end{pmatrix} = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 \\ 3 & 5 & 9 & 7 & 1 & 6 & 8 & 4 & 2 \end{pmatrix}.$$

Another way to define the inverse is to say that $a'_j = k$ if and only if $a_k = j$.

The inverse of a permutation was first defined by H. A. Rothe [in *Sammlung combinatorisch-analytischer Abhandlungen*, edited by K. F. Hindenburg, **2** (Leipzig: 1800), 263–305], who noticed an interesting connection between inverses and inversions: *The inverse of a permutation has exactly as many inversions as the permutation itself.* Rothe's proof of this fact was not the simplest possible one, but it is instructive and quite pretty nevertheless. We construct an $n \times n$ chessboard having a dot in column $j$ of row $i$ whenever $a_i = j$. Then we put $\times$'s in all squares that have dots lying both below (in the same column) and to their right (in the same row). For example, the diagram for $5\,9\,1\,8\,2\,6\,4\,7\,3$ is

![Rothe's diagram for 5 9 1 8 2 6 4 7 3](../../assets/vol3/fig_5_1_1_rothe_diagram.png)

The number of $\times$'s is the number of inversions, since it is easy to see that $b_j$ is the number of $\times$'s in column $j$. Now if we transpose the diagram — interchanging rows and columns — we get the diagram corresponding to the inverse of the original permutation. Hence the number of $\times$'s (the number of inversions) is the same in both cases. Rothe used this fact to prove that the determinant of a matrix is unchanged when the matrix is transposed.

The analysis of several sorting algorithms involves the knowledge of how many permutations of $n$ elements have exactly $k$ inversions. Let us denote that number by $I_n(k)$; Table 1 lists the first few values of this function.

By considering the inversion table $b_1 b_2 \dots b_n$, it is obvious that $I_n(0) = 1$, $I_n(1) = n - 1$, and there is a symmetry property

$$I_n\left(\binom{n}{2} - k\right) = I_n(k). \tag{6}$$

<!-- [Vol. 3 | Book Page 15 | PDF Page 26] -->

**Table 1**  
PERMUTATIONS WITH $k$ INVERSIONS

| $n$ | $I_n(0)$ | $I_n(1)$ | $I_n(2)$ | $I_n(3)$ | $I_n(4)$ | $I_n(5)$ | $I_n(6)$ | $I_n(7)$ | $I_n(8)$ | $I_n(9)$ | $I_n(10)$ | $I_n(11)$ |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | 1 | 3 | 5 | 6 | 5 | 3 | 1 | 0 | 0 | 0 | 0 | 0 |
| 5 | 1 | 4 | 9 | 15 | 20 | 22 | 20 | 15 | 9 | 4 | 1 | 0 |
| 6 | 1 | 5 | 14 | 29 | 49 | 71 | 90 | 101 | 101 | 90 | 71 | 49 |

*(Note: In Table 1, a staircase zigzag line separates the entries $I_n(k)$ with $k < n$ on the left from those with $k \ge n$ on the right.)*

Furthermore, since each of the $b$'s can be chosen independently of the others, it is not difficult to see that the generating function

$$G_n(z) = I_n(0) + I_n(1)z + I_n(2)z^2 + \dots \tag{7}$$

satisfies $G_n(z) = (1 + z + \dots + z^{n-1}) G_{n-1}(z)$; hence it has the comparatively simple form noticed by O. Rodriguez [*J. de Math.* **4** (1839), 236–240]:

$$(1 + z + \dots + z^{n-1}) \dots (1 + z)(1) = (1 - z^n) \dots (1 - z^2)(1 - z) / (1 - z)^n. \tag{8}$$

From this generating function, we can easily extend Table 1, and we can verify that the numbers below the zigzag line in that table satisfy

$$I_n(k) = I_n(k - 1) + I_{n-1}(k), \qquad \text{for} \quad k < n. \tag{9}$$

(This relation does *not* hold *above* the zigzag line.) A more complicated argument (see exercise 14) shows that, in fact, we have the formulas

$$\begin{aligned}
I_n(2) &= \binom{n}{2} - 1, && n \ge 2; \\
I_n(3) &= \binom{n + 1}{3} - \binom{n}{1}, && n \ge 3; \\
I_n(4) &= \binom{n + 2}{4} - \binom{n + 1}{2}, && n \ge 4; \\
I_n(5) &= \binom{n + 3}{5} - \binom{n + 2}{3} + 1, && n \ge 5;
\end{aligned}$$

in general, the formula for $I_n(k)$ contains about $1.6\sqrt{k}$ terms:

$$\begin{aligned}
I_n(k) &= \binom{n + k - 2}{k} - \binom{n + k - 3}{k - 2} + \binom{n + k - 6}{k - 5} + \binom{n + k - 8}{k - 7} - \dots \\
&\quad + (-1)^j \left( \binom{n + k - u_j - 1}{k - u_j} + \binom{n + k - u_j - j - 1}{k - u_j - j} \right) + \dots, \quad n \ge k,
\end{aligned} \tag{10}$$

where $u_j = (3j^2 - j)/2$ is a so-called "pentagonal number."

If we divide $G_n(z)$ by $n!$ we get the generating function $g_n(z)$ for the probability distribution of the number of inversions in a random permutation

<!-- [Vol. 3 | Book Page 16 | PDF Page 27] -->

of $n$ elements. This is the product

$$g_n(z) = h_1(z) h_2(z) \dots h_n(z), \tag{11}$$

where $h_k(z) = (1 + z + \dots + z^{k-1})/k$ is the generating function for the uniform distribution of a random nonnegative integer less than $k$. It follows that

$$\begin{aligned}
\operatorname{mean}(g_n) &= \operatorname{mean}(h_1) + \operatorname{mean}(h_2) + \dots + \operatorname{mean}(h_n) \\
&= 0 + \frac{1}{2} + \dots + \frac{n - 1}{2} = \frac{n(n - 1)}{4}; \tag{12} \\
\operatorname{var}(g_n) &= \operatorname{var}(h_1) + \operatorname{var}(h_2) + \dots + \operatorname{var}(h_n) \\
&= 0 + \frac{1}{4} + \dots + \frac{n^2 - 1}{12} = \frac{n(2n + 5)(n - 1)}{72}. \tag{13}
\end{aligned}$$

So the average number of inversions is rather large, about $\frac{1}{4}n^2$; the standard deviation is also rather large, about $\frac{1}{6}n^{3/2}$.

A remarkable discovery about the distribution of inversions was made by P. A. MacMahon [*Amer. J. Math.* **35** (1913), 281–322]. Let us define the *index* of the permutation $a_1 a_2 \dots a_n$ as the sum of all subscripts $j$ such that $a_j > a_{j+1}$, $1 \le j < n$. For example, the index of $5\,9\,1\,8\,2\,6\,4\,7\,3$ is $2 + 4 + 6 + 8 = 20$. By coincidence the index is the same as the number of inversions in this case. If we list the 24 permutations of $\{1, 2, 3, 4\}$, namely

| Permutation | Index | Inversions | Permutation | Index | Inversions |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $1\ 2\ 3\ 4$ | 0 | 0 | $3 \mid 1\ 2\ 4$ | 1 | 2 |
| $1\ 2\ 4 \mid 3$ | 3 | 1 | $3 \mid 1\ 4 \mid 2$ | 4 | 3 |
| $1\ 3 \mid 2\ 4$ | 2 | 1 | $3 \mid 2 \mid 1\ 4$ | 3 | 3 |
| $1\ 3\ 4 \mid 2$ | 3 | 2 | $3 \mid 2\ 4 \mid 1$ | 4 | 4 |
| $1\ 4 \mid 2\ 3$ | 2 | 2 | $3\ 4 \mid 1\ 2$ | 2 | 4 |
| $1\ 4 \mid 3 \mid 2$ | 5 | 3 | $3\ 4 \mid 2 \mid 1$ | 5 | 5 |
| $2 \mid 1\ 3\ 4$ | 1 | 1 | $4 \mid 1\ 2\ 3$ | 1 | 3 |
| $2 \mid 1\ 4 \mid 3$ | 4 | 2 | $4 \mid 1\ 3 \mid 2$ | 4 | 4 |
| $2\ 3 \mid 1\ 4$ | 2 | 2 | $4 \mid 2 \mid 1\ 3$ | 3 | 4 |
| $2\ 3\ 4 \mid 1$ | 3 | 3 | $4 \mid 2\ 3 \mid 1$ | 4 | 5 |
| $2\ 4 \mid 1\ 3$ | 2 | 3 | $4 \mid 3 \mid 1\ 2$ | 3 | 5 |
| $2\ 4 \mid 3 \mid 1$ | 5 | 4 | $4 \mid 3 \mid 2 \mid 1$ | 6 | 6 |

we see that *the number of permutations having a given index, $k$, is the same as the number having $k$ inversions.*

At first this fact might appear to be almost obvious, but further scrutiny makes it very mysterious. MacMahon gave an ingenious indirect proof, as follows: Let $\operatorname{ind}(a_1 a_2 \dots a_n)$ be the index of the permutation $a_1 a_2 \dots a_n$, and let

$$H_n(z) = \sum z^{\operatorname{ind}(a_1 a_2 \dots a_n)} \tag{14}$$

be the corresponding generating function; the sum in $(14)$ is over all permutations of $\{1, 2, \dots, n\}$. We wish to show that $H_n(z) = G_n(z)$. For this purpose we will

<!-- [Vol. 3 | Book Page 17 | PDF Page 28] -->

define a one-to-one correspondence between arbitrary $n$-tuples $(q_1, q_2, \dots, q_n)$ of nonnegative integers, on the one hand, and ordered pairs of $n$-tuples

$$((a_1 a_2 \dots a_n), (p_1, p_2, \dots, p_n))$$

on the other hand, where $a_1 a_2 \dots a_n$ is a permutation of the indices $\{1, 2, \dots, n\}$ and $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$. This correspondence will satisfy the condition

$$q_1 + q_2 + \dots + q_n = \operatorname{ind}(a_1, a_2, \dots, a_n) + (p_1 + p_2 + \dots + p_n). \tag{15}$$

The generating function $\sum z^{q_1 + q_2 + \dots + q_n}$, summed over all $n$-tuples of nonnegative integers $(q_1, q_2, \dots, q_n)$, is $Q_n(z) = 1/(1 - z)^n$; and the generating function $\sum z^{p_1 + p_2 + \dots + p_n}$, summed over all $n$-tuples of integers $(p_1, p_2, \dots, p_n)$ such that $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$, is

$$P_n(z) = 1 / (1 - z)(1 - z^2) \dots (1 - z^n), \tag{16}$$

as shown in exercise 15. In view of $(15)$, the one-to-one correspondence we are about to establish will prove that $Q_n(z) = H_n(z) P_n(z)$, that is,

$$H_n(z) = Q_n(z) / P_n(z). \tag{17}$$

But $Q_n(z) / P_n(z)$ is $G_n(z)$, by $(8)$.

The desired correspondence is defined by a simple sorting procedure: Any $n$-tuple $(q_1, q_2, \dots, q_n)$ can be rearranged into nonincreasing order $q_{a_1} \ge q_{a_2} \ge \dots \ge q_{a_n}$ in a *stable* manner, where $a_1 a_2 \dots a_n$ is a permutation such that $q_{a_j} = q_{a_{j+1}}$ implies $a_j < a_{j+1}$. We set $(p_1, p_2, \dots, p_n) = (q_{a_1}, q_{a_2}, \dots, q_{a_n})$ and then, for $1 \le j < n$, subtract $1$ from each of $p_1, \dots, p_j$ for each $j$ such that $a_j > a_{j+1}$. We still have $p_1 \ge p_2 \ge \dots \ge p_n$, because $p_j$ was strictly greater than $p_{j+1}$ whenever $a_j > a_{j+1}$. The resulting pair $((a_1, a_2, \dots, a_n), (p_1, p_2, \dots, p_n))$ satisfies $(15)$, because the total reduction of the $p$'s is $\operatorname{ind}(a_1 a_2 \dots a_n)$. For example, if $n = 9$ and $(q_1, \dots, q_9) = (3, 1, 4, 1, 5, 9, 2, 6, 5)$, we find $a_1 \dots a_9 = 6\,8\,5\,9\,3\,1\,7\,2\,4$ and $(p_1, \dots, p_9) = (5, 2, 2, 2, 2, 2, 1, 1, 1)$.

Conversely, we can easily go back to $(q_1, q_2, \dots, q_n)$ when $a_1 a_2 \dots a_n$ and $(p_1, p_2, \dots, p_n)$ are given. (See exercise 17.) So the desired correspondence has been established, and MacMahon's index theorem has been proved.

D. Foata and M. P. Schützenberger discovered a surprising extension of MacMahon's theorem, about 65 years after MacMahon's original publication: *The number of permutations of $n$ elements that have $k$ inversions and index $l$ is the same as the number that have $l$ inversions and index $k$.* In fact, Foata and Schützenberger found a simple one-to-one correspondence between permutations of the first kind and permutations of the second (see exercise 25).

### EXERCISES

- **1.** $[10]$ What is the inversion table for the permutation $2\,7\,1\,8\,4\,5\,9\,3\,6$? What permutation has the inversion table $5\,0\,1\,2\,1\,2\,0\,0$?

- **2.** $[M20]$ In the classical problem of Josephus (exercise 1.3.2–22), $n$ men are initially arranged in a circle; the $m$th man is executed, the circle closes, and every $m$th man is repeatedly eliminated until all are dead. The resulting execution order is a permutation

<!-- [Vol. 3 | Book Page 18 | PDF Page 29] -->

  of $\{1, 2, \dots, n\}$. For example, when $n = 8$ and $m = 4$ the order is $5\,4\,6\,1\,3\,8\,7\,2$; the inversion table corresponding to this permutation is $3\,6\,3\,1\,0\,0\,1\,0$.

  Give a simple recurrence relation for the elements $b_1 b_2 \dots b_n$ of the inversion table in the general Josephus problem for $n$ men, when every $m$th man is executed.

- **3.** $[18]$ If the permutation $a_1 a_2 \dots a_n$ corresponds to the inversion table $b_1 b_2 \dots b_n$, what is the permutation $\bar{a}_1 \bar{a}_2 \dots \bar{a}_n$ that corresponds to the inversion table

$$(n - 1 - b_1)(n - 2 - b_2) \dots (0 - b_n)?$$

- ► **4.** $[20]$ Design an algorithm suitable for computer implementation that constructs the permutation $a_1 a_2 \dots a_n$ corresponding to a given inversion table $b_1 b_2 \dots b_n$ satisfying $(3)$. [*Hint:* Consider a linked-memory technique.]

- **5.** $[35]$ The algorithm of exercise 4 requires an execution time roughly proportional to $n + b_1 + \dots + b_n$ on typical computers, and this is $\Theta(n^2)$ on the average. Is there an algorithm whose worst-case running time is substantially better than order $n^2$?

- ► **6.** $[26]$ Design an algorithm that computes the inversion table $b_1 b_2 \dots b_n$ corresponding to a given permutation $a_1 a_2 \dots a_n$ of $\{1, 2, \dots, n\}$, where the running time is essentially proportional to $n \log n$ on typical computers.

- **7.** $[20]$ Several other kinds of inversion tables can be defined, corresponding to a given permutation $a_1 a_2 \dots a_n$ of $\{1, 2, \dots, n\}$, besides the particular table $b_1 b_2 \dots b_n$ defined in the text; in this exercise we will consider three other types of inversion tables that arise in applications.

  Let $c_j$ be the number of inversions whose *first* component is $j$, that is, the number of elements to the *right* of $j$ that are less than $j$. [Corresponding to $(1)$ we have the table $0\,0\,0\,1\,4\,2\,1\,5\,7$; clearly $0 \le c_j < j$.] Let $B_j = b_{a_j}$ and $C_j = c_{a_j}$.

  Show that $0 \le B_j < j$ and $0 \le C_j \le n - j$, for $1 \le j \le n$; furthermore show that the permutation $a_1 a_2 \dots a_n$ can be determined uniquely when either $c_1 c_2 \dots c_n$ or $B_1 B_2 \dots B_n$ or $C_1 C_2 \dots C_n$ is given.

- **8.** $[M24]$ Continuing the notation of exercise 7, let $a'_1 a'_2 \dots a'_n$ be the inverse of the permutation $a_1 a_2 \dots a_n$, and let the corresponding inversion tables be $b'_1 b'_2 \dots b'_n$, $c'_1 c'_2 \dots c'_n$, $B'_1 B'_2 \dots B'_n$, and $C'_1 C'_2 \dots C'_n$. Find as many interesting relations as you can between the numbers $a_j$, $b_j$, $c_j$, $B_j$, $C_j$, $a'_j$, $b'_j$, $c'_j$, $B'_j$, $C'_j$.

- ► **9.** $[M21]$ Prove that, in the notation of exercise 7, the permutation $a_1 a_2 \dots a_n$ is an involution (that is, its own inverse) if and only if $b_j = C_j$ for $1 \le j \le n$.

- **10.** $[HM20]$ Consider Fig. 1 as a polyhedron in three dimensions. What is the diameter of the truncated octahedron (the distance between vertex $1234$ and vertex $4321$), if all of its edges have unit length?

- **11.** $[M25]$ If $\pi = a_1 a_2 \dots a_n$ is a permutation of $\{1, 2, \dots, n\}$, let

$$E(\pi) = \{ (a_i, a_j) \mid i < j,\, a_i > a_j \}$$

  be the set of its inversions, and let

$$\bar{E}(\pi) = \{ (a_i, a_j) \mid i > j,\, a_i > a_j \}$$

  be the non-inversions.
  - **a)** Prove that $E(\pi)$ and $\bar{E}(\pi)$ are transitive. (A set $S$ of ordered pairs is called *transitive* if $(a, c)$ is in $S$ whenever both $(a, b)$ and $(b, c)$ are in $S$.)

<!-- [Vol. 3 | Book Page 19 | PDF Page 30] -->

  - **b)** Conversely, let $E$ be any transitive subset of $T = \{ (x, y) \mid 1 \le y < x \le n \}$ whose complement $\bar{E} = T \setminus E$ is also transitive. Prove that there exists a permutation $\pi$ such that $E(\pi) = E$.

- **12.** $[M28]$ Continuing the notation of the previous exercise, prove that if $\pi_1$ and $\pi_2$ are permutations and if $E$ is the smallest transitive set containing $E(\pi_1) \cup E(\pi_2)$, then $\bar{E}$ is transitive. [Hence, if we say $\pi_1$ is "above" $\pi_2$ whenever $E(\pi_1) \subseteq E(\pi_2)$, a *lattice* of permutations is defined; there is a unique "lowest" permutation "above" two given permutations. Figure 1 is the lattice diagram when $n = 4$.]

- **13.** $[M23]$ It is well known that half of the terms in the expansion of a determinant have a plus sign, and half have a minus sign. In other words, there are just as many permutations with an *even* number of inversions as with an *odd* number, when $n \ge 2$. Show that, in general, the number of permutations having a number of inversions congruent to $t$ modulo $m$ is $n!/m$, regardless of the integer $t$, whenever $n \ge m$.

- **14.** $[M24]$ (F. Franklin.) A *partition* of $n$ into $k$ distinct parts is a representation $n = p_1 + p_2 + \dots + p_k$, where $p_1 > p_2 > \dots > p_k > 0$. For example, the partitions of $7$ into distinct parts are $7$, $6 + 1$, $5 + 2$, $4 + 3$, $4 + 2 + 1$. Let $f_k(n)$ be the number of partitions of $n$ into $k$ distinct parts; prove that $\sum_k (-1)^k f_k(n) = 0$, unless $n$ has the form $(3j^2 \pm j)/2$, for some nonnegative integer $j$; in the latter case the sum is $(-1)^j$. For example, when $n = 7$ the sum is $-1 + 3 - 1 = 1$, and $7 = (3 \cdot 2^2 + 2)/2$. [*Hint:* Represent a partition as an array of dots, putting $p_i$ dots in the $i$th row, for $1 \le i \le k$. Find the smallest $j$ such that $p_{j+1} < p_j - 1$, and encircle the rightmost dots in the first $j$ rows. If $j < p_k$, these $j$ dots can usually be removed, tilted $45^\circ$, and placed as a new $(k+1)$st row. On the other hand if $j \ge p_k$, the $k$th row of dots can usually be removed, tilted $45^\circ$, and placed to the right of the circled dots. (See Fig. 2.) This process pairs off partitions having an odd number of rows with partitions having an even number of rows, in most cases, so only unpaired partitions must be considered in the sum.]

![Fig. 2. Franklin's correspondence between partitions with distinct parts.](../../assets/vol3/fig_5_1_1_2.png)

**Fig. 2.** Franklin's correspondence between partitions with distinct parts.

  *Note:* As a consequence, we obtain Euler's formula

$$\begin{aligned}
(1 - z)(1 - z^2)(1 - z^3) \dots &= 1 - z - z^2 + z^5 + z^7 - z^{12} - z^{15} + \dots \\
&= \sum_{-\infty < j < \infty} (-1)^j z^{(3j^2 + j)/2}.
\end{aligned}$$

  The generating function for ordinary partitions (whose parts are not necessarily distinct) is $\sum p(n) z^n = 1 / (1 - z)(1 - z^2)(1 - z^3)\dots$; hence we obtain a nonobvious recurrence relation for the partition numbers,

$$p(n) = p(n - 1) + p(n - 2) - p(n - 5) - p(n - 7) + p(n - 12) + p(n - 15) - \dots\,.$$

<!-- [Vol. 3 | Book Page 20 | PDF Page 31] -->

- **15.** $[M23]$ Prove that $(16)$ is the generating function for partitions into at most $n$ parts; that is, prove that the coefficient of $z^m$ in $1 / (1 - z)(1 - z^2)\dots(1 - z^n)$ is the number of ways to write $m = p_1 + p_2 + \dots + p_n$ with $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$. [*Hint:* Drawing dots as in exercise 14, show that there is a one-to-one correspondence between $n$-tuples $(p_1, p_2, \dots, p_n)$ such that $p_1 \ge p_2 \ge \dots \ge p_n \ge 0$ and sequences $(P_1, P_2, P_3, \dots)$ such that $n \ge P_1 \ge P_2 \ge P_3 \ge \dots \ge 0$, with the property that $p_1 + p_2 + \dots + p_n = P_1 + P_2 + P_3 + \dots$. In other words, partitions into at most $n$ parts correspond to partitions into parts not exceeding $n$.]

- **16.** $[M25]$ (L. Euler.) Prove the following identities by interpreting both sides of the equations in terms of partitions:

$$\begin{aligned}
\prod_{k \ge 0} \frac{1}{(1 - q^k z)} &= \frac{1}{(1 - z)(1 - qz)(1 - q^2 z)\dots} \\
&= 1 + \frac{z}{1 - q} + \frac{z^2}{(1 - q)(1 - q^2)} + \dots = \sum_{n \ge 0} z^n \bigg/ \prod_{1 \le k \le n} (1 - q^k). \\[6pt]
\prod_{k \ge 0} (1 + q^k z) &= (1 + z)(1 + qz)(1 + q^2 z)\dots \\
&= 1 + \frac{z}{1 - q} + \frac{z^2 q}{(1 - q)(1 - q^2)} + \dots = \sum_{n \ge 0} z^n q^{n(n-1)/2} \bigg/ \prod_{1 \le k \le n} (1 - q^k).
\end{aligned}$$

- **17.** $[20]$ In MacMahon's correspondence defined at the end of this section, what are the 24 quadruples $(q_1, q_2, q_3, q_4)$ for which $(p_1, p_2, p_3, p_4) = (0, 0, 0, 0)$?

- **18.** $[M30]$ (T. Hibbard, *CACM* **6** (1963), 210.) Let $n > 0$, and assume that a sequence of $2^n$ $n$-bit integers $X_0, \dots, X_{2^n - 1}$ has been generated at random, where each bit of each number is independently equal to $1$ with probability $p$. Consider the sequence $X_0 \oplus 0$, $X_1 \oplus 1$, $\dots$, $X_{2^n - 1} \oplus (2^n - 1)$, where $\oplus$ denotes the "exclusive or" operation on the binary representations. Thus if $p = 0$, the sequence is $0, 1, \dots, 2^n - 1$, and if $p = 1$ it is $2^n - 1, \dots, 1, 0$; and when $p = \frac{1}{2}$, each element of the sequence is a random integer between $0$ and $2^n - 1$. For general $p$ this is a useful way to generate a sequence of random integers with a biased number of inversions, although the distribution of the elements of the sequence taken as a whole is uniform in the sense that each $n$-bit integer has the same distribution. What is the average number of inversions in such a sequence, as a function of the probability $p$?

- **19.** $[M28]$ (C. Meyer.) When $m$ is relatively prime to $n$, we know that the sequence $(m \bmod n)(2m \bmod n) \dots ((n - 1)m \bmod n)$ is a permutation of $\{1, 2, \dots, n - 1\}$. Show that the number of inversions of this permutation can be expressed in terms of Dedekind sums (see Section 3.3.3).

- **20.** $[M43]$ The following famous identity due to Jacobi [*Fundamenta Nova Theoriæ Functionum Ellipticarum* (1829), §64] is the basis of many remarkable relationships involving elliptic functions:

$$\begin{aligned}
\prod_{k \ge 1} (1 - u^k v^{k-1})(1 - u^{k-1} v^k)(1 - u^k v^k) \\
&= (1 - u)(1 - v)(1 - uv)(1 - u^2 v)(1 - u v^2)(1 - u^2 v^2)\dots \\
&= 1 - (u + v) + (u^3 v + u v^3) - (u^6 v^3 + u^3 v^6) + \dots \\
&= \sum_{-\infty < j < +\infty} (-1)^j u^{\binom{j}{2}} v^{\binom{j+1}{2}}.
\end{aligned}$$

<!-- [Vol. 3 | Book Page 21 | PDF Page 32] -->

  For example, if we set $u = z$, $v = z^2$, we obtain Euler's formula of exercise 14. If we set $z = \sqrt{u/v}$, $q = \sqrt{uv}$, we obtain

$$\prod_{k \ge 1} (1 - q^{2k-1} z)(1 - q^{2k-1} z^{-1})(1 - q^{2k}) = \sum_{-\infty < n < \infty} (-1)^n z^n q^{n^2}.$$

  Is there a combinatorial proof of Jacobi's identity, analogous to Franklin's proof of the special case in exercise 14? (Thus we want to consider "complex partitions"

$$m + ni = (p_1 + q_1 i) + (p_2 + q_2 i) + \dots + (p_k + q_k i)$$

  where the $p_j + q_j i$ are distinct nonzero complex numbers, $p_j$ and $q_j$ being nonnegative integers with $|p_j - q_j| \le 1$. Jacobi's identity says that the number of such representations with $k$ even is the same as the number with $k$ odd, except when $m$ and $n$ are consecutive triangular numbers.) What other remarkable properties do complex partitions have?

- ► **21.** $[M25]$ (G. D. Knott.) Show that the permutation $a_1 \dots a_n$ is obtainable with a stack, in the sense of exercise 2.2.1–5 or 2.3.1–6, if and only if $C_j \le C_{j+1} + 1$ for $1 \le j < n$ in the notation of exercise 7.

- **22.** $[M26]$ Given a permutation $a_1 a_2 \dots a_n$ of $\{1, 2, \dots, n\}$, let $h_j$ be the number of indices $i < j$ such that $a_i \in \{a_j + 1, a_j + 2, \dots, a_{j+1}\}$. (If $a_{j+1} < a_j$, the elements of this set "wrap around" from $n$ to $1$. When $j = n$ we use the set $\{a_n + 1, a_n + 2, \dots, n\}$.) For example, the permutation $5\,9\,1\,8\,2\,6\,4\,7\,3$ leads to $h_1 \dots h_9 = 0\,0\,1\,2\,1\,4\,2\,4\,6$.
  - **a)** Prove that $a_1 a_2 \dots a_n$ can be reconstructed from the numbers $h_1 h_2 \dots h_n$.
  - **b)** Prove that $h_1 + h_2 + \dots + h_n$ is the index of $a_1 a_2 \dots a_n$.

- ► **23.** $[M27]$ (*Russian roulette.*) A group of $n$ condemned men who prefer probability theory to number theory might choose to commit suicide by sitting in a circle and modifying Josephus's method (exercise 2) as follows: The first prisoner holds a gun and aims it at his head; with probability $p$ he dies and leaves the circle. Then the second man takes the gun and proceeds in the same way. Play continues cyclically, with constant probability $p > 0$, until everyone is dead.

  Let $a_j = k$ if man $k$ is the $j$th to die. Prove that the death order $a_1 a_2 \dots a_n$ occurs with a probability that is a function only of $n$, $p$, and the index of the dual permutation $(n + 1 - a_n)\dots(n + 1 - a_2)(n + 1 - a_1)$. What death order is least likely?

- **24.** $[M26]$ Given integers $t(1)\, t(2) \dots t(n)$ with $t(j) \ge j$, the *generalized index* of a permutation $a_1 a_2 \dots a_n$ is the sum of all subscripts $j$ such that $a_j > t(a_{j+1})$, plus the total number of inversions such that $i < j$ and $t(a_j) \ge a_i > a_j$. Thus when $t(j) = j$ for all $j$, the generalized index is the same as the index; but when $t(j) \ge n$ for all $j$ it is the number of inversions. Prove that the number of permutations whose generalized index equals $k$ is the same as the number of permutations having $k$ inversions. [*Hint:* Show that, if we take any permutation $a_1 \dots a_{n-1}$ of $\{1, \dots, n - 1\}$ and insert the number $n$ in all possible places, we increase the generalized index by the numbers $\{0, 1, \dots, n - 1\}$ in some order.]

- ► **25.** $[M30]$ (Foata and Schützenberger.) If $\alpha = a_1 \dots a_n$ is a permutation, let $\operatorname{ind}(\alpha)$ be its index, and let $\operatorname{inv}(\alpha)$ count its inversions.
  - **a)** Define a one-to-one correspondence that takes each permutation $\alpha$ of $\{1, \dots, n\}$ to a permutation $f(\alpha)$ that has the following two properties: (i) $\operatorname{ind}(f(\alpha)) = \operatorname{inv}(\alpha)$; (ii) for $1 \le j < n$, the number $j$ appears to the left of $j + 1$ in $f(\alpha)$ if and only if it appears to the left of $j + 1$ in $\alpha$. What permutation does your

<!-- [Vol. 3 | Book Page 22 | PDF Page 33] -->

    construction assign to $f(\alpha)$ when $\alpha = 1\,9\,8\,2\,6\,3\,7\,4\,5$? For what permutation $\alpha$ is $f(\alpha) = 1\,9\,8\,2\,6\,3\,7\,4\,5$? [*Hint:* If $n > 1$, write $\alpha = x_1 \alpha_1 x_2 \alpha_2 \dots x_k \alpha_k a_n$, where $x_1, \dots, x_k$ are all the elements $< a_n$ if $a_1 < a_n$, otherwise $x_1, \dots, x_k$ are all the elements $> a_n$; the other elements appear in (possibly empty) strings $\alpha_1, \dots, \alpha_k$. Compare the number of inversions of $h(\alpha) = \alpha_1 x_1 \alpha_2 x_2 \dots \alpha_k x_k$ to $\operatorname{inv}(\alpha)$; in this construction the number $a_n$ does not appear in $h(\alpha)$.]
  - **b)** Use $f$ to define another one-to-one correspondence $g$ having the following two properties: (i) $\operatorname{ind}(g(\alpha)) = \operatorname{inv}(\alpha)$; (ii) $\operatorname{inv}(g(\alpha)) = \operatorname{ind}(\alpha)$. [*Hint:* Consider inverse permutations.]

- **26.** $[M25]$ What is the statistical correlation coefficient between the number of inversions and the index of a random permutation? (See Eq. 3.3.2–(24).)

- **27.** $[M37]$ Prove that, in addition to $(15)$, there is a simple relationship between $\operatorname{inv}(a_1 a_2 \dots a_n)$ and the $n$-tuple $(q_1, q_2, \dots, q_n)$. Use this fact to generalize the derivation of $(17)$, obtaining an algebraic characterization of the bivariate generating function

$$H_n(w, z) = \sum w^{\operatorname{inv}(a_1 a_2 \dots a_n)} z^{\operatorname{ind}(a_1 a_2 \dots a_n)},$$

  where the sum is over all $n!$ permutations $a_1 a_2 \dots a_n$.

- ► **28.** $[25]$ (R. W. Floyd, 1983.) If $a_1 a_2 \dots a_n$ is a permutation of $\{1, 2, \dots, n\}$, its *total displacement* is defined to be $\sum_{j=1}^n |a_j - j|$. Find upper and lower bounds for total displacement in terms of the number of inversions.

- **29.** $[28]$ If $\pi = a_1 a_2 \dots a_n$ and $\pi' = a'_1 a'_2 \dots a'_n$ are permutations of $\{1, 2, \dots, n\}$, their product $\pi \pi'$ is $a'_{a_1} a'_{a_2} \dots a'_{a_n}$. Let $\operatorname{inv}(\pi)$ denote the number of inversions, as in exercise 25. Show that $\operatorname{inv}(\pi \pi') \le \operatorname{inv}(\pi) + \operatorname{inv}(\pi')$, and that equality holds if and only if $\pi \pi'$ is "below" $\pi'$ in the sense of exercise 12.
