<!-- [Vol. 1 | Book Page 124 | PDF Page 140] -->

## 1.3. `MIX`

IN MANY PLACES throughout this book we will have occasion to refer to a computer's internal machine language. The machine we use is a mythical computer called "`MIX`." `MIX` is very much like nearly every computer of the 1960s and 1970s, except that it is, perhaps, nicer. The language of `MIX` has been designed to be powerful enough to allow brief programs to be written for most algorithms, yet simple enough so that its operations are easily learned.

The reader is urged to study this section carefully, since `MIX` language appears in so many parts of this book. There should be no hesitation about learning a machine language; indeed, the author once found it not uncommon to be writing programs in a half dozen different machine languages during the same week! Everyone with more than a casual interest in computers will probably get to know at least one machine language sooner or later. `MIX` has been specially designed to preserve the simplest aspects of historic computers, so that its characteristics are easy to assimilate.

🚧 *However, it must be admitted that `MIX` is now quite obsolete. Therefore `MIX` will be replaced in subsequent editions of this book by a new machine called `MMIX`, the 2009. `MMIX` will be a so-called reduced instruction set computer (RISC), which will do arithmetic on 64-bit words. It will be even nicer than `MIX`, and it will be similar to machines that have become dominant during the 1990s.*

*The task of converting everything in this book from `MIX` to `MMIX` will take a long time; volunteers are solicited to help with that conversion process. Meanwhile, the author hopes that people will be content to live for a few more years with the old-fashioned `MIX` architecture — which is still worth knowing, because it helps to provide a context for subsequent developments.*

### 1.3.1. Description of `MIX`

`MIX` is the world's first polyunsaturated computer. Like most machines, it has an identifying number — the 1009. This number was found by taking 16 actual computers very similar to `MIX` and on which `MIX` could easily be simulated, then averaging their numbers with equal weight:

$$\begin{aligned}
\bigl\lfloor (360 + 650 + 709 &+ 7070 + \text{U3} + \text{SS80} + 1107 + 1604 + \text{G20} + \text{B220} \\
&+ \text{S2000} + 920 + 601 + \text{H800} + \text{PDP-4} + \text{II})/16 \bigr\rfloor = 1009.
\end{aligned} \tag{1}$$

The same number may also be obtained in a simpler way by taking Roman numerals.

`MIX` has a peculiar property in that it is both binary and decimal at the same time. *`MIX` programmers don't actually know whether they are programming a machine with base $2$ or base $10$ arithmetic.* Therefore algorithms written in `MIX` can be used on either type of machine with little change, and `MIX` can be simulated easily on either type of machine. Programmers who are accustomed to a binary machine can think of `MIX` as binary; those accustomed to decimal may regard `MIX` as decimal. Programmers from another planet might choose to think of `MIX` as a ternary computer.

<!-- [Vol. 1 | Book Page 125 | PDF Page 141] -->

**Words.** The basic unit of information is a *byte*. Each byte contains an *unspecified* amount of information, but it must be capable of holding at least $64$ distinct values. That is, we know that any number between $0$ and $63$, inclusive, can be contained in one byte. Furthermore, each byte contains *at most* $100$ distinct values. On a binary computer a byte must therefore be composed of six bits; on a decimal computer we have two digits per byte.\*

Programs expressed in `MIX`'s language should be written so that no more than sixty-four values are ever assumed for a byte. If we wish to treat the number $80$, we should always leave two adjacent bytes for expressing it, even though one byte is sufficient on a decimal computer. *An algorithm in `MIX` should work properly regardless of how big a byte is.* Although it is quite possible to write programs that depend on the byte size, such actions are anathema to the spirit of this book; the only legitimate programs are those that would give correct results with all byte sizes. It is usually not hard to abide by this ground rule, and we will thereby find that programming a decimal computer isn't so different from programming a binary one after all.

Two adjacent bytes can express the numbers $0$ through $4095$.  
Three adjacent bytes can express the numbers $0$ through $262{,}143$.  
Four adjacent bytes can express the numbers $0$ through $16{,}777{,}215$.  
Five adjacent bytes can express the numbers $0$ through $1{,}073{,}741{,}823$.

*A computer word consists of five bytes and a sign.* The sign portion has only two possible values, $+$ and $-$.

**Registers.** There are nine registers in `MIX` (see Fig. 13):
- The A-register (Accumulator) consists of five bytes and a sign.
- The X-register (Extension), likewise, comprises five bytes and a sign.
- The I-registers (Index registers) I1, I2, I3, I4, I5, and I6 each hold two bytes together with a sign.
- The J-register (Jump address) holds two bytes; it behaves as if its sign is always $+$.

We shall use a small letter "r", prefixed to the name, to identify a `MIX` register. Thus, "rA" means "register A."

The A-register has many uses, especially for arithmetic and for operating on data. The X-register is an extension on the "right-hand side" of rA, and it is used in connection with rA to hold ten bytes of a product or dividend, or it can be used to hold information shifted to the right out of rA. The index registers rI1, rI2, rI3, rI4, rI5, and rI6 are used primarily for counting and for referencing variable memory addresses. The J-register always holds the address of the instruction following the most recent "jump" operation, and it is primarily used in connection with subroutines.

---

\* Since 1975 or so, the word "byte" has come to mean a sequence of precisely eight binary bits, capable of representing the numbers $0$ to $255$. Real-world bytes are therefore larger than the bytes of the hypothetical `MIX` machine; indeed, `MIX`'s old-style bytes are just barely bigger than nybbles. When we speak of bytes in connection with `MIX` we shall confine ourselves to the former sense of the word, harking back to the days when bytes were not yet standardized.

<!-- [Vol. 1 | Book Page 126 | PDF Page 142] -->

![Fig. 13. The MIX computer.](../../assets/vol1/fig_01_13_mix_computer.png)

**Fig. 13.** The `MIX` computer.

Besides its registers, `MIX` contains
- an *overflow toggle* (a single bit that is either "on" or "off");
- a *comparison indicator* (having three values: `LESS`, `EQUAL`, or `GREATER`);
- *memory* ($4000$ words of storage, each word with five bytes and a sign);
- and *input-output devices* (cards, tapes, disks, etc.).

**Partial fields of words.** The five bytes and sign of a computer word are numbered as follows:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
0 & 1 & 2 & 3 & 4 & 5 \\
\hline
\pm & \text{Byte} & \text{Byte} & \text{Byte} & \text{Byte} & \text{Byte} \\
\hline
\end{array}\,. \tag{2}$$

<!-- [Vol. 1 | Book Page 127 | PDF Page 143] -->

Most of the instructions allow a programmer to use only part of a word if desired. In such cases a nonstandard "field specification" can be given. The allowable fields are those that are adjacent in a computer word, and they are represented by $(L:R)$, where $L$ is the number of the left-hand part and $R$ is the number of the right-hand part of the field. Examples of field specifications are:
- $(0:0)$, the sign only.
- $(0:2)$, the sign and the first two bytes.
- $(0:5)$, the whole word; this is the most common field specification.
- $(1:5)$, the whole word except for the sign.
- $(4:4)$, the fourth byte only.
- $(4:5)$, the two least significant bytes.

The use of field specifications varies slightly from instruction to instruction, and it will be explained in detail for each instruction where it applies. Each field specification $(L:R)$ is actually represented inside the machine by the single number $8L + R$; notice that this number fits easily in one byte.

**Instruction format.** Computer words used for instructions have the following form:

$$\begin{array}{|c|c|c|c|c|c|}
\hline
0 & 1 & 2 & 3 & 4 & 5 \\
\hline
\pm & \text{A} & \text{A} & \text{I} & \text{F} & \text{C} \\
\hline
\end{array}\,. \tag{3}$$

The rightmost byte, $\text{C}$, is the *operation code* telling what operation is to be performed. For example, $\text{C} = 8$ specifies the operation `LDA`, "load the A register."

The $\text{F}$-byte holds a *modification* of the operation code. It is usually a field specification $(L:R) = 8L + R$; for example, if $\text{C} = 8$ and $\text{F} = 11$, the operation is "load the A-register with the $(1:3)$ field." Sometimes $\text{F}$ is used for other purposes; on input-output instructions, for example, $\text{F}$ is the number of the relevant input or output unit.

