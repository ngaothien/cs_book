<!-- [Vol. 1 | Book Page 200 | PDF Page 216] -->

### 1.4.3. Interpretive Routines

In this section we will investigate a common type of computer program, the *interpretive routine* (which will be called *interpreter* for short). An interpretive routine is a computer program that performs the instructions of another program, where the other program is written in some machine-like language. By a machine-like language, we mean a way of representing instructions, where the instructions typically have operation codes, addresses, etc. (This definition, like most definitions of today's computer terms, is not precise, nor should it be; we

<!-- [Vol. 1 | Book Page 201 | PDF Page 217] -->

cannot draw the line exactly and say just which programs are interpreters and which are not.)

Historically, the first interpreters were built around machine-like languages designed specially for simple programming; such languages were easier to use than a real machine language. The rise of symbolic languages for programming soon eliminated the need for interpretive routines of that kind, but interpreters have by no means begun to die out. On the contrary, their use has continued to grow, to the extent that an effective use of interpretive routines may be regarded as one of the essential characteristics of modern programming. The new applications of interpreters are made chiefly for the following reasons:

a) a machine-like language is able to represent a complicated sequence of decisions and actions in a compact, efficient manner; and

b) such a representation provides an excellent way to communicate between passes of a multipass process.

In such cases, special purpose machine-like languages are developed for use in a particular program, and programs in those languages are often generated only by computers. (Today's expert programmers are also good machine designers, as they not only create an interpretive routine, they also define a *virtual machine* whose language is to be interpreted.)

The interpretive technique has the further advantage of being relatively machine-independent — only the interpreter must be rewritten when changing computers. Furthermore, helpful debugging aids can readily be built into an interpretive system.

Examples of interpreters of type (a) appear in several places later in this series of books; see, for example, the recursive interpreter in Chapter 8 and the "Parsing Machine" in Chapter 10. We typically need to deal with a situation in which a great many special cases arise, all similar, but having no really simple pattern.

For example, consider writing an algebraic compiler in which we want to generate efficient machine-language instructions that add two quantities together. There might be ten classes of quantities (constants, simple variables, temporary storage locations, subscripted variables, the contents of an accumulator or index register, fixed or floating point, etc.) and the combination of all pairs yields 100 different cases. A long program would be required to do the proper thing in each case. The interpretive solution to this problem is to make up an ad hoc language whose "instructions" fit in one byte. Then we simply prepare a table of 100 "programs" in this language, where each program ideally fits in a single word. The idea is then to pick out the appropriate table entry and to perform the program found there. This technique is simple and efficient.

An example interpreter of type (b) appears in the article "Computer-Drawn Flowcharts" by D. E. Knuth, *CACM* **6** (1963), 555–563. In a multipass program, the earlier passes must transmit information to the later passes. This information is often transmitted most efficiently in a machine-like language, as a set of instructions for the later pass; the later pass is then nothing but a special purpose

<!-- [Vol. 1 | Book Page 202 | PDF Page 218] -->

interpretive routine, and the earlier pass is a special purpose "compiler." This philosophy of multipass operation may be characterized as *telling* the later pass what to do, whenever possible, rather than simply presenting it with a lot of facts and asking it to *figure out* what to do.

Another example of a type-(b) interpreter occurs in connection with compilers for special languages. If the language includes many features that are not easily done on the machine except by subroutine, the resulting object programs will be very long sequences of subroutine calls. This would happen, for example, if the language were concerned primarily with multiple precision arithmetic. In such a case the object program would be considerably shorter if it were expressed in an interpretive language. See, for example, the book *ALGOL 60 Implementation*, by B. Randell and L. J. Russell (New York: Academic Press, 1964), which describes a compiler to translate from ALGOL 60 into an interpretive language, and which also describes the interpreter for that language; and see "An ALGOL 60 Compiler," by Arthur Evans, Jr., *Ann. Rev. Auto. Programming* **4** (1964), 87–124, for examples of interpretive routines used *within* a compiler. The rise of microprogrammed machines and of special-purpose integrated circuit chips has made this interpretive approach even more valuable.

The $\TeX$ program, which produced the pages of the book you are now reading, converted a file that contained the text of this section into an interpretive language called $\text{DVI}$ format, designed by D. R. Fuchs in 1979. [See D. E. Knuth, *TeX: The Program* (Reading, Mass.: Addison–Wesley, 1986), Part 31.] The $\text{DVI}$ file that $\TeX$ produced was then processed by an interpreter called `dvips`, written by T. G. Rokicki, and converted to a file of instructions in another interpretive language called PostScript$^\circledR$ [Adobe Systems Inc., *PostScript Language Reference Manual*, 2nd edition (Reading, Mass.: Addison–Wesley, 1990)]. The PostScript file was sent to the publisher, who sent it to a commercial printer, who used a PostScript interpreter to produce printing plates. This three-pass operation illustrates interpreters of type (b); $\TeX$ itself also includes a small interpreter of type (a) to process the so-called ligature and kerning information for characters of each font of type [*TeX: The Program*, §545].

There is another way to look at a program written in interpretive language: It may be regarded as a series of subroutine calls, one after another. Such a program may in fact be expanded into a long sequence of calls on subroutines, and, conversely, such a sequence can usually be packed into a coded form that is readily interpreted. The advantages of interpretive techniques are the compactness of representation, the machine independence, and the increased diagnostic capability. An interpreter can often be written so that the amount of time spent in interpretation of the code itself and branching to the appropriate routine is negligible.

#### 1.4.3.1. A `MIX` simulator

When the language presented to an interpretive routine is the machine language of another computer, the interpreter is often called a *simulator* (or sometimes an *emulator*).

In the author's opinion, entirely too much programmers' time has been spent in writing such simulators and entirely too much computer time has been

<!-- [Vol. 1 | Book Page 203 | PDF Page 219] -->

wasted in using them. The motivation for simulators is simple: A computer installation buys a new machine and still wants to run programs written for the old machine (rather than rewriting the programs). However, this usually costs more and gives poorer results than if a special task force of programmers were given temporary employment to do the reprogramming. For example, the author once participated in such a reprogramming project, and a serious error was discovered in the original program, which had been in use for several years; the new program worked at five times the speed of the old, besides giving the right answers for a change! (Not all simulators are bad; for example, it is usually advantageous for a computer manufacturer to simulate a new machine before it has been built, so that software for the new machine may be developed as soon as possible. But that is a very specialized application.) An extreme example of the inefficient use of computer simulators is the true story of machine $A$ simulating machine $B$ running a program that simulates machine $C$! This is the way to make a large, expensive computer give poorer results than its cheaper cousin.

In view of all this, why should such a simulator rear its ugly head in this book? There are two reasons:

a) The simulator we will describe below is a good example of a typical interpretive routine; the basic techniques employed in interpreters are illustrated here. It also illustrates the use of subroutines in a moderately long program.

