<!-- [Vol. 4B | Book Page 344 | PDF Page 364] -->
<a id="page-344"></a>

  - **f)** Given any probability distribution as in exercise 306(k), let $a = \lceil \lg t \rceil$ and $b = \lceil \lg 1/q_t \rceil$, where $t/q_t = L$; thus $L \le 2^{a+b} < 4L$. Prove that if the strategy of exercise 307 is used with $N_j = S_j$, we have
    $$\operatorname{E} X \le \Sigma(a, b, 1) + \sum_{k \ge 1} Q^k\bigl(\Sigma(a, b, k + 1) - \Sigma(a, b, k)\bigr), \quad \text{where } Q = (1 - q_{2^a})^{2^b}.$$
  - **g)** Therefore $\langle S_n \rangle$ gives $\operatorname{E} X < 13l\lg l + 49l$, for every probability distribution.

- **309.** \[20\] Exercise 293 explains how to use the reluctant doubling sequence with Algorithm C. Is Algorithm C a Las Vegas algorithm?

- **310.** \[*M25*\] Explain how to compute the “reluctant Fibonacci sequence”
  $$1, 1, 2, 1, 2, 3, 1, 1, 2, 3, 5, 1, 1, 2, 1, 2, 3, 5, 8, 1, 1, 2, 1, 2, 3, 1, 1, 2, 3, 5, 8, 13, 1, \dots,$$
  which is somewhat like (130) and useful as in exercise 308, but its elements are Fibonacci numbers instead of powers of $2$.

- **311.** \[21\] Compute approximate values of $\operatorname{E} X$ for the $100$ probability distributions of exercise 306(b) when $n = l = 100$, using the method of exercise 307 with the sequences $\langle S_n \rangle$ of exercise 308 and $\langle S_n' \rangle$ of exercise 310. Also consider the more easily generated “ruler doubling” sequence $\langle R_n \rangle$, where $R_n = n \mathbin{\&} -n = 2^{\rho n}$. Which sequence is best?

- **312.** \[*HM24*\] Let $T(m, n) = \operatorname{E} X$ when the reluctant doubling method is applied to the probability distribution defined in exercise 306(b). Express $T(m, n)$ in terms of the generating functions in exercise 308(c).

- **► 313.** \[22\] Algorithm W always flips a cost-free literal if one is present in $C_j$, without considering its parameter $p$. Show that such a flip always decreases the number of unsatisfied clauses, $r$; but it might *increase* the distance from $x$ to the nearest solution.

- **► 314.** \[36\] (H. H. Hoos, 1998.) If the given clauses are satisfiable, and if $p > 0$, can there be an initial $x$ for which Algorithm W always loops forever?

- **315.** \[*M18*\] What value of $p$ is appropriate in Theorem J when $d = 1$?

- **316.** \[*HM20*\] Is Theorem J a consequence of Theorem L?

- **► 317.** \[*M26*\] Let $\alpha(G) = \Pr(\overline{A}_1 \cap \cdots \cap \overline{A}_m)$ under the assumptions of (133), when $p_i = p = (d - 1)^{d-1}/d^d$ for $1 \le i \le m$ and every vertex of $G$ has degree at most $d > 1$. Prove, by induction on $m$, that $\alpha(G) > 0$ and that $\alpha(G) > \frac{d-1}{d}\alpha(G \setminus v)$ when $v$ has degree $< d$.

- **318.** \[*HM27*\] (J. B. Shearer.) Prove that Theorem J is the best possible result of its kind: If $p > (d - 1)^{d-1}/d^d$ and $d > 1$, there is a graph $G$ of maximum degree $d$ for which $(p, \dots, p) \notin \mathcal{R}(G)$. *Hint:* Consider complete $t$-ary trees, where $t = d - 1$.

- **319.** \[*HM20*\] Show that $pde < 1$ implies $p \le (d - 1)^{d-1}/d^d$.

- **320.** \[*M24*\] Given a lopsidependency graph $G$, the *occurrence threshold* $\rho(G)$ is the smallest value $p$ such that it’s sometimes impossible to avoid all events when each event occurs with probability $p$. For example, the Möbius polynomial for the path $P_3$ is $1 - p_1 - p_2 - p_3 + p_1 p_3$; so the occurrence threshold is $\phi^{-2}$, the least $p$ with $1 - 3p + p^2 \le 0$.

  - **a)** Prove that the occurrence threshold for $P_m$ is $1/(4\cos^2 \frac{\pi}{m+2})$.
  - **b)** What is the occurrence threshold for the cycle graph $C_m$?

- **321.** \[*M24*\] Suppose each of four random events $A$, $B$, $C$, $D$ occurs with probability $p$, where $\{A, C\}$ and $\{B, D\}$ are independent. According to exercise 320(b) with $m = 4$, there’s a joint distribution of $(A, B, C, D)$ such that at least one of the events always occurs, whenever $p \ge (2 - \sqrt{2})/2 \approx 0.293$. Exhibit such a distribution when $p = 3/10$.

<!-- [Vol. 4B | Book Page 345 | PDF Page 365] -->
<a id="page-345"></a>

- **► 322.** \[*HM35*\] (K. Kolipaka and M. Szegedy, 2011.) Surprisingly, the previous exercise *cannot* be solved in the setting of Algorithm M! Suppose we have independent random variables $(W, X, Y, Z)$ such that $A$ depends on $W$ and $X$, $B$ depends on $X$ and $Y$, $C$ depends on $Y$ and $Z$, $D$ depends on $Z$ and $W$. Here $W$ equals $j$ with probability $w_j$ for all integers $j$; $X$, $Y$, and $Z$ are similar. This exercise will prove that the constraint $\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}$ is always satisfiable, even when $p$ is as large as $0.333$.

  - **a)** Express the probability $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D})$ in a convenient way.
  - **b)** Suppose there’s a distribution of $W$, $X$, $Y$, $Z$ with $\Pr(A) = \Pr(B) = \Pr(C) = \Pr(D) = p$ and $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}) = 0$. Show that there are ten values such that
    $$\begin{aligned}
    0 \le a, b, c, d, a', b', c', d' &\le 1, &\qquad 0 < \mu, \nu &< 1, \\
    \mu a + (1 - \mu)a' &\le p, &\qquad \mu b + (1 - \mu)b' &\le p, \\
    \nu c + (1 - \nu)c' &\le p, &\qquad \nu d + (1 - \nu)d' &\le p, \\
    a + d \ge 1 \text{ or } b + c &\ge 1, &\qquad a + d' \ge 1 \text{ or } b + c' &\ge 1, \\
    a' + d \ge 1 \text{ or } b' + c &\ge 1, &\qquad a' + d' \ge 1 \text{ or } b' + c' &\ge 1.
    \end{aligned}$$
  - **c)** Find all solutions to those constraints when $p = 1/3$.
  - **d)** Convert those solutions to distributions that have $\Pr(\overline{A} \cap \overline{B} \cap \overline{C} \cap \overline{D}) = 0$.

- **323.** \[10\] What trace precedes $ccb$ in the list (135)?

- **► 324.** \[22\] Given a trace $\alpha = x_1 x_2 \dots x_n$ for a graph $G$, explain how to find all strings $\beta$ that are equivalent to $\alpha$, using Algorithm 7.2.1.2V. How many strings yield (136)?

- **► 325.** \[20\] An *acyclic orientation* of a graph $G$ is an assignment of directions to each of its edges so that the resulting digraph has no oriented cycles. Show that the number of traces for $G$ that are *permutations* of the vertices (with each vertex appearing exactly once in the trace) is the number of acyclic orientations of $G$.

- **326.** \[20\] True or false: If $\alpha$ and $\beta$ are traces with $\alpha = \beta$, then $\alpha^R = \beta^R$. (See (137).)

- **► 327.** \[22\] Design an algorithm to multiply two traces $\alpha$ and $\beta$, when clashing is defined by territory sets $T(a)$ in some universe $U$. Assume that $U$ is small (say $|U| \le 64$), so that bitwise operations can be used to represent the territories.

- **328.** \[20\] Continuing exercise 327, design an algorithm that computes $\alpha / \beta$. More precisely, if $\beta$ is a right factor of $\alpha$, in the sense that $\alpha = \gamma\beta$ for some trace $\gamma$, your algorithm should compute $\gamma$; otherwise it should report that $\beta$ is *not* a right factor.

- **329.** \[21\] Similarly, design an algorithm that either computes $\alpha \setminus \beta$ or reports that $\alpha$ isn’t a left factor of $\beta$.

- **► 330.** \[21\] Given any graph $G$, explain how to define territory sets $T(a)$ for its vertices $a$ in such a way that we have $a = b$ or $a \mathrel{\text{---}} b$ if and only if $T(a) \cap T(b) \ne \emptyset$. (Thus traces can always be modeled by empilements of pieces.) Under what circumstances is it possible to do this with $|T(a)| = 2$ for all $a$, as in the text’s example (136)?

- **331.** \[*M20*\] What happens if the right-hand side of (139) is expanded without allowing *any* of the variables to commute with each other?

- **332.** \[20\] When a trace is represented by its lexicographically smallest string, no letter in that representative string is followed by a smaller letter with which it commutes. (For example, no $c$ is followed by $a$ in (135), because we could get an equivalent smaller string by changing $ca$ to $ac$.)

  Conversely, given any ordered set of letters, some of which commute, consider all strings having no letter followed by a smaller letter with which it commutes. Is every such string the lexicographically smallest of its trace?

<!-- [Vol. 4B | Book Page 346 | PDF Page 366] -->
<a id="page-346"></a>

- **► 333.** \[*M20*\] (Carlitz, Scoville, and Vaughan, 1976.) Let $D$ be a digraph on $\{1, \dots, m\}$, and let $A$ be the set of all strings $a_{j_1} \dots a_{j_n}$ such that $j_i \longrightarrow j_{i+1}$ in $D$ for $1 \le i < n$. Similarly let $B$ be the set of all strings $a_{j_1} \dots a_{j_n}$ such that $j_i \not\longrightarrow j_{i+1}$ for $1 \le i < n$. Prove that
  $$\sum_{\alpha \in A} \alpha = 1 \Bigm/ \sum_{\beta \in B} (-1)^{|\beta|} \beta = \sum_{k \ge 0} \biggl(1 - \sum_{\beta \in B} (-1)^{|\beta|} \beta\biggr)^{\!k}$$
  is an identity in the noncommutative variables $\{a_1, \dots, a_m\}$. (For example, we have
  $$1 + a + b + ab + ba + aba + bab + \cdots = \sum_{k \ge 0} (a + b - aa - bb + aaa + bbb - \cdots)^k$$
  in the case $m = 2$, $1 \not\longrightarrow 1$, $1 \longrightarrow 2$, $2 \longrightarrow 1$, $2 \not\longrightarrow 2$.)

- **► 334.** \[25\] Design an algorithm to generate all traces of length $n$ that correspond to a given graph on the alphabet $\{1, \dots, m\}$, representing each trace by its lexicographically smallest string.

- **335.** \[*HM26*\] If the vertices of $G$ can be ordered in such a way that $x < y < z$ and $x \not\mathrel{\text{---}} y$ and $y \not\mathrel{\text{---}} z$ implies $x \not\mathrel{\text{---}} z$, show that the Möbius series $M_G$ can be expressed as a determinant. For example,
  $$\text{if}\quad G = \begin{matrix} a\,\circ\!\text{---}\!\circ\,b \\ \ \ \,|\phantom{\text{---}}|\ \ \, \\ c\,\circ\!\text{---}\!\circ\,d \\ \ \ \,|\phantom{\text{---}}|\ \ \, \\ e\,\circ\!\text{---}\!\circ\,f \end{matrix} \quad\text{then}\quad M_G = \det\begin{pmatrix}
  1 - a & -b & -c & 0 & 0 & 0 \\
  -a & 1 - b & 0 & -d & 0 & 0 \\
  -a & -b & 1 - c & -d & -e & 0 \\
  -a & -b & -c & 1 - d & 0 & -f \\
  -a & -b & -c & -d & 1 - e & -f \\
  -a & -b & -c & -d & -e & 1 - f
  \end{pmatrix}.$$

- **► 336.** \[*M20*\] If graphs $G$ and $H$ on distinct vertices have the Möbius series $M_G$ and $M_H$, what are the Möbius series for (a) $G \oplus H$ and (b) $G \mathrel{\text{---}} H$?

- **337.** \[*M20*\] Suppose we obtain the graph $G'$ from $G$ by substituting a clique of vertices $\{a_1, \dots, a_k\}$ for some vertex $a$, then including edges from $a_j$ to each neighbor of $a$ for $1 \le j \le k$. Describe the relation between $M_{G'}$ and $M_G$.

- **338.** \[*M21*\] Prove Viennot’s general identity (144) for source-constrained traces.

- **► 339.** \[*HM26*\] (G. Viennot.) This exercise explores factorization of traces into pyramids.

  - **a)** Each letter $x_j$ of a given trace $\alpha = x_1 \dots x_n$ lies at the top of a unique pyramid $\beta_j$ such that $\beta_j$ is a left factor of $\alpha$. For example, in the trace $bcebafdc$ of (136), the pyramids $\beta_1$, $\dots$, $\beta_8$ are respectively $b$, $bc$, $e$, $bcb$, $bcba$, $ef$, $bced$, and $bcebdc$. Explain intuitively how to find these pyramidal left factors from $\alpha$’s empilement.
  - **b)** A *labeled trace* is an assignment of distinct numbers to the letters of a trace; for example, $abca$ might become $a_4 b_7 c_6 a_3$. A *labeled pyramid* is the special case when the pyramid’s top element is required to have the smallest label. Prove that every labeled trace is uniquely factorizable into labeled pyramids whose topmost labels are in ascending order. (For example, $b_6 c_2 e_4 b_7 a_8 f_5 d_1 c_3 = b_6 c_2 e_4 d_1 \cdot b_7 a_8 c_3 \cdot f_5$.)
  - **c)** Suppose there are $t_n$ traces of length $n$, and $p_n$ pyramids. Then there are $T_n = n!\,t_n$ labeled traces and $P_n = (n - 1)!\,p_n$ labeled pyramids (because only the relative order of the labels is significant). Letting $T(z) = \sum_{n \ge 0} T_n z^n/n!$ and $P(z) = \sum_{n \ge 1} P_n z^n/n!$, prove that the number of labeled traces of length $n$ whose factorization in part (b) has exactly $l$ pyramids is $n!\,[z^n]\,P(z)^l/l!$.
  - **d)** Consequently $T(z) = e^{P(z)}$.
  - **e)** Therefore (and this is the punch line!) $\ln M_G(z) = -\sum_{n \ge 1} p_n z^n/n$.

<!-- [Vol. 4B | Book Page 347 | PDF Page 367] -->
<a id="page-347"></a>

- **► 340.** \[*M20*\] If we assign a weight $w(\sigma)$ to every cyclic permutation $\sigma$, then every permutation $\pi$ has a weight $w(\pi)$ that is the product of the weights of its cycles. For example, if $\pi = \binom{1\ 2\ 3\ 4\ 5\ 6\ 7}{3\ 1\ 4\ 2\ 7\ 6\ 5} = (1\,3\,4\,2)(5\,7)(6)$ then $w(\pi) = w((1\,3\,4\,2))w((5\,7))w((6))$.

  The *permutation polynomial* of a set $S$ is the sum of $w(\pi)$ over all permutations of $S$. Given any $n \times n$ matrix $A = (a_{ij})$, show that it’s possible to define appropriate cycle weights so that the permutation polynomial of $\{1, \dots, n\}$ is the determinant of $A$.

