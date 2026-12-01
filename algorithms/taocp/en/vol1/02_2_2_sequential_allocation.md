<!-- [Vol. 1 | Book Page 244 | PDF Page 260] -->

### 2.2.2. Sequential Allocation

The simplest and most natural way to keep a linear list inside a computer is to put the list items in consecutive locations, one node after the other. Then we will have

$$\texttt{LOC(X[}j + 1\texttt{])} = \texttt{LOC(X[}j\texttt{])} + c,$$

where $c$ is the number of words per node. (Usually $c = 1$. When $c > 1$, it is sometimes more convenient to split a single list into $c$ "parallel" lists, so that the $k$th word of node $\texttt{X[}j\texttt{]}$ is stored a fixed distance from the location of the first word of $\texttt{X[}j\texttt{]}$, depending on $k$. We will continually assume, however, that adjacent groups of $c$ words form a single node.) In general,

$$\texttt{LOC(X[}j\texttt{])} = \text{L}_0 + cj, \tag{1}$$

where $\text{L}_0$ is a constant called the *base address*, the location of an artificially assumed node $\texttt{X[0]}$.

This technique for representing a linear list is so obvious and well-known that there seems to be no need to dwell on it at any length. But we will be seeing many other "more sophisticated" methods of representation later on in this chapter, and it is a good idea to examine the simple case first to see just how far we can go with it. It is important to understand the limitations as well as the power of the use of sequential allocation.

Sequential allocation is quite convenient for dealing with a *stack*. We simply have a variable $\texttt{T}$ called the *stack pointer*. When the stack is empty, we let $\texttt{T} = 0$. To place a new element $\texttt{Y}$ on top of the stack, we set

$$\texttt{T} \leftarrow \texttt{T} + 1; \qquad \texttt{X[T]} \leftarrow \texttt{Y}. \tag{2}$$

And when the stack is not empty, we can set $\texttt{Y}$ equal to the top node and delete that node by reversing the actions of $(2)$:

$$\texttt{Y} \leftarrow \texttt{X[T]}; \qquad \texttt{T} \leftarrow \texttt{T} - 1. \tag{3}$$

(Inside a computer it is usually most efficient to maintain the value $c\texttt{T}$ instead of $\texttt{T}$, because of $(1)$. Such modifications are easily made, so we will continue our discussion as though $c = 1$.)

The representation of a *queue* or a more general *deque* is a little trickier. An obvious solution is to keep two pointers, say $\texttt{F}$ and $\texttt{R}$ (for the front and rear of the queue), with $\texttt{F} = \texttt{R} = 0$ when the queue is empty. Then inserting an element at the rear of the queue would be

$$\texttt{R} \leftarrow \texttt{R} + 1; \qquad \texttt{X[R]} \leftarrow \texttt{Y}. \tag{4}$$

Removing the front node ($\texttt{F}$ points just below the front) would be

$$\texttt{F} \leftarrow \texttt{F} + 1; \qquad \texttt{Y} \leftarrow \texttt{X[F]}; \qquad \text{if } \texttt{F} = \texttt{R}, \text{ then set } \texttt{F} \leftarrow \texttt{R} \leftarrow 0. \tag{5}$$

But note what can happen: If $\texttt{R}$ always stays ahead of $\texttt{F}$ (so that there is always at least one node in the queue) the table entries used are $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[1000]}, \dots,$ ad infinitum, and this is terribly wasteful of storage space. The simple method of $(4)$ and $(5)$ should therefore be used only in the situation

<!-- [Vol. 1 | Book Page 245 | PDF Page 261] -->

when $\texttt{F}$ is known to catch up to $\texttt{R}$ quite regularly — for example, if all deletions come in spurts that empty the queue.

To circumvent the problem of the queue overrunning memory, we can set aside $\texttt{M}$ nodes $\texttt{X[1]}, \dots, \texttt{X[M]}$ arranged implicitly in a circle with $\texttt{X[1]}$ following $\texttt{X[M]}$. Then processes $(4)$ and $(5)$ above become

$$\begin{aligned}
\text{if } \texttt{R} = \texttt{M} \text{ then } \texttt{R} &\leftarrow 1, \quad \text{otherwise } \texttt{R} \leftarrow \texttt{R} + 1; & \texttt{X[R]} &\leftarrow \texttt{Y}. \tag{6} \\
\text{if } \texttt{F} = \texttt{M} \text{ then } \texttt{F} &\leftarrow 1, \quad \text{otherwise } \texttt{F} \leftarrow \texttt{F} + 1; & \texttt{Y} &\leftarrow \texttt{X[F]}. \tag{7}
\end{aligned}$$

We have, in fact, already seen circular queuing action like this, when we looked at input-output buffering in Section 1.4.4.

Our discussion so far has been very unrealistic, because we have tacitly assumed that nothing could go wrong. When we deleted a node from a stack or queue, we assumed that there was at least one node present. When we inserted a node into a stack or queue, we assumed that there was room for it in memory. But clearly the method of $(6)$ and $(7)$ allows at most $\texttt{M}$ nodes in the entire queue, and methods $(2)$, $(3)$, $(4)$, $(5)$ allow $\texttt{T}$ and $\texttt{R}$ to reach only a certain maximum amount within any given computer program. The following specifications show how the actions should be rewritten for the common case where we do not assume that these restrictions are automatically satisfied:

$$\begin{aligned}
\texttt{X} \Leftarrow \texttt{Y} \text{ (insert into stack):} &\quad \begin{cases}
\texttt{T} \leftarrow \texttt{T} + 1; \\
\text{if } \texttt{T} > \texttt{M}, \text{ then } \texttt{OVERFLOW}; \\
\texttt{X[T]} \leftarrow \texttt{Y}.
\end{cases} \tag{2a} \\[6pt]
\texttt{Y} \Leftarrow \texttt{X} \text{ (delete from stack):} &\quad \begin{cases}
\text{if } \texttt{T} = 0, \text{ then } \texttt{UNDERFLOW}; \\
\texttt{Y} \leftarrow \texttt{X[T]}; \\
\texttt{T} \leftarrow \texttt{T} - 1.
\end{cases} \tag{3a} \\[6pt]
\texttt{X} \Leftarrow \texttt{Y} \text{ (insert into queue):} &\quad \begin{cases}
\text{if } \texttt{R} = \texttt{M}, \text{ then } \texttt{R} \leftarrow 1, \text{ otherwise } \texttt{R} \leftarrow \texttt{R} + 1; \\
\text{if } \texttt{R} = \texttt{F}, \text{ then } \texttt{OVERFLOW}; \\
\texttt{X[R]} \leftarrow \texttt{Y}.
\end{cases} \tag{6a} \\[6pt]
\texttt{Y} \Leftarrow \texttt{X} \text{ (delete from queue):} &\quad \begin{cases}
\text{if } \texttt{F} = \texttt{R}, \text{ then } \texttt{UNDERFLOW}; \\
\text{if } \texttt{F} = \texttt{M}, \text{ then } \texttt{F} \leftarrow 1, \text{ otherwise } \texttt{F} \leftarrow \texttt{F} + 1; \\
\texttt{Y} \leftarrow \texttt{X[F]}.
\end{cases} \tag{7a}
\end{aligned}$$

Here we assume that $\texttt{X[1]}, \dots, \texttt{X[M]}$ is the total amount of space allowed for the list; `OVERFLOW` and `UNDERFLOW` mean an excess or deficiency of items. The initial setting $\texttt{F} = \texttt{R} = 0$ for the queue pointers is no longer valid when we use $(6\text{a})$ and $(7\text{a})$, because overflow will not be detected when $\texttt{F} = 0$; we should start with $\texttt{F} = \texttt{R} = 1$, say.

The reader is urged to work exercise 1, which discusses a nontrivial aspect of this simple queuing mechanism.

The next question is, "What do we do when `UNDERFLOW` or `OVERFLOW` occurs?" In the case of `UNDERFLOW`, we have tried to remove a nonexistent item; this is usually a meaningful condition — not an error situation — that can be used to govern the flow of a program. For example, we might want to delete items repeatedly until `UNDERFLOW` occurs. An `OVERFLOW` situation, however, is

<!-- [Vol. 1 | Book Page 246 | PDF Page 262] -->

usually an error; it means that the table is full already, yet there is still more information waiting to be put in. The usual policy in case of `OVERFLOW` is to report reluctantly that the program cannot go on because its storage capacity has been exceeded; then the program terminates.

Of course we hate to give up in an `OVERFLOW` situation when only one list has gotten too large, while other lists of the same program may very well have plenty of room remaining. In the discussion above we were primarily thinking of a program with only one list. However, we frequently encounter programs that involve several stacks, each of which has a dynamically varying size. In such a situation we don't want to impose a maximum size on each stack, since the size is usually unpredictable; and even if a maximum size has been determined for each stack, we will rarely find *all* stacks simultaneously filling their maximum capacity.

When there are just two variable-size lists, they can coexist together very nicely if we let the lists grow toward each other:

![Two variable-size lists growing toward each other in memory](../../assets/vol1/fig_02_02_two_lists_memory.png)

Here list 1 expands to the right, and list 2 (stored in reverse order) expands to the left. `OVERFLOW` will not occur unless the total size of both lists exhausts all memory space. The lists may independently expand and contract so that the effective maximum size of each one could be significantly more than half of the available space. This layout of memory space is used very frequently.

We can easily convince ourselves, however, that there is no way to store three or more variable-size sequential lists in memory so that (a) `OVERFLOW` will occur only when the total size of all lists exceeds the total space, and (b) each list has a fixed location for its "bottom" element. When there are, say, ten or more variable-size lists — and this is not unusual — the storage allocation problem becomes very significant. If we wish to satisfy condition (a), we must give up condition (b); that is, we must allow the "bottom" elements of the lists to change their positions. This means that the location $\text{L}_0$ of Eq. $(1)$ is not constant any longer; no reference to the table may be made to an absolute memory address, since all references must be relative to the base address $\text{L}_0$. In the case of `MIX`, the coding to bring the `I`th one-word node into register A is changed from

