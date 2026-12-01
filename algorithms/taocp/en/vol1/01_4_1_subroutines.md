<!-- [Vol. 1 | Book Page 186 | PDF Page 202] -->

## 1.4. SOME FUNDAMENTAL PROGRAMMING TECHNIQUES

### 1.4.1. Subroutines

WHEN A CERTAIN task is to be performed at several different places in a program, it is usually undesirable to repeat the coding in each place. To avoid this situation, the coding (called a *subroutine*) can be put into one place only, and a few extra instructions can be added to restart the outer program properly after the subroutine is finished. Transfer of control between subroutines and main programs is called *subroutine linkage*.

Each machine has its own peculiar manner for achieving efficient subroutine linkage, usually involving special instructions. In `MIX`, the J-register is used for this purpose; our discussion will be based on `MIX` machine language, but similar remarks will apply to subroutine linkage on other computers.

Subroutines are used to save space in a program; they do not save any time, other than the time implicitly saved by having less space — for example, less time to load the program, or fewer passes necessary in the program, or better use of high-speed memory on machines with several grades of memory. The extra time taken to enter and leave a subroutine is usually negligible.

Subroutines have several other advantages. They make it easier to visualize the structure of a large and complex program; they form a logical segmentation of the entire problem, and this usually makes debugging of the program easier. Many subroutines have additional value because they can be used by people other than the programmer of the subroutine.

Most computer installations have built up a large library of useful subroutines, and such a library greatly facilitates the programming of standard computer applications that arise. A programmer should not think of this as the *only* purpose of subroutines, however; subroutines should not always be regarded as general-purpose programs to be used by the community. Special-purpose subroutines are just as important, even when they are intended to appear in only one program. Section 1.4.3.1 contains several typical examples.

The simplest subroutines are those that have only one entrance and one exit, such as the `MAXIMUM` subroutine we have already considered (see Section 1.3.2, Program M). For reference, we will recopy that program here, changing it so that a fixed number of cells, 100, is searched for the maximum:

$$
\begin{array}{llll}
\texttt{*} & \multicolumn{3}{l}{\texttt{MAXIMUM OF X[1..100]}} \\
\texttt{MAX100} & \texttt{STJ} & \texttt{EXIT} & \text{Subroutine linkage} \\
& \texttt{ENT3} & \texttt{100} & \underline{\text{M1. Initialize.}} \\
& \texttt{JMP} & \texttt{2F} & \\
\texttt{1H} & \texttt{CMPA} & \texttt{X,3} & \underline{\text{M3. Compare.}} \\
& \texttt{JGE} & \texttt{*+3} & \\
\texttt{2H} & \texttt{ENT2} & \texttt{0,3} & \underline{\text{M4. Change $m$.}} \\
& \texttt{LDA} & \texttt{X,3} & \text{New maximum found} \\
& \texttt{DEC3} & \texttt{1} & \underline{\text{M5. Decrease $k$.}} \\
& \texttt{J3P} & \texttt{1B} & \underline{\text{M2. All tested?}} \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*} & \text{Return to main program.}\quad\blacksquare
\end{array}
\tag{1}
$$

<!-- [Vol. 1 | Book Page 187 | PDF Page 203] -->

In a larger program containing this coding as a subroutine, the single instruction “`JMP MAX100`” would cause register A to be set to the current maximum value of locations $\texttt{X} + 1$ through $\texttt{X} + 100$, and the position of the maximum would appear in $\text{rI2}$. Subroutine linkage in this case is achieved by the instructions “`MAX100 STJ EXIT`” and, later, “`EXIT JMP *`”. Because of the way the J-register operates, the exit instruction will then jump to the location following the place where the original reference to `MAX100` was made.

> *Newer computers, such as the machine `MMIX` that is destined to replace `MIX`, have better ways to remember return addresses. The main difference is that program instructions are no longer modified in memory; the relevant information is kept in registers or in a special array, not within the program itself. (See exercise 7.) The next edition of this book will adopt the modern view, but for now we will stick to the old-time practice of self-modifying code.*

