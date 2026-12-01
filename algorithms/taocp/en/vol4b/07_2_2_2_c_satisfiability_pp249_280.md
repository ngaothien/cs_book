<!-- [Vol. 4B | Book Page 249 | PDF Page 269] -->
<a id="page-249"></a>

**Table 3**  
THE FIRST LEVELS OF A MODERATE-SIZE TRAIL

$$\begin{array}{r@{\quad}c@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\quad}c}
\hline
t & L_t & \text{level} & \text{reason} & t & L_t & \text{level} & \text{reason} & t & L_t & \text{level} & \text{reason} \\
\hline
0 & \overline{53} & 1 & \Lambda & 15 & 70 & 11 & 70\,36\,53 & 30 & 08 & 15 & 08\,46\,27 \\
1 & 55 & 2 & \Lambda & 16 & 35 & 12 & \Lambda & 31 & 65 & 15 & 65\,46\,27 \\
2 & 44 & 3 & \Lambda & 17 & \underline{39} & 13 & \Lambda & 32 & \underline{60} & 15 & 60\,46\,53 \\
3 & 54 & 4 & \Lambda & 18 & \overline{37} & 14 & \Lambda & 33 & \overline{50} & 15 & ** \\
4 & 43 & 5 & \Lambda & 19 & 38 & 14 & 38\,37\,36 & 34 & 64 & 15 & 64\,50\,36 \\
5 & 30 & 6 & \Lambda & 20 & 47 & 14 & 47\,37\,27 & 35 & 22 & 15 & 22\,50\,36 \\
6 & 34 & 7 & \Lambda & 21 & 17 & 14 & 17\,37\,27 & 36 & 24 & 15 & 24\,50\,37 \\
7 & 45 & 8 & \Lambda & 22 & 32 & 14 & 32\,37\,27 & 37 & 42 & 15 & 42\,50\,46 \\
8 & \underline{40} & 9 & \Lambda & 23 & 69 & 14 & 69\,37\,53 & 38 & 48 & 15 & 48\,50\,46 \\
9 & \overline{27} & 10 & \Lambda & 24 & \underline{21} & 14 & 21\,37\,53 & 39 & 73 & 15 & 73\,50\,27 \\
10 & 79 & 10 & 79\,53\,27 & 25 & \overline{46} & 15 & \Lambda & 40 & 04 & 15 & 04\,50\,27 \\
11 & \underline{01} & 10 & 01\,27\,53 & 26 & 28 & 15 & 28\,46\,37 & 41 & 63 & 15 & 63\,50\,37 \\
12 & \overline{36} & 11 & \Lambda & 27 & 41 & 15 & 41\,46\,36 & 42 & 33 & 16 & \Lambda \\
13 & 18 & 11 & 18\,36\,27 & 28 & 26 & 15 & 26\,46\,36 & 43 & \underline{51} & 17 & \Lambda \\
14 & 19 & 11 & 19\,36\,53 & 29 & 56 & 15 & 56\,46\,36 & 44 & \overline{57} & 18 & \Lambda \\
\hline
\end{array}$$

(Here $**$ denotes the previously learned clause $\overline{50}\,\overline{26}\,27\,\overline{30}\,\overline{32}\,\overline{35}\,\overline{38}\,\overline{40}\,\overline{41}\,\overline{44}\,\overline{45}\,\overline{47}\,\overline{50}\,\overline{55}\,\overline{60}\,\overline{65}\,\overline{70}$.)

launched with the decision $L_{44} = \overline{57}$; and that decision will trigger the setting of many more literals $15$, $49$, $61$, $68$, $77$, $78$, $87$, $\overline{96}$, $\dots$, eventually leading to a conflict when trying to set $L_{67}$. The conflict clause turns out to have length 22:

$$53\,27\,36\,\overline{70}\,\overline{35}\,37\,\overline{69}\,\overline{21}\,46\,\overline{28}\,\overline{56}\,\overline{65}\,\overline{60}\,50\,\overline{64}\,\overline{24}\,\overline{42}\,\overline{73}\,\overline{63}\,\overline{33}\,\overline{51}\,57\,. \tag{115}$$

(Its literals are shown here in order of the appearance of their complements in the trail.) When we see such a monster clause, we might well question whether we really want to "learn" such an obscure fact!

A closer look, however, reveals that many of the literals in $(115)$ are redundant. For example, $\overline{70}$ can safely be deleted, because its reason is '$70\,\underline{36}\,53$'; both $36$ and $53$ already appear in $(115)$, hence $(115) \diamond (70\,36\,53)$ gets rid of $\overline{70}$. Indeed, more than half of the literals in this example are redundant, and $(115)$ can be simplified to the much shorter and more memorable clause

$$53\,27\,36\,\overline{35}\,37\,46\,50\,\overline{33}\,\overline{51}\,57\,. \tag{116}$$

Exercise 257 explains how to discover such simplifications, which turn out to be quite important in practice. For example, the clauses learned while proving $\textit{waerden}(3, 10; 97)$ unsatisfiable had an average length of $19.9$ before simplification, but only $11.2$ after; simplification made the algorithm run about 33% faster.

Most of the computation time of a CDCL solver is devoted to unit propagation. Thus we need to know when the value of a literal has been forced by previous assignments, and we hope to know it quickly. The idea of "lazy data structures," used above in Algorithm D, works nicely for this purpose, in the presence of long clauses, provided that we extend it so that every clause now has *two* watched literals instead of one. If we know that the first two literals of a clause are not false, then we needn't look at this clause until one of them becomes false, even

<!-- [Vol. 4B | Book Page 250 | PDF Page 270] -->
<a id="page-250"></a>

though other literals in the clause might be repeatedly veering between transient states of true, false, and undefined. And when a watchee does become false, we'll try to swap it with a nonfalse partner that can be watched instead. Propagations or conflicts will arise only when all of the remaining literals are false.

Algorithm C below therefore represents clauses with the following data structures: A monolithic array called `MEM` is assumed to be large enough to hold all of the literals in all of the clauses, interspersed with control information. Each clause $c = l_0 \lor l_1 \lor \dots \lor l_{k-1}$ with $k > 1$ is represented by its starting position in `MEM`, with $\texttt{MEM}[c + j] = l_j$ for $0 \le j < k$. Its two watched literals are $l_0$ and $l_1$, and its size $k$ is stored in $\texttt{MEM}[c - 1]$. Unit clauses, for which $k = 1$, are treated differently; they appear in level $0$ of the trail, not in `MEM`.

A learned clause $c$ can be distinguished from an initial clause because it has a relatively high number, with $\texttt{MINL} \le c < \texttt{MAXL}$. Initially `MAXL` is set equal to `MINL`, the smallest cell in `MEM` that is available for learned clauses; then `MAXL` grows as new clauses are added to the repertoire. The set of learned clauses is periodically culled, so that the less desirable ones don't clutter up memory and slow things down. Additional information about a learned clause $c$ is kept in $\texttt{MEM}[c - 4]$ and $\texttt{MEM}[c - 5]$, to help with this recycling process (see below).

Individual literals $x_k$ and $\bar{x}_k$, for $1 \le k \le n$, are represented internally by the numbers $2k$ and $2k + 1$ as in $(57)$ above. And each of these $2n$ literals $l$ has a list pointer $W_l$, which begins a linked list of the clauses in which $l$ is watched. We have $W_l = 0$ if there is no such clause; but if $W_l = c > 0$, the next link in this "watch list" is in $\texttt{MEM}[c - 2]$ if $l = l_0$, in $\texttt{MEM}[c - 3]$ if $l = l_1$. [See Armin Biere, *Journal on Satisfiability, Boolean Modeling and Comp.* **4** (2008), 75–97.]

For example, the first few cells of `MEM` might contain the following data when we are representing the clauses $(9)$ of $\textit{waerden}(3, 3; 9)$:

$$\begin{array}{r@{\;=\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c@{\;\;}c}
i & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & \dots \\
\texttt{MEM}[i] & 9 & 45 & 3 & 2 & 4 & 6 & 15 & 51 & 3 & 4 & 6 & 8 & 21 & 45 & 3 & 6 & 8 & 10 & \dots
\end{array}$$

(Clause $3$ is '$123$', clause $9$ is '$234$', clause $15$ is '$345$', $\dots$, clause $45$ is '$135$', clause $51$ is '$246$', $\dots$; the watch lists for literals $x_1, x_2, x_3, x_4$ begin respectively at $W_2 = 3$, $W_4 = 3$, $W_6 = 9$, $W_8 = 15$.)

The other major data structures of Algorithm C are focused on variables, not clauses. Each variable $x_k$ for $1 \le k \le n$ has six current attributes $\texttt{S}(k)$, $\texttt{VAL}(k)$, $\texttt{OVAL}(k)$, $\texttt{TLOC}(k)$, $\texttt{HLOC}(k)$, and $\texttt{ACT}(k)$, which interact as follows: $\texttt{S}(k)$ is the "stamp" that's used during clause formation. If neither $x_k$ nor $\bar{x}_k$ appears in the current trail, then $\texttt{VAL}(k) = -1$, and we say that $x_k$ and its two literals are "free." But if $L_t = l$ is a literal of the trail, belonging to level $d$, we have

$$\texttt{VAL}(|l|) = 2d + (l \mathbin{\&} 1) \quad\text{and}\quad \texttt{TLOC}(|l|) = t, \qquad \text{where } |l| = l \gg 1, \tag{117}$$

and we say that $l$ is "true" and $\bar{l}$ is "false." Thus a given literal $l$ is false if and only if $\texttt{VAL}(|l|)$ is nonnegative and $\texttt{VAL}(|l|) + l$ is odd. In most cases a watched literal is not false; but there are exceptions to this rule (see exercise 265). The "reason" for literal $l$'s current value is kept in variable $R_l$.

<!-- [Vol. 4B | Book Page 251 | PDF Page 271] -->
<a id="page-251"></a>

The attributes $\texttt{ACT}(k)$ and $\texttt{HLOC}(k)$ tell the algorithm how to select the next decision variable. Each variable $x_k$ has an *activity* score $\texttt{ACT}(k)$, which heuristically estimates its desirability for branching. All of the free variables, and possibly others, are kept in an array called `HEAP`, which is arranged so that

$$\texttt{ACT}(\texttt{HEAP}[j]) \le \texttt{ACT}(\texttt{HEAP}[(j - 1) \gg 1]) \qquad \text{for } 0 < j < h \tag{118}$$

when it contains $h$ elements (see Section 5.2.3). Thus $\texttt{HEAP}[0]$ will always be a free variable of maximum activity, if it is free; so it's the variable that will be chosen to govern the decision when the trail starts to acquire a new level.

Activity scores help the algorithm to focus on recent conflicts. Suppose, for example, that $M = 100$ conflicts have been resolved, hence 100 clauses have been learned. Suppose further that $x_j$ or $\bar{x}_j$ was stamped while resolving the conflicts numbered $3$, $47$, $95$, $99$, and $100$; but $x_k$ or $\bar{x}_k$ was stamped during conflicts $41$, $87$, $94$, $95$, $96$, and $97$. We could express their recent activity by computing

$$\texttt{ACT}(j) = \rho^0 + \rho^1 + \rho^5 + \rho^{53} + \rho^{97}, \qquad \texttt{ACT}(k) = \rho^3 + \rho^4 + \rho^5 + \rho^6 + \rho^{13} + \rho^{59},$$

where $\rho$ is a damping factor (say $\rho = .95$), because $100 - 100 = 0$, $100 - 99 = 1$, $100 - 95 = 5$, $\dots$, $100 - 41 = 59$. In this particular case $j$ would be considered to be less active than $k$ unless $\rho$ is less than about $.8744$.

In order to update the activity scores according to this measure, we would have to do quite a bit of recomputation whenever a new conflict occurs: The new scores would require us to multiply all $n$ of the old scores by $\rho$, then to increase the activity of every newly stamped variable by $1$. But there's a much better way, namely to compute $\rho^{-M} = \rho^{-100}$ times the scores shown above:

$$\texttt{ACT}(j) = \rho^{-3} + \rho^{-47} + \rho^{-95} + \rho^{-99} + \rho^{-100}, \quad \texttt{ACT}(k) = \rho^{-41} + \dots + \rho^{-96} + \rho^{-97}.$$

These newly scaled scores, suggested by Niklas Eén, give us the same information about the relative activity of each variable; and they're updated easily, because we need to do only one addition per stamped variable when resolving conflicts.

The only problem is that the new scores can become really huge, because $\rho^{-M}$ can cause floating point overflow after the number $M$ of conflicts becomes large. The remedy is to *divide* them all by $10^{100}$, say, whenever any variable gets a score that exceeds $10^{100}$. The `HEAP` needn't change, since $(118)$ still holds.

During the algorithm the variable `DEL` holds the current scaling factor $\rho^{-M}$, divided by $10^{100}$ each time all of the activities have been rescaled.

Finally, the parity of $\texttt{OVAL}(k)$ is used to control the polarity of each new decision in step C6. Algorithm C starts by simply making each $\texttt{OVAL}(k)$ odd, although other initialization schemes are possible. Afterwards it sets $\texttt{OVAL}(k) \leftarrow \texttt{VAL}(k)$ whenever $x_k$ leaves the trail and becomes free, as recommended by D. Frost and R. Dechter [*AAAI Conf.* **12** (1994), 301–306] and independently by K. Pipatsrisawat and A. Darwiche [*LNCS* **4501** (2007), 294–299], because experience has shown that the recently forced polarities tend to remain good. This technique is called "sticking" or "progress saving" or "phase saving."

Algorithm C is based on the framework of a pioneering CDCL solver called Chaff, and on an early descendant of Chaff called MiniSAT that was developed by N. Eén and N. Sörensson [*LNCS* **2919** (2004), 502–518].

<!-- [Vol. 4B | Book Page 252 | PDF Page 272] -->
<a id="page-252"></a>

**Algorithm C** (*Satisfiability by CDCL*). Given a set of clauses on $n$ Boolean variables, this algorithm finds a solution $L_0 L_1 \dots L_{n-1}$ if and only if the clauses are satisfiable, meanwhile discovering $M$ new ones that are consequences of the originals. After discovering $M_{\text{p}}$ new clauses, it will purge some of them from its memory and reset $M_{\text{p}}$; after discovering $M_{\text{f}}$ of them, it will flush part of its trail, reset $M_{\text{f}}$, and start over. (Details of purging and flushing will be discussed later.)

- **C1.** [Initialize.] Set $\texttt{VAL}(k) \leftarrow \texttt{OVAL}(k) \leftarrow \texttt{TLOC}(k) \leftarrow -1$, $\texttt{ACT}(k) \leftarrow \texttt{S}(k) \leftarrow 0$, $R_{2k} \leftarrow R_{2k+1} \leftarrow \Lambda$, $\texttt{HLOC}(k) \leftarrow p_k - 1$, and $\texttt{HEAP}[p_k - 1] \leftarrow k$, for $1 \le k \le n$, where $p_1 \dots p_n$ is a random permutation of $\{1, \dots, n\}$. Then input the clauses into `MEM` and the watch lists, as described above. Put the distinct unit clauses into $L_0 L_1 \dots L_{F-1}$; but terminate unsuccessfully if there are contradictory clauses $(l)$ and $(\bar{l})$. Set `MINL` and `MAXL` to the first available position in `MEM`. (See exercise 260.) Set $i_0 \leftarrow d \leftarrow s \leftarrow M \leftarrow G \leftarrow 0$, $h \leftarrow n$, $\texttt{DEL} \leftarrow 1$.
- **C2.** [Level complete?] (The trail $L_0 \dots L_{F-1}$ now contains all of the literals that are forced by $L_0 \dots L_{G-1}$.) Go to C5 if $G = F$.
- **C3.** [Advance $G$.] Set $l \leftarrow L_G$ and $G \leftarrow G + 1$. Then do step C4 for all $c$ in the watch list of $\bar{l}$, unless that step detects a conflict and jumps to C7. If there is no conflict, return to C2. (See exercise 261.)
- **C4.** [Does $c$ force a unit?] Let $l_0 l_1 \dots l_{k-1}$ be the literals of clause $c$, where $l_1 = \bar{l}$. (Swap $l_0 \leftrightarrow l_1$ if necessary.) If $l_0$ is true, do nothing. Otherwise look for a literal $l_j$ with $1 < j < k$ that is not false. If such a literal is found, move $c$ to the watch list of $l_j$. But if $l_2, \dots, l_{k-1}$ are all false, jump to C7 if $l_0$ is also false. On the other hand if $l_0$ is free, make it true by setting $L_F \leftarrow l_0$, $\texttt{TLOC}(|l_0|) \leftarrow F$, $\texttt{VAL}(|l_0|) \leftarrow 2d + (l_0 \mathbin{\&} 1)$, $R_{l_0} \leftarrow c$, and $F \leftarrow F + 1$.
- **C5.** [New level?] If $F = n$, terminate successfully. Otherwise if $M \ge M_{\text{p}}$, prepare to purge excess clauses (see below). Otherwise if $M \ge M_{\text{f}}$, flush literals as explained below and return to C2. Otherwise set $d \leftarrow d + 1$ and $i_d \leftarrow F$.
- **C6.** [Make a decision.] Set $k \leftarrow \texttt{HEAP}[0]$ and delete $k$ from the heap (see exercises 262 and 266). If $\texttt{VAL}(k) \ge 0$, repeat this step. Otherwise set $l \leftarrow 2k + (\texttt{OVAL}(k) \mathbin{\&} 1)$, $\texttt{VAL}(k) \leftarrow 2d + (\texttt{OVAL}(k) \mathbin{\&} 1)$, $L_F \leftarrow l$, $\texttt{TLOC}(|l|) \leftarrow F$, $R_l \leftarrow \Lambda$, and $F \leftarrow F + 1$. (At this point $F = G + 1$.) Go to C3.
- **C7.** [Resolve a conflict.] Terminate unsuccessfully if $d = 0$. Otherwise use the conflict clause $c$ to construct a new clause $\bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$ as described above. Set $\texttt{ACT}(|l|) \leftarrow \texttt{ACT}(|l|) + \texttt{DEL}$ for all literals $l$ stamped during this process; also set $d'$ to the maximum level occupied by $\{b_1, \dots, b_r\}$ in the trail. (See exercise 263. Increasing $\texttt{ACT}(|l|)$ may also change `HEAP`.)
- **C8.** [Backjump.] While $F > i_{d'+1}$, do the following: Set $F \leftarrow F - 1$, $l \leftarrow L_F$, $k \leftarrow |l|$, $\texttt{OVAL}(k) \leftarrow \texttt{VAL}(k)$, $\texttt{VAL}(k) \leftarrow -1$, $R_l \leftarrow \Lambda$; and if $\texttt{HLOC}(|l|) < 0$ insert $k$ into `HEAP` (see exercise 262). Then set $G \leftarrow F$ and $d \leftarrow d'$.
- **C9.** [Learn.] If $d > 0$, set $c \leftarrow \texttt{MAXL}$, store the new clause in `MEM` at position $c$, and advance `MAXL` to the next available position in `MEM`. (Exercise 263 gives full details.) Set $M \leftarrow M + 1$, $L_F \leftarrow \bar{l}'$, $\texttt{VAL}(|l'|) \leftarrow 2d + (\bar{l}' \mathbin{\&} 1)$, $\texttt{TLOC}(|l'|) \leftarrow F$, $R_{\bar{l}'} \leftarrow c$, $F \leftarrow F + 1$, $\texttt{DEL} \leftarrow \texttt{DEL}/\rho$, and return to C3. $\blacksquare$

<!-- [Vol. 4B | Book Page 253 | PDF Page 273] -->
<a id="page-253"></a>

The high-level operations on data structures in this algorithm are spelled out in terms of elementary low-level steps in exercises 260–263. Exercises 266–271 discuss simple enhancements that were made in the experiments reported below.

*Reality check:* Although detailed statistics about the performance of Algorithm C on a wide variety of problems will be presented later, a few examples of typical behavior will help now to clarify how the method actually works in practice. Random choices make the running time of this algorithm more variable than it was in Algorithms A, B, D, or L; sometimes we're lucky, sometimes we're not.

In the case of $\textit{waerden}(3, 10; 97)$, the modest 97-variable-and-2779-clause problem that was considered in Table 3, nine test runs of Algorithm C established unsatisfiability after making between 250 and 300 million memory accesses; the median was $272\text{ M}\mu$. (This is more than twice as fast as our best previous time, which was obtained with Algorithm L.) The average number of decisions made — namely the number of times $L_F \leftarrow l$ was done in step C6 — was about 63 thousand; this compares to 1701 "nodes" in Algorithm L, step L3, and 100 million nodes in Algorithms A, B, D. About 53 thousand clauses were learned, having an average size of $11.5$ literals (after averaging about $19.9$ before simplification).

![Fig. 92. Computation times for flower snark J_q with Algorithm C](../../assets/vol4b/fig92_flower_snark_jq.png)

**Fig. 92.** It is not possible to color the edges of the flower snark graph $J_q$ with three colors, when $q$ is odd. Algorithm C is able to prove this with amazing speed: Computation times (in megamems) are shown for nine trials at each value of $q$.

Algorithm C often speeds things up much more dramatically, in fact. For example, Fig. 92 shows how it whips through a sequence of three-coloring problems that are based on "flower snarks." Exercise 176 defines $\textit{fsnark}(q)$, an interesting set of $42q + 3$ unsatisfiable clauses on $18q$ variables. The running time of Algorithms A, B, D, and L on $\textit{fsnark}(q)$ is proportional to $2^q$, so it's way off the chart — well over a gigamem already when $q = 19$. But Algorithm C polishes off the case $q = 99$ in that same amount of time (thus winning by 24 orders of magnitude)! On the other hand, no satisfactory theoretical explanation for the apparently linear behavior in Fig. 92 is presently known.

**Certificates of unsatisfiability.** When a SAT solver reports that a given instance is satisfiable, it also produces a set of distinct literals from which we can easily check that every clause is satisfied. But if its report is *negative* — UNSAT — how confident can we be that such a claim is true? Maybe the implementation contains a subtle error; after all, large and complicated programs are notoriously buggy, and computer hardware isn't perfect either. A negative answer can therefore leave both programmers and users unsatisfied, as well as the problem.

<!-- [Vol. 4B | Book Page 254 | PDF Page 274] -->
<a id="page-254"></a>

We've seen that unsatisfiability can be proved rigorously by constructing a resolution refutation, namely a chain of resolution steps that ends with the empty clause $\epsilon$, as in Fig. 91. But such refutations amount to the construction of a huge directed acyclic graph.

A much more compact characterization of unsatisfiability is possible. Let's say that the sequence of clauses $(C_1, C_2, \dots, C_t)$ is a *certificate of unsatisfiability* for a family of clauses $F$ if $C_t = \epsilon$, and if we have

$$F \land C_1 \land \dots \land C_{i-1} \land \overline{C}_i \;\vdash_1\; \epsilon \qquad \text{for } 1 \le i \le t. \tag{119}$$

Here the subscript $1$ in '$G \vdash_1 \epsilon$' means that the clauses $G$ lead to a contradiction by *unit propagation*; and if $C_i$ is the clause $(a_1 \lor \dots \lor a_k)$, then $\overline{C}_i$ is an abbreviation for the conjunction of unit clauses $(\bar{a}_1) \land \dots \land (\bar{a}_k)$.

For example, let $F = R$ be Rivest's clauses $(6)$, which were proved unsatisfiable in Fig. 91. Then $(12, 1, 2, \epsilon)$ is a certificate of unsatisfiability, because

$$\begin{aligned}
R \land \bar{1} \land \bar{2} &\vdash_1 \bar{3} \vdash_1 \bar{4} \vdash_1 \epsilon && \text{(using } 12\bar{3},\; 23\bar{4},\text{ and } 341\text{)}; \\
R \land 12 \land \bar{1} &\vdash_1 2 \vdash_1 \bar{4} \vdash_1 \bar{3} \vdash_1 \epsilon && \text{(using } 12,\; \bar{4}1\bar{2},\; \bar{2}\bar{3}4,\text{ and } 341\text{)}; \\
R \land 12 \land 1 \land \bar{2} &\vdash_1 4 \vdash_1 3 \vdash_1 \epsilon && \text{(using } \bar{4}\bar{1}2,\; \bar{2}3\bar{4},\text{ and } \bar{3}\bar{4}\bar{1}\text{)}; \\
R \land 12 \land 1 \land 2 &\vdash_1 3 \vdash_1 4 \vdash_1 \epsilon && \text{(using } \bar{1}\bar{2}3,\; \bar{2}\bar{3}4,\text{ and } \bar{3}\bar{4}\bar{1}\text{)}.
\end{aligned}$$

A certificate of unsatisfiability gives a convincing proof, since $(119)$ implies that each $C_i$ must be true whenever $F, C_1, \dots, C_{i-1}$ are true. And it's easy to check whether or not $G \vdash_1 \epsilon$, for any given set of clauses $G$, because everything is forced and no choices are involved. Unit propagation is analogous to water flowing downhill; we can be pretty sure that it has been implemented correctly, even if we don't trust the CDCL solver that generated the certificate being checked.

E. Goldberg and Y. Novikov [*Proceedings of DATE: Design, Automation and Test in Europe* **6**, 1 (2003), 886–891] have pointed out that CDCL solvers actually produce such certificates as a natural byproduct of their operation:

**Theorem G.** *If Algorithm C terminates unsuccessfully, the sequence $(C_1, C_2, \dots, C_t)$ of clauses that it has learned is a certificate of unsatisfiability.*

*Proof.* It suffices to show that, whenever Algorithm C has learned the clause $C' = \bar{l}' \lor \bar{b}_1 \lor \dots \lor \bar{b}_r$, unit propagation will deduce $\epsilon$ if we append the unit clauses $(l') \land (b_1) \land \dots \land (b_r)$ to the clauses that the algorithm already knows. The key point is that $C'$ has essentially been obtained by repeated resolution steps,

$$C' = \bigl(\dots((C \diamond R_{l_1}) \diamond R_{l_2}) \diamond \dots\bigr) \diamond R_{l_s}, \tag{120}$$

where $C$ is the original conflict clause and $R_{l_1}, R_{l_2}, \dots, R_{l_s}$ are the reasons for each literal that was removed while $C'$ was constructed in step C7. More precisely, we have $C = A_0$ and $R_{l_i} = l_i \lor A_i$, where all literals of $A_0 \cup A_1 \cup \dots \cup A_s$ are false (their complements appear in the trail); and

$$\begin{aligned}
\bar{l}_i &\in A_0 \cup \dots \cup A_{i-1},\enspace \text{for } 1 \le i \le s; \\
A_0 &\cup A_1 \cup \dots \cup A_s = \{\bar{l}', \bar{l}_1, \dots, \bar{l}_s, \bar{b}_1, \dots, \bar{b}_r\}.
\end{aligned} \tag{121}$$

Thus the known clauses, plus $b_1, \dots, b_r$, and $l'$, will force $l_s$ using clause $R_{l_s}$. And $l_{s-1}$ will then be forced, using $R_{l_{s-1}}$. And so on. $\blacksquare$
<!-- [Vol. 4B | Book Page 255 | PDF Page 275] -->
<a id="page-255"></a>

Since the unit literals in this proof are propagated in reverse order $l_s, l_{s-1}, \dots, l_1$ from the resolution steps in $(120)$, this certificate-checking procedure has become known as "reverse unit propagation" [see A. Van Gelder, *Proc. Int. Symp. on Artificial Intelligence and Math.* **10** (2008), 9 pages, online as `ISAIM2008`].

Notice that the proof of Theorem G doesn't claim that reverse unit propagation will reconstruct the precise reasoning by which Algorithm C learned a clause. Many different downhill paths to $\epsilon$, built from $\vdash_1$ steps, usually exist in a typical situation. We merely have shown that every clause learnable from a single conflict does imply the existence of at least one such downhill path.

Many of the clauses learned during a typical run of Algorithm C will be "shots in the dark," which turn out to have been aimed in unfruitful directions. Thus the certificates in Theorem G will usually be longer than actually necessary to demonstrate unsatisfiability. For example, Algorithm C learns about 53,000 clauses when refuting $\textit{waerden}(3, 10; 97)$, and about 135,000 when refuting $\textit{fsnark}(99)$; but fewer than 50,000 of the former, and fewer than 47,000 of the latter, were actually used in subsequent steps. Exercise 284 explains how to shorten a certificate of unsatisfiability while checking its validity.

An unexpected difficulty arises, however: We might spend more time verifying a certificate than we needed to generate it! For example, a certificate for $\textit{waerden}(3, 10; 97)$ was found in 272 megamems, but the time needed to check it with straightforward unit-propagations was actually 2.2 *giga*mems. Indeed, this discrepancy becomes significantly worse in larger problems, because a simple program for checking must keep all of the clauses active in its memory. If there are a million active clauses, there are two million literals being watched; hence every change to a literal will require many updates to the data structures.

The solution to this problem is to provide extra hints to the certificate checker. As we are about to see, Algorithm C does *not* keep all of the learned clauses in its memory; it systematically purges its collection, so that the total number stays reasonable. At such times it can also inform the certificate checker that the purged clauses will no longer be relevant to the proof.

Further improvements also allow annotated certificates to accommodate stronger proof rules, such as Tseytin's extended resolution and techniques based on generalized autarkies; see N. Wetzler, M. J. H. Heule, and W. A. Hunt, Jr., *LNCS* **8561** (2014), 422–429.

Whenever a family of clauses has a certificate of unsatisfiability, a variant of Algorithm C will actually find one that isn't too much longer. (See exercise 386.)

### \*Purging unhelpful clauses.

After thousands of conflicts have occurred, Algorithm C has learned thousands of new clauses. New clauses guide the search by steering us away from unproductive paths; but they also slow down the propagation process, because we have to watch them.

We've seen that certificates can usually be shortened; therefore we know that many of the learned clauses will probably never be needed again. For this reason Algorithm C periodically attempts to weed out the ones that appear to be more harmful than helpful, by ranking the clauses that have accumulated.

<!-- [Vol. 4B | Book Page 256 | PDF Page 276] -->
<a id="page-256"></a>

> *I consider that a man's brain originally is like a little empty attic, and*
> *you have to stock it with such furniture as you choose. . . . the skilled workman*
> *is very careful indeed as to what he takes into his brain-attic.*
> *. . . It is a mistake to think that that little room has elastic walls*
> *and can distend to any extent. . . . It is of the highest importance, therefore,*
> *not to have useless facts elbowing out the useful ones.*
> — SHERLOCK HOLMES, in *A Study in Scarlet* (1887)

Algorithm C initiates a special clause-refinement process as soon as it has learned $M \ge M_{\text{p}}$ clauses and arrived at a reasonably stable state (step C5). Let's continue our running example, $\textit{waerden}(3, 10; 97)$, in order to make the issues concrete. If $M_{\text{p}}$ is so huge that no clauses are ever thrown away, a typical run will learn roughly 48 thousand clauses, and do roughly 800 megamems of computation, before proving unsatisfiability. But if $M_{\text{p}} = 10000$, it will learn roughly 50 thousand clauses, and the computation time will go down to about 500 megamems. In the latter case the total number of learned clauses in memory will rarely exceed 10 thousand.

Indeed, let's set $M_{\text{p}} = 10000$ and take a close look at exactly what happened during the author's first experiments. Algorithm C paused to reconnoiter the situation after having learned 10002 clauses. At that point only 6252 of those 10002 clauses were actually present in memory, however, because of the clause-discarding mechanism discussed in exercise 271. Some clauses had length 2, while the maximum size was 24 and the median was 11; here's a complete histogram:

$$2\enspace 9\enspace 49\enspace 126\enspace 216\enspace 371\enspace 542\enspace 719\enspace 882\enspace 1094\enspace 661\enspace 540\enspace 414\enspace 269\enspace 176\enspace 111\enspace 35\enspace 20\enspace 10\enspace 3\enspace 1\enspace 1\enspace 1.$$

Short clauses tend to be more useful, because they reduce more quickly to units.

A learned clause cannot be purged if it is the reason for one of the literals on the trail. In our example, 12 of the 6252 fell into this category; for instance, $\overline{30}$ appeared on level 10 of the trail because '$\overline{30}\enspace \overline{33}\enspace \overline{39}\enspace 41\enspace \overline{42}\enspace \overline{45}\enspace 46\enspace \overline{48}\enspace \overline{54}\enspace \overline{57}$' had been learned, and we may need to know that clause in a future resolution step.

The purging process will try to remove at least half of the existing learned clauses, so that at most 3126 remain. We aren't allowed to touch the 12 reason-bound ones; hence we want to forget 3114 of the other 6240. Which of them should we expel?

Among many heuristics that have been tried, the most successful in practice are based on what Gilles Audemard and Laurent Simon have called "literal block distance" [see *Proc. Int. Joint Conference on Artificial Intelligence* **21** (2009), 399–404]. They observed that each level of the trail can be considered to be a block of more-or-less related variables; hence a long clause might turn out to be more useful than a short clause, if the literals of the long one all lie on just one or two levels while the literals of the short one belong to three or more.

Suppose all the literals of a clause $C = l_1 \lor \dots \lor l_r$ appear in the trail, either positively as $l_j$ or negatively as $\bar{l}_j$. We can group them by level so that exactly $p + q$ levels are represented, where $p$ of the levels contain at least one positive $l_j$ and the other $q$ contain nothing but $\bar{l}_j$'s. Then $(p, q)$ is the *signature* of $C$ with respect to the trail, and $p + q$ is the literal block distance. For example, the very

<!-- [Vol. 4B | Book Page 257 | PDF Page 277] -->
<a id="page-257"></a>

first clause learned from $\textit{waerden}(3, 10; 97)$ in the author's test run was

$$\overline{11}\enspace \overline{16}\enspace \overline{21}\enspace \overline{26}\enspace \overline{36}\enspace \overline{46}\enspace \overline{51}\enspace 61\enspace 66\enspace 91; \tag{122}$$

later, when it was time to rank clauses for purging, the values and trail levels of those literals were specified by $\texttt{VAL}(11), \texttt{VAL}(16), \dots, \texttt{VAL}(91)$, which were

$$20\enspace 21\enspace 21\enspace 21\enspace 20\enspace 15\enspace 16\enspace 8\enspace 14\enspace 20.$$

Thus $61$ was true on level $8 \gg 1 = 4$; $\overline{46}$ and $66$ were true on level $15 \gg 1 = 14 \gg 1 = 7$; $\overline{51}$ was false on level 8; the others were a mixture of true and false on level 10; hence $(122)$ had $p = 3$ and $q = 1$ with respect to the current trail.

If $C$ has signature $(p, q)$ and $C'$ has signature $(p', q')$, where $p \le p'$ and $q \le q'$ and $(p, q) \ne (p', q')$, we can expect that $C$ is more likely than $C'$ to be useful in future propagations. The same conclusion is plausible also when $p + q = p' + q'$ and $p < p'$, because $C'$ won't force anything until literals from at least $p + 1$ different levels change sign. These intuitive expectations are borne out by the following detailed data obtained from $\textit{waerden}(3, 10; 97)$:

$$\begin{pmatrix}
0 & 4 & 17 & 22 & 30 & 54 & 67 & 99 & 17 \\
17 & 81 & 191 & 395 & 360 & 404 & 438 & 66 & 6 \\
63 & 232 & 463 & 536 & 521 & 386 & 117 & 6 & 0 \\
52 & 243 & 291 & 298 & 308 & 112 & 22 & 0 & 0 \\
18 & 59 & 86 & 77 & 53 & 7 & 0 & 0 & 0 \\
0 & 8 & 3 & 10 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix} \quad \begin{pmatrix}
0 & 1 & 9 & 15 & 21 & 16 & 15 & 3 & 0 \\
7 & 26 & 74 & 107 & 82 & 57 & 16 & 1 & 0 \\
20 & 74 & 104 & 86 & 61 & 21 & 9 & 0 & 0 \\
13 & 40 & 37 & 16 & 14 & 4 & 0 & 0 & 0 \\
6 & 10 & 9 & 4 & 1 & 1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}$$

The matrix on the left shows how many of the 6240 eligible clauses had a given signature $(p, q)$, for $1 \le p \le 7$ and $0 \le q \le 8$; the matrix on the right shows how many would have been used to resolve future conflicts, if none of them had been removed. There were, for example, 536 learned clauses with $p = q = 3$, of which only 86 actually turned out to be useful. This data is illustrated graphically in Fig. 93, which shows gray rectangles whose areas correspond to the left matrix, overlaid by black rectangles whose areas correspond to the right matrix. We can't predict the future, but small $(p, q)$ tends to increase the ratio of black to gray.

![Fig. 93. Learned clauses that have p positive and q all-negative levels. The gray ones will never be used again. Unfortunately, there's no easy way to distinguish gray from black without being clairvoyant.](../../assets/vol4b/fig93_learned_clauses_pq.png)

**Fig. 93.** Learned clauses that have $p$ positive and $q$ all-negative levels. The gray ones will never be used again. Unfortunately, there's no easy way to distinguish gray from black without being clairvoyant.

An alert reader will be wondering, however, how such signatures were found, because we can't compute them for all clauses until all variables appear in the trail—and that doesn't happen until all clauses are satisfied! The answer [see A. Goultiaeva and F. Bacchus, *LNCS* **7317** (2012), 30–43] is that it's quite possible to carry out a "full run" in which *every* variable is assigned a value, by making only a slight change to the normal behavior of Algorithm C: Instead

<!-- [Vol. 4B | Book Page 258 | PDF Page 278] -->
<a id="page-258"></a>

of resolving conflicts immediately and backjumping, we can carry on after each conflict until all propagations cease, and we can continue to build the trail in the same way until every variable is present on some level. Conflicts may have occurred on several different levels; but we can safely resolve them later, learning new clauses at that time. Meanwhile, a full trail allows us to compute signatures based on $\texttt{VAL}$ fields. And those $\texttt{VAL}$ fields go into the $\texttt{OVAL}$ fields after backjumping, so the variables in each block will tend to maintain their relationships.

The author's implementation of Algorithm C assigns an eight-bit value

$$\texttt{RANGE}(c) \leftarrow \min\bigl(\lfloor 16(p + \alpha q)\rfloor, 255\bigr) \tag{123}$$

to each clause $c$; here $\alpha$ is a parameter, $0 \le \alpha \le 1$. We also set $\texttt{RANGE}(c) \leftarrow 0$ if $c$ is the reason for some literal in the trail; $\texttt{RANGE}(c) \leftarrow 256$ if $c$ is satisfied at level 0. If there are $m_j$ clauses of range $j$, and if we want to keep at most $T$ clauses in memory, we find the largest $j \le 256$ such that

$$s_j = m_0 + m_1 + \dots + m_{j-1} \le T. \tag{124}$$

Then we retain all clauses for which $\texttt{RANGE}(c) < j$, together with $T - s_j$ "tie-breakers" that have $\texttt{RANGE}(c) = j$ (unless $j = 256$). When $\alpha$ has the relatively high value $\frac{15}{16} = .9375$, this rule essentially preserves as many clauses of small literal block distance as it can; and for constant $p + q$ it favors those with small $p$.

For example, with $\alpha = \frac{15}{16}$ and the data from Fig. 93, we save clauses that have $p = (1, 2, 3, 4, 5)$ when $q \le (5, 4, 3, 2, 0)$, respectively. This gives us $s_{95} = 12 + 3069$ clauses, just 45 shy of our target $T = 3126$. So we also choose 45 tie-breakers from among the 59 clauses that have $\texttt{RANGE}(c) = 95$, $(p, q) = (5, 1)$.

Tie-breaking can be done by using a secondary heuristic $\texttt{ACT}(c)$, "clause activity," which is analogous to the activity score of a variable but it is more easily maintained. If clause $c$ has been used to resolve the conflicts numbered 3, 47, 95, 99, and 100, say, then

$$\texttt{ACT}(c) = \varrho^{-3} + \varrho^{-47} + \varrho^{-95} + \varrho^{-99} + \varrho^{-100}. \tag{125}$$

This damping factor $\varrho$ (normally $.999$) is independent of the factor $\rho$ that is used for variable activities. In the case of Fig. 93, if the 59 clauses with $(p, q) = (5, 1)$ are arranged in order of increasing $\texttt{ACT}$ scores, the gray-and-black pattern is

![Gray-and-black pattern of 59 clauses with (p,q)=(5,1) ordered by increasing ACT scores](../../assets/vol4b/fig_p258_act_bars.png)

$$\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\color{black}\blacksquare\blacksquare\color{gray}\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\color{gray}\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\blacksquare\color{black}\blacksquare\blacksquare\,.$$

So if we retain the 45 with highest activity, we pick up 8 of the 10 that turn out to be useful. (Clause activities are imperfect predictors, but they are usually somewhat better than this example implies.)

Exercises 287 and 288 present full details of clause purging in accordance with these ideas. One question remains: After we've completed a purge, when should we schedule the next one? Successful results are obtained by having two parameters, $\Delta_{\text{p}}$ and $\delta_{\text{p}}$. Initially $M_{\text{p}} = \Delta_{\text{p}}$; then after each purge, we set $\Delta_{\text{p}} \leftarrow \Delta_{\text{p}} + \delta_{\text{p}}$ and $M_{\text{p}} \leftarrow M_{\text{p}} + \Delta_{\text{p}}$. For example, if $\Delta_{\text{p}} = 10000$ and $\delta_{\text{p}} = 100$, purging will occur after approximately $10000, 20100, 30300, 40600, \dots, k\Delta_{\text{p}} + \binom{k}{2}\delta_{\text{p}},$

<!-- [Vol. 4B | Book Page 259 | PDF Page 279] -->
<a id="page-259"></a>

$\dots$ clauses have been learned; and the number of clauses at the beginning of the $k$th round will be approximately $20000 + 200k = 2\Delta_{\text{p}} + 2k\delta_{\text{p}}$. (See exercise 289.)

We've based this discussion on $\textit{waerden}(3, 10; 97)$, which is quite a simple problem. Algorithm C's gain from clause-purging on larger problems is naturally much more substantial. For example, $\textit{waerden}(3, 13; 160)$ is only a bit larger than $\textit{waerden}(3, 10; 97)$. With $\Delta_{\text{p}} = 10000$ and $\delta_{\text{p}} = 100$, it finishes in 132 gigamems, after learning 9.5 million clauses and occupying only 503 thousand $\texttt{MEM}$ cells. Without purging, it proves unsatisfiability after learning only 7.1 million clauses, yet at well over ten times the cost: 4307 gigamems, and 102 million cells of $\texttt{MEM}$.

### \*Flushing literals and restarting.

Algorithm C interrupts itself in step C5 not only to purge clauses but also to "flush literals" that may not have been the best choices for decisions in the trail. The task of solving a tough satisfiability problem is a delicate balancing act: We don't want to get bogged down in the wrong part of the search space; but we also don't want to lose the fruits of hard work by "throwing out the baby with the bath water." A nice compromise has been found by Peter van der Tak, Antonio Ramos, and Marijn Heule [*J. Satisfiability, Bool. Modeling and Comp.* **7** (2011), 133–138], who devised a useful way to rejuvenate the trail periodically by following trends in the activity scores $\texttt{ACT}(k)$.

Let's go back to Table 3, to illustrate their method. After learning the clause $(116)$, Algorithm C will update the trail by setting $L_{44} \leftarrow 57$ on level 17; that will force $L_{45} \leftarrow \overline{66}$, because $39, 42, \dots, 63$ have all become true; and further positive literals $6, 58, 82, 86, 95, 96$ will also join the trail in some order. Step C5 might then intervene to suggest that we should contemplate flushing some or all of the $F = 52$ literals whose values are currently assigned.

The decision literals $\overline{53}, 55, 44, \dots, 51$ on levels $1, 2, 3, \dots, 17$ each were selected because they had the greatest current activity scores when their level began. But activity scores are continually being updated, so the old ones might be considerably out of touch with present realities. For example, we've just boosted $\texttt{ACT}(53), \texttt{ACT}(27), \texttt{ACT}(36), \texttt{ACT}(70), \dots,$ in the process of learning $(116)$—see $(115)$. Thus it's quite possible that several of the first 17 decisions no longer seem wise, because those literals haven't participated in any recent conflicts.

Let $x_k$ be a variable with maximum $\texttt{ACT}(k)$, among all of the variables not in the current trail. It's easy to find such a $k$ (see exercise 290). Now consider, as a thought experiment, what would happen if we were to jump back all the way to level 0 at this point and start over. Recall that our phase-saving strategy dictates that we would set $\texttt{OVAL}(j) \leftarrow \texttt{VAL}(j)$ just before setting $\texttt{VAL}(j) \leftarrow -1$, as the variables become unassigned.

If we now restart at step C6 with $d \leftarrow 1$, all variables whose activity exceeds $\texttt{ACT}(k)$ will receive their former values (although not necessarily in the same order), because the corresponding literals will enter the trail either as decisions or as forced propagations. History will more-or-less repeat itself, because the old assignments did not cause any conflicts, and because phases were saved.

Therefore we might as well avoid most of this back-and-forth unsetting and resetting, by reusing the trail and jumping back only partway, to the first level

<!-- [Vol. 4B | Book Page 260 | PDF Page 280] -->
<a id="page-260"></a>

where the current activity scores significantly change the picture:

$$\begin{aligned}
&\text{Set } d' \leftarrow 0.\text{ While } \texttt{ACT}(|L_{i_{d'+1}}|) \ge \texttt{ACT}(k),\text{ set } d' \leftarrow d' + 1. \\
&\text{Then if } d' < d,\text{ jump back to level } d'.
\end{aligned} \tag{126}$$

