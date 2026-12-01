<!-- [Vol. 4B | Book Page 156 | PDF Page 176] -->
<a id="page-156"></a>

### EXERCISES — Second Set

Thousands of fascinating recreational problems have been based on polyominoes and their polyform cousins (the polycubes, polyiamonds, polyhexes, polysticks, $\dots$). The following exercises explore "the cream of the crop" of such classic puzzles, as well as a few gems that were not discovered until recently.

In most cases the point of the exercise is to find a good way to discover all solutions, usually by setting up an appropriate exact cover problem that can be solved without taking an enormous amount of time.

► **266.** *[25]* Sketch the design of a utility program that will create sets of options by which an exact cover solver will fill a given shape with a given set of polyominoes.

**267.** *[18]* Using Conway's piece names, pack five pentominoes into the shape so that they spell a common English word when read from left to right.

![Exercise 267 25-cell shape](../../assets/vol4b/fig_07_2_2_1_ex267_shape.png)

► **268.** *[21]* There are 1010 ways to pack the twelve pentominoes into a $5 \times 12$ box, not counting reflections. What's a good way to find them all, using Algorithm X?

**269.** *[21]* How many of those 1010 packings decompose into $5 \times k$ and $5 \times (12 - k)$?

**270.** *[21]* In how many ways can the eleven nonstraight pentominoes be packed into a $5 \times 11$ box, not counting reflections as different? (Reduce symmetry cleverly.)

**271.** *[20]* There are 2339 ways to pack the twelve pentominoes into a $6 \times 10$ box, not counting reflections. What's a good way to find them all, using Algorithm X?

**272.** *[23]* Continuing exercise 271, explain how to find special kinds of packings:
- **a)** Those that decompose into $6 \times k$ and $6 \times (10 - k)$.
- **b)** Those that have all twelve pentominoes touching the outer boundary.
- **c)** Those with all pentominoes touching that boundary *except* for $\text{V}$, which doesn't.
- **d)** Same as (c), with each of the other eleven pentominoes in place of $\text{V}$.
- **e)** Those with the *minimum* number of pentominoes touching the outer boundary.
- **f)** Those that are characterized by Arthur C. Clarke's description, as quoted below. That is, the $\text{X}$ pentomino should touch only the $\text{F}$ (aka $\text{R}$), the $\text{N}$ (aka $\text{S}$), the $\text{U}$, and the $\text{V}$ — no others.

> *Very gently, he replaced the titanite cross*  
> *in its setting between the F, N, U, and V pentominoes.*  
> — ARTHUR C. CLARKE, *Imperial Earth* (1976)

**273.** *[25]* All twelve pentominoes fit into a $3 \times 20$ box only in two ways, shown in (36).
- **a)** How many ways are there to fit *eleven* of them into that box?
- **b)** In how many solutions to (a) are the five holes *nonadjacent*, kingwise?
- **c)** In how many ways can eleven pentominoes be packed into a $3 \times 19$ box?

**274.** *[21]* There are five different *tetrominoes*, namely

![Exercise 274 five tetrominoes: square, straight, skew, ell, tee](../../assets/vol4b/fig_07_2_2_1_ex274_tetrominoes.png)

In how many essentially different ways can each of them be packed into an $8 \times 8$ square together with the twelve pentominoes?

**275.** *[21]* If an $8 \times 8$ checkerboard is cut up into thirteen pieces, representing the twelve pentominoes together with one of the tetrominoes, some of the pentominoes will have more black cells than white. Is it possible to do this in such a way that $\text{U}$, $\text{V}$, $\text{W}$, $\text{X}$, $\text{Y}$, $\text{Z}$ have a black majority while the others do not?

**276.** *[18]* Design a nice, simple tiling pattern that's based on the five tetrominoes.

<!-- [Vol. 4B | Book Page 157 | PDF Page 177] -->
<a id="page-157"></a>

**277.** *[25]* How many of the $6 \times 10$ pentomino packings are *strongly three-colorable*, in the sense that each individual piece could be colored red, white, or blue in such a way that no pentominoes of the same color touch each other — not even at corner points?

► **278.** *[32]* Use the catalog of bipairs in exercise 217 to reduce the number of $6 \times 10$ pentomino packings, listing strong solutions only (see Theorem S). How much time is saved?

**279.** *[40]* (H. D. Benjamin, 1948.) Show that the twelve pentominoes can be wrapped around a cube of size $\sqrt{10} \times \sqrt{10} \times \sqrt{10}$. For example, here are front and back views of such a cube, made from twelve colorful fabrics by the author's wife in 1993:

![Exercise 279 front and back views of a pentomino cube (Photos by Héctor García)](../../assets/vol4b/fig_07_2_2_1_ex279_cubes.png)

What is the best way to do this, minimizing undesirable distortions at the corners?

► **280.** *[M26]* Arrange the twelve pentominoes into a Möbius strip of width 4. The pattern should be "faultfree": Every straight line must intersect some piece.

► **281.** *[20]* The white cells of a $(2n + 1) \times (2n + 1)$ checkerboard, with black corners, form an interesting graph called the *Aztec diamond* of order $n$; and the black cells form the Aztec diamond of order $n + 1/2$. For example, the diamonds of orders $11/2$ and $13/2$ are

![Exercise 281 Aztec diamonds (i) and (ii)](../../assets/vol4b/fig_07_2_2_1_ex281_aztec.png)

except that (ii) has a "hole" of order $3/2$. Thus (i) has 61 cells, and (ii) has 80.
- **a)** Find all ways to pack (i) with the twelve pentominoes and one monomino.
- **b)** Find all ways to pack (ii) with the 12 pentominoes and 5 tetrominoes.

Speed up the process by not producing solutions that are symmetric to each other.

► **282.** *[22]* (Craig S. Kaplan.) A polyomino can sometimes be surrounded by non-overlapping copies of itself that form a *fence*: Every cell that touches the polyomino — even at a corner — is part of the fence; conversely, every piece of the fence touches the inner polyomino. Furthermore, the pieces must not enclose any unoccupied "holes."

Find the (a) smallest and (b) largest fences for each of the twelve pentominoes. (Some of these patterns are unique, and quite pretty.)

**283.** *[22]* Solve exercise 282 for fences that satisfy the *tatami* condition of exercise 7.1.4–215: No four edges of the tiles should come together at any "crossroads."

► **284.** *[27]* Solomon Golomb discovered in 1965 that there's only one placement of two pentominoes in a $5 \times 5$ square that blocks the placement of all the others.

Place (a) $\{\text{O}, \text{P}, \text{U}, \text{V}\}$ and (b) $\{\text{P}, \text{R}, \text{T}, \text{U}\}$ into a $7 \times 7$ square in such a way that none of the other eight will fit in the remaining spaces.

![Exercise 284 Golomb 5x5 blocking placement](../../assets/vol4b/fig_07_2_2_1_ex284_block.png)

<!-- [Vol. 4B | Book Page 158 | PDF Page 178] -->
<a id="page-158"></a>

**285.** *[21]* (T. H. O'Beirne, 1961.) The *one-sided pentominoes* are the eighteen distinct 5-cell pieces that can arise if we aren't allowed to flip pieces over:

![Exercise 285 eighteen one-sided pentominoes](../../assets/vol4b/fig_07_2_2_1_ex285_onesided.png)

Notice that there now are two versions of $\text{P}$, $\text{Q}$, $\text{R}$, $\text{S}$, $\text{Y}$, and $\text{Z}$.

In how many ways can all eighteen of them be packed into rectangles?

**286.** *[21]* If you want to pack the twelve pentominoes into a $6 \times 10$ box *without* turning any pieces over, $2^6$ different problems arise, depending on the orientations of the one-sided pieces. Which of those 64 problems has (a) the fewest (b) the most solutions?

► **287.** *[23]* A princess asks you to pack an $m \times n$ box with pentominoes, rewarding you with $\$c \cdot (ni + j)$ if you've covered cell $(i, j)$ with piece $c$, where $c = (1, 2, \dots, 12)$ for pieces $(\text{O}, \text{P}, \dots, \text{Z})$. (The most valuable packing will be "closest to alphabetic order.")

Use Algorithm $\text{X}^{\$}$ to maximize your bounty when packing boxes of sizes $4 \times 15$, $5 \times 12$, $6 \times 10$, $10 \times 6$, $12 \times 5$, and $15 \times 4$. Consider also the princess's circle-shaped subset of a $9 \times 9$ box, where you are to cover only the 60 cells whose distances from the center are between $1$ and $\sqrt{18}$. How do the running times of Algorithm $\text{X}^{\$}$ compare to the amounts of time that Algorithm X would take to find *all* solutions?

**288.** *[21]* Similarly, pack the one-sided pentominoes optimally into $9 \times 10$ and $10 \times 9$.

► **289.** *[29]* (*Pentominoes of pentominoes.*) Magnify the $3 \times 20$ pentomino packing (36) by replacing each of its unit cells by (a) $3 \times 4$ rectangles; (b) $4 \times 3$ rectangles. In how many ways can the resulting 720-cell shape be packed with twelve complete sets of twelve pentominoes, using one set for each of the original pentomino regions?

(c) Also partition the 720-cell shape below into $3 \times 20$ approximately *square* 12-cell regions, by assigning each gray cell to an adjacent region. (This shape has been superimposed on a grid whose $\sqrt{12} \times \sqrt{12}$ regions are *perfectly* square.) Minimize the total perimeter of the 60 resulting regions, and try for a pleasantly symmetrical solution.

![Exercise 289 720-cell shape superimposed on a grid](../../assets/vol4b/fig_07_2_2_1_ex289_scaled.png)

Use your partition to present a scaled-up version of (36), again with 12 complete sets.

**290.** *[21]* When tetrominoes are both checkered and one-sided (see exercises 275 and 285), ten possible pieces arise. In how many ways can all ten of them fill a rectangle?

**291.** *[24]* (*A puzzle a day.*) Using the two trominoes, the five tetrominoes, and three of the pentominoes, one can cover up 11 of the 12 "months" and 30 of the 31 "days" in the following pair of diagrams, thereby revealing the current month and day:

![Exercise 291 A puzzle a day month and day boards](../../assets/vol4b/fig_07_2_2_1_ex291_calendar.png)

$$\begin{array}{|c|c|c|c|}
\hline
\text{I} & \text{II} & \text{III} & \text{IV} \\ \hline
\text{V} & \text{VI} & \text{VII} & \text{VIII} \\ \hline
\text{IX} & \text{X} & \text{XI} & \text{XII} \\ \hline
\end{array}
\qquad\qquad
\begin{array}{|c|c|c|c|c|c|c|}
\hline
1 & 2 & 3 & 4 & 5 & 6 & 7 \\ \hline
8 & 9 & 10 & 11 & 12 & 13 & 14 \\ \hline
15 & 16 & 17 & 18 & 19 & 20 & 21 \\ \hline
22 & 23 & 24 & 25 & 26 & 27 & 28 \\ \hline
29 & 30 & 31 & \multicolumn{4}{c}{} \\ \cline{1-3}
\end{array}$$

Which of the $\binom{12}{3}$ sets of three pentominoes always allow this to be done?

<!-- [Vol. 4B | Book Page 159 | PDF Page 179] -->
<a id="page-159"></a>

**292.** *[20]* There are 35 *hexominoes*, first enumerated in 1934 by the master puzzlist H. D. Benjamin. At Christmastime that year, he offered ten shillings to the first person who could pack them into a $14 \times 15$ rectangle — although he wasn't sure whether or not it could be done. The prize was won by F. Kadner, but not as expected: Kadner proved that the hexominoes actually *can't* be packed into *any* rectangle! Nevertheless, Benjamin continued to play with them, eventually discovering that they fit nicely into the triangle shown here.

Prove Kadner's theorem. *Hint:* See exercise 275.

![Exercise 292 Benjamin's triangle of 35 hexominoes](../../assets/vol4b/fig_07_2_2_1_ex292_triangle.png)

**293.** *[24]* (Frans Hansson, 1947.) The fact that $35 = 1^2 + 3^2 + 5^2$ suggests that we might be able to pack the hexominoes into three boxes that represent a *single* hexomino shape at three levels of magnification, such as

![Exercise 293 hexomino at three levels of magnification](../../assets/vol4b/fig_07_2_2_1_ex293_magnified.png)

For which hexominoes can this be done?

► **294.** *[30]* Show that the 35 hexominoes can be packed into five "castles":

![Exercise 294 five castles for 35 hexominoes](../../assets/vol4b/fig_07_2_2_1_ex294_castles.png)

In how many ways can this be done?

**295.** *[41]* For which values of $m$ can the hexominoes be packed into a box like this?

![Exercise 295 hexomino box with parameter m](../../assets/vol4b/fig_07_2_2_1_ex295_box.png)

**296.** *[41]* Perhaps the nicest hexomino packing uses a $5 \times 45$ rectangle with 15 holes

![Exercise 296 Stead's 5x45 rectangle with 15 holes](../../assets/vol4b/fig_07_2_2_1_ex296_stead.png)

proposed by W. Stead in 1954. In how many ways can the 35 hexominoes fill it?

**297.** *[24]* (P. Torbijn, 1989.) Can the 35 hexominoes be packed into six $6 \times 6$ squares?

► **298.** *[22]* In how many ways can the twelve pentominoes be placed into an $8 \times 10$ rectangle, leaving holes in the shapes of the five tetrominoes? (The holes should not touch the boundary, nor should they touch each other, even at corners; one example is shown at the right.) Explain how to encode this puzzle as an XCC problem.

![Exercise 298 8x10 rectangle with five tetromino holes](../../assets/vol4b/fig_07_2_2_1_ex298_holes.png)

**299.** *[39]* If possible, solve the analog of exercise 298 for the case of 35 *hexominoes* in a $5 \times 54$ rectangle, leaving holes in the shapes of the twelve *pentominoes*.

► **300.** *[23]* In how many ways can the twelve pentominoes be arranged in a $10 \times 10$ square, filling exactly six of the cells in every row and exactly six of the cells in every column, if we also require that (a) the cells on both diagonals are completely empty? (b) the cells on both diagonals are completely filled? (c) the design is really interesting?

<!-- [Vol. 4B | Book Page 160 | PDF Page 180] -->
<a id="page-160"></a>

**301.** *[25]* Here's one way to place the twelve pentominoes into a $5 \times 5$ square, covering the cells of rows $(1, 2, 3, 4, 5)$ exactly $(2, 3, 2, 3, 2)$ times:

![Exercise 301 5x5 multi-covered square](../../assets/vol4b/fig_07_2_2_1_ex301_square.png)

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{QY} & \texttt{SX} & \texttt{ST} & \texttt{ST} & \texttt{RT} \\ \hline
\texttt{QXY} & \texttt{XYZ} & \texttt{RXZ} & \texttt{RST} & \texttt{RSV} \\ \hline
\texttt{QY} & \texttt{XZ} & \texttt{UW} & \texttt{RT} & \texttt{UV} \\ \hline
\texttt{QYZ} & \texttt{QWZ} & \texttt{UVW} & \texttt{PUV} & \texttt{PUV} \\ \hline
\texttt{OW} & \texttt{OW} & \texttt{OP} & \texttt{OP} & \texttt{OP} \\ \hline
\end{array}$$

- **a)** How many such placements are possible?
- **b)** Suppose we've placed $\texttt{O}$ first, $\texttt{P}$ next, $\texttt{Q}$ next, $\dots$, $\texttt{Z}$ last, when making the arrangement above. Then $\texttt{Z}$ is above $\texttt{W}$ is above $\texttt{V}$ is above $\texttt{U}$ is above $\texttt{P}$ is above $\texttt{O}$; hence the pentominoes have been stacked up on six levels. Show that a different order of placement would require only four levels.
- **c)** Find a solution to (a) that needs only three levels.
- **d)** Find a solution to (a) that can't be achieved with only four levels.

