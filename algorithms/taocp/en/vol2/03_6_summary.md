<!-- [Vol. 2 | Book Page 184 | PDF Page 196] -->

## 3.6. SUMMARY

WE HAVE COVERED a fairly large number of topics in this chapter: How to generate random numbers, how to test them, how to modify them in applications, and how to derive theoretical facts about them. Perhaps the main question in many readers' minds will be, "What is the result of all this theory? What is a simple, virtuous generator that I can use in my programs in order to have a reliable source of random numbers?"

The detailed investigations in this chapter suggest that the following procedure gives the simplest random number generator for the machine language of most computers: At the beginning of the program, set an integer variable $X$ to some value $X_0$. This variable $X$ is to be used only for the purpose of random number generation. Whenever a new random number is required by the program, set

$$X \leftarrow (aX + c) \bmod m \tag{1}$$

and use the new value of $X$ as the random value. It is necessary to choose $X_0$, $a$, $c$, and $m$ properly, and to use the random numbers wisely, according to the following principles:

- **i)** The "seed" number $X_0$ may be chosen arbitrarily. If the program is run several times and a different source of random numbers is desired each time, set $X_0$ to the last value attained by $X$ on the preceding run; or (if more convenient) set $X_0$ to the current date and time. If the program may need to be rerun later with the *same* random numbers (for example, when debugging), be sure to print out $X_0$ if it isn't otherwise known.
- **ii)** The number $m$ should be large, say at least $2^{30}$. It may conveniently be taken as the computer's word size, since this makes the computation of $(aX + c) \bmod m$ quite efficient. Section 3.2.1.1 discusses the choice of $m$ in more detail. The computation of $(aX + c) \bmod m$ must be done *exactly*, with no roundoff error.
- **iii)** If $m$ is a power of 2 (that is, if a binary computer is being used), pick $a$ so that $a \bmod 8 = 5$. If $m$ is a power of 10 (that is, if a decimal computer is being used), choose $a$ so that $a \bmod 200 = 21$. This choice of $a$ together with the choice of $c$ given below ensures that the random number generator will produce all $m$ different possible values of $X$ before it starts to repeat (see Section 3.2.1.2) and ensures high "potency" (see Section 3.2.1.3).
- **iv)** The multiplier $a$ should preferably be chosen between $.01m$ and $.99m$, and its binary or decimal digits should *not* have a simple, regular pattern. By choosing some haphazard constant like $a = 3141592621$ (which satisfies both of the conditions in (iii)), one almost always obtains a reasonably good multiplier. Further testing should of course be done if the random number generator is to be used extensively; for example, there should be no large quotients when Euclid's algorithm is used to find the gcd of $a$ and $m$ (see Section 3.3.3). The multiplier should pass the spectral test (Section 3.3.4)

<!-- [Vol. 2 | Book Page 185 | PDF Page 197] -->

  and several tests of Section 3.3.2, before it is considered to have a truly clean bill of health.
- **v)** The value of $c$ is immaterial when $a$ is a good multiplier, except that $c$ must have no factor in common with $m$ when $m$ is the computer's word size. Thus we may choose $c = 1$ or $c = a$. Many people have used $c = 0$ together with $m = 2^e$, but they are sacrificing two bits of accuracy and half of the seed values just to save a few nanoseconds of running time (see exercise 3.2.1.2–9).
- **vi)** The least significant (right-hand) digits of $X$ are not very random, so decisions based on the number $X$ should always be influenced primarily by the most significant digits. It is generally best to think of $X$ as a random fraction $X/m$ between 0 and 1, that is, to visualize $X$ with a radix point at its left, rather than to regard $X$ as a random integer between 0 and $m - 1$. To compute a random integer between 0 and $k - 1$, one should multiply by $k$ and truncate the result. (Don't divide by $k$; see exercise 3.4.1–3.)
- **vii)** An important limitation on the randomness of sequence (1) is discussed in Section 3.3.4, where it is shown that the "accuracy" in $t$ dimensions will be only about one part in $\sqrt[t]{m}$. Monte Carlo applications requiring higher resolution can improve the randomness by employing techniques discussed in Section 3.2.2.
- **viii)** At most about $m/1000$ numbers should be generated; otherwise the future will behave more and more like the past. If $m = 2^{32}$, this means that a new scheme (for example, a new multiplier $a$) should be adopted after every few million random numbers are consumed.

