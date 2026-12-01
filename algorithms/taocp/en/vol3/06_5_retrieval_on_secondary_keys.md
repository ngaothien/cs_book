<!-- [Vol. 3 | Book Page 559 | PDF Page 570] -->
<a id="page-559"></a>

# 6.5. RETRIEVAL ON SECONDARY KEYS

WE HAVE NOW COMPLETED our study of searching for *primary keys*, namely for keys that uniquely specify a record in a file. But it is sometimes necessary to conduct a search based on the values of other fields in the records besides the primary key; these other fields are often called *secondary keys* or *attributes* of the record. For example, in an enrollment file that contains information about the students at a university, it may be desirable to search for all sophomores from Ohio who are not majoring in mathematics or statistics; or to search for all unmarried French-speaking graduate student women; etc.

In general, we assume that each record contains several attributes, and we want to search for all records that have certain values of certain attributes. The specification of the desired records is called a *query*. Queries are usually restricted to at most the following three types:
- a) A *simple query* that gives a specific value of a specific attribute; for example, `MAJOR = MATHEMATICS`, or `RESIDENCE.STATE = OHIO`.
- b) A *range query* that gives a specific range of values for a specific attribute; for example, `COST < $18.00`, or `21 < AGE <= 23`.
- c) A *Boolean query* that consists of the previous types combined with the operations `AND`, `OR`, `NOT`; for example,
  ```text
  (CLASS = SOPHOMORE) AND (RESIDENCE.STATE = OHIO)
    AND NOT ((MAJOR = MATHEMATICS) OR (MAJOR = STATISTICS))
  ```

The problem of discovering efficient search techniques for these three types of queries is already quite difficult, and therefore queries of more complicated types are usually not considered. For example, a railroad company might have a file giving the current status of all its freight cars; a query such as "find all empty refrigerator cars within 500 miles of Seattle" would not be explicitly allowed, unless "distance from Seattle" were an attribute stored within each record instead of a complicated function to be deduced from other attributes. And the use of logical quantifiers, in addition to `AND`, `OR`, and `NOT`, would introduce further complications, limited only by the imagination of the query-poser; given a file of baseball statistics, for example, we might ask for the longest consecutive hitting streak in night games. These examples are complicated, but they can still be handled by taking one pass through a suitably arranged file. Other queries are even more difficult — for example, to find all pairs of records that have the same values on five or more attributes (without specifying which attributes must match). Such queries may be regarded as general programming tasks that are beyond the scope of this discussion, although they can often be broken down into subproblems of the kind considered here.

Before we begin to study the various techniques for secondary key retrieval, it is important to put the subject in a proper economic context. Although a vast number of applications fit into the general framework of the three types of queries outlined above, not many of these applications are really suited to the sophisticated techniques we shall be studying, and some of them are better done

<!-- [Vol. 3 | Book Page 560 | PDF Page 571] -->
<a id="page-560"></a>
by hand than by machine! People climb Mt. Everest "because it is there" and because tools have been developed that make the climb possible; similarly, when faced with a mountain of data, people are tempted to use a computer to find the answer to the most difficult queries they can dream up, in an online real-time environment, without properly balancing the cost. The desired calculations are possible, but they're not right for everyone's application.

For example, consider the following simple approach to secondary key retrieval: After *batching* a number of queries, we can do a sequential search through the entire file, retrieving all the relevant records. ("Batching" means that we accumulate a number of queries before doing anything about them.) This method is quite satisfactory if the file isn't too large and if the queries don't have to be handled immediately. It can be used even with tape files, and it only ties up the computer at odd intervals, so it will tend to be very economical in terms of equipment costs. Moreover, it will even handle computational queries of the "distance to Seattle" type discussed above.

Another simple way to facilitate secondary key retrieval is to let *people* do part of the work, by providing them with suitable printed indexes to the information. This method is often the most reasonable and economical way to proceed (provided, of course, that the old paper is recycled whenever a new index is printed), especially because people tend to notice interesting patterns when they have convenient access to masses of data.

The applications that are not satisfactorily handled by the simple schemes given above involve very large files for which quick responses to queries are important. Such a situation would occur, for example, if the file were continuously being queried by a number of simultaneous users, or if the queries were being generated by machine instead of by people. Our goal in this section will be to see how well we can do secondary key retrieval with conventional computers, under various assumptions about the file structure. Fortunately, the methods we will discuss are becoming more and more feasible in practice, as the cost of computation continues to decrease dramatically.

A lot of good ideas have been developed for dealing with the problem, but (as the reader will have guessed from all these precautionary remarks) the algorithms are by no means as good as those available for primary key retrieval. Because of the wide variety of files and applications, we will not be able to give a complete discussion of all the possibilities that have been considered, or to analyze the behavior of each algorithm in typical environments. The remainder of this section presents the basic approaches that have been proposed, and it is left to the reader's imagination to decide what combination of techniques is most appropriate in each particular case.

**Inverted files.** The first important class of techniques for secondary key retrieval is based on the idea of an *inverted file*. This does not mean that the file is turned upside down; it means that the roles of records and attributes are reversed. Instead of listing the attributes of a given record, we list the records having a given attribute.

<!-- [Vol. 3 | Book Page 561 | PDF Page 572] -->
<a id="page-561"></a>
We encounter inverted files (under other names) quite often in our daily lives. For example, the inverted file corresponding to a Russian-English dictionary is an English-Russian dictionary. The inverted file corresponding to this book is the index that appears at the close of the book. Accountants traditionally use "double-entry bookkeeping," where all transactions are entered both in a cash account and in a customer account, so that the current cash position and the current customer liability are both readily accessible.

In general, an inverted file usually doesn't stand by itself; it is to be used together with the original uninverted file. It provides duplicate, redundant information in order to speed up secondary key retrieval. The components of an inverted file are called *inverted lists*, namely the lists of all records having a given value of some attribute.

Like all lists, the inverted lists can be represented in many ways within a computer, and different modes of representation are appropriate at different times. Some secondary key fields have only two values (for example, "`SEX`"), and the corresponding inverted lists are quite long; but other fields typically have a great many values with few duplications (for example, "`PHONENUMBER`").

Imagine that we want to store the information in a telephone directory so that all entries can be retrieved on the basis of either name, phone number, or residence address. One solution is simply to make three separate files, oriented to retrieval on each type of key. Another idea is to combine the files, for example by making three hash tables that serve as the list heads for the chaining method. In the latter scheme, each record of the file would be an element of three lists, and it would therefore contain three link fields; this is the so-called *multilist* method illustrated in Fig. 13 of Section 2.2.6 and discussed further below. A third possibility is to combine the three files into one super file, by analogy with library card catalogues in which author cards, title cards, and subject cards are all alphabetized together.

A consideration of the format used in the index to this book leads to further ideas on inverted list representation. For secondary key fields in which there are typically five or so entries per attribute value, we can simply make a short sequential list of the record locations (analogous to page locations in a book index), following the key value. If related records tend to be clustered consecutively, a range specification code (for examples, pages 559–582) is useful. If the records in the file tend to be reallocated frequently, it may be better to use primary keys instead of record locations in the inverted files, so that no updating needs to be done when the locations change; for example, references to Bible passages are always given by chapter and verse, and the index to some books is based on paragraph numbers instead of page numbers.

None of these ideas is especially appropriate for the case of a two-valued attribute like "`SEX`". In such a case only one inverted list is needed, of course, since the non-males will be female and conversely. If each value relates to about half the items of the file, the inverted list will be horribly long, but we can solve the problem rather nicely on a binary computer by using a bit string representation, with each bit specifying the value of a particular record. Thus

<!-- [Vol. 3 | Book Page 562 | PDF Page 573] -->
<a id="page-562"></a>
the bit string `01001011101...` might mean that the first record in the file refers to a male, the second female, the next two male, etc.

Such methods suffice to handle simple queries about specific attribute values. A slight extension makes it possible to treat range queries, except that a comparison-based search scheme (Section 6.2) must be used instead of hashing.

For Boolean queries like "`(MAJOR = MATHEMATICS) AND (RESIDENCE.STATE = OHIO)`", we need to intersect two inverted lists. This can be done in several ways; for example, if both lists are ordered, one pass through each will pick out all common entries. Alternatively, we could select the *shortest* list and look up each of its records, checking the other attributes; but this method works only for `AND`'s, not for `OR`'s, and it is unattractive on external files because it requires many accesses to records that will not satisfy the query.

The same considerations show that a multilist organization as described above is inefficient for Boolean queries on an external file, since it implies many unnecessary accesses. For example, imagine what would happen if the index to this book were organized in a multilist manner: Each entry of the index would refer only to the last page on which its particular subject was mentioned; then on every page there would be a further reference, for each subject on that page, to the previous occurrence of that subject. In order to find all pages relevant to "`[Analysis of algorithms] and [(External sorting) or (External searching)]`", we would need to turn many pages. On the other hand, the same query can be resolved by looking at only two pages of the real index as it actually appears, doing simple operations on the inverted lists in order to find the small subset of pages that satisfy the query.

When an inverted list is represented as a bit string, Boolean combinations of simple queries are, of course, easily performed, because computers can manipulate bit strings at relatively high speed. For mixed queries in which some attributes are represented as sequential lists of record numbers while other attributes are represented as bit strings, it is not difficult to convert the sequential lists into bit strings, then to perform the Boolean operations on these bit strings.

