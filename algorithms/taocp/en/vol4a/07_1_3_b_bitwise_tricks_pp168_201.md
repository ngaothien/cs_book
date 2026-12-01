<!-- [Vol. 4A | Book Page 168 | PDF Page 185] -->
<a id="page-168"></a>

We get different views by focusing on different center points. For example, the second view in Fig. 13 puts $O$ smack in the center. Notice that if a line passes through the very center, it remains straight after being projected; such diameter-spanning chords are the special case of a "circular arc" whose radius is infinite.

Most of Euclid's axioms for plane geometry remain valid in the hyperbolic plane. For example, exactly one line passes through any two distinct points; and if point $A$ lies on line $PP'$ there's exactly one line $QQ'$ such that angle $PAQ$ has any given value $\theta$, for $0 < \theta < 180^\circ$. But Euclid's famous fifth postulate does *not* hold: If point $C$ is *not* on line $QQ'$, there always are *two* lines through $C$ that are parallel to $QQ'$. Furthermore there are many pairs of lines, like $RR'$ and $SQ'$ in Fig. 13, that are totally disjoint or *ultraparallel*, in the sense that their points never become arbitrarily close. [These properties of the hyperbolic plane were discovered by G. Saccheri in the early 1700s, and made rigorous by N. I. Lobachevsky, J. Bolyai, and C. F. Gauss a century later.]

Quantitatively speaking, when points are projected onto the unit disk $|z| < 1$, the arc that meets the circle at $e^{i\theta}$ and $e^{-i\theta}$ has center at $\sec\theta$ and radius $\tan\theta$. The actual distance between two points whose projections are $z$ and $z'$ is $d(z, z') = \ln\bigl(|1 - \bar{z}z'| + |z - z'|\bigr) - \ln\bigl(|1 - \bar{z}z'| - |z - z'|\bigr)$. Thus objects far from the center appear dramatically shrunken when we see them near the circle's rim.

The sum of the angles of a hyperbolic triangle is always *less* than $180^\circ$. For example, the angles at $O$, $A$, and $B$ in Fig. 13 are respectively $90^\circ$, $45^\circ$, and $36^\circ$. Ten such $36^\circ$-$45^\circ$-$90^\circ$ triangles can be placed together to make a regular pentagon with $90^\circ$ angles at each corner. And four such pentagons fit snugly together at their corners, allowing us to tile the entire hyperbolic plane with right regular pentagons (see Fig. 14). The edges of these pentagons form an interesting family of lines, every two of which are either ultraparallel or perpendicular; so we have a grid structure analogous to the unit squares of the ordinary plane. We call it the *pentagrid*, because each cell now has five neighbors instead of four.

There's a nice way to navigate in the pentagrid using Fibonacci numbers, based on ideas of Maurice Margenstern [see F. Herrmann and M. Margenstern, *Theoretical Comp. Sci.* **296** (2003), 345–351]. Instead of the ordinary Fibonacci sequence $\langle F_n \rangle$, however, we shall use the *negaFibonacci* numbers $\langle F_{-n} \rangle$, namely

$$F_{-1} = 1, \ F_{-2} = -1, \ F_{-3} = 2, \ F_{-4} = -3, \ \dots, \ F_{-n} = (-1)^{n-1}F_n. \tag{145}$$

Exercise 1.2.8–34 introduced the Fibonacci number system, in which every nonnegative integer $x$ can be written uniquely in the form

$$x = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad \text{where } k_1 \succ\!\!\succ k_2 \succ\!\!\succ \cdots \succ\!\!\succ k_r \succ\!\!\succ 0; \tag{146}$$

here '$j \succ\!\!\succ k$' means '$j \ge k + 2$'. But there's also a *negaFibonacci number system*, which suits our purposes better: *Every integer $x$, whether positive, negative, or zero, can be written uniquely in the form*

$$x = F_{k_1} + F_{k_2} + \cdots + F_{k_r}, \qquad \text{where } k_1 \prec\!\!\prec k_2 \prec\!\!\prec \cdots \prec\!\!\prec k_r \prec\!\!\prec 1. \tag{147}$$

For example, $4 = 5 - 1 = F_{-5} + F_{-2}$ and $-2 = -3 + 1 = F_{-4} + F_{-1}$. This representation can conveniently be expressed as a binary code $\alpha = \dots a_3 a_2 a_1$,

<!-- [Vol. 4A | Book Page 169 | PDF Page 186] -->
<a id="page-169"></a>

![Fig. 14. The pentagrid, in which identical pentagons tile the hyperbolic plane.](../../assets/vol4a/fig14_pentagrid.png)

> *A circular regular tiling, confined on all sides*
> *by infinitely small shapes, is really wonderful.*
> — M. C. ESCHER, letter to George Escher (9 November 1958)

standing for $N(\alpha) = \sum_k a_k F_{-k}$, with no two 1s in a row. For example, here are the negaFibonacci representation codes of all integers between $-14$ and $+15$:

$$\begin{array}{r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll@{\quad}r@{\;=\;}ll}
-14 & 10010100 & & -8 & 100000 & & -2 & 1001 & & 4 & 10010 & & 10 & 1001000 \\
-13 & 10010101 & & -7 & 100001 & & -1 & 10 & & 5 & 10000 & & 11 & 1001001 \\
-12 & 101010 & & -6 & 100100 & & 0 & 0 & & 6 & 10001 & & 12 & 1000010 \\
-11 & 101000 & & -5 & 100101 & & 1 & 1 & & 7 & 10100 & & 13 & 1000000 \\
-10 & 101001 & & -4 & 1010 & & 2 & 100 & & 8 & 10101 & & 14 & 1000001 \\
-9 & 100010 & & -3 & 1000 & & 3 & 101 & & 9 & 1001010 & & 15 & 1000100
\end{array}$$

As in the negadecimal system (see 4.1–(6) and (7)), we can tell whether $x$ is negative or not by seeing if its representation has an even or odd number of digits.

The predecessor $\alpha-$ and successor $\alpha+$ of any negaFibonacci binary code $\alpha$ can be computed recursively by using the rules

$$\begin{aligned}
(\alpha 01)- &= \alpha 00, & (\alpha 000)- &= \alpha 010, & (\alpha 100)- &= \alpha 001, & (\alpha 10)- &= (\alpha-)01, \\
&& (\alpha 10)+ &= \alpha 00, & (\alpha 00)+ &= \alpha 01, & (\alpha 1)+ &= (\alpha-)0.
\end{aligned} \tag{148}$$

(See exercise 157.) But ten elegant 2-adic steps do the calculation directly:

$$\begin{aligned}
y &\leftarrow x \oplus \bar{\mu}_0, \ \ z \leftarrow y \oplus (y \pm 1), \ \text{where } x = (\alpha)_2; \\
z &\leftarrow z \mid \bigl(x \mathbin{\&} (z \ll 1)\bigr); \\
w &\leftarrow x \oplus z \oplus \bigl((z + 1) \gg 2\bigr); \ \text{then } w = (\alpha\pm)_2.
\end{aligned} \tag{149}$$

We just use $y - 1$ in the top line to get the predecessor, $y + 1$ to get the successor.

<!-- [Vol. 4A | Book Page 170 | PDF Page 187] -->
<a id="page-170"></a>

And now here's the point: A negaFibonacci code can be assigned to each cell of the pentagrid in such a way that the codes of its five neighbors are easy to compute. Let's call the neighbors $n, s, e, w,$ and $o$, for "north," "south," "east," "west," and "other." If $\alpha$ is the code assigned to a given cell, we define

$$\alpha_n = \alpha \gg 2, \qquad \alpha_s = \alpha \ll 2, \qquad \alpha_e = \alpha_s+, \qquad \alpha_w = \alpha_s-; \tag{150}$$

thus $\alpha_{sn} = \alpha$, and also $\alpha_{en} = (\alpha 01)_n = \alpha$. The "other" direction is trickier:

$$\alpha_o = \begin{cases} \alpha_n+, & \text{if } \alpha \mathbin{\&} 1 = 1; \\ \alpha_w-, & \text{if } \alpha \mathbin{\&} 1 = 0. \end{cases} \tag{151}$$

For example, $1000_o = 101001$ and $101001_o = 1000$. This mysterious interloper lies between north and east when $\alpha$ ends with $1$, but between north and west when $\alpha$ ends with $0$.

If we choose any cell and label it with code $0$, and if we also choose an orientation so that its neighbors are $n, e, s, w,$ and $o$ in clockwise order, rules (150) and (151) will assign consistent labels to every cell of the pentagrid. (See exercise 160.) For example, the vicinity of a cell labeled $1000$ will look like this:

![Pentagrid vicinity of cell 1000 (152)](../../assets/vol4a/fig_p170_eq152.png)

$$\tag{152}$$

The code labels do not, however, identify cells uniquely, because infinitely many cells receive the same label. (Indeed, we clearly have $0_n = 0_s = 0$ and $1_w = 1_o = 1$.) To get a unique identifier, we attach a second coordinate so that each cell's full name has the form $(\alpha, y)$, where $y$ is an integer. When $y$ is constant and $\alpha$ ranges over all negaFibonacci codes, the cells $(\alpha, y)$ form a more-or-less hook-shaped strip whose edges take a $90^\circ$ turn next to cell $(0, y)$. In general, the five neighbors of $(\alpha, y)$ are $(\alpha, y)_n = (\alpha_n, y + \delta_n(\alpha))$, $(\alpha, y)_s = (\alpha_s, y + \delta_s(\alpha))$,

<!-- [Vol. 4A | Book Page 171 | PDF Page 188] -->
<a id="page-171"></a>

$(\alpha, y)_e = (\alpha_e, y + \delta_e(\alpha))$, $(\alpha, y)_w = (\alpha_w, y + \delta_w(\alpha))$, and $(\alpha, y)_o = (\alpha_o, y + \delta_o(\alpha))$, where

$$\begin{gathered}
\delta_n(\alpha) = [\alpha = 0], \quad \delta_s(\alpha) = -[\alpha = 0], \quad \delta_e(\alpha) = 0, \quad \delta_w(\alpha) = -[\alpha = 1]; \\[4pt]
\delta_o(\alpha) = \begin{cases} \operatorname{sign}(\alpha_o - \alpha_n)[\alpha_o \mathbin{\&} \alpha_n = 0], & \text{if } \alpha \mathbin{\&} 1 = 1; \\ \operatorname{sign}(\alpha_o - \alpha_w)[\alpha_o \mathbin{\&} \alpha_w = 0], & \text{if } \alpha \mathbin{\&} 1 = 0. \end{cases}
\end{gathered} \tag{153}$$

(See the illustration below.) Bitwise operations now allow us to surf the entire hyperbolic plane with ease. On the other hand, we could also ignore the $y$ coordinates as we move, thereby wrapping around a "hyperbolic cylinder" of pentagons; the $\alpha$ coordinates define an interesting multigraph on the set of all negaFibonacci codes, in which every vertex has degree $5$.

![Hyperbolic plane with (alpha, y) coordinates (154)](../../assets/vol4a/fig_p171_eq154.png)

$$\tag{154}$$

### Bitmap graphics.

It's fun to write programs that deal with pictures and shapes, because they involve our left and right brains simultaneously. When image data is involved, the results can be engrossing even if there are bugs in our code.

The book you are now reading was typeset by software that treated each page as a gigantic matrix of 0s and 1s, called a "raster" or "bitmap," containing millions of square picture elements called "pixels." The rasters were transmitted to printing machines, causing tiny dots of ink to be placed wherever a 1 appeared in the matrix. Physical properties of ink and paper caused those small clusters of dots to look like smooth curves; but each pixel's basic squareness becomes evident if we enlarge the images tenfold, as in the letter 'A' shown in Fig. 15(a).

With bitwise operations we can achieve special effects like "custering," in which the black pixels disappear when they are surrounded on all sides:

![Fig. 15. The letter A, before and after custering.](../../assets/vol4a/fig15_custering_a.png)

<!-- [Vol. 4A | Book Page 172 | PDF Page 189] -->
<a id="page-172"></a>

This operation, introduced by R. A. Kirsch, L. Cahn, C. Ray, and G. H. Urban [*Proc. Eastern Joint Computer Conf.* **12** (1957), 221–229], can be expressed as

$$\operatorname{custer}(X) \;=\; X \mathbin{\&} {\sim}\bigl((X \mathbin{\lor\!\!\!\lor} 1) \mathbin{\&} (X \gg 1) \mathbin{\&} (X \ll 1) \mathbin{\&} (X \mathbin{\land\!\!\!\land} 1)\bigr), \tag{155}$$

where '$X \mathbin{\lor\!\!\!\lor} 1$' and '$X \mathbin{\land\!\!\!\land} 1$' stand respectively for the result of shifting the bitmap $X$ down or up by one row. Let us write

$$X_{\text{N}} = X \mathbin{\lor\!\!\!\lor} 1, \quad X_{\text{W}} = X \gg 1, \quad X_{\text{E}} = X \ll 1, \quad X_{\text{S}} = X \mathbin{\land\!\!\!\land} 1 \tag{156}$$

for the 1-pixel shifts of a bitmap $X$. Then, for example, the symbolic expression '$X_{\text{N}} \mathbin{\&} (X_{\text{S}} \mid \overline{X_{\text{E}}})$' evaluates to 1 in those pixel positions whose northern neighbor is black, and which also have either a black neighbor on the south side or a white neighbor to the east. With these abbreviations, (155) takes the form

$$\operatorname{custer}(X) \;=\; X \mathbin{\&} {\sim}(X_{\text{N}} \mathbin{\&} X_{\text{W}} \mathbin{\&} X_{\text{E}} \mathbin{\&} X_{\text{S}}), \tag{157}$$

which can also be expressed as $X \mathbin{\&} (\overline{X_{\text{N}}} \mid \overline{X_{\text{W}}} \mid \overline{X_{\text{E}}} \mid \overline{X_{\text{S}}})$.

Every pixel has four "rook-neighbors," with which it shares an edge at the top, left, right, or bottom. It also has eight "king-neighbors," with which it shares at least one corner point. For example, the king-neighbors that lie to the northeast of all pixels in a bitmap $X$ can be denoted by $X_{\text{NE}}$, which is equivalent to $(X_{\text{N}})_{\text{E}}$ in pixel algebra. Notice that we also have $X_{\text{NE}} = (X_{\text{E}})_{\text{N}}$.

A $3 \times 3$ *cellular automaton* is an array of pixels that changes dynamically via a sequence of local transformations, all performed simultaneously: The state of each pixel at time $t + 1$ depends entirely on its state at time $t$ and the states of its king-neighbors at that time. Thus the automaton defines a sequence of bitmaps $X^{(0)}, X^{(1)}, X^{(2)}, \dots$ that lead from any given initial state $X^{(0)}$, where

$$X^{(t+1)} \;=\; f\bigl(X_{\text{NW}}^{(t)}, X_{\text{N}}^{(t)}, X_{\text{NE}}^{(t)}, X_{\text{W}}^{(t)}, X^{(t)}, X_{\text{E}}^{(t)}, X_{\text{SW}}^{(t)}, X_{\text{S}}^{(t)}, X_{\text{SE}}^{(t)}\bigr) \tag{158}$$

and $f$ is any bitwise Boolean function of nine variables. Fascinating patterns often emerge in this way. For example, after Martin Gardner introduced John Conway's game of Life to the world in 1970, more computer time was probably devoted to studying its implications than to any other computational task during the next several years — although the people paying the computer bills were rarely told! (See exercise 167.)

There are $2^{512}$ Boolean functions of nine variables, so there are $2^{512}$ different $3 \times 3$ cellular automata. Many of them are trivial, but most of them probably have such complicated behavior that they are humanly impossible to understand. Fortunately there also are many cases that do turn out to be useful in practice — and much easier to justify on economic grounds than the simulation of a game.

For example, algorithms for recognizing alphabetic characters, fingerprints, or similar patterns often make use of a "thinning" process, which removes excess black pixels and reduces each component of the image to an underlying skeleton that is comparatively simple to analyze. Several authors have proposed cellular automata for this problem, beginning with D. Rutovitz [*J. Royal Stat. Society* **A129** (1966), 512–513] who suggested a $4 \times 4$ scheme. But parallel algorithms are notoriously subtle, and flaws tended to turn up after various methods had

<!-- [Vol. 4A | Book Page 173 | PDF Page 190] -->
<a id="page-173"></a>

![Fig. 16. Example results of Guo and Hall's 3x3 automaton for thinning the components of a bitmap. ("Hollow" pixels were originally black.)](../../assets/vol4a/fig16_guo_hall_thinning.png)

been published. For example, at least two of the black pixels in a component like $\boxdot$ should be removed, yet a symmetrical scheme will erroneously erase all four.

A satisfactory solution to the thinning problem was finally found by Z. Guo and R. W. Hall [*CACM* **32** (1989), 359–373, 759], using a $3 \times 3$ automaton that invokes alternate rules on odd and even steps. Consider the function

$$f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}) = x \land \lnot g(x_{\text{NW}}, \dots, x_{\text{W}}, x_{\text{E}}, \dots, x_{\text{SE}}), \tag{159}$$

where $g = 1$ only in the following 37 configurations surrounding a black pixel:

![37 configurations surrounding a black pixel](../../assets/vol4a/fig_p173_37_configs.png)

Then we use (158), but with $f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$ replaced by its $180^\circ$ rotation $f(x_{\text{SE}}, x_{\text{S}}, x_{\text{SW}}, x_{\text{E}}, x, x_{\text{W}}, x_{\text{NE}}, x_{\text{N}}, x_{\text{NW}})$ on even-numbered steps. The process stops when two consecutive cycles make no change.

With this rule Guo and Hall proved that the $3 \times 3$ automaton will preserve the connectivity structure of the image, in a strong sense that we will discuss below. Furthermore their algorithm obviously leaves an image intact if it is already so thin that it contains no three pixels that are king-neighbors of each other. On the other hand it usually succeeds in "removing the meat off the bones" of each black component, as shown in Fig. 16. Slightly thinner thinning is obtained in certain cases if we add four additional configurations

![Four additional configurations (160)](../../assets/vol4a/fig_p173_eq160.png)

$$\tag{160}$$

to the 37 listed above. In either case the function $g$ can be evaluated with a Boolean chain of length 25. (See exercises 170–172.)

