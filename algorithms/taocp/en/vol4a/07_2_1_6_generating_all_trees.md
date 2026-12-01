<!-- [Vol. 4A | Book Page 440 | PDF Page 457] -->
<a id="page-440"></a>

> *Just as in a single body there are pairs of individual members,*
> *called by the same name but distinguished as right and left,*
> *so when my speeches had postulated the notion of madness,*
> *as a single generic aspect of human nature,*
> *the speech that divided the left-hand portion*
> *repeatedly broke it down into smaller and smaller parts.*
> — SOCRATES, *Phædrus* 266A (c. 370 B.C.)

### 7.2.1.6. Generating all trees.

We've now completed our study of the classical concepts of combinatorics: tuples, permutations, combinations, and partitions. But computer scientists have added another fundamental class of patterns to the traditional repertoire, namely the hierarchical arrangements known as trees. Trees sprout up just about everywhere in computer science, as we've seen in Section 2.3 and in nearly every subsequent section of *The Art of Computer Programming*. Therefore we turn now to the study of simple algorithms by which trees of various species can be explored exhaustively.

First let's review the basic connection between nested parentheses and forests of trees. For example,

![Equation (1): Nested parentheses with matching lines](../../assets/vol4a/eq_7_2_1_6_1.png)

$$\begin{array}{c}
\mathtt{1\ 2\ \ \ \ \ 3\ 4\ 5\ \ \ \ \ 6\ 7\ 8\ \ \ 9\ a\ \ \ \ \ \ \ b\ \ \ \ \ c\ d\ \ \ e\ f\ \ \ \ \ \ \ \ } \\
\mathtt{(\ (\ )\ )\ (\ (\ (\ )\ )\ (\ (\ (\ )\ (\ (\ )\ )\ )\ (\ )\ )\ (\ (\ )\ (\ (\ )\ )\ )\ )} \\
\mathtt{\ \ \ \ 1\ 2\ \ \ \ \ \ \ 3\ 4\ \ \ \ \ \ \ 5\ \ \ \ \ 6\ 7\ 8\ \ \ 9\ a\ \ \ \ \ b\ \ \ \ \ c\ d\ e\ f}
\end{array} \tag{1}$$

<!-- [Vol. 4A | Book Page 441 | PDF Page 458] -->
<a id="page-441"></a>

illustrates a string containing fifteen left parens '$\mathtt{(}$' labeled $\mathtt{1}, \mathtt{2}, \dots, \mathtt{f}$, and fifteen right parens '$\mathtt{)}$' also labeled $\mathtt{1}$ through $\mathtt{f}$; gray lines beneath the string show how the parentheses match up to form fifteen pairs $\mathtt{12}$, $\mathtt{21}$, $\mathtt{3f}$, $\mathtt{44}$, $\mathtt{53}$, $\mathtt{6a}$, $\mathtt{78}$, $\mathtt{85}$, $\mathtt{97}$, $\mathtt{a6}$, $\mathtt{b9}$, $\mathtt{ce}$, $\mathtt{db}$, $\mathtt{ed}$, and $\mathtt{fc}$. This string corresponds to the forest

![Equation (2): Forest corresponding to nested parentheses](../../assets/vol4a/eq_7_2_1_6_2.png)

$$\text{[Forest of two trees with roots }\textcircled{\scriptsize\texttt{12}}\text{ and }\textcircled{\scriptsize\texttt{3f}}\text{]} \tag{2}$$

in which the nodes are $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{3f}}, \dots, \textcircled{\scriptsize\texttt{fc}}$ in preorder (sorted by first coordinates) and $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{53}}, \dots, \textcircled{\scriptsize\texttt{3f}}$ in postorder (sorted by second coordinates). If we imagine a worm that crawls around the periphery of the forest,

![Equation (3): Worm crawling around the periphery of the forest](../../assets/vol4a/eq_7_2_1_6_3.png)

$$\text{[Periphery traversal of the forest in (2)]} \tag{3}$$

seeing a '$\mathtt{(}$' whenever it passes the left edge of a node and a '$\mathtt{)}$' whenever it passes a node's right edge, that worm will have reconstructed the original string $(1)$.

The forest in $(2)$ corresponds, in turn, to the binary tree

![Equation (4): Binary tree corresponding to the forest in (2)](../../assets/vol4a/eq_7_2_1_6_4.png)

$$\text{[Binary tree with root }\textcircled{\scriptsize\texttt{12}}\text{ corresponding to (2)]} \tag{4}$$

via the "natural correspondence" discussed in Section 2.3.2; here the nodes are $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{53}}, \dots, \textcircled{\scriptsize\texttt{3f}}$ in *symmetric* order, also known as inorder. The left subtree of node $\textcircled{\scriptsize$x$}$ in the binary tree is the leftmost child of $\textcircled{\scriptsize$x$}$ in the forest, or it is an "external node" $\square$ if $\textcircled{\scriptsize$x$}$ is childless. The right subtree of $\textcircled{\scriptsize$x$}$ in the binary tree is its right sibling in the forest, or $\square$ if $\textcircled{\scriptsize$x$}$ is the rightmost child in its family. Roots of the trees in the forest are considered to be siblings, and the leftmost root of the forest is the root of the binary tree.

<!-- [Vol. 4A | Book Page 442 | PDF Page 459] -->
<a id="page-442"></a>

#### Table 1
NESTED PARENTHESES AND RELATED OBJECTS WHEN $n = 4$

![Table 1: Nested parentheses and related objects when n = 4](../../assets/vol4a/table_7_2_1_6_1.png)

| $a_1 a_2 \dots a_8$ | forest | binary tree | $d_1 d_2 d_3 d_4$ | $z_1 z_2 z_3 z_4$ | $p_1 p_2 p_3 p_4$ | $c_1 c_2 c_3 c_4$ | matching |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\mathtt{()()()()}$ | $\circ\ \circ\ \circ\ \circ$ | *(see Fig.)* | $1111$ | $1357$ | $1234$ | $0000$ | $(1,2)(3,4)(5,6)(7,8)$ |
| $\mathtt{()()(())}$ | $\circ\ \circ\ \text{I}$ | *(see Fig.)* | $1102$ | $1356$ | $1243$ | $0001$ | $(1,2)(3,4)(5,8)(6,7)$ |
| $\mathtt{()(())()}$ | $\circ\ \text{I}\ \circ$ | *(see Fig.)* | $1021$ | $1347$ | $1324$ | $0010$ | $(1,2)(3,6)(4,5)(7,8)$ |
| $\mathtt{()(()())}$ | $\circ\ \wedge$ | *(see Fig.)* | $1012$ | $1346$ | $1342$ | $0011$ | $(1,2)(3,8)(4,5)(6,7)$ |
| $\mathtt{()((()))}$ | $\circ\ \text{I}_3$ | *(see Fig.)* | $1003$ | $1345$ | $1432$ | $0012$ | $(1,2)(3,8)(4,7)(5,6)$ |
| $\mathtt{(())()()}$ | $\text{I}\ \circ\ \circ$ | *(see Fig.)* | $0211$ | $1257$ | $2134$ | $0100$ | $(1,4)(2,3)(5,6)(7,8)$ |
| $\mathtt{(())(())}$ | $\text{I}\ \text{I}$ | *(see Fig.)* | $0202$ | $1256$ | $2143$ | $0101$ | $(1,4)(2,3)(5,8)(6,7)$ |
| $\mathtt{(()())()}$ | $\wedge\ \circ$ | *(see Fig.)* | $0121$ | $1247$ | $2314$ | $0110$ | $(1,6)(2,3)(4,5)(7,8)$ |
| $\mathtt{(()()())}$ | $\text{3-star}$ | *(see Fig.)* | $0112$ | $1246$ | $2341$ | $0111$ | $(1,8)(2,3)(4,5)(6,7)$ |
| $\mathtt{(()(()))}$ | $\text{left-hook}$ | *(see Fig.)* | $0103$ | $1245$ | $2431$ | $0112$ | $(1,8)(2,3)(4,7)(5,6)$ |
| $\mathtt{((()))()}$ | $\text{I}_3\ \circ$ | *(see Fig.)* | $0031$ | $1237$ | $3214$ | $0120$ | $(1,6)(2,5)(3,4)(7,8)$ |
| $\mathtt{((())())}$ | $\text{right-hook}$ | *(see Fig.)* | $0022$ | $1236$ | $3241$ | $0121$ | $(1,8)(2,5)(3,4)(6,7)$ |
| $\mathtt{((()()))}$ | $\text{Y-tree}$ | *(see Fig.)* | $0013$ | $1235$ | $3421$ | $0122$ | $(1,8)(2,7)(3,4)(5,6)$ |
| $\mathtt{(((())))}$ | $\text{I}_4$ | *(see Fig.)* | $0004$ | $1234$ | $4321$ | $0123$ | $(1,8)(2,7)(3,6)(4,5)$ |

A string $a_1 a_2 \dots a_{2n}$ of parentheses is properly nested if and only if it contains $n$ occurrences of '$\mathtt{(}$' and $n$ occurrences of '$\mathtt{)}$', where the $k$th '$\mathtt{(}$' precedes the $k$th '$\mathtt{)}$' for $1 \le k \le n$. The easiest way to explore all strings of nested parentheses is to visit them in lexicographic order. The following algorithm, which considers '$\mathtt{)}$' to be lexicographically smaller than '$\mathtt{(}$', includes some refinements for efficiency suggested by I. Semba [*Inf. Processing Letters* **12** (1981), 188–192]:

<!-- [Vol. 4A | Book Page 443 | PDF Page 460] -->
<a id="page-443"></a>

**Algorithm P** (*Nested parentheses in lexicographic order*). Given an integer $n \ge 2$, this algorithm generates all strings $a_1 a_2 \dots a_{2n}$ of nested parentheses.
- **P1.** [Initialize.] Set $a_{2k-1} \leftarrow \text{'}\mathtt{(}\text{'}$ and $a_{2k} \leftarrow \text{'}\mathtt{)}\text{'}$ for $1 \le k \le n$; also set $a_0 \leftarrow \text{'}\mathtt{)}\text{'}$ and $m \leftarrow 2n - 1$. (We use $a_0$ as a sentinel in step P4.)
- **P2.** [Visit.] Visit the nested string $a_1 a_2 \dots a_{2n}$. (At this point $a_m = \text{'}\mathtt{(}\text{'}$, and $a_k = \text{'}\mathtt{)}\text{'}$ for $m < k \le 2n$.)
- **P3.** [Easy case?] Set $a_m \leftarrow \text{'}\mathtt{)}\text{'}$. Then if $a_{m-1} = \text{'}\mathtt{)}\text{'}$, set $a_{m-1} \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m - 1$, and return to P2.
- **P4.** [Find $j$.] Set $j \leftarrow m - 1$ and $k \leftarrow 2n - 1$. While $a_j = \text{'}\mathtt{(}\text{'}$, set $a_j \leftarrow \text{'}\mathtt{)}\text{'}$, $a_k \leftarrow \text{'}\mathtt{(}\text{'}$, $j \leftarrow j - 1$, and $k \leftarrow k - 2$.
- **P5.** [Increase $a_j$.] Terminate the algorithm if $j = 0$. Otherwise set $a_j \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow 2n - 1$, and go back to P2. $\blacksquare$

We will see later that the loop in step P4 is almost always short: The operation $a_j \leftarrow \text{'}\mathtt{)}\text{'}$ is performed only about $\frac{1}{3}$ times per nested string visited, on the average.

Why does Algorithm P work? Let $A_{pq}$ be the sequence of all strings $\alpha$ that contain $p$ left parentheses and $q \ge p$ right parentheses, where $\mathtt{(}^{q-p}\alpha$ is properly nested, listed in lexicographic order. Then Algorithm P is supposed to generate $A_{nn}$, where it is easy to see that $A_{pq}$ obeys the recursive rules

$$A_{pq} = \mathtt{)}\,A_{p(q-1)},\ \mathtt{(}\,A_{(p-1)q}, \quad \text{if } 0 \le p \le q \ne 0; \qquad A_{00} = \epsilon; \tag{5}$$

also $A_{pq}$ is empty if $p < 0$ or $p > q$. The first element of $A_{pq}$ is $\mathtt{)}^{q-p}\mathtt{()}\dots\mathtt{()}$, where there are $p$ pairs '$\mathtt{()}$'; the last element is $\mathtt{(}^p\mathtt{)}^q$. Thus the lexicographic generation process consists of scanning from the right until finding a trailing string of the form $a_j \dots a_{2n} = \mathtt{)\,(}^{p+1}\mathtt{)}^q$ and replacing it by $\mathtt{()}^{q+1-p}\mathtt{()}\dots\mathtt{()}$. Steps P4 and P5 do this efficiently, while step P3 handles the simple case $p = 0$.

Table 1 illustrates the output of Algorithm P when $n = 4$, together with the corresponding forest and binary tree as in $(2)$ and $(4)$. Several other equivalent combinatorial objects also appear in Table 1: For example, a string of nested parentheses can be run-length encoded as

$$\mathtt{(}\,\mathtt{)}^{d_1}\mathtt{(}\,\mathtt{)}^{d_2}\dots\mathtt{(}\,\mathtt{)}^{d_n}, \tag{6}$$

where the nonnegative integers $d_1 d_2 \dots d_n$ are characterized by the constraints

$$d_1 + d_2 + \dots + d_k \le k \quad \text{for } 1 \le k < n; \qquad d_1 + d_2 + \dots + d_n = n. \tag{7}$$

We can also represent nested parentheses by the sequence $z_1 z_2 \dots z_n$, which specifies the indices where the left parentheses appear. In essence, $z_1 z_2 \dots z_n$ is one of the $\binom{2n}{n}$ combinations of $n$ things from the set $\{1, 2, \dots, 2n\}$, subject to the special constraints

$$z_{k-1} < z_k < 2k \qquad \text{for } 1 \le k \le n, \tag{8}$$

if we assume that $z_0 = 0$. The $z$'s are of course related to the $d$'s:

$$d_k = z_{k+1} - z_k - 1 \qquad \text{for } 1 \le k < n. \tag{9}$$

Algorithm P becomes particularly simple when it is rewritten to generate the combinations $z_1 z_2 \dots z_n$ instead of the strings $a_1 a_2 \dots a_{2n}$. (See exercise 2.)

<!-- [Vol. 4A | Book Page 444 | PDF Page 461] -->
<a id="page-444"></a>

A parenthesis string can also be represented by the permutation $p_1 p_2 \dots p_n$, where the $k$th right parenthesis matches the $p_k$th left parenthesis; in other words, the $k$th node of the associated forest in postorder is the $p_k$th node in preorder. By exercise 2.3.2–20, node $j$ is a (proper) descendant of node $k$ in the forest if and only if $j < k$ and $p_j > p_k$, when we label the nodes in postorder. The inversion table $c_1 c_2 \dots c_n$ characterizes this permutation by the rule that exactly $c_k$ elements to the right of $k$ are less than $k$ (see exercise 5.1.1–7); allowable inversion tables have $c_1 = 0$ and

$$0 \le c_{k+1} \le c_k + 1 \qquad \text{for } 1 \le k < n. \tag{10}$$

Moreover, exercise 3 proves that $c_k$ is the level of the forest's $k$th node in preorder (the depth of the $k$th left parenthesis), a fact that is equivalent to the formula

$$c_k = 2k - 1 - z_k. \tag{11}$$

Table 1 and exercise 6 also illustrate a special kind of *matching*, by which $2n$ people at a circular table can simultaneously shake hands without interference.

Thus Algorithm P can be useful indeed. But if our goal is to generate all binary trees, represented by left links $l_1 l_2 \dots l_n$ and right links $r_1 r_2 \dots r_n$, the lexicographic sequence in Table 1 is rather awkward; the data we need to get from one tree to its successor is not readily available. Fortunately, an ingenious alternative scheme for direct generation of all linked binary trees is also available:

**Algorithm B** (*Binary trees*). Given $n \ge 1$, this algorithm generates all binary trees with $n$ internal nodes, representing them via left links $l_1 l_2 \dots l_n$ and right links $r_1 r_2 \dots r_n$, with nodes labeled in preorder. (Thus, for example, node 1 is always the root, and $l_k$ is either $k + 1$ or 0; if $l_1 = 0$ and $n > 1$ then $r_1 = 2$.)
- **B1.** [Initialize.] Set $l_k \leftarrow k + 1$ and $r_k \leftarrow 0$ for $1 \le k < n$; also set $l_n \leftarrow r_n \leftarrow 0$, and set $l_{n+1} \leftarrow 1$ (for convenience in step B3).
- **B2.** [Visit.] Visit the binary tree represented by $l_1 l_2 \dots l_n$ and $r_1 r_2 \dots r_n$.
- **B3.** [Find $j$.] Set $j \leftarrow 1$. While $l_j = 0$, set $r_j \leftarrow 0$, $l_j \leftarrow j + 1$, and $j \leftarrow j + 1$. Then terminate the algorithm if $j > n$.
- **B4.** [Find $k$ and $y$.] Set $y \leftarrow l_j$ and $k \leftarrow 0$. While $r_y > 0$, set $k \leftarrow y$ and $y \leftarrow r_y$.
- **B5.** [Promote $y$.] If $k > 0$, set $r_k \leftarrow 0$; otherwise set $l_j \leftarrow 0$. Then set $r_y \leftarrow r_j$, $r_j \leftarrow y$, and return to B2. $\blacksquare$

[See W. Skarbek, *Theoretical Computer Science* **57** (1988), 153–159; step B3 uses an idea of J. Korsh.] Exercise 44 proves that the loops in steps B3 and B4 both tend to be very short. Indeed, fewer than 9 memory references are needed, on the average, to transform a linked binary tree into its successor.

Table 2 shows the fourteen binary trees that are generated when $n = 4$, together with their corresponding forests and with two related sequences: Arrays $e_1 e_2 \dots e_n$ and $s_1 s_2 \dots s_n$ are defined by the property that node $k$ in preorder has $e_k$ children and $s_k$ descendants in the associated forest. (Thus $s_k$ is the size of $k$'s left subtree in the binary tree; also, $s_k + 1$ is the length of the $\mathtt{SCOPE}$ link in the sense of 2.3.3–(5).) The next column repeats the fourteen forests of Table 1 in the lexicographic ordering of Algorithm P, but mirror-reversed from left to right.

<!-- [Vol. 4A | Book Page 445 | PDF Page 462] -->
<a id="page-445"></a>

#### Table 2
LINKED BINARY TREES AND RELATED OBJECTS WHEN $n = 4$

![Table 2: Linked binary trees and related objects when n = 4](../../assets/vol4a/table_7_2_1_6_2.png)

| $l_1 l_2 l_3 l_4$ | $r_1 r_2 r_3 r_4$ | binary tree | forest | $e_1 e_2 e_3 e_4$ | $s_1 s_2 s_3 s_4$ | colex forest | lsib/rchild |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $2340$ | $0000$ | *(see Fig.)* | $\text{I}_4$ | $1110$ | $3210$ | $\circ\ \circ\ \circ\ \circ$ | *(see Fig.)* |
| $0340$ | $2000$ | *(see Fig.)* | $\circ\ \text{I}_3$ | $0110$ | $0210$ | $\text{I}\ \circ\ \circ$ | *(see Fig.)* |
| $2040$ | $0300$ | *(see Fig.)* | $\text{left-hook}$ | $2010$ | $3010$ | $\circ\ \text{I}\ \circ$ | *(see Fig.)* |
| $2040$ | $3000$ | *(see Fig.)* | $\text{I}\ \text{I}$ | $1010$ | $1010$ | $\wedge\ \circ$ | *(see Fig.)* |
| $0040$ | $2300$ | *(see Fig.)* | $\circ\ \circ\ \text{I}$ | $0010$ | $0010$ | $\text{I}_3\ \circ$ | *(see Fig.)* |
| $2300$ | $0040$ | *(see Fig.)* | $\text{Y-tree}$ | $1200$ | $3200$ | $\circ\ \circ\ \text{I}$ | *(see Fig.)* |
| $0300$ | $2040$ | *(see Fig.)* | $\circ\ \wedge$ | $0200$ | $0200$ | $\text{I}\ \text{I}$ | *(see Fig.)* |
| $2300$ | $0400$ | *(see Fig.)* | $\text{right-hook}$ | $2100$ | $3100$ | $\circ\ \wedge$ | *(see Fig.)* |
| $2300$ | $4000$ | *(see Fig.)* | $\text{I}_3\ \circ$ | $1100$ | $2100$ | $\text{3-star}$ | *(see Fig.)* |
| $0300$ | $2400$ | *(see Fig.)* | $\circ\ \text{I}\ \circ$ | $0100$ | $0100$ | $\text{right-hook}$ | *(see Fig.)* |
| $2000$ | $0340$ | *(see Fig.)* | $\text{3-star}$ | $3000$ | $3000$ | $\circ\ \text{I}_3$ | *(see Fig.)* |
| $2000$ | $4300$ | *(see Fig.)* | $\wedge\ \circ$ | $2000$ | $2000$ | $\text{left-hook}$ | *(see Fig.)* |
| $2000$ | $3040$ | *(see Fig.)* | $\text{I}\ \circ\ \circ$ | $1000$ | $1000$ | $\text{Y-tree}$ | *(see Fig.)* |
| $0000$ | $2340$ | *(see Fig.)* | $\circ\ \circ\ \circ\ \circ$ | $0000$ | $0000$ | $\text{I}_4$ | *(see Fig.)* |

And the final column shows the binary tree that represents the colex forest; it also happens to represent the forest in column 4, but by links to left sibling and right child instead of to left child and right sibling. This final column provides an interesting connection between nested parentheses and binary trees, so it gives us some insight into why Algorithm B is valid (see exercise 19).

<!-- [Vol. 4A | Book Page 446 | PDF Page 463] -->
<a id="page-446"></a>

#### \*Gray codes for trees.

Our previous experiences with other combinatorial patterns suggest that we can probably generate parentheses and trees by making only small perturbations to get from one instance to another. And indeed, there are at least three very nice ways to achieve this goal.

Consider first the case of nested parentheses, which we can represent by the sequences $z_1 z_2 \dots z_n$ that satisfy condition $(8)$. A "near-perfect" way to generate all such combinations, in the sense of Section 7.2.1.3, is one in which we run through all possibilities in such a way that some component $z_j$ changes by $\pm 1$ or $\pm 2$ at each step; this means that we get from each string of parentheses to its successor by simply changing either $\mathtt{()} \leftrightarrow \mathtt{)(}$ or $\mathtt{())} \leftrightarrow \mathtt{))(}$ in the vicinity of the $j$th left parenthesis. Here's one way to do the job when $n = 4$:

$$1357, 1356, 1346, 1345, 1347, 1247, 1245, 1246, 1236, 1234, 1235, 1237, 1257, 1256.$$

And we can extend any solution for $n - 1$ to a solution for $n$, by taking each pattern $z_1 z_2 \dots z_{n-1}$ and letting $z_n$ run through all of its legal values using *endo-order* or its reverse as in 7.2.1.3–(45), proceeding downward from $2n - 2$ and then up to $2n - 1$ or vice versa, and omitting all elements that are $\le z_{n-1}$.

**Algorithm N** (*Near-perfect nested parentheses*). This algorithm visits all $n$-combinations $z_1 \dots z_n$ of $\{1, \dots, 2n\}$ that represent the indices of left parentheses in a nested string, changing only one index at a time. The process is controlled by an auxiliary array $g_1 \dots g_n$ that represents temporary goals.
- **N1.** [Initialize.] Set $z_j \leftarrow 2j - 1$ and $g_j \leftarrow 2j - 2$ for $1 \le j \le n$.
- **N2.** [Visit.] Visit the $n$-combination $z_1 \dots z_n$. Then set $j \leftarrow n$.
- **N3.** [Find $j$.] If $z_j = g_j$, set $g_j \leftarrow g_j \oplus 1$ (thereby complementing the least significant bit), $j \leftarrow j - 1$, and repeat this step.
- **N4.** [Home stretch?] If $g_j - z_j$ is even, set $z_j \leftarrow z_j + 2$ and return to N2.
- **N5.** [Decrease or turn.] Set $t \leftarrow z_j - 2$. If $t < 0$, terminate the algorithm. Otherwise, if $t \le z_{j-1}$, set $t \leftarrow t + 2[t < z_{j-1}] + 1$. Finally set $z_j \leftarrow t$ and go back to N2. $\blacksquare$

[A somewhat similar algorithm was introduced by D. Roelants van Baronaigien in *J. Algorithms* **35** (2000), 100–107; see also Xiang, Ushijima, and Tang, *Inf. Proc. Letters* **76** (2000), 169–174. F. Ruskey and A. Proskurowski, in *J. Algorithms* **11** (1990), 68–84, had previously shown how to construct *perfect* Gray codes for all tables $z_1 \dots z_n$ when $n \ge 4$ is even, thus changing some $z_j$ by only $\pm 1$ at every step; but their construction was quite complex, and no known perfect scheme is simple enough to be of practical use. Exercise 48 shows that perfection is impossible when $n \ge 5$ is odd.]

If our goal is to generate linked tree structures instead of strings of parentheses, perfection of the $z$-index changes is not good enough, because simple swaps like $\mathtt{()} \leftrightarrow \mathtt{)(}$ don't necessarily correspond to simple link manipulations. A far better approach can be based on the "rotation" algorithms by which we were

<!-- [Vol. 4A | Book Page 447 | PDF Page 464] -->
<a id="page-447"></a>

able to keep search trees balanced in Section 6.2.3. *Rotation to the left* changes a binary tree

![Equation (12): Rotation to the left in a binary tree](../../assets/vol4a/eq_7_2_1_6_12.png)

$$\text{from }\quad \bigl(\alpha,\, A,\, (\mu, B, \omega)\bigr) \quad\text{to}\quad \bigl((\alpha, A, \mu),\, B,\, \omega\bigr)\,; \tag{12}$$

thus the corresponding forest is changed

![Equation (13): Rotation to the left in a forest](../../assets/vol4a/eq_7_2_1_6_13.png)

$$\text{from }\quad \dots\ \textcircled{\scriptsize$A$}(\alpha)\ \textcircled{\scriptsize$B$}(\mu)\ \omega \quad\text{to}\quad \dots\ \textcircled{\scriptsize$B$}\bigl(\textcircled{\scriptsize$A$}(\alpha), \mu\bigr)\ \omega\,. \tag{13}$$

"Node $\textcircled{\scriptsize$A$}$ becomes the leftmost child of its right sibling." *Rotation to the right* is, of course, the opposite transformation: "The leftmost child of $\textcircled{\scriptsize$B$}$ becomes its left sibling." The vertical line in $(12)$ stands for a connection to the overall context, either a left link or a right link or the pointer to the root. Any or all of the subtrees $\alpha$, $\mu$, or $\omega$ may be empty. The '$\cdots$' in $(13)$, which represents additional siblings at the left of the family containing $\textcircled{\scriptsize$B$}$, might also be empty.

The nice thing about rotations is that only three links change: The right link from $\textcircled{\scriptsize$A$}$, the left link from $\textcircled{\scriptsize$B$}$, and the pointer from above. Rotations preserve inorder of the binary tree and postorder of the forest. (Notice also that the binary-tree form of a rotation corresponds in a natural way to an application of the *associative law*

$$(\alpha\mu)\omega = \alpha(\mu\omega) \tag{14}$$

in the midst of an algebraic formula.)

A simple scheme very much like the classical reflected Gray code for $n$-tuples (Algorithm 7.2.1.1H) and the method of plain changes for permutations (Algorithm 7.2.1.2P) can be used to generate all binary trees or forests via rotations. Consider any forest on $n - 1$ nodes, with $k$ roots $\textcircled{\scriptsize$A_1$}, \dots, \textcircled{\scriptsize$A_k$}$. Then there are $k + 1$ forests on $n$ nodes that have the same postorder sequence on the first $n - 1$ nodes but with node $\textcircled{\scriptsize$n$}$ last; for example, when $k = 3$ they are

![Four forests obtained by rotating roots into node n](../../assets/vol4a/fig_7_2_1_6_p447_forests.png)

obtained by successively rotating $\textcircled{\scriptsize$A_3$}$, $\textcircled{\scriptsize$A_2$}$, and $\textcircled{\scriptsize$A_1$}$ to the left. Moreover, at the extremes when $\textcircled{\scriptsize$n$}$ is either at the right or at the top, we can perform any desired rotation on the other $n - 1$ nodes, because node $\textcircled{\scriptsize$n$}$ isn't in the way. Therefore, as observed by J. M. Lucas, D. Roelants van Baronaigien, and F. Ruskey [*J. Algorithms* **15** (1993), 343–366], we can extend any list of the $(n - 1)$-node trees to a list of all $n$-node trees by simply letting node $\textcircled{\scriptsize$n$}$ roam

<!-- [Vol. 4A | Book Page 448 | PDF Page 465] -->
<a id="page-448"></a>

back and forth. A careful attention to low-level details makes it possible in fact to do the job with remarkable efficiency:

**Algorithm L** (*Linked binary trees by rotations*). This algorithm generates all pairs of arrays $l_0 l_1 \dots l_n$ and $r_1 \dots r_n$ that represent left links and right links of $n$-node binary trees, where $l_0$ is the root of the tree and the links $(l_k, r_k)$ point respectively to the left and right subtrees of the $k$th node in symmetric order. Equivalently, it generates all $n$-node forests, where $l_k$ and $r_k$ denote the left child and right sibling of the $k$th node in postorder. Each tree is obtained from its predecessor by doing a single rotation. Two auxiliary arrays $k_1 \dots k_n$ and $o_0 o_1 \dots o_n$, representing backpointers and directions, are used to control the process.
- **L1.** [Initialize.] Set $l_j \leftarrow 0$, $r_j \leftarrow j + 1$, $k_j \leftarrow j - 1$, and $o_j \leftarrow -1$ for $1 \le j < n$; also set $l_0 \leftarrow o_0 \leftarrow 1$, $l_n \leftarrow r_n \leftarrow 0$, $k_n \leftarrow n - 1$, and $o_n \leftarrow -1$.
- **L2.** [Visit.] Visit the binary tree or forest represented by $l_0 l_1 \dots l_n$ and $r_1 \dots r_n$. Then set $j \leftarrow n$ and $p \leftarrow 0$.
- **L3.** [Find $j$.] If $o_j > 0$, set $m \leftarrow l_j$ and go to L5 if $m \ne 0$. If $o_j < 0$, set $m \leftarrow k_j$; then go to L4 if $m \ne 0$, otherwise set $p \leftarrow j$. If $m = 0$ in either case, set $o_j \leftarrow -o_j$, $j \leftarrow j - 1$, and repeat this step.
- **L4.** [Rotate left.] Set $r_m \leftarrow l_j$, $l_j \leftarrow m$, $x \leftarrow k_m$, and $k_j \leftarrow x$. If $x = 0$, set $l_p \leftarrow j$, otherwise set $r_x \leftarrow j$. Return to L2.
- **L5.** [Rotate right.] Terminate if $j = 0$. Otherwise set $l_j \leftarrow r_m$, $r_m \leftarrow j$, $k_j \leftarrow m$, $x \leftarrow k_m$. If $x = 0$, set $l_p \leftarrow m$, otherwise set $r_x \leftarrow m$. Go back to L2. $\blacksquare$

Exercise 38 proves that Algorithm L needs only about 9 memory references per tree generated; thus it is almost as fast as Algorithm B. (In fact, two memory references per step could be saved by keeping the three quantities $o_n$, $l_n$, and $k_n$ in registers. But of course Algorithm B can be speeded up too.)

Table 3 shows the sequence of binary trees and forests visited by Algorithm L when $n = 4$, with some auxiliary tables that shed further light on the process. The permutation $q_1 q_2 q_3 q_4$ lists the nodes in preorder, when they have been numbered in postorder of the forest (symmetric order of the binary tree); it is the inverse of the permutation $p_1 p_2 p_3 p_4$ in Table 1. The "coforest" is the conjugate (right-to-left reflection) of the forest; and the numbers $u_1 u_2 u_3 u_4$ are its scope coordinates, analogous to $s_1 s_2 s_3 s_4$ in Table 2. A final column shows the so-called "dual forest." The significance of these associated quantities is explored in exercises 11–13, 19, 24, 26, and 27.

The links $l_0 l_1 \dots l_n$ and $r_1 \dots r_n$ in Algorithm L and Table 3 are *not* comparable to the links $l_1 \dots l_n$ and $r_1 \dots r_n$ in Algorithm B and Table 2, because Algorithm L preserves inorder/postorder while Algorithm B preserves preorder. Node $k$ in Algorithm L is the $k$th node from left to right in the binary tree, so $l_0$ is needed to identify the root; but node $k$ in Algorithm B is the $k$th node in preorder, so the root is always node 1 in that case.

Algorithm L has the desired property that only three links change per step; but we can actually do even better in this respect if we stick to the preorder convention of Algorithm B. Exercise 25 presents an algorithm that generates

<!-- [Vol. 4A | Book Page 449 | PDF Page 466] -->
<a id="page-449"></a>

#### Table 3
BINARY TREES AND FORESTS GENERATED BY ROTATIONS WHEN $n = 4$

![Table 3: Binary trees and forests generated by rotations when n = 4](../../assets/vol4a/table_7_2_1_6_3.png)

| $l_0 l_1 l_2 l_3 l_4$ | $r_1 r_2 r_3 r_4$ | $k_1 k_2 k_3 k_4$ | binary tree | forest | $q_1 q_2 q_3 q_4$ | coforest | $u_1 u_2 u_3 u_4$ | dual |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $10000$ | $2340$ | $0123$ | *(see Fig.)* | $\circ\ \circ\ \circ\ \circ$ | $1234$ | $\circ\ \circ\ \circ\ \circ$ | $0000$ | $\text{I}_4$ |
| $10003$ | $2400$ | $0122$ | *(see Fig.)* | $\circ\ \circ\ \text{I}$ | $1243$ | $\text{I}\ \circ\ \circ$ | $1000$ | $\text{Y-tree}$ |
| $10002$ | $4300$ | $0121$ | *(see Fig.)* | $\circ\ \wedge$ | $1423$ | $\wedge\ \circ$ | $2000$ | $\text{left-hook}$ |
| $40001$ | $2300$ | $0120$ | *(see Fig.)* | $\text{3-star}$ | $4123$ | $\text{3-star}$ | $3000$ | $\circ\ \text{I}_3$ |
| $40021$ | $3000$ | $0110$ | *(see Fig.)* | $\text{left-hook}$ | $4132$ | $\text{right-hook}$ | $3100$ | $\circ\ \wedge$ |
| $10023$ | $4000$ | $0111$ | *(see Fig.)* | $\circ\ \text{I}_3$ | $1432$ | $\text{I}_3\ \circ$ | $2100$ | $\text{3-star}$ |
| $10020$ | $3040$ | $0113$ | *(see Fig.)* | $\circ\ \text{I}\ \circ$ | $1324$ | $\circ\ \text{I}\ \circ$ | $0100$ | $\text{right-hook}$ |
| $30010$ | $2040$ | $0103$ | *(see Fig.)* | $\wedge\ \circ$ | $3124$ | $\circ\ \wedge$ | $0200$ | $\text{I}\ \text{I}$ |
| $40013$ | $2000$ | $0100$ | *(see Fig.)* | $\text{Y-tree}$ | $4312$ | $\text{Y-tree}$ | $3200$ | $\circ\ \circ\ \text{I}$ |
| $40123$ | $0000$ | $0000$ | *(see Fig.)* | $\text{I}_4$ | $4321$ | $\text{I}_4$ | $3210$ | $\circ\ \circ\ \circ\ \circ$ |
| $30120$ | $0040$ | $0003$ | *(see Fig.)* | $\text{I}_3\ \circ$ | $3214$ | $\circ\ \text{I}_3$ | $0210$ | $\text{I}\ \circ\ \circ$ |
| $20100$ | $0340$ | $0023$ | *(see Fig.)* | $\text{I}\ \circ\ \circ$ | $2134$ | $\circ\ \circ\ \text{I}$ | $0010$ | $\text{I}_3\ \circ$ |
| $20103$ | $0400$ | $0022$ | *(see Fig.)* | $\text{I}\ \text{I}$ | $2143$ | $\text{I}\ \text{I}$ | $1010$ | $\wedge\ \circ$ |
| $40102$ | $0300$ | $0020$ | *(see Fig.)* | $\text{right-hook}$ | $4213$ | $\text{left-hook}$ | $3010$ | $\circ\ \text{I}\ \circ$ |

all linked binary trees or forests by changing just two links per step, preserving preorder. One link becomes zero while another becomes nonzero. This prune-and-graft algorithm, which is the third of the three "very nice Gray codes for trees" promised above, has only one downside: Its controlling mechanism is a bit trickier than that of Algorithm L, so it needs about 40% more time to do the calculations when we include the cost of deciding what links to change at each step.

<!-- [Vol. 4A | Book Page 450 | PDF Page 467] -->
<a id="page-450"></a>

#### The number of trees.

There's a simple formula for the total number of outputs that are generated by Algorithms P, B, N, and L, namely

$$C_n = \frac{1}{n + 1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n - 1}; \tag{15}$$

we proved this fact in Eq. 2.3.4.4–(14). The first few values are

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 \\
C_n = & 1 & 1 & 2 & 5 & 14 & 42 & 132 & 429 & 1430 & 4862 & 16796 & 58786 & 208012 & 742900
\end{array}$$

and they are called *Catalan numbers* because of some influential papers written by Eugene Catalan [*Journal de math.* **3** (1838), 508–516; **4** (1839), 95–99]. Stirling's approximation tells us the asymptotic value,

$$C_n = \frac{4^n}{\sqrt{\pi}\,n^{3/2}}\biggl(1 - \frac{9}{8n} + \frac{145}{128n^2} - \frac{1155}{1024n^3} + \frac{36939}{32768n^4} + O(n^{-5})\biggr); \tag{16}$$

in particular we can conclude that

$$\frac{C_{n-k}}{C_n} = \frac{1}{4^k}\biggl(1 + \frac{3k}{2n} + O\Bigl(\frac{k^2}{n^2}\Bigr)\biggr) \qquad \text{when } |k| \le \frac{n}{2}. \tag{17}$$

(And of course $C_{n-1}/C_n$ is equal to $(n + 1)/(4n - 2)$, exactly, by $(15)$.) In Section 2.3.4.4 we also derived the generating function

$$C(z) = C_0 + C_1 z + C_2 z^2 + C_3 z^3 + \dots = \frac{1 - \sqrt{1 - 4z}}{2z} \tag{18}$$

and proved the important formula

$$[z^n]\,C(z)^r = \frac{r}{n + r}\binom{2n + r - 1}{n} = \binom{2n + r - 1}{n} - \binom{2n + r - 1}{n - 1}; \tag{19}$$

see the answer to exercise 2.3.4.4–33, and *CMath* equation (5.70).

