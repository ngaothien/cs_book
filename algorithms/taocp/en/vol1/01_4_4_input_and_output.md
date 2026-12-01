<!-- [Vol. 1 | Book Page 215 | PDF Page 231] -->

### 1.4.4. Input and Output

Perhaps the most outstanding differences between one computer and the next are the facilities available for doing input and output, and the computer instructions that govern those peripheral devices. We cannot hope to discuss in a single book all of the problems and techniques that arise in this area, so we will confine ourselves to a study of typical input-output methods that apply to most computers. The input-output operators of $\text{MIX}$ represent a compromise between the widely varying facilities available in actual machines; to give an example of how to think about input-output, let us discuss in this section the problem of getting the best $\text{MIX}$ input-output.

> $\text{[Under Construction]}$ *Once again the reader is asked to be indulgent about the anachronistic $\text{MIX}$ computer with its punched cards, etc. Although such old-fashioned devices are now quite obsolete, they still can teach important lessons. The $\text{MMIX}$ computer, when it comes, will of course teach those lessons even better.*

Many computer users feel that input and output are not actually part of "real" programming; input and output are considered to be tedious tasks that people must perform only because they need to get information in and out of a machine. For this reason, the input and output facilities of a computer are usually not learned until after all other features have been examined, and it frequently happens that only a small fraction of the programmers of a particular machine ever know much about the details of input and output. This attitude is somewhat natural, because the input-output facilities of machines have never been especially pretty. However, the situation cannot be expected to improve until more people give serious thought to the subject. We shall see in this section and elsewhere (for example, in Section 5.4.6) that some very interesting things arise in connection with input-output, and some pleasant algorithms do exist.

A brief digression about terminology is perhaps appropriate here. Although dictionaries of English formerly listed the words "input" and "output" only as nouns ("What kind of input are we getting?"), it is now customary to use them grammatically as adjectives ("Don't drop the input tape.") and as transitive verbs ("Why did the program output this garbage?"). The combined term "input-output" is most frequently referred to by the abbreviation "I/O". Inputting is often called *reading*, and outputting is, similarly, called *writing*. The stuff that is input or output is generally known as "data" — this word is, strictly speaking, a plural form of the word "datum," but it is used collectively as if it were singular ("The data has not been read."), just as the word "information" is both singular and plural. This completes today's English lesson.

Suppose now that we wish to read from magnetic tape. The $\texttt{IN}$ operator of $\text{MIX}$, as defined in Section 1.3.1, merely *initiates* the input process, and the computer continues to execute further instructions while the input is taking place. Thus the instruction "$\texttt{IN 1000(5)}$" will begin to read $100$ words from tape unit number $5$ into memory cells $1000\text{--}1099$, but the ensuing program must not refer to these memory cells until later. The program can assume that input is complete only after (a) another I/O operation ($\texttt{IN}$, $\texttt{OUT}$, or $\texttt{IOC}$) referring

<!-- [Vol. 1 | Book Page 216 | PDF Page 232] -->

to unit $5$ has been initiated, or (b) a conditional jump instruction $\texttt{JBUS(5)}$ or $\texttt{JRED(5)}$ indicates that unit $5$ is no longer "busy."

