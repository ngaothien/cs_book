<!-- [Vol. 4A | Book Page 355 | PDF Page 372] -->
<a id="page-355"></a>

# 7.2.1.3. Generating all combinations

Combinatorial mathematics is often described as "the study of permutations, combinations, etc.," so we turn our attention now to combinations. A *combination of $n$ things, taken $t$ at a time*, often called simply a $t$-combination of $n$ things, is a way to select a subset of size $t$ from a given set of size $n$. We know from Eq. 1.2.6–(2) that there are exactly $\binom{n}{t}$ ways to do this; and we learned in Section 3.4.2 how to choose $t$-combinations at random.

Selecting $t$ of $n$ objects is equivalent to choosing the $n - t$ elements not selected. We will emphasize this symmetry by letting
$$n = s + t \tag{1}$$
throughout our discussion, and we will often refer to a $t$-combination of $n$ things as an "$(s, t)$-combination." Thus, an $(s, t)$-combination is a way to subdivide $s + t$ objects into two collections of sizes $s$ and $t$.

> *If I ask how many combinations of 21 can be taken out of 25,*
> *I do in effect ask how many combinations of 4 may be taken.*
> *For there are just as many ways of taking 21 as there are of leaving 4.*
> — AUGUSTUS DE MORGAN, *An Essay on Probabilities* (1838)

There are two main ways to represent $(s, t)$-combinations: We can list the elements $c_t \dots c_2 c_1$ that have been selected, or we can work with binary strings $a_{n-1} \dots a_1 a_0$ for which
$$a_{n-1} + \dots + a_1 + a_0 = t. \tag{2}$$
The string representation has $s$ $0$s and $t$ $1$s, corresponding to elements that are unselected or selected. The list representation $c_t \dots c_2 c_1$ tends to work out best if we let the elements be members of the set $\{0, 1, \dots, n - 1\}$ and if we list them in *decreasing* order:
$$n > c_t > \dots > c_2 > c_1 \ge 0. \tag{3}$$
Binary notation connects these two representations nicely, because the item list $c_t \dots c_2 c_1$ corresponds to the sum
$$2^{c_t} + \dots + 2^{c_2} + 2^{c_1} = \sum_{k=0}^{n-1} a_k 2^k = (a_{n-1} \dots a_1 a_0)_2. \tag{4}$$

<!-- [Vol. 4A | Book Page 356 | PDF Page 373] -->
<a id="page-356"></a>

Of course we could also list the positions $b_s \dots b_2 b_1$ of the $0$s in $a_{n-1} \dots a_1 a_0$, where
$$n > b_s > \dots > b_2 > b_1 \ge 0. \tag{5}$$

Combinations are important not only because subsets are omnipresent in mathematics but also because they are equivalent to many other configurations. For example, every $(s, t)$-combination corresponds to a combination of $s + 1$ things taken $t$ at a time *with repetitions permitted*, also called a *multicombination* of $s + 1$ things, namely a sequence of integers $d_t \dots d_2 d_1$ with
$$s \ge d_t \ge \dots \ge d_2 \ge d_1 \ge 0. \tag{6}$$
One reason is that $d_t \dots d_2 d_1$ solves (6) if and only if $c_t \dots c_2 c_1$ solves (3), where
$$c_t = d_t + t - 1, \quad \dots, \quad c_2 = d_2 + 1, \quad c_1 = d_1 \tag{7}$$
(see exercise 1.2.6–60). And there is another useful way to relate combinations with repetition to ordinary combinations, suggested by Solomon Golomb [*AMM* **75** (1968), 530–531], namely to define
$$e_j = \begin{cases} c_j, & \text{if } c_j \le s; \\ e_{c_j - s}, & \text{if } c_j > s. \end{cases} \tag{8}$$
In this form the numbers $e_t \dots e_1$ don't necessarily appear in descending order, but the multiset $\{e_1, e_2, \dots, e_t\}$ is equal to $\{c_1, c_2, \dots, c_t\}$ if and only if $\{e_1, e_2, \dots, e_t\}$ is a set. (See Table 1 and exercise 1.)

An $(s, t)$-combination is also equivalent to a *composition* of $n + 1$ into $t + 1$ parts, namely an ordered sum
$$n + 1 = p_t + \dots + p_1 + p_0, \qquad \text{where } p_t, \dots, p_1, p_0 \ge 1. \tag{9}$$
The connection with (3) is now
$$p_t = n - c_t, \quad p_{t-1} = c_t - c_{t-1}, \quad \dots, \quad p_1 = c_2 - c_1, \quad p_0 = c_1 + 1. \tag{10}$$
Equivalently, if $q_j = p_j - 1$, we have
$$s = q_t + \dots + q_1 + q_0, \qquad \text{where } q_t, \dots, q_1, q_0 \ge 0, \tag{11}$$
a composition of $s$ into $t + 1$ *nonnegative* parts, related to (6) by setting
$$q_t = s - d_t, \quad q_{t-1} = d_t - d_{t-1}, \quad \dots, \quad q_1 = d_2 - d_1, \quad q_0 = d_1. \tag{12}$$

Furthermore it is easy to see that an $(s, t)$-combination is equivalent to a path of length $s + t$ from corner to corner of an $s \times t$ grid, because such a path contains $s$ vertical steps and $t$ horizontal steps.

Thus, combinations can be studied in at least eight different guises. Table 1 illustrates all $\binom{6}{3} = 20$ possibilities in the case $s = t = 3$.

These cousins of combinations might seem rather bewildering at first glance, but most of them can be understood directly from the binary representation $a_{n-1} \dots a_1 a_0$. Consider, for example, the "random" bit string
$$a_{23} \dots a_1 a_0 = 011001001000011111101101, \tag{13}$$

<!-- [Vol. 4A | Book Page 357 | PDF Page 374] -->
<a id="page-357"></a>

**Table 1**
THE $(3, 3)$-COMBINATIONS AND THEIR EQUIVALENTS

![Table 1. The (3,3)-combinations and their equivalents](../../assets/vol4a/v4a_p357_table_1_paths.png)

| $a_5 a_4 a_3 a_2 a_1 a_0$ | $b_3 b_2 b_1$ | $c_3 c_2 c_1$ | $d_3 d_2 d_1$ | $e_3 e_2 e_1$ | $p_3 p_2 p_1 p_0$ | $q_3 q_2 q_1 q_0$ | path |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `000111` | `543` | `210` | `000` | `210` | `4111` | `3000` | $\uparrow\uparrow\uparrow\rightarrow\rightarrow\rightarrow$ |
| `001011` | `542` | `310` | `100` | `310` | `3211` | `2100` | $\uparrow\uparrow\rightarrow\uparrow\rightarrow\rightarrow$ |
| `001101` | `541` | `320` | `110` | `320` | `3121` | `2010` | $\uparrow\uparrow\rightarrow\rightarrow\uparrow\rightarrow$ |
| `001110` | `540` | `321` | `111` | `321` | `3112` | `2001` | $\uparrow\uparrow\rightarrow\rightarrow\rightarrow\uparrow$ |
| `010011` | `532` | `410` | `200` | `010` | `2311` | `1200` | $\uparrow\rightarrow\uparrow\uparrow\rightarrow\rightarrow$ |
| `010101` | `531` | `420` | `210` | `020` | `2221` | `1110` | $\uparrow\rightarrow\uparrow\rightarrow\uparrow\rightarrow$ |
| `010110` | `530` | `421` | `211` | `121` | `2212` | `1101` | $\uparrow\rightarrow\uparrow\rightarrow\rightarrow\uparrow$ |
| `011001` | `521` | `430` | `220` | `030` | `2131` | `1020` | $\uparrow\rightarrow\rightarrow\uparrow\uparrow\rightarrow$ |
| `011010` | `520` | `431` | `221` | `131` | `2122` | `1011` | $\uparrow\rightarrow\rightarrow\uparrow\rightarrow\uparrow$ |
| `011100` | `510` | `432` | `222` | `232` | `2113` | `1002` | $\uparrow\rightarrow\rightarrow\rightarrow\uparrow\uparrow$ |
| `100011` | `432` | `510` | `300` | `110` | `1411` | `0300` | $\rightarrow\uparrow\uparrow\uparrow\rightarrow\rightarrow$ |
| `100101` | `431` | `520` | `310` | `220` | `1321` | `0210` | $\rightarrow\uparrow\uparrow\rightarrow\uparrow\rightarrow$ |
| `100110` | `430` | `521` | `311` | `221` | `1312` | `0201` | $\rightarrow\uparrow\uparrow\rightarrow\rightarrow\uparrow$ |
| `101001` | `421` | `530` | `320` | `330` | `1231` | `0120` | $\rightarrow\uparrow\rightarrow\uparrow\uparrow\rightarrow$ |
| `101010` | `420` | `531` | `321` | `331` | `1222` | `0111` | $\rightarrow\uparrow\rightarrow\uparrow\rightarrow\uparrow$ |
| `101100` | `410` | `532` | `322` | `332` | `1213` | `0102` | $\rightarrow\uparrow\rightarrow\rightarrow\uparrow\uparrow$ |
| `110001` | `321` | `540` | `330` | `000` | `1141` | `0030` | $\rightarrow\rightarrow\uparrow\uparrow\uparrow\rightarrow$ |
| `110010` | `320` | `541` | `331` | `111` | `1132` | `0021` | $\rightarrow\rightarrow\uparrow\uparrow\rightarrow\uparrow$ |
| `110100` | `310` | `542` | `332` | `222` | `1123` | `0012` | $\rightarrow\rightarrow\uparrow\rightarrow\uparrow\uparrow$ |
| `111000` | `210` | `543` | `333` | `333` | `1114` | `0003` | $\rightarrow\rightarrow\rightarrow\uparrow\uparrow\uparrow$ |

which has $s = 11$ zeros and $t = 13$ ones, hence $n = 24$. The dual combination $b_s \dots b_1$ lists the positions of the zeros, namely
$$23\ 20\ 19\ 17\ 16\ 14\ 13\ 12\ 11\ 4\ 1,$$
because the leftmost position is $n - 1$ and the rightmost is $0$. The primal combination $c_t \dots c_1$ lists the positions of the ones, namely
$$22\ 21\ 18\ 15\ 10\ 9\ 8\ 7\ 6\ 5\ 3\ 2\ 0.$$
The corresponding multicombination $d_t \dots d_1$ lists the number of $0$s to the right of each $1$:
$$10\ 10\ 8\ 6\ 2\ 2\ 2\ 2\ 2\ 2\ 1\ 1\ 0.$$
The composition $p_t \dots p_0$ lists the distances between consecutive $1$s, if we imagine additional $1$s at the left and the right:
$$2\ 1\ 3\ 3\ 5\ 1\ 1\ 1\ 1\ 1\ 2\ 1\ 2\ 1.$$
And the nonnegative composition $q_t \dots q_0$ counts how many $0$s appear between "fenceposts" represented by $1$s:
$$1\ 0\ 2\ 2\ 4\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 1\ 0;$$
thus we have
$$a_{n-1} \dots a_1 a_0 = 0^{q_t} 1 0^{q_{t-1}} 1 \dots 1 0^{q_1} 1 0^{q_0}. \tag{14}$$
The paths in Table 1 also have a simple interpretation (see exercise 2).

<!-- [Vol. 4A | Book Page 358 | PDF Page 375] -->
<a id="page-358"></a>

**Lexicographic generation.** Table 1 shows combinations $a_{n-1} \dots a_1 a_0$ and $c_t \dots c_1$ in lexicographic order, which is also the lexicographic order of $d_t \dots d_1$. Notice that the dual combinations $b_s \dots b_1$ and the corresponding compositions $p_t \dots p_0$, $q_t \dots q_0$ then appear in *reverse* lexicographic order.

