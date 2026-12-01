<!-- [Vol. 3 | Book Page 288 | PDF Page 299] -->

### \*5.4.3. The Cascade Merge

Another basic pattern, called the "cascade merge," was actually discovered before polyphase [B. K. Betz and W. C. Carter, *ACM National Conf.* **14** (1959), Paper 14]. This approach is illustrated for six tapes and $190$ initial runs in the following table, using the notation developed in Section 5.4.2:

| | T1 | T2 | T3 | T4 | T5 | T6 | Initial runs processed |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Pass 1 | $1^{55}$ | $1^{50}$ | $1^{41}$ | $1^{29}$ | $1^{15}$ | — | $190$ |
| Pass 2 | — | $*1^5$ | $2^9$ | $3^{12}$ | $4^{14}$ | $5^{15}$ | $190$ |
| Pass 3 | $15^5$ | $14^4$ | $12^3$ | $9^2$ | $*5^1$ | — | $190$ |
| Pass 4 | — | $*15^1$ | $29^1$ | $41^1$ | $50^1$ | $55^1$ | $190$ |
| Pass 5 | $190^1$ | — | — | — | — | — | $190$ |

A cascade merge, like polyphase, starts out with a "perfect distribution" of runs on tapes, although the rule for perfect distributions is somewhat different from those in Section 5.4.2. Each line in the table represents a complete pass over *all* the data. Pass 2, for example, is obtained by doing a five-way merge from $\{\text{T1}, \text{T2}, \text{T3}, \text{T4}, \text{T5}\}$ to T6, until T5 is empty (this puts $15$ runs of relative length $5$ on T6), then a four-way merge from $\{\text{T1}, \text{T2}, \text{T3}, \text{T4}\}$ to T5, then a three-way merge to T4, a two-way merge to T3, and finally a one-way merge (a copying operation) from T1 to T2. Pass 3 is obtained in the same way, first doing a five-way merge until one tape becomes empty, then a four-way merge, and so on. (Perhaps the present section of this book should be numbered 5.4.3.2.1 instead of 5.4.3!)

It is clear that the copying operations are unnecessary, and they could be omitted. Actually, however, in the six-tape case this copying takes only a small percentage of the total time. The items marked with an asterisk in the table above are those that were simply copied; only $25$ of the $950$ runs processed are of this type. Most of the time is devoted to five-way and four-way merging.

**Table 1**
APPROXIMATE BEHAVIOR OF CASCADE MERGE SORTING

| Tapes | Passes (with copying) | Passes (without copying) | Growth ratio |
| :---: | :---: | :---: | :---: |
| $3$ | $2.078\ln S + 0.672$ | $1.504\ln S + 0.992$ | $1.6180340$ |
| $4$ | $1.235\ln S + 0.754$ | $1.102\ln S + 0.820$ | $2.2469796$ |
| $5$ | $0.946\ln S + 0.796$ | $0.897\ln S + 0.800$ | $2.8793852$ |
| $6$ | $0.796\ln S + 0.821$ | $0.773\ln S + 0.808$ | $3.5133371$ |
| $7$ | $0.703\ln S + 0.839$ | $0.691\ln S + 0.822$ | $4.1481149$ |
| $8$ | $0.639\ln S + 0.852$ | $0.632\ln S + 0.834$ | $4.7833861$ |
| $9$ | $0.592\ln S + 0.861$ | $0.587\ln S + 0.845$ | $5.4189757$ |
| $10$ | $0.555\ln S + 0.869$ | $0.552\ln S + 0.854$ | $6.0547828$ |
| $20$ | $0.397\ln S + 0.905$ | $0.397\ln S + 0.901$ | $12.4174426$ |

At first it may seem that the cascade pattern is a rather poor choice, by comparison with polyphase, since standard polyphase uses $(T - 1)$-way merging

<!-- [Vol. 3 | Book Page 289 | PDF Page 300] -->

throughout while the cascade uses $(T - 1)$-way, $(T - 2)$-way, $(T - 3)$-way, etc. But in fact it is asymptotically *better* than polyphase, on six or more tapes! As we have observed in Section 5.4.2, a high order of merge is not a guarantee of efficiency. Table 1 shows the performance characteristics of cascade merge, by analogy with the similar tables in Section 5.4.2.

