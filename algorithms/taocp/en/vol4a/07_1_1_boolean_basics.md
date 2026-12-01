<!-- [Vol. 4A | Book Page 47 | PDF Page 64] -->
<a id="page-47"></a>

> *Yet now and then your men of wit*
> *Will condescend to take a bit.*
> — JONATHAN SWIFT, *Cadenus and Vanessa* (1713)

> *If the base 2 is used the resulting units may be called binary digits,*
> *or more briefly* bits, *a word suggested by J. W. Tukey.*
> — CLAUDE E. SHANNON, in *Bell System Technical Journal* (1948)

> bit (*bit*), n $\dots$ *[A] boring tool $\dots$*
> — *Random House Dictionary of the English Language* (1987)

# 7.1. ZEROS AND ONES

COMBINATORIAL ALGORITHMS often require special attention to efficiency, and the proper representation of data is an important way to gain the necessary speed. It is therefore wise to beef up our knowledge of elementary representation techniques before we set out to study combinatorial algorithms in detail.

Most of today’s computers are based on the binary number system, instead of working directly with the decimal numbers that human beings prefer, because machines are especially good at dealing with the two-state on-off quantities that we usually denote by the digits $0$ and $1$. But in Chapters 1 to 6 we haven’t made much use of the fact that binary computers can do several things quickly that decimal computers cannot. A binary machine can usually perform “logical” or “bitwise” operations just as easily as it can add or subtract; yet we have seldom capitalized on that capability. We’ve seen that binary and decimal computers are not significantly different, for many purposes, but in a sense we’ve been asking a binary computer to operate with one hand tied behind its back.

The amazing ability of $0$s and $1$s to encode information as well as to encode the logical relations between items, and even to encode algorithms for processing information, makes the study of binary digits especially rich. Indeed, we not only use bitwise operations to enhance combinatorial algorithms, we also find that the properties of binary logic lead naturally to new combinatorial problems that are of great interest in their own right.

Computer scientists have gradually become better and better at taming the wild $0$s and $1$s of the universe and making them do useful tricks. But as bit players on the world’s stage, we’d better have a thorough understanding of the low-level properties of binary quantities before we launch into a study of higher-level concepts and techniques. Therefore we shall start by investigating basic ways to combine individual bits and sequences of bits.

## 7.1.1. Boolean Basics

There are $16$ possible functions $f(x, y)$ that transform two given bits $x$ and $y$ into a third bit $z = f(x, y)$, since there are two choices for each of $f(0, 0)$, $f(0, 1)$, $f(1, 0)$, and $f(1, 1)$. Table 1 indicates the names and notations that have traditionally been associated with these functions in studies of formal logic, assuming that $1$ corresponds to “true” and $0$ to “false.” The sequence of four values $f(0, 0)f(0, 1)f(1, 0)f(1, 1)$ is customarily called the *truth table* of the function $f$.

<!-- [Vol. 4A | Book Page 48 | PDF Page 65] -->
<a id="page-48"></a>

> *Let us conceive, then, of an Algebra*
> *in which the symbols $x$, $y$, $z$, &c. admit indifferently of*
> *the values $0$ and $1$, and of these values alone.*
> — GEORGE BOOLE, *An Investigation of the Laws of Thought* (1854)

> *‘Contrariwise,’ continued Tweedledee, ‘if it was so, it might be;*
> *and if it were so, it would be;*
> *but as it isn’t, it ain’t. That’s logic.’*
> — LEWIS CARROLL, *Through the Looking Glass* (1871)

Such functions are often called “Boolean operations” in honor of George Boole, who first discovered that algebraic operations on $0$s and $1$s could be used to construct a calculus for logical reasoning [*The Mathematical Analysis of Logic* (Cambridge: 1847); *An Investigation of the Laws of Thought* (London: 1854)]. But Boole never actually dealt with the “logical or” operation $\lor$; he confined himself strictly to ordinary arithmetic operations on $0$s and $1$s. Thus he would write $x + y$ to stand for disjunction, but he took pains never to use this notation unless $x$ and $y$ were mutually exclusive (not both $1$). If necessary, he wrote $x + (1 - x)y$ to ensure that the result of a disjunction would never be equal to $2$.

When rendering the $+$ operation in English, Boole sometimes called it “and,” sometimes “or.” This practice may seem strange to modern mathematicians until we realize that his usage was in fact normal English; we say, for example, that “boys and girls are children,” but “children are boys or girls.”

Boole’s calculus was extended to include the unconventional rule $x + x = x$ by W. Stanley Jevons [*Pure Logic* (London: Edward Stanford, 1864), §69], who pointed out that $(x + y)z$ was equal to $xz + yz$ using his new $+$ operation. But Jevons did not know the other distributive law $xy + z = (x + z)(y + z)$. Presumably he missed this because of the notation he was using, since the second distributive law has no familiar counterpart in arithmetic; the more symmetrical notations $x \land y$, $x \lor y$ in Table 1 make it easier for us to remember both distributive laws
$$\begin{aligned}
(x \lor y) \land z &= (x \land z) \lor (y \land z); \tag{1} \\
(x \land y) \lor z &= (x \lor z) \land (y \lor z). \tag{2}
\end{aligned}$$
The second law (2) was introduced by C. S. Peirce, who had discovered independently how to extend Boole’s calculus [*Proc. Amer. Acad. Arts and Sciences* **7** (1867), 250–261]. Incidentally, when Peirce discussed these early developments several years later [*Amer. J. Math.* **3** (1880), 32], he referred to “the Boolian algebra, with Jevons’s addition”; his now-unfamiliar spelling of “Boolean” was in use for many years, appearing in the Funk and Wagnalls unabridged dictionary as late as 1963.

The notion of truth-value combination is actually much older than Boolean algebra. Indeed, propositional logic had been developed by Greek philosophers already in the fourth century B.C. There was considerable debate in those days about how to assign an appropriate true-or-false value to the proposition “if $x$ then $y$” when $x$ and $y$ are propositions; Philo of Megara, about 300 B.C., defined

<!-- [Vol. 4A | Book Page 49 | PDF Page 66] -->
<a id="page-49"></a>

**Table 1**
THE SIXTEEN LOGICAL OPERATIONS ON TWO VARIABLES

| Truth table | New and old notation(s) | Operator symbol $\circ$ | Name(s) |
| :---: | :---: | :---: | :--- |
| $0000$ | $0$ | $\bot$ | Contradiction; falsehood; antilogy; constant $0$ |
| $0001$ | $xy,\ x \land y,\ x \,\&\, y$ | $\land$ | Conjunction; and |
| $0010$ | $x \land \bar{y},\ x \not\supset y,\ [x > y],\ x \mathbin{\dot{-}} y$ | $\overline{\supset}$ | Nonimplication; difference; but not |
| $0011$ | $x$ | $\mathsf{L}$ | Left projection; first dictator |
| $0100$ | $\bar{x} \land y,\ x \not\subset y,\ [x < y],\ y \mathbin{\dot{-}} x$ | $\overline{\subset}$ | Converse nonimplication; not $\dots$ but |
| $0101$ | $y$ | $\mathsf{R}$ | Right projection; second dictator |
| $0110$ | $x \oplus y,\ x \not\equiv y,\ x \text{\texttt{\^}} y$ | $\oplus$ | Exclusive disjunction; nonequivalence; “xor” |
| $0111$ | $x \lor y,\ x \mid y$ | $\lor$ | (Inclusive) disjunction; or; and/or |
| $1000$ | $\bar{x} \land \bar{y},\ \overline{x \lor y},\ x \mathbin{\overline{\lor}} y,\ x \downarrow y$ | $\overline{\lor}$ | Nondisjunction; joint denial; neither $\dots$ nor |
| $1001$ | $x \equiv y,\ x \leftrightarrow y,\ x \Leftrightarrow y$ | $\equiv$ | Equivalence; if and only if; “iff” |
| $1010$ | $\bar{y},\ \neg y,\ !y,\ \sim y$ | $\overline{\mathsf{R}}$ | Right complementation |
| $1011$ | $x \lor \bar{y},\ x \subset y,\ x \Leftarrow y,\ [x \ge y],\ x^y$ | $\subset$ | Converse implication; if |
| $1100$ | $\bar{x},\ \neg x,\ !x,\ \sim x$ | $\overline{\mathsf{L}}$ | Left complementation |
| $1101$ | $\bar{x} \lor y,\ x \supset y,\ x \Rightarrow y,\ [x \le y],\ y^x$ | $\supset$ | Implication; only if; if $\dots$ then |
| $1110$ | $\bar{x} \lor \bar{y},\ \overline{x \land y},\ x \mathbin{\overline{\land}} y,\ x \mid y$ | $\overline{\land}$ | Nonconjunction; not both $\dots$ and; “nand” |
| $1111$ | $1$ | $\top$ | Affirmation; validity; tautology; constant $1$ |

it by the truth table shown in Table 1, which states in particular that the implication is true when both $x$ and $y$ are false. Much of this early work has been lost, but there are passages in the works of Galen (2nd century A.D.) that refer to both inclusive and exclusive disjunction of propositions. [See I. M. Bocheński, *Formale Logik* (1956), English translation by Ivo Thomas (1961), for an excellent survey of the development of logic from ancient times up to the 20th century.]

A function of two variables is often written $x \circ y$ instead of $f(x, y)$, using some appropriate operator symbol $\circ$. Table 1 shows the sixteen operator symbols that we shall adopt for Boolean functions of two variables; for example, $\bot$ symbolizes the function whose truth table is $0000$, $\land$ is the symbol for $0001$, $\overline{\supset}$ is the symbol for $0010$, and so on. We have $x \mathbin{\bot} y = 0$, $x \land y = xy$, $x \mathbin{\overline{\supset}} y = x \mathbin{\dot{-}} y$, $x \mathbin{\mathsf{L}} y = x$, $\dots$, $x \mathbin{\overline{\land}} y = \bar{x} \lor \bar{y}$, $x \mathbin{\top} y = 1$.

Of course the operations in Table 1 aren’t all of equal importance. For example, the first and last cases are trivial, since they have a constant value independent of $x$ and $y$. Four of them are functions of $x$ alone or $y$ alone. We write $\bar{x}$ for $1 - x$, the *complement* of $x$.

The four operations whose truth table contains just a single $1$ are easily expressed in terms of the AND operator $\land$, namely $x \land y$, $x \land \bar{y}$, $\bar{x} \land y$, $\bar{x} \land \bar{y}$. Those with three $1$s are easily written in terms of the OR operator $\lor$, namely $x \lor y$, $x \lor \bar{y}$, $\bar{x} \lor y$, $\bar{x} \lor \bar{y}$. The basic functions $x \land y$ and $x \lor y$ have proved to be more useful in practice than their complemented or half-complemented cousins, although the NOR and NAND operations $x \mathbin{\overline{\lor}} y = \bar{x} \land \bar{y}$ and $x \mathbin{\overline{\land}} y = \bar{x} \lor \bar{y}$ are also of interest because they are easily implemented in transistor circuits.

<!-- [Vol. 4A | Book Page 50 | PDF Page 67] -->
<a id="page-50"></a>

In 1913, H. M. Sheffer showed that all $16$ of the functions can be expressed in terms of just one, starting with either $\overline{\lor}$ or $\overline{\land}$ as the given operation (see exercise 4). Actually C. S. Peirce had made the same discovery about 1880, but his work on the subject remained unpublished until after his death [*Collected Papers of Charles Sanders Peirce* **4** (1933), §§12–20, 264]. Table 1 indicates that NAND and NOR have occasionally been written $x \mid y$ and $x \downarrow y$; sometimes they have been called “Sheffer’s stroke” and the “Peirce arrow.” Nowadays it is best *not* to use Sheffer’s vertical line for NAND, because $x \mid y$ denotes bitwise $x \lor y$ in programming languages like C.

So far we have discussed all but two of the functions in Table 1. The remaining two are $x \equiv y$ and $x \oplus y$, “equivalence” and “exclusive-or,” which are related by the identities
$$\begin{aligned}
x \equiv y &= \bar{x} \oplus y = x \oplus \bar{y} = 1 \oplus x \oplus y; \tag{3} \\
x \oplus y &= \bar{x} \equiv y = x \equiv \bar{y} = 0 \equiv x \equiv y. \tag{4}
\end{aligned}$$
Both operations are associative (see exercise 6). In propositional logic, the notion of equivalence is more important than the notion of exclusive-or, which means inequivalence; but when we consider bitwise operations on full computer words, we shall see in Section 7.1.3 that the situation is reversed: Exclusive-or turns out to be more useful than equivalence, in typical programs. The chief reason why $x \oplus y$ has significant applications, even in the one-bit case, is the fact that
$$x \oplus y = (x + y) \bmod 2. \tag{5}$$
Therefore $x \oplus y$ and $x \land y$ denote addition and multiplication in the field of two elements (see Section 4.6), and $x \oplus y$ naturally inherits many “clean” mathematical properties.

**Basic identities.** Now let’s take a look at interactions between the fundamental operators $\land$, $\lor$, $\oplus$, and $\bar{\phantom{x}}$, since the other operations are easily expressed in terms of these four. Each of $\land$, $\lor$, $\oplus$ is associative and commutative. Besides the distributive laws (1) and (2), we also have
$$(x \oplus y) \land z = (x \land z) \oplus (y \land z), \tag{6}$$
as well as the *absorption laws*
$$(x \land y) \lor x = (x \lor y) \land x = x. \tag{7}$$
One of the simplest, yet most useful, identities is
$$x \oplus x = 0, \tag{8}$$
since it implies among other things that
$$(x \oplus y) \oplus x = y, \qquad (x \oplus y) \oplus y = x, \tag{9}$$
when we use the obvious fact that $x \oplus 0 = x$. In other words, given $x \oplus y$ and either $x$ or $y$, it is easy to determine the other. And let us not overlook the simple *complementation law*
$$\bar{x} = x \oplus 1. \tag{10}$$

<!-- [Vol. 4A | Book Page 51 | PDF Page 68] -->
<a id="page-51"></a>

Another important pair of identities is known as *De Morgan’s laws* in honor of Augustus De Morgan, who stated that “The contrary of an aggregate is the compound of the contraries of the aggregants; the contrary of a compound is the aggregate of the contraries of the components. Thus $(A, B)$ and $AB$ have $ab$ and $(a, b)$ for contraries.” [*Trans. Cambridge Philos. Soc.* **10** (1858), 208.] In more modern notation, these are the rules we have implicitly derived via truth tables in connection with the operations NAND and NOR in Table 1, namely
$$\begin{aligned}
\overline{x \land y} &= \bar{x} \lor \bar{y}; \tag{11} \\
\overline{x \lor y} &= \bar{x} \land \bar{y}. \tag{12}
\end{aligned}$$
Incidentally, W. S. Jevons knew (12) but not (11); he consistently wrote $\bar{A}B + \bar{B}A + \bar{A}\bar{B}$ instead of $\bar{A} + \bar{B}$ for the complement of $AB$. Yet De Morgan was not the first Englishman who enunciated the laws above. Both (11) and (12) can be found in the early 14th century writings of two scholastic philosophers, William of Ockham [*Summa Logicæ* **2** (1323)] and Walter Burley [*De Puritate Artis Logicæ* (c. 1330)].

De Morgan’s laws and a few other identities can be used to express $\land$, $\lor$, and $\oplus$ in terms of each other:
$$\begin{aligned}
x \land y &= \overline{\bar{x} \lor \bar{y}} = x \oplus y \oplus (x \lor y); \tag{13} \\
x \lor y &= \overline{\bar{x} \land \bar{y}} = x \oplus y \oplus (x \land y); \tag{14} \\
x \oplus y &= (x \lor y) \land \overline{x \land y} = (x \land \bar{y}) \lor (\bar{x} \land y). \tag{15}
\end{aligned}$$
According to exercise 7.1.2–77, all computations of $x_1 \oplus x_2 \oplus \dots \oplus x_n$ that use only the operations $\land$, $\lor$, and $\bar{\phantom{x}}$ must be at least $4(n - 1)$ steps long; thus, the other three operations are not an especially good substitute for $\oplus$.

**Functions of $n$ variables.** A Boolean function $f(x, y, z)$ of three Boolean variables $x, y, z$ can be defined by its $8$-bit truth table $f(0, 0, 0)f(0, 0, 1)\dots f(1, 1, 1)$; and in general, every $n$-ary Boolean function $f(x_1, \dots, x_n)$ corresponds to a $2^n$-bit truth table that lists the successive values of $f(0, \dots, 0, 0)$, $f(0, \dots, 0, 1)$, $f(0, \dots, 1, 0)$, $\dots$, $f(1, \dots, 1, 1)$.

We needn’t devise special names and notations for all these functions, since they can all be expressed in terms of the binary functions that we’ve already learned. For example, as observed by I. I. Zhegalkin [*Matematicheskiĭ Sbornik* **35** (1928), 311–369], we can always write
$$f(x_1, \dots, x_n) = g(x_1, \dots, x_{n-1}) \oplus h(x_1, \dots, x_{n-1}) \land x_n \tag{16}$$
when $n > 0$, for appropriate functions $g$ and $h$, by letting
$$\begin{aligned}
g(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0); \\
h(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0) \oplus f(x_1, \dots, x_{n-1}, 1).
\end{aligned} \tag{17}$$
(The operation $\land$ conventionally takes precedence over $\oplus$, so we need not use parentheses to enclose the subformula ‘$h(x_1, \dots, x_{n-1}) \land x_n$’ on the right-hand side of (16).) Repeating this process recursively on $g$ and $h$ until we’re down to

<!-- [Vol. 4A | Book Page 52 | PDF Page 69] -->
<a id="page-52"></a>

$0$-ary functions leaves us with an expression that involves only the operators $\oplus$, $\land$, and a sequence of $2^n$ constants. Furthermore, those constants can usually be simplified away, because we have
$$x \land 0 = 0 \qquad\text{and}\qquad x \land 1 = x \oplus 0 = x. \tag{18}$$
After applying the associative and distributive laws, we end up needing the constant $0$ only if $f(x_1, \dots, x_n)$ is identically zero, and the constant $1$ only if $f(0, \dots, 0) = 1$.

We might have, for instance,
$$\begin{aligned}
f(x, y, z) &= \bigl((1 \oplus 0 \land x) \oplus (0 \oplus 1 \land x) \land y\bigr) \oplus \bigl((0 \oplus 1 \land x) \oplus (1 \oplus 1 \land x) \land y\bigr) \land z \\
&= (1 \oplus x \land y) \oplus (x \oplus y \oplus x \land y) \land z \\
&= 1 \oplus x \land y \oplus x \land z \oplus y \land z \oplus x \land y \land z.
\end{aligned}$$
And by rule (5), we see that we’re simply left with the polynomial
$$f(x, y, z) = (1 + xy + xz + yz + xyz) \bmod 2, \tag{19}$$
because $x \land y = xy$. Notice that this polynomial is linear (of degree $\le 1$) in each of its variables. In general, a similar calculation will show that *any* Boolean function $f(x_1, \dots, x_n)$ has a unique representation such as this, called its *multilinear representation* or *exclusive normal form*, which is a sum (modulo $2$) of zero or more of the $2^n$ possible terms $1$, $x_1$, $x_2$, $x_1x_2$, $x_3$, $x_1x_3$, $x_2x_3$, $x_1x_2x_3$, $\dots$, $x_1x_2\dots x_n$.

George Boole decomposed Boolean functions in a different way, which is often simpler for the kinds of functions that arise in practice. Instead of (16), he essentially wrote
$$f(x_1, \dots, x_n) = \bigl(g(x_1, \dots, x_{n-1}) \land \bar{x}_n\bigr) \lor \bigl(h(x_1, \dots, x_{n-1}) \land x_n\bigr) \tag{20}$$
and called it the “law of development,” where we now have simply
$$\begin{aligned}
g(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 0), \\
h(x_1, \dots, x_{n-1}) &= f(x_1, \dots, x_{n-1}, 1),
\end{aligned} \tag{21}$$
instead of (17). Repeatedly iterating Boole’s procedure, using the distributive law (1), and eliminating constants, leaves us with a formula that is a disjunction of zero or more *minterms*, where each minterm is a conjunction such as $x_1 \land \bar{x}_2 \land \bar{x}_3 \land x_4 \land x_5$ in which every variable or its complement is present. Notice that a minterm is a Boolean function that is true at exactly one point.

For example, let’s consider the more-or-less random function $f(w, x, y, z)$ whose truth table is
$$1100\,1001\,0000\,1111. \tag{22}$$
When this function is expanded by repeatedly applying Boole’s law (20), we get a disjunction of eight minterms, one for each of the $1$s in the truth table:
$$\begin{aligned}
f(w, x, y, z) = (\bar{w} \land \bar{x} \land \bar{y} \land \bar{z}) &\lor (\bar{w} \land \bar{x} \land \bar{y} \land z) \lor (\bar{w} \land x \land \bar{y} \land \bar{z}) \lor (\bar{w} \land x \land y \land z) \\
\lor (w \land x \land \bar{y} \land \bar{z}) &\lor (w \land x \land \bar{y} \land z) \lor (w \land x \land y \land \bar{z}) \lor (w \land x \land y \land z).
\end{aligned} \tag{23}$$
<!-- [Vol. 4A | Book Page 53 | PDF Page 70] -->
<a id="page-53"></a>

In general, a disjunction of minterms is called a *full disjunctive normal form*. Every Boolean function can be expressed in this way, and the result is unique — except, of course, for the order of the minterms. *Nitpick:* A special case arises when $f(x_1, \dots, x_n)$ is identically zero. We consider ‘$0$’ to be an empty disjunction, with no terms, and we also consider ‘$1$’ to be an empty conjunction, for the same reasons as we defined $\sum_{k=1}^0 a_k = 0$ and $\prod_{k=1}^0 a_k = 1$ in Section 1.2.3.

C. S. Peirce observed, in *Amer. J. Math.* **3** (1880), 37–39, that every Boolean function also has a *full conjunctive normal form*, which is a conjunction of “minclauses” like $\bar{x}_1 \lor x_2 \lor \bar{x}_3 \lor \bar{x}_4 \lor x_5$. A minclause is $0$ at only one point; so each clause in such a conjunction accounts for a place where the truth table has a $0$. For example, the full conjunctive normal form of our function in (22) and (23) is
$$\begin{aligned}
f(w, x, y, z) = (w \lor x \lor \bar{y} \lor z) &\land (w \lor x \lor \bar{y} \lor \bar{z}) \land (w \lor \bar{x} \lor y \lor \bar{z}) \land (w \lor \bar{x} \lor \bar{y} \lor z) \\
\land (\bar{w} \lor x \lor y \lor z) &\land (\bar{w} \lor x \lor y \lor \bar{z}) \land (\bar{w} \lor x \lor \bar{y} \lor z) \land (\bar{w} \lor x \lor \bar{y} \lor \bar{z}).
\end{aligned} \tag{24}$$

Not surprisingly, however, we often want to work with disjunctions and conjunctions that *don’t* necessarily involve full minterms or minclauses. Therefore, following nomenclature introduced by Paul Bernays in his *Habilitationsschrift* (1918), we speak in general of a *disjunctive normal form* or “DNF” as *any* disjunction of conjunctions,
$$\bigvee_{j=1}^m \bigwedge_{k=1}^{s_j} u_{jk} = (u_{11} \land \dots \land u_{1s_1}) \lor \dots \lor (u_{m1} \land \dots \land u_{ms_m}), \tag{25}$$
where each $u_{jk}$ is a *literal*, namely a variable $x_i$ or its complement. Similarly, any conjunction of disjunctions of literals,
$$\bigwedge_{j=1}^m \bigvee_{k=1}^{s_j} u_{jk} = (u_{11} \lor \dots \lor u_{1s_1}) \land \dots \land (u_{m1} \lor \dots \lor u_{ms_m}), \tag{26}$$
is called a *conjunctive normal form*, or “CNF” for short.

A great many electrical circuits embedded inside today’s computer chips are composed of “programmable logic arrays” (PLAs), which are ORs of ANDs of possibly complemented input signals. In other words, a PLA basically computes one or more disjunctive normal forms. Such building blocks are fast, versatile, and relatively inexpensive; and indeed, DNFs have played a prominent role in electrical engineering ever since the 1950s, when switching circuits were implemented with comparatively old-fashioned devices like relays or vacuum tubes. Therefore people have long been interested in finding the simplest DNFs for classes of Boolean functions, and we can expect that an understanding of disjunctive normal forms will continue to be important as technology continues to evolve.

The terms of a DNF are often called *implicants*, because the truth of any term in a disjunction implies the truth of the whole formula. In a formula like
$$f(x, y, z) = (x \land \bar{y} \land z) \lor (y \land z) \lor (\bar{x} \land y \land \bar{z}),$$
for example, we know that $f$ is true when $x \land \bar{y} \land z$ is true, namely when $(x, y, z) = (1, 0, 1)$. But notice that in this example the shorter term $x \land z$ also turns out to

<!-- [Vol. 4A | Book Page 54 | PDF Page 71] -->
<a id="page-54"></a>

be an implicant of $f$, even though not written explicitly, because the additional term $y \land z$ makes the function true whenever $x = z = 1$, regardless of the value of $y$. Similarly, $\bar{x} \land y$ is an implicant of this particular function. So we might as well work with the simpler formula
$$f(x, y, z) = (x \land z) \lor (y \land z) \lor (\bar{x} \land y). \tag{27}$$
At this point no more deletions are possible within the implicants, because neither $x$ nor $y$ nor $z$ nor $\bar{x}$ is a strong enough condition to imply the truth of $f$.

