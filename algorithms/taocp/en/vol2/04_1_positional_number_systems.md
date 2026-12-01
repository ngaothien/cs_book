<!-- [Vol. 2 | Book Page 194 | PDF Page 206] -->

# CHAPTER FOUR — ARITHMETIC

> *Seeing there is nothing (right well beloued Students in the Mathematickes) that is so troublesome to Mathematicall practise, nor that doth more molest and hinder Calculators, then the Multiplications, Diuisions, square and cubical Extractions of great numbers, which besides the tedious expence of time, are for the most part subiect to many slippery errors. I began therefore to consider in my minde, by what certaine and ready Art I might remoue those hindrances.*
> — JOHN NEPAIR [NAPIER] (1616)

> *I do hate sums. There is no greater mistake than to call arithmetic an exact science. There are . . . hidden laws of Number which it requires a mind like mine to perceive. For instance, if you add a sum from the bottom up, and then again from the top down, the result is always different.*
> — M. P. LA TOUCHE (1878)

> *I cannot conceive that anybody will require multiplications at the rate of 40,000, or even 4,000 per hour; such a revolutionary change as the octonary scale should not be imposed upon mankind in general for the sake of a few individuals.*
> — F. H. WALES (1936)

> *Most numerical analysts have no interest in arithmetic.*
> — B. PARLETT (1979)

THE CHIEF PURPOSE of this chapter is to make a careful study of the four basic processes of arithmetic: addition, subtraction, multiplication, and division. Many people regard arithmetic as a trivial thing that children learn and computers do, but we will see that arithmetic is a fascinating topic with many interesting facets. It is important to make a thorough study of efficient methods for calculating with numbers, since arithmetic underlies so many computer applications.

Arithmetic is, in fact, a lively subject that has played an important part in the history of the world, and it still is undergoing rapid development. In this chapter, we shall analyze algorithms for doing arithmetic operations on many types of quantities, such as "floating point" numbers, extremely large numbers, fractions (rational numbers), polynomials, and power series; and we will also discuss related topics such as radix conversion, factoring of numbers, and the evaluation of polynomials.

<!-- [Vol. 2 | Book Page 195 | PDF Page 207] -->

## 4.1. POSITIONAL NUMBER SYSTEMS

THE WAY WE DO ARITHMETIC is intimately related to the way we represent the numbers we deal with, so it is appropriate to begin our study of the subject with a discussion of the principal means for representing numbers.

Positional notation using base $b$ (or *radix* $b$) is defined by the rule