In general, the black pixels of an image can be grouped into segments or components that are *kingwise connected*, in the sense that any black pixel can be reached from any other pixel of its component by a sequence of king moves through black pixels. The white pixels also form components, which are *rookwise connected*: Any two white cells of a component are mutually reachable via rook moves that touch nothing black. It's best to use different kinds of connectedness for white and black, in order to preserve the topological concepts of "inside" and "outside" that are familiar from continuous geometry [see A. Rosenfeld, *JACM* **17** (1970), 146–160]. If we imagine that the corner points of a raster are black, an infinitely thin black curve can cross between pixels at a corner, but a white curve cannot. (We could also imagine white corner points, which would lead to rookwise connectivity for black and kingwise connectivity for white.)

<!-- [Vol. 4A | Book Page 174 | PDF Page 191] -->
<a id="page-174"></a>

![Fig. 17. The shrinking of a Cheshire cat (a)-(c)](../../assets/vol4a/fig17_abc_cheshire_cat.png)

An amusing algorithm for shrinking a picture while preserving its connectivity, except that isolated black or white pixels disappear, was presented by S. Levialdi in *CACM* **15** (1972), 7–10; an equivalent algorithm, but with black and white reversed, had also appeared in T. Beyer's Ph.D. thesis (M.I.T., 1969). The idea is to use a cellular automaton with the simple transition function

$$f(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}}) = \bigl(x \land (x_{\text{W}} \lor x_{\text{SW}} \lor x_{\text{S}})\bigr) \lor (x_{\text{W}} \land x_{\text{S}}) \tag{161}$$

at each step. This formula is actually a $2 \times 2$ rule, but we still need a $3 \times 3$ window if we want to keep track of the cases when a one-pixel component goes away.

For example, the $25 \times 30$ picture of a Cheshire cat in Fig. 17(a) has seven kingwise black components: the outline of its head, the two earholes, the two eyes, the nose, and the smile. The result after one application of (161) is shown in Fig. 17(b): Seven components remain, but there's an isolated point in one ear, and the other earhole will become isolated after the next step. Hence Fig. 17(c) has only five components. After six steps the cat loses its nose, and even the smile will be gone at time 14. Sadly, the last bit of cat will vanish during step 46.

At most $M + N - 1$ transitions will wipe out any $M \times N$ picture, because the lowest visible northwest-to-southeast diagonal line moves relentlessly upward each time. Exercises 176 and 177 prove that different components will never merge together and interfere with each other.

Of course this cubic-time cellular method isn't the fastest way to count or identify the components of a picture. We can actually do that job "online," while looking at a large image one row at a time, not bothering to keep all of the previously seen rows in memory if we don't wish to look at them again.

While we're analyzing the components we might as well also record the relationships between them. Let's assume that only finitely many black pixels are present. Then there's an infinite component of white pixels called the *background*. Black components adjacent to the background constitute the main *objects* of the image. And these objects may in turn have *holes*, which may serve as a background for another level of objects, and so on. Thus the connected components of any finite picture form a hierarchy — an oriented tree, rooted at the background. Black components appear at the odd-numbered levels of this tree, and white components at the even-numbered levels, alternating between

<!-- [Vol. 4A | Book Page 175 | PDF Page 192] -->
<a id="page-175"></a>

![Fig. 17. The shrinking of a Cheshire cat (d)-(f) by repeated application of Levialdi's transformation.](../../assets/vol4a/fig17_def_cheshire_cat.png)

kingwise and rookwise connectedness. Each component except the background is *surrounded* by its parent. Childless components are said to be *simply connected*.

For example, here are the Cheshire cat's components, labeled with digits for white pixels and letters for the black ones, and the corresponding oriented tree:

![Cheshire cat components and oriented tree (162)](../../assets/vol4a/fig_p175_eq162.png)

$$\tag{162}$$

During the shrinking process of Fig. 17, components disappear in the order $\mathbf{C}, \{\mathbf{B}, \text{2}, \text{3}\}$ (all at time 3), $\mathbf{F}, \mathbf{E}, \mathbf{D}, \mathbf{G}, \text{1}, \mathbf{A}$.

Suppose we want to analyze the components of such a picture by reading one row at a time. After we've seen four rows the result-so-far will be

![First four rows of Cheshire cat components and tree (163)](../../assets/vol4a/fig_p175_eq163.png)

$$\tag{163}$$

and we'll be ready to scan row five. A comparison of rows four and five will then show that $\mathbf{B}$ and $\mathbf{C}$ should merge into $\mathbf{A}$, but that new components $\mathbf{B}$ and $\text{3}$ should also be launched. Exercise 179 contains full details about an instructive algorithm that properly updates the current tree as new rows are input. Additional information can also be computed on the fly: For example, we could determine the area of each component, the locations of its first and last pixels, the smallest enclosing rectangle, and/or its center of gravity.

<!-- [Vol. 4A | Book Page 176 | PDF Page 193] -->
<a id="page-176"></a>

### \*Filling.

Let's complete our quick tour of raster graphics by considering how to fill regions that are bounded by straight lines and/or simple curves. Particularly efficient algorithms are available when the curves are built up from "conic sections" — circles, ellipses, parabolas, or hyperbolas, as in classical geometry.

In keeping with geometric tradition, we shall adopt Cartesian coordinates $(x, y)$ in the following discussion, instead of speaking about rows or columns of pixels: An increase of $x$ will signify a move to the right, while an increase of $y$ will move upward. More significantly, we will focus on the *edges* between square pixels, instead of on the pixels themselves. Edges run between integer points $(x, y)$ and $(x', y')$ of the plane when $|x - x'| + |y - y'| = 1$. Each pixel is bounded by the four edges $(x, y) \text{ --- } (x - 1, y) \text{ --- } (x - 1, y - 1) \text{ --- } (x, y - 1) \text{ --- } (x, y)$. Experience has shown that algorithms for filling contours become simpler and faster when we concentrate on the edge transitions between white and black, instead of on the black pixels of a custerized boundary. (See, for example, the discussion by B. D. Ackland and N. Weste in *IEEE Trans.* **C-30** (1981), 41–48.)

Consider a continuous curve $z(t) = \bigl(x(t), y(t)\bigr)$ that is traced out as $t$ varies from $0$ to $1$. We assume that the curve doesn't intersect itself for $0 \le t < 1$, and that $z(0) = z(1)$. The famous Jordan curve theorem [C. Jordan, *Cours d'analyse* **3** (1887), 587–594; O. Veblen, *Trans. Amer. Math. Soc.* **6** (1905), 83–98] states that every such curve divides the plane into two regions, called the inside and the outside. We can "digitize" $z(t)$ by forcing it to travel along edges between pixels; then we obtain an approximation in which the inside pixels are black and the outside pixels are white. This digitization process essentially replaces the original curve by the sequence of integer points

$$\operatorname{round}\bigl(z(t)\bigr) \;=\; \bigl(\lfloor x(t) + \tfrac{1}{2} \rfloor, \lfloor y(t) + \tfrac{1}{2} \rfloor\bigr), \qquad \text{for } 0 \le t \le 1. \tag{164}$$

The curve can be perturbed slightly, if necessary, so that $z(t)$ never passes *exactly* through the center of a pixel. Then the digitized curve takes discrete steps along pixel edges as $t$ grows; and a pixel lies inside the digitization if and only if its center lies inside the original continuous curve $\{z(t) \mid 0 \le t \le 1\}$.

For example, the equations $x(t) = 20 \cos 2\pi t$ and $y(t) = 10 \sin 2\pi t$ define an ellipse. Its digitization, $\operatorname{round}\bigl(z(t)\bigr)$, starts at $(20, 0)$ when $t = 0$, then jumps to $(20, 1)$ when $t \approx .008$ and $10 \sin 2\pi t = 0.5$. Then it proceeds to the points $(20, 2)$, $(19, 2)$, $(19, 3)$, $(19, 4)$, $(18, 4)$, $\dots$, $(20, -1)$, $(20, 0)$, as $t$ increases through the values $.024, .036, .040, .057, .062, \dots, .976, .992$:

![Digitized ellipse (165)](../../assets/vol4a/fig_p176_eq165.png)

$$\tag{165}$$

The horizontal edges of such a boundary are conveniently represented by bit vectors $H(y)$ for each $y$; for example, $H(10) = \dots 000000111111111111000000 \dots$ and $H(9) = \dots 011111000000000000111110 \dots$ in (165). If the ellipse is filled

<!-- [Vol. 4A | Book Page 177 | PDF Page 194] -->
<a id="page-177"></a>

with black to obtain a bitmap $B$, the $H$ vectors mark transitions between black and white, so we have the symbolic relation

$$H \;=\; B \oplus (B \mathbin{\land\!\!\!\land} 1). \tag{166}$$

Conversely, it's easy to obtain $B$ when the $H$ vectors are given:

$$\begin{aligned}
B(y) &= H(y_{\max}) \oplus H(y_{\max - 1}) \oplus \cdots \oplus H(y + 1) \\
&= H(y_{\min}) \oplus H(y_{\min + 1}) \oplus \cdots \oplus H(y).
\end{aligned} \tag{167}$$

Notice that $H(y_{\min}) \oplus H(y_{\min + 1}) \oplus \cdots \oplus H(y_{\max})$ is the zero vector, because each bitmap is white at both top and bottom. Notice further that the analogous *vertical* edge vectors $V(x)$ are redundant: They satisfy the formulas $V = B \oplus (B \ll 1)$ and $B = V^\oplus$ (see exercise 36), but we need not bother to keep track of them.

Conic sections are easier to deal with than most other curves, because we can readily eliminate the parameter $t$. For example, the ellipse that led to (165) can be defined by the equation $(x/20)^2 + (y/10)^2 = 1$, instead of using sines and cosines. Therefore pixel $(x, y)$ should be black if and only if its center point $(x - \frac{1}{2}, y - \frac{1}{2})$ lies inside the ellipse, if and only if $(x - \frac{1}{2})^2 / 400 + (y - \frac{1}{2})^2 / 100 - 1 < 0$.

In general, every conic section is the set of points for which $F(x, y) = 0$, when $F$ is an appropriate quadratic form. Therefore there's a quadratic form

$$Q(x, y) \;=\; F(x - \tfrac{1}{2}, y - \tfrac{1}{2}) \;=\; ax^2 + bxy + cy^2 + dx + ey + f \tag{168}$$

that is negative at the integer point $(x, y)$ if and only if pixel $(x, y)$ lies on a given side of the digitized curve.

For practical purposes we may assume that the coefficients $(a, b, \dots, f)$ of $Q$ are not-too-large integers. Then we're in luck, because the exact value of $Q(x, y)$ is easy to compute. In fact, as pointed out by M. L. V. Pitteway [*Comp. J.* **10** (1967), 282–289], there's a nice "three-register algorithm" by which we can quickly track the boundary points: Let $x$ and $y$ be integers, and suppose we've got the values of $Q(x, y)$, $Q_x(x, y)$, and $Q_y(x, y)$ in three registers $(Q, Q_x, Q_y)$, where

$$Q_x(x, y) = 2ax + by + d \qquad \text{and} \qquad Q_y(x, y) = bx + 2cy + e \tag{169}$$

are $\frac{\partial}{\partial x}Q$ and $\frac{\partial}{\partial y}Q$. We can then move to any adjacent integer point, because

$$\begin{aligned}
Q(x \pm 1, y) &= Q(x, y) \pm Q_x(x, y) + a, & Q(x, y \pm 1) &= Q(x, y) \pm Q_y(x, y) + c, \\
Q_x(x \pm 1, y) &= Q_x(x, y) \pm 2a, & Q_x(x, y \pm 1) &= Q_x(x, y) \pm b, \\
Q_y(x \pm 1, y) &= Q_y(x, y) \pm b; & Q_y(x, y \pm 1) &= Q_y(x, y) \pm 2c.
\end{aligned} \tag{170}$$

Furthermore we can divide the contour into separate pieces, in each of which $x(t)$ and $y(t)$ are both monotonic. For example, when the ellipse (165) travels from $(20, 0)$ to $(0, 10)$, the value of $x$ decreases while $y$ increases; thus we need only move from $(x, y)$ to $(x - 1, y)$ or to $(x, y + 1)$. If registers $(Q, R, S)$ respectively hold $(Q, Q_x - a, Q_y + c)$, a move to $(x - 1, y)$ simply sets $Q \leftarrow Q - R$, $R \leftarrow R - 2a$, and $S \leftarrow S - b$; a move to $(x, y + 1)$ is just as quick. With care, this idea leads to a blindingly fast way to discover the correctly digitized edges of almost any conic curve.


<!-- [Vol. 4A | Book Page 178 | PDF Page 195] -->
<a id="page-178"></a>

For example, the quadratic form $Q(x, y)$ for ellipse (165) is $4x^2 + 16y^2 - (4x + 16y + 1595)$, when we integerize its coefficients. We have $Q(20, 0) = F(19.5, -0.5) = -75$ and $Q(21, 0) = +85$; therefore pixel $(20, 0)$, whose center is $(19.5, -0.5)$, is inside the ellipse, but pixel $(21, 0)$ isn't. Let's zoom in closer:

![Zoomed-in grid with Q values for ellipse (171)](../../assets/vol4a/fig_p178_eq171.png)

$$\tag{171}$$

The boundary can be deduced without examining $Q$ at very many points. In fact, we don't need to look at $Q(21, 0)$, because we know that all edges between $(20, 0)$ and $(0, 10)$ must go either upwards or to the left. First we test $Q(20, 1)$ and find it negative ($-75$); so we move up. Also $Q(20, 2)$ is negative ($-43$), so we go up again. Then we test $Q(20, 3)$, and find it positive ($21$); so we move left. And so on. Only the $Q$ values $-75, -43, 21, -131, -35, 93, -51, \dots$ actually need to be examined, if we've set the three-register method up properly.

**Algorithm T** (*Three-register algorithm for conics*). Given two integer points $(x, y)$ and $(x', y')$, and an integer quadratic form $Q$ as in (168), this algorithm decides how to digitize a portion of the conic section defined by $F(x, y) = 0$, where $F(x, y) = Q(x + \frac{1}{2}, y + \frac{1}{2})$. It creates $|x' - x|$ horizontal edges and $|y' - y|$ vertical edges, which form a path from $(x, y)$ to $(x', y')$. We assume that
- i) Real-valued points $(\xi, \eta)$ and $(\xi', \eta')$ exist such that $F(\xi, \eta) = F(\xi', \eta') = 0$.
- ii) The curve travels from $(\xi, \eta)$ to $(\xi', \eta')$ monotonically in both coordinates.
- iii) $x = \lfloor \xi + \frac{1}{2} \rfloor$, $y = \lfloor \eta + \frac{1}{2} \rfloor$, $x' = \lfloor \xi' + \frac{1}{2} \rfloor$, and $y' = \lfloor \eta' + \frac{1}{2} \rfloor$.
- iv) If we traverse the curve from $(\xi, \eta)$ to $(\xi', \eta')$, we see $F < 0$ on our left.
- v) No edge of the integer grid contains two roots of $Q$ (see exercise 183).

- **T1.** [Initialize.] If $x = x'$, go to T11; if $y = y'$, go to T10. If $x < x'$ and $y < y'$, set $Q \leftarrow Q(x + 1, y + 1)$, $R \leftarrow Q_x(x + 1, y + 1) + a$, $S \leftarrow Q_y(x + 1, y + 1) + c$, and go to T2. If $x < x'$ and $y > y'$, set $Q \leftarrow Q(x + 1, y)$, $R \leftarrow Q_x(x + 1, y) + a$, $S \leftarrow Q_y(x + 1, y) - c$, and go to T3. If $x > x'$ and $y < y'$, set $Q \leftarrow Q(x, y + 1)$, $R \leftarrow Q_x(x, y + 1) - a$, $S \leftarrow Q_y(x, y + 1) + c$, and go to T4. If $x > x'$ and $y > y'$, set $Q \leftarrow Q(x, y)$, $R \leftarrow Q_x(x, y) - a$, $S \leftarrow Q_y(x, y) - c$, and go to T5.
- **T2.** [Right or up.] If $Q < 0$, do T9; otherwise do T6. Repeat until interrupted.
- **T3.** [Down or right.] If $Q < 0$, do T7; otherwise do T9. Repeat until interrupted.

<!-- [Vol. 4A | Book Page 179 | PDF Page 196] -->
<a id="page-179"></a>

- **T4.** [Up or left.] If $Q < 0$, do T6; otherwise do T8. Repeat until interrupted.
- **T5.** [Left or down.] If $Q < 0$, do T8; otherwise do T7. Repeat until interrupted.
- **T6.** [Move up.] Create the edge $(x, y) \text{ --- } (x, y + 1)$, then set $y \leftarrow y + 1$. Interrupt to T10 if $y = y'$; otherwise set $Q \leftarrow Q + S$, $R \leftarrow R + b$, $S \leftarrow S + 2c$.
- **T7.** [Move down.] Create the edge $(x, y) \text{ --- } (x, y - 1)$, then set $y \leftarrow y - 1$. Interrupt to T10 if $y = y'$; otherwise set $Q \leftarrow Q - S$, $R \leftarrow R - b$, $S \leftarrow S - 2c$.
- **T8.** [Move left.] Create the edge $(x, y) \text{ --- } (x - 1, y)$, then set $x \leftarrow x - 1$. Interrupt to T11 if $x = x'$; otherwise set $Q \leftarrow Q - R$, $R \leftarrow R - 2a$, $S \leftarrow S - b$.
- **T9.** [Move right.] Create the edge $(x, y) \text{ --- } (x + 1, y)$, then set $x \leftarrow x + 1$. Interrupt to T11 if $x = x'$; otherwise set $Q \leftarrow Q + R$, $R \leftarrow R + 2a$, $S \leftarrow S + b$.
- **T10.** [Finish horizontally.] While $x < x'$, create the edge $(x, y) \text{ --- } (x + 1, y)$ and set $x \leftarrow x + 1$. While $x > x'$, create the edge $(x, y) \text{ --- } (x - 1, y)$ and set $x \leftarrow x - 1$. Terminate the algorithm.
- **T11.** [Finish vertically.] While $y < y'$, create the edge $(x, y) \text{ --- } (x, y + 1)$ and set $y \leftarrow y + 1$. While $y > y'$, create the edge $(x, y) \text{ --- } (x, y - 1)$ and set $y \leftarrow y - 1$. Terminate the algorithm. $\blacksquare$

