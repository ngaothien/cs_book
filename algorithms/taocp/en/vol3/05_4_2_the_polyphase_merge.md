<!-- [Vol. 3 | Book Page 267 | PDF Page 278] -->

## \*5.4.2. The Polyphase Merge

Now that we have seen how initial runs can be built up, we shall consider various patterns that can be used to distribute them onto tapes and to merge them together until only a single run remains.

Let us begin by assuming that there are three tape units, T1, T2, and T3, available; the technique of "balanced merging," described near the beginning of Section 5.4, can be used with $P = 2$ and $T = 3$, when it takes the following form:

- **B1.** Distribute initial runs alternately on tapes T1 and T2.
- **B2.** Merge runs from T1 and T2 onto T3; then stop if T3 contains only one run.
- **B3.** Copy the runs of T3 alternately onto T1 and T2, then return to B2. $\blacksquare$

If the initial distribution pass produces $S$ runs, the first merge pass will produce $\lceil S/2 \rceil$ runs on T3, the second will produce $\lceil S/4 \rceil$, etc. Thus if, say, $17 \le S \le 32$, we will have $1$ distribution pass, $5$ merge passes, and $4$ copy passes; in general, if $S > 1$, the number of passes over all the data is $2\lceil \lg S \rceil$.

The copying passes in this procedure are undesirable, since they do not reduce the number of runs. Half of the copying can be avoided if we use a *two-phase* procedure:

- **A1.** Distribute initial runs alternately on tapes T1 and T2.
- **A2.** Merge runs from T1 and T2 onto T3; then stop if T3 contains only one run.
- **A3.** Copy *half* of the runs from T3 onto T1.
- **A4.** Merge runs from T1 and T3 onto T2; then stop if T2 contains only one run.
- **A5.** Copy *half* of the runs from T2 onto T1. Return to A2. $\blacksquare$

<!-- [Vol. 3 | Book Page 268 | PDF Page 279] -->
The number of passes over the data has been reduced to $\frac{3}{2}\lceil \lg S \rceil + \frac{1}{2}$, since steps A3 and A5 do only "half a pass"; about $25$ percent of the time has therefore been saved.

The copying can actually be eliminated *entirely*, if we start with $F_n$ runs on T1 and $F_{n-1}$ runs on T2, where $F_n$ and $F_{n-1}$ are consecutive Fibonacci numbers. Consider, for example, the case $n = 7$, $S = F_n + F_{n-1} = 13 + 8 = 21$:

| Phase | Contents of T1 | Contents of T2 | Contents of T3 | Remarks |
|:---:|---:|---:|---:|:---|
| 1 | `1,1,1,1,1,1,1,1,1,1,1,1,1` | `1,1,1,1,1,1,1,1` | — | Initial distribution |
| 2 | `1,1,1,1,1` | — | `2,2,2,2,2,2,2,2` | Merge $8$ runs to T3 |
| 3 | — | `3,3,3,3,3` | `2,2,2` | Merge $5$ runs to T2 |
| 4 | `5,5,5` | `3,3` | — | Merge $3$ runs to T1 |
| 5 | `5` | — | `8,8` | Merge $2$ runs to T3 |
| 6 | — | `13` | `8` | Merge $1$ run to T2 |
| 7 | `21` | — | — | Merge $1$ run to T1 |

Here, for example, "`2,2,2,2,2,2,2,2`" denotes eight runs of relative length $2$, considering each initial run to be of relative length $1$. Fibonacci numbers are omnipresent in this chart!

Only phases 1 and 7 are complete passes over the data; phase 2 processes only $16/21$ of the initial runs, phase 3 only $15/21$, etc., and so the total number of "passes" comes to $(21 + 16 + 15 + 15 + 16 + 13 + 21)/21 = 5\frac{4}{7}$ if we assume that the initial runs have approximately equal length. By comparison, the two-phase procedure above would have required $8$ passes to sort these $21$ initial runs. We shall see that in general this "Fibonacci" pattern requires approximately $1.04\lg S + 0.99$ passes, making it competitive with a *four*-tape balanced merge although it requires only three tapes.

The same idea can be generalized to $T$ tapes, for any $T \ge 3$, using $(T - 1)$-way merging. We shall see, for example, that the four-tape case requires only about $.703\lg S + 0.96$ passes over the data. The generalized pattern involves generalized Fibonacci numbers. Consider the following six-tape example:

| Phase | T1 | T2 | T3 | T4 | T5 | T6 | Initial runs processed |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---:|
| 1 | $1^{31}$ | $1^{30}$ | $1^{28}$ | $1^{24}$ | $1^{16}$ | — | $31 + 30 + 28 + 24 + 16 = 129$ |
| 2 | $1^{15}$ | $1^{14}$ | $1^{12}$ | $1^8$ | — | $5^{16}$ | $16 \times 5 = \phantom{1}80$ |
| 3 | $1^7$ | $1^6$ | $1^4$ | — | $9^8$ | $5^8$ | $8 \times 9 = \phantom{1}72$ |
| 4 | $1^3$ | $1^2$ | — | $17^4$ | $9^4$ | $5^4$ | $4 \times 17 = \phantom{1}68$ |
| 5 | $1^1$ | — | $33^2$ | $17^2$ | $9^2$ | $5^2$ | $2 \times 33 = \phantom{1}66$ |
| 6 | — | $65^1$ | $33^1$ | $17^1$ | $9^1$ | $5^1$ | $1 \times 65 = \phantom{1}65$ |
| 7 | $129^1$ | — | — | — | — | — | $1 \times 129 = 129$ |

Here $1^{31}$ stands for $31$ runs of relative length $1$, etc.; five-way merges have been used throughout. This general pattern was developed by R. L. Gilstad [*Proc. Eastern Joint Computer Conf.* **18** (1960), 143–148], who called it the *polyphase merge*. The three-tape case had been discovered earlier by B. K. Betz [unpublished memorandum, Minneapolis–Honeywell Regulator Co. (1956)].

In order to make polyphase merging work as in the examples above, we need to have a "perfect Fibonacci distribution" of runs on the tapes after each

<!-- [Vol. 3 | Book Page 269 | PDF Page 280] -->
phase. By reading the table above from bottom to top, we can see that the first seven perfect Fibonacci distributions when $T = 6$ are $\{1, 0, 0, 0, 0\}$, $\{1, 1, 1, 1, 1\}$, $\{2, 2, 2, 2, 1\}$, $\{4, 4, 4, 3, 2\}$, $\{8, 8, 7, 6, 4\}$, $\{16, 15, 14, 12, 8\}$, and $\{31, 30, 28, 24, 16\}$. The big questions now facing us are
1. What is the rule underlying these perfect Fibonacci distributions?
2. What do we do if $S$ does not correspond to a perfect Fibonacci distribution?
3. How should we design the initial distribution pass so that it produces the desired configuration on the tapes?
4. How many "passes" over the data will a $T$-tape polyphase merge require, as a function of $S$ (the number of initial runs)?

We shall discuss these four questions in turn, first giving "easy answers" and then making a more intensive analysis.

The perfect Fibonacci distributions can be obtained by running the pattern backwards, cyclically rotating the tape contents. For example, when $T = 6$ we have the following distribution of runs:

$$\begin{array}{cccccccc}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{Total} & \begin{matrix} \text{Final output} \\ \text{will be on} \end{matrix} \\[4pt]
0 & 1 & 0 & 0 & 0 & 0 & 1 & \text{T1} \\
1 & 1 & 1 & 1 & 1 & 1 & 5 & \text{T6} \\
2 & 2 & 2 & 2 & 2 & 1 & 9 & \text{T5} \\
3 & 4 & 4 & 4 & 3 & 2 & 17 & \text{T4} \\
4 & 8 & 8 & 7 & 6 & 4 & 33 & \text{T3} \\
5 & 16 & 15 & 14 & 12 & 8 & 65 & \text{T2} \\
6 & 31 & 30 & 28 & 24 & 16 & 129 & \text{T1} \\
7 & 61 & 59 & 55 & 47 & 31 & 253 & \text{T6} \\
8 & 120 & 116 & 108 & 92 & 61 & 497 & \text{T5} \\
\multicolumn{8}{c}{\dotfill} \\
n & a_n & b_n & c_n & d_n & e_n & t_n & \text{T}(k) \\
n + 1 & a_n + b_n & a_n + c_n & a_n + d_n & a_n + e_n & a_n & t_n + 4a_n & \text{T}(k - 1) \\
\multicolumn{8}{c}{\dotfill}
\end{array} \tag{1}$$

(Tape T6 will always be empty after the initial distribution.)

The rule for going from level $n$ to level $n + 1$ shows that the condition
$$a_n \ge b_n \ge c_n \ge d_n \ge e_n \tag{2}$$
will hold in every level. In fact, it is easy to see from (1) that
$$\begin{aligned}
e_n &= a_{n-1}, \\
d_n &= a_{n-1} + e_{n-1} = a_{n-1} + a_{n-2}, \\
c_n &= a_{n-1} + d_{n-1} = a_{n-1} + a_{n-2} + a_{n-3}, \\
b_n &= a_{n-1} + c_{n-1} = a_{n-1} + a_{n-2} + a_{n-3} + a_{n-4}, \\
a_n &= a_{n-1} + b_{n-1} = a_{n-1} + a_{n-2} + a_{n-3} + a_{n-4} + a_{n-5},
\end{aligned} \tag{3}$$
where $a_0 = 1$ and where we let $a_n = 0$ for $n = -1$, $-2$, $-3$, $-4$.

