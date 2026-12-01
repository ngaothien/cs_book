<!-- [Vol. 4A | Book Page 96 | PDF Page 113] -->
<a id="page-96"></a>

## 7.1.2. Boolean Evaluation

Our next goal is to study the efficient evaluation of Boolean functions, much as we studied the evaluation of polynomials in Section 4.6.4. One natural way to investigate this topic is to consider chains of basic operations, analogous to the polynomial chains discussed in that section.

A *Boolean chain*, for functions of $n$ variables $(x_1, \dots, x_n)$, is a sequence $(x_{n+1}, \dots, x_{n+r})$ with the property that each step combines two of the preceding steps:

$$x_i = x_{j(i)} \circ_i x_{k(i)}, \qquad \text{for } n + 1 \le i \le n + r, \tag{1}$$

where $1 \le j(i) < i$ and $1 \le k(i) < i$, and where $\circ_i$ is one of the sixteen binary operators of Table 7.1.1–1. For example, when $n = 3$ the two chains

$$\begin{aligned}
x_4 &= x_1 \land x_2 \\
x_5 &= \bar{x}_1 \land x_3 \\
x_6 &= x_4 \lor x_5
\end{aligned}
\qquad\qquad \text{and} \qquad\qquad
\begin{aligned}
x_4 &= x_2 \oplus x_3 \\
x_5 &= x_1 \land x_4 \\
x_6 &= x_3 \oplus x_5
\end{aligned} \tag{2}$$

both evaluate the "mux" or "if-then-else" function $x_6 = (x_1?\ x_2:\ x_3)$, which takes the value $x_2$ or $x_3$ depending on whether $x_1$ is $1$ (true) or $0$ (false).

<!-- [Vol. 4A | Book Page 97 | PDF Page 114] -->
<a id="page-97"></a>

(Notice that the left-hand example in (2) uses the simplified notation '$x_5 = \bar{x}_1 \land x_3$' to specify the NOTBUT operation, instead of the form '$x_5 = x_1 \mathbin{\overline{\subset}} x_3$' that appears in Table 7.1.1–1. The main point is that, regardless of notation, every step of a Boolean chain is a Boolean combination of two prior results.)

Boolean chains correspond naturally to electronic circuits, with each step in the chain corresponding to a "gate" that has two inputs and one output. Electrical engineers traditionally represent the Boolean chains of (2) by circuit diagrams such as

![Circuit diagrams for Boolean chains (3)](../../assets/vol4a/eq_7_1_2_3.png)

$$\tag{3}$$

They need to design economical circuits that are subject to various technological constraints; for example, some gates might be more expensive than others, some outputs might need to be amplified if reused, the layout might need to be planar or nearly so, some paths might need to be short. But our chief concern in this book is software, not hardware, so we don't have to worry about such things. For our purposes, all gates have equal cost, and all outputs can be reused as often as desired. (Jargonwise, our Boolean chains boil down to circuits in which all gates have fan-in $2$ and unlimited fan-out.)

Furthermore we shall depict Boolean chains as binary trees such as

![Binary tree diagrams for Boolean chains (4)](../../assets/vol4a/eq_7_1_2_4.png)

$$\tag{4}$$

instead of using circuit diagrams like (3). Such binary trees will have overlapping subtrees when intermediate steps of the chain are used more than once. Every internal node is labeled with a binary operator; external nodes are labeled with an integer $k$, representing the variable $x_k$. The label '$\oslash$' (or '$<$' in a circle) in the left tree of (4) stands for the NOTBUT operator, since $\bar{x} \land y = [x < y]$; similarly, the BUTNOT operator, $x \land \bar{y}$, can be represented by the node label '$>$' in a circle.

Several different Boolean chains might have the same tree diagram. For example, the left-hand tree of (4) also represents the chain

$$x_4 = \bar{x}_1 \land x_3, \qquad x_5 = x_1 \land x_2, \qquad x_6 = x_5 \lor x_4.$$

Any topological sorting of the tree nodes yields an equivalent chain.

Given a Boolean function $f$ of $n$ variables, we often want to find a Boolean chain such that $x_{n+r} = f(x_1, \dots, x_n)$, where $r$ is as small as possible. The *combinational complexity* $C(f)$ of a function $f$ is the length of the shortest chain that computes it. To save excess verbiage, we will simply call $C(f)$ the "cost of $f$." The mux function in our examples above has cost $3$, because one can show by exhaustive trials that it can't be produced by any Boolean chain of length $2$.

The DNF and CNF representations of $f$, which we studied in Section 7.1.1, rarely tell us much about $C(f)$, since substantially more efficient schemes of

<!-- [Vol. 4A | Book Page 98 | PDF Page 115] -->
<a id="page-98"></a>

calculation are usually possible. For example, in the discussion following 7.1.1–(30) we found that the more-or-less random function of four variables whose truth table is $1100\ 1001\ 0000\ 1111$ has no DNF expression shorter than

$$(\bar{x}_1 \land \bar{x}_2 \land \bar{x}_3) \lor (\bar{x}_1 \land \bar{x}_3 \land \bar{x}_4) \lor (x_2 \land x_3 \land x_4) \lor (x_1 \land x_2). \tag{5}$$

This formula corresponds to a Boolean chain of $10$ steps. But that function can also be expressed more cleverly as

$$\bigl(((x_2 \land \bar{x}_4) \oplus \bar{x}_3) \land \bar{x}_1\bigr) \oplus x_2, \tag{6}$$

so its complexity is at most $4$.

How can nonobvious formulas like (6) be discovered? We will see that a computer can find the best chains for functions of four variables without doing an enormous amount of work. Still, the results can be quite startling, even for people who have had considerable experience with Boolean algebra. Typical examples of this phenomenon can be seen in Fig. 9, which illustrates the four-variable functions that are perhaps of greatest general interest, namely the functions that are symmetric under all permutations of their variables.

Consider, for example, the function $S_2(x_1, x_2, x_3, x_4)$, for which we have

$$\begin{array}{l@{\qquad\qquad}l}
x_1 & 0000\ 0000\ 1111\ 1111 \\
x_2 & 0000\ 1111\ 0000\ 1111 \\
x_3 & 0011\ 0011\ 0011\ 0011 \\
x_4 & 0101\ 0101\ 0101\ 0101 \\
x_5 = x_1 \oplus x_3 & 0011\ 0011\ 1100\ 1100 \\
x_6 = x_1 \oplus x_2 & 0000\ 1111\ 1111\ 0000 \\
x_7 = x_3 \oplus x_4 & 0110\ 0110\ 0110\ 0110 \\
x_8 = x_5 \lor x_6 & 0011\ 1111\ 1111\ 1100 \\
x_9 = x_6 \oplus x_7 & 0110\ 1001\ 1001\ 0110 \\
x_{10} = x_8 \land \bar{x}_9 & 0001\ 0110\ 0110\ 1000
\end{array} \tag{7}$$

according to Fig. 9. Truth tables are shown here so that we can easily verify each step of the calculation. Step $x_8$ yields a function that is true whenever $x_1 \ne x_2$ or $x_1 \ne x_3$; and $x_9 = x_1 \oplus x_2 \oplus x_3 \oplus x_4$ is the parity function $(x_1 + x_2 + x_3 + x_4) \bmod 2$. Therefore the final result, $x_{10}$, is true precisely when exactly two of $\{x_1, x_2, x_3, x_4\}$ are $1$; these are the cases that satisfy $x_8$ and have even parity.

Several of the other computational schemes of Fig. 9 can also be justified intuitively. But some of the chains, like the one for $S_{1,4}$, are quite amazing.

Notice that the intermediate result $x_6$ is used twice in (7). In fact, no six-step chain for the function $S_2(x_1, x_2, x_3, x_4)$ is possible without making double use of some intermediate subexpression; the shortest algebraic formulas for $S_2$, including nice symmetrical ones like

$$\bigl((x_1 \land x_2) \lor (x_3 \land x_4)\bigr) \oplus \bigl((x_1 \lor x_2) \land (x_3 \lor x_4)\bigr), \tag{8}$$

all have cost $7$. But Fig. 9 shows that the other symmetric functions of four variables can all be evaluated optimally via "pure" binary trees, without overlapping subtrees except at external nodes (which represent the variables).

<!-- [Vol. 4A | Book Page 99 | PDF Page 116] -->
<a id="page-99"></a>

![Fig. 9. Optimum Boolean chains for the symmetric functions of four variables.](../../assets/vol4a/fig_7_1_2_9.png)

In general, if $f(x_1, \dots, x_n)$ is any Boolean function, we say that its *length* $L(f)$ is the number of binary operators in the shortest formula for $f$. Obviously $L(f) \ge C(f)$; and we can easily verify that $L(f) = C(f)$ whenever $n \le 3$, by considering the fourteen basic types of 3-variable functions in 7.1.1–(95). But we have just seen that $L(S_2) = 7$ exceeds $C(S_2) = 6$ when $n = 4$, and in fact $L(f)$ is almost always substantially larger than $C(f)$ when $n$ is large (see exercise 49).

The *depth* $D(f)$ of a Boolean function $f$ is another important measure of its inherent complexity: We say that the depth of a Boolean chain is the length of the longest downward path in its tree diagram, and $D(f)$ is the minimum achievable depth when all Boolean chains for $f$ are considered. All of the chains illustrated in Fig. 9 have not only the minimum cost but also the minimum depth—except in the cases $S_{2,3}$ and $S_{1,2}$, where we cannot simultaneously achieve cost $6$ and depth $3$. The formula

$$S_{2,3}(x_1, x_2, x_3, x_4) = \bigl((x_1 \land x_2) \oplus (x_3 \land x_4)\bigr) \lor \bigl((x_1 \lor x_2) \land (x_3 \oplus x_4)\bigr) \tag{9}$$

shows that $D(S_{2,3}) = 3$, and a similar formula works for $S_{1,2}$.

**Optimum chains for $n = 4$.** Exhaustive computations for 4-variable functions are feasible because such functions have only $2^{16} = 65{,}536$ possible truth tables. In fact we need only consider half of those truth tables, because the complement $\bar{f}$ of any function $f$ has the same cost, length, and depth as $f$ itself.

<!-- [Vol. 4A | Book Page 100 | PDF Page 117] -->
<a id="page-100"></a>

Let's say that $f(x_1, \dots, x_n)$ is *normal* if $f(0, \dots, 0) = 0$, and in general that

$$f(x_1, \dots, x_n) \oplus f(0, \dots, 0) \tag{10}$$

is the "normalization" of $f$. Any Boolean chain can be normalized by normalizing each of its steps and by making appropriate changes to the operators; for if $(\hat{x}_1, \dots, \hat{x}_{i-1})$ are the normalizations of $(x_1, \dots, x_{i-1})$ and if $x_i = x_{j(i)} \circ_i x_{k(i)}$ as in (1), then $\hat{x}_i$ is clearly a binary function of $\hat{x}_{j(i)}$ and $\hat{x}_{k(i)}$. (Exercise 7 presents an example.) Therefore we can restrict consideration to normal Boolean chains, without loss of generality.

Notice that a Boolean chain is normal if and only if each of its binary operators $\circ_i$ is normal. And there are only eight normal binary operators—three of which, namely $\perp$, $\mathsf{L}$, and $\mathsf{R}$, are trivial. So we can assume that all Boolean chains of interest are formed from the five operators $\land$, $\overline{\subset}$, $\overline{\supset}$, $\lor$, and $\oplus$, which are denoted respectively by $\land$, $<$, $>$, $\lor$, and $+$ inside circles in Fig. 9. Furthermore we can assume that $j(i) < k(i)$ in each step.

There are $2^{15} = 32{,}768$ normal functions of four variables, and we can compute their lengths without difficulty by systematically enumerating all functions of length $0$, $1$, $2$, etc. Indeed, $L(f) = r$ implies that $f = g \circ h$ for some $g$ and $h$, where $L(g) + L(h) = r - 1$ and $\circ$ is one of the five nontrivial normal operators; so we can proceed as follows:

**Algorithm L** (*Find normal lengths*). This algorithm determines $L(f)$ for all normal truth tables $0 \le f < 2^{2^n-1}$, by building lists of all nonzero normal functions of length $r$ for $r \ge 0$.

- **L1.** [Initialize.] Let $L(0) \leftarrow 0$ and $L(f) \leftarrow \infty$ for $1 \le f < 2^{2^n-1}$. Then, for $1 \le k \le n$, set $L(x_k) \leftarrow 0$ and put $x_k$ into list $0$, where

$$x_k = (2^{2^n} - 1)/(2^{2^{n-k}} + 1) \tag{11}$$

is the truth table for $x_k$. (See exercise 8.) Finally, set $c \leftarrow 2^{2^n-1} - n - 1$; $c$ is the number of places where $L(f) = \infty$.
- **L2.** [Loop on $r$.] Do step L3 for $r = 1, 2, \dots$; eventually the algorithm will terminate when $c$ becomes $0$.
- **L3.** [Loop on $j$ and $k$.] Do step L4 for $j = 0, 1, \dots$, and $k = r - 1 - j$, while $j \le k$.
- **L4.** [Loop on $g$ and $h$.] Do step L5 for all $g$ in list $j$ and all $h$ in list $k$. (If $j = k$, it suffices to restrict $h$ to functions that *follow* $g$ in list $k$.)
- **L5.** [Loop on $f$.] Do step L6 for $f = g \mathbin{\&} h$, $f = \bar{g} \mathbin{\&} h$, $f = g \mathbin{\&} \bar{h}$, $f = g \mathbin{|} h$, and $f = g \oplus h$. (Here $g \mathbin{\&} h$ denotes the bitwise AND of the integers $g$ and $h$; we are representing truth tables by integers in binary notation.)
- **L6.** [Is $f$ new?] If $L(f) = \infty$, set $L(f) \leftarrow r$, $c \leftarrow c - 1$, and put $f$ in list $r$. Terminate the algorithm if $c = 0$. $\blacksquare$

Exercise 10 shows that a similar procedure will compute all depths $D(f)$.

With a little more work, we can in fact modify Algorithm L so that it finds better upper bounds on $C(f)$, by computing a heuristic bit vector $\phi(f)$ called

<!-- [Vol. 4A | Book Page 101 | PDF Page 118] -->
<a id="page-101"></a>

**Table 1**
THE NUMBER OF FOUR-VARIABLE FUNCTIONS WITH GIVEN COMPLEXITY

$$\begin{array}{rrr@{\qquad\qquad}rrr@{\qquad\qquad}rrr}
\hline
C(f) & \text{Classes} & \text{Functions} & L(f) & \text{Classes} & \text{Functions} & D(f) & \text{Classes} & \text{Functions} \\
\hline
0 & 2 & 10 & 0 & 2 & 10 & 0 & 2 & 10 \\
1 & 2 & 60 & 1 & 2 & 60 & 1 & 2 & 60 \\
2 & 5 & 456 & 2 & 5 & 456 & 2 & 17 & 1458 \\
3 & 20 & 2474 & 3 & 20 & 2474 & 3 & 179 & 56456 \\
4 & 34 & 10624 & 4 & 34 & 10624 & 4 & 22 & 7552 \\
5 & 75 & 24184 & 5 & 75 & 24184 & 5 & 0 & 0 \\
6 & 72 & 25008 & 6 & 68 & 24640 & 6 & 0 & 0 \\
7 & 12 & 2720 & 7 & 16 & 3088 & 7 & 0 & 0 \\
\hline
\end{array}$$

the "footprint" of $f$. A normal Boolean chain can begin in only $5\binom{n}{2}$ different ways, since the first step $x_{n+1}$ must be either $x_1 \land x_2$ or $\bar{x}_1 \land x_2$ or $x_1 \land \bar{x}_2$ or $x_1 \lor x_2$ or $x_1 \oplus x_2$ or $x_1 \land x_3$ or $\cdots$ or $x_{n-1} \oplus x_n$. Suppose $\phi(f)$ is a bit vector of length $5\binom{n}{2}$ and $U(f)$ is an upper bound on $C(f)$, with the following property: Every $1$ bit in $\phi(f)$ corresponds to the first step of some Boolean chain that computes $f$ in $U(f)$ steps.

Such pairs $(U(f), \phi(f))$ can be computed by extending the basic strategy of Algorithm L. Initially we set $U(f) \leftarrow 1$ and we set $\phi(f)$ to an appropriate vector $0\dots 010\dots 0$, for all functions $f$ of cost $1$. Then, for $r = 2, 3, \dots$, we proceed to look for functions $f = g \circ h$ where $U(g) + U(h) = r - 1$, as before, but with two changes: (1) If the footprints of $g$ and $h$ have at least one element in common, namely if $\phi(g) \mathbin{\&} \phi(h) \ne 0$, then we know that $C(f) \le r - 1$, so we can decrease $U(f)$ if it was $\ge r$. (2) If the cost of $g \circ h$ is equal to (but not less than) our current upper bound $U(f)$, we can set $\phi(f) \leftarrow \phi(f) \mathbin{|} (\phi(g) \mathbin{|} \phi(h))$ if $U(f) = r$, $\phi(f) \leftarrow \phi(f) \mathbin{|} (\phi(g) \mathbin{\&} \phi(h))$ if $U(f) = r - 1$. Exercise 11 works out the details.

It turns out that this footprint heuristic is powerful enough to find chains of optimum cost $U(f) = C(f)$ for all functions $f$, when $n = 4$. Moreover, we'll see later that footprints also help us solve more complicated evaluation problems.

According to Table 7.1.1–5, the $2^{16} = 65{,}536$ functions of four variables belong to only $222$ distinct classes when we ignore minor differences due to permutation of variables and/or complementation of values. Algorithm L and its variants lead to the overall statistics shown in Table 1.

**\*Evaluation with minimum memory.** Suppose the Boolean values $x_1, \dots, x_n$ appear in $n$ registers, and we want to evaluate a function by performing a sequence of operations having the form

$$x_{j(i)} \leftarrow x_{j(i)} \circ_i x_{k(i)}, \qquad \text{for } 1 \le i \le r, \tag{12}$$

where $1 \le j(i) \le n$ and $1 \le k(i) \le n$ and $\circ_i$ is a binary operator. At the end of the computation, the desired function value should appear in one of the registers. When $n = 3$, for example, the four-step sequence

$$\begin{aligned}
x_1 &\leftarrow x_1 \oplus x_2 \\
x_3 &\leftarrow x_3 \land x_1 \\
x_2 &\leftarrow x_2 \land \bar{x}_1 \\
x_3 &\leftarrow x_3 \lor x_2
\end{aligned}
\qquad
\begin{array}{lll}
(x_1 = 00001111 & x_2 = 00110011 & x_3 = 01010101) \\
(x_1 = 00111100 & x_2 = 00110011 & x_3 = 01010101) \\
(x_1 = 00111100 & x_2 = 00110011 & x_3 = 00010100) \\
(x_1 = 00111100 & x_2 = 00000011 & x_3 = 00010100) \\
(x_1 = 00111100 & x_2 = 00000011 & x_3 = 00010111)
\end{array} \tag{13}$$

<!-- [Vol. 4A | Book Page 102 | PDF Page 119] -->
<a id="page-102"></a>

computes the median $\langle x_1 x_2 x_3 \rangle$ and puts it into the original position of $x_3$. (All eight possibilities for the register contents are shown here as truth tables, before and after each operation.)