For example, when this algorithm is invoked with $(x, y) = (20, 0)$, $(x', y') = (0, 10)$, and $Q(x, y) = 4x^2 + 16y^2 - 4x - 16y - 1595$, it will create the edges $(20, 0) \text{ --- } (20, 1) \text{ --- } (20, 2) \text{ --- } (19, 2) \text{ --- } (19, 3) \text{ --- } (19, 4) \text{ --- } (18, 4) \text{ --- } (18, 5) \text{ --- } (17, 5) \text{ --- } (17, 6) \text{ --- } \cdots \text{ --- } (6, 9) \text{ --- } (6, 10)$, then make a beeline for $(0, 10)$. (See (165) and (171).) Exercise 182 explains why it works.

Movement to the left in step T8 is conveniently implemented by setting $H(y) \leftarrow H(y) \oplus (1 \ll (x_{\max} - x))$, using the $H$ vectors of (166) and (167). Movement to the right is similar, but we set $x \leftarrow x + 1$ first. Step T10 could set

$$H(y) \leftarrow H(y) \oplus \Bigl(\bigl(1 \ll (x_{\max} - \min(x, x'))\bigr) - \bigl(1 \ll (x_{\max} - \max(x, x'))\bigr)\Bigr); \tag{172}$$

but one move at a time might be just as good, because $|x' - x|$ is often small. Movement up or down needs no action, because vertical edges are redundant.

Notice that the algorithm runs somewhat faster in the special case when $b = 0$; circles always belong to this case. The even more special case of straight lines, when $a = b = c = 0$, is of course faster yet; then we have a simple *one-register* algorithm (see exercise 185).

![Fig. 18. Pixels change from white to black and back again, at the edges of digitized circles.](../../assets/vol4a/fig18_digitized_circles.png)

When many contours are filled in the same image, using $H$ vectors, the pixel values change between black and white whenever we cross an odd number of edges. Figure 18 illustrates a tiling of the hyperbolic plane by equilateral $45^\circ$-$45^\circ$-$45^\circ$ triangles, obtained by superimposing the results of several hundred applications of Algorithm T.

<!-- [Vol. 4A | Book Page 180 | PDF Page 197] -->
<a id="page-180"></a>

![Fig. 19. Squines that define the outline contour of an 'S'.](../../assets/vol4a/fig19_squines_s.png)

Algorithm T applies only to conic curves. But that's not really a limitation in practice, because just about every shape we ever need to draw can be well approximated by "piecewise conics" called quadratic Bézier splines or *squines*. For example, Fig. 19 shows a typical squine curve with 40 points $(z_0, z_1, \dots, z_{39}, z_{40})$, where $z_{40} = z_0$. The even-numbered points $(z_0, z_2, \dots, z_{40})$ lie on the curve; the others, $(z_1, z_3, \dots, z_{39})$, are called "control points," because they regulate local bending and flexing. Each section $S(z_{2j}, z_{2j+1}, z_{2j+2})$ begins at point $z_{2j}$, traveling in direction $z_{2j+1} - z_{2j}$. It ends at point $z_{2j+2}$, traveling in direction $z_{2j+2} - z_{2j+1}$. Thus if $z_{2j}$ lies on the straight line from $z_{2j-1}$ to $z_{2j+1}$, the squine passes smoothly through point $z_{2j}$ without changing direction.

Exercise 186 defines $S(z_{2j}, z_{2j+1}, z_{2j+2})$ precisely, and exercise 187 explains how to digitize any squine curve using Algorithm T. The region inside the digitized edges can then be filled with black pixels.

Incidentally, the task of *drawing* lines and curves on a bitmap turns out to be much more difficult than the task of *filling* a digitized contour, because we want diagonal strokes to have the same apparent thickness as vertical and horizontal strokes do. An excellent solution to the line-drawing problem was found by John D. Hobby, *JACM* **36** (1989), 209–229.

### \*Branchless computation.

Modern computers tend to slow down when a program contains conditional branch instructions, because an uncertain flow of control can interfere with predictive lookahead circuitry. Therefore we've used `MMIX`'s conditional-set instructions like `CSNZ` in programs like (56). Indeed, four instructions such as '`ADD z,y,1; SR t,u,2; CSNZ x,q,z; CSNZ v,q,t`' are probably faster than their three-instruction counterpart

$$\texttt{BZ q,@+12; \ ADD x,y,1; \ SR v,u,2} \tag{173}$$

when the actual running time is measured on a highly pipelined machine, even though the rule-of-thumb cost of (173) is only $3\upsilon$ according to Table 1.3.1$'$-1.

<!-- [Vol. 4A | Book Page 181 | PDF Page 198] -->
<a id="page-181"></a>

Bitwise operations can help diminish the need for costly branching. For example, if `MMIX` didn't have a `CSNZ` instruction we could write

$$\begin{array}{l}
\texttt{NEGU m,q; \ OR m,m,q; \ SR m,m,63;} \\
\texttt{ADD t,y,1; \ XOR t,t,x; \ AND t,t,m; \ XOR x,x,t;} \\
\texttt{SR t,u,2; \ XOR t,t,v; \ AND t,t,m; \ XOR v,v,t;}
\end{array} \tag{174}$$

here the first line creates the mask $\texttt{m} = -[\texttt{q} \ne 0]$. On some computers these eleven branchless instructions would still run faster than the three instructions in (173).

The inner loop of a merge sort algorithm provides an instructive example. Suppose we want to do the following operations repeatedly:

$$\begin{array}{l}
\text{If } x_i < y_j\text{, set } z_k \leftarrow x_i,\ i \leftarrow i + 1\text{, and go to \textit{x\_done} if } i = i_{\max}. \\
\text{Otherwise set } z_k \leftarrow y_j,\ j \leftarrow j + 1\text{, and go to \textit{y\_done} if } j = j_{\max}. \\
\text{Then set } k \leftarrow k + 1\text{ and go to \textit{z\_done} if } k = k_{\max}.
\end{array}$$

If we implement them in the "obvious" way, four conditional branches are involved, three of which are active on each path through the loop:

$$\begin{array}{lll}
\texttt{1H} & \texttt{CMP \ t,xi,yj; BNN t,2F} & \text{Branch if } x_i \ge y_j. \\
& \texttt{STO \ xi,zbase,kk} & z_k \leftarrow x_i. \\
& \texttt{ADD \ ii,ii,8} & i \leftarrow i + 1. \\
& \texttt{BZ \ \ ii,X\_Done} & \text{To \textit{x\_done} if } i = i_{\max}. \\
& \texttt{LDO \ xi,xbase,ii} & \text{Load } x_i \text{ into register }\texttt{xi}. \\
& \texttt{JMP \ 3F} & \text{Join the other branch.} \\
\texttt{2H} & \texttt{STO \ yj,zbase,kk} & z_k \leftarrow y_j. \\
& \texttt{ADD \ jj,jj,8} & j \leftarrow j + 1. \\
& \texttt{BZ \ \ jj,Y\_Done} & \text{To \textit{y\_done} if } j = j_{\max}. \\
& \texttt{LDO \ yj,ybase,jj} & \text{Load } y_j \text{ into register }\texttt{yj}. \\
\texttt{3H} & \texttt{ADD \ kk,kk,8} & k \leftarrow k + 1. \\
& \texttt{PBNZ kk,1B} & \text{Repeat if } k \ne k_{\max}. \\
& \texttt{JMP \ Z\_Done} & \text{To \textit{z\_done}.} \quad \blacksquare
\end{array}$$

(Here $\texttt{ii} = 8(i - i_{\max})$, $\texttt{jj} = 8(j - j_{\max})$, and $\texttt{kk} = 8(k - k_{\max})$; the factor of $8$ is needed because $x_i$, $y_j$, and $z_k$ are octabytes.) Those four branches can be reduced to just one:

$$\begin{array}{lll}
\texttt{1H} & \texttt{CMP \ t,xi,yj} & t \leftarrow \operatorname{sign}(x_i - y_j). \\
& \texttt{CSN \ yj,t,xi} & \texttt{yj} \leftarrow \min(x_i, y_j). \\
& \texttt{STO \ yj,zbase,kk} & z_k \leftarrow \texttt{yj}. \\
& \texttt{AND \ t,t,8} & t \leftarrow 8[x_i < y_j]. \\
& \texttt{ADD \ ii,ii,t} & i \leftarrow i + [x_i < y_j]. \\
& \texttt{LDO \ xi,xbase,ii} & \text{Load } x_i \text{ into register }\texttt{xi}. \\
& \texttt{XOR \ t,t,8} & t \leftarrow t \oplus 8. \\
& \texttt{ADD \ jj,jj,t} & j \leftarrow j + [x_i \ge y_j]. \\
& \texttt{LDO \ yj,ybase,jj} & \text{Load } y_j \text{ into register }\texttt{yj}. \\
& \texttt{ADD \ kk,kk,8} & k \leftarrow k + 1. \\
& \texttt{AND \ u,ii,jj; AND u,u,kk} & u \leftarrow \texttt{ii} \mathbin{\&} \texttt{jj} \mathbin{\&} \texttt{kk}. \\
& \texttt{PBN \ u,1B} & \text{Repeat if } i < i_{\max},\ j < j_{\max},\text{ and } k < k_{\max}. \quad \blacksquare
\end{array}$$

When the loop stops in this version, we can readily decide whether to continue at *x\_done*, *y\_done*, or *z\_done*. These instructions load both $x_i$ and $y_j$ from memory each time, but the redundant value will already be present in the cache.

<!-- [Vol. 4A | Book Page 182 | PDF Page 199] -->
<a id="page-182"></a>

### \*More applications of MOR and MXOR.

Let's finish off our study of bitwise manipulation by taking a look at two operations that are specifically designed for 64-bit work. `MMIX`'s instructions `MOR` and `MXOR`, which essentially carry out matrix multiplication on $8 \times 8$ Boolean matrices, turn out to be extremely flexible and powerful, both by themselves and in combination with other bitwise operations.

If $x = (x_7\dots x_1 x_0)_{256}$ is an octabyte and $a = (a_7\dots a_1 a_0)_2$ is a single byte, the instruction `MOR t,x,a` sets $t \leftarrow a_7 x_7 \mid \cdots \mid a_1 x_1 \mid a_0 x_0$, while `MXOR t,x,a` sets $t \leftarrow a_7 x_7 \oplus \cdots \oplus a_1 x_1 \oplus a_0 x_0$. For example, `MOR t,x,2` and `MXOR t,x,2` both set $t \leftarrow x_1$; `MOR t,x,3` sets $t \leftarrow x_1 \mid x_0$; and `MXOR t,x,3` sets $t \leftarrow x_1 \oplus x_0$.

In general, of course, `MOR` and `MXOR` are functions of octabytes. When $y = (y_7\dots y_1 y_0)_{256}$ is a general octabyte, the instruction `MOR t,x,y` produces the octabyte $t$ whose $j$th byte $t_j$ is the result of `MOR` applied to $x$ and $y_j$.

