<!-- [Vol. 3 | Book Page 311 | PDF Page 322] -->

### \*5.4.5. The Oscillating Sort

A somewhat different approach to merge sorting was introduced by Sheldon Sobel in *JACM* **9** (1962), 372–375. Instead of starting with a distribution pass where all the initial runs are dispersed to tapes, he proposed an algorithm that oscillates back and forth between distribution and merging, so that much of the sorting takes place before the input has been completely examined.

<!-- [Vol. 3 | Book Page 312 | PDF Page 323] -->

Suppose, for example, that there are five tapes available for merging. Sobel's method would sort $16$ initial runs as follows:

| | Operation | T1 | T2 | T3 | T4 | T5 | Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Phase 1 | Distribute | $A_1$ | $A_1$ | $A_1$ | $A_1$ | — | $4$ |
| Phase 2 | Merge | — | — | — | — | $D_4$ | $4$ |
| Phase 3 | Distribute | — | $A_1$ | $A_1$ | $A_1$ | $D_4 A_1$ | $4$ |
| Phase 4 | Merge | $D_4$ | — | — | — | $D_4$ | $4$ |
| Phase 5 | Distribute | $D_4 A_1$ | — | $A_1$ | $A_1$ | $D_4 A_1$ | $4$ |
| Phase 6 | Merge | $D_4$ | $D_4$ | — | — | $D_4$ | $4$ |
| Phase 7 | Distribute | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $D_4 A_1$ | $4$ |
| Phase 8 | Merge | $D_4$ | $D_4$ | $D_4$ | — | $D_4$ | $4$ |
| Phase 9 | Merge | — | — | — | $A_{16}$ | — | $16$ |

Here, as in Section 5.4.4, we use $A_r$ and $D_r$ to stand respectively for ascending and descending runs of relative length $r$. The method begins by writing an initial run onto each of four tapes, and merges them (reading backwards) onto the fifth tape. Distribution resumes again, this time cyclically shifted one place to the right with respect to the tapes, and a second merge produces another run $D_4$. When four $D_4$'s have been formed in this way, an additional merge creates $A_{16}$. We could go on to create three more $A_{16}$'s, merging them into a $D_{64}$, and so on until the input is exhausted. It isn't necessary to know the length of the input in advance.

When the number of initial runs, $S$, is $4^m$, it is not difficult to see that this method processes each record exactly $m + 1$ times: once during the distribution, and $m$ times during a merge. When $S$ is between $4^{m-1}$ and $4^m$, we could assume that dummy runs are present, bringing $S$ up to $4^m$; hence the total sorting time would essentially amount to $\lceil \log_4 S \rceil + 1$ passes over all the data. This is just what would be achieved by a balanced sort on *eight* tapes; in general, oscillating sort with $T$ work tapes is equivalent to balanced merging with $2(T - 1)$ tapes, since it makes
$$\lceil \log_{T-1} S \rceil + 1$$
passes over the data. When $S$ is a power of $T - 1$, this is the best *any* $T$-tape method could possibly do, since it achieves the lower bound in Eq. 5.4.4–(9). On the other hand, when $S$ is
$$(T - 1)^{m-1} + 1,$$
just one higher than a power of $T - 1$, the method wastes nearly a whole pass.

Exercise 2 shows how to eliminate part of this penalty for non-perfect-powers $S$, by using a special ending routine. A further refinement was discovered in 1966 by Dennis L. Bencher, who called his procedure the "criss-cross merge" [see H. Wedekind, *Datenorganisation* (Berlin: W. de Gruyter, 1970), 164–166; see also *U.S. Patent 3540000* (1970)]. The main idea is to delay merging until more knowledge of $S$ has been gained. We shall discuss a slightly modified form of Bencher's original scheme.

<!-- [Vol. 3 | Book Page 313 | PDF Page 324] -->

This improved oscillating sort proceeds as follows:

| | Operation | T1 | T2 | T3 | T4 | T5 | Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Phase 1 | Distribute | — | $A_1$ | $A_1$ | $A_1$ | $A_1$ | $4$ |
| Phase 2 | Distribute | — | $A_1$ | $A_1 A_1$ | $A_1 A_1$ | $A_1 A_1$ | $3$ |
| Phase 3 | Merge | $D_4$ | — | $A_1$ | $A_1$ | $A_1$ | $4$ |
| Phase 4 | Distribute | $D_4 A_1$ | — | $A_1$ | $A_1 A_1$ | $A_1 A_1$ | $3$ |
| Phase 5 | Merge | $D_4$ | $D_4$ | — | $A_1$ | $A_1$ | $4$ |
| Phase 6 | Distribute | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $A_1 A_1$ | $3$ |
| Phase 7 | Merge | $D_4$ | $D_4$ | $D_4$ | — | $A_1$ | $4$ |
| Phase 8 | Distribute | $D_4 A_1$ | $D_4 A_1$ | $D_4 A_1$ | — | $A_1$ | $3$ |
| Phase 9 | Merge | $D_4$ | $D_4$ | $D_4$ | $D_4$ | — | $4$ |

