<!-- [Vol. 2 | Book Page ii | PDF Page 1] -->

**DONALD E. KNUTH** *Stanford University*

**ADDISON–WESLEY**  
**An Imprint of Addison Wesley Longman, Inc.**

---

<!-- [Vol. 2 | Book Page iii | PDF Page 2] -->

Volume 2 / **Seminumerical Algorithms**

# THE ART OF COMPUTER PROGRAMMING
## THIRD EDITION

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 2 | Book Page iv | PDF Page 3] -->

$\TeX$ is a trademark of the American Mathematical Society  
`METAFONT` is a trademark of Addison–Wesley  
The quotation on page 61 is reprinted by permission of Grove Press, Inc.

**Library of Congress Cataloging-in-Publication Data**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth. -- 3rd ed.
  xiv,762 p.  24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms.
  ISBN 0-201-89683-4 (v. 1)
  ISBN 0-201-89684-2 (v. 2)
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--DC21                                                97-2147
                                                               CIP
```

Internet page `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` contains current information about this book and related books.

Copyright © 1998 by Addison Wesley Longman

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form, or by any means, electronic, mechanical, photocopying, recording, or otherwise, without the prior consent of the publisher. Printed in the United States of America. Published simultaneously in Canada.

ISBN 0-201-89684-2  
Text printed on acid-free paper  
1 2 3 4 5 6 7 8 9 MA 00999897  
First printing, September 1997

---

<!-- [Vol. 2 | Book Page v | PDF Page 4] -->

## PREFACE

> *O dear Ophelia!*  
> *I am ill at these numbers:*  
> *I have not art to reckon my groans.*  
> — Hamlet (Act II, Scene 2, Line 120)

THE ALGORITHMS discussed in this book deal directly with numbers; yet I believe they are properly called *seminumerical*, because they lie on the borderline between numeric and symbolic calculation. Each algorithm not only computes the desired answers to a numerical problem, it also is intended to blend well with the internal operations of a digital computer. In many cases people are not able to appreciate the full beauty of such an algorithm unless they also have some knowledge of a computer's machine language; the efficiency of the corresponding machine program is a vital factor that cannot be divorced from the algorithm itself. The problem is to find the best ways to make computers deal with numbers, and this involves tactical as well as numerical considerations. Therefore the subject matter of this book is unmistakably a part of computer science, as well as of numerical mathematics.

Some people working in "higher levels" of numerical analysis will regard the topics treated here as the domain of system programmers. Other people working in "higher levels" of system programming will regard the topics treated here as the domain of numerical analysts. But I hope that there are a few people left who will want to look carefully at these basic methods. Although the methods reside perhaps on a low level, they underlie all of the more grandiose applications of computers to numerical problems, so it is important to know them well. We are concerned here with the interface between numerical mathematics and computer programming, and it is the mating of both types of skills that makes the subject so interesting.

There is a noticeably higher percentage of mathematical material in this book than in other volumes of this series, because of the nature of the subjects treated. In most cases the necessary mathematical topics are developed here starting almost from scratch (or from results proved in Volume 1), but in several easily recognizable sections a knowledge of calculus has been assumed.

This volume comprises Chapters 3 and 4 of the complete series. Chapter 3 is concerned with "random numbers": It is not only a study of various ways to generate random sequences, it also investigates statistical tests for randomness,

<!-- [Vol. 2 | Book Page vi | PDF Page 5] -->

as well as the transformation of uniform random numbers into other types of random quantities; the latter subject illustrates how random numbers are used in practice. I have also included a section about the nature of randomness itself. Chapter 4 is my attempt to tell the fascinating story of what people have discovered about the processes of arithmetic, after centuries of progress. It discusses various systems for representing numbers, and how to convert between them; and it treats arithmetic on floating point numbers, high-precision integers, rational fractions, polynomials, and power series, including the questions of factoring and finding greatest common divisors.

Each of Chapters 3 and 4 can be used as the basis of a one-semester college course at the junior to graduate level. Although courses on "Random Numbers" and on "Arithmetic" are not presently a part of many college curricula, I believe the reader will find that the subject matter of these chapters lends itself nicely to a unified treatment of material that has real educational value. My own experience has been that these courses are a good means of introducing elementary probability theory and number theory to college students. Nearly all of the topics usually treated in such introductory courses arise naturally in connection with applications, and the presence of these applications can be an important motivation that helps the student to learn and to appreciate the theory. Furthermore, each chapter gives a few hints of more advanced topics that will whet the appetite of many students for further mathematical study.

For the most part this book is self-contained, except for occasional discussions relating to the `MIX` computer explained in Volume 1. Appendix B contains a summary of the mathematical notations used, some of which are a little different from those found in traditional mathematics books.

### Preface to the Third Edition

When the second edition of this book was completed in 1980, it represented the first major test case for prototype systems of electronic publishing called $\TeX$ and `METAFONT`. I am now pleased to celebrate the full development of those systems by returning to the book that inspired and shaped them. At last I am able to have all volumes of *The Art of Computer Programming* in a consistent format that will make them readily adaptable to future changes in printing and display technology. The new setup has allowed me to make many thousands of improvements that I have been wanting to incorporate for a long time.

In this new edition I have gone over every word of the text, trying to retain the youthful exuberance of my original sentences while perhaps adding some more mature judgment. Dozens of new exercises have been added; dozens of old exercises have been given new and improved answers. Changes appear everywhere, but most significantly in Sections 3.5 (about theoretical guarantees of randomness), 3.6 (about portable random-number generators), 4.5.2 (about the binary gcd algorithm), and 4.7 (about composition and iteration of power series).

<!-- [Vol. 2 | Book Page vii | PDF Page 6] -->

🚧 *The Art of Computer Programming* is, however, still a work in progress. Research on seminumerical algorithms continues to grow at a phenomenal rate. Therefore some parts of this book are headed by an "under construction" icon, to apologize for the fact that the material is not up-to-date. My files are bursting with important material that I plan to include in the final, glorious, fourth edition of Volume 2, perhaps 16 years from now; but I must finish Volumes 4 and 5 first, and I do not want to delay their publication any more than absolutely necessary.

I am enormously grateful to the many hundreds of people who have helped me to gather and refine this material during the past 35 years. Most of the hard work of preparing the new edition was accomplished by Silvio Levy, who expertly edited the electronic text, and by Jeffrey Oldham, who converted nearly all of the original illustrations to `METAPOST` format. I have corrected every error that alert readers detected in the second edition (as well as some mistakes that, alas, nobody noticed); and I have tried to avoid introducing new errors in the new material. However, I suppose some defects still remain, and I want to fix them as soon as possible. Therefore I will cheerfully pay \$2.56 to the first finder of each technical, typographical, or historical error. The webpage cited on page iv contains a current listing of all corrections that have been reported to me.

*Stanford, California*  
*July 1997*  
D. E. K.

> *When a book has been eight years in the making,*  
> *there are too many colleagues, typists, students,*  
> *teachers, and friends to thank.*  
> *Besides, I have no intention of giving such people*  
> *the usual exoneration from responsibility for errors which remain.*  
> *They should have corrected me!*  
> *And sometimes they are even responsible for ideas*  
> *which may turn out in the long run to be wrong.*  
> *Anyway, to such fellow explorers, my thanks.*  
> — EDWARD F. CAMPBELL, JR. (1975)

> *'Defendit numerus,'* [there is safety in numbers]  
> *is the maxim of the foolish;*  
> *'Deperdit numerus,'* [there is ruin in numbers]  
> *of the wise.*  
> — C. C. COLTON (1820)

---

<!-- [Vol. 2 | Book Page ix | PDF Page 7] -->

## NOTES ON THE EXERCISES

THE EXERCISES in this set of books have been designed for self-study as well as classroom study. It is difficult, if not impossible, for anyone to learn a subject purely by reading about it, without applying the information to specific problems and thereby being encouraged to think about what has been read. Furthermore, we all learn best the things that we have discovered for ourselves. Therefore the exercises form a major part of this work; a definite attempt has been made to keep them as informative as possible and to select problems that are enjoyable as well as instructive.

In many books, easy exercises are found mixed randomly among extremely difficult ones. This is sometimes unfortunate because readers like to know in advance how long a problem ought to take — otherwise they may just skip over all the problems. A classic example of such a situation is the book *Dynamic Programming* by Richard Bellman; this is an important, pioneering work in which a group of problems is collected together at the end of some chapters under the heading "Exercises and Research Problems," with extremely trivial questions appearing in the midst of deep, unsolved problems. It is rumored that someone once asked Dr. Bellman how to tell the exercises apart from the research problems, and he replied, "If you can solve it, it is an exercise; otherwise it's a research problem."

Good arguments can be made for including both research problems and very easy exercises in a book of this kind; therefore, to save the reader from the possible dilemma of determining which are which, *rating numbers* have been provided to indicate the level of difficulty. These numbers have the following general significance:

| *Rating* | *Interpretation* |
| :--- | :--- |
| *00* | An extremely easy exercise that can be answered immediately if the material of the text has been understood; such an exercise can almost always be worked "in your head." |
| *10* | A simple problem that makes you think over the material just read, but is by no means difficult. You should be able to do this in one minute at most; pencil and paper may be useful in obtaining the solution. |
| *20* | An average problem that tests basic understanding of the text material, but you may need about fifteen or twenty minutes to answer it completely. |

<!-- [Vol. 2 | Book Page x | PDF Page 8] -->

| *Rating* | *Interpretation* |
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

<!-- [Vol. 2 | Book Page xi | PDF Page 9] -->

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
- **3.** $[34]$ Leonhard Euler conjectured in 1772 that the equation $w^4 + x^4 + y^4 = z^4$ has no solution in positive integers, but Noam Elkies proved in 1987 that infinitely many solutions exist [see *Math. Comp.* **51** (1988), 825–835]. Find all integer solutions such that $0 \le w \le x \le y < z < 10^6$.
- **4.** $[M50]$ Prove that when $n$ is an integer, $n > 4$, the equation $w^n + x^n + y^n = z^n$ has no solution in positive integers $w, x, y, z$.

> *Exercise is the beste instrument in learnyng.*  
> — ROBERT RECORDE, *The Whetstone of Witte* (1557)

---

<!-- [Vol. 2 | Book Page xii | PDF Page 10] -->

## CONTENTS

| Section | Title | Page |
| :--- | :--- | ---: |
| **Chapter 3** | **Random Numbers** | **1** |
| 3.1. | Introduction | 1 |
| 3.2. | Generating Uniform Random Numbers | 10 |
| 3.2.1. | The Linear Congruential Method | 10 |
| 3.2.1.1. | Choice of modulus | 12 |
| 3.2.1.2. | Choice of multiplier | 16 |
| 3.2.1.3. | Potency | 23 |
| 3.2.2. | Other Methods | 26 |
| 3.3. | Statistical Tests | 41 |
| 3.3.1. | General Test Procedures for Studying Random Data | 41 |
| 3.3.2. | Empirical Tests | 61 |
| \*3.3.3. | Theoretical Tests | 80 |
| 3.3.4. | The Spectral Test | 93 |
| 3.4. | Other Types of Random Quantities | 119 |
| 3.4.1. | Numerical Distributions | 119 |
| 3.4.2. | Random Sampling and Shuffling | 142 |
| \*3.5. | What Is a Random Sequence? | 149 |
| 3.6. | Summary | 184 |
| **Chapter 4** | **Arithmetic** | **194** |
| 4.1. | Positional Number Systems | 195 |
| 4.2. | Floating Point Arithmetic | 214 |
| 4.2.1. | Single-Precision Calculations | 214 |
| 4.2.2. | Accuracy of Floating Point Arithmetic | 229 |
| \*4.2.3. | Double-Precision Calculations | 246 |
| 4.2.4. | Distribution of Floating Point Numbers | 253 |
| 4.3. | Multiple Precision Arithmetic | 265 |
| 4.3.1. | The Classical Algorithms | 265 |
| \*4.3.2. | Modular Arithmetic | 284 |
| \*4.3.3. | How Fast Can We Multiply? | 294 |
| 4.4. | Radix Conversion | 319 |
| 4.5. | Rational Arithmetic | 330 |
| 4.5.1. | Fractions | 330 |
| 4.5.2. | The Greatest Common Divisor | 333 |
| \*4.5.3. | Analysis of Euclid's Algorithm | 356 |
| 4.5.4. | Factoring into Primes | 379 |

<!-- [Vol. 2 | Book Page xiii | PDF Page 11] -->

| Section | Title | Page |
| :--- | :--- | ---: |
| 4.6. | Polynomial Arithmetic | 418 |
| 4.6.1. | Division of Polynomials | 420 |
| \*4.6.2. | Factorization of Polynomials | 439 |
| 4.6.3. | Evaluation of Powers | 461 |
| 4.6.4. | Evaluation of Polynomials | 485 |
| \*4.7. | Manipulation of Power Series | 525 |
| **Answers to Exercises** | | **538** |
| **Appendix A** | **Tables of Numerical Quantities** | **726** |
| 1. | Fundamental Constants (decimal) | 726 |
| 2. | Fundamental Constants (octal) | 727 |
| 3. | Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers | 728 |
| **Appendix B** | **Index to Notations** | **730** |
| **Index and Glossary** | | **735** |

---

<!-- [Vol. 2 | Book Page xiv | PDF Page 12] -->

![Anthropomorphic digits 1 through 9 by JMK and JSK.](../../assets/vol2/fig_00_numbers_illustration.png)