**302.** *[26]* Say that an $n$-omino is "small" if it fits in a $(\sqrt{n} + 1) \times (\sqrt{n} + 1)$ box, and "slim" if it contains no $2 \times 2$ tetromino. Thus, for example, pentominoes $\text{O}$, $\text{Q}$, $\text{S}$, $\text{Y}$ aren't small; $\text{P}$ isn't slim.
- **a)** How many nonominoes are both small and slim?
- **b)** Fit nine different small-and-slim nonominoes into a $9 \times 9$ box.
- **c)** Use a solution to (b) as the basis of a jigsaw sudoku puzzle with a unique solution. The clues of your puzzle should be the initial digits of $\pi$.

► **303.** *[HM35]* A *parallelogram polyomino*, or "parallomino" for short, is a polyomino whose boundary consists of two paths that each travel only north and/or east. (Equivalently, it is a "staircase polygon," "skew Young tableau," or a "skew Ferrers board," the difference between the diagrams of two tableaux or partitions; see Sections 5.1.4 and 7.2.1.4.) For example, there are five parallominoes whose boundary paths have length 4:

![Exercise 303 five parallominoes of boundary path length 4](../../assets/vol4b/fig_07_2_2_1_ex303_parallominoes.png)

- **a)** Find a one-to-one correspondence that maps the set of ordered trees with $m$ leaves and $n$ nodes into the set of parallominoes with width $m$ and height $n - m$. The area of each parallomino should be the path length of its corresponding tree.
- **b)** Study the generating function $G(w, x, y) = \sum_{\text{parallominoes}} w^{\text{area}} x^{\text{width}} y^{\text{height}}$.
- **c)** Prove that the parallominoes whose width-plus-height is $n$ have total area $4^{n-2}$.
- **d)** Part (c) suggests that we might be able to pack all of those parallominoes into a $2^{n-2} \times 2^{n-2}$ square, *without* rotating them or flipping them over. Such a packing is clearly impossible when $n = 3$ or $n = 4$; but is it possible when $n = 5$ or $n = 6$?

**304.** *[M25]* Prove that it's NP-complete to decide whether or not $n$ given polyominoes, each of which fits in a $\Theta(\log n) \times \Theta(\log n)$ square, can be exactly packed into a square.

**305.** *[25]* When a square grid is scaled by $1/\sqrt{2}$ and rotated $45^\circ$, we can place half of its vertices on top of the original ones; the other "odd-parity" vertices then correspond to the centers of the original square cells.

Using this idea we can glue a small domino of area 1 over portions of an ordinary domino of area 2, thereby obtaining ten distinct two-layer pieces called the *windmill dominoes*:

![Exercise 305 rotated grid](../../assets/vol4b/fig_07_2_2_1_ex305_grid.png)

<!-- [Vol. 4B | Book Page 161 | PDF Page 181] -->
<a id="page-161"></a>

![Exercise 305 ten windmill dominoes](../../assets/vol4b/fig_07_2_2_1_ex305_windmills.png)

- **a)** Arrange four windmill dominoes so that the upper layer resembles a windmill.
- **b)** Place all ten windmill dominoes inside a $4 \times 5$ box, without overlapping.
- **c)** Similarly, pack them all into a $2 \times 10$ box.
- **d)** Place them so that the upper layer fills a $(4/\sqrt{2}) \times (5/\sqrt{2})$ rectangle.
- **e)** Similarly, fit the upper layer into a $(2/\sqrt{2}) \times (10/\sqrt{2})$ rectangle.

In each case (a)–(e), use Algorithm X to count the total number of possible placements. Also look at the output and choose arrangements that are especially pleasing.

► **306.** *[30]* (S. Grabarchuk, 1996.) In how many ways can the ten windmill dominoes be arranged so that the 20 large squares define a snake-in-the-box cycle, in the sense of exercise 172(b), and so do the 20 small squares? (For example, arrangements like

![Exercise 306 windmill domino snake-in-the-box examples](../../assets/vol4b/fig_07_2_2_1_ex306_snakes.png)

satisfy one snake-in-the-box condition but not the other.)

**307.** *[M21]* If a $(3m + 1) \times (3n + 2)$ box is packed with $3mn + 2m + n$ straight trominoes and one domino, where must the domino be placed?

**308.** *[22]* A *polyiamond* is a connected set of triangles in a triangular grid, inspired by the diamond $\lozenge$ — just as a polyomino is a connected set of squares in a square grid, inspired by the domino $\boxminus$. Thus we can speak of moniamonds, diamonds, triamonds, etc.
- **a)** Extend exercise 266 to the triangular grid, using the coordinate system of exercise 124. How many base placements do each of the tetriamonds have?
- **b)** Find all ways to pack the pentiamonds into a convex polygon (see exercise 143).
- **c)** Similarly, find all such ways to pack the *one-sided* pentiamonds.

**309.** *[24]* The *hexiamonds* are particularly appealing, because — like pentominoes — there are 12 of them. Here they are, with letter names suggested by J. H. Conway:

![Exercise 309 twelve hexiamonds A through L](../../assets/vol4b/fig_07_2_2_1_ex309_hexiamonds.png)

- **a)** How many base placements do *they* have?
- **b)** In how many ways can *they* be packed into convex polygons, as in exercise 308?

**310.** *[23]* What's the smallest $m$ for which the 12 hexiamonds fit without overlap in

![Exercise 310 hexiamond box of length m](../../assets/vol4b/fig_07_2_2_1_ex310_box.png)

Find a pleasant way to place them inside of that smallest box.

<!-- [Vol. 4B | Book Page 162 | PDF Page 182] -->
<a id="page-162"></a>

► **311.** *[30]* (*Hexiamond wallpaper.*) Place the twelve hexiamonds into a region of $N$ triangles, so that (i) shifted copies of the region fill the plane; (ii) the hexiamonds of the resulting infinite pattern do not touch each other, even at vertices; (iii) $N$ is minimum.

**312.** *[22]* The following shape can be folded, to cover the faces of an octahedron:

![Exercise 312 octahedron net](../../assets/vol4b/fig_07_2_2_1_ex312_octahedron.png)

Fill it with hexiamonds so that they cross the folded edges as little as possible.

► **313.** *[29]* (*Hexiamonds of hexiamonds.*) A "whirl," shown here, is an interesting dodeciamond that tiles the plane in a remarkably beautiful way.

![Exercise 313 whirl dodeciamond](../../assets/vol4b/fig_07_2_2_1_ex313_whirl.png)

If each triangle '$\triangle$' of a hexiamond is replaced by a whirl, in how many ways can the resulting 72-triangle shape be packed with the full set of hexiamonds? (Exercise 289 discusses the analogous problem for pentominoes.)

Consider also using "flipped whirls," the left-right reflections of each whirl.

► **314.** *[28]* (G. Sicherman, 2008.) Can the four pentiamonds be used to make two 10-iamonds of the same shape? Formulate this question as an exact cover problem.

**315.** *[20]* A *polyhex* is a connected shape formed by pasting hexagons together at their edges, just as polyominoes are made from squares and polyiamonds are made from triangles. For example, there's one monohex and one dihex, but there are three trihexes. Chemists have studied polyhexes since the 19th century, and named the small ones:

![Exercise 315 benzene, naphthalene, anthracene, phenanthrene, phenalene](../../assets/vol4b/fig_07_2_2_1_ex315_polyhexes.png)

(Groups of six carbon atoms can bond together in a nearly planar fashion, forming long chains of hexagons, with hydrogen atoms attached. But the correspondence between polyhexes and polycyclic aromatic hydrocarbons is not exact.)

Represent the individual hexagons of an infinite grid by Cartesian-like coordinates

![Exercise 315 hexagon grid coordinates](../../assets/vol4b/fig_07_2_2_1_ex315_coords.png)

where $\bar{1} = -1$, $\bar{2} = -2$, etc. Extending exercises 266 and 308(a), explain how to find the base placements of a polyhex, given the coordinates of its cells when placed on this grid.

**316.** *[20]* Show that the complete set of trihexes and tetrahexes can be packed nicely into a rosette that consists of 37 concentric hexagons. In how many ways can it be done?

**317.** *[22]* (*Tetrahexes of tetrahexes.*) If we replace each hexagon of a tetrahex by a rosette of seven hexagons, we get a 28-hex. In how many ways can that scaled-up shape be packed with the seven distinct tetrahexes? (See exercises 289 and 313.)

<!-- [Vol. 4B | Book Page 163 | PDF Page 183] -->
<a id="page-163"></a>

► **318.** *[20]* Let's say that the *T-grid* is the set of all hexagons $xy$ with $x \not\equiv y$ (modulo $3$):

![Exercise 318 T-grid of hexagons](../../assets/vol4b/fig_07_2_2_1_ex318_tgrid.png)

Show that there's a one-to-one correspondence between the hexagons of the T-grid and the triangles of the infinite triangular grid, in which every polyiamond corresponds to a polyhex. (Therefore the study of polyiamonds is a special case of the study of polyhexes!) *Hint:* Exercise 124 discusses a coordinate system for representing triangles.

