<!-- [Vol. 1 | Book Page 193 | PDF Page 209] -->

### 1.4.2. Coroutines

Subroutines are special cases of more general program components, called *coroutines*. In contrast to the unsymmetric relationship between a main routine and a subroutine, there is complete symmetry between coroutines, which *call on each other*.

<!-- [Vol. 1 | Book Page 194 | PDF Page 210] -->

To understand the coroutine concept, let us consider another way of thinking about subroutines. The viewpoint adopted in the previous section was that a subroutine merely was an extension of the computer hardware, introduced to save lines of coding. This may be true, but another point of view is possible: We may consider the main program and the subroutine as a *team* of programs, each member of the team having a certain job to do. The main program, in the course of doing its job, will activate the subprogram; the subprogram will perform its own function and then activate the main program. We might stretch our imagination to believe that, from the subroutine's point of view, when it exits *it* is calling the *main* routine; the main routine continues to perform its duty, then “exits” to the subroutine. The subroutine acts, then calls the main routine again.

This somewhat far-fetched philosophy actually takes place with coroutines, for which it is impossible to distinguish which is a subroutine of the other. Suppose we have coroutines `A` and `B`; when programming `A`, we may think of `B` as our subroutine, but when programming `B`, we may think of `A` as our subroutine. That is, in coroutine `A`, the instruction “`JMP B`” is used to activate coroutine `B`. In coroutine `B` the instruction “`JMP A`” is used to activate coroutine `A` again. Whenever a coroutine is activated, it resumes execution of its program at the point where the action was last suspended.

The coroutines `A` and `B` might, for example, be two programs that play chess. We can combine them so that they will play against each other.

With `MIX`, such linkage between coroutines `A` and `B` is done by including the following four instructions in the program:

$$
\begin{array}{lll@{\qquad\qquad}lll}
\texttt{A} & \texttt{STJ} & \texttt{BX} & \texttt{B} & \texttt{STJ} & \texttt{AX} \\
\texttt{AX} & \texttt{JMP} & \texttt{A1} & \texttt{BX} & \texttt{JMP} & \texttt{B1}
\end{array}
\tag{1}
$$

This requires four machine cycles for transfer of control each way. Initially `AX` and `BX` are set to jump to the starting places of each coroutine, `A1` and `B1`. Suppose we start up coroutine `A` first, at location `A1`. When it executes “`JMP B`” from location `A2`, say, the instruction in location `B` stores $\text{rJ}$ in `AX`, which then says “`JMP A2+1`”. The instruction in `BX` gets us to location `B1`, and after coroutine `B` begins its execution, it will eventually get to an instruction “`JMP A`” in location `B2`, say. We store $\text{rJ}$ in `BX` and jump to location `A2+1`, continuing the execution of coroutine `A` until it again jumps to `B`, which stores J in `AX` and jumps to `B2+1`, etc.

The essential difference between routine-subroutine and coroutine-coroutine linkage, as can be seen by studying the example above, is that a subroutine is always initiated *at its beginning*, which is usually a fixed place; the main routine or a coroutine is always initiated *at the place following* where it last terminated.

Coroutines arise most naturally in practice when they are connected with algorithms for input and output. For example, suppose it is the duty of coroutine `A` to read cards and to perform some transformation on the input, reducing it to a sequence of items. Another coroutine, which we will call `B`, does further processing of these items, and prints the answers; `B` will periodically call for the successive input items found by `A`. Thus, coroutine `B` jumps to `A` whenever it

<!-- [Vol. 1 | Book Page 195 | PDF Page 211] -->

wants the next input item, and coroutine `A` jumps to `B` whenever an input item has been found. The reader may say, “Well, `B` is the main program and `A` is merely a *subroutine* for doing the input.” This, however, becomes less true when the process `A` is very complicated; indeed, we can imagine `A` as the main routine and `B` as a subroutine for doing the output, and the above description remains valid. The usefulness of the coroutine idea emerges midway between these two extremes, when both `A` and `B` are complicated and each one calls the other in numerous places. It is rather difficult to find short, simple examples of coroutines that illustrate the importance of the idea; the most useful coroutine applications are generally quite lengthy.

In order to study coroutines in action, let us consider a contrived example. Suppose we want to write a program that translates one code into another. The input code to be translated is a sequence of alphameric characters terminated by a period, such as

$$
\texttt{A2B5E3426FG0ZYW3210PQ89R.} \tag{2}
$$

