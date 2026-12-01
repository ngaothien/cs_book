<!-- [Vol. 1 | Book Page 298 | PDF Page 314] -->

### 2.2.6. Arrays and Orthogonal Lists

One of the simplest generalizations of a linear list is a two-dimensional or higher-dimensional array of information. For example, consider the case of an $m \times n$ matrix

$$
\begin{pmatrix}
\texttt{A[}1, 1\texttt{]} & \texttt{A[}1, 2\texttt{]} & \dots & \texttt{A[}1, n\texttt{]} \\
\texttt{A[}2, 1\texttt{]} & \texttt{A[}2, 2\texttt{]} & \dots & \texttt{A[}2, n\texttt{]} \\
\vdots & \vdots & & \vdots \\
\texttt{A[}m, 1\texttt{]} & \texttt{A[}m, 2\texttt{]} & \dots & \texttt{A[}m, n\texttt{]}
\end{pmatrix}. \tag{1}
$$

<!-- [Vol. 1 | Book Page 299 | PDF Page 315] -->

In this two-dimensional array, each node $\texttt{A[}j, k\texttt{]}$ belongs to two linear lists: the “row $j$” list $\texttt{A[}j, 1\texttt{]}, \texttt{A[}j, 2\texttt{]}, \dots, \texttt{A[}j, n\texttt{]}$ and the “column $k$” list $\texttt{A[}1, k\texttt{]}, \texttt{A[}2, k\texttt{]}, \dots, \texttt{A[}m, k\texttt{]}$. These orthogonal row and column lists essentially account for the two-dimensional structure of a matrix. Similar remarks apply to higher-dimensional arrays of information.

**Sequential Allocation.** When an array is stored in *sequential* memory locations, storage is usually allocated so that

$$
\texttt{LOC(A[J,K])} = a_0 + a_1 \texttt{J} + a_2 \texttt{K}, \tag{2}
$$

where $a_0$, $a_1$, and $a_2$ are constants. Let us consider a more general case: Suppose we have a four-dimensional array with one-word elements `Q[I,J,K,L]` for $0 \le \texttt{I} \le 2$, $0 \le \texttt{J} \le 4$, $0 \le \texttt{K} \le 10$, $0 \le \texttt{L} \le 2$. We would like to allocate storage so that

$$
\texttt{LOC(Q[I,J,K,L])} = a_0 + a_1 \texttt{I} + a_2 \texttt{J} + a_3 \texttt{K} + a_4 \texttt{L}. \tag{3}
$$

This means that a change in `I`, `J`, `K`, or `L` leads to a readily calculated change in the location of `Q[I,J,K,L]`. The most natural (and most commonly used) way to allocate storage is to arrange the array elements according to the lexicographic order of their indices (exercise 1.2.1–15(d)), sometimes called “row major order”:

$$
\begin{aligned}
\texttt{Q[0,0,0,0]},\ \texttt{Q[0,0,0,1]},\ \texttt{Q[0,0,0,2]},\ \texttt{Q[0,0,1,0]},\ \texttt{Q[0,0,1,1]},\ \dots, \\
\texttt{Q[0,0,10,2]},\ \texttt{Q[0,1,0,0]},\ \dots,\ \texttt{Q[0,4,10,2]},\ \texttt{Q[1,0,0,0]},\ \dots, \\
\texttt{Q[2,4,10,2]}.
\end{aligned}
$$

It is easy to see that this order satisfies the requirements of (3), and we have

$$
\texttt{LOC(Q[I,J,K,L])} = \texttt{LOC(Q[0,0,0,0])} + 165\texttt{I} + 33\texttt{J} + 3\texttt{K} + \texttt{L}. \tag{4}
$$

In general, given a $k$-dimensional array with $c$-word elements $\texttt{A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{]}$ for

$$
0 \le \texttt{I}_1 \le d_1, \quad 0 \le \texttt{I}_2 \le d_2, \quad \dots, \quad 0 \le \texttt{I}_k \le d_k,
$$

we can store it in memory as

$$
\begin{aligned}
\texttt{LOC(A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{])} \\
&= \texttt{LOC(A[0,0},\dots,\texttt{0])} + c(d_2 + 1)\dots(d_k + 1)\texttt{I}_1 + \dots + c(d_k + 1)\texttt{I}_{k-1} + c\texttt{I}_k \\
&= \texttt{LOC(A[0,0},\dots,\texttt{0])} + \sum_{1 \le r \le k} a_r \texttt{I}_r,
\end{aligned}
\tag{5}
$$

