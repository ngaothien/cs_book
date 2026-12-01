<!-- [Vol. 4A | Book Page 281 | PDF Page 298] -->
<a id="page-281"></a>

# 7.2. GENERATING ALL POSSIBILITIES

> *All present or accounted for, sir.*  
> — Traditional American military saying

> *All present and correct, sir.*  
> — Traditional British military saying

## 7.2.1. Generating Basic Combinatorial Patterns

OUR GOAL in this section is to study methods for running through all of the possibilities in some combinatorial universe, because we often face problems in which an exhaustive examination of all cases is necessary or desirable. For example, we might want to look at all permutations of a given set.

Some authors call this the task of *enumerating* all of the possibilities; but that's not quite the right word, because "enumeration" most often means that we merely want to *count* the total number of cases, not that we actually want to look at them all. If somebody asks you to enumerate the permutations of $\{1, 2, 3\}$, you are quite justified in replying that the answer is $3! = 6$; you needn't give the more complete answer $\{123, 132, 213, 231, 312, 321\}$.

Other authors speak of *listing* all the possibilities; but that's not such a great word either. No sensible person would want to make a list of the $10! = 3{,}628{,}800$ permutations of $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$ by printing them out on thousands of sheets of paper, nor even by writing them all in a computer file. All we really want is to have them present momentarily in some data structure, so that a program can examine each permutation one at a time.

So we will speak of *generating* all of the combinatorial objects that we need, and *visiting* each object in turn. Just as we studied algorithms for tree traversal in Section 2.3.1, where the goal was to visit every node of a tree, we turn now to algorithms that systematically traverse a combinatorial space of possibilities.

> *He's got 'em on the list —*  
> *he's got 'em on the list;*  
> *And they'll none of 'em be missed —*  
> *they'll none of 'em be missed.*  
> — WILLIAM S. GILBERT, *The Mikado* (1885)

### 7.2.1.1. Generating all $n$-tuples

Let's start small, by considering how to run through all $2^n$ strings that consist of $n$ binary digits. Equivalently, we want to visit all $n$-tuples $(a_1, \ldots, a_n)$ where each $a_j$ is either $0$ or $1$. This task is also, in essence, equivalent to examining all subsets of a given set $\{x_1, \ldots, x_n\}$, because we can say that $x_j$ is in the subset if and only if $a_j = 1$.

Of course such a problem has an absurdly simple solution. All we need to do is start with the binary number $(0\ldots 00)_2 = 0$ and repeatedly add $1$ until we reach $(1\ldots 11)_2 = 2^n - 1$. We will see, however, that even this utterly trivial problem has astonishing points of interest when we look into it more deeply. And our study of $n$-tuples will pay off later when we turn to the generation of more difficult kinds of patterns.

<!-- [Vol. 4A | Book Page 282 | PDF Page 299] -->
<a id="page-282"></a>

In the first place, we can see that the binary-notation trick extends to other kinds of $n$-tuples. If we want, for example, to generate all $(a_1, \ldots, a_n)$ in which each $a_j$ is one of the decimal digits $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$, we can simply count from $(0\ldots 00)_{10} = 0$ to $(9\ldots 99)_{10} = 10^n - 1$ in the decimal number system. And if we want more generally to run through all cases in which

$$0 \le a_j < m_j \qquad \text{for } 1 \le j \le n, \tag{1}$$

where the upper limits $m_j$ might be different in different components of the vector $(a_1, \ldots, a_n)$, the task is essentially the same as repeatedly adding unity to the number

$$\left[\begin{matrix} a_1, & a_2, & \ldots, & a_n \\ m_1, & m_2, & \ldots, & m_n \end{matrix}\right] \tag{2}$$

in a mixed-radix number system; see Eq. 4.1–(9) and exercise 4.3.1–9.

We might as well pause to describe the process more formally:

**Algorithm M** (*Mixed-radix generation*). This algorithm visits all $n$-tuples that satisfy (1), by repeatedly adding $1$ to the mixed-radix number in (2) until overflow occurs. Auxiliary variables $a_0$ and $m_0$ are introduced for convenience.

- **M1.** [Initialize.] Set $a_j \leftarrow 0$ for $0 \le j \le n$, and set $m_0 \leftarrow 2$.
- **M2.** [Visit.] Visit the $n$-tuple $(a_1, \ldots, a_n)$. (The program that wants to examine all $n$-tuples now does its thing.)
- **M3.** [Prepare to add one.] Set $j \leftarrow n$.
- **M4.** [Carry if necessary.] If $a_j = m_j - 1$, set $a_j \leftarrow 0$, $j \leftarrow j - 1$, and repeat this step.
- **M5.** [Increase, unless done.] If $j = 0$, terminate the algorithm. Otherwise set $a_j \leftarrow a_j + 1$ and go back to step M2. $\blacksquare$

Algorithm M is simple and straightforward, but we shouldn't forget that nested loops are even simpler, when $n$ is a fairly small constant. When $n = 4$, we could for example write out the following instructions:

$$\begin{aligned}
&\text{For } a_1 = 0, 1, \ldots, m_1 - 1 \text{ (in this order) do the following:} \\
&\quad\text{For } a_2 = 0, 1, \ldots, m_2 - 1 \text{ (in this order) do the following:} \\
&\quad\quad\text{For } a_3 = 0, 1, \ldots, m_3 - 1 \text{ (in this order) do the following:} \\
&\quad\quad\quad\text{For } a_4 = 0, 1, \ldots, m_4 - 1 \text{ (in this order) do the following:} \\
&\quad\quad\quad\quad\text{Visit } (a_1, a_2, a_3, a_4).
\end{aligned} \tag{3}$$

These instructions are equivalent to Algorithm M, and they are easily expressed in any programming language.

#### Gray binary code

Algorithm M runs through all $(a_1, \ldots, a_n)$ in lexicographic order, as in a dictionary. But there are many situations in which we prefer to visit those $n$-tuples in some other order. The most famous alternative arrangement is the so-called Gray binary code, which lists all $2^n$ strings of $n$ bits in such a way

<!-- [Vol. 4A | Book Page 283 | PDF Page 300] -->
<a id="page-283"></a>

![Fig. 30. (a) Lexicographic binary code. (b) Gray binary code.](../../assets/vol4a/fig_07_2_1_1_30.png)

that only one bit changes each time, in a simple and regular way. For example, the Gray binary code for $n = 4$ is

$$\begin{gathered}
0000, 0001, 0011, 0010, 0110, 0111, 0101, 0100, \\
1100, 1101, 1111, 1110, 1010, 1011, 1001, 1000.
\end{gathered} \tag{4}$$

Such codes are especially important in applications where analog information is being converted to digital or vice versa. For example, suppose we want to identify our current position on a rotating disk that has been divided into 16 sectors, using four sensors that each distinguish black from white. If we use lexicographic order to mark the tracks from $0000$ to $1111$, as in Fig. 30(a), wildly inaccurate measurements can occur at the boundaries between sectors; but the code in Fig. 30(b) never gives a bad reading.

Gray binary code can be defined in many equivalent ways. For example, if $\Gamma_n$ stands for the Gray binary sequence of $n$-bit strings, we can define $\Gamma_n$ recursively by the two rules

$$\begin{aligned}
\Gamma_0 &= \epsilon; \\
\Gamma_{n+1} &= 0\Gamma_n,\;\; 1\Gamma_n^R.
\end{aligned} \tag{5}$$

Here $\epsilon$ denotes the empty string, $0\Gamma_n$ denotes the sequence $\Gamma_n$ with $0$ prefixed to each string, and $1\Gamma_n^R$ denotes the sequence $\Gamma_n$ in *reverse order* with $1$ prefixed to each string. Since the last string of $\Gamma_n$ equals the first string of $\Gamma_n^R$, it is clear from (5) that exactly one bit changes in every step of $\Gamma_{n+1}$ if $\Gamma_n$ enjoys the same property.

Another way to define the sequence $\Gamma_n = g(0), g(1), \ldots, g(2^n - 1)$ is to give an explicit formula for its individual elements $g(k)$. Indeed, since $\Gamma_{n+1}$ begins with $0\Gamma_n$, the infinite sequence

$$\begin{aligned}
\Gamma_\infty &= g(0), g(1), g(2), g(3), g(4), \ldots \\
&= (0)_2, (1)_2, (11)_2, (10)_2, (110)_2, \ldots
\end{aligned} \tag{6}$$

is a permutation of all the nonnegative integers, if we regard each string of $0$s and $1$s as a binary integer with optional leading $0$s. Then $\Gamma_n$ consists of the first $2^n$ elements of (6), converted to $n$-bit strings by inserting $0$s at the left if needed.

<!-- [Vol. 4A | Book Page 284 | PDF Page 301] -->
<a id="page-284"></a>

When $k = 2^n + r$, where $0 \le r < 2^n$, relation (5) tells us that $g(k)$ is equal to $2^n + g(2^n - 1 - r)$. Therefore we can prove by induction on $n$ that the integer $k$ whose binary representation is $(\ldots b_2 b_1 b_0)_2$ has a Gray binary equivalent $g(k)$ with the representation $(\ldots a_2 a_1 a_0)_2$, where

$$a_j = b_j \oplus b_{j+1}, \qquad \text{for } j \ge 0. \tag{7}$$

(See exercise 6.) For example, $g\bigl((111001000011)_2\bigr) = (100101100010)_2$. Conversely, if $g(k) = (\ldots a_2 a_1 a_0)_2$ is given, we can find $k = (\ldots b_2 b_1 b_0)_2$ by inverting the system of equations (7), obtaining

$$b_j = a_j \oplus a_{j+1} \oplus a_{j+2} \oplus \cdots, \qquad \text{for } j \ge 0; \tag{8}$$

this infinite sum is really finite because $a_{j+t} = 0$ for all large $t$.

One of the many pleasant consequences of Eq. (7) is that $g(k)$ can be computed very easily with bitwise arithmetic:

$$g(k) = k \oplus \lfloor k/2 \rfloor. \tag{9}$$

Similarly, the inverse function in (8) satisfies

$$g^{[-1]}(l) = l \oplus \lfloor l/2 \rfloor \oplus \lfloor l/4 \rfloor \oplus \cdots; \tag{10}$$

this function, however, requires more computation (see exercise 7.1.3–117). We can also deduce from (7) that, if $k$ and $k'$ are any nonnegative integers,

$$g(k \oplus k') = g(k) \oplus g(k'). \tag{11}$$

Yet another consequence is that the $(n+1)$-bit Gray binary code can be written

$$\Gamma_{n+1} = 0\Gamma_n,\;\; (0\Gamma_n) \oplus 110\ldots 0;$$

this pattern is evident, for example, in (4). Comparing with (5), we see that reversing the order of Gray binary code is equivalent to complementing the first bit:

$$\Gamma_n^R = \Gamma_n \oplus 1\overbrace{0\ldots 0}^{n-1}, \quad\text{also written } \Gamma_n \oplus 10^{n-1}. \tag{12}$$

The exercises below show that the function $g(k)$ defined in (7), and its inverse $g^{[-1]}$ defined in (8), have many further properties and applications of interest. Sometimes we think of these as functions taking binary strings to binary strings; at other times we regard them as functions from integers to integers, via binary notation, with leading zeros irrelevant.

Gray binary code is named after Frank Gray, a physicist who became famous for helping to devise the method long used for compatible color television broadcasting [*Bell System Tech. J.* **13** (1934), 464–515]. He invented $\Gamma_n$ for applications to pulse code modulation, a method for analog transmission of digital signals [see *Bell System Tech. J.* **30** (1951), 38–40; *U.S. Patent 2632058* (17 March 1953); W. R. Bennett, *Introduction to Signal Transmission* (1971), 238–240]. But the idea of "Gray binary code" was known long before he worked on it; for example, it appeared in *U.S. Patent 2307868* by George Stibitz (12 January 1943). More significantly, $\Gamma_5$ was used in a telegraph machine demonstrated in 1878 by Émile Baudot, after whom the term "baud" was later named. At

<!-- [Vol. 4A | Book Page 285 | PDF Page 302] -->
<a id="page-285"></a>

about the same time, a similar but less systematic code for telegraphy was independently devised by Otto Schäffler [see *Journal Télégraphique* **4** (1878), 252–253; *Annales Télégraphiques* **6** (1879), 361, 382–383].\*

In fact, Gray binary code is implicitly present in a classic toy that has fascinated people for centuries, now generally known as the "Chinese ring puzzle" in English, although Englishmen used to call it the "tiring irons." Figure 31 shows a seven-ring example. The challenge is to remove the rings from the bar, and the rings are interlocked in such a way that only two basic types of move are possible (although this may not be immediately apparent from the illustration):

- a) The rightmost ring can be removed or replaced at any time;
- b) Any other ring can be removed or replaced if and only if the ring to its right is on the bar and all rings to the right of that one are off.

We can represent the current state of the puzzle in binary notation, writing $1$ if a ring is on the bar and $0$ if it is off; thus Fig. 31 shows the rings in state $1011000$. (The second ring from the left is encoded as $0$, because it lies entirely above the bar.)

![Fig. 31. The Chinese ring puzzle.](../../assets/vol4a/fig_07_2_1_1_31.png)

A French magistrate named Louis Gros demonstrated an explicit connection between Chinese rings and binary numbers, in a booklet called *Théorie du Baguenodier* [sic] (Lyon: Aimé Vingtrinier, 1872) that was published anonymously. If the rings are in state $a_{n-1}\ldots a_0$, and if we define the binary number $k = (b_{n-1}\ldots b_0)_2$ by Eq. (8), he showed that exactly $k$ more steps are necessary and sufficient to solve the puzzle. Thus Gros is the true inventor of Gray binary code.

> *Certainly no home should be without*  
> *this fascinating, historic, and instructive puzzle.*  
> — HENRY E. DUDENEY (1901)

When the rings are in any state other than $00\ldots 0$ or $10\ldots 0$, exactly two moves are possible, one of type (a) and one of type (b). Only one of these moves advances toward the desired goal; the other is a step backward that will need to be undone. A type (a) move changes $k$ to $k \oplus 1$; thus we want to do it when $k$ is odd, since this will decrease $k$. A type (b) move from a position that ends in $(10^{j-1})_2$ for $1 \le j < n$ changes $k$ to $k \oplus (1^{j+1})_2 = k \oplus (2^{j+1} - 1)$. [In this formula '$1^{j+1}$' stands for $j+1$ repetitions of '$1$', but '$2^{j+1}$' denotes a power of $2$.] When

---
\* Some authors have asserted that Gray code was invented by Elisha Gray, who developed a printing telegraph machine at the same time as Baudot and Schäffler. Such claims are untrue, although Elisha did get a raw deal with respect to priority for inventing the telephone [see L. W. Taylor, *Amer. Physics Teacher* **5** (1937), 243–251].

<!-- [Vol. 4A | Book Page 286 | PDF Page 303] -->
<a id="page-286"></a>

$k$ is even, we want $k \oplus (2^{j+1} - 1)$ to equal $k - 1$, which means that $k$ must be a multiple of $2^j$ but not a multiple of $2^{j+1}$; in other words,

$$j = \rho(k), \tag{13}$$

where $\rho$ is the "ruler function" of Eq. 7.1.3–(44). Therefore the rings follow a nice pattern when the puzzle is solved properly: If we number them $0, 1, \ldots, n - 1$ (starting at the free end), the sequence of ring moves on or off the bar is the sequence of numbers that ends with $\ldots, \rho(4), \rho(3), \rho(2), \rho(1)$.

Going backwards, successively putting rings on or off until we reach the ultimate state $10\ldots 0$ (which, as John Wallis observed in 1693, is more difficult to reach than the supposedly harder state $11\ldots 1$), yields an algorithm for counting in Gray binary code:

**Algorithm G** (*Gray binary generation*). This algorithm visits all binary $n$-tuples $(a_{n-1}, \ldots, a_1, a_0)$ by starting with $(0, \ldots, 0, 0)$ and changing only one bit at a time, also maintaining a parity bit $a_\infty$ such that

$$a_\infty = a_{n-1} \oplus \cdots \oplus a_1 \oplus a_0. \tag{14}$$

It successively complements bits $\rho(1), \rho(2), \rho(3), \ldots, \rho(2^n - 1)$ and then stops.

- **G1.** [Initialize.] Set $a_j \leftarrow 0$ for $0 \le j < n$; also set $a_\infty \leftarrow 0$.
- **G2.** [Visit.] Visit the $n$-tuple $(a_{n-1}, \ldots, a_1, a_0)$.
- **G3.** [Change parity.] Set $a_\infty \leftarrow 1 - a_\infty$.
- **G4.** [Choose $j$.] If $a_\infty = 1$, set $j \leftarrow 0$. Otherwise let $j \ge 1$ be minimum such that $a_{j-1} = 1$. (After the $k$th time we have performed this step, $j = \rho(k)$.)
- **G5.** [Complement coordinate $j$.] Terminate if $j = n$; otherwise set $a_j \leftarrow 1 - a_j$ and return to G2. $\blacksquare$

The parity bit $a_\infty$ comes in handy if we are computing a sum like

$$\begin{gathered}
X_{000} - X_{001} - X_{010} + X_{011} - X_{100} + X_{101} + X_{110} - X_{111} \\
\text{or} \qquad X_\emptyset - X_a - X_b + X_{ab} - X_c + X_{ac} + X_{bc} - X_{abc},
\end{gathered}$$

where the sign depends on the parity of a binary string or the number of elements in a subset. Such sums arise frequently in "inclusion-exclusion" formulas such as Eq. 1.3.3–(29). The parity bit is also necessary, for efficiency: Without it we could not easily choose between the two ways of determining $j$, which correspond to performing a type (a) or type (b) move in the Chinese ring puzzle. But the most important feature of Algorithm G is that step G5 makes only a single coordinate change. Therefore only a simple change is usually needed to the terms $X$ that we are summing, or to whatever other structures we are concerned with as we visit each $n$-tuple.

