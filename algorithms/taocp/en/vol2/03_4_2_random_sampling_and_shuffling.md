<!-- [Vol. 2 | Book Page 142 | PDF Page 154] -->

### 3.4.2. Random Sampling and Shuffling

Many data processing applications call for an unbiased choice of $n$ records at random from a file containing $N$ records. This problem arises, for example, in quality control or other statistical calculations where sampling is needed. Usually $N$ is very large, so that it is impossible to contain all the data in memory at once; and the individual records themselves are often very large, so that we can't even hold $n$ records in memory. Therefore we seek an efficient procedure for selecting $n$ records by deciding either to accept or to reject each record as it comes along, writing the accepted records onto an output file.

Several methods have been devised for this problem. The most obvious approach is to select each record with probability $n/N$; this may sometimes be appropriate, but it gives only an *average* of $n$ records in the sample. The standard deviation is $\sqrt{n(1 - n/N)}$, and the sample might turn out to be either too large for the desired application or too small to give the necessary results.

Fortunately, a simple modification of the "obvious" procedure gives us what we want: The $(t + 1)$st record should be selected with probability $(n - m)/(N - t)$, if $m$ items have already been selected. This is the appropriate probability, since of all the possible ways to choose $n$ things from $N$ such that $m$ values occur in the first $t$, proportions of
$$
\left. \binom{N - t - 1}{n - m - 1} \middle/ \binom{N - t}{n - m} \right. = \frac{n - m}{N - t} \tag{1}
$$
of them select the $(t + 1)$st element.

The idea developed in the preceding paragraph leads immediately to the following algorithm:

**Algorithm S** (*Selection sampling technique*). To select $n$ records at random from a set of $N$, where $0 < n \le N$.

- **S1.** [Initialize.] Set $t \leftarrow 0$, $m \leftarrow 0$. (During this algorithm, $m$ represents the number of records selected so far, and $t$ is the total number of input records that we have dealt with.)
- **S2.** [Generate $U$.] Generate a random number $U$, uniformly distributed between zero and one.
- **S3.** [Test.] If $(N - t)U \ge n - m$, go to step S5.
- **S4.** [Select.] Select the next record for the sample, and increase $m$ and $t$ by $1$. If $m < n$, go to step S2; otherwise the sample is complete and the algorithm terminates.
- **S5.** [Skip.] Skip the next record (do not include it in the sample), increase $t$ by $1$, and go back to step S2. $\blacksquare$

<!-- [Vol. 2 | Book Page 143 | PDF Page 155] -->
This algorithm may appear to be unreliable at first glance and, in fact, to be incorrect; but a careful analysis (see the exercises below) shows that it is completely trustworthy. It is not difficult to verify that
- **a)** At most $N$ records are input (we never run off the end of the file before choosing $n$ items).
- **b)** The sample is completely unbiased. In particular, the probability that any given element is selected, such as the last element of the file, is $n/N$.

Statement (b) is true in spite of the fact that we are *not* selecting the $(t + 1)$st item with probability $n/N$, but rather with the probability in Eq. (1)! This has caused some confusion in the published literature. Can the reader explain this seeming contradiction?

(*Note:* When using Algorithm S, one should be careful to use a different source of random numbers $U$ each time the program is run, to avoid connections between the samples obtained on different days. This can be done, for example, by choosing a different value of $X_0$ for the linear congruential method each time. The seed value $X_0$ could be set to the current date, or to the last random number $X$ that was generated on the previous run of the program.)

We will usually not have to pass over all $N$ records. In fact, since (b) above says that the last record is selected with probability $n/N$, we will terminate the algorithm *before* considering the last record exactly $(1 - n/N)$ of the time. The average number of records considered when $n = 2$ is about $\frac{2}{3}N$, and the general formulas are given in exercises 5 and 6.

Algorithm S and a number of other sampling techniques are discussed in a paper by C. T. Fan, Mervin E. Muller, and Ivan Rezucha, *J. Amer. Stat. Assoc.* **57** (1962), 387–402. The method was independently discovered by T. G. Jones, *CACM* **5** (1962), 343.