This has been punched onto cards; blank columns appearing on these cards are to be ignored. The input is to be understood as follows, from left to right: If the next character is a digit $0, 1, \dots, 9$, say $n$, it indicates $(n + 1)$ repetitions of the following character, whether the following character is a digit or not. A nondigit simply denotes itself. The output of our program is to consist of the sequence indicated in this manner and separated into groups of three characters each, until a period appears; the last group may have fewer than three characters. For example, (2) should be translated by our program into

$$
\texttt{ABB BEE EEE E44 446 66F GZY W22 220 0PQ 999 999 999 R.} \tag{3}
$$

Note that `3426F` does not mean 3427 repetitions of the letter `F`; it means 4 fours and 3 sixes followed by `F`. If the input sequence is ‘`1.`’, the output is simply ‘`.`’, not ‘`..`’, because the first period terminates the output. Our program should punch the output onto cards, with sixteen groups of three on each card except possibly the last.

To accomplish this translation, we will write two coroutines and a subroutine. The subroutine, called `NEXTCHAR`, is designed to find nonblank characters of the input, and to put the next such character into register A:

$$
\begin{array}{rllll}
\textit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINE FOR CHARACTER INPUT}} \\
\textit{02} & \texttt{READER} & \texttt{EQU} & \texttt{16} & \text{Unit number of card reader} \\
\textit{03} & \texttt{INPUT} & \texttt{ORIG} & \texttt{*+16} & \text{Place for input cards} \\
\textit{04} & \texttt{NEXTCHAR} & \texttt{STJ} & \texttt{9F} & \text{Entrance to subroutine} \\
\textit{05} & & \texttt{JXNZ} & \texttt{3F} & \text{Initially } \text{rX} = 0 \\
\textit{06} & \texttt{1H} & \texttt{J6N} & \texttt{2F} & \text{Initially } \text{rI6} = 0 \\
\textit{07} & & \texttt{IN} & \texttt{INPUT(READER)} & \text{Read next card.} \\
\textit{08} & & \texttt{JBUS} & \texttt{*(READER)} & \text{Wait for completion.} \\
\textit{09} & & \texttt{ENN6} & \texttt{16} & \text{Let rI6 point to the first word.} \\
\textit{10} & \texttt{2H} & \texttt{LDX} & \texttt{INPUT+16,6} & \text{Get the next word of input.} \\
\textit{11} & & \texttt{INC6} & \texttt{1} & \text{Advance pointer.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 196 | PDF Page 212] -->

$$
\begin{array}{rllll}
\textit{12} & \texttt{3H} & \texttt{ENTA} & \texttt{0} & \\
\textit{13} & & \texttt{SLAX} & \texttt{1} & \text{Next character} \rightarrow \text{rA.} \\
\textit{14} & \texttt{9H} & \texttt{JANZ} & \texttt{*} & \text{Skip blanks.} \\
\textit{15} & & \texttt{JMP} & \texttt{NEXTCHAR+1} & \blacksquare
\end{array}
$$

This subroutine has the following characteristics:

$$
\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP NEXTCHAR}. \\
\text{Entry conditions:} &\quad \text{rX} = \text{characters yet to be used; rI6 points to next word, or} \\
&\quad \text{rI6} = 0 \text{ indicating that a new card must be read.} \\
\text{Exit conditions:} &\quad \text{rA} = \text{next nonblank character of input; rX and rI6 are set for} \\
&\quad \text{next entry to }\texttt{NEXTCHAR}.
\end{aligned}
$$

Our first coroutine, called `IN`, finds the characters of the input code with the proper replication. It begins initially at location `IN1`:

$$
\begin{array}{rllll}
\textit{16} & \texttt{*} & \multicolumn{3}{l}{\texttt{FIRST COROUTINE}} \\
\textit{17} & \texttt{2H} & \texttt{INCA} & \texttt{30} & \text{Nondigit found} \\
\textit{18} & & \texttt{JMP} & \texttt{OUT} & \text{Send it to }\texttt{OUT}\text{ coroutine.} \\
\textit{19} & \texttt{IN1} & \texttt{JMP} & \texttt{NEXTCHAR} & \text{Get character.} \\
\textit{20} & & \texttt{DECA} & \texttt{30} & \\
\textit{21} & & \texttt{JAN} & \texttt{2B} & \text{Is it a letter?} \\
\textit{22} & & \texttt{CMPA} & \texttt{=10=} & \\
\textit{23} & & \texttt{JGE} & \texttt{2B} & \text{Is it a special character?} \\
\textit{24} & & \texttt{STA} & \texttt{*+1(0:2)} & \text{Digit } n \text{ found} \\
\textit{25} & & \texttt{ENT5} & \texttt{*} & \text{rI5} \leftarrow n. \\
\textit{26} & & \texttt{JMP} & \texttt{NEXTCHAR} & \text{Get next character.} \\
\textit{27} & & \texttt{JMP} & \texttt{OUT} & \text{Send it to }\texttt{OUT}\text{ coroutine.} \\
\textit{28} & & \texttt{DEC5} & \texttt{1} & \text{Decrease } n \text{ by 1.} \\
\textit{29} & & \texttt{J5NN} & \texttt{*-2} & \text{Repeat if necessary.} \\
\textit{30} & & \texttt{JMP} & \texttt{IN1} & \text{Begin new cycle.}\quad\blacksquare
\end{array}
$$

