<!-- [Vol. 4B | Book Page Cover | PDF Page 1] -->
<a id="page-cover"></a>

# THE ART OF COMPUTER PROGRAMMING

## VOLUME 4B: Combinatorial Algorithms, Part 2

*The Classic Work Extended and Refined*

**DONALD E. KNUTH**

<!-- [Vol. 4B | Book Page Blank | PDF Page 2] -->
<a id="page-blank"></a>

*This page intentionally left blank*

<!-- [Vol. 4B | Book Page i | PDF Page 3] -->
<a id="page-i"></a>

# THE ART OF COMPUTER PROGRAMMING

<!-- [Vol. 4B | Book Page ii | PDF Page 4] -->
<a id="page-ii"></a>

**DONALD E. KNUTH** *Stanford University*

**ADDISON–WESLEY**

<!-- [Vol. 4B | Book Page iii | PDF Page 5] -->
<a id="page-iii"></a>

### Volume 4B / **Combinatorial Algorithms, Part 2**

# THE ART OF COMPUTER PROGRAMMING

Boston $\cdot$ Columbus $\cdot$ New York $\cdot$ San Francisco $\cdot$ Amsterdam $\cdot$ Cape Town
Dubai $\cdot$ London $\cdot$ Madrid $\cdot$ Milan $\cdot$ Munich $\cdot$ Paris $\cdot$ Montréal $\cdot$ Toronto $\cdot$ Delhi $\cdot$ Mexico City
São Paulo $\cdot$ Sydney $\cdot$ Hong Kong $\cdot$ Seoul $\cdot$ Singapore $\cdot$ Taipei $\cdot$ Tokyo

<!-- [Vol. 4B | Book Page iv | PDF Page 6] -->
<a id="page-iv"></a>

Lyrics have been quoted on page 65 from the songs “Mississippi Mud,” written by Harry Barris and James Cavanaugh, and “Pick Yourself Up,” written by Dorothy Fields and Jerome Kern. Used by permission of Shapiro, Bernstein & Co, Inc.

The author and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

For government sales inquiries, please contact `governmentsales@pearsoned.com`
For questions about sales outside the U.S., please contact `intlcs@pearson.com`

Visit us on the Web: `informit.com/aw`

**Library of Congress Cataloging-in-Publication Data**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth.
  xviii,714 p. 24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms. -- v. 3. Sorting and searching. -- v. 4a. Combinatorial
algorithms, part 1. -- v. 4b. Combinatorial algorithms, part 2.
  Contents: v. 4b. Combinatorial algorithms, part 2.
  ISBN 978-0-201-89683-1 (v. 1, 3rd ed.)
  ISBN 978-0-201-89684-8 (v. 2, 3rd ed.)
  ISBN 978-0-201-89685-5 (v. 3, 2nd ed.)
  ISBN 978-0-201-03804-0 (v. 4a)
  ISBN 978-0-201-03806-4 (v. 4b)
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--DC21                                                 97-2147
```

Internet page `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` contains current information about this book and related books.

See also `http://www-cs-faculty.stanford.edu/~knuth/sgb.html` for information about *The Stanford GraphBase*, including downloadable software for dealing with the graphs used in many of the examples.

And see `http://www-cs-faculty.stanford.edu/~knuth/mmix.html` for basic information about the `MMIX` computer.

Copyright © 2023 by Pearson Education, Inc.

All rights reserved. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. For information regarding permissions, request forms, and the appropriate contacts with the Pearson Education Global Rights & Permissions Department, please visit `www.pearson.com/permissions/`.

ISBN-13 978-0-201-03806-4
ISBN-10 0-201-03806-4

First printing, October 2022
First digital release, October 2022

<!-- [Vol. 4B | Book Page v | PDF Page 7] -->
<a id="page-v"></a>

# PREFACE

> *Begin at the beginning, and do not allow yourself to gratify*
> *a mere idle curiosity by dipping into the book, here and there.*
> *This would very likely lead to your throwing it aside,*
> *with the remark “This is much too hard for me!,”*
> *and thus losing the chance of adding a very large item*
> *to your stock of mental delights.*
> — LEWIS CARROLL, in *Symbolic Logic* (1896)

COMBINATORIAL ALGORITHMS are the methods that allow us to cope with problems that involve zillions of cases. The explosive growth in the knowledge of such techniques has meant that several volumes are needed to describe them. Thus my original plan to devote Volume 4 of *The Art of Computer Programming* to combinatorial algorithms has morphed into a plan to prepare Volumes 4A, 4B, and so on. This book is the second of that series, a sequel to Volume 4A.

In the preface to Volume 4A I explained why I was captivated by combinatorial algorithms soon after I fell in love with computers. “The art of writing such programs is especially important and appealing because a single good idea can save years or even centuries of computer time.”

Chapter 7 began in Volume 4A with a short review of graph theory and a longer discussion of “Zeros and Ones” (Section 7.1). That volume concluded with Section 7.2.1, “Generating Basic Combinatorial Patterns,” which was the first part of Section 7.2, “Generating All Possibilities.” Now the story continues, with the opening parts of Section 7.2.2, “Backtrack Programming.”

Backtracking is the name for an important body of techniques that have been a mainstay of combinatorial algorithms since the beginning. More than a third of this book is devoted to Section 7.2.2.1, which explores data structures whose links perform delightful dances. Such structures are ideally suited to backtrack programming in general, and to the “exact cover problem” (XC) in particular. The XC problem, also known as “set partitioning,” essentially asks for all ways to cover a set of *items*, by choosing appropriate subsets of items called *options*. Dozens of important applications turn out to be special cases of XC, and the method of choice for such problems is often to use dancing links.

While writing this material I learned to my surprise that an apparently innocuous extension of the classical XC problem leads to an enormous increase in the number of significant special cases. This extended problem, called XCC (for “exact covering with colors”), allows some of the items to receive various colors. Colored items are allowed to be covered by many different options, as long as the colors are compatible.

<!-- [Vol. 4B | Book Page vi | PDF Page 8] -->
<a id="page-vi"></a>

Spoiler alert: With dancing links, we can solve XCC problems almost as easily as XC problems! Therefore I believe that the study of XCC solvers, now in its infancy, is destined to become quite important, and I've done my best to introduce the subject here. There also are related methods for an even more general class of problems called MCC (“multiple covering with colors”), and for finding XCC solutions of *minimum cost*.

If you turn to a random page of Section 7.2.2.1, chances are good that you'll find some sort of *puzzle* being discussed. The reason is that puzzles are by far the best means I know to illustrate the algorithms and techniques that are being introduced here. The point of a puzzle is easily grasped; and the fact that an extraordinary number of quite different puzzles all turn out to be special cases of XCC and MCC is significant in itself. Indeed, it becomes clear that the same ideas will solve many complex and harder-to-explain problems of the “real world.”

The new tools provided by dancing links allow me to emphasize the process of creating *new* puzzles, rather than simply to explain how to resolve puzzles that have already been posed. I've also tried my best to discuss the history of each puzzle type, and to give credit to the brilliant innovators who created them. As a result, I'm pleased that this book now contains, as a side-product of my attempts to teach computer methods, a treasure trove of information about recreational mathematics—from popular classics like edge-matching puzzles, or queen placement, or polyominoes, or the Soma cube, or rectangle dissections, or intriguing patterns of interlocking words, to more recent crazes like sudoku, slitherlink, masyu, and hitori.

I've had loads of fun writing other parts of these volumes, but without doubt Section 7.2.2.1 has been the funnest. And I know that my delight in good puzzles is shared by a significant number of leading computer scientists and mathematicians, who have told me that they chose their careers after having been inspired by such intellectual challenges.

> *Knuth likes to include in those books* [The Art of Computer Programming]
> *as much recreational material as he can cram in.*
> — MARTIN GARDNER, *Undiluted Hocus-Pocus* (2013)

The second half of this book is devoted to Section 7.2.2.2, “Satisfiability,” which addresses one of the most fundamental problems in all of computer science: Given a Boolean function, can its variables be set to at least one pattern of 0s and 1s that will make the function true? This problem arises so often, people have given it a nickname, ‘SAT’.

Satisfiability might seem like an abstract exercise in understanding formal systems, but the truth is far different: Revolutionary methods for solving SAT problems emerged at the beginning of the twenty-first century, and they've led to game-changing applications in industry. These so-called “SAT solvers” can now routinely find solutions to practical problems that involve millions of variables and were thought until very recently to be hopelessly difficult.

Satisfiability is important chiefly because Boolean algebra is so versatile. Almost any problem can be formulated in terms of basic logical operations, and

<!-- [Vol. 4B | Book Page vii | PDF Page 9] -->
<a id="page-vii"></a>

the formulation is particularly simple in a great many cases. Section 7.2.2.2 therefore begins with ten typical examples of widely different applications, and closes with detailed empirical results for a hundred different benchmarks. The great variety of these problems—all of which are special cases of SAT—is illustrated on pages 300 and 301 (which are my favorite pages in this book).