In fact we can check the calculation by working with only one truth table at a time, instead of keeping track of all three, if we analyze the situation backwards. Let $f_l(x_1, \dots, x_n)$ denote the function computed by steps $l, l + 1, \dots, r$ of the sequence, omitting the first $l - 1$ steps; thus, in our example, $f_2(x_1, x_2, x_3)$ would be the result in $x_3$ after the three steps $x_3 \leftarrow x_3 \land x_1$, $x_2 \leftarrow x_2 \land \bar{x}_1$, $x_3 \leftarrow x_3 \lor x_2$. Then the function computed in register $x_3$ by all four steps is

$$f_1(x_1, x_2, x_3) = f_2(x_1 \oplus x_2, x_2, x_3). \tag{14}$$

Similarly $f_2(x_1, x_2, x_3) = f_3(x_1, x_2, x_3 \land x_1)$, $f_3(x_1, x_2, x_3) = f_4(x_1, x_2 \land \bar{x}_1, x_3)$, $f_4(x_1, x_2, x_3) = f_5(x_1, x_2, x_3 \lor x_2)$, and $f_5(x_1, x_2, x_3) = x_3$. We can therefore go back from $f_5$ to $f_4$ to $\cdots$ to $f_1$ by operating on truth tables in an appropriate way.

For example, suppose $f(x_1, x_2, x_3)$ is a function whose truth table is

$$t = a_0 a_1 a_2 a_3 a_4 a_5 a_6 a_7;$$

then the truth table for $g(x_1, x_2, x_3) = f(x_1 \oplus x_2, x_2, x_3)$ is

$$u = a_0 a_1 a_6 a_7 a_4 a_5 a_2 a_3,$$

obtained by replacing $a_x$ by $a_{x'}$, where

$$x = (x_1 x_2 x_3)_2 \qquad \text{implies} \qquad x' = \bigl((x_1 \oplus x_2) x_2 x_3\bigr)_2.$$

Similarly the truth table for, say, $h(x_1, x_2, x_3) = f(x_1, x_2, x_3 \land x_1)$ is

$$v = a_0 a_0 a_2 a_2 a_4 a_5 a_6 a_7.$$

And we can use bitwise operations to compute $u$ and $v$ from $t$ (see 7.1.3–(83)):

$$\begin{aligned}
u &= t \oplus \bigl((t \oplus (t \gg 4) \oplus (t \ll 4)) \mathbin{\&} (00110011)_2\bigr); \tag{15} \\
v &= t \oplus \bigl((t \oplus (t \gg 1)) \mathbin{\&} (01010000)_2\bigr). \tag{16}
\end{aligned}$$

Let $C_m(f)$ be the length of a shortest minimum-memory computation for $f$. The backward-computation principle tells us that, if we know the truth tables of all functions $f$ with $C_m(f) < r$, we can readily find all the truth tables of functions with $C_m(f) = r$. Namely, we can restrict consideration to normal functions as before. Then, for all normal $g$ such that $C_m(g) = r - 1$, we can construct the $5n(n - 1)$ truth tables for

$$g(x_1, \dots, x_{j-1}, x_j \circ x_k, x_{j+1}, \dots, x_n) \tag{17}$$

and mark them with cost $r$ if they haven't previously been marked. Exercise 14 shows that those truth tables can all be computed by performing simple bitwise operations on the truth table for $g$.

When $n = 4$, all but $13$ of the $222$ basic function types turn out to have $C_m(f) = C(f)$, so they can be evaluated in minimum memory without increasing the cost. In particular, all of the symmetric functions have this property—although that fact is not at all obvious from Fig. 9. Five classes of functions

<!-- [Vol. 4A | Book Page 103 | PDF Page 120] -->
<a id="page-103"></a>

have $C(f) = 5$ but $C_m(f) = 6$; eight classes have $C(f) = 6$ but $C_m(f) = 7$. The most interesting example of the latter type is probably the function $(x_1 \lor x_2) \oplus (x_3 \lor x_4) \oplus (x_1 \land x_2 \land x_3 \land x_4)$, which has cost $6$ because of the formula

$$x_1 \oplus (x_3 \lor x_4) \oplus \bigl(x_2 \land (\bar{x}_1 \lor (x_3 \land x_4))\bigr), \tag{18}$$

but it has no minimum-memory chain of length less than $7$. (See exercise 15.)

**\*Determining the minimum cost.** The exact value of $C(f)$ can be found by observing that all optimum Boolean chains $(x_{n+1}, \dots, x_{n+r})$ for $f$ obviously satisfy at least one of three conditions:

- i) $x_{n+r} = x_j \circ x_k$, where $x_j$ and $x_k$ use no common intermediate results;
- ii) $x_{n+1} = x_j \circ x_k$, where either $x_j$ or $x_k$ is not used in steps $x_{n+2}, \dots, x_{n+r}$;
- iii) Neither of the above, even when the intermediate steps are renumbered.

In case (i) we have $f = g \circ h$, where $C(g) + C(h) = r - 1$, and we can call this a "top-down" construction. In case (ii) we have $f(x_1, \dots, x_n) = g(x_1, \dots, x_{j-1}, x_j \circ x_k, x_{j+1}, \dots, x_n)$, where $C(g) = r - 1$; we call this construction "bottom-up."

The best chains that recursively use only top-down constructions correspond to minimum formula length, $L(f)$. The best chains that recursively use only bottom-up constructions correspond to minimum-memory calculations, of length $C_m(f)$. We can do better yet, by mixing top-down constructions with bottom-up constructions; but we still won't know that we've found $C(f)$, because a special chain belonging to case (iii) might be shorter.

Fortunately such special chains are rare, because they must satisfy rather strong conditions, and they can be exhaustively listed when $n$ and $r$ aren't too large. For example, exercise 19 proves that no special chains exist when $r < n + 2$; and when $n = 4$, $r = 6$, there are only $25$ essentially different special chains that cannot obviously be shortened:

![The 25 essentially different special chains for n = 4, r = 6](../../assets/vol4a/fig_7_1_2_p103_special_chains.png)

By systematically trying $5^r$ possibilities in every special chain, one for each way to assign a normal operator to the internal nodes of the tree, we will find at least

<!-- [Vol. 4A | Book Page 104 | PDF Page 121] -->
<a id="page-104"></a>

one function $f$ in every equivalence class for which the minimum cost $C(f)$ is achievable only in case (iii).

In fact, when $n = 4$ and $r = 6$, these $25 \cdot 5^6 = 390{,}625$ trials yield only one class of functions that can't be computed in $6$ steps by any top-down-plus-bottom-up chain. The missing class, typified by the partially symmetric function $(\langle x_1 x_2 x_3 \rangle \lor x_4) \oplus (x_1 \land x_2 \land x_3)$, can be reached in six steps by appropriately specializing any of the first five chains illustrated above; for example, one way is

$$\begin{aligned}
x_5 &= x_1 \land x_2, \quad x_6 = x_1 \lor x_2, \quad x_7 = x_3 \oplus x_5, \\
&\qquad\qquad\qquad x_8 = x_4 \land \bar{x}_5, \quad x_9 = x_6 \land x_7, \quad x_{10} = x_8 \lor x_9,
\end{aligned} \tag{19}$$

corresponding to the first special chain. Since all other functions have $L(f) \le 7$, these trial calculations have established the true minimum cost in all cases.

*Historical notes:* The first concerted attempts to evaluate all Boolean functions $f(w, x, y, z)$ optimally were reported in *Annals of the Computation Laboratory of Harvard University* **27** (1951), where Howard Aiken's staff presented heuristic methods and extensive tables of the best switching circuits they were able to construct. Their cost measure $V(f)$ was different from the cost $C(f)$ that we've been considering, because it was based on "control grids" of vacuum tubes: They had four kinds of gates, $\text{NOT}(f)$, $\text{NAND}(f, g)$, $\text{OR}(f_1, \dots, f_k)$, and $\text{AND}(f_1, \dots, f_k)$, respectively costing $1$, $2$, $k$, and $0$. Every input to $\text{NOT}$, $\text{NAND}$, or $\text{OR}$ could be either a variable, or the complement of a variable, or the result of a previous gate; every input to $\text{AND}$ had to be the output of either $\text{NOT}$ or $\text{NAND}$ that wasn't also used elsewhere.

With those cost criteria, a function might not have the same cost as its complement. One could, for instance, evaluate $x \land y$ as $\text{AND}(\text{NOT}(\bar{x}), \text{NOT}(\bar{y}))$, with cost $2$; but the cost of $\bar{x} \lor (\bar{y} \land \bar{z}) = \text{NAND}(x, \text{OR}(y, z))$ was $4$ while its complement $x \land (y \lor z) = \text{AND}(\text{NOT}(\bar{x}), \text{NAND}(\bar{y}, \bar{z}))$ cost only $3$. Therefore the Harvard researchers needed to consider $402$ essentially different classes of 4-variable functions instead of $222$ (see the answer to exercise 7.1.1–125). Of course in those days they worked mostly by hand. They found $V(f) < 20$ in all cases, except for the $64$ functions equivalent to $S_{0,1}(w, x, y, z) \lor (S_2(w, x, y) \land z)$, which they evaluated with $20$ control grids as follows:

$$\begin{aligned}
g_1 &= \text{AND}(\text{NOT}(\bar{w}), \text{NOT}(\bar{x})), \quad g_2 = \text{NAND}(\bar{y}, z), \\
&\qquad g_3 = \text{AND}(\text{NOT}(w), \text{NOT}(x)); \\
f &= \text{AND}\bigl(\text{NAND}(g_1, g_2), \text{NAND}(g_3, \text{AND}(\text{NOT}(\bar{y}), \text{NOT}(\bar{z}))), \\
&\qquad\qquad\qquad \text{NOT}(\text{AND}(\text{NOT}(g_3), \text{NOT}(\bar{y}), \text{NOT}(z))), \\
&\qquad\qquad\qquad\qquad\qquad \text{NOT}(\text{AND}(\text{NOT}(g_1), \text{NOT}(g_2), \text{NOT}(g_3)))\bigr).
\end{aligned} \tag{20}$$

The first computer program to find provably optimum circuits was written by Leo Hellerman [*IEEE Transactions* **EC-12** (1963), 198–223], who determined the fewest $\text{NOR}$ gates needed to evaluate any given function $f(x, y, z)$. He required every input of every gate to be either an uncomplemented variable or the output of a previous gate; fan-in and fan-out were limited to at most $3$. When two circuits had the same gate count, he preferred the one with smallest

<!-- [Vol. 4A | Book Page 105 | PDF Page 122] -->
<a id="page-105"></a>

**Table 2**
THE NUMBER OF FIVE-VARIABLE FUNCTIONS WITH GIVEN COMPLEXITY

$$\begin{array}{rrr@{\qquad}rrr@{\qquad}rrr}
\hline
C(f) & \text{Classes} & \text{Functions} & L(f) & \text{Classes} & \text{Functions} & D(f) & \text{Classes} & \text{Functions} \\
\hline
0 & 2 & 12 & 0 & 2 & 12 & 0 & 2 & 12 \\
1 & 2 & 100 & 1 & 2 & 100 & 1 & 2 & 100 \\
2 & 5 & 1140 & 2 & 5 & 1140 & 2 & 17 & 5350 \\
3 & 20 & 11570 & 3 & 20 & 11570 & 3 & 1789 & 6702242 \\
4 & 93 & 109826 & 4 & 93 & 109826 & 4 & 614316 & 4288259592 \\
5 & 389 & 995240 & 5 & 366 & 936440 & 5 & 0 & 0 \\
6 & 1988 & 8430800 & 6 & 1730 & 7236880 & 6 & 0 & 0 \\
7 & 11382 & 63401728 & 7 & 8782 & 47739088 & 7 & 0 & 0 \\
8 & 60713 & 383877392 & 8 & 40297 & 250674320 & 8 & 0 & 0 \\
9 & 221541 & 1519125536 & 9 & 141422 & 955812256 & 9 & 0 & 0 \\
10 & 293455 & 2123645248 & 10 & 273277 & 1945383936 & 10 & 0 & 0 \\
11 & 26535 & 195366784 & 11 & 145707 & 1055912608 & 11 & 0 & 0 \\
12 & 1 & 1920 & 12 & 4423 & 31149120 & 12 & 0 & 0 \\
\hline
\end{array}$$

sum-of-inputs. For example, he computed $\bar{x} = \text{NOR}(x)$ with cost $1$; $x \lor y \lor z = \text{NOR}(\text{NOR}(x, y, z))$ with cost $2$; $\langle xyz \rangle = \text{NOR}(\text{NOR}(x, y), \text{NOR}(x, z), \text{NOR}(y, z))$ with cost $4$; $S_1(x, y, z) = \text{NOR}(\text{NOR}(x, y, z), \langle xyz \rangle)$ with cost $6$; etc. Since he limited the fan-out to $3$, he found that every function of three variables could be evaluated with cost $7$ or less, except for the parity function $x \oplus y \oplus z = (x \equiv y) \equiv z$, where $x \equiv y$ has cost $4$ because it is $\text{NOR}(\text{NOR}(x, \text{NOR}(x, y)), \text{NOR}(y, \text{NOR}(x, y)))$.

Electrical engineers continued to explore other cost criteria; but four-variable functions seemed out of reach until 1977, when Frank M. Liang established the values of $C(f)$ shown in Table 1. Liang's unpublished derivation was based on a study of all chains that cannot be reduced by the bottom-up construction.

**The case $n = 5$.** There are $616{,}126$ classes of essentially different functions $f(x_1, x_2, x_3, x_4, x_5)$, according to Table 7.1.1–5. Computers are now fast enough that this number is no longer frightening; so the author decided while writing this section to investigate $C(f)$ for all Boolean functions of five variables. Thanks to a bit of good luck, complete results could indeed be obtained, leading to the statistics shown in Table 2.

For this calculation Algorithm L and its variants were modified to deal with class representatives, instead of with the entire set of $2^{31}$ normal truth tables. The method of exercise 7.2.1.2–20 made it easy to generate all functions of a class, given any one of them, resulting in a thousand-fold speedup. The bottom-up method was enhanced slightly, allowing it to deduce for example that $f(x_1 \land x_2, x_1 \lor x_2, x_3, x_4, x_5)$ has cost $\le r$ if $C(f) = r - 2$. After all classes of cost $10$ had been found, the top-down and bottom-up methods were able to find chains of length $\le 11$ for all but seven classes of functions. Then the time-consuming part of the computation began, in which approximately $53$ million special chains with $n = 5$ and $r = 11$ were generated; every such chain led to $5^{11} = 48{,}828{,}125$ functions, some of which would hopefully fall into the seven remaining mystery classes. But only six of those classes were found to have 11-step solutions. The lone survivor, whose truth table is $\text{169ae443}$ in hexadecimal notation, is the unique class for which $C(f) = 12$, and it also has $L(f) = 12$.

<!-- [Vol. 4A | Book Page 106 | PDF Page 123] -->
<a id="page-106"></a>

![Fig. 10. Boolean chains of minimum cost for symmetric functions of five variables.](../../assets/vol4a/fig_7_1_2_10.png)

The resulting constructions of symmetric functions are shown in Fig. 10. Some of them are astonishingly beautiful; some of them are beautifully simple; and others are simply astonishing. (Look, for example, at the 8-step computation of $S_{2,3}(x_1, x_2, x_3, x_4, x_5)$, or the elegant formula for $S_{2,3,4}$, or the nonmonotonic chains for $S_{4,5}$ and $S_{3,4,5}$.) Incidentally, Table 2 shows that all 5-variable functions have depth $\le 4$, but no attempt to minimize depth has been made in Fig. 10.

It turns out that all of these symmetric functions can be evaluated in minimum memory without increasing the cost. No simple reason is known.

<!-- [Vol. 4A | Book Page 107 | PDF Page 124] -->
<a id="page-107"></a>

**Multiple outputs.** We often want to evaluate several different Boolean functions $f_1(x_1, \dots, x_n)$, $\dots$, $f_m(x_1, \dots, x_n)$ at the same input values $x_1, \dots, x_n$; in other words, we often want to evaluate a multibit function $y = f(x)$, where $y = f_1 \dots f_m$ is a binary vector of length $m$ and $x = x_1 \dots x_n$ is a binary vector of length $n$. With luck, much of the work involved in the computation of one component value $f_j(x_1, \dots, x_n)$ can be shared with the operations that are needed to evaluate the other component values $f_k(x_1, \dots, x_n)$.

Let $C(f) = C(f_1 \dots f_m)$ be the length of a shortest Boolean chain that computes all of the nontrivial functions $f_j$. More precisely, the chain $(x_{n+1}, \dots, x_{n+r})$ should have the property that, for $1 \le j \le m$, either $f_j(x_1, \dots, x_n) = x_{l(j)}$ or $f_j(x_1, \dots, x_n) = \bar{x}_{l(j)}$, for some $l(j)$ with $0 \le l(j) \le n + r$, where $x_0 = 0$. Clearly $C(f) \le C(f_1) + \cdots + C(f_m)$, but we might be able to do much better.

For example, suppose we want to compute the functions $z_1$ and $z_0$ defined by

$$(z_1 z_0)_2 = x_1 + x_2 + x_3, \tag{21}$$

the two-bit binary sum of three Boolean variables. We have

$$z_1 = \langle x_1 x_2 x_3 \rangle \qquad \text{and} \qquad z_0 = x_1 \oplus x_2 \oplus x_3, \tag{22}$$

so the individual costs are $C(z_1) = 4$ and $C(z_0) = 2$. But it's easy to see that the combined cost $C(z_1 z_0)$ is at most $5$, because $x_1 \oplus x_2$ is a suitable first step in the evaluation of each bit $z_j$:

$$\begin{aligned}
x_4 &= x_1 \oplus x_2, & z_0 &= x_5 = x_3 \oplus x_4; \\
x_6 &= x_3 \land x_4, & x_7 &= x_1 \land x_2, \quad z_1 = x_8 = x_6 \lor x_7.
\end{aligned} \tag{23}$$

Furthermore, exhaustive calculations show that $C(z_1 z_0) > 4$; hence $C(z_1 z_0) = 5$.

Electrical engineers traditionally call a circuit for (21) a *full adder*, because $n$ such building blocks can be hooked together to add two $n$-bit numbers. The special case of (22) in which $x_3 = 0$ is also important, although it boils down simply to

$$z_1 = x_1 \land x_2 \qquad \text{and} \qquad z_0 = x_1 \oplus x_2 \tag{24}$$

and has complexity $2$; engineers call it a "half adder" in spite of the fact that the cost of a full adder exceeds the cost of two half adders.

The general problem of radix-2 addition

$$\begin{array}{r}
(x_{n-1} \dots x_1 x_0)_2 \\
(y_{n-1} \dots y_1 y_0)_2 \\
\hline
(z_n z_{n-1} \dots z_1 z_0)_2
\end{array} \tag{25}$$

is to compute $n + 1$ Boolean outputs $z_n \dots z_1 z_0$ from the $2n$ Boolean inputs $x_{n-1} \dots x_1 x_0 y_{n-1} \dots y_1 y_0$; and it is readily solved by the formulas

$$c_{j+1} = \langle x_j y_j c_j \rangle, \qquad z_j = x_j \oplus y_j \oplus c_j, \qquad \text{for } 0 \le j < n, \tag{26}$$

