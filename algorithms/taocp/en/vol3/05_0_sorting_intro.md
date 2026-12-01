<!-- [Vol. 3 | Book Page 1 | PDF Page 12] -->

# CHAPTER FIVE: SORTING

> *There is nothing more difficult to take in hand,*
> *more perilous to conduct, or more uncertain in its success,*
> *than to take the lead in the introduction of*
> *a new order of things.*
> — NICCOLÒ MACHIAVELLI, *The Prince* (1951)

> *"But you can't look up all those license*
> *numbers in time," Drake objected.*
> *"We don't have to, Paul. We merely arrange a list*
> *and look for duplications."*
> — PERRY MASON, in *The Case of the Angry Mourner* (1951)

> *"Treesort" Computer — With this new 'computer-approach'*
> *to nature study you can quickly identify over 260*
> *different trees of U.S., Alaska, and Canada,*
> *even palms, desert trees, and other exotics.*
> *To sort, you simply insert the needle.*
> — Catalog of Edmund Scientific Company (1964)

IN THIS CHAPTER we shall study a topic that arises frequently in programming: the rearrangement of items into ascending or descending order. Imagine how hard it would be to use a dictionary if its words were not alphabetized! We will see that, in a similar way, the order in which items are stored in computer memory often has a profound influence on the speed and simplicity of algorithms that manipulate those items.

Although dictionaries of the English language define "sorting" as the process of separating or arranging things according to class or kind, computer programmers traditionally use the word in the much more special sense of marshaling things into ascending or descending order. The process should perhaps be called *ordering*, not sorting; but anyone who tries to call it "ordering" is soon led into confusion because of the many different meanings attached to that word. Consider the following sentence, for example: "Since only two of our tape drives were in working order, I was ordered to order more tape units in short order, in order to order the data several orders of magnitude faster." Mathematical terminology abounds with still more senses of order (the order of a group, the order of a permutation, the order of a branch point, relations of order, etc., etc.). Thus we find that the word "order" can lead to chaos.

Some people have suggested that "sequencing" would be the best name for the process of sorting into order; but this word often seems to lack the right

<!-- [Vol. 3 | Book Page 2 | PDF Page 13] -->

connotation, especially when equal elements are present, and it occasionally conflicts with other terminology. It is quite true that "sorting" is itself an overused word ("I was sort of out of sorts after sorting that sort of data"), but it has become firmly established in computing parlance. Therefore we shall use the word "sorting" chiefly in the strict sense of sorting into order, without further apologies.

Some of the most important applications of sorting are:

a) *Solving the "togetherness" problem*, in which all items with the same identification are brought together. Suppose that we have 10000 items in arbitrary order, many of which have equal values; and suppose that we want to rearrange the data so that all items with equal values appear in consecutive positions. This is essentially the problem of sorting in the older sense of the word; and it can be solved easily by sorting the file in the new sense of the word, so that the values are in ascending order, $v_1 \le v_2 \le \dots \le v_{10000}$. The efficiency achievable in this procedure explains why the original meaning of "sorting" has changed.

b) *Matching items in two or more files.* If several files have been sorted into the same order, it is possible to find all of the matching entries in one sequential pass through them, without backing up. This is the principle that Perry Mason used to help solve a murder case (see the quotation at the beginning of this chapter). We can usually process a list of information most quickly by traversing it in sequence from beginning to end, instead of skipping around at random in the list, unless the entire list is small enough to fit in a high-speed random-access memory. Sorting makes it possible to use sequential accessing on large files, as a feasible substitute for direct addressing.

c) *Searching for information by key values.* Sorting is also an aid to searching, as we shall see in Chapter 6, hence it helps us make computer output more suitable for human consumption. In fact, a listing that has been sorted into alphabetic order often looks quite authoritative even when the associated numerical information has been incorrectly computed.

Although sorting has traditionally been used mostly for business data processing, it is actually a basic tool that every programmer should keep in mind for use in a wide variety of situations. We have discussed its use for simplifying algebraic formulas, in exercise 2.3.2–17. The exercises below illustrate the diversity of typical applications.