These facts give us more than enough information to analyze Algorithm P, our algorithm for lexicographic generation of nested parentheses. Step P2 is obviously performed $C_n$ times; then P3 usually makes a simple change and goes back to P2. How often do we need to go on to step P4? Easy: It's the number of times that step P2 finds $m = 2n - 1$. And $m$ is the location of the rightmost '$\mathtt{(}$', so we have $m = 2n - 1$ in exactly $C_{n-1}$ cases. Thus the probability that P3 sets $m \leftarrow m - 1$ and returns immediately to P2 is $(C_n - C_{n-1})/C_n \approx 3/4$, by $(17)$. On the other hand when we do get to step P4, suppose we need to set $a_j \leftarrow \text{'}\mathtt{)}\text{'}$ and $a_k \leftarrow \text{'}\mathtt{(}\text{'}$ exactly $h - 1$ times in that step. The number of cases with $h > x$ is the number of nested strings of length $2n$ that end with $x$ trivial pairs $\mathtt{()}\dots\mathtt{()}$, namely $C_{n-x}$. Therefore the total number of times the algorithm changes $a_j$ and $a_k$ in step P4 is

$$\begin{aligned}
C_{n-1} + C_{n-2} + \dots + C_1 &= C_n\biggl(\frac{C_{n-1}}{C_n} + \frac{C_{n-2}}{C_n} + \dots + \frac{C_1}{C_n}\biggr) \\
&= \frac{1}{3}C_n\biggl(1 + \frac{2}{n} + O\Bigl(\frac{1}{n^2}\Bigr)\biggr),
\end{aligned} \tag{20}$$

by $(17)$; we have proved the claim for efficiency made earlier.

<!-- [Vol. 4A | Book Page 451 | PDF Page 468] -->
<a id="page-451"></a>

For a deeper understanding it is helpful to study the recursive structure underlying Algorithm P, as expressed in $(5)$. The sequences $A_{pq}$ in that formula have $C_{pq}$ elements, where

$$C_{pq} = C_{p(q-1)} + C_{(p-1)q}, \quad \text{if } 0 \le p \le q \ne 0; \qquad C_{00} = 1; \tag{21}$$

and $C_{pq} = 0$ if $p < 0$ or $p > q$. Thus we can form the triangular array

$$\begin{array}{ccccccc@{\qquad}c@{\qquad}ccccccc}
C_{00} & & & & & & & & 1 & & & & & & \\
C_{01} & C_{11} & & & & & & & 1 & 1 & & & & & \\
C_{02} & C_{12} & C_{22} & & & & & & 1 & 2 & 2 & & & & \\
C_{03} & C_{13} & C_{23} & C_{33} & & & & = & 1 & 3 & 5 & 5 & & & \\
C_{04} & C_{14} & C_{24} & C_{34} & C_{44} & & & & 1 & 4 & 9 & 14 & 14 & & \\
C_{05} & C_{15} & C_{25} & C_{35} & C_{45} & C_{55} & & & 1 & 5 & 14 & 28 & 42 & 42 & \\
C_{06} & C_{16} & C_{26} & C_{36} & C_{46} & C_{56} & C_{66} & & 1 & 6 & 20 & 48 & 90 & 132 & 132
\end{array} \tag{22}$$

in which every entry is the sum of its nearest neighbors above and to the left; the Catalan numbers $C_n = C_{nn}$ appear on the diagonal. The elements of this triangle, which themselves have a venerable pedigree going back to de Moivre in 1711, are called "ballot numbers," because they represent sequences of $p + q$ ballots for which a running tabulation never favors a candidate with $p$ votes over an opponent who receives $q$ votes. The general formula

$$C_{pq} = \frac{q - p + 1}{q + 1}\binom{p + q}{p} = \binom{p + q}{p} - \binom{p + q}{p - 1} \tag{23}$$

can be proved by induction or in a variety of more interesting ways; see exercise 39 and the answer to exercise 2.2.1–4. Notice that, because of $(19)$, we have

$$C_{pq} = [z^p]\,C(z)^{q-p+1}. \tag{24}$$

When $n = 4$, Algorithm P essentially describes the recursion tree

![Equation (25): Recursion tree of Algorithm P when n = 4](../../assets/vol4a/eq_7_2_1_6_25.png)

$$\text{[Recursion tree rooted at }\textcircled{\scriptsize 34}\text{ with 14 leaves }\textcircled{\scriptsize 01}, \textcircled{\scriptsize 02}, \dots, \textcircled{\scriptsize 04}\text{]} \tag{25}$$

because the specification $(5)$ implies that $A_{nn} = \mathtt{(}\,A_{(n-1)n}$ and that

$$\begin{aligned}
A_{pq} = \mathtt{)}^{q-p}\mathtt{(}\,A_{(p-1)p},\ \mathtt{)}^{q-p-1}\mathtt{(}\,A_{(p-1)(p+1)},\ &\mathtt{)}^{q-p-2}\mathtt{(}\,A_{(p-1)(p+2)}, \\
&\dots,\ \mathtt{(}\,A_{(p-1)q} \qquad \text{when } 0 \le p < q.
\end{aligned} \tag{26}$$

The number of leaves below node $\textcircled{\scriptsize$pq$}$ in this recursion tree is $C_{pq}$, and node $\textcircled{\scriptsize$pq$}$ appears exactly $C_{(n-q)(n-1-p)}$ times on level $n - 1 - p$; therefore we must have

$$\sum_q C_{(n-q)(n-1-p)} C_{pq} = C_n, \qquad \text{for } 0 \le p < n. \tag{27}$$

The fourteen leaves of $(25)$, from left to right, correspond to the fourteen rows of Table 1, from top to bottom. Notice that the entries in column $c_1 c_2 c_3 c_4$ of that table assign the respective numbers $0000$, $0001$, $0010, \dots, 0123$ to the leaves

<!-- [Vol. 4A | Book Page 452 | PDF Page 469] -->
<a id="page-452"></a>

of $(25)$, in accord with "Dewey decimal notation" for tree nodes (but with indices starting at 0 instead of 1, and with an extra 0 tacked on at the beginning).

A worm that crawls from one leaf to the next, around the bottom of the recursion tree, will ascend and descend $h$ levels when $h$ of the coordinates $c_1 \dots c_n$ are changed, namely when Algorithm P resets the values of $h$ $\mathtt{(}$s and $h$ $\mathtt{)}$s. This observation makes it easy to understand our previous conclusion that the condition $h > x$ occurs exactly $C_{n-x}$ times during a complete crawl.

Yet another way to understand Algorithm P arises when we contemplate an infinite directed graph that is suggested by the recursion $(21)$:

![Equation (28): Infinite directed graph of Catalan ballot numbers](../../assets/vol4a/eq_7_2_1_6_28.png)

$$\begin{array}{ccccccccc}
\textcircled{\scriptsize 00} & & & & & & & & \\
\uparrow & & & & & & & & \\
\textcircled{\scriptsize 01} & \leftarrow & \textcircled{\scriptsize 11} & & & & & & \\
\uparrow & & \uparrow & & & & & & \\
\textcircled{\scriptsize 02} & \leftarrow & \textcircled{\scriptsize 12} & \leftarrow & \textcircled{\scriptsize 22} & & & & \\
\uparrow & & \uparrow & & \uparrow & & & & \\
\textcircled{\scriptsize 03} & \leftarrow & \textcircled{\scriptsize 13} & \leftarrow & \textcircled{\scriptsize 23} & \leftarrow & \textcircled{\scriptsize 33} & & \\
\uparrow & & \uparrow & & \uparrow & & \uparrow & & \\
\textcircled{\scriptsize 04} & \leftarrow & \textcircled{\scriptsize 14} & \leftarrow & \textcircled{\scriptsize 24} & \leftarrow & \textcircled{\scriptsize 34} & \leftarrow & \textcircled{\scriptsize 44} \\
\uparrow & & \uparrow & & \uparrow & & \uparrow & & \uparrow
\end{array} \tag{28}$$

Clearly $C_{pq}$ is the number of paths from $\textcircled{\scriptsize$pq$}$ to $\textcircled{\scriptsize 00}$ in this digraph, because of $(21)$. And indeed, every string of parentheses in $A_{pq}$ corresponds directly to such a path, with '$\mathtt{(}$' signifying a step to the left and '$\mathtt{)}$' signifying a step upward. Algorithm P explores all such paths systematically by trying first to go upward when extending a partial path.

Therefore it is easy to determine the $N$th string of nested parentheses that is visited by Algorithm P, by starting at node $\textcircled{\scriptsize$nn$}$ and doing the following calculation when at node $\textcircled{\scriptsize$pq$}$: If $p = q = 0$, stop; otherwise, if $N \le C_{p(q-1)}$, emit '$\mathtt{)}$', set $q \leftarrow q - 1$, and continue; otherwise set $N \leftarrow N - C_{p(q-1)}$, emit '$\mathtt{(}$', set $p \leftarrow p - 1$, and continue. The following algorithm [Frank Ruskey, Ph.D. thesis (University of California at San Diego, 1978), 16–24] avoids the need to precompute the Catalan triangle by evaluating $C_{pq}$ on the fly as it goes:

**Algorithm U** (*Unrank a string of nested parentheses*). Given $n$ and $N$, where $1 \le N \le C_n$, this algorithm computes the $N$th output $a_1 \dots a_{2n}$ of Algorithm P.
- **U1.** [Initialize.] Set $q \leftarrow n$ and $m \leftarrow p \leftarrow c \leftarrow 1$. While $p < n$, set $p \leftarrow p + 1$ and $c \leftarrow ((4p - 2)c)/(p + 1)$.
- **U2.** [Done?] Terminate the algorithm if $q = 0$.
- **U3.** [Go up?] Set $c' \leftarrow ((q + 1)(q - p)c)/((q + p)(q - p + 1))$. (At this point we have $1 \le N \le c = C_{pq}$ and $c' = C_{p(q-1)}$.) If $N \le c'$, set $q \leftarrow q - 1$, $c \leftarrow c'$, $a_m \leftarrow \text{'}\mathtt{)}\text{'}$, $m \leftarrow m + 1$, and return to U2.
- **U4.** [Go left.] Set $p \leftarrow p - 1$, $c \leftarrow c - c'$, $N \leftarrow N - c'$, $a_m \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m + 1$, and return to U3. $\blacksquare$

#### Random trees.

We could choose a string $a_1 a_2 \dots a_{2n}$ of nested parentheses at random by simply applying Algorithm U to a random integer $N$ between $1$

<!-- [Vol. 4A | Book Page 453 | PDF Page 470] -->
<a id="page-453"></a>

and $C_n$. But that idea isn't really very good, when $n$ is bigger than 32 or so, because $C_n$ can be quite large. A simpler and better way, proposed by D. B. Arnold and M. R. Sleep [*ACM Trans. Prog. Languages and Systems* **2** (1980), 122–128], is to generate a random "worm walk" by starting at $\textcircled{\scriptsize$nn$}$ in $(28)$ and repeatedly taking leftward or upward branches with the appropriate probabilities. The resulting algorithm is almost the same as Algorithm U, but it deals only with nonnegative integers less than $n^2 + n + 1$:

**Algorithm W** (*Uniformly random strings of nested parentheses*). This algorithm generates a random string $a_1 a_2 \dots a_{2n}$ of properly nested $\mathtt{(}$s and $\mathtt{)}$s.
- **W1.** [Initialize.] Set $p \leftarrow q \leftarrow n$ and $m \leftarrow 1$.
- **W2.** [Done?] Terminate the algorithm if $q = 0$.
- **W3.** [Go up?] Let $X$ be a random integer in the range $0 \le X < (q + p)(q - p + 1)$. If $X < (q + 1)(q - p)$, set $q \leftarrow q - 1$, $a_m \leftarrow \text{'}\mathtt{)}\text{'}$, $m \leftarrow m + 1$, and return to W2.
- **W4.** [Go left.] Set $p \leftarrow p - 1$, $a_m \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m + 1$, and return to W3. $\blacksquare$

A worm's walk can be regarded as a sequence $w_0 w_1 \dots w_{2n}$, where $w_m$ is the worm's current depth after $m$ steps. Thus, $w_0 = 0$; $w_m = w_{m-1} + 1$ when $a_m = \text{'}\mathtt{(}\text{'}$; $w_m = w_{m-1} - 1$ when $a_m = \text{'}\mathtt{)}\text{'}$; and we have $w_m \ge 0$, $w_{2n} = 0$. The sequence $w_0 w_1 \dots w_{30}$ corresponding to $(1)$ and $(2)$ is $0121012321234345432321232343210$. At step W3 of Algorithm W we have $q + p = 2n + 1 - m$ and $q - p = w_{m-1}$.

Let's say that the *outline* of a forest is the path that runs through the points $(m, -w_m)$ in the plane, for $0 \le m \le 2n$, where $w_0 w_1 \dots w_{2n}$ is the worm walk corresponding to the associated string $a_1 \dots a_{2n}$ of nested parentheses. Figure 57 shows what happens if we plot the outlines of all 50-node forests and darken each point according to the number of forests that lie above it. For example, $w_1$ is always 1, so the triangular region at the upper left of Fig. 57 is solid black. But $w_2$ is either 0 or 2, and 0 occurs in $C_{49} \approx C_{50}/4$ cases; so the adjacent diamond-shaped area is a 75% shade of gray. Thus Fig. 57 illustrates the shape of a random forest, analogous to the shapes of random partitions that we've seen in Figs. 50, 51, and 55 of Sections 7.2.1.4 and 7.2.1.5.

![Fig. 57. The shape of a random 50-node forest.](../../assets/vol4a/fig_7_2_1_6_57.png)

Of course we can't really draw the outlines of all those forests, since there are $C_{50} = 1{,}978{,}261{,}657{,}756{,}160{,}653{,}623{,}774{,}456$ of them. But with the help of mathematics we can pretend that we've done so. The probability that $w_{2m} = 2k$ is $C_{(m-k)(m+k)} C_{(n-m-k)(n-m+k)}/C_n$, because there are $C_{(m-k)(m+k)}$ ways to start with $m + k$ $\mathtt{(}$s and $m - k$ $\mathtt{)}$s, and $C_{(n-m-k)(n-m+k)}$ ways to finish with

<!-- [Vol. 4A | Book Page 454 | PDF Page 471] -->
<a id="page-454"></a>

![Fig. 58. Locations of the internal nodes in a random 50-node binary tree.](../../assets/vol4a/fig_7_2_1_6_58.png)

$n - (m + k)$ $\mathtt{(}$s and $n - (m - k)$ $\mathtt{)}$s. By $(23)$ and Stirling's approximation, this probability is

$$\begin{aligned}
&\frac{(2k + 1)^2(n + 1)}{(m + k + 1)(n - m + k + 1)}\binom{2m}{m - k}\binom{2n - 2m}{n - m + k}\bigg/\binom{2n}{n} \\
&\qquad = \frac{(2k + 1)^2}{\sqrt{\pi}\,(\theta(1 - \theta)n)^{3/2}}\,e^{-k^2/(\theta(1-\theta)n)}\biggl(1 + O\Bigl(\frac{k + 1}{n}\Bigr) + O\Bigl(\frac{k^3}{n^2}\Bigr)\biggr)
\end{aligned} \tag{29}$$

when $m = \theta n$ and $n \to \infty$, for $0 < \theta < 1$. The average value of $w_{2m}$ is worked out in exercise 57; it comes to

$$\frac{(4m(n - m) + n)\dbinom{2m}{m}\dbinom{2n - 2m}{n - m}}{n\dbinom{2n}{n}} - 1 = 4\sqrt{\frac{\theta(1 - \theta)n}{\pi}} - 1 + O\Bigl(\frac{1}{\sqrt{n}}\Bigr), \tag{30}$$

and it is illustrated for $n = 50$ as a curved line in Fig. 57.

When $n$ is large, worm walks approach the so-called "Brownian excursion," which is an important concept in probability theory. See, for example, Paul Lévy, *Processus Stochastiques et Mouvement Brownien* (1948), 225–237; Guy Louchard, *J. Applied Prob.* **21** (1984), 479–499, and *BIT* **26** (1986), 17–34; David Aldous, *Electronic Communications in Probability* **3** (1998), 79–90; Jon Warren, *Electronic Communications in Probability* **4** (1999), 25–29; J.-F. Marckert, *Random Structures & Algorithms* **24** (2004), 118–132.

What is the shape of a random *binary* tree? This question was investigated by Frank Ruskey in *SIAM J. Algebraic and Discrete Methods* **1** (1980), 43–50, and the answer turns out to be quite interesting. Suppose we draw a binary tree

<!-- [Vol. 4A | Book Page 455 | PDF Page 472] -->
<a id="page-455"></a>

![Fig. 59. Locations of the external nodes in a random 50-node binary tree.](../../assets/vol4a/fig_7_2_1_6_59.png)

as in $(4)$, with the $m$th internal node at horizontal position $m$ when the nodes are numbered in symmetric order. If all of the 50-node binary trees are drawn in this way and superimposed on each other, we get the distribution of node positions shown in Fig. 58. Similarly, if we number the *external* nodes from $0$ to $n$ in symmetric order and place them at horizontal positions $.5$, $1.5, \dots, n + .5$, the "fringes" of all 50-node binary trees form the distribution shown in Fig. 59. Notice that the root node is most likely to be either number 1 or number $n$, at the extreme left or right; it is least likely to be either $\lfloor(n + 1)/2\rfloor$ or $\lceil(n + 1)/2\rceil$, in the middle.

As in Fig. 57, the smooth curves in Figs. 58 and 59 show the average node depths; exact formulas are derived in exercises 58 and 59. Asymptotically, the average depth of external node $m$ is

$$8\sqrt{\frac{\theta(1 - \theta)n}{\pi}} - 1 + O\Bigl(\frac{1}{\sqrt{n}}\Bigr), \qquad \text{when } m = \theta n \text{ and } n \to \infty, \tag{31}$$

for all fixed ratios $\theta$ with $0 < \theta < 1$, curiously like $(30)$; and the average depth of *internal* node $m$ is asymptotically the same, but with '$-1$' replaced by '$-3$'. Thus we can say that *the average shape of a random binary tree is approximately the lower half of an ellipse, $n$ units wide and $4\sqrt{n/\pi}$ levels deep.*

Three other noteworthy ways to generate random encodings of forests are discussed in exercises 60, 61, and 62. They are less direct than Algorithm W, yet they have substantial combinatorial interest. The first one begins with an arbitrary random string containing $n$ $\mathtt{(}$s and $n$ $\mathtt{)}$s, not necessarily nested; each of the $\binom{2n}{n}$ possibilities is equally likely. It then proceeds to convert every such string into a sequence that is properly nested, in such a way that exactly $n + 1$

<!-- [Vol. 4A | Book Page 456 | PDF Page 473] -->
<a id="page-456"></a>

strings map into each final outcome. The second method is similar, but it starts with a sequence of $n + 1$ $0$s and $n$ $2$s, mapping them in such a way that exactly $2n + 1$ original strings produce each possible result. And the third method produces each output from exactly $n$ of the bit strings that contain exactly $n - 1$ $1$s and $n + 1$ $0$s. In other words, the three methods provide combinatorial proofs of the fact that $C_n$ is simultaneously equal to $\binom{2n}{n}/(n + 1)$, $\binom{2n+1}{n}/(2n + 1)$, and $\binom{2n}{n-1}/n$. For example, when $n = 4$ we have $14 = 70/5 = 126/9 = 56/4$.

If we want to generate random binary trees directly in linked form, we can use a beautiful method suggested by J. L. Rémy [*RAIRO Informatique Théorique* **19** (1985), 179–195]. His approach is particularly instructive because it shows how random Catalan trees might actually occur "in nature," using a deliciously simple mechanism based on a classical idea of Olinde Rodrigues [*J. de Math.* **3** (1838), 549]. Let us suppose that our goal is to obtain not only an ordinary $n$-node binary tree, but a *decorated* binary tree, namely an extended binary tree in which the external nodes have been labeled with the numbers $0$ to $n$ in some order. There are $(n + 1)!$ ways to decorate any given binary tree; so the total number of decorated binary trees with $n$ internal nodes is

$$D_n = (n + 1)!\,C_n = \frac{(2n)!}{n!} = (4n - 2)D_{n-1}. \tag{32}$$

Rémy observed that there are $4n - 2$ easy ways to build a decorated tree of order $n$ from a given decorated tree of order $n - 1$: We simply choose any one of the $2n - 1$ nodes (internal or external) in the given tree, say $x$, and replace it by either

![Equation (33): Replacing node x with a new internal node and leaf n](../../assets/vol4a/eq_7_2_1_6_33.png)

$$\bigl(\,\boxed{n},\ \bigcirc,\ x\,\bigr) \qquad\text{or}\qquad \bigl(\,x,\ \bigcirc,\ \boxed{n}\,\bigr)\,, \tag{33}$$

thus inserting a new internal node and a new leaf while moving $x$ and its descendants (if any) down one level.

For example, here's one way to construct a decorated tree of order 6:

![Equation (34): Constructing a decorated tree of order 6 step by step](../../assets/vol4a/eq_7_2_1_6_34.png)

$$\text{[Sequence of decorated trees of orders }0, 1, 2, 3, 4, 5, 6\text{]} \tag{34}$$

Notice that every decorated tree is obtained by this process in exactly one way, because the predecessor of each tree must be the tree we get by striking out the highest-numbered leaf. Therefore Rémy's construction produces decorated trees that are uniformly random; and if we ignore the external nodes, we get random binary trees of the ordinary, undecorated variety.

One appealing way to implement Rémy's procedure is to maintain a table of links $L_0 L_1 \dots L_{2n}$ where external (leaf) nodes have even numbers and internal (branch) nodes have odd numbers. The root is node $L_0$; the left and right children of branch node $2k - 1$ are respectively $L_{2k-1}$ and $L_{2k}$, for $1 \le k \le n$. Then the program is short and sweet:

<!-- [Vol. 4A | Book Page 457 | PDF Page 474] -->
<a id="page-457"></a>

**Algorithm R** (*Growing a random binary tree*). This algorithm constructs the linked representation $L_0 L_1 \dots L_{2N}$ of a uniformly random binary tree with $N$ internal nodes, using the conventions explained above.
- **R1.** [Initialize.] Set $n \leftarrow 0$ and $L_0 \leftarrow 0$.
- **R2.** [Done?] (At this point the links $L_0 L_1 \dots L_{2n}$ represent a random $n$-node binary tree.) Terminate the algorithm if $n = N$.
- **R3.** [Advance $n$.] Let $X$ be a random integer between $0$ and $4n + 1$, inclusive. Set $n \leftarrow n + 1$, $b \leftarrow X \bmod 2$, $k \leftarrow \lfloor X/2 \rfloor$, $L_{2n-b} \leftarrow 2n$, $L_{2n-1+b} \leftarrow L_k$, $L_k \leftarrow 2n - 1$, and return to R2. $\blacksquare$

#### \*Chains of subsets.

Now that we've got trees and parentheses firmly in mind, it's a good time to discuss the *Christmas tree pattern*,* which is a remarkable way to arrange the set of all $2^n$ bit strings of length $n$ into $\binom{n}{\lfloor n/2 \rfloor}$ rows and $n + 1$ columns, discovered by de Bruijn, van Ebbenhorst Tengbergen, and Kruyswijk [*Nieuw Archief voor Wiskunde* (2) **23** (1951), 191–193].

The Christmas tree pattern of order 1 is the single row '$0\ 1$'; and the pattern of order 2 is

$$\begin{array}{ccc}
 & 10 & \\
00 & 01 & 11
\end{array}\,. \tag{35}$$

In general we get the Christmas tree pattern of order $n + 1$ by taking every row '$\sigma_1\ \sigma_2\ \dots\ \sigma_s$' of the order-$n$ pattern and replacing it by the two rows

$$\begin{array}{ccccccc}
 & \sigma_2 0 & \dots & \sigma_s 0 & \\
\sigma_1 0 & \sigma_1 1 & \dots & \sigma_{s-1} 1 & \sigma_s 1
\end{array}\,. \tag{36}$$

(The first of these rows is omitted when $s = 1$.)

Proceeding in this way, we obtain for example the pattern of order 8 that appears in Table 4 on the next page. It is easy to verify by induction that
- i) Each of the $2^n$ bit strings appears exactly once in the pattern.
- ii) The bit strings with $k$ $1$s all appear in the same column.
- iii) Within each row, consecutive bit strings differ by changing a $0$ to a $1$.

If we think of the bit strings as representing subsets of $\{1, \dots, n\}$, with $1$-bits to indicate the members of a set, property (iii) says that each row represents a *chain* in which each subset is covered by its successor. In symbols, using the notation of Section 7.1.3, every row $\sigma_1\ \sigma_2\ \dots\ \sigma_s$ has the property that $\sigma_j \subseteq \sigma_{j+1}$ and $\nu(\sigma_{j+1}) = \nu(\sigma_j) + 1$ for $1 \le j < s$.

Properties (i) and (ii) tell us that there are exactly $\binom{n}{k}$ elements in column $k$, if we number the columns from $0$ to $n$. This observation, together with the fact that each row is centered among the columns, proves that the total number of rows is $\max_{0 \le k \le n} \binom{n}{k} = \binom{n}{\lfloor n/2 \rfloor}$, as claimed. Let us call this number $M_n$.

> \* This name was chosen for sentimental reasons, because the pattern has a general shape not unlike that of a festive tree, and because it was the subject of the author's ninth annual "Christmas Tree Lecture" at Stanford University in December 2002.

<!-- [Vol. 4A | Book Page 458 | PDF Page 475] -->
<a id="page-458"></a>

#### Table 4
THE CHRISTMAS TREE PATTERN OF ORDER 8

