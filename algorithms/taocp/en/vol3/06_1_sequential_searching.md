<!-- [Vol. 3 | Book Page 392 | PDF Page 403] -->

# CHAPTER SIX — SEARCHING

> *Let's look at the record.*
> — AL SMITH (1928)

THIS CHAPTER might have been given the more pretentious title "Storage and Retrieval of Information"; on the other hand, it might simply have been called "Table Look-Up." We are concerned with the process of collecting information in a computer's memory, in such a way that the information can subsequently be recovered as quickly as possible. Sometimes we are confronted with more data than we can really use, and it may be wisest to forget and to destroy most of it; but at other times it is important to retain and organize the given facts in such a way that fast retrieval is possible.

Most of this chapter is devoted to the study of a very simple search problem: how to find the data that has been stored with a given identification. For example, in a numerical application we might want to find $f(x)$, given $x$ and a table of the values of $f$; in a nonnumerical application, we might want to find the English translation of a given Russian word.

In general, we shall suppose that a set of $N$ records has been stored, and the problem is to locate the appropriate one. As in the case of sorting, we assume that each record includes a special field called its *key*; this terminology is especially appropriate, because many people spend a great deal of time every day searching for their keys. We generally require the $N$ keys to be distinct, so that each key uniquely identifies its record. The collection of all records is called a *table* or *file*, where the word "table" is usually used to indicate a small file, and "file" is usually used to indicate a large table. A large file or a group of files is frequently called a *database*.

Algorithms for searching are presented with a so-called *argument*, $K$, and the problem is to find which record has $K$ as its key. After the search is complete, two possibilities can arise: Either the search was *successful*, having located the unique record containing $K$; or it was *unsuccessful*, having determined that $K$ is nowhere to be found. After an unsuccessful search it is sometime desirable to enter a new record, containing $K$, into the table; a method that does this is called a *search-and-insertion* algorithm. Some hardware devices known as *associative memories* solve the search problem automatically, in a way that might resemble the functioning of a human brain; but we shall study techniques for searching on a conventional general-purpose digital computer.

Although the goal of searching is to find the information stored in the record associated with $K$, the algorithms in this chapter generally ignore everything but

<!-- [Vol. 3 | Book Page 393 | PDF Page 404] -->
the keys themselves. In practice we can find the associated data once we have located $K$; for example, if $K$ appears in location $\text{TABLE} + i$, the associated data (or a pointer to it) might be in location $\text{TABLE} + i + 1$, or in $\text{DATA} + i$, etc. It is therefore convenient to gloss over the details of what should be done after $K$ has been successfully found.

Searching is the most time-consuming part of many programs, and the substitution of a good search method for a bad one often leads to a substantial increase in speed. In fact we can often arrange the data or the data structure so that searching is eliminated entirely, by ensuring that we always know just where to find the information we need. Linked memory is a common way to achieve this; for example, a doubly linked list makes it unnecessary to search for the predecessor or successor of a given item. Another way to avoid searching occurs if we are allowed to choose the keys freely, since we might as well let them be the numbers $\{1, 2, \ldots, N\}$; then the record containing $K$ can simply be placed in location $\text{TABLE} + K$. Both of these techniques were used to eliminate searching from the topological sorting algorithm discussed in Section 2.2.3. However, searches would have been necessary if the objects in the topological sorting algorithm had been given symbolic names instead of numbers. Efficient algorithms for searching turn out to be quite important in practice.

Search methods can be classified in several ways. We might divide them into internal versus external searching, just as we divided the sorting algorithms of Chapter 5 into internal versus external sorting. Or we might divide search methods into static versus dynamic searching, where "static" means that the contents of the table are essentially unchanging (so that it is important to minimize the search time without regard for the time required to set up the table), and "dynamic" means that the table is subject to frequent insertions and perhaps also deletions. A third possible scheme is to classify search methods according to whether they are based on comparisons between keys or on digital properties of the keys, analogous to the distinction between sorting by comparison and sorting by distribution. Finally we might divide searching into those methods that use the actual keys and those that work with transformed keys.

The organization of this chapter is essentially a combination of the latter two modes of classification. Section 6.1 considers "brute force" sequential methods of search, then Section 6.2 discusses the improvements that can be made based on comparisons between keys, using alphabetic or numeric order to govern the decisions. Section 6.3 treats digital searching, and Section 6.4 discusses an important class of methods called hashing techniques, based on arithmetic transformations of the actual keys. Each of these sections treats both internal and external searching, in both the static and the dynamic case; and each section points out the relative advantages and disadvantages of the various algorithms.

Searching and sorting are often closely related to each other. For example, consider the following problem: *Given two sets of numbers, $A = \{a_1, a_2, \ldots, a_m\}$ and $B = \{b_1, b_2, \ldots, b_n\}$, determine whether or not $A \subseteq B$.* Three solutions suggest themselves:

<!-- [Vol. 3 | Book Page 394 | PDF Page 405] -->

1. Compare each $a_i$ sequentially with the $b_j$'s until finding a match.
2. Sort the $a$'s and $b$'s, then make one sequential pass through both files, checking the appropriate condition.
3. Enter the $b_j$'s in a table, then search for each of the $a_i$.

Each of these solutions is attractive for a different range of values of $m$ and $n$. Solution 1 will take roughly $c_1 m n$ units of time, for some constant $c_1$, and solution 2 will take about $c_2(m\lg m + n\lg n)$ units, for some (larger) constant $c_2$. With a suitable hashing method, solution 3 will take roughly $c_3 m + c_4 n$ units of time, for some (still larger) constants $c_3$ and $c_4$. It follows that solution 1 is good for very small $m$ and $n$, but solution 2 soon becomes better as $m$ and $n$ grow larger. Eventually solution 3 becomes preferable, until $n$ exceeds the internal memory size; then solution 2 is usually again superior until $n$ gets much larger still. Thus we have a situation where sorting is sometimes a good substitute for searching, and searching is sometimes a good substitute for sorting.

More complicated search problems can often be reduced to the simpler case considered here. For example, suppose that the keys are words that might be slightly misspelled; we might want to find the correct record in spite of this error. If we make two copies of the file, one in which the keys are in normal lexicographic order and another in which they are ordered from right to left (as if the words were spelled backwards), a misspelled search argument will probably agree up to half or more of its length with an entry in one of these two files. The search methods of Sections 6.2 and 6.3 can therefore be adapted to find the key that was probably intended.

