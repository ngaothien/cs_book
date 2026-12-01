<!-- [Vol. 1 | Book Page 280 | PDF Page 296] -->

### 2.2.5. Doubly Linked Lists

For even greater flexibility in the manipulation of linear lists, we can include two links in each node, pointing to the items on either side of that node:

![Doubly linked list with LEFT and RIGHT pointers](../../assets/vol1/fig_02_2_5_eq1_doubly_linked.png)

$$
\tag{1}
$$

Here `LEFT` and `RIGHT` are pointer variables to the left and right of the list. Each node of the list includes two links, called, for example, `LLINK` and `RLINK`. The operations of a general deque are readily performed with such a representation; see exercise 1. However, manipulations of doubly linked lists almost always become much easier if a *list head* node is part of each list, as described in the preceding section. When a list head is present, we have the following typical diagram of a doubly linked list:

![Doubly linked list with a list head](../../assets/vol1/fig_02_2_5_eq2_list_head.png)

$$
\tag{2}
$$

The `RLINK` and `LLINK` fields of the list head take the place of `LEFT` and `RIGHT` in (1). There is complete symmetry between left and right; the list head could equally well have been shown at the right of (2). If the list is empty, both link fields of the list head point to the head itself.

The list representation (2) clearly satisfies the condition

$$
\texttt{RLINK(LLINK(X))} = \texttt{LLINK(RLINK(X))} = \texttt{X} \tag{3}
$$

<!-- [Vol. 1 | Book Page 281 | PDF Page 297] -->

if `X` is the location of any node in the list (including the head). This fact is the principal reason that representation (2) is preferable to (1).

