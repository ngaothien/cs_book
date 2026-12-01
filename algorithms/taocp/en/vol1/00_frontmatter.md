<!-- [Vol. 1 | Book Page i | PDF Page 1] -->

# THE ART OF COMPUTER PROGRAMMING

**THE CLASSIC WORK**  
**NEWLY UPDATED AND REVISED**

## VOLUME 1: Fundamental Algorithms
### Third Edition

**DONALD E. KNUTH**

---

<!-- [Vol. 1 | Book Page ii | PDF Page 2] -->

**DONALD E. KNUTH** *Stanford University*

**ADDISON–WESLEY**  
**An Imprint of Addison Wesley Longman, Inc.**

---

<!-- [Vol. 1 | Book Page iii | PDF Page 3] -->

Volume 1 / **Fundamental Algorithms**

# THE ART OF COMPUTER PROGRAMMING
## THIRD EDITION

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 1 | Book Page iv | PDF Page 4] -->

$\TeX$ is a trademark of the American Mathematical Society  
`METAFONT` is a trademark of Addison–Wesley

**Library of Congress Cataloging-in-Publication Data**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming : fundamental algorithms / Donald
Ervin Knuth. -- 3rd ed.
  xx,650 p.  24 cm.
  Includes bibliographical references and index.
  ISBN 0-201-89683-4
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--dc21                                                97-2147
                                                               CIP