where the $c_j$ are "carry bits" and we have $c_0 = 0$, $z_n = c_n$. Therefore we can use a half adder to compute $c_1$ and $z_0$, followed by $n - 1$ full adders to compute the other $c$'s and $z$'s, accumulating a total cost of $5n - 3$. And in fact N. P. Red'kin [*Problemy Kibernetiki* **38** (1981), 181–216] has proved that $5n - 3$ steps

<!-- [Vol. 4A | Book Page 108 | PDF Page 125] -->
<a id="page-108"></a>

are actually necessary, by constructing an elaborate 35-page proof by induction, which concludes with Case 2.2.2.3.1.2.3.2.4.3(!). But the depth of this circuit, $2n - 1$, is far too large for practical parallel computation, so a great deal of effort has gone into the task of devising circuits for addition that have depth $O(\log n)$ as well as reasonable cost. (See exercises 41–44.)

Now let's extend (21) and try to compute a general "sideways sum"

$$(z_{\lfloor \lg n \rfloor} \dots z_1 z_0)_2 = x_1 + x_2 + \cdots + x_n. \tag{27}$$

If $n = 2k + 1$, we can use $k$ full adders to reduce the sum to $(x_1 + \cdots + x_n) \bmod 2$ plus $k$ bits of weight $2$, because each full adder decreases the number of weight-1 bits by $2$. For example, if $n = 9$ and $k = 4$ the computation is

$$\begin{aligned}
x_{10} &= x_1 \oplus x_2 \oplus x_3, & x_{11} &= x_4 \oplus x_5 \oplus x_6, & x_{12} &= x_7 \oplus x_8 \oplus x_9, & x_{13} &= x_{10} \oplus x_{11} \oplus x_{12}, \\
y_1 &= \langle x_1 x_2 x_3 \rangle, & y_2 &= \langle x_4 x_5 x_6 \rangle, & y_3 &= \langle x_7 x_8 x_9 \rangle, & y_4 &= \langle x_{10} x_{11} x_{12} \rangle,
\end{aligned}$$

and we have $x_1 + \cdots + x_9 = x_{13} + 2(y_1 + y_2 + y_3 + y_4)$. If $n = 2k$ is even, a similar reduction applies but with a half adder at the end. The bits of weight $2$ can then be summed in the same way; so we obtain the recurrence

$$s(n) = 5\lfloor n/2 \rfloor - 3[n \text{ even}] + s(\lfloor n/2 \rfloor), \qquad s(0) = 0, \tag{28}$$

for the total number of gates needed to compute $z_{\lfloor \lg n \rfloor} \dots z_1 z_0$. (A closed formula for $s(n)$ appears in exercise 30.) We have $s(n) < 5n$, and the first values

$$\begin{array}{r@{\ =\ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 \\
s(n) & 0 & 2 & 5 & 9 & 12 & 17 & 20 & 26 & 29 & 34 & 37 & 44 & 47 & 52 & 55 & 63 & 66 & 71 & 74 & 81
\end{array}$$

show that the method is quite efficient even for small $n$. For example, when $n = 5$ it produces

![Sideways sum circuit for n = 5 (29)](../../assets/vol4a/eq_7_1_2_29.png)

$$\tag{29}$$

which computes three different symmetric functions $z_2 = S_{4,5}(x_1, \dots, x_5)$, $z_1 = S_{2,3}(x_1, \dots, x_5)$, $z_0 = S_{1,3,5}(x_1, \dots, x_5)$ in just $12$ steps. The 10-step computation of $S_{4,5}$ is optimum, according to Fig. 10; of course the 4-step computation of $S_{1,3,5}$ is also optimum. Furthermore, although $C(S_{2,3}) = 8$, the function $S_{2,3}$ is computed here in a clever 10-step way that shares all but one gate with $S_{4,5}$.

Notice that we can now compute *any* symmetric function efficiently, because every symmetric function of $\{x_1, \dots, x_n\}$ is a Boolean function of $z_{\lfloor \lg n \rfloor} \dots z_1 z_0$. We know, for example, that any Boolean function of four variables has complexity $\le 7$; therefore any symmetric function $S_{k_1, \dots, k_t}(x_1, \dots, x_{15})$ costs at most $s(15) + 7 = 62$. Surprise: The symmetric functions of $n$ variables were among the hardest of all to evaluate, when $n$ was small, but they're among the easiest when $n \ge 10$.

<!-- [Vol. 4A | Book Page 109 | PDF Page 126] -->
<a id="page-109"></a>

We can also compute *sets* of symmetric functions efficiently. If we want, say, to evaluate all $n + 1$ symmetric functions $S_k(x_1, \dots, x_n)$ for $0 \le k \le n$ with a single Boolean chain, we simply need to evaluate the first $n + 1$ *minterms* of $z_0$, $z_1$, $\dots$, $z_{\lfloor \lg n \rfloor}$. For example, when $n = 5$ the minterms that give us all functions $S_k$ are respectively $S_0 = \bar{z}_0 \land \bar{z}_1 \land \bar{z}_2$, $S_1 = \bar{z}_0 \land \bar{z}_1 \land z_2$, $\dots$, $S_5 = z_0 \land \bar{z}_1 \land z_2$.

How hard is it to compute all $2^n$ minterms of $n$ variables? Electrical engineers call this function an $n$-to-$2^n$ *binary decoder*, because it converts $n$ bits $x_1 \dots x_n$ into a sequence of $2^n$ bits $d_0 d_1 \dots d_{2^n-1}$, exactly one of which is $1$. The principle of "divide and conquer" suggests that we first evaluate all minterms on the first $\lceil n/2 \rceil$ variables, as well as all minterms on the last $\lfloor n/2 \rfloor$; then $2^n$ $\text{AND}$ gates will finish the job. The cost of this method is $t(n)$, where

$$t(0) = t(1) = 0; \qquad t(n) = 2^n + t(\lceil n/2 \rceil) + t(\lfloor n/2 \rfloor) \quad \text{for } n \ge 2. \tag{30}$$

So $t(n) = 2^n + O(2^{n/2})$; there's roughly one gate per minterm. (See exercise 32.)

Functions with multiple outputs often help us build larger functions with single outputs. For example, we've seen that the sideways adder (27) allows us to compute symmetric functions; and an $n$-to-$2^n$ decoder also has many applications, in spite of the fact that $2^n$ can be huge when $n$ is large. A case in point is the $2^m$-*way multiplexer* $M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1})$, also known as the $m$-bit *storage access function*, which has $n = m + 2^m$ inputs and takes the value $y_k$ when $(x_1 \dots x_m)_2 = k$. By definition we have

$$M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1}) = \bigvee_{k=0}^{2^m-1} (d_k \land y_k), \tag{31}$$

where $d_k$ is the $k$th output of an $m$-to-$2^m$ binary decoder; thus, by (30), we can evaluate $M_m$ with $2^m + (2^m - 1) + t(m) = 3n + O(\sqrt{n}\,)$ gates. But exercise 39 shows that we can actually reduce the cost to only $2n + O(\sqrt{n}\,)$. (See also exercise 79.)

**Asymptotic facts.** When the number of variables is small, our exhaustive-search methods have turned up lots of cases where Boolean functions can be evaluated with stunning efficiency. So it's natural to expect that, when more variables are present, even more opportunities for ingenious evaluations will arise. But the truth is exactly the opposite, at least from a statistical standpoint:

**Theorem S.** *The cost of almost every Boolean function $f(x_1, \dots, x_n)$ exceeds $2^n/n$. More precisely, if $c(n, r)$ Boolean functions have complexity $\le r$, we have*

$$(r - 1)!\, c(n, r) \le 2^{2r+1} (n + r - 1)^{2r}. \tag{32}$$

*Proof.* If a function can be computed in $r - 1$ steps, it is also computable by an $r$-step chain. (This statement is obvious when $r = 1$; otherwise we can let $x_{n+r} = x_{n+r-1} \land x_{n+r-1}$.) We will show that there aren't very many $r$-step chains, hence we can't compute very many different functions with cost $\le r$.

Let $\pi$ be a permutation of $\{1, \dots, n + r\}$ that takes $1 \mapsto 1$, $\dots$, $n \mapsto n$, and $n + r \mapsto n + r$; there are $(r - 1)!$ such permutations. Suppose $(x_{n+1}, \dots, x_{n+r})$ is a

<!-- [Vol. 4A | Book Page 110 | PDF Page 127] -->
<a id="page-110"></a>

Boolean chain in which each of the intermediate steps $x_{n+1}, \dots, x_{n+r-1}$ is used in at least one subsequent step. Then the permuted chains defined by the rule

$$x_i = x_{j'(i)} \circ_i' x_{k'(i)} = x_{j(i\pi)\pi^-} \circ_{i\pi} x_{k(i\pi)\pi^-}, \qquad \text{for } n < i \le n + r, \tag{33}$$

are distinct for different $\pi$. (If $\pi$ takes $a \mapsto b$, we write $b = a\pi$ and $a = b\pi^-$.) For example, if $\pi$ takes $5 \mapsto 6 \mapsto 7 \mapsto 8 \mapsto 9 \mapsto 5$, the chain (7) becomes

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{Original} & \text{Permuted} \\[3pt]
\begin{aligned}
x_5 &= x_1 \oplus x_3, \\
x_6 &= x_1 \oplus x_2, \\
x_7 &= x_3 \oplus x_4, \\
x_8 &= x_5 \lor x_6, \\
x_9 &= x_6 \oplus x_7, \\
x_{10} &= x_8 \land \bar{x}_9;
\end{aligned}
&
\begin{aligned}
x_5 &= x_1 \oplus x_2, \\
x_6 &= x_3 \oplus x_4, \\
x_7 &= x_9 \lor x_5, \\
x_8 &= x_5 \oplus x_6, \\
x_9 &= x_1 \oplus x_3, \\
x_{10} &= x_7 \land \bar{x}_8.
\end{aligned}
\end{array} \tag{34}$$

Notice that we might have $j'(i) \ge k'(i)$ or $j'(i) > i$ or $k'(i) > i$, contrary to our usual rules. But the permuted chain computes the same function $x_{n+r}$ as before, and it doesn't have any cycles by which an entry is defined indirectly in terms of itself, because the permuted $x_i$ is the original $x_{i\pi}$.

We can restrict consideration to *normal* Boolean chains, as remarked earlier. So the $c(n, r)/2$ normal Boolean functions of cost $\le r$ lead to $(r - 1)!\,c(n, r)/2$ different permuted chains, where the operator $\circ_i$ in each step is either $\land$, $\lor$, $\overline{\supset}$, or $\oplus$. And there are at most $4^r(n + r - 1)^{2r}$ such chains, because there are four choices for $\circ_i$ and $n + r - 1$ choices for each of $j(i)$ and $k(i)$, for $n < i \le n + r$. Equation (32) follows; and we obtain the opening statement of the theorem by setting $r = \lfloor 2^n/n \rfloor$. (See exercise 46.) $\blacksquare$

On the other hand, there's also good news for infinity-minded people: We can actually evaluate every Boolean function of $n$ variables with only slightly more than $2^n/n$ steps of computation, even if we avoid $\oplus$ and $\equiv$, using a technique devised by C. E. Shannon and improved by O. B. Lupanov [*Bell System Tech. J.* **28** (1949), 59–98, Theorem 6; *Isvestiia VUZov, Radiofizika* **1** (1958), 120–140].

In fact, the Shannon–Lupanov approach leads to useful results even when $n$ is small, so let's get acquainted with it by studying a small example. Consider

$$f(x_1, x_2, x_3, x_4, x_5, x_6) = \bigl[(x_1 x_2 x_3 x_4 x_5 x_6)_2 \text{ is prime}\bigr], \tag{35}$$

a function that identifies all 6-bit prime numbers. Its truth table has $2^6 = 64$ bits, and we can work with it conveniently by using a $4 \times 16$ array to look at those bits instead of confining ourselves to one dimension:

$$\begin{array}{r@{\ }c@{\ }l}
& \begin{array}{@{}r@{\ =\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{}}
x_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
x_4 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 \\
x_5 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 & 0 & 0 & 1 & 1 \\
x_6 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1 & 0 & 1
\end{array} & \\[14pt]
\begin{array}{r@{}}
x_1 x_2 = 00 \\
x_1 x_2 = 01 \\[2pt]
x_1 x_2 = 10 \\
x_1 x_2 = 11
\end{array}
&
\begin{array}{|@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }c@{\ }|}
\hline
0 & 0 & 1 & 1 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 \\
0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1 \\[2pt]
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1 & 0 & 0 \\
\hline
\end{array}
&
\begin{array}{@{}l}
\left.\vphantom{\begin{array}{c}0\\0\end{array}}\right\} \text{Group 1} \\[2pt]
\left.\vphantom{\begin{array}{c}0\\0\end{array}}\right\} \text{Group 2}
\end{array}
\end{array} \tag{36}$$

<!-- [Vol. 4A | Book Page 111 | PDF Page 128] -->
<a id="page-111"></a>

The rows have been divided into two groups of two rows each; and each group of rows has $16$ columns, which are of four basic types, namely $\begin{smallmatrix}0\\0\end{smallmatrix}$, $\begin{smallmatrix}0\\1\end{smallmatrix}$, $\begin{smallmatrix}1\\0\end{smallmatrix}$, or $\begin{smallmatrix}1\\1\end{smallmatrix}$. Thus we see that the function can be expressed as