- **341.** \[*M25*\] The *involution polynomial* of a set $S$ is the special case of the permutation polynomial when the cycle weights have the form $w_{jj} x$ for the $1$-cycle $(j)$ and $-w_{ij}$ for the $2$-cycle $(i\,j)$, otherwise $w(\sigma) = 0$. For example, the involution polynomial of $\{1, 2, 3, 4\}$ is $w_{11} w_{22} w_{33} w_{44} x^4 - w_{11} w_{22} w_{34} x^2 - w_{11} w_{23} w_{44} x^2 - w_{11} w_{24} w_{33} x^2 - w_{12} w_{33} w_{44} x^2 - w_{13} w_{22} w_{44} x^2 - w_{14} w_{22} w_{33} x^2 + w_{12} w_{34} + w_{13} w_{24} + w_{14} w_{23}$.

  Prove that, if $w_{ij} > 0$ for $1 \le i \le j \le n$, the involution polynomial of $\{1, \dots, n\}$ has $n$ distinct real roots. *Hint:* Show also that, if the roots for $\{1, \dots, n - 1\}$ are $q_1 < \cdots < q_{n-1}$, then the roots $r_k$ for $\{1, \dots, n\}$ satisfy $r_1 < q_1 < r_2 < \cdots < q_{n-1} < r_n$.

- **342.** \[*HM25*\] (Cartier and Foata, 1969.) Let $G_n$ be the graph whose vertices are the $\sum_{k=1}^n \binom{n}{k}(k - 1)!$ cyclic permutations of subsets of $\{1, \dots, n\}$, with $\sigma \mathrel{\text{---}} \tau$ when $\sigma$ and $\tau$ intersect. For example, the vertices of $G_3$ are $(1)$, $(2)$, $(3)$, $(12)$, $(13)$, $(23)$, $(123)$, $(132)$; and they’re mutually adjacent except that $(1) \not\mathrel{\text{---}} (2)$, $(1) \not\mathrel{\text{---}} (3)$, $(1) \not\mathrel{\text{---}} (23)$, $(2) \not\mathrel{\text{---}} (3)$, $(2) \not\mathrel{\text{---}} (13)$, $(12) \not\mathrel{\text{---}} (3)$. Find a beautiful relation between $M_{G_n}$ and the characteristic polynomial of an $n \times n$ matrix.

- **► 343.** \[*M25*\] If $G$ is any cograph, show that $(p_1, \dots, p_m) \in \mathcal{R}(G)$ if and only if we have $M_G(p_1, \dots, p_m) > 0$. Exhibit a non-cograph for which the latter statement is *not* true.

- **344.** \[*M33*\] Given a graph $G$ as in Theorem S, let $B_1$, $\dots$, $B_m$ have the joint probability distribution of exercise MPR–31, with $\pi_I = 0$ whenever $I$ contains distinct vertices $\{i, j\}$ with $i \mathrel{\text{---}} j$, otherwise $\pi_I = \prod_{i \in I} p_i$.

  - **a)** Show that this distribution is legal (see exercise MPR–32) if $(p_1, \dots, p_m) \in \mathcal{R}(G)$.
  - **b)** Show that this “extreme distribution” also satisfies condition (147).
  - **c)** Let $\beta(G) = \Pr(\overline{B}_1 \cap \cdots \cap \overline{B}_m)$. If $J \subseteq \{1, \dots, m\}$, express $\beta(G|J)$ in terms of $M_G$.
  - **d)** Defining $\alpha(G)$ as in exercise 317, with events $A_j$ satisfying (133) and probabilities $(p_1, \dots, p_m) \in \mathcal{R}(G)$, show that $\alpha(G|J) \ge \beta(G|J)$ for all $J \subseteq \{1, \dots, m\}$.
  - **e)** If $p_i$ satisfies (134), show that $\beta(G|J) \ge \prod_{j \in J} (1 - \theta_j)$.

- **345.** \[*M30*\] Construct unavoidable events that satisfy (147) when $(p_1, \dots, p_m) \notin \mathcal{R}(G)$.

- **► 346.** \[*HM28*\] Write (142) as $M_G = M_{G \setminus a}(1 - a K_{a,G})$ where $K_{a,G} = M_{G \setminus a^*} / M_{G \setminus a}$.

  - **a)** If $(p_1, \dots, p_m) \in \mathcal{R}(G)$, prove that $K_{a,G}$ is monotonic in all of its parameters: It does not increase if any of $p_1$, $\dots$, $p_m$ are decreased.
  - **b)** Exploit this fact to design an algorithm that computes $M_G(p_1, \dots, p_m)$ and decides whether or not $(p_1, \dots, p_m) \in \mathcal{R}(G)$, given a graph $G$ and probabilities $(p_1, \dots, p_m)$. Illustrate your algorithm on the graph $G = P_3 \mathbin{\square} P_2$ of exercise 335.

- **► 347.** \[*M28*\] A graph is called *chordal* when it has no induced cycle $C_k$ for $k > 3$. Equivalently (see Section 7.4.2), a graph is chordal if and only if its edges can be defined by territory sets $T(a)$ that induce connected subgraphs of some tree. For example, interval graphs and forests are chordal.

  - **a)** Say that a graph is *tree-ordered* if its vertices can be arranged as nodes of a forest in such a way that
    $$\begin{aligned}
    a \mathrel{\text{---}} b &\text{ implies } a \succ b \text{ or } b \succ a; \\
    a \succ b \succ c \text{ and } a \mathrel{\text{---}} c &\text{ implies } a \mathrel{\text{---}} b.
    \end{aligned} \tag{$*$}$$

<!-- [Vol. 4B | Book Page 348 | PDF Page 368] -->
<a id="page-348"></a>

    (Here ‘$a \succ b$’ means that $a$ is a proper ancestor of $b$ in the forest.) Prove that every tree-ordered graph is chordal.
  - **b)** Conversely, show that every chordal graph can be tree-ordered.
  - **c)** Show that the algorithm in the previous exercise becomes quite simple when it is applied to a tree-ordered graph, if $a$ is eliminated before $b$ whenever $a \succ b$.
  - **d)** Consequently Theorem L can be substantially strengthened when $G$ is a chordal graph: *When $G$ is tree-ordered by $\succ$, the probability vector $(p_1, \dots, p_m)$ is in $\mathcal{R}(G)$ if and only if there are numbers $0 \le \theta_1, \dots, \theta_m < 1$ such that*
    $$p_i = \theta_i \prod_{i \mathrel{\text{---}} j \text{ in } G,\ i \succ j} (1 - \theta_j).$$

- **348.** \[*HM26*\] (A. Pringsheim, 1894.) Show that any power series $f(z) = \sum_{n=0}^\infty a_n z^n$ with $a_n \ge 0$ and radius of convergence $\rho$, where $0 < \rho < \infty$, has a singularity at $z = \rho$.

- **► 349.** \[*M24*\] Analyze Algorithm M *exactly* in the two examples considered in the text (see (150)): For each binary vector $x = x_1 \dots x_7$, compute the generating function $g_x(z) = \sum_t p_{x,t} z^t$, where $p_{x,t}$ is the probability that step M3 will be executed exactly $t$ times after step M1 produces $x$. Assume that step M2 always chooses the smallest possible value of $j$. (Thus the ‘Case 2’ scenario in (150) will never occur.)

  What are the mean and variance of the running times, in (i) Case 1? (ii) Case 2?

- **► 350.** \[*HM26*\] (W. Pegden.) Suppose Algorithm M is applied to the $m = n + 1$ events
  $$A_j = x_j \quad \text{for } 1 \le j \le n; \qquad A_m = x_1 \lor \cdots \lor x_n.$$
  Thus $A_m$ is true whenever any of the other $A_j$ is true; so we could implement step M2 by never setting $j \leftarrow m$. Alternatively, we could decide to set $j \leftarrow m$ whenever possible. Let $(N_{\text{i}}, N_{\text{ii}}, N_{\text{iii}}, N_{\text{iv}}, N_{\text{v}})$ be the number of resamplings performed when parameter $\xi_k$ of the algorithm is (i) $1/2$; (ii) $1/(2n)$; (iii) $1/2^n$; (iv) $1/(n + k)$; (v) $1/(n + k)^2$.

  - **a)** Find the asymptotic mean and variance of each $N$, if $j$ is never equal to $m$.
  - **b)** Find the asymptotic mean and variance of each $N$, if $j$ is never less than $m$.
  - **c)** Let $G$ be the graph on $\{1, \dots, n + 1\}$ with edges $j \mathrel{\text{---}} (n + 1)$ for $1 \le j \le n$, and let $p_j = \Pr(A_j)$. For which of the five choices of $\xi_k$ is $(p_1, \dots, p_{n+1}) \in \mathcal{R}(G)$?

- **► 351.** \[25\] The Local Lemma can be applied to the satisfiability problem for $m$ clauses on $n$ variables if we let $A_j$ be the event “$C_j$ is not satisfied.” The dependency graph $G$ then has $i \mathrel{\text{---}} j$ whenever two clauses $C_i$ and $C_j$ share at least one common variable. If, say, $C_i$ is $(x_3 \lor \bar{x}_5 \lor x_6)$, then (133) holds whenever $p_i \ge (1 - \xi_3)\xi_5(1 - \xi_6)$, assuming that each $x_k$ is true with probability $\xi_k$, independent of the other $x$’s.

  But if, say, $C_j$ is $(\bar{x}_2 \lor x_3 \lor x_7)$, condition (133) remains true even if we don’t stipulate that $i \mathrel{\text{---}} j$. Variable $x_3$ appears in both clauses, yet the cases when $C_j$ is satisfied are never bad news for $C_i$. We need to require that $i \mathrel{\text{---}} j$ in condition (133) only when $C_i$ and $C_j$ are “resolvable” clauses, namely when some variable occurs positively in one and negatively in the other.

  Extend this reasoning to the general setting of Algorithm M, where we have arbitrary events $A_j$ that depend on variables $\Xi_j$: Define a lopsidependency graph $G$ for which (133) holds even though we might have $i \not\mathrel{\text{---}} j$ in some cases when $\Xi_i \cap \Xi_j \ne \emptyset$.

- **352.** \[*M21*\] Show that $E_j \le \theta_j/(1 - \theta_j)$ in (152), when (134) holds.

- **353.** \[*M21*\] Consider Case 1 and Case 2 of Algorithm M as illustrated in (150).

  - **a)** How many solutions $x_1 \dots x_n$ are possible? (Generalize from $n = 7$ to any $n$.)
  - **b)** How many solutions are predicted by Theorem S?

<!-- [Vol. 4B | Book Page 349 | PDF Page 369] -->
<a id="page-349"></a>

  - **c)** Show that in Case 2 the lopsidependency graph is much smaller than the dependency graph. How many solutions are predicted when the smaller graph is used?

- **354.** \[*HM20*\] Show that the expected number $\operatorname{E} N$ of resampling steps in Algorithm M is at most $-M_G^{*\prime}(1)/M_G^*(1)$.

- **355.** \[*HM21*\] In (152), prove that $E_j \le 1/\delta$ when $(p_1, \dots, p_m)$ has positive slack $\delta$. *Hint:* Consider replacing $p_j$ by $p_j + \delta p_j$.

- **► 356.** \[*M33*\] (*The Clique Local Lemma.*) Let $G$ be a graph on $\{1, \dots, m\}$, and let $G|U_1$, $\dots$, $G|U_t$ be cliques that cover all the edges of $G$. Assign numbers $\theta_{ij} \ge 0$ to the vertices of each $U_j$, such that $\Sigma_j = \sum_{i \in U_j} \theta_{ij} < 1$. Assume that
  $$\Pr(A_i) = p_i \le \theta_{ij} \prod_{k \ne j,\ i \in U_k} (1 + \theta_{ik} - \Sigma_k) \quad \text{whenever } 1 \le i \le m \text{ and } i \in U_j.$$

  - **a)** Prove that $(p_1, \dots, p_m) \in \mathcal{R}(G)$. *Hint:* Letting $\overline{A}_S$ denote $\bigcap_{i \in S} \overline{A}_i$, show that
    $$\Pr(A_i \mid \overline{A}_S) \le \theta_{ij} \quad \text{whenever } 1 \le i \le m \text{ and } i \in U_j \text{ and } S \cap U_j = \emptyset.$$
  - **b)** Also $E_i$ in (152) is at most $\min_{i \mathrel{\text{---}} j \text{ in } G} \theta_{ij}/(1 - \Sigma_j)$. (See Theorems M and S.)
  - **c)** Improve Theorem L by showing that, if $0 \le \theta_j < \frac{1}{2}$, then $(p_1, \dots, p_m) \in \mathcal{R}(G)$ when
    $$p_i = \theta_i \biggl(\prod_{i \mathrel{\text{---}} j \text{ in } G} (1 - \theta_j)\biggr) \Bigm/ \max_{i \mathrel{\text{---}} j \text{ in } G} (1 - \theta_j).$$

- **► 357.** \[*M20*\] Let $x = \pi_{\bar{v}}$ and $y = \pi_v$ in (155), and suppose the field of variable $v$ is $(p, q, r)$. Express $x$ and $y$ as functions of $p$, $q$, and $r$.

- **358.** \[*M20*\] Continuing exercise 357, prove that $r = \max(p, q, r)$ if and only if $x, y \ge \frac{1}{2}$.