A quantitative example of a hypothetical application may be helpful at this point. Assume that we have 1,000,000 records of 40 characters each, and that our file is stored on `MIXTEC` disks, as described in Section 5.4.9. The file itself therefore fills two disk units, and the inverted lists will probably fill several more. Each track contains 5000 characters = 30,000 bits, so an inverted list for a particular attribute will take up at most 34 tracks. (This maximum number of tracks occurs when the bitstring representation is the shortest possible one.) Suppose that we have a rather involved query that refers to a Boolean combination of 10 inverted lists; in the worst case we will have to read 340 tracks of information from the inverted file, for a total read time of $340 \times 25\text{ ms} = 8.5\text{ sec}$. The average latency delay will be about one half of the read time, but by careful programming we may be able to eliminate the latency. By storing the first track of each bitstring list in one cylinder, and the second track of each list in the next, etc., most of the seek time will be eliminated, so we can estimate the maximum seek time as about $34 \times 26\text{ ms} \approx 0.9\text{ sec}$ (or twice this if two independent disk

<!-- [Vol. 3 | Book Page 563 | PDF Page 574] -->
<a id="page-563"></a>
units are involved). Finally, if $q$ records satisfy the query, we will need about $q \times \bigl(60\text{ ms (seek)} + 12.5\text{ ms (latency)} + 0.2\text{ ms (read)}\bigr)$ extra time to fetch each one for subsequent processing. Thus an optimistic estimate of the total expected time to process this rather complicated query is roughly $(10 + .073q)$ seconds. This may be contrasted with about 210 seconds to read through the entire file at top speed under the same assumptions without using any inverted lists.

This example shows that space optimization is closely related to time optimization in a disk memory; the time to process the inverted lists is roughly the time needed to seek and to read them.

The discussion above has more or less assumed that the file is not growing or shrinking as we query it; what should we do if frequent updates are necessary? In many applications it is sufficient to batch a number of requests for updates, and to take care of them in dull moments when no queries need to be answered. Alternatively, if updating the file has high priority, the method of $B$-trees (Section 6.2.4) is attractive. The entire collection of inverted lists could be made into one huge $B$-tree, with special conventions for the leaves so that the branch nodes contain key values while the leaves contain both keys and lists of pointers of records. File updates can also be handled by other methods that we shall discuss below.

**Geometric data.** A great many applications deal with points, lines, and shapes in spaces of two or more dimensions. One of the first approaches to distance-oriented queries was the "post-office tree" proposed in 1972 by Bruce McNutt. Suppose, for example, that we wish to handle queries like "What is the nearest city to point $x$?", given the value of $x$. Each node of McNutt's tree corresponds to a city $y$ and a "test radius" $r$; the left subtree of this node corresponds to all cities $z$ entered subsequently into this part of the tree such that the distance from $y$ to $z$ is $\le r + \delta$, and the right subtree similarly is for distances $\ge r - \delta$. Here $\delta$ is a given tolerance; cities between $r - \delta$ and $r + \delta$ away from $y$ must be entered in *both* subtrees. Searching in such a tree makes it possible to locate all cities within distance $\delta$ of a given point. (See Fig. 45.)

![Fig. 45. The top levels of an example "post-office tree."](../../assets/vol3/fig_06_45_post_office_tree.png)

**Fig. 45.** The top levels of an example "post-office tree." To search for all cities near a given point $x$, start at the root: If $x$ is within 1800 miles of Las Vegas, go left, otherwise go to the right; then repeat the process until encountering a terminal node. The method of tree construction ensures that all cities within 20 miles of $x$ will be encountered during this search.

<!-- [Vol. 3 | Book Page 564 | PDF Page 575] -->
<a id="page-564"></a>
Several experiments based on this idea were conducted by McNutt and Edward Pring, using the 231 most populous cities in the continental United States in random order as an example database. They let the test radii shrink in a regular manner, replacing $r$ by $0.67r$ when going to the left, and by $0.57r$ when going to the right, except that $r$ was left unchanged when taking the second of two consecutive right branches. The result was that 610 nodes were required in the tree for $\delta = 20$ miles, and 1600 nodes were required for $\delta = 35$ miles. The top levels of their smaller tree are shown in Fig. 45. (In the remaining levels of this tree, Orlando FL appeared below both Jacksonville and Miami. Some cities occurred quite often; for example, 17 of the nodes were for Brockton MA!)

The rapid file growth as $\delta$ increases indicates that post-office trees probably have limited utility. We can do better by working directly with the *coordinates* of each point, regarding the coordinates as attributes or secondary keys; then we can make Boolean queries based on ranges of the keys. For example, suppose that the records of the file refer to North American cities, and that the query asks for all cities with

$$(21.49^\circ \le \texttt{LATITUDE} \le 37.41^\circ) \quad\texttt{AND}\quad (70.34^\circ \le \texttt{LONGITUDE} \le 75.72^\circ).$$

Reference to a map will show that many cities satisfy this `LATITUDE` range, and many satisfy the `LONGITUDE` range, but hardly any cities lie in both ranges. One approach to such *orthogonal range queries* is to partition the set of all possible `LATITUDE` and `LONGITUDE` values rather coarsely, with only a few classes per attribute (for example, by truncating to the next lower multiple of $5^\circ$), then to have one inverted list for each combined (`LATITUDE`, `LONGITUDE`) class. This is like having maps with one page for each local region. Using $5^\circ$ intervals, the query above would refer to eight pages, namely $(20^\circ, 70^\circ)$, $(25^\circ, 70^\circ)$, $\dots$, $(35^\circ, 75^\circ)$. The range query needs to be processed for each of these pages, either by going to a finer partition within the page or by direct reference to the records themselves, depending on the number of records corresponding to that page. In a sense this is a tree structure with two-dimensional branching at each internal node.

A substantial elaboration of this approach, called a *grid file*, was developed by J. Nievergelt, H. Hinterberger, and K. C. Sevcik [*ACM Trans. Database Systems* **9** (1984), 38–71]. If each point $x$ has $k$ coordinates $(x_1, \dots, x_k)$, they divide the $i$th coordinate values into ranges

$$-\infty = g_{i0} < g_{i1} < \cdots < g_{ir_i} = +\infty \tag{1}$$

and locate $x$ by determining indices $(j_1, \dots, j_k)$ such that

$$0 \le j_i < r_i, \qquad g_{ij_i} \le x_i < g_{i(j_i+1)} \qquad \text{for } 1 \le i \le k. \tag{2}$$

All points that have a given value of $(j_1, \dots, j_k)$ are called *cells*. Records for points in the same cell are stored in the same bucket in an external memory. Buckets are also allowed to contain points from several adjacent cells, provided that each bucket corresponds to a $k$-dimensional rectangular region or "supercell." Various strategies for updating the grid boundary values $g_{ij}$ and for splitting or combining buckets are possible; see, for example, K. Hinrichs, *BIT* **25**

<!-- [Vol. 3 | Book Page 565 | PDF Page 576] -->
<a id="page-565"></a>
(1985), 569–592. The characteristics of grid files with random data have been analyzed by M. Regnier, *BIT* **25** (1985), 335–357; P. Flajolet and C. Puech, *JACM* **33** (1986), 371–407, §4.2.

A simpler way to deal with orthogonal range queries was introduced by J. L. Bentley and R. A. Finkel, using structures called *quadtrees* [*Acta Informatica* **4** (1974), 1–9]. In the two-dimensional case of their construction, every node of such a tree represents a rectangle and also contains one of the points in that rectangle; there are four subtrees, corresponding to the four quadrants of the original rectangle relative to the coordinates of the given point. Similarly, in three dimensions there is eight-way branching, and the trees are sometimes called *octrees*. A $k$-dimensional quadtree has $2^k$-way branching.

The mathematical analysis of random quadtrees is quite difficult, but in 1988 the asymptotic form of the expected insertion time for the $N$-th node in a random $k$-dimensional quadtree was determined to be

$$\frac{2}{k} \ln N + O(1), \tag{3}$$

by two groups of researchers working independently: See L. Devroye and L. Laforest, *SICOMP* **19** (1990), 821–832; P. Flajolet, G. Gonnet, C. Puech, and J. M. Robson, *Algorithmica* **10** (1993), 473–500. Notice that when $k = 1$, this result agrees with the well-known formula for insertion into a binary search tree, Eq. 6.2.2–(5). Further work by P. Flajolet, G. Labelle, L. Laforest, and B. Salvy showed in fact that the average internal path length can be expressed in the surprisingly elegant form

$$\sum_{l \ge 2} \binom{N}{l} (-1)^l \prod_{j=3}^l \left(1 - \frac{2^k}{j^k}\right), \tag{4}$$

and further analysis of random quadtrees was therefore possible with the help of hypergeometric functions [see *Random Structures and Algorithms* **7** (1995), 117–144].

Bentley went on to simplify the quadtree representation even further by introducing "$k$-d trees," which have only two-way branching at each node [*CACM* **18** (1975), 509–517; *IEEE Transactions* **SE-5** (1979), 333–340]. A 1-d tree is just an ordinary binary search tree, as in Section 6.2.2; a 2-d tree is similar, but the nodes on even levels compare $x$-coordinates and the nodes on odd levels compare $y$-coordinates when branching. In general, a $k$-d tree has nodes with $k$ coordinates, and the branching on each level is based on only one of the coordinates; for example, we might branch on coordinate number $(k \bmod l) + 1$ on level $l$. A tie-breaking rule based on a record's serial number or location in memory can be used to ensure that no two records agree in any coordinate position. Randomly grown $k$-d trees turn out to have exactly the same average path length and shape distribution as ordinary binary search trees, because the assumptions underlying their growth are the same as in the one-dimensional case (see exercise 6.2.2–6).

