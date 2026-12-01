<!-- [Vol. 1 | Book Page 10 | PDF Page 26] -->

## 1.2. MATHEMATICAL PRELIMINARIES

IN THIS SECTION we shall investigate the mathematical notations that occur throughout *The Art of Computer Programming*, and we'll derive several basic formulas that will be used repeatedly. Even a reader not concerned with the more complex mathematical derivations should at least become familiar with the *meanings* of the various formulas, so as to be able to use the results of the derivations.

Mathematical notation is used for two main purposes in this book: to describe portions of an algorithm, and to analyze the performance characteristics of an algorithm. The notation used in descriptions of algorithms is quite simple, as explained in the previous section. When analyzing the performance of algorithms, we need to use other more specialized notations.

Most of the algorithms we will discuss are accompanied by mathematical calculations that determine the speed at which the algorithm may be expected to run. These calculations draw on nearly every branch of mathematics, and a separate book would be necessary to develop all of the mathematical concepts that are used in one place or another. However, the majority of the calculations can be carried out with a knowledge of college algebra, and the reader with a knowledge of elementary calculus will be able to understand nearly all of the mathematics that appears. Sometimes we will need to use deeper results of complex variable theory, group theory, number theory, probability theory, etc.; in such cases the topic will be explained in an elementary manner, if possible, or a reference to other sources of information will be given.

The mathematical techniques involved in the analysis of algorithms usually have a distinctive flavor. For example, we will quite often find ourselves working with finite summations of rational numbers, or with the solutions to recurrence relations. Such topics are traditionally given only a light treatment in mathematics courses, and so the following subsections are designed not only to give a thorough drilling in the use of the notations to be defined but also to illustrate in depth the types of calculations and techniques that will be most useful to us.

*Important note:* Although the following subsections provide a rather extensive training in the mathematical skills needed in connection with the study of computer algorithms, most readers will not see at first any very strong connections between this material and computer programming (except in Section 1.2.1). The reader may choose to read the following subsections carefully, with implicit faith in the author's assertion that the topics treated here are indeed very relevant; but it is probably preferable, for motivation, to *skim over this section lightly at first, and* (after seeing numerous applications of the techniques in future chapters) *return to it later for more intensive study*. If too much time is spent studying this material when first reading the book, a person might never get on to the computer programming topics! However, each reader should at least become familiar with the general contents of these subsections, and should try to solve a few of the exercises, even on first reading. Section 1.2.10 should receive particular attention, since it is the point of departure for most of the theoretical material

<!-- [Vol. 1 | Book Page 11 | PDF Page 27] -->

developed later. Section 1.3, which follows 1.2, abruptly leaves the realm of "pure mathematics" and enters into "pure computer programming."

An expansion and more leisurely presentation of much of the following material can be found in the book *Concrete Mathematics* by Graham, Knuth, and Patashnik, second edition (Reading, Mass.: Addison–Wesley, 1994). That book will be called simply *CMath* when we need to refer to it later.

---

### 1.2.1. Mathematical Induction

Let $P(n)$ be some statement about the integer $n$; for example, $P(n)$ might be "$n$ times $(n + 3)$ is an even number," or "if $n \ge 10$, then $2^n > n^3$." Suppose we want *to prove that $P(n)$ is true for all positive integers $n$*. An important way to do this is:

a) Give a proof that $P(1)$ is true.
b) Give a proof that "if all of $P(1), P(2), \dots, P(n)$ are true, then $P(n + 1)$ is also true"; this proof should be valid for any positive integer $n$.

As an example, consider the following series of equations, which many people have discovered independently since ancient times:

$$\begin{aligned}
1 &= 1^2, \\
1 + 3 &= 2^2, \\
1 + 3 + 5 &= 3^2, \\
1 + 3 + 5 + 7 &= 4^2, \\
1 + 3 + 5 + 7 + 9 &= 5^2.
\end{aligned} \tag{1}$$

We can formulate the general property as follows:

$$1 + 3 + \dots + (2n - 1) = n^2. \tag{2}$$

Let us, for the moment, call this equation $P(n)$; we wish to prove that $P(n)$ is true for all positive $n$. Following the procedure outlined above, we have:

a) "$P(1)$ is true, since $1 = 1^2$."
b) "If all of $P(1), \dots, P(n)$ are true, then, in particular, $P(n)$ is true, so Eq. $(2)$ holds; adding $2n + 1$ to both sides we obtain

$$1 + 3 + \dots + (2n - 1) + (2n + 1) = n^2 + 2n + 1 = (n + 1)^2,$$

which proves that $P(n + 1)$ is also true."

We can regard this method as an *algorithmic proof procedure*. In fact, the following algorithm produces a proof of $P(n)$ for any positive integer $n$, assuming that steps (a) and (b) above have been worked out:

**Algorithm I** (*Construct a proof*). Given a positive integer $n$, this algorithm will output a proof that $P(n)$ is true.

- **I1.** [Prove $P(1)$.] Set $k \leftarrow 1$, and, according to (a), output a proof of $P(1)$.

<!-- [Vol. 1 | Book Page 12 | PDF Page 28] -->

- **I2.** [$k = n$?] If $k = n$, terminate the algorithm; the required proof has been output.
- **I3.** [Prove $P(k + 1)$.] According to (b), output a proof that "If all of $P(1), \dots, P(k)$ are true, then $P(k + 1)$ is true." Also output "We have already proved $P(1), \dots, P(k)$; hence $P(k + 1)$ is true."
- **I4.** [Increase $k$.] Increase $k$ by $1$ and go to step I2. $\blacksquare$

![Fig. 2. Algorithm I: Mathematical induction.](../../assets/vol1/fig_01_02_algorithm_i.png)

Since this algorithm clearly presents a proof of $P(n)$, for any given $n$, the proof technique consisting of steps (a) and (b) is logically valid. It is called *proof by mathematical induction*.

The concept of mathematical induction should be distinguished from what is usually called inductive reasoning in science. A scientist takes specific observations and creates, by "induction," a general theory or hypothesis that accounts for these facts; for example, we might observe the five relations in $(1)$, above, and formulate $(2)$. In this sense, induction is no more than our best guess about the situation; mathematicians would call it an empirical result or a conjecture.

Another example will be helpful. Let $p(n)$ denote the number of *partitions* of $n$, that is, the number of different ways to write $n$ as a sum of positive integers, disregarding order. Since $5$ can be partitioned in exactly seven ways,

$$1 + 1 + 1 + 1 + 1 = 2 + 1 + 1 + 1 = 2 + 2 + 1 = 3 + 1 + 1 = 3 + 2 = 4 + 1 = 5,$$

we have $p(5) = 7$. In fact, it is easy to establish the first few values,

$$p(1) = 1, \quad p(2) = 2, \quad p(3) = 3, \quad p(4) = 5, \quad p(5) = 7.$$

At this point we might tentatively formulate, by induction, the hypothesis that the sequence $p(2), p(3), \dots$ runs through the *prime numbers*. To test this hypothesis, we proceed to calculate $p(6)$ and behold! $p(6) = 11$, confirming our conjecture.

[Unfortunately, $p(7)$ turns out to be $15$, spoiling everything, and we must try again. The numbers $p(n)$ are known to be quite complicated, although S. Ramanujan succeeded in guessing and proving many remarkable things about them. For further information, see G. H. Hardy, *Ramanujan* (London: Cambridge University Press, 1940), Chapters 6 and 8.]

Mathematical induction is quite different from induction in the sense just explained. It is not just guesswork, but a conclusive proof of a statement; indeed, it is a proof of infinitely many statements, one for each $n$. It has been called "induction" only because one must first decide somehow *what* is to be proved,

<!-- [Vol. 1 | Book Page 13 | PDF Page 29] -->

*before* one can apply the technique of mathematical induction. Henceforth in this book we shall use the word induction only when we wish to imply proof by mathematical induction.

There is a geometrical way to prove Eq. $(2)$. Figure 3 shows, for $n = 6$, $n^2$ cells broken into groups of $1 + 3 + \dots + (2n - 1)$ cells. However, in the final analysis, this picture can be regarded as a "proof" only if we show that the construction can be carried out for all $n$, and such a demonstration is essentially the same as a proof by induction.