Lexicographic order usually suggests the most convenient way to generate combinatorial configurations. Indeed, Algorithm 7.2.1.2L already solves the problem for combinations in the form $a_{n-1} \dots a_1 a_0$, since $(s, t)$-combinations in bitstring form are the same as permutations of the multiset $\{s \cdot 0, t \cdot 1\}$. That general-purpose algorithm can be streamlined in obvious ways when it is applied to this special case. (See also exercise 7.1.3–20, which presents a remarkable sequence of seven bitwise operations that will convert any given binary number $(a_{n-1} \dots a_1 a_0)_2$ to the lexicographically next $t$-combination, assuming that $n$ does not exceed the computer's word length.)

Let's focus, however, on generating combinations in the other principal form $c_t \dots c_2 c_1$, which is more directly relevant to the ways in which combinations are often needed, and which is more compact than the bit strings when $t$ is small compared to $n$. In the first place we should keep in mind that a simple sequence of nested loops will do the job nicely when $t$ is very small. For example, when $t = 3$ the following instructions suffice:
$$\begin{aligned}
&\text{For } c_3 = 2, 3, \dots, n - 1 \text{ (in this order) do the following:} \\
&\quad \text{For } c_2 = 1, 2, \dots, c_3 - 1 \text{ (in this order) do the following:} \\
&\quad\quad \text{For } c_1 = 0, 1, \dots, c_2 - 1 \text{ (in this order) do the following:} \\
&\quad\quad\quad \text{Visit the combination } c_3 c_2 c_1.
\end{aligned} \tag{15}$$
(See the analogous situation in 7.2.1.1–(3).)

On the other hand when $t$ is variable or not so small, we can generate combinations lexicographically by following the general recipe discussed after Algorithm 7.2.1.2L, namely to find the rightmost element $c_j$ that can be increased and then to set the subsequent elements $c_{j-1} \dots c_1$ to their smallest possible values:

**Algorithm L** (*Lexicographic combinations*). This algorithm generates all $t$-combinations $c_t \dots c_2 c_1$ of the $n$ numbers $\{0, 1, \dots, n - 1\}$, given $n \ge t \ge 0$. Additional variables $c_{t+1}$ and $c_{t+2}$ are used as sentinels.
- **L1.** [Initialize.] Set $c_j \leftarrow j - 1$ for $1 \le j \le t$; also set $c_{t+1} \leftarrow n$ and $c_{t+2} \leftarrow 0$.
- **L2.** [Visit.] Visit the combination $c_t \dots c_2 c_1$.
- **L3.** [Find $j$.] Set $j \leftarrow 1$. Then, while $c_j + 1 = c_{j+1}$, set $c_j \leftarrow j - 1$ and $j \leftarrow j + 1$; eventually the condition $c_j + 1 \ne c_{j+1}$ will occur.
- **L4.** [Done?] Terminate the algorithm if $j > t$.
- **L5.** [Increase $c_j$.] Set $c_j \leftarrow c_j + 1$ and return to L2. $\blacksquare$

The running time of this algorithm is not difficult to analyze. Step L3 sets $c_j \leftarrow j - 1$ just after visiting a combination for which $c_{j+1} = c_1 + j$, and the number of such combinations is the number of solutions to the inequalities
$$n > c_t > \dots > c_{j+1} \ge j; \tag{16}$$

<!-- [Vol. 4A | Book Page 359 | PDF Page 376] -->
<a id="page-359"></a>

but this formula is equivalent to a $(t - j)$-combination of the $n - j$ objects $\{n - 1, \dots, j\}$, so the assignment $c_j \leftarrow j - 1$ occurs exactly $\binom{n-j}{t-j}$ times. Summing for $1 \le j \le t$ tells us that the loop in step L3 is performed
$$\binom{n-1}{t-1} + \binom{n-2}{t-2} + \dots + \binom{n-t}{0} = \binom{n-1}{s} + \binom{n-2}{s} + \dots + \binom{s}{s} = \binom{n}{s+1} \tag{17}$$
times altogether, or an average of
$$\binom{n}{s+1} \bigg/ \binom{n}{t} = \frac{n!}{(s+1)!\,(t-1)!} \bigg/ \frac{n!}{s!\,t!} = \frac{t}{s+1} \tag{18}$$
times per visit. This ratio is less than $1$ when $t \le s$, so Algorithm L is quite efficient in such cases.

But the quantity $t/(s + 1)$ can be embarrassingly large when $t$ is near $n$ and $s$ is small. Indeed, Algorithm L occasionally sets $c_j \leftarrow j - 1$ needlessly, at times when $c_j$ already equals $j - 1$. Further scrutiny reveals that we need not always search for the index $j$ that is needed in steps L4 and L5, since the correct value of $j$ can often be predicted from the actions just taken. For example, after we have increased $c_4$ and reset $c_3 c_2 c_1$ to their starting values $210$, the next combination will inevitably increase $c_3$. These observations lead to a tuned-up version of the algorithm:

**Algorithm T** (*Lexicographic combinations*). This algorithm is like Algorithm L, but faster. It also assumes, for convenience, that $t < n$.
- **T1.** [Initialize.] Set $c_j \leftarrow j - 1$ for $1 \le j \le t$; then set $c_{t+1} \leftarrow n$, $c_{t+2} \leftarrow 0$, and $j \leftarrow t$.
- **T2.** [Visit.] (At this point $j$ is the smallest index such that $c_{j+1} > j$.) Visit the combination $c_t \dots c_2 c_1$. Then, if $j > 0$, set $x \leftarrow j$ and go to step T6.
- **T3.** [Easy case?] If $c_1 + 1 < c_2$, set $c_1 \leftarrow c_1 + 1$ and return to T2. Otherwise set $j \leftarrow 2$.
- **T4.** [Find $j$.] Set $c_{j-1} \leftarrow j - 2$ and $x \leftarrow c_j + 1$. If $x = c_{j+1}$, set $j \leftarrow j + 1$ and repeat step T4.
- **T5.** [Done?] Terminate the algorithm if $j > t$.
- **T6.** [Increase $c_j$.] Set $c_j \leftarrow x$, $j \leftarrow j - 1$, and return to T2. $\blacksquare$

Now $j = 0$ in step T2 if and only if $c_1 > 0$, so the assignments in step T4 are never redundant. Exercise 6 carries out a complete analysis of Algorithm T.

Notice that the parameter $n$ appears only in the initialization steps L1 and T1, not in the principal parts of Algorithms L and T. Thus we can think of the process as generating the first $\binom{n}{t}$ combinations of an *infinite* list, which depends only on $t$. This simplification arises because the list of $t$-combinations for $n + 1$ things begins with the list for $n$ things, under our conventions; we have been using lexicographic order on the decreasing sequences $c_t \dots c_1$ for this very reason, instead of working with the increasing sequences $c_1 \dots c_t$.

Derrick Lehmer noticed another pleasant property of Algorithms L and T [*Applied Combinatorial Mathematics*, edited by E. F. Beckenbach (1964), 27–30]:

<!-- [Vol. 4A | Book Page 360 | PDF Page 377] -->
<a id="page-360"></a>

**Theorem L.** *The combination $c_t \dots c_2 c_1$ is visited after exactly*
$$\binom{c_t}{t} + \dots + \binom{c_2}{2} + \binom{c_1}{1} \tag{19}$$
*other combinations have been visited.*

*Proof.* There are $\binom{c_k}{k}$ combinations $c'_t \dots c'_2 c'_1$ with $c'_j = c_j$ for $t \ge j > k$ and $c'_k < c_k$, namely $c_t \dots c_{k+1}$ followed by the $k$-combinations of $\{0, \dots, c_k - 1\}$. $\blacksquare$

When $t = 3$, for example, the numbers
$$\binom{2}{3} + \binom{1}{2} + \binom{0}{1}, \quad \binom{3}{3} + \binom{1}{2} + \binom{0}{1}, \quad \binom{3}{3} + \binom{2}{2} + \binom{0}{1}, \quad \dots, \quad \binom{5}{3} + \binom{4}{2} + \binom{3}{1}$$
that correspond to the combinations $c_3 c_2 c_1$ in Table 1 simply run through the sequence $0$, $1$, $2$, $\dots$, $19$. Theorem L gives us a nice way to understand the *combinatorial number system* of degree $t$, which represents every nonnegative integer $N$ uniquely in the form
$$N = \binom{n_t}{t} + \dots + \binom{n_2}{2} + \binom{n_1}{1}, \qquad n_t > \dots > n_2 > n_1 \ge 0. \tag{20}$$
[See Ernesto Pascal, *Giornale di Matematiche* **25** (1887), 45–49.]

**Binomial trees.** The family of trees $T_n$ defined by

![Eq. (21): Definition of binomial trees T_n](../../assets/vol4a/v4a_p360_eq_21_binomial_tree.png)

$$T_0 = \circ, \qquad T_n = \text{root with subtrees } T_0, T_1, \dots, T_{n-1} \text{ on branches } 0, 1, \dots, n-1 \quad \text{for } n > 0, \tag{21}$$
arises in several important contexts and sheds further light on combination generation. For example, $T_4$ is

![Eq. (22): Binomial tree T_4](../../assets/vol4a/v4a_p360_eq_22_binomial_tree_t4.png)

$$\tag{22}$$
and $T_5$, rendered more artistically, appears as the frontispiece to Volume 1 of this series of books.

Notice that $T_n$ is like $T_{n-1}$, except for an additional copy of $T_{n-1}$; therefore $T_n$ has $2^n$ nodes altogether. Furthermore, the number of nodes on level $t$ is the binomial coefficient $\binom{n}{t}$; this fact accounts for the name "binomial tree." Indeed, the sequence of labels encountered on the path from the root to each node on level $t$ defines a combination $c_t \dots c_1$, and all combinations occur in lexicographic order from left to right. Thus, Algorithms L and T can be regarded as procedures to traverse the nodes on level $t$ of the binomial tree $T_n$.

<!-- [Vol. 4A | Book Page 361 | PDF Page 378] -->
<a id="page-361"></a>

The infinite binomial tree $T_\infty$ is obtained by letting $n \to \infty$ in (21). The root of this tree has infinitely many branches, but every node except for the overall root at level $0$ is the root of a finite binomial subtree. All possible $t$-combinations appear in lexicographic order on level $t$ of $T_\infty$.

Let's get more familiar with binomial trees by considering all possible ways to pack a rucksack. More precisely, suppose we have $n$ items that take up respectively $w_{n-1}, \dots, w_1, w_0$ units of capacity, where
$$w_{n-1} \ge \dots \ge w_1 \ge w_0 \ge 0; \tag{23}$$
we want to generate all binary vectors $a_{n-1} \dots a_1 a_0$ such that
$$a \cdot w = a_{n-1} w_{n-1} + \dots + a_1 w_1 + a_0 w_0 \le N, \tag{24}$$
where $N$ is the total capacity of a rucksack. Equivalently, we want to find all subsets $C$ of $\{0, 1, \dots, n - 1\}$ such that $w(C) = \sum_{c \in C} w_c \le N$; such subsets will be called *feasible*. We will write a feasible subset as $c_1 \dots c_t$, where $c_1 > \dots > c_t \ge 0$, numbering the subscripts differently from the convention of (3) above because $t$ is variable in this problem.

Every feasible subset corresponds to a node of $T_n$, and our goal is to visit each feasible node. Clearly the parent of every feasible node is feasible, and so is the left sibling, if any; therefore a simple tree exploration procedure works well:

**Algorithm F** (*Filling a rucksack*). This algorithm generates all feasible ways $c_1 \dots c_t$ to fill a rucksack, given $w_{n-1}, \dots, w_1, w_0$, and $N$. We let $\delta_j = w_j - w_{j-1}$ for $1 \le j < n$.
- **F1.** [Initialize.] Set $t \leftarrow 0$, $c_0 \leftarrow n$, and $r \leftarrow N$.
- **F2.** [Visit.] Visit the combination $c_1 \dots c_t$, which uses $N - r$ units of capacity.
- **F3.** [Try to add $w_0$.] If $c_t > 0$ and $r \ge w_0$, set $t \leftarrow t + 1$, $c_t \leftarrow 0$, $r \leftarrow r - w_0$, and return to F2.
- **F4.** [Try to increase $c_t$.] Terminate if $t = 0$. Otherwise, if $c_{t-1} > c_t + 1$ and $r \ge \delta_{c_t+1}$, set $c_t \leftarrow c_t + 1$, $r \leftarrow r - \delta_{c_t}$, and return to F2.
- **F5.** [Remove $c_t$.] Set $r \leftarrow r + w_{c_t}$, $t \leftarrow t - 1$, and return to F4. $\blacksquare$

Notice that the algorithm implicitly visits nodes of $T_n$ in preorder, skipping over unfeasible subtrees. An element $c > 0$ is placed in the rucksack, if it fits, just after the procedure has explored all possibilities using element $c - 1$ in its place. The running time is proportional to the number of feasible combinations visited (see exercise 20).

Incidentally, the classical "knapsack problem" of operations research is different: It asks for a feasible subset $C$ such that $v(C) = \sum_{c \in C} v(c)$ is maximum, where each item $c$ has been assigned a value $v(c)$. Algorithm F is not a particularly good way to solve that problem, because it often considers cases that could be ruled out. For example, if $C$ and $C'$ are subsets of $\{1, \dots, n - 1\}$ with $w(C) \le w(C') \le N - w_0$ and $v(C) \ge v(C')$, Algorithm F will examine both $C \cup 0$ and $C' \cup 0$, but the latter subset will never improve the maximum. We will consider methods for the classical knapsack problem later; Algorithm F is intended only for situations when *all* of the feasible possibilities are potentially relevant.

<!-- [Vol. 4A | Book Page 362 | PDF Page 379] -->
<a id="page-362"></a>

**Gray codes for combinations.** Instead of merely generating all combinations, we often prefer to visit them in such a way that each one is obtained by making only a small change to its predecessor.

![Revolving door rooms illustration](../../assets/vol4a/v4a_p362_revolving_door.png)

For example, we can ask for what Nijenhuis and Wilf have called a "revolving door algorithm": Imagine two rooms that contain respectively $s$ and $t$ people, with a revolving door between them. Whenever a person goes into the opposite room, somebody else comes out. Can we devise a sequence of moves so that each $(s, t)$-combination occurs exactly once?

The answer is yes, and in fact a huge number of such patterns exist. For example, it turns out that if we examine all $n$-bit strings $a_{n-1} \dots a_1 a_0$ in the well-known order of Gray binary code (Section 7.2.1.1), but select only those that have exactly $s$ $0$s and $t$ $1$s, the resulting strings form a revolving-door code.

Here's the proof: Gray binary code is defined by the recurrence $\Gamma_n = 0\Gamma_{n-1}, 1\Gamma_{n-1}^R$ of 7.2.1.1–(5), so its $(s, t)$ subsequence satisfies the recurrence
$$\Gamma_{st} = 0\Gamma_{(s-1)t},\ 1\Gamma_{s(t-1)}^R \tag{25}$$
when $st > 0$. We also have $\Gamma_{s0} = 0^s$ and $\Gamma_{0t} = 1^t$. Therefore it is clear by induction that $\Gamma_{st}$ begins with $0^s 1^t$ and ends with $1 0^s 1^{t-1}$ when $st > 0$. The transition at the comma in (25) is from the last element of $0\Gamma_{(s-1)t}$ to the last element of $1\Gamma_{s(t-1)}$, namely from $0 1 0^{s-1} 1^{t-1} = 0 1 0^{s-1} 1 1^{t-2}$ to $1 1 0^s 1^{t-2} = 1 1 0^{s-1} 0 1^{t-2}$ when $t \ge 2$, and this satisfies the revolving-door constraint. The case $t = 1$ also checks out. For example, $\Gamma_{33}$ is given by the columns of
$$\begin{matrix}
000111 & 011010 & 110001 & 101010 \\
001101 & 011100 & 110010 & 101100 \\
001110 & 010101 & 110100 & 100101 \\
001011 & 010110 & 111000 & 100110 \\
011001 & 010011 & 101001 & 100011
\end{matrix} \tag{26}$$
and $\Gamma_{23}$ can be found in the first two columns of this array. One more turn of the door takes the last element into the first. [These properties of $\Gamma_{st}$ were discovered by J. E. Miller in her Ph.D. thesis (Columbia University, 1971), then independently by D. T. Tang and C. N. Liu, *IEEE Trans.* **C-22** (1973), 176–180. A loopless implementation was presented by J. R. Bitner, G. Ehrlich, and E. M. Reingold, *CACM* **19** (1976), 517–521.]

When we convert the bit strings $a_5 a_4 a_3 a_2 a_1 a_0$ in (26) to the corresponding index-list forms $c_3 c_2 c_1$, a striking pattern becomes evident:
$$\begin{matrix}
210 & 431 & 540 & 531 \\
320 & 432 & 541 & 532 \\
321 & 420 & 542 & 520 \\
310 & 421 & 543 & 521 \\
430 & 410 & 530 & 510
\end{matrix} \tag{27}$$
The first components $c_3$ occur in nondecreasing order; but for each fixed value of $c_3$, the values of $c_2$ occur in non*increasing* order. And for fixed $c_3 c_2$, the values of $c_1$ are again nondecreasing. The same is true in general: *All combinations*

<!-- [Vol. 4A | Book Page 363 | PDF Page 380] -->
<a id="page-363"></a>

*$c_t \dots c_2 c_1$ appear in lexicographic order of*
$$(c_t, -c_{t-1}, c_{t-2}, \dots, (-1)^{t-1} c_1) \tag{28}$$
*in the revolving-door Gray code $\Gamma_{st}$.* This property follows by induction, because (25) becomes
$$\Gamma_{st} = \Gamma_{(s-1)t},\ (s + t - 1)\Gamma_{s(t-1)}^R \tag{29}$$
for $st > 0$ when we use index-list notation instead of bitstring notation. Consequently the sequence can be generated efficiently by the following algorithm due to W. H. Payne [see *ACM Trans. Math. Software* **5** (1979), 163–172]:

**Algorithm R** (*Revolving-door combinations*). This algorithm generates all $t$-combinations $c_t \dots c_2 c_1$ of $\{0, 1, \dots, n - 1\}$ in lexicographic order of the alternating sequence (28), assuming that $n > t > 1$. Step R3 has two variants, depending on whether $t$ is even or odd.
- **R1.** [Initialize.] Set $c_j \leftarrow j - 1$ for $t \ge j \ge 1$, and $c_{t+1} \leftarrow n$.
- **R2.** [Visit.] Visit the combination $c_t \dots c_2 c_1$.
- **R3.** [Easy case?] If $t$ is odd: If $c_1 + 1 < c_2$, increase $c_1$ by $1$ and return to R2, otherwise set $j \leftarrow 2$ and go to R4. If $t$ is even: If $c_1 > 0$, decrease $c_1$ by $1$ and return to R2, otherwise set $j \leftarrow 2$ and go to R5.
- **R4.** [Try to decrease $c_j$.] (At this point $c_j = c_{j-1} + 1$.) If $c_j \ge j$, set $c_j \leftarrow c_{j-1}$, $c_{j-1} \leftarrow j - 2$, and return to R2. Otherwise increase $j$ by $1$.
- **R5.** [Try to increase $c_j$.] (At this point $c_{j-1} = j - 2$.) If $c_j + 1 < c_{j+1}$, set $c_{j-1} \leftarrow c_j$, $c_j \leftarrow c_j + 1$, and return to R2. Otherwise increase $j$ by $1$, and go to R4 if $j \le t$. $\blacksquare$

Exercises 21–25 explore further properties of this interesting sequence. One of them is a nice companion to Theorem L: *The combination $c_t c_{t-1} \dots c_2 c_1$ is visited by Algorithm R after exactly*
$$N = \binom{c_t+1}{t} - \binom{c_{t-1}+1}{t-1} + \dots + (-1)^t \binom{c_2+1}{2} - (-1)^t \binom{c_1+1}{1} - [t \text{ odd}] \tag{30}$$
*other combinations have been visited.* We may call this the representation of $N$ in the "alternating combinatorial number system" of degree $t$; one consequence, for example, is that every positive integer has a unique representation of the form $N = \binom{a}{3} - \binom{b}{2} + \binom{c}{1}$ with $a > b > c > 0$. Algorithm R tells us how to add $1$ to $N$ in this system.

Although the strings of (26) and (27) are not in lexicographic order, they are examples of a more general concept called *genlex order*, a name coined by Timothy Walsh. A sequence of strings $\alpha_1, \dots, \alpha_N$ is said to be in genlex order when all strings with a common prefix occur consecutively. For example, all $3$-combinations that begin with $53$ appear together in (27).

Genlex order means that the strings can be arranged in a trie structure, as in Fig. 31 of Section 6.3, but with the children of each node ordered arbitrarily. When a trie is traversed in any order such that each node is visited just before or just after its descendants, all nodes with a common prefix — that is, all nodes of

<!-- [Vol. 4A | Book Page 364 | PDF Page 381] -->
<a id="page-364"></a>

a subtrie — appear consecutively. This principle corresponds to recursive generation schemes, so it makes genlex order convenient. Many of the algorithms we've seen for generating $n$-tuples have therefore produced their results in some version of genlex order; similarly, the method of "plain changes" (Algorithm 7.2.1.2P) visits permutations in a genlex order of the corresponding inversion tables.

The revolving-door method of Algorithm R is a genlex routine that changes only one element of the combination at each step. But it isn't totally satisfactory, because it frequently must change two of the indices $c_j$ simultaneously, in order to preserve the condition $c_t > \dots > c_2 > c_1$. For example, Algorithm R changes $210$ into $320$, and (27) includes nine such "crossing" moves.

The source of this defect can be traced to our proof that (25) satisfies the revolving-door property: We observed that the string $0 1 0^{s-1} 1 1^{t-2}$ is followed by $1 1 0^{s-1} 0 1^{t-2}$ when $t \ge 2$. Hence the recursive construction $\Gamma_{st}$ involves transitions of the form $1 1 0^a 0 \leftrightarrow 0 1 0^a 1$, when a substring like $11000$ is changed to $01001$ or vice versa; the two $1$s cross each other.

A Gray path for combinations is said to be *homogeneous* if it changes only one of the indices $c_j$ at each step. A homogeneous scheme is characterized in bitstring form by having only transitions of the forms $1 0^a \leftrightarrow 0^a 1$ within strings, for $a \ge 1$, when we pass from one string to the next. With a homogeneous scheme we can, for example, play all $t$-note chords on an $n$-note keyboard by moving only one finger at a time.

![Hand playing a chord on a keyboard](../../assets/vol4a/v4a_p364_hand_chord.png)

A slight modification of (25) yields a genlex scheme for $(s, t)$-combinations that is pleasantly homogeneous. The basic idea is to construct a sequence that begins with $0^s 1^t$ and ends with $1^t 0^s$, and the following recursion suggests itself almost immediately: Let $K_{s0} = 0^s$, $K_{0t} = 1^t$, $K_{s(-1)} = \emptyset$, and
$$K_{st} = 0K_{(s-1)t},\ 10K_{(s-1)(t-1)}^R,\ 11K_{s(t-2)} \quad \text{for } st > 0. \tag{31}$$
At the commas of this sequence we have $0 1^t 0^{s-1}$ followed by $1 0 1^{t-1} 0^{s-1}$, and $1 0^s 1^{t-1}$ followed by $1 1 0^s 1^{t-2}$; both of these transitions are homogeneous, although the second one requires the $1$ to jump across $s$ $0$s. The combinations $K_{33}$ for $s = t = 3$ are
$$\begin{matrix}
000111 & 010101 & 101100 & 100011 \\
001011 & 010011 & 101001 & 110001 \\
001101 & 011001 & 101010 & 110010 \\
001110 & 011010 & 100110 & 110100 \\
010110 & 011100 & 100101 & 111000
\end{matrix} \tag{32}$$
in bitstring form, and the corresponding "finger patterns" are
$$\begin{matrix}
210 & 420 & 532 & 510 \\
310 & 410 & 530 & 540 \\
320 & 430 & 531 & 541 \\
321 & 431 & 521 & 542 \\
421 & 432 & 520 & 543.
\end{matrix} \tag{33}$$

<!-- [Vol. 4A | Book Page 365 | PDF Page 382] -->
<a id="page-365"></a>

When a homogeneous scheme for ordinary combinations $c_t \dots c_1$ is converted to the corresponding scheme (6) for combinations with repetitions $d_t \dots d_1$, it retains the property that only one of the indices $d_j$ changes at each step. And when it is converted to the corresponding schemes (9) or (11) for compositions $p_t \dots p_0$ or $q_t \dots q_0$, only two (adjacent) parts change when $c_j$ changes.

**Near-perfect schemes.** But we can do even better! All $(s, t)$-combinations can be generated by a sequence of strongly homogeneous transitions that are either $01 \leftrightarrow 10$ or $001 \leftrightarrow 100$. In other words, we can insist that each step causes a single index $c_j$ to change by at most $2$. Let's call such generation schemes *near-perfect*.

Imposing such strong conditions actually makes it fairly easy to discover near-perfect schemes, because comparatively few choices are available. Indeed, if we restrict ourselves to genlex methods that are near-perfect on $n$-bit strings, T. A. Jenkyns and D. McCarthy observed that all such methods can be easily characterized [*Ars Combinatoria* **40** (1995), 153–159]:

**Theorem N.** *If $st > 0$, there are exactly $2s$ near-perfect ways to list all $(s, t)$-combinations in a genlex order. In fact, when $1 \le a \le s$, there is exactly one such listing, $N_{sta}$, that begins with $1^t 0^s$ and ends with $0^a 1^t 0^{s-a}$; the other $s$ possibilities are the reverse lists, $N_{sta}^R$.*

*Proof.* The result certainly holds when $s = t = 1$; otherwise we use induction on $s + t$. The listing $N_{sta}$, if it exists, must have the form $1X_{s(t-1)}, 0Y_{(s-1)t}$ for some near-perfect genlex listings $X_{s(t-1)}$ and $Y_{(s-1)t}$. If $t = 1$, $X_{s(t-1)}$ is the single string $0^s$; hence $Y_{(s-1)t}$ must be $N_{(s-1)1(a-1)}$ if $a > 1$, and it must be $N_{(s-1)11}^R$ if $a = 1$. On the other hand if $t > 1$, the near-perfect condition implies that the last string of $X_{s(t-1)}$ cannot begin with $1$; hence $X_{s(t-1)} = N_{s(t-1)b}$ for some $b$. If $a > 1$, $Y_{(s-1)t}$ must be $N_{(s-1)t(a-1)}$, hence $b$ must be $1$; similarly, $b$ must be $1$ if $s = 1$. Otherwise we have $a = 1 < s$, and this forces $Y_{(s-1)t} = N_{(s-1)tc}^R$ for some $c$. The transition from $1 0^b 1^{t-1} 0^{s-b}$ to $0^{c+1} 1^t 0^{s-1-c}$ is near-perfect only if $c = 1$ and $b = 2$. $\blacksquare$

The proof of Theorem N yields the following recursive formulas when $st > 0$:
$$N_{sta} = \begin{cases}
1N_{s(t-1)1},\ 0N_{(s-1)t(a-1)}, & \text{if } 1 < a \le s; \\
1N_{s(t-1)2},\ 0N_{(s-1)t1}^R, & \text{if } 1 = a < s; \\
1N_{1(t-1)1},\ 01^t, & \text{if } 1 = a = s.
\end{cases} \tag{34}$$
Also, of course, $N_{s0a} = 0^s$.

Let us set $A_{st} = N_{st1}$ and $B_{st} = N_{st2}$. These near-perfect listings, discovered by Phillip J. Chase in 1976, have the net effect of shifting a leftmost block of $1$s to the right by one or two positions, respectively, and they satisfy the following mutual recursions:
$$A_{st} = 1B_{s(t-1)},\ 0A_{(s-1)t}^R; \qquad\qquad B_{st} = 1A_{s(t-1)},\ 0A_{(s-1)t}. \tag{35}$$
"To take one step forward, take two steps forward, then one step backward; to take two steps forward, take one step forward, then another." These equations

<!-- [Vol. 4A | Book Page 366 | PDF Page 383] -->
<a id="page-366"></a>

**Table 2**
CHASE'S SEQUENCES FOR $(3, 3)$-COMBINATIONS

$$\begin{array}{cccc}
\multicolumn{4}{c}{A_{33} = \widehat{C}_{33}^R} \\
\hline
543 & 531 & 321 & 420 \\
541 & 530 & 320 & 421 \\
540 & 510 & 310 & 431 \\
542 & 520 & 210 & 430 \\
532 & 521 & 410 & 432 \\
\hline
\end{array}
\qquad\qquad
\begin{array}{cccc}
\multicolumn{4}{c}{B_{33} = C_{33}} \\
\hline
543 & 520 & 432 & 410 \\
542 & 510 & 430 & 210 \\
540 & 530 & 431 & 310 \\
541 & 531 & 421 & 320 \\
521 & 532 & 420 & 321 \\
\hline
\end{array}$$

hold for all integer values of $s$ and $t$, if we define $A_{st}$ and $B_{st}$ to be $\emptyset$ when $s$ or $t$ is negative, except that $A_{00} = B_{00} = \epsilon$ (the empty string). Thus $A_{st}$ actually takes $\min(s, 1)$ forward steps, and $B_{st}$ actually takes $\min(s, 2)$. For example, Table 2 shows the relevant listings for $s = t = 3$, using an equivalent index-list form $c_3 c_2 c_1$ instead of the bit strings $a_5 a_4 a_3 a_2 a_1 a_0$.

Chase noticed that a computer implementation of these sequences becomes simpler if we define
$$C_{st} = \begin{cases}
A_{st}, & \text{if } s + t \text{ is odd}; \\
B_{st}, & \text{if } s + t \text{ is even};
\end{cases}
\qquad\qquad
\widehat{C}_{st} = \begin{cases}
A_{st}^R, & \text{if } s + t \text{ is even}; \\
B_{st}^R, & \text{if } s + t \text{ is odd}.
\end{cases} \tag{36}$$
[See *Congressus Numerantium* **69** (1989), 215–242.] Then we have
$$C_{st} = \begin{cases}
1C_{s(t-1)},\ 0\widehat{C}_{(s-1)t}, & \text{if } s + t \text{ is odd}; \\
1C_{s(t-1)},\ 0C_{(s-1)t}, & \text{if } s + t \text{ is even};
\end{cases} \tag{37}$$
$$\widehat{C}_{st} = \begin{cases}
0C_{(s-1)t},\ 1\widehat{C}_{s(t-1)}, & \text{if } s + t \text{ is even}; \\
0\widehat{C}_{(s-1)t},\ 1\widehat{C}_{s(t-1)}, & \text{if } s + t \text{ is odd}.
\end{cases} \tag{38}$$
When bit $a_j$ is ready to change, we can tell where we are in the recursion by testing whether $j$ is even or odd.

Indeed, the sequence $C_{st}$ can be generated by a surprisingly simple algorithm, based on general ideas that apply to *any* genlex scheme. Let us say that bit $a_j$ is *active* in a genlex algorithm if it is supposed to change before anything to its left is altered. (In other words, the node for an active bit in the corresponding trie is not the rightmost child of its parent.) Suppose we have an auxiliary table $w_n \dots w_1 w_0$, where $w_j = 1$ if and only if either $a_j$ is active or $j < r$, where $r$ is the least subscript such that $a_r \ne a_0$; we also let $w_n = 1$. Then the following method will find the successor of $a_{n-1} \dots a_1 a_0$:
$$\begin{aligned}
&\text{Set } j \leftarrow r.\text{ If } w_j = 0,\text{ set } w_j \leftarrow 1,\ j \leftarrow j + 1,\text{ and repeat until} \\
&w_j = 1.\text{ Terminate if } j = n;\text{ otherwise set } w_j \leftarrow 0.\text{ Change } a_j \\
&\text{to } 1 - a_j,\text{ and make any other changes to } a_{j-1} \dots a_0 \text{ and } r \text{ that} \\
&\text{apply to the particular genlex scheme being used.}
\end{aligned} \tag{39}$$
The beauty of this approach comes from the fact that the loop is guaranteed to be efficient: We can prove that the operation $j \leftarrow j + 1$ will be performed less than once per generation step, on the average (see exercise 36).

<!-- [Vol. 4A | Book Page 367 | PDF Page 384] -->
<a id="page-367"></a>

By analyzing the transitions that occur when bits change in (37) and (38), we can readily flesh out the remaining details:

**Algorithm C** (*Chase's sequence*). This algorithm visits all $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$, where $n = s + t$, in the near-perfect order of Chase's sequence $C_{st}$.
- **C1.** [Initialize.] Set $a_j \leftarrow 0$ for $0 \le j < s$, $a_j \leftarrow 1$ for $s \le j < n$, and $w_j \leftarrow 1$ for $0 \le j \le n$. If $s > 0$, set $r \leftarrow s$; otherwise set $r \leftarrow t$.
- **C2.** [Visit.] Visit the combination $a_{n-1} \dots a_1 a_0$.
- **C3.** [Find $j$ and branch.] Set $j \leftarrow r$. While $w_j = 0$, set $w_j \leftarrow 1$ and $j \leftarrow j + 1$. Terminate if $j = n$; otherwise set $w_j \leftarrow 0$ and make a four-way branch: Go to C4 if $j$ is odd and $a_j \ne 0$, to C5 if $j$ is even and $a_j \ne 0$, to C6 if $j$ is even and $a_j = 0$, to C7 if $j$ is odd and $a_j = 0$.
- **C4.** [Move right one.] Set $a_{j-1} \leftarrow 1$, $a_j \leftarrow 0$. If $r = j$ and $j > 1$, set $r \leftarrow j - 1$; otherwise if $r = j - 1$ set $r \leftarrow j$. Return to C2.
- **C5.** [Move right two.] If $a_{j-2} \ne 0$, go to C4. Otherwise set $a_{j-2} \leftarrow 1$, $a_j \leftarrow 0$. If $r = j$, set $r \leftarrow \max(j - 2, 1)$; otherwise if $r = j - 2$, set $r \leftarrow j - 1$. Return to C2.
- **C6.** [Move left one.] Set $a_j \leftarrow 1$, $a_{j-1} \leftarrow 0$. If $r = j$ and $j > 1$, set $r \leftarrow j - 1$; otherwise if $r = j - 1$ set $r \leftarrow j$. Return to C2.
- **C7.** [Move left two.] If $a_{j-1} \ne 0$, go to C6. Otherwise set $a_j \leftarrow 1$, $a_{j-2} \leftarrow 0$. If $r = j - 2$, set $r \leftarrow j$; otherwise if $r = j - 1$, set $r \leftarrow j - 2$. Return to C2. $\blacksquare$

**\*Analysis of Chase's sequence.** The magical properties of Algorithm C cry out for further exploration, and a closer look turns out to be quite instructive. Given a bit string $a_{n-1} \dots a_1 a_0$, let us define $a_n = 1$, $u_n = n \bmod 2$, and
$$u_j = (1 - u_{j+1})a_{j+1}, \quad v_j = (u_j + j) \bmod 2, \quad w_j = (v_j + a_j) \bmod 2, \tag{40}$$
for $n > j \ge 0$. For example, we might have $n = 26$ and
$$\begin{aligned}
a_{25} \dots a_1 a_0 &= 11001001000011111101101010, \\
u_{25} \dots u_1 u_0 &= 10100100100001010100100101, \\
v_{25} \dots v_1 v_0 &= 00001110001011111110001111, \\
w_{25} \dots w_1 w_0 &= 11000111001000000011100101.
\end{aligned} \tag{41}$$
With these definitions we can prove by induction that $v_j = 0$ if and only if bit $a_j$ is being "controlled" by $C$ rather than by $\widehat{C}$ in the recursions (37)–(38) that generate $a_{n-1} \dots a_1 a_0$, except when $a_j$ is part of the final run of $0$s or $1$s at the right end. Therefore $w_j$ agrees with the value computed by Algorithm C at the moment when $a_{n-1} \dots a_1 a_0$ is visited, for $r \le j < n$. These formulas can be used to determine exactly where a given combination appears in Chase's sequence (see exercise 39).

If we want to work with the index-list form $c_t \dots c_2 c_1$ instead of the bit strings $a_{n-1} \dots a_1 a_0$, it is convenient to change the notation slightly, writing

<!-- [Vol. 4A | Book Page 368 | PDF Page 385] -->
<a id="page-368"></a>

$C_t(n)$ for $C_{st}$ and $\widehat{C}_t(n)$ for $\widehat{C}_{st}$ when $s + t = n$. Then $C_0(n) = \widehat{C}_0(n) = \epsilon$, and the recursions for $t \ge 0$ take the form
$$C_{t+1}(n+1) = \begin{cases}
nC_t(n),\ \widehat{C}_{t+1}(n), & \text{if } n \text{ is even}; \\
nC_t(n),\ C_{t+1}(n), & \text{if } n \text{ is odd};
\end{cases} \tag{42}$$
$$\widehat{C}_{t+1}(n+1) = \begin{cases}
C_{t+1}(n),\ n\widehat{C}_t(n), & \text{if } n \text{ is odd}; \\
\widehat{C}_{t+1}(n),\ n\widehat{C}_t(n), & \text{if } n \text{ is even}.
\end{cases} \tag{43}$$
These new equations can be expanded to tell us, for example, that
$$\begin{aligned}
C_{t+1}(9) &= 8C_t(8),\ 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7); \\
C_{t+1}(8) &= 7C_t(7),\ 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5); \\
\widehat{C}_{t+1}(9) &= \phantom{8C_t(8),\ } 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7),\ 8\widehat{C}_t(8); \\
\widehat{C}_{t+1}(8) &= \phantom{8C_t(8),\ } 6C_t(6),\ 4C_t(4),\ \dots,\ 3\widehat{C}_t(3),\ 5\widehat{C}_t(5),\ 7\widehat{C}_t(7);
\end{aligned} \tag{44}$$
notice that the same pattern predominates in all four sequences. The meaning of "$\dots$" in the middle depends on the value of $t$: We simply omit all terms $nC_t(n)$ and $n\widehat{C}_t(n)$ where $n < t$.