where

$$
a_r = c \prod_{r < s \le k} (d_s + 1). \tag{6}
$$

To see why this formula works, observe that $a_r$ is the amount of memory needed to store the subarray $\texttt{A[I}_1, \dots, \texttt{I}_r, \texttt{J}_{r+1}, \dots, \texttt{J}_k\texttt{]}$ if $\texttt{I}_1, \dots, \texttt{I}_r$ are constant and $\texttt{J}_{r+1}, \dots, \texttt{J}_k$ vary through all values $0 \le \texttt{J}_{r+1} \le d_{r+1}, \dots, 0 \le \texttt{J}_k \le d_k$; hence by the nature of lexicographic order the address of $\texttt{A[I}_1, \dots, \texttt{I}_k\texttt{]}$ should change by precisely this amount when $\texttt{I}_r$ changes by 1.

<!-- [Vol. 1 | Book Page 300 | PDF Page 316] -->

Formulas (5) and (6) correspond to the value of the number $\texttt{I}_1 \texttt{I}_2 \dots \texttt{I}_k$ in a mixed-radix number system. For example, if we had the array `TIME[W,D,H,M,S]` with $0 \le \texttt{W} < 4$, $0 \le \texttt{D} < 7$, $0 \le \texttt{H} < 24$, $0 \le \texttt{M} < 60$, and $0 \le \texttt{S} < 60$, the location of `TIME[W,D,H,M,S]` would be the location of `TIME[0,0,0,0,0]` plus the quantity “$\texttt{W}\text{ weeks} + \texttt{D}\text{ days} + \texttt{H}\text{ hours} + \texttt{M}\text{ minutes} + \texttt{S}\text{ seconds}$” converted to seconds. Of course, it takes a pretty fancy application to make use of an array that has 2,419,200 elements.

The normal method for storing arrays is generally suitable when the array has a complete rectangular structure, so that all elements $\texttt{A[I}_1, \texttt{I}_2, \dots, \texttt{I}_k\texttt{]}$ are present for indices in the independent ranges $l_1 \le \texttt{I}_1 \le u_1$, $l_2 \le \texttt{I}_2 \le u_2$, $\dots$, $l_k \le \texttt{I}_k \le u_k$. Exercise 2 shows how to adapt (5) and (6) to the case when the lower bounds $(l_1, l_2, \dots, l_k)$ are not $(0, 0, \dots, 0)$.

But there are many situations in which an array is not perfectly rectangular. Most common is the *triangular matrix*, where we want to store only the entries $\texttt{A[}j, k\texttt{]}$ for, say, $0 \le k \le j \le n$:

$$
\begin{pmatrix}
\texttt{A[0,0]} & & & \\
\texttt{A[1,0]} & \texttt{A[1,1]} & & \\
\vdots & \vdots & \ddots & \\
\texttt{A[}n,\texttt{0]} & \texttt{A[}n,\texttt{1]} & \dots & \texttt{A[}n, n\texttt{]}
\end{pmatrix}. \tag{7}
$$

We may know that all other entries are zero, or that $\texttt{A[}j, k\texttt{]} = \texttt{A[}k, j\texttt{]}$, so that only half of the values need to be stored. If we want to store the lower triangular matrix (7) in $\frac{1}{2}(n + 1)(n + 2)$ consecutive memory positions, we are forced to give up the possibility of linear allocation as in Eq. (2), but we can ask instead for an allocation arrangement of the form

$$
\texttt{LOC(A[J,K])} = a_0 + f_1(\texttt{J}) + f_2(\texttt{K}) \tag{8}
$$

where $f_1$ and $f_2$ are functions of one variable. (The constant $a_0$ may be absorbed into either $f_1$ or $f_2$ if desired.) When the addressing has the form (8), a random element $\texttt{A[}j, k\texttt{]}$ can be quickly accessed if we keep two (rather short) auxiliary tables of the values of $f_1$ and $f_2$; therefore these functions need to be calculated only once.

It turns out that lexicographic order of indices for the array (7) satisfies condition (8), and with one-word entries we have in fact the simple formula

$$
\texttt{LOC(A[J,K])} = \texttt{LOC(A[0,0])} + \frac{\texttt{J}(\texttt{J} + 1)}{2} + \texttt{K}. \tag{9}
$$