One of the first large-scale software systems to demonstrate the versatility of sorting was the LARC Scientific Compiler developed by J. Erdwinn, D. E. Ferguson, and their associates at Computer Sciences Corporation in 1960. This optimizing compiler for an extended FORTRAN language made heavy use of sorting so that the various compilation algorithms were presented with relevant parts of the source program in a convenient sequence. The first pass was a lexical scan that divided the FORTRAN source code into individual tokens, each representing an identifier or a constant or an operator, etc. Each token was assigned several sequence numbers; when sorted on the name and an appropriate sequence number, all the uses of a given identifier were brought together. The

<!-- [Vol. 3 | Book Page 3 | PDF Page 14] -->

"defining entries" by which a user would specify whether an identifier stood for a function name, a parameter, or a dimensioned variable were given low sequence numbers, so that they would appear first among the tokens having a given identifier; this made it easy to check for conflicting usage and to allocate storage with respect to `EQUIVALENCE` declarations. The information thus gathered about each identifier was now attached to each token; in this way no "symbol table" of identifiers needed to be maintained in the high-speed memory. The updated tokens were then sorted on another sequence number, which essentially brought the source program back into its original order except that the numbering scheme was cleverly designed to put arithmetic expressions into a more convenient "Polish prefix" form. Sorting was also used in later phases of compilation, to facilitate loop optimization, to merge error messages into the listing, etc. In short, the compiler was designed so that virtually all the processing could be done sequentially from files that were stored in an auxiliary drum memory, since appropriate sequence numbers were attached to the data in such a way that it could be sorted into various convenient arrangements.

Computer manufacturers of the 1960s estimated that more than 25 percent of the running time on their computers was spent on sorting, when all their customers were taken into account. In fact, there were many installations in which the task of sorting was responsible for more than half of the computing time. From these statistics we may conclude that either (i) there are many important applications of sorting, or (ii) many people sort when they shouldn't, or (iii) inefficient sorting algorithms have been in common use. The real truth probably involves all three of these possibilities, but in any event we can see that sorting is worthy of serious study, as a practical matter.

Even if sorting were almost useless, there would be plenty of rewarding reasons for studying it anyway! The ingenious algorithms that have been discovered show that sorting is an extremely interesting topic to explore in its own right. Many fascinating unsolved problems remain in this area, as well as quite a few solved ones.

From a broader perspective we will find also that sorting algorithms make a valuable *case study* of how to attack computer programming problems in general. Many important principles of data structure manipulation will be illustrated in this chapter. We will be examining the evolution of various sorting techniques in an attempt to indicate how the ideas were discovered in the first place. By extrapolating this case study we can learn a good deal about strategies that help us design good algorithms for other computer problems.

Sorting techniques also provide excellent illustrations of the general ideas involved in the *analysis of algorithms*—the ideas used to determine performance characteristics of algorithms so that an intelligent choice can be made between competing methods. Readers who are mathematically inclined will find quite a few instructive techniques in this chapter for estimating the speed of computer algorithms and for solving complicated recurrence relations. On the other hand, the material has been arranged so that readers without a mathematical bent can safely skip over these calculations.

<!-- [Vol. 3 | Book Page 4 | PDF Page 15] -->

Before going on, we ought to define our problem a little more clearly, and introduce some terminology. We are given $N$ items

$$R_1, R_2, \dots, R_N$$

to be sorted; we shall call them *records*, and the entire collection of $N$ records will be called a *file*. Each record $R_j$ has a *key*, $K_j$, which governs the sorting process. Additional data, besides the key, is usually also present; this extra "satellite information" has no effect on sorting except that it must be carried along as part of each record.

An ordering relation "$<$" is specified on the keys so that the following conditions are satisfied for any key values $a$, $b$, $c$:
- **i)** Exactly one of the possibilities $a < b$, $a = b$, $b < a$ is true. (This is called the law of trichotomy.)
- **ii)** If $a < b$ and $b < c$, then $a < c$. (This is the familiar law of transitivity.)

