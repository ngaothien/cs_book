<!-- [Vol. 1 | Book Page 144 | PDF Page 160] -->

### 1.3.2. The MIX Assembly Language

A symbolic language is used to make `MIX` programs considerably easier to read and to write, and to save the programmer from worrying about tedious clerical details that often lead to unnecessary errors. This language, `MIXAL` ("`MIX` Assembly Language"), is an extension of the notation used for instructions in the previous section. Its main features are the optional use of alphabetic names to stand for numbers, and a location field to associate names with memory locations.

<!-- [Vol. 1 | Book Page 145 | PDF Page 161] -->

`MIXAL` can readily be comprehended if we consider first a simple example. The following code is part of a larger program; it is a subroutine to find the maximum of $n$ elements $X[1], \dots, X[n]$, according to Algorithm 1.2.10M.

**Program M** (*Find the maximum*). Register assignments: $\text{rA} \equiv m$, $\text{rI1} \equiv n$, $\text{rI2} \equiv j$, $\text{rI3} \equiv k$, $X[i] \equiv \texttt{CONTENTS(X} + i\texttt{)}$.

$$\begin{array}{r|c|c|c|c|c|clllcl}
\multicolumn{6}{c}{\text{Assembled instructions}} & \text{Line no.} & \texttt{LOC} & \texttt{OP} & \texttt{ADDRESS} & \text{Times} & \multicolumn{1}{c}{\text{Remarks}} \\[2pt]
\multicolumn{6}{c}{} & \mathit{01} & \texttt{X} & \texttt{EQU} & \texttt{1000} & & \\
\multicolumn{6}{c}{} & \mathit{02} & & \texttt{ORIG} & \texttt{3000} & & \\
\cline{2-6}
\texttt{3000:} & \texttt{+} & \texttt{3009} & \texttt{0} & \texttt{2} & \texttt{32} & \mathit{03} & \texttt{MAXIMUM} & \texttt{STJ} & \texttt{EXIT} & 1 & \text{Subroutine linkage} \\
\cline{2-6}
\texttt{3001:} & \texttt{+} & \texttt{0} & \texttt{1} & \texttt{2} & \texttt{51} & \mathit{04} & \texttt{INIT} & \texttt{ENT3} & \texttt{0,1} & 1 & \underline{\text{M1. Initialize.}}\ k \leftarrow n. \\
\cline{2-6}
\texttt{3002:} & \texttt{+} & \texttt{3005} & \texttt{0} & \texttt{0} & \texttt{39} & \mathit{05} & & \texttt{JMP} & \texttt{CHANGEM} & 1 & j \leftarrow n,\ m \leftarrow X[n],\ k \leftarrow n - 1. \\
\cline{2-6}
\texttt{3003:} & \texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{56} & \mathit{06} & \texttt{LOOP} & \texttt{CMPA} & \texttt{X,3} & n - 1 & \underline{\text{M3. Compare.}} \\
\cline{2-6}
\texttt{3004:} & \texttt{+} & \texttt{3007} & \texttt{0} & \texttt{7} & \texttt{39} & \mathit{07} & & \texttt{JGE} & \texttt{*+3} & n - 1 & \text{To M5 if } m \ge X[k]. \\
\cline{2-6}
\texttt{3005:} & \texttt{+} & \texttt{0} & \texttt{3} & \texttt{2} & \texttt{50} & \mathit{08} & \texttt{CHANGEM} & \texttt{ENT2} & \texttt{0,3} & A + 1 & \underline{\text{M4. Change $m$.}}\ j \leftarrow k. \\
\cline{2-6}
\texttt{3006:} & \texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{08} & \mathit{09} & & \texttt{LDA} & \texttt{X,3} & A + 1 & m \leftarrow X[k]. \\
\cline{2-6}
\texttt{3007:} & \texttt{+} & \texttt{1} & \texttt{0} & \texttt{1} & \texttt{51} & \mathit{10} & & \texttt{DEC3} & \texttt{1} & n & \underline{\text{M5. Decrease $k$.}} \\
\cline{2-6}
\texttt{3008:} & \texttt{+} & \texttt{3003} & \texttt{0} & \texttt{2} & \texttt{43} & \mathit{11} & & \texttt{J3P} & \texttt{LOOP} & n & \underline{\text{M2. All tested?}}\ \text{To M3 if } k > 0. \\
\cline{2-6}
\texttt{3009:} & \texttt{+} & \texttt{3009} & \texttt{0} & \texttt{0} & \texttt{39} & \mathit{12} & \texttt{EXIT} & \texttt{JMP} & \texttt{*} & 1 & \text{Return to main program.} \quad \blacksquare \\
\cline{2-6}
\end{array}$$

This program is an example of several things simultaneously:

- a) The columns headed "`LOC OP ADDRESS`" are of principal interest; they contain a program in the `MIXAL` symbolic machine language, and we shall explain the details of this program below.
- b) The column headed "Assembled instructions" shows the actual numeric machine language that corresponds to the `MIXAL` program. `MIXAL` has been designed so that any `MIXAL` program can easily be translated into numeric machine language; the translation is usually carried out by another computer program called an *assembly program* or *assembler*. Thus, programmers may do all of their machine language programming in `MIXAL`, never bothering to determine the equivalent numeric codes by hand. Virtually all `MIX` programs in this book are written in `MIXAL`.
- c) The column headed "Line no." is not an essential part of the `MIXAL` program; it is merely included with `MIXAL` examples in this book so that we can readily refer to parts of the program.
- d) The column headed "Remarks" gives explanatory information about the program, and it is cross-referenced to the steps of Algorithm 1.2.10M. The reader should compare that algorithm (page 96) with the program above. Notice that a little "programmer's license" was used during the transcription into `MIX` code; for example, step M2 has been put last. The "register assignments" stated at the beginning of Program M show what components of `MIX` correspond to the variables in the algorithm.
- e) The column headed "Times" will be instructive in many of the `MIX` programs we will be studying in this book; it represents the *profile*, the number of times the instruction on that line will be executed during the course of the program. Thus,

<!-- [Vol. 1 | Book Page 146 | PDF Page 162] -->

line 06 will be performed $n - 1$ times, etc. From this information we can determine the length of time required to perform the subroutine; it is $(5 + 5n + 3A)u$, where $A$ is the quantity that was carefully analyzed in Section 1.2.10.

Now let's discuss the `MIXAL` part of Program M. Line 01,

$$\texttt{X EQU 1000}\,,$$

says that symbol `X` is to be *equivalent* to the number $1000$. The effect of this may be seen on line 06, where the numeric equivalent of the instruction "`CMPA X,3`" appears as

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{56} \\
\hline
\end{array}\,,$$

that is, "`CMPA 1000,3`".

Line 02 says that the locations for succeeding lines should be chosen sequentially, originating with $3000$. Therefore the symbol `MAXIMUM` that appears in the `LOC` field of line 03 becomes equivalent to the number $3000$, `INIT` is equivalent to $3001$, `LOOP` is equivalent to $3003$, etc.

On lines 03 through 12 the `OP` field contains the symbolic names of `MIX` instructions: `STJ`, `ENT3`, etc. But the symbolic names `EQU` and `ORIG`, which appear in the `OP` column of lines 01 and 02, are somewhat different; `EQU` and `ORIG` are called *pseudo-operations*, because they are operators of `MIXAL` but not of `MIX`. Pseudo-operations provide special information about a symbolic program, without being instructions of the program itself. Thus the line

$$\texttt{X EQU 1000}$$

only talks *about* Program M, it does not signify that any variable is to be set equal to $1000$ when the program is run. Notice that no instructions are assembled for lines 01 and 02.

Line 03 is a "store J" instruction that stores the contents of register J into the `(0:2)` field of location `EXIT`. In other words, it stores rJ into the address part of the instruction found on line 12.