$$\begin{array}{ll}
\texttt{LD1} & \texttt{I} \\
\texttt{LDA} & \text{L}_0\texttt{,1}
\end{array}
\qquad\text{to, for example,}\qquad
\begin{array}{ll}
\texttt{LD1} & \texttt{I} \\
\texttt{LDA} & \texttt{BASE(0:2)} \\
\texttt{STA} & \texttt{*+1(0:2)} \\
\texttt{LDA} & \texttt{*,1}
\end{array} \tag{8}$$

where `BASE` contains

$$\begin{array}{|c|c|c|c|}
\hline
\quad \text{L}_0 \quad & 0 & 0 & 0 \\
\hline
\end{array}\,.$$

Such relative addressing evidently takes longer than fixed-base addressing, although it would be only slightly slower if `MIX` had an "indirect addressing" feature (see exercise 3).

<!-- [Vol. 1 | Book Page 247 | PDF Page 263] -->

An important special case occurs when each of the variable-size lists is a stack. Then, since only the top element of each stack is relevant at any time, we can proceed almost as efficiently as before. Suppose that we have $n$ stacks; the insertion and deletion algorithms above become the following, if $\texttt{BASE[}i\texttt{]}$ and $\texttt{TOP[}i\texttt{]}$ are link variables for the $i$th stack, and if each node is one word long:

$$\begin{aligned}
\text{Insertion:} &\quad \texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} + 1;\ \text{if } \texttt{TOP[}i\texttt{]} > \texttt{BASE[}i + 1\texttt{]},\ \text{then} \\
&\qquad \texttt{OVERFLOW};\ \text{otherwise set } \texttt{CONTENTS(TOP[}i\texttt{])} \leftarrow \texttt{Y}. \tag{9} \\[6pt]
\text{Deletion:} &\quad \text{if } \texttt{TOP[}i\texttt{]} = \texttt{BASE[}i\texttt{]},\ \text{then } \texttt{UNDERFLOW};\ \text{otherwise} \\
&\qquad \text{set } \texttt{Y} \leftarrow \texttt{CONTENTS(TOP[}i\texttt{])},\ \texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} - 1. \tag{10}
\end{aligned}$$

Here $\texttt{BASE[}i + 1\texttt{]}$ is the base location of the $(i + 1)$st stack. The condition $\texttt{TOP[}i\texttt{]} = \texttt{BASE[}i\texttt{]}$ means that stack $i$ is empty.

In $(9)$, `OVERFLOW` is no longer such a crisis as it was before; we can "repack memory," making room for the table that overflowed by taking some away from tables that aren't yet filled. Several ways to do the repacking suggest themselves; we will now consider some of them in detail, since they can be quite important when linear lists are allocated sequentially. We will start by giving the simplest of the methods, and will then consider some of the alternatives.

Assume that there are $n$ stacks, and that the values $\texttt{BASE[}i\texttt{]}$ and $\texttt{TOP[}i\texttt{]}$ are to be manipulated as in $(9)$ and $(10)$. These stacks are all supposed to share a common memory area consisting of all locations $\text{L}$ with $\text{L}_0 < \text{L} \le \text{L}_\infty$. (Here $\text{L}_0$ and $\text{L}_\infty$ are constants that specify the total number of words available for use.) We might start out with all stacks empty, and

$$\texttt{BASE[}j\texttt{]} = \texttt{TOP[}j\texttt{]} = \text{L}_0 \qquad \text{for } 1 \le j \le n. \tag{11}$$

We also set $\texttt{BASE[}n + 1\texttt{]} = \text{L}_\infty$ so that $(9)$ will work properly for $i = n$.

When `OVERFLOW` occurs with respect to stack $i$, there are three possibilities:

- a) We find the smallest $k$ for which $i < k \le n$ and $\texttt{TOP[}k\texttt{]} < \texttt{BASE[}k + 1\texttt{]}$, if any such $k$ exist. Now move things *up* one notch:
  $$\text{Set } \texttt{CONTENTS(L} + 1\texttt{)} \leftarrow \texttt{CONTENTS(L)}, \quad \text{for } \texttt{TOP[}k\texttt{]} \ge \text{L} > \texttt{BASE[}i + 1\texttt{]}.$$
  (This must be done for decreasing, not increasing, values of $\text{L}$ to avoid losing information. It is possible that $\texttt{TOP[}k\texttt{]} = \texttt{BASE[}i + 1\texttt{]}$, in which case nothing needs to be moved.) Finally we set $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{BASE[}j\texttt{]} + 1$ and $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} + 1$, for $i < j \le k$.
- b) No $k$ can be found as in (a), but we find the largest $k$ for which $1 \le k < i$ and $\texttt{TOP[}k\texttt{]} < \texttt{BASE[}k + 1\texttt{]}$. Now move things *down* one notch:
  $$\text{Set } \texttt{CONTENTS(L} - 1\texttt{)} \leftarrow \texttt{CONTENTS(L)}, \quad \text{for } \texttt{BASE[}k + 1\texttt{]} < \text{L} \le \texttt{TOP[}i\texttt{]}.$$
  (This must be done for increasing values of $\text{L}$.) Then set $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{BASE[}j\texttt{]} - 1$ and $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - 1$, for $k < j \le i$.
- c) We have $\texttt{TOP[}k\texttt{]} = \texttt{BASE[}k + 1\texttt{]}$ for all $k \ne i$. Then obviously we cannot find room for the new stack entry, and we must give up.

