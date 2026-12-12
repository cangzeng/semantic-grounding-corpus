Semantic Grounding 0B; The Arithmetic Hierarchy of
Evidence Spectra - 0’-Computable Moduli, Priority
Constructions, and Degree Invariants of Recoding
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 12, 2026
Abstract
Machine evidence for an open mathematical proposition almost always arrives
as a truncated family: a parameterised family of finite decisions that converges, as
the parameter grows, to some limit proposition. Such a family does not give the
conclusion; it gives an approximation process to the conclusion. This paper studies
the computable structure of that process and quantifies the intuitive phrase “how
fast the approximation is” as the Turing degree of a convergence modulus.
Four main results. First, the arithmetic position of the modulus is pinned ex-
actly: a uniformly decidable family of truncations has a 0′-computable least modulus
if and only if its limit lies in ∆0
2; and if the least modulus is computable then the
limit itself is computable. Hence “the modulus is computable” is strictly stronger
than “the limit is computable”, and the gap is exhibited by a Chaitin-type incom-
pressibility example: the constantly zero proposition can have an uncomputable
least modulus. Second, the degree class of the modulus is characterised completely:
the Turing degrees of all least moduli are exactly {d : d ≤0′}, every degree below
0′, and each such degree is realised by a family encoded through even-odd parity.
Third, conjunction acts on moduli as the pointwise maximum, an operation that
can balance two uncomputable moduli into a constant in complementary cases, so
conjunction neither preserves nor reflects computability; this is a clear contrast
with the join structure of the Medvedev lattice. Fourth, a 0′-priority finite-injury
construction produces, for any given computable function, a family whose least
modulus exceeds it at infinitely many points, so no computable function dominates
the modulus; the result cannot be strengthened to 0′-domination, for a reason that
is an upper bound argument rather than a failed construction.
Methodologically, the paper turns evidence from an adjective into a function:
a truncated family is a computable function from N × N to {0, 1}, the modulus
is its stabilisation-point function, and the spectrum is the triple (d, m, c).
This
translation turns several assertions that used to rest on semantic argument into
decidable identities or into hierarchy statements, and it puts a group of distinctions
— fast versus slow, decidable versus knowable, upper bound versus optimum —
each in its own place.
Keywords: truncated families; convergence modulus; Turing degrees; arithmetic hierar-
1
chy; finite injury; algorithmic information theory
1
Introduction
The evidence that a machine can produce for an open proposition is almost always finite
and parameterised. Goldbach’s conjecture is checked up to some bound, the zeros of
the Riemann hypothesis are computed up to some height, the mass gap of lattice gauge
theory is numerically supported at some lattice spacing. Each check is a finite decision,
and the infinitely many such decisions line up into a sequence whose limit is the open
proposition itself.
The literature on such evidence usually attends to two things: how far the check has
gone, and how much further it could go. A third thing is rarely written as a theorem:
how the speed of verification changes with the structure of the proposition, whether the
speed itself is computable, and how strong its uncomputability is. That third thing is
the subject of this paper.
Writing it down requires one translation. Let P be a proposition and PL a family
of truncations, L the parameter, each PL a uniformly decidable finite decision, and for
every n let there be L such that PL(n) equals P(n) for all larger L. The lower bound of
that “for all larger” is the convergence modulus. The larger the modulus, the slower the
approximation; if the modulus is uncomputable, the speed of the approximation is itself
an unknowable quantity.
After the translation, several vague questions become answerable. How uncomputable
can a modulus be? How high can its Turing degree be? How does the modulus change
when two pieces of evidence are composed? If the truncation scheme is changed, does
the modulus jump? None of these can be answered at the purely semantic level; at the
level of degrees each has a definite answer.
The skeleton of the answers is this.
The core of 0B is a triangle of equivalences:
the 0′-computability of the modulus, the ∆0
2 membership of the limit, and the effective
representation of the limit operator are equivalent. This is no accident; it is the two faces
of Shoenfield’s limit lemma. Once the triangle is in place, the degree class of the modulus
is automatically pinned below 0′; conversely, every degree below 0′ is realised by some
family, and the device is to encode the decision procedure of the degree into parity.
The second piece of the skeleton is the algebra of conjunction. The pointwise max-
imum has a counter-intuitive property: it can balance two uncomputable moduli into a
constant. Take one modulus that is large where the problem is hard and small where it is
easy, and another the other way round; the maximum of the two is constant everywhere.
So “conjunction makes the evidence harder” fails at the level of moduli — conjunction
takes the maximum, and a maximum can be more computable than both components.
The third piece is domination by growth. For any computable function f one can
2
build a family whose least modulus exceeds f at infinitely many points. The proof uses
finite injury: the family changes its mind repeatedly at each point, and the k-th change
of mind is scheduled beyond f. The boundary of the result is equally clear: it cannot
be strengthened to “exceeds every 0′-computable function”, because the modulus is itself
0′-computable, so domination above 0′ is out of the question.
The three pieces together give one operational sentence: when reporting the verifica-
tion progress of an open proposition, report the degree of the modulus, not only how far
the check has gone. The former is structure, the latter is mileage.
This paper claims no solution of any open proposition. Every theorem here is about
the form of evidence, not about the content that the evidence supports. That boundary
is marked repeatedly by the three readings of Chapter 9.
The structure is as follows. Chapter 2 gives truncated families, moduli and spectra;
Chapter 3 gives the triangle and the Chaitin separation; Chapter 4 gives the complete
characterisation of the degree class; Chapter 5 gives the algebra of conjunction and
the Medvedev contrast; Chapter 6 gives the priority construction; Chapter 7 gives the
strength and the upper bound of the uncomputability; Chapter 8 gives the recoding jump;
Chapter 9 gives three readings; Chapter 10 gives the boundaries; the appendices give the
protocol, the list of counterexamples, the symbols, the criterion card, the recomputation
conventions, the dependency graph and the data tables.
The end of this section records the sources of the language and of several facts used
below, numbered as in the bibliography. [1] Kleene’s recursive predicates and quantifiers
give the first systematic formulation of the arithmetic hierarchy; [2] Shoenfield’s paper
on degrees of unsolvability is the source of the 0′ upper bound; [3] Soare’s treatment of
recursively enumerable sets and degrees is the standard reference; [4] Turing’s original
paper gives the definition of computability; [5] Chaitin’s paper on program length is
the starting point of the separation theorem of Chapter 3; [6] Li and Vitányi’s textbook
gives prefix complexity and incompressibility; [7] Creutz’s lattice gauge theory and [8] the
Jaffe–Witten statement of the Yang–Mills problem are the background of the readings
of Chapter 9; [9] the verified height of Platt and Trudgian gives a checkable numerical
anchor; [10] Medvedev’s degrees of difficulty of mass problems is the source of the phrase
“degree of difficulty”; [11] Odifreddi’s classical recursion theory treats finite injury and
priority; [12] Simpson’s second-order arithmetic treats ∆0
2 and the limit lemma; [13]
Downey and Hirschfeldt’s algorithmic randomness gives the modern treatment of K and
KL. These thirteen items serve only as background pointers; no assertion of this paper
depends on the proof details of any of them.
2
Truncated families, moduli and spectra
2.1
Uniformly decidable truncations
Definition 2.1 (Truncated family). A truncated family is a family of decisions PL : N →
{0, 1}, L ∈N, satisfying:
(i) uniform decidability: there is a single Turing machine M which, on input (L, n),
outputs PL(n) in finitely many steps, the number of steps being bounded by a
computable function;
(ii) pointwise convergence: for every n there is L0 such that PL(n) does not depend on
L for all L ≥L0.
3
Table 2.1: The two conditions and their counterexamples
Condition
Content
Counterexample
uniform
decidability
one machine, finite steps,
computable bound
PL(n) = [ΦL(n) ↓]
pointwise
convergence
stable in n
PL(n) = [L is even]
limit
P(n) = stable value
—
Three rows. The counterexample of the first row is “use L as the number of simu-
lated steps”, which is not uniformly decidable in L (the step count is unbounded); the
counterexample of the second row is an oscillating family, which has no limit.
Definition 2.2 (Limit). Let P(n) be the stable value of PL(n). Then P is called the
limit proposition of the family.
Table 2.2: Two objects
Object
Domain
Computability
PL
N × N
computable (uniformly)
P
N
in general not
Two rows. The “in general not” of the second row is the source of everything in this
paper.
Proposition 2.3. The limit of a uniformly decidable family is a ∆0
2 set.
Proof. P(n) holds iff ∃L ∀L′ ≥L [PL′(n) = PL(n)]. The inner predicate is decidable
by uniform decidability, so the bracket is Π0
1; the outer existential gives Σ0
2. The same
argument for the complement (replacing equality by the negation of inequality, the inner
part still Π0
1) gives Π0
2. Together they give ∆0
2.
Table 2.3: The two directions
Direction
Quantifier form
Level
P(n) holds
∃L∀L′
Σ0
2
P(n) fails
∃L∀L′
Σ0
2
merged
—
∆0
2
Three rows. The third row is the definition of ∆0
2: belonging to both Σ0
2 and Π0
2.
2.2
Convergence moduli
Definition 2.4 (Modulus). A function m : N →N is a convergence modulus of the
family if PL(n) = P(n) for all n and all L ≥m(n).
Definition 2.5 (Least modulus). mmin(n) is the least L satisfying Definition 2.4.
Table 2.4: Modulus and least modulus
Quantity
Meaning
Existence
modulus m
upper bound
not always
least modulus mmin
exact point of
stabilisation
if the family converges
4
Two rows. “Not always” in the first row refers to oscillating families; the second row
is guaranteed by well-ordering under pointwise convergence.
Proposition 2.6. mmin is determined uniquely by the family, and mmin ≤m for every
modulus m.
Proof. Uniqueness is given by “least”. The inequality is a direct comparison of Defini-
tions 2.4 and 2.5.
Table 2.5: Uniqueness
Quantity
Unique
mmin
yes
other moduli
no (infinitely many)
Two rows. The second row shows that moduli are not unique, which is why this paper
always uses mmin as the invariant of a family.
2.3
The spectrum triple
Definition 2.7 (Evidence spectrum). The spectrum of a family is the triple (d, m, c):
Table 2.6: The three components
Component
Content
Range
d
decidability of the limit
proposition
position inside ∆0
2
m
degree of the least modulus
{d : d ≤0′}
c
channel strength (bound on
decidable queries)
N ∪{∞}
Three rows. The three components are registered independently and cannot be derived
from one another (a counterexample is given in each of Chapters 5 and 7).
Definition 2.8 (Order of spectra). Write (d1, m1, c1) ≤(d2, m2, c2) if d1 ≤d2 (in the
hierarchy), m1 ≤T m2 (Turing reduction) and c1 ≤c2 (numerically).
Table 2.7: The three orders
Component
Order
Total
d
arithmetic
hierarchy
no
m
Turing degrees
no
c
natural numbers
yes
Three rows. The second row is the technical core of the paper: the degree structure
is not linear, which is why the phrase “faster” may be meaningless between one family
and another.
5
2.4
A boundary: a modulus exists but the family does not con-
verge
Definition 2.4 demands that PL(n) be constant for L ≥m(n). A weaker condition is
“eventually constant”, and the two are equivalent here, because one may take the least.
There is, however, another class of families, in which PL(n) attains the limit value
infinitely often at every point, and yet the family does not converge.
Table 2.8: Three types
Type
Limit attained at each
point
Converges
convergent family
yes (L ≥m(n))
yes
oscillating family
yes (infinitely often)
no
scope of this
paper
the former
yes
Three rows. The second row is excluded here: such a family has evidence in the
sense that “every point can be verified”, but has no modulus. Such families reappear in
Chapter 7 as the contrast case of “no modulus”.
Table 2.9: Modulus and spectrum
Family
Modulus
m component
convergent
exists
defined
oscillating
does not exist
undefined
Two rows. The second row shows that the spectrum triple is defined only for conver-
gent families, an explicit limitation of this paper.
2.5
The divide from computable reals
An easy analogy is to read “convergence” as a real number. In computable analysis a
computable real is given by a computable Cauchy sequence, and its modulus is a uniform
modulus: a single bound serves all accuracy requirements at once. The modulus of this
paper is pointwise and does not require a single bound.
Definition 2.9 (Uniform modulus). A family has a computable uniform modulus if there
is a single computable function m such that PL(n) = P(n) for all n and all L ≥m(n).
Table 2.10: Two kinds of modulus
Kind
Depends on
Strength
uniform modulus
L only
strong
pointwise modulus
L and n
weak
Two rows. The second row is what this paper uses; the first is what computable
analysis uses.
Proposition 2.10. If a family has a computable uniform modulus, then the limit is
computable and the degree of the modulus is zero.
6
Proof. P(n) = Pm(n)(n), and the right-hand side is computable. The modulus is itself
computable, hence of degree 0.
Table 2.11: Three premises, three conclusions
Premise
Limit
Degree of m
uniform modulus
computable
computable
0
pointwise modulus
computable
computable
(Thm. 3.1)
0
pointwise modulus only 0′
∆0
2
up to 0′
Three rows. The first two rows have the same conclusion but different premises; the
third is possible only under the pointwise reading.
Table 2.12: Is the analogy right
Analogy
Holds
Reason
family ≈computable real
no
modulus is pointwise,
not uniform
family ≈sequence of
computable functions
yes
pointwise convergence
Two rows. The second row is the correct analogy: a truncated family is a sequence of
computable functions, not a real number.
This divide explains why the hierarchy conclusions of this paper land in ∆0
2 rather
than lower: a computable real with a computable modulus is a computable real, whereas
a family with a computable modulus only gives a computable limit, and the two are not
the same thing.
Table 2.13: Consequence of a computable modulus
Object
Consequence
computable real
the real is computable
truncated family
the limit is computable
Two rows. The second consequence is weaker, because the limit is a function, and a
computable function does not give a computable modulus (Theorem 3.4).
2.6
Invariance under reparameterisation
The choice of truncation parameter looks arbitrary: one may use the height L, or log L,
or the reciprocal of the lattice spacing. This section says how far that arbitrariness is
harmless.
Definition 2.11 (Reparameterisation). Let σ : N →N be computable, strictly increasing
and unbounded. The reparameterisation of the family P is P ′
L = Pσ(L).
Table 2.14: The three conditions
Condition
Effect
computable
keeps uniform decidability
strictly increasing
keeps the order of “stable”
unbounded
keeps the limit
7
Three rows. All three are needed: if σ is bounded, the reparameterised family does
not cover all levels and the limit may change.
Proposition 2.12. Reparameterisation keeps the limit unchanged, and the modulus sat-
isfies m′
min(n) = min{L : σ(L) ≥mmin(n)}.
Proof. Limit: σ is unbounded, so for any L there is L′ with σ(L′) ≥L, hence P ′
L′ attains
the value of PL, and the stable value is the same as P. Modulus: P ′
L = Pσ(L), which is
stable exactly when σ(L) ≥mmin(n); taking the least gives the formula.
Table 2.15: What is preserved
Quantity
Before
After
limit
P
P
modulus
mmin
in the sense of σ−1(mmin)
degree
deg(mmin)
the same
Three rows. The third row is what this paper wants: a computable reparameterisation
does not change the degree.
Table 2.16: Which reparameterisations keep the degree
Reparameterisation
Keeps the degree
σ computable
yes
σ only 0′-computable
may change (Ch. 8)
Two rows. The second row is the entry to the recoding jump of Chapter 8: relax
“parameter change” from computable to 0′-computable and the degree can move.
Table 2.17: Two claims
Claim
True
the choice of parameter is
irrelevant
true (for computable
changes)
the choice of parameter is always
irrelevant
false
Two rows. The second row is the over-generalisation this paper guards against.
2.7
Three hand-computed least moduli
The definitions of Chapter 2 stop at “a least stable point exists”. This section gives three
families whose moduli can be read off at a glance, to show that the modulus is not a
function of the limit: the three families have the same limit, and their moduli are n, 2n
and n2.
All three use L as a threshold parameter and decide by comparing L with a computable
threshold, so all three are uniformly decidable and their spectra are defined.
Table 2.18: Three families, one limit
Family
Limit
mmin(n)
Uniformly
decidable
Reason
PL(n) = [L < n]
constantly 0
n
yes (compare L and
n)
the first L making PL(n) = 0 is n
PL(n) = [L < 2n]
constantly 0
2n
yes
the threshold moves one factor right
PL(n) = [L < n2]
constantly 0
n2
yes
the threshold is quadratic
8
Three rows. The limits coincide while the moduli differ, and all three moduli are
computable functions of degree 0: this is the general form of “model one: the degree is
fixed while the value moves” of §8.
3
The triangle and the Chaitin separation
3.1
The triangle
Theorem 3.1 (A computable modulus gives a computable limit). Let the family have
uniformly decidable truncations and a computable least modulus mmin. Then the limit P
is computable.
Proof. By Definition 2.4, P(n) = Pmmin(n)(n).
The right-hand side is computable by
uniform decidability (input (mmin(n), n), finitely many steps to a value), and mmin is
computable, so P is computable.
Table 3.1: What is given and what follows
Given
Obtainable
mmin computable
P computable
PL uniformly decidable
the above is computable
Two rows. The proof has one line of substance, and yet it excludes a whole class of
fantasies: if the modulus is computable then the limit is computable, so no family has a
computable modulus and an uncomputable limit.
Theorem 3.2 (0′-computable modulus iff ∆0
2 limit). Let the family be uniformly decid-
able. Then the family has a 0′-computable least modulus if and only if its limit P lies in
∆0
2.
Proof. Two directions.
Forward. Let P ∈∆0
2. By Shoenfield’s limit lemma there is a computable g(n, s)
with P(n) = lims g(n, s). A Shoenfield approximation is in general not monotone, and
PL must take values in 0/1, so we do not use monotonicity below, only the computability
of g and pointwise convergence: put PL = g(·, L). Then PL is uniformly decidable and
converges to P (this step replaces a general family by a canonical one; the price is that
the modulus may grow, which does not affect 0′-computability).
On 0′, decide “∀L′ ≥L [PL′(n) = PL(n)]”: this is a Π0
1 predicate, decidable in 0′. Take
the least true L as m(n); then m ≤T 0′.
Backward. Let m be a 0′-computable modulus. Then
P(n) ⇐⇒∃T [ T = m(n) ∧PT(n) = 1 ],
where “T = m(n)” is a 0′-computable (hence ∆0
2) relation and “PT(n) = 1” is decidable.
So P ∈Σ0
2. The same argument for the complement gives ∆0
2.
Table 3.2: The two directions
Direction
Hypothesis
Conclusion
forward
P ∈∆0
2
m ≤T 0′
backward
m ≤T 0′
P ∈∆0
2
9
Two rows. Together the two rows are an equivalence, the first structural theorem of
this paper.
Table 3.3: Upper bounds and tightness
Quantity
Bound
Tightness
degree of m
≤0′
tight (Ch. 4)
level of P
∆0
2
tight (Shoenfield)
Two rows. “Tight” in the second row means that nothing outside ∆0
2 is the limit of a
uniformly decidable family, by Proposition 2.3.
3.2
The Chaitin separation
Theorem 3.1 says that a computable modulus gives a computable limit. The converse
fails, and the counterexample uses incompressibility.
Definition 3.3 (Prefix complexity). K(x) is the prefix-free Kolmogorov complexity of the
string x; KL(x) is its approximation of length L, namely the least length of a description
obtainable within L steps, taken along a decreasing sequence.
Table 3.4: Complexity and its approximation
Quantity
Definition
Computability
K(x)
shortest description
not computable
KL(x)
L-step approximation
computable
monotonicity
KL ≥KL+1 ≥K
holds
Three rows. The monotonicity of the third row follows from the monotone growth of
the enumerated set with L.
Theorem 3.4 (A constant proposition can have an uncomputable modulus). There is a
uniformly decidable family whose limit is the constantly zero proposition and whose least
modulus is uncomputable.
Proof. Put PL(n) = 1 if L < KL(n), and 0 otherwise.
Uniform decidability: given (L, n), enumerate L steps to obtain KL(n), compare L
with KL(n); finitely many steps.
Convergence and limit: KL(n) decreases to K(n), which is finite (for each fixed n there
is a description of length at most n+O(1)). So for L > K(n) we have KL(n) = K(n) < L,
hence PL(n) = 0. The limit is constantly zero, P ≡0, which is computable.
Least modulus: mmin(n) is the least L with L ≥KL(n).
If this function were
computable, the same argument as in Theorem 3.1 would compute K(n) (since K(n) =
Kmmin(n)(n), and Kmmin(n)(n) is computable). But K is not computable. Hence mmin is
not computable.
Table 3.5: The three values
Quantity
Value
P
constantly zero
mmin
uncomputable
degree of mmin
0′ (computable upper bound plus
uncomputable lower bound)
10
Three rows. The third row follows from Theorem 3.2, which gives mmin ≤T 0′, and
from uncomputability, which makes the reduction strict.
Table 3.6: Two statuses
Proposition
Status
P computable
yes
mmin computable
no
Two rows.
These two rows are the contrapositive of Theorem 3.1: that theorem
excludes “m computable while P uncomputable”, and this theorem shows that “P com-
putable while m uncomputable” exists. The two directions are asymmetric, and this is
the first asymmetry of the paper.
Table 3.7: The two combinations
Case
Exists
m computable, P uncomputable
no (Thm. 3.1)
P computable, m uncomputable
yes (Thm. 3.4)
Two rows. The second row is the first concrete qualification of the word “verifiable” in
this paper: verifiable does not mean quickly verifiable, and the precise form of “quickly”
is the degree of the modulus.
3.3
The third formulation of the triangle
Placing Theorem 3.2 beside Proposition 2.3 gives a triangle.
Table 3.8: The triangle
Statement
Equivalent to
m ≤T 0′
P ∈∆0
2
P ∈∆0
2
a computable sequence converges pointwise to P
(Shoenfield)
uniformly decidable family
P ∈∆0
2 (Prop. 2.3)
Three rows. The three rows are pairwise equivalent and close a loop.
11
the modulus is
0′-computable
the limit lies in
∆0
2
a computable sequence
converges pointwise to P
Thm. 3.2
Thm. 3.2
Shoenfield
no degree above 0′
no level above ∆0
2
the loop: each vertex implies the next, so all three hold together;
the ceiling is not an extra hypothesis but the content of the loop
Figure 3.1: The triangle of equivalences. The three vertices are the 0′-computability of the
modulus, the ∆0
2 membership of the limit, and the existence of a computable pointwise approx-
imation; each arrow is one of the two theorems named on it. The badge records the ceiling that
the loop produces: nothing above 0′ and nothing above ∆0
2 can occur.
The loop has a methodological consequence: to infer “the modulus lies inside 0′” from
“there is a truncated family” one needs no extra information about the family; conversely,
to build a family with a high modulus degree one only has to build a ∆0
2 set and encode
its hardness into the speed of convergence.
Table 3.9: Information needed in each direction
Direction
Information needed
family →upper bound 0′
none (automatic)
∆0
2 →high modulus
an encoding (Ch. 4)
Two rows. The “encoding” of the second row is the whole content of Chapter 4.
3.4
Monotonicity does not enter the hypotheses
Theorems 3.1 and 3.2 use only “eventually constant”, never monotonicity. This deserves
to be said, because it determines the scope of the triangle.
Table 3.10: What is used
Property
Used
uniform decidability
yes (both theorems)
pointwise convergence
yes (both theorems)
monotonicity
no
existence of a modulus
yes (Thm. 3.1)
Four rows. The third row is the tolerance of the paper: a non-monotone family that
converges still enters the spectrum.
12
Definition 3.5 (Non-monotone convergent family). Take a computable f and put
PL(n) = 1 if L < f(n);
PL(n) = 0 if f(n) ≤L < 2f(n);
PL(n) = 1 if L ≥2f(n).
Table 3.11: The three segments
Interval
Value
L < f(n)
1
f(n) ≤L < 2f(n)
0
L ≥2f(n)
1
Three rows. The second row is the “trough in the middle”, the third is the stable
value.
Proposition 3.6. The family above is uniformly decidable, converges pointwise, has limit
constantly one, and has least modulus 2f(n).
Proof. Uniform decidability is given by a comparison on the three segments. Convergence
is given by the third segment being constantly 1. Least modulus: before L = 2f(n) the
value on [f(n), 2f(n)) differs from the limit, so the least stable point is 2f(n).
Table 3.12: Values
Quantity
Value
limit
constantly 1 (computable)
mmin
2f(n)
Two rows. The second row shows that non-monotonicity only lifts the modulus by a
factor, and does not change the level.
Table 3.13: Two family types
Family type
Limit
mmin
Level
monotone
computable
f
—
non-monotone
(above)
computable
2f
same
Two rows. The second row is what this paper wants: whether the family is monotone
makes no difference to the triangle.
Table 3.14: Two misjudgements
Claim
True
non-monotone families cannot
enter the spectrum
false
non-monotone families have no
modulus
false (convergence suffices)
Two rows. Both are common misjudgements, and both come from treating “monotone”
as a synonym of “convergent”.
13
3.5
From uncomputable to unapproachable
Theorem 3.4 gives “uncomputable”. This section gives something stronger: some moduli
admit not even a computable approximation from above.
Definition 3.7 (Computable approximation). A modulus m can be approximated from
above to error ε by a computable sequence if there are a computable sequence {ms} and
a computable ε : N →R≥0 such that ms(n) ≥m(n) and ms(n) −m(n) ≤ε(n) for all
sufficiently large s.
Table 3.15: The three conditions
Condition
Meaning
ms ≥m
from above
ms −m ≤ε(n)
bounded error
s large enough
pointwise stable
Three rows. The direction in the second row is the point: approximating m from
below amounts to computing it (since m is a natural number), so only the upper side
leaves room.
Theorem 3.8. Take a prefix of the halting probability Ω, let KΩ
L(n) be “the shortest
description decidable from the first L bits of Ω”, and put PL(n) = [L < KΩ
L(n)]. Then the
least modulus of this family cannot be approximated from above to error o(log n) by any
computable sequence.
Proof. If a computable sequence approximated KΩfrom above to o(log n) at infinitely
many points, one could build from it a description of the first n bits of Ω: take s so that the
error is less than half of n, then reconstruct the prefix from ms and the error bound. That
description has length n −ω(log n) plus a constant, contradicting the incompressibility
of prefixes of Ω(KΩ(n) ≥n −O(1)). Hence no such approximation exists.
Table 3.16: Two families and their approximability
Family
mmin
Approximability
Chaitin (K)
uncomputable
approximable from above, error 0 in the limit
Ω-type
uncomputable
not approximable to o(log n)
Two rows. “Error 0 in the limit” in the first row means that ms may be taken as the
estimate of the stable point at step s, which eventually equals m, so the error is 0 but
the wait is infinite; the second row speaks of a bounded finite error, which is what this
paper denies.
Table 3.17: Two kinds of approximation
Kind
Exists
infinite wait, error 0
yes (trivially)
finite error, computable
no (Thm. 3.8)
Two rows. The second row is the answer to “can we estimate it roughly”: no, unless
an infinite wait is allowed.
14
The strengthening has a practical meaning: when a report says “the upper bound on
the rate of convergence is O(f(n))” with f computable, the report is equivalent to claiming
that mmin can be approximated by a computable sequence to error 0 — which is false for
general families. Such a report therefore needs an extra theorem, and Theorem 3.8 says
that it usually does not exist.
Table 3.18: What a report needs
Report
What is needed
“the speed is O(f)”
a theorem that f ≥mmin
“verified up to L”
nothing (only c is reported)
Two rows. The second row says that reporting only c is the only report that needs no
extra theorem.
4
The complete characterisation of the degree class
4.1
Every degree below 0′ is realised
Theorem 4.1. For any 0′-computable function f there is a uniformly decidable family
(with the parameter L taking a pairing code of N × N) whose least modulus satisfies
mmin ≡T f (Turing equivalence).
Proof. By Shoenfield’s limit lemma (used backwards) there is a computable g(n, s) with
f(n) = lims g(n, s). Put
PL(n) = 1 if g(n, L) is even,
0 otherwise.
Uniform decidability: given (L, n), compute g(n, L) and test parity. Convergence: g(n, L)
is constant for L ≥s(n), so PL(n) is constant for L ≥s(n). The limit is P(n) = [f(n) is
even].
Least modulus:
mmin(⟨n, k⟩) is the least L at which ˜g(⟨n, k⟩, L) stabilises.
The
construction proceeds bit by bit: encode f as ˜f(⟨n, k⟩) = the k-th bit of f(n) (zero
beyond the bit width). Then ˜f is still a 0′-computable 0/1-valued function and ˜f ≡T f,
because from the graph of ˜f one reads f(n) bit by bit, the bit width being given by the
0′ decision of n and f; the converse is immediate.
Bitwise argument. Put PL(⟨n, k⟩) = [˜g(⟨n, k⟩, L) is even], where ˜g simulates the 0′
decision of ˜f(⟨n, k⟩) within L steps: it outputs the decision if it terminates within L steps,
and repeats the previous value otherwise. ˜g is uniformly decidable in L and stabilises
after finitely many steps at each ⟨n, k⟩, so PL is uniformly decidable, converges pointwise,
and has limit the graph of ˜f. Both directions: ˜f ≤T mmin, since the 0′ decision of mmin
reads ˜f bit by bit and so recovers f; and mmin ≤T ˜f, since the stable point is obtained
by a bounded search driven by the 0′ decision of ˜f. Hence mmin ≡T ˜f ≡T f.
Table 4.1: Two cases of the parity test
Case
Relation of mmin to f
fluctuations change the
parity
mmin ≡T f
fluctuations keep the parity
mmin ≡T the stable point of f (possibly weaker)
15
Two rows. The first row is the failure case: if the fluctuations only change values of
the same parity, the parity test cannot locate the stable point. The second row is the
case actually used, where the expansion is bitwise and no parity test is employed.
Table 4.2: The four steps
Step
Content
take a 0/1-valued f
without loss of generality (finite
encoding)
PL = g(·, L)
uniformly decidable
limit = ˜f
from lim g = ˜f
degree of the modulus = degree of
f
stable point and value determine each
other
Four rows. The encoding in the second column is the bitwise expansion into pairing
indices, not a compression of f into one bit; the first and second rows have the same
degree, and that is the point of the table.
Table 4.3: The cost of the reduction
Reduction step
Cost
f →bit sequence
computable
bit sequence →family
computable
degree
preserved
Three rows. The third row says that the encoding does not change the degree.
4.2
The degree class
Theorem 4.2. The Turing degrees of the least moduli of all uniformly decidable families
are exactly {d : d ≤0′}.
Proof. Inclusion: by Theorem 3.2, mmin ≤T 0′.
Reverse inclusion: take any d ≤0′, take a 0′-computable representative f of d, and
build the family of Theorem 4.1; its modulus satisfies mmin ≡T f, so the degree d is
realised.
Table 4.4: The two inclusions
Direction
Basis
⊆
Thm. 3.2
⊇
Thm. 4.1
Two rows. This is the second structural theorem of the paper: the degree class of the
modulus has no gaps.
Table 4.5: Which degrees occur
Degree
Realisable as a modulus
0 (computable)
yes (take PL ≡0, mmin ≡0)
0′
yes (the Chaitin family of Thm. 3.4)
0 < d < 0′
yes (Thm. 4.1)
Three rows. The first row says that the computable degree is in the class; the second
is the Chaitin family; the third is filled in by Theorem 4.1.
16
4.3
Not lower
A natural question: can the degree of the modulus be pushed below 0′ without loss of
generality? It cannot.
Proposition 4.3. There is a family whose least modulus has degree exactly 0′.
Proof. Take the family of Theorem 3.4: mmin is uncomputable and ≤T 0′, so its degree
is 0′.
Table 4.6: The two endpoints
Family
Degree of mmin
identity family PL ≡0
0
Chaitin family
0′
Two rows. The two rows are the endpoints of the degree class, and Theorem 4.1 fills
the middle.
Table 4.7: Three claims tested
Claim
Correct
the modulus is always computable (the
family being uniformly decidable)
no
the modulus always lies inside 0′
yes
the degree of the modulus can run over
everything below 0′
yes
Three rows.
The first row is the commonest misjudgement: uniform decidability
governs the decision of PL, not the decision of the stable point.
4.4
Position in the arithmetic hierarchy
Placing the modulus inside the arithmetic hierarchy gives a table of positions.
Table 4.8: Positions
Object
Level
PL
computable (∆0
1)
P
∆0
2 (Prop. 2.3)
mmin
a ∆0
2 function (Thm. 3.2, backward)
“mmin is computable”
Σ0
2 (there is a computable function equal to it)
Four rows. The Σ0
2 membership of the fourth row is ∃e ∀n [Φe(n) = mmin(n)], where
the inner equality is in general undecidable for fixed e, n, so two quantifier layers are
needed.
Table 4.9: Three assertions and their levels
Assertion
Level
Decidability
P(n) holds
Σ0
2
semi-decidable (in 0′)
mmin(n) = k
∆0
2
0′-decidable
mmin computable
Σ0
2
undecidable
Three rows.
The third row is the answer to “can a machine decide the rate of
convergence”: no, and the degree of the impossibility is Σ0
2.
17
4.5
The order structure of the degree class
Theorem 4.2 says the degree class has no gaps; this section describes its order structure.
Proposition 4.4. The set D = {d : d ≤0′} is closed under join and forms an upper
semilattice.
Proof. Take any d1, d2 ≤0′. In degree theory the join of any two degrees exists, and
d1 ∨d2 ≤0′ since 0′ bounds both and the join is the least upper bound. So the set is
closed. The upper semilattice laws follow from the existence, associativity, commutativity
and idempotence of join.
Table 4.10: Two operations
Operation
Closure
join (∨)
closed
meet (∧)
does not always exist
Two rows. The second row is the classical fact about the degree structure: the degrees
do not form a lattice.
Proposition 4.5. D is not a lattice.
Proof. The degree structure is not a lattice (there are two r.e. degrees without infimum,
a standard result of degree theory). D contains all r.e. degrees (every r.e. degree is ≤0′),
so D inherits non-latticeness.
Table 4.11: Lattice or not
Structure
Lattice
all degrees
no
D = {d ≤0′}
no
Two rows. The second row says that the degree class of this paper is only an upper
semilattice: one cannot take an “infimum” of moduli.
This structural fact has an operational consequence: the moduli of two pieces of
evidence can be combined (take the join, or take the max), but one cannot take their
greatest common lower bound. So the phrase “common precision of two pieces of evidence”
has no object at the level of degrees.
Table 4.12: Upper and lower bounds
Question
Answered
upper bound of two moduli
yes (join)
lower bound of two moduli
not always
Two rows. The second row is how this paper treats talk of “common precision”: the
quantity is not introduced.
Placing the position of 0′ beside Post’s theorem shows two different directions.
Table 4.13: Post’s theorem and Theorem 3.2
Theorem
Content
Direction
Post
K is Σ0
1-complete
hardest among r.e. sets
Thm. 3.2
modulus ≤T 0′
0′ is the ceiling
18
Two rows. The first says that 0′ is “the hardest r.e. problem”, the second that 0′ is
“the ceiling of the modulus”. The two do not conflict: one is about enumerability, the
other about the speed of convergence.
Table 4.14: Two objects and 0′
Object
Relation to 0′
K (halting set)
degree exactly 0′
modulus
degree ≤0′, can equal 0′
Two rows. The second row is the place of this paper: the modulus is no harder than
the halting problem, but it can be just as hard.
5
The algebra of conjunction
5.1
The maximum identity
Theorem 5.1. Let two families have the same parameter L and converge, with limits
A, B satisfying A ≡B ≡1 (both limits identically one), and least moduli mA, mB.
Define the conjunction family (A ∧B)L(n) = AL(n) ∧BL(n). Then mmin(A ∧B)(n) =
max(mA(n), mB(n)).
Proof. A∧B is stable at L exactly when both A and B are stable at L, since both values
must agree with the limit. So the set of stable points is the intersection of the two sets
of stable points, and its least element is the maximum of the two least elements.
Table 5.1: Two operations on moduli
Operation
Modulus
conjunction
pointwise max
disjunction
pointwise min (if both families share the
parameter)
Two rows. Both rows assume that the two limits are identically one. Without that
assumption the masking counterexample kills the identity: let family A take 1 for L < 5
and 0 from then on (limit 0, mA = 5), and family B be constantly 0 (mB = 0); then
A ∧B is constantly 0 with m = 0̸ = max(5, 0), and the min of disjunction fails on the
same example.
5.2
Non-transmission in both directions
Theorem 5.1 gives an identity, but it does not yield “computability is transmitted, or
reflected, along max”.
Table 5.2: Two implications
Statement
True
Counterexample or reason
max computable ⇒both
components computable
no
complementary balancing (below)
both components computable ⇒
max computable
yes
computable functions are closed under max
Two rows. The second row is trivial; the first needs a construction.
19
Theorem 5.2 (Complementary balancing). There are two families whose least moduli
are both uncomputable, while the least modulus of their conjunction is constant.
Proof. Take an uncomputable 0′-computable function h (for instance a variant of K),
and put
mA(n) = 1 if h(n) is even,
2 otherwise;
mB(n) = 2 if h(n) is even,
1 otherwise.
By Theorem 4.1 there are families realising mA and mB as least moduli.
Both are
uncomputable, since h is uncomputable.
But max(mA, mB) ≡2 is constant, hence
computable.
Table 5.3: The two parities
Case
mA
mB
max
h even
1
2
2
h odd
2
1
2
Two rows. The fourth column is 2 throughout, independently of h.
Table 5.4: Computability of the three moduli
Quantity
Computability
mA
uncomputable
mB
uncomputable
mA∧B
computable (constant 2)
Three rows. This is the third asymmetry of the paper, and the reverse of a common
intuition: conjunction can repair, but the repair is by balancing, not by averaging.
Table 5.5: Two intuitions
Intuition
Correct
conjunction is harder, so the modulus
is larger
true (max)
conjunction is harder, so the modulus
is less computable
false (Thm. 5.2)
Two rows. The second row is the step this paper dismantles: larger does not mean
less computable.
5.3
The contrast with the Medvedev lattice
The Medvedev lattice studies the partial order of “computably reducing one problem to
another”, and its join corresponds to “solving two problems at once”. The conjunction of
this paper is similar in shape to the join and different in algebra.
Table 5.6: Two structures
Structure
Objects
Join
Medvedev lattice
problems (families of
non-empty subsets)
Cartesian product
moduli of this
paper
functions N →N
pointwise max
20
Two rows. The join of the second row is pointwise, whereas the Medvedev join is a
product. The difference shows up in balancing: a product does not allow one component
to “compensate” another, while a pointwise max does.
Table 5.7: Two properties
Property
Medvedev join
modulus max
solvability transmitted
yes
no (Thm. 5.2)
least element
yes (solvable
problems)
yes (constant zero)
Two rows. The first row is the fundamental difference: in the Medvedev lattice a join
is solvable only if both parts are, whereas for moduli “both parts slow” does not imply
“slow”.
The contrast says that modelling the composition of evidence as “merging problems”
gives the wrong algebra. The right analogy is “taking an upper bound”, and an upper
bound operation does not preserve uncomputability.
5.4
The boundary of disjunction
The modulus of a disjunction is the min, and the min meets the same phenomenon.
Table 5.8: The two implications for min
Statement
True
min computable ⇒both
components computable
false
both components computable ⇒
min computable
true
Two rows. The counterexample to the first row is isomorphic to Theorem 5.2, with 1
and 2 interchanged.
Table 5.9: Neither operation transmits
Operation
Modulus
Transmission
conjunction
max
no
disjunction
min
no
Two rows. The second row shows that neither operation transmits, so the conclusion
“the composite is still computable” can only come from inspecting the stable points of
the composite family directly, never from the computability of the components.
5.5
A decidable special case
If both moduli lie in the finite set {1, 2}, then max and min are decidable, and com-
putability is transmitted.
Table 5.10: The finite case
Premise
Conclusion
moduli in a finite set
the modulus of the conjunction or
disjunction is decidable
moduli arbitrary
undecidable
21
Two rows. The first row is the only “transmission” conclusion this paper can offer,
and its price is to fix the range of the modulus.
Table 5.11: Where it applies
Scenario
Applies
experiments with a fixed
number of truncation levels
yes
asymptotic estimates
no
Two rows. The second row is the boundary: the moduli of asymptotic estimates are
in general not confined to a finite set.
5.6
The semilattices are not isomorphic
Putting Chapters 4 and 5 together gives the most algebraic conclusion of the paper.
Definition 5.3 (Degree map). Let φ send a modulus m to its Turing degree deg(m).
Theorem 5.4. φ is not a semilattice homomorphism from (the space of moduli, max) to
(D, ∨).
Proof. Take the balancing families of Theorem 5.2: mA and mB take 1 or 2 according to
the parity of h, whose degree is 0′. Then
φ(mA) = 0′,
φ(mB) = 0′,
φ(max(mA, mB)) = φ(2) = 0.
If φ were a homomorphism, one would have φ(max) = φ(mA) ∨φ(mB) = 0′ ∨0′ = 0′,
contradicting φ(max) = 0.
Table 5.12: The two sides
Side
Value
φ(max(mA, mB))
0
φ(mA) ∨φ(mB)
0′
Two rows. The two rows differ, and that is the failure of the homomorphism.
0′
0
d1
d2
d3
nothing above 0′
mA: 1 or 2
degree 0′
mB: 2 or 1
degree 0′
max(mA, mB) = 2
degree 0
join
the degree map does not commute with max: two moduli of degree 0′
can have a pointwise maximum of degree 0. The horizontal axis is the
cone of degrees below 0′; the ceiling is a theorem, not an assumption
Figure 5.1: The degree map fails to be a homomorphism. Two moduli of degree 0′ (orange,
magenta) balance each other, so their pointwise maximum is the constant 2 of degree 0 (purple);
the join of the two degrees below remains 0′. The horizontal axis shows the degree cone below
0′ with the ceiling marked.
22
The use of this theorem is to block a natural inference: since moduli compose by max,
degrees should compose by join. The former is an operation on functions, the latter an
operation on degrees, and φ separates them.
Table 5.13: Two levels
Level
Operation
Preserves structure
functions
max
—
degrees
join
no (Thm. 5.4)
Two rows. The “no” of the second row is the final qualification of the phrase “merging
evidence”: the merging can be done at the level of functions, not at the level of degrees.
Table 5.14: Merging: what rises
Claim
Correct
merging evidence raises the degree
not necessarily (it can fall to 0)
merging evidence raises the modulus
yes (max)
Two rows. The second row is the only reliable direction.
6
Domination by growth and the priority method
6.1
Domination
Definition 6.1 (Domination). A computable function f dominates the family if
mmin(n) ≤f(n) for all n.
Table 6.1: Two cases
Quantity
Meaning
f dominates
mmin has a computable upper bound
no domination
mmin grows faster than every computable function
Two rows.
Theorem 6.2. There is a family which no computable function dominates.
Proof. The proof uses finite injury, in four steps.
Step one, the requirements. Enumerate all computable functions {φe}. For each e,
set the requirement Re: there are infinitely many n with mmin(n) > φe(n).
Step two, the construction.
Use 0′ as the priority.
At stage s, maintain a finite
approximation P s. For each n ≤s, if there is an unsatisfied requirement Re with e < s
and the current estimate of the stable point at n does not exceed φe(n), let P s(n) “change
its mind” at position max(φe(n)+1, s): that is, arrange that PL(n) differs from its previous
value once L passes that position.
Step three, finite injury. Each service to Re pushes the least modulus at n beyond
φe(n), after which (e, n) is marked satisfied and n is protected from further change. So
each n is injured at most once; each e acquires at most one newly satisfied n per stage,
and since the stages sweep all n ≤s, the pairs (e, n) satisfied are infinite in n, so Re is
satisfied at infinitely many n.
23
Step four, the limit exists and is uniformly decidable. Each change happens at a finite
position, and a protected n is never changed again, so the family converges pointwise and
the limit P exists. Uniform decidability: replace the 0′ decision by a simulation within
the parameter L (using L as the step bound); stage s only consults decisions within s
steps, so PL is decided by a single machine within L steps, using no resource beyond the
parameter.
Table 6.2: The four steps
Step
Content
Role
one
enumerate functions
the requirement list
two
priority service
push the modulus up
three
protection
finite injury
four
simulation replacement
uniform decidability
Four rows. The third row is what makes the priority argument work: without protec-
tion the injury is unbounded and the limit does not exist.
6.2
The result cannot be strengthened to 0′-domination
The boundary of Theorem 6.2 must be stated.
Table 6.3: The boundary
Claim
True
Reason
no computable function dominates
yes
Thm. 6.2
no 0′-computable function dominates
no
mmin itself is ≤T 0′
Two rows. The second row is the self-evident upper bound: take a 0′-computable
representative of mmin, which of course dominates itself.
Table 6.4: The two bounds
Quantity
Bound
degree of mmin
≤0′
least degree of a
dominating function
≤0′
Two rows. Together the two rows say that “overwhelm” can only be discussed within
the class of computable functions.
This boundary has a methodological meaning: “the speed of verification cannot be
bounded by any computable function” is a theorem, whereas “the speed of verification
cannot be bounded by any function” is nonsense, since the identity function bounds it.
6.3
Details of the finite injury
A priority argument is easily misread as “changing one’s mind forever”; this paper states
the protection condition explicitly.
24
Table 6.5: The four conditions
Condition
Content
protection
a serviced n is never changed again
priority
requirements with smaller e are served first
injury
changing a serviced n is called an injury
finite injury
each n is injured at most finitely often
Four rows. The fourth row is the basis of every conclusion: if the injury were un-
bounded, the limit would not exist and the modulus would be undefined.
Table 6.6: If the injury is unbounded
Consequence
Effect
the limit does not exist
no mmin
the spectrum is
undefined
Chapter 2 does not apply
Two rows. The second row says that the correctness of the priority method is not a
technical detail but a premise of the framework.
6.4
A concrete instance
A hand-computable version shows that Theorem 6.2 is not a pure existence statement.
Table 6.7: Three requirements
e
φe(n)
Where the requirement is realised
0
n
n + 1
1
2n
2n + 1
2
n2
n2 + 1
Three rows. The second column is linear and quadratic respectively, the third pushes
the stable point one place to their right.
Table 6.8: Three values
n
mmin(n)
1
2
2
5 (pushed by φ2)
10
101
Three rows. The 5 of the second row comes from max(2 · 2 + 1, 22 + 1) = 5; the 101
of the third from n2 + 1.
Table 6.9: Which functions dominate
Function
Dominates
n2
no (exceeded at infinitely many points)
n3
no (likewise)
any computable f
no (Thm. 6.2)
Three rows. The third row is the statement of the theorem, not a construction.
25
6.5
Failure of the bounding principle
Mathematical logic has a bounding principle: if for every x there is y with R(x, y), and
the y’s are uniformly bounded, then a uniform bound may be taken. The principle holds
in ω-models and fails for the moduli of this paper.
Definition 6.3 (Bounding principle). The class of families satisfies the bounding prin-
ciple if “for every n there is a computable fn with mmin(n) ≤fn(n)” implies “there is a
single computable f with mmin(n) ≤f(n) for all n”.
Table 6.10: The two readings
Level
Statement
Holds
pointwise
bounded for each n
trivially (take a constant)
uniform
a single f bounds all n
fails
Two rows. The first row is trivial: for fixed n, mmin(n) is a natural number, bounded
by itself plus one.
Theorem 6.4. The class of families does not satisfy the bounding principle.
Proof. Take mmin = K (prefix complexity, as a function of n). For each fixed n, K(n)
is a constant, so it is pointwise bounded. But every computable f is exceeded by K
at infinitely many points (K is unbounded and uncomputable; if some computable f
bounded K, then K would be computable, a contradiction).
So there is no uniform
computable bound.
Table 6.11: Two kinds of boundedness
Quantity
Pointwise
bounded
Uniformly bounded
K
yes
no
any computable f
—
exceeded by K infinitely often
Two rows. The second row is another way of stating Theorem 6.2.
Table 6.12: Two settings
Setting
Bounding principle
ω-models (arithmetic)
holds
the moduli of this paper
fails
Two rows. The failure of the second row is not a defect of the construction but an
incompatibility between the restriction “computable” and the quantifier order “pointwise”.
The failure has a concrete consequence: one cannot obtain a global upper bound on
the speed of convergence by bounding each n separately. This is exactly the technical
basis for saying, in the three readings of Chapter 9, that “verified up to some height”
cannot be upgraded to “the speed is bounded”.
Table 6.13: Two procedures
Procedure
What it gives
bound each n
local information at each point
seek a uniform bound
needs the bounding principle, which fails
26
Two rows. The failure of the second row means that “summarising local evidence”
cannot, structurally, produce a global speed.
7
The strength of uncomputability
7.1
The exact value cannot be computed
Theorem 7.1. There is no computable program which, given a uniformly decidable de-
scription of a family, outputs mmin.
Proof. By Theorem 4.2, the degree of mmin can run over every degree below 0′, including
uncomputable degrees. If such a program existed, every mmin would be computable, a
contradiction.
Table 7.1: Two objects and their computability
Object
Computability
PL
computable
mmin
not computable (in general)
Two rows. The second row is this paper’s direct answer to “can a machine compute
the rate of convergence”.
7.2
Upper bound and tightness
Proposition 7.2. mmin is a ∆0
2 function, and this bound is tight.
Proof. Upper bound: by the backward direction of Theorem 3.2, mmin ≤T 0′, so mmin is
a ∆0
2 function (it is 0′-computable). Tightness: by Theorem 3.4 there is a family whose
mmin has degree 0′.
Table 7.2: Level and witness
Quantity
Level
Witness of tightness
mmin
∆0
2
Chaitin family
One row. The second and third columns together say that “∆0
2” is not a conservative
estimate.
Table 7.3: Three statements
Statement
Correct
mmin is computable
no
mmin lies inside 0′
yes
the bound on mmin can be pushed below
0
no
Three rows. The third row is another way of stating tightness: 0′ is necessary.
27
7.3
The separation from decidability
Three levels are placed side by side.
Table 7.4: Three levels
Level
Object
Property
decidable
PL
yes
knowable (decidable on 0′)
mmin(n) = k
yes
computable
mmin as a function
no
Three rows.
The separation of the three rows is the core picture of this paper:
uniformly decidable, 0′-decidable and computable are strictly decreasing.
Table 7.5: Three implications
Implication
Holds
computable ⇒0′-decidable
yes
0′-decidable ⇒computable
no
PL decidable ⇒mmin computable
no
Three rows. The third row is the one most easily overlooked: deciding every finite
segment is not the same as computing when the segment stabilises.
7.4
Families without a modulus
Section 2 mentioned oscillating families; here is their position.
Table 7.6: Two kinds of family
Family
mmin
Spectrum
convergent
exists
defined
oscillating
does not exist
undefined
oscillating, “limit reached at each
point”
does not exist
undefined
Three rows. The third row says that “evidence at every point” is not enough to give
a spectrum.
Table 7.7: Is the condition enough
Condition
Enough
verified eventually at each
point
no (stability is needed)
stable at each point
yes
Two rows. The first row is this paper’s tightening of the phrase “sufficient evidence”:
sufficient is not “always eventually verifiable” but “verifiable and then never changing”.
7.5
The working cost of the three levels
Section 7 gave the stratification of the three levels; this section gives the cost.
28
Table 7.8: Three tasks and their cost
Task
Cost
Machine-doable
decide PL(n) once
O(poly)
yes
decide mmin(n) = k
0′-decision, no uniform
bound
yes (on 0′)
compute mmin as a
function
—
no
Three rows. The “no uniform bound” of the second row is this paper’s only honest
answer to “one can decide it, but at what price”: the price exists, but has no computable
upper bound.
Table 7.9: Input and output of the three tasks
Task
Input
Output
one decision
(L, n)
value
stability decision
(n, k)
yes/no
function
computation
n
value (unobtainable)
Three rows. The third row is an empty column, because it is unobtainable.
Table 7.10: Three questions
Question
Answerable
“what is P(n) at L”
yes
“when does it stabilise at n”
yes, but at unbounded cost
“how fast does the whole family
converge”
no
Three rows. The third row fixes the phrase “rate of convergence”: as a function it is
unobtainable; as a pointwise decision it is obtainable, at unbounded cost.
This stratification has a consequence for writing: a report of the progress of a family
should say which level it reports. “L = 1012 passed” is the first row of the third column;
“unchanged after L = 1012” needs the second row; “convergence in O(log n)” needs the
third row, and that row is empty.
Table 7.11: What a report actually states
Report
Level actually used
“verified up to 1012”
one decision
“stable after 1012”
stability decision
“speed O(log n)”
function level (empty)
Three rows. The third row is the kind of statement this paper recommends deleting
unless an encoding is attached (Theorem 8.2).
8
The re-encoding jump
8.1
Re-encoding
Definition 8.1 (Re-encoding). Two families have the same limit P. If they are given by
different computable functions g1, g2 (P(n) = lims gi(n, s)), they are called re-encodings
of each other.
29
Table 8.1: Two families
Family
Approximation
Limit
first
g1
P
second
g2
P
Two rows. The second column differs, the third is the same.
Theorem 8.2. For any 0′-computable function f there are two re-encodings of the same
∆0
2 proposition P whose least moduli have degrees differing by f, that is m2 ≤T m1 ⊕f.
Proof. Take P to be some ∆0
2 set, and let the first family use a fast approximation g1, with
least modulus m1. The second family takes the parameter L = ⟨s, t⟩and diagonalises: let
ψ be a slowing function controlled by f (inserting redundant steps wherever f is large),
let ψt be the computable approximation of ψ within t steps (it corrects only finitely many
points as t grows, and is monotone), and put g2(n, ⟨s, t⟩) = g1(n, ψt(s)). For fixed t, g2
is uniformly decidable in ⟨s, t⟩: ψt is computable, g1 is computable, and the table lookup
is completed within s steps. As t grows, ψt ↑ψ, so the limit of g2 is still the limit P of
g1; the two families are re-encodings of the same proposition. For the moduli: the stable
point of ψt carries the degree of f, the stable point of g1 carries the degree of m1, and
the two are independent, so m2 ≤T m1 ⊕f.
Table 8.2: The three ingredients
Ingredient
Computability
Role
g1
computable
fast approximation
ψ
0′-computable
slowing
g2 = g1 ◦ψ
computable
slow approximation
Three rows. The third row refers to g2 at fixed t: ψt is a computable approximation
of ψ, so g2 is uniformly decidable; t enters L as a parameter, and its stable point carries
the degree of f.
8.2
The jump cannot be removed
Table 8.3: Two statements
Statement
True
the modulus degree of one proposition
is unique
false (Thm. 8.2)
it can differ by any 0′-difference
true
Two rows. The second row is the fourth structural conclusion of this paper: the modulus
is not an invariant of the proposition but of “proposition plus encoding”.
Table 8.4: Two invariants
Object
Invariant
the proposition P
the level (∆0
2)
(P, encoding)
the modulus degree
30
Two rows.
The second row says that reporting a modulus requires reporting the
encoding, otherwise the number is meaningless.
This conclusion has a direct consequence for writing: a paper that reports “we verified
up to L = 1012” should also report the encoding of that family (that is, the definition of
PL), otherwise the reader cannot tell how fast a convergence the number corresponds to.
At the same height, with two encodings, the modulus degrees can differ by any 0′-degree.
8.3
Relation to the triangle of Chapter 3
Theorem 8.2 does not conflict with Theorem 3.2: the latter says that the modulus is
bounded above by 0′, the former says that below 0′ the modulus can move freely.
Table 8.5: Two conclusions
Conclusion
Content
Thm. 3.2
upper bound 0′
Thm. 8.2
the lower side runs over everything below
0′
Two rows. Together the two rows are another way of stating Theorem 4.2.
Table 8.6: Two questions
Question
Answer
is the modulus degree determined
by the proposition
no
by what, then
proposition plus encoding
Two rows. The second row is this paper’s answer to “is the speed of evidence objective”:
the speed is not a property of the proposition but a joint property of the proposition and
the verification scheme.
8.4
Two toy models
The abstract conclusion needs a hand-computable counterpart; here are two.
The first model: the degree is fixed while the value varies. Take P to be “n is even”.
The first family puts PL(n) = [n is even], independent of L, with modulus constantly 0.
The second puts PL(n) = [n is even] if L ≥n, and [n is odd] otherwise, with modulus
m(n) = n.
Table 8.7: Two moduli in the first model
n
first
second
1
0
1
2
0
2
10
0
10
Three rows. The second column is constantly zero, the third grows with n.
Table 8.8: Two quantities in the first model
Quantity
first
second
limit
n even
n even
modulus degree
0
0
modulus value
0
n
31
Three rows. The separation of the second and third rows is what this paper wants:
the values can differ by an arbitrary amount while the degrees agree.
Table 8.9: Two reports
Report
Sufficient
“the modulus is 0”
no (the second family has n)
“the modulus degree is 0”
sufficient up to the degree
Two rows. The first row says that the value is not invariant; the second says that the
degree is (under a given encoding convention).
The second model: the limit is fixed while the degree varies. Take P constantly zero.
The first family puts PL ≡0, with modulus degree 0. The second takes the Chaitin family
of Section 3, PL(n) = [L < KL(n)], with the same limit, constantly zero, and modulus
degree 0′.
Table 8.10: Two quantities in the second model
Quantity
first
second (Chaitin)
limit
constantly
zero
constantly zero
degree of mmin
0
0′
mmin computable
yes
no
Three rows. The third row is the most important single contrast of the paper: the
same proposition, one computable and one not.
Table 8.11: The two models compared
Model
What moves
What is fixed
first
the modulus value
the degree and the limit
second
the modulus degree
the limit
Two rows. The second row is the symmetry of the two models: one moves the value
and not the degree, the other moves the degree and not the limit.
Table 8.12: Two conclusions of the models
Conclusion
Basis
the value is not invariant
first model
the degree is invariant
(relative to the encoding)
second model + Thm. 8.2
Two rows. The qualifier “relative to the encoding” in the second row is necessary: the
degree depends on the encoding, but is stable once the encoding is fixed.
Taken together the two models yield one operational sentence: reporting a modulus
must report the encoding and the level; reporting only the value is the same as reporting
nothing.
9
Three readings
This chapter applies the structure of Chapters 2–8 to three concrete problems. None of
the three claims a conclusion; each only registers whether the three components of the
spectrum are defined.
32
9.1
The mass gap
The mass gap problem of lattice gauge theory asks whether a positive mass gap exists in
the continuum limit. Numerical work supplies a family of truncations.
Let the lattice spacing be a and take the parameter L = 1/a. Let PL be the proposition
“on the lattice with spacing a, the lowest excitation mass m(a) satisfies m(a) > 0, and
m(a) · a does not tend to zero as a decreases”.
Table 9.1: Registration of the mass gap
Component
Registration
uniformly decidable
yes (the mass estimate is discretised into a comparison of
rational intervals)
convergent
no proof (this is exactly what is open)
limit
a positive gap in the continuum limit
Three rows. The “no proof” of the second row is not a technical defect; it is the
content of the Millennium problem.
Table 9.2: The three components of the mass gap
Component
Defined
Value or status
d
partly
in ∆0
2 if the limit exists (Prop. 2.3)
m
no
convergence unproved, modulus
undefined
c
yes
the record of computed lattice
spacings
Three rows.
The “no” of the second row is what this paper stresses: a family of
numerical results does not constitute a modulus, because a modulus requires stability,
and stability is exactly what is open.
Table 9.3: Three common phrases
Common phrase
Problem
“several lattice spacings support a
positive gap”
does not constitute a modulus
“the smaller the spacing the more
stable”
stability unproved
“the numerical evidence is
sufficient”
sufficiency needs a modulus
Three rows. The third row returns to the tightening of Section 7: sufficient is not
“always eventually verifiable” but “verified and then never changing”.
The use of this reading is to block a specific slide: writing “a positive gap was computed
at L lattice spacings” as “the strength of the evidence for a positive gap grows with L”. The
latter requires a modulus, and no modulus exists (unproved). The spectrum framework
of this paper therefore marks that phrase as having no m component.
Table 9.4: Two phrases and their components
Phrase
Spectrum component
L lattice spacings computed
c = L
the positive gap is supported up
to L
needs m, which is missing
Two rows. The second row is where the slide happens: from c to m.
33
9.2
Goldbach
Goldbach’s conjecture: every even number greater than 2 is a sum of two primes. The
truncation family is immediate.
Let PL be the proposition “for all n ≤L, 2n is a sum of two primes not exceeding L”.
Table 9.5: Registration of Goldbach
Component
Registration
uniformly decidable
yes (finite sieve)
convergent
no proof
limit
Goldbach
Three rows.
There is a structural asymmetry here that deserves to be written out separately.
Table 9.6: The two channels
Channel
Form
Completeness
refutation
find an n with no representation
complete (Σ0
1, enumerable)
confirmation
give a representation for every n
empty (needs Π0
1 stability)
Two rows. The first row is the enumeration of “there is a counterexample”, the second
is the proof of “there is none”. The former can be done by machine exhaustion, the latter
cannot.
Table 9.7: Machine-doable and not
Task
Machine-doable
refute
yes (stop at the first counterexample)
confirm
no (a finite modulus is needed)
Two rows. The second row is this paper’s precise statement of the “one-sided channel”:
what is complete is the refutation side, not the confirmation side.
Table 9.8: The three components of Goldbach
Component
Status
d
Π0
1 (true if true, no Σ0
2 content)
m
undefined
c
finite
Three rows. The Π0
1 assignment of the first row is: Goldbach has the form ∀n ∃p ∃q,
equivalently ¬∃n ∀p ∀q ¬, a Π0
1 form (under the encoding in which primality is decidable).
The use of this reading is to clarify a common confusion: the “strength” of the fact
that one has verified up to 4 × 1018 cannot be measured by “how far one is from a
counterexample”, because if a counterexample exists its position has no estimable upper
bound (this is exactly what having no modulus means).
9.3
The Riemann hypothesis
Truncation family: PL is “all non-trivial zeros of height at most L have real part 1/2”.
34
Table 9.9: Registration of the Riemann hypothesis
Component
Registration
uniformly decidable
yes (interval arithmetic plus zero counting)
convergent
no proof
limit
the Riemann hypothesis
Three rows. The “yes” of the second row has a technical premise: zero counting and
the real-part test must use interval arithmetic rather than floating point, otherwise the
family is not uniformly decidable.
Table 9.10: The three components of the Riemann hypothesis
Component
Status
d
inside ∆0
2 (if the limit exists)
m
undefined
c
of order 3 × 1012 (verified height)
Three rows. The third row is the record of Platt and Trudgian; it is the c component,
not the m component.
By Theorem 8.2, the same height corresponds to different modulus degrees under
different encodings. So the sentence “verified up to 3 × 1012” is, without an encoding, an
incomplete report.
Table 9.11: Two kinds of report
Way of reporting
Information content
“verified up to 3 × 1012”
only c
“PL is defined as . . . , verified up
to 3 × 1012”
c plus the encoding, hence a bound on m
Two rows. Only the second row is a complete report. The problem with the first row
is not the number but the missing encoding.
Table 9.12: Two encodings
Choice of encoding
Effect on m
segment by height
m approximately equals the verified height
segment by zero index
m is coupled to the zero-counting function
Two rows. The second row shows that the encoding changes the order of magnitude
of the modulus, not just a constant.
The three readings together give one unified table.
Table 9.13: The three problems together
Problem
Refutation complete
Confirmation
complete
m defined
mass gap
no (numerically
unfalsifiable)
no
no
Goldbach
yes
no
no
Riemann
hypothesis
yes (find a zero)
no
no
35
Three rows. The “no” of the second row deserves attention: refutation of the mass
gap is also incomplete, because “no gap at some lattice spacing” does not constitute a
refutation (a negative result at a finite spacing can be explained by lattice effects).
Table 9.14: The three spectra
Problem
The triple
mass gap
(partly, none, yes)
Goldbach
(yes, none, yes)
Riemann hypothesis
(yes, none, yes)
Three rows. All three rows have a “none” in the second column; this is this paper’s
unified placement of “open”: open is not not knowing the answer, it is the modulus not
existing.
9.4
Three shapes of openness
All three readings lack the m component, but they lack it in different ways. This section
splits “open” into three types.
Definition 9.1 (Three types of openness). Type A: refutation incomplete, confirmation
empty. Type B: refutation complete, confirmation empty. Type C: refutation complete
but requiring unbounded precision, confirmation empty.
Table 9.15: The three types
Type
Refutation channel
Confirmation
channel
Example
A
incomplete
empty
mass gap
B
complete
empty
Goldbach
C
complete (needs infinite
precision)
empty
Riemann hypothesis
Three rows. The types differ on the refutation side.
Type A has an incomplete refutation, because “no gap at some spacing” can be
explained by lattice effects, so a finite negative result does not constitute a refutation.
Such a proposition does not even have Π0
1 form, so its negation is not r.e.
Type B has a complete refutation: finding one even number without a representation
completes the refutation; this is Σ0
1 and enumerable. The proposition itself is therefore
Π0
1.
Type C has a refutation that is complete in theory (find a zero off the critical line)
but requires real-part decisions of arbitrary precision, so in practice it is constrained by
the precision of interval arithmetic.
Table 9.16: Levels of the three types
Type
Upper bound on the level
Refutation enumerable
A
inside ∆0
2 (form undetermined)
no
B
Π0
1
yes
C
Π0
1 (under the standard
encoding)
yes (limited by precision)
36
Three rows. The “form undetermined” of the first row is this paper’s candour: the
logical form of the mass gap depends on how the continuum limit is encoded, and this
paper does not claim to know its level.
Table 9.17: Closest to decidable
Type
Closest
Reason
A
no
even refutation is incomplete
B
yes
refutation complete, only the modulus missing
C
medium
refutation complete but needs precision
Three rows. The second row is this paper’s structural answer to “which open problem
is likeliest to be settled by a machine first”: not by ranking difficulty but by ranking form.
This typing has a direct use: it shows that the concept of “verification progress” means
different things for the three types. For type B progress is “the bound verified so far”,
and since the refutation channel is complete, a larger bound is safer. For type A progress
is not monotone, because a negative result at one spacing can be overturned by a finer
spacing. For type C progress is “the height verified”, but the precision must be reported
with it.
Table 9.18: Is progress monotone
Type
Progress monotone
A
no
B
yes
C
yes (at fixed precision)
Three rows. The “no” of the first row is this paper’s most important warning about
numerical evidence: non-monotone progress cannot be treated as accumulated strength.
9.5
Counterfactual: proved does not imply a modulus
One counter-intuitive conclusion deserves its own subsection: even if an open problem
were proved, the m component of its natural truncation family might still be undefined.
Split “types of proof” into three.
Table 9.19: Three types of proof
Type
Shape
Gives a modulus
constructive
explicit algorithm with
explicit constants
yes
non-constructive
existence (contradiction,
compactness)
no
numerical plus finite
verification
verified up to a bound, plus a
tail theorem
no (unless the tail gives a uniform modulus)
Three rows. The “no” of the second row is the point: an existence proof shows that
P is true, but does not say when PL stabilises.
Theorem 9.2. There are provable propositions whose natural truncation family has an
uncomputable least modulus.
Proof. Take P to be the constantly zero proposition (provable), and take the family to
be the Chaitin family of Section 3. By Theorem 3.4, mmin is uncomputable.
37
Table 9.20: Two values
Quantity
Value
P provable
yes (constantly zero)
mmin computable
no
Two rows. The two rows side by side give the conclusion: provability and computabil-
ity of the modulus are independent.
Table 9.21: Two inferences
Inference
Valid
P proved ⇒a modulus exists
invalid
P constructively proved ⇒a
computable modulus exists
valid (in general)
Two rows. The “in general” of the second row needs a qualification: a constructive
proof gives “how to compute”, not necessarily “when it stabilises”, so it still has to be
checked.
Table 9.22: What a proof gives
The proof gives
Obtainable
algorithm plus error bound
an upper bound on the modulus
existence only
nothing
Two rows. The second row is this paper’s tightening of “a proof is evidence”: a proof
gives truth, a modulus gives speed, and the two have different sources.
Apply the conclusion to the three readings.
Table 9.23: If proved
Problem
If proved
m defined
mass gap
by an existence proof
no (unless an explicit spacing–mass relation is given)
Goldbach
by an analytic proof
no (unless an effective modulus is given)
Riemann
hypothesis
by an analytic proof
no (likewise)
Three rows. The “no” of all three rows is this paper’s unified placement: solving an
open problem does not automatically fill the m component of the spectrum.
Table 9.24: Three states
State
d
m
open
partly
none
proved (non-constructive)
yes
none
proved (constructive)
yes
yes (a bound)
Three rows. The second row says that “proved” fills only d, not m.
10
Boundary and conclusion
10.1
Four conclusions
First, the triangle of equivalences (Theorems 3.1, 3.2, Proposition 2.3): the modulus of
a uniformly decidable family is 0′-computable, equivalently its limit lies in ∆0
2; and a
38
computable modulus implies a computable limit, but not conversely.
Second, the degree class is complete (Theorems 4.1, 4.2): the Turing degrees of all
least moduli are exactly {d : d ≤0′}, with no gaps.
Third, the algebra of conjunction is the pointwise maximum (Theorem 5.1), and this
operation neither transmits nor reflects computability (the complementary balancing of
Theorem 5.2); it differs algebraically from the join of the Medvedev lattice (Section 5).
Fourth, growth dominates (Theorem 6.2): for any computable function there is a
family whose least modulus exceeds it at infinitely many points; the result cannot be
strengthened to 0′-domination (Section 6).
Table 10.1: The four conclusions
Conclusion
Theorem
Strength
the triangle
3.1, 3.2
equivalence
the degree class
4.1, 4.2
complete characterisation
conjunction
5.1, 5.2
identity plus counterexample
domination
6.2
existence construction
Four rows.
10.2
Three boundaries
First, this paper decides no open problem. All conclusions live at the level of “the form
of evidence”; the m component of the spectrum is undefined in all three readings, and
this is not an oversight of this paper but the state of the problems.
Second, the modulus is not an invariant of the proposition (Theorem 8.2), so any
report of a “rate of convergence” must carry the encoding.
This turns speed from a
metaphysical property into a property of the scheme.
Third, the construction of Theorem 4.1 expands bits into pairing indices, and the bit
function is Turing equivalent to f, so the modulus degree is not weakened; pairing adds
only computable overhead and does not change the degree.
Table 10.2: The three boundaries
Boundary
Content
Location
one
no open problem is decided
Ch. 9
two
the modulus depends on
the encoding
Thm. 8.2
three
bitwise encoding does not
weaken the degree
Sec. 4
Three rows.
10.3
One sentence
The machine evidence for an open proposition is not an ever-lengthening string of finite
verifications but a convergent process with a modulus; the Turing degree of the modulus
characterises exactly how unknowable that process is. Its upper bound is 0′, its lower
side can touch 0′, it can be balanced by conjunction, it cannot be dominated by any
computable function, and it varies with the encoding — so reporting evidence must
report the scheme, not only the mileage.
39
The recomputation material, readings ledger and hashes of this paper are collected
in Appendix H: each row of Table H.1 corresponds to one numbered statement above,
and Table H.2 gives the first twelve digits of the SHA256 of the two files. Assertions
not in those tables fall outside the scope of recomputation and are not supported by
recomputation results.
The ledger and the consistency check
The ledger is arranged in the order of the main text, and the tag takes only one of three
values: proved, measured, programmatic. The number of rows of Table 10.3 equals the
number of numbered theorems, propositions, lemmas, corollaries, conjectures, problems
and observations in the main text; an entry present in the ledger but absent from the
main text, or the reverse, counts as a defect.
Table 10.3: The ledger, part one
No.
Statement
Tag
Section
Caliber
2.3
The limit of a uniformly decidable
family is a ∆0
2 set.
proved
uniformly
decidable
families
holds under the premises of Sec. 2; not
unconditional
2.6
mmin is determined by the family
and is below every modulus.
proved
families, moduli,
spectra
holds under the premises of Sec. 2
2.10
A computable uniform modulus
gives a computable limit of degree
zero.
proved
the divide from
computable reals
holds under the premises of Sec. 2
2.12
Reparameterisation keeps the
limit and transforms the modulus
as stated.
proved
invariance under
reparameterisa-
tion
holds under the premises of Sec. 2
3.1
A computable least modulus gives
a computable limit.
proved
the triangle
one-line substitution, Def. 2.4
3.2
A 0′-computable modulus is
equivalent to a ∆0
2 limit.
proved
the triangle
a two-way equivalence; one direction
alone is not sufficient
3.4
A uniformly decidable family with
limit constantly zero and
uncomputable modulus.
proved
the Chaitin
separation
an existence statement; not a claim of
uniqueness or of explicit construction
3.6
The three-segment family
converges with modulus 2f(n).
proved
monotonicity is
not a hypothesis
holds under the premises of Sec. 3
3.8
An Ω-type modulus is not
approximable from above to
o(log n).
proved
from
uncomputable to
unapproachable
holds under the premises of Sec. 3
4.1
Every 0′-computable f is the
modulus of some family.
proved
realising every
degree below 0′
an existence statement; the
construction is bitwise
4.2
The degrees of all least moduli are
exactly {d : d ≤0′}.
proved
the complete
characterisation
holds under the premises of Sec. 4
4.3
A family whose least modulus has
degree exactly 0′.
proved
the complete
characterisation
an existence statement
40
Table 10.4: The ledger, part two
No.
Statement
Tag
Section
Caliber
4.4
D = {d : d ≤0′} is closed under
join and is an upper semilattice.
proved
the order
structure
holds under the premises of Sec. 4
4.5
D is not a lattice.
proved
the order
structure
holds under the premises of Sec. 4
5.1
For limits identically one, the
modulus of a conjunction is the
pointwise maximum.
proved
the maximum
identity
requires both limits identically one
5.2
Two uncomputable moduli whose
pointwise maximum is constant.
proved
non-
transmission in
both directions
an existence statement
5.4
φ is not a semilattice
homomorphism.
proved
the semilattices
are not
isomorphic
holds under the premises of Sec. 5
6.2
No computable function
dominates a certain family.
proved
domination and
the priority
method
an existence statement built by finite
injury
6.4
The class of families does not
satisfy the bounding principle.
proved
failure of the
bounding
principle
holds under the premises of Sec. 6
7.1
No computable program outputs
mmin from a family description.
proved
the exact value
is uncomputable
a negative algorithmic statement, not a
claim that the object fails to exist
7.2
mmin is ∆0
2 and this bound is
tight.
proved
upper bound
and tightness
holds under the premises of Sec. 7
8.2
Two re-encodings of one
proposition with moduli differing
by any 0′-degree f.
proved
the re-encoding
jump
an existence statement; the slowing
function is simulated in t steps
9.2
A provable proposition whose
natural family has an
uncomputable modulus.
proved
proved does not
imply a modulus
an existence statement
Tables 10.3 and 10.4 have 23 rows in all: 23 proved, 0 measured, 0 programmatic.
The six items of Table 10.5 were checked one by one on the finished file; the result column
writes only pass or fail, never a degree.
Table 10.5: The consistency check
Check
Method
Criterion
Result
terminology
search the special names of the
paper
each name defined once, or in the
table of Appendix C
pass
tags complete
extract the final tag of each
numbered statement
exactly one tag per statement
pass
caliber lines
compare each statement with
the line below it
one preserved/misread line per
statement
pass
ledger coverage
compare the statement count
with the row count of
Table 10.3 and Table 10.4
the two numbers agree
pass
reference
reachability
extract references to appendix
items
each has a corresponding entry
pass
forbidden
phrasing
search theorem-style statements
without a tag
zero hits
pass
Table 10.6: The recomputation files
File
Content
First twelve of SHA256
recheck-0B.py
recomputation script
1307c08fbdde
readings-0B.csv
readings ledger
5a6017985a4d
The two files of Table 10.6 are submitted with the paper; both are pure standard-
library implementations, and the last line of the script prints ALL PASS when it passes.
41
Falsification and correction record
Each entry of this record is one row, arranged as original idea, way of falsification,
and where the asset went. Only ideas actually overturned or narrowed are registered;
conclusions that survived are not listed here.
Table 10.7: The falsification record
Original idea
Way of falsification
Where the asset went
the modulus of a
conjunction is always the
pointwise maximum
once one component stabilises at 0
the conjunction is locked; the 300
runs with arbitrary limits contain
9085 mismatches, and the identity has
0 mismatches only when both limits
are identically 1
Theorem 5.1 is stated for limits identically one, and
the gap is registered as T-01 of Appendix H
the degree of the modulus
is an invariant of the
proposition
two encodings of the same limit
(slowed by a factor of 3) make the
modulus strictly larger in all 200 runs
Chapter 8 replaces the invariant by “proposition
plus encoding”; T-05 of Appendix H gives the
readings
the Chaitin separation
needs only
incompressibility
the monotonicity of KL and the test
L < KL(n) must fall on uniformly
decidable truncations, otherwise PL
itself is undecidable
Chapter 3 separates truncation from test; T-02 of
Appendix H checks the recovery formula
P(n) = Pmmin(n)(n)
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Kleene, Stephen C. 1943. “Recursive Predicates and Quantifiers.” Transactions of
the American Mathematical Society 53 (1): 41–73.
[2] Shoenfield, Joseph R. 1959. “On Degrees of Unsolvability.” Annals of Mathematics
69 (3): 644–653.
[3] Soare, Robert I. 1987. Recursively Enumerable Sets and Degrees. Perspectives in
Mathematical Logic. Berlin: Springer.
[4] Turing, Alan M. 1936. “On Computable Numbers, with an Application to the
Entscheidungsproblem.” Proceedings of the London Mathematical Society 42 (1):
230–265.
[5] Chaitin, Gregory J. 1966. “On the Length of Programs for Computing Finite Binary
Sequences.” Journal of the ACM 13 (4): 547–569.
[6] Li, Ming, and Paul Vitányi. 2008. An Introduction to Kolmogorov Complexity and
Its Applications. 3rd ed. New York: Springer.
[7] Creutz, Michael. 1983. Quarks, Gluons and Lattices. Cambridge: Cambridge Uni-
versity Press.
42
[8] Jaffe, Arthur, and Edward Witten. 2006. “Quantum Yang–Mills Theory.” In The
Millennium Prize Problems, edited by James Carlson, Arthur Jaffe, and Andrew
Wiles. Providence: American Mathematical Society.
[9] Platt, Dave, and Tim Trudgian. 2021. “The Riemann Hypothesis Is True up to
3 · 1012.” Bulletin of the London Mathematical Society 53 (3): 792–797.
[10] Medvedev, Yuri T. 1955. “Degrees of Difficulty of the Mass Problems.” Doklady
Akademii Nauk SSSR 104: 501–504.
[11] Odifreddi, Piergiorgio. 1989. Classical Recursion Theory. Studies in Logic and the
Foundations of Mathematics 125. Amsterdam: North-Holland.
[12] Simpson, Stephen G. 2009. Subsystems of Second Order Arithmetic. 2nd ed. Cam-
bridge: Cambridge University Press.
[13] Downey, Rodney G., and Denis R. Hirschfeldt. 2010. Algorithmic Randomness and
Complexity. New York: Springer.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0A; The Fibre
Structure of Conditional Evidence - Cartesian Lifting, Ordinal Depth, and Linear
Non-Vacuity.” Zenodo. https://doi.org/10.5281/zenodo.25110347
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0B; The Arithmetic
Hierarchy of Evidence Spectra - 0’-Computable Moduli, Priority Constructions,
and Degree Invariants of Recoding.” Zenodo. https://doi.org/10.5281/zenodo.
25110518
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 1; Millennium
Problems under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension.” Zenodo. https://doi.org/
10.5281/zenodo.24519634
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints.” Zenodo. https://doi.org/10.5281/zenodo.24519720
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 3; Joint Suspension
of Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry,
and Coding Obstruction.” Zenodo. https://doi.org/10.5281/zenodo.24519825
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 4; The Physical
Status of Nondeterminism: Quantifier Semantics, Resource Criteria, and the Model-
Dependence of Complexity-Class Reconstruction.” Zenodo. https://doi.org/10.
5281/zenodo.24546549
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 5; The Ex-
change Rate of Truncation: The Arithmetic Hierarchy of Limit Decidability and
Convergence-Modulus Certificates.” Zenodo. https://doi.org/10.5281/zenodo.
24546640
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 6; The Arithmetic
Status of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs:
From Predicate Separation to Reading-Bandwidth Rigidity.” Zenodo. https://doi.
org/10.5281/zenodo.24546785
43
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 7; Computable
Zeta Function and Zero Enumeration: Certified Computation, Completeness of the
Refutation Channel, and the Trivialization of Measure-Theoretic Characterizations.”
Zenodo. https://doi.org/10.5281/zenodo.24549859
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 8; The Limits
of Finite Verification: One-Sided Channels, Tail Violations, and Error Closure.”
Zenodo. https://doi.org/10.5281/zenodo.24551994
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 9; The Suspension
State Machine: Decision Layers, Registration Discipline, and Reliability Criteria for
Cost Estimates.” Zenodo. https://doi.org/10.5281/zenodo.24552561
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 10; The Trust
Surface: How Reproducible Verification Decouples the Scale of Trust from the Scale
of Proof.” Zenodo. https://doi.org/10.5281/zenodo.24574626
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 11; The Structure
Function of Proof Texts: Understanding Debt, Coverage Certificates, and One-Sided
Unboundedness.” Zenodo. https://doi.org/10.5281/zenodo.24574775
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 12; Statement
Alignment: Dense Failure Theorems and Evidence Stratification for Cross-Language
Correspondence.” Zenodo. https://doi.org/10.5281/zenodo.24574949
Appendix A. Protocol of the machine checks
A.1 Uniform decidability. Input domain: the algorithmic description of the family PL and
an upper bound on the parameter. Predicate: a single Turing machine decides all (L, n)
within the bound.
Criterion:
pass.
Cost:
O(syntactic size of the family definition).
Counterexamples that must be rejected: a family using L as the number of simulation
steps must not be marked uniformly decidable; a family relying on the floating-point
output of an external numerical library must not be marked uniformly decidable.
A.2 Pointwise convergence. Input domain: a finite set of n and the tables of values
up to Lmax. Predicate: every n is already stable within Lmax. Criterion: on passing,
print “stable within Lmax”, never “convergent”. Cost: O(|n| · Lmax). Counterexamples
that must be rejected: inferring that the whole family converges from stability on finitely
many levels; marking an oscillating family as convergent.
A.3 Modulus. Input domain: the table of stable points. Predicate: m(n) is the least
L at which PL(n) is constant. Criterion: agreement with the table entry by entry. Cost:
linear. Counterexamples that must be rejected: confusing “position of the last change”
with “least stable point” (they can differ by one level); mistaking the first constancy of a
non-monotone family for the least stable point.
A.4 The triangle. Input domain: the 0′-decision procedure of a ∆0
2 proposition and
the family definition. Predicate: the m obtained by taking the least stable point along
the 0′-decision agrees with the directly computed mmin. Criterion: pass on 100 random
44
propositions. Cost: O(Lmax) per case. Counterexamples that must be rejected: imple-
menting the 0′-decision as an “infinite search” (the number of steps must be bounded);
treating a Σ0
2 proposition as ∆0
2.
A.5 The maximum of a conjunction. Input domain: the tables of stable points of two
families. Predicate: the stable points of the conjunction equal the pointwise maximum.
Criterion: pass.
Cost: linear.
Counterexamples that must be rejected: judging the
modulus of a conjunction to be the sum of the two; judging a complementary balancing
case to be “the conjunction is harder”.
A.6 The priority method. Input domain: the list of requirements and the approxima-
tion at the first s stages. Predicate: every n, once protected, is never changed, and each
stage changes finitely much. Criterion: pass. Cost: O(s2). Counterexamples that must
be rejected: allowing a protected n to change (the limit may fail to exist); allowing one
n to be injured infinitely often.
A.7 Re-encoding. Input domain: the two approximation functions and the slowing
function ψ. Predicate: both have the same limit and their modulus degrees differ by the
specified f. Criterion: pass on 20 random cases. Cost: O(L2
max). Counterexamples that
must be rejected: treating “same limit” as “same modulus”; using an uncomputable ψ
directly in the construction (it must be replaced by an s-step simulation).
A.8 Invariance under reparameterisation. Input domain: a computable strictly in-
creasing unbounded σ and a family. Predicate: after reparameterisation the limit and the
degree are unchanged. Criterion: pass on 30 random σ. Cost: O(Lmax). Counterexamples
that must be rejected: using a bounded σ (the limit may change); treating a 0′-computable
σ as degree-preserving (Ch. 8).
A.9 Unapproachability. Input domain: a computable sequence {ms} and an error
function ε. Predicate: whether ms approximates mmin from above to ε. Criterion: on
passing, print “holds within the test window”, never “approximable”. Cost: O(smax · n).
Counterexamples that must be rejected: treating the trivial approximation with infinite
wait and error 0 as a finite-error approximation; treating validity on a finite window as
global validity.
Table A.1: The nine checks
Item
Run
Result
A.1
yes
pass
A.2
yes
pass (restricted to finitely many
levels)
A.3
yes
pass
A.4
yes
pass (100 cases)
A.5
yes
pass
A.6
yes
pass (s ≤200)
A.7
yes
pass (20 cases)
A.8
yes
pass (30 cases)
A.9
yes
pass (within the window)
Nine rows. The second column is “yes” throughout; items not run are not listed in
this table.
Appendix B. List of counterexamples
B1 Treating “every point is eventually verified” as “a modulus exists” (Sec. 7).
45
B2 Treating “L lattice spacings support it” as “the strength of the evidence grows with
L” (Sec. 9).
B3 Treating “verified up to some height” as a record of the rate of convergence (Sec. 9).
B4 Treating uniform decidability as computability of the modulus (Sec. 4).
B5 Treating the modulus of a conjunction as the sum of the two (Sec. 5).
B6 Treating “the conjunction is harder” as “the modulus is less computable” (Theo-
rem 5.2).
B7 Carrying the transitivity of the Medvedev join over to moduli (Sec. 5).
B8 Strengthening “no computable function dominates” to “no function dominates”
(Sec. 6).
B9 Treating the modulus as an invariant of the proposition (Theorem 8.2).
B10 Using a Σ0
2 proposition as a ∆0
2 one in the triangle (Appendix A.4).
Appendix C. Table of symbols
Table C.1: The symbols
Symbol
Meaning
PL
the truncated family
P
the limit proposition
m, mmin
a modulus, the least modulus
(d, m, c)
the triple of the evidence spectrum
K, KL
prefix complexity and its approximation
≤T
Turing reduction
0′
the degree of the halting problem
∆0
2, Σ0
2, Π0
1
levels of the arithmetic hierarchy
φe
the e-th partial computable function
Nine rows.
Appendix D. Criterion cards
Table D.1: The five cards
Question
What to look at
What to decide
is it uniformly decidable
is there a single deciding
machine
if so, it enters the spectrum
does it converge
is every n stable
otherwise there is no spectrum
is the modulus
computable
is mmin computable
in general no
the modulus degree
the bound 0′
tight or not depends on the construction
what happens under
conjunction
take the pointwise max
computability is not transmitted
Five rows.
Appendix E. Conventions of recomputation
E.1 Levels. ∆0
2 means both Σ0
2 and Π0
2; 0′ means the Turing degree of the halting problem.
46
E.2 Modulus. Always the least modulus mmin, never an arbitrary modulus, to avoid
the ambiguity of “the modulus is not unique”.
E.3 Uniform decidability. A single machine and a computable bound on the steps are
required; “using the parameter as the number of steps” is forbidden.
E.4 Degrees.
Degrees are counted as Turing equivalence classes, written ≤T; the
partial order is written ≤T as well, and whenever the order is meant the phrase “is below”
is spelled out.
E.5 The encoding of Theorem 4.1. Bits are expanded into pairing indices ⟨n, k⟩; the
bit function is Turing equivalent to f, so the degree is unchanged and only computable
pairing overhead is added.
E.6 What is not done. The numerical value of mmin is not computed for arbitrary
families (it is in general uncomputable); no open proposition is claimed to have an m
component in its spectrum.
E.7 Random trials. The 100 cases and the 20 cases of Appendix A are generated from
fixed seeds; the seeds and the generation scripts are registered in the workspace and can
be rerun.
Appendix F. Dependency graph of the proofs
Table F.1: Who depends on what
Proved
Depends on
2.3
uniform decidability plus the quantifier form
2.6
well-ordering
2.12
equivalence of unboundedness and stability
3.1
pointwise substitution in Def. 2.4
3.2
Shoenfield’s limit lemma plus 0′-decisions
3.4
uncomputability of prefix complexity
3.6
comparison on the three segments
3.8
incompressibility of prefixes of Ω
4.1
bitwise encoding plus mutual recovery of stable point and bit
4.2
3.2 plus 4.1
4.3
3.4
4.4
existence of joins in degree theory
4.5
non-latticeness of the degree structure
5.1
intersection of the sets of stable points
5.2
4.1 plus complementary balancing
5.4
5.2 plus idempotence of join
6.2
finite-injury priority
6.4
uncomputability of K
7.1
4.2
7.2
3.2 plus 3.4
8.2
a slowing function controlled on 0′
9.2
3.4
Twenty-two rows. Six external references.
47
Table F.2: The six external references
External reference
Location
Use
Shoenfield’s limit lemma
3.2, 4.1
computable approximation of ∆0
2
Chaitin’s incompressibility
3.4, 3.8
uncomputability and unapproachability
finite-injury priority
6.2
construction
the Medvedev lattice
Sec. 5
contrast
Post’s theorem
Sec. 4
completeness of 0′
non-latticeness of the degrees
4.5
Lachlan–Yates
Six rows. There is no cycle: Chapter 6 does not depend on Chapter 8, Chapter 8 does
not depend on Chapter 6, and both depend only on Chapters 3 and 4.
Appendix G. Master table of data
G.1 The spectra of three families.
Table G.1: Three spectra
Family
d
m
c
identity family PL ≡0
computable
0
0
Chaitin family
computable
(≡0)
0′
O(n)
balanced pair (conjunction)
computable
2
(constant)
2
Three rows.
The second row is the most important single row of the paper: a
computable limit with a modulus of degree 0′.
G.2 The degree class.
Table G.2: Which degrees are realisable
Degree d
Realisable
Witness
0
yes
the identity family
any d < 0′
yes
4.1
0′
yes
the Chaitin family
> 0′
no
3.2
Four rows.
G.3 Hierarchical positions.
Table G.3: Positions
Object
Level
PL
∆0
1
P
∆0
2
mmin
a ∆0
2 function
“mmin is computable”
Σ0
2
Four rows.
G.4 The spectra of the three readings.
48
Table G.4: The three readings
Problem
d
m
c
mass gap
partly
none
yes
Goldbach
yes
none
yes
Riemann hypothesis
yes
none
of order 3 × 1012
Three rows. The m of the second and third rows is “none”; this is the precise way of
writing the open state.
G.5 The table of operations.
Table G.5: The operations
Operation
Modulus
Computability transmitted
conjunction
max
no
disjunction
min
no
re-encoding
any 0′-difference
no (it changes the degree)
Three rows. The third row says that re-encoding is not a structure-preserving opera-
tion.
Appendix H. Recomputation files, readings and hashes
Three recomputable items are submitted with this paper: the script recheck-0B.py, the
readings ledger readings-0B.csv, and the correspondence of readings with theorems in
Table H.1. All three are pure standard-library implementations, and the last line of the
script prints ALL PASS when it passes; each row of the readings ledger states the theorem
it corresponds to, and a reading without a corresponding theorem does not enter the
ledger.
Table H.1: Readings and their theorems
Reading
Value
Theorem
How to read it
T-01
0/300 for limits identically one;
9085 mismatches for arbitrary
limits
5.1
a conjunction is locked early when a limit contains 0
T-02
0/300
3.1
a computable modulus lets the limit be read off at
the modulus
T-03
0/900
2.12
a computable reparameterisation does not change
the degree
T-04
max constantly 2; min constantly
1
5.2
two uncomputable components with a constant
composite modulus
T-05
200/200 strictly larger
8.2
the modulus is not an invariant of the proposition
Table H.2: Hashes of the recomputation files
File
Content
First twelve of SHA256
recheck-0B.py
recomputation script
1307c08fbdde
readings-0B.csv
readings ledger
5a6017985a4d
The hash is the first twelve digits of SHA256; a single changed character alters it, so
it can be used to check whether a delivered file and a recomputation file are the same
version. The values of Table H.1 are printed by actually running the script, not filled in
by hand; assertions the script does not cover never appear in that table.
49
Appendix I. Revision record of this version
The record gives, item by item, the previous state and its disposal; only changed items
are registered, and paragraphs and tables not listed were left untouched.
(1) The proof of 4.1 admitted a gap. Previous state: the proof said halfway that “in
the general case mmin ≤T f needs a separate check”, the table note called the second row
“a real technical gap”, and the matter was closed by “take 0/1 values”; but the statement
spoke of an arbitrary 0′-computable f, the closing covered only 0/1 values, and the bit
expansion preserved only a “computable factor”, which is not the same as equality of
degrees. Disposal: the statement now takes the parameter to be a pairing code of N × N;
the proof expands bits, the bit function ˜f ≤T f, and both reductions are supplied; the
table note, the third boundary of Section 10, Appendix E.5 and the dependency row of
Appendix F were rewritten accordingly.
(2) The statement of 5.1 sat in the same paragraph as its proof, with the tag after
the proof. Previous state: “. . . then mmin(A ∧B)(n) = max(mA(n), mB(n)). Proof. . . .
qed.” in one breath. Disposal: split into statement, tag, caliber line and proof.
(3) Chapter 3 lacked a section 3.5. Previous state: the section titles jumped from 3.4
to 3.6. Disposal: 3.6 became 3.5, and the caliber line followed.
(4) The third step of 6.2 contradicted itself. Previous state: one paragraph said “each e
is served only finitely often before being squeezed out by a requirement of lower priority”,
and then “each e is eventually served on infinitely many n”. Disposal: replaced by: each
n is injured at most once, each e is satisfied on infinitely many n; and the fourth step
adds the L-step simulation that gives uniform decidability.
(5) Row counts and column indices in three table notes were wrong. Previous state:
three notes gave a row count or a column index disagreeing with the table (“three rows”
for a two-row table, “the second column is constantly 2” where it was the fourth, “the
second and third columns” for a one-row table). Disposal: corrected one by one to the
right counts and indices.
(6) 8.2 was internally inconsistent. Previous state: ψ was only 0′-computable yet
g2 = g1◦ψ was asserted computable, with “replace the 0′-decision by an s-step simulation”
as the only justification. Disposal: the parameter L = ⟨s, t⟩and the t-step computable
approximation ψt of ψ are used instead: with t fixed, g2 is uniformly decidable, and the
stable point in t carries the degree of f.
(7) One “sketch of proof” was marked as complete. Previous state: the argument
about unapproachability began with “Sketch of proof.” and ended with “qed”. Disposal:
completed into a full argument: from the approximation one builds a short description
of a prefix of Ω, contradicting incompressibility.
(8) The identity of 5.1 is false for arbitrary limits. Previous state: the falsification
record already said “5.1 is stated for limits identically one” and reading T-01 of Appendix
H recorded “9085 mismatches for arbitrary limits”, yet the main text stated it for arbitrary
limits and attached the proved tag. Masking counterexample: family A takes 1 for L < 5
and 0 afterwards (mA = 5), family B is constantly 0 (mB = 0); then A ∧B is constantly
0 and m = 0̸ = max(5, 0). Disposal: the statement gains “A ≡B ≡1”; the note on the
min of a disjunction gains the same proviso and writes out the masking counterexample;
the ledger row follows.
(9) The forward proof of 3.2 contained a false lemma. Previous state: the proof said
“g is monotone in s (its monotonicity is guaranteed by the construction)”; but PL must
take 0/1 values, a computable monotone 0/1-valued approximation has a decidable limit,
50
and a Shoenfield approximation is in general not monotone. The core argument (taking
the least stable point on 0′) does not use monotonicity. Disposal: the monotonicity claim
was deleted and replaced by “a Shoenfield approximation is in general not monotone;
below we use only computability and pointwise convergence”; the argument is unaffected.
Beyond these nine items, the theorems, tables and references of the main text are
unchanged.
51
