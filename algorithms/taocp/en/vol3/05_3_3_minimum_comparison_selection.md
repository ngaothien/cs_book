<!-- [Vol. 3 | Book Page 207 | PDF Page 218] -->

### \*5.3.3. Minimum-Comparison Selection

A similar class of interesting problems arises when we look for best possible procedures to select the $t$th largest of $n$ elements.

The history of this question goes back to Rev. C. L. Dodgson's amusing (though serious) essay on lawn tennis tournaments, which appeared in *St. James's Gazette*, August 1, 1883, pages 5–6. Dodgson — who is of course better known as Lewis Carroll — was concerned about the unjust manner in which prizes were awarded in tennis tournaments. Consider, for example, Fig. 39, which shows a typical "knockout tournament" between 32 players labeled *01*, *02*, ..., *32*. In the finals, player *01* defeats player *05*, so it is clear that player *01* is the champion and deserves the first prize. The inequity arises because player *05* usually gets second prize, although someone else might well be the second best. You can win second prize even if you are worse than half of the players in the competition! In fact, as Dodgson observed, the second-best player wins second prize if and only if the champion and the next-best are originally in opposite halves of the tournament; this occurs with probability $2^{n-1}/(2^n - 1)$, when there are $2^n$ competitors, so the wrong player receives second prize almost half of the time. If the losers of the semifinal round (players *25* and *17* in Fig. 39) compete for third prize, it is highly unlikely that the third-best player receives third prize.

Dodgson therefore set out to design a tournament that determines the true second- and third-best players, assuming a transitive ranking. (In other words, if player $A$ beats player $B$ and $B$ beats $C$, Dodgson assumed that $A$ would beat $C$.) He devised a procedure in which losers are allowed to play further games until they are known to be definitely inferior to three other players. An example of Dodgson's scheme appears in Fig. 40, which is a supplementary tournament to be run in conjunction with Fig. 39. He tried to pair off players whose records in previous rounds were equivalent; he also tried to avoid matches in which both

<!-- [Vol. 3 | Book Page 208 | PDF Page 219] -->

players had been defeated by the same person. In this particular example, *16* loses to *11* and *13* loses to *12* in Round 1; after *13* beats *16* in the second round, we can eliminate *16*, who is now known to be inferior to *11*, *12*, and *13*. In Round 3 Dodgson did not allow *19* to play with *21*, since they have both been defeated by *18* and we could not automatically eliminate the loser of *19* versus *21*.

![Fig. 39. A knockout tournament with 32 players.](../../assets/vol3/fig_05_39_knockout_tournament.png)

**Fig. 39.** A knockout tournament with 32 players.

It would be nice to report that Lewis Carroll's tournament turns out to be optimal, but unfortunately that is not the case. His diary entry for July 23, 1883, says that he composed the essay in about six hours, and he felt "we are now so late in the [tennis] season that it is better it should appear soon than be written well." His procedure makes more comparisons than necessary, and it is not formulated precisely enough to qualify as an algorithm. On the other hand, it has some rather interesting aspects from the standpoint of parallel computation. And it appears to be an excellent plan for a tennis tournament, because he built in some dramatic effects; for example, he specified that the two finalists should sit out round 5, playing an extended match during rounds 6 and 7. But tournament directors presumably thought the proposal was too logical, and so Carroll's system has apparently never been tried. Instead, a method of "seeding" is used to keep the supposedly best players in different parts of the tree.

