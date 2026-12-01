<!-- [Vol. 4A | Book Page 202 | PDF Page 219] -->
<a id="page-202"></a>

> *In popular usage, the term BDD almost always refers to*
> *Reduced Ordered Binary Decision Diagram (ROBDD in the literature,*
> *used when the ordering and reduction aspects need to be emphasized).*
> — WIKIPEDIA, *The Free Encyclopedia* (7 July 2007)

## 7.1.4. Binary Decision Diagrams

Let's turn now to an important family of data structures that have rapidly become the method of choice for representing and manipulating Boolean functions inside a computer. The basic idea is a divide-and-conquer scheme somewhat like the binary tries of Section 6.3, but with several new twists.

Figure 21 shows the binary decision diagram for a simple Boolean function of three variables, the median function $\langle x_1 x_2 x_3 \rangle$ of Eq. 7.1.1–(43). We can understand it as follows: The node at the top is called the *root*. Every internal node $\textcircled{$j$}$, also called a *branch node*, is labeled with a name or index $j = V(\textcircled{$j$})$ that designates a variable; for example, the root node $\textcircled{1}$ in Fig. 21 designates $x_1$. Branch nodes have two successors, indicated by descending lines. One of the successors is drawn as a dashed line and called $\text{LO}$; the other is drawn as a solid line and called $\text{HI}$. These branch nodes define a path in the diagram for any values of the Boolean variables, if we start at the root and take the $\text{LO}$ branch from node $\textcircled{$j$}$ when $x_j = 0$, the $\text{HI}$ branch when $x_j = 1$. Eventually this path leads to a *sink node*, which is either $\boxed{\bot}$ (denoting $\text{FALSE}$) or $\boxed{\top}$ (denoting $\text{TRUE}$).

<!-- [Vol. 4A | Book Page 203 | PDF Page 220] -->
<a id="page-203"></a>

![Fig. 21. The binary decision diagram (BDD) for the majority or median function \langle x_1 x_2 x_3 \rangle.](../../assets/vol4a/fig_7_1_4_21.png)

**Fig. 21.** The binary decision diagram (BDD) for the majority or median function $\langle x_1 x_2 x_3 \rangle$.

In Fig. 21 it's easy to verify that this process yields the function value $\text{FALSE}$ when at least two of the variables $\{x_1, x_2, x_3\}$ are $0$, otherwise it yields $\text{TRUE}$.

Many authors use $\boxed{0}$ and $\boxed{1}$ to denote the sink nodes. We use $\boxed{\bot}$ and $\boxed{\top}$ instead, hoping to avoid any confusion with the branch nodes $\textcircled{0}$ and $\textcircled{1}$.

Inside a computer, Fig. 21 would be represented as a set of four nodes in arbitrary memory locations, where each node has three fields $\begin{array}{|c|c|c|}\hline \mathtt{V} & \mathtt{LO} & \mathtt{HI} \\\hline\end{array}\,$. The $\mathtt{V}$ field holds the index of a variable, while the $\mathtt{LO}$ and $\mathtt{HI}$ fields each point to another node or to a sink:

![Equation (1): Memory representation of Fig. 21](../../assets/vol4a/eq_7_1_4_1.png)
$$
\begin{array}{r@{\ }l}
\mathtt{ROOT} \longrightarrow & \begin{array}{|c|c|c|}\hline 1 & \bullet & \bullet \\\hline\end{array} \\[6pt]
& \begin{array}{|c|c|c|}\hline 2 & \bot & \bullet \\\hline\end{array} \qquad \begin{array}{|c|c|c|}\hline 2 & \bullet & \top \\\hline\end{array} \\[6pt]
& \qquad\quad \begin{array}{|c|c|c|}\hline 3 & \bot & \top \\\hline\end{array}
\end{array}
\tag{1}
$$

With $64$-bit words, we might for example use $8$ bits for $\mathtt{V}$, then $28$ bits for $\mathtt{LO}$ and the other $28$ bits for $\mathtt{HI}$.

Such a structure is called a "binary decision diagram," or BDD for short. Small BDDs can readily be drawn as actual diagrams on a piece of paper or a computer screen. But in essence each BDD is really an abstract set of linked nodes, which might more properly be called a "binary decision dag" — a binary tree with shared subtrees, a directed acyclic graph in which exactly two distinguished arcs emanate from every nonsink node.

We shall assume that every BDD obeys two important restrictions. First, it must be *ordered*: Whenever a $\text{LO}$ or $\text{HI}$ arc goes from branch node $\textcircled{$i$}$ to branch node $\textcircled{$j$}$, we must have $i < j$. Thus, in particular, no variable $x_j$ will ever be queried twice when the function is evaluated. Second, a BDD must be *reduced*, in the sense that it doesn't waste space. This means that a branch node's $\text{LO}$ and $\text{HI}$ pointers must never be equal, and that no two nodes are allowed to have the same triple of values $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$. Every node should also be accessible from the root. For example, the diagrams

![Equation (2): Unordered and unreduced diagrams](../../assets/vol4a/eq_7_1_4_2.png)
$$
\text{[unordered diagram and unreduced decision tree]} \tag{2}
$$
are not BDDs, because the first one isn't ordered and the other one isn't reduced.

Many other flavors of decision diagrams have been invented, and the literature of computer science now contains a rich alphabet soup of acronyms like

<!-- [Vol. 4A | Book Page 204 | PDF Page 221] -->
<a id="page-204"></a>

EVBDD, FBDD, IBDD, OBDD, OFDD, OKFDD, PBDD, $\dots$, ZDD. In this book we shall always use the unadorned code name "BDD" to denote a binary decision diagram that is ordered and reduced as described above, just as we generally use the word "tree" to denote an ordered (plane) tree, because such BDDs and such trees are the most common in practice.

Recall from Section 7.1.1 that every Boolean function $f(x_1, \dots, x_n)$ corresponds to a *truth table*, which is the $2^n$-bit binary string that starts with the function value $f(0, \dots, 0)$ and continues with $f(0, \dots, 0, 1)$, $f(0, \dots, 0, 1, 0)$, $f(0, \dots, 0, 1, 1)$, $\dots$, $f(1, \dots, 1, 1, 1)$. For example, the truth table of the median function $\langle x_1 x_2 x_3 \rangle$ is $00010111$. Notice that this truth table is the same as the sequence of leaves in the unreduced decision tree of (2), with $0 \mapsto \boxed{\bot}$ and $1 \mapsto \boxed{\top}$. In fact, there's an important relationship between truth tables and BDDs, which is best understood in terms of a class of binary strings called "beads."

A truth table of order $n$ is a binary string of length $2^n$. A *bead* of order $n$ is a truth table $\beta$ of order $n$ that is not a square; that is, $\beta$ doesn't have the form $\alpha\alpha$ for any string $\alpha$ of length $2^{n-1}$. (Mathematicians would say that a bead is a "primitive string of length $2^n$.") There are two beads of order $0$, namely $0$ and $1$; and there are two of order $1$, namely $01$ and $10$. In general there are $2^{2^n} - 2^{2^{n-1}}$ beads of order $n$ when $n > 0$, because there are $2^{2^n}$ binary strings of length $2^n$ and $2^{2^{n-1}}$ of them are squares. The $16 - 4 = 12$ beads of order $2$ are
$$
0001,\, 0010,\, 0011,\, 0100,\, 0110,\, 0111,\, 1000,\, 1001,\, 1011,\, 1100,\, 1101,\, 1110; \tag{3}
$$
these are also the truth tables of all functions $f(x_1, x_2)$ that depend on $x_1$, in the sense that $f(0, x_2)$ is not the same function as $f(1, x_2)$.

Every truth table $\tau$ is a power of a unique bead, called its root. For if $\tau$ has length $2^n$ and isn't already a bead, it's the square of another truth table $\tau'$; and by induction on the length of $\tau$, we must have $\tau' = \beta^k$ for some root $\beta$. Hence $\tau = \beta^{2k}$, and $\beta$ is the root of $\tau$ as well as $\tau'$. (Of course $k$ is a power of $2$.)

A truth table $\tau$ of order $n > 0$ always has the form $\tau_0 \tau_1$, where $\tau_0$ and $\tau_1$ are truth tables of order $n - 1$. Clearly $\tau$ represents the function $f(x_1, x_2, \dots, x_n)$ if and only if $\tau_0$ represents $f(0, x_2, \dots, x_n)$ and $\tau_1$ represents $f(1, x_2, \dots, x_n)$. These functions $f(0, x_2, \dots, x_n)$ and $f(1, x_2, \dots, x_n)$ are called *subfunctions* of $f$; and their truth tables, $\tau_0$ and $\tau_1$, are called *subtables* of $\tau$.

Subtables of a subtable are also considered to be subtables, and a table is considered to be a subtable of itself. Thus, in general, a truth table of order $n$ has $2^k$ subtables of order $n - k$, for $0 \le k \le n$, corresponding to $2^k$ possible settings of the first $k$ variables $(x_1, \dots, x_k)$. Many of these subtables often turn out to be identical; in such cases we're able to represent $\tau$ in a compressed form.

The *beads* of a Boolean function are the subtables of its truth table that happen to be beads. For example, let's consider again the median function $\langle x_1 x_2 x_3 \rangle$, with its truth table $00010111$. The distinct subtables of this truth table are $\{00010111, 0001, 0111, 00, 01, 11, 0, 1\}$; and all of them except $00$ and $11$ are beads. Therefore the beads of $\langle x_1 x_2 x_3 \rangle$ are
$$
\{00010111, 0001, 0111, 01, 0, 1\}. \tag{4}
$$

<!-- [Vol. 4A | Book Page 205 | PDF Page 222] -->
<a id="page-205"></a>

And now we get to the point: *The nodes of a Boolean function's BDD are in one-to-one correspondence with its beads.* For example, we can redraw Fig. 21 by placing the relevant bead inside of each node:

![Equation (5): BDD with beads inside each node](../../assets/vol4a/eq_7_1_4_5.png)
$$
\text{[BDD of }\langle x_1 x_2 x_3 \rangle\text{ with beads } 00010111,\, 0001,\, 0111,\, 01,\, 0,\, 1\text{]} \tag{5}
$$

In general, a function's truth tables of order $n + 1 - k$ correspond to its subfunctions $f(c_1, \dots, c_{k-1}, x_k, \dots, x_n)$ of that order; so its beads of order $n + 1 - k$ correspond to those subfunctions that depend on their first variable, $x_k$. Therefore every such bead corresponds to a branch node $\textcircled{$k$}$ in the BDD. And if $\textcircled{$k$}$ is a branch node corresponding to the truth table $\tau' = \tau'_0 \tau'_1$, its $\text{LO}$ and $\text{HI}$ branches point respectively to the nodes that correspond to the roots of $\tau'_0$ and $\tau'_1$.

This correspondence between beads and nodes proves that *every Boolean function has one and only one representation as a BDD.* The individual nodes of that BDD might, of course, be placed in different locations inside a computer.

If $f$ is any Boolean function, let $B(f)$ denote the number of beads that it has. This is the size of its BDD — the total number of nodes, including the sinks. For example, $B(f) = 6$ when $f$ is the median-of-three function, because (5) has size $6$.

To fix the ideas, let's work out another example, the "more-or-less random" function of 7.1.1–(22) and 7.1.2–(6). Its truth table, $1100100100001111$, is a bead, and so are the two subtables $11001001$ and $00001111$. Thus we know that the root of its BDD will be a $\textcircled{1}$ branch, and that the $\text{LO}$ and $\text{HI}$ nodes below the root will both be $\textcircled{2}$s. The subtables of length $4$ are $\{1100, 1001, 0000, 1111\}$; here the first two are beads, but the others are squares. To get to the next level, we break the beads in half and carry over the square roots of the nonbeads, identifying duplicates; this leaves us with $\{11, 00, 10, 01\}$. Again there are two beads, and a final step produces the desired BDD:

![Equation (6): BDD for 1100100100001111](../../assets/vol4a/eq_7_1_4_6.png)
$$
\text{[BDD of size 9 for } 1100100100001111\text{]} \tag{6}
$$