$$\begin{aligned}
f(x_1, \dots, x_6) = &\phantom{\lor\ } \bigl([x_1 x_2 \in \{00\}] \phantom{{, 01}} \land [x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{01\}] \phantom{{, 01}} \land [x_3 x_4 x_5 x_6 \in \{0001, 1111\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{00, 01\}] \land [x_3 x_4 x_5 x_6 \in \{0011, 0111, 1101\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{10\}] \phantom{{, 11}} \land [x_3 x_4 x_5 x_6 \in \{1001, 1111\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{11\}] \phantom{{, 11}} \land [x_3 x_4 x_5 x_6 \in \{1101\}]\bigr) \\
&\lor \bigl([x_1 x_2 \in \{10, 11\}] \land [x_3 x_4 x_5 x_6 \in \{0101, 1011\}]\bigr).
\end{aligned} \tag{37}$$

(The first line corresponds to group 1, type $\begin{smallmatrix}1\\0\end{smallmatrix}$, then comes group 1, type $\begin{smallmatrix}0\\1\end{smallmatrix}$, etc.; the last line corresponds to group 2 and type $\begin{smallmatrix}1\\1\end{smallmatrix}$.) A function like $[x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]$ is the $\text{OR}$ of three minterms of $\{x_3, x_4, x_5, x_6\}$.

In general we can view the truth table as a $2^k \times 2^{n-k}$ array, with $l$ groups of rows having either $\lfloor 2^k/l \rfloor$ or $\lceil 2^k/l \rceil$ rows in each group. A group of size $m$ will have columns of $2^m$ basic types. We form a conjunction $\bigl(g_{it}(x_1, \dots, x_k) \land h_{it}(x_{k+1}, \dots, x_n)\bigr)$ for each group $i$ and each nonzero type $t$, where $g_{it}$ is the $\text{OR}$ of all minterms of $\{x_1, \dots, x_k\}$ for the rows of the group where $t$ has a $1$, while $h_{it}$ is the $\text{OR}$ of all minterms of $\{x_{k+1}, \dots, x_n\}$ for the columns having type $t$ in group $i$. The $\text{OR}$ of all these conjunctions $(g_{it} \land h_{it})$ gives $f(x_1, \dots, x_n)$.

Once we've chosen the parameters $k$ and $l$, with $1 \le k \le n - 2$ and $1 \le l \le 2^k$, the computation starts by computing all the minterms of $\{x_1, \dots, x_k\}$ and all the minterms of $\{x_{k+1}, \dots, x_n\}$, in $t(k) + t(n - k)$ steps (see (30)). Then, for $1 \le i \le l$, we let group $i$ consist of rows for the values of $(x_1, \dots, x_k)$ such that $(i - 1)2^k/l \le (x_1 \dots x_k)_2 < i2^k/l$; it contains $m_i = \lceil i2^k/l \rceil - \lceil (i - 1)2^k/l \rceil$ rows. We form all functions $g_{it}$ for $t \in S_i$, the family of $2^{m_i} - 1$ nonempty subsets of those rows; $2^{m_i} - m_i - 1$ $\text{OR}$s of previously computed minterms will accomplish that task. We also form all functions $h_{it}$ representing columns of nonzero type $t$; for this purpose we'll need at most $2^{n-k}$ $\text{OR}$ operations in each group $i$, since we can $\text{OR}$ each minterm into the $h$ function of the appropriate type $t$. Finally we compute $f = \bigvee_{i=1}^l \bigvee_{t \in S_i} (g_{it} \land h_{it})$; each $\text{AND}$ operation is compensated by an unnecessary first $\text{OR}$ into $h_{it}$. So the total cost is at most

$$t(k) + t(n - k) + (l - 1) + \sum_{i=1}^l \bigl((2^{m_i} - m_i - 1) + 2^{n-k} + (2^{m_i} - 2)\bigr); \tag{38}$$

we want to choose $k$ and $l$ so that this upper bound is minimized. Exercise 52 discusses the best choice when $n$ is small. And when $n$ is large, a good choice yields a provably near-optimum chain, at least for most functions:

**Theorem L.** *Let $C(n)$ denote the cost of the most expensive Boolean functions of $n$ variables. Then as $n \to \infty$ we have*

$$\begin{aligned}
C(n) &\ge \frac{2^n}{n}\left(1 + \frac{\lg n}{n} + O\left(\frac{1}{n}\right)\right); \tag{39} \\
C(n) &\le \frac{2^n}{n}\left(1 + 3\frac{\lg n}{n} + O\left(\frac{1}{n}\right)\right). \tag{40}
\end{aligned}$$

<!-- [Vol. 4A | Book Page 112 | PDF Page 129] -->
<a id="page-112"></a>

*Proof.* Exercise 48 shows that the lower bound (39) is a consequence of Theorem S. For the upper bound, we set $k = \lfloor 2\lg n \rfloor$ and $l = \lceil 2^k/(n - 3\lg n) \rceil$ in Lupanov's method; see exercise 53. $\blacksquare$

**Synthesizing a good chain.** Formula (37) isn't the best way to implement a 6-bit prime detector, but it does suggest a decent strategy. For example, we needn't let variables $x_1$ and $x_2$ govern the rows: Exercise 51 shows that a better chain results if the rows are based on $x_5 x_6$ while the columns come from $x_1 x_2 x_3 x_4$, and in general there are many ways to partition a truth table by playing $k$ of the variables against the other $n - k$.

Furthermore, we can improve on (37) by using our complete knowledge of all 4-variable functions; there's no need to evaluate a function like $[x_3 x_4 x_5 x_6 \in \{0010, 0101, 1011\}]$ by first computing the minterms of $\{x_3, x_4, x_5, x_6\}$, if we know the best way to evaluate every such function from scratch. On the other hand, we do need to evaluate several 4-variable functions simultaneously, so the minterm approach might not be such a bad idea after all. Can we really improve on it?

Let's try to find a good way to synthesize a Boolean chain that computes a given set of 4-variable functions. The six functions of $x_3 x_4 x_5 x_6$ in (37) are rather tame (see exercise 54), so we'll learn more by considering a more interesting example chosen from everyday life.

![Seven-segment display layout](../../assets/vol4a/fig_7_1_2_p112_7seg.png)

A *seven-segment display* is a now-ubiquitous way to represent a 4-bit number $(x_1 x_2 x_3 x_4)_2$ in terms of seven cleverly positioned segments that are either visible or invisible. The segments are traditionally named $(a, b, c, d, e, f, g)$ as shown; we get a '$0$' by turning on segments $(a, b, c, d, e, f)$, but a '$1$' uses only segments $(b, c)$. (Incidentally, the idea for such displays was invented by F. W. Wood, *U.S. Patent* 974943 (1910), although Wood's original design used eight segments because he thought that a '$4$' requires a diagonal stroke.) Seven-segment displays usually support only the decimal digits '$0$', '$1$', $\dots$, '$9$'; but of course a computer scientist's digital watch should display also hexadecimal digits. So we shall design seven-segment logic that displays the sixteen digits

![Sixteen seven-segment hexadecimal digits (41)](../../assets/vol4a/eq_7_1_2_41.png)

$$\tag{41}$$

when given the respective inputs $x_1 x_2 x_3 x_4 = 0000$, $0001$, $0010$, $\dots$, $1111$.

In other words, we want to evaluate seven Boolean functions whose truth tables are respectively

$$\begin{aligned}
a &= 1011\ 0111\ 1110\ 0011, \\
b &= 1111\ 1001\ 1110\ 0100, \\
c &= 1101\ 1111\ 1111\ 0100, \\
d &= 1011\ 0110\ 1101\ 1110, \\
e &= 1010\ 0010\ 1011\ 1111, \\
f &= 1000\ 1111\ 1111\ 0011, \\
g &= 0011\ 1110\ 1111\ 1111.
\end{aligned} \tag{42}$$

<!-- [Vol. 4A | Book Page 113 | PDF Page 130] -->
<a id="page-113"></a>

If we simply wanted to evaluate each function separately, several methods that we've already discussed would tell us how to do it with minimum costs $C(a) = 5$, $C(b) = C(c) = C(d) = 6$, $C(e) = C(f) = 5$, and $C(g) = 4$; the total cost for all seven functions would then be $37$. But we want to find a single Boolean chain that contains them all, and the shortest such chain is presumably much more efficient. How can we discover it?

Well, the task of finding a truly optimum chain for $\{a, b, c, d, e, f, g\}$ is probably infeasible from a computational standpoint. But a surprisingly good solution can be found with the help of the "footprint" idea explained earlier. Namely, we know how to compute not only a function's minimum cost, but also the set of all first steps consistent with that minimum cost in a normal chain. Function $e$, for example, has cost $5$, but only if we evaluate it by starting with one of the instructions

$$x_5 = x_1 \oplus x_4 \qquad \text{or} \qquad x_5 = x_2 \land \bar{x}_3 \qquad \text{or} \qquad x_5 = x_2 \lor x_3.$$

Fortunately, one of the desirable first steps belongs to four of the seven footprints: Functions $c$, $d$, $f$, and $g$ can all be evaluated optimally by starting with $x_5 = x_2 \oplus x_3$. So that is a natural choice; it essentially saves us three steps, because we know that at most $33$ of the original $37$ steps will be needed to finish.

Now we can recompute the costs and footprints of all $2^{16}$ functions, proceeding as before but also initializing the cost of the new function $x_5$ to zero. The costs of functions $c$, $d$, $f$, and $g$ decrease by $1$ as a result, and the footprints change too. For example, function $a$ still has cost $5$, but its footprint has increased from $\{x_1 \oplus x_3, x_2 \land x_3\}$ to $\{x_1 \oplus x_3, x_1 \land x_4, \bar{x}_1 \land x_4, x_2 \land x_3, \bar{x}_2 \land x_4, x_2 \oplus x_4, x_4 \land x_5, x_4 \oplus x_5\}$ when the function $x_5 = x_2 \oplus x_3$ is available for free.

In fact, $x_6 = \bar{x}_1 \land x_4$ is common to four of the new footprints, so again we have a natural way to proceed. And when everything is recalculated with zero cost given to both $x_5$ and $x_6$, the subsequent step $x_7 = x_3 \land \bar{x}_6$ turns out to be desirable in five of the newest footprints. Continuing in this "greedy" fashion, we aren't always so lucky, but a chain of $22$ steps does emerge; and David Stevenson has shown that only $21$ steps are actually needed if we choose $x_{10}$ non-greedily:

$$\begin{aligned}
x_5 &= x_2 \oplus x_3, & x_{12} &= x_1 \land x_2, & \bar{a} &= x_{19} = x_{15} \oplus x_{18}, \\
x_6 &= \bar{x}_1 \land x_4, & x_{13} &= x_9 \land \bar{x}_{12}, & \bar{b} &= x_{20} = x_{11} \land \bar{x}_{13}, \\
x_7 &= x_3 \land \bar{x}_6, & x_{14} &= \bar{x}_3 \land x_{13}, & \bar{c} &= x_{21} = \bar{x}_8 \land x_{11}, \\
x_8 &= x_1 \oplus x_2, & x_{15} &= x_5 \oplus x_{14}, & \bar{d} &= x_{22} = x_9 \land \bar{x}_{16}, \\
x_9 &= x_4 \oplus x_5, & x_{16} &= x_1 \oplus x_7, & \bar{e} &= x_{23} = x_6 \lor x_{14}, \\
x_{10} &= x_3 \lor x_9, & x_{17} &= x_1 \lor x_5, & \bar{f} &= x_{24} = \bar{x}_8 \land x_{15}, \\
x_{11} &= x_6 \oplus x_{10}, & x_{18} &= x_6 \oplus x_{13}, & g &= x_{25} = x_7 \lor x_{17}.
\end{aligned} \tag{43}$$

(This is a *normal* chain, so it contains the normalizations $\{\bar{a}, \bar{b}, \bar{c}, \bar{d}, \bar{e}, \bar{f}, g\}$ instead of $\{a, b, c, d, e, f, g\}$. Simple changes will produce the unnormalized functions without changing the cost.)

**Partial functions.** In practice the output value of a Boolean function is often specified only at certain inputs $x_1 \dots x_n$, and the outputs in other cases don't really matter. We might know, for example, that some of the input combinations

<!-- [Vol. 4A | Book Page 114 | PDF Page 131] -->
<a id="page-114"></a>

will never arise. In such cases, we place an asterisk into the corresponding positions of the truth table, instead of specifying $0$ or $1$ everywhere.

The seven-segment display provides a case in point, because most of its applications involve only the ten binary-coded decimal inputs for which we have $(x_1 x_2 x_3 x_4)_2 \le 9$. We don't care what segments are visible in the other six cases. So the truth tables of (42) actually become

$$\begin{aligned}
a &= 1011\ 0111\ 11{**}\ {****}, \\
b &= 1111\ 1001\ 11{**}\ {****}, \\
c &= 1101\ 1111\ 11{**}\ {****}, \\
d &= 1011\ 0110\ 11{**}\ {****}, \\
e &= 1010\ 0010\ 10{**}\ {****}, \\
f &= 1000\ 111{*}\ 11{**}\ {****}, \\
g &= 0011\ 1110\ 11{**}\ {****}.
\end{aligned} \tag{44}$$

(Function $f$ here has an asterisk also in position $x_1 x_2 x_3 x_4 = 0111$, because a '$7$' can be displayed as either $\mathsf{7}$ [segments $a, b, c$] or $\mathsf{7}$ with upper-left hook [segments $a, b, c, f$]. Both of these styles appeared about equally often in the display units available to the author when this section was written. Truncated variants of the $\mathsf{6}$ [without segment $a$] and the $\mathsf{9}$ [without segment $d$] were sometimes seen in olden days, but they have thankfully disappeared.)

Asterisks in truth tables are generally known as *don't-cares*—a quaint term that could only have been invented by an electrical engineer. Table 3 shows that the freedom to choose arbitrary outputs is advantageous. For example, there are $\binom{16}{3}2^{13} = 4{,}587{,}520$ truth tables with $3$ don't-cares; $69\%$ of them cost $4$ or less, even though only $21\%$ of the asterisk-free truth tables permit such economy. On the other hand, don't-cares don't save us as much as we might hope; exercise 63 proves that a random function with, say, $30\%$ don't-cares in its truth table tends to save only about $30\%$ of the cost of a fully specified function.

What is the shortest Boolean chain that evaluates the seven partially specified functions in (44)? Our greedy-footprint method adapts itself readily to the presence of don't-cares, because we can $\text{OR}$ together the footprints of all $2^d$ functions that match a pattern with $d$ asterisks. The initial costs to evaluate each function separately are now reduced to $C(a) = 3$, $C(b) = C(c) = 2$, $C(d) = 5$, $C(e) = 2$, $C(f) = 3$, $C(g) = 4$, totalling just $21$ instead of $37$. Function $g$ hasn't gotten cheaper, but it does have a larger footprint. Proceeding as before, but taking advantage of the don't-cares, we now can find a suitable chain of length only $13$—a chain with fewer than two operations per output(!):

$$\begin{aligned}
x_5 &= x_1 \oplus x_2, & \bar{e} &= x_{10} = x_4 \lor x_8, & \bar{b} &= x_{15} = x_2 \land \bar{x}_{13}, \\
x_6 &= x_3 \land \bar{x}_4, & g &= x_{11} = x_7 \oplus x_8, & \bar{c} &= x_{16} = \bar{x}_2 \land x_6, \\
x_7 &= x_1 \oplus x_3, & x_{12} &= x_4 \oplus x_{11}, & \bar{f} &= x_{17} = \bar{x}_5 \land x_9. \\
x_8 &= x_2 \land \bar{x}_6, & \bar{d} &= x_{13} = x_{10} \land x_{12}, & & \\
x_9 &= x_3 \lor x_4, & \bar{a} &= x_{14} = \bar{x}_3 \land x_{13}, & &
\end{aligned} \tag{45}$$

**Tic-tac-toe.** Let's turn now to a slightly larger problem, based on a popular children's game. Two players take turns filling the cells of a $3 \times 3$ grid. One player writes $\mathsf{X}$'s and the other writes $\mathsf{O}$'s, continuing until there either are three

<!-- [Vol. 4A | Book Page 115 | PDF Page 132] -->
<a id="page-115"></a>

**Table 3**
THE NUMBER OF 4-VARIABLE FUNCTIONS WITH $d$ DON'T-CARES AND COST $c$

$$\begin{array}{l@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r}
\hline
& c = 0 & c = 1 & c = 2 & c = 3 & c = 4 & c = 5 & c = 6 & c = 7 \\
\hline
d = 0 & 10 & 60 & 456 & 2474 & 10624 & 24184 & 25008 & 2720 \\
d = 1 & 160 & 960 & 7296 & 35040 & 131904 & 227296 & 119072 & 2560 \\
d = 2 & 1200 & 7200 & 52736 & 221840 & 700512 & 816448 & 166144 & \\
d = 3 & 5600 & 33600 & 228992 & 831232 & 2045952 & 1381952 & 60192 & \\
d = 4 & 18200 & 108816 & 666528 & 2034408 & 3505344 & 1118128 & 3296 & \\
d = 5 & 43680 & 257472 & 1367776 & 3351488 & 3491648 & 433568 & 32 & \\
d = 6 & 80080 & 455616 & 2015072 & 3648608 & 1914800 & 86016 & & \\
d = 7 & 114400 & 606944 & 2115648 & 2474688 & 533568 & 12032 & & \\
d = 8 & 128660 & 604756 & 1528808 & 960080 & 71520 & 896 & & \\
d = 9 & 114080 & 440960 & 707488 & 197632 & 4160 & & & \\
d = 10 & 78960 & 224144 & 189248 & 20160 & & & & \\
d = 11 & 41440 & 72064 & 25472 & 800 & & & & \\
d = 12 & 15480 & 12360 & 1280 & & & & & \\
d = 13 & 3680 & 800 & & & & & & \\
d = 14 & 480 & & & & & & & \\
d = 15 & 32 & & & & & & & \\
d = 16 & 1 & & & & & & & \\
\hline
\end{array}$$

$\mathsf{X}$'s or three $\mathsf{O}$'s in a straight line (in which case that player wins) or all nine cells are filled without a winner (in which case it's a "cat's game" or tie). For example, the game might proceed thus:

![Sample tic-tac-toe game (46)](../../assets/vol4a/eq_7_1_2_46.png)

$$\tag{46}$$

$\mathsf{X}$ has won. Our goal is to design a machine that plays tic-tac-toe optimally—making a winning move from each position in which a forced victory is possible, and never making a losing move from a position in which defeat is avoidable.

More precisely, we will set things up so that there are $18$ Boolean variables $x_1, \dots, x_9, o_1, \dots, o_9$, which govern lamps to illuminate cells of the current position. The cells are numbered $\begin{smallmatrix} 1 & | & 2 & | & 3 \\ \hline 4 & | & 5 & | & 6 \\ \hline 7 & | & 8 & | & 9 \end{smallmatrix}$ as on a telephone dial. Cell $j$ displays an $\mathsf{X}$ if $x_j = 1$, an $\mathsf{O}$ if $o_j = 1$, or remains blank if $x_j = o_j = 0$.\* We never have $x_j = o_j = 1$, because that would display '$\otimes$'. We shall assume that the variables $x_1 \dots x_9 o_1 \dots o_9$ have been set to indicate a legal position in which nobody has won; the computer plays the $\mathsf{X}$'s, and it is the computer's turn to move. For this purpose we want to define nine functions $y_1, \dots, y_9$, where $y_j$ means "change $x_j$ from $0$ to $1$." If the current position is a cat's game, we should make $y_1 = \cdots = y_9 = 0$; otherwise exactly one $y_j$ should be equal to $1$, and of course the output value $y_j = 1$ should occur only if $x_j = o_j = 0$.

With $18$ variables, each of our nine functions $y_j$ will have a truth table of size $2^{18} = 262{,}144$. It turns out that only $4520$ legal inputs $x_1 \dots x_9 o_1 \dots o_9$ are

> \* This setup is based on an exhibit from the early 1950s at the Museum of Science and Industry in Chicago, where the author was first introduced to the magic of switching circuits. The machine in Chicago, designed circa 1940 by W. Keister at Bell Telephone Laboratories, allowed me to go first; yet I soon discovered that there was no way to defeat it. Therefore I decided to move as stupidly as possible, hoping that the designer had not anticipated such bizarre behavior. In fact I allowed the machine to reach a position where it had two winning moves; and it seized *both* of them! Moving twice is of course a flagrant violation of the rules, so I had won a moral victory even though the machine announced that I had lost.

<!-- [Vol. 4A | Book Page 116 | PDF Page 133] -->
<a id="page-116"></a>

> *I commenced an examination of a game called "tit-tat-to" $\dots$*
> *to ascertain what number of combinations were required*
> *for all the possible variety of moves and situations.*
> *I found this to be comparatively insignificant.*
> *$\dots$ A difficulty, however, arose of a novel kind.*
> *When the automaton had to move, it might occur that there were*
> *two different moves, each equally conducive to his winning the game.*
> *$\dots$ Unless, also, some provision were made,*
> *the machine would attempt two contradictory motions.*
> — CHARLES BABBAGE, *Passages from the Life of a Philosopher* (1864)

possible, so those truth tables are $98.3\%$ filled with don't-cares. Still, $4520$ is uncomfortably large if we hope to design and understand a Boolean chain that makes sense intuitively. Section 7.1.4 will discuss alternative ways to represent Boolean functions, by which it is often possible to deal with hundreds of variables even though the associated truth tables are impossibly large.

Most functions of $18$ variables require more than $2^{18}/18$ gates, but let's hope we can do better. Indeed, a plausible strategy for making suitable moves in tic-tac-toe suggests itself immediately, in terms of several conditions that aren't hard to recognize:

$$\begin{aligned}
w_j,\ &\text{an } \mathsf{X} \text{ in cell } j \text{ will win, completing a line of } \mathsf{X}\text{'s}; \\
b_j,\ &\text{an } \mathsf{O} \text{ in cell } j \text{ would lose, completing a line of } \mathsf{O}\text{'s}; \\
f_j,\ &\text{an } \mathsf{X} \text{ in cell } j \text{ will give } \mathsf{X} \text{ two ways to win}; \\
d_j,\ &\text{an } \mathsf{O} \text{ in cell } j \text{ would give } \mathsf{O} \text{ two ways to win}.
\end{aligned}$$

For example, $\mathsf{X}$'s move to the center in (46) was needed to block $\mathsf{O}$, so it was of type $b_5$; fortunately it was also of type $f_5$, forcing a win on the next move.

Let $L = \{\{1, 2, 3\}, \{4, 5, 6\}, \{7, 8, 9\}, \{1, 4, 7\}, \{2, 5, 8\}, \{3, 6, 9\}, \{1, 5, 9\}, \{3, 5, 7\}\}$ be the set of winning lines. Then we have

$$\begin{aligned}
m_j &= \bar{x}_j \land \bar{o}_j; & [\text{moving in cell } j \text{ is legal}] \tag{47} \\
w_j &= m_j \land \bigvee_{\{i, j, k\} \in L} (x_i \land x_k); & [\text{moving in cell } j \text{ wins}] \tag{48} \\
b_j &= m_j \land \bigvee_{\{i, j, k\} \in L} (o_i \land o_k); & [\text{moving in cell } j \text{ blocks}] \tag{49} \\
f_j &= m_j \land S_2\bigl(\{\alpha_{ik} \mid \{i, j, k\} \in L\}\bigr); & [\text{moving in cell } j \text{ forks}] \tag{50} \\
d_j &= m_j \land S_2\bigl(\{\beta_{ik} \mid \{i, j, k\} \in L\}\bigr); & [\text{moving in cell } j \text{ defends}] \tag{51}
\end{aligned}$$

here $\alpha_{ik}$ and $\beta_{ik}$ denote a single $\mathsf{X}$ or $\mathsf{O}$ together with a blank, namely

$$\alpha_{ik} = (x_i \land m_k) \lor (m_i \land x_k), \qquad \beta_{ik} = (o_i \land m_k) \lor (m_i \land o_k). \tag{52}$$

For example, $b_1 = m_1 \land \bigl((o_2 \land o_3) \lor (o_4 \land o_7) \lor (o_5 \land o_9)\bigr)$; $f_2 = m_2 \land S_2(\alpha_{13}, \alpha_{58}) = m_2 \land \alpha_{13} \land \alpha_{58}$; $d_5 = m_5 \land S_2(\beta_{19}, \beta_{28}, \beta_{37}, \beta_{46})$.

With these definitions we might try rank-ordering our moves thus:

$$\{w_1, \dots, w_9\} > \{b_1, \dots, b_9\} > \{f_1, \dots, f_9\} > \{d_1, \dots, d_9\} > \{m_1, \dots, m_9\}. \tag{53}$$

"Win if you can; otherwise block if you can; otherwise fork if you can; otherwise defend if you can; otherwise make a legal move." Furthermore, when choosing

<!-- [Vol. 4A | Book Page 117 | PDF Page 134] -->
<a id="page-117"></a>

between legal moves it seems sensible to use the ordering

$$m_5 > m_1 > m_3 > m_9 > m_7 > m_2 > m_6 > m_8 > m_4, \tag{54}$$

because $5$, the middle cell, occurs in four winning lines, while a corner move to $1$, $3$, $9$, or $7$ occurs in three, and a side cell $2$, $6$, $8$, or $4$ occurs in only two. We might as well adopt this ordering of subscripts within all five groups of moves $\{w_j\}$, $\{b_j\}$, $\{f_j\}$, $\{d_j\}$, and $\{m_j\}$ in (53).

To ensure that at most one move is chosen, we define $w_j'$, $b_j'$, $f_j'$, $d_j'$, $m_j'$ to mean "a prior choice is better." Thus, $w_5' = 0$, $w_1' = w_5$, $w_3' = w_1 \lor w_1'$, $\dots$, $w_4' = w_8 \lor w_8'$, $b_5' = w_4 \lor w_4'$, $b_1' = b_5 \lor b_5'$, $\dots$, $m_4' = m_8 \lor m_8'$. Then we can complete the definition of a tic-tac-toe automaton by letting

$$y_j = (w_j \land \bar{w}_j') \lor (b_j \land \bar{b}_j') \lor (f_j \land \bar{f}_j') \lor (d_j \land \bar{d}_j') \lor (m_j \land \bar{m}_j'), \quad \text{for } 1 \le j \le 9. \tag{55}$$

So we've constructed $9$ gates for the $m$'s, $48$ for the $w$'s, $48$ for the $b$'s, $144$ for the $\alpha$'s and $\beta$'s, $35$ for the $f$'s (with the help of Fig. 9), $35$ for the $d$'s, $43$ for the primed variables, and $80$ for the $y$'s. Furthermore we can use our knowledge of partial 4-variable functions to reduce the six operations in (52) to only four,

$$\alpha_{ik} = (x_i \oplus x_k) \lor \overline{(o_i \oplus o_k)}, \qquad \beta_{ik} = \overline{(x_i \oplus x_k)} \lor (o_i \oplus o_k). \tag{56}$$

This trick saves $48$ gates; so our design has cost $396$ gates altogether.

The strategy for tic-tac-toe in (47)–(56) works fine in most cases, but it also has some glaring glitches. For example, it loses ignominiously in the game

![Losing tic-tac-toe game (57)](../../assets/vol4a/eq_7_1_2_57.png)

$$\tag{57}$$

the second $\mathsf{X}$ move is $d_3$, defending against a fork by $\mathsf{O}$, yet it actually forces $\mathsf{O}$ to fork in the opposite corner! Another failure arises, for example, after position $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \phantom{\mathsf{X}} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \phantom{\mathsf{O}} & | & \mathsf{O} \end{smallmatrix}$, when move $m_5$ leads to the cat's game $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \phantom{\mathsf{O}} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \phantom{\mathsf{X}} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \phantom{\mathsf{O}} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \phantom{\mathsf{X}} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \phantom{\mathsf{O}} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \phantom{\mathsf{X}} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \mathsf{O} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, $\begin{smallmatrix} \mathsf{X} & | & \mathsf{X} & | & \mathsf{O} \\ \hline \mathsf{O} & | & \mathsf{X} & | & \mathsf{X} \\ \hline \mathsf{X} & | & \mathsf{O} & | & \mathsf{O} \end{smallmatrix}$, instead of to the victory for $\mathsf{X}$ that appeared in (46). Exercise 65 patches things up and obtains a fully correct Boolean tic-tac-toe player that needs just $445$ gates.

**\*Functional decomposition.** If the function $f(x_1, \dots, x_n)$ can be written in the form $g\bigl(x_1, \dots, x_k, h(x_{k+1}, \dots, x_n)\bigr)$, it's usually a good idea to evaluate $y = h(x_{k+1}, \dots, x_n)$ first and then to compute $g(x_1, \dots, x_k, y)$. Robert L. Ashenhurst inaugurated the study of such decompositions in 1952 [see *Annals Computation Lab. Harvard University* **29** (1957), 74–116], and observed that there's an easy way to recognize when $f$ has this special property: If we write the truth table for $f$ in a $2^k \times 2^{n-k}$ array as in (36), with rows for each setting of $x_1 \dots x_k$ and columns for each setting of $x_{k+1} \dots x_n$, then the desired subfunctions $g$ and $h$ exist if and only if the columns of this array have at most two different values. For example, the truth table for the function $\langle x_1 x_2 \langle x_3 x_4 x_5 \rangle \rangle$ is

$$\begin{array}{cccccccc}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 0 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1
\end{array}$$

<!-- [Vol. 4A | Book Page 118 | PDF Page 135] -->
<a id="page-118"></a>

when expressed in this two-dimensional form. One type of column corresponds to the case $h(x_{k+1}, \dots, x_n) = 0$; the other corresponds to $h(x_{k+1}, \dots, x_n) = 1$.

In general the variables $X = \{x_1, \dots, x_n\}$ might be partitioned into any two disjoint subsets $Y = \{y_1, \dots, y_k\}$ and $Z = \{z_1, \dots, z_{n-k}\}$, and we might have $f(x) = g(y, h(z))$. We could test for a $(Y, Z)$ decomposition by looking at the columns of the $2^k \times 2^{n-k}$ truth table whose rows correspond to values of $y$. But there are $2^n$ such ways to partition $X$; and all of them are potential winners, except for trivial cases when $|Y| = 0$ or $|Z| \le 1$. How can we avoid examining such a humungous number of possibilities?

A practical way to proceed was discovered by V. Y.-S. Shen, A. C. McKellar, and P. Weiner [*IEEE Transactions* **C-20** (1971), 304–309], whose method usually needs only $O(n^2)$ steps to identify any potentially useful partition $(Y, Z)$ that may exist. The basic idea is simple: Suppose $x_i \in Z$, $x_j \in Z$, and $x_m \in Y$. Define eight binary vectors $\delta_l$ for $l = (l_1 l_2 l_3)_2$, where $\delta_l$ has $(l_1, l_2, l_3)$ respectively in components $(i, j, m)$, and zeros elsewhere. Consider any randomly chosen vector $x = x_1 \dots x_n$, and evaluate $f_l = f(x \oplus \delta_l)$ for $0 \le l \le 7$. Then the four pairs

$$\binom{f_0}{f_1} \qquad \binom{f_2}{f_3} \qquad \binom{f_4}{f_5} \qquad \binom{f_6}{f_7} \tag{58}$$

will appear in a $2 \times 4$ submatrix of the $2^k \times 2^{n-k}$ truth table. So a decomposition is impossible if these pairs are distinct, or if they contain three different values.

Let's call the pairs "good" if they're all equal, or if they have only two different values. Otherwise they're "bad." If $f$ has essentially random behavior, we'll soon find bad pairs if we do this experiment with several different randomly chosen vectors $x$, because only $88$ of the $256$ possibilities for $f_0 f_1 \dots f_7$ correspond to a good set of pairs; the probability of finding good pairs ten times in a row is only $(\frac{88}{256})^{10} \approx .00002$. And when we do discover bad pairs, we can conclude that

$$x_i \in Z \quad \text{and} \quad x_j \in Z \quad \Longrightarrow \quad x_m \in Z, \tag{59}$$

because the alternative $x_m \in Y$ is impossible.

Suppose, for example, that $n = 9$ and that $f$ is the function whose truth table $11001001000011\dots 00101$ consists of the $512$ most significant bits of $\pi$, in binary notation. (This is the "more-or-less random function" that we studied for $n = 4$ in (5) and (6) above.) Bad pairs for this $\pi$ function are quickly found in each of the cases $(i, j, m)$ for which $m \ne i < j \ne m$. Indeed, in the author's experiments, $170$ of those $252$ cases were decided immediately; the average number of random $x$ vectors per case was only $1.52$; and only one case needed as many as eight $x$'s before bad pairs appeared. Thus (59) holds for all relevant $(i, j, m)$, and the function is clearly indecomposable. In fact, exercise 73 points out that we needn't make $252$ tests to establish the indecomposability of this $\pi$ function; only $\binom{n}{2} = 36$ of them would have been sufficient.

Turning to a less random function, let $f(x_1, \dots, x_9) = (\det X) \bmod 2$, where

$$X = \begin{pmatrix} x_1 & x_2 & x_3 \\ x_4 & x_5 & x_6 \\ x_7 & x_8 & x_9 \end{pmatrix}. \tag{60}$$

<!-- [Vol. 4A | Book Page 119 | PDF Page 136] -->
<a id="page-119"></a>

This function does not satisfy condition (59) when $i = 1$, $j = 2$, and $m = 3$, because there are no bad pairs in that case. But it does satisfy (59) for $4 \le m \le 9$ when $\{i, j\} = \{1, 2\}$. We can denote this behavior by the convenient abbreviation '$12 \Rightarrow 456789$'; the full set of implications, for all pairs $\{i, j\}$, is

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 456789 & 18 \Rightarrow 34569 & 27 \Rightarrow 34569 & 37 \Rightarrow 24568 & 48 \Rightarrow 12369 & 67 \Rightarrow 12358 \\
13 \Rightarrow 456789 & 19 \Rightarrow 24568 & 28 \Rightarrow 134679 & 38 \Rightarrow 14567 & 49 \Rightarrow 12358 & 68 \Rightarrow 12347 \\
14 \Rightarrow 235689 & 23 \Rightarrow 456789 & 29 \Rightarrow 14567 & 39 \Rightarrow 124578 & 56 \Rightarrow 123789 & 69 \Rightarrow 124578 \\
15 \Rightarrow 36789 & 24 \Rightarrow 36789 & 34 \Rightarrow 25789 & 45 \Rightarrow 123789 & 57 \Rightarrow 12369 & 78 \Rightarrow 123456 \\
16 \Rightarrow 25789 & 25 \Rightarrow 134679 & 35 \Rightarrow 14789 & 46 \Rightarrow 123789 & 58 \Rightarrow 134679 & 79 \Rightarrow 123456 \\
17 \Rightarrow 235689 & 26 \Rightarrow 14789 & 36 \Rightarrow 124578 & 47 \Rightarrow 235689 & 59 \Rightarrow 12347 & 89 \Rightarrow 123456
\end{array}$$

(see exercise 69). Bad pairs are a little more difficult to find when we probe this function at random: The average number of $x$'s needed in the author's experiments rose to about $3.6$, when bad pairs did exist. And of course there was a need to limit the testing, by choosing a tolerance threshold $t$ and then giving up when $t$ consecutive trials failed to find any bad pairs. Choosing $t = 10$ would have found all but $8$ of the $198$ implications listed above.

Implications like (59) are Horn clauses, and we know from Section 7.1.1 that it's easy to make further deductions from Horn clauses. Indeed, the method of exercise 74 will deduce that the only possible partition with $|Z| > 1$ is the trivial one ($Y = \emptyset$, $Z = \{x_1, \dots, x_9\}$), after looking at fewer than $50$ cases $(i, j, m)$.

Similar results occur when $f(x_1, \dots, x_9) = [\text{per } X > 0]$, where $\text{per}$ denotes the *permanent* function. (In this case $f$ tells us if there is a perfect matching in the bipartite subgraph of $K_{3,3}$ whose edges are specified by the variables $x_1 \dots x_9$.) Now there are just $180$ implications,

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 456789 & 18 \Rightarrow 3459 & 27 \Rightarrow 3459 & 37 \Rightarrow 2468 & 48 \Rightarrow 1269 & 67 \Rightarrow 1358 \\
13 \Rightarrow 456789 & 19 \Rightarrow 2468 & 28 \Rightarrow 134679 & 38 \Rightarrow 1567 & 49 \Rightarrow 1358 & 68 \Rightarrow 2347 \\
14 \Rightarrow 235689 & 23 \Rightarrow 456789 & 29 \Rightarrow 1567 & 39 \Rightarrow 124578 & 56 \Rightarrow 123789 & 69 \Rightarrow 124578 \\
15 \Rightarrow 3678 & 24 \Rightarrow 3678 & 34 \Rightarrow 2579 & 45 \Rightarrow 123789 & 57 \Rightarrow 1269 & 78 \Rightarrow 123456 \\
16 \Rightarrow 2579 & 25 \Rightarrow 134679 & 35 \Rightarrow 1489 & 46 \Rightarrow 123789 & 58 \Rightarrow 134679 & 79 \Rightarrow 123456 \\
17 \Rightarrow 235689 & 26 \Rightarrow 1489 & 36 \Rightarrow 124578 & 47 \Rightarrow 235689 & 59 \Rightarrow 2347 & 89 \Rightarrow 123456,
\end{array}$$

only $122$ of which would have been discovered with $t = 10$ as the cutoff threshold. (The best choice of $t$ is not clear; perhaps it should vary dynamically.) Still, those $122$ Horn clauses were more than enough to establish indecomposability.

What about a decomposable function? With $f = \langle x_2 x_3 x_6 x_9 \langle x_1 x_4 x_5 x_7 x_8 \rangle \rangle$ we get $i \land j \Rightarrow m$ for all $m \notin \{i, j\}$, except when $\{i, j\} \subseteq \{1, 4, 5, 7, 8\}$; in the latter case, $m$ must also belong to $\{1, 4, 5, 7, 8\}$. Although only $185$ of these $212$ implications were discovered with tolerance $t = 10$, the partition $Y = \{x_2, x_3, x_6, x_9\}$, $Z = \{x_1, x_4, x_5, x_7, x_8\}$ emerged quickly as a strong possibility.

Whenever a potential decomposition is supported by the evidence, we need to verify that the corresponding $2^k \times 2^{n-k}$ truth table does indeed have only one or two distinct columns. But we're happy to spend $2^n$ units of time on that verification, because we've greatly simplified the evaluation of $f$.

<!-- [Vol. 4A | Book Page 120 | PDF Page 137] -->
<a id="page-120"></a>

The comparison function $f = \bigl[(x_1 x_2 x_3 x_4)_2 \ge (x_5 x_6 x_7 x_8)_2 + x_9\bigr]$ is another interesting case. Its $184$ potentially deducible implications are

$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
12 \Rightarrow 3456789 & 18 \Rightarrow 2345679 & 27 \Rightarrow 34689 & 37 \Rightarrow 489 & 48 \Rightarrow 9 & 67 \Rightarrow 23489 \\
13 \Rightarrow 2456789 & 19 \Rightarrow 2345678 & 28 \Rightarrow 34679 & 38 \Rightarrow 479 & 49 \Rightarrow 8 & 68 \Rightarrow 23479 \\
14 \Rightarrow 2356789 & 23 \Rightarrow 46789 & 29 \Rightarrow 34678 & 39 \Rightarrow 478 & 56 \Rightarrow 1234789 & 69 \Rightarrow 23478 \\
15 \Rightarrow 2346789 & 24 \Rightarrow 36789 & 34 \Rightarrow 789 & 45 \Rightarrow 1236789 & 57 \Rightarrow 1234689 & 78 \Rightarrow 349 \\
16 \Rightarrow 2345789 & 25 \Rightarrow 1346789 & 35 \Rightarrow 1246789 & 46 \Rightarrow 23789 & 58 \Rightarrow 1234679 & 79 \Rightarrow 348 \\
17 \Rightarrow 2345689 & 26 \Rightarrow 34789 & 36 \Rightarrow 24789 & 47 \Rightarrow 389 & 59 \Rightarrow 1234678 & 89 \Rightarrow 4,
\end{array}$$

and $145$ of them were found when $t = 10$. Three decompositions reveal themselves in this case, having $Z = \{x_4, x_8, x_9\}$, $Z = \{x_3, x_4, x_7, x_8, x_9\}$, and $Z = \{x_2, x_3, x_4, x_6, x_7, x_8, x_9\}$, respectively. Ashenhurst proved that we can reduce $f$ immediately as soon as we find a nontrivial decomposition; the other decompositions will show up later, when we try to reduce the simpler functions $g$ and $h$.

**\*Decomposition of partial functions.** When the function $f$ is only partially specified, a decomposition with partition $(Y, Z)$ hinges on being able to assign values to the don't-cares so that at most two different columns appear in the corresponding $2^k \times 2^{n-k}$ truth table.

Two vectors $u_1 \dots u_m$ and $v_1 \dots v_m$ consisting of $0$s, $1$s, and $*$s are said to be *incompatible* if either $u_j = 0$ and $v_j = 1$ or $u_j = 1$ and $v_j = 0$, for some $j$—equivalently, if the subcubes of the $m$-cube specified by $u$ and $v$ have no points in common. Consider the graph whose vertices are the columns of a truth table with don't-cares, where $u \mathrel{\text{---}} v$ if and only if $u$ and $v$ are incompatible. We can assign values to the $*$s to achieve at most two distinct columns if and only if this graph is *bipartite*. For if $u_1, \dots, u_l$ are mutually compatible, their generalized consensus $u_1 \sqcup \cdots \sqcup u_l$, defined in exercise 7.1.1–32, is compatible with all of them. [See S. L. Hight, *IEEE Trans.* **C-22** (1973), 103–110; E. Boros, V. Gurvich, P. L. Hammer, T. Ibaraki, and A. Kogan, *Discrete Applied Math.* **62** (1995), 51–75.] Since a graph is bipartite if and only if it contains no odd cycles, we can easily test this condition with a depth-first search (see Section 7.4.1).

Consequently the method of Shen, McKellar, and Weiner works also when don't-cares are present: The four pairs in (58) are considered bad if and only if three of them are mutually incompatible. We can operate almost as before, although bad pairs will naturally be harder to find when there are lots of $*$s (see exercise 72). However, Ashenhurst's theorem no longer applies. When several decompositions exist, they all should be explored further, because they might use different settings of the don't-cares, and some might be better than the others.

Although most functions $f(x)$ have no simple decomposition $g(y, h(z))$, we needn't give up hope too quickly, because other forms like $g(y, h_1(z), h_2(z))$ might well lead to an efficient chain. If, for example, $f$ is symmetric in three of its variables $\{z_1, z_2, z_3\}$, we can always write $f(x) = g\bigl(y, S_{1,2}(z_1, z_2, z_3), S_{1,3}(z_1, z_2, z_3)\bigr)$, since $S_{1,2}(z_1, z_2, z_3)$ and $S_{1,3}(z_1, z_2, z_3)$ characterize the value of $z_1 + z_2 + z_3$. (Notice that just four steps will suffice to compute both $S_{1,2}$ and $S_{1,3}$.)

In general, as observed by H. A. Curtis [*JACM* **8** (1961), 484–496], $f(x)$ can be expressed in the form $g\bigl(y, h_1(z), \dots, h_r(z)\bigr)$ if and only if the $2^k \times 2^{n-k}$ truth

<!-- [Vol. 4A | Book Page 121 | PDF Page 138] -->
<a id="page-121"></a>

table corresponding to $Y$ and $Z$ has at most $2^r$ different columns. And when don't-cares are present, the same result holds if and only if the incompatibility graph for $Y$ and $Z$ can be colored with at most $2^r$ colors.

For example, the function $f(x) = (\det X) \bmod 2$ considered above turns out to have eight distinct columns when $Z = \{x_4, x_5, x_6, x_7, x_8, x_9\}$; that's a surprisingly small number, considering that the truth table has $8$ rows and $64$ columns. From this fact we might be led to discover how to expand a determinant by cofactors of the first row,

$$f(x) = x_1 \land h_1(x_4, \dots, x_9) \oplus x_2 \land h_2(x_4, \dots, x_9) \oplus x_3 \land h_3(x_4, \dots, x_9),$$

if we didn't already know such a rule.

When there are $d \le 2^r$ different columns, we can think of $f(x)$ as a function of $y$ and $h(z)$, where $h$ takes each binary vector $z_1 \dots z_{n-k}$ into one of the values $\{0, 1, \dots, d - 1\}$. Thus $(h_1, \dots, h_r)$ is essentially an encoding of the different column types, and we hope to find very simple functions $h_1, \dots, h_r$ that provide such an encoding. Moreover, if $d$ is strictly less than $2^r$, the function $g(y, h_1, \dots, h_r)$ will have many don't-cares that may well decrease its cost.

The distinct columns might also suggest a function $g$ for which the $h$'s have don't-cares. For example, we can use $g(y_1, y_2, h_1, h_2) = \bigl(y_1 \oplus (h_1 \land y_2)\bigr) \land h_2$ when all columns are either $(0, 0, 0, 0)^T$ or $(0, 0, 1, 1)^T$ or $(0, 1, 1, 0)^T$; then the value of $h_1(z)$ is arbitrary when $z$ corresponds to an all-zero column. H. A. Curtis has explained how to exploit this idea when $|Y| = 1$ and $|Z| = n - 1$ [see *IEEE Transactions* **C-25** (1976), 1033–1044].

For a comprehensive discussion of decomposition techniques, see Richard M. Karp, *J. Society for Industrial and Applied Math.* **11** (1963), 291–335.

**Larger values of $n$.** We've been considering only rather tiny examples of Boolean functions. Theorem S tells us that large, random examples are inherently difficult; but practical examples might well be highly nonrandom. So it makes sense to search for simplifications using heuristic methods.

When $n$ grows, the best ways currently known for dealing with Boolean functions generally start with a Boolean chain—not with a huge truth table—and they try to improve that chain via "local changes." The chain can be specified by a set of equations. Then, if an intermediate result is used in comparatively few subsequent steps, we can try to eliminate it, temporarily making those subsequent steps into functions of three variables, and reformulating those functions in order to make a better chain when possible.

For example, suppose the gate $x_i = x_j \circ x_k$ is used only once, in the gate $x_l = x_i \mathbin{\square} x_m$, so that $x_l = (x_j \circ x_k) \mathbin{\square} x_m$. Other gates might already exist, by which we have computed other functions of $x_j$, $x_k$, and $x_m$; and the definitions of $x_j$, $x_k$, and $x_m$ may imply that some of the joint values of $(x_j, x_k, x_m)$ are impossible. Thus we might be able to compute $x_l$ from other gates by doing just one further operation. For example, if $x_i = x_j \land x_k$ and $x_l = x_i \lor x_m$, and if the values $x_j \lor x_m$ and $x_k \lor x_m$ appear elsewhere in the chain, we can set $x_l = (x_j \lor x_m) \land (x_k \lor x_m)$; this eliminates $x_i$ and reduces the cost by $1$. Or if,

<!-- [Vol. 4A | Book Page 122 | PDF Page 139] -->
<a id="page-122"></a>

say, $x_j \land (x_k \oplus x_m)$ appears elsewhere and we know that $x_j x_k x_m \ne 101$, we can set $x_l = x_m \oplus \bigl(x_j \land (x_k \oplus x_m)\bigr)$.

If $x_i$ is used only in $x_l$ and $x_l$ is used only in $x_p$, then gate $x_p$ depends on four variables, and we might be able to reduce the cost by using our total knowledge of four-variable functions, obtaining $x_p$ in a better way while eliminating $x_i$ and $x_l$. Similarly, if $x_i$ appears only in $x_l$ and $x_p$, we can eliminate $x_i$ if we find a better way to evaluate two different functions of four variables, possibly with don't-cares and with other functions of those four variables available for free. Again, we know how to solve such problems, using the footprint method discussed above.

When no local changes are able to decrease the cost, we can also try local changes that preserve or even increase the cost, in order to discover different kinds of chains that might simplify in other ways. We shall discuss such local search methods extensively in Section 7.10.

Excellent surveys of techniques for Boolean optimization, which electrical engineers call the problem of "multilevel logic synthesis," have been published by R. K. Brayton, G. D. Hachtel, and A. L. Sangiovanni-Vincentelli, *Proceedings of the IEEE* **78** (1990), 264–300, and in the book *Synthesis and Optimization of Digital Circuits* by G. De Micheli (McGraw–Hill, 1994).

**Lower bounds.** Theorem S tells us that nearly every Boolean function of $n \ge 12$ variables is hard to evaluate, requiring a chain whose length exceeds $2^n/n$. Yet modern computers, which are built from logic circuits involving electric signals that represent thousands of Boolean variables, happily evaluate zillions of Boolean functions every microsecond. Evidently there are plenty of important functions that can be evaluated quickly, in spite of Theorem S. Indeed, the proof of that theorem was indirect; we simply counted the cases of low cost, so we learned absolutely nothing about any particular examples that might arise in practice. When we want to compute a given function and we can only think of a laborious way to do the job, how can we be sure that there's no tricky shortcut?

The answer to that question is almost scandalous: After decades of concentrated research, computer scientists have been unable to find *any* explicit family of functions $f(x_1, \dots, x_n)$ whose cost is inherently nonlinear, as $n$ increases. The true behavior is $2^n/n$, but no lower bound as strong as $n\log\log\log n$ has yet been proved! Of course we could rig up artificial examples, such as "the lexicographically smallest truth table of length $2^n$ that isn't achievable by any Boolean chain of length $\lfloor 2^n/n \rfloor - 1$"; but such functions are surely not explicit. The truth table of an explicit function $f(x_1, \dots, x_n)$ should be computable in at most, say, $2^{cn}$ units of time for some constant $c$; that is, the time needed to specify all of the function values should be polynomial in the length of the truth table. Under those ground rules, no family of single-output functions is currently known to have a combinational complexity that exceeds $3n + O(1)$ as $n \to \infty$. [See N. Blum, *Theoretical Computer Science* **28** (1984), 337–345.]

The picture is not totally bleak, because several interesting *linear* lower bounds have been proved for functions of practical importance. A basic way to obtain such results was introduced by N. P. Red'kin in 1970: Suppose we have

<!-- [Vol. 4A | Book Page 123 | PDF Page 140] -->
<a id="page-123"></a>

an optimum chain of cost $r$ for $f(x_1, \dots, x_n)$. By setting $x_n \leftarrow 0$ or $x_n \leftarrow 1$, we obtain reduced chains for the functions $g(x_1, \dots, x_{n-1}) = f(x_1, \dots, x_{n-1}, 0)$ and $h(x_1, \dots, x_{n-1}) = f(x_1, \dots, x_{n-1}, 1)$, having cost $r - u$ if $x_n$ was used as an input to $u$ different gates. Moreover, if $x_n$ is used in a "canalizing" gate $x_i = x_n \circ x_k$, where the operator $\circ$ is neither $\oplus$ nor $\equiv$, some setting of $x_n$ will force $x_i$ to be constant, thereby further reducing the chain for $g$ or $h$. Lower bounds on $g$ and/or $h$ therefore lead to a lower bound on $f$. (See exercises 77–81.)

But where are the proofs of nonlinear lower bounds? Almost every problem with a yes-no answer can be formulated as a Boolean function, so there's no shortage of explicit functions that we don't know how to evaluate in linear time, or even in polynomial time. For example, any directed graph $G$ with vertices $\{v_1, \dots, v_m\}$ can be represented by its adjacency matrix $X$, where $x_{ij} = [v_i \to v_j]$; then

$$f(x_{12}, \dots, x_{1m}, \dots, x_{m1}, \dots, x_{m(m-1)}) = \bigl[G \text{ has a Hamiltonian path}\bigr] \tag{61}$$

is a Boolean function of $n = m(m - 1)$ variables. We would dearly love to be able to evaluate this function in, say, $n^4$ steps. We do know how to compute the truth table for $f$ in $O(m!\,2^n) = 2^{n + O(\sqrt{n}\log n)}$ steps, since only $m!$ potential Hamiltonian paths exist; thus $f$ is indeed "explicit." But nobody knows how to evaluate $f$ in polynomial time, or how to prove that there isn't a $4n$-step chain.

For all we know, short Boolean chains for $f$ might exist, for each $n$. After all, Figs. 9 and 10 reveal the existence of fiendishly clever chains even in the cases of $4$ and $5$ variables. Efficient chains for all of the larger problems that we ever will need to solve might well be "out there"—yet totally beyond our grasp, because we don't have time to find them. Even if an omniscient being revealed the simple chains to us, we might find them incomprehensible, because the shortest proof of their correctness might be longer than the number of cells in our brains.

Theorem S rules out such a scenario for most Boolean functions. But fewer than $2^{100}$ Boolean functions will ever be of practical importance in the entire history of the world, and Theorem S tells us zilch about them.

In 1974, Larry Stockmeyer and Albert Meyer were, however, able to construct a Boolean function $f$ whose complexity is provably huge. Their $f$ isn't "explicit," in the precise sense described above, but it isn't artificial either; it arises naturally in mathematical logic. Consider symbolic statements such as

$$\begin{align}
&\mathtt{048+1015\ne 1063;} \tag{62} \\
&\mathtt{\forall m\exists n(m<n+1);} \tag{63} \\
&\mathtt{\forall n\exists m(m+1<n);} \tag{64} \\
&\mathtt{\forall a\forall b(b\ge a+2\Rightarrow \exists ab(a<ab\land ab<b));} \tag{65} \\
&\mathtt{\forall A\forall B(A\equiv B\Leftrightarrow \neg\exists n(n\in A\land n\notin B\lor n\in B\land n\notin A));} \tag{66} \\
&\mathtt{\forall A(\exists n(n\in A)\Rightarrow \exists m(m\in A\land \forall n(n\in A\Rightarrow m\le n)));} \tag{67} \\
&\mathtt{\forall A(\exists n(n\in A)\Rightarrow \exists m(m\in A\land \forall n(n\in A\Rightarrow m\ge n)));} \tag{68} \\
&\mathtt{\exists P\forall a((a\in P\Leftrightarrow a+3\notin P)\Leftrightarrow a<1000);} \tag{69} \\
&\mathtt{\forall A\forall B(\forall C\forall c(C\equiv A\land c=1\lor C\equiv B\land c=0\Rightarrow (\forall n(n\in C\Leftrightarrow n+1\in C)\Leftrightarrow c=1))\Rightarrow \neg A\equiv B).} \tag{70}
\end{align}$$

<!-- [Vol. 4A | Book Page 124 | PDF Page 141] -->
<a id="page-124"></a>

Stockmeyer and Meyer defined a language $L$ by using the 63-character alphabet

$$\mathtt{\forall\exists\neg()\equiv\in\notin+\land\lor\Rightarrow\Leftrightarrow<\le=\ne\ge>abcdefghijklmnopqABCDEFGHIJKLMNOPQ0123456789}$$

and giving conventional meanings to these symbols. Strings of lowercase letters within the sentences of $L$, like '$\mathtt{ab}$' in (65), represent numeric variables, restricted to nonnegative integers; strings of uppercase letters represent set variables, restricted to finite sets of such numbers. For example, (66) means, "For all finite sets $A$ and $B$, we have $A = B$ if and only if there doesn't exist a number $n$ that is in $A$ but not in $B$, or in $B$ but not in $A$." Some of these statements are true; others are false. (See exercise 82.)

All of the strings (62)–(70) belong to $L$, but the language is actually quite restricted: The only arithmetic operation allowed on a number is to add a constant; we can write '$\mathtt{a+13}$' but not '$\mathtt{a+b}$'. The only relation allowed between a number and a set is elementhood ($\mathtt{\in}$ or $\mathtt{\notin}$). The only relation allowed between sets is equality ($\mathtt{\equiv}$). Furthermore all variables must be quantified by $\mathtt{\exists}$ or $\mathtt{\forall}$.\*

Every sentence of $L$ that has length $k \le n$ can be represented by a binary vector of length $6n$, with zeros in the last $6(n - k)$ bits. Let $f(x)$ be a Boolean function of $6n$ variables such that $f(x) = 1$ whenever $x$ represents a true sentence of $L$, and $f(x) = 0$ whenever $x$ represents a sentence that is false; the value of $f(x)$ is unspecified when $x$ doesn't represent a meaningful sentence. The truth table for such a function $f$ can be constructed in a finite number of steps, according to theorems of Buchi and Elgot [*Zeitschrift für math. Logik und Grundlagen der Math.* **6** (1960), 66–92; *Transactions of the Amer. Math. Soc.* **98** (1961), 21–51]. But "finite" does not mean "feasible": Stockmeyer and Meyer proved that

$$C(f) > 2^{r-5} \qquad \text{whenever } n \ge 460 + .302r + 5.08\ln r \text{ and } r > 36. \tag{71}$$

In particular, we have $C(f) > 2^{426} > 10^{128}$ when $n = 621$. *A Boolean chain with that many gates could never be built*, since $10^{128}$ is a generous upper bound on the number of protons in the universe. So this is a fairly small, finite problem that will never be solved.

Details of Stockmeyer and Meyer's proof appear in *JACM* **49** (2002), 753–784. The basic idea is that the language $L$, though limited, is rich enough to describe truth tables and the complexity of Boolean chains, using fairly short sentences; hence $f$ has to deal with inputs that essentially refer to themselves.

**\*For further reading.** Thousands of significant papers have been written about networks of Boolean gates, because such networks underlie so many aspects of theory and practice. We have focused in this section chiefly on topics that are relevant to computer programming for sequential machines. But other topics have also been extensively investigated, of primary relevance to parallel computation, such as the study of small-depth circuits in which gates can have any number of inputs ("unlimited fan-in"). Ingo Wegener's book *The Complexity of*

> \* Technically speaking, the sentences of $L$ belong to "weak second-order monadic logic with one successor." Weak second-order logic allows quantification over finite sets; monadic logic with $k$ successors is the theory of unlabeled $k$-ary trees.

<!-- [Vol. 4A | Book Page 125 | PDF Page 142] -->
<a id="page-125"></a>

*Boolean Functions* (Teubner and Wiley, 1987) provides a good introduction to the entire subject.

We have mostly considered Boolean chains in which all binary operators have equal importance. For our purposes, gates such as $\oplus$ or $\overline{\subset}$ are neither more nor less desirable than gates such as $\land$ or $\lor$. But it's natural to wonder if we can get by with only the monotone operators $\land$ and $\lor$ when we are computing a monotone function. Alexander Razborov has developed striking proof techniques to show that, in fact, monotone operators by themselves have inherently limited capabilities. He proved, for example, that all $\text{AND}$-$\text{OR}$ chains to determine whether the permanent of an $n \times n$ matrix of $0$s and $1$s is zero or nonzero must have cost $n^{\Omega(\log n)}$. [See *Doklady Akademii Nauk SSSR* **281** (1985), 798–801; *Matematicheskie Zametki* **37** (1985), 887–900.] By contrast, we will see in Section 7.5.1 that this problem, equivalent to "bipartite matching," is solvable in only $O(n^{2.5})$ steps. Furthermore, the efficient methods in that section can be implemented as Boolean chains of only slightly larger cost, when we allow negation or other Boolean operations in addition to $\land$ and $\lor$. (Vaughan Pratt has called this "the power of negative thinking.") An introduction to Razborov's methods appears in exercises 85 and 86.

### EXERCISES

**1.** $[24]$ The "random" function in formula (6) corresponds to a Boolean chain of cost $4$ and depth $4$. Find a formula of depth $3$ that has the same cost.

**2.** $[21]$ Show how to compute (a) $w \oplus \langle xyz \rangle$ and (b) $w \land \langle xyz \rangle$ with formulas that have depth $3$ and cost $5$.

**3.** $[M23]$ (B. I. Finikov, 1957.) If the Boolean function $f(x_1, \dots, x_n)$ is true at exactly $k$ points, prove that $L(f) < 2n + (k - 2)2^{k-1}$. *Hint:* Think of $k = 3$ and $n = 10^6$.

**4.** $[M26]$ (P. M. Spira, 1971.) Prove that the minimum depth and formula length of a Boolean function satisfy $\lg L(f) < D(f) \le \alpha\lg L(f) + 1$, where $\alpha = 2/\lg(\frac{3}{2}) \approx 3.419$. *Hint:* Every binary tree with $r \ge 3$ internal nodes contains a subtree with $s$ internal nodes, where $\frac{1}{3}r \le s < \frac{2}{3}r$.

**5.** ▶ $[21]$ The Fibonacci threshold function $F_n(x_1, \dots, x_n) = \langle x_1^{F_1} x_2^{F_2} \dots x_{n-1}^{F_{n-1}} x_n^{F_{n-2}} \rangle$ was analyzed in exercise 7.1.1–101, when $n \ge 3$. Is there an efficient way to evaluate it?

**6.** $[20]$ True or false: A Boolean function $f(x_1, \dots, x_n)$ is normal if and only if it satisfies the general distributive law $f(x_1, \dots, x_n) \land y = f(x_1 \land y, \dots, x_n \land y)$.

**7.** $[20]$ Convert the Boolean chain '$x_5 = x_1 \mathbin{\overline{\lor}} x_4$, $x_6 = \bar{x}_2 \lor x_5$, $x_7 = \bar{x}_1 \land \bar{x}_3$, $x_8 = x_6 \equiv x_7$' to an equivalent chain $(\hat{x}_5, \hat{x}_6, \hat{x}_7, \hat{x}_8)$ in which every step is normal.

**8.** ▶ $[20]$ Explain why (11) is the truth table of variable $x_k$.

**9.** $[20]$ Algorithm L determines the lengths of shortest formulas for all functions $f$, but it gives no further information. Extend the algorithm so that it also provides actual minimum-length formulas like (6).

**10.** ▶ $[20]$ Modify Algorithm L so that it computes $D(f)$ instead of $L(f)$.

**11.** ▶ $[22]$ Modify Algorithm L so that, instead of lengths $L(f)$, it computes upper bounds $U(f)$ and footprints $\phi(f)$ as described in the text.

**12.** $[15]$ What Boolean chain is equivalent to the minimum-memory scheme (13)?

<!-- [Vol. 4A | Book Page 126 | PDF Page 143] -->
<a id="page-126"></a>

**13.** $[16]$ What are the truth tables of $f_1$, $f_2$, $f_3$, $f_4$, and $f_5$ in example (13)?

**14.** $[22]$ What's a convenient way to compute the $5n(n - 1)$ truth tables of (17), given the truth table of $g$? (Use bitwise operations as in (15) and (16).)

**15.** $[28]$ Find short-as-possible ways to evaluate the following functions using minimum memory: (a) $S_2(x_1, x_2, x_3, x_4)$; (b) $S_1(x_1, x_2, x_3, x_4)$; (c) the function in (18).

**16.** $[HM33]$ Prove that fewer than $2^{118}$ of the $2^{128}$ Boolean functions $f(x_1, \dots, x_7)$ are computable in minimum memory.

**17.** ▶ $[25]$ (M. S. Paterson, 1977.) Although Boolean functions $f(x_1, \dots, x_n)$ cannot always be evaluated in $n$ registers, prove that $n + 1$ registers are always sufficient. In other words, show that there is always a sequence of operations like (13) to compute $f(x_1, \dots, x_n)$ if we allow $0 \le j(i), k(i) \le n$.

**18.** ▶ $[35]$ Investigate optimum minimum-memory computations for $f(x_1, x_2, x_3, x_4, x_5)$: How many classes of five-variable functions have $C_m(f) = r$, for $r = 0, 1, 2, \dots$?

**19.** $[M22]$ If a Boolean chain uses $n$ variables and has length $r < n + 2$, prove that it must be either a "top-down" or a "bottom-up" construction.

**20.** ▶ $[40]$ (R. Schroeppel, 2004.) A Boolean chain is *canalizing* if it does not use the operators $\oplus$ or $\equiv$. Find the optimum cost, length, and depth of all 4-variable functions under this constraint. Does the footprint heuristic still give optimum results?

**21.** $[46]$ For how many four-variable functions did the Harvard researchers discover an optimum vacuum-tube circuit in 1951?

**22.** $[21]$ Explain the chain for $S_3$ in Fig. 10, by noting that it incorporates the chain for $S_{2,3}$ in Fig. 9. Find a similar chain for $S_2(x_1, x_2, x_3, x_4, x_5)$.

**23.** ▶ $[23]$ Figure 10 illustrates only $16$ of the $64$ symmetric functions on five elements. Explain how to write down optimum chains for the others.

**24.** $[47]$ Does every symmetric function $f$ have $C_m(f) = C(f)$?

**25.** ▶ $[17]$ Suppose we want a Boolean chain that includes *all* functions of $n$ variables: Let $f_k(x_1, \dots, x_n)$ be the function whose truth table is the binary representation of $k$, for $0 \le k < m = 2^{2^n}$. What is $C(f_0 f_1 \dots f_{m-1})$?

**26.** $[25]$ True or false: If $f(x_0, \dots, x_n) = \bigl(x_0 \land g(x_1, \dots, x_n)\bigr) \oplus h(x_1, \dots, x_n)$, where $g$ and $h$ are nontrivial Boolean functions whose joint cost is $C(gh)$, then $C(f) = 2 + C(gh)$.

**27.** ▶ $[23]$ Can a full adder (22) be implemented in five steps using only minimum memory (that is, completely inside three one-bit registers)?

**28.** $[26]$ Prove that $C(u' v') = C(u'' v'') = 5$ for the two-output functions defined by

$$(u' v')_2 = \bigl(x + y - (uv)_2\bigr) \bmod 4, \qquad (u'' v'')_2 = \bigl(-x - y - (uv)_2\bigr) \bmod 4.$$

Use these functions to evaluate $[(x_1 + \cdots + x_n) \bmod 4 = 0]$ in fewer than $2.5n$ steps.

**29.** $[M28]$ Prove that the text's circuit for sideways addition (27) has depth $O(\log n)$.

**30.** $[M25]$ Solve the binary recurrence (28) for the cost $s(n)$ of sideways addition.

**31.** $[21]$ If $f(x_1, \dots, x_n)$ is symmetric, prove that $C(f) \le 5n + O(n/\log n)$.

**32.** $[HM16]$ Why does the solution to (30) satisfy $t(n) = 2^n + O(2^{n/2})$?

**33.** $[HM22]$ True or false: If $1 \le N \le 2^n$, the first $N$ minterms of $\{x_1, \dots, x_n\}$ can all be evaluated in $N + O(\sqrt{N}\,)$ steps, as $n \to \infty$ and $N \to \infty$.

<!-- [Vol. 4A | Book Page 127 | PDF Page 144] -->
<a id="page-127"></a>

**34.** ▶ $[22]$ A *priority encoder* has $n = 2^m - 1$ inputs $x_1 \dots x_n$ and $m$ outputs $y_1 \dots y_m$, where $(y_1 \dots y_m)_2 = k$ if and only if $k = \max\{j \mid j = 0 \text{ or } x_j = 1\}$. Design a priority encoder that has cost $O(n)$ and depth $O(m)$.

**35.** $[23]$ If $n > 1$, show that the conjunctions $x_1 \land \cdots \land x_{k-1} \land x_{k+1} \land \cdots \land x_n$ for $1 \le k \le n$ can all be computed from $(x_1, \dots, x_n)$ with total cost $\le 3n - 6$.

**36.** ▶ $[M28]$ (R. E. Ladner and M. J. Fischer, 1980.) Let $y_k$ be the "prefix" $x_1 \land \cdots \land x_k$ for $1 \le k \le n$. Clearly $C(y_1 \dots y_n) = n - 1$ and $D(y_1 \dots y_n) = \lceil \lg n \rceil$; but we can't simultaneously minimize both cost and depth. Find a chain of optimum depth $\lceil \lg n \rceil$ that has cost $< 4n$.

**37.** $[M28]$ (Marc Snir, 1986.) Given $n \ge m \ge 1$, consider the following algorithm:

- **S1.** [Upward loop.] For $t \leftarrow 1, 2, \dots, \lceil \lg m \rceil$, set $x_{\min(m, 2^t k)} \leftarrow x_{2^t(k - 1/2)} \land x_{\min(m, 2^t k)}$ for $k \ge 1$ and $2^t(k - 1/2) < m$.
- **S2.** [Downward loop.] For $t \leftarrow \lceil \lg m \rceil - 1, \lceil \lg m \rceil - 2, \dots, 1$, set $x_{2^t(k + 1/2)} \leftarrow x_{2^t k} \land x_{2^t(k + 1/2)}$ for $k \ge 1$ and $2^t(k + 1/2) < m$.
- **S3.** [Extension.] For $k \leftarrow m + 1, m + 2, \dots, n$, set $x_k \leftarrow x_{k-1} \land x_k$. $\blacksquare$

- a) Prove that this algorithm solves the prefix problem of exercise 36: It transforms $(x_1, x_2, \dots, x_n)$ into $(x_1, x_1 \land x_2, \dots, x_1 \land x_2 \land \cdots \land x_n)$.
- b) Let $c(m, n)$ and $d(m, n)$ be the cost and depth of the corresponding Boolean chain. Prove for fixed $m$ that, if $n$ is sufficiently large, $c(m, n) + d(m, n) = 2n - 2$.
- c) Given $n > 1$, what is $d(n) = \min_{1 \le m \le n} d(m, n)$? Show that $d(n) < 2\lg n$.
- d) Prove that there's a Boolean chain of cost $2n - 2 - d$ and depth $d$ for the prefix problem whenever $d(n) \le d < n$. (This cost is optimum, by exercise 81.)

**38.** $[25]$ In Section 5.3.4 we studied *sorting networks*, by which $\hat{S}(n)$ comparator modules are able to sort $n$ numbers $(x_1, x_2, \dots, x_n)$ into ascending order. If the inputs $x_j$ are $0$s and $1$s, each comparator module is equivalent to two gates $(x \land y, x \lor y)$; so a sorting network corresponds to a certain kind of Boolean chain, which evaluates $n$ particular functions of $(x_1, x_2, \dots, x_n)$.

- a) What are the $n$ functions $f_1 f_2 \dots f_n$ that a sorting network computes?
- b) Show that those functions $\{f_1, f_2, \dots, f_n\}$ can be computed in $O(n)$ steps with a chain of depth $O(\log n)$. (Hence sorting networks aren't asymptotically optimal, Booleanwise.)

**39.** ▶ $[M21]$ (M. S. Paterson and P. Klein, 1980.) Implement the $2^m$-way multiplexer $M_m(x_1, \dots, x_m; y_0, y_1, \dots, y_{2^m-1})$ of (31) with an efficient chain that simultaneously establishes the upper bounds $C(M_m) \le 2n + O(\sqrt{n}\,)$ and $D(M_m) \le m + O(\log m)$.

**40.** $[25]$ If $n \ge k \ge 1$, let $f_{nk}(x_1, \dots, x_n)$ be the "$k$ in a row" function,

$$(x_1 \land \cdots \land x_k) \lor (x_2 \land \cdots \land x_{k+1}) \lor \cdots \lor (x_{n+1-k} \land \cdots \land x_n).$$

Show that the cost $C(f_{nk})$ of this function is less than $4n - 3k$.

**41.** $[M23]$ (*Conditional-sum adders.*) One way to accomplish binary addition (25) with depth $O(\log n)$ is based on the multiplexer trick of exercise 4: If $(xx')_2 + (yy')_2 = (zz')_2$, where $|x'| = |y'| = |z'|$, we have either $(x)_2 + (y)_2 = (z)_2$ and $(x')_2 + (y')_2 = (z')_2$, or $(x)_2 + (y)_2 + 1 = (z)_2$ and $(x')_2 + (y')_2 = (1z')_2$. To save time, we can compute *both* $(x)_2 + (y)_2$ and $(x)_2 + (y)_2 + 1$ simultaneously as we compute $(x')_2 + (y')_2$. Afterwards, when we know whether or not the less significant part $(x')_2 + (y')_2$ produces a carry, we can use multiplexers to select the correct bits for the most significant part.

<!-- [Vol. 4A | Book Page 128 | PDF Page 145] -->
<a id="page-128"></a>

If this method is used recursively to build $2n$-bit adders from $n$-bit adders, how many gates are needed when $n = 2^m$? What is the corresponding depth?

**42.** $[25]$ In the binary addition (25), let $u_k = x_k \land y_k$ and $v_k = x_k \oplus y_k$ for $0 \le k < n$.

- a) Show that $z_k = v_k \oplus c_k$, where the carry bits $c_k$ satisfy

$$c_k = u_{k-1} \lor \bigl(v_{k-1} \land (u_{k-2} \lor (v_{k-2} \land (\dots (v_1 \land u_0) \dots)))\bigr).$$

- b) Let $U_k^k = 0$, $V_k^k = 1$, and $U_j^{k+1} = u_k \lor (v_k \land U_j^k)$, $V_j^{k+1} = v_k \land V_j^k$, for $k \ge j$. Prove that $c_k = U_0^k$, and that $U_i^k = U_j^k \lor (V_j^k \land U_i^j)$, $V_i^k = V_j^k \land V_i^j$ for $i \le j \le k$.
- c) Let $h(m) = 2^{m(m-1)/2}$. Show that when $n = h(m)$, the carries $c_1, \dots, c_n$ can all be evaluated with depth $(m + 1)m/2 \approx \lg n + \sqrt{2\lg n}$ and with total cost $O(2^m n)$.

**43.** ▶ $[28]$ A *finite-state transducer* is an abstract machine with a finite input alphabet $A$, a finite output alphabet $B$, and a finite set of internal states $Q$. One of those states, $q_0$, is called the "initial state." Given a string $\alpha = a_1 \dots a_n$, where each $a_j \in A$, the machine computes a string $\beta = b_1 \dots b_n$, where each $b_j \in B$, as follows:

- **T1.** [Initialize.] Set $j \leftarrow 1$ and $q \leftarrow q_0$.
- **T2.** [Done?] Terminate the algorithm if $j > n$.
- **T3.** [Output $b_j$.] Set $b_j \leftarrow c(q, a_j)$.
- **T4.** [Advance $j$.] Set $q \leftarrow d(q, a_j)$, $j \leftarrow j + 1$, and return to step T2. $\blacksquare$

The machine has built-in instructions that specify $c(q, a) \in B$ and $d(q, a) \in Q$ for every state $q \in Q$ and every character $a \in A$. The purpose of this exercise is to show that, if the alphabets $A$ and $B$ of any finite state transducer are encoded in binary, the string $\beta$ can be computed from $\alpha$ by a Boolean chain of size $O(n)$ and depth $O(\log n)$.

- a) Consider the problem of changing a binary vector $a_1 \dots a_n$ to $b_1 \dots b_n$ by setting