It is not hard to obtain *quantitative* statements about the amount of code saved and the amount of time lost when subroutines are used. Suppose that a piece of coding requires $k$ locations and that it appears in $m$ places in the program. Rewriting this as a subroutine, we need an extra instruction `STJ` and an exit line for the subroutine, plus a single `JMP` instruction in each of the $m$ places where the subroutine is called. This gives a total of $m + k + 2$ locations, rather than $mk$, so the amount saved is

$$
(m - 1)(k - 1) - 3. \tag{2}
$$

If $k$ is 1 or $m$ is 1 we cannot possibly save any space by using subroutines; this, of course, is obvious. If $k$ is 2, $m$ must be greater than 4 in order to gain, etc.

The amount of time lost is the time taken for the extra `JMP`, `STJ`, and `JMP` instructions, which are not present if the subroutine is not used; therefore if the subroutine is used $t$ times during a run of the program, $4t$ extra cycles of time are required.

These estimates must be taken with a grain of salt, because they were given for an idealized situation. Many subroutines cannot be called simply with a single `JMP` instruction. Furthermore, if the coding is repeated in many parts of a program, without using a subroutine approach, the coding for each part can be customized to take advantage of special characteristics of the particular part of the program in which it lies. With a subroutine, on the other hand, the coding must be written for the most general case, not a specific case, and this will often add several additional instructions.

When a subroutine is written to handle a general case, it is expressed in terms of *parameters*. Parameters are values that govern the subroutine's actions; they are subject to change from one call of the subroutine to another.

The coding in the outside program that transfers control to the subroutine and gets it properly started is known as the *calling sequence*. Particular values of parameters, supplied when the subroutine is called, are known as *arguments*. With our `MAX100` subroutine, the calling sequence is simply “`JMP MAX100`”, but

<!-- [Vol. 1 | Book Page 188 | PDF Page 204] -->

a longer calling sequence is generally necessary when arguments must be supplied. For example, Program 1.3.2M is a generalization of `MAX100` that finds the maximum of the first $n$ elements of the table. The parameter $n$ appears in index register 1, and its calling sequence

$$
\begin{array}{ll}
\texttt{LD1} & \texttt{=}n\texttt{=} \\
\texttt{JMP} & \texttt{MAXIMUM}
\end{array}
\qquad \text{or} \qquad
\begin{array}{ll}
\texttt{ENT1} & n \\
\texttt{JMP} & \texttt{MAXIMUM}
\end{array}
$$

involves two steps.

If the calling sequence takes $c$ memory locations, formula (2) for the amount of space saved changes to

$$
(m - 1)(k - c) - \text{constant} \tag{3}
$$

and the time lost for subroutine linkage is slightly increased.

A further correction to the formulas above can be necessary because certain registers might need to be saved and restored. For example, in the `MAX100` subroutine, we must remember that by writing “`JMP MAX100`” we are not only getting the maximum value in register A and its position in register I2; we are also setting register I3 to zero. A subroutine may destroy register contents, and this must be kept in mind. In order to prevent `MAX100` from changing the setting of $\text{rI3}$, it would be necessary to include additional instructions. The shortest and fastest way to do this with `MIX` would be to insert the instruction “`ST3 3F(0:2)`” just after `MAX100` and then “`3H ENT3 *`” just before `EXIT`. The net cost would be an extra two lines of code, plus three machine cycles on every call of the subroutine.

A subroutine may be regarded as an *extension* of the computer's machine language. With the `MAX100` subroutine in memory, we now have a single instruction (namely, “`JMP MAX100`”) that is a maximum-finder. It is important to define the effect of each subroutine just as carefully as the machine language operators themselves have been defined; a programmer should therefore be sure to write down the characteristics of each subroutine, even though nobody else will be making use of the routine or its specification. In the case of `MAXIMUM` as given in Section 1.3.2, the characteristics are as follows:

$$
\left.\begin{aligned}
\text{Calling sequence:} &\quad \texttt{JMP MAXIMUM}. \\
\text{Entry conditions:} &\quad \text{rI1} = n;\quad \text{assume that } n \ge 1. \\
\text{Exit conditions:} &\quad \text{rA} = \max_{1 \le k \le n} \texttt{CONTENTS(X}+k\texttt{)} = \texttt{CONTENTS(X}+\text{rI2}\texttt{)}; \\
&\quad \text{rI3} = 0;\text{ rJ and CI are also affected.}
\end{aligned}\quad\right\} \tag{4}
$$

(We will customarily omit mention of the fact that register J and the comparison indicator are affected by a subroutine; it has been mentioned here only for completeness.) Note that $\text{rX}$ and $\text{rI1}$ are unaffected by the action of the subroutine, for otherwise these registers would have been mentioned in the exit conditions. A specification should also mention all memory locations external to the subroutine that might be affected; in this case the specification allows us to conclude that nothing has been stored, since (4) doesn't say anything about changes to memory.

<!-- [Vol. 1 | Book Page 189 | PDF Page 205] -->

Now let's consider *multiple entrances* to subroutines. Suppose we have a program that requires the general subroutine `MAXIMUM`, but it usually wants to use the special case `MAX100` in which $n = 100$. The two can be combined as follows:

$$
\begin{array}{llll}
\texttt{MAX100} & \texttt{ENT3} & \texttt{100} & \text{First entrance} \\
\texttt{MAXN} & \texttt{STJ} & \texttt{EXIT} & \text{Second entrance} \\
& \texttt{JMP} & \texttt{2F} & \text{Continue as in (1).} \\
\cdots & & & \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*} & \text{Return to main program.}\quad\blacksquare
\end{array}
\tag{5}
$$

Subroutine (5) is essentially the same as (1), with the first two instructions interchanged; we have used the fact that “`ENT3`” does not change the setting of the J-register. If we wanted to add a *third* entrance, `MAX50`, to this subroutine, we could insert the code

$$
\begin{array}{lll}
\texttt{MAX50} & \texttt{ENT3} & \texttt{50} \\
& \texttt{JSJ} & \texttt{MAXN}
\end{array}
\tag{6}
$$

at the beginning. (Recall that “`JSJ`” means jump without changing register J.)

When the number of parameters is small, it is often desirable to transmit them to a subroutine either by having them in convenient registers (as we have used $\text{rI3}$ to hold the parameter $n$ in `MAXN` and as we used $\text{rI1}$ to hold the parameter $n$ in `MAXIMUM`), or by storing them in fixed memory cells.

Another convenient way to supply arguments is simply to list them *after* the `JMP` instruction; the subroutine can refer to its parameters because it knows the J-register setting. For example, if we wanted to make the calling sequence for `MAXN` be

$$
\begin{array}{ll}
\texttt{JMP} & \texttt{MAXN} \\
\texttt{CON} & n
\end{array}
\tag{7}
$$

then the subroutine could be written as follows:

$$
\begin{array}{llll}
\texttt{MAXN} & \texttt{STJ} & \texttt{*+1} & \\
& \texttt{ENT1} & \texttt{*} & \text{rI1} \leftarrow \text{rJ}. \\
& \texttt{LD3} & \texttt{0,1} & \text{rI3} \leftarrow n. \\
& \texttt{JMP} & \texttt{2F} & \text{Continue as in (1).} \\
\cdots & & & \\
& \texttt{J3P} & \texttt{1B} & \\
& \texttt{JMP} & \texttt{1,1} & \text{Return.}\quad\blacksquare
\end{array}
\tag{8}
$$

On machines like System/360, for which linkage is ordinarily done by putting the exit location in an index register, a convention like this is particularly convenient. It is also useful when a subroutine needs many arguments, or when a program has been written by a compiler. The technique of multiple entrances that we used above often fails in this case, however. We could “fake it” by writing

$$
\begin{array}{lll}
\texttt{MAX100} & \texttt{STJ} & \texttt{1F} \\
& \texttt{JMP} & \texttt{MAXN} \\
& \texttt{CON} & \texttt{100} \\
\texttt{1H} & \texttt{JMP} & \texttt{*}
\end{array}
$$

