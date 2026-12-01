<!-- [Vol. 1 | Book Page 164 | PDF Page 180] -->

### 1.3.3. Applications to Permutations

In this section we shall give several more examples of `MIX` programs, and at the same time introduce some important properties of permutations. These investigations will also bring out some interesting aspects of computer programming in general.

Permutations were discussed earlier in Section 1.2.5; we treated the permutation $c\,d\,f\,b\,e\,a$ as an *arrangement* of the six objects $a$, $b$, $c$, $d$, $e$, $f$ in a straight line. Another viewpoint is also possible: We may think of a permutation as a *rearrangement* or renaming of the objects. With this interpretation it is customary to use a two-line notation, for example,

$$\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix}, \tag{1}$$

to mean "$a$ becomes $c$, $b$ becomes $d$, $c$ becomes $f$, $d$ becomes $b$, $e$ becomes $e$, $f$ becomes $a$." Considered as a rearrangement, this means that object $c$ moves to the place formerly occupied by object $a$; considered as a renaming, it means that object $a$ is renamed $c$. The two-line notation is unaffected by changes in the order of the columns; for example, the permutation $(1)$ could also be written

$$\begin{pmatrix} c & d & f & b & a & e \\ f & b & a & d & c & e \end{pmatrix}$$

and in $718$ other ways.

A *cycle notation* is often used in connection with this interpretation. Permutation $(1)$ could be written

$$(a\,c\,f)(b\,d), \tag{2}$$

again meaning "$a$ becomes $c$, $c$ becomes $f$, $f$ becomes $a$, $b$ becomes $d$, $d$ becomes $b$." A cycle $(x_1\,x_2\,\dots\,x_n)$ means "$x_1$ becomes $x_2$, $\dots$, $x_{n-1}$ becomes $x_n$, $x_n$ becomes $x_1$." Since $e$ is fixed under the permutation, it does not appear in the cycle notation; that is, singleton cycles like "$(e)$" are conventionally not written. If a permutation fixes *all* elements, so that there are only singleton cycles present, it is called the *identity permutation*, and we denote it by "$()$".

The cycle notation is not unique. For example,

$$(b\,d)\,(a\,c\,f), \qquad (c\,f\,a)\,(b\,d), \qquad (d\,b)\,(f\,a\,c), \tag{3}$$

etc., are all equivalent to $(2)$. However, "$(a\,f\,c)\,(b\,d)$" is not the same, since it says that $a$ goes to $f$.

It is easy to see why the cycle notation is always possible. Starting with any element $x_1$, the permutation takes $x_1$ into $x_2$, say, and $x_2$ into $x_3$, etc., until finally (since there are only finitely many elements) we get to some element $x_{n+1}$ that has already appeared among $x_1, \dots, x_n$. Now $x_{n+1}$ must equal $x_1$. For if it were equal to, say, $x_3$, we already know that $x_2$ goes into $x_3$; but by assumption, $x_n \ne x_2$ goes to $x_{n+1}$. So $x_{n+1} = x_1$, and we have a cycle $(x_1\,x_2\,\dots\,x_n)$ as part of our permutation, for some $n \ge 1$. If this does not account for the entire permutation, we can find another element $y_1$ and get another cycle $(y_1\,y_2\,\dots\,y_m)$

<!-- [Vol. 1 | Book Page 165 | PDF Page 181] -->

in the same way. None of the $y$'s can equal any of the $x$'s, since $x_i = y_j$ implies that $x_{i+1} = y_{j+1}$, etc., and we would ultimately find $x_k = y_1$ for some $k$, contradicting the choice of $y_1$. All cycles will eventually be found.

One application of these concepts to programming comes up whenever some set of $n$ objects is to be put into a different order. If we want to rearrange the objects without moving them elsewhere, we must essentially follow the cycle structure. For example, to do the rearrangement $(1)$, namely to set

$$(a, b, c, d, e, f) \leftarrow (c, d, f, b, e, a),$$

we would essentially follow the cycle structure $(2)$ and successively set

$$t \leftarrow a, \quad a \leftarrow c, \quad c \leftarrow f, \quad f \leftarrow t; \quad t \leftarrow b, \quad b \leftarrow d, \quad d \leftarrow t.$$

It is frequently useful to realize that any such transformation takes place in disjoint cycles.

**Products of permutations.** We can multiply two permutations together, with the understanding that multiplication means the application of one permutation after the other. For example, if permutation $(1)$ is followed by the permutation

$$\begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix},$$

we have $a$ becomes $c$, which then becomes $c$; $b$ becomes $d$, which becomes $a$; etc.:

$$\begin{aligned}
\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \times \begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix} \\
&= \begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \times \begin{pmatrix} c & d & f & b & e & a \\ c & a & e & d & f & b \end{pmatrix} \\
&= \begin{pmatrix} a & b & c & d & e & f \\ c & a & e & d & f & b \end{pmatrix}.
\end{aligned} \tag{4}$$

It should be clear that multiplication of permutations is not commutative; in other words, $\pi_1 \times \pi_2$ is not necessarily equal to $\pi_2 \times \pi_1$ when $\pi_1$ and $\pi_2$ are permutations. The reader may verify that the product in $(4)$ gives a different result if the two factors are interchanged (see exercise 3).

Some people multiply permutations from right to left rather than the somewhat more natural left-to-right order shown in $(4)$. In fact, mathematicians are divided into two camps in this regard; should the result of applying transformation $T_1$, then $T_2$, be denoted by $T_1 T_2$ or by $T_2 T_1$? Here we use $T_1 T_2$.

Equation $(4)$ would be written as follows, using the cycle notation:

$$(a\,c\,f)\,(b\,d)\,(a\,b\,d)\,(e\,f) = (a\,c\,e\,f\,b). \tag{5}$$

Note that the multiplication sign "$\times$" is conventionally dropped; this does not conflict with the cycle notation since it is easy to see that the permutation $(a\,c\,f)(b\,d)$ is really the product of the permutations $(a\,c\,f)$ and $(b\,d)$.

<!-- [Vol. 1 | Book Page 166 | PDF Page 182] -->

Multiplication of permutations can be done directly in terms of the cycle notation. For example, to compute the product of several permutations

$$(a\,c\,f\,g)\,(b\,c\,d)\,(a\,e\,d)\,(f\,a\,d\,e)(b\,g\,f\,a\,e), \tag{6}$$

we find (proceeding from left to right) that "$a$ goes to $c$, then $c$ goes to $d$, then $d$ goes to $a$, then $a$ goes to $d$, then $d$ is unchanged"; so the net result is that $a$ goes to $d$ under $(6)$, and we write down "$(a\,d$" as the partial answer. Now we consider the effect on $d$: "$d$ goes to $b$ goes to $g$"; we have the partial result "$(a\,d\,g$". Considering $g$, we find that "$g$ goes to $a$, to $e$, to $f$, to $a$", and so the first cycle is closed: "$(a\,d\,g)$". Now we pick a new element that hasn't appeared yet, say $c$; we find that $c$ goes to $e$, and the reader may verify that ultimately the answer "$(a\,d\,g)(c\,e\,b)$" is obtained for $(6)$.

Let us now try to do this process by computer. The following algorithm formalizes the method described in the preceding paragraph, in a way that is amenable to machine calculation.

![Fig. 20. Algorithm A for multiplying permutations.](../../assets/vol1/fig_01_03_03_20.png)

**Algorithm A** (*Multiply permutations in cycle form*). This algorithm takes a product of cycles, such as $(6)$, and computes the resulting permutation in the form of a product of disjoint cycles. For simplicity, the removal of singleton cycles is not described here; that would be a fairly simple extension of the algorithm. As this algorithm is performed, we successively "tag" the elements of the input formula; that is, we mark somehow those symbols of the input formula that have been processed.

- **A1.** [First pass.] Tag all left parentheses, and replace each right parenthesis by a tagged copy of the element that follows its matching left parenthesis. (See the example in Table 1.)
- **A2.** [Open.] Searching from left to right, find the first untagged element of the input. (If all elements are tagged, the algorithm terminates.) Set `START` equal to it; output a left parenthesis; output the element; and tag it.
- **A3.** [See `CURRENT`.] Set `CURRENT` equal to the next element of the formula.
- **A4.** [Scan formula.] Proceed to the right until either reaching the end of the formula, or finding an element equal to `CURRENT`; in the latter case, tag it and go back to step A3.

<!-- [Vol. 1 | Book Page 167 | PDF Page 183] -->

**Table 1**
ALGORITHM A APPLIED TO $(6)$