<!-- [Vol. 3 | Book Page 270 | PDF Page 281] -->
The *$p$th-order Fibonacci numbers* $F_n^{(p)}$ are defined by the rules
$$\begin{aligned}
F_n^{(p)} &= F_{n-1}^{(p)} + F_{n-2}^{(p)} + \dots + F_{n-p}^{(p)}, && \text{for } n \ge p; \\
F_n^{(p)} &= 0, \quad \text{for } 0 \le n \le p - 2; & F_{p-1}^{(p)} &= 1.
\end{aligned} \tag{4}$$
In other words, we start with $p - 1$ $0$s, then $1$, and then each number is the sum of the preceding $p$ values. When $p = 2$, this is the usual Fibonacci sequence; for larger values of $p$ the sequence was apparently first studied by V. Schlegel in *El Progreso Matemático* **4** (1894), 173–174. Schlegel derived the generating function
$$\sum_{n \ge 0} F_n^{(p)} z^n = \frac{z^{p-1}}{1 - z - z^2 - \dots - z^p} = \frac{z^{p-1} - z^p}{1 - 2z + z^{p+1}}. \tag{5}$$
The last equation of (3) shows that the number of runs on T1 during a six-tape polyphase merge is a fifth-order Fibonacci number: $a_n = F_{n+4}^{(5)}$.

In general, if we set $P = T - 1$, the polyphase merge distributions for $T$ tapes will correspond to $P$th order Fibonacci numbers in the same way. The $k$th tape gets
$$F_{n+P-2}^{(P)} + F_{n+P-3}^{(P)} + \dots + F_{n+k-2}^{(P)}$$
initial runs in the perfect $n$th level distribution, for $1 \le k \le P$, and the total number of initial runs on all tapes is therefore
$$t_n = P F_{n+P-2}^{(P)} + (P - 1)F_{n+P-3}^{(P)} + \dots + F_{n-1}^{(P)}. \tag{6}$$

This settles the issue of "perfect Fibonacci distributions." But what should we do if $S$ is not exactly equal to $t_n$, for any $n$? And how do we get the runs onto the tapes in the first place?

When $S$ isn't perfect (and so few values are), we can do just as we did in balanced $P$-way merging, adding artificial "dummy runs" so that we can pretend $S$ is perfect after all. There are several ways to add the dummy runs, and we aren't ready yet to analyze the "best" way of doing this. We shall discuss first a method of distribution and dummy-run assignment that isn't strictly optimal, although it has the virtue of simplicity and appears to be better than all other equally simple methods.

**Algorithm D** (*Polyphase merge sorting with "horizontal" distribution*). This algorithm takes initial runs and disperses them to tapes, one run at a time, until the supply of initial runs is exhausted. Then it specifies how the tapes are to be merged, assuming that there are $T = P + 1 \ge 3$ available tape units, using $P$-way merging. Tape $T$ may be used to hold the input, since it does not receive any initial runs. The following tables are maintained:
$$\begin{aligned}
\texttt{A}[j], \; 1 \le j \le T\text{:} \quad &\text{The perfect Fibonacci distribution we are striving for.} \\
\texttt{D}[j], \; 1 \le j \le T\text{:} \quad &\text{Number of dummy runs assumed to be present at the} \\
&\text{beginning of logical tape unit number $j$.} \\
\texttt{TAPE}[j], \; 1 \le j \le T\text{:} \quad &\text{Number of the physical tape unit corresponding to logical} \\
&\text{tape unit number $j$.}
\end{aligned}$$

<!-- [Vol. 3 | Book Page 271 | PDF Page 282] -->

![Fig. 68. Polyphase merge sorting](../../assets/vol3/fig_5_4_2_fig68.png)

**Fig. 68.** Polyphase merge sorting.

(It is convenient to deal with "logical tape unit numbers" whose assignment to physical tape units varies as the algorithm proceeds.)

- **D1.** [Initialize.] Set $\texttt{A}[j] \leftarrow \texttt{D}[j] \leftarrow 1$ and $\texttt{TAPE}[k] \leftarrow j$, for $1 \le j < T$. Set $\texttt{A}[T] \leftarrow \texttt{D}[T] \leftarrow 0$ and $\texttt{TAPE}[T] \leftarrow T$. Then set $l \leftarrow 1$, $j \leftarrow 1$.
- **D2.** [Input to tape $j$.] Write one run on tape number $j$, and decrease $\texttt{D}[j]$ by $1$. Then if the input is exhausted, rewind all the tapes and go to step D5.
- **D3.** [Advance $j$.] If $\texttt{D}[j] < \texttt{D}[j + 1]$, increase $j$ by $1$ and return to D2. Otherwise if $\texttt{D}[j] = 0$, go on to D4. Otherwise set $j \leftarrow 1$ and return to D2.
- **D4.** [Up a level.] Set $l \leftarrow l + 1$, $a \leftarrow \texttt{A}[1]$, and then for $j = 1, 2, \dots, P$ (in this order) set $\texttt{D}[j] \leftarrow a + \texttt{A}[j + 1] - \texttt{A}[j]$ and $\texttt{A}[j] \leftarrow a + \texttt{A}[j + 1]$. (See (1) and note that $\texttt{A}[P + 1]$ is always zero. At this point we will have $\texttt{D}[1] \ge \texttt{D}[2] \ge \dots \ge \texttt{D}[T]$.) Now set $j \leftarrow 1$ and return to D2.
- **D5.** [Merge.] If $l = 0$, sorting is complete and the output is on $\texttt{TAPE}[1]$. Otherwise, merge runs from $\texttt{TAPE}[1], \dots, \texttt{TAPE}[P]$ onto $\texttt{TAPE}[T]$ until $\texttt{TAPE}[P]$ is empty and $\texttt{D}[P] = 0$. The merging process should operate as follows, for each run merged: If $\texttt{D}[j] > 0$ for all $j$, $1 \le j \le P$, then increase $\texttt{D}[T]$ by $1$ and decrease each $\texttt{D}[j]$ by $1$ for $1 \le j \le P$; otherwise merge one run from each $\texttt{TAPE}[j]$ such that $\texttt{D}[j] = 0$, and decrease $\texttt{D}[j]$ by $1$ for each other $j$. (Thus the dummy runs are imagined to be at the *beginning* of the tape instead of at the ending.)
- **D6.** [Down a level.] Set $l \leftarrow l - 1$. Rewind $\texttt{TAPE}[P]$ and $\texttt{TAPE}[T]$. (Actually the rewinding of $\texttt{TAPE}[P]$ could have been initiated during step D5, just after its last block was input.) Then set $(\texttt{TAPE}[1], \texttt{TAPE}[2], \dots, \texttt{TAPE}[T]) \leftarrow (\texttt{TAPE}[T], \texttt{TAPE}[1], \dots, \texttt{TAPE}[T - 1])$, $(\texttt{D}[1], \texttt{D}[2], \dots, \texttt{D}[T]) \leftarrow (\texttt{D}[T], \texttt{D}[1], \dots, \texttt{D}[T - 1])$, and return to step D5. $\blacksquare$

The distribution rule that is stated so succinctly in step D3 of this algorithm is intended to equalize the number of dummies on each tape as well as possible.

<!-- [Vol. 3 | Book Page 272 | PDF Page 283] -->

![Fig. 69. The order in which runs 34 through 65 are distributed to tapes, when advancing from level 4 to level 5](../../assets/vol3/fig_5_4_2_fig69.png)

**Fig. 69.** The order in which runs $34$ through $65$ are distributed to tapes, when advancing from level $4$ to level $5$. (See the table of perfect distributions, Eq. (1).) Shaded areas represent the first $33$ runs that were distributed when level $4$ was reached. The bottom row corresponds to the beginning of each tape.

Figure 69 illustrates the order of distribution when we go from level $4$ ($33$ runs) to level $5$ ($65$ runs) in a six-tape sort; if there were only, say, $53$ initial runs, all runs numbered $54$ and higher would be treated as dummies. (The runs are actually being written at the end of the tape, but it is best to imagine them being written at the beginning, since the dummies are assumed to be at the beginning.)

We have now discussed the first three questions listed above, and it remains to consider the number of "passes" over the data. Comparing our six-tape example to the table (1), we see that the total number of initial runs processed when $S = t_6$ was $a_5 t_1 + a_4 t_2 + a_3 t_3 + a_2 t_4 + a_1 t_5 + a_0 t_6$, excluding the initial distribution pass. Exercise 4 derives the generating functions
$$\begin{aligned}
a(z) &= \sum_{n \ge 0} a_n z^n = \frac{1}{1 - z - z^2 - z^3 - z^4 - z^5}, \\
t(z) &= \sum_{n \ge 1} t_n z^n = \frac{5z + 4z^2 + 3z^3 + 2z^4 + z^5}{1 - z - z^2 - z^3 - z^4 - z^5}.
\end{aligned} \tag{7}$$
It follows that, in general, the number of initial runs processed when $S = t_n$ is exactly the coefficient of $z^n$ in $a(z)t(z)$, plus $t_n$ (for the initial distribution pass). This makes it possible to calculate the asymptotic behavior of polyphase merging, as shown in exercises 5 through 7, and we obtain the following results:

**Table 1**
APPROXIMATE BEHAVIOR OF POLYPHASE MERGE SORTING

| Tapes | Phases | Passes | Pass/phase | Growth ratio |
|---:|:---|:---|:---:|:---:|
| 3 | $2.078\ln S + 0.672$ | $1.504\ln S + 0.992$ | 72% | $1.6180340$ |
| 4 | $1.641\ln S + 0.364$ | $1.015\ln S + 0.965$ | 62% | $1.8392868$ |
| 5 | $1.524\ln S + 0.078$ | $0.863\ln S + 0.921$ | 57% | $1.9275620$ |
| 6 | $1.479\ln S - 0.185$ | $0.795\ln S + 0.864$ | 54% | $1.9659482$ |
| 7 | $1.460\ln S - 0.424$ | $0.762\ln S + 0.797$ | 52% | $1.9835828$ |
| 8 | $1.451\ln S - 0.642$ | $0.744\ln S + 0.723$ | 51% | $1.9919642$ |
| 9 | $1.447\ln S - 0.838$ | $0.734\ln S + 0.646$ | 51% | $1.9960312$ |
| 10 | $1.445\ln S - 1.017$ | $0.728\ln S + 0.568$ | 50% | $1.9980295$ |
| 20 | $1.443\ln S - 2.170$ | $0.721\ln S - 0.030$ | 50% | $1.9999981$ |

<!-- [Vol. 3 | Book Page 273 | PDF Page 284] -->
In Table 1, the "growth ratio" is $\lim_{n\to\infty} t_{n+1}/t_n$, the approximate factor by which the number of runs increases at each level. "Passes" denotes the average number of times each record is processed, namely $1/S$ times the total number of initial runs processed during the distribution and merge phases. The stated number of passes and phases is correct in each case up to $O(S^{-\epsilon})$, for some $\epsilon > 0$, for perfect distributions as $S \to \infty$.

Figure 70 shows the average number of times each record is merged, as a function of $S$, when Algorithm D is used to handle the case of nonperfect numbers. Note that with three tapes there are "peaks" of relative inefficiency occurring just after the perfect distributions, but this phenomenon largely disappears when there are four or more tapes. The use of eight or more tapes gives comparatively little improvement over six or seven tapes.

![Fig. 70. Efficiency of polyphase merge using Algorithm D](../../assets/vol3/fig_5_4_2_fig70.png)

**Fig. 70.** Efficiency of polyphase merge using Algorithm D.

**A closer look.** In a balanced merge requiring $k$ passes, every record is processed exactly $k$ times during the course of the sort. But the polyphase procedure does not have this lack of bias; some records may get processed many more times than others, and we can gain speed if we arrange to put dummy runs into the oft-processed positions.

<!-- [Vol. 3 | Book Page 274 | PDF Page 285] -->
Let us therefore study the polyphase distribution more closely; instead of merely looking at the number of runs on each tape, as in (1), let us associate with each run its *merge number*, the number of times it will be processed during the complete polyphase sort. We get the following table in place of (1):

$$\begin{array}{cccccc}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} \\[4pt]
0 & \texttt{0} & \text{---} & \text{---} & \text{---} & \text{---} \\
1 & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} \\
2 & \texttt{21} & \texttt{21} & \texttt{21} & \texttt{21} & \texttt{2} \\
3 & \texttt{3221} & \texttt{3221} & \texttt{3221} & \texttt{322} & \texttt{32} \\
4 & \texttt{43323221} & \texttt{43323221} & \texttt{4332322} & \texttt{433232} & \texttt{4332} \\
5 & \texttt{5443433243323221} & \texttt{544343324332322} & \texttt{54434332433232} & \texttt{544343324332} & \texttt{54434332} \\
\multicolumn{6}{c}{\dotfill} \\
n & A_n & B_n & C_n & D_n & E_n \\
n + 1 & (A_n + 1)B_n & (A_n + 1)C_n & (A_n + 1)D_n & (A_n + 1)E_n & A_n + 1 \\
\multicolumn{6}{c}{\dotfill}
\end{array} \tag{8}$$

Here $A_n$ is a string of $a_n$ values representing the merge numbers for each run on T1, if we begin with the level $n$ distribution; $B_n$ is the corresponding string for T2; etc. The notation "$(A_n + 1)B_n$" means "$A_n$ with all values increased by $1$, followed by $B_n$."

Figure 71(a) shows $A_5$, $B_5$, $C_5$, $D_5$, $E_5$ tipped on end, showing how the merge numbers for each run appear on tape; notice, for example, that the run at the beginning of each tape will be processed five times, while the run at the end of T1 will be processed only once. This discriminatory practice of the polyphase merge makes it much better to put a dummy run at the beginning of the tape than at the end. Figure 71(b) shows an optimum order in which to distribute runs for a five-level polyphase merge, placing each new run into a position with the smallest available merge number. Algorithm D is not quite as good (see Fig. 69), since it fills some "4" positions before all of the "3" positions are used up.

![Fig. 71. Analysis of the fifth-level polyphase distribution for six tapes: (a) merge numbers, (b) optimum distribution order](../../assets/vol3/fig_5_4_2_fig71.png)

**Fig. 71.** Analysis of the fifth-level polyphase distribution for six tapes: (a) merge numbers, (b) optimum distribution order.

<!-- [Vol. 3 | Book Page 275 | PDF Page 286] -->
The recurrence relations (8) show that each of $B_n$, $C_n$, $D_n$, and $E_n$ are initial substrings of $A_n$. In fact, we can use (8) to derive the formulas
$$\begin{aligned}
E_n &= (A_{n-1}) + 1, \\
D_n &= (A_{n-1}A_{n-2}) + 1, \\
C_n &= (A_{n-1}A_{n-2}A_{n-3}) + 1, \\
B_n &= (A_{n-1}A_{n-2}A_{n-3}A_{n-4}) + 1, \\
A_n &= (A_{n-1}A_{n-2}A_{n-3}A_{n-4}A_{n-5}) + 1,
\end{aligned} \tag{9}$$
generalizing Eqs. (3), which treated only the lengths of these strings. Furthermore, the rule defining the $A$'s implies that essentially the same structure is present at the beginning of every level; we have
$$A_n = n - Q_n, \tag{10}$$
where $Q_n$ is a string of $a_n$ values defined by the law
$$\begin{aligned}
Q_n &= Q_{n-1}(Q_{n-2} + 1)(Q_{n-3} + 2)(Q_{n-4} + 3)(Q_{n-5} + 4), \qquad \text{for } n \ge 1; \\
Q_0 &= \texttt{0}; \qquad\qquad Q_n = \epsilon \quad \text{(the empty string)} \quad \text{for } n < 0.
\end{aligned} \tag{11}$$
Since $Q_n$ begins with $Q_{n-1}$, we can consider the *infinite* string $Q_\infty$, whose first $a_n$ elements are equal to $Q_n$; this string $Q_\infty$ essentially characterizes all the merge numbers in polyphase distribution. In the six-tape case,
$$Q_\infty = \texttt{011212231223233412232334233434412232334233434452334344534454512232}\dots\,. \tag{12}$$
Exercise 11 contains an interesting interpretation of this string.

Given that $A_n$ is the string $m_1 m_2 \dots m_{a_n}$, let
$$A_n(x) = x^{m_1} + x^{m_2} + \dots + x^{m_{a_n}}$$
be the corresponding generating function that counts the number of times each merge number appears; and define $B_n(x)$, $C_n(x)$, $D_n(x)$, $E_n(x)$ similarly. For example, $A_4(x) = x^4 + x^3 + x^3 + x^2 + x^3 + x^2 + x^2 + x = x^4 + 3x^3 + 3x^2 + x$. Relations (9) tell us that
$$\begin{aligned}
E_n(x) &= x\bigl(A_{n-1}(x)\bigr), \\
D_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x)\bigr), \\
C_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x)\bigr), \\
B_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x) + A_{n-4}(x)\bigr), \\
A_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x) + A_{n-4}(x) + A_{n-5}(x)\bigr),
\end{aligned} \tag{13}$$
for $n \ge 1$, where $A_0(x) = 1$ and $A_n(x) = 0$ for $n = -1$, $-2$, $-3$, $-4$. Hence
$$\sum_{n \ge 0} A_n(x) z^n = \frac{1}{1 - x(z + z^2 + z^3 + z^4 + z^5)} = \sum_{k \ge 0} x^k (z + z^2 + z^3 + z^4 + z^5)^k. \tag{14}$$