but this is not as attractive as (5).

<!-- [Vol. 1 | Book Page 190 | PDF Page 206] -->

A technique similar to that of listing arguments after the jump is normally used for subroutines with *multiple exits*. Multiple exit means that we want the subroutine to return to one of several different locations, depending on conditions detected by the subroutine. In the strictest sense, the location to which a subroutine exits is a parameter; so if there are several places to which it might exit, depending on the circumstances, they should be supplied as arguments. Our final example of the “maximum” subroutine will have two entrances and two exits. The calling sequence is:

$$
\begin{array}{l@{\qquad\qquad}l}
\multicolumn{1}{c}{\text{For general } n} & \multicolumn{1}{c}{\text{For } n = 100} \\[4pt]
\texttt{ENT3}\quad n & \\
\texttt{JMP}\quad\ \texttt{MAXN} & \texttt{JMP}\quad\ \texttt{MAX100} \\
\text{Exit here if } \max \le 0 \text{ or } \max \ge \text{rX}. & \text{Exit here if } \max \le 0 \text{ or } \max \ge \text{rX}. \\
\text{Exit here if } 0 < \max < \text{rX}. & \text{Exit here if } 0 < \max < \text{rX}.
\end{array}
$$

(In other words, exit is made to the location *two* past the jump when the maximum value is positive and less than the contents of register X.) The subroutine for these conditions is easily written:

$$
\begin{array}{llll}
\texttt{MAX100} & \texttt{ENT3} & \texttt{100} & \text{Entrance for } n = 100 \\
\texttt{MAXN} & \texttt{STJ} & \texttt{EXIT} & \text{Entrance for general } n \\
& \texttt{JMP} & \texttt{2F} & \text{Continue as in (1).} \\
\cdots & & & \\
& \texttt{J3P} & \texttt{1B} & \\
& \texttt{JANP} & \texttt{EXIT} & \text{Take normal exit if the max is } \le 0. \\
& \texttt{STX} & \texttt{TEMP} & \\
& \texttt{CMPA} & \texttt{TEMP} & \\
& \texttt{JGE} & \texttt{EXIT} & \text{Take normal exit if the max is } \ge \text{rX}. \\
& \texttt{ENT3} & \texttt{1} & \text{Otherwise take the second exit.} \\
\texttt{EXIT} & \texttt{JMP} & \texttt{*,3} & \text{Return to proper place.}\quad\blacksquare
\end{array}
\tag{9}
$$

Subroutines may call on other subroutines; in complicated programs it is not unusual to have subroutine calls nested more than five deep. The only restriction that must be followed when using linkage as described here is that no subroutine may call on any other subroutine that is (directly or indirectly) calling on it. For example, consider the following scenario:

$$
\begin{array}{c|c|c|c}
\text{[Main program]} & \text{[Subroutine A]} & \text{[Subroutine B]} & \text{[Subroutine C]} \\[4pt]
\begin{array}{ll}
& \\
\vdots & \\
\texttt{JMP} & \texttt{A} \\
\vdots & \\
&
\end{array} &
\begin{array}{lll}
\texttt{A} & \texttt{STJ} & \texttt{EXITA} \\
& \vdots & \\
& \texttt{JMP} & \texttt{B} \\
& \vdots & \\
\texttt{EXITA} & \texttt{JMP} & \texttt{*}
\end{array} &
\begin{array}{lll}
\texttt{B} & \texttt{STJ} & \texttt{EXITB} \\
& \vdots & \\
& \texttt{JMP} & \texttt{C} \\
& \vdots & \\
\texttt{EXITB} & \texttt{JMP} & \texttt{*}
\end{array} &
\begin{array}{lll}
\texttt{C} & \texttt{STJ} & \texttt{EXIT C} \\
& \vdots & \\
& \texttt{JMP} & \texttt{A} \\
& \vdots & \\
\texttt{EXITC} & \texttt{JMP} & \texttt{*}
\end{array}
\end{array}
\tag{10}
$$