An implicant that can’t be factored further by removing any of its literals without making it too weak is called a *prime implicant*, following the terminology of W. V. Quine in *AMM* **59** (1952), 521–531.

These basic concepts can perhaps be understood most easily if we simplify the notation and adopt a more geometric viewpoint. We can write simply ‘$f(x)$’ instead of $f(x_1, \dots, x_n)$, and regard $x$ as a vector, or as a binary string $x_1\dots x_n$ of length $n$. For example, the strings $wxyz$ where the function of (22) is true are
$$\{0000, 0001, 0100, 0111, 1100, 1101, 1110, 1111\}, \tag{28}$$
and we can think of them as eight points in the $4$-dimensional hypercube $2 \times 2 \times 2 \times 2$. The eight points in (28) correspond to the minterm implicants that are explicitly present in the full disjunctive normal form (23); but none of those implicants is actually prime. For example, the first two points of (28) make the subcube $000{*}$, and the last four points constitute the subcube $11{*}{*}$, if we use asterisks to denote “wild cards” as we did when discussing database queries in Section 6.5; therefore $\bar{w} \land \bar{x} \land \bar{y}$ is an implicant of $f$, and so is $w \land x$. Similarly, we can see that the subcube $0{*}00$ accounts for two of the eight points in (28), making $\bar{w} \land \bar{y} \land \bar{z}$ an implicant.

In general, each prime implicant corresponds in this way to a *maximal* subcube that stays within the set of points that make $f$ true. (The subcube is maximal in the sense that it isn’t contained in any larger subcube with the same property; we can’t replace any of its explicit bits by an asterisk. A maximal subcube has a maximal number of asterisks, hence a minimal number of constrained coordinates, hence a minimal number of variables in the corresponding implicant.) The maximal subcubes of the eight points in (28) are
$$000{*},\ 0{*}00,\ {*}100,\ {*}111,\ 11{*}{*}; \tag{29}$$
so the prime implicants of the function $f(w, x, y, z)$ in (23) are
$$(\bar{w} \land \bar{x} \land \bar{y}) \lor (\bar{w} \land \bar{y} \land \bar{z}) \lor (x \land \bar{y} \land \bar{z}) \lor (x \land y \land z) \lor (w \land x). \tag{30}$$
The *disjunctive prime form* of a Boolean function is the disjunction of all its prime implicants. Exercise 30 contains an algorithm to find all the prime implicants of a given function, based on a list of the points where the function is true.

We can define a *prime clause* in an exactly similar way: It is a disjunctive clause that is implied by $f$, having no subclause with the same property. And the *conjunctive prime form* of $f$ is the conjunction of all its prime clauses. (An example appears in exercise 19.)

<!-- [Vol. 4A | Book Page 55 | PDF Page 72] -->
<a id="page-55"></a>

In many simple cases, the disjunctive prime form is the shortest possible disjunctive normal form that a function can have. But we can often do better, because we might be able to cover all the necessary points with only a few of the maximal subcubes. For example, the prime implicant $(y \land z)$ is unnecessary in (27). And in expression (30) we don’t need both $(\bar{w} \land \bar{y} \land \bar{z})$ and $(x \land \bar{y} \land \bar{z})$; either one is sufficient, in the presence of the other terms.

Unfortunately, we will see in Section 7.9 that the task of finding a shortest disjunctive normal form is NP-hard, thus quite difficult in general. But many useful shortcuts have been developed for sufficiently small problems, and they are well explained in the book *Introduction to the Theory of Switching Circuits* by E. J. McCluskey (New York: McGraw–Hill, 1965). For later developments, see Petr Fišer and Jan Hlavička, *Computing and Informatics* **22** (2003), 19–51.

There’s an important special case for which the shortest DNF is, however, easily characterized. A Boolean function is said to be *monotone* or *positive* if its value does not change from $1$ to $0$ when any of its variables changes from $0$ to $1$. In other words, $f$ is monotone if and only if $f(x) \le f(y)$ whenever $x \subseteq y$, where the bit string $x = x_1\dots x_n$ is regarded as contained in or equal to the bit string $y = y_1\dots y_n$ if and only if $x_j \le y_j$ for all $j$. An equivalent condition (see exercise 21) is that the function $f$ either is constant or can be expressed entirely in terms of $\land$ and $\lor$, without complementation.

**Theorem Q.** *The shortest disjunctive normal form of a monotone Boolean function is its disjunctive prime form.*

*Proof.* [W. V. Quine, *Boletín de la Sociedad Matemática Mexicana* **10** (1953), 64–70.] Let $f(x_1, \dots, x_n)$ be monotone, and let $u_1 \land \dots \land u_s$ be one of its prime implicants. We cannot have, say, $u_1 = \bar{x}_i$, because in that case the shorter term $u_2 \land \dots \land u_s$ would also be an implicant, by monotonicity. Therefore no prime implicant has a complemented literal.

Now if we set $u_1 \leftarrow \dots \leftarrow u_s \leftarrow 1$ and all other variables to $0$, the value of $f$ will be $1$, but all of $f$’s other prime implicants will vanish. Thus $u_1 \land \dots \land u_s$ must be in every shortest DNF, because every implicant of a shortest DNF is clearly prime. $\blacksquare$

**Corollary Q.** *A disjunctive normal form is the disjunctive prime form of a monotone Boolean function if and only if it has no complemented literals and none of its implicants is contained in another.* $\blacksquare$

**Satisfiability.** A Boolean function is said to be *satisfiable* if it is not identically zero — that is, if it has at least one implicant. The most famous unsolved problem in all of computer science is to find an efficient way to decide whether a given Boolean function is satisfiable or unsatisfiable. More precisely, we ask: Is there an algorithm that inputs a Boolean formula of length $N$ and tests it for satisfiability, always giving the correct answer after performing at most $N^{O(1)}$ steps?

When you hear about this problem for the first time, you might be tempted to ask a question of your own in return: “What? Are you serious that computer scientists still haven’t figured out how to do such a simple thing?”

<!-- [Vol. 4A | Book Page 56 | PDF Page 73] -->
<a id="page-56"></a>

Well, if you think satisfiability testing is trivial, please tell us your method. We agree that the problem isn’t always difficult; if, for example, the given formula involves only $30$ Boolean variables, a brute-force trial of $2^{30}$ cases — that’s about a billion — will indeed settle the matter. But an enormous number of practical problems that still await solution can be formulated as Boolean functions with, say, $100$ variables, because mathematical logic is a very powerful way to express concepts. And the solutions to those problems correspond to the vectors $x = x_1\dots x_{100}$ for which $f(x) = 1$. So a truly efficient solution to the satisfiability problem would be a wonderful achievement.

There is at least one sense in which satisfiability testing is a no-brainer: If the function $f(x_1, \dots, x_n)$ has been chosen at random, so that all $2^n$-bit truth tables are equally likely, then $f$ is almost surely satisfiable, and we can find an $x$ with $f(x) = 1$ after making fewer than $2$ trials (on the average). It’s like flipping a coin until it comes up heads; we rarely need to wait long. But the catch, of course, is that practical problems do not have random truth tables.

Okay, let’s grant that satisfiability testing does seem to be tough, in general. In fact, satisfiability turns out to be difficult even when we try to simplify it by requiring that the Boolean function be presented as a “formula in 3CNF” — namely as a conjunctive normal form that has only *three* literals in each clause:
$$f(x_1, \dots, x_n) = (t_1 \lor u_1 \lor v_1) \land (t_2 \lor u_2 \lor v_2) \land \dots \land (t_m \lor u_m \lor v_m). \tag{31}$$
Here each $t_j$, $u_j$, and $v_j$ is $x_k$ or $\bar{x}_k$ for some $k$. The problem of deciding satisfiability for formulas in 3CNF is called “3SAT,” and exercise 39 explains why it is not really easier than satisfiability in general.

We will be seeing many examples of hard-to-crack 3SAT problems, especially in Section 7.9, where satisfiability testing will be discussed in great detail. The situation is a little peculiar, however, because a formula needs to be fairly long before we need to think twice about its satisfiability. For example, the shortest unsatisfiable formula in 3CNF is $(x \lor x \lor x) \land (\bar{x} \lor \bar{x} \lor \bar{x})$; but it is obviously no challenge to the intellect. We don’t get into rough waters unless the three literals $t_j$, $u_j$, $v_j$ of a clause correspond to three different variables. And in that case, each clause rules out exactly $1/8$ of the possibilities, because seven different settings of $(t_j, u_j, v_j)$ will make it true. Consequently every such 3CNF with at most seven clauses is automatically satisfiable, and a random setting of its variables will succeed with probability $\ge 1 - 7/8 = 1/8$.

The shortest interesting formula in 3CNF therefore has at least eight clauses. And in fact, an interesting $8$-clause formula does exist, based on the associative block design by R. L. Rivest that we considered in 6.5–(13):
$$\begin{aligned}
(x_2 \lor x_3 \lor \bar{x}_4) &\land (x_1 \lor x_3 \lor x_4) \land (\bar{x}_1 \lor x_2 \lor x_4) \land (\bar{x}_1 \lor \bar{x}_2 \lor x_3) \\
&\land (\bar{x}_2 \lor \bar{x}_3 \lor x_4) \land (\bar{x}_1 \lor \bar{x}_3 \lor \bar{x}_4) \land (x_1 \lor \bar{x}_2 \lor \bar{x}_4) \land (x_1 \lor x_2 \lor \bar{x}_3).
\end{aligned} \tag{32}$$
Any seven of these eight clauses are satisfiable, in exactly two ways, and they force the values of three variables; for example, the first seven imply that we have $x_1x_2x_3 = 001$. But the complete set of eight cannot be satisfied simultaneously.

<!-- [Vol. 4A | Book Page 57 | PDF Page 74] -->
<a id="page-57"></a>

**Simple special cases.** Two important classes of Boolean formulas have been identified for which the satisfiability problem does turn out to be pretty easy. These special cases arise when the conjunctive normal form being tested consists entirely of “Horn clauses” or entirely of “Krom clauses.” A *Horn clause* is an OR of literals in which all or nearly all of the literals are complemented — at most one of its literals is a pure, unbarred variable. A *Krom clause* is an OR of exactly two literals. Thus, for example,
$$\bar{x} \lor \bar{y}, \qquad w \lor \bar{y} \lor \bar{z}, \qquad \bar{u} \lor \bar{v} \lor \bar{w} \lor \bar{x} \lor \bar{y} \lor z, \qquad\text{and}\qquad x$$
are examples of Horn clauses; and
$$x \lor x, \qquad \bar{x} \lor \bar{x}, \qquad \bar{x} \lor \bar{y}, \qquad x \lor \bar{y}, \qquad \bar{x} \lor y, \qquad\text{and}\qquad x \lor y$$
are examples of Krom clauses, only the last of which is not also a Horn clause. (The first example qualifies because $x \lor x = x$.) Notice that a Horn clause is allowed to contain any number of literals, but when we restrict ourselves to Krom clauses we are essentially considering the 2SAT problem. In both cases we will see that satisfiability can be decided in linear time — that is, by carrying out only $O(N)$ simple steps, when given a formula of length $N$.

Let’s consider Horn clauses first. Why are they so easy to handle? The main reason is that a clause like $\bar{u} \lor \bar{v} \lor \bar{w} \lor \bar{x} \lor \bar{y} \lor z$ can be recast in the form $\neg(u \land v \land w \land x \land y) \lor z$, which is the same as
$$u \land v \land w \land x \land y \implies z.$$
In other words, if $u$, $v$, $w$, $x$, and $y$ are all true, then $z$ must also be true. For this reason, parameterized Horn clauses were chosen to be the basic underlying mechanism of the programming language called Prolog. Furthermore there is an easy way to characterize exactly which Boolean functions can be represented entirely with Horn clauses:

**Theorem H.** *The Boolean function $f(x_1, \dots, x_n)$ is expressible as a conjunction of Horn clauses if and only if*
$$f(x_1, \dots, x_n) = f(y_1, \dots, y_n) = 1 \quad\text{implies}\quad f(x_1 \land y_1, \dots, x_n \land y_n) = 1 \tag{33}$$
*for all Boolean values $x_j$ and $y_j$.*

*Proof.* [Alfred Horn, *J. Symbolic Logic* **16** (1951), 14–21, Lemma 7.] If we have $x_0 \lor \bar{x}_1 \lor \dots \lor \bar{x}_k = 1$ and $y_0 \lor \bar{y}_1 \lor \dots \lor \bar{y}_k = 1$, then
$$\begin{aligned}
(x_0 \land y_0) &\lor \overline{x_1 \land y_1} \lor \dots \lor \overline{x_k \land y_k} \\
&= (x_0 \lor \bar{x}_1 \lor \bar{y}_1 \lor \dots \lor \bar{x}_k \lor \bar{y}_k) \land (y_0 \lor \bar{x}_1 \lor \bar{y}_1 \lor \dots \lor \bar{x}_k \lor \bar{y}_k) \\
&\ge (x_0 \lor \bar{x}_1 \lor \dots \lor \bar{x}_k) \land (y_0 \lor \bar{y}_1 \lor \dots \lor \bar{y}_k) = 1;
\end{aligned}$$
and a similar (but simpler) calculation applies when the unbarred literals $x_0$ and $y_0$ are not present. Therefore every conjunction of Horn clauses satisfies (33).

Conversely, condition (33) implies that every prime clause of $f$ is a Horn clause (see exercise 44). $\blacksquare$

<!-- [Vol. 4A | Book Page 58 | PDF Page 75] -->
<a id="page-58"></a>

Let’s say that a *Horn function* is a Boolean function that satisfies condition (33), and let’s also call it *definite* if it satisfies the further condition $f(1, \dots, 1) = 1$. It’s easy to see that a conjunction of Horn clauses is definite if and only if each clause has *exactly* one unbarred literal, because only an entirely negative clause like $\bar{x} \lor \bar{y}$ will fail if all variables are true. Definite Horn functions are slightly simpler to work with than Horn functions in general, because they are obviously always satisfiable. Thus, by Theorem H, they have a unique least vector $x$ such that $f(x) = 1$, namely the bitwise AND of all vectors that satisfy all clauses. The *core* of a definite Horn function is the set of all variables $x_j$ that are true in this minimum vector $x$. Notice that the variables in the core must be true whenever $f$ is true, so we can essentially factor them out.

Definite Horn functions arise in many ways, for example in the analysis of games (see exercises 51 and 52). Another nice example comes from compiler technology. Consider the following typical (but simplified) grammar for algebraic expressions in a programming language:
$$\begin{aligned}
\langle\text{expression}\rangle &\to \langle\text{term}\rangle \mid \langle\text{expression}\rangle\,\texttt{+}\,\langle\text{term}\rangle \mid \langle\text{expression}\rangle\,\texttt{-}\,\langle\text{term}\rangle \\
\langle\text{term}\rangle &\to \langle\text{factor}\rangle \mid \texttt{-}\,\langle\text{factor}\rangle \mid \langle\text{term}\rangle\,\texttt{*}\;\langle\text{factor}\rangle \mid \langle\text{term}\rangle\,\texttt{/}\,\langle\text{factor}\rangle \\
\langle\text{factor}\rangle &\to \langle\text{variable}\rangle \mid \langle\text{constant}\rangle \mid \texttt{(}\,\langle\text{expression}\rangle\,\texttt{)} \\
\langle\text{variable}\rangle &\to \langle\text{letter}\rangle \mid \langle\text{variable}\rangle\langle\text{letter}\rangle \mid \langle\text{variable}\rangle\langle\text{digit}\rangle \\
\langle\text{letter}\rangle &\to \texttt{a} \mid \texttt{b} \mid \texttt{c} \\
\langle\text{constant}\rangle &\to \langle\text{digit}\rangle \mid \langle\text{constant}\rangle\langle\text{digit}\rangle \\
\langle\text{digit}\rangle &\to \texttt{0} \mid \texttt{1}
\end{aligned} \tag{34}$$
For example, the string `\texttt{a/(-b0-10)+cc*cc}` meets the syntax for $\langle\text{expression}\rangle$ and uses each of the grammatical rules at least once.

Suppose we want to know what pairs of characters can appear next to each other in such expressions. Definite Horn clauses provide the answer, because we can set the problem up as follows: Let the quantities `\texttt{Xx}`, `\texttt{xX}`, and `\texttt{xy}` denote Boolean “propositions,” where `\texttt{X}` is one of the symbols $\{\texttt{E}, \texttt{T}, \texttt{F}, \texttt{V}, \texttt{L}, \texttt{C}, \texttt{D}\}$ standing respectively for $\langle\text{expression}\rangle, \langle\text{term}\rangle, \dots, \langle\text{digit}\rangle$, and where `\texttt{x}` and `\texttt{y}` are symbols in the set $\{\texttt{+}, \texttt{-}, \texttt{*}, \texttt{/}, \texttt{(}, \texttt{)}, \texttt{a}, \texttt{b}, \texttt{c}, \texttt{0}, \texttt{1}\}$. The proposition `\texttt{Xx}` means, “`\texttt{X}` can end with `\texttt{x}`”; similarly, `\texttt{xX}` means, “`\texttt{X}` can start with `\texttt{x}`”; and `\texttt{xy}` means, “The character `\texttt{x}` can be followed immediately by `\texttt{y}` in an expression.” (There are $7 \times 11 + 11 \times 7 + 11 \times 11 = 275$ propositions altogether.) Then we can write
$$\begin{alignedat}{5}
\texttt{xT} &\implies \texttt{xE} &\qquad &\implies \texttt{-T} &\qquad \texttt{xC} &\implies \texttt{xF} &\qquad \texttt{Vx} \land \texttt{yL} &\implies \texttt{xy} &\qquad &\implies \texttt{Lc} \\
\texttt{Tx} &\implies \texttt{Ex} &\qquad \texttt{xF} &\implies \texttt{-x} &\qquad \texttt{Cx} &\implies \texttt{Fx} &\qquad \texttt{Vx} \land \texttt{yD} &\implies \texttt{xy} &\qquad \texttt{xD} &\implies \texttt{xC} \\
\texttt{Ex} &\implies \texttt{x+} &\qquad \texttt{Tx} &\implies \texttt{x*} &\qquad &\implies \texttt{(F} &\qquad \texttt{Dx} &\implies \texttt{Vx} &\qquad \texttt{Dx} &\implies \texttt{Cx} \\
\texttt{xT} &\implies \texttt{+x} &\qquad \texttt{xF} &\implies \texttt{*x} &\qquad \texttt{xE} &\implies \texttt{(x} &\qquad &\implies \texttt{aL} &\qquad \texttt{Cx} \land \texttt{yD} &\implies \texttt{xy} \\
\texttt{Ex} &\implies \texttt{x-} &\qquad \texttt{Tx} &\implies \texttt{x/} &\qquad \texttt{Ex} &\implies \texttt{x)} &\qquad &\implies \texttt{La} &\qquad &\implies \texttt{0D} \\
\texttt{xT} &\implies \texttt{-x} &\qquad \texttt{xF} &\implies \texttt{/x} &\qquad &\implies \texttt{F)} &\qquad &\implies \texttt{bL} &\qquad &\implies \texttt{D0} \\
\texttt{xF} &\implies \texttt{xT} &\qquad \texttt{xV} &\implies \texttt{xF} &\qquad \texttt{xL} &\implies \texttt{xV} &\qquad &\implies \texttt{Lb} &\qquad &\implies \texttt{1D} \\
\texttt{Fx} &\implies \texttt{Tx} &\qquad \texttt{Vx} &\implies \texttt{Fx} &\qquad \texttt{Lx} &\implies \texttt{Vx} &\qquad &\implies \texttt{cL} &\qquad &\implies \texttt{D1}
\end{alignedat} \tag{35}$$
where `\texttt{x}` and `\texttt{y}` run through the eleven terminal symbols $\{\texttt{+}, \dots, \texttt{1}\}$. This schematic specification gives us a total of $24 \times 11 + 3 \times 11 \times 11 + 13 \times 1 = 640$ definite
<!-- [Vol. 4A | Book Page 59 | PDF Page 76] -->
<a id="page-59"></a>

Horn clauses, which we could write out formally as
$$(\overline{\texttt{+T}} \lor \texttt{+E}) \land (\overline{\texttt{-T}} \lor \texttt{-E}) \land \dots \land (\overline{\texttt{V+}} \lor \overline{\texttt{0L}} \lor \texttt{+0}) \land \dots \land (\texttt{D1})$$
if we prefer the cryptic notation of Boolean algebra to the $\implies$ convention of (35).

Why did we do this? Because *the core of all these clauses is the set of all propositions that are true in this particular grammar*. For example, one can verify that `\texttt{-E}` is true, hence the symbols `\texttt{(-}` can occur next to each other within an expression; but the symbol pairs `\texttt{++}` and `\texttt{*-}` cannot (see exercise 46).

Furthermore, we can find the core of any given set of definite Horn clauses without great difficulty. We just start out with the propositions that appear alone, on the right-hand side of $\implies$ when the left-hand side is empty; thirteen clauses of that kind appear in (35). And once we assert the truth of those propositions, we might find one or more clauses whose left-hand sides are now known to be true. Hence their right-hand sides also belong to the core, and we can keep going in the same way. The whole procedure is pretty much like letting water run downhill until it has found its proper level. In fact, when we choose appropriate data structures, this downhill process goes quite fast, requiring only $O(N + n)$ steps, when $N$ denotes the total length of the clauses and $n$ is the number of propositional variables. (We assume here that all clauses have been expanded out, not abbreviated in terms of parameters like `\texttt{x}` and `\texttt{y}` above. More sophisticated techniques of theorem proving are available to deal with parameterized clauses, but they are beyond the scope of our present discussion.)

**Algorithm C** (*Core computation for definite Horn clauses*). Given a set $P$ of propositional variables and a set $C$ of clauses, each having the form
$$u_1 \land \dots \land u_k \implies v \qquad\text{where } k \ge 0\text{ and }\{u_1, \dots, u_k, v\} \subseteq P, \tag{36}$$
this algorithm finds the set $Q \subseteq P$ of all propositional variables that are necessarily true whenever all of the clauses are true.

We use the following data structures for clauses $c$, propositions $p$, and hypotheses $h$, where a “hypothesis” is the appearance of a proposition on the left-hand side of a clause:
- `CONCLUSION(c)` is the proposition on the right of clause $c$;
- `COUNT(c)` is the number of hypotheses of $c$ not yet asserted;
- `TRUTH(p)` is $1$ if $p$ is known to be true, otherwise $0$;
- `LAST(p)` is the last hypothesis in which $p$ appears;
- `CLAUSE(h)` is the clause for which $h$ appears on the left;
- `PREV(h)` is the previous hypothesis containing the proposition of $h$.

We also maintain a stack $S_0, S_1, \dots, S_{s-1}$ of all propositions that are known to be true but not yet asserted.

- **C1.** [Initialize.] Set $\text{LAST}(p) \leftarrow \Lambda$ and $\text{TRUTH}(p) \leftarrow 0$ for each proposition $p$. Also set $s \leftarrow 0$, so that the stack is empty. Then for each clause $c$, having the form (36), set $\text{CONCLUSION}(c) \leftarrow v$ and $\text{COUNT}(c) \leftarrow k$. If $k = 0$ and

<!-- [Vol. 4A | Book Page 60 | PDF Page 77] -->
<a id="page-60"></a>

  $\text{TRUTH}(v) = 0$, set $\text{TRUTH}(v) \leftarrow 1$, $S_s \leftarrow v$, and $s \leftarrow s + 1$. Otherwise, for $1 \le j \le k$, create a hypothesis record $h$ and set $\text{CLAUSE}(h) \leftarrow c$, $\text{PREV}(h) \leftarrow \text{LAST}(u_j)$, $\text{LAST}(u_j) \leftarrow h$.
- **C2.** [Prepare to assert $p$.] Terminate the algorithm if $s = 0$; the desired core now consists of all propositions whose `TRUTH` has been set to $1$. Otherwise set $s \leftarrow s - 1$, $p \leftarrow S_s$, and $h \leftarrow \text{LAST}(p)$.
- **C3.** [Done with hypotheses?] If $h = \Lambda$, return to C2.
- **C4.** [Validate $h$.] Set $c \leftarrow \text{CLAUSE}(h)$ and $\text{COUNT}(c) \leftarrow \text{COUNT}(c) - 1$. If the new value of $\text{COUNT}(c)$ is still nonzero, go to step C6.
- **C5.** [Deduce $\text{CONCLUSION}(c)$.] Set $p \leftarrow \text{CONCLUSION}(c)$. If $\text{TRUTH}(p) = 0$, set $\text{TRUTH}(p) \leftarrow 1$, $S_s \leftarrow p$, $s \leftarrow s + 1$.
- **C6.** [Loop on $h$.] Set $h \leftarrow \text{PREV}(h)$ and return to C3. $\blacksquare$

Notice how smoothly the data structures work together, avoiding any need to search for a place to make progress in the calculation. Algorithm C is similar in many respects to Algorithm 2.2.3T (topological sorting), which was the first example of multilinked data structures that we discussed long ago in Chapter 2; in fact, we can regard Algorithm 2.2.3T as the special case of Algorithm C in which every proposition appears on the right-hand side of exactly one clause. (See exercise 47.)

Exercise 48 shows that a slight modification of Algorithm C solves the satisfiability problem for Horn clauses in general. Further discussion can be found in papers by W. F. Dowling and J. H. Gallier, *J. Logic Programming* **1** (1984), 267–284; M. G. Scutellà, *J. Logic Programming* **8** (1990), 265–273.