The story of satisfiability is the tale of a triumph of software engineering, blended with rich doses of beautiful mathematics. Section 7.2.2.2 explains how such a miracle occurred, by presenting complete details of seven SAT solvers, ranging from the small-footprint methods of Algorithms A and B to the industrial strength, state-of-the-art methods of Algorithms W, L, and C. (Well I have to hedge a little: New techniques are continually being discovered; hence SAT technology is ever-growing and the story is ongoing. But I do think that Algorithms W, L, and C compare reasonably well with the best algorithms of their class that were known in 2010. They're no longer at the cutting edge, but they still are amazingly good.)

Wow—Sections 7.2.2.1 and 7.2.2.2 have turned out to be the longest sections, by far, in *The Art of Computer Programming*—especially Section 7.2.2.2. The SAT problem is evidently a killer app, because it is key to the solution of so many other problems. Consequently I can only hope that my lengthy treatment does not also kill off my faithful readers! As I wrote this material, one topic always seemed to flow naturally into another, so there was no neat way to break either section up into separate subsections. (And anyway the format of TAOCP doesn't allow for a Section 7.2.2.1.3 or a Section 7.2.2.2.6.)

I've tried to ameliorate the reader's navigation problem by adding subheadings at the top of each right-hand page. Furthermore, as always, the exercises appear in an order that roughly parallels the order in which corresponding topics are taken up in the text. Numerous cross-references are provided between text, exercises, and illustrations, so that you have a fairly good chance of keeping in sync. I've also tried to make the index as comprehensive as possible.

Look, for example, at a “random” page—say page 264, which is part of the subsection about Monte Carlo algorithms. On that page you'll see that exercises 302, 303, 299, and 306 are mentioned. So you can guess that the main exercises about Monte Carlo algorithms are numbered in the early 300s. (Indeed, exercise 306 deals with the important special case of “Las Vegas algorithms”; and the next exercises explore a fascinating concept called “reluctant doubling.”) This entire book is full of surprises and tie-ins to other aspects of computer science.

As in previous volumes, sections and subsections of the text are occasionally preceded by an asterisk ($*$), meaning that the topics discussed there are “advanced” and skippable on a first reading.

You might think that a 700-page book has probably been padded with peripheral material. But I constantly had to “cut, cut, cut” while writing it, because a great deal more is known! I found that new and potentially interesting-yet-unexplored topics kept popping up, more than enough to fill a lifetime; yet I knew that I must move on. So I hope that I've selected for treatment here a significant fraction of the concepts that will be the most important as time passes.

<!-- [Vol. 4B | Book Page viii | PDF Page 10] -->
<a id="page-viii"></a>

> *Every week I've been coming across fascinating new things*
> *that simply cry out to be part of* The Art.
> — DONALD E. KNUTH (2008)

Most of this book is self-contained, although there are frequent tie-ins with the topics discussed in previous volumes. Low-level details of machine language programming have already been covered extensively; so the algorithms in the present book are usually specified only at an abstract level, independent of any machine. However, some aspects of combinatorial programming are heavily dependent on low-level details that didn't arise before; in such cases, all examples in this book are based on the `MMIX` computer, which supersedes the `MIX` machine that was defined in early editions of Volume 1. Details about `MMIX` appear in a paperback supplement to that volume called *The Art of Computer Programming, Volume 1, Fascicle 1*, containing Sections $1.3.1'$, $1.3.2'$, etc.; they're also available on the Internet, together with downloadable assemblers and simulators.

Another downloadable resource, a collection of programs and data called *The Stanford GraphBase*, is cited extensively in the examples of this book. Readers are encouraged to play with it, in order to learn about combinatorial algorithms in what I think will be the most efficient and most enjoyable way.

I wrote nearly a thousand computer programs while preparing this material, because I find that I don't understand things unless I try to program them. Most of those programs were quite short, of course; but several of them are rather substantial, and possibly of interest to others. Therefore I've made a selection available by listing some of them on the following webpage:

$$\texttt{http://www-cs-faculty.stanford.edu/\char`\~knuth/programs.html}$$

In particular you can download the programs DLX1, DLX2, DLX3, DLX5, DLX6, and DLX-PRE, which are the experimental versions of Algorithms X, C, M, $\text{C}^\$$, Z, and P, respectively, that were my constant companions while writing Section 7.2.2.1. Similarly, SAT0, SAT0W, SAT8, SAT9, SAT10, SAT11, SAT11K, SAT13 are the equivalents of Algorithms A, B, W, S, D, L, $\text{L}'$, C, respectively, in Section 7.2.2.2. Such programs will be useful for solving many of the exercises, if you don't have access to other XCC solvers or SAT solvers. You can also download `SATexamples.tgz` from that page; it's a collection of programs that generate data for all 100 of the benchmark examples discussed in the text, and many more.

Several exercises involve the lists of English words that I've used in preparing examples. You'll need the data from

$$\texttt{http://www-cs-faculty.stanford.edu/\char`\~knuth/wordlists.tgz}$$

if you have the courage to work the exercises that use such lists.

*Special Note:* During the years that I've been preparing Volume 4, I've often run across basic techniques of probability theory that I would have put into Section 1.2 of Volume 1 if I'd been clairvoyant enough to anticipate them in the 1960s. Finally I realized that I ought to collect most of them together in one place, because the story of those developments is too interesting to be broken up into little pieces scattered here and there.

<!-- [Vol. 4B | Book Page ix | PDF Page 11] -->
<a id="page-ix"></a>

Therefore this book begins with a special tutorial and review of probability theory, in an unnumbered section entitled “Mathematical Preliminaries Redux.” References to its equations and exercises use the abbreviation ‘MPR’. (Think of the word “improvement.”)

Incidentally, just after the special MPR section, Section 7.2.2 begins intentionally on a left-hand page; and its illustrations are numbered beginning with Fig. 68. The reason is that Section 7.2.1 ended in Volume 4A on a right-hand page, and its final illustration was Fig. 67. My editor has decided to treat Chapter 7 as a single unit, even though it is being split into several physical volumes.

Special thanks are due to Nikolai Beluhov, Armin Biere, Niklas Eén, Marijn Heule, Holger Hoos, Wei-Hwa Huang, Svante Janson, Ernst Schulte-Geers, George Sicherman, Filip Stappers, and Udo Wermuth, for their detailed comments on my early attempts at exposition, as well as to dozens and dozens of other correspondents who have contributed crucial corrections. My editor at Addison–Wesley, Mark Taub, has expertly shepherded this series of books into the 21st century; and Julie Nahil, as senior content producer, has meticulously ensured that the highest publication standards have continued to be maintained. Thanks also to Tomas Rokicki for keeping my Dell workstation in shipshape order, as well as to Stanford's InfoLab for providing extra computer power when that machine had reached its limits.

I happily offer a “finder's fee” of $\$2.56$ for each error in this book when it is first reported to me, whether that error be typographical, technical, or historical. The same reward holds for items that I forgot to put in the index. And valuable suggestions for improvements to the text are worth $32\text{¢}$ each. (Furthermore, if you find a better solution to an exercise, I'll actually do my best to give you immortal glory, by publishing your name in subsequent printings:–)

Happy reading!

*Stanford, California* $\hfill$ D. E. K.
*June 2022*

---

**A note on references.** Several oft-cited journals and conference proceedings have special code names, which appear in the Index and Glossary at the close of this book. But the various kinds of *IEEE Transactions* are cited by including a letter code for the type of transactions, in boldface preceding the volume number. For example, ‘*IEEE Trans.* **C-35**’ means the *IEEE Transactions on Computers*, volume 35. The IEEE no longer uses these convenient letter codes, but the codes aren't too hard to decipher: ‘**EC**’ once stood for “Electronic Computers,” ‘**IT**’ for “Information Theory,” ‘**PAMI**’ for “Pattern Analysis and Machine Intelligence,” and ‘**SE**’ for “Software Engineering,” etc.; ‘**CAD**’ meant “Computer-Aided Design of Integrated Circuits and Systems.”

A cross-reference such as ‘exercise 7.10–00’ points to a future exercise in Section 7.10 whose number is not yet known.

<!-- [Vol. 4B | Book Page x | PDF Page 12] -->
<a id="page-x"></a>

**A note on notations.** Simple and intuitive conventions for the algebraic representation of mathematical concepts have always been a boon to progress, especially when most of the world's researchers share a common symbolic language. The current state of affairs in combinatorial mathematics is unfortunately a bit of a mess in this regard, because the same symbols are occasionally used with completely different meanings by different groups of people; some specialists who work in comparatively narrow subfields have unintentionally spawned conflicting symbolisms. Computer science—which interacts with large swaths of mathematics—needs to steer clear of this danger by adopting internally consistent notations whenever possible. Therefore I've often had to choose among a number of competing schemes, knowing that it will be impossible to please everyone. I have tried my best to come up with notations that I believe will be best for the future, often after many years of experimentation and discussion with colleagues, often flip-flopping between alternatives until finding something that works well. Usually it has been possible to find convenient conventions that other people have not already coopted in contradictory ways.

Appendix B is a comprehensive index to all of the principal notations that are used in the present book, inevitably including several that are not (yet?) standard. If you run across a formula that looks weird and/or incomprehensible, chances are fairly good that Appendix B will direct you to a page where my intentions are clarified. But I might as well list here a few instances that you might wish to watch for when you read this book for the first time:

- Hexadecimal constants are preceded by a number sign or hash mark. For example, ${}^\#\texttt{123}$ means $(123)_{16}$.
- The “monus” operation $x \mathbin{\dot{-}} y$, sometimes called dot-minus or saturating subtraction, yields $\max(0, x - y)$.
- The median of three numbers $\{x, y, z\}$ is denoted by $\langle xyz \rangle$.
- The “two dots” notations $(x \mathinner{..} y)$, $(x \mathinner{..} y]$, $[x \mathinner{..} y)$, and $[x \mathinner{..} y]$ are used to denote intervals.
- A set such as $\{x\}$, which consists of a single element, is often denoted simply by $x$ in contexts such as $X \cup x$ or $X \setminus x$.
- If $n$ is a nonnegative integer, the number of 1-bits in $n$'s binary representation is $\nu n$. Furthermore, if $n > 0$, the leftmost and rightmost 1-bits of $n$ are respectively $2^{\lambda n}$ and $2^{\rho n}$. For example, $\nu 10 = 2$, $\lambda 10 = 3$, $\rho 10 = 1$.
- The Cartesian product of graphs $G$ and $H$ is denoted by $G \mathbin{\square} H$. For example, $C_m \mathbin{\square} C_n$ denotes an $m \times n$ torus, because $C_n$ denotes a cycle of $n$ vertices.

<!-- [Vol. 4B | Book Page xi | PDF Page 13] -->
<a id="page-xi"></a>

# NOTES ON THE EXERCISES

THE EXERCISES in this set of books have been designed for self-study as well as for classroom study. It is difficult, if not impossible, for anyone to learn a subject purely by reading about it, without applying the information to specific problems and thereby being encouraged to think about what has been read. Furthermore, we all learn best the things that we have discovered for ourselves. Therefore the exercises form a major part of this work; a definite attempt has been made to keep them as informative as possible and to select problems that are enjoyable as well as instructive.

In many books, easy exercises are found mixed randomly among extremely difficult ones. A motley mixture is, however, often unfortunate because readers like to know in advance how long a problem ought to take—otherwise they may just skip over all the problems. A classic example of such a situation is the book *Dynamic Programming* by Richard Bellman; this is an important, pioneering work in which a group of problems is collected together at the end of some chapters under the heading “Exercises and Research Problems,” with extremely trivial questions appearing in the midst of deep, unsolved problems. It is rumored that someone once asked Dr. Bellman how to tell the exercises apart from the research problems, and he replied, “If you can solve it, it is an exercise; otherwise it's a research problem.”

Good arguments can be made for including both research problems and very easy exercises in a book of this kind; therefore, to save the reader from the possible dilemma of determining which are which, *rating numbers* have been provided to indicate the level of difficulty. These numbers have the following general significance:

| *Rating* | *Interpretation* |
| :--- | :--- |
| *00* | An extremely easy exercise that can be answered immediately if the material of the text has been understood; such an exercise can almost always be worked “in your head,” unless you're multitasking. |
| *10* | A simple problem that makes you think over the material just read, but is by no means difficult. You should be able to do this in one minute at most; pencil and paper may be useful in obtaining the solution. |
| *20* | An average problem that tests basic understanding of the text material, but you may need about fifteen or twenty minutes to answer it completely. Maybe even twenty-five. |

<!-- [Vol. 4B | Book Page xii | PDF Page 14] -->
<a id="page-xii"></a>

| *Rating* | *Interpretation* |
| :--- | :--- |
| *30* | A problem of moderate difficulty and/or complexity; this one may involve more than two hours' work to solve satisfactorily, or even more if the TV is on. |
| *40* | Quite a difficult or lengthy problem that would be suitable for a term project in classroom situations. A student should be able to solve the problem in a reasonable amount of time, but the solution is not trivial. |
| *50* | A research problem that has not yet been solved satisfactorily, as far as the author knew at the time of writing, although many people have tried. If you have found an answer to such a problem, you ought to write it up for publication; furthermore, the author of this book would appreciate hearing about the solution as soon as possible (provided that it is correct). |

By interpolation in this “logarithmic” scale, the significance of other rating numbers becomes clear. For example, a rating of *17* would indicate an exercise that is a bit simpler than average. Problems with a rating of *50* that are subsequently solved by some reader may appear with a *40* rating in later editions of the book, and in the errata posted on the Internet (see page iv).

The remainder of the rating number divided by 5 indicates the amount of detailed work required. Thus, an exercise rated *24* may take longer to solve than an exercise that is rated *25*, but the latter will require more creativity. All exercises with ratings of *46* or more are open problems for future research, rated according to the number of different attacks that they've resisted so far.

The author has tried earnestly to assign accurate rating numbers, but it is difficult for the person who makes up a problem to know just how formidable it will be for someone else to find a solution; and everyone has more aptitude for certain types of problems than for others. It is hoped that the rating numbers represent a good guess at the level of difficulty, but they should be taken as general guidelines, not as absolute indicators.

This book has been written for readers with varying degrees of mathematical training and sophistication; as a result, some of the exercises are intended only for the use of more mathematically inclined readers. The rating is preceded by an *M* if the exercise involves mathematical concepts or motivation to a greater extent than necessary for someone who is primarily interested only in programming the algorithms themselves. An exercise is marked with the letters “*HM*” if its solution necessarily involves a knowledge of calculus or other higher mathematics not developed in this book. An “*HM*” designation does *not* necessarily imply difficulty.

Some exercises are preceded by an arrowhead, “►”; this designates problems that are especially instructive and especially recommended. Of course, no reader/student is expected to work *all* of the exercises, so those that seem to be the most valuable have been singled out. (This distinction is not meant to detract from the other exercises!) Each reader should at least make an attempt to solve all of the problems whose rating is *10* or less; and the arrows may help to indicate which of the problems with a higher rating should be given priority.

<!-- [Vol. 4B | Book Page xiii | PDF Page 15] -->
<a id="page-xiii"></a>

Several sections have more than 100 exercises. How can you find your way among so many? In general the sequence of exercises tends to follow the sequence of ideas in the main text. Adjacent exercises build on each other, as in the pioneering problem books of Pólya and Szegő. The final exercises of a section often involve the section as a whole, or introduce supplementary topics.

Solutions to most of the exercises appear in the answer section. Please use them wisely; do not turn to the answer until you have made a genuine effort to solve the problem by yourself, or unless you absolutely do not have time to work this particular problem. *After* getting your own solution or giving the problem a decent try, you may find the answer instructive and helpful. The solution given will often be quite short, and it will sketch the details under the assumption that you have earnestly tried to solve it by your own means first. Sometimes the solution gives less information than was asked; often it gives more. It is quite possible that you may have a better answer than the one published here, or you may have found an error in the published solution; in such a case, the author will be pleased to know the details. Later printings of this book will give the improved solutions together with the solver's name where appropriate.

When working an exercise you may generally use the answers to previous exercises, unless specifically forbidden from doing so. The rating numbers have been assigned with this in mind; thus it is possible for exercise $n + 1$ to have a lower rating than exercise $n$, even though it includes the result of exercise $n$ as a special case.

$$\begin{array}{|ll@{\qquad\qquad}ll|}
\hline
\multicolumn{2}{|l}{\text{Summary of codes:}} & \textit{00} & \text{Immediate} \\
& & \textit{10} & \text{Simple (one minute)} \\
& & \textit{20} & \text{Medium (quarter hour)} \\
\blacktriangleright & \text{Recommended} & \textit{30} & \text{Moderately hard} \\
\textit{M} & \text{Mathematically oriented} & \textit{40} & \text{Term project} \\
\textit{HM} & \text{Requiring “higher math”} & \textit{50} & \text{Research problem} \\
\hline
\end{array}$$

### EXERCISES

► **1.** [*00*] What does the rating “*M15*” mean?

**2.** [*10*] Of what value can the exercises in a textbook be to the reader?

**3.** [*HM45*] Prove that every simply connected, closed 3-dimensional manifold is topologically equivalent to a 3-dimensional sphere.

> *The men that stood for office, noted for acknowledged worth,*
> *And for manly deeds of honour, and for honourable birth;*
> *Train'd in exercise and art, in sacred dances and in song,*
> *All are ousted and supplanted by a base ignoble throng.*
> — ARISTOPHANES, *The Frogs* (405 B.C.)

<!-- [Vol. 4B | Book Page xiv | PDF Page 16] -->
<a id="page-xiv"></a>

> *Here mine aduice, shall be to those Artificers that will profite in this,*
> *or any of my bookes nowe published, or that hereafter shall be,*
> *firste confusely to reade them thorow; then with more iudgement,*
> *and at the thirde readinge wittely to practise. So fewe thinges shall be vnknowen.*
> — LEONARDE DIGGES, *A Boke named Tectonicon* (1556)

> *Now I saw, tho' too late, the Folly of*
> *beginning a Work before we count the Cost,*
> *and before we judge rightly of our own Strength to go through with it.*
> — DANIEL DEFOE, *Robinson Crusoe* (1719)

<!-- [Vol. 4B | Book Page xv | PDF Page 17] -->
<a id="page-xv"></a>

# CONTENTS

| Section | Page |
| :--- | ---: |
| **Preface** | v |
| **Notes on the Exercises** | xi |
| **Mathematical Preliminaries Redux** | 1 |
| $\qquad$ Inequalities | 3 |
| $\qquad$ Martingales | 6 |
| $\qquad$ Tail inequalities from martingales | 8 |
| $\qquad$ Applications | 9 |
| $\qquad$ Statements that are almost sure, or even quite sure | 11 |
| $\qquad$ Exercises | 12 |
| **Chapter 7 — Combinatorial Searching** | 0 |
| 7.2. Generating All Possibilities | 0 |
| $\quad$ 7.2.1. Generating Basic Combinatorial Patterns | 0 |
| $\quad$ 7.2.2. Backtrack Programming | 30 |
| $\qquad$ Data structures | 32 |
| $\qquad$ Walker's method | 33 |
| $\qquad$ Permutations and Langford pairs | 34 |
| $\qquad$ Word rectangles | 36 |
| $\qquad$ Commafree codes | 37 |
| $\qquad$ Dynamic ordering of choices | 38 |
| $\qquad$ Sequential allocation redux | 39 |
| $\qquad$ Lists for the commafree problem | 41 |
| $\qquad$ A general mechanism for doing and undoing | 43 |
| $\qquad$ Backtracking through commafree codes | 44 |
| $\qquad$ Running time estimates | 46 |
| $\qquad$ $*$Estimating the number of solutions | 49 |
| $\qquad$ Factoring the problem | 52 |
| $\qquad$ Historical notes | 53 |
| $\qquad$ Exercises | 55 |
| $\qquad$ 7.2.2.1. Dancing links | 65 |
| $\qquad\quad$ Exact cover problems | 66 |
| $\qquad\quad$ Secondary items | 70 |
| $\qquad\quad$ Progress reports | 73 |
| $\qquad\quad$ Sudoku | 74 |
| $\qquad\quad$ Polyominoes | 79 |
| $\qquad\quad$ Polycubes | 82 |
| $\qquad\quad$ Factoring an exact cover problem | 83 |

<!-- [Vol. 4B | Book Page xvi | PDF Page 18] -->
<a id="page-xvi"></a>

| Section | Page |
| :--- | ---: |
| $\qquad\quad$ Color-controlled covering | 87 |
| $\qquad\quad$ Introducing multiplicity | 92 |
| $\qquad\quad$ $*$A new dance step | 95 |
| $\qquad\quad$ $*$Analysis of Algorithm X | 98 |
| $\qquad\quad$ $*$Analysis of matching problems | 102 |
| $\qquad\quad$ $*$Maintaining a decent focus | 104 |
| $\qquad\quad$ Exploiting local equivalence | 106 |
| $\qquad\quad$ $*$Preprocessing the options | 108 |
| $\qquad\quad$ Minimum-cost solutions | 111 |
| $\qquad\quad$ $*$Implementing the min-cost cutoffs | 116 |
| $\qquad\quad$ $*$Dancing with ZDDs | 119 |
| $\qquad\quad$ Summary | 122 |
| $\qquad\quad$ Historical notes | 123 |
| $\qquad\quad$ Exercises — First set | 124 |
| $\qquad\quad$ Exercises — Second set | 156 |
| $\qquad\quad$ Exercises — Third set | 174 |
| $\qquad$ 7.2.2.2. Satisfiability | 185 |
| $\qquad\quad$ Example applications | 188 |
| $\qquad\quad$ Backtracking algorithms | 211 |
| $\qquad\quad$ Random clauses | 231 |
| $\qquad\quad$ Resolution of clauses | 238 |
| $\qquad\quad$ Clause-learning algorithms | 244 |
| $\qquad\quad$ Monte Carlo algorithms | 261 |
| $\qquad\quad$ The Local Lemma | 265 |
| $\qquad\quad$ $*$Message-passing algorithms | 274 |
| $\qquad\quad$ $*$Preprocessing of clauses | 279 |
| $\qquad\quad$ Encoding constraints into clauses | 281 |
| $\qquad\quad$ Unit propagation and forcing | 287 |
| $\qquad\quad$ Symmetry breaking | 289 |
| $\qquad\quad$ Satisfiability-preserving maps | 291 |
| $\qquad\quad$ One hundred test cases | 297 |
| $\qquad\quad$ Tuning the parameters | 308 |
| $\qquad\quad$ Exploiting parallelism | 312 |
| $\qquad\quad$ History | 313 |
| $\qquad\quad$ Exercises | 317 |

<!-- [Vol. 4B | Book Page xvii | PDF Page 19] -->
<a id="page-xvii"></a>

| Section | Page |
| :--- | ---: |
| **Answers to Exercises** | 370 |
| **Appendix A — Tables of Numerical Quantities** | 656 |
| $\quad$ 1. Fundamental Constants (decimal) | 656 |
| $\quad$ 2. Fundamental Constants (hexadecimal) | 657 |
| $\quad$ 3. Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers | 658 |
| **Appendix B — Index to Notations** | 660 |
| **Appendix C — Index to Algorithms and Theorems** | 666 |
| **Appendix D — Index to Combinatorial Problems** | 667 |
| **Appendix E — Answers to Puzzles in the Answers** | 671 |
| **Index and Glossary** | 674 |

> *We—or the Black Chamber—have a little agreement with [Knuth];*
> *he doesn't publish the real Volume 4 of* The Art of Computer Programming,
> *and they don't render him metabolically challenged.*
> — CHARLES STROSS, *The Atrocity Archive* (2001)

> *In books of this nature I can only suggest you keep it*
> *as simple as the subject will allow.*
> — KODE VICIOUS (2012)

<!-- [Vol. 4B | Book Page xviii | PDF Page 20] -->
<a id="page-xviii"></a>

![Frontispiece: Carved wooden dice](../../assets/vol4b/frontispiece_dice.png)

<!-- [Vol. 4B | Book Page 1 | PDF Page 21] -->
<a id="page-1"></a>

# MATHEMATICAL PRELIMINARIES REDUX

MANY PARTS of this book deal with *discrete probabilities*, namely with a finite or countably infinite set $\Omega$ of atomic events $\omega$, each of which has a given probability $\Pr(\omega)$, where

$$0 \le \Pr(\omega) \le 1 \qquad \text{and} \qquad \sum_{\omega \in \Omega} \Pr(\omega) = 1. \tag{1}$$

This set $\Omega$, together with the function $\Pr$, is called a “probability space.” For example, $\Omega$ might be the set of all ways to shuffle a pack of 52 playing cards, with $\Pr(\omega) = 1/52!$ for every such arrangement.

An *event* is, intuitively, a proposition that can be either true or false with certain probability. It might, for instance, be the statement “the top card is an ace,” with probability $1/13$. Formally, an event $A$ is a subset of $\Omega$, namely the set of all atomic events for which the corresponding proposition $A$ is true; and

$$\Pr(A) = \sum_{\omega \in A} \Pr(\omega) = \sum_{\omega \in \Omega} \Pr(\omega)[\omega \in A]. \tag{2}$$

A *random variable* is a function that assigns a value to every atomic event. We typically use uppercase letters for random variables, and lowercase letters for the values that they might assume; thus, we might say that the probability of the event $X = x$ is $\Pr(X = x) = \sum_{\omega \in \Omega} \Pr(\omega)[X(\omega) = x]$. In our playing card example, the top card $T$ is a random variable, and we have $\Pr(T = \text{Q}\spadesuit) = 1/52$. (Sometimes, as here, the lowercase-letter convention is ignored.)

The random variables $X_1, \dots, X_k$ are said to be *independent* if

$$\Pr(X_1 = x_1 \text{ and } \cdots \text{ and } X_k = x_k) = \Pr(X_1 = x_1)\dots\Pr(X_k = x_k) \tag{3}$$

for all $(x_1, \dots, x_k)$. For example, if $F$ and $S$ denote the face value and suit of the top card $T$, clearly $F$ and $S$ are independent. Hence in particular we have $\Pr(T = \text{Q}\spadesuit) = \Pr(F = \text{Q})\Pr(S = \spadesuit)$. But $T$ is *not* independent of the bottom card, $B$; indeed, we have $\Pr(T = t \text{ and } B = b) \ne 1/52^2$ for *any* cards $t$ and $b$.

A system of $n$ random variables is called $k$-wise independent if no $k$ of its variables are dependent. With pairwise ($2$-wise) independence, for example, we could have variable $X$ independent of $Y$, variable $Y$ independent of $Z$, and variable $Z$ independent of $X$; yet all three variables needn't be independent (see exercise 6). Similarly, $k$-wise independence does not imply $(k + 1)$-wise independence. But $(k + 1)$-wise independence does imply $k$-wise independence.

The *conditional probability* of an event $A$, given an event $B$, is

$$\Pr(A \mid B) = \frac{\Pr(A \cap B)}{\Pr(B)} = \frac{\Pr(A \text{ and } B)}{\Pr(B)}, \tag{4}$$

<!-- [Vol. 4B | Book Page 2 | PDF Page 22] -->
<a id="page-2"></a>

when $\Pr(B) > 0$, otherwise it's $\Pr(A)$. Imagine breaking the whole space $\Omega$ into two parts, $\Omega' = B$ and $\Omega'' = \overline{B} = \Omega \setminus B$, with $\Pr(\Omega') = \Pr(B)$ and $\Pr(\Omega'') = 1 - \Pr(B)$. If $0 < \Pr(B) < 1$, and if we assign new probabilities by the rules

$$\Pr'(\omega) = \Pr(\omega \mid \Omega') = \frac{\Pr(\omega)[\omega \in \Omega']}{\Pr(\Omega')}, \quad \Pr''(\omega) = \Pr(\omega \mid \Omega'') = \frac{\Pr(\omega)[\omega \in \Omega'']}{\Pr(\Omega'')},$$

we obtain new probability spaces $\Omega'$ and $\Omega''$, allowing us to contemplate a world where $B$ is always true and another world where $B$ is always false. It's like taking two branches in a tree, each of which has its own logic. Conditional probability is important for the analysis of algorithms because algorithms often get into different states where different probabilities are relevant. Notice that we always have

$$\Pr(A) = \Pr(A \mid B) \cdot \Pr(B) + \Pr(A \mid \overline{B}) \cdot \Pr(\overline{B}). \tag{5}$$

The events $A_1, \dots, A_k$ are said to be independent if the random variables $[A_1], \dots, [A_k]$ are independent. (Bracket notation applies in the usual way to events-as-statements, not just to events-as-subsets: $[A] = 1$ if $A$ is true, otherwise $[A] = 0$.) Exercise 20 proves that this happens if and only if

$$\Pr\left(\bigcap_{j \in J} A_j\right) = \prod_{j \in J} \Pr(A_j), \qquad \text{for all } J \subseteq \{1, \dots, k\}. \tag{6}$$

In particular, events $A$ and $B$ are independent if and only if $\Pr(A \mid B) = \Pr(A)$.

When the values of a random variable $X$ are real numbers or complex numbers, we've defined its *expected value* $\text{E}\,X$ in Section 1.2.10: We said that

$$\text{E}\,X = \sum_{\omega \in \Omega} X(\omega)\Pr(\omega) = \sum_x x\Pr(X = x), \tag{7}$$

provided that this definition makes sense when the sums are taken over infinitely many nonzero values. (The sum should be absolutely convergent.) A simple but extremely important case arises when $A$ is any event, and when $X = [A]$ is a binary random variable representing the truth of that event; then

$$\text{E}\,[A] = \sum_{\omega \in \Omega} [A](\omega)\Pr(\omega) = \sum_{\omega \in \Omega} [\omega \in A]\Pr(\omega) = \sum_{\omega \in A} \Pr(\omega) = \Pr(A). \tag{8}$$

We've also noted that the expectation of a sum, $\text{E}(X_1 + \cdots + X_k)$, always equals the sum of the expectations, $(\text{E}\,X_1) + \cdots + (\text{E}\,X_k)$, whether or not the random variables $X_j$ are independent. Furthermore the expectation of a product, $\text{E}\,X_1 \dots X_k$, is the product of the expectations, $(\text{E}\,X_1)\dots(\text{E}\,X_k)$, if those variables do happen to be independent. In Section 3.3.2 we defined the covariance,

$$\text{covar}(X, Y) = \text{E}\big((X - \text{E}\,X)(Y - \text{E}\,Y)\big) = (\text{E}\,XY) - (\text{E}\,X)(\text{E}\,Y), \tag{9}$$

which tends to measure the way $X$ and $Y$ depend on each other. The variance, $\text{var}(X)$, is $\text{covar}(X, X)$; the middle formula in (9) shows why it is nonnegative whenever the random variable $X$ takes on only real values.

All of these notions of expected value carry over to *conditional expectation*,

$$\text{E}(X \mid A) = \sum_{\omega \in A} X(\omega)\frac{\Pr(\omega)}{\Pr(A)} = \sum_x x\frac{\Pr(X = x \text{ and } A)}{\Pr(A)}, \tag{10}$$

<!-- [Vol. 4B | Book Page 3 | PDF Page 23] -->
<a id="page-3"></a>

conditioned on any event $A$, when we want to work in the probability space for which $A$ is true. (If $\Pr(A) = 0$, we define $\text{E}(X \mid A) = \text{E}\,X$.) One of the most important formulas, analogous to (5), is

$$\begin{aligned}
\text{E}\,X &= \sum_y \text{E}(X \mid Y = y)\Pr(Y = y) \\
&= \sum_y \sum_x x\Pr(X = x \mid Y = y)\Pr(Y = y).
\end{aligned} \tag{11}$$

Furthermore there's also another important kind of conditional expectation: When $X$ and $Y$ are random variables, it's often helpful to write ‘$\text{E}(X \mid Y)$’ for “the expectation of $X$ given $Y$.” Using that notation, Eq. (11) becomes simply

$$\text{E}\,X = \text{E}\big(\text{E}(X \mid Y)\big). \tag{12}$$

This is a truly marvelous identity, great for hand-waving and for impressing outsiders—except that it can be confusing until you understand what it means.

In the first place, if $Y$ is a Boolean variable, ‘$\text{E}(X \mid Y)$’ might look as if it means ‘$\text{E}(X \mid Y = 1)$’, thus asserting that $Y$ is true, just as ‘$\text{E}(X \mid A)$’ asserts the truth of $A$ in (10). No; that interpretation is wrong, quite wrong. Be warned.

In the second place, you might think of $\text{E}(X \mid Y)$ as a function of $Y$. Well, yes; but the best way to understand $\text{E}(X \mid Y)$ is to regard it as a *random variable*. That's why we're allowed to compute its expected value in (12).

All random variables are functions of the atomic events $\omega$. The value of $\text{E}(X \mid Y)$ at $\omega$ is the average of $X(\omega')$ over all events $\omega'$ such that $Y(\omega') = Y(\omega)$:

$$\text{E}(X \mid Y)(\omega) = \sum_{\omega' \in \Omega} X(\omega')\Pr(\omega')[Y(\omega') = Y(\omega)] / \Pr(Y = Y(\omega)). \tag{13}$$

Similarly, $\text{E}(X \mid Y_1, \dots, Y_r)$ averages over events with $Y_j(\omega') = Y_j(\omega)$ for $1 \le j \le r$.

For example, suppose $X_1$ through $X_n$ are binary random variables constrained by the condition that $\nu(X_1 \dots X_n) = X_1 + \cdots + X_n = m$, where $m$ and $n$ are constants with $0 \le m \le n$; all $\binom{n}{m}$ such bit vectors $X_1 \dots X_n$ are assumed to be equally likely. Clearly $\text{E}\,X_1 = m/n$. But what is $\text{E}(X_2 \mid X_1)$? If $X_1 = 0$, the expectation of $X_2$ is $m/(n - 1)$; otherwise that expectation is $(m - 1)/(n - 1)$; consequently $\text{E}(X_2 \mid X_1) = (m - X_1)/(n - 1)$. And what is $\text{E}(X_k \mid X_1, \dots, X_{k-1})$? The answer is easy, once you get used to the notation: If $\nu(X_1 \dots X_{k-1}) = r$, then $X_k \dots X_n$ is a random bit vector with $\nu(X_k \dots X_n) = m - r$; hence the average value of $X_k$ will be $(m - r)/(n + 1 - k)$ in that case. We conclude that

$$\text{E}(X_k \mid X_1, \dots, X_{k-1}) = \frac{m - \nu(X_1 \dots X_{k-1})}{n + 1 - k}, \qquad \text{for } 1 \le k \le n. \tag{14}$$

The random variables on both sides of these equations are the same.

### Inequalities.

In practice we often want to prove that certain events are rare, in the sense that they occur with very small probability. Conversely, our goal is sometimes to show that an event is *not* rare. And we're in luck, because mathematicians have devised several fairly easy ways to derive upper bounds or lower bounds on probabilities, even when the exact values are unknown.

<!-- [Vol. 4B | Book Page 4 | PDF Page 24] -->
<a id="page-4"></a>

We've already discussed the most important technique of this kind in Section 1.2.10. Stated in highly general terms, the basic idea can be formulated as follows: *Let $f$ be any nonnegative function such that $f(x) \ge s > 0$ when $x \in S$. Then*

$$\Pr(X \in S) \le \text{E}\,f(X)/s, \tag{15}$$

*provided that $\Pr(X \in S)$ and $\text{E}\,f(X)$ both exist.* For example, $f(x) = |x|$ yields

$$\Pr(|X| \ge m) \le \text{E}\,|X|/m \tag{16}$$

whenever $m > 0$. The proof is amazingly simple, because we obviously have

$$\text{E}\,f(X) \ge \Pr(X \in S) \cdot s + \Pr(X \notin S) \cdot 0. \tag{17}$$

Formula (15) is often called *Markov's inequality*, because A. A. Markov discussed the special case $f(x) = |x|^a$ in *Izviestiia Imp. Akad. Nauk* (6) **1** (1907), 707–716. If we set $f(x) = (x - \text{E}\,X)^2$, we get the famous 19th-century inequality of Bienaymé and Chebyshev:

$$\Pr\big(|X - \text{E}\,X| \ge r\big) \le \text{var}(X)/r^2. \tag{18}$$

The case $f(x) = e^{ax}$ is also extremely useful.

Another fundamental estimate, known as *Jensen's inequality* [*Acta Mathematica* **30** (1906), 175–193], applies to *convex* functions $f$; we've seen it so far only as a “hint” to exercise 6.2.2–36(!). The real-valued function $f$ is said to be convex in an interval $I$ of the real line, and $-f$ is said to be concave in $I$, if

$$f(px + qy) \le pf(x) + qf(y) \qquad \text{for all } x, y \in I, \tag{19}$$

whenever $p \ge 0$, $q \ge 0$, and $p + q = 1$. This condition turns out to be equivalent to saying that $f''(x) \ge 0$ for all $x \in I$, if $f$ has a second derivative $f''$. For example, the functions $e^{ax}$ and $x^{2n}$ are convex for all constants $a$ and all nonnegative integers $n$; and if we restrict consideration to positive values of $x$, then $f(x) = x^n$ is convex for *all* integers $n$ (notably $f(x) = 1/x$ when $n = -1$). The functions $\ln(1/x)$ and $x\ln x$ are also convex for $x > 0$. Jensen's inequality states that

$$f(\text{E}\,X) \le \text{E}\,f(X) \tag{20}$$

when $f$ is convex in the interval $I$ and the random variable $X$ takes values only in $I$. (See exercise 42 for a proof.) For example, we have $1/\text{E}\,X \le \text{E}(1/X)$ and $\ln\text{E}\,X \ge \text{E}\ln X$ and $(\text{E}\,X)\ln\text{E}\,X \le \text{E}(X\ln X)$, when $X$ is positive, since the function $\ln x$ is concave for $x > 0$. Notice that (20) actually reduces to the very definition of convexity, (19), in the special case when $X = x$ with probability $p$ and $X = y$ with probability $q = 1 - p$.

Next on our list of remarkably useful inequalities are two classical results that apply to any random variable $X$ whose values are nonnegative integers:

$$\begin{aligned}
\Pr(X > 0) &\le \text{E}\,X; &\qquad &\text{(“the first moment principle”)} \tag{21} \\
\Pr(X > 0) &\ge (\text{E}\,X)^2 / (\text{E}\,X^2). &\qquad &\text{(“the second moment principle”)} \tag{22}
\end{aligned}$$

Formula (21) is obvious, because the left side is $p_1 + p_2 + p_3 + \cdots$ when $p_k$ is the probability that $X = k$, while the right side is $p_1 + 2p_2 + 3p_3 + \cdots$.

<!-- [Vol. 4B | Book Page 5 | PDF Page 25] -->
<a id="page-5"></a>

Formula (22) isn't quite so obvious; it is $p_1 + p_2 + p_3 + \cdots$ on the left and $(p_1 + 2p_2 + 3p_3 + \cdots)^2 / (p_1 + 4p_2 + 9p_3 + \cdots)$ on the right. However, as we saw with Markov's inequality, there is a remarkably simple proof, once we happen to discover it: If $X$ is nonnegative but not always zero, we have

$$\begin{aligned}
\text{E}\,X^2 &= \text{E}(X^2 \mid X > 0)\Pr(X > 0) + \text{E}(X^2 \mid X = 0)\Pr(X = 0) \\
&= \text{E}(X^2 \mid X > 0)\Pr(X > 0) \\
&\ge \big(\text{E}(X \mid X > 0)\big)^2 \Pr(X > 0) = (\text{E}\,X)^2 / \Pr(X > 0).
\end{aligned} \tag{23}$$

In fact this proof shows that the second moment principle is valid even when $X$ is not restricted to integer values (see exercise 46). Furthermore the argument can be strengthened to show that (22) holds even when $X$ can take arbitrary *negative* values, provided only that $\text{E}\,X \ge 0$ (see exercise 47). See also exercise 118.

Exercise 54 applies (21) and (22) to the study of random graphs.

Another important inequality, which applies in the special case where $X = X_1 + \cdots + X_m$ is the sum of *binary* random variables $X_j$, was introduced more recently by S. M. Ross [*Probability, Statistics, and Optimization* (New York: Wiley, 1994), 185–190], who calls it the “conditional expectation inequality”:

$$\Pr(X > 0) \ge \sum_{j=1}^m \frac{\text{E}\,X_j}{\text{E}(X \mid X_j = 1)}. \tag{24}$$

Ross showed that the right-hand side of this inequality is always at least as big as the bound $(\text{E}\,X)^2 / (\text{E}\,X^2)$ that we get from the second moment principle (see exercise 50). Furthermore, (24) is often easier to compute, even though it may look more complicated at first glance.

For example, his method applies nicely to the problem of estimating a reliability polynomial, $f(p_1, \dots, p_n)$, when $f$ is a monotone Boolean function; here $p_j$ represents the probability that component $j$ of a system is “up.” We observed in Section 7.1.4 that reliability polynomials can be evaluated exactly, using BDD methods, when $n$ is reasonably small; but approximations are necessary when $f$ gets complicated. The simple example $f(x_1, \dots, x_5) = x_1 x_2 x_3 \lor x_2 x_3 x_4 \lor x_4 x_5$ illustrates Ross's general method: Let $(Y_1, \dots, Y_5)$ be independent binary random variables, with $\text{E}\,Y_j = p_j$; and let $X = X_1 + X_2 + X_3$, where $X_1 = Y_1 Y_2 Y_3$, $X_2 = Y_2 Y_3 Y_4$, and $X_3 = Y_4 Y_5$ correspond to the prime implicants of $f$. Then $\Pr(X > 0) = \Pr(f(Y_1, \dots, Y_5) = 1) = \text{E}\,f(Y_1, \dots, Y_5) = f(p_1, \dots, p_5)$, because the $Y$'s are independent. And we can evaluate the bound in (24) easily:

$$\Pr(X > 0) \ge \frac{p_1 p_2 p_3}{1 + p_4 + p_4 p_5} + \frac{p_2 p_3 p_4}{p_1 + 1 + p_5} + \frac{p_4 p_5}{p_1 p_2 p_3 + p_2 p_3 + 1}. \tag{25}$$

If, for example, each $p_j$ is $0.9$, this formula gives $\approx 0.848$, while $(\text{E}\,X)^2 / (\text{E}\,X^2) \approx 0.847$; the true value, $p_1 p_2 p_3 + p_2 p_3 p_4 + p_4 p_5 - p_1 p_2 p_3 p_4 - p_2 p_3 p_4 p_5$, is $0.9558$.

Many other important inequalities relating to expected values have been discovered, of which the most significant for our purposes in this book is the *FKG inequality* discussed in exercise 61. It yields easy proofs that certain events are correlated, as illustrated in exercise 62.

<!-- [Vol. 4B | Book Page 6 | PDF Page 26] -->
<a id="page-6"></a>

### Martingales.

A sequence of dependent random variables can be difficult to analyze, but if those variables obey invariant constraints we can often exploit their structure. In particular, the “martingale” property, named after a classic betting strategy (see exercise 67), proves to be amazingly useful when it applies. Joseph L. Doob featured martingales in his pioneering book *Stochastic Processes* (New York: Wiley, 1953), and developed their extensive theory.

The sequence $\langle Z_n \rangle = Z_0, Z_1, Z_2, \dots$ of real-valued random variables is called a *martingale* if it satisfies the condition

$$\text{E}(Z_{n+1} \mid Z_0, \dots, Z_n) = Z_n \qquad \text{for all } n \ge 0. \tag{26}$$

(We also implicitly assume, as usual, that the expectations $\text{E}\,Z_n$ are well defined.) For example, when $n = 0$, the random variable $\text{E}(Z_1 \mid Z_0)$ must be the same as the random variable $Z_0$ (see exercise 63).

Figure P illustrates George Pólya's famous “urn model” [F. Eggenberger and G. Pólya, *Zeitschrift für angewandte Math. und Mech.* **3** (1923), 279–289], which is associated with a particularly interesting martingale. Imagine an urn that initially contains two balls, one red and one black. Repeatedly remove a randomly chosen ball from the urn, then replace it and contribute a new ball of the same color. The numbers $(r, b)$ of red and black balls will follow a path in the diagram, with the respective local probabilities indicated on each branch.

One can show without difficulty that all $n + 1$ nodes on level $n$ of Fig. P will be reached with the same probability, $1/(n + 1)$. Furthermore, the probability that a red ball is chosen when going from any level to the next is always $1/2$. Thus the urn scheme might seem at first glance to be rather tame and uniform. But in fact the process turns out to be full of surprises, because any inequity between red and black tends to perpetuate itself. For example, if the first ball chosen is black, so that we go from $(1, 1)$ to $(1, 2)$, the probability is only $2\ln 2 - 1 \approx .386$ that the red balls will ever overtake the black ones in the future (see exercise 88).

One good way to analyze Pólya's process is to use the fact that the ratios $r/(r + b)$ form a martingale. Each visit to the urn changes this ratio either to $(r + 1)/(r + b + 1)$ (with probability $r/(r + b)$) or to $r/(r + b + 1)$ (with probability $b/(r + b)$); so the expected new ratio is $(rb + r^2 + r)/((r + b)(r + b + 1)) = r/(r + b)$, no different from what it was before. More formally, let $X_0 = 1$, and for $n > 0$ let $X_n$ be the random variable ‘$[\text{the } n\text{th ball chosen is red}]$’. Then there are $X_0 + \cdots + X_n$ red balls and $\overline{X}_0 + \cdots + \overline{X}_n + 1$ black balls at level $n$ of Fig. P; and the sequence $\langle Z_n \rangle$ is a martingale if we define

$$Z_n = (X_0 + \cdots + X_n)/(n + 2). \tag{27}$$

In practice it's usually most convenient to define martingales $Z_0, Z_1, \dots$ in terms of auxiliary random variables $X_0, X_1, \dots$, as we've just done. The sequence $\langle Z_n \rangle$ is said to be a *martingale with respect to the sequence* $\langle X_n \rangle$ if $Z_n$ is a function of $(X_0, \dots, X_n)$ that satisfies

$$\text{E}(Z_{n+1} \mid X_0, \dots, X_n) = Z_n \qquad \text{for all } n \ge 0. \tag{28}$$

<!-- [Vol. 4B | Book Page 7 | PDF Page 27] -->
<a id="page-7"></a>

![Fig. P. Pólya's urn model.](../../assets/vol4b/fig_p_polya_urn.png)

**Fig. P.** Pólya's urn model. The probability of taking any downward path from $(1, 1)$ to $(r, b)$ is the product of the probabilities shown on the branches.

Furthermore we say that a sequence $\langle Y_n \rangle$ is *fair with respect to the sequence* $\langle X_n \rangle$ if $Y_n$ is a function of $(X_0, \dots, X_n)$ that satisfies the simpler condition

$$\text{E}(Y_{n+1} \mid X_0, \dots, X_n) = 0 \qquad \text{for all } n \ge 0; \tag{29}$$

and we call $\langle Y_n \rangle$ *fair* whenever

$$\text{E}(Y_{n+1} \mid Y_0, \dots, Y_n) = 0 \qquad \text{for all } n \ge 0. \tag{30}$$

Exercise 77 proves that (28) implies (26) and that (29) implies (30); thus an auxiliary sequence $\langle X_n \rangle$ is sufficient but not necessary for defining martingales and fair sequences.

Whenever $\langle Z_n \rangle$ is a martingale, we obtain a fair sequence $\langle Y_n \rangle$ by letting $Y_0 = Z_0$ and $Y_n = Z_n - Z_{n-1}$ for $n > 0$, because the identity $\text{E}(Y_{n+1} \mid Z_0, \dots, Z_n) = \text{E}(Z_{n+1} - Z_n \mid Z_0, \dots, Z_n) = Z_n - Z_n$ shows that $\langle Y_n \rangle$ is fair with respect to $\langle Z_n \rangle$. Conversely, whenever $\langle Y_n \rangle$ is fair, we obtain a martingale $\langle Z_n \rangle$ by letting $Z_n = Y_0 + \cdots + Y_n$, because the identity $\text{E}(Z_{n+1} \mid Y_0, \dots, Y_n) = \text{E}(Z_n + Y_{n+1} \mid Y_0, \dots, Y_n) = Z_n$ shows that $\langle Z_n \rangle$ is a martingale with respect to $\langle Y_n \rangle$. In other words, fairness and martingaleness are essentially equivalent. The $Y$'s represent unbiased “tweaks” that change one $Z$ to its successor.

It's easy to construct fair sequences. For example, every sequence of *independent* random variables with mean $0$ is fair. And if $\langle Y_n \rangle$ is fair with respect to $\langle X_n \rangle$, so is the sequence $\langle Y'_n \rangle$ defined by $Y'_n = f_n(X_0, \dots, X_{n-1})Y_n$ when $f_n(X_0, \dots, X_{n-1})$ is almost *any* function whatsoever! (We need only keep $f_n$ small enough that $\text{E}\,Y'_n$ is well defined.) In particular, we can let $f_n(X_0, \dots, X_{n-1}) = 0$ for all large $n$, thereby making $\langle Z_n \rangle$ eventually fixed.

A sequence of functions $N_n(x_0, \dots, x_{n-1})$ is called a *stopping rule* if each value is either $0$ or $1$ and if $N_n(x_0, \dots, x_{n-1}) = 0$ implies $N_{n+1}(x_0, \dots, x_n) = 0$. We can assume that $N_0 = 1$. The number of steps before stopping, with respect to a sequence of random variables $\langle X_n \rangle$, is then the random variable

$$N = N_1(X_0) + N_2(X_0, X_1) + N_3(X_0, X_1, X_2) + \cdots. \tag{31}$$

(Intuitively, $N_n(x_0, \dots, x_{n-1})$ means $[\text{the values } X_0 = x_0, \dots, X_{n-1} = x_{n-1} \text{ do \emph{not} stop the process}]$; hence it's really more about “going” than “stopping.”) Any martingale $Z_n = Y_0 + \cdots + Y_n$ with respect to $\langle X_n \rangle$ can be adapted to

<!-- [Vol. 4B | Book Page 8 | PDF Page 28] -->
<a id="page-8"></a>

stop with this strategy if we change it to $Z'_n = Y'_0 + \cdots + Y'_n$, where $Y'_n = N_n(X_0, \dots, X_{n-1})Y_n$. Gamblers who wish to “quit when ahead” are using the stopping rule $N_{n+1}(X_0, \dots, X_n) = [Z'_n \le 0]$, when $Z'_n$ is their current balance.

Notice that if the stopping rule always stops after at most $m$ steps—in other words, if the function $N_m(x_0, \dots, x_{m-1})$ is identically zero—then we have $Z'_m = Z'_N$, because $Z'_n$ doesn't change after the process has stopped. Therefore $\text{E}\,Z'_N = \text{E}\,Z'_m = \text{E}\,Z'_0 = \text{E}\,Z_0$: *No stopping rule can change the expected outcome of a martingale when the number of steps is bounded.*

An amusing game of chance called Ace Now illustrates this optional stopping principle. Take a deck of cards, shuffle it and place the cards face down; then turn them face up one at a time as follows: Just before seeing the $n$th card, you are supposed to say either “Stop” or “Deal,” based on the cards you've already observed. (If $n = 52$ you *must* say “Stop.”) After you've decided to stop, you win $\$12$ if the next card is an ace; otherwise you lose $\$1$. What is the best strategy for playing this game? Should you hold back until you have a pretty good chance at the $\$12$? What is the worst strategy? Exercise 82 has the answer.

### Tail inequalities from martingales.

The essence of martingales is *equality* of expectations. Yet martingales turn out to be important in the analysis of algorithms because we can use them to derive *inequalities*, namely to show that certain events occur with very small probability.

To begin our study, let's introduce inequality into Eq. (26): A sequence $\langle Z_n \rangle$ is called a *submartingale* if it satisfies

$$\text{E}(Z_{n+1} \mid Z_0, \dots, Z_n) \ge Z_n \qquad \text{for all } n \ge 0. \tag{32}$$

Similarly, it's called a *supermartingale* if ‘$\ge$’ is changed to ‘$\le$’ in the left-hand part of this definition. (Thus a martingale is both sub- and super-.) In a submartingale we have $\text{E}\,Z_0 \le \text{E}\,Z_1 \le \text{E}\,Z_2 \le \cdots$, by taking expectations in (32). A supermartingale, similarly, has ever *smaller* expectations as $n$ grows. One way to remember the difference between submartingales and supermartingales is to observe that their names are the reverse of what you might expect.

Submartingales are significant largely because of the fact that they're quite common. Indeed, if $\langle Z_n \rangle$ is any martingale and if $f$ is any convex function, then $\langle f(Z_n) \rangle$ is a submartingale (see exercise 84). For example, the sequences $\langle |Z_n| \rangle$ and $\langle \max(Z_n, c) \rangle$ and $\langle Z_n^2 \rangle$ and $\langle e^{Z_n} \rangle$ all are submartingales whenever $\langle Z_n \rangle$ is known to be a martingale. If, furthermore, $Z_n$ is always positive, then $\langle Z_n^3 \rangle$ and $\langle 1/Z_n \rangle$ and $\langle \ln(1/Z_n) \rangle$ and $\langle Z_n \ln Z_n \rangle$, etc., are submartingales.

If we modify a submartingale by applying a stopping rule, it's easy to see that we get another submartingale. Furthermore, if that stopping rule is guaranteed to quit within $m$ steps, we'll have $\text{E}\,Z_m \ge \text{E}\,Z_N = \text{E}\,Z'_N = \text{E}\,Z'_m$. Therefore *no stopping rule can increase the expected outcome of a submartingale, when the number of steps is bounded.*

That comparatively simple observation has many important consequences. For example, exercise 86 uses it to give a simple proof of the so-called “maximal

<!-- [Vol. 4B | Book Page 9 | PDF Page 29] -->
<a id="page-9"></a>

inequality”: *If $\langle Z_n \rangle$ is a nonnegative submartingale then*

$$\Pr\big(\max(Z_0, Z_1, \dots, Z_n) \ge x\big) \le \text{E}\,Z_n / x, \qquad \text{for all } x > 0. \tag{33}$$

Special cases of this inequality are legion. For instance, martingales $\langle Z_n \rangle$ satisfy

$$\begin{aligned}
\Pr\big(\max(|Z_0|, |Z_1|, \dots, |Z_n|) \ge x\big) &\le \text{E}\,|Z_n| / x, &\qquad &\text{for all } x > 0; \tag{34} \\
\Pr\big(\max(Z_0^2, Z_1^2, \dots, Z_n^2) \ge x\big) &\le \text{E}\,Z_n^2 / x, &\qquad &\text{for all } x > 0. \tag{35}
\end{aligned}$$

Relation (35) is known as *Kolmogorov's inequality*, because A. N. Kolmogorov proved it when $Z_n = X_1 + \cdots + X_n$ is the sum of independent random variables with $\text{E}\,X_k = 0$ and $\text{var}\,X_k = \sigma_k^2$ for $1 \le k \le n$ [*Math. Annalen* **99** (1928), 309–311]. In that case $\text{var}\,Z_n = \sigma_1^2 + \cdots + \sigma_n^2 = \sigma^2$, and the inequality can be written

$$\Pr\big(|X_1| < t\sigma, \; |X_1 + X_2| < t\sigma, \; \dots, \; |X_1 + \cdots + X_n| < t\sigma\big) \ge 1 - 1/t^2. \tag{36}$$

Chebyshev's inequality gives only $\Pr\big(|X_1 + \cdots + X_n| < t\sigma\big) \ge 1 - 1/t^2$, which is a considerably weaker result.

Another important inequality applies in the common case where we have good bounds on the terms $Y_1, \dots, Y_n$ that enter into the standard representation $Z_n = Y_0 + Y_1 + \cdots + Y_n$ of a martingale. This one is called the *Hoeffding–Azuma inequality*, after papers by W. Hoeffding [*J. Amer. Statistical Association* **58** (1963), 13–30] and K. Azuma [*Tôhoku Math. Journal* (2) **19** (1967), 357–367]. It reads as follows: *If $\langle Y_n \rangle$ is any fair sequence with $a_n \le Y_n \le b_n$ when $Y_0, Y_1, \dots, Y_{n-1}$ are given, then*

$$\Pr(Y_1 + \cdots + Y_n \ge x) \le e^{-2x^2 / ((b_1 - a_1)^2 + \cdots + (b_n - a_n)^2)}. \tag{37}$$

The same bound applies to $\Pr(Y_1 + \cdots + Y_n \le -x)$, since $-b_n \le -Y_n \le -a_n$; so

$$\Pr\big(|Y_1 + \cdots + Y_n| \ge x\big) \le 2e^{-2x^2 / ((b_1 - a_1)^2 + \cdots + (b_n - a_n)^2)}. \tag{38}$$

Exercise 90 breaks the proof of this result into small steps. In fact, the proof even shows that $a_n$ and $b_n$ may be functions of $\{Y_0, \dots, Y_{n-1}\}$.

### Applications.

The Hoeffding–Azuma inequality is useful in the analysis of many algorithms because it applies to “Doob martingales,” a very general class of martingales that J. L. Doob featured as Example 1 in his *Stochastic Processes* (1953), page 92. (In fact, he had already considered them many years earlier, in *Trans. Amer. Math. Soc.* **47** (1940), 486.) Doob martingales arise from *any* sequence of random variables $\langle X_n \rangle$, independent or not, and from any *other* random variable $Q$: We simply define

$$Z_n = \text{E}(Q \mid X_0, \dots, X_n). \tag{39}$$

Then, as Doob pointed out, the resulting sequence is a martingale (see exercise 91). In our applications, $Q$ is an aspect of some algorithm that we wish to study, and the variables $X_0, X_1, \dots$ reflect the inputs to the algorithm. For example, in an algorithm that uses random bits, the $X$'s are those bits.

Consider a hashing algorithm in which $t$ objects are placed into $m$ random lists, where the $n$th object goes into list $X_n$; thus $1 \le X_n \le m$ for $1 \le n \le t$, and we assume that each of the $m^t$ possibilities is equally likely. Let $Q(x_1, \dots, x_t)$ be

<!-- [Vol. 4B | Book Page 10 | PDF Page 30] -->
<a id="page-10"></a>

the number of lists that remain empty after the objects have been placed into lists $x_1, \dots, x_t$, and let $Z_n = \text{E}(Q \mid X_1, \dots, X_n)$ be the associated Doob martingale. Then $Z_0 = \text{E}\,Q$ is the *average* number of empty lists; and $Z_t = Q(X_1, \dots, X_t)$ is the *actual* number, in any particular run of the algorithm.

What fair sequence corresponds to this martingale? If $1 \le n \le t$, the random variable $Y_n = Z_n - Z_{n-1}$ is $f_n(X_1, \dots, X_n)$, where $f_n(x_1, \dots, x_n)$ is the average of

$$\begin{aligned}
\Delta(x_1, \dots, x_t) = \sum_{x=1}^m \Pr(X_n = x)\big(&Q(x_1, \dots, x_{n-1}, x_n, x_{n+1}, \dots, x_t) \\
&- Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t)\big)
\end{aligned} \tag{40}$$

taken over all $m^{t-n}$ values of $(x_{n+1}, \dots, x_t)$.

In our application the function $Q(x_1, \dots, x_t)$ has the property that

$$\big|Q(x_1, \dots, x_{n-1}, x', x_{n+1}, \dots, x_t) - Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t)\big| \le 1 \tag{41}$$

for all $x$ and $x'$, because a change to any one hash address always changes the number of empty lists by either $1$, $0$, or $-1$. Consequently, for any fixed setting of the variables $(x_1, \dots, x_{n-1}, x_{n+1}, \dots, x_t)$, we have

$$\max_{x_n} \Delta(x_1, \dots, x_t) \le \min_{x_n} \Delta(x_1, \dots, x_t) + 1. \tag{42}$$

The Hoeffding–Azuma inequality (37) therefore allows us to conclude that

$$\Pr(Z_t - Z_0 \ge x) = \Pr(Y_1 + \cdots + Y_t \ge x) \le e^{-2x^2/t}. \tag{43}$$

Furthermore, $Z_0$ in this example is $m(m - 1)^t / m^t$, because exactly $(m - 1)^t$ of the $m^t$ possible hash sequences leave any particular list empty. And the random variable $Z_t$ is the actual number of empty lists when the algorithm is run. Hence we can, for example, set $x = \sqrt{t\ln f(t)}$ in (43), thereby proving that

$$\Pr\Big(Z_t \ge (m - 1)^t / m^{t-1} + \sqrt{t\ln f(t)}\,\Big) \le 1 / f(t)^2. \tag{44}$$

The same upper bound applies to $\Pr\big(Z_t \le (m - 1)^t / m^{t-1} - \sqrt{t\ln f(t)}\,\big)$.

Notice that the inequality (41) was crucial in this analysis. Therefore the strategy we've used to prove (43) is often called the “method of bounded differences.” In general, a function $Q(x_1, \dots, x_t)$ is said to satisfy a *Lipschitz condition* in coordinate $n$ if we have

$$\big|Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t) - Q(x_1, \dots, x_{n-1}, x', x_{n+1}, \dots, x_t)\big| \le c_n \tag{45}$$

for all $x$ and $x'$. (This terminology mimics a well-known but only slightly similar constraint that was introduced long ago into functional analysis by Rudolf Lipschitz [*Crelle* **63** (1864), 296–308].) Whenever condition (45) holds, for a function $Q$ associated with a Doob martingale for *independent* random variables $X_1, \dots, X_t$, we can prove that $\Pr(Y_1 + \cdots + Y_t \ge x) \le \exp\big(-2x^2 / (c_1^2 + \cdots + c_t^2)\big)$.

Let's work out one more example, due to Colin McDiarmid [*London Math. Soc. Lecture Notes* **141** (1989), 148–188, §8(a)]: Again we consider independent integer-valued random variables $X_1, \dots, X_t$ with $1 \le X_n \le m$ for $1 \le n \le t$;

<!-- [Vol. 4B | Book Page 11 | PDF Page 31] -->
<a id="page-11"></a>

but this time we allow each $X_n$ to have a different probability distribution. Furthermore we define $Q(x_1, \dots, x_t)$ to be the *minimum number of bins* into which objects of sizes $x_1, \dots, x_t$ can be packed, where each bin has capacity $m$.

This bin-packing problem sounds a lot harder than the hashing problem that we just solved. Indeed, the task of evaluating $Q(x_1, \dots, x_t)$ is well known to be NP-complete [see M. R. Garey and D. S. Johnson, *SICOMP* **4** (1975), 397–411]. Yet $Q$ obviously satisfies the condition (45) with $c_n = 1$ for $1 \le n \le t$. Therefore the method of bounded differences tells us that inequality (43) is true, in spite of the apparent difficulty of this problem!

The only difference between this bin-packing problem and the hashing problem is that we're clueless about the value of $Z_0$. Nobody knows how to compute $\text{E}\,Q(X_1, \dots, X_t)$, except for very special distributions of the random variables. However—and this is the magic of martingales—we do know that, whatever the value is, the actual numbers $Z_t$ will be tightly concentrated around that average.

If all the $X$'s have the same distribution, the values $\beta_t = \text{E}\,Q(X_1, \dots, X_t)$ satisfy $\beta_{t+t'} \le \beta_t + \beta_{t'}$, because we could always pack the $t$ and $t'$ items separately. Therefore, by the subadditive law (see the answer to exercise 2.5–39), $\beta_t / t$ approaches a limit $\beta$ as $t \to \infty$. Still, however, random trials won't give us decent bounds on that limit, because we have no good way to compute the $Q$ function.

> *If only he could have enjoyed Martingale for its beauty and its peace*
> *without being chained to it by this band of responsibility and guilt!*
> — P. D. JAMES, *Cover Her Face* (1962)

### Statements that are almost sure, or even quite sure.

Probabilities that depend on an integer $n$ often have the property that they approach $0$ or $1$ as $n \to \infty$, and special terminology simplifies the discussion of such phenomena. If, say, $A_n$ is an event for which $\lim_{n \to \infty} \Pr(A_n) = 1$, it's convenient to express this fact in words by saying, “$A_n$ occurs almost surely, when $n$ is large.” (Indeed, we usually don't bother to state that $n$ is large, if we already understand that $n$ is approaching infinity in the context of the current discussion.)

For example, if we toss a fair coin $n$ times, we'll find that the coin almost surely comes up heads more than $.49n$ times, but fewer than $.51n$ times.

Furthermore, we'll occasionally want to express this concept tersely in formulas, by writing just ‘a.s.’ instead of spelling out the words “almost surely.” For instance, the statement just made about $n$ coin tosses can be formulated as

$$.49n < X_1 + \cdots + X_n < .51n \quad \text{a.s.}, \tag{46}$$

if $X_1, \dots, X_n$ are independent binary random variables, each with $\text{E}\,X_j = 1/2$. In general a statement such as “$A_n$ a.s.” means that $\lim_{n \to \infty} \Pr(A_n) = 1$; or, equivalently, that $\lim_{n \to \infty} \Pr(\overline{A}_n) = 0$. It's asymptotically almost sure.

If $A_n$ and $B_n$ are both a.s., then the combined event $C_n = A_n \cap B_n$ is also a.s., regardless of whether those events are independent. The reason is that $\Pr(\overline{C}_n) = \Pr(\overline{A}_n \cup \overline{B}_n) \le \Pr(\overline{A}_n) + \Pr(\overline{B}_n)$, which approaches $0$ as $n \to \infty$.

Thus, to prove (46) we need only show that $X_1 + \cdots + X_n > .49n$ a.s. and that $X_1 + \cdots + X_n < .51n$ a.s., or in other words that $\Pr(X_1 + \cdots + X_n \le .49n)$

<!-- [Vol. 4B | Book Page 12 | PDF Page 32] -->
<a id="page-12"></a>

and $\Pr(X_1 + \cdots + X_n \ge .51n)$ both approach $0$. Those probabilities are actually equal, by symmetry between heads and tails; so we need only show that $p_n = \Pr(X_1 + \cdots + X_n \le .49n)$ approaches $0$. And that's no sweat, because we know from exercise 1.2.10–21 that $p_n \le e^{-.0001n}$.

In fact, we've proved more: We've shown that $p_n$ is *superpolynomially small*, namely that

$$p_n = O(n^{-K}) \qquad \text{for all fixed numbers } K. \tag{47}$$

When the probability of an event $\overline{A}_n$ is superpolynomially small, we say that $A_n$ holds “quite surely,” and abbreviate that by ‘q.s.’. In other words, we've proved

$$.49n < X_1 + \cdots + X_n < .51n \quad \text{q.s.} \tag{48}$$

We've seen that the combination of any two a.s. events is a.s.; hence the combination of any finite number of a.s. events is also a.s. That's nice, but q.s. events are even nicer: *The combination of any polynomial number of q.s. events is also q.s.* For example, if $n^4$ different people each toss $n$ coins, it is quite sure that *every one of them*, without exception, will obtain between $.49n$ and $.51n$ heads!

(When making such asymptotic statements we ignore the inconvenient truth that our bound on the failure of the assertion, $2n^4 e^{-.0001n}$ in this case, becomes negligible only when $n$ is greater than $700{,}000$ or so.)

### EXERCISES

**1.** [*M21*] (*Nontransitive dice.*) Suppose three biased dice with the respective faces

![Three biased dice A, B, C](../../assets/vol4b/mpr_ex1_dice.png)

are rolled independently at random.

- **a)** Show that $\Pr(A > B) = \Pr(B > C) = \Pr(C > A) = 5/9$.
- **b)** Find dice with $\Pr(A > B)$, $\Pr(B > C)$, $\Pr(C > A)$ all *greater* than $5/9$.
- **c)** If Fibonacci dice have $F_m$ faces instead of just six, show that we could have

$$\Pr(A > B) = \Pr(B > C) = F_{m-1}/F_m \quad \text{and} \quad \Pr(C > A) = F_{m-1}/F_m \pm 1/F_m^2.$$

**2.** [*M32*] Prove that the previous exercise is asymptotically *optimum*, in the sense that $\min\big(\Pr(A > B), \Pr(B > C), \Pr(C > A)\big) < 1/\phi$, regardless of the number of faces.

**3.** [*22*] (*Lake Wobegon dice.*) Continuing the previous exercises, find three dice such that $\Pr\big(A > \frac{1}{3}(A + B + C)\big) \ge \Pr\big(B > \frac{1}{3}(A + B + C)\big) \ge \Pr\big(C > \frac{1}{3}(A + B + C)\big) \ge 16/27$. Each face of each die should be $\boxed{\cdot}$ or $\boxed{\cdot\,\cdot}$ or $\boxed{\cdot\cdot\cdot}$ or $\boxed{:\,:}$ or $\boxed{:\!\cdot\!:}$ or $\boxed{:::}$.

**4.** [*22*] (*Nontransitive Bingo.*) Each player in the game of NanoBingo has a card containing four numbers from the set $S = \{1, 2, 3, 4, 5, 6\}$, arranged in two rows. An announcer calls out the elements of $S$, in random order; the first player whose card has a horizontal row with both numbers called shouts “Bingo!” and wins. (Or victory is

<!-- [Vol. 4B | Book Page 13 | PDF Page 33] -->
<a id="page-13"></a>

shared when there are multiple Bingoes.) For example, consider the four cards

![Four NanoBingo cards A, B, C, D](../../assets/vol4b/mpr_ex4_bingo.png)

If the announcer calls “$6, 2, 5, 1$” when $A$ plays against $B$, then $A$ wins; but the sequence “$1, 3, 2$” would yield a tie. One can show that $\Pr(A \text{ beats } B) = \frac{336}{720}$, $\Pr(B \text{ beats } A) = \frac{312}{720}$, and $\Pr(A \text{ and } B \text{ tie}) = \frac{72}{720}$. Determine the probabilities of all possible outcomes when there are (a) two (b) three (c) four different players using those cards.

► **5.** [*HM22*] (T. M. Cover, 1989.) Common wisdom asserts that longer games favor the stronger player, because they provide more evidence of the relative skills.

However, consider an $n$-round game in which Alice scores $A_1 + \cdots + A_n$ points while Bob scores $B_1 + \cdots + B_n$ points. Here each of $A_1, \dots, A_n$ are independent random variables with the same distribution, all representing Alice's strength; similarly, each of $B_1, \dots, B_n$ independently represent Bob's strength (and are independent of the $A$'s). Suppose Alice wins with probability $P_n$.

- **a)** Show that it's possible to have $P_1 = .99$ but $P_{1000} < .0001$.
- **b)** Let $m_k = 2^{k^3}$, $n_k = 2^{k^2 + k}$, and $q_k = 2^{-k^2}/D$, where $D = 2^{-0} + 2^{-1} + 2^{-4} + 2^{-9} + \cdots \approx 1.56447$. Suppose the random variable $A$ takes the values $(m_0, m_2, m_4, \dots)$ with probabilities $(q_0, q_2, q_4, \dots)$; otherwise $A = 0$. Independently, the random variable $B$ takes the values $(m_1, m_3, m_5, \dots)$ with probabilities $(q_1, q_3, q_5, \dots)$; otherwise $B = 0$. What are $\Pr(A > B)$, $\Pr(A < B)$, and $\Pr(A = B)$?
- **c)** With the distributions in (b), prove that $P_{n_k} \to [k \text{ even}]$ as $k \to \infty$.

► **6.** [*M22*] Consider random Boolean (or binary) vectors $X_1 \dots X_n$, where $n \ge 2$, with the following distribution: The vector $x_1 \dots x_n$ occurs with probability $1/(n - 1)^2$ if $x_1 + \cdots + x_n = 2$, with probability $(n - 2)/(2n - 2)$ if $x_1 + \cdots + x_n = 0$, and with probability $0$ otherwise. Show that the components are pairwise independent (that is, $X_i$ is independent of $X_j$ when $i \ne j$); but they are not $k$-wise independent for $k > 2$.

Also find a joint distribution, depending only on $\nu x = x_1 + \cdots + x_n$, that is $k$-wise independent for $k = 2$ and $k = 3$ but not $k = 4$.

**7.** [*M30*] (Ernst Schulte-Geers, 2012.) Generalizing exercise 6, construct a $\nu x$-based distribution that has $k$-wise but not $(k + 1)$-wise independence, given $k \ge 1$.

► **8.** [*M20*] Suppose the Boolean vector $x_1 \dots x_n$ occurs with probability $(2 + (-1)^{\nu x}) / 2^{n+1}$, where $\nu x = x_1 + \cdots + x_n$. For what $k$ is this distribution $k$-wise independent?

**9.** [*M20*] Find a distribution of Boolean vectors $x_1 \dots x_n$ such that any two components are dependent; yet if we know the value of any $x_j$, the remaining components are $(n - 1)$-wise independent. *Hint:* The answer is so simple, you might feel hornswoggled.

► **10.** [*M21*] Let $Y_1, \dots, Y_m$ be independent and uniformly distributed elements of $\{0, 1, \dots, p - 1\}$, where $p$ is prime. Also let $X_j = (j^m + Y_1 j^{m-1} + \cdots + Y_m) \bmod p$, for $1 \le j \le n$. For what $k$ are the $X$'s $k$-wise independent?

**11.** [*M20*] If $X_1, \dots, X_{2n}$ are independent random variables with the same discrete distribution, and if $\alpha$ is any real number whatsoever, prove that

$$\Pr\left(\left|\frac{X_1 + \cdots + X_{2n}}{2n} - \alpha\right| \le \left|\frac{X_1 + \cdots + X_n}{n} - \alpha\right|\right) > \frac{1}{2}.$$

**12.** [*21*] Which of the following four statements are equivalent to the statement that $\Pr(A \mid B) > \Pr(A)$? (i) $\Pr(B \mid A) > \Pr(B)$; (ii) $\Pr(A \mid B) > \Pr(A \mid \overline{B})$; (iii) $\Pr(B \mid A) > \Pr(B \mid \overline{A})$; (iv) $\Pr(\overline{A} \mid \overline{B}) > \Pr(\overline{A} \mid B)$.

**13.** [*15*] True or false: $\Pr(A \mid C) > \Pr(A)$ if $\Pr(A \mid B) > \Pr(A)$ and $\Pr(B \mid C) > \Pr(B)$.

<!-- [Vol. 4B | Book Page 14 | PDF Page 34] -->
<a id="page-14"></a>

**14.** [*10*] (Thomas Bayes, 1763.) Prove the “chain rule” for conditional probability:

$$\Pr(A_1 \cap \cdots \cap A_n) = \Pr(A_1)\Pr(A_2 \mid A_1)\dots\Pr(A_n \mid A_1 \cap \cdots \cap A_{n-1}).$$

**15.** [*12*] True or false: $\Pr(A \mid B \cap C)\Pr(B \mid C) = \Pr(A \cap B \mid C)$.

**16.** [*M15*] Under what circumstances is $\Pr(A \mid B) = \Pr(A \cup C \mid B)$?

► **17.** [*15*] Evaluate the conditional probability $\Pr(T \text{ is an ace} \mid B = \text{Q}\spadesuit)$ in the playing card example of the text, where $T$ and $B$ denote the top and bottom cards.

**18.** [*20*] Let $M$ and $m$ be the maximum and minimum values of the random variable $X$. Prove that $\text{var}\,X \le (M - \text{E}\,X)(\text{E}\,X - m)$.

► **19.** [*HM28*] Let $X$ be a random nonnegative integer, with $\Pr(X = x) = 1/2^{x+1}$, and suppose that $X = (\dots X_2 X_1 X_0)_2$ and $X + 1 = (\dots Y_2 Y_1 Y_0)_2$ in binary notation.

- **a)** What is $\text{E}\,X_n$? *Hint:* Express this number in the binary number system.
- **b)** Prove that the random variables $\{X_0, X_1, \dots, X_{n-1}\}$ are independent.
- **c)** Find the mean and variance of $S = X_0 + X_1 + X_2 + \cdots$.
- **d)** Find the mean and variance of $R = X_0 \oplus X_1 \oplus X_2 \oplus \cdots$.
- **e)** Let $\pi = (11.p_0 p_1 p_2 \dots)_2$. What is the probability that $X_n = p_n$ for all $n \ge 0$?
- **f)** What is $\text{E}\,Y_n$? Show that $Y_0$ and $Y_1$ are *not* independent.
- **g)** Find the mean and variance of $T = Y_0 + Y_1 + Y_2 + \cdots$.