A doubly linked list usually takes more memory space than a singly linked one does (although there is sometimes room for another link in a node that doesn't fill a complete computer word). But the additional operations that can be performed efficiently with two-way links are often more than ample compensation for the extra space requirement. Besides the obvious advantage of being able to go back and forth at will when examining a doubly linked list, one of the principal new abilities is the fact that *we can delete $\texttt{NODE(X)}$ from the list it is in, given only the value of $\texttt{X}$*. This deletion operation is easy to derive from a “before and after” diagram (Fig. 11) and it is very simple:

$$
\begin{gathered}
\texttt{RLINK(LLINK(X))} \leftarrow \texttt{RLINK(X)}, \qquad \texttt{LLINK(RLINK(X))} \leftarrow \texttt{LLINK(X)}, \\
\texttt{AVAIL} \Leftarrow \texttt{X}.
\end{gathered}
\tag{4}
$$

In a list that has only one-way links, we cannot delete $\texttt{NODE(X)}$ without knowing which node precedes it in the chain, since the preceding node needs to have its link altered when $\texttt{NODE(X)}$ is deleted. In all the algorithms considered in Sections 2.2.3 and 2.2.4 this additional knowledge was present whenever a node was to be deleted; see, in particular, Algorithm 2.2.4A, where we had pointer `Q1` following pointer `Q` for just this purpose. But we will meet several algorithms that require removing random nodes from the middle of a list, and doubly linked lists are frequently used just for this reason. (We should point out that in a circular list it is possible to delete $\texttt{NODE(X)}$, given `X`, if we go around the entire circle to find the predecessor of `X`. But this operation is clearly inefficient when the list is long, so it is rarely an acceptable substitute for doubly linking the list. See also the answer to exercise 2.2.4–8.)

![Fig. 11. Deletion from a doubly linked list.](../../assets/vol1/fig_02_11_deletion_doubly_linked.png)

**Fig. 11.** Deletion from a doubly linked list.

Similarly, a doubly linked list permits the easy insertion of a node adjacent to $\texttt{NODE(X)}$ at either the left or the right. The steps

$$
\begin{gathered}
\texttt{P} \Leftarrow \texttt{AVAIL}, \qquad \texttt{LLINK(P)} \leftarrow \texttt{X}, \qquad \texttt{RLINK(P)} \leftarrow \texttt{RLINK(X)}, \\
\texttt{LLINK(RLINK(X))} \leftarrow \texttt{P}, \qquad \texttt{RLINK(X)} \leftarrow \texttt{P}
\end{gathered}
\tag{5}
$$

do such an insertion to the right of $\texttt{NODE(X)}$; and by interchanging left and right we get the corresponding algorithm for insertion to the left. Operation (5) changes the settings of five links, so it is a little slower than an insertion operation in a one-way list where only three links need to be changed.

<!-- [Vol. 1 | Book Page 282 | PDF Page 298] -->

As an example of the use of doubly linked lists, we will now consider the writing of a *discrete simulation* program. “Discrete simulation” means the simulation of a system in which all changes in the state of the system may be assumed to happen at certain discrete instants of time. The “system” being simulated is usually a set of individual activities that are largely independent although they interact with each other; examples are customers at a store, ships in a harbor, people in a corporation. In a discrete simulation, we proceed by doing whatever is to be done at a certain instant of simulated time, then advance the simulated clock to the next time when some action is scheduled to occur.

By contrast, a “continuous simulation” would be simulation of activities that are under continuous changes, such as traffic moving on a highway, spaceships traveling to other planets, etc. Continuous simulation can often be satisfactorily approximated by discrete simulation with very small time intervals between steps; however, in such a case we usually have “synchronous” discrete simulation, in which many parts of the system are slightly altered at each discrete time interval, and such an application generally calls for a somewhat different type of program organization than the kind considered here.

The program developed below simulates the elevator system in the Mathematics building of the California Institute of Technology. The results of such a simulation will perhaps be of use only to people who make reasonably frequent visits to Caltech; and even for them, it may be simpler just to try using the elevator several times instead of writing a computer program. But, as is usual with simulation studies, the methods we will use are of much more interest than the answers given by the program. The methods to be discussed below illustrate typical implementation techniques used with discrete simulation programs.

The Mathematics building has five floors: sub-basement, basement, first, second, and third. There is a single elevator, which has automatic controls and can stop at each floor. For convenience we will renumber the floors 0, 1, 2, 3, and 4.

On each floor there are two call buttons, one for `UP` and one for `DOWN`. (Actually floor 0 has only `UP` and floor 4 has only `DOWN`, but we may ignore that anomaly since the excess buttons will never be used.) Corresponding to these buttons, there are ten variables $\texttt{CALLUP[}j\texttt{]}$ and $\texttt{CALLDOWN[}j\texttt{]}$, $0 \le j \le 4$. There are also variables $\texttt{CALLCAR[}j\texttt{]}$, $0 \le j \le 4$, representing buttons within the elevator car, which direct it to a destination floor. When a person presses a button, the appropriate variable is set to 1; the elevator clears the variable to 0 after the request has been fulfilled.

So far we have described the elevator from a user's point of view; the situation is more interesting as viewed by the elevator. The elevator is in one of three states: `GOINGUP`, `GOINGDOWN`, or `NEUTRAL`. (The current state is indicated to passengers by lighted arrows inside the elevator.) If it is in `NEUTRAL` state and not on floor 2, the machine will close its doors and (if no command is given by the time its doors are shut) it will change to `GOINGUP` or `GOINGDOWN`, heading for floor 2. (This is the “home floor,” since most passengers get in there.) On floor 2 in `NEUTRAL` state, the doors will eventually close and the machine will wait

<!-- [Vol. 1 | Book Page 283 | PDF Page 299] -->

silently for another command. The first command received for another floor sets the machine `GOINGUP` or `GOINGDOWN` as appropriate; it stays in this state until there are no commands waiting in the same direction, and then it switches direction or switches to `NEUTRAL` just before opening the doors, depending on what other commands are in the `CALL` variables. The elevator takes a certain amount of time to open and close its doors, to accelerate and decelerate, and to get from one floor to another. All of these quantities are indicated in the algorithm below, which is much more precise than an informal description can be. The algorithm we will now study may not reflect the elevator's true principles of operation, but it is believed to be the simplest set of rules that explain all the phenomena observed during several hours of experimentation by the author during the writing of this section.

The elevator system is simulated by using two coroutines, one for the passengers and one for the elevator; these routines specify all the actions to be performed, as well as various time delays that are to be used in the simulation. In the following description, the variable `TIME` represents the current value of the simulated time clock. All units of time are given in *tenths of seconds*. There are also several other variables:

- `FLOOR`, the current position of the elevator;
- `D1`, a variable that is zero except during the time people are getting in or out of the elevator;
- `D2`, a variable that becomes zero if the elevator has sat on one floor without moving for 30 sec or more;
- `D3`, a variable that is zero except when the doors are open but nobody is getting in or out of the elevator;
- `STATE`, the current state of the elevator (`GOINGUP`, `GOINGDOWN`, or `NEUTRAL`).

Initially $\texttt{FLOOR} = 2$, $\texttt{D1} = \texttt{D2} = \texttt{D3} = 0$, and $\texttt{STATE} = \texttt{NEUTRAL}$.

**Coroutine U** (*Users*). Everyone who enters the system begins to perform the actions specified below, starting at step U1.

- **U1.** [Enter, prepare for successor.] The following quantities are determined in some manner that will not be specified here:
  - `IN`, the floor on which the new user has entered the system;
  - `OUT`, the floor to which this user wants to go ($\texttt{OUT} \ne \texttt{IN}$);
  - `GIVEUPTIME`, the amount of time this user will wait for the elevator before running out of patience and deciding to walk;
  - `INTERTIME`, the amount of time before another user will enter the system.

  After these quantities have been computed, the simulation program sets things up so that another user enters the system at $\texttt{TIME} + \texttt{INTERTIME}$.

- **U2.** [Signal and wait.] (The purpose of this step is to call for the elevator; some special cases arise if the elevator is already on the right floor.) If $\texttt{FLOOR} = \texttt{IN}$ and if the elevator's next action is step E6 below (that is, if the elevator doors are now closing), send the elevator immediately to its step E3 and cancel its

<!-- [Vol. 1 | Book Page 284 | PDF Page 300] -->

  activity E6. (This means that the doors will open again before the elevator moves.) If $\texttt{FLOOR} = \texttt{IN}$ and if $\texttt{D3} \ne 0$, set $\texttt{D3} \leftarrow 0$, set `D1` to a nonzero value, and start up the elevator's activity E4 again. (This means that the elevator doors are open on this floor, but everyone else has already gotten on or off. Elevator step E4 is a sequencing step that grants people permission to enter the elevator according to normal laws of courtesy; therefore, restarting E4 gives this user a chance to get in before the doors close.) In all other cases, the user sets $\texttt{CALLUP[IN]} \leftarrow 1$ or $\texttt{CALLDOWN[IN]} \leftarrow 1$, according as $\texttt{OUT} > \texttt{IN}$ or $\texttt{OUT} < \texttt{IN}$; and if $\texttt{D2} = 0$ or the elevator is in its “dormant” position E1, the `DECISION` subroutine specified below is performed. (The `DECISION` subroutine is used to take the elevator out of `NEUTRAL` state at certain critical times.)

- **U3.** [Enter queue.] Insert this user at the rear of $\texttt{QUEUE[IN]}$, which is a linear list representing the people waiting on this floor. Now the user waits patiently for `GIVEUPTIME` units of time, unless the elevator arrives first — more precisely, unless step E4 of the elevator routine below sends this user to U5 and cancels the scheduled activity U4.

- **U4.** [Give up.] If $\texttt{FLOOR} \ne \texttt{IN}$ or $\texttt{D1} = 0$, delete this user from $\texttt{QUEUE[IN]}$ and from the simulated system. (The user has decided that the elevator is too slow, or that a bit of exercise will be better than an elevator ride.) If $\texttt{FLOOR} = \texttt{IN}$ and $\texttt{D1} \ne 0$, the user stays and waits (knowing that the wait won't be long).

- **U5.** [Get in.] This user now leaves $\texttt{QUEUE[IN]}$ and enters `ELEVATOR`, which is a stack-like list representing the people now on board the elevator. Set $\texttt{CALLCAR[OUT]} \leftarrow 1$.

  Now if $\texttt{STATE} = \texttt{NEUTRAL}$, set $\texttt{STATE} \leftarrow \texttt{GOINGUP}$ or `GOINGDOWN` as appropriate, and set the elevator's activity E5 to be executed after 25 units of time. (This is a special feature of the elevator, allowing the doors to close faster than usual if the elevator is in `NEUTRAL` state when the user selects a destination floor. The 25-unit time interval gives step E4 the opportunity to make sure that `D1` is properly set up by the time step E5, the door-closing action, occurs.)

  Now the user waits until being sent to step U6 by step E4 below, when the elevator has reached the desired floor.

- **U6.** [Get out.] Delete this user from the `ELEVATOR` list and from the simulated system. $\blacksquare$

**Coroutine E** (*Elevator*). This coroutine represents the actions of the elevator; step E4 also handles the control of when people get in and out.

- **E1.** [Wait for call.] (At this point the elevator is sitting at floor 2 with the doors closed, waiting for something to happen.) If someone presses a button, the `DECISION` subroutine will take us to step E3 or E6. Meanwhile, wait.

- **E2.** [Change of state?] If $\texttt{STATE} = \texttt{GOINGUP}$ and $\texttt{CALLUP[}j\texttt{]} = \texttt{CALLDOWN[}j\texttt{]} = \texttt{CALLCAR[}j\texttt{]} = 0$ for all $j > \texttt{FLOOR}$, then set $\texttt{STATE} \leftarrow \texttt{NEUTRAL}$ or $\texttt{STATE} \leftarrow$

<!-- [Vol. 1 | Book Page 285 | PDF Page 301] -->

  `GOINGDOWN`, according as $\texttt{CALLCAR[}j\texttt{]} = 0$ for all $j < \texttt{FLOOR}$ or not, and set all `CALL` variables for the current floor to zero. If $\texttt{STATE} = \texttt{GOINGDOWN}$, do similar actions with directions reversed.

- **E3.** [Open door.] Set `D1` and `D2` to any nonzero values. Set elevator activity E9 to start up independently after 300 units of time. (This activity may be canceled in step E6 below before it occurs. If it has already been scheduled and not canceled, we cancel it and reschedule it.) Also set elevator activity E5 to start up independently after 76 units of time. Then wait 20 units of time (to simulate opening of the doors) and go to E4.

- **E4.** [Let people out, in.] If anyone in the `ELEVATOR` list has $\texttt{OUT} = \texttt{FLOOR}$, send the user of this type who has most recently entered immediately to step U6, wait 25 units, and repeat step E4. If no such users exist, but $\texttt{QUEUE[FLOOR]}$ is not empty, send the front person of that queue immediately to step U5 instead of U4, wait 25 units, and repeat step E4. But if $\texttt{QUEUE[FLOOR]}$ is empty, set $\texttt{D1} \leftarrow 0$, make `D3` nonzero, and wait for some other activity to initiate further action. (Step E5 will send us to E6, or step U2 will restart E4.)

- **E5.** [Close door.] If $\texttt{D1} \ne 0$, wait 40 units and repeat this step (the doors flutter a little, but they spring open again, since someone is still getting out or in). Otherwise set $\texttt{D3} \leftarrow 0$ and set the elevator to start at step E6 after 20 units of time. (This simulates closing the doors after people have finished getting in or out; but if a new user enters on this floor while the doors are closing, they will open again as stated in step U2.)

- **E6.** [Prepare to move.] Set $\texttt{CALLCAR[FLOOR]}$ to zero; also set $\texttt{CALLUP[FLOOR]}$ to zero if $\texttt{STATE} \ne \texttt{GOINGDOWN}$, and also set $\texttt{CALLDOWN[FLOOR]}$ to zero if $\texttt{STATE} \ne \texttt{GOINGUP}$. (*Note:* If $\texttt{STATE} = \texttt{GOINGUP}$, the elevator does not clear out `CALLDOWN`, since it assumes that people who are going down will not have entered; but see exercise 6.) Now perform the `DECISION` subroutine.

  If $\texttt{STATE} = \texttt{NEUTRAL}$ even after the `DECISION` subroutine has acted, go to E1. Otherwise, if $\texttt{D2} \ne 0$, cancel the elevator activity E9. Finally, if $\texttt{STATE} = \texttt{GOINGUP}$, wait 15 units of time (for the elevator to build up speed) and go to E7; if $\texttt{STATE} = \texttt{GOINGDOWN}$, wait 15 units and go to E8.

- **E7.** [Go up a floor.] Set $\texttt{FLOOR} \leftarrow \texttt{FLOOR} + 1$ and wait 51 units of time. If now $\texttt{CALLCAR[FLOOR]} = 1$ or $\texttt{CALLUP[FLOOR]} = 1$, or if $((\texttt{FLOOR} = 2 \text{ or } \texttt{CALLDOWN[FLOOR]} = 1) \text{ and } \texttt{CALLUP[}j\texttt{]} = \texttt{CALLDOWN[}j\texttt{]} = \texttt{CALLCAR[}j\texttt{]} = 0 \text{ for all } j > \texttt{FLOOR})$, wait 14 units (for deceleration) and go to E2. Otherwise, repeat this step.

- **E8.** [Go down a floor.] This step is like E7 with directions reversed, and also the times 51 and 14 are changed to 61 and 23, respectively. (It takes the elevator longer to go down than up.)

- **E9.** [Set inaction indicator.] Set $\texttt{D2} \leftarrow 0$ and perform the `DECISION` subroutine. (This independent action is initiated in step E3 but it is almost always canceled in step E6. See exercise 4.) $\blacksquare$

<!-- [Vol. 1 | Book Page 286 | PDF Page 302] -->

**Table 1**
SOME ACTIONS OF THE ELEVATOR SYSTEM

| `TIME` | `STATE` | `FLOOR` | `D1` | `D2` | `D3` | step | action | `TIME` | `STATE` | `FLOOR` | `D1` | `D2` | `D3` | step | action |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0000 | N | 2 | 0 | 0 | 0 | U1 | User 1 arrives at floor 0, destination is 2. | 1083 | D | 1 | X | X | 0 | U6 | User 4 gets out, leaves the system. |
| 0035 | D | 2 | 0 | 0 | 0 | E8 | Elevator moving down | 1108 | D | 1 | X | X | 0 | U6 | User 3 gets out, leaves the system. |
| 0038 | D | 1 | 0 | 0 | 0 | U1 | User 2 arrives at floor 4, destination is 1. | 1133 | D | 1 | X | X | 0 | U6 | User 5 gets out, leaves the system. |
| 0096 | D | 1 | 0 | 0 | 0 | E8 | Elevator moving down | 1139 | D | 1 | X | X | 0 | E5 | Doors flutter. |
| 0136 | D | 0 | 0 | 0 | 0 | U1 | User 3 arrives at floor 2, destination is 1. | 1158 | D | 1 | X | X | 0 | U6 | User 2 gets out, leaves the system. |
| 0141 | D | 0 | 0 | 0 | 0 | U1 | User 4 arrives at floor 2, destination is 1. | 1179 | D | 1 | X | X | 0 | E5 | Doors flutter. |
| 0152 | D | 0 | 0 | 0 | 0 | U4 | User 1 decides to give up, leaves the system. | 1183 | D | 1 | X | X | 0 | U5 | User 7 gets in. |
| 0180 | D | 0 | 0 | 0 | 0 | E2 | Elevator stops. | 1208 | D | 1 | X | X | 0 | U5 | User 8 gets in. |
| 0180 | N | 0 | 0 | X | 0 | E3 | Elevator doors start to open. | 1219 | D | 1 | X | X | 0 | E5 | Doors flutter. |
| 0200 | N | 0 | X | X | 0 | E4 | Doors open, nobody is there. | 1233 | D | 1 | X | X | 0 | U5 | User 9 gets in. |
| 0256 | N | 0 | 0 | X | X | E5 | Elevator doors start to close. | 1259 | D | 1 | 0 | X | X | E5 | Elevator doors start to close. |
| 0291 | U | 0 | 0 | X | 0 | U1 | User 5 arrives at floor 3, destination is 1. | 1294 | D | 1 | 0 | X | 0 | E8 | Elevator moving down |
| 0291 | U | 0 | 0 | X | 0 | E7 | Elevator moving up | 1378 | D | 0 | 0 | X | 0 | E2 | Elevator stops. |
| 0342 | U | 1 | 0 | X | 0 | E7 | Elevator moving up | 1378 | U | 0 | 0 | X | 0 | E3 | Elevator doors start to open. |
| 0364 | U | 2 | 0 | X | 0 | U1 | User 6 arrives at floor 2, destination is 1. | 1398 | U | 0 | X | X | 0 | U6 | User 8 gets out, leaves the system. |
| 0393 | U | 2 | 0 | X | 0 | E7 | Elevator moving up | 1423 | U | 0 | X | X | 0 | U5 | User 10 gets in. |
| 0444 | U | 3 | 0 | X | 0 | E7 | Elevator moving up | 1454 | U | 0 | 0 | X | X | E5 | Elevator doors start to close. |
| 0509 | U | 4 | 0 | X | 0 | E2 | Elevator stops. | 1489 | U | 0 | 0 | X | 0 | E7 | Elevator moving up |
| 0509 | N | 4 | 0 | X | 0 | E3 | Elevator doors start to open. | 1554 | U | 1 | 0 | X | 0 | E2 | Elevator stops. |
| 0529 | N | 4 | X | X | 0 | U5 | User 2 gets in. | 1554 | U | 1 | 0 | X | 0 | E3 | Elevator doors start to open. |
| 0540 | D | 4 | X | X | 0 | U4 | User 6 decides to give up, leaves the system. | 1630 | U | 1 | 0 | X | X | E5 | Elevator doors start to close. |
| 0554 | D | 4 | 0 | X | X | E5 | Elevator doors start to close. | 1665 | U | 1 | 0 | X | 0 | E7 | Elevator moving up |
| 0589 | D | 4 | 0 | X | 0 | E8 | Elevator moving down | $\cdots$ | | | | | | | |
| 0602 | D | 3 | 0 | X | 0 | U1 | User 7 arrives at floor 1, destination is 2. | 4257 | N | 2 | 0 | X | 0 | E1 | Elevator dormant |
| 0673 | D | 3 | 0 | X | 0 | E2 | Elevator stops. | 4384 | N | 2 | 0 | X | 0 | U1 | User 17 arrives at floor 2, destination is 3. |
| 0673 | D | 3 | 0 | X | 0 | E3 | Elevator doors start to open. | 4404 | N | 2 | 0 | X | 0 | E3 | Elevator doors start to open. |
| 0693 | D | 3 | X | X | 0 | U5 | User 5 gets in. | 4424 | N | 2 | X | X | 0 | U5 | User 17 gets in. |
| 0749 | D | 3 | 0 | X | X | E5 | Elevator doors start to close. | 4449 | U | 2 | 0 | X | X | E5 | Elevator doors start to close. |
| 0784 | D | 3 | 0 | X | 0 | E8 | Elevator moving down | 4484 | U | 2 | 0 | X | 0 | E7 | Elevator moving up |
| 0827 | D | 2 | 0 | X | 0 | U1 | User 8 arrives at floor 1, destination is 0. | 4549 | U | 3 | 0 | X | 0 | E2 | Elevator stops. |
| 0868 | D | 2 | 0 | X | 0 | E2 | Elevator stops. | 4549 | N | 3 | 0 | X | 0 | E3 | Elevator doors start to open. |
| 0868 | D | 2 | 0 | X | 0 | E3 | Elevator doors start to open. | 4569 | N | 3 | X | X | 0 | U6 | User 17 gets out, leaves the system. |
| 0876 | D | 2 | X | X | 0 | U1 | User 9 arrives at floor 1, destination is 3. | 4625 | N | 3 | 0 | X | X | E5 | Elevator doors start to close. |
| 0888 | D | 2 | X | X | 0 | U5 | User 3 gets in. | 4660 | D | 3 | 0 | X | 0 | E8 | Elevator moving down |
| 0913 | D | 2 | X | X | 0 | U5 | User 4 gets in. | 4744 | D | 2 | 0 | X | 0 | E2 | Elevator stops. |
| 0944 | D | 2 | 0 | X | X | E5 | Elevator doors start to close. | 4744 | N | 2 | 0 | X | 0 | E3 | Elevator doors start to open. |
| 0979 | D | 2 | 0 | X | 0 | E8 | Elevator moving down | 4764 | N | 2 | X | X | 0 | E4 | Doors open, nobody is there. |
| 1048 | D | 1 | 0 | X | 0 | U1 | User 10 arrives at floor 0, destination is 4. | 4820 | N | 2 | 0 | X | 0 | E5 | Elevator doors start to close. |
| 1063 | D | 1 | 0 | X | 0 | E2 | Elevator stops. | 4840 | N | 2 | 0 | X | 0 | E1 | Elevator dormant |
| 1063 | D | 1 | 0 | X | 0 | E3 | Elevator doors start to open. | $\cdots$ | | | | | | | |

<!-- [Vol. 1 | Book Page 287 | PDF Page 303] -->

**Subroutine D** (`DECISION` *subroutine*). This subroutine is performed at certain critical times, as specified in the coroutines above, when a decision about the elevator's next direction is to be made.

- **D1.** [Decision necessary?] If $\texttt{STATE} \ne \texttt{NEUTRAL}$, exit from this subroutine.
- **D2.** [Should door open?] If the elevator is positioned at E1 and if $\texttt{CALLUP[2]}$, $\texttt{CALLCAR[2]}$, and $\texttt{CALLDOWN[2]}$ are not all zero, cause the elevator to start its activity E3 after 20 units of time, and exit from this subroutine. (If the `DECISION` subroutine is currently being invoked by the independent activity E9, it is possible for the elevator coroutine to be positioned at E1.)
- **D3.** [Any calls?] Find the smallest $j \ne \texttt{FLOOR}$ for which $\texttt{CALLUP[}j\texttt{]}$, $\texttt{CALLCAR[}j\texttt{]}$, or $\texttt{CALLDOWN[}j\texttt{]}$ is nonzero, and go on to step D4. But if no such $j$ exists, then set $j \leftarrow 2$ if the `DECISION` subroutine is currently being invoked by step E6; otherwise exit from this subroutine.
- **D4.** [Set `STATE`.] If $\texttt{FLOOR} > j$, set $\texttt{STATE} \leftarrow \texttt{GOINGDOWN}$; if $\texttt{FLOOR} < j$, set $\texttt{STATE} \leftarrow \texttt{GOINGUP}$.
- **D5.** [Elevator dormant?] If the elevator coroutine is positioned at step E1, and if $j \ne 2$, set the elevator to perform step E6 after 20 units of time. Exit from the subroutine. $\blacksquare$

The elevator system described above is quite complicated by comparison with other algorithms we have seen in this book, but the choice of a real-life system is more typical of a simulation problem than any cooked-up “textbook example” would ever be.

To help understand the system, consider Table 1, which gives part of the history of one simulation. It is perhaps best to start by examining the simple case starting at time 4257: The elevator is sitting idly at floor 2 with its doors shut, when a user arrives (time 4384); let's say the user's name is Don. Two seconds later, the doors open, and Don gets in after two more seconds. By pushing button “3” he starts the elevator moving up; ultimately he gets off at floor 3 and the elevator returns to floor 2.

The first entries in Table 1 show a much more dramatic scenario: A user calls the elevator to floor 0, but loses patience and gives up after 15.2 sec. The elevator stops at floor 0 but finds nobody there; then it heads to floor 4, since there are several calls wanting to go downward; etc.

The programming of this system for a computer (in our case, `MIX`) merits careful study. At any given time during the simulation, we may have many simulated users in the system (in various queues and ready to “give up” at various times), and there is also the possibility of essentially simultaneous execution of steps E4, E5, and E9 if many people are trying to get out as the elevator is trying to close its doors. The passing of simulated time and the handling of “simultaneity” may be programmed by having each entity represented by a node that includes a `NEXTTIME` field (denoting the time when the next action for this entity is to take place) and a `NEXTINST` field (denoting the memory address where this entity is to start executing instructions, analogous to ordinary coroutine

<!-- [Vol. 1 | Book Page 288 | PDF Page 304] -->

![Fig. 12. Some lists used in the elevator simulation program. (List heads appear at the left.)](../../assets/vol1/fig_02_12_elevator_lists.png)

**Fig. 12.** Some lists used in the elevator simulation program. (List heads appear at the left.)

linkage). Each entity waiting for time to pass is placed in a doubly linked list called the `WAIT` list; this “agenda” is sorted on the `NEXTTIME` fields of its nodes, so that the actions may be processed in the correct sequence of simulated times. The program also uses doubly linked lists for the `ELEVATOR` and for the `QUEUE` lists.

Each node representing an activity (whether a user or an elevator action) has the form

$$
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{IN} & \multicolumn{2}{c|}{\texttt{LLINK1}} & \multicolumn{2}{c|}{\texttt{RLINK1}} \\
\hline
\texttt{+} & \multicolumn{5}{c|}{\texttt{NEXTTIME}} \\
\hline
\texttt{+} & \multicolumn{2}{c|}{\texttt{NEXTINST}} & \texttt{0} & \texttt{0} & \texttt{39} \\
\hline
\texttt{+} & \texttt{OUT} & \multicolumn{2}{c|}{\texttt{LLINK2}} & \multicolumn{2}{c|}{\texttt{RLINK2}} \\
\hline
\end{array} \ . \tag{6}
$$

Here `LLINK1` and `RLINK1` are the links for the `WAIT` list; `LLINK2` and `RLINK2` are used as links in the `QUEUE` lists or the `ELEVATOR`. The latter two fields and the `IN` and `OUT` field are relevant when node (6) represents a user, but they are not relevant for nodes that represent elevator actions. The third word of the node is actually a `MIX` “`JMP`” instruction.

Figure 12 shows typical contents of the `WAIT` list, `ELEVATOR` list, and one of the `QUEUE` lists; each node in the `QUEUE` list is simultaneously in the `WAIT` list with $\texttt{NEXTINST} = \text{U4}$, but this has not been indicated in the figure, since the complexity of the linking would obscure the basic idea.

Now let us consider the program itself. It is quite long, although (as with all long programs) it divides into small parts each of which is quite simple in itself.

<!-- [Vol. 1 | Book Page 289 | PDF Page 305] -->

First comes a number of lines of code that just serve to define the initial contents of the tables. There are several points of interest here: We have list heads for the `WAIT` list (lines 010–011), the `QUEUE` lists (lines 026–031), and the `ELEVATOR` list (lines 032–033). Each of them is a node of the form (6), but with unimportant words deleted; the `WAIT` list head contains only the first two words of a node, and the `QUEUE` and `ELEVATOR` list heads require only the last word of a node. We also have four nodes that are always present in the system (lines 012–023): `USER1`, a node that is always positioned at step U1 ready to enter a new user into the system; `ELEV1`, a node that governs the main actions of the elevator at steps E1, E2, E3, E4, E6, E7, and E8; and `ELEV2` and `ELEV3`, nodes that are used for the elevator actions E5 and E9, which take place independently of other elevator actions with respect to simulated time. Each of these four nodes contains only three words, since they never appear in the `QUEUE` or `ELEVATOR` lists. The nodes representing each actual user in the system will appear in a storage pool following the main program.

$$
\begin{array}{rllll}
\textit{001} & \texttt{*} & \multicolumn{3}{l}{\texttt{THE ELEVATOR SIMULATION}} \\
\textit{002} & \texttt{IN} & \texttt{EQU} & \texttt{1:1} & \text{Definition of fields} \\
\textit{003} & \texttt{LLINK1} & \texttt{EQU} & \texttt{2:3} & \quad\text{within nodes} \\
\textit{004} & \texttt{RLINK1} & \texttt{EQU} & \texttt{4:5} & \\
\textit{005} & \texttt{NEXTINST} & \texttt{EQU} & \texttt{0:2} & \\
\textit{006} & \texttt{OUT} & \texttt{EQU} & \texttt{1:1} & \\
\textit{007} & \texttt{LLINK2} & \texttt{EQU} & \texttt{2:3} & \\
\textit{008} & \texttt{RLINK2} & \texttt{EQU} & \texttt{4:5} & \\[6pt]
\textit{009} & \texttt{*} & \multicolumn{3}{l}{\texttt{FIXED-SIZE TABLES AND LIST HEADS}} \\
\textit{010} & \texttt{WAIT} & \texttt{CON} & \texttt{*+2(LLINK1),*+2(RLINK1)} & \text{List head for }\texttt{WAIT}\text{ list} \\
\textit{011} & & \texttt{CON} & \texttt{0} & \quad\texttt{NEXTTIME} = 0\text{ always} \\
\textit{012} & \texttt{USER1} & \texttt{CON} & \texttt{*-2(LLINK1),*-2(RLINK1)} & \text{This node represents action} \\
\textit{013} & & \texttt{CON} & \texttt{0} & \quad\text{U1 and it is initially the} \\
\textit{014} & & \texttt{JMP} & \texttt{U1} & \quad\text{sole entry in the }\texttt{WAIT}\text{ list.} \\
\textit{015} & \texttt{ELEV1} & \texttt{CON} & \texttt{0} & \text{This node represents the} \\
\textit{016} & & \texttt{CON} & \texttt{0} & \quad\text{elevator actions, except} \\
\textit{017} & & \texttt{JMP} & \texttt{E1} & \quad\text{for E5 and E9.} \\
\textit{018} & \texttt{ELEV2} & \texttt{CON} & \texttt{0} & \text{This node represents the} \\
\textit{019} & & \texttt{CON} & \texttt{0} & \quad\text{independent elevator} \\
\textit{020} & & \texttt{JMP} & \texttt{E5} & \quad\text{action at E5.} \\
\textit{021} & \texttt{ELEV3} & \texttt{CON} & \texttt{0} & \text{This node represents the} \\
\textit{022} & & \texttt{CON} & \texttt{0} & \quad\text{independent elevator} \\
\textit{023} & & \texttt{JMP} & \texttt{E9} & \quad\text{action at E9.} \\
\textit{024} & \texttt{AVAIL} & \texttt{CON} & \texttt{0} & \text{Link to available nodes} \\
\textit{025} & \texttt{TIME} & \texttt{CON} & \texttt{0} & \text{Current simulated time} \\
\textit{026} & \texttt{QUEUE} & \texttt{EQU} & \texttt{*-3} & \\
\textit{027} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{List head for }\texttt{QUEUE[0]} \\
\textit{028} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{List head for }\texttt{QUEUE[1]} \\
\textit{029} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{All queues initially} \\
\textit{030} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \quad\text{are empty} \\
\textit{031} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{List head for }\texttt{QUEUE[4]}
\end{array}
$$

<!-- [Vol. 1 | Book Page 290 | PDF Page 306] -->

$$
\begin{array}{rllll}
\textit{032} & \texttt{ELEVATOR} & \texttt{EQU} & \texttt{*-3} & \\
\textit{033} & & \texttt{CON} & \texttt{*-3(LLINK2),*-3(RLINK2)} & \text{List head for }\texttt{ELEVATOR} \\
\textit{034} & & \texttt{CON} & \texttt{0} & \text{“Padding” for }\texttt{CALL}\text{ table} \\
\textit{035} & & \texttt{CON} & \texttt{0} & \quad\text{(see lines 183–186)} \\
\textit{036} & & \texttt{CON} & \texttt{0} & \\
\textit{037} & & \texttt{CON} & \texttt{0} & \\
\textit{038} & \texttt{CALL} & \texttt{CON} & \texttt{0} & \texttt{CALLUP[0]},\ \texttt{CALLCAR[0]},\ \texttt{CALLDOWN[0]} \\
\textit{039} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[1]},\ \texttt{CALLCAR[1]},\ \texttt{CALLDOWN[1]} \\
\textit{040} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[2]},\ \texttt{CALLCAR[2]},\ \texttt{CALLDOWN[2]} \\
\textit{041} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[3]},\ \texttt{CALLCAR[3]},\ \texttt{CALLDOWN[3]} \\
\textit{042} & & \texttt{CON} & \texttt{0} & \texttt{CALLUP[4]},\ \texttt{CALLCAR[4]},\ \texttt{CALLDOWN[4]} \\
\textit{043} & & \texttt{CON} & \texttt{0} & \text{“Padding” for }\texttt{CALL}\text{ table} \\
\textit{044} & & \texttt{CON} & \texttt{0} & \quad\text{(see lines 178–181)} \\
\textit{045} & & \texttt{CON} & \texttt{0} & \\
\textit{046} & & \texttt{CON} & \texttt{0} & \\
\textit{047} & \texttt{D1} & \texttt{CON} & \texttt{0} & \text{Indicates door open, activity} \\
\textit{048} & \texttt{D2} & \texttt{CON} & \texttt{0} & \text{Indicates no prolonged standstill} \\
\textit{049} & \texttt{D3} & \texttt{CON} & \texttt{0} & \text{Indicates door open, inactivity}\quad\blacksquare
\end{array}
$$

