<!-- [Vol. 1 | Book Page 232 | PDF Page 248] -->

# CHAPTER TWO: INFORMATION STRUCTURES

> *I think that I shall never see*  
> *A poem lovely as a tree.*  
> — JOYCE KILMER (1913)

> *Yea, from the table of my memory*  
> *I'll wipe away all trivial fond records.*  
> — *Hamlet* (Act I, Scene 5, Line 98)

---

## 2.1. INTRODUCTION

COMPUTER PROGRAMS usually operate on tables of information. In most cases these tables are not simply amorphous masses of numerical values; they involve important *structural relationships* between the data elements.

In its simplest form, a table might be a linear list of elements, when its relevant structural properties might include the answers to such questions as: Which element is first in the list? Which is last? Which elements precede and follow a given one? How many elements are in the list? A lot can be said about structure even in this apparently simple case (see Section 2.2).

In more complicated situations, the table might be a two-dimensional array (a matrix or grid, having both a row and a column structure), or it might be an $n$-dimensional array for higher values of $n$; it might be a tree structure, representing hierarchical or branching relationships; or it might be a complex multilinked structure with a great many interconnections, such as we may find in a human brain.

In order to use a computer properly, we need to understand the structural relationships present within data, as well as the basic techniques for representing and manipulating such structure within a computer.

The present chapter summarizes the most important facts about information structures: the static and dynamic properties of different kinds of structure; means for storage allocation and representation of structured data; and efficient algorithms for creating, altering, accessing, and destroying structural information. In the course of this study, we will also work out several important examples that illustrate the application of such methods to a wide variety of problems. The examples include topological sorting, polynomial arithmetic, discrete system simulation, sparse matrix transformation, algebraic formula manipulation, and applications to the writing of compilers and operating systems. Our concern will be almost entirely with structure as represented *inside* a computer; the

<!-- [Vol. 1 | Book Page 233 | PDF Page 249] -->

conversion from external to internal representations is the subject of Chapters 9 and 10.

Much of the material we will discuss is often called "List processing," since a number of programming systems such as LISP have been designed to facilitate working with general kinds of structures called *Lists*. (When the word "list" is capitalized in this chapter, it is being used in a technical sense to denote a particular type of structure that is highlighted in Section 2.3.5.) Although List processing systems are useful in a large number of situations, they impose constraints on the programmer that are often unnecessary; it is usually better to use the methods of this chapter directly in one's own programs, tailoring the data format and the processing algorithms to the particular application. Many people unfortunately still feel that List processing techniques are quite complicated (so that it is necessary to use someone else's carefully written interpretive system or a prefabricated set of subroutines), and that List processing must be done only in a certain fixed way. We will see that there is nothing magic, mysterious, or difficult about the methods for dealing with complex structures; these techniques are an important part of every programmer's repertoire, and we can use them easily whether we are writing a program in assembly language or in an algebraic language like FORTRAN, C, or JAVA.

We will illustrate methods of dealing with information structures in terms of the `MIX` computer. A reader who does not care to look through detailed `MIX` programs should at least study the ways in which structural information is represented in `MIX`'s memory.

It is important at this point to define several terms and notations that we will be using frequently from now on. The information in a table consists of a set of *nodes* (called "records," "entities," or "beads" by some authors); we will occasionally say "item" or "element" instead of "node." Each node consists of one or more consecutive words of the computer memory, divided into named parts called *fields*. In the simplest case, a node is just one word of memory, and it has just one field comprising that whole word. As a more interesting example, suppose the elements of our table are intended to represent playing cards; we might have two-word nodes broken into five fields, `TAG`, `SUIT`, `RANK`, `NEXT`, and `TITLE`:

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & \texttt{TAG} & \texttt{SUIT} & \texttt{RANK} & \quad\texttt{NEXT}\quad \\
\hline
+ & \multicolumn{4}{c|}{\texttt{TITLE}} \\
\hline
\end{array} \tag{1}$$

(This format reflects the contents of two `MIX` words. Recall that a `MIX` word consists of five bytes and a sign; see Section 1.3.1. In this example we assume that the signs are $+$ in each word.) The *address* of a node, also called a *link*, *pointer*, or *reference* to that node, is the memory location of its first word. The address is often taken relative to some base location, but in this chapter for simplicity we will take the address to be an absolute memory location.

The contents of any field within a node may represent numbers, alphabetic characters, links, or anything else the programmer may desire. In connection with the example above, we might wish to represent a pile of cards that might

<!-- [Vol. 1 | Book Page 234 | PDF Page 250] -->

appear in a game of solitaire: $\texttt{TAG} = 1$ means that the card is face down, $\texttt{TAG} = 0$ means that it is face up; $\texttt{SUIT} = 1, 2, 3,$ or $4$ for clubs, diamonds, hearts, or spades, respectively; $\texttt{RANK} = 1, 2, \dots, 13$ for ace, deuce, $\dots$, king; `NEXT` is a *link* to the card *below* this one in the pile; and `TITLE` is a five-character alphabetic name of this card, for use in printouts. A typical pile might look like this:

![Actual cards and Computer representation (2)](../../assets/vol1/fig_02_01_card_pile_representation.png)

$$(2)$$

The memory locations in the computer representation are shown here as $100$, $386$, and $242$; they could have been any other numbers as far as this example is concerned, since each card links to the one below it. Notice the special link "$\Lambda$" in node $100$; we use *the capital Greek letter Lambda to denote the null link*, the link to no node. The null link $\Lambda$ appears in node $100$ since the $10$ of clubs is the bottom card of the pile. Within the machine, $\Lambda$ is represented by some easily recognizable value that cannot be the address of a node. We will generally assume that no node appears in location $0$; consequently, $\Lambda$ will almost always be represented as the link value $0$ in `MIX` programs.

The introduction of links to other elements of data is an extremely important idea in computer programming; links are the key to the representation of complex structures. When displaying computer representations of nodes it is usually convenient to represent links by arrows, so that example $(2)$ would appear thus:

![Linked list representation of card pile (3)](../../assets/vol1/fig_02_01_card_pile_links.png)

$$(3)$$

The actual locations $242$, $386$, and $100$ (which are irrelevant anyway) no longer appear in representation $(3)$. Electrical circuit notation for a "grounded" wire is used to indicate a null link, shown here at the right of the diagram. Notice also that $(3)$ indicates the top card by an arrow from "`TOP`"; here `TOP` is a *link variable*, often called a pointer variable, namely a variable whose value is a link. All references to nodes in a program are made directly through link variables (or link constants), or indirectly through link fields in other nodes.

<!-- [Vol. 1 | Book Page 235 | PDF Page 251] -->

Now we come to the most important part of the notation, the means of referring to fields within nodes. This is done simply by giving the name of the field followed by a link to the desired node in parentheses; for example in $(1)$, $(2)$, and $(3)$ we have

$$\begin{aligned}
\texttt{RANK}(100) &= 10; & \texttt{SUIT(TOP)} &= 2; \\
\texttt{TITLE(TOP)} &= \text{"\texttt{␣␣2␣D}"}; & \texttt{RANK(NEXT(TOP))} &= 3.
\end{aligned} \tag{4}$$

The reader should study these examples carefully, since such field notations will be used in many algorithms of this chapter and the following chapters. To make the ideas clearer, we will now state a simple algorithm for placing a new card face up on top of the pile, assuming that `NEWCARD` is a link variable whose value is a link to the new card:

- **A1.** Set $\texttt{NEXT(NEWCARD)} \leftarrow \texttt{TOP}$. (This puts the appropriate link into the new card node.)
- **A2.** Set $\texttt{TOP} \leftarrow \texttt{NEWCARD}$. (This keeps `TOP` pointing to the top of the pile.)
- **A3.** Set $\texttt{TAG(TOP)} \leftarrow 0$. (This marks the card as "face up.") $\blacksquare$

Another example is the following algorithm, which counts the number of cards currently in the pile:

- **B1.** Set $\texttt{N} \leftarrow 0$, $\texttt{X} \leftarrow \texttt{TOP}$. (Here `N` is an integer variable, `X` is a link variable.)
- **B2.** If $\texttt{X} = \Lambda$, stop; `N` is the number of cards in the pile.
- **B3.** Set $\texttt{N} \leftarrow \texttt{N} + 1$, $\texttt{X} \leftarrow \texttt{NEXT(X)}$, and go back to step B2. $\blacksquare$

Notice that we are using symbolic names for two quite different things in these algorithms: as names of *variables* (`TOP`, `NEWCARD`, `N`, `X`) and as names of *fields* (`TAG`, `NEXT`). These two usages must not be confused. If `F` is a field name and $\texttt{L} \ne \Lambda$ is a link, then $\texttt{F(L)}$ is a variable; but `F` itself is not a variable — it does not possess a value unless it is qualified by a nonnull link.

Two further notations are used, to convert between addresses and the values stored there, when we are discussing low-level machine details:

- a) `CONTENTS` always denotes a full-word field of a one-word node. Thus `CONTENTS(1000)` denotes the value stored in memory location $1000$; it is a variable having this value. If `V` is a link variable, `CONTENTS(V)` denotes the value pointed to by `V` (not the value `V` itself).
- b) If `V` is the name of some value held in a memory cell, `LOC(V)` denotes the address of that cell. Consequently, if `V` is a variable whose value is stored in a full word of memory, we have $\texttt{CONTENTS(LOC(V))} = \texttt{V}$.

It is easy to transform this notation into `MIXAL` assembly language code, although `MIXAL`'s notation is somewhat backwards. The values of link variables are put into index registers, and the partial-field capability of `MIX` is used to refer

<!-- [Vol. 1 | Book Page 236 | PDF Page 252] -->

to the desired field. For example, Algorithm A above could be written thus:

$$\begin{array}{lll@{\qquad}l}
\texttt{NEXT} & \texttt{EQU} & \texttt{4:5} & \text{Definition of the \texttt{NEXT}} \\
\texttt{TAG} & \texttt{EQU} & \texttt{1:1} & \quad\text{and \texttt{TAG} fields for the assembler} \\
& \texttt{LD1} & \texttt{NEWCARD} & \underline{\text{A1.}}\ \text{rI1} \leftarrow \texttt{NEWCARD}. \\
& \texttt{LDA} & \texttt{TOP} & \phantom{\underline{\text{A1.}}\ }\text{rA} \leftarrow \texttt{TOP}. \\
& \texttt{STA} & \texttt{0,1(NEXT)} & \phantom{\underline{\text{A1.}}\ }\texttt{NEXT}(\text{rI1}) \leftarrow \text{rA}. \\
& \texttt{ST1} & \texttt{TOP} & \underline{\text{A2.}}\ \texttt{TOP} \leftarrow \text{rI1}. \\
& \texttt{STZ} & \texttt{0,1(TAG)} & \underline{\text{A3.}}\ \texttt{TAG}(\text{rI1}) \leftarrow 0.\quad \blacksquare
\end{array} \tag{5}$$

The ease and efficiency with which these operations can be carried out in a computer is the primary reason for the importance of the "linked memory" concept.

Sometimes we have a single variable that denotes a whole node; its value is a sequence of fields instead of just one field. Thus we might write

$$\texttt{CARD} \leftarrow \texttt{NODE(TOP)}, \tag{6}$$

where `NODE` is a field specification just like `CONTENTS`, except that it refers to an entire node, and where `CARD` is a variable that assumes structured values like those in $(1)$. If there are $c$ words in a node, the notation $(6)$ is an abbreviation for the $c$ low-level assignments

$$\texttt{CONTENTS(LOC(CARD)} + j\texttt{)} \leftarrow \texttt{CONTENTS(TOP} + j\texttt{)}, \qquad 0 \le j < c. \tag{7}$$

There is an important distinction between assembly language and the notation used in algorithms. Since assembly language is close to the machine's internal language, the symbols used in `MIXAL` programs stand for addresses instead of values. Thus in the left-hand columns of $(5)$, the symbol `TOP` actually denotes the *address* where the pointer to the top card appears in memory; but in $(6)$ and $(7)$ and in the remarks at the right of $(5)$, it denotes the *value* of `TOP`, namely the address of the top card node. This difference between assembly language and higher-level language is a frequent source of confusion for beginning programmers, so the reader is urged to work exercise 7. The other exercises also provide useful drills on the notational conventions introduced in this section.

### EXERCISES

**1.** $[04]$ In the situation depicted in $(3)$, what is the value of (a) `SUIT(NEXT(TOP))`; (b) `NEXT(NEXT(NEXT(TOP)))`?

**2.** $[10]$ The text points out that in many cases $\texttt{CONTENTS(LOC(V))} = \texttt{V}$. Under what conditions do we have $\texttt{LOC(CONTENTS(V))} = \texttt{V}$?

**3.** $[11]$ Give an algorithm that essentially undoes the effect of Algorithm A: It removes the top card of the pile (if the pile is not empty) and sets `NEWCARD` to the address of this card.

**4.** $[18]$ Give an algorithm analogous to Algorithm A, except that it puts the new card *face down* at the *bottom* of the pile. (The pile may be empty.)

**► 5.** $[21]$ Give an algorithm that essentially undoes the effect of exercise 4: Assuming that the pile is not empty and that its bottom card is face down, your algorithm should

<!-- [Vol. 1 | Book Page 237 | PDF Page 253] -->

remove the bottom card and make `NEWCARD` link to it. (This algorithm is sometimes called "cheating" in solitaire games.)

**6.** $[06]$ In the playing card example, suppose that `CARD` is the name of a variable whose value is an entire node as in $(6)$. The operation $\texttt{CARD} \leftarrow \texttt{NODE(TOP)}$ sets the fields of `CARD` respectively equal to those of the top of the pile. After this operation, which of the following notations stands for the suit of the top card? (a) `SUIT(CARD)`; (b) `SUIT(LOC(CARD))`; (c) `SUIT(CONTENTS(CARD))`; (d) `SUIT(TOP)`?

**7.** $[04]$ In the text's example `MIX` program, $(5)$, the link variable `TOP` is stored in the `MIX` computer word whose assembly language name is `TOP`. Given the field structure $(1)$, which of the following sequences of code brings the quantity `NEXT(TOP)` into register A? Explain why the other sequence is incorrect.

$$\begin{array}{ll@{\qquad\qquad}ll}
\text{a)} & \texttt{LDA\ \ TOP(NEXT)} & \text{b)} & \texttt{LD1\ \ TOP} \\
& & & \texttt{LDA\ \ 0,1(NEXT)}
\end{array}$$

**8.** $[18]$ Write a `MIX` program corresponding to Algorithm B.

**9.** $[23]$ Write a `MIX` program that prints out the alphabetic names of the current contents of the card pile, starting at the top card, with one card per line, and with parentheses around cards that are face down.