b) We will describe a simulator of the `MIX` computer, written in (of all things) the `MIX` language. This will facilitate the writing of `MIX` simulators for most computers, which are similar; the coding of our program intentionally avoids making heavy use of `MIX`-oriented features. A `MIX` simulator will be of advantage as a teaching aid in conjunction with this book and possibly others.

Computer simulators as described in this section should be distinguished from *discrete system simulators*. Discrete system simulators are important programs that will be discussed in Section 2.2.5.

Now let's turn to the task of writing a `MIX` simulator. The input to our program will be a sequence of `MIX` instructions and data, stored in locations $0000$–$3499$. We want to mimic the precise behavior of `MIX`'s hardware, pretending that `MIX` itself is interpreting those instructions; thus, we want to implement the specifications that were laid down in Section 1.3.1. Our program will, for example, maintain a variable called `AREG` that will hold the magnitude of the simulated A-register; another variable, `SIGNA`, will hold the corresponding sign. A variable called `CLOCK` will record how many `MIX` units of simulated time have elapsed during the simulated program execution.

The numbering of `MIX`'s instructions `LDA`, `LD1`, $\dots$, `LDX` and other similar commands suggests that we keep the simulated contents of these registers in consecutive locations, as follows:

$$\texttt{AREG}, \ \texttt{I1REG}, \ \texttt{I2REG}, \ \texttt{I3REG}, \ \texttt{I4REG}, \ \texttt{I5REG}, \ \texttt{I6REG}, \ \texttt{XREG}, \ \texttt{JREG}, \ \texttt{ZERO}.$$

Here `ZERO` is a "register" filled with zeros at all times. The positions of `JREG` and `ZERO` are suggested by the op-code numbers of the instructions `STJ` and `STZ`.

<!-- [Vol. 1 | Book Page 204 | PDF Page 220] -->

In keeping with our philosophy of writing the simulator as though it were not really done with `MIX` hardware, we will treat the signs as independent parts of a register. For example, many computers cannot represent the number "minus zero", while `MIX` definitely can; therefore we will always treat signs specially in this program. The locations `AREG`, `I1REG`, $\dots$, `ZERO` will always contain the absolute values of the corresponding register contents; another set of locations in our program, called `SIGNA`, `SIGN1`, $\dots$, `SIGNZ` will contain $+1$ or $-1$, depending on whether the sign of the corresponding register is plus or minus.

An interpretive routine generally has a central control section that is called into action between interpreted instructions. In our case, the program transfers to location `CYCLE` at the end of each simulated instruction.

The control routine does the things common to all instructions, unpacks the instruction into its various parts, and puts the parts into convenient places for later use. The program below sets

$$\begin{aligned}
\text{rI6} &= \text{location of the next instruction;} \\
\text{rI5} &= \text{M (address of the present instruction, plus indexing);} \\
\text{rI4} &= \text{operation code of the present instruction;} \\
\text{rI3} &= \text{F-field of the present instruction;} \\
\texttt{INST} &= \text{the present instruction.}
\end{aligned}$$

**Program M.**

$$\begin{array}{rllll}
\textit{001} & \texttt{*} & \multicolumn{3}{l}{\texttt{MIX SIMULATOR}} \\
\textit{002} & & \texttt{ORIG} & \texttt{3500} & \text{Simulated memory is in locations } 0000 \text{ up.} \\
\textit{003} & \texttt{BEGIN} & \texttt{STZ} & \texttt{TIME(0:2)} & \\
\textit{004} & & \texttt{STZ} & \texttt{OVTOG} & \texttt{OVTOG}\text{ is the simulated overflow toggle.} \\
\textit{005} & & \texttt{STZ} & \texttt{COMPI} & \texttt{COMPI}\text{, }\pm 1\text{ or }0\text{, is comparison indicator.} \\
\textit{006} & & \texttt{ENT6} & \texttt{0} & \text{Take first instruction from location zero.} \\
\textit{007} & \texttt{CYCLE} & \texttt{LDA} & \texttt{CLOCK} & \text{Beginning of control routine:} \\
\textit{008} & \texttt{TIME} & \texttt{INCA} & \texttt{0} & \text{This address is set to the execution time} \\
\textit{009} & & \texttt{STA} & \texttt{CLOCK} & \quad\text{of the previous instruction see line 033.} \\
\textit{010} & & \texttt{LDA} & \texttt{0,6} & \text{rA} \leftarrow \text{instruction to simulate.} \\
\textit{011} & & \texttt{STA} & \texttt{INST} & \\
\textit{012} & & \texttt{INC6} & \texttt{1} & \text{Advance the location counter.} \\
\textit{013} & & \texttt{LDX} & \texttt{INST(1:2)} & \text{Get absolute value of the address.} \\
\textit{014} & & \texttt{SLAX} & \texttt{5} & \text{Attach sign to the address.} \\
\textit{015} & & \texttt{STA} & \texttt{M} & \\
\textit{016} & & \texttt{LD2} & \texttt{INST(3:3)} & \text{Examine the index field.} \\
\textit{017} & & \texttt{J2Z} & \texttt{1F} & \text{Is it zero?} \\
\textit{018} & & \texttt{DEC2} & \texttt{6} & \\
\textit{019} & & \texttt{J2P} & \texttt{INDEXERROR} & \text{Illegal index specified?} \\
\textit{020} & & \texttt{LDA} & \texttt{SIGN6,2} & \text{Get sign of the index register.} \\
\textit{021} & & \texttt{LDX} & \texttt{I6REG,2} & \text{Get magnitude of the index register.} \\
\textit{022} & & \texttt{SLAX} & \texttt{5} & \text{Attach the sign.} \\
\textit{023} & & \texttt{ADD} & \texttt{M} & \text{Do signed addition for indexing.} \\
\textit{024} & & \texttt{CMPA} & \texttt{ZERO(1:3)} & \text{Is the result too large?} \\
\textit{025} & & \texttt{JNE} & \texttt{ADDRERROR} & \text{If so, simulate an error.} \\
\textit{026} & & \texttt{STA} & \texttt{M} & \text{Otherwise the address has been found.}
\end{array}$$

<!-- [Vol. 1 | Book Page 205 | PDF Page 221] -->

$$\begin{array}{rllll}
\textit{027} & \texttt{1H} & \texttt{LD3} & \texttt{INST(4:4)} & \text{rI3} \leftarrow \text{F-field.} \\
\textit{028} & & \texttt{LD5} & \texttt{M} & \text{rI5} \leftarrow \text{M.} \\
\textit{029} & & \texttt{LD4} & \texttt{INST(5:5)} & \text{rI4} \leftarrow \text{C-field.} \\
\textit{030} & & \texttt{DEC4} & \texttt{63} & \\
\textit{031} & & \texttt{J4P} & \texttt{OPERROR} & \text{Is the op code} \ge 64\text{?} \\
\textit{032} & & \texttt{LDA} & \texttt{OPTABLE,4(4:4)} & \text{Get execution time from the table.} \\
\textit{033} & & \texttt{STA} & \texttt{TIME(0:2)} & \\
\textit{034} & & \texttt{LD2} & \texttt{OPTABLE,4(0:2)} & \text{Get address of the proper routine.} \\
\textit{035} & & \texttt{JNOV} & \texttt{0,2} & \text{Jump to operator.} \\
\textit{036} & & \texttt{JMP} & \texttt{0,2} & \text{(Protect against overflows.)}\quad\blacksquare
\end{array}$$

