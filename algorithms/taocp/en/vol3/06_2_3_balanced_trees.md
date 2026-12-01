<!-- [Vol. 3 | Book Page 458 | PDF Page 469] -->
<a id="page-458"></a>

# 6.2.3. Balanced Trees

The tree insertion algorithm we have just learned will produce good search trees, when the input data is random, but there is still the annoying possibility that a degenerate tree will occur. Perhaps we could devise an algorithm that keeps the tree optimum at all times; but unfortunately that seems to be very difficult. Another idea is to keep track of the total path length, and to completely reorganize the tree whenever its path length exceeds $5N\lg N$, say. But such an approach might require about $\sqrt{N/2}$ reorganizations as the tree is being built.

<!-- [Vol. 3 | Book Page 459 | PDF Page 470] -->
<a id="page-459"></a>

A very pretty solution to the problem of maintaining a good search tree was discovered in 1962 by two Russian mathematicians, G. M. Adelson-Velsky and E. M. Landis [*Doklady Akademii͡a Nauk SSSR* **146** (1962), 263–266; English translation in *Soviet Math.* **3**, 1259–1263]. Their method requires only two extra bits per node, and it never uses more than $O(\log N)$ operations to search the tree or to insert an item. In fact, we shall see that their approach also leads to a general technique that is good for representing arbitrary *linear lists* of length $N$, so that each of the following operations can be done in only $O(\log N)$ units of time:
- i) Find an item having a given key.
- ii) Find the $k$th item, given $k$.
- iii) Insert an item at a specified place.
- iv) Delete a specified item.

If we use sequential allocation for linear lists, operations (i) and (ii) are efficient but operations (iii) and (iv) take order $N$ steps; on the other hand, if we use linked allocation, operations (iii) and (iv) are efficient but operations (i) and (ii) take order $N$ steps. A tree representation of linear lists can do *all four* operations in $O(\log N)$ steps. And it is also possible to do other standard operations with comparable efficiency, so that, for example, we can concatenate a list of $M$ elements with a list of $N$ elements in $O(\log(M + N))$ steps.

The method for achieving all this involves what we shall call *balanced trees*. (Many authors also call them *AVL trees*, where the AV stands for Adelson-Velsky and the L stands for Landis.) The preceding paragraph is an advertisement for balanced trees, which makes them sound like a universal panacea that makes all other forms of data representation obsolete; but of course we ought to have a balanced attitude about balanced trees! In applications that do not involve all four of the operations above, we may be able to get by with substantially less overhead and simpler programming. Furthermore, there is no advantage to balanced trees unless $N$ is reasonably large; thus if we have an efficient method that takes $64\lg N$ units of time and an inefficient method that takes $2N$ units of time, we should use the inefficient method unless $N$ is greater than 256. On the other hand, $N$ shouldn’t be too large, either; balanced trees are appropriate chiefly for *internal* storage of data, and we shall study better methods for external direct-access files in Section 6.2.4. Since internal memories seem to be getting larger and larger as time goes by, balanced trees are becoming more and more important.

The *height* of a tree is defined to be its maximum level, the length of the longest path from the root to an external node. A binary tree is called *balanced* if the height of the left subtree of every node never differs by more than $\pm 1$ from the height of its right subtree. Figure 20 shows a balanced tree with 17 internal nodes and height 5; the *balance factor* within each node is shown as $+$, $\bullet$, or $-$ according as the right subtree height minus the left subtree height is $+1$, $0$, or $-1$. The Fibonacci tree in Fig. 8 (Section 6.2.1) is another balanced binary tree of height 5, having only 12 internal nodes; most of the balance factors in that tree

<!-- [Vol. 3 | Book Page 460 | PDF Page 471] -->
<a id="page-460"></a>

![Fig. 20. A balanced binary tree.](../../assets/vol3/fig_06_20_balanced_binary_tree.png)

are $-1$. The zodiac tree in Fig. 10 (Section 6.2.2) is *not* balanced, because the height restriction on subtrees fails at both the `AQUARIUS` and `GEMINI` nodes.

This definition of balance represents a compromise between *optimum* binary trees (with all external nodes required to be on two adjacent levels) and *arbitrary* binary trees (unrestricted). It is therefore natural to ask how far from optimum a balanced tree can be. The answer is that its search paths will never be more than 45 percent longer than the optimum:

**Theorem A** (Adelson-Velsky and Landis). *The height of a balanced tree with $N$ internal nodes always lies between $\lg(N + 1)$ and $1.4404\lg(N + 2) - 0.3277$.*

*Proof.* A binary tree of height $h$ obviously cannot have more than $2^h$ external nodes; so $N + 1 \le 2^h$, that is, $h \ge \lceil \lg(N + 1) \rceil$ in any binary tree.

In order to find the maximum value of $h$, let us turn the problem around and ask for the minimum number of nodes possible in a balanced tree of height $h$. Let $T_h$ be such a tree with fewest possible nodes; then one of the subtrees of the root, say the left subtree, has height $h - 1$, and the other subtree has height $h - 1$ or $h - 2$. Since we want $T_h$ to have the minimum number of nodes, we may assume that the left subtree of the root is $T_{h-1}$, and that the right subtree is $T_{h-2}$. This argument shows that the *Fibonacci tree* of order $h + 1$ has the fewest possible nodes among all possible balanced trees of height $h$. (See the definition of Fibonacci trees in Section 6.2.1.) Thus
$$N \ge F_{h+2} - 1 > \phi^{h+2}/\sqrt{5} - 2,$$
and the stated result follows as in the corollary to Theorem 4.5.3F. $\blacksquare$

The proof of this theorem shows that a search in a balanced tree will require more than 25 comparisons only if the tree contains at least $F_{28} - 1 = 317{,}810$ nodes.

Consider now what happens when a new node is inserted into a balanced tree using tree insertion (Algorithm 6.2.2T). In Fig. 20, the tree will still be balanced if the new node takes the place of $\boxed{4}$, $\boxed{5}$, $\boxed{6}$, $\boxed{7}$, $\boxed{10}$, or $\boxed{13}$, but

<!-- [Vol. 3 | Book Page 461 | PDF Page 472] -->
<a id="page-461"></a>

some adjustment will be needed if the new node falls elsewhere. The problem arises when we have a node with a balance factor of $+1$ whose right subtree got higher after the insertion; or, dually, if the balance factor is $-1$ and the left subtree got higher. It is not difficult to see that trouble arises only in two cases:

![Cases 1 and 2 before rebalancing (1)](../../assets/vol3/fig_06_2_3_eq01_cases_before.png)

(Two other essentially identical cases occur if we reflect these diagrams, interchanging left and right.) In these diagrams the large rectangles $\alpha$, $\beta$, $\gamma$, $\delta$ represent subtrees having the respective heights shown. Case 1 occurs when a new element has just increased the height of node $B$’s right subtree from $h$ to $h + 1$, and Case 2 occurs when the new element has increased the height of $B$’s left subtree. In the second case, we have either $h = 0$ (so that $X$ itself was the new node), or else node $X$ has two subtrees of respective heights $(h - 1, h)$ or $(h, h - 1)$.

Simple transformations will restore balance in both of these cases, while preserving the symmetric order of the tree nodes:

![Cases 1 and 2 after rebalancing (2)](../../assets/vol3/fig_06_2_3_eq02_cases_after.png)

In Case 1 we simply “rotate” the tree to the left, attaching $\beta$ to $A$ instead of $B$. This transformation is like applying the associative law to an algebraic formula, replacing $\alpha(\beta\gamma)$ by $(\alpha\beta)\gamma$. In Case 2 we use a double rotation, first rotating $(X, B)$ right, then $(A, X)$ left. In both cases only a few links of the tree need to be changed. Furthermore, the new trees have height $h + 2$, which is exactly the height that was present before the insertion; hence the rest of the tree (if any) that was originally above node $A$ always remains balanced.

For example, if we insert a new node into position $\boxed{17}$ of Fig. 20 we obtain the balanced tree shown in Fig. 21, after a single rotation (Case 1). Notice that several of the balance factors have changed.

The details of this insertion procedure can be worked out in several ways. At first glance an auxiliary stack seems to be necessary, in order to keep track of which nodes will be affected, but the following algorithm gains some speed by

<!-- [Vol. 3 | Book Page 462 | PDF Page 473] -->
<a id="page-462"></a>

