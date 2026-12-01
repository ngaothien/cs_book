<!-- [Vol. 1 | Book Page 424 | PDF Page 440] -->

# 2.4. MULTILINKED STRUCTURES

NOW THAT WE have examined linear lists and tree structures in detail, the principles of representing structural information within a computer should be evident. In this section we will look at another application of these techniques, this time for the typical case in which the structural information is slightly more complicated: In higher-level applications, several types of structure are usually present simultaneously.

A "multilinked structure" involves nodes with several link fields in each node, not just one or two as in most of our previous examples. We have already seen some examples of multiple linkage, such as the simulated elevator system in Section 2.2.5 and the multivariate polynomials in Section 2.3.3.

We shall see that the presence of many different kinds of links per node does *not* necessarily make the accompanying algorithms any more difficult to write or to understand than the algorithms already studied. We will also discuss the important question, *"How much structural information ought to be explicitly recorded in memory?"*

The problem we will consider arises in connection with writing a compiler program for the translation of COBOL and related languages. A programmer who uses COBOL may give alphabetic names to program variables on several levels; for example, the program might refer to files of data for sales and purchases, having the following structure:

$$
\begin{array}{l@{\qquad\qquad}l}
\mathtt{1\ \ SALES} & \mathtt{1\ \ PURCHASES} \\
\mathtt{\ \ \ 2\ \ DATE} & \mathtt{\ \ \ 2\ \ DATE} \\
\mathtt{\ \ \ \ \ \ 3\ \ MONTH} & \mathtt{\ \ \ \ \ \ 3\ \ DAY} \\
\mathtt{\ \ \ \ \ \ 3\ \ DAY} & \mathtt{\ \ \ \ \ \ 3\ \ MONTH} \\
\mathtt{\ \ \ \ \ \ 3\ \ YEAR} & \mathtt{\ \ \ \ \ \ 3\ \ YEAR} \\
\mathtt{\ \ \ 2\ \ TRANSACTION} & \mathtt{\ \ \ 2\ \ TRANSACTION} \\
\mathtt{\ \ \ \ \ \ 3\ \ ITEM} & \mathtt{\ \ \ \ \ \ 3\ \ ITEM} \\
\mathtt{\ \ \ \ \ \ 3\ \ QUANTITY} & \mathtt{\ \ \ \ \ \ 3\ \ QUANTITY} \\
\mathtt{\ \ \ \ \ \ 3\ \ PRICE} & \mathtt{\ \ \ \ \ \ 3\ \ PRICE} \\
\mathtt{\ \ \ \ \ \ 3\ \ TAX} & \mathtt{\ \ \ \ \ \ 3\ \ TAX} \\
\mathtt{\ \ \ \ \ \ 3\ \ BUYER} & \mathtt{\ \ \ \ \ \ 3\ \ SHIPPER} \\
\mathtt{\ \ \ \ \ \ \ \ \ 4\ \ NAME} & \mathtt{\ \ \ \ \ \ \ \ \ 4\ \ NAME} \\
\mathtt{\ \ \ \ \ \ \ \ \ 4\ \ ADDRESS} & \mathtt{\ \ \ \ \ \ \ \ \ 4\ \ ADDRESS}
\end{array}
\tag{1}
$$

This configuration indicates that each item in `SALES` consists of two parts, the `DATE` and the `TRANSACTION`; the `DATE` is further divided into three parts, and the `TRANSACTION` likewise has five subdivisions. Similar remarks apply to `PURCHASES`. The relative order of these names indicates the order in which the quantities appear in external representations of the file (for example, magnetic tape or printed forms); notice that in this example "`DAY`" and "`MONTH`" appear in opposite order in the two files. The programmer also gives further information, not shown in this illustration, that tells how much space each item of information occupies and in what format it appears; such considerations are not relevant to us in this section, so they will not be mentioned further.

<!-- [Vol. 1 | Book Page 425 | PDF Page 441] -->

A COBOL programmer first describes the file layout and the other program variables, then specifies the algorithms that manipulate those quantities. To refer to an individual variable in the example above, it would not be sufficient merely to give the name `DAY`, since there is no way of telling if the variable called `DAY` is in the `SALES` file or in the `PURCHASES` file. Therefore a COBOL programmer is given the ability to write "`DAY OF SALES`" to refer to the `DAY` part of a `SALES` item. The programmer could also write, more completely,

$$
\text{``}\mathtt{DAY\ OF\ DATE\ OF\ SALES}\text{'',}
$$

but in general there is no need to give more qualification than necessary to avoid ambiguity. Thus,

$$
\text{``}\mathtt{NAME\ OF\ SHIPPER\ OF\ TRANSACTION\ OF\ PURCHASES}\text{''}
$$

may be abbreviated to

$$
\text{``}\mathtt{NAME\ OF\ SHIPPER}\text{''}
$$

