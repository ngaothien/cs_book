<!-- [Vol. 1 | Book Page 238 | PDF Page 254] -->

## 2.2. LINEAR LISTS

### 2.2.1. Stacks, Queues, and Deques

DATA USUALLY HAS much more structural information than we actually want to represent directly in a computer. For example, each "playing card" node in the preceding section had a `NEXT` field to specify what card was beneath it in the pile, but we provided no direct way to find what card, if any, was *above* a given card, or to find what pile a given card was in. And of course we totally suppressed most of the characteristic features of *real* playing cards: the details of the design on the back, the relation to other objects in the room where the game was being played, the individual molecules within the cards, etc. It is conceivable that such structural information would be relevant in certain computer applications, but obviously we never want to store *all* of the structure that is present in every situation. Indeed, for most card-playing situations we would not need all of the facts retained in the earlier example; the `TAG` field, which tells whether a card is face up or face down, will often be unnecessary.

We must decide in each case how much structure to represent in our tables, and how accessible to make each piece of information. To make such decisions, we need to know what operations are to be performed on the data. For each problem considered in this chapter, therefore, we *consider not only the data structure but also the class of operations to be done on the data*; the design of computer representations depends on the desired function of the data as well as on its intrinsic properties. Indeed, an emphasis on function as well as form is basic to design problems in general.

In order to illustrate this point further, let's consider a related aspect of computer hardware design. A computer memory is often classified as a "random access memory," like `MIX`'s main memory; or as a "read-only memory," which is supposed to contain essentially constant information; or a "secondary bulk memory," like `MIX`'s disk units, which cannot be accessed at high speed although large quantities of information can be stored; or an "associative memory," more properly called a "content-addressed memory," for which information is addressed by its value rather than by its location; and so on. The intended function of each kind of memory is so important that it enters into the name of the particular memory type; all of these devices are "memory" units, but the purposes to which they are put profoundly influence their design and their cost.

A *linear list* is a sequence of $n \ge 0$ nodes $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[}n\texttt{]}$ whose essential structural properties involve only the relative positions between items as they appear in a line. The only things we care about in such structures are the facts that, if $n > 0$, $\texttt{X[1]}$ is the first node and $\texttt{X[}n\texttt{]}$ is the last; and if $1 < k < n$, the $k$th node $\texttt{X[}k\texttt{]}$ is preceded by $\texttt{X[}k - 1\texttt{]}$ and followed by $\texttt{X[}k + 1\texttt{]}$.

The operations we might want to perform on linear lists include, for example, the following.

- i) Gain access to the $k$th node of the list to examine and/or to change the contents of its fields.

<!-- [Vol. 1 | Book Page 239 | PDF Page 255] -->

- ii) Insert a new node just before or after the $k$th node.
- iii) Delete the $k$th node.
- iv) Combine two or more linear lists into a single list.
- v) Split a linear list into two or more lists.
- vi) Make a copy of a linear list.
- vii) Determine the number of nodes in a list.
- viii) Sort the nodes of the list into ascending order based on certain fields of the nodes.
- ix) Search the list for the occurrence of a node with a particular value in some field.

In operations (i), (ii), and (iii) the special cases $k = 1$ and $k = n$ are of principal importance, since the first and last items of a linear list may be easier to get at than a general element is. We will not discuss operations (viii) and (ix) in this chapter, since those topics are the subjects of Chapters 5 and 6, respectively.

A computer application rarely calls for all nine of these operations in their full generality, so we find that there are many ways to represent linear lists depending on the class of operations that are to be done most frequently. It is difficult to design a single representation method for linear lists in which all of these operations are efficient; for example, the ability to gain access to the $k$th node of a long list for random $k$ is comparatively hard to do if at the same time we are inserting and deleting items in the middle of the list. Therefore we distinguish between types of linear lists depending on the principal operations to be performed, just as we have noted that computer memories are distinguished by their intended applications.

Linear lists in which insertions, deletions, and accesses to values occur almost always at the first or the last node are very frequently encountered, and we give them special names:

- A *stack* is a linear list for which all insertions and deletions (and usually all accesses) are made at one end of the list.
- A *queue* is a linear list for which all insertions are made at one end of the list; all deletions (and usually all accesses) are made at the other end.
- A *deque* ("double-ended queue") is a linear list for which all insertions and deletions (and usually all accesses) are made at the ends of the list.

A deque is therefore more general than a stack or a queue; it has some properties in common with a deck of cards, and it is pronounced the same way. We also distinguish *output-restricted* or *input-restricted* deques, in which deletions or insertions, respectively, are allowed to take place at only one end.

In some disciplines the word "queue" has been used in a much broader sense, to describe any kind of list that is subject to insertions and deletions; the special cases identified above are then called various "queuing disciplines." Only the restricted use of the term "queue" is intended in this book, however, by analogy with orderly queues of people waiting in line for service.

