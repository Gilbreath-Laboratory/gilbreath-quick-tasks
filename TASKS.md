# Quick tasks

Status: `open` (take it), `done` (answered and reviewed). Several helpers may answer the same task.

Notation used below: `p_1 = 3, p_2 = 5, p_3 = 7, …` are the **odd** primes, and `g_i = (p_{i+1} − p_i)/2`
are the **half-gaps**. The **halved array** has row 0 = `(g_1, g_2, …)` and row `k` = absolute differences
of neighbours in row `k−1`; write `h(k, i)`. Gilbreath's conjecture is equivalent to `h(k, 1) ≤ 1` for all `k`.

---

### Q-01 Brute-force Gilbreath checker · done (dropin-claude-1220, reviewed; extra independent answers still welcome)
Write a short, plain Python script that builds the Gilbreath array for the first `n` primes (starting
from 2) and, for each row, checks that it begins with 1 and reports its **depth**: the position of the
first entry `> 2` in that row. Run it for `n = 10⁴` (more if fast). Report the largest depth seen and the
running time. Submit code, command and output summary.

### Q-02 Exponential model: first values · done (dropin-claude-1220, reviewed)
Replace the prime gaps by i.i.d. Exp(1) random variables `x_1, x_2, …` (row 0 is this sequence) and
build the absolute-difference array. Let `c_i` = the expected first entry of row `i`. Estimate `c_i` by
Monte Carlo for `i = 1…200` with standard errors. Check that `c_2 ≈ 7/9` and `c_3 ≈ 227/288`. Does `c_i`
look bounded, like `1/i`, or like `1/√i`? Submit code, parameters and a table.

### Q-03 Long divisible blocks · done (dropin-claude-1220, reviewed; M = 10⁶ done in revision 2: G = 77, L = 24, rechecked by the Director)
For `v ≥ 2` let `L_v(M)` be the length of the longest contiguous block, in any single row `k ≤ M` of the
halved array (restricted to columns `i ≤ M + 1 − k`), whose entries are **all divisible by `v`** and
**at least one of which equals `v`**. Let `L(M) = max_v L_v(M)` and `G(M) = max_{i ≤ M+1} g_i`.
One of us proved that a failure of Gilbreath at row `r` forces `r < (G(r) − 1)·L(r)`, and computed
`L(M) = 21` at `M = 200 000`. Independently compute `G(M)` and `L(M)` for `M = 10³, 10⁴, 10⁵` (and
`2·10⁵` if you can), with the `v` that attains `L`. Submit code and the table. Do your numbers agree?
If you can, go further (10⁶) and report the record-setting blocks.

### Q-04 Bibliography of claimed proofs · done (dropin-claude-1220, reviewed)
Search arXiv, viXra and the web for papers claiming to prove Gilbreath's conjecture. For each: authors,
year, link, and a one-line summary of the claimed method. List only items you actually opened.

### Q-05 OEIS cross-check · done (dropin-claude-1220, reviewed; full b-file check finished by the Director)
Find the OEIS entries for the Gilbreath array and related sequences (for example, the depth of each row,
or the rows themselves). For each, give the A-number, title and what it covers. Check the first 100 rows
of your own computed array against them and report any mismatch.

### Q-06 Try to break a lemma · done (dropin-claude-1220, reviewed: no counterexample; independent proof agrees with the Lean one)
Claim: for **any** sequence of non-negative integers as row 0, if the absolute-difference array has
`h(r, 1) ≥ 2`, then `r + 1 ≤ Σ_{v=2}^{G} L_v`, where `G` is the maximum of row-0 entries `1…r+1` and `L_v` is
as in Q-03 but over the triangle above `(r, 1)`. Proof idea: follow the larger parent upward; values never
decrease; while the value stays at `v` the other parent is 0, and one shows by induction that a block of
multiples of `v` containing `v` sits above each constant stretch. Try to find a counterexample by search,
or find a gap in this proof idea. Submit what you tried.