This is the technique called "literal flushing," because it removes the literals on levels $d' + 1$ through $d$ and leaves the others assigned. It effectively redirects the search into new territory, without being as drastic as a full restart.

In Table 3, for example, $\texttt{ACT}(49)$ might exceed the activity score of every other unassigned variable; and it might also exceed $\texttt{ACT}(46)$, the activity of the decision literal $\overline{46}$ on level 15. If the previous 14 decision-oriented activities $\texttt{ACT}(53), \texttt{ACT}(55), \dots, \texttt{ACT}(37)$ are all $\ge \texttt{ACT}(49)$, we would flush all the literals $L_{25}, L_{26}, \dots$ above level $d' = 14$, and commence a new level 15.

Notice that some of the flushed literals other than $\overline{46}$ might actually have the largest activities of all. In such cases they will re-insert themselves, before 49 ever enters the scene. Eventually, though, the literal 49 will inaugurate a new level before a new conflict arises. (See exercise 291.)

Experience shows that flushing can indeed be extremely helpful. On the other hand, it can be harmful if it causes us to abandon a fruitful line of attack. When the solver is perking along and learning useful clauses by the dozen, we don't want to upset the applecart by rocking the boat. Armin Biere has therefore introduced a useful statistic called *agility*, which tends to be correlated with the desirability of flushing at any given moment. His idea [*LNCS* **4996** (2008), 28–33] is beautifully simple: We maintain a 32-bit integer variable called $\texttt{AGILITY}$, initially zero. Whenever a literal $l$ is placed on the trail in steps C4, C6, or C9, we update the agility by setting