| After step | `START` | `CURRENT` | $( \ a \ c \ f \ g \ a \ ( \ b \ c \ d \ b \ ( \ a \ e \ d \ a \ ( \ f \ a \ d \ e \ f \ ( \ b \ g \ f \ a \ e \ b$ | Output |
| :--- | :---: | :---: | :--- | :---: |
| A1 | | | $\color{gray}{(}\ \color{black}{a\ c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| A2 | $a$ | | $\color{gray}{(}\ \color{gray}{a}\vert\color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | $(a$ |
| A3 | $a$ | $c$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c}\vert\color{black}{f\ g}\ \color{gray}{a\ (}\ \color{black}{b\ c\ d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| A4 | $a$ | $c$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\vert\color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e\ d}\ \color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A4 | $a$ | $d$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d}\vert\color{gray}{a\ (}\ \color{black}{f\ a\ d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A4 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\vert\color{black}{d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}$ | |
| $\cdots$ | | | | |
| A5 | $a$ | $d$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{black}{b}\ \color{gray}{c}\ \color{black}{d}\ \color{gray}{b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\ \color{black}{d\ e}\ \color{gray}{f\ (}\ \color{black}{b\ g\ f\ a\ e}\ \color{gray}{b}\vert$ | $d$ |
| $\cdots$ | | | | |
| A5 | $a$ | $g$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f\ g}\ \color{gray}{a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{black}{a\ e}\ \color{gray}{d\ a\ (}\ \color{black}{f}\ \color{gray}{a}\ \color{black}{d\ e}\ \color{gray}{f\ (}\ \color{gray}{b}\ \color{black}{g\ f\ a\ e}\ \color{gray}{b}\vert$ | $g$ |
| $\cdots$ | | | | |
| A5 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}\vert$ | |
| A6 | $a$ | $a$ | $\color{gray}{(}\ \color{gray}{a}\ \color{black}{c\ f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}\vert$ | $)$ |
| $\cdots$ | | | | |
| A2 | $c$ | $a$ | $\color{gray}{(}\ \color{gray}{a\ c}\vert\color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a}\ \color{black}{d}\ \color{gray}{e\ f\ (}\ \color{gray}{b\ g\ f}\ \color{black}{a\ e}\ \color{gray}{b}$ | $(c$ |
| $\cdots$ | | | | |
| A5 | $c$ | $e$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a}\ \color{black}{e}\ \color{gray}{d\ a\ (}\ \color{gray}{f\ a\ d}\ \color{black}{e}\ \color{gray}{f\ (}\ \color{gray}{b\ g\ f\ a}\ \color{black}{e}\ \color{gray}{b}\vert$ | $e$ |
| $\cdots$ | | | | |
| A5 | $c$ | $b$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $b$ |
| $\cdots$ | | | | |
| A6 | $c$ | $c$ | $\color{gray}{(}\ \color{gray}{a\ c}\ \color{black}{f}\ \color{gray}{g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $)$ |
| $\cdots$ | | | | |
| A6 | $f$ | $f$ | $\color{gray}{(}\ \color{gray}{a\ c\ f\ g\ a\ (}\ \color{gray}{b\ c\ d\ b\ (}\ \color{gray}{a\ e\ d\ a\ (}\ \color{gray}{f\ a\ d\ e\ f\ (}\ \color{gray}{b\ g\ f\ a\ e\ b}\vert$ | $(f)$ |

Here $\vert$ represents a cursor following the element just scanned; tagged elements are light gray.

- **A5.** [`CURRENT` = `START`?] If $\text{`CURRENT`} \ne \text{`START`}$, output `CURRENT` and go back to step A4 starting again at the left of the formula (thereby continuing the development of a cycle in the output).
- **A6.** [Close.] (A complete cycle in the output has been found.) Output a right parenthesis, and go back to step A2. $\blacksquare$

For example, consider formula $(6)$; Table 1 shows successive stages in its processing. The first line of that table shows the formula after right parentheses have been replaced by the leading element of the corresponding cycle; succeeding lines show the progress that is made as more and more elements are tagged. A cursor shows the current point of interest in the formula. The output is "$(a\,d\,g)(c\,e\,b)(f)$"; notice that singleton cycles will appear in the output.

**A `MIX` program.** To implement this algorithm for `MIX`, the "tagging" can be done by using the sign of a word. Suppose our input is punched onto cards in the following format: An 80-column card is divided into 16 five-character fields. Each field is either (a) "`␣␣␣␣(`", representing the left parenthesis beginning a cycle; (b) "`)␣␣␣␣`", representing the right parenthesis ending a cycle; (c) "`␣␣␣␣␣`", all blanks, which may be inserted anywhere to fill space; or (d) anything else, representing an element to be permuted. The last card of the input is recognized by having columns 76–80 equal to "`␣␣␣␣=`". For example, $(6)$ might be punched

<!-- [Vol. 1 | Book Page 168 | PDF Page 184] -->

on two cards as follows:

```text
    (    A    C    F    G )         (    B    C    D )         (    A    E    D )
    (    F    A    D    E )         (    B    G    F    A    E )                    =
```

The output of our program will consist of a verbatim copy of the input, followed by the answer in essentially the same format.

**Program A** (*Multiply permutations in cycle form*). This program implements Algorithm A, and it also includes provision for input, output, and the removing of singleton cycles.

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `MAXWDS` | `EQU` | `1200` | | Maximum length of input |
| *02* | `PERM` | `ORIG` | `*+MAXWDS` | | The input permutation |
| *03* | `ANS` | `ORIG` | `*+MAXWDS` | | Place for answer |
| *04* | `OUTBUF` | `ORIG` | `*+24` | | Place for printing |
| *05* | `CARDS` | `EQU` | `16` | | Unit number for card reader |
| *06* | `PRINTER` | `EQU` | `18` | | Unit number for printer |
| *07* | `BEGIN` | `IN` | `PERM(CARDS)` | | Read first card. |
| *08* | | `ENT2` | `0` | | |
| *09* | | `LDA` | `EQUALS` | | |
| *10* | `1H` | `JBUS` | `*(CARDS)` | | Wait for cycle complete. |
| *11* | | `CMPA` | `PERM+15,2` | | |
| *12* | | `JE` | `*+2` | | Is it the last card? |
| *13* | | `IN` | `PERM+16,2(CARDS)` | | No, read another. |
| *14* | | `ENT1` | `OUTBUF` | | |
| *15* | | `JBUS` | `*(PRINTER)` | | Print a copy of |
| *16* | | `MOVE` | `PERM,2(16)` | | $\quad$ the input card. |
| *17* | | `OUT` | `OUTBUF(PRINTER)` | | |
| *18* | | `JE` | `1F` | | |
| *19* | | `INC2` | `16` | | |
| *20* | | `CMP2` | `=MAXWDS-16=` | | |
| *21* | | `JLE` | `1B` | | Repeat until input is complete. |
| *22* | | `HLT` | `666` | | Too much input! |
| *23* | `1H` | `INC2` | `15` | $1$ | At this point, $\text{rI2}$ words of |
| *24* | | `ST2` | `SIZE` | $1$ | $\quad$ input are in `PERM`, $\text{`PERM`} + 1, \dots$ |
| *25* | | `ENT3` | `0` | $1$ | *A1. First pass.* |
| *26* | `2H` | `LDAN` | `PERM,3` | $A$ | Get next element of input. |
| *27* | | `CMPA` | `LPREN(1:5)` | $A$ | Is it "`(`"? |
| *28* | | `JNE` | `1F` | $A$ | |
| *29* | | `STA` | `PERM,3` | $B$ | If so, tag it. |
| *30* | | `INC3` | `1` | $B$ | Put the next nonblank element |
| *31* | | `LDXN` | `PERM,3` | $B$ | $\quad$ in $\text{rX}$. |
| *32* | | `JXZ` | `*-2` | $B$ | |
| *33* | `1H` | `CMPA` | `RPREN(1:5)` | $C$ | |
| *34* | | `JNE` | `*+2` | $C$ | |
| *35* | | `STX` | `PERM,3` | $D$ | Replace "`)`" by tagged $\text{rX}$. |
| *36* | | `INC3` | `1` | $C$ | |
| *37* | | `CMP3` | `SIZE` | $C$ | Have all elements been processed? |
| *38* | | `JL` | `2B` | $C$ | |

<!-- [Vol. 1 | Book Page 169 | PDF Page 185] -->

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *39* | | `LDA` | `LPREN` | $1$ | Prepare for main program. |
| *40* | | `ENT1` | `ANS` | $1$ | $\text{rI1} = \text{place}$ to store next answer |
| *41* | `OPEN` | `ENT3` | `0` | $E$ | *A2. Open.* |
| *42* | `1H` | `LDXN` | `PERM,3` | $F$ | Look for untagged element. |
| *43* | | `JXN` | `GO` | $F$ | |
| *44* | | `INC3` | `1` | $G$ | |
| *45* | | `CMP3` | `SIZE` | $G$ | |
| *46* | | `JL` | `1B` | $G$ | |
| *47* | `*` | | | | All are tagged. Now comes the output. |
| *48* | `DONE` | `CMP1` | `=ANS=` | | |
| *49* | | `JNE` | `*+2` | | Is answer the identity permutation? |
| *50* | | `MOVE` | `LPREN(2)` | | If so, change to "`()`". |
| *51* | | `MOVE` | `=0=` | | Put 23 words of blanks after answer. |
| *52* | | `MOVE` | `-1,1(22)` | | |
| *53* | | `ENT3` | `0` | | |
| *54* | | `OUT` | `ANS,3(PRINTER)` | | |
| *55* | | `INC3` | `24` | | |
| *56* | | `LDX` | `ANS,3` | | Print as many lines as necessary. |
| *57* | | `JXNZ` | `*-3` | | |
| *58* | | `HLT` | | | |
| *59* | `*` | | | | |
| *60* | `LPREN` | `ALF` | `    (` | | Constants used in the program |
| *61* | `RPREN` | `ALF` | `)    ` | | |
| *62* | `EQUALS` | `ALF` | `    =` | | |
| *63* | `*` | | | | |
| *64* | `GO` | `MOVE` | `LPREN` | $H$ | Open a cycle in the output. |
| *65* | | `MOVE` | `PERM,3` | $H$ | |
| *66* | | `STX` | `START` | $H$ | |
| *67* | `SUCC` | `STX` | `PERM,3` | $J$ | Tag an element. |
| *68* | | `INC3` | `1` | $J$ | Move one step to the right. |
| *69* | | `LDXN` | `PERM,3(1:5)` | $J$ | *A3. Set `CURRENT`* (namely $\text{rX}$). |
| *70* | | `JXN` | `1F` | $J$ | Skip past blanks. |
| *71* | | `JMP` | `*-3` | $0$ | |
| *72* | `5H` | `STX` | `0,1` | $Q$ | Output `CURRENT`. |
| *73* | | `INC1` | `1` | $Q$ | |
| *74* | | `ENT3` | `0` | $Q$ | Scan formula again. |
| *75* | `4H` | `CMPX` | `PERM,3(1:5)` | $K$ | *A4. Scan formula.* |
| *76* | | `JE` | `SUCC` | $K$ | $\text{Element} = \text{`CURRENT`}$? |
| *77* | `1H` | `INC3` | `1` | $L$ | Move to right. |
| *78* | | `CMP3` | `SIZE` | $L$ | End of formula? |
| *79* | | `JL` | `4B` | $L$ | |
| *80* | | `CMPX` | `START(1:5)` | $P$ | *A5. `CURRENT` = `START`?* |
| *81* | | `JNE` | `5B` | $P$ | |
| *82* | `CLOSE` | `MOVE` | `RPREN` | $R$ | *A6. Close.* |
| *83* | | `CMPA` | `-3,1` | $R$ | Note: $\text{rA} = \text{"`(`"}$. |
| *84* | | `JNE` | `OPEN` | $R$ | |
| *85* | | `INC1` | `-3` | $S$ | Suppress singleton cycles. |
| *86* | | `JMP` | `OPEN` | $S$ | |
| *87* | | `END` | `BEGIN` | | $\blacksquare$ |

<!-- [Vol. 1 | Book Page 170 | PDF Page 186] -->

This program of approximately 75 instructions is quite a bit longer than the programs of the previous section, and indeed it is longer than most of the programs we will meet in this book. Its length is not formidable, however, since it divides into several small parts that are fairly independent. Lines 07–22 read in the input cards and print a copy of each card; lines 23–38 accomplish step A1 of the algorithm, the preconditioning of the input; lines 39–46 and 64–86 do the main business of Algorithm A; and lines 48–57 output the answer. The reader will find it instructive to study as many of the `MIX` programs given in this book as possible — it is exceedingly important to acquire skill in reading other people's computer programs, yet such training has been sadly neglected in too many computer courses and it has led to some horribly inefficient uses of computing machinery.

**Timing.** The parts of Program A that are not concerned with input-output have been decorated with frequency counts, as we did for Program 1.3.2M; thus, line 30 is supposedly executed $B$ times. For convenience it has been assumed that no blank words appear in the input except at the extreme right end; under this assumption, line 71 is never executed and the jump in line 32 never occurs.

By simple addition the total time to execute the program is

$$(7 + 5A + 6B + 7C + 2D + E + 3F + 4G + 8H + 6J + 3K + 4L + 3P + 4Q + 6R + 2S)u, \tag{7}$$

plus the time for input and output. In order to understand the meaning of formula $(7)$, we need to examine the fifteen unknowns $A$, $B$, $C$, $D$, $E$, $F$, $G$, $H$, $J$, $K$, $L$, $P$, $Q$, $R$, $S$ and we must relate them to pertinent characteristics of the input. We will now illustrate the general principles of attack for problems of this kind.

First we apply "Kirchhoff's first law" of electrical circuit theory: The number of times an instruction is executed must equal the number of times we transfer to that instruction. This seemingly obvious rule often relates several quantities in a nonobvious way. Analyzing the flow of Program A, we get the following equations.

| From lines | We deduce |
| :--- | :--- |
| 26, 38 | $A = 1 + (C - 1)$ |
| 33, 28 | $C = B + (A - B)$ |
| 41, 84, 86 | $E = 1 + R$ |
| 42, 46 | $F = E + (G - 1)$ |
| 64, 43 | $H = F - G$ |
| 67, 70, 76 | $J = H + (K - (L - J))$ |
| 75, 79 | $K = Q + (L - P)$ |
| 82, 72 | $R = P - Q$ |

The equations given by Kirchhoff's law will not all be independent; in the present case, for example, we see that the first and second equations are obviously equivalent. Furthermore, the last equation can be deduced from the others,

<!-- [Vol. 1 | Book Page 171 | PDF Page 187] -->

since the third, fourth, and fifth imply that $H = R$; hence the sixth says that $K = L - R$. At any rate we have already eliminated six of our fifteen unknowns:

$$A = C, \quad E = R + 1, \quad F = R + G, \quad H = R, \quad K = L - R, \quad Q = P - R. \tag{8}$$

Kirchhoff's first law is an effective tool that is analyzed more closely in Section 2.3.4.1.

The next step is to try to match up the variables with important characteristics of the data. We find from lines 24, 25, 30, and 36 that

$$B + C = \text{number of words of input} = 16X - 1, \tag{9}$$

where $X$ is the number of input cards. From line 28,

$$B = \text{number of "`(`" in input} = \text{number of cycles in input.} \tag{10}$$

Similarly, from line 34,

$$D = \text{number of "`)`" in input} = \text{number of cycles in input.} \tag{11}$$

Now $(10)$ and $(11)$ give us a fact that could not be deduced by Kirchhoff's law:

$$B = D. \tag{12}$$

From line 64,

$$H = \text{number of cycles in output (including singletons).} \tag{13}$$

Line 82 says $R$ is equal to this same quantity; the fact that $H = R$ *was* in this case deducible from Kirchhoff's law, since it already appears in $(8)$.

Using the fact that each nonblank word is ultimately tagged, and lines 29, 35, and 67, we find that

$$J = Y - 2B, \tag{14}$$

where $Y$ is the number of nonblank words appearing in the input permutations. From the fact that every *distinct* element appearing in the input permutation is written into the output just once, either at line 65 or line 72, we have

$$P = H + Q = \text{number of distinct elements in input.} \tag{15}$$

(See Eqs. $(8)$.) A moment's reflection makes this clear from line 80 as well. Finally, we see from line 85 that

$$S = \text{number of singleton cycles in output.} \tag{16}$$

Clearly the quantities $B$, $C$, $H$, $J$, $P$, and $S$ that we have now interpreted are essentially independent parameters that may be expected to enter into the timing of Program A.

The results we have obtained so far leave us with only the unknowns $G$ and $L$ to be analyzed. For these we must use a little more ingenuity. The scans of the input that start at lines 41 and 74 always terminate either at line 47 (the last time) or at line 80. During each one of these $P + 1$ loops, the instruction

<!-- [Vol. 1 | Book Page 172 | PDF Page 188] -->

"`INC3 1`" is performed $B + C$ times; this takes place only at lines 44, 68, and 77, so we get the nontrivial relation

$$G + J + L = (B + C)(P + 1) \tag{17}$$

connecting our unknowns $G$ and $L$. Fortunately, the running time $(7)$ is a function of $G + L$ (it involves $\cdots + 3F + 4G \cdots + 3K + 4L + \cdots = \cdots + 7G + \cdots + 7L + \cdots$), so we need not try to analyze the individual quantities $G$ and $L$ any further.

Summing up all these results, we find that the total time exclusive of input-output comes to

$$(112NX + 304X - 2M - Y + 11U + 2V - 11)u; \tag{18}$$

in this formula, new names for the data characteristics have been used as follows:

$$\begin{aligned}
X &= \text{number of cards of input,} \\
Y &= \text{number of nonblank fields in input (excluding final "`=`"),} \\
M &= \text{number of cycles in input,} \\
N &= \text{number of distinct element names in input,} \\
U &= \text{number of cycles in output (including singletons),} \\
V &= \text{number of singleton cycles in output.}
\end{aligned} \tag{19}$$

In this way we have found that analysis of a program like Program A is in many respects like solving an amusing puzzle.

We will show below that, if the output permutation is assumed to be random, the quantities $U$ and $V$ will be $H_N$ and $1$, respectively, on the average.

**Another approach.** Algorithm A multiplies permutations together much as people ordinarily do the same job. Quite often we find that problems to be solved by computer are very similar to problems that have confronted humans for many years; therefore time-honored methods of solution, which have evolved for use by mortals such as we, are also appropriate procedures for computer algorithms.

Just as often, however, we encounter new methods that turn out to be superior for computers, although they are quite unsuitable for human use. The central reason is that a computer "thinks" differently; it has a different kind of memory for facts. An instance of this difference may be seen in our permutation-multiplication problem: Using the algorithm below, a computer can do the multiplication in one sweep over the formula, remembering the entire current state of the permutation as its cycles are being multiplied. The human-oriented Algorithm A scans the formula many times, once for each element of the output, but the new algorithm handles everything in one scan. This is a feat that could not be done reliably by *homo sapiens*.

What is this computer-oriented method for permutation multiplication? Table 2 illustrates the basic idea. The column below each character of the cycle form in that table says what permutation is represented by the partial cycles *to the right*; for example, the fragmentary formula "$\dots\,d\,e)(b\,g\,f\,a\,e)$" represents

<!-- [Vol. 1 | Book Page 173 | PDF Page 189] -->

**Table 2**
MULTIPLYING PERMUTATIONS IN ONE PASS

$$\begin{array}{r@{\quad}*{29}{c}}
\hline
& ( & a & c & f & g & ) & ( & b & c & d & ) & ( & a & e & d & ) & ( & f & a & d & e & ) & ( & b & g & f & a & e & ) \\
a \rightarrow & d & d & a & a & a & a & a & a & a & a & a & a & d & d & d & d & d & e & e & e & e & e & e & e & e & e & e & a & a \\
b \rightarrow & c & c & c & c & c & c & c & g & g & g & g & g & g & g & g & g & g & g & g & g & g & g & g & b & b & b & b & b & b \\
c \rightarrow & e & e & e & d & d & d & d & d & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c & c \\
d \rightarrow & g & g & g & g & g & g & g & ) & ) & ) & d & d & ) & ) & ) & b & b & b & b & b & d & d & d & d & d & d & d & d & d \\
e \rightarrow & b & b & b & b & b & b & b & b & b & b & b & b & b & a & a & a & ) & ) & ) & ) & ) & b & b & ) & ) & ) & ) & ) & e \\
f \rightarrow & f & f & f & f & e & e & e & e & e & e & e & e & e & e & e & e & e & e & a & a & a & a & a & a & a & a & f & f & f \\
g \rightarrow & a & ) & ) & ) & ) & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & f & g & g & g & g \\
\hline
\end{array}$$

the permutation

$$\begin{pmatrix} a & b & c & d & e & f & g \\ e & g & c & b & ? & a & f \end{pmatrix},$$

which appears under the rightmost $d$ of the table.

Inspection of Table 2 shows that it can be created systematically, if we start with the identity permutation on the right and work backward from right to left. The column below letter $x$ differs from the column to its right (which records the previous status) only in row $x$; and the new value in row $x$ is the one that disappeared in the preceding change. More precisely, we have the following algorithm:

**Algorithm B** (*Multiply permutations in cycle form*). This algorithm accomplishes essentially the same result as Algorithm A. Assume that the elements permuted are named $x_1, x_2, \dots, x_n$. We use an auxiliary table $T[1], T[2], \dots, T[n]$; upon termination of this algorithm, $x_i$ goes to $x_j$ under the input permutation if and only if $T[i] = j$.

- **B1.** [Initialize.] Set $T[k] \leftarrow k$ for $1 \le k \le n$. Also, prepare to scan the input from right to left.
- **B2.** [Next element.] Examine the next element of the input (right to left). If the input has been exhausted, the algorithm terminates. If the element is a "`)`", set $Z \leftarrow 0$ and repeat step B2; if it is a "`(`", go to B4. Otherwise the element is $x_i$ for some $i$; go on to B3.
- **B3.** [Change $T[i]$.] Exchange $Z \leftrightarrow T[i]$. If this makes $T[i] = 0$, set $j \leftarrow i$. Return to step B2.
- **B4.** [Change $T[j]$.] Set $T[j] \leftarrow Z$. (At this point, $j$ is the row that shows a "`)`" entry in the notation of Table 2, corresponding to the right parenthesis that matches the left parenthesis just scanned.) Return to step B2. $\blacksquare$

Of course, after this algorithm has been performed, we still must output the contents of table $T$ in cycle form; this is easily done by a "tagging" method, as we shall see below.

<!-- [Vol. 1 | Book Page 174 | PDF Page 190] -->

![Fig. 21. Algorithm B for multiplying permutations.](../../assets/vol1/fig_01_03_03_21.png)

Let us now write a `MIX` program based on the new algorithm. We wish to use the same ground rules as those in Program A, with input and output in the same format as before. A slight problem presents itself; namely, how can we implement Algorithm B without knowing in advance what the elements $x_1, x_2, \dots, x_n$ are? We don't know $n$, and we don't know whether the element named $b$ is to be $x_1$, or $x_2$, etc. A simple way to solve this problem is to maintain a table of the element names that have been encountered so far, and to search for the current name each time (see lines 35–44 in the program below).

**Program B** (*Same effect as Program A*). $\text{rX} \equiv Z$; $\text{rI4} \equiv i$; $\text{rI1} \equiv j$; $\text{rI3} = n$, the number of distinct names seen.

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `MAXWDS` | `EQU` | `1200` | | Maximum length of input |
| *02* | `X` | `ORIG` | `*+MAXWDS` | | The table of names |
| *03* | `T` | `ORIG` | `*+MAXWDS` | | The auxiliary state table |
| *04* | `PERM` | `ORIG` | `*+MAXWDS` | | The input permutation |
| *05* | `ANS` | `EQU` | `PERM` | | Place for answer |
| *06* | `OUTBUF` | `ORIG` | `*+24` | | Place for printing |
| *07* | `CARDS` | `EQU` | `16` | | $\Biggl.\Biggr\}$ Same as lines 05–22 of Program A |
| $\dots$ | | | | | |
| *24* | | `HLT` | `666` | | At this point, $\text{rI2}$ words of |
| *25* | `1H` | `INC2` | `15` | $1$ | $\quad$ input are in `PERM`, $\text{`PERM`} + 1, \dots$ |
| *26* | | `ENT3` | `1` | $1$ | $\quad$ and we haven't seen any names yet. |
| *27* | `RIGHT` | `ENTX` | `0` | $A$ | Set $Z \leftarrow 0$. |
| *28* | `SCAN` | `DEC2` | `1` | $B$ | *B2. Next element.* |
| *29* | | `LDA` | `PERM,2` | $B$ | |
| *30* | | `JAZ` | `CYCLE` | $B$ | Skip over blanks. |
| *31* | | `CMPA` | `RPREN` | $C$ | |
| *32* | | `JE` | `RIGHT` | $C$ | Is the next element "`)`"? |
| *33* | | `CMPA` | `LPREN` | $D$ | |
| *34* | | `JE` | `LEFT` | $D$ | Is it "`(`"? |
| *35* | | `ENT4` | `1,3` | $E$ | Prepare for the search. |
| *36* | | `STA` | `X` | $E$ | Store at beginning of table. |
| *37* | `2H` | `DEC4` | `1` | $F$ | Search through names table. |
| *38* | | `CMPA` | `X,4` | $F$ | |
| *39* | | `JNE` | `2B` | $F$ | Repeat until match found. |
| *40* | | `J4P` | `FOUND` | $G$ | Has the name appeared before? |
| *41* | | `INC3` | `1` | $H$ | No; increase the table size. |
| *42* | | `STA` | `X,3` | $H$ | Insert the new name $x_n$. |

<!-- [Vol. 1 | Book Page 175 | PDF Page 191] -->

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *43* | | `ST3` | `T,3` | $H$ | Set $T[n] \leftarrow n$, |
| *44* | | `ENT4` | `0,3` | $H$ | $\quad i \leftarrow n$. |
| *45* | `FOUND` | `LDA` | `T,4` | $J$ | *B3. Change $T[i]$.* |
| *46* | | `STX` | `T,4` | $J$ | Store $Z$. |
| *47* | | `SRC` | `5` | $J$ | Set $Z$. |
| *48* | | `JANZ` | `SCAN` | $J$ | |
| *49* | | `ENT1` | `0,4` | $K$ | If $Z$ was zero, set $j \leftarrow i$. |
| *50* | | `JMP` | `SCAN` | $K$ | |
| *51* | `LEFT` | `STX` | `T,1` | $L$ | *B4. Change $T[j]$.* |
| *52* | `CYCLE` | `J2P` | `SCAN` | $P$ | Return to B2, unless finished. |
| *53* | `*` | | | | |
| *54* | `OUTPUT` | `ENT1` | `ANS` | $1$ | All input has been scanned. |
| *55* | | `J3Z` | `DONE` | $1$ | The $x$ and $T$ tables contain the answer. |
| *56* | `1H` | `LDAN` | `X,3` | $Q$ | Now we construct cycle notation. |
| *57* | | `JAP` | `SKIP` | $Q$ | Has name been tagged? |
| *58* | | `CMP3` | `T,3` | $R$ | Is there a singleton cycle? |
| *59* | | `JE` | `SKIP` | $R$ | |
| *60* | | `MOVE` | `LPREN` | $S$ | Open a cycle. |
| *61* | `2H` | `MOVE` | `X,3` | $T$ | |
| *62* | | `STA` | `X,3` | $T$ | Tag the name. |
| *63* | | `LD3` | `T,3` | $T$ | Find successor of element. |
| *64* | | `LDAN` | `X,3` | $T$ | |
| *65* | | `JAN` | `2B` | $T$ | Is it already tagged? |
| *66* | | `MOVE` | `RPREN` | $W$ | Yes, cycle closes. |
| *67* | `SKIP` | `DEC3` | `1` | $Z$ | Move to next name. |
| *68* | | `J3P` | `1B` | $Z$ | |
| *69* | `*` | | | | |
| *70* | `DONE` | `CMP1` | `=ANS=` | | $\Biggl.\Biggr\}$ Same as lines 48–62 of Program A |
| $\dots$ | | | | | |
| *84* | `EQUALS` | `ALF` | `    =` | | |
| *85* | | `END` | `BEGIN` | | $\blacksquare$ |