A related problem has received considerable attention in connection with airline reservation systems, and in other applications involving people's names when there is a good chance that the name will be misspelled due to poor handwriting or voice transmission. The goal is to transform the argument into some code that tends to bring together all variants of the same name. The following contemporary form of the "Soundex" method, a technique that was originally developed by Margaret K. Odell and Robert C. Russell [see *U.S. Patents 1261167* (1918), *1435663* (1922)], has often been used for encoding surnames:

1. Retain the first letter of the name, and drop all occurrences of a, e, h, i, o, u, w, y in other positions.
2. Assign the following numbers to the remaining letters after the first:
   $$\begin{aligned}
   \text{b, f, p, v} &\to 1 \qquad\qquad & \text{l} &\to 4 \\
   \text{c, g, j, k, q, s, x, z} &\to 2 \qquad\qquad & \text{m, n} &\to 5 \\
   \text{d, t} &\to 3 \qquad\qquad & \text{r} &\to 6
   \end{aligned}$$
3. If two or more letters with the same code were adjacent in the original name (before step 1), or adjacent except for intervening h's and w's, omit all but the first.
4. Convert to the form "letter, digit, digit, digit" by adding trailing zeros (if there are less than three digits), or by dropping rightmost digits (if there are more than three).

<!-- [Vol. 3 | Book Page 395 | PDF Page 406] -->

For example, the names Euler, Gauss, Hilbert, Knuth, Lloyd, Łukasiewicz, and Wachs have the respective codes E460, G200, H416, K530, L300, L222, W200. Of course this system will bring together names that are somewhat different, as well as names that are similar; the same seven codes would be obtained for Ellery, Ghosh, Heilbronn, Kant, Liddy, Lissajous, and Waugh. And on the other hand a few related names like Rogers and Rodgers, or Sinclair and St. Clair, or Tchebysheff and Chebyshev, remain separate. But by and large the Soundex code greatly increases the chance of finding a name in one of its disguises. [For further information, see C. P. Bourne and D. F. Ford, *JACM* **8** (1961), 538–552; Leon Davidson, *CACM* **5** (1962), 169–171; *Federal Population Censuses 1790–1890* (Washington, D.C.: National Archives, 1971), 90.]

When using a scheme like Soundex, we need not give up the assumption that all keys are distinct; we can make lists of all records with equivalent codes, treating each list as a unit.

Large databases tend to make the retrieval process more complex, since people often want to consider many different fields of each record as potential keys, with the ability to locate items when only part of the key information is specified. For example, given a large file about stage performers, a producer might wish to find all unemployed actresses between 25 and 30 with dancing talent and a French accent; given a large file of baseball statistics, a sportswriter may wish to determine the total number of runs scored by the Chicago White Sox in 1964, during the seventh inning of night games, against left-handed pitchers. Given a large file of data about anything, people like to ask arbitrarily complicated questions. Indeed, we might consider an entire library as a database, and a searcher may want to find everything that has been published about information retrieval. An introduction to the techniques for such *secondary key* (multi-attribute) retrieval problems appears below in Section 6.5.

Before entering into a detailed study of searching, it may be helpful to put things in historical perspective. During the pre-computer era, many books of logarithm tables, trigonometry tables, etc., were compiled, so that mathematical calculations could be replaced by searching. Eventually these tables were transferred to punched cards, and used for scientific problems in connection with collators, sorters, and duplicating punch machines. But when stored-program computers were introduced, it soon became apparent that it was now cheaper to recompute $\log x$ or $\cos x$ each time, instead of looking up the answer in a table.

Although the problem of sorting received considerable attention already in the earliest days of computers, comparatively little was done about algorithms for searching. With small internal memories, and with nothing but sequential media like tapes for storing large files, searching was either trivially easy or almost impossible.

But the development of larger and larger random-access memories during the 1950s eventually led to the recognition that searching was an interesting problem in its own right. After years of complaining about the limited amounts of space in the early machines, programmers were suddenly confronted with larger amounts of memory than they knew how to use efficiently.

<!-- [Vol. 3 | Book Page 396 | PDF Page 407] -->

The first surveys of the searching problem were published by A. I. Dumey, *Computers & Automation* **5**, 12 (December 1956), 6–9; W. W. Peterson, *IBM J. Research & Development* **1** (1957), 130–146; A. D. Booth, *Information and Control* **1** (1958), 159–164; A. S. Douglas, *Comp. J.* **2** (1959), 1–9. More extensive treatments were given later by Kenneth E. Iverson, *A Programming Language* (New York: Wiley, 1962), 133–158, and by Werner Buchholz, *IBM Systems J.* **2** (1963), 86–111.

During the early 1960s, a number of interesting new search procedures based on tree structures were introduced, as we shall see; and research about searching is still actively continuing at the present time.

# 6.1. SEQUENTIAL SEARCHING

"BEGIN AT THE BEGINNING, and go on till you find the right key; then stop." This sequential procedure is the obvious way to search, and it makes a useful starting point for our discussion of searching because many of the more intricate algorithms are based on it. We shall see that sequential searching involves some very interesting ideas, in spite of its simplicity.

The algorithm might be formulated more precisely as follows:

**Algorithm S** (*Sequential search*). Given a table of records $R_1, R_2, \ldots, R_N$, whose respective keys are $K_1, K_2, \ldots, K_N$, this algorithm searches for a given argument $K$. We assume that $N \ge 1$.

- **S1.** [Initialize.] Set $i \leftarrow 1$.
- **S2.** [Compare.] If $K = K_i$, the algorithm terminates successfully.
- **S3.** [Advance.] Increase $i$ by $1$.
- **S4.** [End of file?] If $i \le N$, go back to S2. Otherwise the algorithm terminates unsuccessfully. $\quad\blacksquare$

Notice that this algorithm can terminate in two different ways, *successfully* (having located the desired key) or *unsuccessfully* (having established that the given argument is not present in the table). The same will be true of most other algorithms in this chapter.

![Fig. 1. Sequential or "house-to-house" search.](../../assets/vol3/fig_06_01_sequential_search.png)

**Fig. 1.** Sequential or "house-to-house" search.

<!-- [Vol. 3 | Book Page 397 | PDF Page 408] -->

A MIX program can be written down immediately.