<!-- [Vol. 1 | Book Page 240 | PDF Page 256] -->

![Fig. 1. A stack represented as a railway switching network.](../../assets/vol1/fig_02_01_stack_railway.png)

**Fig. 1.** A stack represented as a railway switching network.

Sometimes it helps to understand the mechanism of a stack in terms of an analogy from the switching of railroad cars, as suggested by E. W. Dijkstra (see Fig. 1). A corresponding picture for deques is shown in Fig. 2.

![Fig. 2. A deque represented as a railway switching network.](../../assets/vol1/fig_02_02_deque_railway.png)

**Fig. 2.** A deque represented as a railway switching network.

With a stack we always remove the "youngest" item currently in the list, namely the one that has been inserted more recently than any other. With a queue just the opposite is true: The "oldest" item is always removed; the nodes leave the list in the same order as they entered it.

Many people who have independently realized the importance of stacks and queues have given them other names: Stacks have been called push-down lists, reversion storages, cellars, nesting stores, piles, last-in-first-out ("LIFO") lists, and even yo-yo lists. Queues are sometimes called circular stores or first-in-first-out ("FIFO") lists. The terms LIFO and FIFO have been used for many years by accountants, as names of methods for pricing inventories. Still another term, "shelf," has been applied to output-restricted deques, and input-restricted deques have been called "scrolls" or "rolls." This multiplicity of names is interesting in itself, since it is evidence for the importance of the concepts. The words stack and queue are gradually becoming standard terminology; of all the other words listed above, only "push-down list" is still reasonably common, particularly in connection with automata theory.

Stacks arise quite frequently in practice. We might, for example, go through a set of data and keep a list of exceptional conditions or things to do later; after we're done with the original set, we can then do the rest of the processing by

<!-- [Vol. 1 | Book Page 241 | PDF Page 257] -->

coming back to the list, removing entries until it becomes empty. (The "saddle point" problem, exercise 1.3.2–10, is an instance of this situation.) Either a stack or a queue will be suitable for such a list, but a stack is generally more convenient. We all have "stacks" in our minds when we are solving problems: One problem leads to another and this leads to another; we stack up problems and subproblems and remove them as they are solved. Similarly, the process of entering and leaving subroutines during the execution of a computer program has a stack-like behavior. Stacks are particularly useful for the processing of languages with a nested structure, like programming languages, arithmetic expressions, and the literary German "Schachtelsätze." In general, stacks occur most frequently in connection with explicitly or implicitly recursive algorithms, and we will discuss this connection thoroughly in Chapter 8.

![Fig. 3. Three important classes of linear lists.](../../assets/vol1/fig_02_03_linear_lists.png)

**Fig. 3.** Three important classes of linear lists.

Special terminology is generally used when algorithms refer to these structures: We put an item onto the *top* of a stack, or take the top item off (see Fig. 3a). The *bottom* of the stack is the least accessible item, and it will not be removed until all other items have been deleted. (People often say that they *push* an item *down* onto a stack, and *pop* the stack *up* when the top item is deleted. This terminology comes from an analogy with the stacks of plates often found in cafeterias. The brevity of the words "push" and "pop" has its advantages, but these terms falsely imply a motion of the whole list within computer memory. Nothing is physically pushed down; items are added onto the top, as in haystacks or stacks of boxes.) With queues, we speak of the *front* and the *rear* of the queue; things enter at the rear and are removed when they ultimately reach the front position (see Fig. 3b). When referring to deques, we speak of the *left* and *right* ends (Fig. 3c). The concepts of top, bottom, front, and rear are sometimes applied

<!-- [Vol. 1 | Book Page 242 | PDF Page 258] -->

to deques that are being used as stacks or queues, with no standard conventions as to whether top, front, and rear should appear at the left or the right.

Thus we find it easy to use a rich variety of descriptive words from English in our algorithms: "up-down" terminology for stacks, "waiting in line" terminology for queues, and "left-right" terminology for deques.

A little bit of additional notation has proved to be convenient for dealing with stacks and queues: We write

$$A \Leftarrow x \tag{1}$$

(when $A$ is a stack) to mean that the value $x$ is *inserted* on top of stack $A$, or (when $A$ is a queue) to mean that $x$ is *inserted* at the rear of the queue. Similarly, the notation

$$x \Leftarrow A \tag{2}$$

is used to mean that the variable $x$ is set equal to the value at the top of stack $A$ or at the front of queue $A$, and this value is *deleted* from $A$. Notation $(2)$ is meaningless when $A$ is empty — that is, when $A$ contains no values.

If $A$ is a nonempty stack, we may write

$$\operatorname{top}(A) \tag{3}$$

to denote its top element.

### EXERCISES

**1.** $[06]$ An input-restricted deque is a linear list in which items may be inserted at one end but removed from either end; clearly an input-restricted deque can operate either as a stack or as a queue, if we consistently remove all items from one of the two ends. Can an output-restricted deque also be operated either as a stack or as a queue?