The reader's attention is called particularly to lines 034–036: A "switching table" of the 64 operators is part of the simulator, allowing it to jump rapidly to the correct routine for the current instruction. This is an important time-saving technique (see exercise 1.3.2–9).

The 64-word switching table, called `OPTABLE`, gives also the execution time for the various operators; the following lines indicate the contents of that table:

$$\begin{array}{rllll}
\textit{037} & & \texttt{NOP} & \texttt{CYCLE(1)} & \text{Operation code table;} \\
\textit{038} & & \texttt{ADD} & \texttt{ADD(2)} & \quad\text{typical entry is} \\
\textit{039} & & \texttt{SUB} & \texttt{SUB(2)} & \quad\text{“}\texttt{OP routine(time)}\text{”} \\
\textit{040} & & \texttt{MUL} & \texttt{MUL(10)} & \\
\textit{041} & & \texttt{DIV} & \texttt{DIV(12)} & \\
\textit{042} & & \texttt{HLT} & \texttt{SPEC(1)} & \\
\textit{043} & & \texttt{SLA} & \texttt{SHIFT(2)} & \\
\textit{044} & & \texttt{MOVE} & \texttt{MOVE(1)} & \\
\textit{045} & & \texttt{LDA} & \texttt{LOAD(2)} & \\
\textit{046} & & \texttt{LD1} & \texttt{LOAD,1(2)} & \\
& & \dots & & \\
\textit{051} & & \texttt{LD6} & \texttt{LOAD,1(2)} & \\
\textit{052} & & \texttt{LDX} & \texttt{LOAD(2)} & \\
\textit{053} & & \texttt{LDAN} & \texttt{LOADN(2)} & \\
\textit{054} & & \texttt{LD1N} & \texttt{LOADN,1(2)} & \\
& & \dots & & \\
\textit{060} & & \texttt{LDXN} & \texttt{LOADN(2)} & \\
\textit{061} & & \texttt{STA} & \texttt{STORE(2)} & \\
& & \dots & & \\
\textit{069} & & \texttt{STJ} & \texttt{STORE(2)} & \\
\textit{070} & & \texttt{STZ} & \texttt{STORE(2)} & \\
\textit{071} & & \texttt{JBUS} & \texttt{JBUS(1)} & \\
\textit{072} & & \texttt{IOC} & \texttt{IOC(1)} & \\
\textit{073} & & \texttt{IN} & \texttt{IN(1)} & \\
\textit{074} & & \texttt{OUT} & \texttt{OUT(1)} & \\
\textit{075} & & \texttt{JRED} & \texttt{JRED(1)} & \\
\textit{076} & & \texttt{JMP} & \texttt{JUMP(1)} & \\
\textit{077} & & \texttt{JAP} & \texttt{REGJUMP(1)} & \\
& & \dots & & \\
\textit{084} & & \texttt{JXP} & \texttt{REGJUMP(1)} & \\
\textit{085} & & \texttt{INCA} & \texttt{ADDROP(1)} &
\end{array}$$

<!-- [Vol. 1 | Book Page 206 | PDF Page 222] -->

$$\begin{array}{rllll}
\textit{086} & & \texttt{INC1} & \texttt{ADDROP,1(1)} & \\
& & \dots & & \\
\textit{092} & & \texttt{INCX} & \texttt{ADDROP(1)} & \\
\textit{093} & & \texttt{CMPA} & \texttt{COMPARE(2)} & \\
& & \dots & & \\
\textit{100} & \texttt{OPTABLE} & \texttt{CMPX} & \texttt{COMPARE(2)} & \blacksquare
\end{array}$$

(The entries for operators `LDi`, `LDiN`, and `INCi` have an additional "`,1`" to set the $(3:3)$ field nonzero; this is used below in lines 289–290 to indicate the fact that the size of the quantity within the corresponding index register must be checked after simulating these operations.)

The next part of our simulator program merely lists the locations used to contain the contents of the simulated registers:

$$\begin{array}{rllll}
\textit{101} & \texttt{AREG} & \texttt{CON} & \texttt{0} & \text{Magnitude of A-register} \\
\textit{102} & \texttt{I1REG} & \texttt{CON} & \texttt{0} & \text{Magnitude of index registers} \\
& \dots & & & \\
\textit{107} & \texttt{I6REG} & \texttt{CON} & \texttt{0} & \\
\textit{108} & \texttt{XREG} & \texttt{CON} & \texttt{0} & \text{Magnitude of X-register} \\
\textit{109} & \texttt{JREG} & \texttt{CON} & \texttt{0} & \text{Magnitude of J-register} \\
\textit{110} & \texttt{ZERO} & \texttt{CON} & \texttt{0} & \text{Constant zero, for “}\texttt{STZ}\text{”} \\
\textit{111} & \texttt{SIGNA} & \texttt{CON} & \texttt{1} & \text{Sign of A-register} \\
\textit{112} & \texttt{SIGN1} & \texttt{CON} & \texttt{1} & \text{Sign of index registers} \\
& \dots & & & \\
\textit{117} & \texttt{SIGN6} & \texttt{CON} & \texttt{1} & \\
\textit{118} & \texttt{SIGNX} & \texttt{CON} & \texttt{1} & \text{Sign of X-register} \\
\textit{119} & \texttt{SIGNJ} & \texttt{CON} & \texttt{1} & \text{Sign of J-register} \\
\textit{120} & \texttt{SIGNZ} & \texttt{CON} & \texttt{1} & \text{Sign stored by “}\texttt{STZ}\text{”} \\
\textit{121} & \texttt{INST} & \texttt{CON} & \texttt{0} & \text{Instruction being simulated} \\
\textit{122} & \texttt{COMPI} & \texttt{CON} & \texttt{0} & \text{Comparison indicator} \\
\textit{123} & \texttt{OVTOG} & \texttt{CON} & \texttt{0} & \text{Overflow toggle} \\
\textit{124} & \texttt{CLOCK} & \texttt{CON} & \texttt{0} & \text{Simulated execution time}\quad\blacksquare
\end{array}$$

Now we will consider three subroutines used by the simulator. First comes the `MEMORY` subroutine:

$$\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP MEMORY}. \\
\text{Entry conditions:} &\quad \text{rI5} = \text{valid memory address (otherwise the subroutine will} \\
&\quad \text{jump to }\texttt{MEMERROR}\text{).} \\
\text{Exit conditions:} &\quad \text{rX} = \text{sign of word in memory location rI5; rA} = \text{magnitude of} \\
&\quad \text{word in memory location rI5.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{125} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINES}} \\
\textit{126} & \texttt{MEMORY} & \texttt{STJ} & \texttt{9F} & \text{Memory fetch subroutine:} \\
\textit{127} & & \texttt{J5N} & \texttt{MEMERROR} & \\
\textit{128} & & \texttt{CMP5} & \texttt{=BEGIN=} & \text{The simulated memory is in} \\
\textit{129} & & \texttt{JGE} & \texttt{MEMERROR} & \quad\text{locations } 0000 \text{ to }\texttt{BEGIN} - 1. \\
\textit{130} & & \texttt{LDX} & \texttt{0,5} & \\
\textit{131} & & \texttt{ENTA} & \texttt{1} & \\
\textit{132} & & \texttt{SRAX} & \texttt{5} & \text{rX} \leftarrow \text{sign of word.}
\end{array}$$

<!-- [Vol. 1 | Book Page 207 | PDF Page 223] -->

$$\begin{array}{rllll}
\textit{133} & & \texttt{LDA} & \texttt{0,5(1:5)} & \text{rA} \leftarrow \text{magnitude of word.} \\
\textit{134} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit.}\quad\blacksquare
\end{array}$$

The `FCHECK` subroutine processes a partial field specification, making sure that it has the form $8\text{L} + \text{R}$ with $\text{L} \le \text{R} \le 5$.

$$\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP FCHECK}. \\
\text{Entry conditions:} &\quad \text{rI3} = \text{valid field specification (otherwise the subroutine will} \\
&\quad \text{jump to }\texttt{FERROR}\text{).} \\
\text{Exit conditions:} &\quad \text{rA} = \text{rI1} = \text{L, rX} = \text{R.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{135} & \texttt{FCHECK} & \texttt{STJ} & \texttt{9F} & \text{Field check subroutine:} \\
\textit{136} & & \texttt{ENTA} & \texttt{0} & \\
\textit{137} & & \texttt{ENTX} & \texttt{0,3} & \text{rAX} \leftarrow \text{field specification.} \\
\textit{138} & & \texttt{DIV} & \texttt{=8=} & \text{rA} \leftarrow \text{L, rX} \leftarrow \text{R.} \\
\textit{139} & & \texttt{CMPX} & \texttt{=5=} & \text{Is R} > 5\text{?} \\
\textit{140} & & \texttt{JG} & \texttt{FERROR} & \\
\textit{141} & & \texttt{STX} & \texttt{R} & \\
\textit{142} & & \texttt{STA} & \texttt{L} & \\
\textit{143} & & \texttt{LD1} & \texttt{L} & \text{rI1} \leftarrow \text{L.} \\
\textit{144} & & \texttt{CMPA} & \texttt{R} & \\
\textit{145} & \texttt{9H} & \texttt{JLE} & \texttt{*} & \text{Exit unless L} > \text{R.} \\
\textit{146} & & \texttt{JMP} & \texttt{FERROR} & \blacksquare
\end{array}$$

The last subroutine, `GETV`, finds the quantity V (namely, the appropriate field of location M) used in various `MIX` operators, as defined in Section 1.3.1.

$$\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP GETV}. \\
\text{Entry conditions:} &\quad \text{rI5} = \text{valid memory address; rI3} = \text{valid field. (If invalid, an} \\
&\quad \text{error will be detected as above.)} \\
\text{Exit conditions:} &\quad \text{rA} = \text{magnitude of V; rX} = \text{sign of V; rI1} = \text{L; rI2} = -\text{R.} \\
\text{Second entrance:} &\quad \texttt{JMP GETAV}\text{, used only in comparison operators to extract a} \\
&\quad \text{field from a register.}
\end{aligned}$$

$$\begin{array}{rllll}
\textit{147} & \texttt{GETAV} & \texttt{STJ} & \texttt{9F} & \text{Special entrance, see line 300.} \\
\textit{148} & & \texttt{JMP} & \texttt{1F} & \\
\textit{149} & \texttt{GETV} & \texttt{STJ} & \texttt{9F} & \text{Subroutine to find V:} \\
\textit{150} & & \texttt{JMP} & \texttt{FCHECK} & \text{Process the field and set rI1} \leftarrow \text{L.} \\
\textit{151} & & \texttt{JMP} & \texttt{MEMORY} & \text{rA} \leftarrow \text{memory magnitude, rX} \leftarrow \text{sign.} \\
\textit{152} & \texttt{1H} & \texttt{J1Z} & \texttt{2F} & \text{Is the sign included in the field?} \\
\textit{153} & & \texttt{ENTX} & \texttt{1} & \text{If not, set the sign positive.} \\
\textit{154} & & \texttt{SLA} & \texttt{-1,1} & \text{Zero out all bytes to the left} \\
\textit{155} & & \texttt{SRA} & \texttt{-1,1} & \quad\text{of the field.} \\
\textit{156} & \texttt{2H} & \texttt{LD2N} & \texttt{R} & \text{Shift right into the} \\
\textit{157} & & \texttt{SRA} & \texttt{5,2} & \quad\text{proper position.} \\
\textit{158} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit.}\quad\blacksquare
\end{array}$$

Now we come to the routines for each individual operator. These routines are given here for completeness, but the reader should study only a few of them unless there's a compelling reason to look closer; the `SUB` and `JUMP` operators are recommended as typical examples for study. Notice the way in which routines

<!-- [Vol. 1 | Book Page 208 | PDF Page 224] -->

for similar operations can be neatly combined, and notice how the `JUMP` routine uses another switching table to govern the type of jump.