Properties (i) and (ii) characterize the mathematical concept of *linear ordering*, also called *total ordering*. Any relationship "$<$" satisfying these two properties can be sorted by most of the methods to be mentioned in this chapter, although some sorting techniques are designed to work only with numerical or alphabetic keys that have the usual ordering.

The goal of sorting is to determine a permutation $p(1) p(2) \dots p(N)$ of the indices $\{1, 2, \dots, N\}$ that will put the keys into nondecreasing order:

$$K_{p(1)} \le K_{p(2)} \le \dots \le K_{p(N)}. \tag{1}$$

The sorting is called *stable* if we make the further requirement that records with equal keys should retain their original relative order. In other words, stable sorting has the additional property that

$$p(i) < p(j) \quad \text{whenever} \quad K_{p(i)} = K_{p(j)} \quad \text{and} \quad i < j. \tag{2}$$

In some cases we will want the records to be physically rearranged in storage so that their keys are in order. But in other cases it will be sufficient merely to have an auxiliary table that specifies the permutation in some way, so that the records can be accessed in order of their keys.

A few of the sorting methods in this chapter assume the existence of either or both of the values "$\infty$" and "$-\infty$", which are defined to be greater than or less than all keys, respectively:

$$-\infty < K_j < \infty, \qquad \text{for } 1 \le j \le N. \tag{3}$$

Such extreme values are occasionally used as artificial keys or as sentinel indicators. The case of equality is excluded in $(3)$; if equality can occur, the algorithms can be modified so that they will still work, but usually at the expense of some elegance and efficiency.

Sorting can be classified generally into *internal sorting*, in which the records are kept entirely in the computer's high-speed random-access memory, and *external sorting*, when more records are present than can be held comfortably in

<!-- [Vol. 3 | Book Page 5 | PDF Page 16] -->

memory at once. Internal sorting allows more flexibility in the structuring and accessing of the data, while external sorting shows us how to live with rather stringent accessing constraints.

The time required to sort $N$ records, using a decent general-purpose sorting algorithm, is roughly proportional to $N \log N$; we make about $\log N$ "passes" over the data. This is the minimum possible time, as we shall see in Section 5.3.1, if the records are in random order and if sorting is done by pairwise comparisons of keys. Thus if we double the number of records, it will take a little more than twice as long to sort them, all other things being equal. (Actually, as $N$ approaches infinity, a better indication of the time needed to sort is $N(\log N)^2$, if the keys are distinct, since the size of the keys must grow at least as fast as $\log N$; but for practical purposes, $N$ never really approaches infinity.)

On the other hand, if the keys are known to be randomly distributed with respect to some continuous numerical distribution, we will see that sorting can be accomplished in $O(N)$ steps on the average.

### EXERCISES — First Set

- **1.** $[M20]$ Prove, from the laws of trichotomy and transitivity, that the permutation $p(1) p(2) \dots p(N)$ is *uniquely* determined when the sorting is assumed to be stable.

- **2.** $[21]$ Assume that each record $R_j$ in a certain file contains *two* keys, a "major key" $K_j$ and a "minor key" $k_j$, with a linear ordering $<$ defined on each of the sets of keys. Then we can define *lexicographic order* between pairs of keys $(K, k)$ in the usual way:

$$(K_i, k_i) < (K_j, k_j) \quad \text{if} \quad K_i < K_j \quad \text{or if} \quad K_i = K_j \quad \text{and} \quad k_i < k_j.$$

Alice took this file and sorted it first on the major keys, obtaining $n$ groups of records with equal major keys in each group,

$$K_{p(1)} = \dots = K_{p(i_1)} < K_{p(i_1+1)} = \dots = K_{p(i_2)} < \dots < K_{p(i_{n-1}+1)} = \dots = K_{p(i_n)},$$