As mentioned earlier, Program M is intended to be part of a larger program; elsewhere the sequence

$$\begin{array}{ll}
\texttt{ENT1} & \texttt{100} \\
\texttt{JMP} & \texttt{MAXIMUM} \\
\texttt{STA} & \texttt{MAX}
\end{array}$$

would, for example, jump to Program M with $n$ set to $100$. Program M would then find the largest of the elements $X[1], \dots, X[100]$ and would return to the instruction "`STA MAX`" with the maximum value in rA and with its position, $j$, in rI2. (See exercise 3.)

Line 05 jumps the control to line 08. Lines 04, 05, 06 need no further explanation. Line 07 introduces a new notation: An asterisk (read "self") refers to the location of the line on which it appears; "`*+3`" ("self plus three") therefore refers to three locations past the current line. Since line 07 is an instruction that corresponds to location $3004$, the "`*+3`" appearing there refers to location $3007$.

The rest of the symbolic code is self-explanatory. Notice the appearance of an asterisk again on line 12 (see exercise 2).

<!-- [Vol. 1 | Book Page 147 | PDF Page 163] -->

Our next example introduces a few more features of the assembly language. The object is to compute and print a table of the first $500$ prime numbers, with $10$ columns of $50$ numbers each. The table should appear as follows on the line printer:

```text
FIRST FIVE HUNDRED PRIMES
      0002 0233 0547 0877 1229 1597 1993 2371 2749 3187
      0003 0239 0557 0881 1231 1601 1997 2377 2753 3191
      0005 0241 0563 0883 1237 1607 1999 2381 2767 3203
      0007 0251 0569 0887 1249 1609 2003 2383 2777 3209
      0011 0257 0571 0907 1259 1613 2011 2389 2789 3217
        ⋮                                             ⋮
      0229 0541 0863 1223 1583 1987 2357 2741 3181 3571
```

We will use the following method.

**Algorithm P** (*Print table of 500 primes*). This algorithm has two distinct parts: Steps P1–P8 prepare an internal table of $500$ primes, and steps P9–P11 print the answer in the form shown above. The latter part of the program uses two "buffers," in which line images are formed; while one buffer is being printed, the other is being filled.

- **P1.** [Start table.] Set $\texttt{PRIME[1]} \leftarrow 2$, $\texttt{N} \leftarrow 3$, $\texttt{J} \leftarrow 1$. (In this program, `N` runs through the odd numbers that are candidates for primes; `J` keeps track of how many primes have been found so far.)
- **P2.** [`N` is prime.] Set $\texttt{J} \leftarrow \texttt{J} + 1$, $\texttt{PRIME[J]} \leftarrow \texttt{N}$.
- **P3.** [500 found?] If $\texttt{J} = 500$, go to step P9.
- **P4.** [Advance `N`.] Set $\texttt{N} \leftarrow \texttt{N} + 2$.
- **P5.** [$\texttt{K} \leftarrow 2$.] Set $\texttt{K} \leftarrow 2$. ($\texttt{PRIME[K]}$ will run through the possible prime divisors of `N`.)
- **P6.** [$\texttt{PRIME[K]}\backslash\texttt{N}$?] Divide `N` by $\texttt{PRIME[K]}$; let `Q` be the quotient and `R` the remainder. If $\texttt{R} = 0$ (hence `N` is not prime), go to P4.
- **P7.** [$\texttt{PRIME[K]}$ large?] If $\texttt{Q} \le \texttt{PRIME[K]}$, go to P2. (In such a case, `N` must be prime; the proof of this fact is interesting and a little unusual — see exercise 6.)
- **P8.** [Advance `K`.] Increase `K` by $1$, and go to P6.
- **P9.** [Print title.] Now we are ready to print the table. Advance the printer to the next page. Set $\texttt{BUFFER[0]}$ to the title line and print this line. Set $\texttt{B} \leftarrow 1$, $\texttt{M} \leftarrow 1$.
- **P10.** [Set up line.] Put $\texttt{PRIME[M]}$, $\texttt{PRIME[50} + \texttt{M]}$, $\dots$, $\texttt{PRIME[450} + \texttt{M]}$ into $\texttt{BUFFER[B]}$ in the proper format.
- **P11.** [Print line.] Print $\texttt{BUFFER[B]}$; set $\texttt{B} \leftarrow 1 - \texttt{B}$ (thereby switching to the other buffer); and increase `M` by $1$. If $\texttt{M} \le 50$, return to P10; otherwise the algorithm terminates. $\blacksquare$

<!-- [Vol. 1 | Book Page 148 | PDF Page 164] -->

![Fig. 14. Algorithm P.](../../assets/vol1/fig_01_14_algorithm_p.png)

**Program P** (*Print table of 500 primes*). This program has deliberately been written in a slightly clumsy fashion in order to illustrate most of the features of `MIXAL` in a single program. $\text{rI1} \equiv \texttt{J} - 500$; $\text{rI2} \equiv \texttt{N}$; $\text{rI3} \equiv \texttt{K}$; $\text{rI4}$ indicates `B`; $\text{rI5}$ is `M` plus multiples of $50$.

$$\begin{array}{cllll}
\mathit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{EXAMPLE PROGRAM ... TABLE OF PRIMES}} \\
\mathit{02} & \texttt{*} & & & \\
\mathit{03} & \texttt{L} & \texttt{EQU} & \texttt{500} & \text{The number of primes to find} \\
\mathit{04} & \texttt{PRINTER} & \texttt{EQU} & \texttt{18} & \text{Unit number of the line printer} \\
\mathit{05} & \texttt{PRIME} & \texttt{EQU} & \texttt{-1} & \text{Memory area for table of primes} \\
\mathit{06} & \texttt{BUF0} & \texttt{EQU} & \texttt{2000} & \text{Memory area for } \texttt{BUFFER[0]} \\
\mathit{07} & \texttt{BUF1} & \texttt{EQU} & \texttt{BUF0+25} & \text{Memory area for } \texttt{BUFFER[1]} \\
\mathit{08} & & \texttt{ORIG} & \texttt{3000} & \\
\mathit{09} & \texttt{START} & \texttt{IOC} & \texttt{0(PRINTER)} & \text{Skip to new page.} \\
\mathit{10} & & \texttt{LD1} & \texttt{=1-L=} & \underline{\text{P1. Start table.}}\ \texttt{J} \leftarrow 1. \\
\mathit{11} & & \texttt{LD2} & \texttt{=3=} & \quad \texttt{N} \leftarrow 3. \\
\mathit{12} & \texttt{2H} & \texttt{INC1} & \texttt{1} & \underline{\text{P2. }\texttt{N}\text{ is prime.}}\ \texttt{J} \leftarrow \texttt{J} + 1. \\
\mathit{13} & & \texttt{ST2} & \texttt{PRIME+L,1} & \quad \texttt{PRIME[J]} \leftarrow \texttt{N}. \\
\mathit{14} & & \texttt{J1Z} & \texttt{2F} & \underline{\text{P3. 500 found?}} \\
\mathit{15} & \texttt{4H} & \texttt{INC2} & \texttt{2} & \underline{\text{P4. Advance }\texttt{N}\text{.}} \\
\mathit{16} & & \texttt{ENT3} & \texttt{2} & \underline{\text{P5. }\texttt{K} \leftarrow 2\text{.}} \\
\mathit{17} & \texttt{6H} & \texttt{ENTA} & \texttt{0} & \underline{\text{P6. }\texttt{PRIME[K]}\backslash\texttt{N}\text{?}} \\
\mathit{18} & & \texttt{ENTX} & \texttt{0,2} & \quad \text{rAX} \leftarrow \texttt{N}. \\
\mathit{19} & & \texttt{DIV} & \texttt{PRIME,3} & \quad \text{rA} \leftarrow \texttt{Q},\ \text{rX} \leftarrow \texttt{R}. \\
\mathit{20} & & \texttt{JXZ} & \texttt{4B} & \quad \text{To P4 if } \texttt{R} = 0. \\
\mathit{21} & & \texttt{CMPA} & \texttt{PRIME,3} & \underline{\text{P7. }\texttt{PRIME[K]}\text{ large?}} \\
\mathit{22} & & \texttt{INC3} & \texttt{1} & \underline{\text{P8. Advance }\texttt{K}\text{.}} \\
\mathit{23} & & \texttt{JG} & \texttt{6B} & \quad \text{To P6 if } \texttt{Q} > \texttt{PRIME[K]}. \\
\mathit{24} & & \texttt{JMP} & \texttt{2B} & \quad \text{Otherwise } \texttt{N} \text{ is prime.}
\end{array}$$