<!-- [Vol. 1 | Book Page 248 | PDF Page 264] -->

![Fig. 4. Example of memory configuration after several insertions and deletions.](../../assets/vol1/fig_02_04_memory_configuration.png)

**Fig. 4.** Example of memory configuration after several insertions and deletions.

Figure 4 illustrates the configuration of memory for the case $n = 4$, $\text{L}_0 = 0$, $\text{L}_\infty = 20$, after the successive actions

$$\text{I}_1^*\, \text{I}_1^*\, \text{I}_4^{\phantom{*}}\, \text{I}_2^*\, \text{D}_1^{\phantom{*}}\, \text{I}_3^*\, \text{I}_1^{\phantom{*}}\, \text{I}_1^*\, \text{I}_2^*\, \text{I}_4^{\phantom{*}}\, \text{D}_2^{\phantom{*}}\, \text{D}_1^{\phantom{*}}. \tag{12}$$

(Here $\text{I}_j$ and $\text{D}_j$ refer to insertion and deletion in stack $j$, and an asterisk refers to an occurrence of `OVERFLOW`, assuming that no space is initially allocated to stacks $1, 2,$ and $3$.)

It is clear that many of the first stack overflows that occur with this method could be eliminated if we chose our initial conditions wisely, instead of allocating all space initially to the $n$th stack as suggested in $(11)$. For example, if we expect each stack to be of the same size, we can start out with

$$\texttt{BASE[}j\texttt{]} = \texttt{TOP[}j\texttt{]} = \biggl\lfloor \biggl(\frac{j - 1}{n}\biggr)(\text{L}_\infty - \text{L}_0) \biggr\rfloor + \text{L}_0, \qquad \text{for } 1 \le j \le n. \tag{13}$$

Operating experience with a particular program may suggest better starting values; however, no matter how well the initial allocation is set up, it can save at most a fixed number of overflows, and the effect is noticeable only in the early stages of a program run. (See exercise 17.)

Another possible way to improve the method above would be to make room for more than one new entry each time memory is repacked. This idea has been exploited by J. Garwick, who suggests a complete repacking of memory when overflow occurs, based on the change in size of each stack since the last repacking. His algorithm uses an additional array, called $\texttt{OLDTOP[}j\texttt{]}$, $1 \le j \le n$, which retains the value that $\texttt{TOP[}j\texttt{]}$ had just after the previous allocation of memory. Initially, the tables are set as before, with $\texttt{OLDTOP[}j\texttt{]} = \texttt{TOP[}j\texttt{]}$. The algorithm proceeds as follows:

**Algorithm G** (*Reallocate sequential tables*). Assume that `OVERFLOW` has occurred in stack $i$, according to $(9)$. After Algorithm G has been performed, either we will find the memory capacity exceeded or the memory will have been rearranged so that the action $\texttt{NODE(TOP[}i\texttt{])} \leftarrow \texttt{Y}$ may be done. (Notice that $\texttt{TOP[}i\texttt{]}$ has already been increased in $(9)$ before Algorithm G takes place.)

- **G1.** [Initialize.] Set $\texttt{SUM} \leftarrow \text{L}_\infty - \text{L}_0$, $\texttt{INC} \leftarrow 0$. Then do step G2 for $1 \le j \le n$. (The effect will be to make `SUM` equal to the total amount of memory space left, and `INC` equal to the total amount of increases in table sizes since the last allocation.) After this has been done, go on to step G3.

<!-- [Vol. 1 | Book Page 249 | PDF Page 265] -->

- **G2.** [Gather statistics.] Set $\texttt{SUM} \leftarrow \texttt{SUM} - (\texttt{TOP[}j\texttt{]} - \texttt{BASE[}j\texttt{]})$. If $\texttt{TOP[}j\texttt{]} > \texttt{OLDTOP[}j\texttt{]}$, set $\texttt{D[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - \texttt{OLDTOP[}j\texttt{]}$ and $\texttt{INC} \leftarrow \texttt{INC} + \texttt{D[}j\texttt{]}$; otherwise set $\texttt{D[}j\texttt{]} \leftarrow 0$.
- **G3.** [Is memory full?] If $\texttt{SUM} < 0$, we cannot proceed.
- **G4.** [Compute allocation factors.] Set $\alpha \leftarrow 0.1 \times \texttt{SUM}/n$, $\beta \leftarrow 0.9 \times \texttt{SUM}/\texttt{INC}$. (Here $\alpha$ and $\beta$ are fractions, not integers, which are to be computed to reasonable accuracy. The following step awards the available space to individual lists as follows: Approximately $10$ percent of the memory presently available will be shared equally among the $n$ lists, and the other $90$ percent will be divided proportionally to the amount of increase in table size since the previous allocation.)
- **G5.** [Compute new base addresses.] Set $\texttt{NEWBASE[1]} \leftarrow \texttt{BASE[1]}$ and $\sigma \leftarrow 0$; then for $j = 2, 3, \dots, n$ set $\tau \leftarrow \sigma + \alpha + \texttt{D[}j - 1\texttt{]}\beta$, $\texttt{NEWBASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j - 1\texttt{]} + \texttt{TOP[}j - 1\texttt{]} - \texttt{BASE[}j - 1\texttt{]} + \lfloor \tau \rfloor - \lfloor \sigma \rfloor$, and $\sigma \leftarrow \tau$.
- **G6.** [Repack.] Set $\texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} - 1$. (This reflects the true size of the $i$th list, so that no attempt will be made to move information from beyond the list boundary.) Perform Algorithm R below, and then reset $\texttt{TOP[}i\texttt{]} \leftarrow \texttt{TOP[}i\texttt{]} + 1$. Finally set $\texttt{OLDTOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]}$ for $1 \le j \le n$. $\blacksquare$