![Fig. 21. The tree of Fig. 20, rebalanced after a new key R has been inserted.](../../assets/vol3/fig_06_21_balanced_tree_rebalanced.png)

exploiting the fact that the balance factor of node $B$ in (1) was zero before the insertion.

**Algorithm A** (*Balanced tree search and insertion*). Given a table of records that form a balanced binary tree as described above, this algorithm searches for a given argument $K$. If $K$ is not in the table, a new node containing $K$ is inserted into the tree in the appropriate place and the tree is rebalanced if necessary.

The nodes of the tree are assumed to contain `KEY`, `LLINK`, and `RLINK` fields as in Algorithm 6.2.2T. We also have a new field
$$\text{B(P)} = \text{balance factor of }\text{NODE(P)},$$
the height of the right subtree minus the height of the left subtree; this field always contains either $+1$, $0$, or $-1$. A special header node also appears at the top of the tree, in location `HEAD`; the value of `RLINK(HEAD)` is a pointer to the root of the tree, and `LLINK(HEAD)` is used to keep track of the overall height of the tree. (Knowledge of the height is not really necessary for this algorithm, but it is useful in the concatenation procedure discussed below.) We assume that the tree is *nonempty*, namely that $\text{RLINK(HEAD)} \ne \Lambda$.

For convenience in description, the algorithm uses the notation `LINK(a,P)` as a synonym for `LLINK(P)` if $a = -1$, and for `RLINK(P)` if $a = +1$.

- **A1.** [Initialize.] Set $\text{T} \leftarrow \text{HEAD}$, $\text{S} \leftarrow \text{P} \leftarrow \text{RLINK(HEAD)}$. (The pointer variable `P` will move down the tree; `S` will point to the place where rebalancing may be necessary, and `T` always points to the parent of `S`.)
- **A2.** [Compare.] If $K < \text{KEY(P)}$, go to A3; if $K > \text{KEY(P)}$, go to A4; and if $K = \text{KEY(P)}$, the search terminates successfully.
- **A3.** [Move left.] Set $\text{Q} \leftarrow \text{LLINK(P)}$. If $\text{Q} = \Lambda$, set $\text{Q} \Leftarrow \text{AVAIL}$ and $\text{LLINK(P)} \leftarrow \text{Q}$ and go to step A5. Otherwise if $\text{B(Q)} \ne 0$, set $\text{T} \leftarrow \text{P}$ and $\text{S} \leftarrow \text{Q}$. Finally set $\text{P} \leftarrow \text{Q}$ and return to step A2.
- **A4.** [Move right.] Set $\text{Q} \leftarrow \text{RLINK(P)}$. If $\text{Q} = \Lambda$, set $\text{Q} \Leftarrow \text{AVAIL}$ and $\text{RLINK(P)} \leftarrow \text{Q}$ and go to step A5. Otherwise if $\text{B(Q)} \ne 0$, set $\text{T} \leftarrow \text{P}$ and $\text{S} \leftarrow \text{Q}$. Finally set

<!-- [Vol. 3 | Book Page 463 | PDF Page 474] -->
<a id="page-463"></a>

![Fig. 22. Balanced tree search and insertion.](../../assets/vol3/fig_06_22_balanced_tree_flowchart.png)

$\text{P} \leftarrow \text{Q}$ and return to step A2. (The last part of this step may be combined with the last part of step A3.)
- **A5.** [Insert.] (We have just linked a new node, `NODE(Q)`, into the tree, and its fields need to be initialized.) Set $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$, and $\text{B(Q)} \leftarrow 0$.
- **A6.** [Adjust balance factors.] (Now the balance factors on nodes between `S` and `Q` need to be changed from zero to $\pm 1$.) If $K < \text{KEY(S)}$ set $a \leftarrow -1$, otherwise set $a \leftarrow +1$. Then set $\text{R} \leftarrow \text{P} \leftarrow \text{LINK}(a, \text{S})$, and repeatedly do the following operations zero or more times until $\text{P} = \text{Q}$: If $K < \text{KEY(P)}$ set $\text{B(P)} \leftarrow -1$ and $\text{P} \leftarrow \text{LLINK(P)}$; if $K > \text{KEY(P)}$, set $\text{B(P)} \leftarrow +1$ and $\text{P} \leftarrow \text{RLINK(P)}$. (If $K = \text{KEY(P)}$, then $\text{P} = \text{Q}$ and we proceed to the next step.)
- **A7.** [Balancing act.] Several cases now arise:
  - i) If $\text{B(S)} = 0$ (the tree has grown higher), set $\text{B(S)} \leftarrow a$, $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} + 1$, and terminate the algorithm.
  - ii) If $\text{B(S)} = -a$ (the tree has gotten more balanced), set $\text{B(S)} \leftarrow 0$ and terminate the algorithm.
  - iii) If $\text{B(S)} = a$ (the tree has gotten out of balance), go to step A8 if $\text{B(R)} = a$, to A9 if $\text{B(R)} = -a$.
  (Case (iii) corresponds to the situations depicted in (1) when $a = +1$; `S` and `R` point, respectively, to nodes $A$ and $B$, and `LINK(-a,S)` points to $\alpha$, etc.)


<!-- [Vol. 3 | Book Page 464 | PDF Page 475] -->
<a id="page-464"></a>

- **A8.** [Single rotation.] Set $\text{P} \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{S}$, $\text{B(S)} \leftarrow \text{B(R)} \leftarrow 0$. Go to A10.
- **A9.** [Double rotation.] Set $\text{P} \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{LINK}(a, \text{P})$, $\text{LINK}(a, \text{P}) \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{P})$, $\text{LINK}(-a, \text{P}) \leftarrow \text{S}$. Now set
$$(\text{B(S)}, \text{B(R)}) \leftarrow \begin{cases}
(-a, 0), & \text{if } \text{B(P)} = \phantom{+}a; \\
(\phantom{+}0, 0), & \text{if } \text{B(P)} = \phantom{+}0; \\
(\phantom{+}0, a), & \text{if } \text{B(P)} = -a;
\end{cases} \tag{3}$$
and then set $\text{B(P)} \leftarrow 0$.
- **A10.** [Finishing touch.] (We have completed the rebalancing transformation, taking (1) to (2), with `P` pointing to the new subtree root and `T` pointing to the parent of the old subtree root `S`.) If $\text{S} = \text{RLINK(T)}$ then set $\text{RLINK(T)} \leftarrow \text{P}$, otherwise set $\text{LLINK(T)} \leftarrow \text{P}$. $\blacksquare$

This algorithm is rather long, but it divides into three simple parts: Steps A1–A4 do the search, steps A5–A7 insert a new node, and steps A8–A10 rebalance the tree if necessary. Essentially the same method can be used if the tree is *threaded* (see exercise 6.2.2–2), since the balancing act never needs to make difficult changes to thread links.

We know that the algorithm takes about $C \log N$ units of time, for some $C$, but it is important to know the approximate value of $C$ so that we can tell how large $N$ should be in order to make balanced trees worth all the trouble. The following MIX implementation gives some insight into this question.

**Program A** (*Balanced tree search and insertion*). This program for Algorithm A uses tree nodes having the form
$$\begin{array}{|c|c|c|}
\hline
\ \ \texttt{B}\ \  & \ \texttt{LLINK}\  & \ \texttt{RLINK}\  \\
\hline
\multicolumn{3}{|c|}{\texttt{KEY}} \\
\hline
\end{array}\;; \tag{4}$$
$\text{rA} \equiv K$, $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv \text{Q}$, $\text{rI3} \equiv \text{R}$, $\text{rI4} \equiv \text{S}$, $\text{rI5} \equiv \text{T}$. The code for steps A7–A9 is duplicated so that the value of $a$ appears implicitly (not explicitly) in the program.

```mixal
01 B     EQU  0:1
02 LLINK EQU  2:3
03 RLINK EQU  4:5
04 START LDA  K              1          A1. Initialize.
05       ENT5 HEAD           1          T <- HEAD.
06       LD2  0,5(RLINK)     1          Q <- RLINK(HEAD).
07       JMP  2F             1          To A2 with S <- P <- Q.
08 4H    LD2  0,1(RLINK)     C2         A4. Move right. Q <- RLINK(P).
09       J2Z  5F             C2         To A5 if Q = Lambda.
10 1H    LDX  0,2(B)         C - 1      rX <- B(Q).
11       JXZ  *+3            C - 1      Jump if B(Q) = 0.
12       ENT5 0,1            D - 1      T <- P.
```