**319.** *[21]* After polyominoes, polyiamonds, and polyhexes, the next most popular polyforms are the *polyaboloes*, originally proposed by S. J. Collins in 1961. These are the shapes obtainable by attaching isosceles right triangles at their edges; for example, there are three diaboloes: $\{\square, \lozenge, \triangle\}$. Notice that any $n$-abolo corresponds to a $2n$-abolo, when it has been scaled up by $\sqrt{2}$.

The 14 tetraboloes can be named by using rough resemblances to hexiamonds:

![Exercise 319 fourteen tetraboloes A through N](../../assets/vol4b/fig_07_2_2_1_ex319_tetraboloes.png)

Show that the study of polyaboloes can be reduced to the study of (slightly generalized) polyominoes, just as exercise 318 reduces polyiamonds to polyhexes.

► **320.** *[M28]* Explain how to enumerate all of the $N$-aboloes that are *convex*. How many of the convex 56-aboloes can be packed by the fourteen tetraboloes?

**321.** *[24]* (T. H. O'Beirne, 1962.) In how many ways can a square be formed from the eight *one-sided tetraboloes* and their mirror images?

**322.** *[23]* The *polysticks* provide us with another intriguing family of shapes that can be combined in interesting ways. An "$n$-stick" is formed by joining $n$ horizontal and/or vertical unit line segments together near grid points. For example, there are two disticks and five tristicks; and of course there's only one monostick. They're shown here in white, surrounded by the sixteen tetrasticks in black.

![Exercise 322 polysticks](../../assets/vol4b/fig_07_2_2_1_ex322_polysticks.png)

Polysticks introduce yet another twist into polyform puzzles, because we must not allow different pieces to cross each other when we pack them into a container. Extend exercise 266 to polysticks, so that Algorithm X can deal with them conveniently.

**323.** *[M25]* We've now seen polyominoes, polyiamonds, polyhexes, $\dots$, polysticks, each of which have contributed new insights; and many other families of "polyforms" have in fact been studied. Let's close our survey with *polyskews*, a relatively new family that seems worthy of further exploration. Polyskews are the shapes that arise when we join squares alternately with rhombuses, in checkerboard fashion. For example, here are the ten tetraskews:

![Exercise 323 ten tetraskews](../../assets/vol4b/fig_07_2_2_1_ex323_tetraskews.png)

<!-- [Vol. 4B | Book Page 164 | PDF Page 184] -->
<a id="page-164"></a>

There are two monoskews, one diskew, and five triskews.
- **a)** Explain how to draw such skewed pixel diagrams.
- **b)** Show that polyskews, like polyaboloes, can be reduced to polyominoes.
- **c)** In how many ways do the tetraskews make a skewed rectangle?

► **324.** *[20]* Extend exercise 266 to three dimensions. How many base placements do each of the seven Soma pieces have?

**325.** *[27]* The *Somap* is the graph whose vertices are the 240 distinct solutions to the Soma cube problem, with $u \text{ --- } v$ if and only if $u$ can be obtained from an equivalent of $v$ by changing the positions of at most three pieces. The *strong* Somap is similar, but it has $u \text{ --- } v$ only when a change of just *two* pieces gets from one to the other.
- **a)** What are the degree sequences of the Somap graphs?
- **b)** How many connected components do they have? How many bicomponents?

► **326.** *[M25]* Use factorization to prove that Fig. 75's W-wall cannot be built.

**327.** *[24]* Figure 75(a) shows some of the many "low-rise" (2-level) shapes that can be built from the seven Soma pieces. Which of them is hardest (has the fewest solutions)? Which is easiest? Answer those questions also for the 3-level prism shapes in Fig. 75(b).

► **328.** *[M23]* Generalizing the first four examples of Fig. 75, study the set of *all* shapes obtainable by deleting three cubies from a $3 \times 5 \times 2$ box. (Two examples are shown here.) How many essentially different shapes are possible? Which shape is easiest? Which shape is hardest?

**329.** *[22]* Similarly, consider (a) all shapes that consist of a $3 \times 4 \times 3$ box with just three cubies in the top level; (b) all 3-level prisms that fit into a $3 \times 4 \times 3$ box.

![Exercises 328 and 329 Soma shapes](../../assets/vol4b/fig_07_2_2_1_ex328_329_soma.png)

**330.** *[25]* How many of the 1285 *nonominoes* define a prism that can be realized by the Soma pieces? Do any of those packing problems have a unique solution?

**331.** *[M40]* Make empirical tests of Piet Hein's belief that the number of shapes achievable with seven Soma pieces is approximately the number of 27-cubie polycubes.

**332.** *[20]* (B. L. Schwartz, 1969.) Show that the Soma pieces can make shapes that appear to have more than 27 cubies, because of holes hidden inside or at the bottom:

![Exercise 332 staircase, penthouse, pyramid](../../assets/vol4b/fig_07_2_2_1_ex332_trick.png)

In how many ways can each of these three trick shapes be constructed?

**333.** *[22]* Show that the seven Soma pieces can also make structures such as

![Exercise 333 casserole, cot, vulture, mushroom, cantilever](../../assets/vol4b/fig_07_2_2_1_ex333_gravity.png)

which are "self-supporting" via gravity. (You may need to place a small book on top.)

<!-- [Vol. 4B | Book Page 165 | PDF Page 185] -->
<a id="page-165"></a>

![Fig. 75. Gallery of noteworthy polycubes that contain 27 cubies.](../../assets/vol4b/fig_07_75_soma_gallery.png)

**Fig. 75.** Gallery of noteworthy polycubes that contain 27 cubies. All of them can be built from the seven Soma pieces, except for the W-wall. Many constructions are also stable when tipped on edge and/or when turned upside down. (See exercises 326–334.)

<!-- [Vol. 4B | Book Page 166 | PDF Page 186] -->
<a id="page-166"></a>

► **334.** *[M32]* Impossible structures *can* be built, if we insist only that they look genuine when viewed from the front (like façades in Hollywood movies)! Find all solutions to

![Exercise 334 W-wall, X-wall, cube façades](../../assets/vol4b/fig_07_2_2_1_ex334_facades.png)

that are visually correct. (To solve this exercise, you need to know that the illustrations here use the non-isometric projection $(x, y, z) \mapsto (30x - 42y, 14x + 10y + 45z)u$ from three dimensions to two, where $u$ is a scale factor.) All seven Soma pieces must be used.

**335.** *[30]* The earliest known example of a polycube puzzle is the "Cube Diabolique," manufactured in late nineteenth century France by Charles Watilliaux; it contains six flat pieces of sizes $2$, $3$, $\dots$, $7$:

![Exercise 335 Cube Diabolique pieces](../../assets/vol4b/fig_07_2_2_1_ex335_diabolique.png)

- **a)** In how many ways do these pieces make a $3 \times 3 \times 3$ cube?
- **b)** Are there six polycubes, of sizes $2$, $3$, $\dots$, $7$, that make a cube in just *one* way?

**336.** *[21]* (*The L-bert Hall.*) Take two cubies and drill three holes through each of them; then glue them together and attach a solid cubie and dowel, as shown. Prove that there's only one way to pack nine such pieces into a $3 \times 3 \times 3$ box.

![Exercise 336 L-bert Hall piece](../../assets/vol4b/fig_07_2_2_1_ex336_lbert.png)

**337.** *[29]* (Angus Lavery, 1989.) Design a puzzle that consists of nine bent tricubes, whose face squares are either blank or colored with a red or green spot. The goal is to assemble the pieces into a $3 \times 3 \times 3$ cube in two ways: (i) No green spots are visible, and the red spots match a left-handed die. (ii) No red spots are visible, and the green spots match a right-handed die.

![Exercise 337 red and green dice](../../assets/vol4b/fig_07_2_2_1_ex337_dice.png)

**338.** *[22]* Show that there are exactly eight different *tetracubes* — polycubes of size 4. Which of the following shapes can they make, respecting gravity? How many solutions are possible?

![Exercise 338 tetracube shapes: twin towers, double claw, cannon, up 3, up 4, up 5](../../assets/vol4b/fig_07_2_2_1_ex338_tetracubes.png)

**339.** *[25]* How many of the 369 *octominoes* define a 4-level prism that can be realized by the tetracubes? Do any of those packing problems have a unique solution?

**340.** *[30]* There are 29 *pentacubes*, conveniently identified with one-letter codes:

![Exercise 340 pentacubes a-f, A-F, j-n](../../assets/vol4b/fig_07_2_2_1_ex340_pentacubes_1.png)

<!-- [Vol. 4B | Book Page 167 | PDF Page 187] -->
<a id="page-167"></a>

![Exercise 340 pentacubes o-z](../../assets/vol4b/fig_07_2_2_1_ex340_pentacubes_2.png)

Pieces $\text{o}$ through $\text{z}$ are called, not surprisingly, the *solid pentominoes* or *flat pentacubes*.
- **a)** What are the mirror images of $\text{a}$, $\text{b}$, $\text{c}$, $\text{d}$, $\text{e}$, $\text{f}$, $\text{A}$, $\text{B}$, $\text{C}$, $\text{D}$, $\text{E}$, $\text{F}$, $\text{j}$, $\text{k}$, $\text{l}$, $\dots$, $\text{z}$?
- **b)** In how many ways can the solid pentominoes be packed into an $a \times b \times c$ cuboid?
- **c)** What "natural" set of 25 pentacubes is able to fill the $5 \times 5 \times 5$ cube?

► **341.** *[25]* The full set of 29 pentacubes can build an enormous variety of elegant structures, including a particularly stunning example called "Dowler's Box." This $7 \times 7 \times 5$ container, first considered by R. W. M. Dowler in 1979, is constructed from five flat slabs. Yet only 12 of the pentacubes lie flat; the other 17 must somehow be worked into the edges and corners.

![Exercise 341 Dowler's Box](../../assets/vol4b/fig_07_2_2_1_ex341_dowler_box.png)

Despite these difficulties, Dowler's Box has so many solutions that we can actually impose many further conditions on its construction:
- **a)** Build Dowler's Box in such a way that the chiral pieces $\text{a}$, $\text{b}$, $\text{c}$, $\text{d}$, $\text{e}$, $\text{f}$ and their images $\text{A}$, $\text{B}$, $\text{C}$, $\text{D}$, $\text{E}$, $\text{F}$ all appear in horizontally mirror-symmetric positions.

![Exercise 341 horizontally symmetric and diagonally symmetric c and C](../../assets/vol4b/fig_07_2_2_1_ex341_symmetric.png)

- **b)** Alternatively, build it so that those pairs are *diagonally* mirror-symmetric.
- **c)** Alternatively, place piece $\text{x}$ in the center, and build the remaining structure from four congruent pieces that have seven pentacubes each.

**342.** *[25]* The 29 pentacubes can also be used to make the shape shown here, exploiting the curious fact that $3^4 + 4^3 = 29 \cdot 5$. But Algorithm X will take a long, long time before telling us how to construct it, unless we're lucky, because the space of possibilities is huge. How can we find a solution quickly?

![Exercise 342 145-cubie shape](../../assets/vol4b/fig_07_2_2_1_ex342_shape.png)

**343.** *[40]* (T. Sillke, 1995.) For each of the twelve pentomino shapes, build the tallest possible tower whose walls are vertical and whose floors all have the given shape, using distinct pentacubes. *Hint:* Judicious factorization will give tremendous speedup.

**344.** *[20]* In how many distinct ways can a $5 \times 5 \times 5$ cube by packed with 25 solid $\text{Y}$ pentominoes? (See Fig. 73.) Discuss how to remove the 48 symmetries of this problem.

**345.** *[20]* Pack twelve U-shaped dodecacubes into a $4 \times 6 \times 6$ box without letting any two of them form a "cross."

**346.** *[M30]* An $(l, m, n)$*-tripod* is a cluster of $l + m + n + 1$ cubies in which three "legs" of lengths $l$, $m$, and $n$ are attached to a corner cubie, as in the $(1, 2, 3)$-tripod shown here. A "pod" is the special case where the tripod is

![Exercises 345 and 346 dodecacube cross and (1,2,3)-tripod](../../assets/vol4b/fig_07_2_2_1_ex345_346_tripod.png)