**Program S** (*Sequential search*). Assume that $K_i$ appears in location $\text{KEY} + i$, and that the remainder of record $R_i$ appears in location $\text{INFO} + i$. The following program uses $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **S1.** *Initialize.* |
| *02* | | `ENT1` | `1-N` | $1$ | $i \leftarrow 1$. |
| *03* | `2H` | `CMPA` | `KEY+N,1` | $C$ | **S2.** *Compare.* |
| *04* | | `JE` | `SUCCESS` | $C$ | Exit if $K = K_i$. |
| *05* | | `INC1` | `1` | $C - S$ | **S3.** *Advance.* |
| *06* | | `J1NP` | `2B` | $C - S$ | **S4.** *End of file?* |
| *07* | `FAILURE` | `EQU` | `*` | $1 - S$ | Exit if not in table. |

At location `SUCCESS`, the instruction "`LDA INFO+N,1`" will now bring the desired information into rA. $\quad\blacksquare$

The analysis of this program is straightforward; it shows that the running time of Algorithm S depends on two things,
$$\begin{aligned}
C &= \text{the number of key comparisons;} \\
S &= 1 \text{ if successful, } 0 \text{ if unsuccessful.}
\end{aligned}\tag{1}$$
Program S takes $5C - 2S + 3$ units of time. If the search successfully finds $K = K_i$, we have $C = i$, $S = 1$; hence the total time is $(5i + 1)u$. On the other hand if the search is unsuccessful, we have $C = N$, $S = 0$, for a total time of $(5N + 3)u$. If every input key occurs with equal probability, the average value of $C$ in a successful search will be
$$\frac{1 + 2 + \cdots + N}{N} = \frac{N + 1}{2};\tag{2}$$
the standard deviation is, of course, rather large, about $0.289N$ (see exercise 1).

The algorithm above is surely familiar to all programmers. But too few people know that it is *not* always the right way to do a sequential search! A straightforward change makes the algorithm faster, unless the list of records is quite short:

**Algorithm Q** (*Quick sequential search*). This algorithm is the same as Algorithm S, except that it assumes the presence of a dummy record $R_{N+1}$ at the end of the file.

- **Q1.** [Initialize.] Set $i \leftarrow 1$, and set $K_{N+1} \leftarrow K$.
- **Q2.** [Compare.] If $K = K_i$, go to Q4.
- **Q3.** [Advance.] Increase $i$ by $1$ and return to Q2.
- **Q4.** [End of file?] If $i \le N$, the algorithm terminates successfully; otherwise it terminates unsuccessfully ($i = N + 1$). $\quad\blacksquare$

**Program Q** (*Quick sequential search*). $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **Q1.** *Initialize.* |
| *02* | | `STA` | `KEY+N+1` | $1$ | $K_{N+1} \leftarrow K$. |

<!-- [Vol. 3 | Book Page 398 | PDF Page 409] -->

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *03* | | `ENT1` | `-N` | $1$ | $i \leftarrow 0$. |
| *04* | | `INC1` | `1` | $C + 1 - S$ | **Q3.** *Advance.* |
| *05* | | `CMPA` | `KEY+N,1` | $C + 1 - S$ | **Q2.** *Compare.* |
| *06* | | `JNE` | `*-2` | $C + 1 - S$ | To Q3 if $K_i \ne K$. |
| *07* | | `J1NP` | `SUCCESS` | $1$ | **Q4.** *End of file?* |
| *08* | `FAILURE` | `EQU` | `*` | $1 - S$ | Exit if not in table. $\quad\blacksquare$ |

In terms of the quantities $C$ and $S$ in the analysis of Program S, the running time has decreased to $(4C - 4S + 10)u$; this is an improvement whenever $C \ge 6$ in a successful search, and whenever $N \ge 8$ in an unsuccessful search.

The transition from Algorithm S to Algorithm Q makes use of an important speed-up principle: When an inner loop of a program tests two or more conditions, we should try to reduce the testing to just one condition.

Another technique will make Program Q *still* faster.

**Program $\text{Q}'$** (*Quicker sequential search*). $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Line | Loc | Op | Address | Times | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **Q1.** *Initialize.* |
| *02* | | `STA` | `KEY+N+1` | $1$ | $K_{N+1} \leftarrow K$. |
| *03* | | `ENT1` | `-1-N` | $1$ | $i \leftarrow -1$. |
| *04* | `3H` | `INC1` | `2` | $\lfloor(C - S + 2)/2\rfloor$ | **Q3.** *Advance.* (twice) |
| *05* | | `CMPA` | `KEY+N,1` | $\lfloor(C - S + 2)/2\rfloor$ | **Q2.** *Compare.* |
| *06* | | `JE` | `4F` | $\lfloor(C - S + 2)/2\rfloor$ | To Q4 if $K = K_i$. |
| *07* | | `CMPA` | `KEY+N+1,1` | $\lfloor(C - S + 1)/2\rfloor$ | **Q2.** *Compare.* (next) |
| *08* | | `JNE` | `3B` | $\lfloor(C - S + 1)/2\rfloor$ | To Q3 if $K \ne K_{i+1}$. |
| *09* | | `INC1` | `1` | $(C - S) \bmod 2$ | Advance $i$. |
| *10* | `4H` | `J1NP` | `SUCCESS` | $1$ | **Q4.** *End of file?* |
| *11* | `FAILURE` | `EQU` | `*` | $1 - S$ | Exit if not in table. $\quad\blacksquare$ |

The inner loop has been duplicated; this avoids about half of the "$i \leftarrow i + 1$" instructions, so it reduces the running time to
$$3.5C - 3.5S + 10 + \frac{(C - S) \bmod 2}{2}$$
units. We have saved 30 percent of the running time of Program S, when large tables are being searched; many existing programs can be improved in this way. The same ideas apply to programming in high-level languages. [See, for example, D. E. Knuth, *Computing Surveys* **6** (1974), 266–269.]

A slight variation of the algorithm is appropriate if we know that the keys are in increasing order:

**Algorithm T** (*Sequential search in ordered table*). Given a table of records $R_1, R_2, \ldots, R_N$ whose keys are in increasing order $K_1 < K_2 < \cdots < K_N$, this algorithm searches for a given argument $K$. For convenience and speed, the algorithm assumes that there is a dummy record $R_{N+1}$ whose key value is $K_{N+1} = \infty > K$.