$$\begin{array}{rllll}
\textit{159} & \texttt{*} & \multicolumn{3}{l}{\texttt{INDIVIDUAL OPERATORS}} \\
\textit{160} & \texttt{ADD} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{161} & & \texttt{ENT1} & \texttt{0} & \text{Let rI1 indicate the A register.} \\
\textit{162} & & \texttt{JMP} & \texttt{INC} & \text{Go to the “increase” routine.} \\
\textit{163} & \texttt{SUB} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{164} & & \texttt{ENT1} & \texttt{0} & \text{Let rI1 indicate the A register.} \\
\textit{165} & & \texttt{JMP} & \texttt{DEC} & \text{Go to the “decrease” routine.} \\
\textit{166} & \texttt{*} & & & \\
\textit{167} & \texttt{MUL} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{168} & & \texttt{CMPX} & \texttt{SIGNA} & \text{Are signs the same?} \\
\textit{169} & & \texttt{ENTX} & \texttt{1} & \\
\textit{170} & & \texttt{JE} & \texttt{*+2} & \text{Set rX to the result sign.} \\
\textit{171} & & \texttt{ENNX} & \texttt{1} & \\
\textit{172} & & \texttt{STX} & \texttt{SIGNA} & \text{Put it in both simulated registers.} \\
\textit{173} & & \texttt{STX} & \texttt{SIGNX} & \\
\textit{174} & & \texttt{MUL} & \texttt{AREG} & \text{Multiply the operands.} \\
\textit{175} & & \texttt{JMP} & \texttt{STOREAX} & \text{Store the magnitudes.} \\
\textit{176} & \texttt{*} & & & \\
\textit{177} & \texttt{DIV} & \texttt{LDA} & \texttt{SIGNA} & \text{Set the sign of the remainder.} \\
\textit{178} & & \texttt{STA} & \texttt{SIGNX} & \\
\textit{179} & & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{180} & & \texttt{CMPX} & \texttt{SIGNA} & \text{Are signs the same?} \\
\textit{181} & & \texttt{ENTX} & \texttt{1} & \\
\textit{182} & & \texttt{JE} & \texttt{*+2} & \text{Set rX to the result sign.} \\
\textit{183} & & \texttt{ENNX} & \texttt{1} & \\
\textit{184} & & \texttt{STX} & \texttt{SIGNA} & \text{Put it in the simulated rA.} \\
\textit{185} & & \texttt{STA} & \texttt{TEMP} & \\
\textit{186} & & \texttt{LDA} & \texttt{AREG} & \text{Divide the operands.} \\
\textit{187} & & \texttt{LDX} & \texttt{XREG} & \\
\textit{188} & & \texttt{DIV} & \texttt{TEMP} & \\
\textit{189} & \texttt{STOREAX} & \texttt{STA} & \texttt{AREG} & \text{Store the magnitudes.} \\
\textit{190} & & \texttt{STX} & \texttt{XREG} & \\
\textit{191} & \texttt{OVCHECK} & \texttt{JNOV} & \texttt{CYCLE} & \text{Did overflow just occur?} \\
\textit{192} & & \texttt{ENTX} & \texttt{1} & \text{If so, set the simulated} \\
\textit{193} & & \texttt{STX} & \texttt{OVTOG} & \quad\text{overflow toggle on.} \\
\textit{194} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to control routine.} \\
\textit{195} & \texttt{*} & & & \\
\textit{196} & \texttt{LOADN} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{197} & & \texttt{ENT1} & \texttt{47,4} & \text{rI1} \leftarrow \text{C} - 16\text{; indicates register.} \\
\textit{198} & \texttt{LOADN1} & \texttt{STX} & \texttt{TEMP} & \text{Negate the sign.} \\
\textit{199} & & \texttt{LDXN} & \texttt{TEMP} & \\
\textit{200} & & \texttt{JMP} & \texttt{LOAD1} & \text{Change }\texttt{LOADN}\text{ to }\texttt{LOAD}\text{.} \\
\textit{201} & \texttt{LOAD} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{202} & & \texttt{ENT1} & \texttt{55,4} & \text{rI1} \leftarrow \text{C} - 8\text{, indicates register.} \\
\textit{203} & \texttt{LOAD1} & \texttt{STA} & \texttt{AREG,1} & \text{Store the magnitude.} \\
\textit{204} & & \texttt{STX} & \texttt{SIGNA,1} & \text{Store the sign.}
\end{array}$$

<!-- [Vol. 1 | Book Page 209 | PDF Page 225] -->