(Recall that in `MIX`'s character code, the digits 0–9 have codes 30–39.) This coroutine has the following characteristics:

$$
\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP IN}. \\
\text{Exit conditions (when} & \\
\text{jumping to }\texttt{OUT}\text{):} &\quad \text{rA} = \text{next character of input with proper replication; rI4} \\
&\quad \text{unchanged from its value at entry.} \\
\text{Entry conditions} & \\
\text{(upon return):} &\quad \text{rA, rX, rI5, rI6 should be unchanged from their values} \\
&\quad \text{at the last exit.}
\end{aligned}
$$

The other coroutine, called `OUT`, puts the code into three-digit groups and punches the cards. It begins initially at `OUT1`:

$$
\begin{array}{rllll}
\textit{31} & \texttt{*} & \multicolumn{3}{l}{\texttt{SECOND COROUTINE}} \\
\textit{32} & & \texttt{ALF} & & \text{Constant used for blanking} \\
\textit{33} & \texttt{OUTPUT} & \texttt{ORIG} & \texttt{*+16} & \text{Buffer area for answers} \\
\textit{34} & \texttt{PUNCH} & \texttt{EQU} & \texttt{17} & \text{Unit number for card punch} \\
\textit{35} & \texttt{OUT1} & \texttt{ENT4} & \texttt{-16} & \text{Start new output card.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 197 | PDF Page 213] -->

$$
\begin{array}{rllll}
\textit{36} & & \texttt{ENT1} & \texttt{OUTPUT} & \\
\textit{37} & & \texttt{MOVE} & \texttt{-1,1(16)} & \text{Set output area to blanks.} \\
\textit{38} & \texttt{1H} & \texttt{JMP} & \texttt{IN} & \text{Get next translated character.} \\
\textit{39} & & \texttt{STA} & \texttt{OUTPUT+16,4(1:1)} & \text{Store it in the (1:1) field.} \\
\textit{40} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Is it “.”?} \\
\textit{41} & & \texttt{JE} & \texttt{9F} & \\
\textit{42} & & \texttt{JMP} & \texttt{IN} & \text{If not, get another character.} \\
\textit{43} & & \texttt{STA} & \texttt{OUTPUT+16,4(2:2)} & \text{Store it in the (2:2) field.} \\
\textit{44} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Is it “.”?} \\
\textit{45} & & \texttt{JE} & \texttt{9F} & \\
\textit{46} & & \texttt{JMP} & \texttt{IN} & \text{If not, get another character.} \\
\textit{47} & & \texttt{STA} & \texttt{OUTPUT+16,4(3:3)} & \text{Store it in the (3:3) field.} \\
\textit{48} & & \texttt{CMPA} & \texttt{PERIOD} & \text{Is it “.”?} \\
\textit{49} & & \texttt{JE} & \texttt{9F} & \\
\textit{50} & & \texttt{INC4} & \texttt{1} & \text{Move to next word in output buffer.} \\
\textit{51} & & \texttt{J4N} & \texttt{1B} & \text{End of card?} \\
\textit{52} & \texttt{9H} & \texttt{OUT} & \texttt{OUTPUT(PUNCH)} & \text{If so, punch it.} \\
\textit{53} & & \texttt{JBUS} & \texttt{*(PUNCH)} & \text{Wait for completion.} \\
\textit{54} & & \texttt{JNE} & \texttt{OUT1} & \text{Return for more, unless} \\
\textit{55} & & \texttt{HLT} & & \quad\text{“.” was sensed.} \\
\textit{56} & \texttt{PERIOD} & \texttt{ALF} & \texttt{␣␣␣␣.} & \blacksquare
\end{array}
$$