> *It is impossible, of course, to remove all ambiguity in the lowest-order digit*  
> *except by a scheme like one the Irish railways are said to have used*  
> *of removing the last car of every train*  
> *because it is too susceptible to collision damage.*  
> — G. R. STIBITZ and J. A. LARRIVEE, *Mathematics and Computers* (1957)

<!-- [Vol. 4A | Book Page 287 | PDF Page 304] -->
<a id="page-287"></a>

![Fig. 32. Walsh functions w_k(x) for 0 <= k < 8, with the analogous trigonometric functions sqrt(2) cos(k pi x) shown in gray for comparison.](../../assets/vol4a/fig_07_2_1_1_32.png)

Another key property of Gray binary code was discovered by J. L. Walsh in connection with an important sequence of functions now known as *Walsh functions* [see *Amer. J. Math.* **45** (1923), 5–24]. Let $w_0(x) = 1$ for all real numbers $x$, and

$$w_k(x) = (-1)^{\lfloor 2x \rfloor \lceil k/2 \rceil} w_{\lfloor k/2 \rfloor}(2x), \qquad \text{for } k > 0. \tag{15}$$

For example, $w_1(x) = (-1)^{\lfloor 2x \rfloor}$ changes sign whenever $x$ is an integer or an integer plus $\frac{1}{2}$. It follows that $w_k(x) = w_k(x + 1)$ for all $k$, and that $w_k(x) = \pm 1$ for all $x$. More significantly, $w_k(0) = 1$ and $w_k(x)$ *has exactly $k$ sign changes in the interval $(0 \mathinner{.\,.} 1)$*, so that it approaches $(-1)^k$ as $x$ approaches $1$ from the left. Therefore $w_k(x)$ behaves rather like a trigonometric function $\cos k\pi x$ or $\sin k\pi x$, and we can represent other functions as a linear combination of Walsh functions in much the same way as they are traditionally represented as Fourier series. This fact, together with the simple discrete nature of $w_k(x)$, makes Walsh functions extremely useful in computer calculations related to information transmission, image processing, and many other applications.

Figure 32 shows the first eight Walsh functions together with their trigonometric cousins. Engineers commonly call $w_k(x)$ the Walsh function of *sequency* $k$, by analogy with the fact that $\cos k\pi x$ and $\sin k\pi x$ have *frequency* $k/2$. [See, for example, the book *Sequency Theory: Foundations and Applications* (New York: Academic Press, 1977), by H. F. Harmuth.]

<!-- [Vol. 4A | Book Page 288 | PDF Page 305] -->
<a id="page-288"></a>

Although Eq. (15) may look formidable at first glance, it actually provides an easy way to see by induction why $w_k(x)$ has exactly $k$ sign changes as claimed. If $k$ is even, say $k = 2l$, we have $w_{2l}(x) = w_l(2x)$ for $0 \le x < \frac{1}{2}$; the effect is simply to compress the function $w_l(x)$ into half the space, so $w_{2l}(x)$ has accumulated $l$ sign changes so far. Then $w_{2l}(x) = (-1)^l w_l(2x) = (-1)^l w_l(2x - 1)$ in the range $\frac{1}{2} \le x < 1$; this concatenates another copy of $w_l(2x)$, flipping the sign if necessary to avoid a sign change at $x = \frac{1}{2}$. The function $w_{2l+1}(x)$ is similar, but it *forces* a sign change when $x = \frac{1}{2}$.

What does this have to do with Gray binary code? Walsh discovered that his functions could all be expressed neatly in terms of simpler functions called *Rademacher functions* [Hans Rademacher, *Math. Annalen* **87** (1922), 112–138],

$$r_k(x) = (-1)^{\lfloor 2^k x \rfloor}, \tag{16}$$

which take the value $(-1)^{c_{-k}}$ when $(\ldots c_2 c_1 c_0 . c_{-1} c_{-2}\ldots)_2$ is the binary representation of $x$. Indeed, we have $w_1(x) = r_1(x)$, $w_2(x) = r_1(x)r_2(x)$, $w_3(x) = r_2(x)$, and in general

$$w_k(x) = \prod_{j\ge 0} r_{j+1}(x)^{b_j \oplus b_{j+1}} \qquad \text{when } k = (\ldots b_2 b_1 b_0)_2. \tag{17}$$

(See exercise 33.) Thus the exponent of $r_{j+1}(x)$ in $w_k(x)$ is the $j$th bit of the Gray binary number $g(k)$, according to (7), and we have

$$w_k(x) = r_{\rho(k)+1}(x)\, w_{k-1}(x), \qquad \text{for } k > 0. \tag{18}$$

Equation (17) implies the handy formula

$$w_k(x) w_{k'}(x) = w_{k \oplus k'}(x), \tag{19}$$

which is much simpler than the corresponding product formulas for sines and cosines. This identity follows easily because $r_j(x)^2 = 1$ for all $j$ and $x$, hence $r_j(x)^{a \oplus b} = r_j(x)^{a+b}$. It implies in particular that $w_k(x)$ is *orthogonal* to $w_{k'}(x)$ when $k \ne k'$, in the sense that the average value of $w_k(x) w_{k'}(x)$ is zero. We also can use (17) to define $w_k(x)$ for fractional values of $k$ like $1/2$ or $13/8$.

The *Walsh transform* of $2^n$ numbers $(X_0, \ldots, X_{2^n-1})$ is the vector defined by the equation $(x_0, \ldots, x_{2^n-1})^T = W_n(X_0, \ldots, X_{2^n-1})^T$, where $W_n$ is the $2^n \times 2^n$ matrix having $w_j(k/2^n)$ in row $j$ and column $k$, for $0 \le j, k < 2^n$. For example, Fig. 32 tells us that the Walsh transform when $n = 3$ is

$$\begin{pmatrix}
x_{000} \\ x_{001} \\ x_{010} \\ x_{011} \\ x_{100} \\ x_{101} \\ x_{110} \\ x_{111}
\end{pmatrix} = \begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} \\
1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 1 & 1 \\
1 & 1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} \\
1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} & 1 \\
1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 & 1 & \bar{1} \\
1 & \bar{1} & 1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 \\
1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1}
\end{pmatrix} \begin{pmatrix}
X_{000} \\ X_{001} \\ X_{010} \\ X_{011} \\ X_{100} \\ X_{101} \\ X_{110} \\ X_{111}
\end{pmatrix}. \tag{20}$$

<!-- [Vol. 4A | Book Page 289 | PDF Page 306] -->
<a id="page-289"></a>

(Here $\bar{1}$ stands for $-1$, and the subscripts are conveniently regarded as binary strings $000$–$111$ instead of as the integers $0$–$7$.) The *Hadamard transform* is defined similarly, but with the matrix $H_n$ in place of $W_n$, where $H_n$ has $(-1)^{j\cdot k}$ in row $j$ and column $k$; here '$j \cdot k$' denotes the dot product $a_{n-1}b_{n-1} + \cdots + a_0 b_0$ of the binary representations $j = (a_{n-1}\ldots a_0)_2$ and $k = (b_{n-1}\ldots b_0)_2$. For example, the Hadamard transform for $n = 3$ is

$$\begin{pmatrix}
x'_{000} \\ x'_{001} \\ x'_{010} \\ x'_{011} \\ x'_{100} \\ x'_{101} \\ x'_{110} \\ x'_{111}
\end{pmatrix} = \begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} \\
1 & 1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} \\
1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} & 1 \\
1 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} \\
1 & \bar{1} & 1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 \\
1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 1 & 1 \\
1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 & 1 & \bar{1}
\end{pmatrix} \begin{pmatrix}
X_{000} \\ X_{001} \\ X_{010} \\ X_{011} \\ X_{100} \\ X_{101} \\ X_{110} \\ X_{111}
\end{pmatrix}. \tag{21}$$

This is the same as the discrete Fourier transform on an $n$-dimensional cube, Eq. 4.6.4–(38), and we can evaluate it quickly "in place" by adapting the method of Yates discussed in Section 4.6.4:

| Given | First step | Second step | Third step |
|:---:|:---:|:---:|:---:|
| $X_{000}$ | $X_{000}+X_{001}$ | $X_{000}+X_{001}+X_{010}+X_{011}$ | $X_{000}+X_{001}+X_{010}+X_{011}+X_{100}+X_{101}+X_{110}+X_{111}$ |
| $X_{001}$ | $X_{000}-X_{001}$ | $X_{000}-X_{001}+X_{010}-X_{011}$ | $X_{000}-X_{001}+X_{010}-X_{011}+X_{100}-X_{101}+X_{110}-X_{111}$ |
| $X_{010}$ | $X_{010}+X_{011}$ | $X_{000}+X_{001}-X_{010}-X_{011}$ | $X_{000}+X_{001}-X_{010}-X_{011}+X_{100}+X_{101}-X_{110}-X_{111}$ |
| $X_{011}$ | $X_{010}-X_{011}$ | $X_{000}-X_{001}-X_{010}+X_{011}$ | $X_{000}-X_{001}-X_{010}+X_{011}+X_{100}-X_{101}-X_{110}+X_{111}$ |
| $X_{100}$ | $X_{100}+X_{101}$ | $X_{100}+X_{101}+X_{110}+X_{111}$ | $X_{000}+X_{001}+X_{010}+X_{011}-X_{100}-X_{101}-X_{110}-X_{111}$ |
| $X_{101}$ | $X_{100}-X_{101}$ | $X_{100}-X_{101}+X_{110}-X_{111}$ | $X_{000}-X_{001}+X_{010}-X_{011}-X_{100}+X_{101}-X_{110}+X_{111}$ |
| $X_{110}$ | $X_{110}+X_{111}$ | $X_{100}+X_{101}-X_{110}-X_{111}$ | $X_{000}+X_{001}-X_{010}-X_{011}-X_{100}-X_{101}+X_{110}+X_{111}$ |
| $X_{111}$ | $X_{110}-X_{111}$ | $X_{100}-X_{101}-X_{110}+X_{111}$ | $X_{000}-X_{001}-X_{010}+X_{011}-X_{100}+X_{101}+X_{110}-X_{111}$ |

Notice that the rows of $H_3$ are a permutation of the rows of $W_3$. This is true in general, so we can obtain the Walsh transform by permuting the elements of the Hadamard transform. Exercise 36 discusses the details.

#### Going faster

When we're running through $2^n$ possibilities, we usually want to reduce the computation time as much as possible. Algorithm G needs to complement only one bit $a_j$ per visit to $(a_{n-1}, \ldots, a_0)$, but it loops in step G4 while choosing an appropriate value of $j$. Another approach has been suggested by Gideon Ehrlich [*JACM* **20** (1973), 500–513], who introduced the notion of *loopless* combinatorial generation: With a loopless algorithm, the number of operations performed between successive visits is required to be bounded in advance, so there never is a long wait before a new pattern has been generated.

We learned some tricks in Section 7.1.3 about quick ways to determine the number of leading or trailing $0$s in a binary number. Those methods could be used in step G4 to make Algorithm G loopless, assuming that $n$ isn't unreasonably large. But Ehrlich's method is quite different, and much more versatile, so it provides us with a new weapon in our arsenal of techniques for efficient computation. Here is how his approach can be used to generate binary $n$-tuples [see Bitner, Ehrlich, and Reingold, *CACM* **19** (1976), 517–521]:

<!-- [Vol. 4A | Book Page 290 | PDF Page 307] -->
<a id="page-290"></a>

**Algorithm L** (*Loopless Gray binary generation*). This algorithm, like Algorithm G, visits all binary $n$-tuples $(a_{n-1}, \ldots, a_0)$ in the order of the Gray binary code. But instead of maintaining a parity bit, it uses an array of "focus pointers" $(f_n, \ldots, f_0)$, whose significance is discussed below.

- **L1.** [Initialize.] Set $a_j \leftarrow 0$ and $f_j \leftarrow j$ for $0 \le j < n$; also set $f_n \leftarrow n$. (A loopless algorithm is allowed to have loops in its initialization step, as long as the initial setup is reasonably efficient; after all, every program needs to be loaded and launched.)
- **L2.** [Visit.] Visit the $n$-tuple $(a_{n-1}, \ldots, a_1, a_0)$.
- **L3.** [Choose $j$.] Set $j \leftarrow f_0$, $f_0 \leftarrow 0$. (If this is the $k$th time we are performing the present step, $j$ is now equal to $\rho(k)$.) Terminate if $j = n$; otherwise set $f_j \leftarrow f_{j+1}$ and $f_{j+1} \leftarrow j + 1$.
- **L4.** [Complement coordinate $j$.] Set $a_j \leftarrow 1 - a_j$ and return to L2. $\blacksquare$

For example, the computation proceeds as follows when $n = 4$. Elements $a_j$ have been underlined in this table if the corresponding bit $b_j$ is $1$ in the binary string $b_3 b_2 b_1 b_0$ such that $a_3 a_2 a_1 a_0 = g(b_3 b_2 b_1 b_0)$:

$$\begin{array}{rcccccccccccccccc}
a_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} \\
a_2 & 0 & 0 & 0 & 0 & \underline{1} & \underline{1} & \underline{1} & \underline{1} & 1 & 1 & 1 & 1 & \underline{0} & \underline{0} & \underline{0} & \underline{0} \\
a_1 & 0 & 0 & \underline{1} & \underline{1} & 1 & 1 & \underline{0} & \underline{0} & 0 & 0 & \underline{1} & \underline{1} & 1 & 1 & \underline{0} & \underline{0} \\
a_0 & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} \\[3pt]
f_3 & 3 & 3 & 3 & 3 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & 4 & 3 & 3 & 3 & 3 \\
f_2 & 2 & 2 & 2 & 2 & 3 & 3 & 2 & 2 & 2 & 2 & 2 & 2 & 4 & 4 & 2 & 2 \\
f_1 & 1 & 1 & 2 & 1 & 1 & 1 & 3 & 1 & 1 & 1 & 2 & 1 & 1 & 1 & 4 & 1 \\
f_0 & 0 & 1 & 0 & 2 & 0 & 1 & 0 & 3 & 0 & 1 & 0 & 2 & 0 & 1 & 0 & 4
\end{array}$$

Although the binary number $k = (b_{n-1}\ldots b_0)_2$ never appears explicitly in Algorithm L, the focus pointers $f_j$ represent it implicitly in a clever way, so that we can repeatedly form $g(k) = (a_{n-1}\ldots a_0)_2$ by complementing bit $a_{\rho(k)}$ as we should. Let's say that $a_j$ is *passive* when it is underlined, *active* otherwise. Then the focus pointers satisfy the following invariant relations:

1. If $a_j$ is passive and $a_{j-1}$ is active, then $f_j$ is the smallest index $j' > j$ such that $a_{j'}$ is active. (Bits $a_n$ and $a_{-1}$ are considered to be active for purposes of this rule, although they aren't really present in the algorithm.)
2. Otherwise $f_j = j$.

Thus, the rightmost element $a_j$ of a block of passive elements $a_{i-1}\ldots a_{j+1} a_j$, with decreasing subscripts, has a focus $f_j$ that points to the element $a_i$ just to the left of that block. All other elements $a_j$ have $f_j$ pointing to themselves.

In these terms, the first two operations '$j \leftarrow f_0$, $f_0 \leftarrow 0$' in step L3 are equivalent to saying, "Set $j$ to the index of the rightmost active element, and activate all elements to the right of $a_j$." Notice that if $f_0 = 0$, the operation $f_0 \leftarrow 0$ is redundant; but it doesn't do any harm. The other two operations of L3, '$f_j \leftarrow f_{j+1}$, $f_{j+1} \leftarrow j + 1$', are equivalent to saying, "Make $a_j$ passive," because we know that $a_j$ and $a_{j-1}$ are both active at this point in the computation.

<!-- [Vol. 4A | Book Page 291 | PDF Page 308] -->
<a id="page-291"></a>

(Again the operation $f_{j+1} \leftarrow j + 1$ might be harmlessly redundant.) The net effect of activation and passivation is therefore equivalent to counting in binary notation, as in Algorithm M, with $1$-bits passive and $0$-bits active.

Algorithm L is almost blindingly fast, because it does only five assignment operations and one test for termination between each visit to a generated $n$-tuple. But we can do even better. In order to see how, let's consider an application to recreational linguistics: Rudolph Castown, in *Word Ways* **1** (1968), 165–169, noted that all $16$ of the ways to intermix the letters of $\texttt{sins}$ with the corresponding letters of $\texttt{fate}$ produce words that are found in a sufficiently large dictionary of English: $\texttt{sine}$, $\texttt{sits}$, $\texttt{site}$, etc.; and all but three of those words (namely $\texttt{fane}$, $\texttt{fite}$, and $\texttt{sats}$) are sufficiently common as to be unquestionably part of standard English. Therefore it is natural to ask the analogous question for five-letter words: What two strings of five letters will produce the maximum number of words in the Stanford GraphBase, when letters in corresponding positions are swapped in all $32$ possible ways?

To answer this question, we need not examine all $\binom{26}{2}^5 = 3{,}625{,}908{,}203{,}125$ essentially different pairs of strings; it suffices to look at all $\binom{5757}{2} = 16{,}568{,}646$ pairs of words in the GraphBase, provided that at least one of those pairs produces at least $17$ words, because every set of $17$ or more five-letter words obtainable from two five-letter strings must contain two that are "antipodal" (with no corresponding letters in common). For every antipodal pair, we want to determine as rapidly as possible whether the $32$ possible subset-swaps produce a significant number of English words.

Every 5-letter word can be represented as a 25-bit number using 5 bits per letter, from $\texttt{"a"} = 00000$ to $\texttt{"z"} = 11001$. A table of $2^{25}$ bits or bytes will then determine quickly whether a given five-letter string is a word. So the problem is reduced to generating the bit patterns of the $32$ potential words obtainable by mixing the letters of two given words, and looking those patterns up in the table. We can proceed as follows, for each pair of 25-bit words $w$ and $w'$:

- **W1.** [Check the difference.] Set $z \leftarrow w \oplus w'$. Reject the word pair $(w, w')$ if $m' \mathbin{\&} (z - m) \mathbin{\&} \bar{m} \ne 0$, where $m = 2^{20} + 2^{15} + 2^{10} + 2^5 + 1$ and $m' = 2^5 m$; this test eliminates cases where $w$ and $w'$ have a common letter in some position. (See 7.1.3–(90). It turns out that $10{,}614{,}085$ of the $16{,}568{,}646$ word pairs have no such common letters.)
- **W2.** [Form individual masks.] Set $m_0 \leftarrow z \mathbin{\&} (2^5 - 1)$, $m_1 \leftarrow z \mathbin{\&} (2^{10} - 2^5)$, $m_2 \leftarrow z \mathbin{\&} (2^{15} - 2^{10})$, $m_3 \leftarrow z \mathbin{\&} (2^{20} - 2^{15})$, and $m_4 \leftarrow z \mathbin{\&} (2^{25} - 2^{20})$, in preparation for the next step.
- **W3.** [Count words.] Set $l \leftarrow 1$ and $A_0 \leftarrow w$; the variable $l$ will count how many words starting with $w$ we have found so far. Then perform the operations $\textit{swap}(4)$ defined below.
- **W4.** [Print a record-setting solution.] If $l$ exceeds or equals the current maximum, print $A_j$ for $0 \le j < l$. $\blacksquare$