<!-- [Vol. 3 | Book Page 276 | PDF Page 287] -->
Considering the runs on all tapes, we let
$$T_n(x) = A_n(x) + B_n(x) + C_n(x) + D_n(x) + E_n(x), \qquad n \ge 1; \tag{15}$$
from (13) we immediately have
$$T_n(x) = 5A_{n-1}(x) + 4A_{n-2}(x) + 3A_{n-3}(x) + 2A_{n-4}(x) + A_{n-5}(x),$$
hence
$$\sum_{n \ge 1} T_n(x) z^n = \frac{x(5z + 4z^2 + 3z^3 + 2z^4 + z^5)}{1 - x(z + z^2 + z^3 + z^4 + z^5)}. \tag{16}$$

The form of (16) shows that it is easy to compute the coefficients of $T_n(x)$:
$$\begin{array}{lrrrrrrrrrrrrrr}
 & z & z^2 & z^3 & z^4 & z^5 & z^6 & z^7 & z^8 & z^9 & z^{10} & z^{11} & z^{12} & z^{13} & z^{14} \\[4pt]
x & 5 & 4 & 3 & 2 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
x^2 & 0 & 5 & 9 & 12 & 14 & 15 & 10 & 6 & 3 & 1 & 0 & 0 & 0 & 0 \\
x^3 & 0 & 0 & 5 & 14 & 26 & 40 & 55 & 60 & 57 & 48 & 35 & 20 & 10 & 4 \\
x^4 & 0 & 0 & 0 & 5 & 19 & 45 & 85 & 140 & 195 & 238 & 260 & 255 & 220 & 170 \\
x^5 & 0 & 0 & 0 & 0 & 5 & 24 & 69 & 154 & 294 & 484 & 703 & 918 & 1088 & 1168
\end{array} \tag{17}$$
The columns of this tableau give $T_n(x)$; for example, $T_4(x) = 2x + 12x^2 + 14x^3 + 5x^4$. After the first row, each entry in the tableau is the sum of the five entries just above and to the left in the previous row.

The number of runs in a "perfect" $n$th level distribution is $T_n(1)$, and the total amount of processing as these runs are merged is the derivative, $T'_n(1)$. Now
$$\sum_{n \ge 1} T'_n(x) z^n = \frac{5z + 4z^2 + 3z^3 + 2z^4 + z^5}{\bigl(1 - x(z + z^2 + z^3 + z^4 + z^5)\bigr)^2}; \tag{18}$$
setting $x = 1$ in (16) and (18) gives a result in agreement with our earlier demonstration that the merge processing for a perfect $n$th level distribution is the coefficient of $z^n$ in $a(z)t(z)$; see (7).

We can use the functions $T_n(x)$ to determine the work involved when dummy runs are added in an optimum way. Let $\Sigma_n(m)$ be the sum of the smallest $m$ merge numbers in an $n$th level distribution. These values are readily calculated by looking at the columns of (17), and we find that $\Sigma_n(m)$ is given by
$$\begin{array}{r@{\;=\;}rrrrrrrrrrrrrrrrrrrrr}
m & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 \\[2pt]
\cline{2-22}
\rule{0pt}{1.1em} n = 1 & 1 & 2 & 3 & 4 & 5 & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty \\
n = 2 & 1 & 2 & 3 & 4 & 6 & 8 & 10 & 12 & 14 & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty \\
n = 3 & 1 & 2 & 3 & 5 & 7 & 9 & 11 & 13 & 15 & 17 & 19 & 21 & 24 & 27 & 30 & 33 & 36 & \infty & \infty & \infty & \infty \\
n = 4 & 1 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 22 & 24 & 26 & 29 & 32 & 35 & 38 & 41 & 44 & 47 \\
n = 5 & 1 & 3 & 5 & 7 & 9 & 11 & 13 & 15 & 17 & 19 & 21 & 23 & 25 & 27 & 29 & 32 & 35 & 38 & 41 & 44 & 47 \\
n = 6 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 22 & 24 & 26 & 28 & 30 & 33 & 36 & 39 & 42 & 45 & 48 \\
n = 7 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 23 & 26 & 29 & 32 & 35 & 38 & 41 & 44 & 47 & 50 & 53
\end{array} \tag{19}$$
For example, if we wish to sort $17$ runs using a level-$3$ distribution, the total amount of processing is $\Sigma_3(17) = 36$; but if we use a level-$4$ or level-$5$ distribution

<!-- [Vol. 3 | Book Page 277 | PDF Page 288] -->

**Table 2**
NUMBER OF RUNS FOR WHICH A GIVEN LEVEL IS OPTIMUM

| Level | $T = 3$ | $T = 4$ | $T = 5$ | $T = 6$ | $T = 7$ | $T = 8$ | $T = 9$ | $T = 10$ | |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | $M_1$ |
| 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | $M_2$ |
| 3 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | $M_3$ |
| 4 | 6 | 10 | 14 | 14 | 17 | 20 | 23 | 26 | $M_4$ |
| 5 | 9 | 18 | 23 | 29 | 20 | 24 | 28 | 32 | $M_5$ |
| 6 | 14 | 32 | 35 | 43 | 53 | 27 | 32 | 37 | $M_6$ |
| 7 | 22 | 55 | 76 | 61 | 73 | 88 | 35 | 41 | $M_7$ |
| 8 | 35 | 96 | 109 | 154 | 98 | 115 | 136 | 44 | $M_8$ |
| 9 | 56 | 173 | 244 | 216 | 283 | 148 | 171 | 199 | $M_9$ |
| 10 | 90 | 280 | 359 | 269 | 386 | 168 | 213 | 243 | $M_{10}$ |
| 11 | 145 | 535 | 456 | 779 | 481 | 640 | 240 | 295 | $M_{11}$ |
| 12 | 234 | 820 | 1197 | 1034 | 555 | 792 | 1002 | 330 | $M_{12}$ |
| 13 | 378 | 1635 | 1563 | 1249 | 1996 | 922 | 1228 | 1499 | $M_{13}$ |
| 14 | 611 | 2401 | 4034 | 3910 | 2486 | 1017 | 1432 | 1818 | $M_{14}$ |
| 15 | 988 | 4959 | 5379 | 4970 | 2901 | 4397 | 1598 | 2116 | $M_{15}$ |
| 16 | 1598 | 7029 | 6456 | 5841 | 10578 | 5251 | 1713 | 2374 | $M_{16}$ |
| 17 | 2574 | 14953 | 18561 | 19409 | 13097 | 5979 | 8683 | 2576 | $M_{17}$ |
| 18 | 3955 | 20583 | 22876 | 23918 | 15336 | 6499 | 10069 | 2709 | $M_{18}$ |
| 19 | 6528 | 44899 | 64189 | 27557 | 17029 | 30164 | 11259 | 15787 | $M_{19}$ |

and position the dummy runs optimally, the total amount of processing during the merge phases is only $\Sigma_4(17) = \Sigma_5(17) = 35$. It is better to use level $4$, even though $17$ corresponds to a "perfect" level-$3$ distribution! Indeed, as $S$ gets large it turns out that the optimum number of levels is many more than that used in Algorithm D.

Exercise 14 proves that there is a nondecreasing sequence of numbers $M_n$ such that level $n$ is optimum for $M_n \le S < M_{n+1}$, but not for $S \ge M_{n+1}$. In the six-tape case the table of $\Sigma_n(m)$ we have just calculated shows that
$$M_0 = 0, \qquad M_1 = 2, \qquad M_2 = 6, \qquad M_3 = 10, \qquad M_4 = 14.$$

The discussion above treats only the case of six tapes, but it is clear that the same ideas apply to polyphase merging with $T$ tapes for any $T \ge 3$; we simply replace $5$ by $P = T - 1$ in all appropriate places. Table 2 shows the sequences $M_n$ obtained for various values of $T$. Table 3 and Fig. 72 indicate the total number of initial runs that are processed after making an optimum distribution of dummy runs. (The formulas that appear at the bottom of Table 3 should be taken with a grain of salt, since they are least-squares fits over the range $1 \le S \le 5000$, or $1 \le S \le 10000$ for $T = 3$; this leads to somewhat erratic behavior because the given range of $S$ values is not equally favorable for all $T$. As $S \to \infty$, the number of initial runs processed after an optimum polyphase distribution is asymptotically $S \log_P S$, but convergence to this asymptotic limit is extremely slow.)

<!-- [Vol. 3 | Book Page 278 | PDF Page 289] -->

![Fig. 72. Efficiency of polyphase merge with optimum initial distribution, using the same assumptions as Fig. 70](../../assets/vol3/fig_5_4_2_fig72.png)

**Fig. 72.** Efficiency of polyphase merge with optimum initial distribution, using the same assumptions as Fig. 70.

**Table 3**
INITIAL RUNS PROCESSED DURING AN OPTIMUM POLYPHASE MERGE