- **T1.** [Initialize.] Set $i \leftarrow 1$.
- **T2.** [Compare.] If $K \le K_i$, go to T4.
- **T3.** [Advance.] Increase $i$ by $1$ and return to T2.

<!-- [Vol. 3 | Book Page 399 | PDF Page 410] -->

- **T4.** [Equality?] If $K = K_i$, the algorithm terminates successfully. Otherwise it terminates unsuccessfully. $\quad\blacksquare$

If all input keys are equally likely, this algorithm takes essentially the same average time as Algorithm Q, for a successful search. But unsuccessful searches are performed about twice as fast, since the absence of a record can be established more quickly.

Each of the algorithms above uses subscripts to denote the table entries. It is convenient to describe the methods in terms of these subscripts, but the same search procedures can be used for tables that have a *linked* representation, since the data is being traversed sequentially. (See exercises 2, 3, and 4.)

**Frequency of access.** So far we have been assuming that every argument occurs as often as every other. This is not always a realistic assumption; in a general situation, key $K_j$ will occur with probability $p_j$, where $p_1 + p_2 + \cdots + p_N = 1$. The time required to do a successful search is essentially proportional to the number of comparisons, $C$, which now has the average value
$$\overline{C}_N = p_1 + 2p_2 + \cdots + Np_N.\tag{3}$$
If we have the option of putting the records into the table in any desired order, this quantity $\overline{C}_N$ is smallest when
$$p_1 \ge p_2 \ge \cdots \ge p_N,\tag{4}$$
that is, when the most frequently used records appear near the beginning.

Let's look at several probability distributions, in order to see how much of a saving is possible when the records are arranged in the optimal manner specified in (4). If $p_1 = p_2 = \cdots = p_N = 1/N$, formula (3) reduces to $\overline{C}_N = (N + 1)/2$; we have already derived this in Eq. (2). Suppose, on the other hand, that
$$p_1 = \frac{1}{2}, \qquad p_2 = \frac{1}{4}, \qquad \ldots, \qquad p_{N-1} = \frac{1}{2^{N-1}}, \qquad p_N = \frac{1}{2^{N-1}}.\tag{5}$$
Then $\overline{C}_N = 2 - 2^{1-N}$, by exercise 7; the average number of comparisons is *less than two*, for this distribution, if the records appear in the proper order within the table.

Another probability distribution that suggests itself is
$$p_1 = Nc, \quad p_2 = (N - 1)c, \quad \ldots, \quad p_N = c, \qquad \text{where } c = \frac{2}{N(N + 1)}.\tag{6}$$
This wedge-shaped distribution is not as dramatic a departure from uniformity as (5). In this case we find
$$\overline{C}_N = c \sum_{k=1}^N k(N + 1 - k) = \frac{N + 2}{3};\tag{7}$$
the optimum arrangement saves about one-third of the search time that would have been obtained if the records had appeared in random order.

<!-- [Vol. 3 | Book Page 400 | PDF Page 411] -->

Of course the probability distributions in (5) and (6) are rather artificial, and they may never be a very good approximation to reality. A more typical sequence of probabilities, called "Zipf's law," has
$$p_1 = c/1, \quad p_2 = c/2, \quad \ldots, \quad p_N = c/N, \qquad \text{where } c = 1/H_N.\tag{8}$$
This distribution was popularized by G. K. Zipf, who observed that the $n$th most common word in natural language text seems to occur with a frequency approximately proportional to $1/n$. [*The Psycho-Biology of Language* (Boston, Mass.: Houghton Mifflin, 1935); *Human Behavior and the Principle of Least Effort* (Reading, Mass.: Addison–Wesley, 1949).] He observed the same phenomenon in census tables, when metropolitan areas are ranked in order of decreasing population. If Zipf's law governs the frequency of the keys in a table, we have immediately
$$\overline{C}_N = N/H_N;\tag{9}$$
searching such a file is about $\frac{1}{2}\ln N$ times faster than searching the same file with randomly ordered records. [See A. D. Booth, L. Brandwood, and J. P. Cleave, *Mechanical Resolution of Linguistic Problems* (New York: Academic Press, 1958), 79.]

Another approximation to realistic distributions is the "80-20" rule of thumb that has commonly been observed in commercial applications [see, for example, W. P. Heising, *IBM Systems J.* **2** (1963), 114–115]. This rule states that 80 percent of the transactions deal with the most active 20 percent of a file; and the same rule applies in fractal fashion to the top 20 percent, so that 64 percent of the transactions deal with the most active 4 percent, etc. In other words,
$$\frac{p_1 + p_2 + \cdots + p_{.20n}}{p_1 + p_2 + p_3 + \cdots + p_n} \approx .80 \qquad \text{for all } n.\tag{10}$$
One distribution that satisfies this rule exactly whenever $n$ is a multiple of $5$ is
$$p_1 = c, \quad p_2 = (2^\theta - 1)c, \quad p_3 = (3^\theta - 2^\theta)c, \quad \ldots, \quad p_N = \big(N^\theta - (N - 1)^\theta\big)c,\tag{11}$$
where
$$c_1 = 1/N^\theta, \qquad \theta = \frac{\log .80}{\log .20} = 0.1386,\tag{12}$$
since $p_1 + p_2 + \cdots + p_n = c n^\theta$ for all $n$ in this case. It is not especially easy to work with the probabilities in (11); we have, however, $n^\theta - (n - 1)^\theta = \theta n^{\theta-1}\big(1 + O(1/n)\big)$, so there is a simpler distribution that approximately fulfills the 80-20 rule, namely
$$p_1 = c/1^{1-\theta}, \quad p_2 = c/2^{1-\theta}, \quad \ldots, \quad p_N = c/N^{1-\theta}, \qquad \text{where } c = 1/H_N^{(1-\theta)}.\tag{13}$$
Here $\theta = \log .80 / \log .20$ as before, and $H_N^{(s)}$ is the $N$th harmonic number of order $s$, namely $1^{-s} + 2^{-s} + \cdots + N^{-s}$. Notice that this probability distribution is very similar to that of Zipf's law (8); as $\theta$ varies from $1$ to $0$, the probabilities

<!-- [Vol. 3 | Book Page 401 | PDF Page 412] -->
vary from a uniform distribution to a Zipfian one. Applying (3) to (13) yields
$$\overline{C}_N = H_N^{(-\theta)} \big/ H_N^{(1-\theta)} = \frac{\theta N}{\theta + 1} + O(N^{1-\theta}) \approx 0.122N\tag{14}$$
as the mean number of comparisons for the 80-20 law (see exercise 8).

