<!-- [Vol. 2 | Book Page 1 | PDF Page 13] -->

# CHAPTER THREE

# RANDOM NUMBERS

> *Any one who considers arithmetical*  
> *methods of producing random digits*  
> *is, of course, in a state of sin.*  
> — JOHN VON NEUMANN (1951)

> *Lest men suspect your tale untrue,*  
> *Keep probability in view.*  
> — JOHN GAY (1727)

> *There wanted not some beams of light*  
> *to guide men in the exercise of their Stocastick faculty.*  
> — JOHN OWEN (1662)

## 3.1. INTRODUCTION

NUMBERS that are "chosen at random" are useful in many different kinds of applications. For example:

a) *Simulation.* When a computer is being used to simulate natural phenomena, random numbers are required to make things realistic. Simulation covers many fields, from the study of nuclear physics (where particles are subject to random collisions) to operations research (where people come into, say, an airport at random intervals).

b) *Sampling.* It is often impractical to examine all possible cases, but a random sample will provide insight into what constitutes "typical" behavior.

c) *Numerical analysis.* Ingenious techniques for solving complicated numerical problems have been devised using random numbers. Several books have been written on this subject.

d) *Computer programming.* Random values make a good source of data for testing the effectiveness of computer algorithms. More importantly, they are crucial to the operation of *randomized algorithms*, which are often far superior to their deterministic counterparts. This use of random numbers is the primary application of interest to us in this series of books; it accounts for the fact that

<!-- [Vol. 2 | Book Page 2 | PDF Page 14] -->

random numbers are already being considered here in Chapter 3, before most of the other computer algorithms have appeared.

e) *Decision making.* There are reports that many executives make their decisions by flipping a coin or by throwing darts, etc. It is also rumored that some college professors prepare their grades on such a basis. Sometimes it is important to make a completely "unbiased" decision. Randomness is also an essential part of optimal strategies in the theory of matrix games.

f) *Aesthetics.* A little bit of randomness makes computer-generated graphics and music seem more lively. For example, a pattern like

![A slightly perturbed grid of squares tends to look more appealing than a strictly regular grid of squares.](../../assets/vol2/fig_03_01_aesthetics.png)

in certain contexts. [See D. E. Knuth, *Bull. Amer. Math. Soc.* **1** (1979), 369.]

g) *Recreation.* Rolling dice, shuffling decks of cards, spinning roulette wheels, etc., are fascinating pastimes for just about everybody. These traditional uses of random numbers have suggested the name "Monte Carlo method," a general term used to describe any algorithm that employs random numbers.

People who think about this topic almost invariably get into philosophical discussions about what the word "random" means. In a sense, there is no such thing as a random number; for example, is 2 a random number? Rather, we speak of a *sequence of independent random numbers* with a specified *distribution*, and this means loosely that each number was obtained merely by chance, having nothing to do with other numbers of the sequence, and that each number has a specified probability of falling in any given range of values.

A *uniform* distribution on a finite set of numbers is one in which each possible number is equally probable. A distribution is generally understood to be uniform unless some other distribution is specifically mentioned.

Each of the ten digits 0 through 9 will occur about $\frac{1}{10}$ of the time in a (uniform) sequence of random digits. Each pair of two successive digits should occur about $\frac{1}{100}$ of the time, and so on. Yet, if we take a truly random sequence of a million digits, it will not always have exactly 100,000 zeros, 100,000 ones, etc. In fact, chances of this are quite slim; a *sequence* of such sequences will have this character on the average.

Any specified sequence of a million digits is as probable as any other. Thus, if we are choosing a million digits at random and if the first 999,999 of them happen to come out to be zero, the chance that the final digit is zero is still exactly $\frac{1}{10}$, in a truly random situation. These statements seem paradoxical to many people, yet no contradiction is really involved.

There are several ways to formulate decent abstract definitions of randomness, and we will return to this interesting subject in Section 3.5; but for the moment, let us content ourselves with an intuitive understanding of the concept.

Many years ago, people who needed random numbers in their scientific work would draw balls out of a "well-stirred urn," or they would roll dice or deal out

<!-- [Vol. 2 | Book Page 3 | PDF Page 15] -->