We turn now to Krom functions and the 2SAT problem. Again there’s a linear-time algorithm; but again, we can probably appreciate it best if we look first at a simplified-but-practical application. Let’s suppose that seven comedians have each agreed to do one-night standup gigs at two of five hotels during a three-day festival, but each of them is available for only two of those days because of other commitments:
$$\begin{aligned}
&\text{Tomlin should do Aladdin and Caesars on days 1 and 2;} \\
&\text{Unwin should do Bellagio and Excalibur on days 1 and 2;} \\
&\text{Vegas should do Desert and Excalibur on days 2 and 3;} \\
&\text{Williams should do Aladdin and Desert on days 1 and 3;} \\
&\text{Xie should do Caesars and Excalibur on days 1 and 3;} \\
&\text{Yankovic should do Bellagio and Desert on days 2 and 3;} \\
&\text{Zany should do Bellagio and Caesars on days 1 and 2.}
\end{aligned} \tag{37}$$
Is it possible to schedule them all without conflict?

To solve this problem, we can introduce seven Boolean variables $\{t, u, v, w, x, y, z\}$, where $t$ (for example) means that Tomlin does Aladdin on day 1 and Caesars on day 2 while $\bar{t}$ means that the days booked for those hotels occur in the opposite order. Then we can set up constraints to ensure that no two comedians

<!-- [Vol. 4A | Book Page 61 | PDF Page 78] -->
<a id="page-61"></a>

are booked in the same hotel on the same day:
$$\begin{alignedat}{4}
&\neg(t \land w) \text{ [A1]} &\qquad &\neg(y \land \bar{z}) \text{ [B2]} &\qquad &\neg(t \land z) \text{ [C2]} &\qquad &\neg(w \land y) \text{ [D3]} \\
&\neg(u \land z) \text{ [B1]} &\qquad &\neg(\bar{t} \land x) \text{ [C1]} &\qquad &\neg(v \land \bar{y}) \text{ [D2]} &\qquad &\neg(\bar{u} \land \bar{x}) \text{ [E1]} \\
&\neg(\bar{u} \land y) \text{ [B2]} &\qquad &\neg(\bar{t} \land \bar{z}) \text{ [C1]} &\qquad &\neg(\bar{v} \land w) \text{ [D3]} &\qquad &\neg(u \land \bar{v}) \text{ [E2]} \\
&\neg(\bar{u} \land \bar{z}) \text{ [B2]} &\qquad &\neg(x \land \bar{z}) \text{ [C1]} &\qquad &\neg(\bar{v} \land y) \text{ [D3]} &\qquad &\neg(v \land x) \text{ [E3]}
\end{alignedat} \tag{38}$$
Each of these constraints is, of course, a Krom clause; we must satisfy
$$\begin{aligned}
(\bar{t} \lor \bar{w}) &\land (\bar{u} \lor \bar{z}) \land (u \lor \bar{y}) \land (u \lor z) \land (\bar{y} \lor z) \land (t \lor \bar{x}) \land (t \lor z) \land (\bar{x} \lor z) \\
&\land (\bar{t} \lor \bar{z}) \land (\bar{v} \lor y) \land (v \lor \bar{w}) \land (v \lor \bar{y}) \land (\bar{w} \lor \bar{y}) \land (u \lor x) \land (\bar{u} \lor v) \land (\bar{v} \lor \bar{x}).
\end{aligned} \tag{39}$$
Furthermore, Krom clauses (like Horn clauses) can be written as implications:
$$\begin{aligned}
t \implies \bar{w}, \quad u \implies \bar{z}, \quad \bar{u} \implies \bar{y}, \quad \bar{u} \implies z, \quad y \implies z, \quad \bar{t} \implies \bar{x}, \quad \bar{t} \implies z, \quad x \implies z, \\
t \implies \bar{z}, \quad v \implies y, \quad \bar{v} \implies \bar{w}, \quad \bar{v} \implies \bar{y}, \quad w \implies \bar{y}, \quad \bar{u} \implies x, \quad u \implies v, \quad v \implies \bar{x}.
\end{aligned} \tag{40}$$
And every such implication also has an alternative, “contrapositive” form:
$$\begin{aligned}
w \implies \bar{t}, \quad z \implies \bar{u}, \quad y \implies u, \quad \bar{z} \implies u, \quad \bar{z} \implies \bar{y}, \quad x \implies t, \quad \bar{z} \implies t, \quad \bar{z} \implies \bar{x}, \\
z \implies \bar{t}, \quad \bar{y} \implies \bar{v}, \quad w \implies v, \quad y \implies v, \quad y \implies \bar{w}, \quad \bar{x} \implies u, \quad \bar{v} \implies \bar{u}, \quad x \implies \bar{v}.
\end{aligned} \tag{41}$$
But oops — alas — there is a vicious cycle,
$$u \underset{\text{[B1]}}{\implies} \bar{z} \underset{\text{[B2]}}{\implies} \bar{y} \underset{\text{[D2]}}{\implies} \bar{v} \underset{\text{[E2]}}{\implies} \bar{u} \underset{\text{[B2]}}{\implies} z \underset{\text{[C2]}}{\implies} \bar{t} \underset{\text{[C1]}}{\implies} \bar{x} \underset{\text{[E1]}}{\implies} u. \tag{42}$$
This cycle tells that $u$ and $\bar{u}$ must both have the same value; so there is no way to accommodate all of the conditions in (37). The festival organizers will have to renegotiate their agreement with at least one of the six comedians $\{t, u, v, x, y, z\}$, if a viable schedule is to be achieved. (See exercise 53.)

![Fig. 6. The digraph corresponding to all implications of (40) and (41) that do not involve either v or \bar{v}. Assigning appropriate values to the literals in each strong component will solve a binary scheduling problem that is an instance of 2SAT.](../../assets/vol4a/fig_07_06_2sat_digraph.png)

The organizers might, for instance, try to leave $v$ out of the picture temporarily. Then five of the sixteen constraints in (38) would go away and only $22$ of the implications from (40) and (41) would remain, leaving the directed graph illustrated in Fig. 6. This digraph does contain cycles, like $z \implies \bar{u} \implies x \implies z$ and $t \implies \bar{z} \implies t$; but no cycle contains both a variable and its complement. Indeed,

<!-- [Vol. 4A | Book Page 62 | PDF Page 79] -->
<a id="page-62"></a>

we can see from Fig. 6 that the values $tuwxyz = 110000$ do satisfy every clause of (39) that doesn’t involve $v$ or $\bar{v}$. These values give us a schedule that satisfies six of the seven original stipulations in (37), starting with (Tomlin, Unwin, Zany, Williams, Xie) at the (Aladdin, Bellagio, Caesars, Desert, Excalibur) on day 1.

In general, given any 2SAT problem with $m$ Krom clauses that involve $n$ Boolean variables, we can form a directed graph in the same way. There are $2n$ vertices $\{x_1, \bar{x}_1, \dots, x_n, \bar{x}_n\}$, one for each possible literal; and there are $2m$ arcs of the form $\bar{u} \to v$ and $\bar{v} \to u$, two for each clause $u \lor v$. Two literals $u$ and $v$ belong to the same *strong component* of this digraph if and only if there are oriented paths from $u$ to $v$ and from $v$ to $u$. For example, the six strong components of the digraph in Fig. 6 are indicated by dotted contours. All literals in a strong component must have the same Boolean value, in any solution to the corresponding 2SAT problem.

**Theorem K.** *A conjunctive normal form with two literals per clause is satisfiable if and only if no strong component of the associated digraph contains both a variable and its complement.*

*Proof.* [Melven Krom, *Zeitschrift für mathematische Logik und Grundlagen der Mathematik* **13** (1967), 15–20, Corollary 2.2.] If there are paths from $x$ to $\bar{x}$ and from $\bar{x}$ to $x$, the formula is certainly unsatisfiable.

Conversely, assume that no such paths exist. Any digraph has at least one strong component $S$ that is a “source,” having no incoming arcs from vertices in any other strong component. Moreover, our digraph always has an attractive antisymmetry, illustrated in Fig. 6: We have $u \to v$ if and only if $\bar{v} \to \bar{u}$. Therefore the complements of the literals in $S$ form another strong component $\overline{S} \ne S$ that is a “sink,” having no *outgoing* arcs to other strong components. Hence we can assign the value $0$ to all literals in $S$ and $1$ to all literals in $\overline{S}$, then remove them from the digraph and proceed in the same way until all literals have received a value. The resulting values satisfy $u \le v$ whenever $u \to v$ in the digraph; hence they satisfy $\bar{u} \lor v$ whenever $\bar{u} \lor v$ is a clause of the formula. $\blacksquare$

Theorem K leads immediately to an efficient solution of the 2SAT problem, thanks to an algorithm by R. E. Tarjan that finds strong components in linear time. [See *SICOMP* **1** (1972), 146–160; D. E. Knuth, *The Stanford GraphBase* (1994), 512–519.] We shall study Tarjan’s algorithm in detail in Section 7.4.1. Exercise 54 shows that the condition of Theorem K is readily checked whenever the algorithm detects a new strong component. Furthermore, the algorithm detects “sinks” first; thus, as a simple byproduct of Tarjan’s procedure, we can assign values that establish satisfiability by choosing the value $1$ for each literal in a strong component that occurs before its complement.

**Medians.** We’ve been focusing on Boolean binary operations like $x \lor y$ or $x \oplus y$. But there’s also a significant *ternary* operation $\langle xyz \rangle$, called the *median* of $x$, $y$, and $z$:
$$\langle xyz \rangle = (x \land y) \lor (y \land z) \lor (x \land z) = (x \lor y) \land (y \lor z) \land (x \lor z). \tag{43}$$

<!-- [Vol. 4A | Book Page 63 | PDF Page 80] -->
<a id="page-63"></a>

In fact, $\langle xyz \rangle$ is probably the most important ternary operation in the entire universe, because it has amazing properties that are continually being discovered and rediscovered.

In the first place, we can see easily that this formula for $\langle xyz \rangle$ describes the *majority* value of any three Boolean quantities $x$, $y$, and $z$: $\langle 000 \rangle = \langle 001 \rangle = 0$ and $\langle 011 \rangle = \langle 111 \rangle = 1$. We call $\langle xyz \rangle$ the “median” instead of the “majority” because, if $x$, $y$, and $z$ are arbitrary *real* numbers, and if the operations $\land$ and $\lor$ denote $\min$ and $\max$ in (43), then
$$\langle xyz \rangle = y \qquad\text{when } x \le y \le z. \tag{44}$$

Secondly, the basic binary operations $\land$ and $\lor$ are special cases of medians:
$$x \land y = \langle x0y \rangle; \qquad\qquad x \lor y = \langle x1y \rangle. \tag{45}$$
Thus *any* monotone Boolean function can be expressed entirely in terms of the ternary median operator and the constants $0$ and $1$. In fact, if we lived in a median-only world, we could let $\land$ stand for falsehood and $\lor$ for truth; then $x \land y = \langle x \land y \rangle$ and $x \lor y = \langle x \lor y \rangle$ would be perfectly natural expressions, and we could even use Polish notation like $\langle \land xy \rangle$ and $\langle \lor xy \rangle$ if we wanted to! The same idea applies to extended real numbers under the min-max interpretation of $\land$ and $\lor$, if we take medians with respect to the constants $\land = -\infty$ and $\lor = +\infty$.

A Boolean function $f(x_1, x_2, \dots, x_n)$ is called *self-dual* when it satisfies
$$\overline{f(x_1, x_2, \dots, x_n)} = f(\bar{x}_1, \bar{x}_2, \dots, \bar{x}_n). \tag{46}$$
We’ve noted that a Boolean function is monotone if and only if it can be expressed in terms of $\land$ and $\lor$; by De Morgan’s laws (11) and (12), a monotone formula is self-dual if and only if the symbols $\land$ and $\lor$ can be interchanged without changing the formula’s value. Thus the median operation defined in (43) is both monotone and self-dual. In fact, it is the simplest nontrivial function of that kind, since none of the binary operations in Table 1 are both monotone and self-dual except the projections $\mathsf{L}$ and $\mathsf{R}$.

Furthermore, *any* expression that has been formed entirely with the median operator, without using constants, is both monotone and self-dual. For example, the function $\langle w \langle xyz \rangle \langle w \langle uvw \rangle x \rangle \rangle$ is self-dual because
$$\begin{aligned}
\overline{\langle w \langle xyz \rangle \langle w \langle uvw \rangle x \rangle \rangle} &= \langle \bar{w} \overline{\langle xyz \rangle} \overline{\langle w \langle uvw \rangle x \rangle} \rangle \\
&= \langle \bar{w} \langle \bar{x}\bar{y}\bar{z} \rangle \langle \bar{w} \overline{\langle uvw \rangle} \bar{x} \rangle \rangle = \langle \bar{w} \langle \bar{x}\bar{y}\bar{z} \rangle \langle \bar{w} \langle \bar{u}\bar{v}\bar{w} \rangle \bar{x} \rangle \rangle.
\end{aligned}$$
Emil Post, while working on his Ph.D. thesis (Columbia University, 1920), proved that the converse statement is also true:

**Theorem P.** *Every monotone, self-dual Boolean function $f(x_1, \dots, x_n)$ can be expressed entirely in terms of the median operation $\langle xyz \rangle$.*

<!-- [Vol. 4A | Book Page 64 | PDF Page 81] -->
<a id="page-64"></a>

*Proof.* [*Annals of Mathematics Studies* **5** (1941), 74–75.] Observe first that
$$\begin{aligned}
\langle x_1 y \langle x_2 y \dots y \langle x_{s-1} y x_s \rangle \dots \rangle \rangle \\
= \bigl((x_1 \lor x_2 \lor \dots \lor x_{s-1} \lor x_s) \land y\bigr) \lor (x_1 \land x_2 \land \dots \land x_{s-1} \land x_s);
\end{aligned} \tag{47}$$
this formula for repeated medianing is easily proved by induction on $s$.

Now suppose $f(x_1, \dots, x_n)$ is monotone, self-dual, and has the disjunctive prime form
$$f(x_1, \dots, x_n) = t_1 \lor \dots \lor t_m, \qquad t_j = x_{j1} \land \dots \land x_{js_j},$$
where no prime implicant $t_j$ is contained in another (Corollary Q). Any two prime implicants must have at least one variable in common. For if we had, say, $t_1 = x \land y$ and $t_2 = u \land v \land w$, the value of $f$ would be $1$ when $x = y = 1$ and $u = v = w = 0$, as well as when $x = y = 0$ and $u = v = w = 1$, contradicting self-duality. Therefore if any $t_j$ consists of a single variable $x$, it must be the only prime implicant — in which case $f$ is the trivial function $f(x_1, \dots, x_n) = x = \langle xxx \rangle$.

Define the functions $g_0, g_1, \dots, g_m$ by composing medians as follows:
$$\begin{aligned}
g_0(x_1, \dots, x_n) &= x_1; \\
g_j(x_1, \dots, x_n) &= h(x_{j1}, \dots, x_{js_j}; g_{j-1}(x_1, \dots, x_n)), \quad\text{for } 1 \le j \le m;
\end{aligned} \tag{48}$$
here $h(x_1, \dots, x_s; y)$ denotes the function on the top line of (47). By induction on $j$, we can prove from (47) and (48) that $g_j(x_1, \dots, x_n) = 1$ whenever we have $t_1 \lor \dots \lor t_j = 1$, because $(x_{j1} \lor \dots \lor x_{js_j}) \land t_k = t_k$ when $k < j$.

Finally, $f(x_1, \dots, x_n)$ must equal $g_m(x_1, \dots, x_n)$, because both functions are monotone and self-dual, and we have shown that $f(x_1, \dots, x_n) \le g_m(x_1, \dots, x_n)$ for all combinations of $0$s and $1$s. This inequality suffices to prove equality, because a self-dual function equals $1$ in exactly half of the $2^n$ possible cases. $\blacksquare$

One consequence of Theorem P is that we can express the median of five elements via medians of three, because the median of any odd number of Boolean variables is obviously a monotone and self-dual Boolean function. Let’s write $\langle x_1\dots x_{2k-1} \rangle$ for such a median. Then the disjunctive prime form of $\langle vwxyz \rangle$ is
$$\begin{aligned}
(v \land w \land x) &\lor (v \land w \land y) \lor (v \land w \land z) \lor (v \land x \land y) \lor (v \land x \land z) \\
&\lor (v \land y \land z) \lor (w \land x \land y) \lor (w \land x \land z) \lor (w \land y \land z) \lor (x \land y \land z);
\end{aligned}$$
so the construction in the proof of Theorem P expresses $\langle vwxyz \rangle$ as a huge formula $g_{10}(v, w, x, y, z)$ involving $2{,}046$ median-of-$3$ operations. Of course this expression isn’t the shortest possible one; we actually have
$$\langle vwxyz \rangle = \bigl\langle v \langle xyz \rangle \langle wx \langle wyz \rangle \rangle \bigr\rangle. \tag{49}$$
[See H. S. Miiller and R. O. Winder, *IRE Transactions* **EC-11** (1962), 89–90.]

**\*Median algebras and median graphs.** We noted earlier that the ternary operation $\langle xyz \rangle$ is useful when $x$, $y$, and $z$ belong to any ordered set like the real numbers, when $\land$ and $\lor$ are regarded as the operators $\min$ and $\max$. In fact, the operation $\langle xyz \rangle$ also plays a useful role in far more general circumstances.
<!-- [Vol. 4A | Book Page 65 | PDF Page 82] -->
<a id="page-65"></a>

A *median algebra* is any set $M$ on which a ternary operation $\langle xyz \rangle$ is defined that takes elements of $M$ into elements of $M$ and obeys the following three axioms:
$$\begin{aligned}
\langle xxy \rangle &= x \quad\text{(majority law)}; \tag{50} \\
\langle xyz \rangle &= \langle xzy \rangle = \langle yxz \rangle = \langle yzx \rangle = \langle zxy \rangle = \langle zyx \rangle \quad\text{(commutative law)}; \tag{51} \\
\langle xw \langle ywz \rangle \rangle &= \langle \langle xwy \rangle wz \rangle \quad\text{(associative law)}. \tag{52}
\end{aligned}$$
In the Boolean case, for example, the associative law (52) holds for $w = 0$ and $w = 1$ because $\land$ and $\lor$ are associative. Exercises 75 and 76 prove that these three axioms imply also a *distributive law* for medians, which has both a short form
$$\bigl\langle \langle xyz \rangle uv \bigr\rangle = \bigl\langle x \langle yuv \rangle \langle zuv \rangle \bigr\rangle \tag{53}$$
and a more symmetrical long form
$$\bigl\langle \langle xyz \rangle uv \bigr\rangle = \bigl\langle \langle xuv \rangle \langle yuv \rangle \langle zuv \rangle \bigr\rangle. \tag{54}$$
No simple proof of this fact is known, but we can at least verify the special case of (53) and (54) when $y = u$ and $z = v$: We have
$$\bigl\langle \langle xyz \rangle yz \bigr\rangle = \langle xyz \rangle \tag{55}$$
because both sides equal $\langle xy \langle zyz \rangle \rangle$. In fact, the associative law (52) is just the special case $y = u$ of (53). And with (55) and (52) we can also verify the case $x = u$: $\langle \langle uyz \rangle uv \rangle = \langle vu \langle yuz \rangle \rangle = \langle \langle vuy \rangle uz \rangle = \langle \langle yuv \rangle uz \rangle = \langle \langle \langle yuv \rangle uv \rangle uz \rangle = \langle \langle yuv \rangle u \langle vuz \rangle \rangle = \langle u \langle yuv \rangle \langle zuv \rangle \rangle$.

An *ideal* in a median algebra $M$ is a set $C \subseteq M$ for which we have
$$\langle xyz \rangle \in C \qquad\text{whenever } x \in C,\ y \in C,\text{ and } z \in M. \tag{56}$$
If $u$ and $v$ are any elements of $M$, the *interval* $[u\,..\,v]$ is defined as follows:
$$[u\,..\,v] = \bigl\{\, \langle xuv \rangle \bigm| x \in M \,\bigr\}. \tag{57}$$
We say that “$x$ is between $u$ and $v$” if and only if $x \in [u\,..\,v]$. According to these definitions, $u$ and $v$ themselves always belong to the interval $[u\,..\,v]$.

**Lemma M.** *Every interval $[u\,..\,v]$ is an ideal, and $x \in [u\,..\,v] \iff x = \langle uxv \rangle$.*

*Proof.* Let $\langle xuv \rangle$ and $\langle yuv \rangle$ be arbitrary elements of $[u\,..\,v]$. Then
$$\bigl\langle \langle xuv \rangle \langle yuv \rangle z \bigr\rangle = \bigl\langle \langle xyz \rangle uv \bigr\rangle \in [u\,..\,v]$$
for all $z \in M$, by (51) and (53), so $[u\,..\,v]$ is an ideal. Furthermore every element $\langle xuv \rangle \in [u\,..\,v]$ satisfies $\langle xuv \rangle = \langle u \langle xuv \rangle v \rangle$ by (51) and (55). $\blacksquare$

Our intervals $[u\,..\,v]$ have nice properties, because of the median laws:
$$\begin{aligned}
v \in [u\,..\,u] &\implies u = v; \tag{58} \\
x \in [u\,..\,v]\text{ and }y \in [u\,..\,x] &\implies y \in [u\,..\,v]; \tag{59} \\
x \in [u\,..\,v]\text{ and }y \in [u\,..\,z]\text{ and }y \in [v\,..\,z] &\implies y \in [x\,..\,z]. \tag{60}
\end{aligned}$$
Equivalently, $[u\,..\,u] = \{u\}$; if $x \in [u\,..\,v]$ then $[u\,..\,x] \subseteq [u\,..\,v]$; and $x \in [u\,..\,v]$ also implies that $[u\,..\,z] \cap [v\,..\,z] \subseteq [x\,..\,z]$ for all $z$. (See exercise 72.)

<!-- [Vol. 4A | Book Page 66 | PDF Page 83] -->
<a id="page-66"></a>

Now let’s define a graph on the vertex set $M$, with the following edges:
$$u \mathrel{\text{---}} v \quad\iff\quad u \ne v\text{ and }\langle xuv \rangle \in \{u, v\}\text{ for all } x \in M. \tag{61}$$
In other words, $u$ and $v$ are adjacent if and only if the interval $[u\,..\,v]$ consists of just the two points $u$ and $v$.

**Theorem G.** *If $M$ is any finite median algebra, the graph defined by (61) is connected. Moreover, vertex $x$ belongs to the interval $[u\,..\,v]$ if and only if $x$ lies on a shortest path from $u$ to $v$.*

*Proof.* If $M$ isn’t connected, choose $u$ and $v$ so that there is no path from $u$ to $v$ and the interval $[u\,..\,v]$ has as few elements as possible. Let $x \in [u\,..\,v]$ be distinct from $u$ and $v$. Then $\langle xuv \rangle = x \ne v$, so $v \notin [u\,..\,x]$; similarly $u \notin [x\,..\,v]$. But $[u\,..\,x]$ and $[x\,..\,v]$ are contained in $[u\,..\,v]$, by (59). So they are smaller intervals, and there must be a path from $u$ to $x$ and from $x$ to $v$. Contradiction.

The other half of the theorem is proved in exercise 73. $\blacksquare$