- **359.** \[20\] Equations (156) and (157) should actually have been written
  $$\gamma_{l \to C} = \frac{(1 - \pi_{\bar{l}})(1 - \eta_l)\prod_{l \in C' \ne C} (1 - \eta_{C \to l})}{\pi_{\bar{l}} + (1 - \pi_{\bar{l}})(1 - \eta_l)\prod_{l \in C' \ne C} (1 - \eta_{C \to l})} \quad \text{and} \quad \eta'_{C \to l} = \prod_{C \ni l' \ne l} \gamma_{l' \to C},$$
  to avoid division by zero. Suggest an efficient way to implement these calculations.

- **360.** \[*M23*\] Find all fixed points of the seven-clause system illustrated in (159), given that $\pi_1 = \pi_{\bar{2}} = \pi_{\bar{4}} = 1$. Assume also that $\eta_l \eta_{\bar{l}} = 0$ for all $l$.

- **► 361.** \[*M22*\] Describe all fixed points $\eta_{C \to l} = \eta'_{C \to l}$ of the equations (154), (156), (157), for which each $\eta_{C \to l}$ and each $\eta_l$ is either $0$ or $1$.

- **362.** \[20\] Spell out the computations needed to finish Algorithm S in step S8.

- **► 363.** \[*M30*\] (*Lattices of partial assignments.*) A partial assignment to the variables of a satisfiability problem is called *stable* (or “valid”) if it is consistent and cannot be extended by unit propagation. In other words, it’s stable if and only if no clause is entirely false, or entirely false except for at most one unassigned literal. Variable $x_k$ of a partial assignment is called *constrained* if it appears in a clause where $\pm x_k$ is true but all the other literals are false (thus its value has a “reason”).

  The $3^n$ partial assignments of an $n$-variable problem can be represented either as strings $x = x_1 \dots x_n$ on the alphabet $\{0, 1, \ast\}$ or as sets $L$ of strictly distinct literals. For example, the string $x = \ast 1 \ast 0 1 \ast$ corresponds to the set $L = \{2, \bar{4}, 5\}$. We write $x \prec x'$ if $x'$ is equal to $x$ except that $x_k = \ast$ and $x_k' \in \{0, 1\}$; equivalently $L \prec L'$ if $L' = L \cup k$ or $L' = L \cup \bar{k}$. Also $x \sqsubseteq x'$ if there are $t \ge 0$ stable partial assignments $x^{(j)}$ with
  $$x = x^{(0)} \prec x^{(1)} \prec \cdots \prec x^{(t)} = x'.$$

<!-- [Vol. 4B | Book Page 350 | PDF Page 370] -->
<a id="page-350"></a>

  Let $p_1$, $\dots$, $p_n$, $q_1$, $\dots$, $q_n$ be probabilities, with $p_k + q_k = 1$ for $1 \le k \le n$. Define the weight $W(x)$ of a partial assignment to be $0$ if $x$ is unstable, otherwise
  $$W(x) = \prod\{p_k \mid x_k = \ast\} \cdot \prod\{q_k \mid x_k \ne \ast \text{ and } x_k \text{ is unconstrained}\}.$$
  \[E. Maneva, E. Mossel, and M. J. Wainwright, in *JACM* **54** (2007), 17:1–17:41, studied general message-passing algorithms on partial assignments that are distributed with probability proportional to their weights, in the case $p_1 = \cdots = p_n = p$, showing that survey propagation (Algorithm S) corresponds to the limit as $p \to 1$.\]

  - **a)** True or false: The partial assignment specified by the literals currently on the trail in step C5 of Algorithm C is stable.
  - **b)** What weights $W(x)$ correspond to the clauses $F$ in (1)?
  - **c)** Let $x$ be a stable partial assignment with $x_k = 1$, and let $x'$ and $x''$ be obtained from $x$ by setting $x_k' \leftarrow 0$, $x_k'' \leftarrow \ast$. True or false: $x_k$ is unconstrained in $x$ if and only if (i) $x'$ is consistent; (ii) $x'$ is stable; (iii) $x''$ is stable.
  - **d)** If the only clause is $123 = (x_1 \lor x_2 \lor x_3)$, find all sets $L$ such that $L \sqsubseteq \{1, \bar{2}, \bar{3}\}$.
  - **e)** What are the weights when there’s only a single clause $123 = (x_1 \lor x_2 \lor x_3)$?
  - **f)** Find clauses such that the sets $L$ with $L \sqsubseteq \{1, 2, 3, 4, 5\}$ are $\emptyset$, $\{4\}$, $\{5\}$, $\{1, 4\}$, $\{2, 5\}$, $\{4, 5\}$, $\{1, 4, 5\}$, $\{2, 4, 5\}$, $\{3, 4, 5\}$, $\{1, 3, 4, 5\}$, $\{2, 3, 4, 5\}$, $\{1, 2, 3, 4, 5\}$.
  - **g)** Let $\mathcal{L}$ be a family of sets $\subseteq \{1, \dots, n\}$, closed under intersection, with the property that $L \in \mathcal{L}$ implies $L = L^{(0)} \prec L^{(1)} \prec \cdots \prec L^{(t)} = \{1, \dots, n\}$ for some $L^{(j)} \in \mathcal{L}$. (The sets in (f) form one such family, with $n = 5$.) Construct strict Horn clauses with the property that $L \in \mathcal{L}$ if and only if $L \sqsubseteq \{1, \dots, n\}$.
  - **h)** True or false: If $L$, $L'$, $L''$ are stable and $L' \prec L$, $L'' \prec L$, then $L' \cap L''$ is stable.
  - **i)** If $L' \sqsubseteq L$ and $L'' \sqsubseteq L$, prove that $L' \cap L'' \sqsubseteq L$.
  - **j)** Prove that $\sum_{x' \sqsubseteq x} W(x') = \prod\{p_k \mid x_k = \ast\}$ whenever $x$ is stable.

- **► 364.** \[*M21*\] A *covering assignment* is a stable partial assignment in which every assigned variable is constrained. A *core assignment* is a covering assignment $L$ that satisfies $L \sqsubseteq L'$ for some total assignment $L'$.

  - **a)** True or false: The empty partial assignment $L = \emptyset$ is always covering.
  - **b)** Find all the covering and core assignments of the clauses $F$ in (1).
  - **c)** Find all the covering and core assignments of the clauses $R'$ in (7).
  - **d)** Show that every satisfying assignment $L'$ has a unique core.
  - **e)** The satisfying assignments form a graph, if two of them are adjacent when they differ by complementing just one literal. The connected components of this graph are called *clusters*. Prove that the elements of each cluster have the same core.
  - **f)** If $L'$ and $L''$ have the same core, do they belong to the same cluster?

- **365.** \[*M27*\] Prove that the clauses $\mathit{waerden}(3, 3; n)$ have a nontrivial (i.e., nonempty) covering assignment for all sufficiently large $n$ (although they’re unsatisfiable).

- **► 366.** \[18\] Preprocess the clauses $R'$ of (7). What erp rules are generated?

- **► 367.** \[20\] Justify the erp rule (161) for elimination by resolution.

- **368.** \[16\] Show that subsumption and downhill resolution imply unit conditioning: Any preprocessor that does transformations 2 and 4 will also do transformation 1.

- **► 369.** \[21\] (N. Eén and A. Biere.) Suppose $l$ appears only in clauses $C_1$, $\dots$, $C_p$ and $\bar{l}$ appears only in clauses $C_1'$, $\dots$, $C_q'$, where we have $C_1 = (l \lor l_1 \lor \cdots \lor l_r)$ and $C_j' = (\bar{l} \lor \bar{l}_j)$ for $1 \le j \le r$. Prove that we can eliminate $|l|$ by using the erp rule $\bar{l} \leftarrow (l_1 \lor \cdots \lor l_r)$ and replacing those $p + q$ clauses by only $(p - 2)r + q$ others, namely
  $$\{C_1 \diamond C_j' \mid r < j \le q\} \cup \{C_i \diamond C_j' \mid 1 < i \le p,\ 1 \le j \le r\}.$$

<!-- [Vol. 4B | Book Page 351 | PDF Page 371] -->
<a id="page-351"></a>

  (The case $r = 1$ is especially important. In many applications — for example in the examples of fault testing, tomography, and the “Life in 4” problem about extending Fig. 78 — more than half of all variable eliminations admit this simplification.)

- **370.** \[20\] The clauses obtained by resolution might be needlessly complex even when exercise 369 doesn’t apply. For example, suppose that variable $x$ appears only in the clauses $(x \lor a) \land (x \lor \bar{a} \lor c) \land (\bar{x} \lor b) \land (\bar{x} \lor \bar{b} \lor \bar{c})$. Resolution replaces those four clauses by three others: $(a \lor b) \land (a \lor \bar{b} \lor \bar{c}) \land (\bar{a} \lor b \lor c)$. Show, however, that only *two* clauses, both *binary*, would actually suffice in this particular case.

- **371.** \[24\] By preprocessing repeatedly with transformations 1–4, and using exercise 369, prove that the $32$ clauses (9) of $\mathit{waerden}(3, 3; 9)$ are unsatisfiable.

- **372.** \[30\] Find a “small” set of clauses that *cannot* by solved entirely via transformations 1–4 and the use of exercise 369.

- **373.** \[25\] The answer to exercise 228 defines $2m + \sum_{j=1}^m (j - 1)^2 \approx m^3/3$ clauses in $m^2$ variables that suffice to refute the anti-maximal-element axioms of (99)–(101). Algorithm L needs exponential time to handle these clauses, according to Theorem R; and experiments show that they are bad news for Algorithm C too. Show, however, that preprocessing with transformations 1–4 will rapidly prove them unsatisfiable.

- **► 374.** \[32\] Design data structures for the efficient representation of clauses within a SAT preprocessor. Also design algorithms that (a) resolve clauses $C$ and $C'$ with respect to a variable $x$; (b) find all clauses $C'$ that are subsumed by a given clause $C$; (c) find all clauses $C'$ that are self-subsumed by a given clause $C$ and a literal $\bar{x} \in C$.

- **375.** \[21\] Given $|l|$, how can one test efficiently whether or not the special situation in exercise 369 applies, using (and slightly extending) the data structures of exercise 374?

- **► 376.** \[36\] After a preprocessor has found a transformation that reduces the current set of clauses, it is supposed to try again and look for further simplifications. (See (160).) Suggest methods that will avoid unnecessary repetition of previous work, by using (and slightly extending) the data structures of exercise 374.

- **377.** \[22\] (V. Vassilevska Williams.) If $G$ is a graph with $n$ vertices and $m$ edges, construct a 2SAT problem $F$ with $3n$ variables and $6m$ clauses, such that $G$ contains a triangle (a $3$-clique) if and only if $F$ has a failed literal.

- **378.** \[20\] (*Blocked clause elimination.*) Clause $C = (l \lor l_1 \lor \cdots \lor l_q)$ is said to be *blocked* by the literal $l$ if every clause that contains $\bar{l}$ also contains either $\bar{l}_1$ or $\cdots$ or $\bar{l}_q$. Exercise 161(b) proves that clause $C$ can be removed without making an unsatisfiable problem satisfiable. Show that this transformation requires an erp rule, even though it doesn’t eliminate any of the variables. What erp rule works?

- **► 379.** \[20\] (*Blocked self-subsumption.*) Consider the clause $(a \lor b \lor c \lor d)$, and suppose that every clause containing $\bar{a}$ but not $\bar{b}$ nor $\bar{c}$ also contains $d$. Show that we can then shorten the clause to $(a \lor b \lor c)$ without affecting satisfiability. Is an erp rule needed?

- **380.** \[21\] Sometimes we can use self-subsumption backwards, for example by weakening the clause $(l_1 \lor l_2 \lor l_3)$ to $(l_1 \lor \cdots \lor l_k)$ if each intermediate replacement of $(l_1 \lor \cdots \lor l_j)$ by $(l_1 \lor \cdots \lor l_{j-1})$ is justifiable for $3 < j \le k$. Then, if we’re lucky, the clause $(l_1 \lor \cdots \lor l_k)$ is weak enough to be eliminated; in such cases we are allowed to eliminate $(l_1 \lor l_2 \lor l_3)$.

  - **a)** Show that $(a \lor b \lor c)$ can be eliminated if it is accompanied by the additional clauses $(a \lor b \lor \bar{d})$, $(a \lor d \lor e)$, $(b \lor d \lor \bar{e})$.
  - **b)** Show that $(a \lor b \lor c)$ can also be eliminated when accompanied by $(a \lor b \lor \bar{d})$, $(a \lor \bar{c} \lor \bar{d})$, $(b \lor d \lor \bar{e})$, $(b \lor \bar{c} \lor \bar{e})$, provided that no other clauses contain $\bar{c}$.

<!-- [Vol. 4B | Book Page 352 | PDF Page 372] -->
<a id="page-352"></a>

  - **c)** What erp rules, if any, are needed for those eliminations?

- **381.** \[22\] Combining exercises 379 and 380, show that any one of the clauses in
  $$(\bar{x}_1 \lor x_2) \land (\bar{x}_2 \lor x_3) \land \cdots \land (\bar{x}_{n-1} \lor x_n) \land (\bar{x}_n \lor x_1)$$
  can be removed if there are no other clauses with negative literals. State the erp rules.

- **382.** \[30\] Although the techniques in the preceding exercises are computationally difficult to apply, show that a lookahead forest based on the dependency digraph can be used to discover some of those simplifications efficiently.

- **► 383.** \[23\] (*Inprocessing.*) A SAT solver can partition its database of current clauses into two parts, the “hard” clauses $\Phi$ and the “soft” clauses $\Psi$. Initially $\Psi$ is empty, while $\Phi$ is $F$, the set of all input clauses. Four kinds of changes are subsequently allowed:

  - **Learning.** We can append a new soft clause $C$, provided that $\Phi \cup \Psi \cup C$ is satisfiable whenever $\Phi \cup \Psi$ is satisfiable.
  - **Forgetting.** We can discard (purge) any soft clause.
  - **Hardening.** We can reclassify any soft clause and call it hard.
  - **Softening.** We can reclassify any hard clause $C$ and call it soft, provided that $\Phi$ is satisfiable whenever $\Phi \setminus C$ is satisfiable. In this case we also should output any necessary erp rules, which change the settings of variables in such a way that any solution to $\Phi \setminus C$ becomes a solution to $\Phi$.

  - **a)** Prove that, throughout any such procedure, $F$ is satisfiable $\iff \Phi$ is satisfiable $\iff \Phi \cup \Psi$ is satisfiable.
  - **b)** Furthermore, given any solution to $\Phi$, we obtain a solution to $F$ by applying the erp rules in reverse order.
  - **c)** What is wrong with the following scenario? Start with one hard clause, $(x)$, and no soft clauses. Reclassify $(x)$ as soft, using the erp rule $x \leftarrow 1$. Then append a new soft clause $(\bar{x})$.
  - **d)** If $C$ is certifiable for $\Phi$ (see exercise 385), can we safely learn $C$?
  - **e)** If $C$ is certifiable for $\Phi \setminus C$, can we safely forget $C$?
  - **f)** In what cases is it legitimate to discard a clause, hard or soft, that is subsumed by another clause, hard or soft?
  - **g)** In what cases is self-subsumption permissible?
  - **h)** Explain how to eliminate all clauses that involve a particular variable $x$.
  - **i)** Show that, if $z$ is a new variable, we can safely learn the three new soft clauses $(x \lor z)$, $(y \lor z)$, $(\bar{x} \lor \bar{y} \lor \bar{z})$ in Tseytin’s concept of extended resolution.

- **384.** \[25\] Continuing the previous exercise, show that we can always safely forget any clause $C$ that contains a literal $l$ for which $C \diamond C'$ is certifiable for $\Phi \setminus C$ whenever $C' \in \Phi$ contains $\bar{l}$. What erp rule is appropriate?

- **385.** \[22\] Clause $C$ is called *certifiable* for a set of clauses $F$ if $F \land \overline{C} \vdash_1 \epsilon$, as in (119). It is said to be *absorbed* by $F$ if it is nonempty and $F \land \overline{C \setminus l} \vdash_1 l$ for every $l \in C$, or if it is empty and $F \vdash_1 \epsilon$. (Every clause of $F$ is obviously absorbed by $F$.)

  - **a)** True or false: If $C$ is absorbed by $F$, it is certifiable for $F$.
  - **b)** Which of $\{\bar{1}, \bar{1}2, \bar{1}\bar{2}3\}$ are implied by, certifiable for, or absorbed by $R'$ in (7)?
  - **c)** If $C$ is certifiable for $F$ and if all clauses of $F$ are absorbed by $F'$, prove that $C$ is certifiable for $F'$.
  - **d)** If $C$ is absorbed by $F$ and if all clauses of $F$ are absorbed by $F'$, prove that $C$ is absorbed by $F'$.

<!-- [Vol. 4B | Book Page 353 | PDF Page 373] -->
<a id="page-353"></a>