But there is actually a far better way to store triangular matrices, if we are fortunate enough to have two of them with the same size. Suppose that we want to store both $\texttt{A[}j, k\texttt{]}$ and $\texttt{B[}j, k\texttt{]}$ for $0 \le k \le j \le n$. Then we can fit them both into a single matrix $\texttt{C[}j, k\texttt{]}$ for $0 \le j \le n$, $0 \le k \le n + 1$, using the convention

$$
\texttt{A[}j, k\texttt{]} = \texttt{C[}j, k\texttt{]}, \qquad \texttt{B[}j, k\texttt{]} = \texttt{C[}k, j + 1\texttt{]}. \tag{10}
$$

<!-- [Vol. 1 | Book Page 301 | PDF Page 317] -->

Thus

$$
\begin{pmatrix}
\texttt{C[0,0]} & \texttt{C[0,1]} & \texttt{C[0,2]} & \dots & \texttt{C[0,}n\texttt{+1]} \\
\texttt{C[1,0]} & \texttt{C[1,1]} & \texttt{C[1,2]} & \dots & \texttt{C[1,}n\texttt{+1]} \\
\vdots & & & & \vdots \\
\texttt{C[}n,\texttt{0]} & \texttt{C[}n,\texttt{1]} & \texttt{C[}n,\texttt{2]} & \dots & \texttt{C[}n, n\texttt{+1]}
\end{pmatrix}
\equiv
\begin{pmatrix}
\texttt{A[0,0]} & \texttt{B[0,0]} & \texttt{B[1,0]} & \dots & \texttt{B[}n,\texttt{0]} \\
\texttt{A[1,0]} & \texttt{A[1,1]} & \texttt{B[1,1]} & \dots & \texttt{B[}n,\texttt{1]} \\
\vdots & & & & \vdots \\
\texttt{A[}n,\texttt{0]} & \texttt{A[}n,\texttt{1]} & \texttt{A[}n,\texttt{2]} & \dots & \texttt{B[}n, n\texttt{]}
\end{pmatrix}.
$$

The two triangular matrices are packed together tightly within the space of $(n + 1)(n + 2)$ locations, and we have linear addressing as in (2).

The generalization of triangular matrices to higher dimensions is called a *tetrahedral array*. This interesting topic is the subject of exercises 6 through 8.

As an example of typical programming techniques for use with sequentially stored arrays, see exercise 1.3.2–10 and the two answers given for that exercise. The fundamental techniques for efficient traversal of rows and columns, as well as the uses of sequential stacks, are of particular interest within those programs.

**Linked Allocation.** Linked memory allocation also applies to higher-dimensional arrays of information in a natural way. In general, our nodes can contain $k$ link fields, one for each list the node belongs to. The use of linked memory is generally for cases in which the arrays are not strictly rectangular in character.

![Fig. 13. Each node in four different lists.](../../assets/vol1/fig_02_13_four_lists.png)

**Fig. 13.** Each node in four different lists.

As an example, we might have a list in which every node represents a person, with four link fields: `SEX`, `AGE`, `EYES`, and `HAIR`. In the `EYES` field we link together all nodes with the same eye color, etc. (See Fig. 13.) It is easy to visualize efficient algorithms for inserting new people into the list; deletion would, however, be much slower, unless we used double linking. We can also conceive of algorithms of varying degrees of efficiency for doing things like “Find all blue-eyed blonde women of ages 21 through 23”; see exercises 9 and 10. Problems in which each node of a list is to reside in several kinds of other lists at once arise rather frequently; indeed, the elevator system simulation described in the preceding section has nodes that are in both the `QUEUE` and `WAIT` lists simultaneously.

<!-- [Vol. 1 | Book Page 302 | PDF Page 318] -->

As a detailed example of the use of linked allocation for orthogonal lists, we will consider the case of *sparse matrices* (that is, matrices of large order in which most of the elements are zero). The goal is to operate on these matrices as though the entire matrix were present, but to save great amounts of time and space because the zero entries need not be represented. One way to do this, intended for random references to elements of the matrix, would be to use the storage and retrieval methods of Chapter 6, to find $\texttt{A[}j, k\texttt{]}$ from the key “$[j, k]$”; however, there is another way to deal with sparse matrices that is often preferable because it reflects the matrix structure more appropriately, and this is the method we will discuss here.

The representation we will discuss consists of circularly linked lists for each row and column. Every node of the matrix contains three words and five fields:

$$
\begin{array}{|c|c|c|c|c|}
\hline
\multicolumn{3}{|c|}{\texttt{ROW}} & \multicolumn{2}{c|}{\texttt{UP}} \\
\hline
\multicolumn{3}{|c|}{\texttt{COL}} & \multicolumn{2}{c|}{\texttt{LEFT}} \\
\hline
\multicolumn{5}{|c|}{\texttt{VAL}} \\
\hline
\end{array}
\tag{11}
$$

Here `ROW` and `COL` are the row and column indices of the node; `VAL` is the value stored at that part of the matrix; `LEFT` and `UP` are links to the next nonzero entry to the left in the row, or upward in the column, respectively. There are special list head nodes, $\texttt{BASEROW[}i\texttt{]}$ and $\texttt{BASECOL[}j\texttt{]}$, for every row and column. These nodes are identified by

$$
\texttt{COL(LOC(BASEROW[}i\texttt{]))} < 0 \qquad \text{and} \qquad \texttt{ROW(LOC(BASECOL[}j\texttt{]))} < 0.
$$

As usual in a circular list, the `LEFT` link in $\texttt{BASEROW[}i\texttt{]}$ is the location of the rightmost value in that row, and `UP` in $\texttt{BASECOL[}j\texttt{]}$ points to the bottom-most value in that column. For example, the matrix

$$
\begin{pmatrix}
50 & 0 & 0 & 0 \\
10 & 0 & 20 & 0 \\
0 & 0 & 0 & 0 \\
-30 & 0 & -60 & 5
\end{pmatrix} \tag{12}
$$

would be represented as shown in Fig. 14.

Using sequential allocation of storage, a $200 \times 200$ matrix would take 40000 words, and this is more memory than many computers used to have; but a suitably sparse $200 \times 200$ matrix can be represented as above even in `MIX`'s 4000-word memory. (See exercise 11.) The amount of time taken to access a random element $\texttt{A[}j, k\texttt{]}$ is also quite reasonable, *if* there are but few elements in each row or column; and since most matrix algorithms proceed by walking sequentially through a matrix, instead of accessing elements at random, this linked representation often works faster than a sequential one.

As a typical example of a nontrivial algorithm dealing with sparse matrices in this form, we will consider the *pivot step* operation, which is an important part of algorithms for solving linear equations, for inverting matrices, and for

<!-- [Vol. 1 | Book Page 303 | PDF Page 319] -->

![Fig. 14. Representation of matrix (12)](../../assets/vol1/fig_02_14_sparse_matrix.png)

**Fig. 14.** Representation of matrix (12), with nodes in the format $\begin{array}{|c|c|c|c|} \hline \multicolumn{2}{|c|}{\texttt{LEFT}} & \multicolumn{2}{c|}{\texttt{UP}} \\ \hline \texttt{ROW} & \texttt{COL} & \multicolumn{2}{c|}{\texttt{VAL}} \\ \hline \end{array}$ . List heads appear at the left and at the top.

solving linear programming problems by the simplex method. A pivot step is the following matrix transformation:

$$
\begin{array}{c@{\qquad}c}
\text{Before pivot step} & \text{After pivot step} \\[6pt]
\begin{array}{r@{\quad}c}
& \begin{array}{cc} \text{Pivot} & \begin{array}{c}\text{Any}\\\text{other}\end{array} \\ \text{column} & \text{column} \end{array} \\
\begin{array}{r}
\\
\text{Pivot row} \\
\\
\text{Any other row} \\
\\
\end{array} &
\left(\begin{array}{ccccc}
& \vdots & & \vdots & \\
\cdots & a & \cdots & b & \cdots \\
& \vdots & & \vdots & \\
\cdots & c & \cdots & d & \cdots \\
& \vdots & & \vdots &
\end{array}\right),
\end{array} &
\begin{array}{c}
\begin{array}{c@{\qquad}c} \text{Pivot} & \begin{array}{c}\text{Any}\\\text{other}\end{array} \\ \text{column} & \text{column} \end{array} \\
\left(\begin{array}{ccccc}
& \vdots & & \vdots & \\
\cdots & 1/a & \cdots & b/a & \cdots \\
& \vdots & & \vdots & \\
\cdots & -c/a & \cdots & d - bc/a & \cdots \\
& \vdots & & \vdots &
\end{array}\right)
\end{array}
\end{array}
\tag{13}
$$