<!-- [Vol. 3 | Book Page 465 | PDF Page 476] -->
<a id="page-465"></a>

```mixal
13 2H    ENT4 0,2            D          S <- Q.
14       ENT1 0,2            C          P <- Q.
15       CMPA 1,1            C          A2. Compare.
16       JG   4B             C          To A4 if K > KEY(P).
17       JE   SUCCESS        C1         Exit if K = KEY(P).
18       LD2  0,1(LLINK)     C1 - S     A3. Move left. Q <- LLINK(P).
19       J2NZ 1B             C1 - S     Jump if Q != Lambda.
20 5H    LD2  AVAIL          1 - S      A5. Insert.
21       J2Z  OVERFLOW       1 - S
22       LDX  0,2(RLINK)     1 - S
23       STX  AVAIL          1 - S      Q <= AVAIL.
24       STA  1,2            1 - S      KEY(Q) <- K.
25       STZ  0,2            1 - S      LLINK(Q) <- RLINK(Q) <- Lambda.
26       JL   1F             1 - S      Was K < KEY(P)?
27       ST2  0,1(RLINK)     A          RLINK(P) <- Q.
28       JMP  *+2            A
29 1H    ST2  0,1(LLINK)     1 - S - A  LLINK(P) <- Q.
30 6H    CMPA 1,4            1 - S      A6. Adjust balance factors.
31       JL   *+3            1 - S      Jump if K < KEY(S).
32       LD3  0,4(RLINK)     E          R <- RLINK(S).
33       JMP  *+2            E
34       LD3  0,4(LLINK)     1 - S - E  R <- LLINK(S).
35       ENT1 0,3            1 - S      P <- R.
36       ENTX -1             1 - S      rX <- -1.
37       JMP  1F             1 - S      To comparison loop.
38 4H    JE   7F             F2+1-S     To A7 if K = KEY(P).
39       STX  0,1(1:1)       F2         B(P) <- +1 (it was +0).
40       LD1  0,1(RLINK)     F2         P <- RLINK(P).
41 1H    CMPA 1,1            F + 1 - S
42       JGE  4B             F + 1 - S  Jump if K >= KEY(P).
43       STX  0,1(B)         F1         B(P) <- -1.
44       LD1  0,1(LLINK)     F1         P <- LLINK(P).
45       JMP  1B             F1         To comparison loop.
46 7H    LD2  0,4(B)         1 - S      A7. Balancing act. rI2 <- B(S).
47       STZ  0,4(B)         1 - S      B(S) <- 0.
48       CMPA 1,4            1 - S
49       JG   A7R            1 - S      To a = +1 routine if K > KEY(S).
50 A7L   J2P  DONE           U1         Exit if rI2 = -a.
51       J2Z  7F             G1 + J1    Jump if B(S) was zero.
52       ENT1 0,3            G1         P <- R.
53       LD2  0,3(B)         G1         rI2 <- B(R).
54       J2N  A8L            G1         To A8 if rI2 = a.
55 A9L   LD1  0,3(RLINK)     H1         A9. Double rotation.
56       LDX  0,1(LLINK)     H1         LINK(a,P <- LINK(-a,R))
57       STX  0,3(RLINK)     H1           -> LINK(-a,R).
58       ST3  0,1(LLINK)     H1         LINK(a,P) <- R.
59       LD2  0,1(B)         H1         rI2 <- B(P).
60       LDX  T1,2           H1         -a, 0 or 0
61       STX  0,4(B)         H1           -> B(S).
```

<!-- [Vol. 3 | Book Page 466 | PDF Page 477] -->
<a id="page-466"></a>

```mixal
62       LDX  T2,2           H1         0, 0, or a
63       STX  0,3(B)         H1           -> B(R).
64 A8L   LDX  0,1(RLINK)     G1         A8. Single rotation.
65       STX  0,4(LLINK)     G1         LINK(a,S) <- LINK(-a,P).
66       ST4  0,1(RLINK)     G1         LINK(-a,P) <- S.
67       JMP  8F             G1         Join up with the other branch.
68 A7R   J2N  DONE           U2         Exit if rI2 = -a.
69       J2Z  6F             G2 + J2    Jump if B(S) was zero.
70       ENT1 0,3            G2         P <- R.
71       LD2  0,3(B)         G2         rI2 <- B(R).
72       J2P  A8R            G2         To A8 if rI2 = a.
73 A9R   LD1  0,3(LLINK)     H2         A9. Double rotation.
74       LDX  0,1(RLINK)     H2         LINK(a,P <- LINK(-a,R))
75       STX  0,3(LLINK)     H2           -> LINK(-a,R).
76       ST3  0,1(RLINK)     H2         LINK(a,P) <- R.
77       LD2  0,1(B)         H2         rI2 <- B(P).
78       LDX  T2,2           H2         -a, 0 or 0
79       STX  0,4(B)         H2           -> B(S).
80       LDX  T1,2           H2         0, 0, or a
81       STX  0,3(B)         H2           -> B(R).
82 A8R   LDX  0,1(LLINK)     G2         A8. Single rotation.
83       STX  0,4(RLINK)     G2         LINK(a,S) <- LINK(-a,P).
84       ST4  0,1(LLINK)     G2         LINK(-a,P) <- S.
85 8H    STZ  0,1(B)         G          B(P) <- 0.
86 A10   CMP4 0,5(RLINK)     G          A10. Finishing touch.
87       JNE  *+3            G          Jump if RLINK(T) != S.
88       ST1  0,5(RLINK)     G3         RLINK(T) <- P.
89       JMP  DONE           G3         Exit.
90       ST1  0,5(LLINK)     G4         LLINK(T) <- P.
91       JMP  DONE           G4         Exit.
92       CON  +1
93 T1    CON  0                         Table for (3).
94 T2    CON  0
95       CON  -1
96 6H    ENTX +1             J2         rX <- +1.
97 7H    STX  0,4(B)         J          B(S) <- a.
98       LDX  HEAD(LLINK)    J          LLINK(HEAD)
99       INCX 1              J            + 1
100      STX  HEAD(LLINK)    J            -> LLINK(HEAD).
101 DONE EQU  *              1 - S      Insertion is complete.  ◼
```

**Analysis of balanced tree insertion.** [Nonmathematical readers, please skip to (10).] In order to figure out the running time of Algorithm A, we would like to know the answers to the following questions:
- How many comparisons are made during the search?
- How far apart will nodes `S` and `Q` be? (In other words, how much adjustment is needed in step A6?)
- How often do we need to do a single or double rotation?

<!-- [Vol. 3 | Book Page 467 | PDF Page 478] -->
<a id="page-467"></a>

It is not difficult to derive upper bounds on the worst case running time, using Theorem A, but of course in practice we want to know the average behavior. No theoretical determination of the average behavior has been successfully completed as yet, since the algorithm appears to be quite complicated, but several interesting theoretical and empirical results have been obtained.

In the first place we can ask about the number $B_{nh}$ of balanced binary trees with $n$ internal nodes and height $h$. It is not difficult to compute the generating function $B_h(z) = \sum_{n \ge 0} B_{nh} z^n$ for small $h$, from the relations
$$B_0(z) = 1, \qquad B_1(z) = z, \qquad B_{h+1}(z) = z B_h(z)\bigl(B_h(z) + 2B_{h-1}(z)\bigr). \tag{5}$$
(See exercise 6.) Thus
$$\begin{aligned}
B_2(z) &= 2z^2 + z^3, \\
B_3(z) &= \phantom{2z^2 + z^3 + {}} 4z^4 + 6z^5 + 4z^6 + z^7, \\
B_4(z) &= \phantom{2z^2 + z^3 + 4z^4 + 6z^5 + 4z^6 + {}} 16z^7 + 32z^8 + 44z^9 + \cdots + 8z^{14} + z^{15},
\end{aligned}$$
and in general $B_h(z)$ has the form
$$2^{F_{h+1}-1} z^{F_{h+2}-1} + 2^{F_{h+1}-2} L_{h-1} z^{F_{h+2}} + \text{complicated terms} + 2^{h-1} z^{2^h-2} + z^{2^h-1} \tag{6}$$
for $h \ge 3$, where $L_k = F_{k+1} + F_{k-1}$. (This formula generalizes Theorem A.) The total number of balanced trees with height $h$ is $B_h = B_h(1)$, which satisfies the recurrence
$$B_0 = B_1 = 1, \qquad B_{h+1} = B_h^2 + 2B_h B_{h-1}, \tag{7}$$
so that $B_2 = 3$, $B_3 = 3 \cdot 5$, $B_4 = 3^2 \cdot 5 \cdot 7$, $B_5 = 3^3 \cdot 5^2 \cdot 7 \cdot 23$; and, in general,
$$B_h = A_0^{F_h} A_1^{F_{h-1}} \ldots A_{h-1}^{F_1} A_h^{F_0}, \tag{8}$$
where $A_0 = 1$, $A_1 = 3$, $A_2 = 5$, $A_3 = 7$, $A_4 = 23$, $A_5 = 347$, $\ldots$, $A_h = A_{h-1} B_{h-2} + 2$. The sequences $B_h$ and $A_h$ grow very rapidly; in fact, they are *doubly exponential*: Exercise 7 shows that there is a real number $\theta \approx 1.43687$ such that
$$B_h = \lfloor \theta^{2^h} \rfloor - \lfloor \theta^{2^{h-1}} \rfloor + \lfloor \theta^{2^{h-2}} \rfloor - \cdots + (-1)^h \lfloor \theta^{2^0} \rfloor. \tag{9}$$
If we consider each of the $B_h$ trees to be equally likely, exercise 8 shows that the average number of nodes in a tree of height $h$ is
$$B'_h(1)/B_h(1) \approx (0.70118) 2^h - 1. \tag{10}$$
This indicates that the height of a balanced tree with $N$ nodes is usually much closer to $\log_2 N$ than to $\log_\phi N$.