Suppose $x = -1 = \texttt{\#ffffffffffffffff}$. Then `MOR t,x,y` computes the mask $t$ in which byte $t_j$ is `#ff` whenever $y_j \ne 0$, while $t_j$ is zero when $y_j = 0$. This simple special case is quite useful, because it accomplishes in just one instruction what we previously needed seven operations to achieve in situations like (92).

We observed in (66) that two `MOR`s will suffice to reverse the bits of any 64-bit word, and many other important bit permutations also become easy when `MOR` is in a computer's repertoire. Suppose $\pi$ is a permutation of $\{0, 1, \dots, 7\}$ that takes $0 \mapsto 0\pi$, $1 \mapsto 1\pi$, $\dots$, $7 \mapsto 7\pi$. Then the octabyte $p = (2^{7\pi}\dots 2^{1\pi}2^{0\pi})_{256}$ corresponds to a permutation matrix that makes `MOR` do nice tricks: `MOR t,x,p` will *permute the bytes* of $x$, setting $t_j \leftarrow x_{j\pi}$. Furthermore, `MOR u,p,y` will *permute the bits* of each byte of $y$, according to the *inverse* permutation; it sets $u_j \leftarrow (a_7\dots a_1 a_0)_2$ when $y_j = (a_{7\pi}\dots a_{1\pi}a_{0\pi})_2$.

With a little more skullduggery we can also expedite further permutations such as the perfect shuffle (76), which transforms a given octabyte $z = 2^{32}x + y = (x_{31}\dots x_1 x_0 y_{31}\dots y_1 y_0)_2$ into the "zippered" octabyte

$$w \;=\; x \ddagger y \;=\; (x_{31}y_{31}\dots x_1 y_1 x_0 y_0)_2. \tag{175}$$

With appropriate permutation matrices $p$, $q$, and $r$, the intermediate results

$$\begin{aligned}
t = (x_{31}x_{27}x_{30}x_{26}x_{29}x_{25}x_{28}x_{24}y_{31}y_{27}y_{30}y_{26}y_{29}y_{25}y_{28}y_{24}\dots \qquad & \\
x_7 x_3 x_6 x_2 x_5 x_1 x_4 x_0 y_7 y_3 y_6 y_2 y_5 y_1 y_4 y_0)_2, \tag{176} \\
u = (y_{27}y_{31}y_{26}y_{30}y_{25}y_{29}y_{24}y_{28}x_{27}x_{31}x_{26}x_{30}x_{25}x_{29}x_{24}x_{28}\dots \qquad & \\
y_3 y_7 y_2 y_6 y_1 y_5 y_0 y_4 x_3 x_7 x_2 x_6 x_1 x_5 x_0 x_4)_2 \tag{177}
\end{aligned}$$

can be computed quickly via the four instructions

$$\texttt{MOR t,z,p; \ MOR t,q,t; \ MOR u,t,r; \ MOR u,r,u;} \tag{178}$$

see exercise 204. So there's a mask $m$ for which '`PUT rM,m; MUX w,t,u`' completes the perfect shuffle in just six cycles altogether. By contrast, the traditional method in exercise 53 requires 30 cycles (five $\delta$-swaps).

The analogous instruction `MXOR` is especially useful when binary linear algebra is involved. For example, exercise 1.3.1$'$-37 shows that `XOR` and `MXOR` directly implement addition and multiplication in a finite field of $2^k$ elements, for $k \le 8$.

<!-- [Vol. 4A | Book Page 183 | PDF Page 200] -->
<a id="page-183"></a>

The problem of *cyclic redundancy checking* provides an instructive example of another case where `MXOR` shines. Streams of data are often accompanied by "CRC bytes" in order to detect common types of transmission errors [see W. W. Peterson and D. T. Brown, *Proc. IRE* **49** (1961), 228–235]. One popular method, used for example in MP3 audio files, is to regard each byte $\alpha = (a_7\dots a_1 a_0)_2$ as if it were the polynomial

$$\alpha(x) \;=\; (a_7\dots a_1 a_0)_x \;=\; a_7 x^7 + \cdots + a_1 x + a_0. \tag{179}$$

When transmitting $n$ bytes $\alpha_{n-1}\dots \alpha_1\alpha_0$, we then compute the remainder

$$\beta \;=\; \bigl(\alpha_{n-1}(x)x^{8(n-1)} + \cdots + \alpha_1(x)x^8 + \alpha_0(x)\bigr)x^{16} \bmod p(x), \tag{180}$$

where $p(x) = x^{16} + x^{15} + x^2 + 1$, using polynomial arithmetic $\bmod 2$, and append the coefficients of $\beta$ as a 16-bit redundancy check.

The usual way to compute $\beta$ is to process one byte at a time, according to classical methods like Algorithm 4.6.1D. The basic idea is to define the partial result $\beta_m = \bigl(\alpha_{n-1}(x)x^{8(n-1-m)} + \cdots + \alpha_{m+1}(x)x^8 + \alpha_m(x)\bigr)x^{16} \bmod p(x)$ so that $\beta_n = 0$, and then to use the recursion

$$\beta_m = \bigl((\beta_{m+1} \ll 8) \mathbin{\&} \texttt{\#ff00}\bigr) \oplus \textit{crc\_table}\bigl[(\beta_{m+1} \gg 8) \oplus \alpha_m\bigr] \tag{181}$$

to decrease $m$ by $1$ until $m = 0$. Here $\textit{crc\_table}[\alpha]$ is a 16-bit table entry that holds the remainder of $\alpha(x)x^{16}$, modulo $p(x)$ and $\bmod 2$, for $0 \le \alpha < 256$. [See A. Perez, *IEEE Micro* **3**, 3 (June 1983), 40–50.]

But of course we'd prefer to process 64 bits at once instead of 8. The solution is to find $8 \times 8$ matrices $A$ and $B$ such that

$$\alpha(x)x^{64} \equiv (\alpha A)(x) + (\alpha B)(x)x^{-8} \quad (\text{modulo } p(x) \text{ and } 2), \tag{182}$$

for arbitrary bytes $\alpha$, considering $\alpha$ to be a $1 \times 8$ vector of bits. Then we can pad the given data bytes $\alpha_{n-1}\dots \alpha_1\alpha_0$ with leading zeros so that $n$ is a multiple of $8$, and use the following efficient reduction method:

$$\begin{array}{l}
\text{Begin with } c \leftarrow 0,\ n \leftarrow n - 8,\text{ and } t \leftarrow (\alpha_{n+7}\dots \alpha_n)_{256}. \\
\text{While } n > 0,\text{ set } u \leftarrow t \cdot A,\ v \leftarrow t \cdot B,\ n \leftarrow n - 8, \\
\qquad t \leftarrow (\alpha_{n+7}\dots \alpha_n)_{256} \oplus u \oplus (v \gg 8) \oplus (c \ll 56),\text{ and } c \leftarrow v \mathbin{\&} \texttt{\#ff}.
\end{array} \tag{183}$$

Here $t \cdot A$ and $t \cdot B$ denote matrix multiplication via `MXOR`. The desired CRC bytes, $(tx^{16} + cx^8) \bmod p(x)$, are then readily obtained from the 64-bit quantity $t$ and the 8-bit quantity $c$. Exercise 213 contains full details; the total running time for $n$ bytes comes to only $(\mu + 10\upsilon)n/8 + O(1)$.

The exercises below contain many more instances where `MOR` and `MXOR` lead to substantial economies. New tricks undoubtedly remain to be discovered.

### For further reading.

The book *Hacker's Delight* by Henry S. Warren, Jr. (Addison–Wesley, 2002) discusses bitwise operations in depth, emphasizing the great variety of options that are available on real-world computers that are not as ideal as `MMIX`.

<!-- [Vol. 4A | Book Page 184 | PDF Page 201] -->
<a id="page-184"></a>

## EXERCISES

1. ► $[15]$ What is the net effect of setting $x \leftarrow x \oplus y$, $y \leftarrow y \oplus (x \mathbin{\&} m)$, $x \leftarrow x \oplus y$?

2. $[16]$ (H. S. Warren, Jr.) Are any of the following relations valid for all integers $x$ and $y$? (i) $x \oplus y \le x \mid y$; (ii) $x \mathbin{\&} y \le x \mid y$; (iii) $|x - y| \le x \oplus y$.

3. $[M20]$ If $x = (x_{n-1}\dots x_1 x_0)_2$ with $x_{n-1} = 1$, let $x^M = (\bar{x}_{n-1}\dots \bar{x}_1\bar{x}_0)_2$. Thus we have $0^M, 1^M, 2^M, 3^M, \dots = -1, 0, 1, 0, 3, 2, 1, 0, 7, 6, \dots$, if we let $0^M = -1$. Prove that $(x \oplus y)^M < |x - y| \le x \oplus y$ for all $x, y \ge 0$.

4. ► $[M16]$ Let $x^C = \bar{x}$, $x^N = -x$, $x^S = x + 1$, and $x^P = x - 1$ denote the complement, the negative, the successor, and the predecessor of an infinite-precision integer $x$. Then we have $x^{CC} = x^{NN} = x^{SP} = x^{PS} = x$. What are $x^{CN}$ and $x^{NC}$?

5. $[M21]$ Prove or disprove the following conjectured laws concerning binary shifts:
   - a) $(x \ll j) \ll k = x \ll (j + k)$;
   - b) $(x \gg j) \mathbin{\&} (y \ll k) = \bigl((x \gg (j + k)) \mathbin{\&} y\bigr) \ll k = \bigl(x \mathbin{\&} (y \ll (j + k))\bigr) \gg j$.

6. $[M22]$ Find all integers $x$ and $y$ such that (a) $x \gg y = y \gg x$; (b) $x \ll y = y \ll x$.

7. $[M22]$ (R. Schroeppel, 1972.) Find a fast way to convert the binary number $x = (\dots x_2 x_1 x_0)_2$ to its negabinary counterpart $x = (\dots x'_2 x'_1 x'_0)_{-2}$, and vice versa. *Hint:* Only two bitwise operations are needed!

8. ► $[M22]$ Given a finite set $S$ of nonnegative integers, the "minimal excludant" of $S$ is defined to be

$$\operatorname{mex}(S) = \min\{\,k \mid k \ge 0 \text{ and } k \notin S\,\}.$$

Let $x \oplus S$ denote the set $\{x \oplus y \mid y \in S\}$, and let $S \oplus y$ denote $\{x \oplus y \mid x \in S\}$. Prove that if $x = \operatorname{mex}(S)$ and $y = \operatorname{mex}(T)$ then $x \oplus y = \operatorname{mex}\bigl((S \oplus y) \cup (x \oplus T)\bigr)$.

9. $[M26]$ (*Nim.*) Two people play a game with $k$ piles of sticks, where there are $a_j$ sticks in pile $j$. If $a_1 = \cdots = a_k = 0$ when it is a player's turn to move, that player loses; otherwise the player reduces one of the piles by any desired amount, throwing away the removed sticks, and it is the other player's turn. Prove that the player to move can force a victory if and only if $a_1 \oplus \cdots \oplus a_k \ne 0$. [*Hint:* Use exercise 8.]

10. $[HM40]$ (*Nimbers*, also known as *Conway's field*.) Continuing exercise 8, define the operation $x \otimes y$ of "nim multiplication" recursively by the formula

$$x \otimes y = \operatorname{mex}\{\,(x \otimes j) \oplus (i \otimes y) \oplus (i \otimes j) \mid 0 \le i < x,\ 0 \le j < y\,\}.$$

Prove that $\oplus$ and $\otimes$ define a *field* over the set of all nonnegative integers. Prove also that if $0 \le x, y < 2^{2^n}$ then $x \otimes y < 2^{2^n}$, and $2^{2^n} \otimes y = 2^{2^n} y$. (In particular, this field contains subfields of size $2^{2^n}$ for all $n \ge 0$.) Explain how to compute $x \otimes y$ efficiently.

11. ► $[M26]$ (H. W. Lenstra, 1978.) Find a simple way to characterize all pairs of positive integers $(m, n)$ for which $m \otimes n = mn$ in Conway's field.

12. $[M26]$ Devise an algorithm for *division* of nimbers. *Hint:* If $x < 2^{2^{n+1}}$ then we have $x \otimes \bigl(x \oplus (x \gg 2^n)\bigr) < 2^{2^n}$.

13. $[M32]$ (*Second-order nim.*) Extend the game of exercise 9 by allowing two kinds of moves: Either $a_j$ is reduced for some $j$, as before; or $a_j$ is reduced and $a_i$ is replaced by an arbitrary nonnegative integer, for some $i < j$. Prove that the player to move can now force a victory if and only if the pile sizes satisfy either $a_2 \ne a_3 \oplus \cdots \oplus a_k$ or $a_1 \ne a_3 \oplus (2 \otimes a_4) \oplus \cdots \oplus \bigl((k - 2) \otimes a_k\bigr)$. For example, when $k = 4$ and $(a_1, a_2, a_3, a_4) = (7, 5, 0, 5)$, the only winning move is to $(7, 5, 6, 3)$.

<!-- [Vol. 4A | Book Page 185 | PDF Page 202] -->
<a id="page-185"></a>

14. $[M30]$ Suppose each node of a complete, infinite binary tree has been labeled with $0$ or $1$. Such a labeling is conveniently represented as a sequence $T = (t, t_0, t_1, t_{00}, t_{01}, t_{10}, t_{11}, t_{000}, \dots)$, with one bit $t_\alpha$ for every binary string $\alpha$; the root is labeled $t$, the left subtree labels are $T_0 = (t_0, t_{00}, t_{01}, t_{000}, \dots)$, and the right subtree labels are $T_1 = (t_1, t_{10}, t_{11}, t_{100}, \dots)$. Any such labeling can be used to transform a 2-adic integer $x = (\dots x_2 x_1 x_0)_2$ into the 2-adic integer $y = (\dots y_2 y_1 y_0)_2 = T(x)$ by setting $y_0 = t$, $y_1 = t_{x_0}$, $y_2 = t_{x_0 x_1}$, etc., so that $T(x) = 2T_{x_0}(\lfloor x/2 \rfloor) + t$. (In other words, $x$ defines an infinite path in the binary tree, and $y$ corresponds to the labels on that path, from right to left in the bit strings as we proceed from top to bottom of the tree.)

A *branching function* is the mapping $x^T = x \oplus T(x)$ defined by such a labeling. For example, if $t_{01} = 1$ and all of the other $t_\alpha$ are $0$, we have $x^T = x \oplus 4[x \bmod 4 = 2]$.
   - a) Prove that every branching function is a permutation of the 2-adic integers.
   - b) For which integers $k$ is $x \oplus (x \ll k)$ a branching function?
   - c) Let $x \mapsto x^T$ be a mapping from 2-adic integers into 2-adic integers. Prove that $x^T$ is a branching function if and only if $\rho(x \oplus y) = \rho(x^T \oplus y^T)$ for all 2-adic $x$ and $y$.
   - d) Prove that compositions and inverses of branching functions are branching functions. (Thus the set $\mathcal{B}$ of all branching functions is a permutation group.)
   - e) A branching function is *balanced* if the labels satisfy $t_\alpha = t_{\alpha 0} \oplus t_{\alpha 1}$ for all $\alpha$. Show that the set of all balanced branching functions is a subgroup of $\mathcal{B}$.

15. ► $[M26]$ J. H. Quick noticed that $((x + 2) \oplus 3) - 2 = ((x - 2) \oplus 3) + 2$ for all $x$. Find all constants $a$ and $b$ such that $((x + a) \oplus b) - a = ((x - a) \oplus b) + a$ is an identity.

16. $[M31]$ A function of $x$ is called *animating* if it can be written in the form

$$\bigl((\dots(((x + a_1) \oplus b_1) + a_2) \oplus b_2) + \cdots + a_m\bigr) \oplus b_m$$

for some integer constants $a_1, b_1, a_2, b_2, \dots, a_m, b_m$, with $m > 0$.
   - a) Prove that every animating function is a branching function (see exercise 14).
   - b) Furthermore, prove that it is balanced if and only if $b_1 \oplus b_2 \oplus \cdots \oplus b_m = 0$. *Hint:* What binary tree labeling corresponds to the animating function $((x \oplus c) - 1) \oplus c$?
   - c) Let $\lfloor x \rceil = x \oplus (x - 1) = 2^{\rho(x) + 1} - 1$. Show that every balanced animating function can be written in the form

$$x \oplus \lfloor x \oplus p_1 \rceil \oplus \lfloor x \oplus p_2 \rceil \oplus \cdots \oplus \lfloor x \oplus p_l \rceil, \qquad p_1 < p_2 < \cdots < p_l,$$

for some integers $\{p_1, p_2, \dots, p_l\}$, where $l \ge 0$, and this representation is unique.
   - d) Conversely, show that every such expression defines a balanced animating function.

17. $[HM36]$ The results of exercise 16 make it possible to decide whether or not any two given animating functions are equal. Is there an algorithm that decides whether *any* given expression is identically zero, when that expression is constructed from a finite number of integer variables and constants using only the binary operations $+$ and $\oplus$? What if we also allow $\mathbin{\&}$?

18. $[M25]$ The curious pixel pattern shown here has $(x^2 y \gg 11) \mathbin{\&} 1$ in row $x$ and column $y$, for $1 \le x, y \le 256$. Is there any simple way to explain some of its major characteristics mathematically?

![Exercise 18 pixel pattern](../../assets/vol4a/fig_p185_ex18_pixel_pattern.png)

<!-- [Vol. 4A | Book Page 186 | PDF Page 203] -->
<a id="page-186"></a>

19. ► $[M37]$ (*Paley's rearrangement theorem.*) Given three vectors $A = (a_0, \dots, a_{2^n - 1})$, $B = (b_0, \dots, b_{2^n - 1})$, and $C = (c_0, \dots, c_{2^n - 1})$ of nonnegative numbers, let

$$f(A, B, C) \;=\; \sum_{j \oplus k \oplus l = 0} a_j b_k c_l.$$

For example, if $n = 2$ we have $f(A, B, C) = a_0 b_0 c_0 + a_0 b_1 c_1 + a_0 b_2 c_2 + a_0 b_3 c_3 + a_1 b_0 c_1 + a_1 b_1 c_0 + a_1 b_2 c_3 + \cdots + a_3 b_3 c_0$; in general there are $2^{2n}$ terms, one for each choice of $j$ and $k$. Our goal is to prove that $f(A, B, C) \le f(A^*, B^*, C^*)$, where $A^*$ denotes the vector $A$ sorted into nonincreasing order: $a_0^* \ge a_1^* \ge \cdots \ge a_{2^n - 1}^*$.
   - a) Prove the result when all elements of $A$, $B$, and $C$ are $0$s and $1$s.
   - b) Show that it is therefore true in general.
   - c) Similarly, $f(A, B, C, D) = \sum_{j \oplus k \oplus l \oplus m = 0} a_j b_k c_l d_m \le f(A^*, B^*, C^*, D^*)$.

20. ► $[21]$ (*Gosper's hack.*) The following seven operations produce a useful function $y$ of $x$, when $x$ is a positive integer. Explain what this function is and why it is useful.

$$u \leftarrow x \mathbin{\&} -x; \qquad v \leftarrow x + u; \qquad y \leftarrow v + \bigl(((v \oplus x) / u) \gg 2\bigr).$$

21. $[22]$ Construct the *reverse* of Gosper's hack: Show how to compute $x$ from $y$.

22. $[21]$ Implement Gosper's hack efficiently with `MMIX` code, assuming that $x < 2^{64}$, without using division.

23. ► $[27]$ A sequence of nested parentheses can be represented as a binary number by putting a $1$ in the position of each right parenthesis. For example, '`(()())()`' corresponds in this way to $(001101)_2$, the number $13$. Call such a number a *parenthesis trace*.
   - a) What are the smallest and largest parenthesis traces that have exactly $m$ $1$s?
   - b) Suppose $x$ is a parenthesis trace and $y$ is the next larger parenthesis trace with the same number of $1$s. Show that $y$ can be computed from $x$ with a short chain of operations analogous to Gosper's hack.
   - c) Implement your method on `MMIX`, assuming that $\nu x \le 32$.

24. ► $[M30]$ Program 1.3.2$'$P instructed `MMIX` to produce a table of the first five hundred prime numbers, using trial division to establish primality. Write an `MMIX` program that uses the "sieve of Eratosthenes" (exercise 4.5.4–8) to build a table of all odd primes that are less than $N$, packed into octabytes $Q_0, Q_1, \dots, Q_{N/128 - 1}$ as in (27). Assume that $N \le 2^{32}$, and that it's a multiple of $128$. What is the running time when $N = 3584$?

25. ► $[15]$ Four volumes sit side by side on a bookshelf. Each of them contains exactly 500 pages, printed on 250 sheets of paper $0.1\text{ mm}$ thick; each book also has a front and back cover whose thicknesses are $1\text{ mm}$ each. A bookworm gnaws its way from page 1 of Volume 1 to page 500 of Volume 4. How far does it travel while doing so?

26. $[22]$ Suppose we want random access to a table of 12 million items of 5-bit data. We could pack 12 such items into one 64-bit word, thereby fitting the table into 8 megabytes of memory. But random access then seems to require division by $12$, which is rather slow; we might therefore prefer to let each item occupy a full byte, thus using 12 megabytes altogether.

Show, however, that there's a memory-efficient approach that avoids division.

27. $[21]$ In the notation of Eqs. (32)–(43), how would you compute (a) $(\alpha 10^a 01^b)_2$? (b) $(\alpha 10^a 11^b)_2$? (c) $(\alpha 00^a 01^b)_2$? (d) $(0^\infty 11^a 00^b)_2$? (e) $(0^\infty 01^a 00^b)_2$? (f) $(0^\infty 11^a 11^b)_2$?

28. $[16]$ What does the operation $(x + 1) \mathbin{\&} \bar{x}$ produce?

29. $[20]$ (V. R. Pratt.) Express the magic mask $\mu_k$ of (47) in terms of $\mu_{k+1}$.

<!-- [Vol. 4A | Book Page 187 | PDF Page 204] -->
<a id="page-187"></a>

30. $[20]$ If $x = 0$, the `MMIX` instructions (46) will set $\rho \leftarrow 64$ (which is a close enough approximation to $\infty$). What changes to (50) and (51) will produce the same result?

31. ► $[20]$ A mathematician named Dr. L. I. Presume decided to calculate the ruler function with a simple loop as follows: "Set $\rho \leftarrow 0$; then while $x \mathbin{\&} 1 = 0$, set $\rho \leftarrow \rho + 1$ and $x \leftarrow x \gg 1$." He reasoned that, when $x$ is a random integer, the average number of right shifts is the average value of $\rho$, which is $1$; and the standard deviation is only $\sqrt{2}$, so the loop almost always terminates quickly. Criticize his decision.

32. $[20]$ What is the execution time for $\rho x$ when (52) is programmed for `MMIX`?

33. ► $[26]$ (Leiserson, Prokop, and Randall, 1998.) Show that if '`58`' is replaced by '`49`' in (52), we can use that method to identify *both* bits of the number $y = 2^j + 2^k$ quickly, when $64 > j > k \ge 0$. (Altogether $\binom{64}{2} = 2016$ cases need to be distinguished.)

34. $[M23]$ Let $x$ and $y$ be 2-adic integers. True or false: (a) $\rho(x \mathbin{\&} y) = \max(\rho x, \rho y)$; (b) $\rho(x \mid y) = \min(\rho x, \rho y)$; (c) $\rho x = \rho y$ if and only if $x \oplus y = (x - 1) \oplus (y - 1)$.

35. ► $[M26]$ According to Reitwiesner's theorem, exercise 4.1–34, every integer $n$ has a unique representation $n = n^+ - n^-$ such that $n^+ \mathbin{\&} n^- = (n^+ \mid n^-) \mathbin{\&} \bigl((n^+ \mid n^-) \gg 1\bigr) = 0$. Show that $n^+$ and $n^-$ can be calculated quickly with bitwise operations. *Hint:* Prove the identity $(x \oplus 3x) \mathbin{\&} \bigl((x \oplus 3x) \gg 1\bigr) = 0$.

36. $[20]$ Given $x = (x_{63}\dots x_1 x_0)_2$, suggest efficient ways to calculate the quantities
   - i) $x^\oplus = (x_{63}^\oplus\dots x_1^\oplus x_0^\oplus)_2$, where $x_k^\oplus = x_k \oplus \cdots \oplus x_1 \oplus x_0$ for $0 \le k < 64$;
   - ii) $x^{\&} = (x_{63}^{\&}\dots x_1^{\&} x_0^{\&})_2$, where $x_k^{\&} = x_k \land \cdots \land x_1 \land x_0$ for $0 \le k < 64$.

37. $[16]$ What changes to (55) and (56) will make $\lambda 0$ come out $-1$?

38. $[17]$ How long does the leftmost-bit-extraction procedure (57) take when implemented on `MMIX`?

39. ► $[20]$ Formula (43) shows how to remove the rightmost run of $1$ bits from a given number $x$. How would you remove the *leftmost* run of $1$ bits?

40. ► $[21]$ Prove (58), and find a simple way to decide if $\lambda x < \lambda y$, given $x$ and $y \ge 0$.

41. $[M22]$ What are the generating functions of the integer sequences (a) $\rho n$, (b) $\lambda n$, and (c) $\nu n$?

42. $[M21]$ If $n = 2^{e_1} + \cdots + 2^{e_r}$, with $e_1 > \cdots > e_r \ge 0$, express the sum $\sum_{k=0}^{n-1} \nu k$ in terms of the exponents $e_1, \dots, e_r$.

43. ► $[20]$ How sparse should $x$ be, to make (63) faster than (62) on `MMIX`?