The "perfect distributions" for a cascade merge are easily derived by working backwards from the final state $(1, 0, \dots, 0)$. With six tapes, they are

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} \\[4pt]
0 & 1 & 0 & 0 & 0 & 0 \\
1 & 1 & 1 & 1 & 1 & 1 \\
2 & 5 & 4 & 3 & 2 & 1 \\
3 & 15 & 14 & 12 & 9 & 5 \\
4 & 55 & 50 & 41 & 29 & 15 \\
5 & 190 & 175 & 146 & 105 & 55 \\
\multicolumn{6}{c}{\dotfill} \\
n & a_n & b_n & c_n & d_n & e_n \\
n + 1 & a_n + b_n + c_n + d_n + e_n & a_n + b_n + c_n + d_n & a_n + b_n + c_n & a_n + b_n & a_n
\end{array} \tag{1}$$

It is interesting to note that the relative magnitudes of these numbers appear also in the diagonals of a regular $(2T - 1)$-sided polygon. For example, the five diagonals in the hendecagon of Fig. 73 have relative lengths very nearly equal to $190$, $175$, $146$, $105$, and $55$! We shall prove this remarkable fact later in this section, and we shall also see that the relative amount of time spent in $(T - 1)$-way merging, $(T - 2)$-way merging, $\dots$, $1$-way merging is approximately proportional to the *squares* of the lengths of these diagonals.

![Fig. 73. Geometrical interpretation of cascade numbers.](../../assets/vol3/fig73_cascade_numbers_polygon.png)

**Fig. 73.** Geometrical interpretation of cascade numbers.

**Initial distribution of runs.** When the actual number of initial runs isn't perfect, we can insert dummy runs as usual. A superficial analysis of this situation would indicate that the method of dummy run assignment is immaterial,

<!-- [Vol. 3 | Book Page 290 | PDF Page 301] -->

![Fig. 74. Efficiency of cascade merge with the distribution of Algorithm D.](../../assets/vol3/fig74_cascade_efficiency.png)

**Fig. 74.** Efficiency of cascade merge with the distribution of Algorithm D.

since cascade merging operates by complete passes; if we have $190$ initial runs, each record is processed five times as in the example above, but if there are $191$ we must apparently go up a level so that every record is processed six times. Fortunately this abrupt change is not actually necessary; David E. Ferguson has found a way to distribute initial runs so that many of the operations during the first merge pass reduce to copying the contents of a tape. When such copying relations are bypassed (by simply changing "logical" tape unit numbers relative to the "physical" numbers as in Algorithm 5.4.2D), we obtain a relatively smooth transition from level to level, as shown in Fig. 74.

Suppose that $(a, b, c, d, e)$ is a perfect distribution, where $a \ge b \ge c \ge d \ge e$. By redefining the correspondence between logical and physical tape units, we can imagine that the distribution is actually $(e, d, c, b, a)$, with $a$ runs on T5, $b$ on T4, etc. The next perfect distribution is $(a + b + c + d + e, a + b + c + d, a + b + c, a + b, a)$; and if the input is exhausted before we reach this next level, let us assume that the tapes contain, respectively, $(D_1, D_2, D_3, D_4, D_5)$ dummy runs, where
$$\begin{gathered}
D_1 \le a + b + c + d, \quad D_2 \le a + b + c, \quad D_3 \le a + b, \quad D_4 \le a, \quad D_5 = 0; \\
D_1 \ge D_2 \ge D_3 \ge D_4 \ge D_5.
\end{gathered} \tag{2}$$

<!-- [Vol. 3 | Book Page 291 | PDF Page 302] -->

We are free to imagine that the dummy runs appear in any convenient place on the tapes. The first merge pass is supposed to produce $a$ runs by five-way merging, then $b$ by four-way merging, etc., and our goal is to arrange the dummies so as to replace merging by copying. It is convenient to do the first merge pass as follows:

**1.** If $D_4 = a$, subtract $a$ from each of $D_1, D_2, D_3, D_4$ and pretend that T5 is the result of the merge. If $D_4 < a$, merge $a$ runs from tapes T1 through T5, using the minimum possible number of dummies on tapes T1 through T5 so that the new values of $D_1, D_2, D_3, D_4$ will satisfy
$$\begin{gathered}
D_1 \le b + c + d, \quad D_2 \le b + c, \quad D_3 \le b, \quad D_4 = 0; \\
D_1 \ge D_2 \ge D_3 \ge D_4.
\end{gathered} \tag{3}$$
Thus, if $D_2$ was originally $\le b + c$, we use no dummies from it at this step, while if $b + c < D_2 \le a + b + c$ we use exactly $D_2 - b - c$ of them.