- **► 386.** \[*M31*\] Let Algorithm $\text{C}_0$ be a variant of Algorithm C that (i) makes all decisions at random; (ii) never forgets a learned clause; and (iii) restarts whenever a new clause has been learned. (Thus, step C5 ignores $M_{\text{p}}$ and $M_{\text{f}}$; step C6 chooses $l$ uniformly at random from among the $2(n - F)$ currently unassigned literals; step C8 backjumps while $F > i_1$, instead of while $F > i_{d'+1}$; and after step C9 has stored a new clause, with $d > 0$, it simply sets $d \leftarrow 0$ and returns to C5. The data structures $\texttt{HEAP}$, $\texttt{HLOC}$, $\texttt{OVAL}$, $\texttt{ACT}$ are no longer used.) We will prove that Algorithm $\text{C}_0$ is, nevertheless, quite powerful.

  In the remainder of this exercise, $F$ denotes the set of clauses known by Algorithm $\text{C}_0$, both original and learned; in particular, the unit clauses of $F$ will be the first literals $L_0$, $L_1$, $\dots$, $L_{i_1-1}$ on the trail. If $C$ is any clause and if $l \in C$, we define
  $$\operatorname{score}(F, C, l) = \begin{cases}
  \infty, & \text{if } F \land \overline{C \setminus l} \vdash_1 l; \\
  \bigl|\{l' \mid F \land \overline{C \setminus l} \vdash_1 l'\}\bigr|, & \text{otherwise.}
  \end{cases}$$
  Thus $\operatorname{score}(F, C, l)$ represents the total number of literals on the trail after making all the unforced decisions of $\overline{C} \setminus \bar{l}$, if no conflict arises. We say that Algorithm $\text{C}_0$ performs a “helpful round” for $C$ and $l$ if (i) every decision literal belongs to $\overline{C}$; and (ii) $\bar{l}$ is chosen as a decision literal only if the other elements of $\overline{C}$ are already in the trail.

  - **a)** Let $C$ be certifiable for $F$, and suppose that $\operatorname{score}(F, C, l) < \infty$ for some $l \in C$. Prove that if $F'$ denotes $F$ together with a clause learned on a round that’s helpful for $C$ and $l$, then $\operatorname{score}(F', C, l) > \operatorname{score}(F, C, l)$.
  - **b)** Furthermore $\operatorname{score}(F', C, l) \ge \operatorname{score}(F, C, l)$ after an unhelpful round.
  - **c)** Therefore $C$ will be absorbed by the set $F'$ of known clauses after at most $|C|n$ helpful rounds have occurred.
  - **d)** If $|C| = k$, show that $\Pr(\text{helpful round}) \ge (k - 1)!/(2n)^k \ge 1/(4n^k)$.
  - **e)** Consequently, by exercise 385(c), if there exists a certificate of unsatisfiability $(C_1, \dots, C_t)$ for a family of clauses $F$ with $n$ variables, Algorithm $\text{C}_0$ will prove $F$ unsatisfiable after learning an average of $\mu \le 4\sum_{i=1}^t |C_i|n^{1+|C_i|}$ clauses. (And it will q.s. need to learn at most $\mu n \ln n$ clauses, by exercise MPR–102.)

- **► 387.** \[21\] Graph $G$ is said to be *embedded* in graph $G'$ if every vertex $v$ of $G$ corresponds to a distinct vertex $v'$ of $G'$, where $u' \mathrel{\text{---}} v'$ in $G'$ whenever $u \mathrel{\text{---}} v$ in $G$. Explain how to construct clauses that are satisfiable if and only if $G$ can be embedded in $G'$.

- **388.** \[20\] Show that the problems of deciding whether or not a given graph $G$ (a) contains a $k$-clique, (b) can be $k$-colored, or (c) has a Hamiltonian cycle can all be regarded as graph embedding problems.

- **► 389.** \[22\] In this $4 \times 4$ diagram, it’s possible to trace out the phrase ‘$\texttt{THE\char`\ OF\char`\ COMPUTER\char`\ PROGRAMMING}$’ by making only king moves and knight moves, *except* for the final step from $\texttt{N}$ to $\texttt{G}$.
  $$\begin{array}{|c|c|c|c|}
  \hline
  \texttt{N} & \texttt{T} & \texttt{E} & \texttt{F} \\ \hline
  \texttt{H} & \texttt{I} & \texttt{R} & \texttt{\char`\ } \\ \hline
  \texttt{U} & \texttt{P} & \texttt{O} & \texttt{A} \\ \hline
  \texttt{M} & \texttt{M} & \texttt{C} & \texttt{G} \\ \hline
  \end{array}$$
  Rearrange the letters so that the entire phrase can be traced.

- **► 390.** \[23\] Let $G$ be a graph with vertices $V$, edges $E$, $|E| = m$, $|V| = n$, and $s, t \in V$.

  - **a)** Construct $O(kn)$ clauses that are satisfiable if and only if there’s a path of length $k$ or less from $s$ to $t$, given $k$.
  - **b)** Construct $O(m)$ clauses that are satisfiable if and only if there’s at least one path from $s$ to $t$.
  - **c)** Construct $O(n^2)$ clauses that are satisfiable if and only if $G$ is connected.
  - **d)** Construct $O(km)$ clauses that are *un*satisfiable if and only if there’s a path of length $k$ or less from $s$ to $t$, given $k$.

<!-- [Vol. 4B | Book Page 354 | PDF Page 374] -->
<a id="page-354"></a>

  - **e)** Construct $O(m)$ clauses that are *un*satisfiable if and only if there’s at least one path from $s$ to $t$.
  - **f)** Construct $O(m)$ clauses that are *un*satisfiable if and only if $G$ is connected. (This construction is much better than (c), in a sparse graph.)

- **391.** \[*M25*\] The values of two integer variables satisfy $0 \le x, y < d$, and they are to be represented as $l$-bit quantities $x_{l-1} \dots x_0$, $y_{l-1} \dots y_0$, where $l = \lceil \lg d \rceil$. Specify three different ways to encode the relation $x \ne y$:

  - **a)** Let $x = (x_{l-1} \dots x_0)_2$ and $y = (y_{l-1} \dots y_0)_2$; and let the encoding enforce the conditions $(x_{l-1} \dots x_0)_2 < d$, and $(y_{l-1} \dots y_0)_2 < d$, as well as ensuring that $x \ne y$ by introducing $2l + 1$ additional clauses in $l$ auxiliary variables.
  - **b)** Like (a), but there are $d$ additional clauses (not $2l + 1$), and no auxiliaries.
  - **c)** All bit patterns $x_{l-1} \dots x_0$ and $y_{l-1} \dots y_0$ are valid, but some values might have two different patterns. The encoding has $d$ clauses and no auxiliary variables.

- **392.** \[22\] The blank spaces in the following diagrams can be filled with letters in such a way that all occurrences of the same letter are rookwise connected:

![Exercise 7.2.2.2–392(a): Rookwise connected letter puzzles (i)–(v)](../../assets/vol4b/ex_7_2_2_2_392_a.png)

  - **a)** Demonstrate how to do it. (Puzzle *(i)* is easy; the others less so.)
  - **b)** Similarly, solve the following puzzles — but use *kingwise* connectedness instead.

![Exercise 7.2.2.2–392(b): Kingwise connected letter puzzles (vi)–(viii)](../../assets/vol4b/ex_7_2_2_2_392_b.png)

  - **c)** Construct clauses with which a SAT solver can solve general puzzles of this kind: Given a graph $G$ and disjoint sets of vertices $T_1$, $T_2$, $\dots$, $T_t$, a solution should exhibit disjoint *connected* sets of vertices $S_1$, $S_2$, $\dots$, $S_t$, with $T_j \subseteq S_j$ for $1 \le j \le t$.

- **393.** \[25\] (T. R. Dawson, 1911.) Show that it’s possible for each white piece in the accompanying chess diagram to capture the corresponding black piece, via a path that doesn’t intersect any of the other paths. How can SAT help to solve this problem?

![Exercise 7.2.2.2–393: Dawson's 1911 chess path puzzle](../../assets/vol4b/ex_7_2_2_2_393_chess.png)

- **394.** \[25\] One way to encode the at-most-one constraint $S_{\le 1}(y_1, \dots, y_p)$ is to introduce $l = \lceil \lg p \rceil$ auxiliary variables together with the following $nl + n - 2^l$ clauses, which essentially “broadcast” the value of $j$ when $y_j$ becomes true:
  $$\bigl(\bar{y}_j \lor (-1)^{b_t} a_t\bigr) \quad \text{for } 1 \le j \le p,\ 1 \le t \le q = \lfloor \lg(2p - j) \rfloor,\ \text{where } 2p - j = (1 b_1 \dots b_q)_2.$$
  For example, the clauses when $p = 3$ are $(\bar{y}_1 \lor a_1) \land (\bar{y}_1 \lor \bar{a}_2) \land (\bar{y}_2 \lor a_1) \land (\bar{y}_2 \lor a_2) \land (\bar{y}_3 \lor \bar{a}_1)$.

  Experiment with this encoding by applying it to Langford’s problem, using it in place of (13) whenever $p \ge 7$.

- **395.** \[20\] What clauses should replace (15), (16), and (17) if we want to use the order encoding for a graph coloring problem?

<!-- [Vol. 4B | Book Page 355 | PDF Page 375] -->
<a id="page-355"></a>

- **► 396.** \[23\] (*Double clique hints.*) If $x$ has one of the $d$ values $\{0, 1, \dots, d - 1\}$, we can represent it binarywise with respect to *two* different orderings by letting $x^j = [x \ge j]$ and $\hat{x}^j = [x\pi \ge j]$ for $1 \le j < d$, where $\pi$ is any given permutation. For example, if $d = 4$ and $(0\pi, 1\pi, 2\pi, 3\pi) = (2, 3, 0, 1)$, the representations $x^1 x^2 x^3 : \hat{x}^1 \hat{x}^2 \hat{x}^3$ of $0$, $1$, $2$, and $3$ are respectively $000{:}110$, $100{:}111$, $110{:}000$, and $111{:}100$. This double ordering allows us to encode graph coloring problems by including not only the hints (162) but also
  $$\bigl(\overline{\hat{v}_1^{d-k+1}} \lor \cdots \lor \overline{\hat{v}_k^{d-k+1}}\bigr) \land \bigl(\hat{v}_1^{k-1} \lor \cdots \lor \hat{v}_k^{k-1}\bigr),$$
  whenever the vertices $\{v_1, \dots, v_k\}$ form a $k$-clique.

  Explain how to construct clauses for this encoding, and experiment with coloring the $n \times n$ queens graph when $(0\pi, 1\pi, 2\pi, 3\pi, 4\pi, \dots) = (0, d - 1, 1, d - 2, 2, \dots)$ is the inverse of the organ-pipe permutation.

- **► 397.** \[22\] (N. Tamura, 2014.) Suppose $x_0$, $x_1$, $\dots$, $x_{p-1}$ are integer variables with the range $0 \le x_i < d$, represented in order encoding by Boolean variables $x_i^j = [x_i \ge j]$ for $0 \le i < p$ and $1 \le j < d$. Show that the *all-different* constraint, “$x_i \ne x_j$ for $0 \le i < j < p$,” can be nicely encoded by introducing auxiliary integer variables $y_0$, $y_1$, $\dots$, $y_{d-1}$ with the range $0 \le y_j < p$, represented in order encoding by Boolean variables $y_j^i = [y_j \ge i]$ for $1 \le i < p$ and $0 \le j < d$, and by devising clauses to enforce the condition $x_i = j \implies y_j = i$. Furthermore, hints analogous to (162) can be given.

- **398.** \[18\] Continuing exercise 397, what’s an appropriate way to enforce the all-different constraint when $x_0$, $\dots$, $x_{p-1}$ are represented in the *direct* encoding?

- **► 399.** \[23\] If the variables $u$ and $v$ range over $d$ values $\{1, \dots, d\}$, it’s natural to encode them directly as sequences $u_1 \dots u_d$ and $v_1 \dots v_d$, where $u_i = [u = i]$ and $v_j = [v = j]$, using the at-least-one clauses (15) and the at-most-one clauses (17). A *binary constraint* tells us which pairs $(i, j)$ are legal; for example, the graph-coloring constraint says that $i \ne j$ when $i$ and $j$ are the colors of adjacent vertices in some graph.

  One way to specify such a constraint is to assert the *preclusion clauses* $(\bar{u}_i \lor \bar{v}_j)$ for all *illegal* pairs $(i, j)$, as we did for graph coloring in (16). But there’s also another general way: We can assert the *support clauses*
  $$\bigwedge_{i=1}^d \Bigl(\bar{u}_i \lor \bigvee\{v_j \mid (i, j) \text{ is legal}\}\Bigr) \land \bigwedge_{j=1}^d \Bigl(\bar{v}_j \lor \bigvee\{u_i \mid (i, j) \text{ is legal}\}\Bigr)$$
  instead. Graph coloring with $d$ colors would then be represented by clauses such as $(\bar{u}_3 \lor v_1 \lor v_2 \lor v_4 \lor \cdots \lor v_d)$, when $u$ and $v$ are adjacent.

  - **a)** Suppose $t$ of the $d^2$ pairs $(i, j)$ are legal. How many preclusion clauses are needed? How many support clauses?
  - **b)** Prove that the support clauses are always at least as strong as the preclusion clauses, in the sense that all consequences of the preclusion clauses under unit propagation are also consequences of the support clauses under unit propagation, given any partial assignment to the binary variables $\{u_1, \dots, u_d, v_1, \dots, v_d\}$.
  - **c)** Conversely, in the case of the graph-coloring constraint, the preclusion clauses are also at least as strong as the support clauses (hence equally strong).
  - **d)** However, exhibit a binary constraint for which the support clauses are strictly stronger than the preclusion clauses.

- **400.** \[25\] Experiment with preclusion clauses versus support clauses by applying them to the $n$ queens problem. Use Algorithms L, C, and W for comparison.

- **401.** \[16\] If $x$ has the unary representation $x^1 x^2 \dots x^{d-1}$, what is the unary representation of (a) $y = \lceil x/2 \rceil$? (b) $z = \lfloor (x + 1)/3 \rfloor$?

<!-- [Vol. 4B | Book Page 356 | PDF Page 376] -->
<a id="page-356"></a>

- **402.** \[18\] If $x$ has the unary representation $x^1 x^2 \dots x^{d-1}$, encode the further condition that $x$ is (a) even; (b) odd.

- **403.** \[20\] Suppose $x$, $y$, $z$ have the order encoding, with $0 \le x, y, z < d$. What clauses enforce (a) $\min(x, y) \le z$? (b) $\max(x, y) \le z$? (c) $\min(x, y) \ge z$? (d) $\max(x, y) \ge z$?

- **► 404.** \[21\] Continuing exercise 403, encode the condition $|x - y| \ge a$, for a given constant $a \ge 1$, using $d + 1 - a$ clauses of length $\le 4$ and no auxiliary variables.

- **► 405.** \[*M23*\] The purpose of this exercise is to encode the constraint $ax + by \le c$, when $a$, $b$, $c$ are integer constants, assuming that $x$, $y$ are order-encoded with range $[0\mathinner{..}d)$.

  - **a)** Prove that it suffices to consider cases where $a, b, c > 0$.
  - **b)** Exhibit a suitable encoding for the special case $13x - 8y \le 7$, $d = 8$.
  - **c)** Exhibit a suitable encoding for the special case $13x - 8y \ge 1$, $d = 8$.
  - **d)** Specify an encoding that works for general $a$, $b$, $c$, $d$.

- **406.** \[*M24*\] Order-encode (a) $xy \le a$ and (b) $xy \ge a$, when $a$ is an integer constant.