44. ► $[23]$ (E. Freed, 1983.) What's a fast way to evaluate the *weighted* bit sum $\sum j x_j$?

45. ► $[20]$ (T. Rokicki, 1999.) Explain how to test if $x^R < y^R$, without reversing $x$ and $y$.

46. $[22]$ Method (68) uses six operations to interchange two bits $x_i \leftrightarrow x_j$ of a register. Show that this interchange can actually be done with only *three* `MMIX` instructions.

47. $[10]$ Can the general $\delta$-swap (69) also be done with a method like (67)?

48. $[M21]$ How many different $\delta$-swaps are possible in an $n$-bit register? (When $n = 4$, a $\delta$-swap can transform $1234$ into $1234, 1243, 1324, 1432, 2134, 2143, 3214, 3412, 4231$.)

49. ► $[M30]$ Let $s(n)$ denote the fewest $\delta$-swaps that suffice to reverse an $n$-bit number.
   - a) Prove that $s(n) \ge \lceil \log_3 n \rceil$ when $n$ is odd, $s(n) \ge \lceil \log_3 3n/2 \rceil$ when $n$ is even.
   - b) Evaluate $s(n)$ when $n = 3^m$, $2 \cdot 3^m$, $(3^m + 1)/2$, and $(3^m - 1)/2$.
   - c) What are $s(32)$ and $s(64)$? *Hint:* Show that $s(5n + 2) \le s(n) + 2$.

50. $[M37]$ Continuing exercise 49, prove that $s(n) = \log_3 n + O(\log\log n)$.


<!-- [Vol. 4A | Book Page 188 | PDF Page 205] -->
<a id="page-188"></a>

51. $[23]$ Let $c$ be a constant, $0 \le c < 2^d$. Find all sequences of masks $(\theta_0, \theta_1, \dots, \theta_{d-1}, \hat{\theta}_{d-2}, \dots, \hat{\theta}_1, \hat{\theta}_0)$ such that the general permutation scheme (71) takes $x \mapsto x^\pi$, where the bit permutation $\pi$ is defined by either (a) $j\pi = j \oplus c$; or (b) $j\pi = (j + c) \bmod 2^d$. [The masks should satisfy $\theta_k \subseteq \mu_{d,k}$ and $\hat{\theta}_k \subseteq \mu_{d,k}$, so that (71) corresponds to Fig. 12; see (48). Notice that reversal, $x^\pi = x^R$, is the special case $c = 2^d - 1$ of part (a), while part (b) corresponds to the cyclic right shift $x^\pi = (x \gg c) + (x \ll (2^d - c))$.]

52. $[22]$ Find hexadecimal constants $(\theta_0, \theta_1, \theta_2, \theta_3, \theta_4, \theta_5, \hat{\theta}_4, \hat{\theta}_3, \hat{\theta}_2, \hat{\theta}_1, \hat{\theta}_0)$ that cause (71) to produce the following important 64-bit permutations, based on the binary representation $j = (j_5 j_4 j_3 j_2 j_1 j_0)_2$: (a) $j\pi = (j_0 j_5 j_4 j_3 j_2 j_1)_2$; (b) $j\pi = (j_2 j_1 j_0 j_5 j_4 j_3)_2$; (c) $j\pi = (j_1 j_0 j_5 j_4 j_3 j_2)_2$; (d) $j\pi = (j_0 j_1 j_2 j_3 j_4 j_5)_2$. [Case (a) is the "perfect shuffle" (175) that takes $(x_{63}\dots x_{33} x_{32} x_{31}\dots x_1 x_0)_2$ into $(x_{63} x_{31}\dots x_{33} x_1 x_{32} x_0)_2$; case (b) transposes an $8 \times 8$ matrix of bits; case (c), similarly, transposes a $4 \times 16$ matrix; and case (d) arises in connection with "fast Fourier transforms," see exercise 4.6.4–14.]

53. ► $[M25]$ The permutations in exercise 52 are said to be "induced by a permutation of index digits," because we obtain $j\pi$ by permuting the binary digits of $j$. Suppose $j\pi = (j_{(d-1)\psi}\dots j_{1\psi} j_{0\psi})_2$, where $\psi$ is a permutation of $\{0, 1, \dots, d - 1\}$. Prove that if $\psi$ has $t$ cycles, the $2^d$-bit permutation $x \mapsto x^\pi$ can be obtained with only $d - t$ swaps. In particular, show that this observation speeds up all four cases of exercise 52.

54. $[22]$ (R. W. Gosper, 1985.) If an $m \times m$ bit matrix is stored in the rightmost $m^2$ bits of a register, show that it can be transposed by doing $(2^k(m - 1))$-swaps for $0 \le k < \lceil \lg m \rceil$. Write out the method in detail when $m = 7$.

55. ► $[26]$ Suppose an $n \times n$ bit matrix is stored in the rightmost $n^2$ bits of an $n^3$-bit register. Prove that $18d + 2$ bitwise operations suffice to multiply two such matrices, when $n = 2^d$; the matrix multiplication can be either Boolean (like `MOR`) or $\bmod 2$ (like `MXOR`).

56. $[24]$ Suggest a way to transpose a $7 \times 9$ bit matrix in a 64-bit register.

57. $[22]$ The network $P(2^d)$ of Fig. 12 has a total of $(2d - 1)2^{d-1}$ crossbars. Prove that any permutation of $2^d$ elements can be realized by some setting in which at most $d 2^{d-1}$ of them are active.

58. ► $[M32]$ The first $d$ columns of crossbar modules in the permutation network $P(2^d)$ perform a 1-swap, then a 2-swap, $\dots$, and finally a $2^{d-1}$-swap, when the network's wires are stretched into horizontal lines as shown here for $d = 3$. Let $N = 2^d$. These $N$ lines, together with the $Nd/2$ crossbars, form a so-called "Omega router" or "inverse butterfly." The purpose of this exercise is to study the set $\Omega$ of all permutations $\varphi$ such that we can obtain $(0\varphi, 1\varphi, \dots, (N - 1)\varphi)$ as outputs on the right of an Omega router when the inputs at the left are $(0, 1, \dots, N - 1)$.

![Exercise 58 Omega router](../../assets/vol4a/fig_p188_ex58_omega_router.png)

   - a) Prove that $|\Omega| = 2^{Nd/2}$. (Thus $\lg |\Omega| = Nd/2 \sim \frac{1}{2}\lg N!$.)
   - b) Prove that a permutation $\varphi$ of $\{0, 1, \dots, N - 1\}$ belongs to $\Omega$ if and only if

$$i \bmod 2^k = j \bmod 2^k \text{ and } i\varphi \gg k = j\varphi \gg k \quad \text{implies} \quad i\varphi = j\varphi \tag{*}$$

for all $0 \le i, j < N$ and all $0 \le k \le d$.
   - c) Simplify condition $(*)$ to the following, for all $0 \le i, j < N$:

$$\lambda(i\varphi \oplus j\varphi) < \rho(i \oplus j) \quad \text{implies} \quad i = j.$$

   - d) Let $T$ be the set of all permutations $\tau$ of $\{0, 1, \dots, N - 1\}$ such that $\rho(i \oplus j) = \rho(i\tau \oplus j\tau)$ for all $i$ and $j$. (This is the set of branching functions considered in exercise 14, modulo $2^d$; so it has $2^{N-1}$ members, $2^{N/2 + d - 1}$ of which are the animating functions modulo $2^d$.) Prove that $\varphi \in \Omega$ if and only if $\tau\varphi \in \Omega$ for all $\tau \in T$.

<!-- [Vol. 4A | Book Page 189 | PDF Page 206] -->
<a id="page-189"></a>

   - e) Suppose $\varphi$ and $\psi$ are permutations of $\Omega$ that operate on different elements; that is, $j\varphi \ne j$ implies $j\psi = j$, for $0 \le j < N$. Prove that $\varphi\psi \in \Omega$.
   - f) Prove that the permutation $0\varphi\dots(N - 1)\varphi$ is Omega-routable if and only if it is sorted by Batcher's bitonic sorting network of order $N$. (See Section 5.3.4.)

59. $[M30]$ Given $0 \le a < b < N = 2^d$, how many Omega-routable permutations operate only on the interval $[a\,..\,b]$? (Thus we want to count the number of $\varphi \in \Omega$ such that $j\varphi \ne j$ implies $a \le j \le b$. Exercise 58(a) is the special case $a = 0$, $b = N - 1$.)

60. $[HM28]$ Given a random permutation of $\{0, 1, \dots, 2n - 1\}$, let $p_{nk}$ be the probability that there are $2^k$ ways to set the crossbars in the first and last columns of the permutation network $P(2n)$ when realizing this permutation. In other words, $p_{nk}$ is the probability that the associated graph has $k$ cycles (see (75)). What is the generating function $\sum_{k \ge 0} p_{nk} z^k$? What are the mean and variance of $2^k$?

61. $[46]$ Is it NP-hard to decide whether a given permutation is realizable with at least one mask $\theta_j = 0$, using the recursive method of Fig. 12 as implemented in (71)?

62. ► $[22]$ Let $N = 2^d$. We can obviously represent a permutation $\pi$ of $\{0, 1, \dots, N - 1\}$ by storing a table of $N$ numbers, $d$ bits each. With this representation we have instant access to $y = x\pi$, given $x$; but it takes $\Omega(N)$ steps to find $x = y\pi^-$ when $y$ is given.

Show that, with the same amount of memory, we can represent an arbitrary permutation in such a way that $x\pi$ and $y\pi^-$ are both computable in $O(d)$ steps.

63. $[19]$ For what integers $w, x, y,$ and $z$ does the zipper function satisfy (i) $x \ddagger y = y \ddagger x$? (ii) $(x \ddagger y) \gg z = (x \gg \lceil z/2 \rceil) \ddagger (y \gg \lfloor z/2 \rfloor)$? (iii) $(w \ddagger x) \mathbin{\&} (y \ddagger z) = (w \mathbin{\&} y) \ddagger (x \mathbin{\&} z)$?

64. $[22]$ Find a "simple" expression for the zipper-of-sums $(x + x') \ddagger (y + y')$, as a function of $z = x \ddagger y$ and $z' = x' \ddagger y'$.

65. $[M16]$ The binary polynomial $u(x) = u_0 + u_1 x + \cdots + u_{n-1}x^{n-1} \pmod 2$ can be represented by the integer $u = (u_{n-1}\dots u_1 u_0)_2$. If $u(x)$ and $v(x)$ correspond to integers $u$ and $v$ in this way, what polynomial corresponds to $u \ddagger v$?

66. ► $[M26]$ Suppose the polynomial $u(x)$ has been represented as an $n$-bit integer $u$ as in exercise 65, and let $v = u \oplus (u \ll \delta) \oplus (u \ll 2\delta) \oplus (u \ll 3\delta) \oplus \cdots$ for some integer $\delta$.
   - a) What's a simple way to describe the polynomial $v(x)$?
   - b) Suppose $n$ is large, and the bits of $u$ have been packed into 64-bit words. How would you compute $v$ when $\delta = 1$, using bitwise operations in 64-bit registers?
   - c) Consider the same question as (b), but when $\delta = 64$.
   - d) Consider the same question as (b), but when $\delta = 3$.
   - e) Consider the same question as (b), but when $\delta = 67$.

67. $[M31]$ If $u(x)$ is a polynomial of degree $< n$, represented as in exercise 65, discuss the computation of $v(x) = u(x)^2 \bmod (x^n + x^m + 1)$, when $0 < m < n$ and both $m$ and $n$ are odd. *Hint:* This problem has an interesting connection with perfect shuffling.

68. $[20]$ What three `MMIX` instructions implement the $\delta$-shift operation, (79)?

69. $[25]$ Prove that method (80) always extracts the proper bits when the masks $\theta_k$ have been set up properly: We never clobber any of the crucial bits $y_j$.

70. ► $[31]$ (Guy L. Steele Jr., 1994.) What's a good way to compute the masks $\theta_0, \theta_1, \dots, \theta_{d-1}$ that are needed in the general compression procedure (80), given $\chi \ne 0$?

71. $[17]$ Explain how to *reverse* the procedure of (80), going from the compact value $y = (y_{r-1}\dots y_1 y_0)_2$ to a number $z = (z_{63}\dots z_1 z_0)_2$ that has $z_{j_i} = y_i$ for $0 \le i < r$.