where $i_n = N$. Then she sorted each of the $n$ groups $R_{p(i_{j-1}+1)}, \dots, R_{p(i_j)}$ on their minor keys.

Bill took the same original file and sorted it first on the minor keys; then he took the resulting file, and sorted it on the major keys.

Chris took the same original file and did a single sorting operation on it, using lexicographic order on the major and minor keys $(K_j, k_j)$.

Did everyone obtain the same result?

- **3.** $[M25]$ Let $<$ be a relation on $K_1, \dots, K_N$ that satisfies the law of trichotomy but *not* the transitive law. Prove that even without the transitive law it is possible to sort the records in a stable manner, meeting conditions $(1)$ and $(2)$; in fact, there are at least three arrangements that satisfy the conditions!

- ► **4.** $[21]$ Lexicographers don't actually use strict lexicographic order in dictionaries, because uppercase and lowercase letters must be interfiled. Thus they want an ordering such as this:

$$\text{a} < \text{A} < \text{aa} < \text{AA} < \text{AAA} < \text{Aachen} < \text{aah} < \dots < \text{zzz} < \text{ZZZ}.$$

Explain how to implement dictionary order.

<!-- [Vol. 3 | Book Page 6 | PDF Page 17] -->

- ► **5.** $[M28]$ Design a binary code for all nonnegative integers so that if $n$ is encoded as the string $\rho(n)$ we have $m < n$ if and only if $\rho(m)$ is lexicographically less than $\rho(n)$. Moreover, $\rho(m)$ should not be a prefix of $\rho(n)$ for any $m \ne n$. If possible, the length of $\rho(n)$ should be at most $\lg n + O(\log \log n)$ for all large $n$. (Such a code is useful if we want to sort texts that mix words and numbers, or if we want to map arbitrarily large alphabets into binary strings.)

- **6.** $[15]$ Mr. B. C. Dull (a `MIX` programmer) wanted to know if the number stored in location `A` is greater than, less than, or equal to the number stored in location `B`. So he wrote "`LDA A; SUB B`" and tested whether register A was positive, negative, or zero. What serious mistake did he make, and what should he have done instead?

- **7.** $[17]$ Write a `MIX` subroutine for multiprecision comparison of keys, having the following specifications:
  - Calling sequence: `JMP COMPARE`
  - Entry conditions: $\text{rI1} = n$; $\text{CONTENTS}(\text{A} + k) = a_k$ and $\text{CONTENTS}(\text{B} + k) = b_k$, for $1 \le k \le n$; assume that $n \ge 1$.
  - Exit conditions:
    - $\text{CI} = \text{GREATER}$, if $(a_n, \dots, a_1) > (b_n, \dots, b_1)$;
    - $\text{CI} = \text{EQUAL}$, if $(a_n, \dots, a_1) = (b_n, \dots, b_1)$;
    - $\text{CI} = \text{LESS}$, if $(a_n, \dots, a_1) < (b_n, \dots, b_1)$;
    - rX and rI1 are possibly affected.

  Here the relation $(a_n, \dots, a_1) < (b_n, \dots, b_1)$ denotes lexicographic ordering from left to right; that is, there is an index $j$ such that $a_k = b_k$ for $n \ge k > j$, but $a_j < b_j$.

- ► **8.** $[30]$ Locations `A` and `B` contain two numbers $a$ and $b$, respectively. Show that it is possible to write a `MIX` program that computes and stores $\min(a, b)$ in location `C`, *without using any jump operators*. (Caution: Since you will not be able to test whether or not arithmetic overflow has occurred, it is wise to guarantee that overflow is impossible regardless of the values of $a$ and $b$.)

- **9.** $[M27]$ After $n$ independent, uniformly distributed random variables between $0$ and $1$ have been sorted into nondecreasing order, what is the probability that the $r$th smallest of these numbers is $\le x$?

### EXERCISES — Second Set