**20.** [*M18*] Let $X_1, \dots, X_k$ be binary random variables for which we know that $\text{E}\big(\prod_{j \in J} X_j\big) = \prod_{j \in J} \text{E}\,X_j$ for all $J \subseteq \{1, \dots, k\}$. Prove that the $X$'s are independent.

**21.** [*M20*] Find a small-as-possible example of random variables $X$ and $Y$ that satisfy $\text{covar}(X, Y) = 0$, that is, $\text{E}\,XY = (\text{E}\,X)(\text{E}\,Y)$, although they aren't independent.

► **22.** [*M20*] Use Eq. (8) to prove the “union inequality”

$$\Pr(A_1 \cup \cdots \cup A_n) \le \Pr(A_1) + \cdots + \Pr(A_n).$$

► **23.** [*M21*] If each $X_k$ is an independent binary random variable with $\text{E}\,X_k = p$, the *cumulative binomial distribution* $B_{m,n}(p)$ is the probability that $X_1 + \cdots + X_n \le m$. Thus it's easy to see that $B_{m,n}(p) = \sum_{k=0}^m \binom{n}{k} p^k (1 - p)^{n-k}$.

Show that $B_{m,n}(p)$ is *also* equal to $\sum_{k=0}^m \binom{n-m-1+k}{k} p^k (1 - p)^{n-m}$, for $0 \le m \le n$. *Hint:* Consider the random variables $J_1, J_2, \dots$, and $T$ defined by the rule that $X_j = 0$ if and only if $j$ has one of the $T$ values $\{J_1, J_2, \dots, J_T\}$, where $1 \le J_1 < J_2 < \cdots < J_T \le n$. What is $\Pr(T \ge r \text{ and } J_r = s)$?