Perhaps the most interesting part of this whole algorithm is the general repacking process, which we shall now describe. Repacking is not trivial, since some portions of memory shift up and others shift down; it is obviously important not to overwrite any of the good information in memory while it is being moved.

**Algorithm R** (*Relocate sequential tables*). For $1 \le j \le n$, the information specified by $\texttt{BASE[}j\texttt{]}$ and $\texttt{TOP[}j\texttt{]}$ in accord with the conventions stated above is moved to new positions specified by $\texttt{NEWBASE[}j\texttt{]}$, and the values of $\texttt{BASE[}j\texttt{]}$ and $\texttt{TOP[}j\texttt{]}$ are suitably adjusted. This algorithm is based on the easily verified fact that the data to be moved downward cannot overlap with any data that is to be moved upward, nor with any data that is supposed to stay put.

- **R1.** [Initialize.] Set $j \leftarrow 1$.
- **R2.** [Find start of shift.] (Now all lists from $1$ to $j$ that were to be moved down have been shifted into the desired position.) Increase $j$ in steps of $1$ until finding either
  - a) $\texttt{NEWBASE[}j\texttt{]} < \texttt{BASE[}j\texttt{]}$: Go to R3; or
  - b) $j > n$: Go to R4.
- **R3.** [Shift list down.] Set $\delta \leftarrow \texttt{BASE[}j\texttt{]} - \texttt{NEWBASE[}j\texttt{]}$. Set $\texttt{CONTENTS(L} - \delta\texttt{)} \leftarrow \texttt{CONTENTS(L)}$, for $\text{L} = \texttt{BASE[}j\texttt{]} + 1, \texttt{BASE[}j\texttt{]} + 2, \dots, \texttt{TOP[}j\texttt{]}$. (It is possible for $\texttt{BASE[}j\texttt{]}$ to equal $\texttt{TOP[}j\texttt{]}$, in which case no action is required.) Set $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j\texttt{]}$, $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} - \delta$. Go back to R2.
- **R4.** [Find start of shift.] (Now all lists from $j$ to $n$ that were to be moved up have been shifted into the desired position.) Decrease $j$ in steps of $1$ until finding either
  - a) $\texttt{NEWBASE[}j\texttt{]} > \texttt{BASE[}j\texttt{]}$: Go to R5; or
  - b) $j = 1$: The algorithm terminates.

<!-- [Vol. 1 | Book Page 250 | PDF Page 266] -->

- **R5.** [Shift list up.] Set $\delta \leftarrow \texttt{NEWBASE[}j\texttt{]} - \texttt{BASE[}j\texttt{]}$. Set $\texttt{CONTENTS(L} + \delta\texttt{)} \leftarrow \texttt{CONTENTS(L)}$, for $\text{L} = \texttt{TOP[}j\texttt{]}, \texttt{TOP[}j\texttt{]} - 1, \dots, \texttt{BASE[}j\texttt{]} + 1$. (As in step R3, no action may actually be needed here.) Set $\texttt{BASE[}j\texttt{]} \leftarrow \texttt{NEWBASE[}j\texttt{]}$, $\texttt{TOP[}j\texttt{]} \leftarrow \texttt{TOP[}j\texttt{]} + \delta$. Go back to R4. $\blacksquare$

Notice that stack 1 never needs to be moved. Therefore we should put the largest stack first, if we know which one will be largest.

In Algorithms G and R we have purposely made it possible to have

$$\texttt{OLDTOP[}j\texttt{]} \equiv \texttt{D[}j\texttt{]} \equiv \texttt{NEWBASE[}j + 1\texttt{]}$$

for $1 \le j \le n$; that is, these three tables can share common memory locations since their values are never needed at conflicting times.

We have described these repacking algorithms for stacks, but it is clear that they can be adapted to any relatively addressed tables in which the current information is contained between $\texttt{BASE[}j\texttt{]}$ and $\texttt{TOP[}j\texttt{]}$. Other pointers (for example, $\texttt{FRONT[}j\texttt{]}$ and $\texttt{REAR[}j\texttt{]}$) could also be attached to the lists, making them serve as a queue or deque. See exercise 8, which considers the case of a queue in detail.

The mathematical analysis of dynamic storage-allocation algorithms like those above is extremely difficult. Some interesting results appear in the exercises below, although they only begin to scratch the surface as far as the general behavior is concerned.