Our definition of intervals implies that $\langle xyz \rangle \in [x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$, because $\langle xyz \rangle = \langle \langle xyz \rangle xy \rangle = \langle \langle xyz \rangle xz \rangle = \langle \langle xyz \rangle yz \rangle$ by (55). Conversely, if $w \in [x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$, exercise 74 proves that $w = \langle xyz \rangle$. In other words, *the intersection $[x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$ always contains exactly one point*, whenever $x$, $y$, and $z$ are points of $M$.

Figure 7 illustrates this principle in a $4 \times 4 \times 4$ cube, where each point $x$ has coordinates $(x_1, x_2, x_3)$ with $0 \le x_1, x_2, x_3 < 4$. The vertices of this cube form a median algebra because $\langle xyz \rangle = \bigl(\langle x_1y_1z_1 \rangle, \langle x_2y_2z_2 \rangle, \langle x_3y_3z_3 \rangle\bigr)$; furthermore, the edges of the graph in Fig. 7 are those defined in (61), running between vertices whose coordinates agree except that one coordinate changes by $\pm 1$. Three typical intervals $[x\,..\,y]$, $[x\,..\,z]$, and $[y\,..\,z]$ are shown; the only point common to all three intervals is the vertex $\langle xyz \rangle = (2, 2, 1)$.

![Fig. 7. Intervals between the vertices x = (0, 2, 1), y = (3, 3, 3), and z = (2, 0, 0) in a 4 x 4 x 4 cube.](../../assets/vol4a/fig_07_07_intervals_4x4x4_cube.png)

<!-- [Vol. 4A | Book Page 67 | PDF Page 84] -->
<a id="page-67"></a>

So far we’ve started with a median algebra and used it to define a graph with certain properties. But we can also start with a graph that has those properties and use it to define a median algebra. If $u$ and $v$ are vertices of *any* graph, let us define the interval $[u\,..\,v]$ to be the set of all points on shortest paths between $u$ and $v$. A finite graph is said to be a *median graph* if exactly one vertex lies in the intersection $[x\,..\,y] \cap [x\,..\,z] \cap [y\,..\,z]$ of the three intervals that tie any three given vertices $x$, $y$, and $z$ together; and we denote that vertex by $\langle xyz \rangle$. Exercise 75 proves that the resulting ternary operation satisfies the median axioms.

Many important graphs turn out to be median graphs according to this definition. For example, any free tree is easily seen to be a median graph; and a graph like the $n_1 \times n_2 \times \dots \times n_m$ hyperrectangle provides another simple example. Cartesian products of arbitrary median graphs also satisfy the required condition.

**\*Median labels.** If $u$ and $v$ are any elements of a median algebra, the mapping $f(x)$ that takes $x \mapsto \langle xuv \rangle$ is a *homomorphism*; that is, it satisfies
$$f\bigl(\langle xyz \rangle\bigr) = \bigl\langle f(x)f(y)f(z) \bigr\rangle, \tag{62}$$
because of the long distributive law (54). This function $\langle xuv \rangle$ “projects” any given point $x$ into the interval $[u\,..\,v]$, by (57). And it is particularly interesting in the case when $u \mathrel{\text{---}} v$ is an edge of the corresponding graph, because $f(x)$ is then two-valued, essentially a Boolean mapping.

For example, consider the typical free tree shown below, with eight vertices and seven edges. We can project each vertex $x$ onto each of the edge intervals $[u\,..\,v]$ by deciding whether $x$ is closer to $u$ or to $v$:

![Equation (63): Free tree and edge interval projections](../../assets/vol4a/fig_07_1_1_eq63_tree_labels.png)

$$\begin{array}{r@{\;\mapsto\;}ccccccc@{\qquad}l}
\multicolumn{1}{r}{} & ac & bc & cd & de & ef & eg & dh & \\
a & a & c & c & d & e & e & d & 0000000 \\
b & c & b & c & d & e & e & d & 1100000 \\
c & c & c & c & d & e & e & d & 1000000 \\
d & c & c & d & d & e & e & d & 1010000 \\
e & c & c & d & e & e & e & d & 1011000 \\
f & c & c & d & e & f & e & d & 1011100 \\
g & c & c & d & e & e & g & d & 1011010 \\
h & c & c & d & d & e & e & h & 1010001
\end{array} \tag{63}$$

On the right we’ve reduced the projections to $0$s and $1$s, arbitrarily deciding that $a \mapsto 0000000$. The resulting bit strings are called *labels* of the vertices, and we write, for example, $l(b) = 1100000$. Since each projection is a homomorphism, we can calculate the median of any three points by simply taking Boolean medians in each component of their labels. For example, to compute $\langle bgh \rangle$ we find the bitwise median of $l(b) = 1100000$, $l(g) = 1011010$, and $l(h) = 1010001$, namely $1010000 = l(d)$.

When we project onto all the edges of a median graph, we might find that two columns of the binary labels are identical. This situation cannot occur with a free tree, but let’s consider what would happen if the edge $g \mathrel{\text{---}} h$ were added to the tree in (63): The resulting graph would still be a median graph, but the

<!-- [Vol. 4A | Book Page 68 | PDF Page 85] -->
<a id="page-68"></a>

columns for $eg$ and $dh$ would become identical (except with $e \leftrightarrow d$ and $g \leftrightarrow h$). Furthermore, the new column for $gh$ would turn out to be equivalent to the column for $de$. Redundant components should be omitted from the labels in such cases; therefore the vertices of the augmented graph would have six-bit labels, like $l(g) = 101101$ and $l(h) = 101001$, instead of seven-bit labels.

The elements of any median algebra can always be represented by labels in this way. Therefore *any identity that holds in the Boolean case will be true in all median algebras*. This “zero-one principle” makes it possible to test whether any two given expressions built from the ternary operation $\langle xyz \rangle$ can be shown to be equal as a consequence of axioms (50), (51), and (52) — although we do have to check $2^{n-1} - 1$ cases when we test $n$-variable expressions by this method.

For example, the associative law $\langle xw \langle ywz \rangle \rangle = \langle \langle xwy \rangle wz \rangle$ suggests that there should be a symmetrical interpretation of both sides that does not involve nested brackets. And indeed, there is such a formula:
$$\bigl\langle xw \langle ywz \rangle \bigr\rangle = \bigl\langle \langle xwy \rangle wz \bigr\rangle = \langle xwywz \rangle, \tag{64}$$
where $\langle xwywz \rangle$ denotes the median of the five-element multiset $\{x, w, y, w, z\} = \{w, w, x, y, z\}$. We can prove this formula by using the zero-one principle, noting also that median is the same thing as majority in the Boolean case. In a similar way we can prove (49), and we can show that the function used by Post in (47) can be simplified to
$$\bigl\langle x_1 y \langle x_2 y \dots y \langle x_{s-1} y x_s \rangle \dots \rangle \bigr\rangle = \langle x_1 y x_2 y \dots y x_{s-1} y x_s \rangle; \tag{65}$$
it’s a median of $2s - 1$ quantities, where nearly half of them are equal to $y$.

A set $C$ of vertices in a graph is called *convex* if $[u\,..\,v] \subseteq C$ whenever $u \in C$ and $v \in C$. In other words, whenever the endpoints of a shortest path belong to $C$, all vertices of that path must also be present in $C$. (A convex set is therefore identical to what we called an “ideal,” a few pages ago; now our language has become geometric instead of algebraic.) The *convex hull* of $\{v_1, \dots, v_m\}$ is defined to be the smallest convex set that contains each of the vertices $v_1, \dots, v_m$. Our theoretical results above have shown that every interval $[u\,..\,v]$ is convex; hence $[u\,..\,v]$ is the convex hull of the two-point set $\{u, v\}$. But in fact much more is true:

**Theorem C.** *The convex hull of $\{v_1, v_2, \dots, v_m\}$ in a median graph is the set of all points*
$$C = \bigl\{\, \langle v_1 x v_2 x \dots x v_m \rangle \bigm| x \in M \,\bigr\}. \tag{66}$$
*Furthermore, $x$ is in $C$ if and only if $x = \langle v_1 x v_2 x \dots x v_m \rangle$.*

*Proof.* Clearly $v_j \in C$ for $1 \le j \le m$. Every point of $C$ must belong to the convex hull, because the point $x' = \langle v_2 x \dots x v_m \rangle$ is in the hull (by induction on $m$), and because $\langle v_1 x \dots x v_m \rangle \in [v_1\,..\,x']$. The zero-one principle proves that
$$\bigl\langle x \langle v_1 y v_2 y \dots y v_m \rangle \langle v_1 z v_2 z \dots z v_m \rangle \bigr\rangle = \bigl\langle v_1 \langle xyz \rangle v_2 \langle xyz \rangle \dots \langle xyz \rangle v_m \bigr\rangle; \tag{67}$$
hence $C$ is convex. Setting $x = y$ in this formula proves that $\langle v_1 x v_2 x \dots x v_m \rangle$ is the closest point of $C$ to $x$, and that $\langle v_1 x v_2 x \dots x v_m \rangle \in [x\,..\,z]$ for all $z \in C$. $\blacksquare$

<!-- [Vol. 4A | Book Page 69 | PDF Page 86] -->
<a id="page-69"></a>

**Corollary C.** *Let the label of $v_j$ be $v_{j1}\dots v_{jt}$ for $1 \le j \le m$. Then the convex hull of $\{v_1, \dots, v_m\}$ is the set of all $x \in M$ whose label $x_1\dots x_t$ satisfies $x_j = c_j$ whenever $v_{1j} = v_{2j} = \dots = v_{mj} = c_j$.* $\blacksquare$

For example, the convex hull of $\{c, g, h\}$ in (63) consists of all elements whose label matches the pattern $10{*}{*}0{*}{*}$, namely $\{c, d, e, g, h\}$.

When a median graph contains a $4$-cycle $u \mathrel{\text{---}} x \mathrel{\text{---}} v \mathrel{\text{---}} y \mathrel{\text{---}} u$, the edges $u \mathrel{\text{---}} x$ and $v \mathrel{\text{---}} y$ are equivalent, in the sense that projection onto $[u\,..\,x]$ and projection onto $[v\,..\,y]$ both yield the same label coordinates. The reason is that, for any $z$ with $\langle zux \rangle = u$, we have
$$\begin{aligned}
y = \langle uvy \rangle &= \bigl\langle \langle zux \rangle vy \bigr\rangle \\
&= \bigl\langle \langle zvy \rangle \langle uvy \rangle \langle xvy \rangle \bigr\rangle \\
&= \bigl\langle \langle zvy \rangle yv \bigr\rangle,
\end{aligned}$$
hence $\langle zvy \rangle = y$; similarly $\langle zux \rangle = x$ implies $\langle zvy \rangle = v$. The edges $x \mathrel{\text{---}} v$ and $y \mathrel{\text{---}} u$ are equivalent for the same reasons. Exercise 77 shows, among other things, that two edges yield equivalent projections if and only if they can be proved equivalent by a chain of equivalences obtained from $4$-cycles in this way. Therefore the number of bits in each vertex label is the number of equivalence classes of edges induced by the $4$-cycles; and it follows that the reduced labels for vertices are uniquely determined, once we specify a vertex whose label is $00\dots 0$.

A nice way to find the vertex labels of any median graph was discovered by P. K. Jha and G. Slutzki [*Ars Combin.* **34** (1992), 75–92] and improved by J. Hagauer, W. Imrich, and S. Klavžar [*Theor. Comp. Sci.* **215** (1999), 123–136]:

**Algorithm H** (*Median labels*). Given a median graph $G$ and a source vertex $a$, this algorithm determines the equivalence classes defined by the $4$-cycles of $G$, and computes the labels $l(v) = v_1\dots v_t$ of each vertex, where $t$ is the number of classes and $l(a) = 0\dots 0$.

- **H1.** [Initialize.] Preprocess $G$ by visiting all vertices in order of their distance from $a$. For each edge $u \mathrel{\text{---}} v$, we say that $u$ is an *early neighbor* of $v$ if $a$ is closer to $u$ than to $v$, otherwise $u$ is a *late neighbor*; in other words, the early neighbors of $v$ will already have been visited when $v$ is encountered, but the late neighbors will still be awaiting their turn. Rearrange all adjacency lists so that early neighbors are listed first. Place each edge initially in its own equivalence class; a “union-find algorithm” like Algorithm 2.3.3E will be used to merge classes when the algorithm learns that they’re equivalent.
- **H2.** [Call the subroutine.] Set $j \leftarrow 0$ and invoke Subroutine I with parameter $a$. (Subroutine I appears below. The global variable $j$ will be used to create a master list of edges $r_j \mathrel{\text{---}} s_j$ for $1 \le j < n$, where $n$ is the total number of vertices; there will be one entry with $s_j = v$, for each vertex $v \ne a$.)
- **H3.** [Assign the labels.] Number the equivalence classes from $1$ to $t$. Then set $l(a)$ to the $t$-bit string $0\dots 0$. For $j = 1, 2, \dots, n - 1$ (in this order), set $l(s_j)$ to $l(r_j)$ with bit $k$ changed from $0$ to $1$, where $k$ is the equivalence class of edge $r_j \mathrel{\text{---}} s_j$. $\blacksquare$

<!-- [Vol. 4A | Book Page 70 | PDF Page 87] -->
<a id="page-70"></a>

**Subroutine I** (*Process descendants of $r$*). This recursive subroutine, with parameter $r$ and global variable $j$, does the main work of Algorithm H on the graph of all vertices currently reachable from vertex $r$. In the course of processing, all such vertices will be recorded on the master list, except $r$ itself, and all edges between them will be removed from the current graph. Each vertex has four fields called its `LINK`, `MARK`, `RANK`, and `MATE`, initially null.

- **I1.** [Loop over $s$.] Choose a vertex $s$ with $r \mathrel{\text{---}} s$. If there is no such vertex, return from the subroutine.
- **I2.** [Record the edge.] Set $j \leftarrow j + 1$, $r_j \leftarrow r$, and $s_j \leftarrow s$.
- **I3.** [Begin breadth-first search.] (Now we want to find and delete all edges of the current graph that are equivalent to $r \mathrel{\text{---}} s$.) Set $\text{MARK}(s) \leftarrow s$, $\text{RANK}(s) \leftarrow 1$, $\text{LINK}(s) \leftarrow \Lambda$, and $v \leftarrow q \leftarrow s$.
- **I4.** [Find the mate of $v$.] Find the early neighbor $u$ of $v$ for which $\text{MARK}(u) \ne s$. (There will be exactly one such vertex $u$. Recall that early neighbors have been placed first, in step H1.) Set $\text{MATE}(v) \leftarrow u$.
- **I5.** [Delete $u \mathrel{\text{---}} v$.] Make the edges $u \mathrel{\text{---}} v$ and $r \mathrel{\text{---}} s$ equivalent by merging their equivalence classes. Remove $u$ and $v$ from each other’s adjacency lists.
- **I6.** [Classify the neighbors of $v$.] For each early neighbor $u$ of $v$, do step I7; for each late neighbor $u$ of $v$, do step I8. Then go to step I9.
- **I7.** [Note a possible equivalence.] If $\text{MARK}(u) = s$ and $\text{RANK}(u) = 1$, make the edge $u \mathrel{\text{---}} v$ equivalent to the edge $\text{MATE}(u) \mathrel{\text{---}} \text{MATE}(v)$. Return to I6.
- **I8.** [Rank $u$.] If $\text{MARK}(u) = s$ and $\text{RANK}(u) = 1$, return to I6. Otherwise set $\text{MARK}(u) \leftarrow s$ and $\text{RANK}(u) \leftarrow 2$. Set $w$ to the first neighbor of $u$ (it will be early). If $w = v$, reset $w$ to $u$’s second early neighbor; but return to I6 if $u$ has only one early neighbor. If $\text{MARK}(w) \ne s$ or $\text{RANK}(w) \ne 2$, set $\text{RANK}(u) \leftarrow 1$, $\text{LINK}(u) \leftarrow \Lambda$, $\text{LINK}(q) \leftarrow u$, and $q \leftarrow u$. Return to I6.
- **I9.** [Continue breadth-first search.] Set $v \leftarrow \text{LINK}(v)$. Return to I4 if $v \ne \Lambda$.
- **I10.** [Process subgraph $s$.] Call Subroutine I recursively with parameter $s$. Then return to I1. $\blacksquare$

This algorithm and subroutine have been described in terms of relatively high-level data structures; further details are left to the reader. For example, adjacency lists should be doubly linked, so that edges can readily be deleted in step I5. Any convenient method for merging equivalence classes can be used in that step.

Exercise 77 explains the theory that makes this algorithm work, and exercise 78 proves that each vertex is encountered at most $\lg n$ times in step I4. Furthermore, exercise 79 shows that a median graph has at most $O(n \log n)$ edges. Therefore the total running time of Algorithm H is $O\bigl(n(\log n)^2\bigr)$, except perhaps for the bit-setting in step H3.

The reader may wish to play through Algorithm H by hand on the median graph in Table 2, whose vertices represent the twelve monotone self-dual Boolean functions of four variables $\{w, x, y, z\}$. All such functions that actually involve all four variables can be expressed as a median of five things, like (64). With
<!-- [Vol. 4A | Book Page 71 | PDF Page 88] -->
<a id="page-71"></a>

**Table 2**
LABELS FOR THE FREE MEDIAN ALGEBRA ON FOUR GENERATORS

![Table 2: Labels for the free median algebra on four generators](../../assets/vol4a/fig_07_1_1_table2_median_graph.png)

| $j$ | $r_j$ | $s_j$ | $l(s_j)$ |
| :---: | :---: | :---: | :---: |
| | | $w$ | $0000000$ |
| $1$ | $w$ | $\langle wwxyz \rangle$ | $0000001$ |
| $2$ | $\langle wwxyz \rangle$ | $\langle wyz \rangle$ | $0010001$ |
| $3$ | $\langle wyz \rangle$ | $\langle wxyzz \rangle$ | $0010101$ |
| $4$ | $\langle wxyzz \rangle$ | $\langle xyz \rangle$ | $0010111$ |
| $5$ | $\langle wxyzz \rangle$ | $z$ | $1010101$ |
| $6$ | $\langle wyz \rangle$ | $\langle wxyyz \rangle$ | $0010011$ |
| $7$ | $\langle wxyyz \rangle$ | $y$ | $0110011$ |
| $8$ | $\langle wwxyz \rangle$ | $\langle wxz \rangle$ | $0000101$ |
| $9$ | $\langle wxz \rangle$ | $\langle wxxyz \rangle$ | $0000111$ |
| $10$ | $\langle wxxyz \rangle$ | $x$ | $0001111$ |
| $11$ | $\langle wwxyz \rangle$ | $\langle wxy \rangle$ | $0000011$ |

starting vertex $a = w$, the algorithm computes the master list of edges $r_j \mathrel{\text{---}} s_j$ and the binary labels shown in the table. (The actual order of processing depends on the order in which vertices appear in adjacency lists. But the final labels will be the same under any ordering, except for permutations of the columns.)

Notice that the number of $1$-bits in each label $l(v)$ is the distance of $v$ from the starting vertex $a$. In fact, the uniqueness of labels tells us that *the distance between any two vertices is the number of bit positions in which their labels differ*, because we could have started at any particular vertex.

The special median graph in Table 2 could actually have been handled in a completely different way, without using Algorithm H at all, because the labels in this case are essentially the same as the *truth tables* of the corresponding functions. Here’s why: We can say that the simple functions $w$, $x$, $y$, $z$ have the respective truth tables $t(w) = 0000000011111111$, $t(x) = 0000111100001111$, $t(y) = 0011001100110011$, $t(z) = 0101010101010101$. Then the truth table of $\langle wwxyz \rangle$ is the bitwise majority function $\bigl\langle t(w)t(w)t(x)t(y)t(z) \bigr\rangle$, namely the string $0000000101111111$; and a similar computation gives the truth tables of all the other vertices.

The last half of any self-dual function’s truth table is the same as the first half, but complemented and reversed, so we can eliminate it. Furthermore the leftmost bit in each of our truth tables is always zero. We are left with the seven-bit labels shown in Table 2; and the uniqueness property guarantees that Algorithm H will produce the same result, except for possible permutation of columns, when it is presented with this particular graph.

This reasoning tells us that the edges of the graph in Table 2 correspond to pairs of functions whose truth tables are almost the same. We move between neighboring vertices by switching only two complementary bits of their truth tables. In fact, the degree of each vertex turns out to be exactly the number of prime implicants in the disjunctive prime form of the monotone self-dual function represented by that vertex (see exercises 70 and 84).

<!-- [Vol. 4A | Book Page 72 | PDF Page 89] -->
<a id="page-72"></a>

**\*Median sets.** A *median set* is a collection $X$ of binary vectors with the property that $\langle xyz \rangle \in X$ whenever $x \in X$, $y \in X$, and $z \in X$, where the medians are computed componentwise as we’ve done with median labels. Thomas Schaefer noticed in 1978 that median sets provide us with an attractive counterpoint to the characterization of Horn functions in Theorem H:

**Theorem S.** *The Boolean function $f(x_1, \dots, x_n)$ is expressible as a conjunction of Krom clauses if and only if*
$$\begin{aligned}
f(x_1, \dots, x_n) &= f(y_1, \dots, y_n) = f(z_1, \dots, z_n) = 1 \\
&\quad\text{implies}\quad f\bigl(\langle x_1y_1z_1 \rangle, \dots, \langle x_ny_nz_n \rangle\bigr) = 1
\end{aligned} \tag{68}$$
*for all Boolean values $x_j$, $y_j$, and $z_j$.*

*Proof.* [*STOC* **10** (1978), 216–226, Lemma 3.1B.] If we have $x_1 \lor x_2 = y_1 \lor y_2 = z_1 \lor z_2 = 1$, say, with $x_1 \le y_1 \le z_1$, then $\langle x_1y_1z_1 \rangle \lor \langle x_2y_2z_2 \rangle = y_1 \lor \langle x_2y_2z_2 \rangle = 1$, since $y_1 = 0$ implies that $x_2 = y_2 = 1$. Thus (68) is necessary.

Conversely, if (68) holds, let $u_1 \lor \dots \lor u_k$ be a prime clause of $f$, where each $u_j$ is a literal. Then, for $1 \le j \le k$, the clause $u_1 \lor \dots \lor u_{j-1} \lor u_{j+1} \lor \dots \lor u_k$ is not a clause of $f$; so there’s a vector $x^{(j)}$ with $f\bigl(x^{(j)}\bigr) = 1$ but with $u_i^{(j)} = 0$ for all $i \ne j$. If $k \ge 3$, the median $\bigl\langle x^{(1)}x^{(2)}x^{(3)} \bigr\rangle$ has $u_i = 0$ for $1 \le i \le k$; but that’s impossible, because $u_1 \lor \dots \lor u_k$ was supposedly a clause. Hence $k \le 2$. $\blacksquare$

Thus median sets are the same as “2SAT instances,” the sets of points that satisfy some formula $f$ in 2CNF.

A median set is said to be *reduced* if its vectors $x = x_1\dots x_t$ contain no redundant components. In other words, for each coordinate position $k$, a reduced median set has at least two vectors $x^{(k)}$ and $y^{(k)}$ with the property that $x_k^{(k)} = 0$ and $y_k^{(k)} = 1$ but $x_i^{(k)} = y_i^{(k)}$ for all $i \ne k$. We’ve seen that the labels of a median graph satisfy this condition; in fact, if coordinate $k$ corresponds to the edge $u \mathrel{\text{---}} v$ in the graph, we can let $x^{(k)}$ and $y^{(k)}$ be the labels of $u$ and $v$. Conversely, any reduced median set $X$ defines a median graph, with one vertex for each element of $X$ and with adjacency defined by all-but-one equality of coordinates. The median labels of these vertices must be identical to the original vectors in $X$, because we know that median labels are essentially unique.

Median labels and reduced median sets can also be characterized in yet another instructive way, which harks back to the networks of *comparator modules* that we studied in Section 5.3.4. We noted in that section that such networks are useful for “oblivious sorting” of numbers, and we noted in Theorem 5.3.4Z that a network of comparators will sort all $n!$ possible input permutations if and only if it correctly sorts all $2^n$ combinations of $0$s and $1$s. When a comparator module is attached to two horizontal lines, with inputs $x$ and $y$ entering from the left, it outputs the same two values on the right, but with $\min(x, y) = x \land y$ on the upper line and $\max(x, y) = x \lor y$ on the lower line. Let’s now extend the concept slightly by also allowing *inverter modules*, which change $0$ to $1$ and vice versa. Here, for example, is a comparator-inverter network (or CI-net, for

<!-- [Vol. 4A | Book Page 73 | PDF Page 90] -->
<a id="page-73"></a>

short), which transforms the binary value $0010$ into $0111$:

![Equation (69): Comparator-inverter network transforming 0010 into 0111](../../assets/vol4a/fig_07_1_1_eq69_ci_net.png)

$$\text{CI-net transforming } 0010 \mapsto 0001 \mapsto 0101 \mapsto 0111 \mapsto 0111 \mapsto 1000 \mapsto 0010 \mapsto 1110 \mapsto 0111 \tag{69}$$

(A single dot denotes an inverter.) Indeed, this network transforms
$$\begin{alignedat}{4}
0000 &\mapsto 0110; &\qquad 0100 &\mapsto 0111; &\qquad 1000 &\mapsto 0111; &\qquad 1100 &\mapsto 0110; \\
0001 &\mapsto 0111; &\qquad 0101 &\mapsto 1111; &\qquad 1001 &\mapsto 0101; &\qquad 1101 &\mapsto 0111; \\
0010 &\mapsto 0111; &\qquad 0110 &\mapsto 1111; &\qquad 1010 &\mapsto 0101; &\qquad 1110 &\mapsto 0111; \\
0011 &\mapsto 0110; &\qquad 0111 &\mapsto 0111; &\qquad 1011 &\mapsto 0111; &\qquad 1111 &\mapsto 0110.
\end{alignedat} \tag{70}$$
Suppose a CI-net transforms the bit string $x = x_1\dots x_t$ into the bit string $x'_1\dots x'_t = f(x)$. This function $f$, which maps the $t$-cube into itself, is in fact a *graph homomorphism*. In other words, we have $f(x) \mathrel{\text{---}} f(y)$ whenever $x \mathrel{\text{---}} y$ in the $t$-cube: Changing one bit of $x$ always causes exactly one bit of $f(x)$ to change, because every module in the network has this behavior. Moreover, CI-nets have a remarkable connection with median labels:

**Theorem F.** *Every set $X$ of $t$-bit median labels can be represented by a comparator-inverter network that computes a Boolean function $f(x)$ with the property that $f(x) \in X$ for all bit vectors $x_1\dots x_t$, and $f(x) = x$ for all $x \in X$.*

*Proof.* [Tomás Feder, *Memoirs Amer. Math. Soc.* **555** (1995), 1–223, Lemma 3.37; see also the Ph.D. thesis of D. H. Wiedemann (University of Waterloo, 1986).] Consider columns $i$ and $j$ of the median labels, where $1 \le i < j \le t$. Any such pair of columns contains at least three of the four possibilities $\{00, 01, 10, 11\}$, if we look through the entire set of labels, because median labels have no redundant columns. Let us write $\bar{\jmath} \to i$, $j \to i$, $i \to j$, or $i \to \bar{\jmath}$ if the value $00$, $01$, $10$, or $11$ (respectively) is missing from those two columns; we can also note the equivalent relations $\bar{\imath} \to j$, $\bar{\imath} \to \bar{\jmath}$, $\bar{\jmath} \to \bar{\imath}$, or $j \to \bar{\imath}$, respectively, which involve $\bar{\imath}$ instead of $i$. For example, the labels in Table 2 give us the relations
$$\begin{alignedat}{2}
1 &\to \bar{2}, 3, \bar{4}, 5, \bar{6}, 7 &\qquad 2, \bar{3}, 4, \bar{5}, 6, \bar{7} &\to \bar{1}; \\
2 &\to 3, \bar{4}, \bar{5}, 6, 7 &\qquad \bar{3}, 4, 5, \bar{6}, \bar{7} &\to \bar{2}; \\
3 &\to \bar{4}, 7 &\qquad 4, \bar{7} &\to \bar{3}; \\
4 &\to 5, 6, 7 &\qquad \bar{5}, \bar{6}, \bar{7} &\to \bar{4}; \\
5 &\to 7 &\qquad \bar{7} &\to \bar{5}; \\
6 &\to 7 &\qquad \bar{7} &\to \bar{6}.
\end{alignedat} \tag{71}$$
(There is no relation between $3$ and $5$ because all four possibilities occur in those columns. But we have $3 \to \bar{4}$ because $11$ doesn’t appear in columns $3$ and $4$. The vertices whose label has a $1$ in column $3$ are those closer to $\langle wyz \rangle$ than to $\langle wwxyz \rangle$ in Table 2; they form a convex set in which column $4$ of the labels is always $0$, because they are also closer to $\langle wxxyz \rangle$ than to $x$.)

These relations between the literals $\{1, \bar{1}, 2, \bar{2}, \dots, t, \bar{t}\}$ contain no cycles, so they can always be topologically sorted into an anti-symmetrical sequence

<!-- [Vol. 4A | Book Page 74 | PDF Page 91] -->
<a id="page-74"></a>

$u_1\,u_2\,\dots\,u_{2t}$ in which $u_j$ is the complement of $u_{2t+1-j}$. For example,
$$1\ \bar{7}\ 4\ 2\ \bar{3}\ \bar{5}\ \bar{6}\ 6\ 5\ 3\ \bar{2}\ \bar{4}\ 7\ \bar{1} \tag{72}$$
is one such way to sort the relations in (71) topologically.

Now we proceed to construct the network, by starting with $t$ empty lines and successively examining elements $u_k$ and $u_{k+d}$ in the topological sequence, for $d = 2t - 2, 2t - 3, \dots, 1$ (in this order), and for $k = 1, 2, \dots, t - \lceil d/2 \rceil$. If $u_k \le u_{k+d}$ is a relation between columns $i$ and $j$, where $i < j$, we append new modules to lines $i$ and $j$ of the network as follows:

![Equation (73): Comparator-inverter module clusters for relations between i and j](../../assets/vol4a/fig_07_1_1_eq73_ci_clusters.png)

$$\text{If } i \to j \qquad \text{If } i \to \bar{\jmath} \qquad \text{If } \bar{\imath} \to j \qquad \text{If } \bar{\imath} \to \bar{\jmath} \tag{73}$$

For example, from (71) and (72) we first enforce $1 \to 7$, then $1 \to \bar{4}$, then $1 \to \bar{2}$, then $\bar{7} \to \bar{4}$ (that is, $4 \to 7$), etc., obtaining the following network:

![Equation (74): Complete comparator-inverter network for the median labels of Table 2](../../assets/vol4a/fig_07_1_1_eq74_ci_network.png)

$$\text{CI-net enforcing the relations of (71) in the order specified by (72)} \tag{74}$$

(Go figure. No modules are contributed when, say, $u_k$ is $\bar{7}$ and $u_{k+d}$ is $3$, because the relation $\bar{3} \to 7$ does not appear in (71).)

Exercise 89 proves that each new cluster of modules (73) preserves all of the previous inequalities and enforces a new one. Therefore, if $x$ is any input vector, $f(x)$ satisfies all of the inequalities; so $f(x) \in X$ by Theorem S. Conversely, if $x \in X$, every cluster of modules in the network leaves $x$ unchanged. $\blacksquare$

**Corollary F.** *Suppose the median labels in Theorem F are closed under the operations of bitwise AND and OR, so that $x \,\&\, y \in X$ and $x \mid y \in X$ whenever $x \in X$ and $y \in X$. Then there is a permutation of coordinates under which the labels are representable by a network of comparator modules only.*

*Proof.* The bitwise AND of all labels is $0\dots 0$, and the bitwise OR is $1\dots 1$. So the only possible relations between columns are $i \to j$ and $j \to i$. By topologically sorting and renaming the columns, we can ensure that only $i \to j$ occurs when $i < j$; and in this case the construction in the proof never uses an inverter. $\blacksquare$

In general, if $G$ is any graph, a homomorphism $f$ that maps the vertices of $G$ onto a subset $X$ of those vertices is called a *retraction* if it satisfies $f(x) = x$ for all $x \in X$; and we call $X$ a *retract* of $G$ when such an $f$ exists. The importance of this concept in the theory of graphs was first pointed out by Pavol Hell [see *Lecture Notes in Math.* **406** (1974), 291–301]. One consequence, for example, is that the distance between vertices in $X$ — the number of edges on a shortest path — remains the same even if we restrict consideration to paths that lie entirely in $X$. (See exercise 93.)

Theorem F demonstrates that every $t$-dimensional set of median labels is a retract of the $t$-dimensional hypercube. Conversely, exercise 94 shows that hypercube retracts are always median graphs.

<!-- [Vol. 4A | Book Page 75 | PDF Page 92] -->
<a id="page-75"></a>

**Threshold functions.** A particularly appealing and important class of Boolean functions $f(x_1, x_2, \dots, x_n)$ arises when $f$ can be defined by the formula
$$f(x_1, x_2, \dots, x_n) = [w_1x_1 + w_2x_2 + \dots + w_nx_n \ge t], \tag{75}$$
where the constants $w_1, w_2, \dots, w_n$ are integer “weights” and $t$ is an integer “threshold” value. For example, threshold functions are important even when all the weights are unity: We have
$$\begin{aligned}
x_1 \land x_2 \land \dots \land x_n &= [x_1 + x_2 + \dots + x_n \ge n]; \tag{76} \\
x_1 \lor x_2 \lor \dots \lor x_n &= [x_1 + x_2 + \dots + x_n \ge 1]; \tag{77} \\
\text{and}\qquad \langle x_1 x_2 \dots x_{2t-1} \rangle &= [x_1 + x_2 + \dots + x_{2t-1} \ge t], \tag{78}
\end{aligned}$$
where $\langle x_1 x_2 \dots x_{2t-1} \rangle$ stands for the median (or majority) value of a multiset that consists of any odd number of Boolean values $\{x_1, x_2, \dots, x_{2t-1}\}$. In particular, the basic mappings $x \land y$, $x \lor y$, and $\langle xyz \rangle$ are all threshold functions, and so is
$$\bar{x} = [-x \ge 0]. \tag{79}$$

With more general weights we get many other functions of interest, such as
$$\bigl[2^{n-1}x_1 + 2^{n-2}x_2 + \dots + x_n \ge (t_1t_2\dots t_n)_2\bigr], \tag{80}$$
which is true if and only if the binary string $x_1x_2\dots x_n$ is lexicographically greater than or equal to a given binary string $t_1t_2\dots t_n$. Given a set of $n$ objects having sizes $w_1, w_2, \dots, w_n$, a subset of those objects will fit into a knapsack of size $t - 1$ if and only if $f(x_1, x_2, \dots, x_n) = 0$, where $x_j = 1$ represents the presence of object $j$ in the subset. Simple models of neurons, originally proposed by W. McCulloch and W. Pitts in *Bull. Math. Biophysics* **5** (1943), 115–133, have led to thousands of research papers about “neural networks” built from threshold functions.

We can get rid of any negative weight $w_j$ by setting $x_j \leftarrow \bar{x}_j$, $w_j \leftarrow -w_j$, and $t \leftarrow t + |w_j|$. Thus a general threshold function can be reduced to a positive threshold function in which all weights are nonnegative. Furthermore, any positive threshold function (75) can be expressed as a special case of the median/majority-of-odd function, because we have
$$\bigl\langle 0^a 1^b x_1^{w_1} x_2^{w_2} \dots x_n^{w_n} \bigr\rangle = [b + w_1x_1 + w_2x_2 + \dots + w_nx_n \ge b + t], \tag{81}$$
where $x^m$ stands for $m$ copies of $x$, and where $a$ and $b$ are defined by the rules
$$a = \max(0, 2t - 1 - w), \qquad b = \max(0, w + 1 - 2t), \qquad w = w_1 + w_2 + \dots + w_n. \tag{82}$$
For example, when all weights are $1$, we have
$$\langle 0^{n-1} x_1 \dots x_n \rangle = x_1 \land \dots \land x_n \quad\text{and}\quad \langle 1^{n-1} x_1 \dots x_n \rangle = x_1 \lor \dots \lor x_n; \tag{83}$$
we’ve already seen these formulas in (45) when $n = 2$. In general, either $a$ or $b$ is zero, and the left-hand side of (81) specifies a median of $2T - 1$ elements, where
$$T = b + t = \max(t, w_1 + w_2 + \dots + w_n + 1 - t). \tag{84}$$

<!-- [Vol. 4A | Book Page 76 | PDF Page 93] -->
<a id="page-76"></a>

There would be no point in letting both $a$ and $b$ be greater than zero, because the majority function clearly satisfies the cancellation law
$$\langle 0 1 x_1 x_2 \dots x_{2t-1} \rangle = \langle x_1 x_2 \dots x_{2t-1} \rangle. \tag{85}$$

One important consequence of (81) is that every positive threshold function comes from the pure majority function
$$g(x_0, x_1, x_2, \dots, x_n) = \bigl\langle x_0^{a+b} x_1^{w_1} x_2^{w_2} \dots x_n^{w_n} \bigr\rangle \tag{86}$$
by setting $x_0 = 0$ or $1$. In other words, we know all threshold functions of $n$ variables if and only if we know all of the distinct median-of-odd functions of $n + 1$ or fewer variables (containing no constants). Every pure majority function is monotone and self-dual; thus we’ve seen the pure majority functions of four variables $\{w, x, y, z\}$ in column $s_j$ of Table 2 on page 71, namely $\langle w \rangle$, $\langle wwxyz \rangle$, $\langle wyz \rangle$, $\langle wxyzz \rangle$, $\langle xyz \rangle$, $\langle z \rangle$, $\langle wxyyz \rangle$, $\langle y \rangle$, $\langle wxz \rangle$, $\langle wxxyz \rangle$, $\langle x \rangle$, $\langle wxy \rangle$. By setting $w = 0$ or $1$, we obtain all the positive threshold functions $f(x, y, z)$ of three variables:
$$\begin{aligned}
&\langle 0 \rangle, \langle 1 \rangle, \langle 00xyz \rangle, \langle 11xyz \rangle, \langle 0yz \rangle, \langle 1yz \rangle, \langle 0xyzz \rangle, \langle 1xyzz \rangle, \langle xyz \rangle, \langle z \rangle, \\
&\quad \langle 0xyyz \rangle, \langle 1xyyz \rangle, \langle y \rangle, \langle 0xz \rangle, \langle 1xz \rangle, \langle 0xxyz \rangle, \langle 1xxyz \rangle, \langle x \rangle, \langle 0xy \rangle, \langle 1xy \rangle.
\end{aligned} \tag{87}$$
All $150$ positive threshold functions of four variables can be obtained in a similar fashion from the self-dual majority functions in the answer to exercise 84.

There are infinitely many sequences of weights $(w_1, w_2, \dots, w_n)$, but only finitely many threshold functions for any given value of $n$. So it is clear that many different weight sequences are equivalent. For example, consider the pure majority function
$$\bigl\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} \bigr\rangle,$$
in which prime numbers have been used as weights. A brute-force examination of $2^6$ cases shows that
$$\bigl\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} \bigr\rangle = \bigl\langle x_1 x_2^2 x_3^2 x_4^3 x_5^4 x_6^5 \bigr\rangle; \tag{88}$$
thus we can express the same function with substantially smaller weights. Similarly, the threshold function
$$\bigl[(x_1 x_2 \dots x_{20})_2 \ge (01100100100001111110)_2\bigr] = \bigl\langle 1^{225028} x_1^{524288} x_2^{262144} \dots x_{20} \bigr\rangle,$$
a special case of (80), turns out to be simply
$$\bigl\langle 1^{323} x_1^{764} x_2^{323} x_3^{323} x_4^{118} x_5^{118} x_6^{87} x_7^{31} x_8^{31} x_9^{25} x_{10}^6 x_{11}^6 x_{12}^6 x_{13}^6 x_{14} x_{15} x_{16} x_{17} x_{18} x_{19} \bigr\rangle. \tag{89}$$
Exercise 103 explains how to find a minimum set of weights without resorting to a huge brute-force search, using linear programming.

