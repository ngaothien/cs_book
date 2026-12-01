<!-- [Vol. 4B | Book Page 65 | PDF Page 85] -->
<a id="page-65"></a>

> *What a dance*
> *do they do*
> *Lordy, how I'm tellin' you!*
> — HARRY BARRIS, *Mississippi Mud* (1927)
>
> *Don't lose your confidence if you slip,*
> *Be grateful for a pleasant trip,*
> *And pick yourself up, dust yourself off, start all over again.*
> — DOROTHY FIELDS, *Pick Yourself Up* (1936)

### 7.2.2.1. Dancing links.

One of the chief characteristics of backtrack algorithms is the fact that they usually need to *undo* everything that they *do* to their data structures. In this section we'll study some extremely simple link-manipulation techniques that modify and unmodify the structures with ease. We'll also see that these ideas have many, many practical applications.

Suppose we have a doubly linked list, in which each node $\text{X}$ has a predecessor and successor denoted respectively by $\text{LLINK}(\text{X})$ and $\text{RLINK}(\text{X})$. Then we know that it's easy to delete $\text{X}$ from the list, by setting
$$\text{RLINK}(\text{LLINK}(\text{X})) \leftarrow \text{RLINK}(\text{X}), \qquad \text{LLINK}(\text{RLINK}(\text{X})) \leftarrow \text{LLINK}(\text{X}). \tag{1}$$
At this point the conventional wisdom is to recycle node $\text{X}$, making it available for reuse in another list. We might also want to tidy things up by clearing $\text{LLINK}(\text{X})$ and $\text{RLINK}(\text{X})$ to $\Lambda$, so that stray pointers to nodes that are still active cannot lead to trouble. (See, for example, Eq. 2.2.5–(4), which is the same as $(1)$ except that it also says '$\text{AVAIL} \Leftarrow \text{X}$'.) By contrast, the dancing-links trick resists any urge to do garbage collection. *In a backtrack application, we're better off leaving $\text{LLINK}(\text{X})$ and $\text{RLINK}(\text{X})$ unchanged.* Then we can undo operation $(1)$ by simply setting
$$\text{RLINK}(\text{LLINK}(\text{X})) \leftarrow \text{X}, \qquad \text{LLINK}(\text{RLINK}(\text{X})) \leftarrow \text{X}. \tag{2}$$

For example, we might have a 4-element list, as in 2.2.5–(2):

![Equation (3): A 4-element doubly linked list](../../assets/vol4b/fig_07_2_2_1_eq3a.png)

$$\tag{3}$$

If we use $(1)$ to delete the third element, $(3)$ becomes

![Deleting the third element from (3)](../../assets/vol4b/fig_07_2_2_1_eq3b.png)

And if we now decide to delete the second element also, we get

![Deleting the second element also](../../assets/vol4b/fig_07_2_2_1_eq3c.png)

<!-- [Vol. 4B | Book Page 66 | PDF Page 86] -->
<a id="page-66"></a>

Subsequent deletion of the final element, then the first, will leave us with this:

![Equation (4): Doubly linked list after deleting all four elements](../../assets/vol4b/fig_07_2_2_1_eq4.png)

$$\tag{4}$$

The list is now empty, and its links have become rather tangled. (See exercise 1.) But we know that if we proceed to backtrack at this point, using $(2)$ to undelete elements 1, 4, 2, and 3 in that order, we will magically restore the initial state $(3)$. The choreography that underlies the motions of these pointers is fun to watch, and it explains the name "dancing links."

**Exact cover problems.** We will be seeing many examples where links dance happily and efficiently, as we study more and more examples of backtracking. The beauty of the idea can perhaps be seen most naturally in an important class of problems known as *exact covering*: We're given an $M \times N$ matrix $A$ of $0$s and $1$s, and the problem is to find all subsets of rows whose sum is exactly $1$ in every column. For example, consider the $6 \times 7$ matrix
$$A = \begin{pmatrix}
0 & 0 & 1 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 & 0 & 1 \\
0 & 1 & 1 & 0 & 0 & 1 & 0 \\
1 & 0 & 0 & 1 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 1 & 1 & 0 & 1
\end{pmatrix}. \tag{5}$$
Each row of $A$ corresponds to a subset of a 7-element universe. A moment's thought shows that there's only one way to cover all seven of these columns with disjoint rows, namely by choosing rows 1, 4, and 5. We want to teach a computer how to solve such problems, when there are many, many rows and many columns.

Matrices of $0$s and $1$s appear frequently in combinatorial problems, and they help us to understand the relations between problems that are essentially the same although they appear to be different (see exercise 5). But inside a computer, we rarely want to represent an exact cover problem explicitly as a two-dimensional array of bits, because the matrix tends to be extremely sparse: There normally are very few $1$s. Thus we'll use a different representation, essentially with one node in our data structure for each $1$ in the matrix.

Furthermore, we won't even talk about rows and columns! Some of the exact cover problems we deal with already involve concepts that are called "rows" and "columns" in their own areas of application. Instead we will speak of *options* and *items*: Each option is a set of items; and *the goal of an exact cover problem is to find disjoint options that cover all the items*.

For example, we shall regard $(5)$ as the specification of six options involving seven items. Let's name the items $a, b, c, d, e, f, g$; then the options are
$$\text{'$c\ e$'}; \qquad \text{'$a\ d\ g$'}; \qquad \text{'$b\ c\ f$'}; \qquad \text{'$a\ d\ f$'}; \qquad \text{'$b\ g$'}; \qquad \text{'$d\ e\ g$'}. \tag{6}$$
The first, fourth, and fifth options give us each item exactly once.

<!-- [Vol. 4B | Book Page 67 | PDF Page 87] -->
<a id="page-67"></a>

One of the nicest things about exact cover problems is that every tentative choice we make leaves us with a residual exact cover problem that is smaller — often substantially smaller. For example, suppose we try to cover item $a$ in $(6)$ by choosing the option '$a\ d\ g$': The residual problem has only two options,
$$\text{'$c\ e$'} \qquad \text{and} \qquad \text{'$b\ c\ f$'}, \tag{7}$$
because the other four involve the already-covered items. Now it's easy to see that $(7)$ has no solution; therefore we can *remove* option '$a\ d\ g$' from $(6)$. That leaves us with only one option for item $a$, namely '$a\ d\ f$'. And its residual,
$$\text{'$c\ e$'} \qquad \text{and} \qquad \text{'$b\ g$'}, \tag{8}$$
gives us the solution we were looking for.