<!-- [Vol. 3 | Book Page 566 | PDF Page 577] -->
<a id="page-566"></a>
If the file is not changing dynamically, we can balance any $N$-node $k$-d tree so that its height is $\approx \lg N$, by choosing a median value for branching at each node. Then we can be sure that several fundamental types of queries will be handled efficiently. For example, Bentley proved that we can identify all records that have $t$ specified coordinates in $O(N^{1-t/k})$ steps. We can also find all records that lie in a given rectangular region in at most $O(t N^{1-1/k} + q)$ steps, if $t$ of the coordinates are restricted to subranges and there are $q$ such records altogether [D. T. Lee and C. K. Wong, *Acta Informatica* **23** (1977), 23–29]. In fact, if the given region is nearly cubical and $q$ is small, and if the coordinate chosen for branching at each node has the greatest spread of attribute values, Friedman, Bentley, and Finkel [*ACM Trans. Math. Software* **3** (1977), 209–226] showed that the average time for such a region query will be only $O(\log N + q)$. The same formula applies when searching such $k$-d trees for the nearest neighbor of a given point in $k$-dimensional space.

When $k$-d trees are random instead of perfectly balanced, the average running time for partial matches of $t$ specified coordinates increases slightly to $\Theta(N^{1-t/k+f(t/k)})$; here the function $f$ is defined implicitly by the equation

$$\bigl(f(x) + 3 - x\bigr)^x \bigl(f(x) + 2 - x\bigr)^{1-x} = 2, \tag{5}$$

and it is quite small: We have

$$0 \le f(x) < 0.06329\,33881\,23738\,85718\,14011\,27797\,33590\,58170-, \tag{6}$$

and the maximum occurs when $x$ is near $0.585$. [See P. Flajolet and C. Puech, *JACM* **33** (1986), 371–407, §3.]

Because of the aesthetic appeal and great significance of geometric algorithms, there has been an enormous growth in techniques for solving higher-dimensional search problems and related questions of many kinds. Indeed, a new subfield of mathematics and computer science called Computational Geometry has developed rapidly since the 1970s. The *Handbook of Discrete and Computational Geometry*, edited by J. E. Goodman and J. O'Rourke (Boca Raton, Florida: CRC Press, 1997), is an excellent reference to the state of the art in that field as of 1997.

A comprehensive survey of data structures and algorithms for the important special cases of two- and three-dimensional objects has been prepared by Hanan Samet in a pair of complementary books, *The Design and Analysis of Spatial Data Structures* and *Applications of Spatial Data Structures* (Addison–Wesley, 1990). Samet points out that the original quadtrees of Bentley and Finkel are now more properly called "point quadtrees"; the name "quadtree" itself has become a generic term for any hierarchical decomposition of geometric data.

**Compound attributes.** It is possible to combine two or more attributes into one super-attribute. For example, a "`(CLASS, MAJOR)` attribute" could be created by combining the `CLASS` and `MAJOR` fields of a university enrollment file. In this way queries can often be satisfied by taking the union of disjoint, short lists instead of the intersection of longer lists.

<!-- [Vol. 3 | Book Page 567 | PDF Page 578] -->
<a id="page-567"></a>
The idea of attribute combination was developed further by V. Y. Lum [*CACM* **13** (1970), 660–665], who suggested ordering the inverted lists of combined attributes lexicographically from left to right, and making multiple copies, with the individual attributes permuted in a clever way. For example, suppose that we have three attributes `A`, `B`, and `C`; we can form three compound attributes

$$\texttt{(A, B, C)}, \qquad \texttt{(B, C, A)}, \qquad \texttt{(C, A, B)} \tag{7}$$

and construct ordered inverted lists for each of these. (Thus in the first list, the records occur in order of their `A` values, with all records of the same `A` value in order by `B` and then by `C`.) This organization makes it possible to satisfy queries based on any combination of the three attributes; for example, all records having specified values for `A` and `C` will appear consecutively in the third list.

Similarly, from four attributes `A`, `B`, `C`, `D`, we can form the six combined attributes

$$\texttt{(A, B, C, D)},\ \texttt{(B, C, D, A)},\ \texttt{(B, D, A, C)},\ \texttt{(C, A, D, B)},\ \texttt{(C, D, A, B)},\ \texttt{(D, A, B, C)}, \tag{8}$$

which suffice to answer all combinations of simple queries relating to the simultaneous values of one, two, three, or four of the attributes. There is a general procedure for constructing $\binom{n}{k}$ combined attributes from $n$ attributes, where $k \le \frac{1}{2}n$, such that all records having specified combinations of at most $k$ or at least $n - k$ of the attribute values will appear consecutively in one of the combined attribute lists (see exercise 1). Alternatively, we can get by with fewer combinations when some attributes have a limited number of values. For example, if `D` is simply a two-valued attribute, the three combinations

$$\texttt{(D, A, B, C)}, \qquad \texttt{(D, B, C, A)}, \qquad \texttt{(D, C, A, B)} \tag{9}$$

obtained by placing `D` in front of (7) will be almost as good as (8) with only half the redundancy, since queries that do not depend on `D` can be treated by looking in just two places in one of the lists.

**Binary attributes.** It is instructive to consider the special case in which all attributes are two-valued. In a sense this is the *opposite* of combining attributes, since we can represent any value as a binary number and regard the individual bits of that number as separate attributes. Table 1 shows a typical file involving "yes-no" attributes; in this case the records stand for selected cookie recipes, and the attributes specify which ingredients are used. For example, Almond Lace Wafers are made from butter, flour, milk, nuts, and granulated sugar. If we think of Table 1 as a matrix of zeros and ones, the transpose of the matrix is the inverted file, in bitstring form.

The right-hand column of Table 1 is used to indicate special items that occur only rarely. These can be coded in a more efficient way than to devote an entire column to each one; and the "Cornstarch" column could be treated similarly. Dually, we could find a more efficient way to encode the "Flour" column, since flour occurs in everything except Meringues. For the present, however, let us sidestep these considerations and simply ignore the "Special ingredients" column.

<!-- [Vol. 3 | Book Page 568 | PDF Page 579] -->
<a id="page-568"></a>
**Table 1**
A FILE WITH BINARY ATTRIBUTES

| Recipe | Allspice | Anise seed | Baking powder | Baking soda | Butter | Cardamom | Chocolate | Cinnamon | Cloves | Coconut | Coffee | Cornstarch | Dates | Egg whites | Egg yolk | Flour | Ginger | Lemon juice | Lemon peel | Milk | Molasses | Nutmeg | Nuts | Oatmeal | Raisins | Salt | Sugar, brown | Sugar, granulated | Sugar, powdered | Vanilla extract | Special ingredients |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| Almond Lace Wafers | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Applesauce-Spice Squares | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | Applesauce |
| Banana-Oatmeal Cookies | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | Bananas |
| Chocolate Chip Cookies | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Coconut Macaroons | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Cream-Cheese Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | Cream cheese |
| Delicious Prune Bars | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | Oranges, prunes |
| Double-Chocolate Drops | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | — |
| Dream Bars | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | — |
| Filled Turnovers | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Finska Kakor | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | Almond extract |
| Glazed Gingersnaps | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | Vinegar |
| Hermits | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | Apricots |
| Jewel Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | Currant jelly |
| Jumbles | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | Salad oil |
| Kris Kringles | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Lebkuchen Rounds | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | Honey |
| Meringues | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | Candied cherries |
| Moravian Spice Cookies | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | — |
| Oatmeal-Date Bars | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | — |
| Old-Fashioned Sugar Cookies | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | Sour cream |
| Peanut-Butter Pinwheels | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | Peanut butter |
| Petticoat Tails | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | — |
| Pfeffernuesse | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | Citron, mace, pepper |
| Scotch Oatmeal Shortbread | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Shortbread Stars | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Springerle | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | — |
| Spritz Cookies | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |
| Swedish Kringler | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | — |
| Swiss-Cinnamon Crisps | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | — |
| Toffee Bars | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | — |
| Vanilla-Nut Icebox Cookies | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | — |

Reference: *McCall's Cook Book* (New York: Random House, 1963), Chapter 9.

<!-- [Vol. 3 | Book Page 569 | PDF Page 580] -->
<a id="page-569"></a>
Let us define a *basic query* in a binary attribute file as a request for all records having `0`'s in certain columns, `1`'s in other columns, and arbitrary values in the remaining columns. Using "`*`" to stand for an arbitrary value, we can represent any basic query as a sequence of `0`'s, `1`'s, and `*`'s. For example, consider a man who is in the mood for some coconut cookies, but he is allergic to chocolate, hates anise, and has run out of vanilla extract; he can formulate the query

$$\texttt{* 0 * * * * 0 * * 1 * * * * * * * * * * * * * * * * * * * 0.} \tag{10}$$

Table 1 now says that Delicious Prune Bars are just the thing.

Before we consider the general problem of organizing a file for basic queries, it is important to look at the special case where no `0`'s are specified, only `1`'s and `*`'s. This may be called an *inclusive query*, because it asks for all records that include a certain set of attributes, if we assume that `1`'s denote attributes that are present and `0`'s denote attributes that are absent. For example, the recipes in Table 1 that call for both baking powder and baking soda are Glazed Gingersnaps and Old-Fashioned Sugar Cookies.

In some applications it is sufficient to provide for the special case of inclusive queries. This occurs, for example, in the case of many manual card-filing systems, such as "edge-notched cards" or "feature cards." An edge-notched card system corresponding to Table 1 would have one card for every recipe, with holes cut out for each ingredient (see Fig. 46). In order to process an inclusive query, the file of cards is arranged into a neat deck and needles are put in each column position corresponding to an attribute that is to be included. After raising the needles, all cards having the appropriate attributes will drop out.