A study of word frequencies carried out by E. S. Schwartz [see the interesting graph on page 422 of *JACM* **10** (1963)] suggests that distribution (13) with a slightly *negative* value of $\theta$ gives a better fit to the data than Zipf's law (8). In this case the mean value
$$\overline{C}_N = H_N^{(-\theta)} \big/ H_N^{(1-\theta)} = \frac{N^{1+\theta}}{(1 + \theta)\zeta(1 - \theta)} + O(N^{1+2\theta})\tag{15}$$
is substantially smaller than (9) as $N \to \infty$.

Distributions like (11) and (13) were first studied by Vilfredo Pareto in connection with disparities of personal income and wealth [*Cours d'Économie Politique* **2** (Lausanne: Rouge, 1897), 304–312]. If $p_k$ is proportional to the wealth of the $k$th richest individual, the probability that a person's wealth exceeds or equals $x$ times the wealth of the poorest individual is $k/N$ when $x = p_k/p_N$. Thus, when $p_k = c k^{\theta-1}$ and $x = (k/N)^{\theta-1}$, the stated probability is $x^{-1/(1-\theta)}$; this is now called a *Pareto distribution* with parameter $1/(1 - \theta)$.

Curiously, Pareto didn't understand his own distribution; he believed that a value of $\theta$ near $0$ would correspond to a more egalitarian society than a value near $1$! His error was corrected by Corrado Gini [*Atti della III Riunione della Società Italiana per il Progresso delle Scienze* (1910), reprinted in his *Memorie di Metodologia Statistica* **1** (Rome: 1955), 3–120], who was the first person to formulate and explain the significance of ratios like the 80-20 law (10). People still tend to misunderstand such distributions; they often speak about a "75-25 law" or a "90-10 law" as if an $a$-$b$ law makes sense only when $a + b = 100$, while (12) shows that the sum $80 + 20$ is quite irrelevant.

Another discrete distribution analogous to (11) and (13) was introduced by G. Udny Yule when he studied the increase in biological species as a function of time, assuming various models of evolution [*Philos. Trans.* **B213** (1924), 21–87]. Yule's distribution applies when $\theta < 2$:
$$\begin{gathered}
p_1 = c, \; p_2 = \frac{c}{2 - \theta}, \; p_3 = \frac{2c}{(3 - \theta)(2 - \theta)}, \; \ldots, \; p_N = \frac{(N - 1)!\,c}{(N - \theta)\ldots(2 - \theta)} = \frac{c}{\binom{N-\theta}{N-1}}; \\[4pt]
c = \frac{\theta}{1 - \theta} \frac{\binom{N-\theta}{N}}{1 - \binom{N-\theta}{N}}.
\end{gathered}\tag{16}$$
The limiting value $c = 1/H_N$ or $c = 1/N$ is used when $\theta = 0$ or $\theta = 1$.

**A "self-organizing" file.** These calculations with probabilities are very nice, but in most cases we don't know what the probabilities are. We could keep a count in each record of how often it has been accessed, reallocating the records on the basis of those counts; the formulas derived above suggest that this procedure would often lead to a worthwhile savings. But we probably don't want to devote

<!-- [Vol. 3 | Book Page 402 | PDF Page 413] -->
so much memory space to the count fields, since we can make better use of that memory by using one of the nonsequential search techniques that are explained later in this chapter.

A simple scheme, which has been in use for many years although its origin is unknown, can be used to keep the records in a pretty good order without auxiliary count fields: Whenever a record has been successfully located, it is moved to the front of the table.

The idea behind this "self-organizing" technique is that the oft-used items will tend to be located fairly near the beginning of the table, when we need them. If we assume that the $N$ keys occur with respective probabilities $\{p_1, p_2, \ldots, p_N\}$, with each search being completely *independent* of previous searches, it can be shown that the average number of comparisons needed to find an item in such a self-organizing file tends to the limiting value
$$\widetilde{C}_N = 1 + 2 \sum_{1 \le i < j \le N} \frac{p_i p_j}{p_i + p_j} = \frac{1}{2} + \sum_{i, j} \frac{p_i p_j}{p_i + p_j}.\tag{17}$$
(See exercise 11.) For example, if $p_i = 1/N$ for $1 \le i \le N$, the self-organizing table is always in completely random order, and this formula reduces to the familiar expression $(N + 1)/2$ derived above. In general, the average number of comparisons (17) is always less than twice the optimal value (3), since $\widetilde{C}_N \le 1 + 2\sum_{j=1}^N (j - 1)p_j = 2\overline{C}_N - 1$. In fact, $\widetilde{C}_N$ is always less than $\pi/2$ times the optimal value $\overline{C}_N$ [Chung, Hajela, and Seymour, *J. Comp. Syst. Sci.* **36** (1988), 148–157]; this ratio is the best possible constant in general, since it is approached when $p_j$ is proportional to $1/j^2$.

Let us see how well the self-organizing procedure works when the key probabilities obey Zipf's law (8). We have
$$\begin{aligned}
\widetilde{C}_N &= \frac{1}{2} + \sum_{1 \le i, j \le N} \frac{(c/i)(c/j)}{c/i + c/j} = \frac{1}{2} + c \sum_{1 \le i, j \le N} \frac{1}{i + j} \\
&= \frac{1}{2} + c \sum_{i=1}^N (H_{N+i} - H_i) = \frac{1}{2} + c \sum_{i=1}^{2N} H_i - 2c \sum_{i=1}^N H_i \\
&= \tfrac{1}{2} + c\big((2N + 1)H_{2N} - 2N - 2(N + 1)H_N + 2N\big) \\
&= \tfrac{1}{2} + c\big(N\ln 4 - \ln N + O(1)\big) \approx 2N/\lg N,
\end{aligned}\tag{18}$$
by Eqs. 1.2.7–(8) and 1.2.7–(3). This is substantially better than $\frac{1}{2}N$, when $N$ is reasonably large, and it is only about $\ln 4 \approx 1.386$ times as many comparisons as would be obtained in the optimum arrangement; see (9).

Computational experiments involving actual compiler symbol tables indicate that the self-organizing method works even better than our formulas predict, because successive searches are not independent (small groups of keys tend to occur in bunches).

This self-organizing scheme was first analyzed by John McCabe [*Operations Research* **13** (1965), 609–618], who established (17). McCabe also introduced

<!-- [Vol. 3 | Book Page 403 | PDF Page 414] -->
another interesting scheme, under which each successfully located key that is not already at the beginning of the table is simply *interchanged with the preceding key*, instead of being moved all the way to the front. He conjectured that the limiting average search time for this method, assuming independent searches, never exceeds (17). Several years later, Ronald L. Rivest proved in fact that the transposition method uses strictly *fewer* comparisons than the move-to-front method, in the long run, except of course when $N \le 2$ or when all the nonzero probabilities are equal [*CACM* **19** (1976), 63–67]. However, convergence to the asymptotic limit is much slower than for the move-to-front heuristic, so move-to-front is better unless the process is prolonged [J. R. Bitner, *SICOMP* **8** (1979), 82–110]. Moreover, J. L. Bentley, C. C. McGeoch, D. D. Sleator, and R. E. Tarjan have proved that the move-to-front method never makes more than four times the total number of memory accesses made by any algorithm on linear lists, given any sequence of accesses whatever to the data—even if the algorithm knows the future; the frequency-count and transposition methods do not have this property [*CACM* **28** (1985), 202–208, 404–411]. See *SODA* **8** (1997), 53–62, for a interesting empirical study of more than 40 heuristics for self-organizing lists, carried out by R. Bachrach and R. El-Yaniv.

**Tape searching with unequal-length records.** Now let's give the problem still another twist: Suppose the table we are searching is stored on tape, and the individual records have varying lengths. For example, in an old-fashioned operating system, the "system library tape" was such a file; standard system programs such as compilers, assemblers, loading routines, and report generators were the "records" on this tape, and most user jobs would start by searching down the tape until the appropriate routine had been input. This setup makes our previous analysis of Algorithm S inapplicable, since step S3 takes a variable amount of time each time we reach it. The number of comparisons is therefore not the only criterion of interest.

Let $L_i$ be the length of record $R_i$, and let $p_i$ be the probability that this record will be sought. The average running time of the search method will now be approximately proportional to
$$p_1 L_1 + p_2(L_1 + L_2) + \cdots + p_N(L_1 + L_2 + L_3 + \cdots + L_N).\tag{19}$$
When $L_1 = L_2 = \cdots = L_N = 1$, this reduces to (3), the case already studied.

It seems logical to put the most frequently needed records at the beginning of the tape; but this is sometimes a bad idea! For example, assume that the tape contains just two programs, $A$ and $B$, where $A$ is needed twice as often as $B$ but it is four times as long. Thus,
$$N = 2, \qquad p_A = \tfrac{2}{3}, \qquad L_A = 4, \qquad p_B = \tfrac{1}{3}, \qquad L_B = 1.$$
If we place $A$ first on tape, according to the "logical" principle stated above, the average running time is $\frac{2}{3}\cdot 4 + \frac{1}{3}\cdot 5 = \frac{13}{3}$; but if we use an "illogical" idea, placing $B$ first, the average running time is reduced to $\frac{1}{3}\cdot 1 + \frac{2}{3}\cdot 5 = \frac{11}{3}$.

The optimum arrangement of programs on a library tape may be determined as follows.

<!-- [Vol. 3 | Book Page 404 | PDF Page 415] -->

**Theorem S.** *Let $L_i$ and $p_i$ be as defined above. The arrangement of records in the table is optimal if and only if*
$$p_1/L_1 \ge p_2/L_2 \ge \cdots \ge p_N/L_N.\tag{20}$$
In other words, the minimum value of
$$p_{a_1} L_{a_1} + p_{a_2}(L_{a_1} + L_{a_2}) + \cdots + p_{a_N}(L_{a_1} + \cdots + L_{a_N}),$$
over all permutations $a_1 a_2 \ldots a_N$ of $\{1, 2, \ldots, N\}$, is equal to (19) if and only if (20) holds.

*Proof.* Suppose that $R_i$ and $R_{i+1}$ are interchanged on the tape; the cost (19) changes from
$$\cdots + p_i(L_1 + \cdots + L_{i-1} + L_i) + p_{i+1}(L_1 + \cdots + L_{i+1}) + \cdots$$
to
$$\cdots + p_{i+1}(L_1 + \cdots + L_{i-1} + L_{i+1}) + p_i(L_1 + \cdots + L_{i+1}) + \cdots,$$
a net change of $p_i L_{i+1} - p_{i+1} L_i$. Therefore if $p_i/L_i < p_{i+1}/L_{i+1}$, such an interchange will improve the average running time, and the given arrangement is not optimal. It follows that (20) holds in any optimal arrangement.

Conversely, assume that (20) holds; we need to prove that the arrangement is optimal. The argument just given shows that the arrangement is "locally optimal" in the sense that adjacent interchanges make no improvement; but there may conceivably be a long, complicated sequence of interchanges that leads to a better "global optimum." We shall consider two proofs, one that uses computer science and one that uses a mathematical trick.

*First proof.* Assume that (20) holds. We know that any permutation of the records can be sorted into the order $R_1 R_2 \ldots R_N$ by using a sequence of interchanges of adjacent records. Each of these interchanges replaces $\ldots R_j R_i \ldots$ by $\ldots R_i R_j \ldots$ for some $i < j$, so it decreases the search time by the nonnegative amount $p_i L_j - p_j L_i$. Therefore the order $R_1 R_2 \ldots R_N$ must have minimum search time.

*Second proof.* Replace each probability $p_i$ by
$$p_i(\epsilon) = p_i + \epsilon^i - (\epsilon^1 + \epsilon^2 + \cdots + \epsilon^N)/N,\tag{21}$$
where $\epsilon$ is an extremely small positive number. When $\epsilon$ is sufficiently small, we will never have $x_1 p_1(\epsilon) + \cdots + x_N p_N(\epsilon) = y_1 p_1(\epsilon) + \cdots + y_N p_N(\epsilon)$ unless $x_1 = y_1, \ldots, x_N = y_N$; in particular, equality will not hold in (20). Consider now the $N!$ permutations of the records; at least one of them is optimum, and we know that it satisfies (20). But only one permutation satisfies (20) because there are no equalities. Therefore (20) uniquely characterizes the optimum arrangement of records in the table for the probabilities $p_i(\epsilon)$, whenever $\epsilon$ is sufficiently small. By continuity, the same arrangement must also be optimum when $\epsilon$ is set equal to zero. (This "tie-breaking" type of proof is often useful in connection with combinatorial optimization.) $\quad\blacksquare$

<!-- [Vol. 3 | Book Page 405 | PDF Page 416] -->

Theorem S is due to W. E. Smith, *Naval Research Logistics Quarterly* **3** (1956), 59–66. The exercises below contain further results about optimum file arrangements.

## EXERCISES

**1.** [*M20*] When all the search keys are equally probable, what is the standard deviation of the number of comparisons made in a successful sequential search through a table of $N$ records?

**2.** [*15*] Restate the steps of Algorithm S, using linked-memory notation instead of subscript notation. (If `P` points to a record in the table, assume that `KEY(P)` is the key, `INFO(P)` is the associated information, and `LINK(P)` is a pointer to the next record. Assume also that `FIRST` points to the first record, and that the last record points to $\Lambda$.)

**3.** [*16*] Write a MIX program for the algorithm of exercise 2. What is the running time of your program, in terms of the quantities $C$ and $S$ in (1)?

► **4.** [*17*] Does the idea of Algorithm Q carry over from subscript notation to linked-memory notation? (See exercise 2.)

**5.** [*20*] Program $\text{Q}'$ is, of course, noticeably faster than Program Q, when $C$ is large. But are there any small values of $C$ and $S$ for which Program $\text{Q}'$ actually takes more time than Program Q?

► **6.** [*20*] Add three more instructions to Program $\text{Q}'$, reducing its running time to about $(3.33C + \text{constant})u$.

**7.** [*M20*] Evaluate the average number of comparisons, (3), using the "binary" probability distribution (5).

**8.** [*HM22*] Find an asymptotic series for $H_n^{(x)}$ as $n \to \infty$, when $x \ne 1$.

► **9.** [*HM28*] The text observes that the probability distributions given by (11), (13), and (16) are roughly equivalent when $0 < \theta < 1$, and that the mean number of comparisons using (13) is $\frac{\theta}{\theta+1}N + O(N^{1-\theta})$.
- **a)** Is the mean number of comparisons equal to $\frac{\theta}{\theta+1}N + O(N^{1-\theta})$ also when the probabilities of (11) are used?
- **b)** What about (16)?
- **c)** How do (11) and (16) compare to (13) when $\theta < 0$?