since only one part of the data has been called `SHIPPER`.

These rules of COBOL may be stated more precisely as follows:

a) Each name is immediately preceded by an associated positive integer called its *level number*. A name either refers to an *elementary item* or it is the name of a *group* of one or more items whose names follow. In the latter case, each item of the group must have the same level number, which must be greater than the level number of the group name. (For example, `DATE` and `TRANSACTION` above have level number 2, which is greater than the level number 1 of `SALES`.)
b) To refer to an elementary item or group of items named $A_0$, the general form is

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n,
$$

where $n \ge 0$ and where, for $0 \le j < n$, $A_j$ is the name of some item contained directly or indirectly within a group named $A_{j+1}$. There must be exactly one item $A_0$ satisfying this condition.
c) If the same name $A_0$ appears in several places, there must be a way to refer to each use of the name by using qualification.

As an example of rule (c), the data configuration

$$
\begin{array}{l}
\mathtt{1\ \ AA} \\
\mathtt{\ \ \ 2\ \ BB} \\
\mathtt{\ \ \ \ \ \ 3\ \ CC} \\
\mathtt{\ \ \ \ \ \ 3\ \ DD} \\
\mathtt{\ \ \ 2\ \ CC}
\end{array}
\tag{2}
$$

would not be allowed, since there is no unambiguous way to refer to the second appearance of `CC`. (See exercise 4.)

<!-- [Vol. 1 | Book Page 426 | PDF Page 442] -->

COBOL has another feature that affects compiler writing and the application we are considering, namely an option in the language that makes it possible to refer to many items at once. A COBOL programmer may write

$$
\mathtt{MOVE\ CORRESPONDING}\ \alpha\ \mathtt{TO}\ \beta
$$

which moves all items with corresponding names from data area $\alpha$ to data area $\beta$. For example, the COBOL statement

$$
\mathtt{MOVE\ CORRESPONDING\ DATE\ OF\ SALES\ TO\ DATE\ OF\ PURCHASES}
$$

would mean that the values of `MONTH`, `DAY` and `YEAR` from the `SALES` file are to be moved to the variables `DAY`, `MONTH`, `YEAR` in the `PURCHASES` file. (The relative order of `DAY` and `MONTH` is thereby interchanged.)

The problem we will investigate in this section is to design three algorithms suitable for use in a COBOL compiler, which are to do the following things:

**Operation 1.** To process a description of names and level numbers such as (1), putting the relevant information into tables within the compiler for use in operations 2 and 3.

**Operation 2.** To determine if a given qualified reference, as in rule (b), is valid, and when it is valid to locate the corresponding data item.

**Operation 3.** To find all corresponding pairs of items indicated by a given `CORRESPONDING` statement.

We will assume that our compiler already has a "symbol table subroutine" that will convert an alphabetic name into a link that points to a table entry for that name. (Methods for constructing symbol table algorithms are discussed in detail in Chapter 6.) In addition to the Symbol Table, there is a larger table that contains one entry for each item of data in the COBOL source program that is being compiled; we will call this the *Data Table*.

Clearly, we cannot design an algorithm for operation 1 until we know what kind of information is to be stored in the Data Table, and the form of the Data Table depends on what information we need in order to perform operations 2 and 3; thus we look first at operations 2 and 3.

In order to determine the meaning of the COBOL reference

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n, \qquad n \ge 0,
\tag{3}
$$

we should first look up the name $A_0$ in the Symbol Table. There ought to be a series of links from the Symbol Table entry to all Data Table entries for this name. Then for each Data Table entry we will want a link to the entry for the group item that contains it. Now if there is a further link field from the Data Table items back to the Symbol Table, it is not hard to see how a reference like (3) can be processed. Furthermore, we will want some sort of links from the Data Table entries for group items to the items in the group, in order to locate the pairs indicated by "`MOVE CORRESPONDING`".

<!-- [Vol. 1 | Book Page 427 | PDF Page 443] -->

We have thereby found a potential need for five link fields in each Data Table entry:

`PREV` (a link to the previous entry with the same name, if any);
`PARENT` (a link to the smallest group, if any, containing this item);
`NAME` (a link to the Symbol Table entry for this item);
`CHILD` (a link to the first subitem of a group);
`SIB` (a link to the next subitem in the group containing this item).

It is clear that COBOL data structures like those for `SALES` and `PURCHASES` above are essentially trees; and the `PARENT`, `CHILD`, and `SIB` links that appear here are familiar from our previous study. (The conventional binary tree representation of a tree consists of the `CHILD` and `SIB` links; adding the `PARENT` link gives what we have called a "triply linked tree." The five links above consist of these three tree links together with `PREV` and `NAME`, which superimpose further information on the tree structure.)

Perhaps not all five of these links will turn out to be necessary, or sufficient, but we will try first to design our algorithms under the tentative assumption that Data Table entries will involve these five link fields (plus further information irrelevant to our problems). As an example of the multiple linking used, consider the two COBOL data structures