The comments above apply primarily to machine-language coding. Some of the ideas work fine also in higher-level languages for programming; for example, (1) becomes just `X=a*X+c` in the C language, if `X` is of type `unsigned long` and if $m$ is the modulus of `unsigned long` arithmetic (usually $2^{32}$ or $2^{64}$). But C gives us no good way to regard `X` as a fraction, as required in (vi) above, unless we convert to double-precision floating point numbers.

Another variant of (1) is therefore often used in languages like C: We choose $m$ to be a prime number near the largest easily computed integer, and we let $a$ be a primitive root of $m$; the appropriate increment $c$ for this case is zero. Then (1) can be implemented entirely with simple arithmetic on numbers that remain between $-m$ and $+m$, using the technique of exercise 3.2.1.1–9. For example, when $a = 48271$ and $m = 2^{31} - 1$ (see line 20 of Table 3.3.4–1), we can compute $X \leftarrow aX \bmod m$ with the C code

```c
#define MM 2147483647                  /* a Mersenne prime */
#define AA 48271  /* this does well in the spectral test */
#define QQ 44488  /* (long)(MM/AA) */
#define RR 3399   /* MM % AA; it is important that RR<QQ */
X=AA*(X%QQ)-RR*(long)(X/QQ);
if (X<0) X+=MM;
```

<!-- [Vol. 2 | Book Page 186 | PDF Page 198] -->

here `X` is type `long`, and `X` should be initialized to a nonzero seed value less than `MM`. Since `MM` is prime, the least-significant bits of `X` are just as random as the most-significant bits, so the precautions of (vi) no longer need to be taken.

If you need millions and millions of random numbers, you can combine that routine with another, as in Eq. 3.3.4–(38), by writing some additional code:

```c
#define MMM 2147483399             /* a non-Mersenne prime */
#define AAA 40692     /* another spectral success story */
#define QQQ 52774     /* (long)(MMM/AAA) */
#define RRR 3791      /* MMM % AAA; again less than QQQ */
Y=AAA*(Y%QQQ)-RRR*(long)(Y/QQQ);
if (Y<0) Y+=MMM;
Z=X-Y; if (Z<=0) Z+=MM;
```

Like `X`, the variable `Y` needs to be initially nonzero. This code deviates slightly from 3.3.4–(38) so that the output, `Z`, is never zero; `Z` always lies strictly between 0 and $2^{31}$. The period length of the `Z` sequence is about 74 quadrillion, and its numbers now have about twice as many bits of accuracy as the `X` numbers do.

This method is portable and fairly simple, but not very fast. An alternative scheme based on lagged Fibonacci sequences with subtraction (exercise 3.2.2–23) is even more attractive, because it not only allows easy portability between computers, it is considerably faster, and it delivers random numbers of better quality because the $t$-dimensional accuracy is probably good for $t \le 100$. Here is a C subroutine *ran_array*(`long` *aa*`[]`, `int` $n$) that generates $n$ new random numbers and places them into a given array *aa*, using the recurrence

$$X_j = (X_{j-100} - X_{j-37}) \bmod 2^{30}. \tag{2}$$

This recurrence is particularly well suited to modern computers. The value of $n$ must be at least 100; larger values like 1000 are recommended.

```c
#define KK 100                                  /* the long lag */
#define LL  37                                 /* the short lag */
#define MM (1L<<30)                              /* the modulus */
#define mod_diff(x,y) (((x)-(y))&(MM-1))      /* (x-y) mod MM */

long ran_x[KK];                        /* the generator state */

void ran_array(long aa[],int n) {
  register int i,j;
  for (j=0;j<KK;j++) aa[j]=ran_x[j];
  for (;j<n;j++) aa[j]=mod_diff(aa[j-KK],aa[j-LL]);
  for (i=0;i<LL;i++,j++) ran_x[i]=mod_diff(aa[j-KK],aa[j-LL]);
  for (;i<KK;i++,j++) ran_x[i]=mod_diff(aa[j-KK],ran_x[i-LL]);
}
```

All information about numbers that will be generated by future calls to *ran_array* appears in *ran_x*, so you can make a copy of that array in the midst of a computation if you want to restart at the same point later without going