(In this diagram and others below, it's convenient to repeat the sink nodes $\boxed{\bot}$ and $\boxed{\top}$ in order to avoid excessively long connecting lines. Only one $\boxed{\bot}$ node and one $\boxed{\top}$ node are actually present; so the size of (6) is $9$, not $13$.)

An alert reader might well be thinking at this point, "Very nice, but what if the BDD is huge?" Indeed, functions can easily be constructed whose BDD is impossibly large; we'll study such cases later. But the wonderful thing is that a great many of the Boolean functions that are of practical importance turn out to have reasonably small values of $B(f)$. So we shall concentrate on the good

<!-- [Vol. 4A | Book Page 206 | PDF Page 223] -->
<a id="page-206"></a>

news first, postponing the bad news until we've seen why BDDs have proved to be so popular.

**BDD virtues.** If $f(x) = f(x_1, \dots, x_n)$ is a Boolean function whose BDD is reasonably small, we can do many things quickly and easily. For example:
- We can *evaluate* $f(x)$ in at most $n$ steps, given any input vector $x = x_1 \dots x_n$, by simply starting at the root and branching until we get to a sink.
- We can *find the lexicographically smallest $x$* such that $f(x) = 1$, by starting at the root and repeatedly taking the $\text{LO}$ branch unless it goes directly to $\boxed{\bot}$. The solution has $x_j = 1$ only when the $\text{HI}$ branch was necessary at $\textcircled{$j$}$. For example, this procedure gives $x_1 x_2 x_3 = 011$ in the BDD of Fig. 21, and $x_1 x_2 x_3 x_4 = 0000$ in (6). (It locates the value of $x$ that corresponds to the leftmost $1$ in the truth table for $f$.) Only $n$ steps are needed, because every branch node corresponds to a nonzero bead; we can always find a downward path to $\boxed{\top}$ without backing up. Of course this method fails when the root itself is $\boxed{\bot}$. But that happens only when $f$ is identically zero.
- We can *count the number of solutions* to the equation $f(x) = 1$, using Algorithm C below. That algorithm does $B(f)$ operations on $n$-bit numbers; so its running time is $O(n B(f))$ in the worst case.
- After Algorithm C has acted, we can speedily *generate random solutions* to the equation $f(x) = 1$, in such a way that every solution is equally likely.
- We can also *generate all solutions $x$* to the equation $f(x) = 1$. The algorithm in exercise 16 does this in $O(nN)$ steps when there are $N$ solutions.
- We can *solve the linear Boolean programming problem*: Find $x$ such that
$$
w_1 x_1 + \cdots + w_n x_n \text{ is maximum,} \quad \text{subject to } f(x_1, \dots, x_n) = 1, \tag{7}
$$
given constants $(w_1, \dots, w_n)$. Algorithm B (below) does this in $O(n + B(f))$ steps.
- We can *compute the generating function* $a_0 + a_1 z + \cdots + a_n z^n$, where there are $a_j$ solutions to $f(x_1, \dots, x_n) = 1$ with $x_1 + \cdots + x_n = j$. (See exercise 25.)
- We can *calculate the reliability polynomial* $F(p_1, \dots, p_n)$, which is the probability that $f(x_1, \dots, x_n) = 1$ when each $x_j$ is independently set to $1$ with a given probability $p_j$. Exercise 26 does this in $O(B(f))$ steps.

Moreover, we will see that BDDs can be combined and modified efficiently. For example, it is not difficult to form the BDDs for $f(x_1, \dots, x_n) \wedge g(x_1, \dots, x_n)$ and $f(x_1, \dots, x_{j-1}, g(x_1, \dots, x_n), x_{j+1}, \dots, x_n)$ from the BDDs for $f$ and $g$.

Algorithms for solving basic problems with BDDs are often described most easily if we assume that the BDD is given as a sequential list of branch instructions $I_{s-1}, I_{s-2}, \dots, I_1, I_0$, where each $I_k$ has the form $(\bar{v}_k?\, l_k \mathbin{:} h_k)$. For example, (6) might be represented as a list of $s = 9$ instructions
$$
\begin{aligned}
I_8 &= (\bar{1}?\, 7 \mathbin{:} 6), &\qquad I_5 &= (\bar{3}?\, 1 \mathbin{:} 0), &\qquad I_2 &= (\bar{4}?\, 0 \mathbin{:} 1), \\
I_7 &= (\bar{2}?\, 5 \mathbin{:} 4), &\qquad I_4 &= (\bar{3}?\, 3 \mathbin{:} 2), &\qquad I_1 &= (\bar{5}?\, 1 \mathbin{:} 1), \\
I_6 &= (\bar{2}?\, 0 \mathbin{:} 1), &\qquad I_3 &= (\bar{4}?\, 1 \mathbin{:} 0), &\qquad I_0 &= (\bar{5}?\, 0 \mathbin{:} 0),
\end{aligned}
\tag{8}
$$
with $v_8 = 1$, $l_8 = 7$, $h_8 = 6$, $v_7 = 2$, $l_7 = 5$, $h_7 = 4$, $\dots$, $v_0 = 5$, $l_0 = h_0 = 0$. In general the instruction ‘$(\bar{v}?\, l \mathbin{:} h)$’ means, "If $x_v = 0$, go to $I_l$, otherwise go to $I_h$,"

<!-- [Vol. 4A | Book Page 207 | PDF Page 224] -->
<a id="page-207"></a>

except that the last cases $I_1$ and $I_0$ are special. We require that the $\text{LO}$ and $\text{HI}$ branches $l_k$ and $h_k$ satisfy
$$
l_k < k, \qquad h_k < k, \qquad v_{l_k} > v_k, \quad \text{and} \quad v_{h_k} > v_k, \qquad \text{for } s > k \ge 2; \tag{9}
$$
in other words, all branches move downward, to variables of greater index. But the sink nodes $\boxed{\top}$ and $\boxed{\bot}$ are represented by dummy instructions $I_1$ and $I_0$, in which $l_k = h_k = k$ and the "variable index" $v_k$ has the impossible value $n + 1$.

These instructions can be numbered in any way that respects the topological ordering of the BDD, as required by (9). The root node must correspond to $I_{s-1}$, and the sink nodes must correspond to $I_1$ and $I_0$, but the other index numbers aren't so rigidly prescribed. For example, (6) might also be expressed as
$$
\begin{aligned}
I'_8 &= (\bar{1}?\, 7 \mathbin{:} 2), &\qquad I'_5 &= (\bar{4}?\, 0 \mathbin{:} 1), &\qquad I'_2 &= (\bar{2}?\, 0 \mathbin{:} 1), \\
I'_7 &= (\bar{2}?\, 4 \mathbin{:} 6), &\qquad I'_4 &= (\bar{3}?\, 1 \mathbin{:} 0), &\qquad I'_1 &= (\bar{5}?\, 1 \mathbin{:} 1), \\
I'_6 &= (\bar{3}?\, 3 \mathbin{:} 5), &\qquad I'_3 &= (\bar{4}?\, 1 \mathbin{:} 0), &\qquad I'_0 &= (\bar{5}?\, 0 \mathbin{:} 0),
\end{aligned}
\tag{10}
$$
and in $46$ other isomorphic ways. Inside a computer, the BDD need not actually appear in consecutive locations; we can readily traverse the nodes of any acyclic digraph in topological order, when the nodes are linked as in (1). But we will imagine that they've been arranged sequentially as in (8), so that various algorithms are easier to understand.

One technicality is worth noting: If $f(x) = 1$ for all $x$, so that the BDD is simply the sink node $\boxed{\top}$, we let $s = 2$ in this sequential representation. Otherwise $s$ is the size of the BDD. Then the root is always represented by $I_{s-1}$.

**Algorithm C** (*Count solutions*). Given the BDD for a Boolean function $f(x) = f(x_1, \dots, x_n)$, represented as a sequence $I_{s-1}, \dots, I_0$ as described above, this algorithm determines $|f|$, the number of binary vectors $x = x_1 \dots x_n$ such that $f(x) = 1$. It also computes the table $c_0, c_1, \dots, c_{s-1}$, where $c_k$ is the number of $1$s in the bead that corresponds to $I_k$.

- **C1.** [Loop over $k$.] Set $c_0 \leftarrow 0$, $c_1 \leftarrow 1$, and do step C2 for $k = 2, 3, \dots, s - 1$. Then return the answer $2^{v_{s-1}-1} c_{s-1}$.
- **C2.** [Compute $c_k$.] Set $l \leftarrow l_k$, $h \leftarrow h_k$, and $c_k \leftarrow 2^{v_l - v_k - 1} c_l + 2^{v_h - v_k - 1} c_h$. $\blacksquare$

For example, when presented with (8), this algorithm computes
$$
c_2 \leftarrow 1,\ c_3 \leftarrow 1,\ c_4 \leftarrow 2,\ c_5 \leftarrow 2,\ c_6 \leftarrow 4,\ c_7 \leftarrow 4,\ c_8 \leftarrow 8;
$$
the total number of solutions to $f(x_1, x_2, x_3, x_4) = 1$ is $8$.

The integers $c_k$ in Algorithm C satisfy
$$
0 \le c_k < 2^{n+1-v_k}, \qquad \text{for } 2 \le k < s, \tag{11}
$$
and this upper bound is best possible. Therefore multiprecision arithmetic may be needed when $n$ is large. If extra storage space for high precision is problematic, one could use modular arithmetic instead, running the algorithm several times and computing $c_k \bmod p$ for various single-precision primes $p$; then the final answer would be deducible with the Chinese remainder algorithm, Eq. 4.3.2–(24). On the other hand, floating point arithmetic is usually sufficient in practice.

<!-- [Vol. 4A | Book Page 208 | PDF Page 225] -->
<a id="page-208"></a>

Let's look at some examples that are more interesting than (6). The BDDs

![Equation (12): BDDs for Independent sets and Kernels of the cycle C_6](../../assets/vol4a/eq_7_1_4_12.png)
$$
\text{[Independent sets \qquad The cycle } C_6 \text{ \qquad Kernels]} \tag{12}
$$
represent functions of six variables that correspond to subsets of vertices in the cycle graph $C_6$. In this setup a vector such as $x_1 \dots x_6 = 100110$ stands for the subset $\{1, 4, 5\}$; the vector $000000$ stands for the empty subset; and so on. On the left is the BDD for which we have $f(x) = 1$ when $x$ is *independent* in $C_6$; on the right is the BDD for *maximal* independent subsets, also called the *kernels* of $C_6$ (see exercise 12). In general, the independent subsets of $C_n$ correspond to arrangements of $0$s and $1$s in a circle of length $n$, with no two $1$s in a row; the kernels correspond to such arrangements in which there also are no three consecutive $0$s.

Algorithm C decorates a BDD with counts $c_k$, working from bottom to top, where $c_k$ is the number of ways to go from node $k$ to $\boxed{\top}$ by choosing values for $x_l \dots x_n$, if $l$ is the label of node $k$. When we apply that algorithm to the BDDs in (12) we get

![Equation (13): Decorated BDDs with solution counts](../../assets/vol4a/eq_7_1_4_13.png)
$$
\text{[Decorated BDDs for independent sets (18) and kernels (5) of } C_6\text{]}; \tag{13}
$$
hence $C_6$ has $18$ independent sets and $5$ kernels.

These counts make it easy to generate uniformly *random* solutions. For example, to get a random independent set vector $x_1 \dots x_6$, we know that $13$ of the solutions in the left-hand BDD have $x_1 = 0$, while the other $5$ have $x_1 = 1$. So we set $x_1 \leftarrow 0$ with probability $13/18$, and take the $\text{LO}$ branch; otherwise we set $x_1 \leftarrow 1$ and take the $\text{HI}$ branch. In the latter case, $x_1 = 1$ forces $x_2 \leftarrow 0$, but then $x_3$ could go either way.

Suppose we've chosen to set $x_1 \leftarrow 1$, $x_2 \leftarrow 0$, $x_3 \leftarrow 0$, and $x_4 \leftarrow 0$; this case occurs with probability $\frac{5}{18} \cdot \frac{5}{5} \cdot \frac{3}{5} \cdot \frac{2}{3} = \frac{2}{18}$. Then there's a branch from $\textcircled{4}$ to $\textcircled{6}$,

<!-- [Vol. 4A | Book Page 209 | PDF Page 226] -->
<a id="page-209"></a>

so we flip a coin and set $x_5$ to a completely random value. In general, a branch from $\textcircled{$i$}$ to $\textcircled{$j$}$ means that the $j - i - 1$ intermediate bits $x_{i+1} \dots x_{j-1}$ should independently become $0$ or $1$ with equal probability. Similarly, a branch from $\textcircled{$i$}$ to $\boxed{\top}$ should assign random values to $x_{i+1} \dots x_n$.

Of course there are simpler ways to make a random choice between $18$ solutions to a combinatorial problem. Moreover, the right-hand BDD in (13) is an embarrassingly complex way to represent the five kernels of $C_6$: We could simply have listed them, $001001$, $010010$, $010101$, $100100$, $101010$! But the point is that this same method will yield the independent sets and kernels of $C_n$ when $n$ is much larger. For example, the $100$-cycle $C_{100}$ has $1{,}630{,}580{,}875{,}002$ kernels, yet the BDD describing them has only $855$ nodes. One hundred simple steps will therefore generate a fully random kernel from this vast collection.

**Boolean programming and beyond.** A bottom-up algorithm analogous to Algorithm C is also able to find optimum *weighted* solutions (7) to the Boolean equation $f(x) = 1$. The basic idea is that it's easy to deduce an optimum solution for any bead of $f$, once we know optimum solutions for the $\text{LO}$ and $\text{HI}$ beads that lie directly below it.

**Algorithm B** (*Solutions of maximum weight*). Let $I_{s-1}, \dots, I_0$ be a sequence of branch instructions that represents the BDD for a Boolean function $f$, as in Algorithm C, and let $(w_1, \dots, w_n)$ be an arbitrary sequence of integer weights. This algorithm finds a binary vector $x = x_1 \dots x_n$ such that $w_1 x_1 + \cdots + w_n x_n$ is maximum, over all $x$ with $f(x) = 1$. We assume that $s > 1$; otherwise $f(x)$ is identically $0$. Auxiliary integer vectors $m_1 \dots m_{s-1}$ and $W_1 \dots W_{n+1}$ are used in the calculations, as well as an auxiliary bit vector $t_2 \dots t_{s-1}$.

- **B1.** [Initialize.] Set $W_{n+1} \leftarrow 0$ and $W_j \leftarrow W_{j+1} + \max(w_j, 0)$ for $n \ge j \ge 1$.
- **B2.** [Loop on $k$.] Set $m_1 \leftarrow 0$ and do step B3 for $2 \le k < s$. Then do step B4.
- **B3.** [Process $I_k$.] Set $v \leftarrow v_k$, $l \leftarrow l_k$, $h \leftarrow h_k$, $t_k \leftarrow 0$. If $l \ne 0$, set $m_k \leftarrow m_l + W_{v+1} - W_{v_l}$. Then if $h \ne 0$, compute $m \leftarrow m_h + W_{v+1} - W_{v_h} + w_v$; and if $l = 0$ or $m > m_k$, set $m_k \leftarrow m$ and $t_k \leftarrow 1$.
- **B4.** [Compute the $x$'s.] Set $j \leftarrow 0$, $k \leftarrow s - 1$, and do the following operations until $j = n$: While $j < v_k - 1$, set $j \leftarrow j + 1$ and $x_j \leftarrow [w_j > 0]$; if $k > 1$, set $j \leftarrow j + 1$ and $x_j \leftarrow t_k$ and $k \leftarrow (t_k = 0?\, l_k \mathbin{:} h_k)$. $\blacksquare$

A simple case of this algorithm is worked out in exercise 18. Step B3 does technical maneuvers that may look a bit scary, but their net effect is just to compute
$$
m_k \leftarrow \max(m_l + W_{v+1} - W_{v_l},\, m_h + W_{v+1} - W_{v_h} + w_v), \tag{14}
$$
and to record in $t_k$ whether $l$ or $h$ is better. In fact, $v_l$ and $v_h$ are usually both equal to $v + 1$; then the calculation simply sets $m_k \leftarrow \max(m_l, m_h + w_v)$, corresponding to the cases $x_v = 0$ and $x_v = 1$. Technicalities arise only because we want to avoid fetching $m_0$, which is $-\infty$, and because $v_l$ or $v_h$ might exceed $v + 1$.

With this algorithm we can, for example, quickly find an optimum set of kernel vertices in an $n$-cycle $C_n$, using weights based on the "Thue–Morse" sequence,
$$
w_j = (-1)^{\nu j}; \tag{15}
$$

<!-- [Vol. 4A | Book Page 210 | PDF Page 227] -->
<a id="page-210"></a>

here $\nu j$ denotes sideways addition, Eq. 7.1.3–(59). In other words, $w_j$ is $-1$ or $+1$, depending on whether $j$ has odd parity or even parity when expressed as a binary number. The maximum of $w_1 x_1 + \cdots + w_n x_n$ occurs when the even-parity vertices $3, 5, 6, 9, 10, 12, 15, \dots$ most strongly outnumber the odd-parity vertices $1, 2, 4, 7, 8, 11, 13, \dots$ that appear in a kernel. It turns out that
$$
\begin{gathered}
\{1, 3, 6, 9, 12, 15, 18, 20, 23, 25, 27, 30, 33, 36, 39, 41, 43, 46, 48, \qquad \\
\qquad 51, 54, 57, 60, 63, 66, 68, 71, 73, 75, 78, 80, 83, 86, 89, 92, 95, 97, 99\}
\end{gathered}
\tag{16}
$$
is an optimum kernel in this sense when $n = 100$; only five vertices of odd parity, namely $\{1, 25, 41, 73, 97\}$, need to be included in this set of $38$ to satisfy the kernel conditions, hence $\max(w_1 x_1 + \cdots + w_{100} x_{100}) = 28$. Thanks to Algorithm B, a few thousand computer instructions are sufficient to select (16) from more than a trillion possible kernels, because the BDD for all those kernels happens to be small.

Mathematically pristine problems related to combinatorial objects like cycle kernels could also be resolved efficiently with more traditional techniques, which are based on recurrences and induction. But the beauty of BDD methods is that they apply also to real-world problems that don't have any elegant structure. For example, let's consider the graph of $49$ "united states" that appeared in 7–(17) and 7–(61). The Boolean function that represents all the maximal independent sets of that graph (all the kernels) has a BDD of size $780$ that begins as follows:

![Equation (17): Top of BDD for kernels of the 49 united states graph](../../assets/vol4a/eq_7_1_4_17.png)
$$
\text{[Top levels of the 780-node BDD for kernels of the 49 united states]} \tag{17}
$$

Algorithm B quickly discovers the following kernels of minimum and maximum weight, when each state vertex is simply weighted according to the sum of letters in its postal code ($w_{\mathtt{CA}} = 3 + 1$, $w_{\mathtt{DC}} = 4 + 3$, $\dots$, $w_{\mathtt{WY}} = 23 + 25$):

![Equation (18): Minimum weight = 155 and Maximum weight = 492 kernels](../../assets/vol4a/eq_7_1_4_18.png)
$$
\text{Minimum weight} = 155 \qquad\qquad\qquad \text{Maximum weight} = 492 \tag{18}
$$

This graph has $266{,}137$ kernels; but with Algorithm B, we needn't generate them all. In fact, the right-hand example in (18) could also be obtained with a smaller BDD of size $428$, which characterizes the *independent sets*, because all weights

<!-- [Vol. 4A | Book Page 211 | PDF Page 228] -->
<a id="page-211"></a>

are positive. (A kernel of maximum weight is the same thing as an independent set of maximum weight, in such cases.) There are $211{,}954{,}906$ independent sets in this graph, many more than the number of kernels; yet we can find an independent set of maximum weight more quickly than a kernel of maximum weight, because the BDD is smaller.

![Fig. 22a. The grid P_3 \Box P_3.](../../assets/vol4a/fig_7_1_4_22a.png)
![Fig. 22b. A BDD for connected subgraphs of P_3 \Box P_3.](../../assets/vol4a/fig_7_1_4_22b.png)

**Fig. 22.** The grid $P_3 \mathbin{\Box} P_3$, and a BDD for its connected subgraphs.

A quite different sort of graph-related BDD is shown in Fig. 22. This one is based on the $3 \times 3$ grid $P_3 \mathbin{\Box} P_3$; it characterizes the sets of edges that connect all vertices of the grid together. Thus, it's a function $f(x_{12}, x_{13}, \dots, x_{89})$ of the twelve edges $1\frac{\quad}{}2$, $1\frac{\quad}{}3$, $\dots$, $8\frac{\quad}{}9$ instead of the nine vertices $\{1, \dots, 9\}$. Exercise 55 describes one way to construct it. When Algorithm C is applied to this BDD, it tells us that exactly $431$ of the $2^{12} = 4096$ spanning subgraphs of $P_3 \mathbin{\Box} P_3$ are connected.

A straightforward extension of Algorithm C (see exercise 25) will refine this total and compute the *generating function* of these solutions, namely
$$
G(z) = \sum_x z^{\nu x} f(x) = 192 z^8 + 164 z^9 + 62 z^{10} + 12 z^{11} + z^{12}. \tag{19}
$$
Thus $P_3 \mathbin{\Box} P_3$ has $192$ spanning trees, plus $164$ spanning subgraphs that are connected and have nine edges, and so on. Exercise 7.2.1.6–106(a) gives a formula for the number of spanning trees in $P_m \mathbin{\Box} P_n$ for general $m$ and $n$; but the full generating function $G(z)$ contains considerably more information, and it probably has no simple formula unless $\min(m, n)$ is small.

Suppose each edge $u\frac{\quad}{}v$ is present with probability $p_{uv}$, independent of all other edges of $P_3 \mathbin{\Box} P_3$. What is the probability that the resulting subgraph is connected? This is the *reliability polynomial*, which also goes by a variety of other names because it arises in many different applications. In general, as discussed in exercise 7.1.1–12, every Boolean function $f(x_1, \dots, x_n)$ has a unique representation as a polynomial $F(x_1, \dots, x_n)$ with the properties that
- **i)** $F(x_1, \dots, x_n) = f(x_1, \dots, x_n)$ whenever each $x_j$ is $0$ or $1$;
- **ii)** $F(x_1, \dots, x_n)$ is multilinear: Its degree in $x_j$ is $\le 1$ for all $j$.

This polynomial $F$ has integer coefficients and satisfies the basic recurrence
$$
F(x_1, \dots, x_n) = (1 - x_1) F_0(x_2, \dots, x_n) + x_1 F_1(x_2, \dots, x_n), \tag{20}
$$
where $F_0$ and $F_1$ are the integer multilinear representations of $f(0, x_2, \dots, x_n)$ and $f(1, x_2, \dots, x_n)$. Indeed, (20) is George Boole's "law of development."

Two important things follow from recurrence (20). First, $F$ is precisely the reliability polynomial $F(p_1, \dots, p_n)$ mentioned earlier, because the reliability


<!-- [Vol. 4A | Book Page 212 | PDF Page 229] -->
<a id="page-212"></a>

polynomial obviously satisfies the same recurrence. Second, $F$ is easily calculated from the BDD for $f$, working upward from the bottom and using (20) to compute the reliability of each bead. (See exercise 26.)

The connectedness function for an $8 \times 8$ grid $P_8 \mathbin{\Box} P_8$ is, of course, much more complicated than the one for $P_3 \mathbin{\Box} P_3$; it is a Boolean function of $112$ variables and its BDD has $43790$ nodes, compared to only $37$ in Fig. 22. Still, computations with this BDD are quite feasible, and in a second or two we can compute
$$
\begin{aligned}
G(z) &= 126231322912498539682594816 z^{63} \\
&\quad + 1006611140035411062600761344 z^{64} \\
&\quad + \cdots + 6212 z^{110} + 112 z^{111} + z^{112},
\end{aligned}
$$
as well as the probability $F(p)$ of connectedness and its derivative $F'(p)$, when each of the edges is present with probability $p$ (see exercise 29):