$$(l, m, n) \cup \{(l', m, n) \mid 0 \le l' < l\} \cup \{(l, m', n) \mid 0 \le m' < m\} \cup \{(l, m, n') \mid 0 \le n' < n\}.$$

- **a)** Prove that, for all $m, n \ge 0$, shifted copies of nonoverlapping $(1, m, n)$-tripods are able to fill all of 3-dimensional space, without rotation or reflection. *Hint:* Pack $N^2$ of them into an $N \times N \times N$ torus, where $N = m + n + 2$.

<!-- [Vol. 4B | Book Page 168 | PDF Page 188] -->
<a id="page-168"></a>

- **b)** Show that $7/9$ of 3-dimensional space can be packed with shifted $(2, 2, 2)$-tripods.
- **c)** Similarly, at least $65/108$ of 3D space can be packed with shifted $(3, 3, 3)$-tripods.
- **d)** Let $r(l, m, n)$ be the maximum number of pods that can be packed in an $l \times m \times n$ cuboid. Prove that at least $(1 + l + m + n)r(l, m, n)/(4lmn)$ of 3-dimensional space can be packed with shifted $(l, m, n)$-tripods.
- **e)** Use Algorithm M to evaluate $r(l, m, n)$ for $4 \le l \le m \le n \le 6$.

► **347.** *[M21]* (N. G. de Bruijn, 1961.) Prove that an $l \times m \times n$ box can be completely filled with $1 \times 1 \times k$ bricks only if $k$ is a divisor of $l$, $m$, or $n$. (Consequently, it can be completely filled with $a \times b \times c$ bricks only if $a$, $b$, and $c$ all satisfy this condition.)

**348.** *[M41]* Find the maximum number of "canonical bricks" ($1 \times 2 \times 4$) that can be packed into an $l \times m \times n$ box, leaving as few empty cells as possible.

► **349.** *[M27]* (D. Hoffman.) Show that 27 bricks of size $a \times b \times c$ can always be packed into an $s \times s \times s$ cube, where $s = a + b + c$. But if $s/4 < a < b < c$, 28 bricks won't fit.

**350.** *[22]* Can 28 bricks of size $3 \times 4 \times 5$ be packed into a $12 \times 12 \times 12$ cube?

**351.** *[M46]* Can $5^5$ hypercuboids of size $a \times b \times c \times d \times e$ always be packed into a 5-dimensional hypercube of size $(a + b + c + d + e) \times \dots \times (a + b + c + d + e)$?

**352.** *[21]* In how many ways can the 12 pentominoes be packed into a $2 \times 2 \times 3 \times 5$ box?

**353.** *[20]* A *weak polycube* is a set of cubies that are loosely connected via common edges, not necessarily via common faces. In other words, we consider cubies to be adjacent when their centers are at most $\sqrt{2}$ units apart; up to 18 neighbors are possible. Find all the weak polycubes of size 3, and pack them into a symmetrical container.

► **354.** *[M30]* A *polysphere* is a connected set of spherical cells that belong to the "face-centered cubic lattice," which is one of the two principal ways to pack cannonballs (or oranges) with maximum efficiency. That lattice is conveniently regarded as the set $S$ of all quadruples $(w, x, y, z)$ of integers for which $w + x + y + z = 0$. Each cell of $S$ has 12 neighbors, obtained by adding $1$ to one coordinate and subtracting $1$ from another.

It's instructive to view $S$ in two different ways, by slicing it into plane layers that either have constant $x + y + z$ (hence constant $w$) or constant $y + z$ (hence constant $w + x$):

![Exercise 354 single plane layers of face-centered cubic lattice](../../assets/vol4b/fig_07_2_2_1_ex354_layers_1.png)

(Here $\fbox{$\begin{smallmatrix} w\,x \\ y\,z \end{smallmatrix}$}$ stands for $(w, x, y, z)$.) If we include the layers above and below, we get

![Exercise 354 stacked hex layers and quad layers](../../assets/vol4b/fig_07_2_2_1_ex354_layers_2.png)

with each sphere nestling in the gap between the three or four spheres below it. In the "hex layers" on the left, $(w, x, y, z)$ lies directly above $(w + 3, x - 1, y - 1, z - 1)$,

<!-- [Vol. 4B | Book Page 169 | PDF Page 189] -->
<a id="page-169"></a>

but doesn't touch it; in the "quad layers" on the right, $(w, x, y, z)$ lies directly above $(w + 1, x + 1, y - 1, z - 1)$, but doesn't touch it.
- **a)** Show that every polyomino, and every polyhex, may be regarded as a polysphere:

![Exercise 354a polyomino and polyhex as polyspheres](../../assets/vol4b/fig_07_2_2_1_ex354a_planar.png)

- **b)** Conversely, every *planar* polysphere looks like either a polyomino or a polyhex.
- **c)** Every polysphere $\{(w_1, x_1, y_1, z_1), \dots, (w_n, x_n, y_n, z_n)\}$ has a unique *base placement* $\{(w_1', x_1', y_1', z_1'), \dots, (w_n', x_n', y_n', z_n')\}$ obtained by subtracting $(w', x', y', z')$ from each $(w_k, x_k, y_k, z_k)$, where $x' = \min\{x_1, \dots, x_n\}$, $y' = \min\{y_1, \dots, y_n\}$, $z' = \min\{z_1, \dots, z_n\}$, and $w' + x' + y' + z' = 0$. Prove that $x_k' + y_k' + z_k' < n$.
- **d)** As with polycubes, we say that polyspheres $v$ and $v'$ are *equivalent* if the base placement of $v$ is also a base placement of some rotation of $v'$ in three dimensions. (Reflections of "chiral" polyspheres are not considered to be equivalent.) Formally speaking, a rotation of $S$ about a line through the origin is an orthogonal $4 \times 4$ matrix that has determinant $1$ and preserves $w + x + y + z$. Find such matrices for (i) rotation of the hex layers by $120^\circ$; (ii) rotation of the quad layers by $90^\circ$.
- **e)** A planar polysphere is equivalent to its reflection, because we can rotate by $180^\circ$ around a line in its plane. Find suitable $4 \times 4$ matrices by which we can legally reflect polyspheres that are equivalent to (i) polyominoes; (ii) polyhexes.
- **f)** Prove that every rotation that takes a polysphere into another polysphere is obtainable as a product of the matrices exhibited in (d) and (e).

**355.** *[25]* The theory in exercise 354 allows us to represent polysphere cells with three integer coordinates $xyz$, because $x$, $y$, and $z$ are nonnegative in base placements. The other variable, $w$, is redundant (but worth keeping in mind); it always equals $-x - y - z$.
- **a)** What's a good way to find all the base placements of a given polysphere $\{x_1 y_1 z_1, x_2 y_2 z_2, \dots, x_n y_n z_n\}$? *Hint:* Use exercise 354 to tweak the method of exercise 324.
- **b)** Any three points of three-dimensional space lie in a plane. So exercise 354(b) tells us that there are just four trispheres: a tromino, two trihexes, and one that's both:

![Exercise 355b four trispheres: bent trisphere, straight trisphere (anthracene), phenalene, phenanthrene](../../assets/vol4b/fig_07_2_2_1_ex355b_trispheres.png)

  What are their base placements?
- **c)** According to exercise 354(c), every base placement of a tetrasphere occurs in the SGB graph $\textit{simplex}(3, 3, 3, 3, 3, 0, 0)$. Use exercise 7.2.2–75 to find all of the four-element connected subsets of that graph, and identify all of the distinct tetraspheres. How many times does each tetrasphere occur in the graph?

**356.** *[23]* Polysphere puzzles often involve the construction of three kinds of shapes:

![Exercise 356 n-tetrahedron, m x n roof, stretched m x n roof](../../assets/vol4b/fig_07_2_2_1_ex356_roofs.png)

(An $n \times n$ roof or stretched roof is called an "$n$-pyramid" or a "stretched $n$-pyramid.")
- **a)** Define each of these configurations by specifying a suitable base placement.
- **b)** Each of the shapes illustrated is made from 20 spheres, and so is the stretched $4 \times 3$ roof. Find all multisets of five *tetraspheres* that suffice to make these shapes.

<!-- [Vol. 4B | Book Page 170 | PDF Page 190] -->
<a id="page-170"></a>

- **c)** The 4-pyramid and the stretched 4-pyramid involve 30 spheres. What multisets of ten *trispheres* are able to make them?
- **d)** The *truncated octahedron*, which represents all permutations of $\{1, 2, 3, 4\}$, is a noteworthy 24-cell subset of $S$ (see exercise 5.1.1–10). What multisets of six tetraspheres can build it?

**357.** *[M40]* Investigate "polysplatts," which are the sets of truncated octahedra that can be built by pasting adjacent faces together (either square or hexagonal).

**358.** *[HM41]* Investigate "polyhexaspheres," which are the connected sets of spheres in the *hexagonal close packing*. (This packing differs from that of exercise 354 because each sphere of a hexagonal layer is directly above a sphere that's 2, not 3, layers below it.)

**359.** *[29]* Nick Baxter devised an innocuous-looking but maddeningly difficult "Square Dissection" puzzle for the International Puzzle Party in 2014, asking that the nine pieces

![Exercise 359 Nick Baxter's nine Square Dissection pieces](../../assets/vol4b/fig_07_2_2_1_ex359_baxter.png)

be placed flat into a $65 \times 65$ square. One quickly checks that $17 \times 20 + 18 \times 20 + \dots + 24 \times 25 = 65^2$; yet nothing seems to work! Solve his puzzle with the help of Algorithm X.

► **360.** *[20]* The next group of exercises is devoted to the decomposition of rectangles into rectangles, as in the Mondrianesque pattern shown here. The *reduction* of such a pattern is obtained by distorting it, if necessary, so that it fits into an $m \times n$ grid, with each of the vertical coordinates $\{0, 1, \dots, m\}$ used in at least one horizontal boundary and each of the horizontal coordinates $\{0, 1, \dots, n\}$ used in at least one vertical boundary. For example, the illustrated pattern reduces to $\boxplus$, where $m = 3$ and $n = 5$. (Notice that the original rectangles needn't have rational width or height.)

![Exercise 360 Mondrianesque rectangle decomposition](../../assets/vol4b/fig_07_2_2_1_ex360_mondrian.png)

A pattern is called *reduced* if it is equal to its own reduction. Design an exact cover problem by which Algorithm M will discover all of the reduced decompositions of an $m \times n$ rectangle, given $m$ and $n$. How many of them are possible when $(m, n) = (3, 5)$?

**361.** *[M25]* The maximum number of subrectangles in a reduced $m \times n$ pattern is obviously $mn$. What is the *minimum* number?

**362.** *[10]* A reduced pattern is called *strictly reduced* if each of its subrectangles $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ has $(a, b) \ne (0, m)$ and $(c, d) \ne (0, n)$ — in other words, if no subrectangle "cuts all the way across." Modify the construction of exercise 360 so that it produces only strictly reduced solutions. How many $3 \times 5$ patterns are strictly reduced?

**363.** *[20]* A rectangle decomposition is called *faultfree* if it cannot be split into two or more rectangles. For example, $\boxplus$ is *not* faultfree, because it has a fault line between rows 2 and 3. (It's easy to see that every reduced faultfree pattern is *strictly* reduced, unless $m = n = 1$.) Modify the construction of exercise 360 so that it produces only faultfree solutions. How many reduced $3 \times 5$ patterns are faultfree?

**364.** *[23]* True or false: Every faultfree packing of an $m \times n$ rectangle by $1 \times 3$ trominoes is reduced, except in the trivial cases $(m, n) = (1, 3)$ or $(3, 1)$.

**365.** *[22]* (*Motley dissections.*) Many of the most interesting decompositions of an $m \times n$ rectangle involve strictly reduced patterns whose subrectangles $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i)$ satisfy the extra condition

$$(a_i, b_i) \ne (a_j, b_j) \quad \text{and} \quad (c_i, d_i) \ne (c_j, d_j) \quad \text{when } i \ne j.$$

<!-- [Vol. 4B | Book Page 171 | PDF Page 191] -->
<a id="page-171"></a>

Thus no two subrectangles are cut off by the same pair of horizontal or vertical lines. The smallest such "motley dissections" are the $3 \times 3$ pinwheels, $\boxplus$ and $\boxplus$, which are considered to be essentially the same because they are mirror images of each other. There are eight essentially distinct motley rectangles of size $4 \times n$, namely

![Exercise 365 eight essentially distinct motley rectangles of size 4 x n](../../assets/vol4b/fig_07_2_2_1_ex365_motley.png)

The two $4 \times 4$s can each be drawn in 8 different ways, under rotations and reflections. Similarly, most of the $4 \times 5$s can be drawn in 4 different ways. But the last two have only two forms, because they're symmetric under $180^\circ$ rotation. (And the last two are actually equivalent, if we swap the two $x$ coordinates in the middle.)

Design an exact cover problem by which Algorithm M will discover all of the motley dissections of an $m \times n$ rectangle, given $m$ and $n$. (When $m = n = 4$ the algorithm should find $8 + 8$ solutions; when $m = 4$ and $n = 5$ it should find $4 + 4 + 4 + 4 + 2 + 2$.)

► **366.** *[25]* Improve the construction of the previous exercise by taking advantage of symmetry to cut the number of solutions in half. (When $m = 4$ there will now be $4 + 4$ solutions when $n = 4$, and $2 + 2 + 2 + 2 + 1 + 1$ when $n = 5$.) *Hint:* A motley dissection is never identical to its left-right reflection, so we needn't visit both.

**367.** *[20]* The *order* of a motley dissection is the number of subrectangles it has. There are no motley dissections of order six. Show, however, that there are $m \times m$ motley dissections of order $2m - 1$ and $m \times (m + 1)$ motley dissections of order $2m$, for all $m > 3$.

**368.** *[M21]* (H. Postl, 2017.) Show that an $m \times n$ motley dissection of order $t$ can exist only if $n < 2t/3$. *Hint:* Consider adjacent subrectangles.

**369.** *[21]* An $m \times n$ motley dissection must have order less than $\binom{m+1}{2}$, because only $\binom{m+1}{2} - 1$ intervals $[a_i \mathinner{\ldotp\ldotp} b_i)$ are permitted. What is the maximum order that's actually achievable by an $m \times n$ motley dissection, for $m = 5$, $6$, and $7$?

► **370.** *[23]* Explain how to generate all of the $m \times n$ motley dissections that have $180^\circ$-rotational symmetry, as in the last two examples of exercise 365, by modifying the construction of exercise 366. (In other words, if $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ is a subrectangle of the dissection, its complement $[m - b \mathinner{\ldotp\ldotp} m - a) \times [n - d \mathinner{\ldotp\ldotp} n - c)$ must also be one of the subrectangles, possibly the same one.) How many such dissections have size $8 \times 16$?

**371.** *[24]* Further symmetry is possible when $m = n$ (as in exercise 365's pinwheel).
- **a)** Explain how to generate all of the $n \times n$ motley dissections that have $90^\circ$-rotational symmetry. This means that $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ implies $[c \mathinner{\ldotp\ldotp} d) \times [n - b \mathinner{\ldotp\ldotp} n - a)$.
- **b)** Explain how to generate all of the $n \times n$ motley dissections that are symmetric under reflection about both diagonals. This means that $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d)$ implies $[c \mathinner{\ldotp\ldotp} d) \times [a \mathinner{\ldotp\ldotp} b)$ and $[n - d \mathinner{\ldotp\ldotp} n - c) \times [n - b \mathinner{\ldotp\ldotp} n - a)$, hence $[n - b \mathinner{\ldotp\ldotp} n - a) \times [n - d \mathinner{\ldotp\ldotp} n - c)$.
- **c)** What's the smallest $n$ for which symmetric solutions of type (b) exist?