The next part of the program coding contains basic subroutines and the main control routines for the simulation process. Subroutines `INSERT` and `DELETE` perform typical manipulations on doubly linked lists; they put the current node into or take it out of a `QUEUE` or `ELEVATOR` list. (In the program, the “current node” `C` is always represented by index register 6.) There are also subroutines for the `WAIT` list: Subroutine `SORTIN` adds the current node to the `WAIT` list, sorting it into the right place based on its `NEXTTIME` field. Subroutine `IMMED` inserts the current node at the front of the `WAIT` list. Subroutine `HOLD` puts the current node into the `WAIT` list, with `NEXTTIME` equal to the current time plus the amount in register A. Subroutine `DELETEW` deletes the current node from the `WAIT` list.

The routine `CYCLE` is the heart of the simulation control: It decides which activity is to act next (namely, the first element of the `WAIT` list, which we know is nonempty), and jumps to it. There are two special entrances to `CYCLE`: `CYCLE1` first sets `NEXTINST` in the current node, and `HOLDC` is the same with an additional call on the `HOLD` subroutine. Thus, the effect of the instruction “`JMP HOLDC`” with amount $t$ in register A is to suspend activity for $t$ units of simulated time and then to return to the following location.

$$
\begin{array}{rllll}
\textit{050} & \texttt{*} & \multicolumn{3}{l}{\texttt{SUBROUTINES AND CONTROL ROUTINE}} \\
\textit{051} & \texttt{INSERT} & \texttt{STJ} & \texttt{9F} & \text{Insert }\texttt{NODE(C)}\text{ to left of }\texttt{NODE(rI1)}\text{:} \\
\textit{052} & & \texttt{LD2} & \texttt{3,1(LLINK2)} & \text{rI2} \leftarrow \texttt{LLINK2(rI1)}. \\
\textit{053} & & \texttt{ST2} & \texttt{3,6(LLINK2)} & \texttt{LLINK2(C)} \leftarrow \text{rI2}. \\
\textit{054} & & \texttt{ST6} & \texttt{3,1(LLINK2)} & \texttt{LLINK2(rI1)} \leftarrow \texttt{C}. \\
\textit{055} & & \texttt{ST6} & \texttt{3,2(RLINK2)} & \texttt{RLINK2(rI2)} \leftarrow \texttt{C}. \\
\textit{056} & & \texttt{ST1} & \texttt{3,6(RLINK2)} & \texttt{RLINK2(C)} \leftarrow \text{rI1}. \\
\textit{057} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit from subroutine.} \\
\textit{058} & \texttt{DELETE} & \texttt{STJ} & \texttt{9F} & \text{Delete }\texttt{NODE(C)}\text{ from its list:} \\
\textit{059} & & \texttt{LD1} & \texttt{3,6(LLINK2)} & \texttt{P} \leftarrow \texttt{LLINK2(C)}. \\
\textit{060} & & \texttt{LD2} & \texttt{3,6(RLINK2)} & \texttt{Q} \leftarrow \texttt{RLINK2(C)}.
\end{array}
$$