Each of the following exercises states a problem that a computer programmer might have had to solve in the old days when computers didn't have much random-access memory. Suggest a "good" way to solve the problem, *assuming that only a few thousand words of internal memory are available*, supplemented by about half a dozen tape units (enough tape units for sorting). Algorithms that work well under such limitations also prove to be efficient on modern machines.

- **10.** $[15]$ You are given a tape containing one million words of data. How do you determine how many distinct words are present on the tape?

- **11.** $[18]$ You are the U. S. Internal Revenue Service; you receive millions of "information" forms from organizations telling how much income they have paid to people, and millions of "tax" forms from people telling how much income they have been paid. How do you catch people who don't report all of their income?

- **12.** $[M25]$ (*Transposing a matrix.*) You are given a magnetic tape containing one million words, representing the elements of a $1000 \times 1000$ matrix stored in order by rows: $a_{1,1}\, a_{1,2} \dots a_{1,1000}\, a_{2,1} \dots a_{2,1000} \dots a_{1000,1000}$. How do you create a tape in which the

<!-- [Vol. 3 | Book Page 7 | PDF Page 18] -->

elements are stored by columns $a_{1,1}\, a_{2,1} \dots a_{1000,1}\, a_{1,2} \dots a_{1000,2} \dots a_{1000,1000}$ instead? (Try to make at most ten passes over the data.)

- **13.** $[M26]$ How could you "shuffle" a large file of $N$ words into a random rearrangement?

- **14.** $[20]$ You are working with two computer systems that have different conventions for the "collating sequence" that defines the ordering of alphameric characters. How do you make one computer sort alphameric files in the order used by the other computer?

- **15.** $[18]$ You are given a list of the names of a fairly large number of people born in the U.S.A., together with the name of the state where they were born. How do you count the number of people born in each state? (Assume that nobody appears in the list more than once.)

- **16.** $[20]$ In order to make it easier to make changes to large FORTRAN programs, you want to design a "cross-reference" routine; such a routine takes FORTRAN programs as input and prints them together with an index that shows each use of each identifier (that is, each name) in the program. How should such a routine be designed?

- ► **17.** $[33]$ (*Library card sorting.*) Before the days of computerized databases, every library maintained a catalog of cards so that users could find the books they wanted. But the task of putting catalog cards into an order convenient for human use turned out to be quite complicated as library collections grew. The following "alphabetical" listing indicates many of the procedures recommended in the *American Library Association Rules for Filing Catalog Cards* (Chicago: 1942):

| *Text of card* | *Remarks* |
| :--- | :--- |
| R. Accademia nazionale dei Lincei, Rome | Ignore foreign royalty (except British) |
| 1812; ein historischer Roman. | Achtzehnhundert zwölf |
| Bibliothèque d'histoire révolutionnaire. | Treat apostrophe as space in French |
| Bibliothèque des curiosités. | Ignore accents on letters |
| Brown, Mrs. J. Crosby | Ignore designation of rank |
| Brown, John | Names with dates follow those without |
| Brown, John, mathematician | ... and the latter are subarranged |
| Brown, John, of Boston | &nbsp;&nbsp;&nbsp;&nbsp;by descriptive words |
| Brown, John, 1715–1766 | Arrange identical names by birthdate |
| BROWN, JOHN, 1715–1766 | Works "about" follow works "by" |
| Brown, John, d. 1811 | Sometimes birthdate must be estimated |
| Brown, Dr. John, 1810–1882 | Ignore designation of rank |
| Brown-Williams, Reginald Makepeace | Treat hyphen as space |
| Brown America. | Book titles follow compound names |
| Brown & Dallison's Nevada directory. | & in English becomes "and" |
| Brownjohn, Alan | |
| Den', Vladimir Éduardovich, 1867– | Ignore apostrophe in names |
| The den. | Ignore an initial article |
| Den lieben süssen Mädeln. | ... provided it's in nominative case |
| Dix, Morgan, 1827–1908 | Names precede words |
| 1812 ouverture. | Dix-huit cent douze |
| Le XIXe siècle français. | Dix-neuvième |
| The 1847 issue of U. S. stamps. | Eighteen forty-seven |
| 1812 overture. | Eighteen twelve |
| I am a mathematician. | (a book by Norbert Wiener) |