$$\begin{array}{r@{\quad}rrrrrrrrl}
S & T = 3 & T = 4 & T = 5 & T = 6 & T = 7 & T = 8 & T = 9 & T = 10 & \\[4pt]
10 & 36 & 24 & 19 & 17 & 15 & 14 & 13 & 12 & \\
20 & 90 & 60 & 49 & 44 & 38 & 36 & 34 & 33 & \\
50 & 294 & 194 & 158 & 135 & 128 & 121 & 113 & 104 & \\
100 & 702 & 454 & 362 & 325 & 285 & 271 & 263 & 254 & \\
500 & 4641 & 3041 & 2430 & 2163 & 1904 & 1816 & 1734 & 1632 & \\
1000 & 10371 & 6680 & 5430 & 4672 & 4347 & 3872 & 3739 & 3632 & \\
5000 & 63578 & 41286 & 32905 & 28620 & 26426 & 23880 & 23114 & 22073 & \\[3pt]
S & \!\left\{\begin{array}{r} (1.51 \\ (-.11 \end{array}\right.\! & \begin{array}{r} 0.951 \\ +.14 \end{array} & \begin{array}{r} 0.761 \\ +.16 \end{array} & \begin{array}{r} 0.656 \\ +.19 \end{array} & \begin{array}{r} 0.589 \\ +.21 \end{array} & \begin{array}{r} 0.548 \\ +.20 \end{array} & \begin{array}{r} 0.539 \\ +.02 \end{array} & \begin{array}{r} 0.488) \\ +.18) \end{array} & \!\!\!\begin{array}{l} \times\, S\ln S + {} \\ \times\, S \end{array}
\end{array}$$

Table 4 shows how the distribution method of Algorithm D compares with the results of optimum distribution in Table 3. It is clear that Algorithm D is not very close to the optimum when $S$ and $T$ become large; but it is not clear

<!-- [Vol. 3 | Book Page 279 | PDF Page 290] -->

**Table 4**
INITIAL RUNS PROCESSED DURING THE STANDARD POLYPHASE MERGE

| $S$ | $T = 3$ | $T = 4$ | $T = 5$ | $T = 6$ | $T = 7$ | $T = 8$ | $T = 9$ | $T = 10$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 36 | 24 | 19 | 17 | 15 | 14 | 13 | 12 |
| 20 | 90 | 62 | 49 | 44 | 41 | 37 | 34 | 33 |
| 50 | 294 | 194 | 167 | 143 | 134 | 131 | 120 | 114 |
| 100 | 714 | 459 | 393 | 339 | 319 | 312 | 292 | 277 |
| 500 | 4708 | 3114 | 2599 | 2416 | 2191 | 2100 | 2047 | 2025 |
| 1000 | 10730 | 6920 | 5774 | 5370 | 4913 | 4716 | 4597 | 4552 |
| 5000 | 64740 | 43210 | 36497 | 32781 | 31442 | 29533 | 28817 | 28080 |

how to do much better than Algorithm D without considerable complication in such cases, especially if we do not know $S$ in advance. Fortunately, we rarely have to worry about large $S$ (see Section 5.4.6), so Algorithm D is not too bad in practice; in fact, it's pretty good.

Polyphase sorting was first analyzed mathematically by W. C. Carter [*Proc. IFIP Congress* (1962), 62–66]. Many of the results stated above about optimal dummy run placement are due originally to B. Sackman and T. Singer ["A vector model for merge sort analysis," an unpublished paper presented at the ACM Sort Symposium (November 1962), 21 pages]. Sackman later suggested the horizontal method of distribution used in Algorithm D. Donald Shell [*CACM* **14** (1971), 713–719; **15** (1972), 28] developed the theory independently, noted relation (10), and made a detailed study of several different distribution algorithms. Further instructive developments and refinements have been made by Derek A. Zave [*SICOMP* **6** (1977), 1–39]; some of Zave's results are discussed in exercises 15 through 17. The generating function (16) was first investigated by W. Burge [*Proc. IFIP Congress* (1971), **1**, 454–459].

**But what about rewind time?** So far we have taken "initial runs processed" as the sole measure of efficiency for comparing tape merge strategies. But after each of phases 2 through 6, in the examples at the beginning of this section, it is necessary for the computer to wait for two tapes to rewind; both the previous output tape and the new current output tape must be repositioned at the beginning, before the next phase can proceed. This can cause a significant delay, since the previous output tape generally contains a significant percentage of the records being sorted (see the "Pass/phase" column in Table 1). It is a shame to have the computer twiddling its thumbs during all these rewind operations, since useful work could be done with the other tapes if we used a different merging pattern.

A simple modification of the polyphase procedure will overcome this problem, although it requires at least five tapes [see Y. Césari, Thesis, U. of Paris (1968), 25–27, where the idea is credited to J. Caron]. Each phase in Caron's scheme merges runs from $T - 3$ tapes onto another tape, while the remaining two tapes are rewinding.

<!-- [Vol. 3 | Book Page 280 | PDF Page 291] -->
For example, consider the case of six tapes and $49$ initial runs. In the following tableau, $\text{R}$ denotes rewinding during the phase, and T5 is assumed to contain the original input:

| Phase | T1 | T2 | T3 | T4 | T5 | T6 | Write time | Rewind time |
|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | $1^{11}$ | $1^{17}$ | $1^{13}$ | $1^8$ | — | (R) | $49$ | $17$ |
| 2 | (R) | $1^9$ | $1^5$ | — | R | $3^8$ | $8 \times 3 = 24$ | $49 - 17 = 32$ |
| 3 | $1^6$ | $1^4$ | — | R | $3^5$ | R | $5 \times 3 = 15$ | $\max(8, 24)$ |
| 4 | $1^2$ | — | R | $5^4$ | R | $3^4$ | $4 \times 5 = 20$ | $\max(13, 15)$ |
| 5 | — | R | $7^2$ | R | $3^3$ | $3^2$ | $2 \times 7 = 14$ | $\max(17, 20)$ |
| 6 | R | $11^2$ | R | $5^2$ | $3^1$ | — | $2 \times 11 = 22$ | $\max(11, 14)$ |
| 7 | $15^1$ | R | $7^1$ | $5^1$ | — | R | $1 \times 15 = 15$ | $\max(22, 24)$ |
| 8 | R | $11^1$ | $7^0$ | — | R | $23^1$ | $1 \times 23 = 23$ | $\max(15, 15)$ |
| 9 | $15^1$ | $11^1$ | — | R | $33^0$ | R | $0 \times 33 = \phantom{0}0$ | $\max(20, 23)$ |
| 10 | ($15^0$) | — | R | $49^1$ | (R) | ($23^0$) | $1 \times 49 = 49$ | $14$ |

Here all the rewind time is essentially overlapped, except in phase 9 (a "dummy phase" that prepares for the final merge), and after the initial distribution phase (when all tapes are rewound). If $t$ is the time to merge the number of records in one initial run, and if $r$ is the time to rewind over one initial run, this process takes about $182t + 40r$ plus the time for initial distribution and final rewind. The corresponding figures for standard polyphase using Algorithm D are $140t + 104r$, which is slightly worse when $r = \frac{3}{4}t$, slightly better when $r = \frac{1}{2}t$.

Everything we have said about standard polyphase can be adapted to Caron's polyphase; for example, the sequence $a_n$ now satisfies the recurrence
$$a_n = a_{n-2} + a_{n-3} + a_{n-4} \tag{20}$$
instead of (3). The reader will find it instructive to analyze this method in the same way we analyzed standard polyphase, since it will enhance an understanding of both methods. (See, for example, exercises 19 and 20.)

Table 5 gives statistics about Polyphase Caron that are analogous to the facts about Polyphase Ordinaire in Table 1. Notice that Caron's method actually becomes *superior* to polyphase on eight or more tapes, in the number of runs processed as well as in the rewind time, even though it does $(T - 3)$-way merging instead of $(T - 1)$-way merging!

**Table 5**
APPROXIMATE BEHAVIOR OF CARON'S POLYPHASE MERGE SORTING

| Tapes | Phases | Passes | Pass/phase | Growth ratio |
|---:|:---|:---|:---:|:---:|
| 5 | $3.556\ln S + 0.158$ | $1.463\ln S + 1.016$ | 41% | $1.3247180$ |
| 6 | $2.616\ln S - 0.166$ | $0.951\ln S + 1.014$ | 36% | $1.4655712$ |
| 7 | $2.337\ln S - 0.472$ | $0.781\ln S + 1.001$ | 33% | $1.5341577$ |
| 8 | $2.216\ln S - 0.762$ | $0.699\ln S + 0.980$ | 32% | $1.5701473$ |
| 9 | $2.156\ln S - 1.034$ | $0.654\ln S + 0.954$ | 30% | $1.5900054$ |
| 10 | $2.124\ln S - 1.290$ | $0.626\ln S + 0.922$ | 29% | $1.6013473$ |
| 20 | $2.078\ln S - 3.093$ | $0.575\ln S + 0.524$ | 28% | $1.6179086$ |

<!-- [Vol. 3 | Book Page 281 | PDF Page 292] -->
This may seem paradoxical until we realize that *a high order of merge does not necessarily imply an efficient sort.* As an extreme example, consider placing one run on T1 and $n$ runs on T2, T3, T4, T5; if we alternately do five-way merging to T6 and T1 until T2, T3, T4, T5 are empty, the processing time is $(2n^2 + 3n)$ initial run lengths, essentially proportional to $S^2$ instead of $S\log S$, although five-way merging was done throughout.

**Tape splitting.** Efficient overlapping of rewind time is a problem that arises in many applications, not just sorting, and there is a general approach that can often be used. Consider an iterative process that uses two tapes in the following way:

| | T1 | T2 |
|:---|:---|:---|
| Phase 1 | Output 1<br>Rewind | —<br>— |
| Phase 2 | Input 1<br>Rewind | Output 2<br>Rewind |
| Phase 3 | Output 3<br>Rewind | Input 2<br>Rewind |
| Phase 4 | Input 3<br>Rewind | Output 4<br>Rewind |

and so on, where "Output $k$" means write the $k$th output file and "Input $k$" means read it. The rewind time can be avoided when three tapes are used, as suggested by C. Weisert [*CACM* **5** (1962), 102]:

| | T1 | T2 | T3 |
|:---|:---|:---|:---|
| Phase 1 | Output 1.1<br>Output 1.2<br>Rewind | —<br>—<br>Output 1.3 | —<br>—<br>— |
| Phase 2 | Input 1.1<br>Input 1.2<br>Rewind | Output 2.1<br>Rewind<br>Input 1.3 | —<br>Output 2.2<br>Output 2.3 |
| Phase 3 | Output 3.1<br>Output 3.2<br>Rewind | Input 2.1<br>Rewind<br>Output 3.3 | Rewind<br>Input 2.2<br>Input 2.3 |
| Phase 4 | Input 3.1<br>Input 3.2<br>Rewind | Output 4.1<br>Rewind<br>Input 3.3 | Rewind<br>Output 4.2<br>Output 4.3 |

and so on. Here "Output $k.j$" means write the $j$th third of the $k$th output file, and "Input $k.j$" means read it. Virtually all of the rewind time will be eliminated if rewinding is at least twice as fast as the read/write speed. Such a procedure, in which the output of each phase is divided between tapes, is called "tape splitting."

<!-- [Vol. 3 | Book Page 282 | PDF Page 293] -->
R. L. McAllester [*CACM* **7** (1964), 158–159] has shown that tape splitting leads to an efficient way of overlapping the rewind time in a polyphase merge. His method can be used with four or more tapes, and it does $(T - 2)$-way merging.

Assuming once again that we have six tapes, let us try to design a merge pattern that operates as follows, splitting the output on each level, where "I", "O", and "R", respectively, denote input, output, and rewinding:

$$\begin{array}{cccccccc}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{T6} & \text{Number of runs output} \\[4pt]
7 & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & u_7 \\
  & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & v_7 \\
6 & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & u_6 \\
  & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & v_6 \\
5 & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & \text{I} & u_5 \\
  & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & \text{I} & v_5 \\
4 & \text{I} & \text{R} & \text{O} & \text{I} & \text{I} & \text{I} & u_4 \\
  & \text{I} & \text{O} & \text{R} & \text{I} & \text{I} & \text{I} & v_4 \\
3 & \text{R} & \text{O} & \text{I} & \text{I} & \text{I} & \text{I} & u_3 \\
  & \text{O} & \text{R} & \text{I} & \text{I} & \text{I} & \text{I} & v_3 \\
2 & \text{O} & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & u_2 \\
  & \text{R} & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & v_2 \\
1 & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & u_1 \\
  & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & v_1 \\
0 & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & u_0 \\
  & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & v_0
\end{array} \tag{21}$$

In order to end with one run on T4 and all other tapes empty, we need to have
$$\begin{aligned}
v_0 &= 1, \\
u_0 + v_1 &= 0, \\
u_1 + v_2 &= u_0 + v_0, \\
u_2 + v_3 &= u_1 + v_1 + u_0 + v_0, \\
u_3 + v_4 &= u_2 + v_2 + u_1 + v_1 + u_0 + v_0, \\
u_4 + v_5 &= u_3 + v_3 + u_2 + v_2 + u_1 + v_1 + u_0 + v_0, \\
u_5 + v_6 &= u_4 + v_4 + u_3 + v_3 + u_2 + v_2 + u_1 + v_1 + u_0 + v_0,
\end{aligned}$$
etc.; in general, the requirement is that
$$u_n + v_{n+1} = u_{n-1} + v_{n-1} + u_{n-2} + v_{n-2} + u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4} \tag{22}$$
for all $n \ge 0$, if we regard $u_j = v_j = 0$ for all $j < 0$.