$$b_j \leftarrow a_j \oplus \bigl[a_j = a_{j-1} = \cdots = a_{j-k} = 1 \text{ and } a_{j-k-1} = 0,\text{ where } k \ge 1 \text{ is odd}\bigr],$$

assuming that $a_0 = 0$. For example, $\alpha = 1100100100011111101101010 \mapsto \beta = 1000100100010101001001010$. Prove that this transformation can be carried out by a finite state transducer with $|A| = |B| = |Q| = 2$.
- b) Suppose a finite state transducer with $|Q| = 2$ is in state $q_j$ after reading $a_1 \dots a_{j-1}$. Explain how to compute the sequence $q_1 \dots q_n$ with a Boolean chain of cost $O(n)$ and depth $O(\log n)$, using the construction of Ladner and Fischer in exercise 36. (From this sequence $q_1 \dots q_n$ it is easy to compute $b_1 \dots b_n$, since $b_j = c(q_j, a_j)$.)
- c) Apply the method of (b) to the problem in (a).

**44.** ▶ $[26]$ (R. E. Ladner and M. J. Fischer, 1980.) Show that the problem of binary addition (25) can be viewed as a finite state transduction. Describe the Boolean chain that results from the construction of exercise 43 when $n = 2^m$, and compare it to the conditional-sum adder of exercise 41.