It is assumed that the *pivot element*, $a$, is nonzero. For example, a pivot step applied to matrix (12), with the element 10 in row 2 column 1 as pivot, leads to

$$
\begin{pmatrix}
-5 & 0 & -100 & 0 \\
0.1 & 0 & 2 & 0 \\
0 & 0 & 0 & 0 \\
3 & 0 & 0 & 5
\end{pmatrix}. \tag{14}
$$

<!-- [Vol. 1 | Book Page 304 | PDF Page 320] -->

Our goal is to design an algorithm that performs this pivot operation on sparse matrices that are represented as in Fig. 14. It is clear that the transformation (13) affects only those rows of a matrix for which there is a nonzero element in the pivot column, and it affects only those columns for which there is a nonzero entry in the pivot row.

The pivoting algorithm is in many ways a straightforward application of linking techniques we have already discussed; in particular, it bears strong resemblances to Algorithm 2.2.4A for addition of polynomials. There are two things, however, that make the problem a little tricky: If in (13) we have $b \ne 0$ and $c \ne 0$ but $d = 0$, the sparse matrix representation has no entry for $d$ and we must insert a new entry; and if $b \ne 0$, $c \ne 0$, $d \ne 0$, but $d - bc/a = 0$, we must delete the entry that was formerly there. These insertion and deletion operations are more interesting in a two-dimensional array than in the one-dimensional case; to do them we must know what links are affected. Our algorithm processes the matrix rows successively from bottom to top. The efficient ability to insert and delete involves the introduction of a set of pointer variables $\texttt{PTR[}j\texttt{]}$, one for each column considered; these variables traverse the columns upwards, giving us the ability to update the proper links in both dimensions.

**Algorithm S** (*Pivot step in a sparse matrix*). Given a matrix represented as in Fig. 14, we perform the pivot operation (13). Assume that `PIVOT` is a link variable pointing to the pivot element. The algorithm makes use of an auxiliary table of link variables $\texttt{PTR[}j\texttt{]}$, one for each column of the matrix. The variable `ALPHA` and the `VAL` field of each node are assumed to be floating point or rational quantities, while everything else in this algorithm has integer values.

- **S1.** [Initialize.] Set $\texttt{ALPHA} \leftarrow 1.0/\texttt{VAL(PIVOT)}$, $\texttt{VAL(PIVOT)} \leftarrow 1.0$, and

$$
\begin{aligned}
\texttt{I0} &\leftarrow \texttt{ROW(PIVOT)}, & \texttt{P0} &\leftarrow \texttt{LOC(BASEROW[I0])}; \\
\texttt{J0} &\leftarrow \texttt{COL(PIVOT)}, & \texttt{Q0} &\leftarrow \texttt{LOC(BASECOL[J0])}.
\end{aligned}
$$

- **S2.** [Process pivot row.] Set $\texttt{P0} \leftarrow \texttt{LEFT(P0)}$, $\texttt{J} \leftarrow \texttt{COL(P0)}$. If $\texttt{J} < 0$, go on to step S3 (the pivot row has been traversed). Otherwise set $\texttt{PTR[J]} \leftarrow \texttt{LOC(BASECOL[J])}$ and $\texttt{VAL(P0)} \leftarrow \texttt{ALPHA} \times \texttt{VAL(P0)}$, and repeat step S2.

- **S3.** [Find new row.] Set $\texttt{Q0} \leftarrow \texttt{UP(Q0)}$. (The remainder of the algorithm deals successively with each row, from bottom to top, for which there is an entry in the pivot column.) Set $\texttt{I} \leftarrow \texttt{ROW(Q0)}$. If $\texttt{I} < 0$, the algorithm terminates. If $\texttt{I} = \texttt{I0}$, repeat step S3 (we have already done the pivot row). Otherwise set $\texttt{P} \leftarrow \texttt{LOC(BASEROW[I])}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$. (The pointers `P` and `P1` will now proceed across row `I` from right to left, as `P0` goes in synchronization across row `I0`; Algorithm 2.2.4A is analogous. We have $\texttt{P0} = \texttt{LOC(BASEROW[I0])}$ at this point.)

- **S4.** [Find new column.] Set $\texttt{P0} \leftarrow \texttt{LEFT(P0)}$, $\texttt{J} \leftarrow \texttt{COL(P0)}$. If $\texttt{J} < 0$, set $\texttt{VAL(Q0)} \leftarrow -\texttt{ALPHA} \times \texttt{VAL(Q0)}$ and return to S3. If $\texttt{J} = \texttt{J0}$, repeat step S4. (Thus we process the pivot column entry in row `I` *after* all other column entries have been processed; the reason is that $\texttt{VAL(Q0)}$ is needed in step S7.)