$$
\begin{array}{l@{\qquad\qquad}l}
\mathtt{1\ \ A} & \mathtt{1\ \ H} \\
\mathtt{\ \ \ 3\ \ B} & \mathtt{\ \ \ 5\ \ F} \\
\mathtt{\ \ \ \ \ \ 7\ \ C} & \mathtt{\ \ \ \ \ \ 8\ \ G} \\
\mathtt{\ \ \ \ \ \ 7\ \ D} & \mathtt{\ \ \ 5\ \ B} \\
\mathtt{\ \ \ 3\ \ E} & \mathtt{\ \ \ 5\ \ C} \\
\mathtt{\ \ \ 3\ \ F} & \mathtt{\ \ \ \ \ \ 9\ \ E} \\
\mathtt{\ \ \ \ \ \ 4\ \ G} & \mathtt{\ \ \ \ \ \ 9\ \ D} \\
& \mathtt{\ \ \ \ \ \ 9\ \ G}
\end{array}
\tag{4}
$$

They would be represented as shown in (5) (with links indicated symbolically). The `LINK` field of each Symbol Table entry points to the most recently encountered Data Table entry for the symbolic name in question.

The first algorithm we require is one that builds the Data Table in such a form. Note the flexibility in choice of level numbers that is allowed by the COBOL rules; the left structure in (4) is completely equivalent to

$$
\begin{array}{l}
\mathtt{1\ \ A} \\
\mathtt{\ \ \ 2\ \ B} \\
\mathtt{\ \ \ \ \ \ 3\ \ C} \\
\mathtt{\ \ \ \ \ \ 3\ \ D} \\
\mathtt{\ \ \ 2\ \ E} \\
\mathtt{\ \ \ 2\ \ F} \\
\mathtt{\ \ \ \ \ \ 3\ \ G}
\end{array}
$$

because level numbers do not have to be sequential.

<!-- [Vol. 1 | Book Page 428 | PDF Page 444] -->

![Equation (5): Symbol Table and Data Table](../../assets/vol1/fig_02_4_eq05_symbol_and_data_table.png)

$$
\begin{array}{t}
\begin{array}{c}
\textit{Symbol Table} \\[4pt]
\begin{array}{r|c|c|}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\phantom{\text{INFO}}} & \multicolumn{1}{c}{\mathtt{LINK}} \\ \cline{2-3}
\text{A:} & & \text{A1} \\ \cline{2-3}
\text{B:} & & \text{B5} \\ \cline{2-3}
\text{C:} & & \text{C5} \\ \cline{2-3}
\text{D:} & & \text{D9} \\ \cline{2-3}
\text{E:} & & \text{E9} \\ \cline{2-3}
\text{F:} & & \text{F5} \\ \cline{2-3}
\text{G:} & & \text{G9} \\ \cline{2-3}
\text{H:} & & \text{H1} \\ \cline{2-3}
\end{array} \\[12pt]
\begin{array}{l}
\text{Empty boxes indicate} \\
\text{additional information} \\
\text{not relevant here}
\end{array}
\end{array}
\qquad
\begin{array}{c}
\textit{Data Table} \\[4pt]
\begin{array}{r|c|c|c|c|c|c|}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\mathtt{PREV}} & \multicolumn{1}{c}{\mathtt{PARENT}} & \multicolumn{1}{c}{\mathtt{NAME}} & \multicolumn{1}{c}{\mathtt{CHILD}} & \multicolumn{1}{c}{\mathtt{SIB}} & \multicolumn{1}{c}{\phantom{\text{EXTRA}}} \\ \cline{2-7}
\text{A1:} & \Lambda & \Lambda & \text{A} & \text{B3} & \text{H1} & \\ \cline{2-7}
\text{B3:} & \Lambda & \text{A1} & \text{B} & \text{C7} & \text{E3} & \\ \cline{2-7}
\text{C7:} & \Lambda & \text{B3} & \text{C} & \Lambda & \text{D7} & \\ \cline{2-7}
\text{D7:} & \Lambda & \text{B3} & \text{D} & \Lambda & \Lambda & \\ \cline{2-7}
\text{E3:} & \Lambda & \text{A1} & \text{E} & \Lambda & \text{F3} & \\ \cline{2-7}
\text{F3:} & \Lambda & \text{A1} & \text{F} & \text{G4} & \Lambda & \\ \cline{2-7}
\text{G4:} & \Lambda & \text{F3} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\text{H1:} & \Lambda & \Lambda & \text{H} & \text{F5} & \Lambda & \\ \cline{2-7}
\text{F5:} & \text{F3} & \text{H1} & \text{F} & \text{G8} & \text{B5} & \\ \cline{2-7}
\text{G8:} & \text{G4} & \text{F5} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\text{B5:} & \text{B3} & \text{H1} & \text{B} & \Lambda & \text{C5} & \\ \cline{2-7}
\text{C5:} & \text{C7} & \text{H1} & \text{C} & \text{E9} & \Lambda & \\ \cline{2-7}
\text{E9:} & \text{E3} & \text{C5} & \text{E} & \Lambda & \text{D9} & \\ \cline{2-7}
\text{D9:} & \text{D7} & \text{C5} & \text{D} & \Lambda & \text{G9} & \\ \cline{2-7}
\text{G9:} & \text{G8} & \text{C5} & \text{G} & \Lambda & \Lambda & \\ \cline{2-7}
\end{array}
\end{array}
\end{array}
\tag{5}
$$