![Fig. 46. An edge-notched card.](../../assets/vol3/fig_06_46_edge_notched_card.png)

**Fig. 46.** An edge-notched card.

A feature-card system works on the inverse file in a similar way. In this case there is one card for every attribute, and holes are punched in designated positions on the surface of the card for every record possessing that attribute. An ordinary 80-column card can therefore be used to tell which of $12 \times 80 = 960$

<!-- [Vol. 3 | Book Page 570 | PDF Page 581] -->
<a id="page-570"></a>
records have a given attribute. To process an inclusive query, the feature cards for the specified attributes are selected and put together; then light will shine through all positions corresponding to the desired records. This operation is analogous to the treatment of Boolean queries by intersecting inverted bit strings as explained above.

**Table 2**
AN EXAMPLE OF SUPERIMPOSED CODING

| Flavoring | Code | Flavoring | Code |
|---|---|---|---|
| **Codes for individual flavorings** | | | |
| Almond extract | `0100000001` | Dates | `1000000100` |
| Allspice | `0000100001` | Ginger | `0000110000` |
| Anise seed | `0000011000` | Honey | `0000000011` |
| Applesauce | `0010010000` | Lemon juice | `1000100000` |
| Apricots | `1000010000` | Lemon peel | `0011000000` |
| Bananas | `0000100010` | Mace | `0000010100` |
| Candied cherries | `0000101000` | Molasses | `1001000000` |
| Cardamom | `1000000001` | Nutmeg | `0000010010` |
| Chocolate | `0010001000` | Nuts | `0000100100` |
| Cinnamon | `1000000010` | Oranges | `0100000100` |
| Citron | `0100000010` | Peanut butter | `0000000101` |
| Cloves | `0001100000` | Pepper | `0010000100` |
| Coconut | `0001010000` | Prunes | `0010000010` |
| Coffee | `0001000100` | Raisins | `0101000000` |
| Currant jelly | `0010000001` | Vanilla extract | `0000001001` |

| Recipe | Superimposed code | Recipe | Superimposed code |
|---|---|---|---|
| **Superimposed codes** | | | |
| Almond Lace Wafers | `0000100100` | Lebkuchen Rounds | `1011110111` |
| Applesauce-Spice Squares | `1111111111` | Meringues | `1000101100` |
| Banana-Oatmeal Cookies | `1000111111` | Moravian Spice Cookies | `1001110011` |
| Chocolate Chip Cookies | `0010101101` | Oatmeal-Date Bars | `1000100100` |
| Coconut Macaroons | `0001111101` | Old-Fashioned Sugar Cookies | `0000011011` |
| Cream-Cheese Cookies | `0010001001` | Peanut-Butter Pinwheels | `0010001101` |
| Delicious Prune Bars | `0111110110` | Petticoat Tails | `0000001001` |
| Double-Chocolate Drops | `0010101100` | Pfeffernuesse | `1111111111` |
| Dream Bars | `0001111101` | Scotch Oatmeal Shortbread | `0000001001` |
| Filled Turnovers | `1011101101` | Shortbread Stars | `0000000000` |
| Finska Kakor | `0100100101` | Springerle | `0011011000` |
| Glazed Gingersnaps | `1001110010` | Spritz Cookies | `0000001001` |
| Hermits | `1101010110` | Swedish Kringler | `0000000000` |
| Jewel Cookies | `0010101101` | Swiss-Cinnamon Crisps | `1000000010` |
| Jumbles | `1000001011` | Toffee Bars | `0010101101` |
| Kris Kringles | `1011100101` | Vanilla-Nut Icebox Cookies | `0000101101` |

**Superimposed coding.** The reason these manual card systems are of special interest to us is that ingenious schemes have been devised to save space on edge-notched cards; the same principles can be applied in the representation of computer files. Superimposed coding is a technique similar to hashing, and it was

<!-- [Vol. 3 | Book Page 571 | PDF Page 582] -->
<a id="page-571"></a>
actually invented several years before hashing itself was discovered. The idea is to map attributes into random $k$-bit codes in an $n$-bit field, and to superimpose the codes for each attribute that is present in a record. An inclusive query for some set of attributes can be converted into an inclusive query for the corresponding superimposed bit codes. A few extra records may satisfy this query, but the number of such "false drops" can be statistically controlled. [See Calvin N. Mooers, *Amer. Chem. Soc. Meeting* **112** (September 1947), 14E–15E; *American Documentation* **2** (1951), 20–32.]

As an example of superimposed coding, let's consider Table 1 again, but only the flavorings instead of the basic ingredients like baking powder, shortening, eggs, and flour. Table 2 shows what happens if we assign random 2-bit codes in a 10-bit field to each of the flavoring attributes and superimpose the coding. For example, the entry for Chocolate Chip Cookies is obtained by superimposing the codes for chocolate, nuts, and vanilla:

$$\texttt{0010001000} \lor \texttt{0000100100} \lor \texttt{0000001001} = \texttt{0010101101}.$$

The superimposition of these codes also yields some spurious attributes, in this case allspice, candied cherries, currant jelly, peanut butter, and pepper; these will cause false drops to occur on certain queries (and they also suggest the creation of a new recipe called False Drop Cookies!).

Superimposed coding actually doesn't work very well in Table 2, because that table is a small example with lots of attributes present. In fact, Applesauce-Spice Squares will drop out for *every* query, since it was obtained by superimposing seven codes that cover all ten positions; and Pfeffernuesse is even worse, obtained by superimposing twelve codes. On the other hand Table 2 works surprisingly well in some respects; for example, if we try the query "Vanilla extract", only the record for Pfeffernuesse comes out as a false drop.

A more appropriate example of superimposed coding occurs if we have, say, a 32-bit field and a set of $\binom{32}{3} = 4960$ different attributes, where each record is allowed to possess up to six attributes and each attribute is encoded by specifying 3 of the 32 bits. In this situation, if we assume that each record has six randomly selected attributes, the probability of a false drop in an inclusive query

$$\begin{array}{lr}
\text{on one attribute is} & .07948358\phantom{;} \\
\text{on two attributes is} & .00708659\phantom{;} \\
\text{on three attributes is} & .00067094; \\
\text{on four attributes is} & .00006786; \\
\text{on five attributes is} & .00000728; \\
\text{on six attributes is} & .00000082.
\end{array} \tag{11}$$

Thus if there are $M$ records that do not actually satisfy a two-attribute query, about $.007M$ will have a superimposed code that spuriously matches all code bits of the two specified attributes. (These probabilities are computed in exercise 4.) The total number of bits needed in the inverted file is only 32 times the number of records, which is less than half the number of bits needed to specify the attributes themselves in the original file.

<!-- [Vol. 3 | Book Page 572 | PDF Page 583] -->
<a id="page-572"></a>
If carefully selected nonrandom codes are used, it is possible to avoid false drops entirely in superimposed coding, as shown by W. H. Kautz and R. C. Singleton, *IEEE Trans.* **IT-10** (1964), 363–377; one of their constructions appears in exercise 16.

Malcolm C. Harrison [*CACM* **14** (1971), 777–779] has observed that superimposed coding can be used to speed up *text searching*. Assume that we want to locate all occurrences of a particular string of characters in a long body of text, without building an extensive table as in Algorithm 6.3P; and assume, for example, that the text is divided into individual lines $c_1 c_2 \dots c_{50}$ of 50 characters each. Harrison suggests encoding each of the 49 pairs $c_1 c_2, c_2 c_3, \dots, c_{49} c_{50}$ by hashing each of them into a number between 0 and 127, say; then the "signature" of the line $c_1 c_2 \dots c_{50}$ is the string of 128 bits $b_0 b_1 \dots b_{127}$, where $b_i = 1$ if and only if $h(c_j c_{j+1}) = i$ for some $j$.

If now we want to search for all occurrences of the word `NEEDLE` in a large text file called `HAYSTACK`, we simply look for all lines whose signature contains 1-bits in positions $h(\texttt{NE})$, $h(\texttt{EE})$, $h(\texttt{ED})$, $h(\texttt{DL})$, and $h(\texttt{LE})$. Assuming that the hash function is random, the probability that a random line contains all these bits in its signature is only $0.00341$ (see exercise 4); hence the intersection of five inverted-list bit strings will rapidly identify all the lines containing `NEEDLE`, together with a few false drops.

The assumption of randomness is not really justified in this application, since typical text has so much redundancy; the distribution of adjacent letter pairs in English words is highly biased. For example, it will probably be very helpful to discard all pairs $c_j c_{j+1}$ containing a blank character, since blanks are usually much more common than any other symbol.

Another interesting application of superimposed coding to search problems has been suggested by Burton H. Bloom [*CACM* **13** (1970), 422–426]; his method actually applies to *primary* key retrieval, although it is most appropriate for us to discuss it in this section. Imagine a search application with a large database in which no calculation needs to be done if the search was unsuccessful. For example, we might want to check somebody's credit rating or passport number, and if no record for that person appears in the file we don't have to investigate further. Similarly in an application to computerized typesetting, we might have a simple algorithm that hyphenates most words correctly, but it fails on some 50,000 exceptional words; if we don't find the word in the exception file we are free to use the simple algorithm.

In such situations it is possible to maintain a bit table in internal memory so that most keys not in the file can be recognized as absent without making *any* references to the external memory. Here's how: Let the internal bit table be $b_0 b_1 \dots b_{M-1}$, where $M$ is rather large. For each key $K_j$ in the file, compute $k$ independent hash functions $h_1(K_j), \dots, h_k(K_j)$, and set the corresponding $k$ $b$'s equal to 1. (These $k$ values need not be distinct.) Thus $b_i = 1$ if and only if $h_l(K_j) = i$ for some $j$ and $l$. Now to determine if a search argument $K$ is in the external file, first test whether or not $b_{h_l(K)} = 1$ for $1 \le l \le k$; if not, there is no need to access the external memory, but if so, a conventional search