![Fig. 3. The sum of odd numbers is a square.](../../assets/vol1/fig_01_03_sum_of_odd_numbers.png)

Our proof of Eq. $(2)$ used only a special case of (b); we merely showed that the truth of $P(n)$ implies the truth of $P(n + 1)$. This is an important simple case that arises frequently, but our next example illustrates the power of the method a little more. We define the *Fibonacci sequence* $F_0, F_1, F_2, \dots$ by the rule that $F_0 = 0$, $F_1 = 1$, and every further term is the sum of the preceding two. Thus the sequence begins $0, 1, 1, 2, 3, 5, 8, 13, \dots$; we will investigate it in detail in Section 1.2.8. We will now prove that if $\phi$ is the number $(1 + \sqrt{5})/2$ we have

$$F_n \le \phi^{n-1} \tag{3}$$

for all positive integers $n$. Call this formula $P(n)$.

If $n = 1$, then $F_1 = 1 = \phi^0 = \phi^{n-1}$, so step (a) has been done. For step (b) we notice first that $P(2)$ is also true, since $F_2 = 1 < 1.6 < \phi^1 = \phi^{2-1}$. Now, if all of $P(1), P(2), \dots, P(n)$ are true and $n > 1$, we know in particular that $P(n - 1)$ and $P(n)$ are true; so $F_{n-1} \le \phi^{n-2}$ and $F_n \le \phi^{n-1}$. Adding these inequalities, we get

$$F_{n+1} = F_{n-1} + F_n \le \phi^{n-2} + \phi^{n-1} = \phi^{n-2}(1 + \phi). \tag{4}$$

The important property of the number $\phi$, indeed the reason we chose this number for this problem in the first place, is that

$$1 + \phi = \phi^2. \tag{5}$$

Plugging $(5)$ into $(4)$ gives $F_{n+1} \le \phi^n$, which is $P(n + 1)$. So step (b) has been done, and $(3)$ has been proved by mathematical induction. Notice that we approached step (b) in two different ways here: We proved $P(n + 1)$ *directly* when $n = 1$, and we used an inductive method when $n > 1$. This was necessary, since when $n = 1$ our reference to $P(n - 1) = P(0)$ would not have been legitimate.

Mathematical induction can also be used to prove things about *algorithms*. Consider the following generalization of Euclid's algorithm.