Lines 54–68, which construct the cycle notation from the $T$ table and the table of names, make a rather pretty little algorithm that merits some study. The quantities $A, B, \dots, R, S, T, W, Z$ that enter into the timing of this program are, of course, different from the quantities of the same name in the analysis of Program A. The reader will find it an interesting exercise to analyze these times (see exercise 10).

Experience shows that the main portion of the execution time of Program B will be spent in searching the names table — this is quantity $F$ in the timing. Much better algorithms for searching and building dictionaries of names are available; they are called *symbol table algorithms*, and they are of great importance in computer applications. Chapter 6 contains a thorough discussion of efficient symbol table algorithms.

**Inverses.** The inverse $\pi^-$ of a permutation $\pi$ is the rearrangement that undoes the effect of $\pi$; if $i$ goes to $j$ under $\pi$, then $j$ goes to $i$ under $\pi^-$. Thus the product $\pi\pi^-$ equals the identity permutation, and so does the product $\pi^-\pi$.

<!-- [Vol. 1 | Book Page 176 | PDF Page 192] -->

People often denote the inverse by $\pi^{-1}$ instead of $\pi^-$, but the superscript $1$ is redundant (for the same reason that $x^1 = x$).

Every permutation has an inverse. For example, the inverse of

$$\begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix} \qquad \text{is} \qquad \begin{pmatrix} c & d & f & b & e & a \\ a & b & c & d & e & f \end{pmatrix} = \begin{pmatrix} a & b & c & d & e & f \\ f & d & a & b & e & c \end{pmatrix}.$$