The heart of this high-speed method is the sequence of operations $\textit{swap}(4)$, which should be expanded inline (for example with a macro-processor) to eliminate all

<!-- [Vol. 4A | Book Page 292 | PDF Page 309] -->
<a id="page-292"></a>

unnecessary overhead. It is defined in terms of the basic operation

$$\textit{sw}(j)\text{: Set } w \leftarrow w \oplus m_j.\text{ Then if } w \text{ is a word, set } A_l \leftarrow w \text{ and } l \leftarrow l + 1.$$

Given $\textit{sw}(j)$, which flips the letters in position $j$, we define

$$\begin{aligned}
\textit{swap}(0) &= \textit{sw}(0); \\
\textit{swap}(1) &= \textit{swap}(0), \textit{sw}(1), \textit{swap}(0); \\
\textit{swap}(2) &= \textit{swap}(1), \textit{sw}(2), \textit{swap}(1); \\
\textit{swap}(3) &= \textit{swap}(2), \textit{sw}(3), \textit{swap}(2); \\
\textit{swap}(4) &= \textit{swap}(3), \textit{sw}(4), \textit{swap}(3).
\end{aligned} \tag{22}$$

Thus $\textit{swap}(4)$ expands into a sequence of $31$ steps $\textit{sw}(0), \textit{sw}(1), \textit{sw}(0), \textit{sw}(2), \ldots, \textit{sw}(0) = \textit{sw}(\rho(1)), \textit{sw}(\rho(2)), \ldots, \textit{sw}(\rho(31))$; these steps will be used $10$ million times. We clearly gain speed by embedding the ruler function values $\rho(k)$ directly into our program, instead of recomputing them repeatedly for each word pair via Algorithm M, G, or L.

The winning pair of words generates a set of $21$, namely

$$\begin{matrix}
\texttt{ducks,} & \texttt{ducky,} & \texttt{duces,} & \texttt{dunes,} & \texttt{dunks,} & \texttt{dinks,} & \texttt{dinky,} \\
\texttt{dines,} & \texttt{dices,} & \texttt{dicey,} & \texttt{dicky,} & \texttt{dicks,} & \texttt{picks,} & \texttt{picky,} \\
\texttt{pines,} & \texttt{piney,} & \texttt{pinky,} & \texttt{pinks,} & \texttt{punks,} & \texttt{punky,} & \texttt{pucks.}
\end{matrix} \tag{23}$$

If, for example, $w = \texttt{ducks}$ and $w' = \texttt{piney}$, then $m_0 = \texttt{s} \oplus \texttt{y}$, so the first operation $\textit{sw}(0)$ changes $\texttt{ducks}$ to $\texttt{ducky}$, which is seen to be a word. The next operation $\textit{sw}(1)$ applies $m_1$, which is $\texttt{k} \oplus \texttt{e}$ in the next-to-last letter position, so it produces the nonword $\texttt{ducey}$. Another application of $\textit{sw}(0)$ changes $\texttt{ducey}$ to $\texttt{duces}$ (a legal term generally followed by the word $\texttt{tecum}$). And so on. All word pairs can be processed by this method in at most a few seconds.

Further streamlining is also possible. For example, once we have found a pair that yields $k$ words, we can reject later pairs as soon as they generate $33 - k$ nonwords. But the method we've discussed is already quite fast, and it demonstrates the fact that even the loopless Algorithm L can be beaten.

Fans of Algorithm L may, of course, complain that we have speeded up the process only in the small special case $n = 5$, while Algorithm L solves the generation problem for $n$ in general. A similar idea does, however, work also for general values of $n > 5$: We can expand out a program so that it rapidly generates all $32$ settings of the rightmost bits $a_4 a_3 a_2 a_1 a_0$, as above; then we can apply Algorithm L after every $32$ steps, using it to generate successive changes to the other bits $a_{n-1}\ldots a_5$. This approach reduces the amount of unnecessary work done by Algorithm L by nearly a factor of $32$.

#### Other binary Gray codes

The Gray binary code $g(0), g(1), \ldots, g(2^n - 1)$ is only one of many ways to traverse all possible $n$-bit strings while changing only a single bit at each step. Let us say that, in general, a "Gray cycle" on binary $n$-tuples is *any* sequence $(v_0, v_1, \ldots, v_{2^n-1})$ that includes every $n$-tuple and has the property that $v_k$ differs from $v_{(k+1) \bmod 2^n}$ in just one bit position. Thus, in the terminology of graph theory, a Gray cycle is an oriented Hamiltonian

<!-- [Vol. 4A | Book Page 293 | PDF Page 310] -->
<a id="page-293"></a>

![Fig. 33. (a) Complementary Gray code. (b) Balanced Gray code.](../../assets/vol4a/fig_07_2_1_1_33.png)

cycle on the $n$-cube. We can assume that subscripts have been chosen so that $v_0 = 0\ldots 0$.

If we think of the $v$'s as binary numbers, there are integers $\delta_0\ldots \delta_{2^n-1}$ such that

$$v_{(k+1) \bmod 2^n} = v_k \oplus 2^{\delta_k}, \qquad \text{for } 0 \le k < 2^n; \tag{24}$$

this so-called "delta sequence" is another way to describe a Gray cycle. For example, the delta sequence for standard Gray binary when $n = 3$ is $01020102$; it is essentially the ruler function $\delta_k = \rho(k + 1)$ of (13), but the final value $\delta_{2^n-1}$ is $n - 1$ instead of $n$, so that the cycle closes. The individual elements $\delta_k$ always lie in the range $0 \le \delta_k < n$, and they are called "coordinates."

Let $d(n)$ be the number of different delta sequences that define an $n$-bit Gray cycle, and let $c(n)$ be the number of "canonical" delta sequences in which each coordinate $k$ appears before the first appearance of $k + 1$. Then $d(n) = n!\, c(n)$, because every permutation of the coordinate numbers in a delta sequence obviously produces another delta sequence. The only possible canonical delta sequences for $n \le 3$ are easily seen to be

$$00;\qquad 0101;\qquad 01020102 \quad\text{and}\quad 01210121. \tag{25}$$

Therefore $c(1) = c(2) = 1$, $c(3) = 2$; $d(1) = 1$, $d(2) = 2$, and $d(3) = 12$. A straightforward computer calculation, using techniques for the enumeration of Hamiltonian cycles that we will study later, establishes the next values,

$$\begin{aligned}
c(4) &= 112; & d(4) &= 2688; \\
c(5) &= 15{,}109{,}096; \qquad & d(5) &= 1{,}813{,}091{,}520.
\end{aligned} \tag{26}$$

No simple pattern is evident, and the numbers grow quite rapidly (see exercise 47); therefore it's a fairly safe bet that nobody will ever know the exact values of $c(8)$ and $d(8)$.

Since the number of possibilities is so huge, people have been encouraged to look for Gray cycles that have additional useful properties. For example, Fig. 33(a) shows a 4-bit Gray cycle in which every string $a_3 a_2 a_1 a_0$ is diametrically opposite to its complement $\bar{a}_3 \bar{a}_2 \bar{a}_1 \bar{a}_0$. Such coding schemes are possible whenever the number of bits is even (see exercise 49).

<!-- [Vol. 4A | Book Page 294 | PDF Page 311] -->
<a id="page-294"></a>

An even more interesting Gray cycle, found by G. C. Tootill [*Proc. IEE* **103**, Part B Supplement (1956), 435], is shown in Fig. 33(b). This one has the same number of changes in each of the four coordinate tracks, hence all coordinates share equally in the activities. Gray cycles that are balanced in a similar way can in fact be constructed for all larger values of $n$, by using the following versatile method to extend a cycle from $n$ bits to $n + 2$ bits:

**Theorem D.** *Let $\alpha_1 j_1 \alpha_2 j_2 \ldots \alpha_l j_l$ be a delta sequence for an $n$-bit Gray cycle, where each $j_k$ is a single coordinate, each $\alpha_k$ is a possibly empty sequence of coordinates, and $l$ is odd. Then*

$$\begin{aligned}
&\alpha_1(n{+}1)\alpha_1^R n \alpha_1 \\
&\qquad j_1 \alpha_2 n \alpha_2^R (n{+}1)\alpha_2\; j_2 \alpha_3(n{+}1)\alpha_3^R n \alpha_3 \;\ldots\; j_{l-1}\alpha_l(n{+}1)\alpha_l^R n \alpha_l \\
&\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad (n{+}1)\alpha_l^R j_{l-1}\alpha_{l-1}^R \ldots \alpha_2^R j_1 \alpha_1^R n
\end{aligned} \tag{27}$$

*is the delta sequence of an $(n + 2)$-bit Gray cycle.*

For example, if we start with the sequence $01\underline{0}201\underline{0}\underline{2}$ for $n = 3$ and let the three underlined elements be $j_1, j_2, j_3$, the new sequence (27) for a 5-bit cycle is

$$01410301020131024201043401020103. \tag{28}$$

*Proof.* Let $\alpha_k$ have length $m_k$ and let $v_{kt}$ be the vertex reached if we start at $0\ldots 0$ and apply the coordinate changes $\alpha_1 j_1 \ldots \alpha_{k-1} j_{k-1}$ and the first $t$ of $\alpha_k$. We need to prove that all vertices $00v_{kt}$, $01v_{kt}$, $10v_{kt}$, and $11v_{kt}$ occur when (27) is used, for $1 \le k \le l$ and $0 \le t \le m_k$. (The leftmost coordinate is $n + 1$.)

Starting with $000\ldots 0 = 00v_{10}$, we proceed to obtain the vertices

$$00v_{11}, \ldots, 00v_{1m_1}, 10v_{1m_1}, \ldots, 10v_{10}, 11v_{10}, \ldots, 11v_{1m_1};$$

then $j_1$ yields $11v_{20}$, which is followed by

$$11v_{21}, \ldots, 11v_{2m_2}, 10v_{2m_2}, \ldots, 10v_{20}, 00v_{20}, \ldots, 00v_{2m_2};$$

then comes $00v_{30}$, etc., and we eventually reach $11v_{lm_l}$. The glorious finale then uses the third line of (27) to generate all the missing vertices $01v_{lm_l}, \ldots, 01v_{10}$ and take us back to $000\ldots 0$. $\blacksquare$

The *transition counts* $(c_0, \ldots, c_{n-1})$ of a delta sequence are defined by letting $c_j$ be the number of times $\delta_k = j$. For example, (28) has transition counts $(12, 8, 4, 4, 4)$, and it arose from a sequence with transition counts $(4, 2, 2)$. If we choose the original delta sequence carefully and underline appropriate elements $j_k$, we can obtain transition counts that are as equal as possible:

**Corollary B.** *For all $n \ge 1$, there is an $n$-bit Gray cycle with transition counts $(c_0, c_1, \ldots, c_{n-1})$ that satisfy the condition*

$$\lvert c_j - c_k \rvert \le 2 \qquad \text{for } 0 \le j < k < n. \tag{29}$$

(This is the best possible balance condition, because each $c_j$ must be an even number, and we must have $c_0 + c_1 + \cdots + c_{n-1} = 2^n$. Indeed, condition (29)

<!-- [Vol. 4A | Book Page 295 | PDF Page 312] -->
<a id="page-295"></a>

holds if and only if $n - r$ of the counts are equal to $2q$ and $r$ are equal to $2q + 2$, where $q = \lfloor 2^{n-1}/n \rfloor$ and $r = 2^{n-1} \bmod n$.)

*Proof.* Given a delta sequence for an $n$-bit Gray cycle with transition counts $(c_0, \ldots, c_{n-1})$, the counts for cycle (27) are obtained by starting with the values $(c'_0, \ldots, c'_{n-1}, c'_n, c'_{n+1}) = (4c_0, \ldots, 4c_{n-1}, l+1, l+1)$, then subtracting $2$ from $c'_{j_k}$ for $1 \le k < l$ and subtracting $4$ from $c'_{j_l}$. For example, when $n = 3$ we can obtain a balanced 5-bit Gray cycle having transition counts $(8 - 2, 16 - 10, 8, 6, 6) = (6, 6, 8, 6, 6)$ if we apply Theorem D to the delta sequence $\underline{0}1\underline{2}1\underline{0}1\underline{2}\underline{1}$. Exercise 51 works out the details for other values of $n$. $\blacksquare$

Another important class of $n$-bit Gray cycles in which each of the coordinate tracks has equal responsibility arises when we consider *run lengths*, namely the distances between consecutive appearances of the same $\delta$ value. Standard Gray binary code has run length $2$ in the least significant position, and this can lead to a loss of accuracy when precise measurements need to be made [see, for example, the discussion by G. M. Lawrence and W. E. McClintock, *Proc. SPIE* **2831** (1996), 104–111]. But all runs have length $4$ or more in the remarkable 5-bit Gray cycle whose delta sequence is

$$(0123042103210423)^2. \tag{30}$$

Let $r(n)$ be the maximum value $r$ such that an $n$-bit Gray cycle can be found in which all runs have length $\ge r$. Clearly $r(1) = 1$, and $r(2) = r(3) = r(4) = 2$; and it is easy to see that $r(n)$ must be less than $n$ when $n > 2$, hence (30) proves that $r(5) = 4$. Exhaustive computer searches establish the values $r(6) = 4$ and $r(7) = 5$. Indeed, a fairly straightforward backtrack calculation for the case $n = 7$ needs a tree of only about 60 million nodes to determine that $r(7) < 6$, and exercise 61(a) constructs a 7-bit cycle with no run shorter than $5$. The exact values of $r(n)$ are unknown for $n \ge 8$; but $r(10)$ is almost certainly $8$, and interesting constructions are known by which we can prove that $r(n) = n - O(\log n)$ as $n \to \infty$. (See exercises 60–64.)

#### \*Binary Gray paths

We have defined an $n$-bit Gray cycle as a way to arrange all binary $n$-tuples into a sequence $(v_0, v_1, \ldots, v_{2^n-1})$ with the property that $v_k$ is adjacent to $v_{k+1}$ in the $n$-cube for $0 \le k < 2^n - 1$, and such that $v_{2^n-1}$ is also adjacent to $v_0$. The cyclic property is nice, but not always essential; sometimes we can do better without it. Therefore we say that an $n$-bit *Gray path*, also commonly called a *Gray code*, is any sequence that satisfies the conditions of a Gray cycle except that the last element need not be adjacent to the first. In other words, a Gray cycle is a Hamiltonian *cycle* on the vertices of the $n$-cube, but a Gray code is simply a Hamiltonian *path* on that graph.

The most important binary Gray paths that are not also Gray cycles are $n$-bit sequences $(v_0, v_1, \ldots, v_{2^n-1})$ that are *monotonic*, in the sense that

$$\nu(v_k) \le \nu(v_{k+2}) \qquad \text{for } 0 \le k < 2^n - 2. \tag{31}$$

(Here, as elsewhere, we use $\nu$ to denote the "weight" or the "sideways sum" of a binary string, namely the number of $1$s that it has.) Trial and error shows that

<!-- [Vol. 4A | Book Page 296 | PDF Page 313] -->
<a id="page-296"></a>

![Fig. 34. Examples of 8-bit Gray codes: a) standard; b) balanced; c) complementary; d) long-run; e) nonlocal; f) monotonic; g) trend-free.](../../assets/vol4a/fig_07_2_1_1_34.png)

<!-- [Vol. 4A | Book Page 297 | PDF Page 314] -->
<a id="page-297"></a>

there are essentially only two monotonic $n$-bit Gray codes for each $n \le 4$, one starting with $0^n$ and the other starting with $0^{n-1}1$. The two for $n = 3$ are

$$\begin{aligned}
&000, 001, 011, 010, 110, 100, 101, 111; \tag{32} \\
&001, 000, 010, 110, 100, 101, 111, 011. \tag{33}
\end{aligned}$$

The two for $n = 4$ are slightly less obvious, but not really difficult to discover.

Since $\nu(v_{k+1}) = \nu(v_k) \pm 1$ whenever $v_k$ is adjacent to $v_{k+1}$, we obviously can't strengthen (31) to the requirement that all $n$-tuples be strictly sorted by weight. But relation (31) is strong enough to determine the weight of each $v_k$, given $k$ and the weight of $v_0$, because we know that exactly $\binom{n}{j}$ of the $n$-tuples have weight $j$.

Figure 34 summarizes our discussions so far, by illustrating seven of the zillions of Gray codes that make a grand tour through all $256$ of the possible 8-bit bytes. Black squares represent ones and white squares represent zeros. Figure 34(a) is the standard Gray binary code, while Fig. 34(b) is balanced with exactly $256/8 = 32$ transitions in each coordinate position. Figure 34(c) is a Gray code analogous to Fig. 33(a), in which the bottom $128$ codes are complements of the top $128$. In Fig. 34(d), the transitions in each coordinate position never occur closer than five steps apart; in other words, all run lengths are at least $5$. The cycle in Fig. 34(e) is *nonlocal* in the sense of exercise 59. A monotonic path for $n = 8$ appears in Fig. 34(f); notice how black it gets near the bottom. Finally, Fig. 34(g) illustrates a Gray code that is totally nonmonotonic, in the sense that the center of gravity of the black squares lies exactly at the halfway point in each column. Standard Gray binary code has this property in seven of the coordinate positions, but Fig. 34(g) achieves perfect black-white weight balance in all eight. Such codes are called *trend-free*; they are important in the design of agricultural and other experiments (see exercises 75 and 76).