$$\texttt{AGILITY} \leftarrow \texttt{AGILITY} - (\texttt{AGILITY} \gg 13) + \bigl(\bigl((\texttt{OVAL}(|l|) - \texttt{VAL}(|l|)) \mathbin{\&} 1\bigr) \ll 19\bigr). \tag{127}$$

In other words, the fraction $\texttt{AGILITY}/2^{32}$ is essentially multiplied by $1 - \delta$, then increased by $\delta$ if the new polarity of $l$ differs from its previous polarity, where $\delta = 2^{-13} \approx .0001$. High agility means that lots of the recent propagations are flipping the values of variables and trying new possibilities; low agility means that the algorithm is basically in a rut, spinning its wheels and getting nowhere.

**Table 4**
TO FLUSH OR NOT TO FLUSH?

$$\begin{array}{rcrcrc}
\hline
\multicolumn{6}{c}{\text{Let } a = \texttt{AGILITY}/2^{32}\text{ when setting } M_{\text{f}} \leftarrow M + \Delta_{\text{f}},\text{ and let } \psi = 1/6,\enspace \theta = 17/16.} \\
\hline
\text{If }\Delta_{\text{f}}\text{ is} & \text{then flush if} & \text{If }\Delta_{\text{f}}\text{ is} & \text{then flush if} & \text{If }\Delta_{\text{f}}\text{ is} & \text{then flush if} \\
1 & a \le \phantom{\theta^1}\psi \approx .17 & 32 & a \le \theta^5\psi \approx .23 & 1024 & a \le \theta^{10}\psi \approx .31 \\
2 & a \le \phantom{^1}\theta\psi \approx .18 & 64 & a \le \theta^6\psi \approx .24 & 2048 & a \le \theta^{11}\psi \approx .32 \\
4 & a \le \theta^2\psi \approx .19 & 128 & a \le \theta^7\psi \approx .25 & 4096 & a \le \theta^{12}\psi \approx .34 \\
8 & a \le \theta^3\psi \approx .20 & 256 & a \le \theta^8\psi \approx .27 & 8192 & a \le \theta^{13}\psi \approx .37 \\
16 & a \le \theta^4\psi \approx .21 & 512 & a \le \theta^9\psi \approx .29 & 16384 & a \le \theta^{14}\psi \approx .39 \\
\hline
\end{array}$$

Armed with the notion of agility, we can finally state what Algorithm C does when step C5 finds $M \ge M_{\text{f}}$: First $M_{\text{f}}$ is reset to $M + \Delta_{\text{f}}$, where $\Delta_{\text{f}}$ is

<!-- [Vol. 4B | Book Page 261 | PDF Page 281] -->
<a id="page-261"></a>

a power of two determined by the "reluctant doubling" sequence $\langle 1, 1, 2, 1, 1, 2, 4, 1, \dots\rangle$; that sequence is discussed below and in exercise 293. Then the agility is compared to a threshold, depending on $\Delta_{\text{f}}$, according to the schedule in Table 4. (The parameter $\psi$ in that table can be raised or lowered, if you want to increase or decrease the amount of flushing.) If the agility is sufficiently small, $x_k$ is found and $(126)$ is performed. Nothing changes if the agility is large or if $d' = d$; otherwise $(126)$ has flushed some literals, using the operations of step C8.

### Monte Carlo algorithms.

Let's turn now to a completely different way to approach satisfiability problems, based on finding solutions by totally heuristic and randomized methods, often called *stochastic local search*. We often use such methods in our daily lives, even though there's no guarantee of success. The simplest satisfiability-oriented technique of this kind was introduced by Jun Gu [see *SIGART Bulletin* **3**, 1 (January 1992), 8–12] and by Christos Papadimitriou [*FOCS* **32** (1991), 163–169] as a byproduct of more general studies:

> "Start with any truth assignment. While there are unsatisfied
> clauses, pick any one, and flip a random literal in it."

Some programmers are known to debug their code in a haphazard manner, somewhat like this approach; and we know that such "blind" changes are foolish because they usually introduce new bugs. Yet this idea does have merit when it is applied to satisfiability, so we shall formulate it as an algorithm:

**Algorithm P** (*Satisfiability by random walk*). Given $m$ nonempty clauses $C_1 \land \dots \land C_m$ on $n$ Boolean variables $x_1 \dots x_n$, this algorithm either finds a solution or terminates unsuccessfully after making $N$ trials.

- **P1.** [Initialize.] Assign random Boolean values to $x_1 \dots x_n$. Set $j \leftarrow 0$, $s \leftarrow 0$, and $t \leftarrow 0$. (We know that $s$ clauses are satisfied after having made $t$ flips.)
- **P2.** [Success?] If $s = m$, terminate successfully with solution $x_1 \dots x_n$. Otherwise set $j \leftarrow (j \bmod m) + 1$. If clause $C_j$ is satisfied by $x_1 \dots x_n$, set $s \leftarrow s + 1$ and repeat this step.
- **P3.** [Done?] If $t = N$, terminate unsuccessfully.
- **P4.** [Flip one bit.] Let clause $C_j$ be $(l_1 \lor \dots \lor l_k)$. Choose a random index $i \in \{1, \dots, k\}$, and change variable $|l_i|$ so that literal $l_i$ becomes true. Set $s \leftarrow 1$, $t \leftarrow t + 1$, and return to P2. $\blacksquare$

Suppose, for example, that we're given the seven clauses $R'$ of $(7)$. Thus $m = 7$, $n = 4$; and there are two solutions, $01{*}1$. In this case every nonsolution violates a unique clause; for example, $1100$ violates the clause $\bar{1}\bar{2}3$, so step P4 is equally likely to change $1100$ to $0100$, $1000$, or $1110$, only one of which is closer to a solution. An exact analysis (see exercise 294) shows that Algorithm P will find a solution after making $8.25$ flips, on the average. That's no improvement over a brute-force search through all $2^n = 16$ possibilities; but a small example like this doesn't tell us much about what happens when $n$ is large.

Papadimitriou observed that Algorithm P is reasonably effective when it's applied to 2SAT problems, because each flip has roughly a 50-50 chance of making

<!-- [Vol. 4B | Book Page 262 | PDF Page 282] -->
<a id="page-262"></a>

progress in that case. Several years later, Uwe Schöning [*Algorithmica* **32** (2002), 615–623] discovered that the algorithm also does surprisingly well on instances of 3SAT, even though the flips when $k > 2$ in step P4 tend to go "the wrong way":

**Theorem U.** *If the given clauses are satisfiable, and if each clause has at most three literals, Algorithm P will succeed with probability $\Omega\bigl((3/4)^n / n\bigr)$ after making at most $n$ flips.*

*Proof.* By complementing variables, if necessary, we can assume that $0 \dots 0$ is a solution; under this assumption, every clause has at least one negative literal. Let $X_t = x_1 + \dots + x_n$ be the number of $1$s after $t$ flips have been made. Each flip changes $X_t$ by $\pm 1$, and we want to show that there's a nontrivial chance that $X_t$ will become $0$. After step P1, the random variable $X_0$ will be equal to $q$ with probability $\binom{n}{q}/2^n$.

A clause that contains three negative literals is good news for Algorithm P, because it is violated only when all three variables are $1$; a flip will *always* decrease $X_t$ in such a case. Similarly, a violated clause with two negatives and one positive will invoke a flip that makes progress $2/3$ of the time. The worst case occurs only when a problematic clause has only one negative literal. Unfortunately, every clause might belong to this worst case, for all we know.

Instead of studying $X_t$, which depends on the pattern of clauses, it's much easier to study another random variable $Y_t$ defined as follows: Initially $Y_0 = X_0$; but $Y_{t+1} = Y_t - 1$ only when step P4 flips the negative literal that has the smallest subscript; otherwise $Y_{t+1} = Y_t + 1$. For example, after taking care of a violated clause such as $x_3 \lor \bar{x}_5 \lor \bar{x}_8$, we have $X_{t+1} = X_t + (+1, -1, -1)$ but $Y_{t+1} = Y_t + (+1, -1, +1)$ in the three possible cases. Furthermore, if the clause contains fewer than three literals, we penalize $Y_{t+1}$ even more, by allowing it to be $Y_t - 1$ only with probability $1/3$. (After a clause such as $x_4 \lor \bar{x}_6$, for instance, we put $Y_{t+1} = Y_t - 1$ in only $2/3$ of the cases when $x_6$ is flipped; otherwise $Y_{t+1} = Y_t + 1$.)

We clearly have $X_t \le Y_t$ for all $t$. Therefore $\Pr(X_t = 0) \ge \Pr(Y_t = 0)$, after $t$ flips have been made; and we've defined things so that it's quite easy to calculate $\Pr(Y_t = 0)$, because $Y_t$ doesn't depend on the current clause $j$:

$$\Pr(Y_{t+1} = Y_t - 1) = 1/3 \quad\text{and}\quad \Pr(Y_{t+1} = Y_t + 1) = 2/3 \quad\text{when}\quad Y_t > 0.$$

Indeed, the theory of random walks developed in Section 7.2.1.6 tells us how to count the number of scenarios that begin with $Y_0 = q$ and end with $Y_t = 0$, after $Y_t$ has increased $p$ times and decreased $p + q$ times while remaining positive for $0 \le t < 2p + q$. It is the "ballot number" of Eq. 7.2.1.6–$(23)$,

$$C_{p, p+q-1} = \frac{q}{2p + q}\binom{2p + q}{p}. \tag{128}$$

The probability that $Y_0 = q$ and that $Y_t = 0$ for the first time when $t = 2p + q$ is therefore exactly

$$f(p, q) = \frac{1}{2^n}\binom{n}{q}\frac{q}{2p + q}\binom{2p + q}{p}\left(\frac{1}{3}\right)^{p+q}\left(\frac{2}{3}\right)^p. \tag{129}$$

<!-- [Vol. 4B | Book Page 263 | PDF Page 283] -->
<a id="page-263"></a>

Every value of $p$ and $q$ gives a lower bound for the probability that Algorithm P succeeds; and exercise 296 shows that we get the result claimed in Theorem U by choosing $p = q \approx n/3$. $\blacksquare$

Theorem U might seem pointless, because it predicts success only with exponentially small probability when $N = n$. But if at first we don't succeed, we can try and try again, by repeating Algorithm P with different random choices. And if we repeat it $Kn(4/3)^n$ times, for large enough $K$, we're almost certain to find a solution unless the clauses can't all be satisfied.

In fact, even more is true, because the proof of Theorem U doesn't exploit the full power of Eq. $(129)$. Exercise 297 carries the analysis further, in a particularly instructive way, and proves a much sharper result:

**Corollary W.** *When Algorithm P is applied $K(4/3)^n$ times with $N = 2n$ to a set of satisfiable ternary clauses, its success probability exceeds $1 - e^{-K/2}$.* $\blacksquare$

If the clauses $C_1 \land \dots \land C_m$ are unsatisfiable, Algorithm P will never demonstrate that fact conclusively. But if we repeat it $100(4/3)^n$ times and get no solution, Corollary W tells us that the chances of satisfiability are incredibly small (less than $10^{-21}$). So it's a safe bet that no solution exists in such a case.

Thus Algorithm P has a surprisingly good chance of finding solutions "with its eyes closed," while walking at random in the gigantic space of all $2^n$ binary vectors; and we can well imagine that even better results are possible if we devise randomized walking methods that proceed with eyes wide open. Therefore many people have experimented with strategies that try to make intelligent choices about which direction to take at each flip-step. One of the simplest and best of these improvements, popularly known as WalkSAT, was devised by B. Selman, H. A. Kautz, and B. Cohen [*Nat. Conf. Artificial Intelligence* **12** (1994), 337–343]:

**Algorithm W** (*WalkSAT*). Given $m$ nonempty clauses $C_1 \land \dots \land C_m$ on $n$ Boolean variables $x_1 \dots x_n$, and a "greed-avoidance" parameter $p$, this algorithm either finds a solution or terminates unsuccessfully after making $N$ trials. It uses auxiliary arrays $c_1 \dots c_n$, $f_0 \dots f_{m-1}$, $k_1 \dots k_m$, and $w_1 \dots w_m$.

- **W1.** [Initialize.] Assign random Boolean values to $x_1 \dots x_n$. Also set $r \leftarrow t \leftarrow 0$ and $c_1 \dots c_n \leftarrow 0 \dots 0$. Then, for $1 \le j \le m$, set $k_j$ to the number of true literals in $C_j$; and if $k_j = 0$, set $f_r \leftarrow j$, $w_j \leftarrow r$, and $r \leftarrow r + 1$; or if $k_j = 1$ and the only true literal of $C_j$ is $x_i$ or $\bar{x}_i$, set $c_i \leftarrow c_i + 1$. (Now $r$ is the number of unsatisfied clauses, and the $f$ array lists them. The number $c_i$ is the "cost" or "break count" for variable $x_i$, namely the number of additional clauses that will become false if $x_i$ is flipped.)
- **W2.** [Done?] If $r = 0$, terminate successfully with solution $x_1 \dots x_n$. Otherwise, if $t = N$, terminate unsuccessfully.
- **W3.** [Choose $j$.] Set $j \leftarrow f_q$, where $q$ is uniformly random in $\{0, 1, \dots, r - 1\}$. (In other words, choose an unsatisfied clause $C_j$ at random, considering every such clause to be equally likely; exercise 3.4.1–3 discusses the best way to compute $q$.) Let clause $C_j$ be $(l_1 \lor \dots \lor l_k)$.

<!-- [Vol. 4B | Book Page 264 | PDF Page 284] -->
<a id="page-264"></a>

- **W4.** [Choose $l$.] Let $c$ be the smallest cost among the literals $\{l_1, \dots, l_k\}$. If $c = 0$, or if $c \ge 1$ and $U \ge p$ where $U$ is uniform in $[0\,.\,.\,1)$, choose $l$ randomly from among the literals of cost $c$. (We call this a "greedy" choice, because flipping $l$ will minimize the number of newly false clauses.) Otherwise choose $l$ randomly in $\{l_1, \dots, l_k\}$.
- **W5.** [Flip $l$.] Change the value of variable $|l|$, and update $r$, $c_1 \dots c_n$, $f_0 \dots f_{r-1}$, $k_1 \dots k_m$, $w_1 \dots w_m$ to agree with this new value. (Exercise 302 explains how to implement steps W4 and W5 efficiently, with computer-friendly changes to the data structures.) Set $t \leftarrow t + 1$ and return to W2. $\blacksquare$