<!-- [Vol. 1 | Book Page 291 | PDF Page 307] -->

$$
\begin{array}{rllll}
\textit{061} & & \texttt{ST1} & \texttt{3,2(LLINK2)} & \texttt{LLINK2(Q)} \leftarrow \texttt{P}. \\
\textit{062} & & \texttt{ST2} & \texttt{3,1(RLINK2)} & \texttt{RLINK2(P)} \leftarrow \texttt{Q}. \\
\textit{063} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit from subroutine.} \\
\textit{064} & \texttt{IMMED} & \texttt{STJ} & \texttt{9F} & \text{Insert }\texttt{NODE(C)}\text{ first in }\texttt{WAIT}\text{ list:} \\
\textit{065} & & \texttt{LDA} & \texttt{TIME} & \\
\textit{066} & & \texttt{STA} & \texttt{1,6} & \text{Set }\texttt{NEXTTIME(C)} \leftarrow \texttt{TIME}. \\
\textit{067} & & \texttt{ENT1} & \texttt{WAIT} & \texttt{P} \leftarrow \texttt{LOC(WAIT)}. \\
\textit{068} & & \texttt{JMP} & \texttt{2F} & \text{Insert }\texttt{NODE(C)}\text{ to right of }\texttt{NODE(P)}. \\
\textit{069} & \texttt{HOLD} & \texttt{ADD} & \texttt{TIME} & \text{rA} \leftarrow \texttt{TIME} + \text{rA}. \\
\textit{070} & \texttt{SORTIN} & \texttt{STJ} & \texttt{9F} & \text{Sort }\texttt{NODE(C)}\text{ into }\texttt{WAIT}\text{ list:} \\
\textit{071} & & \texttt{STA} & \texttt{1,6} & \text{Set }\texttt{NEXTTIME(C)} \leftarrow \text{rA}. \\
\textit{072} & & \texttt{ENT1} & \texttt{WAIT} & \texttt{P} \leftarrow \texttt{LOC(WAIT)}. \\
\textit{073} & & \texttt{LD1} & \texttt{0,1(LLINK1)} & \texttt{P} \leftarrow \texttt{LLINK1(P)}. \\
\textit{074} & & \texttt{CMPA} & \texttt{1,1} & \text{Compare }\texttt{NEXTTIME}\text{ fields, right to left.} \\
\textit{075} & & \texttt{JL} & \texttt{*-2} & \text{Repeat until }\texttt{NEXTTIME(C)} \ge \texttt{NEXTTIME(P)}. \\
\textit{076} & \texttt{2H} & \texttt{LD2} & \texttt{0,1(RLINK1)} & \texttt{Q} \leftarrow \texttt{RLINK1(P)}. \\
\textit{077} & & \texttt{ST2} & \texttt{0,6(RLINK1)} & \texttt{RLINK1(C)} \leftarrow \texttt{Q}. \\
\textit{078} & & \texttt{ST1} & \texttt{0,6(LLINK1)} & \texttt{LLINK1(C)} \leftarrow \texttt{P}. \\
\textit{079} & & \texttt{ST6} & \texttt{0,1(RLINK1)} & \texttt{RLINK1(P)} \leftarrow \texttt{C}. \\
\textit{080} & & \texttt{ST6} & \texttt{0,2(LLINK1)} & \texttt{LLINK1(Q)} \leftarrow \texttt{C}. \\
\textit{081} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \text{Exit from subroutine.} \\
\textit{082} & \texttt{DELETEW} & \texttt{STJ} & \texttt{9F} & \text{Delete }\texttt{NODE(C)}\text{ from }\texttt{WAIT}\text{ list:} \\
\textit{083} & & \texttt{LD1} & \texttt{0,6(LLINK1)} & \text{(This is same as lines 058–063} \\
\textit{084} & & \texttt{LD2} & \texttt{0,6(RLINK1)} & \quad\text{except }\texttt{LLINK1}\text{, }\texttt{RLINK1}\text{ are used} \\
\textit{085} & & \texttt{ST1} & \texttt{0,2(LLINK1)} & \quad\text{instead of }\texttt{LLINK2}\text{, }\texttt{RLINK2}\text{.)} \\
\textit{086} & & \texttt{ST2} & \texttt{0,1(RLINK1)} & \\
\textit{087} & \texttt{9H} & \texttt{JMP} & \texttt{*} & \\
\textit{088} & \texttt{CYCLE1} & \texttt{STJ} & \texttt{2,6(NEXTINST)} & \text{Set }\texttt{NEXTINST(C)} \leftarrow \text{rJ}. \\
\textit{089} & & \texttt{JMP} & \texttt{CYCLE} & \\
\textit{090} & \texttt{HOLDC} & \texttt{STJ} & \texttt{2,6(NEXTINST)} & \text{Set }\texttt{NEXTINST(C)} \leftarrow \text{rJ}. \\
\textit{091} & & \texttt{JMP} & \texttt{HOLD} & \text{Insert }\texttt{NODE(C)}\text{ in }\texttt{WAIT}\text{, delay rA.} \\
\textit{092} & \texttt{CYCLE} & \texttt{LD6} & \texttt{WAIT(RLINK1)} & \text{Set current node }\texttt{C} \leftarrow \texttt{RLINK1(LOC(WAIT))}. \\
\textit{093} & & \texttt{LDA} & \texttt{1,6} & \\
\textit{094} & & \texttt{STA} & \texttt{TIME} & \texttt{TIME} \leftarrow \texttt{NEXTTIME(C)}. \\
\textit{095} & & \texttt{JMP} & \texttt{DELETEW} & \text{Remove }\texttt{NODE(C)}\text{ from }\texttt{WAIT}\text{ list.} \\
\textit{096} & & \texttt{JMP} & \texttt{2,6} & \text{Jump to }\texttt{NEXTINST(C)}.\quad\blacksquare
\end{array}
$$