Unfortunately, these results don’t really have much to do with Algorithm A, since the mechanism of that algorithm makes some trees significantly more probable than others. For example, consider the case $N = 7$, where 17 balanced trees are possible. There are $7! = 5040$ possible orderings in which seven keys

<!-- [Vol. 3 | Book Page 468 | PDF Page 479] -->
<a id="page-468"></a>

can be inserted, and the perfectly balanced “complete” tree

![Complete balanced tree (11)](../../assets/vol3/fig_06_2_3_eq11_complete_tree.png)

is obtained 2160 times. By contrast, the Fibonacci tree

![Fibonacci tree (12)](../../assets/vol3/fig_06_2_3_eq12_fibonacci_tree.png)

occurs only 144 times, and the similar tree

![Similar tree (13)](../../assets/vol3/fig_06_2_3_eq13_similar_tree.png)

occurs 216 times. Replacing the left subtrees of (12) and (13) by arbitrary four-node balanced trees, and then reflecting left and right, yields 16 different trees; the eight generated from (12) each occur 144 times, and those generated from (13) each occur 216 times. It is surprising that (13) is more common than (12).

The fact that the perfectly balanced tree is obtained with such high probability — together with (10), which corresponds to the case of equal probabilities — makes it plausible that the average search time for a balanced tree should be about $\lg N + c$ comparisons for some small constant $c$. But R. W. Floyd has observed that the coefficient of $\lg N$ is unlikely to be exactly $1$, because the root of the tree would then be near the median, and the roots of its two subtrees would be near the quartiles; then single and double rotation could not easily keep the root near the median. Empirical tests indicate that the true average number of comparisons needed to insert the $N$th item is approximately $1.01\lg N + 0.1$, except when $N$ is small.

In order to study the behavior of the insertion and rebalancing phases of Algorithm A, we can classify the external nodes of balanced trees as shown in Fig. 23. The path leading up from an external node can be specified by a sequence of `+`’s and `-`’s (`+` for a right link, `-` for a left link); we write down the link specifications until reaching the first node with a nonzero balance factor, or until reaching the root, if there is no such node. Then we write `A` or `B` according as the new tree will be balanced or unbalanced when an internal node is inserted in the given place. Thus the path up from $\boxed{3}$ is `++-B`, meaning “right link, right link, left link, unbalance.” A specification ending in `A` requires

<!-- [Vol. 3 | Book Page 469 | PDF Page 480] -->
<a id="page-469"></a>

![Fig. 23. Classification codes that specify the behavior of Algorithm A after insertion.](../../assets/vol3/fig_06_23_classification_codes.png)

no rebalancing after insertion of a new node; a specification ending in `++B` or `--B` requires a single rotation; and a specification ending in `+-B` or `-+B` requires a double rotation. When $k$ links appear in the specification, step A6 has to adjust exactly $k - 1$ balance factors. Thus the specifications give the essential facts that govern the running time of steps A6 to A10.

Empirical tests on random numbers for $100 \le N \le 2000$ gave the approximate probabilities shown in Table 1 for paths of various types; apparently these probabilities rapidly approach limiting values as $N \to \infty$. Table 2 gives the exact probabilities corresponding to Table 1 when $N = 10$, considering the $10!$ permutations of the input as equally probable. (The probabilities that show up as $.143$ in Table 1 are actually equal to $1/7$, for all $N \ge 7$; see exercise 11. Single and double rotations are equally likely when $N \le 15$, but double rotations occur slightly less often when $N \ge 16$.)

**Table 1**
APPROXIMATE PROBABILITIES FOR INSERTING THE $N$TH ITEM

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Path length } k & \text{No rebalancing} & \text{Single rotation} & \text{Double rotation} \\
\hline
1 & .143 & .000 & .000 \\
2 & .152 & .143 & .143 \\
3 & .092 & .048 & .048 \\
4 & .060 & .024 & .024 \\
5 & .036 & .010 & .010 \\
> 5 & \underline{.051} & \underline{.009} & \underline{.008} \\[2pt]
\text{ave } 2.78 & \text{total } .534 & .233 & .232 \\
\hline
\end{array}$$

From Table 1 we can see that $k$ is $\le 2$ with probability about $.143 + .153 + .143 + .143 = .582$; thus, step A6 is quite simple almost 60 percent of the time. The average number of balance factors changed from $0$ to $\pm 1$ in that step is


<!-- [Vol. 3 | Book Page 470 | PDF Page 481] -->
<a id="page-470"></a>

**Table 2**
EXACT PROBABILITIES FOR INSERTING THE 10TH ITEM

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Path length } k & \text{No rebalancing} & \text{Single rotation} & \text{Double rotation} \\
\hline
1 & 1/7 & 0 & 0 \\
2 & 6/35 & 1/7 & 1/7 \\
3 & 4/21 & 2/35 & 2/35 \\
4 & \underline{\phantom{0}0\phantom{0}} & \underline{1/21} & \underline{1/21} \\[2pt]
\text{ave } 247/105 & 53/105 & 26/105 & 26/105 \\
\hline
\end{array}$$

about $1.8$. The average number of balanced factors changed from $\pm 1$ to $0$ in steps A7 through A10 is approximately $.534 + 2(.233 + .232) \approx 1.5$; thus, inserting one new node adds about $1.8 - 1.5 = 0.3$ unbalanced nodes, on the average. This agrees with the fact that about 68 percent of all nodes were found to be balanced in random trees built by Algorithm A.

An approximate model of the behavior of Algorithm A has been proposed by C. C. Foster [*Proc. ACM Nat. Conf.* **20** (1965), 192–205.] This model is not rigorously accurate, but it is close enough to the truth to give some insight. Let us assume that $p$ is the probability that the balance factor of a given node in a large tree built by Algorithm A is $0$; then the balance factor is $+1$ with probability $\frac{1}{2}(1 - p)$, and it is $-1$ with the same probability $\frac{1}{2}(1 - p)$. Let us assume further (without justification) that the balance factors of all nodes are independent. Then the probability that step A6 sets exactly $k - 1$ balance factors nonzero is $p^{k-1}(1 - p)$, so the average value of $k$ is $1/(1 - p)$. The probability that we need to rotate part of the tree is $q \approx \frac{1}{2}$. Inserting a new node should increase the number of balanced nodes by $p$, on the average; this number is actually increased by $1$ in step A5, by $-p/(1 - p)$ in step A6, by $q$ in step A7, and by $2q$ in step A8 or A9, so we should have
$$p = 1 - p/(1 - p) + 3q \approx 5/2 - p/(1 - p).$$
Solving for $p$ yields fair agreement with Table 1:
$$p \approx \frac{9 - \sqrt{41}}{4} \approx 0.649; \qquad 1/(1 - p) \approx 2.851. \tag{14}$$