This coroutine has the following characteristics:

$$
\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP OUT}. \\
\text{Exit conditions (when} & \\
\text{jumping to }\texttt{IN}\text{):} &\quad \text{rA, rX, rI5, rI6 unchanged from their value at entry; rI1} \\
&\quad \text{possibly affected; previous character recorded in output.} \\
\text{Entry conditions} & \\
\text{(upon return):} &\quad \text{rA} = \text{next character of input with proper replication; rI4} \\
&\quad \text{unchanged from its value at the last exit.}
\end{aligned}
$$

To complete the program, we need to write the coroutine linkage (see (1)) and to provide the proper initialization. Initialization of coroutines tends to be a little tricky, although not really difficult.

$$
\begin{array}{rllll}
\textit{57} & \texttt{*} & \multicolumn{3}{l}{\texttt{INITIALIZATION AND LINKAGE}} \\
\textit{58} & \texttt{START} & \texttt{ENT6} & \texttt{0} & \text{Initialize rI6 for }\texttt{NEXTCHAR}. \\
\textit{59} & & \texttt{ENTX} & \texttt{0} & \text{Initialize rX for }\texttt{NEXTCHAR}. \\
\textit{60} & & \texttt{JMP} & \texttt{OUT1} & \text{Start with }\texttt{OUT}\text{ (see exercise 2).} \\
\textit{61} & \texttt{OUT} & \texttt{STJ} & \texttt{INX} & \text{Coroutine linkage} \\
\textit{62} & \texttt{OUTX} & \texttt{JMP} & \texttt{OUT1} & \\
\textit{63} & \texttt{IN} & \texttt{STJ} & \texttt{OUTX} & \\
\textit{64} & \texttt{INX} & \texttt{JMP} & \texttt{IN1} & \\
\textit{65} & & \texttt{END} & \texttt{START} & \blacksquare
\end{array}
$$

This completes the program. The reader should study it carefully, noting in particular how each coroutine can be written independently as though the other coroutine were its subroutine.

<!-- [Vol. 1 | Book Page 198 | PDF Page 214] -->

The entry and exit conditions for the `IN` and `OUT` coroutines mesh perfectly in the program above. In general, we would not be so fortunate, and the coroutine linkage would also include instructions for loading and storing appropriate registers. For example, if `OUT` would destroy the contents of register A, the coroutine linkage would become

$$
\begin{array}{llll}
\texttt{OUT} & \texttt{STJ} & \texttt{INX} & \\
& \texttt{STA} & \texttt{HOLDA} & \text{Store A when leaving }\texttt{IN}. \\
\texttt{OUTX} & \texttt{JMP} & \texttt{OUT1} & \\
\texttt{IN} & \texttt{STJ} & \texttt{OUTX} & \\
& \texttt{LDA} & \texttt{HOLDA} & \text{Restore A when leaving }\texttt{OUT}. \\
\texttt{INX} & \texttt{JMP} & \texttt{IN1} & \blacksquare
\end{array}
\tag{4}
$$

There is an important relation between coroutines and *multiple-pass algorithms*. For example, the translation process we have just described could have been done in two distinct passes: We could first have done just the `IN` coroutine, applying it to the entire input and writing each character with the proper amount of replication onto magnetic tape. After this was finished, we could rewind the tape and then do just the `OUT` coroutine, taking the characters from tape in groups of three. This would be called a “two-pass” process. (Intuitively, a “pass” denotes a complete scan of the input. This definition is not precise, and in many algorithms the number of passes taken is not at all clear; but the intuitive concept of “pass” is useful in spite of its vagueness.)

Figure 22(a) illustrates a four-pass process. Quite often we will find that the same process can be done in just one pass, as shown in part (b) of the figure, if we substitute four coroutines `A`, `B`, `C`, `D` for the respective passes `A`, `B`, `C`, `D`. Coroutine `A` will jump to `B` when pass `A` would have written an item of output on tape 1; coroutine `B` will jump to `A` when pass `B` would have read an item of input from tape 1, and `B` will jump to `C` when pass `B` would have written an item of output on tape 2; etc. UNIX users will recognize this as a “pipe,” denoted by “`PassA | PassB | PassC | PassD`”. The programs for Passes A, B, and C are sometimes referred to as “filters.”

Conversely, a process done by $n$ coroutines can often be transformed into an $n$-pass process. Due to this correspondence it is worthwhile to compare multipass algorithms with one-pass algorithms.