Except for edge effects at the very beginning or end, all of the expansions in (44) are based on the infinite progression
$$\dots,\ 10,\ 8,\ 6,\ 4,\ 2,\ 0,\ 1,\ 3,\ 5,\ 7,\ 9,\ \dots, \tag{45}$$
which is a natural way to arrange the nonnegative integers into a doubly infinite sequence. If we omit all terms of (45) that are $< t$, given any integer $t \ge 0$, the remaining terms retain the property that adjacent elements differ by either $1$ or $2$. Richard Stanley has suggested the name *endo-order* for this sequence, because we can remember it by thinking "even numbers decreasing, odd $\dots$". (Notice that if we retain only the terms less than $N$ and complement with respect to $N$, endo-order becomes organ-pipe order; see exercise 6.1–18.)

We could program the recursions of (42) and (43) directly, but it is interesting to unwind them using (44), thus obtaining an iterative algorithm analogous to Algorithm C. The result needs only $O(t)$ memory locations, and it is especially efficient when $t$ is relatively small compared to $n$. Exercise 45 contains the details.

**\*Near-perfect multiset permutations.** Chase's sequences lead in a natural way to an algorithm that will generate permutations of any desired multiset $\{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$ in a near-perfect manner, meaning that
- i) every transition is either $a_{j+1} a_j \leftrightarrow a_j a_{j+1}$ or $a_{j+1} a_j a_{j-1} \leftrightarrow a_{j-1} a_j a_{j+1}$;
- ii) transitions of the second kind have $a_j = \min(a_{j-1}, a_{j+1})$.