We will now consider some simple algorithms for computing the inverse of a permutation.

In the rest of this section, let us assume that we are dealing with permutations of the numbers $\{1, 2, \dots, n\}$. If $X[1]\,X[2]\,\dots\,X[n]$ is such a permutation, there is a simple method to compute its inverse: Set $Y[X[k]] \leftarrow k$ for $1 \le k \le n$. Then $Y[1]\,Y[2]\,\dots\,Y[n]$ is the desired inverse. This method uses $2n$ memory cells, namely $n$ for $X$ and $n$ for $Y$.

Just for fun, however, let's suppose that $n$ is very large and suppose also that we wish to compute the inverse of $X[1]\,X[2]\,\dots\,X[n]$ without using much additional memory space. We want to compute the inverse "in place," so that after our algorithm is finished the array $X[1]\,X[2]\,\dots\,X[n]$ will be the inverse of the original permutation. Merely setting $X[X[k]] \leftarrow k$ for $1 \le k \le n$ will certainly fail, but by considering the cycle structure we can derive the following simple algorithm:

**Algorithm I** (*Inverse in place*). Replace $X[1]X[2]\dots X[n]$, a permutation of $\{1, 2, \dots, n\}$, by its inverse. This algorithm is due to Bing-Chao Huang [*Inf. Proc. Letters* **12** (1981), 237–238].