Some sequences of level numbers are illegal, however; for example, if the level number of `D` in (4) were changed to "`6`" (in either place) we would have a meaningless data configuration, violating the rule that all items of a group must have the same number. The following algorithm therefore makes sure that COBOL's rule (a) has not been broken.

**Algorithm A** (*Build Data Table*). This algorithm is given a sequence of pairs $(\mathtt{L}, \mathtt{P})$, where $\mathtt{L}$ is a positive integer "level number" and $\mathtt{P}$ points to a Symbol Table entry, corresponding to COBOL data structures such as (4) above. The algorithm builds a Data Table as in the example (5) above. When $\mathtt{P}$ points to a Symbol Table entry that has not appeared before, $\mathtt{LINK(P)}$ will equal $\Lambda$. This algorithm uses an auxiliary stack that is treated as usual (using either sequential memory location, as in Section 2.2.2, or linked allocation, as in Section 2.2.3).

- **A1.** [Initialize.] Set the stack contents to the single entry $(0, \Lambda)$. (The stack entries throughout this algorithm are pairs $(\mathtt{L}, \mathtt{P})$, where $\mathtt{L}$ is an integer and $\mathtt{P}$ a pointer; as this algorithm proceeds, the stack contains the level number and pointers to the most recent data entries on all levels higher in the tree than the current level. For example, just before encountering the pair "`3 F`" in the example above, the stack would contain

$$
(0, \Lambda) \qquad (1, \text{A1}) \qquad (3, \text{E3})
$$

from bottom to top.)

<!-- [Vol. 1 | Book Page 429 | PDF Page 445] -->

- **A2.** [Next item.] Let $(\mathtt{L}, \mathtt{P})$ be the next data item from the input. If the input is exhausted, however, the algorithm terminates. Set $\mathtt{Q} \Leftarrow \mathtt{AVAIL}$ (that is, let $\mathtt{Q}$ be the location of a new node in which we can put the next Data Table entry).
- **A3.** [Set name links.] Set

$$
\mathtt{PREV(Q)} \leftarrow \mathtt{LINK(P)}, \qquad \mathtt{LINK(P)} \leftarrow \mathtt{Q}, \qquad \mathtt{NAME(Q)} \leftarrow \mathtt{P}.
$$

(This properly sets two of the five links in $\mathtt{NODE(Q)}$. We now want to set `PARENT`, `CHILD`, and `SIB` appropriately.)
- **A4.** [Compare levels.] Let the top entry of the stack be $(\mathtt{L1}, \mathtt{P1})$. If $\mathtt{L1} < \mathtt{L}$, set $\mathtt{CHILD(P1)} \leftarrow \mathtt{Q}$ (or, if $\mathtt{P1} = \Lambda$, set $\mathtt{FIRST} \leftarrow \mathtt{Q}$, where `FIRST` is a variable that will point to the first Data Table entry) and go to A6.
- **A5.** [Remove top level.] If $\mathtt{L1} > \mathtt{L}$, remove the top stack entry, let $(\mathtt{L1}, \mathtt{P1})$ be the new entry that has just come to the top of the stack, and repeat step A5. If $\mathtt{L1} < \mathtt{L}$, signal an error (mixed numbers have occurred on the same level). Otherwise, namely when $\mathtt{L1} = \mathtt{L}$, set $\mathtt{SIB(P1)} \leftarrow \mathtt{Q}$, remove the top stack entry, and let $(\mathtt{L1}, \mathtt{P1})$ be the pair that has just come to the top of the stack.
- **A6.** [Set family links.] Set $\mathtt{PARENT(Q)} \leftarrow \mathtt{P1}$, $\mathtt{CHILD(Q)} \leftarrow \Lambda$, $\mathtt{SIB(Q)} \leftarrow \Lambda$.
- **A7.** [Add to stack.] Place $(\mathtt{L}, \mathtt{Q})$ on top of the stack, and return to step A2. $\blacksquare$

The introduction of an auxiliary stack, as explained in step A1, makes this algorithm so transparent that it needs no further explanation.

The next problem is to locate the Data Table entry corresponding to a reference

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_n, \qquad n \ge 0.
\tag{6}
$$