The running time of the search phase of Program A (lines 01–19) is
$$10C + C1 + 2D + 2 - 3S, \tag{15}$$
where $C, C1, S$ are the same as in previous algorithms of this chapter and $D$ is the number of unbalanced nodes encountered on the search path. Empirical tests show that we may take $D \approx \frac{1}{3}C$, $C1 \approx \frac{1}{2}(C + S)$, $C + S \approx 1.01\lg N + 0.1$, so the average search time is approximately $11.3\lg N + 3.3 - 13.7S$ units. (If searching is done much more often than insertion, we could of course use a separate, faster program for searching, since it would be unnecessary to look at the balance factors; the average running time for a successful search would then be only about $(6.6\lg N - 3.4)u$, and the worst case running time would in fact be better than the average running time obtained with Program 6.2.2T.)

<!-- [Vol. 3 | Book Page 471 | PDF Page 482] -->
<a id="page-471"></a>

![Fig. 24. RANK fields, used for searching by position.](../../assets/vol3/fig_06_24_rank_fields.png)

The running time of the insertion phase of Program A (lines 20–45) is $8F + 26 + (0, 1, \text{ or } 2)$ units, when the search is unsuccessful. The data of Table 1 indicate that $F \approx 1.8$ on the average. The rebalancing phase (lines 46–101) takes either $16.5$, $8$, $27.5$, or $45.5$ ($\pm 0.5$) units, depending on whether we increase the total height, or simply exit without rebalancing, or do a single or double rotation. The first case almost never occurs, and the others occur with the approximate probabilities $.534$, $.233$, $.232$, so the average running time of the combined insertion-rebalancing portion of Program A is about $63u$.

These figures indicate that maintenance of a balanced tree in memory is reasonably fast, even though the program is rather lengthy. If the input data are random, the simple tree insertion algorithm of Section 5.2.2 is roughly $50u$ faster per insertion; but the balanced tree algorithm is guaranteed to be reliable even with nonrandom input data.

One way to compare Program A with Program 6.2.2T is to consider the worst case of the latter. If we study the amount of time necessary to insert $N$ keys in increasing order into an initially empty tree, it turns out that Program A is slower for $N \le 26$ and faster for $N \ge 27$.

**Linear list representation.** Now let us return to the claim made at the beginning of this section, that balanced trees can be used to represent linear lists in such a way that we can insert items rapidly (overcoming the difficulty of sequential allocation), yet we can also perform random accesses to list items (overcoming the difficulty of linked allocation).

The idea is to introduce a new field in each node, called the `RANK` field. The field indicates the relative position of that node in its subtree, namely one plus the number of nodes in its left subtree. Figure 24 shows the `RANK` values for the binary tree of Fig. 23. We can eliminate the `KEY` field entirely; or, if desired, we can have both `KEY` and `RANK` fields, so that it is possible to retrieve items either by their key value or by their relative position in the list.

Using such a `RANK` field, retrieval by position is a straightforward modification of the search algorithms we have been studying.

<!-- [Vol. 3 | Book Page 472 | PDF Page 483] -->
<a id="page-472"></a>

**Algorithm B** (*Tree search by position*). Given a linear list represented as a binary tree, this algorithm finds the $k$th element of the list (the $k$th node of the tree in symmetric order), given $k$. The binary tree is assumed to have `LLINK` and `RLINK` fields and a header as in Algorithm A, plus a `RANK` field as described above.

- **B1.** [Initialize.] Set $\text{M} \leftarrow k$, $\text{P} \leftarrow \text{RLINK(HEAD)}$.
- **B2.** [Compare.] If $\text{P} = \Lambda$, the algorithm terminates unsuccessfully. (This can happen only if $k$ was greater than the number of nodes in the tree, or $k \le 0$.) Otherwise if $\text{M} < \text{RANK(P)}$, go to B3; if $\text{M} > \text{RANK(P)}$, go to B4; and if $\text{M} = \text{RANK(P)}$, the algorithm terminates successfully (`P` points to the $k$th node).
- **B3.** [Move left.] Set $\text{P} \leftarrow \text{LLINK(P)}$ and return to B2.
- **B4.** [Move right.] Set $\text{M} \leftarrow \text{M} - \text{RANK(P)}$ and $\text{P} \leftarrow \text{RLINK(P)}$ and return to B2. $\blacksquare$

The only new point of interest in this algorithm is the manipulation of `M` in step B4. We can modify the insertion procedure in a similar way, although the details are somewhat trickier:

**Algorithm C** (*Balanced tree insertion by position*). Given a linear list represented as a balanced binary tree, this algorithm inserts a new node just before the $k$th element of the list, given $k$ and a pointer `Q` to the new node. If $k = N + 1$, the new node is inserted just after the last element of the list.

The binary tree is assumed to be nonempty and to have `LLINK`, `RLINK` and `B` fields and a header, as in Algorithm A, plus a `RANK` field as described above. This algorithm is merely a transcription of Algorithm A; the difference is that it uses and updates the `RANK` fields instead of the `KEY` fields.

- **C1.** [Initialize.] Set $\text{T} \leftarrow \text{HEAD}$, $\text{S} \leftarrow \text{P} \leftarrow \text{RLINK(HEAD)}$, $\text{U} \leftarrow \text{M} \leftarrow k$.
- **C2.** [Compare.] If $\text{M} \le \text{RANK(P)}$, go to C3, otherwise go to C4.
- **C3.** [Move left.] Set $\text{RANK(P)} \leftarrow \text{RANK(P)} + 1$ (we will be inserting a new node to the left of `P`). Set $\text{R} \leftarrow \text{LLINK(P)}$. If $\text{R} = \Lambda$, set $\text{LLINK(P)} \leftarrow \text{Q}$ and go to C5. Otherwise if $\text{B(R)} \ne 0$ set $\text{T} \leftarrow \text{P}$, $\text{S} \leftarrow \text{R}$, and $\text{U} \leftarrow \text{M}$. Finally set $\text{P} \leftarrow \text{R}$ and return to C2.
- **C4.** [Move right.] Set $\text{M} \leftarrow \text{M} - \text{RANK(P)}$, and $\text{R} \leftarrow \text{RLINK(P)}$. If $\text{R} = \Lambda$, set $\text{RLINK(P)} \leftarrow \text{Q}$ and go to C5. Otherwise if $\text{B(R)} \ne 0$ set $\text{T} \leftarrow \text{P}$, $\text{S} \leftarrow \text{R}$, and $\text{U} \leftarrow \text{M}$. Finally set $\text{P} \leftarrow \text{R}$ and return to C2.
- **C5.** [Insert.] Set $\text{RANK(Q)} \leftarrow 1$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$, $\text{B(Q)} \leftarrow 0$.
- **C6.** [Adjust balance factors.] Set $\text{M} \leftarrow \text{U}$. (This restores the former value of `M` when `P` was `S`; all `RANK` fields are now properly set.) If $\text{M} < \text{RANK(S)}$, set $\text{R} \leftarrow \text{P} \leftarrow \text{LLINK(S)}$ and $a \leftarrow -1$; otherwise set $\text{R} \leftarrow \text{P} \leftarrow \text{RLINK(S)}$, $a \leftarrow +1$, and $\text{M} \leftarrow \text{M} - \text{RANK(S)}$. Then repeatedly do the following operations until $\text{P} = \text{Q}$: If $\text{M} < \text{RANK(P)}$, set $\text{B(P)} \leftarrow -1$ and $\text{P} \leftarrow \text{LLINK(P)}$; if $\text{M} > \text{RANK(P)}$, set $\text{B(P)} \leftarrow +1$ and $\text{M} \leftarrow \text{M} - \text{RANK(P)}$ and $\text{P} \leftarrow \text{RLINK(P)}$. (If $\text{M} = \text{RANK(P)}$, then $\text{P} = \text{Q}$ and we proceed to the next step.)
- **C7.** [Balancing act.] Several cases now arise.

<!-- [Vol. 3 | Book Page 473 | PDF Page 484] -->
<a id="page-473"></a>

  - i) If $\text{B(S)} = 0$, set $\text{B(S)} \leftarrow a$, $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} + 1$, and terminate the algorithm.
  - ii) If $\text{B(S)} = -a$, set $\text{B(S)} \leftarrow 0$ and terminate the algorithm.
  - iii) If $\text{B(S)} = a$, go to step C8 if $\text{B(R)} = a$, to C9 if $\text{B(R)} = -a$.