► **372.** *[M35]* (*Floorplans.*) If a rectangle decomposition satisfies the tatami condition — "no four rectangles meet" — it's often called a *floorplan*, and its subrectangles are called *rooms*. The line segments that delimit rooms are called *bounds*. Four possibilities arise when room $r$ is adjacent to bound $s$: Either $s \downarrow r$, $r \to s$, $r \downarrow s$, or $s \to r$, meaning respectively that the top, right, bottom, or left boundary of $r$ is part of $s$.

For example, the floorplans shown on the next page have 10 rooms $\{\text{A}, \text{B}, \dots, \text{J}\}$, $7 + 6$ bounds $\{h_0, \dots, h_6, v_0, \dots, v_5\}$, and the following adjacencies: $h_0 \downarrow \text{A} \downarrow h_3 \downarrow \text{D} \downarrow h_5 \downarrow \text{E} \downarrow h_6$, $h_0 \downarrow \text{B} \downarrow h_1 \downarrow \text{C} \downarrow h_3 \downarrow \text{F} \downarrow h_6$, $h_1 \downarrow \text{G} \downarrow h_2 \downarrow \text{H} \downarrow h_4 \downarrow \text{I} \downarrow h_6$, $h_2 \downarrow \text{J} \downarrow h_6$; $v_0 \to \text{A} \to v_1 \to \text{B} \to v_5$, $v_1 \to \text{C} \to v_3 \to \text{H} \to v_4$, $v_0 \to \text{D} \to v_2 \to \text{F} \to v_3 \to \text{G} \to v_5$, $v_0 \to \text{E} \to v_2$, $v_3 \to \text{I} \to v_4 \to \text{J} \to v_5$.

<!-- [Vol. 4B | Book Page 172 | PDF Page 192] -->
<a id="page-172"></a>

![Exercise 372 four equivalent floorplans](../../assets/vol4b/fig_07_2_2_1_ex372_floorplans.png)

Two floorplans with the same adjacencies are considered to be equivalent. Thus, all four of the floorplans above are essentially the same, even though they look rather different: In particular, room $\text{C}$ needn't overlap room $\text{D}$; we require only $\text{C} \downarrow h_3 \downarrow \text{D}$.
- **a)** Let $r \Downarrow r'$ mean that $r = r_0 \downarrow s_0 \downarrow r_1 \downarrow \dots \downarrow s_{k-1} \downarrow r_k = r'$ for some $k > 0$; define $r \Rightarrow r'$ similarly. Prove that $[r \Downarrow r'] + [r \Rightarrow r'] + [r' \Downarrow r] + [r' \Rightarrow r] = 1$, when $r \ne r'$. *Hint:* Every floorplan has unique diagonal and antidiagonal equivalents, as shown.
- **b)** A *twin tree* is a data structure whose nodes $v$ have four pointer fields, $\texttt{L0}(v)$, $\texttt{R0}(v)$, $\texttt{L1}(v)$, $\texttt{R1}(v)$. It defines two binary trees $T_0$ and $T_1$ on the nodes, where $T_\theta$ is rooted at $\texttt{ROOT}\theta$ and has child links $(\texttt{L}\theta, \texttt{R}\theta)$. These two trees satisfy $\text{inorder}(T_0) = \text{inorder}(T_1) = v_1\dots v_n$; $\texttt{R0}(v_k) = \Lambda \Longleftrightarrow \texttt{R1}(v_k) \ne \Lambda$, for $1 \le k < n$.

  For each room $r$, if $r$'s top left corner is a $\top$ junction, set $\texttt{L0}(r) \leftarrow \Lambda$ and $\texttt{L1}(r) \leftarrow r'$, where $r'$ is the room opposite $r$ in that corner; otherwise reverse the roles of $\texttt{L0}$ and $\texttt{L1}$. Similarly, set $\texttt{R0}(r) \leftarrow \Lambda$ and $\texttt{R1}(r) \leftarrow r'$ if the bottom right corner of $r$ is a $\dashv$ junction, or vice versa otherwise. (Use $r' = \Lambda$ at extreme corners.) Also set $\texttt{ROOT0}$ and $\texttt{ROOT1}$ to the bottom-left and top-right rooms. Show that a twin tree is created, convenient for representing this floorplan.

**373.** *[26]* A "perfectly decomposed rectangle" of order $t$ is a faultfree dissection of a rectangle into $t$ subrectangles $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i)$ such that the $2t$ dimensions $b_1 - a_1$, $d_1 - c_1$, $\dots$, $b_t - a_t$, $d_t - c_t$ are distinct. For example, five rectangles of sizes $1 \times 2$, $3 \times 7$, $4 \times 6$, $5 \times 10$, and $8 \times 9$ can be assembled to make the perfectly decomposed $13 \times 13$ square shown here. What are the *smallest possible* perfectly decomposed squares of orders $5$, $6$, $7$, $8$, $9$, and $10$, having integer dimensions?

![Exercise 373 perfectly decomposed 13 x 13 square](../../assets/vol4b/fig_07_2_2_1_ex373_square.png)

**374.** *[M28]* An "incomparable dissection" of order $t$ is a decomposition of a rectangle into $t$ subrectangles, none of which will fit inside another. In other words, if the heights and widths of the subrectangles are respectively $h_1 \times w_1$, $\dots$, $h_t \times w_t$, we have neither $(h_i \le h_j \text{ and } w_i \le w_j)$ nor $(h_i \le w_j \text{ and } w_i \le h_j)$ when $i \ne j$.
- **a)** True or false: An incomparable dissection is perfectly decomposed.
- **b)** True or false: The reduction of an incomparable dissection is motley.
- **c)** True or false: The reduction of an incomparable dissection can't be a pinwheel.
- **d)** Prove that every incomparable dissection of order $\le 7$ reduces to the first $4 \times 4$ motley dissection in exercise 365; and its seven regions can be labeled as shown, with $h_7 < h_6 < \dots < h_2 < h_1$ and $w_1 < w_2 < \dots < w_6 < w_7$.

![Exercise 374d 7-region motley dissection](../../assets/vol4b/fig_07_2_2_1_ex374d_motley.png)

- **e)** Suppose the reduction of an incomparable dissection is $m \times n$, and suppose its regions have been labeled $\{1, \dots, t\}$. Then there are numbers $x_1$, $\dots$, $x_n$, $y_1$, $\dots$, $y_m$ such that the widths are sums of the $x$'s and the heights are sums of the $y$'s. (For example, in (d) we have $w_2 = x_1$, $h_2 = y_1 + y_2 + y_3$, $w_7 = x_2 + x_3 + x_4$, $h_7 = y_1$, etc.) Prove that such a dissection exists with $w_1 < w_2 < \dots < w_t$ if and only if the linear inequalities $w_1 < w_2 < \dots < w_t$ have a positive solution $(x_1, \dots, x_n)$ and the linear inequalities $h_1 > h_2 > \dots > h_t$ have a positive solution $(y_1, \dots, y_m)$.

<!-- [Vol. 4B | Book Page 173 | PDF Page 193] -->
<a id="page-173"></a>

**375.** *[M29]* Among all the incomparable dissections of order (a) seven and (b) eight, restricted to integer sizes, find the rectangles with the smallest possible semiperimeter (height plus width). Also find the smallest possible *squares* that have incomparable dissections in integers. *Hint:* Show that there are $2^t$ potential ways to mix the $h$'s with the $w$'s, preserving their order; and find the smallest semiperimeter for each of those cases.

► **376.** *[M25]* Find seven *different* rectangles of area $1/7$ that can be assembled into a square of area $1$, and prove that the answer is unique.

**377.** *[M28]* Two rectangles of shapes $h \times w$ and $h' \times w'$ can be *concatenated* to form a larger rectangle of size $(h + h') \times w$ if $w = w'$, or of size $h \times (w + w')$ if $h = h'$.
- **a)** Given a set $S$ of rectangle shapes, let $\Lambda(S)$ be the set of all shapes that can be made from the elements of $S$ by repeated concatenation. Describe $\Lambda(\{1 \times 2, 3 \times 1\})$.
- **b)** Find the smallest $S \subseteq T$ such that $T \subseteq \Lambda(S)$, where $T = \{h \times w \mid 1 < h < w\}$.
- **c)** What's the smallest $S$ with $\Lambda(S) = \{h \times w \mid h, w > 1 \text{ and } hw \bmod 8 = 0\}$?
- **d)** Given $m$ and $n$, solve (c) with $\Lambda(S) = \{h \times w \mid h, w > m \text{ and } hw \bmod n = 0\}$.

► **378.** *[M30]* (*A finite basis theorem.*) Continuing exercise 377, prove that *any* set $T$ of rectangular shapes contains a finite subset $S$ such that $T \subseteq \Lambda(S)$.

► **379.** *[23]* What $h \times w$ rectangles can be packed with copies of the $\text{Q}$ pentomino? *Hint:* It suffices to find a finite basis for all such rectangles, using the previous exercise.

**380.** *[35]* Solve exercise 379 for the $\text{Y}$ pentomino.

**381.** *[20]* Show that $3n$ copies of the *disconnected* shape '$\square\quad\square\!\square\quad\square$' can pack a $12 \times n$ rectangle for all sufficiently large values of $n$.

► **382.** *[18]* There's a natural way to extend the idea of motley dissection to three dimensions, by subdividing an $l \times m \times n$ cuboid into subcuboids $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i) \times [e_i \mathinner{\ldotp\ldotp} f_i)$ that have no repeated intervals $[a_i \mathinner{\ldotp\ldotp} b_i)$ or $[c_i \mathinner{\ldotp\ldotp} d_i)$ or $[e_i \mathinner{\ldotp\ldotp} f_i)$.