We do not merge the $D_4$'s into an $A_{16}$ at this point (unless the input happens to be exhausted); only after building up to

| | Operation | T1 | T2 | T3 | T4 | T5 | Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Phase 15 | Merge | $D_4 D_4$ | $D_4 D_4$ | $D_4 D_4$ | $D_4$ | — | $4$ |

will we get

| | Operation | T1 | T2 | T3 | T4 | T5 | Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Phase 16 | Merge | $D_4$ | $D_4$ | $D_4$ | — | $A_{16}$ | $16$ |

The second $A_{16}$ will occur after three more $D_4$'s have been made,

| | Operation | T1 | T2 | T3 | T4 | T5 | Cost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Phase 22 | Merge | $D_4 D_4$ | $D_4 D_4$ | $D_4$ | — | $A_{16} D_4$ | $4$ |
| Phase 23 | Merge | $D_4$ | $D_4$ | — | $A_{16}$ | $A_{16}$ | $16$ |

and so on (compare with Phases 1–5). The advantage of Bencher's scheme can be seen for example if there are only five initial runs: Oscillating sort as modified in exercise 2 would do a four-way merge (in Phase 2) followed by a two-way merge, for a total cost of $4 + 4 + 1 + 5 = 14$, while Bencher's scheme would do a two-way merge (in Phase 3) followed by a four-way merge, for a total cost of $4 + 1 + 2 + 5 = 12$. Both methods also involve a small additional cost, namely one unit of rewind before the final merge.

A precise description of Bencher's method appears in Algorithm B below. Unfortunately it seems to be a procedure that is harder to understand than to code; it is much easier to explain the technique to a computer than to a computer scientist! This is partly because it is an inherently recursive method that has been expressed in iterative form and then optimized somewhat; the reader may find it necessary to trace through the operation of this algorithm several times before discovering what is really going on.

**Algorithm B** (*Oscillating sort with "criss-cross" distribution*). This algorithm takes initial runs and disperses them to tapes, occasionally interrupting the distribution process in order to merge some of the tape contents. The algorithm uses $P$-way merging, assuming that $T = P + 1 \ge 3$ tape units are available—*not* counting the unit that may be necessary to hold the input data. The tape units must allow reading in both forward and backward directions, and they are designated by the numbers $0, 1, \dots, P$. The following tables are maintained:

<!-- [Vol. 3 | Book Page 314 | PDF Page 325] -->

- `D`[$j$], $0 \le j \le P$: Number of dummy runs assumed to be present at the end of tape $j$.
- `A`[$l, j$], $0 \le l \le L$, $0 \le j \le P$: Here $L$ is a number such that at most $P^{L+1}$ initial runs will be input. When $\text{A}[l, j] = k \ge 0$, a run of nominal length $P^k$ is present on tape $j$, corresponding to "level $l$" of the algorithm's operation. This run is ascending if $k$ is even, descending if $k$ is odd. When $\text{A}[l, j] < 0$, level $l$ does not use tape $j$.

The statement "Write an initial run on tape $j$" is an abbreviation for the following operations:
> Set $\text{A}[l, j] \leftarrow 0$. If the input is exhausted, increase $\text{D}[j]$ by $1$; otherwise write an initial run (in ascending order) onto tape $j$.

The statement "Merge to tape $j$" is an abbreviation for the following operations:
> If $\text{D}[i] > 0$ for all $i \ne j$, decrease $\text{D}[i]$ by $1$ for all $i \ne j$ and increase $\text{D}[j]$ by $1$. Otherwise merge one run to tape $j$, from all tapes $i \ne j$ such that $\text{D}[i] = 0$, and decrease $\text{D}[i]$ by $1$ for all other $i \ne j$.

![Fig. 77. Oscillating sort, with a "criss-cross" distribution.](../../assets/vol3/fig77_oscillating_sort_flowchart.png)

**Fig. 77.** Oscillating sort, with a "criss-cross" distribution.