- **► 407.** \[*M22*\] If $x$, $y$, $z$ are order-encoded, with $0 \le x, y < d$ and $0 \le z < 2d - 1$, the clauses
  $$\bigwedge_{k=1}^{2d-2} \bigwedge_{j=\max(0, k+1-d)}^k (\bar{x}^j \lor \bar{y}^{k-j} \lor z^k)$$
  are satisfiable if and only if $x + y \le z$; this is the basic idea underlying (20). Another way to encode the same relation is to introduce new order-encoded variables $u$ and $v$, and to construct clauses for the relations $\lfloor x/2 \rfloor + \lfloor y/2 \rfloor \le u$ and $\lceil x/2 \rceil + \lceil y/2 \rceil \le v$, recursively using methods for numbers less than $\lceil d/2 \rceil$ and $\lfloor d/2 \rfloor + 1$. Then we can finish the job by letting $z^1 = v^1$, $z^{2d-2} = v^d$ ($d$ even) or $u^{d-1}$ ($d$ odd), and appending the clauses
  $$(\bar{u}^j \lor z^{2j}) \land (\bar{v}^{j+1} \lor z^{2j}) \land (\bar{u}^j \lor \bar{v}^{j+1} \lor z^{2j+1}), \quad \text{for } 1 \le j \le d - 2.$$

  - **a)** Explain why the alternative method is valid.
  - **b)** For what values of $d$ does that method produce fewer clauses?
  - **c)** Consider analogous methods for the relation $x + y \ge z$.

- **► 408.** \[25\] (*Open shop scheduling.*) Consider a system of $m$ machines and $n$ jobs, together with an $m \times n$ matrix of nonnegative integer weights $W = (w_{ij})$ that represent the amount of uninterrupted time on machine $i$ that is needed by job $j$.

  The open shop scheduling problem seeks a way to get all the work done in $t$ units of time, without assigning two jobs simultaneously to the same machine and without having two machines simultaneously assigned to the same job. We want to minimize $t$, which is called the “makespan” of the schedule.

  For example, suppose $m = n = 3$ and $W = \left(\begin{smallmatrix} 7 & 0 & 3 \\ 1 & 7 & 2 \\ 2 & 3 & 5 \end{smallmatrix}\right)$. A “greedy” algorithm, which repeatedly fills the lexicographically smallest time slot $(t, i, j)$ such that $w_{ij} > 0$ but neither machine $i$ nor job $j$ have yet been scheduled at time $t$, achieves a makespan of $12$ with the following schedule:

![Exercise 7.2.2.2–408: Open shop schedule of makespan 12](../../assets/vol4b/ex_7_2_2_2_408_schedule.png)

  - **a)** Is $12$ the optimum makespan for this $W$?
  - **b)** Prove that the greedy algorithm always produces a schedule whose makespan is less than $\bigl(\max_{i=1}^m \sum_{j=1}^n w_{ij}\bigr) + \bigl(\max_{j=1}^n \sum_{i=1}^m w_{ij}\bigr)$, unless $W$ is entirely zero.

<!-- [Vol. 4B | Book Page 357 | PDF Page 377] -->
<a id="page-357"></a>

  - **c)** Suppose machine $i$ begins to work on job $j$ at time $s_{ij}$, when $w_{ij} > 0$. What conditions should these starting times satisfy, in order to achieve the makespan $t$?
  - **d)** Show that the *order encoding* of these variables $s_{ij}$ yields SAT clauses that nicely represent any open shop scheduling problem.
  - **e)** Let $\lfloor W/k \rfloor$ be the matrix obtained by replacing each element $w_{ij}$ of $W$ by $\lfloor w_{ij}/k \rfloor$. Prove that if the open shop scheduling problem for $\lfloor W/k \rfloor$ and $t$ is unsatisfiable, so is the problem for $W$ and $kt$.

- **► 409.** \[*M26*\] Continuing exercise 408, find the best makespans in the following cases:

  - **a)** $m = 3$, $n = 3r + 1$; $w_{1j} = w_{2(r+j)} = w_{3(2r+j)} = a_j$ for $1 \le j \le r$; $w_{1n} = w_{2n} = w_{3n} = \lfloor (a_1 + \cdots + a_r)/2 \rfloor$; otherwise $w_{ij} = 0$. (The positive integers $a_j$ are given.)
  - **b)** $m = 4$, $n = r + 2$; $w_{1j} = (r + 1)a_j$ and $w_{2j} = 1$ for $1 \le j \le r$; $w_{2(n-1)} = w_{2n} = (r + 1)\lfloor (a_1 + \cdots + a_r)/2 \rfloor$; $w_{3(n-1)} = w_{4n} = w_{2n} + r$; otherwise $w_{ij} = 0$.
  - **c)** $m = n$; $w_{jj} = n - 2$, $w_{jn} = w_{nj} = 1$ for $1 \le j < n$; otherwise $w_{ij} = 0$.
  - **d)** $m = 2$; $w_{1j} = a_j$ and $w_{2j} = b_j$ for $1 \le j \le n$, where $a_1 + \cdots + a_n = b_1 + \cdots + b_n = s$ and $a_j + b_j \le s$ for $1 \le j \le n$.

- **410.** \[24\] Exhibit clauses for the constraint $13x - 8y \le 7$ when $x$ and $y$ are *log-encoded* as $3$-bit integers $x = (x_2 x_1 x_0)_2$ and $y = (y_2 y_1 y_0)_2$. (Compare with exercise 405(b).)

- **► 411.** \[25\] If $x = (x_m \dots x_1)_2$, $y = (y_n \dots y_1)_2$, and $z = (z_{m+n} \dots z_1)_2$ stand for binary numbers, the text explains how to encode the relation $xy = z$ with fewer than $20mn$ clauses, using Napier–Dadda multiplication. Explain how to encode the relations $xy \le z$ and $xy \ge z$ with fewer than $9mn$ and $11mn$ clauses, respectively.

- **412.** \[40\] Experiment with the encoding of somewhat large numbers by using a radix-$d$ representation in which each digit has the order encoding.

- **413.** \[*M22*\] Find all CNF formulas for the function $(x_1 \oplus y_1) \lor \cdots \lor (x_n \oplus y_n)$.

- **414.** \[*M20*\] How many clauses will remain after the auxiliary variables $a_1$, $\dots$, $a_{n-1}$ of (169) have been eliminated by resolution?

- **► 415.** \[*M22*\] Generalize (169) to an encoding of lexicographic order on $d$-ary vectors, $(x_1 \dots x_n)_d \le (y_1 \dots y_n)_d$, where each $x_k = x_k^1 + \cdots + x_k^{d-1}$ and $y_k = y_k^1 + \cdots + y_k^{d-1}$ has the order encoding. What modifications to your construction will encode the *strict* relation $x_1 \dots x_n < y_1 \dots y_n$?

- **416.** \[20\] Encode the condition ‘if $x_1 \dots x_n = y_1 \dots y_n$ then $u_1 \dots u_m = v_1 \dots v_m$’, using $2m + 2n + 1$ clauses and $n + 1$ auxiliary variables. *Hint:* $2n$ of the clauses are in (172).

- **417.** \[21\] Continuing exercise 42, what is the Tseytin encoding of the ternary mux operation ‘$s \leftarrow t\mathbin{?} u : v$’? Use it to justify the translation of branching programs via (173).

- **418.** \[23\] Use a branching program to construct clauses that are satisfiable if and only if $(x_{ij})$ is an $m \times n$ Boolean matrix whose rows satisfy the hidden weighted bit function $h_n$ and whose columns satisfy the complementary function $\bar{h}_m$. In other words,
  $$r_i = \sum_{j=1}^n x_{ij},\quad c_j = \sum_{i=1}^m x_{ij},\quad \text{and}\quad x_{i r_i} = 1,\ x_{c_j j} = 0,\quad \text{assuming that } x_{i0} = x_{0j} = 0.$$

- **419.** \[*M21*\] If $m, n \ge 3$, find (by hand) all solutions to the problem of exercise 418 such that (a) $\sum x_{ij} = m + 1$ (the minimum); (b) $\sum x_{ij} = mn - n - 1$ (the maximum).

- **420.** \[18\] Derive (175) mechanically (that is, “without thinking”) from the Boolean chain $s \leftarrow x_1 \oplus x_2$, $c \leftarrow x_1 \land x_2$, $t \leftarrow s \oplus x_3$, $c' \leftarrow s \land x_3$, requiring $c = c' = 0$.

<!-- [Vol. 4B | Book Page 358 | PDF Page 378] -->
<a id="page-358"></a>

- **421.** \[18\] Derive (176) mechanically from the branching program $I_5 = (\bar{1}\mathbin{?} 4 : 3)$, $I_4 = (\bar{2}\mathbin{?} 1 : 2)$, $I_3 = (\bar{2}\mathbin{?} 2 : 0)$, $I_2 = (\bar{3}\mathbin{?} 1 : 0)$, beginning at $I_5$.

- **422.** \[11\] What does unit propagation deduce when the additional clause $(x_1)$ or $(x_2)$ is appended to (a) $F$ in (175)? (b) $G$ in (176)?

- **423.** \[22\] A representation $F$ that satisfies a condition like (180) but with $l$ replaced by $\epsilon$ can be called “weakly forcing.” Exercise 422 shows that (175) and (176) are weakly forcing. Does the BDD of *every* function define a weakly forcing encoding, via (173)?

- **► 424.** \[20\] The dual of the Pi function has the prime clauses $\{\bar{1}\bar{2}\bar{3}, \bar{1}3\bar{4}, 2\bar{3}\bar{4}, 234, 12\}$ (see 7.1.1–(30)). Can any of them be omitted from a forcing representation?

- **425.** \[18\] A clause with exactly one positive literal is called a definite Horn clause, and Algorithm 7.1.1C computes the “core” of such clauses. If $F$ consists of definite Horn clauses, prove that $x$ is in the core if and only if $F \vdash_1 x$, if and only if $F \land (\bar{x}) \vdash_1 \epsilon$.

- **► 426.** \[*M20*\] Suppose $F$ is a set of clauses that represent $f(x_1, \dots, x_n)$ using auxiliary variables $\{a_1, \dots, a_m\}$ as in (170), where $m > 0$. Let $G$ be the clauses that result after variable $a_m$ has been eliminated as in (112).

  - **a)** True or false: If $F$ is forcing then $G$ is forcing.
  - **b)** True or false: If $F$ is not forcing then $G$ is not forcing.

- **427.** \[*M30*\] Exhibit a function $f(x_1, \dots, x_n)$ for which every set of forcing clauses that uses no auxiliary variables has size $\Omega(3^n/n^2)$, although $f$ can actually be represented by a *polynomial* number of forcing clauses when auxiliary variables are introduced. *Hint:* See exercise 7.1.1–116.

- **428.** \[*M27*\] A generic graph $G$ on vertices $\{1, \dots, n\}$ can be characterized by $\binom{n}{2}$ Boolean variables $X = \{x_{ij} \mid 1 \le i < j \le n\}$, where $x_{ij} = [i \mathrel{\text{---}} j \text{ in } G]$. Properties of $G$ can therefore be regarded as Boolean functions, $f(X)$.

  - **a)** Let $f_{nd}(X) = [\chi(G) \le d]$; that is, $f_{nd}$ is true if and only if $G$ has a $d$-coloring. Construct clauses $F_{nd}$ that represent the function $f_{nd}(X) \lor y$, using auxiliary variables $Z = \{z_{jk} \mid 1 \le j \le n,\ 1 \le k \le d\}$ that mean “vertex $j$ has color $k$.”
  - **b)** Let $G_{nd}$ be a forcing representation of the Boolean function $F_{nd}(X, y, Z)$, and suppose that $G_{nd}$ has $M$ clauses in $N$ variables. (These $N$ variables should include the $\binom{n}{2} + 1 + nd$ variables of $F_{nd}$, along with an arbitrary number of additional auxiliaries.) Explain how to construct a monotone Boolean chain of cost $O(M N^2)$ for the function $\bar{f}_{nd}$ (see exercise 7.1.2–84), given the clauses of $G_{nd}$.

  *Note:* Noga Alon and Ravi B. Boppana, *Combinatorica* **7** (1987), 1–22, proved that every monotone chain for this function has length $\exp\Omega((n/\log n)^{1/3})$ when $d + 1 = \lfloor (n/\lg n)^{2/3}/4 \rfloor$. Hence $M$ and $N$ cannot both be of polynomial size.

- **429.** \[22\] Prove that Bailleux and Boufkhad’s clauses (20), (21) are forcing: If any $r$ of the $x$’s have been set to $1$, then unit propagation will force all the others to $0$.

- **430.** \[25\] Similarly, Sinz’s clauses (18) and (19) are forcing.

- **► 431.** \[20\] Construct efficient, forcing clauses for the relation $x_1 + \cdots + x_m \le y_1 + \cdots + y_n$.

- **432.** \[24\] Exercise 404 gives clauses for the relation $|x - y| \ge a$. Are they forcing?

- **► 433.** \[25\] Are the lexicographic-constraint clauses in (169) forcing?

- **434.** \[21\] Let $L_l$ be the language defined by the regular expression $0^* 1^l 0^*$; in other words, the binary string $x_1 \dots x_n$ is in $L_l$ if and only if it consists of zero or more $0$s followed by exactly $l$ $1$s followed by zero or more $0$s.

  - **a)** Explain why the following clauses are satisfiable if and only if $x_1 \dots x_n \in L_l$: (i) $(\bar{p}_k \lor \bar{x}_k)$, $(\bar{p}_k \lor p_{k-1})$, and $(\bar{p}_{k-1} \lor x_k \lor p_k)$ for $1 \le k \le n$, also $(p_0)$; (ii) $(\bar{q}_k \lor \bar{x}_k)$,

<!-- [Vol. 4B | Book Page 359 | PDF Page 379] -->
<a id="page-359"></a>

    $(\bar{q}_k \lor q_{k+1})$, and $(\bar{q}_{k+1} \lor x_k \lor q_k)$ for $1 \le k \le n$, also $(q_{n+1})$; (iii) $(\bar{r}_k \lor p_{k-1}) \land \bigwedge_{0 \le d < l} (\bar{r}_k \lor x_{k+d}) \land (\bar{r}_k \lor q_{k+l})$ for $1 \le k \le n + 1 - l$, also $(r_1 \lor \cdots \lor r_{n+1-l})$.
  - **b)** Show that those clauses are forcing when $l = 1$ but not when $l = 2$.

- **► 435.** \[28\] Given $l \ge 2$, construct a set of $O(n\log l)$ clauses that characterize the language $L_l$ of exercise 434 and are forcing.

- **436.** \[*M32*\] (*Nondeterministic finite-state automata.*) A regular language $L$ on the alphabet $A$ can be defined in the following well-known way: Let $Q$ be a finite set of “states,” and let $I \subseteq Q$ and $O \subseteq Q$ be designated “input states” and “output states.” Also let $T \subseteq Q \times A \times Q$ be a set of “transition rules.” Then the string $x_1 \dots x_n$ is in $L$ if and only if there’s a sequence of states $q_0$, $q_1$, $\dots$, $q_n$ such that $q_0 \in I$, $(q_{k-1}, x_k, q_k) \in T$ for $1 \le k \le n$, and $q_n \in O$.

  Given such a definition, where $A = \{0, 1\}$, use auxiliary variables to construct clauses that are satisfiable if and only if $x_1 \dots x_n \in L$. The clauses should be forcing, and there should be at most $O(n|T|)$ of them.

  As an example, write out the clauses for the language $L_2 = 0^* 1^2 0^*$ of exercise 434.