The simplest way to read a tape block into locations $1000\text{--}1099$ and to have the information present is therefore the sequence of two instructions
$$\texttt{IN 1000(5); JBUS *(5).}\tag{1}$$
We have used this rudimentary method in the program of Section 1.4.2 (see lines $07\text{--}08$ and $52\text{--}53$. The method is generally wasteful of computer time, however, because a very large amount of potentially useful calculating time, say $1000u$ or even $10000u$, is consumed by repeated execution of the "$\texttt{JBUS}$" instruction. The program's running speed can be as much as doubled if this additional time is utilized for calculation. (See exercises 4 and 5.)

One way to avoid such a "busy wait" is to use two areas of memory for the input: We can read into one area while computing with the data in the other. For example, we could begin our program with the instruction
$$\begin{array}{lll}
\texttt{IN} & \texttt{2000(5)} & \text{Begin reading first block.}
\end{array}\tag{2}$$
Subsequently, we may give the following five commands whenever a tape block is desired:
$$\begin{array}{lll}
\texttt{ENT1} & \texttt{1000} & \text{Prepare for } \texttt{MOVE} \text{ operator.} \\
\texttt{JBUS} & \texttt{*(5)} & \text{Wait until unit 5 is ready.} \\
\texttt{MOVE} & \texttt{2000(50)} & (2000\text{--}2049) \to (1000\text{--}1049). \\
\texttt{MOVE} & \texttt{2050(50)} & (2050\text{--}2099) \to (1050\text{--}1099). \\
\texttt{IN} & \texttt{2000(5)} & \text{Begin reading next block.}
\end{array}\tag{3}$$
This has the same overall effect as $(1)$, but it keeps the input tape busy while the program works on the data in locations $1000\text{--}1099$.

The last instruction of $(3)$ begins to read a tape block into locations $2000\text{--}2099$ before the preceding block has been examined. This is called "reading ahead" or *anticipated input* — it is done on faith that the block will eventually be needed. In fact, however, we might discover that no more input is really required, after we begin to examine the block in $1000\text{--}1099$. For example, consider the analogous situation in the coroutine program of Section 1.4.2, where the input was coming from punched cards instead of tape: A "$\texttt{.}$" appearing anywhere in the card meant that it was the final card of the deck. Such a situation would make anticipated input impossible, unless we could assume that either (a) a blank card or special trailer card of some other sort would follow the input deck, or (b) an identifying mark (e.g., "$\texttt{.}$") would appear in, say, column $80$ of the final card of the deck. Some means for terminating the input properly at the end of the program must always be provided whenever input has been anticipated.

The technique of overlapping computation time and I/O time is known as *buffering*, while the rudimentary method $(1)$ is called *unbuffered* input. The area of memory $2000\text{--}2099$ used to hold the anticipated input in $(3)$, as well as the area $1000\text{--}1099$ to which the input was moved, is called a *buffer*. Webster's New World Dictionary defines "buffer" as "any person or thing that serves to lessen shock," and the term is appropriate because buffering tends to keep I/O

<!-- [Vol. 1 | Book Page 217 | PDF Page 233] -->

devices running smoothly. (Computer engineers often use the word "buffer" in another sense, to denote a part of the I/O device that stores information during the transmission. In this book, however, "buffer" will signify an area of *memory* used by a programmer to hold I/O data.)

The sequence $(3)$ is not always superior to $(1)$, although the exceptions are rare. Let us compare the execution times: Suppose $T$ is the time required to input $100$ words, and suppose $C$ is the computation time that intervenes between input requests. Method $(1)$ requires a time of essentially $T + C$ per tape block, while method $(3)$ takes essentially $\max(C, T) + 202u$. (The quantity $202u$ is the time required by the two $\texttt{MOVE}$ instructions.) One way to look at this running time is to consider "critical path time" — in this case, the amount of time the I/O unit is idle between uses. Method $(1)$ keeps the unit idle for $C$ units of time, while method $(3)$ keeps it idle for $202$ units (assuming that $C < T$).

The relatively slow $\texttt{MOVE}$ commands of $(3)$ are undesirable, particularly because they take up critical path time when the tape unit must be inactive. An almost obvious improvement of the method allows us to avoid these $\texttt{MOVE}$ instructions: The outside program can be revised so that it refers alternately to locations $1000\text{--}1099$ and $2000\text{--}2099$. While we are reading into one buffer area, we can be computing with the information in the other; then we can begin reading into the second buffer while computing with the information in the first. This is the important technique known as *buffer swapping*. The location of the current buffer of interest will be kept in an index register (or, if no index registers are available, in a memory location). We have already seen an example of buffer swapping applied to output in Algorithm 1.3.2P (see steps P9–P11) and the accompanying program.

As an example of buffer swapping on input, suppose that we have a computer application in which each tape block consists of $100$ separate one-word items. The following program is a subroutine that gets the next word of input and begins to read in a new block if the current one is exhausted.

$$\begin{array}{rlllp{5cm}}
\mathit{01} & \texttt{WORDIN} & \texttt{STJ} & \texttt{1F} & \text{Store the exit location.} \\
\mathit{02} & & \texttt{INC6} & \texttt{1} & \text{Advance to the next word.} \\
\mathit{03} & \texttt{2H} & \texttt{LDA} & \texttt{0,6} & \text{Is it the end of the} \\
\mathit{04} & & \texttt{CMPA} & \texttt{=SENTINEL=} & \quad\text{buffer?} \\
\mathit{05} & \texttt{1H} & \texttt{JNE} & \texttt{*} & \text{If not, exit.} \\
\mathit{06} & & \texttt{IN} & \texttt{-100,6(U)} & \text{Refill this buffer.} \\
\mathit{07} & & \texttt{LD6} & \texttt{1,6} & \text{Switch to the other} \\
\mathit{08} & & \texttt{JMP} & \texttt{2B} & \quad\text{buffer and return.} \\
\mathit{09} & \texttt{INBUF1} & \texttt{ORIG} & \texttt{*+100} & \text{First buffer} \\
\mathit{10} & & \texttt{CON} & \texttt{SENTINEL} & \text{Sentinel at end of buffer} \\
\mathit{11} & & \texttt{CON} & \texttt{*+1} & \text{Address of other buffer} \\
\mathit{12} & \texttt{INBUF2} & \texttt{ORIG} & \texttt{*+100} & \text{Second buffer} \\
\mathit{13} & & \texttt{CON} & \texttt{SENTINEL} & \text{Sentinel at end of buffer} \\
\mathit{14} & & \texttt{CON} & \texttt{INBUF1} & \text{Address of other buffer}\quad\blacksquare
\end{array}\tag{4}$$

In this routine, index register $6$ is used to address the last word of input; we assume that the calling program does not affect this register. The symbol $\texttt{U}$

<!-- [Vol. 1 | Book Page 218 | PDF Page 234] -->

refers to a tape unit, and the symbol $\texttt{SENTINEL}$ refers to a value that is known (from characteristics of the program) to be *absent* from all tape blocks.

Several things about this subroutine should be noted:

1) The sentinel constant appears as the $101\text{st}$ word of each buffer, and it makes a convenient test for the end of the buffer. In many applications, however, the sentinel technique will not be reliable, since any word may appear on tape. If we were doing card input, a similar method (with the $17\text{th}$ word of the buffer equal to a sentinel) could always be used without fear of failure; in that case, any negative word could serve as a sentinel, since $\text{MIX}$ input from cards always gives nonnegative words.