As an example of the theory that *can* be derived, suppose we consider the case when the tables grow only by insertion; deletions and subsequent insertions that cancel their effect are ignored. Let us assume further that each table is expected to fill at the same rate. This situation can be modeled by imagining a sequence of $m$ insertion operations $a_1, a_2, \dots, a_m$, where each $a_i$ is an integer between $1$ and $n$ (representing an insertion on top of stack $a_i$). For example, the sequence $1, 1, 2, 2, 1$ means two insertions to stack 1, followed by two to stack 2, followed by another onto stack 1. We can regard each of the $n^m$ possible specifications $a_1, a_2, \dots, a_m$ as equally likely, and then we can ask for the average number of times it is necessary to move a word from one location to another during the repacking operations as the entire table is built. For the first algorithm, starting with all available space given to the $n$th stack, this question is analyzed in exercise 9. We find that the average number of move operations required is

$$\frac{1}{2}\biggl(1 - \frac{1}{n}\biggr)\binom{m}{2}. \tag{14}$$

Thus, as we might expect, the number of moves is essentially proportional to the *square* of the number of times the tables grow. The same is true if the individual stacks aren't equally likely (see exercise 10).

The moral of the story seems to be that a very large number of moves will be made if a reasonably large number of items is put into the tables. This is the price we must pay for the ability to pack a large number of sequential tables together tightly. No theory has been developed to analyze the average

<!-- [Vol. 1 | Book Page 251 | PDF Page 267] -->

behavior of Algorithm G, and it is unlikely that any simple model will be able to describe the characteristics of real-life tables in such an environment. However, exercise 18 provides a worst-case guarantee that the running time will not be too bad if the memory doesn't get too full.

Experience shows that when memory is only half loaded (that is, when the available space equals half the total space), we need very little rearranging of the tables with Algorithm G. The important thing is perhaps that the algorithm behaves well in the half-full case and that it at least delivers the right answers in the almost-full case.

But let us think about the almost-full case more carefully. When the tables nearly fill memory, Algorithm R takes rather long to perform its job. And to make matters worse, `OVERFLOW` is much more frequent just before the memory space is used up. There are very few programs that will come *close* to filling memory without soon thereafter completely overflowing it; and those that do overflow memory will probably waste enormous amounts of time in Algorithms G and R just before memory is overrun. Unfortunately, undebugged programs will frequently overflow memory capacity. To avoid wasting all this time, a possible suggestion would be to stop Algorithm G in step G3 if `SUM` is less than $S_{\min}$, where the latter is chosen by the programmer to prevent excessive repacking. When there are many variable-size sequential tables, we should *not* expect to make use of $100$ percent of the memory space before storage is exceeded.

Further study of Algorithm G has been made by D. S. Wise and D. C. Watson, *BIT* **16** (1976), 442–450. See also A. S. Fraenkel, *Inf. Proc. Letters* **8** (1979), 9–10, who suggests working with pairs of stacks that grow towards each other.

### EXERCISES

**► 1.** $[15]$ In the queue operations given by $(6\text{a})$ and $(7\text{a})$, how many items can be in the queue at one time without `OVERFLOW` occurring?

**► 2.** $[22]$ Generalize the method of $(6\text{a})$ and $(7\text{a})$ so that it will apply to any deque with fewer than $\texttt{M}$ elements. In other words, give specifications for the other two operations, "delete from rear" and "insert at front."

**3.** $[21]$ Suppose that `MIX` is extended as follows: The $\text{I}$-field of each instruction is to have the form $8\text{I}_1 + \text{I}_2$, where $0 \le \text{I}_1 < 8$, $0 \le \text{I}_2 < 8$. In assembly language one writes "`OP ADDRESS,I1:I2`" or (as presently) "`OP ADDRESS,I2`" if $\text{I}_1 = 0$. The meaning is to perform first the "address modification" $\text{I}_1$ on `ADDRESS`, then to perform the "address modification" $\text{I}_2$ on the resulting address, and finally to perform the `OP` with the new address. The address modifications are defined as follows:
- $0$: $\text{M} = \text{A}$
- $1$: $\text{M} = \text{A} + \text{rI1}$
- $2$: $\text{M} = \text{A} + \text{rI2}$
- $\dots$
- $6$: $\text{M} = \text{A} + \text{rI6}$
- $7$: $\text{M} =$ resulting address defined from the "`ADDRESS,I1:I2`" fields found in location $\text{A}$. The case $\text{I}_1 = \text{I}_2 = 7$ in location $\text{A}$ is not allowed. (The reason for the latter restriction is discussed in exercise 5.)

<!-- [Vol. 1 | Book Page 252 | PDF Page 268] -->

Here $\text{A}$ denotes the address before the operation, and $\text{M}$ denotes the resulting address after the address modification. In all cases the result is undefined if the value of $\text{M}$ does not fit in two bytes and a sign. The execution time is increased by one unit for each "indirect-addressing" (modification $7$) operation performed.

As a nontrivial example, suppose that location $1000$ contains "`NOP 1000,1:7`"; location $1001$ contains "`NOP 1000,2`"; and index registers $1$ and $2$ respectively contain $1$ and $2$. Then the command "`LDA 1000,7:2`" is equivalent to "`LDA 1004`", because

$$\texttt{1000,7:2} = (\texttt{1000,1:7})\texttt{,2} = (\texttt{1001,7})\texttt{,2} = (\texttt{1000,2})\texttt{,2} = \texttt{1002,2} = \texttt{1004}.$$