**10.** [*M20*] The best arrangement of records in a sequential table is specified by (4); what is the *worst* arrangement? Show that the average number of comparisons in the worst arrangement has a simple relation to the average number of comparisons in the best arrangement.

**11.** [*M30*] The purpose of this exercise is to analyze the limiting behavior of a self-organizing file with the move-to-front heuristic. First we need to define some notation: Let $f_m(x_1, x_2, \ldots, x_m)$ be the infinite sum of all distinct ordered products $x_{i_1} x_{i_2} \ldots x_{i_k}$ such that $1 \le i_1, \ldots, i_k \le m$, where each of $x_1, x_2, \ldots, x_m$ appears in every term. For example,
$$f_2(x, y) = \sum_{j, k \ge 0} \big(x^{1+j} y(x + y)^k + y^{1+j} x(x + y)^k\big) = \frac{xy}{1 - x - y}\left(\frac{1}{1 - x} + \frac{1}{1 - y}\right).$$

<!-- [Vol. 3 | Book Page 406 | PDF Page 417] -->
Given a set $X$ of $n$ variables $\{x_1, \ldots, x_n\}$, let
$$P_{nm} = \sum_{1 \le j_1 < \cdots < j_m \le n} f_m(x_{j_1}, \ldots, x_{j_m}); \qquad Q_{nm} = \sum_{1 \le j_1 < \cdots < j_m \le n} \frac{1}{1 - x_{j_1} - \cdots - x_{j_m}}.$$
For example, $P_{32} = f_2(x_1, x_2) + f_2(x_1, x_3) + f_2(x_2, x_3)$ and $Q_{32} = 1/(1 - x_1 - x_2) + 1/(1 - x_1 - x_3) + 1/(1 - x_2 - x_3)$. By convention we set $P_{n0} = Q_{n0} = 1$.