- **C8.** [Single rotation.] Set $\text{P} \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{S}$, $\text{B(S)} \leftarrow \text{B(R)} \leftarrow 0$. If $a = +1$, set $\text{RANK(R)} \leftarrow \text{RANK(R)} + \text{RANK(S)}$; if $a = -1$, set $\text{RANK(S)} \leftarrow \text{RANK(S)} - \text{RANK(R)}$. Go to C10.
- **C9.** [Double rotation.] Do all the operations of step A9 (Algorithm A). Then if $a = +1$, set $\text{RANK(R)} \leftarrow \text{RANK(R)} - \text{RANK(P)}$, $\text{RANK(P)} \leftarrow \text{RANK(P)} + \text{RANK(S)}$; if $a = -1$, set $\text{RANK(P)} \leftarrow \text{RANK(P)} + \text{RANK(R)}$, then $\text{RANK(S)} \leftarrow \text{RANK(S)} - \text{RANK(P)}$.
- **C10.** [Finishing touch.] If $\text{S} = \text{RLINK(T)}$ then set $\text{RLINK(T)} \leftarrow \text{P}$, otherwise set $\text{LLINK(T)} \leftarrow \text{P}$. $\blacksquare$

**\*Deletion, concatenation, etc.** It is possible to do many other things to balanced trees and maintain the balance, but the algorithms are sufficiently lengthy that the details are beyond the scope of this book. We shall discuss the general ideas here, and an interested reader will be able to fill in the details without much difficulty.

The problem of deletion can be solved in $O(\log N)$ steps if we approach it correctly [C. C. Foster, “A Study of AVL Trees,” Goodyear Aerospace Corp. report GER-12158 (April 1965)]. In the first place we can reduce deletion of an arbitrary node to the simple deletion of a node `P` for which `LLINK(P)` or `RLINK(P)` is $\Lambda$, as in Algorithm 6.2.2D. The algorithm should also be modified so that it constructs a list of pointers that specify the path to node `P`, namely
$$(P_0, a_0), \qquad (P_1, a_1), \qquad \ldots, \qquad (P_l, a_l), \tag{16}$$
where $P_0 = \text{HEAD}$, $a_0 = +1$; $\text{LINK}(a_i, P_i) = P_{i+1}$, for $0 \le i < l$; $P_l = \text{P}$; and $\text{LINK}(a_l, P_l) = \Lambda$. This list can be placed on an auxiliary stack as we search down the tree. The process of deleting node `P` sets $\text{LINK}(a_{l-1}, P_{l-1}) \leftarrow \text{LINK}(-a_l, P_l)$, and we must adjust the balance factor at node $P_{l-1}$. Suppose that we need to adjust the balance factor at node $P_k$, because the $a_k$ subtree of this node has just decreased in height; the following adjustment procedure should be used: If $k = 0$, set $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} - 1$ and terminate the algorithm, since the whole tree has decreased in height. Otherwise look at the balance factor $\text{B}(P_k)$; there are three cases:
- i) $\text{B}(P_k) = a_k$. Set $\text{B}(P_k) \leftarrow 0$, decrease $k$ by $1$, and repeat the adjustment procedure for this new value of $k$.
- ii) $\text{B}(P_k) = 0$. Set $\text{B}(P_k)$ to $-a_k$ and terminate the deletion algorithm.
- iii) $\text{B}(P_k) = -a_k$. Rebalancing is required!

The situations that require rebalancing are almost the same as we met in the insertion algorithm; referring again to (1), $A$ is node $P_k$, and $B$ is the node $\text{LINK}(-a_k, P_k)$, on the *opposite* branch from where the deletion has occurred. The only new feature is that node $B$ might be balanced; this leads to a new

<!-- [Vol. 3 | Book Page 474 | PDF Page 485] -->
<a id="page-474"></a>

Case 3, which is like Case 1 except that $\beta$ has height $h + 1$. In Cases 1 and 2, rebalancing as in (2) means that we decrease the height, so we set $\text{LINK}(a_{k-1}, P_{k-1})$ to the root of (2), decrease $k$ by $1$, and restart the adjustment procedure for this new value of $k$. In Case 3 we do a single rotation, and this leaves the balance factors of both $A$ and $B$ nonzero without changing the overall height; after making $\text{LINK}(a_{k-1}, P_{k-1})$ point to node $B$, we therefore terminate the algorithm.

The important difference between deletion and insertion is that deletion might require up to $\log N$ rotations, while insertion never needs more than one. The reason for this becomes clear if we try to delete the rightmost node of a Fibonacci tree (see Fig. 8 in Section 6.2.1). But empirical tests show that only about $0.21$ rotations per deletion are actually needed, on the average.