Thus we're led naturally to a recursive algorithm that's based on the primitive operation of "covering an item": *To cover item $i$, we delete all of the options that involve $i$, from our database of currently active options, and we also delete $i$ from the list of items that need to be covered.* The algorithm is then quite simple.
$$\begin{aligned}
&\bullet\ \text{Select an item $i$ that needs to be covered; but terminate} \\
&\qquad \text{successfully if none are left (we've found a solution).} \\
&\bullet\ \text{If no active options involve $i$, terminate unsuccessfully} \\
&\qquad \text{(there's no solution). Otherwise cover item $i$.} \\
&\bullet\ \text{For each just-deleted option $O$ that involves $i$, one at a time, do this:} \\
&\qquad \text{for each item $j \ne i$ in $O$, cover item $j$; then} \\
&\qquad \text{recursively append $O$ to each solution of the residual problem.}
\end{aligned} \tag{9}$$
(Everything that's covered must later be uncovered, of course, as we'll see.)

Interesting details arise when we flesh out this algorithm and look at appropriate low-level mechanisms. There's a doubly linked "horizontal" list of all items that need to be covered; and each item also has its own "vertical" list of all the active options that involve it. For example, the data structures for $(6)$ are:

![Equation (10): Dancing links data structures for (6)](../../assets/vol4b/fig_07_2_2_1_eq10.png)

$$\tag{10}$$

(In this diagram, doubly linked pointers "wrap around" at the dotted lines.) The horizontal list has `LLINK` and `RLINK` pointers; the vertical lists have `ULINK` and `DLINK`. Nodes of each vertical list also point to their list header via `TOP` fields.

<!-- [Vol. 4B | Book Page 68 | PDF Page 88] -->
<a id="page-68"></a>

The top row of diagram $(10)$ shows the initial state of the horizontal item list and its associated vertical headers. The other rows illustrate the six options of $(6)$, which are represented by sixteen nodes within the vertical lists. Those options implicitly form horizontal lists, indicated by light gray lines; but their nodes *don't* need to be linked together with pointers, because the option lists don't change. We can therefore save time and space by allocating them sequentially. On the other hand, our algorithm does require an ability to traverse each option cyclically, in both directions. Therefore we insert *spacer nodes* between options. A spacer node $x$ is identified by the condition $\text{TOP}(x) \le 0$; it also has
$$\begin{aligned}
\text{ULINK}(x) &= \text{address of the first node in the option before $x$;} \\
\text{DLINK}(x) &= \text{address of the last node in the option after $x$.}
\end{aligned} \tag{11}$$

These conventions lead to the internal memory layout shown in Table 1. First come the records for individual items; those records have `NAME`, `LLINK`, and `RLINK` fields, where `NAME` is used in printouts. Then come the nodes, which have `TOP`, `ULINK`, and `DLINK` fields. The `TOP` field is, however, called `LEN` in the nodes that serve as item headers, because Algorithm X below uses those fields to store the lengths of the item lists. Nodes 8, 11, 15, 19, 23, 26, and 30 in this example are the spacers. Fields marked '—' are unused and can contain anything.

**Table 1**
THE INITIAL CONTENTS OF MEMORY CORRESPONDING TO $(6)$ AND $(10)$

| | | | | | | | | |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $i$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| $\text{NAME}(i)$: | — | `a` | `b` | `c` | `d` | `e` | `f` | `g` |
| $\text{LLINK}(i)$: | 7 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{RLINK}(i)$: | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 0 |
| $x$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| $\text{LEN}(x)$: | — | 2 | 2 | 2 | 3 | 2 | 2 | 3 |
| $\text{ULINK}(x)$: | — | 20 | 24 | 17 | 27 | 28 | 22 | 29 |
| $\text{DLINK}(x)$: | — | 12 | 16 | 9 | 13 | 10 | 18 | 14 |
| $x$: | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| $\text{TOP}(x)$: | 0 | 3 | 5 | $-1$ | 1 | 4 | 7 | $-2$ |
| $\text{ULINK}(x)$: | — | 3 | 5 | 9 | 1 | 4 | 7 | 12 |
| $\text{DLINK}(x)$: | 10 | 17 | 28 | 14 | 20 | 21 | 25 | 18 |
| $x$: | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
| $\text{TOP}(x)$: | 2 | 3 | 6 | $-3$ | 1 | 4 | 6 | $-4$ |
| $\text{ULINK}(x)$: | 2 | 9 | 6 | 16 | 12 | 13 | 18 | 20 |
| $\text{DLINK}(x)$: | 24 | 3 | 22 | 22 | 1 | 27 | 6 | 25 |
| $x$: | 24 | 25 | 26 | 27 | 28 | 29 | 30 | |
| $\text{TOP}(x)$: | 2 | 7 | $-5$ | 4 | 5 | 7 | $-6$ | |
| $\text{ULINK}(x)$: | 16 | 14 | 24 | 21 | 10 | 25 | 27 | |
| $\text{DLINK}(x)$: | 2 | 29 | 29 | 4 | 5 | 7 | — | |

OK, we're ready now to spell out precisely what happens inside the computer's memory when Algorithm X wants to cover a given item $i$:
$$\text{cover}(i) = \left\{\begin{aligned}
&\text{Set $p \leftarrow \text{DLINK}(i)$. (Undeclared variables like $p, l, r$ are local.)} \\
&\text{While $p \ne i$, $\text{hide}(p)$, then set $p \leftarrow \text{DLINK}(p)$ and repeat.} \\
&\text{Set $l \leftarrow \text{LLINK}(i)$, $r \leftarrow \text{RLINK}(i)$,} \\
&\qquad \text{$\text{RLINK}(l) \leftarrow r$, $\text{LLINK}(r) \leftarrow l$.}
\end{aligned}\right. \tag{12}$$

<!-- [Vol. 4B | Book Page 69 | PDF Page 89] -->
<a id="page-69"></a>

$$\text{hide}(p) = \left\{\begin{aligned}
&\text{Set $q \leftarrow p + 1$, and repeat the following while $q \ne p$:} \\
&\quad \text{Set $x \leftarrow \text{TOP}(q)$, $u \leftarrow \text{ULINK}(q)$, $d \leftarrow \text{DLINK}(q)$;} \\
&\quad \text{if $x \le 0$, set $q \leftarrow u$ ($q$ was a spacer);} \\
&\quad \text{otherwise set $\text{DLINK}(u) \leftarrow d$, $\text{ULINK}(d) \leftarrow u$,} \\
&\qquad\qquad \text{$\text{LEN}(x) \leftarrow \text{LEN}(x) - 1$, $q \leftarrow q + 1$.}
\end{aligned}\right. \tag{13}$$

And — here's the point — those operations can readily be undone:
$$\text{uncover}(i) = \left\{\begin{aligned}
&\text{Set $l \leftarrow \text{LLINK}(i)$, $r \leftarrow \text{RLINK}(i)$,} \\
&\qquad \text{$\text{RLINK}(l) \leftarrow i$, $\text{LLINK}(r) \leftarrow i$.} \\
&\text{Set $p \leftarrow \text{ULINK}(i)$.} \\
&\text{While $p \ne i$, $\text{unhide}(p)$, then set $p \leftarrow \text{ULINK}(p)$ and repeat.}
\end{aligned}\right. \tag{14}$$

$$\text{unhide}(p) = \left\{\begin{aligned}
&\text{Set $q \leftarrow p - 1$, and repeat the following while $q \ne p$:} \\
&\quad \text{Set $x \leftarrow \text{TOP}(q)$, $u \leftarrow \text{ULINK}(q)$, $d \leftarrow \text{DLINK}(q)$;} \\
&\quad \text{if $x \le 0$, set $q \leftarrow d$ ($q$ was a spacer);} \\
&\quad \text{otherwise set $\text{DLINK}(u) \leftarrow q$, $\text{ULINK}(d) \leftarrow q$,} \\
&\qquad\qquad \text{$\text{LEN}(x) \leftarrow \text{LEN}(x) + 1$, $q \leftarrow q - 1$.}
\end{aligned}\right. \tag{15}$$

We're careful here to do everything backwards, using operation $(2)$ inside $(14)$ and $(15)$ to undelete in precisely the reverse order of the way that we'd previously used operation $(1)$ inside $(12)$ and $(13)$ to delete. Furthermore, we're able to do this in place, without copying, by waltzing through the data structure at the same time as we're modifying it.

**Algorithm X** (*Exact cover via dancing links*). This algorithm visits all solutions to a given exact cover problem, using the data structures just described. It also maintains a list $x_0, x_1, \dots, x_T$ of node pointers for backtracking, where $T$ is large enough to accommodate one entry for each option in a partial solution.

- **X1.** [Initialize.] Set the problem up in memory, as in Table 1. (See exercise 8.) Also set $N$ to the number of items, $Z$ to the last spacer address, and $l \leftarrow 0$.
- **X2.** [Enter level $l$.] If $\text{RLINK}(0) = 0$ (hence all items have been covered), visit the solution that is specified by $x_0 x_1 \dots x_{l-1}$ and go to X8. (See exercise 13.)
- **X3.** [Choose $i$.] At this point the items $i_1, \dots, i_t$ still need to be covered, where $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Choose one of them, and call it $i$. (The MRV heuristic of exercise 9 often works well in practice.)
- **X4.** [Cover $i$.] Cover item $i$ using $(12)$, and set $x_l \leftarrow \text{DLINK}(i)$.
- **X5.** [Try $x_l$.] If $x_l = i$, go to X7 (we've tried all options for $i$). Otherwise set $p \leftarrow x_l + 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{ULINK}(p)$; otherwise $\text{cover}(j)$ and set $p \leftarrow p + 1$. (This covers the items $\ne i$ in the option that contains $x_l$.) Set $l \leftarrow l + 1$ and return to X2.
- **X6.** [Try again.] Set $p \leftarrow x_l - 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{DLINK}(p)$; otherwise $\text{uncover}(j)$ and set $p \leftarrow p - 1$. (This uncovers the items $\ne i$ in the option that contains $x_l$, using the reverse of the order in X5.) Set $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, and return to X5.
- **X7.** [Backtrack.] Uncover item $i$ using $(14)$.
- **X8.** [Leave level $l$.] Terminate if $l = 0$. Otherwise set $l \leftarrow l - 1$ and go to X6. $\blacksquare$

<!-- [Vol. 4B | Book Page 70 | PDF Page 90] -->
<a id="page-70"></a>

The reader is strongly advised to work exercise 11 now — yes, now, really! — in order to experience the dance steps of this instructive algorithm. When the procedure terminates, all of the links will be restored to their original settings.

We're going to see lots of applications of Algorithm X, and similar algorithms, in this section. Let's begin by fulfilling a promise that was made on page 2 of Chapter 7, namely to solve the problem of *Langford pairs* efficiently by means of dancing links.

The task is to put $2n$ numbers $\{1, 1, 2, 2, \dots, n, n\}$ into $2n$ slots $s_1 s_2 \dots s_{2n}$, in such a way that exactly $i$ numbers fall between the two occurrences of $i$. It illustrates exact covering nicely, because we can regard the $n$ values of $i$ and the $2n$ slots $s_j$ as items to be covered. The allowable options for placing the $i$'s are then
$$\text{'$i\ s_j\ s_k$'}, \qquad \text{for $1 \le j < k \le 2n$,} \quad k = i + j + 1, \quad 1 \le i \le n; \tag{16}$$
for example, when $n = 3$ they're
$$\text{'$1\ s_1\ s_3$'}, \text{'$1\ s_2\ s_4$'}, \text{'$1\ s_3\ s_5$'}, \text{'$1\ s_4\ s_6$'}, \text{'$2\ s_1\ s_4$'}, \text{'$2\ s_2\ s_5$'}, \text{'$2\ s_3\ s_6$'}, \text{'$3\ s_1\ s_5$'}, \text{'$3\ s_2\ s_6$'}. \tag{17}$$
An exact covering of all items is equivalent to placing each pair and filling each slot. Algorithm X quickly determines that $(17)$ has just two solutions,
$$\text{'$3\ s_1\ s_5$'}, \text{'$2\ s_3\ s_6$'}, \text{'$1\ s_2\ s_4$'} \qquad \text{and} \qquad \text{'$3\ s_2\ s_6$'}, \text{'$2\ s_1\ s_4$'}, \text{'$1\ s_3\ s_5$'},$$
corresponding to the placements $3\,1\,2\,1\,3\,2$ and $2\,3\,1\,2\,1\,3$. Notice that those placements are mirror images of each other; exercise 15 shows how to save a factor of 2 and eliminate such symmetry, by omitting some of the options in $(16)$.

With that change, there are exactly $326{,}721{,}800$ solutions when $n = 16$, and Algorithm X needs about $1.13$ trillion memory accesses to visit them all. That's pretty good — it amounts to roughly $3460$ mems per solution, as the links whirl.

Of course, we've already looked at a backtrack procedure that's specifically tuned to the Langford problem, namely Algorithm 7.2.2L near the beginning of Section 7.2.2. With the enhancement of exercise 7.2.2–21, that one handles the case $n = 16$ somewhat faster, finishing after about $400$ billion mems. But Algorithm X can be pleased that its general-purpose machinery isn't way behind the best custom-tailored method.

**Secondary items.** Can the classical problem of $n$ queens also be formulated as an exact cover problem? Yes, of course! But the construction isn't quite so obvious. Instead of setting the problem up as we did in 7.2.2–(3), where we chose a queen placement for each row of the board, we shall now allow both rows and columns to participate equally when making the necessary choices.

There are $n^2$ options for placing queens, and we want exactly one queen in every row and exactly one in every column. Furthermore, we want *at most* one queen in every diagonal. More precisely, if $x_{ij}$ is the binary variable that signifies a queen in row $i$ and column $j$, we want
$$\sum_{i=1}^n x_{ij} = 1 \quad \text{for $1 \le j \le n$;} \qquad \sum_{j=1}^n x_{ij} = 1 \quad \text{for $1 \le i \le n$;} \tag{18}$$

<!-- [Vol. 4B | Book Page 71 | PDF Page 91] -->
<a id="page-71"></a>

$$\begin{aligned}
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i + j = s \bigr\} &\le 1 \quad \text{for $1 < s \le 2n$;} \tag{19} \\
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i - j = d \bigr\} &\le 1 \quad \text{for $-n < d < n$.} \tag{20}
\end{aligned}$$
The inequalities in $(19)$ and $(20)$ can be changed to equalities by introducing "slack variables" $u_2, \dots, u_{2n}, v_{-n+1}, \dots, v_{n-1}$, each of which is $0$ or $1$:
$$\begin{aligned}
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i + j = s \bigr\} + u_s &= 1 \quad \text{for $1 < s \le 2n$;} \tag{21} \\
\sum \bigl\{ x_{ij} \bigm| 1 \le i, j \le n,\, i - j = d \bigr\} + v_d &= 1 \quad \text{for $-n < d < n$.} \tag{22}
\end{aligned}$$
Thus we've shown that the problem of $n$ nonattacking queens is equivalent to the problem of finding $n^2 + 4n - 2$ binary variables $x_{ij}, u_s, v_d$ for which certain subsets of the variables sum to $1$, as specified in $(18)$, $(21)$, and $(22)$.

And that is essentially an exact cover problem, whose options correspond to the binary variables and whose items correspond to the subsets. The items are $r_i$, $c_j$, $a_s$, and $b_d$, representing respectively row $i$, column $j$, upward diagonal $s$, and downward diagonal $d$. The options are '$r_i\ c_j\ a_{i+j}\ b_{i-j}$' for queen placements, together with trivial options '$a_s$' and '$b_d$' to take up any slack.

For example, when $n = 4$ the $n^2$ placement options are
$$\begin{matrix}
\text{'$r_1\ c_1\ a_2\ b_0$'}; & \text{'$r_2\ c_1\ a_3\ b_1$'}; & \text{'$r_3\ c_1\ a_4\ b_2$'}; & \text{'$r_4\ c_1\ a_5\ b_3$'}; \\
\text{'$r_1\ c_2\ a_3\ b_{-1}$'}; & \text{'$r_2\ c_2\ a_4\ b_0$'}; & \text{'$r_3\ c_2\ a_5\ b_1$'}; & \text{'$r_4\ c_2\ a_6\ b_2$'}; \\
\text{'$r_1\ c_3\ a_4\ b_{-2}$'}; & \text{'$r_2\ c_3\ a_5\ b_{-1}$'}; & \text{'$r_3\ c_3\ a_6\ b_0$'}; & \text{'$r_4\ c_3\ a_7\ b_1$'}; \\
\text{'$r_1\ c_4\ a_5\ b_{-3}$'}; & \text{'$r_2\ c_4\ a_6\ b_{-2}$'}; & \text{'$r_3\ c_4\ a_7\ b_{-1}$'}; & \text{'$r_4\ c_4\ a_8\ b_0$'};
\end{matrix} \tag{23}$$
and the $4n - 2$ slack options (which contain just one item each) are
$$\text{'$a_2$'}; \text{'$a_3$'}; \text{'$a_4$'}; \text{'$a_5$'}; \text{'$a_6$'}; \text{'$a_7$'}; \text{'$a_8$'}; \text{'$b_{-3}$'}; \text{'$b_{-2}$'}; \text{'$b_{-1}$'}; \text{'$b_0$'}; \text{'$b_1$'}; \text{'$b_2$'}; \text{'$b_3$'}. \tag{24}$$
Algorithm X will solve this small problem easily, although its treatment of the slacks is somewhat awkward (see exercise 16).

A closer look shows, however, that a slight change to Algorithm X will allow us to avoid slack options entirely! Let's divide the items of an exact cover problem into two groups: *primary* items, which must be covered *exactly* once, and *secondary* items, which must be covered *at most* once. If we simply modify step X1 so that only the primary items appear in the active list, everything will work like a charm. (Think about it.) In fact, the necessary changes to step X1 already appear in the answer to exercise 8.

Secondary items turn out to be extremely useful in applications. So let's redefine the exact cover problem, taking them into account: Henceforth we shall assume that an exact cover problem involves $N$ distinct items, of which $N_1$ are primary and $N_2 = N - N_1$ are secondary. It is defined by a family of options, each of which is a subset of the items. *Every option must include at least one primary item.* The task is to find all subsets of the options that (i) contain every primary item exactly once, and (ii) contain every secondary item at most once.

(Options that are purely secondary are excluded from this new definition, because they will never be chosen by Algorithm X as we've refined it. If for some reason you don't like that rule, you can always go back to the idea of slack options. Exercise 19 discusses another interesting alternative.)

<!-- [Vol. 4B | Book Page 72 | PDF Page 92] -->
<a id="page-72"></a>

The order in which primary items appear in Algorithm X's active list can have a significant effect on the running time, because the implementation of step X3 in exercise 9 selects the *first* item of minimum length. For example, if we consider the primary items of the $n$ queens problem in the natural order $r_1, c_1, r_2, c_2, \dots, r_n, c_n$, queens tend to be placed at the top and left before we try to place them at the bottom and right. By contrast, if we use the "organ-pipe order" $r_{\lfloor n/2 \rfloor + 1}, c_{\lfloor n/2 \rfloor + 1}, r_{\lfloor n/2 \rfloor}, c_{\lfloor n/2 \rfloor}, r_{\lfloor n/2 \rfloor + 2}, c_{\lfloor n/2 \rfloor + 2}, r_{\lfloor n/2 \rfloor - 1}, c_{\lfloor n/2 \rfloor - 1}, \dots, (r_1 \text{ or } r_n), (c_1 \text{ or } c_n)$, the queens are placed first in the center, where they prune the remaining possibilities more effectively. For example, the time needed to find all $14772512$ ways to place 16 queens is $76\text{ G}\mu$ (gigamems) with the natural order, but only $40\text{ G}\mu$ with the organ-pipe order.

These running times can be compared with $9\text{ G}\mu$, which we obtained using efficient bitwise operations with Algorithm 7.2.2W. Although that algorithm was specially tuned, the general-purpose dancing links technique runs only five times slower. Furthermore, the setup we've used here allows us to solve other problems that wouldn't be anywhere near as easy with ordinary backtrack. For example, we can limit the solutions to those that contain queens on each of the $2 + 4l$ longest diagonals, simply by regarding $a_s$ and $b_d$ as primary items instead of secondary, for $|n + 1 - s| \le l$ and $|d| \le l$. (There are $18048$ such solutions when $n = 16$ and $l = 4$, found with organ-pipe order in $2.7\text{ G}\mu$.)

We can also use secondary items to remove symmetry, so that most of the solutions are found only once instead of eight times (see exercises 22 and 23). The central idea is to use a *pairwise ordering* trick that works also in many other situations. Consider the following family of $2m$ options:
$$\alpha_j = \text{'$a\ x_0\ \dots\ x_{j-1}$'} \quad \text{and} \quad \beta_j = \text{'$b\ x_j$'} \qquad \text{for $0 \le j < m$,} \tag{25}$$
where $a$ and $b$ are primary while $x_0, x_1, \dots, x_{m-1}$ are secondary. For example, when $m = 4$ the options are
$$\begin{aligned}
\alpha_0 &= \text{'$a$'}; &\qquad \beta_0 &= \text{'$b\ x_0$'}; \\
\alpha_1 &= \text{'$a\ x_0$'}; &\qquad \beta_1 &= \text{'$b\ x_1$'}; \\
\alpha_2 &= \text{'$a\ x_0\ x_1$'}; &\qquad \beta_2 &= \text{'$b\ x_2$'}; \\
\alpha_3 &= \text{'$a\ x_0\ x_1\ x_2$'}; &\qquad \beta_3 &= \text{'$b\ x_3$'}.
\end{aligned}$$
It's not hard to see that there are exactly $\binom{m+1}{2}$ ways to cover both $a$ and $b$, namely to choose $\alpha_j$ and $\beta_k$ with $0 \le j \le k < m$. For if we choose $\alpha_j$, the secondary items $x_0$ through $x_{j-1}$ knock out the options $\beta_0, \dots, \beta_{j-1}$.

This construction involves a total of $\binom{m+1}{2}$ entries in the $\alpha$ options and $2m$ entries in the $\beta$ options. But exercise 20 shows that it's possible to achieve pairwise ordering with only $O(m \log m)$ entries in both $\alpha$'s and $\beta$'s. For example, when $m = 4$ it produces the following elegant pattern:
$$\begin{aligned}
\alpha_0 &= \text{'$a$'}; &\qquad \beta_0 &= \text{'$b\ y_1\ y_2$'}; \\
\alpha_1 &= \text{'$a\ y_1$'}; &\qquad \beta_1 &= \text{'$b\ y_2$'}; \\
\alpha_2 &= \text{'$a\ y_2$'}; &\qquad \beta_2 &= \text{'$b\ y_3$'}; \\
\alpha_3 &= \text{'$a\ y_3\ y_2$'}; &\qquad \beta_3 &= \text{'$b$'}.
\end{aligned} \tag{26}$$

<!-- [Vol. 4B | Book Page 73 | PDF Page 93] -->
<a id="page-73"></a>

**Progress reports.** Many of the applications of Algorithm X take a long time, especially when we're using it to solve a tough problem that is breaking new ground. So we don't want to just start it up and wait with our fingers crossed, hoping that it will finish soon. We really want to watch it in action and see how it's doing. How many more hours will it probably run? Is it almost half done?

A simple amendment to step X2 will alleviate such worries. At the beginning of that step, as we enter a new node of the search tree, we can test whether the accumulated running time $T$ has passed a certain threshold $\Theta$, which is initially set to $\Delta$. If $T \ge \Theta$, we print a progress report and set $\Theta \leftarrow \Theta + \Delta$. (Thus if $\Delta = \infty$, we get no reports; if $\Delta = 0$, we see a report at each node.)

The author's experimental program measures time in mems, so that he can obtain machine-independent results; and he usually takes $\Delta = 10\text{ G}\mu$. His program has two main ways to show progress, namely a long form and a short form. The long form gives full details about the current state of the search, based on exercise 12. For example, here's the first progress report that it displays when finding all solutions to the 16 queens problem as described above:
```text
Current state (level 15):
 r8 c3 ab ba (4 of 16)
 c8 a8 bn r0 (1 of 13)
 r7 cb ai bj (7 of 10)
 r6 c4 aa bd (2 of 7)
  . . .
 3480159 solutions, 1000000071 mems, and max level 16 so far.
```
(The computer's internal encoding for items is different from the conventions we have used; for example, '`r8 c3 ab ba`' stands for what we called '$r_9\ c_4\ a_{13}\ b_5$'. The first choice at level 0 was to cover item `r8`, meaning to put a queen into row 9. The fourth of 16 options for that item has placed it in column 4. Then at level 1 we tried the first of 13 ways to cover item `c8`, meaning to put a queen into column 9. And so on. At each level, the leftmost item shown for the option being tried is the one that was chosen in step X3 for branching.)

That's the long form. The short form, which is the default, produces just one line for each state report:
```text
1000000071mu: 3480159 sols, 4g 1d 7a 27 36 24 23 13 12 12 22 12 ... .19048
2000000111mu: 6604373 sols, 7g cd 6a 88 36 35 44 44 24 11 12 22 .43074
3000000052mu: 9487419 sols, bg cd 9a 68 37 35 24 13 12 12 .68205
4000000586mu: 12890124 sols, fg 6d aa 68 46 35 23 33 23 .90370
Altogether 14772512 solutions, 62296+45565990457 mems, 193032021 nodes.
```
Two-character codes are used to indicate the current position in the tree; for example, '`4g`' means branch 4 of 16, then '`1d`' means branch 1 of 13, etc. By watching these steadily increasing codes — it's fun! — we can monitor the action.

Each line in the short form ends with an estimate of how much of the tree has been examined, assuming that the search tree structure is fairly consistent. For instance, '`.19048`' means that we're roughly 19% done. If we're currently working at level $l$ on choice $c_l$ of $t_l$, this number is computed by the formula
$$\frac{c_0 - 1}{t_0} + \frac{c_1 - 1}{t_0 t_1} + \dots + \frac{c_l - 1}{t_0 t_1 \dots t_l} + \frac{1}{2 t_0 t_1 \dots t_l}. \tag{27}$$

<!-- [Vol. 4B | Book Page 74 | PDF Page 94] -->
<a id="page-74"></a>

**Sudoku.** A "sudoku square" is a $9 \times 9$ array that has been divided into $3 \times 3$ boxes and filled with the digits $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ in such a way that
- every row contains each of the digits $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ exactly once;
- every column contains each of the digits $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ exactly once;
- every box contains each of the digits $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ exactly once.

(Since there are nine cells in each row, each column, and each box, the words 'exactly once' can be replaced by 'at least once' or 'at most once', anywhere in this definition.) Here, for example, are three highly symmetrical sudoku squares:

![Equation (28): Three symmetrical sudoku squares](../../assets/vol4b/fig_07_2_2_1_eq28.png)

$$\tag{28}$$

When the square has been only partially specified, the task of completing it — by filling in the blank cells — often turns out to be a fascinating challenge. Howard Garns used this idea as the basis for a series of puzzles that he called Number Place, first published in *Dell Pencil Puzzles & Word Games* #16 (May 1979), 6. The concept soon spread to Japan, where Nikoli Inc. gave it the name Su Doku (数独, "Unmarried Numbers") in 1984; and eventually it went viral. By the beginning of 2005, major newspapers had begun to feature daily sudoku puzzles. Today, sudoku ranks among the most popular recreations of all time.

Every sudoku puzzle corresponds to an exact cover problem that has a particularly nice form. Consider, for example, the following three instances:

![Equation (29): Three sudoku puzzle instances](../../assets/vol4b/fig_07_2_2_1_eq29.png)

$$\tag{29}$$

(The clues in $(29\text{a})$ match the first 32 digits of $\pi$; but the clues in $(29\text{b})$ and $(29\text{c})$ disagree with $\pi$ after awhile.) For convenience, let's number the rows, columns, and boxes from 0 to 8. Then every sudoku square $S = (s_{ij})$ corresponds naturally to the solution of a master exact cover problem whose $9 \cdot 9 \cdot 9 = 729$ options are
$$\text{'$p_{ij}\ r_{ik}\ c_{jk}\ b_{xk}$'} \quad \text{for $0 \le i, j < 9$, $1 \le k \le 9$, and $x = 3\lfloor i/3 \rfloor + \lfloor j/3 \rfloor$,} \tag{30}$$
and whose $4 \cdot 9 \cdot 9 = 324$ items are $p_{ij}$, $r_{ik}$, $c_{jk}$, $b_{xk}$. The reason is that option $(30)$ is chosen with parameters $(i, j, k)$ if and only if $s_{ij} = k$. Item $p_{ij}$ must be covered by exactly one of the nine options that fill cell $(i, j)$; item $r_{ik}$ must be covered by exactly one of the nine options that put $k$ in row $i$; $\dots$; item $b_{xk}$ must be covered by exactly one of the nine options that put $k$ in box $x$. Got it?

<!-- [Vol. 4B | Book Page 75 | PDF Page 95] -->
<a id="page-75"></a>

> *My own motive for writing on the subject is partly to justify*
> *the appalling number of hours I have squandered solving Sudoku.*
> — BRIAN HAYES, in *American Scientist* (2006)

To find all sudoku squares that contain a given *partial* specification, we simply remove all of the items $p_{ij}$, $r_{ik}$, $c_{jk}$, $b_{xk}$ that are already covered, as well as all of the options that involve any of those items. For example, $(29\text{a})$ leads to an exact cover problem with $4 \cdot (81 - 32) = 196$ items $p_{00}, p_{01}, p_{03}, \dots, r_{02}, r_{04}, r_{05}, \dots, c_{01}, c_{06}, c_{07}, \dots, b_{07}, b_{08}, b_{09}, \dots$; it has $146$ options, beginning with '$p_{00}\ r_{07}\ c_{07}\ b_{07}$' and ending with '$p_{88}\ r_{86}\ c_{86}\ b_{86}$'. These options can be visualized by making a chart that shows every value that hasn't been ruled out:

![Equation (31): Candidate chart for sudoku puzzle (29a)](../../assets/vol4b/fig_07_2_2_1_eq31.png)

$$\tag{31}$$

The active list for item $p_{00}$, say, has options for values $\{7, 8, 9\}$; the active list for item $r_{02}$ has options for columns $\{5, 6, 7\}$; the active list for item $c_{01}$ has options for rows $\{4, 5, 6, 7\}$; and so on. (Indeed, sudoku experts tend to have charts like this in mind, implicitly or explicitly, as they work.)

Aha! Look at the lonely '${\scriptstyle 5}$' in the middle! There's only one option for $p_{44}$; so we can promote that '${\scriptstyle 5}$' to '$5$'. Hence we can also erase the other '${\scriptstyle 5}$'s that appear in row 4, column 4, or box 4. This operation is called "forcing a naked single."

And there's *another* naked single in cell $(8, 4)$. Promoting this one from '${\scriptstyle 4}$' to '$4$' produces others in cells $(7, 4)$ and $(8, 2)$. Indeed, if the items $p_{ij}$ have been placed first in step X1, Algorithm X will follow a merry path of forced moves that lead immediately to a complete solution of $(29\text{a})$, *entirely* via naked singles.

Of course sudoku puzzles aren't always this easy. For example, $(29\text{b})$ has only 17 clues, not 32; that makes naked singles less likely. (Puzzle $(29\text{b})$ comes from Gordon Royle's online collection of approximately 50,000 17-clue sudokus — all of which are essentially different, and all of which have a unique completion despite the paucity of clues. Royle's collection appears to be nearly complete: Whenever a sudoku fanatic encounters a 17-clue puzzle nowadays, that puzzle almost invariably turns out to be equivalent to one in Royle's list.)

A massive computer calculation, supervised by Gary McGuire and completed in 2012, has shown that *every uniquely solvable sudoku puzzle must*

<!-- [Vol. 4B | Book Page 76 | PDF Page 96] -->
<a id="page-76"></a>

*contain at least 17 clues*. We will see in Section 7.2.3 that exactly $5{,}472{,}730{,}538$ nonisomorphic sudoku squares exist. McGuire's program examined each of them, and showed that comparatively few 16-clue subsets could possibly characterize it. About $16{,}000$ subsets typically survived this initial screening; but they too were shown to fail. All this was determined in roughly $3.6$ seconds per sudoku square, thanks to nontrivial and highly optimized bitwise algorithms. [See G. McGuire, B. Tugemann, and G. Civario, *Experimental Mathematics* **23** (2014), 190–217.]

The 17 clues of puzzle $(29\text{b})$ produce the following chart analogous to $(31)$:

![Equation (32): Candidate chart for 17-clue sudoku puzzle (29b)](../../assets/vol4b/fig_07_2_2_1_eq32.png)

$$\tag{32}$$

This one has 307 options remaining — more than twice as many as before. Also, as we might have guessed, it has no naked singles. But it still reveals forced moves, if we look more closely! For example, column 3 contains only one instance of '${\scriptstyle 3}$'; we can promote it to '$3$', and kill all of the other '${\scriptstyle 3}$'s in row 2 and box 1. This operation is called "forcing a hidden single."

Similarly, box 2 in $(32)$ contains only one instance of '${\scriptstyle 4}$'; and two other hidden singles are also present (see exercise 47). These forced moves cause other hidden singles to appear, and naked singles also arise soon. But after 16 forced promotions have been made, the low-hanging fruit is all gone:

![Equation (33): Candidate chart for (29b) after 16 forced promotions](../../assets/vol4b/fig_07_2_2_1_eq33.png)

$$\tag{33}$$


<!-- [Vol. 4B | Book Page 77 | PDF Page 97] -->
<a id="page-77"></a>

Algorithm X readily deduces $(33)$ from $(32)$, because it sees naked singles and hidden singles whenever an item $p_{ij}$ or $r_{ik}$ or $c_{jk}$ or $b_{xk}$ has only one remaining option, and because its data structures change easily as the links dance. But when state $(33)$ is reached, the algorithm resorts to two-way branching, in this case looking first at case '${\scriptstyle 7}$' of $p_{16}$, then backtracking later to consider case '${\scriptstyle 8}$'.

A human sudoku expert would actually glance at $(33)$ and notice that there's a more intelligent way to proceed, because $(33)$ contains a "naked pair": Cells $(4, 3)$ and $(4, 8)$ both contain the same two choices; hence we're allowed to delete '${\scriptstyle 1}$' and '${\scriptstyle 7}$' wherever they appear elsewhere in row 4; and this will produce a naked '${\scriptstyle 4}$' in column 1. Exercise 49 explores such higher-order deductions in detail.

Fancy logic that involves pairs and triples might well be preferable for earthlings, but simple backtracking works just fine for machines. In fact, Algorithm X finds the solution to $(29\text{b})$ after exploring a search tree with just 89 nodes, the first 16 of which led it directly to $(33)$. (It spends about 250 kilomems initializing the data structures in step X1, then 50 more kilomems to complete the task. Much more time would have been needed if it had tried to look for complicated patterns in step X3.) Here's the solution that it discovers:
```text
c33 b13 p23 r23 (1 of 1)
r13 c13 b03 p11 (1 of 1)
 .   .   .
c42 b72 p84 r82 (1 of 1)
p16 r18 c68 b28 (2 of 2)
b27 p18 r17 c87 (1 of 1)
 .   .   .
p85 r81 c51 b71 (1 of 1)
```
After it selects the correct value for column 6 of row 1, the rest is forced.

The dancing links method actually cruises to victory with amazing speed, on almost every known sudoku puzzle. Among several dozen typical specimens — seen by the author since 2005 in newspapers, magazines, books, and webpages worldwide, and subsequently presented to Algorithm X — roughly 70% were found to be solvable entirely by forced moves, based on naked or hidden singles, even though many of those puzzles had been rated 'diabolical' or 'fiendish' or 'torturous'! Only 10% of them led to a search tree exceeding 100 nodes, and none of the trees had more than 282 nodes. (See, however, exercise 52.)

It's interesting to consider what happens when the algorithm is weakened, so that its forced moves come only from naked singles, which are the easiest deductions for people to make. Suppose we classify the items $r_{ik}$, $c_{jk}$, and $b_{xk}$ as *secondary*, leaving only $p_{ij}$ as primary. (In other words, the specification will require *at most* one occurrence of each value $k$, in every row, every column, and every box, but it won't explicitly insist that every $k$ should be covered.) The search tree for puzzle $(29\text{b})$ then grows to a whopping $41{,}877$ nodes.

Finally, what about puzzle $(29\text{c})$? That one has only 16 clues, so we know that it cannot have a unique solution. But those 16 clues specify only seven of the nine digits; they give us no way to distinguish 7 from 8. Algorithm X deduces, with a 129-node search tree, that only two solutions exist. (Of course those two are essentially the same; they're obtainable from each other by swapping $7 \leftrightarrow 8$.)

<!-- [Vol. 4B | Book Page 78 | PDF Page 98] -->
<a id="page-78"></a>

Puzzlists have invented many intriguing variations on the traditional sudoku challenge, several of which are discussed in the exercises below. Among the best are "jigsaw sudoku puzzles" (also known as "geometric sudoku," "polyomino sudoku," "squiggly sudoku," etc.), where the boxes have different shapes instead of simply being $3 \times 3$ subsquares. Consider, for example,

![Equation (34): Three jigsaw sudoku puzzles](../../assets/vol4b/fig_07_2_2_1_eq34.png)

$$\tag{34}$$

In puzzle $(34\text{a})$, which the author designed in 2017 with the help of Bob Harris, one can see for instance that there are only two places to put a '4' in the top row, because of the '4' in the next row. This puzzle is an exact cover problem just like $(30)$, except that $x$ is now a more complicated function of $i$ and $j$. Similarly, Harris's classic puzzle $(34\text{b})$ [*Mathematical Wizardry for a Gardner* (2009), 55–57] asks us to put the letters $\{\text{G}, \text{R}, \text{A}, \text{N}, \text{D}, \text{T}, \text{I}, \text{M}, \text{E}\}$ into each row, column, and irregularly shaped box. Again we use $(30)$, but with the values of $k$ running through letters instead of digits. [*Hint:* Cell $(0, 2)$ must contain 'A', because column 2 needs an 'A' somewhere.] Puzzle $(34\text{c})$, The United States Jigsaw Sudoku, is a masterpiece designed and posted online by Thomas Snyder in 2006. It brilliantly uses boxes in the shapes of West Virginia, Kentucky, Wyoming, Alabama, Florida, Nevada, Tennessee, New York (including Long Island), and Virginia — and its clues are postal codes! (See exercise 59.)

Jigsaw sudoku was invented by J. Mark Thompson, who began to publish such puzzles in 1996 [*GAMES World of Puzzles*, #14 (July 1996), 51, 67] under the name Latin Squares. At that time he had not yet heard about sudoku; one of the advantages of his puzzles over normal sudoku was the fact that they can be of any size, not necessarily $9 \times 9$. Thompson's first examples were $6 \times 6$.

The *solutions* to puzzles of this kind actually have an interesting prehistory: Walter Behrens, a pioneer in the applications of mathematics to agriculture, wrote an influential paper in 1956 that proposed using such patterns in empirical studies of crops that have been treated with various fertilizers [*Zeitschrift für landwirtschaftliches Versuchs- und Untersuchungswesen* **2** (1956), 176–193]. He presented dozens of designs, ranging from $4 \times 4$ to $10 \times 10$, including

![Equation (35): Behrens's "gerechte" latin square designs](../../assets/vol4b/fig_07_2_2_1_eq35.png)

$$\tag{35}$$

<!-- [Vol. 4B | Book Page 79 | PDF Page 99] -->
<a id="page-79"></a>

Notice that Behrens's $(35\text{b})$ is actually $9 \times 7$, so its rows don't exhibit all 9 possibilities. He required only that no treatment number be repeated in any row or column. Notice also that his $(35\text{c})$ is actually a normal sudoku arrangement; this is the earliest known publication of what is now called a sudoku solution. Following a suggestion of F. Ragaller, Behrens called these designs "gerechte" ("equitable") latin squares or latin rectangles, because they assign neighborhood groupings to tracts of land that have been subjected to all $n$ treatments.

All of his designs were partitions of rectangles into connected regions, each with $n$ square cells. We'll see next that *that* idea actually turns out to have its own distinguished history of fascinating combinatorial patterns and recreations.

**Polyominoes.** A rookwise-connected region of $n$ square cells is often called an *$n$-omino*, following a suggestion by S. W. Golomb [*AMM* **61** (1954), 675–682]. When $n = 1, 2, 3, \dots,$ Golomb's definition gives us monominoes, dominoes, trominoes, tetrominoes, pentominoes, hexominoes, and so on. In general, when $n$ is unspecified, Golomb called such regions *polyominoes*.

We've already encountered small polyominoes, together with their relation to exact covering, in 7.1.4–(130). It's clear that a domino has only one possible shape. But there are two distinct species of trominoes, one of which is "straight" ($1 \times 3$) and the other is "bent," occupying three cells of a $2 \times 2$ square. Similarly, the tetrominoes can be classified into five distinct types. (Can you draw all five, before looking at exercise 274? Tetris® players will have no trouble doing this.)

The most piquant polyominoes, however, are almost certainly the *pentominoes*, of which there are twelve. These twelve shapes have become the personal friends of millions of people, because they can be put together in so many elegant ways. Sets of pentominoes, made from finely crafted hardwoods or from brilliantly colored plastic, are readily available at reasonable cost. Every home really ought to have at least one such set — even though "virtual" pentominoes can easily be manipulated in computer apps — because there's no substitute for the strangely fascinating tactile experience of arranging these delightful physical objects by hand. Furthermore, we'll see that pentominoes have much to teach us about combinatorial computing.

> *If mounted on cardboard, [these pieces]*
> *will form a source of perpetual amusement in the home.*
> — HENRY E. DUDENEY, *The Canterbury Puzzles* (1907)
>
> *Which English nouns ending in -o pluralize with -s and which with -es?*
> *If the word is still felt as somewhat alien, it takes -s,*
> *while if it has been fully naturalized into English, it takes -es.*
> *Thus, echoes, potatoes, tomatoes, dingoes, embargoes, etc.,*
> *whereas Italian musical terms are altos, bassos, cantos, pianos, solos, etc.,*
> *and there are Spanish words like tangos, armadillos, etc.*
> *I once held a trademark on 'Pentomino(-es)', but I now prefer*
> *to let these words be my contribution to the language as public domain.*
> — SOLOMON W. GOLOMB, letter to Donald Knuth (16 February 1994)

<!-- [Vol. 4B | Book Page 80 | PDF Page 100] -->
<a id="page-80"></a>

One of the first things we might try to do with twelve pieces of 5 cells each is to pack them into a rectangular box, either $6 \times 10$ or $5 \times 12$ or $4 \times 15$ or $3 \times 20$. The first three tasks are fairly easy; but a $3 \times 20$ box presents more of a challenge. Golomb posed this question in his article of 1954, without providing any answer. At that time he was unaware that Frans Hanssson had already given a solution many years earlier, in an obscure publication called *The Problemist: Fairy Chess Supplement* **2**, 12 and 13 (June and August, 1935), problem 1844:

![Equation (36): Frans Hansson's 3x20 pentomino packing](../../assets/vol4b/fig_07_2_2_1_eq36.png)

$$\tag{36}$$

Hansson had in fact observed that the bracketed pieces "may also be rotated through two right angles, to give the only other possible solution."

This problem, and many others of a similar kind, can be formulated nicely in terms of exact covering. But before we do this, we need *names* for the individual pentomino shapes. Everybody agrees that seven of the pentominoes should be named after seven consecutive letters of the alphabet:

![Pentominoes T, U, V, W, X, Y, Z](../../assets/vol4b/fig_07_2_2_1_p80a.png)

But two different systems of nomenclature have been proposed for the other five:

![Golomb's F, I, L, P, N versus Conway's O, P, Q, R, S](../../assets/vol4b/fig_07_2_2_1_p80b.png)

where Golomb liked to think of the word 'Filipino' while Conway preferred to map the twelve pentominoes onto twelve consecutive letters from O to Z. Conway's scheme tends to work better in computer programs, so we'll use it here.

The task of $3 \times 20$ pentomino packing is to arrange pentominoes in such a way that every piece name $\{\text{O}, \text{P}, \dots, \text{Z}\}$ is covered exactly once, and so is every cell $ij$ for $0 \le i < 3$ and $0 \le j < 20$. Thus there are $12 + 3 \cdot 20 = 72$ items; and there's an option for each way to place an individual pentomino, namely
$$\begin{gathered}
\text{'`O 00 01 02 03 04`'} \\
\dots \\
\text{'`O 2f 2g 2h 2i 2j`'} \\
\text{'`P 00 01 02 10 11`'} \\
\dots \\
\text{'`Z 0j 1h 1i 1j 2h`'}
\end{gathered} \tag{37}$$
if we extend hexadecimal notation so that the "digits" $(\text{`a`}, \text{`b`}, \dots, \text{`j`})$ represent $(10, 11, \dots, 19)$. In this list, pieces $(\text{`O`}, \text{`P`}, \dots, \text{`Z`})$ contribute respectively $(48, 220,$

<!-- [Vol. 4B | Book Page 81 | PDF Page 101] -->
<a id="page-81"></a>

$136, 144, 136, 72, 110, 72, 72, 18, 136, 72)$ options, making $1236$ altogether. Exercise 266 explains how to generate all of the options for problems like this.

When Algorithm X is applied to $(37)$, it finds eight solutions, because each of Hansson's arrangements is obtained with horizontal and/or vertical reflection. We can remove that symmetry by insisting that the V pentomino must appear in its '$\Gamma$-like' orientation, as it does in $(36)$, namely by removing all but 18 of its 72 options. (Do you see why? Think about it.) Without that simplification, a $32{,}644$-node search tree finds 8 solutions in $146$ megamems; with it, a $21{,}805$-node search tree finds 2 solutions in $103$ megamems.

A closer look shows that we can actually do much better. For example, one of the $\Gamma$-like options for V is '`V 09 0a 0b 19 29`', representing

![Equation (38): Unusable placement of V pentomino in 3x20 box](../../assets/vol4b/fig_07_2_2_1_eq38.png)

$$\tag{38}$$

but this placement could never be used, because it asks us to pack pentominoes into the 27 cells at V's left. Many of the options for other pieces are similarly unusable, because (like $(38)$) they isolate a region whose area isn't a multiple of 5.

In fact, if we remove all such options, only 728 of the original 1236 potential placements remain; they include respectively $(48, 156, 132, 28, 128, 16, 44, 16, 12, 4, 128, 16)$ placements of $(\text{`O`}, \text{`P`}, \dots, \text{`Z`})$. That gives us 716 options, when we remove also the 12 surviving placements for V that make it non-'$\Gamma$'. When Algorithm X is applied to this reduced set, the search tree for finding all solutions goes down to $1243$ nodes, and the running time is only $4.5$ megamems.

(There's also a slightly better way to remove the symmetry: Instead of insisting that piece V looks like '$\Gamma$' we can insist that piece X lies in the left half, and that piece Z hasn't been "flipped over." This implies that there are $(16, 2, 8)$ potential placements for $(\text{`V`}, \text{`X`}, \text{`Z`})$, instead of $(4, 4, 16)$. The resulting search tree has just $1128$ nodes, and the running time is $4.0\text{ M}\mu$.)

Notice that we could have begun with a weaker formulation of this problem: We could merely have asked for pentomino arrangements that use each piece *at most* once, while covering each cell $ij$ exactly once. That would be essentially the same as saying that the piece names $\{\text{O}, \text{P}, \dots, \text{Z}\}$ are *secondary* items instead of primary. Then the original set of 1236 options in $(37)$ would have led to a search tree with $61{,}851$ nodes, and a runtime of $291\text{ M}\mu$. Dually, we could have kept the piece names primary but made the cell names secondary; that would have yielded a $1{,}086{,}521{,}921$-node tree, with a runtime of $2.94\text{ T}\mu$! These statistics are curiously *reversed*, however, with respect to the reduced set of 716 options obtained by discarding cases like $(38)$: Then piece names secondary yields $19306$ nodes ($68\text{ M}\mu$); cell names secondary yields $11656$ nodes ($37\text{ M}\mu$).

In the early days of computing, pentomino problems served as useful benchmarks for combinatorial calculations. Programmers didn't have the luxury of large random-access memory until much later; therefore techniques such as dancing links, in which more than a thousand options are explicitly listed and manipulated, were unthinkable at the time. Instead, the options for each piece were implicitly generated on-the-fly as needed, and there was no incentive to use

<!-- [Vol. 4B | Book Page 82 | PDF Page 102] -->
<a id="page-82"></a>

fancy heuristics while backtracking. Each branch of the search was essentially based on the available ways to cover the first cell $ij$ that hadn't yet been occupied.

We can simulate the behavior of those historic methods by running Algorithm X without the MRV heuristic and simply setting $i \leftarrow \text{RLINK}(0)$ in step X3. An interesting phenomenon now arises: If the cells $ij$ are considered in their natural order — first `00`, then `01`, $\dots$, then `0j`, then `10`, $\dots$, finally `2j` — the search tree has $1.5$ billion nodes. (There are 29 ways to cover `00`; if we choose '`00 01 02 03 04 O`' there are 49 ways to cover `05`; and so on.) But if we consider the $20 \times 3$ problem instead of $3 \times 20$, so that the cells $ij$ for $0 \le i < 20$ and $0 \le j < 3$ are processed in order `00`, `01`, `02`, `10`, $\dots$, `2j`, the search tree has just $71191$ nodes, and all eight solutions are found very quickly. (This speedup is mostly due to having a better "focus," which we'll discuss later.) Again we see that a small change in problem setup can have enormous ramifications.

The best of these early programs were highly tuned, written in assembly language with ingenious uses of macro instructions. Memwise, they were therefore superior to Algorithm X on smallish problems. [See J. G. Fletcher, *CACM* **8**, 10 (October 1965), cover and 621–623; N. G. de Bruijn, *FGbook* pages 465–466.] But the MRV heuristic eventually wins, as problems get larger.

Exercises 268–323 discuss some of the many intriguing and instructive problems that arise when we explore the patterns that can be made with pentominoes and similar families of planar shapes. Several of these problems are indeed large — beyond the capabilities of today's machines.

**Polycubes.** And if you think two-dimensional shapes are fun, you'll probably enjoy three dimensions even more! A *polycube* is a solid object formed by taking one or more $1 \times 1 \times 1$ cubes and joining them face-to-face. We call them monocubes, dicubes, tricubes, tetracubes, pentacubes, etc.; but we *don't* call them "$n$-cubes" when they're made from $n$ unit cubies, because mathematicians have reserved that term for $n$-dimensional objects.

A new situation arises when $n = 4$. In two dimensions we found it natural to regard the tetromino '$\ulcorner\!\!\!\square\!\!\!\square$' as identical to its mirror image '$\square\!\!\!\square\!\!\!\urcorner$', because we could simply flip it over. But the tetracube (piece 5 in $(39)$) is noticeably different from its mirror reflection (piece 6 in $(39)$), because we can't change one into the other without going into the fourth dimension. Polycubes that differ from their mirror images are called *chiral*, a word coined by Lord Kelvin in 1893 when he studied chiral molecules.

The simplest polycubes are *cuboids* — also called "rectangular parallelepipeds" by people who like long names — which are like bricks of size $l \times m \times n$. But things get particularly interesting when we consider noncuboidal shapes. Piet Hein noticed in 1933 that the seven smallest shapes of that kind, namely

![Equation (39): The seven Soma pieces](../../assets/vol4b/fig_07_2_2_1_eq39.png)

$$\tag{39}$$

can be put together to form a $3 \times 3 \times 3$ cube, and he liked the pieces so much that he called them *Soma*. Notice that the first four pieces are essentially planar, while the other three are inherently three-dimensional. The twists are chiral.


<!-- [Vol. 4B | Book Page 83 | PDF Page 103] -->
<a id="page-83"></a>

Martin Gardner wrote about the joys of Soma in *Scientific American* **199**, 3 (September 1958), 182–188, and it soon became wildly popular: More than two million SOMA® cubes were sold in America alone, after Parker Brothers began to market a well-made set together with an instruction booklet written by Hein.

> *A minimum number of blocks of simple form are employed. . . .*
> *Experiments and calculations have shown that from the set of seven blocks*
> *it is possible to construct approximately the same number of geometrical*
> *figures as could be constructed from twenty-seven separate cubes.*
> — PIET HEIN, *United Kingdom Patent Specification 420,349* (1934)

The task of packing these seven pieces into a cube is easy to formulate as an exact cover problem, just as we did when packing pentominoes. But this time we have 24 3D-rotations of the pieces to consider, instead of 8 2D-rotations and/or 3D-reflections; so exercise 324 is used instead of exercise 266 to generate the options of the problem. It turns out that there are 688 options, involving 34 items that we can call `1`, `2`, $\dots$, `7`, `000`, `001`, $\dots$, `222`. For example, the first option
$$\text{'`1 000 001 010`'} \tag{40}$$
characterizes one of the 144 potential ways to place the "bent" piece 1.

Algorithm X needs just 407 megamems to find all $11{,}520$ solutions to this problem. Furthermore, we can save most of that time by taking advantage of symmetry: Every solution can be rotated into a unique "canonical" solution in which the "ell" piece 2 has not been rotated; hence we can restrict that piece to only six placements, namely $(\text{`000`}, \text{`010`}, \text{`020`}, \text{`100`})$, $(\text{`001`}, \text{`011`}, \text{`021`}, \text{`101`})$, $\dots$, $(\text{`102`}, \text{`112`}, \text{`122`}, \text{`202`})$ — all shifts of each other. This restriction removes $138 = \frac{23}{24} \cdot 144$ options, and the algorithm now finds the 480 canonical solutions in just 20 megamems. (These canonical solutions form 240 mirror-image pairs.)

**Factoring an exact cover problem.** In fact, we can simplify the Soma cube problem much further, so that all of its solutions can actually be found by hand in a reasonable time, by *factoring* the problem in a clever way.

Let's observe first that any solution to an exact cover problem automatically solves infinitely many *other* problems. Going back to our original formulation in terms of an $m \times n$ matrix $A = (a_{ij})$, the task is to find all sets of rows whose sum is $1$ in every column, namely to find all binary vectors $x_1 \dots x_m$ such that $\sum_{i=1}^m x_i a_{ij} = 1$ for $1 \le j \le n$. Therefore if we set $b_i = \alpha_1 a_{i1} + \dots + \alpha_n a_{in}$ for $1 \le i \le m$, where $(\alpha_1, \dots, \alpha_n)$ is any $n$-tuple of coefficients, the vectors $x_1 \dots x_m$ will also satisfy $\sum_{i=1}^m x_i b_i = \alpha_1 + \dots + \alpha_n$. By choosing the $\alpha$'s intelligently we may be able to learn a lot about the possibilities for $x_1 \dots x_m$.

For example, consider again the $6 \times 7$ matrix $A$ in $(5)$, and let $\alpha_1 = \dots = \alpha_7 = 1$. The sum of the entries in each row of $A$ is either $2$ or $3$; thus we're supposed to cover $7$ things, by burying either $2$ or $3$ at a time. Without knowing anything more about the detailed structure of $A$, we can conclude immediately that there's only one way to obtain a total of $7$, namely by selecting $2 + 2 + 3$! Furthermore, only rows 1 and 5 have $2$ as their sum; we *must* choose them.

<!-- [Vol. 4B | Book Page 84 | PDF Page 104] -->
<a id="page-84"></a>

Now here's a more interesting challenge: "Cover the 64 cells of a chessboard with 21 straight trominoes and one monomino." This problem corresponds to a big matrix that has $96 + 64$ rows and $1 + 64$ columns,
$$\begin{matrix}
\text{\footnotesize\texttt{M}} & \text{\footnotesize\texttt{00}} & \text{\footnotesize\texttt{01}} & \text{\footnotesize\texttt{02}} & \text{\footnotesize\texttt{03}} & \text{\footnotesize\texttt{04}} & \text{\footnotesize\texttt{05}} & \text{\footnotesize\texttt{06}} & \text{\footnotesize\texttt{07}} & \text{\footnotesize\texttt{10}} & \text{\footnotesize\texttt{11}} & \text{\footnotesize\texttt{12}} & \text{\footnotesize\texttt{13}} & \text{\footnotesize\texttt{14}} & \text{\footnotesize\texttt{15}} & \text{\footnotesize\texttt{16}} & \text{\footnotesize\texttt{17}} & \text{\footnotesize\texttt{20}} & \text{\footnotesize\texttt{21}} & \text{\footnotesize\texttt{22}} & \text{\footnotesize\texttt{23}} & \text{\footnotesize\texttt{24}} & & \text{\footnotesize\texttt{74}} & \text{\footnotesize\texttt{75}} & \text{\footnotesize\texttt{76}} & \text{\footnotesize\texttt{77}}
\end{matrix} \\
\left(\begin{matrix}
0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \dots & \cdot & \cdot & \cdot & \cdot \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 1 & 1 & 1 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
1 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \dots & \cdot & \cdot & \cdot & \cdot \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 1
\end{matrix}\right), \tag{41}$$
where the first 96 rows specify all possible ways to place a tromino and the other 64 rows specify the possibilities for the monomino. Column $ij$ represents cell $(i, j)$; column '`M`' means "monomino."

The three cells $(i, j)$ covered by a straight tromino always lead to distinct values of $(i - j) \bmod 3$. Therefore, if we add up the 22 columns of $(41)$ for which $(i - j) \bmod 3 = 0$, we get $1$ in each of the first 96 rows, and $0$ or $1$ in the other 64 rows. We're supposed to get a total of $22$ in the chosen rows; hence the monomino has to go into a cell $(i, j)$ with $i \equiv j$ (modulo 3).

A similar argument, using $i + j$ instead of $i - j$, shows that the monomino must also go into a cell with $i + j \equiv 1$ (modulo 3). Therefore $i \equiv j \equiv 2$. *We've proved that there are only four possibilities for $(i, j)$, namely $(2, 2)$, $(2, 5)$, $(5, 2)$, $(5, 5)$.* [Golomb made this observation in his 1954 paper that introduced polyominoes, after "coloring" the cells of a chessboard with three colors. The general notion of factoring includes all such coloring arguments as special cases.]

Our proof that $(38)$ is an impossible pentomino placement can also be regarded as an instance of factorization. The residual problem, if $(38)$ is chosen, has a total of either $0$ or $5$ in the first 27 columns of each remaining row of the associated matrix. Therefore we can't achieve a total of 27 from those rows.

Consider now a three-dimensional problem [J. Slothouber and W. Graatsma, *Cubics* (1970), 108–109]: Can six $1 \times 2 \times 2$ cuboids be packed into a $3 \times 3 \times 3$ box? This is the problem of choosing six rows of the $36 \times 27$ matrix
$$\begin{matrix}
\text{\tiny\texttt{000}} & \text{\tiny\texttt{001}} & \text{\tiny\texttt{002}} & \text{\tiny\texttt{010}} & \text{\tiny\texttt{011}} & \text{\tiny\texttt{012}} & \text{\tiny\texttt{020}} & \text{\tiny\texttt{021}} & \text{\tiny\texttt{022}} & \text{\tiny\texttt{100}} & \text{\tiny\texttt{101}} & \text{\tiny\texttt{102}} & \text{\tiny\texttt{110}} & \text{\tiny\texttt{111}} & \text{\tiny\texttt{112}} & \text{\tiny\texttt{120}} & \text{\tiny\texttt{121}} & \text{\tiny\texttt{122}} & \text{\tiny\texttt{200}} & \text{\tiny\texttt{201}} & \text{\tiny\texttt{202}} & \text{\tiny\texttt{210}} & \text{\tiny\texttt{211}} & \text{\tiny\texttt{212}} & \text{\tiny\texttt{220}} & \text{\tiny\texttt{221}} & \text{\tiny\texttt{222}}
\end{matrix} \\
\left(\begin{matrix}
1 & 1 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
\cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot & \cdot \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 1 & 1
\end{matrix}\right), \tag{42}$$
in such a way that all of the column sums are $\le 1$.

<!-- [Vol. 4B | Book Page 85 | PDF Page 105] -->
<a id="page-85"></a>

The 27 cubies $(i, j, k)$ of a $3 \times 3 \times 3$ cube fall into four classes, depending on how many of its coordinates have the middle value $1$:
$$\begin{aligned}
&\text{A vertex cubie has no $1$s.} &\qquad &\bigl(\textstyle\binom{3}{0} 2^3 = 8\text{ cases.}\bigr) \\
&\text{An edge cubie has one $1$.} &\qquad &\bigl(\textstyle\binom{3}{1} 2^2 = 12\text{ cases.}\bigr) \\
&\text{A face cubie has two $1$s.} &\qquad &\bigl(\textstyle\binom{3}{2} 2^1 = 6\text{ cases.}\bigr) \\
&\text{A central cubie has three $1$s.} &\qquad &\bigl(\textstyle\binom{3}{3} 2^0 = 1\text{ case.}\bigr)
\end{aligned} \tag{43}$$
Every symmetry of the cube preserves these classes.

Imagine placing four new columns $v, e, f, c$ at the right of $(42)$, representing the number of vertex, edge, face, and central cubies of a placement. Then 24 of the rows will have $(v, e, f, c) = (1, 2, 1, 0)$, and the other 12 rows will have $(v, e, f, c) = (0, 1, 2, 1)$. If we choose $a$ rows of the first kind and $b$ rows of the second kind, this factorization tells us that we must have
$$a \ge 0, \quad b \ge 0, \quad a + b = 6, \quad a \le 8, \quad 2a + b \le 12, \quad a + 2b \le 6, \quad b \le 1. \tag{44}$$
That's more than enough to prove that $b = 0$ and $a = 6$, and thus to find the essentially unique way to pack those six cuboids.

(We could paraphrase this argument as follows, making it more impressive by concealing the low-level algebra that inspired it: "Each $1 \times 2 \times 2$ cuboid occupies at least one face cubie. So each of them must be placed on a different face.")

With these examples in mind, we're ready now to apply factorization to the Soma cube. The possible $(v, e, f, c)$ values for pieces 1 through 7 in $(39)$ are:
$$\begin{aligned}
\text{Piece 1:}\ & (0, 1, 1, 1),\, (0, 0, 2, 1),\, (0, 1, 2, 0),\, (0, 2, 1, 0),\, (1, 1, 1, 0),\, (1, 2, 0, 0). \\
\text{Piece 2:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 2, 1, 0),\, (2, 2, 0, 0). \\
\text{Piece 3:}\ & (0, 0, 3, 1),\, (0, 2, 1, 1),\, (0, 3, 1, 0),\, (2, 1, 1, 0). \\
\text{Piece 4:}\ & (0, 1, 2, 1),\, (1, 2, 1, 0). \\
\text{Piece 5:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 1, 1, 1),\, (1, 2, 1, 0). \\
\text{Piece 6:}\ & (0, 1, 2, 1),\, (0, 2, 2, 0),\, (1, 1, 1, 1),\, (1, 2, 1, 0). \\
\text{Piece 7:}\ & (0, 2, 1, 1),\, (0, 0, 3, 1),\, (1, 1, 2, 0),\, (1, 3, 0, 0).
\end{aligned} \tag{45}$$
(This is actually much more information than we need, but it doesn't hurt.)

Looking only at the totals for $v$, we see that we must have
$$(0 \text{ or } 1) + (0, 1, \text{ or } 2) + (0 \text{ or } 2) + (0 \text{ or } 1) + (0 \text{ or } 1) + (0 \text{ or } 1) + (0 \text{ or } 1) \;=\; 8;$$
and the *only* way to achieve this is via
$$(0 \text{ or } 1) + (1 \text{ or } 2) + 2 + (0 \text{ or } 1) + (0 \text{ or } 1) + (0 \text{ or } 1) + (0 \text{ or } 1) \;=\; 8,$$
thus eliminating several options for pieces 2 and 3. More precisely, *piece 2 must touch at least one vertex; piece 3 must be placed along an edge.*

Looking next at the totals for $v + f$, which are the "black" cubies if we color them alternately black and white with black in the corners, we must also have
$$(1 \text{ or } 2) + 2 + 3 + 2 + 2 + 2 + (1 \text{ or } 3) \;=\; 14;$$

<!-- [Vol. 4B | Book Page 86 | PDF Page 106] -->
<a id="page-86"></a>

and the only way to achieve this is with two from piece 1 and one from piece 7: *Piece 1 must occupy two black cubies, and piece 7 must occupy just one.*

We have therefore eliminated 200 of the 688 options in the list that begins with $(40)$. And we also know that exactly five of the pieces 1, 2, 4, 5, 6, 7 occupy as many of the corner vertices as they individually can. This extra information can be encoded by introducing 13 new primary items
$$\text{`*`},\;\; \text{`1+`},\;\; \text{`1-`},\;\; \text{`2+`},\;\; \text{`2-`},\;\; \text{`4+`},\;\; \text{`4-`},\;\; \text{`5+`},\;\; \text{`5-`},\;\; \text{`6+`},\;\; \text{`6-`},\;\; \text{`7+`},\;\; \text{`7-`} \tag{46}$$
and six new options
$$\begin{gathered}
\text{'`* 1+ 2- 4- 5- 6- 7-`'} \\
\text{'`* 1- 2+ 4- 5- 6- 7-`'} \\
\text{'`* 1- 2- 4+ 5- 6- 7-`'} \\
\text{'`* 1- 2- 4- 5+ 6- 7-`'} \\
\text{'`* 1- 2- 4- 5- 6+ 7-`'} \\
\text{'`* 1- 2- 4- 5- 6- 7+`'}
\end{gathered} \tag{47}$$
and by appending $p\text{`+`}$ or $p\text{`-`}$ to each of piece $p$'s options that do or don't touch the most corners. For example, this new set of $6 + 488$ options for the Soma cube problem includes the following typical ways to place various pieces:
$$\begin{aligned}
&\text{'`1 000 001 011 1+`'} \\
&\text{'`1 001 011 101 1-`'} \\
&\text{'`2 000 001 002 010 2+`'} \\
&\text{'`2 000 001 011 021 2-`'} \\
&\text{'`3 000 001 002 011`'} \\
&\text{'`4 000 001 011 012 4+`'} \\
&\text{'`4 001 011 111 121 4-`'} \\
&\text{'`5 000 001 010 110 5+`'} \\
&\text{'`5 001 010 011 101 5-`'} \\
&\text{'`6 000 001 010 101 6+`'} \\
&\text{'`6 001 010 011 110 6-`'} \\
&\text{'`7 000 001 010 100 7+`'} \\
&\text{'`7 001 010 011 111 7-`'}
\end{aligned}$$
As before, Algorithm X finds $11{,}520$ solutions; but now it needs only 108 megamems to do so. Each of the new options is used in at least 21 of the solutions, hence we've removed all of the "fat" in the original set. [This instructive analysis of Soma is due to M. J. T. Guy, R. K. Guy, and J. H. Conway in 1961. See Berlekamp, Conway, and Guy, *Winning Ways*, second edition (2004), 845–847.]

To reduce the number of solutions, using symmetry, we can force piece 3 to occupy the cells $\{\text{`000`}, \text{`001`}, \text{`002`}, \text{`011`}\}$ (thus saving a factor of 24), and we can remove all options for piece 7 that use a cell $ijk$ with $k = 2$ (saving an additional factor of 2). From the remaining 455 options, Algorithm X needs just 2 megamems to generate all 240 of the essentially distinct solutions.

The seven Soma pieces are amazingly versatile, and so are the other polycubes of small sizes. Exercises 324–350 explore some of their remarkable properties, together with historical references.

<!-- [Vol. 4B | Book Page 87 | PDF Page 107] -->
<a id="page-87"></a>

**Color-controlled covering.** *Take a break!* Before reading any further, please spend a minute or two solving the "word search" puzzle in Fig. 71. Comparatively mindless puzzles like this one provide a low-stress way to sharpen your word-recognition skills. It can be solved easily — for instance, by making eight passes over the array — and the solution can be found in Fig. 72 on the next page.

**Fig. 71.** Find the mathematicians\*:

Put ovals around the following names where they appear in the $15 \times 15$ array shown here, reading either forward or backward or upward or downward, or diagonally in any direction. After you've finished, the leftover letters will form a hidden message. (The solution appears on the next page.)

```text
ABEL       HENSEL     MELLIN
BERTRAND   HERMITE    MINKOWSKI
BOREL      HILBERT    NETTO
CANTOR     HURWITZ    PERRON
CATALAN    JENSEN     RUNGE
FROBENIUS  KIRCHHOFF  STERN
GLAISHER   KNOPP      STIELTJES
GRAM       LANDAU     SYLVESTER
HADAMARD   MARKOFF    WEIERSTRASS
```

![Fig. 71. Find the mathematicians](../../assets/vol4b/fig_07_2_2_1_fig71.png)

Our goal in this section is not to discuss how to *solve* such puzzles; instead, we shall consider how to *create* them. It's by no means easy to pack those 27 names into the box in such a way that their 184 characters occupy only 135 cells, with eight directions well mixed. How can that be done with reasonable efficiency?

For this purpose we shall extend the idea of exact covering by introducing *color codes*. Let's imagine that each cell $ij$ of the array is to be "colored" with one of the letters $\{\text{`A`}, \dots, \text{`Z`}\}$. Then the task of creating such a puzzle is essentially to choose from among a vast set of options
$$\begin{aligned}
&\text{'`ABEL 00:A 01:B 02:E 03:L`'} \\
&\text{'`ABEL 00:A 10:B 20:E 30:L`'} \\
&\text{'`ABEL 00:A 11:B 22:E 33:L`'} \\
&\text{'`ABEL 00:L 01:E 02:B 03:A`'} \\
&\quad \cdot \quad \cdot \quad \cdot \quad \cdot \quad \cdot \quad \cdot \\
&\text{'`WEIERSTRASS e4:S e5:S e6:A e7:R e8:T e9:S ea:R eb:E ec:I ed:E ee:W`'}
\end{aligned} \tag{48}$$
in such a way that the following conditions are satisfied:
- i) Exactly one option must be chosen for each of the 27 mathematicians' names.
- ii) The chosen options must give consistent colors to each of the $15 \times 15$ cells $ij$.

---
\* The journal *Acta Mathematica* celebrated its 21st birthday by publishing a special *Table Générale des Tomes 1–35*, edited by Marcel Riesz (Uppsala: 1913), 179 pp. It contained a complete list of all papers published so far in that journal, together with portraits and brief biographies of all the authors. The 27 mathematicians mentioned in Fig. 71 are those who were subsequently mentioned in Volumes 1, 2, or 3 of *The Art of Computer Programming* — except for people like `MITTAG-LEFFLER` or `POINCARÉ`, whose names contain special characters.

<!-- [Vol. 4B | Book Page 88 | PDF Page 108] -->
<a id="page-88"></a>

**Fig. 72.** Solution to the puzzle of the hidden mathematicians (Fig. 71). Notice that the central letter `R` actually participates in six different names:
```text
BERTRAND
GLAISHER
HERMITE
HILBERT
KIRCHHOFF
WEIERSTRASS
```
The `T` to its left participates in five.

Here's what the leftover letters say:
> These authors of early papers in *Acta Mathematica* were cited years later in *The Art of Computer Programming*.

![Fig. 72. Solution to the puzzle of the hidden mathematicians](../../assets/vol4b/fig_07_2_2_1_fig72.png)

There also are informal constraints: It's desirable to have many shared letters between names, and to intermix the various directions, so that the puzzle has plenty of variety and perhaps a few surprises. But conditions (i) and (ii) are the important criteria for a computer to consider; the auxiliary informalities are best handled interactively, with human guidance.

Notice that the color constraints (ii) are significantly different from the name constraints (i). Several *distinct* options are allowed to specify the color of the *same* cell, as long as those specifications don't conflict with each other.

Let us therefore define a new problem, *exact covering with colors*, or XCC for short. As before, we're given a set of items, of which $N_1$ are primary and $N - N_1$ are secondary. We're also given a family of $M$ options, each of which includes at least one primary item. The new rule is that a *color* is assigned to the secondary items of each option. The new task is to find all choices of options such that
- i) every primary item occurs exactly once; and
- ii) every secondary item has been assigned at most one color.

The primary items are required; the secondary items are elective.

Color assignments are denoted by a colon; for example, '`00:A`' in $(48)$ means that color `A` is assigned to the secondary item `00`. When a secondary item of an option is *not* followed by a colon, it is implicitly assigned a *unique* color, which doesn't match the color of any other option. Therefore the ordinary exact cover problems that we've been studying so far, in which secondary items don't explicitly receive colors but cannot be chosen in more than one option, are just special cases of the XCC problem, even though nothing about color was mentioned.

A tremendous variety of combinatorial problems can be expressed readily in the XCC framework. And there's good news: The dancing links technique works beautifully with such problems! Indeed, we will see that this considerably more general problem can be solved with only a few small extensions to Algorithm X.

The nodes of Algorithm X have just three fields: `TOP`, `ULINK`, and `DLINK`. We now add a fourth field, `COLOR`; this field is set to the positive value $c$ when


<!-- [Vol. 4B | Book Page 89 | PDF Page 109] -->
<a id="page-89"></a>

the node represents an item that has explicitly been assigned color $c$. Consider, for example, the following toy problem with three primary items $\{\text{`p`}, \text{`q`}, \text{`r`}\}$ and two secondary items $\{\text{`x`}, \text{`y`}\}$, where the options are
$$\begin{aligned}
&\text{'`p  q  x  y:A`' ;} \\
&\text{'`p  r  x:A  y`' ;} \\
&\text{'`p  x:B`' ;} \\
&\text{'`q  x:A`' ;} \\
&\text{'`r  y:B`' .}
\end{aligned} \tag{49}$$
Table 2 shows how it would be represented in memory, extending the conventions of Table 1. Notice that $\text{COLOR} = 0$ when no color has been specified. The `COLOR` fields of the header nodes (nodes 1–5 in this example) need not be initialized because they're never examined except in printouts (see the answer to exercise 12). The `COLOR` fields of the spacer nodes (nodes 6, 11, 16, 19, 22, 25) are unimportant, except that they must be nonnegative.

**Table 2**
THE INITIAL CONTENTS OF MEMORY CORRESPONDING TO $(49)$

| | | | | | | | |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $i$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{NAME}(i)$: | — | `p` | `q` | `r` | `x` | `y` | — |
| $\text{LLINK}(i)$: | 3 | 0 | 1 | 2 | 6 | 4 | 5 |
| $\text{RLINK}(i)$: | 1 | 2 | 3 | 0 | 5 | 6 | 4 |
| $x$: | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| $\text{LEN}(x), \text{TOP}(x)$: | — | 3 | 2 | 2 | 4 | 3 | 0 |
| $\text{ULINK}(x)$: | — | 17 | 20 | 23 | 21 | 24 | — |
| $\text{DLINK}(x)$: | — | 7 | 8 | 13 | 9 | 10 | 10 |
| $\text{COLOR}(x)$: | — | — | — | — | — | — | 0 |
| $x$: | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| $\text{TOP}(x)$: | 1 | 2 | 4 | 5 | $-1$ | 1 | 3 |
| $\text{ULINK}(x)$: | 1 | 2 | 4 | 5 | 7 | 7 | 3 |
| $\text{DLINK}(x)$: | 12 | 20 | 14 | 15 | 15 | 17 | 23 |
| $\text{COLOR}(x)$: | 0 | 0 | 0 | `A` | 0 | 0 | 0 |
| $x$: | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| $\text{TOP}(x)$: | 4 | 5 | $-2$ | 1 | 4 | $-3$ | 2 |
| $\text{ULINK}(x)$: | 9 | 10 | 12 | 12 | 14 | 17 | 8 |
| $\text{DLINK}(x)$: | 18 | 24 | 18 | 1 | 21 | 21 | 2 |
| $\text{COLOR}(x)$: | `A` | 0 | 0 | 0 | `B` | 0 | 0 |
| $x$: | 21 | 22 | 23 | 24 | 25 | | |
| $\text{TOP}(x)$: | 4 | $-4$ | 3 | 5 | $-5$ | | |
| $\text{ULINK}(x)$: | 18 | 20 | 13 | 15 | 23 | | |
| $\text{DLINK}(x)$: | 4 | 24 | 3 | 5 | — | | |
| $\text{COLOR}(x)$: | `A` | 0 | 0 | `B` | 0 | | |

It's easy to see how these `COLOR` fields can be used to get the desired effect: When an option is chosen, we "purify" any secondary items that it names, by effectively removing all options that have conflicting colors. One slightly subtle point arises, because we don't want to waste time purifying a list that has already been culled. The trick is to set $\text{COLOR}(x) \leftarrow -1$ in every node $x$ that's already known to have the correct color, except in nodes that have already been hidden.

Thus we want to upgrade the original operations $\text{cover}(i)$ and $\text{hide}(p)$ in $(12)$ and $(13)$, as well as their counterparts $\text{uncover}(i)$ and $\text{unhide}(p)$ in $(14)$ and $(15)$,

<!-- [Vol. 4B | Book Page 90 | PDF Page 110] -->
<a id="page-90"></a>

in order to incorporate color controls. The changes are simple:
$$\begin{aligned}
&\text{$\text{cover}'(i)$ is like $\text{cover}(i)$, but it calls $\text{hide}'(p)$ instead of $\text{hide}(p)$;} \tag{50} \\
&\text{$\text{hide}'(p)$ is like $\text{hide}(p)$, but it ignores node $q$ when $\text{COLOR}(q) < 0$;} \tag{51} \\
&\text{$\text{uncover}'(i)$ is like $\text{uncover}(i)$, but it calls $\text{unhide}'(p)$ instead of $\text{unhide}(p)$;} \tag{52} \\
&\text{$\text{unhide}'(p)$ is like $\text{unhide}(p)$, but it ignores node $q$ when $\text{COLOR}(q) < 0$.} \tag{53}
\end{aligned}$$
Our colorful algorithm also introduces two new operations and their inverses:
$$\text{commit}(p, j) = \left\{\begin{aligned}
&\text{If $\text{COLOR}(p) = 0$, $\text{cover}'(j)$;} \\
&\text{if $\text{COLOR}(p) > 0$, $\text{purify}(p)$.}
\end{aligned}\right. \tag{54}$$

$$\text{purify}(p) = \left\{\begin{aligned}
&\text{Set $c \leftarrow \text{COLOR}(p)$, $i \leftarrow \text{TOP}(p)$, $\text{COLOR}(i) \leftarrow c$, $q \leftarrow \text{DLINK}(i)$.} \\
&\text{While $q \ne i$, do the following and set $q \leftarrow \text{DLINK}(q)$:} \\
&\quad \text{if $\text{COLOR}(q) = c$, set $\text{COLOR}(q) \leftarrow -1$;} \\
&\quad \text{otherwise $\text{hide}'(q)$.}
\end{aligned}\right. \tag{55}$$

$$\text{uncommit}(p, j) = \left\{\begin{aligned}
&\text{If $\text{COLOR}(p) = 0$, $\text{uncover}'(j)$;} \\
&\text{if $\text{COLOR}(p) > 0$, $\text{unpurify}(p)$.}
\end{aligned}\right. \tag{56}$$

$$\text{unpurify}(p) = \left\{\begin{aligned}
&\text{Set $c \leftarrow \text{COLOR}(p)$, $i \leftarrow \text{TOP}(p)$, $q \leftarrow \text{ULINK}(i)$.} \\
&\text{While $q \ne i$, do the following and set $q \leftarrow \text{ULINK}(q)$:} \\
&\quad \text{if $\text{COLOR}(q) < 0$, set $\text{COLOR}(q) \leftarrow c$;} \\
&\quad \text{otherwise $\text{unhide}'(q)$.}
\end{aligned}\right. \tag{57}$$
Otherwise Algorithm C is almost word-for-word identical to Algorithm X.

**Algorithm C** (*Exact covering with colors*). This algorithm visits all solutions to a given XCC problem, using the same conventions as Algorithm X.

- **C1.** [Initialize.] Set the problem up in memory, as in Table 2. (See exercise 8.) Also set $N$ to the number of items, $Z$ to the last spacer address, and $l \leftarrow 0$.
- **C2.** [Enter level $l$.] If $\text{RLINK}(0) = 0$ (hence all items have been covered), visit the solution that is specified by $x_0 x_1 \dots x_{l-1}$ and go to C8. (See exercise 13.)
- **C3.** [Choose $i$.] At this point the items $i_1, \dots, i_t$ still need to be covered, where $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Choose one of them, and call it $i$. (The MRV heuristic of exercise 9 often works well in practice.)
- **C4.** [Cover $i$.] Cover item $i$ using $(50)$, and set $x_l \leftarrow \text{DLINK}(i)$.
- **C5.** [Try $x_l$.] If $x_l = i$, go to C7 (we've tried all options for $i$). Otherwise set $p \leftarrow x_l + 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{ULINK}(p)$; otherwise $\text{commit}(p, j)$ and set $p \leftarrow p + 1$. (This commits the items $\ne i$ in the option that contains $x_l$.) Set $l \leftarrow l + 1$ and return to C2.
- **C6.** [Try again.] Set $p \leftarrow x_l - 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{DLINK}(p)$; otherwise $\text{uncommit}(p, j)$ and set $p \leftarrow p - 1$. (This uncommits the items $\ne i$ in the option that contains $x_l$, using the reverse order.) Set $i \leftarrow \text{TOP}(x_l)$, $x_l \leftarrow \text{DLINK}(x_l)$, and return to C5.
- **C7.** [Backtrack.] Uncover item $i$ using $(52)$.
- **C8.** [Leave level $l$.] Terminate if $l = 0$. Otherwise set $l \leftarrow l - 1$ and go to C6. $\blacksquare$

<!-- [Vol. 4B | Book Page 91 | PDF Page 111] -->
<a id="page-91"></a>

Algorithm C applies directly to several problems that we've already discussed in previous sections. For example, it readily generates word rectangles, as well as intriguing patterns of words that have more intricate structure (see exercises 87–93). We can use it to find all de Bruijn cycles, and their two-dimensional counterparts (see exercises 94–97). The extra generality of exact covering options also invites us to impose additional constraints for special applications. Furthermore, Algorithm C facilitates experiments with the tetrad tiles that we studied in Section 2.3.4.3 (see exercises 120 and 121).

The great combinatorialist P. A. MacMahon introduced several families of colorful geometric patterns that continued to fascinate him throughout his life. For example, in U.K. Patent 3927 of 1892, written with J. R. J. Jocelyn, he considered the 24 different triangles that can be made with four colors on their edges,

![Equation (58): MacMahon's 24 four-colored triangles](../../assets/vol4b/fig_07_2_2_1_eq58.png)

$$\tag{58}$$

and showed two ways in which they could be arranged to form a hexagon with matching colors at adjacent edges and with solid colors on the outer boundary:

![Equation (59): Two hexagon arrangements of MacMahon's triangles](../../assets/vol4b/fig_07_2_2_1_eq59.png)

$$\tag{59}$$

(Notice that chiral pairs, like the 5th and 6th triangles in $(58)$, are considered to be distinct; MacMahon's tiles can be rotated, but they can't be "flipped over.")

> *Four suitable colours are black, white, red, and blue,*
> *as they are readily distinguishable at night.*
> — P. A. MACMAHON, *New Mathematical Pastimes* (1921)

Let's assume that the boundary is supposed to be all white, as in pattern $(59\text{b})$. There are millions of ways to satisfy this condition; but every really distinct solution is counted 72 times, because the hexagon has 12 symmetries under rotation and reflection, and because the three nonwhite colors can be permuted in $3! = 6$ ways. We can remove the hexagon symmetries by fixing the position of the all-white triangle (see exercise 119). And the color symmetries can be removed by using an interesting extension of Algorithm C, which reduces the number of solutions by a factor of $d!$ when the options are symmetrical with respect to $d$ colors (see exercise 122). In this way all of the solutions — can you guess how many? — can actually be found with only $5.2\text{ G}\mu$ of computation (see exercise 126).

MacMahon went on to study many other matching problems with these triangles, as well as with similar sets of tiles that are based on squares, hexagons, and other shapes. He also considered three-dimensional arrangements of colored cubes, which are supposed to match where they touch. Exercises 127–148 are devoted to some of the captivating questions that have arisen from this work.

<!-- [Vol. 4B | Book Page 92 | PDF Page 112] -->
<a id="page-92"></a>

**Introducing multiplicity.** We've now seen from numerous examples that Algorithm C — which extends Algorithm X and solves arbitrary XCC problems — is enormously versatile. In fact, there's a sense in which *every* constraint satisfaction problem is a special case of an XCC problem (see exercise 100).

But we can extend Algorithm C even further, again without substantial changes, so that it goes well beyond the original notion of exact covering. For example, let's consider Robert Wainwright's "partridge puzzle" (1981), which was inspired by the well-known fact that the sum of the first $n$ cubes is a perfect square:
$$1^3 + 2^3 + \dots + n^3 \;=\; N^2, \quad \text{where $N = 1 + 2 + \dots + n$.} \tag{60}$$
Wainwright wondered if this relation could be verified geometrically, by taking one square of size $1 \times 1$, two squares of size $2 \times 2$, $\dots$, $n$ squares of size $n \times n$, and packing them all into a big square of size $N \times N$. (We know from exercise 1.2.1–8 that $4k$ squares of each size $k \times k$ can be packed into a $2N \times 2N$ square. But Wainwright hoped for a more direct corroboration of $(60)$.) He proved the task impossible for $2 \le n \le 5$, but found a perfect packing when $n = 12$; so he thought of the 12 days of Christmas, and named his puzzle accordingly (see exercise 154).

This partridge puzzle is easily expressed in terms of options that involve $n$ items $\#k$ for $1 \le k \le n$, as well as $N^2$ items $ij$ for $0 \le i, j < N$. By analogy with what we did with pentominoes in $(37)$, the options are
$$\text{'$\#k\;\; ij\;\; i(j{+}1)\;\; \dots\;\; i(j{+}k{-}1)\;\; (i{+}1)j\;\; (i{+}1)(j{+}1)\;\; \dots\;\; (i{+}k{-}1)(j{+}k{-}1)$'} \tag{61}$$
for $1 \le k \le n$ and $0 \le i, j \le N - k$. (Exactly $(N + 1 - k)^2$ options involve $\#k$, and each of them names $1 + k^2$ items.) For example, the options when $n = 2$ are
$$\begin{gathered}
\text{'$\#1\ 00$'}, \text{'$\#1\ 01$'}, \text{'$\#1\ 02$'}, \text{'$\#1\ 10$'}, \text{'$\#1\ 11$'}, \text{'$\#1\ 12$'}, \text{'$\#1\ 20$'}, \text{'$\#1\ 21$'}, \text{'$\#1\ 22$'}, \\
\text{'$\#2\ 00\ 01\ 10\ 11$'}, \text{'$\#2\ 01\ 02\ 11\ 12$'}, \text{'$\#2\ 10\ 11\ 20\ 21$'}, \text{'$\#2\ 11\ 12\ 21\ 22$'}.
\end{gathered}$$
As before, we want to cover each of the $N^2$ cells $ij$ exactly once. But there's a difference: We now want to cover primary item $\#k$ exactly $k$ times, not just once.

That's a rather big difference. But in Algorithm M below, we'll see that the dancing links approach can handle it. For example, that algorithm can show that the partridge puzzle has no perfect packings for $n = 6$ or $n = 7$; but it finds thousands of surprising solutions when $n = 8$, such as

![Equation (62): Two solutions to the partridge puzzle for n = 8](../../assets/vol4b/fig_07_2_2_1_eq62.png)

$$\tag{62}$$

<!-- [Vol. 4B | Book Page 93 | PDF Page 113] -->
<a id="page-93"></a>

When we first defined exact cover problems, near the beginning of this section, we considered $M \times N$ matrices of $0$s and $1$s, such as $(5)$. In matrix terms, the task was to find all subsets of the rows whose sum is $1\,1\dots 1$. Algorithm M is going to do much more: It will find all subsets of rows whose sum is $v_1 v_2 \dots v_N$, where $v_1 v_2 \dots v_N$ is *any* desired vector of multiplicities.

In fact, Algorithm M will go further yet, by allowing *intervals* $[u_j \mathinner{\ldotp\ldotp} v_j]$ to be prescribed for each multiplicity. It will actually solve the general *MCC problem*, "multiple covering with colors," which is defined as follows: There are $N$ items, of which $N_1$ are primary and $N - N_1$ are secondary. Each primary item $j$ for $1 \le j \le N_1$ is assigned an interval $[u_j \mathinner{\ldotp\ldotp} v_j]$ of permissible values, where $0 \le u_j \le v_j$ and $v_j > 0$. There also are $M$ options, each of which includes at least one primary item. A color is assigned to the secondary items of each option; a "blank" color is understood to represent a unique color that appears nowhere else. The task is to find all subsets of options such that
- i) each primary item $j$ occurs at least $u_j$ times and at most $v_j$ times;
- ii) every secondary item has been assigned at most one color.

Thus every XCC problem is the special case $u_j = v_j = 1$ of an MCC problem.

Indeed, the MCC problem is *extremely* general! For example, its special case $u_j = 1$ and $v_j = M$, without secondary items, is the classical not-necessarily-exact *cover problem*, in which we simply require each item to appear in *at least* one option. Section 7.2.2.6 will be entirely devoted to the cover problem.

Let's confine our attention here to a few more examples of the MCC problem, in preparation for Algorithm M. In the first place, we can tackle a refined version of Wainwright's partridge puzzle: "Pack at most $k$ squares of size $k \times k$, for $1 \le k \le n$, into an $N \times N$ square, without overlapping, so that as many as possible of the $N^2$ cells are covered." (As before, $N = 1 + 2 + \dots + n$.) We know from $(62)$ that the entire square can be covered when $n = 8$; but smaller cases are another story. Solutions for $2 \le n \le 5$ are readily found by hand:

![Equation (63): Optimum partridge packings for 2 <= n <= 5](../../assets/vol4b/fig_07_2_2_1_eq63.png)

$$\tag{63}$$

And to prove that every packing for $n = 5$ must leave at least 13 cells vacant, Algorithm M will show that the MCC problem $(61)$ has no solutions when items $\#1$, $\#2$, $\#3$ are respectively given the multiplicities $[0 \mathinner{\ldotp\ldotp} 13]$, $[0 \mathinner{\ldotp\ldotp} 2]$, $[0 \mathinner{\ldotp\ldotp} 3]$ instead of $1$, $2$, $3$. Exercise 157 constructs optimum packings when $n = 6$ and $n = 7$, thereby settling all small cases of the partridge puzzle.

Next, let's consider an MCC problem of quite a different kind: "Place $m$ queens so that they control all cells of an $n \times n$ chessboard." (The classic 5-queens problem — which should be distinguished from the '5 queens problem' considered earlier — is the special case $m = 5$, $n = 8$.) Exercise 7.1.4–241 discusses the history of this problem, which goes back to a remarkable book by de Jaenisch (1863).

<!-- [Vol. 4B | Book Page 94 | PDF Page 114] -->
<a id="page-94"></a>

We can solve it, MCC-wise, by introducing $n^2 + 1$ primary items, namely the pairs $ij$ for $0 \le i, j < n$ and the special item $\#$, together with $n^2$ options:
$$\text{'$\#\;\; ij\;\; i_1j_1\;\; i_2j_2\;\; \dots\;\; i_tj_t$'} \quad \text{for $0 \le i, j < n$,} \tag{64}$$
where $i_1j_1, i_2j_2, \dots, i_tj_t$ are the cells attacked by a queen on $ij$. Each cell $ij$ is assigned the multiplicity $[1 \mathinner{\ldotp\ldotp} m]$; item $\#$ gets multiplicity $m$.

From this specification Algorithm M will readily find all 4860 solutions to the 5-queens problem, after 13 gigamems of computation. For example, it begins with 22 ways to cover the corner cell `00`. If it puts a queen there, it has 22 ways to cover cell `17`; and so on. The branching factor at each step tends to decrease rapidly after three queens have been placed.

The beauty of the MCC setup in $(64)$ is that we can solve many related problems by making simple changes to the specifications. For example, by retaining only the 36 options for $1 \le i, j \le 6$, we could find the 284 solutions that place no queens at the edges of the board. Or by removing the 16 options for $2 \le i, j \le 5$, we would discover that exactly 880 of the solutions place no queens near the middle. Exactly 88 solutions avoid the central two rows and the central two columns. Exactly 200 solutions put all five queens on "black" cells (with $i + j$ even). Exactly 90 avoid the upper left and lower right quadrants. Exactly 2 solutions (can you find them?) place all five queens in the top half of the board.

By changing the multiplicities in the bottom row from $[1 \mathinner{\ldotp\ldotp} 5]$ to $1$, we get 18 solutions for which every cell in that row is attacked just once. Or, changing the central 16 multiplicities to $[2 \mathinner{\ldotp\ldotp} 5]$ yields 48 solutions for which every cell near the center is attacked at least twice. Changing all the cell multiplicities to $[1 \mathinner{\ldotp\ldotp} 4]$ reduces the number of solutions from 4860 to 3248; changing them all to $[1 \mathinner{\ldotp\ldotp} 3]$ reduces it to 96. Exercise 161 illustrates several of the less obvious possibilities.

![Equation (65): Four special solutions to the 5-queens problem](../../assets/vol4b/fig_07_2_2_1_eq65.png)

$$\tag{65}$$

The examples of MCC problems that we've seen so far have involved primary items only. Secondary items, and their color controls, add new dimensions and extend the range of applications enormously. Consider, for example, the *word rectangles* that we investigated briefly in Section 7.2.2. Here's a $4 \times 5$ word rectangle that uses only nine distinct letters of the alphabet:
```text
L A B E L
A B I D E
S L A I N
T E S T S
```
Can we find one that uses only *eight* distinct letters, while sticking to common words? (More precisely, is there such a rectangle whose columns are chosen from the most common 1000 four-letter words of English, and whose rows belong to `WORDS(2000)`, the curated collection from the Stanford GraphBase?)

<!-- [Vol. 4B | Book Page 95 | PDF Page 115] -->
<a id="page-95"></a>

The answer is yes, and in fact there are six solutions:
$$\begin{matrix}
\texttt{S T R U T} & \texttt{E A S E D} & \texttt{W A D E D} & \texttt{R A D A R} & \texttt{L L A M A} & \texttt{S C A R S} \\
\texttt{T E A S E} & \texttt{A G I L E} & \texttt{A R E N A} & \texttt{A R E N A} & \texttt{E A G E R} & \texttt{C O C O A} \\
\texttt{E A T E N} & \texttt{S E N S E} & \texttt{S E E D S} & \texttt{S E A T S} & \texttt{S T E A M} & \texttt{A R R A Y} \\
\texttt{P R E S S} & \texttt{E D G E D} & \texttt{H A R S H} & \texttt{H A R S H} & \texttt{T E S T S} & \texttt{R E E D S}
\end{matrix} \tag{66}$$
One way to find them is to set up an MCC problem in which the primary items are $A_0, A_1, A_2, A_3, D_0, D_1, D_2, D_3, D_4, \#\text{`A`}, \#\text{`B`}, \dots, \#\text{`Z`}, \#$; they all have multiplicity $1$ except that $\#$ has multiplicity $8$. There also are secondary items $\text{`A`}, \text{`B`}, \dots, \text{`Z`}$, and $ij$ for $0 \le i < 4$, $0 \le j < 5$. The letter-counting is handled by $2 \cdot 26$ short options:
$$\text{'$\#\text{`A`}\ \text{`A:0`}$'}, \text{'$\#\text{`A`}\ \text{`A:1`}\ \#$'};\; \text{'$\#\text{`B`}\ \text{`B:0`}$'}, \text{'$\#\text{`B`}\ \text{`B:1`}\ \#$'};\; \dots;\; \text{'$\#\text{`Z`}\ \text{`Z:0`}$'}, \text{'$\#\text{`Z`}\ \text{`Z:1`}\ \#$'}. \tag{67}$$
Then each legal 5-letter word $c_1 c_2 c_3 c_4 c_5$ yields four options, '$A_i\ i0\text{:}`c_1`\ i1\text{:}`c_2`\ i2\text{:}`c_3`\ i3\text{:}`c_4`\ i4\text{:}`c_5`\ c_1\text{:`1`}\ c_2\text{:`1`}\ c_3\text{:`1`}\ c_4\text{:`1`}\ c_5\text{:`1`}$', for $0 \le i < 4$; each legal 4-letter word $c_1 c_2 c_3 c_4$ yields five options, '$D_j\ 0j\text{:}`c_1`\ 1j\text{:}`c_2`\ 2j\text{:}`c_3`\ 3j\text{:}`c_4`\ c_1\text{:`1`}\ c_2\text{:`1`}\ c_3\text{:`1`}\ c_4\text{:`1`}$', for $0 \le j < 5$. (Letters that occur more than once in a word are listed only once.)

For example, one of the options chosen for the first solution in $(66)$ is '$A_3\ \text{`30:P 31:R 32:E 33:S 34:S P:1 R:1 E:1 S:1`}$'; it forces the options '$\#\text{`P P:1`}\ \#$', '$\#\text{`R R:1`}\ \#$', '$\#\text{`E E:1`}\ \#$', '$\#\text{`S S:1`}\ \#$' to be chosen too, thus contributing four to the number of chosen options that contain $\#$.

By the way, when Algorithm M is applied to these options, it's important to use the "nonsharp preference heuristic" discussed in exercise 10 and its answer. Otherwise the algorithm will foolishly make binary branches on the items $\#\text{`A`}, \dots, \#\text{`Z`}$, before trying out actual words. A 1000-way branch on $D_0$ is much better than a 2-way branch on $\#\text{`Q`}$, in this situation.

**\*A new dance step.** In order to implement multiplicity, we need to update the data structures in a new way. Suppose, for example, that there are five options available for some primary item $p$, and suppose they are represented in nodes $a$, $b$, $c$, $d$, and $e$. Then $p$'s vertical list of active options has the following links:
$$\begin{matrix}
x\text{:} & p & a & b & c & d & e \\
\text{ULINK}(x)\text{:} & e & p & a & b & c & d \\
\text{DLINK}(x)\text{:} & a & b & c & d & e & p
\end{matrix} \tag{68}$$
If the multiplicity of $p$ is $3$, there are $\binom{5}{3} = 10$ ways to choose three of the five options; but we do *not* want to make a 10-way branch! Instead, each branch of Algorithm M below chooses only the *first* of the options that will appear in the solution. Then it reduces the problem recursively; the reduced problem will have a shorter list for $p$, from which two further options should be selected. Since we must choose either $a$, $b$, or $c$ as the first option, the algorithm will therefore begin with a 3-way branch. For example, if $b$ is chosen to be first, the reduced problem will ask for two of options $\{c, d, e\}$ to be chosen eventually.

The algorithm will recursively find all solutions to that reduced problem. But it won't necessarily begin by branching again on the *same* item, $p$; some other item, $q$, might well have become more significant. For instance, the choice

<!-- [Vol. 4B | Book Page 96 | PDF Page 116] -->
<a id="page-96"></a>

of $b$ might have assigned color values that make $\text{LEN}(q) \le 1$. (The choice of $b$ might also have made $c$, $d$, and/or $e$ illegal.)

The main point is that, after we've chosen the first of three options for $p$ in the original problem, we have *not* "covered" $p$ as we did in Algorithms X and C. Item $p$ remains on an equal footing with all other active items of the reduced problem, so we need to modify $(68)$ accordingly.

The operation of reducing the problem by removing an option from an item list, in the presence of multiplicity, is called "tweaking" that option. For example, just after the algorithm has chosen $b$ as the first option for $p$, it will have tweaked both $a$ and $b$. This operation is deceptively simple:
$$\text{tweak}(x, p) \;=\; \left\{\begin{aligned}
&\text{$\text{hide}'(x)$ and set $d \leftarrow \text{DLINK}(x)$, $\text{DLINK}(p) \leftarrow d$,} \\
&\text{$\text{ULINK}(d) \leftarrow p$, $\text{LEN}(p) \leftarrow \text{LEN}(p) - 1$.}
\end{aligned}\right. \tag{69}$$
(See $(51)$. We will $\text{tweak}(x, p)$ only when $x = \text{DLINK}(p)$ and $p = \text{ULINK}(x)$.) Notice that tweaking $x$ does more than hiding $x$, but it does less than covering $p$.

Eventually the algorithm will have tried each of $a$, $b$, and $c$ as $p$'s first option, and it will want to backtrack and undo the tweaking. The actions $\text{tweak}(a, p)$, $\text{tweak}(b, p)$, $\text{tweak}(c, p)$ will have clobbered most of the original uplinks in $(68)$:
$$\begin{matrix}
x\text{:} & p & a & b & c & d & e \\
\text{ULINK}(x)\text{:} & e & p & p & p & p & d \\
\text{DLINK}(x)\text{:} & d & b & c & d & e & p
\end{matrix} \tag{70}$$
Unfortunately, this residual data isn't sufficient for us to restore the original state, because we've lost track of node $a$. But if we had recorded the value of $a$ when we began, we would be in good shape, because a pointer to node $a$ together with the `DLINK`s in $(70)$ would now lead us to node $b$, then to $c$, and then to $d$.

Therefore the algorithm maintains an array $\text{FT}[l]$, to remember the locations of the "first tweaks" that were made at every level $l$. And it adds a new dance step, "untweaking," to its repertoire of link manipulations:
$$\text{untweak}(l) \;=\; \left\{\begin{aligned}
&\text{Set $a \leftarrow \text{FT}[l]$, $p \leftarrow (a \le N\text{? } a\text{: } \text{TOP}(a))$, $x \leftarrow a$, $y \leftarrow p$;} \\
&\text{set $z \leftarrow \text{DLINK}(p)$, $\text{DLINK}(p) \leftarrow x$, $k \leftarrow 0$;} \\
&\text{while $x \ne z$, set $\text{ULINK}(x) \leftarrow y$ and $k \leftarrow k + 1$,} \\
&\qquad \text{$\text{unhide}'(x)$, and set $y \leftarrow x$, $x \leftarrow \text{DLINK}(x)$;} \\
&\text{finally set $\text{ULINK}(z) \leftarrow y$ and $\text{LEN}(p) \leftarrow \text{LEN}(p) + k$.}
\end{aligned}\right. \tag{71}$$
(See exercise 163. This computation relies on a surprising fact proved in exercise 2(a), namely that unhiding can safely be done in the same order as hiding.)

The same mechanism can be used when the specified multiplicity is an *interval* instead of a single number. For example, suppose item $p$ in the example above is required to occur in either 2, 3, or 4 options, not exactly 3. Then the first option chosen must be $a$, $b$, $c$, or $d$; and the reduced problem will ask $p$ to occur in either 1, 2, or 3 of the options that remain. Eventually the algorithm will resort to untweaking, after $a$, $b$, $c$, and $d$ have all been tweaked and explored.

Similarly, if $p$'s multiplicity has been specified to be either 0, 1, or 2, the algorithm below will tweak each of $a$ through $e$ in turn. It will also run through all solutions that omit *all* of $p$'s options, before finally untweaking and backtracking.

<!-- [Vol. 4B | Book Page 97 | PDF Page 117] -->
<a id="page-97"></a>

A special case arises, however, when $p$'s multiplicity has been specified to be either $0$ or $1$. In such cases we're not allowed to choose options $b$, $c$, $d$, or $e$ after option $a$ has been chosen. Therefore it's important to invoke $\text{cover}'(p)$, as in Algorithm C, instead of hiding one option at a time. (See $(50)$.) The individual options of $p$ are then tweaked, to remove them one by one from the active list; this tweaking uses the special operation $\text{tweak}'(x, p)$, which is like $\text{tweak}(x, p)$ in $(69)$ except that it omits the operation $\text{hide}'(x)$, because hiding was already done when $p$ was covered. Finally, the case of 0-or-1 multiplicity eventually concludes by invoking the routine $\text{untweak}'(l)$, which is like $\text{untweak}(l)$ in $(71)$ except that (i) it omits $\text{unhide}'(x)$, and (ii) it calls $\text{uncover}'(p)$ after restoring $\text{LEN}(p)$.

We're ready now to write Algorithm M, except that we need a way to represent the multiplicities in the data structures. For this purpose every primary item has two new fields, `SLACK` and `BOUND`. Suppose the desired multiplicity of $p$ is in the interval $[u \mathinner{\ldotp\ldotp} v]$, where $0 \le u \le v$ and $v \ne 0$; Algorithms X and C correspond to the case $u = v = 1$. Then we set
$$\text{SLACK}(p) \;\leftarrow\; v - u, \qquad \text{BOUND}(p) \;\leftarrow\; v \tag{72}$$
when the algorithm begins. The value of $\text{SLACK}(p)$ will never be changed. But $\text{BOUND}(p)$ will decrease dynamically, as we reduce the problem, so that we will never choose more options for $p$ than its current bound.

**Algorithm M** (*Covering with multiplicities and colors*). This algorithm visits all solutions to a given MCC problem, extending Algorithms X and C.

- **M1.** [Initialize.] Set the problem up in memory as in step C1 of Algorithm C, with the addition of multiplicity specifications $(72)$. Also set $N$ to the number of items, $N_1$ to the number of primary items, $Z$ to the last spacer address, and $l \leftarrow 0$.
- **M2.** [Enter level $l$.] If $\text{RLINK}(0) = 0$ (hence all items have been covered), visit the solution that is specified by $x_0 x_1 \dots x_{l-1}$ and go to M9. (See exercise 164.)
- **M3.** [Choose $i$.] At this point the items $i_1, \dots, i_t$ still need to be covered, where $i_1 = \text{RLINK}(0)$, $i_{j+1} = \text{RLINK}(i_j)$, $\text{RLINK}(i_t) = 0$. Choose one of them, and call it $i$. (The MRV heuristic of exercise 166 often works well in practice.) If the branching degree $\theta_i$ is zero (see exercise 166), go to M9.
- **M4.** [Prepare to branch on $i$.] Set $x_l \leftarrow \text{DLINK}(i)$ and $\text{BOUND}(i) \leftarrow \text{BOUND}(i) - 1$. If $\text{BOUND}(i)$ is now zero, cover item $i$ using $(50)$. If $\text{BOUND}(i) \ne 0$ or $\text{SLACK}(i) \ne 0$, set $\text{FT}[l] \leftarrow x_l$.
- **M5.** [Possibly tweak $x_l$.] If $\text{BOUND}(i) = \text{SLACK}(i) = 0$, go to M6 if $x_l \ne i$, to M8 if $x_l = i$. (That case is like Algorithm C.) Otherwise if $\text{LEN}(i) \le \text{BOUND}(i) - \text{SLACK}(i)$, go to M8 (list $i$ is too short). Otherwise if $x_l \ne i$, call $\text{tweak}(x_l, i)$ (see $(69)$), or $\text{tweak}'(x_l, i)$ if $\text{BOUND}(i) = 0$. Otherwise if $\text{BOUND}(i) \ne 0$, set $p \leftarrow \text{LLINK}(i)$, $q \leftarrow \text{RLINK}(i)$, $\text{RLINK}(p) \leftarrow q$, $\text{LLINK}(q) \leftarrow p$.
- **M6.** [Try $x_l$.] If $x_l \ne i$, set $p \leftarrow x_l + 1$, and do the following while $p \ne x_l$: Set $j \leftarrow \text{TOP}(p)$; if $j \le 0$, set $p \leftarrow \text{ULINK}(p)$; otherwise if $j \le N_1$, set $\text{BOUND}(j) \leftarrow \text{BOUND}(j) - 1$, $p \leftarrow p + 1$, and $\text{cover}'(j)$ if $\text{BOUND}(j)$ is now $0$;