<!-- [Vol. 2 | Book Page 187 | PDF Page 199] -->

all the way back to the beginning of the sequence. The tricky thing about using a recurrence like (2) is, of course, to get everything started properly in the first place, by setting up suitable values of $X_0, \dots, X_{99}$. The following subroutine *ran_start*(`long` *seed*) initializes the generator nicely when given any seed number between 0 and $2^{30} - 3 = 1{,}073{,}741{,}821$ inclusive:

```c
#define TT  70   /* guaranteed separation between streams */
#define is_odd(x)  ((x)&1)          /* the units bit of x */
#define evenize(x) ((x)&(MM-2))            /* make x even */

void ran_start(long seed) { /* use this to set up ran_array */
  register int t,j;
  long x[KK+KK-1];              /* the preparation buffer */
  register long ss=evenize(seed+2);
  for (j=0;j<KK;j++) {
    x[j]=ss;                      /* bootstrap the buffer */
    ss<<=1; if (ss>=MM) ss-=MM-2; /* cyclic shift 29 bits */
  }
  for (;j<KK+KK-1;j++) x[j]=0;
  x[1]++;              /* make x[1] (and only x[1]) odd */
  ss=seed&(MM-1); t=TT-1; while (t) {
    for (j=KK-1;j>0;j--) x[j+j]=x[j];       /* "square" */
    for (j=KK+KK-2;j>KK-LL;j-=2) x[KK+KK-1-j]=evenize(x[j]);
    for (j=KK+KK-2;j>=KK;j--) if(is_odd(x[j])) {
      x[j-(KK-LL)]=mod_diff(x[j-(KK-LL)],x[j]);
      x[j-KK]=mod_diff(x[j-KK],x[j]);
    }
    if (is_odd(ss)) {              /* "multiply by z" */
      for (j=KK;j>0;j--) x[j]=x[j-1];
      x[0]=x[KK];          /* shift the buffer cyclically */
      if (is_odd(x[KK])) x[LL]=mod_diff(x[LL],x[KK]);
    }
    if (ss) ss>>=1; else t--;
  }
  for (j=0;j<LL;j++) ran_x[j+KK-LL]=x[j];
  for (;j<KK;j++) ran_x[j-LL]=x[j];
}
```

The somewhat curious maneuverings of *ran_start* are explained in exercise 9, which proves that the sequences of numbers generated from different starting seeds are independent of each other: *Every block of 100 consecutive values $X_n, X_{n+1}, \dots, X_{n+99}$ in the subsequent output of* *ran_array* *will be distinct from the blocks that occur with another seed.* (Strictly speaking, this is known to be true only when $n < 2^{70}$; but there are fewer than $2^{55}$ nanoseconds in a year.) Several processes can therefore start in parallel with different seeds and be sure that they are doing independent calculations; different groups of scientists working on a problem in different computer centers can be sure that they are not duplicating

<!-- [Vol. 2 | Book Page 188 | PDF Page 200] -->

the work of others if they restrict themselves to different sets of seeds. Thus, more than one billion essentially disjoint batches of random numbers are provided by the single routines *ran_array* and *ran_start*. And if that is not enough, you can replace the program parameters 100 and 37 by other values from Table 3.2.2–1.

These C routines use the bitwise-and operation '`&`' for efficiency, so they are not strictly portable unless the computer uses two's complement representation for integers. Almost all modern computers are based on two's complement arithmetic, but '`&`' is not really necessary for this algorithm. Exercise 10 shows how to get exactly the same sequences of numbers in FORTRAN, using no such tricks. Although the programs illustrated here are designed to generate 30-bit integers, they are easily modified to generate random 52-bit fractions between 0 and 1, on computers that have reliable floating point arithmetic; see exercise 11.

You may wish to include *ran_array* in a library of subroutines, or you may find that somebody else has already done so. One way to check whether an implementation of *ran_array* and *ran_start* conforms with the code above is to run the following rudimentary test program:

```c
void main() { register int m; long a[2009];
  ran_start(310952);
  for (m=0;m<2009;m++) ran_array(a,1009);
  printf("%ld\n", ran_x[0]);
  ran_start(310952);
  for (m=0;m<1009;m++) ran_array(a,2009);
  printf("%ld\n", ran_x[0]);
}
```