The left-hand portion of the instruction, $\pm\text{AA}$, is the *address*. (Notice that the sign is part of the address.) The $\text{I}$-field, which comes next to the address, is the *index specification*, which may be used to modify the effective address. If $\text{I} = 0$, the address $\pm\text{AA}$ is used without change; otherwise $\text{I}$ should contain a number $i$ between $1$ and $6$, and the contents of index register $\text{I}i$ are added algebraically to $\pm\text{AA}$ before the instruction is carried out; the result is used as the address. This indexing process takes place on *every* instruction. We will use the letter $\text{M}$ to indicate the address after any specified indexing has occurred. (If the addition of the index register to the address $\pm\text{AA}$ yields a result that does not fit in two bytes, the value of $\text{M}$ is undefined.)

In most instructions, $\text{M}$ will refer to a memory cell. The terms "memory cell" and "memory location" are used almost interchangeably in this book. We assume that there are $4000$ memory cells, numbered from $0$ to $3999$; hence every memory location can be addressed with two bytes. For every instruction in which $\text{M}$ refers to a memory cell we must have $0 \le \text{M} \le 3999$, and in this case we will write `CONTENTS(M)` to denote the value stored in memory location $\text{M}$.

<!-- [Vol. 1 | Book Page 128 | PDF Page 144] -->

On certain instructions, the "address" $\text{M}$ has another significance, and it may even be negative. Thus, one instruction adds $\text{M}$ to an index register, and such an operation takes account of the sign of $\text{M}$.

**Notation.** To discuss instructions in a readable manner, we will use the notation

$$\texttt{OP}\quad \texttt{ADDRESS,I(F)} \tag{4}$$

to denote an instruction like $(3)$. Here `OP` is a symbolic name given to the operation code (the $\text{C}$-part) of the instruction; `ADDRESS` is the $\pm\text{AA}$ portion; `I` and `F` represent the $\text{I}$- and $\text{F}$-fields, respectively.

If `I` is zero, the "`,I`" is omitted. If `F` is the *normal* $\text{F}$-specification for this particular operator, the "`(F)`" need not be written. The normal $\text{F}$-specification for almost all operators is $(0:5)$, representing a whole word. If a different $\text{F}$ is normal, it will be mentioned explicitly when we discuss a particular operator.

For example, the instruction to load a number into the accumulator is called `LDA` and it is operation code number $8$. We have

$$\begin{array}{l@{\qquad\qquad}c}
\text{Conventional representation} & \text{Actual numeric instruction} \\[4pt]
\begin{array}{ll}
\texttt{LDA} & \texttt{2000,2(0:3)} \\[2pt]
\texttt{LDA} & \texttt{2000,2(1:3)} \\[2pt]
\texttt{LDA} & \texttt{2000(1:3)} \\[2pt]
\texttt{LDA} & \texttt{2000} \\[2pt]
\texttt{LDA} & \texttt{-2000,4}
\end{array}
&
\begin{array}{|c|c|c|c|c|}
\hline
+ & 2000 & 2 & 3 & 8 \\
\hline
+ & 2000 & 2 & 11 & 8 \\
\hline
+ & 2000 & 0 & 11 & 8 \\
\hline
+ & 2000 & 0 & 5 & 8 \\
\hline
- & 2000 & 4 & 5 & 8 \\
\hline
\end{array}
\end{array} \tag{5}$$

The instruction "`LDA 2000,2(0:3)`" may be read "Load A with the contents of location $2000$ indexed by $2$, the zero-three field."

To represent the numerical contents of a `MIX` word, we will always use a box notation like that above. Notice that in the word

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 2000 & 2 & 3 & 8 \\
\hline
\end{array}$$

the number $+2000$ is shown filling two adjacent bytes and sign; the actual contents of byte $(1:1)$ and of byte $(2:2)$ will vary from one `MIX` computer to another, since byte size is variable. As a further example of this notation for `MIX` words, the diagram

$$\begin{array}{|c|c|c|}
\hline
- & 10000 & 3000 \\
\hline
\end{array}$$

represents a word with two fields, a three-byte-plus-sign field containing $-10000$ and a two-byte field containing $3000$. When a word is split into more than one field, it is said to be "packed."

**Rules for each instruction.** The remarks following $(3)$ above have defined the quantities $\text{M}$, $\text{F}$, and $\text{C}$ for every word used as an instruction. We will now define the actions corresponding to each instruction.

<!-- [Vol. 1 | Book Page 129 | PDF Page 145] -->

**Loading operators.**

- `LDA` (load A). $\text{C} = 8$; $\text{F} = \text{field}$.  
The specified field of `CONTENTS(M)` replaces the previous contents of register A.

On all operations where a partial field is used as an input, the sign is used if it is a part of the field, otherwise the sign $+$ is understood. The field is shifted over to the right-hand part of the register as it is loaded.

*Examples:* If $\text{F}$ is the normal field specification $(0:5)$, everything in location $\text{M}$ is copied into rA. If $\text{F}$ is $(1:5)$, the absolute value of `CONTENTS(M)` is loaded with a plus sign. If $\text{M}$ contains an *instruction* word and if $\text{F}$ is $(0:2)$, the "$\pm\text{AA}$" field is loaded as

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & 0 & 0 & 0 & \text{A} & \text{A} \\
\hline
\end{array}\,.$$

Suppose location $2000$ contains the word

$$\begin{array}{|c|c|c|c|c|}
\hline
- & 80 & 3 & 5 & 4 \\
\hline
\end{array}\,; \tag{6}$$

then we get the following results from loading various partial fields:

$$\begin{array}{l@{\qquad}c}
\text{Instruction} & \text{Contents of rA afterwards} \\[4pt]
\begin{array}{ll}
\texttt{LDA} & \texttt{2000} \\[2pt]
\texttt{LDA} & \texttt{2000(1:5)} \\[2pt]
\texttt{LDA} & \texttt{2000(3:5)} \\[2pt]
\texttt{LDA} & \texttt{2000(0:3)} \\[2pt]
\texttt{LDA} & \texttt{2000(4:4)} \\[2pt]
\texttt{LDA} & \texttt{2000(0:0)} \\[2pt]
\texttt{LDA} & \texttt{2000(1:1)}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{2}{c|}{80} & 3 & 5 & 4 \\
\hline
+ & \multicolumn{2}{c|}{80} & 3 & 5 & 4 \\
\hline
+ & 0 & 0 & 3 & 5 & 4 \\
\hline
- & 0 & 0 & \multicolumn{2}{c|}{80} & 3 \\
\hline
+ & 0 & 0 & 0 & 0 & 5 \\
\hline
- & 0 & 0 & 0 & 0 & 0 \\
\hline
+ & 0 & 0 & 0 & 0 & ? \\
\hline
\end{array}
\end{array}$$

(The last example has a partially unknown effect, since byte size is variable.)

- `LDX` (load X). $\text{C} = 15$; $\text{F} = \text{field}$.  
This is the same as `LDA`, except that rX is loaded instead of rA.

- `LDi` (load $i$). $\text{C} = 8 + i$; $\text{F} = \text{field}$.  
This is the same as `LDA`, except that $\text{rI}i$ is loaded instead of rA. An index register contains only two bytes (not five) and a sign; bytes $1, 2, 3$ are always assumed to be zero. The `LDi` instruction is undefined if it would result in setting bytes $1, 2,$ or $3$ to anything but zero.

In the description of all instructions, "$i$" stands for an integer, $1 \le i \le 6$. Thus, `LDi` stands for six different instructions: `LD1`, `LD2`, $\dots$, `LD6`.

- `LDAN` (load A negative). $\text{C} = 16$; $\text{F} = \text{field}$.
- `LDXN` (load X negative). $\text{C} = 23$; $\text{F} = \text{field}$.
- `LDiN` (load $i$ negative). $\text{C} = 16 + i$; $\text{F} = \text{field}$.  
These eight instructions are the same as `LDA`, `LDX`, `LDi`, respectively, except that the *opposite* sign is loaded.

<!-- [Vol. 1 | Book Page 130 | PDF Page 146] -->

**Storing operators.**