A problem arises if we don't know the value of $N$ in advance, since the precise value of $N$ is crucial in Algorithm S. Suppose we want to select $n$ items at random from a file, without knowing exactly how many are present in that file. We could first go through and count the records, then take a second pass to select them; but it is generally better to sample $m \ge n$ of the original items on the first pass, where $m$ is much less than $N$, so that only $m$ items must be considered on the second pass. The trick, of course, is to do this in such a way that the final result is a truly random sample of the original file.

Since we don't know when the input is going to end, we must keep track of a random sample of the input records seen so far, thus always being prepared for the end. As we read the input we will construct a "reservoir" that contains only the records that have appeared among the previous samples. The first $n$ records always go into the reservoir. When the $(t + 1)$st record is being input, for $t \ge n$, we will have in memory a table of $n$ indices pointing to the records that we have chosen from among the first $t$. The problem is to maintain this situation with $t$ increased by one, namely to find a new random sample from among the $t + 1$ records now known to be present. It is not hard to see that we should include

<!-- [Vol. 2 | Book Page 144 | PDF Page 156] -->
the new record in the new sample with probability $n/(t + 1)$, and in such a case it should replace a random element of the previous sample.

Thus, the following procedure does the job:

**Algorithm R** (*Reservoir sampling*). To select $n$ records at random from a file of unknown size $\ge n$, given $n > 0$. An auxiliary file called the "reservoir" contains all records that are candidates for the final sample. The algorithm uses a table of distinct indices $I[j]$ for $1 \le j \le n$, each of which points to one of the records in the reservoir.

- **R1.** [Initialize.] Input the first $n$ records and copy them to the reservoir. Set $I[j] \leftarrow j$ for $1 \le j \le n$, and set $t \leftarrow m \leftarrow n$. (If the file being sampled has fewer than $n$ records, it will of course be necessary to abort the algorithm and report failure. During this algorithm, indices $I[1]$, $\ldots$, $I[n]$ point to the records in the current sample; $m$ is the size of the reservoir; and $t$ is the number of input records dealt with so far.)
- **R2.** [End of file?] If there are no more records to be input, go to step R6.
- **R3.** [Generate and test.] Increase $t$ by $1$, then generate a random integer $M$ between $1$ and $t$ (inclusive). If $M > n$, go to R5.
- **R4.** [Add to reservoir.] Copy the next record of the input file to the reservoir, increase $m$ by $1$, and set $I[M] \leftarrow m$. (The record previously pointed to by $I[M]$ is being replaced in the sample by the new record.) Go back to R2.
- **R5.** [Skip.] Skip over the next record of the input file (do not include it in the reservoir), and return to step R2.
- **R6.** [Second pass.] Sort the $I$ table entries so that $I[1] < \cdots < I[n]$; then go through the reservoir, copying the records with these indices into the output file that is to hold the final sample. $\blacksquare$

Algorithm R is due to Alan G. Waterman. The reader may wish to work out the example of its operation that appears in exercise 9.

If the records are sufficiently short, it is of course unnecessary to have a reservoir at all; we can keep the $n$ records of the current sample in memory at all times, and the algorithm becomes much simpler (see exercise 10).

The natural question to ask about Algorithm R is, "What is the expected size of the reservoir?" Exercise 11 shows that the average value of $m$ is exactly $n(1 + H_N - H_n)$; this is approximately $n\bigl(1 + \ln(N/n)\bigr)$. So if $N/n = 1000$, the reservoir will contain only about $1/125$ as many items as the original file.

Notice that Algorithms S and R can be used to obtain samples for several independent categories simultaneously. For example, if we have a large file of names and addresses of U.S. residents, we could pick random samples of exactly $10$ people from each of the $50$ states without making $50$ passes through the file, and without first sorting the file by state.

Significant improvements to both Algorithms S and R are possible, when $n/N$ is small, if we generate a single random variable to tell us how many records should be skipped instead of deciding whether or not to skip each record. (See exercise 8.)

<!-- [Vol. 2 | Book Page 145 | PDF Page 157] -->
The sampling problem can be regarded as the computation of a random *combination*, according to the conventional definition of combinations of $N$ things taken $n$ at a time (see Section 1.2.6). Now let us consider the problem of computing a random *permutation* of $t$ objects; we will call this the *shuffling* problem, since shuffling a deck of cards is nothing more than subjecting the deck to a random permutation.