![Equation (21): Graphs of F(p) and F'(p) for P_8 \Box P_8](../../assets/vol4a/eq_7_1_4_21.png)
$$
F(p)\text{ and } F'(p) \text{ for } 0 \le p \le 1. \tag{21}
$$

**\*A sweeping generalization.** Algorithms B and C and the algorithms we've been discussing for bottom-up BDD scanning are actually special cases of a much more general scheme that can be exploited in many additional ways. Consider an abstract algebra with two associative binary operators $\circ$ and $\bullet$, satisfying the distributive laws
$$
\alpha \bullet (\beta \circ \gamma) = (\alpha \bullet \beta) \circ (\alpha \bullet \gamma), \qquad (\beta \circ \gamma) \bullet \alpha = (\beta \bullet \alpha) \circ (\gamma \bullet \alpha). \tag{22}
$$
Every Boolean function $f(x_1, \dots, x_n)$ corresponds to a *fully elaborated truth table* involving the symbols $\circ$, $\bullet$, $\bot$, and $\top$, together with $\bar{x}_j$ and $x_j$ for $1 \le j \le n$, in a way that's best understood by considering a small example: When $n = 2$ and when the ordinary truth table for $f$ is $0010$, the fully elaborated truth table is
$$
(\bar{x}_1 \bullet \bar{x}_2 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet \bot) \circ (x_1 \bullet \bar{x}_2 \bullet \top) \circ (x_1 \bullet x_2 \bullet \bot). \tag{23}
$$
The meaning of such an expression depends on the meanings that we attach to the symbols $\circ$, $\bullet$, $\bot$, $\top$, and to the literals $\bar{x}_j$ and $x_j$; but whatever the expression means, we can compute it directly from the BDD for $f$.

For example, let's return to Fig. 21, the BDD for $\langle x_1 x_2 x_3 \rangle$. The elaborations of nodes $\boxed{\bot}$ and $\boxed{\top}$ are $\alpha_\bot = \bot$ and $\alpha_\top = \top$, respectively. Then the elaboration of $\textcircled{3}$ is $\alpha_3 = (\bar{x}_3 \bullet \alpha_\bot) \circ (x_3 \bullet \alpha_\top)$; the elaborations of the nodes labeled $\textcircled{2}$ are $\alpha_2^l = (\bar{x}_2 \bullet (\bar{x}_3 \circ x_3) \bullet \alpha_\bot) \circ (x_2 \bullet \alpha_3)$ on the left and $\alpha_2^r = (\bar{x}_2 \bullet \alpha_3) \circ (x_2 \bullet (\bar{x}_3 \circ x_3) \bullet \alpha_\top)$ on the right; and the elaboration of node $\textcircled{1}$ is $\alpha_1 = (\bar{x}_1 \bullet \alpha_2^l) \circ (x_1 \bullet \alpha_2^r)$. (Exercise 31 discusses the general procedure.) Expanding these formulas via the distributive laws (22) leads to a full elaboration with $2^n = 8$ "terms":
$$
\begin{aligned}
\alpha_1 &= (\bar{x}_1 \bullet \bar{x}_2 \bullet \bar{x}_3 \bullet \bot) \circ (\bar{x}_1 \bullet \bar{x}_2 \bullet x_3 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet \bar{x}_3 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet x_3 \bullet \top) \\
&\quad \circ (x_1 \bullet \bar{x}_2 \bullet \bar{x}_3 \bullet \bot) \circ (x_1 \bullet \bar{x}_2 \bullet x_3 \bullet \top) \circ (x_1 \bullet x_2 \bullet \bar{x}_3 \bullet \top) \circ (x_1 \bullet x_2 \bullet x_3 \bullet \top).
\end{aligned}
\tag{24}
$$

<!-- [Vol. 4A | Book Page 213 | PDF Page 230] -->
<a id="page-213"></a>

Algorithm C is the special case where ‘$\circ$’ is addition, ‘$\bullet$’ is multiplication, ‘$\bot$’ is $0$, ‘$\top$’ is $1$, ‘$\bar{x}_j$’ is $1$, and ‘$x_j$’ is also $1$. Algorithm B arises when ‘$\circ$’ is the *maximum operator* and ‘$\bullet$’ is addition; the distributive laws
$$
\alpha + \max(\beta, \gamma) = \max(\alpha + \beta, \alpha + \gamma), \quad \max(\beta, \gamma) + \alpha = \max(\beta + \alpha, \gamma + \alpha) \tag{25}
$$
are easily checked. We interpret ‘$\bot$’ as $-\infty$, ‘$\top$’ as $0$, ‘$\bar{x}_j$’ as $0$, and ‘$x_j$’ as $w_j$. Then, for example, (24) becomes
$$
\max(-\infty, -\infty, -\infty, w_2 + w_3, -\infty, w_1 + w_3, w_1 + w_2, w_1 + w_2 + w_3);
$$
and in general the full elaboration under this interpretation is equivalent to the expression $\max\{w_1 x_1 + \cdots + w_n x_n \mid f(x_1, \dots, x_n) = 1\}$.

**Friendly functions.** Many families of functions are known to have BDDs of modest size. If $f$ is, for example, a symmetric function of $n$ variables, it's easy to see that $B(f) = O(n^2)$. Indeed, when $n = 5$ we can start with the triangular pattern

![Equation (26): Triangular pattern for symmetric function of 5 variables](../../assets/vol4a/eq_7_1_4_26.png)
$$
\text{[Triangular dag for symmetric function of } n = 5 \text{ variables, } \nu = 0, 1, 2, 3, 4, 5\text{]} \tag{26}
$$
and set the leaves to $\boxed{\bot}$ or $\boxed{\top}$ depending on the respective values of $f$ when the value of $\nu x = x_1 + \cdots + x_5$ equals $0, 1, 2, 3, 4,$ or $5$. Then we can remove redundant or equivalent nodes, always obtaining a BDD whose size is $\binom{n+1}{2} + 2$ or less.

Suppose we take any function $f(x_1, \dots, x_n)$ and make two adjacent variables equal:
$$
g(x_1, \dots, x_n) = f(x_1, \dots, x_{k-1}, x_k, x_k, x_{k+2}, \dots, x_n). \tag{27}
$$
Exercise 40 proves that $B(g) \le B(f)$. And by repeating this condensation process, we find that a function such as $f(x_1, x_1, x_3, x_3, x_3, x_6)$ has a small BDD whenever $B(f)$ is small. In particular, the threshold function $[2x_1 + 3x_3 + x_6 \ge t]$ must have a small BDD for any value of $t$, because it's a condensed version of the symmetric function $f(x_1, \dots, x_6) = [x_1 + \cdots + x_6 \ge t]$. This argument shows that *any* threshold function with nonnegative integer weights,
$$
f(x_1, x_2, \dots, x_n) = [w_1 x_1 + w_2 x_2 + \cdots + w_n x_n \ge t], \tag{28}
$$
can be obtained by condensing a symmetric function of $w_1 + w_2 + \cdots + w_n$ variables, so its BDD size is $O(w_1 + w_2 + \cdots + w_n)^2$.

Threshold functions often turn out to be easy even when the weights grow exponentially. For example, suppose $t = (t_1 t_2 \dots t_n)_2$ and consider
$$
f_t(x_1, x_2, \dots, x_n) = [2^{n-1} x_1 + 2^{n-2} x_2 + \cdots + x_n \ge t]. \tag{29}
$$

<!-- [Vol. 4A | Book Page 214 | PDF Page 231] -->
<a id="page-214"></a>

This function is true if and only if the binary string $x_1 x_2 \dots x_n$ is lexicographically greater than or equal to $t_1 t_2 \dots t_n$, and its BDD always has exactly $n + 2$ nodes when $t_n = 1$. (See exercise 170.)

Another kind of function with small BDD is the $2^m$-way multiplexer of Eq. 7.1.2–(31), a function of $n = m + 2^m$ variables:
$$
M_m(x_1, \dots, x_m; x_{m+1}, \dots, x_n) = x_{m+1+(x_1 \dots x_m)_2}. \tag{30}
$$
Its BDD begins with $2^{k-1}$ branch nodes $\textcircled{$k$}$ for $1 \le k \le m$. But below that complete binary tree, there's just one $\textcircled{$k$}$ for each $x_k$ in the main block of variables with $m < k \le n$. Hence $B(M_m) = 1 + 2 + \cdots + 2^{m-1} + 2^m + 2 = 2^{m+1} + 1 < 2n$.

A linear network model of computation, illustrated in Fig. 23, helps to clarify the cases where a BDD is especially efficient. Consider an arrangement of computational modules $M_1, M_2, \dots, M_n$, in which the Boolean variable $x_k$ is input to module $M_k$; there also are wires between neighboring modules, each carrying a Boolean signal, with $a_k$ wires from $M_k$ to $M_{k+1}$ and $b_k$ wires from $M_{k+1}$ to $M_k$ for $1 \le k \le n$. A special wire out of $M_n$ contains the output of the function, $f(x_1, \dots, x_n)$. We define $a_0 = b_0 = b_n = 0$ and $a_n = 1$, so that module $M_k$ has exactly $c_k = 1 + a_{k-1} + b_k$ input ports and exactly $d_k = a_k + b_{k-1}$ output ports for each $k$. It computes $d_k$ Boolean functions of its $c_k$ inputs.

The individual functions computed by each module can be arbitrarily complicated, but they must be *well defined* in the sense that their joint values are completely determined by the $x$'s: Every choice of $(x_1, \dots, x_n)$ must lead to exactly one way to set the signals on all the wires, consistent with all of the given functions.

**Theorem M.** *If $f$ can be computed by such a network, then $B(f) \le \sum_{k=0}^n 2^{a_k 2^{b_k}}$.*

*Proof.* We will show that the BDD for $f$ has at most $2^{a_{k-1} 2^{b_{k-1}}}$ branch nodes $\textcircled{$k$}$, for $1 \le k \le n$. This is clear if $b_{k-1} = 0$, because at most $2^{a_{k-1}}$ subfunctions are possible when $x_1$ through $x_{k-1}$ have any given values. So we will show that any network that has $a_{k-1}$ forward wires and $b_{k-1}$ backward wires between $M_{k-1}$ and $M_k$ can be replaced by an equivalent network that has $a_{k-1} 2^{b_{k-1}}$ forward wires and none that run backward.

For convenience, let's consider the case $k = 4$ in Fig. 23, with $a_3 = 4$ and $b_3 = 2$; we want to replace those $6$ wires by $16$ that run only forward. Suppose Alice is in charge of $M_3$ and Bob is in charge of $M_4$. Alice sends a $4$-bit signal, $a$, to Bob while he sends a $2$-bit signal, $b$, to her. More precisely, for any fixed value of $(x_1, \dots, x_n)$, Alice computes a certain function $A$ and Bob computes a function $B$, where
$$
A(b) = a \qquad \text{and} \qquad B(a) = b. \tag{31}
$$
Alice's function $A$ depends on $(x_1, x_2, x_3)$, so Bob doesn't know what it is; Bob's function $B$ is, similarly, unknown to Alice, since it depends on $(x_4, \dots, x_n)$. But those unknown functions have the key property that, for every choice of $(x_1, \dots, x_n)$, there's exactly one solution $(a, b)$ to the equations (31).

<!-- [Vol. 4A | Book Page 215 | PDF Page 232] -->
<a id="page-215"></a>

![Fig. 23. A generic network of Boolean modules for which Theorem M is valid.](../../assets/vol4a/fig_7_1_4_23.png)

**Fig. 23.** A generic network of Boolean modules for which Theorem M is valid.

So Alice changes the behavior of module $M_3$: She sends Bob *four* $4$-bit values, $A(00)$, $A(01)$, $A(10)$, and $A(11)$, thereby revealing her $A$ function. And Bob changes the behavior of $M_4$: Instead of sending any feedback, he looks at those four values, together with his other inputs (namely $x_4$ and the $b_4$ bits received from $M_5$), and discovers the unique $a$ and $b$ that solve (31). His new module uses this value of $a$ to compute the $a_4$ bits that he outputs to $M_5$. $\blacksquare$

Theorem M says that the BDD size will be reasonably small if we can construct such a network with small values of $a_k$ and $b_k$. Indeed, $B(f)$ will be $O(n)$ if the $a$'s and $b$'s are bounded, although the constant of proportionality might be huge. Let's work an example by considering the *three-in-a-row function*,
$$
f(x_1, \dots, x_n) = x_1 x_2 x_3 \vee x_2 x_3 x_4 \vee \cdots \vee x_{n-2} x_{n-1} x_n \vee x_{n-1} x_n x_1 \vee x_n x_1 x_2, \tag{32}
$$
which is true if and only if a circular necklace labeled with bits $x_1, \dots, x_n$ has three consecutive $1$s. One way to implement it via Boolean modules is to give $M_k$ three inputs $(u_k, v_k, w_k)$ from $M_{k-1}$ and two inputs $(y_k, z_k)$ from $M_{k+1}$, where
$$
\begin{gathered}
u_k = x_{k-1}, \quad v_k = x_{k-2} x_{k-1}, \quad w_k = x_{n-1} x_n x_1 \vee \cdots \vee x_{k-3} x_{k-2} x_{k-1}; \\
y_k = x_n, \quad z_k = x_{n-1} x_n.
\end{gathered}
\tag{33}
$$
Here subscripts are treated modulo $n$, and appropriate changes are made at the left or right when $k = 1$ or $k \ge n - 1$. Then $M_k$ computes the functions
$$
u_{k+1} = x_k, \quad v_{k+1} = u_k x_k, \quad w_{k+1} = w_k \vee v_k x_k, \quad y_{k-1} = y_k, \quad z_{k-1} = z_k \tag{34}
$$
for nearly all values of $k$; exercise 45 has the details. With this construction we have $a_k \le 3$ and $b_k \le 2$ for all $k$, hence Theorem M tells us that $B(f) \le 2^{12} n = 4096n$. In fact, the truth is much sweeter: $B(f)$ is actually $< 9n$ (see exercise 46).

**Shared BDDs.** We often want to deal with several Boolean functions at once, and related functions often have common subfunctions. In such cases we can work with the "BDD base" for $\{f_1(x_1, \dots, x_n), \dots, f_m(x_1, \dots, x_n)\}$, which is a directed acyclic graph that contains one node for every bead that occurs within the truth tables of any of the functions. The BDD base also has $m$ "root pointers," $F_j$, one for each function $f_j$; the BDD for $f_j$ is then the set of all nodes reachable from node $F_j$. Notice that node $F_j$ itself is reachable from node $F_i$ if and only if $f_j$ is a subfunction of $f_i$.

For example, consider the problem of computing the $n + 1$ bits of the sum of two $n$-bit numbers,
$$
(f_{n+1} f_n f_{n-1} \dots f_1)_2 = (x_1 x_3 \dots x_{2n-1})_2 + (x_2 x_4 \dots x_{2n})_2. \tag{35}
$$

<!-- [Vol. 4A | Book Page 216 | PDF Page 233] -->
<a id="page-216"></a>

The BDD base for those $n + 1$ bits looks like this when $n = 4$:

![Equation (36): BDD base for 4-bit binary addition](../../assets/vol4a/eq_7_1_4_36.png)
$$
\begin{array}{r}
x_1 x_3 x_5 x_7 \\
+\ x_2 x_4 x_6 x_8 \\
\hline
f_5 f_4 f_3 f_2 f_1
\end{array}
\qquad \text{[BDD base with root pointers } F_5, F_4, F_3, F_2, F_1\text{]} \tag{36}
$$

The way we've numbered the $x$'s in (35) is important here (see exercise 51). In general there are exactly $B(f_1, \dots, f_{n+1}) = 9n - 5$ nodes, when $n > 1$. The node just to the left of $F_j$, for $1 \le j \le n$, represents the subfunction for a *carry* $c_j$ out of the $j$th bit position from the right; the node just to the right of $F_j$ represents the complement of that carry, $\bar{c}_j$; and node $F_{n+1}$ represents the final carry $c_n$.

**Operations on BDDs.** We've been talking about lots of things to do when a BDD is given. But how do we get a BDD into the computer in the first place?

One way is to start with an ordered binary decision diagram such as (26) or the right-hand example in (2), and to reduce it so that it becomes a true BDD. The following algorithm, based on ideas of D. Sieling and I. Wegener [*Information Processing Letters* **48** (1993), 139–144], shows that an arbitrary $N$-node binary decision diagram whose branches are properly ordered can be reduced to a BDD in $O(N + n)$ steps when there are $n$ variables.

Of course we need some extra memory space in order to decide whether two nodes are equivalent, when doing such a reduction. Having only the three fields $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$ in each node, as in (1), would give us no room to maneuver. Fortunately, only one additional pointer-size field, called $\mathtt{AUX}$, is needed, together with two additional state bits. We will assume for convenience that the state bits are implicitly present in the *signs* of the $\mathtt{LO}$ and $\mathtt{AUX}$ fields, so that the algorithm needs to deal with only four fields: $(\mathtt{V}, \mathtt{LO}, \mathtt{HI}, \mathtt{AUX})$. The fact that the sign is preempted does mean that a $28$-bit $\mathtt{LO}$ field will accommodate only $2^{27}$ nodes at most — about $134$ million — instead of $2^{28}$. (On a computer like MMIX, we might prefer to assume that all node addresses are even, and to add $1$ to a field instead of complementing it as done here.)

**Algorithm R** (*Reduction to a BDD*). Given a binary decision diagram that is ordered but not necessarily reduced, this algorithm transforms it into a valid BDD by removing unnecessary nodes and rerouting all pointers appropriately. Each node is assumed to have four fields $(\mathtt{V}, \mathtt{LO}, \mathtt{HI}, \mathtt{AUX})$ as described above, and $\mathtt{ROOT}$ points to the diagram's top node. The $\mathtt{AUX}$ fields are initially irrelevant, except that they must be nonnegative; they will again be nonnegative at the end of the process. All deleted nodes are pushed onto a stack addressed by $\mathtt{AVAIL}$, linked together by the $\mathtt{HI}$ fields of its nodes. (The $\mathtt{LO}$ fields of these nodes will be negative; their complements point to equivalent nodes that have *not* been deleted.)

<!-- [Vol. 4A | Book Page 217 | PDF Page 234] -->
<a id="page-217"></a>

The $\mathtt{V}$ fields of branch nodes are assumed to run from $\mathtt{V(ROOT)}$ up to $v_{\max}$, in increasing order from the top downwards in the given dag. The sink nodes $\boxed{\bot}$ and $\boxed{\top}$ are assumed to be nodes $0$ and $1$, respectively, with nonnegative $\mathtt{LO}$ and $\mathtt{HI}$ fields. They are never deleted; in fact, they are left untouched except for their $\mathtt{AUX}$ fields. An auxiliary array of pointers, $\mathtt{HEAD}[v]$ for $\mathtt{V(ROOT)} \le v \le v_{\max}$, is used to create temporary lists of all nodes that have a given value of $\mathtt{V}$.

- **R1.** [Initialize.] Terminate immediately if $\mathtt{ROOT} \le 1$. Otherwise, set $\mathtt{AUX}(0) \leftarrow \mathtt{AUX}(1) \leftarrow \mathtt{AUX(ROOT)} \leftarrow -1$, and $\mathtt{HEAD}[v] \leftarrow -1$ for $\mathtt{V(ROOT)} \le v \le v_{\max}$. (We use the fact that $-1 = {\sim}0$ is the bitwise complement of $0$.) Then set $s \leftarrow \mathtt{ROOT}$ and do the following operations while $s \ne 0$:
  > Set $p \leftarrow s$, $s \leftarrow {\sim}\mathtt{AUX}(p)$, $\mathtt{AUX}(p) \leftarrow \mathtt{HEAD}[\mathtt{V}(p)]$, $\mathtt{HEAD}[\mathtt{V}(p)] \leftarrow {\sim}p$.
  > If $\mathtt{AUX}(\mathtt{LO}(p)) \ge 0$, set $\mathtt{AUX}(\mathtt{LO}(p)) \leftarrow {\sim}s$ and $s \leftarrow \mathtt{LO}(p)$.
  > If $\mathtt{AUX}(\mathtt{HI}(p)) \ge 0$, set $\mathtt{AUX}(\mathtt{HI}(p)) \leftarrow {\sim}s$ and $s \leftarrow \mathtt{HI}(p)$.

  (We've essentially done a depth-first search of the dag, temporarily marking all nodes reachable from $\mathtt{ROOT}$ by making their $\mathtt{AUX}$ fields negative.)
- **R2.** [Loop on $v$.] Set $\mathtt{AUX}(0) \leftarrow \mathtt{AUX}(1) \leftarrow 0$, and $v \leftarrow v_{\max}$.
- **R3.** [Bucket sort.] (At this point all remaining nodes whose $\mathtt{V}$ field exceeds $v$ have been properly reduced, and their $\mathtt{AUX}$ fields are nonnegative.) Set $p \leftarrow {\sim}\mathtt{HEAD}[v]$, $s \leftarrow 0$, and do the following steps while $p \ne 0$:
  > Set $p' \leftarrow {\sim}\mathtt{AUX}(p)$.
  > Set $q \leftarrow \mathtt{HI}(p)$; if $\mathtt{LO}(q) < 0$, set $\mathtt{HI}(p) \leftarrow {\sim}\mathtt{LO}(q)$.
  > Set $q \leftarrow \mathtt{LO}(p)$; if $\mathtt{LO}(q) < 0$, set $\mathtt{LO}(p) \leftarrow {\sim}\mathtt{LO}(q)$ and $q \leftarrow \mathtt{LO}(p)$.
  > If $q = \mathtt{HI}(p)$, set $\mathtt{LO}(p) \leftarrow {\sim}q$, $\mathtt{HI}(p) \leftarrow \mathtt{AVAIL}$, $\mathtt{AUX}(p) \leftarrow 0$, $\mathtt{AVAIL} \leftarrow p$;
  > otherwise if $\mathtt{AUX}(q) \ge 0$, set $\mathtt{AUX}(p) \leftarrow s$, $s \leftarrow {\sim}q$, and $\mathtt{AUX}(q) \leftarrow {\sim}p$;
  > otherwise set $\mathtt{AUX}(p) \leftarrow \mathtt{AUX}({\sim}\mathtt{AUX}(q))$ and $\mathtt{AUX}({\sim}\mathtt{AUX}(q)) \leftarrow p$.
  > Then set $p \leftarrow p'$.
- **R4.** [Clean up.] (Nodes with $\mathtt{LO} = x \ne \mathtt{HI}$ have now been linked together via their $\mathtt{AUX}$ fields, beginning with ${\sim}\mathtt{AUX}(x)$.) Set $r \leftarrow {\sim}s$, $s \leftarrow 0$, and do the following while $r \ge 0$:
  > Set $q \leftarrow {\sim}\mathtt{AUX}(r)$ and $\mathtt{AUX}(r) \leftarrow 0$.
  > If $s = 0$ set $s \leftarrow q$; otherwise set $\mathtt{AUX}(p) \leftarrow q$.
  > Set $p \leftarrow q$; then while $\mathtt{AUX}(p) > 0$, set $p \leftarrow \mathtt{AUX}(p)$.
  > Set $r \leftarrow {\sim}\mathtt{AUX}(p)$.
- **R5.** [Loop on $p$.] Set $p \leftarrow s$. Go to step R9 if $p = 0$. Otherwise set $q \leftarrow p$.
- **R6.** [Examine a bucket.] Set $s \leftarrow \mathtt{LO}(p)$. (At this point $p = q$.)
- **R7.** [Remove duplicates.] Set $r \leftarrow \mathtt{HI}(q)$. If $\mathtt{AUX}(r) \ge 0$, set $\mathtt{AUX}(r) \leftarrow {\sim}q$; otherwise set $\mathtt{LO}(q) \leftarrow \mathtt{AUX}(r)$, $\mathtt{HI}(q) \leftarrow \mathtt{AVAIL}$, and $\mathtt{AVAIL} \leftarrow q$. Then set $q \leftarrow \mathtt{AUX}(q)$. If $q \ne 0$ and $\mathtt{LO}(q) = s$, repeat step R7.
- **R8.** [Clean up again.] If $\mathtt{LO}(p) \ge 0$, set $\mathtt{AUX}(\mathtt{HI}(p)) \leftarrow 0$. Then set $p \leftarrow \mathtt{AUX}(p)$, and repeat step R8 until $p = q$.
- **R9.** [Done?] If $p \ne 0$, return to R6. Otherwise, if $v > \mathtt{V(ROOT)}$, set $v \leftarrow v - 1$ and return to R3. Otherwise, if $\mathtt{LO(ROOT)} < 0$, set $\mathtt{ROOT} \leftarrow {\sim}\mathtt{LO(ROOT)}$. $\blacksquare$


<!-- [Vol. 4A | Book Page 218 | PDF Page 235] -->
<a id="page-218"></a>

The intricate link manipulations of Algorithm R are easier to program than to explain, but they are highly instructive and not really difficult. The reader is urged to work through the example in exercise 53.

Algorithm R can also be used to compute the BDD for any *restriction* of a given function, namely for any function obtained by "hardwiring" one or more variables to a constant value. The idea is to do a little extra work between steps R1 and R2, setting $\mathtt{HI}(p) \leftarrow \mathtt{LO}(p)$ if variable $\mathtt{V}(p)$ is supposed to be fixed at $0$, or $\mathtt{LO}(p) \leftarrow \mathtt{HI}(p)$ if $\mathtt{V}(p)$ is to be fixed at $1$. We also need to recycle all nodes that become inaccessible after restriction. Exercise 57 fleshes out the details.

**Synthesis of BDDs.** We're ready now for the most important algorithm on binary decision diagrams, which takes the BDD for one function, $f$, and combines it with the BDD for another function, $g$, in order to obtain the BDD for further functions such as $f \wedge g$ or $f \oplus g$. Synthesis operations of this kind are the principal way to build up the BDDs for complex functions, and the fact that they can be done efficiently is the main reason why BDD data structures have become popular. We will discuss several approaches to the synthesis problem, beginning with a simple method and then speeding it up in various ways.

The basic notion that underlies synthesis is a product operation on BDD structures that we shall call *melding*. Suppose $\alpha = (v, l, h)$ and $\alpha' = (v', l', h')$ are BDD nodes, each containing the index of a variable together with $\text{LO}$ and $\text{HI}$ pointers. The "meld" of $\alpha$ and $\alpha'$, written $\alpha \diamond \alpha'$, is defined as follows when $\alpha$ and $\alpha'$ are not both sinks:
$$
\alpha \diamond \alpha' = \begin{cases}
(v,\, l \diamond l',\, h \diamond h'), & \text{if } v = v'; \\
(v,\, l \diamond \alpha',\, h \diamond \alpha'), & \text{if } v < v'; \\
(v',\, \alpha \diamond l',\, \alpha \diamond h'), & \text{if } v > v'.
\end{cases}
\tag{37}
$$
For example, Fig. 24 shows how two small but typical BDDs are melded. The one on the left, with branch nodes $(\alpha, \beta, \gamma, \delta)$, represents $f(x_1, x_2, x_3, x_4) = (x_1 \vee x_2) \wedge (x_3 \vee x_4)$; the one in the middle, with branch nodes $(\omega, \psi, \chi, \varphi, \upsilon, \tau)$, represents $g(x_1, x_2, x_3, x_4) = (x_1 \oplus x_2) \vee (x_3 \oplus x_4)$. Nodes $\delta$ and $\tau$ are essentially the same, so we would have $\delta = \tau$ if $f$ and $g$ were part of a single BDD base; but melding can be applied also to BDDs that do not have common nodes. At the right of Fig. 24, $\alpha \diamond \omega$ is the root of a decision diagram that has eleven branch nodes, and it essentially represents the *ordered pair* $(f, g)$.

![Fig. 24. Two BDDs can be melded together with the \diamond operation (37).](../../assets/vol4a/fig_7_1_4_24.png)

**Fig. 24.** Two BDDs can be melded together with the $\diamond$ operation (37).

<!-- [Vol. 4A | Book Page 219 | PDF Page 236] -->
<a id="page-219"></a>

An ordered pair of two Boolean functions can be visualized by placing the truth table of one above the truth table of the other. With this interpretation, $\alpha \diamond \omega$ stands for the ordered pair $\begin{smallmatrix} 0000011101110111 \\ 0110111111110110 \end{smallmatrix}$, and $\beta \diamond \chi$ stands for $\begin{smallmatrix} 00000111 \\ 01101111 \end{smallmatrix}$, etc. The melded BDD of Fig. 24 corresponds to the diagram

![Equation (38): Melded BDD of Fig. 24 with pairs of beads](../../assets/vol4a/eq_7_1_4_38.png)
$$
\text{[Melded BDD of Fig. 24 with ordered pairs of truth-table beads]} \tag{38}
$$
which is analogous to (5) except that each node denotes an ordered pair of functions instead of a single function. Beads and subtables are defined on ordered pairs just as before. But now we have four possible sinks instead of two, namely
$$
\bot \diamond \bot, \qquad \bot \diamond \top, \qquad \top \diamond \bot, \qquad \text{and} \qquad \top \diamond \top, \tag{39}
$$
corresponding to the ordered pairs $\begin{smallmatrix} 0 \\ 0 \end{smallmatrix}$, $\begin{smallmatrix} 0 \\ 1 \end{smallmatrix}$, $\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}$, and $\begin{smallmatrix} 1 \\ 1 \end{smallmatrix}$.

To compute the conjunction $f \wedge g$, we $\text{AND}$ together the truth tables of $f$ and $g$. This operation corresponds to replacing $\begin{smallmatrix} 0 \\ 0 \end{smallmatrix}$, $\begin{smallmatrix} 0 \\ 1 \end{smallmatrix}$, $\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}$, and $\begin{smallmatrix} 1 \\ 1 \end{smallmatrix}$ by $0$, $0$, $0$, and $1$, respectively; so we get the BDD for $f \wedge g$ from $f \diamond g$ by replacing the respective sink nodes of (39) by $\boxed{\bot}$, $\boxed{\bot}$, $\boxed{\bot}$, and $\boxed{\top}$, then reducing the result. Similarly, the BDD for $f \oplus g$ is obtained if we replace the sinks (39) by $\boxed{\bot}$, $\boxed{\top}$, $\boxed{\top}$, and $\boxed{\bot}$. (In this particular case $f \oplus g$ turns out to be the symmetric function $S_{1,4}(x_1, x_2, x_3, x_4)$, as computed in Fig. 9 of Section 7.1.2.) The melded diagram $f \diamond g$ contains all the information needed to compute *any* Boolean combination of $f$ and $g$; and the BDD for every such combination has at most $B(f \diamond g)$ nodes.