- **437.** \[*M21*\] Extend exercise 436 to the general case where $A$ has more than two letters.

- **438.** \[21\] Construct a set of forcing clauses that are satisfiable if and only if a given binary string $x_1 \dots x_n$ contains exactly $t$ runs of $1$s, having lengths $(l_1, l_2, \dots, l_t)$ from left to right. (Equivalently, the string $x_1 \dots x_n$ should belong to the language defined by the regular expression $0^* 1^{l_1} 0^+ 1^{l_2} 0^+ \dots 0^+ 1^{l_t} 0^*$.)

- **► 439.** \[30\] Find efficient forcing clauses for the constraint that $x_1 + \cdots + x_n = t$ and that there are no two consecutive $1$s. (This is the special case $l_1 = \cdots = l_t = 1$ of the previous exercise, but a much simpler construction is possible.)

- **440.** \[*M33*\] Extend exercise 436 to *context free languages*, which can be defined by a set $S \subseteq N$ and by production rules $U$ and $W$ of the following well-known forms: $U \subseteq \{P \to a \mid P \in N,\ a \in A\}$ and $W \subseteq \{P \to QR \mid P, Q, R \in N\}$, where $N$ is a set of “nonterminal symbols.” A string $x_1 \dots x_n$ with each $x_j \in A$ belongs to the language if and only if it can be produced from a nonterminal symbol $P \in S$.

- **441.** \[*M35*\] Show that any threshold function $f(x_1, \dots, x_n) = [w_1 x_1 + \cdots + w_n x_n \ge t]$ has a forcing representation whose size is polynomial in $\log|w_1| + \cdots + \log|w_n|$.

- **► 442.** \[*M27*\] The unit propagation relation $\vdash_1$ can be generalized to $k$th order propagation $\vdash_k$ as follows: Let $F$ be a family of clauses and let $l$ be a literal. If $(l_1, l_2, \dots, l_p)$ is a sequence of literals, we write $L_q^- = \{l_1, \dots, l_{q-1}, \bar{l}_q\}$ for $1 \le q \le p$. Then
  $$\begin{aligned}
  F \vdash_0 l &\iff \epsilon \in F; \\
  F \vdash_{k+1} l &\iff F|L_1^- \vdash_k \epsilon,\ F|L_2^- \vdash_k \epsilon,\ \dots,\ \text{and } F|L_p^- \vdash_k \epsilon \\
  &\phantom{\iff{}} \qquad\text{for some strictly distinct literals } l_1, l_2, \dots, l_p \text{ with } l_p = l; \\
  F \vdash_k \epsilon &\iff F \vdash_k l \text{ and } F \vdash_k \bar{l} \text{ for some literal } l.
  \end{aligned}$$

  - **a)** Verify that $\vdash_1$ corresponds to unit propagation according to this definition.
  - **b)** Describe $\vdash_2$ informally, using the concept of “failed literals.”
  - **c)** Prove that $F \vdash_k \epsilon$ or $F \vdash_k \bar{l}$ implies $F|l \vdash_k \epsilon$ for all literals $l$, and furthermore that $F \vdash_k \epsilon$ implies $F \vdash_{k+1} \epsilon$, for all $k \ge 0$.
  - **d)** True or false: $F \vdash_k l$ implies $F \vdash_{k+1} l$.
  - **e)** Let $L_k(F) = \{l \mid F \vdash_k l\}$. What is $L_k(R')$, where $R'$ appears in (7) and $k \ge 0$?
  - **f)** Given $k \ge 1$, explain how to compute $L_k(F)$ and $F|L_k(F)$ in $O(n^{2k-1} m)$ steps, when $F$ has $m$ clauses in $n$ variables.

<!-- [Vol. 4B | Book Page 360 | PDF Page 380] -->
<a id="page-360"></a>

- **443.** \[*M24*\] (*A hierarchy of hardness.*) Continuing the previous exercise, a family of clauses $F$ is said to belong to class $\text{UC}_k$ if it has the property that
  $$F|L \vdash \epsilon \implies F|L \vdash_k \epsilon \qquad \text{for all sets of strictly distinct literals } L.$$
  (“Whenever a partial assignment yields unsatisfiable clauses, the inconsistency can be detected by $k$th order propagation.”) And $F$ is said to belong to class $\text{PC}_k$ if
  $$F|L \vdash l \implies F|L \vdash_k l \qquad \text{for all sets of strictly distinct literals } L \cup l.$$

  - **a)** Prove that $\text{PC}_0 \subset \text{UC}_0 \subset \text{PC}_1 \subset \text{UC}_1 \subset \text{PC}_2 \subset \text{UC}_2 \subset \cdots$, where the set inclusions are strict (each class is contained in but unequal to its successor).
  - **b)** Describe all families $F$ that belong to the smallest class, $\text{PC}_0$.
  - **c)** Give interesting examples of families in the next smallest class, $\text{UC}_0$.
  - **d)** True or false: If $F$ contains $n$ variables, $F \in \text{PC}_n$.
  - **e)** True or false: If $F$ contains $n$ variables, $F \in \text{UC}_{n-1}$.
  - **f)** Where do the clauses $R'$ of (7) fall in the hierarchy?

- **444.** \[*M26*\] The following *single lookahead unit resolution* algorithm, called SLUR, returns either ‘sat’, ‘unsat’, or ‘maybe’, depending on whether a given set $F$ of clauses is satisfiable, unsatisfiable, or beyond its ability to decide via easy propagations:

  - **E1.** [Propagate.] If $F \vdash_1 \epsilon$, terminate (‘unsat’). Otherwise set $F \leftarrow F|\{l \mid F \vdash_1 l\}$.
  - **E2.** [Satisfied?] If $F = \emptyset$, terminate (‘sat’). Otherwise set $l$ to any literal within $F$.
  - **E3.** [Lookahead and propagate.] If $F|l \not\vdash_1 \epsilon$, set $F \leftarrow F|l|\{l' \mid F|l \vdash_1 l'\}$ and return to E2. Otherwise if $F|\bar{l} \not\vdash_1 \epsilon$, $F \leftarrow F|\bar{l}|\{l' \mid F|\bar{l} \vdash_1 l'\}$ and return to E2. Otherwise terminate (‘maybe’). $\blacksquare$

  Notice that this algorithm doesn’t backtrack after committing itself in E2 to either $l$ or $\bar{l}$.

  - **a)** If $F$ consists of Horn clauses, possibly renamed (see exercise 7.1.1–55), prove that SLUR will never return ‘maybe’, regardless of how it chooses $l$ in step E2.
  - **b)** Find four clauses $F$ on three variables such that SLUR always returns ‘sat’, although $F$ is *not* a set of possibly renamed Horn clauses.
  - **c)** Prove that SLUR never returns ‘maybe’ if and only if $F \in \text{UC}_1$ (see exercise 443).
  - **d)** Explain how to implement SLUR in linear time with respect to total clause length.

- **► 445.** \[22\] Find short certificates of unsatisfiability for the pigeonhole clauses (106)–(107), when they are supplemented by (a) (181); (b) (182); (c) (183).

- **446.** \[*M10*\] What’s the maximum number of edges in a subgraph of $K_{m,n}$ that has girth $\ge 6$? (Express your answer in terms of $Z(m, n)$.)

- **► 447.** \[22\] Determine the maximum number of edges in a girth-$8$ subgraph of $K_{8,8}$.

- **448.** \[*M25*\] What is $Z(m, n)$ when $m$ is odd and $n = m(m - 1)/6$? *Hint:* See 6.5–(16).

- **449.** \[21\] Exhibit $n \times n$ quad-free matrices that contain the maximum number of $1$s and obey the lexicographic constraints (185), (186), for $8 \le n \le 16$.

- **450.** \[25\] Prove that there is essentially only one $10 \times 10$ quad-free system of points and lines with $34$ incidences. *Hint:* First show that every line must contain either $3$ points or $4$ points; hence every point must belong to either $3$ lines or $4$ lines.

- **► 451.** \[28\] Find a way to color the squares of a $10 \times 10$ board with three colors, so that no rectangle has four corners of the same color. Prove furthermore that every such “nonchromatic rectangle” board has the color distribution $\{34, 34, 32\}$, not $\{34, 33, 33\}$. But show that if any square of the board is removed, a nonchromatic rectangle is possible with $33$ squares of each color.

<!-- [Vol. 4B | Book Page 361 | PDF Page 381] -->
<a id="page-361"></a>

- **452.** \[34\] Find a nonchromatic rectangle with *four* colors on an $18 \times 18$ board.

- **453.** \[*M23*\] An $m \times n$ matrix $X = (x_{ij})$ is said to be *decomposable* if it has row indices $R \subseteq \{1, \dots, m\}$ and column indices $C \subseteq \{1, \dots, n\}$ such that $0 < |R| + |C| < m + n$, with $x_{ij} = 0$ whenever $(i \in R \text{ and } j \notin C)$ or $(i \notin R \text{ and } j \in C)$. It represents a bipartite graph on the vertices $\{u_1, \dots, u_m\}$ and $\{v_1, \dots, v_n\}$, if $[u_i \mathrel{\text{---}} v_j] = [x_{ij} \ne 0]$.

  - **a)** Prove that $X$ is indecomposable if and only if its bipartite graph is connected.
  - **b)** The *direct sum* $X' \oplus X''$ of matrices $X'$ and $X''$, where $X'$ is $m' \times n'$ and $X''$ is $m'' \times n''$, is the $(m' + m'') \times (n' + n'')$ “block diagonal” matrix $X$ that has $X'$ in its upper left corner, $X''$ in the lower right corner, and zeros elsewhere (see 7–(40)). True or false: If the rows and columns of $X'$ and $X''$ are nonnegative and lexicographically ordered as in (185) and (186), so are the rows and columns of $X$.
  - **c)** Let $X$ be any nonnegative matrix whose rows and columns are lexicographically nonincreasing, as in (185) and (186). True or false: $X$ is decomposable if and only if $X$ is a direct sum of smaller matrices $X'$ and $X''$.

- **454.** \[15\] If $\tau$ is an endomorphism for the solutions of $f$, show that $f(x) = f(x\tau)$ for every *cyclic* element $x$ (every element that’s in a cycle of $\tau$).

- **455.** \[*M20*\] Suppose we know that (187) is an endomorphism of some given clauses $F$ on the variables $\{x_1, x_2, x_3, x_4\}$. Can we be sure that $F$ is satisfiable if and only if $F \land C$ is satisfiable, when (a) $C = \bar{1}2\bar{4}$, i.e., $C = (\bar{x}_1 \lor x_2 \lor \bar{x}_4)$? (b) $C = 2\bar{3}\bar{4}$? (c) $C = 123$? (d) $C = 1\bar{3}4$?

- **456.** \[*M21*\] For how many functions $f(x_1, x_2, x_3, x_4)$ is (187) an endomorphism?

- **457.** \[*HM19*\] Show that every Boolean $f(x_1, x_2, x_3, x_4)$ has more than $51$ quadrillion endomorphisms, and an $n$-variable function has more than $2^{2^n(n-1)}$.

- **458.** \[20\] The simplification of clauses by removing an autarky can be regarded as the exploitation of an endomorphism. Explain why.

- **► 459.** \[20\] Let $X_{ij}$ denote the submatrix of $X$ consisting of the first $i$ rows and the first $j$ columns. Show that the numbers $\operatorname{sweep}(X_{ij})$ satisfy a simple recurrence, from which it’s easy to compute $\operatorname{sweep}(X) = \operatorname{sweep}(X_{mn})$.

- **460.** \[21\] Given $m$, $n$, $k$, and $r$, construct clauses that are satisfied by an $m \times n$ binary matrix $X = (x_{ij})$ if and only if $\operatorname{sweep}(X) \le k$ and $\sum_{i,j} x_{ij} \ge r$.

- **461.** \[20\] What additional clauses will rule out non-fixed points of $\tau_1$ and $\tau_2$?

- **462.** \[*M22*\] Explain why $\tau_1$, $\tau_2$, and $\tau_3$ preserve satisfiability in the sweep problem.

- **► 463.** \[*M21*\] Show that $X$ is a fixed point of $\tau_1$, $\tau_2$, and $\tau_3$ if and only if its rows and columns are nondecreasing. Therefore the maximum of $\nu X = \sum_{i,j} x_{ij}$ over all binary matrices of sweep $k$ is a simple function of $m$, $n$, and $k$.

- **► 464.** \[*M25*\] Transformations $\tau_1$ and $\tau_2$ don’t change the text’s example $10 \times 10$ matrix. Prove that they will never change *any* $10 \times 10$ matrix of sweep $3$ that has $\nu X = 51$.

- **465.** \[*M21*\] Justify the text’s rule for simultaneous endomorphisms in the perfect matching problem: Any perfect matching must lead to one that’s fixed by every $\tau_{uv}$.

- **466.** \[*M23*\] Prove that when $mn$ is even, the text’s even-odd rule (190) for endomorphisms of $m \times n$ domino coverings has exactly one fixed point.

- **467.** \[20\] Mutilate the $7 \times 8$ and $8 \times 7$ boards by removing the upper right and lower left cells. What domino coverings are fixed by all the even-odd endomorphisms like (190)?

<!-- [Vol. 4B | Book Page 362 | PDF Page 382] -->
<a id="page-362"></a>

- **468.** \[20\] Experiment with the mutilated chessboard problem when the even-odd endomorphisms are modified so that (a) they use the *same* rule for all $i$ and $j$; or (b) they each make an independent random choice between horizontal and vertical.

- **► 469.** \[*M25*\] Find a certificate of unsatisfiability $(C_1, C_2, \dots, C_t)$ for the fact that an $8 \times 8$ chessboard minus cells $(1, 8)$ and $(8, 1)$ cannot be exactly covered by dominoes $h_{ij}$ and $v_{ij}$ that are fixed under all of the even-odd endomorphisms. Each $C_k$ for $1 \le k < t$ should be a single positive literal. (Therefore the clauses for this problem belong to the relatively simple class $\text{PC}_2$ in the hierarchy of exercise 443.)

- **► 470.** \[*M22*\] Another class of endomorphisms, one for *every* $4$-cycle, can also be used in perfect matching problems: Let the *vertices* (instead of the edges) be totally ordered in some fashion. Every $4$-cycle can be written $v_0 \mathrel{\text{---}} v_1 \mathrel{\text{---}} v_2 \mathrel{\text{---}} v_3 \mathrel{\text{---}} v_0$, with $v_0 > v_1 > v_3$ and $v_0 > v_2$; the corresponding endomorphism changes any solution for which $v_0 v_1 = v_2 v_3 = 1$ by setting $v_0 v_1 \leftarrow v_2 v_3 \leftarrow 0$ and $v_1 v_2 \leftarrow v_3 v_0 \leftarrow 1$. Prove that every perfect matching leads to a fixed point of all these transformations.

- **471.** \[16\] Find all fixed points of the mappings in exercise 470 when the graph is $K_{2n}$.

- **472.** \[*M25*\] Prove that even-odd endomorphisms such as (190) in the domino covering problem can be regarded as instances of the endomorphisms in exercise 470.

- **► 473.** \[*M23*\] Generalize exercise 470 to endomorphisms for the unsatisfiable clauses of Tseytin’s graph parity problems in exercise 245.