<!-- [Vol. 3 | Book Page 573 | PDF Page 584] -->
<a id="page-573"></a>
will probably find $K$ if $k$ and $M$ have been chosen properly. The chance of a false drop when there are $N$ records in the file is approximately $(1 - e^{-kN/M})^k$. In a sense, Bloom's method treats the entire file as one record, with the primary keys as the attributes that are present, and with superimposed coding in a huge $M$-bit field.

Still another variation of superimposed coding has been developed by Richard A. Gustafson [Ph.D. thesis (Univ. South Carolina, 1969)]. Suppose that we have $N$ records and that each record possesses six attributes chosen from a set of 10,000 possibilities. The records may, for example, stand for technical articles and the attributes may be keywords describing the article. Let $h$ be a hash function that maps each attribute into a number between 0 and 15. If a record has attributes $a_1, a_2, \dots, a_6$, Gustafson suggests mapping the record into the 16-bit number $b_0 b_1 \dots b_{15}$, where $b_i = 1$ if and only if $h(a_j) = i$ for some $j$; and furthermore if this method results in only $k$ of the $b$'s equal to 1, for $k < 6$, another $6 - k$ 1s are supplied by some random method (not necessarily depending on the record itself). There are $\binom{16}{6} = 8008$ sixteen-bit codes in which exactly six 1 bits are present, and with luck about $N/8008$ records will be mapped into each value. We can keep 8008 lists of records, directly calculating the address corresponding to $b_0 b_1 \dots b_{15}$ using a suitable formula. In fact, if the 1s occur in positions $0 \le p_1 < p_2 < \cdots < p_6$, the function

$$\binom{p_1}{1} + \binom{p_2}{2} + \cdots + \binom{p_6}{6}$$

will convert each string $b_0 b_1 \dots b_{15}$ into a unique number between 0 and 8007, as we have seen in exercises 1.2.6–56 and 2.2.6–7.

Now if we want to find all records having three particular attributes $A_1, A_2, A_3$, we compute $h(A_1), h(A_2), h(A_3)$; assuming that these three values are distinct, we need only look at the records stored in the $\binom{13}{3} = 286$ lists whose bit code $b_0 b_1 \dots b_{15}$ contains 1s in those three positions. In other words, only $286/8008 \approx 3.5$ percent of the records need to be examined in the search.

See the article by C. S. Roberts, *Proc. IEEE* **67** (1979), 1624–1642, for an excellent exposition of superimposed coding, together with an application to a large database of telephone-directory listings. An application to spelling-check software is discussed by J. K. Mullin and D. J. Margoliash, *Software Practice & Exper.* **20** (1990), 625–630.

**Combinatorial hashing.** The idea underlying Gustafson's method just described is to find some way to map the records into memory locations so that comparatively few locations are relevant to a particular query. But his method applies only to inclusive queries when the individual records possess few attributes. Another type of mapping, designed to handle arbitrary basic queries like (10) consisting of `0`'s, `1`'s, and `*`'s, was discovered by Ronald L. Rivest in 1971. [See *SICOMP* **5** (1976), 19–50.]

Suppose first that we wish to construct a crossword-puzzle dictionary for all six-letter words of English; a typical query asks for all words of the form `N**D*E`, say, and gets the reply `{NEEDLE, NIDDLE, NODDLE, NOODLE, NUDDLE}`. We

<!-- [Vol. 3 | Book Page 574 | PDF Page 585] -->
<a id="page-574"></a>
can solve this problem nicely by keeping $2^{12}$ lists, putting the word `NEEDLE` into list number

$$h(\texttt{N})\,h(\texttt{E})\,h(\texttt{E})\,h(\texttt{D})\,h(\texttt{L})\,h(\texttt{E}).$$

Here $h$ is a hash function taking each letter into a 2-bit value, and we get a 12-bit list address by putting the six bit-pairs together. Then the query `N**D*E` can be answered by looking through just 64 of the 4096 lists.

Similarly let's suppose that we have 1,000,000 records each containing 10 secondary keys, where each secondary key has a fairly large number of possible values. We can map the records whose secondary keys are $(K_1, K_2, \dots, K_{10})$ into the 20-bit number

$$h(K_1)\,h(K_2)\,\dots\,h(K_{10}), \tag{12}$$

where $h$ is a hash function taking each secondary key into a 2-bit value, and (12) stands for the juxtaposition of these ten pairs of bits. This scheme maps 1,000,000 records into $2^{20} = 1{,}048{,}576$ possible values, and we can consider the total mapping as a hash function with $M = 2^{20}$; chaining can be used to resolve collisions. If we want to retrieve all records having specified values of any five secondary keys, we need to look at only $2^{10}$ lists, corresponding to the five unspecified bit pairs in (12); thus only about $1000 = \sqrt{N}$ records need to be examined on the average. (A similar approach was suggested by M. Arisawa, *J. Inf. Proc. Soc. Japan* **12** (1971), 163–167, and by B. Dwyer (unpublished). Dwyer suggested using a more flexible mapping than (12), namely

$$\bigl(h_1(K_1) + h_2(K_2) + \cdots + h_{10}(K_{10})\bigr) \bmod M,$$

where $M$ is any convenient number, and the $h_i$ are arbitrary hash functions possibly of the form $w_i K_i$ for "random" $w_i$.)