- `STA` (store A). $\text{C} = 24$; $\text{F} = \text{field}$.  
A portion of the contents of rA replaces the field of `CONTENTS(M)` specified by $\text{F}$. The other parts of `CONTENTS(M)` are unchanged.

On a *store* operation the field $\text{F}$ has the opposite significance from the *load* operation: The number of bytes in the field is taken from the right-hand of the register and shifted *left* if necessary to be inserted in the proper field of `CONTENTS(M)`. The sign is not altered unless it is part of the field. The contents of the register are not affected.

*Examples:* Suppose that location $2000$ contains

$$\begin{array}{|c|c|c|c|c|c|}
\hline
- & 1 & 2 & 3 & 4 & 5 \\
\hline
\end{array}$$

and register A contains

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 6 & 7 & 8 & 9 & 0 \\
\hline
\end{array}\,.$$

Then:

$$\begin{array}{l@{\qquad}c}
\text{Instruction} & \text{Contents of location } 2000 \text{ afterwards} \\[4pt]
\begin{array}{ll}
\texttt{STA} & \texttt{2000} \\[2pt]
\texttt{STA} & \texttt{2000(1:5)} \\[2pt]
\texttt{STA} & \texttt{2000(5:5)} \\[2pt]
\texttt{STA} & \texttt{2000(2:2)} \\[2pt]
\texttt{STA} & \texttt{2000(2:3)} \\[2pt]
\texttt{STA} & \texttt{2000(0:1)}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 6 & 7 & 8 & 9 & 0 \\
\hline
- & 6 & 7 & 8 & 9 & 0 \\
\hline
- & 1 & 2 & 3 & 4 & 0 \\
\hline
- & 1 & 0 & 3 & 4 & 5 \\
\hline
- & 1 & 9 & 0 & 4 & 5 \\
\hline
+ & 0 & 2 & 3 & 4 & 5 \\
\hline
\end{array}
\end{array}$$

- `STX` (store X). $\text{C} = 31$; $\text{F} = \text{field}$.  
Same as `STA`, except that rX is stored rather than rA.

- `STi` (store $i$). $\text{C} = 24 + i$; $\text{F} = \text{field}$.  
Same as `STA`, except that $\text{rI}i$ is stored rather than rA. Bytes $1, 2, 3$ of an index register are zero; thus if rI1 contains

$$\begin{array}{|c|c|c|}
\hline
\pm & m & n \\
\hline
\end{array}\,,$$

it behaves as though it were

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\pm & 0 & 0 & 0 & m & n \\
\hline
\end{array}\,.$$

- `STJ` (store J). $\text{C} = 32$; $\text{F} = \text{field}$.  
Same as `STi`, except that rJ is stored and its sign is always $+$.

*With `STJ` the normal field specification for $\text{F}$ is $(0:2)$, not $(0:5)$.* This is natural, since `STJ` is almost always done into the address field of an instruction.

- `STZ` (store zero). $\text{C} = 33$; $\text{F} = \text{field}$.  
Same as `STA`, except that plus zero is stored. In other words, the specified field of `CONTENTS(M)` is cleared to zero.

<!-- [Vol. 1 | Book Page 131 | PDF Page 147] -->

**Arithmetic operators.** On the add, subtract, multiply, and divide operations, a field specification is allowed. A field specification of "$(0:6)$" can be used to indicate a "floating point" operation (see Section 4.2), but few of the programs we will write for `MIX` will use this feature, since we will primarily be concerned with algorithms on integers.

The standard field specification is, as usual, $(0:5)$. Other fields are treated as in `LDA`. We will use the letter $\text{V}$ to indicate the specified field of `CONTENTS(M)`; thus, $\text{V}$ is the value that would have been loaded into register A if the operation code were `LDA`.

- `ADD`. $\text{C} = 1$; $\text{F} = \text{field}$.  
$\text{V}$ is added to rA. If the magnitude of the result is too large for register A, the overflow toggle is set on, and the remainder of the addition appearing in rA is as though a "$1$" had been carried into another register to the left of A. (Otherwise the setting of the overflow toggle is unchanged.) If the result is zero, the sign of rA is unchanged.

*Example:* The sequence of instructions below computes the sum of the five bytes of register A.

```text
STA  2000
LDA  2000(5:5)
ADD  2000(4:4)
ADD  2000(3:3)
ADD  2000(2:2)
ADD  2000(1:1)
```

This is sometimes called "sideways addition."

Overflow will occur in some `MIX` computers when it would not occur in others, because of the variable definition of byte size. We have not said that overflow will occur definitely if the value is greater than $1073741823$; overflow occurs when the magnitude of the result is greater than the contents of five bytes, depending on the byte size. One can still write programs that work properly and that give the same final answers, regardless of the byte size.

- `SUB` (subtract). $\text{C} = 2$; $\text{F} = \text{field}$.  
$\text{V}$ is subtracted from rA. (Equivalent to `ADD` but with $-\text{V}$ in place of $\text{V}$.)

- `MUL` (multiply). $\text{C} = 3$; $\text{F} = \text{field}$.  
The 10-byte product, $\text{V}$ times rA, replaces registers A and X. The signs of rA and rX are both set to the algebraic sign of the product (namely, $+$ if the signs of $\text{V}$ and rA were the same, $-$ if they were different).

- `DIV` (divide). $\text{C} = 4$; $\text{F} = \text{field}$.  
The value of rA and rX, treated as a 10-byte number with the sign of rA, is divided by the value $\text{V}$. If $\text{V} = 0$ or if the quotient is more than five bytes in magnitude (this is equivalent to the condition that $|\text{rA}| \ge |\text{V}|$), registers A and X are filled with undefined information and the overflow toggle is set on. Otherwise the quotient $\pm\lfloor|\text{rA}/\text{V}|\rfloor$ is placed in rA and the remainder $\pm(|\text{rA}| \bmod |\text{V}|)$ is placed in rX. The sign of rA afterwards is the algebraic sign of the quotient

<!-- [Vol. 1 | Book Page 132 | PDF Page 148] -->

(namely, $+$ if the signs of $\text{V}$ and rA were the same, $-$ if they were different). The sign of rX afterwards is the previous sign of rA.

*Examples of arithmetic instructions:* In most cases, arithmetic is done only with `MIX` words that are single five-byte numbers, not packed with several fields. It is, however, possible to operate arithmetically on packed `MIX` words, if some caution is used. The following examples should be studied carefully. (As before, $?$ designates an unknown value.)

$$\begin{array}{l@{\qquad}c@{\qquad}l}
& \begin{array}{|c|c|c|c|}
\hline
+ & 1234 & 1 & 150 \\
\hline
+ & 100 & 5 & 50 \\
\hline
+ & 1334 & 6 & 200 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after}
\end{array}
\\[-12pt]
\texttt{ADD\ \ 1000} & & \\[12pt]
& \begin{array}{|c|c|c|c|}
\hline
- & 1234 & 0 & 0 & 9 \\
\hline
- & 2000 & \multicolumn{2}{c|}{150} & 0 \\
\hline
+ & 766 & \multicolumn{2}{c|}{149} & ? \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after}
\end{array}
\\[-12pt]
\texttt{SUB\ \ 1000} & & \\[12pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
+ & 1 & 1 & 1 & 1 & 1 \\
\hline
+ & 1 & 1 & 1 & 1 & 1 \\
\hline
+ & 0 & 1 & 2 & 3 & 4 \\
\hline
+ & 5 & 4 & 3 & 2 & 1 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after} \\[2pt]
\text{rX after}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000} & & \\[24pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{5}{r|}{112} \\
\hline
? & 2 & ? & ? & ? & ? \\
\hline
- & \multicolumn{5}{r|}{0} \\
\hline
- & \multicolumn{5}{r|}{224} \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after} \\[2pt]
\text{rX after}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000(1:1)} & & \\[24pt]
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & 50 & 0 & \multicolumn{2}{c|}{112} & 4 \\
\hline
- & 2 & 0 & 0 & 0 & 0 \\
\hline
+ & \multicolumn{2}{c|}{100} & 0 & \multicolumn{2}{c|}{224} \\
\hline
+ & 8 & 0 & 0 & 0 & 0 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after} \\[2pt]
\text{rX after}
\end{array}
\\[-24pt]
\texttt{MUL\ \ 1000} & & \\[24pt]
& \begin{array}{|c|c|}
\hline
+ & \qquad\qquad 0 \\
\hline
? & \qquad\quad\ \, 17 \\
\hline
+ & \qquad\qquad 3 \\
\hline
+ & \qquad\qquad 5 \\
\hline
+ & \qquad\qquad 2 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{rX before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after} \\[2pt]
\text{rX after}
\end{array}
\\[-24pt]
\texttt{DIV\ \ 1000} & &
\end{array}$$