```text
                                    10101010
                           10101000 10101001 10101011
                                    10101100
                           10100100 10100101 10101101
                           10100010 10100110 10101110
                  10100000 10100001 10100011 10100111 10101111
                                    10110010
                           10110000 10110001 10110011
                                    10110100
                           10010100 10010101 10110101
                           10010010 10010110 10110110
                  10010000 10010001 10010011 10010111 10110111
                                    10111000
                           10011000 10011001 10111001
                           10001010 10011010 10111010
                  10001000 10001001 10001011 10011011 10111011
                           10001100 10011100 10111100
                  10000100 10000101 10001101 10011101 10111101
                  10000010 10000110 10001110 10011110 10111110
         10000000 10000001 10000011 10000111 10001111 10011111 10111111
                                    11001010
                           11001000 11001001 11001011
                                    11001100
                           11000100 11000101 11001101
                           11000010 11000110 11001110
                  11000000 11000001 11000011 11000111 11001111
                                    11010010
                           11010000 11010001 11010011
                                    11010100
                           01010100 01010101 11010101
                           01010010 01010110 11010110
                  01010000 01010001 01010011 01010111 11010111
                                    11011000
                           01011000 01011001 11011001
                           01001010 01011010 11011010
                  01001000 01001001 01001011 01011011 11011011
                           01001100 01011100 11011100
                  01000100 01000101 01001101 01011101 11011101
                  01000010 01000110 01001110 01011110 11011110
         01000000 01000001 01000011 01000111 01001111 01011111 11011111
                                    11100010
                           11100000 11100001 11100011
                                    11100100
                           01100100 01100101 11100101
                           01100010 01100110 11100110
                  01100000 01100001 01100011 01100111 11100111
                                    11101000
                           01101000 01101001 11101001
                           00101010 01101010 11101010
                  00101000 00101001 00101011 01101011 11101011
                           00101100 01101100 11101100
                  00100100 00100101 00101101 01101101 11101101
                  00100010 00100110 00101110 01101110 11101110
         00100000 00100001 00100011 00100111 00101111 01101111 11101111
                                    11110000
                           01110000 01110001 11110001
                           00110010 01110010 11110010
                  00110000 00110001 00110011 01110011 11110011
                           00110100 01110100 11110100
                  00010100 00010101 00110101 01110101 11110101
                  00010010 00010110 00110110 01110110 11110110
         00010000 00010001 00010011 00010111 00110111 01110111 11110111
                           00111000 01111000 11111000
                  00011000 00011001 00111001 01111001 11111001
                  00001010 00011010 00111010 01111010 11111010
         00001000 00001001 00001011 00011011 00111011 01111011 11111011
                  00001100 00011100 00111100 01111100 11111100
         00000100 00000101 00001101 00011101 00111101 01111101 11111101
         00000010 00000110 00001110 00011110 00111110 01111110 11111110
00000000 00000001 00000011 00000111 00001111 00011111 00111111 01111111 11111111
```

<!-- [Vol. 4A | Book Page 459 | PDF Page 476] -->
<a id="page-459"></a>

A set $C$ of bit strings is called a *clutter*, or an "antichain of subsets," if its bit strings are incomparable in the sense that $\sigma \not\subseteq \tau$ whenever $\sigma$ and $\tau$ are distinct elements of $C$. A famous theorem of Emanuel Sperner [*Math. Zeitschrift* **27** (1928), 544–548] asserts that no clutter on $\{1, \dots, n\}$ can have more than $M_n$ elements; and the Christmas tree pattern provides a simple proof, because no clutter can contain more than one element of each row.

Indeed, the Christmas tree pattern can be used to show that much more is true. Let's note first that exactly $\binom{n}{k} - \binom{n}{k-1}$ rows of length $n + 1 - 2k$ are present, for $0 \le k \le n/2$, because there are exactly $\binom{n}{k}$ elements in column $k$. For example, Table 4 has one row of length 9, namely the bottom row; it also has $\binom{8}{1} - \binom{8}{0} = 7$ rows of length 7, $\binom{8}{2} - \binom{8}{1} = 20$ rows of length 5, $\binom{8}{3} - \binom{8}{2} = 28$ of length 3, and $\binom{8}{4} - \binom{8}{3} = 14$ of length 1. Moreover, these numbers $\binom{n}{k} - \binom{n}{k-1}$ appear in the Catalan triangle $(22)$, because they're equal to $C_{k(n-k)}$ according to Eq. $(23)$.

Further study reveals that this Catalan connection is not simply a coincidence; nested parentheses are, in fact, the key to a deeper understanding of the Christmas tree pattern, because the theory of parentheses tells us where an arbitrary bit string fits into the array. Suppose we use the symbols $\mathtt{(}$ and $\mathtt{)}$ instead of $1$ and $0$, respectively. Any string of parentheses, nested or not, can be written uniquely in the form