Rivest has developed this idea further so that in many cases we have the following situation. Assume that there are $N \approx 2^n$ records, each having $m$ secondary keys. Each record is mapped into an $n$-bit hash address, in such a way that a query that leaves the values of $k$ keys unspecified corresponds to approximately $N^{k/m}$ hash addresses. All the other methods we have discussed in this section (except Gustafson's) require order $N$ steps for retrieval, although the constant of proportionality is small; for large enough $N$, Rivest's method will be faster, and it requires no inverted files.

But we have to define an appropriate mapping before we can apply this technique. Here is an example with small parameters, when $m = 4$ and $n = 3$ and when all secondary keys are binary-valued; we can map 4-bit records into eight addresses as follows:

$$\begin{array}{r@{\ \to\ }l@{\qquad\qquad}r@{\ \to\ }l}
\texttt{*\ 0\ 0\ 1} & 0 & \texttt{*\ 1\ 1\ 0} & 4 \\
\texttt{0\ *\ 0\ 0} & 1 & \texttt{1\ *\ 1\ 1} & 5 \\
\texttt{1\ 0\ *\ 0} & 2 & \texttt{0\ 1\ *\ 1} & 6 \\
\texttt{1\ 1\ 0\ *} & 3 & \texttt{0\ 0\ 1\ *} & 7
\end{array} \tag{13}$$

An examination of this table reveals that all records corresponding to the query `0 * * *` are mapped into locations 1, 2, 5, 7, and 8; and similarly *any* basic query with three `*`'s corresponds to exactly five locations. The basic queries

<!-- [Vol. 3 | Book Page 575 | PDF Page 586] -->
<a id="page-575"></a>
with two `*`'s correspond to three locations each; and the basic queries with one `*` correspond to either one or two locations, $(8 \times 1 + 24 \times 2)/32 = 1.75$ on the average. Thus we have

$$\begin{array}{cc}
\text{Number of unspecified} & \text{Number of locations} \\
\text{bits in the query} & \text{to search} \\[4pt]
4 & 8 = 8^{4/4} \\
3 & 5 \approx 8^{3/4} \\
2 & 3 \approx 8^{2/4} \\
1 & \phantom{1.75}1.75 \approx 8^{1/4}\phantom{1.75} \\
0 & 1 = 8^{0/4}
\end{array} \tag{14}$$

Of course this is such a small example, we could handle it more easily by brute force. But it leads to nontrivial applications, since we can use it also when $m = 4r$ and $n = 3r$, mapping $4r$-bit records into $2^{3r} \approx N$ locations by dividing the secondary keys into $r$ groups of 4 bits each and applying (13) in each group. The resulting mapping has the desired property: *A query that leaves $k$ of the $m$ bits unspecified will correspond to approximately $N^{k/m}$ locations.* (See exercise 6.)

In 1997, A. E. Brouwer found an attractive way to compress 8 bits to 5, with a mapping analogous to (13). Every 8-bit byte belongs to exactly one of the following 32 classes:

$$\begin{array}{cccc}
\texttt{0*000*0*} & \texttt{01*0**11} & \texttt{00*11**1} & \texttt{*11**101} \\
\texttt{1*000*0*} & \texttt{11*0**11} & \texttt{10*11**1} & \texttt{*11**010} \\
\texttt{0*010*0*} & \texttt{01*1**11} & \texttt{00*0*01*} & \texttt{*10*0*10} \\
\texttt{1*010*0*} & \texttt{11*1**11} & \texttt{10*0*01*} & \texttt{*10*1*01} \\
\texttt{0*10*1*0} & \texttt{0*1*000*} & \texttt{*01*01*1} & \texttt{*0*1001*} \\
\texttt{1*10*1*0} & \texttt{1*1*000*} & \texttt{*10*10*0} & \texttt{*0*0100*} \\
\texttt{0*11*1*0} & \texttt{0*0*11*0} & \texttt{*00*011*} & \texttt{*0*011*1} \\
\texttt{1*11*1*0} & \texttt{1*0*11*0} & \texttt{*11*100*} & \texttt{*0*110*0}
\end{array} \tag{15}$$

The `*`'s in this design are arranged in such a way that there are 3 in each row and 12 in each column. Exercise 18 explains how to obtain similar schemes that will compress records having, say, $m = 4^r$ bits into addresses having $n = 3^r$ bits. In practice, buckets of size $b$ would be used, and we would take $N \approx 2^n b$; the case $b = 1$ has been used in the discussion above for simplicity in exposition.

Rivest has also suggested another simple way to handle basic queries. Suppose we have, say, $N \approx 2^{10}$ records of 30 bits each, where we wish to answer arbitrary 30-bit basic queries like (10). Then we can simply divide the 30 bits into three 10-bit fields, and keep three separate hash tables of size $M = 2^{10}$. Each record is stored three places, in lists corresponding to its bit configurations in the three fields. Under suitable conditions, each list will contain about one element. Given a basic query with $k$ unspecified bits, at least one of the fields will have $\lfloor k/3 \rfloor$ or fewer bits unspecified; hence we need to look in at most $2^{\lfloor k/3 \rfloor} \approx N^{k/30}$ of the lists to find all answers to the query. Or we could use any other technique for handling basic queries in the selected field.

<!-- [Vol. 3 | Book Page 576 | PDF Page 587] -->
<a id="page-576"></a>
**Generalized tries.** Rivest went on to suggest yet another approach, based on a data structure like the tries in Section 6.3. We can let each internal node of a generalized binary trie specify which bit of the record it represents. For example, in the data of Table 1 we could let the root of the trie represent Vanilla extract; then the left subtrie would correspond to those 16 cookie recipes that omit Vanilla extract, while the right subtrie would be for the 15 that use it. This 16–15 split nicely bisects the file; and we can handle each subfile in a similar way. When a subfile becomes suitably small, we represent it by a terminal node.

To process a basic query, we start at the root of the trie. When searching a generalized trie whose root specifies an attribute where the query has `0` or `1`, we search the left or right subtrie, respectively; and if the query has `*` in that bit position, we search both subtries.

Suppose the attributes are not binary, but they are represented in binary notation. We can build a trie by looking first at the first bit of attribute 1, then the first bit of attribute 2, $\dots$, the first bit of attribute $m$, then the second bit of attribute 1, etc. Such a structure is called an "$m$-d trie," by analogy with $m$-d trees (which branch by comparisons instead of by bit inspections). P. Flajolet and C. Puech have shown that the average time to answer a partial match query in a random $m$-d trie of $N$ nodes is $\Theta(N^{k/m})$ when $k/m$ of the attributes are unspecified [*JACM* **33** (1986), 371–407, §4.1]; the variance has been calculated by W. Schachinger, *Random Structures and Algorithms* **7** (1995), 81–95.

Similar algorithms can be developed for $m$-dimensional versions of the digital search trees and Patricia trees of Section 6.3. These structures, which tend to be slightly better balanced than $m$-d tries, have been analyzed by P. Kirschenhofer and H. Prodinger, *Random Structures and Algorithms* **5** (1994), 123–134.

**\*Balanced filing schemes.** Another combinatorial approach to information retrieval, based on *balanced incomplete block designs*, has been the subject of considerable investigation. Although the subject is quite interesting from a mathematical point of view, it has unfortunately not yet proved to be more useful than the other methods described above. A brief introduction to the theory will be presented here in order to indicate the flavor of the results, in hopes that readers might think of good ways to put the ideas to practical use.

A *Steiner triple system* is an arrangement of $v$ objects into unordered triples in such a way that every pair of objects occurs in exactly one triple. For example, when $v = 7$ there is essentially only one Steiner triple system, namely

$$\begin{array}{cc}
\text{Triple} & \text{Pairs included} \\[4pt]
\{1, 2, 4\} & \{1, 2\},\ \{1, 4\},\ \{2, 4\} \\
\{2, 3, 5\} & \{2, 3\},\ \{2, 5\},\ \{3, 5\} \\
\{3, 4, 6\} & \{3, 4\},\ \{3, 6\},\ \{4, 6\} \\
\{4, 5, 0\} & \{0, 4\},\ \{0, 5\},\ \{4, 5\} \\
\{5, 6, 1\} & \{1, 5\},\ \{1, 6\},\ \{5, 6\} \\
\{6, 0, 2\} & \{0, 2\},\ \{0, 6\},\ \{2, 6\} \\
\{0, 1, 3\} & \{0, 1\},\ \{0, 3\},\ \{1, 3\}
\end{array} \tag{16}$$

<!-- [Vol. 3 | Book Page 577 | PDF Page 588] -->
<a id="page-577"></a>
Since there are $\frac{1}{2}v(v - 1)$ pairs of objects and three pairs per triple, there must be $\frac{1}{6}v(v - 1)$ triples in all; and since each object must be paired with $v - 1$ others, each object must appear in exactly $\frac{1}{2}(v - 1)$ triples. These conditions imply that a Steiner triple system can't exist unless $\frac{1}{6}v(v - 1)$ and $\frac{1}{2}(v - 1)$ are integers, and this is equivalent to saying that $v$ is odd and not congruent to 2 modulo 3; thus

$$v \bmod 6 = 1 \text{ or } 3. \tag{17}$$

Conversely, T. P. Kirkman proved in 1847 that Steiner triple systems do exist for all $v \ge 1$ such that (17) holds. His interesting construction is given in exercise 10.

Steiner triple systems can be used to reduce the redundancy of combined inverted file indexes. For example, consider again the cookie recipe file of Table 1, and convert the rightmost column into a 31st attribute that is 1 if any special ingredients are necessary, 0 otherwise. Assume that we want to answer all inclusive queries on pairs of attributes, such as "What recipes use both coconut and raisins?" We could make up an inverted list for each of the $\binom{31}{2} = 465$ possible queries. But it would turn out that this takes a lot of space since Pfeffernuesse (for example) would appear in $\binom{17}{2} = 136$ of the lists, and a record with all 31 attributes would appear in every list! A Steiner triple system can be used to make a slight improvement in this situation. There is a Steiner triple system on 31 objects, with 155 triples and each pair of objects occurring in exactly one of the triples. We can associate four lists with each triple $\{a, b, c\}$, one list for all records having attributes $a, b, \bar{c}$ (that is, $a$ and $b$ but not $c$); another for $a, \bar{b}, c$; another for $\bar{a}, b, c$; and another for records having all three attributes $a, b, c$. This guarantees that no record will be included in more than 155 of the inverted lists, and it saves space whenever a record has three attributes that correspond to a triple of the system.

Triple systems are special cases of block designs that have blocks of three or more objects. For example, there is a way to arrange 31 objects into sextuples so that every pair of objects appears in exactly one sextuple:

$$\{0, 4, 16, 21, 22, 24\},\ \{1, 5, 17, 22, 23, 25\},\ \dots,\ \{30, 3, 15, 20, 21, 23\} \tag{18}$$

(This design is formed from the first block by addition $\bmod 31$. To verify that it has the stated property, note that the 30 values $(a_i - a_j) \bmod 31$, for $i \ne j$, are distinct, where $(a_1, a_2, \dots, a_6) = (0, 4, 16, 21, 22, 24)$. To find the sextuple containing a pair $(x, y)$, choose $i$ and $j$ such that $a_i - a_j \equiv x - y \pmod{31}$; now if $k = (x - a_i) \bmod 31$, we have $(a_i + k) \bmod 31 = x$ and $(a_j + k) \bmod 31 = y$.)

We can use the design above to store the inverted lists in such a way that no record can appear more than 31 times. Each sextuple $\{a, b, c, d, e, f\}$ is associated with 57 lists, for the various possibilities of records having two or more of the attributes $a, b, c, d, e, f$, namely $(a, b, \bar{c}, \bar{d}, \bar{e}, \bar{f})$, $(a, \bar{b}, c, \bar{d}, \bar{e}, \bar{f})$, $\dots$, $(a, b, c, d, e, f)$; and the answer to each inclusive 2-attribute query is the disjoint union of 16 appropriate lists in the appropriate sextuple. For this design, Pfeffernuesse would be stored in 29 of the 31 blocks, since that record has two of the six attributes in all but blocks $\{19, 23, 4, 9, 10, 12\}$ and $\{13, 17, 29, 3, 4, 6\}$ if we number the columns from 0 to 30.

<!-- [Vol. 3 | Book Page 578 | PDF Page 589] -->
<a id="page-578"></a>
The theory of block designs and related patterns is developed in detail in Marshall Hall, Jr.'s book *Combinatorial Theory* (Waltham, Mass.: Blaisdell, 1967). Although such combinatorial configurations are very beautiful, their main application to information retrieval so far has been to decrease the redundancy incurred when compound inverted lists are being used; and David K. Chow [*Information and Control* **15** (1969), 377–396] has observed that this type of decrease can be obtained even without using combinatorial designs.

**A short history and bibliography.** The first published article dealing with a technique for secondary key retrieval was by L. R. Johnson in *CACM* **4** (1961), 218–222. The multilist system was developed independently by Noah S. Prywes, H. J. Gray, W. I. Landauer, D. Lefkowitz, and S. Litwin at about the same time; see *IEEE Trans. on Communication and Electronics* **82** (1963), 488–492. Another rather early publication that influenced later work was by D. R. Davis and A. D. Lin, *CACM* **8** (1965), 243–246.

Since then a large literature on the subject grew up rapidly, but much of it dealt with the user interface and with programming language considerations, which are not within the scope of this book. In addition to the papers already cited, the following published articles were found to be most helpful to the author as this section was first being written in 1972: Jack Minker and Jerome Sable, *Ann. Rev. of Information Science and Technology* **2** (1967), 123–160; Robert E. Bleier, *Proc. ACM Nat. Conf.* **22** (1967), 41–49; Jerome A. Feldman and Paul D. Rovner, *CACM* **12** (1969), 439–449; Burton H. Bloom, *Proc. ACM Nat. Conf.* **24** (1969), 83–95; H. S. Heaps and L. H. Thiel, *Information Storage and Retrieval* **6** (1970), 137–153; Vincent Y. Lum and Huei Ling, *Proc. ACM Nat. Conf.* **26** (1971), 349–356. A good survey of manual card-filing systems appears in *Methods of Information Handling* by C. P. Bourne (New York: Wiley, 1963), Chapter 5. Balanced filing schemes were originally developed by C. T. Abraham, S. P. Ghosh, and D. K. Ray-Chaudhuri in 1965; see the article by R. C. Bose and Gary G. Koch, *SIAM J. Appl. Math.* **17** (1969), 1203–1214.

> *[Work-in-progress sign]* *Most of the classical algorithms for multi-attribute data that are known to be of practical importance have been discussed above; but a few more topics are planned for the next edition of this book, including the following:*
> - E. M. McCreight introduced *priority search trees* [*SICOMP* **14** (1985), 257–276], which are specially designed to represent intersections of dynamically changing families of intervals, and to handle range queries of the form "Find all records with $x_0 \le x \le x_1$ and $y \le y_1$." (Notice that the lower bound on $y$ must be $-\infty$, but $x$ can be bounded on both sides.)
> - M. L. Fredman has proved several fundamental lower bounds, which show that a sequence of $N$ intermixed insertions, deletions, and $k$-dimensional range queries must take $\Omega(N(\log N)^k)$ operations in the worst case, regardless of the data structure being used. See *JACM* **28** (1981), 696–705; *SICOMP* **10** (1981), 1–10; *J. Algorithms* **1** (1981), 77–87.
>
> *Basic algorithms for pattern matching and approximate pattern matching in text strings will be discussed in Chapter 9.*

<!-- [Vol. 3 | Book Page 579 | PDF Page 590] -->
<a id="page-579"></a>
It is interesting to note that the human brain is much better at secondary key retrieval than computers are; in fact, people find it rather easy to recognize faces or melodies from only fragmentary information, while computers have barely been able to do this at all. Therefore it is not unlikely that a completely new approach to machine design will someday be discovered that solves the problem of secondary key retrieval once and for all, making this entire section obsolete.

## EXERCISES

**► 1.** [*M27*] Let $0 \le k \le n/2$. Prove that the following construction produces $\binom{n}{k}$ permutations of $\{1, 2, \dots, n\}$ such that every $t$-element subset of $\{1, 2, \dots, n\}$ appears as the first $t$ elements of at least one of the permutations, for $t \le k$ or $t \ge n - k$: Consider a path in the plane from $(0, 0)$ to $(n, r)$ where $r \ge n - 2k$, in which the $i$th step is from $(i - 1, j)$ to $(i, j + 1)$ or to $(i, j - 1)$; the latter possibility is allowed only if $j \ge 1$, so that the path never goes below the $x$ axis. There are exactly $\binom{n}{k}$ such paths. For each path of this kind, a permutation is constructed as follows, using three lists that are initially empty: For $i = 1, 2, \dots, n$, if the $i$th step of the path goes up, put the number $i$ into list $B$; if the step goes down, put $i$ into list $A$ and move the currently largest element of list $B$ into list $C$. The resulting permutation is equal to the final contents of list $A$, then list $B$, then list $C$, each list in increasing order.

For example, when $n = 4$ and $k = 2$, the six paths and permutations defined by this procedure are

![Six paths and permutations for n = 4, k = 2](../../assets/vol3/fig_06_5_ex1_paths.png)

$$\begin{array}{cccccc}
|1\ 2\ 3\ 4| & 2|3\ 4|1 & 2\ 4||1\ 3 & 3|1\ 4|2 & 3\ 4||1\ 2 & 4|1\ 2|3
\end{array}$$

(Vertical lines show the division between lists $A$, $B$, and $C$. These six permutations correspond to the compound attributes in (8).)

*Hint:* Represent each $t$-element subset $S$ by a path that goes from $(0, 0)$ to $(n, n - 2t)$, whose $i$th step runs from $(i - 1, j)$ to $(i, j + 1)$ if $i \notin S$ and to $(i, j - 1)$ if $i \in S$. Convert every such path into an appropriate path having the special form stated above.

**2.** [*M25*] (Sakti P. Ghosh.) Find the minimum possible length $l$ of a list $r_1 r_2 \dots r_l$ of references to records, such that the set of all responses to any of the inclusive queries `\*\*1`, `\*1\*`, `1\*\*`, `\*11`, `1\*1`, `11\*`, `111` on three binary-valued secondary keys will appear in consecutive locations $r_i \dots r_j$.

**3.** [*19*] In Table 2, what inclusive queries will cause (a) Old-Fashioned Sugar Cookies, (b) Oatmeal-Date Bars, to be obtained among the false drops?

**4.** [*M30*] Find exact formulas for the probabilities in (11), assuming that each record has $r$ distinct attributes chosen randomly from among the $\binom{n}{k}$ $k$-bit codes in an $n$-bit field and that the query involves $q$ distinct but otherwise random attributes. (Don't be alarmed if the formulas do not simplify.)

**5.** [*40*] Experiment with various ways to avoid the redundancy of text when using Harrison's technique for substring searching.

**► 6.** [*M20*] The total number of $m$-bit basic queries with $t$ bits specified is $s = \binom{m}{t} 2^t$. If a combinatorial hashing function like that in (13) converts these queries into $l_1, l_2,$

<!-- [Vol. 3 | Book Page 580 | PDF Page 591] -->
<a id="page-580"></a>
$\dots, l_s$ locations, respectively, $L(t) = (l_1 + l_2 + \cdots + l_s)/s$ is the average number of locations per query. [For example, in (13) we have $L(3) = 1.75$.]

Consider now a composite hash function on an $(m_1 + m_2)$-bit field, formed by mapping the first $m_1$ bits with one hash function and the remaining $m_2$ with another, where $L_1(t)$ and $L_2(t)$ are the corresponding average numbers of locations per query. Find a formula that expresses $L(t)$, for the composite function, in terms of $L_1$ and $L_2$.

**7.** [*M24*] (R. L. Rivest.) Find the functions $L(t)$, as defined in the previous exercise, for the following combinatorial hash functions:

$$\begin{array}{c@{\qquad\qquad\qquad}c}
\text{(a) } m = 3,\ n = 2 & \text{(b) } m = 4,\ n = 2 \\[4pt]
\begin{array}{r@{\ \to\ }l}
\texttt{0\ 0\ *} & 0 \\
\texttt{1\ *\ 0} & 1 \\
\texttt{*\ 1\ 1} & 2 \\
\texttt{1\ 0\ 1} & 3 \\
\texttt{0\ 1\ 0} & 3
\end{array}
&
\begin{array}{r@{\ \to\ }l}
\texttt{0\ 0\ *\ *} & 0 \\
\texttt{*\ 1\ *\ 0} & 1 \\
\texttt{*\ 1\ 1\ 1} & 2 \\
\texttt{1\ 0\ 1\ *} & 2 \\
\texttt{*\ 1\ 0\ 1} & 3 \\
\texttt{1\ 0\ 0\ *} & 3
\end{array}
\end{array}$$

**8.** [*M32*] (R. L. Rivest.) Consider the set $Q_{t,m}$ of all $2^t \binom{m}{t}$ basic $m$-bit queries like (10) in which there are exactly $t$ specified bits. Given a set $S$ of $m$-bit records, let $f_t(S)$ denote the number of queries in $Q_{t,m}$ whose answer contains a member of $S$; and let $f_t(s, m)$ be the minimum $f_t(S)$ over all such sets $S$ having $s$ elements, for $0 \le s \le 2^m$. By convention, $f_t(0, 0) = 0$ and $f_t(1, 0) = \delta_{t0}$.
- **a)** Prove that, for all $t \ge 1$ and $m \ge 1$, and for $0 \le s \le 2^m$,

$$f_t(s, m) = f_t(\lceil s/2 \rceil, m - 1) + f_{t-1}(\lceil s/2 \rceil, m - 1) + f_{t-1}(\lfloor s/2 \rfloor, m - 1).$$

- **b)** Consider any combinatorial hash function $h$ from the $2^m$ possible records to $2^n$ lists, with each list corresponding to $2^{m-n}$ records. If each of the queries $Q_{t,m}$ is equally likely, the average number of lists that need to be examined per query is $1 / 2^t \binom{m}{t}$ times