Algorithm C tells us how to do this when $d = 1$, and we can extend it to larger values of $d$ by the following recursive construction [*CACM* **13** (1970), 368–369, 376]: Suppose
$$\alpha_0,\ \alpha_1,\ \dots,\ \alpha_{N-1}$$

<!-- [Vol. 4A | Book Page 369 | PDF Page 386] -->
<a id="page-369"></a>

is any near-perfect listing of the permutations of $\{s_1 \cdot 1, \dots, s_d \cdot d\}$. Then Algorithm C, with $s = s_0$ and $t = s_1 + \dots + s_d$, tells us how to generate a listing
$$\Lambda_j = \alpha_j 0^s,\ \dots,\ 0^a \alpha_j 0^{s-a} \tag{46}$$
in which all transitions are $0x \leftrightarrow x0$ or $00x \leftrightarrow x00$; the final entry has $a = 1$ or $2$ leading zeros, depending on $s$ and $t$. Therefore all transitions of the sequence
$$\Lambda_0,\ \Lambda_1^R,\ \Lambda_2,\ \dots,\ (\Lambda_{N-1} \text{ or } \Lambda_{N-1}^R) \tag{47}$$
are near-perfect; and this list clearly contains all the permutations.

For example, the permutations of $\{0, 0, 0, 1, 1, 2\}$ generated in this way are
$$\begin{matrix}
211000, & 210100, & 210001, & 210010, & 200110, & 200101, & 200011, & 201001, & 201010, & 201100, \\
021100, & 021001, & 021010, & 020110, & 020101, & 020011, & 000211, & 002011, & 002101, & 002110, \\
001120, & 001102, & 001012, & 000112, & 010012, & 010102, & 010120, & 011020, & 011002, & 011200, \\
101200, & 101020, & 101002, & 100012, & 100102, & 100120, & 110020, & 110002, & 110200, & 112000, \\
121000, & 120100, & 120001, & 120010, & 100210, & 100201, & 100021, & 102001, & 102010, & 102100, \\
012100, & 012001, & 012010, & 010210, & 010201, & 010021, & 000121, & 001021, & 001201, & 001210.
\end{matrix}$$

**\*Perfect schemes.** Why should we settle for a near-perfect generator like $C_{st}$, instead of insisting that all transitions have the simplest possible form $01 \leftrightarrow 10$?

One reason is that perfect schemes don't always exist. For example, we observed in 7.2.1.2–(2) that there is no way to generate all six permutations of $\{1, 1, 2, 2\}$ with adjacent interchanges; thus there is no perfect scheme for $(2, 2)$-combinations. In fact, our chances of achieving perfection are only about $1$ in $4$:

**Theorem P.** *The generation of all $(s, t)$-combinations $a_{s+t-1} \dots a_1 a_0$ by adjacent interchanges $01 \leftrightarrow 10$ is possible if and only if $s \le 1$ or $t \le 1$ or $st$ is odd.*

*Proof.* Consider all permutations of the multiset $\{s \cdot 0, t \cdot 1\}$. We learned in exercise 5.1.2–16 that the number $m_k$ of such permutations having $k$ inversions is the coefficient of $z^k$ in the $z$-nomial coefficient
$$\binom{s+t}{t}_z = \prod_{k=s+1}^{s+t} (1 + z + \dots + z^{k-1}) \bigg/ \prod_{k=1}^t (1 + z + \dots + z^{k-1}). \tag{48}$$
Every adjacent interchange changes the number of inversions by $\pm 1$, so a perfect generation scheme is possible only if approximately half of all the permutations have an odd number of inversions. More precisely, the value of $\binom{s+t}{t}_{-1} = m_0 - m_1 + m_2 - \dots$ must be $0$ or $\pm 1$. But exercise 49 shows that
$$\binom{s+t}{t}_{-1} = \binom{\lfloor (s+t)/2 \rfloor}{\lfloor t/2 \rfloor}[st \text{ is even}], \tag{49}$$
and this quantity exceeds $1$ unless $s \le 1$ or $t \le 1$ or $st$ is odd.

Conversely, perfect schemes are easy with $s \le 1$ or $t \le 1$, and they turn out to be possible also whenever $st$ is odd. The first nontrivial case occurs for $s = t = 3$, when there are four essentially different solutions; the most symmetrical of these is
$$\begin{gathered}
210\text{ --- }310\text{ --- }410\text{ --- }510\text{ --- }520\text{ --- }521\text{ --- }531\text{ --- }532\text{ --- }432\text{ --- }431\text{ --- } \\
\quad 421\text{ --- }321\text{ --- }320\text{ --- }420\text{ --- }430\text{ --- }530\text{ --- }540\text{ --- }541\text{ --- }542\text{ --- }543
\end{gathered} \tag{50}$$

<!-- [Vol. 4A | Book Page 370 | PDF Page 387] -->
<a id="page-370"></a>

(see exercise 51). Several authors have constructed Hamiltonian paths in the relevant graph for arbitrary odd numbers $s$ and $t$; for example, the method of Eades, Hickey, and Read [*JACM* **31** (1984), 19–29] makes an interesting exercise in programming with recursive coroutines. Unfortunately, however, none of the known constructions are sufficiently simple to describe in a short space, or to implement with reasonable efficiency. Perfect combination generators have therefore not yet proved to be of practical importance. $\blacksquare$

In summary, then, we have seen that the study of $(s, t)$-combinations leads to many fascinating patterns, some of which are of great practical importance and some of which are merely elegant and/or beautiful. Figure 46 illustrates the principal options that are available in the case $s = t = 5$, when $\binom{10}{5} = 252$ combinations arise. Lexicographic order (Algorithm L), the revolving-door Gray code (Algorithm R), the homogeneous scheme $K_{55}$ of (31), and Chase's near-perfect scheme (Algorithm C) are shown in parts (a), (b), (c), and (d) of the illustration. Part (e) shows the near-perfect scheme that is as close to perfection as possible while still being in genlex order of the $c$ array (see exercise 34), while part (f) is the perfect scheme of Eades, Hickey, and Read. Finally, Figs. 46(g) and 46(h) are listings that proceed by rotating $a_j a_{j-1} \dots a_0 \leftarrow a_{j-1} \dots a_0 a_j$ or by swapping $a_j \leftrightarrow a_0$, akin to Algorithms 7.2.1.2C and 7.2.1.2E (see exercises 55 and 56).

**\*Combinations of a multiset.** If multisets can have permutations, they can have combinations too. For example, consider the multiset $\{b, b, b, b, g, g, g, r, r, r, w, w\}$, representing a sack that contains four blue balls and three that are green, three red, two white. There are $37$ ways to choose five balls from this sack; in lexicographic order (but descending in each combination) they are
$$\begin{aligned}
&gbbbb,\ ggbbb,\ gggbb,\ rbbbb,\ rgbbb,\ rggbb,\ rgggb,\ rrbbb,\ rrgbb,\ rrggb, \\
&rrggg,\ rrrbb,\ rrrgb,\ rrrgg,\ wbbbb,\ wgbbb,\ wggbb,\ wgggb,\ wrbbb,\ wrgbb, \\
&wrggb,\ wrggg,\ wrrbb,\ wrrgb,\ wrrgg,\ wrrrb,\ wrrrg,\ wwbbb,\ wwgbb,\ wwggb, \\
&wwggg,\ wwrbb,\ wwrgb,\ wwrgg,\ wwrrb,\ wwrrg,\ wwrrr.
\end{aligned} \tag{51}$$
This fact might seem frivolous and/or esoteric, yet we will see in Theorem W below that the lexicographic generation of multiset combinations yields optimal solutions to significant combinatorial problems.

James Bernoulli observed in his *Ars Conjectandi* (1713), 119–123, that we can enumerate such combinations by looking at the coefficient of $z^5$ in the product $(1 + z + z^2)(1 + z + z^2 + z^3)^2(1 + z + z^2 + z^3 + z^4)$. Indeed, his observation is easy to understand, because we get all possible selections from the sack if we multiply out the polynomials
$$(1 + w + ww)(1 + r + rr + rrr)(1 + g + gg + ggg)(1 + b + bb + bbb + bbbb).$$

Multiset combinations are also equivalent to *bounded compositions*, namely to compositions in which the individual parts are bounded. For example, the $37$ multicombinations listed in (51) correspond to $37$ solutions of
$$5 = r_3 + r_2 + r_1 + r_0, \qquad 0 \le r_3 \le 2, \quad 0 \le r_2, r_1 \le 3, \quad 0 \le r_0 \le 4,$$
namely $5 = 0 + 0 + 1 + 4 = 0 + 0 + 2 + 3 = 0 + 0 + 3 + 2 = 0 + 1 + 0 + 4 = \dots = 2 + 3 + 0 + 0$.

<!-- [Vol. 4A | Book Page 371 | PDF Page 388] -->
<a id="page-371"></a>

![Fig. 46. Examples of (5,5)-combinations: a) lexicographic; b) revolving-door; c) homogeneous; d) near-perfect; e) nearer-perfect; f) perfect; g) suffix-rotated; h) right-swapped.](../../assets/vol4a/v4a_fig_46.png)

**Fig. 46.** Examples of $(5, 5)$-combinations:
- a) lexicographic;
- b) revolving-door;
- c) homogeneous;
- d) near-perfect;
- e) nearer-perfect;
- f) perfect;
- g) suffix-rotated;
- h) right-swapped.

<!-- [Vol. 4A | Book Page 372 | PDF Page 389] -->
<a id="page-372"></a>

Bounded compositions, in turn, are special cases of *contingency tables*, which are of great importance in statistics. And all of these combinatorial configurations can be generated with Gray-like codes as well as in lexicographic order. Exercises 60–63 explore some of the basic ideas involved.

**\*Shadows.** Sets of combinations appear frequently in mathematics. For example, a set of $2$-combinations (namely a set of pairs) is essentially a graph, and a set of $t$-combinations for general $t$ is called a uniform hypergraph. If the vertices of a convex polyhedron are perturbed slightly, so that no three are collinear, no four lie in a plane, and in general no $t + 1$ lie in a $(t - 1)$-dimensional hyperplane, the resulting $(t - 1)$-dimensional faces are "simplexes" whose vertices have great significance in computer applications. Researchers have learned that such sets of combinations have important properties related to lexicographic generation.

If $\alpha$ is any $t$-combination $c_t \dots c_2 c_1$, its *shadow* $\partial\alpha$ is the set of all its $(t - 1)$-element subsets $c_{t-1} \dots c_2 c_1$, $\dots$, $c_t \dots c_3 c_1$, $c_t \dots c_3 c_2$. For example, $\partial 5310 = \{310, 510, 530, 531\}$. We can also represent a $t$-combination as a bit string $a_{n-1} \dots a_1 a_0$, in which case $\partial\alpha$ is the set of all strings obtained by changing a $1$ to a $0$: $\partial 101011 = \{001011, 100011, 101001, 101010\}$. If $A$ is any set of $t$-combinations, we define its shadow
$$\partial A = \bigcup \{ \partial\alpha \mid \alpha \in A \} \tag{52}$$
to be the set of all $(t - 1)$-combinations in the shadows of its members. For example, $\partial\partial 5310 = \{10, 30, 31, 50, 51, 53\}$.

These definitions apply also to combinations with repetitions, namely to multicombinations: $\partial 5330 = \{330, 530, 533\}$ and $\partial\partial 5330 = \{30, 33, 50, 53\}$. In general, when $A$ is a set of $t$-element multisets, $\partial A$ is a set of $(t - 1)$-element multisets. Notice, however, that $\partial A$ never has repeated elements itself.

The *upper shadow* $\varrho\alpha$ with respect to a universe $U$ is defined similarly, but it goes from $t$-combinations to $(t + 1)$-combinations:
$$\begin{aligned}
\varrho\alpha &= \{ \beta \subseteq U \mid \alpha \in \partial\beta \}, & \quad &\text{for } \alpha \in U; \tag{53} \\
\varrho A &= \bigcup \{ \varrho\alpha \mid \alpha \in A \}, & \quad &\text{for } A \subseteq U. \tag{54}
\end{aligned}$$
If, for example, $U = \{0, 1, 2, 3, 4, 5, 6\}$, we have $\varrho 5310 = \{53210, 54310, 65310\}$; on the other hand, if $U = \{\infty \cdot 0, \infty \cdot 1, \dots, \infty \cdot 6\}$, we have $\varrho 5310 = \{53100, 53110, 53210, 53310, 54310, 55310, 65310\}$.

The following fundamental theorems, which have many applications in various branches of mathematics and computer science, tell us how small a set's shadows can be:

**Theorem K.** *If $A$ is a set of $N$ $t$-combinations contained in $U = \{0, 1, \dots, n - 1\}$, then*
$$|\partial A| \ge |\partial P_{Nt}| \qquad \text{and} \qquad |\varrho A| \ge |\varrho Q_{Nnt}|, \tag{55}$$
*where $P_{Nt}$ denotes the first $N$ combinations generated by Algorithm L, namely the $N$ lexicographically smallest combinations $c_t \dots c_2 c_1$ that satisfy (3), and $Q_{Nnt}$ denotes the $N$ lexicographically largest.* $\blacksquare$

<!-- [Vol. 4A | Book Page 373 | PDF Page 390] -->
<a id="page-373"></a>

**Theorem M.** *If $A$ is a set of $N$ $t$-multicombinations contained in the multiset $U = \{\infty \cdot 0, \infty \cdot 1, \dots, \infty \cdot s\}$, then*
$$|\partial A| \ge |\partial \widehat{P}_{Nt}| \qquad \text{and} \qquad |\varrho A| \ge |\varrho \widehat{Q}_{Nst}|, \tag{56}$$
*where $\widehat{P}_{Nt}$ denotes the $N$ lexicographically smallest multicombinations $d_t \dots d_2 d_1$ that satisfy (6), and $\widehat{Q}_{Nst}$ denotes the $N$ lexicographically largest.* $\blacksquare$

Both of these theorems are consequences of a stronger result that we shall prove later. Theorem K is generally called the Kruskal–Katona theorem, because it was discovered by J. B. Kruskal [*Math. Optimization Techniques*, edited by R. Bellman (1963), 251–278] and rediscovered by G. Katona [*Theory of Graphs*, Tihany 1966, edited by Erdős and Katona (Academic Press, 1968), 187–207]; M. P. Schutzenberger had previously stated it in a less-well-known publication, with incomplete proof [*RLE Quarterly Progress Report* **55** (1959), 117–118]. Theorem M goes back to F. S. Macaulay, many years earlier [*Proc. London Math. Soc.* (2) **26** (1927), 531–555].

Before proving (55) and (56), let's take a closer look at what those formulas mean. We know from Theorem L that the first $N$ of all $t$-combinations visited by Algorithm L are those that precede $n_t \dots n_2 n_1$, where
$$N = \binom{n_t}{t} + \dots + \binom{n_2}{2} + \binom{n_1}{1}, \qquad n_t > \dots > n_2 > n_1 \ge 0$$
is the degree-$t$ combinatorial representation of $N$. Sometimes this representation has fewer than $t$ nonzero terms, because $n_j$ can be equal to $j - 1$; let's suppress the zeros, and write
$$N = \binom{n_t}{t} + \binom{n_{t-1}}{t-1} + \dots + \binom{n_v}{v}, \qquad n_t > n_{t-1} > \dots > n_v \ge v \ge 1. \tag{57}$$
Now the first $\binom{n_t}{t}$ combinations $c_t \dots c_1$ are the $t$-combinations of $\{0, \dots, n_t - 1\}$; the next $\binom{n_{t-1}}{t-1}$ are those in which $c_t = n_t$ and $c_{t-1} \dots c_1$ is a $(t - 1)$-combination of $\{0, \dots, n_{t-1} - 1\}$; and so on. For example, if $t = 5$ and $N = \binom{9}{5} + \binom{7}{4} + \binom{4}{3}$, the first $N$ combinations are
$$P_{N5} = \{43210, \dots, 87654\} \cup \{93210, \dots, 96543\} \cup \{97210, \dots, 97321\}. \tag{58}$$
The shadow of this set $P_{N5}$ is, fortunately, easy to understand: It is
$$\partial P_{N5} = \{3210, \dots, 8765\} \cup \{9210, \dots, 9654\} \cup \{9710, \dots, 9732\}, \tag{59}$$
namely the first $\binom{9}{4} + \binom{7}{3} + \binom{4}{2}$ combinations in lexicographic order when $t = 4$.

In other words, if we define Kruskal's function $\kappa_t$ by the formula
$$\kappa_t N = \binom{n_t}{t-1} + \binom{n_{t-1}}{t-2} + \dots + \binom{n_v}{v-1} \tag{60}$$
when $N$ has the unique representation (57), with $\kappa_t 0 = 0$, we have
$$\partial P_{Nt} = P_{(\kappa_t N)(t-1)}. \tag{61}$$

<!-- [Vol. 4A | Book Page 374 | PDF Page 391] -->
<a id="page-374"></a>