- a) Using this indirect addressing feature (if necessary), show how to simplify the coding on the right-hand side of $(8)$ so that two instructions are saved per reference to the table. How much faster is your code than $(8)$?
- b) Suppose there are several tables whose base addresses are stored in locations $\texttt{BASE} + 1, \texttt{BASE} + 2, \texttt{BASE} + 3, \dots$; how can the indirect addressing feature be used to bring the `I`th element of the `J`th table into register A in one instruction, assuming that `I` is in rI1 and `J` is in rI2?
- c) What is the effect of the instruction "`ENT4 X,7`", assuming that the $(3:3)$-field in location `X` is zero?

**4.** $[25]$ Assume that `MIX` has been extended as in exercise 3. Show how to give a *single instruction* (plus auxiliary constants) for each of the following actions:
- a) To loop indefinitely because indirect addressing never terminates.
- b) To bring into register A the value $\texttt{LINK(LINK(}x\texttt{))}$, where the value of link variable $x$ is stored in the $(0:2)$ field of the location whose symbolic address is `X`, the value of $\texttt{LINK(}x\texttt{)}$ is stored in the $(0:2)$ field of location $x$, etc., assuming that the $(3:3)$ fields in these locations are zero.
- c) To bring into register A the value $\texttt{LINK(LINK(LINK(}x\texttt{)))}$, under assumptions like those in (b).
- d) To bring into register A the contents of location $\text{rI1} + \text{rI2} + \text{rI3} + \text{rI4} + \text{rI5} + \text{rI6}$.
- e) To quadruple the current value of rI6.

**► 5.** $[35]$ The extension of `MIX` suggested in exercise 3 has an unfortunate restriction that "`7:7`" is not allowed in an indirectly addressed location.
- a) Give an example to indicate that, without this restriction, it would probably be necessary for the `MIX` hardware to be capable of maintaining a long internal stack of three-bit items. (This would be prohibitively expensive hardware, even for a mythical computer like `MIX`.)
- b) Explain why such a stack is not needed under the present restriction; in other words, design an algorithm with which the hardware of a computer could perform the desired address modifications without much additional register capacity.
- c) Give a milder restriction than that of exercise 3 on the use of `7:7` that alleviates the difficulties of exercise 4(iii), yet can be cheaply implemented in computer hardware.

**6.** $[10]$ Starting with the memory configuration shown in Fig. 4, determine which of the following sequences of operations causes overflow or underflow:

$$\text{(a) } \text{I}_1; \quad \text{(b) } \text{I}_2; \quad \text{(c) } \text{I}_3; \quad \text{(d) } \text{I}_4\text{I}_4\text{I}_4\text{I}_4\text{I}_4; \quad \text{(e) } \text{D}_2\text{D}_2\text{I}_2\text{I}_2\text{I}_2.$$

**7.** $[12]$ Step G4 of Algorithm G indicates a division by the quantity `INC`. Can `INC` ever be zero at that point in the algorithm?

**► 8.** $[26]$ Explain how to modify $(9)$, $(10)$, and the repacking algorithms for the case that one or more of the lists is a queue being handled circularly as in $(6\text{a})$ and $(7\text{a})$.

<!-- [Vol. 1 | Book Page 253 | PDF Page 269] -->

**► 9.** $[M27]$ Using the mathematical model described near the end of the text, prove that Eq. $(14)$ is the expected number of moves. (Note that the sequence $1, 1, 4, 2, 3, 1, 2, 4, 2, 1$ specifies $0 + 0 + 0 + 1 + 1 + 3 + 2 + 0 + 3 + 6 = 16$ moves.)

**10.** $[M28]$ Modify the mathematical model of exercise 9 so that some tables are expected to be larger than others: Let $p_k$ be the probability that $a_j = k$, for $1 \le j \le m$, $1 \le k \le n$. Thus $p_1 + p_2 + \dots + p_n = 1$; the previous exercise considered the special case $p_k = 1/n$ for all $k$. Determine the expected number of moves, as in Eq. $(14)$, for this more general case. It is possible to rearrange the relative order of the $n$ lists so that the lists expected to be longer are put to the right (or to the left) of the lists that are expected to be shorter; what relative order for the $n$ lists will minimize the expected number of moves, based on $p_1, p_2, \dots, p_n$?

**11.** $[M30]$ Generalize the argument of exercise 9 so that the first $t$ insertions in any stack cause no movement, while subsequent insertions are unaffected. Thus if $t = 2$, the sequence in exercise 9 specifies $0 + 0 + 0 + 0 + 0 + 3 + 0 + 0 + 3 + 6 = 12$ moves. What is the average total number of moves under this assumption? [This is an approximation to the behavior of the algorithm when each stack starts with $t$ available spaces.]

**12.** $[M28]$ The advantage of having two tables coexist in memory by growing towards each other, rather than by having them kept in separate independently bounded areas, may be quantitatively estimated (to a certain extent) as follows. Use the model of exercise 9 with $n = 2$; for each of the $2^m$ equally probable sequences $a_1, a_2, \dots, a_m$, let there be $k_1$ $1$s and $k_2$ $2$s. (Here $k_1$ and $k_2$ are the respective sizes of the two tables after the memory is full. We are able to run the algorithm with $m = k_1 + k_2$ locations when the tables are adjacent, instead of $2 \max(k_1, k_2)$ locations to get the same effect with separate tables.)