$$\alpha_0\,\mathtt{)}\,\dots\,\alpha_{p-1}\,\mathtt{)}\,\alpha_p\,\mathtt{(}\,\alpha_{p+1}\,\dots\,\mathtt{(}\,\alpha_q \tag{37}$$

for some $p$ and $q$ with $0 \le p \le q$, where the substrings $\alpha_0, \dots, \alpha_q$ are properly nested and possibly empty; explicitly $p$ of the right parentheses and $q - p$ of the left parentheses are "free" in the sense that they have no mate. For example, the string

$$\mathtt{)\,\underbrace{((\,)\,)\,(\,)}}\,\mathtt{)\,\underbrace{(\,)}}\,\mathtt{)\,\,\,)\,\,\,)\,\,\,(\,\,\,(\,\,\,(\,\,\,(\,\,\,(\,\,\,\underbrace{(\,)}}\,\mathtt{(\,\underbrace{(\,)\,(\,)}}\,\mathtt{(\,\underbrace{((\,))}} \tag{38}$$

has $p = 5$, $q = 12$, $\alpha_0 = \epsilon$, $\alpha_1 = \mathtt{(())()}$, $\alpha_2 = \mathtt{()}$, $\alpha_3 = \epsilon, \dots, \alpha_{12} = \mathtt{(())}$. In general, the string $(37)$ is part of a chain of length $q + 1$,

$$\alpha_0\,\mathtt{)}\,\dots\,\alpha_{q-1}\,\mathtt{)}\,\alpha_q,\quad \alpha_0\,\mathtt{)}\,\dots\,\alpha_{q-2}\,\mathtt{)}\,\alpha_{q-1}\,\mathtt{(}\,\alpha_q,\quad \dots,\quad \alpha_0\,\mathtt{(}\,\alpha_1\,\dots\,\mathtt{(}\,\alpha_q, \tag{39}$$

in which we start with $q$ free $\mathtt{)}$s and change them one by one into free $\mathtt{(}$s. Every row of the Christmas tree pattern is obtained in exactly this manner, but using $1$ and $0$ instead of $\mathtt{(}$ and $\mathtt{)}$; for if the chain $\sigma_1\ \dots\ \sigma_s$ corresponds to the nested strings $\alpha_0, \dots, \alpha_{s-1}$, its successor chains in $(36)$ correspond respectively to $\alpha_0, \dots, \alpha_{s-3}, \alpha_{s-2}\mathtt{(}\alpha_{s-1}\mathtt{)}$ and to $\alpha_0, \dots, \alpha_{s-3}, \alpha_{s-2}, \alpha_{s-1}, \epsilon$. [See Curtis Greene and Daniel J. Kleitman, *J. Combinatorial Theory* **A20** (1976), 80–88.]

Notice furthermore that the rightmost elements in each row of the pattern—such as $10101010$, $10101011$, $10101100$, $10101101, \dots, 11111110$, $11111111$ in the case $n = 8$—are in lexicographic order. Thus, for example, the fourteen rows of length 1 in Table 4 correspond precisely to the fourteen strings of nested parentheses in Table 1. This observation makes it easy to generate the rows of Table 4 sequentially from bottom to top, with a method analogous to Algorithm P; see exercise 77.

<!-- [Vol. 4A | Book Page 460 | PDF Page 477] -->
<a id="page-460"></a>

Let $f(x_1, \dots, x_n)$ be any monotone Boolean function of $n$ variables. If $\sigma = a_1 \dots a_n$ is any bit string of length $n$, we can write $f(\sigma) = f(a_1, \dots, a_n)$ for convenience. Any row $\sigma_1\ \dots\ \sigma_s$ of the Christmas tree pattern forms a chain, so we have

$$0 \le f(\sigma_1) \le \dots \le f(\sigma_s) \le 1. \tag{40}$$

In other words, there is an index $t$ such that $f(\sigma_j) = 0$ for $j < t$ and $f(\sigma_j) = 1$ for $j \ge t$; we will know the value of $f(\sigma)$ for all $2^n$ bit strings $\sigma$ if we know the indices $t$ for each row of the pattern.

Georges Hansel [*Comptes Rendus Acad. Sci.* (A) **262** (Paris, 1966), 1088–1090] noticed that the Christmas tree pattern has another important property: If $\sigma_{j-1}$, $\sigma_j$, and $\sigma_{j+1}$ are three consecutive entries of any row, the bit string

$$\sigma'_j = \sigma_{j-1} \oplus \sigma_j \oplus \sigma_{j+1} \tag{41}$$

lies in a *previous* row. In fact, $\sigma'_j$ lies in the same column as $\sigma_j$, and it satisfies

$$\sigma_{j-1} \subseteq \sigma'_j \subseteq \sigma_{j+1}; \tag{42}$$

it is called the relative complement of $\sigma_j$ in the interval $(\sigma_{j-1} \mathrel{..} \sigma_{j+1})$. Hansel's observation is easy to prove by induction, because of the recursive rule $(36)$ that defines the Christmas tree pattern. He used it to show that we can deduce the values of $f(\sigma)$ for all $\sigma$ by actually evaluating the function at relatively few well-chosen places; for if we know the value of $f(\sigma'_j)$, we will know either $f(\sigma_{j-1})$ or $f(\sigma_{j+1})$ because of relation $(42)$.

**Algorithm H** (*Learning a monotone Boolean function*). Let $f(x_1, \dots, x_n)$ be a Boolean function that is nondecreasing in each Boolean variable, but otherwise unknown. Given a bit string $\sigma$ of length $n$, let $r(\sigma)$ be the number of the row in which $\sigma$ appears in the Christmas tree pattern, where $1 \le r(\sigma) \le M_n$. If $1 \le m \le M_n$, let $s(m)$ be the number of bit strings in row $m$; also let $\chi(m, k)$ be the bit string in column $k$ of that row, for $(n + 1 - s(m))/2 \le k \le (n - 1 + s(m))/2$. This algorithm determines the sequence of threshold values $t(1), t(2), \dots, t(M_n)$ such that

$$f(\sigma) = 1 \quad\Longleftrightarrow\quad \nu(\sigma) \ge t(r(\sigma)), \tag{43}$$

by evaluating $f$ at no more than two points per row.
- **H1.** [Loop on $m$.] Perform steps H2 through H4 for $m = 1, \dots, M_n$; then stop.
- **H2.** [Begin row $m$.] Set $a \leftarrow (n + 1 - s(m))/2$ and $z \leftarrow (n - 1 + s(m))/2$.
- **H3.** [Do a binary search.] If $z \le a + 1$, go to H4. Otherwise set $k \leftarrow \lfloor(a + z)/2\rfloor$, and

$$\sigma \leftarrow \chi(m, k - 1) \oplus \chi(m, k) \oplus \chi(m, k + 1). \tag{44}$$

  If $k \ge t(r(\sigma))$, set $z \leftarrow k$; otherwise set $a \leftarrow k$. Repeat step H3.
- **H4.** [Evaluate.] If $f(\chi(m, a)) = 1$, set $t(m) \leftarrow a$; otherwise, if $a = z$, set $t(m) \leftarrow a + 1$; otherwise set $t(m) \leftarrow z + 1 - f(\chi(m, z))$. $\blacksquare$

<!-- [Vol. 4A | Book Page 461 | PDF Page 478] -->
<a id="page-461"></a>

Hansel's algorithm is *optimum*, in the sense that it evaluates $f$ at the fewest possible points in the worst case. For if $f$ happens to be the threshold function

$$f(\sigma) = [\nu(\sigma) > n/2], \tag{45}$$

*any* valid algorithm that learns $f$ on the first $m$ rows of the Christmas tree pattern must evaluate $f(\sigma)$ in column $\lfloor n/2 \rfloor$ of each row, and in column $\lfloor n/2 \rfloor + 1$ of each row that has size greater than 1. Otherwise we could not distinguish $f$ from a function that differs from it only at an unexamined point. [See V. K. Korobkov, *Problemy Kibernetiki* **13** (1965), 5–28, Theorem 5.]

#### Oriented trees and forests.

Let's turn now to another kind of tree, in which the parent-child relationship is important but the order of children in each family is not. An *oriented forest* of $n$ nodes can be defined by a sequence of pointers $p_1 \dots p_n$, where $p_j$ is the parent of node $j$ (or $p_j = 0$ if $j$ is a root); the directed graph on vertices $\{0, 1, \dots, n\}$ with arcs $\{j \to p_j \mid 1 \le j \le n\}$ will have no oriented cycles. An *oriented tree* is an oriented forest with exactly one root. (See Section 2.3.4.2.) Every $n$-node oriented forest is equivalent to an $(n + 1)$-node oriented tree, because the root of that tree can be regarded as the parent of all the roots of the forest. We saw in Section 2.3.4.4 that there are $A_n$ oriented trees with $n$ nodes, where the first few values are

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 \\
A_n = & 1 & 1 & 2 & 4 & 9 & 20 & 48 & 115 & 286 & 719 & 1842 & 4766 & 12486 & 32973
\end{array}\,; \tag{46}$$

asymptotically, $A_n = c\alpha^n n^{-3/2} + O(\alpha^n n^{-5/2})$ where $\alpha \approx 2.9558$ and $c \approx 0.4399$. Thus, for example, only 9 of the 14 forests in Table 1 are distinct when we ignore the horizontal left-to-right ordering and consider only the vertical orientation.

Every oriented forest corresponds to a unique ordered forest if we sort the members of each family appropriately, using an ordering on trees introduced by H. I. Scoins [*Machine Intelligence* **3** (1968), 43–60]: Recall from $(11)$ that ordered forests can be characterized by their level codes $c_1 \dots c_n$, where node $j$ in preorder appears on level $c_j$. An ordered forest is called *canonical* if the level code sequences for the subtrees in each family are in nonincreasing lexicographic order. For example, the canonical forests in Table 1 are those whose level codes $c_1 c_2 c_3 c_4$ are $0000$, $0100$, $0101$, $0110$, $0111$, $0120$, $0121$, $0122$, and $0123$. The level sequence $0112$ is not canonical, because the subtrees of the root have respective level codes $1$ and $12$; the string $1$ is lexicographically less than $12$. We can readily verify by induction that *the canonical level codes are lexicographically largest, among all ways of reordering the subtrees of a given oriented forest.*

T. Beyer and S. M. Hedetniemi [*SICOMP* **9** (1980), 706–712] noticed that there is a remarkably simple way to generate oriented forests if we visit them in *decreasing* lexicographic order of the canonical level codes. Suppose $c_1 \dots c_n$ is canonical, where $c_k > 0$ and $c_{k+1} = \dots = c_n = 0$. The next smallest sequence is obtained by decreasing $c_k$, then increasing $c_{k+1} \dots c_n$ to the largest levels consistent with canonicity; and those levels are easy to compute. For if $j = p_k$ is the parent of node $k$, we have $c_j = c_k - 1 < c_l$ for $j < l \le k$, hence the levels $c_j \dots c_k$

<!-- [Vol. 4A | Book Page 462 | PDF Page 479] -->
<a id="page-462"></a>

represent the subtree currently rooted at node $j$. To get the largest sequence of levels less than $c_1 \dots c_n$ we therefore replace $c_k \dots c_n$ by the first $n + 1 - k$ elements of the infinite sequence $(c_j \dots c_{k-1})^\infty = c_j \dots c_{k-1} c_j \dots c_{k-1} c_j \dots\,$. (The effect is to remove $k$ from its current position as the rightmost child of $j$, then to append new subtrees that are siblings of $j$, by cloning $j$ and its descendants as often as possible. This cloning process may terminate in the midst of the sequence $c_j \dots c_{k-1}$, but that causes no difficulty because every prefix of a canonical level sequence is canonical.) For example, to obtain the successor of any sequence of canonical codes that ends with $2344343300000000$, we replace the final $300000000$ by $2344343234$.

**Algorithm O** (*Oriented forests*). This algorithm generates all oriented forests on $n$ nodes, by visiting all canonical $n$-node forests in decreasing lexicographic order of their level codes $c_1 \dots c_n$. The level codes are not computed explicitly, however; each canonical forest is represented directly by its sequence of parent pointers $p_1 \dots p_n$, in preorder of the nodes. To generate all oriented trees on $n + 1$ nodes, we can imagine that node 0 is the root.
- **O1.** [Initialize.] Set $p_k \leftarrow k - 1$ for $0 \le k \le n$. (In particular, this step makes $p_0$ nonzero, for use in termination testing; see step O4.)
- **O2.** [Visit.] Visit the forest represented by parent pointers $p_1 \dots p_n$.
- **O3.** [Easy case?] If $p_n > 0$, set $p_n \leftarrow p_{p_n}$ and return to step O2.
- **O4.** [Find $j$ and $k$.] Find the largest $k < n$ such that $p_k \ne 0$. Terminate the algorithm if $k = 0$; otherwise set $j \leftarrow p_k$ and $d \leftarrow k - j$.
- **O5.** [Clone.] If $p_{k-d} = p_j$, set $p_k \leftarrow p_j$; otherwise set $p_k \leftarrow p_{k-d} + d$. Return to step O2 if $k = n$; otherwise set $k \leftarrow k + 1$ and repeat this step. $\blacksquare$

As in other algorithms we've been seeing, the loops in steps O4 and O5 tend to be quite short; see exercise 88. Exercise 90 proves that slight changes to this algorithm suffice to generate all arrangements of edges that form *free* trees.

#### Spanning trees.

Now let's consider the minimal subgraphs that "span" a given graph. If $G$ is a connected graph on $n$ vertices, the *spanning trees* of $G$ are the subsets of $n - 1$ edges that contain no cycles; equivalently, they are the subsets of edges that form a free tree connecting all the vertices. Spanning trees are important in many applications, especially in the study of networks, so the problem of generating all spanning trees has been treated by many authors. In fact, systematic ways to list them all were developed early in the 20th century by Wilhelm Feussner [*Annalen der Physik* (4) **9** (1902), 1304–1329], long before anybody thought about generating other kinds of trees.

In the following discussion we will allow graphs to have any number of edges between two vertices; but we disallow loops from a vertex to itself, because self-loops cannot be part of a tree. Feussner's basic idea was very simple, yet eminently suited for calculation: If $e$ is any edge of $G$, a spanning tree either contains $e$ or it doesn't. Suppose $e$ joins vertex $u$ to vertex $v$, and suppose it is part of a spanning tree; then the other $n - 2$ edges of that tree span the graph

<!-- [Vol. 4A | Book Page 463 | PDF Page 480] -->
<a id="page-463"></a>

$G \mathbin{/} e$ that we obtain by regarding $u$ and $v$ as identical. In other words, the spanning trees that contain $e$ are essentially the same as the spanning trees of the contracted graph $G \mathbin{/} e$ that results when we shrink $e$ down to a single point. On the other hand the spanning trees that do *not* contain $e$ are spanning trees of the reduced graph $G \setminus e$ that results when we eliminate edge $e$. Symbolically, therefore, the set $S(G)$ of all spanning trees of $G$ satisfies

$$S(G) = e\,S(G \mathbin{/} e) \cup S(G \setminus e). \tag{47}$$

Malcolm J. Smith, in his Master's thesis at the University of Victoria (1997), introduced a nice way to carry out the recursion $(47)$ by finding all spanning trees in a "revolving-door Gray code" order: Each tree in his scheme is obtained from its predecessor by simply removing one edge and substituting another. Such orderings are not difficult to find, but the trick is to do the job efficiently.

The basic idea of Smith's algorithm is to generate $S(G)$ in such a way that the first spanning tree includes a given *near tree*, namely a set of $n - 2$ edges containing no cycle. This task is trivial if $n = 2$; we simply list all the edges. If $n > 2$ and if the given near tree is $\{e_1, \dots, e_{n-2}\}$, we proceed as follows: Assume that $G$ is connected; otherwise there are no spanning trees. Form $G \mathbin{/} e_1$ and append $e_1$ to each of its spanning trees, beginning with one that contains $\{e_2, \dots, e_{n-2}\}$; notice that $\{e_2, \dots, e_{n-2}\}$ is a near tree of $G \mathbin{/} e_1$, so this recursion makes sense. If the last spanning tree found in this way for $G \mathbin{/} e_1$ is $f_1 \dots f_{n-2}$, complete the task by listing all spanning trees for $G \setminus e_1$, beginning with one that contains the near tree $\{f_1, \dots, f_{n-2}\}$.

For example, suppose $G$ is the graph

![Equation (48): Graph G with 4 vertices and 5 edges](../../assets/vol4a/eq_7_2_1_6_48.png)

$$G = \text{[Graph on vertices }1,2,3,4\text{ with edges }p,q,r,s,t\text{]} \tag{48}$$

with four vertices and five edges $\{p, q, r, s, t\}$. Starting with the near tree $\{p, q\}$, Smith's procedure first forms the contracted graph

![Equation (49): Contracted graph G / p](../../assets/vol4a/eq_7_2_1_6_49.png)

$$G \mathbin{/} p = \text{[Graph on vertices }(1,2), 3, 4\text{ with edges }q,r,s,t\text{]} \tag{49}$$

and lists its spanning trees, beginning with one that contains $\{q\}$. This list might be $qs, qt, ts, tr, rs$; thus the trees $pqs, pqt, pts, ptr$, and $prs$ span $G$. The remaining task is to list the spanning trees of

![Equation (50): Reduced graph G \ p](../../assets/vol4a/eq_7_2_1_6_50.png)

$$G \setminus p = \text{[Graph on vertices }1,2,3,4\text{ with edges }q,r,s,t\text{]}\,, \tag{50}$$

starting with one that contains $\{r, s\}$; they are $rsq, rqt, qts$.

A detailed implementation of Smith's algorithm turns out to be quite instructive. As usual we represent the graph by letting two arcs $u \longrightarrow v$ and $v \longrightarrow u$ correspond to each edge $u \relbar v$, and we maintain lists of "arc nodes" to represent the arcs that leave each vertex. We'll need to shrink and unshrink the graph's

<!-- [Vol. 4A | Book Page 464 | PDF Page 481] -->
<a id="page-464"></a>

edges, so we will make these lists doubly linked. If $a$ points to an arc node that represents $u \longrightarrow v$, then

$$\begin{aligned}
a \oplus 1 &\text{ points to the "mate" of } a, \text{ which represents } v \longrightarrow u; \\
t_a &\text{ is the "tip" of } a, \text{ namely } v \text{ (hence } t_{a \oplus 1} = u\text{)}; \\
i_a &\text{ is an optional name that identifies this edge (and equals } i_{a \oplus 1}\text{)}; \\
n_a &\text{ points to the next element of } u\text{'s arc list}; \\
p_a &\text{ points to the previous element of } u\text{'s arc list}; \\
\text{and } l_a &\text{ is a link used for undeleting arcs as explained below.}
\end{aligned}$$

The vertices are represented by integers $\{1, \dots, n\}$; and arc number $v - 1$ is a header node for vertex $v$'s doubly linked arc list. A header node $a$ is recognizable by the fact that its tip, $t_a$, is 0. We let $d_v$ be the degree of vertex $v$. Thus, for example, the graph $(48)$ might be represented by $(d_1, d_2, d_3, d_4) = (2, 3, 3, 2)$ and by the following fourteen nodes of arc data:

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
a = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 \\
t_a = & 0 & 0 & 0 & 0 & 1 & 2 & 1 & 3 & 2 & 3 & 2 & 4 & 3 & 4 \\
i_a = & & & & & p & p & q & q & r & r & s & s & t & t \\
n_a = & 5 & 4 & 6 & 10 & 9 & 7 & 8 & 0 & 13 & 11 & 12 & 1 & 3 & 2 \\
p_a = & 7 & 11 & 13 & 12 & 1 & 0 & 2 & 5 & 6 & 4 & 3 & 9 & 10 & 8
\end{array}$$

The implicit recursion of Smith's algorithm can be controlled conveniently by using an array of arc pointers $a_1 \dots a_{n-1}$. At level $l$ of the process, arcs $a_1 \dots a_{l-1}$ denote edges that have been included in the current spanning tree; $a_l$ is ignored; and arcs $a_{l+1} \dots a_{n-1}$ denote edges of a near tree on the contracted graph $(\dots(G \mathbin{/} a_1)\dots) \mathbin{/} a_{l-1}$ that should be part of the next spanning tree visited.

There's also another array of arc pointers $s_1 \dots s_{n-2}$, representing stacks of arcs that have been temporarily removed from the current graph. The top element of the stack for level $l$ is $s_l$, and each arc $a$ links to its successor, $l_a$ (which is 0 at the bottom of the stack).

An edge whose removal would disconnect a connected graph is called a *bridge*. One of the key points in the algorithm that follows is the fact that we want to keep the current graph connected; therefore we don't set $G \leftarrow G \setminus e$ when $e$ is a bridge.

**Algorithm S** (*All spanning trees*). Given a connected graph represented with the data structures explained above, this algorithm visits all of its spanning trees.

A technique called "dancing links," which we will discuss extensively in Section 7.2.2.1, is used here to remove and restore items from and to doubly linked lists. The abbreviation "$\operatorname{delete}(a)$" in the steps below is shorthand for the pair of operations

$$n_{p_a} \leftarrow n_a, \quad p_{n_a} \leftarrow p_a; \tag{51}$$

similarly, "$\operatorname{undelete}(a)$" stands for

$$p_{n_a} \leftarrow a, \quad n_{p_a} \leftarrow a. \tag{52}$$

<!-- [Vol. 4A | Book Page 465 | PDF Page 482] -->
<a id="page-465"></a>

- **S1.** [Initialize.] Set $a_1 \dots a_{n-1}$ to a spanning tree of the graph. (See exercise 94.) Also set $x \leftarrow 0$, $l \leftarrow 1$, and $s_1 \leftarrow 0$. If $n = 2$, set $v \leftarrow 1$, $e \leftarrow n_0$, and go to S5.
- **S2.** [Enter level $l$.] Set $e \leftarrow a_{l+1}$, $u \leftarrow t_e$, and $v \leftarrow t_{e \oplus 1}$. If $d_u > d_v$, interchange $v \leftrightarrow u$ and set $e \leftarrow e \oplus 1$.
- **S3.** [Shrink $e$.] (Now we will make $u$ identical to $v$ by inserting $u$'s adjacency list into $v$'s. We also must delete all former edges between $u$ and $v$, including $e$ itself, because such edges would otherwise become loops. Deleted edges are linked together so that we can restore them later in step S7.) Set $k \leftarrow d_u + d_v$, $f \leftarrow n_{u-1}$, and $g \leftarrow 0$. While $t_f \ne 0$, do the following: If $t_f = v$, $\operatorname{delete}(f)$, $\operatorname{delete}(f \oplus 1)$, and set $k \leftarrow k - 2$, $l_f \leftarrow g$, $g \leftarrow f$; otherwise set $t_{f \oplus 1} \leftarrow v$. Then set $f \leftarrow n_f$ and repeat these operations until $t_f = 0$. Finally set $l_e \leftarrow g$, $d_v \leftarrow k$, $g \leftarrow v - 1$, $n_{p_f} \leftarrow n_g$, $p_{n_g} \leftarrow p_f$, $p_{n_f} \leftarrow g$, $n_g \leftarrow n_f$, and $a_l \leftarrow e$.
- **S4.** [Advance $l$.] Set $l \leftarrow l + 1$. If $l < n - 1$, set $s_l \leftarrow 0$ and return to S2. Otherwise set $e \leftarrow n_{v-1}$.
- **S5.** [Visit.] (The current graph now has only two vertices, one of which is $v$.) Set $a_{n-1} \leftarrow e$ and visit the spanning tree $a_1 \dots a_{n-1}$. (If $x = 0$, this is the first spanning tree to be visited; otherwise it differs from its predecessor by deleting $x$ and inserting $e$.) Set $x \leftarrow e$ and $e \leftarrow n_e$. Repeat step S5 if $t_e \ne 0$.
- **S6.** [Decrease $l$.] Set $l \leftarrow l - 1$. Terminate the algorithm if $l = 0$; otherwise set $e \leftarrow a_l$, $u \leftarrow t_e$, and $v \leftarrow t_{e \oplus 1}$.
- **S7.** [Unshrink $e$.] Set $f \leftarrow u - 1$, $g \leftarrow v - 1$, $n_g \leftarrow n_{p_f}$, $p_{n_g} \leftarrow g$, $n_{p_f} \leftarrow f$, $p_{n_f} \leftarrow f$, and $f \leftarrow p_f$. While $t_f \ne 0$, set $t_{f \oplus 1} \leftarrow u$ and $f \leftarrow p_f$. Then set $f \leftarrow l_e$, $k \leftarrow d_v$; while $f \ne 0$ set $k \leftarrow k + 2$, $\operatorname{undelete}(f \oplus 1)$, $\operatorname{undelete}(f)$, and set $f \leftarrow l_f$. Finally set $d_v \leftarrow k - d_u$.
- **S8.** [Test for bridge.] If $e$ is a bridge, go to S9. (See exercise 95 for one way to perform this test.) Otherwise set $x \leftarrow e$, $l_e \leftarrow s_l$, $s_l \leftarrow e$; $\operatorname{delete}(e)$ and $\operatorname{delete}(e \oplus 1)$. Set $d_u \leftarrow d_u - 1$, $d_v \leftarrow d_v - 1$, and go to S2.
- **S9.** [Undo level $l$ deletions.] Set $e \leftarrow s_l$. While $e \ne 0$, set $u \leftarrow t_e$, $v \leftarrow t_{e \oplus 1}$, $d_u \leftarrow d_u + 1$, $d_v \leftarrow d_v + 1$, $\operatorname{undelete}(e \oplus 1)$, $\operatorname{undelete}(e)$, and $e \leftarrow l_e$. Return to S6. $\blacksquare$

The reader is encouraged to play through the steps of this algorithm on a small graph such as $(48)$. Notice that a subtle case arises in steps S3 and S7, if $u$'s adjacency list happens to become empty. Notice also that several shortcuts would be possible, at the expense of a more complicated algorithm; we will discuss such improvements later in this section.

#### \*Series-parallel graphs.

The task of finding all spanning trees becomes especially simple when the given graph has a serial and/or parallel decomposition. A *series-parallel graph between $s$ and $t$* is a graph $G$ with two designated vertices, $s$ and $t$, whose edges can be built up recursively as follows: Either $G$ consists of a single edge, $s \relbar t$; or $G$ is a *serial superedge* consisting of $k \ge 2$ series-parallel subgraphs $G_j$ between $s_j$ and $t_j$, joined in series with $s = s_1$ and $t_j = s_{j+1}$ for

<!-- [Vol. 4A | Book Page 466 | PDF Page 483] -->
<a id="page-466"></a>

$1 \le j < k$ and $t_k = t$; or $G$ is a *parallel superedge* consisting of $k \ge 2$ series-parallel subgraphs $G_j$ between $s$ and $t$ joined in parallel. This decomposition is essentially unique, given $s$ and $t$, if we require that the subgraphs $G_j$ for serial superedges are not themselves serial superedges, and that the subgraphs $G_j$ for parallel superedges are not themselves parallel.

Any series-parallel graph can be represented conveniently as a tree, with no nodes of degree 1. The leaf nodes of this tree represent edges, and the branch nodes represent superedges, alternating between serial and parallel from level to level. For example, the tree

![Equation (53): Decomposition tree of a series-parallel graph](../../assets/vol4a/eq_7_2_1_6_53.png)

$$\text{[Tree with root }A\text{, children }a, B(b, C(c, d), e), D(f, g)\text{]} \tag{53}$$

corresponds to the series-parallel graphs and subgraphs

![Equation (54): Series-parallel graphs and subgraphs A, B, C, D](../../assets/vol4a/eq_7_2_1_6_54.png)

$$A = \text{[parallel: }a, B, D\text{]}, \quad B = \text{[serial: }b, C, e\text{]}, \quad C = \text{[parallel: }c, d\text{]}, \quad D = \text{[serial: }f, g\text{]}, \tag{54}$$

if the top node $A$ is taken to be parallel. Edges are named in $(54)$, but not vertices, because edges are of prime importance with respect to spanning trees.

Let's say that a *near tree* of a series-parallel graph between $s$ and $t$ is a set of $n - 2$ cycle-free edges that do not connect $s$ to $t$. The spanning trees and near trees of a series-parallel graph are easy to describe recursively, as follows: (1) A spanning tree of a serial superedge corresponds to spanning trees of all its principal subgraphs $G_j$; a near tree corresponds to spanning trees in all but one of the $G_j$, and a near tree in the other. (2) A near tree of a parallel superedge corresponds to near trees of all its principal subgraphs $G_j$; a spanning tree corresponds to near trees in all but one of the $G_j$, and a spanning tree in the other.

Rules (1) and (2) suggest the following data structures for listing the spanning trees and/or near trees of series-parallel graphs. Let $p$ point to a node in a tree like $(53)$. Then we define

$$\begin{aligned}
t_p &= 1 \text{ for serial superedges, } 0 \text{ otherwise (the "type" of } p\text{)}; \\
v_p &= 1 \text{ if we have a spanning tree for } p, \ 0 \text{ if we have a near tree}; \\
l_p &= \text{pointer to } p\text{'s leftmost child, or } 0 \text{ if } p \text{ is a leaf}; \\
r_p &= \text{pointer to } p\text{'s right sibling, wrapping around cyclically}; \\
d_p &= \text{pointer to a designated child of } p, \text{ or } 0 \text{ if } p \text{ is a leaf.}
\end{aligned}$$

If $q$ points to the rightmost child of $p$, its "right sibling" $r_q$ equals $l_p$. And if $q$ points to *any* child of $p$, rules (1) and (2) state that

$$v_q = \begin{cases}
v_p, & \text{if } q = d_p; \\
t_p, & \text{if } q \ne d_p.
\end{cases} \tag{55}$$

<!-- [Vol. 4A | Book Page 467 | PDF Page 484] -->
<a id="page-467"></a>

(For example, if $p$ is a branch node that represents a serial superedge, we must have $v_q = 1$ for all but one of $p$'s children; the only exception is the designated child $d_p$. Thus we must have a spanning tree for all of the subgraphs that were joined serially to form $p$, except for one designated subgraph in the case that we have a near tree for $p$.)

Given any setting of the designated-child pointers $d_p$, and given any value $0$ or $1$ for $v_p$ at the root of the tree, Eq. $(55)$ tells us how to propagate values down to all of the leaves. For example, if we set $v_A \leftarrow 1$ in the tree $(53)$, and if we designate the leftmost child of each branch node (so that $d_A = a$, $d_B = b$, $d_C = c$, and $d_D = f$), we find successively

$$v_a = 1,\ v_B = 0,\ v_b = 0,\ v_C = 1,\ v_c = 1,\ v_d = 0,\ v_e = 1,\ v_D = 0,\ v_f = 0,\ v_g = 1. \tag{56}$$

A leaf node $q$ is present in the spanning tree if and only if $v_q = 1$; hence $(56)$ specifies the spanning tree $aceg$ of the series-parallel graph $A$ in $(54)$.

For convenience, let's say that the *configs* of $p$ are its spanning trees if $v_p = 1$, its near trees if $v_p = 0$. We would like to generate all configs of the root. A branch node $p$ is called "easy" if $v_p = t_p$; that is, a serial node is easy if its configs are spanning trees, and a parallel node is easy if its configs are near trees. If $p$ is easy, its configs are the Cartesian product of the configs of its children, namely all $k$-tuples of the children's configs, varying independently; the designated child $d_p$ is immaterial in the easy case. But if $p$ is uneasy, its configs are the union of such Cartesian $k$-tuples, taken over all possible choices of $d_p$.

As luck would have it, easy nodes are relatively rare: At most one child of an uneasy node (namely the designated child) can be easy, and all children of an easy node are uneasy unless they are leaves.

Even so, the tree representation of a series-parallel graph makes the recursive generation of all its spanning trees and/or near trees quite straightforward and efficient. The operations of Algorithm S—shrinking and unshrinking, deleting and undeleting, bridge detection—are not needed when we deal with series-parallel graphs. Furthermore, exercise 99 shows that there is a pleasant way to obtain the spanning trees or near trees in a revolving-door Gray code order, by using focus pointers as in several algorithms that we've seen earlier.

#### \*Refinements of Algorithm S.

Although Algorithm S provides us with a simple and reasonably effective way to visit all spanning trees of a general graph, its author Malcolm Smith realized that the properties of series-parallel graphs can be used to make it even better. For example, if a graph has two or more edges that run between the same vertices $u$ and $v$, we can combine them into a superedge; the spanning trees of the original graph can then be obtained readily from those of the simpler, reduced graph. And if a graph has a vertex $v$ of degree 2, so that the only edges touching $v$ are $u \relbar v$ and $v \relbar w$, we can eliminate $v$ and replace those edges by a single superedge between $u$ and $w$. Furthermore, any vertex of degree 1 can effectively be eliminated, together with its adjacent edge, by simply including that edge in every spanning tree.

After the reductions in the preceding paragraph have been applied to a given graph $G$, we obtain a reduced graph $\hat{G}$ having no parallel edges and no vertices

<!-- [Vol. 4A | Book Page 468 | PDF Page 485] -->
<a id="page-468"></a>

of degrees 1 or 2, together with a set of $m \ge 0$ series-parallel graphs $S_1, \dots, S_m$, representing edges (or superedges) that must be included in all spanning trees of $G$. Every remaining edge $u \relbar v$ of $\hat{G}$ corresponds, in fact, to a series-parallel graph $S_{uv}$ between vertices $u$ and $v$. *The spanning trees of $G$ are then obtained as the union, taken over all spanning trees $T$ of $\hat{G}$, of the Cartesian product of the spanning trees of $S_1, \dots, S_m$ and the spanning trees of all $S_{uv}$ for edges $u \relbar v$ in $T$, together with the near trees of all $S_{uv}$ for edges $u \relbar v$ that are in $\hat{G}$ but not in $T$.* And all spanning trees $T$ of $\hat{G}$ can be obtained by using the strategy of Algorithm S.

In fact, when Algorithm S is extended in this way, its operations of replacing the current graph $G$ by $G \mathbin{/} e$ or $G \setminus e$ typically trigger further reductions, as new parallel edges appear or as the degree of a vertex drops below 3. Therefore it turns out that the "stopping state" of the implicit recursion in Algorithm S, namely the case when only two vertices are left (step S5), never actually arises: A reduced graph $\hat{G}$ either has only a single vertex and no edges, or it has at least four vertices and six edges.

The resulting algorithm retains the desirable revolving-door property of Algorithm S, and it is quite pretty (although about four times as long as the original); see exercise 100. Smith proved that it has the best possible asymptotic running time: If $G$ has $n$ vertices, $m$ edges, and $N$ spanning trees, the algorithm visits them all in $O(m + n + N)$ steps.

The performance of Algorithm S and of its souped-up version Algorithm $\text{S}'$ can best be appreciated by considering the number of memory accesses that those algorithms actually make when they generate the spanning trees of typical graphs, as shown in Table 5. The bottom line of that table corresponds to the graph $\textit{plane\_miles}(16, 0, 0, 1, 0, 0, 0)$ from the Stanford GraphBase, which serves as an "organic" antidote to the purely mathematical examples on the previous lines. The random multigraph on the penultimate line, also from the Stanford GraphBase, can be described more precisely by its official name $\textit{random\_graph}(16, 37, 1, 0, 0, 0, 0, 0, 0)$. Although the $4 \times 4$ torus is isomorphic to the 4-cube (see exercise 7.2.1.1–17), those isomorphic graphs yield slightly different running times because their vertices and edges are encountered differently when the algorithms are run.

In general we can say that Algorithm S is not too bad on small examples, except when the graph is quite sparse; but Algorithm $\text{S}'$ begins to shine when many spanning trees are present. Once Algorithm $\text{S}'$ gets warmed up, it tends to crank out a new tree after every 18 or 19 mems go by.

Table 5 also indicates that a mathematically-defined graph often has a surprisingly "round" number of spanning trees. For example, D. M. Cvetković [*Srpska Akademija Nauka, Matematicheski Institut* **11** (Belgrade: 1971), 135–141] discovered, among other things, that the $n$-cube has exactly

$$2^{2^n - n - 1}\,1^{\binom{n}{1}}\,2^{\binom{n}{2}}\dots n^{\binom{n}{n}} \tag{57}$$

of them. Exercises 104–109 explore some of the reasons why that happens.

<!-- [Vol. 4A | Book Page 469 | PDF Page 486] -->
<a id="page-469"></a>

#### Table 5
RUNNING TIME IN MEMS NEEDED TO GENERATE ALL SPANNING TREES

| | $m$ | $n$ | $N$ | Algorithm S | Algorithm $\text{S}'$ | $\mu$ per tree (S) | $\mu$ per tree ($\text{S}'$) |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: |
| path $P_{10}$ | 9 | 10 | 1 | $794\,\mu$ | $473\,\mu$ | $794.0$ | $473.0$ |
| path $P_{100}$ | 99 | 100 | 1 | $9{,}974\,\mu$ | $5{,}063\,\mu$ | $9974.0$ | $5063.0$ |
| cycle $C_{10}$ | 10 | 10 | 10 | $3{,}480\,\mu$ | $998\,\mu$ | $348.0$ | $99.8$ |
| cycle $C_{100}$ | 100 | 100 | 100 | $355{,}605\,\mu$ | $10{,}538\,\mu$ | $3556.1$ | $105.4$ |
| complete graph $K_4$ | 6 | 4 | 16 | $1{,}213\,\mu$ | $1{,}336\,\mu$ | $75.8$ | $83.5$ |
| complete graph $K_{10}$ | 45 | 10 | $100{,}000{,}000$ | $3{,}759.58\,\text{M}\mu$ | $1{,}860.95\,\text{M}\mu$ | $37.6$ | $18.6$ |
| complete bigraph $K_{5,5}$ | 25 | 10 | $390{,}625$ | $23.43\,\text{M}\mu$ | $8.88\,\text{M}\mu$ | $60.0$ | $22.7$ |
| $4 \times 4$ grid $P_4 \mathbin{\square} P_4$ | 24 | 16 | $100{,}352$ | $12.01\,\text{M}\mu$ | $1.87\,\text{M}\mu$ | $119.7$ | $18.7$ |
| $5 \times 5$ grid $P_5 \mathbin{\square} P_5$ | 40 | 25 | $557{,}568{,}000$ | $54.68\,\text{G}\mu$ | $10.20\,\text{G}\mu$ | $98.1$ | $18.3$ |
| $4 \times 4$ cylinder $P_4 \mathbin{\square} C_4$ | 28 | 16 | $2{,}558{,}976$ | $230.96\,\text{M}\mu$ | $49.09\,\text{M}\mu$ | $90.3$ | $19.2$ |
| $5 \times 5$ cylinder $P_5 \mathbin{\square} C_5$ | 45 | 25 | $38{,}720{,}000{,}000$ | $3{,}165.31\,\text{G}\mu$ | $711.69\,\text{G}\mu$ | $81.7$ | $18.4$ |
| $4 \times 4$ torus $C_4 \mathbin{\square} C_4$ | 32 | 16 | $42{,}467{,}328$ | $3{,}168.15\,\text{M}\mu$ | $823.08\,\text{M}\mu$ | $74.6$ | $19.4$ |
| 4-cube $P_2 \mathbin{\square} P_2 \mathbin{\square} P_2 \mathbin{\square} P_2$ | 32 | 16 | $42{,}467{,}328$ | $3{,}172.19\,\text{M}\mu$ | $823.38\,\text{M}\mu$ | $74.7$ | $19.4$ |
| random multigraph | 37 | 16 | $59{,}933{,}756$ | $3{,}818.19\,\text{M}\mu$ | $995.91\,\text{M}\mu$ | $63.7$ | $16.6$ |
| 16 cities | 37 | 16 | $179{,}678{,}881$ | $11{,}772.11\,\text{M}\mu$ | $3{,}267.43\,\text{M}\mu$ | $65.5$ | $18.2$ |

#### A general quasi-Gray code.

Let's close this section by discussing something completely different, yet still related to trees. Consider the following hybrid variants of the two standard ways to traverse a nonempty forest:

| Prepostorder traversal | Postpreorder traversal |
| :--- | :--- |
| Visit the root of the first tree | Traverse the subtrees of the first<br>$\quad$ tree, in prepostorder |
| Traverse the subtrees of the first<br>$\quad$ tree, in postpreorder | Visit the root of the first tree |
| Traverse the remaining trees,<br>$\quad$ in prepostorder | Traverse the remaining trees,<br>$\quad$ in postpreorder |

In the first case, every tree of the forest is traversed in prepostorder, with its root first; but the subtrees of those roots are traversed in postpreorder, with roots coming last. The second variant is similar but with 'pre' and 'post' interchanged. And in general, prepostorder visits roots first on every even-numbered level of the forest, but visits them last on the odd-numbered levels. For example, the forest in $(2)$ becomes

![Equation (58): Forest in (2) labeled in prepostorder](../../assets/vol4a/eq_7_2_1_6_58.png)

$$\text{[Forest of two trees with roots }\textcircled{\scriptsize\texttt{1}}\text{ and }\textcircled{\scriptsize\texttt{3}}\text{ labeled }1, \dots, 15\text{ in prepostorder]} \tag{58}$$

when we label its nodes in prepostorder.

<!-- [Vol. 4A | Book Page 470 | PDF Page 487] -->
<a id="page-470"></a>

Prepostorder and postpreorder are not merely curiosities; they're actually useful. The reason is that adjacent nodes, in either of these orders, are always near each other in the forest. For example, nodes $k$ and $k + 1$ are adjacent in $(58)$ for $k = 1, 4, 6, 8, 10, 13$; they are separated by only one node when $k = 3, 12, 14$; and they're three steps apart when $k = 2, 5, 7, 9, 11$ (if we imagine an invisible super-parent at the top of the forest). A moment's thought proves inductively that at most two nodes can possibly intervene between prepostorder neighbors or postpreorder neighbors—because $\operatorname{postpreorder}(F)$ always begins with the root of the first tree or its leftmost child, and $\operatorname{prepostorder}(F)$ always ends with the root of the last tree or its rightmost child.

Suppose we want to generate all combinatorial patterns of some kind, and we want to visit them in a Gray-code-like manner so that consecutive patterns are always "close" to each other. We can form, at least conceptually, the graph of all possible patterns $p$, with edges $p \relbar q$ for all pairs of patterns that are close to each other. The following theorem, due to Milan Sekanina [*Spisy Přírodovědecké Fakulty University v Brně*, No. 412 (1960), 137–140], proves that a pretty good Gray code is always possible, provided only that we can get from any pattern to any other in a sequence of short steps:

**Theorem S.** *The vertices of any connected graph can be listed in a cyclic order $(v_0, v_1, \dots, v_{n-1})$ so that the distance between $v_k$ and $v_{(k+1) \bmod n}$ is at most $3$, for $0 \le k < n$.*

*Proof.* Find a spanning tree in the graph, and traverse it in prepostorder. $\blacksquare$

Graph theorists traditionally say that the $k$th power of a graph $G$ is the graph $G^k$ whose vertices are those of $G$, with $u \relbar v$ in $G^k$ if and only if there's a path of length $k$ or less from $u$ to $v$ in $G$. Thus they can state Theorem S much more succinctly, when $n > 2$: *The cube of a connected graph is Hamiltonian.*

Prepostorder traversal is also useful when we want to visit the nodes of a tree in loopless fashion, with a bounded number of steps between stops:

**Algorithm Q** (*Prepostorder successor in a triply linked forest*). If $\mathtt{P}$ points to a node in a forest represented by links $\mathtt{PARENT}$, $\mathtt{CHILD}$, and $\mathtt{SIB}$, corresponding to each node's parent, leftmost child, and right sibling, this algorithm computes $\mathtt{P}$'s successor node, $\mathtt{Q}$, in prepostorder. We assume that we know the level $\mathtt{L}$ at which $\mathtt{P}$ appears in the forest; the value of $\mathtt{L}$ is updated to be the level of $\mathtt{Q}$. If $\mathtt{P}$ happens to be the final node in prepostorder, the algorithm sets $\mathtt{Q} \leftarrow \Lambda$ and $\mathtt{L} \leftarrow -1$.
- **Q1.** [Pre or post?] If $\mathtt{L}$ is even, go to step Q4.
- **Q2.** [Continue postpreorder.] Set $\mathtt{Q} \leftarrow \mathtt{SIB(P)}$. Go to Q6 if $\mathtt{Q} \ne \Lambda$.
- **Q3.** [Move up.] Set $\mathtt{P} \leftarrow \mathtt{PARENT(P)}$ and $\mathtt{L} \leftarrow \mathtt{L} - 1$. Go to Q7.
- **Q4.** [Continue prepostorder.] If $\mathtt{CHILD(P)} = \Lambda$, go to Q7.
- **Q5.** [Move down.] Set $\mathtt{Q} \leftarrow \mathtt{CHILD(P)}$ and $\mathtt{L} \leftarrow \mathtt{L} + 1$.
- **Q6.** [Move down if possible.] If $\mathtt{CHILD(Q)} \ne \Lambda$, set $\mathtt{Q} \leftarrow \mathtt{CHILD(Q)}$ and $\mathtt{L} \leftarrow \mathtt{L} + 1$. Terminate the algorithm.

<!-- [Vol. 4A | Book Page 471 | PDF Page 488] -->
<a id="page-471"></a>

- **Q7.** [Move right or up.] If $\mathtt{SIB(P)} \ne \Lambda$, set $\mathtt{Q} \leftarrow \mathtt{SIB(P)}$; otherwise set $\mathtt{Q} \leftarrow \mathtt{PARENT(P)}$ and $\mathtt{L} \leftarrow \mathtt{L} - 1$. Terminate the algorithm. $\blacksquare$

Notice that, as in Algorithm 2.4C, the link $\mathtt{PARENT(P)}$ is examined only if $\mathtt{SIB(P)} = \Lambda$. A complete traversal is really a worm walk around the forest, like $(3)$: The worm "sees" the nodes on even-numbered levels when it passes them on the left, and it sees the odd-level nodes when it passes them on the right.

### EXERCISES

**1.** [*15*] If a worm crawls around the binary tree $(4)$, how could it easily reconstruct the parentheses of $(1)$?

**2.** [*20*] (S. Zaks, 1980.) Modify Algorithm P so that it produces the combinations $z_1 z_2 \dots z_n$ of $(8)$ instead of the parenthesis strings $a_1 a_2 \dots a_{2n}$.

▶ **3.** [*23*] Prove that $(11)$ converts $z_1 z_2 \dots z_n$ to the inversion table $c_1 c_2 \dots c_n$.

**4.** [*20*] True or false: If the strings $a_1 \dots a_{2n}$ are generated in lexicographic order, so are the corresponding strings $d_1 \dots d_n$, $z_1 \dots z_n$, $p_1 \dots p_n$, and $c_1 \dots c_n$.

**5.** [*15*] What tables $d_1 \dots d_n$, $z_1 \dots z_n$, $p_1 \dots p_n$, and $c_1 \dots c_n$ correspond to the nested parenthesis string $(1)$?

▶ **6.** [*20*] What *matching* corresponds to $(1)$? (See the final column of Table 1.)

**7.** [*16*] (a) What is the state of the string $a_1 a_2 \dots a_{2n}$ when Algorithm P terminates? (b) What do the arrays $l_1 l_2 \dots l_n$ and $r_1 r_2 \dots r_n$ contain when Algorithm B terminates?

**8.** [*15*] What tables $l_1 \dots l_n$, $r_1 \dots r_n$, $e_1 \dots e_n$, and $s_1 \dots s_n$ correspond to the example forest $(2)$?

**9.** [*M20*] Show that the tables $c_1 \dots c_n$ and $s_1 \dots s_n$ are related by the law

$$c_k = [s_1 \ge k - 1] + [s_2 \ge k - 2] + \dots + [s_{k-1} \ge 1].$$

**10.** [*M20*] (*Worm walks.*) Given a string of nested parentheses $a_1 a_2 \dots a_{2n}$, let $w_j$ be the excess of left parentheses over right parentheses in $a_1 a_2 \dots a_j$, for $0 \le j \le 2n$. Prove that $w_0 + w_1 + \dots + w_{2n} = 2(c_1 + \dots + c_n) + n$.

**11.** [*11*] If $F$ is a forest, its *conjugate* $F^R$ is obtained by left-to-right mirror reflection. For example, the fourteen forests in Table 1 are

![Exercise 11(a): Fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_11a.png)

and their conjugates are respectively

![Exercise 11(b): Conjugates of the fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_11b.png)

as in the colex forests of Table 2. If $F$ corresponds to the nested parentheses $a_1 a_2 \dots a_{2n}$, what string of parentheses corresponds to $F^R$?

**12.** [*15*] If $F$ is a forest, its *transpose* $F^T$ is the forest whose binary tree is obtained by interchanging left and right links in the binary tree representing $F$. For example, the transposes of the fourteen forests in Table 1 are respectively

![Exercise 12: Transposes of the fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_12.png)

What is the transpose of the forest $(2)$?

**13.** [*20*] Continuing exercises 11 and 12, how do the preorder and postorder of a labeled forest $F$ relate to the preorder and postorder of (a) $F^R$? (b) $F^T$?

<!-- [Vol. 4A | Book Page 472 | PDF Page 489] -->
<a id="page-472"></a>

▶ **14.** [*21*] Find all labeled forests $F$ such that $F^{RT} = F^{TR}$.

**15.** [*20*] Suppose $B$ is the binary tree obtained from a forest $F$ by linking each node to its left sibling and its rightmost child, as in exercise 2.3.2–5 and the last column of Table 2. Let $F'$ be the forest that corresponds to $B$ in the normal way, via left-child and right-sibling links. Prove that $F' = F^{RT}$, in the notation of exercises 11 and 12.

**16.** [*20*] If $F$ and $G$ are forests, let $FG$ be the forest obtained by placing the trees of $F$ to the left of the trees of $G$; also let $F \mid G = (G^T F^T)^T$. Give an intuitive explanation of the operator $\mid$, and prove that it is associative.

**17.** [*M46*] Characterize all *unlabeled* forests $F$ such that $F^{RT} = F^{TR}$. (See exercise 14.)

**18.** [*30*] Two forests are said to be *cognate* if one can be obtained from the other by repeated operations of taking the conjugate and/or the transpose. The examples in exercises 11 and 12 show that all forests on 4 nodes belong to one of three cognate classes:

![Exercise 18: Three cognate classes of forests on 4 nodes](../../assets/vol4a/ex_7_2_1_6_18.png)

Study the set of all forests with 15 nodes. How many equivalence classes of cognate forests do they form? What is the largest class? What is the smallest class? What is the size of the class containing $(2)$?

**19.** [*28*] Let $F_1, F_2, \dots, F_N$ be the sequence of unlabeled forests that correspond to the nested parentheses generated by Algorithm P, and let $G_1, G_2, \dots, G_N$ be the sequence of unlabeled forests that correspond to the binary trees generated by Algorithm B. Prove that $G_k = F_k^{RTR}$, in the notation of exercises 11 and 12. (The forest $F^{RTR}$ is called the *dual* of $F$; it is denoted by $F^D$ in several exercises below.)

**20.** [*25*] Recall from Section 2.3 that the *degree* of a node in a tree is the number of children it has, and that an extended binary tree is characterized by the property that every node has degree either 0 or 2. In the extended binary tree $(4)$, the sequence of node degrees is $2200222002220220002002202200000$ in preorder; this string of $0$s and $2$s is identical to the sequence of parentheses in $(1)$, except that each '$\mathtt{(}$' has been replaced by $2$, each '$\mathtt{)}$' has been replaced by $0$, and an additional $0$ has been appended.
- a) Prove that a sequence of nonnegative integers $b_1 b_2 \dots b_N$ is the preorder degree sequence of a forest if and only if it satisfies the following property for $1 \le k \le N$:

$$b_1 + b_2 + \dots + b_k + f > k \qquad \text{if and only if} \qquad k < N.$$

  Here $f = N - b_1 - b_2 - \dots - b_N$ is the number of trees in the forest.
- b) Recall from exercise 2.3.4.5–6 that an *extended ternary tree* is characterized by the property that every node has degree 0 or 3; an extended ternary tree with $n$ internal nodes has $2n + 1$ external nodes, hence $N = 3n + 1$ nodes altogether. Design an algorithm to generate all ternary trees with $n$ internal nodes, by generating the associated sequences $b_1 b_2 \dots b_N$ in lexicographic order.

▶ **21.** [*26*] (S. Zaks and D. Richards, 1979.) Continuing exercise 20, explain how to generate the preorder degree sequences of all forests that have $N = n_0 + \dots + n_t$ nodes, with exactly $n_j$ nodes of degree $j$. *Example:* When $n_0 = 4$, $n_1 = n_2 = n_3 = 1$, and $t = 3$, and the valid sequences $b_1 b_2 b_3 b_4 b_5 b_6 b_7$ are

$$\begin{aligned}
&1203000, 1230000, 1300200, 1302000, 1320000, 2013000, 2030010, 2030100, 2031000, 2103000, \\
&2130000, 2300010, 2300100, 2301000, 2310000, 3001200, 3002010, 3002100, 3010200, 3012000, \\
&3020010, 3020100, 3021000, 3100200, 3102000, 3120000, 3200010, 3200100, 3201000, 3210000.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 473 | PDF Page 490] -->
<a id="page-473"></a>

▶ **22.** [*30*] (J. Korsh, 2004.) As an alternative to Algorithm B, show that binary trees can also be generated directly and efficiently in linked form if we produce them in *colex* order of the numbers $d_1 \dots d_{n-1}$ defined in $(9)$. (The actual values of $d_1 \dots d_{n-1}$ should not be computed explicitly; but the links $l_1 \dots l_n$ and $r_1 \dots r_n$ should be manipulated in such a way that we get the binary trees corresponding successively to $d_1 d_2 \dots d_{n-1} = 000\dots 0$, $100\dots 0$, $010\dots 0$, $110\dots 0$, $020\dots 0$, $001\dots 0, \dots, 000\dots(n-1)$.)

▶ **23.** [*25*] (a) What is the last string visited by Algorithm N? (b) What is the last binary tree or forest visited by Algorithm L? *Hint:* See exercise 40 below.

**24.** [*22*] Using the notation of Table 3, what sequences $l_0 l_1 \dots l_{15}$, $r_1 \dots r_{15}$, $k_1 \dots k_{15}$, $q_1 \dots q_{15}$, and $u_1 \dots u_{15}$ correspond to the binary tree $(4)$ and the forest $(2)$?

▶ **25.** [*30*] (*Pruning and grafting.*) Representing binary trees as in Algorithm B, design an algorithm that visits all link tables $l_1 \dots l_n$ and $r_1 \dots r_n$ in such a way that, between visits, exactly one link changes from $j$ to $0$ and another from $0$ to $j$, for some index $j$. (In other words, every step removes some subtree $j$ from the binary tree and places it elsewhere, preserving preorder.)

**26.** [*M31*] (*The Kreweras lattice.*) Let $F$ and $F'$ be $n$-node forests with their nodes numbered $1$ to $n$ in preorder. We write $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ ("$F$ coalesces $F'$") if $j$ and $k$ are siblings in $F$ whenever they are siblings in $F'$, for $1 \le j < k \le n$. Figure 60 illustrates this partial ordering in the case $n = 4$; each forest is encoded by the sequence $c_1 \dots c_n$ of $(10)$ and $(11)$, which specifies the depth of each node. (With this encoding, $j$ and $k$ are siblings if and only if $c_j = c_k \le c_{j+1}, \dots, c_{k-1}$.)

![Fig. 60. The Kreweras lattice of order 4. Each forest is represented by its sequence of node depths c_1 c_2 c_3 c_4 in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_60.png)

- a) Let $\Pi$ be a partition of $\{1, \dots, n\}$. Show that there exists a forest $F$, with nodes labeled $(1, \dots, n)$ in preorder and with

$$j \equiv k \text{ (modulo }\Pi\text{)} \iff j \text{ is a sibling of } k \text{ in } F,$$

  if and only if $\Pi$ satisfies the *noncrossing* property

$$i < j < k < l \text{ and } i \equiv k \text{ and } j \equiv l \text{ (modulo }\Pi\text{)} \quad\text{implies}\quad i \equiv j \equiv k \equiv l \text{ (modulo }\Pi\text{)}.$$

- b) Given any two $n$-node forests $F$ and $F'$, explain how to compute their least upper bound $F \mathbin{\underline{\vee}} F'$, the element such that $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$ and $F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$ if and only if $F \mathbin{\underline{\vee}} F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$.
- c) When does $F'$ cover $F$ with respect to the relation $\mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}}$? (See exercise 7.2.1.4–55.)
- d) Show that if $F'$ covers $F$, it has exactly one less leaf than $F$.
- e) How many forests cover $F$, when node $k$ has $e_k$ children for $1 \le k \le n$?
- f) Using the definition of duality in exercise 19, what is the dual of the forest $(2)$?