A nice indexing scheme by which a unique identifier can be assigned to any threshold function was discovered by C. K. Chow [*FOCS* **2** (1961), 34–38]. Given any Boolean function $f(x_1, \dots, x_n)$, let $N(f)$ be the number of vectors $x = (x_1, \dots, x_n)$ for which $f(x) = 1$, and let $\Sigma(f)$ be the sum of all those vectors. For example, if $f(x_1, x_2) = x_1 \lor x_2$, we have $N(f) = 3$ and $\Sigma(f) = (0, 1) + (1, 0) + (1, 1) = (2, 2)$.
<!-- [Vol. 4A | Book Page 77 | PDF Page 94] -->
<a id="page-77"></a>

**Theorem T.** *Let $f(x_1, \dots, x_n)$ and $g(x_1, \dots, x_n)$ be Boolean functions with $N(f) = N(g)$ and $\Sigma(f) = \Sigma(g)$, where $f$ is a threshold function. Then $f = g$.*

*Proof.* Suppose there are exactly $k$ vectors $x^{(1)}, \dots, x^{(k)}$ such that $f\bigl(x^{(j)}\bigr) = 1$ and $g\bigl(x^{(j)}\bigr) = 0$. Since $N(f) = N(g)$, there must be exactly $k$ vectors $y^{(1)}, \dots, y^{(k)}$ such that $f\bigl(y^{(j)}\bigr) = 0$ and $g\bigl(y^{(j)}\bigr) = 1$. And since $\Sigma(f) = \Sigma(g)$, we must also have $x^{(1)} + \dots + x^{(k)} = y^{(1)} + \dots + y^{(k)}$.

Now suppose $f$ is the threshold function (75); then we have $w \cdot x^{(j)} \ge t$ and $w \cdot y^{(j)} < t$ for $1 \le j \le k$. But if $f \ne g$ we have $k > 0$, and $w \cdot (x^{(1)} + \dots + x^{(k)}) \ge kt > w \cdot (y^{(1)} + \dots + y^{(k)})$, a contradiction. $\blacksquare$

Threshold functions have many curious properties, some of which are explored in the exercises below. Their classical theory is well summarized in Saburo Muroga’s book *Threshold Logic and its Applications* (Wiley, 1971).

**Symmetric Boolean functions.** A function $f(x_1, \dots, x_n)$ is called *symmetric* if $f(x_1, \dots, x_n)$ is equal to $f(x_{p(1)}, \dots, x_{p(n)})$ for all permutations $p(1)\dots p(n)$ of $\{1, \dots, n\}$. When all the $x_j$ are $0$ or $1$, this condition means that $f$ depends only on the number of $1$s that are present in the arguments, namely the “sideways sum” $\nu x = \nu(x_1, \dots, x_n) = x_1 + \dots + x_n$. The notation $S_{k_1, k_2, \dots, k_r}(x_1, \dots, x_n)$ is commonly used to stand for the Boolean function that is true if and only if $\nu x$ is either $k_1$ or $k_2$ or $\dots$ or $k_r$. For example, $S_{1,3,5}(v, w, x, y, z) = v \oplus w \oplus x \oplus y \oplus z$; $S_{3,4,5}(v, w, x, y, z) = \langle vwxyz \rangle$; $S_{4,5}(v, w, x, y, z) = \langle 00vwxyz \rangle$.

Many applications of symmetry involve the basic functions $S_k(x_1, \dots, x_n)$ that are true only when $\nu x = k$. For example, $S_3(x_1, x_2, x_3, x_4, x_5, x_6)$ is true if and only if exactly half of the arguments $\{x_1, \dots, x_6\}$ are true and the other half are false. In such cases we obviously have
$$S_k(x_1, \dots, x_n) = S_{\ge k}(x_1, \dots, x_n) \land \overline{S_{\ge k+1}(x_1, \dots, x_n)}, \tag{90}$$
where $S_{\ge k}(x_1, \dots, x_n)$ is an abbreviation for $S_{k, k+1, \dots, n}(x_1, \dots, x_n)$. The functions $S_{\ge k}(x_1, \dots, x_n)$ are, of course, the threshold functions $[x_1 + \dots + x_n \ge k]$ that we have already studied.

More complicated cases can be treated as threshold functions of threshold functions. For example, we have
$$\begin{aligned}
S_{2,3,6,8,9}(x_1, \dots, x_{12}) &= \bigl[\nu x \ge 2 + 4[\nu x \ge 4] + 2[\nu x \ge 7] + 5[\nu x \ge 10]\bigr] \\
&= \bigl\langle 00x_1\dots x_{12} \langle 0^5 \bar{x}_1\dots \bar{x}_{12} \rangle^4 \langle 1\bar{x}_1\dots \bar{x}_{12} \rangle^2 \langle 1^7 \bar{x}_1\dots \bar{x}_{12} \rangle^5 \bigr\rangle,
\end{aligned} \tag{91}$$
because the number of $1$s in the outermost majority-of-$25$ turns out to be respectively $(11, 12, 13, 14, 11, 12, 13, 12, 13, 14, 10, 11, 12)$ when $x_1 + \dots + x_{12} = (0, 1, \dots, 12)$. A similar two-level scheme works in general [R. C. Minnick, *IRE Trans.* **EC-10** (1961), 6–16]; and with three or more levels of logic we can reduce the number of thresholding operations even further. (See exercise 113.)

A variety of ingenious tricks have been discovered for evaluating symmetric Boolean functions. For example, S. Muroga attributes the following remarkable sequence of formulas to F. Sasaki:
$$\begin{aligned}
x_0 \oplus x_1 \oplus \dots \oplus x_{2m} &= \langle \bar{x}_0 s_1 s_2 \dots s_{2m} \rangle, \\
\text{where}\quad s_j &= \langle x_0 x_j x_{j+1} \dots x_{j+m-1} \bar{x}_{j+m} \bar{x}_{j+m+1} \dots \bar{x}_{j+2m-1} \rangle,
\end{aligned} \tag{92}$$

<!-- [Vol. 4A | Book Page 78 | PDF Page 95] -->
<a id="page-78"></a>

if $m > 0$ and if we consider $x_{2m+k}$ to be the same as $x_k$ for $k \ge 1$. In particular, when $m = 1$ and $m = 2$ we have the identities
$$\begin{aligned}
x_0 \oplus x_1 \oplus x_2 &= \bigl\langle \bar{x}_0 \langle x_0 x_1 \bar{x}_2 \rangle \langle x_0 x_2 \bar{x}_1 \rangle \bigr\rangle; \tag{93} \\
x_0 \oplus \dots \oplus x_4 &= \bigl\langle \bar{x}_0 \langle x_0 x_1 x_2 \bar{x}_3 \bar{x}_4 \rangle \langle x_0 x_2 x_3 \bar{x}_4 \bar{x}_1 \rangle \langle x_0 x_3 x_4 \bar{x}_1 \bar{x}_2 \rangle \langle x_0 x_4 x_1 \bar{x}_2 \bar{x}_3 \rangle \bigr\rangle. \tag{94}
\end{aligned}$$
The right-hand sides are fully symmetric, but not obviously so! (See exercise 115.)

**Canalizing functions.** A Boolean function $f(x_1, \dots, x_n)$ is said to be *canalizing* or “forcing” if we might be able to deduce its value by examining at most one of its variables. More precisely, $f$ is canalizing if $n = 0$ or if there’s a subscript $j$ for which $f(x)$ either has a constant value when we set $x_j = 0$ or a constant value when we set $x_j = 1$. For example, $f(x, y, z) = (x \oplus z) \lor \bar{y}$ is canalizing because it always equals $1$ when $y = 0$. (When $y = 1$ we don’t know the value of $f$ without examining also $x$ and $z$; but half a loaf is better than none.) Such functions, introduced by Stuart Kauffman [*Lectures on Mathematics in the Life Sciences* **3** (1972), 63–116; *J. Theoretical Biology* **44** (1974), 167–190], have proved to be important in many applications, especially in chemistry and biology. Some of their properties are examined in exercises 125–129.

**Quantitative considerations.** We’ve been studying many different kinds of Boolean functions, so it’s natural to ask: How many $n$-variable functions of each type actually exist? Tables 3, 4, and 5 provide the answers, at least for small values of $n$.

All functions are counted in Table 3. There are $2^{2^n}$ possibilities for each $n$, since there are $2^{2^n}$ possible truth tables. Some of these functions are self-dual, some are monotone; some are both monotone and self-dual, as in Theorem P. Some are Horn functions as in Theorem H; some are Krom functions as in Theorem S; and so on.

But in Table 4, two functions are considered identical if they differ only because the names of variables have changed. Thus only $12$ different cases arise when $n = 2$, because (for example) $x \lor \bar{y}$ and $\bar{x} \lor y$ are essentially the same.

Table 5 goes a step further: It allows us to complement individual variables, and even to complement the entire function, without essentially changing it. From this perspective the $256$ Boolean functions of $(x, y, z)$ fall into only $14$ different equivalence classes:
$$\begin{array}{c@{\quad}r@{\qquad\qquad}c@{\quad}r}
\text{Representative} & \text{Class size} & \text{Representative} & \text{Class size} \\[2pt]
0 & 2 & x \land (y \oplus z) & 24 \\
x & 6 & x \oplus (y \land z) & 24 \\
x \land y & 24 & (x \land y) \lor (\bar{x} \land z) & 24 \\
x \oplus y & 6 & (x \lor y) \land (x \oplus z) & 48 \\
x \land y \land z & 16 & (x \oplus y) \lor (x \oplus z) & 8 \\
x \oplus y \oplus z & 2 & \langle xyz \rangle & 8 \\
x \land (y \lor z) & 48 & S_1(x, y, z) & 16
\end{array} \tag{95}$$
We shall study ways to count and to list inequivalent combinatorial objects in Section 7.2.3.

<!-- [Vol. 4A | Book Page 79 | PDF Page 96] -->
<a id="page-79"></a>

**Table 3**
BOOLEAN FUNCTIONS OF $n$ VARIABLES

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| arbitrary | $2$ | $4$ | $16$ | $256$ | $65{,}536$ | $4{,}294{,}967{,}296$ | $18{,}446{,}744{,}073{,}709{,}551{,}616$ |
| self-dual | $0$ | $2$ | $4$ | $16$ | $256$ | $65{,}536$ | $4{,}294{,}967{,}296$ |
| monotone | $2$ | $3$ | $6$ | $20$ | $168$ | $7{,}581$ | $7{,}828{,}354$ |
| both | $0$ | $1$ | $2$ | $4$ | $12$ | $81$ | $2{,}646$ |
| Horn | $2$ | $4$ | $14$ | $122$ | $4{,}960$ | $2{,}771{,}104$ | $151{,}947{,}502{,}948$ |
| Krom | $2$ | $4$ | $16$ | $166$ | $4{,}170$ | $224{,}716$ | $24{,}445{,}368$ |
| threshold | $2$ | $4$ | $14$ | $104$ | $1{,}882$ | $94{,}572$ | $15{,}028{,}134$ |
| symmetric | $2$ | $4$ | $8$ | $16$ | $32$ | $64$ | $128$ |
| canalizing | $2$ | $4$ | $14$ | $120$ | $3{,}514$ | $1{,}292{,}276$ | $103{,}071{,}426{,}294$ |

**Table 4**
BOOLEAN FUNCTIONS DISTINCT UNDER PERMUTATION OF VARIABLES

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| arbitrary | $2$ | $4$ | $12$ | $80$ | $3{,}984$ | $37{,}333{,}248$ | $25{,}626{,}412{,}338{,}274{,}304$ |
| self-dual | $0$ | $2$ | $2$ | $8$ | $32$ | $1{,}088$ | $6{,}385{,}408$ |
| monotone | $2$ | $3$ | $5$ | $10$ | $30$ | $210$ | $16{,}353$ |
| both | $0$ | $1$ | $1$ | $2$ | $3$ | $7$ | $30$ |
| Horn | $2$ | $4$ | $10$ | $38$ | $368$ | $29{,}328$ | $216{,}591{,}692$ |
| Krom | $2$ | $4$ | $12$ | $48$ | $308$ | $3{,}028$ | $49{,}490$ |
| threshold | $2$ | $4$ | $10$ | $34$ | $178$ | $1{,}720$ | $590{,}440$ |
| canalizing | $2$ | $4$ | $10$ | $38$ | $294$ | $15{,}774$ | $149{,}325{,}022$ |

**Table 5**
BOOLEAN FUNCTIONS DISTINCT UNDER COMPLEMENTATION/PERMUTATION

| | $n = 0$ | $n = 1$ | $n = 2$ | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ |
| :--- | :---: | :---: | :---: | :---: | ---: | ---: | ---: |
| arbitrary | $1$ | $2$ | $4$ | $14$ | $222$ | $616{,}126$ | $200{,}253{,}952{,}527{,}184$ |
| self-dual | $0$ | $1$ | $1$ | $3$ | $7$ | $83$ | $109{,}950$ |
| threshold | $1$ | $2$ | $3$ | $6$ | $15$ | $63$ | $567$ |
| both | $0$ | $1$ | $1$ | $2$ | $3$ | $7$ | $21$ |
| canalizing | $1$ | $2$ | $3$ | $6$ | $22$ | $402$ | $1{,}228{,}158$ |

### EXERCISES