Clearly $B(f \diamond g) \le B(f) B(g)$, because each node of $f \diamond g$ corresponds to a node of $f$ and a node of $g$. Therefore the meld of small BDDs cannot be extremely large. Usually, in fact, melding produces a result that is considerably smaller than this worst-case upper bound, with something like $B(f) + B(g)$ nodes instead of $B(f) B(g)$. Exercise 60 discusses a sharper bound that sheds some light on why melds often turn out to be small. But exercises 59(b) and 63 present interesting examples where quadratic growth does occur.

Melding suggests a simple algorithm for synthesis: We can form an array of $B(f) B(g)$ nodes, with node $\alpha \diamond \alpha'$ in row $\alpha$ and column $\alpha'$ for every $\alpha$ in the BDD for $f$ and every $\alpha'$ in the BDD for $g$. Then we can convert the four sink nodes (39) to $\boxed{\bot}$ or $\boxed{\top}$ as desired, and apply Algorithm R to the root node $f \diamond g$. Voila — we've got the BDD for $f \wedge g$ or $f \oplus g$ or $f \vee \bar{g}$ or whatever.

The running time of this algorithm is clearly of order $B(f) B(g)$. We can reduce it to order $B(f \diamond g)$, because there's no need to fill in all of the matrix entries $\alpha \diamond \alpha'$; only the nodes that are reachable from $f \diamond g$ are relevant, and we can generate them on the fly when necessary. But even with this improvement in the

<!-- [Vol. 4A | Book Page 220 | PDF Page 237] -->
<a id="page-220"></a>

running time, the simple algorithm is unsatisfactory because of the requirement for $B(f) B(g)$ nodes in memory. When we deal with BDDs, time is cheap but space is expensive: Attempts to solve large problems tend to fail more often because of "spaceout" than because of "timeout." That's why Algorithm R was careful to perform its machinations with only one auxiliary link field per node.

The following algorithm solves the synthesis problem with working space of order $B(f \diamond g)$; in fact, it needs only about sixteen bytes per element of the BDD for $f \diamond g$. The algorithm is designed to be used as the main engine of a "Boolean function calculator," which represents functions as BDDs in compressed form on a sequential stack. The stack is maintained at the lower end of a large array called the *pool*. Each BDD on the stack is a sequence of *nodes*, which each have three fields $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$. The rest of the pool is available to hold temporary results called *templates*, which each have four fields $(\mathtt{L}, \mathtt{H}, \mathtt{LEFT}, \mathtt{RIGHT})$. A node typically occupies one octabyte of memory, while a template occupies two.

The purpose of Algorithm S is to examine the top two Boolean functions on the stack, $f$ and $g$, and to replace them by the Boolean combination $f \circ g$, where $\circ$ is one of the $16$ possible binary operators. This operator is identified by its $4$-bit truth table, $\mathit{op}$. For example, Algorithm S will form the BDD for $f \oplus g$ when $\mathit{op}$ is $(0110)_2 = 6$; it will deliver $f \wedge g$ when $\mathit{op} = 1$.

When the algorithm begins, operand $f$ appears in locations $[f_0\,.\,.\,g_0)$ of the pool, and operand $g$ appears in locations $[g_0\,.\,.\,\mathtt{NTOP})$. All higher locations $[\mathtt{NTOP}\,.\,.\,\mathtt{POOLSIZE})$ are available for storing the templates that the algorithm needs. Those templates will appear in locations $[\mathtt{TBOT}\,.\,.\,\mathtt{POOLSIZE})$ at the high end of the pool; the boundary markers $\mathtt{NTOP}$ and $\mathtt{TBOT}$ will change dynamically as the algorithm proceeds. The resulting BDD for $f \circ g$ will eventually be placed in locations $[f_0\,.\,.\,\mathtt{NTOP})$, taking over the space formerly occupied by $f$ and $g$. We assume that a template occupies the space of two nodes. Thus, the assignments "$t \leftarrow \mathtt{TBOT} - 2$, $\mathtt{TBOT} \leftarrow t$" allocate space for a new template, pointed to by $t$; the assignments "$p \leftarrow \mathtt{NTOP}$, $\mathtt{NTOP} \leftarrow p + 1$" allocate a new node $p$. For simplicity of exposition, Algorithm S does not check that the condition $\mathtt{NTOP} \le \mathtt{TBOT}$ remains valid throughout the process; but of course such tests are essential in practice. Exercise 69 remedies this oversight.

The input functions $f$ and $g$ are specified to Algorithm S as sequences of instructions $(I_{s-1}, \dots, I_1, I_0)$ and $(I'_{s'-1}, \dots, I'_1, I'_0)$, as in Algorithms B and C above. The lengths of these sequences are $s = B^+(f)$ and $s' = B^+(g)$, where
$$
B^+(f) = B(f) + [f \text{ is identically } 1] \tag{40}
$$
is the number of BDD nodes when the sink $\boxed{\bot}$ is forced to be present. For example, the two BDDs at the left of Fig. 24 could be specified by the instructions
$$
\begin{aligned}
I_5 &= (\bar{1}?\, 4 \mathbin{:} 3), &\quad I_3 &= (\bar{3}?\, 2 \mathbin{:} 1), \\
I_4 &= (\bar{2}?\, 0 \mathbin{:} 3), &\quad I_2 &= (\bar{4}?\, 0 \mathbin{:} 1);
\end{aligned}
\qquad\quad
\begin{aligned}
I'_7 &= (\bar{1}?\, 5 \mathbin{:} 6), &\quad I'_4 &= (\bar{3}?\, 2 \mathbin{:} 3), \\
I'_6 &= (\bar{2}?\, 1 \mathbin{:} 4), &\quad I'_3 &= (\bar{4}?\, 1 \mathbin{:} 0), \\
I'_5 &= (\bar{2}?\, 4 \mathbin{:} 1), &\quad I'_2 &= (\bar{4}?\, 0 \mathbin{:} 1);
\end{aligned}
\tag{41}
$$
as usual, $I_1$, $I_0$, $I'_1$, and $I'_0$ are the sinks. These instructions are packed into nodes, so that if $I_k = (\bar{v}_k?\, l_k \mathbin{:} h_k)$ we have $\mathtt{V}(f_0 + k) = v_k$, $\mathtt{LO}(f_0 + k) = l_k$, and

<!-- [Vol. 4A | Book Page 221 | PDF Page 238] -->
<a id="page-221"></a>

$\mathtt{HI}(f_0 + k) = h_k$ for $2 \le k < s$ when Algorithm S begins. Similar conventions apply to the instructions $I'_k$ that define $g$. Furthermore
$$
\mathtt{V}(f_0) = \mathtt{V}(f_0 + 1) = \mathtt{V}(g_0) = \mathtt{V}(g_0 + 1) = v_{\max} + 1, \tag{42}
$$
where we assume that $f$ and $g$ depend only on the variables $x_v$ for $1 \le v \le v_{\max}$.

Like the simple but space-hungry algorithm described earlier, Algorithm S proceeds in two phases: First it builds the BDD for $f \diamond g$, constructing templates so that every important meld $\alpha \diamond \alpha'$ is represented as a template $t$ for which
$$
\mathtt{LEFT}(t) = \alpha,\ \mathtt{RIGHT}(t) = \alpha',\ \mathtt{L}(t) = \text{LO}(\alpha \diamond \alpha'),\ \mathtt{H}(t) = \text{HI}(\alpha \diamond \alpha'). \tag{43}
$$
(The $\mathtt{L}$ and $\mathtt{H}$ fields point to templates, not nodes.) Then the second phase reduces these templates, using a procedure similar to Algorithm R; it changes template $t$ from (43) to
$$
\begin{gathered}
\mathtt{LEFT}(t) = {\sim}\kappa(t), \quad \mathtt{RIGHT}(t) = \tau(t), \\
\qquad\qquad \mathtt{L}(t) = \tau(\text{LO}(\alpha \diamond \alpha')), \quad \mathtt{H}(t) = \tau(\text{HI}(\alpha \diamond \alpha')),
\end{gathered}
\tag{44}
$$
where $\tau(t)$ is the unique template to which $t$ has been reduced, and where $\kappa(t)$ is the "clone" of $t$ if $\tau(t) = t$. Every reduced template $t$ corresponds to an instruction node in the BDD of $f \circ g$, and $\kappa(t)$ is the index of this node relative to position $f_0$ in the stack. (Setting $\mathtt{LEFT}(t)$ to ${\sim}\kappa(t)$ instead of $\kappa(t)$ is a sneaky trick that makes steps S7–S10 run faster.) Special overlapping templates are permanently reserved for sinks at the *bottom* of the pool, so that we always have
$$
\mathtt{LEFT}(0) = {\sim}0,\ \ \mathtt{RIGHT}(0) = 0,\ \ \mathtt{LEFT}(1) = {\sim}1,\ \ \mathtt{RIGHT}(1) = 1, \tag{45}
$$
in accord with the conventions of (42) and (44).

We needn't make a template for $\alpha \diamond \alpha'$ when the value of $\alpha \circ \alpha'$ is obviously constant. For example, if we're computing $f \wedge g$, we know that $\alpha \diamond \alpha'$ will eventually reduce to $\boxed{\bot}$ if $\alpha = 0$ or $\alpha' = 0$. Such simplifications are discovered by a subroutine called $\mathit{find\_level}(f, g)$, which returns the positive integer $j$ if the root of $f \diamond g$ begins with the branch $\textcircled{$j$}$, unless $f \circ g$ clearly has a constant value; in the latter case, $\mathit{find\_level}(f, g)$ returns the value $-(f \circ g)$, which is $0$ or $-1$. The procedure is slightly technical, but simple, using the global truth table $\mathit{op}$:
$$
\begin{aligned}
&\text{Subroutine } \mathit{find\_level}(f, g)\text{, with local variable } t\text{:} \\
&\text{If } f \le 1 \text{ and } g \le 1\text{, return } -((\mathit{op} \gg (3 - 2f - g)) \mathbin{\&} 1)\text{, which is } -(f \circ g)\text{.} \\
&\text{If } f \le 1 \text{ and } g > 1\text{, set } t \leftarrow (f?\, \mathit{op} \mathbin{\&} 3 \mathbin{:} \mathit{op} \gg 2)\text{; return } 0 \text{ if } t = 0,\ -1 \text{ if } t = 3\text{.} \\
&\text{If } f > 1 \text{ and } g \le 1\text{, set } t \leftarrow (g?\, \mathit{op} \mathbin{:} \mathit{op} \gg 1) \mathbin{\&} 5\text{; return } 0 \text{ if } t = 0,\ -1 \text{ if } t = 5\text{.} \\
&\text{Otherwise return } \min(\mathtt{V}(f_0 + f), \mathtt{V}(g_0 + g))\text{.}
\end{aligned}
\tag{46}
$$

The main difficulty that faces us, when generating a template for a descendant of $\alpha \diamond \alpha'$ according to (37), is to decide whether or not such a template already exists — and if so, to link to it. The best way to solve such problems is usually to use a hash table; but then we must decide where to put such a table, and how much extra space to devote to it. Alternatives such as binary search trees would be much easier to adapt to our purposes, but they would add an unwanted factor of $\log B(f \diamond g)$ to the running time. The synthesis problem can

<!-- [Vol. 4A | Book Page 222 | PDF Page 239] -->
<a id="page-222"></a>

actually be solved in worst-case time and space $O(B(f \diamond g))$ by using a bucket sort method analogous to Algorithm R (see exercise 72); but that solution is complicated and somewhat awkward.

Fortunately there's a nice way out of this dilemma, requiring almost no extra memory and only modestly complex code, if we generate the templates one level at a time. Before generating the templates for level $l$, we'll know the number $N_l$ of templates to be requested on that level. So we can temporarily allocate space for $2^b$ templates at the top of the currently free area, where $b = \lceil \lg N_l \rceil$, and put new templates there while hashing into the same area. The idea is to use chaining with separate lists, as in Fig. 38 of Section 6.4; the $\mathtt{H}$ and $\mathtt{L}$ fields of our templates and potential templates play the roles of heads and links in that illustration, while the keys appear in $(\mathtt{LEFT}, \mathtt{RIGHT})$. Here's the logic, in detail:
$$
\begin{aligned}
&\text{Subroutine } \mathit{make\_template}(f, g)\text{, with local variable } t\text{:} \\
&\text{Set } h \leftarrow \mathtt{HBASE} + 2\bigl(((314159257f + 271828171g) \bmod 2^d) \gg (d - b)\bigr)\text{, where } d \\
&\text{is a convenient upper bound on the size of a pointer (usually } d = 32\text{). Then} \\
&\text{set } t \leftarrow \mathtt{H}(h)\text{. While } t \ne \Lambda \text{ and either } \mathtt{LEFT}(t) \ne f \text{ or } \mathtt{RIGHT}(t) \ne g\text{, set} \\
&t \leftarrow \mathtt{L}(t)\text{. If } t = \Lambda\text{, set } t \leftarrow \mathtt{TBOT} - 2,\ \mathtt{TBOT} \leftarrow t,\ \mathtt{LEFT}(t) \leftarrow f,\ \mathtt{RIGHT}(t) \leftarrow g, \\
&\mathtt{L}(t) \leftarrow \mathtt{H}(h)\text{, and } \mathtt{H}(h) \leftarrow t\text{. Finally, return the value } t\text{.}
\end{aligned}
\tag{47}
$$
The calling routine in steps S4 and S5 ensures that $\mathtt{NTOP} \le \mathtt{HBASE} \le \mathtt{TBOT}$.

This breadth-first, level-at-a-time strategy for constructing the templates has an added payoff, because it promotes "locality of reference": Memory accesses tend to be confined to nearby locations that have recently been seen, hence controlled in such a way that cache misses and page faults are significantly reduced. Furthermore, the eventual BDD nodes placed on the stack will also appear in order, so that all branches on the same variable appear consecutively.

**Algorithm S** (*Breadth-first synthesis of BDDs*). This algorithm computes the BDD for $f \circ g$ as described above, using subroutines (46) and (47). Auxiliary arrays $\mathtt{LSTART}[l]$, $\mathtt{LCOUNT}[l]$, $\mathtt{LLIST}[l]$, and $\mathtt{HLIST}[l]$ are used for $0 \le l \le v_{\max}$.

- **S1.** [Initialize.] Set $f \leftarrow g_0 - 1 - f_0$, $g \leftarrow \mathtt{NTOP} - 1 - g_0$, and $l \leftarrow \mathit{find\_level}(f, g)$. See exercise 66 if $l \le 0$. Otherwise set $\mathtt{LSTART}[l - 1] \leftarrow \mathtt{POOLSIZE}$, and $\mathtt{LLIST}[k] \leftarrow \mathtt{HLIST}[k] \leftarrow \Lambda$, $\mathtt{LCOUNT}[k] \leftarrow 0$ for $l < k \le v_{\max}$. Set $\mathtt{TBOT} \leftarrow \mathtt{POOLSIZE} - 2$, $\mathtt{LEFT}(\mathtt{TBOT}) \leftarrow f$, and $\mathtt{RIGHT}(\mathtt{TBOT}) \leftarrow g$.
- **S2.** [Scan the level-$l$ templates.] Set $\mathtt{LSTART}[l] \leftarrow \mathtt{TBOT}$ and $t \leftarrow \mathtt{LSTART}[l - 1]$. While $t > \mathtt{TBOT}$, schedule requests for future levels by doing the following:
  > Set $t \leftarrow t - 2$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$,
  > $\quad \mathit{ll} \leftarrow \mathit{find\_level}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{LO}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{LO}(g_0 + g) \mathbin{:} g)\bigr)$,
  > $\quad \mathit{lh} \leftarrow \mathit{find\_level}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{HI}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{HI}(g_0 + g) \mathbin{:} g)\bigr)$.
  > If $\mathit{ll} \le 0$, set $\mathtt{L}(t) \leftarrow -\mathit{ll}$; otherwise set $\mathtt{L}(t) \leftarrow \mathtt{LLIST}[\mathit{ll}]$, $\mathtt{LLIST}[\mathit{ll}] \leftarrow t$, $\mathtt{LCOUNT}[\mathit{ll}] \leftarrow \mathtt{LCOUNT}[\mathit{ll}] + 1$. If $\mathit{lh} \le 0$, set $\mathtt{H}(t) \leftarrow -\mathit{lh}$; otherwise set $\mathtt{H}(t) \leftarrow \mathtt{HLIST}[\mathit{lh}]$, $\mathtt{HLIST}[\mathit{lh}] \leftarrow t$, $\mathtt{LCOUNT}[\mathit{lh}] \leftarrow \mathtt{LCOUNT}[\mathit{lh}] + 1$.