► **24.** [*HM28*] The cumulative binomial distribution also has many other properties.

- **a)** Prove that $B_{m,n}(p) = (n - m)\binom{n}{m} \int_p^1 x^m (1 - x)^{n-1-m} dx$, for $0 \le m < n$.
- **b)** Use that formula to prove that $B_{m,n}(m/n) > \frac{1}{2}$, for $0 \le m < n/2$. *Hint:* Show that $\int_0^{m/n} x^m (1 - x)^{n-1-m} dx < \int_{m/n}^1 x^m (1 - x)^{n-1-m} dx$.
- **c)** Show furthermore that $B_{m,n}(m/n) > \frac{1}{2}$ when $n/2 \le m \le n$. [Thus $m$ is the *median* value of $X_1 + \cdots + X_n$, when $p = m/n$ and $m$ is an integer.]

**25.** [*M25*] Suppose $X_1, X_2, \dots$ are independent random binary variables, with means $\text{E}\,X_k = p_k$. Let $\left(\!\binom{n}{k}\!\right)$ be the probability that $X_1 + \cdots + X_n = k$; thus $\left(\!\binom{n}{k}\!\right) = p_n \left(\!\binom{n-1}{k-1}\!\right) + q_n \left(\!\binom{n-1}{k}\!\right) = [z^k](q_1 + p_1 z)\dots(q_n + p_n z)$, where $q_k = 1 - p_k$.