cards. A table of over 40,000 random digits, "taken at random from census reports," was published in 1927 by L. H. C. Tippett. Since then, a number of devices have been built to generate random numbers mechanically. The first such machine was used in 1939 by M. G. Kendall and B. Babington-Smith to produce a table of 100,000 random digits. The Ferranti Mark I computer, first installed in 1951, had a built-in instruction that put 20 random bits into the accumulator using a resistance noise generator; this feature had been recommended by A. M. Turing. In 1955, the RAND Corporation published a widely used table of a million random digits obtained with the help of another special device. A famous random-number machine called ERNIE has been used for many years to pick the winning numbers in the British Premium Savings Bonds lottery. [See the articles by Kendall and Babington-Smith in *J. Royal Stat. Soc.* **A101** (1938), 147–166; **B6** (1939), 51–61. See also S. H. Lavington's discussion of the Mark I in *CACM* **21** (1978), 4–12; the review of the RAND table in *Math. Comp.* **10** (1956), 39–43; and the discussion of ERNIE by W. E. Thomson, *J. Royal Stat. Soc.* **A122** (1959), 301–333.]

Shortly after computers were introduced, people began to search for efficient ways to obtain random numbers within computer programs. A table could be used, but this method is of limited utility because of the memory space and input time requirement, because the table may be too short, and because it is a bit of a nuisance to prepare and maintain the table. A machine such as ERNIE might be attached to the computer, as in the Ferranti Mark I, but this has proved to be unsatisfactory since it is impossible to reproduce calculations exactly a second time when checking out a program; moreover, such machines have tended to suffer from malfunctions that are extremely difficult to detect. Advances in technology made tables useful again during the 1990s, because a billion well-tested random bytes could be distributed on CDROM. George Marsaglia helped resuscitate random tables in 1995 by preparing a demonstration disk that contained 650 random megabytes, generated by combining the output of a noise-diode circuit with deterministically scrambled rap music. (He called it "white and black noise.")

The inadequacy of mechanical methods in the early days led to an interest in the production of random numbers using a computer's ordinary arithmetic operations. John von Neumann first suggested this approach in about 1946; his idea was to take the square of the previous random number and to extract the middle digits. For example, if we are generating 10-digit numbers and the previous value was 5772156649, we square it to get

$$33317792380594909201;$$

the next number is therefore 7923805949.

There is a fairly obvious objection to this technique: How can a sequence generated in such a way be random, since each number is completely determined by its predecessor? (See von Neumann's comment at the beginning of this chapter.) The answer is that the sequence *isn't* random, but it *appears* to be. In typical applications the actual relationship between one number and

<!-- [Vol. 2 | Book Page 4 | PDF Page 16] -->

its successor has no physical significance; hence the nonrandom character is not really undesirable. Intuitively, the middle square seems to be a fairly good scrambling of the previous number.

Sequences generated in a deterministic way such as this are often called *pseudorandom* or *quasirandom* sequences in the highbrow technical literature, but in most places of this book we shall simply call them random sequences, with the understanding that they only *appear* to be random. Being "apparently random" is perhaps all that can be said about any random sequence anyway. Random numbers generated deterministically on computers have worked quite well in nearly every application, provided that a suitable method has been carefully selected. Of course, deterministic sequences aren't always the answer; they certainly shouldn't replace ERNIE for the lotteries.

Von Neumann's original "middle-square method" has actually proved to be a comparatively poor source of random numbers. The danger is that the sequence tends to get into a rut, a short cycle of repeating elements. For example, if zero ever appears as a number of the sequence, it will continually perpetuate itself.

Several people experimented with the middle-square method in the early 1950s. Working with numbers that have four digits instead of ten, G. E. Forsythe tried 16 different starting values and found that 12 of them led to sequences ending with the cycle 6100, 2100, 4100, 8100, 6100, $\dots$, while two of them degenerated to zero. More extensive tests were carried out by N. Metropolis, mostly in the binary number system. He showed that when 20-bit numbers are being used, there are 13 different cycles into which the middle-square sequence might degenerate, the longest of which has a period of length 142.

It is fairly easy to restart the middle-square method on a new value when zero has been detected, but long cycles are somewhat harder to avoid. Exercises 6 and 7 discuss some interesting ways to determine the cycles of periodic sequences, using very little memory space.

A theoretical disadvantage of the middle-square method is given in exercises 9 and 10. On the other hand, working with 38-bit numbers, Metropolis obtained a sequence of about 750,000 numbers before degeneracy occurred, and the resulting $750,000 \times 38$ bits satisfactorily passed statistical tests for randomness. [*Symp. on Monte Carlo Methods* (Wiley, 1956), 29–36.] This experience showed that the middle-square method *can* give usable results, but it is rather dangerous to put much faith in it until after elaborate computations have been performed.

Many random number generators in use when this chapter was first written were not very good. People have traditionally tended to avoid learning about such subroutines; old methods that were comparatively unsatisfactory have been passed down blindly from one programmer to another, until the users have no understanding of the original limitations. We shall see in this chapter that the most important facts about random number generators are not difficult to learn, although prudence is necessary to avoid common pitfalls.

It is not easy to invent a foolproof source of random numbers. This fact was convincingly impressed upon the author in 1959, when he attempted to create a fantastically good generator using the following peculiar approach:

<!-- [Vol. 2 | Book Page 5 | PDF Page 17] -->

**Algorithm K** (*"Super-random" number generator*). Given a 10-digit decimal number $X$, this algorithm may be used to change $X$ to the number that should come next in a supposedly random sequence. Although the algorithm might be expected to yield quite a random sequence, reasons given below show that it is not, in fact, very good at all. (The reader need not study this algorithm in great detail except to observe how complicated it is; note, in particular, steps K1 and K2.)

- **K1.** [Choose number of iterations.] Set $Y \leftarrow \lfloor X/10^9 \rfloor$, the most significant digit of $X$. (We will execute steps K2 through K13 exactly $Y + 1$ times; that is, we will apply randomizing transformations a *random* number of times.)
- **K2.** [Choose random step.] Set $Z \leftarrow \lfloor X/10^8 \rfloor \bmod 10$, the second most significant digit of $X$. Go to step $\text{K}(3 + Z)$. (That is, we now jump to a *random* step in the program.)
- **K3.** [Ensure $\ge 5 \times 10^9$.] If $X < 5000000000$, set $X \leftarrow X + 5000000000$.
- **K4.** [Middle square.] Replace $X$ by $\lfloor X^2/10^5 \rfloor \bmod 10^{10}$, that is, by the middle of the square of $X$.
- **K5.** [Multiply.] Replace $X$ by $(1001001001\,X) \bmod 10^{10}$.
- **K6.** [Pseudo-complement.] If $X < 100000000$, then set $X \leftarrow X + 9814055677$; otherwise set $X \leftarrow 10^{10} - X$.
- **K7.** [Interchange halves.] Interchange the low-order five digits of $X$ with the high-order five digits; that is, set $X \leftarrow 10^5(X \bmod 10^5) + \lfloor X/10^5 \rfloor$, the middle 10 digits of $(10^{10} + 1)X$.
- **K8.** [Multiply.] Same as step K5.
- **K9.** [Decrease digits.] Decrease each nonzero digit of the decimal representation of $X$ by one.
- **K10.** [99999 modify.] If $X < 10^5$, set $X \leftarrow X^2 + 99999$; otherwise set $X \leftarrow X - 99999$.
- **K11.** [Normalize.] (At this point $X$ cannot be zero.) If $X < 10^9$, set $X \leftarrow 10X$ and repeat this step.
- **K12.** [Modified middle square.] Replace $X$ by $\lfloor X(X - 1)/10^5 \rfloor \bmod 10^{10}$, that is, by the middle 10 digits of $X(X - 1)$.
- **K13.** [Repeat?] If $Y > 0$, decrease $Y$ by 1 and return to step K2. If $Y = 0$, the algorithm terminates with $X$ as the desired "random" value. $\blacksquare$

(The machine-language program corresponding to this algorithm was intended to be so complicated that a person reading a listing of it without explanatory comments wouldn't know what the program was doing.)

Considering all the contortions of Algorithm K, doesn't it seem plausible that it should produce almost an infinite supply of unbelievably random numbers? No! In fact, when this algorithm was first put onto a computer, it almost immediately converged to the 10-digit value 6065038420, which — by extraordinary

<!-- [Vol. 2 | Book Page 6 | PDF Page 18] -->

**Table 1**  
A COLOSSAL COINCIDENCE: THE NUMBER 6065038420 IS TRANSFORMED INTO ITSELF BY ALGORITHM K.

| Step | $X$ (after) | | Step | $X$ (after) | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| K1 | 6065038420 | | K9 | 1107855700 | |
| K3 | 6065038420 | | K10 | 1107755701 | |
| K4 | 6910360760 | | K11 | 1107755701 | |
| K5 | 8031120760 | | K12 | 1226919902 | $Y = 3$ |
| K6 | 1968879240 | | K5 | 0048821902 | |
| K7 | 7924019688 | | K6 | 9862877579 | |
| K8 | 9631707688 | | K7 | 7757998628 | |
| K9 | 8520606577 | | K8 | 2384626628 | |
| K10 | 8520506578 | | K9 | 1273515517 | |
| K11 | 8520506578 | | K10 | 1273415518 | |
| K12 | 0323372207 | $Y = 6$ | K11 | 1273415518 | |
| K6 | 9676627793 | | K12 | 5870802097 | $Y = 2$ |
| K7 | 2779396766 | | K11 | 5870802097 | |
| K8 | 4942162766 | | K12 | 3172562687 | $Y = 1$ |
| K9 | 3831051655 | | K4 | 1540029446 | |
| K10 | 3830951656 | | K5 | 7015475446 | |
| K11 | 3830951656 | | K6 | 2984524554 | |
| K12 | 1905867781 | $Y = 5$ | K7 | 2455429845 | |
| K12 | 3319967479 | $Y = 4$ | K8 | 2730274845 | |
| K6 | 6680032521 | | K9 | 1620163734 | |
| K7 | 3252166800 | | K10 | 1620063735 | |
| K8 | 2218966800 | | K11 | 1620063735 | |
| | | | K12 | 6065038420 | $Y = 0$ |

coincidence — is transformed into itself by the algorithm (see Table 1). With another starting number, the sequence began to repeat after 7401 values, in a cyclic period of length 3178.

The moral of this story is that *random numbers should not be generated with a method chosen at random*. Some theory should be used.

In the following sections we shall consider random number generators that are superior to the middle-square method and to Algorithm K. The corresponding sequences are guaranteed to have certain desirable random properties, and no degeneracy will occur. We shall explore the reasons for this random-like behavior in some detail, and we shall also consider techniques for manipulating random numbers. For example, one of our investigations will be the shuffling of a simulated deck of cards within a computer program.

Section 3.6 summarizes this chapter and lists several bibliographic sources.

## EXERCISES

- ► **1.** $[20]$ Suppose that you wish to obtain a decimal digit at random, not using a computer. Which of the following methods would be suitable?

<!-- [Vol. 2 | Book Page 7 | PDF Page 19] -->

  - **a)** Open a telephone directory to a random place by sticking your finger in it somewhere, and use the units digit of the first number found on the selected page.
  - **b)** Same as (a), but use the units digit of the *page* number.
  - **c)** Roll a die that is in the shape of a regular icosahedron, whose twenty faces have been labeled with the digits $0, 0, 1, 1, \dots, 9, 9$. Use the digit that appears on top, when the die comes to rest. (A felt-covered table with a hard surface is recommended for rolling dice.)
  - **d)** Expose a geiger counter to a source of radioactivity for one minute (shielding yourself) and use the units digit of the resulting count. Assume that the geiger counter displays the number of counts in decimal notation, and that the count is initially zero.
  - **e)** Glance at your wristwatch; and if the position of the second-hand is between $6n$ and $6(n + 1)$ seconds, choose the digit $n$.
  - **f)** Ask a friend to think of a random digit, and use the digit he names.
  - **g)** Ask an enemy to think of a random digit, and use the digit he names.
  - **h)** Assume that 10 horses are entered in a race and that you know nothing whatever about their qualifications. Assign to these horses the digits 0 to 9, in arbitrary fashion, and after the race use the winner's digit.