**1.** $[15]$ (Lewis Carroll.) Make sense of Tweedledee’s comment, quoted near the beginning of this section. [*Hint:* See Table 1.]

**2.** $[17]$ Logicians on the remote planet Pincus use the symbol $1$ to represent “false” and $0$ to represent “true.” Thus, for example, they have a binary operation called “or” whose properties
$$1 \text{ or } 1 = 1, \qquad 1 \text{ or } 0 = 0, \qquad 0 \text{ or } 1 = 0, \qquad 0 \text{ or } 0 = 0$$
we associate with $\land$. What operations would we associate with the $16$ logical operators that Pincusians respectively call “falsehood,” “and,” $\dots$, “nand,” “validity” (see Table 1)?

<!-- [Vol. 4A | Book Page 80 | PDF Page 97] -->
<a id="page-80"></a>

► **3.** $[13]$ Suppose logical values were respectively $-1$ for falsehood and $+1$ for truth, instead of $0$ and $1$. What operations $\circ$ in Table 1 would then correspond to (a) $\max(x, y)$? (b) $\min(x, y)$? (c) $-x$? (d) $x \cdot y$?

**4.** $[24]$ (H. M. Sheffer.) The purpose of this exercise is to show that all of the operations in Table 1 can be expressed in terms of NAND. (a) For each of the $16$ operators $\circ$ in that table, find a formula equivalent to $x \circ y$ that uses only $\overline{\land}$ as an operator. Your formula should be as short as possible. For example, the answer for operation $\mathsf{L}$ is simply “$x$”, but the answer for $\overline{\mathsf{L}}$ is “$x \mathbin{\overline{\land}} x$”. Do not use the constants $0$ or $1$ in your formulas. (b) Similarly, find $16$ short formulas when constants *are* allowed. For example, $x \mathbin{\overline{\mathsf{L}}} y$ can now be expressed also as “$x \mathbin{\overline{\land}} 1$”.

**5.** $[24]$ Consider exercise 4 with $\overline{\subset}$ as the basic operation instead of $\overline{\land}$.

**6.** $[21]$ (E. Schröder.) (a) Which of the $16$ operations in Table 1 are associative — in other words, which of them satisfy $x \circ (y \circ z) = (x \circ y) \circ z$? (b) Which of them satisfy the identity $(x \circ y) \circ (y \circ z) = x \circ z$?

**7.** $[20]$ Which operations in Table 1 have the property that $x \circ y = z$ if and only if $y \circ z = x$?

**8.** $[24]$ Which of the $16^2$ pairs of operations $(\circ, \mathbin{\square})$ satisfy the left-distributive law $x \circ (y \mathbin{\square} z) = (x \circ y) \mathbin{\square} (x \circ z)$?

**9.** $[16]$ True or false? (a) $(x \oplus y) \lor z = (x \lor z) \oplus (y \lor z)$; (b) $(w \oplus x \oplus y) \lor z = (w \lor z) \oplus (x \lor z) \oplus (y \lor z)$; (c) $(x \oplus y) \lor (y \oplus z) = (x \oplus z) \lor (y \oplus z)$.

**10.** $[17]$ What is the multilinear representation of the “random” function (22)?

**11.** $[M25]$ Is there an intuitive way to understand exactly when the multilinear representation of $f(x_1, \dots, x_n)$ contains, say, the term $x_2 x_3 x_6 x_8$? (See (19).)

► **12.** $[M23]$ The *integer multilinear representation* of a Boolean function extends representations like (19) to a polynomial $f(x_1, \dots, x_n)$ with integer coefficients, in such a way that $f(x_1, \dots, x_n)$ has the correct value ($0$ or $1$) for all $2^n$ possible $0$–$1$ vectors $(x_1, \dots, x_n)$, *without* taking a remainder $\bmod 2$. For example, the integer multilinear representation corresponding to (19) is $1 - xy - xz - yz + 3xyz$.
- a) What is the integer multilinear representation of the “random” function (22)?
- b) How large can the coefficients of such a representation $f(x_1, \dots, x_n)$ be?
- c) Show that, in every integer multilinear representation, $0 \le f(x_1, \dots, x_n) \le 1$ whenever $x_1, \dots, x_n$ are real numbers with $0 \le x_1, \dots, x_n \le 1$.
- d) Similarly, if $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ whenever $\{x_1, \dots, x_n\} \subseteq \{0, 1\}$, then $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ whenever $\{x_1, \dots, x_n\} \subseteq [0\,..\,1]$.
- e) If $f$ is monotone and $0 \le x_j \le y_j \le 1$ for $1 \le j \le n$, prove that $f(x) \le f(y)$.

► **13.** $[20]$ Consider a system that consists of $n$ units, each of which may be “working” or “failing.” If $x_j$ represents the condition “unit $j$ is working,” then a Boolean function like $x_1 \land (\bar{x}_2 \lor \bar{x}_3)$ represents the statement “unit $1$ is working, but either unit $2$ or unit $3$ is failing”; and $S_3(x_1, \dots, x_n)$ means “exactly three units are working.”

Suppose each unit $j$ is in working order with probability $p_j$, independent of the other units. Show that the Boolean function $f(x_1, \dots, x_n)$ is true with probability $F(p_1, \dots, p_n)$, where $F$ is a polynomial in the variables $p_1, \dots, p_n$.

**14.** $[20]$ The probability function $F(p_1, \dots, p_n)$ in exercise 13 is often called the *availability* of the system. Find the self-dual function $f(x_1, x_2, x_3)$ of maximum availability when the probabilities $(p_1, p_2, p_3)$ are (a) $(.9, .8, .7)$; (b) $(.8, .6, .4)$; (c) $(.8, .6, .1)$.

<!-- [Vol. 4A | Book Page 81 | PDF Page 98] -->
<a id="page-81"></a>

► **15.** $[M20]$ If $f(x_1, \dots, x_n)$ is any Boolean function, show that there is a polynomial $F(x)$ with the property that $F(x)$ is an integer when $x$ is an integer, and $f(x_1, \dots, x_n) = F\bigl((x_n\dots x_1)_2\bigr) \bmod 2$. *Hint:* Consider $\binom{x}{k} \bmod 2$.

**16.** $[13]$ Can we replace each $\lor$ by $\oplus$ in a full disjunctive normal form?

**17.** $[10]$ By De Morgan’s laws, a general disjunctive normal form such as (25) is not only an OR of ANDs, it is a NAND of NANDs:
$$\overline{\overline{(u_{11} \land \dots \land u_{1s_1})} \land \dots \land \overline{(u_{m1} \land \dots \land u_{ms_m})}}.$$
Both levels of logic can therefore be considered to be identical.

A student named J. H. Quick rewrote this expression in the form
$$(u_{11} \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} u_{1s_1}) \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} (u_{m1} \mathbin{\overline{\land}} \dots \mathbin{\overline{\land}} u_{ms_m}).$$
Was that a good idea?

► **18.** $[20]$ Let $u_1 \land \dots \land u_s$ be an implicant in a disjunctive normal form for a Boolean function $f$, and let $v_1 \lor \dots \lor v_t$ be a clause in a conjunctive normal form for the same function. Prove that $u_i = v_j$ for some $i$ and $j$.

**19.** $[20]$ What is the conjunctive prime form of the “random” function in (22)?

**20.** $[M21]$ True or false: Every prime implicant of $f \land g$ can be written $f' \land g'$, where $f'$ is a prime implicant of $f$ and $g'$ is a prime implicant of $g$.

**21.** $[M20]$ Prove that a nonconstant Boolean function is monotone if and only if it can be expressed entirely in terms of the operations $\land$ and $\lor$.

**22.** $[20]$ Suppose $f(x_1, \dots, x_n) = g(x_1, \dots, x_{n-1}) \oplus h(x_1, \dots, x_{n-1}) \land x_n$ as in (16). What conditions on the functions $g$ and $h$ are necessary and sufficient for $f$ to be monotone?

**23.** $[15]$ What is the conjunctive prime form of $(v \land w \land x) \lor (v \land x \land z) \lor (x \land y \land z)$?

**24.** $[M20]$ Consider the complete binary tree with $2^k$ leaves, illustrated here for $k = 3$. Operate alternately with $\land$ or $\lor$ on each level, using $\land$ at the root, obtaining for example $\bigl((x_0 \land x_1) \lor (x_2 \land x_3)\bigr) \land \bigl((x_4 \land x_5) \lor (x_6 \land x_7)\bigr)$. How many prime implicants does the resulting function contain?

![Exercise 24 complete binary tree with alternating AND/OR levels](../../assets/vol4a/fig_07_1_1_ex24_tree.png)

**25.** $[M21]$ How many prime implicants does $(x_1 \lor x_2) \land (x_2 \lor x_3) \land \dots \land (x_{n-1} \lor x_n)$ have?

**26.** $[M23]$ Let $\mathcal{F}$ and $\mathcal{G}$ be the families of index sets for the prime clauses and the prime implicants of a monotone CNF and a monotone DNF:
$$f(x) = \bigwedge_{I \in \mathcal{F}} \bigvee_{i \in I} x_i; \qquad\qquad g(x) = \bigvee_{J \in \mathcal{G}} \bigwedge_{j \in J} x_j.$$
Exhibit an $x$ such that $f(x) \ne g(x)$ if any of the following conditions hold:
- a) There is an $I \in \mathcal{F}$ and a $J \in \mathcal{G}$ with $I \cap J = \emptyset$.
- b) $\bigcup_{I \in \mathcal{F}} I \ne \bigcup_{J \in \mathcal{G}} J$.
- c) There’s an $I \in \mathcal{F}$ with $|I| > |\mathcal{G}|$, or a $J \in \mathcal{G}$ with $|J| > |\mathcal{F}|$.
- d) $\sum_{I \in \mathcal{F}} 2^{n - |I|} + \sum_{J \in \mathcal{G}} 2^{n - |J|} < 2^n$, where $n = \bigl|\bigcup_{I \in \mathcal{F}} I\bigr|$.

**27.** $[M31]$ Continuing the previous exercise, consider the following algorithm $\text{X}(\mathcal{F}, \mathcal{G})$, which either returns a vector $x$ with $f(x) \ne g(x)$, or returns $\Lambda$ if $f = g$:

<!-- [Vol. 4A | Book Page 82 | PDF Page 99] -->
<a id="page-82"></a>

- **X1.** [Check necessary conditions.] Return an appropriate value $x$ if condition (a), (b), (c), or (d) in exercise 26 applies.
- **X2.** [Done?] If $|\mathcal{F}||\mathcal{G}| \le 1$, return $\Lambda$.
- **X3.** [Recurse.] Compute the following reduced families, for a “best” index $k$:
  $$\begin{aligned}
  \mathcal{F}_1 &= \{I \mid I \in \mathcal{F},\ k \notin I\}, &\qquad \mathcal{F}_0 &= \mathcal{F}_1 \cup \{I \mid k \notin I,\ I \cup \{k\} \in \mathcal{F}\}; \\
  \mathcal{G}_0 &= \{J \mid J \in \mathcal{G},\ k \notin J\}, &\qquad \mathcal{G}_1 &= \mathcal{G}_0 \cup \{J \mid k \notin J,\ J \cup \{k\} \in \mathcal{G}\}.
  \end{aligned}$$
  Delete any member of $\mathcal{F}_0$ or $\mathcal{G}_1$ that contains another member of the same family. The index $k$ should be chosen so that the ratio $\rho = \min\bigl(|\mathcal{F}_1|/|\mathcal{F}|, |\mathcal{G}_0|/|\mathcal{G}|\bigr)$ is as small as possible. If $\text{X}(\mathcal{F}_0, \mathcal{G}_0)$ returns a vector $x$, return the same vector extended with $x_k = 0$. Otherwise if $\text{X}(\mathcal{F}_1, \mathcal{G}_1)$ returns a vector $x$, return the same vector extended with $x_k = 1$. Otherwise return $\Lambda$. $\blacksquare$

If $N = |\mathcal{F}| + |\mathcal{G}|$, prove that step X1 is executed at most $N^{O(\log N)^2}$ times. *Hint:* Show that we always have $\rho \le 1 - 1/\lg N$ in step X3.

**28.** $[21]$ (W. V. Quine, 1952.) If $f(x_1, \dots, x_n)$ is a Boolean function with prime implicants $p_1, \dots, p_q$, let $g(y_1, \dots, y_q) = \bigwedge_{f(x)=1} \bigvee \{y_j \mid p_j(x) = 1\}$. For example, the “random” function (22) is true at the eight points (28), and it has five prime implicants given by (29) and (30); so $g(y_1, \dots, y_5)$ is
$$\begin{aligned}
(y_1 \lor y_2) &\land (y_1) \land (y_2 \lor y_3) \land (y_4) \land (y_3 \lor y_5) \land (y_5) \land (y_5) \land (y_4 \lor y_5) \\
&= (y_1 \land y_2 \land y_4 \land y_5) \lor (y_1 \land y_3 \land y_4 \land y_5)
\end{aligned}$$
in this case. Prove that every shortest DNF expression for $f$ corresponds to a prime implicant of the monotone function $g$.

**29.** $[22]$ (The next several exercises are devoted to algorithms that deal with the implicants of Boolean functions by representing points of the $n$-cube as $n$-bit numbers $(b_{n-1}\dots b_1b_0)_2$, rather than as bit strings $x_1\dots x_n$.) Given a bit position $j$, and given $n$-bit values $v_0 < v_1 < \dots < v_{m-1}$, explain how to find all pairs $(k, k')$ such that $0 \le k < k' < m$ and $v_{k'} = v_k \oplus 2^j$, in increasing order of $k$. The running time of your procedure should be $O(m)$, if bitwise operations on $n$-bit words take constant time.

► **30.** $[27]$ The text points out that an implicant of a Boolean function can be regarded as a subcube such as $01{*}0{*}$, contained in the set $V$ of all points for which the function is true. Every subcube can be represented as a pair of binary numbers $a = (a_{n-1}\dots a_0)_2$ and $b = (b_{n-1}\dots b_0)_2$, where $a$ records the positions of the asterisks and $b$ records the bits in non-$*$ positions. For example, the numbers $a = (00101)_2$ and $b = (01000)_2$ represent the subcube $c = 01{*}0{*}$. We always have $a \,\&\, b = 0$.

The “$j$-buddy” of a subcube is defined whenever $a_j = 0$, by changing $b$ to $b \oplus 2^j$. For example, $01{*}0{*}$ has three buddies, namely its $4$-buddy $11{*}0{*}$, its $3$-buddy $00{*}0{*}$, and its $1$-buddy $01{*}1{*}$. Every subcube $c \subseteq V$ can be assigned a tag value $(t_{n-1}\dots t_0)_2$, where $t_j = 1$ if and only if the $j$-buddy of $c$ is defined and contained in $V$. With this definition, $c$ represents a maximal subcube (hence a prime implicant) if and only if its tag is zero.

Use these concepts to design an algorithm that finds all maximal subcubes $(a, b)$ of a given set $V$, where $V$ is represented by the $n$-bit numbers $v_0 < v_1 < \dots < v_{m-1}$.

► **31.** $[28]$ The algorithm in exercise 30 requires a complete list of all points where a Boolean function is true, and that list may be quite long. Therefore we may prefer to work directly with subcubes, never going down to the level of explicit $n$-tuples unless
<!-- [Vol. 4A | Book Page 83 | PDF Page 100] -->
<a id="page-83"></a>

necessary. The key to such higher-level methods is the notion of *consensus* between subcubes $c$ and $c'$, denoted by $c \sqcup c'$ and defined to be the largest subcube $c''$ such that
$$c'' \subseteq c \cup c', \qquad c'' \not\subseteq c, \quad\text{and}\quad c'' \not\subseteq c'.$$
Such a $c''$ does not always exist. For example, if $c = 000{*}$ and $c' = {*}111$, every subcube contained in $c \cup c'$ is contained either in $c$ or in $c'$.
- a) Prove that the consensus, when it exists, can be computed componentwise using the following formulas in each coordinate position:
  $$x \sqcup x = x \sqcup {*} = {*} \sqcup x = x \quad\text{and}\quad x \sqcup \bar{x} = {*} \sqcup {*} = {*}, \qquad\text{for } x = 0\text{ and } x = 1.$$
  Furthermore, $c \sqcup c'$ exists if and only if the rule $x \sqcup \bar{x} = {*}$ has been used in exactly one component.
- b) A subcube with $k$ asterisks is called a $k$-cube. Show that, if $c$ is a $k$-cube and $c'$ is a $k'$-cube, and if the consensus $c'' = c \sqcup c'$ exists, then $c''$ is a $k''$-cube where $1 \le k'' \le \min(k, k') + 1$.
- c) If $C$ and $C'$ are families of subcubes, let
  $$C \sqcup C' = \{\, c \sqcup c' \mid c \in C,\ c' \in C',\text{ and } c \sqcup c'\text{ exists}\,\}.$$
  Explain why the following algorithm works.

**Algorithm E** (*Find maximal subcubes*). Given a family $C$ of subcubes of the $n$-cube, this algorithm outputs the maximal subcubes of $V = \bigcup_{c \in C} c$, without actually computing the set $V$ itself.
- **E1.** [Initialize.] Set $j \leftarrow 0$. Delete any subcube $c$ of $C$ that is contained in another.
- **E2.** [Done?] (At this point, every $j$-cube $\subseteq V$ is contained in some element of $C$, and $C$ contains no $k$-cubes with $k < j$.) If $C$ is empty, the algorithm terminates.
- **E3.** [Take consensuses.] Set $C' \leftarrow C \sqcup C$, and remove all subcubes from $C'$ that are $k$-cubes for $k \le j$. While performing this computation, also output any $j$-cube $c \in C$ for which $c \sqcup C$ does not produce a $(j + 1)$-cube of $C'$.
- **E4.** [Advance.] Set $C \leftarrow C \cup C'$, but delete all $j$-cubes from this union. Then delete any subcube $c \in C$ that is contained in another. Set $j \leftarrow j + 1$ and go to E2. $\blacksquare$

(See exercise 7.1.3–142 for an efficient way to perform these computations.)

► **32.** $[M29]$ Let $c_1, \dots, c_m$ be subcubes of the $n$-cube.
- a) Prove that $c_1 \cup \dots \cup c_m$ contains at most one maximal subcube $c$ that is not contained in $c_1 \cup \dots \cup c_{j-1} \cup c_{j+1} \cup \dots \cup c_m$ for any $j \in \{1, \dots, m\}$. (If $c$ exists, we call it the *generalized consensus* of $c_1, \dots, c_m$, because $c = c_1 \sqcup c_2$ in the notation of exercise 31 when $m = 2$.)
- b) Find a set of $m$ subcubes for which each of the $2^m - 1$ nonempty subsets of $\{c_1, \dots, c_m\}$ has a generalized consensus.
- c) Prove that a DNF with $m$ implicants has at most $2^m - 1$ prime implicants.
- d) Find a DNF that has $m$ implicants and $2^m - 1$ prime implicants.

**33.** $[M21]$ Let $f(x_1, \dots, x_n)$ be one of the $\binom{2^n}{m}$ Boolean functions that are true at exactly $m$ points. If $f$ is chosen at random, what is the probability that $x_1 \land \dots \land x_k$ is (a) an implicant of $f$? (b) a prime implicant of $f$? [Give the answer to part (b) as a sum; but evaluate it in closed form when $k = n$.]

<!-- [Vol. 4A | Book Page 84 | PDF Page 101] -->
<a id="page-84"></a>

► **34.** $[HM37]$ Continuing exercise 33, let $c(m, n)$ be the average total number of implicants, and let $p(m, n)$ be the average total number of prime implicants.
- a) If $0 \le m \le 2^n/n$, show that $m \le c(m, n) \le \frac{3}{2}m + O(m/n)$ and $p(m, n) \ge m e^{-1} + O(m/n)$; hence $p(m, n) = \Theta\bigl(c(m, n)\bigr)$ in this range.
- b) Now let $2^n/n \le m \le (1 - \epsilon)2^n$, where $\epsilon$ is a fixed positive constant. Define the numbers $t$ and $\alpha_{mn}$ by the relations
  $$n^{-4/3} \le \left(\frac{m}{2^n}\right)^{2^t} = \alpha_{mn} < n^{-2/3}, \qquad\text{integer } t.$$
  Express the asymptotic values of $c(m, n)$ and $p(m, n)$ in terms of $n$, $t$, and $\alpha_{mn}$. [*Hint:* Show that almost all of the implicants have exactly $n - t$ or $n - t - 1$ literals.]
- c) Estimate $c(m, n)/p(m, n)$ when $m = 2^{n-1}$ and $n = \bigl\lfloor (\ln t - \ln \ln t)2^{2^t} \bigr\rfloor$, integer $t$.
- d) Prove that $c(m, n)/p(m, n) = O(\log \log n / \log \log \log n)$ when $m \le (1 - \epsilon)2^n$.

► **35.** $[M25]$ A DNF is called *orthogonal* if its implicants correspond to disjoint subcubes. Orthogonal disjunctive normal forms are particularly useful when the reliability polynomial of exercise 13 is being calculated or estimated.

The full DNF of every function is obviously orthogonal, because its subcubes are single points. But we can often find an orthogonal DNF that has significantly fewer implicants, especially when the function is monotone. For example, the function $(x_1 \land x_2) \lor (x_2 \land x_3) \lor (x_3 \land x_4)$ is true at eight points, and it has the orthogonal DNF
$$(x_1 \land x_2) \lor (\bar{x}_1 \land x_2 \land x_3) \lor (\bar{x}_2 \land x_3 \land x_4).$$
In other words, the overlapping subcubes $11{*}{*}$, ${*}11{*}$, ${*}{*}11$ can be replaced by the disjoint subcubes $11{*}{*}$, $011{*}$, ${*}011$. Using the binary notation for subcubes in exercise 30, these subcubes have asterisk codes $0011$, $0001$, $1000$ and bit codes $1100$, $0110$, $0011$.

Every monotone function can be defined by a list of bit codes $B_1, \dots, B_p$, when the asterisk codes are respectively $\bar{B}_1, \dots, \bar{B}_p$. Given such a list, let the “shadow” $S_k$ of $B_k$ be the bitwise OR of $B_j \,\&\, \bar{B}_k$, for all $1 \le j < k$ such that $\nu(B_j \,\&\, \bar{B}_k) = 1$:
$$S_k = \beta_{1k} \mid \dots \mid \beta_{(k-1)k}, \qquad \beta_{jk} = \bigl((B_j \,\&\, \bar{B}_k) \oplus ((B_j \,\&\, \bar{B}_k) - 1)\bigr) \mathbin{\dot{-}} \bigl((B_j \,\&\, \bar{B}_k) - 1\bigr).$$
For example, when the bit codes are $(B_1, B_2, B_3) = (1100, 0110, 0011)$, we get the shadow codes $(S_1, S_2, S_3) = (0000, 1000, 0100)$.
- a) Show that the asterisk codes $A'_j = \bar{B}_j - S_j$ and bit codes $B_j$ define subcubes that cover the same points as the subcubes with asterisk codes $A_j = \bar{B}_j$.
- b) A list of bit codes $B_1, \dots, B_p$ is called a *shelling* if $B_j \,\&\, S_k$ is nonzero for all $1 \le j < k \le p$. For example, $(1100, 0110, 0011)$ is a shelling; but if we arrange those bit codes in the order $(1100, 0011, 0110)$ the shelling condition fails when $j = 1$ and $k = 2$, although we do have $S_3 = 1001$. Prove that the subcubes in part (a) are disjoint if and only if the list of bit codes is a shelling.
- c) According to Theorem Q, every prime implicant must appear among the $B$’s when we represent a monotone Boolean function in this way. But sometimes we need to add additional implicants if we want the subcubes to be disjoint. For example, there is no shelling for the bit codes $1100$ and $0011$. Show that we can, however, obtain a shelling for this function $(x_1 \land x_2) \lor (x_3 \land x_4)$ by adding one more bit code. What is the resulting orthogonal DNF?
- d) Permute the bit codes $\{11000, 01100, 00110, 00011, 11010\}$ to obtain a shelling.
- e) Add two bit codes to the set $\{110000, 011000, 001100, 000110, 000011\}$ in order to make a shellable list.

<!-- [Vol. 4A | Book Page 85 | PDF Page 102] -->
<a id="page-85"></a>