- **a)** Prove that $\left(\!\binom{n}{k}\!\right) \ge \left(\!\binom{n}{k+1}\!\right)$, if $p_j \le (k + 1)/(n + 1)$ for $1 \le j \le n$.
- **b)** Furthermore $\left(\!\binom{n}{k}\!\right) \le \binom{n}{k} p^k q^{n-k}$, if $p_j \le p \le k/n$ for $1 \le j \le n$.

**26.** [*M27*] Continuing exercise 25, prove that $\left(\!\binom{n}{k}\!\right)^2 \ge \left(\!\binom{n}{k-1}\!\right) \left(\!\binom{n}{k+1}\!\right) \big(1 + \frac{1}{k}\big)\big(1 + \frac{1}{n-k}\big)$ for $0 < k < n$. *Hint:* Consider $r_{n,k} = \left(\!\binom{n}{k}\!\right) / \binom{n}{k}$.

<!-- [Vol. 4B | Book Page 15 | PDF Page 35] -->
<a id="page-15"></a>

**27.** [*M22*] Find an expression for the generalized cumulative binomial distribution $\sum_{k=0}^m \left(\!\binom{n}{k}\!\right)$ that is analogous to the alternative formula in exercise 23.

**28.** [*HM28*] (W. Hoeffding, 1956.) Let $X = X_1 + \cdots + X_n$ and $p_1 + \cdots + p_n = np$ in exercise 25, and suppose that $\text{E}\,g(X) = \sum_{k=0}^n g(k) \left(\!\binom{n}{k}\!\right)$ for some function $g$.

- **a)** Prove that $\text{E}\,g(X) \le \sum_{k=0}^n g(k) \binom{n}{k} p^k (1 - p)^{n-k}$ if $g$ is convex in $[0 \mathinner{..} n]$.
- **b)** If $g$ isn't convex, show that the maximum of $\text{E}\,g(X)$, over all choices of $\{p_1, \dots, p_n\}$ with $p_1 + \cdots + p_n = np$ can always be attained by a set of probabilities for which at most three distinct values $\{0, a, 1\}$ occur among the $p_j$.
- **c)** Furthermore $\sum_{k=0}^m \left(\!\binom{n}{k}\!\right) \le B_{m,n}(p)$, whenever $p_1 + \cdots + p_n = np \ge m + 1$.

**29.** [*HM29*] (S. M. Samuels, 1965.) Continuing exercise 28, prove that we have $B_{m,n}(p) \ge \big((1 - p)(m + 1) / ((1 - p)m + 1)\big)^{n-m}$ whenever $np \le m + 1$.

**30.** [*HM34*] Let $X_1, \dots, X_n$ be independent random variables whose values are nonnegative integers, where $\text{E}\,X_k = 1$ for all $k$, and let $p = \Pr(X_1 + \cdots + X_n \le n)$.

- **a)** What is $p$, if each $X_k$ takes only the values $0$ and $n + 1$?
- **b)** Show that, in any set of distributions that minimize $p$, each $X_k$ assumes only two integer values, $0$ and $m_k$, where $1 \le m_k \le n + 1$.
- **c)** Furthermore we have $p > 1/e$, if each $X_k$ has the same two-valued distribution.

► **31.** [*M20*] Assume that $A_1, \dots, A_n$ are random events such that, for every subset $I \subseteq \{1, \dots, n\}$, the probability $\Pr\big(\bigcap_{i \in I} A_i\big)$ that all $A_i$ for $i \in I$ occur simultaneously is $\pi_I$; here $\pi_I$ is a number with $0 \le \pi_I \le 1$, and $\pi_\emptyset = 1$. Show that the probability of any combination of the events, $\Pr\big(f([A_1], \dots, [A_n])\big)$ for any Boolean function $f$, can be found by expanding $f$'s multilinear reliability polynomial $f([A_1], \dots, [A_n])$ and replacing each term $\prod_{i \in I} [A_i]$ by $\pi_I$. For example, the reliability polynomial of $x_1 \oplus x_2 \oplus x_3$ is $x_1 + x_2 + x_3 - 2x_1 x_2 - 2x_1 x_3 - 2x_2 x_3 + 4x_1 x_2 x_3$; hence $\Pr([A_1] \oplus [A_2] \oplus [A_3]) = \pi_1 + \pi_2 + \pi_3 - 2\pi_{12} - 2\pi_{13} - 2\pi_{23} + 4\pi_{123}$. (Here ‘$\pi_{12}$’ is short for $\pi_{\{1,2\}}$, etc.)

**32.** [*M21*] Not all sets of numbers $\pi_I$ in the preceding exercise can arise in an actual probability distribution. For example, if $I \subseteq J$ we must have $\pi_I \ge \pi_J$. What is a necessary and sufficient condition for the $2^n$ values of $\pi_I$ to be legitimate?

**33.** [*M20*] Suppose $X$ and $Y$ are binary random variables whose joint distribution is defined by the probability generating function $G(w, z) = \text{E}(w^X z^Y) = pw + qz + rwz$, where $p, q, r > 0$ and $p + q + r = 1$. Use the definitions in the text to compute the probability generating function $\text{E}(z^{\text{E}(X \mid Y)})$ for the conditional expectation $\text{E}(X \mid Y)$.

**34.** [*M17*] Write out an algebraic proof of (12), using the definitions (7) and (13).

► **35.** [*M22*] True or false: (a) $\text{E}(\text{E}(X \mid Y) \mid Y) = \text{E}(X \mid Y)$; (b) $\text{E}(\text{E}(X \mid Y) \mid Z) = \text{E}(X \mid Z)$.

**36.** [*M21*] Simplify the formulas (a) $\text{E}(f(X) \mid X)$; (b) $\text{E}\big(f(Y)\,\text{E}(g(X) \mid Y)\big)$.

► **37.** [*M20*] Suppose $X_1 \dots X_n$ is a random permutation of $\{1, \dots, n\}$, with every permutation occurring with probability $1/n!$. What is $\text{E}(X_k \mid X_1, \dots, X_{k-1})$?

**38.** [*M26*] Let $X_1 \dots X_n$ be a random restricted growth string of length $n$, each with probability $1/\varpi_n$ (see Section 7.2.1.5). What is $\text{E}(X_k \mid X_1, \dots, X_{k-1})$?

► **39.** [*HM21*] A hen lays $N$ eggs, where $\Pr(N = n) = e^{-\mu} \mu^n / n!$ obeys the Poisson distribution. Each egg hatches with probability $p$, independent of all other eggs. Let $K$ be the resulting number of chicks. Express (a) $\text{E}(K \mid N)$, (b) $\text{E}\,K$, and (c) $\text{E}(N \mid K)$ in terms of $N$, $K$, $\mu$, and $p$.

**40.** [*M16*] Suppose $X$ is a random variable with $X \le M$, and let $m$ be any value with $m < M$. Show that $\Pr(X > m) \ge (\text{E}\,X - m)/(M - m)$.

<!-- [Vol. 4B | Book Page 16 | PDF Page 36] -->
<a id="page-16"></a>

**41.** [*HM21*] Which of the following functions are convex in the set of all real numbers $x$? (a) $|x|^a$, where $a$ is a constant; (b) $\sum_{k \ge n} x^k / k!$, where $n \ge 0$ is an integer; (c) $e^{e^{|x|}}$; (d) $f(x)[x \in I] + \infty[x \notin I]$, where $f$ is convex in the interval $I$.

**42.** [*HM21*] Prove Jensen's inequality (20).

► **43.** [*M18*] Use (12) and (20) to strengthen (20): *If $f$ is convex in $I$ and if the random variable $X$ takes values in $I$, then $f(\text{E}\,X) \le \text{E}\big(f(\text{E}(X \mid Y))\big) \le \text{E}\,f(X)$.*

► **44.** [*M25*] If $f$ is convex on the real line and if $\text{E}\,X = 0$, prove that $\text{E}\,f(aX) \le \text{E}\,f(bX)$ whenever $0 \le a \le b$.

**45.** [*M18*] Derive the first moment principle (21) from Markov's inequality (15).

**46.** [*M15*] Explain why $\text{E}(X^2 \mid X > 0) \ge \big(\text{E}(X \mid X > 0)\big)^2$ in (23).

**47.** [*M15*] If $X$ is random and $Y = \max(0, X)$, show that $\text{E}\,Y \ge \text{E}\,X$ and $\text{E}\,Y^2 \le \text{E}\,X^2$.

► **48.** [*M20*] Suppose $X_1, \dots, X_n$ are independent random variables with $\text{E}\,X_k = 0$ and $\text{E}\,X_k^2 = \sigma_k^2$ for $1 \le k \le n$. Chebyshev's inequality tells us that $\Pr(|X_1 + \cdots + X_n| \ge a) \le (\sigma_1^2 + \cdots + \sigma_n^2)/a^2$; show that the second moment principle gives a somewhat better one-sided estimate, $\Pr(X_1 + \cdots + X_n \ge a) \le (\sigma_1^2 + \cdots + \sigma_n^2) / (a^2 + \sigma_1^2 + \cdots + \sigma_n^2)$, if $a \ge 0$.

**49.** [*M20*] If $X$ is random and $\ge 0$, prove that $\Pr(X = 0) \le (\text{E}\,X^2)/(\text{E}\,X)^2 - 1$.

► **50.** [*M27*] Let $X = X_1 + \cdots + X_m$ be the sum of binary random variables, with $\text{E}\,X_j = p_j$. Let $J$ be independent of the $X$'s, and uniformly distributed in $\{1, \dots, m\}$.

- **a)** Prove that $\Pr(X > 0) = \sum_{j=1}^m \text{E}(X_j / X \mid X_j > 0) \cdot \Pr(X_j > 0)$.
- **b)** Therefore (24) holds. *Hint:* Use Jensen's inequality with $f(x) = 1/x$.
- **c)** What are $\Pr(X_J = 1)$ and $\Pr(J = j \mid X_J = 1)$?
- **d)** Let $t_j = \text{E}(X \mid J = j \text{ and } X_J = 1)$. Prove that $\text{E}\,X^2 = \sum_{j=1}^m p_j t_j$.
- **e)** Jensen's inequality now implies that the right side of (24) is $\ge (\text{E}\,X)^2 / (\text{E}\,X^2)$.

► **51.** [*M21*] Show how to use the conditional expectation inequality (24) to obtain also an *upper* bound on the value of a reliability polynomial, and apply your method to the case illustrated in (25).

**52.** [*M21*] What lower bound does inequality (24) give for the reliability polynomial of the symmetric function $S_{\ge k}(x_1, \dots, x_n)$, when $p_1 = \cdots = p_n = p$?

**53.** [*M20*] Use (24) to obtain a lower bound for the reliability polynomial of the *nonmonotonic* Boolean function $f(x_1, \dots, x_6) = x_1 x_2 \bar{x}_3 \lor x_2 x_3 \bar{x}_4 \lor \cdots \lor x_5 x_6 \bar{x}_1 \lor x_6 x_1 \bar{x}_2$.

► **54.** [*M22*] Suppose each edge of a random graph on the vertices $\{1, \dots, n\}$ is present with probability $p$, independent of every other edge. If $u, v, w$ are distinct vertices, let $X_{uvw}$ be the binary random variable $[\{u, v, w\} \text{ is a } 3\text{-clique}]$; thus $X_{uvw} = [u \mathrel{\text{---}} v][u \mathrel{\text{---}} w][v \mathrel{\text{---}} w]$, and $\text{E}\,X_{uvw} = p^3$. Also let $X = \sum_{1 \le u < v < w \le n} X_{uvw}$ be the total number of $3$-cliques. Use the (a) first and (b) second moment principle to derive bounds on the probability that the graph contains at least one $3$-clique.

**55.** [*23*] Evaluate the upper and lower bounds in the previous exercise numerically in the case $n = 10$, and compare them to the true probability, when (a) $p = 1/2$; (b) $p = 1/10$.

**56.** [*HM20*] Evaluate the upper and lower bounds of exercise 54 asymptotically when $p = \lambda / n$ and $n \to \infty$.

► **57.** [*M21*] Obtain a lower bound for the probability in exercise 54(b) by using the conditional expectation inequality (24) instead of the second moment principle (22).

<!-- [Vol. 4B | Book Page 17 | PDF Page 37] -->
<a id="page-17"></a>

**58.** [*M22*] Generalizing exercise 54, find bounds on the probability that a random graph on $n$ vertices has a $k$-clique, when each edge has probability $p$.

► **59.** [*HM30*] (*The four functions theorem.*) The purpose of this exercise is to prove an inequality that applies to four sequences $\langle a_n \rangle$, $\langle b_n \rangle$, $\langle c_n \rangle$, $\langle d_n \rangle$ of nonnegative numbers:

$$a_j b_k \le c_{j \mathbin{|} k} d_{j \mathbin{\&} k} \quad \text{for } 0 \le j, k < \infty \quad \text{implies} \quad \sum_{j=0}^\infty \sum_{k=0}^\infty a_j b_k \le \sum_{j=0}^\infty \sum_{k=0}^\infty c_j d_k. \tag{*}$$

(The sums will be $\infty$ if they don't converge.) Although the inequality might appear at first to be merely a curiosity, of interest only to a few lovers of esoteric formulas, we shall see that it's a fundamental result with many applications of great importance.

- **a)** Prove the special case where $a_j = b_j = c_j = d_j = 0$ for $j \ge 2$, namely that

$$\begin{aligned}
a_0 b_0 \le c_0 d_0, \quad a_0 b_1 &\le c_1 d_0, \quad a_1 b_0 \le c_1 d_0, \quad \text{and} \quad a_1 b_1 \le c_1 d_1 \\
&\text{implies} \quad (a_0 + a_1)(b_0 + b_1) \le (c_0 + c_1)(d_0 + d_1).
\end{aligned}$$

Can equality hold in the first four relations but not in the last one? Can equality hold in the last relation but not in the first four?
- **b)** Use that result to prove $(*)$ when $a_j = b_j = c_j = d_j = 0$ for all $j \ge 2^n$, given $n > 0$.
- **c)** Conclude that $(*)$ is true in general.

► **60.** [*M21*] If $\mathcal{F}$ is a family of sets, and if $\alpha$ is a function that maps sets into real numbers, let $\alpha(\mathcal{F}) = \sum_{S \in \mathcal{F}} \alpha(S)$. Suppose $\mathcal{F}$ and $\mathcal{G}$ are finite families of sets for which nonnegative set functions $\alpha$, $\beta$, $\gamma$, and $\delta$ have been defined with the property that

$$\alpha(S)\,\beta(T) \le \gamma(S \cup T)\,\delta(S \cap T) \qquad \text{for all } S \in \mathcal{F} \text{ and } T \in \mathcal{G}.$$

- **a)** Use exercise 59 to prove that $\alpha(\mathcal{F})\,\beta(\mathcal{G}) \le \gamma(\mathcal{F} \sqcup \mathcal{G})\,\delta(\mathcal{F} \sqcap \mathcal{G})$.
- **b)** In particular, $|\mathcal{F}||\mathcal{G}| \le |\mathcal{F} \sqcup \mathcal{G}||\mathcal{F} \sqcap \mathcal{G}|$ for all families $\mathcal{F}$ and $\mathcal{G}$.

► **61.** [*M28*] Consider random sets in which $S$ occurs with probability $\mu(S)$, where

$$\mu(S) \ge 0 \quad \text{and} \quad \mu(S)\,\mu(T) \le \mu(S \cup T)\,\mu(S \cap T) \quad \text{for all sets } S \text{ and } T. \tag{**}$$

Assume also that $U = \bigcup_{\mu(S) > 0} S$ is a finite set.

- **a)** Prove the *FKG inequality* (which is named for C. M. Fortuin, P. W. Kasteleyn, and J. Ginibre): If $f$ and $g$ are real-valued set functions, then

$$f(S) \le f(T) \;\text{ and }\; g(S) \le g(T) \;\text{ for all } S \subseteq T \quad \text{implies} \quad \text{E}(fg) \ge (\text{E}\,f)(\text{E}\,g).$$

Here, as usual, $\text{E}\,f$ stands for $\sum_S \mu(S)f(S)$. The conclusion can also be written ‘$\text{covar}(f, g) \ge 0$’, using the notation of (9); we say that $f$ and $g$ are “positively correlated” when this is true. (The awkward term “nonnegatively correlated” would be more accurate, because $f$ and $g$ might actually be independent.) *Hint:* Prove the result first in the special case that both $f$ and $g$ are nonnegative.
- **b)** Furthermore,

$$\begin{aligned}
f(S) \ge f(T) \;\text{ and }\; g(S) \ge g(T) \;\text{ for all } S \subseteq T \quad &\text{implies} \quad \text{E}(fg) \ge (\text{E}\,f)(\text{E}\,g); \\
f(S) \le f(T) \;\text{ and }\; g(S) \ge g(T) \;\text{ for all } S \subseteq T \quad &\text{implies} \quad \text{E}(fg) \le (\text{E}\,f)(\text{E}\,g).
\end{aligned}$$