The printed output should be `461390032` (twice).

Caution: The numbers generated by *ran_array* fail the birthday spacings test of Section 3.3.2J, and they have other deficiencies that sometimes show up in high-resolution simulations (see exercises 3.3.2–31 and 3.3.2–35). One way to avoid the birthday spacings problem is simply to use only half of the numbers (skipping the odd-numbered elements); but that doesn't cure the other problems. An even better procedure is to follow Martin Lüscher's suggestion, discussed in Section 3.2.2: Use *ran_array* to generate, say, 1009 numbers, but use only the first 100 of these. (See exercise 15.) *This method has modest theoretical support and no known defects.* Most users will not need such a precaution, but it is definitely less risky, and it allows a convenient tradeoff between randomness and speed.

A great deal is known about linear congruential sequences like (1), but comparatively little has yet been proved about the randomness properties of lagged Fibonacci sequences like (2). Both approaches seem to be reliable in practice, if they are used with the caveats already stated.

When this chapter was first written in the late 1960s, a truly horrible random number generator called `RANDU` was commonly used on most of the world's computers (see Section 3.3.4). The authors of many contributions to the science of random number generation have often been unaware that particular methods they were advocating would prove to be inadequate. A particularly noteworthy

<!-- [Vol. 2 | Book Page 189 | PDF Page 201] -->

example was the experience of Alan M. Ferrenberg and his colleagues, reported in *Physical Review Letters* **69** (1992), 3382–3384: They tested their algorithms for a three-dimensional problem by considering first a related two-dimensional problem with a known answer, and discovered that supposedly super-quality modern random number generators gave wrong results in the fifth decimal place. By contrast, an old-fashioned run-of-the-mill linear congruential generator, $X \leftarrow 16807X \bmod (2^{31} - 1)$, worked fine. Perhaps further research will show that even the random number generators recommended here are unsatisfactory; we hope this is not the case, but the history of the subject warns us to be cautious. The most prudent policy for a person to follow is to run each Monte Carlo program at least twice using quite different sources of random numbers, before taking the answers of the program seriously; this will not only give an indication of the stability of the results, it also will guard against the danger of trusting in a generator with hidden deficiencies. (Every random number generator will fail in at least one application.)

Excellent bibliographies of the pre-1972 literature on random number generation have been compiled by Richard E. Nance and Claude Overstreet, Jr., *Computing Reviews* **13** (1972), 495–508, and by E. R. Sowey, *International Stat. Review* **40** (1972), 355–371. The period 1972–1984 is covered by Sowey in *International Stat. Review* **46** (1978), 89–102; *J. Royal Stat. Soc.* **A149** (1986), 83–107. Subsequent developments are discussed by Shu Tezuka, *Uniform Random Numbers* (Boston: Kluwer, 1995).

For a detailed study of the use of random numbers in numerical analysis, see J. M. Hammersley and D. C. Handscomb, *Monte Carlo Methods* (London: Methuen, 1964). This book shows that some numerical methods are enhanced by using numbers that are "quasirandom," designed specifically for a certain purpose (not necessarily satisfying the statistical tests we have discussed). The origins of Monte Carlo methods for computers are discussed by N. Metropolis and R. Eckhardt in *Stanislaw Ulam 1909–1984*, a special issue of *Los Alamos Science* **15** (1987), 125–136.

Every reader is urged to work exercise 6 in the following set of problems.

## EXERCISES

- **1.** $[21]$ Write a `MIX` subroutine with the following characteristics, using method (1):

  | | |
  | :--- | :--- |
  | Calling sequence: | `JMP RANDI` |
  | Entry conditions: | $\text{rA} = k$, a positive integer $< 5000$. |
  | Exit conditions: | $\text{rA} \leftarrow \text{a random integer } Y$, $1 \le Y \le k$, with each integer about equally probable; $\text{rX} = \text{?}$; overflow off. |

- ► **2.** $[15]$ Some people have been afraid that computers will someday take over the world; but they are reassured by the statement that a machine cannot do anything really new, since it is only obeying the commands of its master, the programmer. Lady Lovelace wrote in 1844, "The Analytical Engine has no pretensions to *originate* anything. It can do *whatever we know how to order it* to perform." Her statement has been elaborated further by many philosophers. Discuss this topic, with random number generators in mind.