<!-- [Vol. 1 | Book Page 149 | PDF Page 165] -->

$$\begin{array}{cllll}
\mathit{25} & \texttt{2H} & \texttt{OUT} & \texttt{TITLE(PRINTER)} & \underline{\text{P9. Print title.}} \\
\mathit{26} & & \texttt{ENT4} & \texttt{BUF1+10} & \quad \text{Set } \texttt{B} \leftarrow 1. \\
\mathit{27} & & \texttt{ENT5} & \texttt{-50} & \quad \text{Set } \texttt{M} \leftarrow 0. \\
\mathit{28} & \texttt{2H} & \texttt{INC5} & \texttt{L+1} & \quad \text{Advance } \texttt{M}. \\
\mathit{29} & \texttt{4H} & \texttt{LDA} & \texttt{PRIME,5} & \underline{\text{P10. Set up line.}}\ \text{(Right to left)} \\
\mathit{30} & & \texttt{CHAR} & & \quad \text{Convert } \texttt{PRIME[M]} \text{ to decimal.} \\
\mathit{31} & & \texttt{STX} & \texttt{0,4(1:4)} & \\
\mathit{32} & & \texttt{DEC4} & \texttt{1} & \\
\mathit{33} & & \texttt{DEC5} & \texttt{50} & \quad \text{(rI5 goes down by 50 until} \\
\mathit{34} & & \texttt{J5P} & \texttt{4B} & \quad \quad \text{it becomes nonpositive)} \\
\mathit{35} & & \texttt{OUT} & \texttt{0,4(PRINTER)} & \underline{\text{P11. Print line.}} \\
\mathit{36} & & \texttt{LD4} & \texttt{24,4} & \quad \text{Switch buffers.} \\
\mathit{37} & & \texttt{J5N} & \texttt{2B} & \quad \text{If } \text{rI5} = 0\text{, we are done.} \\
\mathit{38} & & \texttt{HLT} & & \\
\mathit{39} & \texttt{*} & \multicolumn{3}{l}{\texttt{INITIAL CONTENTS OF TABLES AND BUFFERS}} \\
\mathit{40} & & \texttt{ORIG} & \texttt{PRIME+1} & \\
\mathit{41} & & \texttt{CON} & \texttt{2} & \text{The first prime is 2.} \\
\mathit{42} & & \texttt{ORIG} & \texttt{BUF0-5} & \\
\mathit{43} & \texttt{TITLE} & \texttt{ALF} & \texttt{FIRST} & \text{Alphabetic information for} \\
\mathit{44} & & \texttt{ALF} & \texttt{\ FIVE} & \quad \text{title line} \\
\mathit{45} & & \texttt{ALF} & \texttt{\ HUND} & \\
\mathit{46} & & \texttt{ALF} & \texttt{RED P} & \\
\mathit{47} & & \texttt{ALF} & \texttt{RIMES} & \\
\mathit{48} & & \texttt{ORIG} & \texttt{BUF0+24} & \\
\mathit{49} & & \texttt{CON} & \texttt{BUF1+10} & \text{Each buffer refers to the other.} \\
\mathit{50} & & \texttt{ORIG} & \texttt{BUF1+24} & \\
\mathit{51} & & \texttt{CON} & \texttt{BUF0+10} & \\
\mathit{52} & & \texttt{END} & \texttt{START} & \text{End of routine.} \quad \blacksquare
\end{array}$$

The following points of interest should be noted about this program:

1. Lines 01, 02, and 39 begin with an asterisk: This signifies a "comment" line that is merely explanatory, having no actual effect on the assembled program.

2. As in Program M, the pseudo-operation `EQU` in line 03 sets the equivalent of a symbol; in this case, the equivalent of `L` is set to $500$. (In the program of lines 10–24, `L` represents the number of primes to be computed.) Notice that in line 05 the symbol `PRIME` gets a *negative* equivalent; the equivalent of a symbol may be any signed five-byte number. In line 07 the equivalent of `BUF1` is calculated as `BUF0+25`, namely $2025$. `MIXAL` provides a limited amount of arithmetic on numbers; another example appears on line 13, where the value of `PRIME+L` (in this case, $499$) is calculated by the assembly program.

3. The symbol `PRINTER` has been used in the F-part on lines 25 and 35. The F-part, which is always enclosed in parentheses, may be numeric or symbolic, just as the other portions of the `ADDRESS` field are. Line 31 illustrates the partial field specification "`(1:4)`", using a colon.

4. `MIXAL` provides several ways to specify non-instruction words. Line 41 uses the pseudo-operation `CON` to specify an ordinary constant, "`2`"; the result

<!-- [Vol. 1 | Book Page 150 | PDF Page 166] -->

of line 41 is to assemble the word

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{2} \\
\hline
\end{array}\,.$$

Line 49 shows a slightly more complicated constant, "`BUF1+10`", which assembles as the word

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{2035} \\
\hline
\end{array}\,.$$

A constant may be enclosed in equal signs, in which case we call it a *literal constant* (see lines 10 and 11). The assembler automatically creates internal names and inserts "`CON`" lines for literal constants. For example, lines 10 and 11 of Program P are effectively changed to

$$\begin{array}{clll}
\mathit{10} & \phantom{\texttt{START}} & \texttt{LD1} & \text{con1} \\
\mathit{11} & & \texttt{LD2} & \text{con2}
\end{array}$$

and then at the end of the program, between lines 51 and 52, the lines

$$\begin{array}{clll}
\mathit{51a} & \text{con1} & \texttt{CON} & \texttt{1-L} \\
\mathit{51b} & \text{con2} & \texttt{CON} & \texttt{3}
\end{array}$$

are effectively inserted as part of the assembly procedure. Line 51a will assemble into the word

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{-} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{499} \\
\hline
\end{array}\,.$$