- **S3.** [Done with phase one?] Go to S6 if $l = v_{\max}$. Otherwise set $l \leftarrow l + 1$, and return to S2 if $\mathtt{LCOUNT}[l] = 0$.

<!-- [Vol. 4A | Book Page 223 | PDF Page 240] -->
<a id="page-223"></a>

- **S4.** [Initialize for hashing.] Set $b \leftarrow \lceil \lg \mathtt{LCOUNT}[l] \rceil$, $\mathtt{HBASE} \leftarrow \mathtt{TBOT} - 2^{b+1}$, and $\mathtt{H}(\mathtt{HBASE} + 2k) \leftarrow \Lambda$ for $0 \le k < 2^b$.
- **S5.** [Make the level-$l$ templates.] Set $t \leftarrow \mathtt{LLIST}[l]$. While $t \ne \Lambda$, set $s \leftarrow \mathtt{L}(t)$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$, $\mathtt{L}(t) \leftarrow \mathit{make\_template}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{LO}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{LO}(g_0 + g) \mathbin{:} g)\bigr)$, $t \leftarrow s$. (We're half done.) Then set $t \leftarrow \mathtt{HLIST}[l]$. While $t \ne \Lambda$, set $s \leftarrow \mathtt{H}(t)$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$, $\mathtt{H}(t) \leftarrow \mathit{make\_template}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{HI}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{HI}(g_0 + g) \mathbin{:} g)\bigr)$, $t \leftarrow s$. (Now the other half is done.) Go back to step S2.
- **S6.** [Prepare for phase two.] (At this point it's safe to obliterate the nodes of $f$ and $g$, because we've built all the templates (43). Now we'll convert them to form (44). Note that $\mathtt{V}(f_0) = \mathtt{V}(f_0 + 1) = v_{\max} + 1$.) Set $\mathtt{NTOP} \leftarrow f_0 + 2$.
- **S7.** [Bucket sort.] Set $t \leftarrow \mathtt{LSTART}[l - 1]$. Do the following while $t > \mathtt{LSTART}[l]$:
  > Set $t \leftarrow t - 2$, $\mathtt{L}(t) \leftarrow \mathtt{RIGHT}(\mathtt{L}(t))$, and $\mathtt{H}(t) \leftarrow \mathtt{RIGHT}(\mathtt{H}(t))$.
  > If $\mathtt{L}(t) = \mathtt{H}(t)$, set $\mathtt{RIGHT}(t) \leftarrow \mathtt{L}(t)$. (This branch is redundant.)
  > Otherwise set $\mathtt{RIGHT}(t) \leftarrow -1$, $\mathtt{LEFT}(t) \leftarrow \mathtt{LEFT}(\mathtt{L}(t))$, $\mathtt{LEFT}(\mathtt{L}(t)) \leftarrow t$.
- **S8.** [Restore clone addresses.] If $t = \mathtt{LSTART}[l - 1]$, set $t \leftarrow \mathtt{LSTART}[l] - 2$ and go to S9. Otherwise, if $\mathtt{LEFT}(t) < 0$, set $\mathtt{LEFT}(\mathtt{L}(t)) \leftarrow \mathtt{LEFT}(t)$. Set $t \leftarrow t + 2$ and repeat step S8.
- **S9.** [Done with level?] Set $t \leftarrow t + 2$. If $t = \mathtt{LSTART}[l - 1]$, go to S12. Otherwise, if $\mathtt{RIGHT}(t) \ge 0$ repeat step S9.
- **S10.** [Examine a bucket.] (Suppose $\mathtt{L}(t_1) = \mathtt{L}(t_2) = \mathtt{L}(t_3)$, where $t_1 > t_2 > t_3 = t$ and no other templates on level $l$ have this $\mathtt{L}$ value. Then at this point we have $\mathtt{LEFT}(t_3) = t_2$, $\mathtt{LEFT}(t_2) = t_1$, $\mathtt{LEFT}(t_1) < 0$, and $\mathtt{RIGHT}(t_1) = \mathtt{RIGHT}(t_2) = \mathtt{RIGHT}(t_3) = -1$.) Set $s \leftarrow t$. While $s > 0$, do the following: Set $r \leftarrow \mathtt{H}(s)$, $\mathtt{RIGHT}(s) \leftarrow \mathtt{LEFT}(r)$; if $\mathtt{LEFT}(r) < 0$, set $\mathtt{LEFT}(r) \leftarrow s$; and set $s \leftarrow \mathtt{LEFT}(s)$. Finally set $s \leftarrow t$ again.
- **S11.** [Make clones.] If $s < 0$, go back to step S9. Otherwise if $\mathtt{RIGHT}(s) \ge 0$, set $s \leftarrow \mathtt{LEFT}(s)$. Otherwise set $r \leftarrow \mathtt{LEFT}(s)$, $\mathtt{LEFT}(\mathtt{H}(s)) \leftarrow \mathtt{RIGHT}(s)$, $\mathtt{RIGHT}(s) \leftarrow s$, $q \leftarrow \mathtt{NTOP}$, $\mathtt{NTOP} \leftarrow q + 1$, $\mathtt{LEFT}(s) \leftarrow {\sim}(q - f_0)$, $\mathtt{LO}(q) \leftarrow {\sim}\mathtt{LEFT}(\mathtt{L}(s))$, $\mathtt{HI}(q) \leftarrow {\sim}\mathtt{LEFT}(\mathtt{H}(s))$, $\mathtt{V}(q) \leftarrow l$, $s \leftarrow r$. Repeat step S11.
- **S12.** [Loop on $l$.] Set $l \leftarrow l - 1$. Return to S7 if $\mathtt{LSTART}[l] < \mathtt{POOLSIZE}$. Otherwise, if $\mathtt{RIGHT}(\mathtt{POOLSIZE} - 2) = 0$, set $\mathtt{NTOP} \leftarrow \mathtt{NTOP} - 1$ (because $f \circ g$ is identically $0$). $\blacksquare$

As usual, the best way to understand an algorithm like this is to trace through an example. Exercise 67 discusses what Algorithm S does when it is asked to compute $f \wedge g$, given the BDDs in (41).

Algorithm S can be used, for example, to construct the BDDs for interesting functions such as the "monotone-function function" $\mu_n(x_1, \dots, x_{2^n})$, which is true if and only if $x_1 \dots x_{2^n}$ is the truth table of a monotone function:
$$
\mu_n(x_1, \dots, x_{2^n}) = \bigwedge_{0 \le i \subseteq j < 2^n} [x_{i+1} \le x_{j+1}]. \tag{48}
$$

<!-- [Vol. 4A | Book Page 224 | PDF Page 241] -->
<a id="page-224"></a>

![Fig. 25. \mu_2(x_1, x_3, x_5, x_7) \wedge \mu_2(x_2, x_4, x_6, x_8) \wedge G_8(x_1, \dots, x_8) = \mu_3(x_1, \dots, x_8), as computed by Algorithm S.](../../assets/vol4a/fig_7_1_4_25.png)

**Fig. 25.** $\mu_2(x_1, x_3, x_5, x_7) \wedge \mu_2(x_2, x_4, x_6, x_8) \wedge G_8(x_1, \dots, x_8) = \mu_3(x_1, \dots, x_8)$, as computed by Algorithm S.

Starting with $\mu_0(x_1) = 1$, this function satisfies the recursion relation
$$
\begin{aligned}
\mu_n(x_1, \dots, x_{2^n}) &= \\
&\mkern-50mu \mu_{n-1}(x_1, x_3, \dots, x_{2^n-1}) \wedge \mu_{n-1}(x_2, x_4, \dots, x_{2^n}) \wedge G_{2^n}(x_1, \dots, x_{2^n}),
\end{aligned}
\tag{49}
$$
where $G_{2^n}(x_1, \dots, x_{2^n}) = [x_1 \le x_2] \wedge [x_3 \le x_4] \wedge \cdots \wedge [x_{2^n-1} \le x_{2^n}]$. So its BDD is easy to obtain with a BDD calculator like Algorithm S: The BDDs for $\mu_{n-1}(x_1, x_3, \dots, x_{2^n-1})$ and $\mu_{n-1}(x_2, x_4, \dots, x_{2^n})$ are simple variants of the one for $\mu_{n-1}(x_1, x_2, \dots, x_{2^{n-1}})$, and $G_{2^n}$ has an extremely simple BDD (see Fig. 25).

Repeating this process six times will produce the BDD for $\mu_6$, which has $103{,}924$ nodes. There are exactly $7{,}828{,}354$ monotone Boolean functions of six variables (see exercise 5.3.4–31); this BDD nicely characterizes them all, and we need only about $4.8$ million memory accesses to compute it with Algorithm S. Furthermore, $6.7$ billion mems will suffice to compute the BDD for $\mu_7$, which has $155{,}207{,}320$ nodes and characterizes $2{,}414{,}682{,}040{,}998$ monotone functions.

We must stop there, however; the size of the next case, $B(\mu_8)$, turns out to be a whopping $69{,}258{,}301{,}585{,}604$ (see exercise 77).

**Synthesis in a BDD base.** Another approach is called for when we're dealing with many functions at once instead of computing a single BDD on the fly. The functions of a BDD base often share common subfunctions, as in (36). Algorithm S is designed to take disjoint BDDs and to combine them efficiently, afterwards destroying the originals; but in many cases we would rather form combinations of functions whose BDDs overlap. Furthermore, after forming a new function $f \wedge g$, say, we might want to keep $f$ and $g$ around for future use; indeed, the new function might well share nodes with $f$ or $g$ or both.

Let's therefore consider the design of a general-purpose toolkit for manipulating a collection of Boolean functions. BDDs are especially attractive for

<!-- [Vol. 4A | Book Page 225 | PDF Page 242] -->
<a id="page-225"></a>

this purpose because most of the necessary operations have a simple recursive formulation. We know that every nonconstant Boolean function can be written
$$
f(x_1, x_2, \dots, x_n) = (\bar{x}_v?\, f_l \mathbin{:} f_h), \tag{50}
$$
where $v = f_v$ indexes the first variable on which $f$ depends, and where we have
$$
f_l = f(0, \dots, 0, x_{v+1}, \dots, x_n); \qquad f_h = f(1, \dots, 1, x_{v+1}, \dots, x_n). \tag{51}
$$
This rule corresponds to branch node $\textcircled{$v$}$ at the top of the BDD for $f$; and the rest of the BDD follows by using (50) and (51) recursively, until we reach constant functions that correspond to $\boxed{\bot}$ or $\boxed{\top}$. A similar recursion defines any combination of two functions, $f \circ g$: For if $f$ and $g$ aren't both constant, we have
$$
f(x_1, \dots, x_n) = (\bar{x}_v?\, f_l \mathbin{:} f_h) \quad \text{and} \quad g(x_1, \dots, x_n) = (\bar{x}_v?\, g_l \mathbin{:} g_h), \tag{52}
$$
where $v = \min(f_v, g_v)$ and where $f_l, f_h, g_l, g_h$ are given by (51). Then, presto,
$$
f \circ g = (\bar{x}_v?\, f_l \circ g_l \mathbin{:} f_h \circ g_h). \tag{53}
$$
This important formula is another way of stating the rule by which we defined melding, Eq. (37).

*Caution:* The notations above need to be understood carefully, because the subfunctions $f_l$ and $f_h$ in (50) might not be the same as the $f_l$ and $f_h$ in (52). Suppose, for example, that $f = x_2 \vee x_3$ while $g = x_1 \oplus x_3$. Then Eq. (50) holds with $f_v = 2$ and $f = (\bar{x}_2?\, f_l \mathbin{:} f_h)$, where $f_l = x_3$ and $f_h = 1$. We also have $g_v = 1$ and $g = (\bar{x}_1?\, x_3 \mathbin{:} \bar{x}_3)$. But in (52) we use the same branch variable $x_v$ for both functions, and $v = \min(f_v, g_v) = 1$ in our example; so Eq. (52) holds with $f = (\bar{x}_1?\, f_l \mathbin{:} f_h)$ and $f_l = f_h = x_2 \vee x_3$.

Every node of a BDD base represents a Boolean function. Furthermore, a BDD base is reduced; therefore two of its functions or subfunctions are equal if and only if they correspond to exactly the same node. (This convenient uniqueness property was *not* true in Algorithm S.)

Formulas (51)–(53) immediately suggest a recursive way to compute $f \wedge g$:
$$
\text{AND}(f, g) = \begin{cases}
\text{If } f \wedge g \text{ has an obvious value, return it.} \\
\text{Otherwise represent } f \text{ and } g \text{ as in (52);} \\
\text{compute } r_l \leftarrow \text{AND}(f_l, g_l) \text{ and } r_h \leftarrow \text{AND}(f_h, g_h)\text{;} \\
\text{return the function } (\bar{x}_v?\, r_l \mathbin{:} r_h)\text{.}
\end{cases}
\tag{54}
$$
(Recursions always need to terminate when a sufficiently simple case arises. The "obvious" values in the first line correspond to the terminal cases $f \wedge 1 = f$, $1 \wedge g = g$, $f \wedge 0 = 0 \wedge g = 0$, and $f \wedge g = f$ when $f = g$.) When $f$ and $g$ are the functions in our example above, (54) reduces $f \wedge g$ to the computation of $(x_2 \vee x_3) \wedge x_3$ and $(x_2 \vee x_3) \wedge \bar{x}_3$. Then $(x_2 \vee x_3) \wedge x_3$ reduces to $x_3 \wedge x_3$ and $1 \wedge x_3$; etc.

But (54) is problematic if we simply implement it as stated, because every nonterminal step launches two more instances of the recursion. The computation explodes, with $2^k$ instances of $\text{AND}$ when we're $k$ levels deep!

Fortunately there's a good way to avoid that blowup. Since $f$ has only $B(f)$ different subfunctions, at most $B(f) B(g)$ distinctly different calls of $\text{AND}$ can

<!-- [Vol. 4A | Book Page 226 | PDF Page 243] -->
<a id="page-226"></a>

arise. To keep a lid on the computations, we just need to remember what we've done before, by making a *memo* of the fact that $f \wedge g = r$ just before returning $r$ as the computed value. Then when the same subproblem occurs later, we can retrieve the memo and say, "Hey, we've already been there and done that." Previously solved cases thereby become terminal; only distinct subproblems can generate new ones. (Chapter 8 will discuss this memoization technique in detail.)

The algorithm in (54) also glosses over another problem: It's not so easy to "return the function $(\bar{x}_v?\, r_l \mathbin{:} r_h)$," because we must keep the BDD base reduced. If $r_l = r_h$, we should return the node $r_l$; and if $r_l \ne r_h$, we need to decide whether the branch node $(\bar{x}_v?\, r_l \mathbin{:} r_h)$ already exists, before creating a new one.

Thus we need to maintain additional information, besides the BDD nodes themselves. We need to keep memos of problems already solved; we also need to be able to find a node by its content, instead of by its address. The search algorithms of Chapter 6 now come to our rescue by telling us how to do both of these things, for example by hashing. To record a memo that $f \wedge g = r$, we can hash the key ‘$(f, \wedge, g)$’ and associate it with the value $r$; to record the existence of an existing node $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$, we can hash the key ‘$(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$’ and associate it with that node's memory address.

The dictionary of all existing nodes $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$ in a BDD base is traditionally called the *unique table*, because we use it to enforce the all-important uniqueness criterion that forbids duplication. Instead of putting all that information into one giant dictionary, however, it turns out to be better to maintain a collection of smaller unique tables, one for each variable $\mathtt{V}$. With such separate tables we can efficiently find all nodes that branch on a particular variable.

The memos are handy, but they aren't as crucial as the unique table entries. If we happen to forget the isolated fact that $f \wedge g = r$, we can always recompute it again later. Exponential blowup won't be worrisome, if the answers to the subproblems $f_l \wedge g_l$ and $f_h \wedge g_h$ are still remembered with high probability. Therefore we can use a less expensive method to store memos, designed to do a pretty-good-but-not-perfect job of retrieval: After hashing the key ‘$(f, \wedge, g)$’ to a table position $p$, we need look for a memo only in that one position, not bothering to consider collisions with other keys. If several keys all share the same hash address, position $p$ will record only the most recent relevant memo. This simplified scheme will still be adequate in practice, as long as the hash table is large enough. We shall call such a near-perfect table the *memo cache*, because it is analogous to the hardware caches by which a computer tries to remember significant values that it has dealt with in relatively slow storage units.

Okay, let's flesh out algorithm (54) by explicitly stating how it interacts with the unique tables and the memo cache:
$$
\text{AND}(f, g) = \begin{cases}
\text{If } f \wedge g \text{ has an obvious value, return it.} \\
\text{Otherwise, if } f \wedge g = r \text{ is in the memo cache, return } r\text{.} \\
\text{Otherwise represent } f \text{ and } g \text{ as in (52);} \\
\text{compute } r_l \leftarrow \text{AND}(f_l, g_l) \text{ and } r_h \leftarrow \text{AND}(f_h, g_h)\text{;} \\
\text{set } r \leftarrow \text{UNIQUE}(v, r_l, r_h)\text{, using Algorithm U;} \\
\text{put ‘} f \wedge g = r \text{’ into the memo cache, and return } r\text{.}
\end{cases}
\tag{55}
$$

<!-- [Vol. 4A | Book Page 227 | PDF Page 244] -->
<a id="page-227"></a>

**Algorithm U** (*Unique table lookup*). Given $(v, p, q)$, where $v$ is an integer while $p$ and $q$ point to nodes of a BDD base with variable rank $> v$, this algorithm returns a pointer to a node $\text{UNIQUE}(v, p, q)$ that represents the function $(\bar{x}_v?\, p \mathbin{:} q)$. A new node is added to the base if that function wasn't already present.

- **U1.** [Easy case?] If $p = q$, return $p$.
- **U2.** [Check the table.] Search variable $x_v$'s unique table using the key $(p, q)$. If the search successfully finds the value $r$, return $r$.
- **U3.** [Create a node.] Allocate a new node $r$, and set $\mathtt{V}(r) \leftarrow v$, $\mathtt{LO}(r) \leftarrow p$, $\mathtt{HI}(r) \leftarrow q$. Put $r$ into $x_v$'s unique table using the key $(p, q)$. Return $r$. $\blacksquare$

Notice that we needn't zero out the memo cache after finishing a top-level computation of $\text{AND}(f, g)$. Each memo that we have made states a relationship between nodes of the structure; those facts are still valid, and they might be useful later when we want to compute $\text{AND}(f, g)$ for new functions $f$ and $g$.

A refinement of (55) will enhance that method further, namely to swap $f \leftrightarrow g$ if we discover that $f > g$ when $f \wedge g$ isn't obvious. Then we won't have to waste time computing $f \wedge g$ when we've already computed $g \wedge f$.

With simple changes to (55), the other binary operators $\text{OR}(f, g)$, $\text{XOR}(f, g)$, $\text{BUTNOT}(f, g)$, $\text{NOR}(f, g)$, $\dots$ can also be computed readily; see exercise 81.

The combination of (55) and Algorithm U looks considerably simpler than Algorithm S. Thus one might well ask, why should anybody bother to learn the other method? Its breadth-first approach seems quite complex by comparison with the "depth-first" order of computation in the recursive structure of (55); yet Algorithm S is able to deal only with BDDs that are disjoint, while Algorithm U and recursions like (55) apply to any BDD base.

Appearances can, however, be deceiving: Algorithm S has been described at a low level, with every change to every element of its data structures spelled out explicitly. By contrast, the high-level descriptions in (55) and Algorithm U assume that a substantial infrastructure exists behind the scenes. The memo cache and the unique tables need to be set up, and their sizes need to be carefully adjusted as the BDD base grows or contracts. When all is said and done, the total length of a program that implements Algorithms (55) and U properly "from scratch" is roughly ten times the length of a similar program for Algorithm S.

Indeed, the maintenance of a BDD base involves interesting questions of dynamic storage allocation, because we want to free up memory space when nodes are no longer accessible. Algorithm S solves this problem in a last-in-first-out manner, by simply keeping its nodes and templates on sequential stacks, and by making do with a single small hash table that can easily be integrated with the other data. A general BDD base, however, requires a more intricate system.

The best way to maintain a dynamic BDD base is probably to use *reference counters*, as discussed in Section 2.3.5, because BDDs are acyclic by definition. Therefore let's assume that every BDD node has a $\mathtt{REF}$ field, in addition to $\mathtt{V}$, $\mathtt{LO}$, and $\mathtt{HI}$. The $\mathtt{REF}$ field tells us how many references exist to this node, either from $\mathtt{LO}$ or $\mathtt{HI}$ pointers in other nodes or from external root pointers $F_j$ as in (36). For example, the $\mathtt{REF}$ fields for the nodes labeled $\textcircled{3}$ in (36) are respectively $4$,

<!-- [Vol. 4A | Book Page 228 | PDF Page 245] -->
<a id="page-228"></a>

$1$, and $2$; and all of the nodes labeled $\textcircled{2}$ or $\textcircled{4}$ or $\textcircled{6}$ in that example have $\mathtt{REF} = 1$. Exercise 82 discusses the somewhat tricky issue of how to increase and decrease $\mathtt{REF}$ counts properly in the midst of a recursive computation.

A node becomes *dead* when its reference count becomes zero. When that happens, we should decrease the $\mathtt{REF}$ fields of the two nodes below it; and then they too might die in the same manner, recursively spreading the plague.

But a dead node needn't be removed from memory immediately. It still represents a potentially useful Boolean function, and we might discover that we need that function again as our computation proceeds. For example, we might find a dead node in step U2, because pointers from the unique table don't get counted as references. Likewise, in (55), we might accidentally stumble across a cache memo telling us that $f \wedge g = r$, when $r$ is currently dead. In such cases, node $r$ comes back to life. (And we must increase the $\mathtt{REF}$ counts of its $\mathtt{LO}$ and $\mathtt{HI}$ descendants, possibly resurrecting them recursively in the same fashion.)

Periodically, however, we will want to reclaim memory space by removing the deadbeats. Then we must do two things: We must purge all memos from the cache for which either $f$, $g$, or $r$ is dead; and we must remove all dead nodes from memory and from their unique tables. See exercise 84 for typical heuristic strategies by which an automated system might decide when to invoke such cleanups and when to resize the tables dynamically.

Because of the extra machinery that is needed to support a BDD base, Algorithm U and top-down recursions like (55) cannot be expected to match the efficiency of Algorithm S on one-shot examples such as the monotone-function function $\mu_n$ in (49). The running time is approximately quadrupled when the more general approach is applied to this example, and the memory requirement grows by a factor of about $2.4$.

But a BDD base really begins to shine in numerous other applications. Suppose, for example, that we want the formulas for each bit of the product of two binary numbers,
$$
(z_1 \dots z_{m+n})_2 = (x_1 \dots x_m)_2 \times (y_1 \dots y_n)_2. \tag{56}
$$
Clearly $z_1 \dots z_m = 0 \dots 0$ when $n = 0$, and the simple recurrence
$$
(x_1 \dots x_m)_2 \times (y_1 \dots y_n y_{n+1})_2 = (z_1 \dots z_{m+n} 0)_2 + (x_1 \dots x_m)_2 y_{n+1} \tag{57}
$$
allows us to increase $n$ by $1$. This recurrence is easy to code for a BDD base. Here's what we get when $m = n = 3$, with subscripts chosen to match the analogous diagram for binary addition in (36):

![Equation (58): BDD base for 3-bit by 3-bit binary multiplication](../../assets/vol4a/eq_7_1_4_58.png)
$$
\begin{array}{r}
x_1 x_3 x_5 \\
\times\ x_2 x_4 x_6 \\
\hline
\cdot\ \ \cdot\ \ \cdot \\
\cdot\ \ \cdot\ \ \cdot\phantom{\ \ \cdot} \\
\cdot\ \ \cdot\ \ \cdot\phantom{\ \ \cdot\ \ \cdot} \\
\hline
f_6 f_5 f_4 f_3 f_2 f_1
\end{array}
\qquad \text{[BDD base for 3-bit multiplication with roots } F_6, F_1, F_5, F_3, F_2, F_4\text{]} \tag{58}
$$

<!-- [Vol. 4A | Book Page 229 | PDF Page 246] -->
<a id="page-229"></a>

Clearly multiplication is much more complicated than addition, bitwise. (Indeed, if it weren't, factorization wouldn't be so hard.) The corresponding BDD base for binary multiplication when $m = n = 16$ is huge, with $B(f_1, \dots, f_{32}) = 136{,}398{,}751$ nodes. It can be found after doing about $56$ gigamems of calculation with Algorithm U, in $6.3$ gigabytes of memory — including some $1.9$ billion invocations of recursive subroutines, with hundreds of dynamic resizings of the unique tables and the memo cache, plus dozens of timely garbage collections. A similar calculation with Algorithm S would be almost unthinkable, although the individual functions in this particular example do not share many common subfunctions: It turns out that $B(f_1) + \cdots + B(f_{32}) = 168{,}640{,}131$, with the maximum occurring at the "middle bit," $B(f_{16}) = 38{,}174{,}143$.

**\*Ternary operations.** Given three Boolean functions $f = f(x_1, \dots, x_n)$, $g = g(x_1, \dots, x_n)$, and $h = h(x_1, \dots, x_n)$, not all constant, we can generalize (52) to
$$
f = (\bar{x}_v?\, f_l \mathbin{:} f_h) \quad \text{and} \quad g = (\bar{x}_v?\, g_l \mathbin{:} g_h) \quad \text{and} \quad h = (\bar{x}_v?\, h_l \mathbin{:} h_h), \tag{59}
$$
by taking $v = \min(f_v, g_v, h_v)$. Then, for example, (53) generalizes to
$$
\langle f g h \rangle = \bigl(\bar{x}_v?\, \langle f_l g_l h_l \rangle \mathbin{:} \langle f_h g_h h_h \rangle\bigr); \tag{60}
$$
and similar formulas hold for *any* ternary operation on $f$, $g$, and $h$, including
$$
(\bar{f}?\, g \mathbin{:} h) = \bigl(\bar{x}_v?\, (\bar{f}_l?\, g_l \mathbin{:} h_l) \mathbin{:} (\bar{f}_h?\, g_h \mathbin{:} h_h)\bigr). \tag{61}
$$
(The reader of these formulas will please forgive the two meanings of ‘$h$’ in ‘$h_h$’.)

Now it's easy to generalize (55) to ternary combinations like multiplexing:
$$
\text{MUX}(f, g, h) = \begin{cases}
\text{If } (\bar{f}?\, g \mathbin{:} h) \text{ has an obvious value, return it.} \\
\text{Otherwise, if } (\bar{f}?\, g \mathbin{:} h) = r \text{ is in the memo cache, return } r\text{.} \\
\text{Otherwise represent } f,\ g\text{, and } h \text{ as in (59);} \\
\text{compute } r_l \leftarrow \text{MUX}(f_l, g_l, h_l) \text{ and } r_h \leftarrow \text{MUX}(f_h, g_h, h_h)\text{;} \\
\text{set } r \leftarrow \text{UNIQUE}(v, r_l, r_h)\text{, using Algorithm U;} \\
\text{put ‘} (\bar{f}?\, g \mathbin{:} h) = r \text{’ into the memo cache, and return } r\text{.}
\end{cases}
\tag{62}
$$
(See exercises 86 and 87.) The running time is $O(B(f) B(g) B(h))$. The memo cache must now be consulted with a more complex key than before, including *three* pointers $(f, g, h)$ instead of two, together with a code for the relevant operation. But each memo $(\mathit{op}, f, g, h, r)$ can still be represented conveniently in, say, two octabytes, if the number of distinct pointer addresses is at most $2^{31}$.

The ternary operation $f \wedge g \wedge h$ is an interesting special case. We could compute it with two invocations of (55), either as $\text{AND}(f, \text{AND}(g, h))$ or as $\text{AND}(g, \text{AND}(h, f))$ or as $\text{AND}(h, \text{AND}(f, g))$; or we could use a ternary subroutine, $\text{ANDAND}(f, g, h)$, analogous to (62). This ternary routine first sorts the operands so that the pointers satisfy $f \le g \le h$. Then if $f = 0$, it returns $0$; if $f = 1$ or $f = g$, it returns $\text{AND}(g, h)$; if $g = h$ it returns $\text{AND}(f, g)$; otherwise $1 < f < g < h$ and the operation remains ternary at the current level of recursion.

Suppose, for example, that $f = \mu_5(x_1, x_3, \dots, x_{63})$, $g = \mu_5(x_2, x_4, \dots, x_{64})$, and $h = G_{64}(x_1, \dots, x_{64})$, as in Eq. (49). The computation $\text{AND}(f, \text{AND}(g, h))$


<!-- [Vol. 4A | Book Page 230 | PDF Page 247] -->
<a id="page-230"></a>

costs $0.2 + 6.8 = 7.0$ megamems in the author's experimental implementation; $\text{AND}(g, \text{AND}(h, f))$ costs $0.1 + 7.0 = 7.1$; $\text{AND}(h, \text{AND}(f, g))$ costs $24.4 + 5.6 = 30.0\,(!)$; and $\text{ANDAND}(f, g, h)$ costs $7.5$. So in this instance the all-binary approach wins, if we don't choose a bad order of computation. But sometimes ternary $\text{ANDAND}$ beats all three of its binary competitors (see exercise 88).

**\*Quantifiers.** If $f = f(x_1, \dots, x_n)$ is a Boolean function and $1 \le j \le n$, logicians traditionally define *existential and universal quantification* by the formulas
$$
\exists x_j\, f(x_1, \dots, x_n) = f_0 \vee f_1 \quad \text{and} \quad \forall x_j\, f(x_1, \dots, x_n) = f_0 \wedge f_1, \tag{63}
$$
where $f_c = f(x_1, \dots, x_{j-1}, c, x_{j+1}, \dots, x_n)$. Thus the quantifier ‘$\exists x_j$’, pronounced "there exists $x_j$," changes $f$ to the function of the remaining variables $(x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n)$ that is true if and only if at least one value of $x_j$ satisfies $f(x_1, \dots, x_n)$; the quantifier ‘$\forall x_j$’, pronounced "for all $x_j$," changes $f$ to the function that is true if and only if *both* values of $x_j$ satisfy $f$.

Several quantifiers are often applied simultaneously. For example, the formula $\exists x_2\, \exists x_3\, \exists x_6\, f(x_1, \dots, x_n)$ stands for the $\text{OR}$ of eight terms, representing the eight functions of $(x_1, x_4, x_5, x_7, \dots, x_n)$ that are obtained when we plug the values $0$ or $1$ into the variables $x_2$, $x_3$, and $x_6$ in all possible ways. Similarly, $\forall x_2\, \forall x_3\, \forall x_6\, f(x_1, \dots, x_n)$ stands for the $\text{AND}$ of those same eight terms.

One common application arises when the function $f(i_1, \dots, i_l; j_1, \dots, j_m)$ denotes the value in row $(i_1 \dots i_l)_2$ and column $(j_1 \dots j_m)_2$ of a $2^l \times 2^m$ Boolean matrix $F$. Then the function $h(i_1, \dots, i_l; k_1, \dots, k_n)$ given by
$$
\exists j_1 \dots \exists j_m\, \bigl(f(i_1, \dots, i_l; j_1, \dots, j_m) \wedge g(j_1, \dots, j_m; k_1, \dots, k_n)\bigr) \tag{64}
$$
represents the matrix $H$ that is the Boolean product $F G$.

A convenient way to implement multiple quantification in a BDD base has been suggested by R. L. Rudell: Let $g = x_{j_1} \wedge \cdots \wedge x_{j_m}$ be a conjunction of positive literals. Then we can regard $\exists x_{j_1} \dots \exists x_{j_m} f$ as the binary operation $f \mathbin{\text{E}} g$, implemented by the following variant of (55):
$$
\text{EXISTS}(f, g) = \begin{cases}
\text{If } f \mathbin{\text{E}} g \text{ has an obvious value, return it.} \\
\text{Otherwise represent } f \text{ and } g \text{ as in (52);} \\
\text{if } v \ne f_v\text{, return } \text{EXISTS}(f, g_h)\text{.} \\
\text{Otherwise, if } f \mathbin{\text{E}} g = r \text{ is in the memo cache, return } r\text{.} \\
\text{Otherwise, } r_l \leftarrow \text{EXISTS}(f_l, g_h) \text{ and } r_h \leftarrow \text{EXISTS}(f_h, g_h)\text{;} \\
\text{if } v \ne g_v\text{, set } r \leftarrow \text{UNIQUE}(v, r_l, r_h) \text{ using Algorithm U,} \\
\text{otherwise compute } r \leftarrow \text{OR}(r_l, r_h)\text{;} \\
\text{put ‘} f \mathbin{\text{E}} g = r \text{’ into the memo cache, and return } r\text{.}
\end{cases}
\tag{65}
$$
(See exercise 94.) The $\text{E}$ operation is undefined when $g$ does *not* have the stated form. Notice how the memo cache nicely remembers existential computations that have gone before.

The running time of (65) is highly variable — not like (55) where we know that $O(B(f) B(g))$ is the worst possible case — because $m$ $\text{OR}$ operations are invoked when $g$ specifies $m$-fold quantification. The worst case now can be as

<!-- [Vol. 4A | Book Page 231 | PDF Page 248] -->
<a id="page-231"></a>

bad as order $B(f)^{2^m}$, if all of the quantification occurs near the root of the BDD for $f$; this is only $O(B(f)^2)$ if $m = 1$, but it might become unbearably large as $m$ grows. On the other hand, if all of the quantification occurs near the sinks, the running time is simply $O(B(f))$, regardless of the size of $m$. (See exercise 97.)

Several other quantifiers are worthy of note, and equally easy, although they aren't as famous as $\exists$ and $\forall$. The *Boolean difference* and the *yes/no quantifiers* are defined by formulas analogous to (63):
$$
\mathbb{D} x_j\, f = f_0 \oplus f_1; \qquad \text{⅄} x_j\, f = \bar{f}_0 \wedge f_1; \qquad \mathbb{N} x_j\, f = f_0 \wedge \bar{f}_1. \tag{66}
$$
The Boolean difference, $\mathbb{D}$, is the most important of these: $\mathbb{D} x_j\, f$ is true for all values of $\{x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n\}$ such that $f$ depends on $x_j$. If the multilinear representation of $f$ is $f = (x_j g + h) \bmod 2$, where $g$ and $h$ are multilinear polynomials in $\{x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n\}$, then $\mathbb{D} x_j\, f = g \bmod 2$. (See Eq. 7.1.1–(19).) Thus $\mathbb{D}$ acts like a derivative in calculus, over a finite field.

A Boolean function $f(x_1, \dots, x_n)$ is monotone (nondecreasing) if and only if $\bigvee_{j=1}^n \mathbb{N} x_j\, f = 0$, which is the same as saying that $\mathbb{N} x_j\, f = 0$ for all $j$. However, exercise 105 presents a faster way to test a BDD for monotonicity.

Let's consider now a detailed example of existential quantification that is particularly instructive. If $G$ is any graph, we can form Boolean functions $\text{IND}(x)$ and $\text{KER}(x)$ for its independent sets and kernels as follows, where $x$ is a bit vector with one entry $x_v$ for each vertex $v$ of $G$:
$$
\begin{align}
\text{IND}(x) &= \neg \bigvee_{u \frac{\quad}{} v} (x_u \wedge x_v); \tag{67} \\
\text{KER}(x) &= \text{IND}(x) \wedge \bigwedge_v \Bigl(x_v \vee \bigvee_{u \frac{\quad}{} v} x_u\Bigr). \tag{68}
\end{align}
$$
We can form a new graph $\mathcal{G}$ whose vertices are the kernels of $G$, namely the vectors $x$ such that $\text{KER}(x) = 1$. Let's say that two kernels $x$ and $y$ are *adjacent* in $\mathcal{G}$ if they differ in just the two entries for $u$ and $v$, where $(x_u, x_v) = (1, 0)$ and $(y_u, y_v) = (0, 1)$, in which case we'll also have $u\frac{\quad}{}v$. Kernels can be considered as certain ways to place markers on vertices of $G$; moving a marker from one vertex to a neighboring vertex produces an adjacent kernel. Formally we define
$$
\text{ADJ}(x, y) = [\nu(x \oplus y) = 2] \wedge \text{KER}(x) \wedge \text{KER}(y). \tag{69}
$$
Then $x\frac{\quad}{}y$ in $\mathcal{G}$ if and only if $\text{ADJ}(x, y) = 1$.

Notice that, if $x = x_1 \dots x_n$, the function $[\nu(x) = 2]$ is the symmetric function $S_2(x_1, \dots, x_n)$. Furthermore $f(x \oplus y)$ has at most $3$ times as many nodes as $f(x)$, if we interleave the variables zipperwise so that the branching order is $(x_1, y_1, \dots, x_n, y_n)$. So $B(\text{ADJ})$ won't be extremely large unless $B(\text{KER})$ is large.

Quantification now makes it easy to express the condition that $x$ is an *isolated vertex* of $\mathcal{G}$ (a vertex of degree $0$, a kernel without neighbors):
$$
\text{ISO}(x) = \text{KER}(x) \wedge \neg \exists y\, \text{ADJ}(x, y). \tag{70}
$$

For example, suppose $G$ is the graph of contiguous states in the USA, as in (18). Then each kernel vector $x$ has $49$ entries $x_v$ for $v \in \{\mathtt{ME}, \mathtt{NH}, \dots, \mathtt{CA}\}$.

<!-- [Vol. 4A | Book Page 232 | PDF Page 249] -->
<a id="page-232"></a>

The graph $\mathcal{G}$ has $266{,}137$ vertices, and we have observed earlier that the BDD sizes for $\text{IND}(x)$ and $\text{KER}(x)$ are respectively $428$ and $780$ (see (17)). In this case $\text{ADJ}(x, y)$ in (69) has a BDD of only $7260$ nodes, even though it's a function of $98$ Boolean variables. The BDD for $\exists y\, \text{ADJ}(x, y)$, which describes all kernels $x$ of $G$ that have at least one neighbor, turns out to have $842$ nodes; and the one for $\text{ISO}(x)$ has only $77$. We find that $G$ has exactly three isolated kernels, namely

![Equation (71): Two of the three isolated kernels of the USA graph](../../assets/vol4a/eq_7_1_4_71.png)
$$
\text{[Two isolated kernels of the 49-state USA graph]} \tag{71}
$$
and another that is a blend of these two. Using the algorithms above, this entire calculation, starting from a list of the vertices and edges of $G$ (not $\mathcal{G}$), can be carried out with a total cost of about $4$ megamems, in about $1.6$ megabytes of memory; that's only about $15$ memory accesses per kernel of $G$.

In a similar fashion we can use BDDs to work with other "implicit graphs," which have more vertices than could possibly be represented in memory, if those vertices can be characterized as the solution vectors of Boolean functions. When the functions aren't too complicated, we can answer queries about those graphs that could never be answered by representing the vertices and arcs explicitly.

**\*Functional composition.** The *pièce de résistance* of recursive BDD algorithms is a general procedure to compute $f(g_1, g_2, \dots, g_n)$, where $f$ is a given function of $\{x_1, x_2, \dots, x_n\}$ and so is each argument $g_j$. Suppose we know a number $m \ge 0$ such that $g_j = x_j$ for $m < j \le n$; then the procedure can be expressed as follows:
$$
\text{COMPOSE}(f, g_1, \dots, g_n) = \begin{cases}
\text{If } f = 0 \text{ or } f = 1\text{, return } f\text{.} \\
\text{Otherwise suppose } f = (\bar{x}_v?\, f_l \mathbin{:} f_h)\text{, as in (50);} \\
\text{if } v > m\text{, return } f\text{; otherwise, if } f(g_1, \dots, g_n) = r \\
\quad \text{is in the memo cache, return } r\text{.} \\
\text{Compute } r_l \leftarrow \text{COMPOSE}(f_l, g_1, \dots, g_n) \\
\quad \text{and } r_h \leftarrow \text{COMPOSE}(f_h, g_1, \dots, g_n)\text{;} \\
\text{set } r \leftarrow \text{MUX}(g_v, r_l, r_h) \text{ using (62);} \\
\text{put ‘} f(g_1, \dots, g_n) = r \text{’ into the cache, and return } r\text{.}
\end{cases}
\tag{72}
$$
The representation of cache memos like ‘$f(g_1, \dots, g_n) = r$’ in this algorithm is a bit tricky; we will discuss it momentarily.

Although the computations here look basically the same as those we've been seeing in previous recursions, there is in fact a huge difference: The functions $r_l$ and $r_h$ in (72) can now involve *all* variables $\{x_1, \dots, x_n\}$, not just the $x$'s near the bottom of the BDDs. So the running time of (72) might actually be huge. But there also are many cases when everything works together harmoniously and efficiently. For example, the computation of $[\nu(x \oplus y) = 2]$ in (69) is no problem.

<!-- [Vol. 4A | Book Page 233 | PDF Page 250] -->
<a id="page-233"></a>

The key of a memo like ‘$f(g_1, \dots, g_n) = r$’ should not be a completely detailed specification of $(f, g_1, \dots, g_n)$, because we want to hash it efficiently. Therefore we store only ‘$f[G] = r$’, where $G$ is an identification number for the sequence of functions $(g_1, \dots, g_n)$. Whenever that sequence changes, we can use a new number $G$; and we can remember the $G$'s for special sequences of functions that occur repeatedly in a particular computation, as long as the individual functions $g_j$ don't die. (See also the alternative scheme in exercise 102.)

Let's return to the graph of contiguous states for one more example. That graph is planar; suppose we want to color it with four colors. Since the colors can be given $2$-bit codes $\{00, 01, 10, 11\}$, it's easy to express the valid colorings as a Boolean function of $98$ variables that is true if and only if the color codes $ab$ are different for each pair of adjacent states:
$$
\begin{aligned}
\text{COLOR}(a_{\mathtt{ME}}, b_{\mathtt{ME}}, \dots, a_{\mathtt{CA}}, b_{\mathtt{CA}}) &= \\
&\mkern-120mu \text{IND}(a_{\mathtt{ME}} \wedge b_{\mathtt{ME}}, \dots, a_{\mathtt{CA}} \wedge b_{\mathtt{CA}}) \wedge \text{IND}(a_{\mathtt{ME}} \wedge \bar{b}_{\mathtt{ME}}, \dots, a_{\mathtt{CA}} \wedge \bar{b}_{\mathtt{CA}}) \\
&\mkern-100mu \wedge \text{IND}(\bar{a}_{\mathtt{ME}} \wedge b_{\mathtt{ME}}, \dots, \bar{a}_{\mathtt{CA}} \wedge b_{\mathtt{CA}}) \wedge \text{IND}(\bar{a}_{\mathtt{ME}} \wedge \bar{b}_{\mathtt{ME}}, \dots, \bar{a}_{\mathtt{CA}} \wedge \bar{b}_{\mathtt{CA}}).
\end{aligned}
\tag{73}
$$
Each of the four $\text{IND}$s has a BDD of $854$ nodes, which can be computed via (72) with a cost of about $70$ kilomems. The $\text{COLOR}$ function turns out to have only $25579$ BDD nodes. Algorithm C now quickly establishes that the total number of ways to $4$-color this graph is exactly $25{,}623{,}183{,}458{,}304$ — or, if we divide by $4!$ to remove symmetries, about $1.1$ trillion. The total time needed for this computation, starting from a description of the graph, is less than $3.5$ megamems, in $2.2$ megabytes of memory. (We can also find *random* $4$-colorings, etc.)

**Nasty functions.** Of course there also are functions of $98$ variables that aren't nearly so nice as $\text{COLOR}$. Indeed, the total number of $98$-variable functions is $2^{2^{98}}$; exercise 108 proves that at most $2^{2^{46}}$ of them have a BDD size less than a trillion, and that almost all Boolean functions of $98$ variables actually have $B(f) \approx 2^{98}/98 \approx 3.2 \times 10^{27}$. There's just no way to compress $2^{98}$ bits of data into a small space, unless that data happens to be highly redundant.

What's the worst case? If $f$ is a Boolean function of $n$ variables, how large can $B(f)$ be? The answer isn't hard to discover, if we consider the *profile* of a given BDD, which is the sequence $(b_0, \dots, b_{n-1}, b_n)$ when there are $b_k$ nodes that branch on variable $x_{k+1}$ and $b_n$ sinks. Clearly
$$
B(f) = b_0 + \cdots + b_{n-1} + b_n. \tag{74}
$$
We also have $b_0 \le 1$, $b_1 \le 2$, $b_2 \le 4$, $b_3 \le 8$, and in general
$$
b_k \le 2^k, \tag{75}
$$
because each node has only two branches. Furthermore $b_n = 2$ whenever $f$ isn't constant; and $b_{n-1} \le 2$, because there are only two legal choices for the $\text{LO}$ and $\text{HI}$ branches of $\textcircled{$n$}$. Indeed, we know that $b_k$ is the number of *beads* of order $n - k$ in the truth table for $f$, namely the number of distinct subfunctions of $(x_{k+1}, \dots, x_n)$ that depend on $x_{k+1}$ after the values of $(x_1, \dots, x_k)$ have been specified. Only $2^{2^m} - 2^{2^{m-1}}$ beads of order $m$ are possible, so we must have
$$
b_k \le 2^{2^{n-k}} - 2^{2^{n-k-1}}, \qquad \text{for } 0 \le k < n. \tag{76}
$$

<!-- [Vol. 4A | Book Page 234 | PDF Page 251] -->
<a id="page-234"></a>

When $n = 11$, for instance, (75) and (76) tell us that $(b_0, \dots, b_{11})$ is at most
$$
(1, 2, 4, 8, 16, 32, 64, 128, 240, 12, 2, 2). \tag{77}
$$
Thus $B(f) \le 1 + 2 + \cdots + 128 + 240 + \cdots + 2 = 255 + 256 = 511$ when $n = 11$.

This upper bound is in fact obtained with the truth table
$$
00000000\ 00000001\ 00000010\ \dots\ 11111110\ 11111111, \tag{78}
$$
or with any string of length $2^{11}$ that is a permutation of the $256$ possible $8$-bit bytes, because all of the $8$-bit beads are clearly present, and because all of the subtables of lengths $16, 32, \dots, 2^{11}$ are clearly beads. Similar examples can be constructed for all $n$ (see exercise 110). Therefore the worst case is known:

**Theorem U.** *Every Boolean function $f(x_1, \dots, x_n)$ has $B(f) \le U_n$, where*
$$
U_n = 2 + \sum_{k=0}^{n-1} \min\bigl(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}}\bigr) = 2^{n - \lambda(n - \lambda n)} + 2^{2^{\lambda(n - \lambda n)}} - 1. \tag{79}
$$
*Furthermore, explicit functions $f_n$ with $B(f_n) = U_n$ exist for all $n$.* $\blacksquare$

If we replace $\lambda$ by $\lg$, the right-hand side of (79) becomes $2^n/(n - \lg n) + 2^n/n - 1$. In general, $U_n$ is $u_n$ times $2^n/n$, where the factor $u_n$ lies between $1$ and $2 + O(\frac{\log n}{n})$. A BDD with about $2^{n+1}/n$ nodes needs about $n + 1 - \lg n$ bits for each of two pointers in every node, plus $\lg n$ bits to indicate the variable for branching. So the total amount of memory space taken up by the BDD for any function $f(x_1, \dots, x_n)$ is never more than about $2^{n+2}$ bits, which is four times the number of bits in its truth table, even if $f$ happens to be one of the worst possible functions from the standpoint of BDD representation.

The average case turns out to be almost the same as the worst case, if we choose the truth table for $f$ at random from among all $2^{2^n}$ possibilities. Again the calculations are straightforward: The average number of $\textcircled{$\scriptstyle k+1$}$ nodes is exactly
$$
\hat{b}_k = \bigl(2^{2^{n-k}} - 2^{2^{n-k-1}}\bigr)\bigl(2^{2^n} - (2^{2^{n-k}} - 1)^{2^k}\bigr) \big/ 2^{2^n}, \tag{80}
$$
because there are $2^{2^{n-k}} - 2^{2^{n-k-1}}$ beads of order $n - k$ and $(2^{2^{n-k}} - 1)^{2^k}$ truth tables in which any particular bead does not occur. Exercise 112 shows that this complicated-looking quantity $\hat{b}_k$ always lies extremely close to the worst-case estimate $\min(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}})$, except for two values of $k$. The exceptional levels occur when $k \approx 2^{n-k}$ and the "$\min$" has little effect. For example, the average profile $(\hat{b}_0, \dots, \hat{b}_{n-1}, \hat{b}_n)$ when $n = 11$ is approximately
$$
(1.0, 2.0, 4.0, 8.0, 16.0, 32.0, 64.0, 127.4, 151.9, 12.0, 2.0, 2.0) \tag{81}
$$
when rounded to one decimal place, and these values are virtually indistinguishable from the worst case (77) except when $k = 7$ or $8$.