$$\sum_{Q \in Q_{t,m}} (\text{lists examined for } Q) = \sum_{\text{lists } S} (\text{queries of } Q_{t,m} \text{ relevant to } S) \ge 2^n f_t(2^{m-n}, m).$$

  Show that $h$ is optimal, in the sense that this lower bound is achieved, when each of the lists is a "subcube"; in other words, show that equality holds in the case when each list corresponds to a set of records that satisfies some basic query with exactly $n$ specified bits.

**9.** [*M20*] Prove that when $v = 3^n$, the set of all triples of the form

$$\bigl\{(a_1 \dots a_{k-1}\, 0\, b_1 \dots b_{n-k})_3,\ (a_1 \dots a_{k-1}\, 1\, c_1 \dots c_{n-k})_3,\ (a_1 \dots a_{k-1}\, 2\, d_1 \dots d_{n-k})_3\bigr\},$$

$1 \le k \le n$, forms a Steiner triple system, where the $a$'s, $b$'s, $c$'s, and $d$'s range over all combinations of $0$s, $1$s, and $2$s such that $b_j + c_j + d_j \equiv 0 \pmod 3$ for $1 \le j \le n - k$.

**10.** [*M32*] (Thomas P. Kirkman, *Cambridge and Dublin Math. Journal* **2** (1847), 191–204.) Let us say that a *Kirkman triple system* of order $v$ is an arrangement of $v + 1$ objects $\{x_0, x_1, \dots, x_v\}$ into triples such that every pair $\{x_i, x_j\}$ for $i \ne j$ occurs in exactly one triple, except that the $v$ pairs $\{x_i, x_{(i+1) \bmod v}\}$ do not ever occur in the same triple, for $0 \le i < v$. For example,