For example, Scott Kim has discovered a remarkable motley $7 \times 7 \times 7$ cube consisting of 23 individual blocks, 11 of which are illustrated here. (Two of them are hidden behind the others.) The full cube is obtained by suitably placing a mirror image of these pieces in front, together with a $1 \times 1 \times 1$ cubie in the center.

![Exercise 382 Scott Kim's motley 7x7x7 cube](../../assets/vol4b/fig_07_2_2_1_ex382_kim_cube.png)

By studying this picture, show that Kim's construction can be defined by coordinate intervals $[a_i \mathinner{\ldotp\ldotp} b_i) \times [c_i \mathinner{\ldotp\ldotp} d_i) \times [e_i \mathinner{\ldotp\ldotp} f_i)$, with $0 \le a_i, b_i, c_i, d_i, e_i, f_i \le 7$ for $1 \le i \le 23$, in such a way that the pattern is symmetrical under the transformation $xyz \mapsto \bar{y}\bar{z}\bar{x}$. In other words, if $[a \mathinner{\ldotp\ldotp} b) \times [c \mathinner{\ldotp\ldotp} d) \times [e \mathinner{\ldotp\ldotp} f)$ is one of the subcuboids, so is $[7 - d \mathinner{\ldotp\ldotp} 7 - c) \times [7 - f \mathinner{\ldotp\ldotp} 7 - e) \times [7 - b \mathinner{\ldotp\ldotp} 7 - a)$.

**383.** *[29]* Use exercise 382 to construct a perfectly decomposed $92 \times 92 \times 92$ cube, consisting of 23 subcuboids that have 69 distinct integer dimensions. (See exercise 373.)

**384.** *[24]* By generalizing exercises 365 and 366, explain how to find *every* motley dissection of an $l \times m \times n$ cuboid, using Algorithm M. *Note:* In three dimensions, the strictness condition '$(a_i, b_i) \ne (0, m)$ and $(c_i, d_i) \ne (0, n)$' of exercise 362 should become

$$[(a_i, b_i) = (0, l)] + [(c_i, d_i) = (0, m)] + [(e_i, f_i) = (0, n)] \le 1.$$

What are the results when $l = m = n = 7$?

**385.** *[M36]* (H. Postl, 2017.) Arbitrarily large motley cuboids can be constructed by repeatedly nesting one motley cuboid within another (see answer 367). Say that a motley cuboid is *primitive* if it doesn't contain a nested motley subcuboid.

Do primitive motley cuboids of size $l \times m \times n$ exist only when $l = m = n = 7$?

<!-- [Vol. 4B | Book Page 174 | PDF Page 194] -->
<a id="page-174"></a>

► **386.** *[M34]* A polyomino can have eight different types of symmetry:

![Exercise 386 eight types of polyomino symmetry](../../assets/vol4b/fig_07_2_2_1_ex386_symmetry.png)

(Case (i) is often called 8-fold symmetry; case (iii) is often called central symmetry; case (vi) is often called left-right symmetry. Cases (ii), (iv), (v) are 4-fold symmetries; cases (ii) and (iii) are rotation symmetries; cases (iv)–(vii) are reflection symmetries.) In each case an $n$-omino of that symmetry type has been shown, where $n$ is minimum.

How many symmetry types can a polyiamond or polyhex have? Give example $n$-iamonds and $n$-hexes of each type, where $n$ is minimum.

► **387.** *[M36]* Continuing exercise 386, how many symmetry types can a polycube have? Give an example of each type, using the minimum number of cubies. (Note that mirror reflection is *not* a legal symmetry for a polycube; $\text{L-twist} \ne \text{R-twist}$!)

### EXERCISES — Third Set

The following exercises are based on several intriguing logic puzzles that have recently become popular: futoshiki, kenken, masyu, slitherlink, kakuro, etc. Like sudoku, these puzzles typically involve a hidden pattern, for which only partial information has been revealed. The point of each exercise is usually to set up an appropriate exact cover problem, and to use it either to solve such a puzzle or to create new ones.

► **388.** *[21]* The goal of a *futoshiki* puzzle is to deduce the entries of a secret latin square, given only two kinds of hints: A "strong clue" is an explicit entry; a "weak clue" is a greater-than relation between neighboring entries. The entries are the numbers $1$ to $n$, where $n$ is usually $5$ as in the following examples:

![Exercise 388 futoshiki puzzles (a), (b), (c)](../../assets/vol4b/fig_07_2_2_1_ex388_futoshiki.png)

Solve these puzzles by hand, using sudoku-like principles.

**389.** *[20]* Sketch a simple algorithm that finds simple lower and upper bounds for each entry that is part of a weak clue in a futoshiki puzzle, by repeatedly using the rule that $a \le x < y \le b$ implies $x \le b - 1$ and $y \ge a + 1$. (Your algorithm shouldn't attempt to give the best possible bounds; that would solve the puzzle! But it should deduce the values of five entries in puzzle (a) of exercise 388, as well as entry $(4, 2)$ of puzzle (b).)

► **390.** *[21]* Show that every futoshiki puzzle is a special case of an exact cover problem. In fact, show that every such puzzle can be formulated in at least two different ways:
- **a)** Use a *pairwise ordering trick* analogous to (25) or (26), to encode the weak clues.
- **b)** Use *color controls* to formulate an XCC problem suitable for Algorithm C.

**391.** *[20]* A futoshiki puzzle is said to be *valid* if it has exactly one solution. Use Algorithm X to generate all possible $5 \times 5$ latin squares. Explain why many of them can't be the solution to a valid futoshiki puzzle unless it has at least one strong clue.

<!-- [Vol. 4B | Book Page 175 | PDF Page 195] -->
<a id="page-175"></a>

► **392.** *[25]* There are $2^6 \binom{40}{6} = 245656320$ ways to construct a $5 \times 5$ futoshiki puzzle that has six weak clues and no strong ones. How many of them (a) are valid? (b) have no solutions? (c) have more than one solution? Also refine those counts, by considering how many such puzzles of types (a), (b), and (c) have at least one "long path" $p < q < r < s < t$ (like the path that's present in exercise 388(a)). Give an example of each case.

**393.** *[25]* There are $5^6 \binom{25}{6} = 2767187500$ ways to construct a $5 \times 5$ futoshiki puzzle that has six strong clues and no weak ones. How many of them (a) are valid? (b) have no solutions? (c) have more than one solution? Give an example of each case.

**394.** *[29]* Show that every $5 \times 5$ futoshiki puzzle that has only five clues — strong, weak, or a mixture of both — has at least four solutions. Which puzzles attain this minimum?

**395.** *[25]* Continuing exercise 391, find a $5 \times 5$ latin square that cannot be the solution to a valid futoshiki puzzle unless at least *three* strong clues have been given.

► **396.** *[25]* Inspired by exercise 388(c), construct a valid $9 \times 9$ futoshiki puzzle whose diagonal contains the strong clues $(3, 1, 4, 1, 5, 9, 2, 6, 5)$ in that order. Every *other* clue should be a weak '$<$' — not a '$>$', not a '$\wedge$', not a '$\vee$'.

► **397.** *[30]* (*Save the sheep.*) Given a grid in which some of the cells are occupied by sheep, the object of this puzzle is to construct a fence that keeps all the sheep on one side. The fence must begin and end at the edge of the grid, and it must follow the grid lines without visiting any point twice. Furthermore, *exactly two edges of each sheep's square should be part of the fence*. For example, consider the following $5 \times 5$ grids:

![Exercise 397 Save the sheep 5x5 grids](../../assets/vol4b/fig_07_2_2_1_ex397_sheep.png)

The four sheep on the left can be "saved" only with the fence shown in the middle. Once you understand why, you'll be ready to save the four sheep on the right.
- **a)** Explain how Algorithm C can help to solve puzzles like this, by showing that every solution satisfies a certain XCC problem. *Hint:* Imagine "coloring" each square with $0$ or $1$, with $1$ indicating the cells on the sheep's side of the fence.
- **b)** Devise an interesting $8 \times 8$ puzzle that has a unique solution and at most 10 sheep.

**398.** *[23]* (*KenKen*®.) A secret latin square whose entries are $\{1, 2, \dots, n\}$ can often be deduced by means of arithmetic. A kenken puzzle specifies the sum, difference, product, or quotient of the entries in each of its "cages," which are groups of cells indicated by heavy lines, as in the following examples:

![Exercise 398 KenKen puzzles (a), (b), (c)](../../assets/vol4b/fig_07_2_2_1_ex398_kenken.png)

(When the operation is '$-$' or '$\div$', the cage must have just two cells. A one-cell cage simply states its contents, without any operation; hence its solution is a no-brainer.)

Cages look rather like the boxes of jigsaw sudoku (see (34)); but in fact the rules are quite different: Two entries of the same cage can be equal, if they belong to

<!-- [Vol. 4B | Book Page 176 | PDF Page 196] -->
<a id="page-176"></a>

different rows and different columns. For example, the '$9\times$' in (a) can be achieved only by multiplying the three entries $\{1, 3, 3\}$; hence there's exactly one way to fill that cage.

Solve (a), (b), (c) by hand. Show that one of them is actually *not* a valid puzzle.

► **399.** *[22]* How can all solutions to a kenken puzzle be obtained with Algorithm C?

**400.** *[21]* Many clues of a kenken puzzle often turn out to be redundant, in the sense that the contents of one cage might be fully determined by the clues from other cages. For example, it turns out that any one of the clues in puzzle 398(a) could actually be omitted, without permitting a new solution.

Find all subsets of those 11 clues that suffice to determine a unique latin square.

**401.** *[22]* Find all $4 \times 4$ kenken puzzles whose unique solution is the latin square shown at the right, and whose cages all have two cells. Furthermore, there should be exactly two cages for each of the four operations $+$, $-$, $\times$, $\div$.

$$\begin{matrix}
1234 \\
2143 \\
4312 \\
3421
\end{matrix}$$

**402.** *[24]* Solve this $12 \times 12$ kenken puzzle, using hexadecimal digits from $\texttt{1}$ to $\texttt{C}$:

The five-cell cages of this puzzle have multiplicative clues, associated with the names of the twelve pentominoes:

$$\begin{aligned}
\text{O},\;& 9240\times \\
\text{P},\;& 5184\times \\
\text{Q},\;& 3168\times \\
\text{R},\;& 720\times \\
\text{S},\;& 15840\times \\
\text{T},\;& 19800\times \\
\text{U},\;& 10560\times \\
\text{V},\;& 4032\times \\
\text{W},\;& 1620\times \\
\text{X},\;& 5040\times \\
\text{Y},\;& 576\times \\
\text{Z},\;& 17248\times
\end{aligned}$$

![Exercise 402 12x12 hexadecimal kenken puzzle](../../assets/vol4b/fig_07_2_2_1_ex402_kenken12.png)

► **403.** *[31]* Inspired by exercises 398(a) and 398(c), construct a valid $9 \times 9$ kenken puzzle whose clues exactly match the decimal digits of $\pi$, for as many places as you can.

► **404.** *[25]* (*Hidato*®.) A "hidato solution" is an $m \times n$ matrix whose entries are a permutation of $\{1, 2, \dots, mn\}$ for which the cells containing $k$ and $k + 1$ are next to each other, either horizontally, vertically, or diagonally, for $1 \le k < mn$. (In other words, it specifies a Hamiltonian path of king moves on an $m \times n$ board.) A "hidato puzzle" is a subset of those numbers, which uniquely determines the others; the solver is supposed to recreate the entire path from the given clues.

![Exercise 404 Hidato puzzle steps (i), (ii), (iii), (iv)](../../assets/vol4b/fig_07_2_2_1_ex404_hidato.png)

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
\phantom{0} & \phantom{0} & \phantom{0} & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
\phantom{0} & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
\phantom{0} & 4 & 2 & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
\phantom{0} & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
\phantom{0} & 3 & 14 & 1 \\ \hline
4 & \phantom{0} & 2 & \phantom{0} \\ \hline
5 & 9 & \phantom{0} & \phantom{0} \\ \hline
6 & \phantom{0} & 8 & \phantom{0} \\ \hline
\end{array} &
\begin{array}{|c|c|c|c|}
\hline
16 & 3 & 14 & 1 \\ \hline
4 & 15 & 2 & 13 \\ \hline
5 & 9 & 10 & 12 \\ \hline
6 & 7 & 8 & 11 \\ \hline
\end{array} \\[24pt]
\text{(i)} & \text{(ii)} & \text{(iii)} & \text{(iv)}
\end{array}$$