Carla Savage and Peter Winkler [*J. Combinatorial Theory* **A70** (1995), 230–248] found an elegant way to construct monotonic binary Gray codes for all $n > 0$. Such paths are necessarily built from subpaths $P_{nj}$ in which all transitions are between $n$-tuples of weights $j$ and $j + 1$. Savage and Winkler defined suitable subpaths recursively by letting $P_{10} = 0, 1$ and, for all $n > 0$,

$$\begin{aligned}
P_{(n+1)j} &= 1P_{n(j-1)}^{\pi_n},\;\; 0P_{nj}; \tag{34} \\
P_{nj} &= \emptyset \quad\text{if } j < 0 \text{ or } j \ge n. \tag{35}
\end{aligned}$$

Here $\pi_n$ is a permutation of the coordinates that we will specify later, and the notation $P^\pi$ means that every element $a_{n-1}\ldots a_1 a_0$ of the sequence $P$ is replaced by $b_{n-1}\ldots b_1 b_0$, where $b_{j\pi} = a_j$. (We don't define $P^\pi$ by letting $b_j = a_{j\pi}$, because we want $(2^j)^\pi$ to be $2^{j\pi}$.) It follows, for example, that

$$P_{20} = 0P_{10} = 00,\;\; 01 \tag{36}$$

because $P_{1(-1)}$ is vacuous; also

$$P_{21} = 1P_{10}^{\pi_1} = 10,\;\; 11 \tag{37}$$

<!-- [Vol. 4A | Book Page 298 | PDF Page 315] -->
<a id="page-298"></a>

because $P_{11}$ is vacuous and $\pi_1$ must be the identity permutation. In general, $P_{nj}$ is a sequence of $n$-bit strings containing exactly $\binom{n-1}{j}$ strings of weight $j$ interleaved with $\binom{n-1}{j}$ strings of weight $j + 1$.

Let $\alpha_{nj}$ and $\omega_{nj}$ be the first and last elements of $P_{nj}$. Then we easily find

$$\begin{aligned}
\omega_{nj} &= 0^{n-j-1} 1^{j+1}, \qquad &&\text{for } 0 \le j < n; \tag{38} \\
\alpha_{n0} &= 0^n, &&\text{for } n > 0; \tag{39} \\
\alpha_{nj} &= 1\alpha_{(n-1)(j-1)}^{\pi_{n-1}}, &&\text{for } 1 \le j < n. \tag{40}
\end{aligned}$$

In particular, $\alpha_{nj}$ always has weight $j$, and $\omega_{nj}$ always has weight $j + 1$. We will define permutations $\pi_n$ of $\{0, 1, \ldots, n - 1\}$ so that both of the sequences

$$\begin{aligned}
&P_{n0},\; P_{n1}^R,\; P_{n2},\; P_{n3}^R,\; \ldots \tag{41} \\
\text{and}\quad &P_{n0}^R,\; P_{n1},\; P_{n2}^R,\; P_{n3},\; \ldots \tag{42}
\end{aligned}$$

are monotonic binary Gray paths for $n = 1, 2, 3, \ldots\,$. In fact, the monotonicity is clear, so only the Grayness is in doubt; and the sequences (41), (42) link up nicely because the adjacencies

$$\alpha_{n0} \mathrel{\text{---}} \alpha_{n1} \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_{n(n-1)}, \qquad \omega_{n0} \mathrel{\text{---}} \omega_{n1} \mathrel{\text{---}} \cdots \mathrel{\text{---}} \omega_{n(n-1)} \tag{43}$$

follow immediately from (34), regardless of the permutations $\pi_n$. Thus the crucial point is the transition at the comma in formula (34), which makes $P_{(n+1)j}$ a Gray subpath if and only if

$$\omega_{n(j-1)}^{\pi_n} = \alpha_{nj} \qquad \text{for } 0 < j < n. \tag{44}$$

For example, when $n = 2$ and $j = 1$ we need $(01)^{\pi_2} = \alpha_{21} = 10$, by (38)–(40); hence $\pi_2$ must transpose coordinates $0$ and $1$. The general formula (see exercise 71) turns out to be

$$\pi_n = \sigma_n \pi_{n-1}^2, \tag{45}$$

where $\sigma_n$ is the $n$-cycle $(n{-}1\;\ldots\; 1\; 0)$. The first few cases are therefore

$$\begin{aligned}
\pi_1 &= (0), \qquad & \pi_4 &= (0\, 3), \\
\pi_2 &= (0\, 1), & \pi_5 &= (0\, 4\, 3\, 2\, 1), \\
\pi_3 &= (0\, 2\, 1), & \pi_6 &= (0\, 5\, 2\, 4\, 1\, 3);
\end{aligned}$$

no simple "closed form" for the magic permutations $\pi_n$ is apparent. Exercise 73 shows that the Savage–Winkler codes can be generated efficiently.

#### Nonbinary Gray codes

We have studied the case of binary $n$-tuples in great detail, because it is the simplest, most classical, most applicable, and most thoroughly explored part of the subject. But of course there are numerous applications in which we want to generate $(a_1, \ldots, a_n)$ with integer components in the more general ranges $0 \le a_j < m_j$, as in Algorithm M. Gray codes apply nicely to this case as well.

Consider, for example, decimal digits, where we want $0 \le a_j < 10$ for each $j$. Is there a decimal way to count that is analogous to the Gray binary code, changing only one digit at a time? Yes; in fact, *two* natural schemes are

<!-- [Vol. 4A | Book Page 299 | PDF Page 316] -->
<a id="page-299"></a>

available. In the first, called *reflected Gray decimal*, the sequence for counting up to a thousand with 3-digit strings has the form

$$000, 001, \ldots, 009, 019, 018, \ldots, 011, 010, 020, 021, \ldots, 091, 090, 190, 191, \ldots, 900,$$

with each component moving alternately from $0$ up to $9$ and then back down from $9$ to $0$. In the second, called *modular Gray decimal*, the digits always increase by $1 \bmod 10$, therefore they "wrap around" from $9$ to $0$:

$$000, 001, \ldots, 009, 019, 010, \ldots, 017, 018, 028, 029, \ldots, 099, 090, 190, 191, \ldots, 900.$$

In both cases the digit that changes on step $k$ is determined by the radix-ten ruler function $\rho_{10}(k)$, the largest power of $10$ that divides $k$. Therefore each $n$-tuple of digits occurs exactly once: We generate $10^j$ different settings of the rightmost $j$ digits before changing any of the others, for $1 \le j \le n$.

In general, the reflected Gray code in any mixed-radix system can be regarded as a permutation of the nonnegative integers, a function that maps an ordinary mixed-radix number

$$k = \left[\begin{matrix} b_{n-1}, & \ldots, & b_1, & b_0 \\ m_{n-1}, & \ldots, & m_1, & m_0 \end{matrix}\right] = b_{n-1} m_{n-2}\ldots m_1 m_0 + \cdots + b_1 m_0 + b_0 \tag{46}$$

into its reflected-Gray equivalent

$$\hat{g}(k) = \left[\begin{matrix} a_{n-1}, & \ldots, & a_1, & a_0 \\ m_{n-1}, & \ldots, & m_1, & m_0 \end{matrix}\right] = a_{n-1} m_{n-2}\ldots m_1 m_0 + \cdots + a_1 m_0 + a_0, \tag{47}$$

just as (7) does this in the special case of binary numbers. Let

$$A_j = \left[\begin{matrix} a_{n-1}, & \ldots, & a_j \\ m_{n-1}, & \ldots, & m_j \end{matrix}\right], \qquad B_j = \left[\begin{matrix} b_{n-1}, & \ldots, & b_j \\ m_{n-1}, & \ldots, & m_j \end{matrix}\right], \tag{48}$$

with $A_n = B_n = 0$, so that when $0 \le j < n$ we have

$$A_j = m_j A_{j+1} + a_j \qquad\text{and}\qquad B_j = m_j B_{j+1} + b_j. \tag{49}$$

The rule connecting the $a$'s and $b$'s is not difficult to derive by induction on $n - j$:

$$a_j = \begin{cases} b_j, & \text{if } B_{j+1} \text{ is even;} \\ m_j - 1 - b_j, & \text{if } B_{j+1} \text{ is odd.} \end{cases} \tag{50}$$

(Here we are numbering the coordinates of the $n$-tuples $(a_{n-1}, \ldots, a_1, a_0)$ and $(b_{n-1}, \ldots, b_1, b_0)$ from right to left, for consistency with (7) and the conventions of mixed-radix notation in Eq. 4.1–(9). Readers who prefer notations like $(a_1, \ldots, a_n)$ can change $j$ to $n - j$ in all the formulas if they wish.) Going the other way, we have

$$b_j = \begin{cases} a_j, & \text{if } a_{j+1} + a_{j+2} + \cdots \text{ is even;} \\ m_j - 1 - a_j, & \text{if } a_{j+1} + a_{j+2} + \cdots \text{ is odd.} \end{cases} \tag{51}$$

Curiously, rule (50) and its inverse in (51) are exactly the same when all of the radices $m_j$ are odd. In Gray ternary code, for example, when $m_0 = m_1 = \cdots = 3$, we have $\hat{g}\bigl((10010211012)_3\bigr) = (12210211010)_3$ and also $\hat{g}\bigl((12210211010)_3\bigr) =$

<!-- [Vol. 4A | Book Page 300 | PDF Page 317] -->
<a id="page-300"></a>

$(10010211012)_3$. Exercise 78 proves (50) and (51), and discusses similar formulas that hold in the modular case.

We can in fact generate such Gray sequences looplessly, generalizing Algorithms M and L:

**Algorithm H** (*Loopless reflected mixed-radix Gray generation*). This algorithm visits all $n$-tuples $(a_{n-1}, \ldots, a_0)$ such that $0 \le a_j < m_j$ for $0 \le j < n$, changing only one component by $\pm 1$ at each step. It maintains an array of focus pointers $(f_n, \ldots, f_0)$ to control the actions as in Algorithm L, together with an array of directions $(o_{n-1}, \ldots, o_0)$. We assume that each radix $m_j$ is $\ge 2$.

- **H1.** [Initialize.] Set $a_j \leftarrow 0$, $f_j \leftarrow j$, and $o_j \leftarrow 1$, for $0 \le j < n$; also set $f_n \leftarrow n$.
- **H2.** [Visit.] Visit the $n$-tuple $(a_{n-1}, \ldots, a_1, a_0)$.
- **H3.** [Choose $j$.] Set $j \leftarrow f_0$ and $f_0 \leftarrow 0$. (As in Algorithm L, $j$ was the rightmost active coordinate; all elements to its right have now been reactivated.)
- **H4.** [Change coordinate $j$.] Terminate if $j = n$; otherwise set $a_j \leftarrow a_j + o_j$.
- **H5.** [Reflect?] If $a_j = 0$ or $a_j = m_j - 1$, set $o_j \leftarrow -o_j$, $f_j \leftarrow f_{j+1}$, and $f_{j+1} \leftarrow j + 1$. (Coordinate $j$ has thus become passive.) Return to H2. $\blacksquare$

A similar algorithm generates the modular variation (see exercise 77).

#### \*Subforests

An interesting and instructive generalization of Algorithm H, discovered by Y. Koda and F. Ruskey [*J. Algorithms* **15** (1993), 324–340], sheds further light on the subject of Gray codes and loopless generation. Suppose we have a forest of $n$ nodes, and we want to visit all of its "principal subforests," namely all subsets of nodes $S$ such that if $x$ is in $S$ and $x$ is not a root, the parent of $x$ is also in $S$. For example, the 7-node forest has 33 such subsets, corresponding to the black nodes in the following 33 diagrams:

![Eq. (52): The 33 principal subforests of a 7-node forest.](../../assets/vol4a/fig_07_2_1_1_eq52_subforests.png)

Notice that if we read the top row from left to right, the middle row from right to left, and the bottom row from left to right, the status of exactly one node changes at each step.

If the given forest consists of degenerate nonbranching trees, the principal subforests are equivalent to mixed-radix numbers. For example, a forest like

![Degenerate nonbranching forest corresponding to radices (3, 2, 4, 2).](../../assets/vol4a/fig_07_2_1_1_p300_degenerate_forest.png)

has $3 \times 2 \times 4 \times 2$ principal subforests, corresponding to 4-tuples $(x_1, x_2, x_3, x_4)$ such that $0 \le x_1 < 3$, $0 \le x_2 < 2$, $0 \le x_3 < 4$, and $0 \le x_4 < 2$; the value of $x_j$ is the number of nodes selected in the $j$th tree. When the algorithm of Koda and

<!-- [Vol. 4A | Book Page 301 | PDF Page 318] -->
<a id="page-301"></a>

Ruskey is applied to such a forest, it will visit the subforests in the same order as the reflected Gray code on radices $(3, 2, 4, 2)$.

**Algorithm K** (*Loopless reflected subforest generation*). Given a forest whose nodes are $(1, \ldots, n)$ when arranged in postorder, this algorithm visits all binary $n$-tuples $(a_1, \ldots, a_n)$ such that $a_p \ge a_q$ whenever $p$ is a parent of $q$. (Thus, $a_p = 1$ means that $p$ is a node in the current subforest.) Exactly one bit $a_j$ changes between one visit and the next. Focus pointers $(f_0, f_1, \ldots, f_n)$ analogous to those of Algorithm L are used together with additional arrays of pointers $(l_0, l_1, \ldots, l_n)$ and $(r_0, r_1, \ldots, r_n)$, which represent a doubly linked list called the "current fringe." The current fringe contains all nodes of the current subforest and their children; $r_0$ points to its leftmost node and $l_0$ to its rightmost.

An auxiliary array $(c_0, c_1, \ldots, c_n)$ defines the forest as follows: If $p$ has no children, $c_p = 0$; otherwise $c_p$ is the leftmost (smallest) child of $p$. Also $c_0$ is the leftmost root of the forest itself. When the algorithm begins, we assume that $r_p = q$ and $l_q = p$ whenever $p$ and $q$ are consecutive children of the same family. Thus, for example, the forest in (52) has the postorder numbering

![Postorder numbering of the 7-node forest in (52).](../../assets/vol4a/fig_07_2_1_1_p301_postorder_forest.png)

therefore we should have $(c_0, \ldots, c_7) = (2, 0, 1, 0, 0, 0, 4, 3)$ and $r_2 = 7$, $l_7 = 2$, $r_3 = 6$, $l_6 = 3$, $r_4 = 5$, and $l_5 = 4$ at the beginning of step K1 in this case.

- **K1.** [Initialize.] Set $a_j \leftarrow 0$ and $f_j \leftarrow j$ for $1 \le j \le n$, thereby making the initial subforest empty and all nodes active. Set $f_0 \leftarrow 0$, $l_0 \leftarrow n$, $r_n \leftarrow 0$, $r_0 \leftarrow c_0$, and $l_{c_0} \leftarrow 0$, thereby putting all roots into the current fringe.
- **K2.** [Visit.] Visit the subforest defined by $(a_1, \ldots, a_n)$.
- **K3.** [Choose $p$.] Set $q \leftarrow l_0$, $p \leftarrow f_q$. (Now $p$ is the rightmost active node of the fringe.) Also set $f_q \leftarrow q$ (thereby activating all nodes to $p$'s right).
- **K4.** [Check $a_p$.] Terminate the algorithm if $p = 0$. Otherwise go to K6 if $a_p = 1$.
- **K5.** [Insert $p$'s children.] Set $a_p \leftarrow 1$. Then, if $c_p \ne 0$, set $q \leftarrow r_p$, $l_q \leftarrow p - 1$, $r_{p-1} \leftarrow q$, $r_p \leftarrow c_p$, $l_{c_p} \leftarrow p$ (thereby putting $p$'s children to the right of $p$ in the fringe). Go to K7.
- **K6.** [Delete $p$'s children.] Set $a_p \leftarrow 0$. Then, if $c_p \ne 0$, set $q \leftarrow r_{p-1}$, $r_p \leftarrow q$, $l_q \leftarrow p$ (thereby removing $p$'s children from the fringe).
- **K7.** [Make $p$ passive.] (At this point we know that $p$ is active.) Set $f_p \leftarrow f_{l_p}$ and $f_{l_p} \leftarrow l_p$. Return to K2. $\blacksquare$

The reader is encouraged to play through this algorithm on examples like (52), in order to understand the beautiful mechanism by which the fringe grows and shrinks at just the right times.

<!-- [Vol. 4A | Book Page 302 | PDF Page 319] -->
<a id="page-302"></a>

#### \*Shift register sequences

A completely different way to generate all $n$-tuples of $m$-ary digits is also possible: We can generate one digit at a time, and repeatedly work with the $n$ most recently generated digits, thus passing from one $n$-tuple $(x_0, x_1, \ldots, x_{n-1})$ to another one $(x_1, \ldots, x_{n-1}, x_n)$ by shifting an appropriate new digit in at the right. For example, Fig. 35 shows how all 5-bit numbers can be obtained as blocks of $5$ consecutive bits in a certain cyclic pattern of length $32$. This general idea has already been discussed in some of the exercises of Sections 2.3.4.2 and 3.2.2, and we now are ready to explore it further.

![Fig. 35. A de Bruijn cycle for 5-bit numbers.](../../assets/vol4a/fig_07_2_1_1_35.png)

**Algorithm S** (*Generic shift register generation*). This algorithm visits all $n$-tuples $(a_1, \ldots, a_n)$ such that $0 \le a_j < m$ for $1 \le j \le n$, provided that a suitable function $f$ is used in step S3.

- **S1.** [Initialize.] Set $a_j \leftarrow 0$ for $-n < j \le 0$ and $k \leftarrow 1$.
- **S2.** [Visit.] Visit the $n$-tuple $(a_{k-n}, \ldots, a_{k-1})$. Terminate if $k = m^n$.
- **S3.** [Advance.] Set $a_k \leftarrow f(a_{k-n}, \ldots, a_{k-1})$, $k \leftarrow k + 1$, and return to S2. $\blacksquare$

Every function $f$ that makes Algorithm S valid corresponds to a cycle of $m^n$ radix-$m$ digits such that every combination of $n$ digits occurs consecutively in the cycle. For example, the case $m = 2$ and $n = 5$ illustrated in Fig. 35 corresponds to the binary cycle

$$00000100011001010011101011011111; \tag{53}$$

and the first $m^2$ digits of the infinite sequence

$$0011021220313233041424344\ldots \tag{54}$$

yield an appropriate cycle for $n = 2$ and arbitrary $m$. Such cycles are commonly called *$m$-ary de Bruijn cycles*, because N. G. de Bruijn treated the binary case for arbitrary $n$ in *Indagationes Mathematicæ* **8** (1946), 461–467.

Exercise 2.3.4.2–23 proves that exactly $m!^{m^{n-1}}/m^n$ functions $f$ have the required properties. That's a huge number, but only a few of those functions are known to be efficiently computable. We will discuss three kinds of $f$ that appear to be the most useful.

<!-- [Vol. 4A | Book Page 303 | PDF Page 320] -->
<a id="page-303"></a>

**Table 1**  
PARAMETERS FOR ALGORITHM A

| | | | | | |
|:---|:---|:---|:---|:---|:---|
| $3: 1$ | $8: 1, 5$ | $13: 1, 3$ | $18: 7$ | $23: 5$ | $28: 3$ |
| $4: 1$ | $9: 4$ | $14: 1, 11$ | $19: 1, 5$ | $24: 1, 3$ | $29: 2$ |
| $5: 2$ | $10: 3$ | $15: 1$ | $20: 3$ | $25: 3$ | $30: 1, 15$ |
| $6: 1$ | $11: 2$ | $16: 2, 3$ | $21: 2$ | $26: 1, 7$ | $31: 3$ |
| $7: 1$ | $12: 3, 4$ | $17: 3$ | $22: 1$ | $27: 1, 7$ | $32: 1, 27$ |

The entries '$n : s$' or '$n : s, t$' mean that the polynomials $x^n + x^s + 1$ or $x^n + (x^s + 1)(x^t + 1)$ are primitive modulo $2$. Additional values up to $n = 168$ have been tabulated by W. Stahnke, *Math. Comp.* **27** (1973), 977–980.

The first important case occurs when $m$ is a prime number, and $f$ is the almost linear recurrence

$$f(x_1, \ldots, x_n) = \begin{cases}
c_1, & \text{if } (x_1, x_2, \ldots, x_n) = (0, 0, \ldots, 0); \\
0, & \text{if } (x_1, x_2, \ldots, x_n) = (1, 0, \ldots, 0); \\
(c_1 x_1 + c_2 x_2 + \cdots + c_n x_n) \bmod m, & \text{otherwise.}
\end{cases} \tag{55}$$

Here the coefficients $(c_1, \ldots, c_n)$ must be such that

$$x^n - c_n x^{n-1} - \cdots - c_2 x - c_1 \tag{56}$$

is a primitive polynomial modulo $m$, in the sense discussed following Eq. 3.2.2–(9). The number of such polynomials is $\varphi(m^n - 1)/n$, large enough to allow us to find one in which only a few of the $c$'s are nonzero. [This construction goes back to a pioneering paper of Willem Mantel, *Nieuw Archief voor Wiskunde* (2) **1** (1897), 172–184.]

For example, suppose $m = 2$. We can generate binary $n$-tuples with a very simple loopless procedure:

**Algorithm A** (*Almost linear bit-shift generation*). This algorithm visits all $n$-bit vectors, by using either a special offset $s$ [Case 1] or two special offsets $s$ and $t$ [Case 2], as found in Table 1.

- **A1.** [Initialize.] Set $(x_0, x_1, \ldots, x_{n-1}) \leftarrow (1, 0, \ldots, 0)$ and $k \leftarrow 0$, $j \leftarrow s$. In Case 2, also set $i \leftarrow t$ and $h \leftarrow s + t$.
- **A2.** [Visit.] Visit the $n$-tuple $(x_{k-1}, \ldots, x_0, x_{n-1}, \ldots, x_{k+1}, x_k)$.
- **A3.** [Test for end.] If $x_k \ne 0$, set $r \leftarrow 0$; otherwise set $r \leftarrow r + 1$, and go to A6 if $r = n - 1$. (We have just seen $r$ consecutive zeros.)
- **A4.** [Shift.] Set $k \leftarrow (k - 1) \bmod n$ and $j \leftarrow (j - 1) \bmod n$. In Case 2 also set $i \leftarrow (i - 1) \bmod n$ and $h \leftarrow (h - 1) \bmod n$.
- **A5.** [Compute a new bit.] Set $x_k \leftarrow x_k \oplus x_j$ [Case 1] or $x_k \leftarrow x_k \oplus x_j \oplus x_i \oplus x_h$ [Case 2]. Return to A2.
- **A6.** [Finish.] Visit $(0, \ldots, 0)$ and terminate. $\blacksquare$

Appropriate offset parameters $s$ and possibly $t$ almost certainly exist for all $n$, because primitive polynomials are so abundant; for example, eight different choices of $(s, t)$ would work when $n = 32$, and Table 1 merely lists the smallest.

<!-- [Vol. 4A | Book Page 304 | PDF Page 321] -->
<a id="page-304"></a>

However, a rigorous proof of existence in all cases lies well beyond the present state of mathematical knowledge.

Our first construction of de Bruijn cycles, in (55), was algebraic, relying for its validity on the theory of finite fields. A similar method that works when $m$ is not a prime number appears in exercise 3.2.2–21. Our next construction, by contrast, will be purely combinatorial. In fact, it is strongly related to the idea of modular Gray $m$-ary codes.

**Algorithm R** (*Recursive de Bruijn cycle generation*). Suppose $f()$ is a coroutine that will output the successive digits of an $m$-ary de Bruijn cycle of length $m^n$, beginning with $n$ zeros, when it is invoked repeatedly. This algorithm is a similar coroutine that outputs a cycle of length $m^{n+1}$, provided that $n \ge 2$. It maintains three private variables $x$, $y$, and $t$; variable $x$ should initially be zero.

- **R1.** [Output.] Output $x$. Go to R3 if $x \ne 0$ and $t \ge n$.
- **R2.** [Invoke $f$.] Set $y \leftarrow f()$.
- **R3.** [Count ones.] If $y = 1$, set $t \leftarrow t + 1$; otherwise set $t \leftarrow 0$.
- **R4.** [Skip one?] If $t = n$ and $x \ne 0$, go back to R2.
- **R5.** [Adjust $x$.] Set $x \leftarrow (x + y) \bmod m$ and return to R1. $\blacksquare$

For example, let $m = 3$ and $n = 2$. If $f()$ produces the infinite 9-cycle

$$001102122\;\;001102122\;\;0\ldots, \tag{57}$$

then Algorithm R will produce the following infinite 27-cycle at step R1:

$$\begin{aligned}
y &= \phantom{0}001021220011110212200102122\;\;001\ldots \\
t &= \phantom{0}001001000012340010000100100\;\;001\ldots \\
x &= 000110102220120020211122121\;\;0001\ldots
\end{aligned}$$

The proof that Algorithm R works correctly is interesting and instructive (see exercise 93). And the proof of the next algorithm, which *doubles* the window size $n$, is even more so (see exercise 95).

**Algorithm D** (*Doubly recursive de Bruijn cycle generation*). Suppose $f()$ and $f'()$ are coroutines that each will output the successive digits of an $m$-ary de Bruijn cycle of length $m^n$ when invoked repeatedly, beginning with $n$ zeros. (The two cycles may be identical, but they must be generated by independent coroutines, because we will consume their values at different rates.) This algorithm is a similar coroutine that outputs a cycle of length $m^{2n}$. It maintains six private variables $x$, $y$, $t$, $x'$, $y'$, and $t'$; variables $x$ and $x'$ should initially be $m$.

The special parameter $r$ must be set to a constant value such that

$$0 \le r \le m \qquad\text{and}\qquad \gcd(m^n - r,\; m^n + r) = 2. \tag{58}$$

The best choice is usually $r = 1$ when $m$ is odd and $r = 2$ when $m$ is even.

- **D1.** [Possibly invoke $f$.] If $t \ne n$ or $x \ge r$, set $y \leftarrow f()$.
- **D2.** [Count repeats.] If $x \ne y$, set $x \leftarrow y$ and $t \leftarrow 1$. Otherwise set $t \leftarrow t + 1$.
- **D3.** [Output from $f$.] Output the current value of $x$.

<!-- [Vol. 4A | Book Page 305 | PDF Page 322] -->
<a id="page-305"></a>

- **D4.** [Invoke $f'$.] Set $y' \leftarrow f'()$.
- **D5.** [Count repeats.] If $x' \ne y'$, set $x' \leftarrow y'$ and $t' \leftarrow 1$. Otherwise set $t' \leftarrow t' + 1$.
- **D6.** [Possibly reject $f'$.] If $t' = n$ and $x' < r$ and either $t < n$ or $x' < x$, go to D4. If $t' = n$ and $x' < r$ and $x' = x$, go to D3.
- **D7.** [Output from $f'$.] Output the current value of $x'$. Return to D3 if $t' = n$ and $x' < r$; otherwise return to D1. $\blacksquare$

The basic idea of Algorithm D is to output from $f()$ and $f'()$ alternately, making special adjustments when either sequence generates $n$ consecutive $x$'s for $x < r$. For example, when $f()$ and $f'()$ produce the 9-cycle (57), we take $r = 1$ and get

$$\begin{aligned}
t \text{ in step D2:} &\;\; 12\;\; 31211112\;\; 12312111\;\; 12123121\;\; 11121231\;\; 21111212\;\; \ldots \\
x \text{ in step D3:} &\;\; 00001102122\;\; 00011021\;\; 22000110\;\; 21220001\;\; 102122000\;\; \ldots \\
\boldsymbol{t'} \textbf{ in step D5:} &\;\; \mathbf{121211112121211112121211112121211112121211112121}\;\; \ldots \\
\boldsymbol{x'} \textbf{ in step D7:} &\;\; \mathbf{0\;\; 11021220\;\; 11021220\;\; 11021220\;\; 11021220\;\; 11021220\;\; 1}\;\; \ldots;
\end{aligned}$$

so the 81-cycle produced in steps D3 and **D7** is $0\mathbf{0}001\mathbf{1}0\mathbf{0}1\mathbf{2}1\mathbf{1}0\mathbf{2}2\mathbf{2}1\mathbf{0}\ldots 2\mathbf{2}2\mathbf{2}\,0000\mathbf{1}\ldots\,$.

The case $m = 2$ of Algorithm R was discovered by Abraham Lempel [*IEEE Trans.* **C-19** (1970), 1204–1209]; Algorithm D was not discovered until more than 25 years later [C. J. Mitchell, T. Etzion, and K. G. Paterson, *IEEE Trans.* **IT-42** (1996), 1472–1478]. By using them together, starting with simple coroutines for $n = 2$ based on (54), we can build up an interesting family of cooperating coroutines that will generate a de Bruijn cycle of length $m^n$ for any desired $m \ge 2$ and $n \ge 2$, using only $O(\log n)$ simple computations for each digit of output. (See exercise 96.) Furthermore, in the simplest case $m = 2$, this combination "R&D method" has the property that its $k$th output can be computed directly, as a function of $k$, by doing $O(n\log n)$ simple operations on $n$-bit numbers. Conversely, given any $n$-bit pattern $\beta$, the position of $\beta$ in the cycle can also be computed in $O(n\log n)$ steps. (See exercises 97–99.) No other family of binary de Bruijn cycles is presently known to have the latter property.

Our third construction of de Bruijn cycles is based on the theory of prime strings, which will be of great importance to us when we study pattern matching in Chapter 9. Suppose $\gamma = \alpha\beta$ is the concatenation of two strings; we say that $\alpha$ is a *prefix* of $\gamma$ and $\beta$ is a *suffix*. A prefix or suffix of $\gamma$ is called *proper* if its length is positive but less than the length of $\gamma$. Thus $\beta$ is a proper suffix of $\alpha\beta$ if and only if $\alpha \ne \epsilon$ and $\beta \ne \epsilon$.

**Definition P.** *A string is* prime *if it is nonempty and (lexicographically) less than all of its proper suffixes.* $\blacksquare$

For example, $01101$ is not prime, because it is greater than $01$; but $01102$ is prime, because it is less than $1102$, $102$, $02$, and $2$. (We assume that strings are composed of letters, digits, or other symbols from a linearly ordered alphabet. Lexicographic or dictionary order is the normal way to compare strings, so we write $\alpha < \beta$ and say that $\alpha$ is less than $\beta$ when $\alpha$ is lexicographically less than $\beta$. In particular, we always have $\alpha \le \alpha\beta$, and $\alpha < \alpha\beta$ if and only if $\beta \ne \epsilon$.)

<!-- [Vol. 4A | Book Page 306 | PDF Page 323] -->
<a id="page-306"></a>

Prime strings have often been called *Lyndon words*, because they were introduced by R. C. Lyndon [*Trans. Amer. Math. Soc.* **77** (1954), 202–215]; Lyndon called them "standard sequences." The simpler term "prime" is justified because of the fundamental factorization theorem in exercise 101. We will, however, continue to pay respect to Lyndon implicitly by often using the letter $\lambda$ to denote strings that are prime.

Several of the most important properties of prime strings were derived by Chen, Fox, and Lyndon in an important paper on group theory [*Annals of Math.* (2) **68** (1958), 81–95], including the following easy but basic result:

**Theorem P.** *A nonempty string that is less than all its cyclic shifts is prime.*

(The cyclic shifts of $a_1\ldots a_n$ are $a_2\ldots a_n a_1$, $a_3\ldots a_n a_1 a_2$, $\ldots$, $a_n a_1\ldots a_{n-1}$.)

*Proof.* Suppose $\gamma = \alpha\beta$ is not prime, because $\alpha \ne \epsilon$ and $\gamma \ge \beta \ne \epsilon$; but suppose $\gamma$ is also less than its cyclic shift $\beta\alpha$. Then the conditions $\beta \le \gamma < \beta\alpha$ imply that $\gamma = \beta\theta$ for some string $\theta < \alpha$. Therefore, if $\gamma$ is also less than its cyclic shift $\theta\beta$, we have $\theta < \alpha < \alpha\beta < \theta\beta$. But that is impossible, because $\alpha$ and $\theta$ have the same length. $\blacksquare$

Let $L_m(n)$ be the number of $m$-ary primes of length $n$. Every string $a_1\ldots a_n$, together with its cyclic shifts, yields $d$ distinct strings for some divisor $d$ of $n$, corresponding to exactly one prime of length $d$. For example, from $010010$ we get also $100100$ and $001001$ by cyclic shifting, and the smallest of the periodic parts $\{010, 100, 001\}$ is the prime $001$. Therefore we must have

$$\sum_{d \backslash n} d L_m(d) = m^n, \qquad \text{for all } m, n \ge 1. \tag{59}$$

This family of equations can be solved for $L_m(n)$ using exercise 4.5.3–28(a), and we obtain

$$L_m(n) = \frac{1}{n} \sum_{d \backslash n} \mu(d) m^{n/d}. \tag{60}$$

During the 1970s, Harold Fredricksen and James Maiorana discovered a beautifully simple way to generate all of the $m$-ary primes of length $n$ or less, in increasing order [*Discrete Math.* **23** (1978), 207–210]. Before we are ready to understand their algorithm, we need to consider the *$n$-extension* of a nonempty string $\lambda$, namely the first $n$ characters of the infinite string $\lambda\lambda\lambda\ldots\,$. For example, the $10$-extension of $123$ is $1231231231$. In general if $\lvert\lambda\rvert = k$, its $n$-extension is $\lambda^{\lfloor n/k \rfloor}\lambda'$, where $\lambda'$ is the prefix of $\lambda$ whose length is $n \bmod k$.

**Definition Q.** *A string is* preprime *if it is a nonempty prefix of a prime, on some alphabet.* $\blacksquare$

**Theorem Q.** *A string of length $n > 0$ is preprime if and only if it is the $n$-extension of a prime string $\lambda$ of length $k \le n$. This prime string is uniquely determined.*

*Proof.* See exercise 105. $\blacksquare$

<!-- [Vol. 4A | Book Page 307 | PDF Page 324] -->
<a id="page-307"></a>

Theorem Q states, in essence, that there is a one-to-one correspondence between primes of length $\le n$ and preprimes of length $n$. The following algorithm generates all of the $m$-ary instances, in increasing order.

**Algorithm F** (*Prime and preprime string generation*). This algorithm visits all $m$-ary $n$-tuples $(a_1, \ldots, a_n)$ such that the string $a_1\ldots a_n$ is preprime. It also identifies the index $j$ such that $a_1\ldots a_n$ is the $n$-extension of the prime $a_1\ldots a_j$.

- **F1.** [Initialize.] Set $a_1 \leftarrow \cdots \leftarrow a_n \leftarrow 0$ and $j \leftarrow 1$; also set $a_0 \leftarrow -1$.
- **F2.** [Visit.] Visit $(a_1, \ldots, a_n)$ with index $j$.
- **F3.** [Prepare to increase.] Set $j \leftarrow n$. Then if $a_j = m - 1$, decrease $j$ until finding $a_j < m - 1$.
- **F4.** [Add one.] Terminate if $j = 0$. Otherwise set $a_j \leftarrow a_j + 1$. (Now $a_1\ldots a_j$ is prime, by exercise 105(a).)
- **F5.** [Make $n$-extension.] For $k \leftarrow j + 1, \ldots, n$ (in this order) set $a_k \leftarrow a_{k-j}$. Return to F2. $\blacksquare$

For example, Algorithm F visits $32$ ternary preprimes when $m = 3$ and $n = 4$:

$$\begin{matrix}
0_{\wedge}000 & 0011_{\wedge} & 0022_{\wedge} & 0111_{\wedge} & 0122_{\wedge} & 0212_{\wedge} & 1_{\wedge}111 & 12_{\wedge}12 \\
0001_{\wedge} & 0012_{\wedge} & 01_{\wedge}01 & 0112_{\wedge} & 02_{\wedge}02 & 022_{\wedge}0 & 1112_{\wedge} & 122_{\wedge}1 \\
0002_{\wedge} & 002_{\wedge}0 & 0102_{\wedge} & 012_{\wedge}0 & 021_{\wedge}0 & 0221_{\wedge} & 112_{\wedge}1 & 1222_{\wedge} \\
001_{\wedge}0 & 0021_{\wedge} & 011_{\wedge}0 & 0121_{\wedge} & 0211_{\wedge} & 0222_{\wedge} & 1122_{\wedge} & 2_{\wedge}222
\end{matrix} \tag{61}$$

(The digits preceding '$_{\wedge}$' are the prime strings $0, 0001, 0002, 001, 0011, \ldots, 2$.)

Theorem Q explains why this algorithm is correct, because steps F3 and F4 obviously find the smallest $m$-ary prime of length $\le n$ that exceeds the previous preprime $a_1\ldots a_n$. Notice that after $a_1$ increases from $0$ to $1$, the algorithm proceeds to visit all the $(m - 1)$-ary primes and preprimes, increased by $1\ldots 1$.

Algorithm F is quite beautiful, but what does it have to do with de Bruijn cycles? Here now comes the punch line: If we output the digits $a_1, \ldots, a_j$ in step F2 whenever $j$ is a divisor of $n$, the sequence of all such digits forms a de Bruijn cycle! For example, in the case $m = 3$ and $n = 4$, the following $81$ digits are output:

$$\begin{gathered}
0\, 0001\, 0002\, 0011\, 0012\, 0021\, 0022\, 01\, 0102\, 0111\, 0112 \\
\qquad\qquad\qquad 0121\, 0122\, 02\, 0211\, 0212\, 0221\, 0222\, 1\, 1112\, 1122\, 12\, 1222\, 2.
\end{gathered} \tag{62}$$

(We omit the primes $001, 002, 011, \ldots, 122$ of (61) because their length does not divide $4$.) The reasons underlying this almost magical property are explored in exercise 108. Notice that the cycle has the correct length, by (59).

There is a sense in which the outputs of this procedure are actually equivalent to the "granddaddy" of all de Bruijn cycle constructions that work for all $m$ and $n$, namely the construction first published by M. H. Martin in *Bull. Amer. Math. Soc.* **40** (1934), 859–864: Martin's original cycle for $m = 3$ and $n = 4$ was $2222122202211\ldots 10000$, the twos' complement of (62). In fact, Fredricksen and Maiorana discovered Algorithm F almost by accident while looking for a

<!-- [Vol. 4A | Book Page 308 | PDF Page 325] -->
<a id="page-308"></a>

simple way to generate Martin's sequence. The explicit connection between their algorithm and preprime strings was not noticed until many years later, when Ruskey, Savage, and Wang carried out a careful analysis of the running time [*J. Algorithms* **13** (1992), 414–430]. The principal results of that analysis appear in exercise 107, namely

- i) The average value of $n - j$ in steps F3 and F5 is approximately $1/(m - 1)$.
- ii) The total running time to produce a de Bruijn cycle like (62) is $O(m^n)$.

### EXERCISES

**1.** *[10]* Explain how to generate all $n$-tuples $(a_1, \ldots, a_n)$ in which $l_j \le a_j \le u_j$, given lower bounds $l_j$ and upper bounds $u_j$ for each component. (Assume that $l_j \le u_j$.)

**2.** *[15]* What is the $1000000$th $n$-tuple visited by Algorithm M if $n = 10$ and $m_j = j$ for $1 \le j \le n$? *Hint:* $\left[\begin{smallmatrix} 0, & 0, & 1, & 2, & 3, & 0, & 2, & 7, & 1, & 0 \\ 1, & 2, & 3, & 4, & 5, & 6, & 7, & 8, & 9, & 10 \end{smallmatrix}\right] = 1000000$.

▶ **3.** *[M20]* How many times does Algorithm M perform step M4?

▶ **4.** *[18]* On most computers it is faster to count down to $0$ rather than up to $m$. Revise Algorithm M so that it visits all $n$-tuples in the opposite order, starting with $(m_1 - 1, \ldots, m_n - 1)$ and finishing with $(0, \ldots, 0)$.

▶ **5.** *[20]* Algorithms such as the "fast Fourier transform" (exercise 4.6.4–14) often end with an array of answers in bit-reflected order, having $A[(b_0\ldots b_{n-1})_2]$ in the place where $A[(b_{n-1}\ldots b_0)_2]$ is desired. What is a good way to rearrange the answers into proper order? [*Hint:* Reflect Algorithm M.]

**6.** *[M17]* Prove (7), the basic formula for Gray binary code.

**7.** *[20]* Figure 30(b) shows the Gray binary code for a disk that is divided into $16$ sectors. What would be a good Gray-like code to use if the number of sectors were $12$ or $60$ (for hours or minutes on a clock), or $360$ (for degrees in a circle)?

**8.** *[15]* What's an easy way to run through all $n$-bit strings of even parity, changing only two bits at each step?

**9.** *[16]* What move should follow Fig. 31, when solving the Chinese ring puzzle?

▶ **10.** *[M21]* Find a simple formula for the total number of steps $A_n$ or $B_n$ in which a ring is (a) removed or (b) replaced, in the shortest procedure for removing $n$ Chinese rings. For example, $A_3 = 4$ and $B_3 = 1$.

**11.** *[M22]* (H. J. Purkiss, 1865.) The two smallest rings of the Chinese ring puzzle can actually be taken on or off the bar simultaneously. How many steps does the puzzle require when such accelerated moves are permitted?

▶ **12.** *[25]* The *compositions* of $n$ are the sequences of positive integers that sum to $n$. For example, the compositions of $4$ are $1111, 112, 121, 13, 211, 22, 31$, and $4$. An integer $n$ has exactly $2^{n-1}$ compositions, corresponding to all subsets of the points $\{1, \ldots, n - 1\}$ that might be used to break the interval $(0 \mathinner{.\,.} n)$ into integer-sized subintervals.
- **a)** Design a loopless algorithm to generate all compositions of $n$, representing each composition as a sequential array of integers $s_1 s_2\ldots s_j$.
- **b)** Similarly, design a loopless algorithm that represents the compositions implicitly in an array of pointers $q_0 q_1\ldots q_t$, where the elements of the composition are $(q_0 - q_1)(q_1 - q_2)\ldots(q_{t-1} - q_t)$ and we have $q_0 = n$, $q_t = 0$. For example, the composition $211$ would be represented under this scheme by the pointers $q_0 = 4$, $q_1 = 2$, $q_2 = 1$, $q_3 = 0$, and with $t = 3$.

<!-- [Vol. 4A | Book Page 309 | PDF Page 326] -->
<a id="page-309"></a>

**13.** *[21]* Continuing the previous exercise, compute also the multinomial coefficient $C = \binom{n}{s_1, \ldots, s_j}$ for use as the composition $s_1\ldots s_j$ is being visited.

**14.** *[20]* Design an algorithm to generate all strings $a_1\ldots a_j$ such that $0 \le j \le n$ and $0 \le a_i < m_i$ for $1 \le i \le j$, in lexicographic order. For example, if $m_1 = m_2 = n = 2$, your algorithm should successively visit $\epsilon, 0, 00, 01, 1, 10, 11$.

▶ **15.** *[25]* Design a *loopless* algorithm to generate the strings of the previous exercise. All strings of the same length should be visited in lexicographic order as before, but strings of different lengths can be intermixed in any convenient way. For example, $0, 00, 01, \epsilon, 10, 11, 1$ is an acceptable order when $m_1 = m_2 = n = 2$.

**16.** *[23]* A loopless algorithm obviously cannot generate all binary vectors $(a_1, \ldots, a_n)$ in lexicographic order, because the number of components $a_j$ that need to change between successive visits is not bounded. Show, however, that loopless lexicographic generation does become possible if a *linked* representation is used instead of a sequential one: Suppose there are $2n + 1$ nodes $\{0, 1, \ldots, 2n\}$, each containing a $\text{LINK}$ field. The binary $n$-tuple $(a_1, \ldots, a_n)$ is represented by letting

$$\begin{aligned}
\text{LINK}(0) &= 1 + na_1; \\
\text{LINK}(j - 1 + na_{j-1}) &= j + na_j, \qquad \text{for } 1 < j \le n; \\
\text{LINK}(n + na_n) &= 0;
\end{aligned}$$

the other $n$ $\text{LINK}$ fields can have any convenient values.

**17.** *[20]* A well-known construction called the *Karnaugh map* [M. Karnaugh, *Amer. Inst. Elect. Eng. Trans.* **72**, part I (1953), 593–599] uses Gray binary code in two dimensions to display all 4-bit numbers in a $4 \times 4$ torus:

$$\begin{array}{|cccc|}
\hline
0000 & 0001 & 0011 & 0010 \\
0100 & 0101 & 0111 & 0110 \\
1100 & 1101 & 1111 & 1110 \\
1000 & 1001 & 1011 & 1010 \\
\hline
\end{array}$$

(The entries of a torus "wrap around" at the left and right and also at the top and bottom — just as if they were tiles, replicated infinitely often in a plane.) Show that, similarly, all 6-bit numbers can be arranged in an $8 \times 8$ torus so that only one coordinate position changes when we move north, south, east, or west from any point.

▶ **18.** *[20]* The *Lee weight* of a vector $u = (u_1, \ldots, u_n)$, where each component satisfies $0 \le u_j < m_j$, is defined to be

$$\nu_L(u) = \sum_{j=1}^n \min(u_j, m_j - u_j);$$

and the *Lee distance* between two such vectors $u$ and $v$ is

$$d_L(u, v) = \nu_L(u - v), \qquad \text{where } u - v = \bigl((u_1 - v_1) \bmod m_1, \ldots, (u_n - v_n) \bmod m_n\bigr).$$

(This is the minimum number of steps needed to change $u$ to $v$ if we adjust some component $u_j$ by $\pm 1$ (modulo $m_j$) in each step.)

A quaternary vector has $m_j = 4$ for $1 \le j \le n$, and a binary vector has all $m_j = 2$. Find a simple one-to-one correspondence between quaternary vectors $u = (u_1, \ldots, u_n)$ and binary vectors $u' = (u'_1, \ldots, u'_{2n})$, with the property that $\nu_L(u) = \nu(u')$ and $d_L(u, v) = \nu(u' \oplus v')$.

<!-- [Vol. 4A | Book Page 310 | PDF Page 327] -->
<a id="page-310"></a>

**19.** *[23]* (*The octacode.*) Let $g(x) = x^3 + 2x^2 + x - 1$.
- **a)** Use one of the algorithms in this section to evaluate $\sum z_{u_0} z_{u_1} z_{u_2} z_{u_3} z_{u_4} z_{u_5} z_{u_6} z_{u_\infty}$, a polynomial in the variables $z_0$, $z_1$, $z_2$, and $z_3$, summed over all $256$ polynomials

$$(v_0 + v_1 x + v_2 x^2 + v_3 x^3)g(x) \bmod 4 = u_0 + u_1 x + u_2 x^2 + u_3 x^3 + u_4 x^4 + u_5 x^5 + u_6 x^6$$

for $0 \le v_0, v_1, v_2, v_3 < 4$, where $u_\infty$ is chosen so that $0 \le u_\infty < 4$ and $(u_0 + u_1 + u_2 + u_3 + u_4 + u_5 + u_6 + u_\infty) \bmod 4 = 0$.
- **b)** Construct a set of $256$ 16-bit numbers that differ from each other in at least six different bit positions. (Such a set, first discovered by Nordstrom and Robinson [*Information and Control* **11** (1967), 613–616], is essentially unique.)