$$\begin{array}{rllll}
\textit{205} & & \texttt{JMP} & \texttt{SIZECHK} & \text{Check if the magnitude is too large.} \\
\textit{206} & \texttt{*} & & & \\
\textit{207} & \texttt{STORE} & \texttt{JMP} & \texttt{FCHECK} & \text{rI1} \leftarrow \text{L.} \\
\textit{208} & & \texttt{JMP} & \texttt{MEMORY} & \text{Get contents of memory location.} \\
\textit{209} & & \texttt{J1P} & \texttt{1F} & \text{Is the sign included in the field?} \\
\textit{210} & & \texttt{ENT1} & \texttt{1} & \text{If so, change L to 1} \\
\textit{211} & & \texttt{LDX} & \texttt{SIGNA+39,4} & \quad\text{and “store” the register's sign.} \\
\textit{212} & \texttt{1H} & \texttt{LD2N} & \texttt{R} & \text{rI2} \leftarrow -\text{R.} \\
\textit{213} & & \texttt{SRAX} & \texttt{5,2} & \text{Save the area to the field's right.} \\
\textit{214} & & \texttt{LDA} & \texttt{AREG+39,4} & \text{Insert register in the field.} \\
\textit{215} & & \texttt{SLAX} & \texttt{5,2} & \\
\textit{216} & & \texttt{ENN2} & \texttt{0,1} & \text{rI2} \leftarrow -\text{L.} \\
\textit{217} & & \texttt{SRAX} & \texttt{6,2} & \\
\textit{218} & & \texttt{LDA} & \texttt{0,5} & \text{Restore the area to the field's left.} \\
\textit{219} & & \texttt{SRA} & \texttt{6,2} & \\
\textit{220} & & \texttt{SRAX} & \texttt{-1,1} & \text{Attach the sign.} \\
\textit{221} & & \texttt{STX} & \texttt{0,5} & \text{Store in memory.} \\
\textit{222} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to control routine.} \\
\textit{223} & \texttt{*} & & & \\
\textit{224} & \texttt{JUMP} & \texttt{DEC3} & \texttt{9} & \text{Jump operators:} \\
\textit{225} & & \texttt{J3P} & \texttt{FERROR} & \text{Is F too large?} \\
\textit{226} & & \texttt{LDA} & \texttt{COMPI} & \text{rA} \leftarrow \text{comparison indicator.} \\
\textit{227} & & \texttt{JMP} & \texttt{JTABLE,3} & \text{Jump to appropriate routine.} \\
\textit{228} & \texttt{JMP} & \texttt{ST6} & \texttt{JREG} & \text{Set the simulated J-register.} \\
\textit{229} & & \texttt{JMP} & \texttt{JSJ} & \\
\textit{230} & & \texttt{JMP} & \texttt{JOV} & \\
\textit{231} & & \texttt{JMP} & \texttt{JNOV} & \\
\textit{232} & & \texttt{JMP} & \texttt{LS} & \\
\textit{233} & & \texttt{JMP} & \texttt{EQ} & \\
\textit{234} & & \texttt{JMP} & \texttt{GR} & \\
\textit{235} & & \texttt{JMP} & \texttt{GE} & \\
\textit{236} & & \texttt{JMP} & \texttt{NE} & \\
\textit{237} & \texttt{JTABLE} & \texttt{JMP} & \texttt{LE} & \text{End of the jump table} \\
\textit{238} & \texttt{JOV} & \texttt{LDX} & \texttt{OVTOG} & \text{Check whether to jump on} \\
\textit{239} & & \texttt{JMP} & \texttt{*+3} & \quad\text{overflow.} \\
\textit{240} & \texttt{JNOV} & \texttt{LDX} & \texttt{OVTOG} & \\
\textit{241} & & \texttt{DECX} & \texttt{1} & \text{Get complement of overflow toggle.} \\
\textit{242} & & \texttt{STZ} & \texttt{OVTOG} & \text{Shut off overflow toggle.} \\
\textit{243} & & \texttt{JXNZ} & \texttt{JMP} & \text{Jump.} \\
\textit{244} & & \texttt{JMP} & \texttt{CYCLE} & \text{Don't jump.} \\
\textit{245} & \texttt{LE} & \texttt{JAZ} & \texttt{JMP} & \text{Jump if rA zero or negative.} \\
\textit{246} & \texttt{LS} & \texttt{JAN} & \texttt{JMP} & \text{Jump if rA negative.} \\
\textit{247} & & \texttt{JMP} & \texttt{CYCLE} & \text{Don't jump.} \\
\textit{248} & \texttt{NE} & \texttt{JAN} & \texttt{JMP} & \text{Jump if rA negative or positive.} \\
\textit{249} & \texttt{GR} & \texttt{JAP} & \texttt{JMP} & \text{Jump if rA positive.} \\
\textit{250} & & \texttt{JMP} & \texttt{CYCLE} & \text{Don't jump.} \\
\textit{251} & \texttt{GE} & \texttt{JAP} & \texttt{JMP} & \text{Jump if rA positive or zero.} \\
\textit{252} & \texttt{EQ} & \texttt{JAZ} & \texttt{JMP} & \text{Jump if rA zero.} \\
\textit{253} & & \texttt{JMP} & \texttt{CYCLE} & \text{Don't jump.}
\end{array}$$

<!-- [Vol. 1 | Book Page 210 | PDF Page 226] -->

$$\begin{array}{rllll}
\textit{254} & \texttt{JSJ} & \texttt{JMP} & \texttt{MEMORY} & \text{Check for valid memory address.} \\
\textit{255} & & \texttt{ENT6} & \texttt{0,5} & \text{Simulate a jump.} \\
\textit{256} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to main control routine.} \\
\textit{257} & \texttt{*} & & & \\
\textit{258} & \texttt{REGJUMP} & \texttt{LDA} & \texttt{AREG+23,4} & \text{Register jumps:} \\
\textit{259} & & \texttt{JAZ} & \texttt{*+2} & \text{Is register zero?} \\
\textit{260} & & \texttt{LDA} & \texttt{SIGNA+23,4} & \text{If not, put sign into rA.} \\
\textit{261} & & \texttt{DEC3} & \texttt{5} & \\
\textit{262} & & \texttt{J3NP} & \texttt{JTABLE,3} & \text{Change to a conditional }\texttt{JMP}\text{, unless} \\
\textit{263} & & \texttt{JMP} & \texttt{FERROR} & \quad\text{the F-specification is too large.} \\
\textit{264} & \texttt{*} & & & \\
\textit{265} & \texttt{ADDROP} & \texttt{DEC3} & \texttt{3} & \text{Address transfer operators:} \\
\textit{266} & & \texttt{J3P} & \texttt{FERROR} & \text{Is F too large?} \\
\textit{267} & & \texttt{ENTX} & \texttt{0,5} & \\
\textit{268} & & \texttt{JXNZ} & \texttt{*+2} & \text{Find the sign of M.} \\
\textit{269} & & \texttt{LDX} & \texttt{INST} & \\
\textit{270} & & \texttt{ENTA} & \texttt{1} & \\
\textit{271} & & \texttt{SRAX} & \texttt{5} & \text{rX} \leftarrow \text{sign of M.} \\
\textit{272} & & \texttt{LDA} & \texttt{M(1:5)} & \text{rA} \leftarrow \text{magnitude of M.} \\
\textit{273} & & \texttt{ENT1} & \texttt{15,4} & \text{rI1 indicates the register.} \\
\textit{274} & & \texttt{JMP} & \texttt{1F,3} & \text{Four-way jump.} \\
\textit{275} & & \texttt{JMP} & \texttt{INC} & \text{Increase.} \\
\textit{276} & & \texttt{JMP} & \texttt{DEC} & \text{Decrease.} \\
\textit{277} & & \texttt{JMP} & \texttt{LOAD1} & \text{Enter.} \\
\textit{278} & \texttt{1H} & \texttt{JMP} & \texttt{LOADN1} & \text{Enter negative.} \\
\textit{279} & \texttt{DEC} & \texttt{STX} & \texttt{TEMP} & \text{Reverse the sign.} \\
\textit{280} & & \texttt{LDXN} & \texttt{TEMP} & \text{Reduce }\texttt{DEC}\text{ to }\texttt{INC}\text{.} \\
\textit{281} & \texttt{INC} & \texttt{CMPX} & \texttt{SIGNA,1} & \text{Addition routine:} \\
\textit{282} & & \texttt{JE} & \texttt{1F} & \text{Are signs the same?} \\
\textit{283} & & \texttt{SUB} & \texttt{AREG,1} & \text{No; subtract magnitudes.} \\
\textit{284} & & \texttt{JANP} & \texttt{2F} & \text{Sign change needed?} \\
\textit{285} & & \texttt{STX} & \texttt{SIGNA,1} & \text{Change the register's sign.} \\
\textit{286} & & \texttt{JMP} & \texttt{2F} & \\
\textit{287} & \texttt{1H} & \texttt{ADD} & \texttt{AREG,1} & \text{Add magnitudes.} \\
\textit{288} & \texttt{2H} & \texttt{STA} & \texttt{AREG,1(1:5)} & \text{Store magnitude of the result.} \\
\textit{289} & \texttt{SIZECHK} & \texttt{LD1} & \texttt{OPTABLE,4(3:3)} & \text{Have we just loaded an} \\
\textit{290} & & \texttt{J1Z} & \texttt{OVCHECK} & \quad\text{index register?} \\
\textit{291} & & \texttt{CMPA} & \texttt{ZERO(1:3)} & \text{If so, make sure that the result} \\
\textit{292} & & \texttt{JE} & \texttt{CYCLE} & \quad\text{fits in two bytes.} \\
\textit{293} & & \texttt{JMP} & \texttt{SIZEERROR} & \\
\textit{294} & \texttt{*} & & & \\
\textit{295} & \texttt{COMPARE} & \texttt{JMP} & \texttt{GETV} & \text{Get the value of V in rA and rX.} \\
\textit{296} & & \texttt{SRAX} & \texttt{5} & \text{Attach the sign.} \\
\textit{297} & & \texttt{STX} & \texttt{V} & \\
\textit{298} & & \texttt{LDA} & \texttt{XREG,4} & \text{Get field F of the appropriate register.} \\
\textit{299} & & \texttt{LDX} & \texttt{SIGNX,4} & \\
\textit{300} & & \texttt{JMP} & \texttt{GETAV} & \\
\textit{301} & & \texttt{SRAX} & \texttt{5} & \text{Attach the sign.} \\
\textit{302} & & \texttt{CMPX} & \texttt{V} & \text{Compare (note that }-0 = +0\text{).}
\end{array}$$

<!-- [Vol. 1 | Book Page 211 | PDF Page 227] -->

$$\begin{array}{rllll}
\textit{303} & & \texttt{STZ} & \texttt{COMPI} & \text{Set comparison indicator to} \\
\textit{304} & & \texttt{JE} & \texttt{CYCLE} & \quad\text{either zero, plus one,} \\
\textit{305} & & \texttt{ENTA} & \texttt{1} & \quad\text{or minus one.} \\
\textit{306} & & \texttt{JG} & \texttt{*+2} & \\
\textit{307} & & \texttt{ENNA} & \texttt{1} & \\
\textit{308} & & \texttt{STA} & \texttt{COMPI} & \\
\textit{309} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to control routine.} \\
\textit{310} & \texttt{*} & & & \\
\textit{311} & & \texttt{END} & \texttt{BEGIN} & \blacksquare
\end{array}$$

The code above adheres to a subtle rule that was stated in Section 1.3.1: The instruction "`ENTA -0`" loads minus zero into register A, as does `ENTA -5,1` when index register 1 contains $+5$. In general, when `M` is zero, `ENTA` loads the sign of the instruction and `ENNA` loads the opposite sign. The need to specify this condition was overlooked when the author prepared his first draft of Section 1.3.1; such questions usually come to light only when a computer program is being written to follow the rules.

In spite of its length, the program above is incomplete in several respects:

a) It does not recognize floating point operations.
b) The coding for operation codes 5, 6, and 7 has been left as an exercise.
c) The coding for input-output operators has been left as an exercise.
d) No provision has been made for loading simulated programs (see exercise 4).
e) The error routines

