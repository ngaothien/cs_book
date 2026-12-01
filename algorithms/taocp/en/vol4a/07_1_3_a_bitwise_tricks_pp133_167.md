<!-- [Vol. 4A | Book Page 133 | PDF Page 150] -->
<a id="page-133"></a>

> Lady Caroline $\qquad\qquad\qquad\qquad\qquad\qquad$ *Psha! that's such a hack!*
> Sir Simon $\qquad\qquad\qquad\qquad\qquad$ *A hack, Lady Caroline, that*
> $\qquad\qquad\qquad\qquad\qquad$ *the knowing ones have warranted sound.*
> — GEORGE COLMAN, *John Bull*, Act 3, Scene 1 (1803)

## 7.1.3. Bitwise Tricks and Techniques

Now comes the fun part: We get to use Boolean operations in our programs.

People are more familiar with arithmetic operations like addition, subtraction, and multiplication than they are with bitwise operations such as "and," "exclusive-or," and so on, because arithmetic has a very long history. But we will see that Boolean operations on binary numbers deserve to be much better known. Indeed, they're an important component of every good programmer's toolkit.

Early machine designers provided fullword bitwise operations in their computers primarily because such instructions could be included in a machine's repertoire almost for free. Binary logic seemed to be potentially useful, although

<!-- [Vol. 4A | Book Page 134 | PDF Page 151] -->
<a id="page-134"></a>

only a few applications were originally foreseen. For example, the EDSAC computer, completed in 1949, included a "collate" command that essentially performed the operation $z \leftarrow z + (x \mathbin{\&} y)$, where $z$ was the accumulator, $x$ was the multiplier register, and $y$ was a specified word in memory; it was used for unpacking data. The Manchester Mark I computer, built at about the same time, included not only bitwise AND, but also OR and XOR. When Alan Turing wrote the first programming manual for the Mark I in 1950, he remarked that bitwise NOT can be obtained by using XOR (denoted '$\not\equiv$') in combination with a row of 1s. R. A. Brooker, who extended Turing's manual in 1952 when the Mark II computer was being designed, remarked further that OR could be used "to round off a number by forcing 1 into its least significant digit position." By this time the Mark II, which was to become the prototype of the Ferranti Mercury, had also acquired new instructions for sideways addition and for the position of the most significant 1.

Keith Tocher published an unusual application of AND and OR in 1954, which has subsequently been reinvented frequently (see exercise 85). And during the ensuing decades, programmers have gradually discovered that bitwise operations can be amazingly useful. Many of these tricks have remained part of the folklore; the time is now ripe to take advantage of what has been learned.

A *trick* is a clever idea that can be used once, while a *technique* is a trick that can be used at least twice. We will see in this section that tricks tend to evolve naturally into techniques.

**Enriched arithmetic.** Let's begin by officially defining bitwise operations on integers so that, if $x = (\dots x_2 x_1 x_0)_2$, $y = (\dots y_2 y_1 y_0)_2$, and $z = (\dots z_2 z_1 z_0)_2$ in binary notation, we have

$$\begin{align}
x \mathbin{\&} y = z \quad &\Longleftrightarrow \quad x_k \land y_k = z_k, \qquad \text{for all } k \ge 0; \tag{1} \\
x \mathbin{|} y = z \quad &\Longleftrightarrow \quad x_k \lor y_k = z_k, \qquad \text{for all } k \ge 0; \tag{2} \\
x \oplus y = z \quad &\Longleftrightarrow \quad x_k \oplus y_k = z_k, \qquad \text{for all } k \ge 0. \tag{3}
\end{align}$$