2) Each buffer contains the address of the other buffer (see lines $07$, $11$, and $14$). This "linking together" facilitates the swapping process.

3) No $\texttt{JBUS}$ instruction was necessary, since the next input was initiated before any word of the previous block was accessed. If the quantities $C$ and $T$ refer as before to computation time and tape time, the execution time per tape block is now $\max(C, T)$; it is therefore possible to keep the tape going at full speed if $C \le T$. (*Note:* $\text{MIX}$ is an idealized computer in this regard, however, since no I/O errors must be treated by the program. On most machines some instructions to test the successful completion of the previous operation would be necessary just before the "$\texttt{IN}$" instruction here.)

4) To make subroutine $(4)$ work properly, it will be necessary to get things started out right when the program begins. Details are left to the reader (see exercise 6).

5) The $\texttt{WORDIN}$ subroutine makes the tape unit appear to have a block length of $1$ rather than $100$ as far as the rest of the program is concerned. The idea of having several program-oriented records filling a single actual tape block is called *blocking of records*.

The techniques that we have illustrated for input apply, with minor changes, to output as well (see exercises 2 and 3).

![Fig. 23. A circle of buffers ($N = 6$).](../../assets/vol1/fig23_circle_of_buffers.png)

**Fig. 23.** A circle of buffers ($N = 6$).

**Multiple buffers.** Buffer swapping is just the special case $N = 2$ of a general method involving $N$ buffers. In some applications it is desirable to have more than two buffers; for example, consider the following type of algorithm:

<!-- [Vol. 1 | Book Page 219 | PDF Page 235] -->

- **Step 1.** Read five blocks in rapid succession.
- **Step 2.** Perform a fairly long calculation based on this data.
- **Step 3.** Return to step 1.

Here five or six buffers would be desirable, so that the next batch of five blocks could be read during step 2. This tendency for I/O activity to be "bunched" makes multiple buffering an improvement over buffer swapping.

Suppose we have $N$ buffers for some input or output process using a single I/O device; we will imagine that the buffers are arranged in a circle, as in Fig. 23. The program external to the buffering process can be assumed to have the following general form with respect to the I/O unit of interest:
$$\begin{gathered}
\vdots \\
\texttt{ASSIGN} \\
\vdots \\
\texttt{RELEASE} \\
\vdots \\
\texttt{ASSIGN} \\
\vdots \\
\texttt{RELEASE} \\
\vdots
\end{gathered}$$
in other words, we can assume that the program alternates between an action called "$\texttt{ASSIGN}$" and an action called "$\texttt{RELEASE}$", separated by other computations that do not affect the allocation of buffers.

- $\texttt{ASSIGN}$ means that the program acquires the address of the next buffer area; this address is assigned as the value of some program variable.
- $\texttt{RELEASE}$ means that the program is done with the current buffer area.

Between $\texttt{ASSIGN}$ and $\texttt{RELEASE}$ the program is communicating with one of the buffers, called the *current* buffer area; between $\texttt{RELEASE}$ and $\texttt{ASSIGN}$, the program makes no reference to any buffer area.

Conceivably, $\texttt{ASSIGN}$ could immediately follow $\texttt{RELEASE}$, and discussions of buffering have often been based on this assumption. However, if $\texttt{RELEASE}$ is done as soon as possible, the buffering process has more freedom and will be more effective; by separating the two essentially different functions of $\texttt{ASSIGN}$ and $\texttt{RELEASE}$ we will find that the buffering technique remains easy to understand, and our discussion will be meaningful even if $N = 1$.

To be more explicit, let us consider the cases of input and output separately. For input, suppose we are dealing with a card reader. The action $\texttt{ASSIGN}$ means that the program needs to see information from a new card; we would like to set an index register to the memory address at which the next card image is located. The action $\texttt{RELEASE}$ occurs when the information in the current card image is no longer needed — it has somehow been digested by the program, perhaps copied

<!-- [Vol. 1 | Book Page 220 | PDF Page 236] -->

to another part of memory, etc. The current buffer area may therefore be filled with further anticipated input.

For output, consider the case of a line printer. The action $\texttt{ASSIGN}$ occurs when a free buffer area is needed, into which a line image is to be placed for printing. We wish to set an index register equal to the memory address of such an area. The action $\texttt{RELEASE}$ occurs when this line image has been fully set up in the buffer area, in a form ready to be printed.

*Example:* To print the contents of locations $0800\text{--}0823$, we might write
$$\begin{array}{lll}
\texttt{JMP} & \texttt{ASSIGNP} & (\text{Sets } \text{rI5} \text{ to buffer location}) \\
\texttt{ENT1} & \texttt{0,5} & \\
\texttt{MOVE} & \texttt{800(24)} & \text{Move 24 words into the output buffer.} \\
\texttt{JMP} & \texttt{RELEASEP} &
\end{array}\tag{5}$$
where $\texttt{ASSIGNP}$ and $\texttt{RELEASEP}$ represent subroutines to do the two buffering functions for the line printer.

In an optimal situation, from the standpoint of the computer, the $\texttt{ASSIGN}$ operation will require virtually no execution time. This means, on input, that each card image will have been anticipated, so that the data is available when the program is ready for it; and on output, it means that there will always be a free place in memory to record the line image. In either case, no time will be spent waiting for the I/O device.