<!-- [Vol. 4A | Book Page 474 | PDF Page 491] -->
<a id="page-474"></a>

- g) Prove that $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ holds if and only if $F'^D \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F^D$. (Because of this property, dual elements have been placed symmetrically about the center of Fig. 60.)
- h) Given any two $n$-node forests $F$ and $F'$, explain how to compute their greatest lower bound $F \mathbin{\overline{\wedge}} F'$; that is, $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F$ and $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ if and only if $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F \mathbin{\overline{\wedge}} F'$.
- i) Does this lattice satisfy a semimodular law analogous to exercise 7.2.1.5–12(f)?

▶ **27.** [*M33*] (*The Tamari lattice.*) Continuing exercise 26, let us write $F \dashv F'$ if the $j$th node in preorder has at least as many descendants in $F'$ as it does in $F$, for all $j$. In other words, if $F$ and $F'$ are characterized by their scope sequences $s_1 \dots s_n$ and $s'_1 \dots s'_n$ as in Table 2, we have $F \dashv F'$ if and only $s_j \le s'_j$ for $1 \le j \le n$. (See Fig. 61.)

![Fig. 61. The Tamari lattice of order 4. Each forest is represented by its sequences of (a) node depths and (b) descendant counts, in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_61.png)

- a) Show that the scope coordinates $\min(s_1, s'_1)\min(s_2, s'_2)\dots\min(s_n, s'_n)$ define a forest that is the greatest lower bound of $F$ and $F'$. (We denote it by $F \perp F'$.) *Hint:* Prove that $s_1 \dots s_n$ corresponds to a forest if and only if $0 \le k \le s_j$ implies $s_{j+k} + k \le s_j$, for $0 \le j \le n$, if we define $s_0 = n$.
- b) When does $F'$ cover $F$ in this partial ordering?
- c) Prove that $F \dashv F'$ if and only if $F'^D \dashv F^D$. (Compare with exercise 26(g).)
- d) Explain how to compute a least upper bound, $F \top F'$, given $F$ and $F'$.
- e) Prove that $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ in the Kreweras lattice implies $F \dashv F'$ in the Tamari lattice.
- f) True or false: $F \mathbin{\overline{\wedge}} F' \dashv F \perp F'$.
- g) True or false: $F \mathbin{\underline{\vee}} F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F \top F'$.
- h) What are the longest and shortest paths from the top of the Tamari lattice to the bottom, when each forest of the path covers its successor? (Such paths are called *maximal chains* in the lattice; compare with exercise 7.2.1.4–55(h).)

**28.** [*M26*] (*The Stanley lattice.*) Continuing exercises 26 and 27, let us define yet another partial ordering on $n$-node forests, saying that $F \subseteq F'$ whenever the depth coordinates $c_1 \dots c_n$ and $c'_1 \dots c'_n$ satisfy $c_j \le c'_j$ for $1 \le j \le n$. (See Fig. 62.)
- a) Prove that this partial ordering is a lattice, by explaining how to compute the greatest lower bound $F \cap F'$ and least upper bound $F \cup F'$ of any two given forests.
- b) Show that Stanley's lattice satisfies the distributive laws

$$F \cap (G \cup H) = (F \cap G) \cup (F \cap H), \qquad F \cup (G \cap H) = (F \cup G) \cap (F \cup H).$$

<!-- [Vol. 4A | Book Page 475 | PDF Page 492] -->
<a id="page-475"></a>

![Fig. 62. The Stanley lattice of order 4. Each forest is represented by its sequence of node depths in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_62.png)

- c) When does $F'$ cover $F$ in this lattice?
- d) True or false: $F \subseteq G$ if and only if $F^R \subseteq G^R$.
- e) Prove that $F \subseteq F'$ in the Stanley lattice whenever $F \dashv F'$ in the Tamari lattice.

**29.** [*HM31*] The covering graph of a Tamari lattice is sometimes known as an "associahedron," because of its connection with the associative law $(14)$, proved in exercise 27(b). The associahedron of order 4, depicted in Fig. 61, looks like it has three square faces and six faces that are regular pentagons. (Compare with Fig. 43 in exercise 7.2.1.2–60, which shows the "permutahedron" of order 4, a well-known Archimedean solid.) Why doesn't Fig. 61 show up in classical lists of uniform polyhedra?

**30.** [*M26*] The *footprint* of a forest is the bit string $f_1 \dots f_n$ defined by

$$f_j = [\text{node } j \text{ in preorder is not a leaf}].$$

- a) If $F$ has footprint $f_1 \dots f_n$, what is the footprint of $F^D$? (See exercise 27.)
- b) How many forests have the footprint $10101101111110000101010001011000$?
- c) Prove that $f_j = [d_j = 0]$, for $1 \le j < n$, in the notation of $(6)$.
- d) Two elements of a lattice are called *complementary* if their greatest lower bound is the bottom element while their least upper bound is the top element. Show that $F$ and $F'$ are complementary in the Tamari lattice if and only if their footprints are complementary, in the sense that $f'_1 \dots f'_{n-1} = \bar{f}_1 \dots \bar{f}_{n-1}$.

▶ **31.** [*M28*] A binary tree with $n$ internal nodes is called *degenerate* if it has height $n - 1$.
- a) How many $n$-node binary trees are degenerate?
- b) We've seen in Tables 1, 2, and 3 that binary trees and forests can be encoded by various $n$-tuples of numbers. For each of the encodings $c_1 \dots c_n$, $d_1 \dots d_n$, $e_1 \dots e_n$, $k_1 \dots k_n$, $p_1 \dots p_n$, $s_1 \dots s_n$, $u_1 \dots u_n$, and $z_1 \dots z_n$, explain how to see at a glance if the corresponding binary tree is degenerate.
- c) True or false: If $F$ is degenerate, so is $F^D$.
- d) Prove that if $F$ and $F'$ are degenerate, so are $F \mathbin{\overline{\wedge}} F' = F \perp F'$ and $F \mathbin{\underline{\vee}} F' = F \top F'$.

