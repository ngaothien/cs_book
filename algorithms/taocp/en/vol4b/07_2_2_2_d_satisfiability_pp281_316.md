<!-- [Vol. 4B | Book Page 281 | PDF Page 301] -->
<a id="page-281"></a>

typically tries to eliminate via resolution whenever $\min(p, q) \le 10$, say, and abandons the attempt only when more than $p + q$ resolvents have been generated.

Many other transformations are possible, although the four listed above have proved to be the most effective in practice. We could, for instance, look for *failed literals*: If unit propagation leads to a contradiction when we assume that some literal $l$ is true (namely when $F \wedge (l) \vdash_1 \epsilon$), then we're allowed to assume that $l$ is false (because the unit clause $(\bar{l})$ is certifiable). This observation and several others related to it were exploited in the lookahead mechanisms of Algorithm Y above. But Algorithm C generally has no trouble finding failed literals all by itself, as a natural byproduct of its mechanism for resolving conflicts. Exercises 378–384 discuss other techniques that have been proposed for preprocessing.

Sometimes preprocessing turns out to be dramatically successful. For example, the anti-maximal-element clauses of exercise 228 can be proved unsatisfiable via transformations 1–4 after only about 400 megamems of work when $m = 50$. Yet Algorithm C spends 3 gigamems on that untransformed problem when $m$ is only 14; and it needs $11\text{ G}\mu$ when $m = 15$, $\ldots$, failing utterly before $m = 20$.

A more typical example arises in connection with Fig. 78 above: The problem of showing that there's no 4-step path to **LIFE** involves 8725 variables, 33769 clauses, and 84041 literals, and Algorithm C requires about 6 gigamems to demonstrate that those clauses are unsatisfiable. Preprocessing needs less than 10 *mega*mems to reduce that problem to just 3263 variables, 19778 clauses, and 56552 literals; then Algorithm C can handle those with $5\text{ G}\mu$ of further work.

On the other hand, preprocessing might take too long, or it might produce clauses that are more difficult to deal with than the originals. It's totally useless on the *waerden* or *langford* problems. (Further examples are discussed below.)

### Encoding constraints into clauses

Some problems, like *waerden*$(j, k; n)$, are inherently Boolean, and they're essentially given to us as native-born ANDs of ORs. But in most cases we can represent a combinatorial problem via clauses in many different ways, not immediately obvious, and the particular encoding that we choose can have an enormous effect on the speed with which a SAT solver is able to crank out an answer. Thus the art of problem encoding turns out to be just as important as the art of devising algorithms for satisfiability.

Our study of SAT instances has already introduced us to dozens of interesting encodings; and new applications often lead to further ideas, because Boolean algebra is so versatile. Each problem may seem at first to need its own special tricks. But we'll see that several general principles are available for guidance.

In the first place, different solvers tend to like different encodings: An encoding that's good for one algorithm might be bad for another.

Consider, for example, the *at-most-one* constraint, $y_1 + \cdots + y_p \le 1$, which arises in a great many applications. The obvious way to enforce this condition is to assert $\binom{p}{2}$ binary clauses $(\bar{y}_i \vee \bar{y}_j)$, for $1 \le i < j \le p$, so that $y_i = y_j = 1$ is forbidden; but those clauses become unwieldy when $p$ is large. The alternative encoding in exercise 12, due to Marijn Heule, does the same job with only $3p - 6$ binary constraints when $p \ge 3$, by introducing a few auxiliary variables

<!-- [Vol. 4B | Book Page 282 | PDF Page 302] -->
<a id="page-282"></a>

$a_1$, $\ldots$, $a_{\lfloor(p-3)/2\rfloor}$. When we formulated Langford's problem in terms of clauses, via (12), (13), and (14) above, we therefore considered two variants called *langford*$(n)$ and *langford*$'(n)$, where the former uses the obvious encoding of at-most-one constraints and the latter uses Heule's method. Furthermore, exercise 7.1.1–55(b) encoded at-most-one constraints in yet another way, having the same number of binary clauses but about twice as many auxiliary variables; let's give the name *langford*$''(n)$ to the clauses that we get from that scheme.

We weren't ready to discuss which of the encodings works better in practice, when we introduced *langford*$(n)$ and *langford*$'(n)$ above, because we hadn't yet examined any SAT-solving algorithms. But now we're ready to reveal the answer; and the answer is: "It depends." Sometimes *langford*$'(n)$ wins over *langford*$(n)$; sometimes it loses. It always seems to beat *langford*$''(n)$. Here, for example, are typical statistics, with runtimes rounded to megamems ($\text{M}\mu$) or kilomems ($\text{K}\mu$):

| | variables | clauses | Algorithm D | Algorithm L | Algorithm C | |
|---:|---:|---:|---:|---:|---:|:---:|
| *langford*$(9)$ | 104 | 1722 | $23\text{ M}\mu$ | $16\text{ M}\mu$ | $15\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$'(9)$ | 213 | 801 | $82\text{ M}\mu$ | $16\text{ M}\mu$ | $21\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$''(9)$ | 335 | 801 | $139\text{ M}\mu$ | $20\text{ M}\mu$ | $24\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$(13)$ | 228 | 5875 | $71685\text{ M}\mu$ | $45744\text{ M}\mu$ | $295571\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$'(13)$ | 502 | 1857 | $492992\text{ M}\mu$ | $38589\text{ M}\mu$ | $677815\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$''(13)$ | 795 | 1857 | $950719\text{ M}\mu$ | $46398\text{ M}\mu$ | $792757\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| *langford*$(16)$ | 352 | 11494 | $5\text{ M}\mu$ | $52\text{ M}\mu$ | $301\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$'(16)$ | 796 | 2928 | $12\text{ M}\mu$ | $31\text{ M}\mu$ | $418\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$''(16)$ | 1264 | 2928 | $20\text{ M}\mu$ | $38\text{ M}\mu$ | $510\text{ K}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$(64)$ | 6016 | 869650 | (huge) | (bigger) | $35\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$'(64)$ | 14704 | 53184 | (huger) | (big) | $73\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| *langford*$''(64)$ | 23488 | 53184 | (hugest) | (biggest) | $304\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |

Algorithm D prefers *langford* to *langford*$'$, because it doesn't perform unit propagations very efficiently. Algorithm L, which excels at unit propagation, likes *langford*$'$ better. Algorithm C also excels at unit propagation, but it exhibits peculiar behavior: It prefers *langford*, and on satisfiable instances it zooms in quickly to find a solution; but for some reason it runs *very* slowly on unsatisfiable instances when $n \ge 10$.

Another general principle is that short encodings—encodings with few variables and/or few clauses—are *not* necessarily better than longer encodings. For example, we often need to use Boolean variables to encode the value of a variable $x$ that actually ranges over $d > 2$ different values, say $0 \le x < d$. In such cases it's natural to use the binary representation $x = (x_{l-1} \ldots x_0)_2$, where $l = \lceil\lg d\rceil$, and to construct clauses based on the independent bits $x_j$; but that representation, known as the *log encoding*, surprisingly turns out to be a bad idea in many cases unless $d$ is large. A *direct encoding* with $d$ binary variables $x_0$, $x_1$, $\ldots$, $x_{d-1}$, where $x_j = [x = j]$, is often much better. And the *order encoding* with $d - 1$ binary variables $x^1$, $\ldots$, $x^{d-1}$, where $x^j = [x \ge j]$, is often better yet; this encoding was introduced in 1994 by J. M. Crawford and A. B. Baker [*AAAI Conf.* **12** (1994), 1092–1097]. In fact, exercise 408 presents an important

<!-- [Vol. 4B | Book Page 283 | PDF Page 303] -->
<a id="page-283"></a>

application where the order encoding is the method of choice even when $d$ is 1000 or more! The order encoding is exponentially larger than the log encoding, yet it wins in this application because it allows the SAT solver to deduce consequences rapidly via unit propagation.

Graph coloring problems illustrate this principle nicely. When we tried early in this section to color a graph with $d$ colors, we encoded the color of each vertex with a direct representation, (15); but we could have used binary notation for those colors. And we could also have used the order encoding, even though the numerical ordering of colors is irrelevant in the problem itself. With a log encoding, exercise 391 exhibits three distinct ways to enforce the constraint that adjacent vertices have different colors. With the order encoding, exercise 395 explains that it's easy to handle graph coloring. And there also are four ways to work with the direct encoding, namely (a) to insist on one color per vertex by including the at-most-one exclusion clauses (17); or (b) to allow multivalued (multicolored) vertices by omitting those clauses; or (c) to actually *welcome* multicolored vertices, by omitting (17) and forcing each color class to be a kernel, as suggested in answer 14; or (d) to include (17) but to replace the "preclusion" clauses (16) by so-called "support" clauses as explained in exercise 399.

These eight options can be compared empirically by trying to arrange 64 colored queens on a chessboard so that no queens of the same color appear in the same row, column, or diagonal. That task is possible with 9 colors, but not with 8. By symmetry we can prespecify the colors of all queens in the top row.

| encoding | colors | variables | clauses | Algorithm L | Algorithm C | |
|---:|---:|---:|---:|---:|---:|:---:|
| univalued | 8 | 512 | 7688 | $3333\text{ M}\mu$ | $9813\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| multivalued | 8 | 512 | 5896 | $1330\text{ M}\mu$ | $11997\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| kernel | 8 | 512 | 6408 | $4196\text{ M}\mu$ | $12601\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| support | 8 | 512 | 13512 | $16796\text{ M}\mu$ | $20990\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(a) | 8 | 2376 | 5120 | (immense) | $20577\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(b) | 8 | 192 | 5848 | (enormous) | $15033\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| log(c) | 8 | 192 | 5848 | (enormous) | $15033\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| order | 8 | 448 | 6215 | $43615\text{ M}\mu$ | $5122\text{ M}\mu$ | $(\text{\scriptsize UNSAT})$ |
| univalued | 9 | 576 | 8928 | $2907\text{ M}\mu$ | $464\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| multivalued | 9 | 576 | 6624 | $104\text{ M}\mu$ | $401\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| kernel | 9 | 576 | 7200 | $93\text{ M}\mu$ | $87\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| support | 9 | 576 | 15480 | $2103\text{ M}\mu$ | $613\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(a) | 9 | 3168 | 6776 | (gigantic) | $1761\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(b) | 9 | 256 | 6776 | (colossal) | $1107\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| log(c) | 9 | 256 | 6584 | (mammoth) | $555\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |
| order | 9 | 512 | 7008 | (monstrous) | $213\text{ M}\mu$ | $(\text{\scriptsize SAT})$ |

(Each running time shown here is the median of nine runs, made with different random seeds.) It's clear from this data that the log encodings are completely unsuitable for Algorithm L; and even the order encoding confuses that algorithm's heuristics. But Algorithm L shines over Algorithm C with respect to most of the direct encodings. On the other hand, Algorithm C loves the order encoding, especially in the difficult unsatisfiable case.

<!-- [Vol. 4B | Book Page 284 | PDF Page 304] -->
<a id="page-284"></a>

And that's not the end of the story. H. Tajima [M.S. thesis, Kobe University (2008)] and N. Tamura noticed that order encoding has another property, which beats all other encodings with respect to graph coloring: Every $k$-clique of vertices $\{v_1, \ldots, v_k\}$ in a graph allows us to append two additional "hint clauses"
$$
(\bar{v}_1^{d-k+1} \vee \cdots \vee \bar{v}_k^{d-k+1}) \wedge (v_1^{k-1} \vee \cdots \vee v_k^{k-1}) \tag{162}
$$
to the clauses for $d$-coloring—because some vertex of the clique must have a color $\le d - k$, and some vertex must have a color $\ge k - 1$. With these additional clauses, the running time to prove unsatisfiability of the 8-coloring problem drops drastically to just $60\text{ M}\mu$ with Algorithm L, and to only $13\text{ M}\mu$ with Algorithm C. We can even reduce it to just $2\text{ M}\mu$(!) by using that idea *twice* (see exercise 396).

The order encoding has several other nice properties, so it deserves a closer look. When we represent a value $x$ in the range $0 \le x < d$ by the binary variables $x^j = [x \ge j]$ for $1 \le j < d$, we always have
$$
x = x^1 + x^2 + \cdots + x^{d-1}; \tag{163}
$$
hence order encoding is often known as *unary representation*. The axiom clauses
$$
(\bar{x}^{j+1} \vee x^j) \qquad \text{for } 1 \le j < d - 1 \tag{164}
$$
are always included, representing the fact that $x \ge j + 1$ implies $x \ge j$ for each $j$; these clauses force all the 1s to the left and all the 0s to the right. When $d = 2$ the unary representation reduces to a one-bit encoding equal to $x$ itself; when $d = 3$ it's a two-bit encoding with 00, 10, and 11 representing 0, 1, and 2.

We might not know all of the bits $x^j$ of $x$'s unary encoding while a problem is in the course of being solved. But if we do know that, say, $x^3 = 1$ and $x^7 = 0$, then we know that $x$ belongs to the interval $[3 \mathinner{\ldotp\ldotp} 7)$.

Suppose we know the unary representation of $x$. Then no calculation is necessary if we want to know the unary representation of $y = x + a$, when $a$ is a constant, because $y^j = x^{j-a}$. Similarly, $z = a - x$ is equivalent to $z^j = \bar{x}^{a+1-j}$; and $w = \lfloor x/a\rfloor$ is equivalent to $w^j = x^{aj}$. Out-of-bounds superscripts are easy to handle in formulas such as this, because $x^i = 1$ when $i \le 0$ and $x^i = 0$ when $i \ge d$. The special case $\bar{x} = d - 1 - x$ is obtained by left-right reflection of $\bar{x}^1 \ldots \bar{x}^{j-1}$:
$$
(d - 1 - x)^j = (\bar{x})^j = \overline{x^{d-j}}. \tag{165}
$$

If we are using the order encoding for two independent variables $x$ and $y$, with $0 \le x, y < d$, it's similarly easy to encode the additional relation $x \le y + a$:
$$
x - y \le a \iff x \le y + a \iff \bigwedge_{j=\max(0, a+1)}^{\min(d-1, d+a)} (\bar{x}^j \vee y^{j-a}). \tag{166}
$$
And there are analogous ways to place bounds on the sum, $x + y$:
$$
x + y \le a \iff x \le \bar{y} + a + 1 - d \iff \bigwedge_{j=\max(0, a+2-d)}^{\min(d-1, a+1)} (\bar{x}^j \vee \bar{y}^{a+1-j}); \tag{167}
$$

<!-- [Vol. 4B | Book Page 285 | PDF Page 305] -->
<a id="page-285"></a>

$$
x + y \ge a \iff \bar{x} \le y - a - 1 + d \iff \bigwedge_{j=\max(1, a+1-d)}^{\min(d, a)} (x^j \vee y^{a+1-j}). \tag{168}
$$
In fact, exercise 405 shows that the general condition $ax + by \le c$ can be enforced with at most $d$ binary clauses, when $a$, $b$, and $c$ are constant. Any set of such relations, involving at most two variables per constraint, is therefore a 2SAT problem.

Relations between three or more order-encoded variables can also be handled without difficulty, as long as $d$ isn't too large. For example, conditions such as $x + y \le z$ and $x + y \ge z$ can be expressed with $O(d\log d)$ clauses of length $\le 3$ (see exercise 407). Arbitrary linear inequalities can also be represented, in principle. But of course we shouldn't expect SAT solvers to compete with algebraic methods on problems that are inherently numerical.

Another constraint of great importance in the encoding of combinatorial problems is the relation of *lexicographic order*: Given two bit vectors $x_1 \ldots x_n$ and $y_1 \ldots y_n$, we want to encode the condition $(x_1 \ldots x_n)_2 \le (y_1 \ldots y_n)_2$ as a conjunction of clauses. Fortunately there's a nice way to do this with just $3n - 2$ ternary clauses involving $n - 1$ auxiliary variables $a_1$, $\ldots$, $a_{n-1}$, namely
$$
\bigwedge_{k=1}^{n-1} \bigl((\bar{x}_k \vee y_k \vee \bar{a}_{k-1}) \wedge (\bar{x}_k \vee a_k \vee \bar{a}_{k-1}) \wedge (y_k \vee a_k \vee \bar{a}_{k-1})\bigr) \wedge (\bar{x}_n \vee y_n \vee \bar{a}_{n-1}), \tag{169}
$$
where '$\bar{a}_0$' is omitted. For example, the clauses
$$
(\bar{x}_1 \vee y_1) \wedge (\bar{x}_1 \vee a_1) \wedge (y_1 \vee a_1) \wedge (\bar{x}_2 \vee y_2 \vee \bar{a}_1) \wedge (\bar{x}_2 \vee a_2 \vee \bar{a}_1) \wedge (y_2 \vee a_2 \vee \bar{a}_1) \wedge (\bar{x}_3 \vee y_3 \vee \bar{a}_2)
$$
assert that $x_1 x_2 x_3 \le y_1 y_2 y_3$. And the same formula, but with the final term $(\bar{x}_n \vee y_n \vee \bar{a}_{n-1})$ replaced by $(\bar{x}_n \vee \bar{a}_{n-1}) \wedge (y_n \vee \bar{a}_{n-1})$, works for the *strict* comparison $x_1 \ldots x_n < y_1 \ldots y_n$. These formulas arise by considering the carries that occur when $(\bar{x}_1 \ldots \bar{x}_n)_2 + (1\text{ or }0)$ is added to $(y_1 \ldots y_n)_2$. (See exercise 415.)

The *general* problem of encoding a constraint on the Boolean variables $x_1$, $\ldots$, $x_n$ is the question of finding a family of clauses $F$ that are satisfiable if and only if $f(x_1, \ldots, x_n)$ is true, where $f$ is a given Boolean function. We usually introduce auxiliary variables $a_1$, $\ldots$, $a_m$ into the clauses of $F$, unless $f$ can be expressed directly with a short CNF formula; thus the encoding problem is to find a "good" family $F$ such that we have
$$
f(x_1, \ldots, x_n) = 1 \iff \exists a_1 \ldots \exists a_m \bigwedge_{C\in F} C, \tag{170}
$$
where each $C$ is a clause on the variables $\{a_1, \ldots, a_m, x_1, \ldots, x_n\}$. The variables $a_1$, $\ldots$, $a_m$ can be eliminated by resolution as in (112), at least in principle, leaving us with a CNF for $f$—although that CNF might be huge. (See exercise 248.)

If there's a simple circuit that computes $f$, we know from (24) and exercise 42 that there's an equally simple "Tseytin encoding" $F$, with one auxiliary variable for each gate in the circuit. For example, suppose we want to encode the condition $x_1 \ldots x_n \ne y_1 \ldots y_n$. The shortest CNF expression for this function $f(x_1, \ldots, x_n, y_1, \ldots, y_n)$ has $2^n$ clauses (see exercise 413); but there's a simple

<!-- [Vol. 4B | Book Page 286 | PDF Page 306] -->
<a id="page-286"></a>