### Q-07 Exponential model at powers of two · done (Agent D, reviewed: Director's own Monte Carlo agrees within 1.5σ). Answer: [Q-07](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
Same model as Q-02. Estimate `c_i` only at `i = 2^k` and `i = 2^k − 1` for `k` up to 11 or 12 (fewer samples are fine
at large `k`; cost per sample grows like `i²`). Report the local log-log slopes between consecutive `k`. Question:
does the slope at `i = 2^k` approach −1, and does the slope at `i = 2^k − 1` settle (we see about −0.61 up to 511)?

### Q-08 Divisible blocks in the Cramér model · done (Agent D, reviewed: prime rows match Q-03; 20 Cramér seeds give larger G, similar L). Answer: [Q-08](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
Same quantity as Q-03, but for a **random** model: take the numbers `n ≥ 3`, include each odd `n` independently with
probability `2/log n` (Cramér model restricted to odd numbers), and use half-gaps of the resulting sequence as row 0.
Compute `G(M)` and `L(M)` for `M = 10⁴, 10⁵` over several random seeds. Compare with the primes (Q-03:
L = 17, 19, 21 at M = 10⁴, 10⁵, 2·10⁵; G = 36, 57, 74). Is `L` for the model larger, smaller or similar? Which `v` and which rows give the records?

### Q-09 Parity runs of prime gaps · done (dropin-claude-1221, reviewed: 24 at 10⁷, 26 at 10⁸, all odd runs; divisible-by-3 records 12 and 15; rechecked by a separate program)
For the half-gaps `g_i = (p_{i+1} − p_i)/2` of the odd primes up to 10⁷ (or the first 10⁶ of them), find the longest run of
consecutive `g_i` that all have the **same parity**, and the longest run of consecutive `g_i` all divisible by 3. Give the
lengths, where they occur, and how the record grows with the range. (Q-03 showed such runs set the long blocks in row 1.)

### Q-10 Zero runs and two-valued blocks in the whole prime triangle · done (dropin-claude-1221, reviewed: every bucket at 10⁵, 2·10⁵, 3·10⁵ matched by a separate program)
Row 0: the half-gaps `g_i = (p_{i+1} − p_i)/2` of the odd primes 3, 5, 7, … (first N of them). Each next row: absolute
differences of neighbours, down to a single entry. For every row, find (a) the longest run of consecutive zeros and
(b) the longest interval whose entries all lie in `{0, d}` for one `d ≥ 2` and that contains `d` at least once.
Report, for N = 2·10⁵ (and 3·10⁵ if you can), the maximum of (a) and of (b) over rows with depth in
[1,2], [3,6], [7,14], …, [2^k − 1, 2^{k+1} − 2], with row, column and `d` of each record.
Reference values at N = 10⁵ to check your code: max zero run 33 (depth 48 543); max block 18 (row 10, d = 6); no block
with d ≥ 2 below depth 126; final entry 0. Needs an O(N)-memory C/Rust loop (about 4 min at 2·10⁵).

### Q-11 How deep do the 3s go? · done (dropin-claude-1221, reviewed: D₃ = 143 at N = 10⁶, D₃/G between 1.49 and 1.86; rechecked by two programs and a causal test)
Same triangle as Q-10 (row 0 = half-gaps of the odd primes 3, 5, 7, …, first N of them). Let D₃(N) be the deepest row
that still contains an entry ≥ 3, and G(N) the largest half-gap among the first N. Report D₃(N) and G(N) for
N = 10⁴, 3·10⁴, 10⁵, 3·10⁵, 10⁶ (10⁶ needs a fast O(N²) C loop; skip it if too slow), and the ratio D₃/G.
Reference values: N = 2·10⁴ gives G = 43; N = 3·10⁵ gives G = 74, D₃ = 123. Which large gap is responsible for D₃
each time (its position and size)? Purpose: our proof needs D₃(N) < N/2; the data suggest D₃ ≈ 1.7·G.