Theorem K tells us, for example, that a graph with a million edges can contain at most
$$\binom{1414}{3} + \binom{1009}{2} = 470,700,300$$
triangles, that is, at most $470,700,300$ sets of vertices $\{u, v, w\}$ with $u\text{ --- }v\text{ --- }w\text{ --- }u$. The reason is that $1000000 = \binom{1414}{2} + \binom{1009}{1}$ by exercise 17, and the edges $P_{(1000000)2}$ do support $\binom{1414}{3} + \binom{1009}{2}$ triangles; but if there were more, the graph would necessarily have at least $\kappa_3 470700301 = \binom{1414}{2} + \binom{1009}{1} + \binom{1}{0} = 1000001$ edges in their shadow.

Kruskal defined the companion function
$$\lambda_t N = \binom{n_t}{t+1} + \binom{n_{t-1}}{t} + \dots + \binom{n_v}{v+1} \tag{62}$$
to deal with questions such as this. The $\kappa$ and $\lambda$ functions are related by an interesting law proved in exercise 72:
$$M + N = \binom{s+t}{t} \quad \text{implies} \quad \kappa_s M + \lambda_t N = \binom{s+t}{t+1}, \quad \text{if } st > 0. \tag{63}$$

Turning to Theorem M, the sizes of $\partial\widehat{P}_{Nt}$ and $\varrho\widehat{Q}_{Nst}$ turn out to be
$$|\partial\widehat{P}_{Nt}| = \mu_t N \qquad \text{and} \qquad |\varrho\widehat{Q}_{Nst}| = N + \kappa_s N \tag{64}$$
(see exercise 81), where the function $\mu_t$ satisfies
$$\mu_t N = \binom{n_t - 1}{t - 1} + \binom{n_{t-1} - 1}{t - 2} + \dots + \binom{n_v - 1}{v - 1} \tag{65}$$
when $N$ has the combinatorial representation (57).

Table 3 shows how these functions $\kappa_t N$, $\lambda_t N$, and $\mu_t N$ behave for small values of $t$ and $N$. When $t$ and $N$ are large, they can be well approximated in terms of a remarkable function $\tau(x)$ introduced by Teiji Takagi in 1903; see Fig. 47 and exercises 82–85.

Theorems K and M are corollaries of a much more general theorem of discrete geometry, discovered by Da-Lun Wang and Ping Wang [*SIAM J. Applied Math.* **33** (1977), 55–59], which we shall now proceed to investigate. Consider the *discrete $n$-dimensional torus* $T(m_1, \dots, m_n)$ whose elements are integer vectors $x = (x_1, \dots, x_n)$ with $0 \le x_1 < m_1$, $\dots$, $0 \le x_n < m_n$. We define the sum and difference of two such vectors $x$ and $y$ as in Eqs. 4.3.2–(2) and 4.3.2–(3):
$$\begin{aligned}
x + y &= \bigl((x_1 + y_1) \bmod m_1, \dots, (x_n + y_n) \bmod m_n\bigr), \tag{66} \\
x - y &= \bigl((x_1 - y_1) \bmod m_1, \dots, (x_n - y_n) \bmod m_n\bigr). \tag{67}
\end{aligned}$$
We also define the so-called *cross order* on such vectors by saying that $x \preceq y$ if and only if
$$\nu x < \nu y \quad \text{or} \quad (\nu x = \nu y \text{ and } x \ge y \text{ lexicographically}); \tag{68}$$
here, as usual, $\nu(x_1, \dots, x_n) = x_1 + \dots + x_n$. For example, when $m_1 = m_2 = 2$ and $m_3 = 3$, the $12$ vectors $x_1 x_2 x_3$ in increasing cross order are
$$000,\ 100,\ 010,\ 001,\ 110,\ 101,\ 011,\ 002,\ 111,\ 102,\ 012,\ 112, \tag{69}$$

<!-- [Vol. 4A | Book Page 375 | PDF Page 392] -->
<a id="page-375"></a>

**Table 3**
EXAMPLES OF THE KRUSKAL–MACAULAY FUNCTIONS $\kappa$, $\lambda$, AND $\mu$

| | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ |
| $\kappa_1 N =$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\kappa_2 N =$ | $0$ | $2$ | $3$ | $3$ | $4$ | $4$ | $4$ | $5$ | $5$ | $5$ | $5$ | $6$ | $6$ | $6$ | $6$ | $6$ | $7$ | $7$ | $7$ | $7$ | $7$ |
| $\kappa_3 N =$ | $0$ | $3$ | $5$ | $6$ | $6$ | $8$ | $9$ | $9$ | $10$ | $10$ | $10$ | $12$ | $13$ | $13$ | $14$ | $14$ | $14$ | $15$ | $15$ | $15$ | $15$ |
| $\kappa_4 N =$ | $0$ | $4$ | $7$ | $9$ | $10$ | $10$ | $13$ | $15$ | $16$ | $16$ | $18$ | $19$ | $19$ | $20$ | $20$ | $20$ | $23$ | $25$ | $26$ | $26$ | $28$ |
| $\kappa_5 N =$ | $0$ | $5$ | $9$ | $12$ | $14$ | $15$ | $15$ | $19$ | $22$ | $24$ | $25$ | $25$ | $28$ | $30$ | $31$ | $31$ | $33$ | $34$ | $34$ | $35$ | $35$ |
| $\lambda_1 N =$ | $0$ | $0$ | $1$ | $3$ | $6$ | $10$ | $15$ | $21$ | $28$ | $36$ | $45$ | $55$ | $66$ | $78$ | $91$ | $105$ | $120$ | $136$ | $153$ | $171$ | $190$ |
| $\lambda_2 N =$ | $0$ | $0$ | $0$ | $1$ | $1$ | $2$ | $4$ | $4$ | $5$ | $7$ | $10$ | $10$ | $11$ | $13$ | $16$ | $20$ | $20$ | $21$ | $23$ | $26$ | $30$ |
| $\lambda_3 N =$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $2$ | $2$ | $3$ | $5$ | $5$ | $5$ | $6$ | $6$ | $7$ | $9$ | $9$ | $10$ | $12$ | $15$ |
| $\lambda_4 N =$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $3$ | $3$ | $4$ | $6$ | $6$ | $6$ | $6$ | $7$ | $7$ |
| $\lambda_5 N =$ | $0$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $2$ | $3$ | $3$ | $3$ | $4$ | $4$ | $5$ |
| $\mu_1 N =$ | $0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\mu_2 N =$ | $0$ | $1$ | $2$ | $2$ | $3$ | $3$ | $3$ | $4$ | $4$ | $4$ | $4$ | $5$ | $5$ | $5$ | $5$ | $5$ | $6$ | $6$ | $6$ | $6$ | $6$ |
| $\mu_3 N =$ | $0$ | $1$ | $2$ | $3$ | $3$ | $4$ | $5$ | $5$ | $6$ | $6$ | $6$ | $7$ | $8$ | $8$ | $9$ | $9$ | $9$ | $10$ | $10$ | $10$ | $10$ |
| $\mu_4 N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $4$ | $5$ | $6$ | $7$ | $7$ | $8$ | $9$ | $9$ | $10$ | $10$ | $10$ | $11$ | $12$ | $13$ | $13$ | $14$ |
| $\mu_5 N =$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $5$ | $6$ | $7$ | $8$ | $9$ | $9$ | $10$ | $11$ | $12$ | $12$ | $13$ | $14$ | $14$ | $15$ | $15$ |

![Fig. 47. Approximating a Kruskal function with the Takagi function.](../../assets/vol4a/v4a_fig_47.png)

**Fig. 47.** Approximating a Kruskal function with the Takagi function. (The smooth curve in the left-hand graph is the lower bound $\underline{\kappa}_5 N - N$ of exercise 80.)

omitting parentheses and commas for convenience. The *complement* of a vector in $T(m_1, \dots, m_n)$ is
$$\overline{x} = (m_1 - 1 - x_1, \dots, m_n - 1 - x_n). \tag{70}$$
Notice that $x \preceq y$ holds if and only if $\overline{x} \succeq \overline{y}$. Therefore we have
$$\operatorname{rank}(x) + \operatorname{rank}(\overline{x}) = T - 1, \qquad \text{where } T = m_1 \dots m_n, \tag{71}$$
if $\operatorname{rank}(x)$ denotes the number of vectors that precede $x$ in cross order.

We will find it convenient to call the vectors "points" and to name the points $e_0, e_1, \dots, e_{T-1}$ in increasing cross order. Thus we have $e_7 = 002$ in (69), and $\overline{e}_r = e_{T-1-r}$ in general. Notice that
$$e_1 = 100 \dots 00, \quad e_2 = 010 \dots 00, \quad \dots, \quad e_n = 000 \dots 01; \tag{72}$$

<!-- [Vol. 4A | Book Page 376 | PDF Page 393] -->
<a id="page-376"></a>

these are the so-called *unit vectors*. The set
$$S_N = \{e_0, e_1, \dots, e_{N-1}\} \tag{73}$$
consisting of the smallest $N$ points is called a *standard set*, and in the special case $N = n + 1$ we write
$$E = \{e_0, e_1, \dots, e_n\} = \{000 \dots 00, 100 \dots 00, 010 \dots 00, \dots, 000 \dots 01\}. \tag{74}$$

Any set of points $X$ has a *spread* $X^+$, a *core* $X^\circ$, and a *dual* $X^\sim$, defined by the rules
$$\begin{aligned}
X^+ &= \{\, x \in S_T \mid x \in X \text{ or } x - e_1 \in X \text{ or } \dots \text{ or } x - e_n \in X \,\}; \tag{75} \\
X^\circ &= \{\, x \in S_T \mid x \in X \text{ and } x + e_1 \in X \text{ and } \dots \text{ and } x + e_n \in X \,\}; \tag{76} \\
X^\sim &= \{\, x \in S_T \mid \overline{x} \notin X \,\}. \tag{77}
\end{aligned}$$
We can also define the spread of $X$ algebraically, writing
$$X^+ = X + E, \tag{78}$$
where $X + Y$ denotes $\{\, x + y \mid x \in X \text{ and } y \in Y \,\}$. Clearly
$$X^+ \subseteq Y \qquad \text{if and only if} \qquad X \subseteq Y^\circ. \tag{79}$$
These notions can be illustrated in the two-dimensional case $m_1 = 4$, $m_2 = 6$, by the more-or-less random toroidal arrangement $X = \{00, 12, 13, 14, 15, 21, 22, 25\}$ for which we have, pictorially,

![Eq. (80): Toroidal arrangements X, X^\circ and X^+, X^\sim, X^{\sim\circ} and X^{\sim+}](../../assets/vol4a/v4a_p376_eq_80_grids.png)

$$\tag{80}$$
here $X$ in the first two diagrams consists of points marked $\bullet$ or $\circ$, $X^\circ$ comprises just the $\circ$s, and $X^+$ consists of $+$s plus $\bullet$s plus $\circ$s. Notice that if we rotate the diagram for $X^{\sim\circ}$ and $X^{\sim+}$ by $180^\circ$, we obtain the diagram for $X^\circ$ and $X^+$, but with $(\bullet, \circ, +, \text{ })$ respectively changed to $(+, \text{ }, \bullet, \circ)$; and in fact the identities
$$X^\circ = X^{\sim+\sim}, \qquad X^+ = X^{\sim\circ\sim} \tag{81}$$
hold in general (see exercise 86).

Now we are ready to state the theorem of Wang and Wang:

**Theorem W.** *Let $X$ be any set of $N$ points in the discrete torus $T(m_1, \dots, m_n)$, where $m_1 \le \dots \le m_n$. Then $|X^+| \ge |S_N^+|$ and $|X^\circ| \le |S_N^\circ|$.*

*Proof.* In other words, the standard sets $S_N$ have the smallest spread and largest core, among all $N$-point sets. We will prove this result by following a general approach first used by F. W. J. Whipple to prove Theorem M [*Proc. London Math. Soc.* (2) **28** (1928), 431–437]. The first step is to prove that the spread and the core of standard sets are standard:

<!-- [Vol. 4A | Book Page 377 | PDF Page 394] -->
<a id="page-377"></a>

**Lemma S.** *There are functions $\alpha$ and $\beta$ such that $S_N^+ = S_{\alpha N}$ and $S_N^\circ = S_{\beta N}$.*

*Proof.* We may assume that $N > 0$. Let $r$ be maximum with $e_r \in S_N^+$, and let $\alpha N = r + 1$; we must prove that $e_q \in S_N^+$ for $0 \le q < r$. Suppose $e_q = x = (x_1, \dots, x_n)$ and $e_r = y = (y_1, \dots, y_n)$, and let $k$ be the largest subscript with $x_k > 0$. Since $y \in S_N^+$, there is a subscript $j$ such that $y - e_j \in S_N$. It suffices to prove that $x - e_k \preceq y - e_j$, and exercise 88 does this.

The second part follows from (81), with $\beta N = T - \alpha(T - N)$, because $S_N^\sim = S_{T-N}$. $\blacksquare$

Theorem W is obviously true when $n = 1$, so we assume by induction that it has been proved in $n - 1$ dimensions. The next step is to *compress* the given set $X$ in the $k$th coordinate position, by partitioning it into disjoint sets
$$X_k(a) = \{\, x \in X \mid x_k = a \,\} \tag{82}$$
for $0 \le a < m_k$ and replacing each $X_k(a)$ by
$$X'_k(a) = \{\, (s_1, \dots, s_{k-1}, a, s_k, \dots, s_{n-1}) \mid (s_1, \dots, s_{n-1}) \in S_{|X_k(a)|} \,\}, \tag{83}$$
a set with the same number of elements. The sets $S$ used in (83) are standard in the $(n - 1)$-dimensional torus $T(m_1, \dots, m_{k-1}, m_{k+1}, \dots, m_n)$. Notice that we have $(x_1, \dots, x_{k-1}, a, x_{k+1}, \dots, x_n) \preceq (y_1, \dots, y_{k-1}, a, y_{k+1}, \dots, y_n)$ if and only if $(x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n) \preceq (y_1, \dots, y_{k-1}, y_{k+1}, \dots, y_n)$; therefore $X'_k(a) = X_k(a)$ if and only if the $(n - 1)$-dimensional points $(x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n)$ with $(x_1, \dots, x_{k-1}, a, x_{k+1}, \dots, x_n) \in X$ are as small as possible when projected onto the $(n - 1)$-dimensional torus. We let
$$C_k X = X'_k(0) \cup X'_k(1) \cup \dots \cup X'_k(m_k - 1) \tag{84}$$
be the compression of $X$ in position $k$. Exercise 90 proves the basic fact that compression does not increase the size of the spread:
$$|X^+| \ge |(C_k X)^+|, \qquad \text{for } 1 \le k \le n. \tag{85}$$
Furthermore, if compression changes $X$, it replaces some of the elements by other elements of lower rank. Therefore we need to prove Theorem W only for sets $X$ that are totally compressed, having $X = C_k X$ for all $k$.

Consider, for example, the case $n = 2$. A totally compressed set in two dimensions has all points moved to the left of their rows and the bottom of their columns, as in the eleven-point sets

![Totally compressed 11-point sets in two dimensions](../../assets/vol4a/v4a_p377_compressed_grids.png)

the rightmost of these is standard, and has the smallest spread. Exercise 91 completes the proof of Theorem W in two dimensions.

<!-- [Vol. 4A | Book Page 378 | PDF Page 395] -->
<a id="page-378"></a>

When $n > 2$, suppose $x = (x_1, \dots, x_n) \in X$ and $x_j > 0$. The condition $C_k X = X$ implies that, if $0 \le i < j$ and $i \ne k \ne j$, we have $x + e_i - e_j \in X$. Applying this fact for three values of $k$ tells us that $x + e_i - e_j \in X$ whenever $0 \le i < j$. Consequently
$$X_n(a) + E_n(0) \subseteq X_n(a - 1) + e_n \quad \text{for } 0 < a < m, \tag{86}$$
where $m = m_n$ and $E_n(0)$ is a clever abbreviation for the set $\{e_0, \dots, e_{n-1}\}$.

Let $X_n(a)$ have $N_a$ elements, so that $N = |X| = N_0 + N_1 + \dots + N_{m-1}$, and let $Y = X^+$. Then
$$Y_n(a) = \bigl(X_n\bigl((a - 1) \bmod m\bigr) + e_n\bigr) \cup \bigl(X_n(a) + E_n(0)\bigr)$$
is standard in $n - 1$ dimensions, and (86) tells us that
$$N_{m-1} \le \beta N_{m-2} \le N_{m-2} \le \dots \le N_1 \le \beta N_0 \le N_0 \le \alpha N_0,$$
where $\alpha$ and $\beta$ refer to coordinates $1$ through $n - 1$. Therefore
$$\begin{aligned}
|Y| &= |Y_n(0)| + |Y_n(1)| + |Y_n(2)| + \dots + |Y_n(m - 1)| \\
&= \alpha N_0 + N_0 + N_1 + \dots + N_{m-2} = \alpha N_0 + N - N_{m-1}.
\end{aligned}$$

The proof of Theorem W now has a beautiful conclusion. Let $Z = S_N$, and suppose $|Z_n(a)| = M_a$. We want to prove that $|X^+| \ge |Z^+|$, namely that
$$\alpha N_0 + N - N_{m-1} \ge \alpha M_0 + N - M_{m-1}, \tag{87}$$
because the arguments of the previous paragraph apply to $Z$ as well as to $X$. We will prove (87) by showing that $N_{m-1} \le M_{m-1}$ and $N_0 \ge M_0$.