If, for example, we try to satisfy the seven clauses of $(7)$ with Algorithm W, as we did earlier with Algorithm P, the choice $x_1 x_2 x_3 x_4 = 0110$ violates $\bar{2}\bar{3}4$; and $c_1 c_2 c_3 c_4$ turns out to be $0110$ in this situation. So step W4 will choose to flip $x_4$, and we'll have the solution $0111$. (See exercise 303.)

Notice that step W3 focuses attention on clauses whose variables need to change. Furthermore, a literal that appears in the most unsatisfied clauses is most likely to appear in the chosen clause $C_j$.

If no cost-free flip is available, step W4 makes nongreedy choices with probability $p$. This policy keeps the algorithm from getting stuck in an unsatisfiable region from which there's no greedy exit. Extensive experiments by S. Seitz, M. Alava, and P. Orponen [*J. Statistical Mechanics* (June 2005), P06006:1–27] indicate that the best choice of $p$ is $.57$ when large random 3SAT problems are being tackled and when $N = \infty$. For example, with this setting of $p$, and with $m = 4.2n$ random 3-literal clauses, Algorithm W works fantastically well: It tends to find solutions after making fewer than $10{,}000n$ flips when $n = 10^4$, and fewer than $2500n$ flips when $10^5 \le n \le 10^6$.

What about the parameter $N$? Should we set it equal to $2n$ (as recommended for 3SAT problems with respect to Algorithm P), or perhaps to $n^2$ (as recommended for 2SAT in exercise 299), or to $2500n$ (as just mentioned for 3SAT in Algorithm W), or to something else? When we use an algorithm like WalkSAT, whose behavior can vary wildly depending on random choices and on unknown characteristics of the data, it's often wise to "cut our losses" and to start afresh with a brand new pattern of random numbers.

Exercise 306 proves that such an algorithm always has an optimum cutoff value $N = N^*$, which minimizes the expected time to success when the algorithm is restarted after each failure. Sometimes $N^* = \infty$ is the best choice, meaning that we should always keep plowing ahead; in other cases $N^*$ is quite small.

But $N^*$ exists only in theory, and the theory requires perfect knowledge of the algorithm's behavior. In practice we usually have little or no information about how $N$ should best be specified. Fortunately there's still an effective way to proceed, by using the notion of *reluctant doubling* introduced by M. Luby, A. Sinclair, and D. Zuckerman [*Information Proc. Letters* **47** (1993), 173–180], who defined the interesting sequence

$$S_1, S_2, \dots = 1, 1, 2, 1, 1, 2, 4, 1, 1, 2, 1, 1, 2, 4, 8, 1, 1, 2, 1, 1, 2, 4, 1, 1, 2, \dots\,. \tag{130}$$

<!-- [Vol. 4B | Book Page 265 | PDF Page 285] -->
<a id="page-265"></a>

The elements of this sequence are all powers of 2. Furthermore we have $S_{n+1} = 2S_n$ if the number $S_n$ has already occurred an even number of times, otherwise $S_{n+1} = 1$. A convenient way to generate this sequence is to work with two integers $(u, v)$, and to start with $(u_1, v_1) = (1, 1)$; then

$$(u_{n+1}, v_{n+1}) = \bigl(u_n \mathbin{\&} -u_n = v_n \mathbin{?} (u_n + 1, 1) : (u_n, 2v_n)\bigr). \tag{131}$$

The successive pairs are $(1, 1), (2, 1), (2, 2), (3, 1), (4, 1), (4, 2), (4, 4), (5, 1), \dots,$ and we have $S_n = v_n$ for all $n \ge 1$.

The reluctant doubling strategy is to run Algorithm W repeatedly with $N = cS_1, cS_2, cS_3, \dots,$ until success is achieved, where $c$ is some constant. Exercise 308 proves that the expected running time $X$ obtained in this way exceeds the optimum by at most a factor of $O(\log X)$. Other sequences besides $\langle S_n\rangle$ also have this property, and they're sometimes better (see exercise 311). The best policy is probably to use $\langle cS_n\rangle$, where $c$ represents our best guess about the value of $N^*$; in this way we hedge our bets in case $c$ is too small.

### The Local Lemma.

The existence of particular combinatorial patterns is often established by using a nonconstructive proof technique called the "probabilistic method," pioneered by Paul Erdős. If we can show that $\Pr(X) > 0$, in some probability space, then $X$ must be true in at least one case. For example [*Bull. Amer. Math. Soc.* **53** (1947), 292–294], Erdős famously observed that there is a graph $G$ on $n$ vertices such that neither $G$ nor $\overline{G}$ contains a $k$-clique, whenever

$$\binom{n}{k} < 2^{k(k-1)/2 - 1}. \tag{132}$$

For if we consider a random graph $G$, each of whose $\binom{n}{2}$ edges is present with probability $1/2$, and if $U$ is any particular subset of $k$ vertices in $G$, the probability that either $G\mathbin{|}U$ or $\overline{G}\mathbin{|}U$ is a complete graph is clearly $2/2^{k(k-1)/2}$. Hence the probability that this doesn't happen for any of the $\binom{n}{k}$ subsets $U$ is at least $1 - \binom{n}{k}2^{1-k(k-1)/2}$. This probability is positive; so such a graph must exist.

The proof just given does not provide any explicit construction. But it does show that we can find such a graph by making at most $1/\bigl(1 - \binom{n}{k}2^{1-k(k-1)/2}\bigr)$ random trials, on the average, provided that $n$ and $k$ are small enough that we are able to test all $\binom{n}{k}$ subgraphs in a reasonable amount of time.

Probability calculations of this kind are often complicated by dependencies between the random events being considered. For example, the presence of a clique in one part of a graph affects the likelihood of many other cliques that share some of the same vertices. But the interdependencies are often highly localized, so that "remote" events are essentially independent of each other. László Lovász introduced an important way to deal with such situations early in the 1970s, and his approach has become known as the "Local Lemma" because it has been used to establish many theorems. First published as a lemma on pages 616–617 of a longer paper [Erdős and Lovász, *Infinite and Finite Sets*, *Colloquia Math. Soc. János Bolyai* **10** (1975), 609–627], and subsequently extended to a "lopsided" form [P. Erdős and J. Spencer, *Discrete Applied Math.* **30** (1991), 151–154], it can be stated as follows:

<!-- [Vol. 4B | Book Page 266 | PDF Page 286] -->
<a id="page-266"></a>

**Lemma L.** *Let $A_1, \dots, A_m$ be events in some probability space. Let $G$ be a graph on vertices $\{1, \dots, m\}$, and let $(p_1, \dots, p_m)$ be numbers such that*

$$\Pr(A_i \mid \overline{A}_{j_1} \cap \dots \cap \overline{A}_{j_k}) \le p_i \text{ whenever } k \ge 0 \text{ and } i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k. \tag{133}$$

*Then $\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) > 0$ whenever $(p_1, \dots, p_m)$ lies in a certain set $\mathcal{R}(G)$.* $\blacksquare$

In applications we think of the $A_j$ as "bad" events, which are undesirable conditions that interfere with whatever we're trying to find. The graph $G$ is called a "lopsidependency graph" for our application; this name was coined as an extension of Lovász's original term "dependency graph," for which the strict condition '$= p_i$' was assumed in place of '$\le p_i$' in $(133)$.

The set $\mathcal{R}(G)$ of probability bounds for which we can guarantee that all bad events can simultaneously be avoided, given $(133)$, will be discussed further below. If $G$ is the complete graph $K_m$, so that $(133)$ simply states that $\Pr(A_i) \le p_i$, $\mathcal{R}(G)$ is clearly $\{(p_1, \dots, p_m) \mid (p_1, \dots, p_m) \ge (0, \dots, 0) \text{ and } p_1 + \dots + p_m < 1\}$; this is the smallest possible $\mathcal{R}(G)$. At the other extreme, if $G$ is the empty graph $\overline{K_m}$, we get $\{(p_1, \dots, p_m) \mid 0 \le p_j < 1 \text{ for } 1 \le j \le m\}$, the largest possible $\mathcal{R}(G)$. Adding an edge to $G$ makes $\mathcal{R}(G)$ smaller. Notice that, if $(p_1, \dots, p_m)$ is in $\mathcal{R}(G)$ and $0 \le p'_j \le p_j$ for $1 \le j \le m$, then also $(p'_1, \dots, p'_m) \in \mathcal{R}(G)$.

Lovász discovered an elegant local condition that suffices to make Lemma L widely applicable [see J. Spencer, *Discrete Math.* **20** (1977), 69–76]:

**Theorem L.** *The probability vector $(p_1, \dots, p_m)$ is in $\mathcal{R}(G)$ when there are numbers $0 \le \theta_1, \dots, \theta_m < 1$ such that*

$$p_i = \theta_i \prod_{i \text{ --- } j \text{ in } G} (1 - \theta_j). \tag{134}$$

*Proof.* Exercise 344(e) proves that $\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) \ge (1 - \theta_1) \dots (1 - \theta_m)$. $\blacksquare$

James B. Shearer [*Combinatorica* **5** (1985), 241–245] went on to determine the exact maximum extent of $\mathcal{R}(G)$ for all graphs $G$, as we'll see later; and he also established the following important special case:

**Theorem J.** *Suppose every vertex of $G$ has degree $\le d$, where $d > 1$. Then $(p, \dots, p) \in \mathcal{R}(G)$ when $p \le (d - 1)^{d-1}/d^d$.*

*Proof.* See the interesting inductive argument in exercise 317. $\blacksquare$

This condition on $p$ holds whenever $p \le 1/(ed)$ (see exercise 319).

Further study led to a big surprise: The Local Lemma proves only that desirable combinatorial patterns *exist*, although they might be rare. But Robin Moser and Gábor Tardos discovered [*JACM* **57** (2010), 11:1–11:15] that we can efficiently *compute* a pattern that avoids all of the bad $A_j$, using an almost unbelievably simple algorithm analogous to WalkSAT!

**Algorithm M** (*Local resampling*). Given $m$ events $\{A_1, \dots, A_m\}$ that depend on $n$ Boolean variables $\{x_1, \dots, x_n\}$, this algorithm either finds a vector $x_1 \dots x_n$ for which none of the events is true, or loops forever. We assume that $A_j$ is a function of the variables $\{x_k \mid k \in \Xi_j\}$ for some given subset $\Xi_j \subseteq \{1, \dots, n\}$.

<!-- [Vol. 4B | Book Page 267 | PDF Page 287] -->
<a id="page-267"></a>

Whenever the algorithm assigns a value to $x_k$, it sets $x_k \leftarrow 1$ with probability $\xi_k$ and $x_k \leftarrow 0$ with probability $1 - \xi_k$, where $\xi_k$ is another given parameter.

- **M1.** [Initialize.] For $1 \le k \le n$, set $x_k \leftarrow [U < \xi_k]$, where $U$ is uniform in $[0\,.\,.\,1)$.
- **M2.** [Choose $j$.] Set $j$ to the index of any event such that $A_j$ is true. If no such $j$ exists, terminate successfully, having found a solution $x_1 \dots x_n$.
- **M3.** [Resample for $A_j$.] For each $k \in \Xi_j$, set $x_k \leftarrow [U < \xi_k]$, where $U$ is uniform in $[0\,.\,.\,1)$. Return to M2. $\blacksquare$

(We have stated Algorithm M in terms of binary variables $x_k$ purely for convenience. The same ideas apply when each $x_k$ has a discrete probability distribution on *any* set of values, possibly different for each $k$.)

To tie this algorithm to the Local Lemma, we assume that event $A_i$ holds with probability $\le p_i$ whenever the variables it depends on have the given distribution. For example, if $A_i$ is the event "$x_3 \ne x_5$" then $p_i$ must be at least $\xi_3(1 - \xi_5) + (1 - \xi_3)\xi_5$.

We also assume that there's a graph $G$ on vertices $\{1, \dots, m\}$ such that condition $(133)$ is true, and that $i \mathrel{\text{---}} j$ whenever $i \ne j$ and $\Xi_i \cap \Xi_j \ne \emptyset$. Then $G$ is a suitable dependency graph for $\{A_1, \dots, A_m\}$, because the events $A_{j_1}, \dots, A_{j_k}$ can't possibly influence $A_i$ when $i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k$. (Those events share no common variables with $A_i$.) We can also sometimes get by with fewer edges by making $G$ a *lopsidependency* graph; see exercise 351.

Algorithm M might succeed with *any* given events, purely by chance. But if the conditions of the Local Lemma are satisfied, success can be guaranteed:

**Theorem M.** *If $(133)$ holds with probabilities that satisfy condition $(134)$ of Theorem L, step M3 is performed for $A_j$ at most $\theta_j / (1 - \theta_j)$ times, on average.*

*Proof.* Exercise 352 shows that this result is a corollary of the more general analysis that is carried out below. The stated upper bound is good news, because $\theta_j$ is usually quite small. $\blacksquare$

### Traces and pieces.

The best way to understand why Algorithm M is so efficient is to view it algebraically in terms of "traces." The theory of traces is a beautiful area of mathematics in which amazingly simple proofs of profound results have been discovered. Its basic ideas were first formulated by P. Cartier and D. Foata [*Lecture Notes in Math.* **85** (1969)], then independently developed from another point of view by R. M. Keller [*JACM* **20** (1973), 514–537, 696–710] and A. Mazurkiewicz ["Concurrent program schemes and their interpretations," DAIMI Report PB 78 (Aarhus University, July 1977)]. Significant advances were made by G. X. Viennot [*Lecture Notes in Math.* **1234** (1985), 321–350], who presented many wide-ranging applications and explained how the theory could readily be visualized in terms of what he called "heaps of pieces."

Trace theory is the study of algebraic products whose variables are not necessarily commutative. Thus it forms a bridge between the study of strings (in which, for example, $acbbaca$ is quite distinct from $baccaab$) and the study of ordinary commutative algebra (in which both of those examples are equal to

<!-- [Vol. 4B | Book Page 268 | PDF Page 288] -->
<a id="page-268"></a>

$aaabbcc = a^3b^2c^2$). Each adjacent pair of letters $\{a, b\}$ either *commutes*, meaning that $ab = ba$, or *clashes*, meaning that $ab$ is different from $ba$. If, for instance, we specify that $a$ commutes with $c$ but that $b$ clashes with both $a$ and $c$, then $acbbaca$ is equal to $cabbaac$, and it has six variants altogether; similarly, there are ten equally good ways to write $baccaab$.

Formally speaking, a *trace* is an equivalence class of strings that can be converted to each other by repeatedly interchanging pairs of adjacent letters that don't clash. But we don't need to fuss about the fact that equivalence classes are present; we can simply represent a trace by any one of its equivalent strings, just as we don't distinguish between equivalent fractions such as $1/2$ and $3/6$.

Every graph whose vertices represent distinct letters defines a family of traces on those letters, when we stipulate that two letters clash if and only if they are adjacent in the graph. For example, the path graph $a \mathrel{\text{---}} b \mathrel{\text{---}} c$ corresponds to the rules stated above. The distinct traces for this graph are

$$\epsilon, a, b, c, aa, ab, ac, ba, bb, bc, cb, cc, aaa, aab, \dots, ccb, ccc, aaaa, \dots \tag{135}$$