For example, consider the $4 \times 4$ puzzle (i). There's only one place to put '$2$'. Then there are two choices for '$4$'; but one of them blocks the upper left corner (see (ii)), so we must choose the other. Similarly, '$6$' must not block any corner. Therefore (iii) is forced; and it's easy to fill in all of the remaining blanks, thereby obtaining solution (iv).

Explain how to encode such puzzles for solution by Algorithm C.

<!-- [Vol. 4B | Book Page 177 | PDF Page 197] -->
<a id="page-177"></a>

**405.** *[21]* The preceding exercise needs a subroutine to determine the endpoints of all simple paths of lengths $1$, $2$, $\dots$, $L$ from a given vertex $v$ in a given graph. That problem is NP-hard; but sketch an algorithm that works well for small $L$ in small graphs.

**406.** *[16]* Show that the following hidato puzzle isn't as hard as it might look at first:

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
19 & 52 & 53 & 54 & 4 & 62 & 63 & 64 \\ \hline
20 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 1 \\ \hline
21 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 60 \\ \hline
41 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 59 \\ \hline
31 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 58 \\ \hline
32 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 9 \\ \hline
33 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 10 \\ \hline
35 & 34 & 37 & 28 & 27 & 26 & 11 & 12 \\ \hline
\end{array}$$

► **407.** *[20]* Here's a curious $4 \times 8$ array that is consistent with 52 hidato solutions:

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
\phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} \\ \hline
22 & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & 12 \\ \hline
\phantom{00} & 29 & \phantom{00} & 26 & 16 & 8 & 3 & \phantom{00} \\ \hline
\phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} \\ \hline
\end{array}$$

Change it to a valid hidato puzzle, by adding one more clue.

**408.** *[28]* (N. Beluhov.) Construct $6 \times 6$ hidato puzzles that have (a) only five clues; (b) at least eighteen clues, all of which are necessary.

► **409.** *[30]* Can the first 10 clues of a $10 \times 10$ hidato puzzle be the first 20 digits of $\pi$?

**410.** *[22]* (*Slitherlink.*) Another addictive class of puzzles is based on finding closed paths or "loops" in a given graph, when the allowable cycles must satisfy certain constraints. For instance, a slitherlink puzzle prescribes the *number of loop edges* that surround particular cells of a rectangular grid, as in diagram (i) below.

The first step in solving puzzle (i) is to note where the secret edges are definitely absent or definitely present. The $\texttt{0}$s prohibit not only the edges immediately next to them but also a few more, because the path can't enter a dead end. Conversely, the $\texttt{3}$ forces the path to go through the upper left corner; we arrive at situation (ii):

![Exercise 410 Slitherlink steps (i)-(v)](../../assets/vol4b/fig_07_2_2_1_ex410_slitherlink_steps.png)

Some experimentation now tells us which edge must go with the lower $\texttt{1}$. We must not form two loops, as in (iii) or (iv). And hurrah: There's a unique solution, (v).

Which of the following $5 \times 5$ slitherlink diagrams are valid puzzles? Solve them.

![Exercise 410 5x5 Slitherlink diagrams (a)-(d)](../../assets/vol4b/fig_07_2_2_1_ex410_slitherlink_abcd.png)

**411.** *[20]* True or false: A slitherlink diagram with a numeric clue given in every cell always has at most one solution. *Hint:* Consider the $2 \times 2$ case.

<!-- [Vol. 4B | Book Page 178 | PDF Page 198] -->
<a id="page-178"></a>

► **412.** *[22]* A "weak solution" to a slitherlink diagram is a set of edges that obeys the numeric constraints, and touches every vertex of the grid either twice or not at all; but it may form arbitrarily many loops. For example, the diagram of exercise 410(i) has six weak solutions, three of which are shown in 410(iii), (iv), and (v).

Show that there's a nice way to obtain all the weak solutions of a given diagram, by formulating a suitable XCC problem. *Hint:* Think of the edges as constructed from tiles centered at the vertices, and use even/odd coordinates as in answer 133.

► **413.** *[30]* Explain how to modify Algorithm C so that the construction of exercise 412 will produce only the true "single-loop" solutions. Your modified algorithm shouldn't be specific to slitherlink; it should apply also to masyu and other loop-discovery puzzles.

**414.** *[25]* The "strongest possible" answer to exercise 413 would cause the modified Algorithm C to backtrack as soon as the current choice of edge colors is incompatible with any single loop. Show that the algorithm in that answer is *not* as strong as possible, by examining its behavior on the puzzle at the right.

![Exercise 414 Slitherlink puzzle](../../assets/vol4b/fig_07_2_2_1_ex414_slitherlink.png)

► **415.** *[M33]* Exactly $5 \cdot (2^{25} - 1)$ nonempty slitherlink diagrams of size $5 \times 5$ are "homogeneous," in the sense that all of their clues involve the same digit $d \in \{0, 1, 2, 3, 4\}$. (See exercise 410(a)–(d).) How many of them are valid puzzles? What are the minimum and maximum number of clues, for each $d$, in puzzles that contain no redundant clues?

**416.** *[M30]* For each $d \in \{0, 1, 2, 3, 4\}$, construct valid $n \times n$ slitherlink diagrams whose nonblank clues are all equal to $d$, for infinitely many $n$.

**417.** *[M46]* (N. Beluhov, 2018.) Exercise 410(a, b, d) illustrates three homogeneous slitherlink puzzles that are valid for exactly the same pattern of nonblank clues. Do infinitely many such square puzzles exist?

**418.** *[M29]* An $m \times n$ slitherlink diagram is said to be *symmetrical* if cells $(i, j)$ and $(m - 1 - i, n - 1 - j)$ are both blank or both nonblank, for $0 \le i < m$ and $0 \le j < n$. (Many grid-based puzzles obey this oft-unwritten rule.)
- **a)** There are exactly $6^{25} \approx 2.8 \times 10^{19}$ slitherlink diagrams of size $5 \times 5$, since each of the 25 cells can contain either '$\texttt{0}$', '$\texttt{1}$', '$\texttt{2}$', '$\texttt{3}$', '$\texttt{4}$', or '$\texttt{ }$'. How many of those diagrams are symmetrical?
- **b)** How many of the symmetric diagrams in (a) are valid puzzles?
- **c)** How many of those valid puzzles are *minimal*, in the sense that the deletion of nonblank clues in $(i, j)$ and $(4 - i, 4 - j)$ would make the solution nonunique?
- **d)** What is the minimum number of clues in a valid $5 \times 5$ symmetrical puzzle?
- **e)** What is the maximum number of clues in a minimal $5 \times 5$ symmetrical puzzle?

**419.** *[30]* What surprise is concealed in the following symmetrical slitherlink puzzle?

![Exercise 419 symmetrical Slitherlink puzzle](../../assets/vol4b/fig_07_2_2_1_ex419_slitherlink.png)

<!-- [Vol. 4B | Book Page 179 | PDF Page 199] -->
<a id="page-179"></a>

**420.** *[M22]* Consider an $m \times n$ slitherlink with $m$ and $n$ odd, having $\texttt{2}$s in the pattern

![Exercise 420 Slitherlink pattern of 2s](../../assets/vol4b/fig_07_2_2_1_ex420_slitherlink2s.png)

(and possibly other clues). Show that there's no solution if $m \bmod 4 = n \bmod 4 = 1$.

► **421.** *[20]* (*Masyu.*) A masyu ("evil influence") puzzle, like slitherlink, conceals a hidden loop of straight segments. But there are two important differences. First, the loop passes through the *centers* of grid cells, instead of following the edges. Second, no numerical quantities are involved; the clues are entirely visual and geometrical.

Clues appear in *circles* through which the loop must pass: (i) The path must *turn* $90^\circ$ at every black circle; but it must travel *straight* through the two neighboring cells just before and after turning. (ii) The path must *not* turn $90^\circ$ when it goes through a white circle; and it must *not* travel straight through the two neighboring cells just before and after not turning. (Thus it must actually turn, at one or both of those cells. We get at least one turn per clue, and at least one straight segment.)

Consider, for example, a $5 \times 5$ puzzle with a black clue in cell 02, and with white clues in cells 13, 30, 32, and 43 as shown. The loop clearly will have to include the subpaths $20 \text{ --- } 30 \text{ --- } 40 \text{ --- } 41$ and $42 \text{ --- } 43 \text{ --- } 44 \text{ --- } 34$ in some order. It also must include either $00 \text{ --- } 01 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$ or $04 \text{ --- } 03 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$, because of the black clue. But the latter alternative is impossible, because it leaves no way to go straight through the white clue in 13. Thus $10 \text{ --- } 00 \text{ --- } 01 \text{ --- } 02 \text{ --- } 12 \text{ --- } 22$ is forced; and also $23 \text{ --- } 13 \text{ --- } 03 \text{ --- } 04 \text{ --- } 14 \text{ --- } 24 \text{ --- } 34$. (We couldn't go $24 \text{ --- } 23$, because that would close the loop prematurely.) The rest of the path now sort of falls into place.

![Exercise 421 5x5 Masyu puzzle and partial loop](../../assets/vol4b/fig_07_2_2_1_ex421_masyu.png)

Show that one of the clues in this example puzzle is actually redundant. But if any of the other four clues are absent, show that alternative solutions are possible.

**422.** *[21]* Show that the "weak solutions" to any given masyu puzzle are the solutions to an easily constructed XCC problem, by adapting the solution of exercise 412.

► **423.** *[M25]* For each of the $(m - 1)n + m(n - 1)$ potential edges $e$ in the solution of an $m \times n$ masyu puzzle, let $x_e$ be the Boolean variable '$[e \text{ is present}]$'. The XCC problem constructed in exercise 422 is essentially a set of constraints on those variables.

Explain how to improve that construction dramatically, by exploiting the following special property that is enjoyed by masyu puzzles: Let $N$, $S$, $E$, and $W$ be the edges leading out of a cell that holds a clue. If the clue is black, we have $N = {\sim}S$ and $E = {\sim}W$; if the clue is white, we have $N = S$, $E = W$, and $E = {\sim}N$. (Thus every clue reduces the number of independent variables by at least 2.)

► **424.** *[36]* Make an exhaustive study of $6 \times 6$ masyu, and gather whatever statistics you think are particularly interesting. For example, how many of the $3^{36} \approx 1.5 \times 10^{17}$ ways to place white or black clues lead to a valid puzzle? Which of the valid puzzles have the fewest clues? the most clues? the shortest loops? the longest loops? only white clues? only black clues? How many of those puzzles are *minimal*, in the sense that none of their clues can be removed without allowing a new solution?

How many of the $2^{36} \approx 6.9 \times 10^{10}$ ways to occupy cells occur as the pattern of white clues in a valid puzzle? How many of them occur as the pattern of black clues? How many puzzles remain valid when white and black are interchanged? Which $6 \times 6$ masyu puzzle do you think is most difficult to solve?

<!-- [Vol. 4B | Book Page 180 | PDF Page 200] -->
<a id="page-180"></a>

**425.** *[28]* The solution to a masyu puzzle is composed of five kinds of "tiles": '$\ominus$', '$\bullet$', '$\boxminus$', '$\boxplus$', and blank. For example, the $3 \times 3$ solution shown here contains two tiles of each nonblank type.

![Exercise 425 3x3 Masyu solution](../../assets/vol4b/fig_07_2_2_1_ex425_masyu_tiles.png)

Find $4 \times 4$, $5 \times 5$, and $6 \times 6$ puzzles whose unique solutions have exactly $k$ tiles of each nonblank type, for every possible $k$.

► **426.** *[31]* Obtain a valid masyu puzzle from diagram (i) below by changing each '$\circ$' clue into either '$\bigcirc$' or '$\bullet$'.

![Exercise 426 Masyu diagrams (i) and (ii)](../../assets/vol4b/fig_07_2_2_1_ex426_masyu_pi.png)

► **427.** *[25]* Design a $25 \times 25$ masyu puzzle by adding white clues (only) to diagram (ii) above. All of your clues should preserve the 8-fold symmetry of this pattern.

**428.** *[M28]* For infinitely many $n$, construct a valid $n \times n$ masyu puzzle with $O(n)$ clues whose loop goes through all four corner cells, where all clues are (a) black; (b) white.

**429.** *[21]* A closed path on a triangular grid may have "sharp turns," which change the direction by $120^\circ$, or "slack turns," which change the direction by $60^\circ$, or both. Therefore *triangular masyu* has three flavors of clues: '$\bullet$' for the sharp turns, '$\circ$' for the slack turns, and of course '$\bigcirc$' for the non-turns.
- **a)** Solve the following homogeneous triangular masyu puzzles:

![Exercise 429a homogeneous triangular masyu puzzles](../../assets/vol4b/fig_07_2_2_1_ex429a_trimasyu.png)

- **b)** The following patterns for triangular masyu are clearly impossible to solve. But show that each of them *is* solvable if the colors $\{\bigcirc, \circ, \bullet\}$ are suitably permuted:

![Exercise 429b triangular masyu patterns with permuted colors](../../assets/vol4b/fig_07_2_2_1_ex429b_trimasyu.png)

► **430.** *[26]* (*Kakuro.*) A kakuro puzzle is like a crossword puzzle, except that its "words" are blocks of two or more nonzero digits $\{1, 2, \dots, 9\}$, not strings of letters. The digits of each block must be distinct, and their *sum* is given as a clue. Every cell to be filled belongs to exactly one horizontal block and one vertical block.

For example, the mini-kakuro shown here has just three horizontal blocks and three vertical blocks. Notice that the desired sums are indicated to the immediate left or above each block; thus the first horizontal block is supposed to be filled with two digits that sum to $5$, so there are four possibilities: $14$, $23$, $32$, $41$. The first vertical block should sum to $6$; again there are four possibilities, this time $15$, $24$, $42$, $51$ (because $33$ is forbidden). The second horizontal block has three digits that should sum to $19$; it is considerably less constrained. Indeed, there are thirty ways to obtain 19-in-three, namely the permutations of $\{2, 8, 9\}$ or $\{3, 7, 9\}$ or $\{4, 6, 9\}$ or $\{4, 7, 8\}$ or $\{5, 6, 8\}$.

![Exercise 430 mini-kakuro puzzle](../../assets/vol4b/fig_07_2_2_1_ex430_minikakuro.png)

<!-- [Vol. 4B | Book Page 181 | PDF Page 201] -->
<a id="page-181"></a>

- **a)** Solve the puzzle. *Hint:* There's only one possibility for the lower right corner.
- **b)** Sketch a simple way to build a table of all suitable combinations of $n$-in-$k$, for $2 \le k \le 9$ and $2 \le n \le 45$. Which $n$ and $k$ have the most? *Hint:* Use bitmaps.
- **c)** *Generalized kakuro* is a related puzzle, for which each block of length $k$ has a specified set of combinations, chosen from among the $\binom{9}{k}$ possibilities (regardless of their sum). For example, suppose the three horizontal blocks of mini-kakuro must be filled respectively with permutations of $\{1, 3\}$, $\{3, 5\}$, or $\{5, 7\}$; $\{1, 3, 5\}$, $\{1, 7, 9\}$, $\{2, 4, 6\}$, $\{6, 8, 9\}$, or $\{7, 8, 9\}$; $\{2, 4\}$, $\{4, 6\}$, or $\{6, 8\}$; and require the same for the three vertical blocks. Find the unique solution to that puzzle.
- **d)** It would be easy to formulate kakuro as an XCC problem, as we did word squares in exercise 87, by simply giving one option for each possible placement of a block. But the resulting problem might be gigantic: For example, long blocks are not uncommon in kakuro, and each 9-digit block would have $9! = 362{,}880$ options(!). Show that generalized kakuro *can* be formulated efficiently as an XCC problem.

► **431.** *[30]* The inventor of kakuro, Jacob E. Funk of Manitoba (who always called his puzzles "Cross Sums"), published the following challenge on pages 50 and 66 of the August/September 1950 issue of *Dell Official Crossword Puzzles*:

![Exercise 431 Jacob E. Funk's 1950 Kakuro puzzle](../../assets/vol4b/fig_07_2_2_1_ex431_funk_kakuro.png)

Many ingenious constructions are present here; but unfortunately, he failed to realize that there is more than one solution. Find all solutions, and obtain a valid puzzle by repairing some of his original clues.

► **432.** *[M25]* We can't simply design new kakuro puzzles by randomly filling the blanks and using the resulting sums as the constraints, because the vast majority of feasible sums yield nonunique solutions. Verify this experimentally for the generic diagrams

![Exercise 432 generic Kakuro diagrams (a) and (b)](../../assets/vol4b/fig_07_2_2_1_ex432_generic_kakuro.png)

In each case determine the exact number of ways to fill the blanks, without repeated digits in any row or column, as well as exactly how many of those filled-in diagrams are uniquely reconstructible from their block sums. Consider also symmetry.

<!-- [Vol. 4B | Book Page 182 | PDF Page 202] -->
<a id="page-182"></a>

**433.** *[26]* Six of the sum-clues in this little kakuro diagram are unspecified:

![Exercise 433 Kakuro diagram with six unspecified clues](../../assets/vol4b/fig_07_2_2_1_ex433_kakuro_stars.png)

In how many ways can you obtain valid puzzles by specifying them?

**434.** *[30]* Exactly how many kakuro diagrams are possible in a $9 \times 9$ grid? (Every row and every column should contain at least one block of empty cells, except that the topmost row and leftmost column are completely black. All blocks must have length $\ge 2$. Empty cells needn't be rookwise connected.) What is the maximum number of blocks?

**435.** *[31]* Design a rectangular kakuro puzzle for which the blocks at the top of the solution are $31$, $41$, $59$, $26$, $53$, $58$, $97$ (the first fourteen digits of $\pi$).

► **436.** *[20]* (*Hitori.*) Let's wind up this potpourri of examples by considering a completely different combinatorial challenge. A hitori puzzle ("alone") is an $m \times n$ array in which we're supposed to cross elements out until three conditions are achieved:
- **i)** No row or column contains repeated elements.
- **ii)** Adjacent elements cannot be crossed out.
- **iii)** The remaining elements are rookwise connected.

For example, consider the $4 \times 5$ word rectangle ($\alpha$). Conditions (i) and (ii) can be satisfied in sixteen ways, such as ($\beta$) and ($\gamma$). But only ($\delta$) satisfies also (iii).

![Exercise 436 Hitori word rectangle examples (alpha), (beta), (gamma), (delta)](../../assets/vol4b/fig_07_2_2_1_ex436_hitori_skiff.png)

A crossed-out cell is said to be black; the other cells are white. While solving a hitori, it's helpful to *circle* an entry that is certain to become white. We can initially circle all the "seeds" — the entries that don't match any others in their row or column.

For example, puzzle ($\alpha$) has eight seeds. If we decide to blacken a cell, we immediately circle its neighbors (because they cannot also be black). Thus, for instance, we shouldn't cross out the $\texttt{E}$ in cell $(2, 4)$: That would circle the $\texttt{L}$ in $(2, 3)$, forcing the other $\texttt{L}$ to be black and cutting off the corner $\texttt{E}$ as in ($\beta$).

![Exercise 436 Hitori seeds circled](../../assets/vol4b/fig_07_2_2_1_ex436_hitori_seeds.png)

The precise value of a seed is immaterial to the puzzle; it can be replaced by any other symbol that differs from everything else in its row or column.

We say as usual that a hitori puzzle is *valid* if it has exactly one solution. Explain why (a) a valid hitori puzzle has exactly one solution with all seeds white; (b) a hitori puzzle that has a unique solution with all seeds white is valid if and only if all the seed cells *not* adjacent to black in that solution are "articulation points" for the set of white cells — that is, their removal would disconnect the whites. (See $(3, 1)$ and $(3, 2)$ in ($\delta$).)

► **437.** *[21]* A *weak solution* to a hitori puzzle is a solution for which all seeds are white, and for which properties (i) and (ii) of exercise 436 hold. Given a hitori puzzle, define an XCC problem whose solutions are precisely its weak solutions.

<!-- [Vol. 4B | Book Page 183 | PDF Page 203] -->
<a id="page-183"></a>

**438.** *[30]* Explain how to modify Algorithm C so that, when given an XCC problem from the construction in answer 437, it will produce only solutions that satisfy also the connectivity condition (iii). *Hint:* See exercise 413; also consider reachability.

**439.** *[M20]* Let $G$ be a graph on the vertices $V$. A *hitori cover* of $G$ is a set $U \subseteq V$ such that (i) $G \mid U$ is connected; (ii) if $v \notin U$ and $u \text{ --- } v$ then $u \in U$; (iii) if $u \in U$ and if $v \in U$ for all $u \text{ --- } v$, then $G \mid (U \setminus u)$ is not connected.
- **a)** Describe a hitori cover in terms of standard graph theory terminology.
- **b)** Show that the solution of a valid hitori puzzle is a hitori cover of $P_m \mathbin{\square} P_n$.

**440.** *[21]* True or false: If the letter $\texttt{A}$ occurs exactly twice in the top row of a valid hitori puzzle, exactly one of those occurrences will survive in the solution.

**441.** *[18]* Describe every valid hitori puzzle of size $1 \times n$ on a $d$-letter alphabet.

► **442.** *[M33]* Enumerate all hitori covers of $P_m \mathbin{\square} P_n$, for $1 \le m \le n \le 9$.

► **443.** *[M30]* Prove that an $m \times n$ hitori cover has at most $(mn + 2)/3$ black cells.

**444.** *[M27]* Can a valid $n \times n$ hitori puzzle involve fewer than $2n/3$ distinct elements? Construct a valid puzzle of size $3k \times 3k$, using only the elements $\{0, 1, \dots, 2k\}$.

► **445.** *[M22]* It's surprisingly difficult to construct a valid hitori puzzle that has no seeds. In fact, there are no $n \times n$ examples for $n \le 9$ except when $n = 6$. But it turns out that quite a few seedless $6 \times 6$ hitori puzzles do exist.

Consider the five hitori covers below. Determine, for each of them, the exact number of valid hitori puzzles with no seeds, having that pattern of white and black cells as the solution. *Hint:* In some cases the answer is zero.

![Exercise 445 five 6x6 hitori covers (i)-(v)](../../assets/vol4b/fig_07_2_2_1_ex445_hitori_covers.png)

► **446.** *[24]* The digits of $e$, $2.718281828459045\dots$, are well known to have a curious repeating pattern. In fact, the first 25 digits actually define a valid $5 \times 5$ hitori puzzle! What is the probability that a random $5 \times 5$ array of decimal digits will have that property? And what about octal digits? Hexadecimal digits?

**447.** *[22]* (Johan de Ruiter.) Are there any values of $m > 1$ and $n > 1$ for which the first $mn$ digits of $\pi$ define a valid $m \times n$ hitori puzzle?

**448.** *[22]* Do any of the 31344 double word squares formed from $\texttt{WORDS}(3000)$ make valid hitori puzzles? (See exercise 87.)

**449.** *[40]* (*Hidden nuggets.*) Johan de Ruiter noticed in 2017 that George Orwell had included a valid hitori puzzle in his novel *Nineteen Eighty-Four* (part 2, chapter 9):

![Exercise 449 Orwell's 5x9 hitori puzzle](../../assets/vol4b/fig_07_2_2_1_ex449_orwell_hitori.png)

$$\begin{array}{|c|c|c|c|c|c|c|c|c|}
\hline
\texttt{B} & \texttt{E} & \texttt{I} & \texttt{N} & \texttt{G} & \texttt{I} & \texttt{N} & \texttt{A} & \texttt{M} & \texttt{I} \\ \hline
\texttt{N} & \texttt{O} & \texttt{R} & \texttt{I} & \texttt{T} & \texttt{Y} & \texttt{E} & \texttt{V} & \texttt{E} & \texttt{N} \\ \hline
\texttt{A} & \texttt{M} & \texttt{I} & \texttt{N} & \texttt{O} & \texttt{R} & \texttt{I} & \texttt{T} & \texttt{Y} & \texttt{O} \\ \hline
\texttt{F} & \texttt{O} & \texttt{N} & \texttt{E} & \texttt{D} & \texttt{I} & \texttt{D} & \texttt{N} & \texttt{O} & \texttt{T} \\ \hline
\texttt{M} & \texttt{A} & \texttt{K} & \texttt{E} & \texttt{Y} & \texttt{O} & \texttt{U} & \texttt{M} & \texttt{A} & \texttt{D} \\ \hline
\end{array}$$

Did Homer, Shakespeare, Tolstoy, and others also create hitori puzzles accidentally?

**450.** *[22]* Use Algorithm X to solve the "tot tibi sunt dotes" problem of Section 7.2.1.7.

<!-- [Vol. 4B | Book Page 184 | PDF Page 204] -->
<a id="page-184"></a>

> *We should "play up" the role of play.*  
> — FRANCIS EDWARD SU, "Mathematics for Human Flourishing" (2017)