**20.** *[M36]* The 16-bit codewords in the previous exercise can be used to transmit $8$ bits of information, allowing transmission errors to be corrected if any one or two bits are corrupted; furthermore, mistakes will be detected (but not necessarily correctable) if any three bits are received incorrectly. Devise an algorithm that either finds the nearest codeword to a given 16-bit number $u'$ or determines that at least three bits of $u'$ are erroneous. How does your algorithm decode the number $(1100100100001111)_2$? [*Hint:* Use the facts that $x^7 \equiv 1$ (modulo $g(x)$ and $4$), and that every quaternary polynomial of degree $< 3$ is congruent to $x^j + 2x^k$ (modulo $g(x)$ and $4$) for some $j, k \in \{0, 1, 2, 3, 4, 5, 6, \infty\}$, where $x^\infty = 0$.]

**21.** *[M30]* A $t$-subcube of an $n$-cube can be represented by a string like $\ast\ast 10\ast\ast 0\ast$, containing $t$ asterisks and $n - t$ specified bits. If all $2^n$ binary $n$-tuples are written in lexicographic order, the elements belonging to such a subcube appear in $2^{t'}$ clusters of consecutive entries, where $t'$ is the number of asterisks that lie to the left of the rightmost specified bit. (In the example given, $n = 8$, $t = 5$, and $t' = 4$.) But if the $n$-tuples are written in Gray binary order, the number of clusters might be reduced. For example, the $(n - 1)$-subcubes $\ast\ldots\ast 0$ and $\ast\ldots\ast 1$ occur in only $2^{n-2} + 1$ and $2^{n-2}$ clusters, respectively, when Gray binary order is used, not in $2^{n-1}$ of them.
- **a)** Explain how to compute $C(\alpha)$, the number of Gray binary clusters of the subcube defined by a given string $\alpha$ of asterisks, $0$s, and $1$s. What is $C(\ast\ast 10\ast\ast 0\ast)$?
- **b)** Prove that $C(\alpha)$ always lies between $2^{t'-1}$ and $2^{t'}$, inclusive.
- **c)** What is the average value of $C(\alpha)$, over all $2^{n-t}\binom{n}{t}$ possible $t$-subcubes?