$$\{x_0, x_2, x_4\},\ \{x_1, x_3, x_4\}$$

is a Kirkman triple system of order 4.

<!-- [Vol. 3 | Book Page 581 | PDF Page 592] -->
<a id="page-581"></a>
- **a)** Prove that a Kirkman triple system can exist only when $v \bmod 6 = 0$ or $4$.
- **b)** Given a Steiner triple system $S$ on $v$ objects $\{x_1, \dots, x_v\}$, prove that the following construction yields another Steiner system $S'$ on $2v + 1$ objects and a Kirkman triple system $K'$ of order $2v - 2$: The triples of $S'$ are those of $S$ plus
  - i) $\{x_i, y_j, y_k\}$ where $j + k \equiv i \pmod v$ and $j < k$, $1 \le i, j, k \le v$;
  - ii) $\{x_i, y_j, z\}$ where $2j \equiv i \pmod v$, $1 \le i, j \le v$.

  The triples of $K'$ are those of $S'$ minus all those containing $y_1$ and/or $y_v$.
- **c)** Given a Kirkman triple system $K$ on $\{x_0, x_1, \dots, x_v\}$, where $v = 2u$, prove that the following construction yields a Steiner triple system $S'$ on $2v + 1$ objects and a Kirkman triple system $K'$ of order $2v - 2$: The triples of $S'$ are those of $K$ plus
  - i) $\{x_i, x_{(i+1) \bmod v}, y_{i+1}\}$, $0 \le i < v$;
  - ii) $\{x_i, y_j, y_k\}$, $j + k \equiv 2i + 1 \pmod{v - 1}$, $1 \le j < k - 1 \le v - 2$, $1 \le i \le v - 2$;
  - iii) $\{x_i, y_j, y_v\}$, $2j \equiv 2i + 1 \pmod{v - 1}$, $1 \le j \le v - 1$, $1 \le i \le v - 2$;
  - iv) $\{x_0, y_{2j}, y_{2j+1}\}$, $\{x_{v-1}, y_{2j-1}, y_{2j}\}$, $\{x_v, y_j, y_{v-j}\}$, for $1 \le j < u$;
  - v) $\{x_v, y_u, y_v\}$.

  The triples of $K'$ are those of $S'$ minus all those containing $y_1$ and/or $y_{v-1}$.
- **d)** Use the preceding results to prove that Kirkman triple systems of order $v$ exist for all $v \ge 0$ of the form $6k$ or $6k + 4$, and Steiner triple systems on $v$ objects exist for all $v \ge 1$ of the form $6k + 1$ or $6k + 3$.

**11.** [*M25*] The text describes the use of Steiner triple systems in connection with inclusive queries; in order to extend this to all basic queries it is natural to define the following concept. A *complemented triple system* of order $v$ is an arrangement of $2v$ objects $\{x_1, \dots, x_v, \bar{x}_1, \dots, \bar{x}_v\}$ into triples such that every pair of objects occurs together in exactly one triple, except that complementary pairs $\{x_i, \bar{x}_i\}$ never occur together. For example,

$$\{x_1, x_2, x_3\},\ \{x_1, \bar{x}_2, \bar{x}_3\},\ \{\bar{x}_1, x_2, \bar{x}_3\},\ \{\bar{x}_1, \bar{x}_2, x_3\}$$

is a complemented triple system of order three.

Prove that complemented triple systems of order $v$ exist for all $v \ge 0$ not of the form $3k + 2$.

**12.** [*M23*] Continuing exercise 11, construct a complemented *quadruple* system of order 7.

**13.** [*M25*] Construct quadruple systems with $v = 4^n$ elements, analogous to the triple system of exercise 9.

**14.** [*28*] Discuss the problem of deleting nodes from quadtrees, $k$-d trees, and post-office trees like Fig. 45.

**15.** [*HM30*] (P. Elias.) Given a large collection of $m$-bit records, suppose we want to find a record closest to a given search argument, in the sense that it agrees in the most bits. Devise an algorithm for solving this problem efficiently, assuming that an $m$-bit $t$-error-correcting code of $2^n$ elements is given, and that each record has been hashed onto one of $2^n$ lists corresponding to the nearest codeword.

**► 16.** [*25*] (W. H. Kautz and R. C. Singleton.) Show that a Steiner triple system of order $v$ can be used to construct $v(v - 1)/6$ codewords of $v$ bits each such that no codeword is contained in the superposition of any two others.

<!-- [Vol. 3 | Book Page 582 | PDF Page 593] -->
<a id="page-582"></a>
**► 17.** [*M30*] Consider the following way to reduce $(2n + 1)$-bit keys $a_{-n} \dots a_0 \dots a_n$ to $(n + 1)$-bit bucket addresses $b_0 \dots b_n$:

$$\begin{aligned}
&b_0 \leftarrow a_0; \\
&\text{if } b_{k-1} = 0 \text{ then } b_k \leftarrow a_{-k} \text{ else } b_k \leftarrow a_k, \text{ for } 1 \le k \le n.
\end{aligned}$$

- **a)** Describe the keys that appear in bucket $b_0 \dots b_n$.
- **b)** What is the largest number of buckets that need to be examined, in a basic query that has $t$ bits specified?

**► 18.** [*M35*] (*Associative block designs.*) A set of $m$-tuples like (13), with exactly $m - n$ `*`'s in each of $2^n$ rows, is called an $\text{ABD}(m, n)$ if every column contains the same number of `*`'s and if every pair of rows has a "mismatch" (`0` versus `1`) in some column. Every $m$-bit binary number will then match exactly one row. For example, (13) is an $\text{ABD}(4, 3)$.
- **a)** Prove that an $\text{ABD}(m, n)$ is impossible unless $m$ is a divisor of $2^{n-1}n$ and $n^2 \ge 2m(1 - 2^{-n})$.
- **b)** A row of an ABD is said to have *odd parity* if it contains an odd number of `1`s. Show that, for every choice of $m - n$ columns in an $\text{ABD}(m, n)$, the number of odd-parity rows with `*`'s in these columns equals the number of even-parity rows. In particular, each pattern of asterisks must occur in an even number of rows.
- **c)** Find an $\text{ABD}(4, 3)$ that cannot be obtained from (13) by permuting and/or complementing columns.
- **d)** Construct an $\text{ABD}(16, 9)$.
- **e)** Construct an $\text{ABD}(16, 10)$. Start with the $\text{ABD}(16, 9)$ of part (d), instead of the $\text{ABD}(8, 5)$ of (15).

**19.** [*M22*] Analyze the $\text{ABD}(8, 5)$ of (15), as (13) has been analyzed in (14): How many of the 32 locations must be searched for an average query with $k$ bits unspecified? How many must be searched in the worst case?

**20.** [*M47*] Find all $\text{ABD}(m, n)$ when $n = 5$ or $n = 6$.

<!-- [Vol. 3 | Book Page 583 | PDF Page 594] -->
<a id="page-583"></a>
> *[Work-in-progress sign]* *A new Section 6.6 devoted to "persistent data structures" is planned for the next edition of the present book. Persistent structures are able to represent changing information in such a way that the past history can be reconstructed efficiently. In other words, we might do many insertions and deletions, but we can still conduct searches as if the updates after a given time had not been made. Relevant early references to this topic include the following papers:*
> - J. K. Mullin, *Comp. J.* **24** (1981), 367–373;
> - M. H. Overmars, *Lecture Notes in Comp. Sci.* **156** (1983), Chapter 9;
> - E. W. Myers, *ACM Symp. Principles of Prog. Lang.* **11** (1984), 66–75;
> - B. Chazelle, *Information and Control* **63** (1985), 77–99;
> - D. Dobkin and J. I. Munro, *J. Algorithms* **6** (1985), 455–465;
> - R. Cole, *J. Algorithms* **7** (1986), 202–220;
> - D. Field, *Information Processing Letters* **24** (1987), 95–96;
> - C. W. Fraser and E. W. Myers, *ACM Trans. Prog. Lang. and Systems* **9** (1987), 277–295;
> - J. R. Driscoll, N. Sarnak, D. D. Sleator, and R. E. Tarjan, *J. Comp. Syst. Sci.* **38** (1989), 86–124;
> - R. B. Dannenberg, *Software Practice & Experience* **20** (1990), 109–132;
> - J. R. Driscoll, D. D. K. Sleator, and R. E. Tarjan, *JACM* **41** (1994), 943–959.

> *Instruction tables [programs] will have to be made up*
> *by mathematicians with computing experience*
> *and perhaps a certain puzzle solving ability.*
> *There will probably be a great deal of work of this kind to be done,*
> *for every known process has got to be*
> *translated into instruction table form at some stage. ...*
> *This process of constructing instruction tables should be very fascinating.*
> *There need be no real danger of it ever becoming a drudge,*
> *for any processes that are quite mechanical*
> *may be turned over to the machine itself.*
> — ALAN M. TURING (1945)