- **c)** It isn't necessary to verify condition $(**)$ for all sets, if $(**)$ is known to hold for sufficiently many pairs of “neighboring” sets. Given $\mu$, let's say that set $S$ is *supported* if $\mu(S) \ne 0$. Prove that $(**)$ holds for all $S$ and $T$ whenever the following three conditions are satisfied: (i) If $S$ and $T$ are supported, so are $S \cup T$ and $S \cap T$.

<!-- [Vol. 4B | Book Page 18 | PDF Page 38] -->
<a id="page-18"></a>

  (ii) If $S$ and $T$ are supported and $S \subseteq T$, the elements of $T \setminus S$ can be labeled $t_1, \dots, t_k$ such that each of the intermediate sets $S \cup \{t_1, \dots, t_j\}$ is supported, for $1 \le j \le k$. (iii) Condition $(**)$ holds whenever $S = R \cup s$ and $T = R \cup t$ and $s, t \notin R$.
- **d)** The *multivariate Bernoulli distribution* $B(p_1, \dots, p_m)$ on subsets of $\{1, \dots, m\}$ is

$$\mu(S) = \left(\prod_{j=1}^m p_j^{[j \in S]}\right)\left(\prod_{j=1}^m (1 - p_j)^{[j \notin S]}\right),$$

given $0 \le p_1, \dots, p_m \le 1$. (Thus each element $j$ is included independently with probability $p_j$, as in exercise 25.) Show that this distribution satisfies $(**)$.
- **e)** Describe other simple distributions for which $(**)$ holds.

► **62.** [*M20*] Suppose the $m = \binom{n}{2}$ edges $E$ of a random graph $G$ on $n$ vertices are chosen with the Bernoulli distribution $B(p_1, \dots, p_m)$. Let $f(E) = [G \text{ is connected}]$ and $g(E) = [G \text{ is } 4\text{-colorable}]$. Prove that $f$ is negatively correlated with $g$.

**63.** [*M17*] Suppose $Z_0$ and $Z_1$ are random ternary variables with $\Pr(Z_0 = a \text{ and } Z_1 = b) = p_{ab}$ for $0 \le a, b \le 2$, where $p_{00} + p_{01} + \cdots + p_{22} = 1$. What can you say about those nine probabilities $p_{ab}$ when $\text{E}(Z_1 \mid Z_0) = Z_0$?

► **64.** [*M22*] (a) If $\text{E}(Z_{n+1} \mid Z_n) = Z_n$ for all $n \ge 0$, is $\langle Z_n \rangle$ a martingale? (b) If $\langle Z_n \rangle$ is a martingale, is $\text{E}(Z_{n+1} \mid Z_n) = Z_n$ for all $n \ge 0$?

**65.** [*M21*] If $\langle Z_n \rangle$ is any martingale, show that any subsequence $\langle Z_{m(n)} \rangle$ is also a martingale, where the nonnegative integers $\langle m(n) \rangle$ satisfy $m(0) < m(1) < m(2) < \cdots$.

► **66.** [*M22*] Find all martingales $Z_0, Z_1, \dots$ such that each random variable $Z_n$ assumes only the values $\pm n$.

**67.** [*M20*] The Equitable Bank of El Dorado features a money machine such that, if you insert $k$ dollars, you receive $2k$ dollars back with probability exactly $1/2$; otherwise you get nothing. Thus you either gain $\$k$ or lose $\$k$, and your expected profit is $\$0$. (Of course these transactions are all done electronically.)

- **a)** Consider, however, the following scheme: Insert $\$1$; if that loses, insert $\$2$; if that also loses, insert $\$4$; then $\$8$, etc. If you first succeed after inserting $2^n$ dollars, stop (and take the $2^{n+1}$ dollars). What's your expected net profit at the end?
- **b)** Continuing (a), what's the expected total amount that you put into the machine?
- **c)** If $Z_n$ is your net profit after $n$ trials, show that $\langle Z_n \rangle$ is a martingale.

**68.** [*HM23*] When J. H. Quick (a student) visited El Dorado, he decided to proceed by making repeated bets of $\$1$ each, and to stop when he first came out ahead. (He was in no hurry, and was well aware of the perils of the high-stakes strategy in exercise 67.)

- **a)** What martingale $\langle Z_n \rangle$ corresponds to this more conservative strategy?
- **b)** Let $N$ be the number of bets that Quick made before stopping. What is the probability that $N = n$?
- **c)** What is the probability that $N \ge n$?
- **d)** What is $\text{E}\,N$?
- **e)** What is the probability that $\min(Z_0, Z_1, \dots) = -m$? (Possible “gambler's ruin.”)
- **f)** What is the expected number of indices $n$ such that $Z_n = -m$, given $m \ge 0$?

**69.** [*M20*] Section 1.2.5 discusses two basic ways by which we can go from permutations of $\{1, \dots, n - 1\}$ to permutations of $\{1, \dots, n\}$: “Method 1” inserts $n$ among the previous elements in all possible ways; “Method 2” puts a number $k$ from $1$ to $n$ in the final position, and adds $1$ to each previous number that was $\ge k$.

<!-- [Vol. 4B | Book Page 19 | PDF Page 39] -->
<a id="page-19"></a>

Show that, using either method, every permutation can be associated with a node of Fig. P, using a rule that obeys the probability assumptions of Pólya's urn model.

**70.** [*M25*] If Pólya's urn model is generalized so that we start with $c$ balls of *different* colors, is there a martingale that generalizes Fig. P?

**71.** [*M21*] (G. Pólya.) What is the probability of going from node $(r, b)$ to node $(r', b')$ in Fig. P, given $r, r', b$, and $b'$ with $r' \ge r$ and $b' \ge b$?

**72.** [*M23*] Let $X_n$ be the red-ball indicator for Pólya's urn, as discussed in the text. What is $\text{E}(X_{n_1} X_{n_2} \dots X_{n_m})$ when $0 < n_1 < n_2 < \cdots < n_m$?

**73.** [*M24*] The ratio $Z_n = r/(n + 2)$ at node $(r, n + 2 - r)$ of Fig. P is not the only martingale definable on Pólya's urn. For example, $r[n = r - 1]$ is another; so is $r\binom{n+1}{r}/2^n$.

Find the most general martingale $\langle Z_n \rangle$ for this model: Given any sequence $a_0, a_1, \dots$, show that there's exactly one suitable function $Z_n = f(r, n)$ such that $f(1, k) = a_k$.

**74.** [*M20*] (*Bernard Friedman's urn.*) Instead of contributing a ball of the same color, as in Fig. P, suppose we use the *opposite* color. Then the process changes to

![Bernard Friedman's urn model](../../assets/vol4b/mpr_ex74_friedman_urn.png)

and the probabilities of reaching each node become quite different. What are they?

**75.** [*M25*] Find an interesting martingale for Bernard Friedman's urn.

**76.** [*M20*] If $\langle Z_n \rangle$ and $\langle Z'_n \rangle$ are martingales, is $\langle Z_n + Z'_n \rangle$ a martingale?

**77.** [*M21*] Prove or disprove: If $\langle Z_n \rangle$ is a martingale with respect to $\langle X_n \rangle$, then $\langle Z_n \rangle$ is a martingale with respect to itself (that is, a martingale).

**78.** [*M20*] A sequence of random variables $\langle V_n \rangle$ for which $\text{E}(V_{n+1} \mid V_0, \dots, V_n) = 1$ is called “multiplicatively fair.” Show that $Z_n = V_0 V_1 \dots V_n$ is a martingale in such a case. Conversely, does every martingale lead to a multiplicatively fair sequence?

**79.** [*M20*] (*De Moivre's martingale.*) Let $X_1, X_2, \dots$ be a sequence of independent coin tosses, with $\Pr([\text{“heads” occurred on the } n\text{th toss}]) = \Pr(X_n = 1) = p$ for each $n$. Show that $Z_n = (q/p)^{2(X_1 + \cdots + X_n) - n}$ defines a martingale, where $q = 1 - p$.

**80.** [*M20*] Are the following statements true or false for every fair sequence $\langle Y_n \rangle$? (a) $\text{E}(Y_3^2 Y_5) = 0$. (b) $\text{E}(Y_3 Y_5^2) = 0$. (c) $\text{E}(Y_{n_1} Y_{n_2} \dots Y_{n_m}) = 0$ if $n_1 < n_2 < \cdots < n_m$.

**81.** [*M21*] Suppose $\text{E}(X_{n+1} \mid X_0, \dots, X_n) = X_n + X_{n-1}$ for $n \ge 0$, where $X_{-1} = 0$. Find sequences $a_n$ and $b_n$ of coefficients so that $Z_n = a_n X_n + b_n X_{n-1}$ is a martingale, where $Z_0 = X_0$ and $Z_1 = 2X_0 - X_1$. (We might call this a “Fibonacci martingale.”)

► **82.** [*M20*] In the game of Ace Now, let $X_n = [\text{the } n\text{th card is an ace}]$, with $X_0 = 0$.

- **a)** Show that $Z_n = (4 - X_1 - \cdots - X_n)/(52 - n)$ satisfies (28) for $0 \le n < 52$.
- **b)** Consequently $\text{E}\,Z_N = 1/13$, regardless of the stopping rule employed.
- **c)** Hence all strategies are equally good (or bad); you win $\$0$ on average.

<!-- [Vol. 4B | Book Page 20 | PDF Page 40] -->
<a id="page-20"></a>

► **83.** [*HM22*] Given a sequence $\langle X_n \rangle$ of independent and nonnegative random variables, let $S_n = X_1 + \cdots + X_n$. If $N_n(x_0, \dots, x_{n-1})$ is any stopping rule and if $N$ is defined by (31), prove that $\text{E}\,S_N = \text{E}\sum_{k=1}^N \text{E}\,X_k$. (In particular, if $\text{E}\,X_n = \text{E}\,X_1$ for all $n > 0$ we have “Wald's equation,” which states that $\text{E}\,S_N = (\text{E}\,N)(\text{E}\,X_1)$.)

**84.** [*HM21*] Let $f(x)$ be a convex function for $a \le x \le b$, and assume that $\langle Z_n \rangle$ is a martingale such that $a \le Z_n \le b$ for all $n \ge 0$. (Possibly $a = -\infty$ and/or $b = +\infty$.)

- **a)** Prove that $\langle f(Z_n) \rangle$ is a submartingale.
- **b)** What can you say if the sequence $\langle Z_n \rangle$ is assumed only to be a submartingale?

**85.** [*M20*] Suppose there are $R_n$ red balls and $B_n$ black balls at level $n$ of Pólya's urn (Fig. P). Prove that the sequence $\langle R_n / B_n \rangle$ is a submartingale.

► **86.** [*M22*] Prove (33) by inventing a suitable stopping rule $N_{n+1}(Z_0, \dots, Z_n)$.

**87.** [*M18*] What does the maximal inequality (33) reveal about the chances that Pólya's urn will hold thrice as many red balls as black balls at some point?

► **88.** [*HM30*] Let $S = \sup Z_n$ be the least upper bound of $Z_n$ as $n \to \infty$ in Fig. P.

- **a)** Prove that $S > 1/2$ with probability $\ln 2 \approx .693$.
- **b)** Similarly, show that $\Pr(S > 2/3) = \ln 3 - \pi/\sqrt{27} \approx .494$.
- **c)** Generalize to $\Pr\big(S > (t - 1)/t\big)$, for all $t \ge 2$. *Hint:* See exercise 7.2.1.6–36.

**89.** [*M17*] Let $(X_1, \dots, X_n)$ be random variables that have the Bernoulli distribution $B(p_1, \dots, p_n)$, and suppose $c_1, \dots, c_n$ are nonnegative. Use (37) to show that

$$\Pr(c_1 X_1 + \cdots + c_n X_n \ge c_1 p_1 + \cdots + c_n p_n + x) \le e^{-2x^2 / (c_1^2 + \cdots + c_n^2)}.$$

**90.** [*HM25*] The Hoeffding–Azuma inequality (37) can be derived as follows:

- **a)** Show first that $\Pr(Y_1 + \cdots + Y_n \ge x) \le \text{E}(e^{(Y_1 + \cdots + Y_n)t}) / e^{tx}$ for all $t > 0$.
- **b)** If $0 \le p \le 1$ and $q = 1 - p$, show that $e^{yt} \le e^{f(t)} + y e^{g(t)}$ when $-p \le y \le q$ and $t > 0$, where $f(t) = -pt + \ln(q + p e^t)$ and $g(t) = -pt + \ln(e^t - 1)$.
- **c)** Prove that $f(t) \le t^2/8$. *Hint:* Use Taylor's formula, Eq. 1.2.11.3–(5).
- **d)** Consequently $a \le Y \le b$ implies $e^{Yt} \le e^{(b - a)^2 t^2 / 8} + Y h(t)$, for some function $h(t)$.
- **e)** Let $c = (c_1^2 + \cdots + c_n^2)/2$, where $c_k = b_k - a_k$. Prove that $\text{E}(e^{(Y_1 + \cdots + Y_n)t}) \le e^{c t^2 / 4}$.
- **f)** We obtain (37) by choosing the best value of $t$.

**91.** [*M20*] Prove that Doob's general formula (39) always defines a martingale.

► **92.** [*M20*] Let $\langle Q_n \rangle$ be the Doob martingale that corresponds to Pólya's urn (27) when $Q = X_m$, for some fixed $m > 0$. Calculate $Q_0$, $Q_1$, $Q_2$, etc.

**93.** [*M20*] Solve the text's hashing problem under the more general model considered in the bin-packing problem: Each variable $X_n$ has probability $p_{nk}$ of being equal to $k$, for $1 \le n \le t$ and $1 \le k \le m$. What formula do you get instead of (44)?

► **94.** [*M22*] Where is the fact that the variables $\{X_1, \dots, X_t\}$ are independent used in the previous exercise?

**95.** [*M20*] True or false: “Pólya's urn q.s. accumulates more than $100$ red balls.”

**96.** [*HM22*] Let $X$ be the number of heads seen in $n$ flips of an unbiased coin. Decide whether each of the following statements about $X$ is a.s., q.s., or neither, as $n \to \infty$:

$$\begin{aligned}
\text{(i)} \quad &|X - n/2| < \sqrt{n}\ln n; &\qquad
\text{(ii)} \quad &|X - n/2| < \sqrt{n\ln n}; \\
\text{(iii)} \quad &|X - n/2| < \sqrt{n\ln\ln n}; &\qquad
\text{(iv)} \quad &|X - n/2| < \sqrt{n}.
\end{aligned}$$

► **97.** [*HM21*] Suppose $\lfloor n^{1+\delta} \rfloor$ items are hashed into $n$ bins, where $\delta$ is a positive constant. Prove that every bin q.s. gets between $\frac{1}{2}n^\delta$ and $2n^\delta$ of them.
<!-- [Vol. 4B | Book Page 21 | PDF Page 41] -->
<a id="page-21"></a>

► **98.** [*M21*] Many algorithms are governed by a loop of the form
$$X \leftarrow n;\ \text{while } X > 0,\ \text{set } X \leftarrow X - F(X)$$
where $F(X)$ is a random integer in the range $[1\,..\,X]$. We assume that each integer $F(X)$ is completely independent of any previously generated values, subject only to the requirement that $\operatorname{E}F(j) \ge g_j$, where $0 < g_1 \le g_2 \le \cdots \le g_n$.

Prove that the loop sets $X \leftarrow X - F(X)$ at most $1/g_1 + 1/g_2 + \cdots + 1/g_n$ times, on the average. ("If one step reduces by $g_n$, then perhaps $(1/g_n)$th of a step reduces by 1.")

**99.** [*HM30*] Show that the result in the previous exercise holds even when the range of $F(X)$ is $(-\infty\,..\,X]$, given $0 < g_1 \le \cdots \le g_n \le g_{n+1} \le \cdots$. (Thus $X$ might *increase*.)

**100.** [*HM17*] A certain randomized algorithm takes $T$ steps, where $\Pr(T = t) = p_t$ for $1 \le t \le \infty$. Prove that (a) $\lim_{m\to\infty} \operatorname{E}\min(m, T) = \operatorname{E}T$; (b) $\operatorname{E}T < \infty$ implies $p_\infty = 0$.

**101.** [*HM22*] Suppose $X = X_1 + \cdots + X_m$ is the sum of independent geometrically distributed random integers, with $\Pr(X_k = n) = p_k(1 - p_k)^{n-1}$ for $n \ge 1$. Prove that $\Pr(X \ge r\mu) \le re^{1-r}$ for all $r \ge 1$, where $\mu = \operatorname{E}X = \sum_{k=1}^m 1/p_k$.

**102.** [*M20*] Cora collects coupons, using a random process. After already owning $k - 1$ of them, her chance of success when trying for the $k$th is at least one chance in $s_k$, independent of any previous successes or failures. Prove that she will a.s. own $m$ coupons before making $(s_1 + \cdots + s_m)\ln n$ trials. And she will q.s. need at most $s_k \ln n \ln\ln n$ trials to obtain the $k$th coupon, for each $k \le m$, if $m = O(n^{1000})$.

► **103.** [*M30*] This exercise is based on two functions of the ternary digits $\{0, 1, 2\}$:
$$f_0(x) = \max(0, x - 1); \qquad f_1(x) = \min(2, x + 1).$$

- **a)** What is $\Pr(f_{X_1}(f_{X_2}(\ldots(f_{X_n}(i))\ldots)) = j)$, for each $i, j \in \{0, 1, 2\}$, assuming that $X_1, X_2, \ldots, X_n$ are independent, uniformly random bits?
- **b)** Here's an algorithm that computes $f_{X_1}(f_{X_2}(\ldots(f_{X_n}(i))\ldots))$ for $i \in \{0, 1, 2\}$, and stops when all three values have coalesced to a common value:
  > Set $a_0a_1a_2 \leftarrow 012$ and $n \leftarrow 0$. Then while $a_0 \ne a_2$, set $n \leftarrow n + 1$, $t_0t_1t_2 \leftarrow (X_n\text{? } 122\text{: } 001)$, and $a_0a_1a_2 \leftarrow a_{t_0}a_{t_1}a_{t_2}$. Output $a_0$.

  (Notice that $a_0 \le a_1 \le a_2$ always holds.) What is the probability that this algorithm outputs $j$? What are the mean and variance of $N$, the final value of $n$?
- **c)** A similar algorithm computes $f_{X_n}(\ldots(f_{X_2}(f_{X_1}(i)))\ldots)$, if we change '$a_{t_0}a_{t_1}a_{t_2}$' to '$t_{a_0}t_{a_1}t_{a_2}$'. What's the probability of output $j$ in *this* algorithm?
- **d)** Why on earth are the results of (b) and (c) so different?
- **e)** The algorithm in (c) doesn't really use $a_1$. Therefore we might try to speed up process (b) by cleverly evaluating the functions in the opposite direction. Consider the following subroutine, called $\operatorname{sub}(T)$:
  > Set $a_0a_2 \leftarrow 02$ and $n \leftarrow 0$. Then while $n < T$ set $n \leftarrow n + 1$, $X \leftarrow \text{random bit}$, and $a_0a_2 \leftarrow (X_n\text{? } f_1(a_0)f_1(a_2)\text{: } f_0(a_0)f_0(a_2))$. If $a_0 = a_2$ output $a_0$, otherwise output $-1$.

  Then the algorithm of (b) would seem to be equivalent to
  > Set $T \leftarrow 1$, $a \leftarrow -1$; while $a < 0$ set $T \leftarrow 2T$ and $a \leftarrow \operatorname{sub}(T)$; output $a$.

  Prove, however, that this fails. (Randomized algorithms can be quite delicate!)
- **f)** Patch the algorithm of (e) and obtain a correct alternative to (b).

**104.** [*M21*] Solve exercise 103(b) and 103(c) when each $X_k$ is 1 with probability $p$.

<!-- [Vol. 4B | Book Page 22 | PDF Page 42] -->
<a id="page-22"></a>

► **105.** [*M30*] (*Random walk on an $n$-cycle.*) Given integers $a$ and $n$, with $0 \le a \le n$, let $N$ be minimum such that $(a + (-1)^{X_1} + (-1)^{X_2} + \cdots + (-1)^{X_N}) \bmod n = 0$, where $X_1, X_2, \ldots$ is a sequence of independent random bits. Find the generating function $g_a = \sum_{k=0}^\infty \Pr(N = k)z^k$. What are the mean and variance of $N$?

**106.** [*M25*] Consider the algorithm of exercise 103(b) when the digits are $d$-ary instead of ternary; thus $f_0(x) = \max(0, x - 1)$ and $f_1(x) = \min(d - 1, x + 1)$. Find the generating function, mean, and variance of the number $N$ of steps required before $a_0 = a_1 = \cdots = a_{d-1}$ is first reached in this more general situation.