A related concept called a *quasi-BDD*, or "QDD," is also important. Every function has a unique QDD, which is similar to its BDD except that the root node is always $\textcircled{1}$, and every $\textcircled{$k$}$ node for $k < n$ branches to two $\textcircled{$\scriptstyle k+1$}$ nodes; thus every path from the root to a sink has length $n$. To make this possible,

<!-- [Vol. 4A | Book Page 235 | PDF Page 252] -->
<a id="page-235"></a>

we allow the $\text{LO}$ and $\text{HI}$ pointers of a QDD node to be identical. But the QDD must still be reduced, in the sense that different nodes cannot have the same two pointers $(\text{LO}, \text{HI})$. For example, the QDD for $\langle x_1 x_2 x_3 \rangle$ is

![Equation (82): QDD for the median function \langle x_1 x_2 x_3 \rangle](../../assets/vol4a/eq_7_1_4_82.png)
$$
\text{[QDD of size 8 for } \langle x_1 x_2 x_3 \rangle\text{]}; \tag{82}
$$
it has two more nodes than the corresponding BDD in Fig. 21. Notice that the $\mathtt{V}$ fields are redundant in a QDD, so they needn't be present in memory.

The *quasi-profile* of a function is $(q_0, \dots, q_{n-1}, q_n)$, where $q_{k-1}$ is the number of $\textcircled{$k$}$ nodes in the QDD. It's easy to see that $q_k$ is also the number of distinct *subtables* of order $n - k$ in the truth table, just as $b_k$ is the number of distinct beads. Every bead is a subtable, so we have
$$
q_k \ge b_k, \qquad \text{for } 0 \le k \le n. \tag{83}
$$
Furthermore, exercise 115 proves that
$$
q_k \le 1 + b_0 + \cdots + b_{k-1} \quad \text{and} \quad q_k \le b_k + \cdots + b_n, \qquad \text{for } 0 \le k \le n. \tag{84}
$$
Consequently each element of the quasi-profile is a lower bound on the BDD size:
$$
B(f) \ge 2q_k - 1, \qquad \text{for } 0 \le k \le n. \tag{85}
$$