▶ **22.** *[22]* A "right subcube" is a subcube such as $0110\ast\ast$ in which all the asterisks appear after all the specified digits. Any binary trie (Section 6.3) can be regarded as a way to partition a cube into disjoint right subcubes, as in Fig. 36(a). If we interchange the left and right subtries of every right subtrie, proceeding downward from the root, we obtain a *Gray binary trie*, as in Fig. 36(b).

Prove that if the "lieves" of a Gray binary trie are traversed in order, from left to right, consecutive lieves correspond to adjacent subcubes. (Subcubes are adjacent if they contain adjacent vertices. For example, $00\ast\ast$ is adjacent to $011\ast$ because the first contains $0010$ and the second contains $0110$; but $011\ast$ is not adjacent to $10\ast\ast$.)

![Fig. 36. (a) Normal binary trie. (b) Gray binary trie.](../../assets/vol4a/fig_07_2_1_1_36.png)

<!-- [Vol. 4A | Book Page 311 | PDF Page 328] -->
<a id="page-311"></a>

**23.** *[20]* Suppose $g(k) \oplus 2^j = g(l)$. What is a simple way to find $l$, given $j$ and $k$?

**24.** *[M21]* Consider extending the Gray binary function $g$ to all 2-adic integers (see Section 7.1.3). What is the corresponding inverse function $g^{[-1]}$?

▶ **25.** *[M25]* Prove that if $g(k)$ and $g(l)$ differ in $t > 0$ bits, and if $0 \le k, l < 2^n$, then $\lceil 2^t/3 \rceil \le \lvert k - l \rvert \le 2^n - \lceil 2^t/3 \rceil$.

**26.** *[25]* (Frank Ruskey.) For which integers $N$ is it possible to generate all of the nonnegative integers less than $N$ in such a way that only one bit of the binary representation changes at each step?

▶ **27.** *[20]* Let $S_0 = \{1\}$ and $S_{n+1} = 1/(2 + S_n) \cup 1/(2 - S_n)$; thus, for example,

$$S_2 = \left\{\frac{1}{2 + \cfrac{1}{2 + 1}},\, \frac{1}{2 + \cfrac{1}{2 - 1}},\, \frac{1}{2 - \cfrac{1}{2 + 1}},\, \frac{1}{2 - \cfrac{1}{2 - 1}}\right\} = \left\{\frac{3}{7},\, \frac{1}{3},\, \frac{3}{5},\, 1\right\},$$

and $S_n$ has $2^n$ elements that lie between $\frac{1}{3}$ and $1$. Compute the $10^{10}$th smallest element of $S_{100}$.

**28.** *[M27]* A *median* of $n$-bit strings $\{\alpha_1, \ldots, \alpha_t\}$, where $\alpha_k$ has the binary representation $\alpha_k = a_{k(n-1)}\ldots a_{k0}$, is a string $\hat{\alpha} = a_{n-1}\ldots a_0$ whose bits $a_j$ for $0 \le j < n$ agree with the majority of the bits $a_{kj}$ for $1 \le k \le t$. (If $t$ is even and the bits $\alpha_{kj}$ are half $0$ and half $1$, the median bit $a_j$ can be either $0$ or $1$.) For example, the strings $\{0010, 0100, 0101, 1110\}$ have two medians, $0100$ and $0110$, which we can denote by $01\ast 0$.
- **a)** Find a simple way to describe the medians of $G_t = \{g(0), \ldots, g(t - 1)\}$, the first $t$ Gray binary strings, when $0 < t \le 2^n$.
- **b)** Prove that if $\alpha = a_{n-1}\ldots a_0$ is such a median, and if $2^{n-1} < t < 2^n$, then the string $\beta$ obtained from $\alpha$ by complementing any bit $a_j$ is also an element of $G_t$.

**29.** *[M24]* If integer values $k$ are transmitted as $n$-bit Gray binary codes $g(k)$ and received with errors described by a bit pattern $p = (p_{n-1}\ldots p_0)_2$, the average numerical error is