A good compiler will also check to ensure that such a reference is unambiguous. In this case, a suitable algorithm suggests itself immediately: All we need to do is to run through the list of Data Table entries for the name $A_0$ and make sure that exactly one of these entries matches the stated qualification $A_1, \dots, A_n$.

**Algorithm B** (*Check a qualified reference*). Corresponding to reference (6), a Symbol Table subroutine will find pointers $P_0, P_1, \dots, P_n$ to the Symbol Table entries for $A_0, A_1, \dots, A_n$, respectively.

The purpose of this algorithm is to examine $P_0, P_1, \dots, P_n$ and either to determine that reference (6) is in error, or to set variable $\mathtt{Q}$ to the address of the Data Table entry for the item referred to by (6).

- **B1.** [Initialize.] Set $\mathtt{Q} \leftarrow \Lambda$, $\mathtt{P} \leftarrow \mathtt{LINK}(P_0)$.
- **B2.** [Done?] If $\mathtt{P} = \Lambda$, the algorithm terminates; at this point $\mathtt{Q}$ will equal $\Lambda$ if (6) does not correspond to any Data Table entry. But if $\mathtt{P} \ne \Lambda$, set $\mathtt{S} \leftarrow \mathtt{P}$ and $k \leftarrow 0$. ($\mathtt{S}$ is a pointer variable that will run from $\mathtt{P}$ up the tree through `PARENT` links; $k$ is an integer variable that goes from $0$ to $n$. In practice, the pointers $P_0, \dots, P_n$ would often be kept in a linked list, and instead of $k$, we would substitute a pointer variable that traverses this list; see exercise 5.)

<!-- [Vol. 1 | Book Page 430 | PDF Page 446] -->

- **B3.** [Match complete?] If $k < n$ go on to B4. Otherwise we have found a matching Data Table entry; if $\mathtt{Q} \ne \Lambda$, this is the second entry found, so an error condition is signaled. Set $\mathtt{Q} \leftarrow \mathtt{P}$, $\mathtt{P} \leftarrow \mathtt{PREV(P)}$, and go to B2.
- **B4.** [Increase $k$.] Set $k \leftarrow k + 1$.
- **B5.** [Move up tree.] Set $\mathtt{S} \leftarrow \mathtt{PARENT(S)}$. If $\mathtt{S} = \Lambda$, we have failed to find a match; set $\mathtt{P} \leftarrow \mathtt{PREV(P)}$ and go to B2.
- **B6.** [$A_k$ match?] If $\mathtt{NAME(S)} = P_k$, go to B3, otherwise go to B5. $\blacksquare$

Note that the `CHILD` and `SIB` links are not needed by this algorithm.

![Fig. 40. Algorithm for checking a COBOL reference.](../../assets/vol1/fig_02_40_cobol_reference_algorithm.png)

**Fig. 40.** Algorithm for checking a COBOL reference.

The third and final algorithm that we need concerns "`MOVE CORRESPONDING`"; before we design such an algorithm, we must have a precise definition of what is required. The COBOL statement

$$
\mathtt{MOVE\ CORRESPONDING}\ \alpha\ \mathtt{TO}\ \beta
\tag{7}
$$

where $\alpha$ and $\beta$ are references such as (6) to data items, is an abbreviation for the set of all statements

$$
\mathtt{MOVE}\ \alpha'\ \mathtt{TO}\ \beta'
$$

where there exists an integer $n \ge 0$ and $n$ names $A_0, A_1, \dots, A_{n-1}$ such that

$$
\begin{aligned}
\alpha' &= A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \alpha \\
\beta' &= A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta
\end{aligned}
\tag{8}
$$

and either $\alpha'$ or $\beta'$ is an elementary item (not a group item). Furthermore we require that the first levels of (8) show *complete* qualifications, namely that $A_{j+1}$ be the parent of $A_j$ for $0 \le j < n$; $\alpha'$ and $\beta'$ must be exactly $n$ levels farther down in the tree than $\alpha$ and $\beta$ are.

With respect to our example (4),

$$
\mathtt{MOVE\ CORRESPONDING\ A\ TO\ H}
$$

is therefore an abbreviation for the statements

$$
\begin{array}{l}
\mathtt{MOVE\ B\ OF\ A\ TO\ B\ OF\ H} \\
\mathtt{MOVE\ G\ OF\ F\ OF\ A\ TO\ G\ OF\ F\ OF\ H}
\end{array}
$$

The algorithm to recognize all corresponding pairs $\alpha', \beta'$ is quite interesting although not difficult; we move through the tree whose root is $\alpha$, in preorder,

<!-- [Vol. 1 | Book Page 431 | PDF Page 447] -->

simultaneously looking in the $\beta$ tree for matching names, and skipping over subtrees in which no corresponding elements can possibly occur. The names $A_0, \dots, A_{n-1}$ of (8) are discovered in the opposite order $A_{n-1}, \dots, A_0$.

