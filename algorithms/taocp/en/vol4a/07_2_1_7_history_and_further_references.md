<!-- [Vol. 4A | Book Page 486 | PDF Page 503] -->
<a id="page-486"></a>

> *[This subject] has a relation*
> *to almost every species of useful knowledge*
> *that the mind of man can be employed upon.*
> — JAMES BERNOULLI, *Ars Conjectandi* (1713)

## 7.2.1.7. History and further references.

Early work on the generation of combinatorial patterns began as civilization itself was taking shape. The story is quite fascinating, and we will see that it spans many cultures in many parts of the world, with ties to poetry, music, and religion. There is space here to discuss only some of the principal highlights; but perhaps a few glimpses into the past will stimulate the reader to dig deeper into the roots of the subject, as the world gets ever smaller and as global scholarship continues to advance.

Lists of binary $n$-tuples can be traced back thousands of years to ancient China, India, and Greece. The most notable source — because it still is a bestselling book in modern translations — is the Chinese *I Ching* or *Yijing*, whose name means "the Bible of Changes." This book, which is one of the five classics of Confucian wisdom, consists essentially of $2^6 = 64$ chapters; and each chapter is symbolized by a hexagram formed from six lines, each of which is either **--** ("yin") or **—** ("yang"). For example, hexagram 1 is pure yang, ䷀; hexagram 2 is pure yin, ䷁; and hexagram 64 intermixes yin and yang, with yang on top: ䷿. Here is the complete list:

![King Wen's ordering of the 64 I Ching hexagrams (1)](../../assets/vol4a/fig_p486_eq1_iching.png)

$$\tag{1}$$

This arrangement of the 64 possibilities is called King Wen's ordering, because the basic text of the *I Ching* has traditionally been ascribed to King Wen (c. 1100 B.C.), the legendary progenitor of the Chou dynasty. Ancient texts are, however, notoriously difficult to date reliably, and modern historians have found no solid evidence that anyone actually compiled such a list of hexagrams before the third century B.C.

Notice that the hexagrams of (1) occur in pairs: Those with odd numbers are immediately followed by their top-to-bottom reflections, except when reflection would make no change; and the eight symmetrical diagrams are paired with their complements ($1 = \overline{2}$, $27 = \overline{28}$, $29 = \overline{30}$, $61 = \overline{62}$). Hexagrams that are composed from two trigrams that represent the four basic elements heaven (☰), earth (☷), fire (☲), and water (☵) have also been placed judiciously. Otherwise the arrangement appears to be essentially random, as if a person untrained in mathematics kept listing different possibilities until being unable to come up with any more. A few intriguing patterns do exist between the pairs, but no more than are present by coincidence in the digits of $\pi$ (see 3.3–(1)).

<!-- [Vol. 4A | Book Page 487 | PDF Page 504] -->
<a id="page-487"></a>

Yin and yang represent complementary aspects of the elementary forces of nature, always in tension, always changing. The *I Ching* is somewhat analogous to a thesaurus in which the hexagrams serve as an index to accumulated wisdom about fundamental concepts like giving (䷀), receiving (䷁), modesty (䷎), joy (䷹), fellowship (䷌), withdrawal (䷠), peace (䷊), conflict (䷅), organization (䷇), corruption (䷑), immaturity (䷃), elegance (䷕), etc. One can choose a pair of hexagrams at random, obtaining the second from the first by, say, independently changing each yin to yang (or vice versa) with probability $1/4$; this technique yields $4096$ ways to ponder existential mysteries, as well as a Markov process by which change itself might perhaps give meaning to life.

A strictly logical way to arrange the hexagrams was eventually introduced about A.D. 1060 by Shao Yung. His ordering, which proceeded lexicographically from ䷁ to ䷗ to ䷆ to ䷒ to ䷎ to $\cdots$ to ䷪ to ䷀ (reading each hexagram from bottom to top), was much more user-friendly than the King Wen order, because a random pattern could now be found quickly. When G. W. Leibniz learned about this sequence of hexagrams in 1702, he jumped to the erroneous conclusion that Chinese mathematicians had once been familiar with binary arithmetic. [See Frank Swetz, *Mathematics Magazine* **76** (2003), 276–291. Further details about the *I Ching* can be found, for example, in Joseph Needham's *Science and Civilisation in China* **2** (Cambridge University Press, 1956), 304–345; R. J. Lynn, *The Classic of Changes* (New York: Columbia University Press, 1994).]

Another ancient Chinese philosopher, Yang Hsiung, proposed a system based on 81 ternary tetragrams instead of 64 binary hexagrams. His *Canon of Supreme Mystery*, written c. 2 B.C., has recently been translated into English by Michael Nylan (Albany, New York: 1993). Yang described a complete, hierarchical ternary tree structure in which there are 3 regions, with 3 provinces in each region, 3 departments in each province, 3 families in each department, and 9 short poems called "appraisals" for each family, hence 729 appraisals in all — making almost exactly 2 appraisals for every day in the year. His tetragrams were arranged in strict lexicographic order when read top-to-bottom: 𝌀, 𝌁, 𝌂, 𝌃, 𝌄, 𝌅, 𝌆, $\dots$, 𝍖. In fact, as explained on page 28 of Nylan's book, Yang presented a simple way to compute the rank of each tetragram, as if using a radix-3 number system. Thus he would not have been surprised or impressed by Shao Yung's systematic ordering of binary hexagrams, although Shao lived more than 1000 years later.

### Indian prosody.

Binary $n$-tuples were studied in a completely different context by pundits in ancient India, who investigated the poetic meters of sacred Vedic chants. Syllables in Sanskrit are either short ($\text{।}$) or long ($\text{ऽ}$), and the study of syllable patterns is called "prosody." Modern writers use the symbols $\smile$ and $-$ instead of $\text{।}$ and $\text{ऽ}$. A typical Vedic verse consists of four lines with $n$ syllables per line, for some $n \ge 8$; prosodists therefore sought a way to classify all $2^n$ possibilities. The classic work *Chandaḥśāstra* by Piṅgala, written before A.D. 400 and probably much earlier (the exact date is quite uncertain), described procedures by which one could readily find the index $k$ of any given pattern of $\smile$s and $-$s, as well as to find the $k$th pattern, given $k$. In other words, Piṅgala explained how to *rank* any given pattern as well as to *unrank* any given index;

<!-- [Vol. 4A | Book Page 488 | PDF Page 505] -->
<a id="page-488"></a>

thus he went beyond the work of Yang Hsiung, who had considered ranking but not unranking. Piṅgala's methods were also related to exponentiation, as we have noted earlier in connection with Algorithm 4.6.3A.

The next important step was taken by a prosodist named Kedāra in his work *Vṛttaratnākara*, thought to have been written in the 8th century. Kedāra gave a step-by-step procedure for listing all the $n$-tuples from $---\dots-$ to $\smile--\dots-$ to $-\smile-\dots-$ to $\smile\smile-\dots-$ to $--\smile\dots-$ to $\smile-\smile\dots-$ to $\cdots$ to $\smile\smile\smile\dots\smile$, essentially Algorithm 7.2.1.1M in the case of radix 2. His method may well have been the first-ever explicit algorithm for combinatorial sequence generation. [See B. van Nooten, *J. Indian Philos.* **21** (1993), 31–50.]

Poetic meters can also be regarded as rhythms, with one beat for each $\smile$ and two beats for each $-$. An $n$-syllable pattern can involve between $n$ and $2n$ beats, but musical rhythms suitable for marching or dancing generally are based on a fixed number of beats. Therefore it was natural to consider the set of all sequences of $\smile$s and $-$s that have exactly $m$ beats, for fixed $m$. Such patterns are now called Morse code sequences of length $m$, and we know from exercise 4.5.3–32 that there are exactly $F_{m+1}$ of them. For example, the 21 sequences when $m = 7$ are

$$\begin{array}{l}
\smile---,\ -\smile--,\ \smile\smile\smile--,\ --\smile-,\ \smile-\smile\smile-, \\
\smile\smile-\smile-,\ -\smile\smile\smile-,\ \smile\smile\smile\smile\smile-,\ ---\smile, \\
\smile--\smile\smile,\ -\smile-\smile\smile,\ \smile\smile\smile-\smile\smile,\ --\smile\smile\smile, \\
\smile-\smile\smile\smile\smile,\ \smile\smile-\smile\smile\smile,\ -\smile\smile\smile\smile\smile,\ --\smile\smile\smile\smile, \\
\smile-\smile\smile\smile\smile\smile,\ \smile\smile-\smile\smile\smile\smile,\ -\smile\smile\smile\smile\smile\smile,\ \smile\smile\smile\smile\smile\smile\smile.
\end{array} \tag{2}$$

In this way Indian prosodists were led to discover the Fibonacci sequence, as we have observed in Section 1.2.8.

Moreover, the anonymous author of *Prākṛta Paiṅgala* (c. 1320) discovered elegant algorithms for ranking and unranking with respect to $m$-beat rhythms. To find the $k$th pattern, one starts by writing down $m$ $\smile$s, then expresses the difference $d = F_{m+1} - k$ as a sum of Fibonacci numbers $F_{j_1} + \cdots + F_{j_t}$; here $F_{j_1}$ is the largest Fibonacci number that is $\le d$ and $F_{j_2}$ is the largest $\le d - F_{j_1}$, etc., continuing until the remainder is zero. Then beats $j - 1$ and $j$ are to be changed from $\smile\smile$ to $-$, for $j = j_1, \dots, j_t$. For example, to get the 5th element of (2) we compute $21 - 5 = 16 = 13 + 3 = F_7 + F_4$; the answer is $\smile-\smile\smile-$.

A few years later, Nārāyaṇa Paṇḍita treated the more general problem of finding all compositions of $m$ whose parts are $\le q$, where $q$ is *any* given positive integer. As a consequence he discovered the $q$th-order Fibonacci sequence 5.4.2–(4), which was destined to be used 600 years later in polyphase sorting; he also developed the corresponding ranking and unranking algorithms. [See Parmanand Singh, *Historia Mathematica* **12** (1985), 229–244, and exercise 16.]

Piṅgala gave special code names to all the three-syllable meters,

$$\begin{aligned}
--- &= \text{म (m)}, &\qquad --\smile &= \text{त (t)}, \\
\smile-- &= \text{य (y)}, &\qquad \smile-\smile &= \text{ज (j)}, \\
-\smile- &= \text{र (r)}, &\qquad -\smile\smile &= \text{भ (bh)}, \\
\smile\smile- &= \text{स (s)}, &\qquad \smile\smile\smile &= \text{न (n)},
\end{aligned} \tag{3}$$

<!-- [Vol. 4A | Book Page 489 | PDF Page 506] -->
<a id="page-489"></a>

and students of Sanskrit have been expected to memorize them ever since. Somebody long ago devised a clever way to recall these codes, by inventing the nonsense word *yamātārājabhānasalagām* (यमाताराजभानसलगाम्); the point is that the ten syllables of this word can be written

$$\begin{array}{cccccccccc}
\text{ya} & \text{mā} & \text{tā} & \text{rā} & \text{ja} & \text{bhā} & \text{na} & \text{sa} & \text{la} & \text{gām} \\
\smile & - & - & - & \smile & - & \smile & \smile & \smile & -
\end{array} \tag{4}$$

and each three-syllable pattern occurs just after its code name. The origin of yamā$\dots$lagām is obscure, but Subhash Kak [*Indian J. History of Science* **35** (2000), 123–127] has traced it back at least to C. P. Brown's *Sanskrit Prosody* (1869), page 28; thus it qualifies as the earliest known appearance of a "de Bruijn cycle" that encodes binary $n$-tuples.

### Meanwhile, in Europe.

In a similar way, classic Greek poetry was based on groups of short and/or long syllables called "metrical feet," analogous to bars of music. Each basic type of foot acquired a Greek name; for example, two short syllables '$\smile\smile$' were called a *pyrrhic*, and two long syllables '$--$' were called a *spondee*, because those rhythms were used respectively in a song of war ($\pi\upsilon\rho\rho\acute{\iota}\chi\eta$) or a song of peace ($\sigma\pi\omicron\nu\delta\alpha\acute{\iota}$). Greek names for metric feet were soon assimilated into Latin and eventually into modern languages, including English:

$$\begin{array}{ll@{\qquad\qquad}ll}
\smile & \text{arsis} & \smile\smile\smile\smile & \text{proceleusmatic} \\
- & \text{thesis} & \smile\smile\smile- & \text{fourth pæon} \\
& & \smile\smile-\smile & \text{third pæon} \\
\smile\smile & \text{pyrrhic} & \smile\smile-- & \text{minor ionic} \\
\smile- & \text{iambus} & \smile-\smile\smile & \text{second pæon} \\
-\smile & \text{trochee} & \smile-\smile- & \text{diiambus} \\
-- & \text{spondee} & \smile--\smile & \text{antispast} \\
& & \smile--- & \text{first epitrite} \\
\smile\smile\smile & \text{tribrach} & -\smile\smile\smile & \text{first pæon} \\
\smile\smile- & \text{anapest} & -\smile\smile- & \text{choriambus} \\
\smile-\smile & \text{amphibrach} & -\smile-\smile & \text{ditrochee} \\
\smile-- & \text{bacchius} & -\smile-- & \text{second epitrite} \\
-\smile\smile & \text{dactyl} & --\smile\smile & \text{major ionic} \\
-\smile- & \text{amphimacer} & --\smile- & \text{third epitrite} \\
--\smile & \text{palimbacchius} & ---\smile & \text{fourth epitrite} \\
--- & \text{molossus} & ---- & \text{dispondee}
\end{array} \tag{5}$$

Alternative names, like "choree" instead of "trochee," or "cretic" instead of "amphimacer," were also in common use. Moreover, by the time Diomedes wrote his Latin grammar (approximately A.D. 375), each of the 32 *five*-syllable feet had acquired at least one name. Diomedes also pointed out the relation between complementary patterns; he stated for example that tribrach and molossus are "*contrarius*," as are amphibrach and amphimacer. But he also regarded dactyl as the contrary of anapest, and bacchius as the contrary of palimbacchius, although the literal meaning of *palimbacchius* is actually "reverse bacchius." Greek prosodists had no standard order in which to list the individual possibilities, and

<!-- [Vol. 4A | Book Page 490 | PDF Page 507] -->
<a id="page-490"></a>

the form of the names makes it clear that no connection to a radix-two number system was contemplated. [See H. Keil, *Grammatici Latini* **1** (1857), 474–482; W. von Christ, *Metrik der Griechen und Römer* (1879), 78–79.]

Surviving fragments of a work by Aristoxenus called *Elements of Rhythm* (c. 325 B.C.) show that the same terminology was applied also to music. And indeed, the same traditions lived on after the Renaissance; for example, we find

![Kircher's Musurgia Universalis four two-note rhythms](../../assets/vol4a/fig_p490_kircher_rhythms.png)

on page 32 of Athanasius Kircher's *Musurgia Universalis* **2** (Rome: 1650), and Kircher went on to describe all of the three-note and four-note rhythms of (5).

### Early lists of permutations.

We've traced the history of formulas for counting permutations in Section 5.1.2; but nontrivial *lists* of permutations were not published until hundreds of years after the formula $n!$ was discovered. The first such tabulation currently known was compiled by the Italian physician Shabbetai Donnolo in his commentary on the kabbalistic *Sefer Yetzirah*, written in A.D. 946. Table 1 shows his list for $n = 5$ as it was subsequently printed in Warsaw (1884). (The Hebrew letters in this table are typeset in a rabbinical font traditionally used for commentaries; notice that the letter מ changes its shape to ם when it appears at the left end of a word.) Donnolo went on to list 120 permutations of the six-letter word שכתנצו, all beginning with shin (ש); then he noted that 120 more could be obtained with each of the other five letters in front, making 720 in all. His lists involved groupings of six permutations, but in a haphazard fashion that led him into error (see exercise 4). Although he knew how many permutations there were supposed to be, and how many should start with a given letter, he evidently didn't have an algorithm for generating them.

![Table 1: A medieval list of permutations by Shabbetai Donnolo](../../assets/vol4a/fig_p490_table1_donnolo.png)

A complete list of all 720 permutations of $\{\text{a}, \text{b}, \text{c}, \text{d}, \text{e}, \text{f}\}$ appeared on pages 668–671 of Jeremias Drexel's *Orbis Phaëthon* (Munich: 1629; also on pages 526–531 of the Cologne edition in 1631). He offered it as proof that a man with six guests could seat them differently at lunch and dinner every day for a year —

<!-- [Vol. 4A | Book Page 491 | PDF Page 508] -->
<a id="page-491"></a>

altogether 360 days, because there were five days of fasting during Holy Week. Shortly afterwards, Marin Mersenne exhibited all 720 permutations of the six tones $\{\text{ut}, \text{re}, \text{mi}, \text{fa}, \text{sol}, \text{la}\}$, on pages 111–115 of his *Traitez de la Voix et des Chants* (Volume 2 of *Harmonie Universelle*, 1636); then on pages 117–128 he presented the same data in musical notation:

![Mersenne's musical notation of permutations 1..5, 719, 720](../../assets/vol4a/fig_p491_mersenne_music.png)

Drexel's table was organized lexicographically by columns; Mersenne's tables were lexicographic with respect to the order $\text{ut} < \text{re} < \text{mi} < \text{fa} < \text{sol} < \text{la}$, beginning with "ut,re,mi,fa,sol,la" and ending with "la,sol,fa,mi,re,ut." Mersenne also prepared a "grand et immense" manuscript that listed all 40,320 permutations of *eight* notes on 672 folio pages, followed by ranking and unranking algorithms [Bibliothèque nationale de France, Fonds Français, no. 24256].

We saw in Section 7.2.1.2 that the important idea of plain changes, Algorithm 7.2.1.2P, was invented in England a few years later.

Methods for listing all permutations of a multiset with *repeated* elements were often misunderstood by early authors. For example, when Bhāskara exhibited the permutations of $\{4, 5, 5, 5, 8\}$ in section 271 of his *Līlāvatī* (c. 1150), he gave them in the following order:

![Bhaskara's permutations of {4, 5, 5, 5, 8} (6)](../../assets/vol4a/fig_p491_eq6_bhaskara.png)

$$\begin{array}{ccccc}
\text{४८५५५} & \text{८४५५५} & \text{५४८५५} & \text{५८४५५} & \text{५५४८५} \\
\text{५५८४५} & \text{५५५४८} & \text{५५५८४} & \text{४५८५५} & \text{४५५८५} \\
\text{४५५५८} & \text{८५४५५} & \text{८५५४५} & \text{८५५५४} & \text{५४५८५} \\
\text{५८५४५} & \text{५५४५८} & \text{५५८५४} & \text{५४५५८} & \text{५८५५४}
\end{array} \tag{6}$$

Mersenne used a slightly more sensible but not completely systematic order on page 131 of his book when he listed sixty anagrams of the Latin name IESVS. When Athanasius Kircher wanted to illustrate the 30 permutations of a five-note melody on pages 10 and 11 of *Musurgia Universalis* **2** (1650), this lack of a system got him into trouble (see exercise 5):

![Kircher's 30 permutations of a five-note melody (7)](../../assets/vol4a/fig_p491_eq7_kircher_30.png)

$$\tag{7}$$

But John Wallis knew better. On page 117 of his *Discourse of Combinations* (1685) he correctly listed the 60 anagrams of "messes" in lexicographic order, if we let $\text{m} < \text{e} < \text{s}$; and on page 126 he recommended respecting alphabetic order "that we may be the more sure, not to miss any."

We will see later that the Indian pundits Śārṅgadeva and Nārāyaṇa had already developed a theory of permutation generation in the 13th and 14th centuries, although their work was ahead of its time and remained obscure.


<!-- [Vol. 4A | Book Page 492 | PDF Page 509] -->
<a id="page-492"></a>

**Seki's list.** Takakazu Seki (1642–1708) was a charismatic teacher and researcher who revolutionized the study of mathematics in 17th-century Japan. While he was studying the elimination of variables from simultaneous homogeneous equations, he was led to expressions such as $a_1 b_2 - a_2 b_1$ and $a_1 b_2 c_3 - a_1 b_3 c_2 + a_2 b_3 c_1 - a_2 b_1 c_3 + a_3 b_1 c_2 - a_3 b_2 c_1$, which we now recognize as *determinants*. In 1683 he published a booklet about this discovery, introducing an ingenious scheme for listing all permutations in such a way that half of them were "alive" (even) and the other half were "dead" (odd). Starting with the case $n = 2$, when '12' was alive and '21' was dead, he formulated the following rules for $n > 2$:

1) Take every live permutation for $n - 1$, increase all its elements by 1, and insert 1 in front. This rule produces $(n - 1)!/2$ "basic permutations" of $\{1, \dots, n\}$.
2) From each basic permutation, form $2n$ others by rotation and reflection:

$$a_1 a_2 \dots a_{n-1} a_n,\enspace a_2 \dots a_{n-1} a_n a_1,\enspace \dots,\enspace a_n a_1 a_2 \dots a_{n-1}; \tag{8}$$

$$a_n a_{n-1} \dots a_2 a_1,\enspace a_1 a_n a_{n-1} \dots a_2,\enspace \dots,\enspace a_{n-1} \dots a_2 a_1 a_n. \tag{9}$$

If $n$ is odd, those in the first row are alive and those in the second are dead; if $n$ is even, those in each row are alternatively alive, dead, $\dots$, alive, dead.

For example, when $n = 3$ the only basic permutation is $123$. Thus $123$, $231$, $312$ are alive while $321$, $132$, $213$ are dead, and we've successfully generated the six terms of a $3 \times 3$ determinant. The basic permutations for $n = 4$ are $1234$, $1342$, $1423$; and from, say, $1342$ we get a set of eight, namely

$$+1342 - 3421 + 4213 - 2134 + 2431 - 1243 + 3124 - 4312, \tag{10}$$

alternately alive ($+$) and dead ($-$). A $4 \times 4$ determinant therefore includes the terms $a_1 b_3 c_4 d_2 - a_3 b_4 c_2 d_1 + \dots - a_4 b_3 c_1 d_2$ and sixteen others.

Seki's rule for permutation generation is quite pretty, but unfortunately it has a serious problem: It doesn't work when $n > 4$. His error seems to have gone unrecognized for hundreds of years. [See Y. Mikami, *The Development of Mathematics in China and Japan* (1913), 191–199; *Takakazu Seki's Collected Works* (Osaka: 1974), 18–20, 八五一–一四一; and exercises 7–8.]

**Lists of combinations.** The earliest exhaustive list of *combinations* known to have survived the ravages of time appears in the last book of Suśruta's well-known Sanskrit treatise on medicine, Chapter 63, written before A.D. 600 and perhaps much earlier. Noting that medicine can be sweet, sour, salty, peppery, bitter, and/or astringent, Suśruta's book diligently listed the $(15, 20, 15, 6, 1, 6)$ cases that arise when those qualities occur two, three, four, five, six, and one at a time.

Bhāskara repeated this example in sections 110–114 of *Līlāvatī*, and observed that the same reasoning applies to six-syllable poetic meters with a given number of long syllables. But he simply mentioned the totals, $(6, 15, 20, 15, 6, 1)$, without listing the combinations themselves. In sections 274 and 275, he observed that the numbers $(n(n - 1) \dots (n - k + 1))/(k(k - 1) \dots (1))$ enumerate *compositions* (that is, ordered partitions) as well as combinations; again he gave no list.

> *To avoid prolixity this is treated in a brief manner;*  
> *for the science of calculation is an ocean without bounds.*  
> — BHĀSKARA (c 1150)

<!-- [Vol. 4A | Book Page 493 | PDF Page 510] -->
<a id="page-493"></a>

An isolated but interesting list of combinations appeared in the remarkable algebra text *Al-Bāhir fī'l-ḥisāb* (*The Shining Book of Calculation*), written by al-Samaw'al of Baghdad when he was only 19 years old (1144). In the closing part of that work he presented a list of $\binom{10}{6} = 210$ simultaneous linear equations in 10 unknowns:

![Eq. (11): Al-Samaw'al's Arabic original and modern notation](../../assets/vol4a/fig_p493_eq11_samawal.png)

$$\begin{array}{c@{\qquad\qquad}l}
\text{Al-Samaw'al's Arabic original} & \multicolumn{1}{c}{\text{Equivalent modern notation}} \\[3pt]
\begin{array}{|c|c|c|}
٦٥ & ٦٥٤٣٢١ & \text{ا} \\
٧٠ & ٧٥٤٣٢١ & \text{ب} \\
٧٥ & ٨٥٤٣٢١ & \text{جـ} \\
& \vdots & \\
٩١ & ١٠٩٨٧٦٤ & \text{ر ط} \\
١٠٠ & ١٠٩٨٧٦٥ & \text{ر ي}
\end{array}
&
\begin{array}{r@{\enspace}l}
(1) & x_1 + x_2 + x_3 + x_4 + x_5 + x_6 = 65 \\
(2) & x_1 + x_2 + x_3 + x_4 + x_5 + x_7 = 70 \\
(3) & x_1 + x_2 + x_3 + x_4 + x_5 + x_8 = 75 \\
& \multicolumn{1}{c}{\vdots} \\
(209) & x_4 + x_6 + x_7 + x_8 + x_9 + x_{10} = 91 \\
(210) & x_5 + x_6 + x_7 + x_8 + x_9 + x_{10} = 100
\end{array}
\end{array} \tag{11}$$

Each combination of ten things taken six at a time yielded one of his equations. His purpose was evidently to demonstrate that over-determined equations can still have a unique solution — which in this case was $(x_1, x_2, \dots, x_{10}) = (1, 4, 9, 16, 25, 10, 15, 20, 25, 5)$. [Salah Ahmad and Roshdi Rashed, *Al-Bāhir en Algèbre d'As-Samaw'al* (Damascus: 1972), 77–82, ٢٣١–٢٤٨.]

**Rolling dice.** Some glimmerings of elementary combinatorics arose also in medieval Europe, especially in connection with the question of listing all possible outcomes when three dice are thrown. There are, of course, $\binom{8}{3} = 56$ ways to choose 3 things from 6 when repetitions are allowed. Gambling was officially prohibited; yet these 56 ways became rather well known. In about A.D. 965, Bishop Wibold of Cambrai in northern France devised a game called Ludus Clericalis, so that members of the clergy could enjoy rolling dice while remaining pious. His idea was to associate each possible roll with one of 56 virtues, according to the following table:

![Wibold's table of 56 virtues associated with dice rolls](../../assets/vol4a/fig_p493_wibold_virtues.png)

| Roll | Virtue | Roll | Virtue | Roll | Virtue | Roll | Virtue |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ⚀⚀⚀ | love | ⚀⚂⚅ | perseverance | ⚁⚂⚄ | hospitality | ⚂⚃⚅ | mortification |
| ⚀⚀⚁ | faith | ⚀⚃⚃ | kindness | ⚁⚂⚅ | economy | ⚂⚄⚄ | innocence |
| ⚀⚀⚂ | hope | ⚀⚃⚄ | modesty | ⚁⚃⚃ | patience | ⚂⚄⚅ | contrition |
| ⚀⚀⚃ | justice | ⚀⚃⚅ | resignation | ⚁⚃⚄ | zeal | ⚂⚅⚅ | confession |
| ⚀⚀⚄ | prudence | ⚀⚄⚄ | gentleness | ⚁⚃⚅ | poverty | ⚃⚃⚃ | maturity |
| ⚀⚀⚅ | temperance | ⚀⚄⚅ | generosity | ⚁⚄⚄ | softness | ⚃⚃⚄ | solicitude |
| ⚀⚁⚁ | courage | ⚀⚅⚅ | wisdom | ⚁⚄⚅ | virginity | ⚃⚃⚅ | constancy |
| ⚀⚁⚂ | peace | ⚁⚁⚁ | remorse | ⚁⚅⚅ | respect | ⚃⚄⚄ | intelligence |
| ⚀⚁⚃ | chastity | ⚁⚁⚂ | joy | ⚂⚂⚂ | piety | ⚃⚄⚅ | sighing |
| ⚀⚁⚄ | mercy | ⚁⚁⚃ | sobriety | ⚂⚂⚃ | indulgence | ⚃⚅⚅ | weeping |
| ⚀⚁⚅ | obedience | ⚁⚁⚄ | satisfaction | ⚂⚂⚄ | prayer | ⚄⚄⚄ | cheerfulness |
| ⚀⚂⚂ | fear | ⚁⚁⚅ | sweetness | ⚂⚂⚅ | affection | ⚄⚄⚅ | compassion |
| ⚀⚂⚃ | foresight | ⚁⚂⚂ | cleverness | ⚂⚃⚃ | judgment | ⚄⚅⚅ | self-control |
| ⚀⚂⚄ | discretion | ⚁⚂⚃ | simplicity | ⚂⚃⚄ | vigilance | ⚅⚅⚅ | humility |

Players took turns, and the first to roll each virtue acquired it. After all possibilities had arisen, the most virtuous player won. Wibold noted that love (*caritas*) is the best virtue of all. He gave a complicated scoring system by which two virtues could be combined if the sum of pips on all six of their dice was 21; for

<!-- [Vol. 4A | Book Page 494 | PDF Page 511] -->
<a id="page-494"></a>

example, love $+$ humility or chastity $+$ intelligence could be paired in this way, and such combinations ranked above any individual virtue. He also considered more complex variants of the game in which vowels appeared on the dice instead of spots, so that virtues could be claimed if their vowels were thrown.

Wibold's table of virtues was presented in lexicographic order, as above, when it was first described by Baldéric in his *Chronicon Cameracense*, about 150 years later. [*Patrologia Latina* **134** (Paris: 1884), 1007–1016.] But another medieval manuscript presented the possible dice rolls in quite a different order:

![Eq. (12): Medieval manuscript listing of 56 three-dice rolls](../../assets/vol4a/fig_p494_eq12_dice.png)

$$\begin{array}{ccccccc}
\text{⚅⚅⚅} & \text{⚄⚄⚄} & \text{⚃⚃⚃} & \text{⚂⚂⚂} & \text{⚁⚁⚁} & \text{⚀⚀⚀} & \text{⚅⚅⚄} \\
\text{⚅⚅⚃} & \text{⚅⚅⚂} & \text{⚅⚅⚁} & \text{⚅⚅⚀} & \text{⚄⚄⚅} & \text{⚄⚄⚃} & \text{⚄⚄⚂} \\
\text{⚄⚄⚁} & \text{⚄⚄⚀} & \text{⚃⚃⚅} & \text{⚃⚃⚄} & \text{⚃⚃⚂} & \text{⚃⚃⚁} & \text{⚃⚃⚀} \\
\text{⚂⚂⚅} & \text{⚂⚂⚄} & \text{⚂⚂⚃} & \text{⚂⚂⚁} & \text{⚂⚂⚀} & \text{⚁⚁⚅} & \text{⚁⚁⚄} \\
\text{⚁⚁⚃} & \text{⚁⚁⚂} & \text{⚁⚁⚀} & \text{⚀⚀⚅} & \text{⚀⚀⚄} & \text{⚀⚀⚃} & \text{⚀⚀⚂} \\
\text{⚀⚀⚁} & \text{⚅⚄⚃} & \text{⚄⚃⚂} & \text{⚃⚂⚁} & \text{⚂⚁⚀} & \text{⚅⚃⚁} & \text{⚅⚃⚀} \\
\text{⚅⚂⚀} & \text{⚄⚂⚀} & \text{⚅⚄⚂} & \text{⚅⚄⚁} & \text{⚅⚄⚀} & \text{⚅⚁⚀} & \text{⚄⚁⚀} \\
\text{⚃⚁⚀} & \text{⚄⚃⚁} & \text{⚄⚃⚀} & \text{⚅⚃⚂} & \text{⚃⚂⚀} & \text{⚅⚂⚁} & \text{⚄⚂⚁}
\end{array} \tag{12}$$

In this case the author knew how to deal with repeated values, but had a very complicated, ad hoc way to handle the cases in which all dice were different. [See D. R. Bellhouse, *International Statistical Review* **68** (2000), 123–136.]

An amusing poem entitled "Chaunce of the Dyse," attributed to John Lydgate, was written in the early 1400s for use at parties. Its opening verses invite each person to throw three dice; then the remaining verses, which are indexed in decreasing lexicographic order from ⚅⚅⚅ to ⚅⚅⚄ to $\cdots$ to ⚀⚀⚀, give 56 character sketches that light-heartedly describe the thrower. [The full text was published by E. P. Hammond in *Englische Studien* **59** (1925), 1–16; a translation into modern English would be desirable.]

> *I pray to god that euery wight may caste*  
> *Vpon three dyse ryght as is in hys herte*  
> *Whether he be rechelesse or stedfaste*  
> *So moote he lawghen outher elles smerte*  
> *He that is gilty his lyfe to converte*  
> *They that in trouthe haue suffred many a throwe*  
> *Moote ther chaunce fal as they moote be knowe.*  
> — *The Chaunce of the Dyse* (c 1410)

**Ramon Llull.** Significant ripples of combinatorial concepts also emanated from an energetic and quixotic Catalan poet, novelist, encyclopedist, educator, mystic, and missionary named Ramon Llull (c. 1232–1316). Llull's approach to knowledge was essentially to identify basic principles and then to contemplate combining them in all possible ways.

For example, one chapter in his *Ars Compendiosa Inveniendi Veritatem* (c. 1274) began by enumerating sixteen attributes of God: Goodness, greatness, eternity, power, wisdom, love, virtue, truth, glory, perfection, justice, generosity, mercy, humility, sovereignty, and patience. Then Llull wrote $\binom{16}{2} = 120$ short essays of about 80 words each, considering God's goodness as related to greatness,

<!-- [Vol. 4A | Book Page 495 | PDF Page 512] -->
<a id="page-495"></a>

God's goodness as related to eternity, and so on, ending with God's sovereignty as related to patience. In another chapter he considered seven virtues (faith, hope, charity, justice, prudence, fortitude, temperance) and seven vices (gluttony, lust, greed, sloth, pride, envy, anger), with $\binom{14}{2} = 91$ subchapters to deal with each pair in turn. Other chapters were systematically divided in a similar way, into $\binom{8}{2} = 28$, $\binom{15}{2} = 105$, $\binom{4}{2} = 6$, and $\binom{16}{2} = 120$ subsections. (One wonders what might have happened if he had been familiar with Wibold's list of 56 virtues; would he have produced commentaries on all $\binom{56}{2} = 1540$ of their pairs?)

![Fig. 64. Illustrations in a manuscript presented by Ramon Llull to the doge of Venice in 1280.](../../assets/vol4a/fig64_llull_doge.png)

**Fig. 64.** Illustrations in a manuscript presented by Ramon Llull to the doge of Venice in 1280. [From his *Ars Demonstrativa*, Biblioteca Marciana, VI 200, folio $3^{\text{v}}$.]

Llull illustrated his methodology by drawing circular diagrams like those in Figure 64. The left-hand circle in this illustration, *Deus*, names sixteen divine attributes — essentially the same sixteen listed earlier, except that love (*amor*) was now called will (*voluntas*), and the final four were now respectively simplicity, rank, mercy, and sovereignty. Each attribute is assigned a code letter, and the illustration depicts their interrelations as the complete graph $K_{16}$ on vertices $(\text{B}, \text{C}, \text{D}, \text{E}, \text{F}, \text{G}, \text{H}, \text{I}, \text{K}, \text{L}, \text{M}, \text{N}, \text{O}, \text{P}, \text{Q}, \text{R})$. The right-hand figure, *virtutes et vitia*, shows the seven virtues $(b, c, d, e, f, g, h)$ interleaved with the seven vices $(i, k, l, m, n, o, p)$; in the original manuscript virtues appeared in blue ink while vices appeared in red. Notice that in this case his illustration depicted two independent complete graphs $K_7$, one of each color. (He no longer bothered to compare each individual virtue with each individual vice, since every virtue was clearly better than every vice.)

Llull used the same approach to write about medicine: Instead of juxtaposing theological concepts, his *Liber Principiorum Medicinæ* (c. 1275) considered combinations of symptoms and treatments. And he also wrote books

<!-- [Vol. 4A | Book Page 496 | PDF Page 513] -->
<a id="page-496"></a>

![Fig. 65. Llullian illustrations from a manuscript presented to the queen of France, c. 1325.](../../assets/vol4a/fig65_llull_queen.png)

**Fig. 65.** Llullian illustrations from a manuscript presented to the queen of France, c. 1325. [Badische Landesbibliothek Karlsruhe, Codex St. Peter perg. 92, folios $28^{\text{v}}$ and $39^{\text{v}}$.]

on philosophy, logic, jurisprudence, astrology, zoology, geometry, rhetoric, and chivalry — more than 200 works in all. It must be admitted, however, that much of this material was highly repetitive; modern data compression techniques would probably reduce Llull's output to a size much less than that of, say, Aristotle.

He eventually decided to simplify his system by working primarily with groups of nine things. See, for example, Fig. 65, where circle A now lists only the first nine of God's attributes $(\text{B}, \text{C}, \text{D}, \text{E}, \text{F}, \text{G}, \text{H}, \text{I}, \text{K})$. The $\binom{9}{2} = 36$ associated pairs $(\text{BC}, \text{BD}, \dots, \text{IK})$ appear in the stairstep chart at the right of that circle. By adding two more virtues, namely patience and compassion — as well as two more vices, namely lying and inconsistency — he could treat virtues vis-à-vis virtues and vices vis-à-vis vices with the same chart. He also proposed using the same chart to carry out an interesting scheme for voting, in an election with nine candidates [see I. McLean and J. London, *Studia Lulliana* **32** (1992), 21–37].

The encircled triangles at the lower left of Fig. 65 illustrate another key aspect of Llull's approach. Triangle $(\text{B}, \text{C}, \text{D})$ stands for $(\text{difference}, \text{concordance}, \text{contrariness})$; triangle $(\text{E}, \text{F}, \text{G})$ stands for $(\text{beginning}, \text{middle}, \text{ending})$; and triangle $(\text{H}, \text{I}, \text{K})$ stands for $(\text{greater}, \text{equal}, \text{less})$. These three interleaved appearances of $K_3$ represent three kinds of three-valued logic. Llull had experimented earlier with other such triplets, notably '$(\text{true}, \text{unknown}, \text{false})$'. We can get an idea

<!-- [Vol. 4A | Book Page 497 | PDF Page 514] -->
<a id="page-497"></a>

of how he used the triangles by considering how he dealt with combinations of the four basic elements (earth, air, fire, water): All four elements are different; earth is concordant with fire, which concords with air, which concords with water, which concords with earth; earth is contrary to air, and fire is contrary to water; these considerations complete an analysis with respect to triangle $(\text{B}, \text{C}, \text{D})$. Turning to triangle $(\text{E}, \text{F}, \text{G})$, he noted that various processes in nature begin with one element dominating another; then a transition or middle state occurs, until a goal is reached, like air becoming warm. For triangle $(\text{H}, \text{I}, \text{K})$ he said that in general we have $\text{fire} > \text{air} > \text{water} > \text{earth}$ with respect to their "spheres," their "velocities," and their "nobilities"; nevertheless we also have, for example, $\text{air} > \text{fire}$ with respect to supporting life, while air and fire have equal value when they are working together.

Llull provided the vertical table at the right of Fig. 65 as a further aid. (See exercise 11 below.) He also introduced movable concentric wheels, labeled with the letters $(\text{B}, \text{C}, \text{D}, \text{E}, \text{F}, \text{G}, \text{H}, \text{I}, \text{K})$ and with other names, so that many things could be contemplated simultaneously. In this way a faithful practitioner of the Llullian art could be sure to have all the bases covered. [Llull may have seen similar wheels that were used in nearby Jewish communities; see M. Idel, *J. Warburg and Courtauld Institutes* **51** (1988), 170–174 and plates 16–17.]

Several centuries later, Athanasius Kircher published an extension of Llull's system as part of a large tome entitled *Ars Magna Sciendi sive Combinatoria* (Amsterdam: 1669), with five movable wheels accompanying page 173 of that book. Kircher also extended Llull's repertoire of complete graphs $K_n$ by providing illustrations of complete *bipartite* graphs $K_{m,n}$; for example, Fig. 66 is taken from page 171 of Kircher's book, and his page 170 contains a glorious picture of $K_{18,18}$.

![Fig. 66. K_{9,9} as presented by Athanasius Kircher in 1669.](../../assets/vol4a/fig66_kircher_k99.png)

**Fig. 66.** $K_{9,9}$ as presented by Athanasius Kircher in 1669.

> *It is an investigative and inventive art.*  
> *When ideas are combined in all possible ways,*  
> *the new combinations start the mind thinking along novel channels*  
> *and one is led to discover fresh truths and arguments.*  
> — MARTIN GARDNER, *Logic Machines and Diagrams* (1958)

The most extensive modern development of Llull-like methods is perhaps *The Schillinger System of Musical Composition* by Joseph Schillinger (New York:

<!-- [Vol. 4A | Book Page 498 | PDF Page 515] -->
<a id="page-498"></a>

Carl Fischer, 1946), a remarkable two-volume work that presents theories of rhythm, melody, harmony, counterpoint, composition, orchestration, etc., from a combinatorial perspective. On page 56, for example, Schillinger lists the 24 permutations of $\{a, b, c, d\}$ in the Gray-code order of plain changes (Algorithm 7.2.1.2P); then on page 57 he applies them not to pitches but rather to rhythms, to the durations of notes. On page 364 he exhibits the symmetrical cycle

$$(2, 0, 3, 4, 2, 5, 6, 4, 0, 1, 6, 2, 3, 1, 4, 5, 3, 6, 0, 5, 1), \tag{13}$$

a universal cycle of 2-combinations for the seven objects $\{0, 1, 2, 3, 4, 5, 6\}$; in other words, $(13)$ is an Eulerian trail in $K_7$: All $\binom{7}{2} = 21$ pairs of digits occur exactly once. Such patterns are grist for a composer's mill. But we can be grateful that Schillinger's better students (like George Gershwin) did not commit themselves entirely to a strictly mathematical sense of aesthetics.

**Tacquet, van Schooten, and Izquierdo.** Three additional books related to our story were published during the 1650s. André Tacquet wrote a popular text, *Arithmeticæ Theoria et Praxis* (Louvain: 1656), that was reprinted and revised often during the next fifty years. Near the end, on pages 376 and 377, he gave a procedure for listing combinations two at a time, then three at a time, etc.

Frans van Schooten's *Exercitationes Mathematicæ* (Leiden: 1657) was more advanced. On page 373 he listed all combinations in an appealing layout

$$\begin{array}{c}
a \\
\overline{b.\enspace ab} \\
\overline{c.\enspace ac.\enspace bc.\enspace abc} \\
\overline{d.\enspace ad.\enspace bd.\enspace abd.\enspace cd.\enspace acd.\enspace bcd.\enspace abcd}
\end{array} \tag{14}$$

and he proceeded on the next few pages to extend this pattern to the letters $e$, $f$, $g$, $h$, $i$, $k$, "et sic in infinitum." On page 376 he observed that one can replace $(a, b, c, d)$ by $(2, 3, 5, 7)$ in $(14)$ to get the divisors of 210 that exceed unity:

$$\begin{array}{c}
2 \\
\overline{3\enspace 6} \\
\overline{5\enspace 10\enspace 15\enspace 30} \\
\overline{7\enspace 14\enspace 21\enspace 42\enspace 35\enspace 70\enspace 105\enspace 210}
\end{array} \tag{15}$$

And on the following page he extended the idea to

$$\begin{array}{c}
a \\
\overline{a.\enspace aa} \\
\overline{b.\enspace ab.\enspace aab} \\
\overline{c.\enspace ac.\enspace aac.\enspace bc.\enspace abc.\enspace aabc}
\end{array} \tag{16}$$

thereby allowing two $a$'s. He didn't really understand this extension, though; his next example

$$\begin{array}{c}
a \\
\overline{a.\enspace aa} \\
\overline{a.\enspace aaa} \\
\overline{b.\enspace ab.\enspace aab.\enspace aaab} \\
\overline{b.\enspace bb.\enspace abb.\enspace aabb.\enspace aaabb}
\end{array} \tag{17}$$

was botched, indicating the limits of his knowledge at the time. (See exercise 13.)

<!-- [Vol. 4A | Book Page 499 | PDF Page 516] -->
<a id="page-499"></a>

On page 411 van Schooten observed that the weights $(a, b, c, d) = (1, 2, 4, 8)$ could be assigned in $(14)$, leading to

$$\begin{array}{c}
1 \\
\overline{2\enspace 3} \\
\overline{4\enspace 5\enspace 6\enspace 7} \\
\overline{8\enspace 9\enspace 10\enspace 11\enspace 12\enspace 13\enspace 14\enspace 15}
\end{array} \tag{18}$$

after addition. But he didn't see the connection with radix-2 numbers.

Sebastián Izquierdo's two-volume work *Pharus Scientiarum* (Lyon: 1659), "The Lighthouse of Science," included a nicely organized discussion of combinatorics entitled Disputatio 29, *De Combinatione*. He gave a detailed discussion of four key parts of Stanley's Twelvefold Way, namely the $n$-tuples, $n$-variations, $n$-multicombinations, and $n$-combinations of $m$ objects that appear in the first two rows and the first two columns of Table 7.2.1.4–1.

In Sections 81–84 of *De Combinatione* he listed all combinations of $m$ letters taken $n$ at a time, for $2 \le n \le 5$ and $n \le m \le 9$, always in lexicographic order; he also tabulated them for $m = 10$ and $20$ in the cases $n = 2$ and $3$. But when he listed the $m^{\underline{n}}$ *variations* of $m$ things taken $n$ at a time, he chose a more complicated ordering (see exercise 14).

Izquierdo was first to discover the formula $\binom{m+n-1}{n}$ for combinations of $m$ things taken $n$ at a time with unlimited repetition; this rule appeared in §48–§51 of his work. But in §105, when he attempted to list all such combinations in the case $n = 3$, he didn't know that there was a simple way to do it. In fact, his listing of the 56 cases for $m = 6$ was rather like the old, awkward ordering of $(12)$.

Combinations with repetition were not well understood until James Bernoulli's *Ars Conjectandi*, "The Art of Guessing," came out in 1713. In Part 2, Chapter 5, Bernoulli simply listed the possibilities in lexicographic order, and showed that the formula $\binom{m+n-1}{n}$ follows by induction as an easy consequence. [Niccolò Tartaglia had, incidentally, come close to discovering this formula in his *General trattato di numeri, et misure* **2** (Venice: 1556), $17^{\text{r}}$ and $69^{\text{v}}$; so had the Maghrebi mathematician Ibn Mun'im in his 13th-century *Fiqh al-Ḥisāb*.]

**The null case.** Before we conclude our discussion of early work on combinations, we should not forget a small yet noble step taken by John Wallis on page 110 of his *Discourse of Combinations* (1685), where he specifically considered the combination of $m$ things taken $0$ at a time: "It is manifest, That, if we would *take None*, that is, if we would *leave All*; there can be but one case thereof, what ever be the Number of things exposed." Furthermore, on page 113, he knew that $\binom{0}{0} = 1$: "(for, here, to take all, or to leave all, is but one and the same case)."

However, when he gave a table of $n!$ for $n \le 24$, he did not go so far as to point out that $0! = 1$, or that there is exactly one permutation of the empty set.

**The work of Nārāyaṇa.** A remarkable monograph entitled *Gaṇita Kaumudī* ("Lotus Delight of Calculation"), written by Nārāyaṇa Paṇḍita in 1356, has recently become known in detail to scholars outside of India for the first time, thanks to an English translation by Parmanand Singh [*Gaṇita Bhāratī* **20** (1998), 25–82; **21** (1999), 10–73; **22** (2000), 19–85; **23** (2001), 18–82; **24** (2002), 35–98];

<!-- [Vol. 4A | Book Page 500 | PDF Page 517] -->
<a id="page-500"></a>

see also the Ph.D. thesis of Takanori Kusuba, Brown University (1993). Chapter 13 of Nārāyaṇa's work, subtitled *Aṅka Pāśa* ("Concatenation of Numbers"), was devoted to combinatorial generation. Indeed, although the 97 "sutras" of this chapter were rather cryptic, they presented a comprehensive theory of the subject that anticipated developments in the rest of the world by several hundred years.

For example, Nārāyaṇa dealt with permutation generation in sutras 49–55a, where he gave algorithms to list all permutations of a set in decreasing colex order, together with algorithms to rank a given permutation and to unrank a given serial number. These algorithms had appeared more than a century earlier in the well-known work *Saṅgītaratnākara* ("Jewel-Mine of Music") by Śārṅgadeva, §1.4.60–71, who thereby had essentially discovered the factorial representation of positive integers. Nārāyaṇa went on in sutras 57–60 to extend Śārṅgadeva's algorithms so that general multisets could readily be permuted; for example, he listed the permutations of $\{1, 1, 2, 4\}$ as

$$1124,\enspace 1214,\enspace 2114,\enspace 1142,\enspace 1412,\enspace 4112,\enspace 1241,\enspace 2141,\enspace 1421,\enspace 4121,\enspace 2411,\enspace 4211,$$

again in decreasing colex order.

Nārāyaṇa's sutras 88–92 dealt with systematic generation of combinations. Besides illustrating the combinations of $\{1, \dots, 8\}$ taken 3 at a time, namely

$$(678,\enspace 578,\enspace 478,\enspace \dots,\enspace 134,\enspace 124,\enspace 123),$$

he also considered a bit-string representation of these combinations in the reverse order (*increasing* colex), extending a 10th-century method of Bhaṭṭotpala:

$$(11100000,\enspace 11010000,\enspace 10110000,\enspace \dots,\enspace 00010011,\enspace 00001011,\enspace 00000111).$$

He almost, but not quite, discovered Theorem 7.2.1.3L.

**Permutable poetry.** Let's turn now to a curious question that attracted the attention of several prominent mathematicians in the seventeenth century, because it sheds considerable light on the state of combinatorial knowledge in Europe at that time. A Jesuit priest named Bernard Bauhuis had composed a famous one-line tribute to the Virgin Mary, in Latin hexameter:

$$\text{Tot tibi sunt dotes, Virgo, quot sidera cælo.} \tag{19}$$

["Thou hast as many virtues, O Virgin, as there are stars in heaven"; see his *Epigrammatum Libri V* (Cologne: 1615), 49.] His verse inspired Erycius Puteanus, a professor at the University of Louvain, to write a book entitled *Pietatis Thaumata* (Antwerp: 1617), presenting 1022 permutations of Bauhuis's words. For example, Puteanus wrote

$$\begin{array}{r@{\quad}l}
{\scriptstyle 107} & \text{Tot dotes tibi, quot cælo sunt sidera, Virgo.} \\
{\scriptstyle 270} & \text{Dotes tot, cælo sunt sidera quot, tibi Virgo.} \\
{\scriptstyle 329} & \text{Dotes, cælo sunt quot sidera, Virgo tibi tot.} \\
{\scriptstyle 384} & \text{Sidera quot cælo, tot sunt Virgo tibi dotes.} \\
{\scriptstyle 725} & \text{Quot cælo sunt sidera, tot Virgo tibi dotes.} \\
{\scriptstyle 949} & \text{Sunt dotes Virgo, quot sidera, tot tibi cælo.} \\
{\scriptstyle 1022} & \text{Sunt cælo tot Virgo tibi, quot sidera, dotes.}
\end{array} \tag{20}$$

<!-- [Vol. 4A | Book Page 501 | PDF Page 518] -->
<a id="page-501"></a>

He stopped at 1022, because 1022 was the number of visible stars in Ptolemy's well-known catalog of the heavens.

The idea of permuting words in this way was well known at the time; such wordplay was what Julius Scaliger had called "Proteus verses" in his *Poetices Libri Septem* (Lyon: 1561), Book 2, Chapter 30. The Latin language lends itself to permutations like $(20)$, because Latin word endings tend to define the function of each noun, making the relative word order much less important to the meaning of a sentence than it is in English. Puteanus did state, however, that he had specifically avoided unsuitable permutations such as

$$\text{Sidera tot cælo, Virgo, quot sunt tibi dotes,} \tag{21}$$

because they would place an *upper* bound on the Virgin's virtues rather than a lower bound. [See pages 12 and 103 of his book.]

Of course there are $8! = 40{,}320$ ways to permute the words of $(19)$. But that wasn't the point; most of those ways don't "scan." Each of Puteanus's 1022 verses obeyed the strict rules of classical *hexameter*, the rules that had been followed by Greek and Latin poets since the days of Homer and Vergil, namely:

i) Each word consists of syllables that are either long ($-$) or short ($\smile$).
ii) The syllables of each line belong to one of 32 patterns,

$$\left\{\begin{matrix} - \smile \smile \\ - - \end{matrix}\right\} \left\{\begin{matrix} - \smile \smile \\ - - \end{matrix}\right\} \left\{\begin{matrix} - \smile \smile \\ - - \end{matrix}\right\} \left\{\begin{matrix} - \smile \smile \\ - - \end{matrix}\right\} - \smile \smile \left\{\begin{matrix} - \smile \\ - - \end{matrix}\right\}. \tag{22}$$

In other words there are six metrical feet, where each of the first four is either a dactyl or a spondee in the terminology of $(5)$; the fifth foot should be a dactyl, and the last is either trochee or spondee.

The rules for long versus short syllables in Latin poetry are somewhat tricky in general, but the eight words of Bauhuis's verse can be characterized by the following patterns:

$$\begin{aligned}
\text{tot} &= -,\enspace \text{tibi} = \left\{\begin{matrix} \smile \smile \\ \smile - \end{matrix}\right\},\enspace \text{sunt} = -,\enspace \text{dotes} = - -, \\
&\qquad \text{Virgo} = \left\{\begin{matrix} - \smile \\ - - \end{matrix}\right\},\enspace \text{quot} = -,\enspace \text{sidera} = - \smile \smile,\enspace \text{cælo} = - -.
\end{aligned} \tag{23}$$

Notice that poets had two choices when they used the words 'tibi' or 'Virgo'. Thus, for example, $(19)$ fits the hexameter pattern

$$\overset{-}{\text{Tot}}\enspace \overset{\smile}{\text{ti-}}\overset{\smile}{\text{bi}}\quad \overset{-}{\text{sunt}}\enspace \overset{-}{\text{do-}}\quad \overset{-}{\text{tes,}}\enspace \overset{-}{\text{Vir-}}\quad \overset{-}{\text{go,}}\enspace \overset{-}{\text{quot}}\quad \overset{-}{\text{si-}}\overset{\smile}{\text{de-}}\overset{\smile}{\text{ra}}\quad \overset{-}{\text{cæ-}}\overset{-}{\text{lo.}} \tag{24}$$

(Dactyl, spondee, spondee, spondee, dactyl, spondee; "dum-diddy dum-dum dum-dum dum-dum dum-diddy dum-dum." The commas represent slight pauses, called "cæsuras," when the words are read; they don't concern us here, although Puteanus inserted them carefully into each of his 1022 permutations.)

A natural question now arises: If we permute Bauhuis's words at random, what are the odds that they scan? In other words, how many of the permutations obey rules (i) and (ii), given the syllable patterns in $(23)$? G. W. Leibniz raised

<!-- [Vol. 4A | Book Page 502 | PDF Page 519] -->
<a id="page-502"></a>

this question, among others, in his *Dissertatio de Arte Combinatoria* (1666), a work published when he was applying for a position at the University of Leipzig. At this time Leibniz was just 19 years old, largely self-taught, and his understanding of combinatorics was quite limited; for example, he believed that there are 600 permutations of $\{\text{ut}, \text{ut}, \text{re}, \text{mi}, \text{fa}, \text{sol}\}$ and 480 of $\{\text{ut}, \text{ut}, \text{re}, \text{re}, \text{mi}, \text{fa}\}$, and he even stated that $(22)$ represents 76 possibilities instead of 32. [See §5 and §8 in his Problem 6.]

But Leibniz did realize that it would be worthwhile to develop general methods for counting all permutations that are "useful," in situations when many permutations are "useless." He considered several examples of Proteus verses, enumerating some of the simpler ones correctly but making many errors when the words were complicated. Although he mentioned Puteanus's work, he didn't attempt to enumerate the scannable permutations of $(19)$.

A much more successful approach was introduced a few years later by Jean Prestet in his *Élémens des Mathématiques* (Paris: 1675), 342–438. Prestet gave a clear exposition leading to the conclusion that exactly 2196 permutations of Bauhuis's verse would yield a proper hexameter. However, he soon realized that he had forgotten to count quite a few cases — including those numbered 270, 384, and 725 in $(20)$. So he completely rewrote this material when he published *Nouveaux Élémens des Mathématiques* in 1689. Pages 127–133 of Prestet's new book were devoted to showing that the true number of scannable permutations was 3276, almost 50% larger than his previous total.

Meanwhile John Wallis had treated the problem in his *Discourse of Combinations* (London: 1685), 118–119, published as a supplement to his *Treatise of Algebra*. After explaining why he believed the correct number to be 3096, Wallis admitted that he may have overlooked some possibilities and/or counted some cases more than once; "but I do not, at present, discern either the one and other."

An anonymous reviewer of Wallis's work remarked that the true number of metrically correct permutations was actually 2580 — but he gave no proof [*Acta Eruditorum* **5** (1686), 289]. The reviewer was almost certainly G. W. Leibniz himself, although no clue to the reasoning behind the number 2580 has been found among Leibniz's voluminous unpublished notes.

Finally James Bernoulli entered the picture. In his inaugural lecture as Dean of Philosophy at the University of Basel, 1692, he mentioned the tot-tibi enumeration problem and stated that a careful analysis is necessary to obtain the correct answer — which, he said, was $3312(!)$. His proof appeared posthumously in the first edition of his *Ars Conjectandi* (1713), 79–81. [Those pages were, incidentally, omitted from later editions of that famous book, and from his collected works, because he didn't actually intend them for publication; a proofreader had inserted them by mistake. See *Die Werke von Jakob Bernoulli* **3** (Basel: Birkhäuser, 1975), 78, 98–106, 108, 154–155.]

So who was right? Are there 2196 scannable permutations, or 3276, or 3096, or 2580, or 3312? W. A. Whitworth and W. E. Hartley considered the question anew in *The Mathematical Gazette* **2** (1902), 227–228, where they each presented elegant arguments and concluded that the true total was in fact none of the

<!-- [Vol. 4A | Book Page 503 | PDF Page 520] -->
<a id="page-503"></a>

above. Their joint answer, 2880, represented the first time that any two mathematicians had independently come to the same conclusion about this problem.

But exercises 21 and 22, below, reveal the truth: Bernoulli is vindicated, and everybody else was wrong. Moreover, a study of Bernoulli's systematic and carefully indented 3-page derivation indicates that he was successful chiefly because he adhered faithfully to a discipline that we now call the *backtrack method*. We shall study the backtrack method thoroughly in Section 7.2.2, where we will also see that the tot-tibi question is readily solved as a special case of the *exact cover problem*.

> *Even the wisest and most prudent people often suffer from*  
> *what Logicians call* insufficient enumeration of cases.  
> — JAMES BERNOULLI (1692)

**Set partitions.** The partitions of a set seem to have been studied first in Japan, where a parlor game called *genji-ko* ("Genji incense") became popular among upperclass people about A.D. 1500. The host of a gathering would secretly select five packets of incense, some of which might be identical, and he would burn them one at a time. The guests would try to discern which of the scents were the same and which were different; in other words, they would try to guess which of the $\varpi_5 = 52$ partitions of $\{1, 2, 3, 4, 5\}$ had been chosen by their host.

![Fig. 67. Diagrams used to represent set partitions in 16th century Japan.](../../assets/vol4a/fig67_genjiko_3.png)

**Fig. 67.** Diagrams used to represent set partitions in 16th century Japan. [From a copy in the collection of Tamaki Yano at Saitama University.]

Soon it became customary to represent the 52 possible outcomes by diagrams like those in Fig. 67. For example, the uppermost diagram of that illustration, when read from right to left, would indicate that the first two scents are identical and so are the last three; thus the partition is $12|345$. The other two diagrams, similarly, are pictorial ways to represent the respective partitions $124|35$ and $1|24|35$. As an aid to memory, each of the 52 patterns was named after a chapter of Lady Murasaki's famous 11th-century *Tale of Genji*, according to the following sequence [*Encyclopedia Japonicæ* (Tokyo: Sanseido, 1910), 1299]:

![Eq. (25): The 52 genji-ko incense diagrams](../../assets/vol4a/fig_p503_eq25_genjiko_52.png)

$$\text{[See diagram (25) above]} \tag{25}$$

(Once again, as we've seen in many other examples, the possibilities were not arranged in any particularly logical order.)


<!-- [Vol. 4A | Book Page 504 | PDF Page 521] -->
<a id="page-504"></a>

The appealing nature of these genji-ko patterns led many families to adopt them as heraldic crests. For example, the following stylized variants of $(25)$ were found in standard catalogs of kimono patterns early in the 20th century:

![Stylized kimono crest variants of the 52 genji-ko patterns](../../assets/vol4a/fig_p504_kimono_genjiko.png)

[See Fumie Adachi, *Japanese Design Motifs* (New York: Dover, 1972), 150–153.]

Early in the 1700s, Takakazu Seki and his students began to investigate the number of set partitions $\varpi_n$ for arbitrary $n$, inspired by the known result that $\varpi_5 = 52$. Yoshisuke Matsunaga found formulas for the number of set partitions when there are $k_j$ subsets of size $n_j$ for $1 \le j \le t$, with $k_1 n_1 + \dots + k_t n_t = n$ (see the answer to exercise 1.2.5–21). He also discovered the basic recurrence relation 7.2.1.5–(14), namely

$$\varpi_{n+1} = \binom{n}{0} \varpi_n + \binom{n}{1} \varpi_{n-1} + \binom{n}{2} \varpi_{n-2} + \dots + \binom{n}{n} \varpi_0, \tag{26}$$

by which the values of $\varpi_n$ can readily be computed.

Matsunaga's discoveries remained unpublished until Yoriyuki Arima's book *Shūki Sanpō* came out in 1769. Problem 56 of that book asked the reader to solve the equation "$\varpi_n = 678570$" for $n$; and Arima's answer, worked out in detail (with credit duly given to Matsunaga), was $n = 11$.

Shortly afterwards, Masanobu Saka studied the number $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ of ways that an $n$-set can be partitioned into $k$ subsets, in his work *Sanpō-Gakkai* (1782). He discovered the recurrence formula

$$\left\{\begin{matrix} n + 1 \\ k \end{matrix}\right\} = k \left\{\begin{matrix} n \\ k \end{matrix}\right\} + \left\{\begin{matrix} n \\ k - 1 \end{matrix}\right\}, \tag{27}$$

and tabulated the results for $n \le 11$. James Stirling, in his *Methodus Differentialis* (1730), had discovered the numbers $\left\{\begin{matrix} n \\ k \end{matrix}\right\}$ in a purely algebraic context; thus Saka was the first person to realize their combinatorial significance.

An interesting algorithm for listing set partitions was subsequently devised by Toshiaki Honda (see exercise 24). Further details about genji-ko and its relation to the history of mathematics can be found in Japanese articles by Tamaki Yano, *Sugaku Seminar* **34**, 11 (Nov. 1995), 58–61; **34**, 12 (Dec. 1995), 56–60.

Set partitions remained virtually unknown in Europe until much later, except for three isolated incidents. First, George and/or Richard Puttenham published *The Arte of English Poesie* in 1589, and pages 70–72 of that book

<!-- [Vol. 4A | Book Page 505 | PDF Page 522] -->
<a id="page-505"></a>

contain diagrams similar to those of genji-ko. For example, the seven diagrams

![Eq. (28): Puttenham's seven diagrams for 5-line poem rhyme schemes](../../assets/vol4a/fig_p505_eq28_puttenham.png)

$$\text{[See diagram (28) above]} \tag{28}$$

were used to illustrate possible rhyme schemes for 5-line poems, "whereof some of them be harsher and unpleasaunter to the eare then other some be." But this visually appealing list was incomplete (see exercise 25).

Second, an unpublished manuscript of G. W. Leibniz from the late 1600s shows that he had tried to count the number of ways to partition $\{1, \dots, n\}$ into three or four subsets, but with almost no success. He enumerated $\left\{\begin{matrix} n \\ 2 \end{matrix}\right\}$ by a very cumbersome method, which would not have led him to see readily that $\left\{\begin{matrix} n \\ 2 \end{matrix}\right\} = 2^{n-1} - 1$. He attempted to compute $\left\{\begin{matrix} n \\ 3 \end{matrix}\right\}$ and $\left\{\begin{matrix} n \\ 4 \end{matrix}\right\}$ only for $n \le 5$, and made several numerical slips leading to incorrect answers. [See E. Knobloch, *Studia Leibnitiana Supplementa* **11** (1973), 229–233; **16** (1976), 316–321.]

The third European appearance of set partitions had a completely different character. John Wallis devoted the third chapter of his *Discourse of Combinations* (1685) to questions about "aliquot parts," the proper divisors of numbers, and in particular he studied the set of all ways to factorize a given integer. This question is equivalent to the study of *multiset* partitions; for example, the factorizations of $p^3 q^2 r$ are essentially the same as the partitions of $\{p, p, p, q, q, r\}$, when $p$, $q$, and $r$ are prime numbers. Wallis devised an excellent algorithm for listing all factorizations of a given integer $n$, essentially anticipating Algorithm 7.2.1.5M (see exercise 28). But he didn't investigate the important special cases that arise when $n$ is the power of a prime (equivalent to integer partitions) or when $n$ is squarefree (equivalent to set partitions). Thus, although Wallis was able to solve the more general problem, its complexities paradoxically deflected him from discovering partition numbers, Bell numbers, or Stirling subset numbers, or from devising simple algorithms that would generate integer partitions or set partitions.

**Integer partitions.** Partitions of integers arrived on the scene even more slowly. We saw above that Bishop Wibold (c. 965) knew the partitions of $n$ into exactly three parts $\le 6$. So did Galileo, who wrote a memo about them (c. 1627) and also studied their frequency of occurrence as rolls of three dice. ["Sopra le scoperte de i dadi," in Galileo's *Opere*, Volume 8, 591–594; he listed partitions in decreasing lexicographic order.] Thomas Harriot, in unpublished work a few years earlier, had considered up to six dice [see J. Stedall, *Historia Math.* **34** (2007), 398].

Mersenne listed the partitions of 9 into any number of parts, on page 130 of his *Traitez de la Voix et des Chants* (1636). With each partition $9 = a_1 + \dots + a_k$ he also computed the multinomial coefficient $9!/(a_1! \dots a_k!)$; as we've seen earlier, he was interested in counting various melodies, and he knew for example that there are $9!/(3!3!3!) = 1680$ melodies on the nine notes $\{a, a, a, b, b, b, c, c, c\}$. But he failed to mention the cases $8 + 1$ and $3 + 2 + 1 + 1 + 1 + 1$, probably because he hadn't listed the possibilities in any systematic way.

Leibniz considered two-part partitions in Problem 3 of his *Dissertatio de Arte Combinatoria* (1666), and his unpublished notes show that he subsequently

<!-- [Vol. 4A | Book Page 506 | PDF Page 523] -->
<a id="page-506"></a>

spent considerable time trying to enumerate the partitions that have three or more summands. He called them "discerptions," or (less frequently) "divulsions" — in Latin of course — or sometimes "sections" or "dispersions" or even "partitions." He was interested in them primarily because of their connection with the monomial symmetric functions $\sum x_{i_1}^{a_1} x_{i_2}^{a_2} \dots$. But his many attempts led to almost total failure, except in the case of three summands, when he almost (but not quite) discovered the formula for $\left|\begin{matrix} n \\ 3 \end{matrix}\right|$ in exercise 7.2.1.4–31. For example, he carelessly counted only 21 partitions of 8, forgetting the case $2 + 2 + 2 + 1 + 1$; and he got only 26 for $p(9)$, after missing $3 + 2 + 2 + 2$, $3 + 2 + 2 + 1 + 1$, $2 + 2 + 2 + 1 + 1 + 1$, and $2 + 2 + 1 + 1 + 1 + 1 + 1$ — in spite of the fact that he was trying to list partitions systematically in decreasing lexicographic order. [See E. Knobloch, *Studia Leibnitiana Supplementa* **11** (1973), 91–258; **16** (1976), 255–337; *Historia Mathematica* **1** (1974), 409–430.]

Abraham de Moivre had the first real success with partitions, in his paper "A Method of Raising an infinite Multinomial to any given Power, or Extracting any given Root of the same" [*Philosophical Transactions* **19** (1697), 619–625 and Fig. 5]. He proved that the coefficient of $z^{m+n}$ in $(az + bz^2 + cz^3 + \dots)^m$ has one term for each partition of $n$; for example, the coefficient of $z^{m+6}$ is

$$\begin{aligned}
&\binom{m}{6} a^{m-6} b^6 + 5\binom{m}{5} a^{m-5} b^4 c + 4\binom{m}{4} a^{m-4} b^3 d + 6\binom{m}{4} a^{m-4} b^2 c^2 \\
&\qquad + 3\binom{m}{3} a^{m-3} b^2 e + 6\binom{m}{3} a^{m-3} bcd + 2\binom{m}{2} a^{m-2} bf + \binom{m}{3} a^{m-3} c^3 \\
&\qquad\qquad\qquad\qquad + 2\binom{m}{2} a^{m-2} ce + \binom{m}{2} a^{m-2} d^2 + \binom{m}{1} a^{m-1} g.
\end{aligned} \tag{29}$$

If we set $a = 1$, the term with exponents $b^i c^j d^k e^l \dots$ corresponds to the partition with $i$ 1s, $j$ 2s, $k$ 3s, $l$ 4s, etc. Thus, for example, when $n = 6$ he essentially presented the partitions in the order

$$111111,\enspace 11112,\enspace 1113,\enspace 1122,\enspace 114,\enspace 123,\enspace 15,\enspace 222,\enspace 24,\enspace 33,\enspace 6. \tag{30}$$

He explained how to list the partitions recursively, as follows (but in different language related to his own notation): For $k = 1, 2, \dots, n$, start with $k$ and append the (previously listed) partitions of $n - k$ whose smallest part is $\ge k$.

> *[My solution] was ordered to be published in the Transactions,*  
> *not so much as a matter relating to Play,*  
> *but as containing some general Speculations*  
> *not unworthy to be considered by the Lovers of Truth.*  
> — ABRAHAM DE MOIVRE (1717)

P. R. de Montmort tabulated all partitions of numbers $\le 9$ into $\le 6$ parts in his *Essay d'Analyse sur les Jeux de Hazard* (1708), in connection with dice problems. His partitions were listed in a different order from $(30)$; for example,

$$111111,\enspace 21111,\enspace 2211,\enspace 222,\enspace 3111,\enspace 321,\enspace 33,\enspace 411,\enspace 42,\enspace 51,\enspace 6. \tag{31}$$

He probably was unaware of de Moivre's prior work.

So far almost none of the authors we've been discussing actually bothered to describe the procedures by which they generated combinatorial patterns. We can only infer their methods, or lack thereof, by studying the lists that they actually published. Furthermore, in rare cases such as de Moivre's paper where a

<!-- [Vol. 4A | Book Page 507 | PDF Page 524] -->
<a id="page-507"></a>

tabulation method *was* explicitly described, the author assumed that all patterns for the first cases $1, 2, \dots, n - 1$ had been listed before it was time to tackle the case of order $n$. No method for generating patterns "on the fly," moving directly from one pattern to its successor without looking at auxiliary tables, was actually explained by any of the authors we have encountered, except for Kedāra and Nārāyaṇa. Today's computer programmers naturally prefer methods that are more direct and need little memory.

Roger Joseph Boscovich published the first direct algorithm for partition generation in *Giornale de' Letterati* (Rome, 1747), on pages 393–404 together with two foldout tables facing page 404. His method, which produces for $n = 6$ the respective outputs

$$111111,\enspace 11112,\enspace 1122,\enspace 222,\enspace 1113,\enspace 123,\enspace 33,\enspace 114,\enspace 24,\enspace 15,\enspace 6, \tag{32}$$

generates partitions in precisely the reverse order from which they are visited by Algorithm 7.2.1.4P; and his method would indeed have been featured in Section 7.2.1.4, except for the fact that the reverse order turns out to be slightly easier and faster than the order that he had chosen.

Boscovich published sequels in *Giornale de' Letterati* (Rome, 1748), 12–27 and 84–99, extending his algorithm in two ways. First, he considered generating only partitions whose parts belong to a given set $S$, so that symbolic multinomials with sparse coefficients could be raised to the $m$th power. (He said that the gcd of all elements of $S$ should be 1; in fact, however, his method could fail if $1 \notin S$.) Second, he introduced an algorithm for generating partitions of $n$ into $m$ parts, given $m$ and $n$. Again he was unlucky: A slightly better way to do that task, Algorithm 7.2.1.4H, was found subsequently, diminishing his chances for fame.

**Hindenburg's hype.** The inventor of Algorithm 7.2.1.4H was Carl Friedrich Hindenburg, who also rediscovered Nārāyaṇa's Algorithm 7.2.1.2L, a winning technique for generating multiset permutations. Unfortunately, these small successes led him to believe that he had made revolutionary advances in mathematics — although he did condescend to remark that other people such as de Moivre, Euler, and Lambert had come close to making similar discoveries.

Hindenburg was a prototypical overachiever, extremely energetic if not inspired. He founded or cofounded Germany's first professional journals of mathematics (published 1786–1789 and 1794–1800), and contributed long articles to each. He served several times as academic dean at the University of Leipzig, where he was also the Rector in 1792. If he had been a better mathematician, German mathematics might well have flourished more in Leipzig than in Berlin or Göttingen.

But his first mathematical work, *Beschreibung einer ganz neuen Art, nach einem bekannten Gesetze fortgehende Zahlen durch Abzählen oder Abmessen bequem und sicher zu finden* (Leipzig: 1776), amply foreshadowed what was to come: His "ganz neue" (completely new) idea in that booklet was simply to give combinatorial significance to the digits of numbers written in decimal notation. Incredibly, he concluded his monograph with large foldout sheets that contained

<!-- [Vol. 4A | Book Page 508 | PDF Page 525] -->
<a id="page-508"></a>

a table of the numbers 0000 through 9999 — followed by two other tables that listed the even numbers and odd numbers separately(!).

Hindenburg published letters from people who praised his work, and invited them to contribute to his journals. In 1796 he edited *Sammlung combinatorisch-analytischer Abhandlungen*, whose subtitle stated (in German) that de Moivre's multinomial theorem was "the most important proposition in all of mathematical analysis." About a dozen people joined forces to form what became known as Hindenburg's Combinatorial School, and they published thousands of pages filled with esoteric symbolism that must have impressed many nonmathematicians.

The work of this School was not completely trivial from the standpoint of computer science. For example, H. A. Rothe, who was Hindenburg's best student, noticed that there is a simple way to go from a Morse code sequence to its lexicographic successor or predecessor. Another student, J. K. Burckhardt, observed that Morse code sequences of length $n$ could also be generated easily by first considering those with no dashes, then one dash, then two, etc. Their motivation was not to tabulate poetic meters of $n$ beats, as it had been in India, but rather to list the terms of the continuant polynomials $K(x_1, x_2, \dots, x_n)$, Eq. 4.5.3–(4). [See *Archiv der reinen und angewandten Mathematik* **1** (1794), 154–195.] Furthermore, on page 53 of Hindenburg's 1796 *Sammlung* cited above, G. S. Klugel introduced a way to list all permutations that has subsequently become known as Ord-Smith's algorithm; see Eqs. $(23)$–$(26)$ in Section 7.2.1.2.

Hindenburg believed that his methods deserved equal time with algebra, geometry, and calculus in the standard curriculum. But he and his disciples were combinatorialists who only made combinatorial lists. Burying themselves in formulas and formalisms, they rarely discovered any new mathematics of real interest. Eugen Netto has admirably summarized their work in M. Cantor's *Geschichte der Mathematik* **4** (1908), 201–219: "For a while they controlled the German market; however, most of what they dug up soon sank into a not-entirely-deserved oblivion."

The sad outcome was that combinatorial studies in general got a bad name. Gösta Mittag-Leffler, who assembled a magnificent library of mathematical literature about 100 years after Hindenburg's death, decided to place all such work on a special shelf marked "Dekadenter." And this category still persists in the library of Sweden's Institut Mittag-Leffler today, even as that institute attracts world-class combinatorial mathematicians whose research is anything but decadent.

Looking on the bright side, we may note that at least one good book did emerge from all of this activity. Andreas von Ettingshausen's *Die combinatorische Analysis* (Vienna: 1826) is noteworthy as the first text to discuss combinatorial generation methods in a perspicuous way. He discussed the general principles of lexicographic generation in §8, and applied them to construct good ways to list all permutations (§11), combinations (§30), and partitions (§41–§44).

**Where were the trees?** We've now seen that lists of tuples, permutations, combinations, and partitions were compiled rather early in human history, by

<!-- [Vol. 4A | Book Page 509 | PDF Page 526] -->
<a id="page-509"></a>

interested and interesting researchers. Thus we've accounted for the evolution of the topics studied in Sections 7.2.1.1 through 7.2.1.5, and our story will be complete if we can trace the origins of tree generation, Section 7.2.1.6.

But the historical record of that topic before the advent of computers is virtually a blank page, with the exception of a few 19th-century papers by Arthur Cayley. Cayley's major work on trees, originally published in 1875 and reprinted on pages 427–460 of his *Collected Mathematical Papers*, Volume 4, was climaxed by a large foldout illustration that exhibited all the free trees with 9 or fewer unlabeled vertices. Earlier in that paper he had also illustrated the nine *oriented* trees with 5 vertices. The methods he used to produce those lists were quite complicated, completely different from Algorithm 7.2.1.6O and exercise 7.2.1.6–90. All free trees with up to 10 vertices were listed many years later by F. Harary and G. Prins [*Acta Math.* **101** (1958), 158–162], who also went up to $n = 12$ in the cases of free trees with no nodes of degree 2 or with no symmetries.

The trees most dearly beloved by computer scientists — binary trees or the equivalent ordered forests or nested parentheses — are however strangely absent from the literature. We saw in Section 2.3.4.5 that many mathematicians of the 1700s and 1800s had learned how to count binary trees, and we also know that the Catalan numbers $C_n$ enumerate dozens of different kinds of combinatorial objects. Yet nobody seems to have published an actual *list* of the $C_4 = 14$ objects of order 4 in *any* of these guises, much less the $C_5 = 42$ objects of order 5, before 1950. (Except indirectly: The 42 genji-ko diagrams in $(25)$ that have no intersecting lines turn out to be equivalent to the 5-node binary trees and forests. But this fact was not learned until the 20th century.)

There are a few isolated instances where authors of yore did prepare lists of $C_3 = 5$ Catalan-related objects. Cayley, again, was first; he illustrated the binary trees with 3 internal nodes and 4 leaves as follows in *Philosophical Magazine* **18** (1859), 374–378:

![Eq. (33): Cayley's 5 binary trees with 3 internal nodes and 4 leaves](../../assets/vol4a/fig_p509_eq33_cayley_trees.png)

$$\text{[See diagram (33) above]} \tag{33}$$

(That same paper also illustrated another species of tree, equivalent to so-called weak orderings.) Then, in 1901, E. Netto listed the five ways to insert parentheses into the expression '$a + b + c + d$':

$$(a+b)+(c+d),\enspace [(a+b)+c]+d,\enspace [a+(b+c)]+d,\enspace a+[(b+c)+d],\enspace a+[b+(c+d)]. \tag{34}$$

[*Lehrbuch der Combinatorik*, §122.] And the five permutations of $\{+1, +1, +1, -1, -1, -1\}$ whose partial sums are nonnegative were listed in the following way by Paul Erdös and Irving Kaplansky [*Scripta Math.* **12** (1946), 73–75]:

$$\begin{aligned}
1{+}1{+}1{-}1{-}1{-}1,\quad 1{+}1{-}1{+}1{-}1{-}1,\quad 1{+}1{-}1{-}1{+}1{-}1,\qquad\qquad \\
1{-}1{+}1{+}1{-}1{-}1,\quad 1{-}1{+}1{-}1{+}1{-}1.
\end{aligned} \tag{35}$$

Even though only five objects are involved, we can see that the orderings in $(33)$ and $(34)$ were basically catch-as-catch-can; only $(35)$, which matches Algorithm 7.2.1.6P, was systematic and lexicographic.


<!-- [Vol. 4A | Book Page 510 | PDF Page 527] -->
<a id="page-510"></a>

We should also note briefly the work of Walther von Dyck, since many recent papers use the term "Dyck words" to refer to strings of nested parentheses. Dyck was an educator known for co-founding the Deutsches Museum in Munich, among other things. He wrote two pioneering papers about the theory of free groups [*Math. Annalen* **20** (1882), 1–44; **22** (1883), 70–108]. Yet the so-called Dyck words have at best a tenuous connection to his actual research: He studied the words on $\{x_1, x_1^{-1}, \dots, x_k, x_k^{-1}\}$ that reduce to the empty string after repeatedly erasing adjacent letter-pairs of the forms $x_i x_i^{-1}$ or $x_i^{-1} x_i$; the connection with parentheses and trees arises only when we limit erasures to the first case, $x_i x_i^{-1}$.

Thus we may conclude that, although an explosion of interest in binary trees and their cousins occurred after 1950, such trees represent the only aspect of our story whose historical roots are rather shallow.

**After 1950.** Of course the arrival of electronic computers changed everything. The first computer-oriented publication about combinatorial generation methods was a note by C. B. Tompkins, "Machine attacks on problems whose variables are permutations" [*Proc. Symp. Applied Math.* **6** (1956), 202–205]. Thousands more were destined to follow.

Several articles by D. H. Lehmer, especially his "Teaching combinatorial tricks to a computer" in *Proc. Symp. Applied Math.* **10** (1960), 179–193, proved to be extremely influential in the early days. [See also *Proc. 1957 Canadian Math. Congress* (1959), 160–173; *Proc. IBM Scientific Computing Symposium on Combinatorial Problems* (1964), 23–30; and Chapter 1 of *Applied Combinatorial Mathematics*, edited by E. F. Beckenbach (Wiley, 1964), 5–31.] Lehmer represented an important link to previous generations. For example, Stanford's library records show that he had checked out Netto's *Lehrbuch der Combinatorik* in January of 1932.

The main publications relevant to particular algorithms that we've studied have already been cited in previous sections, so there is no need to repeat them here. But textbooks and monographs that first put pieces of the subject together in a coherent framework were also of great importance. Three books, in particular, were especially noteworthy with respect to establishing general principles:

- *Elements of Combinatorial Computing* by Mark B. Wells (Pergamon Press, 1971), especially Chapter 5.
- *Combinatorial Algorithms* by Albert Nijenhuis and Herbert S. Wilf (Academic Press, 1975). A second edition was published in 1978, containing additional material, and Wilf subsequently wrote *Combinatorial Algorithms: An Update* (Philadelphia: SIAM, 1989).
- *Combinatorial Algorithms: Theory and Practice* by Edward M. Reingold, Jurg Nievergelt, and Narsingh Deo (Prentice–Hall, 1977), especially the material in Chapter 5.

Robert Sedgewick compiled the first extensive survey of permutation generation methods in *Computing Surveys* **9** (1977), 137–164, 314. Carla Savage's survey article about Gray codes in *SIAM Review* **39** (1997), 605–629, was another milestone.

<!-- [Vol. 4A | Book Page 511 | PDF Page 528] -->
<a id="page-511"></a>

We noted above that algorithms to generate Catalan-counted objects were not invented until computer programmers developed an appetite for them. The first such algorithms to be published were not cited in Section 7.2.1.6 because they have been superseded by better techniques; but it is appropriate to list them here. First, H. I. Scoins gave two recursive algorithms for ordered tree generation, in the same paper we have cited with respect to the generation of *oriented* trees [*Machine Intelligence* **3** (1968), 43–60]. His algorithms dealt with binary trees represented as bit strings that were essentially equivalent to Polish prefix notation or to nested parentheses. Then Mark Wells, in Section 5.5.4 of his book cited above, generated binary trees by representing them as noncrossing set partitions. And Gary Knott [*CACM* **20** (1977), 113–115] gave recursive ranking and unranking algorithms for binary trees, representing them via the inorder-to-preorder permutations $q_1 \dots q_n$ of Table 7.2.1.6–3.

Algorithms to generate all spanning trees of a given graph have been published by numerous authors ever since the 1950s, motivated originally by the study of electrical networks. Among the earliest such papers were works of N. Nakagawa, *IRE Trans.* **CT-5** (1958), 122–127; W. Mayeda, *IRE Trans.* **CT-6** (1959), 136–137, 394; H. Watanabe, *IRE Trans.* **CT-7** (1960), 296–302; S. Hakimi, *J. Franklin Institute* **272** (1961), 347–359.

A recent introduction to the entire subject can be found in Chapters 2 and 3 of *Combinatorial Algorithms: Generation, Enumeration, and Search* by Donald L. Kreher and Douglas R. Stinson (CRC Press, 1999).

Frank Ruskey is preparing a book entitled *Combinatorial Generation* that will contain a thorough treatment and a comprehensive bibliography. He has made working drafts of several chapters available on the Internet.

### EXERCISES

Many of the exercises below ask a modern reader to find and/or to correct errors in the literature of bygone days. The point is not to gloat over how smart we are in the 21st century; the point is rather to understand that even the pioneers of a subject can stumble. One good way to learn that a set of ideas is not really as simple as it might seem to today's computer scientists and mathematicians is to observe that some of the world's leading thinkers had to struggle with the concepts when they were new.

**1.** $[15]$ Does the notion of "computing" arise in the *I Ching*?

**► 2.** $[M30]$ (*The genetic code.*) DNA molecules are strings of "nucleotides" on the 4-letter alphabet $\{\text{T}, \text{C}, \text{A}, \text{G}\}$, and most protein molecules are strings of "amino acids" on the 20-letter alphabet $\{\text{A}, \text{C}, \text{D}, \text{E}, \text{F}, \text{G}, \text{H}, \text{I}, \text{K}, \text{L}, \text{M}, \text{N}, \text{P}, \text{Q}, \text{R}, \text{S}, \text{T}, \text{V}, \text{W}, \text{Y}\}$. Three consecutive nucleotides $xyz$ form a "codon," and a strand $x_1 y_1 z_1 x_2 y_2 z_2 \dots$ of DNA specifies the protein $f(x_1, y_1, z_1) f(x_2, y_2, z_2) \dots$, where $f(x, y, z)$ is the element in row $z$ and column $y$ of matrix $x$ in the array

$$\begin{pmatrix}
\text{F} & \text{S} & \text{Y} & \text{C} \\
\text{F} & \text{S} & \text{Y} & \text{C} \\
\text{L} & \text{S} & - & - \\
\text{L} & \text{S} & - & \text{W}
\end{pmatrix}\quad
\begin{pmatrix}
\text{L} & \text{P} & \text{H} & \text{R} \\
\text{L} & \text{P} & \text{H} & \text{R} \\
\text{L} & \text{P} & \text{Q} & \text{R} \\
\text{L} & \text{P} & \text{Q} & \text{R}
\end{pmatrix}\quad
\begin{pmatrix}
\text{I} & \text{T} & \text{N} & \text{S} \\
\text{I} & \text{T} & \text{N} & \text{S} \\
\text{I} & \text{T} & \text{K} & \text{R} \\
\text{M} & \text{T} & \text{K} & \text{R}
\end{pmatrix}\quad
\begin{pmatrix}
\text{V} & \text{A} & \text{D} & \text{G} \\
\text{V} & \text{A} & \text{D} & \text{G} \\
\text{V} & \text{A} & \text{E} & \text{G} \\
\text{V} & \text{A} & \text{E} & \text{G}
\end{pmatrix}.$$

(Here $(\text{T}, \text{C}, \text{A}, \text{G}) = (1, 2, 3, 4)$; for example, $f(\text{CAT})$ is the element in row 1 and column 3 of matrix 2, namely $\text{H}$.) Encoding proceeds until a codon leads to the stopper '$-$'.

<!-- [Vol. 4A | Book Page 512 | PDF Page 529] -->
<a id="page-512"></a>

- **a)** Show that there is a simple way to map each codon into a hexagram of the *I Ching*, with the property that the 21 possible outcomes $\{\text{A}, \text{C}, \text{D}, \dots, \text{W}, \text{Y}, -\}$ correspond to 21 *consecutive* hexagrams of the King Wen ordering $(1)$.
- **b)** Is that a sensational discovery?

**3.** $[20]$ What is the millionth meter that has 30 beats, in colex ordering analogous to $(2)$? What is the rank of $\smile \smile \smile - - \smile - - \smile - \smile - - \smile \smile - \smile \smile - -$?

**4.** $[19]$ Analyze the imperfections of Donnolo's list of permutations in Table 1.

**5.** $[16]$ What's wrong with Kircher's list of five-note permutations in $(7)$?

**6.** $[25]$ Mersenne published a table of the first 64 factorials on pages 108–110 of his *Traitez de la Voix et des Chants* (1636). His value for $64!$ was $\approx 2.2 \times 10^{89}$; but it should have been $\approx 1.3 \times 10^{89}$. Find a copy of his book and try to figure out where he erred.

**7.** $[20]$ What permutations of $\{1, 2, 3, 4, 5\}$ are "alive" and "dead" according to Seki's rules $(8)$ and $(9)$?

**► 8.** $[M27]$ Make a patch to $(9)$ so that Seki's procedure will be correct.

**9.** $[15]$ From $(11)$, deduce the Arabic way to write the Arabic numerals $(0, 1, \dots, 9)$.

**► 10.** $[HM27]$ In Ludus Clericalis, what is the expected number of times the three dice are rolled before all possible virtues are acquired?

**11.** $[21]$ Decipher Llull's vertical table at the right of Fig. 65. What 20 combinatorial objects does it represent? *Hint:* Don't be misled by typographic errors.

**12.** $[M20]$ Relate Schillinger's universal cycle $(13)$ to the universal cycle of Poinsot in exercise 7.2.1.3–106.

**13.** $[21]$ What should van Schooten have written, instead of $(17)$? Give also the corresponding tableau for combinations of the multiset $\{a, a, a, b, b, c\}$.

**► 14.** $[20]$ Complete the following sequence, from §95 of Izquierdo's *De Combinatione*:

$$\text{ABC}\enspace \text{ABD}\enspace \text{ABE}\enspace \text{ACD}\enspace \text{ACE}\enspace \text{ACB}\enspace \text{ADE}\enspace \text{ADB}\enspace \text{ADC}\enspace \text{AEB}\enspace \dots\,.$$

**15.** $[15]$ If all $n$-combinations $x_1 \dots x_n$ of $\{1, \dots, m\}$ with repetition are listed in lexicographic order, with $x_1 \le \dots \le x_n$, how many of them begin with the number $j$?

**16.** $[20]$ (Nārāyaṇa Paṇḍita, 1356.) Design an algorithm to generate all compositions of $n$ into parts $\le q$, namely all ordered partitions $n = a_1 + \dots + a_t$, where $1 \le a_j \le q$ for $1 \le j \le t$ and $t$ is arbitrary. Illustrate your method when $n = 7$ and $q = 3$.

**17.** $[HM27]$ Analyze the algorithm of exercise 16.

**18.** $[10]$ Trick question: Leibniz published his *Dissertatio de Arte Combinatoria* in 1666. Why was that a particularly auspicious year, permutationwise?

**19.** $[17]$ In which of Puteanus's verses $(20)$ is 'tibi' treated as $\smile -$ instead of $\smile \smile$?

**20.** $[M25]$ To commemorate the visit of three illustrious noblemen to Dresden in 1617, a poet published 1617 permutations of the hexameter verse

$$\text{Dant tria jam Dresdæ, ceu sol dat, lumina lucem.}$$

"Three give now to Dresden, as the sun gives, lights to light." [Gregor Kleppis, *Proteus Poeticus* (Leipzig: 1617).] How many permutations of those words would actually scan properly? *Hint:* The verse has dactyls in the first and fifth feet, spondees elsewhere.

<!-- [Vol. 4A | Book Page 513 | PDF Page 530] -->
<a id="page-513"></a>

**21.** $[HM30]$ Let $f(p, q, r; s, t)$ be the number of ways to make $(o^p, o^q, o^r)$ by concatenating the strings $\{s \cdot o, t \cdot oo\}$, when $p + q + r = s + 2t$. For example, $f(2, 3, 2; 3, 2) = 5$ because the five ways are

$$(o|o, o|oo, oo),\quad (o|o, oo|o, oo),\quad (oo, o|o|o, oo),\quad (oo, o|oo, o|o),\quad (oo, oo|o, o|o).$$

- **a)** Show that $f(p, q, r; s, t) = [u^p v^q w^r z^s]\, 1/\bigl((1 - zu - u^2)(1 - zv - v^2)(1 - zw - w^2)\bigr)$.
- **b)** Use the function $f$ to enumerate the scannable permutations of $(19)$, subject to the additional condition that the fifth foot doesn't begin in the middle of a word.
- **c)** Now enumerate the remaining cases.

**► 22.** $[M40]$ Look up the original discussions of the tot-tibi problem that were published by Prestet, Wallis, Whitworth, and Hartley. What errors did they make?

**23.** $[20]$ What order of the 52 genji-ko diagrams corresponds to Algorithm 7.2.1.5H?

**► 24.** $[23]$ Early in the 1800s, Toshiaki Honda gave a recursive rule for generating all partitions of $\{1, \dots, n\}$. His algorithm produced them in the following order when $n = 4$:

![Toshiaki Honda's ordering of the 15 set partitions for n = 4](../../assets/vol4a/fig_p513_ex24_honda.png)

Can you guess the corresponding order for $n = 5$? *Hint:* See $(26)$.

**25.** $[15]$ The 16th-century author of *The Arte of English Poesie* was interested only in rhyme schemes that are "complete" in the sense of exercise 7.2.1.5–35; in other words, every line should rhyme with at least one other. Furthermore, the scheme should be "indecomposable" in the sense of exercise 7.2.1.2–100: A partition like $12|345$ decomposes into a 2-line poem followed by a 3-line poem. And the scheme shouldn't consist trivially of lines that all rhyme with each other. Under these conditions, is $(28)$ a complete list of 5-line rhyme schemes?

**► 26.** $[HM25]$ How many $n$-line rhyme schemes satisfy the constraints of exercise 25?

**► 27.** $[HM31]$ The set partition $14|25|36$ can be represented by a genji-ko diagram such as ![genji-ko diagram for 14|25|36](../../assets/vol4a/fig_p513_ex27_crossings.png); but every such diagram for this partition must have at least three places where lines cross, and crossings are sometimes considered undesirable. How many partitions of $\{1, \dots, n\}$ have a genji-ko diagram in which the lines cross at most once?

**► 28.** $[25]$ Let $a$, $b$, and $c$ be prime numbers. John Wallis listed all possible factorizations of $a^3 b^2 c$ as follows: $cbbaaa$, $cbbaa \cdot a$, $cbaaa \cdot b$, $bbaaa \cdot c$, $cbba \cdot aa$, $cbba \cdot a \cdot a$, $cbaa \cdot ba$, $cbaa \cdot b \cdot a$, $bbaa \cdot ca$, $bbaa \cdot c \cdot a$, $caaa \cdot bb$, $caaa \cdot b \cdot b$, $baaa \cdot cb$, $baaa \cdot c \cdot b$, $cbb \cdot aaa$, $cbb \cdot aa \cdot a$, $cbb \cdot a \cdot a \cdot a$, $cba \cdot baa$, $cba \cdot ba \cdot a$, $cba \cdot aa \cdot b$, $cba \cdot b \cdot a \cdot a$, $bba \cdot caa$, $bba \cdot ca \cdot a$, $bba \cdot aa \cdot c$, $bba \cdot c \cdot a \cdot a$, $caa \cdot bb \cdot a$, $caa \cdot ba \cdot b$, $caa \cdot b \cdot b \cdot a$, $baa \cdot cb \cdot a$, $baa \cdot ca \cdot b$, $baa \cdot ba \cdot c$, $baa \cdot c \cdot b \cdot a$, $aaa \cdot cb \cdot b$, $aaa \cdot bb \cdot c$, $aaa \cdot c \cdot b \cdot b$, $cb \cdot ba \cdot aa$, $cb \cdot ba \cdot a \cdot a$, $cb \cdot aa \cdot b \cdot a$, $cb \cdot b \cdot a \cdot a \cdot a$, $bb \cdot ca \cdot aa$, $bb \cdot ca \cdot a \cdot a$, $bb \cdot aa \cdot c \cdot a$, $bb \cdot c \cdot a \cdot a \cdot a$, $ca \cdot ba \cdot ba$, $ca \cdot ba \cdot b \cdot a$, $ca \cdot aa \cdot b \cdot b$, $ca \cdot b \cdot b \cdot a \cdot a$, $ba \cdot ba \cdot c \cdot a$, $ba \cdot aa \cdot c \cdot b$, $ba \cdot c \cdot b \cdot a \cdot a$, $aa \cdot c \cdot b \cdot b \cdot a$, $c \cdot b \cdot b \cdot a \cdot a \cdot a$. What algorithm did he use to generate them in this order?

**► 29.** $[24]$ In what order would Wallis have generated all factorizations of the number $abcde = 5 \cdot 7 \cdot 11 \cdot 13 \cdot 17$? Give your answer as a sequence of genji-ko diagrams.

**30.** $[M20]$ What is the coefficient of $a_1^{i_1} a_2^{i_2} \dots z^{m+n}$ in $(a_0 z + a_1 z^2 + a_2 z^3 + \dots)^m$? (See $(29)$.)

**31.** $[20]$ Compare de Moivre's and de Montmort's orders for partitions, $(30)$ and $(31)$, with Algorithm 7.2.1.4P.

**32.** $[21]$ (R. J. Boscovich, 1748.) List all partitions of 20 for which all parts are 1, 7, or 10. Also design an algorithm that lists all such partitions of any given integer $n > 0$.
