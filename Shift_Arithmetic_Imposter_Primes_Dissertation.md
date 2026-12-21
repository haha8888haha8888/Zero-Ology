# SHIFT_ARITHMETIC_IMPOSTER_PRIMES.md
## Prime-Shaped Minimum-Cost Trees, Divisor-Shortcut Gaps, and Computational Classification to 10,000,000

**Framework and research author:** Stacey Szmy (Zer00logy / Zero-ology), Toronto, Canada  
**AI analytic co-contributors:** Meta AI (initial exploration and computational development); OpenAI ChatGPT (mathematical reconstruction, evidence audit, and dissertation synthesis); DeepSeek (rival-audit credit as recorded in the supplied draft).  
**Date:** December 21, 2026  
**Research series:** Shift Arithmetic, Zer00logy  
**Repository:** [Zer00logy](https://github.com/haha8888haha8888/Zer00logy)  
**Edition:** Consolidated dissertation — existing computational runs v1–v3  
**Copyright:** Stacey Szmy / Zero-ology, 2026.

---

## Abstract

Shift Arithmetic defines the binary operation $a\star b=a(b+1)$ on positive integers. Beginning exclusively with the unit leaf $1$, a positive integer can be represented by an ordered binary expression tree. Its Shift cost $C(n)$ is the minimum number of unit leaves required by any such tree evaluating to $n$.

This dissertation distinguishes ordinary primality from the optimal-construction phenotype induced by that cost. Every prime $p$ has exactly one admissible root split, $1\star(p-1)$, and therefore satisfies $C(p)=1+C(p-1)$. A composite number, however, can satisfy the same equality even though it admits nontrivial divisor roots. A **Shift-imposter prime** is a composite for which the prime-shaped root is uniquely optimal; a **weak imposter** is a composite for which that root ties with a nontrivial root. These are cost-defined composite classes, not new primes in classical number theory.

The theoretical framework establishes the exact dynamic-programming recurrence, the prime entrance theorem, an exhaustive classification by signed divisor-shortcut margin, exact unit-leaf bounds, a semiprime margin identity, and a consecutive-chain cost identity. In particular, if $p,q$ are primes, the best nontrivial root for $pq$ has cost $C(p)+C(q)-1$. This reduces the strict-imposter criterion for semiprimes to an inequality comparing the cost of their prime factors with the cost of the preceding integer.

Existing Python runs at $10^5$, $10^6$, and $10^7$ integers report 11,040, 123,656, and 1,333,429 strict imposters, respectively. The largest run reports 664,579 primes, 1,749,918 weak imposters, 479,459 imposters with a margin of at least two leaves, 137,506 with a margin of at least three leaves, and 22,136 consecutive strict-imposter pairs. The first reported margin of eight occurs at $1,241,857=863\times1439$. Over the first ten million integers, strict imposters outnumber primes by a factor of approximately 2.006; their per-million-block ratio reaches 2.193 before ending at 2.188.

The distribution of distinct prime factors, the failure of cost-only primality identification, and the suppression of consecutive imposters relative to a simple independent-placement baseline are examined. The dissertation distinguishes proved identities, reported finite computations, arithmetic consequences of those computations, and open asymptotic questions. No new computational execution, independent replication, proof-assistant certification, density limit, or assertion of infinitely many imposters is claimed.

**Keywords:** Shift Arithmetic; arithmetic expression trees; minimum leaf cost; prime entrance; imposter prime; dynamic programming; divisor roots; semiprime; integer complexity; finite computational evidence; density.

---

## Evidence and reading convention

| Label | Meaning |
|---|---|
| PROVED | Mathematical statement established by a proof in this dissertation under the stated definitions. |
| REPORTED COMPUTATION | A finite result taken from the supplied v1–v3 execution outputs or the supplied v2 log excerpt. |
| DERIVED | Arithmetic or logical consequence of reported values; not a newly executed enumeration. |
| EMPIRICAL OBSERVATION | A pattern supported within the observed finite range, not established outside it. |
| CONDITIONAL | A conclusion proved assuming an explicitly stated unproved hypothesis. |
| OPEN | A proposed problem for which the present evidence does not supply a proof or a decisive measurement. |

The research advances the existing Shift Arithmetic program. It does not replace the earlier Shift Arithmetic examinations, AESR dissertations, or their original proof and test ledgers. Its focus is a distinct classification problem: what happens when the cheapest admissible construction of a composite is indistinguishable at its root from that of a prime?

The computational evidence is the existing material supplied by the author on December 21, 2026. It is not a new benchmark campaign. Tables in this dissertation consolidate that evidence; they are not newly generated execution logs.

## Contents

1. Introduction and research motivation
2. Foundations of the Shift construction economy
3. Prime entrance and the imposter classification
4. Worked examples and the semiprime mechanism
5. Existing computational methodology
6. Population census to ten million
7. Factor anatomy and high-gap structure
8. Gap distributions and records
9. Consecutive imposters and dependence
10. The prime filter and its limits
11. Density, asymptotics, and the prediction ledger
12. Evidence audit, reproducibility, and boundaries
13. Conclusion

---

# Chapter 1 — Introduction and research motivation

## 1.1 From value to construction

An integer can be studied through its value, divisors, congruences, or prime factorization. Shift Arithmetic introduces another attribute: the minimum size of a construction tree under a fixed operation and a fixed generating leaf.

The operation

$$a\star b=a(b+1)$$

is not ordinary multiplication. The right argument is incremented before multiplication. Consequently, the ordinary factorization $n=dq$ corresponds to the Shift expression $d\star(q-1)$, not $d\star q$.

This distinction opens a competition between two ways of entering the same integer:

1. **Successor entrance:** construct $n-1$, then attach one unit leaf using $1\star(n-1)$.
2. **Divisor entrance:** construct a nontrivial proper divisor $d$ and the shifted quotient $n/d-1$, then combine them.

The successor entrance always exists for $n\ge2$. Divisor entrances exist precisely when $n$ is composite. But the existence of a divisor entrance does not guarantee that it requires fewer leaves.

Classical arithmetic determines whether an integer has a nontrivial divisor. Shift Arithmetic asks the additional question of whether exploiting such a divisor is profitable in the construction economy.

## 1.2 Research questions

The present investigation addresses the following questions.

- Does the complete set of admissible Shift root splits determine primality?
- Can the same prime-shaped root be uniquely optimal for a composite?
- Can the difference between successor cost and best divisor cost measure the strength of that resemblance?
- How does compositional anatomy vary across the reported strict-imposter population?
- How frequently do strict imposters occur consecutively, and how does that compare with a simple statistical baseline?
- Does a prime-shaped optimal root constitute an effective primality filter?
- What conclusions about density, extreme margins, and asymptotic behavior can the existing finite evidence legitimately support?

## 1.3 Terminology and scope

The name *imposter prime* refers exclusively to a composite possessing a specified optimal Shift root. It does not redefine a prime, establish a conventional pseudoprime test, or imply a contradiction with unique prime factorization.

The classification depends on the operation, the allowed leaves, the domain, and the objective function. Changing any of those ingredients may change the class. In particular, allowing a zero leaf, negative arguments, free constants, or different cost weights would produce a different problem.

---

# Chapter 2 — Foundations of the Shift construction economy

## 2.1 Domain and expression trees

Let $\mathbb N_+=\{1,2,3,\ldots\}$. A legal Shift tree is defined recursively:

- The single leaf $1$ is a legal tree, with value $1$ and cost $1$.
- If $A$ and $B$ are legal trees, then $(A\star B)$ is legal, with value $v(A)(v(B)+1)$ and cost equal to the sum of the leaf counts of $A$ and $B$.

Both children of every internal node have positive integer values. The trees are ordered because the operation is not commutative in general. The cost counts leaves with multiplicity, not distinct subtrees, graph nodes, machine instructions, or factorization operations.

Define

$$C(n)=\min\{\text{number of leaves in }T:v(T)=n\}.$$

Every positive integer is reachable: start with $1$ and repeatedly use $1\star x=x+1$. Therefore $C(n)$ is a well-defined positive integer, and $C(1)=1$.

Because a full binary tree with $k$ leaves has $k-1$ internal nodes, minimizing unit leaves is equivalent to minimizing internal binary operations within this particular expression-tree model. It is not necessarily equivalent to minimizing running time or the complexity of a straight-line program that shares intermediate results.

## 2.2 Theorem 1 — Exact root decomposition and dynamic recurrence

**Status: PROVED.**

For $n\ge2$, define the proper-divisor set

$$D(n)=\{d\in\mathbb N_+:d\mid n,\ 1\le d<n\}.$$

Then

$$\boxed{C(n)=\min_{d\in D(n)}\left[C(d)+C\left(\frac nd-1\right)\right].}$$

**Proof.** Any legal tree evaluating to $n\ge2$ has a root with positive child values $a,b$ satisfying

$$n=a(b+1).$$

Hence $a$ divides $n$. Since $b\ge1$, the quotient $n/a=b+1$ is at least two, so $a<n$. Conversely, any $d\in D(n)$ yields the admissible split $n=d\star(n/d-1)$.

For a fixed root $d$, its left and right subtrees must evaluate to $d$ and $n/d-1$. Their combined leaf count is at least $C(d)+C(n/d-1)$. Taking optimal child trees attains that cost. Minimizing over every proper divisor gives the displayed recurrence. Both child values are strictly smaller than $n$, so evaluation in increasing integer order is well founded. $\square$

This recurrence exhausts legal root choices without explicitly enumerating every binary tree.

For subsequent use define the cost of a particular root by

$$R_n(d)=C(d)+C(n/d-1),\qquad d\in D(n),$$

and the set of minimizing root divisors by

$$M(n)=\{d\in D(n):R_n(d)=C(n)\}.$$

A minimizing root is not necessarily a unique minimizing full tree: either child may itself admit several optimal expressions.

## 2.3 Theorem 2 — General cost bounds and exact powers of two

**Status: PROVED.**

For all $n\ge1$,

$$1+\lceil\log_2 n\rceil\ \le\ C(n)\ \le\ \lfloor\log_2 n\rfloor+s_2(n),$$

where $s_2(n)$ is the number of ones in the binary representation of $n$.

In particular,

$$\boxed{C(2^k)=k+1\quad(k\ge0).}$$

**Proof of the lower bound.** A tree with $k$ leaves has value at most $2^{k-1}$. For a single leaf this is equality. If the two subtrees contain $i$ and $j$ leaves, inductively their values satisfy $a\le2^{i-1}$ and $b\le2^{j-1}$. Therefore

$$a(b+1)\le 2^{i-1}(2^{j-1}+1)\le2^{i+j-1}.$$

The bound follows by induction on the tree. Thus any tree for $n$ must contain at least $1+\lceil\log_2 n\rceil$ leaves.

**Proof of the upper bound.** Starting from the leading binary digit $1$, process each remaining digit. Doubling a current value $m$ is possible as $m\star1=2m$ with one added leaf. If the next binary digit is one, follow doubling by $1\star(2m)=2m+1$, with one additional leaf. There are $\lfloor\log_2 n\rfloor$ doublings and $s_2(n)-1$ added increments after the leading digit. Including the initial leaf yields the upper bound.

When $n=2^k$, both bounds equal $k+1$. $\square$

These identities supply proof-based support for the observation that a composite following a power of two may inherit an economical successor entrance. They do not imply that every such composite is an imposter.

## 2.4 Immediate successor inequality

**Status: PROVED.**

For every $n\ge2$,

$$C(n)\le1+C(n-1).$$

This follows from the admissible root $d=1$. The inequality is one-sided: a divisor entrance may make $C(n)$ substantially smaller than $C(n-1)+1$. The cost function is therefore not assumed to be monotone.

---

# Chapter 3 — Prime entrance and the imposter classification

## 3.1 Theorem 3 — Exact prime entrance theorem

**Status: PROVED.**

For an integer $n\ge2$, the following conditions are equivalent:

1. $n$ is prime.
2. $D(n)=\{1\}$.
3. The only admissible root split is $1\star(n-1)$.

In that case,

$$\boxed{M(n)=\{1\},\qquad C(n)=1+C(n-1).}$$

**Proof.** The equivalence of the first two conditions is the defining proper-divisor characterization of ordinary primes. Theorem 1 establishes a bijection between proper divisors and admissible root splits, proving the equivalence with the third condition. When only $d=1$ is available, it must be the minimum and its cost is $C(1)+C(n-1)=1+C(n-1)$. $\square$

The complete admissible root menu gives an exact primality criterion. It is a reformulation of divisibility, not a shortcut around divisibility or an independent faster prime detector.

A prime has a unique root split, but it need not have a unique minimum-cost complete tree. For example, the integer $10$ admits distinct optimal roots $2\star4$ and $5\star1$, each of cost five (the lower bound in Theorem 2 is five). Consequently, the prime $11=1\star10$ inherits at least two optimal full trees beneath its forced root.

## 3.2 Definitions — Strict, weak, and divisor-preferred composites

For a composite $n$, define the successor cost and the best nontrivial shortcut cost:

$$B(n)=1+C(n-1),$$

$$S(n)=\min_{\substack{d\mid n\\1<d<n}}\left[C(d)+C\left(\frac nd-1\right)\right].$$

Both are defined for composites. A prime has no nontrivial shortcut, so $S(n)$ and its shortcut margin are left undefined for primes.

Define the signed margin

$$\boxed{\Delta(n)=S(n)-B(n)\qquad(n\text{ composite}).}$$

A **strict Shift-imposter prime**, abbreviated *imposter*, is a composite $n$ for which $M(n)=\{1\}$. A **weak imposter** is a composite for which $1\in M(n)$ and at least one nontrivial divisor also belongs to $M(n)$. A **divisor-preferred composite** is a composite for which $1\notin M(n)$.

Throughout the computational chapters, *imposter* without a qualifier means strict imposter. Strict and weak counts are disjoint.

## 3.3 Theorem 4 — Exhaustive signed-margin classification

**Status: PROVED.**

For every composite $n$,

$$C(n)=\min\{B(n),S(n)\}.$$

Consequently,

| Margin | Class | Root-cost interpretation |
|---|---|---|
| $\Delta(n)>0$ | Strict imposter | The successor root uniquely minimizes cost. |
| $\Delta(n)=0$ | Weak imposter | At least one divisor root ties the successor root. |
| $\Delta(n)<0$ | Divisor-preferred composite | A divisor root is cheaper than the successor root. |

**Proof.** Partition the proper divisors in Theorem 1 into the singleton $\{1\}$ and the nontrivial proper divisors. Taking the minimum over the two parts yields the stated identity. Comparing the two costs gives the three exhaustive, mutually exclusive cases. $\square$

For a strict imposter, its positive integer gap is

$$g(n)=\Delta(n)=S(n)-C(n),$$

because $C(n)=B(n)$. In particular, the definitions used by the original computational suites are:

- **Double imposter:** a strict imposter with $g(n)\ge2$.
- **Triple imposter:** a strict imposter with $g(n)\ge3$.

These are nested classes, not mutually exclusive subclasses. The term *double* does not mean that two prime-shaped roots exist, nor does it count distinct optimal trees.

The restriction $1<d<n$ in $S(n)$ is essential. Including $d=1$ makes the minimum equal to $B(n)$ on every strict imposter and erases its positive gap. Including $d=n$ introduces the prohibited child value zero.

## 3.4 Theorem 5 — Exact characterization of the prime-shaped candidate filter

**Status: PROVED.**

For all $n\ge2$,

$$C(n)=1+C(n-1)$$

if and only if $n$ is prime, a strict imposter, or a weak imposter.

Likewise,

$$M(n)=\{1\}$$

if and only if $n$ is prime or a strict imposter.

**Proof.** Apply Theorem 3 to primes and Theorem 4 to composites. $\square$

The first test uses only the optimum cost equality, while the second also uses knowledge of all minimizing root divisors. Neither is equivalent to classical primality.

---

# Chapter 4 — Worked examples and the semiprime mechanism

## 4.1 The first reported strict imposter: 33

**Status: PROVED example; first occurrence is REPORTED COMPUTATION [R1].**

The proper-divisor root menu of $33=3\times11$ is:

| Root | Cost |
|---|---:|
| $1\star32$ | $1+C(32)=7$ |
| $3\star10$ | $C(3)+C(10)=3+5=8$ |
| $11\star2$ | $C(11)+C(2)=6+2=8$ |

Here $C(32)=6$ follows from Theorem 2. The same theorem and explicit constructions give $C(2)=2$, $C(3)=3$, $C(10)=5$, and Theorem 3 gives $C(11)=6$.

An explicit seven-leaf optimal tree is

$$1\star(((((1\star1)\star1)\star1)\star1)\star1).$$

Its inner tree doubles five times, producing $32$, and the outer successor root produces $33$. Thus

$$B(33)=7,\quad S(33)=8,\quad C(33)=7,\quad g(33)=1.$$

The number 33 is unquestionably composite, but its cheapest root is exactly the root shape that every prime is forced to use.

This is the central counterexample to sufficiency of the prime-shaped optimal-root criterion.

## 4.2 Prime squares and a second example: 49

**Status: PROVED example.**

For $49=7^2$, the only nontrivial proper divisor is $7$. The optimum cost of $6$ is four, attained by $3\star1=6$ and certified by the lower bound. Hence the prime entrance theorem gives $C(7)=5$.

Also $C(48)=7$: the lower bound equals seven, and three successive doublings of an optimal construction of $6$ attain seven leaves. Therefore

$$B(49)=1+C(48)=8,$$

$$S(49)=C(7)+C(6)=9.$$

The gap is one, so 49 is a strict imposter. A prime square is a semiprime in the convention that counts prime factors with multiplicity, although it has only one distinct prime factor.

## 4.3 Theorem 6 — Exact semiprime shortcut and margin identity

**Status: PROVED.**

Let $p,q$ be primes, allowing $p=q$, and put $n=pq$. Then

$$\boxed{S(pq)=C(p)+C(q)-1.}$$

In consequence,

$$\boxed{\Delta(pq)=C(p)+C(q)-C(pq-1)-2.}$$

In particular, $pq$ is:

- a strict imposter exactly when $C(p)+C(q)>C(pq-1)+2$;
- a weak imposter exactly when $C(p)+C(q)=C(pq-1)+2$;
- divisor-preferred exactly when $C(p)+C(q)<C(pq-1)+2$.

**Proof.** For distinct primes $p,q$, the only nontrivial proper divisors of $pq$ are $p$ and $q$. Their costs are

$$R_{pq}(p)=C(p)+C(q-1),$$

$$R_{pq}(q)=C(q)+C(p-1).$$

By the prime entrance theorem, $C(p-1)=C(p)-1$ and $C(q-1)=C(q)-1$. Both roots therefore have the same cost, $C(p)+C(q)-1$. If $p=q$, the single nontrivial root has this same cost. Subtracting $B(pq)=1+C(pq-1)$ proves the margin identity, and Theorem 4 gives the classification. $\square$

This theorem explains precisely how a semiprime can wear a prime-shaped optimal root: the combined leaf costs of its prime factors, adjusted by two, exceed the cost of the preceding integer.

For distinct prime factors, both nontrivial divisor roots tie **with each other**, regardless of whether they win, tie, or lose against the successor root. For a prime square there is only one such root.

The identity provides an analytical interpretation of the recorded high-gap semiprimes without a new computational run. It does not prove that semiprimes dominate all imposters, or establish a universal ranking of expensive primes.

## 4.4 The even-composite obstruction

**Status: PROVED necessary condition.**

If $n=2m$ with $m\ge2$ is a strict imposter, two nontrivial candidate roots are $m\star1$ and $2\star(m-1)$ (coinciding when $m=2$). Strict optimality requires

$$1+C(2m-1)<C(m)+1,$$

$$1+C(2m-1)<2+C(m-1).$$

Since costs are integer-valued,

$$C(2m-1)<C(m),\qquad C(2m-1)\le C(m-1).$$

The identity $C(2)=2$, not one, is crucial in the second inequality.

These requirements help explain why even composites face strong competition from divisor shortcuts. They are necessary, not sufficient, because other proper divisors may be cheaper still. No monotonicity assumption is made about $C$.

---

# Chapter 5 — Existing computational methodology

## 5.1 Three-run experimental ladder

The author supplied three existing standard-library Python implementations and their reported outputs, designated v1, v2, and v3. They all use the same leaf cost, root convention, proper-divisor recurrence, and strict/weak classification.

| Run | Inclusive upper bound | Divisor method | Reported execution time | Reported output artifact |
|---|---:|---|---:|---|
| v1 | 100,000 | Trial search up to the integer square root, with paired proper divisors | 7.1 s | `imposter_primes_100k.json` |
| v2 | 1,000,000 | Linear smallest-prime-factor sieve and factorization-based divisor expansion | 14.0 s | `imposter_primes_1m.json` |
| v3 | 10,000,000 | Linear smallest-prime-factor sieve and factorization-based divisor expansion | 157.8 s | `imposter_primes_10m.json` |

The file names above are the original scripts' output names, not new files created by this dissertation. Runtimes are supplied measurements; the machine configuration is unspecified. They are not reproducible performance guarantees or controlled comparisons.

## 5.2 Static methodological audit

Inspection of the supplied source establishes the intended computation:

1. Establish primality using a sieve; v2 and v3 retain smallest prime factors.
2. Initialize $C(1)=1$.
3. For each successive $n$, enumerate all proper-divisor roots, or directly apply the prime entrance identity if the sieve classifies $n$ as prime.
4. Evaluate each root using already-computed child costs.
5. Track the minimum, the set of minimizing roots, and the cheapest nontrivial divisor root.
6. Assign composites to strict, weak, or divisor-preferred classes according to the minimizing root set.
7. Record strict-imposter gaps, nested gap thresholds, adjacent pairs, and prime-factor distributions.

The v1 implementation checks that each sieve-identified prime has $M(p)=\{1\}$. Versions v2 and v3 instead directly assign the prime recurrence using the sieve. Thus the prime result in v2/v3 is built into the algorithm after primality is established; those versions do not independently discover unknown primes from the cost landscape.

All leaf costs and gap comparisons use integers. Floating-point output is used for ratios, densities, and times, not for optimal-root classification.

## 5.3 Correctness of the intended algorithm

**Status: PROVED for the mathematical algorithm; implementation outputs are REPORTED COMPUTATION.**

Theorem 1 gives the correct recurrence. Inductively, when the loop reaches $n$, every child value needed at that step is smaller than $n$, and its optimum is already established. Enumerating every proper divisor therefore computes the exact optimum and all minimizing root divisors. The sieve-based prime shortcut is justified by Theorem 3.

Given exact divisor enumeration and ordinary integer arithmetic, the ideal algorithm is mathematically correct. This proof of the recurrence is not a formal verification of every line of the supplied Python files; neither compilation nor execution was repeated for this dissertation.

The three runs use closely related algorithms. Agreement between them at their common boundaries is an internal consistency check, not independent replication.

---

# Chapter 6 — Population census to ten million

## 6.1 Cumulative counts

Let $P(N)$ be the number of primes at most $N$, $I(N)$ the number of strict imposters, and $W(N)$ the number of weak imposters. Let $D_2(N)$ and $D_3(N)$ count strict imposters with gap at least two and three, respectively, and $H(N)$ count endpoints $n$ of pairs in which both $n-1$ and $n$ are strict imposters.

For the interval $1\le n\le N$, the reported census is:

| Quantity | 100,000 [R1] | 1,000,000 [R2] | 10,000,000 [R3] |
|---|---:|---:|---:|
| Primes, $P$ | 9,592 | 78,498 | 664,579 |
| Strict imposters, $I$ | 11,040 | 123,656 | 1,333,429 |
| Weak imposters, $W$ | 16,613 | 171,562 | 1,749,918 |
| Double imposters, $D_2$ | 3,488 | 42,262 | 479,459 |
| Triple imposters, $D_3$ | 825 | 11,203 | 137,506 |
| Chain endpoints, $H$ | 88 | 1,637 | 22,136 |
| Maximum reported gap | 7 | 7 | 8 |
| Strict density $I/N$ | 11.0400% | 12.3656% | 13.3343% |
| Cumulative strict-to-prime ratio $I/P$ | 1.1510 | 1.5753 | 2.0064 |

The populations of primes, strict imposters, weak imposters, and divisor-preferred composites are disjoint. The unit $1$ belongs to none of those classes.

Subtracting the reported classes from $N-1$ gives the complete finite accounting:

| Class | 100,000 | 1,000,000 | 10,000,000 |
|---|---:|---:|---:|
| Unit | 1 | 1 | 1 |
| Prime | 9,592 | 78,498 | 664,579 |
| Strict imposter | 11,040 | 123,656 | 1,333,429 |
| Weak imposter | 16,613 | 171,562 | 1,749,918 |
| Divisor-preferred composite | 62,754 | 626,283 | 6,252,073 |
| **Total** | **100,000** | **1,000,000** | **10,000,000** |

The second table is DERIVED from the first, without performing another integer enumeration.

At ten million, the combined strict and weak imposter population is 3,083,347, or 30.83347% of all integers in the scanned interval. Strict imposters alone exceed the prime count by 668,850.

For identification of the sequence itself, the first 30 strict imposters reported by v1 are:

> 33, 49, 65, 69, 121, 129, 133, 141, 145, 161, 177, 209, 217, 235, 253, 259, 261, 265, 273, 295, 301, 321, 329, 341, 361, 385, 391, 413, 417, 437.

This is a sequence of composite integers selected by strict optimal-root behavior, not by a new definition of primality.

## 6.2 Equally sized subintervals: v1 at 100,000

The original v1 block counts [R1] are retained below. Each block has width 10,000.

| Inclusive interval | Strict imposters | Primes | $I/P$ |
|---|---:|---:|---:|
| 1–10,000 | 949 | 1,229 | 0.772 |
| 10,001–20,000 | 1,043 | 1,033 | 1.010 |
| 20,001–30,000 | 1,080 | 983 | 1.099 |
| 30,001–40,000 | 1,091 | 958 | 1.139 |
| 40,001–50,000 | 1,106 | 930 | 1.189 |
| 50,001–60,000 | 1,177 | 924 | 1.274 |
| 60,001–70,000 | 1,195 | 878 | 1.361 |
| 70,001–80,000 | 1,147 | 902 | 1.272 |
| 80,001–90,000 | 1,156 | 876 | 1.320 |
| 90,001–100,000 | 1,096 | 879 | 1.247 |
| **Total** | **11,040** | **9,592** | **1.151** |

The first displayed block with more strict imposters than primes is 10,001–20,000. This is a statement about that partition; it does not locate the exact integer at which the cumulative counts first cross.

## 6.3 Equally sized subintervals: v2 at one million

Existing reported v2 excerpt [R2], with blocks of width 100,000:

| Inclusive interval | Strict imposters | Strict density | Primes | $I/P$ | Weak imposters |
|---|---:|---:|---:|---:|---:|
| 1–100,000 | 11,040 | 0.1104 | 9,592 | 1.151 | 16,613 |
| 100,001–200,000 | 11,954 | 0.1195 | 8,392 | 1.424 | 16,919 |
| 200,001–300,000 | 12,386 | 0.1239 | 8,013 | 1.546 | 17,126 |
| 300,001–400,000 | 12,124 | 0.1212 | 7,863 | 1.542 | 17,204 |
| 400,001–500,000 | 12,523 | 0.1252 | 7,678 | 1.631 | 17,338 |
| 500,001–600,000 | 12,662 | 0.1266 | 7,560 | 1.675 | 17,304 |
| 600,001–700,000 | 13,054 | 0.1305 | 7,445 | 1.753 | 17,011 |
| 700,001–800,000 | 12,258 | 0.1226 | 7,408 | 1.655 | 17,281 |
| 800,001–900,000 | 13,124 | 0.1312 | 7,323 | 1.792 | 17,286 |
| 900,001–1,000,000 | 12,531 | 0.1253 | 7,224 | 1.735 | 17,480 |
| **Total** | **123,656** | **0.1237** | **78,498** | **1.575** | **171,562** |

The v2 first block recovers the v1 prime, strict, and weak totals exactly.

## 6.4 Equally sized subintervals: v3 at ten million

Original reported v3 output [R3], with blocks of width 1,000,000:

| Inclusive interval | Strict imposters | Strict density | Primes | $I/P$ | Weak imposters | Chain endpoints |
|---|---:|---:|---:|---:|---:|---:|
| 1–1,000,000 | 123,656 | 0.1237 | 78,498 | 1.575 | 171,562 | 1,637 |
| 1,000,001–2,000,000 | 129,845 | 0.1298 | 70,435 | 1.843 | 174,081 | 1,950 |
| 2,000,001–3,000,000 | 132,122 | 0.1321 | 67,883 | 1.946 | 174,919 | 2,243 |
| 3,000,001–4,000,000 | 133,475 | 0.1335 | 66,330 | 2.012 | 174,732 | 2,130 |
| 4,000,001–5,000,000 | 134,506 | 0.1345 | 65,367 | 2.058 | 176,108 | 2,293 |
| 5,000,001–6,000,000 | 134,856 | 0.1349 | 64,336 | 2.096 | 174,762 | 2,248 |
| 6,000,001–7,000,000 | 136,428 | 0.1364 | 63,799 | 2.138 | 175,353 | 2,486 |
| 7,000,001–8,000,000 | 135,145 | 0.1351 | 63,129 | 2.141 | 175,906 | 2,249 |
| 8,000,001–9,000,000 | 137,542 | 0.1375 | 62,712 | 2.193 | 176,401 | 2,432 |
| 9,000,001–10,000,000 | 135,854 | 0.1359 | 62,090 | 2.188 | 176,094 | 2,468 |
| **Total** | **1,333,429** | **0.1333** | **664,579** | **2.006** | **1,749,918** | **22,136** |

The v3 first block reproduces the reported v2 prime, strict-imposter, weak-imposter, and chain totals. All displayed integer block counts sum to their corresponding cumulative figures.

## 6.5 Interpretation of the finite ladder

The strict-imposter density rises cumulatively from 11.0400% to 12.3656% to 13.3343%. Within the last run, the density is higher in the later million-blocks than in the first, although it fluctuates and is not monotonically increasing.

The imposter-to-prime block ratio likewise trends upward, but is not monotone. The final block has a ratio of 2.188; the penultimate block has the maximum displayed ratio, 2.193. Neither should be confused with the cumulative ratio of 2.0064.

Both the rising imposter population per block and the declining prime count over these ten million-blocks contribute to the increasing ratio. The data reject a literal fixed-density or fixed-ratio description over the measured blocks. They do not decide what will happen in arbitrarily distant intervals.

---

# Chapter 7 — Factor anatomy and high-gap structure

## 7.1 What the factor histogram actually measures

Let

$$n=\prod_{i=1}^r p_i^{e_i},$$

where the $p_i$ are distinct primes and each $e_i\ge1$. Then define

$$\omega(n)=r,\qquad \Omega(n)=\sum_{i=1}^r e_i.$$

The supplied scripts produce a dictionary of prime factors indexed by distinct primes. Their printed factor statistic is the length of that dictionary, hence $\omega(n)$, **not** $\Omega(n)$.

This difference is mathematically substantive. A number with $\omega(n)=2$ has exactly two distinct prime factors, but can have more than two prime factors counted with multiplicity; for example, $12=2^2\times3$ has $\omega(12)=2$ and $\Omega(12)=3$. Conversely, a semiprime that is a prime square has $\omega(n)=1$ and $\Omega(n)=2$.

The full population-wide semiprime count cannot be recovered from the displayed distinct-factor histogram alone.

## 7.2 Reported distinct-prime-factor distributions

| $\omega(n)$ among strict imposters | 100,000 [R1] | 1,000,000 [R2] | 10,000,000 [R3] | Share at 10M |
|---:|---:|---:|---:|---:|
| 1 | 52 | 140 | 391 | 0.0293% |
| 2 | 8,651 | 88,639 | 879,926 | 65.9897% |
| 3 | 2,175 | 30,889 | 381,868 | 28.6380% |
| 4 | 162 | 3,852 | 66,877 | 5.0154% |
| 5 | 0 | 135 | 4,279 | 0.3209% |
| 6 | 0 | 1 | 88 | 0.0066% |
| **Total** | **11,040** | **123,656** | **1,333,429** | **100% (rounded)** |

Numbers in the $\omega=1$ row are composite prime powers, including but not restricted to prime squares.

The two-distinct-factor class dominates each scan, but its share declines from 78.3605% at 100,000 to 71.6819% at one million and 65.9897% at ten million. Meanwhile the share with three distinct prime factors grows. This is a finite structural observation, not a proved limiting distribution.

The interpretation that fewer available shortcuts may favor strict imposters is plausible, but the number of nontrivial divisor roots alone cannot decide their relative costs.

## 7.3 Smallest-factor anatomy: the available 100,000 measurement

The v1 log reports the first ten smallest-prime-factor categories among strict imposters:

| Smallest prime factor | Count |
|---:|---:|
| 2 | 674 |
| 3 | 1,899 |
| 5 | 1,195 |
| 7 | 1,131 |
| 11 | 784 |
| 13 | 528 |
| 17 | 214 |
| 19 | 433 |
| 23 | 469 |
| 29 | 314 |

This printed subset is not a complete distribution. At 100,000, exactly 674 reported strict imposters are even, or approximately 6.1051% of that strict-imposter population. The other 10,366 are odd. No corresponding full 10M smallest-factor or parity distribution is present in the supplied material, so no 10M extrapolation is made.

---

# Chapter 8 — Gap distributions and records

## 8.1 Distribution of the positive shortcut margin

| Exact gap $g$ | 100,000 [R1] | 1,000,000 [R2] | 10,000,000 [R3] | Share at 10M |
|---:|---:|---:|---:|---:|
| 1 | 7,552 | 81,394 | 853,970 | 64.0432% |
| 2 | 2,663 | 31,059 | 341,953 | 25.6446% |
| 3 | 708 | 8,990 | 107,504 | 8.0622% |
| 4 | 100 | 1,899 | 24,985 | 1.8737% |
| 5 | 15 | 284 | 4,414 | 0.3310% |
| 6 | 1 | 26 | 526 | 0.0394% |
| 7 | 1 | 4 | 68 | 0.0051% |
| 8 | 0 | 0 | 9 | 0.0007% |
| **Total** | **11,040** | **123,656** | **1,333,429** | **100% (rounded)** |

Each distribution sums to the associated strict-imposter total. Summing the rows for $g\ge2$ and $g\ge3$ exactly reproduces the displayed double- and triple-imposter totals at all three bounds.

At ten million, nearly two thirds of strict imposters win by exactly one leaf. About 35.96% win by at least two and about 10.31% by at least three. Only nine have gap eight.

For the 10M histogram, the consecutive frequency ratios $f(g)/f(g+1)$ are approximately 2.50, 3.18, 4.30, 5.66, 8.39, 7.74, and 7.56. The finite tail falls increasingly steeply through much of the range; the ratios are neither constant nor strictly increasing throughout.

This supports describing the observed tail as steep and non-geometric across the measured bins. It does not establish a geometric or super-geometric asymptotic law, and the extreme bins contain very few observations.

## 8.2 Record-holding strict imposters

The v3 script reports a new record when it encounters a gap strictly greater than all earlier observed gaps, proceeding in increasing integer order. The record ledger is therefore different from a list of the first occurrence of every possible gap.

The existing v3 record output [R3] supplies the factors, their individual costs, and the integer and predecessor costs. The nontrivial shortcut column below is **DERIVED** by applying Theorem 6, not independently measured or rerun.

| First new record $n$ | Factorization | $C(p), C(q)$ | $C(n-1)$ | $C(n)=B(n)$ | $S(n)$ | Record gap |
|---:|---|---|---:|---:|---:|---:|
| 33 | $3\times11$ | 3, 6 | 6 | 7 | 8 | 1 |
| 129 | $3\times43$ | 3, 9 | 8 | 9 | 11 | 2 |
| 517 | $11\times47$ | 6, 10 | 11 | 12 | 15 | 3 |
| 2,209 | $47\times47$ | 10, 10 | 14 | 15 | 19 | 4 |
| 8,257 | $23\times359$ | 8, 14 | 15 | 16 | 21 | 5 |
| 33,793 | $47\times719$ | 10, 16 | 17 | 18 | 25 | 7 |
| 1,241,857 | $863\times1439$ | 16, 18 | 24 | 25 | 33 | 8 |

All seven records displayed in the source are semiprimes, including the prime square $2,209=47^2$. Unlike a claim about the entire $\omega=2$ population, this conclusion follows directly from the explicitly recorded factorizations.

The record jumps from five to seven. This does not mean gap six is absent; the frequency tables report instances of gap six. The record ledger simply does not show the first gap-six integer, because it did not establish a new strict maximum.

Within the reported range, the maximum gap is eight. There is no reported gap of nine or more at or below ten million. Beyond that endpoint, the next record and the possible boundedness or unboundedness of the gap are open.

## 8.3 The gap-eight case

The reported first gap-eight imposter is

$$1,241,857=863\times1439.$$

The logged costs are $C(863)=16$, $C(1439)=18$, and $C(1,241,856)=24$. Thus the prime-shaped root costs

$$B(1,241,857)=25,$$

while the two nontrivial roots have equal costs:

$$C(863)+C(1438)=16+(18-1)=33,$$

$$C(1439)+C(862)=18+(16-1)=33.$$

Accordingly,

$$g(1,241,857)=33-25=8.$$

The equality between the two divisor-root costs follows from the prime entrance theorem. The values of the costs and first-record status depend on the supplied computation; the comparison itself follows arithmetically.

In the direct construction economy, the best factor-based entrance requires eight more unit leaves than the successor entrance, despite the integer possessing a nontrivial factorization.

## 8.4 Recurrent prime factors and the expensive-prime hypothesis

The prime $47$ occurs in three record holders: $517$, $2,209$, and $33,793$. The source reports the following individual prime costs [R3]:

| Prime $p$ | Reported $C(p)$ |
|---:|---:|
| 23 | 8 |
| 47 | 10 |
| 359 | 14 |
| 719 | 16 |
| 863 | 16 |
| 1439 | 18 |

The semiprime theorem isolates a mechanism: increasing the combined factor costs relative to the predecessor cost increases the gap. This is exact.

A stronger statement—that certain primes are systematically expensive relative to all comparable primes, or disproportionately recur in the complete high-gap population—would require a designated normalization and a comparative population study. A discussion in the source mentions a separately computed ranking of $C(p)/\log_2 p$, but no paired implementation or output for that ranking was supplied. Accordingly, no ranking or statistical conclusion from it is claimed here.

---

# Chapter 9 — Consecutive imposters and dependence

## 9.1 Chain definition and cost identity

Define the strict-imposter indicator

$$J(n)=\begin{cases}1,&n\text{ is a strict imposter},\\0,&\text{otherwise}.\end{cases}$$

Define a chain endpoint as an integer $n$ with $J(n-1)=J(n)=1$. The number of chain endpoints at most $N$ is

$$H(N)=\sum_{n=2}^{N}J(n-1)J(n).$$

A run of three consecutive strict imposters contributes two endpoints, not one. The supplied suites count endpoints in precisely this way.

**Theorem 7 — Consecutive entrance identity (PROVED).** If $n-1$ and $n$ are strict imposters, then

$$C(n)=2+C(n-2).$$

More generally, if each of $m+1,\ldots,m+r$ has a minimizing successor root and $m\ge1$, then

$$C(m+r)=C(m)+r.$$

**Proof.** Each step has $C(k)=1+C(k-1)$ by Theorem 5. Iterating these equalities gives the result. $\square$

This identity is exact but does not itself explain how often chains occur.

## 9.2 Chain counts and matching-denominator baselines

Let $r_N=I(N)/N$. Under a simple independent-placement model with common strict-imposter probability $r_N$ at neighboring positions, the approximate joint probability of two strict imposters is $r_N^2$. Conditioned on one number being an imposter, the expected neighboring-imposter fraction is $r_N$.

The two empirical quantities must be kept separate:

$$\text{joint density}=H(N)/N,$$

$$\text{endpoint share among imposters}=H(N)/I(N).$$

Using the existing counts gives:

| Bound | Chain endpoints | Joint density $H/N$ | Independent joint baseline $r_N^2$ | Endpoint share $H/I$ | Independent conditional baseline $r_N$ | Joint suppression factor |
|---:|---:|---:|---:|---:|---:|---:|
| 100,000 | 88 | 0.0880% | 1.2188% | 0.7971% | 11.0400% | 13.85 |
| 1,000,000 | 1,637 | 0.1637% | 1.5291% | 1.3238% | 12.3656% | 9.34 |
| 10,000,000 | 22,136 | 0.22136% | 1.77803% | 1.66008% | 13.33429% | 8.03 |

These are DERIVED ratios, with the common-width $N$ convention used elsewhere. There are $N-1$ adjacencies on $[1,N]$; the difference from dividing by $N-1$ is negligible at these scales and does not alter the comparisons.

At ten million, the observed chain endpoint fraction among strict imposters is approximately 1.66%, while the expected conditional fraction under the homogeneous independence baseline is approximately 13.33%. Equivalently, the observed joint density is 0.22136%, against the joint baseline of approximately 1.77803%.

The simple homogeneous independent-placement prediction therefore overestimates the measured adjacency rate by a factor of approximately eight. Comparing the observed conditional share of 1.66% with the independent *joint* density of 1.78% would compare unlike denominators and produce a false conclusion of agreement.

This is a descriptive rejection of that simple baseline in the finite population, not a formal stochastic significance test or proof of a universal dependence law for a deterministic integer sequence.

## 9.3 The role of parity

Every consecutive pair contains one even and one odd integer. The 100,000 data show that even strict imposters were much less common than odd strict imposters. Consequently, a homogeneous model can exaggerate the expected number of adjacent pairs even if placement within each parity class were independent.

A rough parity-stratified placement baseline at 100,000 uses the supplied even/odd counts of 674 and 10,366:

$$r_{\mathrm{even}}=674/50,000\approx0.01348,$$

$$r_{\mathrm{odd}}=10,366/50,000\approx0.20732.$$

Treating both parity classes as homogeneous and independently placed gives a joint-neighbor benchmark near $r_{\mathrm{even}}r_{\mathrm{odd}}\approx0.002795$, or approximately 0.2795% of positions, before small endpoint refinements.

The measured 0.0880% joint density remains lower, by a factor of roughly 3.18, even under this simplified parity-aware comparison. This is an arithmetic diagnostic of the existing 100k counts, not a new enumeration. It does not control for factorization, local density, or other arithmetic structure. The corresponding 10M parity baseline cannot be evaluated from the available outputs.

## 9.4 Doubled-prime predecessor pattern

The first chain endpoint listed by the v1 output is 3,227, giving the consecutive composites 3,226 and 3,227. The v3 output directly tests the more specific predecessor condition

$$n-1=2p,\qquad p\text{ prime}.$$

It reports 4,567 of the 22,136 chain endpoints satisfying that condition, a share of 20.6% rounded.

The condition $n-1=2p$ is stronger than merely saying $n-1$ is even. Earlier informal commentary blurred these two predicates and extrapolated from a small first-pair sample. The full-range 20.6% measurement does not establish the proportion of chain endpoints with an even predecessor. Nor does it establish that the 20.6% share is enriched relative to a parity- and factor-aware reference class.

The mechanisms governing consecutive strict imposters remain open. The available results show a pronounced discrepancy from the simplest homogeneous placement benchmark, and motivate more structured analyses rather than a premature independence claim.

---

# Chapter 10 — The prime filter and its limits

## 10.1 Candidate sets and exact accounting

There are two prime-shaped filters:

- **Inclusive cost filter:** accept when $C(n)=1+C(n-1)$.
- **Strict root filter:** accept when $M(n)=\{1\}$.

By Theorem 5, their candidate counts are $P+I+W$ and $P+I$, respectively.

Both filters have 100% theoretical prime recall on the stipulated domain: every prime is accepted. Their false positives differ because the inclusive filter accepts both strict and weak imposters, whereas the strict filter excludes the weak class.

The proportion of accepted candidates that are true primes (precision) is

$$\operatorname{Prec}_{\rm inclusive}(N)=\frac{P(N)}{P(N)+I(N)+W(N)},$$

$$\operatorname{Prec}_{\rm strict}(N)=\frac{P(N)}{P(N)+I(N)}.$$

## 10.2 Measured filter quality

| Measure | 100,000 | 1,000,000 | 10,000,000 |
|---|---:|---:|---:|
| True positives (primes) | 9,592 | 78,498 | 664,579 |
| Inclusive false positives | 27,653 | 295,218 | 3,083,347 |
| Inclusive candidates | 37,245 | 373,716 | 3,747,926 |
| Inclusive precision | 25.7538% | 21.0047% | 17.7319% |
| Strict false positives | 11,040 | 123,656 | 1,333,429 |
| Strict candidates | 20,632 | 202,154 | 1,998,008 |
| Strict precision | 46.4909% | 38.8308% | 33.2621% |
| Prime false negatives | 0 | 0 | 0 |

At ten million, approximately 82.27% of the inclusive candidates are composite. Even requiring a uniquely minimizing successor root leaves approximately 66.74% false discoveries among the strict-filter candidates.

The inclusive candidate density, however, changes relatively little over the recorded range: 37.245%, 37.3716%, and 37.47926% of scanned integers. Its precision declines while the underlying prime density declines. These are different measurements.

## 10.3 Interpretation

The prime-shaped criterion functions as a necessary filter, not a primality certificate. Every prime has the specified root phenotype, but composites can share it either strictly or by tie.

The supplied v2/v3 algorithms use sieve-based primality information before classifying the composites and evaluating their relevant entrances. As a result, the experiment measures the discriminative power of the optimal-root phenotype. It does not demonstrate a practical method for finding primes without prior primality or divisor information, nor a computational advantage over a conventional prime sieve.

The mathematical contribution is the classification of construction behavior and the explanation of its divergence from classical primality.

---

# Chapter 11 — Density, asymptotics, and the prediction ledger

## 11.1 The measured finite behavior

The evidence supports three statements over the recorded range:

1. Strict imposters form a substantial fraction of scanned integers, growing in cumulative density from 0.1104 to 0.1333429 across the three bounds.
2. Their cumulative ratio to primes grows from approximately 1.151 to 2.006.
3. Their distribution is neither perfectly flat nor monotone across the displayed blocks.

These findings replace the early suggestion that the ratio had settled near 1.25–1.36. But neither a few stable-looking blocks nor an observed increase establishes a limit.

## 11.2 Theorem 8 — Conditional asymptotic ratio

**Status: CONDITIONAL.**

Suppose there exists a positive real constant $\delta$ for which

$$\lim_{x\to\infty}\frac{I(x)}x=\delta>0.$$

Then

$$\boxed{\frac{I(x)}{\pi(x)}\sim\delta\ln x\ \longrightarrow\ \infty.}$$

**Proof.** The standard prime number theorem gives $\pi(x)\sim x/\ln x$, with $\ln$ the natural logarithm. The assumed positive natural density gives $I(x)\sim\delta x$. Dividing the two asymptotic equivalents proves the asserted ratio. $\square$

This result does not establish its own hypothesis. The present evidence neither proves a positive natural density nor identifies its value. In particular, 0.1333429 is a finite measured density, not an established constant.

Even positive lower density would suffice to force divergence of $I(x)/\pi(x)$, by comparison with the prime number theorem. But no positive lower-density theorem is supplied by the finite computation.

## 11.3 Conditional filter degradation

Suppose additionally that $W(x)/x\to\eta\ge0$. Under $I(x)/x\to\delta>0$,

$$\operatorname{Prec}_{\rm strict}(x)\sim\frac1{\delta\ln x},$$

$$\operatorname{Prec}_{\rm inclusive}(x)\sim\frac1{(\delta+\eta)\ln x}.$$

These statements follow by substituting the assumed densities and the prime number theorem into the precision formulas. Their empirical compatibility with three measured values does not constitute an asymptotic fit or a proof.

The possible limiting densities, rates of convergence, and existence of persistent local fluctuations remain unestablished. A density is bounded between zero and one; any conjecture of continued growth must respect that bound.

## 11.4 Revised research prediction ledger

| Earlier proposal | Status after the existing runs | Basis |
|---|---|---|
| The imposter-to-prime block ratio has plateaued near 1.25–1.36. | Rejected as a description of the measured range. | v3 blocks reach 2.193 and end at 2.188. |
| Strict-imposter density remains flat around 0.124 throughout the next scale. | Rejected as a literal finite-range description; limiting density open. | v3 later blocks reach 0.1375. |
| The gap histogram follows a constant-ratio geometric law. | Revised; finite ratios vary substantially. | The 10M ratios range from approximately 2.50 to 8.39. |
| Gap eight occurs by ten million in a semiprime. | Supported by the reported computation. | First record at 1,241,857. |
| Approximately 95% of chain predecessors are doubled primes. | Rejected for the full-range doubled-prime predicate. | v3 reports 4,567/22,136, approximately 20.6%; even-predecessor share is unmeasured. |
| Consecutive strict imposters behave like homogeneous independent placements. | Rejected as a quantitative finite baseline. | Joint density 0.22136% versus 1.77803% at 10M. |
| Factor-cost competition contributes to the semiprime imposter mechanism. | Proved as an exact margin identity. | Theorem 6. |
| A few primes are systematically expensive across the complete population. | Open as a comparative empirical claim. | Individual costs and repeated records are supplied; full comparative ranking is not. |
| The imposter-to-prime ratio grows like $\ln x$. | Conditional on positive natural density; observed direction consistent. | Theorem 8 and finite ladder. |
| Prime-shaped precision decays as $1/\ln x$. | Conditional density result; no asymptotic fit established. | Chapter 11.3 and measured precision decline. |

---

# Chapter 12 — Evidence audit, reproducibility, and boundaries

## 12.1 Corrections to the exploratory record

The source transcript contains early exploratory discussions and several incompatible drafts. This consolidated dissertation repairs the following specific issues:

1. **Gap domain:** both $d>1$ and $d<n$ are required for the nontrivial shortcut minimum.
2. **Root uniqueness:** unique minimizing root does not mean unique complete minimizing tree.
3. **Factor counting:** the code uses $\omega$, the number of distinct prime factors, not $\Omega$. The 879,926 cases with two distinct factors are not asserted to be 879,926 semiprimes.
4. **Even shortcut cost:** $C(2)=2$, rather than one. The even-imposter inequalities in Chapter 4 use the correct cost.
5. **Chain denominators:** the joint and conditional frequencies are compared to their corresponding baselines. The final contrary exploratory suggestion of independence is not retained.
6. **Chain anatomy:** a doubled-prime predecessor is not synonymous with an even predecessor. Only the former is measured to 10M.
7. **v1 transcription:** the original 40,001–50,000 prime count is 930, not 925. The ratio 1,106/930 rounds to 1.189.
8. **v3 transcription:** the original 4,000,001–5,000,000 ratio is 2.058 at the displayed precision, not 1.631. It follows from 134,506/65,367.
9. **Record interpretation:** the absence of a gap-six record does not mean gap-six imposters are absent.
10. **Ratio scope:** the final v3 block ratio (2.188), highest displayed v3 block ratio (2.193), and cumulative ratio (2.0064) are distinct.
11. **Filter precision:** the inclusive denominator is primes plus strict imposters plus weak imposters. False positives are the two composite classes, not missed primes.
12. **Early samples:** incompatible informal counts below 1,000 (76 versus 77 strict imposters) are not promoted to canonical results because no matching authoritative execution table was supplied for that range.

All quantitative conclusions in this dissertation are taken from the existing structured evidence or derived explicitly from it. The arithmetic reconciliation includes cross-checks of block totals, the gap and distinct-factor histogram totals, nested gap classes, candidate-filter counts, and the semiprime record margins. Every reported cumulative and block total used in these checks reconciles with the corresponding supplied values.

## 12.2 Claim-to-evidence register

The original material is the supplied source transcript, `Pasted text(3).txt`, containing the prior exploratory discussion, three Python implementations, v1/v3 output, a v2 pairing excerpt, and the later audit exchange. The line references below identify locations in that supplied text. The named runs are retained without alteration.

| Evidence ID | Original location | Supports |
|---|---|---|
| [S1] | Lines 127–237 | v1 source: recurrence, factorization and 100k classification. |
| [R1] | Lines 243–271 | Original 100k output: totals, initial lists, gap and distinct-factor histograms, smallest-factor subset, block table. |
| [S2] | Lines 277–401 | v2 source: smallest-prime-factor sieve, cost recurrence, gap records, chain and block classification. |
| [R2] | Lines 788–823 | Supplied v2 log pairing excerpt: 1M totals, gap and distinct-factor histograms, record table, block table. The full standalone v2 execution output is not present in the supplied transcript. |
| [S3] | Lines 494–613 | v3 source: 10M recurrence, record-factor costs, chain doubled-prime condition, block table. |
| [R3] | Lines 619–662 | Original 10M output: cumulative and block totals, gaps, factor anatomy, record costs and doubled-prime chain measurement. |
| [A1] | Lines 668–724 | Prior draft and initial gap/chain-denominator corrections; interpretive claims audited in this dissertation. |
| [A2] | Lines 733–974 | Earlier companion pairing and subsequent audit exchange, including transcription discrepancies and the conflicting chain interpretation. |

The primary v1 and v3 output passages take precedence over later transcriptions when they disagree. For v2, the reported runtime and detailed block, gap, factor, and record data rely on the furnished excerpt. The v3 first million-block corroborates the headline v2 counts but does not independently corroborate every v2 row or every v2 histogram bin.

The existing output artifact filenames are documented in Chapter 5. Their JSON contents and separate source-file hashes were not supplied as companion bytes, so no hashes, additional extraction results, or artifact-integrity certifications are asserted.

## 12.3 Limitations

- No Python script was newly executed, changed, or authored for this dissertation.
- Existing scripts and reported outputs were inspected and reconciled, not independently reproduced.
- The proof of the recurrence establishes its mathematical correctness, not external certification of each software implementation or its historical run.
- There is no Lean proof or other proof-assistant certificate accompanying this dissertation.
- The reported histograms and records are finite through $10^7$. No result is inferred for every larger integer merely from those measurements.
- The population-wide $\Omega$ distribution, exact semiprime share, 10M smallest-factor or parity distribution, and full expensive-prime ranking are not present in the available evidence.
- An exact natural density, the existence of infinitely many strict imposters, and the boundedness of their gaps are unproved here.
- The simple chain baselines do not control for every arithmetic source of dependence.
- No novelty or priority claim regarding existing number-theoretic literature or other integer-complexity models is made without a separate literature review.

## 12.4 Open problems

The resulting framework identifies several mathematically distinct directions for future inquiry. These are research questions, not requirements for completion of the present dissertation.

1. **Infinitude:** Are there infinitely many strict Shift-imposter primes? Can one prove an infinite family or establish a positive lower density?
2. **Density:** Does $I(x)/x$ converge? If so, what determines the limit? Do strict and weak populations have separate natural densities?
3. **Extreme margin:** Is the strict-imposter gap unbounded? Where does the first gap-nine case occur?
4. **Multiplicative anatomy:** How do the true multiplicity count $\Omega(n)$, divisor count, smallest prime factor, and prime-power exponents influence the probabilities of strict and weak classification?
5. **Semiprime cost landscape:** Which structural properties of $p,q$ and $pq-1$ make $C(p)+C(q)-C(pq-1)-2$ large? Can inequalities on the prime surplus costs produce provable families?
6. **Chains:** What arithmetic constraints determine adjacency frequencies and possible run lengths? How much suppression remains after parity, boundary, and local-density conditioning?
7. **Independent verification:** Can a separate implementation of the recurrence and a formal verification of its theoretical foundations reproduce the supplied classifications?

---

# Chapter 13 — Conclusion

The strict Shift-imposter prime framework begins with a deceptively simple competition: is the cheapest way to construct an integer to increment its predecessor, or to exploit a nontrivial divisor?

For ordinary primes, that competition is absent. They have only one possible Shift root, and so the successor entrance is forced. Composites have additional root choices; nevertheless, an alternative root may cost more leaves rather than fewer. This is the precise origin of the strict and weak imposter classes.

The mathematical foundations establish an exact cost recurrence, the equivalence between primality and a singleton admissible root menu, and the failure of the converse when only optimizing roots are retained. The signed margin separates composites into three exhaustive classes, while the semiprime identity exposes a quantitative mechanism behind factor-cost competition. Powers-of-two bounds and consecutive-chain equalities further connect the phenomenon to the existing Shift Arithmetic construction framework.

The supplied computational evidence shows that strict imposters are not isolated curiosities. By ten million, their reported number exceeds 1.33 million, more than twice the reported prime population cumulatively. The observed maximum gap rises to eight, and all displayed increasing gap records arise from semiprimes, including one prime square. A further 1.75 million weak imposters tie the prime-shaped root with at least one nontrivial divisor root. The same evidence shows why the optimal-root phenotype cannot serve as a sufficient test for primality.

The distinction is conceptual as well as quantitative: **primality concerns the existence of a factorization, while Shift-imposter status concerns the relative economy of available constructions**. Two integers with fundamentally different divisibility structures can share the same uniquely optimal entrance.

The precise density law, extreme-gap behavior, and adjacency mechanism are unresolved. The achievement of the current work is therefore not an asymptotic theorem or a new primality algorithm, but a rigorously defined composite classification, a set of exact mathematical explanations, and a reconciled finite census that makes the next analytical questions explicit.

The Shift Arithmetic Imposter Prime Framework can now stand as a self-contained extension of the Zer00logy research series, using the three existing computational runs as its evidence base.

---

**End of dissertation.**  
**Stacey Szmy — Zer00logy / Zero-ology**  
**December 21, 2026**

Szmy, S., with Meta Llama (AI Assistant Co-Author) and Google Gemini (AI Assistant Co-Author) and OpenAI ChatgGPT(AI Assistant Co-Author)and DeepSeek(AI Assistant Co-Author). copyright Zero-ology / Zer00logy. 2025-2026.