The use of literal constants is a decided convenience, because it means that programmers do not have to invent symbolic names for trivial constants, nor do they have to remember to insert constants at the end of each program. Programmers can keep their minds on the central problems and not worry about such routine details. (However, the literal constants in Program P aren't especially good examples, because we would have had a slightly better program if we had replaced lines 10 and 11 by the more efficient commands "`ENT1 1-L`" and "`ENT2 3`".)

5. A good assembly language should mimic the way a programmer *thinks* about machine programs. One example of this philosophy is the use of literal constants, as we have just mentioned; another example is the use of "`*`", which was explained in Program M. A third example is the idea of *local symbols* such as the symbol `2H`, which appears in the location field of lines 12, 25, and 28.

Local symbols are special symbols whose equivalents can be *redefined* as many times as desired. A global symbol like `PRIME` has but one significance throughout a program, and if it were to appear in the location field of more than one line an error would be indicated by the assembler. But local symbols have a different nature; we write, for example, `2H` ("2 here") in the location field, and `2F` ("2 forward") or `2B` ("2 backward") in the address field of a `MIXAL` line:

> `2B` means the closest *previous* location `2H`;
> `2F` means the closest *following* location `2H`.

<!-- [Vol. 1 | Book Page 151 | PDF Page 167] -->

Thus the "`2F`" in line 14 refers to line 25; the "`2B`" in line 24 refers back to line 12; and the "`2B`" in line 37 refers to line 28. An address of `2F` or `2B` never refers to its *own* line; for example, the three lines of `MIXAL` code

$$\begin{array}{lll}
\texttt{2H} & \texttt{EQU} & \texttt{10} \\
\texttt{2H} & \texttt{MOVE} & \texttt{2F(2B)} \\
\texttt{2H} & \texttt{EQU} & \texttt{2B-3}
\end{array}$$

are virtually equivalent to the single line

$$\texttt{MOVE *-3(10)}\,.$$

The symbols `2F` and `2B` should never be used in the location field; the symbol `2H` should never be used in the address field. There are ten local symbols, which can be obtained by replacing "`2`" in these examples by any digit from `0` to `9`.

The idea of local symbols was introduced by M. E. Conway in 1958, in connection with an assembly program for the UNIVAC I. Local symbols relieve programmers from the necessity of choosing symbolic names for every address, when all they want to do is refer to an instruction a few lines away. There often is no appropriate name for nearby locations, so programmers have tended to introduce meaningless symbols like `X1`, `X2`, `X3`, etc., with the potential danger of duplication. Local symbols are therefore quite useful and natural in an assembly language.

6. The address part of lines 30 and 38 is blank. This means that the assembled address will be zero. We could have left the address blank in line 17 as well, but the program would have been less readable without the redundant `0`.

7. Lines 43–47 use the "`ALF`" operation, which creates a five-byte constant in `MIX` alphameric character code. For example, line 45 causes the word

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{00} & \texttt{08} & \texttt{24} & \texttt{15} & \texttt{04} \\
\hline
\end{array}$$

to be assembled, representing "`␣HUND`" — part of the title line in Program P's output.

*All locations whose contents are not specified in the `MIXAL` program are ordinarily set to zero* (except the locations that are used by the loading routine, usually $3700$–$3999$). Thus there is no need to set the other words of the title line to blanks, after line 47.

8. Arithmetic may be used together with `ORIG`: See lines 40, 42, and 48.

9. The last line of a complete `MIXAL` program always has the `OP`-code "`END`". The address on this line is the location at which the program is to begin, once it has been loaded into memory.

10. As a final note about Program P, we can observe that the instructions have been organized so that index registers are counted towards zero, and tested against zero, whenever possible. For example, the quantity $\texttt{J}-500$, not `J`, is kept in rI1. Lines 26–34 are particularly noteworthy, although perhaps a bit tricky.

<!-- [Vol. 1 | Book Page 152 | PDF Page 168] -->

![Fig. 15. The first lines of Program P punched onto cards, or typed on a terminal.](../../assets/vol1/fig_01_15_program_p_cards.png)

It may be of interest to note a few of the statistics observed when Program P was actually run. The division instruction in line 19 was executed $9538$ times; the time to perform lines 10–24 was $182144u$.

`MIXAL` programs can be punched onto cards or typed on a computer terminal, as shown in Fig. 15. The following format is used in the case of punched cards:

$$\begin{array}{ll}
\text{Columns 1–10} & \texttt{LOC}\text{ (location) field;} \\
\text{Columns 12–15} & \texttt{OP}\text{ field;} \\
\text{Columns 17–80} & \texttt{ADDRESS}\text{ field and optional remarks;} \\
\text{Columns 11, 16} & \text{blank.}
\end{array}$$

However, if column 1 contains an asterisk, the entire card is treated as a comment. The `ADDRESS` field ends with the first blank column following column 16; any explanatory information may be punched to the right of this first blank column with no effect on the assembled program. (*Exception:* When the `OP` field is `ALF`, the remarks always start in column 22.)

When the input comes from a terminal, a less restrictive format is used: The `LOC` field ends with the first blank space, while the `OP` and `ADDRESS` fields (if present) begin with a nonblank character and continue to the next blank; the special `OP`-code `ALF` is, however, followed either by two blank spaces and five characters of alphameric data, or by a single blank space and five alphameric

<!-- [Vol. 1 | Book Page 153 | PDF Page 169] -->

characters, the first of which is nonblank. The remainder of each line contains optional remarks.

The `MIX` assembly program accepts input files prepared in this manner and converts them to machine language programs in loadable form. Under favorable circumstances the reader will have access to a `MIX` assembler and `MIX` simulator, on which various exercises in this book can be worked out.

Now we have seen what can be done in `MIXAL`. We conclude this section by describing the rules more carefully, and in particular we shall observe what is *not* allowed in `MIXAL`. The following comparatively few rules define the language.

1. A *symbol* is a string of one to ten letters and/or digits, containing at least one letter. *Examples:* `PRIME`, `TEMP`, `20BY20`. The special symbols $d\texttt{H}$, $d\texttt{F}$, and $d\texttt{B}$, where $d$ is a single digit, will for the purposes of this definition be replaced by other unique symbols according to the "local symbol" convention described earlier.

2. A *number* is a string of one to ten digits. *Example:* `00052`.

3. Each appearance of a symbol in a `MIXAL` program is said to be either a "defined symbol" or a "future reference." A *defined symbol* is a symbol that has appeared in the `LOC` field of a preceding line of this `MIXAL` program. A *future reference* is a symbol that has not yet been defined in this way.

4. An *atomic expression* is either
- a) a number, or
- b) a defined symbol (denoting the numerical equivalent of that symbol, see rule 13), or
- c) an asterisk (denoting the value of $\circledast$; see rules 10 and 11).

5. An *expression* is either
- a) an atomic expression, or
- b) a plus or minus sign followed by an atomic expression, or
- c) an expression followed by a binary operation followed by an atomic expression.

The six admissible binary operations are `+`, `-`, `*`, `/`, `//`, and `:`. They are defined on numeric `MIX` words as follows:

$$\begin{array}{ll}
\texttt{C = A+B} & \texttt{LDA AA; ADD BB; STA CC.} \\
\texttt{C = A-B} & \texttt{LDA AA; SUB BB; STA CC.} \\
\texttt{C = A*B} & \texttt{LDA AA; MUL BB; STX CC.} \\
\texttt{C = A/B} & \texttt{LDA AA; SRAX 5; DIV BB; STA CC.} \\
\texttt{C = A//B} & \texttt{LDA AA; ENTX 0; DIV BB; STA CC.} \\
\texttt{C = A:B} & \texttt{LDA AA; MUL =8=; SLAX 5; ADD BB; STA CC.}
\end{array}$$

Here `AA`, `BB`, and `CC` denote locations containing the respective values of the symbols `A`, `B`, and `C`. Operations within an expression are carried out from left

<!-- [Vol. 1 | Book Page 154 | PDF Page 170] -->

to right. *Examples:*

$$\begin{array}{ll}
\texttt{-1+5} & \text{equals } 4. \\
\texttt{-1+5*20/6} & \text{equals } \texttt{4*20/6}\text{ equals } \texttt{80/6}\text{ equals } 13\text{ (going from left to right).} \\
\texttt{1//3} & \text{equals a }\texttt{MIX}\text{ word whose value is approximately } b^5/3\text{ where} \\
& b\text{ is the byte size; that is, a word representing the fraction }\frac{1}{3} \\
& \text{with radix point at the left.} \\
\texttt{1:3} & \text{equals } 11\text{ (usually used in partial field specification).} \\
\texttt{*-3} & \text{equals }\circledast\text{ minus three.} \\
\texttt{***} & \text{equals }\circledast\text{ times }\circledast.
\end{array}$$

6. An *A-part* (which is used to describe the address field of a `MIX` instruction) is either
- a) vacuous (denoting the value zero), or
- b) an expression, or
- c) a future reference (denoting the eventual equivalent of the symbol; see rule 13), or
- d) a literal constant (denoting a reference to an internally created symbol; see rule 12).