► **107.** [*M22*] (*Coupling.*) If $X$ is a random variable on the probability space $\Omega'$ and $Y$ is another random variable on another probability space $\Omega''$, we can study them together by redefining them on a common probability space $\Omega$. All conclusions about $X$ or $Y$ are valid with respect to $\Omega$, provided that we have $\Pr(X = x) = \Pr'(X = x)$ and $\Pr(Y = y) = \Pr''(Y = y)$ for all $x$ and $y$.

Such "coupling" is obviously possible if we let $\Omega$ be the set $\Omega' \times \Omega''$ of pairs $\{\omega'\omega'' \mid \omega' \in \Omega' \text{ and } \omega'' \in \Omega''\}$, and if we define $\Pr(\omega'\omega'') = \Pr'(\omega')\Pr''(\omega'')$ for each pair of events. But coupling can also be achieved in many other ways.

For example, suppose $\Omega'$ and $\Omega''$ each contain only two events, $\{\mathtt{Q}, \mathtt{K}\}$ and $\{\clubsuit, \spadesuit\}$, with $\Pr'(\mathtt{Q}) = p$, $\Pr'(\mathtt{K}) = 1 - p$, $\Pr''(\clubsuit) = q$, $\Pr''(\spadesuit) = 1 - q$. We could couple them with a four-event space $\Omega = \{\mathtt{Q}\clubsuit, \mathtt{Q}\spadesuit, \mathtt{K}\clubsuit, \mathtt{K}\spadesuit\}$, having $\Pr(\mathtt{Q}\clubsuit) = pq$, $\Pr(\mathtt{Q}\spadesuit) = p(1 - q)$, $\Pr(\mathtt{K}\clubsuit) = (1 - p)q$, $\Pr(\mathtt{K}\spadesuit) = (1 - p)(1 - q)$. But if $p < q$ we could also get by with just three events, letting $\Pr(\mathtt{Q}\clubsuit) = p$, $\Pr(\mathtt{K}\clubsuit) = q - p$, $\Pr(\mathtt{K}\spadesuit) = 1 - q$. A similar scheme works when $p > q$, omitting $\mathtt{K}\clubsuit$. And if $p = q$ we need only two events, $\mathtt{Q}\clubsuit$ and $\mathtt{K}\spadesuit$.

- **a)** Show that if $\Omega'$ and $\Omega''$ each have just three events, with respective probabilities $\{p_1, p_2, p_3\}$ and $\{q_1, q_2, q_3\}$, they can always be coupled in a five-event space $\Omega$.
- **b)** Also, four events suffice if $\{p_1, p_2, p_3\} = \{\frac{1}{12}, \frac{5}{12}, \frac{6}{12}\}$, $\{q_1, q_2, q_3\} = \{\frac{2}{12}, \frac{3}{12}, \frac{7}{12}\}$.
- **c)** But some three-event distributions cannot be coupled with fewer than five.

**108.** [*HM21*] If $X$ and $Y$ are integer-valued random variables such that $\Pr'(X \ge n) \le \Pr''(Y \ge n)$ for all integers $n$, find a way to couple them so that $X \le Y$ always holds.

**109.** [*M27*] Suppose $X$ and $Y$ have values in a finite partially ordered set $P$, and that
$$\Pr'(X \succeq a \text{ for some } a \in A) \le \Pr''(Y \succeq a \text{ for some } a \in A), \qquad \text{for all } A \subseteq P.$$
We will show that there's a coupling in which $X \preceq Y$ always holds.

- **a)** Write out exactly what needs to be proved, in the simple case where $P = \{1, 2, 3\}$ and the partial order has $1 \prec 3$, $2 \prec 3$. (Let $p_k = \Pr'(X = k)$ and $q_k = \Pr''(Y = k)$ for $k \in P$. When $P = \{1, \ldots, n\}$, a coupling is an $n \times n$ matrix $(p_{ij})$ of nonnegative probabilities whose row sums are $\sum_j p_{ij} = p_i$ and column sums are $\sum_i p_{ij} = q_j$.) Compare this to the result proved in the preceding exercise.
- **b)** Prove that $\Pr'(X \preceq b \text{ for some } b \in B) \ge \Pr''(Y \preceq b \text{ for some } b \in B)$, for all $B \subseteq P$.
- **c)** A coupling between $n$ pairs of events can be viewed as a flow in a network that has $2n + 2$ vertices $\{s, x_1, \ldots, x_n, y_1, \ldots, y_n, t\}$, where there are $p_i$ units of flow from $s$ to $x_i$, $p_{ij}$ units of flow from $x_i$ to $y_j$, and $q_j$ units of flow from $y_j$ to $t$. The "max-flow min-cut theorem" [see Section 7.5.3] states that such a flow is possible if and only if there are no subsets $I, J \subseteq \{1, \ldots, n\}$ such that (i) every path from $s$ to $t$ goes through some arc $s \longrightarrow x_i$ for $i \in I$ or some arc $y_j \longrightarrow t$ for $j \in J$, and (ii) $\sum_{i \in I} p_i + \sum_{j \in J} q_j < 1$. Use that theorem to prove the desired result.

**110.** [*M25*] If $X$ and $Y$ take values in $\{1, \ldots, n\}$, let $p_k = \Pr'(X = k)$, $q_k = \Pr''(Y = k)$, and $r_k = \min(p_k, q_k)$ for $1 \le k \le n$. The probability that $X = Y$ in any coupling is obviously at most $r = \sum_{k=1}^n r_k$.

<!-- [Vol. 4B | Book Page 23 | PDF Page 43] -->
<a id="page-23"></a>

- **a)** Show that there always is a coupling with $\Pr(X = Y) = r$.
- **b)** Can the result of the previous exercise be extended, so that we have not only $\Pr(X \preceq Y) = 1$ but also $\Pr(X = Y) = r$?

► **111.** [*M20*] A family of $N$ permutations of the numbers $\{1, \ldots, n\}$ is called *minwise independent* if, whenever $1 \le j \le k \le n$ and $\{a_1, \ldots, a_k\} \subseteq \{1, \ldots, n\}$, exactly $N/k$ of the permutations $\pi$ have $\min(a_1\pi, \ldots, a_k\pi) = a_j\pi$.

For example, the family $F$ of $N = 60$ permutations obtained by cyclic shifts of
$$123456, 126345, 152346, 152634, 164235, 154263, 165324, 164523, 156342, 165432$$
can be shown to be minwise independent permutations of $\{1, 2, 3, 4, 5, 6\}$.

- **a)** Verify the independence condition for $F$ in the case $k = 3$, $a_1 = 1$, $a_2 = 3$, $a_3 = 4$.
- **b)** Suppose we choose a random $\pi$ from a minwise independent family, and assign the "sketch" $S_A = \min_{a \in A} a\pi$ to every $A \subseteq \{1, \ldots, n\}$. Prove that, if $A$ and $B$ are arbitrary subsets, $\Pr(S_A = S_B) = |A \cap B| / |A \cup B|$.
- **c)** Given three subsets $A, B, C$, what is $\Pr(S_A = S_B = S_C)$?

**112.** [*M25*] The size of a family $F$ of minwise independent permutations must be a multiple of $k$ for each $k \le n$, by definition. In this exercise we'll see how to construct such a family with the minimum possible size, namely $N = \operatorname{lcm}(1, 2, \ldots, n)$.

The basic idea is that, if all elements of the permutations in $F$ that exceed $m$ are replaced by $\infty$, the "truncated" family is still minwise independent in the sense that, if $\min_{a \in A} a\pi = \infty$, we can imagine that the minimum occurs at a random element of $A$. (This can happen only if $\pi$ takes *all* elements of $A$ to $\infty$.)

- **a)** Conversely, show that an $m$-truncated family can be lifted to an $(m+1)$-truncated family if, for each subset $B$ of size $n - m$, we insert $m + 1$ equally often into each of $B$'s $n - m$ positions, within the permutations whose $\infty$'s are in $B$.
- **b)** Use this principle to construct minimum-size families $F$.

**113.** [*M25*] Although minwise permutations are defined only in terms of the minimum operation, a minwise independent family actually turns out to be also maxwise independent—and even more is true!

- **a)** Let $E$ be the event that $a_i\pi < k$, $b\pi = k$, and $c_j\pi > k$, for any disjoint sets $\{a_1, \ldots, a_l\}, \{b\}, \{c_1, \ldots, c_r\} \subseteq \{1, \ldots, n\}$. Prove that, if $\pi$ is chosen randomly from a minwise independent set, $\Pr(E)$ is the same as the probability that $E$ occurs when $\pi$ is chosen randomly from the set of all permutations. (For example, $\Pr(5\pi < 7, 2\pi = 7, 1\pi > 7, 8\pi > 7) = 6(n - 7)(n - 8)(n - 4)!/n!$, whenever $n \ge 8$.)
- **b)** Furthermore, if $\{a_1, \ldots, a_k\} \subseteq \{1, \ldots, n\}$, the probability that $a_j\pi$ is the $r$th largest element of $\{a_1\pi, \ldots, a_k\pi\}$ is $1/k$, whenever $1 \le j, r \le k$.

► **114.** [*M28*] (*The "combinatorial nullstellensatz."*) Let $f(x_1, \ldots, x_n)$ be a polynomial in which the coefficient of $x_1^{d_1}\ldots x_n^{d_n}$ is nonzero and each term has $\text{degree} \le d_1 + \cdots + d_n$. Given subsets $S_1, \ldots, S_n$ of the field of coefficients, with $|S_j| > d_j$ for $1 \le j \le n$, choose $X_1, \ldots, X_n$ independently and uniformly, with each $X_j \in S_j$. Prove that
$$\Pr(f(X_1, \ldots, X_n) \ne 0) \ge \frac{|S_1| + \cdots + |S_n| - (d_1 + \cdots + d_n + n) + 1}{|S_1|\ldots|S_n|}.$$
*Hint:* See exercise 4.6.1–16.

**115.** [*M21*] Prove that an $m \times n$ grid cannot be fully covered by $p$ horizontal lines, $q$ vertical lines, $r$ diagonal lines of slope $+1$, and $r$ diagonal lines of slope $-1$, if $m = p + 2\lfloor r/2 \rfloor + 1$ and $n = q + 2\lceil r/2 \rceil + 1$. *Hint:* Apply exercise 114 to a suitable polynomial $f(x, y)$.

<!-- [Vol. 4B | Book Page 24 | PDF Page 44] -->
<a id="page-24"></a>

**116.** [*HM25*] Use exercise 114 to prove that, if $p$ is prime, any multigraph $G$ on $n$ vertices with more than $(p - 1)n$ edges contains a nonempty subgraph in which the degree of every vertex is a multiple of $p$. (In particular, if each vertex of $G$ has fewer than $2p$ neighbors, $G$ contains a $p$-regular subgraph. A loop from $v$ to itself adds two to $v$'s degree.) *Hint:* Let the polynomial contain a variable $x_e$ for each edge $e$ of $G$.

► **117.** [*HM25*] Let $X$ have the binomial distribution $B_n(p)$, so that $\Pr(X = k) = \binom{n}{k}p^k(1 - p)^{n-k}$ for $0 \le k \le n$. Prove that $X \bmod m$ is approximately uniform:
$$\left|\Pr(X \bmod m = r) - \frac{1}{m}\right| < \frac{2}{m} \sum_{j=1}^\infty e^{-8p(1-p)j^2n/m^2}, \quad \text{for } 0 \le r < m.$$

**118.** [*M20*] Use the second moment principle to prove the *Paley–Zygmund inequality*
$$\Pr(X \ge x) \ge \frac{(\operatorname{E}X - x)^2}{\operatorname{E}X^2}, \quad \text{if } 0 \le x \le \operatorname{E}X.$$

**119.** [*HM24*] Let $x$ be a fixed value in $[0\,..\,1]$. Prove that, if we independently and uniformly choose $U \in [0\,..\,x]$, $V \in [x\,..\,1]$, $W \in [0\,..\,1]$, then the median $\langle UVW \rangle$ is uniformly distributed in $[\min(U, V, W)\,..\,\max(U, V, W)]$.

**120.** [*M20*] Consider random binary search trees $T_n$ obtained by successively inserting independent uniform deviates $U_1, U_2, \ldots$ into an initially empty tree. Let $T_{nk}$ be the number of external nodes on level $k$, and define $T_n(z) = \sum_{k=0}^\infty T_{nk} z^k / (n + 1)$. Prove that $Z_n = T_n(z)/g_{n+1}(z)$ is a martingale, where $g_n(z) = (2z + n - 2)(2z + n - 3)\ldots(2z)/n!$ is the generating function for the cost of the $n$th insertion (exercise 6.2.2–6).

► **121.** [*M26*] Let $X$ and $Y$ be random variables with the distributions $\Pr(X = t) = x(t)$ and $\Pr(Y = t) = y(t)$. The ratio $\rho(t) = y(t)/x(t)$, which may be infinity, is called the probability density of $Y$ with respect to $X$. We define the *relative entropy of $X$ with respect to $Y$*, also called the *Kullback–Leibler divergence of $X$ from $Y$*, by the formulas
$$D(y\|x) = \operatorname{E}(\rho(X)\lg \rho(X)) = \operatorname{E}\lg \rho(Y) = \sum_t y(t)\lg \frac{y(t)}{x(t)},$$
with $0\lg 0$ and $0\lg(0/0)$ understood to mean $0$. It can be viewed intuitively as the number of bits of information that are lost when $X$ is used to approximate $Y$.

- **a)** Suppose $X$ is a random six-sided die with the uniform distribution, but $Y$ is a "loaded" die in which $\Pr(Y = \boxed{\cdot}) = \frac{1}{5}$ and $\Pr(Y = \boxed{:::}) = \frac{2}{15}$, instead of $\frac{1}{6}$. Compute $D(y\|x)$ and $D(x\|y)$.
- **b)** Prove that $D(y\|x) \ge 0$. When is it zero?
- **c)** If $p = \Pr(X \in T)$ and $q = \Pr(Y \in T)$, show that $\operatorname{E}(\lg \rho(Y) \mid Y \in T) \ge \lg(q/p)$.
- **d)** Suppose $x(t) = 1/m$ for all $t$ in an $m$-element set $S$, and $y(t) \ne 0$ only when $t \in S$. Express $D(y\|x)$ in terms of the *entropy* $H_Y = \operatorname{E}\lg(1/Y)$ (see Eq. 6.2.2–(18)).
- **e)** Let $Z(u, v) = \Pr(X = u \text{ and } Y = v)$ when $X$ and $Y$ have any joint distribution, and let $W(u, v)$ be that same probability under the assumption that $X$ and $Y$ are independent. The *joint entropy* $H_{X,Y}$ is defined to be $H_Z$, and the *mutual information* $I_{X,Y}$ is defined to be $D(z\|w)$. Prove that $H_W = H_X + H_Y$ and $I_{X,Y} = H_W - H_Z$. (Consequently $H_{X,Y} \le H_X + H_Y$, and $I_{X,Y}$ measures the difference.)
- **f)** Let $H_{X \mid Y} = H_X - I_{X,Y} = H_{X,Y} - H_Y = \sum_t y(t) H_{X \mid t}$ be the average uncertainty of $X$, in bits, after $Y$ has been revealed. Prove that $H_{X \mid (Y,Z)} \le H_{X \mid Y}$.

**122.** [*HM24*] Continuing exercise 121, compute $D(y\|x)$ and $D(x\|y)$ when

- **a)** $x(t) = 1/2^{t+1}$ and $y(t) = 3^t/4^{t+1}$ for $t = 0, 1, 2, \ldots\,$;
- **b)** $x(t) = e^{-np}(np)^t/t!$ and $y(t) = \binom{n}{t}p^t(1 - p)^{n-t}$, for $t \ge 0$ and $0 < p < 1$. (Give asymptotic answers with absolute error $O(1/n)$, for fixed $p$ as $n \to \infty$.)

<!-- [Vol. 4B | Book Page 25 | PDF Page 45] -->
<a id="page-25"></a>

► **123.** [*M20*] Let $X$ and $Y$ be as in exercise 121. The random variable $Z = A\text{? } Y\text{: } X$ either has the distribution $x(t)$ or $y(t)$, but we don't know whether $A$ is true or false. If we believe that the hypothesis $Z = Y$ holds with the *a priori* probability $\Pr(A) = p_k$, we assume that $z_k(t) = \Pr_k(Z = t) = p_k x(t) + (1 - p_k)y(t)$. But after seeing a new value of $Z$, say $Z = Z_k$, we will believe the hypothesis with the *a posteriori* probability $p_{k+1} = \Pr(A \mid Z_k)$. Show that $D(y\|x)$ is the expected "information gained," $\lg(p_{k+1}/(1 - p_{k+1})) - \lg(p_k/(1 - p_k))$, averaged with respect to the distribution of $Y$.

**124.** [*HM22*] (*Importance sampling.*) In the setting of exercise 121, we have $\operatorname{E}f(Y) = \operatorname{E}(\rho(X)f(X))$ for any function $f$; thus $\rho(t)$ measures the "importance" of the $X$-value $t$ with respect to the $Y$-value $t$. Many situations arise when it's easy to generate random variables with an approximate distribution $x(t)$, but difficult to generate them with the exact distribution $y(t)$. In such cases we can estimate the average value $E(f) = \operatorname{E}f(Y)$ by calculating $E_n(f) = (\rho(X_1)f(X_1) + \cdots + \rho(X_n)f(X_n))/n$, where the $X_j$ are independent random variables, each distributed as $x(t)$.

Let $n = c^4 2^{D(y\|x)}$. Prove that if $c > 1$, this estimate $E_n$ is relatively accurate:
$$|E(f) - E_n(f)| \le \|f\|\bigl(1/c + 2\sqrt{\Delta_c}\bigr), \qquad \text{where } \Delta_c = \Pr(\rho(Y) > c^2 2^{D(y\|x)}).$$
(Here $\|f\|$ denotes $(\operatorname{E}f(Y)^2)^{1/2}$.) On the other hand if $c < 1$ the estimate is poor:
$$\Pr(E_n(1) \ge a) \le c^2 + (1 - \Delta_c)/a, \qquad \text{for } 0 < a < 1,$$
Here '$1$' denotes the constant function $f(y) = 1$ (hence $E(1) = 1$).

► **125.** [*M28*] Let $\langle a_n \rangle = a_0, a_1, a_2, \ldots$ be a sequence of nonnegative numbers with no "internal zeros" (no indices $i < j < k$ such that $a_i > 0$, $a_j = 0$, $a_k > 0$). We call it *log-convex* if $a_n^2 \le a_{n-1}a_{n+1}$ for all $n \ge 1$, and *log-concave* if $a_n^2 \ge a_{n-1}a_{n+1}$ for all $n \ge 1$.

- **a)** What sequences are both log-convex and log-concave?
- **b)** If $\langle a_n \rangle$ is log-convex or log-concave, so is its "left shift" $\langle a_{n+1} \rangle = a_1, a_2, a_3, \ldots\,$. What can be said about the "right shift" $\langle a_{n-1} \rangle = c, a_0, a_1, \ldots$, given $c$?
- **c)** Show that a log-concave sequence has $a_m a_n \ge a_{m-1}a_{n+1}$ whenever $1 \le m \le n$.
- **d)** If $\langle a_n \rangle$ and $\langle b_n \rangle$ are log-convex, show that $\langle a_n + b_n \rangle$ is also log-convex.
- **e)** If $\langle a_n \rangle$ and $\langle b_n \rangle$ are log-convex, show that $\bigl\langle \sum_k \binom{n}{k} a_k b_{n-k} \bigr\rangle$ is also log-convex.
- **f)** If $\langle a_n \rangle$ and $\langle b_n \rangle$ are log-concave, is $\bigl\langle \sum_k a_k b_{n-k} \bigr\rangle$ also log-concave?
- **g)** If $\langle a_n \rangle$ and $\langle b_n \rangle$ are log-concave, is $\bigl\langle \sum_k \binom{n}{k} a_k b_{n-k} \bigr\rangle$ also log-concave?

**126.** [*HM22*] Suppose $X_1, \ldots, X_n$ are independent binary random variables with $\operatorname{E}X_k = m/n$ for all $k$, where $0 \le m \le n$. Prove that $\Pr(X_1 + \cdots + X_n = m) = \Omega(n^{-1/2})$.

**127.** [*HM30*] Say that a binary vector $x = x_1\ldots x_n$ is *sparse* if $\nu x \le \theta n$, where $\theta$ is a given threshold parameter, $0 < \theta < \frac{1}{2}$. Let $S(n, \theta)$ be the number of sparse vectors.

- **a)** Show that $S(n, \theta) \le 2^{H(\theta)n}$, where $H$ denotes entropy.
- **b)** On the other hand, $S(n, \theta)$ is also $\Omega(2^{H(\theta)n}/\sqrt{n})$.
- **c)** Let $X'$ and $X''$ be independent and uniformly distributed sparse vectors, and let $x$ be any binary vector, all of length $n$. Prove that $x \oplus X' \oplus X''$ is q.s. not sparse. [*Hint:* Both $X'$ and $X''$ q.s. have nearly $\theta n$ $1$s. Furthermore exercise 126 can be used to pretend that the individual bits of $x \oplus X' \oplus X''$ are independent.]