**45.** $[HM20]$ Why doesn't the proof of Theorem S simply argue that the number of ways to choose $j(i)$ and $k(i)$ so that $1 \le j(i), k(i) < i$ is $n^2(n + 1)^2 \dots (n + r - 1)^2$?

**46.** ▶ $[HM21]$ Let $\alpha(n) = c(n, \lfloor 2^n/n \rfloor)/2^{2^n}$ be the fraction of $n$-variable Boolean functions $f(x_1, \dots, x_n)$ for which $C(f) \le 2^n/n$. Prove that $\alpha(n) \to 0$ rapidly as $n \to \infty$.

**47.** $[M23]$ Extend Theorem S to functions with $n$ inputs and $m$ outputs.

**48.** $[HM23]$ Find the smallest integer $r = r(n)$ such that $(r - 1)!\,2^{2^n} \le 2^{2r+1}(n + r - 1)^{2r}$, (a) exactly when $1 \le n \le 16$; (b) asymptotically when $n \to \infty$.

<!-- [Vol. 4A | Book Page 129 | PDF Page 146] -->
<a id="page-129"></a>

**49.** $[HM25]$ Prove that, as $n \to \infty$, almost all Boolean functions $f(x_1, \dots, x_n)$ have minimum formula length $L(f) > 2^n/\lg n - 2^{n+2}/(\lg n)^2$.