$$\frac{1}{2^n} \sum_{k=0}^{2^n-1} \left\lvert g^{[-1]}\bigl(g(k) \oplus p\bigr) - k \right\rvert,$$

assuming that all values of $k$ are equally likely. Show that this sum is equal to $\sum_{k=0}^{2^n-1} \lvert(k \oplus p) - k\rvert / 2^n$, just as if Gray binary code were not used, and evaluate it explicitly.

▶ **30.** *[M27]* (*Gray permutation.*) Design a one-pass algorithm to replace the array elements $(X_0, X_1, X_2, \ldots, X_{2^n-1})$ by $(X_{g(0)}, X_{g(1)}, X_{g(2)}, \ldots, X_{g(2^n-1)})$, using only a constant amount of auxiliary storage. *Hint:* Considering the function $g(n)$ as a permutation of all nonnegative integers, show that the set

$$L = \bigl\{0, 1, (10)_2, (100)_2, (100\ast)_2, (100\ast 0)_2, (100\ast 0\ast)_2, \ldots\bigr\}$$

is the set of *cycle leaders* (the smallest elements of the cycles).

**31.** *[HM35]* (*Gray fields.*) Let $f_n(x) = g(r_n(x))$ denote the operation of reflecting the bits of an $n$-bit binary string as in exercise 5 and then converting to Gray binary code. For example, the operation $f_3(x)$ takes $(001)_2 \mapsto (110)_2 \mapsto (010)_2 \mapsto (011)_2 \mapsto (101)_2 \mapsto (111)_2 \mapsto (100)_2 \mapsto (001)_2$, hence all of the nonzero possibilities appear in a single cycle. Therefore we can use $f_3$ to define a field of $8$ elements, with $\oplus$ as the

<!-- [Vol. 4A | Book Page 312 | PDF Page 329] -->
<a id="page-312"></a>

addition operator and with multiplication defined by the rule

$$f_3^{[j]}(1) \times f_3^{[k]}(1) = f_3^{[j+k]}(1) = f_3^{[j]}\bigl(f_3^{[k]}(1)\bigr).$$

The functions $f_2$, $f_5$, and $f_6$ have the same nice property. But $f_4$ does not, because $f_4\bigl((1011)_2\bigr) = (1011)_2$.

Find all $n \le 100$ for which $f_n$ defines a field of $2^n$ elements.

**32.** *[M20]* True or false: Walsh functions satisfy $w_k(-x) = (-1)^k w_k(x)$.

▶ **33.** *[M20]* Prove the Rademacher-to-Walsh law (17).

**34.** *[M21]* The *Paley functions* $p_k(x)$ are defined by

$$p_0(x) = 1 \qquad\text{and}\qquad p_k(x) = (-1)^{\lfloor 2x \rfloor k} p_{\lfloor k/2 \rfloor}(2x).$$

Show that $p_k(x)$ has a simple expression in terms of Rademacher functions, analogous to (17), and relate Paley functions to Walsh functions.

**35.** *[HM23]* The $2^n \times 2^n$ Paley matrix $P_n$ is obtained from Paley functions just as the Walsh matrix $W_n$ is obtained from Walsh functions. (See (20).) Find interesting relations between $P_n$, $W_n$, and the Hadamard matrix $H_n$. Prove that all three matrices are symmetric.

**36.** *[21]* Spell out the details of an efficient algorithm to compute the Walsh transform $(x_0, \ldots, x_{2^n-1})$ of a given vector $(X_0, \ldots, X_{2^n-1})$.

**37.** *[HM23]* Let $z_{kl}$ be the location of the $l$th sign change in $w_k(x)$, for $1 \le l \le k$ and $0 < z_{kl} < 1$. Prove that $\lvert z_{kl} - l/(k + 1) \rvert = O\bigl((\log k)/k\bigr)$.

▶ **38.** *[M25]* Devise a ternary generalization of Walsh functions.

▶ **39.** *[HM30]* (J. J. Sylvester.) The rows of $\left(\begin{smallmatrix} a & b \\ b & -a \end{smallmatrix}\right)$ are orthogonal to each other and have the same magnitude; therefore the matrix identity

$$\begin{aligned}
\begin{pmatrix} A & B \end{pmatrix} \begin{pmatrix} a^2+b^2 & 0 \\ 0 & a^2+b^2 \end{pmatrix} \begin{pmatrix} A \\ B \end{pmatrix} &= \begin{pmatrix} A & B \end{pmatrix} \begin{pmatrix} a & b \\ b & -a \end{pmatrix} \begin{pmatrix} a & b \\ b & -a \end{pmatrix} \begin{pmatrix} A \\ B \end{pmatrix} \\
&= \begin{pmatrix} Aa+Bb & Ab-Ba \end{pmatrix} \begin{pmatrix} aA+bB \\ bA-aB \end{pmatrix}
\end{aligned}$$

implies the sum-of-two-squares identity $(a^2 + b^2)(A^2 + B^2) = (aA + bB)^2 + (bA - aB)^2$. Similarly, the matrix

$$\begin{pmatrix}
a & b & c & d \\
b & -a & d & -c \\
d & c & -b & -a \\
c & -d & -a & b
\end{pmatrix}$$

leads to the sum-of-four-squares identity

$$\begin{aligned}
(a^2 + b^2 + c^2 + d^2)(A^2 + B^2 + C^2 + D^2) &= (aA + bB + cC + dD)^2 + (bA - aB + dC - cD)^2 \\
&\quad + (dA + cB - bC - aD)^2 + (cA - dB - aC + bD)^2.
\end{aligned}$$

- **a)** Attach the signs of the matrix $H_3$ in (21) to the symbols $\{a, b, c, d, e, f, g, h\}$, obtaining a matrix with orthogonal rows and a sum-of-eight-squares identity.
- **b)** Generalize to $H_4$ and higher-order matrices.

▶ **40.** *[21]* Would the text's five-letter word computation scheme produce correct answers also if the masks in step W2 were computed as $m_j = z \mathbin{\&} (2^{5j} - 1)$ for $0 \le j < 5$?

**41.** *[25]* If we use only the $3000$ most common five-letter words — thereby omitting $\texttt{ducky}$, $\texttt{duces}$, $\texttt{dunks}$, $\texttt{dinks}$, $\texttt{dinky}$, $\texttt{dices}$, $\texttt{dicey}$, $\texttt{dicky}$, $\texttt{dicks}$, $\texttt{picky}$, $\texttt{pinky}$, $\texttt{punky}$, and $\texttt{pucks}$ from (23) — how many valid words can still be generated from a single pair?

<!-- [Vol. 4A | Book Page 313 | PDF Page 330] -->
<a id="page-313"></a>

**42.** *[35]* (M. L. Fredman.) Algorithm L uses $\Theta(n\log n)$ bits of auxiliary memory for focus pointers as it chooses the Gray binary bit $a_j$ to complement next. Step L3 examines $\Theta(\log n)$ of the auxiliary bits, and it occasionally changes $\Omega(\log n)$ of them.

Show that, from a theoretical standpoint, we can do better: The $n$-bit Gray binary code can be generated by changing at most $2$ auxiliary bits between visits. (We still allow ourselves to examine $O(\log n)$ of the auxiliary bits on each step, so that we know which of them should be changed.)

**43.** *[47]* Determine $d(6)$, the number of 6-bit Gray cycles. (See (26).)

**44.** *[M20]* Show that $d(n) \le \binom{M(n)}{2}$, if the $n$-cube has $M(n)$ perfect matchings.

**45.** *[M40]* (T. Feder and C. Subi, 2009.) This exercise constructs a large number of Gray cycles in the $(4r + 2)$-cube $G = G_4 \mathbin{\square} G_3 \mathbin{\square} G_2 \mathbin{\square} G_1 \mathbin{\square} G_0 \mathbin{\square} G_{-1}$, where $G_i$ is an $r$-cube for $i > 0$ and $G_0 = G_{-1} = P_2$. The vertices $v$ are $(4r + 2)$-bit strings $v_4\ldots v_0 v_{-1}$, where $v_i$ has $r$ bits for $i > 0$ and $1$ bit for $i \le 0$. The "signature" of $v$ is the 4-bit string $\sigma(v) = s_4 s_3 s_2(s_1 \oplus v_0)$, where $s_i$ is the parity of $v_i$. We treat bit strings as binary numbers.

For $1 \le l \le 4$, let $\mathcal{M}_l(v)$ be a perfect matching in $G$ with $v \mathrel{\text{---}} v' = v'_4\ldots v'_0 v'_{-1}$ and $v'_i = v_i$ for $i \ne l$. (Note that $\mathcal{M}_l(v') = v$.) Also define $\mathcal{M}_0(v) = v \oplus 2$. Consider the cycles formed by the edges $v \mathrel{\text{---}} \mathcal{M}_{l(v)}(v)$, where $l(v)$ depends on $v$'s signature:

$$\begin{array}{rcccccccccccccccc}
\sigma(v) = & \scriptstyle 0000 & \scriptstyle 0001 & \scriptstyle 0011 & \scriptstyle 0010 & \scriptstyle 0110 & \scriptstyle 0111 & \scriptstyle 0101 & \scriptstyle 0100 & \scriptstyle 1100 & \scriptstyle 1101 & \scriptstyle 1111 & \scriptstyle 1110 & \scriptstyle 1010 & \scriptstyle 1011 & \scriptstyle 1001 & \scriptstyle 1000 \\
l(v) = & 0 & 2 & 0 & 3 & 1 & 2 & 0 & 4 & 1 & 2 & 1 & 3 & 1 & 2 & 0 & 4
\end{array}$$

- **a)** Suppose $r = 2$ and $\mathcal{M}_l(v) = v \oplus 2^{2l+s_{l-1}}$ for $l > 1$ and $\mathcal{M}_1(v) = v \oplus 2^{2+(v_0 \oplus v_{-1})}$. What cycle contains vertex $0\ldots 0$ in this case?
- **b)** A vertex whose signature is a power of $2$ is called a "ground vertex." Four vertices with the same $v_4\ldots v_1$ are called "siblings." Define $u \equiv v$ if $u$ and $v$ are in the same cycle, or if $u$ and $v$ are sibling ground vertices, or if a chain of such equivalences leads from $u$ to $v$. Explain how to construct cycles in $G$ for each equivalence class.
- **c)** Furthermore, if $u$ and $v$ are sibling ground vertices, there is such a cycle that retains the edges $\{u \oplus 2 \mathrel{\text{---}} u,\, v \oplus 2 \mathrel{\text{---}} v\}$ of the original cycles.
- **d)** Finally, show how to convert the cycles of (b) and (c) into a single cycle.
- **e)** When $\mathcal{M}_1, \ldots, \mathcal{M}_4$ vary, how many different Hamiltonian cycles do we get?

**46.** *[M23]* Extend exercise 45 to the $(kr + 2)$-cube, for $k$ even.

**47.** *[HM24]* What asymptotic estimates do exercises 44 and 46 give for $d(n)^{1/2^n}$?

**48.** *[HM48]* Determine the asymptotic behavior of $d(n)^{1/2^n}$ as $n \to \infty$.

**49.** *[20]* Prove that for all $n \ge 1$ there is a $2n$-bit Gray cycle in which $v_{k+2^{2n-1}}$ is the complement of $v_k$, for all $k \ge 0$.

▶ **50.** *[21]* Find a construction like that of Theorem D but with $l$ even.

**51.** *[M24]* (*Balanced Gray cycles.*) Complete the proof of Corollary B to Theorem D.

**52.** *[M20]* Prove that if the transition counts of an $n$-bit Gray cycle satisfy $c_0 \le c_1 \le \cdots \le c_{n-1}$, we must have $c_0 + \cdots + c_{j-1} \ge 2^j$, with equality when $j = n$.

**53.** *[M46]* If the numbers $(c_0, \ldots, c_{n-1})$ are even and satisfy the condition of the previous exercise, is there always an $n$-bit Gray cycle with these transition counts?

**54.** *[M20]* (H. S. Shapiro, 1953.) Show that if a sequence of integers $(a_1, \ldots, a_{2^n})$ contains only $n$ distinct values, then there is a subsequence whose product $a_{k+1} a_{k+2}\ldots a_l$ is a perfect square, for some $0 \le k < l \le 2^n$. However, this conclusion might not be true if we disallow the case $l = 2^n$.

▶ **55.** *[35]* (F. Ruskey and C. Savage, 1993.) If $(v_0, \ldots, v_{2^n-1})$ is an $n$-bit Gray cycle, the pairs $\bigl\{\{v_{2k}, v_{2k+1}\} \bigm| 0 \le k < 2^{n-1}\bigr\}$ form a perfect matching between the vertices

<!-- [Vol. 4A | Book Page 314 | PDF Page 331] -->
<a id="page-314"></a>

of even and odd parity in the $n$-cube. Conversely, does every such perfect matching arise as "half" of some $n$-bit Gray cycle?

**56.** *[M30]* (E. N. Gilbert, 1958.) Say that two Gray cycles are equivalent if their delta sequences can be made equal by permuting the coordinate names, or by reversing the cycle and/or starting the cycle at a different place. Show that the $2688$ different 4-bit Gray cycles fall into just $9$ equivalence classes.

**57.** *[32]* Consider a graph whose vertices are the $2688$ possible 4-bit Gray cycles, where two such cycles are adjacent if they are related by one of the following simple transformations:

![Transformations of Hamiltonian cycles: Before, After Type 1, After Type 2, After Type 3, After Type 4.](../../assets/vol4a/fig_07_2_1_1_ex57_transformations.png)

(Type 1 changes arise when the cycle can be broken into two parts and reassembled with one part reversed. Types 2, 3, and 4 arise when the cycle can be broken into three parts and reassembled after reversing $0$, $1$, or $2$ of the parts. The parts need not have equal size. Such transformations of Hamiltonian cycles are often possible.)

Write a program to discover which 4-bit Gray cycles are transformable into each other, by finding the connected components of the graph; restrict consideration to only one of the four types at a time.

▶ **58.** *[21]* Let $\alpha$ be the delta sequence of an $n$-bit Gray cycle, and obtain $\beta$ from $\alpha$ by changing $q$ occurrences of $0$ to $n$, where $q$ is odd. Prove that $\beta\beta$ is the delta sequence of an $(n + 1)$-bit Gray cycle.

**59.** *[22]* The 5-bit Gray cycle of (30) is *nonlocal* in the sense that no $2^t$ consecutive elements belong to a single $t$-subcube, for $1 < t < n$. Prove that nonlocal $n$-bit Gray cycles exist for all $n \ge 5$. [*Hint:* See the previous exercise.]

**60.** *[20]* Show that the run-length-bound function satisfies $r(n + 1) \ge r(n)$.

**61.** *[M30]* Show that $r(m + n) \ge r(m) + r(n) - 1$ if (a) $m = 2$ and $2 < r(n) < 8$; or (b) $m \le n$ and $r(n) \le 2^{m-3}$.

**62.** *[46]* Does $r(8) = 6$?

**63.** *[30]* (Luis Goddyn.) Prove that $r(10) \ge 8$.

▶ **64.** *[HM35]* (L. Goddyn and P. Gvozdjak.) An $n$-bit *Gray stream* is a sequence of permutations $(\sigma_0, \sigma_1, \ldots, \sigma_{l-1})$ where each $\sigma_k$ is a permutation of the vertices of the $n$-cube, taking every vertex to one of its neighbors.
- **a)** Suppose $(u_0, \ldots, u_{2^m-1})$ is an $m$-bit Gray cycle and $(\sigma_0, \sigma_1, \ldots, \sigma_{2^m-1})$ is an $n$-bit Gray stream. Let $v_0 = 0\ldots 0$ and $v_{k+1} = v_k \sigma_k$, where $\sigma_k = \sigma_{k \bmod 2^m}$ if $k \ge 2^m$. Under what conditions is the sequence

$$W = (u_0 v_0,\, u_0 v_1,\, u_1 v_1,\, u_1 v_2,\, \ldots,\, u_{2^{m+n-1}-1} v_{2^{m+n-1}-1},\, u_{2^{m+n-1}-1} v_{2^{m+n-1}})$$

an $(m + n)$-bit Gray cycle?
- **b)** Show that if $m$ is sufficiently large, there is an $n$-bit Gray stream satisfying the conditions of (a) for which all run lengths of the sequence $(v_0, v_1, \ldots)$ are $\ge n - 2$.
- **c)** Apply these results to prove that $r(n) \ge n - O(\log n)$.

**65.** *[30]* (Brett Stevens.) In Samuel Beckett's play *Quad*, the stage begins and ends empty; $n$ actors enter and exit one at a time, running through all $2^n$ possible subsets, and the actor who leaves is always the one whose previous entrance was earliest. When

<!-- [Vol. 4A | Book Page 315 | PDF Page 332] -->
<a id="page-315"></a>

$n = 4$, as in the actual play, some subsets are necessarily repeated. Show, however, that there is a perfect pattern with exactly $2^n$ entrances and exits when $n = 5$.

**66.** *[40]* Is there a perfect Beckett–Gray pattern for $8$ actors?

**67.** *[20]* Sometimes it is desirable to run through all $n$-bit binary strings by changing as *many* bits as possible from one step to the next, for example when testing a physical circuit for reliable behavior in worst-case conditions. Explain how to traverse all binary $n$-tuples in such a way that each step changes $n$ or $n - 1$ bits, alternately.

**68.** *[21]* Rufus Q. Perverse decided to construct an *anti-Gray* ternary code, in which each $n$-trit number differs from its neighbors in *every* digit position. Is such a code possible for all $n$?

▶ **69.** *[M25]* Modify the definition of Gray binary code (7) by letting

$$h(k) = \bigl(\ldots(b_6 \oplus b_5)(b_5 \oplus b_4)(b_4 \oplus b_3 \oplus b_2 \oplus b_0)(b_3 \oplus b_0)(b_2 \oplus b_1 \oplus b_0)b_1\bigr)_2,$$