Now comes the program for Coroutine U. At the beginning of step U1, the current node `C` is `USER1` (see lines 012–014 above), and lines 099–100 of the program cause `USER1` to be reinserted into the `WAIT` list so that the next user will be generated after `INTERTIME` units of simulated time. The following lines 101–114 take care of setting up a node for the newly generated user; the `IN` and `OUT` floors are recorded in this node position. The `AVAIL` stack is singly linked in the `RLINK1` field of each node. Note that lines 101–108 perform the action “$\texttt{C} \Leftarrow \texttt{AVAIL}$” using the `POOLMAX` technique, 2.2.3–(7); no test for `OVERFLOW` is necessary here, since the total size of the storage pool (the number of users in the system at any one time) rarely exceeds 10 nodes (40 words). The return of a node to the `AVAIL` stack appears in lines 156–158.

<!-- [Vol. 1 | Book Page 292 | PDF Page 308] -->

Throughout the program, index register 4 equals the variable `FLOOR`, and index register 5 is positive, negative, or zero, depending on whether $\texttt{STATE} = \texttt{GOINGUP}$, `GOINGDOWN`, or `NEUTRAL`. The variables $\texttt{CALLUP[}j\texttt{]}$, $\texttt{CALLCAR[}j\texttt{]}$, and $\texttt{CALLDOWN[}j\texttt{]}$ occupy the respective fields `(1:1)`, `(3:3)`, and `(5:5)` of location $\texttt{CALL} + j$.