<!-- [Vol. 1 | Book Page 305 | PDF Page 321] -->

- **S5.** [Find `I`, `J` element.] If $\texttt{COL(P1)} > \texttt{J}$, set $\texttt{P} \leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$, and repeat step S5. If $\texttt{COL(P1)} = \texttt{J}$, go to step S7. Otherwise go to step S6 (we need to insert a new element in column `J` of row `I`).

- **S6.** [Insert `I`, `J` element.] If $\texttt{ROW(UP(PTR[J]))} > \texttt{I}$, set $\texttt{PTR[J]} \leftarrow \texttt{UP(PTR[J])}$, and repeat step S6. (Otherwise, we will have $\texttt{ROW(UP(PTR[J]))} < \texttt{I}$; the new element is to be inserted just above $\texttt{NODE(PTR[J])}$ in the vertical dimension, and just left of $\texttt{NODE(P)}$ in the horizontal dimension.) Otherwise set $\texttt{X} \Leftarrow \texttt{AVAIL}$, $\texttt{VAL(X)} \leftarrow 0$, $\texttt{ROW(X)} \leftarrow \texttt{I}$, $\texttt{COL(X)} \leftarrow \texttt{J}$, $\texttt{LEFT(X)} \leftarrow \texttt{P1}$, $\texttt{UP(X)} \leftarrow \texttt{UP(PTR[J])}$, $\texttt{LEFT(P)} \leftarrow \texttt{X}$, $\texttt{UP(PTR[J])} \leftarrow \texttt{X}$, $\texttt{P1} \leftarrow \texttt{X}$.

- **S7.** [Pivot.] Set $\texttt{VAL(P1)} \leftarrow \texttt{VAL(P1)} - \texttt{VAL(Q0)} \times \texttt{VAL(P0)}$. If now $\texttt{VAL(P1)} = 0$, go to S8. (*Note:* When floating point arithmetic is being used, this test “$\texttt{VAL(P1)} = 0$” should be replaced by “$|\texttt{VAL(P1)}| < \texttt{EPSILON}$” or better yet by the condition “most of the significant figures of $\texttt{VAL(P1)}$ were lost in the subtraction.”) Otherwise, set $\texttt{PTR[J]} \leftarrow \texttt{P1}$, $\texttt{P} \leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$, and go back to S4.

- **S8.** [Delete `I`, `J` element.] If $\texttt{UP(PTR[J])} \ne \texttt{P1}$ (or, what is essentially the same thing, if $\texttt{ROW(UP(PTR[J]))} > \texttt{I}$), set $\texttt{PTR[J]} \leftarrow \texttt{UP(PTR[J])}$ and repeat step S8; otherwise, set $\texttt{UP(PTR[J])} \leftarrow \texttt{UP(P1)}$, $\texttt{LEFT(P)} \leftarrow \texttt{LEFT(P1)}$, $\texttt{AVAIL} \Leftarrow \texttt{P1}$, $\texttt{P1} \leftarrow \texttt{LEFT(P)}$. Go back to S4. $\blacksquare$

The programming of this algorithm is left as a very instructive exercise for the reader (see exercise 15). It is worth pointing out here that it is necessary to allocate only one word of memory to each of the nodes $\texttt{BASEROW[}i\texttt{]}$, $\texttt{BASECOL[}j\texttt{]}$, since most of their fields are irrelevant. (See the shaded areas in Fig. 14, and see the program of Section 2.2.5.) Furthermore, the value $-\texttt{PTR[}j\texttt{]}$ can be stored as $\texttt{ROW(LOC(BASECOL[}j\texttt{]))}$ for additional storage space economy. The running time of Algorithm S is very roughly proportional to the number of matrix elements affected by the pivot operation.

This representation of sparse matrices via orthogonal circular lists is instructive, but numerical analysts have developed better methods. See Fred G. Gustavson, *ACM Trans. on Math. Software* **4** (1978), 250–269; see also the graph and network algorithms in Chapter 7.

### EXERCISES

**1.** $[17]$ Give a formula for $\texttt{LOC(A[J,K])}$ if `A` is the matrix of (1), and if each node of the array is two words long, assuming that the nodes are stored consecutively in lexicographic order of the indices.