(It would be tempting to write '$x \land y$' instead of $x \mathbin{\&} y$, and '$x \lor y$' instead of $x \mathbin{|} y$; but when we study optimization problems we'll find it better to reserve the notations $x \land y$ and $x \lor y$ for $\min(x, y)$ and $\max(x, y)$, respectively.) Thus, for example,

$$5 \mathbin{\&} 11 = 1, \qquad 5 \mathbin{|} 11 = 15, \qquad \text{and} \qquad 5 \oplus 11 = 14,$$

since $5 = (0101)_2$, $11 = (1011)_2$, $1 = (0001)_2$, $15 = (1111)_2$, and $14 = (1110)_2$. Negative integers are to be thought of in this connection as infinite-precision numbers in two's complement notation, having infinitely many 1s at the left; for example, $-5$ is $(\dots 1111011)_2$. Such infinite-precision numbers are a special case of *2-adic integers*, which are discussed in exercise 4.1–31, and in fact the operators $\&$, $|$, $\oplus$ make perfect sense when they are applied to arbitrary 2-adic numbers.

Mathematicians have never paid much attention to the properties of $\&$ and $|$ as operations on integers. But the third operation, $\oplus$, has a venerable history, because it describes a winning strategy in the game of nim (see exercises 8–16). For this reason $x \oplus y$ has often been called the "nim sum" of the integers $x$ and $y$.

<!-- [Vol. 4A | Book Page 135 | PDF Page 152] -->
<a id="page-135"></a>

All three of the basic bitwise operations turn out to have many useful properties. For example, every relation between $\land$, $\lor$, and $\oplus$ that we studied in Section 7.1.1 is automatically inherited by $\&$, $|$, and $\oplus$ on integers, since the relation holds in every bit position. We might as well recap the main identities here:

$$\begin{align}
x \mathbin{\&} y = y \mathbin{\&} x, \qquad x \mathbin{|} y &= y \mathbin{|} x, \qquad x \oplus y = y \oplus x; \tag{4} \\
(x \mathbin{\&} y) \mathbin{\&} z = x \mathbin{\&} (y \mathbin{\&} z), \quad (x \mathbin{|} y) \mathbin{|} z &= x \mathbin{|} (y \mathbin{|} z), \quad (x \oplus y) \oplus z = x \oplus (y \oplus z); \tag{5} \\
(x \mathbin{|} y) \mathbin{\&} z = (x \mathbin{\&} z) \mathbin{|} (y \mathbin{\&} z), \qquad &(x \mathbin{\&} y) \mathbin{|} z = (x \mathbin{|} z) \mathbin{\&} (y \mathbin{|} z); \tag{6} \\
(x \oplus y) \mathbin{\&} z = (x \mathbin{\&} z) \oplus (y \mathbin{\&} z); \quad & \tag{7} \\
(x \mathbin{\&} y) \mathbin{|} x = x, \qquad (x \mathbin{|} y) \mathbin{\&} x &= x; \tag{8} \\
(x \mathbin{\&} y) \oplus (x \mathbin{|} y) = x \oplus y; \qquad & \tag{9} \\
x \mathbin{\&} 0 = 0, \qquad x \mathbin{|} 0 = x, \qquad &x \oplus 0 = x; \tag{10} \\
x \mathbin{\&} x = x, \qquad x \mathbin{|} x = x, \qquad &x \oplus x = 0; \tag{11} \\
x \mathbin{\&} -1 = x, \qquad x \mathbin{|} -1 = -1, \qquad &x \oplus -1 = \bar{x}; \tag{12} \\
x \mathbin{\&} \bar{x} = 0, \qquad x \mathbin{|} \bar{x} = -1, \qquad &x \oplus \bar{x} = -1; \tag{13} \\
\overline{x \mathbin{\&} y} = \bar{x} \mathbin{|} \bar{y}, \qquad \overline{x \mathbin{|} y} = \bar{x} \mathbin{\&} \bar{y}, \qquad &\overline{x \oplus y} = \bar{x} \oplus y = x \oplus \bar{y}. \tag{14}
\end{align}$$

The notation $\bar{x}$ in (12), (13), and (14) stands for bitwise *complementation* of $x$, namely $(\dots \bar{x}_2 \bar{x}_1 \bar{x}_0)_2$, also written ${\sim}x$. Notice that (12) and (13) aren't quite the same as 7.1.1–(10) and 7.1.1–(18); we must now use $-1 = (\dots 1111)_2$ instead of $1 = (\dots 0001)_2$ in order to make the formulas bitwise correct.

We say that $x$ is *contained in* $y$, written $x \subseteq y$ or $y \supseteq x$, if the individual bits of $x$ and $y$ satisfy $x_k \le y_k$ for all $k \ge 0$. Thus

$$x \subseteq y \quad \Longleftrightarrow \quad x \mathbin{\&} y = x \quad \Longleftrightarrow \quad x \mathbin{|} y = y \quad \Longleftrightarrow \quad x \mathbin{\&} \bar{y} = 0. \tag{15}$$

Of course we needn't use bitwise operations only in connection with each other; we can combine them with all the ordinary operations of arithmetic. For example, from the relation $x + \overline{x} = (\dots 1111)_2 = -1$ we can deduce the formula

$$-x = \overline{x} + 1, \tag{16}$$

which turns out to be extremely important. Replacing $x$ by $x - 1$ gives also

$$-x = \overline{x - 1}; \tag{17}$$

and in general we can reduce subtraction to complementation and addition:

$$\overline{x - y} = \overline{x} + y. \tag{18}$$

We often want to shift binary numbers to the left or right. These operations are equivalent to multiplication and division by powers of 2, with appropriate rounding, but it is convenient to have special notations for them:

$$\begin{align}
x \ll k &= x \text{ shifted left } k \text{ bits} &= \lfloor 2^k x \rfloor; \tag{19} \\
x \gg k &= x \text{ shifted right } k \text{ bits} &= \lfloor 2^{-k} x \rfloor. \tag{20}
\end{align}$$

Here $k$ can be any integer, possibly negative. In particular we have

$$x \ll (-k) = x \gg k \qquad \text{and} \qquad x \gg (-k) = x \ll k, \tag{21}$$

<!-- [Vol. 4A | Book Page 136 | PDF Page 153] -->
<a id="page-136"></a>

for every infinite-precision number $x$. Also $(x \mathbin{\&} y) \ll k = (x \ll k) \mathbin{\&} (y \ll k)$, etc.

When bitwise operations are combined with addition, subtraction, multiplication, and/or shifting, extremely intricate results can arise, even when the formulas are quite short. A taste of the possibilities can be seen, for example, in Fig. 11. Furthermore, such formulas do not merely produce purposeless, chaotic behavior: A famous chain of operations known as "Gosper's hack," first published in 1972, opened people's eyes to the fact that a large number of useful and nontrivial functions can be computed rapidly (see exercise 20). Our goal in this section is to explore how such efficient constructions might be discovered.

![Fig. 11. A small portion of the patchwork quilt defined by the bitwise function $f(x, y) = ((x \oplus \bar{y}) \mathbin{\&} ((x - 350) \gg 3))^2$; the square cell in row $x$ and column $y$ is painted white or black according as the value of $((f(x, y) \gg 12) \mathbin{\&} 1)$ is 0 or 1. (Design by D. Sleator, 1976; see also exercise 18.)](../../assets/vol4a/fig_7_1_3_11.png)

**Fig. 11.** A small portion of the patchwork quilt defined by the bitwise function $f(x, y) = ((x \oplus \bar{y}) \mathbin{\&} ((x - 350) \gg 3))^2$; the square cell in row $x$ and column $y$ is painted white or black according as the value of $((f(x, y) \gg 12) \mathbin{\&} 1)$ is 0 or 1. (Design by D. Sleator, 1976; see also exercise 18.)

**Packing and unpacking.** We studied algorithms for multiple-precision arithmetic in Section 4.3.1, dealing with situations where integers are too large to fit in a single word of memory or a single computer register. But the opposite situation, when integers are significantly *smaller* than the capacity of one computer word, is actually much more common; D. H. Lehmer called this "fractional precision." We can often deal with several integers at once, by packing them into a single word.

For example, a date $x$ that consists of a year number $y$, a month number $m$, and a day number $d$, can be represented by using 4 bits for $m$ and 5 bits for $d$:

$$x = (((y \ll 4) + m) \ll 5) + d. \tag{22}$$

We'll see below that many operations can be performed directly on dates in this packed form. For example, $x < x'$ when date $x$ precedes date $x'$. But if necessary the individual components $(y, m, d)$ can readily be unpacked when $x$ is given:

$$d = x \bmod 32, \qquad m = (x \gg 5) \bmod 16, \qquad y = x \gg 9. \tag{23}$$

And these "$\bmod$" operations do not require division, because of the important law

$$x \bmod 2^n = x \mathbin{\&} (2^n - 1) \tag{24}$$

for any integer $n \ge 0$. We have, for instance, $d = x \mathbin{\&} 31$ in (22) and (23).

Such packing of data obviously saves space in memory, and it also saves time: We can more quickly move or copy items of data from one place to another when

<!-- [Vol. 4A | Book Page 137 | PDF Page 154] -->
<a id="page-137"></a>

they've been packed together. Moreover, computers run considerably faster when they operate on numbers that fit into a cache memory of limited size.

The ultimate packing density is achieved when we have 1-bit items, because we can then cram 64 of them into a single 64-bit word. Suppose, for example, that we want a table of all odd prime numbers less than 1024, so that we can easily decide the primality of a small integer. No problem; only eight 64-bit numbers are required:

$$\begin{aligned}
P_0 &= 0111011011010011001011010010011001011001010010001011011010000001, \\
P_1 &= 01001100001100100101001001100001101100000010000010110100110000100, \\
P_2 &= 1001001100101100001000000101101000000100100001101001000100100101, \\
P_3 &= 0010001010001000011000011001010010001011010000010001010001010010, \\
P_4 &= 0000110000000010010000100100110010000100100110010010110000010000, \\
P_5 &= 1101001001100000101001000100001000100001000100100101000100101000, \\
P_6 &= 1010000001000010000011000011011000010000001011010000001011010000, \\
P_7 &= 0000010100010000100010100100100000010100100100010010000010100110.
\end{aligned}$$

To test whether $2k + 1$ is prime, for $0 \le k < 512$, we simply compute

$$P_{\lfloor k/64 \rfloor} \ll (k \mathbin{\&} 63) \tag{25}$$

in a 64-bit register, and see if the leftmost bit is 1. For example, the following `MMIX` instructions will do the job, if register `pbase` holds the address of $P_0$:

$$\begin{array}{lll}
\texttt{SRU} & \texttt{\$0,k,3} & \texttt{\$0} \leftarrow \lfloor k/8 \rfloor \text{ (i.e., } k \gg 3\text{).} \\
\texttt{LDOU} & \texttt{\$1,pbase,\$0} & \texttt{\$1} \leftarrow P_{\lfloor \texttt{\$0}/8 \rfloor} \text{ (i.e., } P_{\lfloor k/64 \rfloor}\text{).} \\
\texttt{AND} & \texttt{\$0,k,\#3f} & \texttt{\$0} \leftarrow k \bmod 64 \text{ (i.e., } k \mathbin{\&} {^\#\texttt{3f}}\text{).} \\
\texttt{SLU} & \texttt{\$1,\$1,\$0} & \texttt{\$1} \leftarrow (\texttt{\$1} \ll \texttt{\$0}) \bmod 2^{64}. \\
\texttt{BN} & \texttt{\$1,PRIME} & \text{Branch to }\texttt{PRIME}\text{ if }\mathrm{s}(\texttt{\$1}) < 0. \quad \blacksquare
\end{array} \tag{26}$$

Notice that the leftmost bit of a register is 1 if and only if the register contents are negative.

We could equally well pack the bits from right to left in each word:

$$\begin{aligned}
Q_0 &= 1000000101101101000100101001101001100100101101001100101101101110, \\
Q_1 &= 00100001100101101000001000000110110000110010010100100110000110010, \\
Q_2 &= 1010010010001001011000010010000001011010000001000011010011001001, \\
Q_3 &= 0100101000101000100000101101000100101001100001100001000101000100, \\
Q_4 &= 0000100000110100100110010010000100110010010000100100000000110000, \\
Q_5 &= 0001010010001010010010001000010001000010001001010000011001001011, \\
Q_6 &= 0000101101000000101101000000100001101100001100000100001000000101, \\
Q_7 &= 0110010100000100100010010010100000010010010100010000100010100000;
\end{aligned}$$

here $Q_j = P_j^R$. Instead of shifting left as in (25), we now shift right,

$$Q_{\lfloor k/64 \rfloor} \gg (k \mathbin{\&} 63), \tag{27}$$

and look at the *rightmost* bit of the result. The last two lines of (26) become

$$\begin{array}{lll}
\texttt{SRU} & \texttt{\$1,\$1,\$0} & \texttt{\$1} \leftarrow \texttt{\$1} \gg \texttt{\$0}. \\
\texttt{BOD} & \texttt{\$1,PRIME} & \text{Branch to }\texttt{PRIME}\text{ if }\texttt{\$1}\text{ is odd.} \quad \blacksquare
\end{array} \tag{28}$$

(And of course we use `qbase` instead of `pbase`.) Either way, the classic *sieve of Eratosthenes* will readily set up the basic table entries $P_j$ or $Q_j$ (see exercise 24).

<!-- [Vol. 4A | Book Page 138 | PDF Page 155] -->
<a id="page-138"></a>

**Table 1**
THE BIG-ENDIAN VIEW OF A 32-BYTE MEMORY

![Table 1. The big-endian view of a 32-byte memory](../../assets/vol4a/table_7_1_3_1.png)

**Big-endian and little-endian conventions.** Whenever we pack bits or bytes into words, we must decide whether to place them from left to right or from right to left. The left-to-right convention is called "big-endian," because the initial items go into the most significant positions; thus they will have bigger significance than their successors, when numbers are compared. The right-to-left convention is called "little-endian"; it puts the first items where little numbers go.

A big-endian approach seems more natural in many cases, because we're accustomed to reading and writing from left to right. But a little-endian placement has advantages too. For example, let's consider the prime number problem again; let $a_k = [2k + 1 \text{ is prime}]$. Our table entries $\{P_0, P_1, \dots, P_7\}$ are big-endian, and we can regard them as the representation of a single multiple-precision integer that is 512 bits long:

$$(P_0 P_1 \dots P_7)_{2^{64}} = (a_0 a_1 \dots a_{511})_2. \tag{29}$$

Similarly, our little-endian table entries represent the multiprecise integer

$$(Q_7 \dots Q_1 Q_0)_{2^{64}} = (a_{511} \dots a_1 a_0)_2. \tag{30}$$

The latter integer is mathematically nicer than the former, because it is

$$\sum_{k=0}^{511} 2^k a_k = \sum_{k=0}^{511} 2^k [2k + 1 \text{ is prime}] = \left( \sum_{k=0}^\infty 2^k [2k + 1 \text{ is prime}] \right) \bmod 2^{512}. \tag{31}$$

<!-- [Vol. 4A | Book Page 139 | PDF Page 156] -->
<a id="page-139"></a>

**Table 2**
THE LITTLE-ENDIAN VIEW OF A 32-BYTE MEMORY

![Table 2. The little-endian view of a 32-byte memory](../../assets/vol4a/table_7_1_3_2.png)

Notice, however, that we used $(Q_7 \dots Q_1 Q_0)_{2^{64}}$ to get this simple result, not $(Q_0 Q_1 \dots Q_7)_{2^{64}}$. The other number,

$$(Q_0 Q_1 \dots Q_7)_{2^{64}} = (a_{63} \dots a_1 a_0 a_{127} \dots a_{65} a_{64} a_{191} \dots a_{385} a_{384} a_{511} \dots a_{449} a_{448})_2$$

is in fact quite weird, and it has no really nice formula. (See exercise 25.)

Endianness has important consequences, because most computers allow individual bytes of the memory to be addressed as well as register-sized units. `MMIX` has a big-endian architecture; therefore if register `x` contains the 64-bit number ${^\#\texttt{0123456789abcdef}}$, and if we use the commands '`STOU x,0; LDBU y,1`' to store `x` into octabyte location 0 and read back the byte in location 1, the result in register `y` will be ${^\#\texttt{23}}$. On machines with a little-endian architecture, the analogous commands would set $\texttt{y} \leftarrow {^\#\texttt{cd}}$ instead; ${^\#\texttt{23}}$ would be byte 6.

Tables 1 and 2 illustrate the competing "world views" of big-endian and little-endian aficionados. The big-endian approach is basically top-down, with bit 0 and byte 0 at the top left; the little-endian approach is basically bottom-up, with bit 0 and byte 0 at the bottom right. Because of this difference, great care is necessary when transmitting data from one kind of computer to another, or when writing programs that are supposed to give equivalent results in both cases. On the other hand, our example of the $Q$ table for primes shows that we can perfectly well use a little-endian packing convention on a big-endian computer

<!-- [Vol. 4A | Book Page 140 | PDF Page 157] -->
<a id="page-140"></a>

like `MMIX`, or vice versa. The difference is noticeable only when data is loaded and stored in different-sized chunks, or passed between machines.

**Working with the rightmost bits.** Big-endian and little-endian approaches aren't readily interchangeable in general, because the laws of arithmetic send signals leftward from the bits that are "least significant." Some of the most important bitwise manipulation techniques are based on this fact.

If $x$ is almost any nonzero 2-adic integer, we can write its bits in the form

$$x = (\alpha\,01^a 10^b)_2; \tag{32}$$

in other words, $x$ consists of some arbitrary (but infinite) binary string $\alpha$, followed by a 0, which is followed by $a + 1$ ones, and followed by $b$ zeros, for some $a \ge 0$ and $b \ge 0$. (The exceptions occur when $x = -2^b$; then $a = \infty$.) Consequently

$$\begin{align}
\bar{x} &= (\bar{\alpha}\,10^a 01^b)_2, \tag{33} \\
x - 1 &= (\alpha\,01^a 01^b)_2, \tag{34} \\
-x &= (\bar{\alpha}\,10^a 10^b)_2; \tag{35}
\end{align}$$

and we see that $\bar{x} + 1 = -x = \overline{x - 1}$, in agreement with (16) and (17). With two operations we can therefore compute relatives of $x$ in several useful ways:

$$\begin{align}
x \mathbin{\&} (x - 1) &= (\;\alpha\,01^a 00^b)_2 && [\text{remove the rightmost 1}]; \tag{36} \\
x \mathbin{\&} {-x} &= (0^\infty 00^a 10^b)_2 && [\text{extract the rightmost 1}]; \tag{37} \\
x \mathbin{|} {-x} &= (1^\infty 11^a 10^b)_2 && [\text{smear the rightmost 1 to the left}]; \tag{38} \\
x \oplus {-x} &= (1^\infty 11^a 00^b)_2 && [\text{remove and smear it to the left}]; \tag{39} \\
x \mathbin{|} (x - 1) &= (\;\alpha\,01^a 11^b)_2 && [\text{smear the rightmost 1 to the right}]; \tag{40} \\
x \oplus (x - 1) &= (0^\infty 00^a 11^b)_2 && [\text{extract and smear it to the right}]; \tag{41} \\
\bar{x} \mathbin{\&} (x - 1) &= (0^\infty 00^a 01^b)_2 && [\text{extract, remove, and smear it to the right}]. \tag{42}
\end{align}$$

And two further operations produce yet another variant:

$$((x \mathbin{|} (x - 1)) + 1) \mathbin{\&} x = (\;\alpha\,00^a 00^b)_2 \quad [\text{remove the rightmost run of 1s}]. \tag{43}$$

When $x = 0$, five of these formulas produce $0$, the other three give $-1$. [Formula (36) is due to Peter Wegner, *CACM* **3** (1960), 322; and (43) is due to H. Tim Gladwin, *CACM* **14** (1971), 407–408. See also Henry S. Warren, Jr., *CACM* **20** (1977), 439–441.]

The quantity $b$ in these formulas, which specifies the number of trailing zeros in $x$, is called the *ruler function* of $x$ and written $\rho x$, because it is related to the lengths of the tick marks that are often used to indicate fractions of an inch: '$\lvert\overline{\,\shortmid\,\lvert\,\shortmid\,\big\vert\,\shortmid\,\lvert\,\shortmid\,\Big\vert\,\shortmid\,\lvert\,\shortmid\,\big\vert\,\shortmid\,\lvert\,\shortmid\,}\rvert$'. In general, $\rho x$ is the largest integer $k$ such that $2^k$ divides $x$, when $x \ne 0$; and we define $\rho 0 = \infty$. The recurrence relations

$$\rho(2x + 1) = 0, \qquad \rho(2x) = \rho(x) + 1 \tag{44}$$

also serve to define $\rho x$ for nonzero $x$. Another handy relation is worthy of note,

$$\rho(x - y) = \rho(x \oplus y). \tag{45}$$

<!-- [Vol. 4A | Book Page 141 | PDF Page 158] -->
<a id="page-141"></a>

The elegant formula $x \mathbin{\&} {-x}$ in (37) allows us to *extract* the rightmost 1 bit very nicely, but we often want to identify exactly which bit it is. The ruler function can be computed in many ways, and the best method often depends heavily on the computer that is being used. For example, a two-instruction sequence due to J. Dallos does the job quickly and easily on `MMIX` (see (42)):

$$\texttt{SUBU t,x,1; SADD rho,t,x.} \tag{46}$$

(See exercise 30 for the case $x = 0$.) We shall discuss here two approaches that do not rely on exotic commands like `SADD`; and later, after learning a few more techniques, we'll consider a third way.

The first general-purpose method makes use of "magic mask" constants $\mu_k$ that prove to be useful in many other applications, namely

$$\begin{aligned}
\mu_0 &= (\dots 101010101010101010101010101010101)_2 = -1/3, \\
\mu_1 &= (\dots 100110011001100110011001100110011)_2 = -1/5, \\
\mu_2 &= (\dots 100001111000011110000111100001111)_2 = -1/17,
\end{aligned} \tag{47}$$

and so on. In general $\mu_k$ is the infinite 2-adic fraction $-1/(2^{2^k} + 1)$, because $(2^{2^k} + 1)\mu_k = (\mu_k \ll 2^k) + \mu_k = (\dots 11111)_2 = -1$. On a computer that has $2^d$-bit registers we don't need infinite precision, of course, so we use the truncated constants

$$\mu_{d,k} = (2^{2^d} - 1)/(2^{2^k} + 1) \qquad \text{for } 0 \le k < d. \tag{48}$$

These constants are familiar from our study of Boolean evaluation, because they are the truth tables of the projection functions $x_{d-k}$ (see, for example, 7.1.2–(7)).

When $x$ is a power of 2, we can use these masks to compute

$$\rho x = [x \mathbin{\&} \mu_0 = 0] + 2[x \mathbin{\&} \mu_1 = 0] + 4[x \mathbin{\&} \mu_2 = 0] + 8[x \mathbin{\&} \mu_3 = 0] + \cdots, \tag{49}$$

because $[2^j \mathbin{\&} \mu_k = 0] = j_k$ when $j = (\dots j_3 j_2 j_1 j_0)_2$. Thus, on a $2^d$-bit computer, we can start with $\rho \leftarrow 0$ and $y \leftarrow x \mathbin{\&} {-x}$; then set $\rho \leftarrow \rho + 2^k$ if $y \mathbin{\&} \mu_{d,k} = 0$, for $0 \le k < d$. This procedure gives $\rho = \rho x$ when $x \ne 0$. (It also gives $\rho 0 = 2^d - 1$, an anomalous value that may need to be corrected; see exercise 30.)

For example, the corresponding `MMIX` program might look like this:

$$\begin{array}{l}
\texttt{m0 GREG \#5555555555555555 ;m1 GREG \#3333333333333333;} \\
\texttt{m2 GREG \#0f0f0f0f0f0f0f0f ;m3 GREG \#00ff00ff00ff00ff;} \\
\texttt{m4 GREG \#0000ffff0000ffff ;m5 GREG \#00000000ffffffff;} \\
\texttt{ NEGU y,x; AND y,x,y; AND q,y,m5; ZSZ rho,q,32;} \\
\texttt{ AND q,y,m4; ADD t,rho,16; CSZ rho,q,t;} \\
\texttt{ AND q,y,m3; ADD t,rho,8;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m2; ADD t,rho,4;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m1; ADD t,rho,2;  CSZ rho,q,t;} \\
\texttt{ AND q,y,m0; ADD t,rho,1;  CSZ rho,q,t;}
\end{array} \tag{50}$$

total time $= 19\upsilon$. Or we could replace the last three lines by

$$\texttt{SRU y,y,rho; LDB t,rhotab,y; ADD rho,rho,t} \tag{51}$$

where `rhotab` points to the beginning of an appropriate 129-byte table (only eight of whose entries are actually used). The total time would then be $\mu + 13\upsilon$.

<!-- [Vol. 4A | Book Page 142 | PDF Page 159] -->
<a id="page-142"></a>

The second general-purpose approach to the computation of $\rho x$ is quite different. On a 64-bit machine it starts as before, with $y \leftarrow x \mathbin{\&} {-x}$; but then it simply sets

$$\rho \leftarrow \mathit{decode}\bigl[((a \cdot y) \bmod 2^{64}) \gg 58\bigr], \tag{52}$$

where $a$ is a suitable multiplier and $\mathit{decode}$ is a suitable 64-byte table. The constant $a = (a_{63}\dots a_1 a_0)_2$ must have the property that its 64 substrings

$$a_{63}a_{62}\dots a_{58},\; a_{62}a_{61}\dots a_{57},\; \dots,\; a_5 a_4\dots a_0,\; a_4 a_3 a_2 a_1 a_0 0,\; \dots,\; a_0 00000$$

are distinct. Exercise 2.3.4.2–23 shows that many such "de Bruijn cycles" exist; for example, we can use M. H. Martin's constant ${^\#\texttt{03f79d71b4ca8b09}}$, which is discussed in exercise 3.2.2–17. The decoding table $\mathit{decode}[0], \dots, \mathit{decode}[63]$ is then

$$\begin{matrix}
00, 01, 56, 02, 57, 49, 28, 03, 61, 58, 42, 50, 38, 29, 17, 04, \\
62, 47, 59, 36, 45, 43, 51, 22, 53, 39, 33, 30, 24, 18, 12, 05, \\
63, 55, 48, 27, 60, 41, 37, 16, 46, 35, 44, 21, 52, 32, 23, 11, \\
54, 26, 40, 15, 34, 20, 31, 10, 25, 14, 19, 09, 13, 08, 07, 06.
\end{matrix} \tag{53}$$

[This technique was devised in 1967 by Luther Woodrum of IBM's Systems Development Division (unpublished); many other programmers have subsequently discovered it independently.]

**Working with the leftmost bits.** The function $\lambda x = \lfloor \lg x \rfloor$, which is dual to $\rho x$ because it locates the *leftmost* 1 when $x > 0$, was introduced in Eq. 4.6.3–(6). It satisfies the recurrence

$$\lambda 1 = 0; \qquad \lambda(2x) = \lambda(2x + 1) = \lambda(x) + 1 \quad \text{for } x > 0; \tag{54}$$

and it is undefined when $x$ is not a positive integer. What is a good way to compute it? Once again `MMIX` provides a quick-but-tricky solution:

$$\texttt{FLOTU y,ROUND\_DOWN,x; SUB y,y,fone; SR lam,y,52} \tag{55}$$

where $\texttt{fone} = {^\#\texttt{3ff0000000000000}}$ is the floating point representation of $1.0$. (Total time $6\upsilon$.) This code floats $x$, then extracts the exponent.

But if floating point conversion is not readily available, a binary reduction strategy works fairly well on a $2^d$-bit machine. We can start with $\lambda \leftarrow 0$ and $y \leftarrow x$; then we set $\lambda \leftarrow \lambda + 2^k$ and $y \leftarrow y \gg 2^k$ if $y \gg 2^k \ne 0$, for $k = d - 1, \dots, 1, 0$ (or until $k$ is reduced to the point where a short table can be used to finish up). The `MMIX` code analogous to (50) and (51) is now

$$\begin{array}{l}
\texttt{SRU y,x,32; ZSNZ lam,y,32;} \\
\texttt{ADD t,lam,16; SRU y,x,t; CSNZ lam,y,t;} \\
\texttt{ADD t,lam,8;  SRU y,x,t; CSNZ lam,y,t;} \\
\texttt{SRU y,x,lam;  LDB t,lamtab,y; ADD lam,lam,t;}
\end{array} \tag{56}$$

and the total time is $\mu + 11\upsilon$. In this case table `lamtab` has 256 entries, namely $\lambda x$ for $0 \le x < 256$. Notice that the "conditional set" (`CS`) and "zero or set" (`ZS`) instructions have been used here and in (50) instead of branch instructions.

<!-- [Vol. 4A | Book Page 143 | PDF Page 160] -->
<a id="page-143"></a>

There appears to be no simple way to extract the leftmost 1 bit that appears in a register, analogous to the trick by which we extracted the rightmost 1 in (37). For this purpose we could compute $y \leftarrow \lambda x$ and then $1 \ll y$, if $x \ne 0$; but a binary "smearing right" method is somewhat shorter and faster:

$$\begin{gathered}
\text{Set } y \leftarrow x, \text{ then } y \leftarrow y \mathbin{|} (y \gg 2^k) \text{ for } 0 \le k < d. \\
\text{The leftmost 1 bit of } x \text{ is then } y - (y \gg 1).
\end{gathered} \tag{57}$$

[These non-floating-point methods have been suggested by H. S. Warren, Jr.]

Other operations at the left of a register, like removing the leftmost run of 1s, are harder yet; see exercise 39. But there is a remarkably simple, machine-independent way to determine whether or not $\lambda x = \lambda y$, given unsigned integers $x$ and $y$, in spite of the fact that we can't compute $\lambda x$ or $\lambda y$ quickly:

$$\lambda x = \lambda y \qquad \text{if and only if} \qquad x \oplus y \le x \mathbin{\&} y. \tag{58}$$

[See exercise 40. This elegant relation was discovered by W. C. Lynch in 2006.] We will use (58) below, to devise another way to compute $\lambda x$.

**Sideways addition.** Binary $n$-bit numbers $x = (x_{n-1}\dots x_1 x_0)_2$ are often used to represent subsets $X$ of the $n$-element universe $\{0, 1, \dots, n - 1\}$, with $k \in X$ if and only if $2^k \subseteq x$. The functions $\lambda x$ and $\rho x$ then represent the largest and smallest elements of $X$. The function

$$\nu x = x_{n-1} + \dots + x_1 + x_0, \tag{59}$$

which is called the "sideways sum" or "population count" of $x$, also has obvious importance in this connection, because it represents the cardinality $|X|$, namely the number of elements in $X$. This function, which we considered in 4.6.3–(7), satisfies the recurrence

$$\nu 0 = 0; \qquad \nu(2x) = \nu(x) \quad \text{and} \quad \nu(2x + 1) = \nu(x) + 1, \quad \text{for } x \ge 0. \tag{60}$$

It also has an interesting connection with the ruler function (exercise 1.2.5–11),

$$\rho x = 1 + \nu(x - 1) - \nu x; \qquad \text{equivalently,} \quad \sum_{k=1}^n \rho k = n - \nu n. \tag{61}$$

The first textbook on programming, *The Preparation of Programs for an Electronic Digital Computer* by Wilkes, Wheeler, and Gill, second edition (Reading, Mass.: Addison–Wesley, 1957), 155, 191–193, presented an interesting subroutine for sideways addition due to D. B. Gillies and J. C. P. Miller. Their method was devised for the 35-bit numbers of the EDSAC, but it is readily converted to the following 64-bit procedure for $\nu x$ when $x = (x_{63}\dots x_1 x_0)_2$:

$$\begin{aligned}
&\text{Set } y \leftarrow x - ((x \gg 1) \mathbin{\&} \mu_0). \;\; (\text{Now } y = (u_{31}\dots u_1 u_0)_4,\text{ where } u_j = x_{2j+1} + x_{2j}.) \\
&\text{Set } y \leftarrow (y \mathbin{\&} \mu_1) + ((y \gg 2) \mathbin{\&} \mu_1). \;\; (\text{Now } y = (v_{15}\dots v_1 v_0)_{16},\; v_j = u_{2j+1} + u_{2j}.) \\
&\text{Set } y \leftarrow (y + (y \gg 4)) \mathbin{\&} \mu_2. \;\; (\text{Now } y = (w_7\dots w_1 w_0)_{256},\; w_j = v_{2j+1} + v_{2j}.) \\
&\text{Finally } \nu \leftarrow ((a \cdot y) \bmod 2^{64}) \gg 56,\text{ where } a = (11111111)_{256}.
\end{aligned} \tag{62}$$

The last step cleverly computes $y \bmod 255 = w_7 + \dots + w_1 + w_0$ via multiplication, using the fact that the sum fits comfortably in eight bits. [David Muller had programmed a similar method for the ILLIAC I machine in 1954.]

<!-- [Vol. 4A | Book Page 144 | PDF Page 161] -->
<a id="page-144"></a>

If $x$ is expected to be "sparse," having at most a few 1-bits, we can use a faster method [P. Wegner, *CACM* **3** (1960), 322]:

$$\text{Set } \nu \leftarrow 0,\; y \leftarrow x.\text{ Then while } y \ne 0,\text{ set } \nu \leftarrow \nu + 1,\; y \leftarrow y \mathbin{\&} (y - 1). \tag{63}$$

A similar approach, using $y \leftarrow y \mathbin{|} (y + 1)$, works when $x$ is expected to be "dense."

**Bit reversal.** For our next trick, let's change $x = (x_{63}\dots x_1 x_0)_2$ to its left-right mirror image, $x^R = (x_0 x_1\dots x_{63})_2$. Anybody who has been following the developments so far, seeing methods like (50), (56), (57), and (62), will probably think, "Aha — once again we can divide by 2 and conquer! If we've already discovered how to reverse 32-bit numbers, we can reverse 64-bit numbers almost as fast, because $(xy)^R = y^R x^R$. All we have to do is apply the 32-bit method in parallel to both halves of the register, then swap the left half with the right half."

Right. For example, we can reverse an 8-bit string in three easy steps:

$$\begin{array}{ll}
\text{Given} & x_7 x_6 x_5 x_4 x_3 x_2 x_1 x_0 \\
\text{Swap bits} & x_6 x_7 x_4 x_5 x_2 x_3 x_0 x_1 \\
\text{Swap nyps} & x_4 x_5 x_6 x_7 x_0 x_1 x_2 x_3 \\
\text{Swap nybbles} & x_0 x_1 x_2 x_3 x_4 x_5 x_6 x_7
\end{array} \tag{64}$$

And six such easy steps will reverse 64 bits. Fortunately, each of the swapping operations turns out to be quite simple with the help of the magic masks $\mu_k$:

$$\begin{aligned}
y &\leftarrow (x \gg 1) \mathbin{\&} \mu_0, \quad z \leftarrow (x \mathbin{\&} \mu_0) \ll 1, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 2) \mathbin{\&} \mu_1, \quad z \leftarrow (x \mathbin{\&} \mu_1) \ll 2, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 4) \mathbin{\&} \mu_2, \quad z \leftarrow (x \mathbin{\&} \mu_2) \ll 4, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 8) \mathbin{\&} \mu_3, \quad z \leftarrow (x \mathbin{\&} \mu_3) \ll 8, \quad x \leftarrow y \mathbin{|} z; \\
y &\leftarrow (x \gg 16) \mathbin{\&} \mu_4, \quad z \leftarrow (x \mathbin{\&} \mu_4) \ll 16, \quad x \leftarrow y \mathbin{|} z; \\
x &\leftarrow (x \gg 32) \mathbin{|} ((x \ll 32) \bmod 2^{64}).
\end{aligned} \tag{65}$$

[Christopher Strachey foresaw some aspects of this construction in *CACM* **4** (1961), 146, and a similar *ternary* method was devised in 1973 by Bruce Baumgart (see exercise 49). The mature algorithm (65) was presented by Henry S. Warren, Jr., in *Hacker's Delight* (Addison–Wesley, 2002), 102.]

But `MMIX` is once again able to trump this general-purpose technique with less traditional commands that do the job much faster. Consider

$$\texttt{rev GREG \#0102040810204080; MOR x,x,rev; MOR x,rev,x;} \tag{66}$$

the first `MOR` instruction reverses the bytes of $x$ from big-endian to little-endian or vice versa, while the second reverses the bits within each byte.

**Bit swapping.** Suppose we only want to interchange two bits within a register, $x_i \leftrightarrow x_j$, where $i > j$. What would be a good way to proceed? (Dear reader, please pause for a moment and solve this problem in your head, or with pencil and paper — without looking at the answer below.)

Let $\delta = i - j$. Here is one solution (but don't peek until you're ready):

$$y \leftarrow (x \gg \delta) \mathbin{\&} 2^j, \;\; z \leftarrow (x \mathbin{\&} 2^j) \ll \delta, \;\; x \leftarrow (x \mathbin{\&} m) \mathbin{|} y \mathbin{|} z, \;\text{ where } \overline{m} = 2^i \mathbin{|} 2^j. \tag{67}$$

<!-- [Vol. 4A | Book Page 145 | PDF Page 162] -->
<a id="page-145"></a>

It uses two shifts and five bitwise Boolean operations, assuming that $i$ and $j$ are given constants. It is like each of the first lines of (65), except that a new mask $m$ is needed because $y$ and $z$ don't account for all of the bits of $x$.

We can, however, do better, saving one operation and one constant:

$$y \leftarrow (x \oplus (x \gg \delta)) \mathbin{\&} 2^j, \qquad x \leftarrow x \oplus y \oplus (y \ll \delta). \tag{68}$$

The first assignment now puts $x_i \oplus x_j$ into position $j$; the second changes $x_i$ to $x_i \oplus (x_i \oplus x_j)$ and $x_j$ to $x_j \oplus (x_i \oplus x_j)$, as desired. In general it's often wise to convert a problem of the form "change $x$ to $f(x)$" into a problem of the form "change $x$ to $x \oplus g(x)$," since the bit-difference $g(x)$ might be easy to calculate.

On the other hand, there's a sense in which (67) might be preferable to (68), because the assignments to $y$ and $z$ in (67) can sometimes be performed simultaneously. When expressed as a circuit, (67) has a depth of 4 while (68) has depth 5.

Operation (68) can of course be used to swap several pairs of bits simultaneously, when we use a mask $\theta$ that's more general than $2^j$:

$$y \leftarrow (x \oplus (x \gg \delta)) \mathbin{\&} \theta, \qquad x \leftarrow x \oplus y \oplus (y \ll \delta). \tag{69}$$

Let us call this operation a "$\delta$-swap," because it allows us to swap any nonoverlapping pairs of bits that are $\delta$ places apart. The mask $\theta$ has a 1 in the rightmost position of each pair that's supposed to be swapped. For example, (69) will swap the leftmost 25 bits of a 64-bit word with the rightmost 25 bits, while leaving the 14 middle bits untouched, if we let $\delta = 39$ and $\theta = 2^{25} - 1 = {^\#\texttt{1ffffff}}$.

Indeed, there's an astonishing way to reverse 64 bits using $\delta$-swaps, namely

$$\begin{aligned}
y &\leftarrow (x \gg 1) \mathbin{\&} \mu_0, \quad z \leftarrow (x \mathbin{\&} \mu_0) \ll 1, \quad x \leftarrow y \mathbin{|} z, \\
y &\leftarrow (x \oplus (x \gg 4)) \mathbin{\&} {^\#\texttt{0300c0303030c303}}, \quad x \leftarrow x \oplus y \oplus (y \ll 4), \\
y &\leftarrow (x \oplus (x \gg 8)) \mathbin{\&} {^\#\texttt{00c0300c03f0003f}}, \quad x \leftarrow x \oplus y \oplus (y \ll 8), \\
y &\leftarrow (x \oplus (x \gg 20)) \mathbin{\&} {^\#\texttt{00000ffc00003fff}}, \quad x \leftarrow x \oplus y \oplus (y \ll 20), \\
x &\leftarrow (x \gg 34) \mathbin{|} ((x \ll 30) \bmod 2^{64}),
\end{aligned} \tag{70}$$

saving two of the bitwise operations in (65) even though (65) looks "optimum."

**\*Bit permutation in general.** The methods we've just seen can be extended to obtain an *arbitrary* permutation of the bits in a register. In fact, there always exist masks $\theta_0, \dots, \theta_5, \hat{\theta}_4, \dots, \hat{\theta}_0$ such that the following operations transform $x = (x_{63}\dots x_1 x_0)_2$ into any desired rearrangement $x^\pi = (x_{63\pi}\dots x_{1\pi} x_{0\pi})_2$ of its bits:

$$\begin{aligned}
x &\leftarrow 2^k\text{-swap of } x \text{ with mask } \theta_k, \text{ for } k = 0, 1, 2, 3, 4, 5; \\
x &\leftarrow 2^k\text{-swap of } x \text{ with mask } \hat{\theta}_k, \text{ for } k = 4, 3, 2, 1, 0.
\end{aligned} \tag{71}$$

In general, a permutation of $2^d$ bits can be achieved with $2d - 1$ such steps, using appropriate masks $\theta_k$ and $\hat{\theta}_k$, where the swap distances are respectively $2^0, 2^1, \dots, 2^{d-1}, \dots, 2^1, 2^0$.

To prove this fact, we can use a special case of the permutation networks discovered independently by A. M. Duguid and J. Le Corre in 1959, based on earlier work of D. Slepian [see V. E. Benes, *Mathematical Theory of Connecting Networks and Telephone Traffic* (New York: Academic Press, 1965), Section 3.3].

<!-- [Vol. 4A | Book Page 146 | PDF Page 163] -->
<a id="page-146"></a>

Figure 12 shows a permutation network $P(2n)$ for $2n$ elements constructed from two permutation networks for $n$ elements, when $n = 4$. Each '$\raisebox{-2pt}{\circ}\!\!-\!\!\raisebox{2pt}{\circ}$' connection between two lines represents a *crossbar module* that either leaves the line contents unaltered or interchanges them, as the data flows from left to right. To start the recursion when $n = 1$, we let $P(2)$ consist of a single crossbar. Every setting of the individual crossbars clearly causes $P(2n)$ to produce a permutation of its inputs; conversely, we will show that any permutation of the $2n$ inputs can be achieved if we are clever enough to set the crossbars appropriately.

The construction of Fig. 12 is best understood by considering an example. Suppose we want to route the inputs $(0, 1, 2, 3, 4, 5, 6, 7)$ to $(3, 2, 4, 1, 6, 0, 5, 7)$, respectively. The first job is to determine the contents of the lines just after the first column of crossbars and just before the last column, since we can then use a similar method to set the crossbars in the inner $P(4)$'s. Thus, in the network

![Equation (72): 8-line permutation network](../../assets/vol4a/eq_7_1_3_72.png)

$$\tag{72}$$

we want to find permutations `abcdefgh` and `ABCDEFGH` such that $\{\texttt{a}, \texttt{b}\} = \{0, 1\}$, $\{\texttt{c}, \texttt{d}\} = \{2, 3\}$, $\dots$, $\{\texttt{g}, \texttt{h}\} = \{6, 7\}$, $\{\texttt{a}, \texttt{c}, \texttt{e}, \texttt{g}\} = \{\texttt{A}, \texttt{C}, \texttt{E}, \texttt{G}\}$, $\{\texttt{b}, \texttt{d}, \texttt{f}, \texttt{h}\} = \{\texttt{B}, \texttt{D}, \texttt{F}, \texttt{H}\}$, $\{\texttt{A}, \texttt{B}\} = \{3, 2\}$, $\{\texttt{C}, \texttt{D}\} = \{4, 1\}$, $\dots$, $\{\texttt{G}, \texttt{H}\} = \{5, 7\}$. Starting at the bottom, let us choose $\texttt{h} = 7$, because we don't wish to disturb the contents of that line unless necessary. Then the following choices are *forced*:

$$\texttt{H} = 7;\; \texttt{G} = 5;\; \texttt{e} = 5;\; \texttt{f} = 4;\; \texttt{D} = 4;\; \texttt{C} = 1;\; \texttt{a} = 1;\; \texttt{b} = 0;\; \texttt{F} = 0;\; \texttt{E} = 6;\; \texttt{g} = 6. \tag{73}$$

If we had chosen $\texttt{h} = 6$, the forcing pattern would have been similar but reversed,

$$\texttt{F} = 6;\; \texttt{E} = 0;\; \texttt{a} = 0;\; \texttt{b} = 1;\; \texttt{D} = 1;\; \texttt{C} = 4;\; \texttt{e} = 4;\; \texttt{f} = 5;\; \texttt{H} = 5;\; \texttt{G} = 7;\; \texttt{g} = 7. \tag{74}$$

Options (73) and (74) can both be completed by choosing either $\texttt{d} = 3$ (hence $\texttt{B} = 3$, $\texttt{A} = 2$, $\texttt{c} = 2$) or $\texttt{d} = 2$ (hence $\texttt{B} = 2$, $\texttt{A} = 3$, $\texttt{c} = 3$).

In general the forcing pattern will go in cycles, no matter what permutation we begin with. To see this, consider the graph on eight vertices $\{\texttt{ab}, \texttt{cd}, \texttt{ef}, \texttt{gh}, \texttt{AB}, \texttt{CD}, \texttt{EF}, \texttt{GH}\}$ that has an edge from $\texttt{uv}$ to $\texttt{UV}$ whenever the pair of inputs connected to $\texttt{uv}$ has an element in common with the pair of outputs connected to $\texttt{UV}$. Thus, in our example the edges are $\texttt{ab} \mathrel{—} \texttt{EF}$, $\texttt{ab} \mathrel{—} \texttt{CD}$, $\texttt{cd} \mathrel{—} \texttt{AB}$, $\texttt{cd} \mathrel{—} \texttt{AB}$, $\texttt{ef} \mathrel{—} \texttt{CD}$, $\texttt{ef} \mathrel{—} \texttt{GH}$, $\texttt{gh} \mathrel{—} \texttt{EF}$, $\texttt{gh} \mathrel{—} \texttt{GH}$. We have a "double bond" between $\texttt{cd}$ and $\texttt{AB}$, since the inputs connected to $\texttt{c}$ and $\texttt{d}$ are exactly the outputs connected to $\texttt{A}$ and $\texttt{B}$; subject to this slight bending of the strict definition of a graph, we see that each vertex is adjacent to exactly two other vertices, and lowercase vertices are always adjacent to uppercase ones. Therefore the graph

<!-- [Vol. 4A | Book Page 147 | PDF Page 164] -->
<a id="page-147"></a>

![Fig. 12. The inside of a black box $P(2n)$ that permutes $2n$ elements in all possible ways, when $n > 1$. (Illustrated for $n = 4$.)](../../assets/vol4a/fig_7_1_3_12.png)

**Fig. 12.** The inside of a black box $P(2n)$ that permutes $2n$ elements in all possible ways, when $n > 1$. (Illustrated for $n = 4$.)

always consists of disjoint cycles of even length. In our example, the cycles are

$$\begin{array}{ccccc}
 & \texttt{EF} \mathrel{—} \texttt{gh} & \\
\texttt{ab} \!\begin{array}{c} \diagup \\ \diagdown \end{array}\! & & \!\begin{array}{c} \diagdown \\ \diagup \end{array}\! \texttt{GH} & \qquad \texttt{cd} \mathrel{=} \texttt{AB}, \\
 & \texttt{CD} \mathrel{—} \texttt{ef} &
\end{array} \tag{75}$$

where the longer cycle corresponds to (73) and (74). If there are $k$ different cycles, there will be $2^k$ different ways to specify the behavior of the first and last columns of crossbars.

To complete the network, we can process the inner 4-element permutations in the same way; and *any* $2^d$-element permutation is achievable in this same recursive fashion. The resulting crossbar settings determine the masks $\theta_j$ and $\hat{\theta}_j$ of (71). Some choices of crossbars may lead to a mask that is entirely zero; then we can eliminate the corresponding stage of the computation.

If the input and output are identical on the bottom lines of the network, our construction shows how to ensure that none of the crossbars touching those lines are active. For example, the 64-bit algorithm in (71) could be used also with a 60-bit register, without needing the four extra bits for any intermediate results.

Of course we can often beat the general procedure of (71) in special cases. For example, exercise 52 shows that method (71) needs nine swapping steps to transpose an $8 \times 8$ matrix, but in fact three swaps suffice:

$$\begin{array}{cccc}
\text{Given} & \text{7-swap} & \text{14-swap} & \text{28-swap} \\[2pt]
\begin{smallmatrix}
00 & 01 & 02 & 03 & 04 & 05 & 06 & 07 \\
10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 \\
30 & 31 & 32 & 33 & 34 & 35 & 36 & 37 \\
40 & 41 & 42 & 43 & 44 & 45 & 46 & 47 \\
50 & 51 & 52 & 53 & 54 & 55 & 56 & 57 \\
60 & 61 & 62 & 63 & 64 & 65 & 66 & 67 \\
70 & 71 & 72 & 73 & 74 & 75 & 76 & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & \mathbf{10} & 02 & \mathbf{12} & 04 & \mathbf{14} & 06 & \mathbf{16} \\
\mathbf{01} & 11 & \mathbf{03} & 13 & \mathbf{05} & 15 & \mathbf{07} & 17 \\
20 & \mathbf{30} & 22 & \mathbf{32} & 24 & \mathbf{34} & 26 & \mathbf{36} \\
\mathbf{21} & 31 & \mathbf{23} & 33 & \mathbf{25} & 35 & \mathbf{27} & 37 \\
40 & \mathbf{50} & 42 & \mathbf{52} & 44 & \mathbf{54} & 46 & \mathbf{56} \\
\mathbf{41} & 51 & \mathbf{43} & 53 & \mathbf{45} & 55 & \mathbf{47} & 57 \\
60 & \mathbf{70} & 62 & \mathbf{72} & 64 & \mathbf{74} & 66 & \mathbf{76} \\
\mathbf{61} & 71 & \mathbf{63} & 73 & \mathbf{65} & 75 & \mathbf{67} & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & 10 & \mathbf{20} & \mathbf{30} & 04 & 14 & \mathbf{24} & \mathbf{34} \\
01 & 11 & \mathbf{21} & \mathbf{31} & 05 & 15 & \mathbf{25} & \mathbf{35} \\
\mathbf{02} & \mathbf{12} & 22 & 32 & \mathbf{06} & \mathbf{16} & 26 & 36 \\
\mathbf{03} & \mathbf{13} & 23 & 33 & \mathbf{07} & \mathbf{17} & 27 & 37 \\
40 & 50 & \mathbf{60} & \mathbf{70} & 44 & 54 & \mathbf{64} & \mathbf{74} \\
41 & 51 & \mathbf{61} & \mathbf{71} & 45 & 55 & \mathbf{65} & \mathbf{75} \\
\mathbf{42} & \mathbf{52} & 62 & 72 & \mathbf{46} & \mathbf{56} & 66 & 76 \\
\mathbf{43} & \mathbf{53} & 63 & 73 & \mathbf{47} & \mathbf{57} & 67 & 77
\end{smallmatrix} &
\begin{smallmatrix}
00 & 10 & 20 & 30 & \mathbf{40} & \mathbf{50} & \mathbf{60} & \mathbf{70} \\
01 & 11 & 21 & 31 & \mathbf{41} & \mathbf{51} & \mathbf{61} & \mathbf{71} \\
02 & 12 & 22 & 32 & \mathbf{42} & \mathbf{52} & \mathbf{62} & \mathbf{72} \\
03 & 13 & 23 & 33 & \mathbf{43} & \mathbf{53} & \mathbf{63} & \mathbf{73} \\
\mathbf{04} & \mathbf{14} & \mathbf{24} & \mathbf{34} & 44 & 54 & 64 & 74 \\
\mathbf{05} & \mathbf{15} & \mathbf{25} & \mathbf{35} & 45 & 55 & 65 & 75 \\
\mathbf{06} & \mathbf{16} & \mathbf{26} & \mathbf{36} & 46 & 56 & 66 & 76 \\
\mathbf{07} & \mathbf{17} & \mathbf{27} & \mathbf{37} & 47 & 57 & 67 & 77
\end{smallmatrix}
\end{array}$$

The "perfect shuffle" is another bit permutation that arises frequently in practice. If $x = (\dots x_2 x_1 x_0)_2$ and $y = (\dots y_2 y_1 y_0)_2$ are any 2-adic integers, we define $x \mathbin{\ddagger} y$ ("$x$ zip $y$," the *zipper function* of $x$ and $y$) by interleaving their bits:

$$x \mathbin{\ddagger} y = (\dots x_2 y_2 x_1 y_1 x_0 y_0)_2. \tag{76}$$

<!-- [Vol. 4A | Book Page 148 | PDF Page 165] -->
<a id="page-148"></a>

This operation has important applications to the representation of 2-dimensional data, because a small change in either $x$ or $y$ usually causes only a small change in $x \mathbin{\ddagger} y$ (see exercise 86). Notice also that the magic mask constants (47) satisfy

$$\mu_k \mathbin{\ddagger} \mu_k = \mu_{k+1}. \tag{77}$$

If $x$ appears in the left half of a register and $y$ appears in the right half, a perfect shuffle is the permutation that changes the register contents to $x \mathbin{\ddagger} y$.

A sequence of $d - 1$ swapping steps will perfectly shuffle a $2^d$-bit register; in fact, exercise 53 shows that there are several ways to achieve this. Once again, therefore, we are able to improve on the $(2d - 1)$-step method of (71) and Fig. 12.

Conversely, suppose we're given the shuffled value $z = x \mathbin{\ddagger} y$ in a $2^d$-bit register; is there an efficient way to extract the original value of $y$? Sure: If the $d - 1$ swaps that do a perfect shuffle are performed in reverse order, they'll undo the shuffle and recover both $x$ and $y$. But if only $y$ is wanted, we can save half of the work: Start with $y \leftarrow z \mathbin{\&} \mu_0$; then set $y \leftarrow (y + (y \gg 2^{k-1})) \mathbin{\&} \mu_k$ for $k = 1, \dots, d - 1$. For example, when $d = 3$ this procedure goes $(0 y_3 0 y_2 0 y_1 0 y_0)_2 \mapsto (00 y_3 y_2 00 y_1 y_0)_2 \mapsto (0000 y_3 y_2 y_1 y_0)_2$. "Divide and conquer" conquers again.

Consider now a more general problem, where we want to extract and compress an *arbitrary* subset of a register's bits. Suppose we're given a $2^d$-bit word $z = (z_{2^d-1}\dots z_1 z_0)_2$ and a mask $\chi = (\chi_{2^d-1}\dots \chi_1 \chi_0)_2$ that has $s$ 1-bits; thus $\nu\chi = s$. The problem is to assemble the compact subword

$$y = (y_{s-1}\dots y_1 y_0)_2 = (z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2, \tag{78}$$

where $j_{s-1} > \dots > j_1 > j_0$ are the indices where $\chi_j = 1$. For example, if $d = 3$ and $\chi = (10110010)_2$, we want to transform $z = (y_3 x_3 y_2 y_1 x_2 x_1 y_0 x_0)_2$ into $y = (y_3 y_2 y_1 y_0)_2$. (The problem of going from $x \mathbin{\ddagger} y$ to $y$, considered above, is the special case $\chi = \mu_0$.) We know from (71) that $y$ can be found by $\delta$-swapping, at most $2d - 1$ times; but in this problem the relevant data always moves to the right, so we can speed things up by doing *shifts* instead of swaps.

Let's say that a $\delta$-shift of $x$ with mask $\theta$ is the operation

$$x \leftarrow x \oplus \bigl((x \oplus (x \gg \delta)) \mathbin{\&} \theta\bigr), \tag{79}$$

which changes bit $x_j$ to $x_{j+\delta}$ if $\theta$ has 1 in position $j$ but leaves $x_j$ unchanged otherwise. Guy Steele discovered that there always exist masks $\theta_0, \theta_1, \dots, \theta_{d-1}$ so that the general extraction problem (78) can be solved with a few $\delta$-shifts:

$$\begin{gathered}
\text{Start with } x \leftarrow z;\text{ then do a } 2^k\text{-shift of } x \text{ with mask } \theta_k, \\
\text{for } k = 0, 1, \dots, d - 1;\text{ finally set } y \leftarrow x.
\end{gathered} \tag{80}$$

In fact, the idea for finding appropriate masks is surprisingly simple. Every bit that wants to move a total of exactly $l = (l_{d-1}\dots l_1 l_0)_2$ places to the right should be transported in the $2^k$-shifts for which $l_k = 1$.

For example, suppose $d = 3$ and $\chi = (10110010)_2$. (We must assume that $\chi \ne 0$.) Remembering that some 0s need to be shifted in from the left, we can set $\theta_0 = (00011001)_2$, $\theta_1 = (00000110)_2$, $\theta_2 = (11111000)_2$; then (80) maps

$$(y_3 x_3 y_2 y_1 x_2 x_1 y_0 x_0)_2 \mapsto (y_3 x_3 y_2 y_2 y_1 x_1 y_0 y_0)_2 \mapsto (y_3 x_3 y_2 y_2 y_1 y_2 y_1 y_0)_2 \mapsto (0000 y_3 y_2 y_1 y_0)_2.$$

<!-- [Vol. 4A | Book Page 149 | PDF Page 166] -->
<a id="page-149"></a>

Exercise 69 proves that the bits being extracted will never interfere with each other during their journey. Furthermore, there's a slick way to compute suitable masks $\theta_k$ dynamically from $\chi$, in $O(d^2)$ steps (see exercise 70).

A "sheep-and-goats" or "grouping" operation has been suggested for computer hardware, extending (78) to produce the general unshuffled word

$$(x_{r-1}\dots x_1 x_0 y_{s-1}\dots y_1 y_0)_2 = (z_{i_{r-1}}\dots z_{i_1} z_{i_0} z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2; \tag{81}$$

here $i_{r-1} > \dots > i_1 > i_0$ are the indices where $\chi_i = 0$. But another operation called "gather-flip," which reverses the order of the unmasked bits and gives

$$(x_0 x_1\dots x_{r-1} y_{s-1}\dots y_1 y_0)_2 = (z_{i_0} z_{i_1}\dots z_{i_{r-1}} z_{j_{s-1}}\dots z_{j_1} z_{j_0})_2, \tag{81'}$$

turns out to be more useful and easier to implement. Any permutation of $2^d$ bits is achievable by using either operation, at most $d$ times (see exercises 72 and 73).

Shifting also allows us to go beyond permutations, to arbitrary *mappings* of bits within a register. Suppose we want to transform

$$x = (x_{2^d-1}\dots x_1 x_0)_2 \quad \mapsto \quad x^\varphi = (x_{(2^d-1)\varphi}\dots x_{1\varphi} x_{0\varphi})_2, \tag{82}$$

where $\varphi$ is any of the $(2^d)^{2^d}$ functions from the set $\{0, 1, \dots, 2^d - 1\}$ into itself. K. M. Chung and C. K. Wong [*IEEE Transactions* **C-29** (1980), 1029–1032] introduced an attractive way to do this in $O(d)$ steps by using *cyclic* $\delta$-shifts, which are like (79) except that we set

$$x \leftarrow x \oplus \bigl((x \oplus (x \gg \delta) \oplus (x \ll (2^d - \delta))) \mathbin{\&} \theta\bigr). \tag{83}$$

Their idea is to let $c_l$ be the number of indices $j$ such that $j\varphi = l$, for $0 \le l < 2^d$. Then they find masks $\theta_0, \theta_1, \dots, \theta_{d-1}$ with the property that a cyclic $2^k$-shift of $x$ with mask $\theta_k$, done successively for $0 \le k < d$, will transform $x$ into a number $x'$ that contains exactly $c_l$ copies of bit $x_l$ for each $l$. Finally the general permutation procedure (71) can be used to change $x' \mapsto x^\varphi$.

For example, suppose $d = 3$ and $x^\varphi = (x_3 x_1 x_1 x_0 x_3 x_7 x_5 x_5)_2$. Then we have $(c_0, c_1, c_2, c_3, c_4, c_5, c_6, c_7) = (1, 2, 0, 2, 0, 2, 0, 1)$. Using masks $\theta_0 = (00011100)_2$, $\theta_1 = (00001000)_2$, and $\theta_2 = (01100000)_2$, three cyclic $2^k$-shifts now take $x = (x_7 x_6 x_5 x_4 x_3 x_2 x_1 x_0)_2 \mapsto (x_7 x_6 x_5 x_5 x_4 x_3 x_1 x_0)_2 \mapsto (x_7 x_6 x_5 x_5 x_5 x_3 x_1 x_0)_2 \mapsto (x_7 x_3 x_1 x_5 x_5 x_3 x_1 x_0)_2 = x'$. Then, some $\delta$-swaps: $x' \mapsto (x_3 x_7 x_5 x_1 x_3 x_5 x_1 x_0)_2 \mapsto (x_3 x_1 x_5 x_7 x_3 x_5 x_1 x_0)_2 \mapsto (x_3 x_1 x_1 x_0 x_3 x_5 x_5 x_7)_2 \mapsto (x_3 x_1 x_1 x_0 x_3 x_7 x_5 x_5)_2 = x^\varphi$; we're done! Of course any 8-bit mapping can be achieved more quickly by brute force, one bit at a time; the method of Chung and Wong becomes much more impressive in a 256-bit register. Even with `MMIX`'s 64-bit registers it's pretty good, needing at most 96 cycles in the worst case.

To find $\theta_0$, we use the fact that $\sum c_l = 2^d$, and we look at $\Sigma_{\text{even}} = \sum c_{2l}$ and $\Sigma_{\text{odd}} = \sum c_{2l+1}$. If $\Sigma_{\text{even}} = \Sigma_{\text{odd}} = 2^{d-1}$, we can set $\theta_0 = 0$ and omit the cyclic 1-shift. But if, say, $\Sigma_{\text{even}} < \Sigma_{\text{odd}}$, we find an even $l$ with $c_l = 0$. Cyclically shifting into bits $l, l + 1, \dots, l + t$ (modulo $2^d$) for some $t$ will produce new counts $(c'_0, \dots, c'_{2^d-1})$ for which $\Sigma'_{\text{even}} = \Sigma'_{\text{odd}} = 2^{d-1}$; so $\theta_0 = 2^l + \dots + 2^{(l+t) \bmod 2^d}$. Then we can deal with the bits in even and odd positions separately, using the same method, until getting down to 1-bit subwords. Exercise 74 has the details.

<!-- [Vol. 4A | Book Page 150 | PDF Page 167] -->
<a id="page-150"></a>

**Working with fragmented fields.** Instead of extracting bits from various parts of a word and gathering them together, we can often manipulate those bits directly in their original positions.

For example, suppose we want to run through all subsets of a given set $U$, where (as usual) the set is specified by a mask $\chi$ such that $[k \in U] = (\chi \gg k) \mathbin{\&} 1$. If $x \subseteq \chi$ and $x \ne \chi$, there's an easy way to calculate the next largest subset of $U$ in lexicographic order, namely the smallest integer $x' > x$ such that $x' \subseteq \chi$:

$$x' = (x - \chi) \mathbin{\&} \chi. \tag{84}$$

In the special case when $x = 0$ and $\chi \ne 0$, we've already seen in (37) that this formula produces the rightmost bit of $\chi$, which corresponds to the lexicographically smallest nonempty subset of $U$.

Why does formula (84) work? Imagine adding 1 to the number $x \mathbin{|} \bar{\chi}$, which has 1s wherever $\chi$ is 0. A carry will propagate through those 1s until it reaches the rightmost bit position where $x$ has a 0 and $\chi$ has a 1; furthermore all bits to the right of that position will become zero. Therefore $x' = ((x \mathbin{|} \bar{\chi}) + 1) \mathbin{\&} \chi$. But we have $(x \mathbin{|} \bar{\chi}) + 1 = (x + \bar{\chi}) + 1 = x + (\bar{\chi} + 1) = x - \chi$ when $x \subseteq \chi$. QED.

Notice further that $x' = 0$ if and only if $x = \chi$. So we'll know when we've found the largest subset. Exercise 79 shows how to go back to $x$, given $x'$.

We might also want to run through all elements of a *subcube* — for example, to find all bit patterns that match a specification like $\texttt{*10*1*01}$, consisting of 0s, 1s, and $\texttt{*}$s (don't-cares). Such a specification can be represented by asterisk codes $a = (a_{n-1}\dots a_0)_2$ and bit codes $b = (b_{n-1}\dots b_0)_2$, as in exercise 7.1.1–30; our example corresponds to $a = (10010100)_2$, $b = (01001001)_2$. The problem of enumerating all subsets of a set is the special case where $a = \chi$ and $b = 0$. In the more general subcube problem, the successor of a given bit pattern $x$ is

$$x' = \bigl((x - (a + b)) \mathbin{\&} a\bigr) + b. \tag{85}$$

Suppose the bits of $z = (z_{n-1}\dots z_0)_2$ have been stitched together from two subwords $x = (x_{r-1}\dots x_0)_2$ and $y = (y_{s-1}\dots y_0)_2$, where $r + s = n$, using an arbitrary mask $\chi$ for which $\nu\chi = s$ to govern the stitching. For example, $z = (y_2 x_4 x_3 y_1 x_2 y_0 x_1 x_0)_2$ when $n = 8$ and $\chi = (10010100)_2$. We can think of $z$ as a "scattered accumulator," in which alien bits $x_i$ lurk among friendly bits $y_j$. From this viewpoint the problem of finding successive elements of a subcube is essentially the problem of computing $y + 1$ inside a scattered accumulator $z$, without changing the value of $x$. The sheep-and-goats operation (81) would untangle $x$ and $y$; but it's expensive, and (85) shows that we can solve the problem without it. We can, in fact, compute $y + y'$ when $y' = (y'_{s-1}\dots y'_0)_2$ is *any* value inside a scattered accumulator $z'$, if $y$ and $y'$ both appear in the positions specified by $\chi$: Consider $t = z \mathbin{\&} \chi$ and $t' = z' \mathbin{\&} \chi$. If we form the sum $(t \mathbin{|} \bar{\chi}) + t'$, all carries that occur in a normal addition $y + y'$ will propagate through the blocks of 1s in $\bar{\chi}$, just as if the scattered bits were adjacent. Thus

$$\bigl((z \mathbin{\&} \chi) + (z' \mathbin{|} \bar{\chi})\bigr) \mathbin{\&} \chi \tag{86}$$

is the sum of $y$ and $y'$, modulo $2^s$, scattered according to the mask $\chi$.

<!-- [Vol. 4A | Book Page 151 | PDF Page 168] -->
<a id="page-151"></a>

**Tweaking several bytes at once.** Instead of concentrating on the data in one field within a word, we often want to deal simultaneously with two or more subwords, performing calculations on each of them in parallel. For example, many applications need to process long sequences of bytes, and we can gain speed by acting on eight bytes at a time; we might as well use all 64 bits that our machine provides. General multibyte techniques were introduced by Leslie Lamport in *CACM* **18** (1975), 471–475, and subsequently extended by many programmers.

Suppose first that we simply wish to take two sequences of bytes and find their sum, regarding them as coordinates of vectors, doing arithmetic modulo 256 in each byte. Algebraically speaking, we're given 8-byte vectors $x = (x_7\dots x_1 x_0)_{256}$ and $y = (y_7\dots y_1 y_0)_{256}$; we want to compute $z = (z_7\dots z_1 z_0)_{256}$, where $z_j = (x_j + y_j) \bmod 256$ for $0 \le j < 8$. Ordinary addition of $x$ to $y$ doesn't quite work, because we need to prevent carries from propagating between bytes. So we extract the high-order bits and deal with them separately:

$$\begin{aligned}
z &\leftarrow (x \oplus y) \mathbin{\&} h, \qquad \text{where } h = {^\#\texttt{8080808080808080}}; \\
z &\leftarrow \bigl((x \mathbin{\&} \bar{h}) + (y \mathbin{\&} \bar{h})\bigr) \oplus z.
\end{aligned} \tag{87}$$

The total time for `MMIX` to do this is $6\upsilon$, plus $3\mu + 3\upsilon$ if we also count the time to load $x$, load $y$, and store $z$. By contrast, eight one-byte additions (`LDBU`, `LDBU`, `ADDU`, and `STBU`, repeated eight times) would cost $8 \times (3\mu + 4\upsilon) = 24\mu + 32\upsilon$. Parallel *subtraction* of bytes is just as easy (see exercise 88).

We can also compute bytewise *averages*, with $z_j = \lfloor (x_j + y_j)/2 \rfloor$ for each $j$:

$$\begin{aligned}
z &\leftarrow \bigl((x \oplus y) \mathbin{\&} \bar{l}\bigr) \gg 1, \qquad \text{where } l = {^\#\texttt{0101010101010101}}; \\
z &\leftarrow (x \mathbin{\&} y) + z.
\end{aligned} \tag{88}$$

This elegant trick, suggested by H. G. Dietz, is based on the well-known formula

$$x + y = (x \oplus y) + \bigl((x \mathbin{\&} y) \ll 1\bigr) \tag{89}$$

for radix-2 addition. (We can implement (88) with four `MMIX` instructions, not five, because a single `MOR` operation will change $x \oplus y$ to $((x \oplus y) \mathbin{\&} \bar{l}) \gg 1$.)

Exercises 88–93 and 100–104 develop these ideas further, showing how to do mixed-radix arithmetic, as well as such things as the addition and subtraction of vectors whose components are treated modulo $m$ when $m$ needn't be a power of 2.

In essence, we can regard the bits, bytes, or other subfields of a register as if they were elements of an array of independent microprocessors, acting independently on their own subproblems yet tightly synchronized, and communicating with each other via shift instructions and carry bits. Computer designers have been interested for many years in the development of parallel processors with a so-called SIMD architecture, namely a "Single Instruction stream with Multiple Data streams"; see, for example, S. H. Unger, *Proc. IRE* **46** (1958), 1744–1750. The increased availability of 64-bit registers has meant that programmers of ordinary sequential computers are now able to get a taste of SIMD processing. Indeed, computations such as (87), (88), and (89) are called SWAR methods — "SIMD Within A Register," a name coined by R. J. Fisher and H. G. Dietz [see *Lecture Notes in Computer Science* **1656** (1999), 290–305]. See also R. B. Lee, *IEEE Micro* **16**, 4 (August 1996), 51–59.

<!-- [Vol. 4A | Book Page 152 | PDF Page 169] -->
<a id="page-152"></a>

Of course bytes often contain alphabetic data as well as numbers, and one of the most common programming tasks is to search through a long string of characters in order to find the first appearance of some particular byte value. For example, strings are often represented as a sequence of nonzero bytes terminated by 0. In order to locate the end of a string quickly, we need a fast way to determine whether all eight bytes of a given word $x$ are nonzero (because they usually are). Several fairly good solutions to this problem were found by Lamport and others; but Alan Mycroft discovered in 1987 that *three* instructions actually suffice:

$$t \leftarrow h \mathbin{\&} (x - l) \mathbin{\&} \bar{x}, \tag{90}$$

where $h$ and $l$ appear in (87) and (88). If each byte $x_j$ is nonzero, $t$ will be zero; for $(x_j - 1) \mathbin{\&} \bar{x}_j$ will be $2^{\rho x_j} - 1$, which is always less than ${^\#\texttt{80}} = 2^7$. But if $x_j = 0$, while its right neighbors $x_{j-1}, \dots, x_0$ (if any) are all nonzero, the subtraction $x - l$ will produce ${^\#\texttt{ff}}$ in byte $j$, and $t$ will be nonzero. In fact, $\rho t$ will be $8j + 7$.

*Caution:* Although the computation in (90) pinpoints the *rightmost* zero byte of $x$, we cannot deduce the position of the *leftmost* zero byte from the value of $t$ alone. (See exercise 94.) In this respect the little-endian convention proves to be preferable to the corresponding big-endian behavior. An application that needs to locate the leftmost zero byte can use (90) to skip quickly over nonzeros, but then it must fall back on a slower method when the search has been narrowed down to eight finalists. The following 4-operation formula produces a completely precise test value $t = (t_7\dots t_1 t_0)_{256}$, in which $t_j = 128[x_j = 0]$ for each $j$:

$$t \leftarrow h \mathbin{\&} {\sim}\bigl(x \mathbin{|} ((x \mathbin{|} h) - l)\bigr). \tag{91}$$

The leftmost zero byte of $x$ is now $x_j$, where $\lambda t = 8j + 7$.

Incidentally, the single `MMIX` instruction '`BDIF t,l,x`' solves the zero-byte problem immediately by setting each byte $t_j$ of $t$ to $[x_j = 0]$, because $1 \mathbin{\dot{-}} x = [x = 0]$. But we are primarily interested here in fairly universal techniques that don't rely on exotic hardware; `MMIX`'s special features will be discussed later.

Now that we know a fast way to find the first 0, we can use the same ideas to search for *any* desired byte value. For example, to test if any byte of $x$ is the newline character (${^\#\texttt{a}}$), we simply look for a zero byte in $x \oplus {^\#\texttt{0a0a0a0a0a0a0a0a}}$.

And these techniques also open up many other doors. Suppose, for instance, that we want to compute $z = (z_7\dots z_1 z_0)_{256}$ from $x$ and $y$, where $z_j = x_j$ when $x_j = y_j$ but $z_j = \texttt{'*'}$ when $x_j \ne y_j$. (Thus if $x = \texttt{"beaching"}$ and $y = \texttt{"belching"}$, we're supposed to set $z \leftarrow \texttt{"be*ching"}$.) It's easy:

$$\begin{aligned}
t &\leftarrow h \mathbin{\&} \bigl((x \oplus y) \mathbin{|} (((x \oplus y) \mathbin{|} h) - l)\bigr); \\
m &\leftarrow (t \ll 1) - (t \gg 7); \\
z &\leftarrow x \oplus \bigl((x \oplus \texttt{"********"}) \mathbin{\&} m\bigr).
\end{aligned} \tag{92}$$

The first step uses a variant of (91) to flag the high-order bits in each byte where $x_j \ne y_j$. The next step creates a mask to highlight those bytes: ${^\#\texttt{00}}$ if $x_j = y_j$, otherwise ${^\#\texttt{ff}}$. And the last step, which could also be written $z \leftarrow (x \mathbin{\&} \overline{m}) \mathbin{|} (\texttt{"********"} \mathbin{\&} m)$, sets $z_j \leftarrow x_j$ or $z_j \leftarrow \texttt{'*'}$, depending on the mask.

<!-- [Vol. 4A | Book Page 153 | PDF Page 170] -->
<a id="page-153"></a>

Operations (90) and (91) were originally designed as tests for bytes that are zero; but a closer look reveals that we can more wisely regard them as tests for bytes that are less than 1. Indeed, if we replace $l$ by $c \cdot l = (cccccccc)_{256}$ in either formula, where $c$ is any positive constant $\le 128$, we can use (90) or (91) to see if $x$ contains any bytes that are less than $c$. Furthermore the comparison values $c$ need not be the same in every byte position; and with a bit more work we can also do bytewise comparison in the cases where $c > 128$. Here's an 8-step formula that sets $t_j \leftarrow 128[x_j < y_j]$ for each byte position $j$ in the test word $t$:

$$t \leftarrow h \mathbin{\&} {\sim}\langle x \bar{y} z \rangle, \qquad \text{where } z = (x \mathbin{|} h) - (y \mathbin{\&} \bar{h}). \tag{93}$$

(See exercise 96.) The median operation in this general formula can often be simplified; for example, (93) reduces to (91) when $y = l$, because $\langle x (-1) z \rangle = x \mathbin{|} z$.

Once we've found a nonzero $t$ in (90) or (91) or (93), we might want to compute $\rho t$ or $\lambda t$ in order to discover the index $j$ of the rightmost or leftmost byte that has been flagged. The problem of calculating $\rho$ or $\lambda$ is now simpler than before, since $t$ can take on only 256 different values. Indeed, the operation

$$j \leftarrow \mathit{table}\bigl[((a \cdot t) \bmod 2^{64}) \gg 56\bigr], \quad \text{where } a = \frac{2^{56} - 1}{2^7 - 1}, \tag{94}$$

now suffices to compute $j$, given an appropriate 256-byte table. And the multiplication here can often be performed faster by doing three shift-and-add operations, "$t \leftarrow t + (t \ll 7)$, $t \leftarrow t + (t \ll 14)$, $t \leftarrow t + (t \ll 28)$," instead.

**Broadword computing.** We've now seen more than a dozen ways in which a computer's bitwise operations can produce astonishing results at high speed, and the exercises below contain many more such surprises.

Elwyn Berlekamp has remarked that computer chips containing $N$ flip-flops continue to be built with ever larger values of $N$, yet in practice only $O(\log N)$ of those components are flipping or flopping at any given moment. The surprising effectiveness of bitwise operations suggests that computers of the future might make use of this untapped potential by having enhanced memory units that are able to do efficient $n$-bit computations for fairly large values of $n$. To prepare for that day, we ought to have a good name for the concept of manipulating "wide words." Lyle Ramshaw has suggested the pleasant term *broadword*, so that we can speak of $n$-bit quantities as broadwords of width $n$.

Many of the methods we've discussed are *2-adic*, in the sense that they work correctly with binary numbers that have arbitrary (even infinite) precision. For example, the operation $x \mathbin{\&} {-x}$ always extracts $2^{\rho x}$, the least significant 1 bit of any nonzero 2-adic integer $x$. But other methods have an inherently broadword nature, such as the methods that use $O(d)$ steps to perform sideways addition or bit permutation of $2^d$-bit words. Broadword computing is the art of dealing with $n$-bit words, when $n$ is a parameter that is not extremely small.

Some broadword algorithms are of theoretical interest only, because they are efficient only in an asymptotic sense when $n$ exceeds the size of the universe. But others are eminently practical even when $n = 64$. And in general, a broadword mindset often suggests good techniques.

<!-- [Vol. 4A | Book Page 154 | PDF Page 171] -->
<a id="page-154"></a>

One fascinating-but-impractical fact about broadword operations is the discovery by M. L. Fredman and D. E. Willard that $O(1)$ broadword steps suffice to evaluate the function $\lambda x = \lfloor \lg x \rfloor$ for any nonzero $n$-bit number $x$, no matter how big $n$ is. Here is their remarkable scheme, when $n = g^2$ and $g$ is a power of 2:

$$\begin{aligned}
t_1 &\leftarrow h \mathbin{\&} \bigl(x \mathbin{|} ((x \mathbin{|} h) - l)\bigr), \quad \text{where } h = 2^{g-1}l \text{ and } l = (2^n - 1)/(2^g - 1); \\
y &\leftarrow \bigl(((a \cdot t_1) \bmod 2^n) \gg (n - g)\bigr) \cdot l, \quad \text{where } a = (2^{n-g} - 1)/(2^{g-1} - 1); \\
t_2 &\leftarrow h \mathbin{\&} \bigl(y \mathbin{|} ((y \mathbin{|} h) - b)\bigr), \quad \text{where } b = (2^{n+g} - 1)/(2^{g+1} - 1); \\
m &\leftarrow (t_2 \ll 1) - (t_2 \gg (g - 1)), \;\; m \leftarrow m \oplus (m \gg g); \\
z &\leftarrow \bigl(((l \cdot (x \mathbin{\&} m)) \bmod 2^n) \gg (n - g)\bigr) \cdot l; \\
t_3 &\leftarrow h \mathbin{\&} \bigl(z \mathbin{|} ((z \mathbin{|} h) - b)\bigr); \\
\lambda &\leftarrow \Bigl(\bigl(l \cdot \bigl((t_2 \gg (2g - \lg g - 1)) + (t_3 \gg (2g - 1))\bigr)\bigr) \bmod 2^n\Bigr) \gg (n - g).
\end{aligned} \tag{95}$$

(See exercise 106.) The method fails to be practical because five of these 29 steps are multiplications, so they aren't really "bitwise" operations. In fact, we'll prove later that multiplication by a constant requires at least $\Omega(\log n)$ bitwise steps.

A multiplication-free way to find $\lambda x$, with only $O(\log \log n)$ bitwise broadword operations, was discovered in 1997 by Gerth Brodal, whose method is even more remarkable than (95). It is based on a formula analogous to (49),

$$\lambda x = \bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_0)\bigr] + 2\bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_1)\bigr] + 4\bigl[\lambda x = \lambda(x \mathbin{\&} \bar{\mu}_2)\bigr] + \cdots, \tag{96}$$

and the fact that the relation $\lambda x = \lambda y$ is easily tested (see (58)):

**Algorithm B** (*Binary logarithm*). This algorithm uses $n$-bit operations to compute $\lambda x = \lfloor \lg x \rfloor$, assuming that $0 < x < 2^n$ and $n = d \cdot 2^d$.
- **B1.** [Scale down.] Set $\lambda \leftarrow 0$. Then set $\lambda \leftarrow \lambda + 2^k$ and $x \leftarrow x \gg 2^k$ if $x \ge 2^{2^k}$, for $k = \lceil \lg n \rceil - 1, \lceil \lg n \rceil - 2, \dots, d$.
- **B2.** [Replicate.] (At this point $0 < x < 2^{2^d}$; the remaining task is to increase $\lambda$ by $\lfloor \lg x \rfloor$. We will replace $x$ by $d$ copies of itself, in $2^d$-bit fields.) Set $x \leftarrow x \mathbin{|} (x \ll 2^{d+k})$ for $0 \le k < \lceil \lg d \rceil$.
- **B3.** [Change leading bits.] Set $y \leftarrow x \mathbin{\&} {\sim}(\mu_{d,d-1}\dots \mu_{d,1}\mu_{d,0})_{2^{2^d}}$. (See (48).)
- **B4.** [Compare all fields.] Set $t \leftarrow h \mathbin{\&} \bigl(y \mathbin{|} ((y \mathbin{|} h) - (x \oplus y))\bigr)$, where $h = (2^{2^d-1}\dots 2^{2^d-1} 2^{2^d-1})_{2^{2^d}}$.
- **B5.** [Compress bits.] Set $t \leftarrow \bigl(t + (t \ll (2^{d+k} - 2^k))\bigr) \bmod 2^n$ for $0 \le k < \lceil \lg d \rceil$.
- **B6.** [Finish.] Finally, set $\lambda \leftarrow \lambda + (t \gg (n - d))$. $\blacksquare$

This algorithm is almost competitive with (56) when $n = 64$ (see exercise 107).

Another surprisingly efficient broadword algorithm was discovered in 2006 by M. S. Paterson and the author, who considered the problem of identifying all occurrences of the pattern $01^r$ in a given $n$-bit binary string. This problem, which is related to finding $r$ contiguous free blocks when allocating storage, is equivalent to computing

$$q = \bar{x} \mathbin{\&} (x \ll 1) \mathbin{\&} (x \ll 2) \mathbin{\&} (x \ll 3) \mathbin{\&} \cdots \mathbin{\&} (x \ll r) \tag{97}$$

<!-- [Vol. 4A | Book Page 155 | PDF Page 172] -->
<a id="page-155"></a>

when $x = (x_{n-1}\dots x_1 x_0)_2$ is given. For example, when $n = 16$, $r = 3$, and $x = (1110111101100111)_2$, we have $q = (0001000000001000)_2$. One might expect intuitively that $\Omega(\log r)$ bitwise operations would be needed. But in fact the following 20-step computation does the job for all $n > r > 0$: Let $s = \lceil r/2 \rceil$, $l = \sum_{k \ge 0} 2^{ks} \bmod 2^n$, $h = (2^{s-1}l) \bmod 2^n$, and $a = (\sum_{k \ge 0} (-1)^{k+1} 2^{2ks}) \bmod 2^n$.

$$\begin{aligned}
y &\leftarrow h \mathbin{\&} x \mathbin{\&} ((x \mathbin{\&} \bar{h}) + l); \\
t &\leftarrow (x + y) \mathbin{\&} \bar{x} \mathbin{\&} {-2^r}; \\
u &\leftarrow t \mathbin{\&} a, \;\; v \leftarrow t \mathbin{\&} \bar{a}; \\
m &\leftarrow (u - (u \gg r)) \mathbin{|} (v - (v \gg r)); \\
q &\leftarrow t \mathbin{\&} \bigl((x \mathbin{\&} m) + ((t \gg r) \mathbin{\&} {\sim}(m \ll 1))\bigr).
\end{aligned} \tag{98}$$

Exercise 111 explains why these machinations are valid. The method has little or no practical value; there's an easy way to evaluate (97) in $2\lfloor \lg r \rfloor + 2$ steps, so (98) is not advantageous until $r > 512$. But (98) is another indication of the unexpected power of broadword methods.

**\*Lower bounds.** Indeed, the existence of so many tricks and techniques makes it natural to wonder whether we've only been scratching the surface. Are there many more incredibly fast methods, still waiting to be discovered? A few theoretical results are known by which we can derive certain limitations on what is possible, although such studies are still in their infancy.

Let's say that a *2-adic chain* is a sequence $(x_0, x_1, \dots, x_r)$ of 2-adic integers in which each element $x_i$ for $i > 0$ is obtained from its predecessors via bitwise manipulation. More precisely, we want the steps of the chain to be defined by binary operations

$$x_i = x_{j(i)} \mathbin{\circ_i} x_{k(i)} \quad \text{or} \quad c_i \mathbin{\circ_i} x_{k(i)} \quad \text{or} \quad x_{j(i)} \mathbin{\circ_i} c_i, \tag{99}$$

where each $\circ_i$ is one of the operators $\{+, -, \&, |, \oplus, \equiv, \subset, \supset, \overline{\subset}, \overline{\supset}, \overline{\land}, \overline{\lor}, \ll, \gg\}$ and each $c_i$ is a constant. Furthermore, when the operator $\circ_i$ is a left shift or right shift, the amount of shift must be a positive integer constant; operations such as $x_{j(i)} \ll x_{k(i)}$ or $c_i \gg x_{k(i)}$ are *not* permitted. (Without the latter restriction we couldn't derive meaningful lower bounds, because *every* 0–1 valued function of a nonnegative integer $x$ would be computable in two steps as "$(c \gg x) \mathbin{\&} 1$" for some constant $c$.)

Similarly, a *broadword chain* of width $n$, also called an $n$-bit broadword chain, is a sequence $(x_0, x_1, \dots, x_r)$ of $n$-bit numbers subject to essentially the same restrictions, where $n$ is a parameter and all operations are performed modulo $2^n$. Broadword chains behave like 2-adic chains in many ways, but subtle differences can arise because of the information loss that occurs at the left of $n$-bit computations (see exercise 113).

Both types of chains compute a function $f(x) = x_r$ when we start them out with a given value $x = x_0$. Exercise 114 shows that an $mn$-bit broadword chain is able to do $m$ essentially simultaneous evaluations of any function that is computable with an $n$-bit chain. Our goal is to study the *shortest* chains that are able to evaluate a given function $f$.

<!-- [Vol. 4A | Book Page 156 | PDF Page 173] -->
<a id="page-156"></a>

Any 2-adic or broadword chain $(x_0, x_1, \dots, x_r)$ has a sequence of "shift sets" $(S_0, S_1, \dots, S_r)$ and "bounds" $(B_0, B_1, \dots, B_r)$, defined as follows: Start with $S_0 = \{0\}$ and $B_0 = 1$; then for $i \ge 1$, let

$$S_i = \begin{cases}
S_{j(i)} \cup S_{k(i)}, \\
S_{k(i)}, \\
S_{j(i)}, \\
S_{j(i)} + c_i, \\
S_{j(i)} - c_i,
\end{cases} \quad \text{and} \quad B_i = \begin{cases}
M_i B_{j(i)} B_{k(i)}, & \text{if } x_i = x_{j(i)} \mathbin{\circ_i} x_{k(i)}, \\
M_i B_{k(i)}, & \text{if } x_i = c_i \mathbin{\circ_i} x_{k(i)}, \\
M_i B_{j(i)}, & \text{if } x_i = x_{j(i)} \mathbin{\circ_i} c_i, \\
B_{j(i)}, & \text{if } x_i = x_{j(i)} \gg c_i, \\
B_{j(i)}, & \text{if } x_i = x_{j(i)} \ll c_i,
\end{cases} \tag{100}$$

where $M_i = 2$ if $\circ_i \in \{+, -\}$ and $M_i = 1$ otherwise, and these formulas assume that $\circ_i \notin \{\ll, \gg\}$. For example, consider the following 7-step chain:

$$\begin{array}{lcc}
\multicolumn{1}{c}{x_i} & S_i & B_i \\[2pt]
x_0 = x & \{0\} & 1 \\
x_1 = x_0 \mathbin{\&} -2 & \{0\} & 1 \\
x_2 = x_1 + 2 & \{0\} & 2 \\
x_3 = x_2 \gg 1 & \{1\} & 2 \\
x_4 = x_2 + x_3 & \{0, 1\} & 8 \\
x_5 = x_4 \gg 4 & \{4, 5\} & 8 \\
x_6 = x_4 + x_5 & \{0, 1, 4, 5\} & 128 \\
x_7 = x_6 \gg 4 & \{4, 5, 8, 9\} & 128
\end{array} \tag{101}$$

(We encountered this chain in exercise 4.4–9, which proved that these operations will yield $x_7 = \lfloor x/10 \rfloor$ for $0 \le x < 160$ when performed with 8-bit arithmetic.)

To begin a theory of lower bounds, let's notice first that the high-order bits of $x = x_0$ cannot influence any low-order bits unless we shift them to the right.

**Lemma A.** *Given a 2-adic or broadword chain, let the binary representation of $x_i$ be $(\dots x_{i2} x_{i1} x_{i0})_2$. Then bit $x_{ip}$ can depend on bit $x_{0q}$ only if $q \le p + \max S_i$.*

*Proof.* By induction on $i$ we can in fact show that, if $B_i = 1$, bit $x_{ip}$ can depend on bit $x_{0q}$ only if $q - p \in S_i$. Addition and subtraction, which force $B_i > 1$, allow any particular bit of their operands to affect all bits that lie to the left in the sum or difference, but not those that lie to the right. $\blacksquare$

**Corollary I.** *The function $x \mathbin{\dot{-}} 1$ cannot be computed by a 2-adic chain, nor can any function for which at least one bit of $f(x)$ depends on an unbounded number of bits of $x$.* $\blacksquare$

**Corollary W.** *An $n$-bit function $f(x)$ can be computed by an $n$-bit broadword chain without shifts if and only if $x \equiv y$ (modulo $2^p$) implies $f(x) \equiv f(y)$ (modulo $2^p$) for $0 \le p < n$.*

*Proof.* If there are no shifts we have $S_i = \{0\}$ for all $i$. Thus bit $x_{rp}$ cannot depend on bit $x_{0q}$ unless $q \le p$. In other words we must have $x_r \equiv y_r$ (modulo $2^p$) whenever $x_0 \equiv y_0$ (modulo $2^p$).

Conversely, all such functions are achievable by a sufficiently long chain. Exercise 119 gives shift-free $n$-bit chains for the functions

$$f_{py}(x) = 2^p [x \bmod 2^{p+1} = y], \qquad \text{when } 0 \le p < n \text{ and } 0 \le y < 2^{p+1}, \tag{102}$$

<!-- [Vol. 4A | Book Page 157 | PDF Page 174] -->
<a id="page-157"></a>

from which all the relevant functions arise by addition. [H. S. Warren, Jr., generalized this result to functions of $m$ variables in *CACM* **20** (1977), 439–441.] $\blacksquare$

Shift sets $S_i$ and bounds $B_i$ are important chiefly because of a fundamental lemma that is our principal tool for proving lower bounds:

**Lemma B.** *Let $X_{pqr} = \{x_r \mathbin{\&} \lfloor 2^p - 2^q \rfloor \mid x_0 \in V_{pqr}\}$ in an $n$-bit broadword chain, where*

$$V_{pqr} = \bigl\{x \;\big|\; x \mathbin{\&} \lfloor 2^{p+s} - 2^{q+s} \rfloor = 0 \text{ for all } s \in S_r\bigr\} \tag{103}$$

*and $p > q$. Then $|X_{pqr}| \le B_r$.* (Here $p$ and $q$ are integers, possibly negative.)

This lemma states that at most $B_r$ different bit patterns $x_{r(p-1)}\dots x_{rq}$ can occur within $f(x)$, when certain intervals of bits in $x$ are constrained to be zero.

*Proof.* The result certainly holds when $r = 0$. Otherwise if, for example, $x_r = x_j + x_k$, we know by induction that $|X_{pqj}| \le B_j$ and $|X_{pqk}| \le B_k$. Furthermore $V_{pqr} = V_{pqj} \cap V_{pqk}$, since $S_r = S_j \cup S_k$. Thus at most $B_j B_k$ possibilities for $(x_j + x_k) \mathbin{\&} \lfloor 2^p - 2^q \rfloor$ arise when there's no carry into position $q$, and at most $B_j B_k$ when there is a carry, making a grand total of at most $B_r = 2 B_j B_k$ possibilities altogether. Exercise 122 considers the other cases. $\blacksquare$

We now can prove that the ruler function needs $\Omega(\log \log n)$ steps.

**Theorem R.** *If $n = d \cdot 2^d$, every $n$-bit broadword chain that computes $\rho x$ for $0 < x < 2^n$ has more than $\lg d$ steps that are not shifts.*

*Proof.* If there are $l$ nonshift steps, we have $|S_r| \le 2^l$ and $B_r \le 2^{2^l - 1}$. Apply Lemma B with $p = d$ and $q = 0$, and suppose $|X_{d0r}| = 2^d - t$. Then there are $t$ values of $k < 2^d$ such that

$$\bigl\{2^k, 2^{k+2^d}, 2^{k+2\cdot 2^d}, \dots, 2^{k+(d-1)2^d}\bigr\} \nsubseteq V_{d0r}.$$

But $V_{d0r}$ excludes at most $2^l d$ of the $n$ possible powers of 2; so $t \le 2^l$.

If $l \le \lg d$, Lemma B tells us that $2^d - t \le B_r \le 2^{d-1}$; hence $2^{d-1} \le t \le 2^l \le d$. But this is impossible unless $d \le 2$, when the theorem clearly holds. $\blacksquare$

The same proof works also for the binary logarithm function:

**Corollary L.** *If $n = d \cdot 2^d > 2$, every $n$-bit broadword chain that computes $\lambda x$ for $0 < x < 2^n$ has more than $\lg d$ steps that are not shifts.* $\blacksquare$

By using Lemma B with $q > 0$ we can derive the stronger lower bound $\Omega(\log n)$ for bit reversal, and hence for bit permutation in general.

**Theorem P.** *If $2 \le g \le n$, every $n$-bit broadword chain that computes the $g$-bit reversal $x^R$ for $0 \le x < 2^g$ has at least $\lfloor \frac{1}{3} \lg g \rfloor$ steps that are not shifts.*

*Proof.* Assume as above that there are $l$ nonshifts. Let $h = \lfloor \sqrt[3]{g}\,\rfloor$ and suppose that $l < \lfloor \lg(h + 1) \rfloor$. Then $S_r$ is a set of at most $2^l \le \frac{1}{2}(h + 1)$ shift amounts $s$. We shall apply Lemma B with $p = q + h$, where $p \le g$ and $q \ge 0$, thus in $g - h + 1$ cases altogether. The key observation is that $x^R \mathbin{\&} \lfloor 2^p - 2^q \rfloor$ is independent of $x \mathbin{\&} \lfloor 2^{p+s} - 2^{q+s} \rfloor$ whenever there are no indices $j$ and $k$ such that $0 \le j, k < h$ and $g - 1 - q - j = q + s + k$. The number of "bad" choices of $q$ for which such

<!-- [Vol. 4A | Book Page 158 | PDF Page 175] -->
<a id="page-158"></a>

indices exist is at most $\frac{1}{2}(h + 1)h^2 \le g - h$; therefore at least one "good" choice of $q$ yields $|X_{pqr}| = 2^h$. But then Lemma B leads to a contradiction, because we obviously cannot have $2^h \le B_r \le 2^{(h-1)/2}$. $\blacksquare$

**Corollary M.** *Multiplication by certain constants, modulo $2^n$, requires $\Omega(\log n)$ steps in an $n$-bit broadword chain.*

*Proof.* In Hack 167 of the classic memorandum HAKMEM (M.I.T. A.I. Laboratory, 1972), Richard Schroeppel observed that the operations

$$t \leftarrow ((ax) \bmod 2^n) \mathbin{\&} b, \qquad y \leftarrow ((ct) \bmod 2^n) \gg (n - g) \tag{104}$$

compute $y = x^R$ whenever $n = g^2$ and $0 \le x < 2^g$, using the constants $a = (2^{n+g} - 1)/(2^{g+1} - 1)$, $b = 2^{g-1}(2^n - 1)/(2^g - 1)$, and $c = (2^{n-g} - 1)/(2^{g-1} - 1)$. (See exercise 123.) $\blacksquare$

At this point the reader might well be thinking, "Okay, I agree that broadword chains sometimes have to be asymptotically long. But programmers needn't be shackled by such chains; we can use other techniques, like conditional branches or references to precomputed tables, which go beyond those restrictions."

Right. And we're in luck, because broadword theory can also be extended to more general models of computation. Consider, for example, the following idealization of an abstract reduced-instruction-set computer, called a *basic RAM*: The machine has $n$-bit registers $r_1, \dots, r_l$, and $n$-bit memory words $\{M[0], \dots, M[2^m - 1]\}$. It can perform the instructions

$$\begin{gathered}
r_i \leftarrow r_j \pm r_k, \qquad r_i \leftarrow r_j \mathbin{\circ} r_k, \qquad r_i \leftarrow r_j \gg r_k, \qquad r_i \leftarrow c, \\
r_i \leftarrow M[r_j \bmod 2^m], \qquad M[r_j \bmod 2^m] \leftarrow r_i,
\end{gathered} \tag{105}$$

where $\circ$ is any bitwise Boolean operator, and where $r_k$ in the shift instruction is treated as a signed integer in two's complement notation. The machine is also able to branch if $r_i \le r_j$, treating $r_i$ and $r_j$ as unsigned integers. Its *state* is the entire contents of all registers and memory, together with a "program counter" that points to the current instruction. Its program begins in a designated state, which may include precomputed tables in memory, and with an $n$-bit input value $x$ in register $r_1$. This initial state is called $Q(x, 0)$, and $Q(x, t)$ denotes the state after $t$ instructions have been performed. When the machine stops, $r_1$ will contain some $n$-bit value $f(x)$. Given a function $f(x)$, we want to find a lower bound on the least $t$ such that $r_1$ is equal to $f(x)$ in state $Q(x, t)$, for $0 \le x < 2^n$.

**Theorem $\text{R}'$.** *Let $\epsilon = 2^{-e}$. A basic $n$-bit RAM with memory parameter $m \le n^{1-\epsilon}$ requires at least $\lg \lg n - e$ steps to evaluate the ruler function $\rho x$, as $n \to \infty$.*

*Proof.* Let $n = 2^{2^{e+f}}$, so that $m \le 2^{2^{e+f} - 2^f}$. Exercise 124 explains how an omniscient observer can construct a broadword chain from a certain class of inputs $x$, in such a way that each $x$ causes the RAM to take the same branches, use the same shift amounts, and refer to the same memory locations. Our earlier methods can then be used to show that this chain has length $\ge f$. $\blacksquare$

A skeptical reader may still object that Theorem $\text{R}'$ has no practical value, because $\lg \lg n$ never exceeds 6 in the real world. To this argument there is no rebuttal. But the following result is slightly more relevant:

<!-- [Vol. 4A | Book Page 159 | PDF Page 176] -->
<a id="page-159"></a>

**Theorem $\text{P}'$.** *A basic $n$-bit RAM requires at least $\frac{1}{3} \lg g$ steps to compute the $g$-bit reversal $x^R$ for $0 \le x < 2^g$, if $g \le n$ and*

$$\max(m, 1 + \lg n) < \frac{h + 1}{2\lfloor \lg(h + 1) \rfloor - 2}, \qquad h = \lfloor \sqrt[3]{g}\,\rfloor. \tag{106}$$

*Proof.* An argument like the proof of Theorem $\text{R}'$ appears in exercise 125. $\blacksquare$

Lemma B and Theorems R, P, $\text{R}'$, $\text{P}'$ and their corollaries are due to A. Brodnik, P. B. Miltersen, and J. I. Munro, *Lecture Notes in Comp. Sci.* **1272** (1997), 426–439, based on earlier work of Miltersen in *Lecture Notes in Comp. Sci.* **1099** (1996), 442–453.

Many unsolved questions remain (see exercises 126–130). For example, does sideways addition require $\Omega(\log n)$ steps in an $n$-bit broadword chain? Can the parity function $(\nu x) \bmod 2$, or the majority function $[\nu x > n/2]$, be computed substantially faster than $\nu x$ itself, broadwordwise?

**An application to directed graphs.** Now let's use some of what we've learned, by implementing a simple algorithm. Given a digraph on a set of vertices $V$, we write $u \longrightarrow v$ when there's an arc from $u$ to $v$. The *reachability problem* is to find all vertices that lie on oriented paths beginning in a specified set $Q \subseteq V$; in other words, we seek the set

$$R = \bigl\{v \;\big|\; u \longrightarrow^* v \text{ for some } u \in Q\bigr\}, \tag{107}$$

where $u \longrightarrow^* v$ means that there is a sequence of $t$ arcs

$$u = u_0 \longrightarrow u_1 \longrightarrow \cdots \longrightarrow u_t = v, \qquad \text{for some } t \ge 0. \tag{108}$$

This problem arises frequently in practice. For example, we encountered it in Section 2.3.5 when marking all elements of Lists that are not "garbage."

If the number of vertices is small, say $|V| \le 64$, we may want to approach the reachability problem in quite a different way than we did before, by working directly with subsets of vertices. Let

$$S[u] = \{v \mid u \longrightarrow v\} \tag{109}$$

be the set of successors of vertex $u$, for all $u \in V$. Then the following algorithm is almost completely different from Algorithm 2.3.5E, yet it solves the same abstract problem:

**Algorithm R** (*Reachability*). Given a simple directed graph, represented by the successor sets $S[u]$ in (109), this algorithm computes the elements $R$ that are reachable from a given set $Q$.
- **R1.** [Initialize.] Set $R \leftarrow Q$ and $X \leftarrow \emptyset$. (In the following steps, $X$ is the subset of vertices $u \in R$ for which we've looked at $S[u]$.)
- **R2.** [Done?] If $X = R$, the algorithm terminates.
- **R3.** [Examine another vertex.] Let $u$ be an element of $R \setminus X$. Set $X \leftarrow X \cup u$, $R \leftarrow R \cup S[u]$, and return to step R2. $\blacksquare$

The algorithm is correct because (i) every element placed into $R$ is reachable; (ii) every reachable element $u_j$ in (108) is present in $R$, by induction on $j$; and (iii) termination eventually occurs, because step R3 always increases $|X|$.

<!-- [Vol. 4A | Book Page 160 | PDF Page 177] -->
<a id="page-160"></a>

To implement Algorithm R we will assume that $V = \{0, 1, \dots, n - 1\}$, with $n \le 64$. The set $X$ is conveniently represented by the integer $\sigma(X) = \sum \{2^u \mid u \in X\}$, and the same convention works nicely for the other sets $Q$, $R$, and $S[u]$. Notice that the bits of $S[0], S[1], \dots, S[n - 1]$ are essentially the *adjacency matrix* of the given digraph, as explained in Section 7, but in little-endian order: The "diagonal" elements, which tell us whether or not $u \in S[u]$, go from right to left. For example, if $n = 3$ and the arcs are $\{0 \to 0, 0 \to 1, 1 \to 0, 2 \to 0\}$, we have $S[0] = (011)_2$ and $S[1] = S[2] = (001)_2$, while the adjacency matrix is $\bigl(\begin{smallmatrix} 1 & 1 & 0 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{smallmatrix}\bigr)$.

Step R3 allows us to choose any element of $R \setminus X$, so we use the ruler function $u \leftarrow \rho(\sigma(R) - \sigma(X))$ to choose the smallest. The bitwise operations require no further trickery when we adapt the algorithm to `MMIX`:

**Program R** (*Reachability*). The input set $Q$ is given in register `q`, and each successor set $S[u]$ appears in octabyte $\mathrm{M}_8[\texttt{suc} + 8u]$. The output set $R$ will appear in register `r`; other registers `s`, `t`, `tt`, `u`, and `x` hold intermediate results.

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `1H` | `SET` | `r,q` | $1$ | **R1. Initialize.** $\texttt{r} \leftarrow \sigma(Q)$. |
| *02* | | `SET` | `x,0` | $1$ | $\texttt{x} \leftarrow \sigma(\emptyset)$. |
| *03* | | `JMP` | `2F` | $1$ | To R2. |
| *04* | `3H` | `SUBU` | `tt,t,1` | $|R|$ | **R3. Examine another vertex.** $\texttt{tt} \leftarrow \texttt{t} - 1$. |
| *05* | | `SADD` | `u,tt,t` | $|R|$ | $u \leftarrow \rho(\texttt{t})$ [see (46)]. |
| *06* | | `SLU` | `s,u,3` | $|R|$ | $\texttt{s} \leftarrow 8u$. |
| *07* | | `LDOU` | `s,suc,s` | $|R|$ | $\texttt{s} \leftarrow \sigma(S[u])$. |
| *08* | | `ANDN` | `tt,t,tt` | $|R|$ | $\texttt{tt} \leftarrow \texttt{t} \mathbin{\&} {\sim}\texttt{tt} = 2^u$. |
| *09* | | `OR` | `x,x,tt` | $|R|$ | $X \leftarrow X \cup u$; that is, $\texttt{x} \leftarrow \texttt{x} \mathbin{|} 2^u$, since $\texttt{x} = \sigma(X)$. |
| *10* | | `OR` | `r,r,s` | $|R|$ | $R \leftarrow R \cup S[u]$; that is, $\texttt{r} \leftarrow \texttt{r} \mathbin{|} \texttt{s}$, since $\texttt{r} = \sigma(R)$. |
| *11* | `2H` | `SUBU` | `t,r,x` | $|R| + 1$ | **R2. Done?** $\texttt{t} \leftarrow \texttt{r} - \texttt{x} = \sigma(R \setminus X)$, since $X \subseteq R$. |
| *12* | | `PBNZ` | `t,3B` | $|R| + 1$ | To R3 if $R \ne X$. $\blacksquare$ |

The total running time is $(\mu + 9\upsilon)|R| + 7\upsilon$. By contrast, exercise 131 implements Algorithm R with linked lists; the overall execution time then grows to $(3S + 4|R| - 2|Q| + 1)\mu + (5S + 12|R| - 5|Q| + 4)\upsilon$, where $S = \sum_{u \in R} |S[u]|$. (But of course that program is also able to handle graphs with millions of vertices.)

Exercise 132 presents another instructive algorithm where bitwise operations work nicely on not-too-large graphs.

**Application to data representation.** Computers are binary, but (alas?) the world isn't. We often must find a way to encode nonbinary data into 0s and 1s. One of the most common problems of this sort is to choose an efficient representation for items that can be in exactly three different states.

Suppose we know that $x \in \{a, b, c\}$, and we want to represent $x$ by two bits $x_l x_r$. We could, for example, map $a \mapsto 00$, $b \mapsto 01$, and $c \mapsto 10$. But there are many other possibilities — in fact, 4 choices for $a$, then 3 choices for $b$, and 2 for $c$, making 24 altogether. Some of these mappings might be much easier to deal with than others, depending on what we want to do with $x$.

Given two elements $x, y \in \{a, b, c\}$, we typically want to compute $z = x \circ y$, for some binary operation $\circ$. If $x = x_l x_r$ and $y = y_l y_r$ then $z = z_l z_r$, where

$$z_l = f_l(x_l, x_r, y_l, y_r) \qquad \text{and} \qquad z_r = f_r(x_l, x_r, y_l, y_r); \tag{110}$$

<!-- [Vol. 4A | Book Page 161 | PDF Page 178] -->
<a id="page-161"></a>

these Boolean functions $f_l$ and $f_r$ of four variables depend on $\circ$ and the chosen representation. We seek a representation that makes $f_l$ and $f_r$ easy to compute.

Suppose, for example, that $\{a, b, c\} = \{-1, 0, +1\}$ and that $\circ$ is multiplication. If we decide to use the natural mapping $x \mapsto x \bmod 3$, namely

$$0 \mapsto 00, \qquad +1 \mapsto 01, \qquad -1 \mapsto 10, \tag{111}$$

so that $x = x_r - x_l$, then the truth tables for $f_l$ and $f_r$ are respectively

$$f_l \leftrightarrow 000{*}001{*}010{*****}\qquad \text{and} \qquad f_r \leftrightarrow 000{*}010{*}001{*****}. \tag{112}$$

(There are seven "don't-cares," for cases where $x_l x_r = 11$ and/or $y_l y_r = 11$.) The methods of Section 7.1.2 tell us how to compute $z_l$ and $z_r$ optimally, namely

$$z_l = (x_l \oplus y_l) \land (x_r \oplus y_r), \qquad z_r = (x_l \oplus y_r) \land (x_r \oplus y_l); \tag{113}$$

unfortunately the functions $f_l$ and $f_r$ in (112) are independent, in the sense that they cannot both be evaluated in fewer than $C(f_l) + C(f_r) = 6$ steps.

On the other hand the somewhat less natural mapping scheme

$$+1 \mapsto 00, \qquad 0 \mapsto 01, \qquad -1 \mapsto 10 \tag{114}$$

leads to the transformation functions

$$f_l \leftrightarrow 001{*}000{*}100{*****}\qquad \text{and} \qquad f_r \leftrightarrow 010{*}111{*}010{*****}, \tag{115}$$

and three operations now suffice to do the desired evaluation:

$$z_r = x_r \lor y_r, \qquad z_l = (x_l \oplus y_l) \land \bar{z}_r. \tag{116}$$

Is there an easy way to discover such improvements? Fortunately we don't need to try all 24 possibilities, because many of them are basically alike. For example, the mapping $x \mapsto x_r x_l$ is equivalent to $x \mapsto x_l x_r$, because the new representation $x'_l x'_r = x_r x_l$ obtained by swapping coordinates makes

$$f'_l(x'_l, x'_r, y'_l, y'_r) = z'_l = z_r = f_r(x_l, x_r, y_l, y_r);$$

the new transformation functions $f'_l$ and $f'_r$ defined by

$$f'_l(x_l, x_r, y_l, y_r) = f_r(x_r, x_l, y_r, y_l), \qquad f'_r(x_l, x_r, y_l, y_r) = f_l(x_r, x_l, y_r, y_l) \tag{117}$$

have the same complexity as $f_l$ and $f_r$. Similarly we can complement a coordinate, letting $x'_l x'_r = \bar{x}_l x_r$; then the transformation functions turn out to be

$$f'_l(x_l, x_r, y_l, y_r) = \bar{f}_l(\bar{x}_l, x_r, \bar{y}_l, y_r), \qquad f'_r(x_l, x_r, y_l, y_r) = f_r(\bar{x}_l, x_r, \bar{y}_l, y_r), \tag{118}$$

and again the complexity is essentially unchanged.

Repeated use of swapping and/or complementation leads to eight mappings that are equivalent to any given one. So the 24 possibilities reduce to only three, which we shall call classes I, II, and III:

$$\begin{array}{r@{\;\mapsto\;}c@{\;\;}c@{\;\;}c}
\multicolumn{1}{c}{} & \text{Class I} & \text{Class II} & \text{Class III} \\
\multicolumn{1}{c}{} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11} & \overbrace{00\;01\;10\;11\;00\;10\;01\;11}\rlap{;} \\[-3pt]
a & \phantom{00\;01\;10\;11\;00\;10\;01\;11} & \phantom{00\;01\;10\;11\;00\;10\;01\;11} & \phantom{00\;01\;10\;11\;00\;10\;01\;11} \\[-12pt]
b & 01\;00\;11\;10\;10\;00\;11\;01 & 01\;00\;11\;10\;10\;00\;11\;01 & 11\;10\;01\;00\;11\;01\;10\;00\rlap{;} \\
c & 10\;11\;00\;01\;01\;11\;00\;10 & 11\;10\;01\;00\;11\;01\;10\;00 & 01\;00\;11\;10\;10\;00\;11\;01\rlap{.}
\end{array} \tag{119}$$

<!-- [Vol. 4A | Book Page 162 | PDF Page 179] -->
<a id="page-162"></a>

To choose a representation we need consider only one representative of each class. For example, if $a = +1$, $b = 0$, and $c = -1$, representation (111) belongs to class II, and (114) belongs to class I. Class III turns out to have cost 3, like class I. So it appears that representation (114) is as good as any, with $z$ computed by (116), for the 3-element multiplication problem we've been studying.

Appearances can, however, be deceiving, because we need not map $\{a, b, c\}$ into *unique* two-bit codes. Consider the one-to-many mapping

$$+1 \mapsto 00, \qquad 0 \mapsto 01 \text{ or } 11, \qquad -1 \mapsto 10, \tag{120}$$

where both $01$ and $11$ are allowed as representations of zero. The truth tables for $f_l$ and $f_r$ are now quite different from (112) and (115), because all inputs are legal but some outputs can be arbitrary:

$$f_l \leftrightarrow 0{*}1{*****}1{*}0{*****}\qquad \text{and} \qquad f_r \leftrightarrow 0101111101011111. \tag{121}$$

And in fact, this approach needs just two operations, instead of the three in (116):

$$z_l = x_l \oplus y_l, \qquad z_r = x_r \lor y_r. \tag{122}$$

A moment's thought shows that indeed, these operations obviously yield the product $z = x \cdot y$ when the three elements $\{+1, 0, -1\}$ are represented as in (120).

Such nonunique mappings add 36 more possibilities to the 24 that we had before. But again, they reduce under "2-cube equivalence" to a small number of equivalence classes. First there are three classes that we call $\text{IV}_a$, $\text{IV}_b$, and $\text{IV}_c$, depending on which element has an ambiguous representation:

$$\begin{array}{r@{\;\mapsto\;}c@{\;\;}c@{\;\;}c}
\multicolumn{1}{c}{} & \text{Class IV}_a & \text{Class IV}_b & \text{Class IV}_c \\
\multicolumn{1}{c}{} & \overbrace{0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1} & \overbrace{11\;10\;01\;00\;11\;01\;10\;00} & \overbrace{10\;11\;00\;01\;01\;11\;00\;10}\rlap{;} \\[-12pt]
a & \phantom{0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1} & \phantom{11\;10\;01\;00\;11\;01\;10\;00} & \phantom{10\;11\;00\;01\;01\;11\;00\;10} \\
b & 10\;11\;00\;01\;01\;11\;00\;10 & 0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1 & 11\;10\;01\;00\;11\;01\;10\;00\rlap{;} \\
c & 11\;10\;01\;00\;11\;01\;10\;00 & 10\;11\;00\;01\;01\;11\;00\;10 & 0{*}\;0{*}\;1{*}\;1{*}\;{*}0\;{*}0\;{*}1\;{*}1\rlap{.}
\end{array} \tag{123}$$

(Representation (120) belongs to class $\text{IV}_b$. Classes $\text{IV}_a$ and $\text{IV}_c$ don't work well for $z = x \cdot y$.) Then there are three further classes with only four mappings each:

$$\begin{array}{r@{\;\mapsto\;}c@{\quad}c@{\quad}c}
\multicolumn{1}{c}{} & \text{Class V}_a & \text{Class V}_b & \text{Class V}_c \\
\multicolumn{1}{c}{} & \overbrace{\begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix}} & \overbrace{\begin{matrix} 10 & 11 & 00 & 01 \end{matrix}} & \overbrace{\begin{matrix} 01 & 00 & 11 & 10; \end{matrix}} \\[-12pt]
a & \phantom{\begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix}} & \phantom{\begin{matrix} 10 & 11 & 00 & 01 \end{matrix}} & \phantom{\begin{matrix} 01 & 00 & 11 & 10; \end{matrix}} \\
b & \begin{matrix} 01 & 00 & 11 & 10 \end{matrix} & \begin{matrix} tt & t\bar{t} & t\bar{t} & tt \end{matrix} & \begin{matrix} 10 & 11 & 00 & 01; \end{matrix} \\
c & \begin{matrix} 10 & 11 & 00 & 01 \end{matrix} & \begin{matrix} 01 & 00 & 11 & 10 \end{matrix} & \begin{matrix} tt & t\bar{t} & t\bar{t} & tt. \end{matrix}
\end{array} \tag{124}$$

These classes are a bit of a nuisance, because the indeterminacy in their truth tables cannot be expressed simply in terms of don't-cares as we did in (121). For example, if we try

$$+1 \mapsto 00 \text{ or } 11, \qquad 0 \mapsto 01, \qquad -1 \mapsto 10, \tag{125}$$

which is the first mapping in class $\text{V}_a$, there are binary variables $pqrst$ such that

$$f_l \leftrightarrow p01q000010r1s01t \qquad \text{and} \qquad f_r \leftrightarrow p10q111101r0s10t. \tag{126}$$

<!-- [Vol. 4A | Book Page 163 | PDF Page 180] -->
<a id="page-163"></a>

Furthermore, mappings of classes $\text{V}_a$, $\text{V}_b$, and $\text{V}_c$ almost never turn out to be better than the mappings of the other six classes (see exercise 138). Still, representatives of all nine classes must be examined before we can be sure that an optimal mapping has been found.

In practice we often want to perform several different operations on ternary-valued variables, not just a single operation like multiplication. For example, we might want to compute $\max(x, y)$ as well as $x \cdot y$. With representation (120), the best we can do is $z_l = x_l \land y_l$, $z_r = (x_l \land y_r) \lor (x_r \land (y_l \lor y_r))$; but the "natural" mapping (111) now shines, with $z_l = x_l \land y_l$, $z_r = x_r \lor y_r$. Class III turns out to have cost 4; other classes are inferior. To choose between classes II, III, and $\text{IV}_b$ in this case, we need to know the relative frequencies of $x \cdot y$ and $\max(x, y)$. And if we add $\min(x, y)$ to the mix, classes II, III, and $\text{IV}_b$ compute it with the respective costs 2, 5, 5; hence (111) looks better yet.

The ternary $\max$ and $\min$ operations arise also in other contexts, such as the three-valued logic developed by Jan Łukasiewicz in 1917. [See his *Selected Works*, edited by L. Borkowski (1970), 84–88, 153–178.] Consider the logical values "true," "false," and "maybe," denoted respectively by $1$, $0$, and $*$. Łukasiewicz defined the three basic operations of conjunction, disjunction, and implication on these values by specifying the tables

$$x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
0 & 0 & 0 \\
0 & * & * \\
0 & * & 1 \\
\hline
\end{array}} \\
x \land y
\end{array}\,, \qquad\quad
x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
0 & * & 1 \\
* & * & 1 \\
1 & 1 & 1 \\
\hline
\end{array}} \\
x \lor y
\end{array}\,, \qquad\quad
x \left\{ \begin{array}{c} 0 \\ * \\ 1 \end{array} \right. \!\!\!
\begin{array}{c}
y \\
\overbrace{\begin{array}{|ccc|}
\multicolumn{1}{c}{0} & \multicolumn{1}{c}{*} & \multicolumn{1}{c}{1} \\
\hline
1 & 1 & 1 \\
* & 1 & 1 \\
0 & * & 1 \\
\hline
\end{array}} \\
x \Rightarrow y
\end{array}\,. \tag{127}$$

For these operations the methods above show that the binary representation

$$0 \mapsto 00, \qquad * \mapsto 01, \qquad 1 \mapsto 11 \tag{128}$$

works well, because we can compute the logical operations thus:

$$\begin{gathered}
x_l x_r \land y_l y_r = (x_l \land y_l)(x_r \land y_r), \qquad x_l x_r \lor y_l y_r = (x_l \lor y_l)(x_r \lor y_r), \\
x_l x_r \Rightarrow y_l y_r = \bigl((\bar{x}_l \lor y_l) \land (\bar{x}_r \lor y_r)\bigr)(\bar{x}_l \lor y_r).
\end{gathered} \tag{129}$$

Of course $x$ need not be an isolated ternary value in this discussion; we often want to deal with ternary *vectors* $x = x_1 x_2\dots x_n$, where each $x_j$ is either $a$, $b$, or $c$. Such ternary vectors are conveniently represented by two binary vectors

$$x_l = x_{1l} x_{2l}\dots x_{nl} \qquad \text{and} \qquad x_r = x_{1r} x_{2r}\dots x_{nr}, \tag{130}$$

where $x_j \mapsto x_{jl} x_{jr}$ as above. We could also pack the ternary values into two-bit fields of a single vector,

$$x = x_{1l} x_{1r} x_{2l} x_{2r}\dots x_{nl} x_{nr}; \tag{131}$$

that would work fine if, say, we're doing Łukasiewicz logic with the operations $\land$ and $\lor$ but not $\Rightarrow$. Usually, however, the two-vector approach of (130) is better, because it lets us do bitwise calculations without shifting and masking.

<!-- [Vol. 4A | Book Page 164 | PDF Page 181] -->
<a id="page-164"></a>

**Applications to data structures.** Bitwise operations offer many efficient ways to represent elements of data and the relationships between them. For example, chess-playing programs often use a "bit board" to represent the positions of pieces (see exercise 143).

In Chapter 8 we shall discuss an important data structure developed by Peter van Emde Boas for representing a dynamically changing subset of integers between $0$ and $N$. Insertions, deletions, and other operations such as "find the largest element less than $x$" can be done in $O(\log \log N)$ steps with his methods; the general idea is to organize the full structure recursively as $\sqrt{N}$ substructures for subsets of intervals of size $\sqrt{N}$, together with an auxiliary structure that tells which of those intervals are occupied. [See *Information Processing Letters* **6** (1977), 80–82; also P. van Emde Boas, R. Kaas, and E. Zijlstra, *Math. Systems Theory* **10** (1977), 99–127.] Bitwise operations make those computations fast.

Hierarchical data can sometimes be arranged so that the links between elements are implicit rather than explicit. For example, we studied "heaps" in Section 5.2.3, where $n$ elements of a sequential array implicitly have a binary tree structure like

![Equation (132): Binary heap tree structure in decimal and binary notation](../../assets/vol4a/eq_7_1_3_132.png)

$$\tag{132}$$

when, say, $n = 10$. (Node numbers are shown here both in decimal and binary notation.) There is no need to store pointers in memory to relate node $j$ of a heap to its parent (which is node $j \gg 1$ if $j \ne 1$), or to its sibling (which is node $j \oplus 1$ if $j \ne 1$), or to its children (which are nodes $j \ll 1$ and $(j \ll 1) + 1$ if those numbers don't exceed $n$), because a simple calculation leads directly from $j$ to any desired neighbor.

Similarly, a *sideways heap* provides implicit links for another useful family of $n$-node binary tree structures, typified by

![Equation (133): Sideways heap tree structure in decimal and binary notation](../../assets/vol4a/eq_7_1_3_133.png)

$$\tag{133}$$

when $n = 10$. (We sometimes need to go beyond $n$ when moving from a node to its parent, as in the path from 10 to 12 to 8 shown here.) Heaps and sideways heaps can both be regarded as nodes 1 to $n$ of *infinite* binary tree structures: The heap with $n = \infty$ is rooted at node 1 and has no leaves; by contrast, the sideways heap with $n = \infty$ has infinitely many leaves $1, 3, 5, \dots$, but no root(!).

The leaves of a sideways heap are the odd numbers, and their parents are the odd multiples of 2. The grandparents of leaves, similarly, are the odd multiples of 4; and so on. Thus the ruler function $\rho j$ tells how high node $j$ is above leaf level.

The parent of node $j$ in the infinite sideways heap is easily seen to be node

$$(j - k) \mathbin{|} (k \ll 1), \qquad \text{where } k = j \mathbin{\&} {-j}; \tag{134}$$

<!-- [Vol. 4A | Book Page 165 | PDF Page 182] -->
<a id="page-165"></a>

this formula rounds $j$ to the nearest odd multiple of $2^{1+\rho j}$. And the children are

$$j - (k \gg 1) \qquad \text{and} \qquad j + (k \gg 1) \tag{135}$$

when $j$ is even. In general the descendants of node $j$ form a closed interval

$$\bigl[j - 2^{\rho j} + 1 \mathrel{..} j + 2^{\rho j} - 1\bigr], \tag{136}$$

arranged as a complete binary tree of $2^{1+\rho j} - 1$ nodes. (These are the "inclusive" descendants, including $j$ itself.) The ancestor of node $j$ at height $h$ is node

$$\bigl(j \mathbin{|} (1 \ll h)\bigr) \mathbin{\&} {-(1 \ll h)} = \bigl((j \gg h) \mathbin{|} 1\bigr) \ll h \tag{137}$$

when $h \ge \rho j$. Notice that the symmetric order of the nodes, also called inorder, is just the natural order $1, 2, 3, \dots\,$.

Dov Harel noted these properties in his Ph.D. thesis (U. of California, Irvine, 1980), and observed that the *nearest* common ancestor of any two nodes of a sideways heap can also be easily calculated. Indeed, if node $l$ is the nearest common ancestor of nodes $i$ and $j$, where $i \le j$, there is a remarkable identity

$$\rho l = \max\{\rho x \mid i \le x \le j\} = \lambda(j \mathbin{\&} {-i}), \tag{138}$$

which relates the $\rho$ and $\lambda$ functions. (See exercise 146.) We can therefore use formula (137) with $h = \lambda(j \mathbin{\&} {-i})$ to calculate $l$.

Subtle extensions of this approach lead to an asymptotically efficient algorithm that finds nearest common ancestors in *any* oriented forest whose arcs grow dynamically [D. Harel and R. E. Tarjan, *SICOMP* **13** (1984), 338–355]. Baruch Schieber and Uzi Vishkin [*SICOMP* **17** (1988), 1253–1262] subsequently discovered a much simpler way to compute nearest common ancestors in an arbitrary (but fixed) oriented forest, using an attractive and instructive blend of bitwise and algorithmic techniques that we shall consider next.

Recall that an oriented forest with $m$ trees and $n$ vertices is an acyclic digraph with $n - m$ arcs. There is at most one arc from each vertex; the vertices with out-degree zero are the roots of the trees. We say that $v$ is the *parent* of $u$ when $u \longrightarrow v$, and $v$ is an (inclusive) *ancestor* of $u$ when $u \longrightarrow^* v$. Two vertices have a common ancestor if and only if they belong to the same tree. Vertex $w$ is called the nearest common ancestor of $u$ and $v$ when we have

$$u \longrightarrow^* z \text{ and } v \longrightarrow^* z \quad \text{if and only if} \quad w \longrightarrow^* z. \tag{139}$$

Schieber and Vishkin preprocess the given forest, mapping its vertices into a sideways heap $S$ of size $n$ by computing three quantities for each vertex $v$:

$$\begin{aligned}
\pi v,&\text{ the rank of } v \text{ in preorder } (1 \le \pi v \le n); \\
\beta v,&\text{ a node of the sideways heap } S \text{ } (1 \le \beta v \le n); \\
\alpha v,&\text{ a } (1 + \lambda n)\text{-bit routing code } (1 \le \alpha v < 2^{1+\lambda n}).
\end{aligned}$$

If $u \longrightarrow v$ we have $\pi u > \pi v$ by the definition of preorder. Node $\beta v$ is defined to be the nearest common ancestor of all sideways-heap nodes $\pi u$ such that $v$ is an ancestor of vertex $u$ (always meaning an *inclusive* ancestor). And we define

$$\alpha v = \sum \bigl\{2^{\rho \beta w} \;\big|\; v \longrightarrow^* w\bigr\}. \tag{140}$$

<!-- [Vol. 4A | Book Page 166 | PDF Page 183] -->
<a id="page-166"></a>

For example, here's an oriented forest with ten vertices and two trees:

![Equation (141): Oriented forest with ten vertices and two trees](../../assets/vol4a/eq_7_1_3_141.png)

$$\tag{141}$$

Each node has been labeled with its preorder rank, from which we can compute the $\beta$ and $\alpha$ codes:

$$\begin{array}{r@{\;=\;}cccccccccc}
v & A & B & C & D & E & F & G & H & I & J \\
\pi v & 0001 & 1000 & 0010 & 0100 & 1001 & 0011 & 0101 & 0111 & 1010 & 0110 \\
\beta v & 0100 & 1000 & 0010 & 0100 & 1010 & 0011 & 0110 & 0111 & 1010 & 0110 \\
\alpha v & 0100 & 1000 & 0110 & 0100 & 1010 & 0111 & 0110 & 0101 & 1010 & 0110
\end{array}$$

Notice that, for instance, $\beta A = 4 = 0100$ because the preorder ranks of the descendants of $A$ are $\{1, 2, 3, 4, 5, 6, 7\}$. And $\alpha H = 0101$ because the ancestors of $H$ have $\beta$ codes $\{\beta H, \beta D, \beta A\} = \{0111, 0100\}$. One can prove without difficulty that the mapping $v \mapsto \beta v$ satisfies the following key properties:
- i) If $u \longrightarrow v$ in the forest, then $\beta u$ is a descendant of $\beta v$ in $S$.
- ii) If several vertices have the same value of $\beta v$, they form a path in the forest.

Property (ii) holds because exactly one child $u$ of $v$ has $\beta u = \beta v$ when $\beta v \ne \pi v$.

Now let's imagine placing every vertex $v$ of the forest into node $\beta v$ of $S$:

![Equation (142): Sideways heap S with vertices mapped into nodes](../../assets/vol4a/eq_7_1_3_142.png)

$$\tag{142}$$

If $k$ vertices map into node $j$, we can arrange them into a path

$$v_0 \longrightarrow v_1 \longrightarrow \cdots \longrightarrow v_{k-1} \longrightarrow v_k, \qquad \text{where } \beta v_0 = \beta v_1 = \cdots = \beta v_{k-1} = j. \tag{143}$$

These paths are illustrated in (142); for example, $J \longrightarrow G \longrightarrow D$ is a path in (141), and '$\scriptstyle J \to G \to D$' appears with node $0110 = \beta J = \beta G$.

The preprocessing algorithm also computes a table $\tau j$ for all nodes $j$ of $S$, containing pointers to the vertices $v_k$ at the tail ends of (143):

$$\begin{array}{r@{\;=\;}cccccccccc}
j & 0001 & 0010 & 0011 & 0100 & 0101 & 0110 & 0111 & 1000 & 1001 & 1010 \\
\tau j & \Lambda & A & C & \Lambda & \Lambda & D & D & \Lambda & \Lambda & B
\end{array}$$

Exercise 149 shows that all four tables $\pi v$, $\beta v$, $\alpha v$, and $\tau j$ can be prepared in $O(n)$ steps. And once those tables are ready, they contain just enough information to identify the nearest common ancestor of any two given vertices quickly:

**Algorithm V** (*Nearest common ancestors*). Suppose $\pi v$, $\beta v$, $\alpha v$, and $\tau j$ are known for all $n$ vertices $v$ of an oriented forest, and for $1 \le j \le n$. A dummy vertex $\Lambda$ is also assumed to be present, with $\pi\Lambda = \beta\Lambda = \alpha\Lambda = 0$. This algorithm computes the nearest common ancestor $z$ of any given vertices $x$ and $y$, returning $z = \Lambda$ if $x$ and $y$ belong to different trees. We assume that the values $\lambda j = \lfloor \lg j \rfloor$ have been precomputed for $1 \le j \le n$, and that $\lambda 0 = \lambda n$.

<!-- [Vol. 4A | Book Page 167 | PDF Page 184] -->
<a id="page-167"></a>

- **V1.** [Find common height.] If $\beta x \le \beta y$, set $h \leftarrow \lambda(\beta y \mathbin{\&} {-\beta x})$; otherwise set $h \leftarrow \lambda(\beta x \mathbin{\&} {-\beta y})$. (See (138).)
- **V2.** [Find true height.] Set $k \leftarrow \alpha x \mathbin{\&} \alpha y \mathbin{\&} {-(1 \ll h)}$, then $h \leftarrow \lambda(k \mathbin{\&} {-k})$.
- **V3.** [Find $\beta z$.] Set $j \leftarrow \bigl((\beta x \gg h) \mathbin{|} 1\bigr) \ll h$. (Now $j = \beta z$, if $z \ne \Lambda$.)
- **V4.** [Find $\hat{x}$ and $\hat{y}$.] (We now seek the lowest ancestors of $x$ and $y$ in node $j$.) If $j = \beta x$, set $\hat{x} \leftarrow x$; otherwise set $l \leftarrow \lambda\bigl(\alpha x \mathbin{\&} ((1 \ll h) - 1)\bigr)$ and $\hat{x} \leftarrow \tau\bigl(((\beta x \gg l) \mathbin{|} 1) \ll l\bigr)$. Similarly, if $j = \beta y$, set $\hat{y} \leftarrow y$; otherwise set $l \leftarrow \lambda\bigl(\alpha y \mathbin{\&} ((1 \ll h) - 1)\bigr)$ and $\hat{y} \leftarrow \tau\bigl(((\beta y \gg l) \mathbin{|} 1) \ll l\bigr)$.
- **V5.** [Find $z$.] Set $z \leftarrow \hat{x}$ if $\pi\hat{x} \le \pi\hat{y}$, otherwise $z \leftarrow \hat{y}$. $\blacksquare$

These artful dodges obviously exploit (137); exercise 152 explains why they work.

Sideways heaps can also be used to implement an interesting type of priority queue that J. Katajainen and F. Vitale call a "navigation pile," illustrated here for $n = 10$:

![Equation (144): Navigation pile for n = 10](../../assets/vol4a/eq_7_1_3_144.png)

$$\tag{144}$$

Data elements go into the leaf positions $1, 3, \dots, 2n - 1$ of the sideways heap; they can be many bits wide, and they can appear in any order. By contrast, each branch position $2, 4, 6, \dots$ contains a pointer to its largest descendant. And the novel point is that these pointers take up almost no extra space — fewer than two bits per item of data, on average — because only one bit is needed for pointers $2, 6, 10, \dots$, only two bits for pointers $4, 12, 20, \dots$, and only $\rho j$ for pointer $j$ in general. (See exercise 153.) Thus the navigation pile requires very little memory, and it behaves nicely with respect to cache performance on a typical computer.

![Fig. 13. Two views of five lines in the hyperbolic plane.](../../assets/vol4a/fig_7_1_3_13.png)

**Fig. 13.** Two views of five lines in the hyperbolic plane.

**\*Cells in the hyperbolic plane.** Hyperbolic geometry suggests an instructive implicit data structure that has a rather different flavor. The *hyperbolic plane* is a fascinating example of non-Euclidean geometry that is conveniently viewed by projecting its points into the interior of a circle. Its straight lines then become circular arcs, which meet the rim at right angles. For example, the lines $PP'$, $QQ'$, and $RR'$ in Fig. 13 intersect at points $O$, $A$, $B$, and those points form a triangle. Lines $SQ'$ and $QQ'$ are *parallel*: They never touch, but their points get closer and closer together. Line $QT$ is also parallel to $QQ'$.