72. $[25]$ (Y. Hilewitz and R. B. Lee.) Prove that the gather-flip operation (81$'$) is Omega-routable in the sense of exercise 58.

<!-- [Vol. 4A | Book Page 190 | PDF Page 207] -->
<a id="page-190"></a>

73. $[22]$ Prove that $d$ well-chosen steps of (a) the sheep-and-goats operation (81) or (b) the gather-flip operation (81$'$) will implement any desired $2^d$-bit permutation.

74. $[22]$ Given counts $(c_0, c_1, \dots, c_{2^{d-1}})$ for the Chung–Wong procedure, explain why an appropriate cyclic 1-shift can always produce new counts $(c'_0, c'_1, \dots, c'_{2^{d-1}})$ for which $\sum c'_{2l} = \sum c'_{2l+1}$, thus allowing the recursion to proceed.

75. ► $[32]$ The method of Chung and Wong replicates bit $l$ of a register exactly $c_l$ times, but it produces results in scrambled order. For example, the case $(c_0, \dots, c_7) = (1, 2, 0, 2, 0, 2, 0, 1)$ illustrated in the text produces $(x_7 x_3 x_1 x_5 x_5 x_3 x_1 x_0)_2$. In some applications this can be a disadvantage; we might prefer to have the bits retain their original order, namely $(x_7 x_5 x_5 x_3 x_3 x_1 x_1 x_0)_2$ in that example.

Prove that the permutation network $P(2^d)$ of Fig. 12 can be modified to achieve this goal, given any sequence of counts $(c_0, c_1, \dots, c_{2^{d-1}})$, if we replace the $d \cdot 2^{d-1}$ crossbar modules in the right-hand half by general $2 \times 2$ *mapping modules*. (A crossbar module with inputs $(a, b)$ produces either $(a, b)$ or $(b, a)$ as output; a mapping module can also produce $(a, a)$ or $(b, b)$.)

76. $[47]$ A *mapping network* is analogous to a sorting network or a permutation network, but it uses $2 \times 2$ mapping modules instead of comparators or crossbars, and it is supposed to be able to output all $n^n$ possible mappings of its $n$ inputs. Exercise 75, in conjunction with Fig. 12, shows that a mapping network for $n = 2^d$ exists with only $4d - 2$ levels of delay, and with $n/2$ modules on each level; furthermore, this construction needs general $2 \times 2$ mapping modules (instead of simple crossbars) in only $d$ of those levels.

To within $O(n)$, what is the smallest number $G(n)$ of modules that are sufficient to implement a general $n$-element mapping network?

77. $[26]$ (R. W. Floyd and V. R. Pratt.) Design an algorithm that tests whether or not a given standard $n$-network is a sorting network, as defined in the exercises of Section 5.3.4. When the given network has $r$ comparator modules, your algorithm should use $O(r)$ bitwise operations on words of length $2^n$.

78. $[M27]$ (*Testing disjointness.*) Suppose the binary numbers $x_1, x_2, \dots, x_m$ each represent sets in a universe of $n - k$ elements, so that each $x_j$ is less than $2^{n-k}$. J. H. Quick (a student) decided to test whether the sets are disjoint by testing the condition

$$x_1 \mid x_2 \mid \cdots \mid x_m \;=\; (x_1 + x_2 + \cdots + x_m) \bmod 2^n.$$

Prove or disprove: Quick's test is valid if and only if $k \ge \lg(m - 1)$.

79. ► $[20]$ If $x \ne 0$ and $x \subseteq \chi$, what is an easy way to determine the largest integer $x_\prime < x$ such that $x_\prime \subseteq \chi$? (Thus $(x_\prime)' = (x')_\prime = x$, in connection with (84).)

80. $[20]$ Suggest a fast way to find all maximal proper subsets of a set. More precisely, given $\chi$ with $\nu\chi = m$, we want to find all $x \subseteq \chi$ such that $\nu x = m - 1$.

81. $[21]$ Find a formula for "scattered difference," to go with the "scattered sum" (86).

82. $[21]$ Is it easy to shift a scattered accumulator to the left by $1$, for example to change $(y_2 x_4 x_3 y_1 x_2 y_0 x_1 x_0)_2$ to $(y_1 x_4 x_3 y_0 x_2 0 x_1 x_0)_2$?

83. ► $[33]$ Continuing exercise 82, find a way to shift a scattered $2^d$-bit accumulator to the *right* by $1$, given $z$ and $\chi$, in $O(d)$ steps.

84. $[25]$ Given $n$-bit numbers $z = (z_{n-1}\dots z_1 z_0)_2$ and $\chi = (\chi_{n-1}\dots \chi_1 \chi_0)_2$, explain how to calculate the "stretched" quantities $z \leftharpoondown \chi = (z_{(n-1)\leftharpoondown\chi}\dots z_{1\leftharpoondown\chi} z_{0\leftharpoondown\chi})_2$ and

<!-- [Vol. 4A | Book Page 191 | PDF Page 208] -->
<a id="page-191"></a>

$z \rightharpoondown \chi = (z_{(n-1)\rightharpoondown\chi}\dots z_{1\rightharpoondown\chi} z_{0\rightharpoondown\chi})_2$, where

$$j \leftharpoondown \chi = \max\{\,k \mid k \le j \text{ and } \chi_k = 1\,\}, \qquad j \rightharpoondown \chi = \min\{\,k \mid k \ge j \text{ and } \chi_k = 1\,\};$$

we let $z_{j\leftharpoondown\chi} = 0$ if $\chi_k = 0$ for $0 \le k \le j$, and $z_{j\rightharpoondown\chi} = 0$ if $\chi_k = 0$ for $n > k \ge j$. For example, if $n = 11$ and $\chi = (01101110010)_2$, then $z \leftharpoondown \chi = (z_9 z_9 z_8 z_6 z_6 z_5 z_4 z_1 z_1 z_1 0)_2$ and $z \rightharpoondown \chi = (0 z_9 z_8 z_8 z_6 z_5 z_4 z_4 z_4 z_1 z_1)_2$.

85. $[22]$ (K. D. Tocher, 1954.) Imagine that you have a vintage 1950s computer with a drum memory for storing data, and that you need to do some computations with a $32 \times 32 \times 32$ array $a[i, j, k]$, whose subscripts are 5-bit integers in the range $0 \le i, j, k < 32$. Unfortunately your machine has only a very small high-speed memory: You can access only 128 consecutive elements of the array in fast memory at any time. Since your application usually moves from $a[i, j, k]$ to a neighboring position $a[i', j', k']$, where $|i - i'| + |j - j'| + |k - k'| = 1$, you have decided to allocate the array so that, if $i = (i_4 i_3 i_2 i_1 i_0)_2$, $j = (j_4 j_3 j_2 j_1 j_0)_2$, and $k = (k_4 k_3 k_2 k_1 k_0)_2$, the array entry $a[i, j, k]$ is stored in drum location $(k_4 j_4 i_4 k_3 j_3 i_3 k_2 j_2 i_2 k_1 j_1 i_1 k_0 j_0 i_0)_2$. By interleaving the bits in this way, a small change to $i, j,$ or $k$ will cause only a small change in the address.

Discuss the implementation of this addressing function: (a) How does it change when $i, j,$ or $k$ changes by $\pm 1$? (b) How would you handle a random access to $a[i, j, k]$, given $i, j,$ and $k$? (c) How would you detect a "page fault" (namely, the condition that a new segment of 128 elements must be swapped into fast memory from the drum)?

86. $[M27]$ An array of $2^p \times 2^q \times 2^r$ elements is to be allocated by putting $a[i, j, k]$ into a location whose bits are the $p + q + r$ bits of $(i, j, k)$, permuted in some fashion. Furthermore, this array is to be stored in an external memory using pages of size $2^s$. (Exercise 85 considers the case $p = q = r = 5$ and $s = 7$.) What allocation strategy of this kind minimizes the number of times that $a[i, j, k]$ is on a different page from $a[i', j', k']$, summed over all $i, j, k, i', j',$ and $k'$ such that $|i - i'| + |j - j'| + |k - k'| = 1$?

87. ► $[20]$ Suppose each byte of a 64-bit word $x$ contains an ASCII code that represents either a letter, a digit, or a space. What three bitwise operations will convert all the lowercase letters to uppercase?

88. $[20]$ Given $x = (x_7\dots x_0)_{256}$ and $y = (y_7\dots y_0)_{256}$, compute $z = (z_7\dots z_0)_{256}$, where $z_j = (x_j - y_j) \bmod 256$ for $0 \le j < 8$. (See the addition operation in (87).)

89. $[23]$ Given $x = (x_{31}\dots x_1 x_0)_4$ and $y = (y_{31}\dots y_1 y_0)_4$, compute $z = (z_{31}\dots z_1 z_0)_4$, where $z_j = \lfloor x_j / y_j \rfloor$ for $0 \le j < 32$, assuming that no $y_j$ is zero.

90. $[20]$ The bytewise averaging rule (88) always rounds downward when $x_j + y_j$ is odd. Make it less biased by rounding to the nearest odd integer in such cases.

91. ► $[26]$ (*Alpha channels.*) Recipe (88) is a good way to compute bytewise averages, but applications to computer graphics often require a more general blending of 8-bit values. Given three octabytes $x = (x_7\dots x_0)_{256}$, $y = (y_7\dots y_0)_{256}$, $\alpha = (a_7\dots a_0)_{256}$, show that bitwise operations allow us to compute $z = (z_7\dots z_0)_{256}$, where each byte $z_j$ is a good approximation to $((255 - a_j)x_j + a_j y_j)/255$, *without* doing any multiplication. Implement your method with `MMIX` instructions.

92. ► $[21]$ What happens if the second line of (88) is changed to '$z \leftarrow (x \mid y) - z$'?

93. $[18]$ What basic formula for subtraction is analogous to formula (89) for addition?

94. $[21]$ Let $x = (x_7\dots x_1 x_0)_{256}$ and $t = (t_7\dots t_1 t_0)_{256}$ in (90). Can $t_j$ be nonzero when $x_j$ is nonzero? Can $t_j$ be zero when $x_j$ is zero?

95. $[22]$ What's a bitwise way to tell if all bytes of $x = (x_7\dots x_1 x_0)_{256}$ are distinct?

<!-- [Vol. 4A | Book Page 192 | PDF Page 209] -->
<a id="page-192"></a>

96. $[21]$ Explain (93), and find a similar formula that sets test flags $t_j \leftarrow 128[x_j \le y_j]$.

97. $[23]$ Leslie Lamport's paper in 1975 presented the following "problem taken from an actual compiler optimization algorithm": Given octabytes $x = (x_7\dots x_0)_{256}$ and $y = (y_7\dots y_0)_{256}$, compute $t = (t_7\dots t_0)_{256}$ and $z = (z_7\dots z_0)_{256}$ so that $t_j \ne 0$ if and only if $x_j \ne 0$, $x_j \ne \texttt{'*'}$, and $x_j \ne y_j$; and $z_j = (x_j = 0 \mathbin{?} y_j \mathbin{:} (x_j \ne \texttt{'*'} \land x_j \ne y_j \mathbin{?} \texttt{'*'} \mathbin{:} x_j))$.

98. $[20]$ Given $x = (x_7\dots x_0)_{256}$ and $y = (y_7\dots y_0)_{256}$, compute $z = (z_7\dots z_0)_{256}$ and $w = (w_7\dots w_0)_{256}$, where $z_j = \max(x_j, y_j)$ and $w_j = \min(x_j, y_j)$ for $0 \le j < 8$.

99. ► $[28]$ Find hexadecimal constants $a, b, c, d, e$ such that the six bitwise operations

$$y \leftarrow x \oplus a, \qquad t \leftarrow \bigl((((y \mathbin{\&} b) + c) \mid y) \oplus d\bigr) \mathbin{\&} e$$

will compute the flags $t = (f_7\dots f_1 f_0)_{256} \ll 7$ from any bytes $x = (x_7\dots x_1 x_0)_{256}$, where

$$\begin{aligned}
f_0 &= [x_0 = \texttt{'!'}], \ f_1 = [x_1 \ne \texttt{'*'}], \ f_2 = [x_2 < \texttt{'A'}], \ f_3 = [x_3 > \texttt{'z'}], \ f_4 = [x_4 \ge \texttt{'a'}], \\
f_5 &= [x_5 \in \{\texttt{'0'}, \texttt{'1'}, \dots, \texttt{'9'}\}], \ f_6 = [x_6 \le 168], \ f_7 = [x_7 \in \{\texttt{'<'}, \texttt{'='}, \texttt{'>'}, \texttt{'?'}\}].
\end{aligned}$$

100. $[25]$ Suppose $x = (x_{15}\dots x_1 x_0)_{16}$ and $y = (y_{15}\dots y_1 y_0)_{16}$ are *binary-coded decimal* numbers, where $0 \le x_j, y_j < 10$ for each $j$. Explain how to compute their sum $u = (u_{15}\dots u_1 u_0)_{16}$ and difference $v = (v_{15}\dots v_1 v_0)_{16}$, where $0 \le u_j, v_j < 10$ and

$$\begin{aligned}
(u_{15}\dots u_1 u_0)_{10} &= \bigl((x_{15}\dots x_1 x_0)_{10} + (y_{15}\dots y_1 y_0)_{10}\bigr) \bmod 10^{16}, \\
(v_{15}\dots v_1 v_0)_{10} &= \bigl((x_{15}\dots x_1 x_0)_{10} - (y_{15}\dots y_1 y_0)_{10}\bigr) \bmod 10^{16},
\end{aligned}$$

without bothering to do any radix conversion.

101. ► $[22]$ Two octabytes $x$ and $y$ contain amounts of time, represented in five fields that respectively signify days (3 bytes), hours (1 byte), minutes (1 byte), seconds (1 byte), and milliseconds (2 bytes). Can you add and subtract them quickly, without converting from this mixed-radix representation to binary and back again?

102. $[25]$ Discuss routines for the addition and subtraction of polynomials modulo $5$, when (a) $16$ 4-bit coefficients or (b) $21$ 3-bit coefficients are packed into a 64-bit word.

103. ► $[22]$ Sometimes it's convenient to represent small numbers in *unary* notation, so that $0, 1, 2, 3, \dots, k$ appear respectively as $(0)_2, (1)_2, (11)_2, (111)_2, \dots, 2^k - 1$ inside the computer. Then $\max$ and $\min$ are easily implemented as $\mid$ and $\mathbin{\&}$.

Suppose the bytes of $x = (x_7\dots x_0)_{256}$ are such unary numbers, while the bytes of $y = (y_7\dots y_0)_{256}$ are all either $0$ or $1$. Explain how to "add" $y$ to $x$ or "subtract" $y$ from $x$, giving $u = (u_7\dots u_0)_{256}$ and $v = (v_7\dots v_0)_{256}$ where

$$u_j = 2^{\min(8, \lg(x_j + 1) + y_j)} - 1 \qquad \text{and} \qquad v_j = 2^{\max(0, \lg(x_j + 1) - y_j)} - 1.$$

104. $[22]$ Use bitwise operations to check the validity of a date represented in "year-month-day" fields $(y, m, d)$ as in (22). You should compute a value $t$ that is zero if and only if $1900 < y < 2100$, $1 \le m \le 12$, and $1 \le d \le \textit{max\_day}(m)$, where month $m$ has at most $\textit{max\_day}(m)$ days. Can it be done in fewer than 20 operations?

105. $[30]$ Given $x = (x_7\dots x_0)_{256}$ and $y = (y_7\dots y_0)_{256}$, discuss bitwise operations that will *sort* the bytes into order, so that $x_0 \le y_0 \le \cdots \le x_7 \le y_7$ afterwards.

106. $[27]$ Explain the Fredman–Willard procedure (95). Also show that a simple modification of their method will compute $2^{\lambda x}$ without doing any left shifts.

107. ► $[22]$ Implement Algorithm B on `MMIX` when $d = 4$, and compare it with (56).

108. $[26]$ Adapt Algorithm B to cases where $n$ does not have the form $d \cdot 2^d$.


<!-- [Vol. 4A | Book Page 193 | PDF Page 210] -->
<a id="page-193"></a>

109. $[20]$ Evaluate $\rho x$ for $n$-bit numbers $x$ in $O(\log\log n)$ broadword steps.

110. ► $[30]$ Suppose $n = 2^{2^e}$ and $0 \le x < n$. Show how to compute $1 \ll x$ in $O(e)$ broadword steps, using only shift commands that shift by a constant amount. (Together with Algorithm B we can therefore extract the most significant bit of an $n$-bit number in $O(\log\log n)$ such steps.)

111. $[23]$ Explain the $01^r$ pattern recognizer, (98).

112. $[46]$ Can all occurrences of the pattern $1^r 0$ be identified in $O(1)$ broadword steps?

113. $[23]$ A *strong broadword chain* is a broadword chain of a specified width $n$ that is also a 2-adic chain, for all $n$-bit choices of $x_0$. For example, the 2-bit broadword chain $(x_0, x_1)$ with $x_1 = x_0 + 1$ is not strong because $x_0 = (11)_2$ makes $x_1 = (00)_2$. But $(x_0, x_1, \dots, x_4)$ is a strong broadword chain that computes $(x_0 + 1) \bmod 4$ for all $0 \le x_0 < 4$ if we set $x_1 = x_0 \oplus 1$, $x_2 = x_0 \mathbin{\&} 1$, $x_3 = x_2 \ll 1$, and $x_4 = x_1 \oplus x_3$.

Given a broadword chain $(x_0, x_1, \dots, x_r)$ of width $n$, construct a strong broadword chain $(x'_0, x'_1, \dots, x'_{r'})$ of the same width, such that $r' = O(r)$ and $(x_0, x_1, \dots, x_r)$ is a subsequence of $(x'_0, x'_1, \dots, x'_{r'})$.

114. $[16]$ Suppose $(x_0, x_1, \dots, x_r)$ is a strong broadword chain of width $n$ that computes the value $f(x) = x_r$ whenever an $n$-bit number $x = x_0$ is given. Construct a broadword chain $(X_0, X_1, \dots, X_r)$ of width $mn$ that computes $X_r = \bigl(f(\xi_1)\dots f(\xi_m)\bigr)_{2^n}$ for any given $mn$-bit value $X_0 = (\xi_1\dots \xi_m)_{2^n}$, where $0 \le \xi_1, \dots, \xi_m < 2^n$.

115. ► $[24]$ Given a 2-adic integer $x = (\dots x_2 x_1 x_0)_2$, we might want to compute $y = (\dots y_2 y_1 y_0)_2 = f(x)$ from $x$ by zeroing out all blocks of consecutive $1$s that (a) are not immediately followed by two $0$s; or (b) are followed by an odd number of $0$s before the next block of $1$s begins; or (c) contain an odd number of $1$s. For example, if $x$ is $(\dots 01110111001101000110)_2$ then $y$ is (a) $(\dots 00000111000001000110)_2$; (b) $(\dots 00000111000000000110)_2$; (c) $(\dots 00000000001100000110)_2$. (Infinitely many $0$s are assumed to appear at the right of $x_0$. Thus, in case (a) we have

$$y_j = x_j \land \bigl((\bar{x}_{j-1} \land \bar{x}_{j-2}) \lor (x_{j-1} \land \bar{x}_{j-2} \land \bar{x}_{j-3}) \lor (x_{j-1} \land x_{j-2} \land \bar{x}_{j-3} \land \bar{x}_{j-4}) \lor \cdots\bigr)$$

for all $j$, where $x_k = 0$ for $k < 0$.) Find 2-adic chains for $y$ in each case.

116. $[HM30]$ Suppose $x = (\dots x_2 x_1 x_0)_2$ and $y = (\dots y_2 y_1 y_0)_2 = f(x)$, where $y$ is computable by a 2-adic chain having no shift operations. Let $L$ be the set of all binary strings such that $y_j = [x_j\dots x_1 x_0 \in L]$, and assume that all constants used in the chain are rational 2-adic numbers. Prove that $L$ is a regular language. What languages $L$ correspond to the functions in exercise 115(a) and 115(b)?

117. $[HM46]$ Continuing exercise 116, is there any simple way to characterize the regular languages $L$ that arise in shift-free 2-adic chains? (The language $L = 0^*(10^*10^*)^*$ does not seem to correspond to any such chain.)

118. $[30]$ According to Lemma A, we cannot compute the function $x \gg 1$ for all $n$-bit numbers $x$ by using only additions, subtractions, and bitwise Boolean operations (no shifts or branches). Show, however, that $O(n)$ such operations are necessary and sufficient if we include also the "monus" operator $y \mathbin{\dot{-}} z$ in our repertoire.

119. $[20]$ Evaluate the function $f_{py}(x)$ in (102) with four broadword steps.

120. ► $[M25]$ There are $2^{n 2^{mn}}$ functions that take $n$-bit numbers $(x_1, \dots, x_m)$ into an $n$-bit number $f(x_1, \dots, x_m)$. How many of them can be implemented with addition, subtraction, multiplication, and nonshift bitwise Boolean operations (modulo $2^n$)?

<!-- [Vol. 4A | Book Page 194 | PDF Page 211] -->
<a id="page-194"></a>

121. ► $[M25]$ By exercise 3.1–6, a function from $[0\,..\,2^n)$ into itself is eventually periodic.
   - a) Prove that if $f$ is any $n$-bit broadword function that can be implemented without shift instructions, the lengths of its periods are always powers of $2$.
   - b) However, for every $p$ between $1$ and $n$, there's an $n$-bit broadword chain of length $3$ that has a period of length $p$.

122. $[M22]$ Complete the proof of Lemma B.

123. $[M23]$ Let $a_q$ be the constant $1 + 2^q + 2^{2q} + \cdots + 2^{(q-1)q} = (2^{q^2} - 1)/(2^q - 1)$. Using (104), show that there are infinitely many $q$ such that the operation of multiplying by $a_q$, modulo $2^{q^2}$, requires $\Omega(\log q)$ steps in any $n$-bit broadword chain with $n \ge q^2$.

124. $[M38]$ Complete the proof of Theorem $\text{R}'$ by defining an $n$-bit broadword chain $(x_0, x_1, \dots, x_f)$ and sets $(U_0, U_1, \dots, U_f)$ such that, for $0 \le t \le f$, all inputs $x \in U_t$ lead to an essentially similar state $Q(x, t)$, in the following sense: (i) The current instruction in $Q(x, t)$ does not depend on $x$. (ii) If register $r_j$ has a known value in $Q(x, t)$, it holds $x_{j'}$ for some definite index $j' \le t$. (iii) If memory location $M[z]$ has been changed, it holds $x_{z''}$ for some definite index $z'' \le t$. (The values of $j'$ and $z''$ depend on $j$, $z$, and $t$, but not on $x$.) Furthermore $|U_t| \ge n / 2^{2^t - 1}$, and the program cannot guarantee that $r_1 = \rho x$ when $t < f$. *Hint:* Lemma B implies that a limited number of shift amounts and memory addresses need to be considered when $t$ is small.

125. $[M33]$ Prove Theorem $\text{P}'$. *Hint:* Lemma B remains true if we replace '$= 0$' by '$= \alpha_s$' in (103), for any values $\alpha_s$.

126. $[M46]$ Does the operation of extracting the most significant bit, $2^{\lambda x}$, require $\Omega(\log\log n)$ steps in an $n$-bit basic RAM? (See exercise 110.)

127. $[HM40]$ Prove that at least $\Omega(\log n / \log\log n)$ broadword steps are needed to compute the parity function, $(\nu x) \bmod 2$, using the theory of circuit complexity. [*Hint:* Every broadword operation is in complexity class $\text{AC}_0$.]

128. $[M46]$ Can $(\nu x) \bmod 2$ be computed in $O(\log n / \log\log n)$ broadword steps?

129. $[M46]$ Does sideways addition require $\Omega(\log n)$ broadword steps?

130. $[M46]$ Is there an $n$-bit constant $a$ such that the function $(a \ll x) \bmod 2^n$ requires $\Omega(\log n)$ $n$-bit broadword steps?

131. ► $[23]$ Write an `MMIX` program for Algorithm R when the graph is represented by arc lists. Vertex nodes have at least two fields, called `LINK` and `ARCS`, and arc nodes have `TIP` and `NEXT` fields, as explained in Section 7. Initially all `LINK` fields are zero, except in the given set of vertices $Q$, which is represented as a circular list. Your program should change that circular list so that it represents the set $R$ of all reachable vertices.