If the main program calls on `A`, which calls `B`, which calls `C`, and then `C` calls on `A`, the address in `EXITA` referring to the main program is destroyed, and there is no way to return to that program. A similar remark applies to all temporary storage cells and registers used by each subroutine. It is not difficult

<!-- [Vol. 1 | Book Page 191 | PDF Page 207] -->

to devise subroutine linkage conventions that will handle such recursive situations properly; Chapter 8 considers recursion in detail.

We conclude this section by discussing briefly how we might go about writing a complex and lengthy program. How can we decide what kind of subroutines we will need, and what calling sequences should be used? One successful way to determine this is to use an iterative procedure:

**Step 0** (Initial idea). First we decide vaguely upon the general plan of attack that the program will use.

**Step 1** (A rough sketch of the program). We start now by writing the “outer levels” of the program, in any convenient language. A somewhat systematic way to go about this has been described very nicely by E. W. Dijkstra, *Structured Programming* (Academic Press, 1972), Chapter 1, and by N. Wirth, *CACM* **14** (1971), 221–227. We may begin by breaking the whole program into a small number of pieces, which might be thought of temporarily as subroutines, although they are called only once. These pieces are successively refined into smaller and smaller parts, having correspondingly simpler jobs to do. Whenever some computational task arises that seems likely to occur elsewhere or that has already occurred elsewhere, we define a subroutine (a real one) to do that job. We do not write the subroutine at this point; we continue writing the main program, assuming that the subroutine has performed its task. Finally, when the main program has been sketched, we tackle the subroutines in turn, trying to take the most complex subroutines first and then their sub-subroutines, etc. In this manner we will come up with a list of subroutines. The actual function of each subroutine has probably already changed several times, so that the first parts of our sketch will by now be incorrect; but that is no problem, it is merely a sketch. For each subroutine we now have a reasonably good idea about how it will be called and how general-purpose it should be. It usually pays to extend the generality of each subroutine a little.

**Step 2** (First working program). This step goes in the opposite direction from step 1. We now write in computer language, say `MIXAL` or `PL/MIX` or a higher-level language; we start this time with the lowest level subroutines, and do the main program last. As far as possible, we try never to write any instructions that call a subroutine before the subroutine itself has been coded. (In step 1, we tried the opposite, never considering a subroutine until all of its calls had been written.)

As more and more subroutines are written during this process, our confidence gradually grows, since we are continually extending the power of the machine we are programming. After an individual subroutine is coded, we should immediately prepare a complete description of what it does, and what its calling sequences are, as in (4). It is also important not to overlay temporary storage cells; it may very well be disastrous if every subroutine refers to location `TEMP`, although when preparing the sketch in step 1, it was convenient not to worry about such problems. An obvious way to overcome overlay worries is to have each subroutine use only its own temporary storage, but if this is too wasteful

<!-- [Vol. 1 | Book Page 192 | PDF Page 208] -->

of space, another scheme that does fairly well is to name the cells `TEMP1`, `TEMP2`, etc.; the numbering within a subroutine starts with $\texttt{TEMP}j$, where $j$ is one higher than the greatest number used by any of the sub-subroutines of this subroutine.

**Step 3** (Reexamination). The result of step 2 should be very nearly a working program, but it may be possible to improve on it. A good way is to reverse direction again, studying for each subroutine *all* of the calls made on it. It may well be that the subroutine should be enlarged to do some of the more common things that are always done by the outside routine just before or after it uses the subroutine. Perhaps several subroutines should be merged into one; or perhaps a subroutine is called only once and should not be a subroutine at all. (Perhaps a subroutine is never called and can be dispensed with entirely.)

At this point, it is often a good idea to scrap everything and start over again at step 1! This is not intended to be a facetious remark; the time spent in getting this far has not been wasted, for we have learned a great deal about the problem. With hindsight, we will probably have discovered several improvements that could be made to the program's overall organization. There's no reason to be afraid to go back to step 1 — it will be much easier to go through steps 2 and 3 again, now that a similar program has been done already. Moreover, we will quite probably save as much debugging time later on as it will take to rewrite everything. Some of the best computer programs ever written owe much of their success to the fact that all the work was unintentionally lost, at about this stage, and the authors had to begin again.