7. An *index part* (which is used to describe the index field of a `MIX` instruction) is either
- a) vacuous (denoting the value zero), or
- b) a comma followed by an expression (denoting the value of that expression).

8. An *F-part*, which is used to describe the F-field of a `MIX` instruction, is either
- a) vacuous (denoting the normal F-setting, based on the `OP` field as shown in Table 1.3.1–1), or
- b) a left parenthesis followed by an expression followed by a right parenthesis (denoting the value of the expression).

9. A *W-value* (which is used to describe a *full-word* `MIX` constant) is either
- a) an expression followed by an F-part (in which case a vacuous F-part denotes `(0:5)`), or
- b) a W-value followed by a comma followed by a W-value of the form (a).

A W-value denotes the value of a numeric `MIX` word determined as follows: Let the W-value have the form "$\texttt{E}_1(\texttt{F}_1),\texttt{E}_2(\texttt{F}_2),\dots,\texttt{E}_n(\texttt{F}_n)$", where $n \ge 1$, the $\texttt{E}$'s are expressions, and the $\texttt{F}$'s are fields. The desired result is the final value that would appear in memory location `WVAL` if the following hypothetical program were executed:

$$\texttt{STZ WVAL; LDA C}_1\texttt{; STA WVAL(F}_1\texttt{); }\dots\texttt{; LDA C}_n\texttt{; STA WVAL(F}_n\texttt{).}$$

<!-- [Vol. 1 | Book Page 155 | PDF Page 171] -->

Here $\texttt{C}_1, \dots, \texttt{C}_n$ denote locations containing the values of expressions $\texttt{E}_1, \dots, \texttt{E}_n$. Each $\texttt{F}_i$ must have the form $8\texttt{L}_i + \texttt{R}_i$ where $0 \le \texttt{L}_i \le \texttt{R}_i \le 5$. *Examples:*

$$\begin{array}{ll@{\qquad}c}
\texttt{1} & \text{is the word} &
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array} \\[8pt]
\texttt{1,-1000(0:2)} & \text{is the word} &
\begin{array}{|c|c|c|c|c|}
\hline
\texttt{-} & \texttt{1000} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array} \\[8pt]
\texttt{-1000(0:2),1} & \text{is the word} &
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array}
\end{array}$$

10. The assembly process makes use of a value denoted by $\circledast$ (called the *location counter*), which is initially zero. The value of $\circledast$ should always be a nonnegative number that can fit in two bytes. When the location field of a line is not blank, it must contain a symbol that has not been previous defined. The equivalent of that symbol is then defined to be the current value of $\circledast$.

11. After processing the `LOC` field as described in rule 10, the assembly process depends on the value of the `OP` field. There are six possibilities for `OP`:
- a) `OP` is a symbolic `MIX` operator (see Table 1 at the end of the previous section). The chart defines the normal `C` and `F` values for each `MIX` operator. In this case the `ADDRESS` should be an A-part (rule 6), followed by an index part (rule 7), followed by an F-part (rule 8). We thereby obtain four values: `C`, `F`, `A`, and `I`. The effect is to assemble the word determined by the sequence "`LDA C; STA WORD; LDA F; STA WORD(4:4); LDA I; STA WORD(3:3); LDA A; STA WORD(0:2)`" into the location specified by $\circledast$, and to advance $\circledast$ by $1$.
- b) `OP` is "`EQU`". The `ADDRESS` should be a W-value (see rule 9). If the `LOC` field is nonblank, the equivalent of the symbol appearing there is set equal to the value specified in `ADDRESS`. This rule takes precedence over rule 10. The value of $\circledast$ is unchanged. (As a nontrivial example, consider the line
  $$\texttt{BYTESIZE EQU 1(4:4)}$$
  which allows the programmer to have a symbol whose value depends on the byte size. This is an acceptable situation so long as the resulting program is meaningful with each possible byte size.)
- c) `OP` is "`ORIG`". The `ADDRESS` should be a W-value (see rule 9); the location counter, $\circledast$, is set to this value. (Notice that because of rule 10, a symbol appearing in the `LOC` field of an `ORIG` line gets as its equivalent the value of $\circledast$ *before* it has changed. For example,
  $$\texttt{TABLE ORIG *+100}$$
  sets the equivalent of `TABLE` to the *first* of $100$ locations.)
- d) `OP` is "`CON`". The `ADDRESS` should be a W-value; the effect is to assemble a word, having this value, into the location specified by $\circledast$, and to advance $\circledast$ by $1$.
- e) `OP` is "`ALF`". The effect is to assemble the word of character codes formed by the first five characters of the address field, otherwise behaving like `CON`.

<!-- [Vol. 1 | Book Page 156 | PDF Page 172] -->

- f) `OP` is "`END`". The `ADDRESS` should be a W-value, which specifies in its `(4:5)` field the location of the instruction at which the program begins. The `END` line signals the end of a `MIXAL` program. The assembler effectively inserts additional lines just before the `END` line, in arbitrary order, corresponding to all undefined symbols and literal constants (see rules 12 and 13). Thus a symbol in the `LOC` field of the `END` line will denote the first location following the inserted words.

12. Literal constants: A W-value that is less than $10$ characters long may be enclosed between "`=`" signs and used as a future reference. The effect is to create a new symbol internally and to insert a `CON` line defining that symbol, just before the `END` line (see remark 4 following Program P).

13. Every symbol has one and only one equivalent value; this is a full-word `MIX` number that is normally determined by the symbol's appearance in `LOC` according to rule 10 or rule 11(b). If the symbol never appears in `LOC`, a new line is effectively inserted before the `END` line, having $\texttt{OP} = \text{``}\texttt{CON}\text{''}$ and $\texttt{ADDRESS} = \text{``}\texttt{0}\text{''}$ and the name of the symbol in `LOC`.

*Note:* The most significant consequence of the rules above is the restriction on future references. A symbol that has not yet been defined in the `LOC` field of a previous line may not be used except as the A-part of an instruction. In particular, it may not be used (a) in connection with arithmetic operations; or (b) in the `ADDRESS` field of `EQU`, `ORIG`, or `CON`. For example,

$$\texttt{LDA 2F+1}$$

and

$$\texttt{CON 3F}$$

are both illegal. This restriction has been imposed in order to allow more efficient assembly of programs, and the experience gained in writing this set of books has shown that it is a mild limitation that rarely makes much difference.

Actually `MIX` has two symbolic languages for low-level programming: `MIXAL`,\* a machine-oriented language that is designed to facilitate one-pass translation by a very simple assembly program; and `PL/MIX`, which more adequately reflects data and control structures and which looks rather like the Remarks field of `MIXAL` programs. `PL/MIX` will be described in Chapter 10.

> \* The author was astonished to learn in 1971 that MIXAL is also the name of a laundry detergent in Yugoslavia, developed for use with *automate* [automatics].

---

### EXERCISES — First set

**1.** $[00]$ The text remarked that "`X EQU 1000`" does not assemble any instruction that sets the value of a variable. Suppose that you are writing a `MIX` program in which you wish to set the value contained in a certain memory cell (whose symbolic name is `X`) equal to $1000$. How could you write this in `MIXAL`?

**► 2.** $[10]$ Line 12 of Program M says "`JMP *`", where `*` denotes the location of that line. Why doesn't the program go into an infinite loop, endlessly repeating this instruction?

