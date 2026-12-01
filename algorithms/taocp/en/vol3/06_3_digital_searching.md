<!-- [Vol. 3 | Book Page 492 | PDF Page 503] -->
<a id="page-492"></a>

## 6.3. DIGITAL SEARCHING

INSTEAD OF BASING a search method on comparisons between keys, we can make use of their representation as a sequence of digits or alphabetic characters. Consider, for example, the thumb index on a large dictionary; from the first letter of a given word, we can immediately locate the pages that contain all words beginning with that letter.

If we pursue the thumb-index idea to one of its logical conclusions, we come up with a searching scheme based on repeated "subscripting" as illustrated in Table 1. Suppose that we want to test a given search argument to see whether it is one of the 31 most common words of English (see Figs. 12 and 13 in Section 6.2.2). The data is represented in Table 1 as a *trie structure*; this name was suggested by E. Fredkin [*CACM* **3** (1960), 490–500] because it is a part of information re**trie**val. A trie — pronounced "try" — is essentially an $M$-ary tree, whose nodes are $M$-place vectors with components corresponding to digits or characters. Each node on level $l$ represents the set of all keys that begin with a certain sequence of $l$ characters called its *prefix*; the node specifies an $M$-way branch, depending on the $(l + 1)$st character.

For example, the trie of Table 1 has 12 nodes; node (1) is the root, and we look up the first letter here. If the first letter is, say, `N`, the table tells us that our word must be `NOT` (or else it isn't in the table). On the other hand, if the first letter is `W`, node (1) tells us to go on to node (9), looking up the second letter in the same way; node (9) says that the second letter should be `A`, `H`, or `I`. The prefix of node (10) is `HA`. Blank entries in the table stand for null links.

The node vectors in Table 1 are arranged according to `MIX` character code. This means that a trie search will be quite fast, since we are merely fetching words of an array by using the characters of our keys as subscripts. Techniques for making quick multiway decisions by subscripting have been called "table look-at" as opposed to "table look-up" [see P. M. Sherman, *CACM* **4** (1961), 172–173, 175].

**Algorithm T** (*Trie search*). Given a table of records that form an $M$-ary trie, this algorithm searches for a given argument $K$. The nodes of the trie are vectors whose subscripts run from $0$ to $M - 1$; each component of these vectors is either a key or a link (possibly null).

- **T1.** [Initialize.] Set the link variable `P` so that it points to the root of the trie.
- **T2.** [Branch.] Set $k$ to the next character of the input argument, $K$, from left to right. (If the argument has been completely scanned, we set $k$ to a "blank" or end-of-word symbol. The character should be represented as a number in the range $0 \le k < M$.) Let $X$ be table entry number $k$ in `NODE(P)`. If $X$ is a link, go to T3; but if $X$ is a key, go to T4.
- **T3.** [Advance.] If $X \ne \Lambda$, set $\text{P} \leftarrow X$ and return to step T2; otherwise the algorithm terminates unsuccessfully.
- **T4.** [Compare.] If $X = K$, the algorithm terminates successfully; otherwise it terminates unsuccessfully. $\blacksquare$

---

<!-- [Vol. 3 | Book Page 493 | PDF Page 504] -->
<a id="page-493"></a>

**Table 1**
A TRIE FOR THE 31 MOST COMMON ENGLISH WORDS

| | (1) | (2) | (3) | (4) | (5) | (6) | (7) | (8) | (9) | (10) | (11) | (12) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `⊔` | | `A` | | | | `I` | | | | | `HE` | |
| `A` | (2) | | | | (10) | | | | `WAS` | | | `THAT` |
| `B` | (3) | | | | | | | | | | | |
| `C` | | | | | | | | | | | | |
| `D` | | | | | | | | | | `HAD` | | |
| `E` | | | `BE` | | (11) | | | | | | | `THE` |
| `F` | (4) | | | | | | `OF` | | | | | |
| `G` | | | | | | | | | | | | |
| `H` | (5) | | | | | | | (12) | `WHICH` | | | |
| `I` | (6) | | | | `HIS` | | | | `WITH` | | | `THIS` |
| `Θ` | | | | | | | | | | | | |
| `J` | | | | | | | | | | | | |
| `K` | | | | | | | | | | | | |
| `L` | | | | | | | | | | | | |
| `M` | | | | | | | | | | | | |
| `N` | `NOT` | `AND` | | | | `IN` | `ON` | | | | | |
| `O` | (7) | | | `FOR` | | | | `TO` | | | | |
| `P` | | | | | | | | | | | | |
| `Q` | | | | | | | | | | | | |
| `R` | | `ARE` | | `FROM` | | | `OR` | | | | `HER` | |
| `Φ` | | | | | | | | | | | | |
| `Π` | | | | | | | | | | | | |
| `S` | | `AS` | | | | `IS` | | | | | | |
| `T` | (8) | `AT` | | | | `IT` | | | | | | |
| `U` | | | `BUT` | | | | | | | | | |
| `V` | | | | | | | | | | `HAVE` | | |
| `W` | (9) | | | | | | | | | | | |
| `X` | | | | | | | | | | | | |
| `Y` | `YOU` | | `BY` | | | | | | | | | |
| `Z` | | | | | | | | | | | | |

Notice that if the search is unsuccessful, the *longest match* has been found. This property is occasionally useful in applications.

In order to compare the speed of this algorithm to the others in this chapter, we can write a short `MIX` program assuming that the characters are bytes and that the keys are at most five bytes long.

**Program T** (*Trie search*). This program assumes that all keys are represented in one `MIX` word, with blank spaces at the right whenever the key has less than five characters. Since we use `MIX` character code, each byte of the search argument is assumed to contain a number less than 30. Links are represented as negative numbers in the 0:2 field of a node word. $\text{rI1} \equiv \text{P}$, $\text{rX} \equiv \text{unscanned part of } K$.

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDX` | `K` | $1$ | **T1.** *Initialize.* |
| *02* | | `ENT1` | `ROOT` | $1$ | $\text{P} \leftarrow \text{pointer to root of trie.}$ |
| *03* | `2H` | `SLAX` | `1` | $C$ | **T2.** *Branch.* |
| *04* | | `STA` | `*+1(2:2)` | $C$ | Extract next character, $k$. |
| *05* | | `ENT2` | `0,1` | $C$ | $\text{Q} \leftarrow \text{P} + k$. |
| *06* | | `LD1N` | `0,2(0:2)` | $C$ | $\text{P} = \text{LINK(Q)}$. |
| *07* | | `J1P` | `2B` | $C$ | **T3.** *Advance.* To T2 if $\text{P}$ is a $\text{link} \ne \Lambda$. |

---

<!-- [Vol. 3 | Book Page 494 | PDF Page 505] -->
<a id="page-494"></a>

![Fig. 31. The trie of Table 1, converted into a "forest." (Part 1)](../../assets/vol3/fig_06_31a_trie_forest_1.png)

**Fig. 31.** The trie of Table 1, converted into a "forest."

| Line | LOC | OP | ADDRESS | Times | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *08* | | `LDA` | `0,2` | $1$ | **T4.** *Compare.* $\text{rA} \leftarrow \text{KEY(Q)}$. |
| *09* | | `CMPA` | `K` | $1$ | |
| *10* | | `JE` | `SUCCESS` | $1$ | Exit successfully if $\text{rA} = K$. |
| *11* | `FAILURE` | `EQU` | `*` | | Exit if not in the trie. $\blacksquare$ |

The running time of this program is $8C + 8$ units, where $C$ is the number of characters examined. Since $C \le 5$, the search will never take more than 48 units of time.

If we now compare the efficiency of this program (using the trie of Table 1) to Program 6.2.2T (using the *optimum* binary search tree of Fig. 13), we can make the following observations.

1. The trie takes much more memory space; we are using 360 words just to represent 31 keys, while the binary search tree uses only 62 words of memory. (However, exercise 4 shows that, with some fiddling around, we can actually fit the trie of Table 1 into only 49 words.)

2. A successful search takes about 26 units of time for both programs. But an unsuccessful search will go faster in the trie, slower in the binary search tree. For this data the search will be unsuccessful more often than it is successful, so the trie is preferable from the standpoint of speed.

3. If we consider the KWIC indexing application of Fig. 15 instead of the 31 commonest English words, the trie loses its advantage because of the nature of the data. For example, a trie requires 12 iterations to distinguish between `COMPUTATION` and `COMPUTATIONS`. In this case it would be better to build the trie so that words are scanned from right to left instead of from left to right.

The abstract concept of a trie to represent a family of strings was introduced by Axel Thue, in a paper about strings that do not contain adjacent repeated substrings [*Skrifter udgivne af Videnskabs-Selskabet i Christiania*, Mathematisk-Naturvidenskabelig Klasse (1912), No. 1; reprinted in Thue's *Selected Mathematical Papers* (Oslo: Universitetsforlaget, 1977), 413–477].

Trie memory for computer searching was first recommended by René de la Briandais [*Proc. Western Joint Computer Conf.* **15** (1959), 295–298]. He pointed out that we can save memory space at the expense of running time if we use a linked list for each node vector, since most of the entries in the vectors tend to be empty. In effect, this idea amounts to replacing the trie of Table 1 by the forest of trees shown in Fig. 31. Searching in such a forest proceeds by finding

---

<!-- [Vol. 3 | Book Page 495 | PDF Page 506] -->
<a id="page-495"></a>

![Fig. 31. The trie of Table 1, converted into a "forest." (Part 2)](../../assets/vol3/fig_06_31b_trie_forest_2.png)

the root that matches the first character, then finding the child node of that root that matches the second character, etc.

In his article, de la Briandais did not actually stop the tree branching exactly as shown in Table 1 or Fig. 31; instead, he continued to represent each key, character by character, until reaching the end-of-word delimiter. Thus he would actually have used

![Eq. (1): The "H" tree with end-of-word delimiters](../../assets/vol3/fig_06_03_eq1_h_tree.png)

$$\tag{1}$$

in place of the "`H`" tree in Fig. 31. This representation requires more storage, but it makes the processing of variable-length data especially easy. If we use two link fields per character, dynamic insertions and deletions can be handled in a simple manner.

If we use the normal way of representing trees as binary trees, (1) becomes the binary tree

![Eq. (2): Binary tree representation of (1)](../../assets/vol3/fig_06_03_eq2_h_binary_tree.png)

$$\tag{2}$$

(In the representation of the full forest, Fig. 31, we would also have a pointer leading to the right from `H` to its neighboring root `I`.) The search in this binary tree proceeds by comparing a character of the argument to the character in the tree, and following `RLINK`s until finding a match; then the `LLINK` is taken and we treat the next character of the argument in the same way.

---

<!-- [Vol. 3 | Book Page 496 | PDF Page 507] -->
<a id="page-496"></a>

With such a binary tree, we are more or less doing a search by comparison, with equal-unequal branching instead of less-greater branching. The elementary theory of Section 6.2.1 tells that we must make at least $\lg N$ comparisons, on the average, to distinguish between $N$ keys; the average number of tests made when searching a tree like that of Fig. 31 must be at least as many as we make when doing a binary search using the techniques of Section 6.2.

On the other hand, the trie in Table 1 is capable of making an $M$-way branch all at once; we shall see that the average search time for large $N$ involves only about
$$\log_M N = \lg N / \lg M$$
iterations, if the input data is random. We shall also see that a "pure" trie scheme like that in Algorithm T requires a total of approximately $N/\ln M$ nodes to distinguish between $N$ random inputs; hence the total amount of space is proportional to $MN/\ln M$.

From these considerations it is clear that the trie idea pays off only in the first few levels of the tree. We can get better performance by mixing two strategies, using a trie for the first few characters and then switching to some other technique. For example, E. H. Sussenguth, Jr. [*CACM* **6** (1963), 272–279] suggested using a character-by-character scheme until we reach part of the tree where only, say, six or fewer keys of the file are possible, and then we can sequentially run through the short list of remaining keys. We shall see that this mixed strategy decreases the number of trie nodes by roughly a factor of six, without substantially changing the running time.

T. N. Turba [*CACM* **25** (1982), 522–526] points out that it is sometimes most convenient to search for variable-length keys by having one search tree or trie for each different length.

**The binary case.** Let us now consider the special case $M = 2$, in which we scan the search argument one bit at a time. Two interesting methods have been developed that are especially appropriate for this case.

The first method, which we call *digital tree search*, is due to E. G. Coffman and J. Eve [*CACM* **13** (1970), 427–432, 436]. The idea is to store full keys in the nodes just as we did in the tree search algorithm of Section 6.2.2, but to use bits of the argument (instead of results of the comparisons) to govern whether to take the left or right branch at each step. Figure 32 shows the binary tree constructed by this method when we insert the 31 most common English words in order of decreasing frequency. In order to provide binary data for this illustration, the words have been expressed in `MIX` character code, and the codes have been converted into binary numbers with 5 bits per byte. Thus, the word `WHICH` is represented as the bit sequence `11010 01000 01001 00011 01000`.

To search for this word `WHICH` in Fig. 32, we compare it first with the word `THE` at the root of the tree. Since there is no match and since the first bit of `WHICH` is 1, we move to the right and compare with `OF`. Since there is no match and since the second bit of `WHICH` is 1, we move to the right and compare with `WITH`; and so on. Alphabetic order of the keys in a digital search tree no longer corresponds to symmetric order of the nodes.

---

<!-- [Vol. 3 | Book Page 497 | PDF Page 508] -->
<a id="page-497"></a>

![Fig. 32. A digital search tree for the 31 most common English words, inserted in decreasing order of frequency.](../../assets/vol3/fig_06_32_digital_search_tree.png)

**Fig. 32.** A digital search tree for the 31 most common English words, inserted in decreasing order of frequency.

It is interesting to note the contrast between Fig. 32 and Fig. 12 in Section 6.2.2, since the latter tree was formed in the same way but using comparisons instead of key bits for the branching. If we consider the given frequencies, the digital search tree of Fig. 32 requires an average of 3.42 comparisons per successful search; this is somewhat better than the 4.04 comparisons needed by Fig. 12, although of course the computing time per comparison will probably be different.

**Algorithm D** (*Digital tree search and insertion*). Given a table of records that form a binary tree as described above, this algorithm searches for a given argument $K$. If $K$ is not in the table, a new node containing $K$ is inserted into the tree in the appropriate place.

This algorithm assumes that the tree is nonempty and that its nodes have `KEY`, `LLINK`, and `RLINK` fields just as in Algorithm 6.2.2T. In fact, the two algorithms are almost identical, as the reader may verify.

- **D1.** [Initialize.] Set $\text{P} \leftarrow \text{ROOT}$, and $K' \leftarrow K$.
- **D2.** [Compare.] If $K = \text{KEY(P)}$, the search terminates successfully. Otherwise set $b$ to the leading bit of $K'$, and shift $K'$ left one place (thereby removing that bit and introducing a $0$ at the right). If $b = 0$, go to D3, otherwise go to D4.
- **D3.** [Move left.] If $\text{LLINK(P)} \ne \Lambda$, set $\text{P} \leftarrow \text{LLINK(P)}$ and go back to D2. Otherwise go to D5.
- **D4.** [Move right.] If $\text{RLINK(P)} \ne \Lambda$, set $\text{P} \leftarrow \text{RLINK(P)}$ and go back to D2.
- **D5.** [Insert into tree.] Set $\text{Q} \Leftarrow \text{AVAIL}$, $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$. If $b = 0$ set $\text{LLINK(P)} \leftarrow \text{Q}$, otherwise set $\text{RLINK(P)} \leftarrow \text{Q}$. $\blacksquare$

---

<!-- [Vol. 3 | Book Page 498 | PDF Page 509] -->
<a id="page-498"></a>

Although the tree search of Algorithm 6.2.2T is inherently binary, it is not difficult to see that the present algorithm could be extended to an $M$-ary digital search for any $M \ge 2$ (see exercise 13).

Donald R. Morrison [*JACM* **15** (1968), 514–534] has discovered a very pretty way to form $N$-node search trees based on the binary representation of keys, *without* storing keys in the nodes. His method, called "Patricia" (Practical Algorithm To Retrieve Information Coded In Alphanumeric), is especially suitable for dealing with extremely long, variable-length keys such as titles or phrases stored within a large bulk file. A closely related algorithm was published at almost exactly the same time in Germany by G. Gwehenberger, *Elektronische Rechenanlagen* **10** (1968), 223–226.

Patricia's basic idea is to build a binary trie, but to avoid one-way branching by including in each node the number of bits to skip over before making the next test. There are several ways to exploit this idea; perhaps the simplest to explain is illustrated in Fig. 33. We have a `TEXT` array of bits, which is usually quite long; it may be stored as an external direct-access file, since each search accesses `TEXT` only once. Each key to be stored in our table is specified by a starting place in the text, and it can be imagined to go from this starting place all the way to the end of the text. (Patricia does not search for strict equality between key and argument; instead, it will determine whether or not there exists a key *beginning* with the argument.)

![Fig. 33. An example of Patricia's tree and TEXT.](../../assets/vol3/fig_06_33_patricia_tree.png)

**Fig. 33.** An example of Patricia's tree and `TEXT`.

The situation depicted in Fig. 33 involves seven keys, one starting at each word, namely "`THIS IS THE HOUSE THAT JACK BUILT?`" and "`IS THE HOUSE THAT`

---

<!-- [Vol. 3 | Book Page 499 | PDF Page 510] -->
<a id="page-499"></a>

`JACK BUILT?`" and $\dots$ and "`BUILT?`". There is one important restriction, namely that *no one key may be a prefix of another*; this restriction can be met if we end the text with a unique end-of-text code (in this case "`?`") that appears nowhere else. The same restriction was implicit in the trie scheme of Algorithm T, where "`⊔`" was the termination code.

The tree that Patricia uses for searching should be contained in random-access memory, or it should be arranged on pages as suggested in Section 6.2.4. It consists of a header and $N - 1$ nodes, where the nodes contain several fields:

- `KEY`, a pointer to the text. This field must be at least $\lg C$ bits long, if the text contains $C$ characters. In Fig. 33 the words shown within each node would really be represented by pointers to the text; for example, instead of "`(JACK)`" the node would contain the number 24 (which indicates the starting place of "`JACK BUILT?`" in the text string).
- `LLINK` and `RLINK`, pointers within the tree. These fields must be at least $\lg N$ bits long.
- `LTAG` and `RTAG`, one-bit fields that tell whether or not `LLINK` and `RLINK`, respectively, are pointers to children or to ancestors of the node. The dotted lines in Fig. 33 correspond to pointers whose `TAG` bit is 1.
- `SKIP`, a number that tells how many bits to skip when searching, as explained below. This field should be large enough to hold the largest number $k$ such that all keys with prefix $\sigma$ agree in the next $k$ bits following $\sigma$, for some string $\sigma$ that is a prefix of at least two different keys; in practice, we may usually assume that $k$ isn't too large, and an error indication can be given if the size of the `SKIP` field is exceeded. The `SKIP` fields are shown as numbers within each non-header node of Fig. 33.

The header contains only `KEY`, `LLINK`, and `LTAG` fields.

A search in Patricia's tree is carried out as follows: Suppose we are looking up the word `THE` (bit pattern `10111 01000 00101`). We start by looking at the `SKIP` field of the root node $\alpha$, which tells us to examine bit 1 of the argument. That bit is 1, so we move to the right. The `SKIP` field in the next node, $\gamma$, tells us to look at the $1 + 11 = 12$th bit of the argument. It is 0, so we move to the left. The `SKIP` field of the next node, $\epsilon$, tells us to look at the $(12 + 1)$st bit, which is 1; now we find $\text{RTAG} = 1$, so we go back to node $\gamma$, which refers us to the `TEXT`. The search path we have taken would occur for any argument whose bit pattern is `1xxxx xxxxx x01...`, and we must check to see if it matches the unique key beginning with that pattern, namely `THE`.

Suppose, on the other hand, that we are looking for any or all keys starting with `TH`. The search process begins as above, but it eventually tries to look at the (nonexistent) 12th bit of the 10-bit argument. At this point we compare the argument to the `TEXT` at the point specified in the current node (in this case node $\gamma$). If it does not match, the argument is not the beginning of any key; but if it does match, the argument is the beginning of every key represented by dotted links in node $\gamma$ and its descendants (namely `THIS`, `THAT`, `THE`).

---

<!-- [Vol. 3 | Book Page 500 | PDF Page 511] -->
<a id="page-500"></a>

The search process can be spelled out more precisely in the following way.

**Algorithm P** (*Patricia*). Given a `TEXT` array and a tree with `KEY`, `LLINK`, `RLINK`, `LTAG`, `RTAG`, and `SKIP` fields, as described above, this algorithm determines whether or not there is a key in the `TEXT` that begins with a specified argument $K$. (If $r$ such keys exist, for $r \ge 1$, it is subsequently possible to locate them all in $O(r)$ steps; see exercise 14.) We assume that at least one key is present.

- **P1.** [Initialize.] Set $\text{P} \leftarrow \text{HEAD}$ and $j \leftarrow 0$. (Variable `P` is a pointer that will move down the tree, and $j$ is a counter that will designate bit positions of the argument.) Set $n \leftarrow \text{number of bits in } K$.
- **P2.** [Move left.] Set $\text{Q} \leftarrow \text{P}$ and $\text{P} \leftarrow \text{LLINK(Q)}$. If $\text{LTAG(Q)} = 1$, go to P6.
- **P3.** [Skip bits.] (At this point we know that if the first $j$ bits of $K$ match any key whatsoever, they match the key that starts at `KEY(P)`.) Set $j \leftarrow j + \text{SKIP(P)}$. If $j > n$, go to P6.
- **P4.** [Test bit.] (At this point we know that if the first $j - 1$ bits of $K$ match any key, they match the key starting at `KEY(P)`.) If the $j$th bit of $K$ is 0, go to P2, otherwise go to P5.
- **P5.** [Move right.] Set $\text{Q} \leftarrow \text{P}$ and $\text{P} \leftarrow \text{RLINK(Q)}$. If $\text{RTAG(Q)} = 0$, go to P3.
- **P6.** [Compare.] (At this point we know that if $K$ matches any key, it matches the key starting at `KEY(P)`.) Compare $K$ to the key that starts at position `KEY(P)` in the `TEXT` array. If they are equal (up to $n$ bits, the length of $K$), the algorithm terminates successfully; if unequal, it terminates unsuccessfully. $\blacksquare$

Exercise 15 shows how Patricia's tree can be built in the first place. We can also add to the text and insert new keys, provided that the new text material always ends with a unique delimiter (for example, an end-of-text symbol followed by a serial number).

Patricia is a little tricky, and she requires careful scrutiny before all of her beauties are revealed.

**Analyses of the algorithms.** We shall conclude this section by making a mathematical study of tries, digital search trees, and Patricia. A summary of the main consequences of these analyses appears at the very end.

Let us consider first the case of binary tries, namely tries with $M = 2$. Figure 34 shows the binary trie that is formed when the sixteen keys from the sorting examples of Chapter 5 are treated as 10-bit binary numbers. (The keys are shown in octal notation, so that for example *1144* represents the 10-bit number $612 = (1001100100)_2$.) As in Algorithm T, we use the trie to store information about the leading bits of the keys until we get to the first point where the key is uniquely identified; then the key is recorded in full.

If Fig. 34 is compared to Table 5.2.2–3, an amazing relationship between trie memory and radix exchange sorting is revealed. (Then again, perhaps this relationship is obvious.) The 22 nodes of Fig. 34 correspond precisely to the 22

---

<!-- [Vol. 3 | Book Page 501 | PDF Page 512] -->
<a id="page-501"></a>

![Fig. 34. Example of a random binary trie.](../../assets/vol3/fig_06_34_random_binary_trie.png)

**Fig. 34.** Example of a random binary trie.

partitioning stages in Table 5.2.2–3, with the $p$th node in preorder corresponding to Stage $p$. The number of bit inspections in a partitioning stage is equal to the number of keys within the corresponding node and its subtries; consequently we may state the following result.

**Theorem T.** *If $N$ distinct binary numbers are put into a binary trie as described above, then* (i) *the number of nodes of the trie is equal to the number of partitioning stages required if these numbers are sorted by radix exchange; and* (ii) *the average number of bit inspections required to retrieve a key by means of Algorithm T is $1/N$ times the number of bit inspections required by the radix exchange sort.* $\blacksquare$

Because of this theorem, we can make use of all the mathematical machinery that was developed for radix exchange in Section 5.2.2. For example, if we assume that our keys are infinite-precision random uniformly distributed real numbers between $0$ and $1$, the number of bit inspections needed for retrieval will be $\lg N + \gamma/\ln 2 + 1/2 + \delta(N) + O(N^{-1})$, and the number of trie nodes will be $N/\ln 2 + N\bar{\delta}(N) + O(1)$. Here $\delta(N)$ and $\bar{\delta}(N)$ are complicated functions that may be neglected since their absolute value is always less than $10^{-6}$ (see exercises 5.2.2–38 and 5.2.2–48).

Of course there is still more work to be done, since we need to generalize from binary tries to $M$-ary tries. We shall describe only the starting point of the investigations here, leaving the instructive details as exercises.

Let $A_N$ be the average number of internal nodes in a random $M$-ary search trie that contains $N$ keys. Then $A_0 = A_1 = 0$, and for $N \ge 2$ we have
$$A_N = 1 + \sum_{k_1 + \dots + k_M = N} \left( \frac{N!}{k_1! \dots k_M!} M^{-N} \right) (A_{k_1} + \dots + A_{k_M}), \tag{3}$$

---

<!-- [Vol. 3 | Book Page 502 | PDF Page 513] -->
<a id="page-502"></a>

since $N! M^{-N}/k_1! \dots k_M!$ is the probability that $k_1$ of the keys are in the first subtrie, $\dots$, $k_M$ in the $M$th. This equation can be rewritten
$$\begin{aligned}
A_N &= 1 + M^{1-N} \sum_{k_1 + \dots + k_M = N} \left( \frac{N!}{k_1! \dots k_M!} \right) A_{k_1} \\
&= 1 + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} A_k, \qquad \text{for } N \ge 2,
\end{aligned} \tag{4}$$
by using symmetry and then summing over $k_2, \dots, k_M$. Similarly, if $C_N$ denotes the average total number of digit inspections needed to look up all $N$ keys in the trie, we find $C_0 = C_1 = 0$ and
$$C_N = N + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} C_k \qquad \text{for } N \ge 2. \tag{5}$$
Exercise 17 shows how to deal with general recurrences of this type, and exercises 18–25 work out the corresponding theory of random tries. [The analysis of $A_N$ was first approached from another point of view by L. R. Johnson and M. H. McAndrew, *IBM J. Res. and Devel.* **8** (1964), 189–193, in connection with an equivalent hardware-oriented sorting algorithm.]

If we now turn to a study of digital search trees, we find that the formulas are similar, yet different enough that it is not easy to see how to deduce the asymptotic behavior. For example, if $\bar{C}_N$ denotes the average total number of digit inspections made when looking up all $N$ keys in an $M$-ary digital search tree, it is not difficult to deduce as above that $\bar{C}_0 = \bar{C}_1 = 0$, and
$$\bar{C}_{N+1} = N + M^{1-N} \sum_k \binom{N}{k} (M - 1)^{N-k} \bar{C}_k \qquad \text{for } N \ge 0. \tag{6}$$
This is almost identical to Eq. (5); but the appearance of $N + 1$ instead of $N$ on the left-hand side of this equation is enough to change the entire character of the recurrence, so the methods we have used to study (5) are wiped out.

Let's consider the binary case first. Figure 35 shows the digital search tree corresponding to the sixteen example keys of Fig. 34, when they have been inserted in the order used in the examples of Chapter 5. If we want to determine the average number of bit inspections made in a random successful search, this is just the internal path length of the tree divided by $N$, since we need $l$ bit inspections to find a node on level $l$. Notice, however, that the average number of bit inspections made in a random *unsuccessful* search is *not* simply related to the external path length of the tree, since unsuccessful searches are more likely to occur at external nodes near the root; thus, the probability of reaching the left sub-branch of node *0075* in Fig. 35 is $\frac{1}{8}$ (assuming infinitely precise keys), and the left sub-branch of node *0232* will be encountered with probability only $\frac{1}{32}$. For this reason, digital search trees tend to stay better balanced than the binary search trees of Algorithm 6.2.2T, when the keys are uniformly distributed.

---

<!-- [Vol. 3 | Book Page 503 | PDF Page 514] -->
<a id="page-503"></a>

![Fig. 35. A random digital search tree constructed by Algorithm D.](../../assets/vol3/fig_06_35_random_digital_search_tree.png)

**Fig. 35.** A random digital search tree constructed by Algorithm D.

We can use a generating function to describe the pertinent characteristics of a digital search tree. If there are $a_l$ internal nodes on level $l$, consider the generating function $a(z) = \sum_l a_l z^l$; for example, the generating function corresponding to Fig. 35 is $a(z) = 1 + 2z + 4z^2 + 5z^3 + 4z^4$. If there are $b_l$ external nodes on level $l$, and if $b(z) = \sum_l b_l z^l$, we have
$$b(z) = 1 + (2z - 1)a(z) \tag{7}$$
by exercise 6.2.1–25. For example, $1 + (2z - 1)(1 + 2z + 4z^2 + 5z^3 + 4z^4) = 3z^3 + 6z^4 + 8z^5$. The average number of bit inspections made in a random successful search is $a'(1)/a(1)$, since $a'(1)$ is the internal path length of the tree and $a(1)$ is the number of internal nodes. The average number of bit inspections made in a random *unsuccessful* search is $\sum_l l b_l 2^{-l} = \frac{1}{2}b'(\frac{1}{2}) = a(\frac{1}{2})$, since we end up at a given external node on level $l$ with probability $2^{-l}$. The number of comparisons is the same as the number of bit inspections, plus one in a successful search. For example, in Fig. 35, a successful search will take $2\frac{9}{16}$ bit inspections and $3\frac{9}{16}$ comparisons, on the average; an unsuccessful search will take $3\frac{7}{8}$ of each.

Now let $g_N(z)$ be the "average" $a(z)$ for trees with $N$ nodes; in other words, $g_N(z)$ is the sum $\sum p_T a_T(z)$ over all binary digital search trees $T$ with $N$ internal nodes, where $a_T(z)$ is the generating function for the internal nodes of $T$ and $p_T$ is the probability that $T$ occurs when $N$ random numbers are inserted using Algorithm D. Then the average number of bit inspections will be $g_N'(1)/N$ in a successful search, $g_N(\frac{1}{2})$ in an unsuccessful search.

We can compute $g_N(z)$ by mimicking the tree construction process, as follows. If $a(z)$ is the generating function for a tree of $N$ nodes, we can form $N + 1$ trees from it by making the next insertion into any one of the external node positions. The insertion goes into a given external node on level $l$ with probability $2^{-l}$; hence the sum of the generating functions for the $N + 1$ new trees, multiplied by the probability of occurrence, is $a(z) + b(\frac{1}{2}z) = a(z) + 1 + (z - 1)a(\frac{1}{2}z)$.

---

<!-- [Vol. 3 | Book Page 504 | PDF Page 515] -->
<a id="page-504"></a>

Averaging over all trees for $N$ nodes, it follows that
$$g_{N+1}(z) = g_N(z) + 1 + (z - 1)g_N\bigl(\tfrac{1}{2}z\bigr); \qquad g_0(z) = 0. \tag{8}$$
The corresponding generating function for external nodes,
$$h_N(z) = 1 + (2z - 1)g_N(z),$$
is somewhat easier to work with, because (8) is equivalent to the formula
$$h_{N+1}(z) = h_N(z) + (2z - 1)h_N\bigl(\tfrac{1}{2}z\bigr); \qquad h_0(z) = 1. \tag{9}$$
Applying this rule repeatedly, we find that
$$\begin{aligned}
h_{N+1}(z) &= h_{N-1}(z) + 2(2z - 1)h_{N-1}\bigl(\tfrac{1}{2}z\bigr) + (2z - 1)(z - 1)h_{N-1}\bigl(\tfrac{1}{4}z\bigr) \\
&= h_{N-2}(z) + 3(2z - 1)h_{N-2}\bigl(\tfrac{1}{2}z\bigr) + 3(2z - 1)(z - 1)h_{N-2}\bigl(\tfrac{1}{4}z\bigr) \\
&\qquad + (2z - 1)(z - 1)\bigl(\tfrac{1}{2}z - 1\bigr)h_{N-2}\bigl(\tfrac{1}{8}z\bigr)
\end{aligned}$$
and so on, so that eventually we have
$$h_N(z) = \sum_k \binom{N}{k} \prod_{j=0}^{k-1} (2^{1-j}z - 1); \tag{10}$$
$$g_N(z) = \sum_{k \ge 0} \binom{N}{k + 1} \prod_{j=0}^{k-1} (2^{-j}z - 1). \tag{11}$$
For example, $g_4(z) = 4 + 6(z - 1) + 4(z - 1)(\frac{1}{2}z - 1) + (z - 1)(\frac{1}{2}z - 1)(\frac{1}{4}z - 1)$. These formulas make it possible to express the quantities we are looking for as sums of products:
$$\bar{C}_N = g_N'(1) = \sum_{k \ge 0} \binom{N}{k + 2} \prod_{j=1}^k (2^{-j} - 1); \tag{12}$$
$$g_N\bigl(\tfrac{1}{2}\bigr) = \sum_{k \ge 0} \binom{N}{k + 1} \prod_{j=1}^k (2^{-j} - 1) = \bar{C}_{N+1} - \bar{C}_N. \tag{13}$$
It is not at all obvious that this formula for $\bar{C}_N$ satisfies (6)!

Unfortunately, these expressions are not suitable for calculation or for finding an asymptotic expansion, since $2^{-j} - 1$ is negative; we get large terms and a lot of cancellation. A more useful formula for $\bar{C}_N$ can be obtained by applying the partition identities of exercise 5.1.1–16. We have
$$\begin{aligned}
\bar{C}_N &= \left( \prod_{j \ge 1} (1 - 2^{-j}) \right) \sum_{k \ge 0} \binom{N}{k + 2} (-1)^k \prod_{l \ge 0} (1 - 2^{-l-k-1})^{-1} \\
&= \left( \prod_{j \ge 1} (1 - 2^{-j}) \right) \sum_{k \ge 0} \binom{N}{k + 2} (-1)^k \sum_{m \ge 0} (2^{-k-1})^m \prod_{r=1}^m (1 - 2^{-r})^{-1}
\end{aligned}$$

---

<!-- [Vol. 3 | Book Page 505 | PDF Page 516] -->
<a id="page-505"></a>

$$\begin{aligned}
&= \sum_{m \ge 0} 2^m \left( \sum_k \binom{N}{k} (-2^{-m})^k - 1 + 2^{-m}N \right) \prod_{j \ge 0} (1 - 2^{-j-m-1}) \\
&= \sum_{m \ge 0} 2^m \bigl( (1 - 2^{-m})^N - 1 + 2^{-m}N \bigr) \sum_{n \ge 0} (-2^{-m-1})^n \frac{2^{-n(n-1)/2}}{\prod_{r=1}^n (1 - 2^{-r})}.
\end{aligned} \tag{14}$$
This may not seem at first glance to be an improvement over Eq. (12), but it has the great advantage that the sum on $m$ converges rapidly for each fixed $n$. A precisely analogous situation occurred for the trie case in Eqs. 5.2.2–(38) and 5.2.2–(39); in fact, if we consider only the terms of (14) with $n = 0$, we have exactly $N - 1$ plus the number of bit inspections in a binary trie. We can now proceed to get the asymptotic value in essentially the same way as before; see exercise 27. [The derivation above is largely based on an approach suggested by A. J. Konheim and D. J. Newman, *Discrete Mathematics* **4** (1973), 57–63.]

![Fig. 36. Patricia constructs this tree instead of Fig. 34.](../../assets/vol3/fig_06_36_patricia_random_tree.png)

**Fig. 36.** Patricia constructs this tree instead of Fig. 34.

Finally let us take a mathematical look at Patricia. In her case the binary tree is like the corresponding binary trie on the same keys, but squashed together (because the `SKIP` fields eliminate 1-way branching), so that there are always exactly $N - 1$ internal nodes and $N$ external nodes. Figure 36 shows the Patrician tree corresponding to the sixteen keys in the trie of Fig. 34. The number shown in each branch node is the amount of `SKIP`; the keys are indicated with the external nodes, although the external node is not explicitly present (there is actually a tagged link to an internal node that references the `TEXT`, in place of each external node.) For the purposes of analysis, we may assume that external nodes exist as shown.

Since successful searches with Patricia end at external nodes, the average number of bit inspections made in a random successful search will be the external path length, divided by $N$. If we form the generating function $b(z)$ for external

---

<!-- [Vol. 3 | Book Page 506 | PDF Page 517] -->
<a id="page-506"></a>

nodes as above, this will be $b'(1)/b(1)$. An *unsuccessful* search with Patricia also ends at an external node, but weighted with probability $2^{-l}$ for external nodes on level $l$, so the average number of bit inspections is $\frac{1}{2}b'(\frac{1}{2})$. For example, in Fig. 36 we have $b(z) = 3z^3 + 8z^4 + 3z^5 + 2z^6$; therefore there are $4\frac{1}{4}$ bit inspections per successful search and $3\frac{25}{32}$ per unsuccessful search, on the average.

Let $h_n(z)$ be the "average" $b(z)$ for a Patrician tree constructed with $n$ external nodes, using uniformly distributed keys. The recurrence relation
$$h_n(z) = 2^{1-n} \sum_k \binom{n}{k} h_k(z) \bigl(z + \delta_{kn}(1 - z)\bigr), \quad h_0(z) = 0, \quad h_1(z) = 1 \tag{15}$$
appears to have no simple solution. But fortunately, there is a simple recurrence for the average external path length $h_n'(1)$, since
$$\begin{aligned}
h_n'(1) &= 2^{1-n} \sum_k \binom{n}{k} h_k'(1) + 2^{1-n} \sum_k \binom{n}{k} k(1 - \delta_{kn}) \\
&= n - 2^{1-n}n + 2^{1-n} \sum_k \binom{n}{k} h_k'(1).
\end{aligned} \tag{16}$$
Since this has the form of (6), we can use the methods already developed to solve for $h_n'(1)$, which turns out to be exactly $n$ less than the corresponding number of bit inspections in a random binary trie. Thus, the `SKIP` fields save us about one bit inspection per successful search, on random data. (See exercise 31.) The redundancy of typical real data will lead to greater savings.

When we try to find the average number of bit inspections for a random *unsuccessful* search by Patricia, we obtain the recurrence
$$a_n = 1 + \frac{1}{2^n - 2} \sum_{k < n} \binom{n}{k} a_k, \quad \text{for } n \ge 2; \qquad a_0 = a_1 = 0. \tag{17}$$
Here $a_n = \frac{1}{2}h_n'(\frac{1}{2})$. This does *not* have the form of any recurrence we have studied, nor is it easily transformed into such a recurrence. The theory of Mellin transforms, introduced in Section 5.2.2 and the references cited there, provides a high-level way to deal with recurrences that have a digital character. It turns out that the solution to (17) involves the Bernoulli numbers:
$$\frac{n a_{n-1}}{2} - n + 2 = \sum_{k=2}^{n-1} \binom{n}{k} \frac{B_k}{2^{k-1} - 1}, \qquad \text{for } n \ge 2. \tag{18}$$
This formula is probably the hardest asymptotic nut we have yet had to crack; the solution in exercise 34 is an instructive review of many things we have done before, with some slightly different twists.

**Summary of the analyses.** As a result of all the complicated mathematics in this section, the following facts are perhaps the most noteworthy:

a) The number of nodes needed to store $N$ random keys in an $M$-ary trie, with the trie branching terminated for subfiles of $\le s$ keys, is approximately $N/(s \ln M)$. This approximation is valid for large $N$, small $s$, and small $M$.

---

<!-- [Vol. 3 | Book Page 507 | PDF Page 518] -->
<a id="page-507"></a>

Since a trie node involves $M$ link fields, we will need only about $N/\ln M$ link fields if we choose $s = M$.

b) The number of digits or characters examined during a random search is approximately $\log_M N$ for all methods considered. When $M = 2$, the various analyses give us the following more accurate approximations to the number of bit inspections:

| Method | Successful | Unsuccessful |
| :--- | :---: | :---: |
| Trie search | $\lg N + 1.33275$ | $\lg N - 0.10995$ |
| Digital tree search | $\lg N - 1.71665$ | $\lg N - 0.27395$ |
| Patricia | $\lg N + 0.33275$ | $\lg N - 0.31875$ |

(These approximations can all be expressed in terms of fundamental mathematical constants; for example, $0.31875$ stands for $(\ln \pi - \gamma)/\ln 2 - 1/2$.)

c) "Random" data here means that the $M$-ary digits are uniformly distributed, as if the keys were real numbers between $0$ and $1$ expressed in $M$-ary notation. Digital search methods are insensitive to the order in which keys are entered into the file (except for Algorithm D, which is only slightly sensitive to the order); but they are very sensitive to the distribution of digits. For example, if $0$ bits are much more common than $1$ bits, the trees will become much more skewed than they would be for random data as considered in the analyses cited above. Exercise 5.2.2–53 works out one example of what happens when the data is biased in this way.

### EXERCISES

**1.** [*00*] If a tree has leaves, what does a trie have?

**2.** [*20*] Design an algorithm for the insertion of a new key into an $M$-ary trie, using the conventions of Algorithm T.

**3.** [*21*] Design an algorithm for the deletion of a key from an $M$-ary trie, using the conventions of Algorithm T.

► **4.** [*21*] Most of the 360 entries in Table 1 are blank (null links). But we can compress the table into only 49 entries, by overlapping nonblank entries with blank ones as follows:

![Compressed trie table for Exercise 4](../../assets/vol3/fig_06_03_ex04_compressed_trie.png)

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entry** | | (10) | | `WAS` | `THAT` | (11) | `OF` | `BE` | `THE` | `HIS` | `WHICH` | `WITH` | `THIS` | | (12) | `ON` | `I` | `HE` | `A` | `OR` | (2) | (3) | `TO` | `HAD` | |

| Position | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 | 48 | 49 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Entry** | (4) | `BUT` | (5) | (6) | `FOR` | `BY` | `IN` | `FROM` | `AND` | `NOT` | (7) | `HER` | `ARE` | `IS` | `IT` | `AS` | `AT` | (8) | | `HAVE` | (9) | | `YOU` | |

(Nodes (1), (2), $\dots$, (12) of Table 1 begin, respectively, at positions 20, 19, 3, 14, 1, 17, 1, 7, 3, 20, 18, 4 within this compressed table.)

Show that if the compressed table is substituted for Table 1, Program T will still work, but not quite as fast.

---

<!-- [Vol. 3 | Book Page 508 | PDF Page 519] -->
<a id="page-508"></a>

► **5.** [*M26*] (Y. N. Patt.) The trees of Fig. 31 have their letters arranged in alphabetic order within each family. This order is not necessary, and if we rearrange the order of nodes within the families before constructing binary tree representations such as (2) we may get a faster search. What rearrangement of Fig. 31 is optimum from this standpoint? (Use the frequency assumptions of Fig. 32, and find the forest that minimizes the successful search time when it has been represented as a binary tree.)

**6.** [*15*] What digital search tree is obtained if the fifteen 4-bit binary keys $0001, 0010, 0011, \dots, 1111$ are inserted in increasing order by Algorithm D? (Start with $0001$ at the root and then do fourteen insertions.)

► **7.** [*M26*] If the fifteen keys of exercise 6 are inserted in a different order, we might get a different tree. Of all the $15!$ possible permutations of these keys, which is the *worst*, in the sense that it produces a tree with the greatest internal path length?

**8.** [*20*] Consider the following changes to Algorithm D, which have the effect of eliminating variable $K'$: Change "$K'$" to "$K$" in both places in step D2, and delete the operation "$K' \leftarrow K$" from step D1. Will the resulting algorithm still be valid for searching and insertion?

**9.** [*21*] Write a `MIX` program for Algorithm D, and compare it to Program 6.2.2T. You may use binary operations such as `SLB` (shift left AX binary), `JAE` (jump if A even), etc.; and you may also use the idea of exercise 8 if it helps.

**10.** [*23*] Given a file in which all the keys are $n$-bit binary numbers, and given a search argument $K = b_1 b_2 \dots b_n$, suppose we want to find the maximum value of $k$ such that there is a key in the file beginning with the bit pattern $b_1 b_2 \dots b_k$. How can we do this efficiently if the file is represented as
- a) a binary search tree (Algorithm 6.2.2T)?
- b) a binary trie (Algorithm T)?
- c) a binary digital search tree (Algorithm D)?

**11.** [*21*] Can Algorithm 6.2.2D be used without change to delete a node from a digital search tree?

**12.** [*25*] After a random element is deleted from a random digital search tree constructed by Algorithm D, is the resulting tree still random? (See exercise 11 and Theorem 6.2.2H.)

**13.** [*20*] (*$M$-ary digital searching.*) Explain how Algorithms T and D can be combined into a generalized algorithm that is essentially the same as Algorithm D when $M = 2$. What changes would be made to Table 1, if your algorithm is used for $M = 30$?

► **14.** [*25*] Design an efficient algorithm that can be performed just after Algorithm P has terminated successfully, to locate *all* places where $K$ appears in the `TEXT`.

**15.** [*28*] Design an efficient algorithm that can be used to construct the tree used by Patricia, or to insert new `TEXT` references into an existing tree. Your insertion algorithm should refer to the `TEXT` array at most twice.

**16.** [*22*] Why is it desirable for Patricia to make the restriction that no key is a prefix of another?

**17.** [*M25*] Find a way to express the solution of the recurrence
$$x_0 = x_1 = 0, \qquad x_n = a_n + m^{1-n} \sum_k \binom{m}{k} (m - 1)^{n-k} x_k, \qquad n \ge 2,$$
in terms of binomial transforms, by generalizing the technique of exercise 5.2.2–36.

---

<!-- [Vol. 3 | Book Page 509 | PDF Page 520] -->
<a id="page-509"></a>

**18.** [*M21*] Use the result of exercise 17 to express the solutions to (4) and (5) in terms of functions $U_n$ and $V_n$ analogous to those defined in exercise 5.2.2–38.

**19.** [*HM23*] Find the asymptotic value of the function
$$K(n, s, m) = \sum_{k \ge 2} \binom{n}{k} \binom{k}{s} \frac{(-1)^k}{m^{k-1} - 1}$$
to $O(1)$ as $n \to \infty$, for fixed $s \ge 0$ and $m > 1$. [The case $s = 0$ has already been solved in exercise 5.2.2–50, and the case $s = 1$, $m = 2$ has been solved in exercise 5.2.2–48.]

► **20.** [*M30*] Consider $M$-ary trie memory in which we use a sequential search whenever reaching a subfile of $s$ or fewer keys. (Algorithm T is the special case $s = 1$.) Apply the results of the preceding exercises to analyze
- a) the average number of trie nodes;
- b) the average number of digit or character inspections in a successful search; and
- c) the average number of comparisons made in a successful search.

State your answers as asymptotic formulas as $N \to \infty$, for fixed $M$ and $s$; the answer for (a) should be correct to within $O(1)$, and the answers for (b) and (c) should be correct to within $O(N^{-1})$. [When $M = 2$, this analysis applies also to the modified radix exchange sort, in which subfiles of size $\le s$ are sorted by insertion.]

**21.** [*M25*] How many of the nodes, in a random $M$-ary trie containing $N$ keys, have a null pointer in table entry 0? (For example, 9 of the 12 nodes in Table 1 have a null pointer in the "`⊔`" position. "Random" in this exercise means as usual that the digits of the keys are uniformly distributed between $0$ and $M - 1$.)

**22.** [*M25*] How many trie nodes are on level $l$ of a random $M$-ary trie containing $N$ keys, for $l = 0, 1, 2, \dots$?

**23.** [*M26*] How many digit inspections are made on the average during an *unsuccessful* search in an $M$-ary trie containing $N$ random keys?

**24.** [*M30*] Consider an $M$-ary trie that has been represented as a forest (see Fig. 31). Find exact and asymptotic expressions for
- a) the average number of nodes in the forest;
- b) the average number of times "$\text{P} \leftarrow \text{RLINK(P)}$" is performed during a random successful search.

► **25.** [*M24*] The mathematical derivations of asymptotic values in this section have been quite difficult, involving complex variable theory, because it is desirable to get more than just the leading term of the asymptotic behavior (and the second term is intrinsically complicated). The purpose of this exercise is to show that elementary methods are good enough to deduce some of the results in weaker form.
- a) Prove by induction that the solution to (4) satisfies $A_N \le M(N - 1)/(M - 1)$.
- b) Let $D_N = C_N - N H_{N-1}/\ln M$, where $C_N$ is defined by (5). Prove that $D_N = O(N)$; hence $C_N = N \log_M N + O(N)$. [*Hint:* Use (a) and Theorem 1.2.7A.]

**26.** [*23*] Determine the value of the infinite product
$$\bigl(1 - \tfrac{1}{2}\bigr)\bigl(1 - \tfrac{1}{4}\bigr)\bigl(1 - \tfrac{1}{8}\bigr)\bigl(1 - \tfrac{1}{16}\bigr)\dots$$
correct to five decimal places, by hand calculation. [*Hint:* See exercise 5.1.1–16.]

**27.** [*HM31*] What is the asymptotic value of $\bar{C}_N$, as given by (14), to within $O(1)$?

---

<!-- [Vol. 3 | Book Page 510 | PDF Page 521] -->
<a id="page-510"></a>

**28.** [*HM26*] Find the asymptotic average number of digit inspections when searching in a random $M$-ary digital search tree, for general $M \ge 2$. Consider both successful and unsuccessful search, and give your answer to within $O(N^{-1})$.

**29.** [*HM40*] What is the asymptotic average number of nodes, in an $M$-ary digital search tree, for which all $M$ links are null? (We might save memory space by eliminating such nodes; see exercise 13.)

**30.** [*M24*] Show that the Patrician generating function $h_n(z)$ defined in (15) can be expressed in the rather horrible form
$$n \sum_{m \ge 1} z^m \left( \sum_{\substack{a_1 + \dots + a_m = n - 1 \\ a_1, \dots, a_m \ge 1}} \binom{n - 1}{a_1, \dots, a_m} \frac{1}{(2^{a_1} - 1)(2^{a_1+a_2} - 1)\dots(2^{a_1+\dots+a_m} - 1)} \right).$$
[Thus, if there is a simple formula for $h_n(z)$, we will be able to simplify this rather ungainly expression.]

**31.** [*M21*] Solve the recurrence (16).

**32.** [*M21*] What is the average value of the sum of all `SKIP` fields in a random Patrician tree with $N - 1$ internal nodes?

**33.** [*M30*] Prove that (18) is a solution to the recurrence (17). [*Hint:* Consider the generating function $A(z) = \sum_{n \ge 0} a_n z^n / n!$.]

**34.** [*HM40*] The purpose of this exercise is to find the asymptotic behavior of (18).
- a) Prove that, if $n \ge 2$,
$$\frac{1}{n} \sum_{2 \le k < n} \binom{n}{k} \frac{B_k}{2^{k-1} - 1} = \sum_{j \ge 1} \left( \frac{1^{n-1} + 2^{n-1} + \dots + (2^j - 1)^{n-1}}{2^{j(n-1)}} - \frac{2^j}{n} + \frac{1}{2} \right).$$
- b) Show that the summand in (a) is approximately $1/(e^x - 1) - 1/x + 1/2$, where $x = n/2^j$; the resulting sum equals the original sum plus $O(n^{-1})$.
- c) Show that
$$\frac{1}{e^x - 1} - \frac{1}{x} + \frac{1}{2} = \frac{1}{2\pi i} \int_{-\frac{1}{2} - i\infty}^{-\frac{1}{2} + i\infty} \zeta(z)\Gamma(z)x^{-z}\,dz, \qquad \text{for real } x > 0.$$
- d) Therefore the sum equals
$$\frac{1}{2\pi i} \int_{-\frac{1}{2} - i\infty}^{-\frac{1}{2} + i\infty} \frac{\zeta(z)\Gamma(z)n^{-z}}{2^{-z} - 1}\,dz + O(n^{-1});$$
evaluate this integral.

► **35.** [*M20*] What is the probability that Patricia's tree on five keys will be

![Patrician tree on five keys with SKIP fields a, b, c, d](../../assets/vol3/fig_06_03_ex35_patricia_tree.png)

with the `SKIP` fields $a, b, c, d$ as shown? (Assume that the keys have independent random bits, and give your answer as a function of $a, b, c,$ and $d$.)

---

<!-- [Vol. 3 | Book Page 511 | PDF Page 522] -->
<a id="page-511"></a>

**36.** [*M25*] There are five binary trees with three internal nodes. If we consider how frequently each particular one of these occurs as the search tree in various algorithms, for random data, we find the following different probabilities:

![Five binary trees with three internal nodes](../../assets/vol3/fig_06_03_ex36_five_trees.png)

| Algorithm | Tree 1 | Tree 2 | Tree 3 | Tree 4 | Tree 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Tree search (Algorithm 6.2.2T) | $\dfrac{1}{6}$ | $\dfrac{1}{6}$ | $\dfrac{1}{3}$ | $\dfrac{1}{6}$ | $\dfrac{1}{6}$ |
| Digital tree search (Algorithm D) | $\dfrac{1}{8}$ | $\dfrac{1}{8}$ | $\dfrac{1}{2}$ | $\dfrac{1}{8}$ | $\dfrac{1}{8}$ |
| Patricia (Algorithm P) | $\dfrac{1}{7}$ | $\dfrac{1}{7}$ | $\dfrac{3}{7}$ | $\dfrac{1}{7}$ | $\dfrac{1}{7}$ |

(Notice that the digital search tree tends to be balanced more often than the others.) In exercise 6.2.2–5 we found that the probability of a tree in the tree search algorithm was $\prod(1/s(x))$, where the product is over all internal nodes $x$, and $s(x)$ is the number of internal nodes in the subtree rooted at $x$. Find similar formulas for the probability of a tree in the case of (a) Algorithm D; (b) Algorithm P.

► **37.** [*M22*] Consider a binary tree with $b_l$ external nodes on level $l$. The text observes that the running time for unsuccessful searching in digital search trees is not directly related to the external path length $\sum l b_l$, but instead it is essentially proportional to the *modified external path length* $\sum l b_l 2^{-l}$. Prove or disprove: The smallest modified external path length, over all trees with $N$ external nodes, occurs when all of the external nodes appear on at most two adjacent levels. (See exercise 5.3.1–20.)

**38.** [*M40*] Develop an algorithm to find the $n$-node tree having the minimum value of $\alpha \cdot (\text{internal path length}) + \beta \cdot (\text{modified external path length})$, given $\alpha$ and $\beta$, in the sense of exercise 37.

**39.** [*M43*] Develop an algorithm to find optimum digital search trees, analogous to the optimum binary search trees considered in Section 6.2.2.

► **40.** [*25*] Let $a_0 a_1 a_2 \dots$ be a periodic binary sequence with $a_{N+k} = a_k$ for all $k \ge 0$. Show that there is a way to represent any fixed sequence of this type in $O(N)$ memory locations, so that the following operation can be done in only $O(N)$ steps: Given any binary pattern $b_0 b_1 \dots b_{n-1}$, determine how often the pattern occurs in the period (thus, find how many values of $p$ exist with $0 \le p < N$ and $b_k = a_{p+k}$ for $0 \le k < n$). The length $n$ of the pattern is variable as well as the pattern itself. Assume that each memory location is big enough to hold arbitrary integers between $0$ and $N$. [*Hint:* See exercise 14.]

**41.** [*HM28*] This is an application to group theory. Let $G$ be the free group on the letters $\{a_1, \dots, a_n\}$, namely the set of all strings $\alpha = b_1 \dots b_r$, where each $b_i$ is one of the $a_j$ or $a_j^-$ and no adjacent pair $a_j a_j^-$ or $a_j^- a_j$ occurs. The inverse of $\alpha$ is $b_r^- \dots b_1^-$, and we multiply two such strings by concatenating them and cancelling adjacent inverse pairs. Let $H$ be the subgroup of $G$ generated by the strings $\{\beta_1, \dots, \beta_p\}$, namely the set of all elements of $G$ that can written as products of the $\beta$'s and their inverses. According to a well-known theorem of Jakob Nielsen (see Marshall Hall, *The Theory of Groups* (New

---

<!-- [Vol. 3 | Book Page 512 | PDF Page 523] -->
<a id="page-512"></a>

York: Macmillan, 1959), Chapter 7), we can always find generators $\theta_1, \dots, \theta_m$ of $H$, with $m \le p$, having the property that the middle character of $\theta_i$ (or at least one of the two central characters of $\theta_i$ if it has even length) is never cancelled in the expressions $\theta_i \theta_j^e$ or $\theta_j^e \theta_i$, $e = \pm 1$, unless $j = i$ and $e = -1$. This property implies that there is a simple algorithm for testing whether an arbitrary element of $G$ is in $H$: Record the $2m$ keys $\theta_1, \dots, \theta_m, \theta_1^-, \dots, \theta_m^-$ in a character-oriented search tree, using the $2n$ letters $a_1, \dots, a_n, a_1^-, \dots, a_n^-$. Let $\alpha = b_1 \dots b_r$ be a given element of $G$; if $r = 0$, $\alpha$ is obviously in $H$. Otherwise look up $\alpha$, finding the longest prefix $b_1 \dots b_k$ that matches a key. If there is more than one key beginning with $b_1 \dots b_k$, $\alpha$ is not in $H$; otherwise let the unique such key be $b_1 \dots b_k c_1 \dots c_l = \theta_i^e$, and replace $\alpha$ by $\theta_i^{-e}\alpha = c_l^- \dots c_1^- b_{k+1} \dots b_r$. If this new value of $\alpha$ is longer than the old (that is, if $l > k$), $\alpha$ is not in $H$; otherwise repeat the process on the new value of $\alpha$. The Nielsen property implies that this algorithm will always terminate. If $\alpha$ is eventually reduced to the null string, we can reconstruct the representation of the original $\alpha$ as a product of $\theta$'s.

For example, let $\{\theta_1, \theta_2, \theta_3\} = \{bbb, b^-a^-b^-, ba^-b\}$ and $\alpha = bbabaab$. The forest

![Character-oriented search forest for Nielsen subgroup reduction](../../assets/vol3/fig_06_03_ex41_nielsen_forest.png)

can be used with the algorithm above to deduce that $\alpha = \theta_1 \theta_3^- \theta_1 \theta_3^- \theta_2^-$. Implement this algorithm, given the $\theta$'s as input to your program.

**42.** [*23*] (*Front and rear compression.*) When a set of binary keys is being used as an index, to partition a larger file, we need not store the full keys. For example, if the sixteen keys of Fig. 34 are used, they can be truncated at the right, as soon as enough digits have been given to identify them uniquely: $0000, 0001, 00100, 00101, 010, \dots, 1110001$. These truncated keys can be used to partition a file into seventeen parts, where for example the fifth part consists of all keys beginning with $0011$ or $010$, and the last part contains all keys beginning with $111001$, $11101$, or $1111$. The truncated keys can be represented more compactly if we suppress all leading digits common to the previous key: $0000, \diamond\diamond\diamond 1, \diamond\diamond 100, \diamond\diamond\diamond\diamond 1, \diamond 10, \dots, \diamond\diamond\diamond\diamond\diamond\diamond 1$. The bit following a $\diamond$ is always $1$, so it may be suppressed. A large file will have many $\diamond$'s, and we need store only the number of $\diamond$'s and the values of the following bits.

Show that the total number of bits in the compressed file, excluding $\diamond$'s and the following $1$ bits, is always equal to the number of nodes in the binary trie for the keys.

(Consequently the average total number of such bits in the entire index is about $N/\ln 2$, only $1.44$ bits per key. This compression technique was shown to the author by A. Heller and R. L. Johnsen. Still further compression is possible, since we need only represent the trie structure; see Theorem 2.3.1A.)

**43.** [*HM42*] Analyze the height of a random $M$-ary trie that has $N$ keys and cutoff parameter $s$ as in exercise 20. (When $s = 1$, this is the length of the longest common prefix of $N$ long random words in an $M$-ary alphabet.)

► **44.** [*30*] (J. L. Bentley and R. Sedgewick.) Explore a ternary representation of tries, in which left and right links correspond to the horizontal branches of (2) while middle links correspond to the downward branches.