```

Internet page `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` contains current information about this book and related books.

Copyright © 1997 by Addison Wesley Longman

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form, or by any means, electronic, mechanical, photocopying, recording, or otherwise, without the prior consent of the publisher. Printed in the United States of America. Published simultaneously in Canada.

ISBN 0-201-89683-4  
Text printed on acid-free paper  
1 2 3 4 5 6 7 8 9 MA 00999897  
First printing, May 1997

---

<!-- [Vol. 1 | Book Page v | PDF Page 5] -->

## PREFACE

> *Here is your book, the one your thousands of letters have asked us to publish. It has taken us years to do, checking and rechecking countless recipes to bring you only the best, only the interesting, only the perfect. Now we can say, without a shadow of a doubt, that every single one of them, if you follow the directions to the letter, will work for you exactly as well as it did for us, even if you have never cooked before.*
> — *McCall's Cookbook* (1963)

THE PROCESS of preparing programs for a digital computer is especially attractive, not only because it can be economically and scientifically rewarding, but also because it can be an aesthetic experience much like composing poetry or music. This book is the first volume of a multi-volume set of books that has been designed to train the reader in various skills that go into a programmer's craft.

The following chapters are *not* meant to serve as an introduction to computer programming; the reader is supposed to have had some previous experience. The prerequisites are actually very simple, but a beginner requires time and practice in order to understand the concept of a digital computer. The reader should possess:

a) Some idea of how a stored-program digital computer works; not necessarily the electronics, rather the manner in which instructions can be kept in the machine's memory and successively executed.
b) An ability to put the solutions to problems into such explicit terms that a computer can "understand" them. (These machines have no common sense; they do exactly as they are told, no more and no less. This fact is the hardest concept to grasp when one first tries to use a computer.)
c) Some knowledge of the most elementary computer techniques, such as looping (performing a set of instructions repeatedly), the use of subroutines, and the use of indexed variables.
d) A little knowledge of common computer jargon — "memory," "registers," "bits," "floating point," "overflow," "software." Most words not defined in the text are given brief definitions in the index at the close of each volume.

These four prerequisites can perhaps be summed up into the single requirement that the reader should have already written and tested at least, say, four programs for at least one computer.

I have tried to write this set of books in such a way that it will fill several needs. In the first place, these books are reference works that summarize the

<!-- [Vol. 1 | Book Page vi | PDF Page 6] -->

knowledge that has been acquired in several important fields. In the second place, they can be used as textbooks for self-study or for college courses in the computer and information sciences. To meet both of these objectives, I have incorporated a large number of exercises into the text and have furnished answers for most of them. I have also made an effort to fill the pages with facts rather than with vague, general commentary.

This set of books is intended for people who will be more than just casually interested in computers, yet it is by no means only for the computer specialist. Indeed, one of my main goals has been to make these programming techniques more accessible to the many people working in other fields who can make fruitful use of computers, yet who cannot afford the time to locate all of the necessary information that is buried in technical journals.

We might call the subject of these books "nonnumerical analysis." Computers have traditionally been associated with the solution of numerical problems such as the calculation of the roots of an equation, numerical interpolation and integration, etc., but such topics are not treated here except in passing. Numerical computer programming is an extremely interesting and rapidly expanding field, and many books have been written about it. Since the early 1960s, however, computers have been used even more often for problems in which numbers occur only by coincidence; the computer's decision-making capabilities are being used, rather than its ability to do arithmetic. We have some use for addition and subtraction in nonnumerical problems, but we rarely feel any need for multiplication and division. Of course, even a person who is primarily concerned with numerical computer programming will benefit from a study of the nonnumerical techniques, for they are present in the background of numerical programs as well.

The results of research in nonnumerical analysis are scattered throughout numerous technical journals. My approach has been to try to distill this vast literature by studying the techniques that are most basic, in the sense that they can be applied to many types of programming situations. I have attempted to coordinate the ideas into more or less of a "theory," as well as to show how the theory applies to a wide variety of practical problems.

Of course, "nonnumerical analysis" is a terribly negative name for this field of study; it is much better to have a positive, descriptive term that characterizes the subject. "Information processing" is too broad a designation for the material I am considering, and "programming techniques" is too narrow. Therefore I wish to propose *analysis of algorithms* as an appropriate name for the subject matter covered in these books. This name is meant to imply "the theory of the properties of particular computer algorithms."

The complete set of books, entitled *The Art of Computer Programming*, has the following general outline:

*Volume 1. Fundamental Algorithms*  
$\quad$ Chapter 1. Basic Concepts  
$\quad$ Chapter 2. Information Structures

<!-- [Vol. 1 | Book Page vii | PDF Page 7] -->

*Volume 2. Seminumerical Algorithms*  
$\quad$ Chapter 3. Random Numbers  
$\quad$ Chapter 4. Arithmetic

*Volume 3. Sorting and Searching*  
$\quad$ Chapter 5. Sorting  
$\quad$ Chapter 6. Searching

*Volume 4. Combinatorial Algorithms*  
$\quad$ Chapter 7. Combinatorial Searching  
$\quad$ Chapter 8. Recursion

*Volume 5. Syntactical Algorithms*  
$\quad$ Chapter 9. Lexical Scanning  
$\quad$ Chapter 10. Parsing

Volume 4 deals with such a large topic, it actually represents three separate books (Volumes 4A, 4B, and 4C). Two additional volumes on more specialized topics are also planned: Volume 6, *The Theory of Languages*; Volume 7, *Compilers*.

I started out in 1962 to write a single book with this sequence of chapters, but I soon found that it was more important to treat the subjects in depth rather than to skim over them lightly. The resulting length of the text has meant that each chapter by itself contains more than enough material for a one-semester college course; so it has become sensible to publish the series in separate volumes. I know that it is strange to have only one or two chapters in an entire book, but I have decided to retain the original chapter numbering in order to facilitate cross-references. A shorter version of Volumes 1 through 5 is planned, intended specifically to serve as a more general reference and/or text for undergraduate computer courses; its contents will be a subset of the material in these books, with the more specialized information omitted. The same chapter numbering will be used in the abridged edition as in the complete work.

The present volume may be considered as the "intersection" of the entire set, in the sense that it contains basic material that is used in all the other books. Volumes 2 through 5, on the other hand, may be read independently of each other. Volume 1 is not only a reference book to be used in connection with the remaining volumes; it may also be used in college courses or for self-study as a text on the subject of *data structures* (emphasizing the material of Chapter 2), or as a text on the subject of *discrete mathematics* (emphasizing the material of Sections 1.1, 1.2, 1.3.3, and 2.3.4), or as a text on the subject of *machine-language programming* (emphasizing the material of Sections 1.3 and 1.4).

The point of view I have adopted while writing these chapters differs from that taken in most contemporary books about computer programming in that I am not trying to teach the reader how to use somebody else's software. I am concerned rather with teaching people how to write better software themselves.

My original goal was to bring readers to the frontiers of knowledge in every subject that was treated. But it is extremely difficult to keep up with a field

<!-- [Vol. 1 | Book Page viii | PDF Page 8] -->

that is economically profitable, and the rapid rise of computer science has made such a dream impossible. The subject has become a vast tapestry with tens of thousands of subtle results contributed by tens of thousands of talented people all over the world. Therefore my new goal has been to concentrate on "classic" techniques that are likely to remain important for many more decades, and to describe them as well as I can. In particular, I have tried to trace the history of each subject, and to provide a solid foundation for future progress. I have attempted to choose terminology that is concise and consistent with current usage. I have tried to include all of the known ideas about sequential computer programming that are both beautiful and easy to state.

A few words are in order about the mathematical content of this set of books. The material has been organized so that persons with no more than a knowledge of high-school algebra may read it, skimming briefly over the more mathematical portions; yet a reader who is mathematically inclined will learn about many interesting mathematical techniques related to discrete mathematics. This dual level of presentation has been achieved in part by assigning ratings to each of the exercises so that the primarily mathematical ones are marked specifically as such, and also by arranging most sections so that the main mathematical results are stated *before* their proofs. The proofs are either left as exercises (with answers to be found in a separate section) or they are given at the end of a section.

A reader who is interested primarily in programming rather than in the associated mathematics may stop reading most sections as soon as the mathematics becomes recognizably difficult. On the other hand, a mathematically oriented reader will find a wealth of interesting material collected here. Much of the published mathematics about computer programming has been faulty, and one of the purposes of this book is to instruct readers in proper mathematical approaches to this subject. Since I profess to be a mathematician, it is my duty to maintain mathematical integrity as well as I can.

A knowledge of elementary calculus will suffice for most of the mathematics in these books, since most of the other theory that is needed is developed herein. However, I do need to use deeper theorems of complex variable theory, probability theory, number theory, etc., at times, and in such cases I refer to appropriate textbooks where those subjects are developed.

The hardest decision that I had to make while preparing these books concerned the manner in which to present the various techniques. The advantages of flow charts and of an informal step-by-step description of an algorithm are well known; for a discussion of this, see the article "Computer-Drawn Flowcharts" in the ACM *Communications*, Vol. 6 (September 1963), pages 555–563. Yet a formal, precise language is also necessary to specify any computer algorithm, and I needed to decide whether to use an algebraic language, such as ALGOL or FORTRAN, or to use a machine-oriented language for this purpose. Perhaps many of today's computer experts will disagree with my decision to use a machine-oriented language, but I have become convinced that it was definitely the correct choice, for the following reasons:

<!-- [Vol. 1 | Book Page ix | PDF Page 9] -->

a) A programmer is greatly influenced by the language in which programs are written; there is an overwhelming tendency to prefer constructions that are simplest in that language, rather than those that are best for the machine. By understanding a machine-oriented language, the programmer will tend to use a much more efficient method; it is much closer to reality.
b) The programs we require are, with a few exceptions, all rather short, so with a suitable computer there will be no trouble understanding the programs.
c) High-level languages are inadequate for discussing important low-level details such as coroutine linkage, random number generation, multi-precision arithmetic, and many problems involving the efficient usage of memory.
d) A person who is more than casually interested in computers should be well schooled in machine language, since it is a fundamental part of a computer.
e) Some machine language would be necessary anyway as output of the software programs described in many of the examples.
f) New algebraic languages go in and out of fashion every five years or so, while I am trying to emphasize concepts that are timeless.

From the other point of view, I admit that it is somewhat easier to write programs in higher-level programming languages, and it is considerably easier to debug the programs. Indeed, I have rarely used low-level machine language for my own programs since 1970, now that computers are so large and so fast. Many of the problems of interest to us in this book, however, are those for which the programmer's art is most important. For example, some combinatorial calculations need to be repeated a trillion times, and we save about 11.6 days of computation for every microsecond we can squeeze out of their inner loop. Similarly, it is worthwhile to put an additional effort into the writing of software that will be used many times each day in many computer installations, since the software needs to be written only once.

Given the decision to use a machine-oriented language, which language should be used? I could have chosen the language of a particular machine $X$, but then those people who do not possess machine $X$ would think this book is only for $X$-people. Furthermore, machine $X$ probably has a lot of idiosyncrasies that are completely irrelevant to the material in this book yet which must be explained; and in two years the manufacturer of machine $X$ will put out machine $X + 1$ or machine $10X$, and machine $X$ will no longer be of interest to anyone.

To avoid this dilemma, I have attempted to design an "ideal" computer with very simple rules of operation (requiring, say, only an hour to learn), which also resembles actual machines very closely. There is no reason why a student should be afraid of learning the characteristics of more than one computer; once one machine language has been mastered, others are easily assimilated. Indeed, serious programmers may expect to meet many different machine languages in the course of their careers. So the only remaining disadvantage of a mythical machine is the difficulty of executing any programs written for it. Fortunately, that is not really a problem, because many volunteers have come forward to

<!-- [Vol. 1 | Book Page x | PDF Page 10] -->

write simulators for the hypothetical machine. Such simulators are ideal for instructional purposes, since they are even easier to use than a real computer would be.

I have attempted to cite the best early papers in each subject, together with a sampling of more recent work. When referring to the literature, I use standard abbreviations for the names of periodicals, except that the most commonly cited journals are abbreviated as follows:

*CACM* = Communications of the Association for Computing Machinery  
*JACM* = Journal of the Association for Computing Machinery  
*Comp. J.* = The Computer Journal (British Computer Society)  
*Math. Comp.* = Mathematics of Computation  
*AMM* = American Mathematical Monthly  
*SICOMP* = SIAM Journal on Computing  
*FOCS* = IEEE Symposium on Foundations of Computer Science  
*SODA* = ACM–SIAM Symposium on Discrete Algorithms  
*STOC* = ACM Symposium on Theory of Computing  
*Crelle* = Journal für die reine und angewandte Mathematik

As an example, "*CACM* **6** (1963), 555–563" stands for the reference given in a preceding paragraph of this preface. I also use "*CMath*" to stand for the book *Concrete Mathematics*, which is cited in the introduction to Section 1.2.

Much of the technical content of these books appears in the exercises. When the idea behind a nontrivial exercise is not my own, I have attempted to give credit to the person who originated that idea. Corresponding references to the literature are usually given in the accompanying text of that section, or in the answer to that exercise, but in many cases the exercises are based on unpublished material for which no further reference can be given.

I have, of course, received assistance from a great many people during the years I have been preparing these books, and for this I am extremely thankful. Acknowledgments are due, first, to my wife, Jill, for her infinite patience, for preparing several of the illustrations, and for untold further assistance of all kinds; secondly, to Robert W. Floyd, who contributed a great deal of his time towards the enhancement of this material during the 1960s. Thousands of other people have also provided significant help — it would take another book just to list their names! Many of them have kindly allowed me to make use of hitherto unpublished work. My research at Caltech and Stanford was generously supported for many years by the National Science Foundation and the Office of Naval Research. Addison–Wesley has provided excellent assistance and cooperation ever since I began this project in 1962. The best way I know how to thank everyone is to demonstrate by this publication that their input has led to books that resemble what I think they wanted me to write.

---

<!-- [Vol. 1 | Book Page xi | PDF Page 11] -->

### Preface to the Third Edition

After having spent ten years developing the $\TeX$ and `METAFONT` systems for computer typesetting, I am now able to fulfill the dream that I had when I began that work, by applying those systems to *The Art of Computer Programming*. At last the entire text of this book has been captured inside my personal computer, in an electronic form that will make it readily adaptable to future changes in printing and display technology. The new setup has allowed me to make literally thousands of improvements that I have been wanting to incorporate for a long time.

In this new edition I have gone over every word of the text, trying to retain the youthful exuberance of my original sentences while perhaps adding some more mature judgment. Dozens of new exercises have been added; dozens of old exercises have been given new and improved answers.

🚧 *The Art of Computer Programming* is, however, still a work in progress. Therefore some parts of this book are headed by an "under construction" icon, to apologize for the fact that the material is not up-to-date. My files are bursting with important material that I plan to include in the final, glorious, fourth edition of Volume 1, perhaps 15 years from now; but I must finish Volumes 4 and 5 first, and I do not want to delay their publication any more than absolutely necessary.

Most of the hard work of preparing the new edition was accomplished by Phyllis Winkler and Silvio Levy, who expertly keyboarded and edited the text of the second edition, and by Jeffrey Oldham, who converted nearly all of the original illustrations to `METAPOST` format. I have corrected every error that alert readers detected in the second edition (as well as some mistakes that, alas, nobody noticed); and I have tried to avoid introducing new errors in the new material. However, I suppose some defects still remain, and I want to fix them as soon as possible. Therefore I will cheerfully pay \$2.56 to the first finder of each technical, typographical, or historical error. The webpage cited on page iv contains a current listing of all corrections that have been reported to me.

*Stanford, California*  
*April 1997*  
D. E. K.

> *Things have changed in the past two decades.*
> — BILL GATES (1995)

---

<!-- [Vol. 1 | Book Page xii | PDF Page 12] -->

![Flow chart for reading this set of books.](../../assets/vol1/fig_00_reading_flowchart.png)

---

<!-- [Vol. 1 | Book Page xiii | PDF Page 13] -->

## Procedure for Reading This Set of Books

1. Begin reading this procedure, unless you have already begun to read it. *Continue to follow the steps faithfully.* (The general form of this procedure and its accompanying flow chart will be used throughout this book.)
2. Read the Notes on the Exercises, on pages xv–xvii.
3. Set $N$ equal to $1$.
4. Begin reading Chapter $N$. Do *not* read the quotations that appear at the beginning of the chapter.
5. Is the subject of the chapter interesting to you? If so, go to step 7; if not, go to step 6.
6. Is $N \le 2$? If not, go to step 16; if so, scan through the chapter anyway. (Chapters 1 and 2 contain important introductory material and also a review of basic programming techniques. You should at least skim over the sections on notation and about `MIX`.)
7. Begin reading the next section of the chapter; if you have already reached the end of the chapter, however, go to step 16.
8. Is section number marked with "$\ast$"? If so, you may omit this section on first reading (it covers a rather specialized topic that is interesting but not essential); go back to step 7.
9. Are you mathematically inclined? If math is all Greek to you, go to step 11; otherwise proceed to step 10.
10. Check the mathematical derivations made in this section (and report errors to the author). Go to step 12.
11. If the current section is full of mathematical computations, you had better omit reading the derivations. However, you should become familiar with the basic results of the section; they are usually stated near the beginning, or in *slanted type* right at the very end of the hard parts.
12. Work the recommended exercises in this section in accordance with the hints given in the Notes on the Exercises (which you read in step 2).
13. After you have worked on the exercises to your satisfaction, check your answers with the answer printed in the corresponding answer section at the

<!-- [Vol. 1 | Book Page xiv | PDF Page 14] -->

rear of the book (if any answer appears for that problem). Also read the answers to the exercises you did not have time to work. *Note:* In most cases it is reasonable to read the answer to exercise $n$ before working on exercise $n + 1$, so steps 12–13 are usually done simultaneously.
14. Are you tired? If not, go back to step 7.
15. Go to sleep. Then, wake up, and go back to step 7.
16. Increase $N$ by one. If $N = 3, 5, 7, 9, 11,$ or $12$, begin the next volume of this set of books.
17. If $N$ is less than or equal to $12$, go back to step 4.
18. Congratulations. Now try to get your friends to purchase a copy of Volume 1 and to start reading it. Also, go back to step 3.

> *Woe be to him that reads but one book.*
> — GEORGE HERBERT, *Jacula Prudentum*, 1144 (1640)

> *Le défaut unique de tous les ouvrages c'est d'être trop longs.*
> — VAUVENARGUES, *Réflexions*, 628 (1746)

> *Books are a triviality. Life alone is great.*
> — THOMAS CARLYLE, *Journal* (1839)

---

<!-- [Vol. 1 | Book Page xv–xvii | Note: Missing from source PDF scan] -->

## Notes on the Exercises

*(Note: Book pages xv–xvii are omitted from the source PDF scan between PDF pages 14 and 15, and have been reconstructed from the standard Third Edition text of Volume 1.)*

The exercises in this set of books have been designed for self-study as well as for classroom study. It is difficult, if not impossible, for anyone to learn a subject purely by reading about it, without applying the information to specific problems and thereby being encouraged to think about what has been read. Furthermore, we all learn best the things that we have discovered for ourselves. Therefore the exercises form a major part of this work; a definite attempt has been made to keep them as informative as possible and to select problems that are enjoyable as well as instructive.

In many books, easy exercises are found mixed randomly among extremely difficult ones. A motley mixture is demoralizing for a reader who tries to solve the problems systematically; and it is often frustrating for a teacher who wants to assign problems of a suitable level of difficulty to a class. Therefore each exercise in this book has been given a rating number that roughly indicates its degree of difficulty. Use of the rating numbers is explained in the following paragraphs.

An exercise may be marked with the symbol "►"; this indicates that the problem is especially instructive and is recommended to all readers. Notice that "recommended" does not mean "easy"; a recommended exercise may be quite difficult, or it may be quite trivial, depending on its rating.

Each exercise is preceded by a rating number, in brackets, from $00$ to $50$. What do these numbers mean?

| Rating | Interpretation |
| :--- | :--- |
| $00$ | An extremely easy exercise that can be answered immediately if the material of the text has been understood; such an exercise can almost always be worked "in your head." |
| $10$ | A simple problem that makes you think over the material just read, but is by no means difficult. You should be able to do this in one minute at most; pencil and paper may be useful. |
| $20$ | An average problem that tests basic understanding of the text material, but you may need about fifteen or twenty minutes to answer it completely. |
| $30$ | A problem of moderate difficulty and/or complexity; this problem may involve more than two hours' work to solve satisfactorily, or even more if the TV is on. |
| $40$ | A quite difficult or lengthy problem that would be suitable for a term project in classroom situations. A student should be able to solve the problem in a reasonable amount of time, but the solution is not trivial. |
| $50$ | A research problem that has not yet been solved satisfactorily, as far as the author knows, at the time of writing. If you have found an answer to this kind of problem, you ought to write it up for publication; furthermore, the author of this book would appreciate hearing about the solution as soon as possible (provided that it is correct). |

By interpolation in this "logarithmic" scale, the intended meaning of other rating numbers becomes clear. For example, a rating of $17$ would indicate an exercise that is a bit simpler than average. Problems with a rating of $50$ that are subsequently solved by some reader may appear with a $40$ rating in later editions of the book, and in the errata posted on the Internet (see page iv).

The remainder of the rating number divided by $5$ indicates the amount of detailed work required. Thus, an exercise rated $24$ may take longer to solve than an exercise that is rated $25$, but the latter will require more creativity.

The author has tried earnestly to assign accurate rating numbers, but it is difficult for the person who makes up a problem to know just how formidable it will be for someone else to find a solution; and everyone has more aptitude for certain types of problems than for others. It is hoped that the rating numbers represent a good guess at the level of difficulty, but they should be taken as general guidelines, not as absolute indicators.

This book has been written for readers with varying degrees of mathematical training and orientation; as a result, some of the exercises are intended only for the use of more mathematically inclined readers. The rating is preceded by an *M* if the exercise involves mathematical concepts or motivation to a greater extent than necessary for someone who is primarily interested only in programming the algorithms themselves. An exercise is marked with the letters *HM* if its solution necessarily involves a knowledge of calculus or other higher mathematics not developed in this book. An "*HM*" designation does not necessarily imply difficulty.

Some exercises are preceded by an arrowhead, "►"; this identifies problems that are especially instructive and especially recommended. Of course, no reader/student is expected to work all of the exercises, so those that seem to be the most valuable have been singled out. (This is not meant to detract from the other exercises!) Each reader should at least make an attempt to solve all of the problems whose rating is $10$ or less; and the arrows may help to indicate which of the problems with a higher rating should receive priority.

Solutions to most of the exercises appear in the answer section. Please use them wisely; do not turn to the answer until you have made a genuine effort to solve the problem by yourself, or unless you do not have time to work this particular problem. After getting your own solution or giving the problem a decent try, you may find the answer instructive and helpful. The solution given will often be quite short, and it will sketch the details under the assumption that you have tried to solve the problem by yourself. Sometimes the solution gives less information than was asked; often it gives more. It is quite possible that you may have a better answer than the one published here, or that you have found an error in the published solution; in such a case, the author will be pleased to know the details. Later printings of this book will give the improved solutions together with the solver's name where appropriate.

When working an exercise you may generally use the answers to previous exercises, unless this is specifically forbidden. The rating numbers have been assigned with this in mind; thus it is possible for exercise $n + 1$ to have a lower rating than exercise $n$, even though it includes the result of exercise $n$ as a special case.

```text
Summary of codes:

►   Recommended
M   Mathematically oriented
HM  Requiring "higher math"

00  Immediate
10  Simple (one minute)
20  Medium (quarter hour)
30  Moderately hard
40  Term project
50  Research problem
```

## EXERCISES

- ► **1.** $[00]$ What does the rating "$M20$" mean?
- **2.** $[10]$ Of what value can the exercises in a textbook be to the reader?
- **3.** $[14]$ Prove that $13^3 = 2197$. Generalize your answer. [This is an example of a horrible kind of problem that the author has tried to avoid.]
- **4.** $[HM45]$ Prove that when $n$ is an integer, $n > 2$, the equation $x^n + y^n = z^n$ has no solution in positive integers $x, y, z$.

> *We can face our problem. We can arrange such facts as we have with order and method.*
> — HERCULE POIROT, in *Murder on the Orient Express* (1934)

---

<!-- [Vol. 1 | Book Page xviii | PDF Page 15] -->

## CONTENTS

| Section | Title | Page |
| :--- | :--- | ---: |
| **Chapter 1** | **Basic Concepts** | **1** |
| 1.1. | Algorithms | 1 |
| 1.2. | Mathematical Preliminaries | 10 |
| 1.2.1. | Mathematical Induction | 11 |
| 1.2.2. | Numbers, Powers, and Logarithms | 21 |
| 1.2.3. | Sums and Products | 27 |
| 1.2.4. | Integer Functions and Elementary Number Theory | 39 |
| 1.2.5. | Permutations and Factorials | 45 |
| 1.2.6. | Binomial Coefficients | 52 |
| 1.2.7. | Harmonic Numbers | 75 |
| 1.2.8 | Fibonacci Numbers | 79 |
| 1.2.9 | Generating Functions | 87 |
| 1.2.10 | Analysis of an Algorithm | 96 |
| \*1.2.11 | Asymptotic Representations | 107 |
| \*1.2.11.1 | The $O$-notation | 107 |
| \*1.2.11.2 | Euler's summation formula | 111 |
| \*1.2.11.3 | Some asymptotic calculations | 116 |
| 1.3 | `MIX` | 124 |
| 1.3.1. | Description of `MIX` | 124 |
| 1.3.2. | The `MIX` Assembly Language | 144 |
| 1.3.3. | Applications to Permutations | 164 |
| 1.4. | Some Fundamental Programming Techniques | 186 |
| 1.4.1. | Subroutines | 186 |
| 1.4.2. | Coroutines | 193 |
| 1.4.3. | Interpretive Routines | 200 |
| 1.4.3.1. | A `MIX` simulator | 202 |
| \*1.4.3.2. | Trace routines | 212 |
| 1.4.4. | Input and Output | 215 |
| 1.4.5. | History and Bibliography | 229 |
| **Chapter 2** | **Information Structures** | **232** |
| 2.1. | Introduction | 232 |
| 2.2. | Linear Lists | 238 |
| 2.2.1. | Stacks, Queues, and Deques | 238 |
| 2.2.2. | Sequential Allocation | 244 |
| 2.2.3. | Linked Allocation | 254 |

<!-- [Vol. 1 | Book Page xix | PDF Page 16] -->

| Section | Title | Page |
| :--- | :--- | ---: |
| 2.2.4. | Circular Lists | 273 |
| 2.2.5. | Doubly Linked Lists | 280 |
| 2.2.6. | Arrays and Orthogonal Lists | 298 |
| 2.3. | Trees | 308 |
| 2.3.1. | Traversing Binary Trees | 318 |
| 2.3.2. | Binary Tree Representation of Trees | 334 |
| 2.3.3. | Other Representations of Trees | 348 |
| 2.3.4. | Basic Mathematical Properties of Trees | 362 |
| 2.3.4.1. | Free trees | 363 |
| 2.3.4.2. | Oriented trees | 372 |
| \*2.3.4.3. | The "infinity lemma" | 382 |
| \*2.3.4.4. | Enumeration of trees | 386 |
| 2.3.4.5. | Path length | 399 |
| \*2.3.4.6. | History and bibliography | 406 |
| 2.3.5. | Lists and Garbage Collection | 408 |
| 2.4. | Multilinked Structures | 424 |
| 2.5. | Dynamic Storage Allocation | 435 |
| 2.6. | History and Bibliography | 457 |
| **Answers to Exercises** | | **466** |
| **Appendix A** | **Tables of Numerical Quantities** | **619** |
| 1. | Fundamental Constants (decimal) | 619 |
| 2. | Fundamental Constants (octal) | 620 |
| 3. | Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers | 621 |
| **Appendix B** | **Index to Notations** | **623** |
| **Index and Glossary** | | **628** |