<!-- [Vol. 1 | Book Page 133 | PDF Page 149] -->

$$\begin{array}{l@{\qquad}c@{\qquad}l}
& \begin{array}{|c|c|c|c|c|c|}
\hline
- & \multicolumn{4}{c}{} & 0 \\
\hline
+ & \multicolumn{2}{c|}{1235} & 0 & 3 & 1 \\
\hline
- & 0 & 0 & 0 & 2 & 0 \\
\hline
+ & 0 & \multicolumn{2}{c|}{617} & ? & ? \\
\hline
- & 0 & 0 & 0 & ? & 1 \\
\hline
\end{array}
&
\begin{array}{l}
\text{rA before} \\[2pt]
\text{rX before} \\[2pt]
\text{Cell } 1000 \\[2pt]
\text{rA after} \\[2pt]
\text{rX after}
\end{array}
\\[-24pt]
\texttt{DIV\ \ 1000} & &
\end{array}$$

(These examples have been prepared with the philosophy that it is better to give a complete, baffling description than an incomplete, straightforward one.)

**Address transfer operators.** In the following operations, the (possibly indexed) "address" $\text{M}$ is used as a signed number, not as the address of a cell in memory.

- `ENTA` (enter A). $\text{C} = 48$; $\text{F} = 2$.  
The quantity $\text{M}$ is loaded into rA. The action is equivalent to "`LDA`" from a memory word containing the signed value of $\text{M}$. If $\text{M} = 0$, the sign of the instruction is loaded.

*Examples:* "`ENTA 0`" sets rA to zeros, with a $+$ sign. "`ENTA 0,1`" sets rA to the current contents of index register 1, except that $-0$ is changed to $+0$. "`ENTA -0,1`" is similar, except that $+0$ is changed to $-0$.

- `ENTX` (enter X). $\text{C} = 55$; $\text{F} = 2$.
- `ENTi` (enter $i$). $\text{C} = 48 + i$; $\text{F} = 2$.  
Analogous to `ENTA`, loading the appropriate register.

- `ENNA` (enter negative A). $\text{C} = 48$; $\text{F} = 3$.
- `ENNX` (enter negative X). $\text{C} = 55$; $\text{F} = 3$.
- `ENNi` (enter negative $i$). $\text{C} = 48 + i$; $\text{F} = 3$.  
Same as `ENTA`, `ENTX`, and `ENTi`, except that the opposite sign is loaded.

*Example:* "`ENN3 0,3`" replaces rI3 by its negative, although $-0$ remains $-0$.

- `INCA` (increase A). $\text{C} = 48$; $\text{F} = 0$.  
The quantity $\text{M}$ is added to rA; the action is equivalent to "`ADD`" from a memory word containing the value of $\text{M}$. Overflow is possible and it is treated just as in `ADD`.

*Example:* "`INCA 1`" increases the value of rA by one.

- `INCX` (increase X). $\text{C} = 55$; $\text{F} = 0$.  
The quantity $\text{M}$ is added to rX. If overflow occurs, the action is equivalent to `ADD`, except that rX is used instead of rA. Register A is never affected by this instruction.

- `INCi` (increase $i$). $\text{C} = 48 + i$; $\text{F} = 0$.  
Add $\text{M}$ to $\text{rI}i$. Overflow must not occur; if $\text{M} + \text{rI}i$ doesn't fit in two bytes, the result of this instruction is undefined.

<!-- [Vol. 1 | Book Page 134 | PDF Page 150] -->

- `DECA` (decrease A). $\text{C} = 48$; $\text{F} = 1$.
- `DECX` (decrease X). $\text{C} = 55$; $\text{F} = 1$.
- `DECi` (decrease $i$). $\text{C} = 48 + i$; $\text{F} = 1$.  
These eight instructions are the same as `INCA`, `INCX`, and `INCi`, respectively, except that $\text{M}$ is subtracted from the register rather than added.

Notice that the operation code $\text{C}$ is the same for `ENTA`, `ENNA`, `INCA`, and `DECA`; the $\text{F}$-field is used to distinguish the various operations from each other.

**Comparison operators.** `MIX`'s comparison operators all compare the value contained in a register with a value contained in memory. The comparison indicator is then set to `LESS`, `EQUAL`, or `GREATER` according to whether the value of the register is less than, equal to, or greater than the value of the memory cell. A minus zero is *equal to* a plus zero.

- `CMPA` (compare A). $\text{C} = 56$; $\text{F} = \text{field}$.  
The specified field of A is compared with the *same* field of `CONTENTS(M)`. If $\text{F}$ does not include the sign position, the fields are both considered nonnegative; otherwise the sign is taken into account in the comparison. (An equal comparison always occurs when $\text{F}$ is $(0:0)$, since minus zero equals plus zero.)

- `CMPX` (compare X). $\text{C} = 63$; $\text{F} = \text{field}$.  
This is analogous to `CMPA`.

- `CMPi` (compare $i$). $\text{C} = 56 + i$; $\text{F} = \text{field}$.  
Analogous to `CMPA`. Bytes $1, 2,$ and $3$ of the index register are treated as zero in the comparison. (Thus if $\text{F} = (1:2)$, the result cannot be `GREATER`.)