<!-- [Vol. 3 | Book Page 8 | PDF Page 19] -->

| *Text of card* | *Remarks* |
| :--- | :--- |
| IBM journal of research and development. | Initials are like one-letter words |
| ha-I ha-ehad. | Ignore initial article |
| Ia; a love story. | Ignore punctuation in titles |
| International Business Machines Corporation | |
| al-Khuwārizmī, Muḥammad ibn Mūsā, | |
| &nbsp;&nbsp;&nbsp;&nbsp;*fl.* 813–846 | Ignore initial "al-" in Arabic names |
| Labour. A magazine for all workers. | Respell it "Labor" |
| Labor research association | |
| Labour, *see* Labor | Cross-reference card |
| McCall's cookbook | Ignore apostrophe in English |
| McCarthy, John, 1927– | Mc = Mac |
| Machine-independent computer | |
| &nbsp;&nbsp;&nbsp;&nbsp;programming. | Treat hyphen as space |
| MacMahon, Maj. Percy Alexander, | |
| &nbsp;&nbsp;&nbsp;&nbsp;1854–1929 | Ignore designation of rank |
| Mrs. Dalloway. | "Mrs." = "Mistress" |
| Mistress of mistresses. | |
| Royal society of London | Don't ignore British royalty |
| St. Petersburger Zeitung. | "St." = "Saint", even in German |
| Saint-Saëns, Camille, 1835–1921 | Treat hyphen as space |
| Ste-Marie, Gaston P | Sainte |
| Seminumerical algorithms. | (a book by Donald Ervin Knuth) |
| Uncle Tom's cabin. | (a book by Harriet Beecher Stowe) |
| U. S. bureau of the census. | "U. S." = "United States" |
| Vandermonde, Alexandre Théophile, | |
| &nbsp;&nbsp;&nbsp;&nbsp;1735–1796 | |
| Van Valkenburg, Mac Elwyn, 1921– | Ignore space after prefix in surnames |
| Von Neumann, John, 1903–1957 | |
| The whole art of legerdemain. | Ignore initial article |
| Who's afraid of Virginia Woolf? | Ignore apostrophe in English |
| Wijngaarden, Adriaan van, 1916– | Surname begins with upper case letter |

(Most of these rules are subject to certain exceptions, and there are many other rules not illustrated here.)

If you were given the job of sorting large quantities of catalog cards by computer, and eventually maintaining a very large file of such cards, and if you had no chance to change these long-standing policies of card filing, how would you arrange the data in such a way that the sorting and merging operations are facilitated?

- **18.** $[M25]$ (E. T. Parker.) Leonhard Euler once conjectured [*Nova Acta Acad. Sci. Petropolitanæ* **13** (1795), 45–63, §3; written in 1778] that there are no solutions to the equation

$$u^6 + v^6 + w^6 + x^6 + y^6 = z^6$$

in positive integers $u$, $v$, $w$, $x$, $y$, $z$. At the same time he conjectured that

$$x_1^n + \dots + x_{n-1}^n = x_n^n$$

would have no positive integer solutions, for all $n \ge 3$, but this more general conjecture was disproved by the computer-discovered identity $27^5 + 84^5 + 110^5 + 133^5 = 144^5$; see L. J. Lander, T. R. Parkin, and J. L. Selfridge, *Math. Comp.* **21** (1967), 446–459.

<!-- [Vol. 3 | Book Page 9 | PDF Page 20] -->

Infinitely many counterexamples when $n = 4$ were subsequently found by Noam Elkies [*Math. Comp.* **51** (1988), 825–835]. Can you think of a way in which sorting would help in the search for counterexamples to Euler's conjecture when $n = 6$?