- **2.** $[M22]$ In a random sequence of a million decimal digits, what is the probability that there are exactly 100,000 of each possible digit?

- **3.** $[10]$ What number follows 1010101010 in the middle-square method?

- **4.** $[20]$ (a) Why can't the value of $X$ be zero when step K11 of Algorithm K is performed? What would be wrong with the algorithm if $X$ could be zero? (b) Use Table 1 to deduce what happens when Algorithm K is applied repeatedly with the starting value $X = 3830951656$.

- **5.** $[15]$ Explain why, in any case, Algorithm K should not be expected to provide infinitely many random numbers, in the sense that (even if the coincidence given in Table 1 had not occurred) one knows in advance that any sequence generated by Algorithm K will eventually be periodic.

- ► **6.** $[M21]$ Suppose that we want to generate a sequence of integers $X_0, X_1, X_2, \dots,$ in the range $0 \le X_n < m$. Let $f(x)$ be any function such that $0 \le x < m$ implies $0 \le f(x) < m$. Consider a sequence formed by the rule $X_{n+1} = f(X_n)$. (Examples are the middle-square method and Algorithm K.)
  - **a)** Show that the sequence is ultimately periodic, in the sense that there exist numbers $\lambda$ and $\mu$ for which the values
    $$X_0, \, X_1, \, \dots, \, X_\mu, \, \dots, \, X_{\mu+\lambda-1}$$
    are distinct, but $X_{n+\lambda} = X_n$ when $n \ge \mu$. Find the maximum and minimum possible values of $\mu$ and $\lambda$.
  - **b)** (R. W. Floyd.) Show that there exists an $n > 0$ such that $X_n = X_{2n}$; and the smallest such value of $n$ lies in the range $\mu \le n \le \mu + \lambda$. Furthermore the value of $X_n$ is unique in the sense that if $X_n = X_{2n}$ and $X_r = X_{2r}$, then $X_r = X_n$.
  - **c)** Use the idea of part (b) to design an algorithm that calculates $\mu$ and $\lambda$ for any given function $f$ and any given $X_0$, using only $O(\mu + \lambda)$ steps and only a bounded number of memory locations.