$$\texttt{INDEXERROR, ADDRERROR, OPERROR, MEMERROR, FERROR, SIZEERROR}$$

have not been included; they handle error conditions that are detected in the simulated program.
f) There is no provision for diagnostic facilities. (A useful simulator should, for example, make it possible to print out the register contents as a program is being executed.)

---

### EXERCISES

**1.** $[14]$ Study all the uses of the `FCHECK` subroutine in the simulator program. Can you suggest a better way to organize the code? (See step 3 in the discussion at the end of Section 1.4.1.)

**2.** $[20]$ Write the `SHIFT` routine, which is missing from the program in the text (operation code 6).

**► 3.** $[22]$ Write the `MOVE` routine, which is missing from the program in the text (operation code 7).

**4.** $[14]$ Change the program in the text so that it begins as though `MIX`'s "`GO` button" had been pushed (see exercise 1.3.1–26).

**► 5.** $[24]$ Determine the time required to simulate the `LDA` and `ENTA` operators, compared with the actual time for `MIX` to execute these operators directly.

**6.** $[28]$ Write programs for the input-output operators `JBUS`, `IOC`, `IN`, `OUT`, and `JRED`, which are missing from the program in the text, allowing only units 16 and 18. Assume

<!-- [Vol. 1 | Book Page 212 | PDF Page 228] -->

that the operations "read-card" and "skip-to-new-page" take $T = 10000u$, while "print-line" takes $T = 7500u$. (*Note:* Experience shows that the `JBUS` instruction should be simulated by treating "`JBUS *`" as a special case; otherwise the simulator seems to stop!)

**► 7.** $[32]$ Modify the solutions of the previous exercise in such a way that execution of `IN` or `OUT` does not cause I/O transmission immediately; the transmission should take place after approximately half of the time required by the simulated devices has elapsed. (This will prevent a frequent student error, in which `IN` and `OUT` are used improperly.)

**8.** $[20]$ True or false: Whenever line 010 of the simulator program is executed, we have $0 \le \text{rI6} < \texttt{BEGIN}$.

---

#### *1.4.3.2. Trace routines

When a machine is being simulated on itself (as `MIX` was simulated on `MIX` in the previous section) we have the special case of a simulator called a *trace* or *monitor* routine. Such programs are occasionally used to help in debugging, since they print out a step-by-step account of how the simulated program behaves.

The program in the preceding section was written as though another computer were simulating `MIX`. A quite different approach is used for trace programs; we generally let registers represent themselves and let the operators perform themselves. In fact, we usually contrive to let the machine execute most of the instructions by itself. The chief exception is a jump or conditional jump instruction, which must not be executed without modification, since the trace program must remain in control. Each machine also has idiosyncratic features that make tracing more of a challenge; in `MIX`'s case, the J-register presents the most interesting problem.

The trace routine given below is initiated when the main program jumps to location `ENTER`, with register J set to the address for *starting* to trace and register X set to the address where tracing should *stop*. The program is interesting and merits careful study.

$$\begin{array}{rllll}
\textit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{TRACE ROUTINE}} \\
\textit{02} & \texttt{ENTER} & \texttt{STX} & \texttt{TEST(0:2)} & \text{Set the exit location.} \\
\textit{03} & & \texttt{STX} & \texttt{LEAVEX(0:2)} & \\
\textit{04} & & \texttt{STA} & \texttt{AREG} & \text{Save the contents of rA.} \\
\textit{05} & & \texttt{STJ} & \texttt{JREG} & \text{Save the contents of rJ.} \\
\textit{06} & & \texttt{LDA} & \texttt{JREG(0:2)} & \text{Get the start location for tracing.} \\
\textit{07} & \texttt{CYCLE} & \texttt{STA} & \texttt{PREG(0:2)} & \text{Store the location of the next instruction.} \\
\textit{08} & \texttt{TEST} & \texttt{DECA} & \texttt{*} & \text{Is it the exit location?} \\
\textit{09} & & \texttt{JAZ} & \texttt{LEAVE} & \\
\textit{10} & \texttt{PREG} & \texttt{LDA} & \texttt{*} & \text{Get the next instruction.} \\
\textit{11} & & \texttt{STA} & \texttt{INST} & \text{Copy it.} \\
\textit{12} & & \texttt{SRA} & \texttt{2} & \\
\textit{13} & & \texttt{STA} & \texttt{INST1(0:3)} & \text{Store the address and index parts.} \\
\textit{14} & & \texttt{LDA} & \texttt{INST(5:5)} & \text{Get the operation code, C.} \\
\textit{15} & & \texttt{DECA} & \texttt{38} & \\
\textit{16} & & \texttt{JANN} & \texttt{1F} & \text{Is C} \ge 38 \text{ (}\texttt{JRED}\text{)?}
\end{array}$$

<!-- [Vol. 1 | Book Page 213 | PDF Page 229] -->