- **B1.** [Initialize.] Set $\text{D}[j] \leftarrow 0$ for $0 \le j \le P$. Set $\text{A}[0, 0] \leftarrow -1$, $l \leftarrow 0$, $q \leftarrow 0$. Then write an initial run on tape $j$, for $1 \le j \le P$.
- **B2.** [Input complete?] (At this point tape $q$ is empty and the other tapes contain at most one run each.) If there is more input, go on to step B3. But if the input is exhausted, rewind all tapes $j \ne q$ such that $\text{A}[0, j]$ is even; then merge to tape $q$, reading forwards on tapes just rewound, and reading backwards on the other tapes. This completes the sort, with the output in ascending order on tape $q$.
- **B3.** [Begin new level.] Set $l \leftarrow l + 1$, $r \leftarrow q$, $s \leftarrow 0$, and $q \leftarrow (q + 1) \bmod T$. Write an initial run on tape $(q + j) \bmod T$, for $1 \le j \le T - 2$. (Thus an initial run is written onto each tape except tapes $q$ and $r$.) Set $\text{A}[l, q] \leftarrow -1$ and $\text{A}[l, r] \leftarrow -2$.
- **B4.** [Ready to merge?] If $\text{A}[l - 1, q] \ne s$, go back to step B3.

<!-- [Vol. 3 | Book Page 315 | PDF Page 326] -->

- **B5.** [Merge.] (At this point $\text{A}[l - 1, q] = \text{A}[l, j] = s$ for all $j \ne q$, $j \ne r$.) Merge to tape $r$, reading backwards. (See the definition of this operation above.) Then set $s \leftarrow s + 1$, $l \leftarrow l - 1$, $\text{A}[l, r] \leftarrow s$, and $\text{A}[l, q] \leftarrow -1$. Set $r \leftarrow (2q - r) \bmod T$. (In general, we have $r = (q - 1) \bmod T$ when $s$ is even, $r = (q + 1) \bmod T$ when $s$ is odd.)
- **B6.** [Is level complete?] If $l = 0$, go to B2. Otherwise if $\text{A}[l, j] = s$ for all $j \ne q$ and $j \ne r$, go to B4. Otherwise return to B3. $\blacksquare$

We can use a "recursion induction" style of proof to show that this algorithm is valid, just as we have done for Algorithm 2.3.1T. Suppose that we begin at step B3 with $l = l_0$, $q = q_0$, $s_+ = \text{A}[l_0, (q_0 + 1) \bmod T]$, and $s_- = \text{A}[l_0, (q_0 - 1) \bmod T]$; and assume furthermore that either $s_+ = 0$ or $s_- = 1$ or $s_+ = 2$ or $s_- = 3$ or $\dots\,$. It is possible to verify by induction that the algorithm will eventually get to step B5 without changing rows $0$ through $l_0$ of `A`, and with $l = l_0 + 1$, $q = q_0 \pm 1$, $r = q_0$, and $s = s_+$ or $s_-$, where we choose the $+$ sign if $s_+ = 0$ or ($s_+ = 2$ and $s_- \ne 1$) or ($s_+ = 4$ and $s_- \ne 1, 3$) or $\dots$, and we choose the $-$ sign if ($s_- = 1$ and $s_+ \ne 0$) or ($s_- = 3$ and $s_+ \ne 0, 2$) or $\dots\,$. The proof sketched here is not very elegant, but the algorithm has been stated in a form more suited to implementation than to verification.

Figure 78 shows the efficiency of Algorithm B, in terms of the average number of times each record is merged as a function of the number $S$ of initial runs, assuming that the initial runs are approximately equal in length. (Corresponding graphs for polyphase and cascade sort have appeared in Figs. 70 and 74.) A slight improvement, mentioned in exercise 3, has been used in preparing this chart.

A related method called the *gyrating sort* was developed by R. M. Karp, based on the theory of preorder merging that we have discussed in Section 5.4.4; see *Combinatorial Algorithms*, edited by Randall Rustin (Algorithmics Press, 1972), 21–29.

**Reading forwards.** The oscillating sort pattern appears to require a read-backwards capability, since we need to store long runs somewhere as we merge newly input short runs. However, M. A. Goetz [*Proc. AFIPS Spring Joint Comp. Conf.* **25** (1964), 599–607] has discovered a way to perform an oscillating sort using only forward reading and simple rewinding. His method is radically different from the other schemes we have seen in this chapter, in two ways:
- **a)** Data is sometimes written at the front of the tape, with the understanding that the existing data in the *middle* of the tape is not destroyed.
- **b)** All initial runs have a fixed maximum length.

Condition (a) violates the first-in-first-out property we have assumed to be characteristic of forward reading, but it can be implemented reliably if a sufficient amount of blank tape is left between runs and if parity errors are ignored at appropriate times. Condition (b) tends to be somewhat incompatible with an efficient use of replacement selection.

Goetz's read-forward oscillating sort has the somewhat dubious distinction of being one of the first algorithms to be patented as an algorithm instead of as a

<!-- [Vol. 3 | Book Page 316 | PDF Page 327] -->