**36.** $[M21]$ Continuing exercise 35, let $f$ be any monotone function, not identically $1$. Show that the set of bit vectors
$$B = \{\, x \mid f(x) = 1\text{ and }f(x') = 0\,\}, \qquad x' = x \,\&\, (x - 1),$$
is always shellable when listed in decreasing lexicographic order. (The vector $x'$ is obtained from $x$ by zeroing out the rightmost $1$.) For example, this method produces an orthogonal DNF for $(x_1 \land x_2) \lor (x_3 \land x_4)$ from the list $(1100, 1011, 0111, 0011)$.

► **37.** $[M31]$ Find a shellable DNF for $(x_1 \land x_2) \lor (x_3 \land x_4) \lor \dots \lor (x_{2n-1} \land x_{2n})$ that has $2^n - 1$ implicants, and prove that no orthogonal DNF for this function has fewer.

**38.** $[05]$ Is it hard to test the satisfiability of functions in *disjunctive* normal form?

► **39.** $[25]$ Let $f(x_1, \dots, x_n)$ be a Boolean formula represented as an extended binary tree with $N$ internal nodes and $N + 1$ leaves. Each leaf is labeled with a variable $x_k$, and each internal node is labeled with one of the sixteen binary operators in Table 1; applying the operators from bottom to top yields $f(x_1, \dots, x_n)$ as the value of the root.

Explain how to construct a formula $F(x_1, \dots, x_n, y_1, \dots, y_N)$ in 3CNF, having exactly $4N + 1$ clauses, such that $f(x_1, \dots, x_n) = \exists y_1 \dots \exists y_N F(x_1, \dots, x_n, y_1, \dots, y_N)$. (Thus $f$ is satisfiable if and only if $F$ is satisfiable.)

**40.** $[23]$ Given an undirected graph $G$, construct the following clauses on the Boolean variables $\{p_{uv} \mid u \ne v\} \cup \{q_{uvw} \mid u \ne v,\ u \ne w,\ v \ne w,\ u \not\mathrel{\text{---}} w\}$, where $u$, $v$, and $w$ denote vertices of $G$:
$$\begin{aligned}
A &= \bigwedge \{\, (p_{uv} \lor p_{vu}) \land (\bar{p}_{uv} \lor \bar{p}_{vu}) \mid u \ne v \,\}; \\
B &= \bigwedge \{\, (\bar{p}_{uv} \lor \bar{p}_{vw} \lor p_{uw}) \mid u \ne v,\ u \ne w,\ v \ne w \,\}; \\
C &= \bigwedge \{\, (\bar{q}_{uvw} \lor p_{uv}) \land (\bar{q}_{uvw} \lor p_{vw}) \land (q_{uvw} \lor \bar{p}_{uv} \lor \bar{p}_{vw}) \mid u \ne v,\ u \ne w,\ v \ne w,\ u \not\mathrel{\text{---}} w \,\}; \\
D &= \bigwedge \bigl\{\, \bigl(\bigvee_{v \notin \{u, w\}} (q_{uvw} \lor q_{wvu})\bigr) \bigm| u \ne w,\ u \not\mathrel{\text{---}} w \,\bigr\}.
\end{aligned}$$
Prove that the formula $A \land B \land C \land D$ is satisfiable if and only if $G$ has a Hamiltonian path. *Hint:* Think of $p_{uv}$ as the statement ‘$u < v$’.

**41.** $[20]$ (*The pigeonhole principle.*) The island of San Serriffe contains $m$ pigeons and $n$ holes. Find a conjunctive normal form that is satisfiable if and only if each pigeon can be the sole occupant of at least one hole.

**42.** $[20]$ Find a short, unsatisfiable CNF that is not totally trivial, although it consists entirely of Horn clauses that are also Krom clauses.

**43.** $[20]$ Is there an efficient way to decide satisfiability of a conjunctive normal form that consists entirely of Horn clauses and/or Krom clauses (possibly mixed)?

**44.** $[M23]$ Complete the proof of Theorem H by studying the implications of (33).

**45.** $[M20]$ (a) Show that exactly half of the Horn functions of $n$ variables are definite. (b) Also show that there are more Horn functions of $n$ variables than monotone functions of $n$ variables (unless $n = 0$).

**46.** $[20]$ Which of the $11 \times 11$ character pairs `\texttt{xy}` can occur next to each other in the context-free grammar (34)?

**47.** $[20]$ Given a sequence of relations $j \prec k$ with $1 \le j, k \le n$ as in Algorithm 2.2.3T (topological sorting), consider the clauses
$$x_{j_1} \land \dots \land x_{j_t} \implies x_k \qquad\text{for } 1 \le k \le n,$$
where $\{j_1, \dots, j_t\}$ is the set of elements such that $j_i \prec k$. Compare the behavior of Algorithm C on these clauses to the behavior of Algorithm 2.2.3T.

<!-- [Vol. 4A | Book Page 86 | PDF Page 103] -->
<a id="page-86"></a>

► **48.** $[21]$ What’s a good way to test a set of Horn clauses for satisfiability?

**49.** $[22]$ Show that, if $f(x_1, \dots, x_n)$ and $g(x_1, \dots, x_n)$ are both defined by Horn clauses in CNF, there is an easy way to test if $f(x_1, \dots, x_n) \le g(x_1, \dots, x_n)$ for all $x_1, \dots, x_n$.

**50.** $[HM42]$ There are $(n + 2)2^{n-1}$ possible Horn clauses on $n$ variables. Select $c \cdot 2^n$ of them at random, with repetition permitted, where $c > 0$; and let $P_n(c)$ be the probability that all of the selected clauses are simultaneously satisfiable. Prove that
$$\lim_{n \to \infty} P_n(c) = 1 - (1 - e^{-c})(1 - e^{-2c})(1 - e^{-4c})(1 - e^{-8c})\dots\,.$$

► **51.** $[22]$ A great many two-player games can be defined by specifying a directed graph in which each vertex represents a game position. There are two players, Alice and Bob, who construct an oriented path by starting at a particular vertex and taking turns to extend the path, one arc at a time. Before the game starts, each vertex has either been marked A (meaning that Alice wins), or marked B (meaning that Bob wins), or marked C (meaning that the cat wins), or left unmarked.

When the path reaches a vertex $v$ marked A or B, that player wins. The game stops without a winner if $v$ has been visited before, with the same player to move. If $v$ is marked C, the currently active player has the option of accepting a draw; otherwise he or she must choose an outgoing arc to extend the path, and the other player becomes active. (If $v$ is an unmarked vertex with out-degree zero, the active player loses.)

Associating four propositional variables $A^+(v)$, $A^-(v)$, $B^+(v)$, and $B^-(v)$ with every vertex $v$ of the graph, explain how to construct a set of definite Horn clauses such that $A^+(v)$ is in the core if and only if Alice can force a win when the path starts at $v$ and she moves first; $A^-(v)$ is in the core if and only if Bob can force her to lose in that game; $B^+(v)$ and $B^-(v)$ are similar to $A^+(v)$ and $A^-(v)$, but with roles reversed.

**52.** $[25]$ (*Boolean games.*) Any Boolean function $f(x_1, \dots, x_n)$ leads to a game called “two steps forward or one step back,” in the following way: There are two players, $0$ and $1$, who repeatedly assign values to the variables $x_j$; player $y$ tries to make $f(x_1, \dots, x_n)$ equal to $y$. Initially all variables are unassigned, and the position marker $m$ is zero. Players take turns, and the currently active player either sets $m \leftarrow m + 2$ (if $m + 2 \le n$) or $m \leftarrow m - 1$ (if $m - 1 \ge 1$), then sets
$$\begin{cases}
x_m \leftarrow 0 \text{ or } 1, & \text{if } x_m \text{ was not previously assigned}; \\
x_m \leftarrow \bar{x}_m, & \text{if } x_m \text{ was previously assigned}.
\end{cases}$$
The game is over as soon as a value has been assigned to all variables; then $f(x_1, \dots, x_n)$ is the winner. A draw is declared if the same state (including the value of $m$) is reached twice. Notice that at most four moves are possible at any time.

Study examples of this game when $2 \le n \le 9$, in the following four cases:
- a) $f(x_1, \dots, x_n) = [x_1\dots x_n < x_n\dots x_1]$ (in lexicographic order);
- b) $f(x_1, \dots, x_n) = x_1 \oplus \dots \oplus x_n$;
- c) $f(x_1, \dots, x_n) = [x_1\dots x_n \text{ contains no two consecutive } 1\text{s}]$;
- d) $f(x_1, \dots, x_n) = [(x_1\dots x_n)_2 \text{ is prime}]$.

**53.** $[23]$ Show that the impossible comedy festival of (37) *can* be scheduled if a change is made to the requirements of only (a) Tomlin; (b) Unwin; (c) Vegas; (d) Xie; (e) Yankovic; (f) Zany.

**54.** $[20]$ Let $S = \{u_1, u_2, \dots, u_k\}$ be the set of literals in some strong component of a digraph that corresponds to a 2CNF formula as in Fig. 6. Show that $S$ contains both a variable and its complement if and only if $u_j = \bar{u}_1$ for some $j$ with $2 \le j \le k$.

<!-- [Vol. 4A | Book Page 87 | PDF Page 104] -->
<a id="page-87"></a>

► **55.** $[30]$ Call $f(x_1, \dots, x_n)$ a *renamed Horn function* if there are Boolean constants $y_1, \dots, y_n$ such that $f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ is a Horn function.
- a) Given $f(x_1, \dots, x_n)$ in CNF, explain how to construct $g(y_1, \dots, y_n)$ in 2CNF so that the clauses of $f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ are Horn clauses if and only if $g(y_1, \dots, y_n) = 1$.
- b) Design an algorithm that decides in $O(m)$ steps whether or not all clauses of a given CNF of length $m$ can be converted into Horn clauses by complementing some subset of the variables.

► **56.** $[20]$ The satisfiability problem for a Boolean function $f(x_1, x_2, \dots, x_n)$ can be stated formally as the question of whether or not the quantified formula
$$\exists x_1\,\exists x_2\dots \exists x_n\, f(x_1, x_2, \dots, x_n)$$
is true; here ‘$\exists x_j\, \alpha$’ means, “there exists a Boolean value $x_j$ such that $\alpha$ holds.”

A much more general evaluation problem arises when we replace one or more of the existential quantifiers $\exists x_j$ by the universal quantifier $\forall x_j$, where ‘$\forall x_j\, \alpha$’ means, “for all Boolean values $x_j$, $\alpha$ holds.”

Which of the eight quantified formulas $\exists x\,\exists y\,\exists z\, f(x, y, z)$, $\exists x\,\exists y\,\forall z\, f(x, y, z)$, $\dots$, $\forall x\,\forall y\,\forall z\, f(x, y, z)$ are true when $f(x, y, z) = (x \lor y) \land (\bar{x} \lor z) \land (y \lor \bar{z})$?

► **57.** $[30]$ (B. Aspvall, M. F. Plass, and R. E. Tarjan.) Continuing exercise 56, design an algorithm that decides in linear time whether or not a given fully quantified formula $f(x_1, \dots, x_n)$ is true, when $f$ is any formula in 2CNF (any conjunction of Krom clauses).

► **58.** $[37]$ Continuing exercise 57, design an efficient algorithm that decides whether or not a given fully quantified conjunction of *Horn* clauses is true.

► **59.** $[M20]$ (D. Pehoushek and R. Fraer, 1997.) If the truth table for $f(x_1, x_2, \dots, x_n)$ has a $1$ in exactly $k$ places, show that exactly $k$ of the fully quantified formulas $\mathsf{Q}x_1\,\mathsf{Q}x_2\dots \mathsf{Q}x_n\, f(x_1, x_2, \dots, x_n)$ are true, when each $\mathsf{Q}$ is either $\exists$ or $\forall$.

**60.** $[12]$ Which of the following expressions yield the median $\langle xyz \rangle$, as defined in (43)?
- (a) $(x \land y) \oplus (y \land z) \oplus (x \land z)$.
- (b) $(x \lor y) \oplus (y \lor z) \oplus (x \lor z)$.
- (c) $(x \oplus y) \land (y \oplus z) \land (x \oplus z)$.
- (d) $(x \equiv y) \oplus (y \equiv z) \oplus (x \equiv z)$.
- (e) $(x \mathbin{\overline{\land}} y) \land (y \mathbin{\overline{\land}} z) \land (x \mathbin{\overline{\land}} z)$.
- (f) $(x \mathbin{\overline{\land}} y) \lor (y \mathbin{\overline{\land}} z) \lor (x \mathbin{\overline{\land}} z)$.

**61.** $[13]$ True or false: If $\circ$ is any one of the Boolean binary operations in Table 1, we have the distributive law $w \circ \langle xyz \rangle = \bigl\langle (w \circ x)(w \circ y)(w \circ z) \bigr\rangle$.

**62.** $[25]$ (C. Schensted.) If $f(x_1, \dots, x_n)$ is a monotone Boolean function and $n \ge 3$, prove the median expansion formula
$$f(x_1, \dots, x_n) = \bigl\langle f(x_1, x_1, x_3, x_4, \dots, x_n) f(x_1, x_2, x_2, x_4, \dots, x_n) f(x_3, x_2, x_3, x_4, \dots, x_n) \bigr\rangle.$$

**63.** $[20]$ Equation (49) shows how to compute the median of five elements via medians of three. Conversely, can we compute $\langle xyz \rangle$ with a subroutine for medians of five?

**64.** $[23]$ (S. B. Akers, Jr.) (a) Prove that a Boolean function $f(x_1, \dots, x_n)$ is monotone and self-dual if and only if it satisfies the following condition:
$$\text{For all } x = x_1\dots x_n \text{ and } y = y_1\dots y_n \text{ there exists } k \text{ such that } f(x) = x_k \text{ and } f(y) = y_k.$$
(b) Suppose $f$ is undefined for certain values, but the stated condition holds whenever both $f(x)$ and $f(y)$ are defined. Show that there is a monotone self-dual Boolean function $g$ for which $g(x) = f(x)$ whenever $f(x)$ is defined.

► **65.** $[M21]$ Any subset $X$ of $\{1, 2, \dots, n\}$ corresponds to a binary vector $x = x_1 x_2 \dots x_n$ via the rule $x_j = [j \in X]$. And any family $\mathcal{F}$ of such subsets corresponds to a Boolean function $f(x) = f(x_1, x_2, \dots, x_n)$ of $n$ variables, via the rule $f(x) = [X \in \mathcal{F}]$. Therefore

<!-- [Vol. 4A | Book Page 88 | PDF Page 105] -->
<a id="page-88"></a>

every statement about families of subsets corresponds to a statement about Boolean functions, and vice versa.

A family $\mathcal{F}$ is called *intersecting* if $X \cap Y \ne \emptyset$ whenever $X, Y \in \mathcal{F}$. An intersecting family that loses this property whenever we try to add another subset is said to be *maximal*. Prove that $\mathcal{F}$ is a maximal intersecting family if and only if the corresponding Boolean function $f$ is monotone and self-dual.

► **66.** $[M25]$ A *coterie* of $\{1, \dots, n\}$ is a family $\mathcal{C}$ of subsets called *quorums*, which have the following properties whenever $Q \in \mathcal{C}$ and $Q' \in \mathcal{C}$: (i) $Q \cap Q' \ne \emptyset$; (ii) $Q \subseteq Q'$ implies $Q = Q'$. Coterie $\mathcal{C}$ *dominates* coterie $\mathcal{C}'$ if $\mathcal{C} \ne \mathcal{C}'$ and if, for every $Q' \in \mathcal{C}'$, there is a $Q \in \mathcal{C}$ with $Q \subseteq Q'$. For example, the coterie $\{\{1, 2\}, \{2, 3\}\}$ is dominated by $\{\{1, 2\}, \{1, 3\}, \{2, 3\}\}$ and also by $\{\{2\}\}$. [Coteries were introduced in classic papers by L. Lamport, *CACM* **21** (1978), 558–565; H. Garcia-Molina and D. Barbara, *JACM* **32** (1985), 841–860. They have numerous applications to distributed system protocols, including mutual exclusion, data replication, and name servers. In these applications $\mathcal{C}$ is preferred to any coterie that it dominates.]

Prove that $\mathcal{C}$ is a nondominated coterie if and only if its quorums are the index sets of variables in the prime implicants of a monotone self-dual Boolean function $f(x_1, \dots, x_n)$. (Thus Table 2 illustrates the nondominated coteries on $\{1, 2, 3, 4\}$.)

► **67.** $[M30]$ (J. W. Milnor and C. Schensted.) A triangular grid of order $n$, illustrated here for $n = 3$, contains $(n + 2)(n + 1)/2$ points with nonnegative “barycentric coordinates” $xyz$, where $x + y + z = n$. Two points are adjacent if they differ by $\pm 1$ in exactly two coordinate positions. A point is said to lie on the $x$ side if its $x$ coordinate is zero, on the $y$ side if its $y$ coordinate is zero, or on the $z$ side if its $z$ coordinate is zero; thus each side contains $n + 1$ points. If $n > 0$, a point lies on two different sides if and only if it occupies one of the three corner positions.

![Triangular grid of order 3 with barycentric coordinates](../../assets/vol4a/fig_07_1_1_ex67_grid.png)

A “Y” is a connected set of points with at least one point on each side. Suppose each vertex of a triangular grid is covered with a white stone or a black stone. For example, the $52$ black stones in

![Triangular grid of black and white stones containing a Y](../../assets/vol4a/fig_07_1_1_ex67_stones.png)

contain a (somewhat distorted) Y; but if any of them is changed from black to white, there is a white Y instead. A moment’s thought makes it intuitively clear that, in any placement, the black stones contain a Y if and only if the white stones do not.

We can represent the color of each stone by a Boolean variable, with $0$ for white and $1$ for black. Let $Y(t) = 1$ if and only if there’s a black Y, where $t$ is a triangular grid comprising all the Boolean variables. This function $Y$ is clearly monotone; and the intuitive claim made in the preceding paragraph is equivalent to saying that $Y$ is also self-dual. The purpose of this exercise is to prove the claim rigorously, using median algebra.

Given $a, b, c \ge 0$, let $t_{abc}$ be the triangular subgrid containing all points whose coordinates $xyz$ satisfy $x \ge a$, $y \ge b$, $z \ge c$. For example, $t_{001}$ denotes all points except those on the $z$ side (the bottom row). Notice that, if $a + b + c = n$, $t_{abc}$ is the single point with coordinates $abc$; and in general, $t_{abc}$ is a triangular grid of order $n - a - b - c$.

<!-- [Vol. 4A | Book Page 89 | PDF Page 106] -->
<a id="page-89"></a>

- **a)** Prove that, if $n > 0$, $Y(t) = \langle Y(t_{100}) Y(t_{010}) Y(t_{001})\rangle$.
- **b)** If $n > 0$, let $t^*$ be the triangular grid of order $n - 1$ defined by the rule

$$t_{xyz}^* = \langle t_{(x+1)yz} t_{x(y+1)z} t_{xy(z+1)}\rangle, \qquad \text{for } x + y + z = n - 1.$$

  Prove that $Y(t) = Y(t^*)$. [In other words, $t^*$ condenses each small triangle of stones by taking the median of their colors. Repeating this process defines a *pyramid* of stones, with the top stone black if and only if there is a black Y at the bottom. It's fun to apply this condensation principle to the twisted Y above.]

**68.** *[46]* The just-barely-Y configuration shown in the previous exercise has 52 black stones. What is the largest number of black stones possible in such a configuration? (That is, how many variables can there be in a prime implicant of the function $Y(t)$?)

▶ **69.** *[M26]* (C. Schensted.) Exercise 67 expresses the $Y$ function in terms of medians. Conversely, let $f(x_1, \dots, x_n)$ be any monotone self-dual Boolean function with $m + 1$ prime implicants $p_0$, $p_1$, $\dots$, $p_m$. Prove that $f(x_1, \dots, x_n) = Y(T)$, where $T$ is any triangular grid of order $m - 1$ in which $T_{abc}$ is a variable common to $p_a$ and $p_{a+b+1}$, for $a + b + c = m - 1$. For example, when $f(w, x, y, z) = \langle xwywz\rangle$ we have $m = 3$ and

$$f(w, x, y, z) = (w \land x) \lor (w \land y) \lor (w \land z) \lor (x \land y \land z) = Y\left(\begin{smallmatrix} w \\ w\ w \\ x\ y\ z \end{smallmatrix}\right).$$

▶ **70.** *[M20]* (A. Meyerowitz, 1989.) Given any monotone self-dual Boolean function $f(x) = f(x_1, \dots, x_n)$, choose any prime implicant $x_{j_1} \land \dots \land x_{j_s}$ and let

$$g(x) = \bigl(f(x) \land [x \ne t]\bigr) \lor [x = \bar{t}],$$

where $t = t_1 \dots t_n$ is the bit vector that has $1$s in positions $\{j_1, \dots, j_s\}$. Prove that $g(x)$ is also monotone and self-dual. (Notice that $g(x)$ is equal to $f(x)$ except at the two points $t$ and $\bar{t}$.)

▶ **71.** *[M21]* Given the axioms (50), (51), and (52) of a median algebra, prove that the long distributive law (54) is a consequence of the shorter law (53).

**72.** *[M22]* Derive (58), (59), and (60) from the median laws (50)–(53).

**73.** *[M32]* (S. P. Avann.) Given a median algebra $M$, whose intervals are defined by (57) and whose corresponding median graph is defined by (61), let $d(u, v)$ denote the distance from $u$ to $v$. Also let '$[uxv]$' stand for the statement "$x$ lies on a shortest path from $u$ to $v$."
- **a)** Prove that $[uxv]$ holds if and only if $d(u, v) = d(u, x) + d(x, v)$.
- **b)** Suppose $x \in [u \mathinner{\ldotp\ldotp} v]$ and $u \in [x \mathinner{\ldotp\ldotp} y]$, where $x \ne u$ and $y \text{ --- } v$ is an edge of the graph. Show that $x \text{ --- } u$ is also an edge.
- **c)** If $x \in [u \mathinner{\ldotp\ldotp} v]$, prove $[uxv]$, by induction on $d(u, v)$.
- **d)** Conversely, prove that $[uxv]$ implies $x \in [u \mathinner{\ldotp\ldotp} v]$.

**74.** *[M21]* In a median algebra, show that $w = \langle xyz\rangle$ whenever we have $w \in [x \mathinner{\ldotp\ldotp} y]$, $w \in [x \mathinner{\ldotp\ldotp} z]$, and $w \in [y \mathinner{\ldotp\ldotp} z]$ according to definition (57).

▶ **75.** *[M36]* (M. Sholander, 1954.) Suppose $M$ is a set of points with a betweenness relation "$x$ lies between $u$ and $v$," symbolized by $[uxv]$, which satisfies the following three axioms:
- **i)** If $[uvu]$ then $u = v$.
- **ii)** If $[uxv]$ and $[xyu]$ then $[vyu]$.
- **iii)** Given $x$, $y$, and $z$, exactly one point $w = \langle xyz\rangle$ satisfies $[xwy]$, $[xwz]$, and $[ywz]$.

The object of this exercise is to prove that $M$ is a median algebra.
- **a)** Prove the majority law $\langle xxy\rangle = x$, Eq. (50).

<!-- [Vol. 4A | Book Page 90 | PDF Page 107] -->
<a id="page-90"></a>

- **b)** Prove the commutative law $\langle xyz\rangle = \langle xzy\rangle = \dots = \langle zyx\rangle$, Eq. (51).
- **c)** Prove that $[uxv]$ if and only if $x = \langle uxv\rangle$.
- **d)** If $[uxy]$ and $[uyv]$, prove that $[xyv]$.
- **e)** If $[uxv]$ and $[uyz]$ and $[vyz]$, prove that $[xyz]$. *Hint:* Construct the points $w = \langle yuv\rangle$, $p = \langle wux\rangle$, $q = \langle wvx\rangle$, $r = \langle pxz\rangle$, $s = \langle qxz\rangle$, and $t = \langle rsz\rangle$.
- **f)** Finally, deduce the short distributive law, Eq. (53): $\langle\langle xyz\rangle uv\rangle = \langle x\langle yuv\rangle\langle zuv\rangle\rangle$.

**76.** *[M33]* Derive the betweenness axioms (i), (ii), and (iii) of exercise 75, starting from the three median axioms (50), (51), and (52), letting $[uxv]$ be an abbreviation for "$x = \langle uxv\rangle$." Do not use the distributive law (53). *Hint:* See exercise 74.

**77.** *[M28]* Let $G$ be a median graph containing the edge $r \text{ --- } s$. For each edge $u \text{ --- } v$, call $u$ an *early neighbor* of $v$ if and only if $r$ is closer to $u$ than to $v$. Partition the vertices into "left" and "right" parts, where left vertices are closer to $r$ than to $s$ and right vertices are closer to $s$ than to $r$. Each right vertex $v$ has a *rank*, which is the shortest distance from $v$ to a left vertex. Similarly, each left vertex $u$ has rank $1 - d$, where $d$ is the shortest distance from $u$ to a right vertex. Thus $u$ has rank zero if it is adjacent to a right vertex, otherwise its rank is negative. Vertex $r$ clearly has rank $0$, and $s$ has rank $1$.
- **a)** Show that every vertex of rank $1$ is adjacent to exactly one vertex of rank $0$.
- **b)** Show that the set of all right vertices is convex.
- **c)** Show that the set of all vertices with rank $1$ is convex.
- **d)** Prove that steps I3–I9 of Subroutine I correctly mark all vertices of ranks $1$ and $2$.
- **e)** Prove that Algorithm H is correct.

▶ **78.** *[M26]* If the vertex $v$ is examined $k$ times in step I4 during the execution of Algorithm H, prove that the graph has at least $2^k$ vertices. *Hint:* There are $k$ ways to start a shortest path from $v$ to $a$; thus at least $k$ $1$s appear in $l(v)$.

▶ **79.** *[M27]* (R. L. Graham.) An induced *subgraph of a hypercube* is a graph whose vertices $v$ can be labeled with bit strings $l(v)$ in such a way that $u \text{ --- } v$ if and only if $l(u)$ and $l(v)$ differ in exactly one bit position. (Each label has the same length.)
- **a)** One way to define an $n$-vertex subgraph of a hypercube is to let $l(v)$ be the binary representation of $v$, for $0 \le v < n$. Show that this subgraph has exactly $f(n) = \sum_{k=0}^{n-1} \nu(k)$ edges, where $\nu(k)$ is the sideways addition function.
- **b)** Prove that $f(n) \le n \lceil\lg n\rceil / 2$.
- **c)** Prove that no $n$-vertex subgraph of a hypercube has more than $f(n)$ edges.