► **128.** [*HM26*] Consider $n$ independent processors that are competing for access to a shared database. They're totally unable to communicate with each other, so they agree to adopt the following protocol: During each unit of time, called a "round," each processor independently generates a random uniform deviate $U$ and "pings" the

<!-- [Vol. 4B | Book Page 26 | PDF Page 46] -->
<a id="page-26"></a>

database (attempts an access) if $U < 1/n$. If exactly one processor pings, its attempt succeeds; otherwise *nobody* gets access during that round.

- **a)** What is the probability that some processor pings successfully, in a given round?
- **b)** How many rounds does a particular processor have to wait, on average, before being successful? (Give an asymptotic answer, correct to $O(1/n)$.)
- **c)** Let $\epsilon$ be any positive constant. Prove that the processors a.s. will all have at least one success during the first $(1 + \epsilon)en\ln n$ rounds. *Hint:* See exercise 3.3.2–10.
- **d)** But prove also that they a.s. will *not* all succeed during $(1 - \epsilon)en\ln n$ rounds.

**129.** [*HM28*] (*General rational summation.*) Let $r(x) = p(x)/q(x)$, where $p$ and $q$ are polynomials, $\deg(q) \ge \deg(p) + 2$, and $q$ has no integer roots. Prove that
$$\sum_{k=-\infty}^\infty \frac{p(k)}{q(k)} = -\pi \sum_{j=1}^t \bigl(\text{Residue of } r(z)\cot \pi z \text{ at } z_j\bigr),$$
where $z_1, \ldots, z_t$ are the roots of $q$. *Hint:* Show that $\frac{1}{2\pi i}\oint r(z)\cot \pi z\,dz = O(1/M)$, when the integral is taken along the square path for which $\max(|\Re z|, |\Im z|) = M + \frac{1}{2}$.

Use this method to evaluate the following sums in "closed form":
$$\sum_{k=-\infty}^\infty \frac{1}{(2k - 1)^2}; \quad \sum_{k=-\infty}^\infty \frac{1}{k^2 + 1}; \quad \sum_{k=-\infty}^\infty \frac{1}{k^2 + k + 1}; \quad \sum_{k=-\infty}^\infty \frac{1}{(k^2 + k + 1)(2k - 1)}.$$

**130.** [*HM30*] Many of the probability distributions that arise in modern computer applications have "heavy tails," in contrast to bell-shaped curves that are concentrated near the mean. The simplest and most useful example—although it also is somewhat paradoxical—is the *Cauchy distribution*, defined by
$$\Pr(X \le x) = \frac{1}{\pi}\int_{-\infty}^x \frac{dt}{1 + t^2}.$$

- **a)** If $X$ is a Cauchy deviate, what are $\operatorname{E}X$ and $\operatorname{E}X^2$?
- **b)** What are $\Pr(|X| \le 1)$, $\Pr(|X| \le \sqrt{3}\,)$, and $\Pr(|X| \le 2 + \sqrt{3}\,)$?
- **c)** If $U$ is a uniform deviate, show that $\tan(\pi(U - 1/2))$ is a Cauchy deviate.
- **d)** Suggest other ways to generate Cauchy deviates.
- **e)** Let $Z = pX + qY$ where $X$ and $Y$ are independent Cauchy deviates and $p + q = 1$, $p, q > 0$. Prove that $Z$ has the Cauchy distribution.
- **f)** Let $X = (X_1, \ldots, X_n)$ be a vector of $n$ independent Cauchy deviates, and let $c = (c_1, \ldots, c_n)$ be any vector of real numbers. What is the distribution of the dot product $c \cdot X = (c_1X_1 + \cdots + c_nX_n)$?
- **g)** What is the "characteristic function" $\operatorname{E}e^{itX}$, when $X$ is a Cauchy deviate?

**131.** [*HM30*] An integer-valued analog of Cauchy deviates, which we shall call the "iCauchy distribution" for convenience, has $\Pr(X = n) = c/(1 + n^2)$ for $-\infty < n < \infty$.

- **a)** What constant $c$ makes this a valid probability distribution?
- **b)** Compare the distribution of $X + Y$ to the distribution of $2Z$, when $X$, $Y$, and $Z$ are independent iCauchy deviates.

► **132.** [*HM26*] Choose $n$ balls from an urn that contains $N$ balls, $K$ of which are green.

- **a)** What's the probability $p_k$ that exactly $k$ green balls are chosen?
- **b)** What are the mean, modes, and variance? (A *mode* in a probability distribution is a value of $k$ that's a local maximum: $p_{k-1} \le p_k \ge p_{k+1}$ and $p_k > 0$.)

<!-- [Vol. 4B | Book Page 27 | PDF Page 47] -->
<a id="page-27"></a>

- **c)** Let $X_j = [\text{the } j\text{th ball is green}]$, so that $p_k = \Pr(X_1 + \cdots + X_n = k)$. Use a Doob martingale to establish an exponentially small upper bound on the tail probability $\Pr(X_1 + \cdots + X_n \ge nK/N + x)$.

**133.** [*M25*] Call $t$ rows of a binary matrix *shattered* if all $2^t$ possible columns occur.

- **a)** Prove that any binary matrix with $m$ rows and more than $f(m, t) = \binom{m}{0} + \binom{m}{1} + \cdots + \binom{m}{t-1}$ distinct columns contains $t$ shattered rows.
- **b)** Construct a matrix with $m$ rows and $f(m, t)$ distinct columns, no $t$ shattered.

**134.** [*HM28*] (V. N. Vapnik and A. Ya. Chervonenkis, 1971.) Many different events $\mathcal{A} = \{A_1, \ldots, A_n\}$, which depend on each other in complicated ways, might be of interest simultaneously, and we often want to learn their probabilities $p_j = \Pr(A_j)$ by observing a sufficiently large sample. If $\mathcal{X} = \{X_1, \ldots, X_m\}$ is a subset of the probability space $\Omega$, the probability of sampling $\mathcal{X}$ (with replacement) is $\Pr(X_1)\ldots\Pr(X_m)$.

Consider the random $m \times n$ binary matrix whose entries are $X_{ij} = [X_i \in A_j] = [\text{the atomic event } X_i \text{ is an instance of } A_j]$. The empirical probability $\widehat{P}_j(\mathcal{X})$ based on sample $\mathcal{X}$ is then $M_j(\mathcal{X})/m$, where $M_j(\mathcal{X}) = X_{1j} + \cdots + X_{mj}$, for $1 \le j \le n$.

Let $E_j(\mathcal{X}) = |\widehat{P}_j(\mathcal{X}) - p_j|$ be the difference between the empirical and actual probabilities. We hope that the *uniform sampling error* $E(\mathcal{X}) = \max_{1\le j\le n} E_j(\mathcal{X})$ is small.

- **a)** For all $\epsilon > 0$ and $1 \le j \le n$, prove that $\Pr(E_j(\mathcal{X}) > \epsilon) \le 1/(4\epsilon^2 m)$.
- **b)** Given independent $m$-samples $\mathcal{X}$ and $\mathcal{X}'$, let $\widehat{E}_j(\mathcal{X}, \mathcal{X}') = |\widehat{P}_j(\mathcal{X}) - \widehat{P}_j(\mathcal{X}')|$. Show that $\Pr(\widehat{E}_j(\mathcal{X}, \mathcal{X}') > \epsilon) < 2e^{-2\epsilon^2 m}$. *Hint:* See exercise 132.
- **c)** Let $\Delta_m(\mathcal{A})$ be the maximum number of distinct columns that can appear in any of the $m \times n$ binary matrices obtainable from samples $\mathcal{X}$ of size $m$. If $m \ge 2/\epsilon^2$, use (a) and (b) to prove that $\Pr(E(\mathcal{X}) > \epsilon) \le 4\Delta_{2m}(\mathcal{A})e^{-\epsilon^2 m/8}$.

[*Note:* The maximum $d$ such that $d$ atomic events of $\Omega$ can be shattered by the events of $\mathcal{A}$ is called the Vapnik–Chervonenkis dimension of $\mathcal{A}$. Exercise 133 shows that $\Delta_m(\mathcal{A})$ has polynomial growth of degree $d$.]

**135.** [*HM30*] (*Baxter permutations.*) Let $P = p_1\ldots p_n$ be a permutation of $\{1, \ldots, n\}$, and let $P^- = q_1\ldots q_n$ be its inverse. These permutations are called Baxter permutations if and only if there are no indices $k$ and $l$ with $0 < k, l < n$ such that either ($p_k < l$ and $p_{k+1} > l$ and $q_l > k$ and $q_{l+1} < k$) or ($q_k < l$ and $q_{k+1} > l$ and $p_l > k$ and $p_{l+1} < k$).

What's a good way to count the number $b_n$ of $n$-element Baxter permutations?

**136.** [*HM20*] Let $f(x) = [x > 0]x\ln x$ be the fundamental convex function that underlies formulas for entropy. Prove or disprove: If $0 \le x \le y \le 1$ then $|f(y) - f(x)| \le |f(y - x)|$.

**137.** [*HM31*] The *median* of a real-valued random variable $X$ is a value $m$ for which $\Pr(X \le m) \ge \frac{1}{2}$ and $\Pr(X \ge m) \ge \frac{1}{2}$. For example, if $X$ is a binary random variable with $\operatorname{E}X = p$, then $1$ is a median $\iff p \ge \frac{1}{2}$; $0$ is a median $\iff p \le \frac{1}{2}$; and a value $m$ between $0$ and $1$ is a median $\iff p = \frac{1}{2}$. Let $\operatorname{med}X$ be the set of all $X$'s medians.

- **a)** Show that $\operatorname{med}X$ is always a closed interval $[\underline{m}\,..\,\overline{m}]$, for some real $\underline{m} \le \overline{m}$.
- **b)** If $\underline{m} < \overline{m}$, then $\Pr(X \le \underline{m}) = \Pr(X \ge \overline{m}) = \frac{1}{2}$. (Discretely, $X$ is never actually *equal* to any value of $\operatorname{med}X$ except for the two extreme elements $\underline{m}$ and $\overline{m}$.)
- **c)** True or false: If $\Pr(X \in [x\,..\,y]) \ge \frac{1}{2}$ then $[x\,..\,y] \supseteq \operatorname{med}X$.
- **d)** Assuming that $\operatorname{E}|X - c|$ exists for all $c$, show that $\operatorname{E}|X - m| = \min_c \operatorname{E}|X - c|$ if and only if $m \in \operatorname{med}X$.
- **e)** True or false: If $\mu = \operatorname{E}X$ and $\sigma^2 = \operatorname{var}X$ and $m \in \operatorname{med}X$ then $|\mu - m| \le \sigma$.
- **f)** Prove an analog of Jensen's inequality: If $f$ is convex for all real values of $x$, then $f(\operatorname{med}X) \le \operatorname{med}f(X)$, assuming that we interpret this formula properly in cases when $\operatorname{med}X$ and/or $\operatorname{med}f(X)$ aren't unique.

<!-- [Vol. 4B | Book Page 28 | PDF Page 48] -->
<a id="page-28"></a>

► **138.** [*M21*] (*Law of total variance.*) The "truly marvelous identity" (12), which is often called the law of total expectation, has an even more marvelous counterpart:
$$\operatorname{var}(X) = \operatorname{var}(\operatorname{E}(X \mid Y)) + \operatorname{E}(\operatorname{var}(X \mid Y)).$$
"The overall variance of a random variable $X$ is the variance of its average plus the average of its variance, with respect to any other random variable $Y$." Prove it.

► **139.** [*HM33*] (Frank Spitzer, 1956.) A random walk is defined by $S_0 = 0$ and $S_n = S_{n-1} + X_n$ for $n > 0$, where the integer-valued random variables $X_1, X_2, \ldots$ are independent and have the same distribution. Let $S_n^+ = \max(S_n, 0)$, $S_n^- = \max(-S_n, 0)$, $R_n = \max(S_0, S_1, \ldots, S_n)$, $R_n^+ = R_n - S_n$, and define the generating functions
$$r_n(w, z) = \sum_{j,k} \Pr(R_n = j, R_n^+ = k)w^j z^k, \ \ s_n^+(z) = \sum_k \Pr(S_n^+ = k)z^k, \ \ s_n^-(z) = \sum_k \Pr(S_n^- = k)z^k.$$
Prove that these three basic quantities are related by the remarkable formula
$$\sum_{n=0}^\infty r_n(w, z)t^n = \exp\biggl(\sum_{n=1}^\infty \bigl(s_n^+(w) + s_n^-(z) - 1\bigr)\frac{t^n}{n}\biggr).$$

► **140.** [*HM34*] (*Smoothed analysis.*) Algorithms are traditionally analyzed by either studying their worst case or an "average" case. A nice compromise between these extremes was introduced by D. A. Spielman and S.-H. Teng in *JACM* **51** (2004), 385–463: An adversary sets up the data for some particular case, and this data is *perturbed* by some random process. Then we analyze the expected running time when the algorithm is applied to the perturbed data, maximizing over all cases.

The purpose of this exercise is to carry out a smoothed analysis of Algorithm 1.2.10M, the very first algorithm that was analyzed in TAOCP: Given a sequence $X = x_1\ldots x_n$ of distinct numbers, let $\lambda(X)$ be the number of left-to-right maxima, namely the number of indices $k$ with $x_k > x_j$ for $1 \le j < k$. When $X$ is a random permutation, we showed in Section 1.2.10 that $\operatorname{E}\lambda(X) = H_n \approx \ln n$ and $\operatorname{var}\lambda(X) = H_n - H_n^{(2)}$. On the other hand, $\lambda(X)$ can be as large as $n$.

Several natural models will give a smooth transition between $\ln n$ and $n$, when we suppose that an arbitrary sequence $\overline{X} = \bar{x}_1\ldots\bar{x}_n$ is perturbed to get $X = x_1\ldots x_n$.

- **a)** Given a permutation $\overline{X}$ of $\{1, \ldots, n\}$, mark each $\bar{x}_k$ with probability $p$ (independently); then permute the marked elements uniformly to get $X$. What is $\operatorname{E}\lambda(X)$ when $\overline{X} = 1\,2\ldots n$ (the only case for which $\lambda(\overline{X}) = n$), and $0 < p < 1$ is fixed?
- **b)** Continuing (a), explore $\operatorname{E}\lambda(X)$ when $\overline{X} = (n - m + 1)\ldots n\,1\ldots(n - m)$, $p = \frac{1}{2}$.
- **c)** Continuing (a) and (b), show that $\operatorname{E}\lambda(X) = O\bigl(\sqrt{(n\log n)/p}\,\bigr)$ for all $\overline{X}$.
- **d)** A single swap in model (a) can reduce $\lambda(X)$ from $n$ to $1$! So the following model is better: Let $0 \le \bar{x}_k \le 1$ for $1 \le k \le n$, and set $x_k \leftarrow \bar{x}_k + \delta_k$, where $\delta_k$ is uniformly random in $[-\epsilon\,..\,\epsilon]$. Show that $\operatorname{E}\lambda(X)$ is greatest when $\bar{x}_1 \le \cdots \le \bar{x}_n$.
- **e)** Continuing (d), show that in this model we have $\operatorname{E}\lambda(X) = O\bigl(\sqrt{n/\epsilon} + \log n\bigr)$.

**141.** [*M20*] (*Arithmetic and geometric mean inequality.*) When $x_k, p_k > 0$, prove that
$$\frac{p_1x_1 + p_2x_2 + \cdots + p_nx_n}{p_1 + p_2 + \cdots + p_n} \ge (x_1^{p_1}x_2^{p_2}\ldots x_n^{p_n})^{1/(p_1 + p_2 + \cdots + p_n)}.$$
(For integer $p_k$, these are the means of the multiset $\{p_1 \cdot x_1, p_2 \cdot x_2, \ldots, p_n \cdot x_n\}$.)

<!-- [Vol. 4B | Book Page 29 | PDF Page 49] -->
<a id="page-29"></a>

► **142.** [*M30*] (L. J. Rogers, 1887.) Let $M_r = \operatorname{E}|X|^r$ be the $r$th absolute "moment" of the random variable $X$. (In particular, $M_r = \infty$ if $r < 0$ and $\Pr(X = 0) > 0$.)

- **a)** Suppose $q \le r \le s \le t$ and $q + t = r + s$. Set the values of $(a_j, b_j, x_j, y_j)$ in Binet's identity, exercise 1.2.3–30, to $(p_j, p_j x_j^{s-q}, x_j^q, x_j^r)$, where $p_1, p_2, \ldots$ are probabilities that sum to $1$. What inequality involving $M_q, M_r, M_s, M_t$ do you get?
- **b)** Deduce from exercise 141 that $M_q^{s-r} M_r^{q-s} M_s^{r-q} \ge 1$ when $q < r < s$ and $M_r < \infty$. *Hint:* What happens when $p_j$ and $x_j$ are replaced respectively by $p_j x_j^r$ and $x_j^{s-r}$?
- **c)** Let $p > 1$. Use the fact that $M_{1/p} \le M_1^{1/p}$ to prove *Hölder's inequality*:
  $$\sum_{k=1}^n a_k b_k \le \biggl(\sum_{k=1}^n a_k^p\biggr)^{\!1/p}\biggl(\sum_{k=1}^n b_k^q\biggr)^{\!1/q}, \quad \text{if } \frac{1}{p} + \frac{1}{q} = 1 \text{ and } a_k, b_k \ge 0.$$
- **d)** Consequently $|\operatorname{E}XY| \le (\operatorname{E}|X|^p)^{1/p}(\operatorname{E}|Y|^q)^{1/q}$.

**143.** [*M22*] For $p > 1$, use Hölder's inequality to prove *Minkowski's inequality*:
$$(\operatorname{E}|X + Y|^p)^{1/p} \le (\operatorname{E}|X|^p)^{1/p} + (\operatorname{E}|Y|^p)^{1/p}.$$

**144.** [*HM26*] If $\operatorname{E}X$ exists and is finite, clearly $\operatorname{E}(X - \operatorname{E}X) = 0$.

- **a)** If $p \ge 1$ and $\operatorname{E}Y = 0$, then $\operatorname{E}|X|^p \le \operatorname{E}|X + Y|^p$ when $X$ and $Y$ are independent.
- **b)** The *symmetrization* of a random variable $X$ is $X^{\text{sym}} = X^+ - X^-$, where $X^+$ and $X^-$ are independent random variables, each with the same distribution as $X$. Prove that $p \ge 1$ and $\operatorname{E}X = 0$ implies $\operatorname{E}|X|^p \le \operatorname{E}|X^{\text{sym}}|^p$.
- **c)** Suppose $X_1, \ldots, X_n$ are independent random variables that are symmetric about $0$, in the sense that $\Pr(X_j = x) = \Pr(X_j = -x)$ for $1 \le j \le n$ and all $x$. Prove that $\operatorname{E}|X_1|^p + \cdots + \operatorname{E}|X_n|^p \le \operatorname{E}|X_1 + \cdots + X_n|^p$, when $p \ge 2$. *Hint:* $|x|^p + |y|^p \le \frac{1}{2}(|x + y|^p + |x - y|^p)$.
- **d)** Now suppose only that $X_1, \ldots, X_n$ are independent with $\operatorname{E}X_1 = \cdots = \operatorname{E}X_n = 0$. Prove that $\operatorname{E}|X_1|^p + \cdots + \operatorname{E}|X_n|^p \le 2^p\operatorname{E}|X_1 + \cdots + X_n|^p$ for $p \ge 2$.

► **145.** [*M20*] (*Khinchin's inequality.*) Let $a_1, \ldots, a_n$ be real numbers and let $X_1, \ldots, X_n$ be random signs: Independently, each $X_k$ is equally likely to be $+1$ or $-1$. Prove that
$$(a_1^2 + \cdots + a_n^2)^m \le \operatorname{E}\bigl((a_1X_1 + \cdots + a_nX_n)^{2m}\bigr) \le (2m - 1)!!\,(a_1^2 + \cdots + a_n^2)^m$$
for all integers $m \ge 0$, where $(2m - 1)!! = \prod_{k=1}^m (2k - 1)$ is a "semifactorial."

**146.** [*M25*] (*Marcinkiewicz and Zygmund's inequality.*) Let $X_1, \ldots, X_n$ be independent random variables, each with mean $0$ but possibly with different distributions. Then
$$\frac{1}{2^{2m}}\operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k^2\biggr)^{\!m}\biggr) \le \operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k\biggr)^{\!2m}\biggr) \le 2^{2m}(2m - 1)!!\operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k^2\biggr)^{\!m}\biggr).$$

**147.** [*M34*] (*Rosenthal's inequality.*) Under the assumptions of exercise 146,
$$\frac{1}{2^{2m}}B \le \operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k\biggr)^{\!2m}\biggr) \le 2^{m^2+2m}(2m - 1)!!\,B, \quad B = \max\biggl(\sum_{k=1}^n \operatorname{E}X_k^{2m},\, \biggl(\sum_{k=1}^n \operatorname{E}X_k^2\biggr)^{\!m}\biggr).$$

> *Every man must judge for himself between conflicting vague probabilities.*
> — CHARLES DARWIN, letter to N. A. von Mengden (5 June 1879)