To help describe the buffering algorithm, and to make it more colorful, we will say that buffer areas are either green, yellow, or red (shown as G, Y, and R in Fig. 24).

*Green* means that the area is ready to be $\texttt{ASSIGN}$ed; this means that it has been filled with anticipated information (in an input situation), or that it is a free area (in an output situation).

*Yellow* means that the area has been $\texttt{ASSIGN}$ed, not $\texttt{RELEASE}$d; this means that it is the current buffer, and the program is communicating with it.

*Red* means that the area has been $\texttt{RELEASE}$d; thus it is a free area (in an input situation) or it has been filled with information (in an output situation).

Figure 23 shows two "pointers" associated with the circle of buffers. These are, conceptually, index registers in the program. $\texttt{NEXTG}$ and $\texttt{NEXTR}$ point to the "next green" and "next red" buffer, respectively. A third pointer, $\texttt{CURRENT}$ (shown in Fig. 24), indicates the yellow buffer when one is present.

The algorithms below apply equally well to input or output, but for definiteness we will consider first the case of input from a card reader. Suppose that a program has reached the state shown in Fig. 23. This means that four card images have been anticipated by the buffering process, and they reside in the green buffers. At this moment, two things are happening *simultaneously:* (a) The program is computing, following a $\texttt{RELEASE}$ operation; (b) a card is being read into the buffer indicated by $\texttt{NEXTR}$. This state of affairs will continue until the input cycle is completed (the unit will then go from "busy" to "ready"), or until the program does an $\texttt{ASSIGN}$ operation. Suppose the latter occurs first; then the buffer indicated by $\texttt{NEXTG}$ changes to yellow (it is assigned as the current buffer),

<!-- [Vol. 1 | Book Page 221 | PDF Page 237] -->

![Fig. 24. Buffer transitions, (a) after ASSIGN, (b) after I/O complete, and (c) after RELEASE.](../../assets/vol1/fig24_buffer_transitions.png)

**Fig. 24.** Buffer transitions, (a) after $\texttt{ASSIGN}$, (b) after I/O complete, and (c) after $\texttt{RELEASE}$.

$\texttt{NEXTG}$ moves clockwise, and we arrive at the position shown in Fig. 24(a). If now the input is completed, another anticipated block is present; so the buffer changes from red to green, and $\texttt{NEXTR}$ moves over as shown in Fig. 24(b). If the $\texttt{RELEASE}$ operation follows next, we obtain Fig. 24(c).

For an example concerning output, see Fig. 27 on page 226. That illustration shows the "colors" of buffer areas as a function of time, in a program that opens with four quick outputs, then produces four at a slow pace, and finally issues two in rapid succession as the program ends. Three buffers appear in that example.

The pointers $\texttt{NEXTR}$ and $\texttt{NEXTG}$ proceed merrily around the circle, each at an independent rate of speed, moving clockwise. It is a race between the program (which turns buffers from green to red) and the I/O buffering process (which turns them from red to green). Two situations of conflict can occur:

- **a)** if $\texttt{NEXTG}$ tries to pass $\texttt{NEXTR}$, the program has gotten ahead of the I/O device and it must wait until the device is ready.
- **b)** if $\texttt{NEXTR}$ tries to pass $\texttt{NEXTG}$, the I/O device has gotten ahead of the program and we must shut it down until the next $\texttt{RELEASE}$ is given.

Both of these situations are depicted in Fig. 27. (See exercise 9.)

Fortunately, in spite of the rather lengthy explanation just given of the ideas behind a circle of buffers, the actual algorithms for handling the situation are quite simple. In the following description,
$$\begin{aligned}
N &= \text{total number of buffers;} \\
n &= \text{current number of red buffers.}
\end{aligned}\tag{6}$$
The variable $n$ is used in the algorithm below to avoid interference between $\texttt{NEXTG}$ and $\texttt{NEXTR}$.

**Algorithm A** ($\texttt{ASSIGN}$). This algorithm includes the steps implied by $\texttt{ASSIGN}$ within a computational program, as described above.

- **A1.** [Wait for $n < N$.] If $n = N$, stall the program until $n < N$. (If $n = N$, no buffers are ready to be assigned; but Algorithm B below, which runs in parallel with this one, will eventually succeed in producing a green buffer.)

<!-- [Vol. 1 | Book Page 222 | PDF Page 238] -->

- **A2.** [$\texttt{CURRENT} \leftarrow \texttt{NEXTG}$.] Set $\texttt{CURRENT} \leftarrow \texttt{NEXTG}$ (thereby assigning the current buffer).
- **A3.** [Advance $\texttt{NEXTG}$.] Advance $\texttt{NEXTG}$ to the next clockwise buffer. $\blacksquare$

**Algorithm R** ($\texttt{RELEASE}$). This algorithm includes the steps implied by $\texttt{RELEASE}$ within a computational program, as described above.

- **R1.** [Increase $n$.] Increase $n$ by one. $\blacksquare$

**Algorithm B** (*Buffer control*). This algorithm performs the actual initiation of I/O operators in the machine; it is to be executed "simultaneously" with the main program, in the sense described below.