**Algorithm E** (*Extended Euclid's algorithm*). Given two positive integers $m$ and $n$, we compute their greatest common divisor $d$ and two integers $a$ and $b$, such that $am + bn = d$.

- **E1.** [Initialize.] Set $a' \leftarrow b \leftarrow 1$, $a \leftarrow b' \leftarrow 0$, $c \leftarrow m$, $d \leftarrow n$.

<!-- [Vol. 1 | Book Page 14 | PDF Page 30] -->

- **E2.** [Divide.] Let $q$ and $r$ be the quotient and remainder, respectively, of $c$ divided by $d$. (We have $c = qd + r$ and $0 \le r < d$.)
- **E3.** [Remainder zero?] If $r = 0$, the algorithm terminates; we have in this case $am + bn = d$ as desired.
- **E4.** [Recycle.] Set $c \leftarrow d$, $d \leftarrow r$, $t \leftarrow a'$, $a' \leftarrow a$, $a \leftarrow t - qa$, $t \leftarrow b'$, $b' \leftarrow b$, $b \leftarrow t - qb$, and go back to E2. $\blacksquare$

If we suppress the variables $a$, $b$, $a'$, and $b'$ from this algorithm and use $m$ and $n$ for the auxiliary variables $c$ and $d$, we have our old algorithm, 1.1E. The new version does a little more, by determining the coefficients $a$ and $b$. Suppose that $m = 1769$ and $n = 551$; we have successively (after step E2):

$$\begin{array}{rrrrrrrr}
a' & a & b' & b & c & d & q & r \\[2pt]
1 & 0 & 0 & 1 & 1769 & 551 & 3 & 116 \\
0 & 1 & 1 & -3 & 551 & 116 & 4 & 87 \\
1 & -4 & -3 & 13 & 116 & 87 & 1 & 29 \\
-4 & 5 & 13 & -16 & 87 & 29 & 3 & 0
\end{array}$$

The answer is correct: $5 \times 1769 - 16 \times 551 = 8845 - 8816 = 29$, the greatest common divisor of $1769$ and $551$.

The problem is to *prove* that this algorithm works properly, for all $m$ and $n$. We can try to apply the method of mathematical induction by letting $P(n)$ be the statement "Algorithm E works for $n$ and all integers $m$." However, that approach doesn't work out so easily, and we need to prove some extra facts. After a little study, we find that something must be proved about $a$, $b$, $a'$, and $b'$, and the appropriate fact is that the equalities

$$a'm + b'n = c, \qquad am + bn = d \tag{6}$$

always hold whenever step E2 is executed. We may prove these equalities directly by observing that they are certainly true the first time we get to E2, and that step E4 does not change their validity. (See exercise 6.)

Now we are ready to show that Algorithm E is valid, by induction on $n$: If $m$ is a multiple of $n$, the algorithm obviously works properly, since we are done immediately at E3 the first time. This case always occurs when $n = 1$. The only case remaining is when $n > 1$ and $m$ is not a multiple of $n$. In such a case, the algorithm proceeds to set $c \leftarrow n$, $d \leftarrow r$ after the first execution, and since $r < n$, *we may assume by induction* that the final value of $d$ is the gcd of $n$ and $r$. By the argument given in Section 1.1, the pairs $\{m, n\}$ and $\{n, r\}$ have the same common divisors, and, in particular, they have the same greatest common divisor. Hence $d$ is the gcd of $m$ and $n$, and $am + bn = d$ by $(6)$.

The italicized phrase in the proof above illustrates the conventional language that is so often used in an inductive proof: When doing part (b) of the construction, rather than saying "We will now assume $P(1), P(2), \dots, P(n)$, and with this assumption we will prove $P(n + 1)$," we often say simply "We will now prove $P(n)$; *we may assume by induction* that $P(k)$ is true whenever $1 \le k < n$."

<!-- [Vol. 1 | Book Page 15 | PDF Page 31] -->

![Fig. 4. Flow chart for Algorithm E, labeled with assertions that prove the validity of the algorithm.](../../assets/vol1/fig_01_04_algorithm_e_assertions.png)

If we examine this argument very closely and change our viewpoint slightly, we can envision a general method applicable to proving the validity of *any* algorithm. The idea is to take a flow chart for some algorithm and to label each of the arrows with an assertion about the current state of affairs at the time the computation traverses that arrow. See Fig. 4, where the assertions have been labeled *A1*, *A2*, $\dots$, *A6*. (All of these assertions have the additional stipulation that the variables are integers; this stipulation has been omitted to save space.) *A1* gives the initial assumptions upon entry to the algorithm, and *A4* states what we hope to prove about the output values $a$, $b$, and $d$.

The general method consists of proving, for each box in the flow chart, that

$$\begin{aligned}
&\text{if any one of the assertions on the arrows leading into the box} \\
&\text{is true before the operation in that box is performed, then all of} \\
&\text{the assertions on the arrows leading away from the box are true} \\
&\text{after the operation.}
\end{aligned} \tag{7}$$

Thus, for example, we must prove that either *A2* or *A6* before E2 implies *A3* after E2. (In this case *A2* is a stronger statement than *A6*; that is, *A2* implies *A6*. So we need only prove that *A6* before E2 implies *A3* after. Notice that the condition $d > 0$ is necessary in *A6* just to prove that operation E2 even makes sense.) It is also necessary to show that *A3* and $r = 0$ implies *A4*; that *A3* and $r \ne 0$ implies *A5*; etc. Each of the required proofs is very straightforward.

*Once statement $(7)$ has been proved for each box, it follows that all assertions are true during any execution of the algorithm.* For we can now use induction

<!-- [Vol. 1 | Book Page 16 | PDF Page 32] -->

on the number of steps of the computation, in the sense of the number of arrows traversed in the flow chart. While traversing the first arrow, the one leading from "Start", the assertion *A1* is true since we always assume that our input values meet the specifications; so the assertion on the first arrow traversed is correct. If the assertion that labels the $n$th arrow is true, then by $(7)$ the assertion that labels the $(n + 1)$st arrow is also true.

Using this general method, the problem of proving that a given algorithm is valid evidently consists mostly of inventing the right assertions to put in the flow chart. Once this inductive leap has been made, it is pretty much routine to carry out the proofs that each assertion leading into a box logically implies each assertion leading out. In fact, it is pretty much routine to invent the assertions themselves, once a few of the difficult ones have been discovered; thus it is very simple in our example to write out essentially what *A2*, *A3*, and *A5* must be, if only *A1*, *A4*, and *A6* are given. In our example, assertion *A6* is the creative part of the proof; all the rest could, in principle, be supplied mechanically. Hence no attempt has been made to give detailed formal proofs of the algorithms that follow in this book, at the level of detail found in Fig. 4. It suffices to state the key inductive assertions. Those assertions either appear in the discussion following an algorithm or they are given as parenthetical remarks in the text of the algorithm itself.

This approach to proving the correctness of algorithms has another aspect that is even more important: *It mirrors the way we understand an algorithm.* Recall that in Section 1.1 the reader was cautioned not to expect to read an algorithm like part of a novel; one or two trials of the algorithm on some sample data were recommended. This was done expressly because an example run-through of the algorithm helps a person formulate the various assertions mentally. It is the contention of the author that we really understand why an algorithm is valid only when we reach the point that our minds have implicitly filled in all the assertions, as was done in Fig. 4. This point of view has important psychological consequences for the proper communication of algorithms from one person to another: It implies that the key assertions, those that cannot easily be derived by an automaton, should always be stated explicitly when an algorithm is being explained to someone else. When Algorithm E is being put forward, assertion *A6* should be mentioned too.

An alert reader will have noticed a gaping hole in our last proof of Algorithm E, however. We never showed that the algorithm terminates; all we have proved is that *if* it terminates, it gives the right answer!

(Notice, for example, that Algorithm E still makes sense if we allow its variables $m$, $n$, $c$, and $r$ to assume values of the form $u + v\sqrt{2}$, where $u$ and $v$ are integers. The variables $q$, $a$, $b$, $a'$, $b'$ are to remain integer-valued. If we start the algorithm with $m = 12 - 6\sqrt{2}$ and $n = 20 - 10\sqrt{2}$, say, it will compute a "greatest common divisor" $d = 4 - 2\sqrt{2}$ with $a = +2$, $b = -1$. Even under this extension of the assumptions, the proofs of assertions *A1* through *A6* remain valid; therefore all assertions are true throughout any execution of the algorithm. But if we start the procedure with $m = 1$ and $n = \sqrt{2}$, the computation never

<!-- [Vol. 1 | Book Page 17 | PDF Page 33] -->

terminates (see exercise 12). Hence a proof of assertions *A1* through *A6* does *not* logically prove that the algorithm is finite.)

Proofs of termination are usually handled separately. But exercise 13 shows that it *is* possible to extend the method above in many important cases so that a proof of termination is included as a by-product.

We have now twice proved the validity of Algorithm E. To be strictly logical, we should also try to prove that the first algorithm in this section, Algorithm I, is valid; in fact, we have used Algorithm I to establish the correctness of any proof by induction. If we attempt to *prove* that Algorithm I works properly, however, we are confronted with a dilemma — we can't really prove it without using induction again! The argument would be circular.

In the last analysis, *every* property of the integers must be proved using induction somewhere along the line, because if we get down to basic concepts, the integers are essentially *defined* by induction. Therefore we may take as axiomatic the idea that any positive integer $n$ either equals $1$ or can be reached by starting with $1$ and repetitively adding $1$; this suffices to prove that Algorithm I is valid. [For a rigorous study of fundamental concepts about the integers, see the article "On Mathematical Induction" by Leon Henkin, *AMM* **67** (1960), 323–338.]

The idea behind mathematical induction is thus intimately related to the concept of number. The first European to apply mathematical induction to rigorous proofs was the Italian scientist Francesco Maurolico, in 1575. Pierre de Fermat made further improvements, in the early 17th century; he called it the "method of infinite descent." The notion also appears clearly in the later writings of Blaise Pascal (1653). The phrase "mathematical induction" apparently was coined by A. De Morgan in the early nineteenth century. [See *AMM* **24** (1917), 199–207; **25** (1918), 197–201; *Arch. Hist. Exact Sci.* **9** (1972), 1–21.] Further discussion of mathematical induction can be found in G. Pólya's book *Induction and Analogy in Mathematics* (Princeton, N.J.: Princeton University Press, 1954), Chapter 7.

The formulation of algorithm-proving in terms of assertions and induction, as given above, is essentially due to R. W. Floyd. He pointed out that a semantic definition of each operation in a programming language can be formulated as a logical rule that tells exactly what assertions can be proved after the operation, based on what assertions are true beforehand [see "Assigning Meanings to Programs," *Proc. Symp. Appl. Math.*, Amer. Math. Soc., **19** (1967), 19–32]. Similar ideas were voiced independently by Peter Naur, *BIT* **6** (1966), 310–316, who called the assertions "general snapshots." An important refinement, the notion of "invariants," was introduced by C. A. R. Hoare; see, for example, *CACM* **14** (1971), 39–45. Later authors found it advantageous to reverse Floyd's direction, going from an assertion that should hold *after* an operation to the "weakest precondition" that must hold *before* the operation is done; such an approach makes it possible to discover new algorithms that are guaranteed to be correct, if we start from the specifications of the desired output and work backwards. [See E. W. Dijkstra, *CACM* **18** (1975), 453–457; *A Discipline of Programming* (Prentice–Hall, 1976).]

<!-- [Vol. 1 | Book Page 18 | PDF Page 34] -->

The concept of inductive assertions actually appeared in embryonic form in 1946, at the same time as flow charts were introduced by H. H. Goldstine and J. von Neumann. Their original flow charts included "assertion boxes" that are in close analogy with the assertions in Fig. 4. [See John von Neumann, *Collected Works* **5** (New York: Macmillan, 1963), 91–99. See also A. M. Turing's early comments about verification in *Report of a Conference on High Speed Automatic Calculating Machines* (Cambridge Univ., 1949), 67–68 and figures; reprinted with commentary by F. L. Morris and C. B. Jones in *Annals of the History of Computing* **6** (1984), 139–143.]

> *The understanding of the theory of a routine may be greatly aided by providing, at the time of construction one or two statements concerning the state of the machine at well chosen points. ...*
> *In the extreme form of the theoretical method a watertight mathematical proof is provided for the assertions.*
> *In the extreme form of the experimental method the routine is tried out on the machine with a variety of initial conditions and is pronounced fit if the assertions hold in each case.*
> *Both methods have their weaknesses.*
> — A. M. TURING, *Ferranti Mark I Programming Manual* (1950)

---

#### EXERCISES

**1.** $[05]$ Explain how to modify the idea of proof by mathematical induction, in case we want to prove some statement $P(n)$ for all *nonnegative* integers — that is, for $n = 0, 1, 2, \dots$ instead of for $n = 1, 2, 3, \dots$.

**► 2.** $[15]$ There must be something wrong with the following proof. What is it?
"**Theorem.** Let $a$ be any positive number. For all positive integers $n$ we have $a^{n-1} = 1$. *Proof.* If $n = 1$, $a^{n-1} = a^{1-1} = a^0 = 1$. And by induction, assuming that the theorem is true for $1, 2, \dots, n$, we have

$$a^{(n+1)-1} = a^n = \frac{a^{n-1} \times a^{n-1}}{a^{(n-1)-1}} = \frac{1 \times 1}{1} = 1;$$

so the theorem is true for $n + 1$ as well."

**3.** $[18]$ The following proof by induction seems correct, but for some reason the equation for $n = 6$ gives $\frac{1}{2} + \frac{1}{6} + \frac{1}{12} + \frac{1}{20} + \frac{1}{30} = \frac{5}{6}$ on the left-hand side, and $\frac{3}{2} - \frac{1}{6} = \frac{4}{3}$ on the right-hand side. Can you find a mistake? "**Theorem.**

$$\frac{1}{1 \times 2} + \frac{1}{2 \times 3} + \dots + \frac{1}{(n - 1) \times n} = \frac{3}{2} - \frac{1}{n}.$$

*Proof.* We use induction on $n$. For $n = 1$, clearly $3/2 - 1/n = 1/(1 \times 2)$; and, assuming that the theorem is true for $n$,

$$\begin{aligned}
\frac{1}{1 \times 2} + \dots + \frac{1}{(n - 1) \times n} + \frac{1}{n \times (n + 1)} \\
&= \frac{3}{2} - \frac{1}{n} + \frac{1}{n(n + 1)} = \frac{3}{2} - \frac{1}{n} + \left(\frac{1}{n} - \frac{1}{n + 1}\right) = \frac{3}{2} - \frac{1}{n + 1}.\text{"}
\end{aligned}$$

**4.** $[20]$ Prove that, in addition to Eq. $(3)$, Fibonacci numbers satisfy $F_n \ge \phi^{n-2}$.

<!-- [Vol. 1 | Book Page 19 | PDF Page 35] -->

**5.** $[21]$ A *prime number* is an integer $> 1$ that has no exact divisors other than $1$ and itself. Using this definition and mathematical induction, prove that every integer $> 1$ may be written as a product of one or more prime numbers.

**6.** $[20]$ Prove that if Eqs. $(6)$ hold before step E4 is performed, they hold afterwards also.

**7.** $[23]$ Formulate and prove by induction a rule for the sums $1^2$, $2^2 - 1^2$, $3^2 - 2^2 + 1^2$, $4^2 - 3^2 + 2^2 - 1^2$, $5^2 - 4^2 + 3^2 - 2^2 + 1^2$, etc.

**► 8.** $[25]$ (a) Prove the following theorem of Nicomachus (A.D. c. 100) by induction: $1^3 = 1$, $2^3 = 3 + 5$, $3^3 = 7 + 9 + 11$, $4^3 = 13 + 15 + 17 + 19$, etc. (b) Use this result to prove the remarkable formula $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

[*Note:* An attractive geometric interpretation of this formula, suggested to the author by R. W. Floyd, is shown in Fig. 5. The idea is related to Nicomachus's theorem and Fig. 3. Other "look-see" proofs can be found in books by Martin Gardner, *Knotted Doughnuts* (New York: Freeman, 1986), Chapter 16; J. H. Conway and R. K. Guy, *The Book of Numbers* (New York: Copernicus, 1996), Chapter 2.]

![Fig. 5. Geometric version of exercise 8(b).](../../assets/vol1/fig_01_05_geometric_nicomachus.png)

**9.** $[20]$ Prove by induction that if $0 < a < 1$, then $(1 - a)^n \ge 1 - na$.

**10.** $[M22]$ Prove by induction that if $n \ge 10$, then $2^n > n^3$.

**11.** $[M30]$ Find and prove a simple formula for the sum

$$\frac{1^3}{1^4 + 4} - \frac{3^3}{3^4 + 4} + \frac{5^3}{5^4 + 4} - \dots + \frac{(-1)^n (2n + 1)^3}{(2n + 1)^4 + 4}.$$

**12.** $[M25]$ Show how Algorithm E can be generalized as stated in the text so that it will accept input values of the form $u + v\sqrt{2}$, where $u$ and $v$ are integers, and the computations can still be done in an elementary way (that is, without using the infinite decimal expansion of $\sqrt{2}$). Prove that the computation will not terminate, however, if $m = 1$ and $n = \sqrt{2}$.

**► 13.** $[M23]$ Extend Algorithm E by adding a new variable $T$ and adding the operation "$T \leftarrow T + 1$" at the beginning of each step. (Thus, $T$ is like a clock, counting the number of steps executed.) Assume that $T$ is initially zero, so that assertion *A1* in Fig. 4 becomes "$m > 0$, $n = 0$, $T = 0$." The additional condition "$T = 1$" should similarly be appended to *A2*. Show how to append additional conditions to the assertions in such a way that any one of *A1*, *A2*, $\dots$, *A6* implies $T \le 3n$, and such that the inductive proof can still be carried out. (Hence the computation must terminate in at most $3n$ steps.)

<!-- [Vol. 1 | Book Page 20 | PDF Page 36] -->

**14.** $[50]$ (R. W. Floyd.) Prepare a computer program that accepts, as input, programs in some programming language together with optional assertions, and that attempts to fill in the remaining assertions necessary to make a proof that the computer program is valid. (For example, strive to get a program that is able to prove the validity of Algorithm E, given only assertions *A1*, *A4*, and *A6*. See the papers by R. W. Floyd and J. C. King in the IFIP Congress proceedings, 1971, for further discussion.)

**► 15.** $[HM28]$ (*Generalized induction.*) The text shows how to prove statements $P(n)$ that depend on a single integer $n$, but it does not describe how to prove statements $P(m, n)$ depending on two integers. In these circumstances a proof is often given by some sort of "double induction," which frequently seems confusing. Actually, there is an important principle more general than simple induction that applies not only to this case but also to situations in which statements are to be proved about uncountable sets — for example, $P(x)$ for all real $x$. This general principle is called *well-ordering*.

Let "$\prec$" be a relation on a set $S$, satisfying the following properties:

i) Given $x$, $y$, and $z$ in $S$, if $x \prec y$ and $y \prec z$, then $x \prec z$.
ii) Given $x$ and $y$ in $S$, exactly one of the following three possibilities is true: $x \prec y$, $x = y$, or $y \prec x$.
iii) If $A$ is any nonempty subset of $S$, there is an element $x$ in $A$ with $x \preceq y$ (that is, $x \prec y$ or $x = y$) for all $y$ in $A$.

This relation is said to be a well-ordering of $S$. For example, it is clear that the positive integers are well-ordered by the ordinary "less than" relation, $<$.

a) Show that the set of *all* integers is not well-ordered by $<$.
b) Define a well-ordering relation on the set of all integers.
c) Is the set of all nonnegative real numbers well-ordered by $<$?
d) (*Lexicographic order.*) Let $S$ be well-ordered by $\prec$, and for $n > 0$ let $T_n$ be the set of all $n$-tuples $(x_1, x_2, \dots, x_n)$ of elements $x_j$ in $S$. Define $(x_1, x_2, \dots, x_n) \prec (y_1, y_2, \dots, y_n)$, if there is some $k$, $1 \le k \le n$, such that $x_j = y_j$ for $1 \le j < k$, but $x_k \prec y_k$ in $S$. Is $\prec$ a well-ordering of $T_n$?
e) Continuing part (d), let $T = \bigcup_{n \ge 1} T_n$; define $(x_1, x_2, \dots, x_m) \prec (y_1, y_2, \dots, y_n)$ if $x_j = y_j$ for $1 \le j < k$ and $x_k \prec y_k$, for some $k \le \min(m, n)$, or if $m < n$ and $x_j = y_j$ for $1 \le j \le m$. Is $\prec$ a well-ordering of $T$?
f) Show that $\prec$ is a well-ordering of $S$ if and only if it satisfies (i) and (ii) above and there is no infinite sequence $x_1, x_2, x_3, \dots$ with $x_{j+1} \prec x_j$ for all $j \ge 1$.
g) Let $S$ be well-ordered by $\prec$, and let $P(x)$ be a statement about the element $x$ of $S$. Show that if $P(x)$ can be proved under the assumption that $P(y)$ is true for all $y \prec x$, then $P(x)$ is true for *all* $x$ in $S$.

[*Notes:* Part (g) is the generalization of simple induction that was promised; in the case $S = \text{positive integers}$, it is just the simple case of mathematical induction treated in the text. In that case we are asked to prove that $P(1)$ is true if $P(y)$ is true for all positive integers $y < 1$; this is the same as saying we should prove $P(1)$, since $P(y)$ certainly is (vacuously) true for all such $y$. Consequently, one finds that in many situations $P(1)$ need not be proved using a special argument.

Part (d), in connection with part (g), gives us a powerful method of $n$-tuple induction for proving statements $P(m_1, \dots, m_n)$ about $n$ positive integers $m_1, \dots, m_n$.

Part (f) has further application to computer algorithms: If we can map each state $x$ of a computation into an element $f(x)$ belonging to a well-ordered set $S$, in such a way that every step of the computation takes a state $x$ into a state $y$ with $f(y) \prec f(x)$, then the algorithm must terminate. This principle generalizes the argument about strictly decreasing values of $n$, by which we proved the termination of Algorithm 1.1E.]