- ► **19.** $[24]$ Given a file containing a million or so distinct 30-bit binary words $x_1, \dots, x_N$, what is a good way to find all *complementary* pairs $\{x_i, x_j\}$ that are present? (Two words are complementary when one has $0$ wherever the other has $1$, and conversely; thus they are complementary if and only if their sum is $(11\dots 1)_2$, when they are treated as binary numbers.)

- ► **20.** $[25]$ Given a file containing 1000 30-bit words $x_1, \dots, x_{1000}$, how would you prepare a list of all pairs $(x_i, x_j)$ such that $x_i = x_j$ except in at most two bit positions?

- **21.** $[22]$ How would you go about looking for five-letter anagrams such as `CARET`, `CARTE`, `CATER`, `CRATE`, `REACT`, `RECTA`, `TRACE`; `CRUEL`, `LUCRE`, `ULCER`; `DOWRY`, `ROWDY`, `WORDY`? [One might wish to know whether there are any sets of ten or more five-letter English anagrams besides the remarkable set

$$\text{\texttt{APERS, ASPER, PARES, PARSE, PEARS, PRASE, PRESA, RAPES, REAPS, SPAER, SPARE, SPEAR,}}$$

to which we might add the French word `APRÈS`.]

- **22.** $[M28]$ Given the specifications of a fairly large number of directed graphs, what approach will be useful for grouping the *isomorphic* ones together? (Directed graphs are isomorphic if there is a one-to-one correspondence between their vertices and a one-to-one correspondence between their arcs, where the correspondences preserve incidence between vertices and arcs.)

- **23.** $[30]$ In a certain group of 4096 people, everyone has about 100 acquaintances. A file has been prepared listing all pairs of people who are acquaintances. (The relation is symmetric: If $x$ is acquainted with $y$, then $y$ is acquainted with $x$. Therefore the file contains roughly 200,000 entries.) How would you design an algorithm to list all the $k$-person *cliques* in this group of people, given $k$? (A clique is an instance of mutual acquaintances: Everyone in the clique is acquainted with everyone else.) Assume that there are no cliques of size 25, so the total number of cliques cannot be enormous.

- ► **24.** $[30]$ Three million men with distinct names were laid end-to-end, reaching from New York to California. Each participant was given a slip of paper on which he wrote down his own name and the name of the person immediately west of him in the line. The man at the extreme western end didn't understand what to do, so he threw his paper away; the remaining 2,999,999 slips of paper were put into a huge basket and taken to the National Archives in Washington, D.C. Here the contents of the basket were shuffled completely and transferred to magnetic tapes.

  At this point an information scientist observed that there was enough information on the tapes to reconstruct the list of people in their original order. And a computer scientist discovered a way to do the reconstruction with fewer than 1000 passes through the data tapes, using only sequential accessing of tape files and a small amount of random-access memory. How was that possible?

  [In other words, given the pairs $(x_i, x_{i+1})$, for $1 \le i < N$, in random order, where the $x_i$ are distinct, how can the sequence $x_1 x_2 \dots x_N$ be obtained, restricting all operations to serial techniques suitable for use with magnetic tapes? This is the problem of sorting into order when there is no easy way to tell which of two given keys precedes the other; we have already raised this question as part of exercise 2.2.3–25.]

<!-- [Vol. 3 | Book Page 10 | PDF Page 21] -->

- **25.** $[M21]$ (*Discrete logarithms.*) You know that $p$ is a (rather large) prime number, and that $a$ is a primitive root modulo $p$. Therefore, for all $b$ in the range $1 \le b < p$, there is a unique $n$ such that $a^n \bmod p = b$, $1 \le n < p$. (This $n$ is called the index of $b$ modulo $p$, with respect to $a$.) Explain how to find $n$, given $b$, without needing $\Omega(n)$ steps. [*Hint:* Let $m = \lceil \sqrt{p} \rceil$ and try to solve $a^{m n_1} \equiv b a^{-n_2}$ (modulo $p$) for $0 \le n_1, n_2 < m$.]