A moment's reflection is enough to convince any card player that traditional shuffling procedures are miserably inadequate. There is no hope of obtaining each of the $t!$ permutations with anywhere near equal probability by such methods. Expert bridge players reportedly make use of this fact when deciding whether or not to finesse. At least seven "riffle shuffles" of a $52$-card deck are needed to reach a distribution within $10\%$ of uniform, and $14$ random riffles are guaranteed to do so [see Aldous and Diaconis, *AMM* **93** (1986), 333–348].

If $t$ is small, we can obtain a random permutation very quickly by generating a random integer between $1$ and $t!$. For example, when $t = 4$, a random number between $1$ and $24$ suffices to select a random permutation from a table of all possibilities. But for large $t$, it is necessary to be more careful if we want to claim that each permutation is equally likely, since $t!$ is much larger than the accuracy of individual random numbers.

A suitable shuffling procedure can be obtained by recalling Algorithm 3.3.2P, which gives a simple correspondence between each of the $t!$ possible permutations and a sequence of numbers $(c_1, c_2, \ldots, c_{t-1})$, with $0 \le c_j \le j$. It is easy to compute such a set of numbers at random, and we can use the correspondence to produce a random permutation.

**Algorithm P** (*Shuffling*). Let $X_1$, $X_2$, $\ldots$, $X_t$ be a set of $t$ numbers to be shuffled.

- **P1.** [Initialize.] Set $j \leftarrow t$.
- **P2.** [Generate $U$.] Generate a random number $U$, uniformly distributed between zero and one.
- **P3.** [Exchange.] Set $k \leftarrow \lfloor jU \rfloor + 1$. (Now $k$ is a random integer, between $1$ and $j$. Exercise 3.4.1–3 explains that division by $j$ should *not* be used to determine $k$.) Exchange $X_k \leftrightarrow X_j$.
- **P4.** [Decrease $j$.] Decrease $j$ by $1$. If $j > 1$, return to step P2. $\blacksquare$

This algorithm was first published by R. A. Fisher and F. Yates [*Statistical Tables* (London, 1938), Example 12], in ordinary language, and by R. Durstenfeld [*CACM* **7** (1964), 420] in computer language. If we merely wish to generate a random permutation of $\{1, \ldots, t\}$ instead of shuffling a given sequence $(X_1, \ldots, X_t)$, we can avoid the exchange operation $X_k \leftrightarrow X_j$ by letting $j$ increase from $1$ to $t$ and setting $X_j \leftarrow X_k$, $X_k \leftarrow j$; see D. E. Knuth, *The Stanford GraphBase* (New York: ACM Press, 1994), 104.

R. Salfi [*COMPSTAT 1974* (Vienna: 1974), 28–35] has pointed out that Algorithm P cannot possibly generate more than $m$ distinct permutations when we obtain the uniform $U$'s with a linear congruential sequence of modulus $m$,

<!-- [Vol. 2 | Book Page 146 | PDF Page 158] -->
or indeed whenever we use a recurrence $U_{n+1} = f(U_n)$ for which $U_n$ can take only $m$ different values, because the final permutation in such cases is entirely determined by the value of the first $U$ that is generated. Thus, for example, if $m = 2^{32}$, certain permutations of $13$ elements will never occur, since $13! \approx 1.45 \times 2^{32}$. In most applications we don't really *want* to see all $13!$ permutations; yet it is disconcerting to know that the excluded ones are determined by a fairly simple mathematical rule such as a lattice structure (see Section 3.3.4).

This problem does not arise when we use a lagged Fibonacci generator like 3.2.2–(7) with a sufficiently long period. But even with such methods we cannot get all permutations uniformly unless we are able to specify at least $t!$ different seed values to initialize the generator. In other words, we can't get $\lg t!$ truly random bits out unless we put $\lg t!$ truly random bits in. Section 3.5 shows that we need not despair about this.

Algorithm S can easily be modified to yield a random permutation of a random combination (see exercise 15). For a discussion of random combinatorial objects of other kinds (e.g., partitions), see Section 7.2 and/or the book *Combinatorial Algorithms* by Nijenhuis and Wilf (New York: Academic Press, 1975).

### EXERCISES

**1.** $[M12]$ Explain Eq. (1).

**2.** $[20]$ Prove that Algorithm S never tries to read more than $N$ records of its input file.