<!-- [Vol. 1 | Book Page 157 | PDF Page 173] -->

**► 3.** $[23]$ What is the effect of the following program, if it is used in conjunction with Program M?

$$\begin{array}{lll}
\texttt{START} & \texttt{IN} & \texttt{X+1(0)} \\
& \texttt{JBUS} & \texttt{*(0)} \\
& \texttt{ENT1} & \texttt{100} \\
\texttt{1H} & \texttt{JMP} & \texttt{MAXIMUM} \\
& \texttt{LDX} & \texttt{X,1} \\
& \texttt{STA} & \texttt{X,1} \\
& \texttt{STX} & \texttt{X,2} \\
& \texttt{DEC1} & \texttt{1} \\
& \texttt{J1P} & \texttt{1B} \\
& \texttt{OUT} & \texttt{X+1(1)} \\
& \texttt{HLT} & \\
& \texttt{END} & \texttt{START} \quad \blacksquare
\end{array}$$

**► 4.** $[25]$ Assemble Program P by hand. (It won't take as long as you think.) What are the actual numerical contents of memory, corresponding to that symbolic program?

**5.** $[11]$ Why doesn't Program P need a `JBUS` instruction to determine when the line printer is ready?

**6.** $[HM20]$ (a) Show that if $n$ is not prime, $n$ has a divisor $d$ with $1 \le d \le \sqrt{n}$. (b) Use this fact to show that the test in step P7 of Algorithm P proves that `N` is prime.

**7.** $[10]$ (a) What is the meaning of "`4B`" in line 34 of Program P? (b) What effect, if any, would be caused if the location of line 15 were changed to "`2H`" and the address of line 20 were changed to "`2B`"?

**► 8.** $[24]$ What does the following program do? (Do not run it on a computer, figure it out by hand!)

$$\begin{array}{lll}
\texttt{*} & \multicolumn{2}{l}{\texttt{MYSTERY PROGRAM}} \\
\texttt{BUF} & \texttt{ORIG} & \texttt{*+3000} \\
\texttt{1H} & \texttt{ENT1} & \texttt{1} \\
& \texttt{ENT2} & \texttt{0} \\
& \texttt{LDX} & \texttt{4F} \\
\texttt{2H} & \texttt{ENT3} & \texttt{0,1} \\
\texttt{3H} & \texttt{STZ} & \texttt{BUF,2} \\
& \texttt{INC2} & \texttt{1} \\
& \texttt{DEC3} & \texttt{1} \\
& \texttt{J3P} & \texttt{3B} \\
& \texttt{STX} & \texttt{BUF,2} \\
& \texttt{INC2} & \texttt{1} \\
& \texttt{INC1} & \texttt{1} \\
& \texttt{CMP1} & \texttt{=75=} \\
& \texttt{JL} & \texttt{2B} \\
& \texttt{ENN2} & \texttt{2400} \\
& \texttt{OUT} & \texttt{BUF+2400,2(18)} \\
& \texttt{INC2} & \texttt{24} \\
& \texttt{J2N} & \texttt{*-2} \\
& \texttt{HLT} & \\
\texttt{4H} & \texttt{ALF} & \texttt{AAAAA} \\
& \texttt{END} & \texttt{1B} \quad \blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 158 | PDF Page 174] -->

### EXERCISES — Second set

These exercises are short programming problems, representing typical computer applications and covering a wide range of techniques. Every reader is encouraged to choose a few of these problems, in order to get some experience using `MIX` as well as a good review of basic programming skills. If desired, these exercises may be worked concurrently as the rest of Chapter 1 is being read.

The following list indicates the types of programming techniques that are involved:
- The use of switching tables for multiway decisions: exercises 9, 13, and 23.
- The use of index registers with two-dimensional arrays: exercises 10, 21, and 23.
- Unpacking characters: exercises 13 and 23.
- Integer and scaled decimal arithmetic: exercises 14, 16, and 18.
- The use of subroutines: exercises 14 and 20.
- Input buffering: exercise 13.
- Output buffering: exercises 21 and 23.
- List processing: exercise 22.
- Real-time control: exercise 20.
- Graphical display: exercise 23.

Whenever an exercise in this book says, "write a `MIX` program" or "write a `MIX` subroutine," you need only write symbolic `MIXAL` code for what is asked. This code will not be complete in itself, it will merely be a fragment of a (hypothetical) complete program. No input or output need be done in a code fragment, if the data is to be supplied externally; one need write only `LOC`, `OP`, and `ADDRESS` fields of `MIXAL` lines, together with appropriate remarks. The numeric machine language, line number, and "times" columns (see Program M) are not required unless specifically requested, nor will there be an `END` line.

On the other hand, if an exercise says, "write a *complete* `MIX` program," it implies that an executable program should be written in `MIXAL`, including in particular the final `END` line. Assemblers and `MIX` simulators on which such complete programs can be tested are widely available.

**► 9.** $[25]$ Location `INST` contains a `MIX` word that purportedly is a `MIX` instruction. Write a `MIX` program that jumps to location `GOOD` if the word has a valid $\text{C}$-field, valid $\pm\text{AA}$-field, valid $\text{I}$-field, and valid $\text{F}$-field, according to Table 1.3.1–1; your program should jump to location `BAD` otherwise. Remember that the test for a valid $\text{F}$-field depends on the $\text{C}$-field; for example, if $\text{C} = 7$ (`MOVE`), any $\text{F}$-field is acceptable, but if $\text{C} = 8$ (`LDA`), the $\text{F}$-field must have the form $8\text{L} + \text{R}$ where $0 \le \text{L} \le \text{R} \le 5$. The "$\pm\text{AA}$"-field is to be considered valid *unless* $\text{C}$ specifies an instruction requiring a memory address and $\text{I} = 0$ and $\pm\text{AA}$ is not a valid memory address.

*Note:* Inexperienced programmers tend to tackle a problem like this by writing a long series of tests on the $\text{C}$-field, such as "`LDA C; JAZ 1F; DECA 5; JAN 2F; JAZ 3F; DECA 2; JAN 4F; ...`". This is *not* good practice! The best way to make multiway decisions is to prepare an auxiliary *table* containing information that encapsulates the desired logic. If there were, for example, a table of $64$ entries, we could write "`LD1 C; LD1 TABLE,1; JMP 0,1`" — thereby jumping very speedily to the desired routine. Other useful information can also be kept in such a table. A tabular approach to the present problem makes the program only a little bit longer (including the table) and greatly increases its speed and flexibility.

<!-- [Vol. 1 | Book Page 159 | PDF Page 175] -->

**► 10.** $[31]$ Assume that we have a $9 \times 8$ matrix

$$\begin{pmatrix}
a_{11} & a_{12} & a_{13} & \dots & a_{18} \\
a_{21} & a_{22} & a_{23} & \dots & a_{28} \\
\vdots & & & & \vdots \\
a_{91} & a_{92} & a_{93} & \dots & a_{98}
\end{pmatrix}$$

stored in memory so that $a_{ij}$ is in location $1000 + 8i + j$. In memory the matrix therefore appears as follows:

$$\begin{pmatrix}
(1009) & (1010) & (1011) & \dots & (1016) \\
(1017) & (1018) & (1019) & \dots & (1024) \\
\vdots & & & & \vdots \\
(1073) & (1074) & (1075) & \dots & (1080)
\end{pmatrix}.$$

A matrix is said to have a "saddle point" if some position is the smallest value in its row and the largest value in its column. In symbols, $a_{ij}$ is a saddle point if

$$a_{ij} = \min_{1 \le k \le 8} a_{ik} = \max_{1 \le k \le 9} a_{kj}.$$

Write a `MIX` program that computes the location of a saddle point (if there is at least one) or zero (if there is no saddle point), and stops with this value in rI1.