if we list them first by size and then in lexicographic order. (Notice that $ca$ is absent, because $ac$ has already appeared.) The complete graph $K_n$ defines traces that are the same as strings, when *nothing* commutes; the empty graph $\overline{K_n}$ defines traces that are the same as monomials, when *everything* commutes. If we use the path $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$ to define clashes, the traces $bcebafdc$ and $efbcdbca$ turn out to be the same.

Viennot observed that partial commutativity is actually a familiar concept, if we regard the letters as "pieces" that occupy "territory." Pieces clash if and only if their territories overlap; pieces commute if and only if their territories are disjoint. A trace corresponds to stacking the pieces on top of one another, from left to right, letting each new piece "fall" until it either rests on the ground or on another piece. In the latter case, it must rest on the most recent piece with which it clashes. He called this configuration an *empilement*—a nice French word.

More precisely, each piece $a$ is assigned a nonempty subset $T(a)$ of some universe, and we say that $a$ clashes with $b$ if and only if $T(a) \cap T(b) \ne \emptyset$. For example, the constraints of the graph $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$ arise when we let

$$T(a) = \{1, 2\}, \quad T(b) = \{2, 3\}, \quad T(c) = \{3, 4\}, \quad \dots, \quad T(f) = \{6, 7\};$$

then the traces $bcebafdc$ and $efbcdbca$ both have

![Eq. (136): Empilement of traces bcebafdc and efbcdbca](../../assets/vol4b/eq136_empilement.png)

$$\tag{136}$$

as their empilement. (Readers who have played the game of Tetris® will immediately understand how such diagrams are formed, although the pieces in trace theory differ from those of Tetris because they occupy only a single horizontal level. Furthermore, each type of piece always falls in exactly the same place; and a piece's territory $T(a)$ might have "holes"—it needn't be connected.)

<!-- [Vol. 4B | Book Page 269 | PDF Page 289] -->
<a id="page-269"></a>

Two traces are the same if and only if they have the same empilement. In fact, the diagram implicitly defines a partial ordering on the pieces that appear; and the number of different strings that represent any given trace is the number of ways to sort that ordering topologically (see exercise 324).

Every trace $\alpha$ has a *length*, denoted by $|\alpha|$, which is the number of letters in any of its equivalent strings. It also has a *height*, written $h(\alpha)$, which is the number of levels in its empilement. For example, $|bcebafdc| = 8$ and $h(bcebafdc) = 4$.

### Arithmetic on traces.

To multiply traces, we simply concatenate them. If, for example, $\alpha = bcebafdc$ is the trace corresponding to $(136)$, then $\alpha\alpha^R = bcebafdccdfabecb$ has the following empilement:

![Eq. (137): Empilement multiplication of alpha and alpha^R](../../assets/vol4b/eq137_trace_mult.png)

$$\tag{137}$$

The algorithm in exercise 327 formulates this procedure precisely. A moment's thought shows that $|\alpha\beta| = |\alpha| + |\beta|$, $h(\alpha\beta) \le h(\alpha) + h(\beta)$, and $h(\alpha\alpha^R) = 2h(\alpha)$.

Traces can also be *divided*, in the sense that $\alpha = (\alpha\beta)/\beta$ can be determined uniquely when $\alpha\beta$ and $\beta$ are given. All we have to do is remove the pieces of $\beta$ from the pieces of $\alpha\beta$, one by one, working our way down from the top of the empilements. Similarly, the value of $\beta = \alpha \backslash (\alpha\beta)$ can be computed from the traces $\alpha$ and $\alpha\beta$. (See exercises 328 and 329.)