**Algorithm C** (*Find `CORRESPONDING` pairs*). Given $\mathtt{P0}$ and $\mathtt{Q0}$, which point to Data Table entries for $\alpha$ and $\beta$, respectively, this algorithm successively finds all pairs $(\mathtt{P}, \mathtt{Q})$ of pointers to items $(\alpha', \beta')$ satisfying the constraints mentioned above.

- **C1.** [Initialize.] Set $\mathtt{P} \leftarrow \mathtt{P0}$, $\mathtt{Q} \leftarrow \mathtt{Q0}$. (In the remainder of this algorithm, the pointer variables $\mathtt{P}$ and $\mathtt{Q}$ will walk through trees having the respective roots $\alpha$ and $\beta$.)
- **C2.** [Elementary?] If $\mathtt{CHILD(P)} = \Lambda$ or $\mathtt{CHILD(Q)} = \Lambda$, output $(\mathtt{P}, \mathtt{Q})$ as one of the desired pairs and go to C5. Otherwise set $\mathtt{P} \leftarrow \mathtt{CHILD(P)}$, $\mathtt{Q} \leftarrow \mathtt{CHILD(Q)}$. (In this step, $\mathtt{P}$ and $\mathtt{Q}$ point to items $\alpha'$ and $\beta'$ satisfying (8), and we wish to $\mathtt{MOVE}\ \alpha'\ \mathtt{TO}\ \beta'$ if and only if either $\alpha'$ or $\beta'$ (or both) is an elementary item.)
- **C3.** [Match name.] (Now $\mathtt{P}$ and $\mathtt{Q}$ point to data items that have respective qualifications of the forms

$$
A_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \alpha
$$

and

$$
B_0\ \mathtt{OF}\ A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta.
$$

The object is to see if we can make $B_0 = A_0$ by examining all the names of the group $A_1\ \mathtt{OF}\ \dots\ \mathtt{OF}\ A_{n-1}\ \mathtt{OF}\ \beta$.) If $\mathtt{NAME(P)} = \mathtt{NAME(Q)}$, go to C2 (a match has been found). Otherwise, if $\mathtt{SIB(Q)} \ne \Lambda$, set $\mathtt{Q} \leftarrow \mathtt{SIB(Q)}$ and repeat step C3. (If $\mathtt{SIB(Q)} = \Lambda$, no matching name is present in the group, and we continue on to step C4.)
- **C4.** [Move on.] If $\mathtt{SIB(P)} \ne \Lambda$, set $\mathtt{P} \leftarrow \mathtt{SIB(P)}$ and $\mathtt{Q} \leftarrow \mathtt{CHILD(PARENT(Q))}$, and go back to C3. If $\mathtt{SIB(P)} = \Lambda$, set $\mathtt{P} \leftarrow \mathtt{PARENT(P)}$ and $\mathtt{Q} \leftarrow \mathtt{PARENT(Q)}$.
- **C5.** [Done?] If $\mathtt{P} = \mathtt{P0}$, the algorithm terminates; otherwise go to C4. $\blacksquare$

A flow chart for this algorithm is shown in Fig. 41. A proof that this algorithm is valid can readily be constructed by induction on the size of the trees involved (see exercise 9).

![Fig. 41. Algorithm for "MOVE CORRESPONDING."](../../assets/vol1/fig_02_41_move_corresponding_algorithm.png)

**Fig. 41.** Algorithm for "`MOVE CORRESPONDING.`"

<!-- [Vol. 1 | Book Page 432 | PDF Page 448] -->

At this point it is worthwhile to study the ways in which the five link fields `PREV`, `PARENT`, `NAME`, `CHILD`, and `SIB` are used by Algorithms B and C. The striking feature is that these five links constitute a "complete set" in the sense that Algorithms B and C do virtually the minimum amount of work as they move through the Data Table. Whenever they need to refer to another Data Table entry, its address is immediately available; there is no need to conduct a search. It would be difficult to imagine how Algorithms B and C could possibly be made any faster if any additional link information were present in the table. (See exercise 11, however.)

Each link field may be viewed as a *clue* to the program, planted there in order to make the algorithms run faster. (Of course, the algorithm that builds the tables, Algorithm A, runs correspondingly slower, since it has more links to fill in. But table-building is done only once.) It is clear, on the other hand, that the Data Table constructed above contains much redundant information. Let us consider what would happen if we were to *delete* certain of the link fields.

The `PREV` link, while not used in Algorithm C, is extremely important for Algorithm B, and it seems to be an essential part of any COBOL compiler unless lengthy searches are to be carried out. A field that links together all items of the same name therefore seems essential for efficiency. We could perhaps modify the strategy slightly and adopt circular linking instead of terminating each list with $\Lambda$, but there is no reason to do this unless other link fields are changed or eliminated.