**80.** *[27]* A *partial cube* is an "isometric" subgraph of a hypercube, namely a subgraph in which the distances between vertices are the same as they are in the full graph. The vertices of a partial cube can therefore be labeled in such a way that the distance from $u$ to $v$ is the "Hamming distance" between $l(u)$ and $l(v)$, namely $\nu(l(u) \oplus l(v))$. Algorithm H shows that every median graph is a partial cube.
- **a)** Find an induced subgraph of the 4-cube that isn't a partial cube.
- **b)** Give an example of a partial cube that isn't a median graph.

**81.** *[16]* Is every median graph bipartite?

**82.** *[25]* (*Incremental changes in service.*) Given a sequence of vertices $(v_0, v_1, \dots, v_t)$ in a graph $G$, consider the problem of finding another sequence $(u_0, u_1, \dots, u_t)$ for which $u_0 = v_0$ and the sum

$$\bigl(d(u_0, u_1) + d(u_1, u_2) + \dots + d(u_{t-1}, u_t)\bigr) + \bigl(d(u_1, v_1) + d(u_2, v_2) + \dots + d(u_t, v_t)\bigr)$$

<!-- [Vol. 4A | Book Page 91 | PDF Page 108] -->
<a id="page-91"></a>

is minimized, where $d(u, v)$ denotes the distance from $u$ to $v$. (Each $v_k$ can be regarded as a request for a resource needed at that vertex; a server moves to $u_k$ as those requests are handled in sequence.) Prove that if $G$ is a median graph, we get an optimum solution by choosing $u_k = \langle u_{k-1} v_k v_{k+1}\rangle$ for $0 < k < t$, and $u_t = v_t$.

▶ **83.** *[38]* Generalizing exercise 82, find an efficient way to minimize

$$\bigl(d(u_0, u_1) + d(u_1, u_2) + \dots + d(u_{t-1}, u_t)\bigr) + \rho\bigl(d(u_1, v_1) + d(u_2, v_2) + \dots + d(u_t, v_t)\bigr)$$

in a median graph, given any positive ratio $\rho$.

**84.** *[30]* Write a program to find all monotone self-dual Boolean functions of five variables. What are the edges of the corresponding median graph? (Table 2 illustrates the four-variable case.)

▶ **85.** *[M22]* Theorem S tells us that every formula in 2CNF corresponds to a median set; therefore every antisymmetric digraph such as Fig. 6 also corresponds to a median set. Precisely which of those digraphs correspond to *reduced* median sets?

**86.** *[15]* If $v$, $w$, $x$, $y$, and $z$ belong to a median set $X$, does their five-element median $\langle vwxyz\rangle$, computed componentwise, always belong to $X$?

**87.** *[24]* What CI-net does the proof of Theorem F construct for the free tree (63)?

**88.** *[M21]* We can use parallel computation to condense the network (74) into

![Exercise 88 condensed CI-network](../../assets/vol4a/fig_07_1_1_ex88_ci_condensed.png)

by letting each module act at the earliest possible time. Prove that, although the network constructed in the proof of Theorem F may contain $\Omega(t^2)$ modules, it always requires at most $O(t \log t)$ levels of delay.

**89.** *[24]* When the construction (73) appends a new cluster of modules to enforce the condition $u \to v$, for some literals $u$ and $v$, prove that it preserves all previously enforced conditions $u' \to v'$.

▶ **90.** *[21]* Construct a CI-net with input bits $x_1 \dots x_t$ and output bits $y_1 \dots y_t$, where $y_1 = \dots = y_{t-1} = 0$ and $y_t = x_1 \oplus \dots \oplus x_t$. Try for only $O(\log t)$ levels of delay.

**91.** *[46]* Can a retraction mapping for the labels of every median graph of dimension $t$ be computed by a CI-net that has only $O(\log t)$ levels of delay? [This question is motivated by the existence of asymptotically optimum networks for the analogous problem of sorting; see M. Ajtai, J. Komlós, and E. Szemerédi, *Combinatorica* **3** (1983), 1–19.]

**92.** *[46]* Can a CI-net sort $n$ Boolean inputs with fewer modules than a "pure" sorting network that has no inverters?

**93.** *[M20]* Prove that every retract $X$ of a graph $G$ is an isometric subgraph of $G$. (In other words, distances in $X$ are the same as in $G$; see exercise 80.)

**94.** *[M21]* Prove that every retract $X$ of a hypercube is a set of median labels, if we suppress coordinates that are constant for all $x \in X$.

**95.** *[M25]* True or false: The set of all outputs produced by a comparator-inverter network, when the inputs range over all possible bit strings, is always a median set.

**96.** *[HM25]* Instead of insisting that the constants $w_1$, $w_2$, $\dots$, $w_n$, and $t$ in (75) must be integers, we could allow them to be arbitrary real numbers. Would that increase the number of threshold functions?

<!-- [Vol. 4A | Book Page 92 | PDF Page 109] -->
<a id="page-92"></a>

**97.** *[10]* What median/majority functions arise in (81) when $n = 2$, $w_1 = w_2 = 1$, and $t = -1$, $0$, $1$, $2$, $3$, or $4$?

**98.** *[M23]* Prove that any self-dual threshold function can be expressed in the form

$$f(x_1, x_2, \dots, x_n) = [v_1 y_1 + \dots + v_n y_n > 0],$$

where each $y_j$ is either $x_j$ or $\bar{x}_j$. For example, $2x_1 + 3x_2 + 5x_3 + 7x_4 + 11x_5 + 13x_6 \ge 21$ if and only if $2x_1 + 3x_2 + 5x_3 - 7\bar{x}_4 + 11x_5 - 13\bar{x}_6 > 0$.

▶ **99.** *[20]* (J. E. Mezei, 1961.) Prove that

$$\bigl\langle\langle x_1 \dots x_{2s-1}\rangle y_1 \dots y_{2t-2}\bigr\rangle = \langle x_1 \dots x_{2s-1} y_1^s \dots y_{2t-2}^s\rangle.$$

**100.** *[20]* True or false: If $f(x_1, \dots, x_n)$ is a threshold function, so are the functions $f(x_1, \dots, x_n) \land x_{n+1}$ and $f(x_1, \dots, x_n) \lor x_{n+1}$.

**101.** *[M23]* The *Fibonacci threshold function* $F_n(x_1, \dots, x_n)$ is defined by the formula $\langle x_1^{F_1} x_2^{F_2} \dots x_{n-1}^{F_{n-1}} x_n^{F_{n-2}}\rangle$ when $n \ge 3$; for example, $F_7(x_1, \dots, x_7) = \langle x_1 x_2 x_3^2 x_4^3 x_5^5 x_6^8 x_7^5\rangle$.
- **a)** What are the prime implicants of $F_n(x_1, \dots, x_n)$?
- **b)** Find an orthogonal DNF for $F_n(x_1, \dots, x_n)$ (see exercise 35).
- **c)** Express $F_n(x_1, \dots, x_n)$ in terms of the $Y$ function (see exercises 67 and 69).

**102.** *[M21]* The *self-dualization* of a Boolean function is defined by the formulas

$$\begin{aligned}
\hat{f}(x_0, x_1, \dots, x_n) &= \bigl(x_0 \land f(x_1, \dots, x_n)\bigr) \lor \bigl(\bar{x}_0 \land \overline{f(\bar{x}_1, \dots, \bar{x}_n)}\bigr) \\
&= \bigl(\bar{x}_0 \lor f(x_1, \dots, x_n)\bigr) \land \bigl(x_0 \lor \overline{f(\bar{x}_1, \dots, \bar{x}_n)}\bigr).
\end{aligned}$$

- **a)** If $f(x_1, \dots, x_n)$ is any Boolean function, prove that $\hat{f}$ is self-dual.
- **b)** Prove that $\hat{f}$ is a threshold function if and only if $f$ is a threshold function.

**103.** *[HM25]* Explain how to use linear programming to test whether or not a monotone, self-dual Boolean function is a threshold function, given a list of its prime implicants. Also, if it is a threshold function, explain how to minimize the size of its representation as a majority function $\langle x_1^{w_1} \dots x_n^{w_n}\rangle$.

**104.** *[25]* Apply the method of exercise 103 to find the shortest representations of the following threshold functions as majority functions: (a) $\langle x_1^2 x_2^3 x_3^5 x_4^7 x_5^{11} x_6^{13} x_7^{17} x_8^{19}\rangle$; (b) $[(x_1 x_2 x_3 x_4)_2 \ge t]$, for $0 \le t \le 16$ (17 cases); (c) $\langle x_1^{29} x_2^{25} x_3^{19} x_4^{15} x_5^{12} x_6^8 x_7^8 x_8^3 x_9^3 x_{10}\rangle$.

**105.** *[M25]* Show that the Fibonacci threshold function in exercise 101 has no shorter representation as a majority function than the one used to define it.

▶ **106.** *[M25]* The median-of-three operation $\langle x\bar{y}\bar{z}\rangle$ is true if and only if $x \ge y + z$.
- **a)** Generalizing, show that we can test the condition $(x_1 x_2 \dots x_n)_2 \ge (y_1 y_2 \dots y_n)_2 + z$ by performing a median of $2^{n+1} - 1$ Boolean variables.
- **b)** Prove that no median of fewer than $2^{n+1} - 1$ will suffice for this problem.

**107.** *[17]* Calculate $N(f)$ and $\Sigma(f)$ for the 16 functions in Table 1. (See Theorem T.)

**108.** *[M21]* Let $g(x_0, x_1, \dots, x_n)$ be a self-dual function; thus $N(g) = 2^n$ in the notation of Theorem T. Express $N(f)$ and $\Sigma(f)$ in terms of $\Sigma(g)$, when $f(x_1, \dots, x_n)$ is (a) $g(0, x_1, \dots, x_n)$; (b) $g(1, x_1, \dots, x_n)$.

**109.** *[M25]* The binary string $\alpha = a_1 \dots a_n$ is said to *majorize* the binary string $\beta = b_1 \dots b_n$, written $\alpha \succeq \beta$ or $\beta \preceq \alpha$, if $a_1 + \dots + a_k \ge b_1 + \dots + b_k$ for $0 \le k \le n$.
- **a)** Let $\bar{\alpha} = \bar{a}_1 \dots \bar{a}_n$. Show that $\alpha \succeq \beta$ if and only if $\bar{\beta} \succeq \bar{\alpha}$.

<!-- [Vol. 4A | Book Page 93 | PDF Page 110] -->
<a id="page-93"></a>

![Fig. 8. The binary majorization lattice for strings of length 5. (See exercise 109.)](../../assets/vol4a/fig_07_08_majorization_lattice.png)

**Fig. 8.** The binary majorization lattice for strings of length 5. (See exercise 109.)

- **b)** Show that any two binary strings of length $n$ have a greatest lower bound $\alpha \land \beta$, which has the property that $\alpha \succeq \gamma$ and $\beta \succeq \gamma$ if and only if $\alpha \land \beta \succeq \gamma$. Explain how to compute $\alpha \land \beta$, given $\alpha$ and $\beta$.
- **c)** Similarly, explain how to compute a least upper bound $\alpha \lor \beta$, with the property that $\gamma \succeq \alpha$ and $\gamma \succeq \beta$ if and only if $\gamma \succeq \alpha \lor \beta$.
- **d)** True or false: $\alpha \land (\beta \lor \gamma) = (\alpha \land \beta) \lor (\alpha \land \gamma)$; $\alpha \lor (\beta \land \gamma) = (\alpha \lor \beta) \land (\alpha \lor \gamma)$.
- **e)** Say that $\alpha$ *covers* $\beta$ if $\alpha \succeq \beta$ and $\alpha \ne \beta$, and if $\alpha \succeq \gamma \succeq \beta$ implies that we have either $\gamma = \alpha$ or $\gamma = \beta$. For example, Fig. 8 illustrates the covering relations between binary strings of length 5. Find a simple way to describe the strings that are covered by a given binary string.
- **f)** Show that every path $\alpha = \alpha_0, \alpha_1, \dots, \alpha_r = 0 \dots 0$ from a given string $\alpha$ to $0 \dots 0$, where $\alpha_{j-1}$ covers $\alpha_j$ for $1 \le j \le r$, has the same length $r = r(\alpha)$.
- **g)** Let $m(\alpha)$ be the number of binary strings $\beta$ with $\beta \succeq \alpha$. Prove that $m(1\alpha) = m(\alpha)$ and $m(0\alpha) = m(\alpha) + m(\alpha')$, where $\alpha'$ is $\alpha$ with its leftmost $1$ (if any) changed to $0$.
- **h)** How many strings $\alpha$ of length $n$ satisfy $\bar{\alpha} \succeq \alpha$?

**110.** *[M23]* A Boolean function is called *regular* if $x \preceq y$ implies that $f(x) \le f(y)$ for all vectors $x$ and $y$, where $\preceq$ is the majorization relation in exercise 109. Prove or disprove the following statements:
- **a)** Every regular function is monotone.
- **b)** If $f$ is a threshold function (75) for which $w_1 \ge w_2 \ge \dots \ge w_n$, $f$ is regular.
- **c)** If $f$ is as in (b) and $\Sigma(f) = (s_1, \dots, s_n)$, then $s_1 \ge s_2 \ge \dots \ge s_n$.
- **d)** If $f$ is a threshold function (75) with $s_1 \ge s_2 \ge \dots \ge s_n$, then $w_1 \ge w_2 \ge \dots \ge w_n$.

**111.** *[M36]* An *optimum coterie* for a system with working probabilities $(p_1, \dots, p_n)$ is a coterie that corresponds to a monotone self-dual function with maximum availability, among all monotone self-dual functions with $n$ variables. (See exercises 14 and 66.)
- **a)** Prove that if $1 \ge p_1 \ge \dots \ge p_n \ge \frac{1}{2}$, at least one self-dual function with maximum availability is a regular function. Describe such a function.
- **b)** Furthermore, it suffices to test the optimality of a regular self-dual function $f$ at points $y$ of the binary majorization lattice for which $f(y) = 1$ but $f(x) = 0$ for all $x$ covered by $y$.
- **c)** What coterie is optimum when some probabilities are $< \frac{1}{2}$?

<!-- [Vol. 4A | Book Page 94 | PDF Page 111] -->
<a id="page-94"></a>

▶ **112.** *[M37]* (J. Håstad.) If $f(x_1, x_2, \dots, x_m)$ is a Boolean function, let $M(f)$ be its representation as a multilinear polynomial with integer coefficients (see exercise 12). Arrange the terms in this polynomial by using Chase's sequence $\alpha_0 = 00\dots 0$, $\alpha_1 = 10\dots 0$, $\dots$, $\alpha_{2^m-1} = 11\dots 1$ to order the exponents; Chase's sequence, obtained by concatenating the sequences $A_{n0}$, $A_{(n-1)1}$, $\dots$, $A_{0n}$ of 7.2.1.3–(35), has the nice property that $\alpha_j$ is identical to $\alpha_{j+1}$ except for a slight change, either $0 \to 1$ or $01 \to 10$ or $001 \to 100$ or $10 \to 01$ or $100 \to 001$. For example, Chase's sequence is

$$0000, 1000, 0010, 0001, 0100, 1100, 1010, 1001, 0011, 0101, 0110, 1110, 1101, 1011, 0111, 1111$$

when $m = 4$, corresponding to the respective terms $1$, $x_1$, $x_3$, $x_4$, $x_2$, $x_1x_2$, $\dots$, $x_2x_3x_4$, $x_1x_2x_3x_4$; so the relevant representation of, say, $((x_1 \oplus \bar{x}_2) \land x_3) \lor (x_1 \land \bar{x}_3 \land x_4)$ is

$$x_3 - x_1x_3 + x_1x_4 - x_2x_3 + 2x_1x_2x_3 - x_1x_3x_4$$

when the terms have been arranged in this order. Now let

$$F(f) = [\text{the most significant coefficient of } M(f) \text{ is positive}].$$

For example, the most significant (final) nonzero term of $((x_1 \oplus \bar{x}_2) \land x_3) \lor (x_1 \land \bar{x}_3 \land x_4)$ is $-x_1x_3x_4$ in Chase's ordering, so $F(f) = 0$ in this case.
- **a)** Determine $F(f)$ for each of the 16 functions in Table 1.
- **b)** Show that $F(f)$ is a threshold function of the $n = 2^m$ entries $\{f_{0\dots 00}, f_{0\dots 01}, \dots, f_{1\dots 11}\}$ of the truth table for $f$. Write this function out explicitly when $m = 2$.
- **c)** Prove that, when $m$ is large, all the weights in any threshold representation of $F$ must be huge: Their absolute values must all exceed

$$\frac{3^{\binom{m}{3}} 7^{\binom{m}{4}} 15^{\binom{m}{5}} \dots (2^{m-1} - 1)^{\binom{m}{m}}}{n}\bigl(1 - O(n^{-1})\bigr) = 2^{mn/2 - n - 2(3/2)^m/\ln 2 + O((5/4)^m)}.$$

  *Hint:* Consider discrete Fourier transforms of the truth table entries.

**113.** *[24]* Show that the following three threshold operations suffice to evaluate the function $S_{2,3,6,8,9}(x_1, \dots, x_{12})$ in (91):

$$\begin{aligned}
g_1(x_1, \dots, x_{12}) &= [\nu x \ge 6] = \langle 1 x_1 \dots x_{12}\rangle; \\
g_2(x_1, \dots, x_{12}) &= [\nu x - 6g_1 \ge 2] = \langle 1^3 x_1 \dots x_{12} \bar{g}_1^6\rangle; \\
g_3(x_1, \dots, x_{12}) &= [-2\nu x + 13g_1 + 7g_2 \ge 1] = \langle 0^5 \bar{x}_1^2 \dots \bar{x}_{12}^2 g_1^{13} g_2^7\rangle.
\end{aligned}$$

Also find a four-threshold scheme that evaluates $S_{1,3,5,8}(x_1, \dots, x_{12})$.

**114.** *[20]* (D. A. Huffman.) What is the function $S_{3,6}(x, x, x, x, y, y, z)$?

**115.** *[M22]* Explain why (92) correctly computes the parity function $x_0 \oplus x_1 \oplus \dots \oplus x_{2m}$.

▶ **116.** *[HM28]* (B. Dunham and R. Fridshal, 1957.) By considering symmetric functions, one can prove that Boolean functions of $n$ variables might have many prime implicants.
- **a)** Suppose $0 \le j \le k \le n$. For which symmetric functions $f(x_1, \dots, x_n)$ is the term $x_1 \land \dots \land x_j \land \bar{x}_{j+1} \land \dots \land \bar{x}_k$ a prime implicant?
- **b)** How many prime implicants does the function $S_{3,4,5,6}(x_1, \dots, x_9)$ have?
- **c)** Let $\hat{b}(n)$ be the maximum number of prime implicants, over all symmetric Boolean functions of $n$ variables. Find a recurrence formula for $\hat{b}(n)$, and compute $\hat{b}(9)$.
- **d)** Prove that $\hat{b}(n) = \Theta(3^n/n)$.
- **e)** Show that, furthermore, there are symmetric functions $f(x_1, \dots, x_n)$ for which both $f$ and $\bar{f}$ have $\Theta(2^{3n/2}/n)$ prime implicants.

<!-- [Vol. 4A | Book Page 95 | PDF Page 112] -->
<a id="page-95"></a>

**117.** *[M26]* A disjunctive normal form is called *irredundant* if none of its implicants implies another. Let $b^*(n)$ be the maximum number of implicants in an irredundant DNF, over all Boolean functions of $n$ variables. Find a simple formula for $b^*(n)$, and determine its asymptotic value.

**118.** *[29]* How many Boolean functions $f(x_1, x_2, x_3, x_4)$ have exactly $m$ prime implicants, for $m = 0$, $1$, $\dots$?

**119.** *[M48]* Continuing the previous exercises, let $b(n)$ be the maximum number of prime implicants in a Boolean function of $n$ variables. Clearly $\hat{b}(n) \le b(n) < b^*(n)$; what is the asymptotic value of $b(n)$?

**120.** *[23]* What is the shortest DNF for the symmetric functions (a) $x_1 \oplus x_2 \oplus \dots \oplus x_n$? (b) $S_{0,1,3,4,6,7}(x_1, \dots, x_7)$? (c) Prove that every Boolean function of $n$ variables can be expressed as a DNF with at most $2^{n-1}$ prime implicants.

▶ **121.** *[M23]* The function $\langle 1(x_1 \oplus x_2) y_1 y_2 y_3\rangle$ is partially symmetric, since it is symmetric in $\{x_1, x_2\}$ and in $\{y_1, y_2, y_3\}$, but not in all five variables $\{x_1, x_2, y_1, y_2, y_3\}$.
- **a)** Exactly how many Boolean functions $f(x_1, \dots, x_m, y_1, \dots, y_n)$ are symmetric in $\{x_1, \dots, x_m\}$ and $\{y_1, \dots, y_n\}$?
- **b)** How many of those functions are monotone?
- **c)** How many of those functions are self-dual?
- **d)** How many of those functions are monotone and self-dual?

**122.** *[M25]* Continuing exercises 110 and 121, find all Boolean functions $f(x_1, x_2, x_3, y_1, y_2, y_3, y_4, y_5, y_6)$ that are simultaneously symmetric in $\{x_1, x_2, x_3\}$, symmetric in $\{y_1, y_2, \dots, y_6\}$, self-dual, and regular. Which of them are threshold functions?

**123.** *[46]* Determine the exact number of self-dual Boolean functions of ten variables that are threshold functions.

**124.** *[20]* Find a Boolean function of four variables that is equivalent to 767 other functions, under the ground rules of Table 5.

**125.** *[18]* Which of the function classes in (95) are canalizing?

**126.** *[23]* (a) Show that a Boolean function is canalizing if and only if its sets of prime implicants and prime clauses have a certain simple property. (b) Show that a Boolean function is canalizing if and only if its Chow parameters $N(f)$ and $\Sigma(f)$ have a certain simple property (see Theorem T). (c) Define the Boolean vectors

$$\lor(f) = \bigvee \{x \mid f(x) = 1\} \qquad \text{and} \qquad \land(f) = \bigwedge \{x \mid f(x) = 1\};$$

by analogy with the integer vector $\Sigma(f)$. Show that it's possible to decide whether or not $f$ is canalizing, given only the four vectors $\lor(f)$, $\lor(\bar{f})$, $\land(f)$, and $\land(\bar{f})$.

**127.** *[M25]* Which canalizing functions are (a) self-dual? (b) definite Horn functions?

▶ **128.** *[20]* Find a noncanalizing $f(x_1, \dots, x_n)$ that is true at exactly two points.

**129.** *[M25]* How many different canalizing functions of $n$ variables exist?

**130.** *[M21]* According to Table 3, there are 168 monotone Boolean functions of four variables. But some of them, like $x \land y$, depend on only three variables or fewer.
- **a)** How many 4-variable monotone Boolean functions actually involve each variable?
- **b)** How many of those functions are distinct under permutation, as in Table 4?

**131.** *[HM42]* Table 3 makes it clear that there are many more Horn functions than Krom functions. What is the asymptotic number, as $n \to \infty$?

<!-- [Vol. 4A | Book Page 96 | PDF Page 113] -->
<a id="page-96"></a>

▶ **132.** *[HM30]* The Boolean function $g(x) = g(x_1, \dots, x_n)$ is called *affine* if it can be written in the form $y_0 \oplus (x_1 \land y_1) \oplus \dots \oplus (x_n \land y_n) = (y_0 + x \cdot y) \bmod 2$ for some Boolean constants $y_0$, $y_1$, $\dots$, $y_n$.
- **a)** Given any Boolean function $f(x)$, show that some affine function agrees with $f(x)$ at $2^{n-1} + 2^{n/2-1}$ or more points $x$. *Hint:* Let $s(y) = \sum_x (-1)^{f(x) + x \cdot y}$, and prove that $\sum_y s(y)s(y \oplus z) = 2^{2n}[z = 0\dots 0]$ for all vectors $z$.
- **b)** The Boolean function $f(x)$ is called *bent* if no affine function agrees with it at more than $2^{n-1} + 2^{n/2-1}$ points. Prove that

$$(x_1 \land x_2) \oplus (x_3 \land x_4) \oplus \dots \oplus (x_{n-1} \land x_n) \oplus h(x_2, x_4, \dots, x_n)$$

  is a bent function, when $n$ is even and $h(y_1, y_2, \dots, y_{n/2})$ is arbitrary.
- **c)** Prove that $f(x)$ is a bent function if and only if

$$\sum_x \bigl(f(x) \oplus f(x \oplus y)\bigr) = 2^{n-1} \qquad \text{for all } y \ne 0\dots 0.$$

- **d)** If a bent function $f(x_1, \dots, x_n)$ is represented by a multilinear polynomial mod $2$ as in (19), show that it never contains the term $x_1 \dots x_r$ when $r > n/2 > 1$.

▶ **133.** *[20]* (Mark A. Smith, 1990.) Suppose we flip $n$ independent coins to get $n$ random bits, where the $k$th coin produces bit $1$ with probability $p_k$. Find a way to choose $(p_1, \dots, p_n)$ so that $f(x_1, \dots, x_n) = 1$ with probability $(t_0 t_1 \dots t_{2^n-1})_2 / (2^{2^n} - 1)$, where $t_0 t_1 \dots t_{2^n-1}$ is the truth table of the Boolean function $f$. (Thus, $n$ suitable random coins can generate a probability with $2^n$-bit precision.)

> *By and large the minimization of switching components*  
> *outweighs all other engineering considerations*  
> *in designing economical logic circuits.*  
> — H. A. CURTIS, *A New Approach to the Design of Switching Circuits* (1962)

> *He must be a great calculator indeed who succeeds.*  
> *Simplify, simplify.*  
> — HENRY D. THOREAU, *Walden; or, Life in the Woods* (1854)