**► 2.** $[15]$ Imagine four railroad cars positioned on the input side of the track in Fig. 1, numbered $1, 2, 3,$ and $4$, from left to right. Suppose we perform the following sequence of operations (which is compatible with the direction of the arrows in the diagram and does not require cards to "jump over" other cars): (a) move car 1 into the stack; (b) move car 2 into the stack; (c) move car 2 into the output; (d) move car 3 into the stack; (e) move car 4 into the stack; (f) move car 4 into the output; (g) move car 3 into the output; (h) move car 1 into the output.

As a result of these operations the original order of the cars, $1234$, has been changed into $2431$. *It is the purpose of this exercise and the following exercises to examine what permutations are obtainable in such a manner from stacks, queues, or deques.*

If there are six railroad cars numbered $123456$, can they be permuted into the order $325641$? Can they be permuted into the order $154623$? (In case it is possible, show how to do it.)

**3.** $[25]$ The operations (a) through (h) in the previous exercise can be much more concisely described by the code $\texttt{SSXSSXXX}$, where $\texttt{S}$ stands for "move a car from the input into the stack," and $\texttt{X}$ stands for "move a car from the stack into the output." Some sequences of $\texttt{S}$'s and $\texttt{X}$'s specify meaningless operations, since there may be no cars available on the specified track; for example, the sequence $\texttt{SXXSSXXS}$ cannot be carried out, since we assume that the stack is initially empty.

<!-- [Vol. 1 | Book Page 243 | PDF Page 259] -->

Let us call a sequence of $\texttt{S}$'s and $\texttt{X}$'s *admissible* if it contains $n$ $\texttt{S}$'s and $n$ $\texttt{X}$'s, and if it specifies no operations that cannot be performed. Formulate a rule by which it is easy to distinguish between admissible and inadmissible sequences; show furthermore that no two different admissible sequences give the same output permutation.

**4.** $[M34]$ Find a simple formula for $a_n$, the number of permutations on $n$ elements that can be obtained with a stack like that in exercise 2.

**► 5.** $[M28]$ Show that it is possible to obtain a permutation $p_1 p_2 \dots p_n$ from $1 2 \dots n$ using a stack if and only if there are no indices $i < j < k$ such that $p_j < p_k < p_i$.

**6.** $[00]$ Consider the problem of exercise 2, with a queue substituted for a stack. What permutations of $1 2 \dots n$ can be obtained with use of a queue?

**► 7.** $[25]$ Consider the problem of exercise 2, with a deque substituted for a stack. (a) Find a permutation of $1234$ that can be obtained with an input-restricted deque, but it cannot be obtained with an output-restricted deque. (b) Find a permutation of $1234$ that can be obtained with an output-restricted deque but not with an input-restricted deque. [As a consequence of (a) and (b), there is definitely a difference between input-restricted and output-restricted deques.] (c) Find a permutation of $1234$ that cannot be obtained with either an input-restricted or an output-restricted deque.

**8.** $[22]$ Are there any permutations of $1 2 \dots n$ that cannot be obtained with the use of a deque that is neither input- nor output-restricted?

**9.** $[M20]$ Let $b_n$ be the number of permutations on $n$ elements obtainable by the use of an input-restricted deque. (Note that $b_4 = 22$, as shown in exercise 7.) Show that $b_n$ is also the number of permutations on $n$ elements with an *output*-restricted deque.

**10.** $[M25]$ (See exercise 3.) Let $\texttt{S}$, $\texttt{Q}$, and $\texttt{X}$ denote respectively the operations of inserting an element at the left, inserting an element at the right, and emitting an element from the left, of an output-restricted deque. For example, the sequence $\texttt{QQXSXSXX}$ will transform the input sequence $1234$ into $1342$. The sequence $\texttt{SXQSXSXX}$ gives the same transformation.

Find a way to define the concept of an *admissible* sequence of the symbols $\texttt{S}$, $\texttt{Q}$, and $\texttt{X}$, so that the following property holds: Every permutation of $n$ elements that is attainable with an output-restricted deque corresponds to precisely one admissible sequence.

**► 11.** $[M40]$ As a consequence of exercises 9 and 10, the number $b_n$ is the number of admissible sequences of length $2n$. Find a closed form for the generating function $\sum_{n \ge 0} b_n z^n$.

**12.** $[HM34]$ Compute the asymptotic values of the quantities $a_n$ and $b_n$ in exercises 4 and 11.

**13.** $[M48]$ How many permutations of $n$ elements are obtainable with the use of a general deque? [See Rosenstiehl and Tarjan, *J. Algorithms* **5** (1984), 389–390, for an algorithm that decides in $O(n)$ steps whether or not a given permutation is obtainable.]

**► 14.** $[26]$ Suppose you are allowed to use only stacks as data structures. How can you implement a queue efficiently with two stacks?