**50.** $[24]$ What are the prime implicants and prime clauses of the prime-number function (35)? Express that function in (a) DNF (b) CNF of minimum length.

**51.** $[20]$ What representation of the prime-number detector replaces (37), if rows of the truth table are based on $x_5 x_6$ instead of $x_1 x_2$?

**52.** $[23]$ What choices of $k$ and $l$ minimize the upper bound (38) when $5 \le n \le 16$?

**53.** $[HM22]$ Estimate (38) when $k = \lfloor 2\lg n \rfloor$ and $l = \lceil 2^k/(n - 3\lg n) \rceil$ and $n \to \infty$.

**54.** $[29]$ Find a short Boolean chain to evaluate all six of the functions $f_j(x) = [x_1 x_2 x_3 x_4 \in A_j]$, where $A_1 = \{0010, 0101, 1011\}$, $A_2 = \{0001, 1111\}$, $A_3 = \{0011, 0111, 1101\}$, $A_4 = \{1001, 1111\}$, $A_5 = \{1101\}$, $A_6 = \{0101, 1011\}$. (These six functions appear in the prime-number detector (37).) Compare your chain to the minterm-first evaluation scheme of Lupanov's general method.

**55.** $[34]$ Show that the cost of the 6-bit prime-detecting function is at most $14$.

**56.** ▶ $[16]$ Explain why all functions with $14$ or more don't-cares in Table 3 have cost $0$.

**57.** $[19]$ What seven-segment "digits" are displayed when $(x_1 x_2 x_3 x_4)_2 > 9$ in (45)?

**58.** ▶ $[30]$ A $4 \times 4$-bit *S-box* is a permutation of the 4-bit vectors $\{0000, 0001, \dots, 1111\}$; such permutations are used as components of well-known cryptographic systems such as the Russian standard GOST 28147 (1989). Every $4 \times 4$-bit S-box corresponds to a sequence of four functions $f_1(x_1, x_2, x_3, x_4)$, $\dots$, $f_4(x_1, x_2, x_3, x_4)$, which transform $x_1 x_2 x_3 x_4 \mapsto f_1 f_2 f_3 f_4$.

Find all $4 \times 4$-bit S-boxes for which $C(f_1) = C(f_2) = C(f_3) = C(f_4) = 7$.

**59.** $[29]$ One of the S-boxes satisfying the conditions of exercise 58 takes $(0, \dots, \text{f}) \mapsto (0, 6, 5, \text{b}, 3, 9, \text{f}, \text{e}, \text{c}, 4, 7, 8, \text{d}, 2, \text{a}, 1)$; in other words, the truth tables of $(f_1, f_2, f_3, f_4)$ are respectively $(\text{179a}, \text{63e8}, \text{5b26}, \text{3e29})$. Find a Boolean chain that evaluates these four "maximally difficult" functions in fewer than $20$ steps.

**60.** $[23]$ (Frank Ruskey.) Suppose $z = (x + y) \bmod 3$, where $x = (x_1 x_2)_2$, $y = (y_1 y_2)_2$, $z = (z_1 z_2)_2$, and each two-bit value is required to be either $00$, $01$, or $10$. Compute $z_1$ and $z_2$ from $x_1$, $x_2$, $y_1$, and $y_2$ in six Boolean steps.

**61.** $[34]$ Continuing exercise 60, find a good way to compute $z = (x + y) \bmod 5$, using the three-bit values $000$, $001$, $010$, $011$, $100$.

**62.** $[HM23]$ Consider a random Boolean partial function of $n$ variables that has $2^n c$ "cares" and $2^n d$ "don't-cares," where $c + d = 1$. Prove that the cost of almost all such partial functions exceeds $2^n c/n$.

**63.** $[HM35]$ (L. A. Sholomov, 1969.) Continuing exercise 62, prove that all such functions have cost $\le 2^n c/n(1 + O(n^{-1}\log n))$. *Hint:* There is a set of $2^m(1 + k)$ vectors $x_1 \dots x_k$ that intersects every $(k - m)$-dimensional subcube of the $k$-cube.

**64.** $[25]$ (*Magic Fifteen.*) Two players alternately select digits from $1$ to $9$, using no digit twice; the winner, if any, is the first to get three digits that sum to $15$. What's a good strategy for playing this game?

**65.** ▶ $[35]$ Modify the tic-tac-toe strategy of (47)–(56) so that it always plays correctly.

**66.** $[20]$ Criticize the moves chosen in exercise 65. Are they always optimum?

<!-- [Vol. 4A | Book Page 130 | PDF Page 147] -->
<a id="page-130"></a>

**67.** ▶ $[40]$ Instead of simply finding one correct move for each position in tic-tac-toe, we might prefer to find them all. In other words, given $x_1 \dots x_9 o_1 \dots o_9$, we could try to compute nine outputs $g_1 \dots g_9$, where $g_j = 1$ if and only if a move into cell $j$ is legal and minimizes $\mathsf{X}$'s worst-case outcome. For example, exclamation marks indicate all of the right moves for $\mathsf{X}$ in the following typical positions:

![Typical tic-tac-toe positions with all optimal moves marked](../../assets/vol4a/fig_7_1_2_ex67.png)

A machine that chooses randomly among these possibilities is more fun to play against than a machine that has only one fixed strategy.

One attractive way to solve the all-good-moves problem is to use the fact that tic-tac-toe has eight symmetries. Imagine a chip that has $18$ inputs $x_1 \dots x_9 o_1 \dots o_9$ and three outputs $(c, s, m)$, for "corner," "side," and "middle," with the property that the desired functions $g_j$ can be computed by hooking together eight of the chips appropriately:

$$\begin{aligned}
g_1 &= c(x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 o_1 o_2 o_3 o_4 o_5 o_6 o_7 o_8 o_9) \\
&\qquad\qquad \lor c(x_1 x_4 x_7 x_2 x_5 x_8 x_3 x_6 x_9 o_1 o_4 o_7 o_2 o_5 o_8 o_3 o_6 o_9), \\
g_2 &= s(x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 o_1 o_2 o_3 o_4 o_5 o_6 o_7 o_8 o_9) \\
&\qquad\qquad \lor s(x_3 x_2 x_1 x_6 x_5 x_4 x_9 x_8 x_7 o_3 o_2 o_1 o_6 o_5 o_4 o_9 o_8 o_7), \\
g_3 &= c(x_3 x_2 x_1 x_6 x_5 x_4 x_9 x_8 x_7 o_3 o_2 o_1 o_6 o_5 o_4 o_9 o_8 o_7) \\
&\qquad\qquad \lor c(x_3 x_6 x_9 x_2 x_5 x_8 x_1 x_4 x_7 o_3 o_6 o_9 o_2 o_5 o_8 o_1 o_4 o_7), \\
g_4 &= s(x_1 x_4 x_7 x_2 x_5 x_8 x_3 x_6 x_9 o_1 o_4 o_7 o_2 o_5 o_8 o_3 o_6 o_9) \\
&\qquad\qquad \lor s(x_7 x_4 x_1 x_8 x_5 x_2 x_9 x_6 x_3 o_7 o_4 o_1 o_8 o_5 o_2 o_9 o_6 o_3), \qquad \dots \\
g_9 &= c(x_9 x_8 x_7 x_6 x_5 x_4 x_3 x_2 x_1 o_9 o_8 o_7 o_6 o_5 o_4 o_3 o_2 o_1) \\
&\qquad\qquad \lor c(x_9 x_6 x_3 x_8 x_5 x_2 x_7 x_4 x_1 o_9 o_6 o_3 o_8 o_5 o_2 o_7 o_4 o_1),
\end{aligned}$$

and $g_5$ is the $\text{OR}$ of the $m$ outputs from all eight chips.

Design the logic for such a chip, using fewer than $2000$ gates.

**68.** $[M25]$ Consider the $n$-bit $\pi$ function $\pi_n(x_1 \dots x_n)$, whose value is the $(x_1 \dots x_n)_2$th bit to the right of the most significant bit in the binary representation of $\pi$. Does the method of exercise 4.3.1–39, which describes an efficient way to compute arbitrary bits of $\pi$, prove that $C(\pi_n) < 2^n/n$ for sufficiently large $n$?

**69.** $[M24]$ Let the multilinear representation of $f$ be

$$\alpha_{000} \oplus \alpha_{001} x_m \oplus \alpha_{010} x_j \oplus \alpha_{011} x_j x_m \oplus \alpha_{100} x_i \oplus \alpha_{101} x_i x_m \oplus \alpha_{110} x_i x_j \oplus \alpha_{111} x_i x_j x_m,$$

where each coefficient $\alpha_l$ is a function of the variables $\{x_1, \dots, x_n\} \setminus \{x_i, x_j, x_m\}$.

- a) Prove that the pairs (58) are "good" if and only if the coefficients satisfy

$$\alpha_{010}\alpha_{101} = \alpha_{011}\alpha_{100}, \qquad \alpha_{101}\alpha_{110} = \alpha_{100}\alpha_{111}, \qquad \text{and} \qquad \alpha_{110}\alpha_{011} = \alpha_{111}\alpha_{010}.$$

- b) For which values $(i, j, m)$ are the pairs bad, when $f = (\det X) \bmod 2$? (See (60).)

**70.** ▶ $[M27]$ Let $X$ be the $3 \times 3$ Boolean matrix (60). Find efficient chains for the Boolean functions (a) $(\det X) \bmod 2$; (b) $[\text{per } X > 0]$; (c) $[\det X > 0]$.

**71.** ▶ $[M26]$ Suppose $f(x)$ is equal to $0$ with probability $p$ at each point $x = x_1 \dots x_n$, independent of its value at other points.

- a) What is the probability that the pairs (58) are good?
- b) What is the probability that bad pairs (58) exist?
- c) What is the probability that bad pairs (58) are found in at most $t$ random trials?
- d) What is the expected time to test case $(i, j, m)$, as a function of $p$, $t$, and $n$?

<!-- [Vol. 4A | Book Page 131 | PDF Page 148] -->
<a id="page-131"></a>

**72.** $[M24]$ Extend the previous exercise to the case of partial functions, where $f(x) = 0$ with probability $p$, $f(x) = 1$ with probability $q$, and $f(x) = *$ with probability $r$.

**73.** ▶ $[20]$ If bad pairs (58) exist for all $(i, j, m)$ with $m \ne i \ne j \ne m$, show that the indecomposability of $f$ can be deduced after testing only $\binom{n}{2}$ well-chosen triples $(i, j, m)$.

**74.** $[25]$ Extend the idea in the previous exercise, suggesting a strategy for choosing successive triples $(i, j, m)$ when using the method of Shen, McKellar, and Weiner.

**75.** $[20]$ What happens when the text's decomposition procedure is applied to the "all-equal" function $S_{0,n}(x_1, \dots, x_n)$?

**76.** ▶ $[M25]$ (D. Uhlig, 1974.) The purpose of this exercise is to prove the amazing fact that, for certain functions $f$, the best chain to evaluate the Boolean function

$$F(u_1, \dots, u_n, v_1, \dots, v_n) = f(u_1, \dots, u_n) \lor f(v_1, \dots, v_n)$$

costs *less* than $2C(f)$; hence functional decomposition is *not* always a good idea.

We let $n = m + 2^m$ and write $f(i_1, \dots, i_m, x_0, \dots, x_{2^m-1}) = f_i(x)$, where $i$ is regarded as the number $(i_1 \dots i_m)_2$. Then $(u_1, \dots, u_n) = (i_1, \dots, i_m, x_0, \dots, x_{2^m-1})$, $(v_1, \dots, v_n) = (j_1, \dots, j_m, y_0, \dots, y_{2^m-1})$, and $F(u, v) = f_i(x) \lor f_j(y)$.

- a) Prove that a chain of cost $O(n/\log n)^2$ suffices to evaluate the $2^m + 1$ functions

$$z_l = x \oplus \bigl(([l \le i] \oplus [i \le j]) \land (x \oplus y)\bigr), \qquad 0 \le l \le 2^m,$$

from given vectors $i$, $j$, $x$, and $y$; each $z_l$ is a vector of length $2^m$.
- b) Let $g_i(x) = f_i(x) \oplus f_{i-1}(x)$ for $0 \le i \le 2^m$, where $f_{-1}(x) = f_{2^m}(x) = 0$. Estimate the cost of computing the $2^m + 1$ values $c_l = g_l(z_l)$, given the vectors $z_l$, for $0 \le l \le 2^m$.
- c) Let $c_l' = c_l \land ([i \le j] \equiv [l \le i])$ and $c_l'' = c_l \land ([i \le j] \equiv [j > l])$. Prove that

$$f_i(x) = c_0' \oplus c_1' \oplus \cdots \oplus c_{2^m}', \qquad f_j(y) = c_0'' \oplus c_1'' \oplus \cdots \oplus c_{2^m}''.$$

- d) Conclude that $C(F) \le 2^n/n + O(2^n(\log n)/n^2)$. (When $n$ is sufficiently large, this cost is definitely less than $2^{n+1}/n$, but functions $f$ exist with $C(f) > 2^n/n$.)
- e) For clarity, write out the chain for $F$ when $m = 1$ and $f(i, x_0, x_1) = (i \land x_0) \lor x_1$.

**77.** ▶ $[35]$ (N. P. Red'kin, 1970.) Suppose a Boolean chain uses only the operations $\text{AND}$, $\text{OR}$, or $\text{NOT}$; thus, every step is either $x_i = x_{j(i)} \land x_{k(i)}$ or $x_i = x_{j(i)} \lor x_{k(i)}$ or $x_i = \bar{x}_{j(i)}$. Prove that if such a chain computes either the "odd parity" function $f_n(x_1, \dots, x_n) = x_1 \oplus \cdots \oplus x_n$ or the "even parity" function $f_n(x_1, \dots, x_n) = 1 \oplus x_1 \oplus \cdots \oplus x_n$, where $n \ge 2$, the length of the chain is at least $4(n - 1)$.

**78.** $[26]$ (W. J. Paul, 1977.) Let $f(x_1, \dots, x_m, y_0, \dots, y_{2^m-1})$ be any Boolean function that equals $y_k$ whenever $(x_1 \dots x_m)_2 = k \in S$, for some given set $S \subseteq \{0, 1, \dots, 2^m - 1\}$; we don't care about the value of $f$ at other points. Show that $C(f) \ge 2\|S\| - 2$ whenever $S$ is nonempty. (In particular, when $S = \{0, 1, \dots, 2^m - 1\}$, the multiplexer chain of exercise 39 is asymptotically optimum.)

**79.** $[32]$ (C. P. Schnorr, 1976.) Say that variables $u$ and $v$ are "mates" in a Boolean chain if there is exactly one simple path between them in the corresponding binary tree diagram. Two variables can be mates only if they are each used only once in the chain; but this necessary condition is not sufficient. For example, variables $2$ and $4$ are mates in the chain for $S_{1,2,3}$ in Fig. 9, but they are not mates in the chain for $S_2$.

- a) Prove that a Boolean chain on $n$ variables with no mates has cost $\ge 2n - 2$.
- b) Prove that $C(f) = 2n - 3$ when $f$ is the all-equal function $S_{0,n}(x_1, \dots, x_n)$.

<!-- [Vol. 4A | Book Page 132 | PDF Page 149] -->
<a id="page-132"></a>

**80.** ▶ $[M27]$ (L. J. Stockmeyer, 1977.) Another notation for symmetric functions is sometimes convenient: If $\alpha = a_0 a_1 \dots a_n$ is any binary string, let $S_\alpha(x) = a_{\nu x}$. For example, $\langle x_1 x_2 x_3 \rangle = S_{0011}$ and $x_1 \oplus x_2 \oplus x_3 = S_{0101}$ in this notation. Notice that $S_\alpha(0, x_2, \dots, x_n) = S_{\alpha'}(x_2, \dots, x_n)$ and $S_\alpha(1, x_2, \dots, x_n) = S_{'\!\alpha}(x_2, \dots, x_n)$, where $\alpha'$ and $'\!\alpha$ stand respectively for $\alpha$ with its last or first element deleted. Also,

$$S_\alpha\bigl(f(x_3, \dots, x_n), \bar{f}(x_3, \dots, x_n), x_3, \dots, x_n\bigr) = S_{'\!\alpha'}(x_3, \dots, x_n)$$

when $f$ is any Boolean function of $n - 2$ variables.

- a) A parity function has $a_0 \ne a_1 \ne a_2 \ne \cdots \ne a_n$. Assume that $n \ge 2$. Prove that if $S_\alpha$ is not a parity function and $S_{'\!\alpha'}$ isn't constant, then

$$C(S_\alpha) \ge \max\bigl(C(S_{\alpha'}) + 2,\, C(S_{'\!\alpha}) + 2,\, \min\bigl(C(S_{\alpha'}) + 3,\, C(S_{'\!\alpha}) + 3,\, C(S_{'\!\alpha'}) + 5\bigr)\bigr).$$

- b) What lower bounds on $C(S_k)$ and $C(S_{\ge k})$ follow from this result, when $0 \le k \le n$?

**81.** $[23]$ (M. Snir, 1986.) Show that any chain of cost $c$ and depth $d$ for the prefix problem of exercise 36 has $c + d \ge 2n - 2$.

**82.** ▶ $[M23]$ Explain the logical sentences (62)–(70). Which of them are true?

**83.** $[21]$ If there's a Boolean chain for $f(x_1, \dots, x_n)$ that contains $p$ canalizing operations, show that $C(f) < (p + 1)(n + p/2)$.

**84.** $[M20]$ A *monotone Boolean chain* is a Boolean chain in which every operator $\circ_i$ is monotone. The length of a shortest monotone chain for $f$ is denoted by $C^+(f)$. If there's a monotone Boolean chain for $f(x_1, \dots, x_n)$ that contains $p$ occurrences of $\land$ and $q$ occurrences of $\lor$, show that $C^+(f) < \min\bigl((p + 1)(n + p/2), (q + 1)(n + q/2)\bigr)$.

**85.** ▶ $[M28]$ Let $M_n$ be the set of all monotone functions of $n$ variables. If $L$ is a family of functions contained in $M_n$, let

$$x \sqcup y = \bigwedge \{z \in L \mid z \supseteq x \lor y\} \qquad \text{and} \qquad x \sqcap y = \bigvee \{z \in L \mid z \subseteq x \land y\}.$$

We call $L$ "legitimate" if it includes the constant functions $0$ and $1$ as well as the projection functions $x_j$ for $1 \le j \le n$, and if $x \sqcup y \in L$, $x \sqcap y \in L$ whenever $x, y \in L$.

- a) When $n = 3$ we can write $M_3 = \{\mathtt{00}, \mathtt{01}, \mathtt{03}, \mathtt{05}, \mathtt{11}, \mathtt{07}, \mathtt{13}, \mathtt{15}, \mathtt{0f}, \mathtt{33}, \mathtt{55}, \mathtt{17}, \mathtt{1f}, \mathtt{37}, \mathtt{57}, \mathtt{3f}, \mathtt{5f}, \mathtt{77}, \mathtt{7f}, \mathtt{ff}\}$, representing each function by its hexadecimal truth table. There are $2^{15}$ families $L$ such that $\{\mathtt{00}, \mathtt{0f}, \mathtt{33}, \mathtt{55}, \mathtt{ff}\} \subseteq L \subseteq M_3$; how many of them are legitimate?
- b) If $A$ is a subset of $\{1, \dots, n\}$, let $\lceil A \rceil = \bigvee_{a \in A} x_a$; also let $\lceil \infty \rceil = 1$. Suppose $\mathcal{A}$ is a family of subsets of $\{1, \dots, n\}$ that contains all sets of size $\le 1$ and is closed under intersection; in other words, $A \cap B \in \mathcal{A}$ whenever $A \in \mathcal{A}$ and $B \in \mathcal{A}$. Prove that the family $L = \{\lceil A \rceil \mid A \in \mathcal{A} \cup \infty\}$ is legitimate.
- c) Let $(x_{n+1}, \dots, x_{n+r})$ be a monotone Boolean chain (1). Suppose $(\hat{x}_{n+1}, \dots, \hat{x}_{n+r})$ is obtained from the same Boolean chain, but with every operator $\land$ changed to $\sqcap$ and with every operator $\lor$ changed to $\sqcup$, with respect to some legitimate family $L$. Prove that, for $n + 1 \le l \le n + r$, we must have

$$\begin{aligned}
\hat{x}_l &\subseteq x_l \lor \bigvee_{i=n+1}^l \bigl\{\hat{x}_i \oplus (\hat{x}_{j(i)} \lor \hat{x}_{k(i)}) \;\big|\; \circ_i = \lor\bigr\}; \\
x_l &\subseteq \hat{x}_l \lor \bigvee_{i=n+1}^l \bigl\{\hat{x}_i \oplus (\hat{x}_{j(i)} \land \hat{x}_{k(i)}) \;\big|\; \circ_i = \land\bigr\}.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 133 | PDF Page 150] -->
<a id="page-133"></a>

**86.** $[HM37]$ A graph $G$ on vertices $\{1, \dots, n\}$ can be defined by $N = \binom{n}{2}$ Boolean variables $x_{uv}$ for $1 \le u < v \le n$, where $x_{uv} = [u \mathrel{\text{---}} v \text{ in } G]$. Let $f$ be the function $f(x) = [G \text{ contains a triangle}]$; for example, when $n = 4$, $f(x_{12}, x_{13}, x_{14}, x_{23}, x_{24}, x_{34}) = (x_{12} \land x_{13} \land x_{23}) \lor (x_{12} \land x_{14} \land x_{24}) \lor (x_{13} \land x_{14} \land x_{34}) \lor (x_{23} \land x_{24} \land x_{34})$. The purpose of this exercise is to prove that the monotone complexity $C^+(f)$ is $\Omega(n/\log n)^3$.

- a) If $u_j \mathrel{\text{---}} v_j$ for $1 \le j \le r$ in a graph $G$, call $S = \{\{u_1, v_1\}, \dots, \{u_r, v_r\}\}$ an $r$-*family*, and let $\Delta(S) = \bigcup_{1 \le i < j \le r} (\{u_i, v_i\} \cap \{u_j, v_j\})$ be the elements of its pairwise intersections. Say that $G$ is $r$-*closed* if we have $u \mathrel{\text{---}} v$ whenever $\Delta(S) \subseteq \{u, v\}$ for some $r$-family $S$. It is *strongly* $r$-closed if, in addition, we have $|\Delta(S)| \ge 2$ for all $r$-families $S$. Prove that a strongly $r$-closed graph is also strongly $(r + 1)$-closed.
- b) Prove that the complete bigraph $K_{m,n}$ is strongly $r$-closed when $r > \max(m, n)$.
- c) Prove that a strongly $r$-closed graph has at most $(r - 1)^2$ edges.
- d) Let $L$ be the family of functions $\{1\} \cup \{\lceil G \rceil \mid G \text{ is a strongly } r\text{-closed graph on } \{1, \dots, n\}\}$. (See exercise 85(b); we regard $G$ as a set of edges. For example, when the edges are $1 \mathrel{\text{---}} 3$, $1 \mathrel{\text{---}} 4$, $2 \mathrel{\text{---}} 3$, $2 \mathrel{\text{---}} 4$, we have $\lceil G \rceil = x_{13} \lor x_{14} \lor x_{23} \lor x_{24}$.) Is $L$ legitimate?
- e) Let $x_{N+1}, \dots, x_{N+p+q} = f$ be a monotone Boolean chain with $p$ $\land$-steps and $q$ $\lor$-steps, and consider the modified chain $\hat{x}_{N+1}, \dots, \hat{x}_{N+p+q} = \hat{f}$ based on the family $L$ in (d). If $\hat{f} \ne 1$, show that $2(r - 1)^3 p + (r - 1)^2(n - 2) \ge \binom{n}{3}$. *Hint:* Use the second formula in exercise 85(c).
- f) Furthermore, if $\hat{f} = 1$ we must have $r^2 q \ge 2^{r-1}$.
- g) Therefore $p = \Omega(n/\log n)^3$. *Hint:* Let $r \approx 6\lg n$ and apply exercise 84.

**87.** $[M20]$ Show that when nonmonotonic operations are permitted, the triangle function of exercise 86 has cost $C(f) = O(n^{\lg 7}(\log n)^2) = O(n^{2.81})$. *Hint:* A graph has a triangle if and only if the cube of its adjacency matrix has a nonzero diagonal.

**88.** $[40]$ A *median chain* is analogous to a Boolean chain, but it uses median-of-three steps $x_i = \langle x_{j(i)} x_{k(i)} x_{l(i)} \rangle$ for $n + 1 \le i \le n + r$, instead of the binary operations in (1).

Study the optimum length, depth, and cost of median chains, for all self-dual monotone Boolean functions of $7$ variables. What is the shortest chain for $\langle x_1 x_2 x_3 x_4 x_5 x_6 x_7 \rangle$?

> $\text{Lady Caroline}$ $\qquad$ *Psha! that's such a hack!*
> $\text{Sir Simon}$ $\qquad$ *A hack, Lady Caroline, that*
> $\qquad$ *the knowing ones have warranted sound.*
> — GEORGE COLMAN, *John Bull*, Act 3, Scene 1 (1803)