▶ **32.** [*M30*] Prove that if $F \dashv F'$, there is a forest $F''$ such that for all $G$ we have

$$F' \perp G = F \quad\text{if and only if}\quad F \dashv G \dashv F''.$$

Consequently the *semidistributive laws* hold in the Tamari lattice:

$$\begin{aligned}
F \perp G &= F \perp H \quad\text{implies}\quad F \perp (G \top H) = F \perp G; \\
F \top G &= F \top H \quad\text{implies}\quad F \top (G \perp H) = F \top G.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 476 | PDF Page 493] -->
<a id="page-476"></a>

▶ **33.** [*M27*] (*Permutation representation of trees.*) Let $\sigma$ be the cycle $(1\ 2\ \dots\ n)$.
- a) Given any binary tree whose nodes are numbered $1$ to $n$ in symmetric order, prove that there is a unique permutation $\lambda$ of $\{1, \dots, n\}$ such that, for $1 \le k \le n$,

$$\mathtt{LLINK}[k] = \begin{cases}
k\lambda, & \text{if } k\lambda < k; \\
0, & \text{otherwise};
\end{cases} \qquad \mathtt{RLINK}[k] = \begin{cases}
k\sigma\lambda, & \text{if } k\sigma\lambda > k; \\
0, & \text{otherwise}.
\end{cases}$$

  Thus $\lambda$ neatly packs $2n$ link fields into a single $n$-element array.
- b) Show that this permutation $\lambda$ is particularly easy to describe in cycle form when the binary tree is the left-sibling/right-child representation of a forest $F$. What is the cycle form of $\lambda(F)$ when $F$ is the forest in $(2)$?
- c) Find a simple relation between $\lambda(F)$ and the dual permutation $\lambda(F^D)$.
- d) Prove that, in exercise 26, $F'$ covers $F$ if and only if $\lambda(F') = (j\ k)\,\lambda(F)$, where $j$ and $k$ are siblings in $F$.
- e) Consequently the number of maximal chains in the Kreweras lattice of order $n$ is the number of ways to factor an $n$-cycle as a product of $n - 1$ transpositions. Evaluate this number. *Hint:* See Eq. 1.2.6–(16).

**34.** [*M25*] (R. P. Stanley.) Show that the number of maximal chains in the Stanley lattice of order $n$ is $(n(n - 1)/2)! / (1^{n-1} 3^{n-2} \dots (2n - 5)^2 (2n - 3)^1)$.

**35.** [*HM37*] (D. B. Tyler and D. R. Hickerson.) Explain why the denominators of the asymptotic formula $(16)$ are all powers of 2.

▶ **36.** [*M25*] Analyze the ternary tree generation algorithm of exercise 20(b). *Hint:* There are $(2n + 1)^{-1}\binom{3n}{n}$ ternary trees with $n$ internal nodes, by exercise 2.3.4.4–11.

▶ **37.** [*M40*] Analyze the Zaks–Richards algorithm for generating all trees with a given distribution $n_0, n_1, n_2, \dots, n_t$ of degrees (exercise 21). *Hint:* See exercise 2.3.4.4–32.

**38.** [*M22*] What is the total number of memory references performed by Algorithm L, as a function of $n$?

**39.** [*22*] Prove formula $(23)$ by showing that the elements of $A_{pq}$ in $(5)$ correspond to Young tableaux with two rows.

**40.** [*M22*] (a) Prove that $C_{pq}$ is odd if and only if $p \mathbin{\&} (q + 1) = 0$, in the sense that the binary representations of $p$ and $q + 1$ have no bits in common. (b) Therefore $C_n$ is odd if and only if $n + 1$ is a power of 2.

**41.** [*M21*] Show that the ballot numbers have a simple generating function $\sum C_{pq} w^p z^q$.

▶ **42.** [*M22*] How many unlabeled forests with $n$ nodes are (a) self-conjugate? (b) self-transpose? (c) self-dual? (See exercises 11, 12, 19, and 26.)

**43.** [*M21*] Express $C_{pq}$ in terms of the Catalan numbers $\langle C_0, C_1, C_2, \dots \rangle$, aiming for a formula that is simple when $q - p$ is small. (For example, $C_{(q-2)q} = C_q - C_{q-1}$.)

▶ **44.** [*M27*] Prove that Algorithm B makes only $8\frac{2}{3} + O(n^{-1})$ references to memory per binary tree visited.

**45.** [*M26*] Analyze the memory references made by the algorithm in exercise 22. How does it compare to Algorithm B?

**46.** [*M30*] (*Generalized Catalan numbers.*) Generalize $(21)$ by defining

$$C_{pq}(x) = C_{p(q-1)}(x) + x^{q-p} C_{(p-1)q}(x), \quad \text{if } 0 \le p \le q \ne 0; \qquad C_{00}(x) = 1;$$

and $C_{pq}(x) = 0$ if $p < 0$ or $p > q$; thus $C_{pq} = C_{pq}(1)$. Also let $C_n(x) = C_{nn}(x)$, so that

$$\langle C_0(x), C_1(x), \dots \rangle = \langle 1, 1, 1 + x, 1 + 2x + x^2 + x^3, 1 + 3x + 3x^2 + 3x^3 + 2x^4 + x^5 + x^6, \dots \rangle.$$

<!-- [Vol. 4A | Book Page 477 | PDF Page 494] -->
<a id="page-477"></a>

- a) Show that $[x^k]\,C_{pq}(x)$ is the number of paths from $\textcircled{\scriptsize$pq$}$ to $\textcircled{\scriptsize 00}$ in $(28)$ that have area $k$, where the "area" of a path is the number of rectangular cells above it. (Thus an L-shaped path has the maximum possible area, $p(q - p) + \binom{p}{2}$.)
- b) Prove that $C_n(x) = \sum_F x^{c_1 + \dots + c_n} = \sum_F x^{\text{internal path length}(F)}$, summed over all $n$-node forests $F$.
- c) If $C(x, z) = \sum_{n=0}^\infty C_n(x) z^n$, show that $C(x, z) = 1 + zC(x, z)C(x, xz)$.
- d) Furthermore, $C(x, z)C(x, xz)\dots C(x, x^r z) = \sum_{p=0}^\infty C_{p(p+r)}(x) z^p$.

**47.** [*M27*] Continuing the previous exercise, generalize the identity $(27)$.

**48.** [*M28*] (F. Ruskey and A. Proskurowski.) Evaluate $C_{pq}(x)$ when $x = -1$, and use this result to show that no "perfect" Gray code for nested parentheses is possible when $n \ge 5$ is odd.

**49.** [*17*] What is the lexicographically millionth string of 15 nested parenthesis pairs?

**50.** [*20*] Design the inverse of Algorithm U: Given a string $a_1 \dots a_{2n}$ of nested parentheses, determine its rank $N - 1$ in lexicographic order. What is the rank of $(1)$?

**51.** [*M22*] Let $\bar{z}_1 \bar{z}_2 \dots \bar{z}_n$ be the complement of $z_1 z_2 \dots z_n$ with respect to $2n$; in other words, $\bar{z}_j = 2n - z_j$, where $z_j$ is defined in $(8)$. Show that if $\bar{z}_1 \bar{z}_2 \dots \bar{z}_n$ is the $(N + 1)$st $n$-combination of $\{0, 1, \dots, 2n - 1\}$ generated by Algorithm 7.2.1.3L, then $z_1 z_2 \dots z_n$ is the $(N - \kappa_n N + 1)$st $n$-combination of $\{1, 2, \dots, 2n\}$ generated by the algorithm of exercise 2. (Here $\kappa_n$ denotes the $n$th Kruskal function, defined in 7.2.1.3–(60).)

**52.** [*M23*] Find the mean and variance of the quantity $d_n$ in Table 1, when nested parentheses $a_1 \dots a_{2n}$ are chosen at random.

**53.** [*M28*] Let $X$ be the distance from the root of an extended binary tree to the leftmost external node. (a) What is the expected value of $X$, when all binary trees with $n$ nodes are equally likely? (b) What is the expected value of $X$ in a random *binary search tree*, constructed by Algorithm 6.2.2T from a random permutation $K_1 \dots K_n$? (c) What is the expected value of $X$ in a random *degenerate* binary tree, in the sense of exercise 31? (d) What is the expected value of $2^X$ in all three cases?

**54.** [*HM29*] What are the mean and variance of $c_1 + \dots + c_n$? (See exercise 46.)

**55.** [*HM33*] Evaluate $C'_{pq}(1)$, the total area of all the paths in exercise 46(a).

**56.** [*M23*] (Renzo Sprugnoli, 1990.) Prove the summation formula

$$\sum_{k=0}^{m-1} C_k C_{n-1-k} = \frac{1}{2}C_n + \frac{2m - n}{2n(n + 1)}\binom{2m}{m}\binom{2n - 2m}{n - m}, \qquad \text{for } 0 \le m \le n.$$

**57.** [*M28*] Express the sums $S_p(a, b) = \sum_{k \ge 0} \binom{2a}{a-k}\binom{2b}{b-k} k^p$ in closed form for $p = 0$, $1$, $2$, $3$, and use these formulas to prove $(30)$.

**58.** [*HM34*] Let $t_{lmn}$ be the number of $n$-node binary trees in which external node $m$ appears at level $l$ when the external nodes are numbered from $0$ to $n$ in symmetric order. Also let $t_{mn} = \sum_{l=1}^n l t_{lmn}$, so that $t_{mn}/C_n$ is the average level of external node $m$; and let $t(w, z)$ be the super generating function

$$\sum_{m,n} t_{mn} w^m z^n = (1 + w)z + (3 + 4w + 3w^2)z^2 + (9 + 13w + 13w^2 + 9w^3)z^3 + \dots\,.$$

Prove that $t(w, z) = (C(z) - wC(wz))/(1 - w) - 1 + zC(z)t(w, z) + wzC(wz)t(w, z)$, and deduce a simple formula for the numbers $t_{mn}$.

<!-- [Vol. 4A | Book Page 478 | PDF Page 495] -->
<a id="page-478"></a>

**59.** [*HM29*] Similarly, let $T_{lmn}$ count all $n$-node binary trees in which *internal* node $m$ appears at level $l$. Find a simple formula for $T_{mn} = \sum_{l=1}^n l T_{lmn}$.

▶ **60.** [*M26*] (*Balanced strings.*) A string $\alpha$ of nested parentheses is *atomic* if it has the form $\mathtt{(}\alpha'\mathtt{)}$ where $\alpha'$ is nested; every nested string can be represented uniquely as a product of atoms $\alpha_1 \dots \alpha_r$. A string with equal numbers of left and right parentheses is called *balanced*; every balanced string can be represented uniquely as $\beta_1 \dots \beta_r$ where each $\beta_j$ is either an atom or a *co-atom* (the reverse of an atom). The *defect* of a balanced string is half the length of its co-atoms. For example, the balanced string

$$\mathtt{\underbrace{((\,)\,)}_{\alpha_1}\,\underbrace{)\,((\,)\,)\,(\,}_{\alpha_2^R}\,\underbrace{)\,)\,(\,(}_{\alpha_3^R}\,\underbrace{)\,(\,((\,)\,)}_{\alpha_4^R}\,\underbrace{)\,((\,)\,)}_{\alpha_5^R}\,\underbrace{(\,)\,}_{\alpha_6}\,\underbrace{)\,(\,}_{\alpha_7^R}\,\underbrace{(\,)\,}_{\alpha_8}}$$

has the factored form $\beta_1 \beta_2 \beta_3 \beta_4 \beta_5 \beta_6 \beta_7 \beta_8 = \alpha_1 \alpha_2^R \alpha_3 \alpha_4^R \alpha_5^R \alpha_6 \alpha_7^R \alpha_8$, with four atoms and four co-atoms; its defect is $|\alpha_2 \alpha_4 \alpha_5 \alpha_7|/2 = 9$.
- a) Prove that the defect of a balanced string is the number of indices $k$ for which the $k$th right parenthesis *precedes* the $k$th left parenthesis.
- b) If $\beta_1 \dots \beta_r$ is balanced, we can map it into a nested string by simply reversing its co-atoms. But the following mapping is more interesting, because it produces unbiased (uniformly random) nested strings from unbiased balanced strings: Let there be $s$ co-atoms $\beta_{i_1} = \alpha_{i_1}^R, \dots, \beta_{i_s} = \alpha_{i_s}^R$. Replace each co-atom by $\mathtt{(}$; then append the string $\mathtt{)}\alpha'_{i_s}\dots\mathtt{)}\alpha'_{i_1}$, where $\alpha_j = \mathtt{(}\alpha'_j\mathtt{)}$. For example, the string above is mapped into $\alpha_1\mathtt{(}\alpha_3\mathtt{((}\alpha_6\mathtt{(}\alpha_8\mathtt{)}\alpha'_7\mathtt{)}\alpha'_5\mathtt{)}\alpha'_4\mathtt{)}\alpha'_2$, which just happens to equal the string $(1)$ illustrated at the beginning of this section.
  Design an algorithm that applies this mapping to a given balanced string $b_1 \dots b_{2n}$.
- c) Also design an algorithm for the inverse mapping: Given a nested string $\alpha = a_1 \dots a_{2n}$ and an integer $l$ with $0 \le l \le n$, compute a balanced string $\beta = b_1 \dots b_{2n}$ of defect $l$ for which $\beta \mapsto \alpha$. What balanced string of defect 11 maps into $(1)$?

▶ **61.** [*M26*] (*Raney's Cycle Lemma.*) Let $b_1 b_2 \dots b_N$ be a string of nonnegative integers such that $f = N - b_1 - b_2 - \dots - b_N > 0$.
- a) Prove that exactly $f$ of the cyclic shifts $b_{j+1} \dots b_N b_1 \dots b_j$ for $1 \le j \le N$ satisfy the preorder degree sequence property in exercise 20.
- b) Design an efficient algorithm to determine all such $j$, given $b_1 b_2 \dots b_N$.
- c) Explain how to generate a random forest that has $N = n_0 + \dots + n_t$ nodes, with exactly $n_j$ nodes of degree $j$. (For example, we obtain random $n$-node $t$-ary trees as a special case of this general procedure when $N = tn + 1$, $n_0 = (t - 1)n + 1$, $n_1 = \dots = n_{t-1} = 0$, and $n_t = n$.)

**62.** [*22*] A binary tree can also be represented by bit strings $(l_1 \dots l_n, r_1 \dots r_n)$, where $l_j$ and $r_j$ tell whether the left and right subtrees of node $j$ in preorder are nonempty. (See Theorem 2.3.1A.) Prove that if $l_1 \dots l_n$ and $r_1 \dots r_n$ are arbitrary bit strings with $l_1 + \dots + l_n + r_1 + \dots + r_n = n - 1$, exactly one cyclic shift $(l_{j+1} \dots l_n l_1 \dots l_j$, $r_{j+1} \dots r_n r_1 \dots r_j)$ yields a valid binary tree representation, and explain how to find it.

**63.** [*16*] If the first two iterations of Rémy's algorithm have produced

![Exercise 63: Decorated binary tree with leaves 1, 2, 0](../../assets/vol4a/ex_7_2_1_6_63.png)

what decorated binary trees are possible after the next iteration?

**64.** [*20*] What sequence of $X$ values in Algorithm R corresponds to the decorated trees of $(34)$, and what are the final values of $L_0 L_1 \dots L_{12}$?

**65.** [*38*] Generalize Rémy's algorithm (Algorithm R) to $t$-ary trees.

<!-- [Vol. 4A | Book Page 479 | PDF Page 496] -->
<a id="page-479"></a>

**66.** [*21*] A *Schröder tree* is a binary tree in which every nonnull right link is colored either white or black. The number $S_n$ of $n$-node Schröder trees is

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
S_n = & 1 & 1 & 3 & 11 & 45 & 197 & 903 & 4279 & 20793 & 103049 & 518859 & 2646723 & 13648869
\end{array}$$

for small $n$. For example, $S_3 = 11$ because the possibilities are

![Exercise 66: The 11 Schröder trees with 3 internal nodes](../../assets/vol4a/ex_7_2_1_6_66.png)

(White links are "hollow"; external nodes have also been attached.)
- a) Find a simple correspondence between Schröder trees with $n$ internal nodes and ordinary trees with $n + 1$ leaves and no nodes of degree one.
- b) Devise a Gray code for Schröder trees.

**67.** [*M22*] What is the generating function $S(z) = \sum_n S_n z^n$ for Schröder numbers?

**68.** [*10*] What is the Christmas tree pattern of order 0?

**69.** [*20*] Are the Christmas tree patterns of orders 6 and 7 visible in Table 4, possibly in slight disguise?

▶ **70.** [*20*] Find a simple rule that defines, for every bit string $\sigma$, another bit string $\sigma'$ called its *mate*, with the following properties: (i) $\sigma'' = \sigma$; (ii) $|\sigma'| = |\sigma|$; (iii) either $\sigma \subseteq \sigma'$ or $\sigma' \subseteq \sigma$; (iv) $\nu(\sigma) + \nu(\sigma') = |\sigma|$.

**71.** [*M21*] Let $M_{tn}$ be the size of the largest possible set $S$ of $n$-bit strings with the property that, if $\sigma$ and $\tau$ are members of $S$ with $\sigma \subseteq \tau$, then $\nu(\tau) < \nu(\sigma) + t$. (Thus, for example, $M_{1n} = M_n$ by Sperner's theorem.) Find a formula for $M_{tn}$.

▶ **72.** [*M28*] If you start with a single row $\sigma_1\ \sigma_2\ \dots\ \sigma_s$ of length $s$ and apply the growth rule $(36)$ repeatedly $n$ times, how many rows do you obtain?

**73.** [*15*] In the Christmas tree pattern of order 30, what are the first and last elements of the row that contains the bit string $011001001000011111101101011100$?

**74.** [*M26*] Continuing the previous exercise, how many rows precede that row?

▶ **75.** [*HM23*] Let $(r_1^{(n)}, r_2^{(n)}, \dots, r_{n-1}^{(n)})$ be the row numbers in which the Christmas tree pattern of order $n$ has $n - 1$ entries; for example, Table 4 tells us that $(r_1^{(8)}, \dots, r_7^{(8)}) = (20, 40, 54, 62, 66, 68, 69)$. Find formulas for $r_{j+1}^{(n)} - r_j^{(n)}$ and for $\lim_{n \to \infty} r_j^{(n)}/M_n$.

**76.** [*HM46*] Study the limiting shape of the Christmas tree patterns as $n \to \infty$. Does it, for example, have a fractal dimension under some appropriate scaling?

**77.** [*21*] Design an algorithm to generate the sequence of rightmost elements $a_1 \dots a_n$ in the rows of the Christmas tree pattern, given $n$. *Hint:* These bit strings are characterized by the property that $a_1 + \dots + a_k \ge k/2$ for $0 \le k \le n$.

**78.** [*20*] True or false: If $\sigma_1\ \dots\ \sigma_s$ is a row of the Christmas tree pattern, so is $\bar{\sigma}_s^R\ \dots\ \bar{\sigma}_1^R$ (the reverse sequence of reverse complements).

**79.** [*M26*] The number of permutations $p_1 \dots p_n$ that have exactly one "descent" where $p_k > p_{k+1}$ is the Eulerian number $\left\langle\begin{matrix} n \\ 1 \end{matrix}\right\rangle = 2^n - n - 1$, according to Eq. 5.1.3–(12). The number of entries in the Christmas tree pattern, above the bottom row, is the same.
- a) Find a combinatorial explanation of this coincidence, by giving a one-to-one correspondence between one-descent permutations and unsorted bit strings.
- b) Show that two unsorted bit strings belong to the same row of the Christmas tree pattern if and only if they correspond to permutations that define the same $P$ tableau under the Robinson–Schensted correspondence (Theorem 5.1.4A).

<!-- [Vol. 4A | Book Page 480 | PDF Page 497] -->
<a id="page-480"></a>

**80.** [*30*] Say that two bit strings are *concordant* if we can obtain one from the other via the transformations $010 \leftrightarrow 100$ or $101 \leftrightarrow 110$ on substrings. For example, the strings

$$\begin{array}{ccccccc}
011100 & \leftrightarrow & 011010 & \leftrightarrow & 010110 & \leftrightarrow & 010101 & \leftrightarrow & 011001 \\
 & & & & \updownarrow & & \updownarrow & & \\
 & & & & 100110 & \leftrightarrow & 100101 & \leftrightarrow & 101001 & \leftrightarrow & 110001
\end{array}$$

are mutually concordant, but no other string is concordant with any of them.

Prove that strings are concordant if and only if they belong to the same column of the Christmas tree pattern and to rows of the same length in that pattern.

**81.** [*M30*] A *biclutter* of order $(n, n')$ is a family $S$ of bit string pairs $(\sigma, \sigma')$, where $|\sigma| = n$ and $|\sigma'| = n'$, with the property that distinct members $(\sigma, \sigma')$ and $(\tau, \tau')$ of $S$ are allowed to satisfy $\sigma \subseteq \tau$ and $\sigma' \subseteq \tau'$ only if $\sigma \ne \tau$ and $\sigma' \ne \tau'$.

Use Christmas tree patterns to prove that $S$ contains at most $M_{n+n'}$ string pairs.

▶ **82.** [*M26*] Let $E(f)$ be the number of times Algorithm H evaluates the function $f$.
- a) Show that $M_n \le E(f) \le M_{n+1}$, with equality when $f$ is constant.
- b) Among all $f$ such that $E(f) = M_n$, which one minimizes $\sum_\sigma f(\sigma)$?
- c) Among all $f$ such that $E(f) = M_{n+1}$, which one maximizes $\sum_\sigma f(\sigma)$?