There is no unique solution to these equations; indeed, if we let all the $u$'s be zero, we get the usual polyphase merge with one tape wasted! But if we choose $u_n \approx v_{n+1}$, the rewind time will be satisfactorily overlapped.

McAllester suggested taking
$$\begin{aligned}
u_n &= v_{n-1} + v_{n-2} + v_{n-3} + v_{n-4}, \\
v_{n+1} &= u_{n-1} + u_{n-2} + u_{n-3} + u_{n-4},
\end{aligned}$$

<!-- [Vol. 3 | Book Page 283 | PDF Page 294] -->
so that the sequence
$$\langle x_0, x_1, x_2, x_3, x_4, x_5, \dots \rangle = \langle v_0, u_0, v_1, u_1, v_2, u_2, \dots \rangle$$
satisfies the uniform recurrence $x_n = x_{n-3} + x_{n-5} + x_{n-7} + x_{n-9}$. However, it turns out to be better to let
$$\begin{aligned}
v_{n+1} &= u_{n-1} + v_{n-1} + u_{n-2} + v_{n-2}, \\
u_n &= u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4};
\end{aligned} \tag{23}$$
this sequence not only leads to a slightly better merging time, it also has the great virtue that its merging time can be analyzed mathematically. McAllester's choice is extremely difficult to analyze because runs of different lengths may occur during a single phase; we shall see that this does not happen with (23).

We can deduce the number of runs on each tape on each level by working backwards in the pattern (21), and we obtain the following sorting scheme:

$$\begin{array}{ccccccccr}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{T6} & \text{Write time} & \text{Rewind time} \\[4pt]
  & 1^{23} & 1^{21} & 1^{17} & 1^{10} & \text{---} & 1^{11} & 82 & \multicolumn{1}{c}{23} \\
7 & 1^{19} & 1^{17} & 1^{13} & 1^6 & \text{R} & 1^{11}4^4 & 4 \times 4 = 16 & \multicolumn{1}{c}{82 - 23} \\
  & 1^{13} & 1^{11} & 1^7 & \text{---} & 4^6 & \text{R} & 6 \times 4 = 24 & \multicolumn{1}{c}{27} \\
6 & 1^{10} & 1^8 & 1^4 & \text{R} & 4^9 & 1^8 4^4 & 3 \times 4 = 12 & \multicolumn{1}{c}{10} \\
  & 1^6 & 1^4 & \text{---} & 4^4 & \text{R} & 1^4 4^4 & 4 \times 4 = 16 & \multicolumn{1}{c}{36} \\
5 & 1^5 & 1^3 & \text{R} & 4^4 7^1 & 4^8 & 1^3 4^4 & 1 \times 7 = 7\phantom{0} & \multicolumn{1}{c}{17} \\
  & 1^2 & \text{---} & 7^3 & \text{R} & 4^5 & 4^4 & 3 \times 7 = 21 & \multicolumn{1}{c}{23} \\
4 & 1^1 & \text{R} & 7^3 13^1 & 4^3 7^1 & 4^4 & 4^3 & 1 \times 13 = 13 & \multicolumn{1}{c}{21} \\
  & \text{---} & 13^1 & \text{R} & 4^2 7^1 & 4^3 & 4^2 & 1 \times 13 = 13 & \multicolumn{1}{c}{34} \\
3 & \text{R} & 13^1 19^1 & 7^2 13^1 & 4^1 7^1 & 4^2 & 4^1 & 1 \times 19 = 19 & \multicolumn{1}{c}{23} \\
  & 19^1 & \text{R} & 7^1 13^1 & 7^1 & 4^1 & \text{---} & 1 \times 19 = 19 & \multicolumn{1}{c}{32} \\
2 & 19^1 31^0 & 13^1 19^1 & 7^1 13^1 & 7^1 & 4^1 & \text{R} & 0 \times 31 = 0\phantom{0} & \multicolumn{1}{c}{27} \\
  & \text{R} & 19^1 & 13^1 & 7^0 & \text{---} & 31^1 & 1 \times 31 = 31 & \multicolumn{1}{c}{19} \\
1 & 19^1 31^0 & 19^1 & 13^1 & 7^0 & \text{R} & 31^1 52^0 & 0 \times 52 = 0\phantom{0} & \smash{\raisebox{-1.1em}{$\left.\rule{0pt}{1.8em}\right\}\max(36, 31, 23)$}} \\
  & 19^1 31^0 & 19^1 & 13^1 & \text{---} & 52^0 & \text{R} & 0 \times 52 = 0\phantom{0} & \\
0 & 19^1 31^0 & 19^1 & 13^1 & \text{R} & 52^0 82^0 & 31^1 52^0 & 0 \times 82 = 0\phantom{0} & \\
  & (31^0) & (19^0) & \text{---} & 82^1 & \text{(R)} & (52^0) & 1 \times 82 = 82 & \multicolumn{1}{c}{0}