$$\begin{array}{rllll}
\textit{17} & & \texttt{INCA} & \texttt{6} & \\
\textit{18} & & \texttt{JANZ} & \texttt{2F} & \text{Is C} \ne 32 \text{ (}\texttt{STJ}\text{)?} \\
\textit{19} & & \texttt{LDA} & \texttt{INST(0:4)} & \\
\textit{20} & & \texttt{STA} & \texttt{*+2(0:4)} & \text{Change }\texttt{STJ}\text{ to }\texttt{STA}\text{.} \\
\textit{21} & \texttt{JREG} & \texttt{ENTA} & \texttt{*} & \text{rA} \leftarrow \text{simulated rJ contents.} \\
\textit{22} & & \texttt{STA} & \texttt{*} & \\
\textit{23} & & \texttt{JMP} & \texttt{INCP} & \\
\textit{24} & \texttt{2H} & \texttt{DECA} & \texttt{2} & \\
\textit{25} & & \texttt{JANZ} & \texttt{2F} & \text{Is C} \ne 34 \text{ (}\texttt{JBUS}\text{)?} \\
\textit{26} & & \texttt{JMP} & \texttt{3F} & \\
\textit{27} & \texttt{1H} & \texttt{DECA} & \texttt{9} & \text{Test for jump instructions.} \\
\textit{28} & & \texttt{JAP} & \texttt{2F} & \text{Is C} > 47 \text{ (}\texttt{JXL}\text{)?} \\
\textit{29} & \texttt{3H} & \texttt{LDA} & \texttt{8F(0:3)} & \text{We detected a jump instruction;} \\
\textit{30} & & \texttt{STA} & \texttt{INST(0:3)} & \quad\text{change its address to “}\texttt{JUMP}\text{”.} \\
\textit{31} & \texttt{2H} & \texttt{LDA} & \texttt{AREG} & \text{Restore register A.} \\
\textit{32} & \texttt{*} & & & \text{All registers except J now have proper} \\
\textit{33} & \texttt{*} & & & \quad\text{values with respect to the external program.} \\
\textit{34} & \texttt{INST} & \texttt{NOP} & \texttt{*} & \text{The instruction is executed.} \\
\textit{35} & & \texttt{STA} & \texttt{AREG} & \text{Store register A again.} \\
\textit{36} & \texttt{INCP} & \texttt{LDA} & \texttt{PREG(0:2)} & \text{Move to the next instruction.} \\
\textit{37} & & \texttt{INCA} & \texttt{1} & \\
\textit{38} & & \texttt{JMP} & \texttt{CYCLE} & \\
\textit{39} & \texttt{8H} & \texttt{JSJ} & \texttt{JUMP} & \text{Constant for lines 29 and 40} \\
\textit{40} & \texttt{JUMP} & \texttt{LDA} & \texttt{8B(4:5)} & \text{A jump has occurred.} \\
\textit{41} & & \texttt{SUB} & \texttt{INST(4:5)} & \text{Was it }\texttt{JSJ}\text{?} \\
\textit{42} & & \texttt{JAZ} & \texttt{*+4} & \\
\textit{43} & & \texttt{LDA} & \texttt{PREG(0:2)} & \text{If not, update the simulated} \\
\textit{44} & & \texttt{INCA} & \texttt{1} & \quad\text{J-register.} \\
\textit{45} & & \texttt{STA} & \texttt{JREG(0:2)} & \\
\textit{46} & \texttt{INST1} & \texttt{ENTA} & \texttt{*} & \\
\textit{47} & & \texttt{JMP} & \texttt{CYCLE} & \text{Move to the address of the jump.} \\
\textit{48} & \texttt{LEAVE} & \texttt{LDA} & \texttt{AREG} & \text{Restore register A.} \\
\textit{49} & \texttt{LEAVEX} & \texttt{JMP} & \texttt{*} & \text{Stop tracing.} \\
\textit{50} & \texttt{AREG} & \texttt{CON} & \texttt{0} & \text{Simulated rA contents}\quad\blacksquare
\end{array}$$

The following things should be noted about trace routines in general and this one in particular.

1) We have presented only the most interesting part of a trace program, the part that retains control while executing another program. For a trace to be useful, there must also be a routine for writing out the contents of registers, and this has not been included. Such a routine distracts from the more subtle features of a trace program, although it certainly is important; the necessary modifications are left as an exercise (see exercise 2).

2) Space is generally more important than time; that is, the program should be written to be as short as possible. Then the trace routine will be able to coexist with extremely large programs. The running time is consumed by output anyway.

3) Care was taken to avoid destroying the contents of most registers; in fact, the program uses only `MIX`'s A-register. Neither the comparison indicator nor

<!-- [Vol. 1 | Book Page 214 | PDF Page 230] -->

the overflow toggle are affected by the trace routine. (The less we use, the less we need to restore.)

4) When a jump to location `JUMP` occurs, it is not necessary to "`STA AREG`", since $\text{rA}$ cannot have changed.

5) After leaving the trace routine, the J-register is not reset properly. Exercise 1 shows how to remedy this.

6) The program being traced is subject to only three restrictions:
- a) It must not store anything into the locations used by the trace program.
- b) It must not use the output device on which tracing information is being recorded (for example, `JBUS` would give an improper indication).
- c) It will run at a slower speed while being traced.

---

### EXERCISES

**1.** $[22]$ Modify the trace routine of the text so that it restores register J when leaving. (You may assume that register J is not zero.)

**2.** $[26]$ Modify the trace routine of the text so that before executing each program step it writes the following information on tape unit 0.

- Word 1, `(0:2)` field: location.
- Word 1, `(4:5)` field: register J (before execution).
- Word 1, `(3:3)` field: $2$ if comparison is greater, $1$ if equal, $0$ if less; plus $8$ if overflow is not on before execution.
- Word 2: instruction.
- Word 3: register A (before execution).
- Words 4–9: registers I1–I6 (before execution).
- Word 10: register X (before execution).

Words 11–100 of each 100-word tape block should contain nine more ten-word groups, in the same format.

**3.** $[10]$ The previous exercise suggests having the trace program write its output onto tape. Discuss why this would be preferable to printing directly.

**► 4.** $[25]$ What would happen if the trace routine were tracing *itself*? Specifically, consider the behavior if the two instructions `ENTX LEAVEX; JMP *+1` were placed just before `ENTER`.

**5.** $[28]$ In a manner similar to that used to solve the previous exercise, consider the situation in which two copies of the trace routine are placed in different places in memory, and each is set up to trace the other. What would happen?

**► 6.** $[40]$ Write a trace routine that is capable of tracing itself, in the sense of exercise 4: It should print out the steps of its own program at slower speed, and *that* program will be tracing itself at still *slower* speed, ad infinitum, until memory capacity is exceeded.

**► 7.** $[25]$ Discuss how to write an efficient *jump trace* routine, which emits much less output than a normal trace. Instead of displaying the register contents, a jump trace simply records the jumps that occur. It outputs a sequence of pairs $(x_1, y_1)$, $(x_2, y_2)$, $\dots$, meaning that the program jumped from location $x_1$ to $y_1$, then (after performing the instructions in locations $y_1, y_1 + 1, \dots, x_2$) it jumped from $x_2$ to $y_2$, etc. [From this information it is possible for a subsequent routine to reconstruct the flow of the program and to deduce how frequently each instruction was performed.]
