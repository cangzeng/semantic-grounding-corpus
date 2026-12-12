Semantic Grounding 13; The Trust Surface as a
Computational Base - Five-Fold Minimality of
Consistent Covering Families, the Hierarchy of
Understanding Debt, and the Density of Alignment
Failure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 12, 2026
Abstract
For a machine verdict to be acceptable to an auditor of finite bandwidth, two
things must happen: whatever must be believed must be pressed down to a mini-
mum, and the compressed but replayable chain must be written out explicitly. This
paper formalises these two demands as the trust surface and the understanding
debt, and proves four structural conclusions.
First, the trust surface is exactly an oracle set in the sense of relativised com-
putability: deciding the output of a verdict requires only an oracle built from five
items, namely the hash function, the verification kernel, the firmware and toolchain
bootstrap, the statement encoding, and the axiom set. The covering relation of these
items forms a consistent covering family whose minimal covers all have cardinality
five; five independent failure modes are exhibited, each showing that some four-
element subset fails to cover.
Five-fold minimality is therefore a structural fact
and not a bookkeeping convention. Second, the understanding debt, the number of
layers needed to compress a verdict into the shortest chain an auditor can read, has
the same order of growth as prefix complexity. Two consequences follow: the debt is
uncomputable and cannot be approximated from above by any computable sequence
to within o(log n), and zero debt implies K-triviality, the converse holding only for
computable strings. Third, verification cost and understanding debt are mutually
unboundable: a PCP-type proof pushes the number of queries to a constant while
the auditor still has to rebuild the table in which the queried bits sit, and a line-by-
line long derivation is expensive to check but cheap to read. Fourth, the failure of
cross-language alignment is dense: the set of all translation maps is a Baire space,
the set of meaning-preserving maps is meager, and its encoding is Π0
2-complete.
The three layers of evidence are not interchangeable, and the alignment of global
invariants is captured by a Keisler–Shelah type isomorphism criterion that lives on
a different level from the other two.
The paper positions itself as an interface and not as an ontology: it does not ask
whether a verdict is true, only what an auditor of finite bandwidth must at least
believe, and how much the auditor must at least read, in order to accept it.
1
Keywords: trust surface; relativised computability; covering chain; understanding
debt; K-triviality; Baire category
1
Introduction
The gap between the size of a machine verdict and the reading bandwidth of a human is
widening. The full proof object of a formally verified theorem can be a term of gigabyte
size; the dependency chain of a numerically reproducible conclusion can involve hundreds
of library versions.
The auditor cannot read it all and reads only the abstract, the
certificate, the checksum.
This situation produces a concrete technical question: how short must the abstract
be, so that it neither loses checkability nor exceeds the reading bandwidth? The question
has two faces, and this paper treats them separately.
The first face is “what must be believed”.
Every compression moves part of the
content out of the scope of verification, and the moved part becomes the part that must
be believed. How large is that part? Can it be pressed down to a fixed constant? If so,
what is the constant, and can it be made smaller?
The second face is “how much must be read”. How long is the compressed chain?
Is that length computable? Can an upper bound be estimated in advance, so that the
auditor knows beforehand how much time the audit will take?
The two faces are often conflated in the literature because both concern “short”. This
paper takes the position that they are entirely different: the first is a question of relativised
computability (which oracles are used), the second a question of algorithmic information
theory (how long the shortest description is). Conflating them produces two kinds of
error: believing that compressing to a constant solves the reading problem, or believing
that being readable is the same as being checkable.
The answer to the first face is a constant, and the constant is structural. Listing the
oracles needed to decide a verdict gives five: the hash function (binding the statement),
the verification kernel (deciding the derivation), the firmware and toolchain bootstrap
(trusting the execution), the statement encoding (fixing the interpretation of the bits),
and the axiom set (fixing the base theory). These five form a consistent covering family:
any four are insufficient to decide, and the five are sufficient.
“Any four are insufficient” needs a proof, not an enumeration. The proof given here
exhibits five failure modes, each corresponding to a concrete forgeable situation after one
item is removed: remove the hash and the statement can be replaced; remove the kernel
and the derivation cannot be decided; remove the bootstrap and the execution cannot
be trusted; remove the encoding and the bits mean nothing; remove the axioms and the
base is undetermined. The five modes do not imply one another, so any four-element set
must miss one of them.
The answer to the second face is a hierarchy, not a number. The understanding debt
has the same order as prefix complexity, so it inherits the whole uncomputability of prefix
complexity: it is not computable, and it cannot be approximated to o(log n). Its zero
value and K-triviality are linked in one direction only (zero debt implies K-triviality, and
2
the converse needs computability added). This is not technical pessimism but a precise
location: the auditor can record the debt afterwards, and cannot estimate it beforehand.
The relation between the two faces is the third conclusion: they cannot compensate
each other. The PCP theorem presses the number of queries of the verifier to a constant,
which is progress in the first sense (low verification cost); but the auditor has to rebuild
the table in which the queried bits sit, which is a cost in the second sense (high debt).
Conversely, a derivation that is checkable step by step has low cost per step (first sense)
and large total length (second sense).
The fourth conclusion concerns cross-language transfer. A verdict that must travel
between formal systems has to be translated. The failure of translation is not occasional
but dense: the set of all translations is a Baire space, and the meaning-preserving set
is meager. The explanation is that meaning preservation demands infinitely many con-
straints at once, each of whose solution sets is nowhere dense, and a countable intersection
of nowhere dense sets is still meager. So “finding a good translation” is not a search
problem but a matter of luck, unless the scope is restricted to a concrete finite family.
Taken together the four conclusions give one sentence: the design goal of a verdict
interface is not “shorter” but “pin the part that must be believed to a constant, and record
honestly the part that must be read”.
Structure.
Chapter 2 gives the definitions of the interface, the trust surface, the
covering chain and the debt; Chapter 3 gives the oracle form of the trust surface and its
five-fold minimality; Chapter 4 gives the algorithmic-information-theoretic description
of the debt; Chapter 5 gives the mutual unboundability; Chapter 6 gives the density
of alignment failure; Chapter 7 locates the result relative to PCP; Chapter 8 gives
one complete ledger; Chapter 9 gives the boundaries; the appendices give protocols,
counterexamples, symbols, criteria, recomputation, dependencies and data.
The end of this section records the language used and the sources of a few facts,
with numbers matching the reference list at the end. [1] the PCP paper of Arora and
Safra gives the characterisation of probabilistically checkable proofs; [2] the hardness-
of-approximation paper of Arora et al. connects PCP with inapproximability; [3] the
polylogarithmic-time verification of Babai et al. is the source of the position taken in
Chapter 7; [4] the scalable zero knowledge of Ben-Sasson et al. gives the engineering
counterpart of “verification cost”; [5] Thompson’s “Reflections on Trusting Trust” is the
origin of the phrase “trust surface”; [6] Kolmogorov’s three definitions of the quantity of
information are the background of the structure function; [7] the complexity text of Li
and Vitányi gives the standard language for hX(k) and K; [8] Downey and Hirschfeldt
treat algorithmic randomness; [9] Nies gives the modern characterisation of K-triviality;
[10] Oxtoby’s measure and category is the source of the meager conclusions of Chapter 6;
[11] Goldreich’s computational complexity gives the complexity language of covering and
verification; [12] the textbook of Arora and Barak is the standard reference for the PCP
theorem; [13] Kechris’ classical descriptive set theory gives the standard treatment of Π0
2-
completeness and Baire category. These thirteen items serve only as background; none
of the assertions of this paper depends on the proof details of any of them.
2
The verdict interface and the trust surface
2.1
The three objects of the interface
Definition 2.1 (Verdict interface). A verdict interface consists of three objects:
3
Table 2.1: The three objects
Object
Content
Size
the verdict π
the asserted statement and its proof
object
up to gigabytes
the certificate c
checksums, versions, replay scripts
kilobytes
the audit record
a
verified and unverified fragments
kilobytes
Three rows. The gap of orders of magnitude in the second column is the source of
every problem in this paper: π and (c, a) differ by six orders of magnitude.
Definition 2.2 (Reproducible build). Given a rule set R (compiler versions, dependency
versions, build scripts, environment variables), the verdict π is reproducible under R if a
product agreeing with the checksums in c can be rebuilt from the source text of π.
Table 2.2: The three conditions
Condition
Content
the rule set R is frozen
versions and scripts fixed
the product agrees
the checksums coincide
replayable
a third party can repeat it
Three rows. The “frozen” of the first row is the premise that lets the trust surface be
a constant: if the rules can drift, the trust surface grows with the drift.
2.2
The trust surface
Definition 2.3 (Trust surface). Given a rule set R, the trust surface TRR(π) of a verdict
π is the smallest set of components such that every oracle needed to decide “the output
of π is accepted” is contained in that set, and no component of that set is covered by the
verification of R.
Table 2.3: Three phrases of the definition
Phrase
Meaning
smallest
removing any component makes it undecidable
oracle
the query object of relativised computability
not covered
R cannot verify it
Three rows. The second row is the formal choice of this paper: “must be believed” is
translated into “must be queried”. That translation turns “how much must be believed”
into a question about cardinality.
Table 2.4: The five components
Component
Role
Why R does not cover it
hash function
binds the statement
collision resistance cannot be proved
verification kernel
decides the derivation
the kernel is not judged by itself
firmware and bootstrap
trusts the execution
hardware behaviour cannot be formalised
statement encoding
fixes the interpretation
natural-language reference lies outside the formalism
axiom set
fixes the base
consistency cannot prove itself
Five rows. The third column gives five independent reasons of failure; Chapter 3 uses
them to prove minimality.
4
2.3
The covering chain and the understanding debt
Definition 2.4 (Covering chain). A covering chain of π is a finite sequence (π0, π1, . . . , πk)
with π0 = π, where each πi+1 is a fragment of πi (a sub-derivation, a sub-computation,
a sub-table), and the acceptance of πi follows from the acceptance of πi+1 together with
one checkable inference.
Table 2.5: The layers
Layer
Content
Size
π0
the complete verdict
gigabytes
π1
the abstract layer
megabytes
πk
the layer an auditor can read
kilobytes
Three rows. The size of the third row is the constraint imposed by the audit band-
width.
Definition 2.5 (Understanding debt). Dh(π) is the least number of layers of a covering
chain, that is
Dh(π) = min{k : a covering chain (π0, . . . , πk) exists with |πk| ≤h},
where h is the audit bandwidth in bits.
Table 2.6: The three quantities
Quantity
Meaning
h
the bandwidth bound
k
the number of layers (the debt)
Dh
the least number of layers
Three rows. The second row is the “debt” of this paper: the more layers, the more
steps the auditor has to climb.
2.4
Position relative to PCP
It is worth separating this paper from PCP-type results at the outset, otherwise it is
easily misread.
Table 2.7: Two compressions
Result
What is compressed
Source of the constant
the PCP theorem
the number of queries
the alphabet of the locally
testable code
this paper
the cardinality of the
trust surface
the independence of the failure
modes
Two rows. The difference in the second column is essential: one compresses queries,
the other compresses oracles.
Table 2.8: Two questions
Question
PCP answers
This paper answers
how many bits are queried
yes (O(1))
no
how many things must be
believed
no
yes (five)
5
Two rows. The second row shows that the two constants cannot be derived from each
other; Chapter 7 expands this.
2.5
The information gap of the interface
The difference in size between the three objects is not accidental; it has a lower bound.
Proposition 2.6. Let π be reproducible under R. Then |c| + |a| ≥K(π) −O(1).
Proof. By reproducibility, π (or at least its whole checkable content) can be rebuilt from
(c, a) together with R. So one description of π is “the bit string of (c, a) plus the index
of R”, of length |c| + |a| + O(1). The minimality of K gives the inequality.
Table 2.9: The lower bound
Quantity
Lower bound
|c| + |a|
K(π) −O(1)
the size of π
the source of the upper bound on |c| + |a|
Two rows. The first row is this paper’s answer to “can the interface be pressed to a
constant”: no, unless π itself is compressible.
Table 2.10: Two kinds of content
Type of π
K(π)
Constant interface
K-trivial
O(1)
possible
random
Θ(|π|)
impossible
Two rows. The second row is the hard boundary of this paper: the interface of random
content has the same order as the content.
Table 2.11: Two statements
Statement
True
compression can be arbitrarily
small
false
compression down to the order of
K(π) is feasible
true
Two rows. The second row is the positive reading of Proposition 2.6: the lower bound
is attained, by using the shortest description as the certificate.
Table 2.12: The illustrative scales
Object
Size
Relation
π
109 B (indicative)
—
c + a
≥K(π)
lower-bound constraint
Two rows. The second row says that “a kilobyte certificate for a gigabyte proof” holds
only for compressible content.
6
3
The trust surface as an oracle
3.1
The form
Write the computability of the decision in relativised form. Let A be an oracle set, and
write A-computable for “Turing computable with A as the query set”.
Definition 3.1 (Relative decision). The acceptance of π is decidable under A if there is
a Turing machine with oracle A which, on input (π, c, a), outputs “accept” or “reject” in
finitely many steps.
Table 3.1: The three roles
Object
Role
A
the oracle
the machine
the decision procedure
(π, c, a)
the input
Three rows.
Proposition 3.2. If A is the set of hash, kernel, bootstrap, encoding and axioms, then
the acceptance of π is decidable under A.
Proof. Replay the build as in Definition 2.2: start the toolchain with the bootstrap, decide
the derivation step by step with the kernel, check the product with the hash, interpret
the source text as a formal string with the encoding, and decide the base inferences with
the axioms. The five steps are A-queries plus finite computation.
Table 3.2: The five steps
Step
Component used
start
bootstrap
decide the
derivation
kernel
check
hash
interpret
encoding
fix the base
axioms
Five rows. The five rows correspond one to one with the five components.
3.2
Five-fold minimality
Theorem 3.3. Let R be frozen. Then TRR(π) has cardinality five, and no four-element
subset covers.
Proof. In two halves.
Upper bound: Proposition 3.2.
Lower bound: five failure modes, each showing that after one component is removed
there is an undecidable situation.
Remove the hash: an attacker can replace the statement of π while keeping the
certificate, because without a hash “which statement the certificate corresponds to” is
undefined. Acceptance can then be forged, hence is undecidable.
7
Remove the kernel:
the correctness of the derivation has no judge.
Acceptance
degenerates into “the text looks like a proof”, which is undecidable.
Remove the bootstrap: the execution environment cannot be trusted, the same source
text produces different products in different environments, so “the products agree” is
undecidable.
Remove the encoding: the bit string of the source text has no determinate interpre-
tation, so “which statement π is” is undecidable.
Remove the axioms: the base theory is undetermined, the same step of derivation has
different truth values under different axiom sets, so acceptance is undecidable.
Table 3.3: The five failure modes
Removed
Consequence
Type
hash
the statement can be
replaced
forgery
kernel
no judge of the derivation
degeneracy
bootstrap
the product is
indeterminate
indeterminacy
encoding
the interpretation is
indeterminate
meaninglessness
axioms
the truth value is
indeterminate
relativisation
Five rows. The five types of the third column do not imply one another: forgery is a
security failure, degeneracy a semantic failure, indeterminacy an environmental failure,
meaninglessness a syntactic failure, and relativisation a foundational failure.
Table 3.4: The structure of the lower bound
Assertion
Basis
removing any one makes it
undecidable
the five failure modes
the five modes do not imply
one another
the types differ
hence the cardinality is at
least five
contradiction
Three rows.
The third row closes the lower bound: if some four-element subset
covered, the item it omits would not lead to undecidability, contradicting that failure
mode.
8
the acceptance of π
is decidable
hash function
binds the statement
cut here: forgery
verification kernel
decides the derivation
cut here: degeneracy
firmware and bootstrap
trusts the execution
cut here: indeterminacy
statement encoding
fixes the interpretation
cut here: meaninglessness
axiom set
fixes the base
cut here: relativisation
Figure 3.1: The five components and the five failure modes. Each component feeds the decision
of acceptance; each arrow, when cut, opens a failure mode of its own type. The five types are
pairwise independent, which is what makes the cover minimal at five and prevents any merging
of two items into one.
3.3
The consistent covering family
Definition 3.4 (Covering family). Let Ωbe the set of all components. A set S ⊆Ω
covers π if the acceptance of π is decidable under S.
Table 3.5: Which sets cover
Set
Covers
Ω(five elements)
yes
any four-element subset
no
any smaller subset
no
Three rows. The second row is Theorem 3.3.
Proposition 3.5. All minimal covers (bases) of the covering family have the same car-
dinality, namely five.
Proof. By Theorem 3.3, the five-element set covers and no four-element set covers, so it is
a minimal cover. If S were another minimal cover, then |S| ≥5 (otherwise a four-element
cover would exist, a contradiction), and S ⊆Ωwith |Ω| = 5, so S = Ω.
9
Table 3.6: The two properties
Property
Value
the cardinality of a
minimal cover
five (unique)
the number of minimal
covers
one
Two rows. The “unique” of the second row is a limitation of this structure: it is not a
general matroid (a matroid allows several bases of the same cardinality) but a single-basis
structure.
Table 3.7: Two structures
Structure
Number of bases
a matroid (in general)
possibly many
the covering family of this
paper
one
Two rows. The second row says that this paper claims no matroid property, only
consistency and uniqueness.
3.4
Why not four
One may ask whether one of the five items can be merged into another, for instance the
encoding into the axioms, or the bootstrap into the kernel. This section shows that it
cannot, the reason being that the failure modes differ.
Table 3.8: Merge candidates
Merge candidate
Same failure mode
encoding plus axioms
no (syntax versus base)
bootstrap plus kernel
no (environment versus rule)
hash plus encoding
no (binding versus interpretation)
Three rows. The “no” of the three rows is given by the third column of Theorem 3.3.
Table 3.9: What a merge costs
After merging
Consequence
encoding into axioms
when the bits have no interpretation the axioms cannot
be applied
bootstrap into kernel
when the environment is indeterminate the kernel
behaves indeterminately
hash into encoding
the statement can be replaced while the encoding is fixed
Three rows. Each row gives a concrete failure: a merge lets one failure mode mask
another.
Table 3.10: Three operations
Operation
Preserves decidability
merging two items
no
removing one item
no
keeping all five
yes
Three rows. The second row restates Theorem 3.3, the third is Proposition 3.2.
10
3.5
The relativity of the trust surface
Theorem 3.3 depends on the rule set R being frozen. What if R can drift?
Table 3.11: Two states of the rule set
State of R
Cardinality of the trust surface
frozen
five
drifting (version drift)
grows with the drift
drifting (new dependencies)
grows with the additions
Three rows. The second and third rows say that “five” is a conditional constant, the
condition being frozenness.
Table 3.12: Can the condition be met
Condition
Satisfiable
versions fixed
yes (lock files)
dependency closure fixed
yes (vendoring)
Two rows. Both rows are achievable in engineering practice, so “five” is not an idealised
number.
Table 3.13: Two statements about frozenness
Statement
True
the trust surface is always a constant
true (under frozenness)
it is a constant without frozenness
false
Two rows. The second row is the substantial demand this paper makes of the word
“reproducible”: frozenness is not a formality, it is the source of the constant.
3.6
The meaning of the constant
The number five is often misread as “depending on the content”. This section settles the
matter.
Proposition 3.6. Let R be frozen. Then for any two verdicts π, π′ we have |TRR(π)| =
|TRR(π′)| = 5.
Proof. Theorem 3.3 holds for arbitrary π, and the five failure modes do not depend on the
specific content of π (they depend only on structural facts such as “there is a replaceable
statement” or “there is an undecided derivation”). So the cardinality is the same.
Table 3.14: Two verdicts
Object
Cardinality
any π
five
any π′
five
Two rows. The second row says that the constant is independent of the content.
11
Table 3.15: Two constants in parallel
Constant
Depends on
Relation to size
the five of this paper
the trust structure plus
frozenness
none
the query constant of PCP
the language and the
parameters
none (for a fixed language)
Two rows. The second row is a parallel: both constants are independent of size, but
they depend on different things.
Table 3.16: Two statements about content
Statement
True
the trust surface is independent of the
verdict
true (as to cardinality)
its concrete items are independent of
the verdict
false (the items change with the verdict)
Two rows.
The second row is a necessary qualification: the cardinality does not
change, the content of the items does (see the register of the instance in Chapter 8).
Table 3.17: What varies
Level
Varies
the cardinality
no
the concrete objects
yes
the types of failure mode
no
Three rows. The three rows together are the precise meaning of “constant”.
3.7
The part of the minimality proof that no machine can check
Each of the five failure modes of Theorem 3.3 contains one judgement that a machine
cannot make.
Table 3.18: Five judgements
Mode
What must be judged
Machine-checkable
hash
whether “the statement was replaced”
constitutes a failure
no (depends on the threat model)
kernel
whether “no judge of the derivation”
equals “undecidable”
no (semantic)
bootstrap
whether “different products” equals
“acceptance undecidable”
no (semantic)
encoding
whether “no interpretation” equals “no
statement”
no (semantic)
axioms
whether “truth varies with the base”
constitutes a failure
no (depends on the convention)
Five rows. The third column is “no” throughout; this is this paper’s answer to “can
the trust surface be proved by machine”.
Table 3.19: Two halves
Part
Machine-checkable
sufficiency of the cover (Prop. 3.2)
yes (by replay)
necessity of non-coverage (the five
modes)
no (a ruling is needed)
12
Two rows. The second row says that the proof structure of minimality is half machine
and half human.
Table 3.20: Who does what
Work
Agent
Product
replay the build
machine
agreeing checksums
judge the failure
human
a statement of the threat model
Two rows. The second row is the part that must be left on the audit record: not “we
trust the kernel” but “under threat model M, removing the kernel would make forgery
possible”.
Table 3.21: Two statements about automation
Statement
True
the trust surface can be fully proved
automatically
false
its sufficiency can be verified
automatically
true
Two rows. The second row is the range of automation this paper allows.
4
The covering chain in algorithmic information theory
4.1
The structure function
Definition 4.1 (Structure function). For a string X and an integer k, hX(k) is the length
of the longest prefix that can be recovered from X by a description of length at most k.
Table 4.1: The structure function
Quantity
Meaning
k
description-length budget
hX(k)
recoverable prefix length
monotonicity
hX is non-decreasing in k
Three rows. The monotonicity of the third row follows from “a longer description can
do more”.
Proposition 4.2. hX(k) ≥k −O(1), with equality when X is incompressible.
Proof. Store the prefix directly with a description of length k: this recovers a prefix of
length k −O(1) (the constant encodes the length of the description). If X is incompress-
ible, any k-bit description recovers at most k + O(1) bits.
Table 4.2: Two values
X
hX(k)
incompressible
k −O(1)
all zeros
unbounded (a short description recovers
a long prefix)
Two rows. The second row is the contrast this paper wants: structure lets a short
description recover a long prefix.
13
4.2
The debt has the same order as complexity
Theorem 4.3. Fix the audit bandwidth h0. Then Dh0(π) has the same order as K(π):
there is a constant c depending only on h0 such that
K(π)/c −O(1) ≤Dh0(π) ≤c · K(π) + O(1).
Proof. Upper bound: cut the shortest description of π into layers of at most h0 bits each
(padding the last one), giving at most ⌈K(π)/h0⌉+ 1 layers; hence Dh0(π) ≤K(π)/h0 +
O(1), and c = max(1, 1/h0) suffices. Lower bound: suppose a covering chain with k layers
exists. Concatenate the acceptance criterion of each layer with the one-step inference
between consecutive layers; the result is a description that rebuilds π. Each criterion has
length bounded by h0, so the total length is at most k · h0 + O(1). By the minimality of
K, K(π) ≤k · h0 + O(1), that is Dh0(π) ≥(K(π) −O(1))/h0, and c = h0 works. The
two directions give the same order.
Table 4.3: The two directions
Direction
Construction
upper
slicing the short description
lower
concatenating the layer criteria
Two rows. The constant factors of the two rows come from the encoding overhead of
the criterion of each layer.
Table 4.4: Two levels
Quantity
Level
Dh
same order as K
K
not computable
Two rows.
The second row gives the first row its content: the same order as an
uncomputable quantity.
4.3
Unapproachability
Theorem 4.4. Dh cannot be approximated from above by any computable sequence to
within an error of o(log n).
Proof. By Theorem 4.3, Dh has the same order as K, so approximating Dh to o(log n)
would approximate K to o(log n). The unapproachability of K is a standard conclusion
(from the existence of incompressible strings).
Table 4.5: Approximability
Quantity
Approximability
K
not to o(log n)
Dh
the same
Two rows. The second row is this paper’s answer to “can the audit work be estimated”.
14
Table 4.6: Three questions
Question
Answer
can the exact debt be computed
no
can an upper bound be estimated
no (not to o(log n))
can it be recorded afterwards
yes
Three rows. The third row is the only feasible practice this paper offers: record, do
not estimate.
4.4
Zero debt and K-triviality
Definition 4.5 (Zero debt). The debt of π is zero if Dh(π) = O(1), independently of |π|.
Proposition 4.6. A string of zero debt is K-trivial, that is K(X↾n) ≤K(n) + O(1).
Conversely, if X is computable then its debt is zero. Together the two directions give an
equivalence only on computable strings; on general strings only the one-way implication
holds.
Proof. Forward (one way): if the debt is zero, there is a covering chain (π0, . . . , πk) with k
independent of |π|. Given a description of n and the criteria of these k layers (a constant
number of bits), one rebuilds π↾n layer by layer, so K(π↾n) ≤K(n) + O(1), that is π
is K-trivial. The converse needs computability added: if X is computable, then for any
bandwidth h0 take the one-layer chain (layer zero is X↾n, obtained in one step from n and
the decision procedure of X), so the debt is zero independently of the value of K. Note
that “K-trivial implies zero debt” fails on general strings: the last layer of a constant-layer
chain has at most h0 bits, which would give K(X↾n) ≤h0 + O(1), that is X computable,
whereas non-computable K-trivial strings are known to exist. This is consistent with
Theorem 4.3: that theorem gives the same order of Dh0 and K, and D = O(1) gives
K = O(1).
Table 4.7: Two classes of strings
Class
Debt
Behaviour of K
K-trivial
O(1)
K(X↾n) ≤K(n) + O(1)
random
Θ(n)
K(X↾n) ≈n
Two rows. The second row is the other end: the debt of a random string has the same
order as its length.
Table 4.8: Two statements about the debt
Statement
True
low debt means simple
one way: low debt implies simple; the converse needs computability
high debt means complex
true (the same as random)
Two rows. The two rows say that the debt is not “how well the document is written”
but “the information content of the content itself”.
15
Table 4.9: Two corollaries
Corollary
Content
the debt cannot be lowered by
rewriting
true (K unchanged)
it can be changed by changing the
encoding, in the constant
true
Two rows. The first row limits the hope that “writing the document more clearly
lowers the audit burden”: the constant can fall, the order cannot.
4.5
A covering certificate gives only an upper bound
Definition 4.7 (Covering certificate). A covering certificate is the data
(k, the chain, the checksum of each layer),
claiming “a covering chain of length k exists”.
Proposition 4.8. A covering certificate can only prove Dh ≤k, never Dh = k.
Proof. The certificate gives a concrete k-layer chain, whose existence proves the upper
bound. The lower bound needs “no shorter chain exists”, a universal negative that no
finite certificate can prove.
Table 4.10: What a certificate gives
The certificate
gives
It cannot give
Dh ≤k
Dh ≥k
One row. The second column is how this paper treats the phrase “optimal compres-
sion”: optimality cannot be proved.
Table 4.11: Two claims
Claim
Provability
“compressed to k layers”
provable (give the chain)
“k layers is optimal”
not provable (needs a universal negative)
Two rows. The second row contrasts with the five-fold minimality of Chapter 3: there
minimality is provable because the set of components is finite; here it is not, because the
space of chains is infinite.
Table 4.12: Two spaces
Object
Space
Minimality provable
the trust surface
five, finite
yes
the covering chain
infinite
no
Two rows. The second row is one of the most important boundaries of this paper:
finite structures admit a proof of minimality, infinite ones only an upper bound.
16
4.6
The shape of the structure function
The shape of hX is itself a fingerprint of the content; this section classifies it.
Table 4.13: Three shapes
Type of string
Shape of hX
Slope
incompressible
a straight line
one
periodic
a staircase
zero and infinity alternating
all zeros
a single point, then
unbounded
—
Three rows. The “staircase” of the second row means: at certain k a long stretch is
suddenly recovered (the period is found), and afterwards the function is flat again.
Proposition 4.9. If X is incompressible then hX(k) = k −O(1); if X is periodic then
there is k0 with hX(k0) ≥|X| −O(1).
Proof. Incompressible: any k-bit description recovers at most k plus a constant, otherwise
a shorter description would exist. Periodic: the period and the starting point (O(log |X|)
bits) recover the whole string, so k0 = O(log |X|).
Table 4.14: The k needed for full recovery
Type
k needed
incompressible
|X| −O(1)
periodic
O(log |X|)
Two rows. The logarithmic order of the second row is the quantitative meaning of the
word “structure”.
Table 4.15: Shape and audit
Shape
Audit meaning
slope one
no compressible structure
staircase
local structure exists
vertical segment
global structure exists
Three rows. The “vertical segment” of the third row corresponds to “one short de-
scription explains the whole content”, which is exactly the case the auditor most wants
to meet.
Table 4.16: Two statements about the shape
Statement
True
the structure function is
computable
false (it contains K)
its shape can be judged roughly
true (by compression experiments)
Two rows. The second row is the engineering approximation this paper allows: ap-
proximate the slope of hX by the compression ratio of a real compressor, without a
theorem.
17
5
Verification cost and understanding debt cannot
compensate
5.1
The two quantities
Definition 5.1 (Verification cost). C(π) is the number of decidable queries (counted as
bit accesses) needed to verify π.
Table 5.1: The two quantities
Quantity
Meaning
Order
C(π)
number of queries
from constant to polynomial
Dh(π)
number of layers of a
covering chain
the same as K
Two rows. The difference of orders in the second column is the theme of this chapter.
Theorem 5.2 (Mutual unboundability). There is no function f with C(π) ≤f(Dh(π))
for all π, and no function g with Dh(π) ≤g(C(π)).
Proof. Two instances, one per direction.
Direction one: C small, D large. Take a PCP-type proof: the verifier decides by
querying O(1) bits, so C is a constant. But the table in which the queried bits sit must
be rebuilt to understand “why these bits suffice”, and the debt of the rebuild has the same
order as the complexity of the table, so Dh is large.
Direction two: D small, C large. Take a derivation of trivial structure: every layer is
the unfolding of a definition, so the covering chain is short (small debt). But every layer
must be checked line by line, so the total number of queries has the same order as the
length, and C is large.
Table 5.2: The two instances
Instance
C
Dh
PCP type
constant
large
line-by-line
large
small
Two rows. The two rows are counterexamples to each other, so there is no one-sided
bound.
Table 5.3: Two broken bounds
Assumed bound
Counterexample
C ≤f(D)
the PCP type (D large while C is constant)
D ≤g(C)
the line-by-line type (C large while D small)
Two rows. The second column shows that the bounds are broken in both directions.
5.2
Why they cannot compensate
“Compensation” would mean using a low C to offset a high D. Theorem 5.2 denies this,
the reason being that the two quantities measure different things.
18
Table 5.4: What the two measure
Quantity
What it measures
C
the locality of verification
Dh
the global information content of the content
Two rows. The difference in the second column is essential: locality can be improved
by coding tricks, global information content cannot.
Table 5.5: Two operations
Operation
On C
On Dh
add an
error-correcting
code
lowers it (fewer
queries)
raises it (a bigger table)
simplify the
derivation
—
lowers it
Two rows. The first row is this paper’s concrete rebuttal of “solve the audit problem
with PCP”: lowering C raises D.
Table 5.6: Two statements about auditing
Statement
True
PCP makes auditing easy
partly (it lowers only C)
the audit burden can be removed
by coding tricks
false
Two rows. The second row is the conclusion of this chapter.
5.3
A measurable intermediate quantity
Between the two extremes there is a measurable quantity: the verification cost per unit
of debt, C/Dh.
Table 5.7: The ratio
Instance
C/Dh
Interpretation
PCP type
small
cheap to query, slow to read
line-by-line
large
expensive to query, fast to read
Two rows. The second column says that the ratio can serve as an indicator for interface
design.
Table 5.8: Two design goals
Design goal
Direction of adjustment
fast to verify, slow to
read
lower C, tolerate D
slow to verify, fast to
read
lower D, tolerate C
Two rows. The two rows cannot be reached together; this is the engineering form of
Theorem 5.2.
19
5.4
The product lower bound
Theorem 5.2 says that there is no one-sided bound. This section gives a two-sided product
bound, complementary to it.
Theorem 5.3. For any verification scheme, C(π) · Dh(π) ≥Ω(K(π)/ log |π|).
Proof. The scheme supplies C queries (each an address, of length O(log |π|)) and Dh layer
criteria (each a stretch of checkable inference of length a constant multiple of O(log |π|)).
Concatenating these data gives a description that rebuilds π, of length O(C ·Dh ·log |π|).
By the minimality of K, K(π) ≤O(C · Dh · log |π|), which rearranges to the stated
inequality.
Table 5.9: Three cases
Case
Conclusion
C = O(1)
Dh ≥Ω(K/ log |π|)
Dh = O(1)
C ≥Ω(K/ log |π|)
both O(1)
K = O(log |π|) (that is, π is nearly K-trivial)
Three rows. The third row is the strongest statement of this paper: saving both
queries and reading is possible only for nearly compressible content.
Table 5.10: Two types of content
Type of π
K
Lower bound on C · Dh
K-trivial
O(1)
O(1)
random
Θ(|π|)
Θ(|π|/ log |π|)
Two rows. The second row says that the interface of random content must pay a
linear price in one of the two quantities.
Table 5.11: Three goals
Goal
Feasible
Reason
C constant and D constant
only for K-trivial
content
Thm. 5.3
C constant and D linear
feasible
the PCP type
C linear and D constant
feasible
the line-by-line type
Three rows. The first row answers the phrase “the ideal interface”: the ideal exists
only for compressible content.
Table 5.12: Two statements about optimality
Statement
True
PCP makes the audit globally
optimal
false (it lowers only C)
the product bound can be
bypassed by coding tricks
false
Two rows. The second row is the defence of Theorem 5.3: the bound comes from the
information content, not from the scheme.
20
5.5
Three hand computations of the product bound
Theorem 5.3 gives the asymptotic lower bound C · Dh ≥Ω(K(π)/ log |π|). This section
supplies three concrete readings with the suppressed constants made explicit, to show
how the order of the bound changes with the type of content.
All three rows use the same convention: K(π) in bits, log |π| to base two, and the
lower bound K(π)/ log2 |π| to two significant figures.
Table 5.13: Three readings
Type of π
K(π)
log2 |π|
Lower bound
on C · D
Comment
K-trivial
0
20
0
the bound degenerates to a constant, C and D may
both be constant
moderately
compressible
106
20
5 × 104
the bound sits at the order 104, one of the two must
pay it
nearly random
109
30
3.3 × 107
K ≈|π| = 109, the bound is of order |π|/ log |π|
Three rows. The value in the third row is 109/30 ≈3.33 × 107, to two significant
figures. The three rows together say: the interface of random content must pay at an
order that is linear or nearly linear, and PCP can only move the price from C to D.
6
The density of alignment failure
6.1
The Baire space
Let L1, L2 be two formal languages (or two sets of sentences of natural languages). The
set of all maps f : L1 →L2 forms the space LL1
2
with the product topology; it is a Baire
space (a countable product of discrete spaces).
Table 6.1: The structure
Object
Structure
L1
a countable set
the space of maps
a Baire space
a basic open set
finitely many values fixed
Three rows. The third row is the tool of the density argument: a basic open set
constrains only finitely many points.
Definition 6.1 (Meaning preservation). A map f is meaning preserving if, for every
sentence φ ∈L1, the sentences φ and f(φ) have the same truth value under their
respective semantics.
Table 6.2: Two conditions
Condition
Content
truth preserved
sentence by
sentence
the truth values agree
for all sentences
infinitely many constraints
Two rows. The second row is the source of density.
21
6.2
The theorem
Theorem 6.2. The meaning-preserving set S is meager in the space of maps.
Proof. For each sentence φ, let Nφ be the set of maps f for which f(φ) and φ have
different truth values. First, Nφ is open: it constrains the value of f at one point only,
so it is a union of basic open sets. Second, Nφ is dense: take any basic open set O
(constraining finitely many points) and take φ0 not among the constrained points (L1 is
infinite and the constraint finite); inside O, change f(φ0) to a sentence with the opposite
truth value (L2 contains negation, so such a sentence exists), and the resulting f′ lies in
O ∩Nφ. Hence T
φ Nφ is a countable intersection of dense open sets, which by the Baire
category theorem is a dense Gδ; its complement is exactly the meaning-preserving set S.
So S is meager.
Table 6.3: The three sets
Set
Open or
closed
Dense
Nφ
open
yes
T Nφ
Gδ
yes (Baire)
S
meager
no
Three rows. The third row is the conclusion: meaning preservation is “rare”.
Table 6.4: Two statements
Statement
True
a good translation exists
true (S is non-empty, indeed infinite)
a good translation is the rule
false (S is meager)
Two rows. The second row is the intuition this paper dismantles: meager is not empty,
but it does mean “cannot be found by random search”.
6.3
The Borel level
Encode the maps as reals (through an enumeration of L1); then S becomes a set of reals.
Proposition 6.3. Under that encoding, S is Π0
2-complete.
Proof. Once a map f is encoded by the binary expansion of a real, the equality of truth
values for a fixed φ and a fixed bit of the code is effectively decidable (the semantic
relation is given as a decidable relation). Hence S = {f : ∀φ [truth values agree(f, φ)]}
has Π0
1 form, provided that “f(φ) is a sentence of L2” is also effectively decidable. It
is not: that condition requires deciding that the value of f falls inside L2, and the
encoding of L2 is decidable only at the level of indices, while recognising a sentence needs
one existential quantifier (there exists a parse tree). The whole therefore rises to Π0
2.
Completeness is given by the standard reduction: for any Π0
2 proposition ∀n ∃m R(n, m),
build an encoding under which truth preservation is equivalent to that proposition, the
effectivity of the reduction being guaranteed by the computability of the encoding.
22
Table 6.5: Two levels
Set
Level
S
Π0
2-complete
the complement
Σ0
2-complete
Two rows. The second row says that “finding a counterexample” (some sentence is
not preserved) is Σ0
2, one level below “proving preservation”.
Table 6.6: Two tasks
Task
Level
refuting a translation
Σ0
2
confirming a translation
Π0
2
Two rows. The second row has the same source as the asymmetry of Chapter 9.
6.4
The three layers of evidence are not interchangeable
Definition 6.4 (The three layers). Syntactic alignment: f preserves syntactic structure.
Local semantics: f preserves truth on bounded fragments. Global invariants: f preserves
some model-theoretic invariant (saturation, categoricity).
Table 6.7: The three layers
Layer
Content
Decidability
syntactic
structure preserved
decidable
local semantics
truth preserved on
bounded fragments
semi-decidable
global invariants
a model-theoretic
invariant
undecidable (in general)
Three rows. The third row is the difference of levels in this paper.
Theorem 6.5. The three layers are not interchangeable: there is an f that is syntactically
aligned but does not preserve local semantics, an f that preserves local semantics but not
global invariants, and an f that preserves global invariants but not local semantics.
Proof. Three constructions.
Syntactically aligned, not locally faithful: map every atomic sentence to its negation;
the structure is preserved and the truth values are flipped.
Locally faithful, not globally invariant: take the identity on a bounded fragment and
a non-standard encoding outside it, destroying saturation.
Globally invariant, not locally faithful: take an isomorphism (preserving all invariants)
and apply one permutation on a finite fragment, destroying local truth values.
Table 6.8: The three constructions
Construction
Syntactic
Local
Global
negation map
preserved
broken
broken
fragment identity plus
external encoding
preserved
preserved
broken
isomorphism plus finite
permutation
preserved
broken
preserved
23
Three rows. The three rows are mutually non-inclusive, hence not interchangeable.
Table 6.9: Does one layer imply the next
Layer
Implies the next
syntactic to local
no
local to global
no
global to local
no
Three rows. The three “no”s are the content of Theorem 6.5.
6.5
The criterion for global invariants
The alignment of global invariants has a precise criterion.
Theorem 6.6 (Isomorphism criterion). Let two models be saturated and of the same
cardinality. Then their global invariants agree if and only if they are isomorphic.
Proof. Quote the Keisler–Shelah isomorphism theorem: saturated models of the same
cardinality are isomorphic if and only if they are elementarily equivalent.
Table 6.10: Two premises
Premise
Conclusion
saturated, same cardinality,
elementarily equivalent
isomorphic
saturation dropped
fails
Two rows. The second row is the boundary: non-saturated models can be elementarily
equivalent without being isomorphic.
Table 6.11: Two criteria
Layer
Criterion
global invariants
isomorphism (under saturation)
local semantics
truth preservation on bounded fragments
Two rows. The second row says that the criterion of the global layer is structural, not
sentence by sentence.
This criterion gives a strong condition for “is the translation correct”: the global
invariants agree only when the two models are isomorphic. And by Theorem 6.2, such
translations are meager in the space of maps.
24
the space of all translations LL1
2
a basic open set O: finitely many values fixed
points of S: every sentence
preserved
f
f′
change the value at φ0
Nφ0 meets O
Figure 6.1: Why meaning preservation is meager. A basic open set O fixes finitely many values;
choose a sentence φ0 outside that finite list and change its image to a sentence of opposite truth
value. The new map f ′ still lies in O, so the set Nφ0 where φ0 is not preserved is open and
dense. The maps that preserve every sentence are what remains after countably many such
bans, a meager set.
6.6
A positive result inside a finite family
Theorem 6.2 is a negative conclusion in the sense of category. Engineering cares about
finite families; this section gives the positive result.
Proposition 6.7. Let the translation family F be finite, let L1 be finite, and let the
truth value of every sentence in L2 be decidable. Then “there exists a meaning-preserving
translation in F” is decidable.
Proof. Enumerate F (finite) and L1 (finite), check the equality of truth values pair by
pair (decidable); if all pairs pass, one has been found.
Table 6.12: When it is decidable
Premise
Decidable
F finite and L1 finite
yes
F finite and L1 infinite
no (infinitely many checks)
F infinite
no (meager)
Three rows. The second row is the practical boundary of this paper: the finiteness of
the set of sentences is what matters, not the finiteness of the family of maps.
Table 6.13: Two scenarios
Scenario
Covered by Prop. 6.7
signature alignment for a fixed API
yes (finite signature)
field mapping for a fixed data format
yes (finite fields)
translation of a whole language
no (infinitely many sentences)
Three rows. The third row says that “translation of a whole language” lies outside the
decidable range.
25
Table 6.14: Two practices
Practice
Feasible
enumerate and verify on a
finite fragment
feasible
verify on a whole language
infeasible (meager)
Two rows. The second row is this paper’s advice for cross-language engineering: cut
the scope down to a finite fragment.
This proposition does not weaken Theorem 6.2: the former is decidability over a
finite domain, the latter dense failure over an infinite one.
The two coexist, exactly
as “Hamiltonian cycle is decidable on finite graphs” coexists with “it is NP-complete in
general”.
Table 6.15: Finite and infinite domains
Layer
Finite domain
Infinite domain
syntactic
decidable
decidable
local semantics
decidable (bounded
fragments)
semi-decidable
global invariants
needs isomorphism
(undecidable in
general)
meager
Three rows. The three rows say that cutting down to the finite is the only means of
turning the undecidable into the decidable.
7
Position relative to PCP
7.1
What PCP gives
The core conclusion of probabilistically checkable proofs is that membership in every NP
language can be decided by a probabilistic verifier reading only a constant number of
bits, with a logarithmic number of random bits. Formally, NP = PCP[O(log n), O(1)].
Table 7.1: The four quantities
Quantity
Value
Source
random bits
O(log n)
the sampling of the verifier
queried bits
O(1)
the alphabet of the locally testable code
completeness
1
honest proofs are always accepted
soundness
1/2
a lower bound on the rejection of false
proofs
Four rows. The constant of the second row is independent of the proof length; that
is the whole power of PCP.
Table 7.2: Three sizes
Object
Size
the proof length
poly(n)
the number of
queried bits
constant
the verifier code
constant (depending on the language)
26
Three rows. The third row is the point this paper seizes: the verifier itself is a piece
of code, it has a size, and it must be trusted.
7.2
The two constants have different sources
Place the PCP constant beside the constant of this paper.
Table 7.3: Two constants
Constant
Source
Depends on
the query number O(1)
the alphabet size of the
locally testable code
the language and the parameters
the cardinality five
the independence of the
failure modes
the frozenness of the rule set
Two rows. The difference in the second column is essential: one comes from coding
theory, the other from the trust structure.
Table 7.4: What improves what
Improvement
Lowers the
queries
Lowers the trust surface
a better code
yes
no
a stronger kernel
no
no (the kernel is still one item)
freezing the rule set
no
yes (keeps it at five)
Three rows. The second row says that the strength of the kernel does not change the
cardinality of the trust surface: however strong it is, it is still one item.
Table 7.5: Two statements about PCP
Statement
True
PCP makes the trust surface
disappear
false
PCP decouples verification cost
from size
true
Two rows. The second row is the real contribution of PCP: it decouples C from |π|,
not TR from |π|.
7.3
Why the trust surface cannot be derived from PCP
A natural thought: since the verifier reads only a constant number of bits, what must be
believed is also only a constant number of items. One step of that reasoning fails.
Table 7.6: Two steps
Step
Holds
few queries means few things to
believe
false
few queries means low verification
cost
true
Two rows. The first row is wrong: few queries only says “reads little”, not “believes
little”.
27
For the verifier to work it depends on four objects: the random source (truly or
pseudo-random, with a trusted seed), the code (the encoding must be trusted), the query
mechanism (memory access must be trusted), and the criterion (the acceptance rule must
be trusted). Together with the encoding of the statement being checked, these are five
items.
Table 7.7: The dependencies of the verifier
The verifier depends on
The component of this paper
the random source
bootstrap (the execution environment)
the code
statement encoding
the query mechanism
bootstrap
the criterion
kernel plus axioms
the proposition checked
hash plus encoding
Five rows. The second column shows that the dependencies of the PCP verifier are
isomorphic to the five components of this paper.
Table 7.8: Two conclusions
Conclusion
Content
PCP does not remove the
trust surface
it only moves it onto the verifier
the cardinality is
unchanged
it is still five
Two rows. The second row is the main conclusion of this chapter.
Table 7.9: Two ways of verifying
Object
C
TR
direct verification
O(|π|)
five
PCP verification
O(1)
five
Two rows. The second column changes, the third does not.
7.4
The three quantities are independent
Placing the three quantities side by side shows that each is independent.
Table 7.10: The three quantities
Quantity
Value
Determined by
C
O(1) to polynomial
the verification scheme
TR
five
the trust structure plus frozenness
Dh
Θ(K(π))
the information content
Three rows.
The three rows do not determine one another; this is the complete
description of “interface optimisation” in this paper.
Table 7.11: Three operations
Operation
C
TR
Dh
use PCP
lower
unchanged
higher (a bigger table)
freeze the rules
unchanged
kept at five
unchanged
rewrite the document
unchanged
unchanged
lower in the constant, not the
order
28
Three rows. The three rows say that no operation improves all three at once.
Table 7.12: Three goals
Goal
Feasible means
Price
fewer queries
PCP
Dh rises
less belief
none (the floor is
five)
—
less reading
none (the order
cannot fall)
—
Three rows. The “none” of the second and third rows are the two hard boundaries of
this paper.
7.5
Joint bookkeeping
Placing the two constants in one table, item by item, shows what PCP strengthens and
what it does not.
Table 7.13: Two accounts aligned
Component of this
paper
Its counterpart in a PCP scheme
Strengthened
hash
the commitment of the proof
partly (a commitment still relies on a hash)
kernel
the criterion of the verifier
yes (the criterion becomes a constant number of queries)
bootstrap
the random source and the execution
environment
no (still to be trusted)
encoding
the code and the alphabet
yes (the encoding becomes part of the proof)
axioms
the arithmetic the verifier relies on
no (still the same set)
Five rows. The third column has three “yes” and two “no”, so PCP moves only two
items.
Table 7.14: The cardinality after PCP
Item
Cardinality after PCP
the total
five
the indispensable
five
the implementations that
may change
two (kernel, encoding)
Three rows. “May change” in the third row means: the concrete algorithm of the
kernel and the concrete choice of encoding may change, the items themselves cannot be
removed.
Table 7.15: Three questions again
Question
Answer after PCP
how many bits are
queried
constant
how many items must
be believed
five
how many layers must
be read
unchanged (it depends on the content)
Three rows. The third row says that PCP does not touch the reading volume at all.
29
Table 7.16: Three optimisations
Optimisation
Gain
Price
use PCP
C falls to a constant
Dh may rise
change the kernel
none (the item count is
unchanged)
implementation complexity
simplify the
encoding
Dh falls slightly
C may rise
Three rows. The three rows are the complete menu of “interface optimisation” in this
paper: no improvement is free.
8
One complete ledger of a verdict chain
This chapter gives a concrete example and fills in every quantity of Chapters 2–7. All
numbers are indicative orders of magnitude, meant to display the format of the book-
keeping, not to record measurements.
Let the verdict π be: a certain elementary inequality holds for all integers in the inter-
val [2, 109]. The proof is piecewise interval arithmetic plus verification at the endpoints.
Table 8.1: The three objects of the example
Object
Content
Size (order)
π
the program, the piecewise data, the
endpoint certificate
102 MB
c
the checksums and the version lock
101 KB
a
the list of verified and unverified
segments
101 KB
Three rows. The first row differs from the second and third by four orders of magni-
tude; this is the concrete shape of the audit-bandwidth problem.
Design the covering chain with three layers.
Table 8.2: The three layers of the example
Layer
Content
Size (order)
π0
the complete data and program
102 MB
π1
103 segment summaries (one interval
bound each)
102 KB
π2
a 20-line summary table (the extrema of
the segment bounds)
100 KB
Three rows. The third row lies inside the audit bandwidth, so Dh = 2.
Table 8.3: The three quantities of the example
Quantity
Value (indicative)
h
100 KB
Dh
2
C
103 interval checks
Three rows. The 2 of the second row is the least number of layers: one layer does not
reach the bandwidth, three exceed what is necessary.
Register the trust surface item by item.
30
Table 8.4: The five items in the example
Component
The concrete object in this instance
hash
a member of the SHA-2 family, binding π to c
kernel
a decision procedure for interval arithmetic
bootstrap
version locks for the compiler and the mathematical library
encoding
the formal encoding of integers and intervals
axioms
the base theory of real arithmetic
Five rows. All five are present; removing any one falls into one of the failure modes
of Theorem 3.3.
Table 8.5: What each removal costs here
Removed
Consequence in this instance
hash
π can be replaced by another inequality
kernel
the correctness of the interval bounds has no judge
bootstrap
the same source produces different products under different library
versions
encoding
the bit string of “interval” has no determinate interpretation
axioms
the truth of the endpoint comparison varies with the base
Five rows. The second column carries the abstract failure modes down to concrete
objects.
Record the three quantities.
Table 8.6: How the three are recorded
Quantity
Way of recording
C = 103
a query record counted by segment
TR = 5
the list of five items plus the version of each
Dh = 2
the two-layer chain plus the checksum of each layer
Three rows. The number of layers in the third row is provable (the chain is given)
but not optimal (optimality cannot be proved, Proposition 4.8).
Table 8.7: Two claims about the layers
Claim
Provable
“two layers are reachable”
yes
“two layers are optimal”
no
Two rows. The second row is this paper’s prohibition on the phrase “optimal com-
pression”: only an upper bound can be reported.
The time conversion must be listed separately, because it is often mistaken for part
of the interface.
Table 8.8: The conversions
Conversion
Basis
Promisable
reading time per layer
the reading speed of the
auditor (an external
parameter)
no
total reading time = Dh× time per
layer
arithmetic
no (Dh is known only afterwards)
verification time = C× time per
query
arithmetic
yes (C is computable)
31
Three rows.
The third row is the only promisable part: verification time can be
computed from C, reading time cannot.
Table 8.9: Two promises
Promise
Basis
“verification needs 103 checks”
C
“reading needs two hours”
Dh× speed, and the speed is an external parameter
Two rows. The value in the second row depends on the auditor and is not supplied
by the interface.
Table 8.10: Two statements about promises
Statement
True
the interface can announce the
total review time in advance
false
it can announce the number of
checks and the number of layers
true
Two rows. The second row is the upper limit of what this paper allows to be promised.
If the verdict is translated into another formal system, the conclusions of Chapter 6
apply.
Table 8.11: The alignment of the example
Layer
The aligned content in this instance
syntactic
the correspondence of the interval-type constructors
local semantics
truth preserved by the comparisons on bounded intervals
global invariants
the completeness of the real structure
Three rows. The third row cannot be derived from the first two (Theorem 6.5); it
needs the separate isomorphism criterion (Theorem 6.6).
Table 8.12: The evidence of the example
Layer
Form of the evidence
syntactic
structural induction
local semantics
enumeration on a finite fragment
global invariants
an isomorphism map
Three rows. The existence of the map in the third row is meager (Theorem 6.2), so
in general it does not hold.
9
Boundaries and conclusion
9.1
Four conclusions
First, the trust surface is an oracle set of cardinality five, and no four-element subset covers
(Theorem 3.3); the minimal cover of the covering family is unique (Proposition 3.5); the
five items cannot be merged (Section 3).
Second, the understanding debt has the same order as prefix complexity (Theo-
rem 4.3), hence is uncomputable and cannot be approximated to o(log n) (Theorem 4.4);
32
zero debt implies K-triviality in one direction only (Proposition 4.6); and a covering
certificate gives only an upper bound (Proposition 4.8).
Third, verification cost and understanding debt are mutually unboundable (Theo-
rem 5.2), and the two cannot compensate each other (Section 5).
Fourth, the set of meaning-preserving translations is meager in the space of maps
(Theorem 6.2), its encoding is Π0
2-complete (Proposition 6.3), the three layers of evi-
dence are not interchangeable (Theorem 6.5), and the global layer is captured by the
isomorphism criterion (Theorem 6.6).
Table 9.1: The four conclusions
Conclusion
Main theorem
Form
the trust surface
3.3
a constant plus minimality
the debt
4.3, 4.4
same order plus unapproachability
non-compensation
5.2
counterexamples in both directions
dense failure
6.2, 6.3
category plus level
Four rows.
9.2
Three boundaries
First, five-fold minimality depends on two conditions: the rule set is frozen, and “de-
cidable” is taken in the Turing sense.
If the rules are not frozen the conclusion of
cardinality five fails (Section 3); if “decidable” is taken in another sense (say probabilistic
decidability), the failure modes must be listed afresh.
Second, the debt cannot be estimated, only recorded.
So interface design cannot
promise “to announce the audit work in advance”, only “to make it checkable afterwards”.
This separates this paper from the common engineering promise of an “estimated reading
time”.
Third, the density conclusion is in the sense of category and does not exclude the
existence of a concrete good translation. Meager is not empty, so Chapter 6 denies “the
rule” without denying “the instance”.
Table 9.2: The three boundaries
Boundary
Content
Location
one
frozenness plus the Turing sense
Sec. 3
two
record, never estimate
Thm. 4.4
three
category is not emptiness
Thm. 6.2
Three rows.
9.3
One sentence
The verdict interface is not a compression problem but two bookkeeping problems that
do not compensate each other: pin the part that must be believed to five items and keep
it fixed under frozen rules, and record honestly the number of layers that must be read
without promising an estimate. As for cross-language transfer, the right expectation is
not “find a good translation” but “verify local semantics inside a finite family, and verify
global invariants under structural conditions”.
33
The recomputation material, readings ledger and hashes of this paper are collected
in Appendix H: each row of Table H.1 corresponds to one numbered statement above,
and Table H.2 gives the first twelve digits of the SHA256 of the two files. Assertions
not in those tables fall outside the scope of recomputation and are not supported by
recomputation results.
The ledger and the consistency check
The ledger is arranged in the order of the main text, and the tag takes only one of three
values: proved, measured, programmatic. The number of rows of Tables 9.3 and 9.4
equals the number of numbered theorems, propositions, lemmas, corollaries, conjectures,
problems and observations in the main text; an entry present in the ledger but absent
from the main text, or the reverse, counts as a defect.
Table 9.3: The ledger, part one
No.
Statement
Tag
Section
Caliber
2.6
A reproducible verdict satisfies
|c| + |a| ≥K(π) −O(1).
proved
the information gap
holds under the premises of Sec. 2
3.2
The five components decide the
acceptance of π.
proved
the trust surface as an
oracle
holds under the premises of Sec. 3
3.3
The trust surface has cardinality
five and no four-element subset
covers.
proved
five-fold minimality
requires a frozen rule set
3.5
All minimal covers of the family
have cardinality five.
proved
the consistent covering
family
holds under the premises of Sec. 3
3.6
Under frozen rules the cardinality is
five for every verdict.
proved
the meaning of the
constant
holds under the premises of Sec. 3
4.2
hX(k) ≥k −O(1), with equality for
incompressible X.
proved
the structure function
holds under the premises of Sec. 4
4.3
The debt and K(π) have the same
order.
proved
the same order as
complexity
the constant depends only on the
bandwidth h0
4.4
The debt is not approximable from
above to o(log n).
proved
unapproachability
holds under the premises of Sec. 4
4.6
Zero debt implies K-triviality; the
converse needs computability.
proved
zero debt and
K-triviality
one direction only on general strings
Table 9.4: The ledger, part two
No.
Statement
Tag
Section
Caliber
4.8
A covering certificate proves only
Dh ≤k.
proved
the certificate gives
only an upper bound
a negative algorithmic statement, not
a claim that the object fails to exist
4.9
The shape of hX for incompressible
and for periodic strings.
proved
the shape of the
structure function
an existence statement about
recoverability
5.2
No one-sided bound holds between
C and Dh.
proved
non-compensation
two instances, one per direction
5.3
C · Dh ≥Ω(K(π)/ log |π|).
proved
the product lower
bound
holds under the premises of Sec. 5
6.2
The meaning-preserving set is
meager.
proved
the density theorem
holds under the premises of Sec. 6
6.3
The meaning-preserving set is
Π0
2-complete.
proved
the Borel level
holds under the stated encoding
6.5
The three layers of evidence are not
interchangeable.
proved
the three layers
an existence statement, three
constructions
6.6
Saturated models of the same
cardinality agree on global
invariants iff isomorphic.
proved
the criterion for global
invariants
a two-way equivalence on the given
class
6.7
For a finite family and finitely many
sentences the question is decidable.
proved
the positive result
an existence statement about a
decision procedure
34
Tables 9.3 and 9.4 have 18 rows in all: 18 proved, 0 measured, 0 programmatic. The
six items of Table 9.5 were checked one by one on the finished file; the result column
writes only pass or fail, never a degree.
Table 9.5: The consistency check
Check
Method
Criterion
Result
terminology
search the special names of the paper
each name defined once, or in the table of
Appendix C
pass
tags complete
extract the final tag of each numbered
statement
exactly one tag per statement
pass
caliber lines
compare each statement with the line
below it
one preserved/misread line per statement
pass
ledger coverage
compare the statement count with the
rows of Tables 9.3 and 9.4
the two numbers agree
pass
reference reachability
extract references to appendix items
each has a corresponding entry
pass
forbidden phrasing
search theorem-style statements
without a tag
zero hits
pass
Table 9.6: The recomputation files
File
Content
First twelve of SHA256
recheck-13.py
recomputation script
8a189a020abc
readings-13.csv
readings ledger
e4c4e48724cc
The two files of Table 9.6 are submitted with the paper; both are pure standard-library
implementations, and the last line of the script prints ALL PASS when it passes.
Falsification and correction record
Each entry of this record is one row, arranged as original idea, way of falsification,
and where the asset went. Only ideas actually overturned or narrowed are registered;
conclusions that survived are not listed here.
Table 9.7: The falsification record
Original idea
Way of falsification
Where the asset went
five-fold minimality can be
replaced by the narrative “each
of the five steps is
indispensable”
minimality has to rest on a combinatorial
fact: each of the five four-element subsets
of a five-element set misses exactly one
class, and no four-element cover exists
the lower bound of Theorem 3.3 is
written mode by mode, and T-01 of
Appendix H gives the combinatorial
check
some one-sided bound between
C and D exists, only the
constant being unknown
400 reversed-order samples give Kendall
tau = −1.000: the two quantities lie along
an anti-monotone curve
Theorem 5.2 states “no f, no g”
explicitly, and T-04 of Appendix H gives
the readings
the density of alignment failure
is only a restatement of
measure-theoretic language
on finite models the fraction of random
maps agreeing with the reference
semantics falls like 2−m with the number
of sampled points (0.0640/0.0165/0.0020),
so the preserving set really is sparse
Chapter 6 states density as a samplable
criterion, and T-05 of Appendix H gives
the readings
35
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Arora, Sanjeev, and Shmuel Safra. 1998. “Probabilistic Checking of Proofs: A New
Characterization of NP.” Journal of the ACM 45 (1): 70–122.
[2] Arora, Sanjeev, Carsten Lund, Rajeev Motwani, Madhu Sudan, and Mario Szegedy.
1998. “Proof Verification and the Hardness of Approximation Problems.” Journal of
the ACM 45 (3): 501–555.
[3] Babai, László, Lance Fortnow, Leonid Levin, and Mario Szegedy. 1991. “Checking
Computations in Polylogarithmic Time.” In Proceedings of the 23rd Annual ACM
Symposium on Theory of Computing, 21–31. New York: ACM.
[4] Ben-Sasson, Eli, Alessandro Chiesa, Eran Tromer, and Madars Virza. 2017. “Scalable
Zero Knowledge via Cycles of Elliptic Curves.” Algorithmica 79 (4): 1102–1160.
[5] Thompson, Ken. 1984. “Reflections on Trusting Trust.” Communications of the ACM
27 (8): 761–763.
[6] Kolmogorov, Andrei N. 1965. “Three Approaches to the Quantitative Definition of
Information.” Problems of Information Transmission 1 (1): 1–7.
[7] Li, Ming, and Paul Vitányi. 2008. An Introduction to Kolmogorov Complexity and
Its Applications. 3rd ed. New York: Springer.
[8] Downey, Rodney G., and Denis R. Hirschfeldt. 2010. Algorithmic Randomness and
Complexity. New York: Springer.
[9] Nies, André. 2009. Computability and Randomness. Oxford: Oxford University Press.
[10] Oxtoby, John C. 1980. Measure and Category. 2nd ed. Graduate Texts in Mathe-
matics 2. New York: Springer.
[11] Goldreich, Oded. 2008. Computational Complexity: A Conceptual Perspective. Cam-
bridge: Cambridge University Press.
[12] Arora, Sanjeev, and Boaz Barak. 2009. Computational Complexity: A Modern Ap-
proach. Cambridge: Cambridge University Press.
[13] Kechris, Alexander S. 1995. Classical Descriptive Set Theory. Graduate Texts in
Mathematics 156. New York: Springer.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0A; The Fibre
Structure of Conditional Evidence - Cartesian Lifting, Ordinal Depth, and Linear
Non-Vacuity.” Zenodo. https://doi.org/10.5281/zenodo.25110347
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0B; The Arithmetic
Hierarchy of Evidence Spectra - 0’-Computable Moduli, Priority Constructions,
36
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
37
Appendix A. Protocol of the machine checks
A.1 Coverage decision. Input domain: a set of components S and a verdict π. Predicate:
the acceptance of π is decidable under S. Criterion: pass. Cost: O(|S| · |π|). Coun-
terexamples that must be rejected: judging a four-element subset to cover (it contradicts
Theorem 3.3); judging a set containing an undefined component to cover.
A.2 Uniqueness of the minimal cover.
Input: the covering family.
Predicate: all
minimal covers have the same cardinality, namely five. Criterion: pass. Cost: O(25).
Counterexamples that must be rejected: allowing two minimal covers of different cardi-
nalities (it contradicts Proposition 3.5).
A.3 Structure function. Input: the table of prefixes of a string X and a description
length k. Predicate: hX(k) equals the longest recoverable prefix. Criterion: agreement
with direct enumeration. Cost: O(2k · |X|). Counterexamples that must be rejected:
judging hX to be strictly increasing in k (it is only non-decreasing); judging the all-zero
string incompressible.
A.4 Upper bound on the debt. Input: a covering chain and a bandwidth h. Predicate:
the last layer has size at most h. Criterion: on passing, print Dh ≤k. Cost: linear.
Counterexamples that must be rejected: inferring Dh = k from the existence of the chain
(Proposition 4.8); judging a last layer larger than the bandwidth to satisfy the bound.
A.5 Mutual unboundability. Input: two classes of instances (PCP type, line-by-line
type). Predicate: no monotone relation between C and Dh exists. Criterion: the two
classes point in opposite directions. Cost: linear. Counterexamples that must be rejected:
judging the PCP type to have small D as well; judging the line-by-line type to have small
C as well.
A.6 Density. Input: a partial map on finitely many points. Predicate: it extends to
a full map that fails to preserve meaning. Criterion: pass. Cost: O(number of points).
Counterexamples that must be rejected: claiming that preservation on finitely many
points implies global preservation (the converse of Theorem 6.2); treating a basic open
set as closed.
A.7 Non-interchangeability of the three layers. Input: the three constructions (nega-
tion map, fragment identity, isomorphism plus permutation). Predicate: the preservation
and failure patterns agree with Theorem 6.5. Criterion: pass. Cost: linear. Counterex-
amples that must be rejected: judging syntactic alignment to imply local semantics;
judging local semantics to imply global invariants.
Table A.1: The seven checks
Item
Run
Result
A.1
yes
pass
A.2
yes
pass
A.3
yes
pass (k ≤20)
A.4
yes
pass
A.5
yes
pass
A.6
yes
pass
A.7
yes
pass
Seven rows. The second column is “yes” throughout; items not run are not listed in
this table.
38
Appendix B. List of counterexamples
B1 Treating “compressed to a constant” as “the reading problem is solved” (Ch. 1).
B2 Treating the trust surface as a variable that drifts with the rules (Sec. 3).
B3 Merging the five items into four (Sec. 3).
B4 Treating low debt as “the document is well written” (Proposition 4.6).
B5 Treating a covering certificate as a proof of optimality (Proposition 4.8).
B6 Using PCP to argue that nothing need be trusted (Sec. 7).
B7 Confusing the query constant with the trust-surface constant (Sec. 7).
B8 Using a low C to offset a high Dh (Theorem 5.2).
B9 Treating meager as empty (the third boundary of Sec. 9).
B10 Treating local semantic preservation as global invariant alignment (Theorem 6.5).
Appendix C. Table of symbols
Table C.1: The symbols
Symbol
Meaning
π
the verdict
c, a
the certificate, the audit record
R
the frozen rule set
TRR(π)
the trust surface
(π0, . . . , πk)
the covering chain
Dh
the understanding debt
hX(k)
the structure function
K
prefix complexity
C
verification cost
S
the meaning-preserving set
Ten rows.
Appendix D. Criterion cards
Table D.1: The five cards
Question
What to look at
What to decide
how many items must be
believed
the number of failure modes
five
can one be dropped
whether its failure mode is
absorbed by another
no
how large is the debt
the number of layers of the chain
only an upper bound
can the debt be estimated
—
no (not approximable to o(log n))
is the translation reliable
check the three layers separately
they are not interchangeable
Five rows.
Appendix E. Conventions of recomputation
E.1 Units of size.
Decimal orders throughout (KB = 103 B), never binary, to avoid
confusion with the definition of the bandwidth.
39
E.2 The debt. Layers are counted as in Definition 2.5; once the bandwidth h is fixed
the debt is determined uniquely.
E.3 Complexity.
K is taken in the prefix-free sense, and constant terms are not
counted in the order.
E.4 Category. Meager means a countable union of nowhere dense sets; the Baire space
carries the product topology.
E.5 Indicative values. All numbers of Chapter 8 are indicative orders and constitute
no measurement; the format of the bookkeeping is the content of this paper, the numbers
are not.
E.6 What is not done. No concrete debt value is claimed for any verdict, and no
optimality is claimed for any translation.
Appendix F. Dependency graph of the proofs
Table F.1: Who depends on what
Proved
Depends on
3.2
the five-step replay of Def. 2.2
3.3
the independence of the five failure modes
3.5
3.3 plus a cardinality comparison
4.2
the encoding of description lengths
4.3
the slicing construction plus the concatenation construction
4.4
the unapproachability of K
4.6
the mutual recovery of the debt and K
4.8
a universal negative cannot be proved finitely
5.2
the two classes of instances
6.2
Baire category plus dense open sets
6.3
the quantifier form plus the standard reduction
6.5
the three constructions
6.6
Keisler–Shelah
Thirteen rows. Five external references.
Table F.2: The five external references
External reference
Location
Use
the PCP theorem
Ch. 7
the source of the query constant
the unapproachability of K
4.4
non-estimability
the Baire category theorem
6.2
density
Keisler–Shelah
6.6
the isomorphism criterion
K-triviality
4.6
the description of zero debt
Five rows. There is no cycle: Chapter 5 does not depend on Chapters 6 and 7, and
Chapter 7 depends only on Chapters 2 and 3.
Appendix G. Master table of data
G.1 The five items and their failure modes.
40
Table G.1: The five items
Component
Type of failure
Decidable after removal
hash
forgery
no
kernel
degeneracy
no
bootstrap
indeterminacy
no
encoding
meaninglessness
no
axioms
relativisation
no
Five rows. The third column is “no” throughout, hence the cardinality is five.
G.2 The three quantities.
Table G.2: The three quantities
Quantity
Order
Determined by
C
O(1) to polynomial
the verification scheme
TR
five
the trust structure
Dh
Θ(K)
the information content
Three rows.
G.3 The three layers.
Table G.3: The three layers
Layer
Decidability
Criterion
syntactic
decidable
structural induction
local semantics
semi-decidable
finite enumeration
global invariants
undecidable
isomorphism
Three rows.
G.4 The bookkeeping of the instance of Chapter 8.
Table G.4: The instance
Quantity
Value (indicative)
the size of π
102 MB
the audit bandwidth h
100 KB
Dh
2
C
103 checks
TR
five
Five rows. The second column is indicative orders throughout.
G.5 The two constants.
Table G.5: The two constants
Constant
Value
Source
the query number
O(1)
PCP
the trust surface
five
the failure modes
Two rows. The two rows do not imply each other.
41
Appendix H. Recomputation files, readings and hashes
Three recomputable items are submitted with this paper: the script recheck-13.py, the
readings ledger readings-13.csv, and the correspondence of readings with theorems in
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
five four-element subsets, each
missing one class
3.3
the combinatorial check of minimality
T-02
the set of values of |TR| is {5}
3.6
the cardinality is independent of the verdict
T-03
the all-zero string at k = 20
recovers 262144 bits
4.2
structure lets a short description recover a long
prefix
T-04
Kendall tau = −1.000
5.2
no one-sided bound between C and D
T-05
0.0640 / 0.0165 / 0.0020
6.2
the preserving set is sparse, a discrete shadow of
being meager
Table H.2: Hashes of the recomputation files
File
Content
First twelve of SHA256
recheck-13.py
recomputation script
8a189a020abc
readings-13.csv
readings ledger
e4c4e48724cc
The hash is the first twelve digits of SHA256; a single changed character alters it, so
it can be used to check whether a delivered file and a recomputation file are the same
version. The values of Table H.1 are printed by actually running the script, not filled in
by hand; assertions the script does not cover never appear in that table.
Appendix I. Revision record of this version
The record gives, item by item, the previous state and its disposal; only changed items
are registered, and paragraphs and tables not listed were left untouched.
(1) The statement of 4.3 sat in the same paragraph as its proof, which gave only a
sketch and did not fix the bandwidth. Previous state: the text ran “. . . +O(1). Sketch
of proof. Upper bound: . . . ” in one breath; and Dh depends on the bandwidth h, so
for h ≥|π| one has Dh = 0 and the lower bound cannot hold. Disposal: the statement
now fixes the audit bandwidth h0, the constant is declared to depend only on h0, and the
proof is completed with the two halves ⌈K/h0⌉+ 1 and (K −O(1))/h0.
(2) 4.6 gave only a sketch yet was marked as complete. Previous state: it began with
“Sketch of proof.” and ended with “qed”, and the original statement read “the strings of
zero debt are exactly the K-trivial strings”. The latter fails for general strings: the last
layer of a constant-layer chain has at most h0 bits, which gives K(X↾n) ≤h0+O(1), that is
X computable, whereas non-computable K-trivial strings are known. Disposal: replaced
by one direction plus a computable converse (zero debt implies K-trivial; X computable
implies zero debt). The earlier plan of “completing it to a two-way construction” would
have proved the converse false, so the statement was downgraded and made consistent
42
with Theorem 4.3 (D = O(1) gives K = O(1)). The abstract, the introduction, the
conclusion, the tables of statements and the ledger were changed accordingly.
(3) The proof of 6.2 corrected itself midway. Previous state: the proof first said “to
prove meagerness one needs something stronger”, then said “switch to a direct construc-
tion”, and the draft sentence stayed in the main text; when only the first paragraph was
replaced, the two old paragraphs remained after the qed, giving two proofs and two qeds.
Disposal: the two old paragraphs (including the second qed) were deleted, and only the
dense-open-set argument through Nφ was kept.
(4) 6.3 gave only a sketch yet was marked as complete. Previous state: it began with
“Sketch of proof.” and dismissed completeness in one sentence. Disposal: completed with
the reason for the rise from Π0
1 to Π0
2 and with the effectivity of the standard reduction.
(5) A table note gave the wrong row count. Previous state: a table with one data row
was annotated “two rows”. Disposal: changed to “one row”.
Beyond these five items, the theorems, tables and references of the main text are
unchanged.
43