**2.** (This step is similar to step 1, but "shifted.") If $D_3 = b$, subtract $b$ from each of $D_1, D_2, D_3$ and pretend that T4 is the result of the merge. If $D_3 < b$, merge $b$ runs from tapes T1 through T4, reducing the number of dummies if necessary in order to make
$$D_1 \le b + c, \quad D_2 \le b, \quad D_3 = 0; \qquad D_1 \ge D_2 \ge D_3.$$

**3.** And so on.

**Table 2**
EXAMPLE OF CASCADE DISTRIBUTION STEPS

| | Add to T1 | Add to T2 | Add to T3 | Add to T4 | Add to T5 | "Amount saved" |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Step (1,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 14 + 12 + 5$ |
| Step (2,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $15 + 14 + 9 + 5$ |
| Step (2,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 14 + 5$ |
| Step (3,3) | $2$ | $2$ | $14$ | $0$ | $0$ | $15 + 12 + 5$ |
| Step (3,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $15 + 9 + 5$ |
| Step (3,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $15 + 5$ |
| Step (4,4) | $1$ | $1$ | $1$ | $15$ | $0$ | $14 + 5$ |
| Step (4,3) | $2$ | $2$ | $14$ | $0$ | $0$ | $12 + 5$ |
| Step (4,2) | $3$ | $12$ | $0$ | $0$ | $0$ | $9 + 5$ |
| Step (4,1) | $9$ | $0$ | $0$ | $0$ | $0$ | $5$ |

Ferguson's method of distributing runs to tapes can be illustrated by considering the process of going from level 3 to level 4 in (1). Assume that "logical" tapes $(\text{T1}, \dots, \text{T5})$ contain respectively $(5, 9, 12, 14, 15)$ runs and that we want eventually to bring this up to $(55, 50, 41, 29, 15)$. The procedure can be summarized as shown in Table 2. We first put nine runs on T1, then $(3, 12)$ on T1 and T2, etc. If the input becomes exhausted during, say, Step (3,2), then the "amount saved" is $15 + 9 + 5$, meaning that the five-way merge of $15$ runs, the two-way merge of $9$ runs, and the one-way merge of $5$ runs are avoided by the dummy run assignment. In other words, $15 + 9 + 5$ of the runs present at level 3 are not processed during the first merge phase.

<!-- [Vol. 3 | Book Page 292 | PDF Page 303] -->

The following algorithm defines the process in detail.

**Algorithm C** (*Cascade merge sorting with special distribution*). This algorithm takes initial runs and disperses them to tapes, one run at a time, until the supply of initial runs is exhausted. Then it specifies how the tapes are to be merged, assuming that there are $T \ge 3$ available tape units, using at most $(T - 1)$-way merging and avoiding unnecessary one-way merging. Tape $T$ may be used to hold the input, since it does not receive any initial runs. The following tables are maintained:
- `A`[$j$], $1 \le j \le T$: The perfect cascade distribution we have most recently reached.
- `AA`[$j$], $1 \le j \le T$: The perfect cascade distribution we are striving for.
- `D`[$j$], $1 \le j \le T$: Number of dummy runs assumed to be present on logical tape unit number $j$.
- `M`[$j$], $1 \le j < T$: Maximum number of dummy runs desired on logical tape unit number $j$.
- `TAPE`[$j$], $1 \le j \le T$: Number of the physical tape unit corresponding to logical tape unit number $j$.

- **C1.** [Initialize.] Set $\text{A}[k] \leftarrow \text{AA}[k] \leftarrow \text{D}[k] \leftarrow 0$ for $2 \le k \le T$; and set $\text{A}[1] \leftarrow 0$, $\text{AA}[1] \leftarrow 1$, $\text{D}[1] \leftarrow 1$. Set $\text{TAPE}[k] \leftarrow k$ for $1 \le k \le T$. Finally set $i \leftarrow T - 2$, $j \leftarrow 1$, $k \leftarrow 1$, $l \leftarrow 0$, $m \leftarrow 1$, and go to step C5. (This maneuvering is one way to get everything started, by jumping right into the inner loop with appropriate settings of the control variables.)
- **C2.** [Begin new level.] (We have just reached a perfect distribution, and since there is more input we must get ready for the next level.) Increase $l$ by $1$. Set $\text{A}[k] \leftarrow \text{AA}[k]$, for $1 \le k \le T$; then set $\text{AA}[T - k] \leftarrow \text{AA}[T - k + 1] + \text{A}[k]$, for $k = 1, 2, \dots, T - 1$ in this order. Set $(\text{TAPE}[1], \dots, \text{TAPE}[T - 1]) \leftarrow (\text{TAPE}[T - 1], \dots, \text{TAPE}[1])$, and set $\text{D}[k] \leftarrow \text{AA}[k + 1]$ for $1 \le k < T$. Finally set $i \leftarrow 1$.
- **C3.** [Begin $i$th sublevel.] Set $j \leftarrow i$. (The variables $i$ and $j$ represent "Step $(i, j)$" in the example shown in Table 2.)
- **C4.** [Begin Step $(i, j)$.] Set $k \leftarrow j$ and $m \leftarrow \text{A}[T - j - 1]$. If $m = 0$ and $i = j$, set $i \leftarrow T - 2$ and return to C3; if $m = 0$ and $i \ne j$, return to C2. (Variable $m$ represents the number of runs to be written onto $\text{TAPE}[k]$; $m = 0$ occurs only when $l = 1$.)
- **C5.** [Input to $\text{TAPE}[k]$.] Write one run on tape number $\text{TAPE}[k]$, and decrease $\text{D}[k]$ by $1$. Then if the input is exhausted, rewind all the tapes and go to step C7.
- **C6.** [Advance.] Decrease $m$ by $1$. If $m > 0$, return to C5. Otherwise decrease $k$ by $1$; if $k > 0$, set $m \leftarrow \text{A}[T - j - 1] - \text{A}[T - j]$ and return to C5 if $m > 0$. Otherwise decrease $j$ by $1$; if $j > 0$, go to C4. Otherwise increase $i$ by $1$; if $i < T - 1$, return to C3. Otherwise go to C2.

<!-- [Vol. 3 | Book Page 293 | PDF Page 304] -->

![Fig. 75. The cascade merge, with special distribution.](../../assets/vol3/fig75_cascade_merge_flowchart.png)

**Fig. 75.** The cascade merge, with special distribution.

- **C7.** [Prepare to merge.] (At this point the initial distribution is complete, and the `AA`, `D`, and `TAPE` tables describe the present states of the tapes.) Set $\text{M}[k] \leftarrow \text{AA}[k + 1]$ for $1 \le k < T$, and set $\text{FIRST} \leftarrow 1$. (Variable `FIRST` is nonzero only during the first merge pass.)
- **C8.** [Cascade.] If $l = 0$, stop; sorting is complete and the output is on $\text{TAPE}[1]$. Otherwise, for $p = T - 1, T - 2, \dots, 1$, in this order, do a $p$-way merge from $\text{TAPE}[1], \dots, \text{TAPE}[p]$ to $\text{TAPE}[p + 1]$ as follows:

  If $p = 1$, simulate the one-way merge by simply rewinding $\text{TAPE}[2]$, then interchanging $\text{TAPE}[1] \leftrightarrow \text{TAPE}[2]$.

  Otherwise if $\text{FIRST} = 1$ and $\text{D}[p - 1] = \text{M}[p - 1]$, simulate the $p$-way merge by simply interchanging $\text{TAPE}[p] \leftrightarrow \text{TAPE}[p + 1]$, rewinding $\text{TAPE}[p]$, and subtracting $\text{M}[p - 1]$ from each of $\text{D}[1], \dots, \text{D}[p - 1], \text{M}[1], \dots, \text{M}[p - 1]$.

  Otherwise, subtract $\text{M}[p - 1]$ from each of $\text{M}[1], \dots, \text{M}[p - 1]$. Then merge one run from each $\text{TAPE}[j]$ such that $1 \le j \le p$ and $\text{D}[j] \le \text{M}[j]$; subtract one from each $\text{D}[j]$ such that $1 \le j \le p$ and $\text{D}[j] > \text{M}[j]$; and put the output run on $\text{TAPE}[p + 1]$. Continue doing this until $\text{TAPE}[p]$ is empty. Then rewind $\text{TAPE}[p]$ and $\text{TAPE}[p + 1]$.
- **C9.** [Down a level.] Decrease $l$ by $1$, set $\text{FIRST} \leftarrow 0$, and set $(\text{TAPE}[1], \dots, \text{TAPE}[T]) \leftarrow (\text{TAPE}[T], \dots, \text{TAPE}[1])$. (At this point all `D`'s and `M`'s are zero and will remain so.) Return to C8. $\blacksquare$

Steps C1–C6 of this algorithm do the distribution, and steps C7–C9 do the merging; the two parts are fairly independent of each other, and it would be possible to store $\text{M}[k]$ and $\text{AA}[k + 1]$ in the same memory locations.

<!-- [Vol. 3 | Book Page 294 | PDF Page 305] -->

**Analysis of cascade merging.** The cascade merge is somewhat harder to analyze than polyphase, but the analysis is especially interesting because so many remarkable formulas are present. Readers who enjoy discrete mathematics are urged to study the cascade distribution for themselves, *before reading further*, since the numbers have extraordinary properties that are a pleasure to discover. We shall discuss here one of the many ways to approach the analysis, emphasizing the way in which the results might be discovered.

For convenience, let us consider the six-tape case, looking for formulas that generalize to all $T$. Relations (1) lead to the first basic pattern:
$$\begin{aligned}
a_n &= a_n &&= \binom{0}{0}a_n, \\
b_n &= a_n - e_{n-1} \\
    &= a_n - a_{n-2} &&= \binom{1}{0}a_n - \binom{2}{2}a_{n-2}, \\
c_n &= b_n - d_{n-1} \\
    &= b_n - a_{n-2} - b_{n-2} &&= \binom{2}{0}a_n - \binom{3}{2}a_{n-2} + \binom{4}{4}a_{n-4}, \\
d_n &= c_n - e_{n-1} \\
    &= c_n - a_{n-2} - b_{n-2} - c_{n-2} &&= \binom{3}{0}a_n - \binom{4}{2}a_{n-2} + \binom{5}{4}a_{n-4} - \binom{6}{6}a_{n-6}, \\
e_n &= d_n - b_{n-1} \\
    &= d_n - a_{n-2} - b_{n-2} - c_{n-2} - d_{n-2} &&= \binom{4}{0}a_n - \binom{5}{2}a_{n-2} + \binom{6}{4}a_{n-4} - \binom{7}{6}a_{n-6} + \binom{8}{8}a_{n-8}.
\end{aligned} \tag{4}$$
Let $A(z) = \sum_{n \ge 0} a_n z^n, \dots, E(z) = \sum_{n \ge 0} e_n z^n$, and define the polynomials
$$\begin{aligned}
q_m(z) &= \binom{m}{0} - \binom{m+1}{2}z^2 + \binom{m+2}{4}z^4 - \dots \\
&= \sum_k \binom{m+k}{2k}(-1)^k z^{2k} = \sum_{k=0}^m \binom{2m-k}{k}(-1)^{m-k}z^{2m-2k}.
\end{aligned} \tag{5}$$

The result of (4) can be summarized by saying that the generating functions $B(z) - q_1(z)A(z)$, $C(z) - q_2(z)A(z)$, $D(z) - q_3(z)A(z)$, and $E(z) - q_4(z)A(z)$ reduce to finite sums, corresponding to the values of $a_{-1}, a_{-2}, a_{-3}, \dots$ that appear in (4) for small $n$ but do not appear in $A(z)$. In order to supply appropriate boundary conditions, let us run the recurrence backwards to negative levels, through level $-8$:
$$\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r}
n & a_n & b_n & c_n & d_n & e_n \\[3pt]
0 & 1 & 0 & 0 & 0 & 0 \\
-1 & 0 & 0 & 0 & 0 & 1 \\
-2 & 1 & -1 & 0 & 0 & 0 \\
-3 & 0 & 0 & 0 & -1 & 2 \\
-4 & 2 & -3 & 1 & 0 & 0 \\
-5 & 0 & 0 & 1 & -4 & 5 \\
-6 & 5 & -9 & 5 & -1 & 0 \\
-7 & 0 & -1 & 6 & -14 & 14 \\
-8 & 14 & -28 & 20 & -7 & 1
\end{array}$$

<!-- [Vol. 3 | Book Page 295 | PDF Page 306] -->

(On seven tapes the table would be similar, with entries for odd $n$ shifted right one column.) The sequence $a_0, a_{-2}, a_{-4}, \dots = 1, 1, 2, 5, 14, \dots$ is a dead giveaway for computer scientists, since it occurs in connection with so many recursive algorithms (see, for example, exercise 2.2.1–4 and Eq. 2.3.4.4–(14)); therefore we conjecture that in the $T$-tape case
$$\begin{aligned}
a_{-2n} &= \binom{2n}{n}\frac{1}{n+1}, \qquad \text{for } 0 \le n \le T - 2; \\
a_{-2n-1} &= 0, \qquad\qquad\qquad\,\text{for } 0 \le n \le T - 3.
\end{aligned} \tag{6}$$
To verify that this choice is correct, it suffices to show that (6) and (4) yield the correct results for levels $0$ and $1$. On level $1$ this is obvious, and on level $0$ we have to verify that
$$\begin{aligned}
\binom{m}{0}a_0 - \binom{m+1}{2}a_{-2} &+ \binom{m+2}{4}a_{-4} - \binom{m+3}{6}a_{-6} + \dots \\
&= \sum_{k \ge 0} \binom{m+k}{2k}\binom{2k}{k}\frac{(-1)^k}{k+1} = \delta_{m0}
\end{aligned} \tag{7}$$
for $0 \le m \le T - 2$. Fortunately this sum can be evaluated by standard techniques; it is, in fact, Example 2 in Section 1.2.6.

Now we can compute the coefficients of $B(z) - q_1(z)A(z)$, etc. For example, consider the coefficient of $z^{2m}$ in $D(z) - q_3(z)A(z)$: It is
$$\begin{aligned}
\sum_{k \ge 0} \binom{3+m+k}{2m+2k}(-1)^{m+k}a_{-2k} &= \sum_{k \ge 0} \binom{3+m+k}{2m+2k}\binom{2k}{k}\frac{(-1)^{m+k}}{k+1} \\
&= (-1)^m \left(\binom{2+m}{2m-1} - \binom{3+m}{2m}\right) \\
&= (-1)^{m+1}\binom{2+m}{2m},
\end{aligned}$$
by the result of Example 3 in Section 1.2.6. Therefore we have deduced that
$$\begin{aligned}
A(z) &= q_0(z)A(z), \\
B(z) &= q_1(z)A(z) - q_0(z), & C(z) &= q_2(z)A(z) - q_1(z), \\
D(z) &= q_3(z)A(z) - q_2(z), & E(z) &= q_4(z)A(z) - q_3(z).
\end{aligned} \tag{8}$$
Furthermore we have $e_{n+1} = a_n$; hence $zA(z) = E(z)$, and
$$A(z) = q_3(z)/\bigl(q_4(z) - z\bigr). \tag{9}$$

The generating functions have now been derived in terms of the $q$ polynomials, and so we want to understand the $q$'s better. Exercise 1.2.9–15 is useful in this regard, since it gives us a closed form that may be written
$$q_m(z) = \frac{\bigl((\sqrt{4-z^2} + iz)/2\bigr)^{2m+1} + \bigl((\sqrt{4-z^2} - iz)/2\bigr)^{2m+1}}{\sqrt{4-z^2}}. \tag{10}$$

<!-- [Vol. 3 | Book Page 296 | PDF Page 307] -->

Everything simplifies if we now set $z = 2\sin\theta$:
$$q_m(2\sin\theta) = \frac{(\cos\theta + i\sin\theta)^{2m+1} + (\cos\theta - i\sin\theta)^{2m+1}}{2\cos\theta} = \frac{\cos(2m+1)\theta}{\cos\theta}. \tag{11}$$
(This coincidence leads us to suspect that the polynomial $q_m(z)$ is well known in mathematics; and indeed, a glance at appropriate tables will show that $q_m(z)$ is essentially a Chebyshev polynomial of the second kind, namely $(-1)^m U_{2m}(z/2)$ in conventional notation.)

We can now determine the roots of the denominator in (9): The equation $q_4(2\sin\theta) = 2\sin\theta$ reduces to
$$\cos 9\theta = 2\sin\theta\cos\theta = \sin 2\theta.$$
We can obtain solutions to this relation whenever $\pm 9\theta = 2\theta + (2n - \frac{1}{2})\pi$; and all such $\theta$ yield roots of the denominator in (9) provided that $\cos\theta \ne 0$. (When $\cos\theta = 0$, $q_m(\pm 2) = (2m + 1)$ is never equal to $\pm 2$.) The following eight distinct roots for $q_4(z) - z = 0$ are therefore obtained:
$$2\sin\frac{-5}{14}\pi, \; 2\sin\frac{-1}{14}\pi, \; 2\sin\frac{3}{14}\pi; \; 2\sin\frac{-7}{22}\pi, \; 2\sin\frac{-3}{22}\pi, \; 2\sin\frac{1}{22}\pi, \; 2\sin\frac{5}{22}\pi, \; 2\sin\frac{9}{22}\pi.$$
Since $q_4(z)$ is a polynomial of degree $8$, this accounts for all the roots. The first three of these values make $q_3(z) = 0$, so $q_3(z)$ and $q_4(z) - z$ have a polynomial of degree three as a common factor. The other five roots govern the asymptotic behavior of the coefficients of $A(z)$, if we expand (9) in partial fractions.

Considering the general $T$-tape case, let $\theta_k = (4k + 1)\pi/(4T - 2)$. The generating function $A(z)$ for the $T$-tape cascade distribution numbers takes the form
$$\frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \frac{\cos^2\theta_k}{1 - z/(2\sin\theta_k)} \tag{12}$$
(see exercise 8); hence
$$a_n = \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos^2\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n. \tag{13}$$
Eqs. (8) now lead to the similar formulas
$$\begin{aligned}
b_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 3\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n, \\
c_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 5\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n, \\
d_n &= \frac{4}{2T - 1} \sum_{-T/2 < k < \lfloor T/2 \rfloor} \cos\theta_k \cos 7\theta_k \left(\frac{1}{2\sin\theta_k}\right)^n,
\end{aligned} \tag{14}$$
and so on. Exercise 9 shows that these equations hold for all $n \ge 0$, not only for large $n$. In each sum the term for $k = 0$ dominates all the others, especially

<!-- [Vol. 3 | Book Page 297 | PDF Page 308] -->

when $n$ is reasonably large; therefore the "growth ratio" is
$$\frac{1}{2\sin\theta_0} = \frac{2}{\pi}T - \frac{1}{\pi} + \frac{\pi}{48T} + O(T^{-2}). \tag{15}$$

Cascade sorting was first analyzed by W. C. Carter [*Proc. IFIP Congress* (1962), 62–66], who obtained numerical results for small $T$, and by David E. Ferguson [see *CACM* **7** (1964), 297], who discovered the first two terms in the asymptotic behavior (15) of the growth ratio. During the summer of 1964, R. W. Floyd discovered the explicit form $1/(2\sin\theta_0)$ of the growth ratio, so that exact formulas could be used for all $T$. An intensive analysis of the cascade numbers was independently carried out by G. N. Raney [*Canadian J. Math.* **18** (1966), 332–349], who came across them in quite another way having nothing to do with sorting. Raney observed the "ratio of diagonals" principle of Fig. 73, and derived many other interesting properties of the numbers. Floyd and Raney used matrix manipulations in their proofs (see exercise 6).

**Modifications of cascade sorting.** If one more tape is added, it is possible to overlap nearly all of the rewind time during a cascade sort. For example, we can merge T1–T5 to T7, then T1–T4 to T6, then T1–T3 to T5 (which by now is rewound), then T1–T2 to T4, and the next pass can begin when the comparatively short data on T4 has been rewound. The efficiency of this process can be predicted from the analysis of cascading. (See Section 5.4.6 for further information.)

A "compromise merge" scheme, which includes both polyphase and cascade as special cases, was suggested by D. E. Knuth in *CACM* **6** (1963), 585–587. Each phase consists of $(T - 1)$-way, $(T - 2)$-way, $\dots$, $P$-way merges, where $P$ is any fixed number between $1$ and $T - 1$. When $P = T - 1$, this is polyphase, and when $P = 1$ it is pure cascade; when $P = 2$ it is cascade without copy phases. Analyses of this scheme have been made by C. E. Radke [*IBM Systems J.* **5** (1966), 226–247] and by W. H. Burge [*Proc. IFIP Congress* (1971), **1**, 454–459]. Burge found the generating function $\sum T_n(x)z^n$ for each $(P, T)$ compromise merge, generalizing Eq. 5.4.2–(16); he showed that the best value of $P$, from the standpoint of fewest initial runs processed as a function of $S$ as $S \to \infty$ (using a straightforward distribution scheme and ignoring rewind time), is respectively $(2, 3, 3, 4, 4, 4, 3, 3, 4)$ for $T = (3, 4, 5, 6, 7, 8, 9, 10, 11)$. These values of $P$ lean more towards cascade than polyphase as $T$ increases; and it turns out that the compromise merge is never substantially better than cascade itself. On the other hand, with an optimum choice of levels and optimum distribution of dummy runs, as described in Section 5.4.2, pure polyphase seems to be best of all the compromise merges; unfortunately the optimum distribution is comparatively difficult to implement.

Th. L. Johnsen [*BIT* **6** (1966), 129–143] has studied a combination of balanced and polyphase merging; a rewind-overlap variation of balanced merging has been proposed by M. A. Goetz [*Digital Computer User's Handbook*, edited by M. Klerer and G. A. Korn (New York: McGraw–Hill, 1967), 1.311–1.312]; and many other hybrid schemes can be imagined.

<!-- [Vol. 3 | Book Page 298 | PDF Page 309] -->

### EXERCISES

**1.** $[10]$ Using Table 1, compare cascade merging with the tape-splitting version of polyphase described in Section 5.4.2. Which is better? (Ignore rewind time.)

**2.** $► [22]$ Compare cascade sorting on three tapes, using Algorithm C, to polyphase sorting on three tapes, using Algorithm 5.4.2D. What similarities and differences can you find?

**3.** $[23]$ Prepare a table that shows what happens when $100$ initial runs are sorted on six tapes using Algorithm C.

**4.** $[M20]$ (G. N. Raney.) An "$n$th level cascade distribution" is a multiset defined as follows (in the case of six tapes): $\{1, 0, 0, 0, 0\}$ is a $0$th level cascade distribution; and if $\{a, b, c, d, e\}$ is an $n$th level cascade distribution, $\{a + b + c + d + e, a + b + c + d, a + b + c, a + b, a\}$ is an $(n + 1)$st level cascade distribution. (A multiset is unordered, hence up to $5!$ different $(n + 1)$st level distributions can be formed from a single $n$th level distribution.)
- **a)** Prove that *any* multiset $\{a, b, c, d, e\}$ of relatively prime integers is an $n$th level cascade distribution, for some $n$.
- **b)** Prove that the distribution defined for cascade sorting is *optimum*, in the sense that, if $\{a, b, c, d, e\}$ is any $n$th level distribution with $a \ge b \ge c \ge d \ge e$, we have $a \le a_n$, $b \le b_n$, $c \le c_n$, $d \le d_n$, $e \le e_n$, where $(a_n, b_n, c_n, d_n, e_n)$ is the distribution defined in (1).

**5.** $► [20]$ Prove that the cascade numbers defined in (1) satisfy the law
$$a_k a_{n-k} + b_k b_{n-k} + c_k c_{n-k} + d_k d_{n-k} + e_k e_{n-k} = a_n, \qquad \text{for } 0 \le k \le n.$$
[*Hint:* Interpret this relation by considering how many runs of various lengths are output during the $k$th pass of a complete cascade sort.]

**6.** $[M20]$ Find a $5 \times 5$ matrix $Q$ such that the first row of $Q^n$ contains the six-tape cascade numbers $a_n\,b_n\,c_n\,d_n\,e_n$ for all $n \ge 0$.

**7.** $[M20]$ Given that cascade merge is being applied to a perfect distribution of $a_n$ initial runs, find a formula for the amount of processing saved when one-way merging is suppressed.

**8.** $[HM23]$ Derive (12).

**9.** $[HM26]$ Derive (14).

**10.** $► [M28]$ Instead of using the pattern (4) to begin the study of the cascade numbers, start with the identities
$$\begin{aligned}
e_n &= a_{n-1} &&= \binom{1}{1}a_{n-1}, \\
d_n &= 2a_{n-1} - e_{n-2} &&= \binom{2}{1}a_{n-1} - \binom{3}{3}a_{n-3}, \\
c_n &= 3a_{n-1} - d_{n-2} - 2e_{n-2} &&= \binom{3}{1}a_{n-1} - \binom{4}{3}a_{n-3} - \binom{5}{5}a_{n-5},
\end{aligned}$$
etc. Letting
$$r_m(z) = \binom{m}{1}z - \binom{m+1}{3}z^3 + \binom{m+2}{5}z^5 - \dots,$$
express $A(z)$, $B(z)$, etc. in terms of these $r$ polynomials.

**11.** $[M38]$ Let
$$f_m(z) = \sum_{k=0}^m \binom{\lfloor (m+k)/2 \rfloor}{k}(-1)^{\lceil k/2 \rceil}z^k.$$

<!-- [Vol. 3 | Book Page 299 | PDF Page 310] -->

Prove that the generating function $A(z)$ for the $T$-tape cascade numbers is equal to $f_{T-3}(z)/f_{T-1}(z)$, where the numerator and denominator in this expression have no common factor.

**12.** $[M40]$ Prove that Ferguson's distribution scheme is optimum, in the sense that no method of placing the dummy runs, satisfying (2), will cause fewer initial runs to be processed during the first pass, *provided* that the strategy of steps C7–C9 is used during this pass.

**13.** $[40]$ The text suggests overlapping most of the rewind time, by adding an extra tape. Explore this idea. (For example, the text's scheme involves waiting for T4 to rewind; would it be better to omit T4 from the first merge phase of the next pass?)