**11.** $[M29]$ What is the *probability* that the matrix in the preceding exercise has a saddle point, assuming that the $72$ elements are distinct and assuming that all $72!$ arrangements are equally probable? What is the corresponding probability if we assume instead that the elements of the matrix are zeros and ones, and that all $2^{72}$ such matrices are equally probable?

**12.** $[M47]$ Two solutions are given for exercise 10 (see page 512), and a third is suggested; it is not clear which of them is better. Analyze the algorithms, using each of the assumptions of exercise 11, and decide which is the better method.

**13.** $[28]$ A cryptanalyst wants a frequency count of the letters in a certain code. The code has been punched on paper tape; the end is signaled by an asterisk. Write a complete `MIX` program that reads in the tape, counts the frequency of each character up to the first asterisk, and then types out the results in the form

```text
A    0010257
B    0000179
D    0794301
```

etc., one character per line. The number of blanks should not be counted, nor should characters for which the count is zero (like `C` in the above) be printed. For efficiency, "buffer" the input: While reading a block into one area of memory you can be counting characters from another area. You may assume that an extra block (following the one that contains the terminating asterisk) is present on the input tape.

**► 14.** $[31]$ The following algorithm, due to the Neapolitan astronomer Aloysius Lilius and the German Jesuit mathematician Christopher Clavius in the late 16th century, is used by most Western churches to determine the date of Easter Sunday for any year after 1582.

<!-- [Vol. 1 | Book Page 160 | PDF Page 176] -->

**Algorithm E** (*Date of Easter*). Let $Y$ be the year for which the date of Easter is desired.