**► 3.** $[22]$ The $(t + 1)$st item in Algorithm S is selected with probability $(n - m)/(N - t)$, not $n/N$, yet the text claims that the sample is unbiased; thus each item should be selected with the *same* probability. How can both of these statements be true?

**4.** $[M23]$ Let $p(m, t)$ be the probability that exactly $m$ items are selected from among the first $t$ in the selection sampling technique. Show directly from Algorithm S that
$$
p(m, t) = \left. \binom{t}{m} \binom{N - t}{n - m} \middle/ \binom{N}{n}, \right. \qquad \text{for } 0 \le t \le N.
$$

**5.** $[M24]$ What is the average value of $t$ when Algorithm S terminates? (In other words, how many of the $N$ records have been passed, on the average, before the sample is complete?)

**6.** $[M24]$ What is the standard deviation of the value computed in exercise 5?

**7.** $[M25]$ Prove that any *given* choice of $n$ records from the set of $N$ is obtained by Algorithm S with probability $1/\binom{N}{n}$. Therefore the sample is completely unbiased.

**► 8.** $[M39]$ (J. S. Vitter.) Algorithm S computes one uniform deviate for each input record it handles. The purpose of this exercise is to consider a more efficient approach in which we calculate more quickly the proper number $X$ of input records to skip before the first selection is made.
- **a)** What is the probability that $X \ge k$, given $k$?
- **b)** Show that the result of (a) allows us to calculate $X$ by generating only one uniform $U$ and then doing $O(X)$ other calculations.
- **c)** Show that we may also set $X \leftarrow \min(Y_N, Y_{N-1}, \ldots, Y_{N-n+1})$, where the $Y$'s are independent and each $Y_t$ is a random integer in the range $0 \le Y_t < t$.

<!-- [Vol. 2 | Book Page 147 | PDF Page 159] -->
- **d)** For maximum speed, show that $X$ can also be calculated in $O(1)$ steps, on the average, using a "squeeze method" like Eq. 3.4.1–(18).

**9.** $[12]$ Let $n = 3$. If Algorithm R is applied to a file containing $20$ records numbered $1$ thru $20$, and if the random numbers generated in step R3 are respectively
$$
4, 1, 6, 7, 5, 3, 5, 11, 11, 3, 7, 9, 3, 11, 4, 5, 4,
$$
which records go into the reservoir? Which are in the final sample?

**10.** $[15]$ Modify Algorithm R so that the reservoir is eliminated, assuming that the $n$ records of the current sample can be held in memory.

**► 11.** $[M25]$ Let $p_m$ be the probability that exactly $m$ elements are put into the reservoir during the first pass of Algorithm R. Determine the generating function $G(z) = \sum_m p_m z^m$, and find the mean and standard deviation. (Use the ideas of Section 1.2.10.)

**12.** $[M26]$ The gist of Algorithm P is that any permutation $\pi$ can be uniquely written as a product of transpositions in the form $\pi = (a_t t) \ldots (a_3 3)(a_2 2)$, where $1 \le a_j \le j$ for $t \ge j > 1$. Prove that there is also a unique representation of the form $\pi = (b_2 2)(b_3 3) \ldots (b_t t)$, where $1 \le b_j \le j$ for $1 < j \le t$, and design an algorithm that computes the $b$'s from the $a$'s in $O(t)$ steps.