The `PARENT` link is used in both Algorithms B and C, although its use in Algorithm C could be avoided if we used an auxiliary stack in that algorithm, or if we augmented `SIB` so that thread links are included (as in Section 2.3.2). So we see that the `PARENT` link has been used in an essential way only in Algorithm B. If the `SIB` link were threaded, so that the items that now have $\mathtt{SIB} = \Lambda$ would have $\mathtt{SIB} = \mathtt{PARENT}$ instead, it would be possible to locate the parent of any data item by following the `SIB` links; the added thread links could be distinguished either by having a new `TAG` field in each node that says whether the `SIB` link is a thread, or by the condition "$\mathtt{SIB(P)} < \mathtt{P}$" if the Data Table entries are kept consecutively in memory in order of appearance. This would mean a short search would be necessary in step B5, and the algorithm would be correspondingly slower.

The `NAME` link is used by the algorithms only in steps B6 and C3. In both cases we could make the tests "$\mathtt{NAME(S)} = P_k$", "$\mathtt{NAME(P)} = \mathtt{NAME(Q)}$" in other ways if the `NAME` link were not present (see exercise 10), but this would significantly slow down the inner loops of both Algorithms B and C. Here again we see a trade-off between the space for a link and the speed of the algorithms. (The speed of Algorithm C is not especially significant in COBOL compilers, when typical uses of `MOVE CORRESPONDING` are considered; but Algorithm B should be fast.) Experience indicates that other important uses are found for the `NAME` link within a COBOL compiler, especially in printing diagnostic information.

Algorithm A builds the Data Table step by step, and it never has occasion to return a node to the pool of available storage; so we usually find that Data Table entries take consecutive memory locations in the order of appearance of

<!-- [Vol. 1 | Book Page 433 | PDF Page 449] -->

the data items in the COBOL source program. Thus in our example (5), locations A1, B3, $\dots$ would follow each other. This sequential nature of the Data Table leads to certain simplifications; for example, the `CHILD` link of each node is either $\Lambda$ or it points to the node immediately following, so `CHILD` can be reduced to a 1-bit field. Alternatively, `CHILD` could be removed in favor of a test if $\mathtt{PARENT}(\mathtt{P} + c) = \mathtt{P}$, where $c$ is the node size in the Data Table.

Thus the five link fields are not all essential, although they are helpful from the standpoint of speed in Algorithms B and C. This situation is fairly typical of most multilinked structures.

It is interesting to note that at least half a dozen people writing COBOL compilers in the early 1960s arrived independently at this same way to maintain a Data Table using five links (or four of the five, usually with the `CHILD` link missing). The first publication of such a technique was by H. W. Lawson, Jr. [*ACM National Conference Digest* (Syracuse, N.Y.: 1962)]. But in 1965 an ingenious technique for achieving the effects of Algorithms B and C, using only two link fields and sequential storage of the Data Table, without a very great decrease in speed, was introduced by David Dahm; see exercises 12 through 14.

## EXERCISES

**1.** $[00]$ Considering COBOL data configurations as tree structures, are the data items listed by a COBOL programmer in preorder, postorder, or neither of those orders?

**2.** $[10]$ Comment about the running time of Algorithm A.

**3.** $[22]$ The PL/I language accepts data structures like those in COBOL, except that any sequence of level numbers is possible. For example, the sequence

$$
\begin{array}{l@{\qquad}c@{\qquad}l}
\mathtt{1\ \ A} & & \mathtt{1\ \ A} \\
\mathtt{\ \ \ 3\ \ B} & & \mathtt{\ \ \ 2\ \ B} \\
\mathtt{\ \ \ \ \ \ 5\ \ C} & \text{is equivalent to} & \mathtt{\ \ \ \ \ \ 3\ \ C} \\
\mathtt{\ \ \ \ \ \ 4\ \ D} & & \mathtt{\ \ \ \ \ \ 3\ \ D} \\
\mathtt{\ \ \ 2\ \ E} & & \mathtt{\ \ \ 2\ \ E}
\end{array}
$$

In general, rule (a) is modified to read, "The items of a group must have a sequence of nonincreasing level numbers, all of which are greater than the level number of the group name." What modifications to Algorithm A would change it from the COBOL convention to this PL/I convention?

**► 4.** $[26]$ Algorithm A does not detect the error if a COBOL programmer violates rule (c) stated in the text. How should Algorithm A be modified so that only data structures satisfying rule (c) will be accepted?

**5.** $[20]$ In practice, Algorithm B may be given a linked list of Symbol Table references as input, instead of what we called "$P_0, P_1, \dots, P_n$." Let $\mathtt{T}$ be a pointer variable such that