- **a)** Assume that the text's self-organizing file has been servicing requests for item $R_i$ with probability $p_i$. After the system has been running a long time, show that $R_i$ will be the $m$th item from the front with limiting probability $p_i P_{(N-1)(m-1)}$, where the set of variables $X$ is $\{p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_N\}$.
- **b)** By summing the result of (a) for $m = 1, 2, \ldots,$ we obtain the identity
  $$P_{nn} + P_{n(n-1)} + \cdots + P_{n0} = Q_{nn}.$$
  Prove that, consequently,
  $$\begin{aligned}
  P_{nm} + \binom{n - m + 1}{1} P_{n(m-1)} + \cdots + \binom{n - m + m}{m} P_{n0} &= Q_{nm}; \\
  Q_{nm} - \binom{n - m + 1}{1} Q_{n(m-1)} + \cdots + (-1)^m \binom{n - m + m}{m} Q_{n0} &= P_{nm}.
  \end{aligned}$$
- **c)** Compute the limiting average distance $d_i = \sum_{m \ge 1} m p_i P_{N-1, m-1}$ of $R_i$ from the front of the list; then evaluate $\widetilde{C}_N = \sum_{i=1}^N p_i d_i$.

**12.** [*M23*] Use (17) to evaluate the average number of comparisons needed to search the self-organizing file when the search keys have the binary probability distribution (5).

**13.** [*M27*] Use (17) to evaluate $\widetilde{C}_N$ for the wedge-shaped probability distribution (6).

**14.** [*M21*] Given two sequences $\langle x_1, x_2, \ldots, x_n\rangle$ and $\langle y_1, y_2, \ldots, y_n\rangle$ of real numbers, what permutation $a_1 a_2 \ldots a_n$ of the subscripts will make $\sum_i x_i y_{a_i}$ a maximum? What permutation will make it a minimum?

► **15.** [*M22*] The text shows how to arrange programs optimally on a system library tape, when only one program is being sought. But another set of assumptions is more appropriate for a *subroutine* library tape, from which we may wish to load various subroutines called for in a user's program.