**13.** $[M23]$ (S. W. Golomb.) One of the most common ways to shuffle cards is to divide the deck into two parts as equal as possible, and to "riffle" them together. (According to the discussion of card-playing etiquette in Hoyle's rules of card games, "A shuffle of this sort should be made about three times to mix the cards thoroughly.") Consider a deck of $2n - 1$ cards $X_1$, $X_2$, $\ldots$, $X_{2n-1}$; a "perfect shuffle" $s$ divides this deck into $X_1$, $X_2$, $\ldots$, $X_n$ and $X_{n+1}$, $\ldots$, $X_{2n-1}$, then perfectly interleaves them to obtain $X_1$, $X_{n+1}$, $X_2$, $X_{n+2}$, $\ldots$, $X_{2n-1}$, $X_n$. The "cut" operation $c^j$ changes $X_1$, $X_2$, $\ldots$, $X_{2n-1}$ into $X_{j+1}$, $\ldots$, $X_{2n-1}$, $X_1$, $\ldots$, $X_j$. Show that by combining perfect shuffles and cuts, at most $(2n - 1)(2n - 2)$ different arrangements of the deck are possible, if $n > 1$.

**14.** $[22]$ A cut-and-riffle permutation of $a_0 a_1 \ldots a_{n-1}$ changes it to sequence that contains the subsequences
$$
a_x\,a_{(x+1) \bmod n} \ldots a_{(y-1) \bmod n} \qquad \text{and} \qquad a_y\,a_{(y+1) \bmod n} \ldots a_{(x-1) \bmod n}
$$
intermixed in some way, for some $x$ and $y$. Thus, $3890145267$ is a cut-and-riffle of $0123456789$, with $x = 3$ and $y = 8$.

- **a)** Beginning with $52$ playing cards arranged in the standard order
$$
\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\clubsuit}{4}\;\underset{\clubsuit}{5}\;\underset{\clubsuit}{6}\;\underset{\clubsuit}{7}\;\underset{\clubsuit}{8}\;\underset{\clubsuit}{9}\;\underset{\clubsuit}{10}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\diamondsuit}{2}\;\underset{\diamondsuit}{3}\;\underset{\diamondsuit}{4}\;\underset{\diamondsuit}{5}\;\underset{\diamondsuit}{6}\;\underset{\diamondsuit}{7}\;\underset{\diamondsuit}{8}\;\underset{\diamondsuit}{9}\;\underset{\diamondsuit}{10}\;\underset{\diamondsuit}{\text{J}}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\diamondsuit}{\text{K}}\;\underset{\diamondsuit}{\text{A}}\;\underset{\heartsuit}{2}\;\underset{\heartsuit}{3}\;\underset{\heartsuit}{4}\;\underset{\heartsuit}{5}\;\underset{\heartsuit}{6}\;\underset{\heartsuit}{7}\;\underset{\heartsuit}{8}\;\underset{\heartsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\heartsuit}{\text{J}}\;\underset{\heartsuit}{\text{Q}}\;\underset{\heartsuit}{\text{K}}\;\underset{\heartsuit}{\text{A}}\;\underset{\spadesuit}{2}\;\underset{\spadesuit}{3}\;\underset{\spadesuit}{4}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\spadesuit}{7}\;\underset{\spadesuit}{8}\;\underset{\spadesuit}{9}\;\underset{\spadesuit}{10}\;\underset{\spadesuit}{\text{J}}\;\underset{\spadesuit}{\text{Q}}\;\underset{\spadesuit}{\text{K}}\;\underset{\spadesuit}{\text{A}},
$$
Mr. J. H. Quick (a student) did a random cut-and-riffle; then he removed the leftmost card and inserted it in a random place, obtaining the sequence
$$
\underset{\clubsuit}{9}\;\underset{\clubsuit}{10}\;\underset{\heartsuit}{\text{K}}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\heartsuit}{\text{A}}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\diamondsuit}{2}\;\underset{\heartsuit}{\text{Q}}\;\underset{\diamondsuit}{3}\;\underset{\spadesuit}{2}\;\underset{\spadesuit}{3}\;\underset{\spadesuit}{4}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\spadesuit}{7}\;\underset{\diamondsuit}{4}\;\underset{\spadesuit}{8}\;\underset{\spadesuit}{9}\;\underset{\diamondsuit}{5}\;\underset{\spadesuit}{10}\;\underset{\diamondsuit}{6}\;\underset{\spadesuit}{\text{J}}\;\underset{\diamondsuit}{7}\;\underset{\spadesuit}{\text{Q}}\;\underset{\diamondsuit}{8}\;\underset{\spadesuit}{\text{K}}\;\underset{\diamondsuit}{9}\;\underset{\diamondsuit}{10}\;\underset{\diamondsuit}{\text{J}}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\spadesuit}{\text{A}}\;\underset{\diamondsuit}{\text{K}}\;\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\diamondsuit}{\text{A}}\;\underset{\clubsuit}{4}\;\underset{\heartsuit}{2}\;\underset{\heartsuit}{3}\;\underset{\heartsuit}{4}\;\underset{\clubsuit}{5}\;\underset{\clubsuit}{6}\;\underset{\heartsuit}{5}\;\underset{\heartsuit}{6}\;\underset{\heartsuit}{7}\;\underset{\heartsuit}{8}\;\underset{\clubsuit}{7}\;\underset{\heartsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\heartsuit}{\text{J}}\;\underset{\clubsuit}{8}.
$$
Which card did he move from the leftmost position?