**83.** [*M20*] (G. Hansel.) Show that there are at most $3^{M_n}$ monotone Boolean functions $f(x_1, \dots, x_n)$ of $n$ Boolean variables.

▶ **84.** [*HM27*] (D. Kleitman.) Let $A$ be an $m \times n$ matrix of real numbers in which every column $v$ has length $\|v\| \ge 1$, and let $b$ be an $m$-dimensional column vector. Prove that at most $M_n$ column vectors $x = (a_1, \dots, a_n)^T$, with components $a_j = 0$ or $1$, satisfy $\|Ax - b\| < \frac{1}{2}$. *Hint:* Use a construction analogous to the Christmas tree pattern.

**85.** [*HM35*] (Philippe Golle.) Let $V$ be any vector space contained in the set of all real $n$-dimensional vectors, but containing none of the unit vectors $(1, 0, \dots, 0)$, $(0, 1, 0, \dots, 0), \dots, (0, \dots, 0, 1)$. Prove that $V$ contains at most $M_n$ vectors whose components are all $0$ or $1$; furthermore the upper bound $M_n$ is achievable.

**86.** [*15*] If $(2)$ is regarded as an *oriented forest* instead of an ordered forest, what canonical forest corresponds to it? Specify that forest both by its level codes $c_1 \dots c_{15}$ and its parent pointers $p_1 \dots p_{15}$.

**87.** [*M20*] Let $F$ be an ordered forest in which the $k$th node in preorder appears on level $c_k$ and has parent $p_k$, where $p_k = 0$ if that node is a root.
- a) How many forests satisfy the condition $c_k = p_k$ for $1 \le k \le n$?
- b) Suppose $F$ and $F'$ have level codes $c_1 \dots c_n$ and $c'_1 \dots c'_n$, respectively, as well as parent links $p_1 \dots p_n$ and $p'_1 \dots p'_n$. Prove that, lexicographically, $c_1 \dots c_n \le c'_1 \dots c'_n$ if and only if $p_1 \dots p_n \le p'_1 \dots p'_n$.

**88.** [*M20*] Analyze Algorithm O: How often is step O4 performed? What is the total number of times $p_k$ is changed in step O5?

**89.** [*M46*] How often does step O5 set $p_k \leftarrow p_j$?

▶ **90.** [*M27*] If $p_1 \dots p_n$ is a canonical sequence of parent pointers for an oriented forest, the graph with vertices $\{0, 1, \dots, n\}$ and edges $\{k \relbar p_k \mid 1 \le k \le n\}$ is a *free tree*, namely a connected graph with no cycles. (See Theorem 2.3.4.1A.) Conversely, every free tree corresponds to at least one oriented forest in this way. But the parent pointers $011$ and $000$ both yield the same free tree $\succ\!\!\!\bullet\,$; similarly, $012$ and $010$ both yield $\bullet\!-\!\bullet\!-\!\bullet\!-\!\bullet\,$.

<!-- [Vol. 4A | Book Page 481 | PDF Page 498] -->
<a id="page-481"></a>

The purpose of this exercise is to restrict the sequences $p_1 \dots p_n$ further so that each free tree is obtained exactly once. We proved in 2.3.4.4–(9) that the number of structurally different free trees on $n + 1$ vertices has a fairly simple generating function, by showing that a free tree always has at least one *centroid*.
- a) Show that a canonical $n$-node forest corresponds to a free tree with a single centroid if and only if no tree in the forest has more than $\lfloor n/2 \rfloor$ nodes.
- b) Modify Algorithm O so that it generates all sequences $p_1 \dots p_n$ that satisfy (a).
- c) Explain how to find all $p_1 \dots p_n$ for free trees that have *two* centroids.

**91.** [*M37*] (Nijenhuis and Wilf.) Show that a random oriented tree can be generated with a procedure analogous to the random partition algorithm of exercise 7.2.1.4–47.

**92.** [*15*] Are the first and last spanning trees visited by Algorithm S adjacent, in the sense that they have $n - 2$ edges in common?

**93.** [*20*] When Algorithm S terminates, has it restored the graph to its original state?

**94.** [*22*] Algorithm S needs to "prime the pump" by finding an initial spanning tree in step S1. Explain how to do that task.

**95.** [*26*] Complete Algorithm S by implementing the bridge test in step S8.

▶ **96.** [*28*] Analyze the approximate running time of Algorithm S when the given graph is simply (a) a path $P_n$ of length $n - 1$; (b) a cycle $C_n$ of length $n$.

**97.** [*15*] Is $(48)$ a series-parallel graph?

**98.** [*16*] What series-parallel graph corresponds to $(53)$ if $A$ is taken to be *serial*?

▶ **99.** [*30*] Consider a series-parallel graph represented by a tree as in $(53)$, together with node values that satisfy $(55)$. These values define a spanning tree or a near tree, according as $v_p$ is $1$ or $0$ at the root $p$. Show that the following method will generate all of the other configs of the root:
- i) Begin with all uneasy nodes active, other nodes passive.
- ii) Select the rightmost active node, $p$, in preorder; but terminate if all nodes are passive.
- iii) Change $d_p \leftarrow r_{d_p}$, update all values in the tree, and visit the new config.
- iv) Activate all uneasy nodes to the right of $p$.
- v) If $d_p$ has run through all children of $p$ since $p$ last became active, make node $p$ passive. Return to (ii).

Also explain how to perform these steps efficiently. *Hints:* To implement step (v), introduce a pointer $z_p$; make node $p$ passive when $d_p$ becomes equal to $z_p$, and at such times also reset $z_p$ to the previous value of $d_p$. To implement steps (ii) and (iv), use focus pointers $f_p$ analogous to those in Algorithms 7.2.1.1L and 7.2.1.1K.

**100.** [*40*] Implement the text's "Algorithm $\text{S}'$" for revolving-door generation of all spanning trees, by combining Algorithm S with the ideas of exercise 99.

**101.** [*46*] Is there a simple revolving-door way to list all $n^{n-2}$ spanning trees of the complete graph $K_n$? (The order produced by Algorithm S is quite complicated.)

**102.** [*46*] An *oriented spanning tree* of a directed graph $D$ on $n$ vertices, also known as a "spanning arborescence," is an oriented subtree of $D$ containing $n - 1$ arcs. The matrix tree theorem (exercise 2.3.4.2–19) tells us that the oriented subtrees having a given root can readily be counted by evaluating an $(n - 1) \times (n - 1)$ determinant.

Can those oriented subtrees be listed in a revolving-door order, always removing one arc and replacing it with another?

<!-- [Vol. 4A | Book Page 482 | PDF Page 499] -->
<a id="page-482"></a>

▶ **103.** [*HM39*] (*Sandpiles.*) Consider any digraph $D$ on vertices $V_0, V_1, \dots, V_n$ with $e_{ij}$ arcs from $V_i$ to $V_j$, where $e_{ii} = 0$. Assume that $D$ has at least one oriented spanning tree rooted at $V_0$; this assumption means that, if we number the vertices appropriately, we have $e_{i0} + \dots + e_{i(i-1)} > 0$ for $1 \le i \le n$. Let $d_i = e_{i0} + \dots + e_{in}$ be the total out-degree of $V_i$. Put $x_i$ grains of sand on vertex $V_i$ for $0 \le i \le n$, and play the following game: If $x_i \ge d_i$ for any $i \ge 1$, decrease $x_i$ by $d_i$ and set $x_j \leftarrow x_j + e_{ij}$ for all $j \ne i$. (In other words, pass one grain of sand from $V_i$ through each of its outgoing arcs, whenever possible, except when $i = 0$. This operation is called "toppling" $V_i$, and a sequence of topplings is called an "avalanche." Vertex $V_0$ is special; instead of toppling, it collects particles of sand that essentially leave the system.) Continue until $x_i < d_i$ for $1 \le i \le n$. Such a state $x = (x_1, \dots, x_n)$ is called *stable*.
- a) Prove that every avalanche terminates in a stable state after a finite number of topplings. Furthermore, the final state depends only on the initial state, not on the order in which toppling is performed.
- b) Let $\sigma(x)$ be the stable state that results from initial state $x$. A stable state is called *recurrent* if it is $\sigma(x)$ for some $x$ with $x_i \ge d_i$ for $1 \le i \le n$. (Recurrent states correspond to sandpiles that have evolved over a long period of time, after new grains of sand are repeatedly introduced at random.) Find the recurrent states in the special case when $n = 4$ and when the only arcs of $D$ are

$$V_1 \to V_0,\ V_1 \to V_2,\ V_2 \to V_0,\ V_2 \to V_1,\ V_3 \to V_0,\ V_3 \to V_4,\ V_4 \to V_0,\ V_4 \to V_3.$$

- c) Let $d = (d_1, \dots, d_n)$. Prove that $x$ is recurrent if and only if $x = \sigma(x + t)$, where $t$ is the vector $d - \sigma(d)$.
- d) Let $a_i$ be the vector $(-e_{i1}, \dots, -e_{i(i-1)}, d_i, -e_{i(i+1)}, \dots, -e_{in})$, for $1 \le i \le n$; thus, toppling $V_i$ corresponds to changing the state vector $x = (x_1, \dots, x_n)$ to $x - a_i$. Say that two states $x$ and $x'$ are *congruent*, written $x \equiv x'$, if $x - x' = m_1 a_1 + \dots + m_n a_n$ for some integers $m_1, \dots, m_n$. Prove that there are exactly as many equivalence classes of congruent states as there are oriented spanning trees in $D$, rooted at $V_0$. *Hint:* See the matrix tree theorem, exercise 2.3.4.2–19.
- e) If $x \equiv x'$ and if both $x$ and $x'$ are recurrent, prove that $x = x'$.
- f) Prove that every congruence class contains a unique recurrent state.
- g) If $D$ is *balanced*, in the sense that the in-degree of each vertex equals its out-degree, prove that $x$ is recurrent if and only if $x = \sigma(x + a)$, where $a = (e_{01}, \dots, e_{0n})$.
- h) Illustrate these concepts when $D$ is a "wheel" with $n$ spokes: Let there be $3n$ arcs, $V_j \to V_0$ and $V_j \leftrightarrow V_{j+1}$ for $1 \le j \le n$, regarding $V_{n+1}$ as identical to $V_1$. Find a one-to-one correspondence between the oriented spanning trees of this digraph and the recurrent states of its sandpiles.
- i) Similarly, analyze the recurrent sandpiles when $D$ is the *complete* graph on $n + 1$ vertices, namely when $e_{ij} = [i \ne j]$ for $0 \le i, j \le n$. *Hint:* See exercise 6.4–31.

▶ **104.** [*HM21*] If $G$ is a graph on $n$ vertices $\{V_1, \dots, V_n\}$, with $e_{ij}$ edges between $V_i$ and $V_j$, let $C(G)$ be the matrix with entries $c_{ij} = -e_{ij} + \delta_{ij} d_i$, where $d_i = e_{i1} + \dots + e_{in}$ is the degree of $V_i$. Let us say that the *aspects* of $G$ are the eigenvalues of $C(G)$, namely the roots $\alpha_0, \dots, \alpha_{n-1}$ of the equation $\det(\alpha I - C(G)) = 0$. Since $C(G)$ is a symmetric matrix, its eigenvalues are real numbers, and we can assume that $\alpha_0 \le \alpha_1 \le \dots \le \alpha_{n-1}$.
- a) Prove that $\alpha_0 = 0$.
- b) Prove that $G$ has exactly $c(G) = \alpha_1 \dots \alpha_{n-1} / n$ spanning trees.
- c) What are the aspects of the complete graph $K_n$?

<!-- [Vol. 4A | Book Page 483 | PDF Page 500] -->
<a id="page-483"></a>

**105.** [*HM38*] Continuing exercise 104, we wish to prove that there is often an easy way to determine the aspects of $G$ when $G$ has been constructed from other graphs whose aspects are known. Suppose $G'$ has aspects $\alpha'_0, \dots, \alpha'_{n'-1}$ and $G''$ has aspects $\alpha''_0, \dots, \alpha''_{n''-1}$; what are the aspects of $G$ in the following cases?
- a) $G = \overline{G'}$ is the complement of $G'$. (Assume that $e'_{ij} \le [i \ne j]$ in this case.)
- b) $G = G' \oplus G''$ is the direct sum (juxtaposition) of $G'$ and $G''$.
- c) $G = G' \relbar\joinrel\relbar G''$ is the join of $G'$ and $G''$.
- d) $G = G' \mathbin{\square} G''$ is the Cartesian product of $G'$ and $G''$.
- e) $G = L(G')$ is the line graph of $G'$, when $G'$ is a regular graph of degree $d'$ (namely when all vertices of $G'$ have exactly $d'$ neighbors, and there are no self-loops).
- f) $G = G' \otimes G''$ is the direct product (conjunction) of $G'$ and $G''$, when $G'$ is regular of degree $d'$ and $G''$ is regular of degree $d''$.
- g) $G = G' \boxtimes G''$ is the strong product of regular graphs $G'$ and $G''$.
- h) $G = G' \mathbin{\triangle} G''$ is the odd product of regular graphs $G'$ and $G''$.
- i) $G = G' \circ G''$ is the lexicographic product of regular graphs $G'$ and $G''$.

▶ **106.** [*HM37*] Find the total number of spanning trees in (a) an $m \times n$ grid $P_m \mathbin{\square} P_n$; (b) an $m \times n$ cylinder $P_m \mathbin{\square} C_n$; (c) an $m \times n$ torus $C_m \mathbin{\square} C_n$. Why do these numbers tend to have only small prime factors? *Hint:* Show that the aspects of $P_n$ and $C_n$ can be expressed in terms of the numbers $\sigma_{kn} = 4\sin^2 \frac{k\pi}{2n}$.

**107.** [*M24*] Determine the aspects of all connected graphs that have $n \le 5$ vertices and no self-loops or parallel edges.

**108.** [*HM40*] Extend the results of exercises 104–106 to directed graphs.

**109.** [*M46*] Find a combinatorial explanation for the fact that $(57)$ is the number of spanning trees in the $n$-cube.

▶ **110.** [*M27*] Prove that if $G$ is any connected multigraph without self-loops, it has

$$c(G) > \sqrt{(d_1 - 1)\dots(d_n - 1)}$$

spanning trees, where $d_j$ is the degree of vertex $j$.

**111.** [*05*] List the nodes of the tree $(58)$ in postpreorder.

**112.** [*15*] If node $p$ of a forest precedes node $q$ in prepostorder and follows it in postpreorder, what can you say about $p$ and $q$?

▶ **113.** [*20*] How do prepostorder and postpreorder of a forest $F$ relate to prepostorder and postpreorder of the conjugate forest $F^R$? (See exercise 13.)

**114.** [*15*] If we want to traverse an entire forest in prepostorder using Algorithm Q, how should we begin the process?

**115.** [*20*] Analyze Algorithm Q: How often is each step performed, during the complete traversal of a forest?

▶ **116.** [*28*] If the nodes of a forest $F$ are labeled $1$ to $n$ in prepostorder, say that node $k$ is *lucky* if it is adjacent to node $k + 1$ in $F$, *unlucky* if it is three steps away, and *ordinary* otherwise, for $1 \le k \le n$; in this definition, node $n + 1$ is an imaginary super-root considered to be the parent of each root.
- a) Prove that lucky nodes occur only on even-numbered levels; unlucky nodes occur only on odd-numbered levels.
- b) Show that the number of lucky nodes is exactly one greater than the number of unlucky nodes, unless $n = 0$.

<!-- [Vol. 4A | Book Page 484 | PDF Page 501] -->
<a id="page-484"></a>

**117.** [*21*] Continuing exercise 116, how many $n$-node forests contain no unlucky nodes?

**118.** [*M28*] How many lucky nodes are present in (a) the complete $t$-ary tree with $(t^k - 1)/(t - 1)$ internal nodes? (b) the Fibonacci tree of order $k$, with $F_{k+1} - 1$ internal nodes? (See 2.3.4.5–(6) and Fig. 8 in Section 6.2.1.)

**119.** [*21*] The *twisted binomial tree* $\tilde{T}_n$ of order $n$ is defined recursively by the rules

![Exercise 119: Recursive definition of the twisted binomial tree \tilde{T}_n](../../assets/vol4a/ex_7_2_1_6_119.png)

$$\tilde{T}_0 = \bullet\,, \qquad \tilde{T}_n = \text{root}(\tilde{T}_0^R, \tilde{T}_1^R, \dots, \tilde{T}_{n-1}^R) \quad \text{for } n > 0.$$

(Compare with 7.2.1.3–(21); we reverse the order of children on alternate levels.) Show that prepostorder traversal of $\tilde{T}_n$ has a simple connection with Gray binary code.

**120.** [*22*] True or false: The square of a graph is Hamiltonian if the graph is connected and has no bridges.

**121.** [*M34*] (F. Neuman, 1964.) The *derivative* of a graph $G$ is the graph $G^{(\prime)}$ obtained by removing all vertices of degree 1 and the edges touching them. Prove that, when $T$ is a free tree, its square $T^2$ contains a Hamiltonian path if and only if its derivative has no vertex of degree greater than 4 and the following two additional conditions hold:
- i) All vertices of degree 3 or 4 in $T^{(\prime)}$ lie on a single path.
- ii) Between any two vertices of degree 4 in $T^{(\prime)}$, there is at least one vertex that has degree 2 in $T$.

▶ **122.** [*31*] (*Dudeney's Digital Century puzzle.*) There are many curious ways to obtain the number 100 by inserting arithmetical operators and possibly also parentheses into the sequence $123456789$. For example,

$$\begin{aligned}
100 = 1 + 2 \times 3 + 4 \times 5 - 6 + 7 + 8 \times 9 &= (1 + 2 - 3 - 4) \times (5 - 6 - 7 - 8 - 9) \\
&= ((1/((2 + 3)/4 - 5 + 6)) \times 7 + 8) \times 9\,.
\end{aligned}$$

- a) How many such representations of 100 are possible? To make this question precise, in view of the associative law and other algebraic properties, assume that expressions are written in canonical form according to the following syntax:

$$\begin{aligned}
\langle\text{expression}\rangle &\to \langle\text{number}\rangle \mid \langle\text{sum}\rangle \mid \langle\text{product}\rangle \mid \langle\text{quotient}\rangle \\
\langle\text{sum}\rangle &\to \langle\text{term}\rangle + \langle\text{term}\rangle \mid \langle\text{term}\rangle - \langle\text{term}\rangle \mid \langle\text{sum}\rangle + \langle\text{term}\rangle \mid \langle\text{sum}\rangle - \langle\text{term}\rangle \\
\langle\text{term}\rangle &\to \langle\text{number}\rangle \mid \langle\text{product}\rangle \mid \langle\text{quotient}\rangle \\
\langle\text{product}\rangle &\to \langle\text{factor}\rangle \times \langle\text{factor}\rangle \mid \langle\text{product}\rangle \times \langle\text{factor}\rangle \mid (\langle\text{quotient}\rangle) \times \langle\text{factor}\rangle \\
\langle\text{quotient}\rangle &\to \langle\text{factor}\rangle / \langle\text{factor}\rangle \mid \langle\text{product}\rangle / \langle\text{factor}\rangle \mid (\langle\text{quotient}\rangle) / \langle\text{factor}\rangle \\
\langle\text{factor}\rangle &\to \langle\text{number}\rangle \mid (\langle\text{sum}\rangle) \\
\langle\text{number}\rangle &\to \langle\text{digit}\rangle
\end{aligned}$$

  The digits used must be 1 through 9, in that order.
- b) Extend problem (a) by allowing multidigit numbers, with the syntax

$$\langle\text{number}\rangle \to \langle\text{digit}\rangle \mid \langle\text{number}\rangle\langle\text{digit}\rangle$$

  For example, $100 = (1/(2 - 3 + 4)) \times 567 - 89$. What is the shortest such representation? What is the longest?
- c) Extend problem (b) by also allowing decimal points:

$$\begin{aligned}
\langle\text{number}\rangle &\to \langle\text{digit string}\rangle \mid .\langle\text{digit string}\rangle \\
\langle\text{digit string}\rangle &\to \langle\text{digit}\rangle \mid \langle\text{digit string}\rangle\langle\text{digit}\rangle
\end{aligned}$$

  For example, $100 = (.1 - 2 - 34 \times .5)/(.6 - .789)$, amazingly enough.

<!-- [Vol. 4A | Book Page 485 | PDF Page 502] -->
<a id="page-485"></a>

**123.** [*21*] Continuing the previous exercise, what are the smallest positive integers that *cannot* be represented using conventions (a), (b), (c)?

![Fig. 63. “Organic” illustrations of binary trees.](../../assets/vol4a/fig_7_2_1_6_63.png)

▶ **124.** [*40*] Experiment with methods for drawing extended binary trees that are inspired by simple models from nature. For example, we can assign a value $v(x)$ to each node $x$, called its *Horton–Strahler number*, as follows: Each external (leaf) node has $v(x) = 0$; an internal node with children $(l, r)$ has $v(x) = \max(v(l), v(r)) + [v(l) = v(r)]$. The edge from internal node $x$ to its parent can be drawn as a rectangle with height $h(v(x))$ and width $w(v(x))$, and the edge rectangles with children $(l, r)$ can be offset by angles $\theta(v(l(x)), v(r(x)))$, $-\theta(v(r(x)), v(l(x)))$, for certain functions $h$, $w$, and $\theta$. The examples in Fig. 63 show typical results when we choose $w(k) = 3 + k$, $h(k) = 18k$, $\theta(k, k) = 30^\circ$, $\theta(j, k) = ((k + 1)/j) \times 20^\circ$ for $0 \le k < j$, and $\theta(j, k) = ((k - j)/k) \times 30^\circ$ for $0 \le j < k$; the roots appear at the bottom. Part (a) of Fig. 63 is the binary tree $(4)$; part (b) is a random 100-node tree generated by Algorithm R; part (c) is the Fibonacci tree of order 11, which has 143 nodes; and part (d) is a random 100-node binary search tree. (The trees in parts (b), (c), and (d) clearly belong to different species.)