For this case let us suppose that subroutine $j$ is desired with probability $P_j$, independently of whether or not other subroutines are desired. Then, for example, the probability that no subroutines at all are needed is $(1 - P_1)(1 - P_2)\ldots(1 - P_N)$; and the probability that the search will end just after loading the $j$th subroutine is $P_j(1 - P_{j+1})\ldots(1 - P_N)$. If $L_j$ is the length of subroutine $j$, the average search time will therefore be essentially proportional to
$$L_1 P_1(1 - P_2)\ldots(1 - P_N) + (L_1 + L_2)P_2(1 - P_3)\ldots(1 - P_N) + \cdots + (L_1 + \cdots + L_N)P_N.$$
What is the optimum arrangement of subroutines on the tape, under these assumptions?

**16.** [*M22*] (H. Riesel.) We often need to test whether or not $n$ given conditions are all simultaneously true. (For example, we may want to test whether both $x > 0$ and $y < z^2$, and it is not immediately clear which condition should be tested first.) Suppose that the testing of condition $j$ costs $T_j$ units of time, and that the condition will be true with probability $p_j$, independent of the outcomes of all the other conditions. In what order should we make the tests?

<!-- [Vol. 3 | Book Page 407 | PDF Page 418] -->

![Fig. 2. An "organ-pipe arrangement" of probabilities minimizes the average seek time in a catenated search.](../../assets/vol3/fig_06_02_organ_pipe_arrangement.png)

**Fig. 2.** An "organ-pipe arrangement" of probabilities minimizes the average seek time in a catenated search.

**17.** [*M23*] (W. E. Smith.) Suppose you have to do $n$ jobs; the $j$th job takes $T_j$ units of time, and it has a *deadline* $D_j$. In other words, the $j$th job is supposed to be finished after at most $D_j$ units of time have elapsed. What schedule $a_1 a_2 \ldots a_n$ for processing the jobs will minimize the *maximum tardiness*, namely
$$\max(T_{a_1} - D_{a_1}, \; T_{a_1} + T_{a_2} - D_{a_2}, \; \ldots, \; T_{a_1} + T_{a_2} + \cdots + T_{a_n} - D_{a_n})\text{?}$$

**18.** [*M30*] (*Catenated search.*) Suppose that $N$ records are located in a linear array $R_1 \ldots R_N$, with probability $p_j$ that record $R_j$ will be sought. A search process is called "catenated" if each search begins where the last one left off. If consecutive searches are independent, the average time required will be $\sum_{1 \le i, j \le N} p_i p_j d(i, j)$, where $d(i, j)$ represents the amount of time to do a search that starts at position $i$ and ends at position $j$. This model can be applied, for example, to disk file seek time, if $d(i, j)$ is the time needed to travel from cylinder $i$ to cylinder $j$.

The object of this exercise is to characterize the optimum placement of records for catenated searches, whenever $d(i, j)$ is an increasing function of $|i - j|$, that is, whenever we have $d(i, j) = d_{|i-j|}$ for $d_1 < d_2 < \cdots < d_{N-1}$. (The value of $d_0$ is irrelevant.) Prove that in this case the records are optimally placed, among all $N!$ permutations, if and only if either $p_1 \le p_N \le p_2 \le p_{N-1} \le \cdots \le p_{\lfloor N/2 \rfloor + 1}$ or $p_N \le p_1 \le p_{N-1} \le p_2 \le \cdots \le p_{\lceil N/2 \rceil}$. (Thus, an "organ pipe" arrangement of probabilities is best, as shown in Fig. 2.) *Hint:* Consider any arrangement where the respective probabilities are $q_1 q_2 \ldots q_k s r_k \ldots r_2 r_1 t_1 \ldots t_m$, for some $m \ge 0$ and $k > 0$; $N = 2k + m + 1$. Show that the rearrangement $q'_1 q'_2 \ldots q'_k s r'_k \ldots r'_2 r'_1 t_1 \ldots t_m$ is better, where $q'_i = \min(q_i, r_i)$ and $r'_i = \max(q_i, r_i)$, except when $q'_i = q_i$ and $r'_i = r_i$ for all $i$ or when $q'_i = r_i$ and $r'_i = q_i$ and $t_j = 0$ for all $i$ and $j$. The same holds true when $s$ is not present and $N = 2k + m$.

**19.** [*M20*] Continuing exercise 18, what are the optimal arrangements for catenated searches when the function $d(i, j)$ has the property that $d(i, j) + d(j, i) = c$ for all $i \ne j$? [This situation occurs, for example, on tapes without read-backwards capability, when we do not know the appropriate direction to search; for $i < j$ we have, say, $d(i, j) = a + b(L_{i+1} + \cdots + L_j)$ and $d(j, i) = a + b(L_{j+1} + \cdots + L_N) + r + b(L_1 + \cdots + L_i)$, where $r$ is the rewind time.]

**20.** [*M28*] Continuing exercise 18, what are the optimal arrangements for catenated searches when the function $d(i, j)$ is $\min(d_{|i-j|}, d_{n-|i-j|})$, for $d_1 < d_2 < \cdots$? [This situation occurs, for example, in a two-way linked circular list, or in a two-way shift-register storage device.]

<!-- [Vol. 3 | Book Page 408 | PDF Page 419] -->

**21.** [*M28*] Consider an $n$-dimensional cube whose vertices have coordinates $(d_1, \ldots, d_n)$ with $d_j = 0$ or $1$; two vertices are called *adjacent* if they differ in exactly one coordinate. Suppose that a set of $2^n$ numbers $x_0 \le x_1 \le \cdots \le x_{2^n-1}$ is to be assigned to the $2^n$ vertices in such a way that $\sum_{i, j} |x_i - x_j|$ is minimized, where the sum is over all $i$ and $j$ such that $x_i$ and $x_j$ have been assigned to adjacent vertices. Prove that this minimum will be achieved if, for all $j$, $x_j$ is assigned to the vertex whose coordinates are the binary representation of $j$.

► **22.** [*20*] Suppose you want to search a large file, not for equality but to find the $1000$ records that are *closest* to a given key, in the sense that these $1000$ records have the smallest values of $d(K_j, K)$ for some given distance function $d$. What data structure is most appropriate for such a sequential search?

> *Attempt the end, and never stand to doubt;*
> *Nothing's so hard, but search will find it out.*
> — ROBERT HERRICK, *Seeke and finde* (1648)