- **474.** \[*M20*\] A signed permutation $\sigma$ is a *symmetry* of $f(x)$ if and only if $f(x) = f(x\sigma)$ for all $x$, and it is an *antisymmetry* if and only if we have $f(x) = \bar{f}(x\sigma)$ for all $x$.

  - **a)** How many signed permutations of $n$ elements are possible?
  - **b)** Write $7 5 \bar{1} \bar{4} \bar{2} 6 \bar{3}$ in cycle form, as an unsigned permutation of $\{1, \dots, 7, \bar{1}, \dots, \bar{7}\}$.
  - **c)** For how many functions $f$ of four variables is $\bar{4} 1 3 \bar{2}$ a symmetry?
  - **d)** For how many functions $f$ of four variables is $\bar{4} 1 3 \bar{2}$ an antisymmetry?
  - **e)** For how many $f(x_1, \dots, x_7)$ is $7 5 \bar{1} \bar{4} \bar{2} 6 \bar{3}$ a symmetry or antisymmetry?

- **475.** \[*M22*\] Continuing exercise 474, a Boolean function is called *asymmetric* if the identity is its only symmetry; it is *totally asymmetric* if it is asymmetric and has no antisymmetries.

  - **a)** If $f$ is totally asymmetric, how many functions are equivalent to $f$ under the operations of permuting variables, complementing variables, and/or complementing the function?
  - **b)** According to (a) and 7.1.1–(95), the function $(x \lor y) \land (x \oplus z)$ is not totally asymmetric. What is its nontrivial symmetry?
  - **c)** Prove that if $f$ is not asymmetric, it has an automorphism of prime order $p$.
  - **d)** Show that if $(uvw)(\bar{u}\bar{v}\bar{w})$ is a symmetry of $f$, so is $(uv)(\bar{u}\bar{v})$.
  - **e)** Make a similar statement if $f$ has a symmetry of the form $(uvwxy)(\bar{u}\bar{v}\bar{w}\bar{x}\bar{y})$.
  - **f)** Conclude that, if $n \le 5$, the Boolean function $f(x_1, \dots, x_n)$ is totally asymmetric if and only if no signed involution is a symmetry or antisymmetry of $f$.
  - **g)** However, exhibit a counterexample to that statement when $n = 6$.

- **476.** \[*M23*\] For $n \le 5$, find Boolean functions of $n$ variables that are (a) asymmetric but not totally asymmetric; (b) totally asymmetric. Furthermore, your functions should be the easiest to evaluate (in the sense of having a smallest possible Boolean chain), among all functions that qualify. *Hint:* Combine exercises 475 and 477.

- **► 477.** \[23\] (*Optimum Boolean evaluation.*) Construct clauses that are satisfiable if and only if there is an $r$-step normal Boolean chain that computes $m$ given functions $g_1$,

<!-- [Vol. 4B | Book Page 363 | PDF Page 383] -->
<a id="page-363"></a>

  $\dots$, $g_m$ on $n$ variables. (For example, if $n = 3$ and $g_1 = \langle x_1 x_2 x_3 \rangle$, $g_2 = x_1 \oplus x_2 \oplus x_3$, such clauses with $r = 4$ and $5$ enable a SAT solver to discover a “full adder” of minimum cost; see 7.1.2–(1) and 7.1.2–(22).) *Hint:* Represent each bit of the truth tables.

- **► 478.** \[23\] Suggest ways to break symmetry in the clauses of exercise 477.

- **► 479.** \[25\] Use SAT technology to find optimum circuits for the following problems:

  - **a)** Compute $z_2$, $z_1$, and $z_0$, when $x_1 + x_2 + x_3 + x_4 = (z_2 z_1 z_0)_2$ (see 7.1.2–(27)).
  - **b)** Compute $z_2$, $z_1$, and $z_0$, when $x_1 + x_2 + x_3 + x_4 + x_5 = (z_2 z_1 z_0)_2$.
  - **c)** Compute all four symmetric functions $S_0$, $S_1$, $S_2$, $S_3$ of $\{x_1, x_2, x_3\}$.
  - **d)** Compute all five symmetric functions $S_0$, $S_1$, $S_2$, $S_3$, $S_4$ of $\{x_1, x_2, x_3, x_4\}$.
  - **e)** Compute the symmetric function $S_3(x_1, x_2, x_3, x_4, x_5, x_6)$.
  - **f)** Compute the symmetric function $S_{0,4}(x_1, \dots, x_6) = [(x_1 + \cdots + x_6) \bmod 4 = 0]$.
  - **g)** Compute all eight minterms of $\{x_1, x_2, x_3\}$ (see 7.1.2–(30)).

- **480.** \[25\] Suppose the values $0$, $1$, $2$ are encoded by the two-bit codes $x_l x_r = 00$, $01$, and $1\ast$, respectively, where $10$ and $11$ both represent $2$. (See Eq. 7.1.3–(120).)

  - **a)** Find an optimum circuit for mod $3$ addition: $z_l z_r = (x_l x_r + y_l y_r) \bmod 3$.
  - **b)** Find an optimum circuit that computes $z_l z_r = (x_1 + x_2 + x_3 + y_l y_r) \bmod 3$.
  - **c)** Conclude that $[x_1 + \cdots + x_n \equiv a\ (\text{modulo } 3)]$ can be computed in $< 3n$ steps.

- **► 481.** \[28\] An ordered bit pair $xy$ can be encoded by another ordered bit pair $[\![xy]\!] = (x \oplus y)y$ without loss of information, because $[\![xy]\!] = uv$ implies $[\![uv]\!] = xy$.

  - **a)** Find an optimum circuit that computes $([\![zz']\!])_2 = x_1 + x_2 + x_3$.
  - **b)** Let $\nu[\![uv]\!] = (u \oplus v) + v$, and note that $\nu[\![00]\!] = 0$, $\nu[\![01]\!] = 2$, $\nu[\![1\ast]\!] = 1$. Find an optimum circuit that, given $x_1 \dots x_5$, computes $z_1 z_2 z_3$ such that we have $\nu[\![x_1 x_2]\!] + \nu[\![x_3 x_4]\!] + x_5 = 2\nu[\![z_1 z_2]\!] + z_3$.
  - **c)** Use that circuit to prove by induction that the “sideways sum” $(z_{\lfloor \lg n \rfloor} \dots z_1 z_0)_2 = x_1 + x_2 + \cdots + x_n$ can always be computed with fewer than $4.5n$ gates.

- **► 482.** \[26\] (*Erdős discrepancy patterns.*) The binary sequence $y_1 \dots y_t$ is called *strongly balanced* if we have $\bigl|\sum_{j=1}^k (2y_j - 1)\bigr| \le 2$ for $1 \le k \le t$.

  - **a)** Show that this balance condition needs to be checked only for odd $k \ge 3$.
  - **b)** Describe clauses that efficiently characterize a strongly balanced sequence.
  - **c)** Construct clauses that are satisfied by $x_1 x_2 \dots x_n$ if and only if $x_d x_{2d} \dots x_{\lfloor n/d \rfloor d}$ is strongly balanced for $1 \le d \le n$.

- **483.** \[21\] Symmetry between colors was broken in the coloring problems of Table 6 by assigning fixed colors to a large clique in each graph. But many graphs have no large clique, so a different strategy is necessary. Explain how to encode the “restricted growth string” principle (see Section 7.2.1.5) with appropriate clauses, given an ordering $v_1 v_2 \dots v_n$ of the vertices: The color of $v_j$ must be at most one greater than the largest color assigned to $\{v_1, \dots, v_{j-1}\}$. (In particular, $v_1$ always has color $1$.)

  Experiment with this scheme by applying it to the Mycielski graphs of exercise 7.2.2.1–116.

- **484.** \[22\] (*Graph quenching.*) A graph with vertices $(v_1, \dots, v_n)$ is called “quenchable” if either (i) $n = 1$; or (ii) there’s a $k$ such that $v_k \mathrel{\text{---}} v_{k+1}$ and the graph on $(v_1, \dots, v_{k-1}, v_{k+1}, \dots, v_n)$ can be quenched; or (iii) there’s an $l$ such that $v_l \mathrel{\text{---}} v_{l+3}$ and the graph on $(v_1, \dots, v_{l-1}, v_{l+3}, v_{l+1}, v_{l+2}, v_{l+4}, \dots, v_n)$ can be quenched.

  - **a)** Find a $4$-element graph that is quenchable although $v_3 \not\mathrel{\text{---}} v_4$.
  - **b)** Construct clauses that are satisfiable if and only if a given graph is quenchable. *Hint:* Use the following three kinds of variables for this model-checking problem:
<!-- [Vol. 4B | Book Page 364 | PDF Page 384] -->
<a id="page-364"></a>

    $x_{t,i,j} = [v_i \mathrel{\text{---}} v_j \text{ at time } t]$, for $1 \le i < j \le n - t$; $q_{t,k} = [\text{a quenching move of type (ii) leads to time } t + 1]$; $s_{t,l} = [\text{a quenching move of type (iii) leads to time } t + 1]$.

- **► 485.** \[23\] Sometimes successive transitions in the previous exercise are commutative: For example, the effect of $q_{t,k}$ and $q_{t+1,k+1}$ is the same as $q_{t,k+2}$ and $q_{t+1,k}$. Explain how to break symmetry in such cases, by allowing only one of the two possibilities.

- **486.** \[21\] (*Late Binding Solitaire.*) Shuffle a deck and deal out $18$ cards; then try to reduce these $18$ piles to a single pile, using a sequence of “captures” in which one pile is placed on top of another pile. A pile can capture only the pile to its immediate left, or the pile found by skipping left over two other piles. Furthermore a capture is permitted only if the top card in the capturing pile has the same suit or the same rank as the top card in the captured pile. For example, consider the following deal:
  $$\text{J}\heartsuit\ 5\heartsuit\ 10\clubsuit\ 8\diamondsuit\ \text{J}\clubsuit\ \text{A}\clubsuit\ \text{K}\spadesuit\ \text{A}\heartsuit\ 4\clubsuit\ 8\spadesuit\ 5\spadesuit\ 5\diamondsuit\ 2\diamondsuit\ 10\spadesuit\ \text{A}\spadesuit\ 6\heartsuit\ 3\heartsuit\ 10\diamondsuit$$
  Ten captures are initially possible, including $5\heartsuit \times \text{J}\heartsuit$, $\text{A}\clubsuit \times\times 10\clubsuit$, and $5\diamondsuit \times 5\spadesuit$. Some captures then make others possible, as in $8\spadesuit \times\times \text{K}\spadesuit \times\times 8\diamondsuit$.

  If captures must be made “greedily” from left to right as soon as possible, this game is the same as the first $18$ steps of a classic one-player game called “Idle Year,” and we wind up with five piles \[see *Dick’s Games of Patience* (1883), 50–52\]. But if we cleverly hold back until all $18$ cards have been dealt, we can do much better.

  Show that one can win from this position, but not if the first move is $\text{A}\clubsuit \times \text{J}\clubsuit$.

- **► 487.** \[27\] There are $\binom{64}{8} = 4426165368$ ways to place eight queens on a chessboard. Long ago, W. H. Turton asked which of them causes the maximum number of vacant squares to remain unattacked. \[See W. W. Rouse Ball, *Mathematical Recreations and Problems*, third edition (London: Macmillan, 1896), 109–110.\]

  Every subset $S$ of the vertices of a graph has three *boundary sets* defined thus:
  $$\begin{aligned}
  \partial S &= \text{the set of all edges with exactly one endpoint } \in S; \\
  \partial_{\text{out}} S &= \text{the set of all vertices } \notin S \text{ with at least one neighbor } \in S; \\
  \partial_{\text{in}} S &= \text{the set of all vertices } \in S \text{ with at least one neighbor } \notin S.
  \end{aligned}$$
  Find the minimum and maximum sizes of $\partial S$, $\partial_{\text{out}} S$, and $\partial_{\text{in}} S$, over all $8$-element sets $S$ in the queen graph $Q_8$ (exercise 7.1.4–241). Which set answers Turton’s question?

- **► 488.** \[24\] (*Peaceable armies of queens.*) Prove that armies of nine white queens and nine black queens can coexist on a chessboard without attacking each other, but armies of size $10$ cannot, by devising appropriate sets of clauses and applying Algorithm C. Also examine the effects of symmetry breaking. (This problem has sixteen symmetries, because we can swap colors and/or rotate and/or reflect the board.) How large can coexisting armies of queens be on $n \times n$ boards, for $n \le 11$?

- **489.** \[*M21*\] Find a recurrence for $T_n$, the number of signed involutions on $n$ elements.

- **► 490.** \[15\] Does Theorem E hold also when $p_1 p_2 \dots p_n$ is any *signed* permutation?

- **► 491.** \[22\] The unsatisfiable clauses $R$ in (6) have the signed permutation $234\bar{1}$ as an automorphism. How can this fact help us to verify their unsatisfiability?

- **492.** \[*M20*\] Let $\tau$ be a *signed mapping* of the variables $\{x_1, \dots, x_n\}$; for example, the signed mapping ‘$\bar{4}13\bar{3}$’ stands for the operation $(x_1, x_2, x_3, x_4) \mapsto (x_{\bar{4}}, x_1, x_3, x_{\bar{3}}) = (\bar{x}_4, x_1, x_3, \bar{x}_3)$. When a signed mapping is applied to a clause, some of the resulting literals might coincide; or two literals might become complementary, making a tautology. When $\tau = \bar{4}13\bar{3}$, for instance, we have $(123)\tau = \bar{4}13$, $(13\bar{4})\tau = \bar{4}3$, $(1\bar{3}\bar{4})\tau = \wp$.

<!-- [Vol. 4B | Book Page 365 | PDF Page 385] -->
<a id="page-365"></a>

  A family $F$ of clauses is said to be “closed” under a signed mapping $\tau$ if $C\tau$ is subsumed by some clause of $F$ whenever $C \in F$. Prove that $\tau$ is an endomorphism of $F$ in such a case.

- **493.** \[20\] The problem $\mathit{waerden}(3, 3; 9)$ has four symmetries, because we can reflect and/or complement all the variables. How can we speed up the proof of unsatisfiability by adding clauses to break those symmetries?

- **494.** \[21\] Show that if $(uvw)(\bar{u}\bar{v}\bar{w})$ is a symmetry of some clauses $F$, we’re allowed to break symmetries as if $(uv)(\bar{u}\bar{v})$, $(uw)(\bar{u}\bar{w})$, and $(vw)(\bar{v}\bar{w})$ were also symmetries. For example, if $i < j < k$ and if $(ijk)(\bar{i}\bar{j}\bar{k})$ is a symmetry, we can assert $(\bar{x}_i \vee x_j) \wedge (\bar{x}_j \vee x_k)$ with respect to the global ordering $p_1 \dots p_n = 1 \dots n$. What are the corresponding binary clauses when the symmetry is (i) $(ij\bar{k})(\bar{i}\bar{j}k)$? (ii) $(i\bar{j}k)(\bar{i}j\bar{k})$? (iii) $(i\bar{j}\bar{k})(\bar{i}jk)$?

- **495.** \[*M22*\] Spell out the details of how we can justify appending clauses to assert (185) and (186), using Corollary E, whenever we have an $m \times n$ problem whose variables $x_{ij}$ possess both row and column symmetry. (In other words we assume that $x_{ij} \mapsto x_{(i\pi)(j\rho)}$ is an automorphism for all permutations $\pi$ of $\{1, \dots, m\}$ and $\rho$ of $\{1, \dots, n\}$.)