- **E1.** [Golden number.] Set $G \leftarrow (Y \bmod 19) + 1$. ($G$ is the so-called "golden number" of the year in the 19-year Metonic cycle.)
- **E2.** [Century.] Set $C \leftarrow \lfloor Y/100 \rfloor + 1$. (When $Y$ is not a multiple of $100$, $C$ is the century number; for example, $1984$ is in the twentieth century.)
- **E3.** [Corrections.] Set $X \leftarrow \lfloor 3C/4 \rfloor - 12$, $Z \leftarrow \lfloor (8C + 5)/25 \rfloor - 5$. (Here $X$ is the number of years, such as $1900$, in which leap year was dropped in order to keep in step with the sun; $Z$ is a special correction designed to synchronize Easter with the moon's orbit.)
- **E4.** [Find Sunday.] Set $D \leftarrow \lfloor 5Y/4 \rfloor - X - 10$. [March $\bigl((-D) \bmod 7\bigr)$ actually will be a Sunday.]
- **E5.** [Epact.] Set $E \leftarrow (11G + 20 + Z - X) \bmod 30$. If $E = 25$ and the golden number $G$ is greater than $11$, or if $E = 24$, then increase $E$ by $1$. (This number $E$ is the *epact*, which specifies when a full moon occurs.)
- **E6.** [Find full moon.] Set $N \leftarrow 44 - E$. If $N < 21$ then set $N \leftarrow N + 30$. (Easter is supposedly the first Sunday following the first full moon that occurs on or after March 21. Actually perturbations in the moon's orbit do not make this strictly true, but we are concerned here with the "calendar moon" rather than the actual moon. The $N$th of March is a calendar full moon.)
- **E7.** [Advance to Sunday.] Set $N \leftarrow N + 7 - \bigl((D + N) \bmod 7\bigr)$.
- **E8.** [Get month.] If $N > 31$, the date is $(N - 31)$ `APRIL`; otherwise the date is $N$ `MARCH`. $\blacksquare$

Write a subroutine to calculate and print Easter date given the year, assuming that the year is less than $100000$. The output should have the form "$\mathit{dd}\ \texttt{MONTH, }\mathit{yyyyy}$" where $\mathit{dd}$ is the day and $\mathit{yyyyy}$ is the year. Write a complete `MIX` program that uses this subroutine to prepare a table of the dates of Easter from $1950$ through $2000$.

**15.** $[M30]$ A fairly common error in the coding of the previous exercise is to fail to realize that the quantity $(11G + 20 + Z - X)$ in step E5 may be negative; therefore the positive remainder $\bmod 30$ might not be computed properly. (See *CACM* **5** (1962), 556.) For example, in the year $14250$ we would find $G = 1$, $X = 95$, $Z = 40$; so if we had $E = -24$ instead of $E = +6$ we would get the ridiculous answer "`42 APRIL`". Write a complete `MIX` program that finds the *earliest* year for which this error would actually cause the wrong date to be calculated for Easter.

**16.** $[31]$ We showed in Section 1.2.7 that the sum $1 + \frac{1}{2} + \frac{1}{3} + \cdots$ becomes infinitely large. But if it is calculated with finite accuracy by a computer, the sum actually exists, in some sense, because the terms eventually get so small that they contribute nothing to the sum if added one by one. For example, suppose we calculate the sum by rounding to one decimal place; then we have $1 + 0.5 + 0.3 + 0.3 + 0.2 + 0.2 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 = 3.9$.

More precisely, let $r_n(x)$ be the number $x$ rounded to $n$ decimal places; we define $r_n(x) = \lfloor 10^n x + \frac{1}{2} \rfloor / 10^n$. Then we wish to find

$$S_n = r_n(1) + r_n\bigl(\tfrac{1}{2}\bigr) + r_n\bigl(\tfrac{1}{3}\bigr) + \cdots;$$

we know that $S_1 = 3.9$, and the problem is to write a complete `MIX` program that calculates and prints $S_n$ for $n = 2$, $3$, $4$, and $5$.

<!-- [Vol. 1 | Book Page 161 | PDF Page 177] -->

*Note:* There is a much faster way to do this than the simple procedure of adding $r_n(1/m)$, one number at a time, until $r_n(1/m)$ becomes zero. For example, we have $r_5(1/m) = 0.00001$ for all values of $m$ from $66667$ to $200000$; it's wise to avoid calculating $1/m$ all $133334$ times! An algorithm along the following lines should rather be used:
- A. Start with $m_h = 1$, $S = 1$.
- B. Set $m_e = m_h + 1$ and calculate $r_n(1/m_e) = r$.
- C. Find $m_h$, the largest $m$ for which $r_n(1/m) = r$.
- D. Add $(m_h - m_e + 1)r$ to $S$ and return to Step B.

**17.** $[HM30]$ Using the notation of the preceding exercise, prove or disprove the formula

$$\lim_{n \to \infty} (S_{n+1} - S_n) = \ln 10.$$

**18.** $[25]$ The ascending sequence of all reduced fractions between $0$ and $1$ that have denominators $\le n$ is called the "Farey series of order $n$." For example, the Farey series of order $7$ is

$$\frac{0}{1},\ \frac{1}{7},\ \frac{1}{6},\ \frac{1}{5},\ \frac{1}{4},\ \frac{2}{7},\ \frac{1}{3},\ \frac{2}{5},\ \frac{3}{7},\ \frac{1}{2},\ \frac{4}{7},\ \frac{3}{5},\ \frac{2}{3},\ \frac{5}{7},\ \frac{3}{4},\ \frac{4}{5},\ \frac{5}{6},\ \frac{6}{7},\ \frac{1}{1}.$$

If we denote this series by $x_0/y_0, x_1/y_1, x_2/y_2, \dots$, exercise 19 proves that

$$\begin{gathered}
x_0 = 0, \quad y_0 = 1; \qquad x_1 = 1, \quad y_1 = n; \\
x_{k+2} = \lfloor (y_k + n)/y_{k+1} \rfloor x_{k+1} - x_k; \\
y_{k+2} = \lfloor (y_k + n)/y_{k+1} \rfloor y_{k+1} - y_k.
\end{gathered}$$

Write a `MIX` subroutine that computes the Farey series of order $n$, by storing the values of $x_k$ and $y_k$ in locations $\texttt{X} + k$, $\texttt{Y} + k$, respectively. (The total number of terms in the series is approximately $3n^2/\pi^2$, so you may assume that $n$ is rather small.)

**19.** $[M30]$ (a) Show that the numbers $x_k$ and $y_k$ defined by the recurrence in the preceding exercise satisfy the relation $x_{k+1}y_k - x_k y_{k+1} = 1$. (b) Show that the fractions $x_k/y_k$ are indeed the Farey series of order $n$, using the fact proved in (a).

**► 20.** $[33]$ Assume that `MIX`'s overflow toggle and X-register have been wired up to the traffic signals at the corner of Del Mar Boulevard and Berkeley Avenue, as follows:

$$\begin{aligned}
&\left.\begin{aligned}
\text{rX}(2:2) &= \text{Del Mar traffic light} \\
\text{rX}(3:3) &= \text{Berkeley traffic light}
\end{aligned}\right\}\ 0\text{ off, }1\text{ green, }2\text{ amber, }3\text{ red;} \\[4pt]
&\left.\begin{aligned}
\text{rX}(4:4) &= \text{Del Mar pedestrian light} \\
\text{rX}(5:5) &= \text{Berkeley pedestrian light}
\end{aligned}\right\}\ 0\text{ off, }1\text{ ``}\texttt{WALK}\text{'', }2\text{ ``}\texttt{DON'T WALK}\text{''.}
\end{aligned}$$

Cars or pedestrians wishing to travel on Berkeley across the boulevard must trip a switch that causes the overflow toggle of `MIX` to go on. If this condition never occurs, the light for Del Mar should remain green.

Cycle times are as follows:
- Del Mar traffic light is green $\ge 30\text{ sec}$, amber $8\text{ sec}$;
- Berkeley traffic light is green $20\text{ sec}$, amber $5\text{ sec}$.

When a traffic light is green or amber for one direction, the other direction has a red light. When the traffic light is green, the corresponding `WALK` light is on, except that

<!-- [Vol. 1 | Book Page 162 | PDF Page 178] -->

![Fig. 16. A magic square.](../../assets/vol1/fig_01_16_magic_square.png)

![Fig. 17. Josephus's problem, n = 8, m = 4.](../../assets/vol1/fig_01_17_josephus_problem.png)

`DON'T WALK` flashes for $12\text{ sec}$ just before a green light turns to amber, as follows:

$$\begin{aligned}
&\left.\begin{aligned}
\texttt{DON'T WALK} &\quad \tfrac{1}{2}\text{ sec} \\
\text{off} &\quad \tfrac{1}{2}\text{ sec}
\end{aligned}\right\}\ \text{repeat 8 times;} \\
&\texttt{DON'T WALK} \quad 4\text{ sec (and remains on through amber and red cycles).}
\end{aligned}$$

If the overflow is tripped while the Berkeley light is green, the car or pedestrian will pass on that cycle, but if it is tripped during the amber or red portions, another cycle will be necessary after the Del Mar traffic has passed.

Assume that one `MIX` time unit equals $10\ \mu\text{sec}$. Write a complete `MIX` program that controls this traffic light by manipulating rX, according to the input given by the overflow toggle. The stated times are to be followed exactly unless it is impossible to do so. *Note:* The setting of rX changes precisely at the *completion* of a `LDX` or `INCX` instruction.

**21.** $[28]$ A *magic square of order $n$* is an arrangement of the numbers $1$ through $n^2$ in a square array in such a way that the sum of each row and column is $n(n^2 + 1)/2$, and so is the sum of the two main diagonals. Figure 16 shows a magic square of order $7$. The rule for generating it is easily seen: Start with $1$ just below the middle square, then go down and to the right diagonally — when running off the edge imagine an entire plane tiled with squares — until reaching a filled square; then drop down two spaces from the most-recently-filled square and continue. This method works whenever $n$ is odd.

Using memory allocated in a fashion like that of exercise 10, write a complete `MIX` program to generate the $23 \times 23$ magic square by the method above, and to print the result. [This algorithm is due to Manuel Moschopoulos, who lived in Constantinople about 1300. For numerous other interesting magic square constructions, many of which are good programming exercises, see W. W. Rouse Ball, *Mathematical Recreations and Essays*, revised by H. S. M. Coxeter (New York: Macmillan, 1939), Chapter 7.]

**22.** $[31]$ (*The Josephus problem.*) There are $n$ men arranged in a circle. Beginning at a particular position, we count around the circle and brutally execute every $m$th man; the circle closes as men die. For example, the execution order when $n = 8$ and $m = 4$ is $54613872$, as shown in Fig. 17: The first man is fifth to go, the second man is fourth, etc. Write a complete `MIX` program that prints out the order of execution when $n = 24$, $m = 11$. Try to design a clever algorithm that works at high speed when $n$ and $m$ are large (it may save your life). *Reference:* W. Ahrens, *Mathematische Unterhaltungen und Spiele* **2** (Leipzig: Teubner, 1918), Chapter 15.

<!-- [Vol. 1 | Book Page 163 | PDF Page 179] -->

**23.** $[37]$ This is an exercise designed to give some experience in the many applications of computers for which the output is to be displayed graphically rather than in the usual tabular form. In this case, the object is to "draw" a crossword puzzle diagram.

You are given as input a matrix of zeros and ones. An entry of zero indicates a white square; a one indicates a black square. The output should be a diagram of the puzzle, with the appropriate squares numbered for words across and down.

For example, given the matrix

$$\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 & 1
\end{pmatrix},$$

![Fig. 18. Diagram corresponding to the matrix in exercise 23.](../../assets/vol1/fig_01_18_crossword_diagram.png)

the corresponding puzzle diagram would be as shown in Fig. 18. A square is numbered if it is a white square and either (a) the square below it is white and there is no white square immediately above, or (b) the square to its right is white and there is no white square immediately to its left. If black squares occur at the edges, they should be removed from the diagram. This is illustrated in Fig. 18, where the black squares at the corners were dropped. A simple way to accomplish this is to artificially insert rows and columns of $-1$'s at the top, bottom, and sides of the given input matrix, then to change every $+1$ that is adjacent to a $-1$ into a $-1$ until no $+1$ remains next to any $-1$.

The following method should be used to print the final diagram on a line printer: Each box of the puzzle should correspond to $5$ columns and $3$ rows of the output page, where the $15$ positions are filled as follows:

$$\begin{array}{lc@{\qquad}lc@{\qquad}lc}
\text{Unnumbered} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{Number }\texttt{nn} & \texttt{nn}{\sqcup}{\sqcup}\texttt{+} & \text{Black} & \texttt{+++++} \\
\text{white squares:} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{white squares:} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{squares:} & \texttt{+++++} \\
& \texttt{+++++} & & \texttt{+++++} & & \texttt{+++++}
\end{array}$$

"$-1$" squares, depending on whether there are $-1$'s to the right or below:

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c}
{\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} \\
{\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} \\
\texttt{+++++} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \texttt{+++++} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup}
\end{array}$$

The diagram shown in Fig. 18 would then be printed as shown in Fig. 19.

The width of a printer line — $120$ characters — is enough to allow up to $23$ columns in the crossword puzzle. The data supplied as input will be a $23 \times 23$ matrix of zeros and ones, each row punched in columns 1–23 of an input card. For example, the card corresponding to the matrix above would be punched "`10000111111111111111111`". The diagram will not necessarily be symmetrical, and it might have long paths of black squares that are connected to the outside in strange ways.

![Fig. 19. Representation of Fig. 18 on a line printer.](../../assets/vol1/fig_01_19_crossword_printer.png)