► **2.** $[21]$ Formula (6) has been derived from the assumption $0 \le \texttt{I}_r \le d_r$ for $1 \le r \le k$; give a general formula that applies to the case $l_r \le \texttt{I} \le u_r$, where $l_r$ and $u_r$ are any lower and upper bounds on the dimensionality.

**3.** $[21]$ The text considers lower triangular matrices $\texttt{A[}j, k\texttt{]}$ for $0 \le k \le j \le n$. How can the discussion of such matrices readily be modified for the case that subscripts start at 1 instead of 0, so that $1 \le k \le j \le n$?

**4.** $[22]$ Show that if we store the *upper* triangular array $\texttt{A[}j, k\texttt{]}$ for $0 \le j \le k \le n$ in lexicographic order of the indices, the allocation satisfies the condition of Eq. (8). Find a formula for $\texttt{LOC(A[J,K])}$ in this sense.

<!-- [Vol. 1 | Book Page 306 | PDF Page 322] -->

**5.** $[20]$ Show that it is possible to bring the value of `A[J,K]` into register A in one `MIX` instruction, using the indirect addressing feature of exercise 2.2.2–3, even when `A` is a *triangular* matrix as in (9). (Assume that the values of `J` and `K` are in index registers.)

► **6.** $[M24]$ Consider the “tetrahedral arrays” $\texttt{A[}i, j, k\texttt{]}$, $\texttt{B[}i, j, k\texttt{]}$, where $0 \le k \le j \le i \le n$ in `A`, and $0 \le i \le j \le k \le n$ in `B`. Suppose that both of these arrays are stored in consecutive memory locations in lexicographic order of the indices; show that $\texttt{LOC(A[I,J,K])} = a_0 + f_1(\texttt{I}) + f_2(\texttt{J}) + f_3(\texttt{K})$ for certain functions $f_1$, $f_2$, $f_3$. Can $\texttt{LOC(B[I,J,K])}$ be expressed in a similar manner?

**7.** $[M23]$ Find a general formula to allocate storage for the $k$-dimensional tetrahedral array $\texttt{A[}i_1, i_2, \dots, i_k\texttt{]}$, where $0 \le i_k \le \dots \le i_2 \le i_1 \le n$.

**8.** $[33]$ (P. Wegner.) Suppose we have six tetrahedral arrays `A[I,J,K]`, `B[I,J,K]`, `C[I,J,K]`, `D[I,J,K]`, `E[I,J,K]`, and `F[I,J,K]` to store in memory, where $0 \le \texttt{K} \le \texttt{J} \le \texttt{I} \le n$. Is there a neat way to accomplish this, analogous to (10) in the two-dimensional case?

**9.** $[22]$ Suppose a table, like that indicated in Fig. 13 but much larger, has been set up so that all links go in the same direction as shown there (namely, $\texttt{LINK(X)} < \texttt{X}$ for all nodes and links). Design an algorithm that finds the addresses of all blue-eyed blonde women of ages 21 through 23, by going through the various link fields in such a way that upon completion of the algorithm at most one pass has been made through each of the lists `FEMALE`, `A21`, `A22`, `A23`, `BLOND`, and `BLUE`.

**10.** $[26]$ Can you think of a better way to organize a personnel table so that searches as described in the previous exercise would be more efficient? (The answer to this exercise is *not* merely “yes” or “no.”)

**11.** $[11]$ Suppose that we have a $200 \times 200$ matrix in which there are at most four nonzero entries per row. How much storage is required to represent this matrix as in Fig. 14, if we use three words per node except for list heads, which will use one word?

► **12.** $[20]$ What are `VAL(Q0)`, `VAL(P0)`, and `VAL(P1)` at the beginning of step S7, in terms of the notation $a$, $b$, $c$, $d$ used in (13)?

► **13.** $[22]$ Why were circular lists used in Fig. 14 instead of straight linear lists? Could Algorithm S be rewritten so that it does not make use of the circular linkage?

**14.** $[22]$ Algorithm S actually saves pivoting time in a sparse matrix, since it avoids consideration of those columns in which the pivot row has a zero entry. Show that this savings in running time can be achieved in a large sparse matrix that is stored sequentially, with the help of an auxiliary table $\texttt{LINK[}j\texttt{]}$, $1 \le j \le n$.