What is the average value of $\max(k_1, k_2)$?

**13.** $[HM42]$ The value $\max(k_1, k_2)$ investigated in exercise 12 will be even greater if larger fluctuations in the tables are introduced by allowing random *deletions* as well as random insertions. Suppose we alter the model so that with probability $p$ the sequence value $a_j$ is interpreted as a deletion instead of an insertion; the process continues until $k_1 + k_2$ (the total number of table locations in use) equals $m$. A deletion from an empty list causes no effect.

For example, if $m = 4$ it can be shown that we get the following probability distribution when the process stops:

$$\begin{array}{rccccc}
(k_1, k_2) = & (0, 4) & (1, 3) & (2, 2) & (3, 1) & (4, 0) \\[6pt]
\text{with probability} & \dfrac{1}{16 - 12p + 4p^2}, & \dfrac{1}{4}, & \dfrac{6 - 6p + 2p^2}{16 - 12p + 4p^2}, & \dfrac{1}{4}, & \dfrac{1}{16 - 12p + 4p^2}.
\end{array}$$

Thus as $p$ increases, the difference between $k_1$ and $k_2$ tends to increase. It is not difficult to show that in the limit as $p$ approaches unity, the distribution of $k_1$ becomes essentially uniform, and the limiting expected value of $\max(k_1, k_2)$ is exactly $\frac{3}{4}m + \frac{1}{4m}[m \text{ odd}]$. This behavior is quite different from that in the previous exercise (when $p = 0$); however, it may not be extremely significant, since when $p$ approaches unity, the amount of time taken to terminate the process rapidly approaches infinity. The problem posed in this exercise is to examine the dependence of $\max(k_1, k_2)$ on $p$ and $m$, and to determine asymptotic formulas for fixed $p$ (like $p = \frac{1}{3}$) as $m$ approaches infinity. The case $p = \frac{1}{2}$ is particularly interesting.

<!-- [Vol. 1 | Book Page 254 | PDF Page 270] -->

**14.** $[HM43]$ Generalize the result of exercise 12 to arbitrary $n \ge 2$, by showing that, when $n$ is fixed and $m$ approaches infinity, the quantity

$$\frac{m!}{n^m} \sum_{\substack{k_1 + k_2 + \dots + k_n = m \\ k_1, k_2, \dots, k_n \ge 0}} \frac{\max(k_1, k_2, \dots, k_n)}{k_1!\,k_2!\dots k_n!}$$

has the asymptotic form $m/n + c_n\sqrt{m} + O(1)$. Determine the constants $c_2, c_3, c_4,$ and $c_5$.

**15.** $[40]$ Using a Monte Carlo method, simulate the behavior of Algorithm G under varying distributions of insertions and deletions. What do your experiments imply about the efficiency of Algorithm G? Compare its performance with the algorithm given earlier that shifts up and down one node at a time.

**16.** $[20]$ The text illustrates how two stacks can be located so they grow towards each other, thereby making efficient use of a common memory area. Can two *queues*, or a stack and a queue, make use of a common memory area with the same efficiency?

**17.** $[30]$ If $\sigma$ is any sequence of insertions and deletions such as $(12)$, let $s_0(\sigma)$ be the number of stack overflows that occur when the simple method of Fig. 4 is applied to $\sigma$ with initial conditions $(11)$, and let $s_1(\sigma)$ be the corresponding number of overflows with respect to other initial conditions such as $(13)$. Prove that $s_0(\sigma) \le s_1(\sigma) + \text{L}_\infty - \text{L}_0$.

**► 18.** $[M30]$ Show that the total running time for any sequence of $m$ insertions and/or deletions by Algorithms G and R is $O\bigl(m + n\sum_{k=1}^m \alpha_k / (1 - \alpha_k)\bigr)$, where $\alpha_k$ is the fraction of memory occupied on the most recent repacking previous to the $k$th operation; $\alpha_k = 0$ before the first repacking. (Therefore if the memory never gets more than, say, $90\%$ full, each operation takes at most $O(n)$ units of time in an amortized sense, regardless of the total memory size.) Assume that $\text{L}_\infty - \text{L}_0 \ge n^2$.

**► 19.** $[16]$ (*0-origin indexing.*) Experienced programmers learn that it is generally wise to denote the elements of a linear list by $\texttt{X[0]}, \texttt{X[1]}, \dots, \texttt{X[}n - 1\texttt{]}$, instead of using the more traditional notation $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[}n\texttt{]}$. Then, for example, the base address $\text{L}_0$ in $(1)$ points to the smallest cell of the array.

Revise the insertion and deletion methods $(2\text{a})$, $(3\text{a})$, $(6\text{a})$, and $(7\text{a})$ for stacks and queues so that they conform to this convention. In other words, change them so that the list elements will appear in the array $\texttt{X[0]}, \texttt{X[1]}, \dots, \texttt{X[M} - 1\texttt{]}$, instead of $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[M]}$.