**Jump operators.** Instructions are ordinarily executed in sequential order; in other words, the command that is performed after the command in location $\text{P}$ is usually the one found in location $\text{P} + 1$. But several "jump" instructions allow this sequence to be interrupted. When a typical jump takes place, the J-register is set to the address of the next instruction (that is, to the address of the instruction that would have been next if we hadn't jumped). A "store J" instruction then can be used by the programmer, if desired, to set the address field of another command that will later be used to return to the original place in the program. The J-register is changed whenever a jump actually occurs in a program, except when the jump operator is `JSJ`, and it is never changed by non-jumps.

- `JMP` (jump). $\text{C} = 39$; $\text{F} = 0$.  
Unconditional jump: The next instruction is taken from location $\text{M}$.

- `JSJ` (jump, save J). $\text{C} = 39$; $\text{F} = 1$.  
Same as `JMP` except that the contents of rJ are unchanged.

- `JOV` (jump on overflow). $\text{C} = 39$; $\text{F} = 2$.  
If the overflow toggle is on, it is turned off and a `JMP` occurs; otherwise nothing happens.

- `JNOV` (jump on no overflow). $\text{C} = 39$; $\text{F} = 3$.  
If the overflow toggle is off, a `JMP` occurs; otherwise it is turned off.

<!-- [Vol. 1 | Book Page 135 | PDF Page 151] -->

- `JL`, `JE`, `JG`, `JGE`, `JNE`, `JLE` (jump on less, equal, greater, greater-or-equal, unequal, less-or-equal). $\text{C} = 39$; $\text{F} = 4, 5, 6, 7, 8, 9$, respectively.  
Jump if the comparison indicator is set to the condition indicated. For example, `JNE` will jump if the comparison indicator is `LESS` or `GREATER`. The comparison indicator is not changed by these instructions.

- `JAN`, `JAZ`, `JAP`, `JANN`, `JANZ`, `JANP` (jump A negative, zero, positive, nonnegative, nonzero, nonpositive). $\text{C} = 40$; $\text{F} = 0, 1, 2, 3, 4, 5$, respectively.  
If the contents of rA satisfy the stated condition, a `JMP` occurs, otherwise nothing happens. "Positive" means *greater* than zero (not zero); "nonpositive" means the opposite, namely zero or negative.

- `JXN`, `JXZ`, `JXP`, `JXNN`, `JXNZ`, `JXNP` (jump X negative, zero, positive, nonnegative, nonzero, nonpositive). $\text{C} = 47$; $\text{F} = 0, 1, 2, 3, 4, 5$, respectively.
- `JiN`, `JiZ`, `JiP`, `JiNN`, `JiNZ`, `JiNP` (jump $i$ negative, zero, positive, nonnegative, nonzero, nonpositive). $\text{C} = 40 + i$; $\text{F} = 0, 1, 2, 3, 4, 5$, respectively. These are analogous to the corresponding operations for rA.

**Miscellaneous operators.**

- `SLA`, `SRA`, `SLAX`, `SRAX`, `SLC`, `SRC` (shift left A, shift right A, shift left AX, shift right AX, shift left AX circularly, shift right AX circularly). $\text{C} = 6$; $\text{F} = 0, 1, 2, 3, 4, 5$, respectively.  
These are the "shift" commands, in which $\text{M}$ specifies a number of `MIX` bytes to be shifted left or right; $\text{M}$ must be nonnegative. `SLA` and `SRA` do not affect rX; the other shifts affect both registers A and X as though they were a single 10-byte register. With `SLA`, `SRA`, `SLAX`, and `SRAX`, zeros are shifted into the register at one side, and bytes disappear at the other side. The instructions `SLC` and `SRC` call for a "circulating" shift, in which the bytes that leave one end enter in at the other end. Both rA and rX participate in a circulating shift. The signs of registers A and X are not affected in any way by any of the shift commands.

*Examples:*

$$\begin{array}{l@{\qquad}c@{\qquad}c}
& \text{Register A} & \text{Register X} \\[4pt]
\begin{array}{l}
\text{Initial contents} \\[2pt]
\texttt{SRAX 1} \\[2pt]
\texttt{SLA\ \ 2} \\[2pt]
\texttt{SRC\ \ 4} \\[2pt]
\texttt{SRA\ \ 2} \\[2pt]
\texttt{SLC\ \ 501}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 1 & 2 & 3 & 4 & 5 \\
\hline
+ & 0 & 1 & 2 & 3 & 4 \\
\hline
+ & 2 & 3 & 4 & 0 & 0 \\
\hline
+ & 6 & 7 & 8 & 9 & 2 \\
\hline
+ & 0 & 0 & 6 & 7 & 8 \\
\hline
+ & 0 & 6 & 7 & 8 & 3 \\
\hline
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & 6 & 7 & 8 & 9 & 10 \\
\hline
- & 5 & 6 & 7 & 8 & 9 \\
\hline
- & 5 & 6 & 7 & 8 & 9 \\
\hline
- & 3 & 4 & 0 & 0 & 5 \\
\hline
- & 3 & 4 & 0 & 0 & 5 \\
\hline
- & 4 & 0 & 0 & 5 & 0 \\
\hline
\end{array}
\end{array}$$

- `MOVE`. $\text{C} = 7$; $\text{F} = \text{number}$.  
The number of words specified by $\text{F}$ is moved, starting from location $\text{M}$ to the location specified by the contents of index register 1. The transfer occurs one word at a time, and rI1 is increased by the value of $\text{F}$ at the end of the operation. If $\text{F} = 0$, nothing happens.

Care must be taken when the groups of locations involved overlap; for example, suppose that $\text{F} = 3$ and $\text{M} = 1000$. Then if $\text{rI1} = 999$, we transfer

<!-- [Vol. 1 | Book Page 136 | PDF Page 152] -->

`CONTENTS(1000)` to `CONTENTS(999)`, `CONTENTS(1001)` to `CONTENTS(1000)`, and `CONTENTS(1002)` to `CONTENTS(1001)`; nothing unusual occurred here. But if rI1 were $1001$ instead, we would move `CONTENTS(1000)` to `CONTENTS(1001)`, then `CONTENTS(1001)` to `CONTENTS(1002)`, then `CONTENTS(1002)` to `CONTENTS(1003)`, so we would have moved the *same* word `CONTENTS(1000)` into three places.

- `NOP` (no operation). $\text{C} = 0$.  
No operation occurs, and this instruction is bypassed. $\text{F}$ and $\text{M}$ are ignored.

- `HLT` (halt). $\text{C} = 5$; $\text{F} = 2$.  
The machine stops. When the computer operator restarts it, the net effect is equivalent to `NOP`.

**Input-output operators.** `MIX` has a fair amount of input-output equipment (all of which is optional at extra cost). Each device is given a number as follows:

| Unit number | Peripheral device | Block size |
| :---: | :--- | :---: |
| $t$ | Tape unit number $t$ ($0 \le t \le 7$) | $100$ words |
| $d$ | Disk or drum unit number $d$ ($8 \le d \le 15$) | $100$ words |
| $16$ | Card reader | $16$ words |
| $17$ | Card punch | $16$ words |
| $18$ | Line printer | $24$ words |
| $19$ | Typewriter terminal | $14$ words |
| $20$ | Paper tape | $14$ words |

Not every `MIX` installation will have all of this equipment available; we will occasionally make appropriate assumptions about the presence of certain devices. Some devices may not be used both for input and for output. The number of words mentioned in the table above is a fixed block size associated with each unit.

Input or output with magnetic tape, disk, or drum units reads or writes full words (five bytes and a sign). Input or output with units $16$ through $20$, however, is always done in a *character code* where each byte represents one alphameric character. Thus, five characters per `MIX` word are transmitted. The character code is given at the top of Table 1, which appears at the close of this section and on the end papers of this book. The code $00$ corresponds to "`␣`", which denotes a *blank space*. Codes $01$–$29$ are for the letters `A` through `Z` with a few Greek letters thrown in; codes $30$–$39$ represent the digits $0, 1, \dots, 9$; and further codes $40, 41, \dots$ represent punctuation marks and other special characters. (`MIX`'s character set harks back to the days before computers could cope with lowercase letters.) We cannot use character code to read in or write out all possible values that a byte may have, since certain combinations are undefined. Moreover, some input-output devices may be unable to handle all the symbols in the character set; for example, the symbols $\Sigma$ and $\Pi$ that appear amid the letters will perhaps not be acceptable to the card reader. When character-code input is being done, the signs of all words are set to $+$; on output, signs are ignored. If a typewriter is used for input, the "carriage return" that is typed at the end of each line causes the remainder of that line to be filled with blanks.

<!-- [Vol. 1 | Book Page 137 | PDF Page 153] -->

The disk and drum units are external memory devices each containing 100-word blocks. On every `IN`, `OUT`, or `IOC` instruction as defined below, the particular 100-word block referred to by the instruction is specified by the current contents of rX, which should not exceed the capacity of the disk or drum involved.

- `IN` (input). $\text{C} = 36$; $\text{F} = \text{unit}$.  
This instruction initiates the transfer of information from the input unit specified into consecutive locations starting with $\text{M}$. The number of locations transferred is the block size for this unit (see the table above). The machine will wait at this point if a preceding operation for the same unit is not yet complete. The transfer of information that starts with this instruction will not be complete until an unknown future time, depending on the speed of the input device, so a program must not refer to the information in memory until then. It is improper to attempt to read any block from magnetic tape that follows the latest block written on that tape.

- `OUT` (output). $\text{C} = 37$; $\text{F} = \text{unit}$.  
This instruction starts the transfer of information from memory locations starting at $\text{M}$ to the output unit specified. The machine waits until the unit is ready, if it is not initially ready. The transfer will not be complete until an unknown future time, depending on the speed of the output device, so a program must not alter the information in memory until then.

- `IOC` (input-output control). $\text{C} = 35$; $\text{F} = \text{unit}$.  
The machine waits, if necessary, until the specified unit is not busy. Then a control operation is performed, depending on the particular device being used. The following examples are used in various parts of this book:

*Magnetic tape:* If $\text{M} = 0$, the tape is rewound. If $\text{M} < 0$ the tape is skipped backward $-\text{M}$ blocks, or to the beginning of the tape, whichever comes first. If $\text{M} > 0$, the tape is skipped forward; it is improper to skip forward over any blocks following the one last written on that tape.

For example, the sequence "`OUT 1000(3); IOC -1(3); IN 2000(3)`" writes out one hundred words onto tape 3, then reads it back in again. Unless the tape reliability is questioned, the last two instructions of that sequence are only a slow way to move words $1000$–$1099$ to locations $2000$–$2099$. The sequence "`OUT 1000(3); IOC +1(3)`" is improper.

*Disk or drum:* $\text{M}$ should be zero. The effect is to position the device according to rX so that the next `IN` or `OUT` operation on this unit will take less time if it uses the same rX setting.

*Line printer:* $\text{M}$ should be zero. "`IOC 0(18)`" skips the printer to the top of the following page.

*Paper tape:* $\text{M}$ should be zero. "`IOC 0(20)`" rewinds the tape.

- `JRED` (jump ready). $\text{C} = 38$; $\text{F} = \text{unit}$.  
A jump occurs if the specified unit is ready, that is, finished with the preceding operation initiated by `IN`, `OUT`, or `IOC`.

- `JBUS` (jump busy). $\text{C} = 34$; $\text{F} = \text{unit}$.  
Analogous to `JRED`, but the jump occurs when the specified unit is *not* ready.

<!-- [Vol. 1 | Book Page 138 | PDF Page 154] -->

*Example:* In location $1000$, the instruction "`JBUS 1000(16)`" will be executed repeatedly until unit $16$ is ready.

The simple operations above complete `MIX`'s repertoire of input-output instructions. There is no "tape check" indicator, etc., to cover exceptional conditions on the peripheral devices. Any such condition (e.g., paper jam, unit turned off, out of tape, etc.) causes the unit to remain busy, a bell rings, and the skilled computer operator fixes things manually using ordinary maintenance procedures. Some more complicated peripheral units, which are more expensive and more representative of contemporary equipment than the fixed-block-size tapes, drums, and disks described here, are discussed in Sections 5.4.6 and 5.4.9.

**Conversion Operators.**

- `NUM` (convert to numeric). $\text{C} = 5$; $\text{F} = 0$.  
This operation is used to change the character code into numeric code. $\text{M}$ is ignored. Registers A and X are assumed to contain a 10-byte number in character code; the `NUM` instruction sets the magnitude of rA equal to the numerical value of this number (treated as a decimal number). The value of rX and the sign of rA are unchanged. Bytes $00, 10, 20, 30, 40, \dots$ convert to the digit zero; bytes $01, 11, 21, \dots$ convert to the digit one; etc. Overflow is possible, and in this case the remainder modulo $b^5$ is retained, where $b$ is the byte size.

- `CHAR` (convert to characters). $\text{C} = 5$; $\text{F} = 1$.  
This operation is used to change numeric code into character code suitable for output to punched cards or tape or the line printer. The value in rA is converted into a 10-byte decimal number that is put into register A and X in character code. The signs of rA and rX are unchanged. $\text{M}$ is ignored.

*Examples:*

$$\begin{array}{l@{\qquad}c@{\qquad}c}
& \text{Register A} & \text{Register X} \\[4pt]
\begin{array}{l}
\text{Initial contents} \\[2pt]
\texttt{NUM\ \ 0} \\[2pt]
\texttt{INCA 1} \\[2pt]
\texttt{CHAR 0}
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
- & 00 & 00 & 31 & 32 & 39 \\
\hline
- & \multicolumn{5}{r|}{12977700} \\
\hline
- & \multicolumn{5}{r|}{12977699} \\
\hline
- & 30 & 30 & 31 & 32 & 39 \\
\hline
\end{array}
&
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 57 & 47 & 30 & 30 \\
\hline
+ & 37 & 37 & 36 & 39 & 39 \\
\hline
\end{array}
\end{array}$$

**Timing.** To give quantitative information about the efficiency of `MIX` programs, each of `MIX`'s operations is assigned an *execution time* typical of vintage-1970 computers.

`ADD`, `SUB`, all `LOAD` operations, all `STORE` operations (including `STZ`), all shift commands, and all comparison operations take *two units* of time. `MOVE` requires one unit plus two for each word moved. `MUL`, `NUM`, `CHAR` each require $10$ units and `DIV` requires $12$. The execution time for floating point operations is unspecified. All remaining operations take one unit of time, plus the time the computer may be idle on the `IN`, `OUT`, `IOC`, or `HLT` instructions.

Notice in particular that `ENTA` takes one unit of time, while `LDA` takes two units. The timing rules are easily remembered because of the fact that, except

<!-- [Vol. 1 | Book Page 139 | PDF Page 155] -->

for shifts, conversions, `MUL`, and `DIV`, the number of time units equals the number of references to memory (including the reference to the instruction itself).

`MIX`'s basic unit of time is a relative measure that we will denote simply by $u$. It may be regarded as, say, $10$ microseconds (for a relatively inexpensive computer) or as $10$ nanoseconds (for a relatively high-priced machine).

*Example:* The sequence `LDA 1000; INCA 1; STA 1000` takes exactly $5u$.

> *And now I see with eye serene*  
> *The very pulse of the machine.*  
> — WILLIAM WORDSWORTH, *She Was a Phantom of Delight* (1804)

**Summary.** We have now discussed all the features of `MIX`, except for its "`GO` button," which is discussed in exercise 26. Although `MIX` has nearly $150$ different operations, they fit into a few simple patterns so that they can easily be remembered. Table 1 summarizes the operations for each $\text{C}$-setting. The name of each operator is followed in parentheses by its default $\text{F}$-field.

The following exercises give a quick review of the material in this section. They are mostly quite simple, and the reader should try to do nearly all of them.

<!-- [Vol. 1 | Book Page 140 | PDF Page 156] -->
<!-- [Vol. 1 | Book Page 141 | PDF Page 157] -->

#### Table 1

**Character code:**

```text
00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24
 ␣  A  B  C  D  E  F  G  H  I  Δ  J  K  L  M  N  O  P  Q  R  Σ  Π  S  T  U

25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55
 V  W  X  Y  Z  0  1  2  3  4  5  6  7  8  9  .  ,  (  )  +  -  *  /  =  $  <  >  @  ;  :  '
```

| $\text{C}$ | $t$ | Description | `OP(F)` |
| :---: | :---: | :--- | :--- |
| **00** | *1* | No operation | `NOP(0)` |
| **01** | *2* | $\text{rA} \leftarrow \text{rA} + \text{V}$ | `ADD(0:5)`, `FADD(6)` |
| **02** | *2* | $\text{rA} \leftarrow \text{rA} - \text{V}$ | `SUB(0:5)`, `FSUB(6)` |
| **03** | *10* | $\text{rAX} \leftarrow \text{rA} \times \text{V}$ | `MUL(0:5)`, `FMUL(6)` |
| **04** | *12* | $\text{rA} \leftarrow \text{rAX}/\text{V}$, $\text{rX} \leftarrow \text{remainder}$ | `DIV(0:5)`, `FDIV(6)` |
| **05** | *10* | Special | `NUM(0)`, `CHAR(1)`, `HLT(2)` |
| **06** | *2* | Shift $\text{M}$ bytes | `SLA(0)`, `SRA(1)`, `SLAX(2)`, `SRAX(3)`, `SLC(4)`, `SRC(5)` |
| **07** | *$1 + 2\text{F}$* | Move $\text{F}$ words from $\text{M}$ to $\text{rI1}$ | `MOVE(1)` |
| **08** | *2* | $\text{rA} \leftarrow \text{V}$ | `LDA(0:5)` |
| **09** | *2* | $\text{rI1} \leftarrow \text{V}$ | `LD1(0:5)` |
| **10** | *2* | $\text{rI2} \leftarrow \text{V}$ | `LD2(0:5)` |
| **11** | *2* | $\text{rI3} \leftarrow \text{V}$ | `LD3(0:5)` |
| **12** | *2* | $\text{rI4} \leftarrow \text{V}$ | `LD4(0:5)` |
| **13** | *2* | $\text{rI5} \leftarrow \text{V}$ | `LD5(0:5)` |
| **14** | *2* | $\text{rI6} \leftarrow \text{V}$ | `LD6(0:5)` |
| **15** | *2* | $\text{rX} \leftarrow \text{V}$ | `LDX(0:5)` |
| **16** | *2* | $\text{rA} \leftarrow -\text{V}$ | `LDAN(0:5)` |
| **17** | *2* | $\text{rI1} \leftarrow -\text{V}$ | `LD1N(0:5)` |
| **18** | *2* | $\text{rI2} \leftarrow -\text{V}$ | `LD2N(0:5)` |
| **19** | *2* | $\text{rI3} \leftarrow -\text{V}$ | `LD3N(0:5)` |
| **20** | *2* | $\text{rI4} \leftarrow -\text{V}$ | `LD4N(0:5)` |
| **21** | *2* | $\text{rI5} \leftarrow -\text{V}$ | `LD5N(0:5)` |
| **22** | *2* | $\text{rI6} \leftarrow -\text{V}$ | `LD6N(0:5)` |
| **23** | *2* | $\text{rX} \leftarrow -\text{V}$ | `LDXN(0:5)` |
| **24** | *2* | $\text{M(F)} \leftarrow \text{rA}$ | `STA(0:5)` |
| **25** | *2* | $\text{M(F)} \leftarrow \text{rI1}$ | `ST1(0:5)` |
| **26** | *2* | $\text{M(F)} \leftarrow \text{rI2}$ | `ST2(0:5)` |
| **27** | *2* | $\text{M(F)} \leftarrow \text{rI3}$ | `ST3(0:5)` |
| **28** | *2* | $\text{M(F)} \leftarrow \text{rI4}$ | `ST4(0:5)` |
| **29** | *2* | $\text{M(F)} \leftarrow \text{rI5}$ | `ST5(0:5)` |
| **30** | *2* | $\text{M(F)} \leftarrow \text{rI6}$ | `ST6(0:5)` |
| **31** | *2* | $\text{M(F)} \leftarrow \text{rX}$ | `STX(0:5)` |
| **32** | *2* | $\text{M(F)} \leftarrow \text{rJ}$ | `STJ(0:2)` |
| **33** | *2* | $\text{M(F)} \leftarrow 0$ | `STZ(0:5)` |
| **34** | *1* | Unit $\text{F}$ busy? | `JBUS(0)` |
| **35** | *$1 + T$* | Control, unit $\text{F}$ | `IOC(0)` |
| **36** | *$1 + T$* | Input, unit $\text{F}$ | `IN(0)` |
| **37** | *$1 + T$* | Output, unit $\text{F}$ | `OUT(0)` |
| **38** | *1* | Unit $\text{F}$ ready? | `JRED(0)` |
| **39** | *1* | Jumps | `JMP(0)`, `JSJ(1)`, `JOV(2)`, `JNOV(3)`, also `[*]` below |
| **40** | *1* | $\text{rA}:0$, jump | `JA[+]` |
| **41** | *1* | $\text{rI1}:0$, jump | `J1[+]` |
| **42** | *1* | $\text{rI2}:0$, jump | `J2[+]` |
| **43** | *1* | $\text{rI3}:0$, jump | `J3[+]` |
| **44** | *1* | $\text{rI4}:0$, jump | `J4[+]` |
| **45** | *1* | $\text{rI5}:0$, jump | `J5[+]` |
| **46** | *1* | $\text{rI6}:0$, jump | `J6[+]` |
| **47** | *1* | $\text{rX}:0$, jump | `JX[+]` |
| **48** | *1* | $\text{rA} \leftarrow [\text{rA}]? \pm \text{M}$ | `INCA(0)`, `DECA(1)`, `ENTA(2)`, `ENNA(3)` |
| **49** | *1* | $\text{rI1} \leftarrow [\text{rI1}]? \pm \text{M}$ | `INC1(0)`, `DEC1(1)`, `ENT1(2)`, `ENN1(3)` |
| **50** | *1* | $\text{rI2} \leftarrow [\text{rI2}]? \pm \text{M}$ | `INC2(0)`, `DEC2(1)`, `ENT2(2)`, `ENN2(3)` |
| **51** | *1* | $\text{rI3} \leftarrow [\text{rI3}]? \pm \text{M}$ | `INC3(0)`, `DEC3(1)`, `ENT3(2)`, `ENN3(3)` |
| **52** | *1* | $\text{rI4} \leftarrow [\text{rI4}]? \pm \text{M}$ | `INC4(0)`, `DEC4(1)`, `ENT4(2)`, `ENN4(3)` |
| **53** | *1* | $\text{rI5} \leftarrow [\text{rI5}]? \pm \text{M}$ | `INC5(0)`, `DEC5(1)`, `ENT5(2)`, `ENN5(3)` |
| **54** | *1* | $\text{rI6} \leftarrow [\text{rI6}]? \pm \text{M}$ | `INC6(0)`, `DEC6(1)`, `ENT6(2)`, `ENN6(3)` |
| **55** | *1* | $\text{rX} \leftarrow [\text{rX}]? \pm \text{M}$ | `INCX(0)`, `DECX(1)`, `ENTX(2)`, `ENNX(3)` |
| **56** | *2* | $\text{CI} \leftarrow \text{rA(F)} : \text{V}$ | `CMPA(0:5)`, `FCMP(6)` |
| **57** | *2* | $\text{CI} \leftarrow \text{rI1(F)} : \text{V}$ | `CMP1(0:5)` |
| **58** | *2* | $\text{CI} \leftarrow \text{rI2(F)} : \text{V}$ | `CMP2(0:5)` |
| **59** | *2* | $\text{CI} \leftarrow \text{rI3(F)} : \text{V}$ | `CMP3(0:5)` |
| **60** | *2* | $\text{CI} \leftarrow \text{rI4(F)} : \text{V}$ | `CMP4(0:5)` |
| **61** | *2* | $\text{CI} \leftarrow \text{rI5(F)} : \text{V}$ | `CMP5(0:5)` |
| **62** | *2* | $\text{CI} \leftarrow \text{rI6(F)} : \text{V}$ | `CMP6(0:5)` |
| **63** | *2* | $\text{CI} \leftarrow \text{rX(F)} : \text{V}$ | `CMPX(0:5)` |

**General form:**
- $\text{C} =$ operation code, $(5:5)$ field of instruction
- $\text{F} =$ op variant, $(4:4)$ field of instruction
- $\text{M} =$ address of instruction after indexing
- $\text{V} = \text{M(F)} =$ contents of $\text{F}$ field of location $\text{M}$
- `OP` $=$ symbolic name for operation
- `(F)` $=$ normal $\text{F}$ setting
- $t =$ execution time; $T =$ interlock time

**Register & suffix abbreviations:**
- $\text{rA} =$ register A
- $\text{rX} =$ register X
- $\text{rAX} =$ registers A and X as one
- $\text{rI}i =$ index register $i$, $1 \le i \le 6$
- $\text{rJ} =$ register J
- $\text{CI} =$ comparison indicator
- `[*]`: `JL(4)` $<$, `JE(5)` $=$, `JG(6)` $>$, `JGE(7)` $\ge$, `JNE(8)` $\ne$, `JLE(9)` $\le$
- `[+]`: `N(0)` $<$, `Z(1)` $=$, `P(2)` $>$, `NN(3)` $\ge$, `NZ(4)` $\ne$, `NP(5)` $\le$

---

### EXERCISES

**1.** $[00]$ If `MIX` were a ternary (base $3$) computer, how many "trits" would there be per byte?

**2.** $[02]$ If a value to be represented within `MIX` may get as large as $99999999$, how many adjacent bytes should be used to contain this quantity?

**3.** $[02]$ Give the partial field specifications, $(L:R)$, for the (a) address field, (b) index field, (c) field field, and (d) operation code field of a `MIX` instruction.

**4.** $[00]$ The last example in $(5)$ is "`LDA -2000,4`". How can this be legitimate, in view of the fact that memory addresses should not be negative?

**5.** $[10]$ What symbolic notation, analogous to $(4)$, corresponds to $(6)$ if $(6)$ is regarded as a `MIX` instruction?

**► 6.** $[10]$ Assume that location $3000$ contains

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 5 & 1 & 200 & 15 \\
\hline
\end{array}\,.$$

What is the result of the following instructions? (State if any of them are undefined or only partially defined.) (a) `LDAN 3000`; (b) `LD2N 3000(3:4)`; (c) `LDX 3000(1:3)`; (d) `LD6 3000`; (e) `LDXN 3000(0:0)`.

**7.** $[M15]$ Give a precise definition of the results of the `DIV` instruction for all cases in which overflow does not occur, using the algebraic operations $X \bmod Y$ and $\lfloor X/Y \rfloor$.

**8.** $[15]$ The last example of the `DIV` instruction that appears on page 133 has "rX before" equal to

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & 1235 & 0 & 3 & 1 \\
\hline
\end{array}\,.$$

If this were

$$\begin{array}{|c|c|c|c|c|}
\hline
- & 1234 & 0 & 3 & 1 \\
\hline
\end{array}$$

instead, but other parts of that example were unchanged, what would registers A and X contain after the `DIV` instruction?

<!-- [Vol. 1 | Book Page 142 | PDF Page 158] -->

**► 9.** $[15]$ List all the `MIX` operators that can possibly affect the setting of the overflow toggle. (Do not include floating point operators.)

**10.** $[15]$ List all the `MIX` operators that can possibly affect the setting of the comparison indicator.

**► 11.** $[15]$ List all the `MIX` operators that can possibly affect the setting of rI1.

**12.** $[10]$ Find a single instruction that has the effect of multiplying the current contents of rI3 by two and leaving the result in rI3.

**► 13.** $[10]$ Suppose location $1000$ contains the instruction "`JOV 1001`". This instruction turns off the overflow toggle if it is on (and the next instruction executed will be in location $1001$, in any case). If this instruction were changed to "`JNOV 1001`", would there be any difference? What if it were changed to "`JOV 1000`" or "`JNOV 1000`"?

**14.** $[20]$ For each `MIX` operation, consider whether there is a way to set the $\pm\text{AA}$, $\text{I}$, and $\text{F}$ portions so that the result of the instruction is precisely equivalent to `NOP` (except that the execution time may be longer). Assume that nothing is known about the contents of any registers or any memory locations. Whenever it is possible to produce a `NOP`, state how it can be done. *Examples:* `INCA` is a no-op if the address and index parts are zero. `JMP` can never be a no-op, since it affects rJ.

**15.** $[10]$ How many *alphameric characters* are there in a typewriter or paper-tape block? in a card-reader or card-punch block? in a line-printer block?

**16.** $[20]$ Write a program that sets memory cells $0000$–$0099$ all to zero and is (a) as short a program as possible; (b) as fast a program as possible. [*Hint:* Consider using the `MOVE` command.]

**17.** $[26]$ This is the same as the previous exercise, except that locations $0000$ through $N$, inclusive, are to be set to zero, where $N$ is the current contents of rI2. Your programs (a) and (b) should work for any value $0 \le N \le 2999$; they should start in location $3000$.

**► 18.** $[22]$ After the following "number one" program has been executed, what changes to registers, toggles, and memory have taken place? (For example, what is the final setting of rI1? of rX? of the overflow and comparison indicators?)

```text
STZ  1
ENNX 1
STX  1(0:1)
SLAX 1
ENNA 1
INCX 1
ENT1 1
SRC  1
ADD  1
DEC1 -1
STZ  1
CMPA 1
MOVE -1,1(1)
NUM  1
CHAR 1
HLT  1  ■
```

**► 19.** $[14]$ What is the execution time of the program in the preceding exercise, not counting the `HLT` instruction?

<!-- [Vol. 1 | Book Page 143 | PDF Page 159] -->

**20.** $[20]$ Write a program that sets *all* $4000$ memory cells equal to a "`HLT`" instruction, and then stops.

**► 21.** $[24]$ (a) Can the J-register ever be zero? (b) Write a program that, given a number $N$ in rI4, sets register J equal to $N$, assuming that $0 < N \le 3000$. Your program should start in location $3000$. When your program has finished its execution, the contents of all memory cells must be unchanged.

**► 22.** $[28]$ Location $2000$ contains an integer number, $X$. Write two programs that compute $X^{13}$ and halt with the result in register A. One program should use the minimum number of `MIX` memory locations; the other should require the minimum execution time possible. Assume that $X^{13}$ fits into a single word.

**23.** $[27]$ Location $0200$ contains a word

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & a & b & c & d & e \\
\hline
\end{array}\,;$$

write two programs that compute the "reflected" word

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & e & d & c & b & a \\
\hline
\end{array}$$

and halt with the result in register A. One program should do this without using `MIX`'s to load and store partial fields of words. Both programs should take the minimum possible number of memory locations under the stated conditions (including all locations used for the program and for temporary storage of intermediate results).

**24.** $[21]$ Assuming that registers A and X contain

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 0 & a & b & c & d \\
\hline
\end{array}
\qquad\text{and}\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & e & f & g & h & i \\
\hline
\end{array}\,,$$

respectively, write two programs that change the contents of these registers to

$$\begin{array}{|c|c|c|c|c|c|}
\hline
+ & a & b & c & d & e \\
\hline
\end{array}
\qquad\text{and}\qquad
\begin{array}{|c|c|c|c|c|c|}
\hline
+ & 0 & f & g & h & i \\
\hline
\end{array}\,,$$

respectively, using (a) minimum memory space and (b) minimum execution time.

**► 25.** $[30]$ Suppose that the manufacturer of `MIX` wishes to come out with a more powerful computer ("Mixmaster"?), and he wants to convince as many as possible of those people now owning a `MIX` computer to invest in the more expensive machine. He wants to design this new hardware to be an *extension* of `MIX`, in the sense that all programs correctly written for `MIX` will work on the new machines without change. Suggest desirable things that could be incorporated in this extension. (For example, can you make better use of the $\text{I}$-field of an instruction?)

**► 26.** $[32]$ This problem is to write a card-loading routine. Every computer has its own peculiar "bootstrapping" problems for getting information initially into the machine and for starting a job correctly. In `MIX`'s case, the contents of a card can be read only in character code, and the cards that contain the loading program itself must meet this restriction. Not all possible byte values can be read from a card, and each word read in from cards is positive.

`MIX` has one feature that has not been explained in the text: There is a "`GO` button," which is used to get the computer started from scratch when its memory contains arbitrary information. When this button is pushed by the computer operator, the following actions take place:

1) A single card is read into locations $0000$–$0015$; this is essentially equivalent to the instruction "`IN 0(16)`".

<!-- [Vol. 1 | Book Page 144 | PDF Page 160] -->

2) When the card has been completely read and the card reader is no longer busy, a `JMP` to location $0000$ occurs. The J-register is also set to zero.
3) The machine now begins to execute the program it has read from the card.