<!-- [Vol. 2 | Book Page 8 | PDF Page 20] -->

- ► **7.** $[M21]$ (R. P. Brent, 1977.) Let $\ell(n)$ be the greatest power of 2 that is less than or equal to $n$; thus, for example, $\ell(15) = 8$ and $\ell(\ell(n)) = \ell(n)$.
  - **a)** Show that, in terms of the notation in exercise 6, there exists an $n > 0$ such that $X_n = X_{\ell(n)-1}$. Find a formula that expresses the least such $n$ in terms of the periodicity numbers $\mu$ and $\lambda$.
  - **b)** Apply this result to design an algorithm that can be used in conjunction with any random number generator of the type $X_{n+1} = f(X_n)$, to prevent it from cycling indefinitely. Your algorithm should calculate the period length $\lambda$, and it should use only a small amount of memory space — you must not simply store all of the computed sequence values!

- **8.** $[23]$ Make a complete examination of the middle-square method in the case of two-digit decimal numbers.
  - **a)** We might start the process out with any of the 100 possible values 00, 01, $\dots$, 99. How many of these values lead ultimately to the repeating cycle 00, 00, $\dots$? [*Example:* Starting with 43, we obtain the sequence 43, 84, 05, 02, 00, 00, 00, $\dots$.]
  - **b)** How many possible final cycles are there? How long is the longest cycle?
  - **c)** What starting value or values will give the largest number of distinct elements before the sequence repeats?