132. ► $[M27]$ A *clique* in a graph is a set of mutually adjacent vertices; a clique is *maximal* if it's not contained in any other. The purpose of this exercise is to discuss an algorithm due to J. K. M. Moody and J. Hollis, which provides a convenient way to find every maximal clique of a not-too-large graph, using bitwise operations.

Suppose $G$ is a graph with $n$ vertices $V = \{0, 1, \dots, n - 1\}$. Let $\rho_v = \sum\{\,2^u \mid u \text{ --- } v \text{ or } u = v\,\}$ be row $v$ of $G$'s reflexive adjacency matrix, and let $\delta_v = \sum\{\,2^u \mid u \ne v\,\} = 2^n - 1 - 2^v$. Every subset $U \subseteq V$ is representable as an $n$-bit integer $\sigma(U) = \sum_{u \in U} 2^u$; for example, $\delta_v = \sigma(V \setminus v)$. We also define the bitwise intersection

$$\tau(U) \;=\; \operatorname*{\&}_{0 \le u < n} (u \in U \mathbin{?} \rho_u \mathbin{:} \delta_u).$$

For example, if $n = 5$ we have $\tau(\{0, 2\}) = \rho_0 \mathbin{\&} \delta_1 \mathbin{\&} \rho_2 \mathbin{\&} \delta_3 \mathbin{\&} \delta_4$.

<!-- [Vol. 4A | Book Page 195 | PDF Page 212] -->
<a id="page-195"></a>

   - a) Prove that $U$ is a clique if and only if $\tau(U) = \sigma(U)$.
   - b) Show that if $\tau(U) = \sigma(T)$ then $T$ is a clique.
   - c) For $1 \le k \le n$, consider the $2^k$ bitwise intersections

$$C_k \;=\; \Bigl\{\, \operatorname*{\&}_{0 \le u < k} (u \in U \mathbin{?} \rho_u \mathbin{:} \delta_u) \;\Big|\; U \subseteq \{0, 1, \dots, k - 1\} \,\Bigr\},$$

and let $C_k^+$ be the maximal elements of $C_k$. Prove that $U$ is a maximal clique if and only if $\sigma(U) \in C_n^+$.
   - d) Explain how to compute $C_k^+$ from $C_{k-1}^+$, starting with $C_0^+ = \{2^n - 1\}$.

133. ► $[20]$ Given a graph $G$, how can the algorithm of exercise 132 be used to find (a) all maximal independent sets of vertices? (b) all minimal vertex covers (sets that hit every edge)?

134. $[15]$ Nine classes of mappings for ternary values appear in (119), (123), and (124). To which class does the representation (128) belong, if $a = 0$, $b = *$, $c = 1$?

135. $[22]$ Łukasiewicz included a few operations besides (127) in his three-valued logic: $\lnot x$ (negation) interchanges $0$ with $1$ but leaves $*$ unchanged; $\diamond x$ (possibility) is defined as $\lnot x \Rightarrow x$; $\boxdot x$ (necessity) is defined as $\lnot\diamond\lnot x$; and $x \Leftrightarrow y$ (equivalence) is defined as $(x \Rightarrow y) \land (y \Rightarrow x)$. Explain how to perform these operations using representation (128).

136. $[29]$ Suggest two-bit encodings for binary operations on the set $\{a, b, c\}$ that are defined by the following "multiplication tables":

$$\text{(a)} \ \begin{pmatrix} a & b & c \\ b & c & c \\ c & c & c \end{pmatrix}; \qquad \text{(b)} \ \begin{pmatrix} a & c & b \\ c & b & a \\ b & a & c \end{pmatrix}; \qquad \text{(c)} \ \begin{pmatrix} a & b & a \\ a & a & c \\ a & b & c \end{pmatrix}.$$

137. $[21]$ Show that the operation in exercise 136(c) is simpler with packed vectors like (131) than with the unpacked form (130).

138. $[24]$ Find an example of three-state-to-two-bit encoding where class $\text{V}_a$ is best.

139. $[25]$ If $x$ and $y$ are signed bits $0$, $+1$, or $-1$, what 2-bit encoding is good for calculating their sum $(z_1 z_2)_3 = x + y$, where $z_1$ and $z_2$ are also required to be signed bits? (This is a "half adder" for balanced ternary numbers.)

140. $[27]$ Design an economical *full adder* for balanced ternary numbers: Show how to compute signed bits $u$ and $v$ such that $3u + v = x + y + z$ when $x, y, z \in \{0, +1, -1\}$.

141. ► $[30]$ The *Ulam numbers* $\langle U_1, U_2, \dots \rangle = \langle 1, 2, 3, 4, 6, 8, 11, 13, 16, 18, 26, \dots \rangle$ are defined for $n \ge 3$ by letting $U_n$ be the smallest integer $> U_{n-1}$ that has a *unique* representation $U_n = U_j + U_k$ for $0 < j < k < n$. Show that a million Ulam numbers can be computed rapidly with the help of bitwise techniques.

142. ► $[33]$ A subcube such as ${*}10{*}1{*}01$ can be represented by asterisk codes $10010100$ and bit codes $01001001$, as in (85); but many other encodings are also possible. What representation scheme for subcubes works best, for finding prime implicants by the consensus-based algorithm of exercise 7.1.1–31?

143. $[20]$ Let $x$ be a 64-bit number that represents an $8 \times 8$ chessboard, with a $1$ bit in every position where a knight is present. Find a formula for the 64-bit number $f(x)$ that has a $1$ in every position reachable in one move by a knight of $x$. For example, the white knights at the start of a game correspond to $x = \texttt{\#42}$; then $f(x) = \texttt{\#a51800}$.

144. $[16]$ What node is the sibling of node $j$ in a sideways heap? (See (134).)

145. $[17]$ Interpret (137) when $h$ is *less* than the height of $j$.

<!-- [Vol. 4A | Book Page 196 | PDF Page 213] -->
<a id="page-196"></a>

146. ► $[M20]$ Prove Eq. (138), which relates the $\rho$ and $\lambda$ functions.

147. ► $[M20]$ What values of $\pi v$, $\beta v$, $\alpha v$, and $\tau j$ occur in Algorithm V when the forest is
   - a) the empty digraph with vertices $\{v_1, \dots, v_n\}$ and no arcs?
   - b) the oriented path $v_n \longrightarrow \cdots \longrightarrow v_2 \longrightarrow v_1$?

148. $[M21]$ When preprocessing for Algorithm V, is it possible to have $\beta x_3 \longrightarrow^* \beta y_2 \longrightarrow^* \beta x_2 \longrightarrow^* \beta y_1 \longrightarrow^* \beta x_1$ in $S$ when $x_3 \longrightarrow x_2 \longrightarrow x_1 \longrightarrow \Lambda$ and $y_2 \longrightarrow y_1 \longrightarrow \Lambda$ in the forest? (If so, two different trees are "entangled" in $S$.)

149. ► $[23]$ Design a preprocessing procedure for Algorithm V.

150. ► $[25]$ Given an array of elements $A_1, \dots, A_n$, the *range minimum query* problem is to determine $k(i, j)$ such that $A_{k(i,j)} = \min(A_i, \dots, A_j)$ for any given indices $i$ and $j$ with $1 \le i \le j \le n$. Prove that Algorithm V will solve this problem, after $O(n)$ steps of preprocessing on the array $A$ have prepared the necessary tables $(\pi, \beta, \alpha, \tau)$. *Hint:* Consider the binary search tree constructed from the sequence of keys $(p(1), p(2), \dots, p(n))$, where $p$ is a permutation of $\{1, 2, \dots, n\}$ such that $A_{p(1)} \le A_{p(2)} \le \cdots \le A_{p(n)}$.

151. $[22]$ Conversely, show that any algorithm for range minimum queries can be used to find nearest common ancestors, with essentially the same efficiency.

152. $[M21]$ Prove that Algorithm V is correct.

153. ► $[M20]$ The pointers in a navigation pile like (144) can be packed into a binary string such as

![Exercise 153 navigation pile binary string](../../assets/vol4a/fig_p196_ex153_nav_pile.png)

At what bit position (from the left) does the pointer for node $j$ end?

154. $[20]$ The gray lines in Fig. 14 show how each pentagon is composed of ten triangles. What decomposition of the hyperbolic plane is defined by those gray lines alone, without the black pentagon edges?

155. ► $[M21]$ Prove that $(x\phi) \bmod 1 = (\alpha 0)_{1/\phi}$ when $\alpha$ is the negaFibonacci code for $x$.

156. $[21]$ Design algorithms (a) to convert a given integer $x$ to its negaFibonacci code $\alpha$, and (b) to convert a given negaFibonacci code $\alpha$ to $x = N(\alpha)$.

157. $[M21]$ Explain the recursion (148) for negaFibonacci predecessor and successor.

158. $[M26]$ Let $\alpha = a_n\dots a_1$ be the binary code for $F(\alpha 0) = a_n F_{n+1} + \cdots + a_1 F_2$ in the standard Fibonacci number system (146). Develop methods analogous to (148) and (149) for incrementing and decrementing such codewords.

159. $[M34]$ Exercise 7 shows that it's easy to convert between the negabinary and binary number systems. Discuss conversion between negaFibonacci codewords and the ordinary Fibonacci codes in exercise 158.

160. $[M29]$ Prove that (150) and (151) yield consistent code labels for the pentagrid.

161. $[20]$ The cells of a chessboard can be colored black and white, so that neighboring cells have different colors. Does the pentagrid also have this property?

162. ► $[HM37]$ Explain how to draw the pentagrid, Fig. 14. What circles are present?

163. $[HM41]$ Devise a way to navigate through the triangles in the tiling of Fig. 18.

164. $[23]$ The original definition of custerization in 1957 was not (157) but

$$\operatorname{custer}'(X) = X \mathbin{\&} {\sim}(X_{\text{NW}} \mathbin{\&} X_{\text{N}} \mathbin{\&} X_{\text{NE}} \mathbin{\&} X_{\text{W}} \mathbin{\&} X_{\text{E}} \mathbin{\&} X_{\text{SW}} \mathbin{\&} X_{\text{S}} \mathbin{\&} X_{\text{SE}}).$$

Why is (157) preferable?

<!-- [Vol. 4A | Book Page 197 | PDF Page 214] -->
<a id="page-197"></a>

165. $[21]$ (R. A. Kirsch.) Discuss the computation of the $3 \times 3$ cellular automaton with

$$X^{(t+1)} = \operatorname{custer}(\overline{X}^{(t)}) = {\sim}X^{(t)} \mathbin{\&} (X_{\text{N}}^{(t)} \mid X_{\text{W}}^{(t)} \mid X_{\text{E}}^{(t)} \mid X_{\text{S}}^{(t)}).$$

166. $[M23]$ Let $f(M, N)$ be the maximum number of black pixels in an $M \times N$ bitmap $X$ for which $X = \operatorname{custer}(X)$. Prove that $f(M, N) = \frac{4}{5}MN + O(M + N)$.

167. $[24]$ (*Life.*) If the bitmap $X$ represents an array of cells that are either dead ($0$) or alive ($1$), the Boolean function

$$f(x_{\text{NW}}, \dots, x, \dots, x_{\text{SE}}) = \bigl[2 < x_{\text{NW}} + x_{\text{N}} + x_{\text{NE}} + x_{\text{W}} + \tfrac{1}{2}x + x_{\text{E}} + x_{\text{SW}} + x_{\text{S}} + x_{\text{SE}} < 4\bigr]$$

can lead to astonishing life histories when it governs a cellular automaton as in (158).
   - a) Find a way to evaluate $f$ with a Boolean chain of 26 steps or less.
   - b) Let $X_j^{(t)}$ denote row $j$ of $X$ at time $t$. Show that $X_j^{(t+1)}$ can be evaluated in at most 23 broadword steps, as a function of the three rows $X_{j-1}^{(t)}$, $X_j^{(t)}$, and $X_{j+1}^{(t)}$.

168. ► $[23]$ To keep an image finite, we might insist that a $3 \times 3$ cellular automaton treats a $M \times N$ bitmap as a *torus*, wrapping around seamlessly between top and bottom and between left and right. The task of simulating its actions efficiently with bitwise operations is somewhat tricky: We want to minimize references to memory, yet each new pixel value depends on old values that lie on all sides. Furthermore the shifting of bits between neighboring words tends to be awkward, taxing the capacity of a register.

Show that such difficulties can be surmounted by maintaining an array of $n$-bit words $A_{jk}$ for $0 \le j \le M$ and $0 \le k \le N' = \lceil N/(n - 2) \rceil$. If $j \ne M$ and $k \ne 0$, word $A_{jk}$ should contain the pixels of row $j$ and columns $(k - 1)(n - 2)$ through $k(n - 2) + 1$, inclusive; the other words $A_{Mk}$ and $A_{j0}$ provide auxiliary buffer space. (Notice that some bits of the raster appear twice.)

169. $[22]$ Continuing the previous two exercises, what happens to the Cheshire cat of Fig. 17(a) when it is subjected to the vicissitudes of Life, in a $26 \times 31$ torus?

170. ► $[21]$ What result does the Guo–Hall thinning automaton produce when given a solid black rectangle of $M$ rows and $N$ columns? How long does it take?

171. $[24]$ Find a Boolean chain of length $\le 25$ to evaluate the local thinning function $g(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$ of (159), with or without the extra cases in (160).

172. $[M29]$ Prove or disprove: If a pattern contains three black pixels that are king-neighbors of each other, the Guo–Hall procedure extended by (160) will reduce it, unless none of those pixels can be removed without destroying the connectivity.

173. ► $[M30]$ Raster images often need to be cleaned up if they contain noisy data. For example, accidental specks of black or white may well spoil the results when a thinning algorithm is used for optical character recognition.

Say that a bitmap $X$ is *closed* if every white pixel is part of a $2 \times 2$ square of white pixels, and *open* if every black pixel is part of a $2 \times 2$ square of black pixels. Let

$$X^D = \operatorname*{\&}\{\,Y \mid Y \supseteq X \text{ and } Y \text{ is closed}\,\}; \qquad X^L = \operatorname*{\mathbf{|}}\{\,Y \mid Y \subseteq X \text{ and } Y \text{ is open}\,\}.$$

A bitmap is called *clean* if it equals $X^{DL}$ for some $X$. We might, for example, have

![Exercise 173 clean bitmaps](../../assets/vol4a/fig_p197_ex173_clean.png)

In general $X^D$ is "darker" than $X$, while $X^L$ is "lighter": $X^D \supseteq X \supseteq X^L$.
   - a) Prove that $(X^{DL})^{DL} = X^{DL}$. *Hint:* $X \subseteq Y$ implies $X^D \subseteq Y^D$ and $X^L \subseteq Y^L$.
   - b) Show that $X^D$ can be computed with one step of a $3 \times 3$ cellular automaton.

<!-- [Vol. 4A | Book Page 198 | PDF Page 215] -->
<a id="page-198"></a>

174. $[M46]$ (M. Minsky and S. Papert.) Is there a three-dimensional shrinking algorithm that preserves connectivity, analogous to (161)?

175. $[15]$ How many *rookwise* connected black components does the Cheshire cat have?

176. $[M24]$ Let $G$ be the graph whose vertices are the black pixels of a given bitmap $X$, with $u \text{ --- } v$ when $u$ and $v$ are a king move apart. Let $G'$ be the corresponding graph after the shrinking transformation (161) has been applied. The purpose of this exercise is to show that the number of connected components of $G'$ is the number of components of $G$ minus the number of isolated vertices of $G$.

Let $N_{(i,j)} = \{(i, j), (i - 1, j), (i - 1, j + 1), (i, j + 1)\}$ be pixel $(i, j)$ together with its north and/or east neighbors. For each $v \in G$ let $S(v) = \{v' \in G' \mid v' \in N_v\}$.
   - a) Prove that $S(v)$ is empty if and only if $v$ is isolated in $G$.
   - b) If $u \text{ --- } v$ in $G$, $u' \in S(u)$, and $v' \in S(v)$, prove that $u' \text{ ---}^* v'$ in $G'$.
   - c) For each $v' \in G'$ let $S'(v') = \{v \in G \mid v' \in N_v\}$. Is $S'(v')$ always nonempty?
   - d) If $u' \text{ --- } v'$ in $G'$, $u \in S'(u')$, and $v \in S'(v')$, prove that $u \text{ ---}^* v$ in $G$.
   - e) Hence there's a one-to-one correspondence between the nontrivial components of $G$ and the components of $G'$.

177. $[M22]$ Continuing exercise 176, prove an analogous result for the white pixels.

178. $[20]$ If $X$ is an $M \times N$ bitmap, let $X^*$ be the $M \times (2N + 1)$ bitmap $X \ddagger \bigl(X \mid (X \ll 1)\bigr)$. Show that the kingwise connected components of $X^*$ are also rookwise connected, and that bitmap $X^*$ has the same "surroundedness tree" (162) as $X$.

![Exercise 178 stretched Cheshire cat](../../assets/vol4a/fig_p198_ex178_stretched_cat.png)

179. ► $[34]$ Design an algorithm that constructs the surroundedness tree of a given $M \times N$ bitmap, scanning the image one row at a time as discussed in the text. (See (162) and (163).)

180. ► $[M24]$ Digitize the hyperbola $y^2 = x^2 + 13$ by hand, for $0 < y \le 7$.

181. $[HM20]$ Explain how to subdivide a general conic (168) with rational coefficients into monotonic parts so that Algorithm T applies.

182. $[M31]$ Why does the three-register method (Algorithm T) digitize correctly?

183. ► $[M29]$ (G. Rote.) Explain why Algorithm T might fail if condition (v) is false.

184. ► $[M22]$ Find a quadratic form $Q'(x, y)$ so that, when Algorithm T is applied to $(x', y')$, $(x, y)$, and $Q'$, it produces exactly the same edges as it does from $(x, y)$, $(x', y')$, and $Q$, but in the reverse order.

185. ► $[22]$ Design an algorithm that properly digitizes a straight line from $(\xi, \eta)$ to $(\xi', \eta')$, when $\xi$, $\eta$, $\xi'$, and $\eta'$ are rational numbers, by simplifying Algorithm T.

186. $[HM22]$ Given three complex numbers $(z_0, z_1, z_2)$, consider the curve traced out by

$$B(t) \;=\; (1 - t)^2 z_0 + 2(1 - t)t z_1 + t^2 z_2, \qquad \text{for } 0 \le t \le 1.$$

   - a) What is the approximate behavior of $B(t)$ when $t$ is near $0$ or $1$?
   - b) Let $S(z_0, z_1, z_2) = \{B(t) \mid 0 \le t \le 1\}$. Prove that all points of $S(z_0, z_1, z_2)$ lie on or inside the triangle whose vertices are $z_0, z_1,$ and $z_2$.
   - c) True or false? $S(w + \zeta z_0, w + \zeta z_1, w + \zeta z_2) = w + \zeta S(z_0, z_1, z_2)$.
   - d) Prove that $S(z_0, z_1, z_2)$ is part of a straight line if and only if $z_0, z_1,$ and $z_2$ are collinear; otherwise it is part of a parabola.