Let $Q(f) = q_0 + \cdots + q_{n-1} + q_n$ be the total size of the QDD for $f$. We obviously have $Q(f) \ge B(f)$, by (83). On the other hand $Q(f)$ can't be too much bigger than $B(f)$, because (84) implies that
$$
Q(f) \le \frac{n + 1}{2}\bigl(B(f) + 1\bigr). \tag{86}
$$
Exercises 116 and 117 explore other basic properties of quasi-profiles.

The worst-case truth table (78) actually corresponds to a familiar function that we've already seen, the $8$-way multiplexer
$$
M_3(x_9, x_{10}, x_{11}; x_1, \dots, x_8) = x_{1+(x_9 x_{10} x_{11})_2}. \tag{87}
$$
But we've renumbered the variables perversely so that the multiplexing now occurs with respect to the *last* three variables $(x_9, x_{10}, x_{11})$, instead of the first three as in Eq. (30). This simple change to the ordering of the variables raises the BDD size of $M_3$ from $17$ to $511$; and an analogous change when $n = 2^m + m$ would cause $B(M_m)$ to make a colossal leap from $2n - 2m + 1$ to $2^{n-m+1} - 1$.

R. E. Bryant has introduced an interesting "navel-gazing" multiplexer called the *hidden weighted bit function*, defined as follows:
$$
h_n(x_1, \dots, x_n) = x_{x_1 + \cdots + x_n} = x_{\nu x}, \tag{88}
$$
with the understanding that $x_0 = 0$. For example, $h_4(x_1, x_2, x_3, x_4)$ has the truth table $0000\,0111\,1001\,1011$. He proved [*IEEE Trans.* **C-40** (1991), 208–210] that $h_n$ has a large BDD, regardless of how we might try to renumber its variables.

<!-- [Vol. 4A | Book Page 236 | PDF Page 253] -->
<a id="page-236"></a>

With the standard ordering of variables, the profile $(b_0, \dots, b_{11})$ of $h_{11}$ is
$$
(1, 2, 4, 8, 15, 27, 46, 40, 18, 7, 2, 2); \tag{89}
$$
hence $B(h_{11}) = 172$. The first half of this profile is actually the Fibonacci sequence in slight disguise, with $b_k = F_{k+4} - k - 2$. In general, $h_n$ always has this value of $b_k$ for $k < n/2$; thus its initial profile counts grow with order $\phi^k$ instead of the worst-case rate of $2^k$. This growth rate slackens after $k$ surpasses $n/2$, so that, for example, $B(h_{32})$ is only a modest $86{,}636$. But exponential growth eventually takes over, and $B(h_{100})$ is out of sight: $17{,}530{,}618{,}296{,}680$. (When $n = 100$, the maximum profile element is $b_{59} = 2{,}947{,}635{,}944{,}748$, which dwarfs $b_0 + \cdots + b_{49} = 139{,}583{,}861{,}115$.) Exercise 125 proves that $B(h_n)$ is asymptotically $c \chi^n + O(n^2)$, where
$$
\begin{aligned}
\chi &= \frac{\sqrt[3]{27 - \sqrt{621}} + \sqrt[3]{27 + \sqrt{621}}}{\sqrt[3]{54}} \\
&= 1.32471\,79572\,44746\,02596\,09088\,54478\,09734\,07344+
\end{aligned}
\tag{90}
$$
is the so-called "plastic constant," the positive root of $\chi^3 = \chi + 1$, and the coefficient $c$ is $7\chi - 1 + 14/(3 + 2\chi) \approx 10.75115$.