- **9.** $[M14]$ Prove that the middle-square method using $2n$-digit numbers to the base $b$ has the following disadvantage: If the sequence includes any number whose most significant $n$ digits are zero, the succeeding numbers will get smaller and smaller until zero occurs repeatedly.

- **10.** $[M16]$ Under the assumptions of the preceding exercise, what can you say about the sequence of numbers following $X$ if the *least* significant $n$ digits of $X$ are zero? What if the least significant $n + 1$ digits are zero?

- ► **11.** $[M26]$ Consider sequences of random number generators having the form described in exercise 6. If we choose $f(x)$ and $X_0$ at random — in other words, if we assume that each of the $m^m$ possible functions $f(x)$ is equally probable and that each of the $m$ possible values of $X_0$ is equally probable — what is the probability that the sequence will eventually degenerate into a cycle of length $\lambda = 1$? (*Note:* The assumptions of this problem give a natural way to think of a "random" random number generator of this type. A method such as Algorithm K may be expected to behave somewhat like the generator considered here; the answer to this problem gives a measure of how colossal the coincidence of Table 1 really is.)

- ► **12.** $[M31]$ Under the assumptions of the preceding exercise, what is the average length of the final cycle? What is the average length of the sequence before it begins to cycle? (In the notation of exercise 6, we wish to examine the average values of $\lambda$ and of $\mu + \lambda$.)