a) *Psychological difference*. A multipass algorithm is generally easier to create and to understand than a one-pass algorithm for the same problem. Breaking a process down into a sequence of small steps that happen one after the other is easier to comprehend than an involved process in which many transformations take place simultaneously.

Also, if a very large problem is being tackled and if many people are to co-operate in producing a computer program, a multipass algorithm provides a natural way to divide up the job.

These advantages of a multipass algorithm are present in coroutines as well, since each coroutine can be written essentially separate from the others, and the linkage makes an apparently multipass algorithm into a single-pass process.

<!-- [Vol. 1 | Book Page 199 | PDF Page 215] -->

![Fig. 22. Passes: (a) a four-pass algorithm, and (b) a one-pass algorithm.](../../assets/vol1/fig_01_22_passes_coroutines.png)

**Fig. 22.** Passes: (a) a four-pass algorithm, and (b) a one-pass algorithm.

b) *Time difference*. The time required to pack, write, read, and unpack the intermediate data that flows between passes (for example, the information on tapes in Fig. 22) is avoided in a one-pass algorithm. For this reason, a one-pass algorithm will be faster.

c) *Space difference*. The one-pass algorithm requires space to hold all the programs in memory simultaneously, while a multipass algorithm requires space for only one at a time. This requirement may affect the speed, even to a greater extent than indicated in statement (b). For example, many computers have a limited amount of “fast memory” and a larger amount of slower memory; if each pass just barely fits into the fast memory, the result will be considerably faster than if we use coroutines in a single pass (since the use of coroutines would presumably force most of the program to appear in the slower memory or to be repeatedly swapped in and out of fast memory).

Occasionally there is a need to design algorithms for several computer configurations at once, some of which have larger memory capacity than others. In such cases it is possible to write the program in terms of coroutines, and to let the memory size govern the number of passes: Load together as many coroutines as feasible, and supply input or output subroutines for the missing links.

Although this relationship between coroutines and passes is important, we should keep in mind that coroutine applications cannot always be split into multipass algorithms. If coroutine `B` gets input from `A` and also sends back crucial information to `A`, as in the example of chess play mentioned earlier, the sequence of actions can't be converted into pass `A` followed by pass `B`.

Conversely, it is clear that some multipass algorithms cannot be converted to coroutines. Some algorithms are inherently multipass; for example, the second pass may require cumulative information from the first pass (like the total

<!-- [Vol. 1 | Book Page 200 | PDF Page 216] -->

number of occurrences of a certain word in the input). There is an old joke worth noting in this regard:

> *Little old lady, riding a bus.* “Little boy, can you tell me how to get off at Pasadena Street?”
> *Little boy.* “Just watch me, and get off two stops before I do.”

(The joke is that the little boy gives a two-pass algorithm.)

So much for multipass algorithms. We will see further examples of coroutines in numerous places throughout this book, for example, as part of the buffering schemes in Section 1.4.4. Coroutines also play an important role in discrete system simulation; see Section 2.2.5. The important idea of *replicated coroutines* is discussed in Chapter 8, and some interesting applications of this idea may be found in Chapter 10.

### EXERCISES

**1.** $[10]$ Explain why short, simple examples of coroutines are hard for the author of a textbook to find.

► **2.** $[20]$ The program in the text starts up the `OUT` coroutine first. What would happen if `IN` were the first to be executed — that is, if line 60 were changed from “`JMP OUT1`” to “`JMP IN1`”?

**3.** $[20]$ True or false: The three “`CMPA PERIOD`” instructions within `OUT` may all be omitted, and the program would still work. (Look carefully.)

**4.** $[20]$ Show how coroutine linkage analogous to (1) can be given for real-life computers you are familiar with.

**5.** $[15]$ Suppose both coroutines `IN` and `OUT` want the contents of register A to remain untouched between exit and entry; in other words, assume that wherever the instruction “`JMP IN`” occurs within `OUT`, the contents of register A are to be unchanged when control returns to the next line, and make a similar assumption about “`JMP OUT`” within `IN`. What coroutine linkage is needed? (Compare with (4).)

► **6.** $[22]$ Give coroutine linkage analogous to (1) for the case of *three* coroutines, `A`, `B`, and `C`, each of which can jump to either of the other two. (Whenever a coroutine is activated, it begins where it last left off.)

► **7.** $[30]$ Write a `MIX` program that *reverses* the translation done by the program in the text; that is, your program should convert cards punched like (3) into cards punched like (2). The output should be as short a string of characters as possible, so that the zero before the `Z` in (2) would not really be produced from (3).