The use of balanced trees for linear list representation suggests also the need for a *concatenation* algorithm, where we want to insert an entire tree $L_2$ to the right of tree $L_1$, without destroying the balance. An elegant algorithm for concatenation was first devised by Clark A. Crane: Assume that $\text{height}(L_1) \ge \text{height}(L_2)$; the other case is similar. Delete the first node of $L_2$, calling it the *juncture node* $J$, and let $L'_2$ be the new tree for $L_2 \setminus \{J\}$. Now go down the right links of $L_1$ until reaching a node $P$ such that
$$\text{height}(P) - \text{height}(L'_2) = 0 \text{ or } 1;$$
this is always possible, since the height changes by $1$ or $2$ each time we go down one level. Then replace $\text{\textcircled{$P$}}$ by

![Juncture replacement](../../assets/vol3/fig_06_2_3_p474_juncture.png)

and proceed to adjust $L_1$ as if the new node $J$ had just been inserted by Algorithm A.

Crane also solved the more difficult inverse problem, to *split* a list into two parts whose concatenation would be the original list. Consider, for example, the problem of splitting the list in Fig. 20 to obtain two lists, one containing $\{\texttt{A}, \ldots, \texttt{I}\}$ and the other containing $\{\texttt{J}, \ldots, \texttt{Q}\}$; a major reassembly of the subtrees is required. In general, when we want to split a tree at some given node $P$, the path to $P$ will be something like that in Fig. 25. We wish to construct a left tree that contains the nodes of $\alpha_1, P_1, \alpha_4, P_4, \alpha_6, P_6, \alpha_7, P_7, \alpha, P$ in symmetric order, and a right tree that contains $\beta, P_8, \beta_8, P_5, \beta_5, P_3, \beta_3, P_2, \beta_2$. This can be done by a sequence of concatenations: First insert $P$ at the right of $\alpha$, then concatenate $\beta$ with $\beta_8$ using $P_8$ as juncture node, concatenate $\alpha_7$ with $\alpha P$ using $P_7$ as juncture node, $\alpha_6$ with $\alpha_7 P_7 \alpha P$ using $P_6$, $\beta P_8 \beta_8$ with $\beta_5$ using $P_5$, etc.; the nodes $P_8, P_7, \ldots, P_1$ on the path to $P$ are used as juncture nodes. Crane proved that this splitting algorithm takes only $O(\log N)$ units of time, when the original tree contains $N$ nodes; the essential reason is that concatenation using a given juncture node takes $O(k)$ steps, where $k$ is the difference in heights between the

<!-- [Vol. 3 | Book Page 475 | PDF Page 486] -->
<a id="page-475"></a>

![Fig. 25. The problem of splitting a list.](../../assets/vol3/fig_06_25_splitting_a_list.png)

trees being concatenated, and the values of $k$ that must be summed essentially form a telescoping series for both the left and right trees being constructed.

All of these algorithms can be used with either `KEY` or `RANK` fields or both (although in the case of concatenation the keys of $L_2$ must all be greater than the keys of $L_1$. For general purposes it is often preferable to use a *triply linked tree*, with `UP` links as well as `LLINK`s and `RLINK`s, together with a new one-bit field that specifies whether a node is the left or right child of its parent. The triply linked tree representation simplifies the algorithms slightly, and allows us to specify nodes in the tree without explicitly tracing the path to that node; we can write a subroutine to delete `NODE(P)`, given `P`, or to delete the node that follows `NODE(P)` in symmetric order, or to find the list containing `NODE(P)`, etc. In the deletion algorithm for triply linked trees it is unnecessary to construct the list (16), since the `UP` links provide the information we need. Of course, a triply linked tree requires us to change a few more links when insertions, deletions, and rotations are being performed. The use of a triply linked tree instead of a doubly linked tree is analogous to the use of two-way linking instead of one-way: We can start at any point and go either forward or backward. A complete description of list algorithms based on triply linked balanced trees appears in Clark A. Crane’s Ph.D. thesis (Stanford University, 1972).

**Alternatives to AVL trees.** Many other ways have been proposed to organize trees so that logarithmic accessing time is guaranteed. For example, C. C. Foster [*CACM* **16** (1973), 513–517] considered the binary trees that arise when we allow the height difference of subtrees to be at most $k$. Such structures have been called $\text{HB}(k)$ (meaning “height-balanced”), so that ordinary balanced trees represent the special case $\text{HB}(1)$.
<!-- [Vol. 3 | Book Page 476 | PDF Page 487] -->
<a id="page-476"></a>

The interesting concept of *weight-balanced trees* has been studied by J. Nievergelt, E. Reingold, and C. K. Wong. Instead of considering the height of trees, they stipulate that the subtrees of all nodes must satisfy
$$\sqrt{2} - 1 < \frac{\text{left weight}}{\text{right weight}} < \sqrt{2} + 1, \tag{17}$$
where the left and right weights count the number of *external* nodes in the left and right subtrees, respectively. It is possible to show that weight balance can be maintained under insertion, using only single and double rotations for rebalancing as in Algorithm A (see exercise 25). However, it may be necessary to do many rebalancings during a single insertion. It is possible to relax the conditions of (17), decreasing the amount of rebalancing at the expense of increased search time.

Weight-balanced trees may seem at first glance to require more memory than plain balanced trees, but in fact they sometimes require slightly less! If we already have a `RANK` field in each node, for the linear list representation, this is precisely the left weight, and it is possible to keep track of the corresponding right weights as we move down the tree. However, it appears that the bookkeeping required for maintaining weight balance takes more time than Algorithm A, and the elimination of two bits per node is probably not worth the trouble.

> *Why don't you pair 'em up in threes?*
> — attributed to YOGI BERRA (c. 1970)

Another interesting alternative to AVL trees, called “2-3 trees,” was introduced by John Hopcroft in 1970 [see Aho, Hopcroft, and Ullman, *The Design and Analysis of Computer Algorithms* (Reading, Mass.: Addison–Wesley, 1974), Chapter 4]. The idea is to have either 2-way or 3-way branching at each node, and to stipulate that all external nodes appear on the same level. Every internal node contains either one or two keys, as shown in Fig. 26.

![Fig. 26. A 2-3 tree.](../../assets/vol3/fig_06_26_2_3_tree.png)

Insertion into a 2-3 tree is somewhat easier to explain than insertion into an AVL tree: If we want to put a new key into a node that contains just one key, we simply insert it as the second key. On the other hand, if the node already contains two keys, we divide it into two one-key nodes, and insert the middle key into the parent node. This may cause the parent node to be divided in a similar way, if it already contains two keys. Figure 27 shows the process of inserting a new key into the 2-3 tree of Fig. 26.

<!-- [Vol. 3 | Book Page 477 | PDF Page 488] -->
<a id="page-477"></a>

![Fig. 27. Inserting the new key "M" into the 2-3 tree of Fig. 26.](../../assets/vol3/fig_06_27_inserting_into_2_3_tree.png)

Hopcroft observed that deletion, concatenation, and splitting can all be done with 2-3 trees, in a reasonably straightforward manner analogous to the corresponding operations with AVL trees.

R. Bayer [*Proc. ACM–SIGFIDET Workshop* (1971), 219–235] proposed an interesting binary tree representation for 2-3 trees. See Fig. 28, which shows the binary tree representation of Fig. 26; one bit in each node is used to distinguish “horizontal” `RLINK`s from “vertical” ones. Note that the keys of the tree appear from left to right in symmetric order, just as in any binary search tree. It turns out that the transformations we need to perform on such a binary tree, while inserting a new key as in Fig. 27, are precisely the single and double rotations used while inserting a new key into an AVL tree, although we need just one version of each rotation, not the left-right reflections needed by Algorithms A and C.

![Fig. 28. The 2-3 tree of Fig. 26 represented as a binary search tree.](../../assets/vol3/fig_06_28_2_3_tree_as_bst.png)

Elaboration of these ideas has led to many additional flavors of balanced trees, most notably the *red-black trees*, also called symmetric binary $B$-trees or half-balanced trees [R. Bayer, *Acta Informatica* **1** (1972), 290–306; L. Guibas and R. Sedgewick, *FOCS* **19** (1978), 8–21; H. J. Olivié, *RAIRO Informatique Théorique* **16** (1982), 51–71; R. E. Tarjan, *Inf. Proc. Letters* **16** (1983), 253–257; T. H. Cormen, C. E. Leiserson, and R. L. Rivest, *Introduction to Algorithms* (MIT Press, 1989), Chapter 14; R. Sedgewick, *Algorithms in C* (Addison–Wesley, 1997), §13.4]. There is also a strongly related family called hysterical $B$-trees or $(a,b)$-trees, notably $(2,4)$-trees [D. Maier and S. C. Salveter, *Inf. Proc. Letters* **12** (1981), 199–202; S. Huddleston and K. Mehlhorn, *Acta Informatica* **17** (1982), 157–184].

<!-- [Vol. 3 | Book Page 478 | PDF Page 489] -->
<a id="page-478"></a>

When some keys are accessed much more frequently than others, we want the important ones to be relatively close to the root, as in the optimum binary search trees of Section 6.2.2. Dynamic trees that make it possible to maintain weighted balance within a constant factor of the optimum, called *biased trees*, have been developed by S. W. Bent, D. D. Sleator, and R. E. Tarjan, *SICOMP* **14** (1985), 545–568; J. Feigenbaum and R. E. Tarjan, *Bell System Tech. J.* **62** (1983), 3139–3158. The algorithms are, however, quite complicated.

A much simpler self-adjusting data structure called a *splay tree* was developed subsequently by D. D. Sleator and R. E. Tarjan [*JACM* **32** (1985), 652–686], based on ideas like the move-to-front and transposition heuristics discussed in Section 6.1; similar techniques had previously been explored by B. Allen and I. Munro [*JACM* **25** (1978), 526–535] and by J. Bitner [*SICOMP* **8** (1979), 82–110]. Splay trees, like the other kinds of balanced trees already mentioned, support the operations of concatenation and splitting as well as insertion and deletion, and in a particularly simple way. Moreover, the time needed to access data in a splay tree is known to be at most a small constant multiple of the access time of a statically optimum tree, when amortized over any series of operations. Indeed, Sleator and Tarjan conjectured that the total splay tree access time is at most a constant multiple of the optimum time to access data and to perform rotations dynamically by any binary tree algorithm whatsoever.

Randomization leads to methods that appear to be even simpler and faster than splay trees. Jean Vuillemin [*CACM* **23** (1980), 229–239] introduced *Cartesian trees*, in which every node has two keys $(x, y)$. The $x$ parts are ordered from left to right as in binary search trees; the $y$ parts are ordered from top to bottom as in the priority queue trees of Section 5.2.3. C. R. Aragon and R. G. Seidel gave this data structure the more colorful name *treap*, because it neatly combines the notions of trees and heaps. Exactly one treap can be formed with $n$ given key pairs $(x_1, y_1), \dots, (x_n, y_n)$, if the $x$’s and $y$’s are distinct. One way to obtain it is to insert the $x$’s by Algorithm 6.2.2T according to the order of the $y$’s; but there is also a simple algorithm that inserts any new key pair directly into any treap. Aragon and Seidel observed [*FOCS* **30** (1989), 540–546] that if the $x$’s are ordinary keys while the $y$’s are chosen at random, we can be sure that the treap has the shape of a random binary search tree. In particular, a treap with random $y$ values will always be reasonably well balanced, except with exponentially small probability (see exercise 5.2.2–42). Aragon and Seidel also showed that treaps can readily be biased so that, for example, a key $x$ with relative frequency $f$ will appear suitably near the root when it is associated with $y = U^{1/f}$, where $U$ is a random number between $0$ and $1$. Treaps performed consistently better than splay trees in some experiments conducted by D. E. Knuth relating to the calculation of convex hulls [*Lecture Notes in Comp. Sci.* **606** (1992), 53–55].

> **[Under Construction]** *A new Section 6.2.5 devoted to randomized data structures is planned for the next edition of the present book. It will discuss “skip lists” [W. Pugh, CACM **33** (1990), 668–676] and “randomized binary search trees” [S. Roura and C. Martínez, Lecture Notes in Comp. Sci. **1136** (1996), 91–106] as well as treaps.*

<!-- [Vol. 3 | Book Page 479 | PDF Page 490] -->
<a id="page-479"></a>

### EXERCISES

**1.** $[01]$ In Case 2 of (1), why isn’t it a good idea to restore the balance by simply interchanging the left subtrees of $A$ and $B$?

**2.** $[16]$ Explain why the tree has gotten one level higher if we reach step A7 with $\text{B(S)} = 0$.

► **3.** $[M25]$ Prove that a balanced tree with $N$ internal nodes never contains more than $(\phi - 1)N \approx 0.61803N$ nodes whose balance factor is nonzero.

**4.** $[M22]$ Prove or disprove: Among all balanced trees with $F_{h+1} - 1$ internal nodes, the Fibonacci tree of order $h$ has the greatest internal path length.

► **5.** $[M25]$ Prove or disprove: If Algorithm A is used to insert the keys $K_2, \dots, K_N$ successively in increasing order into a tree that initially contains only the single key $K_1$, where $K_1 < K_2 < \dots < K_N$, then the tree produced is always *optimum* (that is, it has minimum internal path length over all $N$-node binary trees).

**6.** $[M21]$ Prove that Eq. (5) defines the generating function for balanced trees of height $h$.

**7.** $[M27]$ (N. J. A. Sloane and A. V. Aho.) Prove the remarkable formula (9) for the number of balanced trees of height $h$. [*Hint:* Let $C_n = B_n + B_{n-1}$, and use the fact that $\log(C_{n+1}/C_n^2)$ is exceedingly small for large $n$.]

**8.** $[M24]$ (L. A. Khizder.) Show that there is a constant $\beta$ such that $B'_h(1)/B_h(1) = 2^h\beta - 1 + O(2^h/B_{h-1})$ as $h \to \infty$.

**9.** $[HM44]$ What is the asymptotic number of balanced binary trees with $n$ internal nodes, $\sum_{h \ge 0} B_{nh}$? What is the asymptotic average height, $\sum_{h \ge 0} h B_{nh} \big/ \sum_{h \ge 0} B_{nh}$?

► **10.** $[27]$ (R. C. Richards.) Show that the shape of a balanced tree can be constructed uniquely from the list of its balance factors $\text{B}(1)\text{B}(2)\dots\text{B}(N)$ in symmetric order.

**11.** $[M24]$ (Mark R. Brown.) Prove that when $n \ge 6$ the average number of external nodes of each of the types `\texttt{+A}`, `\texttt{-A}`, `\texttt{++B}`, `\texttt{+-B}`, `\texttt{-+B}`, `\texttt{--B}` is exactly $(n + 1)/14$, in a random balanced tree of $n$ internal nodes constructed by Algorithm A.

► **12.** $[24]$ What is the maximum possible running time of Program A when the eighth node is inserted into a balanced tree? What is the minimum possible running time for this insertion?

**13.** $[05]$ Why is it better to use `RANK` fields as defined in the text, instead of simply to store the index of each node as its key (calling the first node “1”, the second node “2”, and so on)?

**14.** $[11]$ Could Algorithms 6.2.2T and 6.2.2D be adapted to work with linear lists, using a `RANK` field, just as the balanced tree algorithms of this section have been so adapted?

**15.** $[18]$ (C. A. Crane.) Suppose that an ordered linear list is being represented as a binary tree, with both `KEY` and `RANK` fields in each node. Design an algorithm that searches the tree for a given key, $K$, and determines the position of $K$ in the list; that is, it finds the number $m$ such that $K$ is the $m$th smallest key.

► **16.** $[20]$ Draw the balanced tree that is obtained after node $\texttt{E}$ and the root node $\texttt{F}$ are deleted from Fig. 20, using the deletion algorithm suggested in the text.

► **17.** $[21]$ Draw the balanced trees that are obtained after the Fibonacci tree (12) is concatenated (a) to the right, (b) to the left, of the tree in Fig. 20, using the concatenation algorithm suggested in the text.

<!-- [Vol. 3 | Book Page 480 | PDF Page 491] -->
<a id="page-480"></a>

**18.** $[22]$ Draw the balanced trees that are obtained after Fig. 20 is split into two parts $\{\texttt{A}, \dots, \texttt{I}\}$ and $\{\texttt{J}, \dots, \texttt{Q}\}$, using the splitting algorithm suggested in the text.

► **19.** $[26]$ Find a way to transform a given balanced tree so that the balance factor at the root is not $-1$. Your transformation should preserve the symmetric order of the nodes; and it should produce another balanced tree in $O(1)$ units of time, regardless of the size of the original tree.

**20.** $[40]$ Explore the idea of using the restricted class of balanced trees whose nodes all have balance factors of $0$ or $+1$. (Then the length of the `B` field can be reduced to one bit.) Is there a reasonably efficient insertion procedure for such trees?

► **21.** $[30]$ (*Perfect balancing.*) Design an algorithm to construct $N$-node binary trees that are optimum in the sense of exercise 5. Your algorithm should use $O(N)$ steps and it should be “online,” in the sense that it inputs the nodes one by one in increasing order and builds partial trees as it goes, without knowing the final value of $N$ in advance. (It would be appropriate to use such an algorithm when restructuring a badly balanced tree, or when merging the keys of two trees into a single tree.)

**22.** $[M20]$ What is the analog of Theorem A, for weight-balanced trees?

**23.** $[M20]$ (E. Reingold.) Demonstrate that there is no simple relation between height-balanced trees and weight-balanced trees:
- a) Prove that there exist height-balanced trees that have an arbitrarily small ratio $(\text{left weight})/(\text{right weight})$ in the sense of (17).
- b) Prove that there exist weight-balanced trees that have an arbitrarily large difference between left and right subtree heights.