- **B1.** [Compute.] Let the main program compute for a short period of time; step B2 will be executed after a certain time delay, at a time when the I/O device is ready for another operation.
- **B2.** [$n = 0$?] If $n = 0$, go to B1. (Thus, if no buffers are red, no I/O action can be performed.)
- **B3.** [Initiate I/O.] Initiate transmission between the buffer area designated by $\texttt{NEXTR}$ and the I/O device.
- **B4.** [Compute.] Let the main program run for a period of time; then go to step B5 when the I/O operation is completed.
- **B5.** [Advance $\texttt{NEXTR}$.] Advance $\texttt{NEXTR}$ to the next clockwise buffer.
- **B6.** [Decrease $n$.] Decrease $n$ by one, and go to B2. $\blacksquare$

In these algorithms, we have two independent processes going on "simultaneously," the buffering control program and the computation program. These processes are, in fact, *coroutines*, which we will call $\texttt{CONTROL}$ and $\texttt{COMPUTE}$. Coroutine $\texttt{CONTROL}$ jumps to $\texttt{COMPUTE}$ in steps B1 and B4; coroutine $\texttt{COMPUTE}$ jumps to $\texttt{CONTROL}$ by interspersing "jump ready" instructions at sporadic intervals in its program.

Coding this algorithm for $\text{MIX}$ is extremely simple. For convenience, assume that the buffers are linked so that the word *preceding* each one is the address of the next; for example, with $N = 3$ buffers we have $\texttt{CONTENTS(BUF1} - 1) = \texttt{BUF2}$, $\texttt{CONTENTS(BUF2} - 1) = \texttt{BUF3}$, and $\texttt{CONTENTS(BUF3} - 1) = \texttt{BUF1}$.

**Program A** ($\texttt{ASSIGN}$, *a subroutine within the $\texttt{COMPUTE}$ coroutine*). $\text{rI4} \equiv \texttt{CURRENT}$; $\text{rI6} \equiv n$; calling sequence is $\texttt{JMP ASSIGN}$; on exit, $\text{rX}$ contains $\texttt{NEXTG}$.

$$\begin{array}{llll}
\texttt{ASSIGN} & \texttt{STJ} & \texttt{9F} & \text{Subroutine linkage} \\
\texttt{1H} & \texttt{JRED} & \texttt{CONTROL(U)} & \underline{\text{A1. Wait for } n < N.} \\
& \texttt{CMP6} & \texttt{=N=} & \\
& \texttt{JE} & \texttt{1B} & \\
& \texttt{LD4} & \texttt{NEXTG} & \underline{\text{A2. } \texttt{CURRENT} \leftarrow \texttt{NEXTG}.} \\
& \texttt{LDX} & \texttt{-1,4} & \underline{\text{A3. Advance } \texttt{NEXTG}.} \\
& \texttt{STX} & \texttt{NEXTG} & \\
\texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit.}\quad\blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 223 | PDF Page 239] -->

![Fig. 25. Algorithms for multiple buffering.](../../assets/vol1/fig25_multiple_buffering_algorithms.png)

**Fig. 25.** Algorithms for multiple buffering.

**Program R** ($\texttt{RELEASE}$, *code used within the $\texttt{COMPUTE}$ coroutine*). $\text{rI6} \equiv n$. This short code is to be inserted wherever $\texttt{RELEASE}$ is desired.

$$\begin{array}{lll}
\texttt{INC6} & \texttt{1} & \underline{\text{R1. Increase } n.} \\
\texttt{JRED} & \texttt{CONTROL(U)} & \text{Possible jump to } \texttt{CONTROL} \text{ coroutine}\quad\blacksquare
\end{array}$$

**Program B** (*The $\texttt{CONTROL}$ coroutine*). $\text{rI6} \equiv n$, $\text{rI5} \equiv \texttt{NEXTR}$.

$$\begin{array}{llll}
\texttt{CONT1} & \texttt{JMP} & \texttt{COMPUTE} & \underline{\text{B1. Compute.}} \\
\texttt{1H} & \texttt{J6Z} & \texttt{*-1} & \underline{\text{B2. } n = 0?} \\
& \texttt{IN} & \texttt{0,5(U)} & \underline{\text{B3. Initiate I/O.}} \\
& \texttt{JMP} & \texttt{COMPUTE} & \underline{\text{B4. Compute.}} \\
& \texttt{LD5} & \texttt{-1,5} & \underline{\text{B5. Advance } \texttt{NEXTR}.} \\
& \texttt{DEC6} & \texttt{1} & \underline{\text{B6. Decrease } n.} \\
& \texttt{JMP} & \texttt{1B}\quad\blacksquare &
\end{array}$$

Besides the code above, we also have the usual coroutine linkage
$$\begin{array}{llllll}
\texttt{CONTROL} & \texttt{STJ} & \texttt{COMPUTEX} & \qquad \texttt{COMPUTE} & \texttt{STJ} & \texttt{CONTROLX} \\
\texttt{CONTROLX} & \texttt{JMP} & \texttt{CONT1} & \qquad \texttt{COMPUTEX} & \texttt{JMP} & \texttt{COMP1}
\end{array}$$
and the instruction "$\texttt{JRED CONTROL(U)}$" should be placed within $\texttt{COMPUTE}$ about once in every fifty instructions.

Thus the programs for multiple buffering essentially amount to only seven instructions for $\texttt{CONTROL}$, eight for $\texttt{ASSIGN}$, and two for $\texttt{RELEASE}$.