<!-- [Vol. 4A | Book Page 199 | PDF Page 216] -->
<a id="page-199"></a>

   - e) Prove that if $0 \le \theta \le 1$, we have the recurrence

$$S(z_0, z_1, z_2) \;=\; S\bigl(z_0, (1 - \theta)z_0 + \theta z_1, B(\theta)\bigr) \cup S\bigl(B(\theta), (1 - \theta)z_1 + \theta z_2, z_2\bigr).$$

187. $[M29]$ Continuing exercise 186, show how to digitize $S(z_0, z_1, z_2)$ using the three-register method (Algorithm T). For best results, the digitizations of $S(z_2, z_1, z_0)$ and $S(z_0, z_1, z_2)$ should produce the same edges, but in reverse order.

188. ► $[25]$ Bitmap images can often be viewed conveniently using pixels that are *shades of gray* instead of just black or white. Such gray levels typically are 8-bit values that range from $0$ (black) to $255$ (white); notice that the black/white convention is traditionally *reversed* with respect to the 1-bit case. An $m \times n$ bitmap whose resolution is 600 dots per inch corresponds nicely to the $(m/8) \times (n/8)$ grayscale image with 75 pixels per inch that is obtained by mapping each $8 \times 8$ subarray of 1-bit pixels into the gray level $\lfloor 255(1 - k/64)^{1/\gamma} + \frac{1}{2} \rfloor$, where $\gamma = 1.3$ and $k$ is the number of $1$s in the subarray.

Write an `MMIX` routine that converts a given $m \times n$ array `BITMAP` into the corresponding $(m/8) \times (n/8)$ image `GRAYMAP`, assuming that $m = 8m'$ and $n = 64n'$.

189. $[25]$ Given a $64 \times 64$ bitmap, what's a good way (a) to transpose it, or (b) to rotate it by $90^\circ$, using operations on 64-bit numbers?

190. $[23]$ A *parity pattern* of length $m$ and width $n$ is an $m \times n$ matrix of $0$s and $1$s with the property that each element is the sum of its rook-neighbors, $\bmod 2$. For example,

$$\begin{matrix} 1 & 1 \\ 0 & 0 \\ 1 & 1 \end{matrix}, \qquad \begin{matrix} 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 1 \\ 0 & 1 & 0 & 1 \end{matrix}, \qquad \begin{matrix} 0 & 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 & 1 \\ 0 & 1 & 0 & 1 & 0 \end{matrix}, \qquad \begin{matrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{matrix}, \qquad \text{and} \qquad \begin{matrix} 0 & 1 & 1 & 1 & 0 \\ 1 & 0 & 1 & 0 & 1 \\ 1 & 1 & 0 & 1 & 1 \\ 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 \end{matrix}$$

are parity patterns of sizes $3 \times 2$, $4 \times 4$, $3 \times 5$, $5 \times 3$, and $5 \times 5$.
   - a) If the binary vectors $\alpha_1, \alpha_2, \dots, \alpha_m$ are the rows of a parity pattern, show that $\alpha_2, \dots, \alpha_m$ can all be computed from the top row $\alpha_1$ by using bitwise operations. Thus at most one $m \times n$ parity pattern can begin with any given bit vector.
   - b) True or false: The sum ($\bmod 2$) of two $m \times n$ parity patterns is a parity pattern.
   - c) A parity pattern is called *perfect* if it contains no all-zero row or column. For example, three of the matrices above are perfect, but the $3 \times 2$ and $3 \times 5$ examples are not. Show that every $m \times n$ parity pattern contains a perfect parity pattern as a submatrix. Furthermore, all such submatrices have the same size, $m' \times n'$, where $m' + 1$ is a divisor of $m + 1$ and $n' + 1$ is a divisor of $n + 1$.
   - d) There's a perfect parity pattern whose first row is $0011$, but there is no such pattern beginning with $01010$. Is there a simple way to decide whether a given binary vector is the top row of a perfect parity pattern?
   - e) Prove that there's a unique perfect parity pattern that begins with $1\overbrace{0\dots 0}^{n-1}$.

191. $[M30]$ A *wraparound parity pattern* is analogous to the parity patterns of exercise 190, except that the leftmost and rightmost elements of each row are also neighbors.
   - a) Find a simple relation between the parity pattern of width $n$ that begins with $\alpha$ and the wraparound parity pattern of width $2n + 2$ that begins with $0\alpha 0\alpha^R$.
   - b) The Fibonacci polynomials $F_j(x)$ are defined by the recurrence

$$F_0(x) = 0, \qquad F_1(x) = 1, \qquad \text{and} \qquad F_{j+1}(x) = x F_j(x) + F_{j-1}(x) \quad \text{for } j \ge 1.$$

Show that there's a simple relation between the wraparound parity patterns that begin with $10\dots 0$ ($N - 1$ zeros) and the Fibonacci polynomials modulo $x^N + 1$. *Hint:* Consider $F_j(x^{-1} + 1 + x)$, and do arithmetic $\bmod 2$ as well as $\bmod (x^N + 1)$.

<!-- [Vol. 4A | Book Page 200 | PDF Page 217] -->
<a id="page-200"></a>

   - c) If $\alpha$ is the binary string $a_1\dots a_n$, let $f_\alpha(x) = a_1 x + \cdots + a_n x^n$. Show that

$$f_{(\alpha_j 0 \alpha_j^R)}(x) \;=\; \bigl(f_\alpha(x) + f_\alpha(x^{-1})\bigr) F_j(x^{-1} + 1 + x) \bmod (x^N + 1) \text{ and } \bmod 2,$$

when $N = 2n + 2$ and $\alpha_j$ is row $j$ of a width-$n$ parity pattern that begins with $\alpha$.
   - d) Consequently we can compute $\alpha_j$ from $\alpha$ in only $O(n^2 \log j)$ steps. *Hints:* See exercise 4.6.3–26; and use the identity $F_{m+n}(x) = F_m(x) F_{n+1}(x) + F_{m-1}(x) F_n(x)$, which generalizes Eq. 1.2.8–(6).

192. $[HM38]$ The shortest parity pattern that begins with a given string can be quite long; for example, it turns out that the perfect pattern of width $120$ whose first row is $10\dots 0$ has length $36{,}028{,}797{,}018{,}963{,}966$(!). The purpose of this exercise is to consider how to calculate the interesting function

$$c(q) = 1 + \max\{\,m \mid \text{there exists a perfect parity pattern of length } m \text{ and width } q - 1\,\},$$

whose initial values $(1, 3, 4, 6, 5, 24, 9, 12, 28)$ for $1 \le q \le 9$ are easy to compute by hand.
   - a) Characterize $c(q)$ algebraically, using the Fibonacci polynomials of exercise 191.
   - b) Explain how to calculate $c(q)$ if we know a number $M$ such that $c(q)$ divides $M$, and if we also know the prime factors of $M$.
   - c) Prove that $c(2^e) = 3 \cdot 2^{e-1}$ when $e > 0$. *Hint:* $F_{2^e}(y)$ has a simple form, $\bmod 2$.
   - d) Prove that when $q$ is odd and not a multiple of $3$, $c(q)$ is a divisor of $2^{2e} - 1$, where $e$ is the order of $2$ modulo $q$. *Hint:* $F_{2^e - 1}(y)$ has a simple form, $\bmod 2$.
   - e) What happens when $q$ is an odd multiple of $3$?
   - f) Finally, explain how to handle the case when $q$ is even.

193. ► $[M21]$ If a perfect $m \times n$ parity pattern exists, when $m$ and $n$ are odd, show that there's also a perfect $(2m + 1) \times (2n + 1)$ parity pattern. (Intricate fractals arise when this observation is applied repeatedly; for example, the $5 \times 5$ pattern in exercise 190 leads to Fig. 20.)

194. $[M24]$ Find all $n \le 383$ for which there exists a perfect $n \times n$ parity pattern with 8-fold symmetry, such as the example in Fig. 20. *Hint:* The diagonal elements of all such patterns must be zero.

![Fig. 20. A perfect 383x383 parity pattern.](../../assets/vol4a/fig20_parity_pattern.png)

195. ► $[HM25]$ Let $A$ be a binary matrix having rows $\alpha_1, \dots, \alpha_m$ of length $n$. Explain how to use bitwise operations to compute the rank $m - r$ of $A$ over the binary field $\{0, 1\}$, and to find linearly independent binary vectors $\theta_1, \dots, \theta_r$ of length $m$ such that $\theta_j A = 0\dots 0$ for $1 \le j \le r$. *Hint:* See the "triangularization" algorithm for null spaces, Algorithm 4.6.2N.

196. $[21]$ (K. Thompson, 1992.) Integers in the range $0 \le x < 2^{31}$ can be encoded as a string of up to six bytes $\alpha(x) = \alpha_1\dots \alpha_l$ in the following way: If $x < 2^7$, set $l \leftarrow 1$ and $\alpha_1 \leftarrow x$. Otherwise let $x = (x_5\dots x_1 x_0)_{64}$; set $l \leftarrow \lceil (\lambda x)/5 \rceil$, $\alpha_1 \leftarrow 2^8 - 2^{8-l} + x_{l-1}$, and $\alpha_j = 2^7 + x_{l-j}$ for $2 \le j \le l$. Notice that $\alpha(x)$ contains a zero byte if and only if $x = 0$.
   - a) What are the encodings of `#a`, `#3a3`, `#7b97`, and `#1d141`?
   - b) If $x \le x'$, prove that $\alpha(x) \le \alpha(x')$ in lexicographic order.
   - c) Suppose a sequence of values $x^{(1)}x^{(2)}\dots x^{(n)}$ has been encoded as a byte string $\alpha(x^{(1)})\alpha(x^{(2)})\dots \alpha(x^{(n)})$, and let $\alpha_k$ be the $k$th byte in that string. Show that it's easy to determine the value $x^{(i)}$ from which $\alpha_k$ came, by looking at a few of the neighboring bytes if necessary.

<!-- [Vol. 4A | Book Page 201 | PDF Page 218] -->
<a id="page-201"></a>

197. $[22]$ The Universal Character Set (UCS), also known as Unicode, is a standard mapping of characters to integer codepoints $x$ in the range $0 \le x < 2^{20} + 2^{16}$. An encoding called UTF-16 represents such integers as one or two wydes $\beta(x) = \beta_1$ or $\beta(x) = \beta_1\beta_2$, in the following way: If $x < 2^{16}$ then $\beta(x) = x$; otherwise

$$\beta_1 = \texttt{\#d800} + \lfloor y/2^{10} \rfloor \text{ and } \beta_2 = \texttt{\#dc00} + (y \bmod 2^{10}), \text{ where } y = x - 2^{16}.$$

Answer questions (a), (b), and (c) of exercise 196 for this encoding.

198. ► $[21]$ Unicode characters are often represented as strings of bytes using a scheme called UTF-8, which is the encoding of exercise 196 restricted to integers in the range $0 \le x < 2^{20} + 2^{16}$. Notice that UTF-8 efficiently preserves the standard ASCII character set (the codepoints with $x < 2^7$), and that it is quite different from UTF-16.

Let $\alpha_1$ be the first byte of a UTF-8 string $\alpha(x)$. Show that there are reasonably small integer constants $a$, $b$, and $c$ such that only four bitwise operations

$$\bigl(a \gg ((\alpha_1 \gg b) \mathbin{\&} c)\bigr) \mathbin{\&} 3$$

suffice to determine the number $l - 1$ of bytes between $\alpha_1$ and the end of $\alpha(x)$.

199. ► $[23]$ A person might try to encode `#a` as `#c08a` or `#e0808a` or `#f080808a` in UTF-8, because the obvious decoding algorithm produces the same result in each case. But such unnecessarily long forms are illegal, because they could lead to security holes.

Suppose $\alpha_1$ and $\alpha_2$ are bytes such that $\alpha_1 \ge \texttt{\#80}$ and $\texttt{\#80} \le \alpha_2 < \texttt{\#c0}$. Find a branchless way to decide whether $\alpha_1$ and $\alpha_2$ are the first two bytes of at least one legitimate UTF-8 string $\alpha(x)$.

200. $[20]$ Interpret the contents of register `$3` after the following three `MMIX` instructions have been executed: `MOR $1,$0,#94; MXOR $2,$0,#94; SUBU $3,$1,$2`.

201. $[20]$ Suppose $x = (x_{15}\dots x_1 x_0)_{16}$ has sixteen hexadecimal digits. What one `MMIX` instruction will change each nonzero digit to `f`, while leaving zeros untouched?

202. $[20]$ What two instructions will change an octabyte's nonzero wydes to `#ffff`?

203. $[22]$ Suppose we want to convert a tetrabyte $x = (x_7\dots x_1 x_0)_{16}$ to the octabyte $y = (y_7\dots y_1 y_0)_{256}$, where $y_j$ is the ASCII code for the hexadecimal digit $x_j$. For example, if $x = \texttt{\#1234abcd}$, $y$ should represent the 8-character string `"1234abcd"`. What clever choices of five constants `a`, `b`, `c`, `d`, and `e` will make the following `MMIX` instructions do the job?

$$\begin{array}{l}
\texttt{MOR t,x,a; \ SLU s,t,4; \ XOR t,s,t; \ AND t,t,b} \\
\texttt{ADD t,t,c; \ MOR s,d,t; \ ADD t,t,e; \ ADD y,t,s}
\end{array}$$

204. ► $[22]$ What are the amazing constants $p, q, r, m$ that achieve a perfect shuffle with just six `MMIX` commands? (See (175)–(178).)

205. ► $[22]$ How would you perfectly *unshuffle* on `MMIX`, going from $w$ in (175) back to $z$?

206. $[20]$ The perfect shuffle (175) is sometimes called an "outshuffle," by comparison with the "inshuffle" that takes $z \mapsto y \ddagger x = (y_{31} x_{31}\dots y_1 x_1 y_0 x_0)_2$; the outshuffle preserves the leftmost and rightmost bits of $z$, but the inshuffle has no fixed points. Can an inshuffle be performed as efficiently as an outshuffle?

207. $[22]$ Use `MOR` to perform a 3-way perfect shuffle or "triple zip," taking $(x_{63}\dots x_0)_2$ to $(x_{21} x_{42} x_{63} x_{20}\dots x_2 x_{23} x_{44} x_1 x_{22} x_{43} x_0)_2$, as well as the inverse of this shuffle.

208. ► $[23]$ What's a fast way for `MMIX` to transpose an $8 \times 8$ Boolean matrix?

209. ► $[21]$ Is the suffix parity operation $x^\oplus$ of exercise 36 easy to compute with `MXOR`?

<!-- [Vol. 4A | Book Page 202 | PDF Page 219] -->
<a id="page-202"></a>

210. $[22]$ A puzzle: Register `x` contains a number $8j + k$, where $0 \le j, k < 8$. Registers `a` and `b` contain arbitrary octabytes $(a_7\dots a_1 a_0)_{256}$ and $(b_7\dots b_1 b_0)_{256}$. Find a sequence of four `MMIX` instructions that will put $a_j \mathbin{\&} b_k$ into register `x`.

211. ► $[M25]$ The truth table of a Boolean function $f(x_1, \dots, x_6)$ is essentially a 64-bit number $f = \bigl(f(0, 0, 0, 0, 0, 0)\dots f(1, 1, 1, 1, 1, 0) f(1, 1, 1, 1, 1, 1)\bigr)_2$. Show that two `MOR` instructions will convert $f$ to the truth table of the least monotone Boolean function, $\hat{f}$, that is greater than or equal to $f$ at each point.

212. $[M32]$ Suppose $a = (a_{63}\dots a_1 a_0)_2$ represents the polynomial

$$a(x) = (a_{63}\dots a_1 a_0)_x = a_{63} x^{63} + \cdots + a_1 x + a_0.$$

Discuss using `MXOR` to compute the product $c(x) = a(x)b(x)$, modulo $x^{64}$ and $\bmod 2$.

213. ► $[HM26]$ Implement the CRC procedure (183) on `MMIX`.

214. ► $[HM28]$ (R. W. Gosper.) Find a short, branchless `MMIX` computation that computes the inverse of any given $8 \times 8$ matrix $X$ of $0$s and $1$s, modulo $2$, if $\det X$ is odd.

215. ► $[21]$ What's a quick way for `MMIX` to test if a 64-bit number is a multiple of $3$?

216. ► $[M26]$ Given $n$-bit integers $x_1, \dots, x_m \ge 0$, $n \ge \lambda m$, compute in $O(m)$ steps the least $y > 0$ such that $y \notin \{a_1 x_1 + \cdots + a_m x_m \mid a_1, \dots, a_m \in \{0, 1\}\}$, if $\lambda x$ takes unit time.

217. $[40]$ Explore the processing of long strings of text by packing them in a "transposed" or "sliced" manner: Represent $64$ consecutive characters as a sequence of eight octabytes $w_0\dots w_7$, where $w_k$ contains all $64$ of their $k$th bits.

218. ► $[M30]$ (Hans Petter Selasky, 2009.) For fixed $d \ge 3$, design an algorithm to compute $a \cdot x^y \bmod 2^d$, given integers $a$, $x$, and $y$, where $x$ is odd, using $O(d)$ additions and bitwise operations together with a single multiplication by $y$.

> *In popular usage, the term BDD almost always refers to*
> *Reduced Ordered Binary Decision Diagram (ROBDD in the literature,*
> *used when the ordering and reduction aspects need to be emphasized).*
> — WIKIPEDIA, *The Free Encyclopedia* (7 July 2007)