- **13.** $[M42]$ If $f(x)$ is chosen at random in the sense of exercise 11, what is the average length of the *longest* cycle obtainable by varying the starting value $X_0$? (*Note:* We have already considered the analogous problem in the case that $f(x)$ is a random permutation; see exercise 1.3.3–23.)

- **14.** $[M38]$ If $f(x)$ is chosen at random in the sense of exercise 11, what is the average number of distinct final cycles obtainable by varying the starting value? [See exercise 8(b).]

- **15.** $[M15]$ If $f(x)$ is chosen at random in the sense of exercise 11, what is the probability that none of the final cycles has length 1, regardless of the choice of $X_0$?

<!-- [Vol. 2 | Book Page 9 | PDF Page 21] -->

- **16.** $[15]$ A sequence generated as in exercise 6 must begin to repeat after at most $m$ values have been generated. Suppose we generalize the method so that $X_{n+1}$ depends on $X_{n-1}$ as well as on $X_n$; formally, let $f(x, y)$ be a function such that $0 \le x, y < m$ implies $0 \le f(x, y) < m$. The sequence is constructed by selecting $X_0$ and $X_1$ arbitrarily, and then letting
  $$X_{n+1} = f(X_n, X_{n-1}), \qquad \text{for } n > 0.$$
  What is the maximum period conceivably attainable in this case?

- **17.** $[10]$ Generalize the situation in the previous exercise so that $X_{n+1}$ depends on the preceding $k$ values of the sequence.

- **18.** $[M20]$ Invent a method analogous to that of exercise 7 for finding cycles in the general form of random number generator discussed in exercise 17.

- **19.** $[M48]$ Solve the problems of exercises 11 through 15 for the more general case that $X_{n+1}$ depends on the preceding $k$ values of the sequence; each of the $m^{m^k}$ functions $f(x_1, \dots, x_k)$ is to be considered equally probable. (*Note:* The number of functions that yield the *maximum* period is analyzed in exercise 2.3.4.2–23.)

- **20.** $[30]$ Find all nonnegative $X < 10^{10}$ that lead ultimately via Algorithm K to the self-reproducing number in Table 1.

- **21.** $[42]$ Prove or disprove: The mapping $X \mapsto f(X)$ defined by Algorithm K has exactly five cycles, of lengths 3178, 1606, 1024, 943, and 1.

- **22.** $[21]$ (H. Rolletschek.) Would it be a good idea to generate random numbers by using the sequence $f(0), f(1), f(2), \dots,$ where $f$ is a random function, instead of using $x_0, f(x_0), f(f(x_0)),$ etc.?

- ► **23.** $[M26]$ (D. Foata and A. Fuchs, 1970.) Show that each of the $m^m$ functions $f(x)$ considered in exercise 6 can be represented as a sequence $(x_0, x_1, \dots, x_{m-1})$ having the following properties:
  - **i)** $(x_0, x_1, \dots, x_{m-1})$ is a permutation of $(f(0), f(1), \dots, f(m - 1))$.
  - **ii)** $(f(0), \dots, f(m - 1))$ can be uniquely reconstructed from $(x_0, x_1, \dots, x_{m-1})$.
  - **iii)** The elements that appear in cycles of $f$ are $\{x_0, x_1, \dots, x_{k-1}\}$, where $k$ is the largest subscript such that these $k$ elements are distinct.
  - **iv)** $x_j \notin \{x_0, x_1, \dots, x_{j-1}\}$ implies $x_{j-1} = f(x_j)$, unless $x_j$ is the smallest element in a cycle of $f$.
  - **v)** $(f(0), f(1), \dots, f(m - 1))$ is a permutation of $(0, 1, \dots, m - 1)$ if and only if $(x_0, x_1, \dots, x_{m-1})$ represents the *inverse* of that permutation by the "unusual correspondence" of Section 1.3.3.
  - **vi)** $x_0 = x_1$ if and only if $(x_1, \dots, x_{m-1})$ represents an oriented tree by the construction of exercise 2.3.4.4–18, with $f(x)$ the parent of $x$.
