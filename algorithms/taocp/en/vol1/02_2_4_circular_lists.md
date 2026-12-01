<!-- [Vol. 1 | Book Page 273 | PDF Page 289] -->

### 2.2.4. Circular Lists

A slight change in the manner of linking furnishes us with an important alternative to the methods of the preceding section.

A *circularly linked list* (briefly: a circular list) has the property that its last node links back to the first instead of to $\Lambda$. It is then possible to access all of the list starting at any given point; we also achieve an extra degree of symmetry, and if we choose we need not think of the list as having a last or first node.

The following situation is typical:

![Circular list (1)](../../assets/vol1/eq_02_2_4_01_circular_list.png)

Assume that the nodes have two fields, `INFO` and `LINK`, as in the preceding section. There is a link variable `PTR` that points to the rightmost node of the list, and `LINK(PTR)` is the address of the leftmost node. The following primitive operations are most important:

- a) Insert `Y` at left: $\texttt{P} \Leftarrow \texttt{AVAIL}$, $\texttt{INFO(P)} \leftarrow \texttt{Y}$, $\texttt{LINK(P)} \leftarrow \texttt{LINK(PTR)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{P}$.
- b) Insert `Y` at right: Insert `Y` at left, then $\texttt{PTR} \leftarrow \texttt{P}$.
- c) Set `Y` to left node and delete: $\texttt{P} \leftarrow \texttt{LINK(PTR)}$, $\texttt{Y} \leftarrow \texttt{INFO(P)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{LINK(P)}$, $\texttt{AVAIL} \Leftarrow \texttt{P}$.

<!-- [Vol. 1 | Book Page 274 | PDF Page 290] -->

Operation (b) is a little surprising at first glance; the operation $\texttt{PTR} \leftarrow \texttt{LINK(PTR)}$ effectively moves the leftmost node to the right in the diagram $(1)$, and this is quite easy to understand if the list is regarded as a circle instead of as a straight line with connected ends.

The alert reader will observe that we have made a serious mistake in operations (a), (b), and (c). What is it? *Answer:* We have forgotten to consider the possibility of an *empty* list. If, for example, operation (c) is applied five times to the list $(1)$, we will have `PTR` pointing to a node in the `AVAIL` list, and this can lead to serious difficulties; for example, imagine applying operation (c) once more! If we take the position that `PTR` will equal $\Lambda$ in the case of an empty list, we could remedy the operations by inserting the additional instructions "if $\texttt{PTR} = \Lambda$, then $\texttt{PTR} \leftarrow \texttt{LINK(P)} \leftarrow \texttt{P}$; otherwise $\dots$" after "$\texttt{INFO(P)} \leftarrow \texttt{Y}$" in (a); preceding (c) by the test "if $\texttt{PTR} = \Lambda$, then `UNDERFLOW`"; and following (c) by "if $\texttt{PTR} = \texttt{P}$, then $\texttt{PTR} \leftarrow \Lambda$".

Notice that operations (a), (b), and (c) give us the actions of an output-restricted deque, in the sense of Section 2.2.1. Therefore we find in particular that a circular list can be used as either a stack or a queue. Operations (a) and (c) combined give us a stack; operations (b) and (c) give us a queue. These operations are only slightly less direct than their counterparts in the previous section, where we saw that operations (a), (b), and (c) can be performed on linear lists using two pointers `F` and `R`.

Other important operations become efficient with circular lists. For example, it is very convenient to "erase" a list, that is, to put an entire circular list onto the `AVAIL` stack at once:

$$\text{If } \texttt{PTR} \ne \Lambda\text{, then } \texttt{AVAIL} \leftrightarrow \texttt{LINK(PTR)}. \tag{2}$$

[Recall that the "$\leftrightarrow$" operation denotes interchange: $\texttt{P} \leftarrow \texttt{AVAIL}$, $\texttt{AVAIL} \leftarrow \texttt{LINK(PTR)}$, $\texttt{LINK(PTR)} \leftarrow \texttt{P}$.] Operation $(2)$ is clearly valid if `PTR` points *anywhere* in the circular list. Afterwards we should of course set $\texttt{PTR} \leftarrow \Lambda$.

Using a similar technique, if $\texttt{PTR}_1$ and $\texttt{PTR}_2$ point to disjoint circular lists $\texttt{L}_1$ and $\texttt{L}_2$, respectively, we can insert the entire list $\texttt{L}_2$ at the right of $\texttt{L}_1$:

$$\begin{aligned}
&\text{If } \texttt{PTR}_2 \ne \Lambda\text{, then} \\
&\qquad\bigl(\text{if } \texttt{PTR}_1 \ne \Lambda\text{, then } \texttt{LINK(PTR}_1\texttt{)} \leftrightarrow \texttt{LINK(PTR}_2\texttt{)}; \\
&\qquad\;\text{set } \texttt{PTR}_1 \leftarrow \texttt{PTR}_2,\; \texttt{PTR}_2 \leftarrow \Lambda\bigr).
\end{aligned} \tag{3}$$

Splitting one circular list into two, in various ways, is another simple operation that can be done. These operations correspond to the concatenation and deconcatenation of strings.

Thus we see that a circular list can be used not only to represent inherently circular structures, but also to represent linear structures; a circular list with one pointer to the rear node is essentially equivalent to a straight linear list with two pointers to the front and rear. The natural question to ask, in connection with this observation, is "How do we find the end of the list, when there is circular symmetry?" There is no $\Lambda$ link to signal the end! The answer is that when we

<!-- [Vol. 1 | Book Page 275 | PDF Page 291] -->

are operating on an entire list, moving from one node to the next, we should stop when we get back to our starting place (assuming, of course, that the starting place is still present in the list).

An alternative solution to the problem just posed is to put a special, recognizable node into each circular list, as a convenient stopping place. This special node is called the *list head*, and in applications we often find it is quite convenient to insist that every circular list have exactly one node that is its list head. One advantage is that the circular list will then never be empty. With a list head, diagram $(1)$ becomes

![Circular list with list head (4)](../../assets/vol1/eq_02_2_4_04_circular_list_head.png)

References to lists like $(4)$ are usually made via the list head, which is often in a fixed memory location. The disadvantage of list heads is that we don't have a pointer to the right end, so we must sacrifice operation (b) stated above.

Diagram $(4)$ may be compared with 2.2.3–$(1)$ at the beginning of the previous section, in which the link associated with "item 5" now points to `LOC(FIRST)` instead of to $\Lambda$; the variable `FIRST` is now thought of as a link within a node, namely the link that is in `NODE(LOC(FIRST))`. The principal difference between $(4)$ and 2.2.3–$(1)$ is that $(4)$ makes it possible (though not necessarily efficient) to get to any point of the list from any other point.

As an example of the use of circular lists, we will discuss *arithmetic on polynomials* in the variables $x$, $y$, and $z$, with integer coefficients. There are many problems in which a scientist wants to manipulate polynomials instead of just numbers; we are thinking of operations like the multiplication of

$$(x^4 + 2x^3 y + 3x^2 y^2 + 4xy^3 + 5y^4) \qquad\text{by}\qquad (x^2 - 2xy + y^2)$$

to get

$$(x^6 - 6xy^5 + 5y^6).$$

Linked allocation is a natural tool for this purpose, since polynomials can grow to unpredictable sizes and we may want to represent many polynomials in memory at the same time.

We will consider here the two operations of addition and multiplication. Let us suppose that a polynomial is represented as a list in which each node stands for one nonzero term, and has the two-word form

$$\begin{array}{|c|c|c|c|c|}
\hline
\multicolumn{5}{|c|}{\texttt{COEF}} \\
\hline
\pm & \texttt{A} & \texttt{B} & \texttt{C} & \texttt{LINK} \\
\hline
\end{array}\,. \tag{5}$$

Here `COEF` is the coefficient of the term in $x^{\texttt{A}} y^{\texttt{B}} z^{\texttt{C}}$. We will assume that the coefficients and exponents will always lie in the range allowed by this format, and that it is not necessary to check the ranges during our calculations. The notation `ABC` will be used to stand for the $\pm\,\texttt{A}\,\texttt{B}\,\texttt{C}$ fields of the node $(5)$, treated as a single unit. The sign of `ABC`, namely the sign of the second word in $(5)$, will always be

<!-- [Vol. 1 | Book Page 276 | PDF Page 292] -->

plus, except that there is a *special node* at the end of every polynomial that has $\texttt{ABC} = -1$ and $\texttt{COEF} = 0$. This special node is a great convenience, analogous to our discussion of a list head above, because it provides a convenient sentinel and it avoids the problem of an empty list (corresponding to the polynomial $0$). The nodes of the list always appear in *decreasing order* of the `ABC` field, if we follow the direction of the links, except that the special node (which has $\texttt{ABC} = -1$) links to the largest value of `ABC`. For example, the polynomial $x^6 - 6xy^5 + 5y^6$ would be represented thus:

![Polynomial list representation](../../assets/vol1/diag_02_2_4_poly_example.png)

**Algorithm A** (*Addition of polynomials*). This algorithm adds $\text{polynomial(P)}$ to $\text{polynomial(Q)}$, assuming that `P` and `Q` are pointer variables pointing to polynomials having the form above. The list `P` will be unchanged; the list `Q` will retain the sum. Pointer variables `P` and `Q` return to their starting points at the conclusion of this algorithm; auxiliary pointer variables `Q1` and `Q2` are also used.

- **A1.** [Initialize.] Set $\texttt{P} \leftarrow \texttt{LINK(P)}$, $\texttt{Q1} \leftarrow \texttt{Q}$, $\texttt{Q} \leftarrow \texttt{LINK(Q)}$. (Now both `P` and `Q` point to the leading terms of their polynomials. Throughout most of this algorithm the variable `Q1` will be one step behind `Q`, in the sense that $\texttt{Q} = \texttt{LINK(Q1)}$.)
- **A2.** [$\texttt{ABC(P)} : \texttt{ABC(Q)}$.] If $\texttt{ABC(P)} < \texttt{ABC(Q)}$, set $\texttt{Q1} \leftarrow \texttt{Q}$ and $\texttt{Q} \leftarrow \texttt{LINK(Q)}$ and repeat this step. If $\texttt{ABC(P)} = \texttt{ABC(Q)}$, go to step A3. If $\texttt{ABC(P)} > \texttt{ABC(Q)}$, go to step A5.
- **A3.** [Add coefficients.] (We've found terms with equal exponents.) If $\texttt{ABC(P)} < 0$, the algorithm terminates. Otherwise set $\texttt{COEF(Q)} \leftarrow \texttt{COEF(Q)} + \texttt{COEF(P)}$. Now if $\texttt{COEF(Q)} = 0$, go to A4; otherwise, set $\texttt{P} \leftarrow \texttt{LINK(P)}$, $\texttt{Q1} \leftarrow \texttt{Q}$, $\texttt{Q} \leftarrow \texttt{LINK(Q)}$, and go to A2. (Curiously the latter operations are identical to step A1.)
- **A4.** [Delete zero term.] Set $\texttt{Q2} \leftarrow \texttt{Q}$, $\texttt{LINK(Q1)} \leftarrow \texttt{Q} \leftarrow \texttt{LINK(Q)}$, and $\texttt{AVAIL} \Leftarrow \texttt{Q2}$. (A zero term created in step A3 has been removed from $\text{polynomial(Q)}$.) Set $\texttt{P} \leftarrow \texttt{LINK(P)}$ and go back to A2.
- **A5.** [Insert new term.] ($\text{Polynomial(P)}$ contains a term that is not present in $\text{polynomial(Q)}$, so we insert it in $\text{polynomial(Q)}$.) Set $\texttt{Q2} \Leftarrow \texttt{AVAIL}$, $\texttt{COEF(Q2)} \leftarrow \texttt{COEF(P)}$, $\texttt{ABC(Q2)} \leftarrow \texttt{ABC(P)}$, $\texttt{LINK(Q2)} \leftarrow \texttt{Q}$, $\texttt{LINK(Q1)} \leftarrow \texttt{Q2}$, $\texttt{Q1} \leftarrow \texttt{Q2}$, $\texttt{P} \leftarrow \texttt{LINK(P)}$, and return to step A2. $\blacksquare$

One of the most noteworthy features of Algorithm A is the manner in which the pointer variable `Q1` follows the pointer `Q` around the list. This is very typical of list processing algorithms, and we will see a dozen more algorithms with the same characteristic. Can the reader see why this idea was used in Algorithm A?

A reader who has little prior experience with linked lists will find it very instructive to study Algorithm A carefully; as a test case, try adding $x + y + z$ to $x^2 - 2y - z$.

<!-- [Vol. 1 | Book Page 277 | PDF Page 293] -->

Given Algorithm A, the multiplication operation is surprisingly easy:

**Algorithm M** (*Multiplication of polynomials*). This algorithm, analogous to Algorithm A, replaces $\text{polynomial(Q)}$ by

$$\text{polynomial(Q)} + \text{polynomial(M)} \times \text{polynomial(P)}.$$

- **M1.** [Next multiplier.] Set $\texttt{M} \leftarrow \texttt{LINK(M)}$. If $\texttt{ABC(M)} < 0$, the algorithm terminates.
- **M2.** [Multiply cycle.] Perform Algorithm A, except that wherever the notation "$\texttt{ABC(P)}$" appears in that algorithm, replace it by "if $\texttt{ABC(P)} < 0$ then $-1$, otherwise $\texttt{ABC(P)} + \texttt{ABC(M)}$"; wherever "$\texttt{COEF(P)}$" appears in that algorithm replace it by "$\texttt{COEF(P)} \times \texttt{COEF(M)}$". Then go back to step M1. $\blacksquare$

The programming of Algorithm A in `MIX` language shows again the ease with which linked lists are manipulated in a computer. In the following code we assume that `OVERFLOW` is a subroutine that either terminates the program (due to lack of memory space) or finds further available space and exits to $\text{rJ} - 2$.

**Program A** (*Addition of polynomials*). This is a subroutine written so that it can be used in conjunction with a multiplication subroutine (see exercise 15).

$$\begin{array}{ll}
\text{Calling sequence:} & \texttt{JMP ADD} \\
\text{Entry conditions:} & \text{rI1} = \texttt{P},\; \text{rI2} = \texttt{Q}. \\
\text{Exit conditions:} & \text{polynomial(Q) has been replaced by } \text{polynomial(Q)} + \text{poly-} \\
& \text{nomial(P); rI1 and rI2 are unchanged; all other registers have} \\
& \text{undefined contents.}
\end{array}$$

In the coding below, $\texttt{P} \equiv \text{rI1}$, $\texttt{Q} \equiv \text{rI2}$, $\texttt{Q1} \equiv \text{rI3}$, and $\texttt{Q2} \equiv \text{rI6}$, in the notation of Algorithm A.

```mixal
01 LINK EQU  4:5                  Definition of LINK field
02 ABC  EQU  0:3                  Definition of ABC field
03 ADD  STJ  3F             1     Entrance to subroutine
04 1H   ENT3 0,2            1+m'' A1. Initialize. Set Q1 <- Q.
05      LD2  1,3(LINK)      1+m'' Q <- LINK(Q1).
06 0H   LD1  1,1(LINK)      1+p   P <- LINK(P).
07 SW1  LDA  1,1            1+p   rA(0:3) <- ABC(P).
08 2H   CMPA 1,2(ABC)       x     A2. ABC(P):ABC(Q).
09      JE   3F             x     If equal, go to A3.
10      JG   5F             p'+q' If greater, go to A5.
11      ENT3 0,2            q'    If less, set Q1 <- Q.
12      LD2  1,3(LINK)      q'    Q <- LINK(Q1).
13      JMP  2B             q'    Repeat.
14 3H   JAN  *              m+1   A3. Add coefficients.
15 SW2  LDA  0,1            m     COEF(P)
16      ADD  0,2            m       + COEF(Q)
17      STA  0,2            m       -> COEF(Q).
18      JANZ 1B             m     Jump if nonzero.
```

<!-- [Vol. 1 | Book Page 278 | PDF Page 294] -->

```mixal
19      ENT6 0,2            m'    A4. Delete zero term. Q2 <- Q.
20      LD2  1,2(LINK)      m'    Q <- LINK(Q).
21      LDX  AVAIL          m'    \
22      STX  1,6(LINK)      m'     | AVAIL <= Q2.
23      ST6  AVAIL          m'    /
24      ST2  1,3(LINK)      m'    LINK(Q1) <- Q.
25      JMP  0B             m'    Go to advance P.
26 5H   LD6  AVAIL          p'    \ A5. Insert new term.
27      J6Z  OVERFLOW       p'     |
28      LDX  1,6(LINK)      p'     | Q2 <= AVAIL.
29      STX  AVAIL          p'    /
30      STA  1,6            p'    ABC(Q2) <- ABC(P).
31 SW3  LDA  0,1            p'    rA <- COEF(P).
32      STA  0,6            p'    COEF(Q2) <- rA.
33      ST2  1,6(LINK)      p'    LINK(Q2) <- Q.
34      ST6  1,3(LINK)      p'    LINK(Q1) <- Q2.
35      ENT3 0,6            p'    Q1 <- Q2.
36      JMP  0B             p'    Go to advance P.  _
```

Note that Algorithm A traverses each of the two lists just once; it is not necessary to loop around several times. Using Kirchhoff's law, we find that an analysis of the instruction counts presents no difficulties; the execution time depends on four quantities

$$\begin{aligned}
m' &= \text{number of matching terms that cancel with each other;} \\
m'' &= \text{number of matching terms that do not cancel;} \\
p' &= \text{number of unmatched terms in polynomial(P);} \\
q' &= \text{number of unmatched terms in polynomial(Q).}
\end{aligned}$$

The analysis given with Program A uses the abbreviations

$$m = m' + m'', \qquad p = m + p', \qquad q = m + q', \qquad x = 1 + m + p' + q';$$

the running time for `MIX` is $(27m' + 18m'' + 27p' + 8q' + 13)u$. The total number of nodes in the storage pool needed during the execution of the algorithm is at least $2 + p + q$, and at most $2 + p + q + p'$.

---

#### EXERCISES

**1.** $[21]$ The text suggests at the beginning of this section that an empty circular list could be represented by $\texttt{PTR} = \Lambda$. It might be more consistent with the philosophy of circular lists to have $\texttt{PTR} = \texttt{LOC(PTR)}$ indicate an empty list. Does this convention facilitate operations (a), (b), or (c) described at the beginning of this section?

**2.** $[20]$ Draw "before and after" diagrams illustrating the effect of the concatenation operation $(3)$, assuming that $\texttt{PTR}_1$ and $\texttt{PTR}_2$ are $\ne \Lambda$.

**► 3.** $[20]$ What does operation $(3)$ do if $\texttt{PTR}_1$ and $\texttt{PTR}_2$ are both pointing to nodes in the *same* circular list?

**4.** $[20]$ State insertion and deletion operations that give the effect of a *stack*, using representation $(4)$.

<!-- [Vol. 1 | Book Page 279 | PDF Page 295] -->

![Fig. 10. Addition of polynomials.](../../assets/vol1/fig_02_10_addition_of_polynomials.png)

**► 5.** $[21]$ Design an algorithm that takes a circular list such as $(1)$ and reverses the direction of all the arrows.

**6.** $[18]$ Give diagrams of the list representation for the polynomials (a) $xz - 3$; (b) $0$.

**7.** $[10]$ Why is it useful to assume that the `ABC` fields of a polynomial list appear in decreasing order?

**► 8.** $[10]$ Why is it useful to have `Q1` trailing one step behind `Q` in Algorithm A?

**► 9.** $[23]$ Would Algorithm A work properly if $\texttt{P} = \texttt{Q}$ (i.e., both pointer variables point at the same polynomial)? Would Algorithm M work properly if $\texttt{P} = \texttt{M}$, if $\texttt{P} = \texttt{Q}$, or if $\texttt{M} = \texttt{Q}$?

**► 10.** $[20]$ The algorithms in this section assume that we are using three variables $x$, $y$, and $z$ in the polynomials, and that their exponents individually never exceed $b - 1$ (where $b$ is the byte size in `MIX`'s case). Suppose instead that we want to do addition and multiplication of polynomials in only one variable, $x$, and to let its exponent take on values up to $b^3 - 1$. What changes should be made to Algorithms A and M?

**11.** $[24]$ (The purpose of this exercise and many of those following is to create a package of subroutines useful for polynomial arithmetic, in conjunction with Program A.) Since Algorithms A and M change the value of $\text{polynomial(Q)}$, it is sometimes desirable to have a subroutine that makes a copy of a given polynomial. Write a `MIX` subroutine with the following specifications:

$$\begin{array}{ll}
\text{Calling sequence:} & \texttt{JMP COPY} \\
\text{Entry conditions:} & \text{rI1} = \texttt{P} \\
\text{Exit conditions:} & \text{rI2 points to a newly created polynomial equal to polynomial(P);} \\
& \text{rI1 is unchanged; other registers are undefined.}
\end{array}$$

**12.** $[21]$ Compare the running time of the program in exercise 11 with that of Algorithm A when $\text{polynomial(Q)} = 0$.

**13.** $[20]$ Write a `MIX` subroutine with the following specifications:

$$\begin{array}{ll}
\text{Calling sequence:} & \texttt{JMP ERASE} \\
\text{Entry conditions:} & \text{rI1} = \texttt{P} \\
\text{Exit conditions:} & \text{polynomial(P) has been added to the \texttt{AVAIL} list; all register contents} \\
& \text{are undefined.}
\end{array}$$

[*Note:* This subroutine can be used in conjunction with the subroutine of exercise 11 in the sequence "`LD1 Q; JMP ERASE; LD1 P; JMP COPY; ST2 Q`" to achieve the effect "$\text{polynomial(Q)} \leftarrow \text{polynomial(P)}$".]

<!-- [Vol. 1 | Book Page 280 | PDF Page 296] -->

**14.** $[22]$ Write a `MIX` subroutine with the following specifications:

$$\begin{array}{ll}
\text{Calling sequence:} & \texttt{JMP ZERO} \\
\text{Entry conditions:} & \text{None} \\
\text{Exit conditions:} & \text{rI2 points to a newly created polynomial equal to } 0\text{; other register} \\
& \text{contents are undefined.}
\end{array}$$

**15.** $[24]$ Write a `MIX` subroutine to perform Algorithm M, having the following specifications:

$$\begin{array}{ll}
\text{Calling sequence:} & \texttt{JMP MULT} \\
\text{Entry conditions:} & \text{rI1} = \texttt{P},\; \text{rI2} = \texttt{Q},\; \text{rI4} = \texttt{M}. \\
\text{Exit conditions:} & \text{polynomial(Q)} \leftarrow \text{polynomial(Q)} + \text{polynomial(M)} \times \text{polynomial(P)}; \\
& \text{rI1, rI2, rI4 are unchanged; other registers undefined.}
\end{array}$$

(*Note:* Use Program A as a subroutine, changing the settings of `SW1`, `SW2`, and `SW3`.)

**16.** $[M28]$ Estimate the running time of the subroutine in exercise 15 in terms of some relevant parameters.

**► 17.** $[22]$ What advantage is there in representing polynomials with a circular list as in this section, instead of with a straight linear linked list terminated by $\Lambda$ as in the previous section?

**► 18.** $[25]$ Devise a way to represent circular lists inside a computer in such a way that the list can be traversed efficiently in both directions, yet only one link field is used per node. [*Hint:* If we are given two pointers, to two successive nodes $x_{i-1}$ and $x_i$, it should be possible to locate both $x_{i+1}$ and $x_{i-2}$.]