<!-- [Vol. 2 | Book Page 190 | PDF Page 202] -->

- **3.** $[32]$ (*A dice game.*) Write a program that simulates a roll of two dice, each of which takes on the values $1, 2, \dots, 6$ with equal probability. If the total is 7 or 11 on the first roll, the game is won; a total of 2, 3, or 12 loses; and on any other total, call that total the "point" and continue rolling dice until either a 7 occurs (a loss) or the point occurs again (a win).

  Play ten games. The result of each roll of the dice should be printed in the form $mn$, where $m$ and $n$ are the contents of the two dice, followed by some appropriate comment (like "snake eyes" or "little Joe" or "the hard way", etc.).

- **4.** $[40]$ (*Solitaire or patience.*) Some people spend a lot of valuable time playing card games of solitaire, and perhaps automation will make an important inroad in this area. Write a program that (i) shuffles a simulated deck of cards; (ii) plays some common game of solitaire based on the order of the cards in the deck; and (iii) displays the result of the game, showing how close the program came to winning. Cumulative statistics should be kept. The program might be set up to "cheat" upon request.

- **5.** $[46]$ (*Creative writing by computer.*) A television program entitled "The Thinking Machine," broadcast by the CBS television network on October 26, 1960, featured (among other things) two Western-style playlets that were written by a computer program. Here are the two scripts as they were printed out by the computer:

  *Saga #1.* `(The gun is in the right hand; the money is in the left hand; the glass is on the table; the bottle is on the table; the holster is on the robber; the sheriff's gun is in the sheriff's right hand; the sheriff's holster is on the sheriff.)`

  ```text
  ROBBER:  (The robber is at the window.) Go to door; open door; go thru door; close
           door; go to corner; put money down at corner; go to table; put gun on
           table; sit and fidget; sit at table; pick up glass with right hand (empty);
           put glass on table; pick up bottle with right hand; pour; put bottle on
           table; pick up glass with right hand; take a drink from glass; put glass on
           table; pick up bottle with right hand; sit at table; sit at table; go to corner;
           go to window; go to table; put bottle on table; sit and fidget; sit at table;
           sit and fidget; go to window; go to table; pick up glass with right hand.
  SHERIFF: (The sheriff is at the window.) See robber; (robber sees sheriff); go to
           door.
  ROBBER:  Put glass on table; pick up gun with right hand; check gun.
  SHERIFF: Wait; open door; see robber; (robber sees sheriff); go thru door.
  ROBBER:  Go to window; aim; fire; SHERIFF NICKED.
  SHERIFF: Go to window; aim; fire; MISSED; go to door; go to window.
  ROBBER:  Go to door; aim; aim.
  SHERIFF: Aim; fire; MISSED.
  ROBBER:  Fire; SHERIFF NICKED.
  SHERIFF: Go to door; aim; fire; MISSED; go thru door; aim.
  ROBBER:  Aim; fire; MISSED; aim; fire; MISSED.
  SHERIFF: Fire; MISSED; go to window; aim; fire; MISSED.
  ROBBER:  Aim; fire; MISSED; aim; fire; MISSED; aim; fire; SHERIFF NICKED.
  SHERIFF: Aim; fire; ROBBER HIT.
  ROBBER:  Drop gun; robber dies.
  SHERIFF: Put gun in holster; go to table; pick up glass with right hand (empty); take
           glass from right hand with left hand; pick up bottle with right hand; pour;
           put bottle on table; take glass from left hand with right hand; take a drink
           from glass; take glass from right hand with left hand; pick up bottle with
           right hand; pour; put bottle on table; take glass from left hand with right
           hand; take a drink from glass; put glass on table; go to corner; pick up
           money with right hand; go to door; go thru door; close door. CURTAIN.
  ```