Using the $(n - 1)$-dimensional $\alpha$ and $\beta$ functions, let us define
$$\begin{aligned}
N'_{m-1} &= N_{m-1},\ \ N'_{m-2} = \alpha N'_{m-1},\ \ \dots,\ \ N'_1 = \alpha N'_2,\ \ N'_0 = \alpha N'_1; \tag{88} \\
N''_0 &= N_0,\ \ N''_1 = \beta N''_0,\ \ N''_2 = \beta N''_1,\ \ \dots,\ \ N''_{m-1} = \beta N''_{m-2}. \tag{89}
\end{aligned}$$
Then we have $N'_a \le N_a \le N''_a$ for $0 \le a < m$, and it follows that
$$N' = N'_0 + N'_1 + \dots + N'_{m-1} \le N \le N'' = N''_0 + N''_1 + \dots + N''_{m-1}. \tag{90}$$
Exercise 92 proves that the standard set $Z' = S_{N'}$ has exactly $N'_a$ elements with $n$th coordinate equal to $a$, for each $a$; and by the duality between $\alpha$ and $\beta$, the standard set $Z'' = S_{N''}$ likewise has exactly $N''_a$ elements with $n$th coordinate $a$. Finally, therefore,
$$\begin{aligned}
M_{m-1} &= |Z_n(m - 1)| \ge |Z'_n(m - 1)| = N_{m-1}, \\
M_0 &= |Z_n(0)| \le |Z''_n(0)| = N_0,
\end{aligned}$$
because $Z' \subseteq Z \subseteq Z''$ by (90). By (81) we also have $|X^\circ| \le |Z^\circ|$. $\blacksquare$

Now we are ready to prove Theorems K and M, which are in fact special cases of a substantially more general theorem of Clements and Lindström that applies to arbitrary multisets [*J. Combinatorial Theory* **7** (1969), 230–238]:

<!-- [Vol. 4A | Book Page 379 | PDF Page 396] -->
<a id="page-379"></a>

**Corollary C.** *If $A$ is a set of $N$ $t$-multicombinations contained in the multiset $U = \{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$, where $s_0 \ge s_1 \ge \dots \ge s_d$, then*
$$|\partial A| \ge |\partial P_{Nt}| \qquad \text{and} \qquad |\varrho A| \ge |\varrho Q_{Nt}|, \tag{91}$$
*where $P_{Nt}$ denotes the $N$ lexicographically smallest multicombinations $d_t \dots d_2 d_1$ of $U$, and $Q_{Nt}$ denotes the $N$ lexicographically largest.*

*Proof.* Multicombinations of $U$ can be represented as points $x_1 \dots x_n$ of the torus $T(m_1, \dots, m_n)$, where $n = d + 1$ and $m_j = s_{n-j} + 1$; we let $x_j$ be the number of occurrences of $n - j$. This correspondence preserves lexicographic order. For example, if $U = \{0, 0, 0, 1, 1, 2, 3\}$, its $3$-multicombinations are
$$000,\ 100,\ 110,\ 200,\ 210,\ 211,\ 300,\ 310,\ 311,\ 320,\ 321, \tag{92}$$
in lexicographic order, and the corresponding points $x_1 x_2 x_3 x_4$ are
$$0003,\ 0012,\ 0021,\ 0102,\ 0111,\ 0120,\ 1002,\ 1011,\ 1020,\ 1101,\ 1110. \tag{93}$$

Let $T_w$ be the points of the torus that have weight $x_1 + \dots + x_n = w$. Then every allowable set $A$ of $t$-multicombinations is a subset of $T_t$. Furthermore — and this is the main point — the spread of $T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A$ is
$$\begin{aligned}
(T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A)^+ &= T_0^+ \cup T_1^+ \cup \dots \cup T_{t-1}^+ \cup A^+ \\
&= T_0 \cup T_1 \cup \dots \cup T_t \cup \varrho A.
\end{aligned} \tag{94}$$
Thus the upper shadow $\varrho A$ is simply $(T_0 \cup T_1 \cup \dots \cup T_{t-1} \cup A)^+ \cap T_{t+1}$, and Theorem W tells us in essence that $|A| = N$ implies $|\varrho A| \ge |\varrho(S_{M+N} \cap T_t)|$, where $M = |T_0 \cup \dots \cup T_{t-1}|$. Hence, by the definition of cross order, $S_{M+N} \cap T_t$ consists of the lexicographically largest $N$ $t$-multicombinations, namely $Q_{Nt}$.

The proof that $|\partial A| \ge |\partial P_{Nt}|$ now follows by complementation (see exercise 94). $\blacksquare$

## EXERCISES

- **1.** $[M23]$ Explain why Golomb's rule (8) makes all sets $\{c_1, \dots, c_t\} \subseteq \{0, \dots, n - 1\}$ correspond uniquely to multisets $\{e_1, \dots, e_t\} \subseteq \{\infty \cdot 0, \dots, \infty \cdot (n - t)\}$.
- **2.** $[16]$ What path in an $11 \times 13$ grid corresponds to the bit string (13)?
- **► 3.** $[21]$ (R. R. Fenichel, 1968.) Show that the compositions $q_t + \dots + q_1 + q_0$ of $s$ into $t + 1$ nonnegative parts can be generated in lexicographic order by a simple loopless algorithm.
- **4.** $[16]$ Show that every composition $q_t \dots q_0$ of $s$ into $t + 1$ nonnegative parts corresponds to a composition $r_s \dots r_0$ of $t$ into $s + 1$ nonnegative parts. What composition corresponds to $1\ 0\ 2\ 2\ 4\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 1\ 0$ under this correspondence?
- **► 5.** $[20]$ What is a good way to generate all of the integer solutions to the following systems of inequalities?
  - a) $n > x_t \ge x_{t-1} > x_{t-2} \ge x_{t-3} > \dots > x_1 \ge 0$, when $t$ is odd.
  - b) $n \gg x_t \gg x_{t-1} \gg \dots \gg x_2 \gg x_1 \gg 0$, where $a \gg b$ means $a \ge b + 2$.
- **6.** $[M22]$ How often is each step of Algorithm T performed?

<!-- [Vol. 4A | Book Page 380 | PDF Page 397] -->
<a id="page-380"></a>

- **7.** $[22]$ Design an algorithm that runs through the "dual" combinations $b_s \dots b_2 b_1$ in *decreasing* lexicographic order (see (5) and Table 1). Like Algorithm T, your algorithm should avoid redundant assignments and unnecessary searching.
- **8.** $[M23]$ Design an algorithm that generates all $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$ lexicographically in bitstring form. The total running time should be $O\bigl(\binom{n}{t}\bigr)$, assuming that $st > 0$.
- **9.** $[M26]$ When all $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$ are listed in lexicographic order, let $2A_{st}$ be the total number of bit changes between adjacent strings. For example, $A_{33} = 25$ because there are respectively
$$2 + 2 + 2 + 4 + 2 + 2 + 4 + 2 + 2 + 6 + 2 + 2 + 4 + 2 + 2 + 4 + 2 + 2 + 2 = 50$$
  bit changes between the $20$ strings in Table 1.
  - a) Show that $A_{st} = \min(s, t) + A_{(s-1)t} + A_{s(t-1)}$ when $st > 0$; $A_{st} = 0$ when $st = 0$.
  - b) Prove that $A_{st} < 2\binom{s+t}{t}$.
- **► 10.** $[21]$ The "World Series" of baseball is traditionally a competition in which the American League champion (A) plays the National League champion (N) until one of them has beaten the other four times. What is a good way to list all possible scenarios AAAA, AAANA, AAANNA, $\dots$, NNNN? What is a simple way to assign consecutive integers to those scenarios?
- **11.** $[19]$ Which of the scenarios in exercise 10 occurred most often during the 1900s? Which of them never occurred? [*Hint:* World Series scores are easily found on the Internet.]
- **12.** $[HM32]$ A set $V$ of $n$-bit vectors that is closed under addition modulo $2$ is called a *binary vector space*.
  - a) Prove that every such $V$ contains $2^t$ elements, for some integer $t$, and can be represented as the set $\{\, x_1 \alpha_1 \oplus \dots \oplus x_t \alpha_t \mid 0 \le x_1, \dots, x_t \le 1 \,\}$ where the vectors $\alpha_1, \dots, \alpha_t$ form a "canonical basis" with the following property: There is a $t$-combination $c_t \dots c_2 c_1$ of $\{0, 1, \dots, n - 1\}$ such that, if $\alpha_k$ is the binary vector $a_{k(n-1)} \dots a_{k1} a_{k0}$, we have
$$a_{k c_j} = [j = k] \quad \text{for } 1 \le j, k \le t; \qquad\qquad a_{kl} = 0 \quad \text{for } 0 \le l < c_k,\ 1 \le k \le t.$$
    For example, the canonical bases with $n = 9$, $t = 4$, and $c_4 c_3 c_2 c_1 = 7641$ have the general form
$$\begin{aligned}
\alpha_1 &= *\ 0\ 0\ *\ 0\ *\ *\ 1\ 0, \\
\alpha_2 &= *\ 0\ 0\ *\ 1\ 0\ 0\ 0\ 0, \\
\alpha_3 &= *\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0, \\
\alpha_4 &= *\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0;
\end{aligned}$$
    there are $2^8$ ways to replace the eight asterisks by $0$s and/or $1$s, and each of these defines a canonical basis. We call $t$ the dimension of $V$.
  - b) How many $t$-dimensional spaces are possible with $n$-bit vectors?
  - c) Design an algorithm to generate all canonical bases $(\alpha_1, \dots, \alpha_t)$ of dimension $t$. *Hint:* Let the associated combinations $c_t \dots c_1$ increase lexicographically as in Algorithm L.
  - d) What is the $1000000$th basis visited by your algorithm when $n = 9$ and $t = 4$?
- **13.** $[25]$ A one-dimensional *Ising configuration* of length $n$, weight $t$, and energy $r$, is a binary string $a_{n-1} \dots a_0$ such that $\sum_{j=0}^{n-1} a_j = t$ and $\sum_{j=1}^{n-1} b_j = r$, where $b_j =$

<!-- [Vol. 4A | Book Page 381 | PDF Page 398] -->
<a id="page-381"></a>

  $a_j \oplus a_{j-1}$. For example, $a_{12} \dots a_0 = 1100100100011$ has weight $6$ and energy $6$, since $b_{12} \dots b_1 = 010110110010$.

  Design an algorithm to generate all such configurations, given $n$, $t$, and $r$.
- **14.** $[26]$ When the binary strings $a_{n-1} \dots a_1 a_0$ of $(s, t)$-combinations are generated in lexicographic order, we sometimes need to change $2\min(s, t)$ bits to get from one combination to the next. For example, $011100$ is followed by $100011$ in Table 1. Therefore we apparently cannot hope to generate all combinations with a loopless algorithm unless we visit them in some other order.

  Show, however, that there actually is a way to compute the lexicographic successor of a given combination in $O(1)$ steps, if each combination is represented indirectly in a doubly linked list as follows: There are arrays $l[0], \dots, l[n]$ and $r[0], \dots, r[n]$ such that $l[r[j]] = j$ for $0 \le j \le n$. If $x_0 = l[0]$ and $x_j = l[x_{j-1}]$ for $0 < j < n$, then $a_j = [x_j > s]$ for $0 \le j < n$.
- **15.** $[M22]$ Use the fact that dual combinations $b_s \dots b_2 b_1$ occur in reverse lexicographic order to prove that the sum $\binom{b_s}{s} + \dots + \binom{b_2}{2} + \binom{b_1}{1}$ has a simple relation to the sum $\binom{c_t}{t} + \dots + \binom{c_2}{2} + \binom{c_1}{1}$.
- **16.** $[M21]$ What is the millionth combination generated by Algorithm L when $t$ is (a) $2$? (b) $3$? (c) $4$? (d) $5$? (e) $1000000$?
- **17.** $[HM25]$ Given $N$ and $t$, what is a good way to compute the combinatorial representation (20)?
- **► 18.** $[20]$ What binary tree do we get when the binomial tree $T_n$ is represented by "right child" and "left sibling" pointers as in exercise 2.3.2–5?
- **19.** $[21]$ Instead of labeling the branches of the binomial tree $T_4$ as shown in (22), we could label each node with the bit string of its corresponding combination:

![Exercise 19: Binomial tree T_4 labeled with bit strings](../../assets/vol4a/v4a_p381_ex_19_t4.png)

  If $T_\infty$ has been labeled in this way, suppressing leading zeros, preorder is the same as the ordinary increasing order of binary notation; so the millionth node turns out to be $11110100001000111111$. But what is the millionth node of $T_\infty$ in *postorder*?
- **20.** $[M20]$ Devise generating functions $g$ and $h$ such that Algorithm F finds exactly $[z^N]\,g(z)$ feasible combinations and sets $t \leftarrow t + 1$ exactly $[z^N]\,h(z)$ times.
- **21.** $[M22]$ (Joan E. Miller, 1971.) Prove the alternating combination law (30).
- **22.** $[M23]$ What is the millionth revolving-door combination visited by Algorithm R when $t$ is (a) $2$? (b) $3$? (c) $4$? (d) $5$? (e) $1000000$?
- **23.** $[M23]$ Suppose we augment Algorithm R by setting $j \leftarrow t + 1$ in step R1, and $j \leftarrow 1$ if R3 goes directly to R2. Find the probability distribution of $j$, and its average value. What does this imply about the running time of the algorithm?

<!-- [Vol. 4A | Book Page 382 | PDF Page 399] -->
<a id="page-382"></a>

- **► 24.** $[M25]$ (W. H. Payne, 1974.) Continuing the previous exercise, let $j_k$ be the value of $j$ on the $k$th visit by Algorithm R. Show that $|j_{k+1} - j_k| \le 2$, and explain how to make the algorithm loopless by exploiting this property.
- **25.** $[M35]$ Let $c_t \dots c_2 c_1$ and $c'_t \dots c'_2 c'_1$ be the $N$th and $N'$th combinations generated by the revolving-door method, Algorithm R. If the set $C = \{c_t, \dots, c_2, c_1\}$ has $m > 0$ elements not in $C' = \{c'_t, \dots, c'_2, c'_1\}$, prove that $|N - N'| > \sum_{k=1}^{m-1} \binom{2k}{k-1}$.
- **26.** $[26]$ Do elements of the *ternary* reflected Gray code have properties similar to the revolving-door Gray code $\Gamma_{st}$, if we extract only the $n$-tuples $a_{n-1} \dots a_1 a_0$ such that (a) $a_{n-1} + \dots + a_1 + a_0 = t$? (b) $\{a_{n-1}, \dots, a_1, a_0\} = \{r \cdot 0, s \cdot 1, t \cdot 2\}$?
- **► 27.** $[25]$ Show that there is a simple way to generate all combinations of *at most* $t$ elements of $\{0, 1, \dots, n - 1\}$, using only Gray-code-like transitions $0 \leftrightarrow 1$ and $01 \leftrightarrow 10$. (In other words, each step should either insert a new element, delete an element, or shift an element by $\pm 1$.) For example,
$$0000,\ 0001,\ 0011,\ 0010,\ 0110,\ 0101,\ 0100,\ 1100,\ 1010,\ 1001,\ 1000$$
  is one such sequence when $n = 4$ and $t = 2$. *Hint:* Think of Chinese rings.
- **28.** $[M21]$ True or false: A listing of $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$ in bitstring form is in genlex order if and only if the corresponding index-form listings $b_s \dots b_2 b_1$ (for the $0$s) and $c_t \dots c_2 c_1$ (for the $1$s) are both in genlex order.
- **► 29.** $[M28]$ (P. J. Chase.) Given a string on the symbols `+`, `-`, and `0`, say that an *R-block* is a substring of the form $\mathtt{-}^{k+1}$ that is preceded by `0` and not followed by `-`; an *L-block* is a substring of the form $\mathtt{+-}^k$ that is followed by `0`; in both cases $k \ge 0$. For example, the string `-`$\boxed{\mathtt{+}} \mathtt{00++--+}\boxed{\mathtt{+-}}\mathtt{000}\boxed{\mathtt{-}}$ has two L-blocks and one R-block, shown in gray. Notice that blocks cannot overlap.

  We form the *successor* of such a string as follows, whenever at least one block is present: Replace the rightmost $\mathtt{0-}^{k+1}$ by $\mathtt{-+}^k\mathtt{0}$, if the rightmost block is an R-block; otherwise replace the rightmost $\mathtt{+-}^k\mathtt{0}$ by $\mathtt{0+}^{k+1}$. Also negate the first sign, if any, that appears to the right of the block that has been changed. For example,