- **I1.** [Initialize.] Set $m \leftarrow n$, $j \leftarrow -1$.
- **I2.** [Next element.] Set $i \leftarrow X[m]$. If $i < 0$, go to step I5 (the element has already been processed).
- **I3.** [Invert one.] (At this point $j < 0$ and $i = X[m]$. If $m$ is not the largest element of its cycle, the original permutation had $X[-j] = m$.) Set $X[m] \leftarrow j$, $j \leftarrow -m$, $m \leftarrow i$, $i \leftarrow X[m]$.
- **I4.** [End of cycle?] If $i > 0$, go back to I3 (the cycle has not ended); otherwise set $i \leftarrow j$. (In the latter case, the original permutation had $X[-j] = m$, and $m$ is largest in its cycle.)
- **I5.** [Store final value.] Set $X[m] \leftarrow -i$. (Originally $X[i]$ was equal to $m$.)
- **I6.** [Loop on $m$.] Decrease $m$ by $1$. If $m > 0$, go back to I2; otherwise the algorithm terminates. $\blacksquare$

See Table 3 for an example of this algorithm. The method is based on inversion of successive cycles of the permutation, tagging the inverted elements by making them negative, afterwards restoring the correct sign.

Algorithm I resembles parts of Algorithm A, and it very strongly resembles the cycle-finding algorithm in Program B (lines 54–68). Thus it is typical of a number of algorithms involving rearrangements. When preparing a `MIX` implementation, we find that it is most convenient to keep the value of $-i$ in a register instead of $i$ itself:

<!-- [Vol. 1 | Book Page 177 | PDF Page 193] -->

**Table 3**
COMPUTING THE INVERSE OF $6\,2\,1\,5\,4\,3$ BY ALGORITHM I

$$\begin{array}{r*{15}{r}}
\hline
\text{After step:} & \text{I2} & \text{I3} & \text{I3} & \text{I3} & \text{I5*} & \text{I2} & \text{I3} & \text{I3} & \text{I5} & \text{I2} & \text{I5} & \text{I5} & \text{I3} & \text{I5} & \text{I5} \\
X[1] & 6 & 6 & 6 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & -3 & 3 \\
X[2] & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & 2 & -4 & 2 & 2 \\
X[3] & 1 & 1 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & 6 & 6 & 6 & 6 \\
X[4] & 5 & 5 & 5 & 5 & 5 & 5 & 5 & -5 & -5 & -5 & 5 & 5 & 5 & 5 & 5 \\
X[5] & 4 & 4 & 4 & 4 & 4 & 4 & -1 & -1 & 4 & 4 & 4 & 4 & 4 & 4 & 4 \\
X[6] & 3 & -1 & -1 & -1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
m & 6 & 3 & 1 & 6 & 6 & 5 & 4 & 5 & 5 & 4 & 4 & 3 & 2 & 2 & 1 \\
j & -1 & -6 & -3 & -1 & -1 & -1 & -5 & -4 & -4 & -4 & -4 & -4 & -2 & -2 & -2 \\
i & 3 & 1 & 6 & -1 & -1 & 4 & 5 & -1 & -4 & -5 & -5 & -6 & -4 & -2 & -3 \\
\hline
\end{array}$$

Read the columns from left to right. At point `*`, the cycle $(1\,6\,3)$ has been inverted.

**Program I** (*Inverse in place*). $\text{rI1} \equiv m$; $\text{rI2} \equiv -i$; $\text{rI3} \equiv j$; and $n = \text{`N`}$, a symbol to be defined when this program is assembled as part of a larger routine.

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `INVERT` | `ENT1` | `N` | $1$ | *I1. Initialize.* $m \leftarrow n$. |
| *02* | | `ENT3` | `-1` | $1$ | $j \leftarrow -1$. |
| *03* | `2H` | `LD2N` | `X,1` | $N$ | *I2. Next element.* $i \leftarrow X[m]$. |
| *04* | | `J2P` | `5F` | $N$ | To I5 if $i < 0$. |
| *05* | `3H` | `ST3` | `X,1` | $N$ | *I3. Invert one.* $X[m] \leftarrow j$. |
| *06* | | `ENN3` | `0,1` | $N$ | $j \leftarrow -m$. |
| *07* | | `ENN1` | `0,2` | $N$ | $m \leftarrow i$. |
| *08* | | `LD2N` | `X,1` | $N$ | $i \leftarrow X[m]$. |
| *09* | `4H` | `J2N` | `3B` | $N$ | *I4. End of cycle?* To I3 if $i > 0$. |
| *10* | | `ENN2` | `0,3` | $C$ | Otherwise set $i \leftarrow j$. |
| *11* | `5H` | `ST2` | `X,1` | $N$ | *I5. Store final value.* $X[m] \leftarrow -i$. |
| *12* | `6H` | `DEC1` | `1` | $N$ | *I6. Loop on $m$.* |
| *13* | | `J1P` | `2B` | $N$ | To I2 if $m > 0$. $\blacksquare$ |

The timing for this program is easily worked out in the manner shown earlier; every element $X[m]$ is set first to a negative value in step I3 and later to a positive value in step I5. The total time comes to $(14N + C + 2)u$, where $N$ is the size of the array and $C$ is the total number of cycles. The behavior of $C$ in a random permutation is analyzed below.

There is almost always more than one algorithm to do any given task, so we would expect that there may be another way to invert a permutation. The following ingenious algorithm is due to J. Boothroyd:

**Algorithm J** (*Inverse in place*). This algorithm has the same effect as Algorithm I but uses a different method.

- **J1.** [Negate all.] Set $X[k] \leftarrow -X[k]$, for $1 \le k \le n$. Also set $m \leftarrow n$.
- **J2.** [Initialize $j$.] Set $j \leftarrow m$.
- **J3.** [Find negative entry.] Set $i \leftarrow X[j]$. If $i > 0$, set $j \leftarrow i$ and repeat this step.
- **J4.** [Invert.] Set $X[j] \leftarrow X[-i]$, $X[-i] \leftarrow m$.
- **J5.** [Loop on $m$.] Decrease $m$ by $1$; if $m > 0$, go back to J2. Otherwise the algorithm terminates. $\blacksquare$

<!-- [Vol. 1 | Book Page 178 | PDF Page 194] -->

**Table 4**
COMPUTING THE INVERSE OF $6\,2\,1\,5\,4\,3$ BY ALGORITHM J

$$\begin{array}{r*{13}{r}}
\hline
\text{After step:} & \text{J2} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} & \text{J3} & \text{J5} \\
X[1] & -6 & -6 & -6 & -6 & -6 & -6 & -6 & -6 & 3 & 3 & 3 & 3 & 3 \\
X[2] & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & -2 & 2 & 2 & 2 \\
X[3] & -1 & -1 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 & 6 \\
X[4] & -5 & -5 & -5 & -5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 & 5 \\
X[5] & -4 & -4 & -4 & -4 & -5 & -5 & 4 & 4 & 4 & 4 & 4 & 4 & 4 \\
X[6] & -3 & -3 & -1 & -1 & -1 & -1 & -1 & -1 & -6 & -6 & -6 & -6 & 1 \\
m & 6 & 6 & 5 & 5 & 4 & 4 & 3 & 3 & 2 & 2 & 1 & 1 & 0 \\
i & & -3 & -3 & -4 & -4 & -5 & -5 & -1 & -1 & -2 & -2 & -6 & -6 \\
j & 6 & 6 & 6 & 5 & 5 & 5 & 5 & 6 & 6 & 2 & 2 & 6 & 6 \\
\hline
\end{array}$$

