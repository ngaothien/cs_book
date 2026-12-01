<!-- [Vol. 4B | Book Page 185 | PDF Page 205] -->
<a id="page-185"></a>

> *He reaps no satisfaction but from low and sensual objects,*
> *or from the indulgence of malignant passions.*
> — DAVID HUME, *The Sceptic* (1742)

> *I can't get no ...*
> — MICK JAGGER and KEITH RICHARDS, *Satisfaction* (1965)

## 7.2.2.2. Satisfiability

We turn now to one of the most fundamental problems of computer science: Given a Boolean formula $F(x_1, \ldots, x_n)$, expressed in so-called "conjunctive normal form" as an AND of ORs, can we "satisfy" $F$ by assigning values to its variables in such a way that $F(x_1, \ldots, x_n) = 1$? For example, the formula
$$F(x_1, x_2, x_3) = (x_1 \lor \bar{x}_2) \land (x_2 \lor x_3) \land (\bar{x}_1 \lor \bar{x}_3) \land (\bar{x}_1 \lor \bar{x}_2 \lor x_3) \tag{1}$$
is satisfied when $x_1 x_2 x_3 = 001$. But if we rule that solution out, by defining
$$G(x_1, x_2, x_3) = F(x_1, x_2, x_3) \land (x_1 \lor x_2 \lor \bar{x}_3), \tag{2}$$
then $G$ is unsatisfiable: It has no satisfying assignment.

Section 7.1.1 discussed the embarrassing fact that nobody has ever been able to come up with an efficient algorithm to solve the general satisfiability problem, in the sense that the satisfiability of any given formula of size $N$ could be decided in $N^{O(1)}$ steps. Indeed, the famous unsolved question "does $\text{P} = \text{NP}$?" is equivalent to asking whether such an algorithm exists. We will see in Section 7.9 that satisfiability is a natural progenitor of every NP-complete problem.\*

On the other hand enormous technical breakthroughs in recent years have led to amazingly good ways to approach the satisfiability problem. We now have algorithms that are much more efficient than anyone had dared to believe possible before the year 2000. These so-called "SAT solvers" are able to handle industrial-strength problems, involving millions of variables, with relative ease, and they've had a profound impact on many areas of research and development such as computer-aided verification. In this section we shall study the principles that underlie modern SAT-solving procedures.

---
\* At the present time very few people believe that $\text{P} = \text{NP}$ [see *SIGACT News* **43**, 2 (June 2012), 53–77]. In other words, almost everybody who has studied the subject thinks that satisfiability cannot be decided in polynomial time. The author of this book, however, suspects that $N^{O(1)}$-step algorithms do exist, yet that they're unknowable. Almost all polynomial time algorithms are so complicated that they lie beyond human comprehension, and could never be programmed for an actual computer in the real world. Existence is different from embodiment.

<!-- [Vol. 4B | Book Page 186 | PDF Page 206] -->
<a id="page-186"></a>