\end{array}$$

Unoverlapped rewinding occurs in three places: when the input tape T5 is being rewound ($82$ units), during the first half of the level $2$ phase ($27$ units), and during the final "dummy merge" phases in levels $1$ and $0$ ($36$ units). So we may estimate the time as $273t + 145r$; the corresponding amount for Algorithm D, $268t + 208r$, is almost always inferior.

Exercise 23 proves that the run lengths output during each phase are successively
$$4, 4, 7, 13, 19, 31, 52, 82, 133, \dots, \tag{24}$$
a sequence $\langle t_1, t_2, t_3, \dots \rangle$ satisfying the law
$$t_n = t_{n-2} + 2t_{n-3} + t_{n-4} \tag{25}$$
if we regard $t_n = 1$ for $n \le 0$. We can also analyze the optimum placement of dummy runs, by looking at strings of merge numbers as we did for standard

<!-- [Vol. 3 | Book Page 284 | PDF Page 295] -->
polyphase in Eq. (8):
$$\begin{array}{ccccccc}
\text{Level} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T6} & \begin{matrix} \text{Final} \\ \text{output on} \end{matrix} \\[4pt]
1 & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} & \text{---} & \text{T5} \\
2 & \texttt{1} & \texttt{1} & \texttt{1} & \text{---} & \texttt{1} & \text{T4} \\
3 & \texttt{21} & \texttt{21} & \texttt{2} & \texttt{2} & \texttt{1} & \text{T3} \\
4 & \texttt{2221} & \texttt{222} & \texttt{222} & \texttt{22} & \texttt{2} & \text{T2} \\
5 & \texttt{23222} & \texttt{23222} & \texttt{2322} & \texttt{23} & \texttt{222} & \text{T1} \\
6 & \texttt{333323222} & \texttt{33332322} & \texttt{333323} & \texttt{3333} & \texttt{2322} & \text{T6} \\
\multicolumn{7}{c}{\dotfill} \\
n & A_n & B_n & C_n & D_n & E_n & \text{T}(k) \\
n + 1 & (A''_n E_n + 1)B_n & (A''_n E_n + 1)C_n & (A''_n E_n + 1)D_n & A''_n E_n + 1 & A'_n & \text{T}(k - 1) \\
\multicolumn{7}{c}{\dotfill}
\end{array} \tag{26}$$
where $A_n = A'_n A''_n$, and $A''_n$ consists of the last $u_n$ merge numbers of $A_n$. The rule above for going from level $n$ to level $n + 1$ is valid for *any* scheme satisfying (22). When we define the $u$'s and $v$'s by (23), the strings $A_n, \dots, E_n$ can be expressed in the following rather simple way analogous to (9):
$$\begin{aligned}
A_n &= (W_{n-1}W_{n-2}W_{n-3}W_{n-4}) + 1, \\
B_n &= (W_{n-1}W_{n-2}W_{n-3}) + 1, \\
C_n &= (W_{n-1}W_{n-2}) + 1, \\
D_n &= (W_{n-1}) + 1, \\
E_n &= (W_{n-2}W_{n-3}) + 1,
\end{aligned} \tag{27}$$
where
$$\begin{aligned}
W_n &= (W_{n-3}W_{n-4}W_{n-2}W_{n-3}) + 1 \qquad \text{for } n > 0, \\
W_0 &= \texttt{0}, \qquad \text{and} \qquad W_n = \epsilon \quad \text{for } n < 0.
\end{aligned} \tag{28}$$
From these relations it is easy to make a detailed analysis of the six-tape case.

In general, when there are $T \ge 5$ tapes, we let $P = T - 2$, and we define the sequences $\langle u_n \rangle$, $\langle v_n \rangle$ by the rules
$$\begin{aligned}
v_{n+1} &= u_{n-1} + v_{n-1} + \dots + u_{n-r} + v_{n-r}, \\
u_n &= u_{n-r-1} + v_{n-r-1} + \dots + u_{n-P} + v_{n-P}, \qquad \text{for } n \ge 0,
\end{aligned} \tag{29}$$
where $r = \lfloor P/2 \rfloor$; $v_0 = 1$, and $u_n = v_n = 0$ for $n < 0$. So if $w_n = u_n + v_n$, we have
$$w_n = w_{n-2} + \dots + w_{n-r} + 2w_{n-r-1} + w_{n-r-2} + \dots + w_{n-P}, \qquad \text{for } n > 0; \tag{30}$$
$w_0 = 1$; and $w_n = 0$ for $n < 0$. The initial distribution on tapes for level $n + 1$ places $w_n + w_{n-1} + \dots + w_{n-P+k}$ runs on tape $k$, for $1 \le k \le P$, and $w_{n-1} + \dots + w_{n-r}$ on tape $T$; tape $T - 1$ is used for input. Then $u_n$ runs are merged to tape $T$ while $T - 1$ is being rewound; $v_n$ are merged to $T - 1$ while $T$ is rewinding; $u_{n-1}$ to $T - 1$ while $T - 2$ is rewinding; etc.

Table 6 shows the approximate behavior of this procedure when $S$ is not too small. The "Pass/phase" column indicates approximately how much of the entire file is being rewound during each half of a phase, and approximately how much of the file is being written during each full phase. *The tape splitting method is superior to standard polyphase on six or more tapes,* and probably also on five, at least for large $S$.

<!-- [Vol. 3 | Book Page 285 | PDF Page 296] -->

**Table 6**
APPROXIMATE BEHAVIOR OF POLYPHASE MERGE WITH TAPE SPLITTING

| Tapes | Phases | Passes | Pass/phase | Growth ratio |
|---:|:---|:---|:---:|:---:|
| 4 | $2.885\ln S + 0.000$ | $1.443\ln S + 1.000$ | 50% | $1.4142136$ |
| 5 | $2.078\ln S + 0.232$ | $0.929\ln S + 1.022$ | 45% | $1.6180340$ |
| 6 | $2.078\ln S - 0.170$ | $0.752\ln S + 1.024$ | 36% | $1.6180340$ |
| 7 | $1.958\ln S - 0.408$ | $0.670\ln S + 1.007$ | 34% | $1.6663019$ |
| 8 | $2.008\ln S - 0.762$ | $0.624\ln S + 0.994$ | 31% | $1.6454116$ |
| 9 | $1.972\ln S - 0.987$ | $0.595\ln S + 0.967$ | 30% | $1.6604077$ |
| 10 | $2.013\ln S - 1.300$ | $0.580\ln S + 0.941$ | 29% | $1.6433803$ |
| 20 | $2.069\ln S - 3.164$ | $0.566\ln S + 0.536$ | 27% | $1.6214947$ |

When $T = 4$ the procedure above would become essentially equivalent to balanced two-way merging, *without* overlapping the rewind time, since $w_{2n+1}$ would be $0$ for all $n$. So the entries in Table 6 for $T = 4$ have been obtained by making a slight modification, letting $v_2 = 0$, $u_1 = 1$, $v_1 = 0$, $u_0 = 0$, $v_0 = 1$, and $v_{n+1} = u_{n-1} + v_{n-1}$, $u_n = u_{n-2} + v_{n-2}$ for $n \ge 2$. This leads to a very interesting sorting scheme (see exercises 25 and 26).

### EXERCISES

**1.** $[16]$ Figure 69 shows the order in which runs $34$ through $65$ are distributed to five tapes with Algorithm D; in what order are runs $1$ through $33$ distributed?

▶ **2.** $[21]$ True or false: After two merge phases in Algorithm D (that is, on the second time we reach step D6), all dummy runs have disappeared.

▶ **3.** $[22]$ Prove that the condition $\texttt{D}[1] \ge \texttt{D}[2] \ge \dots \ge \texttt{D}[T]$ is always satisfied at the conclusion of step D4. Explain why this condition is important, in the sense that the mechanism of steps D2 and D3 would not work properly otherwise.

**4.** $[M20]$ Derive the generating functions (7).

**5.** $[HM26]$ (E. P. Miles, Jr., 1960.) For all $p \ge 2$, prove that the polynomial $f_p(z) = z^p - z^{p-1} - \dots - z - 1$ has $p$ distinct roots, of which exactly one has magnitude greater than unity. [*Hint:* Consider the polynomial $z^{p+1} - 2z^p + 1$.]

**6.** $[HM24]$ The purpose of this exercise is to consider how Tables 1, 5, and 6 were prepared. Assume that we have a merging pattern whose properties are characterized by polynomials $p(z)$ and $q(z)$ in the following way: (i) The number of initial runs present in a "perfect distribution" requiring $n$ merging phases is $[z^n]\,p(z)/q(z)$. (ii) The number of initial runs processed during these $n$ merging phases is $[z^n]\,p(z)/q(z)^2$. (iii) There is a "dominant root" $\alpha$ of $q(z^{-1})$ such that $q(\alpha^{-1}) = 0$, $q'(\alpha^{-1}) \ne 0$, $p(\alpha^{-1}) \ne 0$, and $q(\beta^{-1}) = 0$ implies that $\beta = \alpha$ or $|\beta| < |\alpha|$.