It is perhaps remarkable that *exactly* the same algorithm will work for both input and output. What is the difference — how does the control routine know whether to anticipate (for input) or to lag behind (for output)? The answer lies in the initial conditions: For input we start out with $n = N$ (all buffers red) and for output we start out with $n = 0$ (all buffers green). Once the routine has been started properly, it continues to behave as either an input process or an output process, respectively. The other initial condition is that $\texttt{NEXTR} = \texttt{NEXTG}$, both pointing at one of the buffers.

At the conclusion of the program, it is necessary to stop the I/O process (if it is input) or to wait until it is completed (for output); details are left to the reader (see exercises 12 and 13).

<!-- [Vol. 1 | Book Page 224 | PDF Page 240] -->

It is important to ask what is the best value of $N$ to use. Certainly as $N$ gets larger, the speed of the program will not decrease, but it will not increase indefinitely either and so we come to a point of diminishing returns. Let us refer again to the quantities $C$ and $T$, representing computation time between I/O operators and the I/O time itself. More precisely, let $C$ be the amount of time between successive $\texttt{ASSIGN}$s, and let $T$ be the amount of time needed to transmit one block. If $C$ is always *greater* than $T$, then $N = 2$ is adequate, for it is not hard to see that with two buffers we keep the computer busy at all times. If $C$ is always *less* than $T$, then again $N = 2$ is adequate, for we keep the I/O device busy at all times (except when the device has special timing constraints as in exercise 19). Larger values of $N$ are therefore useful chiefly when $C$ varies between small values and large values; the average number of consecutive small values, plus $1$, may be right for $N$, if the large values of $C$ are significantly longer than $T$. (However, the advantage of buffering is virtually nullified if all input occurs at the beginning of the program and if all output occurs at the end.) If the time between $\texttt{ASSIGN}$ and $\texttt{RELEASE}$ is always quite small, the value of $N$ may be decreased by $1$ throughout the discussion above, with little effect on running time.

This approach to buffering can be adapted in many ways, and we will mention a few of them briefly. So far we have assumed that only one I/O device was being used; in practice, of course, several devices will be in use at the same time.

There are several ways to approach the subject of multiple units. In the simplest case, we can have a separate circle of buffers for each device. Each unit will have its own values of $n$, $N$, $\texttt{NEXTR}$, $\texttt{NEXTG}$, and $\texttt{CURRENT}$, and its own $\texttt{CONTROL}$ coroutine. This will give efficient buffering action simultaneously on every I/O device.

It is also possible to "pool" buffer areas that are of the same size, so that two or more devices share buffers from a common list. This can be handled by using the linked memory techniques of Chapter 2, with all red input buffers linked together in one list and all green output buffers linked together in another. It becomes necessary to distinguish between input and output in this case, and to rewrite the algorithms without using $n$ and $N$. The algorithm may get irrevocably stuck, if all buffers in the pool are filled with anticipated input; so a check should be made that there is always at least one buffer (preferably one for each device) that is not input-green; only if the $\texttt{COMPUTE}$ routine is stalled at step A1 for some input device should we allow input into the final buffer of the pool from that device.

Some machines have additional constraints on the use of input-output units, so that it is impossible to be transmitting data from certain pairs of devices at the same time. (For example, several units might be attached to the computer by means of a single "channel.") This constraint also affects our buffering routine; when we must choose which I/O unit to initiate next, how is the choice to be made? This is called the problem of "forecasting." The best forecasting rule for the general case would seem to give preference to the unit whose buffer circle

<!-- [Vol. 1 | Book Page 225 | PDF Page 241] -->

![Fig. 26. Input and output from the same circle.](../../assets/vol1/fig26_input_and_output_same_circle.png)

**Fig. 26.** Input and output from the same circle.

has the largest value of $n/N$, assuming that the number of buffers in the circles has been chosen wisely.

Let's conclude this discussion by taking note of a useful method for doing both input and output from the *same* buffer circle, under certain conditions. Figure 26 introduces a new kind of buffer, which has the color purple. In this situation, green buffers represent anticipated *input*; the program $\texttt{ASSIGN}$s and a green buffer becomes yellow, then upon $\texttt{RELEASE}$ it turns red and represents a block to be *output*. The input and output processes follow around the circle independently as before, except that now we turn red buffers to purple after the output is done, and convert purple to green on input. It is necessary to ensure that none of the pointers $\texttt{NEXTG}$, $\texttt{NEXTR}$, $\texttt{NEXTP}$ pass each other. At the instant shown in Fig. 26, the program is computing between $\texttt{ASSIGN}$ and $\texttt{RELEASE}$, while accessing the yellow buffer; simultaneously, input is going into the buffer indicated by $\texttt{NEXTP}$; and output is coming from the buffer indicated by $\texttt{NEXTR}$.

### EXERCISES

**1.** $[05]$ Would sequence $(3)$ still be correct if the $\texttt{MOVE}$ instructions were placed before the $\texttt{JBUS}$ instruction instead of after it? What if the $\texttt{MOVE}$ instructions were placed after the $\texttt{IN}$ command?

**2.** $[10]$ The instructions "$\texttt{OUT 1000(6); JBUS *(6)}$" may be used to output a tape block in an unbuffered fashion, just as the instructions $(1)$ did this for input. Give a method analogous to $(2)$ and $(3)$ that buffers this output, by using $\texttt{MOVE}$ instructions and an auxiliary buffer in locations $2000\text{--}2099$.