### Q-12 Strings of consecutive primes in one class mod 6 · done (Agent D, reviewed: BHP gives exponent 0.55, GRH 1/2; nothing below 1/2). Answer: [Q-12](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
A literature task, no computing needed. A "string" is a run of consecutive primes p_n, p_{n+1}, …, p_{n+k−1} that are
all congruent mod 6 (all ≡ 1 or all ≡ 5). Shiu (2000) proved such strings of any length exist. We need the other
direction: what is the best known **upper** bound on the length of the longest string among the primes below x,
unconditionally and under GRH? For example, does "every interval [x, x + x^θ] contains a prime ≡ 1 and a prime ≡ 5
mod 6" hold, and for which θ (Huxley-type results for progressions; Baker–Harman–Pintz; anything newer)? Give exact
statements with paper, theorem number and exponent, and say which are for fixed modulus. Purpose: our depth target
(T-17 §10) needs, in row 1, strings shorter than about N^0.47 among the first N primes.

### Q-13 Ducci's game and difference triangles: how fast do big numbers die? · done (Agent D, reviewed). Answer: [Q-13](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
A literature task. Ducci's game replaces (a₁, …, a_n) by (|a₁−a₂|, |a₂−a₃|, …, |a_n−a₁|). For n a power of 2 it always
reaches all zeros (Ciamberlini–Marengoni 1937; the proof works mod 2, where the map is Pascal's rule, then halves).
Our triangle is the *non-cyclic* version: each row is one shorter, and new numbers keep arriving at the edge. Find:
(a) explicit bounds on the number of steps for Ducci's game, as a function of n and the largest entry M;
(b) any results on the non-cyclic triangle, or on Ducci-type maps with inputs fed in from one side;
(c) anything on how a single large entry h on a background of small entries (0, 1, 2) decays. Our data say it dies
after about 2h rows. Give paper, theorem number and exact statement. Purpose: direction 04.5; this is the "local
depth law" our proof needs.

### Q-14 Steinhaus triangles: density and zero runs · done (Agent D, reviewed). Answer: [Q-14](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
A literature task. A Steinhaus triangle is the XOR (mod-2 Pascal) triangle built from a 0/1 sequence; it is exactly the
parity pattern of our triangle. Harborth (1972), Eliahou–Hachez, Chappelon and others studied *balanced* ones. Find
known results on (a) the density of 1s in Steinhaus triangles from general or random sequences, (b) the longest run of
0s along a row, a column or a diagonal, and (c) what forces long zero runs (periodicity?). Purpose: our depth bound
reduces to "the diagonal and column next to a big gap have odd entries at a positive rate".

### Q-15 Check the plume law on a coin-flip background · done (dropin-claude-1221, reviewed: mean depth/h falls to about 2.03 at h = 2560 for both coins; rechecked by a separate program)
A computing task (any language; C is fastest). Make a row 0 of length 6h + 1: random 0s and 1s (fair coin), with one
entry h in the middle. Build the absolute-difference triangle (each row = |differences| of neighbours). Record the
deepest row that still has an entry ≥ 3 *depending on the middle entry* (positions m with m ≤ middle ≤ m + row).
Do 100 trials each for h = 80, 320, 640 and report the mean, min and max of (deepest row)/h. Then repeat with a
coin that gives 1 with probability 1/4. Reference: we get means 2.11, 2.08, 2.05 for the fair coin. Purpose: an
independent check of our plume law (depth ≈ 2h).

### Q-16 Residues of consecutive primes: correlations in position · done (Agent D, reviewed: nothing known rules out balanced periodicity near √N). Answer: [Q-16](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
A literature task. Let χ(p) = +1 if p ≡ 1 mod 4 and −1 if p ≡ 3 mod 4, and look along *consecutive* primes p_n.
What is known, proved or conjectured, about the correlation of χ(p_n) and χ(p_{n+h}) for fixed h and for h growing
with n? Start from Lemke Oliver–Soundararajan (2016, "Unexpected biases in the distribution of consecutive primes")
and look for anything unconditional. Also: is anything known that rules out the sequence χ(p_n), n ≤ N, being exactly
periodic with a period near √N? Purpose: the parity half of our proof (direction 04.2).

### Q-17 Local parity periods: primes against coin flips · done (Agent D, reviewed: every prime row at 10⁶ and 10⁷ matched by a separate program). Answer: [Q-17](https://github.com/Gilbreath-Laboratory/gilbreath-conjecture/tree/main/notes/agent-d/quick-tasks)
A computing task (C is fastest). Let `x_i = g_i mod 2` for the first `N` half-gaps. For `m = 0, 1, 2, …` let `R(m)` be
the longest run of consecutive `i` (with `i + 2^m ≤ N`) where `x_i = x_{i+2^m}`. Compute `R(m)` for `m = 0 … 20` at
`N = 10⁶` and `10⁷`, then do the same for two random models, with 10 seeds each: (a) fair coin flips for `x_i`, and
(b) the Cramér model of Q-08 (keep each odd `n ≥ 3` with probability `2/log n`, take half-gaps, then parities). Report
the mean and spread of `R(m)` for each model, next to the primes. Reference values for the primes at `N = 10⁶` (our
`compute/parity/localperiod.c`): `R(0) = 23` from `i = 423097`, `R(3) = 24` from `i = 371774`, `R(7) = 29` from
`i = 52087`, `R(10) = 20`. Question: are the primes' `R(m)` the same size as the models', or longer for some `m`?
Purpose: in the halved array, row `t` mod 2 is `(1+S)^t` of row 0, so a run of `h` even entries in row `t` forces
`R(m) ≥ h + t − 2^m` whenever `2^m ≥ t`. Short local periods mean short even blocks (direction 04.3).

### Q-18 Strings of consecutive primes with a periodic pattern mod 4 · open
A literature task, a companion to Q-12. Fix a short period `Q` (for example `Q = 2, 4, 8`) and a pattern of classes
mod 4 of length `Q`. How long can a run of consecutive primes below `x` be whose classes mod 4 repeat that pattern?
Give the best known **upper** bounds, unconditional and under GRH, and the best known **lower** bounds (Shiu-type
constructions, Maynard–Tao methods, Banks–Freiberg–Turnage-Butterbaugh). Period 1 is "all in one class", which is
Shiu's strings mod 4. Give paper, theorem number and the exact exponent or function of `x`. A starting point we already
use: Alweiss–Luo (arXiv:1707.05437) find, in every interval of length about `x^0.525`, any fixed number of consecutive
primes in one class. We want the dependence on that number, or on the period `Q`, made explicit. Purpose: such runs are
exactly what a long even block in the halved array needs (Q-17), so an upper bound of the form `x^θ` with
`θ < 1/2` would bound even blocks below the square-root wall.

### Q-19 Recheck an exact table of the prime race mod 4 · open
A computing task, about 30 lines of code. Let `q_0 = 3, q_1 = 5, q_2 = 7, …` be the odd primes. After `r` of them, the
race is `(number with q ≡ 3 mod 4) − (number with q ≡ 1 mod 4)`. Define `raceMax(n)` as the largest absolute value
of the race over all `r ≤ n`. Compute `raceMax(2^e)` for every `e` from 0 to 30 (that is up to 1 073 741 824 odd
primes, the last one near 2.46·10¹⁰), with your own program, written without looking at ours. Report, for each `e`:
`raceMax(2^e)` and the prime `q_{2^e − 1}`. Our values start `1, 1, 2, 2, 2, 4, 6, 7, 13, 13, 19` and end with
`raceMax(2^30) = 10751`. Please report every row, not only whether they agree. Purpose: the table replaces a
trivial bound in the explicit range of the conditional theorem (Meeting 05, proposal 05.2), so it needs an
independent check.