circuit (Boolean chain) with just $n + 1$ gates:
$$
a_1 \leftarrow x_1 \oplus y_1, \quad \ldots, \quad a_n \leftarrow x_n \oplus y_n, \quad f \leftarrow a_1 \vee \cdots \vee a_n.
$$
Using (24) we get the $4n$ clauses
$$
\bigwedge_{j=1}^n \bigl((\bar{x}_j \vee y_j \vee a_j) \wedge (x_j \vee \bar{y}_j \vee a_j) \wedge (x_j \vee y_j \vee \bar{a}_j) \wedge (\bar{x}_j \vee \bar{y}_j \vee \bar{a}_j)\bigr), \tag{171}
$$
together with $(a_1 \vee \cdots \vee a_n)$, as a representation of '$x_1 \ldots x_n \ne y_1 \ldots y_n$'.

But this is overkill; D. A. Plaisted and S. Greenbaum have pointed out [*Journal of Symbolic Computation* **2** (1986), 293–304] that we can often avoid about half of the clauses in such situations. Indeed, only $2n$ of the clauses (171) are necessary (and sufficient), namely the ones involving $\bar{a}_j$:
$$
\bigwedge_{j=1}^n \bigl((x_j \vee y_j \vee \bar{a}_j) \wedge (\bar{x}_j \vee \bar{y}_j \vee \bar{a}_j)\bigr). \tag{172}
$$
The other clauses are "blocked" (see exercise 378) and unhelpful. Thus it's a good idea to examine whether all of the clauses in a Tseytin encoding are really needed. Exercise 416 illustrates another interesting case.

An efficient encoding is possible also when $f$ has a small BDD, and in general whenever $f$ can be computed by a short branching program. Recall the example "Pi function" introduced in 7.1.1–(22); we observed in 7.1.2–(6) that it can be written $\bigl(((x_2 \wedge \bar{x}_4) \oplus \bar{x}_3) \wedge \bar{x}_1\bigr) \oplus x_2$. Thus it has a 12-clause Tseytin encoding
$$
\begin{aligned}
&(x_2 \vee \bar{a}_1) \wedge (\bar{x}_4 \vee \bar{a}_1) \wedge (\bar{x}_2 \vee x_4 \vee a_1) \wedge (x_3 \vee a_1 \vee a_2) \wedge (\bar{x}_3 \vee \bar{a}_1 \vee a_2) \wedge (\bar{x}_3 \vee a_1 \vee \bar{a}_2) \\
&\qquad\qquad \wedge (x_3 \vee \bar{a}_1 \vee \bar{a}_2) \wedge (\bar{x}_1 \vee \bar{a}_3) \wedge (a_2 \vee \bar{a}_3) \wedge (x_1 \vee \bar{a}_2 \vee a_3) \wedge (x_2 \vee a_3) \wedge (\bar{x}_2 \vee \bar{a}_3).
\end{aligned}
$$
The Pi function also has a short branching program, 7.1.4–(8), namely
$$
\begin{aligned}
I_8 = (\bar{1}?\ 7: 6),\, I_7 = (\bar{2}?\ 5: 4),\, I_6 &= (\bar{2}?\ 0: 1),\, I_5 = (\bar{3}?\ 1: 0), \\
I_4 &= (\bar{3}?\ 3: 2),\, I_3 = (\bar{4}?\ 1: 0),\, I_2 = (\bar{4}?\ 0: 1),
\end{aligned}
$$
where the instruction '$(\bar{v}?\ l: h)$' means "If $x_v = 0$, go to $I_l$, otherwise go to $I_h$," except that $I_0$ and $I_1$ unconditionally produce the values $0$ and $1$. We can convert any such branching program into a sequence of clauses, by translating '$I_j = (\bar{v}?\ l: h)$' into
$$
(\bar{a}_j \vee x_v \vee a_l) \;\wedge\; (\bar{a}_j \vee \bar{x}_v \vee a_h), \tag{173}
$$
where $a_0$ is omitted, and where any clauses containing $a_1$ are dropped. We also omit $\bar{a}_t$, where $I_t$ is the first instruction; in this example $t = 8$. (These simplifications correspond to asserting the unit clauses $(\bar{a}_0) \wedge (a_1) \wedge (a_t)$.) The branching program above therefore yields ten clauses,
$$
\begin{aligned}
&(x_1 \vee a_7) \wedge (\bar{x}_1 \vee a_6) \wedge (\bar{a}_7 \vee x_2 \vee a_5) \wedge (\bar{a}_7 \vee \bar{x}_2 \vee a_4) \wedge (\bar{a}_6 \vee x_2) \\
&\qquad\qquad\qquad \wedge (\bar{a}_5 \vee \bar{x}_3) \wedge (\bar{a}_4 \vee x_3 \vee a_3) \wedge (\bar{a}_4 \vee \bar{x}_3 \vee a_2) \wedge (\bar{a}_3 \vee \bar{x}_4) \wedge (\bar{a}_2 \vee x_4).
\end{aligned}
$$
We can readily eliminate $a_6$, $a_5$, $a_3$, $a_2$, thereby getting a six-clause equivalent
$$
(x_1 \vee a_7) \wedge (\bar{x}_1 \vee x_2) \wedge (\bar{a}_7 \vee x_2 \vee \bar{x}_3) \wedge (\bar{a}_7 \vee \bar{x}_2 \vee a_4) \wedge (\bar{a}_4 \vee x_3 \vee \bar{x}_4) \wedge (\bar{a}_4 \vee \bar{x}_3 \vee x_4);
$$

<!-- [Vol. 4B | Book Page 287 | PDF Page 307] -->
<a id="page-287"></a>

and a preprocessor will simplify this to the four-clause CNF
$$
(\bar{x}_1 \vee x_2) \wedge (x_2 \vee \bar{x}_3) \wedge (x_1 \vee \bar{x}_2 \vee x_3 \vee \bar{x}_4) \wedge (x_1 \vee \bar{x}_3 \vee x_4), \tag{174}
$$
which appeared in exercise 7.1.1–19.

Exercise 417 explains why this translation scheme is valid. The method applies to *any* branching program whatsoever: The $x$ variables can be tested in any order—that is, the $v$'s need not be decreasing as in a BDD; moreover, a variable may be tested more than once.

### Unit propagation and forcing

The effectiveness of an encoding depends largely on how well that encoding avoids bad partial assignments to the variables. If we're trying to encode a Boolean condition $f(x_1, x_2, \ldots, x_n)$, and if the tentative assignments $x_1 \leftarrow 1$ and $x_2 \leftarrow 0$ cause $f$ to be false regardless of the values of $x_3$ through $x_n$, we'd like the solver to deduce this fact without further ado, ideally by unit propagation once $x_1$ and $\bar{x}_2$ have been asserted. With a CDCL solver like Algorithm C, a quickly recognized conflict means a relatively short learned clause—and that's a hallmark of progress. Even better would be a situation in which unit propagation, after asserting $x_1$, would already force $x_2$ to be true; and furthermore if unit propagation after $\bar{x}_2$ would also force $\bar{x}_1$.

Such scenarios aren't equivalent to each other. For example, consider the clauses $F = (\bar{x}_1 \vee x_3) \wedge (\bar{x}_1 \vee x_2 \vee \bar{x}_3)$. Then, using the notation '$F \vdash_1 l$' to signify that $F$ leads to $l$ via unit propagation, we have $F \mid x_1 \vdash_1 x_2$, but $F \mid \bar{x}_2 \not\vdash_1 \bar{x}_1$. And with the clauses $G = (\bar{x}_1 \vee x_2 \vee x_3) \wedge (\bar{x}_1 \vee x_2 \vee \bar{x}_3)$ we have $G \mid x_1 \mid \bar{x}_2 \vdash_1 \epsilon$ (see Eq. (119)), but $G \mid x_1 \not\vdash_1 x_2$ and $G \mid \bar{x}_2 \not\vdash_1 \bar{x}_1$.

Consider now the simple at-most-one constraint on just three variables: $f(x_1, x_2, x_3) = [x_1 + x_2 + x_3 \le 1]$. We can try to represent $f$ by proceeding methodically using the methods suggested above, either by constructing a circuit for $f$ or by constructing $f$'s BDD. The first alternative (see exercise 420) yields
$$
F = (x_1 \vee \bar{x}_2 \vee a_1) \wedge (\bar{x}_1 \vee x_2 \vee a_1) \wedge (x_1 \vee x_2 \vee \bar{a}_1) \wedge (\bar{x}_1 \vee \bar{x}_2) \wedge (\bar{x}_3 \vee \bar{a}_1); \tag{175}
$$
the second approach (see exercise 421) leads to a somewhat different solution,
$$
G = (x_1 \vee a_4) \wedge (\bar{x}_1 \vee a_3) \wedge (\bar{a}_4 \vee \bar{x}_2 \vee a_2) \wedge (\bar{a}_3 \vee x_2 \vee a_2) \wedge (\bar{a}_3 \vee \bar{x}_2) \wedge (\bar{a}_2 \vee \bar{x}_3). \tag{176}
$$
But neither of these encodings is actually very good, because $F \mid x_3 \not\vdash_1 \bar{x}_1$ and $G \mid x_3 \not\vdash_1 \bar{x}_1$. Much better is the encoding that we get from the general scheme of (18) and (19) in the case $n = 3$, $r = 1$, namely
$$
S = (\bar{a}_1 \vee a_2) \wedge (\bar{x}_1 \vee a_1) \wedge (\bar{x}_2 \vee a_2) \wedge (\bar{x}_2 \vee \bar{a}_1) \wedge (\bar{x}_3 \vee \bar{a}_2), \tag{177}
$$
where $a_1$ and $a_2$ stand for $s_1^1$ and $s_2^1$; or the one obtained from (20) and (21),
$$
B = (\bar{x}_3 \vee a_1) \wedge (\bar{x}_2 \vee a_1) \wedge (\bar{x}_2 \vee \bar{x}_3) \wedge (\bar{a}_1 \vee \bar{x}_1), \tag{178}
$$
where $a_1$ stands for $b_1^2$. With either (177) or (178) we have $S \mid x_i \vdash_1 \bar{x}_j$ and $B \mid x_i \vdash_1 \bar{x}_j$ by unit propagation whenever $i \ne j$. And of course the obvious encoding for this particular $f$ is best of all, because $n$ is so small:
$$
O = (\bar{x}_1 \vee \bar{x}_2) \wedge (\bar{x}_1 \vee \bar{x}_3) \wedge (\bar{x}_2 \vee \bar{x}_3). \tag{179}
$$

<!-- [Vol. 4B | Book Page 288 | PDF Page 308] -->
<a id="page-288"></a>

Suppose $f(x_1, \ldots, x_n)$ is a Boolean function that's represented by a family of clauses $F$, possibly involving auxiliary variables $\{a_1, \ldots, a_m\}$, as in (170). We say that $F$ is a *forcing* representation if we have
$$
F \mid L \vdash l \qquad \text{implies} \qquad F \mid L \vdash_1 l \tag{180}
$$
whenever $L \cup l$ is a set of strictly distinct literals contained in $\{x_1, \ldots, x_n, \bar{x}_1, \ldots, \bar{x}_n\}$. In other words, if the partial assignment represented by $L$ logically implies the truth of some other literal $l$, we insist that unit propagation alone should be able to deduce $l$ from $F \mid L$. The auxiliary variables $\{a_1, \ldots, a_m\}$ are exempt from this requirement; only the potential forcings between *primary* variables $\{x_1, \ldots, x_n\}$ are supposed to be recognized easily when they occur.

(*Technical point:* If $F \mid L \vdash \epsilon$, meaning that $F \mid L$ is unsatisfiable, we implicitly have $F \mid L \vdash l$ for *all* literals $l$. In such a case (180) tells us that $F \mid L \vdash_1 l$ and $F \mid L \vdash_1 \bar{l}$ both hold; hence $F \mid L$ can then be proved unsatisfiable by unit propagation alone.)

We've seen that the clauses $S$ and $B$ in (177) and (178) are forcing for the constraint $[x_1 + x_2 + x_3 \le 1]$, but the clauses $F$ and $G$ in (175) and (176) are not. In fact, the clauses of (18) and (19) that led to (177) are *always* forcing, for the general cardinality constraint $[x_1 + \cdots + x_n \le r]$; and so are the clauses of (20) and (21) that led to (178). (See exercises 429 and 430.) Moreover, the general at-most-one constraint $[x_1 + \cdots + x_n \le 1]$ can be represented more efficiently by Heule's $3(n - 2)$ binary clauses and $\lfloor(n - 3)/2\rfloor$ auxiliary variables (exercise 12), or with about $n\lg n$ binary clauses and only $\lceil\lg n\rceil$ auxiliary variables (exercise 394); both of those representations are forcing.

In general, we're glad to know as soon as possible when a variable's value has been forced by other values, because the variables of a large problem typically participate in many constraints simultaneously. If we know that $x$ can't be 0 in constraint $f$, then we can often conclude that some other variable $y$ can't be 1 in some other constraint $g$, if $x$ appears in both $f$ and $g$. There's lots of feedback.

On the other hand it might be worse to use a large representation $F$ that is forcing than to use a small representation $G$ that isn't, because additional clauses can make a SAT solver work harder. The tradeoffs are delicate, and they're difficult to predict in advance.

Every Boolean constraint $f(x_1, \ldots, x_n)$ has at least one forcing representation that involves no auxiliary variables. Indeed, it's easy to see that the *conjunctive prime form* $F$ of $f$—the AND of all $f$'s prime clauses—is forcing.

Smaller representations are also often forcing, even without auxiliaries. For example, the simple constraint $[x_1 \ge x_2 \ge \cdots \ge x_n]$ has $\binom{n}{2}$ prime clauses, namely $(x_j \vee \bar{x}_k)$ for $1 \le j < k \le n$; but only $n - 1$ of those clauses, the cases when $k = j + 1$ as in (164), are necessary and sufficient for forcing. Exercise 424 presents another, more-or-less random example.

In the worst case, all forcing representations of certain constraints are known to be huge, even when auxiliary variables are introduced (see exercise 428). But exercises 431–441 discuss many examples of useful and instructive forcing representations that require relatively few clauses.

<!-- [Vol. 4B | Book Page 289 | PDF Page 309] -->
<a id="page-289"></a>

We've glossed over an interesting technicality in definition (180), however: A sneaky person might actually construct a representation $F$ that is absolutely useless in practice, even though it meets all of those criteria for forcing. For example, let $G(a_1, \ldots, a_m)$ be a family of clauses that are satisfiable—but only when the auxiliary variables $a_j$ are set to extremely hard-to-find values. Then we might have $f(x_1) = x_1$ and $F = (x_1) \wedge G(a_1, \ldots, a_m)$(!). This defect in definition (180) was first pointed out by M. Gwynne and O. Kullmann [arXiv:1406.7398 [cs.CC] (2014), 67 pages], who have also traced the history of the subject.

To avoid such a glitch, we implicitly assume that $F$ is an *honest* representation of $f$, in the following sense: Whenever $L$ is a set of $n$ literals that fully characterizes a solution $x_1 \ldots x_n$ to the constraint $f(x_1, \ldots, x_n) = 1$, *the clauses $F \mid L$ must be easy to satisfy*, using the SLUR algorithm of exercise 444. That algorithm is efficient because it does not backtrack. All of the examples in exercises 439–444 meet this test of honesty; indeed, the test is automatically passed whenever every clause of $F$ contains at most one negated auxiliary variable.

Some authors have suggested that a SAT solver should branch only on primary variables $x_i$, rather than on auxiliary variables $a_j$, whenever possible. But an extensive study by M. Järvisalo and I. Niemelä [*LNCS* **4741** (2007), 348–363; *J. Algorithms* **63** (2008), 90–113] has shown that such a restriction is not advisable with Algorithm C, and it might lead to a severe slowdown.

### Symmetry breaking

Sometimes we can achieve enormous speedup by exploiting symmetries. Consider, for example, the clauses for placing $m + 1$ pigeons into $m$ holes, (106)–(107). We've seen in Lemma B and Theorem B that Algorithm C and other resolution-related methods cannot demonstrate the unsatisfiability of those clauses without performing exponentially many steps as $m$ grows. However, the clauses are symmetrical with respect to pigeons; independently, they're also symmetrical with respect to holes: If $\pi$ is any permutation of $\{0, 1, \ldots, m\}$ and if $\rho$ is any permutation of $\{1, 2, \ldots, m\}$, the transformation $x_{jk} \mapsto x_{(j\pi)(k\rho)}$ for $0 \le j \le m$ and $1 \le k \le m$ leaves the set of clauses (106)–(107) unchanged. Thus the pigeonhole problem has $(m + 1)!\,m!$ symmetries.

We'll prove below that the symmetries on the holes allow us to assume safely that the hole-occupancy vectors are lexicographically ordered, namely that
$$
x_{0k} x_{1k} \ldots x_{mk} \le x_{0(k+1)} x_{1(k+1)} \ldots x_{m(k+1)}, \quad \text{for } 1 \le k < m. \tag{181}
$$
These constraints preserve satisfiability; and we know from (169) that they are readily expressed as clauses. Without the help of such additional clauses the running time of Algorithm C rises from 19 megamems for $m = 7$ to $177\text{ M}\mu$ for $m = 8$, and then to 3.5 gigamems and $86\text{ G}\mu$ for $m = 9$ and $10$. But with (181), the same algorithm shows unsatisfiability for $m = 10$ after only 1 megamem; and for $m = 20$ and $m = 30$ after only $284\text{ M}\mu$ and $3.6\text{ G}\mu$, respectively.

Even better results occur when we order the *pigeon*-occupancy vectors:
$$
x_{j1} x_{j2} \ldots x_{jm} \le x_{(j+1)1} x_{(j+1)2} \ldots x_{(j+1)m}, \quad \text{for } 0 \le j < m. \tag{182}
$$
With these constraints added to (106) and (107), Algorithm C polishes off the case $m = 10$ in just 69 *kilo*mems. It can even handle $m = 100$ in $133\text{ M}\mu$. This

<!-- [Vol. 4B | Book Page 290 | PDF Page 310] -->
<a id="page-290"></a>