► **15.** $[29]$ Write a `MIXAL` program for Algorithm S. Assume that the `VAL` field is a floating point number, and that `MIX`'s floating point arithmetic operators `FADD`, `FSUB`, `FMUL`, and `FDIV` can be used for operations on this field. Assume for simplicity that `FADD` and `FSUB` return the answer zero when the operands added or subtracted cancel most of the significance, so that the test “$\texttt{VAL(P1)} = 0$” may safely be used in step S7. The floating point operations use only $\text{rA}$, not $\text{rX}$.

**16.** $[25]$ Design an algorithm to *copy* a sparse matrix. (In other words, the algorithm is to yield two distinct representations of a matrix in memory, having the form of Fig. 14, given just one such representation initially.)

**17.** $[26]$ Design an algorithm to *multiply* two sparse matrices; given matrices `A` and `B`, form a new matrix `C`, where $\texttt{C[}i, j\texttt{]} = \sum_k \texttt{A[}i, k\texttt{]}\texttt{B[}k, j\texttt{]}$. The two input matrices and the output matrix should be represented as in Fig. 14.

<!-- [Vol. 1 | Book Page 307 | PDF Page 323] -->

**18.** $[22]$ The following algorithm replaces a matrix by the inverse of that matrix, assuming that the entries are $\texttt{A[}i, j\texttt{]}$, for $1 \le i, j \le n$:
- i) For $k = 1, 2, \dots, n$ do the following: Search row $k$ in all columns not yet used as a pivot column, to find an entry with the greatest absolute value; set $\texttt{C[}k\texttt{]}$ equal to the column in which this entry was found, and do a pivot step with this entry as pivot. (If all such entries are zero, the matrix is singular and has no inverse.)
- ii) Permute rows and columns so that what was row $k$ becomes row $\texttt{C[}k\texttt{]}$, and what was column $\texttt{C[}k\texttt{]}$ becomes column $k$.

The problem in this exercise is to use the stated algorithm to invert the matrix

$$
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 2 \\
0 & 0 & 1
\end{pmatrix}
$$

by hand calculation.

**19.** $[31]$ Modify the algorithm described in exercise 18 so that it obtains the inverse of a sparse matrix that is represented in the form of Fig. 14. Pay special attention to making the row- and column-permutation operations of step (ii) efficient.

**20.** $[20]$ A *tridiagonal matrix* has entries $a_{ij}$ that are zero except when $|i - j| \le 1$, for $1 \le i, j \le n$. Show that there is an allocation function of the form

$$
\texttt{LOC(A[I,J])} = a_0 + a_1 \texttt{I} + a_2 \texttt{J}, \qquad |\texttt{I} - \texttt{J}| \le 1,
$$

which represents all of the relevant elements of a tridiagonal matrix in $(3n - 2)$ consecutive locations.

**21.** $[20]$ Suggest a storage allocation function for $n \times n$ matrices where $n$ is variable. The elements `A[I,J]` for $1 \le \texttt{I}, \texttt{J} \le n$ should occupy $n^2$ consecutive locations, regardless of the value of $n$.

**22.** $[M25]$ (P. Chowla, 1961.) Find a polynomial $p(i_1, \dots, i_k)$ that assumes each nonnegative integer value exactly once as the indices $(i_1, \dots, i_k)$ run through all $k$-dimensional nonnegative integer vectors, with the additional property that $i_1 + \dots + i_k < j_1 + \dots + j_k$ implies $p(i_1, \dots, i_k) < p(j_1, \dots, j_k)$.

**23.** $[23]$ An *extendible matrix* is initially $1 \times 1$, then it grows from size $m \times n$ either to size $(m + 1) \times n$ or to size $m \times (n + 1)$ by adding either a new row or a new column. Show that such a matrix can be given a simple allocation function in which the elements `A[I,J]` occupy $mn$ consecutive locations, for $0 \le \texttt{I} < m$ and $0 \le \texttt{J} < n$; no elements change location when the matrix grows.

► **24.** $[25]$ (*The sparse array trick.*) Suppose you want to use a large array for random access, although you won't actually be referring to very many of its entries. You want $\texttt{A[}k\texttt{]}$ to be zero the first time you access it, yet you don't want to spend the time to set every location to zero. Explain how it is possible to read and write any desired elements $\texttt{A[}k\texttt{]}$ reliably, given $k$, without assuming anything about the actual initial memory contents, by doing only a small fixed number of additional operations per array access.