$$
\mathtt{INFO(T)} \equiv P_0, \quad \mathtt{INFO(RLINK(T))} \equiv P_1, \quad \dots, \quad \mathtt{INFO}(\mathtt{RLINK}^{[n]}(\mathtt{T})) \equiv P_n, \quad \mathtt{RLINK}^{[n+1]}(\mathtt{T}) = \Lambda.
$$

Show how to modify Algorithm B so that it uses such a linked list as input.

**6.** $[23]$ The PL/I language accepts data structures much like those in COBOL, but does not make the restriction of rule (c); instead, we have the rule that a qualified reference (3) is unambiguous if it shows "complete" qualification—that is, if $A_{i+1}$ is

<!-- [Vol. 1 | Book Page 434 | PDF Page 450] -->

the parent of $A_j$ for $0 \le j < n$, and if $A_n$ has no parent. Rule (c) is now weakened to the simple condition that no two items of a group may have the same name. The second "`CC`" in (2) would be referred to as "`CC OF AA`" without ambiguity; the three data items

$$
\begin{array}{l}
\mathtt{1\ \ A} \\
\mathtt{\ \ \ 2\ \ A} \\
\mathtt{\ \ \ \ \ \ 3\ \ A}
\end{array}
$$

would be referred to as "`A`", "`A OF A`", "`A OF A OF A`" with respect to the PL/I convention just stated. (*Note:* Actually the word "`OF`" is replaced by a period in PL/I, and the order is reversed; "`CC OF AA`" is really written "`AA.CC`" in PL/I, but this is not important for the purposes of the present exercise.) Show how to modify Algorithm B so that it follows the PL/I convention.

**7.** $[15]$ Given the data structures in (1), what does the COBOL statement "`MOVE CORRESPONDING SALES TO PURCHASES`" mean?

**8.** $[10]$ Under what circumstances is "`MOVE CORRESPONDING` $\alpha$ `TO` $\beta$" exactly the same as "`MOVE` $\alpha$ `TO` $\beta$", according to the definition in the text?

**9.** $[M23]$ Prove that Algorithm C is correct.

**10.** $[23]$ (a) How could the test "$\mathtt{NAME(S)} = P_k$" in step B6 be performed if there were no `NAME` link in the Data Table nodes? (b) How could the test "$\mathtt{NAME(P)} = \mathtt{NAME(Q)}$" in step C3 be performed if there were no `NAME` link in the Data Table entries? (Assume that all other links are present as in the text.)

**► 11.** $[23]$ What additional links or changes in the strategy of the algorithms of the text could make Algorithm B or Algorithm C faster?

**12.** $[25]$ (D. M. Dahm.) Consider representing the Data Table in sequential locations with just two links for each item:

`PREV` (as in the text);
`SCOPE` (a link to the last elementary item in this group).

We have $\mathtt{SCOPE(P)} = \mathtt{P}$ if and only if $\mathtt{NODE(P)}$ represents an elementary item. For example, the Data Table of (5) would be replaced by

$$
\begin{array}{r@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c@{\qquad\qquad}r@{\quad}c@{\quad}c}
& \mathtt{PREV} & \mathtt{SCOPE} & & \mathtt{PREV} & \mathtt{SCOPE} & & \mathtt{PREV} & \mathtt{SCOPE} \\[2pt]
\text{A1:} & \Lambda & \text{G4} & \text{F3:} & \Lambda & \text{G4} & \text{B5:} & \text{B3} & \text{B5} \\
\text{B3:} & \Lambda & \text{D7} & \text{G4:} & \Lambda & \text{G4} & \text{C5:} & \text{C7} & \text{G9} \\
\text{C7:} & \Lambda & \text{C7} & \text{H1:} & \Lambda & \text{G9} & \text{E9:} & \text{E3} & \text{E9} \\
\text{D7:} & \Lambda & \text{D7} & \text{F5:} & \text{F3} & \text{G8} & \text{D9:} & \text{D7} & \text{D9} \\
\text{E3:} & \Lambda & \text{E3} & \text{G8:} & \text{G4} & \text{G8} & \text{G9:} & \text{G8} & \text{G9}
\end{array}
$$

(Compare with (5) of Section 2.3.3.) Notice that $\mathtt{NODE(P)}$ is part of the tree below $\mathtt{NODE(Q)}$ if and only if $\mathtt{Q} < \mathtt{P} \le \mathtt{SCOPE(Q)}$. Design an algorithm that performs the function of Algorithm B when the Data Table has this format.

**► 13.** $[24]$ Give an algorithm to substitute for Algorithm A when the Data Table is to have the format shown in exercise 12.

**► 14.** $[28]$ Give an algorithm to substitute for Algorithm C when the Data Table has the format shown in exercise 12.

**15.** $[25]$ (David S. Wise.) Reformulate Algorithm A so that no extra storage is used for the stack. [*Hint:* The `SIB` fields of all nodes pointed to by the stack are $\Lambda$ in the present formulation.]