![Fig. 40. Lewis Carroll's lawn tennis tournament (played in conjunction with Fig. 39).](../../assets/vol3/fig_05_40_carroll_tournament.png)

**Fig. 40.** Lewis Carroll's lawn tennis tournament (played in conjunction with Fig. 39).

<!-- [Vol. 3 | Book Page 209 | PDF Page 220] -->

In a mathematical seminar during 1929–1930, Hugo Steinhaus posed the problem of finding the *minimum* number of tennis matches required to determine the first and second best players in a tournament, when there are $n \ge 2$ players in all. J. Schreier [*Mathesis Polska* **7** (1932), 154–160] gave a procedure that requires at most $n - 2 + \lceil \lg n \rceil$ matches, using essentially the same method as the first two stages in what we have called tree selection sorting (see Section 5.2.3, Fig. 23), avoiding redundant comparisons that involve $-\infty$. Schreier also claimed that $n - 2 + \lceil \lg n \rceil$ is best possible, but his proof was incorrect, as was another attempted proof by J. Słupecki [*Colloquium Mathematicum* **2** (1951), 286–290]. Thirty-two years went by before a correct, although rather complicated, proof was finally published by S. S. Kislitsyn [*Sibirskiĭ Mat. Zhurnal* **5** (1964), 557–564].

Let $V_t(n)$ denote the minimum number of comparisons needed to determine the $t$th largest of $n$ elements, for $1 \le t \le n$, and let $W_t(n)$ be the minimum number required to determine the largest, second largest, ..., and the $t$th largest, collectively. By symmetry, we have

$$V_t(n) = V_{n+1-t}(n), \tag{1}$$

and it is obvious that

$$\begin{aligned}
V_1(n) &= W_1(n), \tag{2} \\
V_t(n) &\le W_t(n), \tag{3} \\
W_n(n) &= W_{n-1}(n) = S(n). \tag{4}
\end{aligned}$$

We have observed in Lemma 5.2.3M that

$$V_1(n) = n - 1. \tag{5}$$

In fact, there is an astonishingly simple proof of this fact, since everyone in a tournament except the champion must lose at least one game! By extending this idea and using an "adversary" as in Section 5.3.2, we can prove the Schreier–Kislitsyn theorem without much difficulty:

**Theorem S.** $V_2(n) = W_2(n) = n - 2 + \lceil \lg n \rceil$, *for* $n \ge 2$.

*Proof.* Assume that $n$ players have participated in a tournament that has determined the second-best player by some given procedure, and let $a_j$ be the number of players who have lost $j$ or more matches. The total number of matches played is then $a_1 + a_2 + a_3 + \dots$. We cannot determine the second-best player without also determining the champion (see exercise 2), so our previous argument shows that $a_1 = n - 1$. To complete the proof, we will show that there is always some sequence of outcomes of the matches that makes $a_2 \ge \lceil \lg n \rceil - 1$.

Suppose that at the end of the tournament the champion has played (and beaten) $p$ players; one of these is the second best, and the others must have lost at least one other time, so $a_2 \ge p - 1$. Therefore we can complete the proof by constructing an adversary who decides the results of the games in such a way that the champion must play at least $\lceil \lg n \rceil$ other people.

Let the adversary declare $A$ to be better than $B$ if $A$ is previously undefeated and $B$ has lost at least once, or if both are undefeated and $B$ has won fewer

<!-- [Vol. 3 | Book Page 210 | PDF Page 221] -->

matches than $A$ at that time. In other circumstances the adversary may make an arbitrary decision consistent with some partial ordering.

Consider the outcome of a complete tournament whose matches have been decided by such an adversary. Let us say that "$A$ supersedes $B$" if and only if $A = B$ or $A$ supersedes the player who first defeated $B$. (Only a player's first defeat is relevant in this relation; a loser's subsequent games are ignored. According to the mechanism of the adversary, any player who *first* defeats another must be previously unbeaten.) It follows that a player who won the first $p$ matches supersedes at most $2^p$ players on the basis of those $p$ contests. (This is clear for $p = 0$, and for $p > 0$ the $p$th match was against someone who was either previously beaten or who supersedes at most $2^{p-1}$ players.) Hence the champion, who supersedes everyone, must have played at least $\lceil \lg n \rceil$ matches. $\blacksquare$

Theorem S completely resolves the problem of finding the second-best player, in the minimax sense. Exercise 6 shows, in fact, that it is possible to give a simple formula for the minimum number of comparisons needed to find the second largest element of a set when an *arbitrary* partial ordering of the elements is known beforehand.

**What if $t > 2$?** In the paper cited above, Kislitsyn went on to consider larger values of $t$, proving that

$$W_t(n) \le n - t + \sum_{n+1-t < j \le n} \lceil \lg j \rceil, \qquad \text{for } n \ge t. \tag{6}$$

For $t = 1$ and $t = 2$ we have seen that equality actually holds in this formula; for $t = 3$ it can be slightly improved (see exercise 21).

We shall prove Kislitsyn's theorem by showing that the first $t$ stages of *tree selection* require at most $n - t + \sum_{n+1-t < j \le n} \lceil \lg j \rceil$ comparisons, ignoring all of the comparisons that involve $-\infty$. It is interesting to note that, by Eq. 5.3.1–$(3)$, the right-hand side of $(6)$ equals $B(n)$ when $t = n$, and also when $t = n - 1$; hence tree selection and binary insertion yield the same upper bound for the sorting problem, although they are quite different methods.

Let $\alpha$ be an extended binary tree with $n$ external nodes, and let $\pi$ be a permutation of $\{1, 2, \dots, n\}$. Place the elements of $\pi$ into the external nodes, from left to right in symmetric order, and fill in the internal nodes according to the rules of a knockout tournament as in tree selection. When the resulting tree is subjected to repeated selection operations, it defines a sequence $c_{n-1} c_{n-2} \dots c_1$, where $c_j$ is the number of comparisons required to bring element $j$ to the root of the tree when element $j + 1$ has been replaced by $-\infty$. For example, if $\alpha$ is the tree

![Eq. (7) extended binary tree](../../assets/vol3/eq_05_3_3_07_tree.png)

$$\tag{7}$$

<!-- [Vol. 3 | Book Page 211 | PDF Page 222] -->

and if $\pi = 5\ 3\ 1\ 4\ 2$, we obtain the successive trees

![Successive knockout trees for \pi = 5 3 1 4 2](../../assets/vol3/fig_05_3_3_p211_trees.png)

If $\pi$ had been $3\ 1\ 5\ 4\ 2$, the sequence $c_4 c_3 c_2 c_1$ would have been $2\ 1\ 1\ 0$ instead. It is not difficult to see that $c_1$ is always zero.

Let $\mu(\alpha, \pi)$ be the multiset $\{c_{n-1}, c_{n-2}, \dots, c_1\}$ determined by $\alpha$ and $\pi$. If

$$\alpha = \text{tree}(\alpha', \alpha'') \quad \Bigl(\text{root }\bigcirc\text{ with subtrees }\alpha'\text{ and }\alpha''\Bigr)$$

and if elements $1$ and $2$ do not both appear in $\alpha'$ or both in $\alpha''$, it is easy to see that

$$\mu(\alpha, \pi) = \bigl(\mu(\alpha', \pi') + 1\bigr) \uplus \bigl(\mu(\alpha'', \pi'') + 1\bigr) \uplus \{0\} \tag{8}$$

for appropriate permutations $\pi'$ and $\pi''$, where $\mu + 1$ denotes the multiset obtained by adding $1$ to each element of $\mu$. (See exercise 7.) On the other hand, if elements $1$ and $2$ both appear in $\alpha'$, we have

$$\mu(\alpha, \pi) = \bigl(\mu(\alpha', \pi') + \epsilon\bigr) \uplus \bigl(\mu(\alpha'', \pi'') + 1\bigr) \uplus \{0\},$$

where $\mu + \epsilon$ denotes a multiset obtained by adding $1$ to some elements of $\mu$ and $0$ to the others. A similar formula holds when $1$ and $2$ both appear in $\alpha''$. Let us say that multiset $\mu_1$ *dominates* $\mu_2$ if both $\mu_1$ and $\mu_2$ contain the same number of elements, and if the $k$th largest element of $\mu_1$ is greater than or equal to the $k$th largest element of $\mu_2$ for all $k$; and let us define $\mu(\alpha)$ to be the dominant $\mu(\alpha, \pi)$, taken over all permutations $\pi$, in the sense that $\mu(\alpha)$ dominates $\mu(\alpha, \pi)$ for all $\pi$ and $\mu(\alpha) = \mu(\alpha, \pi)$ for some $\pi$. The formulas above show that

$$\mu(\square) = \emptyset, \qquad \mu\bigl(\text{tree}(\alpha', \alpha'')\bigr) = \bigl(\mu(\alpha') + 1\bigr) \uplus \bigl(\mu(\alpha'') + 1\bigr) \uplus \{0\}; \tag{9}$$

hence $\mu(\alpha)$ *is the multiset of all distances from the root to the internal nodes of* $\alpha$.

The reader who has followed this train of thought will now see that we are ready to prove Kislitsyn's theorem $(6)$. Indeed, $W_t(n)$ is less than or equal to $n - 1$ plus the $t - 1$ largest elements of $\mu(\alpha)$, where $\alpha$ is any tree being used in tree selection sorting. We may take $\alpha$ to be the complete binary tree with $n$ external nodes (see Section 2.3.4.5), when

$$\begin{aligned}
\mu(\alpha) &= \bigl\{\lfloor \lg 1 \rfloor, \lfloor \lg 2 \rfloor, \dots, \lfloor \lg(n - 1) \rfloor\bigr\} \\
&= \bigl\{\lceil \lg 2 \rceil - 1, \lceil \lg 3 \rceil - 1, \dots, \lceil \lg n \rceil - 1\bigr\}.
\end{aligned} \tag{10}$$

Formula $(6)$ follows when we consider the $t - 1$ largest elements of this multiset.

<!-- [Vol. 3 | Book Page 212 | PDF Page 223] -->

Kislitsyn's theorem gives a good upper bound for $W_t(n)$; he remarked that $V_3(5) = 6 < W_3(5) = 7$, but he was unable to find a better bound for $V_t(n)$ than for $W_t(n)$. A. Hadian and M. Sobel discovered a way to do this using *replacement selection* instead of tree selection; their formula [Univ. of Minnesota, Dept. of Statistics Report 121 (1969)],

$$V_t(n) \le n - t + (t - 1)\lceil \lg(n + 2 - t) \rceil, \qquad n \ge t, \tag{11}$$

is similar to Kislitsyn's upper bound for $W_t(n)$ in $(6)$, except that each term in the sum has been replaced by the smallest term.

Hadian and Sobel's theorem $(11)$ can be proved by using the following construction: First set up a binary tree for a knockout tournament on $n - t + 2$ items. (This takes $n - t + 1$ comparisons.) The largest item is greater than $n - t + 1$ others, so it can't be $t$th largest. Replace it, where it appears at an external node of the tree, by one of the $t - 2$ elements held in reserve, and find the largest element of the resulting $n - t + 2$; this requires at most $\lceil \lg(n + 2 - t) \rceil$ comparisons, because we need to recompute only one path in the tree. Repeat this operation $t - 2$ times in all, for each element held in reserve. Finally, replace the currently largest element by $-\infty$, and determine the largest of the remaining $n + 1 - t$; this requires at most $\lceil \lg(n + 2 - t) \rceil - 1$ comparisons, and it brings the $t$th largest element of the original set to the root of the tree. Summing the comparisons yields $(11)$.

In relation $(11)$ we should of course replace $t$ by $n + 1 - t$ on the right-hand side whenever $n + 1 - t$ gives a better value (as when $n = 6$ and $t = 3$). Curiously, the formula gives a smaller bound for $V_7(13)$ than it does for $V_6(13)$. The upper bound in $(11)$ is exact for $n \le 6$, but as $n$ and $t$ get larger it is possible to obtain much better estimates of $V_t(n)$.

For example, the following elegant method (due to David G. Doren) can be used to show that $V_4(8) \le 12$. Let the elements be $X_1, \dots, X_8$; first compare $X_1:X_2$ and $X_3:X_4$ and the two winners, and do the same to $X_5:X_6$ and $X_7:X_8$ and their winners. Relabel elements so that $X_1 < X_2 < X_4 > X_3$, $X_5 < X_6 < X_8 > X_7$, then compare $X_2:X_6$; by symmetry assume that $X_2 < X_6$, so that we have the configuration

![Doren method poset 1 on p. 212](../../assets/vol3/fig_05_3_3_p212_poset1.png)

(Now $X_1$ and $X_8$ are out of contention and we must find the third largest of $\{X_2, \dots, X_7\}$.) Compare $X_2:X_7$, and discard the smaller; in the worst case we have $X_2 < X_7$ and we must find the third largest of

![Doren method poset 2 on p. 212](../../assets/vol3/fig_05_3_3_p212_poset2.png)

This can be done in $V_3(5) - 2 = 4$ more steps, since the procedure of $(11)$ that achieves $V_3(5) = 6$ begins by comparing two disjoint pairs of elements.

<!-- [Vol. 3 | Book Page 213 | PDF Page 224] -->

**Table 1**
VALUES OF $V_t(n)$ FOR SMALL $n$

$$\begin{array}{ccccccccccc}
n & V_1(n) & V_2(n) & V_3(n) & V_4(n) & V_5(n) & V_6(n) & V_7(n) & V_8(n) & V_9(n) & V_{10}(n) \\
\hline
1 & 0 \\
2 & 1 & 1 \\
3 & 2 & 3 & 2 \\
4 & 3 & 4 & 4 & 3 \\
5 & 4 & 6 & 6 & 6 & 4 \\
6 & 5 & 7 & 8 & 8 & 7 & 5 \\
7 & 6 & 8 & 10 & 10^* & 10 & 8 & 6 \\
8 & 7 & 9 & 11 & 12 & 12 & 11 & 9 & 7 \\
9 & 8 & 11 & 12 & 14 & 14^* & 14 & 12 & 11 & 8 \\
10 & 9 & 12 & 14^* & 15 & 16^{**} & 16^{**} & 15 & 14^* & 12 & 9 \\
\hline
\end{array}$$

- $^*$ Exercises 10–12 give constructions that improve on Eq. $(11)$ in these cases.
- $^{**}$ See K. Noshita, *Trans. of the IECE of Japan* **E59**, 12 (December 1976), 17–18.

Other tricks of this kind can be used to produce the results shown in Table 1; no general method is evident as yet. The values listed for $V_4(9) = V_6(9)$ and $V_5(10) = V_6(10)$ were proved optimum in 1996 by W. Gasarch, W. Kelly, and W. Pugh [*SIGACT News* **27**, 2 (June 1996), 88–96], using a computer search.

A fairly good lower bound for the selection problem when $t$ is small was obtained by David G. Kirkpatrick [*JACM* **28** (1981), 150–165]: If $2 \le t \le (n + 1)/2$, we have

$$V_t(n) \ge n + t - 3 + \sum_{j=0}^{t-2} \left\lceil \lg \frac{n - t + 2}{t + j} \right\rceil. \tag{12}$$

In his Ph.D. thesis [U. of Toronto, 1974], Kirkpatrick also proved that

$$V_3(n) \le n + 1 + \left\lceil \lg \frac{n - 1}{4} \right\rceil + \left\lceil \lg \frac{n - 1}{5} \right\rceil; \tag{13}$$

this upper bound matches the lower bound $(12)$ for $\lg \frac{5}{3} \approx 74\%$ of all integers $n$, and it exceeds $(12)$ by at most $1$. Kirkpatrick's analysis made it natural to conjecture that equality holds in $(13)$ for all $n > 4$, but Jutta Eusterbrock found the surprising counterexample $V_3(22) = 28$ [*Discrete Applied Math.* **41** (1993), 131–137]. Improved lower bounds for larger values of $t$ were found by S. W. Bent and J. W. John (see exercise 26):

$$V_t(n) \ge n + m - 2\lceil \sqrt{m} \rceil, \qquad m = 2 + \left\lceil \lg \biggl( \binom{n}{t} \Big/ (n + 1 - t) \biggr) \right\rceil. \tag{14}$$

This formula proves in particular that

$$V_{\alpha n}(n) \ge \left( 1 + \alpha \lg \frac{1}{\alpha} + (1 - \alpha) \lg \frac{1}{1 - \alpha} \right) n + O(\sqrt{n}). \tag{15}$$

<!-- [Vol. 3 | Book Page 214 | PDF Page 225] -->

**A linear method.** When $n$ is odd and $t = \lceil n/2 \rceil$, the $t$th largest (and $t$th smallest) element is called the median. According to $(11)$, we can find the median of $n$ elements in $\approx \frac{1}{2} n \lg n$ comparisons; but this is only about twice as fast as sorting, even though we are asking for much less information. For several years, concerted efforts were made by a number of people to find an improvement over $(11)$ when $t$ and $n$ are large. Finally in 1971, Manuel Blum discovered a method that needed only $O(n \log \log n)$ steps. Blum's approach to the problem suggested a new class of techniques, which led to the following construction due to R. Rivest and R. Tarjan [*J. Comp. and Sys. Sci.* **7** (1973), 448–461]:

**Theorem L.** $V_t(n) \le 15n - 163$ *for* $1 \le t \le n$, *when* $n > 32$.

*Proof.* The theorem is trivial when $n$ is small, since $V_t(n) \le S(n) \le 10n \le 15n - 163$ for $32 < n \le 2^{10}$. By adding at most 13 dummy $-\infty$ elements, we may assume that $n = 7(2q + 1)$ for some integer $q \ge 73$. The following method may now be used to select the $t$th largest:

- **Step 1.** Divide the elements into $2q + 1$ groups of seven elements each, and sort each of the groups. This takes at most $13(2q + 1)$ comparisons.
- **Step 2.** Find the median of the $2q + 1$ median elements obtained in Step 1, and call it $x$. By induction on $q$, this takes at most $V_{q+1}(2q + 1) \le 30q - 148$ comparisons.
- **Step 3.** The $n - 1$ elements other than $x$ have now been partitioned into three sets (see Fig. 41):
  - $4q + 3$ elements known to be greater than $x$ (Region B);
  - $4q + 3$ elements known to be less than $x$ (Region C);
  - $6q$ elements whose relation to $x$ is unknown (Regions A and D).

By making $4q$ additional comparisons, we can tell exactly which of the elements in regions A and D are less than $x$. (We first test $x$ against the middle element of each triple.)

- **Step 4.** We have now found $r$ elements greater than $x$ and $n - 1 - r$ elements less than $x$, for some $r$. If $t = r + 1$, $x$ is the answer; if $t < r + 1$, we need to find the $t$th largest of the $r$ large elements; and if $t > r + 1$, we need to find the $(t - 1 - r)$th largest of the $n - 1 - r$ small elements. The point is that $r$ and $n - 1 - r$ are both less than or equal to $10q + 3$ (the size of regions A and D, plus either B or C). By induction on $q$ this step therefore requires at most $15(10q + 3) - 163$ comparisons.

The total number of comparisons comes to at most

$$13(2q + 1) + 30q - 148 + 4q + 15(10q + 3) - 163 = 15(14q - 6) - 163.$$

Since we started with at least $14q - 6$ elements, the proof is complete. $\blacksquare$

Theorem L shows that selection can always be done in linear time, namely that $V_t(n) = O(n)$. Of course, the method used in this proof is rather crude, since it throws away good information in Step 4. Deeper study of the problem

<!-- [Vol. 3 | Book Page 215 | PDF Page 226] -->

![Fig. 41. The selection algorithm of Rivest and Tarjan (q = 4).](../../assets/vol3/fig_05_41_rivest_tarjan.png)

**Fig. 41.** The selection algorithm of Rivest and Tarjan ($q = 4$).

has led to much sharper bounds; for example, A. Schönhage, M. Paterson, and N. Pippenger [*J. Comp. Sys. Sci.* **13** (1976), 184–199] proved that the maximum number of comparisons required to find the median is at most $3n + O(n \log n)^{3/4}$. See exercise 23 for a lower bound and for references to more recent results.

**The average number.** Instead of minimizing the *maximum* number of comparisons, we can ask instead for an algorithm that minimizes the *average* number of comparisons, assuming random order. As usual, the minimean problem is considerably harder than the minimax problem; indeed, the minimean problem is still unsolved even in the case $t = 2$. Claude Picard mentioned the problem in his book *Théorie des Questionnaires* (1965), and an extensive exploration was undertaken by Milton Sobel [Univ. of Minnesota, Dept. of Statistics Reports 113 and 114 (November 1968); *Revue Française d'Automatique, Informatique et Recherche Opérationnelle* **6**, R-3 (December 1972), 23–68].

Sobel constructed the procedure of Fig. 42, which finds the second largest of six elements using only $6\frac{1}{2}$ comparisons on the average. In the worst case, $8$ comparisons are required, and this is worse than $V_2(6) = 7$; in fact, an exhaustive computer search by D. Hoey has shown that the best procedure for this problem, if restricted to at most $7$ comparisons, uses $6\frac{26}{45}$ comparisons on the average. Thus no procedure that finds the second largest of six elements can be optimum in both the minimax and the minimean senses simultaneously.

Let $\bar{V}_t(n)$ denote the minimum average number of comparisons needed to find the $t$th largest of $n$ elements. Table 2 shows the exact values for small $n$, as computed by D. Hoey.

R. W. Floyd discovered in 1970 that the median of $n$ elements can be found with only $\frac{3}{2} n + O(n^{2/3} \log n)$ comparisons, on the average. He and R. L. Rivest refined this method a few years later and constructed an elegant algorithm to prove that

$$\bar{V}_t(n) \le n + \min(t, n - t) + O\bigl(\sqrt{n \log n}\bigr). \tag{16}$$

(See exercises 13 and 24.)

<!-- [Vol. 3 | Book Page 216 | PDF Page 227] -->

![Fig. 42. A procedure that selects the second largest of {X_1, X_2, X_3, X_4, X_5, X_6}, using 6 1/2 comparisons on the average.](../../assets/vol3/fig_05_42_sobel_v2_6.png)

**Fig. 42.** A procedure that selects the second largest of $\{X_1, X_2, X_3, X_4, X_5, X_6\}$, using $6\frac{1}{2}$ comparisons on the average. Each "symmetrical" branch is identical to its sibling, with names permuted in some appropriate manner. External nodes contain "$j\ k$" when $X_j$ is known to be the second largest and $X_k$ the largest; the number of permutations leading to such a node appears immediately below it.

Using another approach, based on a generalization of one of Sobel's constructions for $t = 2$, David W. Matula [Washington Univ. Tech. Report AMCS-73-9 (1973)] showed that

$$\bar{V}_t(n) \le n + t \lceil \lg t \rceil (11 + \ln \ln n). \tag{17}$$

Thus, for fixed $t$ the average amount of work can be reduced to $n + O(\log \log n)$ comparisons. An elegant lower bound on $\bar{V}_t(n)$ appears in exercise 25.

The sorting and selection problems are special cases of the much more general problem of finding a permutation of $n$ given elements that is consistent with a given partial ordering. A. C. Yao [*SICOMP* **18** (1989), 679–689] has shown that, if the partial ordering is defined by an acyclic digraph $G$ on $n$ vertices with $k$ connected components, the minimum number of comparisons necessary to solve such problems is always $\Theta\bigl(\lg(n! / T(G)) + n - k\bigr)$, in both the worst case and on the average, where $T(G)$ is the total number of permutations consistent with the partial ordering (the number of topological sortings of $G$).

### EXERCISES

**1.** $[15]$ In Lewis Carroll's tournament (Figs. 39 and 40), why was player *13* eliminated in spite of winning in Round 3?

<!-- [Vol. 3 | Book Page 217 | PDF Page 228] -->

**Table 2**
MINIMUM AVERAGE COMPARISONS FOR SELECTION

$$\begin{array}{cccccccc}
n & \bar{V}_1(n) & \bar{V}_2(n) & \bar{V}_3(n) & \bar{V}_4(n) & \bar{V}_5(n) & \bar{V}_6(n) & \bar{V}_7(n) \\
\hline
1 & 0 \\
2 & 1 & 1 \\
3 & 2 & 2\frac{2}{3} & 2 \\
4 & 3 & 4 & 4 & 3 \\
5 & 4 & 5\frac{4}{15} & 5\frac{13}{15} & 5\frac{4}{15} & 4 \\
6 & 5 & 6\frac{1}{2} & 7\frac{7}{18} & 7\frac{7}{18} & 6\frac{1}{2} & 5 \\
7 & 6 & 7\frac{149}{210} & 8\frac{509}{630} & 9\frac{32}{105} & 8\frac{509}{630} & 7\frac{149}{210} & 6 \\
\hline
\end{array}$$

**► 2.** $[M25]$ Prove that after we have found the $t$th largest of $n$ elements by a sequence of comparisons, we also know which $t - 1$ elements are greater than it, and which $n - t$ elements are less than it.

**3.** $[20]$ Prove that $V_t(n) > V_t(n - 1)$ and $W_t(n) > W_t(n - 1)$, for $1 \le t < n$.

**► 4.** $[M25]$ (F. Fussenegger and H. N. Gabow.) Prove that $W_t(n) \ge n - t + \lceil \lg n^{\underline{t-1}} \rceil$.

**5.** $[10]$ Prove that $W_3(n) \le V_3(n) + 1$.

**► 6.** $[M26]$ (R. W. Floyd.) Given $n$ distinct elements $\{X_1, \dots, X_n\}$ and a set of relations $X_i < X_j$ for certain pairs $(i, j)$, we wish to find the second largest element. If we know that $X_i < X_j$ and $X_i < X_k$ for $j \ne k$, $X_i$ cannot possibly be the second largest, so it can be eliminated. The resulting relations now have a form such as

![Exercise 6 poset diagram](../../assets/vol3/fig_05_3_3_ex6_poset.png)

namely, $m$ groups of elements that can be represented by a multiset $\{l_1, l_2, \dots, l_m\}$; the $j$th group contains $l_j + 1$ elements, one of which is known to be greater than the others. For example, the configuration above can be described by the multiset $\{0, 1, 2, 2, 3, 5\}$; when no relations are known we have a multiset of $n$ zeros.

Let $f(l_1, l_2, \dots, l_m)$ be the minimum number of comparisons needed to find the second largest element of such a partially ordered set. Prove that

$$f(l_1, l_2, \dots, l_m) = m - 2 + \bigl\lceil \lg\bigl(2^{l_1} + 2^{l_2} + \dots + 2^{l_m}\bigr) \bigr\rceil.$$

[*Hint:* Show that the best strategy is always to compare the largest elements of the two smallest groups, until reducing $m$ to unity; use induction on $l_1 + l_2 + \dots + l_m + 2m$.]

**7.** $[M20]$ Prove $(8)$.

**8.** $[M21]$ Kislitsyn's formula $(6)$ is based on tree selection sorting using the complete binary tree with $n$ external nodes. Would a tree selection method based on some *other* tree give a better bound, for any $t$ and $n$?

**► 9.** $[20]$ Draw a comparison tree that finds the median of five elements in at most six steps, using the replacement-selection method of Hadian and Sobel [see $(11)$].

**10.** $[35]$ Show that the median of seven elements can be found in at most 10 steps.

<!-- [Vol. 3 | Book Page 218 | PDF Page 229] -->

**11.** $[38]$ (K. Noshita.) Show that the median of nine elements can be found in at most 14 steps, of which the first seven are identical to Doren's method.

**12.** $[21]$ (Hadian and Sobel.) Prove that $V_3(n) \le V_3(n - 1) + 2$. [*Hint:* Start by discarding the smallest of $\{X_1, X_2, X_3, X_4\}$.]

**► 13.** $[HM28]$ (R. W. Floyd.) Show that if we start by finding the median element of $\{X_1, \dots, X_{n^{2/3}}\}$, using a recursively defined method, we can go on to find the median of $\{X_1, \dots, X_n\}$ with an average of $\frac{3}{2} n + O(n^{2/3} \log n)$ comparisons.

**► 14.** $[20]$ (M. Sobel.) Let $U_t(n)$ be the minimum number of comparisons needed to find the $t$ largest of $n$ elements, without necessarily knowing their relative order. Show that $U_2(5) \le 5$.

**15.** $[22]$ (I. Pohl.) Suppose that we are interested in minimizing space instead of time. What is the minimum number of data words needed in memory in order to compute the $t$th largest of $n$ elements, if each element fills one word and if the elements are input one at a time into a single register?

**► 16.** $[25]$ (I. Pohl.) Show that we can find both the maximum and the minimum of a set of $n$ elements, using at most $\lceil \frac{3}{2} n \rceil - 2$ comparisons; and the latter number cannot be lowered. [*Hint:* Any stage in such an algorithm can be represented as a quadruple $(a, b, c, d)$, where $a$ elements have never been compared, $b$ have won but never lost, $c$ have lost but never won, $d$ have both won and lost. Construct an adversary.]

**17.** $[20]$ (R. W. Floyd.) Show that it is possible to select, in order, both the $k$ largest and the $l$ smallest elements of a set of $n$ elements, using at most $\lceil \frac{3}{2} n \rceil - k - l + \sum_{n+1-k < j \le n} \lceil \lg j \rceil + \sum_{n+1-l < j \le n} \lceil \lg j \rceil$ comparisons.

**18.** $[M20]$ If groups of size 5, not 7, had been used in the proof of Theorem L, what theorem would have been obtained?

**19.** $[M42]$ Extend Table 2 to $n = 8$.

**20.** $[M47]$ What is the asymptotic value of $\bar{V}_2(n) - n$, as $n \to \infty$?

**21.** $[32]$ (P. V. Ramanan and L. Hyafil.) Prove that $W_t(2^k + 2^{k+1-t}) \le 2^k + 2^{k+1-t} + (t - 1)(k - 1)$, when $k \ge t \ge 2$; also show that equality holds for infinitely many $k$ and $t$, because of exercise 4. [*Hint:* Maintain two knockout trees and merge their results cleverly.]

**22.** $[24]$ (David G. Kirkpatrick.) Show that when $4 \cdot 2^k < n - 1 \le 5 \cdot 2^k$, the upper bound $(11)$ for $V_3(n)$ can be reduced by $1$ as follows: (i) Form four knockout trees of size $2^k$. (ii) Find the minimum of the four maxima, and discard all $2^k$ elements of its tree. (iii) Using the known information, build a single knockout tree of size $n - 1 - 2^k$. (iv) Continue as in the proof of $(11)$.

**23.** $[M49]$ What is the asymptotic value of $V_{\lceil n/2 \rceil}(n)$, as $n \to \infty$?

**24.** $[HM40]$ Prove that $\bar{V}_t(n) \le n + t + O\bigl(\sqrt{n \log n}\bigr)$ for $t \le \lceil n/2 \rceil$. *Hint:* Show that with this many comparisons we can in fact find both the $\lfloor t - \sqrt{t \ln n} \rfloor$th and $\lceil t + \sqrt{t \ln n} \rceil$th elements, after which the $t$th is easily located.

**► 25.** $[M35]$ (W. Cunto and J. I. Munro.) Prove that $\bar{V}_t(n) \ge n + t - 2$ when $t \le \lceil n/2 \rceil$.

**26.** $[M32]$ (A. Schönhage, 1974.) (a) In the notation of exercise 14, prove that $U_t(n) \ge \min\bigl(2 + U_t(n - 1),\, 2 + U_{t-1}(n - 1)\bigr)$ for $n \ge 3$. [*Hint:* Construct an adversary by reducing from $n$ to $n - 1$ as soon as the current partial ordering is not composed entirely of components having the form $\bullet$ or $\bullet\mkern-6mu\relbar\mkern-6mu\bullet$.] (b) Similarly, prove that

$$U_t(n) \ge \min\bigl(2 + U_t(n - 1),\, 3 + U_{t-1}(n - 1),\, 3 + U_t(n - 2)\bigr)$$

<!-- [Vol. 3 | Book Page 219 | PDF Page 230] -->

for $n \ge 5$, by constructing an adversary that deals with components $\bullet$, $\bullet\mkern-6mu\relbar\mkern-6mu\bullet$, $> \mkern-8mu \bullet$, $\bullet\mkern-6mu\relbar\mkern-6mu\bullet > \mkern-8mu \bullet$. (c) Therefore we have $U_t(n) \ge n + t + \min\bigl(\lfloor (n - t)/2 \rfloor, t\bigr) - 3$ for $1 \le t \le n/2$. [The inequalities in (a) and (b) apply also when $V$ or $W$ replaces $U$, thereby establishing the optimality of several entries in Table 1.]

**► 27.** $[M34]$ A *randomized adversary* is an adversary algorithm that is allowed to flip coins as it makes decisions.

- **a)** Let $A$ be a randomized adversary and let $\Pr(l)$ be the probability that $A$ reaches leaf $l$ of a given comparison tree. Show that if $\Pr(l) \le p$ for all $l$, the height of the comparison tree is $\ge \lg(1/p)$.
- **b)** Consider the following adversary for the problem of selecting the $t$th largest of $n$ elements, given integer parameters $q$ and $r$ to be selected later:
  - **A1.** Choose a random set $T$ of $t$ elements; all $\binom{n}{t}$ possibilities are equally likely. (We will ensure that the $t - 1$ largest elements belong to $T$.) Let $S = \{1, \dots, n\} \setminus T$ be the other elements, and set $S_0 \leftarrow S$, $T_0 \leftarrow T$; $S_0$ and $T_0$ will represent elements that might become the $t$th largest.
  - **A2.** While $|T_0| > r$, decide all comparisons $x:y$ as follows: If $x \in S$ and $y \in T$, say that $x < y$. If $x \in S$ and $y \in S$, flip a coin to decide, and remove the smaller element from $S_0$ if it was in $S_0$. If $x \in T$ and $y \in T$, flip a coin to decide, and remove the larger element from $T_0$ if it was in $T_0$.
  - **A3.** As soon as $|T_0| = r$, partition the elements into three classes $P, Q, R$ as follows: If $|S_0| < q$, let $P = S$, $Q = T_0$, $R = T \setminus T_0$. Otherwise, for each $y \in T_0$, let $C(y)$ be the elements of $S$ already compared with $y$, and choose $y_0$ so that $|C(y_0)|$ is minimum. Let $P = (S \setminus S_0) \cup C(y_0)$, $Q = (S_0 \setminus C(y_0)) \cup \{y_0\}$, $R = T \setminus \{y_0\}$. Decide all future comparisons $x:y$ by saying that elements of $P$ are less than elements of $Q$, and elements of $Q$ are less than elements of $R$; flip a coin when $x$ and $y$ are in the same class.

  Prove that if $1 \le r \le t$ and if $|C(y_0)| \le q - r$ at the beginning of step A3, each leaf is reached with probability $\le (n + 1 - t) / \bigl(2^{n-q} \binom{n}{t}\bigr)$. *Hint:* Show that at least $n - q$ coin flips are made.
- **c)** Continuing (b), show that we have

$$V_t(n) \ge \min\Bigl(n - 1 + (r - 1)(q + 1 - r),\, n - q + \lg\bigl(\tbinom{n}{t} / (n + 1 - t)\bigr)\Bigr),$$

  for all integers $q$ and $r$.
- **d)** Establish $(14)$ by choosing $q$ and $r$.