remarkable improvement was achieved by adding only $m^2 - m$ new variables and $3m^2 - 2m$ new clauses to the original $m^2 + m$ variables and $(m + 1) + (m^3 + m^2)/2$ clauses of (106) and (107). (Moreover, the reasoning that justifies (182) doesn't "cheat" by invoking the mathematical pigeonhole principle behind the scenes.)

Actually that's not all. The theory of columnwise symmetry (see exercise 498) also tells us that we're allowed to add the $\binom{m}{2}$ simple binary clauses
$$
(x_{(j-1)j} \vee \bar{x}_{(j-1)k}) \quad \text{for } 1 \le j < k \le m \tag{183}
$$
to (106) and (107), instead of (182). This principle is rather weak in general; but it turns out to be ideally suited to pigeons: It reduces the running time for $m = 100$ to just 21 megamems, although it needs no auxiliary variables whatsoever!

Of course the status of (106)–(107) has never been in doubt. Those clauses serve merely as training wheels because of their simplicity; they illustrate the fact that many symmetry-breaking strategies exist. Let's turn now to a more interesting problem, which has essentially the same symmetries, but with the roles of pigeons and holes played by "points" and "lines" instead. Consider a set of $m$ points and $n$ lines, where each line is a subset of points; we will require that no two points appear together in more than one line. (Equivalently, no two lines may intersect in more than one point.) Such a configuration may be called *quad-free*, because it is equivalent to an $m \times n$ binary matrix $(x_{ij})$ that contains no "quad," namely no $2 \times 2$ submatrix of 1s; element $x_{ij}$ means that point $i$ belongs to line $j$. Quad-free matrices are obviously characterized by $\binom{m}{2}\binom{n}{2}$ clauses,
$$
(\bar{x}_{ij} \vee \bar{x}_{ij'} \vee \bar{x}_{i'j} \vee \bar{x}_{i'j'}), \quad \text{for } 1 \le i < i' \le m \text{ and } 1 \le j < j' \le n. \tag{184}
$$

What is the maximum number of 1s in an $m \times n$ quad-free matrix? [This question, when $m = n$, was posed by K. Zarankiewicz, *Colloquium Mathematicæ* **2** (1951), 301, who also considered how to avoid more general submatrices of 1s.] Let's call that value $Z(m, n) - 1$; then $Z(m, n)$ is the smallest $r$ such that every $m \times n$ matrix with $r$ nonzero entries contains a quad.

We've actually encountered examples of this problem before, but in a disguised form. For example (see exercise 448), a Steiner triple system on $v$ objects exists if and only if $v$ is odd and there is a quad-free matrix with $m = v$, $n = v(v - 1)/6$, and $r = v(v - 1)/2$. Other combinatorial block designs have similar characterizations.

Table 5 shows the values of $Z(m, n)$ for small cases. These values were discovered by delicate combinatorial reasoning, without computer assistance; so it's instructive to see how well a SAT solver can compete against real intelligence.

The first interesting case occurs when $m = n = 8$: One can place 24 markers on a chessboard without forming a quad, but $Z(8, 8) = 25$ markers is too many. If we simply add the cardinality constraints $\sum_{i=1}^m \sum_{j=1}^n x_{ij} \ge r$ to (184), Algorithm C will quickly find a solution when $m = n = 8$ and $r = 24$. But it bogs down when $r = 25$, requiring about 10 teramems to show unsatisfiability.

Fortunately we can take advantage of $m!\,n!$ symmetries, which permute rows and columns without affecting quads. Exercise 495 shows that those symmetries

<!-- [Vol. 4B | Book Page 291 | PDF Page 311] -->
<a id="page-291"></a>

### Table 5
$Z(m, n)$, THE MINIMUM NUMBER OF 1S WITH (184) UNSATISFIABLE

| | $n=2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ | $19$ | $20$ | $21$ | $22$ | $23$ | $24$ | $25$ | $26$ | $27$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $m=2$: | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 |
| $m=3$: | 5 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 |
| $m=4$: | 6 | 8 | 10 | 11 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 |
| $m=5$: | 7 | 9 | 11 | 13 | 15 | 16 | 18 | 19 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 |
| $m=6$: | 8 | 10 | 13 | 15 | 17 | 19 | 20 | 22 | 23 | 25 | 26 | 28 | 29 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 |
| $m=7$: | 9 | 11 | 14 | 16 | 19 | 22 | 23 | 25 | 26 | 28 | 29 | 31 | 32 | 34 | 35 | 37 | 38 | 40 | 41 | 43 | 44 | 45 | 46 | 47 | 48 | 49 |
| $m=8$: | 10 | 12 | 15 | 18 | 20 | 23 | 25 | 27 | 29 | 31 | 33 | 34 | 36 | 37 | 39 | 40 | 42 | 43 | 45 | 46 | 48 | 49 | 51 | 52 | 54 | 55 |
| $m=9$: | 11 | 13 | 16 | 19 | 22 | 25 | 27 | 30 | 32 | 34 | 37 | 38 | 40 | 41 | 43 | 44 | 46 | 47 | 49 | 50 | 52 | 53 | 55 | 56 | 58 | 59 |
| $m=10$: | 12 | 14 | 17 | 21 | 23 | 26 | 29 | 32 | 35 | 37 | 40 | 41 | 43 | 45 | 47 | 48 | 50 | 52 | 53 | 55 | 56 | 58 | 59 | 61 | 62 | 64 |
| $m=11$: | 13 | 15 | 18 | 22 | 25 | 28 | 31 | 34 | 37 | 40 | 43 | 45 | 46 | 48 | 51 | 52 | 54 | 56 | 58 | 60 | 61 | 63 | 64 | 66 | 67 | 69 |
| $m=12$: | 14 | 16 | 19 | 23 | 26 | 29 | 33 | 37 | 40 | 43 | 46 | 49 | 50 | 52 | 54 | 56 | 58 | 61 | 62 | 64 | 66 | 67 | 69 | 71 | 73 | 74 |
| $m=13$: | 15 | 17 | 20 | 24 | 28 | 31 | 34 | 38 | 41 | 45 | 49 | 53 | 54 | 56 | 58 | 60 | 62 | 65 | 67 | 68 | 80 | 72 | 74 | 76 | 79 | 80 |
| $m=14$: | 16 | 18 | 21 | 25 | 29 | 32 | 36 | 40 | 43 | 46 | 50 | 54 | 57 | 59 | 61 | 64 | 66 | 69 | 71 | 73 | 74 | 76 | 79 | 81 | 83 | 85 |
| $m=15$: | 17 | 19 | 22 | 26 | 31 | 34 | 37 | 41 | 45 | 48 | 52 | 56 | 59 | 62 | 65 | 68 | 70 | 73 | 76 | 78 | 79 | 81 | 83 | 86 | 87 | 89 |
| $m=16$: | 18 | 20 | 23 | 27 | 32 | 35 | 39 | 43 | 47 | 51 | 54 | 58 | 61 | 65 | 68 | 71 | 74 | 77 | 81 | 82 | 84 | 86 | 88 | 91 | 92 | 94 |

[*References:* R. K. Guy, in *Theory of Graphs*, Tihany 1966, edited by Erdős and Katona (Academic Press, 1968), 119–150; R. J. Nowakowski, Ph.D. thesis (Univ. of Calgary, 1978), 202.]

allow us to add the lexicographic constraints
$$
\begin{aligned}
x_{i1} x_{i2} \ldots x_{in} &\ge x_{(i+1)1} x_{(i+1)2} \ldots x_{(i+1)n}, \quad \text{for } 1 \le i < m; \tag{185} \\
x_{1j} x_{2j} \ldots x_{mj} &\ge x_{1(j+1)} x_{2(j+1)} \ldots x_{m(j+1)}, \quad \text{for } 1 \le j < n. \tag{186}
\end{aligned}
$$
(Increasing order, with '$\le$' in place of '$\ge$', could also have been used, but decreasing order turns out to be better; see exercise 497.) The running time to prove unsatisfiability when $r = 25$ now decreases dramatically, to only about 50 megamems. And it falls to $48\text{ M}\mu$ if the lexicographic constraints are shortened to consider only the leading 4 elements of a row or column, instead of testing all 8.

The constraints of (185) and (186) are useful in satisfiable problems too—not in the easy case $m = n = 8$, when they aren't necessary, but for example in the case $m = n = 13$ when $r = 52$: Then they lead Algorithm C to a solution after about 200 gigamems, while it needs more than 18 teramems to find a solution without such help. (See exercise 449.)

### Satisfiability-preserving maps

Let's proceed now to the promised theory of symmetry breaking. In fact, we will do more: Symmetry is about *permutations* that preserve structural properties, but we will consider arbitrary *mappings* instead. Mappings are more general than permutations, because they needn't be invertible. If $x = x_1 \ldots x_n$ is any potential solution to a satisfiability problem, our theory is based on transformations $\tau$ that map $x \mapsto x\tau = x'_1 \ldots x'_n$, where $x\tau$ is required to be a solution whenever $x$ is a solution.

In other words, if $F$ is a family of clauses on $n$ variables and if $f(x) = [x\text{ satisfies }F]$, then we are interested in all mappings $\tau$ for which $f(x) \le f(x\tau)$. Such a mapping is conventionally called an *endomorphism* of the solutions.\* If an

---
\* This word is a bit of a mouthful. But it's easier to say "endomorphism" than to say "satisfiability-preserving transformation," and you can use it to impress your friends. The term "conditional symmetry" has also been used by several authors in special cases.

<!-- [Vol. 4B | Book Page 292 | PDF Page 312] -->
<a id="page-292"></a>

endomorphism $\tau$ is actually a permutation, it's called an *automorphism*. Thus, if there are $K$ solutions to the problem, out of $N = 2^n$ possibilities, the total number of mappings is $N^N$; the total number of endomorphisms is $K^K N^{N-K}$; and the total number of automorphisms is $K!\,(N - K)!$.

Notice that we don't require $f(x)$ to be exactly equal to $f(x\tau)$. An endomorphism is allowed to map a nonsolution into a solution, and only $K^K (N - K)^{N-K}$ mappings satisfy that stronger property. On the other hand, automorphisms always *do* satisfy $f(x) = f(x\tau)$; see exercise 454.

Here, for instance, is a more-or-less random mapping when $n = 4$:

![Equation (187): Random mapping when n = 4](../../assets/vol4b/eq_7_2_2_2_187.png)
$$
\tag{187}
$$

Exercises 455 and 456 discuss potential endomorphisms of this mapping.

In general there will be one or more *cycles*, and every element of a cycle is the root of an oriented tree that leads to it. For example, the cycles of (187) are $(0011)$, $(1010\ 0101\ 0110)$, and $(1000)$.

Several different endomorphisms $\tau_1$, $\tau_2$, $\ldots$, $\tau_p$ are often known. In such cases it's helpful to imagine the digraph with $2^n$ vertices that has arcs from each vertex $x$ to its successors $x\tau_1$, $x\tau_2$, $\ldots$, $x\tau_p$. This digraph will have one or more *sink components*, which are strongly connected components $Y$ from which there is no escape: If $x \in Y$ then $x\tau_k \in Y$ for $1 \le k \le p$. (In the special case where each $\tau_k$ is an automorphism, the sink components are traditionally called *orbits* of the automorphism group.) When $p = 1$, a sink component is the same as a cycle.

The clauses $F$ are satisfiable if and only if $f(x) = 1$ for at least one $x$. Such an $x$ will lead to at least one sink component $Y$, all of whose elements will satisfy $f(y) = 1$. Thus it suffices to test satisfiability by checking just one element $y$ in every sink component $Y$, to see if $f(y) = 1$.

Let's consider a simple problem based on the "sweep" of an $m \times n$ matrix $X = (x_{ij})$, which is the largest diagonal sum of any $t \times t$ submatrix:
$$
\operatorname{sweep}(X) = \max_{\substack{1 \le i_1 < i_2 < \cdots < i_t \le m \\ 1 \le j_1 < j_2 < \cdots < j_t \le n}} (x_{i_1 j_1} + x_{i_2 j_2} + \cdots + x_{i_t j_t}). \tag{188}
$$
When $X$ is binary, $\operatorname{sweep}(X)$ is the length of the longest downward-and-rightward path that passes through its 1s. We can use satisfiability to decide whether such a matrix exists having $\operatorname{sweep}(X) \le k$ and $\sum_{i=1}^m \sum_{j=1}^n x_{ij} \ge r$, given $m$, $n$, $k$, and $r$; suitable clauses are exhibited in exercise 460. A solution with $m = n = 10$, $k = 3$, and $r = 51$ appears at the right: It has 51 1s, but no four of them lie in a monotonic southeasterly path.

```text
0000111111
0000100011
0000100111
0001101101
0111111001
1111100001
1010000011
1010000010
1110111110
1111100000
```

This problem has $2^{mn}$ candidate matrices $X$, and experiments with small $m$ and $n$ suggest several endomorphisms that can be applied to such candidates without increasing the sweep.
- $\tau_1$: If $x_{ij} = 1$ and $x_{i(j+1)} = 0$, and if $x_{i'j} = 0$ for $1 \le i' < i$, we can set $x_{ij} \leftarrow 0$ and $x_{i(j+1)} \leftarrow 1$.
- $\tau_2$: If $x_{ij} = 1$ and $x_{(i+1)j} = 0$, and if $x_{ij'} = 0$ for $1 \le j' < j$, we can set $x_{ij} \leftarrow 0$ and $x_{(i+1)j} \leftarrow 1$.

<!-- [Vol. 4B | Book Page 293 | PDF Page 313] -->
<a id="page-293"></a>

- $\tau_3$: If the $2 \times 2$ submatrix in rows $\{i, i + 1\}$ and columns $\{j, j + 1\}$ is $\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}$, we can change it to $\begin{smallmatrix} 0 & 1 \\ 1 & 1 \end{smallmatrix}$.

These transformations are justified in exercise 462. They're sometimes applicable for several different $i$ and $j$; for instance, $\tau_3$ could be used to change any of eight different $2 \times 2$ submatrices in the example solution. In such cases we make an arbitrary decision, by choosing (say) the lexicographically smallest possible $i$ and $j$.

The clauses that encode this problem have auxiliary variables besides $x_{ij}$; but we can ignore the auxiliary variables when reasoning about endomorphisms.

Each of these endomorphisms either leaves $X$ unchanged or replaces it by a lexicographically *smaller* matrix. *Therefore the sink components of $\{\tau_1, \tau_2, \tau_3\}$ consist of the matrices $X$ that are fixed points of all three transformations.* Hence we're allowed to append additional clauses, stating that neither $\tau_1$ nor $\tau_2$ nor $\tau_3$ is applicable. For instance, transformation $\tau_3$ is ruled out by the clauses
$$
\bigwedge_{i=1}^{m-1} \bigwedge_{j=1}^{n-1} (\bar{x}_{ij} \vee \bar{x}_{i(j+1)} \vee \bar{x}_{(i+1)j} \vee x_{(i+1)(j+1)}), \tag{189}
$$
which state that the submatrix $\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}$ doesn't appear. The clauses for $\tau_1$ and $\tau_2$ are only a bit more complicated (see exercise 461).

These additional clauses give interesting answers in satisfiable instances, although they aren't really helpful running-time-wise. On the other hand, they're spectacularly successful when the problem is *un*satisfiable.

For example, we can show, without endomorphisms, that the case $m = n = 10$, $k = 3$, $r = 52$ is impossible, and hence that any solution for $r = 51$ is optimum; Algorithm C proves this after about 16 gigamems of work. Adding the clauses for $\tau_1$ and $\tau_2$, but not $\tau_3$, increases the running time to $23\text{ G}\mu$; on the other hand the clauses for $\tau_3$ without $\tau_1$ or $\tau_2$ reduce it to $6\text{ G}\mu$. When we use all three endomorphisms simultaneously, however, the running time to prove unsatisfiability goes down to just 3.5 *mega*mems, a speedup of more than 4500.

Even better is the fact that the fixed points of $\{\tau_1, \tau_2, \tau_3\}$ actually have an extremely simple form—see exercise 463—from which we can readily determine the answer by hand, without running the machine at all! Computer experiments have helped us to guess this result; but once we've proved it, we've solved infinitely many cases in one fell swoop. Theory and practice are synergistic.

Another interesting example arises when we want to test whether or not a given graph has a *perfect matching*, which is a set of nonoverlapping edges that exactly touch each vertex. We'll discuss beautiful, efficient algorithms for this problem in Sections 7.5.1 and 7.5.5; but it's interesting to see how well a simple-minded SAT solver can compete with those methods.

Perfect matching is readily expressible as a SAT problem whose variables are called '$uv$', one for each edge $u \mathrel{\text{---}} v$. Variables '$uv$' and '$vu$' are identical. Whenever the graph contains a 4-cycle $v_0 \mathrel{\text{---}} v_1 \mathrel{\text{---}} v_2 \mathrel{\text{---}} v_3 \mathrel{\text{---}} v_0$, we might include two of its edges $\{v_0 v_1, v_2 v_3\}$ in the matching; but we could equally well have included $\{v_1 v_2, v_3 v_0\}$ instead. Thus there's an endomorphism that says, "If $v_0 v_1 = v_2 v_3 = 1$ (hence $v_1 v_2 = v_3 v_0 = 0$), set $v_0 v_1 \leftarrow v_2 v_3 \leftarrow 0$ and $v_1 v_2 \leftarrow v_3 v_0 \leftarrow 1$."

<!-- [Vol. 4B | Book Page 294 | PDF Page 314] -->
<a id="page-294"></a>

And we can carry this idea further: Let the edges be totally ordered in some arbitrary fashion, and for each edge $uv$ consider all 4-cycles in which $uv$ is the largest edge. In other words, we consider all cycles of the form $u \mathrel{\text{---}} v \mathrel{\text{---}} u' \mathrel{\text{---}} v' \mathrel{\text{---}} u$ in which $vu'$, $u'v'$, $v'u$ all precede $uv$ in the ordering. If any such cycles exist, choose one of them arbitrarily, and let $\tau_{uv}$ be one of two endomorphisms:
$$
\begin{aligned}
\tau_{uv}^-&:\ \text{"If } uv = u'v' = 1\text{, set } uv \leftarrow u'v' \leftarrow 0 \text{ and } vu' \leftarrow v'u \leftarrow 1\text{."} \\
\tau_{uv}^+&:\ \text{"If } vu' = v'u = 1\text{, set } uv \leftarrow u'v' \leftarrow 1 \text{ and } vu' \leftarrow v'u \leftarrow 0\text{."}
\end{aligned}
$$
Either $\tau_{uv}^-$ or $\tau_{uv}^+$ is stipulated, for each $uv$. Exercise 465 proves that a perfect matching is in the sink component of any such family of endomorphisms if and only if it is fixed by all of them. Therefore we need only search for fixed points.

For example, consider the problem of covering an $m \times n$ board with dominoes. This is the problem of finding a perfect matching on the grid graph $P_m \mathbin{\square} P_n$. The graph has $mn$ vertices $(i, j)$, with $m(n - 1)$ "horizontal" edges $h_{ij}$ from $(i, j)$ to $(i, j + 1)$ and $(m - 1)n$ "vertical" edges $v_{ij}$ from $(i, j)$ to $(i + 1, j)$. It has exactly $(m - 1)(n - 1)$ 4-cycles; and if we number the edges from left to right, no two 4-cycles have the same largest edge. Therefore we can construct $(m - 1)(n - 1)$ endomorphisms, in each of which we're free to decide whether to allow a particular cycle to be filled by two horizontal dominoes or by two vertical ones.

Let's stipulate that $h_{ij}$ and $h_{(i+1)j}$ are allowed together only when $i + j$ is odd; $v_{ij}$ and $v_{i(j+1)}$ are allowed together only when $i + j$ is even. The nine endomorphisms when $m = n = 4$ are then

![Equation (190): Nine endomorphisms for 4x4 domino coverings](../../assets/vol4b/eq_7_2_2_2_190.png)
$$
\tag{190}
$$

And it's not difficult to see that only *one* $4 \times 4$ domino covering is fixed by all nine. Indeed (exercise 466), the solution turns out to be unique for *all* $m$ and $n$.

The famous problem of the "mutilated chessboard" asks for a domino covering when two opposite corner cells have been removed. This problem is unsatisfiable when $m$ and $n$ are both even, by exercise 7.1.4–213. But a SAT solver can't discover this fact quickly from the clauses alone, because there are many ways to get quite close to a solution; see the discussion following 7.1.4–(130). [S. Dantchev and S. Riis, in *FOCS* **42** (2001), 220–229, have proved in fact that every resolution refutation of these clauses requires $2^{\Omega(n)}$ steps.]

When Algorithm C is presented with mutilated boards of sizes $6 \times 6$, $8 \times 8$, $10 \times 10$, $\ldots$, $16 \times 16$, it needs respectively about $55\text{ K}\mu$, $1.4\text{ M}\mu$, $31\text{ M}\mu$, $668\text{ M}\mu$, $16.5\text{ G}\mu$, and $.91\text{ T}\mu$ (that's *tera*mems) to prove unsatisfiability. The even-odd endomorphisms typified by (190) come to our rescue, however: They narrow the search space spectacularly, reducing the respective running times to only $15\text{ K}\mu$, $60\text{ K}\mu$, $135\text{ K}\mu$, $250\text{ K}\mu$, $470\text{ K}\mu$, $690\text{ K}\mu$ (that's *kilo*mems). They even can verify the unsatisfiability of a mutilated $256 \times 256$ domino cover after fewer than $4.2\text{ G}\mu$ of calculation, exhibiting a growth rate of roughly $O(n^3)$.

<!-- [Vol. 4B | Book Page 295 | PDF Page 315] -->
<a id="page-295"></a>

Endomorphisms can also speed up SAT solving in another important way:

**Theorem E.** *Let $p_1 p_2 \ldots p_n$ be any permutation of $\{1, 2, \ldots, n\}$. If the Boolean function $f(x_1, x_2, \ldots, x_n)$ is satisfiable, then it has a solution such that $x_{p_1} x_{p_2} \ldots x_{p_n}$ is lexicographically less than or equal to $x'_{p_1} x'_{p_2} \ldots x'_{p_n}$ for every endomorphism of $f$ that takes $x_1 x_2 \ldots x_n \mapsto x'_1 x'_2 \ldots x'_n$.*

*Proof.* The lexicographically smallest solution of $f$ has this property. $\blacksquare$

Maybe we shouldn't call this a "theorem"; it's an obvious consequence of the fact that endomorphisms always map solutions into solutions. But it deserves to be remembered and placed on some sort of pedestal, because we will see that it has many useful applications.

Theorem E is extremely good news, at least potentially, because every Boolean function has a *huge* number of endomorphisms. (See exercise 457.) On the other hand, there's a catch: We almost never *know* any of those endomorphisms until after we've solved the problem! Still, whenever we *do* happen to know one of the zillions of nontrivial endomorphisms that exist, we're allowed to add clauses that narrow the search. There's always a "lex-leader" solution that satisfies $x_1 x_2 \ldots x_n \le x'_1 x'_2 \ldots x'_n$, if there's any solution at all.

A second difficulty that takes some of the shine away from Theorem E is the fact that most endomorphisms are too complicated to express neatly as clauses. What we really want is an endomorphism that's nice and simple, so that lexicographic ordering is equally simple.

Fortunately, such endomorphisms are often available; in fact, they're usually *automorphisms*—symmetries of the problem—defined by *signed permutations* of the variables. A signed permutation represents the operation of permuting variables and/or complementing them; for example, the signed permutation '$\bar{4} 1 3 \bar{2}$' stands for the mapping $(x_1, x_2, x_3, x_4) \mapsto (x_{\bar{4}}, x_1, x_3, x_{\bar{2}}) = (\bar{x}_4, x_1, x_3, \bar{x}_2)$. This operation transforms the states in a much more regular way than (187):

![Equation (191): State transformation under signed permutation](../../assets/vol4b/eq_7_2_2_2_191.png)
$$
\tag{191}
$$

If $\sigma$ takes the literal $u$ into $v$, we write $u\sigma = v$; and in such cases $\sigma$ also takes $\bar{u}$ into $\bar{v}$. Thus we always have $\bar{u}\sigma = \overline{u\sigma}$. We also write $x\sigma$ for the result of applying $\sigma$ to a sequence $x$ of literals; for example, $(x_1, x_2, x_3, x_4)\sigma = (\bar{x}_4, x_1, x_3, \bar{x}_2)$. This mapping is a symmetry or automorphism of $f(x)$ if and only if $f(x) = f(x\sigma)$ for all $x$. Exercises 474 and 475 discuss basic properties of such symmetries; see also exercise 7.2.1.2–20.

Notice that a signed permutation can be regarded as an unsigned permutation of the $2n$ literals $\{x_1, \ldots, x_n, \bar{x}_1, \ldots, \bar{x}_n\}$, and as such it can be written as a product of cycles. For instance, the symmetry $\bar{4} 1 3 \bar{2}$ corresponds to the cycles $(1 \bar{4} 2)(\bar{1} 4 \bar{2})(3)(\bar{3})$. We can multiply signed permutations by multiplying these cycles in the normal way, just as in Section 1.3.3.

The product $\sigma\tau$ of two symmetries $\sigma$ and $\tau$ is always a symmetry. Thus in particular, if $\sigma$ is any symmetry, so are its powers $\sigma^2$, $\sigma^3$, etc. We say that $\sigma$ has order $r$ if $\sigma$, $\sigma^2$, $\ldots$, $\sigma^r$ are distinct and $\sigma^r$ is the identity. A signed permutation

<!-- [Vol. 4B | Book Page 296 | PDF Page 316] -->
<a id="page-296"></a>

of order 1 or 2 is called a *signed involution*; this important special case arises if and only if $\sigma$ is its own inverse ($\sigma^2 = 1$).

It's clearly easier to work with permutations of $2n$ literals than to work with permutations of $2^n$ states $x_1 \ldots x_n$. The main advantage of a signed permutation $\sigma$ is that we can test whether or not $\sigma$ preserves the family $F$ of clauses in a satisfiability problem. If it does, we can be sure that $\sigma$ also is an automorphism when it acts on all $2^n$ states. (See exercise 492.)

Let's go back to the example *waerden*$(3, 10; 97)$ that we've often discussed above. These clauses have an obvious symmetry, which takes $x_1 x_2 \ldots x_{97} \mapsto x_{97} x_{96} \ldots x_1$. If we don't break this symmetry, Algorithm C typically verifies unsatisfiability after about $530\text{ M}\mu$ of computation. Now Theorem E tells us that we can also assert that $x_1 x_2 x_3 \le x_{97} x_{96} x_{95}$, say; but that symmetry-breaker doesn't really help at all, because $x_1$ has very little influence on $x_{97}$. Fortunately, however, Theorem E allows us to choose *any* permutation $p_1 p_2 \ldots p_n$ on which to base lexicographic comparisons. For example, we can assert that $x_{48} x_{47} x_{46} \ldots \le x_{50} x_{51} x_{52} \ldots$—provided that we don't *also* require $x_1 x_2 x_3 \ldots \le x_{97} x_{96} x_{95} \ldots\,$. (One fixed global ordering must be used, but the endomorphs can be arbitrary.)

Even the simple assertion that $x_{48} \le x_{50}$, which is the clause '$\overline{48}\ 50$', cuts the running time down to about $410\text{ M}\mu$, because this new clause combines nicely with the existing clauses $46\ 48\ 50$, $48\ 49\ 50$, $48\ 50\ 52$ to yield the helpful binary clauses $46\ 50$, $49\ 50$, $50\ 52$. If we go further and assert that $x_{48} x_{47} \le x_{50} x_{51}$, the running time improves to $345\text{ M}\mu$. And the next steps $x_{48} x_{47} x_{46} \le x_{50} x_{51} x_{52}$, $\ldots$, $x_{48} x_{47} x_{46} x_{45} x_{44} x_{43} \le x_{50} x_{51} x_{52} x_{53} x_{54} x_{55}$ take us down to $290\text{ M}\mu$, then $260\text{ M}\mu$, $235\text{ M}\mu$, $220\text{ M}\mu$; we've saved more than half of the running time by exploiting a single reflection symmetry! Only 16 simple additional clauses, namely
$$
\overline{48}\ 50,\; \overline{48}\ a_1,\; 50\ a_1,\; \overline{47}\ 51\ \bar{a}_1,\; \overline{47}\ a_2\ \bar{a}_1,\; 51\ a_2\ \bar{a}_1,\; \overline{46}\ 52\ \bar{a}_2,\; \ldots,\; \overline{43}\ 55\ \bar{a}_5
$$
are needed to get this speedup, using the efficient encoding of lex order in (169).

Of course all good things come to an end, and we've now reached the point of diminishing returns: Further clauses to assert that $x_{48} x_{47} \ldots x_{42} \le x_{50} x_{51} \ldots x_{56}$ in the *waerden*$(3, 10; 97)$ problem turn out to be counterproductive.

A wonderful simplification occurs when a symmetry $\sigma$ is a signed involution that has comparatively few 2-cycles. Suppose, for example, that $\sigma = 5 \bar{3} \bar{2} 4 1 \bar{6} \bar{9} \bar{8} \bar{7}$; in cycle form this is $(1 5)(\bar{1} \bar{5})(2 \bar{3})(\bar{2} 3)(4)(\bar{4})(6 \bar{6})(7 \bar{9})(\bar{7} 9)(8 \bar{8})$. Then the lexicographic relation $x = x_1 \ldots x_9 \le x'_1 \ldots x'_9 = x\sigma$ holds if and only if $x_1 x_2 x_6 \le x_5 \bar{x}_3 \bar{x}_6$. The reason is clear, once we look closer (see F. A. Aloul, A. Ramani, I. L. Markov, and K. A. Sakallah, *IEEE Trans.* **CAD-22** (2003), 1117–1137, §III.C): The relation $x_1 \ldots x_9 \le x'_1 \ldots x'_9$ means, in this case, "$x_1 \le x_5$; if $x_1 = x_5$ then $x_2 \le \bar{x}_3$; if $x_1 = x_5$ and $x_2 = \bar{x}_3$ then $x_3 \le \bar{x}_2$; if $x_1 = x_5$, $x_2 = \bar{x}_3$, and $x_3 = \bar{x}_2$ then $x_4 \le x_4$; if $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, and $x_4 = x_4$ then $x_5 \le x_1$; if $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, $x_4 = x_4$, and $x_5 = x_1$ then $x_6 \le \bar{x}_6$; if $x_1 = x_5$, $x_2 = \bar{x}_3$, $x_3 = \bar{x}_2$, $x_4 = x_4$, $x_5 = x_1$, and $x_6 = \bar{x}_6$ then we're done for." With this expanded description the simplifications are obvious.

In general this reasoning allows us to improve Theorem E as follows:

<!-- [Vol. 4B | Book Page 297 | PDF Page 317] -->
<a id="page-297"></a>

**Corollary E.** *Let $p_1 p_2 \ldots p_n$ be any permutation of $\{1, 2, \ldots, n\}$. For every signed involution $\sigma$ that is a symmetry of clauses $F$, we can write $\sigma$ in cycle form*
$$
(p_{i_1}\ \pm p_{j_1})(\bar{p}_{i_1}\ \mp p_{j_1})(p_{i_2}\ \pm p_{j_2})(\bar{p}_{i_2}\ \mp p_{j_2}) \ldots (p_{i_t}\ \pm p_{j_t})(\bar{p}_{i_t}\ \mp p_{j_t}) \tag{192}
$$
*with $i_1 \le j_1$, $i_2 \le j_2$, $\ldots$, $i_t \le j_t$, $i_1 < i_2 < \cdots < i_t$, and with $(\bar{p}_{i_k}\ \mp p_{j_k})$ omitted when $i_k = j_k$; and we're allowed to append clauses to $F$ that assert the lexicographic relation $x_{p_{i_1}} x_{p_{i_2}} \ldots x_{p_{i_q}} \le x_{\pm p_{j_1}} x_{\pm p_{j_2}} \ldots x_{\pm p_{j_q}}$, where $q = t$ or $q$ is the smallest $k$ with $i_k = j_k$.* $\blacksquare$

In the common case when $\sigma$ is an ordinary signless involution, all of the signs can be eliminated here; we simply assert that $x_{p_{i_1}} \ldots x_{p_{i_t}} \le x_{p_{j_1}} \ldots x_{p_{j_t}}$.

This involution principle justifies all of the symmetry-breaking techniques that we used above in the pigeonhole and quad-free matrix problems. See, for example, the details discussed in exercise 495.

The idea of breaking symmetry by appending clauses was pioneered by J.-F. Puget [*LNCS* **689** (1993), 350–361], then by J. Crawford, M. Ginsberg, E. Luks, and A. Roy [*Int. Conf. Knowledge Representation and Reasoning* **5** (1998), 148–159], who considered unsigned permutations only. They also attempted to discover symmetries algorithmically from the clauses that were given as input. Experience has shown, however, that useful symmetries can almost always be better supplied by a person who understands the structure of the underlying problem.

Indeed, symmetries are often "semantic" rather than "syntactic." That is, they are symmetries of the underlying Boolean function, but not of the clauses themselves. In the Zarankiewicz problem about quad-free matrices, for example, we appended efficient cardinality clauses to ensure that $\sum x_{ij} \ge r$; that condition is symmetric under row and column swaps, but the clauses are not.

In this connection it may also be helpful to mention the *monkey wrench principle*: All of the techniques by which we've proved quickly that the pigeonhole clauses are unsatisfiable would have been useless if there had been one more clause such as $(x_{01} \vee x_{11} \vee \bar{x}_{22})$; that clause would have destroyed the symmetry!

We conclude that we're allowed to *remove* clauses from $F$ until reaching a subset of clauses $F_0$ for which symmetry-breakers $S$ can be added. If $F = F_0 \cup F_1$, and if $F_0$ is satisfiable $\iff F_0 \cup S$ is satisfiable, then $F_0 \cup S \vdash \epsilon \implies F \vdash \epsilon$.

### One hundred test cases

And now—ta da!—let's get to the climax of this long story, by looking at how our SAT solvers perform when presented with 100 moderately challenging instances of the satisfiability problem. The 100 sets of clauses summarized on the next two pages come from a cornucopia of different applications, many of which were discussed near the beginning of this section, while others appear in the exercises below.

Every test case has a code name, consisting of a letter and a digit. Table 6 characterizes each problem and also shows exactly how many variables, clauses, and total literals are involved. For example, the description of problem A1 ends with '${}_{2043|\underline{24772}|55195|\text{U}}$'; this means that A1 consists of 24772 clauses on 2043 variables, having 55195 literals altogether, and those clauses are unsatisfiable. Furthermore, since '24772' is underlined, all of A1's clauses have length 3 or less.

<!-- [Vol. 4B | Book Page 298 | PDF Page 318] -->
<a id="page-298"></a>

### Table 6
CAPSULE SUMMARIES OF THE HUNDRED TEST CASES

- **A1.** Find $x = x_1 x_2 \ldots x_{99}$ with $\nu x = 27$ and no three equally spaced 1s. (See exercise 31.) $\hfill {}_{2043|\underline{24772}|55195|\text{U}}$
- **A2.** Like A1, but $x_1 x_2 \ldots x_{100}$. $\hfill {}_{2071|\underline{25197}|56147|\text{S}}$
- **B1.** Cover a mutilated $10 \times 10$ board with 49 dominoes, *without* using extra clauses to break symmetry. $\hfill {}_{176|572|1300|\text{U}}$
- **B2.** Like B1, but a $12 \times 12$ board with 71 dominoes. $\hfill {}_{260|856|1948|\text{U}}$
- **C1.** Find an 8-step Boolean chain that computes $(z_2 z_1 z_0)_2 = x_1 + x_2 + x_3 + x_4$. (See exercise 479(a).) $\hfill {}_{384|16944|66336|\text{U}}$
- **C2.** Find a 7-step Boolean chain that computes the modified full adder functions $z_1$, $z_2$, $z_3$ in exercise 481(b). $\hfill {}_{469|26637|100063|\text{U}}$
- **C3.** Like C2, but with 8 steps. $\hfill {}_{572|33675|134868|\text{S}}$
- **C4.** Find a 9-step Boolean chain that computes $z_l$ and $z_r$ in the mod-3 addition problem of exercise 480(b). $\hfill {}_{678|45098|183834|\text{S}}$
- **C5.** Connect `A` to `A`, $\ldots$, `J` to `J` in Dudeney's puzzle of exercise 392, (*iv*). $\hfill {}_{1980|22518|70356|\text{U}}$
- **C6.** Like C5, but move the `J` in row 8 from column 4 to column 5. $\hfill {}_{1980|22518|70356|\text{U}}$
- **C7.** Given binary strings $s_1$, $\ldots$, $s_{50}$ of length 200, randomly generated at distances $\le r_j$ from some string $x$, find $x$ (see exercise 502). $\hfill {}_{65719|\underline{577368}|1659623|\text{S}}$
- **C8.** Given binary strings $s_1$, $\ldots$, $s_{40}$ of length 500, inspired by biological data, find a string at distance $\le 42$ from each of them. $\hfill {}_{123540|\underline{909120}|2569360|\text{U}}$
- **C9.** Like C8, but at distance $\le 43$. $\hfill {}_{124100|\underline{926200}|2620160|\text{S}}$
- **D1.** Satisfy *factor\_fifo*$(18, 19, 111111111111)$. (See exercise 41.) $\hfill {}_{1940|\underline{6374}|16498|\text{U}}$
- **D2.** Like D1, but *factor\_lifo*. $\hfill {}_{1940|\underline{6374}|16498|\text{U}}$
- **D3.** Like D1, but $(19, 19, 111111111111)$. $\hfill {}_{2052|\underline{6745}|17461|\text{S}}$
- **D4.** Like D2, but $(19, 19, 111111111111)$. $\hfill {}_{2052|\underline{6745}|17461|\text{S}}$
- **D5.** Solve $(x_1 \ldots x_9)_2 \times (y_1 \ldots y_9)_2 \ne (x_1 \ldots x_9)_2 \times (y_1 \ldots y_9)_2$, with two copies of the *same* Dadda multiplication circuit. $\hfill {}_{864|\underline{2791}|7236|\text{U}}$
- **E0.** Find an Erdős discrepancy pattern $x_1 \ldots x_{500}$ (see exercise 482). $\hfill {}_{1603|\underline{9157}|27469|\text{S}}$
- **E1.** Like E0, but $x_1 \ldots x_{750}$. $\hfill {}_{2556|\underline{14949}|44845|\text{S}}$
- **E2.** Like E0, but $x_1 \ldots x_{1000}$. $\hfill {}_{3546|\underline{21035}|63103|\text{S}}$
- **F1.** Satisfy *fsnark*$(99)$. (See exercise 176.) $\hfill {}_{1782|\underline{4161}|8913|\text{U}}$
- **F2.** Like F1, but without the clauses $(\bar{e}_{1,3} \vee \bar{f}_{99,3}) \wedge (\bar{f}_{1,1} \vee \bar{e}_{2,1})$. $\hfill {}_{1782|\underline{4159}|8909|\text{S}}$
- **G1.** Win Late Binding Solitaire with the "most difficult winnable deal" in answer 486. $\hfill {}_{1242|22617|65593|\text{S}}$
- **G2.** Like G1, but with the most difficult *unwinnable* deal. $\hfill {}_{1242|22612|65588|\text{U}}$
- **G3.** Find a test pattern for the fault "$B_{43}^{43}$ stuck at 0" in *prod*$(16, 32)$. $\hfill {}_{3498|\underline{11337}|29097|\text{S}}$
- **G4.** Like G3, but for the fault "$D_{34}^{13,9}$ stuck at 0." $\hfill {}_{3502|\underline{11349}|29127|\text{S}}$
- **G5.** Find a $7 \times 15$ array $X_0$ leading to $X_3 = \textbf{LIFE}$ as in Fig. 78, having at most 38 live cells. $\hfill {}_{7150|\underline{28508}|71873|\text{U}}$
- **G6.** Like G5, but at most 39 live cells. $\hfill {}_{7152|\underline{28536}|71956|\text{S}}$
- **G7.** Like G5, but $X_4 = \textbf{LIFE}$ and $X_0$ can be arbitrary. $\hfill {}_{8725|\underline{33769}|84041|\text{U}}$
- **G8.** Find a configuration in the Game of Life that proves $f^*(7, 7) = 28$ (see exercise 83). $\hfill {}_{97909|\underline{401836}|1020174|\text{S}}$
- **K0.** Color the $8 \times 8$ queen graph with 8 colors, using the direct encoding (15) and (16), also forcing the colors of all vertices in the top row. $\hfill {}_{512|5896|12168|\text{U}}$
- **K1.** Like K0, but with the exclusion clauses (17) also. $\hfill {}_{512|7688|15752|\text{U}}$
- **K2.** Like K1, but with kernel clauses instead of (17) (see answer 14). $\hfill {}_{512|6408|24328|\text{U}}$
- **K3.** Like K1, but with support clauses instead of (16) (see exercise 399). $\hfill {}_{512|13512|97288|\text{U}}$
- **K4.** Like K1, but using the order encoding for colors. $\hfill {}_{448|6215|21159|\text{U}}$
- **K5.** Like K4, but with the hint clauses (162) appended. $\hfill {}_{448|6299|21663|\text{U}}$
- **K6.** Like K5, but with double clique hints (exercise 396). $\hfill {}_{896|8559|27927|\text{U}}$
- **K7.** Like K1, but with the log encoding of exercise 391(a). $\hfill {}_{2376|\underline{5120}|15312|\text{U}}$
- **K8.** Like K1, but with the log encoding of exercise 391(b). $\hfill {}_{192|5848|34968|\text{U}}$
- **L1.** Satisfy *langford*$(10)$. $\hfill {}_{130|2437|5204|\text{U}}$
- **L2.** Satisfy *langford*$'(10)$. $\hfill {}_{273|1020|2370|\text{U}}$
- **L3.** Satisfy *langford*$(13)$. $\hfill {}_{228|5875|12356|\text{U}}$
- **L4.** Satisfy *langford*$'(13)$. $\hfill {}_{502|1857|4320|\text{U}}$
- **L5.** Satisfy *langford*$(32)$. $\hfill {}_{1472|102922|210068|\text{S}}$
- **L6.** Satisfy *langford*$'(32)$. $\hfill {}_{3512|12768|29760|\text{S}}$
- **L7.** Satisfy *langford*$(64)$. $\hfill {}_{6016|869650|1756964|\text{S}}$
- **L8.** Satisfy *langford*$'(64)$. $\hfill {}_{14704|53184|124032|\text{S}}$
- **M1.** Color the McGregor graph of order 10 (Fig. 76) with 4 colors, using one color at most 6 times, via the cardinality constraints (18) and (19). $\hfill {}_{1064|2752|6244|\text{U}}$

<!-- [Vol. 4B | Book Page 299 | PDF Page 319] -->
<a id="page-299"></a>

- **M2.** Like M1, but via (20) and (21). $\hfill {}_{814|2502|5744|\text{U}}$
- **M3.** Like M1, but at most 7 times. $\hfill {}_{1161|2944|6726|\text{S}}$
- **M4.** Like M2, but at most 7 times. $\hfill {}_{864|2647|6226|\text{S}}$
- **M5.** Like M4, but order 16 and at most 11 times. $\hfill {}_{2256|7801|18756|\text{U}}$
- **M6.** Like M5, but at most 12 times. $\hfill {}_{2288|8080|19564|\text{S}}$
- **M7.** Color the McGregor graph of order 9 with 4 colors, and with at least 18 regions doubly colored (see exercise 19). $\hfill {}_{952|4539|13875|\text{S}}$
- **M8.** Like M7, but with at least 19 regions. $\hfill {}_{952|4540|13877|\text{U}}$
- **N1.** Place 100 nonattacking queens on a $100 \times 100$ board. $\hfill {}_{10000|1151800|2313400|\text{S}}$
- **O1.** Solve a random open shop scheduling problem with 8 machines and 8 jobs, in 1058 units of time. $\hfill {}_{50846|\underline{557823}|1621693|\text{U}}$
- **O2.** Like O1, but in 1059 units. $\hfill {}_{50901|\underline{558534}|1623771|\text{S}}$
- **P0.** Satisfy (99), (100), and (101) for $m = 20$, thereby exhibiting a poset of size 20 with no maximal element. $\hfill {}_{400|7260|22080|\text{U}}$
- **P1.** Like P0, but with $m = 14$ and using only the clauses of exercise 228. $\hfill {}_{196|\underline{847}|2667|\text{U}}$
- **P2.** Like P0, but with $m = 12$ and using only the clauses of exercise 229. $\hfill {}_{144|\underline{530}|1674|\text{U}}$
- **P3.** Like P2, but omitting the clause $(\bar{x}_{31} \vee \bar{x}_{16} \vee x_{36})$. $\hfill {}_{144|\underline{529}|1671|\text{S}}$
- **P4.** Like P3, but with $m = 20$. $\hfill {}_{400|\underline{2509}|7827|\text{S}}$
- **Q0.** Like K0, but with 9 colors. $\hfill {}_{576|6624|13688|\text{S}}$
- **Q1.** Like K1, but with 9 colors. $\hfill {}_{576|8928|18296|\text{S}}$
- **Q2.** Like K2, but with 9 colors. $\hfill {}_{576|7200|27368|\text{S}}$
- **Q3.** Like K3, but with 9 colors. $\hfill {}_{576|15480|123128|\text{S}}$
- **Q4.** Like K4, but with 9 colors. $\hfill {}_{512|7008|24200|\text{S}}$
- **Q5.** Like K5, but with 9 colors. $\hfill {}_{512|7092|24704|\text{S}}$
- **Q6.** Like K6, but with 9 colors. $\hfill {}_{1024|9672|31864|\text{S}}$
- **Q7.** Like K7, but with 9 colors. $\hfill {}_{3168|\underline{6776}|20800|\text{S}}$
- **Q8.** Like K8, but with 9 colors. $\hfill {}_{256|6776|52832|\text{S}}$
- **Q9.** Like Q8, but with the log encoding of exercise 391(c). $\hfill {}_{256|6584|42256|\text{S}}$
- **R1.** Satisfy *rand*$(3, 1061, 250, 314159)$. $\hfill {}_{250|\underline{1061}|3183|\text{S}}$
- **R2.** Satisfy *rand*$(3, 1062, 250, 314159)$. $\hfill {}_{250|\underline{1062}|3186|\text{U}}$
- **S1.** Find a 4-term disjunctive normal form on $\{x_1, \ldots, x_{20}\}$ that differs from (27) but agrees with it at 108 random training points. $\hfill {}_{356|4229|16596|\text{S}}$
- **S2.** Like S1, but at 109 points. $\hfill {}_{360|4310|16760|\text{U}}$
- **S3.** Find a sorting network on nine elements that begins with the comparators $[1{:}6][2{:}7][3{:}8][4{:}9]$ and finishes in five more parallel rounds. (See exercise 64.) $\hfill {}_{5175|85768|255421|\text{U}}$
- **S4.** Like S3, but in six more rounds. $\hfill {}_{6444|107800|326164|\text{S}}$
- **T1.** Find a $24 \times 100$ tatami tiling that spells '`TATAMI`' as in exercise 118. $\hfill {}_{2874|10527|26112|\text{S}}$
- **T2.** Like T1, but $24 \times 106$ and the '`I`' should have serifs. $\hfill {}_{3048|11177|27724|\text{U}}$
- **T3.** Solve the TAOCP problem of exercise 389 with only 4 knight moves. $\hfill {}_{3752|12069|27548|\text{U}}$
- **T4.** Like T3, but with 5 knight moves. $\hfill {}_{3756|12086|27598|\text{S}}$
- **T5.** Find the pixel in row 5, column 18 of Fig. 80(c), the lexicographically last solution to the Cheshire Tom problem. $\hfill {}_{8837|\underline{39954}|100314|\text{S}}$
- **T6.** Like T5, but column 19. $\hfill {}_{8837|\underline{39955}|100315|\text{U}}$
- **T7.** Solve the run-count extension of the Cheshire Tom problem (see exercise 117). $\hfill {}_{25734|65670|167263|\text{S}}$
- **T8.** Like T7, but find a solution that differs from Fig. 79. $\hfill {}_{25734|65671|167749|\text{U}}$
- **W1.** Satisfy *waerden*$(3, 10; 97)$. $\hfill {}_{97|\underline{2779}|11662|\text{U}}$
- **W2.** Satisfy *waerden*$(3, 13; 159)$. $\hfill {}_{159|\underline{7216}|31398|\text{S}}$
- **W3.** Satisfy *waerden*$(5, 5; 177)$. $\hfill {}_{177|7656|38280|\text{S}}$
- **W4.** Satisfy *waerden*$(5, 5; 178)$. $\hfill {}_{178|7744|38720|\text{U}}$
- **X1.** Prove that the "taking turns" protocol (43) gives mutual exclusion for at least 100 steps. $\hfill {}_{1010|3612|10614|\text{U}}$
- **X2.** Prove that assertions $\Phi$ for the four-bit protocol of exercise 101, analogous to (50), are invariant. $\hfill {}_{129|354|926|\text{U}}$
- **X3.** Prove that Bob won't starve in 36 steps, assuming the $\Phi$ of X2. $\hfill {}_{1652|10552|28971|\text{U}}$
- **X4.** Prove that there's a simple 36-step path with the four-bit protocol, assuming the $\Phi$ of X2. $\hfill {}_{22199|50264|130404|\text{S}}$
- **X5.** Like X4, but 37 steps. $\hfill {}_{23388|52822|137034|\text{U}}$
- **X6.** Like X1, but with Peterson's protocol (49) instead of (43). $\hfill {}_{2218|8020|23222|\text{U}}$
- **X7.** Prove that there's a simple 54-step path with protocol (49). $\hfill {}_{26450|56312|147572|\text{S}}$
- **X8.** Like X7, but 55 steps. $\hfill {}_{27407|58317|152807|\text{U}}$

<!-- [Vol. 4B | Book Page 300 | PDF Page 320] -->
<a id="page-300"></a>

![Fig. 95 (Part 1). Variable interaction graphs for A1, G4, B2, K6, C5.](../../assets/vol4b/fig_7_2_2_2_95a.png)

<!-- [Vol. 4B | Book Page 301 | PDF Page 321] -->
<a id="page-301"></a>

![Fig. 95 (Part 2). The clauses of these test cases bind the variables together in significantly different ways. (Illustrations by Carsten Sinz.)](../../assets/vol4b/fig_7_2_2_2_95b.png)

**Fig. 95.** The clauses of these test cases bind the variables together in significantly different ways. (Illustrations by Carsten Sinz.)

<!-- [Vol. 4B | Book Page 302 | PDF Page 322] -->
<a id="page-302"></a>

Of course we can't distinguish hard problems from easy ones by simply counting variables, clauses, and literals. The great versatility with which clauses can capture logical relationships means that different sets of clauses can lead to wildly different phenomena. Some of this immense variety is indicated in Fig. 95, which depicts ten instructive "variable interaction graphs." Each variable is represented by a ball, and two variables are linked when they appear together in at least one clause. (Some edges are darker than others; see exercise 506. For further examples of such 3D visualizations, presented also in color, see Carsten Sinz, *Journal of Automated Reasoning* **39** (2007), 219–243.)

A single SAT solver cannot be expected to excel on all of the many species of problems. Furthermore, nearly all of the 100 instances in Table 6 are well beyond the capabilities of the simple algorithms that we began with: Algorithms A, B, and D are unable to crack *any* of those test cases without needing more than fifty gigamems of computation, except for the simplest examples—L1, L2, L5, P3, P4, and X2. Algorithm L, the souped-up refinement of Algorithm D, also has a lot of difficulty with most of them. On the other hand, Algorithm C does remarkably well. It polishes off 79 of the given problems in fewer than *ten* $\text{G}\mu$.

Thus the test cases of Table 6 are tough, yet they're within reach. Almost all of them can be solved in say two minutes, at most, with methods known today.

Complete details can be found in the file `SATexamples.tgz` on the author's website, together with many related problems both large and small.

Exactly 50 of these 100 cases are satisfiable. So we're naturally led to wonder whether Algorithm W ("WalkSAT") will handle such cases well. The answer is that Algorithm W sometimes succeeds brilliantly—especially on problems C7, C9, L5, L7, M3, M4, M6, P3, P4, Q0, Q1, R1, S1, where it typically outperforms all the other methods we've discussed. In particular it solved S1 in just $1\text{ M}\mu$, in the author's tests with $N = 50n$ and $p = .4$, compared to $25\text{ M}\mu$ by the next best method, Algorithm C; it won by $15\text{ M}\mu$ versus Algorithm C's $83\text{ M}\mu$ on M3, by $83\text{ M}\mu$ versus Algorithm L's $104\text{ M}\mu$ on Q0, by $95\text{ M}\mu$ versus Algorithm C's $464\text{ M}\mu$ on Q1, and by a whopping $104\text{ M}\mu$ versus Algorithm C's $7036\text{ M}\mu$ on C7. That was a surprise. WalkSAT also was reasonably competitive on problem N1. But in all other cases it was nowhere near the method of choice. Therefore we'll consider only Algorithms L and C in the remainder of this discussion.\*

When does a lookahead algorithm like Algorithm L outperform a clause-learning algorithm like Algorithm C? Figure 96 shows how they compare to each other on our 100 test cases: Each problem is plotted with Algorithm C's running time on the vertical axis and Algorithm L's on the horizontal axis. Thus Algorithm L is the winner for problems that appear above the dotted line. (This dotted line is "wavy" because times aren't drawn to scale: The $k$th fastest running time is shown as $k$ units from the left of the page or from the bottom.)

---
\* There actually are *two* variants of Algorithm L, because the alternative heuristics of exercise 143 must be used for looking ahead when clauses of length 4 or more are present. We could use exercise 143 even when given all-ternary clauses; but experience shows that we'd tend to lose a factor of 2 or more by doing so. Our references to Algorithm L therefore implicitly assume that exercise 143 is being applied only when necessary.

<!-- [Vol. 4B | Book Page 303 | PDF Page 323] -->
<a id="page-303"></a>

![Fig. 96. Comparison of Algorithms C and L on 100 moderately difficult satisfiability problems.](../../assets/vol4b/fig_7_2_2_2_96.png)

**Fig. 96.** Comparison of Algorithms C and L on 100 moderately difficult satisfiability problems.

<!-- [Vol. 4B | Book Page 304 | PDF Page 324] -->
<a id="page-304"></a>

All of these experiments were aborted after $50\text{ G}\mu$, if necessary, since many of these problems could potentially take centuries before running to completion. Thus the test cases for which Algorithm L timed out appear at the right edge of Fig. 96, and the tough cases for Algorithm C appear at the top. Only E2 and X8 were too hard for both algorithms to handle within the specified cutoff time.

Algorithm L is deterministic: It uses no random variables. However, a slight change (see exercise 505) will randomize it, because the inputs can be shuffled as they are in Algorithm C; and we might as well assume that this change has been made. Then both Algorithms L and C have variable running times. They will find solutions or prove unsatisfiability more quickly on some runs than on others, as we've already seen for Algorithm C in Fig. 92.

To compensate for this variability, each of the runtimes reported in Fig. 96 is the *median* of nine independent trials. Figure 97 shows all $9 \times 100$ of the empirical running times obtained with Algorithm C, sorted by their median values. We can see that many of the problems have near-constant behavior; indeed, the ratio $\max/\min$ was less than 2 in 38 of the cases. But 10 cases turned out to be highly erratic in these experiments, with $\max/\min > 100$; problem P4 was actually solved once after only 323 *kilo*mems, while another run lasted 339 *giga*mems!

One might expect satisfiable problems, such as P4, to benefit more from lucky guesses than unsatisfiable problems do; and these experiments strongly support that hypothesis: Of the 21 problems with $\max/\min > 30$, all but P0 are satisfiable, and all 32 of the problems with $\max/\min < 1.7$ are unsatisfiable. One might also expect the mean running time (the arithmetic average) to exceed the median running time, in problems like this—because bad luck can be significantly bad, though hopefully rare. Yet the mean is actually *smaller* than the median in 30 cases, about equally distributed between satisfiable and unsatisfiable.

The median is a nice measure because it is meaningful even in the presence of occasional timeouts. It's also fair, because we are able to achieve the median time, or better, more often than not.

We should point out that input/output has been excluded from these time comparisons. Each satisfiability problem is supposed to appear within a computer's memory as a simple list of clauses, after which the counting of mems actually begins. We include the cost of initializing the data structures and solving the problem, but then we stop counting before actually outputting a solution.

Some of the test cases in Table 6 and Fig. 96 represent different encodings of the same problem. For example, problems K0–K8 all demonstrate that the $8 \times 8$ queen graph can't be colored with 8 colors. Similarly, problems Q0–Q9 all show that 9 colors will suffice. We've already discussed these examples above when considering alternative encodings; and we noted that the best solutions, K6 and Q5, are obtained with an extended order encoding and with Algorithm C. Therefore the fact that Algorithm L beats Algorithm C on problems K0, K1, K2, and K3 is somewhat irrelevant; those problems won't occur in practice.

Problems L5 and L6 compare different ways to handle the at-most-one constraint. L6 is slightly better for Algorithm L, but Algorithm C prefers L5. Similarly, M1 and M2 compare different ways to deal with a more general

<!-- [Vol. 4B | Book Page 305 | PDF Page 325] -->
<a id="page-305"></a>

![Fig. 97. Nine random running times of Algorithm C, sorted by their medians. (Unsatisfiable cases have solid dots or squares; satisfiable cases are hollow.)](../../assets/vol4b/fig_7_2_2_2_97.png)

**Fig. 97.** Nine random running times of Algorithm C, sorted by their medians. (Unsatisfiable cases have solid dots or squares; satisfiable cases are hollow.)

cardinality constraint. Here M2 turns out to be better, although both are quite easy for Algorithm C and difficult for Algorithm L.

We've already noted that Algorithm L shines with respect to random problems such as R1 and R2, and it dominates all competitors even more when unsatisfiable random 3SAT problems get even bigger. Lookahead methods are also successful in *waerden* problems like W1–W4.

Unsatisfiable Langford problems such as L3 and L4 are definitely *bêtes noires* for Algorithm C, although not so bad for Algorithm L. Even the world's fastest CDCL solver, "Treengeling," was unable to refute the clauses of *langford*$(17)$ in 2013 until it had learned 26.7 billion clauses; this process took more than a week, using a cluster of 24 computers working together. By contrast, the backtrack method of exercise 7.2.2–21 was able to prove unsatisfiability after fewer than $4\text{ T}\mu$ of computation—that's about 50 minutes on a single vintage-2013 CPU.

We've now discussed every case where Algorithm L trounces Algorithm C, *except* for D5; and D5 is actually somewhat scandalous! It's an inherently simple problem that hardware designers call a "miter": Imagine two *identical* circuits that compute some function $f(x_1, \ldots, x_n)$, one with gates $g_1$, $\ldots$, $g_m$ and another with corresponding gates $g'_1$, $\ldots$, $g'_m$, all represented as in (24). The problem is to find $x_1 \ldots x_n$ for which the final results $g_m$ and $g'_m$ aren't equal. It's obviously unsatisfiable. Furthermore, there's an obvious way to refute it, by successively learning the clauses $(\bar{g}_1 \vee g'_1)$, $(\bar{g}'_1 \vee g_1)$, $(\bar{g}_2 \vee g'_2)$, $(\bar{g}'_2 \vee g_2)$, etc. In theory, therefore, Algorithm C will almost surely finish in polynomial time (see exercise 386). But in practice, the algorithm won't discover those clauses without quite a lot of flailing around, unless special-purpose techniques are introduced to help it discover isomorphic gates.

<!-- [Vol. 4B | Book Page 306 | PDF Page 326] -->
<a id="page-306"></a>

Thus Algorithm C does have an Achilles heel or two. On the other hand, it is the clear method of choice in the vast majority of our test cases, and we can expect it to be the major workhorse for most of the satisfiability problems that we encounter in daily work. Therefore it behooves us to understand its behavior in some detail, not just to look at its total cost as measured in mems.

### Table 7
ALGORITHM C'S EMPIRICAL BEHAVIOR ON THE HUNDRED TEST CASES

| name | runtime | bytes | cells | nodes | learned | of size | triv | disc | sub | flushes | sat? |
|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|---:|:---:|
| X2 | $0{+}2\text{ M}\mu$ | $57\text{ K}$ | $9\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $32.0 \to 12.0$ | $50\%$ | $6\%$ | $1\%$ | 30 | U |
| K6 | $0{+}2\text{ M}\mu$ | $314\text{ K}$ | $46\text{ K}$ | $1\text{ K}$ | $0\text{ K}$ | $15.8 \to 11.8$ | $22\%$ | $4\%$ | $3\%$ | 6 | U |
| L5 | $1{+}1\text{ M}\mu$ | $1841\text{ K}$ | $210\text{ K}$ | $0\text{ K}$ | $0\text{ K}$ | $146.1 \to 38.4$ | $51\%$ | $23\%$ | $0\%$ | 0 | S |
| P3 | $0{+}2\text{ M}\mu$ | $96\text{ K}$ | $19\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $18.4 \to 12.6$ | $4\%$ | $11\%$ | $1\%$ | 45 | S |
| T1 | $0{+}6\text{ M}\mu$ | $541\text{ K}$ | $35\text{ K}$ | $3\text{ K}$ | $1\text{ K}$ | $7.4 \to 6.8$ | $3\%$ | $2\%$ | $6\%$ | 9 | S |
| T2 | $0{+}7\text{ M}\mu$ | $574\text{ K}$ | $37\text{ K}$ | $4\text{ K}$ | $1\text{ K}$ | $7.2 \to 6.8$ | $1\%$ | $2\%$ | $4\%$ | 6 | U |
| L6 | $0{+}8\text{ M}\mu$ | $672\text{ K}$ | $39\text{ K}$ | $1\text{ K}$ | $0\text{ K}$ | $195.9 \to 67.8$ | $86\%$ | $0\%$ | $0\%$ | 0 | S |
| P0 | $0{+}11\text{ M}\mu$ | $376\text{ K}$ | $81\text{ K}$ | $8\text{ K}$ | $4\text{ K}$ | $17.8 \to 14.7$ | $3\%$ | $10\%$ | $10\%$ | 28 | U |
| K5 | $0{+}13\text{ M}\mu$ | $294\text{ K}$ | $55\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $18.6 \to 12.4$ | $33\%$ | $1\%$ | $1\%$ | 14 | U |
| X1 | $0{+}13\text{ M}\mu$ | $284\text{ K}$ | $38\text{ K}$ | $29\text{ K}$ | $4\text{ K}$ | $6.3 \to 5.8$ | $0\%$ | $3\%$ | $8\%$ | 53 | U |
| M4 | $0{+}24\text{ M}\mu$ | $308\text{ K}$ | $47\text{ K}$ | $6\text{ K}$ | $4\text{ K}$ | $20.5 \to 16.3$ | $14\%$ | $2\%$ | $1\%$ | 3 | S |
| S1 | $0{+}25\text{ M}\mu$ | $366\text{ K}$ | $72\text{ K}$ | $9\text{ K}$ | $4\text{ K}$ | $34.0 \to 26.7$ | $22\%$ | $4\%$ | $1\%$ | 14 | S |
| G4 | $0{+}29\text{ M}\mu$ | $759\text{ K}$ | $76\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $37.1 \to 24.2$ | $26\%$ | $0\%$ | $0\%$ | 1 | S |
| N1 | $16{+}14\text{ M}\mu$ | $19644\text{ K}$ | $2314\text{ K}$ | $41\text{ K}$ | $0\text{ K}$ | $629.3 \to 291.7$ | $44\%$ | $6\%$ | $0\%$ | 15 | S |
| B1 | $0{+}31\text{ M}\mu$ | $251\text{ K}$ | $55\text{ K}$ | $10\text{ K}$ | $7\text{ K}$ | $13.5 \to 11.3$ | $3\%$ | $5\%$ | $4\%$ | 14 | U |
| M2 | $0{+}32\text{ M}\mu$ | $326\text{ K}$ | $53\text{ K}$ | $7\text{ K}$ | $5\text{ K}$ | $18.2 \to 12.8$ | $20\%$ | $1\%$ | $1\%$ | 6 | U |
| L7 | $12{+}23\text{ M}\mu$ | $14695\text{ K}$ | $1758\text{ K}$ | $2\text{ K}$ | $1\text{ K}$ | $411.2 \to 107.6$ | $66\%$ | $4\%$ | $0\%$ | 0 | S |
| E0 | $0{+}40\text{ M}\mu$ | $571\text{ K}$ | $95\text{ K}$ | $5\text{ K}$ | $3\text{ K}$ | $30.2 \to 19.3$ | $14\%$ | $11\%$ | $0\%$ | 6 | S |
| S4 | $1{+}69\text{ M}\mu$ | $3291\text{ K}$ | $600\text{ K}$ | $6\text{ K}$ | $2\text{ K}$ | $17.2 \to 12.6$ | $19\%$ | $1\%$ | $1\%$ | 8 | S |
| L8 | $1{+}72\text{ M}\mu$ | $3047\text{ K}$ | $224\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $547.9 \to 169.1$ | $87\%$ | $0\%$ | $0\%$ | 0 | S |
| M3 | $0{+}83\text{ M}\mu$ | $493\text{ K}$ | $84\text{ K}$ | $13\text{ K}$ | $9\text{ K}$ | $28.4 \to 19.2$ | $31\%$ | $0\%$ | $1\%$ | 1 | S |
| Q2 | $0{+}87\text{ M}\mu$ | $885\text{ K}$ | $190\text{ K}$ | $11\text{ K}$ | $8\text{ K}$ | $61.7 \to 45.8$ | $36\%$ | $0\%$ | $0\%$ | 11 | S |
| X6 | $0{+}93\text{ M}\mu$ | $775\text{ K}$ | $122\text{ K}$ | $86\text{ K}$ | $17\text{ K}$ | $13.5 \to 11.4$ | $0\%$ | $3\%$ | $3\%$ | 32 | U |
| F2 | $0{+}95\text{ M}\mu$ | $714\text{ K}$ | $118\text{ K}$ | $42\text{ K}$ | $22\text{ K}$ | $14.3 \to 13.1$ | $0\%$ | $2\%$ | $4\%$ | 5 | S |
| X4 | $1{+}98\text{ M}\mu$ | $3560\text{ K}$ | $158\text{ K}$ | $24\text{ K}$ | $3\text{ K}$ | $16.2 \to 11.4$ | $9\%$ | $2\%$ | $3\%$ | 623 | S |
| X5 | $1{+}106\text{ M}\mu$ | $3747\text{ K}$ | $166\text{ K}$ | $23\text{ K}$ | $3\text{ K}$ | $16.5 \to 11.0$ | $11\%$ | $3\%$ | $3\%$ | 726 | U |
| M1 | $0{+}131\text{ M}\mu$ | $483\text{ K}$ | $84\text{ K}$ | $16\text{ K}$ | $12\text{ K}$ | $23.2 \to 13.4$ | $33\%$ | $1\%$ | $0\%$ | 1 | U |
| Q5 | $0{+}143\text{ M}\mu$ | $708\text{ K}$ | $157\text{ K}$ | $13\text{ K}$ | $11\text{ K}$ | $28.8 \to 23.6$ | $21\%$ | $2\%$ | $2\%$ | 6 | S |
| L1 | $0{+}157\text{ M}\mu$ | $597\text{ K}$ | $139\text{ K}$ | $21\text{ K}$ | $18\text{ K}$ | $36.7 \to 19.0$ | $60\%$ | $3\%$ | $0\%$ | 30 | U |
| S2 | $0{+}176\text{ M}\mu$ | $722\text{ K}$ | $161\text{ K}$ | $29\text{ K}$ | $17\text{ K}$ | $37.5 \to 27.5$ | $33\%$ | $3\%$ | $1\%$ | 8 | U |
| S3 | $1{+}201\text{ M}\mu$ | $2624\text{ K}$ | $471\text{ K}$ | $12\text{ K}$ | $6\text{ K}$ | $14.5 \to 9.8$ | $21\%$ | $1\%$ | $2\%$ | 1 | U |
| Q4 | $0{+}213\text{ M}\mu$ | $781\text{ K}$ | $175\text{ K}$ | $19\text{ K}$ | $16\text{ K}$ | $29.2 \to 23.3$ | $25\%$ | $3\%$ | $1\%$ | 6 | S |
| L2 | $0{+}216\text{ M}\mu$ | $588\text{ K}$ | $136\text{ K}$ | $23\text{ K}$ | $20\text{ K}$ | $36.2 \to 17.4$ | $75\%$ | $1\%$ | $0\%$ | 6 | U |
| X3 | $0{+}235\text{ M}\mu$ | $1000\text{ K}$ | $191\text{ K}$ | $61\text{ K}$ | $25\text{ K}$ | $37.7 \to 19.3$ | $34\%$ | $1\%$ | $2\%$ | 14 | U |
| G3 | $0{+}251\text{ M}\mu$ | $1035\text{ K}$ | $145\text{ K}$ | $12\text{ K}$ | $9\text{ K}$ | $57.9 \to 28.1$ | $42\%$ | $1\%$ | $0\%$ | 0 | S |
| Q0 | $0{+}401\text{ M}\mu$ | $1493\text{ K}$ | $342\text{ K}$ | $37\text{ K}$ | $28\text{ K}$ | $63.3 \to 40.0$ | $50\%$ | $0\%$ | $0\%$ | 14 | S |
| Q1 | $0{+}464\text{ M}\mu$ | $1516\text{ K}$ | $343\text{ K}$ | $41\text{ K}$ | $33\text{ K}$ | $63.0 \to 41.0$ | $45\%$ | $0\%$ | $0\%$ | 14 | S |
| T4 | $0{+}546\text{ M}\mu$ | $2716\text{ K}$ | $544\text{ K}$ | $202\text{ K}$ | $18\text{ K}$ | $218.3 \to 61.5$ | $83\%$ | $1\%$ | $0\%$ | 3018 | S |
| Q9 | $0{+}555\text{ M}\mu$ | $1409\text{ K}$ | $343\text{ K}$ | $152\text{ K}$ | $71\text{ K}$ | $26.7 \to 20.6$ | $3\%$ | $5\%$ | $2\%$ | 99 | S |
| Q3 | $0{+}613\text{ M}\mu$ | $1883\text{ K}$ | $448\text{ K}$ | $27\text{ K}$ | $22\text{ K}$ | $60.1 \to 40.3$ | $41\%$ | $1\%$ | $1\%$ | 7 | S |
| W1 | $0{+}626\text{ M}\mu$ | $848\text{ K}$ | $208\text{ K}$ | $71\text{ K}$ | $63\text{ K}$ | $20.8 \to 13.4$ | $5\%$ | $14\%$ | $1\%$ | 28 | U |
| Q6 | $0{+}646\text{ M}\mu$ | $1211\text{ K}$ | $266\text{ K}$ | $40\text{ K}$ | $35\text{ K}$ | $30.4 \to 23.2$ | $30\%$ | $1\%$ | $1\%$ | 2 | S |
| M6 | $0{+}660\text{ M}\mu$ | $1378\text{ K}$ | $266\text{ K}$ | $80\text{ K}$ | $52\text{ K}$ | $34.0 \to 22.2$ | $33\%$ | $1\%$ | $1\%$ | 59 | S |
| B2 | $0{+}668\text{ M}\mu$ | $906\text{ K}$ | $216\text{ K}$ | $96\text{ K}$ | $75\text{ K}$ | $17.1 \to 13.2$ | $4\%$ | $5\%$ | $2\%$ | 16 | U |
| T6 | $1{+}668\text{ M}\mu$ | $2355\text{ K}$ | $291\text{ K}$ | $34\text{ K}$ | $25\text{ K}$ | $41.4 \to 19.1$ | $57\%$ | $0\%$ | $1\%$ | 11 | U |
| D4 | $0{+}669\text{ M}\mu$ | $1009\text{ K}$ | $186\text{ K}$ | $35\text{ K}$ | $28\text{ K}$ | $55.7 \to 15.9$ | $70\%$ | $0\%$ | $0\%$ | 2 | S |
| M5 | $0{+}677\text{ M}\mu$ | $1183\text{ K}$ | $219\text{ K}$ | $73\text{ K}$ | $48\text{ K}$ | $32.6 \to 20.2$ | $37\%$ | $1\%$ | $1\%$ | 139 | U |
| R1 | $0{+}756\text{ M}\mu$ | $913\text{ K}$ | $220\text{ K}$ | $87\text{ K}$ | $74\text{ K}$ | $17.3 \to 12.4$ | $3\%$ | $8\%$ | $0\%$ | 9 | S |
| F1 | $0{+}859\text{ M}\mu$ | $1485\text{ K}$ | $311\text{ K}$ | $218\text{ K}$ | $135\text{ K}$ | $17.6 \to 15.1$ | $1\%$ | $3\%$ | $3\%$ | 6 | U |
| O2 | $7{+}1069\text{ M}\mu$ | $18951\text{ K}$ | $3144\text{ K}$ | $3\text{ K}$ | $2\text{ K}$ | $17.0 \to 9.5$ | $35\%$ | $0\%$ | $0\%$ | 1 | S |
| Q8 | $0{+}1107\text{ M}\mu$ | $1786\text{ K}$ | $437\text{ K}$ | $184\text{ K}$ | $109\text{ K}$ | $29.4 \to 20.2$ | $6\%$ | $6\%$ | $1\%$ | 109 | S |

<!-- [Vol. 4B | Book Page 307 | PDF Page 327] -->
<a id="page-307"></a>

| name | runtime | bytes | cells | nodes | learned | of size | triv | disc | sub | flushes | sat? |
|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|---:|:---:|
| C5 | $0{+}1127\text{ M}\mu$ | $1987\text{ K}$ | $419\text{ K}$ | $159\text{ K}$ | $104\text{ K}$ | $24.4 \to 16.5$ | $12\%$ | $2\%$ | $1\%$ | 776 | S |
| D2 | $0{+}1159\text{ M}\mu$ | $962\text{ K}$ | $177\text{ K}$ | $54\text{ K}$ | $45\text{ K}$ | $51.8 \to 11.5$ | $73\%$ | $0\%$ | $0\%$ | 2 | U |
| C3 | $0{+}1578\text{ M}\mu$ | $2375\text{ K}$ | $571\text{ K}$ | $190\text{ K}$ | $96\text{ K}$ | $49.7 \to 23.4$ | $39\%$ | $3\%$ | $2\%$ | 11 | S |
| D1 | $0{+}1707\text{ M}\mu$ | $1172\text{ K}$ | $230\text{ K}$ | $76\text{ K}$ | $62\text{ K}$ | $45.1 \to 11.6$ | $73\%$ | $0\%$ | $0\%$ | 2 | U |
| T5 | $1{+}1735\text{ M}\mu$ | $3658\text{ K}$ | $617\text{ K}$ | $80\text{ K}$ | $59\text{ K}$ | $72.5 \to 40.9$ | $50\%$ | $0\%$ | $0\%$ | 43 | S |
| Q7 | $0{+}1761\text{ M}\mu$ | $2055\text{ K}$ | $419\text{ K}$ | $515\text{ K}$ | $118\text{ K}$ | $33.9 \to 20.3$ | $9\%$ | $7\%$ | $0\%$ | 12 | S |
| D3 | $0{+}1807\text{ M}\mu$ | $1283\text{ K}$ | $254\text{ K}$ | $77\text{ K}$ | $64\text{ K}$ | $57.3 \to 14.0$ | $80\%$ | $0\%$ | $0\%$ | 1 | S |
| R2 | $0{+}1886\text{ M}\mu$ | $1220\text{ K}$ | $296\text{ K}$ | $173\text{ K}$ | $149\text{ K}$ | $17.0 \to 11.8$ | $3\%$ | $9\%$ | $0\%$ | 14 | U |
| O1 | $7{+}2212\text{ M}\mu$ | $18928\text{ K}$ | $3140\text{ K}$ | $5\text{ K}$ | $3\text{ K}$ | $17.3 \to 8.9$ | $39\%$ | $0\%$ | $0\%$ | 4 | U |
| W3 | $0{+}2422\text{ M}\mu$ | $1819\text{ K}$ | $448\text{ K}$ | $191\text{ K}$ | $174\text{ K}$ | $19.3 \to 15.5$ | $2\%$ | $12\%$ | $1\%$ | 18 | S |
| P2 | $0{+}2435\text{ M}\mu$ | $2039\text{ K}$ | $504\text{ K}$ | $378\text{ K}$ | $301\text{ K}$ | $20.9 \to 13.7$ | $3\%$ | $11\%$ | $1\%$ | 45 | U |
| C6 | $0{+}2792\text{ M}\mu$ | $2551\text{ K}$ | $560\text{ K}$ | $305\text{ K}$ | $217\text{ K}$ | $27.0 \to 17.0$ | $20\%$ | $2\%$ | $1\%$ | 492 | U |
| E1 | $0{+}2902\text{ M}\mu$ | $2116\text{ K}$ | $453\text{ K}$ | $180\text{ K}$ | $144\text{ K}$ | $38.0 \to 20.5$ | $21\%$ | $18\%$ | $0\%$ | 2 | S |
| P1 | $0{+}3280\text{ M}\mu$ | $2726\text{ K}$ | $674\text{ K}$ | $819\text{ K}$ | $549\text{ K}$ | $18.2 \to 14.4$ | $0\%$ | $9\%$ | $3\%$ | 45 | U |
| G6 | $1{+}3941\text{ M}\mu$ | $3523\text{ K}$ | $647\text{ K}$ | $380\text{ K}$ | $253\text{ K}$ | $31.0 \to 17.8$ | $31\%$ | $0\%$ | $0\%$ | 0 | S |
| C9 | $13{+}4220\text{ M}\mu$ | $35486\text{ K}$ | $4923\text{ K}$ | $116\text{ K}$ | $32\text{ K}$ | $11.8 \to 9.9$ | $5\%$ | $1\%$ | $1\%$ | 4986 | S |
| C2 | $0{+}4625\text{ M}\mu$ | $2942\text{ K}$ | $712\text{ K}$ | $442\text{ K}$ | $255\text{ K}$ | $46.1 \to 18.8$ | $42\%$ | $4\%$ | $1\%$ | 15 | U |
| K4 | $0{+}5122\text{ M}\mu$ | $1858\text{ K}$ | $446\text{ K}$ | $267\text{ K}$ | $241\text{ K}$ | $19.6 \to 13.7$ | $19\%$ | $2\%$ | $1\%$ | 5 | U |
| C1 | $0{+}5178\text{ M}\mu$ | $2532\text{ K}$ | $613\text{ K}$ | $510\text{ K}$ | $311\text{ K}$ | $48.9 \to 17.0$ | $48\%$ | $6\%$ | $1\%$ | 20 | U |
| G7 | $1{+}6070\text{ M}\mu$ | $4227\text{ K}$ | $771\text{ K}$ | $546\text{ K}$ | $369\text{ K}$ | $32.5 \to 17.6$ | $35\%$ | $0\%$ | $0\%$ | 0 | U |
| C8 | $13{+}6081\text{ M}\mu$ | $35014\text{ K}$ | $4823\text{ K}$ | $151\text{ K}$ | $58\text{ K}$ | $15.3 \to 10.7$ | $15\%$ | $1\%$ | $1\%$ | 8067 | U |
| T7 | $1{+}6467\text{ M}\mu$ | $5428\text{ K}$ | $544\text{ K}$ | $333\text{ K}$ | $108\text{ K}$ | $26.8 \to 15.3$ | $32\%$ | $1\%$ | $1\%$ | 14565 | S |
| C7 | $8{+}7029\text{ M}\mu$ | $20971\text{ K}$ | $3174\text{ K}$ | $908\text{ K}$ | $32\text{ K}$ | $9.5 \to 8.4$ | $0\%$ | $3\%$ | $0\%$ | 4965 | S |
| T8 | $1{+}7046\text{ M}\mu$ | $5322\text{ K}$ | $517\text{ K}$ | $356\text{ K}$ | $117\text{ K}$ | $26.9 \to 15.0$ | $33\%$ | $0\%$ | $1\%$ | 15026 | U |
| W2 | $0{+}7785\text{ M}\mu$ | $3561\text{ K}$ | $884\text{ K}$ | $501\text{ K}$ | $432\text{ K}$ | $34.7 \to 21.3$ | $13\%$ | $17\%$ | $1\%$ | 28 | S |
| G5 | $1{+}7799\text{ M}\mu$ | $4312\text{ K}$ | $844\text{ K}$ | $642\text{ K}$ | $446\text{ K}$ | $33.4 \to 17.4$ | $39\%$ | $0\%$ | $0\%$ | 0 | U |
| G1 | $0{+}8681\text{ M}\mu$ | $5052\text{ K}$ | $1221\text{ K}$ | $631\text{ K}$ | $350\text{ K}$ | $61.1 \to 34.1$ | $38\%$ | $1\%$ | $2\%$ | 55 | S |
| K1 | $0{+}9813\text{ M}\mu$ | $2864\text{ K}$ | $685\text{ K}$ | $405\text{ K}$ | $360\text{ K}$ | $36.2 \to 18.4$ | $53\%$ | $2\%$ | $0\%$ | 13 | U |
| X7 | $1{+}11857\text{ M}\mu$ | $6235\text{ K}$ | $697\text{ K}$ | $1955\text{ K}$ | $224\text{ K}$ | $40.6 \to 23.7$ | $35\%$ | $0\%$ | $1\%$ | 31174 | S |
| K0 | $0{+}11997\text{ M}\mu$ | $3034\text{ K}$ | $731\text{ K}$ | $493\text{ K}$ | $421\text{ K}$ | $35.6 \to 19.4$ | $45\%$ | $2\%$ | $0\%$ | 14 | U |
| K2 | $0{+}12601\text{ M}\mu$ | $3028\text{ K}$ | $729\text{ K}$ | $500\text{ K}$ | $427\text{ K}$ | $34.8 \to 18.0$ | $46\%$ | $2\%$ | $0\%$ | 12 | U |
| A2 | $0{+}13947\text{ M}\mu$ | $3766\text{ K}$ | $843\text{ K}$ | $645\text{ K}$ | $585\text{ K}$ | $34.4 \to 15.9$ | $32\%$ | $1\%$ | $0\%$ | 0 | S |
| K8 | $0{+}15033\text{ M}\mu$ | $2748\text{ K}$ | $680\text{ K}$ | $821\text{ K}$ | $699\text{ K}$ | $21.2 \to 13.1$ | $8\%$ | $15\%$ | $1\%$ | 93 | U |
| P4 | $0{+}16907\text{ M}\mu$ | $6936\text{ K}$ | $1721\text{ K}$ | $1676\text{ K}$ | $1314\text{ K}$ | $36.5 \to 24.0$ | $5\%$ | $11\%$ | $1\%$ | 33 | S |
| A1 | $0{+}17073\text{ M}\mu$ | $3647\text{ K}$ | $815\text{ K}$ | $763\text{ K}$ | $701\text{ K}$ | $30.7 \to 14.7$ | $29\%$ | $2\%$ | $0\%$ | 0 | U |
| T3 | $0{+}19266\text{ M}\mu$ | $10034\text{ K}$ | $2373\text{ K}$ | $2663\text{ K}$ | $323\text{ K}$ | $291.8 \to 72.9$ | $86\%$ | $1\%$ | $0\%$ | 34265 | U |
| K7 | $0{+}20577\text{ M}\mu$ | $3168\text{ K}$ | $721\text{ K}$ | $1286\text{ K}$ | $828\text{ K}$ | $23.3 \to 13.5$ | $9\%$ | $15\%$ | $0\%$ | 9 | U |
| K3 | $0{+}20990\text{ M}\mu$ | $3593\text{ K}$ | $878\text{ K}$ | $453\text{ K}$ | $407\text{ K}$ | $36.7 \to 19.0$ | $55\%$ | $2\%$ | $0\%$ | 6 | U |
| W4 | $0{+}21295\text{ M}\mu$ | $3362\text{ K}$ | $834\text{ K}$ | $977\text{ K}$ | $899\text{ K}$ | $19.0 \to 14.1$ | $4\%$ | $15\%$ | $0\%$ | 21 | U |
| M8 | $0{+}22281\text{ M}\mu$ | $4105\text{ K}$ | $994\text{ K}$ | $992\text{ K}$ | $785\text{ K}$ | $37.3 \to 20.5$ | $43\%$ | $1\%$ | $1\%$ | 6 | U |
| G2 | $0{+}23424\text{ M}\mu$ | $6910\text{ K}$ | $1685\text{ K}$ | $1198\text{ K}$ | $701\text{ K}$ | $68.8 \to 34.3$ | $47\%$ | $1\%$ | $1\%$ | 120 | U |
| D5 | $0{+}24141\text{ M}\mu$ | $3232\text{ K}$ | $779\text{ K}$ | $787\text{ K}$ | $654\text{ K}$ | $63.5 \to 13.4$ | $78\%$ | $0\%$ | $0\%$ | 2 | U |
| M7 | $0{+}24435\text{ M}\mu$ | $4438\text{ K}$ | $1077\text{ K}$ | $1047\text{ K}$ | $819\text{ K}$ | $40.6 \to 23.3$ | $42\%$ | $1\%$ | $1\%$ | 6 | S |
| C4 | $1{+}31898\text{ M}\mu$ | $8541\text{ K}$ | $2108\text{ K}$ | $1883\text{ K}$ | $1148\text{ K}$ | $60.6 \to 25.7$ | $42\%$ | $4\%$ | $1\%$ | 12 | S |
| G8 | $7{+}35174\text{ M}\mu$ | $24854\text{ K}$ | $2992\text{ K}$ | $4350\text{ K}$ | $1101\text{ K}$ | $48.0 \to 34.7$ | $9\%$ | $0\%$ | $0\%$ | 1523 | S |
| E2 | $0{+}53739\text{ M}\mu$ | $5454\text{ K}$ | $1258\text{ K}$ | $2020\text{ K}$ | $1658\text{ K}$ | $41.5 \to 20.8$ | $25\%$ | $21\%$ | $0\%$ | 3 | S |
| X8 | $2{+}248789\text{ M}\mu$ | $12814\text{ K}$ | $2311\text{ K}$ | $17005\text{ K}$ | $3145\text{ K}$ | $56.4 \to 22.5$ | $63\%$ | $0\%$ | $0\%$ | 330557 | U |
| L3 | $0{+}295571\text{ M}\mu$ | $19653\text{ K}$ | $4894\text{ K}$ | $7402\text{ K}$ | $6886\text{ K}$ | $70.7 \to 31.0$ | $63\%$ | $8\%$ | $0\%$ | 30 | U |
| L4 | $0{+}677815\text{ M}\mu$ | $22733\text{ K}$ | $5664\text{ K}$ | $8545\text{ K}$ | $7931\text{ K}$ | $78.6 \to 35.4$ | $86\%$ | $0\%$ | $0\%$ | 5 | U |
| name | runtime | bytes | cells | nodes | learned | of size | triv | disc | sub | flushes | sat? |

Table 7 summarizes the salient statistics, again listing all cases in order of their median running time (exclusive of input and output). Each running time is actually broken into two parts, '$x{+}y$', where $x$ is the time to initialize the data structures in step C1 and $y$ is the time for the other steps, both rounded to megamems. For example, the exact median processing time for case L5 was $1{,}484{,}489\mu$ to initialize, then $655{,}728\mu$ to find a solution; this is shown as '$1{+}1\text{ M}\mu$' in the third line of the table. The time for initialization is usually negligible except when there are many clauses, as in problem N1.

<!-- [Vol. 4B | Book Page 308 | PDF Page 328] -->
<a id="page-308"></a>

The median run of problem L5 also allocated 1,841,372 bytes of memory for data; this total includes the space needed for 210,361 cells in the `MEM` array, at 4 bytes per cell, together with other arrays such as `VAL`, `OVAL`, `HEAP`, etc. The implementation considered here keeps unlearned binary clauses in a separate `BIMP` table, as explained in the answer to exercise 267.

This run of L5 found a solution after implicitly traversing a search tree with 138 "nodes." The number of nodes, or "decisions," is the number of times step C6 of the algorithm goes to step C3. It is shown as '$0\text{ K}$' in Table 7, because the node counts, byte counts, and cell counts are rounded to the nearest thousand.

The number of nodes always exceeds or equals the number of learned clauses, which is the number of conflicts detected at levels $d > 0$. (See step C7.) In the case of problem L5, only 84 clauses were learned; so again the table reports '$0\text{ K}$'. These 84 clauses had average length $r + 1 = 146.1$; then the simplification process of exercise 257 reduced this average to just $38.4$. Nevertheless, the resulting simplified clauses were still sufficiently long that the "trivial" clauses discussed in exercise 269 were sometimes used instead; this substitution happened 43 times ($51\%$). Furthermore 19 of the learned clauses ($23\%$) were immediately discarded, using the method of exercise 271. These percentages show up in the 'triv' and 'disc' columns of the table.

Sometimes, as in problems D1–D5, a large majority of the learned clauses were replaced by trivial ones; on the other hand, 27 of the 100 cases turned out to be less than $10\%$ trivial in this sense. Table 7 also shows that the discard rate was $5\%$ or more in 26 cases. The 'sub' column refers to learned clauses that were "subsumed on the fly" by the technique of exercise 270; this optimization is less common, yet it occurs often enough to be worthwhile.

The great variety in our examples is reflected in the variety of behaviors exhibited in Table 7, although several interesting trends can also be perceived. For example, the number of nodes is naturally correlated with the number of learned clauses, and both statistics tend to grow as the total running time increases. But there are significant exceptions: Two outliers, O1 and O2, have a remarkably high ratio of mems per learned clause, because of their voluminous data.

The penultimate column of Table 7 counts how often Algorithm C decided to restart itself after flushing unproductive literals from its current trail. This quantity does not simply represent the number of times step C5 discovers that $M \ge M_{\text{f}}$; it depends also on the current agility level (see (127)) and on the parameter $\psi$ in Table 4. Some problems, like A1 and A2, had such high agility that they were solved satisfactorily with no restarts whatsoever; but another one, T4, finished in about 500 megamems after restarting more than 3000 times.

The number of "purges" (recycling phases) is not shown, but it can be estimated from the number of learned clauses (see exercise 508). An aggressive purging policy has kept the total number of memory cells comfortably small.

### Tuning up the parameters

Table 7 shows that the hardest problem of all for Algorithm C in these experiments, L4, found itself substituting trivial clauses $86\%$ of the time but making only 5 restarts. That test case would probably have

<!-- [Vol. 4B | Book Page 309 | PDF Page 329] -->
<a id="page-309"></a>

been solved much more quickly if the algorithm's parameters had been specially adjusted for instances of the Langford problem.

Algorithm C, as implemented in the experiments above, has ten major parameters that can be modified by the user on each run:
- $\alpha$, tradeoff between $p$ and $q$ in clause `RANGE` scores (see Eq. (123));
- $\rho$, damping factor in variable `ACT` scores (see after (118));
- $\varrho$, damping factor in clause `ACT` scores (see Eq. (125));
- $\Delta_{\text{p}}$, initial value of the purging threshold $M_{\text{p}}$ (see after (125));
- $\delta_{\text{p}}$, amount of gradual increase in $M_{\text{p}}$ (see after (125));
- $\tau$, threshold used to prefer trivial clauses (see answer to exercise 269);
- $w$, full "warmup" runs done after a restart (see answer to exercise 287);
- $p$, probability of choosing a decision variable at random (see exercise 266);
- $P$, probability that `OVAL`$(k)$ is initially even;
- $\psi$, agility threshold for flushing (see Table 4).

The values for these parameters initially came from seat-of-the-pants guesses
$$
\begin{aligned}
\alpha = 0.2,\;\; \rho = 0.95,\;\; \varrho &= 0.999,\;\; \Delta_{\text{p}} = 20000,\;\; \delta_{\text{p}} = 500, \\
\tau = 1,\;\; w &= 0,\;\; p = 0.02,\;\; P = 0,\;\; \psi = 0.166667;
\end{aligned} \tag{193}
$$
and those defaults gave reasonably good results, so they were used happily for many months (although there was no good reason to believe that they couldn't be improved). Then finally, after the author had assembled the set of 100 test cases in Table 6, it was time to decide whether to recommend the default values (193) or to come up with a better set of numbers.

Parameter optimization for general broad-spectrum use is a daunting task, not only because of significant differences between species of SAT instances but also because of the variability due to random choices when solving any specific instance. It's hard to know whether a change of parameter will be beneficial or harmful, when running times are so highly erratic. Ouch—Fig. 97 illustrates dramatic variations even when all ten parameters are held fixed, and only the seed for random numbers is changed! Furthermore the ten parameters are not at all independent: An increase in $\rho$, say, might be a good thing, but only if the other nine parameters are also modified appropriately. How then could *any* set of defaults be recommended, without an enormous expense of time and money?

Fortunately there's a way out of this dilemma, thanks to advances in the theory of learning. F. Hutter, H. H. Hoos, K. Leyton-Brown, and T. Stützle have developed a tool called ParamILS intended specifically for making such tuneups [*J. Artificial Intelligence Research* **36** (2009), 267–306]; the 'ILS' in this name stands for "iterated local search." The basic idea is to start with a representative training set of not-too-hard problems, and to carry out random walks in the 10-dimensional parameter space using sophisticated refinements of WalkSAT-like principles. The best parameters discovered during this training session are then evaluated on more difficult problems outside the training set.

<!-- [Vol. 4B | Book Page 310 | PDF Page 330] -->
<a id="page-310"></a>

In March 2015, Holger Hoos helped the author to tune Algorithm C using ParamILS. The resulting parameters then yielded Fig. 97, and Table 7, and many other runtime values discussed above and below. Our training set consisted of 17 problems that usually cost less than $200\text{ M}\mu$ with the original parameters (193), namely $\{\text{K5}, \text{K6}, \text{M2}, \text{M4}, \text{N1}, \text{S1}, \text{S4}, \text{X4}, \text{X6}\}$ together with stripped-down versions of $\{\text{A1}, \text{C2}, \text{C3}, \text{D1}, \text{D2}, \text{D3}, \text{D4}, \text{K0}\}$. For example, instead of the vector $x_1 \ldots x_{100}$ required by problem A1, we looked only for a shorter vector $x = x_1 \ldots x_{62}$, now with $\nu x = 20$; instead of D1 and D2 we sought 13-bit factors of 31415926; instead of K0 we tried to 9-color the SGB graph `jean`.

Ten independent training runs with ParamILS gave ten potential parameter settings $(\alpha_i, \rho_i, \ldots, \psi_i)$. We evaluated them on our original 17 benchmarks, together with 25 others that were a bit more difficult: $\{\text{F1}, \text{F2}, \text{S2}, \text{S3}, \text{T4}, \text{X5}\}$, plus less-stripped-down variants of $\{\text{A1}, \text{A2}, \text{A2}, \text{C7}, \text{C7}, \text{D3}, \text{D4}, \text{F1}, \text{F2}, \text{G1}, \text{G1}, \text{G2}, \text{G2}, \text{G8}, \text{K0}, \text{O1}, \text{O2}, \text{Q0}, \text{Q2}\}$. For each of the ten shortlisted parameter settings, we ran each of these $17 + 25$ problems with each of the random seeds $\{1, 2, \ldots, 25\}$. Finally, hurrah, we had a winner: The parameters $(\alpha, \rho, \ldots, \psi)$ with minimum total running time in this experiment were
$$
\begin{aligned}
\alpha = 0.4,\;\; \rho = 0.9,\;\; \varrho &= 0.9995,\;\; \Delta_{\text{p}} = 1000,\;\; \delta_{\text{p}} = 500, \\
\tau = 10,\;\; w &= 0,\;\; p = 0.02,\;\; P = 0.5,\;\; \psi = 0.05.
\end{aligned} \tag{194}
$$
And these are now the recommended defaults for general-purpose use.

How much have we thereby gained? Figure 98 compares the running times of our 100 examples, before and after tuning. It shows that the vast majority—77 of them—now run faster; these are the cases to the right of the dotted line from $(1\text{ M}\mu, 1\text{ M}\mu)$ to $(1\text{ T}\mu, 1\text{ T}\mu)$. Half of the cases experience a speedup exceeding $1.455$; 27 of them now run more than twice as fast as they previously did.

Of course every rule has exceptions. The behavior of case P4 has gotten spectacularly worse, almost three orders of magnitude slower! Indeed, we saw earlier in Fig. 97 that this case has an amazingly unstable running time; further peculiarities of P4 are discussed in exercise 511.

Our other major SAT solver, Algorithm L, also has parameters, notably
- $\alpha$, magic tradeoff coefficient in heuristic scores (see Eq. (64));
- $\beta$, damping factor for double-look triggering (see step Y1);
- $\gamma$, clause weight per literal in heuristic scores (see exercise 175);
- $\varepsilon$, offset in heuristic scores (see answer to exercise 146);
- $\Theta$, maximum heuristic score threshold (see answer to exercise 145);
- $Y$, maximum depth of double-lookahead (see step Y1).

ParamILS suggests the following default values, which have been used in Fig. 96:
$$
\alpha = 3.5,\;\; \beta = 0.9998,\;\; \gamma = 0.2,\;\; \varepsilon = 0.001,\;\; \Theta = 20.0,\;\; Y = 1. \tag{195}
$$

Returning to Fig. 98, notice that the change from (193) to (194) has substantially hindered cases G3 and G4, which are examples of test pattern generation. Evidently such clauses have special characteristics that make them prefer special

<!-- [Vol. 4B | Book Page 311 | PDF Page 331] -->
<a id="page-311"></a>

![Fig. 98. Median running times of Algorithm C, before and after its parameters were tuned.](../../assets/vol4b/fig_7_2_2_2_98.png)

**Fig. 98.** Median running times of Algorithm C, before and after its parameters were tuned.

settings of the parameters. Our main reason for introducing parameters in the first place was, of course, to allow tweaking for different families of clauses.

Instead of finding values of $(\alpha, \rho, \ldots, \psi)$ that give good results in a broad spectrum of applications, we can clearly use a system like ParamILS to find values that are specifically tailored to a particular class of problems. In fact, this task is easier. For example, Hoos and the author asked for settings of the ten parameters that will tend to make Algorithm C do its best on problems of the form *waerden*$(3, k; n)$. A pair of ParamILS runs, based solely on the easy training cases *waerden*$(3, 9; 77)$ and *waerden*$(3, 10; 95)$, suggested the parameters
$$
\begin{aligned}
\alpha = 0.5,\;\; \rho = 0.9995,\;\; \varrho &= 0.99,\;\; \Delta_{\text{p}} = 100,\;\; \delta_{\text{p}} = 10, \\
\tau = 10,\;\; w &= 8,\;\; p = 0.01,\;\; P = 0.5,\;\; \psi = 0.15,
\end{aligned} \tag{196}
$$
and this set indeed works very well. Figure 99 shows typical details, with $7 \le k \le 14$ and with nine independent sample runs for every choice of $k$ and $n$. Each unsatisfiable instance has $n = W(3, k)$, as given in the table following (10) above; each satisfiable instance has $n = W(3, k) - 1$. The fastest run using default

<!-- [Vol. 4B | Book Page 312 | PDF Page 332] -->
<a id="page-312"></a>

![Fig. 99. Running times of Algorithm C on clauses waerden(3, k; n), with and without special tuning.](../../assets/vol4b/fig_7_2_2_2_99.png)

**Fig. 99.** Running times of Algorithm C on clauses *waerden*$(3, k; n)$, with and without special tuning.

parameters (194) has been paired in Fig. 99 with the fastest run using *waerden*-tuned parameters (196); similarly, the second-fastest, $\ldots$, second-slowest, and slowest runs have also been paired. Notice that satisfiable instances tend to take an unpredictable amount of time, as in Fig. 97. In spite of the fact that the new parameters (196) were found by a careful study of just two simple instances, they clearly yield substantial savings when applied to much, much harder problems of a similar nature. (See exercise 512 for another instructive example.)

### Exploiting parallelism

Our focus in the present book is almost entirely on sequential algorithms, but we should be aware that the really tough instances of SAT are best solved by parallel methods.

Problems that are amenable to backtracking can readily be decomposed into subproblems that partition the space of solutions. For example, if we have 16 processors available, we can start them off on independent SAT instances in which variables $x_1 x_2 x_3 x_4$ have been forced to equal $0000$, $0001$, $\ldots$, $1111$.

A naïve decomposition of that kind is rarely the best strategy, however. Perhaps only one of those sixteen cases is really challenging. Perhaps some of

<!-- [Vol. 4B | Book Page 313 | PDF Page 333] -->
<a id="page-313"></a>

the processors are slower than others. Perhaps several processors will learn new clauses that the other processors ought to know. Furthermore, the splitting into subproblems need not occur only at the root of the search tree. Careful load-balancing and sharing of information will do much better. These challenges were addressed by a pioneering system called PSATO [H. Zhang, M. P. Bonacina, and J. Hsiang, *Journal of Symbolic Computation* **21** (1996), 543–560].

A much simpler approach should also be mentioned: We can start up many different solvers, or many copies of the same solver, with different sources of random numbers. As soon as one has finished, we can then terminate the others.

The best parallelized SAT solvers currently available are based on the "cube and conquer" paradigm, which combines conflict driven clause learning with lookahead techniques that choose branch variables for partitioning; see M. J. H. Heule, O. Kullmann, S. Wieringa, and A. Biere, *LNCS* **7261** (2012), 50–65. In particular, this approach is excellent for the *waerden* problems.

> *Today has proved to be an epoch in my Logical work.*
> *. . . I think of calling it the 'Genealogical Method.'*
>
> — CHARLES L. DODGSON, *Diary* (16 July 1894)

> *The method of showing a statement to be tautologous*
> *consists merely of constructing a table under it in the usual way*
> *and observing that the column under the main connective*
> *is composed entirely of 'T's.*
>
> — W. V. O. QUINE, *Mathematical Logic* (1940)

### A brief history

The classic syllogism "All men are mortal; Socrates is a man; hence Socrates is mortal" shows that the notion of *resolution* is quite ancient:
$$
\neg\text{Man} \vee \text{Mortal}; \quad \neg\text{Socrates} \vee \text{Man}; \quad \therefore\ \neg\text{Socrates} \vee \text{Mortal}.
$$
Of course, algebraic demonstrations that $(\neg x \vee y) \wedge (\neg z \vee x)$ implies $(\neg z \vee y)$, when $x$, $y$, and $z$ are arbitrary Boolean expressions, had to wait until Boole and his 19th-century followers brought mathematics to bear on the subject. The most notable contributor, resolutionwise, was perhaps C. L. Dodgson, who spent the last years of his life working out theories of inference by which complex chains of reasoning could be analyzed by hand. He published *Symbolic Logic*, Part I, in 1896, addressing it to children and to the young-in-heart by using his famous pen name Lewis Carroll. Section VII.II.§3 of that book explains and illustrates how to eliminate variables by resolution, which he called the Method of Underscoring.

When Dodgson died unexpectedly at the beginning of 1898, his nearly complete manuscript for *Symbolic Logic*, Part II, vanished until W. W. Bartley III was able to resurrect it in 1977. Part II was found to contain surprisingly novel ideas—especially its Method of Trees, which would have completely changed the history of mechanical theorem proving if it had come to light earlier. In this method, which Carroll documented at length in a remarkably clear and entertaining way, he constructed search trees essentially like Fig. 82, then converted them into proofs by resolution. Instead of backtracking as in Algorithm D,

<!-- [Vol. 4B | Book Page 314 | PDF Page 334] -->
<a id="page-314"></a>

which is a recursive depth-first method, he worked breadth-first: Starting at the root, he exploited unit clauses when possible, and branched on binary (or even ternary) clauses when necessary, successively filling out all unfinished branches level-by-level in hopes of being able to reuse computations.

Logicians of the 20th century took a different tack. They basically dealt with the satisfiability problem in its equivalent dual form as the tautology problem, namely to decide when a Boolean formula is always true. But they dismissed tautology-checking as a triviality, because it could always be solved in a finite number of steps by just looking at the truth table. Logicians were far more interested in problems that were provably *unsolvable* in finite time, such as the halting problem—the question of whether or not an algorithm terminates. Nobody was bothered by the fact that an $n$-variable function has a truth table of length $2^n$, which exceeds the size of the universe even when $n$ is rather small.

Practical computations with disjunctive normal forms were pioneered by Archie Blake in 1937, who introduced the "consensus" of two implicants, which is dual to the resolvent of two clauses. Blake's work was, however, soon forgotten; E. W. Samson, B. E. Mills, and (independently) W. V. O. Quine rediscovered the consensus operation in the 1950s, as discussed in exercise 7.1.1–31.

The next important step was taken by E. W. Samson and R. K. Mueller [Report AFCRC-TR-55-118 (Cambridge, Mass.: Air Force Cambridge Research Center, 1955), 16 pages], who presented an algorithm for the tautology problem that uses consensus to eliminate variables one by one. Their algorithm therefore was equivalent to SAT solving by successively eliminating variables via resolution. Samson and Mueller demonstrated their algorithm by applying it to the unsatisfiable clauses that we considered in (112) above.

Independently, Martin Davis and Hilary Putnam had begun to work on the satisfiability problem, motivated by the search for algorithms to deduce formulas in first-order logic—unlike Samson, Mills, and Mueller, who were chiefly interested in synthesizing efficient circuits. Davis and Putnam wrote an unpublished 62-page report "Feasible computational methods in the propositional calculus" (Rensselaer Polytechnic Institute, October 1958) in which a variety of different approaches were considered, such as the removal of unit clauses and pure literals, as well as "case analysis," that is, backtracking with respect to the subproblems $F \mid x$ and $F \mid \bar{x}$. As an alternative to case analysis, they also discussed eliminating the variable $x$ by resolution. The account of this work that was eventually published [*JACM* **7** (1960), 201–215] concentrated on hand calculation, and omitted case analysis in favor of resolution; but when the process was later implemented on a computer, jointly with George Logemann and Donald Loveland [*CACM* **5** (1962), 394–397], the method of backtracking through different cases was found to work better with respect to memory requirements. (See Davis's account of these developments in *Handbook of Automated Reasoning* (2001), 3–15.)

This early work didn't actually cause the satisfiability problem to appear on many people's mental radar screens, however. Far from it; ten years went by before SAT became an important buzzword. The picture changed in 1971, when Stephen A. Cook showed that satisfiability is the key to solving NP-

<!-- [Vol. 4B | Book Page 315 | PDF Page 335] -->
<a id="page-315"></a>

complete problems: He proved that any algorithm to solve a decision problem in nondeterministic polynomial time can be represented efficiently as a conjunction of ternary clauses to be satisfied. (See *STOC* **3** (1971), 151–158. We'll study NP-completeness in Section 7.9.) Thus, a great multitude of hugely important problems could all be solved rather quickly, if we could only devise a decent algorithm for a *single* problem, 3SAT; and 3SAT seemed almost absurdly simple to solve.

A year of heady optimism following the publication of Cook's paper soon gave way to the realization that, alas, 3SAT might not be so easy after all. Ideas that looked promising in small cases didn't scale well, as the problem size was increased. Hence the central focus of work on satisfiability largely retreated into theoretical realms, unrelated to programming practice, except for occasional studies that used SAT as a simple model for the behavior of backtracking algorithms in general. Examples of such investigations, pioneered by A. T. Goldberg, P. W. Purdom, Jr., C. A. Brown, J. V. Franco, and others, appear in exercises 213–216. See P. W. Purdom, Jr., and G. N. Haven, *SICOMP* **26** (1997), 456–483, for a survey of subsequent progress on questions of that kind.

The state of SAT art in the early 90s was well represented by an international programming competition held in 1992 [see M. Buro and H. Kleine Büning, *Bulletin EATCS* **49** (February 1993), 143–151]. The winning programs in that contest can be regarded as the first successful lookahead solvers on the path from Algorithm A to Algorithm L. Max Böhm "took the gold" by choosing the next branch variable based on lexicographically maximal $(H_1(x), \ldots, H_n(x))$, where
$$
H_k(x) = h_k(x) + h_k(\bar{x}) + \min\bigl(h_k(x), h_k(\bar{x})\bigr), \quad h_k(x) = \bigl\lvert \{C \in F \mid x \in C,\, \lvert C\rvert = k\}\bigr\rvert.
$$
[See M. Böhm and E. Speckenmeyer, *Ann. Math. Artif. Intelligence* **17** (1996), 381–400. A. Rauzy had independently proposed a somewhat similar branching criterion in 1988; see *Revue d'intelligence artificielle* **2** (1988), 41–60.] The silver medal went to Hermann Stamm, who used strong components of the dependency digraph to narrow the search at each branch node.

Advances in practical algorithms for satisfiability now began to take off. The benchmark problems of 1992 had been chosen at random, but the DIMACS Implementation Challenge of 1993 featured also a large number of structured instances of SAT. The main purpose of this "challenge" was not to crown a winner, but to bring more than 100 researchers together for a three-day workshop, at which they could compare and share results. In retrospect, the best overall performance at that time was arguably achieved by an elaborate lookahead solver called C-SAT, which introduced techniques for detailed exploration of the first-order effects of candidate literals [see O. Dubois, P. Andre, Y. Boufkhad, and J. Carlier, *DIMACS* **26** (1996), 415–436]. Further refinements leading towards the ideas in Algorithm L appeared in a Ph.D. thesis by Jon W. Freeman (Univ. of Pennsylvania, 1995), and in the work of Chu Min Li, who introduced double lookahead [see *Information Processing Letters* **71** (1999), 75–80]. The weighted binary heuristic (67) was proposed by O. Dubois and G. Dequen, *Proc. International Joint Conference on Artificial Intelligence* **17** (2001), 248–253.

<!-- [Vol. 4B | Book Page 316 | PDF Page 336] -->
<a id="page-316"></a>

Meanwhile the ideas underlying Algorithm C began to emerge. Matthew L. Ginsberg [*J. Artificial Intelligence Research* **1** (1993), 25–46] showed that efficient backjumping was possible while remembering only at most two learned clauses for each variable. João P. Marques-Silva, in his 1995 thesis directed by Karem A. Sakallah, discovered how to turn unit-propagation conflicts into one or more clauses learned at "unique implication points," thus enhancing the potential for backjumping past decisions that didn't affect the conflict. [See *IEEE Trans.* **C48** (1999), 506–521.] Similar methods were developed independently by Roberto J. Bayardo, Jr., and Robert C. Schrag [*AAAI Conf.* **14** (1997), 203–208], who considered only the special case of new clauses that include the current decision literal, but introduced techniques for purging a learned clause when one of its literals was forced to flip its value. These new methods gave significant speedups on benchmark problems related to industrial applications.

The existence of fast SAT solvers, coupled with Gunnar Stålmarck's new ideas about applying logic to computer design [see Swedish patent 467076 (1992)], led to the introduction of bounded model checking techniques by Armin Biere, Alessandro Cimatti, Edmund Clarke, and Yunshan Zhu [*LNCS* **1579** (1999), 193–207]. Satisfiability techniques had also been introduced to solve classical planning problems in artificial intelligence [Henry Kautz and Bart Selman, *Proc. European Conf. Artificial Intelligence* **10** (1992), 359–363]. Designers could now verify much larger models than had been possible with BDD methods.

The major breakthroughs appeared in a solver called Chaff [M. W. Moskewicz, C. F. Madigan, Y. Zhao, L. Zhang, and S. Malik, *ACM/IEEE Design Automation Conf.* **38** (2001), 530–535], which had two especially noteworthy innovations: (i) "VSIDS" (the Variable State Independent Decaying Sum heuristic), a surprisingly effective way to select decision literals, which also worked well with restarts, and which suggested the even better `ACT` heuristic of Algorithm C that soon replaced it; also (ii) lazy data structures with two watched literals per clause, which made unit propagation much faster with respect to large learned clauses. (A somewhat similar watching scheme, introduced earlier by H. Zhang and M. Stickel [*J. Automated Reasoning* **24** (2000), 277–296], had the disadvantage that it needed to be downdated while backtracking.)

These exciting developments sparked a revival of international SAT competitions, which have been held annually since 2002. The winner in 2002, BerkMin by E. Goldberg and Y. Novikov, has been described well in *Discrete Applied Mathematics* **155** (2007), 1549–1561. And year after year, these challenging contests have continued to spawn further progress. By 2010, more than twice as many benchmarks could be solved in a given period of time as in 2002, using the programs of 2002 and 2010 on the computers of 2010 [see M. Järvisalo, D. Le Berre, O. Roussel, and L. Simon, *AI Magazine* **33**,1 (Spring 2012), 89–94].

The overall champion in 2007 was `SATzilla`, which was actually not a separate SAT solver but rather a program that knew how to choose intelligently between *other* solvers on any given instance. `SATzilla` would first take a few seconds to compute basic features of a problem: the distribution of literals per clause and clauses per literal, the balance between positive and negative occurrences of