On the other hand we can do substantially better if we change the order in which the variables are tested in the BDD. If $f(x_1, \dots, x_n)$ is any Boolean function and if $\pi$ is any permutation of $\{1, \dots, n\}$, let us write
$$
f^\pi(x_1, \dots, x_n) = f(x_{1\pi}, \dots, x_{n\pi}). \tag{91}
$$
For example, if $f(x_1, x_2, x_3, x_4) = (x_3 \vee (x_1 \wedge x_4)) \wedge (\bar{x}_2 \vee \bar{x}_4)$ and if $(1\pi, 2\pi, 3\pi, 4\pi) = (3, 2, 4, 1)$, then $f^\pi(x_1, x_2, x_3, x_4) = (x_4 \vee (x_3 \wedge x_1)) \wedge (\bar{x}_2 \vee \bar{x}_1)$; and we have $B(f) = 10$, $B(f^\pi) = 6$ because the BDDs are

![Equation (92): BDDs for f and f^\pi](../../assets/vol4a/eq_7_1_4_92.png)
$$
f \text{ (size 10)}, \qquad f^\pi \text{ (size 6)}. \tag{92}
$$
The BDD for $f^\pi$ corresponds to a BDD for $f$ that has a nonstandard ordering, in which a branch is permitted from $\textcircled{$i$}$ to $\textcircled{$j$}$ only if $i\pi < j\pi$:

![Equation (93): Nonstandard-ordered BDD for f](../../assets/vol4a/eq_7_1_4_93.png)
$$
f \text{ with ordering } (4, 2, 1, 3). \tag{93}
$$
The root is $\textcircled{$i$}$, where $i = 1\pi^-$ is the index for which $i\pi = 1$. When the branch variables are listed from the top down, we have $(4\pi, 2\pi, 1\pi, 3\pi) = (1, 2, 3, 4)$.

<!-- [Vol. 4A | Book Page 237 | PDF Page 254] -->
<a id="page-237"></a>

Applying these ideas to the hidden weighted bit function, we have
$$
h_n^\pi(x_1, \dots, x_n) = x_{(x_1 + \cdots + x_n)\pi}, \tag{94}
$$
with the understanding that $0\pi = 0$ and $x_0 = 0$. For example, $h_3^\pi(0, 0, 1) = 1$ if $(1\pi, 2\pi, 3\pi) = (3, 1, 2)$, because $x_{(x_1+x_2+x_3)\pi} = x_3 = 1$. (See exercise 120.)

Element $q_k$ of the quasi-profile counts the number of distinct subfunctions that arise when the values of $x_1$ through $x_k$ are known. Using (94), we can represent all such subfunctions by means of a *slate of options* $[r_0, \dots, r_{n-k}]$, where $r_j$ is the result of the subfunction when $x_{k+1} + \cdots + x_n = j$. Suppose $x_1 = c_1, \dots, x_k = c_k$, and let $s = c_1 + \cdots + c_k$. Then $r_j = c_{(s+j)\pi}$ if $(s + j)\pi \le k$; otherwise $r_j = x_{(s+j)\pi}$. However, we set $r_0 \leftarrow 0$ if $s\pi > k$, and $r_{n-k} \leftarrow 1$ if $(s + n - k)\pi > k$, so that the first and last options of every slate are constant.

For example, calculations show that the following permutation $1\pi \dots 100\pi$ reduces the BDD size of $h_{100}$ from $17.5$ trillion to $B(h_{100}^\pi) = 1{,}124{,}432{,}105$:
$$
\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 97 & 57 & 77 & 37 & 87 & 47 & 67 & 27 & 92 & 52 \\
72 & 32 & 82 & 42 & 62 & 22 & 100 & 60 & 80 & 40 & 90 & 50 & 70 & 30 & 95 & 55 & 75 & 35 & 85 & 45 \\
65 & 25 & 98 & 58 & 78 & 38 & 88 & 48 & 68 & 28 & 93 & 53 & 73 & 33 & 83 & 43 & 63 & 23 & 99 & 59 \\
79 & 39 & 89 & 49 & 69 & 29 & 94 & 54 & 74 & 34 & 84 & 44 & 64 & 24 & 96 & 56 & 76 & 36 & 86 & 46 \\
66 & 26 & 91 & 51 & 71 & 31 & 81 & 41 & 61 & 21 & 19 & 17 & 15 & 13 & 11 & 9 & 7 & 5 & 3 & 1
\end{array}
\tag{95}
$$
Such calculations can be based on an enumeration of all slates that can arise, for $0 \le s \le k \le n$. Suppose we've tested $x_1, \dots, x_{83}$ and found that $x_j = [j \le 42]$, say, for $1 \le j \le 83$. Then $s = 42$; and the subfunction of the remaining $17$ variables $(x_{84}, \dots, x_{100})$ is given by the slate $[r_0, \dots, r_{17}] = [c_{25}, x_{98}, c_{58}, c_{78}, c_{38}, x_{88}, c_{48}, c_{68}, c_{28}, x_{93}, c_{53}, c_{73}, c_{33}, c_{83}, c_{43}, c_{63}, c_{23}, x_{99}]$, which reduces to
$$
[1, x_{98}, 0, 0, 1, x_{88}, 0, 0, 1, x_{93}, 0, 0, 1, 0, 0, 0, 1, 1]. \tag{96}
$$
This is one of the $2^{14}$ subfunctions counted by $q_{83}$ when $s = 42$. Exercise 124 explains how to deal similarly with the other values of $k$ and $s$.

We're ready now to prove Bryant's theorem:

**Theorem B.** *The BDD size of $h_n^\pi$ exceeds $2^{\lfloor n/5 \rfloor}$, for all permutations $\pi$.*

*Proof.* Observe first that two subfunctions of $h_n^\pi$ are equal if and only if they have the same slate. For if $[r_0, \dots, r_{n-k}] \ne [r'_0, \dots, r'_{n-k}]$, suppose $r_j \ne r'_j$. If both $r_j$ and $r'_j$ are constant, the subfunctions differ when $x_{k+1} + \cdots + x_n = j$. If $r_j$ is constant but $r'_j = x_i$, we have $0 < j < n - k$; the subfunctions differ because $x_{k+1} + \cdots + x_n$ can equal $j$ with $x_i \ne r_j$. And if $r_j = x_i$ but $r'_j = x_{i'}$ with $i \ne i'$, we can have $x_{k+1} + \cdots + x_n = j$ with $x_i \ne x_{i'}$. (The latter case can arise only when the slates correspond to different offsets $s$ and $s'$.)

Therefore $q_k$ is the number of different slates $[r_0, \dots, r_{n-k}]$. Exercise 123 proves that this number, for any given $k$, $n$, and $s$ as described above, is exactly
$$
\binom{w}{w - s} + \binom{w}{w - s + 1} + \cdots + \binom{w}{k - s} = \binom{w}{s + w - k} + \cdots + \binom{w}{s - 1} + \binom{w}{s}, \tag{97}
$$
where $w$ is the number of indices $j$ such that $s \le j \le s + n - k$ and $j\pi \le k$.

Now consider the case $k = \lfloor 3n/5 \rfloor + 1$, and let $s = k - \lceil n/2 \rceil$, $s' = \lfloor n/2 \rfloor + 1$. (Think of $n = 100$, $k = 61$, $s = 11$, $s' = 51$. We may assume that $n \ge 10$.) Then

<!-- [Vol. 4A | Book Page 238 | PDF Page 255] -->
<a id="page-238"></a>

$w + w' = k - w''$, where $w''$ counts the indices with $j\pi \le k$ and either $j < s$ or $j > s' + n - k$. Since $w'' \le (s - 1) + (k - s') = 2k - 2 - n$, we must have $w + w' \ge n + 2 - k = \lceil 2n/5 \rceil + 1$. Hence either $w > \lfloor n/5 \rfloor$ or $w' > \lfloor n/5 \rfloor$; and in both cases (97) exceeds $2^{\lfloor n/5 \rfloor - 1}$. The theorem follows from (85). $\blacksquare$

Conversely, there's always a permutation $\pi$ such that $B(h_n^\pi) = O(2^{0.2029n})$, although the constant hidden by $O$-notation is quite large. This result was proved by B. Bollig, M. Löbbing, M. Sauerhoff, and I. Wegener, *Theoretical Informatics and Applications* **33** (1999), 103–115, using a permutation like (95): The first indices, with $j\pi \le n/5$, come alternately from $j > 9n/10$ and $j \le n/10$; the others are ordered by reading the binary representation of $9n/10 - j$ from right to left (*colex order*).

Let's also look briefly at a much simpler example, the *permutation function* $P_m(x_1, \dots, x_{m^2})$, which equals $1$ if and only if the binary matrix with $x_{(i-1)m+j}$ in row $i$ and column $j$ is a permutation matrix:
$$
\begin{aligned}
P_m(x_1, \dots, x_{m^2}) &= \bigwedge_{i=1}^m S_1(x_{(i-1)m+1}, x_{(i-1)m+2}, \dots, x_{(i-1)m+m}) \\
&\qquad \wedge \bigwedge_{j=1}^m S_1(x_j, x_{m+j}, \dots, x_{m^2-m+j}).
\end{aligned}
\tag{98}
$$
In spite of its simplicity, this function cannot be represented with a small BDD, under any reordering of its variables:

**Theorem K.** *The BDD size of $P_m^\pi$ exceeds $m 2^{m-1}$, for all permutations $\pi$.*

*Proof.* [See I. Wegener, *Branching Programs and Binary Decision Diagrams* (SIAM, 2000), Theorem 4.12.3.] Given the BDD for $P_m^\pi$, notice that each of the $m!$ vectors $x$ such that $P_m^\pi(x) = 1$ traces a path of length $n = m^2$ from the root to $\boxed{\top}$; every variable must be tested. Let $v_k(x)$ be the node from which the path for $x$ takes its $k$th $\text{HI}$ branch. This node branches on the value in row $i$ and column $j$ of the given matrix, for some pair $(i, j) = (i_k(x), j_k(x))$.

Suppose $v_k(x) = v_{k'}(x')$, where $x \ne x'$. Construct $x''$ by letting it agree with $x$ up to $v_k(x)$ and with $x'$ thereafter. Then $P_m^\pi(x'') = 1$; consequently we must have $k = k'$. In fact, this argument shows that we must also have
$$
\begin{aligned}
\{i_1(x), i_2(x), \dots, i_{k-1}(x)\} &= \{i_1(x'), i_2(x'), \dots, i_{k-1}(x')\} \\
\text{and } \{j_1(x), j_2(x), \dots, j_{k-1}(x)\} &= \{j_1(x'), j_2(x'), \dots, j_{k-1}(x')\}.
\end{aligned}
\tag{99}
$$

Imagine $m$ colors of tickets, with $m!$ tickets of each color. Place a ticket of color $k$ on node $v_k(x)$, for all $k$ and all $x$. Then no node gets tickets of different colors; and no node of color $k$ gets more than $(k - 1)!\,(m - k)!$ tickets altogether, by Eq. (99). Therefore at least $m!/((k - 1)!\,(m - k)!) = k\binom{m}{k}$ different nodes must receive tickets of color $k$. Summing over $k$ gives $m 2^{m-1}$ non-sink nodes. $\blacksquare$

Exercise 184 shows that $B(P_m)$ is less than $m 2^{m+1}$, so the lower bound in Theorem K is nearly optimum except for a factor of $4$. Although the size grows exponentially, the behavior isn't hopelessly bad, because $m = \sqrt{n}$. For example, $B(P_{20})$ is only $38{,}797{,}317$, even though $P_{20}$ is a Boolean function of $400$ variables.

<!-- [Vol. 4A | Book Page 239 | PDF Page 256] -->
<a id="page-239"></a>

**\*Optimizing the order.** Let $B_{\min}(f)$ and $B_{\max}(f)$ denote the smallest and largest values of $B(f^\pi)$, taken over all permutations $\pi$ that can prescribe an ordering of the variables. We've seen several cases where $B_{\min}$ and $B_{\max}$ are dramatically different; for example, the $2^m$-way multiplexer has $B_{\min}(M_m) \approx 2n$ and $B_{\max}(M_m) \approx 2^n/n$, when $n = 2^m + m$. And indeed, simple functions for which a good ordering is crucial are not at all unusual. Consider, for instance,
$$
f(x_1, x_2, \dots, x_n) = (\bar{x}_1 \vee x_2) \wedge (\bar{x}_3 \vee x_4) \wedge \cdots \wedge (\bar{x}_{n-1} \vee x_n), \quad n \text{ even}; \tag{100}
$$
this is the important *subset function* $[x_1 x_3 \dots x_{n-1} \subseteq x_2 x_4 \dots x_n]$, and we have $B(f) = B_{\min}(f) = n + 2$. But the BDD size explodes to $B(f^\pi) = B_{\max}(f) = 2^{n/2+1}$ when $\pi$ is "organ-pipe order," namely the ordering for which
$$
f^\pi(x_1, x_2, \dots, x_n) = (\bar{x}_1 \vee x_n) \wedge (\bar{x}_2 \vee x_{n-1}) \wedge \cdots \wedge (\bar{x}_{n/2} \vee x_{n/2+1}). \tag{101}
$$
And the same bad behavior occurs for the ordering $[x_1 \dots x_{n/2} \subseteq x_{n/2+1} \dots x_n]$. In these orderings the BDD must "remember" the states of $n/2$ variables, while the original formulation (100) needs very little memory.

Every Boolean function $f$ has a *master profile chart*, which encapsulates the set of all its possible sizes $B(f^\pi)$. If $f$ has $n$ variables, this chart has $2^n$ vertices, one for each subset of the variables; and it has $n 2^{n-1}$ edges, one for each pair of subsets that differ in just one element. For example, the master profile chart for the function in (92) and (93) is

![Equation (102): Master profile chart for a 4-variable function](../../assets/vol4a/eq_7_1_4_102.png)
$$
\text{[Master profile chart on the subsets of } \{1, 2, 3, 4\}\text{]}. \tag{102}
$$

Every edge has a weight, illustrated here by the number of lines; for example, the weight between $\{1, 2\}$ and $\{1, 2, 3\}$ is $3$. The chart has the following interpretation: *If $X$ is a subset of $k$ variables, and if $x \notin X$, then the weight between $X$ and $X \cup x$ is the number of subfunctions of $f$ that depend on $x$ when the variables of $X$ have been replaced by constants in all $2^k$ possible ways.* For example, if $X = \{1, 2\}$, we have $f(0, 0, x_3, x_4) = x_3$, $f(0, 1, x_3, x_4) = f(1, 1, x_3, x_4) = x_3 \wedge \bar{x}_4$, and $f(1, 0, x_3, x_4) = x_3 \vee x_4$; all three of these subfunctions depend on $x_3$, but only two of them depend on $x_4$, as shown in the weights below $\{1, 2\}$.

There are $n!$ paths of length $n$ from $\emptyset$ to $\{1, \dots, n\}$, and we can let the path $\emptyset \to \{a_1\} \to \{a_1, a_2\} \to \cdots \to \{a_1, \dots, a_n\}$ correspond to the permutation $\pi$ if $a_1\pi = 1$, $a_2\pi = 2$, $\dots$, $a_n\pi = n$. Then the sum of the weights on path $\pi$ is $B(f^\pi)$, if we add $2$ for the sink nodes. For example, the path $\emptyset \to \{4\} \to \{2, 4\} \to \{1, 2, 4\} \to \{1, 2, 3, 4\}$ yields the only way to achieve $B(f^\pi) = 6$ as in (93).

<!-- [Vol. 4A | Book Page 240 | PDF Page 257] -->
<a id="page-240"></a>

Notice that the master profile chart is a familiar graph, the $n$-cube, whose edges have been decorated so that they count the number of beads in various sets of subfunctions. The graph has exponential size, $n 2^{n-1}$; yet it is much smaller than the total number of permutations, $n!$. When $n$ is, say, $25$ or less, exercise 138 shows that the entire chart can be computed without great difficulty, and we can find an optimum permutation for any given function. For example, the hidden weighted bit function turns out to have $B_{\min}(h_{25}) = 2090$ and $B_{\max}(h_{25}) = 35441$; the minimum is achieved with $(1\pi, \dots, 25\pi) = (3, 5, 7, 9, 11, 13, 15, 17, 25, 24, 23, 22, 21, 20, 19, 18, 16, 14, 12, 10, 8, 6, 4, 2, 1)$, while the maximum results from a strange permutation $(22, 19, 17, 25, 15, 13, 11, 10, 9, 8, 7, 24, 6, 5, 4, 3, 2, 12, 1, 14, 23, 16, 18, 20, 21)$ that tests many "middle" variables first.

Instead of computing the entire master profile chart, we can sometimes save time by learning just enough about it to determine a path of least weight. (See exercise 140.) But when $n$ grows and functions get more weird, we are unlikely to be able to determine $B_{\min}(f)$ exactly, because the problem of finding the best ordering is NP-complete (see exercise 137).

We've defined the profile and quasi-profile of a single Boolean function $f$, but the same ideas apply also to an arbitrary BDD base that contains $m$ functions $\{f_1, \dots, f_m\}$. Namely, the profile is $(b_0, \dots, b_n)$ when there are $b_k$ nodes on level $k$, and the quasi-profile is $(q_0, \dots, q_n)$ when there are $q_k$ nodes on level $k$ of the corresponding QDD base; the truth tables of the functions have $b_k$ different beads of order $n - k$, and $q_k$ different subtables. For example, the profile of the $(4 + 4)$-bit addition functions $\{f_1, f_2, f_3, f_4, f_5\}$ in (36) is $(2, 4, 3, 6, 3, 6, 3, 2, 2)$, and the quasi-profile is worked out in exercise 144. Similarly, the concept of master profile chart applies to $m$ functions whose variables are reordered simultaneously; and we can use it to find $B_{\min}(f_1, \dots, f_m)$ and $B_{\max}(f_1, \dots, f_m)$, the minimum and maximum of $b_0 + \cdots + b_n$ taken over all profiles.

**\*Local reordering.** What happens to a BDD base when we decide to branch on $x_2$ first, then on $x_1, x_3, \dots, x_n$? Figure 26 shows that the structure of the top two levels can change dramatically, but all other levels remain the same.

A closer analysis reveals, in fact, that this level-swapping process isn't difficult to understand or to implement. The $\textcircled{1}$ nodes before swapping can be divided into two kinds, "tangled" and "solitary," depending on whether they have $\textcircled{2}$ nodes as descendants; for example, there are three tangled nodes at the left of Fig. 26, pointed to by $s_1$, $s_2$, and $s_3$, while $s_4$ points to a solitary node. Similarly, the $\textcircled{2}$ nodes before swapping are either "visible" or "hidden," depending on whether they are independent source functions or accessible only from $\textcircled{1}$ nodes; all four of the $\textcircled{2}$ nodes at the left of Fig. 26 are hidden.

After swapping, the solitary $\textcircled{1}$ nodes simply move down one level; but the tangled nodes are transmogrified into $\textcircled{2}$s, according to a process that we shall explain shortly. The hidden $\textcircled{2}$ nodes disappear, if any, and the visible ones simply move up to the top level. Additional nodes might also arise during the transmogrification process; such nodes, labeled $\textcircled{1}$, are called "newbies." For example, two newbies appear above $t_2$ at the right of Fig. 26. This process decreases the total number of nodes if and only if the hidden nodes outnumber the newbies.