See Table 4 for an example of Boothroyd's algorithm. Again the method is essentially based on the cycle structure, but this time it is less obvious that the algorithm really works! Verification is left to the reader (see exercise 13).

**Program J** (*Analogous to Program I*). $\text{rI1} \equiv m$; $\text{rI2} \equiv j$; $\text{rI3} \equiv -i$.

| Line | LOC | OP | ADDRESS | Freq | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `INVERT` | `ENN1` | `N` | $1$ | *J1. Negate all.* |
| *02* | | `ST1` | `X+N+1,1(0:0)` | $N$ | Set sign negative. |
| *03* | | `INC1` | `1` | $N$ | |
| *04* | | `J1N` | `*-2` | $N$ | More? |
| *05* | | `ENT1` | `N` | $1$ | $m \leftarrow n$. |
| *06* | `2H` | `ENN3` | `0,1` | $N$ | *J2. Initialize $j$.* $i \leftarrow m$. |
| *07* | | `ENN2` | `0,3` | $A$ | $j \leftarrow i$. |
| *08* | | `LD3N` | `X,2` | $A$ | *J3. Find negative entry.* |
| *09* | | `J3N` | `*-2` | $A$ | $i > 0$? |
| *10* | | `LDA` | `X,3` | $N$ | *J4. Invert.* |
| *11* | | `STA` | `X,2` | $N$ | $X[j] \leftarrow X[-i]$. |
| *12* | | `ST1` | `X,3` | $N$ | $X[-i] \leftarrow m$. |
| *13* | | `DEC1` | `1` | $N$ | *J5. Loop on $m$.* |
| *14* | | `J1P` | `2B` | $N$ | To J2 if $m > 0$. $\blacksquare$ |

To decide how fast this program runs, we need to know the quantity $A$; this quantity is so interesting and instructive, it has been left as an exercise (see exercise 14).

Although Algorithm J is deucedly clever, analysis shows that Algorithm I is definitely superior. In fact, the average running time of Algorithm J turns out to be essentially proportional to $n \ln n$, while that of Algorithm I is essentially proportional to $n$. Maybe some day someone will find a use for Algorithm J (or some related modification); it is a bit too pretty to be forgotten altogether.

**An unusual correspondence.** We have already remarked that the cycle notation for a permutation is not unique; the six-element permutation $(1\,6\,3)(4\,5)$ may be written $(5\,4)(3\,1\,6)$, etc. It will be useful to consider a *canonical form* for the cyclic notation; the canonical form *is* unique. To get the canonical form, proceed as follows:

a) Write all singleton cycles explicitly.

<!-- [Vol. 1 | Book Page 179 | PDF Page 195] -->

b) Within each cycle, put the smallest number first.

c) Order the cycles in *decreasing* order of the first number in the cycle.

For example, starting with $(3\,1\,6)(5\,4)$ we would get

$$\text{(a): } (3\,1\,6)\,(5\,4)\,(2); \quad \text{(b): } (1\,6\,3)\,(4\,5)\,(2); \quad \text{(c): } (4\,5)\,(2)\,(1\,6\,3). \tag{20}$$

The important property of this canonical form is that the parentheses may be dropped and uniquely reconstructed again. Thus there is only one way to insert parentheses in "$4\,5\,2\,1\,6\,3$" to get a canonical cycle form: One must insert a left parenthesis just before each *left-to-right minimum* (namely, just before each element that is preceded by no smaller elements).

This insertion and removal of parentheses gives us an unusual one-to-one correspondence between the set of all permutations expressed in cycle form and the set of all permutations expressed in linear form. For example, the permutation $6\,2\,1\,5\,4\,3$ in canonical cycle form is $(4\,5)\,(2)\,(1\,6\,3)$; remove parentheses to get $4\,5\,2\,1\,6\,3$, which in cycle form is $(2\,5\,6\,3)\,(1\,4)$; remove parentheses to get $2\,5\,6\,3\,1\,4$, which in cycle form is $(3\,6\,4)\,(1\,2\,5)$; etc.

This correspondence has numerous applications to the study of permutations of different types. For example, let us ask "How many cycles does a permutation of $n$ elements have, on the average?" To answer this question we consider the set of all $n!$ permutations expressed in canonical form, and drop the parentheses; we are left with the set of all $n!$ permutations in some order. Our original question is therefore equivalent to, "How many left-to-right minima does a permutation of $n$ elements have, on the average?" We have already answered the latter question in Section 1.2.10; this was the quantity $(A + 1)$ in the analysis of Algorithm 1.2.10M, for which we found the statistics

$$\min 1, \quad \text{ave } H_n, \quad \max n, \quad \text{dev } \sqrt{H_n - H_n^{(2)}}. \tag{21}$$