To begin, let's define the problem carefully and simplify the notation, so that our discussion will be as efficient as the algorithms that we'll be considering. Throughout this section we shall deal with *variables*, which are elements of any convenient set. Variables are often denoted by $x_1$, $x_2$, $x_3$, $\ldots$, as in (1); but any other symbols can also be used, like $a$, $b$, $c$, or even $d'''_{74}$. We will in fact often use the numerals $1$, $2$, $3$, $\ldots$ to stand for variables; and in many cases we'll find it convenient to write just $j$ instead of $x_j$, because it takes less time and less space if we don't have to write so many $x$'s. Thus '$2$' and '$x_2$' will mean the same thing in many of the discussions below.

A *literal* is either a variable or the complement of a variable. In other words, if $v$ is a variable, both $v$ and $\bar{v}$ are literals. If there are $n$ possible variables in some problem, there are $2n$ possible literals. If $l$ is the literal $\bar{x}_2$, which is also written $\bar{2}$, then the complement of $l$, denoted by $\bar{l}$, is $x_2$, which is also written $2$.

The variable that corresponds to a literal $l$ is denoted by $|l|$; thus we have $|v| = |\bar{v}| = v$ for every variable $v$. Sometimes we write $\pm v$ for a literal that is either $v$ or $\bar{v}$. We might also denote such a literal by $\sigma v$, where $\sigma$ is $\pm 1$. The literal $l$ is called *positive* if $|l| = l$; otherwise $|l| = \bar{l}$, and $l$ is said to be *negative*.

Two literals $l$ and $l'$ are *distinct* if $l \ne l'$. They are *strictly distinct* if $|l| \ne |l'|$. A set of literals $\{l_1, \ldots, l_k\}$ is strictly distinct if $|l_i| \ne |l_j|$ for $1 \le i < j \le k$.

The satisfiability problem, like all good problems, can be understood in many equivalent ways, and we will find it convenient to switch from one viewpoint to another as we deal with different aspects of the problem. Example (1) is an AND of clauses, where every clause is an OR of literals; but we might as well regard every clause as simply a *set* of literals, and a formula as a set of clauses. With that simplification, and with '$x_j$' identical to '$j$', Eq. (1) becomes
$$F = \bigl\{\{1, \bar{2}\}, \{2, 3\}, \{\bar{1}, \bar{3}\}, \{\bar{1}, \bar{2}, 3\}\bigr\}.$$
And we needn't bother to represent the clauses with braces and commas either; we can simply write out the literals of each clause. With that shorthand we're able to perceive the real essence of (1) and (2):
$$F = \{1\bar{2}, 23, \bar{1}\bar{3}, \bar{1}\bar{2}3\}, \qquad G = F \cup \{12\bar{3}\}. \tag{3}$$
Here $F$ is a set of four clauses, and $G$ is a set of five.

In this guise, the satisfiability problem is equivalent to a *covering problem*, analogous to the exact cover problems that we considered in Section 7.2.2.1: Let
$$T_n = \bigl\{\{x_1, \bar{x}_1\}, \{x_2, \bar{x}_2\}, \ldots, \{x_n, \bar{x}_n\}\bigr\} = \{1\bar{1}, 2\bar{2}, \ldots, n\bar{n}\}. \tag{4}$$
"Given a set $F = \{C_1, \ldots, C_m\}$, where each $C_i$ is a clause and each clause consists of literals based on the variables $\{x_1, \ldots, x_n\}$, find a set $L$ of $n$ literals that 'covers' $F \cup T_n$, in the sense that every clause contains at least one element of $L$." For example, the set $F$ in (3) is covered by $L = \{\bar{1}, \bar{2}, 3\}$, and so is the set $T_3$; hence $F$ is satisfiable. The set $G$ is covered by $\{1, \bar{1}, 2\}$ or $\{1, \bar{1}, 3\}$ or $\cdots$ or $\{\bar{2}, 3, \bar{3}\}$, but not by any three literals that also cover $T_3$; so $G$ is unsatisfiable.

Similarly, a family $F$ of clauses is satisfiable if and only if it can be covered by a set $L$ of *strictly distinct* literals.

<!-- [Vol. 4B | Book Page 187 | PDF Page 207] -->
<a id="page-187"></a>

If $F'$ is any formula obtained from $F$ by complementing one or more variables, it's clear that $F'$ is satisfiable if and only if $F$ is satisfiable. For example, if we replace $1$ by $\bar{1}$ and $2$ by $\bar{2}$ in (3) we obtain
$$F' = \{\bar{1}2, \bar{2}3, 1\bar{3}, 123\}, \qquad G' = F' \cup \{\bar{1}\bar{2}\bar{3}\}.$$
In this case $F'$ is *trivially* satisfiable, because each of its clauses contains a positive literal: Every such formula is satisfied by simply letting $L$ be the set of positive literals. Thus the satisfiability problem is the same as the problem of switching signs (or "polarities") so that no all-negative clauses remain.

Another problem equivalent to satisfiability is obtained by going back to the Boolean interpretation in (1) and complementing both sides of the equation. By De Morgan's laws 7.1.1–(11) and (12) we have
$$\overline{F}(x_1, x_2, x_3) = (\bar{x}_1 \land x_2) \lor (\bar{x}_2 \land \bar{x}_3) \lor (x_1 \land x_3) \lor (x_1 \land x_2 \land \bar{x}_3); \tag{5}$$
and $F\text{ is unsatisfiable} \iff F = 0 \iff \overline{F} = 1 \iff \overline{F}\text{ is a tautology}$. Consequently $F$ is satisfiable if and only if $\overline{F}$ is not a tautology: The tautology problem and the satisfiability problem are essentially the same.\*

Since the satisfiability problem is so important, we simply call it SAT. And instances of the problem such as (1), in which there are no clauses of length greater than $3$, are called 3SAT. In general, $k$SAT is the satisfiability problem restricted to instances where no clause has more than $k$ literals.

Clauses of length $1$ are called *unit clauses*, or unary clauses. Binary clauses, similarly, have length $2$; then come ternary clauses, quaternary clauses, and so forth. Going the other way, the *empty clause*, or nullary clause, has length $0$ and is denoted by $\epsilon$; it is always unsatisfiable. Short clauses are very important in algorithms for SAT, because they are easier to deal with than long clauses. But long clauses aren't necessarily bad; they're much easier to satisfy than the short ones.

A slight technicality arises when we consider clause length: The binary clause $(x_1 \lor \bar{x}_2)$ in (1) is equivalent to the ternary clause $(x_1 \lor x_1 \lor \bar{x}_2)$ as well as to $(x_1 \lor \bar{x}_2 \lor \bar{x}_2)$ and to longer clauses such as $(x_1 \lor x_1 \lor x_1 \lor \bar{x}_2)$; so we can regard it as a clause of *any* length $\ge 2$. But when we think of clauses as *sets* of literals rather than ORs of literals, we usually rule out multisets such as $11\bar{2}$ or $1\bar{2}\bar{2}$ that aren't sets; in that sense a binary clause is *not* a special case of a ternary clause. On the other hand, every binary clause $(x \lor y)$ can be replaced by *two* ternary clauses, $(x \lor y \lor z) \land (x \lor y \lor \bar{z})$, if $z$ is another variable; and every $k$-ary clause is equivalent to the AND of two $(k + 1)$-ary clauses. Therefore we can assume, if we like, that $k$SAT deals only with clauses whose length is exactly $k$.

A clause is tautological (always satisfied) if it contains both $v$ and $\bar{v}$ for some variable $v$. Tautological clauses can be denoted by $\wp$ (see exercise 7.1.4–222). They never affect a satisfiability problem; so we usually assume that the clauses input to a SAT-solving algorithm consist of strictly distinct literals.

When we discussed the 3SAT problem briefly in Section 7.1.1, we took a look at formula 7.1.1–(32), "the shortest interesting formula in 3CNF." In our new

---
\* Strictly speaking, TAUT is coNP-complete, while SAT is NP-complete; see Section 7.9.

<!-- [Vol. 4B | Book Page 188 | PDF Page 208] -->
<a id="page-188"></a>

shorthand, it consists of the following eight unsatisfiable clauses:
$$R = \{12\bar{3}, 23\bar{4}, 341, 4\bar{1}2, \bar{1}\bar{2}3, \bar{2}\bar{3}4, \bar{3}\bar{4}\bar{1}, \bar{4}1\bar{2}\}. \tag{6}$$
This set makes an excellent little test case, so we will refer to it frequently below. (The letter $R$ reminds us that it is based on R. L. Rivest's associative block design 6.5–(13).) The first seven clauses of $R$, namely
$$R' = \{12\bar{3}, 23\bar{4}, 341, 4\bar{1}2, \bar{1}\bar{2}3, \bar{2}\bar{3}4, \bar{3}\bar{4}\bar{1}\}, \tag{7}$$
also make nice test data; they are satisfied only by choosing the complements of the literals in the omitted clause, namely $\{4, \bar{1}, 2\}$. More precisely, the literals $4$, $\bar{1}$, and $2$ are necessary and sufficient to cover $R'$; we can also include either $3$ or $\bar{3}$ in the solution. Notice that (6) is symmetric under the cyclic permutation $1 \to 2 \to 3 \to 4 \to \bar{1} \to \bar{2} \to \bar{3} \to \bar{4} \to 1$ of literals; thus, omitting *any* clause of (6) gives a satisfiability problem equivalent to (7).

**A simple example.** SAT solvers are important because an enormous variety of problems can readily be formulated Booleanwise as ANDs of ORs. Let's begin with a little puzzle that leads to an instructive family of example problems: *Find a binary sequence $x_1 \ldots x_8$ that has no three equally spaced $0$s and no three equally spaced $1$s.* For example, the sequence $01001011$ almost works; but it doesn't qualify, because $x_2$, $x_5$, and $x_8$ are equally spaced $1$s.

If we try to solve this puzzle by backtracking manually through all 8-bit sequences in lexicographic order, we see that $x_1 x_2 = 00$ forces $x_3 = 1$. Then $x_1 x_2 x_3 x_4 x_5 x_6 x_7 = 0010011$ leaves us with no choice for $x_8$. A minute or two of further hand calculation reveals that the puzzle has just six solutions, namely
$$00110011,\; 01011010,\; 01100110,\; 10011001,\; 10100101,\; 11001100. \tag{8}$$
Furthermore it's easy to see that none of these solutions can be extended to a suitable binary sequence of length $9$. We conclude that *every binary sequence $x_1 \ldots x_9$ contains three equally spaced $0$s or three equally spaced $1$s*.

Notice now that the condition $x_2 x_5 x_8 \ne 111$ is the same as the Boolean clause $(\bar{x}_2 \lor \bar{x}_5 \lor \bar{x}_8)$, namely $\bar{2}\bar{5}\bar{8}$. Similarly $x_2 x_5 x_8 \ne 000$ is the same as $258$. So we have just verified that the following $32$ clauses are unsatisfiable:
$$\begin{gathered}
123, 234, \ldots, 789, 135, 246, \ldots, 579, 147, 258, 369, 159, \\
\bar{1}\bar{2}\bar{3}, \bar{2}\bar{3}\bar{4}, \ldots, \bar{7}\bar{8}\bar{9}, \bar{1}\bar{3}\bar{5}, \bar{2}\bar{4}\bar{6}, \ldots, \bar{5}\bar{7}\bar{9}, \bar{1}\bar{4}\bar{7}, \bar{2}\bar{5}\bar{8}, \bar{3}\bar{6}\bar{9}, \bar{1}\bar{5}\bar{9}.
\end{gathered} \tag{9}$$

This result is a special case of a general fact that holds for any given positive integers $j$ and $k$: *If $n$ is sufficiently large, every binary sequence $x_1 \ldots x_n$ contains either $j$ equally spaced $0$s or $k$ equally spaced $1$s (or both).* The smallest such $n$ is denoted by $W(j, k)$ in honor of B. L. van der Waerden, who proved an even more general result (see exercise 2.3.4.3–6): *If $n$ is sufficiently large, and if $k_0$, $\ldots$, $k_{b-1}$ are positive integers, every $b$-ary sequence $x_1 \ldots x_n$ contains $k_a$ equally spaced $a$'s for some digit $a$, $0 \le a < b$.* The least such $n$ is $W(k_0, \ldots, k_{b-1})$.

Let us accordingly define the following set of clauses when $j, k, n > 0$:
$$\begin{aligned}
\textit{waerden}(j, k; n) &= \bigl\{(x_i \lor x_{i+d} \lor \cdots \lor x_{i+(j-1)d}) \bigm| 1 \le i \le n - (j - 1)d,\; d \ge 1\bigr\} \\
&\cup \bigl\{(\bar{x}_i \lor \bar{x}_{i+d} \lor \cdots \lor \bar{x}_{i+(k-1)d}) \bigm| 1 \le i \le n - (k - 1)d,\; d \ge 1\bigr\}.
\end{aligned} \tag{10}$$

<!-- [Vol. 4B | Book Page 189 | PDF Page 209] -->
<a id="page-189"></a>

The $32$ clauses in (9) are $\textit{waerden}(3, 3; 9)$; and in general $\textit{waerden}(j, k; n)$ is an appealing instance of SAT, satisfiable if and only if $n < W(j, k)$.

It's obvious that $W(1, k) = k$ and $W(2, k) = 2k - [k\text{ even}]$; but when $j$ and $k$ exceed $2$ the numbers $W(j, k)$ are quite mysterious. We've seen that $W(3, 3) = 9$, and the following nontrivial values are currently known:
$$\begin{array}{r@{\;=\;}*{17}{c}}
k & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 \\
W(3, k) & 9 & 18 & 22 & 32 & 46 & 58 & 77 & 97 & 114 & 135 & 160 & 186 & 218 & 238 & 279 & 312 & 349 \\
W(4, k) & 18 & 35 & 55 & 73 & 109 & 146 & 309 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} \\
W(5, k) & 22 & 55 & 178 & 206 & 260 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} \\
W(6, k) & 32 & 73 & 206 & 1132 & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?} & \text{\tiny ?}
\end{array}$$
V. Chvátal inaugurated the study of $W(j, k)$ by computing the values for $j + k \le 9$ as well as $W(3, 7)$ [*Combinatorial Structures and Their Applications* (1970), 31–33]. Most of the large values in this table have been calculated by state-of-the-art SAT solvers [see M. Kouril and J. L. Paul, *Experimental Math.* **17** (2008), 53–61; M. Kouril, *Integers* **12** (2012), A46:1–A46:13]. The table entries for $j = 3$ suggest that we might have $W(3, k) < k^2$ when $k > 4$, but that isn't true: SAT solvers have also been used to establish the lower bounds
$$\begin{array}{r*{11}{c}}
k = & 20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 & 29 & 30 \\
W(3, k) \ge & 389 & 416 & 464 & 516 & 593 & 656 & 727 & 770 & 827 & 868 & 903
\end{array}$$
(which might in fact be the true values for this range of $k$); see T. Ahmed, O. Kullmann, and H. Snevily [*Discrete Applied Math.* **174** (2014), 27–51].

Notice that the literals in every clause of $\textit{waerden}(j, k; n)$ have the same sign: They're either all positive or all negative. Does this "monotonic" property make the SAT problem any easier? Unfortunately, no: Exercise 10 proves that *any* set of clauses can be converted to an equivalent set of monotonic clauses.

**Exact covering.** The exact cover problems that we solved with "dancing links" in Section 7.2.2.1 can easily be reformulated as instances of SAT and handed off to SAT solvers. For example, let's look again at Langford pairs, the task of placing two $1$s, two $2$s, $\ldots$, two $n$'s into $2n$ slots so that exactly $k$ slots intervene between the two appearances of $k$, for each $k$. The corresponding exact cover problem when $n = 3$ has nine items and eight options (see 7.2.2.1–(17)):
$$`d_1\,s_1\,s_3\text{'},\; `d_1\,s_2\,s_4\text{'},\; `d_1\,s_3\,s_5\text{'},\; `d_1\,s_4\,s_6\text{'},\; `d_2\,s_1\,s_4\text{'},\; `d_2\,s_2\,s_5\text{'},\; `d_2\,s_3\,s_6\text{'},\; `d_3\,s_1\,s_5\text{'}. \tag{11}$$
The items are $d_i$ for $1 \le i \le 3$ and $s_j$ for $1 \le j \le 6$; the option '$d_i\,s_j\,s_k$' means that digit $i$ is placed in slots $j$ and $k$. Left-right symmetry allows us to omit the option '$d_3\,s_2\,s_6$' from this specification.

We want to select options of (11) so that each item appears just once. Let the Boolean variable $x_j$ mean 'select option $j$', for $1 \le j \le 8$; the problem is then to satisfy the nine constraints
$$\begin{aligned}
S_1(x_1, x_2, x_3, x_4) &\land S_1(x_5, x_6, x_7) \land S_1(x_8) \\
&\land S_1(x_1, x_5, x_8) \land S_1(x_2, x_6) \land S_1(x_1, x_3, x_7) \\
&\qquad\qquad \land S_1(x_2, x_4, x_5) \land S_1(x_3, x_6, x_8) \land S_1(x_4, x_7),
\end{aligned} \tag{12}$$

<!-- [Vol. 4B | Book Page 190 | PDF Page 210] -->
<a id="page-190"></a>

one for each item. (Here, as usual, $S_1(y_1, \ldots, y_p)$ denotes the symmetric function $[y_1 + \cdots + y_p = 1]$.) For example, we must have $x_5 + x_6 + x_7 = 1$, because item $d_2$ appears in options $5$, $6$, and $7$ of (11).

One of the simplest ways to express the symmetric Boolean function $S_1$ as an AND of ORs is to use $1 + \binom{p}{2}$ clauses:
$$S_1(y_1, \ldots, y_p) = (y_1 \lor \cdots \lor y_p) \land \bigwedge_{1 \le j < k \le p} (\bar{y}_j \lor \bar{y}_k). \tag{13}$$
"At least one of the $y$'s is true, but not two." Then (12) becomes, in shorthand,
$$\begin{aligned}
\bigl\{1234, \bar{1}\bar{2}, \bar{1}\bar{3}, \bar{1}\bar{4}, \bar{2}\bar{3}, \bar{2}\bar{4}, \bar{3}\bar{4}, 567, \bar{5}\bar{6}, \bar{5}\bar{7}, \bar{6}\bar{7}, 8,& \\
158, \bar{1}\bar{5}, \bar{1}\bar{8}, \bar{5}\bar{8}, 26, \bar{2}\bar{6}, 137, \bar{1}\bar{3}, \bar{1}\bar{7}, \bar{3}\bar{7},& \\
245, \bar{2}\bar{4}, \bar{2}\bar{5}, \bar{4}\bar{5}, 368, \bar{3}\bar{6}, \bar{3}\bar{8}, \bar{6}\bar{8}, 47, \bar{4}\bar{7}&\bigr\};
\end{aligned} \tag{14}$$
we shall call these clauses $\textit{langford}(3)$. (Notice that only $30$ of them are actually distinct, because $\bar{1}\bar{3}$ and $\bar{2}\bar{4}$ appear twice.) Exercise 13 defines $\textit{langford}(n)$; we know from exercise 7–1 that $\textit{langford}(n)\text{ is satisfiable} \iff n \bmod 4 = 0\text{ or } 3$.

The unary clause $8$ in (14) tells us immediately that $x_8 = 1$. Then from the binary clauses $\bar{1}\bar{8}$, $\bar{5}\bar{8}$, $\bar{3}\bar{8}$, $\bar{6}\bar{8}$ we have $x_1 = x_5 = x_3 = x_6 = 0$. The ternary clause $137$ then implies $x_7 = 1$; finally $x_4 = 0$ (from $\bar{4}\bar{7}$) and $x_2 = 1$ (from $1234$). Options $8$, $7$, and $2$ of (11) now give us the desired Langford pairing $3\,1\,2\,1\,3\,2$.

Incidentally, the function $S_1(y_1, y_2, y_3, y_4, y_5)$ can also be expressed as
$$\begin{aligned}
(y_1 \lor y_2 \lor y_3 \lor y_4 \lor y_5) &\land (\bar{y}_1 \lor \bar{y}_2) \land (\bar{y}_1 \lor \bar{y}_3) \land (\bar{y}_1 \lor \bar{t}) \\
&\land (\bar{y}_2 \lor \bar{y}_3) \land (\bar{y}_2 \lor \bar{t}) \land (\bar{y}_3 \lor \bar{t}) \land (t \lor \bar{y}_4) \land (t \lor \bar{y}_5) \land (\bar{y}_4 \lor \bar{y}_5),
\end{aligned}$$
where $t$ is a new variable. In general, if $p$ gets big, it's possible to express $S_1(y_1, \ldots, y_p)$ with only $3p - 5$ clauses instead of $\binom{p}{2} + 1$, by using $\lfloor(p - 3)/2\rfloor$ new variables as explained in exercise 12. When this alternative encoding is used to represent Langford pairs of order $n$, we'll call the resulting clauses $\textit{langford}'(n)$.

Do SAT solvers do a better job with the clauses $\textit{langford}(n)$ or $\textit{langford}'(n)$? Stay tuned: We'll find out later.

**Coloring a graph.** The classical problem of coloring a graph with at most $d$ colors is another rich source of benchmark examples for SAT solvers. If the graph has $n$ vertices $V$, we can introduce $nd$ variables $v_j$, for $v \in V$ and $1 \le j \le d$, signifying that $v$ has color $j$; the resulting clauses are quite simple:
$$\begin{aligned}
(v_1 \lor v_2 \lor \cdots \lor v_d) &\text{ for } v \in V \text{ ("every vertex has at least one color"); } \tag{15} \\
(\bar{u}_j \lor \bar{v}_j) &\text{ for } u \mathrel{\text{---}} v,\; 1 \le j \le d \text{ ("adjacent vertices have different colors"). } \tag{16}
\end{aligned}$$
We could also add $n\binom{d}{2}$ additional so-called *exclusion clauses*
$$(\bar{v}_i \lor \bar{v}_j) \text{ for } v \in V,\; 1 \le i < j \le d \text{ ("every vertex has at most one color"); } \tag{17}$$
but they're optional, because vertices with more than one color are harmless. Indeed, if we find a solution with $v_1 = v_2 = 1$, we'll be extra happy, because it gives us *two* legal ways to color vertex $v$. (See exercise 14.)


<!-- [Vol. 4B | Book Page 191 | PDF Page 211] -->
<a id="page-191"></a>

![Fig. 76. The McGregor graph of order 10. Each region of this "map" is identified by a two-digit hexadecimal code. Can you color the regions with four colors, never using the same color for two adjacent regions?](../../assets/vol4b/v4b_p191_fig_76_mcgregor.png)

**Fig. 76.** The McGregor graph of order $10$. Each region of this "map" is identified by a two-digit hexadecimal code. Can you color the regions with four colors, never using the same color for two adjacent regions?

Martin Gardner astonished the world in 1975 when he reported [*Scientific American* **232**, 4 (April 1975), 126–130] that a proper coloring of the planar map in Fig. 76 requires *five* distinct colors, thereby disproving the longstanding four-color conjecture. (In that same column he also cited several other "facts" supposedly discovered in 1974: (i) $e^{\pi\sqrt{163}}$ is an integer; (ii) pawn-to-king-rook-4 ('h4') is a winning first move in chess; (iii) the theory of special relativity is fatally flawed; (iv) Leonardo da Vinci invented the flush toilet; and (v) Robert Ripoff devised a motor that is powered entirely by psychic energy. Thousands of readers failed to notice that they had been April Fooled!)

The map in Fig. 76 actually *can* be 4-colored; you are hereby challenged to discover a suitable way to do this, before turning to the answer of exercise 18. Indeed, the four-color conjecture became the Four Color Theorem in 1976, as mentioned in Section 7. Fortunately that result was still unknown in April of 1975; otherwise this interesting graph would probably never have appeared in print. McGregor's graph has $110$ vertices (regions) and $324$ edges (adjacencies between regions); hence (15) and (16) yield $110 + 1296 = 1406$ clauses on $440$ variables, which a modern SAT solver can polish off quickly.

We can also go much further and solve problems that would be extremely difficult by hand. For example, we can add constraints to limit the number of regions that receive a particular color. Randal Bryant exploited this idea in 2010 to discover that there's a four-coloring of Fig. 76 that uses one of the colors only $7$ times (see exercise 17). His coloring is, in fact, unique, and it leads to an explicit way to 4-color the McGregor graphs of all orders $n \ge 3$ (exercise 18).

Such additional constraints can be generated in many ways. We could, for instance, append $\binom{110}{8}$ clauses, one for every choice of $8$ regions, specifying that those $8$ regions aren't all colored $1$. But no, we'd better scratch that idea: $\binom{110}{8} = 409{,}705{,}619{,}895$. Even if we restricted ourselves to the $74{,}792{,}876{,}790$ sets of $8$ regions that are *independent*, we'd be dealing with far too many clauses.

<!-- [Vol. 4B | Book Page 192 | PDF Page 212] -->
<a id="page-192"></a>

An interesting SAT-oriented way to ensure that $x_1 + \cdots + x_n$ is at most $r$, which works well when $n$ and $r$ are rather large, was found by C. Sinz [*LNCS* **3709** (2005), 827–831]. His method introduces $(n - r)r$ new variables $s_j^k$ for $1 \le j \le n - r$ and $1 \le k \le r$. If $F$ is any satisfiability problem and if we add the $(n - r - 1)r + (n - r)(r + 1)$ clauses
$$\begin{aligned}
(\bar{s}_j^k \lor s_{j+1}^k), \qquad &\text{for } 1 \le j < n - r \text{ and } 1 \le k \le r, \tag{18} \\
(\bar{x}_{j+k} \lor \bar{s}_j^k \lor s_j^{k+1}), \qquad &\text{for } 1 \le j \le n - r \text{ and } 0 \le k \le r, \tag{19}
\end{aligned}$$
where $\bar{s}_j^k$ is omitted when $k = 0$ and $s_j^{k+1}$ is omitted when $k = r$, then the new set of clauses is satisfiable if and only if $F$ is satisfiable with $x_1 + \cdots + x_n \le r$. (See exercise 26.) With this scheme we can limit the number of red-colored regions of McGregor's graph to at most $7$ by appending $1538$ clauses in $721$ new variables.

Another way to achieve the same goal, which turns out to be even better, has been proposed by O. Bailleux and Y. Boufkhad [*LNCS* **2833** (2003), 108–122]. Their method is a bit more difficult to describe, but still easy to implement: Consider a complete binary tree that has $n - 1$ internal nodes numbered $1$ through $n - 1$, and $n$ leaves numbered $n$ through $2n - 1$; the children of node $k$, for $1 \le k < n$, are nodes $2k$ and $2k + 1$ (see 2.3.4.5–(5)). We form new variables $b_j^k$ for $1 < k < n$ and $1 \le j \le t_k$, where $t_k$ is the minimum of $r$ and the number of leaves below node $k$. Then the following clauses, explained in exercise 27, do the job:
$$\begin{aligned}
(\bar{b}_i^{2k} \lor \bar{b}_j^{2k+1} \lor b_{i+j}^k), \;\; &\text{for } 0 \le i \le t_{2k},\; 0 \le j \le t_{2k+1},\; 1 \le i + j \le t_k + 1,\; 1 < k < n; \tag{20} \\
(\bar{b}_i^2 \lor \bar{b}_j^3), \qquad\;\; &\text{for } 0 \le i \le t_2,\; 0 \le j \le t_3,\; i + j = r + 1. \tag{21}
\end{aligned}$$
In these formulas we let $t_k = 1$ and $b_1^k = x_{k-n+1}$ for $n \le k < 2n$; all literals $\bar{b}_0^k$ and $b_{r+1}^k$ are to be omitted. Applying (20) and (21) to McGregor's graph, with $n = 110$ and $r = 7$, yields just $1216$ new clauses in $399$ new variables.

The same ideas apply when we want to ensure that $x_1 + \cdots + x_n$ is *at least* $r$, because of the identity $S_{\ge r}(x_1, \ldots, x_n) = S_{\le n-r}(\bar{x}_1, \ldots, \bar{x}_n)$. And exercise 30 considers the case of equality, when our goal is to make $x_1 + \cdots + x_n = r$. We'll discuss other encodings of such cardinality constraints below.

**Factoring integers.** Next on our agenda is a family of SAT instances with quite a different flavor. *Given an $(m + n)$-bit binary integer $z = (z_{m+n} \ldots z_2 z_1)_2$, do there exist integers $x = (x_m \ldots x_1)_2$ and $y = (y_n \ldots y_1)_2$ such that $z = x \times y$?* For example, if $m = 2$ and $n = 3$, we want to invert the binary multiplication
$$\begin{array}{r@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c}
& & & y_3 & y_2 & y_1 \\
\times & & & & x_2 & x_1 \\ \cline{2-6}
& & & a_3 & a_2 & a_1 \\
& & b_3 & b_2 & b_1 & \\ \cline{2-5}
& c_3 & c_2 & c_1 & & \\ \cline{2-6}
& z_5 & z_4 & z_3 & z_2 & z_1
\end{array}
\qquad
\begin{aligned}
(a_3 a_2 a_1)_2 &= (y_3 y_2 y_1)_2 \times x_1 \\
(b_3 b_2 b_1)_2 &= (y_3 y_2 y_1)_2 \times x_2
\end{aligned}
\qquad
\begin{aligned}
z_1 &= a_1 \\
(c_1 z_2)_2 &= a_2 + b_1 \\
(c_2 z_3)_2 &= a_3 + b_2 + c_1 \\
(c_3 z_4)_2 &= b_3 + c_2 \\
z_5 &= c_3
\end{aligned} \tag{22}$$
when the $z$ bits are given. This problem is satisfiable when $z = 21 = (10101)_2$, in the sense that suitable binary values $x_1$, $x_2$, $y_1$, $y_2$, $y_3$, $a_1$, $a_2$, $a_3$, $b_1$, $b_2$, $b_3$, $c_1$, $c_2$, $c_3$ do satisfy these equations. But it's unsatisfiable when $z = 19 = (10011)_2$.

<!-- [Vol. 4B | Book Page 193 | PDF Page 213] -->
<a id="page-193"></a>

Arithmetical calculations like (22) are easily expressed in terms of clauses that can be fed to a SAT solver: We first specify the computation by constructing a Boolean chain, then we encode each step of the chain in terms of a few clauses. One such chain, if we identify $a_1$ with $z_1$ and $c_3$ with $z_5$, is
$$\begin{array}{l@{\quad}l@{\quad}l@{\quad}l@{\quad}l@{\quad}l}
z_1 \leftarrow x_1 \land y_1, & b_1 \leftarrow x_2 \land y_1, & z_2 \leftarrow a_2 \oplus b_1, & s \leftarrow a_3 \oplus b_2, & z_3 \leftarrow s \oplus c_1, & z_4 \leftarrow b_3 \oplus c_2, \\
a_2 \leftarrow x_1 \land y_2, & b_2 \leftarrow x_2 \land y_2, & c_1 \leftarrow a_2 \land b_1, & p \leftarrow a_3 \land b_2, & q \leftarrow s \land c_1, & z_5 \leftarrow b_3 \land c_2, \\
a_3 \leftarrow x_1 \land y_3, & b_3 \leftarrow x_2 \land y_3, & & & c_2 \leftarrow p \lor q, &
\end{array} \tag{23}$$
using a "full adder" to compute $c_2 z_3$ and "half adders" to compute $c_1 z_2$ and $c_3 z_4$ (see 7.1.2–(23) and (24)). And that chain is equivalent to the $49$ clauses
$$(x_1 \lor \bar{z}_1) \land (y_1 \lor \bar{z}_1) \land (\bar{x}_1 \lor \bar{y}_1 \lor z_1) \land \cdots \land (\bar{b}_3 \lor \bar{c}_2 \lor \bar{z}_4) \land (b_3 \lor \bar{z}_5) \land (c_2 \lor \bar{z}_5) \land (\bar{b}_3 \lor \bar{c}_2 \lor z_5)$$
obtained by expanding the elementary computations according to simple rules:
$$\begin{aligned}
t \leftarrow u \land v &\text{ becomes } (u \lor \bar{t}) \land (v \lor \bar{t}) \land (\bar{u} \lor \bar{v} \lor t); \\
t \leftarrow u \lor v &\text{ becomes } (\bar{u} \lor t) \land (\bar{v} \lor t) \land (u \lor v \lor \bar{t}); \\
t \leftarrow u \oplus v &\text{ becomes } (\bar{u} \lor v \lor t) \land (u \lor \bar{v} \lor t) \land (u \lor v \lor \bar{t}) \land (\bar{u} \lor \bar{v} \lor \bar{t}).
\end{aligned} \tag{24}$$
To complete the specification of this factoring problem when, say, $z = (10101)_2$, we simply append the unary clauses $(z_5) \land (\bar{z}_4) \land (z_3) \land (\bar{z}_2) \land (z_1)$.

Logicians have known for a long time that computational steps can readily be expressed as conjunctions of clauses. Rules such as (24) are now called *Tseytin encoding*, after Gregory Tseytin (1966). Our representation of a small five-bit factorization problem in $49 + 5$ clauses may not seem very efficient; but we will see shortly that $m$-bit by $n$-bit factorization corresponds to a satisfiability problem with fewer than $6mn$ variables, and fewer than $20mn$ clauses of length $3$ or less.

> *Even if the system has hundreds or thousands of formulas,*
> *it can be put into the conjunctive normal form "piece by piece",*
> *without any "multiplying out."*
> — MARTIN DAVIS and HILARY PUTNAM (1958)

Suppose $m \le n$. The easiest way to set up Boolean chains for multiplication is probably to use a scheme that goes back to John Napier's *Rabdologiæ* (Edinburgh, 1617), pages 137–143, as modernized by Luigi Dadda [*Alta Frequenza* **34** (1964), 349–356]: First we form all $mn$ products $x_i \land y_j$, putting every such bit into $\textit{bin}[i + j]$, which is one of $m + n$ "bins" that hold bits to be added for a particular power of $2$ in the binary number system. The bins will contain respectively $(0, 1, 2, \ldots, m, m, \ldots, m, \ldots, 2, 1)$ bits at this point, with $n - m + 1$ occurrences of "$m$" in the middle. Now we look at $\textit{bin}[k]$ for $k = 2$, $3$, $\ldots\,$. If $\textit{bin}[k]$ contains a single bit $b$, we simply set $z_{k-1} \leftarrow b$. If it contains two bits $\{b, b'\}$, we use a half adder to compute $z_{k-1} \leftarrow b \oplus b'$, $c \leftarrow b \land b'$, and we put the carry bit $c$ into $\textit{bin}[k + 1]$. Otherwise $\textit{bin}[k]$ contains $t \ge 3$ bits; we choose any three of them, say $\{b, b', b''\}$, and remove them from the bin. With a full adder we then compute $r \leftarrow b \oplus b' \oplus b''$ and $c \leftarrow \langle bb'b'' \rangle$, so that $b + b' + b'' = r + 2c$; and we put $r$ into $\textit{bin}[k]$, $c$ into $\textit{bin}[k + 1]$. This decreases $t$ by $2$, so eventually we will have computed $z_{k-1}$. Exercise 41 quantifies the exact amount of calculation involved.

<!-- [Vol. 4B | Book Page 194 | PDF Page 214] -->
<a id="page-194"></a>

This method of encoding multiplication into clauses is quite flexible, since we're allowed to choose *any* three bits from $\textit{bin}[k]$ whenever four or more bits are present. We could use a first-in-first-out strategy, always selecting bits from the "rear" and placing their sum at the "front"; or we could work last-in-first-out, essentially treating $\textit{bin}[k]$ as a stack instead of a queue. We could also select the bits randomly, to see if this makes our SAT solver any happier. Later in this section we'll refer to the clauses that represent the factoring problem by calling them $\textit{factor\_fifo}(m, n, z)$, $\textit{factor\_lifo}(m, n, z)$, or $\textit{factor\_rand}(m, n, z, s)$, respectively, where $s$ is a seed for the random number generator used to generate them.

It's somewhat mind-boggling to realize that numbers can be factored without using any number theory! No greatest common divisors, no applications of Fermat's theorems, etc., are anywhere in sight. We're providing no hints to the solver except for a bunch of Boolean formulas that operate almost blindly at the bit level. Yet factors are found.

Of course we can't expect this method to compete with the sophisticated factorization algorithms of Section 4.5.4. But the problem of factoring does demonstrate the great versatility of clauses. And its clauses can be combined with *other* constraints that go well beyond any of the problems we've studied before.

**Fault testing.** Lots of things can go wrong when computer chips are manufactured in the "real world," so engineers have long been interested in constructing test patterns to check the validity of a particular circuit. For example, suppose that all but one of the logical elements are functioning properly in some chip; the bad one, however, is stuck: Its output is constant, always the same regardless of the inputs that it is given. Such a failure is called a *single-stuck-at fault*.

![Fig. 77. A circuit that corresponds to (23).](../../assets/vol4b/v4b_p194_fig_77_circuit.png)

**Fig. 77.** A circuit that corresponds to (23).

Figure 77 illustrates a typical digital circuit in detail: It implements the $15$ Boolean operations of (23) as a network that produces five output signals $z_5 z_4 z_3 z_2 z_1$ from the five inputs $y_3 y_2 y_1 x_2 x_1$. In addition to having $15$ AND, OR, and XOR gates, each of which transforms two inputs into one output, it has $15$ "fanout" gates (indicated by dots at junction points), each of which splits one input into two outputs. As a result it comprises $50$ potentially distinct logical signals, one for each internal "wire." Exercise 47 shows that a circuit with $m$ outputs, $n$ inputs, and $g$ conventional 2-to-1 gates will have $g + m - n$ fanout gates and $3g + 2m - n$ wires. A circuit with $w$ wires has $2w$ possible single-stuck-at faults, namely $w$ faults in which the signal on a wire is stuck at $0$ and $w$ more on which it is stuck at $1$.

Table 1 shows $101$ scenarios that are possible when the $50$ wires of Fig. 77 are activated by one particular sequence of inputs, assuming that at

<!-- [Vol. 4B | Book Page 195 | PDF Page 215] -->
<a id="page-195"></a>

**Table 1**
SINGLE-STUCK-AT FAULTS IN FIGURE 77 WHEN $x_2 x_1 = 11$, $y_3 y_2 y_1 = 110$

![Table 1: Single-stuck-at faults in Figure 77](../../assets/vol4b/v4b_p195_table_1_faults.png)

$$\begin{array}{r@{\;\leftarrow\;}l@{\;\;}c@{\;\;}l}
\multicolumn{2}{l}{} & \text{OK} & x_1\,x_1^1\,x_1^2\,x_1^3\,x_1^4\,x_2\,x_2^1\,x_2^2\,x_2^3\,x_2^4\,y_1\,y_1^1\,y_1^2\,y_2\,y_2^1\,y_2^2\,y_3\,y_3^1\,y_3^2\,z_1\,a_2\,a_2^1\,a_2^2\,a_3\,a_3^1\,a_3^2\,b_1\,b_1^1\,b_1^2\,b_2\,b_2^1\,b_2^2\,b_3\,b_3^1\,b_3^2\,z_2\,c_1\,c_1^1\,c_1^2\,s\,s^1\,s^2\,p\,z_3\,q\,c_2\,c_2^1\,c_2^2\,z_4\,z_5 \\ \hline
x_1 & \text{input} & 1 & \mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^1 & x_1 & 1 & \mathtt{01}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^2 & x_1 & 1 & \mathtt{0111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^3 & x_1^1 & 1 & \mathtt{010111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_1^4 & x_1^1 & 1 & \mathtt{01011111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2 & \text{input} & 1 & \mathtt{1111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^1 & x_2 & 1 & \mathtt{111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^2 & x_2 & 1 & \mathtt{11111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^3 & x_2^1 & 1 & \mathtt{1111111111010111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
x_2^4 & x_2^1 & 1 & \mathtt{111111111101011111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111111111111111} \\
y_1 & \text{input} & 0 & \mathtt{00000000000000000000}\mathbf{01}\mathtt{000000000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_1^1 & y_1 & 0 & \mathtt{0000000000000000000001}\mathbf{01}\mathtt{0000000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_1^2 & y_1 & 0 & \mathtt{000000000000000000000100}\mathbf{01}\mathtt{00000000000000000000000000000000000000000000000000000000000000000000000000} \\
y_2 & \text{input} & 1 & \mathtt{11111111111111111111111111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111111111} \\
y_2^1 & y_2 & 1 & \mathtt{1111111111111111111111111101}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111111111} \\
y_2^2 & y_2 & 1 & \mathtt{111111111111111111111111110111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111111111} \\
y_3 & \text{input} & 1 & \mathtt{11111111111111111111111111111111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111111111111111} \\
y_3^1 & y_3 & 1 & \mathtt{1111111111111111111111111111111101}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111111111} \\
y_3^2 & y_3 & 1 & \mathtt{111111111111111111111111111111110111}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111111111} \\
z_1 & x_1^2 \land y_1^1 & 0 & \mathtt{00000000000000000000010100000000000000}\mathbf{01}\mathtt{000000000000000000000000000000000000000000000000000000000000} \\
a_2 & x_1^3 \land y_2^1 & 1 & \mathtt{0101110111111111111111111101011111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111111111} \\
a_2^1 & a_2 & 1 & \mathtt{010111011111111111111111110101111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111111111} \\
a_2^2 & a_2 & 1 & \mathtt{01011101111111111111111111010111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111111111} \\
a_3 & x_1^4 \land y_3^1 & 1 & \mathtt{0101111101111111111111111111111101011111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111111111111111} \\
a_3^1 & a_3 & 1 & \mathtt{010111110111111111111111111111110101111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111111111111111} \\
a_3^2 & a_3 & 1 & \mathtt{01011111011111111111111111111111010111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111111111111111} \\
b_1 & x_2^2 \land y_1^2 & 0 & \mathtt{0000000000000000000001000100000000000000000000000000}\mathbf{01}\mathtt{0000000000000000000000000000000000000000000000} \\
b_1^1 & b_1 & 0 & \mathtt{000000000000000000000100010000000000000000000000000001}\mathbf{01}\mathtt{00000000000000000000000000000000000000000000} \\
b_1^2 & b_1 & 0 & \mathtt{00000000000000000000010001000000000000000000000000000100}\mathbf{01}\mathtt{000000000000000000000000000000000000000000} \\
b_2 & x_2^3 \land y_2^2 & 1 & \mathtt{1111111111010111011111111101110111111111111111111111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111111111} \\
b_2^1 & b_2 & 1 & \mathtt{111111111101011101111111110111011111111111111111111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111111111} \\
b_2^2 & b_2 & 1 & \mathtt{11111111110101110111111111011101111111111111111111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111111111} \\
b_3 & x_2^4 \land y_3^2 & 1 & \mathtt{1111111111010111110111111111111101110111111111111111111111111111}\mathbf{01}\mathtt{1111111111111111111111111111111111} \\
b_3^1 & b_3 & 1 & \mathtt{111111111101011111011111111111110111011111111111111111111111111101}\mathbf{01}\mathtt{11111111111111111111111111111111} \\
b_3^2 & b_3 & 1 & \mathtt{11111111110101111101111111111111011101111111111111111111111111110111}\mathbf{01}\mathtt{111111111111111111111111111111} \\
z_2 & a_2^1 \oplus b_1^1 & 1 & \mathtt{0101110111111111111110111001011111111111010111111111101011111111111111}\mathbf{01}\mathtt{1111111111111111111111111111} \\
c_1 & a_2^2 \land b_1^2 & 0 & \mathtt{000000000000000000000100010000000000000000000000000001000100000000000000}\mathbf{01}\mathtt{00000000000000000000000000} \\
c_1^1 & c_1 & 0 & \mathtt{00000000000000000000010001000000000000000000000000000100010000000000000001}\mathbf{01}\mathtt{000000000000000000000000} \\
c_1^2 & c_1 & 0 & \mathtt{0000000000000000000001000100000000000000000000000000010001000000000000000100}\mathbf{01}\mathtt{0000000000000000000000} \\
s & a_3^1 \oplus b_2^1 & 0 & \mathtt{101000001010100010000000001000101010000000000010100000000010100000000000000000}\mathbf{01}\mathtt{00000000000000000000} \\
s^1 & s & 0 & \mathtt{10100000101010001000000000100010101000000000001010000000001010000000000000000001}\mathbf{01}\mathtt{000000000000000000} \\
s^2 & s & 0 & \mathtt{1010000010101000100000000010001010100000000000101000000000101000000000000000000100}\mathbf{01}\mathtt{0000000000000000} \\
p & a_3^2 \land b_2^2 & 1 & \mathtt{010111110101011101111111110111010101111111111101110111111101110111111111111111111111}\mathbf{01}\mathtt{11111111111111} \\
z_3 & s^1 \oplus c_1^1 & 0 & \mathtt{10100000101010001000010001100010101000000000001010000100011010000000000001010001010000}\mathbf{01}\mathtt{000000000000} \\
q & s^2 \land c_1^2 & 0 & \mathtt{0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000}\mathbf{01}\mathtt{0000000000} \\
c_2 & p \lor q & 1 & \mathtt{010111110101011101111111110111010101111111111101110111111101110111111111111111111111011111}\mathbf{01}\mathtt{11111111} \\
c_2^1 & c_2 & 1 & \mathtt{01011111010101110111111111011101010111111111110111011111110111011111111111111111111101111101}\mathbf{01}\mathtt{111111} \\
c_2^2 & c_2 & 1 & \mathtt{0101111101010111011111111101110101011111111111011101111111011101111111111111111111110111110111}\mathbf{01}\mathtt{1111} \\
z_4 & b_3^1 \oplus c_2^1 & 0 & \mathtt{101000001000000010100000001000100010100000000010001000000010001010100000000000000000100000101000}\mathbf{01}\mathtt{00} \\
z_5 & b_3^2 \land c_2^2 & 1 & \mathtt{01011111010101110101111111011101010101111111110111011111110111010111011111111111111101111101110111}\mathbf{01} \\ \hline
\end{array}$$

most one stuck-at fault is present. The column headed $\text{OK}$ shows the correct behavior of the Boolean chain (which nicely multiplies $x = 3$ by $y = 6$ and obtains $z = 18$). We can call these the "default" values, because, well, they have no faults. The other $100$ columns show what happens if all but one of the $50$ wires have error-free signals; the two columns under $b_2^1$, for example, illustrate the results when the rightmost wire that fans out from gate $b_2$ is stuck at $0$ or $1$. Each row is obtained bitwise from previous rows or inputs, except that the boldface digits are forced. When a boldface value agrees with the default, its entire column is correct; otherwise errors might propagate. All values above the bold diagonal match the defaults.

If we want to test a chip that has $n$ inputs and $m$ outputs, we're allowed to apply test patterns to the inputs and see what outputs are produced. Close

<!-- [Vol. 4B | Book Page 196 | PDF Page 216] -->
<a id="page-196"></a>

inspection shows, for instance, that the pattern considered in Table 1 doesn't detect an error when $q$ is stuck at $1$, even though $q$ should be $0$, because all five output bits $z_5 z_4 z_3 z_2 z_1$ are correct in spite of that error. In fact, the value of $c_2 \leftarrow p \lor q$ is unaffected by a bad $q$, because $p = 1$ in this example. Similarly, the fault "$x_1^2$ stuck at $0$" doesn't propagate into $z_1 \leftarrow x_1^2 \land y_1^1$ because $y_1^1 = 0$. Altogether $44$ faults, not $50$, are discovered by this particular test pattern.

All of the relevant repeatable faults, whether they're single-stuck-at or wildly complicated, could obviously be discovered by testing all $2^n$ possible patterns. But that's out of the question unless $n$ is quite small. Fortunately, testing isn't hopeless, because satisfactory results are usually obtained in practice if we do have enough test patterns to detect all of the detectable single-stuck-at faults. Exercise 49 shows that just five patterns suffice to certify Fig. 77 by this criterion.

The detailed analysis in exercise 49 also shows, surprisingly, that one of the faults, namely "$s^2$ stuck at $1$," cannot be detected! Indeed, an erroneous $s^2$ can propagate to an erroneous $q$ only if $c_1^2 = 1$, and that forces $x_1 = x_2 = y_1 = y_2 = 1$; only two possibilities remain, and neither $y_3 = 0$ nor $y_3 = 1$ reveals the fault. Consequently we can simplify the circuit by removing gate $q$; the chain (23) becomes shorter, with "$q \leftarrow s \land c_1$, $c_2 \leftarrow p \lor q$" replaced by "$c_2 \leftarrow p \lor c_1$."

Of course Fig. 77 is just a tiny little circuit, intended only to introduce the concept of stuck-at faults. Test patterns are needed for the much larger circuits that arise in real computers; and we will see that SAT solvers can help us to find them. Consider, for example, the generic multiplier circuit $\textit{prod}(m, n)$, which is part of the Stanford GraphBase. It multiplies an $m$-bit number $x$ by an $n$-bit number $y$, producing an $(m + n)$-bit product $z$. Furthermore, it's a so-called "parallel multiplier," with delay time $O(\log(m + n))$; thus it's much more suited to hardware design than methods like the $\textit{factor\_fifo}$ schemes that we considered above, because those circuits need $\Omega(m + n)$ time for carries to propagate.

Let's try to find test patterns that will smoke out all of the single-stuck-at faults in $\textit{prod}(32, 32)$, which is a circuit of depth $33$ that has $64$ inputs, $64$ outputs, $3660$ AND gates, $1203$ OR gates, $2145$ XOR gates, and (therefore) $7008$ fanout gates and $21{,}088$ wires. How can we guard it against $42{,}176$ different faults?

Before we construct clauses to facilitate that task, we should realize that most of the single-stuck-at faults are easily detected by choosing patterns at random, since faults usually cause big trouble and are hard to miss. Indeed, choosing $x = \text{`\#3243F6A8`}$ and $y = \text{`\#885A308D`}$ more-or-less at random already eliminates $14{,}733$ cases; and $(x, y) = (\text{`\#2B7E1516`}, \text{`\#28AED2A6`})$ eliminates $6{,}918$ more. We might as well keep doing this, because bitwise operations such as those in Table 1 are fast. Experience with the smaller multiplier in Fig. 77 suggests that we get more effective tests if we bias the inputs, choosing each bit to be $1$ with probability $.9$ instead of $.5$ (see exercise 49). A million such random inputs will then generate, say, $243$ patterns that detect all but $140$ of the faults.

Our remaining job, then, is essentially to find $140$ needles in a haystack of size $2^{64}$, after having picked $42{,}176 - 140 = 42{,}036$ pieces of low-hanging fruit. And that's where a SAT solver is useful. Consider, for example, the analogous but simpler problem of finding a test pattern for "$q$ stuck at $0$" in Fig. 77.

<!-- [Vol. 4B | Book Page 197 | PDF Page 217] -->
<a id="page-197"></a>

We can use the $49$ clauses $F$ derived from (23) to represent the well-behaved circuit; and we can imagine corresponding clauses $F'$ that represent the faulty computation, using "primed" variables $z'_1$, $a'_2$, $\ldots$, $z'_5$. Thus $F'$ begins with $(x_1 \lor \bar{z}'_1) \land (y_1 \lor \bar{z}'_1)$ and ends with $(\bar{b}'_3 \lor \bar{c}'_2 \lor z'_5)$; it's like $F$ except that the clauses representing $q' \leftarrow s' \land c'_1$ in (23) are changed to simply $\bar{q}'$ (meaning that $q'$ is stuck at $0$). Then the clauses of $F$ and $F'$, together with a few more clauses to state that $z_1 \ne z'_1$ or $\cdots$ or $z_5 \ne z'_5$, will be satisfiable only by variables for which $(y_3 y_2 y_1)_2 \times (x_2 x_1)_2$ is a suitable test pattern for the given fault.

This construction of $F'$ can obviously be simplified, because $z'_1$ is identical to $z_1$; any signal that differs from the correct value must be located "downstream" from the one-and-only fault. Let's say that a wire is *tarnished* if it is the faulty wire or if at least one of its input wires is tarnished. We introduce new variables $g'$ only for wires $g$ that are tarnished. Thus, in our example, the only clauses $F'$ that are needed to extend $F$ to a faulty companion circuit are $\bar{q}'$ and the clauses that correspond to $c'_2 \leftarrow p \lor q'$, $z'_4 \leftarrow b_3 \oplus c'_2$, $z'_5 \leftarrow b_3 \land c'_2$.

Moreover, any fault that is revealed by a test pattern must have an *active path* of wires, leading from the fault to an output; all wires on this path must carry a faulty signal. Therefore Tracy Larrabee [*IEEE Trans.* **CAD-11** (1992), 4–15] decided to introduce additional "sharped" variables $g^\sharp$ for each tarnished wire, meaning that $g$ lies on the active path. The two clauses
$$(\bar{g}^\sharp \lor g \lor g') \land (\bar{g}^\sharp \lor \bar{g} \lor \bar{g}') \tag{25}$$
ensure that $g \ne g'$ whenever $g$ is part of that path. Furthermore we have $(\bar{v}^\sharp \lor g^\sharp)$ whenever $g$ is an AND, OR, or XOR gate with tarnished input $v$. Fanout gates are slightly tricky in this regard: When wires $g^1$ and $g^2$ fan out from a tarnished wire $g$, we need variables $g^{1\sharp}$ and $g^{2\sharp}$ as well as $g^\sharp$; and we introduce the clause
$$(\bar{g}^\sharp \lor g^{1\sharp} \lor g^{2\sharp}) \tag{26}$$
to specify that the active path takes at least one of the two branches.

According to these rules, our example acquires the new variables $q^\sharp$, $c_2^\sharp$, $c_2^{1\sharp}$, $c_2^{2\sharp}$, $z_4^\sharp$, $z_5^\sharp$, and the new clauses
$$\begin{aligned}
&(\bar{q}^\sharp \lor q \lor q') \land (\bar{q}^\sharp \lor \bar{q} \lor \bar{q}') \land (\bar{q}^\sharp \lor c_2^\sharp) \land (\bar{c}_2^\sharp \lor c_2 \lor c'_2) \land (\bar{c}_2^\sharp \lor \bar{c}_2 \lor \bar{c}'_2) \land (\bar{c}_2^\sharp \lor c_2^{1\sharp} \lor c_2^{2\sharp}) \land {} \\
&(\bar{c}_2^{1\sharp} \lor z_4^\sharp) \land (\bar{z}_4^\sharp \lor z_4 \lor z'_4) \land (\bar{z}_4^\sharp \lor \bar{z}_4 \lor \bar{z}'_4) \land (\bar{c}_2^{2\sharp} \lor z_5^\sharp) \land (\bar{z}_5^\sharp \lor z_5 \lor z'_5) \land (\bar{z}_5^\sharp \lor \bar{z}_5 \lor \bar{z}'_5).
\end{aligned}$$
The active path begins at $q$, so we assert the unit clause $(q^\sharp)$; it ends at a tarnished output, so we also assert $(z_4^\sharp \lor z_5^\sharp)$. The resulting set of clauses will find a test pattern for this fault if and only if the fault is detectable. Larrabee found that such active-path variables provide important clues to a SAT solver and significantly speed up the solution process.

Returning to the large circuit $\textit{prod}(32, 32)$, one of the $140$ hard-to-test faults is "$W_{21}^{26}$ stuck at $1$," where $W_{21}^{26}$ denotes the $26$th extra wire that fans out from the OR gate called $W_{21}$ in §75 of the Stanford GraphBase program `GB_GATES`; $W_{21}^{26}$ is an input to gate $b_{40}^{40} \leftarrow d_{40}^{19} \land W_{21}^{26}$ in §80 of that program. Test patterns for that fault can be characterized by a set of $23{,}194$ clauses in $7{,}082$ variables (of which only $4$ variables are "primed" and $4$ are "sharped").

<!-- [Vol. 4B | Book Page 198 | PDF Page 218] -->
<a id="page-198"></a>

Fortunately the solution $(x, y) = (\text{`\#7F13FEDD`}, \text{`\#5FE57FFE`})$ was found rather quickly in the author's experiments; and this pattern also killed off $13$ of the other cases, so the score was now "$14$ down and $126$ to go"!

The next fault sought was "$A_5^{36,2}$ stuck at $1$," where $A_5^{36,2}$ is the second extra wire to fan out from the AND gate $A_5^{36}$ in §72 of `GB_GATES` (an input to $R_{11}^{36} \leftarrow A_5^{36,2} \land R_1^{35,2}$). This fault corresponds to $26{,}131$ clauses on $8{,}342$ variables; but the SAT solver took a quick look at those clauses and decided almost instantly that they are *unsatisfiable*. Therefore the fault is undetectable, and the circuit $\textit{prod}(32, 32)$ can be simplified by setting $R_{11}^{36} \leftarrow R_1^{35,2}$. A closer look showed, in fact, that clauses corresponding to the Boolean equations
$$x = y \land z, \qquad y = v \land w, \qquad z = t \land u, \qquad u = v \oplus w$$
were present (where $t = R_{13}^{44}$, $u = A_{58}^{45}$, $v = R_4^{44}$, $w = A_{14}^{45}$, $x = R_{23}^{46}$, $y = R_{13}^{45}$, $z = R_{19}^{45}$); these clauses *force* $x = 0$. Therefore it was not surprising to find that the list of unresolved faults also included $R_{23}^{46}$, $R_{23}^{46,1}$, and $R_{23}^{46,2}$ stuck at $0$. Altogether $26$ of the $140$ faults undetected by random inputs turned out to be *absolutely* undetectable; and only one of these, namely "$Q_{26}^{46}$ stuck at $0$," required a nontrivial proof of undetectability.

Some of the $126 - 26 = 100$ faults remaining on the to-do list turned out to be significant challenges for the SAT solver. While waiting, the author therefore had time to take a look at a few of the previously found solutions, and noticed that those patterns themselves were forming a pattern! Sure enough, the extreme portions of this large and complicated circuit actually have a fairly simple structure, stuck-at-fault-wise. Hence number theory came to the rescue: The factorization $\text{`\#87FBC059`} \times \text{`\#F0F87817`} = 2^{63} - 1$ solved many of the toughest challenges, some of which occur with probability less than $2^{-34}$ when 32-bit numbers are multiplied; and the "Aurifeuillian" factorization $(2^{31} - 2^{16} + 1)(2^{31} + 2^{16} + 1) = 2^{62} + 1$, which the author had known for more than forty years (see Eq. 4.5.4–(15)), polished off most of the others.

The bottom line (see exercise 51) is that all $42{,}150$ of the detectable single-stuck-at faults of the parallel multiplication circuit $\textit{prod}(32, 32)$ can actually be detected with at most $196$ well-chosen test patterns.

**Learning a Boolean function.** Sometimes we're given a "black box" that evaluates a Boolean function $f(x_1, \ldots, x_N)$. We have no way to open the box, but we suspect that the function is actually quite simple. By plugging in various values for $x = x_1 \ldots x_N$, we can observe the box's behavior and possibly learn the hidden rule that lies inside. For example, a secret function of $N = 20$ Boolean variables might take on the values shown in Table 2, which lists $16$ cases where $f(x) = 1$ and $16$ cases where $f(x) = 0$.

Suppose we assume that the function has a DNF (disjunctive normal form) with only a few terms. We'll see in a moment that it's easy to express such an assumption as a satisfiability problem. And when the author constructed clauses corresponding to Table 2 and presented them to a SAT solver, he did in fact learn almost immediately that a very simple formula is consistent with all of the data:
$$f(x_1, \ldots, x_{20}) = \bar{x}_2\bar{x}_3\bar{x}_{10} \lor \bar{x}_6\bar{x}_{10}\bar{x}_{12} \lor x_8\bar{x}_{13}\bar{x}_{15} \lor \bar{x}_8 x_{10}\bar{x}_{12}. \tag{27}$$

<!-- [Vol. 4B | Book Page 199 | PDF Page 219] -->
<a id="page-199"></a>

**Table 2**
VALUES TAKEN ON BY AN UNKNOWN FUNCTION

$$\begin{array}{c@{\qquad}c}
\text{Cases where } f(x) = 1 & \text{Cases where } f(x) = 0 \\
\begin{array}{@{}c@{}} \hline
x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 \quad\;\; \ldots \quad\;\; x_{20} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 1} \\
\mathtt{0\ 1\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 1\ 0\ 0\ 0} \\
\mathtt{0\ 0\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 0} \\
\mathtt{0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0} \\
\mathtt{1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{0\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 0\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1} \\
\mathtt{1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 1} \\
\mathtt{0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0} \\
\mathtt{0\ 1\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 1} \\ \hline
\end{array}
&
\begin{array}{@{}c@{}} \hline
x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 \quad\;\; \ldots \quad\;\; x_{20} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 1} \\
\mathtt{0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{1\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 0\ 1\ 0\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{0\ 1\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 0\ 0\ 0\ 0\ 1\ 0} \\
\mathtt{0\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1} \\
\mathtt{1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 0\ 0\ 0\ 0\ 1\ 1} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 1} \\
\mathtt{0\ 1\ 1\ 0\ 1\ 0\ 0\ 1\ 0\ 1\ 0\ 1\ 1\ 0\ 1\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 1\ 1\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0} \\
\mathtt{0\ 0\ 0\ 1\ 0\ 0\ 0\ 1\ 0\ 1\ 0\ 0\ 0\ 1\ 1\ 0\ 0\ 1\ 0\ 0} \\
\mathtt{0\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 0\ 0} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 1} \\
\mathtt{1\ 1\ 0\ 0\ 1\ 1\ 1\ 0\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1\ 0\ 0\ 1} \\
\mathtt{1\ 0\ 1\ 1\ 0\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 0\ 0\ 1} \\ \hline
\end{array}
\end{array}$$

This formula was discovered by constructing clauses in $2MN$ variables $p_{i,j}$ and $q_{i,j}$ for $1 \le i \le M$ and $1 \le j \le N$, where $M$ is the maximum number of terms allowed in the DNF (here $M = 4$) and where
$$p_{i,j} = [\text{term } i \text{ contains } x_j], \qquad q_{i,j} = [\text{term } i \text{ contains } \bar{x}_j]. \tag{28}$$
If the function is constrained to equal $1$ at $P$ specified points, we also use auxiliary variables $z_{i,k}$ for $1 \le i \le M$ and $1 \le k \le P$, one for each term at every such point.

Table 2 says that $f(1, 1, 0, 0, \ldots, 1) = 1$, and we can capture this specification by constructing the clause
$$(z_{1,1} \lor z_{2,1} \lor \cdots \lor z_{M,1}) \tag{29}$$
together with the clauses
$$(\bar{z}_{i,1} \lor \bar{q}_{i,1}) \land (\bar{z}_{i,1} \lor \bar{q}_{i,2}) \land (\bar{z}_{i,1} \lor \bar{p}_{i,3}) \land (\bar{z}_{i,1} \lor \bar{p}_{i,4}) \land \cdots \land (\bar{z}_{i,1} \lor \bar{q}_{i,20}) \tag{30}$$
for $1 \le i \le M$. Translation: (29) says that at least one of the terms in the DNF must evaluate to true; and (30) says that, if term $i$ is true at the point $1100\ldots 1$, it cannot contain $\bar{x}_1$ or $\bar{x}_2$ or $x_3$ or $x_4$ or $\cdots$ or $\bar{x}_{20}$.

Table 2 also tells us that $f(1, 0, 1, 0, \ldots, 1) = 0$. This specification corresponds to the clauses
$$(q_{i,1} \lor p_{i,2} \lor q_{i,3} \lor p_{i,4} \lor \cdots \lor q_{i,20}) \tag{31}$$
for $1 \le i \le M$. (Each term of the DNF must be zero at the given point; thus either $\bar{x}_1$ or $x_2$ or $\bar{x}_3$ or $x_4$ or $\cdots$ or $\bar{x}_{20}$ must be present for each value of $i$.)

In general, every case where $f(x) = 1$ yields one clause like (29) of length $M$, plus $MN$ clauses like (30) of length $2$. Every case where $f(x) = 0$ yields $M$ clauses like (31) of length $N$. We use $q_{i,j}$ when $x_j = 1$ at the point in question, and $p_{i,j}$ when $x_j = 0$, for both (30) and (31). This construction is due to A. P. Kamath, N. K. Karmarkar, K. G. Ramakrishnan, and M. G. C. Resende [*Mathematical Programming* **57** (1992), 215–238], who presented numerous examples.

<!-- [Vol. 4B | Book Page 200 | PDF Page 220] -->
<a id="page-200"></a>

From Table 2, with $M = 4$, $N = 20$, and $P = 16$, it generates $1360$ clauses of total length $3904$ in $224$ variables; a SAT solver then finds a solution with $p_{1,1} = q_{1,1} = p_{1,2} = 0$, $q_{1,2} = 1$, $\ldots$, leading to (27).

The simplicity of (27) makes it plausible that the SAT solver has indeed psyched out the true nature of the hidden function $f(x)$. The chance of agreeing with the correct value $32$ times out of $32$ is only $1$ in $2^{32}$, so we seem to have overwhelming evidence in favor of that equation.

But no: Such reasoning is fallacious. The numbers in Table 2 actually arose in a completely different way, and Eq. (27) has essentially *no* credibility as a predictor of $f(x)$ for any other values of $x$! (See exercise 53.) The fallacy comes from the fact that short-DNF Boolean functions of $20$ variables are not at all rare; there are many more than $2^{32}$ of them.

D. Morgenstern has found a much simpler formula that also matches Table 2:
$$f(x_1, \ldots, x_{20}) = \bar{x}_4 x_{10} \bar{x}_{12} \lor \bar{x}_6 \bar{x}_{10} \bar{x}_{12} \lor x_9 \bar{x}_{10} x_{11}.$$
But it's actually further than (27) from the "true" $f$ that's revealed in exercise 53.

On the other hand, when we *do* know that the hidden function $f(x)$ has a DNF with at most $M$ terms (although we know nothing else about it), the clauses (29)–(31) give us a nice way to discover those terms, provided that we also have a sufficiently large and unbiased "training set" of observed values.

For example, let's assume that (27) actually *is* the function in the box. If we examine $f(x)$ at $32$ random points $x$, we don't have enough data to make any deductions. But $100$ random training points will almost always home in on the correct solution (27). This calculation typically involves $3942$ clauses in $344$ variables; yet it goes quickly, needing only about $100$ million accesses to memory.

One of the author's experiments with a 100-element training set yielded
$$\hat{f}(x_1, \ldots, x_{20}) = \bar{x}_2\bar{x}_3\bar{x}_{10} \lor x_3\bar{x}_6\bar{x}_{10}\bar{x}_{12} \lor x_8\bar{x}_{13}\bar{x}_{15} \lor \bar{x}_8 x_{10}\bar{x}_{12}, \tag{32}$$
which is close to the truth but not quite exact. (Exercise 59 proves that $\hat{f}(x)$ is equal to $f(x)$ more than $97\%$ of the time.) Further study of this example showed that another nine training points were enough to deduce $f(x)$ uniquely, thus obtaining $100\%$ confidence (see exercise 61).

**Bounded model checking.** Some of the most important applications of SAT solvers in practice are related to the verification of hardware or software, because designers generally want some kind of assurance that particular implementations correctly meet their specifications.

A typical design can usually be modeled as a *transition relation* between Boolean vectors $X = x_1 \ldots x_n$ that represent the possible states of a system. We write $X \to X'$ if state $X$ at time $t$ can be followed by state $X'$ at time $t + 1$. The task in general is to study sequences of state transitions
$$X_0 \to X_1 \to X_2 \to \cdots \to X_r, \tag{33}$$
and to decide whether or not there are sequences that have special properties. For example, we hope that there's no such sequence for which $X_0$ is an "initial state" and $X_r$ is an "error state"; otherwise there'd be a bug in the design.


<!-- [Vol. 4B | Book Page 201 | PDF Page 221] -->
<a id="page-201"></a>

![Fig. 78. Conway's rule (35) defines these three successive transitions.](../../assets/vol4b/v4b_p201_fig_78_life.png)

**Fig. 78.** Conway's rule (35) defines these three successive transitions.

Questions like this are readily expressed as satisfiability problems: Each state $X_t$ is a vector of Boolean variables $x_{t1} \ldots x_{tn}$, and each transition relation can be represented by a set of $m$ clauses $T(X_t, X_{t+1})$ that must be satisfied. These clauses $T(X, X')$ involve $2n$ variables $\{x_1, \ldots, x_n, x'_1, \ldots, x'_n\}$, together with $q$ auxiliary variables $\{y_1, \ldots, y_q\}$ that might be needed to express Boolean formulas in clause form as we did with the Tseytin encodings in (24). Then the existence of sequence (33) is equivalent to the satisfiability of $mr$ clauses
$$T(X_0, X_1) \land T(X_1, X_2) \land \cdots \land T(X_{r-1}, X_r) \tag{34}$$
in the $n(r + 1) + qr$ variables $\{x_{tj} \mid 0 \le t \le r,\; 1 \le j \le n\} \cup \{y_{tk} \mid 0 \le t < r,\; 1 \le k \le q\}$. We've essentially "unrolled" the sequence (33) into $r$ copies of the transition relation, using variables $x_{tj}$ for state $X_t$ and $y_{tk}$ for the auxiliary quantities in $T(X_t, X_{t+1})$. Additional clauses can now be added to specify constraints on the initial state $X_0$ and/or the final state $X_r$, as well as any other conditions that we want to impose on the sequence.

This general setup is called "bounded model checking," because we're using it to check properties of a model (a transition relation), and because we're considering only sequences that have a bounded number of transitions, $r$.

John Conway's fascinating *Game of Life* provides a particularly instructive set of examples that illustrate basic principles of bounded model checking. The states $X$ of this game are two-dimensional bitmaps, corresponding to arrays of square cells that are either alive ($1$) or dead ($0$). Every bitmap $X$ has a unique successor $X'$, determined by the action of a simple $3 \times 3$ cellular automaton: Suppose cell $x$ has the eight neighbors $\{x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}\}$, and let $\nu = x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}}$ be the number of neighbors that are alive at time $t$. Then $x$ is alive at time $t + 1$ if and only if either (a) $\nu = 3$, or (b) $\nu = 2$ and $x$ is alive at time $t$. Equivalently, the transition rule
$$x' = \bigl[2 < x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + \tfrac{1}{2}x + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}} < 4\bigr] \tag{35}$$
holds at every cell $x$. (See, for example, Fig. 78, where the live cells are black.)

Conway called Life a "no-player game," because it involves no strategy: Once an initial state $X_0$ has been set up, all subsequent states $X_1$, $X_2$, $\ldots$ are completely determined. Yet, in spite of the simple rules, he also proved that Life is inherently complicated and unpredictable, indeed beyond human comprehension, in the sense that it is universal: *Every finite, discrete, deterministic system, however complex, can be simulated faithfully by some finite initial state $X_0$ of Life.* [See Berlekamp, Conway, and Guy, *Winning Ways* (2004), Chapter 25.]

In exercises 7.1.4–160 through 162, we've already seen some of the amazing Life histories that are possible, using BDD methods. And many further aspects of Life can be explored with SAT methods, because SAT solvers can often deal

<!-- [Vol. 4B | Book Page 202 | PDF Page 222] -->
<a id="page-202"></a>

with many more variables. For example, Fig. 78 was discovered by using $7 \times 15 = 105$ variables for each state $X_0$, $X_1$, $X_2$, $X_3$. The values of $X_3$ were obviously predetermined; but the other $105 \times 3 = 315$ variables had to be computed, and BDDs can't handle that many. Moreover, additional variables were introduced to ensure that the initial state $X_0$ would have as few live cells as possible.

Here's the story behind Fig. 78, in more detail: Since Life is two-dimensional, we use variables $x_{ij}$ instead of $x_j$ to indicate the states of individual cells, and $x_{tij}$ instead of $x_{tj}$ to indicate the states of cells at time $t$. We generally assume that $x_{tij} = 0$ for all cells outside of a given finite region, although the transition rule (35) can allow cells that are arbitrarily far away to become alive as Life goes on. In Fig. 78 the region was specified to be a $7 \times 15$ rectangle at each unit of time. Furthermore, configurations with three consecutive live cells on a boundary edge were forbidden, so that cells "outside the box" wouldn't be activated.

The transitions $T(X_t, X_{t+1})$ can be encoded without introducing additional variables, but only if we introduce $190$ rather long clauses for each cell not on the boundary. There's a better way, based on the binary tree approach underlying (20) and (21) above, which requires only about $63$ clauses of size $\le 3$, together with about $14$ auxiliary variables per cell. This approach (see exercise 65) takes advantage of the fact that many intermediate calculations can be shared. For example, cells $x$ and $x_{\text{W}}$ have four neighbors $\{x_{\text{NW}}, x_{\text{N}}, x_{\text{SW}}, x_{\text{S}}\}$ in common; so we need to compute $x_{\text{NW}} + x_{\text{N}} + x_{\text{SW}} + x_{\text{S}}$ only once, not twice.

The clauses that correspond to a four-step sequence $X_0 \to X_1 \to X_2 \to X_3 \to X_4$ leading to $X_4 = \mathsf{LIFE}$ turn out to be unsatisfiable without going outside of the $7 \times 15$ frame. (Only $10$ gigamems of calculation were needed to establish this fact, using Algorithm C below, even though roughly $34000$ clauses in $9000$ variables needed to be examined!) So the next step in the preparation of Fig. 78 was to try $X_3 = \mathsf{LIFE}$; and this trial succeeded. Additional clauses, which permitted $X_0$ to have at most $39$ live cells, led to the solution shown, at a cost of about $17$ gigamems; and that solution is optimum, because a further run (costing $12$ gigamems) proved that there's no solution with at most $38$.

Let's look for a moment at some of the patterns that can occur on a chessboard, an $8 \times 8$ grid. Human beings will never be able to contemplate more than a tiny fraction of the $2^{64}$ states that are possible; so we can be fairly sure that "Lifenthusiasts" haven't already explored every tantalizing configuration that exists, even on such a small playing field.

One nice way to look for a sequence of interesting Life transitions is to assert that no cell stays alive more than four steps in a row. Let us therefore say that a *mobile* Life path is a sequence of transitions $X_0 \to X_1 \to \cdots \to X_r$ with the additional property that we have
$$(\bar{x}_{tij} \lor \bar{x}_{(t+1)ij} \lor \bar{x}_{(t+2)ij} \lor \bar{x}_{(t+3)ij} \lor \bar{x}_{(t+4)ij}), \qquad \text{for } 0 \le t \le r - 4. \tag{36}$$
To avoid trivial solutions we also insist that $X_r$ is not entirely dead. For example, if we impose rule (36) on a chessboard, with $x_{tij}$ permitted to be alive only if $1 \le i, j \le 8$, and with the further condition that at most five cells are alive in each

<!-- [Vol. 4B | Book Page 203 | PDF Page 223] -->
<a id="page-203"></a>

generation, a SAT solver can quickly discover interesting mobile paths such as

![Eq. (37): R. K. Guy's glider](../../assets/vol4b/v4b_p203_eq_37_glider.png)

$$\tag{37}$$

which last quite awhile before leaving the board. And indeed, the five-celled object that moves so gracefully in this path is R. K. Guy's famous *glider* (1970), which is surely the most interesting small creature in Life's universe. The glider moves diagonally, recreating a shifted copy of itself after every four steps.

Interesting mobile paths appear also if we restrict the population at each time to $\{6, 7, 8, 9, 10\}$ instead of $\{1, 2, 3, 4, 5\}$. For example, here are some of the first such paths that the author's solver came up with, having length $r = 8$:

![Five mobile Life paths of length r = 8](../../assets/vol4b/v4b_p203_mobile_paths.png)

These paths illustrate the fact that symmetry can be gained, but never lost, as Life evolves deterministically. Marvelous designs are spawned in the process. In each of these sequences the next bitmap, $X_9$, would break our ground rules: The population immediately after $X_8$ grows to $12$ in the first and last examples, but shrinks to $5$ in the second-from-last; and the path becomes immobile in the other two. Indeed, we have $X_5 = X_7$ in the second example, hence $X_6 = X_8$ and $X_7 = X_9$, etc. Such a repeating pattern is called an *oscillator* of period $2$. The third example ends with an oscillator of period $1$, known as a "still life."

What are the ultimate destinations of these paths? The first one becomes still, with $X_{69} = X_{70}$; and the fourth becomes *very* still, with $X_{12} = 0$! The fifth is the most fascinating of the group, because it continues to produce ever more elaborate valentine shapes, then proceeds to dance and sparkle, until finally beginning to twinkle with period $2$ starting at time $177$. Thus its members $X_2$ through $X_7$ qualify as "Methuselahs," defined by Martin Gardner as "Life patterns of population less than $10$ that do not become stable within $50$ generations." (A repetitive pattern, like the glider or an oscillator, is called *stable*.)

SAT solvers are basically useless for the study of Methuselahs, because the state space becomes too large. But they are quite helpful when we want to illuminate many other aspects of Life, and exercises 66–85 discuss some notable instances. We will consider one more instructive example before moving on,

<!-- [Vol. 4B | Book Page 204 | PDF Page 224] -->
<a id="page-204"></a>

namely an application to "eaters." Consider a Life path of the form

![Eq. (38): Life path for an eater](../../assets/vol4b/v4b_p204_eq_38_eater_template.png)

$$\tag{38}$$

where the gray cells form a still life and the cells of $X_1$, $X_2$, $X_3$ are unknown. Thus $X_4 = X_5$ and $X_0 = X_5 + \text{glider}$. Furthermore we require that the still life $X_5$ does not interact with the glider's parent, $\vcenter{\hbox{\tiny$\blacksquare\!\!\blacksquare\atop\phantom{\blacksquare}\!\!\blacksquare\!\!\blacksquare$}}$; see exercise 77. The idea is that a glider will be gobbled up if it happens to glide into this particular still life, and the still life will rapidly reconstitute itself as if nothing had happened.

Algorithm C almost instantaneously (well, after about $100$ megamems) finds

![Eq. (39): R. W. Gosper's four-step eater](../../assets/vol4b/v4b_p204_eq_39_eater.png)

$$\tag{39}$$

the four-step eater that was first observed in action by R. W. Gosper in 1971.

**Applications to mutual exclusion.** Let's look now at how bounded model checking can help us to prove that algorithms are correct. (Or incorrect.) Some of the most challenging issues of verification arise when we consider parallel processes that need to synchronize their concurrent behavior. To simplify our discussion it will be convenient to tell a little story about Alice and Bob.

Alice and Bob are casual friends who share an apartment. One of their joint rooms is special: When they're in that critical room, which has two doors, they don't want the other person to be present. Furthermore, being busy people, they don't want to interrupt each other needlessly. So they agree to control access to the room by using an indicator light, which can be switched on or off.

The first protocol they tried can be characterized by symmetrical algorithms:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. If $l$ go to A1, else to A2.} & \text{B1. If $l$ go to B1, else to B2.} \\
\text{A2. Set $l \leftarrow 1$, go to A3.} & \text{B2. Set $l \leftarrow 1$, go to B3.} \\
\text{A3. Critical, go to A4.} & \text{B3. Critical, go to B4.} \\
\text{A4. Set $l \leftarrow 0$, go to A0.} & \text{B4. Set $l \leftarrow 0$, go to B0.}
\end{array} \tag{40}$$
At any instant of time, Alice is in one of five states, $\{\text{A0}, \text{A1}, \text{A2}, \text{A3}, \text{A4}\}$, and the rules of her program show how that state might change. In state A0 she isn't interested in the critical room; but she goes to A1 when she does wish to use it. She reaches that objective in state A3. Similar remarks apply to Bob. When the indicator light is on ($l = 1$), they wait until the other person has exited the room and switched the light back off ($l = 0$).

Alice and Bob don't necessarily operate at the same speed. But they're allowed to dawdle only when in the "maybe" state A0 or B0. More precisely, we model the situation by converting every relevant scenario into a discrete sequence of state transitions. At every time $t = 0$, $1$, $2$, $\ldots$, either Alice or Bob (but not both) will perform the command associated with their current state, thereby perhaps changing to a different state at time $t + 1$. This choice is nondeterministic.

Only four kinds of primitive commands are permitted in the procedures we shall study, all of which are illustrated in (40): (1) "Maybe go to $s$"; (2) "Critical,

<!-- [Vol. 4B | Book Page 205 | PDF Page 225] -->
<a id="page-205"></a>

go to $s$"; (3) "Set $v \leftarrow b$, go to $s$"; and (4) "If $v$ go to $s_1$, else to $s_0$". Here $s$ denotes a state name, $v$ denotes a shared Boolean variable, and $b$ is $0$ or $1$.

Unfortunately, Alice and Bob soon learned that protocol (40) is unreliable: One day she went from A1 to A2 and he went from B1 to B2, before either of them had switched the indicator on. Embarrassment (A3 and B3) followed.

They could have discovered this problem in advance, if they'd converted the state transitions of (40) into clauses for bounded model checking, as in (33), then applied a SAT solver. In this case the vector $X_t$ that corresponds to time $t$ consists of Boolean variables that encode each of their current states, as well as the current value of $l$. We can, for example, have eleven variables $\text{A0}_t$, $\text{A1}_t$, $\text{A2}_t$, $\text{A3}_t$, $\text{A4}_t$, $\text{B0}_t$, $\text{B1}_t$, $\text{B2}_t$, $\text{B3}_t$, $\text{B4}_t$, $l_t$, together with ten binary exclusion clauses $(\overline{\text{A0}}_t \lor \overline{\text{A1}}_t)$, $(\overline{\text{A0}}_t \lor \overline{\text{A2}}_t)$, $\ldots$, $(\overline{\text{A3}}_t \lor \overline{\text{A4}}_t)$ to ensure that Alice is in at most one state, and with ten similar clauses for Bob. There's also a variable $@_t$, which is true or false depending on whether Alice or Bob executes their program step at time $t$. (We say that Alice was "bumped" if $@_t = 1$, and Bob was bumped if $@_t = 0$.)

If we start with the initial state $X_0$ defined by unit clauses
$$\text{A0}_0 \land \overline{\text{A1}}_0 \land \overline{\text{A2}}_0 \land \overline{\text{A3}}_0 \land \overline{\text{A4}}_0 \land \text{B0}_0 \land \overline{\text{B1}}_0 \land \overline{\text{B2}}_0 \land \overline{\text{B3}}_0 \land \overline{\text{B4}}_0 \land \bar{l}_0, \tag{41}$$
the following clauses for $0 \le t < r$ (discussed in exercise 87) will emulate the first $r$ steps of every legitimate scenario defined by (40):
$$\begin{array}{l@{\quad}l@{\quad}l}
(@_t \lor \overline{\text{A0}}_t \lor \text{A0}_{t+1}) & (\overline{@}_t \lor \overline{\text{A0}}_t \lor \text{A0}_{t+1} \lor \text{A1}_{t+1}) & (@_t \lor \overline{\text{B0}}_t \lor \text{B0}_{t+1} \lor \text{B1}_{t+1}) \\
(@_t \lor \overline{\text{A1}}_t \lor \text{A1}_{t+1}) & (\overline{@}_t \lor \overline{\text{A1}}_t \lor \bar{l}_t \lor \text{A1}_{t+1}) & (@_t \lor \overline{\text{B1}}_t \lor \bar{l}_t \lor \text{B1}_{t+1}) \\
(@_t \lor \overline{\text{A2}}_t \lor \text{A2}_{t+1}) & (\overline{@}_t \lor \overline{\text{A1}}_t \lor l_t \lor \text{A2}_{t+1}) & (@_t \lor \overline{\text{B1}}_t \lor l_t \lor \text{B2}_{t+1}) \\
(@_t \lor \overline{\text{A3}}_t \lor \text{A3}_{t+1}) & (\overline{@}_t \lor \overline{\text{A2}}_t \lor \text{A3}_{t+1}) & (@_t \lor \overline{\text{B2}}_t \lor \text{B3}_{t+1}) \\
(@_t \lor \overline{\text{A4}}_t \lor \text{A4}_{t+1}) & (\overline{@}_t \lor \overline{\text{A2}}_t \lor l_{t+1}) & (@_t \lor \overline{\text{B2}}_t \lor l_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B0}}_t \lor \text{B0}_{t+1}) & (\overline{@}_t \lor \overline{\text{A3}}_t \lor \text{A4}_{t+1}) & (@_t \lor \overline{\text{B3}}_t \lor \text{B4}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B1}}_t \lor \text{B1}_{t+1}) & (\overline{@}_t \lor \overline{\text{A4}}_t \lor \text{A0}_{t+1}) & (@_t \lor \overline{\text{B4}}_t \lor \text{B0}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B2}}_t \lor \text{B2}_{t+1}) & (\overline{@}_t \lor \overline{\text{A4}}_t \lor \bar{l}_{t+1}) & (@_t \lor \overline{\text{B4}}_t \lor \bar{l}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B3}}_t \lor \text{B3}_{t+1}) & (\overline{@}_t \lor l_t \lor \text{A2}_t \lor \text{A4}_t \lor \bar{l}_{t+1}) & (@_t \lor l_t \lor \text{B2}_t \lor \text{B4}_t \lor \bar{l}_{t+1}) \\
(\overline{@}_t \lor \overline{\text{B4}}_t \lor \text{B4}_{t+1}) & (\overline{@}_t \lor \bar{l}_t \lor \text{A2}_t \lor \text{A4}_t \lor l_{t+1}) & (@_t \lor \bar{l}_t \lor \text{B2}_t \lor \text{B4}_t \lor l_{t+1})
\end{array} \tag{42}$$
If we now add the unit clauses $(\text{A3}_r)$ and $(\text{B3}_r)$, the resulting set of $13 + 50r$ clauses in $11 + 12r$ variables is readily satisfiable when $r = 6$, thereby proving that the critical room might indeed be jointly occupied. (Incidentally, standard terminology for mutual exclusion protocols would say that "two threads concurrently execute a *critical section*"; but we shall continue with our roommate metaphor.)

Back at the drawing board, one idea is to modify (40) by letting Alice use the room only when $l = 1$, but letting Bob in when $l = 0$:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. If $l$ go to A2, else to A1.} & \text{B1. If $l$ go to B1, else to B2.} \\
\text{A2. Critical, go to A3.} & \text{B2. Critical, go to B3.} \\
\text{A3. Set $l \leftarrow 0$, go to A0.} & \text{B3. Set $l \leftarrow 1$, go to B0.}
\end{array} \tag{43}$$
Computer tests with $r = 100$ show that the corresponding clauses are unsatisfiable; thus mutual exclusion is apparently guaranteed by (43).

<!-- [Vol. 4B | Book Page 206 | PDF Page 226] -->
<a id="page-206"></a>

But (43) is a nonstarter, because it imposes an intolerable cost: Alice can't use the room $k$ times until Bob has already done so! Scrap that.

How about installing another light, so that each person controls one of them?
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. If $b$ go to A1, else to A2.} & \text{B1. If $a$ go to B1, else to B2.} \\
\text{A2. Set $a \leftarrow 1$, go to A3.} & \text{B2. Set $b \leftarrow 1$, go to B3.} \\
\text{A3. Critical, go to A4.} & \text{B3. Critical, go to B4.} \\
\text{A4. Set $a \leftarrow 0$, go to A0.} & \text{B4. Set $b \leftarrow 0$, go to B0.}
\end{array} \tag{44}$$
No; this suffers from the same defect as (40). But maybe we can cleverly switch the order of steps $1$ and $2$:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. Set $a \leftarrow 1$, go to A2.} & \text{B1. Set $b \leftarrow 1$, go to B2.} \\
\text{A2. If $b$ go to A2, else to A3.} & \text{B2. If $a$ go to B2, else to B3.} \\
\text{A3. Critical, go to A4.} & \text{B3. Critical, go to B4.} \\
\text{A4. Set $a \leftarrow 0$, go to A0.} & \text{B4. Set $b \leftarrow 0$, go to B0.}
\end{array} \tag{45}$$
Yes! Exercise 95 proves easily that this protocol does achieve mutual exclusion.

Alas, however, a new problem now arises, namely the problem known as "deadlock" or "livelock." Alice and Bob can get into states A2 and B2, after which they're stuck — each waiting for the other to go critical.

In such cases they could agree to "reboot" somehow. But that would be a cop-out; they really seek a better solution. And they aren't alone: Many people have struggled with this surprisingly delicate problem over the years, and several solutions (both good and bad) appear in the exercises below. Edsger Dijkstra, in some pioneering lecture notes entitled *Cooperating Sequential Processes* [Technological University Eindhoven (September 1965), §2.1], thought of an instructive way to improve on (45):
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. Set $a \leftarrow 1$, go to A2.} & \text{B1. Set $b \leftarrow 1$, go to B2.} \\
\text{A2. If $b$ go to A3, else to A4.} & \text{B2. If $a$ go to B3, else to B4.} \\
\text{A3. Set $a \leftarrow 0$, go to A1.} & \text{B3. Set $b \leftarrow 0$, go to B1.} \\
\text{A4. Critical, go to A5.} & \text{B4. Critical, go to B5.} \\
\text{A5. Set $a \leftarrow 0$, go to A0.} & \text{B5. Set $b \leftarrow 0$, go to B0.}
\end{array} \tag{46}$$
But he realized that this too is unsatisfactory, because it permits scenarios in which Alice, say, might wait forever while Bob repeatedly uses the critical room. (Indeed, if Alice and Bob are in states A1 and B2, she might go to A2, A3, then A1, thereby letting him run to B4, B5, B0, B1, and B2; they're back where they started, yet she's made no progress.)

The existence of this problem, called *starvation*, can also be detected via bounded model checking. The basic idea (see exercise 91) is that starvation occurs if and only if there is a loop of transitions
$$X_0 \to X_1 \to \cdots \to X_p \to X_{p+1} \to \cdots \to X_r = X_p \tag{47}$$
such that (i) Alice and Bob each are bumped at least once during the loop; and (ii) at least one of them is never in a "maybe" or "critical" state during the loop.

<!-- [Vol. 4B | Book Page 207 | PDF Page 227] -->
<a id="page-207"></a>

And those conditions are easily encoded into clauses, because we can identify the variables for time $r$ with the variables for time $p$, and we can append the clauses
$$(\overline{@}_p \lor \overline{@}_{p+1} \lor \cdots \lor \overline{@}_{r-1}) \;\land\; (@_p \lor @_{p+1} \lor \cdots \lor @_{r-1}) \tag{48}$$
to guarantee (i). Condition (ii) is simply a matter of appending unit clauses; for example, to test whether Alice can be starved by (46), the relevant clauses are $\overline{\text{A0}}_p \land \overline{\text{A0}}_{p+1} \land \cdots \land \overline{\text{A0}}_{r-1} \land \overline{\text{A4}}_p \land \overline{\text{A4}}_{p+1} \land \cdots \land \overline{\text{A4}}_{r-1}$.

The deficiencies of (43), (45), and (46) can all be viewed as instances of starvation, because (47) and (48) are satisfiable (see exercise 90). Thus we can use bounded model checking to find counterexamples to *any* unsatisfactory protocol for mutual exclusion, either by exhibiting a scenario in which Alice and Bob are both in the critical room or by exhibiting a feasible starvation cycle (47).

Of course we'd like to go the other way, too: If a protocol has no counterexamples for, say, $r = 100$, we still might not know that it is really reliable; a counterexample might exist only when $r$ is extremely large. Fortunately there are ways to obtain decent upper bounds on $r$, so that bounded model checking can be used to prove correctness as well as to demonstrate incorrectness. For example, we can verify the simplest known correct solution to Alice and Bob's problem, a protocol by G. L. Peterson [*Information Proc. Letters* **12** (1981), 115–116], who noticed that a careful combination of (43) and (45) actually suffices:
$$\begin{array}{l@{\qquad\qquad}l}
\text{A0. Maybe go to A1.} & \text{B0. Maybe go to B1.} \\
\text{A1. Set $a \leftarrow 1$, go to A2.} & \text{B1. Set $b \leftarrow 1$, go to B2.} \\
\text{A2. Set $l \leftarrow 0$, go to A3.} & \text{B2. Set $l \leftarrow 1$, go to B3.} \\
\text{A3. If $b$ go to A4, else to A5.} & \text{B3. If $a$ go to B4, else to B5.} \\
\text{A4. If $l$ go to A5, else to A3.} & \text{B4. If $l$ go to B3, else to B5.} \\
\text{A5. Critical, go to A6.} & \text{B5. Critical, go to B6.} \\
\text{A6. Set $a \leftarrow 0$, go to A0.} & \text{B6. Set $b \leftarrow 0$, go to B0.}
\end{array} \tag{49}$$
Now there are *three* signal lights, $a$, $b$, and $l$ — one controlled by Alice, one controlled by Bob, and one switchable by both.

To show that states A5 and B5 can't be concurrent, we can observe that the shortest counterexample will not repeat any state twice; in other words, it will be a *simple* path of transitions (33). Thus we can assume that $r$ is at most the total number of states. However, (49) has $7 \times 7 \times 2 \times 2 \times 2 = 392$ states; that's a finite bound, not really out of reach for a good SAT solver on this particular problem, but we can do much better. For example, it's not hard to devise clauses that are satisfiable if and only if there's a simple path of length $\le r$ (see exercise 92), and in this particular case the longest simple path turns out to have only $54$ steps.

We can in fact do better yet by using the important notion of *invariants*, which we encountered in Section 1.2.1 and have seen repeatedly throughout this series of books. Invariant assertions are the key to most proofs of correctness, so it's not surprising that they also give a significant boost to bounded model checking. Formally speaking, if $\Phi(X)$ is a Boolean function of the state vector $X$, we say that $\Phi$ is invariant if $\Phi(X)$ implies $\Phi(X')$ whenever $X \to X'$. For example,

<!-- [Vol. 4B | Book Page 208 | PDF Page 228] -->
<a id="page-208"></a>

it's not hard to see that the following clauses are invariant with respect to (49):
$$\begin{aligned}
\Phi(X) &= (\text{A0} \lor \text{A1} \lor \text{A2} \lor \text{A3} \lor \text{A4} \lor \text{A5} \lor \text{A6}) \land (\text{B0} \lor \text{B1} \lor \text{B2} \lor \text{B3} \lor \text{B4} \lor \text{B5} \lor \text{B6}) \\
&\land (\overline{\text{A0}} \lor \bar{a}) \land (\overline{\text{A1}} \lor \bar{a}) \land (\overline{\text{A2}} \lor a) \land (\overline{\text{A3}} \lor a) \land (\overline{\text{A4}} \lor a) \land (\overline{\text{A5}} \lor a) \land (\overline{\text{A6}} \lor a) \\
&\land (\overline{\text{B0}} \lor \bar{b}) \land (\overline{\text{B1}} \lor \bar{b}) \land (\overline{\text{B2}} \lor b) \land (\overline{\text{B3}} \lor b) \land (\overline{\text{B4}} \lor b) \land (\overline{\text{B5}} \lor b) \land (\overline{\text{B6}} \lor b).
\end{aligned} \tag{50}$$
(The clause $\overline{\text{A0}} \lor \bar{a}$ says that $a = 0$ when Alice is in state A0, etc.) And we can use a SAT solver to *prove* that $\Phi$ is invariant, by showing that the clauses
$$\Phi(X) \;\land\; (X \to X') \;\land\; \neg\Phi(X') \tag{51}$$
are *unsatisfiable*. Furthermore $\Phi(X_0)$ holds for the initial state $X_0$, because $\neg\Phi(X_0)$ is unsatisfiable. (See exercise 93.) Therefore $\Phi(X_t)$ is true for all $t \ge 0$, by induction, and we may add these helpful clauses to all of our formulas.

The invariant (50) reduces the total number of states by a factor of $4$. And the real clincher is the fact that the clauses
$$(X_0 \to X_1 \to \cdots \to X_r) \land \Phi(X_0) \land \Phi(X_1) \land \cdots \land \Phi(X_r) \land \text{A5}_r \land \text{B5}_r, \tag{52}$$
where $X_0$ is *not* required to be the initial state, turn out to be unsatisfiable when $r = 3$. In other words, there's no way to go back more than two steps from a bad state, without violating the invariant. We can conclude that mutual exclusion needs to be verified for (49) only by considering paths of length $2$(!). Furthermore, similar ideas (exercise 98) show that (49) is starvation-free.

*Caveat:* Although (49) is a correct protocol for mutual exclusion according to Alice and Bob's ground rules, it *cannot* be used safely on most modern computers unless special care is taken to synchronize cache memories and write buffers. The reason is that hardware designers use all sorts of trickery to gain speed, and those tricks might allow one process to see $a = 0$ at time $t + 1$ even though another process has set $a \leftarrow 1$ at time $t$. We have developed the algorithms above by assuming a model of parallel computation that Leslie Lamport has called *sequential consistency* [*IEEE Trans.* **C-28** (1979), 690–691].

**Digital tomography.** Another set of appealing questions amenable to SAT solving comes from the study of binary images for which partial information is given. Consider, for example, Fig. 79, which shows the "Cheshire cat" of Section 7.1.3 in a new light. This image is an $m \times n$ array of Boolean variables $(x_{i,j})$, with $m = 25$ rows and $n = 30$ columns: The upper left corner element, $x_{1,1}$, is $0$, representing white; and $x_{1,24} = 1$ corresponds to the lone black pixel in the top row. We are given the row sums $r_i = \sum_{j=1}^n x_{i,j}$ for $1 \le i \le m$ and the column sums $c_j = \sum_{i=1}^m x_{i,j}$ for $1 \le j \le n$, as well as both sets of sums in the $45^\circ$ diagonal directions, namely
$$a_d = \sum_{i+j=d+1} x_{i,j} \quad\text{and}\quad b_d = \sum_{i-j=d-n} x_{i,j} \quad\text{for } 0 < d < m + n. \tag{53}$$

To what extent can such an image be reconstructed from its sums $r_i$, $c_j$, $a_d$, and $b_d$? Small examples are often uniquely determined by these Xray-like projections (see exercise 103). But the discrete nature of pixel images makes the reconstruction problem considerably more difficult than the corresponding

<!-- [Vol. 4B | Book Page 209 | PDF Page 229] -->
<a id="page-209"></a>

![Fig. 79. An array of black and white pixels together with its row sums r_i, column sums c_j, and diagonal sums a_d, b_d.](../../assets/vol4b/v4b_p209_fig_79_cheshire.png)

**Fig. 79.** An array of black and white pixels together with its row sums $r_i$, column sums $c_j$, and diagonal sums $a_d$, $b_d$.

continuous problem, in which projections from many different angles are available. Notice, for example, that the classical "8 queens problem" — to place eight nonattacking queens on a chessboard — is equivalent to solving an $8 \times 8$ digital tomography problem with the constraints $r_i = 1$, $c_j = 1$, $a_d \le 1$, and $b_d \le 1$.

The constraints of Fig. 79 appear to be quite strict, so we might expect that most of the pixels $x_{i,j}$ are determined uniquely by the given sums. For instance, the fact that $a_1 = \cdots = a_5 = 0$ tells us that $x_{i,j} = 0$ whenever $i + j \le 6$; and similar deductions are possible at all four corners of the image. A crude "ballpark estimate" suggests that we're given a few more than $150$ sums, most of which occupy $5$ bits each; hence we have roughly $150 \times 5 = 750$ bits of data, from which we wish to reconstruct $25 \times 30 = 750$ pixels $x_{i,j}$. Actually, however, this problem turns out to have many billions of solutions (see Fig. 80), most of which aren't catlike! Exercise 106 provides a less crude estimate, which shows that this abundance of solutions isn't really surprising.

![Fig. 80. Extreme solutions to the constraints of Fig. 79.](../../assets/vol4b/v4b_p209_fig_80_extreme_cheshire.png)

**Fig. 80.** Extreme solutions to the constraints of Fig. 79.

<!-- [Vol. 4B | Book Page 210 | PDF Page 230] -->
<a id="page-210"></a>

A digital tomography problem such as Fig. 79 is readily represented as a sequence of clauses to be satisfied, because each of the individual requirements is just a special case of the cardinality constraints that we've already considered in the clauses of (18)–(21). This problem differs from the other instances of SAT that we've been discussing, primarily because it consists *entirely* of cardinality constraints: It is a question of solving $25 + 30 + 54 + 54 = 163$ simultaneous linear equations in $750$ variables $x_{i,j}$, where each variable must be either $0$ or $1$. So it's essentially an instance of *integer programming* (IP), not an instance of satisfiability (SAT). On the other hand, Bailleux and Boufkhad devised clauses (20) and (21) precisely because they wanted to apply SAT solvers, not IP solvers, to digital tomography. In the case of Fig. 79, their method yields approximately $40{,}000$ clauses in $9{,}000$ variables, containing about $100{,}000$ literals altogether.

Figure 80(b) illustrates a solution that differs as much as possible from Fig. 79. Thus it minimizes the sum $x_{1,24} + x_{2,5} + x_{2,6} + \cdots + x_{25,21}$ of the $182$ variables that correspond to black pixels, over all 0-or-1-valued solutions to the linear equations. If we use linear programming to minimize that sum over $0 \le x_{i,j} \le 1$, *without* requiring the variables to be integers, we find almost instantly that the minimum value is $\approx 31.38$ under these relaxed conditions; hence every black-and-white image must have at least $32$ black pixels in common with Fig. 79. Furthermore, Fig. 80(b) — which can be computed in a few seconds by widely available IP solvers such as CPLEX — actually achieves this minimum. By contrast, state-of-the-art SAT solvers as of 2013 had great difficulty finding such an image, even when told that a 32-in-common solution is possible.

Parts (a) and (c) of Fig. 80 are, similarly, quite relevant to the current state of the SAT-solving art: They represent hundreds of individual SAT instances, where the first $k$ variables are set to particular known values and we try to find a solution with the next variable either $0$ or $1$, respectively. Several of the subproblems that arose while computing rows $6$ and $7$ of Fig. 80(c) turned out to be quite challenging, although resolvable in a few hours; and similar problems, which correspond to different kinds of lexicographic order, apparently still lie beyond the reach of contemporary SAT-oriented methods. Yet IP solvers polish these problems off with ease. (See exercises 109 and 111.)

If we provide more information about an image, our chances of being able to reconstruct it uniquely are naturally enhanced. For example, suppose we also compute the numbers $r'_i$, $c'_j$, $a'_d$, and $b'_d$, which count the *runs of $1$s* that occur in each row, column, and diagonal. (We have $r'_1 = 1$, $r'_2 = 2$, $r'_3 = 4$, and so on.) Given this additional data, we can show that Fig. 79 is the only solution, because a suitable set of clauses turns out to be unsatisfiable. Exercise 117 explains one way by which (20) and (21) can be modified so that they provide constraints based on the run counts. Furthermore, it isn't difficult to express even more detailed constraints, such as the assertion that "column $4$ contains runs of respective lengths $(6, 1, 3)$," as a sequence of clauses; see exercise 438.

**SAT examples — summary.** We've now seen convincing evidence that simple Boolean clauses — ANDs of ORs of literals — are enormously versatile. Among other things, we've used them to encode problems of graph coloring, integer

<!-- [Vol. 4B | Book Page 211 | PDF Page 231] -->
<a id="page-211"></a>

factorization, hardware fault testing, machine learning, model checking, and tomography. And indeed, Section 7.9 will demonstrate that 3SAT is the "poster child" for NP-complete problems in general: *Any* problem in NP — which is a huge class, essentially comprising all yes-or-no questions of size $N$ whose affirmative answers are verifiable in $N^{O(1)}$ steps — can be formulated as an equivalent instance of 3SAT, without greatly increasing the problem size.

**Backtracking for SAT.** OK, we've seen a dizzying variety of intriguing and important examples of SAT that are begging to be solved. How shall we solve them?

Any instance of SAT that involves at least one variable can be solved systematically by choosing a variable and setting it to $0$ or $1$. Either of those choices gives us a smaller instance of SAT; so we can continue until reaching either an empty instance — which is trivially satisfiable, because no clauses need to be satisfied — or an instance that contains an empty clause. In the latter case we must back up and reconsider one of our earlier choices, proceeding in the same fashion until we either succeed or exhaust all the possibilities.

For example, consider again the formula $F$ in (1). If we set $x_1 = 0$, $F$ reduces to $\bar{x}_2 \land (x_2 \lor x_3)$, because the first clause $(x_1 \lor \bar{x}_2)$ loses its $x_1$, while the last two clauses contain $\bar{x}_1$ and are satisfied. It will be convenient to have a notation for this reduced problem; so let's write
$$F|_{{\bar{x}}_1} = \bar{x}_2 \land (x_2 \lor x_3). \tag{54}$$
Similarly, if we set $x_1 = 1$, we obtain the reduced problem
$$F|_{x_1} = (x_2 \lor x_3) \land \bar{x}_3 \land (\bar{x}_2 \lor x_3). \tag{55}$$
$F$ is satisfiable if and only if we can satisfy either (54) or (55).

In general if $F$ is any set of clauses and if $l$ is any literal, then $F|_l$ (read "$F$ given $l$" or "$F$ conditioned on $l$") is the set of clauses obtained from $F$ by
- removing every clause that contains $l$; and
- removing $\bar{l}$ from every clause that contains $\bar{l}$.

This conditioning operation is commutative, in the sense that $F|_l|_{l'} = F|_{l'}|_l$ when $l' \ne \bar{l}$. If $L = \{l_1, \ldots, l_k\}$ is any set of strictly distinct literals, we can also write $F|_L = F|_{l_1}|\cdots|_{l_k}$. In these terms, $F$ is satisfiable if and only if $F|_L = \emptyset$ for some such $L$, because the literals of $L$ satisfy every clause of $F$ when $F|_L = \emptyset$.

The systematic strategy for SAT that was sketched above can therefore be formulated as the following recursive procedure $B(F)$, which returns the special value $\bot$ when $F$ is unsatisfiable, otherwise it returns a set $L$ that satisfies $F$:
$$B(F) = \begin{cases}
\text{If } F = \emptyset, \text{ return } \emptyset.\text{ ($F$ is trivially satisfiable.)} \\
\text{Otherwise if } \epsilon \in F, \text{ return } \bot.\text{ ($F$ is unsatisfiable.)} \\
\text{Otherwise let $l$ be a literal in $F$ and set } L \leftarrow B(F|_l). \\
\text{If } L \ne \bot, \text{ return } L \cup l.\text{ Otherwise set } L \leftarrow B(F|_{\bar{l}}). \\
\text{If } L \ne \bot, \text{ return } L \cup \bar{l}.\text{ Otherwise return } \bot.
\end{cases} \tag{56}$$

Let's try to flesh out this abstract algorithm by converting it to efficient code at a lower level. From our previous experience with backtracking, we know that it will be crucial to have data structures that allow us to go quickly from

<!-- [Vol. 4B | Book Page 212 | PDF Page 232] -->
<a id="page-212"></a>

$F$ to $F|_l$, then back again to $F$ if necessary, when $F$ is a set of clauses and $l$ is a literal. In particular, we'll want a good way to find all of the clauses that contain a given literal.

A combination of sequential and linked structures suggests itself for this purpose, based on our experience with exact cover problems: We can represent each clause as a set of *cells*, where each cell $p$ contains a literal $l = \mathtt{L}(p)$ together with pointers $\mathtt{F}(p)$ and $\mathtt{B}(p)$ to other cells that contain $l$, in a doubly linked list. We'll also need $\mathtt{C}(p)$, the number of the clause to which $p$ belongs. The cells of clause $C_i$ will be in consecutive locations $\mathtt{START}(i) + j$, for $0 \le j < \mathtt{SIZE}(i)$.

We will find it convenient to represent the literals $x_k$ and $\bar{x}_k$, which involve variable $x_k$, by using the integers $2k$ and $2k + 1$. With this convention we have
$$\bar{l} = l \oplus 1 \qquad\text{and}\qquad |l| = x_{l \gg 1}. \tag{57}$$
Our implementation of (56) will assume that the variables are $x_1$, $x_2$, $\ldots$, $x_n$; thus the $2n$ possible literals will be in the range $2 \le l \le 2n + 1$.

Cells $0$ through $2n + 1$ are reserved for special purposes: Cell $l$ is the head of the list for the occurrences of $l$ in other cells. Furthermore, if $l$ is a literal whose value has not yet been fixed, $\mathtt{C}(l)$ will be the length of that list, namely the number of currently active clauses in which $l$ appears.

For example, the $m = 7$ ternary clauses $R'$ of (7) might be represented internally in $2n + 2 + 3m = 31$ cells as follows, using these conventions:
$$\begin{array}{r@{\;=\;}*{31}{c@{\;}}}
p & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 & 29 & 30 \\
\mathtt{L}(p) & - & - & - & - & - & - & - & - & - & - & 9 & 7 & 3 & 8 & 7 & 5 & 6 & 5 & 3 & 8 & 4 & 3 & 8 & 6 & 2 & 9 & 6 & 4 & 7 & 4 & 2 \\
\mathtt{F}(p) & - & - & 30 & 21 & 29 & 17 & 26 & 28 & 22 & 25 & 9 & 7 & 3 & 8 & 11 & 5 & 6 & 15 & 12 & 13 & 4 & 18 & 19 & 16 & 2 & 10 & 23 & 20 & 14 & 27 & 24 \\
\mathtt{B}(p) & - & - & 24 & 12 & 20 & 15 & 16 & 11 & 13 & 10 & 25 & 14 & 18 & 19 & 28 & 17 & 23 & 5 & 21 & 22 & 27 & 3 & 8 & 26 & 30 & 9 & 6 & 29 & 7 & 4 & 2 \\
\mathtt{C}(p) & - & - & 2 & 3 & 3 & 2 & 3 & 3 & 3 & 2 & 7 & 7 & 7 & 6 & 6 & 6 & 5 & 5 & 5 & 4 & 4 & 4 & 3 & 3 & 3 & 2 & 2 & 2 & 1 & 1 & 1
\end{array}$$
The literals of each clause appear in decreasing order here; for example, the literals $\mathtt{L}(p) = (8, 4, 3)$ in cells $19$ through $21$ represent the clause $x_4 \lor x_2 \lor \bar{x}_1$, which appears as the fourth clause, '$4\bar{1}2$' in (7). This ordering turns out to be quite useful, because we'll always choose the smallest unset variable as the $l$ or $\bar{l}$ in (56); then $l$ or $\bar{l}$ will always appear at the right of its clauses, and we can remove it or put it back by simply changing the relevant $\mathtt{SIZE}$ fields.

The clauses in this example have $\mathtt{START}(i) = 31 - 3i$ for $1 \le i \le 7$, and $\mathtt{SIZE}(i) = 3$ when computation begins.

**Algorithm A** (*Satisfiability by backtracking*). Given nonempty clauses $C_1 \land \cdots \land C_m$ on $n > 0$ Boolean variables $x_1 \ldots x_n$, represented as above, this algorithm finds a solution if and only if the clauses are satisfiable. It records its current progress in an array $m_1 \ldots m_n$ of "moves," whose significance is explained below.

**A1.** [Initialize.] Set $a \leftarrow m$ and $d \leftarrow 1$. (Here $a$ represents the number of active clauses, and $d$ represents the depth-plus-one in an implicit search tree.)

**A2.** [Choose.] Set $l \leftarrow 2d$. If $\mathtt{C}(l) \le \mathtt{C}(l + 1)$, set $l \leftarrow l + 1$. Then set $m_d \leftarrow (l \mathbin{\&} 1) + 4[\mathtt{C}(l \oplus 1) = 0]$. (See below.) Terminate successfully if $\mathtt{C}(l) = a$.

**A3.** [Remove $\bar{l}$.] Delete $\bar{l}$ from all active clauses; but go to A5 if that would make a clause empty. (We want to ignore $\bar{l}$, because we're making $l$ true.)

<!-- [Vol. 4B | Book Page 213 | PDF Page 233] -->
<a id="page-213"></a>

![Fig. 81. The search tree that is implicitly traversed by Algorithm A, when that algorithm is applied to the eight unsatisfiable clauses R defined in (6).](../../assets/vol4b/v4b_p213_fig_81_search_tree.png)

**Fig. 81.** The search tree that is implicitly traversed by Algorithm A, when that algorithm is applied to the eight unsatisfiable clauses $R$ defined in (6). Branch nodes are labeled with the variable being tested; leaf nodes are labeled with a clause that is found to be contradicted.

**A4.** [Deactivate $l$'s clauses.] Suppress all clauses that contain $l$. (Those clauses are now satisfied.) Then set $a \leftarrow a - \mathtt{C}(l)$, $d \leftarrow d + 1$, and return to A2.

**A5.** [Try again.] If $m_d < 2$, set $m_d \leftarrow 3 - m_d$, $l \leftarrow 2d + (m_d \mathbin{\&} 1)$, and go to A3.

**A6.** [Backtrack.] Terminate unsuccessfully if $d = 1$ (the clauses are unsatisfiable). Otherwise set $d \leftarrow d - 1$ and $l \leftarrow 2d + (m_d \mathbin{\&} 1)$.

**A7.** [Reactivate $l$'s clauses.] Set $a \leftarrow a + \mathtt{C}(l)$, and unsuppress all clauses that contain $l$. (Those clauses are now unsatisfied, because $l$ is no longer true.)

**A8.** [Unremove $\bar{l}$.] Reinstate $\bar{l}$ in all the active clauses that contain it. Then go back to A5. $\blacksquare$

(See exercise 121 for details of the low-level list processing operations that are needed to update the data structures in steps A3 and A4, and to downdate them in A7 and A8.)

The move codes $m_j$ of Algorithm A are integers between $0$ and $5$ that encode the state of the algorithm's progress as follows:
- $m_j = 0$ means we're trying $x_j = 1$ and haven't yet tried $x_j = 0$.
- $m_j = 1$ means we're trying $x_j = 0$ and haven't yet tried $x_j = 1$.
- $m_j = 2$ means we're trying $x_j = 1$ after $x_j = 0$ has failed.
- $m_j = 3$ means we're trying $x_j = 0$ after $x_j = 1$ has failed.
- $m_j = 4$ means we're trying $x_j = 1$ when $\bar{x}_j$ doesn't appear.
- $m_j = 5$ means we're trying $x_j = 0$ when $x_j$ doesn't appear.

Codes $4$ and $5$ refer to so-called "pure literals": If no clause contains the literal $\bar{l}$, we can't go wrong by assuming that $l$ is true.

For example, when Algorithm A is presented with the clauses (7), it cruises directly to a solution by setting $m_1 m_2 m_3 m_4 = 1014$; the solution is $x_1 x_2 x_3 x_4 = 0101$. But when the unsatisfiable clauses (6) are given, the successive code strings $m_1 \ldots m_d$ in step A2 are
$$1, 11, 110, 1131, 121, 1211, 1221, 21, 211, 2111, 2121, 221, 2221, \tag{58}$$
before the algorithm gives up. (See Fig. 81.)

<!-- [Vol. 4B | Book Page 214 | PDF Page 234] -->
<a id="page-214"></a>

It's helpful to display the current string $m_1 \ldots m_d$ now and then, as a convenient indication of progress; this string increases lexicographically. Indeed, fascinating patterns appear as the $2$s and $3$s gradually move to the left. (Try it!)

When the algorithm terminates successfully in step A2, a satisfying assignment can be read off from the move table by setting $x_j \leftarrow 1 \oplus (m_j \mathbin{\&} 1)$ for $1 \le j \le d$. Algorithm A stops after finding a single solution; see exercise 122 if you want them all.

**Lazy data structures.** Instead of using the elaborate doubly linked machinery that underlies Algorithm A, we can actually get by with a much simpler scheme discovered by Cynthia A. Brown and Paul W. Purdom, Jr. [*IEEE Trans.* **PAMI-4** (1982), 309–316], who introduced the notion of *watched literals*. They observed that we don't really need to know all of the clauses that contain a given literal, because only one literal per clause is actually relevant at any particular time.

Here's the idea: When we work on clauses $F|_L$, the variables that occur in $L$ have known values, but the other variables do not. For example, in Algorithm A, variable $x_j$ is implicitly known to be either true or false when $j \le d$, but its value is unknown when $j > d$. Such a situation is called a *partial assignment*. A partial assignment is *consistent* with a set of clauses if no clause consists entirely of false literals. Algorithms for SAT usually deal exclusively with consistent partial assignments; the goal is to convert them to consistent *total* assignments, by gradually eliminating the unknown values.

Thus every clause in a consistent partial assignment has at least one nonfalse literal; and we can adjust the data so that such a literal appears first, when the clause is represented in memory. Many nonfalse literals might be present, but only one of them is designated as the clause's "watchee." When a watched literal becomes false, we can find another nonfalse literal to swap into its place — unless the clause has been reduced to a unit, a clause of size $1$.

With such a scheme we need only maintain a relatively short list for every literal $l$, namely a list $W_l$ of all clauses that currently watch $l$. This list can be singly linked. Hence we need only one link per clause; and we have a total of only $2n + m$ links altogether, instead of the two links for each *cell* that are required by Algorithm A.

Furthermore — and this is the best part! — *no updates need to be made to the watch lists when backtracking*. The backtrack operations never falsify a nonfalse literal, because they only change values from known to unknown. Perhaps for this reason, data structures based on watched literals are called *lazy*, in contrast with the "eager" data structures of Algorithm A.

Let us therefore redesign Algorithm A and make it more laid-back. Our new data structure for each cell $p$ has only one field, $\mathtt{L}(p)$; the other fields $\mathtt{F}(p)$, $\mathtt{B}(p)$, $\mathtt{C}(p)$ are no longer necessary, nor do we need $2n + 2$ special cells. As before we will represent clauses sequentially, with the literals of $C_j$ beginning at $\mathtt{START}(j)$ for $1 \le j \le m$. The watched literal will be the one in $\mathtt{START}(j)$; and a new field, $\mathtt{LINK}(j)$, will be the number of another clause with the same watched literal (or $0$, if $C_j$ is the last such clause). Moreover, our new algorithm won't

<!-- [Vol. 4B | Book Page 215 | PDF Page 235] -->
<a id="page-215"></a>

need $\mathtt{SIZE}(j)$. Instead, we can assume that the final literal of $C_j$ is in location $\mathtt{START}(j - 1) - 1$, provided that we define $\mathtt{START}(0)$ appropriately.

The resulting procedure is almost unbelievably short and sweet. It's surely the simplest SAT solver that can claim to be efficient on problems of modest size:

**Algorithm B** (*Satisfiability by watching*). Given nonempty clauses $C_1 \land \cdots \land C_m$ on $n > 0$ Boolean variables $x_1 \ldots x_n$, represented as above, this algorithm finds a solution if and only if the clauses are satisfiable. It records its current progress in an array $m_1 \ldots m_n$ of "moves," whose significance was explained above.

**B1.** [Initialize.] Set $d \leftarrow 1$.

**B2.** [Rejoice or choose.] If $d > n$, terminate successfully. Otherwise set $m_d \leftarrow [W_{2d} = 0 \text{ or } W_{2d+1} \ne 0]$ and $l \leftarrow 2d + m_d$.

**B3.** [Remove $\bar{l}$ if possible.] For all $j$ such that $\bar{l}$ is watched in $C_j$, watch another literal of $C_j$. But go to B5 if that can't be done. (See exercise 124.)

**B4.** [Advance.] Set $W_{\bar{l}} \leftarrow 0$, $d \leftarrow d + 1$, and return to B2.

**B5.** [Try again.] If $m_d < 2$, set $m_d \leftarrow 3 - m_d$, $l \leftarrow 2d + (m_d \mathbin{\&} 1)$, and go to B3.

**B6.** [Backtrack.] Terminate unsuccessfully if $d = 1$ (the clauses are unsatisfiable). Otherwise set $d \leftarrow d - 1$ and go back to B5. $\blacksquare$

Readers are strongly encouraged to work exercise 124, which spells out the low-level operations that are needed in step B3. Those operations accomplish essentially everything that Algorithm B needs to do.

This algorithm doesn't use move codes $4$ or $5$, because lazy data structures don't have enough information to identify pure literals. Fortunately pure literals are comparatively unimportant in practice; problems that are helped by the pure literal shortcut can usually also be solved quickly without it.

Notice that steps A2 and B2 use different criteria for deciding whether to try $x_d = 1$ or $x_d = 0$ first at each branch of the search tree. Algorithm A chooses the alternative that satisfies the most clauses; Algorithm B chooses to make $l$ true instead of $\bar{l}$ if the watch list for $\bar{l}$ is empty but the watch list for $l$ is not. (All clauses in which $\bar{l}$ is watched will have to change, but those containing $l$ are satisfied and in good shape.) In case of a tie, both algorithms set $m_d \leftarrow 1$, which corresponds to $x_d = 0$. The reason is that human-designed instances of SAT tend to have solutions made up of mostly false literals.

**Forced moves from unit clauses.** The simple logic of Algorithm B works well on many problems that aren't too large. But its insistence on setting $x_1$ first, then $x_2$, etc., makes it quite inefficient on many other problems, because it fails to take advantage of unit clauses. A unit clause $(l)$ forces $l$ to be true; therefore two-way branching is unnecessary whenever a unit clause is present. Furthermore, unit clauses aren't rare: Far from it. Experience shows that they're almost ubiquitous in practice, so that the actual search trees often involve only dozens of branch nodes instead of thousands or millions.

The importance of unit clauses was recognized already in the first computer implementation of a SAT solver, designed by Martin Davis, George Logemann,

<!-- [Vol. 4B | Book Page 216 | PDF Page 236] -->
<a id="page-216"></a>

and Donald Loveland [*CACM* **5** (1962), 394–397] and based on ideas that Davis had developed earlier with Hilary Putnam [*JACM* **7** (1960), 201–215]. They extended Algorithm A by introducing mechanisms that recognize when the size of a clause decreases to $1$, or when the number of unsatisfied clauses containing a literal drops to $0$. In such cases, they put variables onto a "ready list," and assigned those variables to fixed values before doing any further two-way branching. The resulting program was fairly complex; indeed, computer memory was so limited in those days, they implemented branching by writing all the data for the current node of the search tree onto magnetic tape, then backtracking when necessary by restoring the data from the most recently written tape records! The names of these four authors are now enshrined in the term "DPLL algorithm," which refers generally to SAT solving via partial assignment and backtracking.

Brown and Purdom, in the paper cited earlier, showed that unit clauses can be detected more simply by using watched literals as in Algorithm B. We can supplement the data structures of that algorithm by introducing indices $h_1 \ldots h_n$ so that the variable whose value is being set at depth $d$ is $x_{h_d}$ instead of $x_d$. Furthermore we can arrange the not-yet-set variables whose watch lists aren't empty into a circular list called the "active ring"; the idea is to proceed through the active ring, checking to see whether any of its variables are currently in a unit clause. We resort to two-way branching only if we go all around the ring without finding any such units.

For example, let's consider the $32$ unsatisfiable clauses of $\textit{waerden}(3, 3; 9)$ in (9). The active ring is initially $(1\,2\,3\,4\,5\,6\,7)$, because $8$, $\bar{8}$, $9$, and $\bar{9}$ aren't being watched anywhere. There are no unit clauses yet. The algorithm below will decide to try $\bar{1}$ first; then it will change the clauses $123$, $135$, $147$, and $159$ to $213$, $315$, $417$, and $519$, respectively, so that nobody watches the false literal $1$. The active ring becomes $(2\,3\,4\,5\,6\,7)$ and the next choice is $\bar{2}$; so $213$, $234$, $246$, and $258$ morph respectively into $312$, $324$, $426$, $528$. Now, with active ring $(3\,4\,5\,6\,7)$, the unit clause '$3$' is detected (because $1$ and $2$ are false in '$312$'). This precipitates further changes, and the first steps of the computation can be summarized thus:
$$\begin{array}{c@{\quad}c@{\quad}c@{\quad}c@{\quad}l}
\text{Active ring} & x_1 x_2 x_3 x_4 x_5 x_6 x_7 x_8 x_9 & \text{Units} & \text{Choice} & \text{Changed clauses} \\
(1\,2\,3\,4\,5\,6\,7) & \mathtt{-\ -\ -\ -\ -\ -\ -\ -\ -} & & \bar{1} & 213, 315, 417, 519 \\
(2\,3\,4\,5\,6\,7) & \mathtt{0\ -\ -\ -\ -\ -\ -\ -\ -} & & \bar{2} & 312, 324, 426, 528 \\
(3\,4\,5\,6\,7) & \mathtt{0\ 0\ -\ -\ -\ -\ -\ -\ -} & 3 & 3 & \bar{4}\bar{3}\bar{5}, \bar{5}\bar{3}\bar{7}, \bar{6}\bar{3}\bar{9} \\
(4\,5\,6\,7) & \mathtt{0\ 0\ 1\ -\ -\ -\ -\ -\ -} & & \bar{4} & 624, 714, 546, 648 \\
(5\,6\,7) & \mathtt{0\ 0\ 1\ 0\ -\ -\ -\ -\ -} & 6 & 6 & \bar{9}\bar{3}\bar{6}, \bar{7}\bar{6}\bar{8} \\
(9\,7\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ -\ -\ -} & \bar{9} & \bar{9} & \\
(7\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ -\ -\ 0} & 7 & 7 & \bar{8}\bar{6}\bar{7}, \bar{8}\bar{7}\bar{9} \\
(8\,5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ 1\ -\ 0} & \bar{8} & \bar{8} & \\
(5) & \mathtt{0\ 0\ 1\ 0\ -\ 1\ 1\ 0\ 0} & 5, \bar{5} & \multicolumn{2}{l}{\text{Backtrack}} \\
(6\,9\,7\,8\,5) & \mathtt{0\ 0\ 1\ -\ -\ -\ -\ -\ -} & & 4 & \bar{5}\bar{3}\bar{4}, \bar{5}\bar{4}\bar{6}, \bar{6}\bar{4}\bar{8} \\
(6\,9\,7\,8\,5) & \mathtt{0\ 0\ 1\ 1\ -\ -\ -\ -\ -} & \bar{5} & \bar{5} & 456, 825, 915, 657, 759
\end{array} \tag{59}$$
When $6$ is found, $7$ is also a unit clause; but the algorithm doesn't see it yet, because variable $x_6$ is tested first. The active ring changes first to $(7\,5)$ after $6$