Prove that there is a number $\epsilon > 0$ such that, if $S$ is the number of runs in a perfect distribution requiring $n$ merging phases, and if $\rho S$ initial runs are processed during those phases, we have $n = a\ln S + b + O(S^{-\epsilon})$ and $\rho = c\ln S + d + O(S^{-\epsilon})$, where
$$\begin{gathered}
a = (\ln \alpha)^{-1}, \qquad b = -a\ln\left(\frac{p(\alpha^{-1})}{-q'(\alpha^{-1})}\right) - 1, \qquad c = a\,\frac{\alpha}{-q'(\alpha^{-1})}, \\
d = \frac{(b + 1)\alpha - p'(\alpha^{-1})/p(\alpha^{-1}) + q''(\alpha^{-1})/q'(\alpha^{-1})}{-q'(\alpha^{-1})}.
\end{gathered}$$

<!-- [Vol. 3 | Book Page 286 | PDF Page 297] -->
**7.** $[HM22]$ Let $\alpha_p$ be the dominant root of the polynomial $f_p(z)$ in exercise 5. What is the asymptotic behavior of $\alpha_p$ as $p \to \infty$?

**8.** $[M20]$ (E. Netto, 1901.) Let $N_m^{(p)}$ be the number of ways to express $m$ as an ordered sum of the integers $\{1, 2, \dots, p\}$. For example, when $p = 3$ and $m = 5$, there are $13$ ways, namely $1 + 1 + 1 + 1 + 1 = 1 + 1 + 1 + 2 = 1 + 1 + 2 + 1 = 1 + 1 + 3 = 1 + 2 + 1 + 1 = 1 + 2 + 2 = 1 + 3 + 1 = 2 + 1 + 1 + 1 = 2 + 1 + 2 = 2 + 2 + 1 = 2 + 3 = 3 + 1 + 1 = 3 + 2$. Show that $N_m^{(p)}$ is a generalized Fibonacci number.

**9.** $[M20]$ Let $K_m^{(p)}$ be the number of sequences of $m$ $0$s and $1$s such that there are no $p$ consecutive $1$s. For example, when $p = 3$ and $m = 5$ there are $24$ such sequences: `00000`, `00001`, `00010`, `00011`, `00100`, `00101`, `00110`, `01000`, `01001`, $\dots$, `11011`. Show that $K_m^{(p)}$ is a generalized Fibonacci number.

**10.** $[M27]$ (*Generalized Fibonacci number system.*) Prove that every nonnegative integer $n$ has a unique representation as a sum of distinct $p$th order Fibonacci numbers $F_j^{(p)}$, for $j \ge p$, subject to the condition that no $p$ consecutive Fibonacci numbers are used.

**11.** $[M24]$ Prove that the $n$th element of the string $Q_\infty$ in (12) is equal to the number of distinct Fibonacci numbers in the fifth-order Fibonacci representation of $n - 1$. [See exercise 10.]

▶ **12.** $[M18]$ Find a connection between powers of the matrix
$$\begin{pmatrix}
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 1 \\
1 & 1 & 1 & 1 & 1
\end{pmatrix}$$
and the perfect Fibonacci distributions in (1).

▶ **13.** $[22]$ Prove the following rather odd property of perfect Fibonacci distributions: When the final output will be on tape number $T$, the number of runs on each other tape is *odd*; when the final output will be on some tape other than $T$, the number of runs will be *odd* on that tape, and it will be *even* on the others. [See (1).]

**14.** $[M35]$ Let $T_n(x) = \sum_{k \ge 0} T_{nk} x^k$, where $T_n(x)$ is the polynomial defined in (16).
- a) Show that for each $k$ there is a number $n(k)$ such that $T_{1k} \le T_{2k} \le \dots \le T_{n(k)k} > T_{(n(k)+1), k} \ge \dots\,$.
- b) Given that $T_{n'k'} < T_{nk'}$ and $n' < n$, prove that $T_{n'k} \le T_{nk}$ for all $k \ge k'$.
- c) Prove that there is a nondecreasing sequence $\langle M_n \rangle$ such that $\Sigma_n(S) = \min_{j \ge 1} \Sigma_j(S)$ when $M_n \le S < M_{n+1}$, but $\Sigma_n(S) > \min_{j \ge 1} \Sigma_j(S)$ when $S \ge M_{n+1}$. [See (19).]

**15.** $[M43]$ Prove or disprove: $\Sigma_{n-1}(m) < \Sigma_n(m)$ implies that $\Sigma_n(m) \le \Sigma_{n+1}(m) \le \Sigma_{n+2}(m) \le \dots\,$. [Such a result would greatly simplify the calculation of Table 2.]

**16.** $[HM43]$ Determine the asymptotic behavior of the polyphase merge with optimum distribution of dummy runs.

**17.** $[32]$ Prove or disprove: There is a way to disperse runs for an optimum polyphase distribution in such a way that the distribution for $S + 1$ initial runs is formed by adding one run (on an appropriate tape) to the distribution for $S$ initial runs.

**18.** $[30]$ Does the optimum polyphase distribution produce the best possible merging pattern, in the sense that the total number of initial runs processed is minimized, if we insist that the initial runs be placed on at most $T - 1$ of the tapes? (Ignore rewind time.)

**19.** $[21]$ Make a table analogous to (1), for Caron's polyphase sort on six tapes.

<!-- [Vol. 3 | Book Page 287 | PDF Page 298] -->
**20.** $[M24]$ What generating functions for Caron's polyphase sort on six tapes correspond to (7) and to (16)? What relations, analogous to (9) and (27), define the strings of merge numbers?

**21.** $[11]$ What should appear on level $7$ in (26)?

**22.** $[M21]$ Each term of the sequence (24) is approximately equal to the sum of the previous two. Does this phenomenon hold for the remaining numbers of the sequence? Formulate and prove a theorem about $t_n - t_{n-1} - t_{n-2}$.

▶ **23.** $[29]$ What changes would be made to (25), (27), and (28), if (23) were changed to $v_{n+1} = u_{n-1} + v_{n-1} + u_{n-2}$, $u_n = v_{n-2} + u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4}$?

**24.** $[HM41]$ Compute the asymptotic behavior of the tape-splitting polyphase procedure, when $v_{n+1}$ is defined to be the sum of the first $q$ terms of $u_{n-1} + v_{n-1} + \dots + u_{n-P} + v_{n-P}$, for various $P = T - 2$ and for $0 \le q \le 2P$. (The text treats only the case $q = 2\lfloor P/2\rfloor$; see exercise 23.)

**25.** $[19]$ Show how the tape-splitting polyphase merge on four tapes, mentioned at the end of this section, would sort $32$ initial runs. (Give a phase-by-phase analysis like the $82$-run six-tape example in the text.)

**26.** $[M21]$ Analyze the behavior of the tape-splitting polyphase merge on four tapes, when $S = 2^n$ and when $S = 2^n + 2^{n-1}$. (See exercise 25.)

**27.** $[23]$ Once the initial runs have been distributed to tapes in a perfect distribution, the polyphase strategy is simply to "merge until empty": We merge runs from all nonempty input tapes until one of them has been entirely read; then we use that tape as the next output tape, and let the previous output tape serve as an input.

Does this merge-until-empty strategy always sort, no matter how the initial runs are distributed, as long as we distribute them onto at least two tapes? (One tape will, of course, be left empty so that it can be the first output tape.)

**28.** $[M26]$ The previous exercise defines a rather large family of merging patterns. Show that polyphase is the *best* of them, in the following sense: If there are six tapes, and if we consider the class of all initial distributions $(a, b, c, d, e)$ such that the merge-until-empty strategy requires at most $n$ phases to sort, then $a + b + c + d + e \le t_n$, where $t_n$ is the corresponding value for polyphase sorting (1).

**29.** $[M47]$ Exercise 28 shows that the polyphase distribution is optimal among all merge-until-empty patterns in the minimum-phase sense. But is it optimal also in the minimum-pass sense?

Let $a$ be relatively prime to $b$, and assume that $a + b$ is the Fibonacci number $F_n$. Prove or disprove the following conjecture due to R. M. Karp: The number of initial runs processed during the merge-until-empty pattern starting with distribution $(a, b)$ is greater than or equal to $\bigl((n - 5)F_{n+1} + (2n + 2)F_n\bigr)/5$. (The latter figure is achieved when $a = F_{n-1}$, $b = F_{n-2}$.)

**30.** $[42]$ Prepare a table analogous to Table 2, for the tape-splitting polyphase merge.

**31.** $[M22]$ (R. Kemp.) Let $K_d(n)$ be the number of $n$-node ordered trees in which every leaf is at distance $d$ from the root. For example, $K_3(8) = 7$ because of the trees

![Seven 8-node ordered trees with every leaf at distance 3 from the root in Exercise 31](../../assets/vol3/fig_5_4_2_ex31.png)

Show that $K_d(n)$ is a generalized Fibonacci number, and find a one-to-one correspondence between such trees and the ordered partitions considered in exercise 8.