(Actually, we discussed the average number of right-to-left maxima, but that's clearly the same as the number of left-to-right minima.) Furthermore, we proved in essence that a permutation of $n$ objects has $k$ left-to-right minima with probability $\left[\begin{matrix} n \\ k \end{matrix}\right]/n!$; therefore *a permutation of $n$ objects has $k$ cycles with probability $\left[\begin{matrix} n \\ k \end{matrix}\right]/n!$.*

We can also ask about the average distance *between* left-to-right minima, which becomes equivalent to the average length of a cycle. By $(21)$, the *total* number of cycles among all the $n!$ permutations is $n!\,H_n$, since it is $n!$ times the *average* number of cycles. If we pick one of these cycles at random, what is its average length?

Imagine all $n!$ permutations of $\{1, 2, \dots, n\}$ written down in cycle notation; how many three-cycles are present? To answer this question, let us consider how many times a particular three-cycle $(x\,y\,z)$ appears: It clearly appears in exactly $(n - 3)!$ of the permutations, since this is the number of ways the remaining $n - 3$ elements may be permuted. Now the number of different possible three-cycles $(x\,y\,z)$ is $n(n - 1)(n - 2)/3$, since there are $n$ choices for $x$, $(n - 1)$ for $y$, $(n - 2)$ for $z$, and among these $n(n - 1)(n - 2)$ choices each different three-cycle

<!-- [Vol. 1 | Book Page 180 | PDF Page 196] -->

has appeared in three forms $(x\,y\,z)$, $(y\,z\,x)$, $(z\,x\,y)$. Therefore the total number of three-cycles among all $n!$ permutations is $n(n - 1)(n - 2)/3$ times $(n - 3)!$, namely $n!/3$. Similarly, the total number of $m$-cycles is $n!/m$, for $1 \le m \le n$. (This provides another simple proof of the fact that the total number of cycles is $n!\,H_n$; hence the average number of cycles in a random permutation is $H_n$, as we already knew.) Exercise 17 shows that the average length of a randomly chosen cycle is $n/H_n$, if we consider the $n!\,H_n$ *cycles* to be equally probable; but if we choose an *element* at random in a random permutation, the average length of the cycle containing that element is somewhat greater than $n/H_n$.

To complete our analyses of Algorithms A and B, we would like to know the average number of *singleton cycles* in a random permutation. This is an interesting problem. Suppose we write down the $n!$ permutations, listing first those with no singleton cycles, then those with just one, etc.; for example, if $n = 4$,

$$\begin{array}{r@{\quad}l}
\text{no fixed elements:} & 2143 \ \ 2341 \ \ 2413 \ \ 3142 \ \ 3412 \ \ 3421 \ \ 4123 \ \ 4312 \ \ 4321 \\
\text{one fixed element:} & \underline{\overline{1}}342 \ \ \underline{\overline{1}}423 \ \ 3\underline{\overline{2}}41 \ \ 4\underline{\overline{2}}13 \ \ 24\underline{\overline{3}}1 \ \ 41\underline{\overline{3}}2 \ \ 231\underline{\overline{4}} \ \ 312\underline{\overline{4}} \\
\text{two fixed elements:} & \underline{\overline{12}}43 \ \ \underline{\overline{1}}4\underline{\overline{3}}2 \ \ \underline{\overline{1}}32\underline{\overline{4}} \ \ 4\underline{\overline{23}}1 \ \ 3\underline{\overline{2}}1\underline{\overline{4}} \ \ 21\underline{\overline{34}} \\
\text{three fixed elements:} & \\
\text{four fixed elements:} & \underline{\overline{1234}}
\end{array}$$

(Singleton cycles, which are the elements that remain fixed by a permutation, have been specially marked in this list.) Permutations with no fixed elements are called *derangements*; the number of derangements is the number of ways to put $n$ letters into $n$ envelopes, getting them all wrong.

Let $P_{nk}$ be the number of permutations of $n$ objects having exactly $k$ fixed elements, so that for example,

$$P_{40} = 9, \quad P_{41} = 8, \quad P_{42} = 6, \quad P_{43} = 0, \quad P_{44} = 1.$$

An examination of the list above reveals the principal relationship between these numbers: We can get all permutations with $k$ fixed elements by first choosing the $k$ that are to be fixed (this can be done in $\binom{n}{k}$ ways) and then permuting the remaining $n - k$ elements in all $P_{(n-k)0}$ ways that leave no further elements fixed. Hence

$$P_{nk} = \binom{n}{k} P_{(n-k)0}. \tag{22}$$

We also have the rule that "the whole is the sum of its parts":

$$n! = P_{nn} + P_{n(n-1)} + P_{n(n-2)} + P_{n(n-3)} + \cdots. \tag{23}$$

Combining Eqs. $(22)$ and $(23)$ and rewriting the result slightly, we find that

$$n! = \frac{P_{00}}{0!} + n\frac{P_{10}}{1!} + n(n-1)\frac{P_{20}}{2!} + n(n-1)(n-2)\frac{P_{30}}{3!} + \cdots, \tag{24}$$

an equation that must be true for all positive integers $n$. This equation has already confronted us before — it appears in Section 1.2.5 in connection with

<!-- [Vol. 1 | Book Page 181 | PDF Page 197] -->

Stirling's attempt to generalize the factorial function — and we found a simple derivation of its coefficients in Section 1.2.6 (Example 5). We conclude that

$$\frac{P_{m0}}{m!} = 1 - \frac{1}{1!} + \frac{1}{2!} - \cdots + (-1)^m \frac{1}{m!}. \tag{25}$$

Now let $p_{nk}$ be the probability that a permutation of $n$ objects has exactly $k$ singleton cycles. Since $p_{nk} = P_{nk}/n!$, we have from Eqs. $(22)$ and $(25)$

$$p_{nk} = \frac{1}{k!}\left(1 - \frac{1}{1!} + \frac{1}{2!} - \cdots + (-1)^{n-k}\frac{1}{(n-k)!}\right). \tag{26}$$

The generating function $G_n(z) = p_{n0} + p_{n1}z + p_{n2}z^2 + \cdots$ is therefore

$$G_n(z) = 1 + \frac{1}{1!}(z - 1) + \cdots + \frac{1}{n!}(z - 1)^n = \sum_{0 \le j \le n} \frac{1}{j!}(z - 1)^j. \tag{27}$$

From this formula it follows that $G_n'(z) = G_{n-1}(z)$, and with the methods of Section 1.2.10 we obtain the following statistics on the number of singleton cycles:

$$(\min 0, \quad \text{ave } 1, \quad \max n, \quad \text{dev } 1), \qquad \text{if } n \ge 2. \tag{28}$$

A somewhat more direct way to count the number of permutations having no singleton cycles follows from the *principle of inclusion and exclusion*, which is an important method for many enumeration problems. The general principle of inclusion and exclusion may be formulated as follows: We are given $N$ elements, and $M$ subsets, $S_1, S_2, \dots, S_M$, of these elements; and our goal is to count how many of the elements lie in none of the subsets. Let $|S|$ denote the number of elements in a set $S$; then the desired number of objects in none of the sets $S_j$ is

$$N - \sum_{1 \le j \le M} |S_j| + \sum_{1 \le j < k \le M} |S_j \cap S_k| - \sum_{1 \le i < j < k \le M} |S_i \cap S_j \cap S_k| + \cdots + (-1)^M |S_1 \cap \cdots \cap S_M|. \tag{29}$$

(Thus we first subtract the number of elements in $S_1, \dots, S_M$ from the total number, $N$; but this underestimates the desired total. So we add back the number of elements that are common to pairs of sets, $S_j \cap S_k$, for each pair $S_j$ and $S_k$; this, however, gives an overestimate. So we subtract the elements common to triples of sets, etc.) There are several ways to prove this formula, and the reader is invited to discover one of them. (See exercise 25.)

To count the number of permutations on $n$ elements having no singleton cycles, we consider the $N = n!$ permutations and let $S_j$ be the set of permutations in which element $j$ forms a singleton cycle. If $1 \le j_1 < j_2 < \cdots < j_k \le n$, the number of elements in $S_{j_1} \cap S_{j_2} \cap \cdots \cap S_{j_k}$ is the number of permutations in which $j_1, \dots, j_k$ are singleton cycles, and this is clearly $(n - k)!$. Thus formula $(29)$ becomes

$$n! - \binom{n}{1}(n - 1)! + \binom{n}{2}(n - 2)! - \binom{n}{3}(n - 3)! + \cdots + (-1)^n\binom{n}{n}0!,$$

in agreement with $(25)$.

<!-- [Vol. 1 | Book Page 182 | PDF Page 198] -->

The principle of inclusion and exclusion is due to A. De Moivre [see his *Doctrine of Chances* (London: 1718), 61–63; 3rd ed. (1756, reprinted by Chelsea, 1957), 110–112], but its significance was not generally appreciated until it was popularized and developed further by W. A. Whitworth in the well-known book *Choice and Chance* (Cambridge: 1867).

Combinatorial properties of permutations are explored further in Section 5.1.

### EXERCISES

1. $[02]$ Consider the transformation of $\{0, 1, 2, 3, 4, 5, 6\}$ that replaces $x$ by $2x \bmod 7$. Show that this transformation is a permutation, and write it in cycle form.

2. $[10]$ The text shows how we might set $(a, b, c, d, e, f) \leftarrow (c, d, f, b, e, a)$ by using a series of replacement operations ($x \leftarrow y$) and one auxiliary variable $t$. Show how to do the job by using a series of *exchange* operations ($x \leftrightarrow y$) and no auxiliary variables.

3. $[03]$ Compute the product $\begin{pmatrix} a & b & c & d & e & f \\ b & d & c & a & f & e \end{pmatrix} \times \begin{pmatrix} a & b & c & d & e & f \\ c & d & f & b & e & a \end{pmatrix}$, and express the answer in two-line notation. (Compare with Eq. $(4)$.)

4. $[10]$ Express $(a\,b\,d)(e\,f)(a\,c\,f)(b\,d)$ as a product of disjoint cycles.

5. ► $[M10]$ Equation $(3)$ shows several equivalent ways to express the same permutation in cycle form. How many different ways of writing that permutation are possible, if all singleton cycles are suppressed?

6. $[M23]$ What changes are made to the timing of Program A if we remove the assumption that all blank words occur at the extreme right?

7. $[10]$ If Program A is presented with the input $(6)$, what are the quantities $X$, $Y$, $M$, $N$, $U$, and $V$ of $(19)$? What is the time required by Program A, exclusive of input-output?

8. ► $[23]$ Would it be feasible to modify Algorithm B to go from left to right instead of from right to left through the input?

9. $[10]$ Both Programs A and B accept the same input and give the answer in essentially the same form. Is the output *exactly* the same under both programs?

10. ► $[M28]$ Examine the timing characteristics of Program B, namely, the quantities $A, B, \dots, Z$ shown there; express the total time in terms of the quantities $X$, $Y$, $M$, $N$, $U$, $V$ defined in $(19)$, and of $F$. Compare the total time for Program B with the total time for Program A on the input $(6)$, as computed in exercise 7.

11. $[15]$ Find a simple rule for writing $\pi^{-1}$ in cycle form, if the permutation $\pi$ is given in cycle form.

12. $[M27]$ (*Transposing a rectangular matrix.*) Suppose an $m \times n$ matrix $(a_{ij})$, $m \ne n$, is stored in memory in a fashion like that of exercise 1.3.2–10, so that the value of $a_{ij}$ appears in location $L + n(i - 1) + (j - 1)$, where $L$ is the location of $a_{11}$. The problem is to find a way to *transpose* this matrix, obtaining an $n \times m$ matrix $(b_{ij})$, where $b_{ij} = a_{ji}$ is stored in location $L + m(i - 1) + (j - 1)$. Thus the matrix is to be transposed "on itself." (a) Show that the transposition transformation moves the value that appears in cell $L + x$ to cell $L + (mx \bmod N)$, for all $x$ in the range $0 \le x < N = mn - 1$. (b) Discuss methods for doing this transposition by computer.

13. ► $[M24]$ Prove that Algorithm J is valid.

14. ► $[M34]$ Find the average value of the quantity $A$ in the timing of Algorithm J.

15. $[M12]$ Is there a permutation that represents exactly the same transformation both in the canonical cycle form without parentheses and in the linear form?

<!-- [Vol. 1 | Book Page 183 | PDF Page 199] -->

16. $[M15]$ Start with the permutation $1324$ in linear notation; convert it to canonical cycle form and then remove the parentheses; repeat this process until arriving at the original permutation. What permutations occur during this process?

17. $[M24]$ (a) The text demonstrates that there are $n!\,H_n$ cycles altogether, among all the permutations on $n$ elements. If these cycles (including singleton cycles) are individually written on $n!\,H_n$ slips of paper, and if one of these slips of paper is chosen at random, what is the average length of the cycle that is thereby picked? (b) If we write the $n!$ permutations on $n!$ slips of paper, and if we choose a number $k$ at random and also choose one of the slips of paper, what is the probability that the cycle containing the element $k$ is an $m$-cycle? What is the average length of the cycle containing $k$?

18. ► $[M27]$ What is $p_{nkm}$, the probability that a permutation of $n$ objects has exactly $k$ cycles of length $m$? What is the corresponding generating function $G_{nm}(z)$? What is the average number of $m$-cycles and what is the standard deviation? (The text considers only the case $m = 1$.)

19. $[HM21]$ Show that, in the notation of Eq. $(25)$, the number $P_{n0}$ of derangements is *exactly* equal to $n!/e$ *rounded to the nearest integer*, for all $n \ge 1$.

20. $[M20]$ Given that all singleton cycles are written out explicitly, how many different ways are there to write the cycle notation of a permutation that has $\alpha_1$ one-cycles, $\alpha_2$ two-cycles, $\dots$? (See exercise 5.)

21. $[M22]$ What is the probability $P(n; \alpha_1, \alpha_2, \dots)$ that a permutation of $n$ objects has exactly $\alpha_1$ one-cycles, $\alpha_2$ two-cycles, etc.?

22. ► $[HM34]$ (The following approach, due to L. Shepp and S. P. Lloyd, gives a convenient and powerful method for solving problems related to the cycle structure of random permutations.) Instead of regarding the number, $n$, of objects as fixed, and the permutation variable, let us assume instead that we independently choose the quantities $\alpha_1, \alpha_2, \alpha_3 \dots$ appearing in exercises 20 and 21 according to some probability distribution. Let $w$ be any real number between $0$ and $1$.
    - **a)** Suppose that we choose the random variables $\alpha_1, \alpha_2, \alpha_3, \dots$ according to the rule that "the probability that $\alpha_m = k$ is $f(w, m, k)$," for some function $f(w, m, k)$. Determine the value of $f(w, m, k)$ so that the following two conditions hold: (i) $\sum_{k \ge 0} f(w, m, k) = 1$, for $0 < w < 1$ and $m \ge 1$; (ii) the probability that $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots = n$ *and* that $\alpha_1 = k_1$, $\alpha_2 = k_2$, $\alpha_3 = k_3$, $\dots$ equals $(1 - w)w^n P(n; k_1, k_2, k_3, \dots)$, where $P(n : k_1, k_2, k_3, \dots)$ is defined in exercise 21.
    - **b)** A permutation whose cycle structure is $\alpha_1, \alpha_2, \alpha_3, \dots$ clearly permutes exactly $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots$ objects. Show that if the $\alpha$'s are randomly chosen according to the probability distribution in part (a), the probability that $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots = n$ is $(1 - w)w^n$; the probability that $\alpha_1 + 2\alpha_2 + 3\alpha_3 + \cdots$ is *infinite* is zero.
    - **c)** Let $\phi(\alpha_1, \alpha_2, \dots)$ be any function of the infinitely many numbers $\alpha_1, \alpha_2, \dots$. Show that if the $\alpha$'s are chosen according to the probability distribution in (a), the average value of $\phi$ is $(1 - w)\sum_{n \ge 0} w^n \phi_n$; here $\phi_n$ denotes the average value of $\phi$ taken over all permutations of $n$ objects, where the variable $\alpha_j$ represents the number of $j$-cycles of a permutation. [For example, if $\phi(\alpha_1, \alpha_2, \dots) = \alpha_1$, the value of $\phi_n$ is the average number of singleton cycles in a random permutation of $n$ objects; we showed in $(28)$ that $\phi_n = 1$ for all $n$.]
    - **d)** Use this method to find the average number of cycles of *even* length in a random permutation of $n$ objects.
    - **e)** Use this method to solve exercise 18.