<!-- [Vol. 2 | Book Page 191 | PDF Page 203] -->

  ![Western gunfight between the robber and the sheriff.](../../assets/vol2/fig_03_06_western_saga.png)

  *Saga #2.* `(The gun is in the right hand; the money is in the left hand; the glass is on the table; the bottle is on the table; the holster is on the robber; the sheriff's gun is in the sheriff's right hand; the sheriff's holster is on the sheriff.)`

  ```text
  ROBBER:  (The robber is at the window.) Go to door; open door; go thru door;
           close door; go to corner; put money down at corner; go to window; put
           gun down at window; lean on window and look; lean on window and look;
           go to corner; count money; go to table; pick up glass with right hand
           (empty); take glass from right hand with left hand; pick up bottle with
           right hand; pour; put bottle on table; take glass from left hand with right
           hand; take a drink from glass; put glass on table; pick up bottle with right
           hand; pour; go to corner; put bottle down at corner; go to window; pick
           up gun with right hand; check gun; put gun in holster; go to table; pick
           up glass with right hand; take a drink from glass; go to window; put glass
           down at window.
  SHERIFF: (The sheriff is at the window.) See robber; (robber sees sheriff); go to
           door.
  ROBBER:  Take gun from holster with right hand; check gun; go to door; check gun;
           put gun down at door.
  SHERIFF: Open door; see robber; (robber sees sheriff); go thru door; go to window.
  ROBBER:  Pick up gun with right hand.
  SHERIFF: Go to table.
  ROBBER:  Aim; fire; MISSED; aim; fire; SHERIFF HIT; blow out barrel; put gun in
           holster.
  SHERIFF: Drop gun; sheriff dies.
  ROBBER:  Go to corner; pick up money with right hand; go to door; go thru door;
           close door. CURTAIN.
  ```

  A careful reading of these scripts reveals the highly intense drama present here. The computer program was careful to keep track of the locations of each player, the contents of his hands, etc. Actions taken by the players were random, governed by certain probabilities; the probability of a foolish action was increased depending on how much that player had had to drink and on how often he had been nicked in a shot. The reader will be able to deduce further properties of the program by studying the sample scripts.

<!-- [Vol. 2 | Book Page 192 | PDF Page 204] -->

  Of course, even the best scripts are rewritten before they are produced, and this is especially true when an inexperienced writer has prepared the original draft. Here are the scripts just as they were actually used in the show:

  *Saga #1. Music up.*
  ```text
  MS  Robber peering thru window of shack.
  CU  Robber's face.
  MS  Robber entering shack.
  CU  Robber sees whiskey bottle on table.
  CU  Sheriff outside shack.
  MS  Robber sees sheriff.
  LS  Sheriff in doorway over shoulder of robber, both draw.
  MS  Sheriff drawing gun.
  LS  Shooting it out. Robber gets shot.
  MS  Sheriff picking up money bags.
  MS  Robber staggering.
  MS  Robber dying. Falls across table, after trying to take last shot at sheriff.
  MS  Sheriff walking thru doorway with money.
  MS  of robber's body, now still, lying across table top. Camera dollies back. (Laughter)
  ```

  *Saga #2. Music up.*
  ```text
  CU  of window. Robber appears.
  MS  Robber entering shack with two sacks of money.
  MS  Robber puts money bags on barrel.
  CU  Robber — sees whiskey on table.
  MS  Robber pouring himself a drink at table. Goes to count money. Laughs.
  MS  Sheriff outside shack.
  MS  thru window.
  MS  Robber sees sheriff thru window.
  LS  Sheriff entering shack. Draw. Shoot it out.
  CU  Sheriff. Writhing from shot.
  M/2 shot Sheriff staggering to table for a drink . . . falls dead.
  MS  Robber leaves shack with money bags.*
  ```

  [*Note:* $\text{CU} = \text{``close up''}$, $\text{MS} = \text{``medium shot''}$, etc. The details above were kindly furnished to the author by Thomas H. Wolf, producer of the television show, who suggested the idea of a computer-written playlet in the first place, and also by Douglas T. Ross and Harrison R. Morse who produced the computer program.]

  In the summer of 1952, Christopher Strachey had used the hardware random number generator of the Ferranti Mark I to compose the following letter:

  ```text
  Honey Dear
     My sympathetic affection beautifully attracts your affectionate enthusi-
  asm. You are my loving adoration: my breathless adoration. My fellow
  feeling breathlessly hopes for your dear eagerness. My lovesick adoration
  cherishes your avid ardour.
                                                        Yours wistfully,
                                                             M. U. C.
  ```

  [*Encounter* **3** (1954), 4, 25–31; another example appears in the article on Electronic Computers in the 64th edition of *Pears Cyclopedia* (London, 1955), 190–191.]

  > \* © 1962 by Columbia Broadcasting System, Inc. All Rights Reserved. Used by permission. For further information, see J. E. Pfeiffer, *The Thinking Machine* (New York: J. B. Lippincott, 1962).