$$(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_b = \dots + a_3 b^3 + a_2 b^2 + a_1 b^1 + a_0 + a_{-1} b^{-1} + a_{-2} b^{-2} + \dots; \tag{1}$$

for example, $(520.3)_6 = 5 \cdot 6^2 + 2 \cdot 6^1 + 0 + 3 \cdot 6^{-1} = 192\frac{1}{2}$. Our conventional decimal number system is, of course, the special case when $b$ is ten, and when the $a$'s are chosen from the "decimal digits" $0, 1, 2, 3, 4, 5, 6, 7, 8, 9$; in this case the subscript $b$ in (1) may be omitted.

The simplest generalizations of the decimal number system are obtained when we take $b$ to be an integer greater than $1$ and when we require the $a$'s to be integers in the range $0 \le a_k < b$. This gives us the standard binary ($b = 2$), ternary ($b = 3$), quaternary ($b = 4$), quinary ($b = 5$), $\dots$ number systems. In general, we could take $b$ to be any nonzero number, and we could choose the $a$'s from any specified set of numbers; this leads to some interesting situations, as we shall see.

The dot that appears between $a_0$ and $a_{-1}$ in (1) is called the *radix point*. (When $b = 10$, it is also called the decimal point, and when $b = 2$, it is sometimes called the binary point, etc.) Continental Europeans often use a comma instead of a dot to denote the radix point; the English formerly used a raised dot.

The $a$'s in (1) are called the *digits* of the representation. A digit $a_k$ for large $k$ is often said to be "more significant" than the digits $a_k$ for small $k$; accordingly, the leftmost or "leading" digit is referred to as the *most significant digit* and the rightmost or "trailing" digit is referred to as the *least significant digit*. In the standard binary system the binary digits are often called *bits*; in the standard hexadecimal system (radix sixteen) the hexadecimal digits zero through fifteen are usually denoted by

$$\text{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F.}$$

The historical development of number representations is a fascinating story, since it parallels the development of civilization itself. We would be going far afield if we were to examine this history in minute detail, but it will be instructive to look at its main features here.

The earliest forms of number representations, still found in primitive cultures, are generally based on groups of fingers, piles of stones, etc., usually with special conventions about replacing a larger pile or group of, say, five or ten objects by one object of a special kind or in a special place. Such systems lead naturally to the earliest ways of representing numbers in written form, as in the systems of Babylonian, Egyptian, Greek, Chinese, and Roman numerals; but such notations are comparatively inconvenient for performing arithmetic operations except in the simplest cases.

<!-- [Vol. 2 | Book Page 196 | PDF Page 208] -->

During the twentieth century, historians of mathematics have made extensive studies of early cuneiform tablets found by archæologists in the Middle East. These studies show that the Babylonian people actually had two distinct systems of number representation: The numbers used in everyday business transactions were written in a notation based on grouping by tens, hundreds, etc.; this notation was inherited from earlier Mesopotamian civilizations, and large numbers were seldom required. When more difficult mathematical problems were considered, however, Babylonian mathematicians made extensive use of a sexagesimal (radix sixty) positional notation that was highly developed at least as early as 1750 B.C. This notation was unique in that it was actually a *floating point* form of representation with exponents omitted; the proper scale factor or power of sixty was to be supplied by the context, so that, for example, the numbers $2$, $120$, $7200$, and $\frac{1}{30}$ were all written in an identical manner. The notation was especially convenient for multiplication and division, using auxiliary tables, since radix-point alignment had no effect on the answer. As examples of this Babylonian notation, consider the following excerpts from early tables: The square of $30$ is $15$ (which may also be read, "The square of $\frac{1}{2}$ is $\frac{1}{4}$"); the reciprocal of $81 = (1\;\;21)_{60}$ is $(44\;\;26\;\;40)_{60}$; and the square of the latter is $(32\;\;55\;\;18\;\;31\;\;6\;\;40)_{60}$. The Babylonians had a symbol for zero, but because of their "floating point" philosophy, it was used only within numbers, not at the right end to denote a scale factor. For the interesting story of early Babylonian mathematics, see O. Neugebauer, *The Exact Sciences in Antiquity* (Princeton, N. J.: Princeton University Press, 1952), and B. L. van der Waerden, *Science Awakening*, translated by A. Dresden (Groningen: P. Noordhoff, 1954); see also D. E. Knuth, *CACM* **15** (1972), 671–677; **19** (1976), 108.

Fixed point positional notation was apparently first conceived by the Maya Indians in central America some 2000 years ago; their radix-20 system was highly developed, especially in connection with astronomical records and calendar dates. They began to use a written sign for zero about A.D. 200. But the Spanish conquerors destroyed nearly all of the Maya books on history and science, so we have comparatively little knowledge about the degree of sophistication that native Americans had reached in arithmetic. Special-purpose multiplication tables have been found, but no examples of division are known. [See J. Eric S. Thompson, *Contributions to Amer. Anthropology and History* **7** (Carnegie Inst. of Washington, 1942), 37–62; J. Justeson, "Ancient Mesoamerican computing practices," *History of Science* **3** (Rome: Istituto della Enciclopedia Italiana), to appear.]

Several centuries before Christ, the Greek people employed an early form of the abacus to do their arithmetical calculations, using sand and/or pebbles on a board that had rows or columns corresponding in a natural way to our decimal system. It is perhaps surprising to us that the same positional notation was never adapted to written forms of numbers, since we are so accustomed to decimal reckoning with pencil and paper; but the greater ease of calculating by abacus (since handwriting was not a common skill, and since abacus users need not memorize addition and multiplication tables) probably made the Greeks feel it would be silly even to suggest that computing could be done better on "scratch

<!-- [Vol. 2 | Book Page 197 | PDF Page 209] -->

paper." At the same time Greek astronomers did make use of a sexagesimal positional notation for fractions, which they had learned from the Babylonians.

Our decimal notation, which differs from the more ancient forms primarily because of its fixed radix point, together with its symbol for zero to mark an empty position, was developed first in India within the Hindu culture. The exact date when this notation first appeared is quite uncertain; about A.D. 600 seems to be a good guess. Hindu science was highly developed at that time, particularly in astronomy. The earliest known Hindu manuscripts that show decimal notation have numbers written backwards (with the most significant digit at the right), but soon it became standard to put the most significant digit at the left.

The Hindu principles of decimal arithmetic were brought to Persia about A.D. 750, as several important works were translated into Arabic; a picturesque account of this development is given in a Hebrew document by Abraham Ibn Ezra, which has been translated into English in *AMM* **25** (1918), 99–108. Not long after this, al-Khwārizmī wrote his Arabic textbook on the subject. (As noted in Chapter 1, our word "algorithm" comes from al-Khwārizmī's name.) His work was translated into Latin and was a strong influence on Leonardo Pisano (Fibonacci), whose book on arithmetic (A.D. 1202) played a major role in the spreading of Hindu-Arabic numerals into Europe. It is interesting to note that the left-to-right order of writing numbers was unchanged during these two transitions, although Arabic is written from right to left while Hindu and Latin scholars generally wrote from left to right. A detailed account of the subsequent propagation of decimal numeration and arithmetic into all parts of Europe during the period 1200–1600 has been given by David Eugene Smith in his *History of Mathematics* **1** (Boston: Ginn and Co., 1923), Chapters 6 and 8.

Decimal notation was applied at first only to integer numbers, not to fractions. Arabic astronomers, who required fractions in their star charts and other tables, continued to use the notation of Ptolemy (the famous Greek astronomer), a notation based on sexagesimal fractions. This system still survives today in our trigonometric units of degrees, minutes, and seconds, and also in our units of time, as a remnant of the original Babylonian sexagesimal notation. Early European mathematicians also used sexagesimal fractions when dealing with noninteger numbers; for example, Fibonacci gave the value

$$1^\circ\; 22'\; 7''\; 42'''\; 33^{\text{IV}}\; 4^{\text{V}}\; 40^{\text{VI}}$$

as an approximation to the root of the equation $x^3 + 2x^2 + 10x = 20$. (The correct answer is $1^\circ\; 22'\; 7''\; 42'''\; 33^{\text{IV}}\; 4^{\text{V}}\; 38^{\text{VI}}\; 30^{\text{VII}}\; 50^{\text{VIII}}\; 15^{\text{IX}}\; 43^{\text{X}}\dots$.)

The use of decimal notation also for tenths, hundredths, etc., in a similar way seems to be a comparatively minor change; but, of course, it is hard to break with tradition, and sexagesimal fractions have an advantage over decimal fractions because numbers such as $\frac{1}{3}$ can be expressed exactly, in a simple way.

Chinese mathematicians—who never used sexagesimals—were apparently the first people to work with the equivalent of decimal fractions, although their numeral system (lacking zero) was not originally a positional number system in the strict sense. Chinese units of weights and measures were decimal, so that

<!-- [Vol. 2 | Book Page 198 | PDF Page 210] -->

Tsu Ch'ung-Chih (who died in A.D. 501) was able to express an approximation to $\pi$ in the following form:

$$\text{3 chang, 1 ch'in, 4 ts'un, 1 fen, 5 li, 9 hao, 2 miao, 7 hu.}$$

Here chang, $\dots$, hu are units of length; 1 hu (the diameter of a silk thread) equals $1/10$ miao, etc. The use of such decimal-like fractions was fairly widespread in China after about 1250.

An embryonic form of truly positional decimal fractions appeared in a 10th-century arithmetic text, written in Damascus by an obscure mathematician named al-Uqlīdisī ("the Euclidean"). He occasionally marked the place of a decimal point, for example in connection with a problem about compound interest, the computation of 135 times $(1.1)^n$ for $1 \le n \le 5$. [See A. S. Saidan, *The Arithmetic of al-Uqlīdisī* (Dordrecht: D. Reidel, 1975), 110, 114, 343, 355, 481–485.] But he did not develop the idea very fully, and his trick was soon forgotten. Al-Samaw'al of Baghdad and Baku, writing in 1172, understood that $\sqrt{10} = 3.162277\dots$, but he had no convenient way to write such approximations down. Several centuries passed before decimal fractions were reinvented by a Persian mathematician, al-Kāshī, who died in 1429. Al-Kāshī was a highly skillful calculator, who gave the value of $2\pi$ as follows, correct to 16 decimal places:

$$\begin{array}{|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|}
\hline
\multicolumn{2}{|c|}{\text{integer}} & \multicolumn{16}{c|}{\text{fractions}} \\
\hline
0 & 6 & 2 & 8 & 3 & 1 & 8 & 5 & 3 & 0 & 7 & 1 & 7 & 9 & 5 & 8 & 6 & 5 \\
\hline
\end{array}$$

This was by far the best approximation to $\pi$ known until Ludolph van Ceulen laboriously calculated 35 decimal places during the period 1596–1610.

The earliest known example of decimal fractions in Europe occurs in a 15th-century text where, for example, $153.5$ is multiplied by $16.25$ to get $2494.375$; this was referred to as a "Turkish method." In 1525, Christof Rudolff of Germany discovered decimal fractions for himself; but like al-Uqlīdisī, his work seems to have had little influence. François Viète suggested the idea again in 1579. Finally, an arithmetic text by Simon Stevin of Belgium, who independently hit on the idea of decimal fractions in 1585, became popular. Stevin's work, and the discovery of logarithms soon afterwards, made decimal fractions commonplace in Europe during the 17th century. [See D. E. Smith, *History of Mathematics* **2** (Boston: Ginn and Co., 1925), 228–247, and V. J. Katz, *A History of Mathematics* (New York: HarperCollins, 1993), for further remarks and references.]

The binary system of notation has its own interesting history. Many primitive tribes in existence today are known to use a binary or "pair" system of counting (making groups of two instead of five or ten), but they do not count in a true radix-2 system, since they do not treat powers of 2 in a special manner. See *The Diffusion of Counting Practices* by Abraham Seidenberg, *Univ. of Calif. Publ. in Math.* **3** (1960), 215–300, for interesting details about primitive number systems. Another "primitive" example of an essentially binary system is the conventional musical notation for expressing rhythms and durations of time.

Nondecimal number systems were discussed in Europe during the seventeenth century. For many years astronomers had occasionally used sexagesimal

<!-- [Vol. 2 | Book Page 199 | PDF Page 211] -->

arithmetic both for the integer and the fractional parts of numbers, primarily when performing multiplication [see John Wallis, *Treatise of Algebra* (Oxford: 1685), 18–22, 30]. The fact that *any* integer greater than 1 could serve as radix was apparently first stated in print by Blaise Pascal in *De Numeris Multiplicibus*, which was written about 1658 [see Pascal's *Œuvres Complètes* (Paris: Éditions de Seuil, 1963), 84–89]. Pascal wrote, "Denaria enim ex instituto hominum, non ex necessitate naturæ ut vulgus arbitratur, et sane satis inepte, posita est"; i.e., "The decimal system has been established, somewhat foolishly to be sure, according to man's custom, not from a natural necessity as most people would think." He stated that the duodecimal (radix twelve) system would be a welcome change, and he gave a rule for testing a duodecimal number for divisibility by nine. Erhard Weigel tried to drum up enthusiasm for the quaternary (radix four) system in a series of publications beginning in 1673. A detailed discussion of radix-twelve arithmetic was given by Joshua Jordaine, *Duodecimal Arithmetick* (London, 1687).

Although decimal notation was almost exclusively used for arithmetic during that era, other systems of weights and measures were rarely if ever based on multiples of 10, and business transactions required a good deal of skill in adding quantities such as pounds, shillings, and pence. For centuries merchants had therefore learned to compute sums and differences of quantities expressed in peculiar units of currency, weights, and measures; thus they were doing arithmetic in nondecimal number systems. The common units of liquid measure in England, dating from the 13th century or earlier, are particularly noteworthy:

$$\begin{aligned}
2\text{ gills} &= 1\text{ chopin} \\
2\text{ chopins} &= 1\text{ pint} \\
2\text{ pints} &= 1\text{ quart} \\
2\text{ quarts} &= 1\text{ pottle} \\
2\text{ pottles} &= 1\text{ gallon} \\
2\text{ gallons} &= 1\text{ peck} \\
2\text{ pecks} &= 1\text{ demibushel}
\end{aligned}
\qquad\qquad
\begin{aligned}
2\text{ demibushels} &= 1\text{ bushel or firkin} \\
2\text{ firkins} &= 1\text{ kilderkin} \\
2\text{ kilderkins} &= 1\text{ barrel} \\
2\text{ barrels} &= 1\text{ hogshead} \\
2\text{ hogsheads} &= 1\text{ pipe} \\
2\text{ pipes} &= 1\text{ tun}
\end{aligned}$$

Quantities of liquid expressed in gallons, pottles, quarts, pints, etc. were essentially written in binary notation. Perhaps the true inventors of binary arithmetic were British wine merchants!

The first known appearance of pure binary notation was about 1605 in some unpublished manuscripts of Thomas Harriot (1560–1621). Harriot was a creative man who first became famous by coming to America as a representative of Sir Walter Raleigh. He invented (among other things) a notation like that now used for "less than" and "greater than" relations; but for some reason he chose not to publish many of his discoveries. Excerpts from his notes on binary arithmetic have been reproduced by John W. Shirley, *Amer. J. Physics* **19** (1951), 452–454; Harriot's discovery of binary notation was first cited by Frank Morley in *The Scientific Monthly* **14** (1922), 60–66.

The first published treatment of the binary system appeared in the work of a prominent Cistercian bishop, Juan de Caramuel Lobkowitz, *Mathesis Biceps* **1**

<!-- [Vol. 2 | Book Page 200 | PDF Page 212] -->

(Campaniæ: 1670), 45–48. Caramuel discussed the representation of numbers in radices 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, and 60 at some length, but gave no examples of arithmetic operations in nondecimal systems except in the sexagesimal case.

Ultimately, an article by G. W. Leibniz [*Mémoires de l'Académie Royale des Sciences* (Paris: 1703), 110–116], which illustrated binary addition, subtraction, multiplication, and division, really brought binary notation into the limelight, and his article is usually referred to as the birth of radix-2 arithmetic. Leibniz later referred to the binary system quite frequently. He did not recommend it for practical calculations, but he stressed its importance in number-theoretical investigations, since patterns in number sequences are often more apparent in binary notation than they are in decimal; he also saw a mystical significance in the fact that everything is expressible in terms of zero and one. Leibniz's unpublished manuscripts show that he had been interested in binary notation as early as 1679, when he referred to it as a "bimal" system (analogous to "decimal").

A careful study of Leibniz's early work with binary numbers has been made by Hans J. Zacher, *Die Hauptschriften zur Dyadik von G. W. Leibniz* (Frankfurt am Main: Klostermann, 1973). Zacher points out that Leibniz was familiar with John Napier's so-called "local arithmetic," a way for calculating with stones that amounts to using a radix-2 abacus. [Napier had published the idea of local arithmetic as an appendix to his little book *Rhabdologia* in 1617; it may be called the world's first "binary computer," and it is surely the world's cheapest, although Napier felt that it was more amusing than practical. See Martin Gardner's discussion in *Knotted Doughnuts and Other Mathematical Entertainments* (New York: Freeman, 1986), Chapter 8.]

It is interesting to note that the important concept of negative powers to the right of the radix point was not yet well understood at that time. Leibniz asked James Bernoulli to calculate $\pi$ in the binary system, and Bernoulli "solved" the problem by taking a 35-digit approximation to $\pi$, multiplying it by $10^{35}$, and then expressing this integer in the binary system as his answer. On a smaller scale this would be like saying that $\pi \approx 3.14$, and $(314)_{10} = (100111010)_2$; hence $\pi$ in binary is $100111010$! [See Leibniz, *Math. Schriften*, edited by K. Gehrhardt, **3** (Halle: 1855), 97; two of the 118 bits in the answer are incorrect, due to computational errors.] The motive for Bernoulli's calculation was apparently to see whether any simple pattern could be observed in this representation of $\pi$.

Charles XII of Sweden, whose talent for mathematics perhaps exceeded that of all other kings in the history of the world, hit on the idea of radix-8 arithmetic about 1717. This was probably his own invention, although he had met Leibniz briefly in 1707. Charles felt that radix 8 or 64 would be more convenient for calculation than the decimal system, and he considered introducing octal arithmetic into Sweden; but he died in battle before decreeing such a change. [See *The Works of Voltaire* **21** (Paris: E. R. DuMont, 1901), 49; E. Swedenborg, *Gentleman's Magazine* **24** (1754), 423–424.]

Octal notation was proposed also in colonial America before 1750, by the Rev. Hugh Jones, professor at the College of William and Mary [see *Gentleman's Magazine* **15** (1745), 377–379; H. R. Phalen, *AMM* **56** (1949), 461–465].

<!-- [Vol. 2 | Book Page 201 | PDF Page 213] -->

More than a century later, a prominent Swedish-American civil engineer named John W. Nystrom decided to carry Charles XII's plans a step further, by devising a complete system of numeration, weights, and measures based on radix-16 arithmetic. He wrote, "I am not afraid, or do not hesitate, to advocate a binary system of arithmetic and metrology. I know I have nature on my side; if I do not succeed to impress upon you its utility and great importance to mankind, it will reflect that much less credit upon our generation, upon our scientific men and philosophers." Nystrom devised special means for pronouncing hexadecimal numbers; for example, $(\text{C0160})_{16}$ was to be read "vybong, bysanton." His entire system was called the Tonal System, and it is described in *J. Franklin Inst.* **46** (1863), 263–275, 337–348, 402–407. A similar system, but using radix 8, was worked out by Alfred B. Taylor [*Proc. Amer. Pharmaceutical Assoc.* **8** (1859), 115–216; *Proc. Amer. Philosophical Soc.* **24** (1887), 296–366]. Increased use of the French (metric) system of weights and measures prompted extensive debate about the merits of decimal arithmetic during that era; indeed, octal arithmetic was even being proposed in France [J. D. Colenne, *Le Système Octaval* (Paris: 1845); Aimé Mariage, *Numération par Huit* (Paris: Le Nonnant, 1857)].

The binary system was well known as a curiosity ever since Leibniz's time, and about 20 early references to it have been compiled by R. C. Archibald [*AMM* **25** (1918), 139–142]. It was applied chiefly to the calculation of powers, as explained in Section 4.6.3, and to the analysis of certain games and puzzles. Giuseppe Peano [*Atti della R. Accademia delle Scienze di Torino* **34** (1898), 47–55] used binary notation as the basis of a "logical" character set of 256 symbols. Joseph Bowden [*Special Topics in Theoretical Arithmetic* (Garden City: 1936), 49] gave his own system of nomenclature for hexadecimal numbers.

The book *History of Binary and Other Nondecimal Numeration* by Anton Glaser (Los Angeles: Tomash, 1981) contains an informative and nearly complete discussion of the development of binary notation, including English translations of many of the works cited above [see *Historia Math.* **10** (1983), 236–243].

Much of the recent history of number systems is connected with the development of calculating machines. Charles Babbage's notebooks for 1838 show that he considered using nondecimal numbers in his Analytical Engine [see M. V. Wilkes, *Historia Math.* **4** (1977), 421]. Increased interest in mechanical devices for arithmetic, especially for multiplication, led several people in the 1930s to consider the binary system for this purpose. A particularly delightful account of such activity appears in the article "Binary Calculation" by E. William Phillips [*Journal of the Institute of Actuaries* **67** (1936), 187–221] together with a record of the discussion that followed a lecture he gave on the subject. Phillips began by saying, "The ultimate aim [of this paper] is to persuade the whole civilized world to abandon decimal numeration and to use octonal [that is, radix 8] numeration in its place."

Modern readers of Phillips's article will perhaps be surprised to discover that a radix-8 number system was properly referred to as "octonary" or "octonal," according to all dictionaries of the English language at that time, just as the radix-10 number system is properly called either "denary" or "decimal"; the

<!-- [Vol. 2 | Book Page 202 | PDF Page 214] -->

word "octal" did not appear in English language dictionaries until 1961, and it apparently originated as a term for the base of a certain class of vacuum tubes. The word "hexadecimal," which has crept into our language even more recently, is a mixture of Greek and Latin stems; more proper terms would be "senidenary" or "sedecimal" or even "sexadecimal," but the latter is perhaps too risqué for computer programmers.

The comment by Mr. Wales that is quoted at the beginning of this chapter has been taken from the discussion printed with Phillips's paper. Another man who attended the same lecture objected to the octal system for business purposes: "5% becomes $3.\dot{1}46\dot{3}$ per 64, which sounds rather horrible."

Phillips got the inspiration for his proposals from an electronic circuit that was capable of counting in binary [C. E. Wynn-Williams, *Proc. Roy. Soc. London* **A136** (1932), 312–324]. Electromechanical and electronic circuitry for general arithmetic operations was developed during the late 1930s, notably by John V. Atanasoff and George R. Stibitz in the U.S.A., L. Couffignal and R. Valtat in France, Helmut Schreyer and Konrad Zuse in Germany. All of these inventors used the binary system, although Stibitz later developed excess-3 binary-coded-decimal notation. A fascinating account of these early developments, including reprints and translations of important contemporary documents, appears in Brian Randell's book *The Origins of Digital Computers* (Berlin: Springer, 1973).

The first American high-speed computers, built in the early 1940s, used decimal arithmetic. But in 1946, an important memorandum by A. W. Burks, H. H. Goldstine, and J. von Neumann, in connection with the design of the first stored-program computers, gave detailed reasons for making a radical departure from tradition and using base-two notation [see John von Neumann, *Collected Works* **5**, 41–65]. Since then binary computers have multiplied. After a dozen years of experience with binary machines, a discussion of the relative advantages and disadvantages of radix-2 notation was given by W. Buchholz in his paper "Fingers or Fists?" [*CACM* **2** (December 1959), 3–11].

The `MIX` computer used in this book has been defined so that it can be either binary or decimal. It is interesting to note that nearly all `MIX` programs can be expressed without knowing whether binary or decimal notation is being used—even when we are doing calculations involving multiple-precision arithmetic. Thus we find that the choice of radix does not significantly influence computer programming. (Noteworthy exceptions to this statement, however, are the "Boolean" algorithms discussed in Section 7.1; see also Algorithm 4.5.2B.)

There are several different ways to represent *negative* numbers in a computer, and this sometimes influences the way arithmetic is done. In order to understand these notations, let us first consider `MIX` as if it were a decimal computer; then each word contains 10 digits and a sign, for example

$$-12345\; 67890. \tag{2}$$

This is called the *signed-magnitude* representation. Such a representation agrees with common notational conventions, so it is preferred by many programmers. A potential disadvantage is that minus zero and plus zero can both be represented,

<!-- [Vol. 2 | Book Page 203 | PDF Page 215] -->

while they usually should mean the same number; this possibility requires some care in practice, although it turns out to be useful at times.

Most mechanical calculators that do decimal arithmetic use another system called *ten's complement* notation. If we subtract 1 from $00000\; 00000$, we get $99999\; 99999$ in this notation; in other words, no explicit sign is attached to the number, and calculation is done modulo $10^{10}$. The number $-12345\; 67890$ would appear as

$$87654\; 32110 \tag{3}$$

in ten's complement notation. It is conventional to regard any number whose leading digit is 5, 6, 7, 8, or 9 as a negative value in this notation, although with respect to addition and subtraction there is no harm in regarding (3) as the number $+87654\; 32110$ if it is convenient to do so. Notice that there is no problem of minus zero in such a system.

The major difference between signed magnitude and ten's complement notations in practice is that shifting right does not divide the magnitude by ten; for example, the number $-11 = \dots 99989$, shifted right one, gives $\dots 99998 = -2$ (assuming that a shift to the right inserts "9" as the leading digit when the number shifted is negative). In general, $x$ shifted right one digit in ten's complement notation will give $\lfloor x/10 \rfloor$, whether $x$ is positive or negative.

A possible disadvantage of the ten's complement system is the fact that it is not symmetric about zero; the largest negative number representable in $p$ digits is $500\dots 0$, and it is not the negative of any $p$-digit positive number. Thus it is possible that changing $x$ to $-x$ will cause overflow. (See exercises 7 and 31 for a discussion of radix-complement notation with *infinite* precision.)

Another notation that has been used since the earliest days of high-speed computers is called *nines' complement* representation. In this case the number $-12345\; 67890$ would appear as

$$87654\; 32109. \tag{4}$$

Each digit of a negative number $(-x)$ is equal to 9 minus the corresponding digit of $x$. It is not difficult to see that the nines' complement notation for a negative number is always one less than the corresponding ten's complement notation. Addition and subtraction are done modulo $10^{10} - 1$, which means that a carry off the left end is to be added at the right end. (See the discussion of arithmetic modulo $w - 1$ in Section 3.2.1.1.) Again there is a potential problem with minus zero, since $99999\; 99999$ and $00000\; 00000$ denote the same value.

The ideas just explained for radix-10 arithmetic apply in a similar way to radix-2 arithmetic, where we have *signed magnitude*, *two's complement*, and *ones' complement* notations. Two's complement arithmetic on $n$-bit numbers is arithmetic modulo $2^n$; ones' complement arithmetic is modulo $2^n - 1$. The `MIX` computer, as used in the examples of this chapter, deals only with signed-magnitude arithmetic; however, alternative procedures for complement notations are discussed in the accompanying text when it is important to do so.

Detail-oriented readers and copy editors should notice the position of the apostrophe in terms like "two's complement" and "ones' complement": A two's

<!-- [Vol. 2 | Book Page 204 | PDF Page 216] -->

complement number is complemented with respect to a single power of 2, while a ones' complement number is complemented with respect to a long sequence of 1s. Indeed, there is also a "twos' complement notation," which has radix 3 and complementation with respect to $(2\dots 22)_3$.

Descriptions of machine language often tell us that a computer's circuitry is set up with the radix point at a particular place within each numeric word. Such statements should usually be disregarded. It is better to learn the rules concerning where the radix point will appear in the result of an instruction if we assume that it lies in a certain place beforehand. For example, in the case of `MIX` we could regard our operands either as integers with the radix point at the extreme right, or as fractions with the radix point at the extreme left, or as some mixture of these two extremes; the rules for the appearance of the radix point after addition, subtraction, multiplication, or division are straightforward.

It is easy to see that there is a simple relation between radix $b$ and radix $b^k$:

$$(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_b = (\dots A_3 A_2 A_1 A_0 . A_{-1} A_{-2} \dots)_{b^k}, \tag{5}$$

where

$$A_j = (a_{kj + k - 1} \dots a_{kj + 1} a_{kj})_b;$$

see exercise 8. Thus we have simple techniques for converting at sight between, say, binary and hexadecimal notation.

Many interesting variations on positional number systems are possible in addition to the standard $b$-ary systems discussed so far. For example, we might have numbers in base $(-10)$, so that

$$\begin{aligned}
(\dots a_3 a_2 a_1 a_0 . a_{-1} a_{-2} \dots)_{-10} &= \dots + a_3(-10)^3 + a_2(-10)^2 + a_1(-10)^1 + a_0 + \dots \\
&= \dots - 1000a_3 + 100a_2 - 10a_1 + a_0 - \tfrac{1}{10}a_{-1} + \tfrac{1}{100}a_{-2} - \dots.
\end{aligned}$$

Here the individual digits satisfy $0 \le a_k \le 9$ just as in the decimal system. The number $12345\; 67890$ appears in the "negadecimal" system as

$$(1\; 93755\; 73910)_{-10}, \tag{6}$$

since the latter represents $10305070900 - 9070503010$. It is interesting to note that the negative of this number, $-12345\; 67890$, would be written

$$(28466\; 48290)_{-10}, \tag{7}$$

and, in fact, *every real number whether positive or negative can be represented without a sign* in the $-10$ system.

Negative-base systems were first considered by Vittorio Grünwald [*Giornale di Matematiche di Battaglini* **23** (1885), 203–221, 367], who explained how to perform the four arithmetic operations in such systems; Grünwald also discussed root extraction, divisibility tests, and radix conversion. However, his work seems to have had no effect on other research, since it was published in a rather obscure journal, and it was soon forgotten. The next publication about negative-base systems was apparently by A. J. Kempner [*AMM* **43** (1936), 610–617],

<!-- [Vol. 2 | Book Page 205 | PDF Page 217] -->

who discussed the properties of noninteger radices and remarked in a footnote that negative radices would be feasible too. After twenty more years the idea was rediscovered again, this time by Z. Pawlak and A. Wakulicz [*Bulletin de l'Académie Polonaise des Sciences*, Classe III, **5** (1957), 233–236; Série des sciences techniques **7** (1959), 713–721], and also by L. Wadel [*IRE Transactions* **EC-6** (1957), 123]. Experimental computers called SKRZAT 1 and BINEG, which used $-2$ as the radix of arithmetic, were built in Poland in the late 1950s; see N. M. Blachman, *CACM* **4** (1961), 257; R. W. Marcziński, *Ann. Hist. Computing* **2** (1980), 37–48. For further references see *IEEE Transactions* **EC-12** (1963), 274–276; *Computer Design* **6** (May 1967), 52–63. There is evidence that the idea of negative bases occurred independently to quite a few people. For example, D. E. Knuth had discussed negative-radix systems in 1955, together with a further generalization to complex-valued bases, in a short paper submitted to a "science talent search" contest for high-school seniors.

The base $2i$ gives rise to a system called the "quater-imaginary" number system (by analogy with "quaternary"), which has the unusual feature that *every complex number can be represented with the digits $0$, $1$, $2$, and $3$ without a sign*. [See D. E. Knuth, *CACM* **3** (1960), 245–247.] For example,

$$(11210.31)_{2i} = 1 \cdot 16 + 1 \cdot (-8i) + 2 \cdot (-4) + 1 \cdot (2i) + 3 \cdot (-\tfrac{1}{2}i) + 1(-\tfrac{1}{4}) = 7\tfrac{3}{4} - 7\tfrac{1}{2}i.$$

Here the number $(a_{2n}\dots a_1 a_0 . a_{-1}\dots a_{-2k})_{2i}$ is equal to

$$(a_{2n}\dots a_2 a_0 . a_{-2}\dots a_{-2k})_{-4} + 2i(a_{2n-1}\dots a_3 a_1 . a_{-1}\dots a_{-2k+1})_{-4},$$

so conversion to and from quater-imaginary notation reduces to conversion to and from negative quaternary representation of the real and imaginary parts. The interesting property of this system is that it allows multiplication and division of complex numbers to be done in a fairly unified manner without treating real and imaginary parts separately. For example, we can multiply two numbers in this system much as we do with any base, merely using a different carry rule: Whenever a digit exceeds $3$ we subtract $4$ and carry $-1$ two columns to the left; when a digit is negative, we add $4$ to it and carry $+1$ two columns to the left. The following example shows this peculiar carry rule at work:

$$\begin{array}{r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\quad}l}
& & & & 1 & 2 & 2 & 3 & 1 & [9 - 10i] \\
& & & & 1 & 2 & 2 & 3 & 1 & [9 - 10i] \\
\cline{5-9}
& & & & 1 & 2 & 2 & 3 & 1 \\
1 & 0 & 3 & 2 & 0 & 2 & 1 & 3 & \\
& & 1 & 3 & 0 & 2 & 2 & & \\
& 1 & 3 & 0 & 2 & 2 & & & \\
1 & 2 & 2 & 3 & 1 & & & & \\
\cline{1-9}
0 & 2 & 1 & 3 & 3 & 3 & 1 & 2 & 1 & [-19 - 180i]
\end{array}$$

A similar system that uses just the digits $0$ and $1$ may be based on $\sqrt{2}\,i$, but this requires an infinite nonrepeating expansion for the simple number "$i$" itself. Vittorio Grünwald proposed using the digits $0$ and $1/\sqrt{2}$ in odd-numbered positions, to avoid such a problem; but that actually spoils the whole system [see *Commentari dell'Ateneo di Brescia* (1886), 43–54].

<!-- [Vol. 2 | Book Page 206 | PDF Page 218] -->

![Fig. 1. The fractal set S called the "twindragon."](../../assets/vol2/fig_4_1_1_twindragon.png)

**Fig. 1.** The fractal set $S$ called the "twindragon."

Another "binary" complex number system may be obtained by using the base $i - 1$, as suggested by W. Penney [*JACM* **12** (1965), 247–248]:

$$(\dots a_4 a_3 a_2 a_1 a_0 . a_{-1} \dots)_{i-1} = \dots - 4a_4 + (2 + 2i)a_3 - 2ia_2 + (i - 1)a_1 + a_0 - \tfrac{1}{2}(i + 1)a_{-1} + \dots.$$

In this system, only the digits $0$ and $1$ are needed. One way to demonstrate that every complex number has such a representation is to consider the interesting set $S$ shown in Fig. 1; this set is, by definition, all points that can be written as $\sum_{k \ge 1} a_k (i - 1)^{-k}$, for an infinite sequence $a_1, a_2, a_3, \dots$ of zeros and ones. It is also known as the "twindragon fractal" [see M. F. Barnsley, *Fractals Everywhere*, second edition (Academic Press, 1993), 306, 310]. Figure 1 shows that $S$ can be decomposed into 256 pieces congruent to $\frac{1}{16} S$. Notice that if the diagram of $S$ is rotated counterclockwise by $135^\circ$, we obtain two adjacent sets congruent to $(1/\sqrt{2})\,S$, because $(i - 1)S = S \cup (S + 1)$. For details of a proof that $S$ contains all complex numbers that are of sufficiently small magnitude, see exercise 18.

<!-- [Vol. 2 | Book Page 207 | PDF Page 219] -->

Perhaps the prettiest number system of all is the *balanced ternary* notation, which consists of radix-3 representation using $-1$, $0$, and $+1$ as "trits" (ternary digits) instead of $0$, $1$, and $2$. If we let the symbol $\bar{1}$ stand for $-1$, we have the following examples of balanced ternary numbers:

| Balanced ternary | Decimal |
| :--- | :--- |
| $10\bar{1}$ | $8$ |
| $11\bar{1}0.\bar{1}\bar{1}$ | $32\frac{5}{9}$ |
| $\bar{1}\bar{1}10.11$ | $-32\frac{5}{9}$ |
| $\bar{1}\bar{1}10$ | $-33$ |
| $0.11111\dots$ | $\frac{1}{2}$ |

One way to find the representation of a number in the balanced ternary system is to start by representing it in ordinary ternary notation; for example,

$$208.3 = (21201.022002200220\dots)_3.$$

(A very simple pencil-and-paper method for converting to ternary notation is given in exercise 4.4–12.) Now add the infinite number $\dots 11111.11111\dots$ in ternary notation; we obtain, in the example above, the infinite number

$$(\dots 11111210012.210121012101\dots)_3.$$

Finally, subtract $\dots 11111.11111\dots$ by decrementing each digit; we get

$$208.3 = (10\bar{1}\bar{1}01.10\bar{1}010\bar{1}010\bar{1}0\dots)_3. \tag{8}$$

This process may clearly be made rigorous if we replace the artificial infinite number $\dots 11111.11111\dots$ by a number with suitably many ones.

The balanced ternary number system has many pleasant properties:
- a) The negative of a number is obtained by interchanging $1$ and $\bar{1}$.
- b) The sign of a number is given by its most significant nonzero trit, and in general we can compare any two numbers by reading them from left to right and using lexicographic order, as in the decimal system.
- c) The operation of rounding to the nearest integer is identical to truncation; in other words, we simply delete everything to the right of the radix point.

Addition in the balanced ternary system is quite simple, using the table

$$\begin{array}{ccccccccccccccccccccccccccc}
\bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
\bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & 0 & 0 & 0 & 1 & 1 & 1 \\
\bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 & \bar{1} & 0 & 1 \\
\hline
\bar{1}0 & \bar{1}\bar{1} & \bar{1} & \bar{1}\bar{1} & \bar{1} & 0 & \bar{1} & 0 & 1 & \bar{1}\bar{1} & \bar{1} & 0 & \bar{1} & 0 & 1 & 0 & 1 & 1\bar{1} & \bar{1} & 0 & 1 & 0 & 1 & 1\bar{1} & 1 & 1\bar{1} & 10
\end{array}$$

(The three inputs to the addition are the digits of the numbers to be added and the carry digit.) Subtraction is negation followed by addition. Multiplication

<!-- [Vol. 2 | Book Page 208 | PDF Page 220] -->

also reduces to negation and addition, as in the following example:

$$\begin{array}{r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\;}r@{\quad}l}
& & & 1 & \bar{1} & 0 & \bar{1} & [17] \\
& & & 1 & \bar{1} & 0 & \bar{1} & [17] \\
\cline{4-7}
& & & \bar{1} & 1 & 0 & 1 \\
& \bar{1} & 1 & 0 & 1 & 0 & \\
1 & \bar{1} & 0 & \bar{1} & & & \\
\cline{1-7}
0 & 1 & 1 & \bar{1} & \bar{1} & 0 & 1 & [289]
\end{array}$$

Representation of numbers in the balanced ternary system is implicitly present in a famous mathematical puzzle, commonly called "Bachet's problem of weights" although it was already stated by Fibonacci four centuries before Bachet wrote his book, and by Ṭabarī in Persia more than 100 years before Fibonacci. [See W. Ahrens, *Mathematische Unterhaltungen und Spiele* **1** (Leipzig: Teubner, 1910), Section 3.4; H. Hermelink, *Janus* **65** (1978), 105–117.] Positional number systems with negative digits were invented by J. Colson [*Philos. Trans.* **34** (1726), 161–173], then forgotten and rediscovered about 100 years later by Sir John Leslie [*The Philosophy of Arithmetic* (Edinburgh: 1817); see pages 33–34, 54, 64–65, 117, 150], and A. Cauchy [*Comptes Rendus Acad. Sci.* Paris **11** (1840), 789–798]. Cauchy pointed out that negative digits make it unnecessary for a person to memorize the multiplication table past $5 \times 5$. A claim that such number systems were known in India long ago [J. Bharati, *Vedic Mathematics* (Delhi: Motilal Banarsidass, 1965)] has been refuted by K. S. Shukla [*Mathematical Education* **5**, 3 (1989), 129–133]. The first true appearance of "pure" balanced ternary notation was in an article by Léon Lalanne [*Comptes Rendus Acad. Sci.* Paris **11** (1840), 903–905], who was a designer of mechanical devices for arithmetic. The system was mentioned only rarely for 100 years after Lalanne's paper, until the development of the first electronic computers at the Moore School of Electrical Engineering in 1945–1946; at that time it was given serious consideration along with the binary system as a possible replacement for the decimal system. The complexity of arithmetic circuitry for balanced ternary arithmetic is not much greater than it is for the binary system, and a given number requires only $\ln 2 / \ln 3 \approx 63\%$ as many digit positions for its representation. Discussions of the balanced ternary number system appear in *AMM* **57** (1950), 90–93, and in *High-speed Computing Devices*, Engineering Research Associates (McGraw–Hill, 1950), 287–289. The experimental Russian computer SETUN was based on balanced ternary notation [see *CACM* **3** (1960), 149–150], and perhaps the symmetric properties and simple arithmetic of this number system will prove to be quite important some day—when the "flip-flop" is replaced by a "flip-flap-flop."

Positional notation generalizes in another important way to a *mixed-radix* system. Given a sequence of numbers $\langle b_n \rangle$ (where $n$ may be negative), we define

$$\left[\begin{matrix} \dots, a_3, a_2, a_1, a_0;\; a_{-1}, a_{-2}, \dots \\ \dots, b_3, b_2, b_1, b_0;\; b_{-1}, b_{-2}, \dots \end{matrix}\right] = \dots + a_3 b_2 b_1 b_0 + a_2 b_1 b_0 + a_1 b_0 + a_0 + a_{-1}/b_{-1} + a_{-2}/b_{-1} b_{-2} + \dots. \tag{9}$$

<!-- [Vol. 2 | Book Page 209 | PDF Page 221] -->

In the simplest mixed-radix systems, we work only with integers; we let $b_0, b_1, b_2, \dots$ be integers greater than one, and deal only with numbers that have no radix point, where $a_n$ is required to lie in the range $0 \le a_n < b_n$.

One of the most important mixed-radix systems is the *factorial number system*, where $b_n = n + 2$. Using this system, we can represent every positive integer uniquely in the form

$$c_n n! + c_{n-1}(n - 1)! + \dots + c_2 2! + c_1, \tag{10}$$

where $0 \le c_k \le k$ for $1 \le k \le n$, and $c_n \ne 0$. (See Algorithm 3.3.2P.)

Mixed-radix systems are familiar in everyday life, when we deal with units of measure. For example, the quantity "3 weeks, 2 days, 9 hours, 22 minutes, 57 seconds, and 492 milliseconds" is equal to

$$\left[\begin{matrix} 3, & 2, & 9, & 22, & 57; & 492 \\ & 7, & 24, & 60, & 60; & 1000 \end{matrix}\right] \text{ seconds.}$$

The quantity "10 pounds, 6 shillings, and thruppence ha'penny" was once equal to $\left[\begin{smallmatrix} 10, & 6, & 3; & 1 \\ & 20, & 12; & 2 \end{smallmatrix}\right]$ pence in British currency, before Great Britain changed to a purely decimal monetary system.

It is possible to add and subtract mixed-radix numbers by using a straightforward generalization of the usual addition and subtraction algorithms, provided of course that the same mixed-radix system is being used for both operands (see exercise 4.3.1–9). Similarly, we can easily multiply or divide a mixed-radix number by small integer constants, using simple extensions of the familiar pencil-and-paper methods.

Mixed-radix systems were first discussed in full generality by Georg Cantor [*Zeitschrift für Math. und Physik* **14** (1869), 121–128]. Exercises 26 and 29 give further information about them.

Several questions concerning *irrational* radices have been investigated by W. Parry, *Acta Math. Acad. Sci. Hung.* **11** (1960), 401–416.

Besides the systems described in this section, several other ways to represent numbers are mentioned elsewhere in this series of books: the combinatorial number system (exercise 1.2.6–56); the Fibonacci number system (exercises 1.2.8–34, 5.4.2–10); the phi number system (exercise 1.2.8–35); modular representations (Section 4.3.2); Gray code (Section 7.2.1); and Roman numerals (Section 9.1).

### EXERCISES

**1.** $[15]$ Express $-10, -9, \dots, 9, 10$ in the number system whose radix is $-2$.

**► 2.** $[24]$ Consider the following four number systems: (a) binary (signed magnitude); (b) negabinary (radix $-2$); (c) balanced ternary; and (d) radix $b = \frac{1}{10}$. Use each of these four number systems to express each of the following three numbers: (i) $-49$; (ii) $-3\frac{1}{7}$ (show the repeating cycle); (iii) $\pi$ (to a few significant figures).

**3.** $[20]$ Express $-49 + i$ in the quater-imaginary system.

**4.** $[15]$ Assume that we have a `MIX` program in which location `A` contains a number for which the radix point lies between bytes 3 and 4, while location `B` contains a number

<!-- [Vol. 2 | Book Page 210 | PDF Page 222] -->

whose radix point lies between bytes 2 and 3. (The leftmost byte is number 1). Where will the radix point be, in registers A and X, after the following instructions?
$$\text{(a) }\texttt{LDA A; MUL B} \qquad\qquad \text{(b) }\texttt{LDA A; SRAX 5; DIV B}$$

**5.** $[00]$ Explain why a negative integer in nines' complement notation has a representation in ten's complement notation that is always one greater, if the representations are regarded as positive.

**6.** $[16]$ What are the largest and smallest $p$-bit integers that can be represented in (a) signed-magnitude binary notation (including one bit for the sign), (b) two's complement notation, (c) ones' complement notation?

**7.** $[M20]$ The text defines ten's complement notation only for integers represented in a single computer word. Is there a way to define a ten's complement notation *for all real numbers*, having "infinite precision," analogous to the text's definition? Is there a similar way to define a nines' complement notation for all real numbers?

**8.** $[M10]$ Prove Eq. (5).

**► 9.** $[15]$ Change the following *octal* numbers to *hexadecimal* notation, using the hexadecimal digits $\text{0, 1, \dots, 9, A, B, C, D, E, F}$: $12$; $5655$; $2550276$; $76545336$; $3726755$.

**10.** $[M22]$ Generalize Eq. (5) to mixed-radix notation as in (9).

**11.** $[22]$ Design an algorithm that uses the $-2$ number system to compute the sum of $(a_n \dots a_1 a_0)_{-2}$ and $(b_n \dots b_1 b_0)_{-2}$, obtaining the answer $(c_{n+2} \dots c_1 c_0)_{-2}$.

**12.** $[23]$ Specify algorithms that convert (a) the binary signed magnitude number $\pm(a_n \dots a_0)_2$ to its negabinary form $(b_{n+1} \dots b_0)_{-2}$; and (b) the negabinary number $(b_{n+1} \dots b_0)_{-2}$ to its signed magnitude form $\pm(a_{n+1} \dots a_0)_2$.

**► 13.** $[M21]$ In the decimal system there are some numbers with two infinite decimal expansions; for example, $2.3599999\dots = 2.3600000\dots$. Does the *negadecimal* (base $-10$) system have unique expansions, or are there real numbers with two different infinite expansions in this base also?

**14.** $[14]$ Multiply $(11321)_{2i}$ by itself in the quater-imaginary system using the method illustrated in the text.

**15.** $[M24]$ What are the sets $S = \{\,\sum_{k \ge 1} a_k b^{-k} \mid a_k \text{ an allowable digit}\,\}$, analogous to Fig. 1, for the negative decimal and for the quater-imaginary number systems?

**16.** $[M24]$ Design an algorithm to add $1$ to $(a_n \dots a_1 a_0)_{i-1}$ in the $i - 1$ number system.

**17.** $[M30]$ It may seem peculiar that $i - 1$ has been suggested as a number-system base, instead of the similar but intuitively simpler number $i + 1$. Can every complex number $a + bi$, where $a$ and $b$ are integers, be represented in a positional number system to base $i + 1$, using only the digits $0$ and $1$?

**18.** $[HM32]$ Show that the twindragon of Fig. 1 is a closed set that contains a neighborhood of the origin. (Consequently, every complex number has a binary representation with radix $i - 1$.)

**► 19.** $[23]$ (David W. Matula.) Let $D$ be a set of $b$ integers, containing exactly one solution to the congruence $x \equiv j \pmod b$ for $0 \le j < b$. Prove that all integers $m$ (positive, negative, or zero) can be represented in the form $m = (a_n \dots a_0)_b$, where all the $a_j$ are in $D$, if and only if all integers in the range $l \le m \le u$ can be so represented, where $l = -\max\{a \mid a \in D\}/(b - 1)$ and $u = -\min\{a \mid a \in D\}/(b - 1)$. For example, $D = \{-1, 0, \dots, b - 2\}$ satisfies the conditions for all $b \ge 3$. [*Hint:* Design an algorithm that constructs a suitable representation.]

<!-- [Vol. 2 | Book Page 211 | PDF Page 223] -->

**20.** $[HM28]$ (David W. Matula.) Consider a decimal number system that uses the digits $D = \{-1, 0, 8, 17, 26, 35, 44, 53, 62, 71\}$ instead of $\{0, 1, \dots, 9\}$. The result of exercise 19 implies (as in exercise 18) that all real numbers have an infinite decimal expansion using digits from $D$.

In the usual decimal system, exercise 13 points out that some numbers have two representations. (a) Find a real number that has *more* than two $D$-decimal representations. (b) Show that no real number has infinitely many $D$-decimal representations. (c) Show that uncountably many numbers have two or more $D$-decimal representations.

**21.** $[M22]$ (C. E. Shannon.) Can every real number (positive, negative, or zero) be expressed in a "balanced decimal" system, that is, in the form $\sum_{k \le n} a_k 10^k$, for some integer $n$ and some sequence $a_n, a_{n-1}, a_{n-2}, \dots$, where each $a_k$ is one of the ten numbers $\{-4\frac{1}{2}, -3\frac{1}{2}, -2\frac{1}{2}, -1\frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, 1\frac{1}{2}, 2\frac{1}{2}, 3\frac{1}{2}, 4\frac{1}{2}\}$? (Although zero is not one of the allowed digits, we implicitly assume that $a_{n+1}, a_{n+2}, \dots$ are zero.) Find all representations of zero in this number system, and find all representations of unity.

**22.** $[HM25]$ Let $\alpha = -\sum_{m \ge 1} 10^{-m^2}$. Given $\epsilon > 0$ and any real number $x$, prove that there is a "decimal" representation such that $0 < |x - \sum_{k=0}^n a_k 10^k| < \epsilon$, where each $a_k$ is allowed to be only one of the three values $0$, $1$, or $\alpha$. (No negative powers of 10 are used in this representation!)

**23.** $[HM30]$ Let $D$ be a set of $b$ real numbers such that every positive real number has a representation $\sum_{k \le n} a_k b^k$ with all $a_k \in D$. Exercise 20 shows that there may be many numbers without *unique* representations; but prove that the set $T$ of all such numbers has measure zero, if $0 \in D$. Show that this conclusion need not be true if $0 \notin D$.

**24.** $[M35]$ Find infinitely many different sets $D$ of ten nonnegative integers satisfying the following three conditions: (i) $\gcd(D) = 1$; (ii) $0 \in D$; (iii) every positive real number can be represented in the form $\sum_{k \le n} a_k 10^k$ with all $a_k \in D$.

**25.** $[M25]$ (S. A. Cook.) Let $b$, $u$, and $v$ be positive integers, where $b \ge 2$ and $0 < v < b^m$. Show that the radix-$b$ representation of $u/v$ does not contain a run of $m$ consecutive digits equal to $b - 1$, anywhere to the right of the radix point. (By convention, no runs of infinitely many $(b - 1)$'s are permitted in the standard radix-$b$ representation.)

**26.** $[HM30]$ (N. S. Mendelsohn.) Let $\langle \beta_n \rangle$ be a sequence of real numbers defined for all integers $n$, $-\infty < n < \infty$, such that

$$\beta_n < \beta_{n+1}; \qquad \lim_{n \to \infty} \beta_n = \infty; \qquad \lim_{n \to -\infty} \beta_n = 0.$$

Let $\langle c_n \rangle$ be an arbitrary sequence of positive integers that is defined for all integers $n$, $-\infty < n < \infty$. Let us say that a number $x$ has a "generalized representation" if there is an integer $n$ and an infinite sequence of integers $a_n, a_{n-1}, a_{n-2}, \dots$ such that $x = \sum_{k \le n} a_k \beta_k$, where $a_n \ne 0$, $0 \le a_k \le c_k$, and $a_k < c_k$ for infinitely many $k$.

Show that every positive real number $x$ has *exactly one* generalized representation if and only if

$$\beta_{n+1} = \sum_{k \le n} c_k \beta_k \qquad \text{for all } n.$$

(Consequently, the mixed-radix systems with integer bases all have this property; and mixed-radix systems with $\beta_1 = (c_0 + 1)\beta_0$, $\beta_2 = (c_1 + 1)(c_0 + 1)\beta_0$, $\dots$, $\beta_{-1} = \beta_0/(c_{-1} + 1)$, $\dots$ are the most general number systems of this type.)

<!-- [Vol. 2 | Book Page 212 | PDF Page 224] -->

**27.** $[M21]$ Show that every nonzero integer has a unique "reversing binary representation"

$$2^{e_0} - 2^{e_1} + \dots + (-1)^t 2^{e_t},$$

where $e_0 < e_1 < \dots < e_t$.

**► 28.** $[M24]$ Show that every nonzero complex number of the form $a + bi$ where $a$ and $b$ are integers has a unique "revolving binary representation"

$$(1 + i)^{e_0} + i(1 + i)^{e_1} - (1 + i)^{e_2} - i(1 + i)^{e_3} + \dots + i^t(1 + i)^{e_t},$$

where $e_0 < e_1 < \dots < e_t$. (Compare with exercise 27.)

**29.** $[M35]$ (N. G. de Bruijn.) Let $S_0, S_1, S_2, \dots$ be sets of nonnegative integers; we will say that the collection $\{S_0, S_1, S_2, \dots\}$ has Property B if every nonnegative integer $n$ can be written in the form

$$n = s_0 + s_1 + s_2 + \dots, \qquad s_j \in S_j,$$

in *exactly one* way. (Property B implies that $0 \in S_j$ for all $j$, since $n = 0$ can only be represented as $0 + 0 + 0 + \dots$.) Any mixed-radix number system with radices $b_0, b_1, b_2, \dots$ provides an example of a collection of sets satisfying Property B, if we let $S_j = \{0, B_j, \dots, (b_j - 1)B_j\}$, where $B_j = b_0 b_1 \dots b_{j-1}$; here the representation of $n = s_0 + s_1 + s_2 + \dots$ corresponds in an obvious manner to its mixed-radix representation (9). Furthermore, if the collection $\{S_0, S_1, S_2, \dots\}$ has Property B, and if $A_0, A_1, A_2, \dots$ is any partition of the nonnegative integers (so that we have $A_0 \cup A_1 \cup A_2 \cup \dots = \{0, 1, 2, \dots\}$ and $A_i \cap A_j = \emptyset$ for $i \ne j$; some $A_j$'s may be empty), then the "collapsed" collection $\{T_0, T_1, T_2, \dots\}$ also has Property B, where $T_j$ is the set of all sums $\sum_{i \in A_j} s_i$ taken over all possible choices of $s_i \in S_i$.

Prove that *any* collection $\{T_0, T_1, T_2, \dots\}$ that satisfies Property B may be obtained by collapsing some collection $\{S_0, S_1, S_2, \dots\}$ that corresponds to a mixed-radix number system.

**30.** $[M39]$ (N. G. de Bruijn.) The negabinary number system shows us that every integer (positive, negative, or zero) has a unique representation of the form

$$(-2)^{e_1} + (-2)^{e_2} + \dots + (-2)^{e_t}, \qquad e_1 > e_2 > \dots > e_t \ge 0, \qquad t \ge 0.$$

The purpose of this exercise is to explore generalizations of this phenomenon.
- **a)** Let $b_0, b_1, b_2, \dots$ be a sequence of integers such that every integer $n$ has a unique representation of the form
  $$n = b_{e_1} + b_{e_2} + \dots + b_{e_t}, \qquad e_1 > e_2 > \dots > e_t \ge 0, \qquad t \ge 0.$$
  (Such a sequence $\langle b_n \rangle$ is called a "binary basis.") Show that there is an index $j$ such that $b_j$ is odd, but $b_k$ is even for all $k \ne j$.
- **b)** Prove that a binary basis $\langle b_n \rangle$ can always be rearranged into the form $d_0, 2d_1, 4d_2, \dots = \langle 2^n d_n \rangle$, where each $d_k$ is odd.
- **c)** If each of $d_0, d_1, d_2, \dots$ in (b) is $\pm 1$, prove that $\langle b_n \rangle$ is a binary basis if and only if there are infinitely many $+1$'s and infinitely many $-1$'s.
- **d)** Prove that $7, -13 \cdot 2, 7 \cdot 2^2, -13 \cdot 2^3, \dots, 7 \cdot 2^{2k}, -13 \cdot 2^{2k+1}, \dots$ is a binary basis, and find the representation of $n = 1$.

<!-- [Vol. 2 | Book Page 213 | PDF Page 225] -->

**► 31.** $[M35]$ A generalization of two's complement arithmetic, called "2-adic numbers," was introduced by K. Hensel in *Crelle* **127** (1904), 51–84. (In fact he treated *$p$-adic numbers*, for any prime $p$.) A 2-adic number may be regarded as a binary number

$$u = (\dots u_3 u_2 u_1 u_0 . u_{-1} \dots u_{-n})_2,$$

whose representation extends infinitely far to the left of the binary point, but only finitely many places to the right. Addition, subtraction, and multiplication of 2-adic numbers are done according to the ordinary procedures of arithmetic, which can in principle be extended indefinitely to the left. For example,

$$\begin{aligned}
7 &= (\dots 00000000000111)_2 & \tfrac{1}{7} &= (\dots 110110110110111)_2 \\
-7 &= (\dots 11111111111001)_2 & -\tfrac{1}{7} &= (\dots 001001001001001)_2 \\
\tfrac{7}{4} &= (\dots 00000000000001.11)_2 & \tfrac{1}{10} &= (\dots 110011001100110.1)_2
\end{aligned}$$

$$\sqrt{-7} = (\dots 100000010110101)_2 \quad \text{or} \quad (\dots 011111101001011)_2.$$

Here $7$ appears as the ordinary binary integer seven, while $-7$ is its two's complement (extending infinitely to the left); it is easy to verify that the ordinary procedure for addition of binary numbers will give $-7 + 7 = (\dots 00000)_2 = 0$, when the procedure is continued indefinitely. The values of $\frac{1}{7}$ and $-\frac{1}{7}$ are the unique 2-adic numbers that, when formally multiplied by $7$, give $1$ and $-1$, respectively. The values of $\frac{7}{4}$ and $\frac{1}{10}$ are examples of 2-adic numbers that are not 2-adic "integers," since they have nonzero bits to the right of the binary point. The two values of $\sqrt{-7}$, which are negatives of each other, are the only 2-adic numbers that, when formally squared, yield the value $(\dots 11111111111001)_2$.
- **a)** Prove that any 2-adic number $u$ can be divided by any nonzero 2-adic number $v$ to obtain a unique 2-adic number $w$ satisfying $u = vw$. (Hence the set of 2-adic numbers forms a "field"; see Section 4.6.1.)
- **b)** Prove that the 2-adic representation of the rational number $-1/(2n + 1)$ may be obtained as follows, when $n$ is a positive integer: First find the ordinary binary expansion of $+1/(2n + 1)$, which has the periodic form $(0.\alpha\alpha\alpha\dots)_2$ for some string $\alpha$ of 0s and 1s. Then $-1/(2n + 1)$ is the 2-adic number $(\dots\alpha\alpha\alpha)_2$.
- **c)** Prove that the representation of a 2-adic number $u$ is ultimately periodic (that is, $u_{N+\lambda} = u_N$ for all large $N$, for some $\lambda \ge 1$) if and only if $u$ is rational (that is, $u = m/n$, for some integers $m$ and $n$).
- **d)** Prove that, when $n$ is an integer, $\sqrt{n}$ is a 2-adic number if and only if it satisfies $n \bmod 2^{2k+3} = 2^{2k}$ for some nonnegative integer $k$. (Thus, the possibilities are either $n \bmod 8 = 1$, or $n \bmod 32 = 4$, etc.)

**32.** $[M40]$ (I. Z. Ruzsa.) Construct infinitely many integers whose ternary representation uses only 0s and 1s and whose quinary representation uses only 0s, 1s, and 2s.

**33.** $[M40]$ (D. A. Klarner.) Let $D$ be any set of integers, let $b$ be any positive integer, and let $k_n$ be the number of distinct integers that can be written as $n$-digit numbers $(a_{n-1} \dots a_1 a_0)_b$ to base $b$ with digits $a_i$ in $D$. Prove that the sequence $\langle k_n \rangle$ satisfies a linear recurrence relation, and explain how to compute the generating function $\sum_n k_n z^n$. Illustrate your algorithm by showing that $k_n$ is a Fibonacci number in the case $b = 3$ and $D = \{-1, 0, 3\}$.

**► 34.** $[22]$ (G. W. Reitwiesner, 1960.) Explain how to represent a given integer $n$ in the form $(\dots a_2 a_1 a_0)_2$, where each $a_j$ is $-1$, $0$, or $1$, using the fewest nonzero digits.
