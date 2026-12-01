<!-- [Vol. 3 | Book Page ii | PDF Page 1] -->

**DONALD E. KNUTH** *Stanford University*

**ADDISON–WESLEY**  
**An Imprint of Addison Wesley Longman, Inc.**

---

<!-- [Vol. 3 | Book Page iii | PDF Page 2] -->

Volume 3 / **Sorting and Searching**

# THE ART OF COMPUTER PROGRAMMING
## SECOND EDITION

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 3 | Book Page iv | PDF Page 3] -->

$\TeX$ is a trademark of the American Mathematical Society  
`METAFONT` is a trademark of Addison–Wesley

**Library of Congress Cataloging-in-Publication Data**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth. -- 2nd ed.
  xiv,780 p.  24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms. -- v. 3. Sorting and Searching.
  ISBN 0-201-03809-9 (v. 1)
  ISBN 0-201-03822-6 (v. 2)
  ISBN 0-201-89685-0 (v. 3)
  1. Electronic digital computers--Programming.  I. Title.
QA76.6.K64  1997            001.6'42                   73-1830
                                                           CIP
```

Internet page `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` contains current information about this book and related books.

Copyright © 1998 by Addison Wesley Longman

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form, or by any means, electronic, mechanical, photocopying, recording, or otherwise, without the prior consent of the publisher. Printed in the United States of America. Published simultaneously in Canada.

ISBN 0-201-89685-0  
Text printed on acid-free paper  
1 2 3 4 5 6 7 8 9 MA 0201009998  
First printing, March 1998

---

<!-- [Vol. 3 | Book Page v | PDF Page 4] -->

## PREFACE

> *Cookery is become an art,*
> *a noble science;*
> *cooks are gentlemen.*
> — TITUS LIVIUS, *Ab Urbe Condita* XXXIX.vi
> (Robert Burton, *Anatomy of Melancholy* 1.2.2.2)

THIS BOOK forms a natural sequel to the material on information structures in Chapter 2 of Volume 1, because it adds the concept of linearly ordered data to the other basic structural ideas.

The title "Sorting and Searching" may sound as if this book is only for those systems programmers who are concerned with the preparation of general-purpose sorting routines or applications to information retrieval. But in fact the area of sorting and searching provides an ideal framework for discussing a wide variety of important general issues:
- How are good algorithms discovered?
- How can given algorithms and programs be improved?
- How can the efficiency of algorithms be analyzed mathematically?
- How can a person choose rationally between different algorithms for the same task?
- In what senses can algorithms be proved "best possible"?
- How does the theory of computing interact with practical considerations?
- How can external memories like tapes, drums, or disks be used efficiently with large databases?

Indeed, I believe that virtually *every* important aspect of programming arises somewhere in the context of sorting or searching!

This volume comprises Chapters 5 and 6 of the complete series. Chapter 5 is concerned with sorting into order; this is a large subject that has been divided chiefly into two parts, internal sorting and external sorting. There also are supplementary sections, which develop auxiliary theories about permutations (Section 5.1) and about optimum techniques for sorting (Section 5.3). Chapter 6 deals with the problem of searching for specified items in tables or files; this is subdivided into methods that search sequentially, or by comparison of keys, or by digital properties, or by hashing, and then the more difficult problem of secondary key retrieval is considered. There is a surprising amount of interplay

<!-- [Vol. 3 | Book Page vi | PDF Page 5] -->

between both chapters, with strong analogies tying the topics together. Two important varieties of information structures are also discussed, in addition to those considered in Chapter 2, namely priority queues (Section 5.2.3) and linear lists represented as balanced trees (Section 6.2.3).

Like Volumes 1 and 2, this book includes a lot of material that does not appear in other publications. Many people have kindly written to me about their ideas, or spoken to me about them, and I hope that I have not distorted the material too badly when I have presented it in my own words.

I have not had time to search the patent literature systematically; indeed, I decry the current tendency to seek patents on algorithms (see Section 5.4.5). If somebody sends me a copy of a relevant patent not presently cited in this book, I will dutifully refer to it in future editions. However, I want to encourage people to continue the centuries-old mathematical tradition of putting newly discovered algorithms into the public domain. There are better ways to earn a living than to prevent other people from making use of one's contributions to computer science.

Before I retired from teaching, I used this book as a text for a student's second course in data structures, at the junior-to-graduate level, omitting most of the mathematical material. I also used the mathematical portions of this book as the basis for graduate-level courses in the analysis of algorithms, emphasizing especially Sections 5.1, 5.2.2, 6.3, and 6.4. A graduate-level course on concrete computational complexity could also be based on Sections 5.3, and 5.4.4, together with Sections 4.3.3, 4.6.3, and 4.6.4 of Volume 2.

For the most part this book is self-contained, except for occasional discussions relating to the `MIX` computer explained in Volume 1. Appendix B contains a summary of the mathematical notations used, some of which are a little different from those found in traditional mathematics books.

### Preface to the Second Edition

This new edition matches the third editions of Volumes 1 and 2, in which I have been able to celebrate the completion of $\TeX$ and `METAFONT` by applying those systems to the publications they were designed for.

The conversion to electronic format has given me the opportunity to go over every word of the text and every punctuation mark. I've tried to retain the youthful exuberance of my original sentences while perhaps adding some more mature judgment. Dozens of new exercises have been added; dozens of old exercises have been given new and improved answers. Changes appear everywhere, but most significantly in Sections 5.1.4 (about permutations and tableaux), 5.3 (about optimum sorting), 5.4.9 (about disk sorting), 6.2.2 (about entropy), 6.4 (about universal hashing), and 6.5 (about multidimensional trees and tries).

<!-- [Vol. 3 | Book Page vii | PDF Page 6] -->

> 🚧 *The Art of Computer Programming* is, however, still a work in progress. Research on sorting and searching continues to grow at a phenomenal rate. Therefore some parts of this book are headed by an "under construction" icon, to apologize for the fact that the material is not up-to-date. For example, if I were teaching an undergraduate class on data structures today, I would surely discuss randomized structures such as treaps at some length; but at present, I am only able to cite the principal papers on the subject, and to announce plans for a future Section 6.2.5 (see page 478). My files are bursting with important material that I plan to include in the final, glorious, third edition of Volume 3, perhaps 17 years from now. But I must finish Volumes 4 and 5 first, and I do not want to delay their publication any more than absolutely necessary.

I am enormously grateful to the many hundreds of people who have helped me to gather and refine this material during the past 35 years. Most of the hard work of preparing the new edition was accomplished by Phyllis Winkler (who put the text of the first edition into $\TeX$ form), by Silvio Levy (who edited it extensively and helped to prepare several dozen illustrations), and by Jeffrey Oldham (who converted more than 250 of the original illustrations to `METAPOST` format). The production staff at Addison–Wesley has also been extremely helpful, as usual.

I have corrected every error that alert readers detected in the first edition — as well as some mistakes that, alas, nobody noticed — and I have tried to avoid introducing new errors in the new material. However, I suppose some defects still remain, and I want to fix them as soon as possible. Therefore I will cheerfully pay \$2.56 to the first finder of each technical, typographical, or historical error. The webpage cited on page iv contains a current listing of all corrections that have been reported to me.

*Stanford, California*  
*February 1998*  
D. E. K.

> *There are certain common Privileges of a Writer,*
> *the Benefit whereof, I hope, there will be no Reason to doubt;*
> *Particularly, that where I am not understood, it shall be concluded,*
> *that something very useful and profound is coucht underneath.*
> — JONATHAN SWIFT, *Tale of a Tub*, Preface (1704)

---

<!-- [Vol. 3 | Book Page ix | PDF Page 7] -->

## NOTES ON THE EXERCISES

THE EXERCISES in this set of books have been designed for self-study as well as classroom study. It is difficult, if not impossible, for anyone to learn a subject purely by reading about it, without applying the information to specific problems and thereby being encouraged to think about what has been read. Furthermore, we all learn best the things that we have discovered for ourselves. Therefore the exercises form a major part of this work; a definite attempt has been made to keep them as informative as possible and to select problems that are enjoyable as well as instructive.

In many books, easy exercises are found mixed randomly among extremely difficult ones. This is sometimes unfortunate because readers like to know in advance how long a problem ought to take — otherwise they may just skip over all the problems. A classic example of such a situation is the book *Dynamic Programming* by Richard Bellman; this is an important, pioneering work in which a group of problems is collected together at the end of some chapters under the heading "Exercises and Research Problems," with extremely trivial questions appearing in the midst of deep, unsolved problems. It is rumored that someone once asked Dr. Bellman how to tell the exercises apart from the research problems, and he replied, "If you can solve it, it is an exercise; otherwise it's a research problem."

Good arguments can be made for including both research problems and very easy exercises in a book of this kind; therefore, to save the reader from the possible dilemma of determining which are which, *rating numbers* have been provided to indicate the level of difficulty. These numbers have the following general significance:

| Rating | Interpretation |
| :--- | :--- |
| *00* | An extremely easy exercise that can be answered immediately if the material of the text has been understood; such an exercise can almost always be worked "in your head." |
| *10* | A simple problem that makes you think over the material just read, but is by no means difficult. You should be able to do this in one minute at most; pencil and paper may be useful in obtaining the solution. |
| *20* | An average problem that tests basic understanding of the text material, but you may need about fifteen or twenty minutes to answer it completely. |

<!-- [Vol. 3 | Book Page x | PDF Page 8] -->

| Rating | Interpretation |
| :--- | :--- |
| *30* | A problem of moderate difficulty and/or complexity; this one may involve more than two hours' work to solve satisfactorily, or even more if the TV is on. |
| *40* | Quite a difficult or lengthy problem that would be suitable for a term project in classroom situations. A student should be able to solve the problem in a reasonable amount of time, but the solution is not trivial. |
| *50* | A research problem that has not yet been solved satisfactorily, as far as the author knew at the time of writing, although many people have tried. If you have found an answer to such a problem, you ought to write it up for publication; furthermore, the author of this book would appreciate hearing about the solution as soon as possible (provided that it is correct). |

By interpolation in this "logarithmic" scale, the significance of other rating numbers becomes clear. For example, a rating of *17* would indicate an exercise that is a bit simpler than average. Problems with a rating of *50* that are subsequently solved by some reader may appear with a *45* rating in later editions of the book, and in the errata posted on the Internet (see page iv).

The remainder of the rating number divided by 5 indicates the amount of detailed work required. Thus, an exercise rated *24* may take longer to solve than an exercise that is rated *25*, but the latter will require more creativity.

The author has tried earnestly to assign accurate rating numbers, but it is difficult for the person who makes up a problem to know just how formidable it will be for someone else to find a solution; and everyone has more aptitude for certain types of problems than for others. It is hoped that the rating numbers represent a good guess at the level of difficulty, but they should be taken as general guidelines, not as absolute indicators.

This book has been written for readers with varying degrees of mathematical training and sophistication; as a result, some of the exercises are intended only for the use of more mathematically inclined readers. The rating is preceded by an *M* if the exercise involves mathematical concepts or motivation to a greater extent than necessary for someone who is primarily interested only in programming the algorithms themselves. An exercise is marked with the letters "*HM*" if its solution necessarily involves a knowledge of calculus or other higher mathematics not developed in this book. An "*HM*" designation does *not* necessarily imply difficulty.

Some exercises are preceded by an arrowhead, "►"; this designates problems that are especially instructive and especially recommended. Of course, no reader/student is expected to work *all* of the exercises, so those that seem to be the most valuable have been singled out. (This is not meant to detract from the other exercises!) Each reader should at least make an attempt to solve all of the problems whose rating is *10* or less; and the arrows may help to indicate which of the problems with a higher rating should be given priority.

Solutions to most of the exercises appear in the answer section. Please use them wisely; do not turn to the answer until you have made a genuine effort to

<!-- [Vol. 3 | Book Page xi | PDF Page 9] -->

solve the problem by yourself, or unless you absolutely do not have time to work this particular problem. *After* getting your own solution or giving the problem a decent try, you may find the answer instructive and helpful. The solution given will often be quite short, and it will sketch the details under the assumption that you have earnestly tried to solve it by your own means first. Sometimes the solution gives less information than was asked; often it gives more. It is quite possible that you may have a better answer than the one published here, or you may have found an error in the published solution; in such a case, the author will be pleased to know the details. Later editions of this book will give the improved solutions together with the solver's name where appropriate.

When working an exercise you may generally use the answers to previous exercises, unless specifically forbidden from doing so. The rating numbers have been assigned with this in mind; thus it is possible for exercise $n + 1$ to have a lower rating than exercise $n$, even though it includes the result of exercise $n$ as a special case.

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

### EXERCISES

- ► **1.** $[00]$ What does the rating "*M20*" mean?
- **2.** $[10]$ Of what value can the exercises in a textbook be to the reader?
- **3.** $[HM45]$ Prove that when $n$ is an integer, $n > 2$, the equation $x^n + y^n = z^n$ has no solution in positive integers $x, y, z$.

> *Two hours' daily exercise ... will be enough*
> *to keep a hack fit for his work.*
> — M. H. MAHON, *The Handy Horse Book* (1865)

---

<!-- [Vol. 3 | Book Page xii | PDF Page 10] -->

## CONTENTS

| Section | Title | Page |
| :--- | :--- | ---: |
| **Chapter 5** | **Sorting** | **1** |
| \*5.1. | Combinatorial Properties of Permutations | 11 |
| \*5.1.1. | Inversions | 11 |
| \*5.1.2. | Permutations of a Multiset | 22 |
| \*5.1.3. | Runs | 35 |
| \*5.1.4. | Tableaux and Involutions | 47 |
| 5.2. | Internal sorting | 73 |
| 5.2.1. | Sorting by Insertion | 80 |
| 5.2.2. | Sorting by Exchanging | 105 |
| 5.2.3. | Sorting by Selection | 138 |
| 5.2.4. | Sorting by Merging | 158 |
| 5.2.5. | Sorting by Distribution | 168 |
| 5.3. | Optimum Sorting | 180 |
| 5.3.1. | Minimum-Comparison Sorting | 180 |
| \*5.3.2. | Minimum-Comparison Merging | 197 |
| \*5.3.3. | Minimum-Comparison Selection | 207 |
| \*5.3.4. | Networks for Sorting | 219 |
| 5.4. | External Sorting | 248 |
| 5.4.1. | Multiway Merging and Replacement Selection | 252 |
| \*5.4.2. | The Polyphase Merge | 267 |
| \*5.4.3. | The Cascade Merge | 288 |
| \*5.4.4. | Reading Tape Backwards | 299 |
| \*5.4.5. | The Oscillating Sort | 311 |
| \*5.4.6. | Practical Considerations for Tape Merging | 317 |
| \*5.4.7. | External Radix Sorting | 343 |
| \*5.4.8. | Two-Tape Sorting | 348 |
| \*5.4.9. | Disks and Drums | 356 |
| 5.5. | Summary, History, and Bibliography | 380 |
| **Chapter 6** | **Searching** | **392** |
| 6.1. | Sequential Searching | 396 |
| 6.2. | Searching by Comparison of Keys | 409 |
| 6.2.1. | Searching an Ordered Table | 409 |
| 6.2.2. | Binary Tree Searching | 426 |
| 6.2.3. | Balanced Trees | 458 |
| 6.2.4. | Multiway Trees | 481 |

<!-- [Vol. 3 | Book Page xiii | PDF Page 11] -->

| Section | Title | Page |
| :--- | :--- | ---: |
| 6.3. | Digital Searching | 492 |
| 6.4. | Hashing | 513 |
| 6.5. | Retrieval on Secondary Keys | 559 |
| **Answers to Exercises** | | **584** |
| **Appendix A** | **Tables of Numerical Quantities** | **748** |
| 1. | Fundamental Constants (decimal) | 748 |
| 2. | Fundamental Constants (octal) | 749 |
| 3. | Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers | 750 |
| **Appendix B** | **Index to Notations** | **752** |
| **Index and Glossary** | | **757** |