<!-- [Vol. 2 | Book Page 193 | PDF Page 205] -->

  The reader will undoubtedly have many ideas about how to teach a computer to do creative writing; and that is the point of this exercise.

- ► **6.** $[40]$ Look at the subroutine library of each computer installation in your organization, and replace the random number generators by good ones. Try to avoid being too shocked at what you find.

- ► **7.** $[M40]$ A programmer decided to encipher his files by using a linear congruential sequence $\langle X_n \rangle$ of period $2^{32}$ generated by (1) with $m = 2^{32}$. He took the most significant bits $\lfloor X_n/2^{16} \rfloor$ and exclusive-or'ed them onto his data, but kept the parameters $a, c$, and $X_0$ secret.

  Show that this isn't a very secure scheme, by devising a method that deduces the multiplier $a$ and the first difference $X_1 - X_0$ in a reasonable amount of time, given only the values of $\lfloor X_n/2^{16} \rfloor$ for $0 \le n < 150$.

- **8.** $[M15]$ Suggest a good way to test whether an implementation of linear congruential generators is working properly.

- **9.** $[HM32]$ Let $X_0, X_1, \dots$ be the numbers produced by *ran_array* after *ran_start* has initialized the generation process with seed $s$, and consider the polynomials
  $$P_n(z) = X_{n+62} z^{99} + X_{n+61} z^{98} + \cdots + X_n z^{37} + X_{n+99} z^{36} + \cdots + X_{n+64} z + X_{n+63}.$$
  - **a)** Prove that $P_n(z) \equiv z^{h(s)-n}$ (modulo 2 and $z^{100} + z^{37} + 1$), for some exponent $h(s)$.
  - **b)** Express $h(s)$ in terms of the binary representation of $s$.
  - **c)** Prove that if $X'_0, X'_1, \dots$ is the sequence of numbers produced by the same routines from the seed $s' \ne s$, we have $X_{n+k} \equiv X'_{n'+k} \pmod 2$ for $0 \le k < 100$ only if $|n - n'| \ge 2^{70} - 1$.

- **10.** $[22]$ Convert the C code for *ran_array* and *ran_start* to FORTRAN 77 subroutines that generate exactly the same sequences of numbers.

- ► **11.** $[M25]$ Assuming that floating point arithmetic on numbers of type `double` is properly rounded in the sense of Section 4.2.2 (hence exact when the values are suitably restricted), convert the C routines *ran_array* and *ran_start* to similar programs that deliver double-precision random fractions in the range $[0\,..\,1)$, instead of 30-bit integers.

- ► **12.** $[M21]$ What random number generator would be suitable for a minicomputer that does arithmetic only on integers in the range $[-32768\,..\,32767]$?

- **13.** $[M25]$ Compare the subtract-with-borrow generators of exercise 3.2.1.1–12 to the lagged Fibonacci generators implemented in the programs of this section.

- ► **14.** $[M35]$ (*The future versus the past.*) Let $X_n = (X_{n-37} + X_{n-100}) \bmod 2$ and consider the sequence
  $$\langle Y_0, Y_1, \dots \rangle = \langle X_0, X_1, \dots, X_{99}, X_{200}, X_{201}, \dots, X_{299}, X_{400}, X_{401}, \dots, X_{499}, X_{600}, \dots \rangle.$$
  (This sequence corresponds to calling *ran_array*($a, 200$) repeatedly and looking only at the least significant bits, after discarding half of the elements.) The following experiment was repeated one million times using the sequence $\langle Y_n \rangle$: "Generate 100 random bits; then if 60 or more of them were 0, generate one more bit and print it." The result was to print 14527 0s and 13955 1s; but the probability that 28482 random bits contain at most 13955 1s is only about $.000358$.

  Give a mathematical explanation why so many 0s were output.

- ► **15.** $[25]$ Write C code that makes it convenient to generate the random integers obtained from *ran_array* by discarding all but the first 100 of every 1009 elements, as recommended in the text.