- **► 496.** \[*M20*\] B. C. Dull reasoned as follows: “The pigeonhole clauses have row and column symmetry. Therefore we can assume that the rows are lexicographically increasing from top to bottom, and the columns are lexicographically increasing from right to left. Consequently the problem is easily seen to be unsatisfiable.” Was he correct?

- **497.** \[22\] Use BDD methods to determine the number of $8 \times 8$ binary matrices that have both rows and columns in nondecreasing lexicographic order. How many of them have exactly $r$ $1$s, for $r = 24$, $r = 25$, $r = 64 - 25 = 39$, and $r = 64 - 24 = 40$?

- **498.** \[22\] Justify adding the symmetry-breakers (183) to the pigeonhole clauses.

- **499.** \[21\] In the pigeonhole problem, is it legitimate to include the clauses (183) together with clauses that enforce lexicographic row and column order?

- **500.** \[16\] The precocious student J. H. Quick decided to extend the monkey wrench principle, arguing that if $F_0 \cup S \vdash l$ then the original clauses $F$ can be replaced by $F|l$. But he soon realized his mistake. What was it?

- **501.** \[22\] Martin Gardner introduced an interesting queen placement problem in *Scientific American* **235**, 4 (October 1976), 134–137: “Place $r$ queens on an $m \times n$ chessboard so that (i) no three are in the same row, column, or diagonal; (ii) no empty square can be occupied without breaking rule (i); and (iii) $r$ is as small as possible.” Construct clauses that are satisfiable if and only if there’s a solution to conditions (i) and (ii) with at most $r$ queens. (A similar problem was considered in exercise 7.1.4–242.)

- **502.** \[16\] (*Closest strings.*) Given binary strings $s_1, \dots, s_m$ of length $n$, and threshold parameters $r_1, \dots, r_m$, construct clauses that are satisfiable by $x = x_1 \dots x_n$ if and only if $x$ differs from $s_j$ in at most $r_j$ positions, for $1 \le j \le m$.

- **503.** \[*M20*\] (*Covering strings.*) Given $s_j$ and $r_j$ as in exercise 502, show that *every* string of length $n$ is within $r_j$ bits of *some* $s_j$ if and only if the closest string problem has no solution with parameters $r_j' = n - 1 - r_j$.

- **► 504.** \[*M21*\] The problem in exercise 502 can be proved NP-complete as follows:

  - **a)** Let $w_j$ be the string of length $2n$ that is entirely $0$ except for $1$s in positions $2j - 1$ and $2j$, and let $w_{n+j} = \bar{w}_j$, for $1 \le j \le n$. Describe all binary strings of length $2n$ that differ from each of $w_1, \dots, w_{2n}$ in at most $n$ bit positions.
  - **b)** Given a clause $(l_1 \vee l_2 \vee l_3)$ with strictly distinct literals $l_1, l_2, l_3 \in \{x_1, \dots, x_n, \bar{x}_1, \dots, \bar{x}_n\}$, let $y$ be the string of length $2n$ that is entirely zero except that it has

<!-- [Vol. 4B | Book Page 366 | PDF Page 386] -->
<a id="page-366"></a>

    $1$ in position $2k - 1$ when some $l_i$ is $\bar{x}_k$, and $1$ in position $2k$ when some $l_i$ is $x_k$. In how many bit positions does a string that satisfies (a) differ from $y$?
  - **c)** Given a 3SAT problem $F$ with $m$ clauses and $n$ variables, use (a) and (b) to construct strings $s_1, \dots, s_{m+2n}$ of length $2n$ such that $F$ is satisfiable if and only if the closest string problem is satisfiable with $r_j = n + [j > 2n]$.
  - **d)** Illustrate your construction in (c) by exhibiting the closest string problems that correspond to the simple 3SAT problems $R$ and $R'$ in (6) and (7).

- **505.** \[21\] Experiment with making Algorithm L nondeterministic, by randomizing the initial order of $\mathtt{VAR}$ in step L1 just as $\mathtt{HEAP}$ is initialized randomly in step C1. How does the modified algorithm perform on, say, problems D3, K0, and W2 of Table 6?

- **506.** \[22\] The *weighted variable interaction graph* of a family of clauses has one vertex for each variable and the weight $\sum 2 / (|c|(|c| - 1))$ between vertices $u$ and $v$, where the sum is over all clauses $c$ that contain both $\pm u$ and $\pm v$. Figure 95 indicates these weights indirectly, by making the heavier edges darker.

  - **a)** True or false: The sum of all edge weights is the total number of clauses.
  - **b)** Explain why the graph for test case B2 has exactly $6$ edges of weight $2$. What are the weights of the other edges in that graph?

- **► 507.** \[21\] (Marijn Heule.) Explain why “windfalls” (see (72)) help Algorithm L to deal with miter problems such as D5.

- **508.** \[*M20*\] According to Table 7, Algorithm C proved problem T3 to be unsatisfiable after learning about $323$ thousand clauses. About how many times did it enter a purging phase in step C7?

- **509.** \[20\] Several of the “training set” tasks used when tuning Algorithm C’s parameters were taken from the $100$ test cases of Table 6. Why didn’t this lead to a problem of “overfitting” (namely, of choosing parameters that are too closely associated with the trainees)?

- **510.** \[18\] When the data points A1, A2, $\dots$, X8 were plotted in Fig. 98, one by one, they sometimes covered parts of previously plotted points, because of overlaps. What test cases are partially hidden by (a) T2? (b) X6? (c) X7?

- **511.** \[22\] Problem P4 in Table 6 is a strange set of clauses that lead to extreme behavior of Algorithm C in Figs. 97 and 98; and it causes Algorithm L to “time out” in Fig. 96.

  - **a)** The preprocessing algorithm of the text needs about $1.5$ megamems to convert those $2509$ clauses in $400$ variables into just $2414$ clauses in $339$ variables. Show empirically that Algorithm L makes short work of the resulting $2414$ clauses.
  - **b)** How efficient is Algorithm C on those preprocessed clauses?
  - **c)** What is the behavior of WalkSAT on P4, with and without preprocessing?

- **512.** \[29\] Find parameters for Algorithm C that will find an Erdős discrepancy pattern $x_1 x_2 \dots x_n$ rapidly when $n = 500$. (This is problem E0 in Table 6.) Then compare the running times of nine random runs with your parameters versus nine random runs with (194), when $n = 400$, $500$, $600$, $\dots$, $1100$, $1160$, and $1161$.

- **513.** \[24\] Find parameters for Algorithm L that tune it for $\mathit{rand}(3, m, n, \mathit{seed})$.

- **514.** \[24\] The timings quoted in the text for Algorithm W, for problems in Table 6, are based on the median of nine runs using the parameters $p = .4$ and $N = 50n$, restarting from scratch if necessary until a solution is found. Those parameters worked fine in most cases, unless Algorithm W was unsuited to the task. But problem C9 was solved more quickly with $p = .6$ and $N = 2500n$ ($943\,\text{M}\mu$ versus $9.1\,\text{G}\mu$).

  Find values of $p$ and $N/n$ that give near-optimum performance for problem C9.

<!-- [Vol. 4B | Book Page 367 | PDF Page 387] -->
<a id="page-367"></a>

- **► 515.** \[23\] (*Hard sudoku.*) Specify SAT clauses with which a designer of sudoku puzzles can meet the following specifications: (i) If cell $(i, j)$ of the puzzle is blank, so is cell $(10 - i, 10 - j)$, for $1 \le i, j \le 9$. (ii) Every row, every column, and every box contains at least one blank. (Here “box” means one of sudoku’s nine special $3 \times 3$ subarrays.) (iii) No box contains an all-blank row or an all-blank column. (iv) There are at least two ways to fill every blank cell, without conflicting with nonblank entries in the same row, column, or box. (v) If a row, column, or box doesn’t already contain $k$, there are at least two places to put $k$ into that row, column, or box, without conflict. (vi) If the solution has a $2 \times 2$ subarray of the form $\begin{smallmatrix} k & l \\ l & k \end{smallmatrix}$, those four cells must not all be blank.

  (Condition (i) is a feature of “classic” sudoku puzzles. Conditions (iv) and (v) ensure that the corresponding exact cover problem has no forced moves; see Section 7.2.2.1. Condition (vi) rules out common cases with non-unique solutions.)

- **516.** \[*M49*\] Prove or disprove the *strong exponential time hypothesis*: “If $\tau < 2$, there is an integer $k$ such that no randomized algorithm can solve every $k$SAT problem in fewer than $\tau^n$ steps, where $n$ is the number of variables.”

- **517.** \[25\] Given clauses $C_1, \dots, C_m$, the *one-per-clause* satisfiability problem asks if there is a Boolean assignment $x_1 \dots x_n$ such that every clause is satisfied by a *unique* literal. In other words, we want to solve the simultaneous equations $\Sigma C_j = 1$ for $1 \le j \le m$, where $\Sigma C$ is the sum of the literals of clause $C$.

  - **a)** Prove that this problem is NP-complete, by reducing 3SAT to it.
  - **b)** Prove that this problem, in turn, can be reduced to its special case “*one-in-three* satisfiability,” where every given clause is required to be ternary.

- **518.** \[*M32*\] Given a 3SAT problem with $m$ clauses and $n$ variables, we shall construct a $(6m + n) \times (6m + n)$ matrix $M$ of integers such that the *permanent*, $\operatorname{per} M$, is zero if and only if the clauses are unsatisfiable. For example, the solvable problem (7) corresponds to the $46 \times 46$ matrix indicated here; each shaded box stands for a fixed $6 \times 6$ matrix $A$ that corresponds to a clause.

  ![Exercise 7.2.2.2–518: 46x46 matrix for problem (7)](../../assets/vol4b/ex_7_2_2_2_518_matrix.png)

  Each $A$ has three “inputs” in columns $1$, $3$, $5$ and three “outputs” in rows $2$, $4$, $6$. The first $n$ rows and the last $n$ columns correspond to variables. Outside of the $A$s, all entries are either $0$ or $2$; and the $2$s link variables to clauses, according to a scheme much like the data structures in several of the algorithms in this section: Let $I_{ij}$ and $O_{ij}$ denote the $j$th input and output of clause $i$, for $1 \le i \le m$ and $1 \le j \le 3$. Then, if literal $l$ appears in $t \ge 0$ clauses $i_1 < \cdots < i_t$, as element $j_1, \dots, j_t$, we put ‘$2$’ in column $I_{i_{k+1} j_{k+1}}$ of row $O_{i_k j_k}$ for $0 \le k \le t$ ($O_{i_0 j}$ is row $|l|$, $I_{i_{t+1} j}$ is column $6m + |l|$).

  - **a)** Find a $6 \times 6$ matrix $A = (a_{ij})$, whose elements are either $0$, $1$, or $-1$, such that
    $$\operatorname{per}\begin{pmatrix}
    a_{11} & a_{12} & a_{13} & a_{14} & a_{15} & a_{16} \\
    a_{21} + 2p & a_{22} & a_{23} + 2q & a_{24} & a_{25} + 2r & a_{26} \\
    a_{31} & a_{32} & a_{33} & a_{34} & a_{35} & a_{36} \\
    a_{41} + 2u & a_{42} & a_{43} + 2v & a_{44} & a_{45} + 2w & a_{46} \\
    a_{51} & a_{52} & a_{53} & a_{54} & a_{55} & a_{56} \\
    a_{61} + 2x & a_{62} & a_{63} + 2y & a_{64} & a_{65} + 2z & a_{66}
    \end{pmatrix} = 16\left(\operatorname{per}\begin{pmatrix} p + 1 & q & r \\ u & v + 1 & w \\ x & y & z + 1 \end{pmatrix} - 1\right).$$
    *Hint:* There’s a solution with lots of symmetry.
  - **b)** In which of the rows and columns of $M$ does ‘$2$’ occur twice? once? not at all?
  - **c)** Conclude that $\operatorname{per} M = 2^{4m+n} s$, when the 3SAT problem has exactly $s$ solutions.

<!-- [Vol. 4B | Book Page 368 | PDF Page 388] -->
<a id="page-368"></a>

- **519.** \[20\] Table 7 shows inconclusive results in a race for factoring between $\mathit{factor\_fifo}$ and $\mathit{factor\_lifo}$. What is the comparable performance of $\mathit{factor\_rand}(m, n, z, 314159)$?

- **► 520.** \[24\] Every instance of SAT corresponds in a natural way to an *integer programming feasibility* problem: To find, if possible, integers $x_1, \dots, x_n$ that satisfy the linear inequalities $0 \le x_j \le 1$ for $1 \le j \le n$ and
  $$l_1 + l_2 + \cdots + l_k \ge 1 \qquad \text{for each clause } C = (l_1 \vee l_2 \vee \cdots \vee l_k).$$
  For example, the inequality that corresponds to the clause $(x_1 \vee \bar{x}_3 \vee \bar{x}_4 \vee x_7)$ is $x_1 + (1 - x_3) + (1 - x_4) + x_7 \ge 1$; i.e., $x_1 - x_3 - x_4 + x_7 \ge -1$.

  Sophisticated “IP solvers” have been developed by numerous researchers for solving general systems of integer linear inequalities, based on techniques of “cutting planes” in high-dimensional geometry. Thus we can solve any satisfiability problem by using such general-purpose software, as an alternative to trying a SAT solver.

  Study the performance of the best available IP solvers, with respect to the $100$ sets of clauses in Table 6, and compare it to the performance of Algorithm C in Table 7.

- **521.** \[30\] Experiment with the following idea, which is much simpler than the clause-purging method described in the text: “Forget a learned clause of length $k$ with probability $p_k$,” where $p_1 \ge p_2 \ge p_3 \ge \cdots$ is a tunable sequence of probabilities.

- **► 522.** \[26\] (*Loopless shadows.*) A cyclic path within the cube $P_3 \mathbin{\square} P_3 \mathbin{\square} P_3$ is shown here, together with the three “shadows” that appear when it is projected onto each coordinate plane. Notice that the shadow at the bottom contains a loop, but the other two shadows do not. Does this cube contain a cycle whose three shadows are entirely *without* loops? Use SAT technology to find out.

  ![Exercise 7.2.2.2–522: Cyclic path within the cube P_3 \square P_3 \square P_3 with three shadows](../../assets/vol4b/ex_7_2_2_2_522_cube.png)

- **523.** \[30\] Prove that, for any $m$ or $n$, no cycle of the graph $P_m \mathbin{\square} P_n \mathbin{\square} P_2$ has loopless shadows.

- **► 524.** \[22\] Find all *Hamiltonian paths* of the cube $P_3 \mathbin{\square} P_3 \mathbin{\square} P_3$ that have loopless shadows.

- **► 525.** \[40\] Find the most difficult 3SAT problem you can that has at most $100$ variables.

- **526.** \[*M25*\] (David S. Johnson, 1974.) If $F$ has $m$ clauses, all of size $\ge k$, prove that some assignment leaves at most $m / 2^k$ clauses unsatisfied.

<!-- [Vol. 4B | Book Page 369 | PDF Page 389] -->
<a id="page-369"></a>

> *Behold once more with serious labor here*
> *Haue I refurnisht out this little frame,*
> *Repaird some parts, defectiue here and there,*
> *And passages new added to the same.*
>
> — SAMUEL DANIEL, *Certaine small Workes Heretofore Divulged* (1607)