- **b)** Starting again with the deck in its original order, Quick now did *three* cut-and-riffles before moving the leftmost card to a new place:
$$
\underset{\diamondsuit}{10}\;\underset{\clubsuit}{\text{J}}\;\underset{\clubsuit}{\text{Q}}\;\underset{\spadesuit}{3}\;\underset{\heartsuit}{4}\;\underset{\heartsuit}{5}\;\underset{\diamondsuit}{6}\;\underset{\diamondsuit}{\text{J}}\;\underset{\spadesuit}{\text{J}}\;\underset{\spadesuit}{\text{Q}}\;\underset{\spadesuit}{4}\;\underset{\heartsuit}{6}\;\underset{\clubsuit}{\text{K}}\;\underset{\clubsuit}{\text{A}}\;\underset{\clubsuit}{2}\;\underset{\clubsuit}{3}\;\underset{\heartsuit}{\text{K}}\;\underset{\clubsuit}{4}\;\underset{\heartsuit}{7}\;\underset{\spadesuit}{5}\;\underset{\spadesuit}{6}\;\underset{\diamondsuit}{\text{Q}}\;\underset{\spadesuit}{\text{A}}\;\underset{\diamondsuit}{7}\;\underset{\clubsuit}{5}\;\underset{\heartsuit}{\text{A}}\;\underset{\heartsuit}{8}\;\underset{\spadesuit}{7}\;\underset{\clubsuit}{6}\;\underset{\diamondsuit}{\text{K}}\;\underset{\spadesuit}{\text{K}}\;\underset{\heartsuit}{9}\;\underset{\diamondsuit}{\text{A}}\;\underset{\clubsuit}{7}\;\underset{\clubsuit}{8}\;\underset{\clubsuit}{9}\;\underset{\heartsuit}{10}\;\underset{\spadesuit}{8}\;\underset{\clubsuit}{10}\;\underset{\diamondsuit}{8}\;\underset{\heartsuit}{2}\;\underset{\diamondsuit}{5}\;\underset{\heartsuit}{\text{J}}\;\underset{\diamondsuit}{2}\;\underset{\diamondsuit}{3}\;\underset{\heartsuit}{\text{Q}}\;\underset{\diamondsuit}{4}\;\underset{\spadesuit}{9}\;\underset{\heartsuit}{3}\;\underset{\spadesuit}{2}\;\underset{\diamondsuit}{9}\;\underset{\spadesuit}{10}.
$$
Which card did he move this time?

<!-- [Vol. 2 | Book Page 148 | PDF Page 160] -->

**► 15.** $[30]$ (Ole-Johan Dahl.) If $X_k = k$ for $1 \le k \le t$ at the start of Algorithm P, and if we terminate the algorithm when $j$ reaches the value $t - n$, the sequence $X_{t-n+1}$, $\ldots$, $X_t$ is a random permutation of a random combination of $n$ elements. Show how to simulate the effect of this procedure using only $O(n)$ cells of memory.

**► 16.** $[M25]$ Devise a way to compute a random sample of $n$ records from $N$, given $N$ and $n$, based on the idea of hashing (Section 6.4). Your method should use $O(n)$ storage locations and an average of $O(n)$ units of time, and it should present the sample as a sorted set of integers $1 \le X_1 < X_2 < \cdots < X_n \le N$.

**17.** $[M22]$ (R. W. Floyd.) Prove that the following algorithm generates a random sample $S$ of $n$ integers from $\{1, \ldots, N\}$: Set $S \leftarrow \emptyset$; then for $j \leftarrow N - n + 1$, $N - n + 2$, $\ldots$, $N$ (in this order), set $k \leftarrow \lfloor jU \rfloor + 1$ and
$$
S \leftarrow \begin{cases}
S \cup \{k\}, & \text{if } k \notin S; \\
S \cup \{j\}, & \text{if } k \in S.
\end{cases}
$$