<!-- [Vol. 1 | Book Page 184 | PDF Page 200] -->

23. $[HM42]$ (Golomb, Shepp, Lloyd.) If $l_n$ denotes the average length of the *longest* cycle in a permutation of $n$ objects, show that $l_n \approx \lambda n + \frac{1}{2}\lambda$, where $\lambda \approx 0.62433$ is a constant. Prove in fact that $\lim_{n \rightarrow \infty} (l_n - \lambda n - \frac{1}{2}\lambda) = 0$.

24. $[M41]$ Find the variance of the quantity $A$ that enters into the timing of Algorithm J. (See exercise 14.)

25. $[M22]$ Prove Eq. $(29)$.

26. ► $[M24]$ Extend the principle of inclusion and exclusion to obtain a formula for the number of elements that are in exactly $r$ of the subsets $S_1, S_2, \dots, S_M$. (The text considers only the case $r = 0$.)

27. $[M20]$ Use the principle of inclusion and exclusion to count the number of integers $n$ in the range $0 \le n < am_1 m_2 \dots m_t$ that are not divisible by any of $m_1, m_2, \dots, m_t$. Here $m_1, m_2, \dots, m_t$, and $a$ are positive integers, with $m_j \perp m_k$ when $j \ne k$.

28. $[M21]$ (I. Kaplansky.) If the "Josephus permutation" defined in exercise 1.3.2–22 is expressed in cycle form, we obtain $(1\,5\,3\,6\,8\,2\,4)(7)$ when $n = 8$ and $m = 4$. Show that this permutation in the general case is the product $(n \ n{-}1 \ \dots \ 2 \ 1)^{m-1} \times (n \ n{-}1 \ \dots \ 2)^{m-1} \dots (n \ n{-}1)^{m-1}$.

29. $[M25]$ Prove that the cycle form of the Josephus permutation when $m = 2$ can be obtained by first expressing the "doubling" permutation of $\{1, 2, \dots, 2n\}$, which takes $j$ into $(2j) \bmod (2n + 1)$, in cycle form, then reversing left and right and erasing all the numbers greater than $n$. For example, when $n = 11$ the doubling permutation is $(1\,2\,4\,8\,16\,9\,18\,13\,3\,6\,12)(5\,10\,20\,17\,11\,22\,21\,19\,15\,7\,14)$ and the Josephus permutation is $(7\,11\,10\,5)(6\,3\,9\,8\,4\,2\,1)$.

30. $[M24]$ Use exercise 29 to show that the fixed elements of the Josephus permutation when $m = 2$ are precisely the numbers $(2^{d-1} - 1)(2n + 1)/(2^d - 1)$ for all positive integers $d$ such that this is an integer.

31. $[HM33]$ Generalizing exercises 29 and 30, prove that the $k$th man to be executed, for general $m$ and $n$, is in position $x$, where $x$ may be computed as follows: Set $x \leftarrow km$, then repeatedly set $x \leftarrow \lfloor(m(x - n) - 1)/(m - 1)\rfloor$ until $x \le n$. Consequently the average number of fixed elements, for $1 \le n \le N$ and fixed $m$ as $N \rightarrow \infty$, approaches $\sum_{k \ge 1} (m - 1)^k / (m^{k+1} - (m - 1))^k$. [Since this value lies between $(m - 1)/m$ and $1$, the Josephus permutations have slightly fewer fixed elements than random ones do.]

32. $[M25]$ (a) Prove that any permutation $\pi = \pi_1 \pi_2 \dots \pi_{2m+1}$ of the form

$$\pi = (2\ 3)^{e_2}(4\ 5)^{e_4}\dots(2m\ 2m{+}1)^{e_{2m}}(1\ 2)^{e_1}(3\ 4)^{e_3}\dots(2m{-}1\ 2m)^{e_{2m-1}},$$

where each $e_k$ is $0$ or $1$, has $|\pi_k - k| \le 2$ for $1 \le k \le 2m + 1$.

(b) Given any permutation $\rho$ of $\{1, 2, \dots, n\}$, construct a permutation $\pi$ of the stated form such that $\rho\pi$ is a single cycle. Thus every permutation is "near" a cycle.

33. $[M33]$ If $m = 2^{2^l}$ and $n = 2^{2l+1}$, show how to construct sequences of permutations $(\alpha_{j1}, \alpha_{j2}, \dots, \alpha_{jn}; \beta_{j1}, \beta_{j2}, \dots, \beta_{jn})$ for $0 \le j < m$ with the following "orthogonality" property:

$$\alpha_{i1}\beta_{j1}\alpha_{i2}\beta_{j2}\dots\alpha_{in}\beta_{jn} = \begin{cases} (1\,2\,3\,4\,5), & \text{if } i = j; \\ (), & \text{if } i \ne j. \end{cases}$$

Each $\alpha_{jk}$ and $\beta_{jk}$ should be a permutation of $\{1, 2, 3, 4, 5\}$.

34. ► $[M25]$ (*Transposing blocks of data.*) One of the most common permutations needed in practice is the change from $\alpha\beta$ to $\beta\alpha$, where $\alpha$ and $\beta$ are substrings of an array.

<!-- [Vol. 1 | Book Page 185 | PDF Page 201] -->

In other words, if $x_0 x_1 \dots x_{m-1} = \alpha$ and $x_m x_{m+1} \dots x_{m+n-1} = \beta$, we want to change the array $x_0 x_1 \dots x_{m+n-1} = \alpha\beta$ to the array $x_m x_{m+1} \dots x_{m+n-1} x_0 x_1 \dots x_{m-1} = \beta\alpha$; this is the permutation on $\{0, 1, \dots, m + n - 1\}$ that takes $k$ into $(k + m) \bmod (m + n)$. Show that every such "cyclic-shift" permutation has a simple cycle structure, and exploit that structure to devise a simple algorithm for the desired rearrangement.

35. $[M30]$ Continuing the previous exercise, let $x_0 x_1 \dots x_{l+m+n-1} = \alpha\beta\gamma$ where $\alpha$, $\beta$, and $\gamma$ are strings of respective lengths $l$, $m$, and $n$, and suppose that we want to change $\alpha\beta\gamma$ to $\gamma\beta\alpha$. Show that the corresponding permutation has a convenient cycle structure that leads to an efficient algorithm. [Exercise 34 considered the special case $m = 0$.] *Hint:* Consider changing $(\alpha\beta)(\gamma\beta)$ to $(\gamma\beta)(\alpha\beta)$.

36. $[27]$ Write a `MIX` subroutine for the algorithm in the answer to exercise 35, and analyze its running time. Compare it with the simpler method that goes from $\alpha\beta\gamma$ to $(\alpha\beta\gamma)^R = \gamma^R \beta^R \alpha^R$ to $\gamma\beta\alpha$, where $\sigma^R$ denotes the left-right reversal of the string $\sigma$.