when $k = (\ldots b_5 b_4 b_3 b_2 b_1 b_0)_2$.
- **a)** Show that the sequence $h(0), h(1), \ldots, h(2^n - 1)$ runs through all $n$-bit numbers in such a way that exactly $3$ bits change each time, when $n > 3$.
- **b)** Generalize this rule to obtain sequences in which exactly $t$ bits change at each step, when $t$ is odd and $n > t$.

**70.** *[21]* How many monotonic $n$-bit Gray codes exist for $n = 5$ and $n = 6$?

**71.** *[M22]* Derive (45), the recurrence that defines the Savage–Winkler permutations.

**72.** *[20]* What is the Savage–Winkler code from $00000$ to $11111$?

▶ **73.** *[32]* Design an efficient algorithm to construct the delta sequence of an $n$-bit monotonic Gray code.

**74.** *[M25]* (Savage and Winkler.) How far apart can adjacent vertices of the $n$-cube be, in a monotonic Gray code?

**75.** *[32]* Find all 5-bit Gray paths $v_0, \ldots, v_{31}$ that are *trend-free*, in the sense that $\sum_{k=0}^{31} k(-1)^{v_{kj}} = 0$ in each coordinate position $j$.

**76.** *[M25]* Prove that trend-free $n$-bit Gray codes exist for all $n \ge 5$.

**77.** *[21]* Modify Algorithm H in order to visit mixed-radix $n$-tuples in *modular* Gray order.

**78.** *[M26]* Prove the conversion formulas (50) and (51) for reflected mixed-radix Gray codes, and derive analogous formulas for the modular case.

▶ **79.** *[M22]* When is the last $n$-tuple of the (a) reflected (b) modular mixed-radix Gray code adjacent to the first?

**80.** *[M20]* Explain how to run through all divisors of a number, given its prime factorization $p_1^{e_1}\ldots p_t^{e_t}$, repeatedly multiplying or dividing by a single prime at each step.

**81.** *[M21]* Let $(a_0, b_0), (a_1, b_1), \ldots, (a_{m^2-1}, b_{m^2-1})$ be the 2-digit $m$-ary modular Gray code. Show that, if $m > 2$, every edge $(x, y) \mathrel{\text{---}} (x, (y + 1) \bmod m)$ and $(x, y) \mathrel{\text{---}} ((x + 1) \bmod m, y)$ occurs in one of the two cycles

$$\begin{aligned}
(a_0, b_0) \mathrel{\text{---}} (a_1, b_1) \mathrel{\text{---}} \cdots \mathrel{\text{---}} (a_{m^2-1}, b_{m^2-1}) \mathrel{\text{---}} (a_0, b_0), \\
(b_0, a_0) \mathrel{\text{---}} (b_1, a_1) \mathrel{\text{---}} \cdots \mathrel{\text{---}} (b_{m^2-1}, a_{m^2-1}) \mathrel{\text{---}} (b_0, a_0).
\end{aligned}$$

▶ **82.** *[M25]* (G. Ringel, 1956.) Use the previous exercise to deduce that there exist four 8-bit Gray cycles that, together, cover all edges of the 8-cube.

**83.** *[41]* Can four *balanced* 8-bit Gray cycles cover all edges of the 8-cube?

<!-- [Vol. 4A | Book Page 316 | PDF Page 333] -->
<a id="page-316"></a>

▶ **84.** *[25]* (Howard L. Dyckman.) Figure 37 shows a fascinating puzzle called Loony Loop or the Gordian Knot, in which the object is to remove a flexible cord from the rigid loops that surround it. Show that the solution to this puzzle is inherently related to the reflected Gray ternary code.

![Fig. 37. The Loony Loop puzzle.](../../assets/vol4a/fig_07_2_1_1_37.png)

▶ **85.** *[M25]* (Dana Richards.) If $\Gamma = (\alpha_0, \ldots, \alpha_{t-1})$ is any sequence of $t$ strings and $\Gamma' = (\alpha'_0, \ldots, \alpha'_{t'-1})$ is any sequence of $t'$ strings, the *boustrophedon product* $\Gamma \wr \Gamma'$ is the sequence of $tt'$ strings that begins

$$(\alpha_0\alpha'_0, \ldots, \alpha_0\alpha'_{t'-1}, \alpha_1\alpha'_{t'-1}, \ldots, \alpha_1\alpha'_0, \alpha_2\alpha'_0, \ldots, \alpha_2\alpha'_{t'-1}, \alpha_3\alpha'_{t'-1}, \ldots)$$

and ends with $\alpha_{t-1}\alpha'_0$ if $t$ is even, $\alpha_{t-1}\alpha'_{t'-1}$ if $t$ is odd. For example, the basic definition of Gray binary code in (5) can be expressed in this notation as $\Gamma_n = (0, 1) \wr \Gamma_{n-1}$ when $n > 0$. Prove that the operation $\wr$ is associative, hence $\Gamma_{m+n} = \Gamma_m \wr \Gamma_n$.

▶ **86.** *[26]* Define an infinite Gray code that runs through all possible nonnegative integer $n$-tuples $(a_1, \ldots, a_n)$ in such a way that $\max(a_1, \ldots, a_n) \le \max(a'_1, \ldots, a'_n)$ when $(a_1, \ldots, a_n)$ is followed by $(a'_1, \ldots, a'_n)$.

**87.** *[27]* Continuing the previous exercise, define an infinite Gray code that runs through *all* integer $n$-tuples $(a_1, \ldots, a_n)$, in such a way that $\max(\lvert a_1 \rvert, \ldots, \lvert a_n \rvert) \le \max(\lvert a'_1 \rvert, \ldots, \lvert a'_n \rvert)$ when $(a_1, \ldots, a_n)$ is followed by $(a'_1, \ldots, a'_n)$.

▶ **88.** *[25]* After Algorithm K has terminated in step K4, what would happen if we immediately restarted it in step K2?

▶ **89.** *[25]* (*Gray code for Morse code.*) The Morse code words of length $n$ (exercise 4.5.3–32) are strings of dots and dashes, where $n$ is the number of dots plus twice the number of dashes.
- **a)** Show that it is possible to generate all Morse code words of length $n$ by successively changing a dash to two dots or vice versa. For example, the path for $n = 3$ must be $\,\begin{smallmatrix}\bullet\end{smallmatrix}\!\text{---},\, \begin{smallmatrix}\bullet\,\bullet\,\bullet\end{smallmatrix},\, \text{---}\!\begin{smallmatrix}\bullet\end{smallmatrix}\,$ or its reverse.
- **b)** What string follows $\,\begin{smallmatrix}\bullet\end{smallmatrix}\!\text{---}\,\text{---}\,\begin{smallmatrix}\bullet\,\bullet\end{smallmatrix}\,\text{---}\,\text{---}\,\begin{smallmatrix}\bullet\end{smallmatrix}\,\text{---}\!\begin{smallmatrix}\bullet\end{smallmatrix}\,$ in your sequence for $n = 15$?

**90.** *[26]* For what values of $n$ can the Morse code words be arranged in a *cycle*, under the ground rules of exercise 89? [*Hint:* The number of code words is $F_{n+1}$.]

▶ **91.** *[34]* Design a loopless algorithm to visit all binary $n$-tuples $(a_1, \ldots, a_n)$ such that $a_1 \le a_2 \ge a_3 \le a_4 \ge \cdots\,$. [The number of such $n$-tuples is $F_{n+2}$.]

**92.** *[M30]* Is there an infinite sequence $\Phi_n$ whose first $m^n$ elements form an $m$-ary de Bruijn cycle, for all $m$? [The case $n = 2$ is solved in (54).]

▶ **93.** *[M28]* Prove that Algorithm R outputs a de Bruijn cycle as advertised.

**94.** *[22]* What is the output of Algorithm D when $m = 5$, $n = 1$, and $r = 3$, if the coroutines $f()$ and $f'()$ generate the trivial cycles $01234\;01234\;01\ldots$?

<!-- [Vol. 4A | Book Page 317 | PDF Page 334] -->
<a id="page-317"></a>

▶ **95.** *[M23]* Suppose an infinite sequence $a_0 a_1 a_2\ldots$ of period $p$ is interleaved with an infinite sequence $b_0 b_1 b_2\ldots$ of period $q$ to form the infinite cyclic sequence

$$c_0 c_1 c_2 c_3 c_4 c_5\ldots = a_0 b_0 a_1 b_1 a_2 b_2\ldots\,.$$

- **a)** Under what circumstances does $c_0 c_1 c_2\ldots$ have period $pq$? (The "period" of a sequence $a_0 a_1 a_2\ldots\,$, for the purposes of this exercise, is the smallest integer $p > 0$ such that $a_k = a_{k+p}$ for all $k \ge 0$.)
- **b)** Which $2n$-tuples would occur as consecutive outputs of Algorithm D if step D6 were changed to say simply "If $t' = n$ and $x' < r$, go to D4"?
- **c)** Prove that Algorithm D outputs a de Bruijn cycle as advertised.

▶ **96.** *[M28]* Suppose a family of coroutines has been set up to generate a de Bruijn cycle of length $m^n$ using Algorithms R and D, based recursively on simple coroutines like Algorithm S for the base case $n = 2$, and using Algorithm D when $n > 2$ is even.
- **a)** How many coroutines $(R_n, D_n, S_n)$ of each type will there be?
- **b)** What is the maximum number of coroutine activations needed to get one top-level digit of output?

**97.** *[M29]* The purpose of this exercise is to analyze the de Bruijn cycles constructed by Algorithms R and D in the important special case $m = 2$. Let $f_n(k)$ be the $(k + 1)$st bit of the $2^n$-cycle, so that $f_n(k) = 0$ for $0 \le k < n$. Also let $j_n$ be the index such that $0 \le j_n < 2^n$ and $f_n(k) = 1$ for $j_n \le k < j_n + n$.
- **a)** Write out the cycles $\bigl(f_n(0)\ldots f_n(2^n - 1)\bigr)$ for $n = 2$, $3$, $4$, and $5$.
- **b)** Prove that, for all even values of $n$, there is a number $\delta_n = \pm 1$ such that we have

$$f_{n+1}(k) \equiv \begin{cases}
\Sigma f_n(k), & \text{if } 0 < k \le j_n \text{ or } 2^n + j_n < k \le 2^{n+1}, \\
1 + \Sigma f_n(k + \delta_n), & \text{if } j_n < k \le 2^n + j_n,
\end{cases}$$

where the congruence is modulo $2$. (In this formula $\Sigma f$ stands for the summation function $\Sigma f(k) = \sum_{j=0}^{k-1} f(j)$.) Hence $j_{n+1} = 2^n - \delta_n$ when $n$ is even.
- **c)** Let $\bigl(c_n(0) c_n(1)\ldots c_n(2^{2n} - 5)\bigr)$ be the cycle produced when the simplified version of Algorithm D in exercise 95(b) is applied to $f_n()$. Where do the $(2n - 1)$-tuples $1^{2n-1}$ and $(01)^{n-1}0$ occur in this cycle?
- **d)** Use the results of (c) to express $f_{2n}(k)$ in terms of $f_n()$.
- **e)** Find a (somewhat) simple formula for $j_n$ as a function of $n$.

**98.** *[M34]* Continuing the previous exercise, design an efficient algorithm to compute $f_n(k)$, given $n \ge 2$ and $k \ge 0$.

▶ **99.** *[M23]* Exploit the technology of the previous exercises to design an efficient algorithm that locates any given $n$-bit string in the cycle $\bigl(f_n(0) f_n(1)\ldots f_n(2^n - 1)\bigr)$.

**100.** *[40]* Do the de Bruijn cycles of exercise 97 provide a useful source of pseudo-random bits when $n$ is large?

▶ **101.** *[M30]* (*Unique factorization of strings into nonincreasing primes.*)
- **a)** Prove that if $\lambda$ and $\lambda'$ are prime, then $\lambda\lambda'$ is prime if $\lambda < \lambda'$.
- **b)** Consequently every string $\alpha$ can be written in the form

$$\alpha = \lambda_1 \lambda_2 \ldots \lambda_t, \qquad \lambda_1 \ge \lambda_2 \ge \cdots \ge \lambda_t, \qquad \text{where each } \lambda_j \text{ is prime.}$$

- **c)** In fact, only one such factorization is possible. *Hint:* Show that $\lambda_t$ must be the lexicographically smallest nonempty suffix of $\alpha$.
- **d)** True or false: $\lambda_1$ is the longest prime prefix of $\alpha$.
- **e)** What are the prime factors of $3141592653589793238462643383279502884197$?

<!-- [Vol. 4A | Book Page 318 | PDF Page 335] -->
<a id="page-318"></a>

**102.** *[HM28]* Deduce the number of $m$-ary primes of length $n$ from the unique factorization theorem in the previous exercise.

**103.** *[M20]* Use Eq. (59) to prove Fermat's theorem that $m^p \equiv m \pmod{p}$.

**104.** *[17]* According to formula (60), about $1/n$ of all $n$-letter words are prime. How many of the $5757$ five-letter GraphBase words are prime? Which of them is the smallest nonprime? The largest prime?

**105.** *[M31]* Let $\alpha$ be a preprime string of length $n$ on an infinite alphabet.
- **a)** Show that if the final letter of $\alpha$ is increased, the resulting string is prime.
- **b)** If $\alpha$ has been factored as in exercise 101, show that it is the $n$-extension of $\lambda_1$.
- **c)** Furthermore $\alpha$ cannot be the $n$-extension of two different primes.

▶ **106.** *[M30]* By reverse-engineering Algorithm F, design an algorithm that visits all $m$-ary primes and preprimes in *decreasing* order.

**107.** *[HM30]* Analyze the running time of Algorithm F, for fixed $m$ as $n \to \infty$.

**108.** *[M35]* Let $\lambda_1 < \cdots < \lambda_t$ be the $m$-ary prime strings whose lengths divide $n$, and let $a_1\ldots a_n$ be any $m$-ary string. The object of this exercise is to prove that $a_1\ldots a_n$ appears in $\lambda_1\ldots \lambda_t \lambda_1 \lambda_2$; hence $\lambda_1\ldots \lambda_t$ is a de Bruijn cycle (since it has length $m^n$). For convenience we may assume that $m = 10$ and that strings correspond to decimal numbers; the same arguments will apply for arbitrary $m \ge 2$.
- **a)** Show that if $a_1\ldots a_n = \alpha\beta$ is distinct from all its cyclic shifts, and if $\beta\alpha = \lambda_k$ is prime, then $\alpha\beta$ is a substring of $\lambda_k \lambda_{k+1}$, unless $\alpha = 9^j$ for some $j \ge 1$.
- **b)** Where does $\alpha\beta$ appear in $\lambda_1\ldots \lambda_t$ if $\beta\alpha$ is prime and $\alpha$ consists of all $9$s? *Hint:* Show that if $a_{n+1-l}\ldots a_n = 9^l$ in step F2 for some $l > 0$, and if $j$ is not a divisor of $n$, the previous step F2 had $a_{n-l}\ldots a_n = 9^{l+1}$.
- **c)** Now consider $n$-tuples of the form $(\alpha\beta)^d$, where $d > 1$ is a divisor of $n$ and $\beta\alpha = \lambda_k$ is prime.
- **d)** Where do $899135$, $997879$, $913131$, $090909$, $909090$, and $911911$ occur when $n = 6$?
- **e)** Is $\lambda_1\ldots \lambda_t$ the lexicographically least $m$-ary de Bruijn cycle of length $m^n$?

**109.** *[M22]* An $m$-ary de Bruijn torus of size $m^2 \times m^2$ for $2 \times 2$ windows is a matrix of $m$-ary digits $d_{ij}$ such that each of the $m^4$ submatrices

$$\begin{pmatrix} d_{ij} & d_{i(j+1)} \\ d_{(i+1)j} & d_{(i+1)(j+1)} \end{pmatrix}, \qquad 0 \le i, j < m^2$$

is different, where subscripts wrap around modulo $m^2$. Thus every possible $m$-ary $2 \times 2$ submatrix occurs exactly once; Ian Stewart [*Game, Set, and Math* (Oxford: Blackwell, 1989), Chapter 4] has therefore called it an $m$-ary *ourotorus*. For example,

$$\begin{pmatrix}
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
0 & 1 & 1 & 1 \\
1 & 0 & 1 & 1
\end{pmatrix}$$

is a binary ourotorus; indeed, it is essentially the only such matrix when $m = 2$, except for shifting and/or transposition.

Consider the infinite matrix $D$ whose entry in row $i = (\ldots a_2 a_1 a_0)_2$ and column $j = (\ldots b_2 b_1 b_0)_2$ is $d_{ij} = (\ldots c_2 c_1 c_0)_2$, where

$$\begin{aligned}
c_0 &= (a_0 \oplus b_0)(a_1 \oplus b_1) \oplus b_1; \\
c_k &= (a_{2k} a_0 \oplus b_{2k})b_0 \oplus (a_{2k+1} a_0 \oplus b_{2k+1})(b_0 \oplus 1), \quad \text{for } k > 0.
\end{aligned}$$

Show that the upper left $2^{2n} \times 2^{2n}$ submatrix of $D$ is a $2^n$-ary ourotorus for all $n \ge 0$.

<!-- [Vol. 4A | Book Page 319 | PDF Page 336] -->
<a id="page-319"></a>

**110.** *[M25]* Continuing the previous exercise, construct $m$-ary ourotoruses for all $m$.

**111.** *[20]* We can obtain the number $100$ in twelve ways by inserting $+$ and $-$ signs into the sequence $123456789$; for example, $100 = 1 + 23 - 4 + 5 + 6 + 78 - 9 = 123 - 45 - 67 + 89 = -1 + 2 - 3 + 4 + 5 + 6 + 78 + 9$.
- **a)** What is the smallest positive integer that cannot be represented in such a way?
- **b)** Consider also inserting signs into the 10-digit sequence $9876543210$.

▶ **112.** *[25]* Continuing the previous exercise, how far can we go by inserting signs into $12345678987654321$? For example, $100 = -1234 - 5 - 6 + 7898 - 7 - 6543 - 2 - 1$.