$$\mathtt{-}\boxed{\mathtt{+}}\mathtt{00++-} \to \mathtt{-0}\boxed{\mathtt{+}}\mathtt{0}\boxed{\mathtt{-}}\mathtt{+-} \to \mathtt{-0}\boxed{\mathtt{+-}}\mathtt{0}\boxed{\mathtt{--}} \to \mathtt{-0+--}\boxed{\mathtt{+}}\mathtt{0} \to \mathtt{-0}\boxed{\mathtt{+--}}\mathtt{0+} \to \mathtt{-00+++-},$$
  where the notation $\alpha \to \beta$ means that $\beta$ is the successor of $\alpha$.
  - a) What strings have no blocks (and therefore no successor)?
  - b) Can there be a cycle of strings with $\alpha_0 \to \alpha_1 \to \dots \to \alpha_{k-1} \to \alpha_0$?
  - c) Prove that if $\alpha \to \beta$ then $-\beta \to -\alpha$, where "$-$" means "negate all the signs." (Therefore every string has at most one predecessor.)
  - d) Show that if $\alpha_0 \to \alpha_1 \to \dots \to \alpha_k$ and $k > 0$, the strings $\alpha_0$ and $\alpha_k$ do not have all their `0`s in the same positions. (Therefore, if $\alpha_0$ has $s$ signs and $t$ zeros, $k$ must be less than $\binom{s+t}{t}$.)
  - e) Prove that every string $\alpha$ with $s$ signs and $t$ zeros belongs to exactly one chain $\alpha_0 \to \alpha_1 \to \dots \to \alpha_{\binom{s+t}{t}-1}$.
- **30.** $[M32]$ The previous exercise defines $2^s$ ways to generate all combinations of $s$ $0$s and $t$ $1$s, via the mapping $\mathtt{+} \mapsto 0$, $\mathtt{-} \mapsto 0$, and $\mathtt{0} \mapsto 1$. Show that each of these ways is a homogeneous genlex sequence, definable by an appropriate recurrence. Is Chase's sequence (37) a special case of this general construction?
- **31.** $[M23]$ How many genlex listings of $(s, t)$-combinations are possible in (a) bitstring form $a_{n-1} \dots a_1 a_0$? (b) index-list form $c_t \dots c_2 c_1$?

<!-- [Vol. 4A | Book Page 383 | PDF Page 400] -->
<a id="page-383"></a>

- **► 32.** $[M32]$ How many of the genlex listings of $(s, t)$-combination strings $a_{n-1} \dots a_1 a_0$ (a) have the revolving-door property? (b) are homogeneous?
- **33.** $[HM33]$ How many of the genlex listings in exercise 31(b) are near-perfect?
- **34.** $[M32]$ Continuing exercise 33, explain how to find such schemes that are as near as possible to perfection, in the sense that the number of "imperfect" transitions $c_j \leftarrow c_j \pm 2$ is minimized, when $s$ and $t$ are not too large.
- **35.** $[M26]$ How many steps of Chase's sequence $C_{st}$ use an imperfect transition?
- **► 36.** $[M21]$ Prove that method (39) performs the operation $j \leftarrow j + 1$ a total of exactly $\binom{s+t}{t} - 1$ times as it generates all $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$, given any genlex scheme for combinations in bitstring form.
- **► 37.** $[27]$ What algorithm results when the general genlex method (39) is used to produce $(s, t)$-combinations $a_{n-1} \dots a_1 a_0$ in (a) lexicographic order? (b) the revolving-door order of Algorithm R? (c) the homogeneous order of (31)?
- **38.** $[26]$ Design a genlex algorithm like Algorithm C for the *reverse* sequence $C_{st}^R$.
- **39.** $[M21]$ When $s = 12$ and $t = 14$, how many combinations precede the bit string $11001001000011111101101010$ in Chase's sequence $C_{st}$? (See (41).)
- **40.** $[M22]$ What is the millionth combination in Chase's sequence $C_{st}$, when $s = 12$ and $t = 14$?
- **41.** $[M27]$ Show that there is a permutation $c(0), c(1), c(2), \dots$ of the nonnegative integers such that the elements of Chase's sequence $C_{st}$ are obtained by complementing the least significant $s + t$ bits of the elements $c(k)$ for $0 \le k < 2^{s+t}$ that have weight $\nu(c(k)) = s$. (Thus the sequence $\overline{c}(0), \dots, \overline{c}(2^n - 1)$ contains, as subsequences, all of the $C_{st}$ for which $s + t = n$, just as Gray binary code $g(0), \dots, g(2^n - 1)$ contains all the revolving-door sequences $\Gamma_{st}$.) Explain how to compute the binary representation $c(k) = (\dots a_2 a_1 a_0)_2$ from the binary representation $k = (\dots b_2 b_1 b_0)_2$.
- **42.** $[HM34]$ Use generating functions of the form $\sum_{s,t} g_{st} w^s z^t$ to analyze each step of Algorithm C.
- **43.** $[20]$ Prove or disprove: If $s(x)$ and $p(x)$ denote respectively the successor and predecessor of $x$ in endo-order, then $s(x + 1) = p(x) + 1$.
- **► 44.** $[M21]$ Let $C_t(n) - 1$ denote the sequence obtained from $C_t(n)$ by striking out all combinations with $c_1 = 0$, then replacing $c_t \dots c_1$ by $(c_t - 1) \dots (c_1 - 1)$ in the combinations that remain. Show that $C_t(n) - 1$ is near-perfect.
- **45.** $[32]$ Exploit endo-order and the expansions sketched in (44) to generate the combinations $c_t \dots c_2 c_1$ of Chase's sequence $C_t(n)$ with a nonrecursive procedure.
- **► 46.** $[33]$ Construct a nonrecursive algorithm for the dual combinations $b_s \dots b_2 b_1$ of Chase's sequence $C_{st}$, namely for the positions of the zeros in $a_{n-1} \dots a_1 a_0$.
- **47.** $[26]$ Implement the near-perfect multiset permutation method of (46) and (47).
- **48.** $[M21]$ Suppose $\alpha_0, \alpha_1, \dots, \alpha_{N-1}$ is any listing of the permutations of the multiset $\{s_1 \cdot 1, \dots, s_d \cdot d\}$, where $\alpha_k$ differs from $\alpha_{k+1}$ by the interchange of two elements. Let $\beta_0, \dots, \beta_{M-1}$ be any revolving-door listing for $(s, t)$-combinations, where $s = s_0$, $t = s_1 + \dots + s_d$, and $M = \binom{s+t}{t}$. Then let $\Lambda_j$ be the list of $M$ elements obtained by starting with $\alpha_j \uparrow \beta_0$ and applying the revolving-door exchanges; here $\alpha \uparrow \beta$ denotes the string obtained by substituting the elements of $\alpha$ for the $1$s in $\beta$, preserving left-right order. For example, if $\beta_0, \dots, \beta_{M-1}$ is $0110, 0101, 1100, 1001, 0011, 1010$, and if $\alpha_j = 12$, then $\Lambda_j$ is $0120, 0102, 1200, 1002, 0012, 1020$. (The revolving-door listing need *not* be homogeneous.)

<!-- [Vol. 4A | Book Page 384 | PDF Page 401] -->
<a id="page-384"></a>

  Prove that the list (47) contains all permutations of $\{s_0 \cdot 0, s_1 \cdot 1, \dots, s_d \cdot d\}$, and that adjacent permutations differ from each other by the interchange of two elements.
- **49.** $[HM23]$ If $q$ is a primitive $m$th root of unity, such as $e^{2\pi i/m}$, show that
$$\binom{n}{k}_q = \binom{\lfloor n/m \rfloor}{\lfloor k/m \rfloor} \binom{n \bmod m}{k \bmod m}_q.$$
- **► 50.** $[HM25]$ Extend the formula of the previous exercise to *$q$-multinomial* coefficients
$$\binom{n_1 + \dots + n_t}{n_1, \dots, n_t}_q.$$
- **51.** $[25]$ Find all Hamiltonian paths in the graph whose vertices are permutations of $\{0, 0, 0, 1, 1, 1\}$ related by adjacent transposition. Which of those paths are equivalent under the operations of interchanging $0$s with $1$s and/or left-right reflection?
- **52.** $[M37]$ Generalizing Theorem P, find a necessary and sufficient condition that all permutations of the multiset $\{s_0 \cdot 0, \dots, s_d \cdot d\}$ can be generated by adjacent transpositions $a_j a_{j-1} \leftrightarrow a_{j-1} a_j$.
- **53.** $[M46]$ (D. H. Lehmer, 1965.) Suppose the $N$ permutations of $\{s_0 \cdot 0, \dots, s_d \cdot d\}$ cannot be generated by a perfect scheme, because $(N + x)/2$ of them have an even number of inversions, where $x \ge 2$. Is it possible to generate them all with a sequence of $N + x - 2$ adjacent interchanges $a_{\delta_k} \leftrightarrow a_{\delta_k - 1}$ for $1 \le k < N + x - 1$, where $x - 1$ cases are "spurs" with $\delta_k = \delta_{k-1}$ that take us back to the permutation we've just seen? For example, a suitable sequence $\delta_1 \dots \delta_{94}$ for the $90$ permutations of $\{0, 0, 1, 1, 2, 2\}$, where $x = \binom{2+2+2}{2, 2, 2}_{-1} = 6$, is $234535432523451\alpha 42\alpha^R 51\alpha 42\alpha^R 51\alpha 4$, where $\alpha = 45352542345355$, if we start with $a_5 a_4 a_3 a_2 a_1 a_0 = 221100$.
- **54.** $[M40]$ For what values of $s$ and $t$ can all $(s, t)$-combinations be generated if we allow end-around swaps $a_{n-1} \leftrightarrow a_0$ in addition to adjacent interchanges $a_j \leftrightarrow a_{j-1}$?
- **► 55.** $[33]$ (Frank Ruskey, 2004.) (a) Show that all $(s, t)$-combinations $a_{s+t-1} \dots a_1 a_0$ can be generated efficiently by doing successive rotations $a_j a_{j-1} \dots a_0 \leftarrow a_{j-1} \dots a_0 a_j$. (b) What `MMIX` instructions will take $(a_{s+t-1} \dots a_1 a_0)_2$ to its successor, when $s + t < 64$?
- **56.** $[M49]$ (Buck and Wiedemann, 1984.) Can all $(t, t)$-combinations $a_{2t-1} \dots a_1 a_0$ be generated by repeatedly swapping $a_0$ with some other element?
- **► 57.** $[22]$ (Frank Ruskey.) Can a piano player run through all possible $4$-note chords that span at most one octave, changing only one finger at a time? This is the problem of generating all combinations $c_t \dots c_1$ such that $n > c_t > \dots > c_1 \ge 0$ and $c_t - c_1 < m$, where $t = 4$ and (a) $m = 8$, $n = 52$ if we consider only the white notes of a piano keyboard; (b) $m = 13$, $n = 88$ if we consider also the black notes.
- **58.** $[20]$ Consider the piano player's problem of exercise 57 with the additional condition that the chords don't involve adjacent notes. (In other words, $c_{j+1} > c_j + 1$ for $t > j \ge 1$. Such chords tend to be more harmonious.)
- **59.** $[M25]$ Is there a *perfect* solution to the $4$-note piano player's problem, in which each step moves a finger to an *adjacent* key?
- **60.** $[23]$ Design an algorithm to generate all *bounded* compositions
$$t = r_s + \dots + r_1 + r_0, \qquad \text{where } 0 \le r_j \le m_j \text{ for } s \ge j \ge 0.$$
- **61.** $[32]$ Show that all bounded compositions can be generated by changing only two of the parts at each step.

<!-- [Vol. 4A | Book Page 385 | PDF Page 402] -->
<a id="page-385"></a>

- **► 62.** $[M27]$ A *contingency table* is an $m \times n$ matrix of nonnegative integers $(a_{ij})$ having given row sums $r_i = \sum_{j=1}^n a_{ij}$ and column sums $c_j = \sum_{i=1}^m a_{ij}$, where $r_1 + \dots + r_m = c_1 + \dots + c_n$.
  - a) Show that $2 \times n$ contingency tables are equivalent to bounded compositions.
  - b) What is the lexicographically largest contingency table for $(r_1, \dots, r_m; c_1, \dots, c_n)$, when matrix entries are read row-wise from left to right and top to bottom, namely in the order $(a_{11}, a_{12}, \dots, a_{1n}, a_{21}, a_{22}, \dots, a_{2n}, \dots, a_{m1}, a_{m2}, \dots, a_{mn})$?
  - c) What is the lexicographically largest contingency table for $(r_1, \dots, r_m; c_1, \dots, c_n)$, when matrix entries are read column-wise from top to bottom and left to right, namely in the order $(a_{11}, a_{21}, \dots, a_{m1}, a_{12}, a_{22}, \dots, a_{m2}, \dots, a_{1n}, a_{2n}, \dots, a_{mn})$?
  - d) What is the lexicographically smallest contingency table for $(r_1, \dots, r_m; c_1, \dots, c_n)$, in the row-wise and column-wise senses?
  - e) Explain how to generate all contingency tables for $(r_1, \dots, r_m; c_1, \dots, c_n)$ in lexicographic order.
- **63.** $[M41]$ Show that all contingency tables for $(r_1, \dots, r_m; c_1, \dots, c_n)$ can be generated by changing exactly four entries of the matrix at each step.
- **► 64.** $[M30]$ Construct a genlex Gray cycle for all of the $2^s \binom{s+t}{t}$ *subcubes* that have $s$ digits and $t$ asterisks, using only the transformations $*0 \leftrightarrow 0*$, $*1 \leftrightarrow 1*$, $0 \leftrightarrow 1$. For example, one such cycle when $s = t = 2$ is
$$\begin{aligned}
(&00**,\ 01**,\ 0*1*,\ 0**1,\ 0**0,\ 0*0*,\ *00*,\ *01*,\ *0*1,\ *0*0,\ **00,\ **01, \\
&\qquad\qquad **11,\ **10,\ *1*0,\ *1*1,\ *11*,\ *10*,\ 1*0*,\ 1**0,\ 1**1,\ 1*1*,\ 11**,\ 10**).
\end{aligned}$$
- **65.** $[M40]$ Enumerate the total number of genlex Gray paths on subcubes that use only the transformations allowed in exercise 64. How many of those paths are cycles?
- **► 66.** $[22]$ Given $n \ge t \ge 0$, show that there is a Gray path through all of the canonical bases $(\alpha_1, \dots, \alpha_t)$ of exercise 12, changing just one bit at each step. For example, one such path when $n = 3$ and $t = 2$ is
$$\begin{matrix} 001 \\ 010 \end{matrix}, \quad \begin{matrix} 101 \\ 010 \end{matrix}, \quad \begin{matrix} 101 \\ 110 \end{matrix}, \quad \begin{matrix} 001 \\ 110 \end{matrix}, \quad \begin{matrix} 001 \\ 100 \end{matrix}, \quad \begin{matrix} 011 \\ 100 \end{matrix}, \quad \begin{matrix} 010 \\ 100 \end{matrix}.$$
- **67.** $[46]$ Consider the Ising configurations of exercise 13 for which $a_0 = 0$. Given $n$, $t$, and $r$, is there a Gray cycle for these configurations in which all transitions have the forms $0^k 1 \leftrightarrow 1 0^k$ or $0 1^k \leftrightarrow 1^k 0$? For example, in the case $n = 9$, $t = 5$, $r = 6$, there is a unique cycle
$$(010101110,\ 010110110,\ 011010110,\ 011011010,\ 011101010,\ 010111010).$$
- **68.** $[M01]$ If $\alpha$ is a $t$-combination, what is (a) $\partial^t \alpha$? (b) $\partial^{t+1} \alpha$?
- **► 69.** $[M22]$ How large is the smallest set $A$ of $t$-combinations for which $|\partial A| < |A|$?
- **70.** $[M25]$ What is the maximum value of $\kappa_t N - N$, for $N \ge 0$?
- **71.** $[M20]$ How many $t$-cliques can a million-edge graph have?
- **► 72.** $[M22]$ Show that if $N$ has the degree-$t$ combinatorial representation (57), there is an easy way to find the degree-$s$ combinatorial representation of the complementary number $M = \binom{s+t}{t} - N$, whenever $N < \binom{s+t}{t}$. Derive (63) as a consequence.
- **73.** $[M23]$ (A. J. W. Hilton, 1976.) Let $A$ be a set of $s$-combinations and $B$ a set of $t$-combinations, both contained in $U = \{0, \dots, n - 1\}$ where $n \ge s + t$. Show that if $A$ and $B$ are *cross-intersecting*, in the sense that $\alpha \cap \beta \ne \emptyset$ for all $\alpha \in A$ and $\beta \in B$, then so are the sets $Q_{Mns}$ and $Q_{Nnt}$ defined in Theorem K, where $M = |A|$ and $N = |B|$.

<!-- [Vol. 4A | Book Page 386 | PDF Page 403] -->
<a id="page-386"></a>

- **74.** $[M21]$ What are $|\varrho P_{Nt}|$ and $|\varrho Q_{Nnt}|$ in Theorem K?
- **75.** $[M20]$ The right-hand side of (60) is not always the degree-$(t - 1)$ combinatorial representation of $\kappa_t N$, because $v - 1$ might be zero. Show, however, that a positive integer $N$ has at most two representations if we allow $v = 0$ in (57), and both of them yield the same value $\kappa_t N$ according to (60). Therefore
$$\kappa_k \kappa_{k+1} \dots \kappa_t N = \binom{n_t}{k-1} + \binom{n_{t-1}}{k-2} + \dots + \binom{n_v}{k - 1 + v - t} \qquad \text{for } 1 \le k \le t.$$
- **76.** $[M20]$ Find a simple formula for $\kappa_t(N + 1) - \kappa_t N$.
- **► 77.** $[M26]$ Prove the following properties of the $\kappa$ functions by manipulating binomial coefficients, without assuming Theorem K:
  - a) $\kappa_t(M + N) \le \kappa_t M + \kappa_t N$.
  - b) $\kappa_t(M + N) \le \max(\kappa_t M, N) + \kappa_{t-1} N$.
  *Hint:* $\binom{m_t}{t} + \dots + \binom{m_1}{1} + \binom{n_t}{t} + \dots + \binom{n_1}{1}$ is equal to $\binom{m_t \vee n_t}{t} + \dots + \binom{m_1 \vee n_1}{1} + \binom{m_t \wedge n_t}{t} + \dots + \binom{m_1 \wedge n_1}{1}$, where $\vee$ and $\wedge$ denote max and min.