**24.** $[M22]$ (E. Reingold.) Prove that if we strengthen condition (17) to
$$\frac{1}{2} < \frac{\text{left weight}}{\text{right weight}} < 2,$$
the only binary trees that satisfy this condition are perfectly balanced trees with $2^n - 1$ internal nodes. (In such trees, the left and right weights are exactly equal at all nodes.)

**25.** $[27]$ (J. Nievergelt, E. Reingold, C. Wong.) Show that it is possible to design an insertion algorithm for weight-balanced trees so that condition (17) is preserved, making at most $O(\log N)$ rotations per insertion.

**26.** $[40]$ Explore the properties of balanced $t$-ary trees, for $t > 2$.

► **27.** $[M23]$ Estimate the maximum number of comparisons needed to search in a 2-3 tree with $N$ internal nodes.

**28.** $[41]$ Prepare efficient implementations of 2-3 tree algorithms.

**29.** $[M47]$ Analyze the average behavior of 2-3 trees under random insertions.

**30.** $[26]$ (E. McCreight.) Section 2.5 discusses several strategies for dynamic storage allocation, including best-fit (choosing an available area as small as possible from among all those that fulfill the request) and first-fit (choosing the available area with lowest address among all those that fulfill the request). Show that if the available space is linked together as a balanced tree in an appropriate way, it is possible to do (a) best-fit (b) first-fit allocation in only $O(\log n)$ units of time, where $n$ is the number of available areas. (The algorithms given for those methods in Section 2.5 take order $n$ steps.)

**31.** $[34]$ (M. L. Fredman, 1975.) Invent a representation of linear lists with the property that insertion of a new item between positions $m - 1$ and $m$, given $m$, takes $O(\log m)$ units of time.

<!-- [Vol. 3 | Book Page 481 | PDF Page 492] -->
<a id="page-481"></a>

**32.** $[M27]$ Given two $n$-node binary trees, $T$ and $T'$, let us say that $T \preceq T'$ if $T'$ can be obtained from $T$ by a sequence of zero or more rotations to the right. Prove that $T \preceq T'$ if and only if $r_k \le r'_k$ for $1 \le k \le n$, where $r_k$ and $r'_k$ denote the respective sizes of the right subtrees of the $k$th nodes of $T$ and $T'$ in symmetric order.

► **33.** $[25]$ (A. L. Buchsbaum.) Explain how to encode the balance factors of an AVL tree implicitly, thus saving two bits per node, at the expense of additional work when the tree is accessed.

> *Samuel considered the nation of Israel, tribe by tribe,*
> *and the tribe of Benjamin was picked by lot.*
> *Then he considered the tribe of Benjamin, family by family,*
> *and the family of Matri was picked by lot.*
> *Then he considered the family of Matri, man by man,*
> *and Saul son of Kish was picked by lot.*
> *But when they looked for Saul he could not be found.*
> — 1 Samuel 10:20–21