*Note:* `MIX` computers without card readers have their `GO`-button attached to another input device. But in this problem we will assume the presence of a card reader, unit $16$.

The loading routine to be written must satisfy the following conditions:
- i) The input deck should begin with the loading routine, followed by information cards containing the numbers to be loaded, followed by a "transfer card" that shuts down the loading routine and jumps to the beginning of the program. The loading routine should fit onto two cards.
- ii) The information cards have the following format:
  - Columns 1–5, ignored by the loading routine.
  - Column 6, the number of consecutive words to be loaded on this card (a number between $1$ and $7$, inclusive).
  - Columns 7–10, the location of word 1, which is always greater than $100$ (so that it does not overlay the loading routine).
  - Columns 11–20, word 1.
  - Columns 21–30, word 2 (if column 6 $\ge 2$).
  - $\dots$
  - Columns 71–80, word 7 (if column 6 $= 7$).

The contents of words $1, 2, \dots,$ are punched numerically as decimal numbers. If a word is to be negative, a minus ("11-punch") is *overpunched* over the least significant digit, e.g., in column 20. Assume that this causes the character code input to be $10, 11, 12, \dots, 19$ rather than $30, 31, 32, \dots, 39$. For example, a card that has

```text
ABCDE31000012345678900000000010000000100̄
```

punched in columns 1–40 should cause the following data to be loaded:

```text
1000: +0123456789;    1001: +0000000001;    1002: -0000000100.
```

- iii) The transfer card has the format `TRANS0nnnn` in columns 1–10, where `nnnn` is the place where execution should start.
- iv) The loading routine should work for all byte sizes without any changes to the cards bearing the loading routine. No card should contain any of the characters corresponding to bytes $20, 21, 48, 49, 50, \dots$ (namely, the characters $\Sigma, \Pi, =, \$, <, \dots$), since these characters cannot be read by all card readers. In particular, the `ENT`, `INC`, and `CMP` cannot be used; they can't necessarily be punched on a card.