- **78.** $[M22]$ Show that Theorem K follows easily from inequality (b) in the previous exercise. Conversely, both inequalities are simple consequences of Theorem K. *Hint:* Any set $A$ of $t$-combinations can be written $A = A_1 + A_0 0$, where $A_1 = \{\, \alpha \in A \mid 0 \notin \alpha \,\}$.
- **79.** $[M23]$ Prove that if $t \ge 2$, we have $M \ge \mu_t N$ if and only if $M + \lambda_{t-1} M \ge N$.
- **80.** $[HM26]$ (L. Lovász, 1979.) The function $\binom{x}{t}$ increases monotonically from $0$ to $\infty$ as $x$ increases from $t - 1$ to $\infty$; hence we can define
$$\underline{\kappa}_t N = \binom{x}{t-1}, \qquad \text{if } N = \binom{x}{t} \text{ and } x \ge t - 1.$$
  Prove that $\kappa_t N \ge \underline{\kappa}_t N$ for all integers $t \ge 1$ and $N \ge 0$. *Hint:* Equality holds when $x$ is an integer.
- **► 81.** $[M27]$ Show that the minimum shadow sizes in Theorem M are given by (64).
- **82.** $[HM31]$ The Takagi function of Fig. 47 is defined for $0 \le x \le 1$ by the formula
$$\tau(x) = \sum_{k=1}^\infty \int_0^x r_k(t)\,dt,$$
  where $r_k(t) = (-1)^{\lfloor 2^k t \rfloor}$ is the Rademacher function of Eq. 7.2.1.1–(16).
  - a) Prove that $\tau(x)$ is continuous in the interval $[0 \mathinner{\ldotp\ldotp} 1]$, but its derivative does not exist at any point.
  - b) Show that $\tau(x)$ is the only continuous function that satisfies
$$\tau(\tfrac{1}{2}x) = \tau(1 - \tfrac{1}{2}x) = \tfrac{1}{2}x + \tfrac{1}{2}\tau(x) \qquad \text{for } 0 \le x \le 1.$$
  - c) What is the asymptotic value of $\tau(\epsilon)$ when $\epsilon$ is small?
  - d) Prove that $\tau(x)$ is rational when $x$ is rational.
  - e) Find all roots of the equation $\tau(x) = 1/2$.
  - f) Find all roots of the equation $\tau(x) = \max_{0 \le x \le 1} \tau(x)$.
- **83.** $[HM46]$ Determine the set $R$ of all rational numbers $r$ such that the equation $\tau(x) = r$ has uncountably many solutions. If $\tau(x)$ is rational and $x$ is irrational, is it true that $\tau(x) \in R$? (*Warning:* This problem can be addictive.)
- **84.** $[HM27]$ If $T = \binom{2t-1}{t}$, prove the asymptotic formula
$$\kappa_t N - N = \frac{T}{t} \left( \tau\!\left(\frac{N}{T}\right) + O\!\left(\frac{(\log t)^3}{t}\right) \right) \qquad \text{for } 0 \le N \le T.$$

<!-- [Vol. 4A | Book Page 387 | PDF Page 404] -->
<a id="page-387"></a>

- **85.** $[HM21]$ Relate the functions $\lambda_t N$ and $\mu_t N$ to the Takagi function $\tau(x)$.
- **86.** $[M20]$ Prove the law of spread/core duality, $X^{\sim+} = X^{\circ\sim}$.
- **87.** $[M21]$ True or false: (a) $X \subseteq Y^\circ$ if and only if $Y^\sim \subseteq X^{\sim\circ}$; (b) $X^{\circ+\circ} = X^\circ$; (c) $\alpha M \le N$ if and only if $M \le \beta N$.
- **88.** $[M20]$ Explain why cross order is useful, by completing the proof of Lemma S.
- **89.** $[16]$ Compute the $\alpha$ and $\beta$ functions for the $2 \times 2 \times 3$ torus (69).
- **90.** $[M22]$ Prove the basic compression lemma, (85).
- **91.** $[M24]$ Prove Theorem W for two-dimensional toruses $T(l, m)$, $l \le m$.
- **92.** $[M28]$ Let $x = x_1 \dots x_{n-1}$ be the $N$th element of the torus $T(m_1, \dots, m_{n-1})$, and let $S$ be the set of all elements of $T(m_1, \dots, m_{n-1}, m)$ that are $\preceq x_1 \dots x_{n-1}(m - 1)$ in cross order. If $N_a$ elements of $S$ have final component $a$, for $0 \le a < m$, prove that $N_{m-1} = N$ and $N_{a-1} = \alpha N_a$ for $1 \le a < m$, where $\alpha$ is the spread function for standard sets in $T(m_1, \dots, m_{n-1})$.
- **93.** $[M25]$ (a) Find an $N$ for which the conclusion of Theorem W is false when the parameters $m_1, m_2, \dots, m_n$ have not been sorted into nondecreasing order. (b) Where does the proof of that theorem use the hypothesis that $m_1 \le m_2 \le \dots \le m_n$?
- **94.** $[M20]$ Show that the $\partial$ half of Corollary C follows from the $\varrho$ half. *Hint:* The complements of the multicombinations (92) with respect to $U$ are $3211, 3210, 3200, 3110, 3100, 3000, 2110, 2100, 2000, 1100, 1000$.
- **95.** $[17]$ Explain why Theorems K and M follow from Corollary C.
- **► 96.** $[M22]$ If $S$ is an infinite sequence $(s_0, s_1, s_2, \dots)$ of positive integers, let
$$\binom{S(n)}{k} = [z^k] \prod_{j=0}^{n-1} (1 + z + \dots + z^{s_j});$$
  thus $\binom{S(n)}{k}$ is the ordinary binomial coefficient $\binom{n}{k}$ if $s_0 = s_1 = s_2 = \dots = 1$.

  Generalizing the combinatorial number system, show that every nonnegative integer $N$ has a unique representation
$$N = \binom{S(n_t)}{t} + \binom{S(n_{t-1})}{t-1} + \dots + \binom{S(n_1)}{1}$$
  where $n_t \ge n_{t-1} \ge \dots \ge n_1 \ge 0$ and $\{n_t, n_{t-1}, \dots, n_1\} \subseteq \{s_0 \cdot 0, s_1 \cdot 1, s_2 \cdot 2, \dots\}$. Use this representation to give a simple formula for the numbers $|\partial P_{Nt}|$ in Corollary C.
- **► 97.** $[M26]$ The text remarked that the vertices of a convex polyhedron can be perturbed slightly so that all of its faces are simplexes. In general, any set of combinations that contains the shadows of all its elements is called a *simplicial complex*; thus $C$ is a simplicial complex if and only if $\alpha \subseteq \beta$ and $\beta \in C$ implies that $\alpha \in C$, if and only if $C$ is an order ideal with respect to set inclusion.

  The *size vector* of a simplicial complex $C$ on $n$ vertices is $(N_0, N_1, \dots, N_n)$ when $C$ contains exactly $N_t$ combinations of size $t$.
  - a) What are the size vectors of the five regular solids (the tetrahedron, cube, octahedron, dodecahedron, and icosahedron), when their vertices are slightly tweaked?
  - b) Construct a simplicial complex with size vector $(1, 4, 5, 2, 0)$.
  - c) Find a necessary and sufficient condition that a given size vector $(N_0, N_1, \dots, N_n)$ is feasible.
  - d) Prove that $(N_0, \dots, N_n)$ is feasible if and only its "dual" vector $(\overline{N}_0, \dots, \overline{N}_n)$ is feasible, where we define $\overline{N}_t = \binom{n}{t} - N_{n-t}$.

<!-- [Vol. 4A | Book Page 388 | PDF Page 405] -->
<a id="page-388"></a>

  - e) List all feasible size vectors $(N_0, N_1, N_2, N_3, N_4)$ and their duals. Which of them are self-dual?
- **98.** $[30]$ Continuing exercise 97, find an efficient way to count the feasible size vectors $(N_0, N_1, \dots, N_n)$ when $n \le 100$.
- **99.** $[M25]$ A *clutter* is a set $C$ of combinations that are incomparable, in the sense that $\alpha \subseteq \beta$ and $\alpha, \beta \in C$ implies $\alpha = \beta$. The size vector of a clutter is defined as in exercise 97.
  - a) Find a necessary and sufficient condition that $(M_0, M_1, \dots, M_n)$ is the size vector of a clutter.
  - b) List all such size vectors in the case $n = 4$.
- **► 100.** $[M30]$ (Clements and Lindström.) Let $A$ be a "simplicial multicomplex," a set of submultisets of the multiset $U$ in Corollary C with the property that $\partial A \subseteq A$. How large can the total weight $\nu A = \sum \{\, |\alpha| \mid \alpha \in A \,\}$ be when $|A| = N$?
- **101.** $[M25]$ If $f(x_1, \dots, x_n)$ is a Boolean formula, let $F(p)$ be the probability that $f(x_1, \dots, x_n) = 1$ when each variable $x_j$ independently is $1$ with probability $p$.
  - a) Calculate $G(p)$ and $H(p)$ for the Boolean formulas $g(w, x, y, z) = wxz \vee wyz \vee xy\bar{z}$, $h(w, x, y, z) = \bar{w}yz \vee xyz$.
  - b) Show that there is a *monotone* Boolean function $f(w, x, y, z)$ such that $F(p) = G(p)$, but there is no such function with $F(p) = H(p)$. Explain how to test this condition in general.
- **102.** $[HM35]$ (F. S. Macaulay, 1927.) A *polynomial ideal* $I$ in the variables $\{x_1, \dots, x_s\}$ is a set of polynomials closed under the operations of addition, multiplication by a constant, and multiplication by any of the variables. It is called *homogeneous* if it consists of all linear combinations of a set of homogeneous polynomials, namely of polynomials like $xy + z^2$ whose terms all have the same degree. Let $N_t$ be the maximum number of linearly independent elements of degree $t$ in $I$. For example, if $s = 2$, the set of all $\alpha(x_0, x_1, x_2)(x_0 x_1^2 - 2x_1 x_2^2) + \beta(x_0, x_1, x_2) x_0 x_1 x_2^2$, where $\alpha$ and $\beta$ run through all possible polynomials in $\{x_0, x_1, x_2\}$, is a homogeneous polynomial ideal with $N_0 = N_1 = N_2 = 0$, $N_3 = 1$, $N_4 = 4$, $N_5 = 9$, $N_6 = 15$, $\dots$.
  - a) Prove that for any such ideal $I$ there is another ideal $I'$ in which all homogeneous polynomials of degree $t$ are linear combinations of $N_t$ independent *monomials*. (A monomial is a product of variables, like $x_1^3 x_2 x_5^4$.)
  - b) Use Theorem M and (64) to prove that $N_{t+1} \ge N_t + \kappa_s N_t$ for all $t \ge 0$.
  - c) Show that $N_{t+1} > N_t + \kappa_s N_t$ occurs for only finitely many $t$. (This statement is equivalent to "Hilbert's basis theorem," proved by David Hilbert in *Göttinger Nachrichten* (1888), 450–457; *Math. Annalen* **36** (1890), 473–534.)
- **► 103.** $[M38]$ The shadow of a subcube $a_1 \dots a_n$, where each $a_j$ is either $0$ or $1$ or $*$, is obtained by replacing some $*$ by $0$ or $1$. For example,
$$\partial 0*11*0 = \{0011*0,\ 0111*0,\ 0*1100,\ 0*1110\}.$$
  Find a set $P_{Nst}$ such that, if $A$ is any set of $N$ subcubes $a_1 \dots a_n$ having $s$ digits and $t$ asterisks, $|\partial A| \ge |P_{Nst}|$.
- **104.** $[M41]$ The shadow of a binary string $a_1 \dots a_n$ is obtained by deleting one of its bits. For example,
$$\partial 110010010 = \{10010010,\ 11010010,\ 11000010,\ 11001000,\ 11001010,\ 11001001\}.$$
  Find a set $P_{Nn}$ such that, if $A$ is any set of $N$ binary strings $a_1 \dots a_n$, $|\partial A| \ge |P_{Nn}|$.

<!-- [Vol. 4A | Book Page 389 | PDF Page 406] -->
<a id="page-389"></a>

- **105.** $[M20]$ A *universal cycle of $t$-combinations* for $\{0, 1, \dots, n - 1\}$ is a cycle of $\binom{n}{t}$ numbers whose blocks of $t$ consecutive elements run through every $t$-combination $\{c_1, \dots, c_t\}$. For example,
$$(02145061320516243152630425364103546)$$
  is a universal cycle when $t = 3$ and $n = 7$.

  Prove that no such cycle is possible unless $\binom{n}{t}$ is a multiple of $n$.
- **106.** $[M21]$ (L. Poinsot, 1809.) Find a "nice" universal cycle of $2$-combinations for $\{0, 1, \dots, 2m\}$. *Hint:* Consider the differences of consecutive elements, $\bmod\ (2m + 1)$.
- **107.** $[22]$ (O. Terquem, 1849.) Poinsot's theorem implies that all $28$ dominoes of a traditional "double-six" set can be arranged in a cycle so that the spots of adjacent dominoes match each other:

![Exercise 107: Cycle of 28 dominoes](../../assets/vol4a/v4a_p389_ex_107_dominoes.png)

  How many such cycles are possible?
- **108.** $[M31]$ Find universal cycles of $3$-combinations for the sets $\{0, \dots, n - 1\}$ when $n \bmod 3 \ne 0$.
- **109.** $[M31]$ Find universal cycles of *$3$-multicombinations* for $\{0, 1, \dots, n - 1\}$ when $n \bmod 3 \ne 0$ (namely for combinations $d_1 d_2 d_3$ with repetitions permitted). For example,
$$(00012241112330222344133340024440113)$$
  is such a cycle when $n = 5$.
- **► 110.** $[26]$ *Cribbage* is a game played with $52$ cards, where each card has a suit ($\clubsuit$, $\diamondsuit$, $\heartsuit$, or $\spadesuit$) and a face value ($\mathtt{A}$, $\mathtt{2}$, $\mathtt{3}$, $\mathtt{4}$, $\mathtt{5}$, $\mathtt{6}$, $\mathtt{7}$, $\mathtt{8}$, $\mathtt{9}$, $\mathtt{10}$, $\mathtt{J}$, $\mathtt{Q}$, or $\mathtt{K}$). Its players must become adept at computing the score of a $5$-card combination $C = \{c_1, c_2, c_3, c_4, c_5\}$, where one card $c_k$ is called the *starter*. The score is the sum of points computed as follows, for each subset $S$ of $C$ and each choice of $k$: Let $|S| = s$.
  - i) Fifteens: If $\sum \{\, v(c) \mid c \in S \,\} = 15$, where $\bigl(v(\mathtt{A}), v(\mathtt{2}), v(\mathtt{3}), \dots, v(\mathtt{9}), v(\mathtt{10}), v(\mathtt{J}), v(\mathtt{Q}), v(\mathtt{K})\bigr) = (1, 2, 3, \dots, 9, 10, 10, 10, 10)$, score two points.
  - ii) Pairs: If $s = 2$ and both cards have the same face value, score two points.
  - iii) Runs: If $s \ge 3$ and the face values are consecutive, and if $C$ does not contain a run of length $s + 1$, score $s$ points.
  - iv) Flushes: If $s = 4$ and all cards of $S$ have the same suit, and if $c_k \notin S$, score $4 + [c_k \text{ has the same suit as the others}]$.
  - v) Nobs: If $s = 1$ and $c_k \notin S$, score $1$ if the card is $\mathtt{J}$ of the same suit as $c_k$.

  For example, if you hold $\{\mathtt{J}\clubsuit, \mathtt{5}\clubsuit, \mathtt{5}\diamondsuit, \mathtt{6}\heartsuit\}$ and if $\mathtt{4}\clubsuit$ is the starter, you score $4 \times 2$ for fifteens, $2$ for a pair, $2 \times 3$ for runs, plus $1$ for nobs, totalling $17$.

  Exactly how many combinations and starter choices lead to a score of $x$ points, for $x = 0, 1, 2, \dots$?
- **► 111.** $[M26]$ (P. Erdős, C. Ko, and R. Rado.) Suppose $A$ is a set of $r$-combinations of an $n$-set, with $\alpha \cap \beta \ne \emptyset$ whenever $\alpha, \beta \in A$. Show that $|A| \le \binom{n-1}{r-1}$, if $r \le n/2$. *Hint:* Consider $\partial^{n-2r} B$, where $B$ is the set of complements of $A$.