On the other hand, there is probably never a point when a complex computer program cannot be improved somehow, so steps 1 and 2 should not be repeated indefinitely. When significant improvement can clearly be made, it is well worth the additional time required to start over, but eventually a point of diminishing returns is reached.

**Step 4** (Debugging). After a final polishing of the program, including perhaps the allocation of storage and other last-minute details, it is time to look at it in still another direction from the three that were used in steps 1, 2, and 3 — now we study the program in the order in which the computer will *perform* it. This may be done by hand or, of course, by machine. The author has found it quite helpful at this point to make use of system routines that trace each instruction the first two times it is executed; it is important to rethink the ideas underlying the program and to check that everything is actually taking place as expected.

Debugging is an art that needs much further study, and the way to approach it is highly dependent on the facilities available at each computer installation. A good start towards effective debugging is often the preparation of appropriate test data. The most effective debugging techniques seem to be those that are designed and built into the program itself — many of today's best programmers will devote nearly half of their programs to facilitating the debugging process in the other half; the first half, which usually consists of fairly straightforward routines that display relevant information in a readable format, will eventually be thrown away, but the net result is a surprising gain in productivity.

<!-- [Vol. 1 | Book Page 193 | PDF Page 209] -->

Another good debugging practice is to keep a record of every mistake made. Even though this will probably be quite embarrassing, such information is invaluable to anyone doing research on the debugging problem, and it will also help you learn how to reduce the number of future errors.

*Note:* The author wrote most of the preceding comments in 1964, after he had successfully completed several medium-sized software projects but before he had developed a mature programming style. Later, during the 1980s, he learned that an additional technique, called *structured documentation* or *literate programming*, is probably even more important. A summary of his current beliefs about the best way to write programs of all kinds appears in the book *Literate Programming* (Cambridge Univ. Press, first published in 1992). Incidentally, Chapter 11 of that book contains a detailed record of all bugs removed from the $\text{\TeX}$ program during the period 1978–1991.

> *Up to a point it is better to let the snags [bugs] be there*
> *than to spend such time in design that there are none*
> *(how many decades would this course take?).*
> — A. M. TURING, Proposals for ACE (1945)

### EXERCISES

**1.** $[10]$ State the characteristics of subroutine (5), just as (4) gives the characteristics of Subroutine 1.3.2M.

**2.** $[10]$ Suggest code to substitute for (6) without using the `JSJ` instruction.

**3.** $[M15]$ Complete the information in (4) by stating precisely what happens to register J and the comparison indicator as a result of the subroutine; state also what happens if register I1 is not positive.

► **4.** $[21]$ Write a subroutine that generalizes `MAXN` by finding the maximum value of $\texttt{X[}a\texttt{]}, \texttt{X[}a+r\texttt{]}, \texttt{X[}a+2r\texttt{]}, \dots, \texttt{X[}n\texttt{]}$, where $r$ and $n$ are parameters and $a$ is the smallest positive number with $a \equiv n$ (modulo $r$), namely $a = 1 + (n - 1) \bmod r$. Give a special entrance for the case $r = 1$. List the characteristics of your subroutine, as in (4).

**5.** $[21]$ Suppose `MIX` did not have a J-register. Invent a means for subroutine linkage that does not use register J, and give an example of your invention by writing a `MAX100` subroutine effectively equivalent to (1). State the characteristics of this subroutine in a fashion similar to (4). (Retain `MIX`'s conventions of self-modifying code.)

► **6.** $[26]$ Suppose `MIX` did not have a `MOVE` operator. Write a subroutine entitled `MOVE` such that the calling sequence “`JMP MOVE; NOP A,I(F)`” has an effect just the same as “`MOVE A,I(F)`” if the latter were admissible. The only differences should be the effect on register J and the fact that the time to execute the subroutine will be somewhat longer.

► **7.** $[20]$ Why is self-modifying code now frowned on?
