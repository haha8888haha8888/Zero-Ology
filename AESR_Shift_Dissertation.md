# AWAKE ERDŐS STEP RESONANCE — SHIFT ARITHMETIC DISSERTATION

## Budget-Constrained Prime-Residue Coverage, Exact Conditional Repair, and the 65-Integer CRT Witness

**Framework and author:** Stacey Szmy (Zer00logy / Zero-ology), Toronto, Canada  
**AI analytic co-contributor (V03):** OpenAI ChatGPT  
**Historical AESR V02 co-contributors:** xAI Grok, Google Gemini, Microsoft Copilot, OpenAI ChatGPT  
**Edition:** AESR V03 — Sectors 72–77  
**Date:** December 21, 2026  
**Repository:** [Zer00logy](https://github.com/haha8888haha8888/Zer00logy)  
**Copyright:** Stacey Szmy / Zero-ology / Zer00logy, 2026  
**Companion suite:** `AESR_V03_Shift_Arithmetic_Suite.py`

---

## Abstract

The Awake Erdős Step Resonance (AESR) framework investigates the construction of consecutive integer intervals with prescribed distinct-prime-factor coverage under a finite prime-assignment budget. This dissertation introduces the V03 Shift Arithmetic experimental companion, a reproducible standard-library Python implementation integrating the Chinese remainder theorem (CRT), the Plot Limits / Allowances Equation (PLAE) budget concept, a deterministic greedy residue selector, an independently defined Shift Arithmetic expression-cost tie-breaker, and an exact conditional repair theorem.

For the first 200 primes, a budget of 40 assigned primes, a required minimum of two distinct assigned prime divisors per integer, and interval lengths tested from 1 through 100, both the ordinary AESR greedy method and the Shift-guided variant construct a verified interval of 65 consecutive positive integers. The disjoint-allocation baseline reaches length 20 and the single-seed random control reaches length 10. The deterministic constructions therefore attain 3.25 times the baseline length at the identical assignment cap. The two methods produce distinct explicit 69-digit starting integers, with exact divisibility certificates included below.

The Shift-guided method matches, but does not outperform, the ordinary greedy method in maximum verified interval length in this execution. No global optimality, improvement over all classical CRT constructions, asymptotic theorem, or resolution of Erdős problem #452 is claimed. The exact repair result is a theorem conditional on a fixed base of assigned residues and on the remaining primes being at least the interval length; the 65-integer result is a finite computational certificate. The V02 cost-normalized comparison remains undetermined. The experiment separates rigorously proven construction guarantees from heuristic selection, numerical reference ratios, and historical research motivation.

**Keywords:** AESR, Shift Arithmetic, PLAE, Chinese remainder theorem, prime factors, constrained covering, greedy algorithms, exact repair, finite computational verification.

---

## 1. Research lineage and scope

AESR V03 is an experimental successor to the Awake Erdős Step Resonance V02 framework, which pursued high-prime-factor intervals using step-resonance CRT constructions and included Step Logic, PAP resonance, DAA selection, and PLAE bounds. V03 does not automatically certify the earlier suite or reproduce every component of it. Rather, it isolates a precisely defined finite problem so that its hypotheses, constraints, and numerical conclusions are independently auditable.

The present companion combines three strands:

1. **CRT construction:** simultaneously impose one residue condition for each assigned prime and recover a positive integer realizing all imposed conditions.
2. **PLAE constraint accounting:** specify the available prime pool, the number of base assignments, and the maximum permitted total assignments before evaluating success. The V03 cost ledger counts assigned primes; it is not a full implementation of all PLAE operational rules.
3. **Shift Arithmetic:** use a recursively defined expression-complexity function to resolve otherwise equal residue-selection scores.

The ordinary greedy method and the Shift variant use identical prime pools, budgets, and coverage targets. The latter changes tie resolution, not the underlying CRT or divisibility law. Assigning a prime to multiple offsets through its periodic residue class remains a standard arithmetic consequence, not a new property of primes.

### 1.1 Evidence classification

- **PROVED:** the CRT realization argument, the Shift leaf-cost recurrence under its stated expression grammar, the conditional singleton-repair minimum, and the disjoint-allocation guarantee.
- **EXACT COMPUTATIONAL:** the reported integer CRT certificates, forced coverage counts, verified lengths, and assignment counts for the tested constructions.
- **NUMERICAL REFERENCE:** the logarithmic proxy and associated ratios, evaluated in floating-point arithmetic.
- **HEURISTIC / EXPERIMENTAL:** greedy residue choices, Shift cost as a tie-breaker, and the seeded random comparison.
- **UNDETERMINED:** global optimum, V02 cost-normalized comparison, general Shift superiority, and asymptotic consequences.

The word *verified* throughout the dissertation means exact integer checks in the companion implementation or in the independent witness verifier, unless explicitly identified as a mathematical proof. It does not imply a Lean or other proof-assistant certification of this suite.

## 2. Formal finite coverage model

Let $p_1<p_2<\cdots<p_m$ be the first $m$ primes, and let

$$
\mathcal P_m=\{p_1,\ldots,p_m\},\qquad J_L=\{0,1,\ldots,L-1\}.
$$

A residue assignment is a function $a:S\to\mathbb Z$, with domain $S\subseteq\mathcal P_m$, such that $0\le a(p)<p$.

Each assignment imposes

$$
N\equiv a(p)\pmod p.
$$

Because $p\mid (N+j)$ exactly when $j+a(p)\equiv0\pmod p$, define the forced coverage at offset $j$ by

$$
v_a(j)=\sum_{p\in S}\mathbf 1_{\{j+a(p)\equiv0\pmod p\}}.
$$

For an integer $k\ge1$, a construction is feasible under cap $T$ if

$$
|S|\le T,\qquad \min_{j\in J_L} v_a(j)\ge k.
$$

Let $\omega(n)$ denote the number of distinct prime divisors of $n$. Every such feasible construction guarantees

$$
\omega(N+j)\ge v_a(j)\ge k\quad(0\le j<L).
$$

No complete factorization of any interval integer is required: the explicitly verified distinct divisors alone certify the inequality.

Define the total remaining deficit

$$
D(a)=\sum_{j=0}^{L-1}\max\{0,k-v_a(j)\}.
$$

Then $D(a)=0$ is equivalent to complete forced $k$-coverage.

### 2.1 PLAE prime-budget ledger

V03 uses the following explicit resource parameters:

- $m$: number of primes available in the candidate pool;
- $B$: number of primes assigned in the initial base;
- $T$: maximum number of permitted assigned primes, including repair;
- $L$: requested interval length;
- $k$: minimum distinct assigned divisors required at every offset.

The admissible accounting constraints are $1\le B\le T\le m$, with all pool primes smaller than $L$ assigned in the initial base. The base in the implementation is the first $B$ primes. In the reported execution, $B=T=40$; therefore no additional repair assignments are permitted under the active cap.

## 3. CRT realization theorem

**Theorem 1 (exact realization).** Every residue assignment over a finite nonempty set of distinct primes has a positive integer representative $N$ for which each forced contribution in the coverage vector corresponds to a genuinely dividing prime.

**Proof.** Let

$$
M=\prod_{p\in S}p.
$$

The moduli in $S$ are pairwise coprime. The Chinese remainder theorem gives a unique $r$ modulo $M$ satisfying

$$
r\equiv a(p)\pmod p \quad \text{for every }p\in S.
$$

Choose $0\le r<M$, then set $N=M+r>0$. Since $M\equiv0\pmod p$, the integer $N$ satisfies the same residue conditions. For every offset $j$, divisibility $p\mid(N+j)$ is equivalent to $j+a(p)\equiv0\pmod p$. Summing these exact indicator identities produces $v_a(j)$. The claimed prime factors are distinct, so $\omega(N+j)\ge v_a(j)$. QED.

All $N+tM$, for nonnegative integers $t$, preserve the same forced coverage. This proves infinitely many representatives of any *fixed* certified interval length and fixed $k$, not an increasing-length or variable-threshold result.

### 3.1 Certificate verification

The suite constructs $r$ and $M$ by incremental CRT using exact Python integers. It verifies every modular congruence, recomputes divisibility for every interval offset, and checks that the observed coverage over the entire candidate pool is at least the forced coverage. Only forced coverage is used for the primary success criterion; incidental divisors do not substitute for a budgeted assignment.

## 4. Shift Arithmetic: expression-complexity layer

Shift Arithmetic defines an operation on positive integers by

$$
a\star b=a(b+1).
$$

For V03, expressions are finite ordered binary trees with each leaf labeled $1$ and each internal node labeled $\star$. Let $C(n)$ be the minimum number of leaves needed to evaluate to $n$. In particular, $C(1)=1$. The integer $0$ is not a valid expression value in this particular positive-integer grammar; the array sentinel `C[0]=0` in the code has no role in the recurrence.

**Theorem 2 (Shift cost recurrence).** For $n\ge2$,

$$
C(n)=\min_{\substack{d\mid n\\1\le d<n}}\left(C(d)+C(n/d-1)\right).
$$

**Proof.** At the root of an expression for $n>1$, write $n=a\star b=a(b+1)$, where $a,b\ge1$. Then $a=d$ is a proper divisor of $n$ and $b=n/d-1$. Both operands are positive and strictly smaller than $n$, so every such root has leaf cost at least $C(d)+C(n/d-1)$. Conversely, for each proper divisor $d$, concatenate minimal expression trees for $d$ and $n/d-1$ under a new Shift root, producing $n$ at exactly the stated total leaf cost. Taking the minimum proves equality. Existence follows inductively from $n=1\star(n-1)$. QED.

For primes $q$, the only proper divisor is 1, so $C(q)=1+C(q-1)$. The implementation computes the recurrence by increasing integer order and asserts two regression values, $C(23)=8$ and $C(94)=11$.

### 4.1 Deterministic residue scores

For each successive base prime $p$, choose a representative offset $t\in\{0,\ldots,\min(p,L)-1\}$, imposing $a(p)=-t\bmod p$. Its hit set is

$$
H_{p,t}=\{j\in J_L:j\equiv t\pmod p\}.
$$

The primary greedy score is the number of currently deficient positions covered:

$$
G(p,t)=\sum_{j\in H_{p,t}}\mathbf 1_{\{v_a(j)<k\}}.
$$

The secondary score is their total current deficit:

$$
Q(p,t)=\sum_{j\in H_{p,t}}\max(0,k-v_a(j)).
$$

Ordinary AESR chooses the lexicographic maximum of

$$
(G,Q,0,-t).
$$

The Shift variant instead chooses the lexicographic maximum of

$$
(G,Q,-C(t+1),-t).
$$

Thus both methods prioritize immediate coverage and then existing deficit. Shift Arithmetic operates solely as an expression-cost tie-breaker before the final offset-order tie-break. It does not replace modular arithmetic, determine primality, or measure the number of assigned primes. In particular, the prime cap is not a cap on the sum of Shift leaf costs.

## 5. Exact conditional repair theorem

Let $a_0$ be a fixed base assignment on $B$ primes. Let $F=\mathcal P_m\setminus\operatorname{dom}(a_0)$ be the unassigned primes, and suppose

$$
p\ge L\quad\text{for every }p\in F.
$$

Let $D=D(a_0)$.

**Theorem 3 (singleton repair).** With all original residue assignments held fixed, complete forced $k$-coverage is achievable using the remaining primes if and only if $D\le |F|$. Whenever repair is achievable, its exact minimum number of additional prime assignments is $D$. With total cap $T$, feasibility is equivalent to

$$
D\le\min\{|F|,T-B\}.
$$

**Proof — necessity.** Any residue class modulo a remaining prime $p\ge L$ can hit at most one offset in a length-$L$ interval: two distinct offsets differ by at most $L-1<p$ and cannot be congruent modulo $p$. Each new prime therefore reduces the total deficit by at most one, so completing a deficit of $D$ requires at least $D$ new distinct prime assignments.

**Proof — sufficiency.** Form a multiset of deficit offsets, repeating each $j$ exactly $\max(0,k-v_{a_0}(j))$ times. Its cardinality is $D$. If at least $D$ distinct remaining primes are available and the budget permits $D$ assignments, pair each occurrence with a distinct free prime $p$ and assign $a(p)=-j\bmod p$. Each assignment repairs one required deficit unit. All original congruences remain unchanged, all additional primes are distinct, and Theorem 1 realizes the completed assignment. The lower bound is thus attained. QED.

The exact conditional minimum total cost is $B+D$ whenever enough free primes exist. If not, no repair using only those primes exists. If a prime smaller than $L$ remains free, the unit-repair lower bound need not hold because one prime may cover multiple deficient positions.

### 5.1 Repair ordering and scope

The Shift mode optionally orders deficit occurrences by $(C(j+1),j)$ before repair. Under the theorem's assumptions, changing this order cannot reduce the minimum number $D$ of assignments. It may change which primes are associated with which offsets and consequently the CRT witness.

The reported run uses $B=T=40$, so successful base constructions require $D=0$; positive deficits generate infeasibility under that cap. Their conditional repair minima are still computed, but no positive-cost repair is performed in this particular execution. The theorem is not a global minimum across alternative base assignments, prime subsets, or larger search spaces.

## 6. Controls and numerical reference

### 6.1 Disjoint-allocation baseline

A sufficient construction for length $L$ at level $k$ assigns $k$ distinct primes exclusively designated for each offset, using $kL$ distinct primes in total. For each designated prime $p$, impose the residue $-j\bmod p$ for its designated offset. The CRT guarantees the required distinct divisors at every position; incidental hits at other offsets are harmless.

Under $T=40$ and $k=2$, this particular recipe can cover at most

$$
L_{\mathrm{disjoint}}=\left\lfloor\frac{T}{k}\right\rfloor=20.
$$

This is a baseline construction, not a universal bound on classical CRT methods or classical number theory. The greedy method benefits from allowing a single residue condition to contribute to multiple offsets.

### 6.2 Random control

The random control uses the same first $B$ primes but selects one of the candidate representative offsets uniformly at random at each assignment step. The random-number generator is reset to seed 452 for each length. This is one deterministic seeded control trajectory per length, not a Monte Carlo study of typical random performance.

### 6.3 Baseline provenance: Sector 72

Let

$$
P_m=\prod_{i=1}^{m}p_i,\qquad
B_m=\frac{\log P_m}{(\log\log P_m)^2},\qquad
\sigma_{\mathrm{proxy}}(L)=\frac{L}{B_m}.
$$

All logarithms are natural. Here $B_m$ is an asymptotic-form numerical reference used as a normalization in V03; it is not established here as a finite maximum or guarantee for this budgeted fixed-$k$ experiment.

| Quantity | V03 value |
|---|---:|
| Legacy proxy $510/(\log510)^2$ | 13.121375236 |
| Candidate pool $m$ | 200 |
| $\log P_m$ | 1180.522344031 |
| Corrected reference $B_m$ | 23.592796885 |
| Legacy ratio at $L=30$ | 2.286345712 |
| Corrected ratio at $L=30$ | 1.271574547 |

The corrected reference uses the actual 200-prime candidate pool, whereas the witness modulus uses the primes actually assigned, only 40 in the default execution. These are distinct products. The ratio is descriptive and must not be interpreted as a certified violation of an asymptotic bound, an improvement factor over every classical construction, or a theoretical threshold. The separate ratio $65/20=3.25$ compares the two implemented finite constructions directly.

## 7. Computational experiment: Sectors 73–77

The V03 suite was executed as a standalone Python program without modifying its saved source.

| Parameter | Setting |
|---|---:|
| Candidate primes $m$ | 200 |
| Largest candidate prime | 1223 |
| Minimum coverage $k$ | 2 |
| Base assignments $B$ | 40 |
| Total prime cap $T$ | 40 |
| Largest assigned base prime | 173 |
| Tested lengths | 1–100 |
| Random seed | 452 |
| Python exit status | 0 |
| Observed wall time | 0.824 s |

The legacy 40-prime study cap is respected. Since the next prime after the 40-prime base is 179, the singleton-repair hypothesis is satisfied throughout the tested range $1\le L\le100$.

### 7.1 Selected deficits

Each deficit is the exact conditional minimum number of additional assignments required to complete the fixed base, provided sufficient free primes exist. A value of zero is a pass at cap 40.

| Length $L$ | Disjoint recipe cost | AESR greedy deficit | Shift deficit | Seeded random deficit |
|---:|---:|---:|---:|---:|
| 1 | 2 | 0 | 0 | 0 |
| 20 | 40 | 0 | 0 | 6 |
| 30 | Not within cap | 0 | 0 | 13 |
| 34 | Not within cap | 0 | 0 | 16 |
| 35 | Not within cap | 0 | 0 | 16 |
| 50 | Not within cap | 0 | 0 | 23 |
| 65 | Not within cap | 0 | 0 | 31 |
| 66 | Not within cap | 4 | 4 | 31 |
| 75 | Not within cap | 6 | 6 | 39 |
| 100 | Not within cap | 18 | 18 | 52 |

Rows 20, 65, and 66 are recovered from the machine-generated evidence in addition to the console's selected rows. The base is reconstructed separately for each length; the $L=66$ deficit does not prove that every length-65 witness needs four extra assignments to extend by one position.

### 7.2 Verified maxima within the tested range

| Evaluated construction | Maximum successful $L$ | $\sigma_{\mathrm{proxy}}$ | Integer target $L\ge35$ |
|---|---:|---:|---|
| Disjoint allocation | 20 | 0.847716 | Not attained |
| AESR greedy | **65** | **2.755078** | Attained |
| Shift Arithmetic | **65** | **2.755078** | Attained |
| Seeded random | 10 | 0.423858 | Not attained |

The deterministic construction gains 45 offsets over the disjoint baseline:

$$
65-20=45,\qquad \frac{65}{20}=3.25,\qquad
\frac{65-20}{20}\times100\%=225\%.
$$

This is a 225% increase relative to the implemented disjoint-allocation baseline, not a comparison against the strongest possible classical construction.

The Shift maximum minus the ordinary greedy maximum is

$$
\Delta L_{\mathrm{Shift}}=65-65=0.
$$

Accordingly, Shift guidance is compatible with the best verified greedy length at this cap, but does not establish an improvement over greedy selection in this experiment.

### 7.3 Conditional cost frontier

For a feasible fixed base with enough unused primes, define $T_L=B+D(a_L)$. The implementation constructs separate conditional-cost data for greedy, Shift and random selection and retains nondominated pairs $(L,T_L)$, maximizing length while minimizing assignment cost. Infeasible points above the active cap are retained as hypothetical conditional costs rather than counted as successful constructions at cap 40.

For the deterministic methods, the length-65 conditional cost is 40; at lengths 66, 75, and 100 the recorded conditional costs are 44, 46, and 58, respectively. For the seeded random construction at length 100 it is 92. These values do not establish global optima or certify that those larger lengths were actually constructed under the active 40-prime cap.

## 8. Explicit integer certificates

The assigned set at $L=65$ is the first 40 primes:

```text
2, 3, 5, 7, 11, 13, 17, 19, 23, 29,
31, 37, 41, 43, 47, 53, 59, 61, 67, 71,
73, 79, 83, 89, 97, 101, 103, 107, 109, 113,
127, 131, 137, 139, 149, 151, 157, 163, 167, 173
```

The shared CRT modulus $M$ is

```text
166589903787325219380851695350896256250980509594874862046961683989710
```

**Certificate A — ordinary AESR greedy:**

```text
306448313546479779869442392363351683349344839178731865035146333203734
```

**Certificate B — Shift Arithmetic:**

```text
189808355389255437321924468357519125589562247060476844344286511984234
```

Writing these integers as $N_A$ and $N_B$, respectively, the exact claim is

$$
\forall j\in\{0,\ldots,64\}:\quad
\omega(N_A+j)\ge2\quad\text{and}\quad\omega(N_B+j)\ge2.
$$

More strongly, the two distinct factors at every offset can be found inside the listed 40-prime set. Both starting integers have 69 digits. Exact divisibility verification gives the following forced-coverage histograms:

| Distinct assigned prime factors | AESR greedy: offsets | Shift: offsets |
|---:|---:|---:|
| 2 | 61 | 59 |
| 3 | 2 | 5 |
| 4 | 0 | 0 |
| 5 | 2 | 1 |
| Total offsets | 65 | 65 |

Both have minimum forced coverage 2. The differing distributions and starting integers demonstrate that the tied lengths correspond to distinct residue constructions, not an assertion that the two algorithms produce identical evidence.

### 8.1 Standalone exact witness verifier

The following short Python program requires no dependencies. It reconstructs the forced divisibility counts directly from the displayed integers rather than calling the AESR construction routines.

```python
from collections import Counter
from math import prod

P = (
    2, 3, 5, 7, 11, 13, 17, 19, 23, 29,
    31, 37, 41, 43, 47, 53, 59, 61, 67, 71,
    73, 79, 83, 89, 97, 101, 103, 107, 109, 113,
    127, 131, 137, 139, 149, 151, 157, 163, 167, 173
)
M = 166589903787325219380851695350896256250980509594874862046961683989710
N_A = 306448313546479779869442392363351683349344839178731865035146333203734
N_B = 189808355389255437321924468357519125589562247060476844344286511984234

assert len(P) == len(set(P)) == 40
assert all(p > 1 and all(p % d for d in range(2, p)) for p in P)
assert prod(P) == M

for name, N, expected in (
    ("AESR greedy", N_A, {2: 61, 3: 2, 5: 2}),
    ("Shift", N_B, {2: 59, 3: 5, 5: 1}),
):
    assert M <= N < 2 * M
    coverage = [sum((N + j) % p == 0 for p in P)
                for j in range(65)]
    assert min(coverage) == 2
    assert dict(Counter(coverage)) == expected
    print(name, "PASS", "L =", len(coverage),
          "floor =", min(coverage),
          "histogram =", dict(sorted(Counter(coverage).items())))
```

Expected result:

```text
AESR greedy PASS L = 65 floor = 2 histogram = {2: 61, 3: 2, 5: 2}
Shift PASS L = 65 floor = 2 histogram = {2: 59, 3: 5, 5: 1}
```

This verifier certifies existence of the two intervals. To reproduce the search maxima and conditional frontier, run the full companion suite.

## 9. Limitations and interpretation: Erdős motivation

The V03 construction tests a fixed integer threshold $k=2$. It does not establish a result requiring the number of distinct prime factors to grow with the magnitude of the integer. In particular, the suite separately records whether its pool-observed prime-factor counts satisfy the strict reference threshold $\log\log(N+j)$ throughout an interval.

At the two length-65 witnesses, the values of $\log\log N$ are approximately 5.060667 and 5.057625, respectively. Both pool-observed coverage minima are 2, and the implemented strict-log-log check returns False for both certificates. Additional factors outside the candidate pool are not ruled out by these checks; however, the V03 data do not certify the stronger condition. Erdős problem #452 remains historical motivation rather than a solved problem within this study. No independently sourced statement or proof of that problem is supplied here.

Additional limitations:

1. **Finite search:** Length 65 is the maximum found by each stated deterministic method over lengths 1–100, not a proven upper bound even for the fixed instance. A different residue search may do better.
2. **Conditional exactness:** Singleton repair is optimal only after fixing the initial base assignment and requiring all free primes to be at least $L$.
3. **Shift ablation:** Equal maximum lengths provide no demonstrated length advantage of the Shift tie-breaker over ordinary greedy selection.
4. **Random control:** Only seed 452 was used. A multi-seed distribution is required for statistical comparison.
5. **Proxy normalization:** The pool-based logarithmic ratio is not an independently proven finite upper bound or a cost-normalized comparison with V02.
6. **Historical comparison:** The archived V02 base and cost are not certified by the companion, so the V02 cost-normalized verdict is UNDETERMINED.
7. **Novelty:** Standard CRT realization, greedy covers, and elementary counting arguments are not claimed as newly discovered mathematics. The contribution of the dissertation is their explicitly specified integration, exact certificate, and reproducible comparative study under the AESR/Shift framework.
8. **Runtime:** The wall time is an observation in the execution environment, not a machine-independent performance guarantee.

## 10. Reproduction and audit trail

The Python suite requires only the standard library. From a terminal in the directory containing the source:

```bash
python3 AESR_V03_Shift_Arithmetic_Suite.py --m 200 --k 2 --base 40 --cap 40 --max-length 100 --seed 452 --out AESR_V03_results
```

In a hosted notebook, after uploading the file, use a separate shell command cell to invoke the script, rather than pasting the argparse entry point directly into a kernel cell:

```python
!python AESR_V03_Shift_Arithmetic_Suite.py --m 200 --k 2 --base 40 --cap 40 --max-length 100 --seed 452 --out AESR_V03_results
```

The notebook syntax is specific to IPython-compatible notebooks. The standalone suite avoids the kernel's extra command-line arguments.

### 10.1 Companion artifacts

- `AESR_V03_Shift_Arithmetic_Suite.py`: deterministic construction, cost recurrence, CRT verification, and experimental runner.
- `AESR_V03_Run_Log.txt`: original successful run output and wall-time observation.
- `frontier.csv`: per-length costs and feasibility values for the three base methods, with disjoint control cost where available.
- `evidence.json`: complete configuration, prime pool, per-length residue systems, coverage vectors, witness integers, conditional costs, and nondominated frontiers.
- `AESR_V03_Results.zip`: archive containing the run log, frontier CSV, and evidence JSON.

Source identity for the executed suite (SHA-256):

```text
4f2b55a9549f35ec067c61c233f1bd75c9769b3aea29e8716430120d8a6e218a
```

### 10.2 Future audit programme

A subsequent investigation should distinguish new results from the locked V03 baseline by recording parameters and source identity for every run. Suitable future directions are (i) exact or bounded optimization over alternative residue systems; (ii) a multi-seed random comparison; (iii) positive repair budgets with $B<T$; (iv) experiments over varying $m,k,B,T$; (v) a dedicated Shift ablation using matched parameters; (vi) explicit normalization against the actual witness modulus; and (vii) formalization of the conditional repair theorem in Lean. Any investigation of magnitude-dependent prime-factor thresholds requires a separate success criterion and a dedicated audit.

## 11. Conclusion

The AESR V03 Shift Arithmetic companion demonstrates an auditable synthesis of modular coverage, constrained assignment, exact conditional repair, and expression-complexity-guided selection.

Its central verified result is two distinct length-65 intervals, each certified through at most 40 assigned distinct primes, with at least two assigned prime divisors at every offset. The result improves the length of the implemented disjoint-allocation construction by a factor of 3.25 at the same cap. The Shift variant ties the ordinary greedy maximum; the evidence therefore supports reproducible compatibility, not unique superiority.

The resulting finite CRT certificates, with proof of the conditional repair theorem and explicit access to the machine-generated evidence, provide a clean baseline for further research. The framework's value at this edition is not a claimed resolution of a famous open problem, but a disciplined separation of exact existence, conditional optimality, heuristic exploration, and unproven generalization.

**AESR V03 research verdict:**

- CRT realization: **PROVED**.
- Shift expression-cost recurrence: **PROVED**.
- Fixed-base singleton repair minimum: **PROVED CONDITIONALLY**.
- Length 65 at cap 40 and fixed $k=2$: **EXACTLY VERIFIED**.
- Shift improvement over ordinary greedy: **NONE OBSERVED**.
- Global maximum and V02 cost-normalized comparison: **UNDETERMINED**.
- Erdős problem #452: **NO SOLUTION CLAIMED**.

---

## References and lineage

1. Szmy, Stacey, with xAI Grok, Google Gemini, Microsoft Copilot and OpenAI ChatGPT. *Awake Erdős Step Resonance Framework V02.00 (AESR) + Import Law Tests*. March 2026. Archived source: `AESR_V02_Suite.py`.
2. Szmy, Stacey, with Microsoft Copilot, xAI Grok, OpenAI ChatGPT and Google Gemini. *Plot Limits / Allowances Equation Framework (PLAE): A Constraint-Driven Algebraic Framework for Rule-Filtered Equations*. Archived manuscript: `PLAE.txt`.
3. Szmy, Stacey, with OpenAI ChatGPT. *AESR V03 Shift Arithmetic Experimental Companion*. December 21, 2026. Source, execution record, and machine-generated evidence identified in Section 10.
4. Mathematical foundations: the elementary Chinese remainder theorem and prime-divisibility arithmetic, stated and applied explicitly in Sections 2–5.

This edition is an independent research dissertation and computational audit, not a claim of institutional peer review or proof-assistant certification.

**End of AESR Shift Dissertation — V03.**