**► 3.** $[22]$ Write a buffer-swapping output subroutine analogous to $(4)$. The subroutine, called $\texttt{WORDOUT}$, should store the word in $\text{rA}$ as the next word of output, and if a buffer is full it should write $100$ words onto tape unit $\texttt{V}$. Index register $5$ should be used to refer to the current buffer position. Show the layout of buffer areas and explain what instructions (if any) are necessary at the beginning and end of the program to ensure that the first and last blocks are properly written. The final block should be filled out with zeros if necessary.

**4.** $[M20]$ Show that if a program refers to a single I/O device, we might be able to cut the running time in half by buffering the I/O, in favorable circumstances; but we can never decrease the running time by more than a factor of two, with respect to the time taken by unbuffered I/O.

<!-- [Vol. 1 | Book Page 226 | PDF Page 242] -->

![Fig. 27. Output with three buffers (see exercise 9).](../../assets/vol1/fig27_output_with_three_buffers.png)

**Fig. 27.** Output with three buffers (see exercise 9).

**► 5.** $[M21]$ Generalize the situation of the preceding exercise to the case when the program refers to $n$ I/O devices instead of just one.

**6.** $[12]$ What instructions should be placed at the beginning of a program so that the $\texttt{WORDIN}$ subroutine $(4)$ gets off to the right start? (For example, index register $6$ must be set to *something*.)

**7.** $[22]$ Write a subroutine called $\texttt{WORDIN}$ that is essentially like $(4)$ except that it does not make use of a sentinel.

**8.** $[11]$ The text describes a hypothetical input scenario that leads from Fig. 23 through parts (a), (b), and (c) of Fig. 24. Interpret the same scenario under the assumption that output to the line printer is being done, instead of input from cards. (For example, what things are happening at the time shown in Fig. 23?)

**► 9.** $[21]$ A program that leads to the buffer contents shown in Fig. 27 may be characterized by the following list of times:
$$\begin{aligned}
&A, 1000, R, 1000, A, 1000, R, 1000, A, 1000, R, 1000, A, 1000, R, 1000, \\
&A, 7000, R, 5000, A, 7000, R, 5000, A, 7000, R, 5000, A, 7000, R, 5000, \\
&A, 1000, R, 1000, A, 2000, R, 1000.
\end{aligned}$$
This list means "assign, compute for $1000u$, release, compute for $1000u$, assign, $\ldots$, compute for $2000u$, release, compute for $1000u$." The computation times given do not include any intervals during which the computer might have to wait for the output device to catch up (as at the fourth "assign" in Fig. 27). The output device operates at a speed of $7500u$ per block.

<!-- [Vol. 1 | Book Page 227 | PDF Page 243] -->

The following chart specifies the actions shown in Fig. 27 as time passes:

| Time | Action | Time | Action |
| ---: | :--- | ---: | :--- |
| $0$ | $\texttt{ASSIGN(BUF1)}$ | $38500$ | $\texttt{OUT BUF3}$ |
| $1000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF1}$ | $40000$ | $\texttt{ASSIGN(BUF1)}$ |
| $2000$ | $\texttt{ASSIGN(BUF2)}$ | $46000$ | Output stops. |
| $3000$ | $\texttt{RELEASE}$ | $47000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF1}$ |
| $4000$ | $\texttt{ASSIGN(BUF3)}$ | $52000$ | $\texttt{ASSIGN(BUF2)}$ |
| $5000$ | $\texttt{RELEASE}$ | $54500$ | Output stops. |
| $6000$ | $\texttt{ASSIGN}$ (wait) | $59000$ | $\texttt{RELEASE}$, $\texttt{OUT BUF2}$ |
| $8500$ | $\texttt{BUF1}$ assigned, $\texttt{OUT BUF2}$ | $64000$ | $\texttt{ASSIGN(BUF3)}$ |
| $9500$ | $\texttt{RELEASE}$ | $65000$ | $\texttt{RELEASE}$ |
| $10500$ | $\texttt{ASSIGN}$ (wait) | $66000$ | $\texttt{ASSIGN(BUF1)}$ |
| $16000$ | $\texttt{BUF2}$ assigned, $\texttt{OUT BUF3}$ | $66500$ | $\texttt{OUT BUF3}$ |
| $23000$ | $\texttt{RELEASE}$ | $68000$ | $\texttt{RELEASE}$ |
| $23500$ | $\texttt{OUT BUF1}$ | $69000$ | Computation stops. |
| $28000$ | $\texttt{ASSIGN(BUF3)}$ | $74000$ | $\texttt{OUT BUF1}$ |
| $31000$ | $\texttt{OUT BUF2}$ | $81500$ | Output stops. |
| $35000$ | $\texttt{RELEASE}$ | | |

The total time required was therefore $81500u$; the computer was idle from $6000\text{--}8500$, $10500\text{--}16000$, and $69000\text{--}81500$, or $20500u$ altogether; the output unit was idle from $0\text{--}1000$, $46000\text{--}47000$, and $54500\text{--}59000$, or $6500u$.

Make a time-action chart like the above for the same program, assuming that there are only *two* buffers.

**10.** $[21]$ Repeat exercise 9, except with *four* buffers.

**11.** $[21]$ Repeat exercise 9, except with just *one* buffer.