Notice that we could rotate diagrams like $(136)$ and $(137)$ by 90 degrees, thereby letting the pieces "fall" to the *left* instead of downwards. (We've used a left-to-right approach for similar purposes in Section 5.3.4, Fig. 50.) Or we could let them fall upwards, or to the right. Different orientations are sometimes more natural, depending on what we're trying to do.

We can also add and subtract traces, thereby obtaining polynomials in variables that are only partially commutative. Such polynomials can be multiplied in the normal way; for example, $(\alpha + \beta)(\gamma - \delta) = \alpha\gamma - \alpha\delta + \beta\gamma - \beta\delta$. Indeed, we can even work with *infinite* sums, at least formally: The generating function for all traces that belong to the graph $a \mathrel{\text{---}} b \mathrel{\text{---}} c$ is

$$1 + a + b + c + aa + ab + ac + ba + bb + bc + cb + cc + aaa + \dots + ccc + aaaa + \dots\,. \tag{138}$$

(Compare with $(135)$; we now use $1$, not $\epsilon$, to stand for the empty string.)

The infinite sum $(138)$ can actually be expressed in closed form: It equals

$$\frac{1}{1 - a - b - c + ac} = 1 + (a + b + c - ac) + (a + b + c - ac)^2 + \dots, \tag{139}$$

<!-- [Vol. 4B | Book Page 270 | PDF Page 290] -->
<a id="page-270"></a>

an identity that is correct not only when the variables are commutative, but also in the algebra of traces, when variables commute only when they don't clash.

In their original monograph of 1969, Cartier and Foata showed that the sum of all traces with respect to *any* graph can be expressed in a remarkably simple way that generalizes $(139)$. Let's define the *Möbius function* of a trace $\alpha$ with respect to a graph $G$ by the rule

$$\mu_G(\alpha) = \begin{cases} 0, & \text{if } h_G(\alpha) > 1; \\ (-1)^{|\alpha|}, & \text{otherwise.} \end{cases} \tag{140}$$

(The classical Möbius function $\mu(n)$ for integers, defined in exercise 4.5.2–10, is analogous.) Then the *Möbius series* for $G$ is defined to be

$$M_G = \sum_{\alpha} \mu_G(\alpha)\alpha, \tag{141}$$

where the sum is over all traces. This sum is a polynomial, when $G$ is finite, because it contains exactly one nonzero term for every independent set of vertices in $G$; therefore we might call it the *Möbius polynomial*. For example, when $G$ is the path $a \mathrel{\text{---}} b \mathrel{\text{---}} c$, we have $M_G = 1 - a - b - c + ac$, the denominator in $(139)$. Cartier and Foata's generalization of $(139)$ has a remarkably simple proof:

**Theorem F.** *The generating function $T_G$ for the sum of all traces, with respect to any graph $G$, is $1/M_G$.*

*Proof.* We want to show that $M_G T_G = 1$, in the (partially commutative) algebra of traces. This infinite product is $\sum_{\alpha, \beta} \mu_G(\alpha)\alpha\beta = \sum_{\gamma} \sum_{\alpha, \beta} \mu_G(\alpha)\gamma[\gamma = \alpha\beta]$.

Hence we want to show that the sum of $\mu_G(\alpha)$, over all ways to factorize $\gamma = \alpha\beta$ as the product of two traces $\alpha$ and $\beta$, is zero whenever $\gamma$ is nonempty.

But that's easy. We can assume that the letters are ordered in some arbitrary fashion. Let $a$ be the smallest letter in the bottom level of $\gamma$'s empilement. We can restrict attention to cases where $\alpha$ consists of independent (commuting) letters (pieces), because $\mu_G(\alpha) = 0$ otherwise. Now if $\alpha = a\alpha'$ for some trace $\alpha'$, let $\beta' = a\beta$; otherwise we must have $\beta = a\beta'$ for some trace $\beta'$, and we let $\alpha' = a\alpha$. In both cases $\alpha\beta = \alpha'\beta'$, $(\alpha')' = \alpha$, $(\beta')' = \beta$, and $\mu_G(\alpha) + \mu_G(\alpha') = 0$. So we've grouped all possible factorizations of $\gamma$ into pairs that cancel out in the sum. $\blacksquare$

The Möbius series for any graph can be computed recursively via the formula

$$M_G = M_{G \setminus a} - aM_{G \setminus a^*}, \qquad a^* = \{a\} \cup \{b \mid a \mathrel{\text{---}} b\}, \tag{142}$$

where $a$ is any letter (vertex) of $G$, because we have $a \notin I$ or $a \in I$ whenever $I$ is independent. For example, if $G$ is the path $a \mathrel{\text{---}} b \mathrel{\text{---}} c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$, then $G \setminus a^* = G\mathbin{|}\{c, d, e, f\}$ is the path $c \mathrel{\text{---}} d \mathrel{\text{---}} e \mathrel{\text{---}} f$; repeated use of $(142)$ yields

$$\begin{aligned}
M_G = 1 &- a - b - c - d - e - f + ac + ad + ae + af \\
&+ bd + be + bf + ce + cf + df - ace - acf - adf - bdf
\end{aligned} \tag{143}$$

in this case. Since $M_G$ is a polynomial, we can indicate its dependence on the variables by writing $M_G(a, b, c, d, e, f)$. Notice that $M_G$ is always multilinear (that is, linear in each variable); and $M_{G \setminus a}(b, c, d, e, f) = M_G(0, b, c, d, e, f)$.

<!-- [Vol. 4B | Book Page 271 | PDF Page 291] -->
<a id="page-271"></a>

In applications we often want to replace each letter in the polynomial by a single variable, such as $z$, and write $M_G(z)$. The polynomial in $(143)$ then becomes $M_G(z) = 1 - 6z + 10z^2 - 4z^3$; and we can conclude from Theorem F that the number of traces of length $n$ with respect to $G$ is $[z^n]\,1/(1 - 6z + 10z^2 - 4z^3) = \frac{1}{4}(2 + \sqrt{2})^{n+2} + \frac{1}{4}(2 - \sqrt{2})^{n+2} - 2^{n+1}$.

Although $(142)$ is a simple recurrence for $M_G$, we can't conclude that $M_G$ is easy to compute when $G$ is a large and complicated graph. Indeed, the degree of $M_G$ is the size of a maximum independent set in $G$; and it's NP-hard to determine that number! On the other hand, there are many classes of graphs, such as interval graphs and forests, for which $M_G$ can be computed in linear time.

If $\alpha$ is any trace, the letters that can occur first in a string that represents it are called the *sources* of $\alpha$; these are the pieces on the bottom level of $\alpha$'s empilement, also called its minimal pieces. Dually, the letters that can occur last are the *sinks* of $\alpha$, its maximal pieces. A trace that has only one source is called a *cone*; in this case all pieces are ultimately supported by a single piece at the bottom. A trace that has only one sink is, similarly, called a *pyramid*. Viennot proved a nice generalization of Theorem F in his lecture notes:

$$M_{G \setminus A} / M_G \text{ is the sum of all traces whose sources are contained in } A. \tag{144}$$

(See exercise 338; Theorem F is the special case where $A$ is the set of all vertices.) In particular, the cones for which $a$ is the only source are generated by

$$M_{G \setminus a} / M_G - 1 = aM_{G \setminus a^*} / M_G. \tag{145}$$

### \*Traces and the Local Lemma.

Now we're ready to see why the theory of traces is intimately connected with the Local Lemma. If $G$ is any graph on the vertices $\{1, \dots, m\}$, we say that $\mathcal{R}(G)$ is the set of all nonnegative vectors $(p_1, \dots, p_m)$ such that $M_G(p'_1, \dots, p'_m) > 0$ whenever $0 \le p'_j \le p_j$ for $1 \le j \le m$. This definition of $\mathcal{R}(G)$ is consistent with the implicit definition already given in Lemma L, because of the following characterization found by J. B. Shearer:

**Theorem S.** *Under condition $(133)$ of Lemma L, $(p_1, \dots, p_m) \in \mathcal{R}(G)$ implies*

$$\Pr(\overline{A}_1 \cap \dots \cap \overline{A}_m) \ge M_G(p_1, \dots, p_m) > 0. \tag{146}$$

*Conversely, if $(p_1, \dots, p_m) \notin \mathcal{R}(G)$, there are events $B_1, \dots, B_m$ such that*

$$\Pr(B_i \mid \overline{B}_{j_1} \cap \dots \cap \overline{B}_{j_k}) = p_i \text{ whenever } k \ge 0 \text{ and } i \mathrel{\not\text{---}} j_1, \dots, i \mathrel{\not\text{---}} j_k, \tag{147}$$

*and $\Pr(\overline{B}_1 \cap \dots \cap \overline{B}_m) = 0$.*

*Proof.* When $(p_1, \dots, p_m) \in \mathcal{R}(G)$, exercise 344 proves that there's a unique distribution for events $B_1, \dots, B_m$ such that they satisfy $(147)$ and also

$$\Pr\biggl(\bigcap_{j \in J} \overline{A}_j\biggr) \ge \Pr\biggl(\bigcap_{j \in J} \overline{B}_j\biggr) = M_G\bigl(p_1[1 \in J], \dots, p_m[m \in J]\bigr) \tag{148}$$

for every subset $J \subseteq \{1, \dots, m\}$. In this "extreme" worst-possible distribution, $\Pr(B_i \cap B_j) = 0$ whenever $i \mathrel{\text{---}} j$ in $G$. Exercise 345 proves the converse. $\blacksquare$

<!-- [Vol. 4B | Book Page 272 | PDF Page 292] -->
<a id="page-272"></a>

Given a probability vector $(p_1, \dots, p_m)$, let

$$M_G^*(z) = M_G(p_1 z, \dots, p_m z). \tag{149}$$

Theorem F tells us that the coefficient of $z^n$ in the power series $1/M_G^*(z)$ is the sum of all traces of length $n$ for $G$. Since this coefficient is nonnegative, we know by Pringsheim's theorem (see exercise 348) that the power series converges for all $z < 1 + \delta$, where $1 + \delta$ is the smallest real root of the polynomial equation $M_G^*(z) = 0$; this number $\delta$ is called the *slack* of $(p_1, \dots, p_m)$ with respect to $G$.

It's easy to see that $(p_1, \dots, p_m) \in \mathcal{R}(G)$ if and only if the slack is positive. For if $\delta \le 0$, the probabilities $(p'_1, \dots, p'_m)$ with $p'_j = (1 + \delta)p_j$ make $M_G = 0$. But if $\delta > 0$, the power series converges when $z = 1$. And (since it represents the sum of all traces) it also converges to the positive number $1/M_G$ if any $p_j$ is decreased; hence $(p_1, \dots, p_m)$ lies in $\mathcal{R}(G)$ by definition. Indeed, this argument shows that, when $(p_1, \dots, p_m) \in \mathcal{R}(G)$, we can actually *increase* the probabilities to $((1 + \epsilon)p_1, \dots, (1 + \epsilon)p_m)$, and they will still lie in $\mathcal{R}(G)$ whenever $\epsilon < \delta$.

Let's return now to Algorithm M. Suppose the successive bad events $A_j$ that step M3 tries to quench are $X_1, X_2, \dots, X_N$, where $N$ is the total number of times step M3 is performed (possibly $N = \infty$). To prove that Algorithm M is efficient, we shall show that this random variable $N$ has a small expected value, in the probability space of the independent uniform deviates $U$ that appear in steps M1 and M3. The main idea is that $X_1 X_2 \dots X_N$ is essentially a trace for the underlying graph; hence we can consider it as an empilement of pieces.

Some simple and concrete examples will help to develop our intuition; we shall consider two case studies. In both cases there are $m = 6$ events $A, B, C, D, E, F$, and there are $n = 7$ variables $x_1 \dots x_7$. Each variable is a random bit; thus $\xi_1 = \dots = \xi_7 = 1/2$ in the algorithm. Event $A$ depends on $x_1 x_2$, while $B$ depends on $x_2 x_3, \dots,$ and $F$ depends on $x_6 x_7$. Furthermore, each event occurs with probability $1/4$. In Case 1, each event is true when its substring is '$10$'; thus all events are false if and only if $x_1 \dots x_7$ is sorted—that is, $x_1 \le x_2 \le \dots \le x_7$. In Case 2, each event is true when its substring is '$11$'; thus all events are false if and only if $x_1 \dots x_7$ has no two consecutive $1$s.

What happens when we apply Algorithm M to those two cases? One possible scenario is that step M3 is applied $N = 8$ times, with $X_1 X_2 \dots X_8 = BCEBAFDC$. The actual changes to the bits $x_1 \dots x_7$ might then be

![Eq. (150): Case 1 and Case 2 bit changes for X_1...X_8 = BCEBAFDC](../../assets/vol4b/eq150_case1_case2.png)

$$\tag{150}$$

(Read $x_1 \dots x_7$ from top to bottom in these diagrams, and scan from left to right. Each module '$\bullet\!-\!\bullet$' means "replace the two bad bits at the left by two random bits

<!-- [Vol. 4B | Book Page 273 | PDF Page 293] -->
<a id="page-273"></a>

at the right." In examples such as this, any valid solution $x_1 \dots x_7$ can be placed at the far right; all values to the left of the modules are then forced.)

Notice that these diagrams are like the empilement $(136)$, except that they've been rotated $90^\circ$. We know from $(136)$ that the same diagram applies to the scenario $EFBCDBCA$ as well as to $BCEBAFDC$, because they're the same, as traces. Well $\dots$, not quite! In truth, $EFBCDBCA$ doesn't give exactly the same result as $BCEBAFDC$ in Algorithm M, if we execute that algorithm as presently written. But the results *would* be identical if we used *separate* streams of independent random numbers $U_k$ for each variable $x_k$. Thus we can legitimately *equate* equivalent traces, in the probability space of our random events.

The algorithm runs much faster in practice when it's applied to Case 1 than when it's applied to Case 2. How can that be? Both of the diagrams in $(150)$ occur with the same probability, namely $(1/2)^7(1/4)^8$, as far as the random numbers are concerned. And every diagram for Case 1 has a corresponding diagram for Case 2; so we can't distinguish the cases by the number of different diagrams. The real difference comes from the fact that, in Case 1, we never have two events to choose from in step M2, unless they are disjoint and can be handled in either order. In Case 2, by contrast, we are deluged at almost every step with events that need to be snuffed out. Therefore the scenario at the right of $(150)$ is actually quite unlikely; why should the algorithm pick $B$ as the first event to correct, and then $C$, rather than $A$? Whatever method is used in step M2, we'll find that the diagrams for Case 2 will occur less frequently than dictated by the strict probabilities, because of the decreasing likelihood that any particular event will be worked on next, in the presence of competing choices. (See also exercise 353.)

Worst-case upper bounds on the running time of Algorithm M therefore come from situations like Case 1. In general, the empilement $BCEBAFDC$ in $(150)$ will occur in a run of Algorithm M with probability at most $bcebafdc$, if we write '$a$' for the probabilistic upper bound for event $A$ that is denoted by '$p_i$' in $(133)$ when $A$ is $A_i$, and if '$b$', $\dots$, '$f$' are similar for $B, \dots, F$. The reason is that $bcebafdc$ is clearly the probability that those events are produced by the independent random variables $x_k$ set by the algorithm, if the layers of the corresponding empilement are defined by dependencies between the variable sets $\Xi_j$. And even if events in the same layer are dependent (by shared variables) yet not lopsidependent (in the sense of exercise 351), such events are positively correlated; so the FKG inequality of exercise MPR–61, which holds for the Bernoulli-distributed variables of Algorithm M, shows that $bcebafdc$ is an upper bound. Furthermore the probability that step M2 actually chooses $B, C, E, B, A, F, D$, and $C$ to work on is at most $1$.

Therefore, when $(p_1, \dots, p_m) \in \mathcal{R}(G)$, Algorithm M's running time is maximized when it is applied to events $B_1, \dots, B_m$ that have the extreme distribution $(148)$ of exercise 344. And we can actually write down the *generating function* for the running time with respect to those extreme events: We have

$$\sum_{N \ge 0} \Pr(\text{Algorithm M on } B_1, \dots, B_m \text{ does } N \text{ resamplings})z^N = \frac{M_G^*(1)}{M_G^*(z)}, \tag{151}$$

<!-- [Vol. 4B | Book Page 274 | PDF Page 294] -->
<a id="page-274"></a>

where $M_G^*(z)$ is defined in $(149)$, because the coefficient of $z^N$ in $1/M_G^*(z)$ is the sum of the probabilities of all the traces of length $N$. Theorem F describes the meaning of $1/M_G^*(1)$ as a "formal" power series in the variables $p_i$; we proved it without considering whether or not the infinite sum converges when those variables receive numerical values. But when $(p_1, \dots, p_m) \in \mathcal{R}(G)$, this series is indeed convergent (it even has a positive "slack").

This reasoning leads to the following theorem of K. Kolipaka and M. Szegedy [*STOC* **43** (2011), 235–243]:

**Theorem K.** *If $(p_1, \dots, p_m) \in \mathcal{R}(G)$, Algorithm M resamples $\Xi_j$ at most*

$$E_j = p_j M_{G \setminus A_j^*}(p_1, \dots, p_m) / M_G(p_1, \dots, p_m) \tag{152}$$

*times, on the average. In particular, the expected number of iterations of step M3 is at most $E_1 + \dots + E_m \le m/\delta$, where $\delta$ is the slack of $(p_1, \dots, p_m)$.*

*Proof.* The extreme distribution $B_1, \dots, B_m$ maximizes the number of times $\Xi_j$ is resampled, and the generating function for that number in the extreme case is

$$\frac{M_G(p_1, \dots, p_{j-1}, p_j, p_{j+1}, \dots, p_m)}{M_G(p_1, \dots, p_{j-1}, p_j z, p_{j+1}, \dots, p_m)}. \tag{153}$$

Differentiating with respect to $z$, then setting $z \leftarrow 1$, gives $(152)$, because the derivative of the denominator is $-p_j M_{G \setminus A_j^*}(p_1, \dots, p_m)$ by $(141)$.

The stated upper bound on $E_1 + \dots + E_m$ is proved in exercise 355. $\blacksquare$

### \*Message passing.

Physicists who study statistical mechanics have developed a significantly different way to apply randomization to satisfiability problems, based on their experience with the behavior of large systems of interacting particles. From their perspective, a set of Boolean variables whose values are $0$ or $1$ is best viewed as an ensemble of particles that have positive or negative "spin"; these particles affect each other and change their spins according to local attractions and repulsions, analogous to laws of magnetism. A satisfiability problem can be formulated as a joint probability distribution on spins for which the states of minimum "energy" are achieved precisely when the spins satisfy as many clauses as possible.

In essence, their approach amounts to considering a bipartite structure in which each variable is connected to one or more clauses, and each clause is connected to one or more variables. We can regard both variables and clauses as active agents, who continually tweet to their neighbors in this social network. A variable might inform its clauses that "I think I should probably be true"; but several of those clauses might reply, "I really wish you were false." By carefully balancing these messages against each other, such local interactions can propagate and build up more and more knowledge of distant connections, often converging to a state where the whole network is reasonably happy.

A particular message-passing strategy called *survey propagation* [A. Braunstein, M. Mézard, and R. Zecchina, *Random Structures & Algorithms* **27** (2005),

<!-- [Vol. 4B | Book Page 275 | PDF Page 295] -->
<a id="page-275"></a>

201–226] has proved to be astonishingly good at solving random satisfiability problems in the "hard" region just before the threshold of unsatisfiability.

Let $C$ be a clause and let $l$ be one of its literals. A "survey message" $\eta_{C \to l}$ is a fraction between $0$ and $1$ that represents how urgently $C$ wants $l$ to be true. If $\eta_{C \to l} = 1$, the truth of $l$ is desperately needed, lest $C$ be false; but if $\eta_{C \to l} = 0$, clause $C$ isn't the least bit worried about the value of variable $|l|$. Initially we set each $\eta_{C \to l}$ to a completely random fraction.

We shall consider an extension of the original survey propagation method [see J. Chavas, C. Furtlehner, M. Mézard, and R. Zecchina, *J. Statistical Mechanics* (November 2005), P11016:1–25; A. Braunstein and R. Zecchina, *Physical Review Letters* **96** (27 January 2006), 030201:1–4], which introduces additional "reinforcement messages" $\eta_l$ for each literal $l$. These new messages, which are initially all zero, represent an external force that acts on $l$. They help to focus the network activity by reinforcing decisions that have turned out to be fruitful.

Suppose $v$ is a variable that appears in just three clauses: positively in $A$ and $B$, negatively in $C$. This variable will respond to its incoming messages $\eta_{A \to v}$, $\eta_{B \to v}$, $\eta_{C \to \bar{v}}$, $\eta_v$, and $\eta_{\bar{v}}$ by computing two "flexibility coefficients," $\pi_v$ and $\pi_{\bar{v}}$, using the following formulas:

$$\pi_v = (1 - \eta_v)(1 - \eta_{A \to v})(1 - \eta_{B \to v}), \qquad \pi_{\bar{v}} = (1 - \eta_{\bar{v}})(1 - \eta_{C \to \bar{v}}).$$

If, for instance, $\eta_v = \eta_{\bar{v}} = 0$ while $\eta_{A \to v} = \eta_{B \to v} = \eta_{C \to \bar{v}} = 2/3$, then $\pi_v = 1/9$, $\pi_{\bar{v}} = 1/3$. The $\pi$'s are essentially dual to the $\eta$'s, because high urgency corresponds to low flexibility and vice versa. The general formula for each literal $l$ is

$$\pi_l = (1 - \eta_l)\prod_{l \in C}(1 - \eta_{C \to l}). \tag{154}$$

Survey propagation uses these coefficients to estimate variable $v$'s tendency to be either $1$ (true), $0$ (false), or $*$ (wild), by computing three numbers

$$p = \frac{(1 - \pi_v)\pi_{\bar{v}}}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}, \quad q = \frac{(1 - \pi_{\bar{v}})\pi_v}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}, \quad r = \frac{\pi_v\pi_{\bar{v}}}{\pi_v + \pi_{\bar{v}} - \pi_v\pi_{\bar{v}}}; \tag{155}$$

then $p + q + r = 1$, and $(p, q, r)$ is called the "field" of $v$, representing respectively (truth, falsity, wildness). The field turns out to be $(8/11, 2/11, 1/11)$ in our example above, indicating that $v$ should probably be assigned the value $1$. But if $\eta_{A \to v}$ and $\eta_{B \to v}$ had been only $1/3$ instead of $2/3$, the field would have been $(5/17, 8/17, 4/17)$, and we would probably want $v = 0$ in order to satisfy clause $C$. Figure 94 shows lines of constant $p - q$ as a function of $\pi_v$ and $\pi_{\bar{v}}$; the most decisive cases ($|p - q| \approx 1$) occur at the lower right and upper left.

![Fig. 94. Lines of constant bias in a variable's "field."](../../assets/vol4b/fig94_survey_prop_field.png)

**Fig. 94.** Lines of constant bias in a variable's "field."

<!-- [Vol. 4B | Book Page 276 | PDF Page 296] -->
<a id="page-276"></a>

If $\pi_v = \pi_{\bar{v}} = 0$, there's no flexibility at all: Variable $v$ is being asked to be both true and false. The field is undefined in such cases, and the survey propagation method hopes that this doesn't happen.

After each literal $l$ has computed its flexibility, the clauses that involve $l$ or $\bar{l}$ can use $\pi_l$ and $\pi_{\bar{l}}$ to refine their survey messages. Suppose, for example, that $C$ is the clause $u \lor \bar{v} \lor w$. It will replace the former messages $\eta_{C \to u}$, $\eta_{C \to \bar{v}}$, $\eta_{C \to w}$ by

$$\eta'_{C \to u} = \gamma_{\bar{v} \to C}\gamma_{w \to C}, \qquad \eta'_{C \to \bar{v}} = \gamma_{u \to C}\gamma_{w \to C}, \qquad \eta'_{C \to w} = \gamma_{u \to C}\gamma_{\bar{v} \to C},$$

where each $\gamma_{l \to C}$ is a "bias message" received from literal $l$,

$$\gamma_{l \to C} = \frac{(1 - \pi_{\bar{l}})\pi_l / (1 - \eta_{C \to l})}{\pi_{\bar{l}} + (1 - \pi_{\bar{l}})\pi_l / (1 - \eta_{C \to l})}, \tag{156}$$

reflecting $l$'s propensity to be false in clauses other than $C$. In general we have

$$\eta'_{C \to l} = \biggl(\prod_{l' \in C} \gamma_{l' \to C}\biggr)\Big/\gamma_{l \to C}. \tag{157}$$

(Appropriate conventions must be used to avoid division by zero in formulas $(156)$ and $(157)$; see exercise 359.)

New reinforcement messages $\eta'_l$ can also be computed periodically, using the formula

$$\eta'_l = \frac{\kappa(\pi_{\bar{l}} \mathbin{\dot{-}} \pi_l)}{\pi_l + \pi_{\bar{l}} - \pi_l\pi_{\bar{l}}} \tag{158}$$

for each literal $l$; here $x \mathbin{\dot{-}} y$ denotes $\max(x - y, 0)$, and $\kappa$ is a reinforcement parameter specified by the algorithm. Notice that $\eta'_l > 0$ only if $\eta'_{\bar{l}} = 0$.

For example, here are messages that might be passed when we want to satisfy the seven clauses of $(7)$:

$$\begin{array}{c@{\;}c@{\;}ccccccc}
l_1 & l_2 & l_3 & \eta_{C \to l_1} & \eta_{C \to l_2} & \eta_{C \to l_3} & \gamma_{l_1 \to C} & \gamma_{l_2 \to C} & \gamma_{l_3 \to C} \\
1 & 2 & \bar{3} & 0 & 0 & 0 & 3/5 & 0 & 0 \\
\bar{1} & \bar{2} & 3 & 1/5 & 0 & 0 & 0 & 3/5 & 1/3 \\
2 & 3 & \bar{4} & 1/5 & 0 & 0 & 0 & 1/3 & 3/5 \\
\bar{2} & \bar{3} & 4 & 0 & 0 & 0 & 3/5 & 0 & 0 \\
1 & 3 & 4 & 0 & 0 & 1/5 & 3/5 & 1/3 & 0 \\
\bar{1} & \bar{3} & \bar{4} & 0 & 0 & 0 & 0 & 0 & 3/5 \\
\bar{1} & 2 & 4 & 0 & 0 & 0 & 0 & 0 & 0
\end{array}
\qquad
\begin{array}{ccc}
l & \pi_l & \eta_l \\
1 & 1 & 0 \\
\bar{1} & 2/5 & 1/2 \\
2 & 2/5 & 1/2 \\
\bar{2} & 1 & 0 \\
3 & 1 & 0 \\
\bar{3} & 2/3 & 1/3 \\
4 & 2/5 & 1/2 \\
\bar{4} & 1 & 0
\end{array} \tag{159}$$

(Recall that the only solutions to these clauses are $\bar{1}\,2\,3\,4$ and $\bar{1}\,2\,\bar{3}\,4$.) In this case the reader may verify that the messages of $(159)$ constitute a "fixed point": The $\eta$ messages determine the $\pi$'s; conversely, we also have $\eta'_{C \to l} = \eta_{C \to l}$ for all clauses $C$ and all literals $l$, if the reinforcement messages $\eta_l$ remain constant.

Exercise 361 proves that every solution to a satisfiable set of clauses yields a fixed point of the simultaneous equations $(154)$, $(156)$, $(157)$, with the property that $\eta_l = [l \text{ is true in the solution}]$.

<!-- [Vol. 4B | Book Page 277 | PDF Page 297] -->
<a id="page-277"></a>

Experiments with this message-passing strategy have shown, however, that the best results are obtained by using it only for preliminary screening, with the goal of discovering variables whose settings are most critical; we needn't continue to transmit messages until every clause is fully satisfied. Once we've assigned suitable values to the most delicate variables, we're usually left with a residual problem that can readily be solved by other algorithms such as WalkSAT.

The survey, reinforcement, and bias messages can be exchanged using a wide variety of different protocols. The following procedure incorporates two ideas from an implementation prepared by C. Baldassi in 2012: (1) The reinforcement strength $\kappa$ begins at zero, but approaches $1$ exponentially. (2) Variables are rated $1$, $0$, or $*$ after each reinforcement, according as $\max(p, q, r)$ in their current field is $p$, $q$, or $r$. If every clause then has at least one literal that is true or $*$, message passing will cease even though some surveys might still be fluctuating.

**Algorithm S** (*Survey propagation*). Given $m$ nonempty clauses on $n$ variables, this algorithm tries to assign values to most of the variables in such a way that the still-unsatisfied clauses will be relatively easy to satisfy. It maintains arrays $\pi_l$ and $\eta_l$ of floating point numbers for each literal $l$, as well as $\eta_{C \to l}$ for each clause $C$ and each $l \in C$. It has a variety of parameters: $\rho$ (the damping factor for reinforcement), $N_0$ and $N$ (the minimum and maximum iteration limits), $\epsilon$ (the tolerance for convergence), and $\psi$ (the confidence level).

- **S1.** [Initialize.] Set $\eta_l \leftarrow \pi_l \leftarrow 0$ for all literals $l$, and $\eta_{C \to l} \leftarrow U$ for all clauses $C$ and $l \in C$, where $U$ is uniformly random in $[0\,.\,.\,1)$. Also set $i \leftarrow 0$, $\phi \leftarrow 1$.
- **S2.** [Done?] Terminate unsuccessfully if $i \ge N$. If $i$ is even or $i < N_0$, go to S5.
- **S3.** [Reinforce.] Set $\phi \leftarrow \rho\phi$ and $\kappa \leftarrow 1 - \phi$. Replace $\eta_l$ by $\eta'_l$ for all literals $l$, using $(158)$; but terminate unsuccessfully if $\pi_l = \pi_{\bar{l}} = 0$.
- **S4.** [Test pseudo-satisfiability.] Go to S5 if there is at least one clause whose literals $l$ all appear to be false, in the sense that $\pi_{\bar{l}} < \pi_l$ and $\pi_{\bar{l}} < \frac{1}{2}$ (see exercise 358). Otherwise go happily to S8.
- **S5.** [Compute the $\pi$'s.] Compute each $\pi_l$, using $(154)$; see also exercise 359.
- **S6.** [Update the surveys.] Set $\delta \leftarrow 0$. For all clauses $C$ and literals $l \in C$, compute $\eta'_{C \to l}$ using $(157)$, and set $\delta \leftarrow \max(\delta, |\eta'_{C \to l} - \eta_{C \to l}|)$, $\eta_{C \to l} \leftarrow \eta'_{C \to l}$.
- **S7.** [Loop on $i$.] If $\delta \ge \epsilon$, set $i \leftarrow i + 1$ and return to S2.
- **S8.** [Reduce the problem.] Assign a value to each variable whose field satisfies $|p - q| \ge \psi$. (Exercise 362 has further details.) $\blacksquare$

Computational experience—otherwise known as trial and error—suggests suitable parameter values. The defaults $\rho = .995$, $N_0 = 5$, $N = 1000$, $\epsilon = .01$, and $\psi = .50$ seem to provide a decent starting point for problems of modest size. They worked well, for instance, when the author first tried a random 3SAT problem with $42{,}000$ clauses and $10{,}000$ variables: These clauses were pseudo-satisfiable when $i = 143$ (although $\delta \approx .43$ was still rather large); then step S8 fixed the values of $8{,}282$ variables with highly biased fields, and unit propagation gave values to $57$ variables more. This process needed only about $218$ megamems of calculation. The reduced problem had $1526$ 2-clauses and $196$ 3-clauses on

<!-- [Vol. 4B | Book Page 278 | PDF Page 298] -->
<a id="page-278"></a>

$1464$ variables (because many other variables were no longer needed); $626$ steps of WalkSAT polished it off after an additional $42$ kilomems. By contrast, when WalkSAT was presented with the original problem (using $p = .57$), it needed more than $31$ million steps to find a solution after $3.4$ gigamems of computation.

Similarly, the author's first experience applying survey propagation to a random 3SAT problem on $n = 10^6$ variables with $m = 4.2n$ clauses was a smashing success: More than $800{,}000$ variables were eliminated after only $32.8$ gigamems of computation, and WalkSAT solved the residual clauses after $8.5$ megamems more. By contrast, pure WalkSAT needed $237$ gigamems to perform $2.1$ billion steps.

A million-variable problem with $4{,}250{,}000$ clauses proved to be more challenging. These additional $50{,}000$ clauses put the problem well beyond WalkSAT's capability; and Algorithm S failed too, with its default parameters. However, the settings $\rho = .9999$ and $N_0 = 9$ slowed the reinforcement down satisfactorily, and produced some instructive behavior. Consider the matrix

$$\begin{pmatrix}
3988 & 3651 & 3071 & 2339 & 1741 & 1338 & 946 & 702 & 508 & 329 \\
5649 & 5408 & 4304 & 3349 & 2541 & 2052 & 1448 & 1050 & 666 & 510 \\
8497 & 7965 & 6386 & 4918 & 3897 & 3012 & 2248 & 1508 & 1075 & 718 \\
11807 & 11005 & 8812 & 7019 & 5328 & 4135 & 3117 & 2171 & 1475 & 1063 \\
15814 & 14789 & 11726 & 9134 & 7188 & 5425 & 4121 & 3024 & 2039 & 1372 \\
20437 & 19342 & 15604 & 12183 & 9397 & 7263 & 5165 & 3791 & 2603 & 1781 \\
26455 & 24545 & 19917 & 15807 & 12043 & 9161 & 6820 & 5019 & 3381 & 2263 \\
33203 & 31153 & 25052 & 19644 & 15587 & 11802 & 8865 & 6309 & 4417 & 2919 \\
39962 & 38097 & 31060 & 24826 & 18943 & 14707 & 10993 & 7924 & 5225 & 3637 \\
40731 & 40426 & 32716 & 26561 & 20557 & 15739 & 11634 & 8327 & 5591 & 4035
\end{pmatrix},$$

which shows the distribution of $\pi_{\bar{v}}$ versus $\pi_v$ (see Fig. 94); for example, '$3988$' at the upper left means that $3988$ of the million variables had $\pi_{\bar{v}}$ between $0.0$ and $0.1$ and $\pi_v$ between $0.9$ and $1.0$. This distribution, which appeared after $\delta$ had been reduced to $\approx 0.0098$ by $110$ iterations, is terrible—very few variables are biased in a meaningful way. Therefore another run was made with $\epsilon$ reduced to $.001$; but that failed to converge after $1000$ iterations. Finally, with $\epsilon = .001$ and $N = 2000$, pseudo-satisfaction occurred at $i = 1373$, with the nice distribution

$$\begin{pmatrix}
406678 & 1946 & 1045 & 979 & 842 & 714 & 687 & 803 & 1298 & 167649 \\
338 & 2 & 2 & 3 & 0 & 3 & 1 & 4 & 2 & 1289 \\
156 & 1 & 0 & 0 & 0 & 1 & 0 & 2 & 1 & 875 \\
118 & 4 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 743 \\
99 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 663 \\
62 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 3 & 810 \\
41 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1015 \\
55 & 0 & 0 & 0 & 1 & 0 & 1 & 1 & 0 & 1139 \\
63 & 0 & 0 & 1 & 0 & 0 & 0 & 1 & 2 & 1949 \\
116 & 61 & 72 & 41 & 61 & 103 & 120 & 162 & 327 & 406839
\end{pmatrix}$$

(although $\delta$ was now $\approx 1$!). The biases were now pronounced, yet not entirely reliable; the $\psi$ parameter had to be raised, in order to avoid a contradiction when propagating unit literals in the reduced problem. Finally, with $\psi = .99$, more than $800{,}000$ variables could be set successfully. A solution was obtained after $210$ gigamems (including $21$ megamems for WalkSAT to finish the job).

Even better results occur when step S8 is allowed to backtrack, resetting less-biased variables when problems arise. See R. Marino, G. Parisi, and F. Ricci-Tersenghi, *Nature Communications* **7**, 12996 (2016), 1–8.

<!-- [Vol. 4B | Book Page 279 | PDF Page 299] -->
<a id="page-279"></a>

Success with survey propagation isn't guaranteed. But hey, when it works, it's sometimes the only known way to solve a particularly tough problem.

Algorithm S may be viewed as an extension of the "belief propagation" messages used in the study of Bayesian networks [see J. Pearl, *Probabilistic Reasoning in Intelligent Systems* (1988), Chapter 4]; it essentially goes beyond Boolean logic on $\{0, 1\}$ to a three-valued logic on $\{0, 1, *\}$. Analogous message-passing heuristics had actually been considered much earlier by H. A. Bethe and R. E. Peierls [*Proc. Royal Society of London* **A150** (1935), 552–575], and independently by R. G. Gallager [*IRE Transactions* **IT-8** (1962), 21–28]. For further information see M. Mézard and A. Montanari, *Information, Physics, and Computation* (2009), Chapters 14–22.

### \*Preprocessing of clauses.

A SAT-solving algorithm will often run considerably faster if its input has been transformed into an equivalent but simpler set of clauses. Such transformations and simplifications typically require data structures that would be inappropriate for the main work of a solver, so they are best considered separately.

Of course we can combine a preprocessor and a solver into a single program; and "preprocessing" techniques can be applied again after new clauses have been learned, if we reach a stage where we want to clean up and start afresh. In the latter case the simplifications are called *inprocessing*. But the basic ideas are most easily explained by assuming that we just want to preprocess a given family of clauses $F$. Our goal is to produce nicer clauses $F'$, which are satisfiable if and only if $F$ is satisfiable.

We shall view preprocessing as a sequence of elementary transformations

$$F = F_0 \to F_1 \to \dots \to F_r = F', \tag{160}$$

where each step $F_j \to F_{j+1}$ "flows downhill" in the sense that it either (i) eliminates a variable without increasing the number of clauses, or (ii) retains all the variables but decreases the number of literals in clauses. Many different downhill transformations are known; and we can try to apply each of the gimmicks in our repertoire, in some order, until none of them lead to any further progress.

Sometimes we'll actually *solve* the given problem, by reaching an $F'$ that is either trivially satisfiable ($\emptyset$) or trivially unsatisfiable (contains $\epsilon$). But we probably won't be so lucky unless $F$ was pretty easy to start with, because we're going to consider only downhill transformations that are quite simple.

Before discussing particular transformations, however, let's think about the endgame: Suppose $F$ has $n$ variables but $F'$ has $n' < n$. After we've fed the clauses $F'$ into a SAT solver and received back a solution, $x'_1 \dots x'_{n'}$, how can we convert it to a full solution $x_1 \dots x_n$ of the original problem $F$? Here's how: For every transformation $F_j \to F_{j+1}$ that eliminates a variable $x_k$, we shall specify an *erp rule* (so called because it reverses the effect of *pre*processing). An erp rule for elimination is simply an assignment '$l \leftarrow E$', where $l$ is $x_k$ or $\bar{x}_k$, and $E$ is a Boolean expression that involves only variables that have not been eliminated. We undo the effect of elimination by assigning to $x_k$ the value that makes $l$ true if and only if $E$ is true.

<!-- [Vol. 4B | Book Page 280 | PDF Page 300] -->
<a id="page-280"></a>

For example, suppose two transformations remove $x$ and $y$ with the erp rules

$$\bar{x} \leftarrow \bar{y} \lor z, \qquad y \leftarrow 1.$$

To reverse these eliminations, right to left, we would set $y$ true, then $x \leftarrow \bar{z}$.

As the preprocessor discovers how to eliminate variables, it can immediately write the corresponding erp rules to a file, so that those rules don't consume memory space. Afterwards, given a reduced solution $x'_1 \dots x'_{n'}$, a postprocessor can read that file *in reverse order* and provide the unreduced solution $x_1 \dots x_n$.

**Transformation 1. Unit conditioning.** If a unit clause '$(l)$' is present, we can replace $F$ by $F|l$ and use the erp rule $l \leftarrow 1$. This elementary simplification will be carried out naturally by most solvers; but it is perhaps even more important in a preprocessor, since it often enables further transformations that the solver would not readily see. Conversely, other transformations in the preprocessor might enable unit conditionings that will continue to ripple down.

One consequence of unit conditioning is that all clauses of $F'$ will have length two or more, unless $F'$ is trivially unsatisfiable.

**Transformation 2. Subsumption.** If every literal in clause $C$ appears also in another clause $C'$, we can remove $C'$. In particular, duplicate clauses will be discarded. No erp rule is needed, because no variable goes away.

**Transformation 3. Self-subsumption.** If every literal in $C$ except $\bar{x}$ appears also in another clause $C'$, where $C'$ contains $x$, we can delete $x$ from $C'$ because $C' \setminus x = C \diamond C'$. In other words, the fact that $C$ *almost* subsumes $C'$ allows us at least to *strengthen* $C'$, without actually removing it. Again there's no erp rule. [Self-subsumption was called "the replacement principle" by J. A. Robinson in *JACM* **12** (1965), 39.]

Exercise 374 discusses data structures and algorithms by which subsumptions and self-subsumptions can be discovered with reasonable efficiency.

**Transformation 4. Downhill resolution.** Suppose $x$ appears only in clauses $C_1, \dots, C_p$ and $\bar{x}$ appears only in $C'_1, \dots, C'_q$. We've observed (see $(112)$) that variable $x$ can be eliminated if we replace those $p + q$ clauses by the $pq$ clauses $\{C_i \diamond C'_j \mid 1 \le i \le p, 1 \le j \le q\}$. The corresponding erp rule (see exercise 367) is

$$\text{either}\enspace \bar{x} \leftarrow \bigwedge_{i=1}^p (C_i \setminus x) \qquad\text{or}\enspace x \leftarrow \bigwedge_{j=1}^q (C'_j \setminus \bar{x}). \tag{161}$$

Every variable can be eliminated in this way, but we might be flooded with too many clauses. We can prevent this by limiting ourselves to "downhill" cases, in which the new clauses don't outnumber the old ones. The condition $pq \le p + q$ is equivalent to $(p - 1)(q - 1) \le 1$, as noted above following $(112)$; the variable is always removed in such cases. But the number of new clauses might be small even when $pq$ is large, because of tautologies or subsumption. Furthermore, N. Eén and A. Biere wrote a fundamental paper on preprocessing [*LNCS* **3569** (2005), 61–75], which introduced important special cases that allow many of the $pq$ potential clauses to be omitted; see exercise 369. Therefore a preprocessor