physical device [*U.S. Patent 3380029* (1968)]; unless successfully contested, such a patent makes it illegal to use the algorithm in a program without permission of the patentee. Bencher's read-backward oscillating sort technique was patented by IBM several years later. [Alas, we have reached the end of the era when the joy of discovering a new algorithm was satisfaction enough! Fortunately the oscillating sort isn't especially good; let's hope that community-minded folks who invent the best algorithms continue to make their ideas freely available. Of course the specter of people keeping new techniques completely secret is far worse than the public appearance of algorithms that are proprietary for a limited time.]

The central idea in Goetz's method is to arrange things so that each tape begins with a run of relative length $1$, followed by one of relative length $P$, then $P^2$, etc. For example, when $T = 5$ the sort begins as follows, using "$.$" to indicate the current position of the read-write head on each tape:

| | Operation | T1 | T2 | T3 | T4 | T5 | "Cost" | Remarks |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Phase 1 | Distribute | $.A_1$ | $.A_1$ | $.A_1$ | $.A_1$ | $A_1.$ | $5$ | [T5 not rewound] |
| Phase 2 | Merge | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $4$ | [Now rewind all] |
| Phase 3 | Distribute | $.A_1$ | $.A_1$ | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $4$ | [T4 not rewound] |
| Phase 4 | Merge | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $4$ | [Now rewind all] |
| Phase 5 | Distribute | $.A_1$ | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T3 not rewound] |
| Phase 6 | Merge | $\not\!\!A_1.$ | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [Now rewind all] |
| Phase 7 | Distribute | $.A_1$ | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T2 not rewound] |
| Phase 8 | Merge | $\not\!\!A_1.$ | $A_1\;A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [Now rewind all] |
| Phase 9 | Distribute | $A_1.$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $.A_1\;A_4$ | $4$ | [T1 not rewound] |
| Phase 10 | Merge | $A_1 A_4.$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $\not\!\!A_1.A_4$ | $4$ | [No rewinding] |
| Phase 11 | Merge | $A_1 A_4 A_{16}.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $\not\!\!A_1\;\not\!\!A_4.$ | $16$ | [Now rewind all] |

And so on. During Phase 1, T1 was rewinding while T2 was receiving its input, then T2 was rewinding while T3 was receiving input, etc. Eventually, when the input is exhausted, dummy runs will start to appear, and we will sometimes need to imagine that they were written explicitly on the tape at full length. For example, if $S = 18$, the $A_1$'s on T4 and T5 would be dummies during Phase 9; we would have to skip forwards on T4 and T5 while merging from T2 and T3 to T1 during Phase 10, because we have to get to the $A_4$'s on T4 and T5 in preparation for Phase 11. On the other hand, the dummy $A_1$ on T1 need not appear explicitly. Thus the "endgame" is a bit tricky.

Another example of this method appears in the next section.

### EXERCISES

**1.** $[22]$ The text illustrates Sobel's original oscillating sort for $T = 5$ and $S = 16$. Give a precise specification of an algorithm that generalizes the procedure, sorting $S = P^L$ initial runs on $T = P + 1 \ge 3$ tapes. Strive for simplicity.

**2.** $[24]$ If $S = 6$ in Sobel's original method, we could pretend that $S = 16$ and that $11$ dummy runs were present. Then Phase 3 in the text's example would put dummy runs $A_0$ on T4 and T5; Phase 4 would merge the $A_1$'s on T2 and T3 into a $D_2$ on T1; Phases 5–8 would do nothing; and Phase 9 would produce $A_6$ on T4. It would be better

<!-- [Vol. 3 | Book Page 317 | PDF Page 328] -->

![Fig. 78. Efficiency of oscillating sort, using the technique of Algorithm B and exercise 3.](../../assets/vol3/fig78_oscillating_sort_efficiency.png)

**Fig. 78.** Efficiency of oscillating sort, using the technique of Algorithm B and exercise 3.

to rewind T2 and T3 just after Phase 3, then to produce $A_6$ immediately on T4 by three-way merging.

Show how to modify the algorithm of exercise 1, so that an improved ending like this is obtained when $S$ is not a perfect power of $P$.

**3.** $► [29]$ Prepare a chart showing the behavior of Algorithm B when $T = 3$, assuming that there are nine initial runs. Show that the procedure is obviously inefficient in one place, and prescribe corrections to Algorithm B that will remedy the situation.

**4.** $[21]$ Step B3 sets $\text{A}[l, q]$ and $\text{A}[l, r]$ to negative values. Show that one of these two operations is always superfluous, since the corresponding `A` table entry is never looked at.

**5.** $[M25]$ Let $S$ be the number of initial runs present in the input to Algorithm B. Which values of $S$ require *no rewinding* in step B2?