$$
\begin{array}{rllll}
\textit{097} & \texttt{*} & \multicolumn{3}{l}{\texttt{COROUTINE U}} \\
\textit{098} & \texttt{U1} & \texttt{JMP} & \texttt{VALUES} & \underline{\text{U1. Enter, prepare for successor.}} \\
\textit{099} & & \texttt{LDA} & \texttt{INTERTIME} & \text{Compute }\texttt{IN}\text{, }\texttt{OUT}\text{, }\texttt{GIVEUPTIME}\text{, }\texttt{INTERTIME}. \\
\textit{100} & & \texttt{JMP} & \texttt{HOLD} & \texttt{INTERTIME}\text{ is computed by }\texttt{VALUES}\text{ subroutine.} \\
\textit{101} & & \texttt{LD6} & \texttt{AVAIL} & \text{Put }\texttt{NODE(C)}\text{ in }\texttt{WAIT}\text{, delay }\texttt{INTERTIME}. \\
\textit{102} & & \texttt{J6P} & \texttt{1F} & \texttt{C} \leftarrow \texttt{AVAIL}. \\
\textit{103} & & \texttt{LD6} & \texttt{POOLMAX} & \text{If }\texttt{AVAIL} \ne \Lambda\text{, jump.} \\
\textit{104} & & \texttt{INC6} & \texttt{4} & \texttt{C} \leftarrow \texttt{POOLMAX} + 4. \\
\textit{105} & & \texttt{ST6} & \texttt{POOLMAX} & \texttt{POOLMAX} \leftarrow \texttt{C}. \\
\textit{106} & & \texttt{JMP} & \texttt{*+3} & \text{Assume that memory overflow won't happen.} \\
\textit{107} & \texttt{1H} & \texttt{LDA} & \texttt{0,6(RLINK1)} & \\
\textit{108} & & \texttt{STA} & \texttt{AVAIL} & \texttt{AVAIL} \leftarrow \texttt{RLINK1(AVAIL)}. \\
\textit{109} & & \texttt{LD1} & \texttt{INFLOOR} & \text{rI1} \leftarrow \texttt{INFLOOR}\text{ (computed by }\texttt{VALUES}\text{ above).} \\
\textit{110} & & \texttt{ST1} & \texttt{0,6(IN)} & \texttt{IN(C)} \leftarrow \text{rI1}. \\
\textit{111} & & \texttt{LD2} & \texttt{OUTFLOOR} & \text{rI2} \leftarrow \texttt{OUTFLOOR}\text{ (computed by }\texttt{VALUES}\text{).} \\
\textit{112} & & \texttt{ST2} & \texttt{3,6(OUT)} & \texttt{OUT(C)} \leftarrow \text{rI2}. \\
\textit{113} & & \texttt{ENTA} & \texttt{39} & \text{Put constant 39 (}\texttt{JMP}\text{ operation code)} \\
\textit{114} & & \texttt{STA} & \texttt{2,6} & \quad\text{into third word of node format (6).} \\
\textit{115} & \texttt{U2} & \texttt{ENTA} & \texttt{0,4} & \underline{\text{U2. Signal and wait.}}\text{ Set rA} \leftarrow \texttt{FLOOR}. \\
\textit{116} & & \texttt{DECA} & \texttt{0,1} & \texttt{FLOOR} - \texttt{IN}. \\
\textit{117} & & \texttt{ST6} & \texttt{TEMP} & \text{Save value of C.} \\
\textit{118} & & \texttt{JANZ} & \texttt{2F} & \text{Jump if }\texttt{FLOOR} \ne \texttt{IN}. \\
\textit{119} & & \texttt{ENT6} & \texttt{ELEV1} & \text{Set }\texttt{C} \leftarrow \texttt{LOC(ELEV1)}. \\
\textit{120} & & \texttt{LDA} & \texttt{2,6(NEXTINST)} & \text{Is elevator positioned at E6?} \\
\textit{121} & & \texttt{DECA} & \texttt{E6} & \\
\textit{122} & & \texttt{JANZ} & \texttt{3F} & \\
\textit{123} & & \texttt{ENTA} & \texttt{E3} & \text{If so, reposition it at E3.} \\
\textit{124} & & \texttt{STA} & \texttt{2,6(NEXTINST)} & \\
\textit{125} & & \texttt{JMP} & \texttt{DELETEW} & \text{Remove it from }\texttt{WAIT}\text{ list} \\
\textit{126} & & \texttt{JMP} & \texttt{4F} & \quad\text{and reinsert it at front of }\texttt{WAIT}. \\
\textit{127} & \texttt{3H} & \texttt{LDA} & \texttt{D3} & \\
\textit{128} & & \texttt{JAZ} & \texttt{2F} & \text{Jump if }\texttt{D3} = 0. \\
\textit{129} & & \texttt{ST6} & \texttt{D1} & \text{Otherwise make }\texttt{D1}\text{ nonzero.} \\
\textit{130} & & \texttt{STZ} & \texttt{D3} & \text{Set }\texttt{D3} \leftarrow 0. \\
\textit{131} & \texttt{4H} & \texttt{JMP} & \texttt{IMMED} & \text{Insert }\texttt{ELEV1}\text{ at front of }\texttt{WAIT}\text{ list.} \\
\textit{132} & & \texttt{JMP} & \texttt{U3} & \text{(rI1 and rI2 have changed.)} \\
\textit{133} & \texttt{2H} & \texttt{DEC2} & \texttt{0,1} & \text{rI2} \leftarrow \texttt{OUT} - \texttt{IN}. \\
\textit{134} & & \texttt{ENTA} & \texttt{1} & \\
\textit{135} & & \texttt{J2P} & \texttt{*+3} & \text{Jump if going up.} \\
\textit{136} & & \texttt{STA} & \texttt{CALL,1(5:5)} & \text{Set }\texttt{CALLDOWN[IN]} \leftarrow 1. \\
\textit{137} & & \texttt{JMP} & \texttt{*+2} & \\
\textit{138} & & \texttt{STA} & \texttt{CALL,1(1:1)} & \text{Set }\texttt{CALLUP[IN]} \leftarrow 1. \\
\textit{139} & & \texttt{LDA} & \texttt{D2} &
\end{array}
$$

<!-- [Vol. 1 | Book Page 293 | PDF Page 309] -->

$$
\begin{array}{rllll}
\textit{140} & & \texttt{JAZ} & \texttt{*+3} & \text{If }\texttt{D2} = 0\text{, call the }\texttt{DECISION}\text{ subroutine.} \\
\textit{141} & & \texttt{LDA} & \texttt{ELEV1+2(NEXTINST)} & \\
\textit{142} & & \texttt{DECA} & \texttt{E1} & \text{If the elevator is at E1, call} \\
\textit{143} & & \texttt{JAZ} & \texttt{DECISION} & \quad\text{the }\texttt{DECISION}\text{ subroutine.} \\
\textit{144} & \texttt{U3} & \texttt{LD6} & \texttt{TEMP} & \underline{\text{U3. Enter queue.}} \\
\textit{145} & & \texttt{LD1} & \texttt{0,6(IN)} & \\
\textit{146} & & \texttt{ENT1} & \texttt{QUEUE,1} & \text{rI1} \leftarrow \texttt{LOC(QUEUE[IN])}. \\
\textit{147} & & \texttt{JMP} & \texttt{INSERT} & \text{Insert }\texttt{NODE(C)}\text{ at right end of }\texttt{QUEUE[IN]}. \\
\textit{148} & \texttt{U4A} & \texttt{LDA} & \texttt{GIVEUPTIME} & \\
\textit{149} & & \texttt{JMP} & \texttt{HOLDC} & \text{Wait }\texttt{GIVEUPTIME}\text{ units.} \\
\textit{150} & \texttt{U4} & \texttt{LDA} & \texttt{0,6(IN)} & \underline{\text{U4. Give up.}} \\
\textit{151} & & \texttt{DECA} & \texttt{0,4} & \texttt{IN(C)} - \texttt{FLOOR}. \\
\textit{152} & & \texttt{JANZ} & \texttt{*+3} & \\
\textit{153} & & \texttt{LDA} & \texttt{D1} & \texttt{FLOOR} = \texttt{IN(C)}. \\
\textit{154} & & \texttt{JANZ} & \texttt{U4A} & \text{See exercise 7.} \\
\textit{155} & \texttt{U6} & \texttt{JMP} & \texttt{DELETE} & \underline{\text{U6. Get out.}}\ \texttt{NODE(C)}\text{ is deleted} \\
\textit{156} & & \texttt{LDA} & \texttt{AVAIL} & \quad\text{from }\texttt{QUEUE}\text{ or }\texttt{ELEVATOR}. \\
\textit{157} & & \texttt{STA} & \texttt{0,6(RLINK1)} & \texttt{AVAIL} \Leftarrow \texttt{C}. \\
\textit{158} & & \texttt{ST6} & \texttt{AVAIL} & \\
\textit{159} & & \texttt{JMP} & \texttt{CYCLE} & \text{Continue simulation.} \\
\textit{160} & \texttt{U5} & \texttt{JMP} & \texttt{DELETE} & \underline{\text{U5. Get in.}}\ \texttt{NODE(C)}\text{ is deleted} \\
\textit{161} & & \texttt{ENT1} & \texttt{ELEVATOR} & \quad\text{from }\texttt{QUEUE}. \\
\textit{162} & & \texttt{JMP} & \texttt{INSERT} & \text{Insert it at right of }\texttt{ELEVATOR}. \\
\textit{163} & & \texttt{ENTA} & \texttt{1} & \\
\textit{164} & & \texttt{LD2} & \texttt{3,6(OUT)} & \\
\textit{165} & & \texttt{STA} & \texttt{CALL,2(3:3)} & \text{Set }\texttt{CALLCAR[OUT(C)]} \leftarrow 1. \\
\textit{166} & & \texttt{J5NZ} & \texttt{CYCLE} & \text{Jump if }\texttt{STATE} \ne \texttt{NEUTRAL}. \\
\textit{167} & & \texttt{DEC2} & \texttt{0,4} & \text{rI2} \leftarrow \texttt{OUT(C)} - \texttt{FLOOR}. \\
\textit{168} & & \texttt{ENT5} & \texttt{0,2} & \text{Set }\texttt{STATE}\text{ to proper direction.} \\
\textit{169} & & \texttt{ENT6} & \texttt{ELEV2} & \text{Set }\texttt{C} \leftarrow \texttt{LOC(ELEV2)}. \\
\textit{170} & & \texttt{JMP} & \texttt{DELETEW} & \text{Remove E5 action from }\texttt{WAIT}\text{ list.} \\
\textit{171} & & \texttt{ENTA} & \texttt{25} & \\
\textit{172} & & \texttt{JMP} & \texttt{E5A} & \text{Restart E5 action 25 units from now.}\quad\blacksquare
\end{array}
$$

The program for coroutine E is a rather straightforward rendition of the semiformal description given earlier. Perhaps the most interesting portion is the preparation for the elevator's independent actions in step E3, and the searching of the `ELEVATOR` and `QUEUE` lists in step E4.

$$
\begin{array}{rllll}
\textit{173} & \texttt{*} & \multicolumn{3}{l}{\texttt{COROUTINE E}} \\
\textit{174} & \texttt{E1A} & \texttt{JMP} & \texttt{CYCLE1} & \text{Set }\texttt{NEXTINST} \leftarrow \text{E1, go to }\texttt{CYCLE}. \\
\textit{175} & \texttt{E1} & \texttt{EQU} & \texttt{*} & \underline{\text{E1. Wait for call.}}\text{ (no action)} \\
\textit{176} & \texttt{E2A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{177} & \texttt{E2} & \texttt{J5N} & \texttt{1F} & \underline{\text{E2. Change of state?}} \\
\textit{178} & & \texttt{LDA} & \texttt{CALL+1,4} & \text{State is }\texttt{GOINGUP}. \\
\textit{179} & & \texttt{ADD} & \texttt{CALL+2,4} & \\
\textit{180} & & \texttt{ADD} & \texttt{CALL+3,4} & \\
\textit{181} & & \texttt{ADD} & \texttt{CALL+4,4} & \\
\textit{182} & & \texttt{JAP} & \texttt{E3} & \text{Are there calls for higher floors?}
\end{array}
$$

<!-- [Vol. 1 | Book Page 294 | PDF Page 310] -->

$$
\begin{array}{rllll}
\textit{183} & & \texttt{LDA} & \texttt{CALL-1,4(3:3)} & \text{If not, have passengers in the} \\
\textit{184} & & \texttt{ADD} & \texttt{CALL-2,4(3:3)} & \quad\text{elevator called for lower floors?} \\
\textit{185} & & \texttt{ADD} & \texttt{CALL-3,4(3:3)} & \\
\textit{186} & & \texttt{ADD} & \texttt{CALL-4,4(3:3)} & \\
\textit{187} & & \texttt{JMP} & \texttt{2F} & \\
\textit{188} & \texttt{1H} & \texttt{LDA} & \texttt{CALL-1,4} & \text{State is }\texttt{GOINGDOWN}. \\
\textit{189} & & \texttt{ADD} & \texttt{CALL-2,4} & \text{Actions are like lines 178–186.} \\
\vdots & & & & \\
\textit{196} & & \texttt{ADD} & \texttt{CALL+4,4(3:3)} & \\
\textit{197} & \texttt{2H} & \texttt{ENN5} & \texttt{0,5} & \text{Reverse direction of }\texttt{STATE}. \\
\textit{198} & & \texttt{STZ} & \texttt{CALL,4} & \text{Set }\texttt{CALL}\text{ variables to zero.} \\
\textit{199} & & \texttt{JANZ} & \texttt{E3} & \text{Jump if called to the opposite direction;} \\
\textit{200} & & \texttt{ENT5} & \texttt{0} & \quad\text{otherwise set }\texttt{STATE} \leftarrow \texttt{NEUTRAL}. \\
\textit{201} & \texttt{E3} & \texttt{ENT6} & \texttt{ELEV3} & \underline{\text{E3. Open door.}} \\
\textit{202} & & \texttt{LDA} & \texttt{0,6} & \text{If activity E9 is already scheduled,} \\
\textit{203} & & \texttt{JANZ} & \texttt{DELETEW} & \quad\text{remove it from the }\texttt{WAIT}\text{ list.} \\
\textit{204} & & \texttt{ENTA} & \texttt{300} & \\
\textit{205} & & \texttt{JMP} & \texttt{HOLD} & \text{Schedule activity E9 after 300 units.} \\
\textit{206} & & \texttt{ENT6} & \texttt{ELEV2} & \\
\textit{207} & & \texttt{ENTA} & \texttt{76} & \\
\textit{208} & & \texttt{JMP} & \texttt{HOLD} & \text{Schedule activity E5 after 76 units.} \\
\textit{209} & & \texttt{ST6} & \texttt{D2} & \text{Set }\texttt{D2}\text{ nonzero.} \\
\textit{210} & & \texttt{ST6} & \texttt{D1} & \text{Set }\texttt{D1}\text{ nonzero.} \\
\textit{211} & & \texttt{ENTA} & \texttt{20} & \\
\textit{212} & \texttt{E4A} & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{213} & & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{214} & \texttt{E4} & \texttt{ENTA} & \texttt{0,4} & \underline{\text{E4. Let people out, in.}} \\
\textit{215} & & \texttt{SLA} & \texttt{4} & \text{Set }\texttt{OUT}\text{ field of rA to }\texttt{FLOOR}. \\
\textit{216} & & \texttt{ENT6} & \texttt{ELEVATOR} & \texttt{C} \leftarrow \texttt{LOC(ELEVATOR)}. \\
\textit{217} & \texttt{1H} & \texttt{LD6} & \texttt{3,6(LLINK2)} & \texttt{C} \leftarrow \texttt{LLINK2(C)}. \\
\textit{218} & & \texttt{CMP6} & \texttt{=ELEVATOR=} & \text{Search }\texttt{ELEVATOR}\text{ list, right to left.} \\
\textit{219} & & \texttt{JE} & \texttt{1F} & \text{If }\texttt{C} = \texttt{LOC(ELEVATOR)}\text{, search is complete.} \\
\textit{220} & & \texttt{CMPA} & \texttt{3,6(OUT)} & \text{Compare }\texttt{OUT(C)}\text{ with }\texttt{FLOOR}. \\
\textit{221} & & \texttt{JNE} & \texttt{1B} & \text{If not equal, continue searching;} \\
\textit{222} & & \texttt{ENTA} & \texttt{U6} & \quad\text{otherwise prepare to send user to U6.} \\
\textit{223} & & \texttt{JMP} & \texttt{2F} & \\
\textit{224} & \texttt{1H} & \texttt{LD6} & \texttt{QUEUE+3,4(RLINK2)} & \text{Set }\texttt{C} \leftarrow \texttt{RLINK2(LOC(QUEUE[FLOOR]))}. \\
\textit{225} & & \texttt{CMP6} & \texttt{3,6(RLINK2)} & \text{Is }\texttt{C} = \texttt{RLINK2(C)}\text{?} \\
\textit{226} & & \texttt{JE} & \texttt{1F} & \text{If so, the queue is empty.} \\
\textit{227} & & \texttt{JMP} & \texttt{DELETEW} & \text{If not, cancel action U4 for this user.} \\
\textit{228} & & \texttt{ENTA} & \texttt{U5} & \text{Prepare to replace U4 by U5.} \\
\textit{229} & \texttt{2H} & \texttt{STA} & \texttt{2,6(NEXTINST)} & \text{Set }\texttt{NEXTINST(C)}. \\
\textit{230} & & \texttt{JMP} & \texttt{IMMED} & \text{Put user at the front of the }\texttt{WAIT}\text{ list.} \\
\textit{231} & & \texttt{ENTA} & \texttt{25} & \\
\textit{232} & & \texttt{JMP} & \texttt{E4A} & \text{Wait 25 units and repeat E4.} \\
\textit{233} & \texttt{1H} & \texttt{STZ} & \texttt{D1} & \text{Set }\texttt{D1} \leftarrow 0. \\
\textit{234} & & \texttt{ST6} & \texttt{D3} & \text{Set }\texttt{D3}\text{ nonzero.} \\
\textit{235} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to simulate other events.}
\end{array}
$$

<!-- [Vol. 1 | Book Page 295 | PDF Page 311] -->

$$
\begin{array}{rllll}
\textit{236} & \texttt{E5A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{237} & \texttt{E5} & \texttt{LDA} & \texttt{D1} & \underline{\text{E5. Close door.}} \\
\textit{238} & & \texttt{JAZ} & \texttt{*+3} & \text{Is }\texttt{D1} = 0\text{?} \\
\textit{239} & & \texttt{ENTA} & \texttt{40} & \text{If not, people are still getting in or out.} \\
\textit{240} & & \texttt{JMP} & \texttt{E5A} & \text{Wait 40 units, repeat E5.} \\
\textit{241} & & \texttt{STZ} & \texttt{D3} & \text{If }\texttt{D1} = 0\text{, set }\texttt{D3} \leftarrow 0. \\
\textit{242} & & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{243} & & \texttt{ENTA} & \texttt{20} & \\
\textit{244} & & \texttt{JMP} & \texttt{HOLDC} & \text{Wait 20 units, then go to E6.} \\
\textit{245} & \texttt{E6} & \texttt{J5N} & \texttt{*+2} & \underline{\text{E6. Prepare to move.}} \\
\textit{246} & & \texttt{STZ} & \texttt{CALL,4(1:3)} & \text{If }\texttt{STATE} \ne \texttt{GOINGDOWN}\text{, }\texttt{CALLUP}\text{ and }\texttt{CALLCAR} \\
\textit{247} & & \texttt{J5P} & \texttt{*+2} & \quad\text{on this floor are reset.} \\
\textit{248} & & \texttt{STZ} & \texttt{CALL,4(3:5)} & \text{If }\ne \texttt{GOINGUP}\text{, reset }\texttt{CALLCAR}\text{ and }\texttt{CALLDOWN}. \\
\textit{249} & & \texttt{J5Z} & \texttt{DECISION} & \text{Perform }\texttt{DECISION}\text{ subroutine.} \\
\textit{250} & \texttt{E6B} & \texttt{J5Z} & \texttt{E1A} & \text{If }\texttt{STATE} = \texttt{NEUTRAL}\text{, go to E1 and wait.} \\
\textit{251} & & \texttt{LDA} & \texttt{D2} & \\
\textit{252} & & \texttt{JAZ} & \texttt{*+4} & \\
\textit{253} & & \texttt{ENT6} & \texttt{ELEV3} & \text{Otherwise, if }\texttt{D2} \ne 0\text{,} \\
\textit{254} & & \texttt{JMP} & \texttt{DELETEW} & \quad\text{cancel activity E9} \\
\textit{255} & & \texttt{STZ} & \texttt{ELEV3} & \quad\text{(see line 202).} \\
\textit{256} & & \texttt{ENT6} & \texttt{ELEV1} & \\
\textit{257} & & \texttt{ENTA} & \texttt{15} & \text{Wait 15 units of time.} \\
\textit{258} & & \texttt{J5N} & \texttt{E8A} & \text{If }\texttt{STATE} = \texttt{GOINGDOWN}\text{, go to E8.} \\
\textit{259} & \texttt{E7A} & \texttt{JMP} & \texttt{HOLDC} & \\
\textit{260} & \texttt{E7} & \texttt{INC4} & \texttt{1} & \underline{\text{E7. Go up a floor.}} \\
\textit{261} & & \texttt{ENTA} & \texttt{51} & \\
\textit{262} & & \texttt{JMP} & \texttt{HOLDC} & \text{Wait 51 units.} \\
\textit{263} & & \texttt{LDA} & \texttt{CALL,4(1:3)} & \text{Is }\texttt{CALLCAR[FLOOR]}\text{ or }\texttt{CALLUP[FLOOR]} \ne 0\text{?} \\
\textit{264} & & \texttt{JAP} & \texttt{1F} & \\
\textit{265} & & \texttt{ENT1} & \texttt{-2,4} & \text{If not,} \\
\textit{266} & & \texttt{J1Z} & \texttt{2F} & \quad\text{is }\texttt{FLOOR} = 2\text{?} \\
\textit{267} & & \texttt{LDA} & \texttt{CALL,4(5:5)} & \text{If not, is }\texttt{CALLDOWN[FLOOR]} \ne 0\text{?} \\
\textit{268} & & \texttt{JAZ} & \texttt{E7} & \text{If not, repeat step E7.} \\
\textit{269} & \texttt{2H} & \texttt{LDA} & \texttt{CALL+1,4} & \\
\textit{270} & & \texttt{ADD} & \texttt{CALL+2,4} & \\
\textit{271} & & \texttt{ADD} & \texttt{CALL+3,4} & \\
\textit{272} & & \texttt{ADD} & \texttt{CALL+4,4} & \\
\textit{273} & & \texttt{JANZ} & \texttt{E7} & \text{Are there calls for higher floors?} \\
\textit{274} & \texttt{1H} & \texttt{ENTA} & \texttt{14} & \text{It is time to stop the elevator.} \\
\textit{275} & & \texttt{JMP} & \texttt{E2A} & \text{Wait 14 units and go to E2.} \\
\textit{276} & \texttt{E8A} & \texttt{JMP} & \texttt{HOLDC} & \\
\vdots & & & & \text{(See exercise 8.)} \\
\textit{292} & & \texttt{JMP} & \texttt{E2A} & \\
\textit{293} & \texttt{E9} & \texttt{STZ} & \texttt{0,6} & \underline{\text{E9. Set inaction indicator.}}\text{ (See line 202.)} \\
\textit{294} & & \texttt{STZ} & \texttt{D2} & \texttt{D2} \leftarrow 0. \\
\textit{295} & & \texttt{JMP} & \texttt{DECISION} & \text{Perform }\texttt{DECISION}\text{ subroutine.} \\
\textit{296} & & \texttt{JMP} & \texttt{CYCLE} & \text{Return to simulation of other events.}\quad\blacksquare
\end{array}
$$

<!-- [Vol. 1 | Book Page 296 | PDF Page 312] -->

We will not consider here the `DECISION` subroutine (see exercise 9), nor the `VALUES` subroutine that is used to specify the demands on the elevator. At the very end of the program comes the code

$$
\begin{array}{llll}
\texttt{BEGIN} & \texttt{ENT4} & \texttt{2} & \text{Start with }\texttt{FLOOR} = 2 \\
& \texttt{ENT5} & \texttt{0} & \quad\text{and }\texttt{STATE} = \texttt{NEUTRAL}. \\
& \texttt{JMP} & \texttt{CYCLE} & \text{Begin simulation.} \\
\texttt{POOLMAX} & \texttt{CON} & \texttt{POOL} & \\
\texttt{POOL} & \texttt{END} & \texttt{BEGIN} & \text{Storage pool follows literals, temp storage.}\quad\blacksquare
\end{array}
$$

The program above does a fine job of simulating the elevator system, as it goes through its paces. But it would be useless to run this program, since there is no output! Actually, the author added a `PRINT` subroutine that was called at most of the critical steps in the program above, and this was used to prepare Table 1; the details have been omitted, since they are very straightforward but they only clutter up the code.

Several programming languages have been devised that make it quite easy to specify the actions in a discrete simulation, and to use a compiler to translate these specifications into machine language. Assembly language was used in this section, of course, since we are concerned here with the basic techniques of linked list manipulation, and we want to see the details of how discrete simulations can actually be performed by a computer that has a one-track mind. The technique of using a `WAIT` list or agenda to control the sequencing of coroutines, as we have done in this section, is called *quasi-parallel processing*.

It is quite difficult to give a precise analysis of the running time of such a long program, because of the complex interactions involved; but large programs often spend most of their time in comparatively short routines doing comparatively simple things. Therefore we can usually get a good indication of the overall efficiency by using a special trace routine called a *profiler*, which executes the program and records how often each instruction is performed. This identifies the “bottlenecks,” the places that should be given special attention. [See exercise 1.4.3.2–7. See also *Software Practice & Experience* **1** (1971), 105–133, for examples of such studies on randomly selected FORTRAN programs found in wastebaskets at the Stanford Computer Center.] The author made such an experiment with the elevator program above, running it for 10000 units of simulated elevator time; 26 users entered the simulated system. The instructions in the `SORTIN` loop, lines 073–075, were executed by far the most often, 1432 times, while the `SORTIN` subroutine itself was called 437 times. The `CYCLE` routine was performed 407 times; so we could gain a little speed by not calling the `DELETEW` subroutine at line 095: The four lines of that subroutine could be written out in full (to save $4u$ each time `CYCLE` is used). The profiler also showed that the `DECISION` subroutine was called only 32 times and the loop in E4 (lines 216–218) was executed only 142 times.

It is hoped that some reader will learn as much about simulation from the example above as the author learned about elevators while the example was being prepared.

<!-- [Vol. 1 | Book Page 297 | PDF Page 313] -->

### EXERCISES

**1.** $[21]$ Give specifications for the insertion and deletion of information at the left end of a doubly linked list represented as in (1). (With the dual operations at the right end, which are obtained by symmetry, we therefore have all the actions of a general deque.)

► **2.** $[22]$ Explain why a list that is singly linked cannot allow efficient operation as a general deque; the deletion of items can be done efficiently at only one end of a singly linked list.

► **3.** $[22]$ The elevator system described in the text uses three call variables, `CALLUP`, `CALLCAR`, and `CALLDOWN`, for each floor, representing buttons that have been pushed by the users in the system. It is conceivable that the elevator actually needs only one or two binary variables for the call buttons on each floor, instead of three. Explain how an experimenter could push buttons in a certain sequence with this elevator system to *prove* that there are three independent binary variables for each floor (except the top and bottom floors).

**4.** $[24]$ Activity E9 in the elevator coroutine is usually canceled by step E6; and even when it hasn't been canceled, it doesn't do very much. Explain under what circumstances the elevator would behave differently if activity E9 were deleted from the system. Would it, for example, sometimes visit floors in a different order?

**5.** $[20]$ In Table 1, user 10 arrived on floor 0 at time 1048. Show that if user 10 had arrived on floor 2 instead of floor 0, the elevator would have gone *up* after receiving its passengers on floor 1, instead of down, in spite of the fact that user 8 wants to go down to floor 0.

**6.** $[23]$ During the time period 1183–1233 in Table 1, users 7, 8, and 9 all get in the elevator on floor 1; then the elevator goes down to floor 0 and only user 8 gets out. Now the elevator stops again on floor 1, presumably to pick up users 7 and 9 who are already aboard; nobody is actually on floor 1 waiting to get in. (This situation occurs not infrequently at Caltech; if you get on the elevator going the wrong way, you must wait for an extra stop as you go by your original floor again.) In many elevator systems, users 7 and 9 would not have boarded the elevator at time 1183, since lights outside the elevator would show that it was going down, not up; those users would have waited until the elevator came back up and stopped for them. On the system described, there are no such lights and it is impossible to tell which way the elevator is going to go until you are in it; hence Table 1 reflects the actual situation.

What changes should be made to coroutines U and E if we were to simulate the same elevator system, but with indicator lights, so that people do not get on the elevator when its state is contrary to their desired direction?

**7.** $[25]$ Although bugs in programs are often embarrassing to a programmer, if we are to learn from our mistakes we should record them and tell other people about them instead of forgetting them. The following error (among others) was made by the author when he first wrote the program in this section: Line 154 said “`JANZ CYCLE`” instead of “`JANZ U4A`”. The reasoning was that if indeed the elevator had arrived at this user's floor, there was no need to perform the “give up” activity U4 any more, so we could simply go to `CYCLE` and continue simulating other activities. What was the error?

**8.** $[21]$ Write the code for step E8, lines 277–292, which has been omitted from the program in the text.

<!-- [Vol. 1 | Book Page 298 | PDF Page 314] -->

**9.** $[23]$ Write the code for the `DECISION` subroutine, which has been omitted from the program in the text.

**10.** $[40]$ It is perhaps significant to note that although the author had used the elevator system for years and thought he knew it well, it wasn't until he attempted to write this section that he realized there were quite a few facts about the elevator's system of choosing directions that he did not know. He went back to experiment with the elevator six separate times, each time believing he had finally achieved a complete understanding of its *modus operandi*. (Now he is reluctant to ride it for fear that some new facet of its operation will appear, contradicting the algorithms given.) We often fail to realize how little we know about a thing until we attempt to simulate it on a computer.

Try to specify the actions of some elevator you are familiar with. Check the algorithm by experiments with the elevator itself (looking at its circuitry is not fair!); then design a discrete simulator for the system and run it on a computer.

► **11.** $[21]$ (*A sparse-update memory.*) The following problem often arises in *synchronous* simulations: The system has $n$ variables $\texttt{V[1]}, \dots, \texttt{V[}n\texttt{]}$, and at every simulated step new values for some of them are calculated from the old values. These calculations are assumed done “simultaneously” in the sense that the variables do not change to their new values until after all assignments have been made. Thus, the two statements

$$
\texttt{V[1]} \leftarrow \texttt{V[2]} \qquad \text{and} \qquad \texttt{V[2]} \leftarrow \texttt{V[1]}
$$

appearing at the same simulated time would interchange the values of $\texttt{V[1]}$ and $\texttt{V[2]}$; this is quite different from what would happen in a sequential calculation.

The desired action can of course be simulated by keeping an additional table $\texttt{NEWV[1]}, \dots, \texttt{NEWV[}n\texttt{]}$. Before each simulated step, we could set $\texttt{NEWV[}k\texttt{]} \leftarrow \texttt{V[}k\texttt{]}$ for $1 \le k \le n$, then record all changes of $\texttt{V[}k\texttt{]}$ in $\texttt{NEWV[}k\texttt{]}$, and finally, after the step we could set $\texttt{V[}k\texttt{]} \leftarrow \texttt{NEWV[}k\texttt{]}$, $1 \le k \le n$. But this “brute force” approach is not completely satisfactory, for the following reasons: (1) Often $n$ is very large, but the number of variables changed per step is rather small. (2) The variables are often not arranged in a nice table $\texttt{V[1]}, \dots, \texttt{V[}n\texttt{]}$, but are scattered throughout memory in a rather chaotic fashion. (3) This method does not detect the situation (usually an error in the model) when one variable is given two values in the same simulated step.

Assuming that the number of variables changed per step is rather small, design an efficient algorithm that simulates the desired actions, using two auxiliary tables $\texttt{NEWV[}k\texttt{]}$ and $\texttt{LINK[}k\texttt{]}$, $1 \le k \le n$. If possible, your algorithm should give an error stop if the same variable is being given two different values on the same step.

► **12.** $[22]$ Why is it a good idea to use doubly linked lists instead of singly linked or sequential lists in the simulation program of this section?