**12.** $[24]$ Suppose that the multiple buffering algorithm in the text is being used for card input, and suppose the input is to terminate as soon as a card with "$\texttt{.}$" in column $80$ has been read. Show how the $\texttt{CONTROL}$ coroutine (Algorithm B and Program B) should be changed so that input is shut off in this way.

**13.** $[20]$ What instructions should be included at the end of the $\texttt{COMPUTE}$ coroutine in the text, if the buffering algorithms are being applied to output, to ensure that all information has been output from the buffers?

**► 14.** $[20]$ Suppose the computational program does not alternate between $\texttt{ASSIGN}$ and $\texttt{RELEASE}$, but instead gives the sequence of actions $\ldots\,\texttt{ASSIGN}\ldots\texttt{ASSIGN}\ldots\texttt{RELEASE}\ldots\texttt{RELEASE}$. What effect does this have on the algorithms described in the text? Is it possibly useful?

**► 15.** $[22]$ Write a complete $\text{MIX}$ program that copies $100$ blocks from tape unit $0$ to tape unit $1$, using just three buffers. The program should be as fast as possible.

**16.** $[29]$ Formulate the "green-yellow-red-purple" algorithm, suggested by Fig. 26, in the manner of the algorithms for multiple buffering given in the text, using three coroutines (one to control the input device, one for the output device, and one for the computation).

**17.** $[40]$ Adapt the multiple-buffer algorithm to pooled buffers; build in methods that keep the process from slowing down, due to too much anticipated input. Try to make the algorithm as elegant as possible. Compare your method to nonpooling methods, applied to real-life problems.

<!-- [Vol. 1 | Book Page 228 | PDF Page 244] -->

**► 18.** $[30]$ A proposed extension of $\text{MIX}$ allows its computations to be interrupted, as explained below. Your task in this exercise is to modify Algorithms and Programs A, R, and B of the text so that they use these interrupt facilities instead of the "$\texttt{JRED}$" instructions.

The new $\text{MIX}$ features include an additional $3999$ memory cells, locations $-3999$ through $-0001$. The machine has two internal "states," *normal state* and *control state*. In normal state, locations $-3999$ through $-0001$ are not admissible memory locations and the $\text{MIX}$ computer behaves as usual. When an "interrupt" occurs, due to conditions explained later, locations $-0009$ through $-0001$ are set equal to the contents of $\text{MIX}$'s registers: $\text{rA}$ in $-0009$; $\text{rI1}$ through $\text{rI6}$ in $-0008$ through $-0003$; $\text{rX}$ in $-0002$; and $\text{rJ}$, the overflow toggle, the comparison indicator, and the location of the next instruction are stored in $-0001$ as
$$\begin{array}{|c|c|c|c|}
\hline
\texttt{+} & \begin{array}{c} \text{next} \\ \text{inst.} \end{array} & \begin{array}{c} \texttt{OV,} \\ \texttt{CI} \end{array} & \text{rJ} \\
\hline
\end{array}\;;$$
the machine enters control state, at a location depending on the type of interrupt.

Location $-0010$ acts as a "clock": Every $1000u$ of time, the number appearing in this location is decreased by one, and if the result is zero an interrupt to location $-0011$ occurs.

The new $\text{MIX}$ instruction "$\texttt{INT}$" ($\text{C} = 5$, $\text{F} = 9$) works as follows: (a) In normal state, an interrupt occurs to location $-0012$. (Thus a programmer may force an interrupt, to communicate with a control routine; the address of $\texttt{INT}$ has no effect, although the control routine may use it for information to distinguish between types of interrupt.) (b) In control state, all $\text{MIX}$ registers are loaded from locations $-0009$ to $-0001$, the computer goes into normal state, and it resumes execution. The execution time for $\texttt{INT}$ is $2u$ in each case.

An $\texttt{IN}$, $\texttt{OUT}$, or $\texttt{IOC}$ instruction given in *control state* will cause an interrupt to occur as soon as the I/O operation is completed. The interrupt goes to location $-(0020 + \text{unit number})$.

No interrupts occur while in control state; any interrupt conditions are "saved" until after the next $\texttt{INT}$ operation, and interrupt will occur after one instruction of the normal state program has been performed.

**► 19.** $[M28]$ Special considerations arise when input or output involves short blocks on a rotating device like a magnetic disk. Suppose a program works with $n \ge 2$ consecutive blocks of information in the following way: Block $k$ begins to be input at time $t_k$, where $t_1 = 0$. It is assigned for processing at time $u_k \ge t_k + T$ and released from its buffer at time $v_k = u_k + C$. The disk rotates once every $P$ units of time, and its reading head passes the start of a new block every $L$ units; so we must have $t_k \equiv (k - 1)L \pmod P$. Since the processing is sequential, we must also have $u_k \ge v_{k-1}$ for $1 < k \le n$. There are $N$ buffers, hence $t_k \ge v_{k-N}$ for $N < k \le n$.

How large does $N$ have to be so that the finishing time $v_n$ has its minimum possible value, $T + C + (n - 1)\max(L, C)$? Give a general rule for determining the smallest such $N$. Illustrate your rule when $L = 1$, $P = 100$, $T = .5$, $n = 100$, and (a) $C = .5$; (b) $C = 1.0$; (c) $C = 1.01$; (d) $C = 1.5$; (e) $C = 2.0$; (f) $C = 2.5$; (g) $C = 10.0$; (h) $C = 50.0$; (i) $C = 200.0$.
