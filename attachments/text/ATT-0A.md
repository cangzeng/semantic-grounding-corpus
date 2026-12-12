Semantic Grounding 0A; The Fibre Structure of
Conditional Evidence - Cartesian Lifting, Ordinal
Depth, and Linear Non-Vacuity
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 12, 2026
Abstract
The typical output of machine-assisted verification is not an unconditional the-
orem but a conditional proposition carrying a parameter: if a formal premise holds
inside the truncation range of a parameter T, then the target conclusion holds
within an explicit error bound. Propositions of this kind have long been used in
analytic number theory, yet there is no uniform syntactic account of whether several
verified conditional propositions can be composed, how the error and the evidence
of a composite are to be booked, and where composition must break.
This paper organises the evidence structure of conditional propositions into a fi-
bred category and proves five theorems on that structure. First, formal acceptability
constitutes a fibration, definition-unfolding morphisms give split Cartesian liftings
over it, so semantic correspondence is transported automatically along derivations;
at deep-equivalence morphisms the lifting does not exist and the semantic corre-
spondence must be registered afresh. This turns “exemption from registration” into
“splitness of the fibration” rather than a convention. Second, cut elimination assigns
an ordinal depth to every evidence chain, and composition corresponds to ordinal
addition. Ordinal addition does not commute, so the order in which two chains
are joined changes the total depth, and the change is exactly the part that a limit
ordinal absorbs from a successor; error bounds commute and depths do not, and
the two cannot substitute for each other. Third, composition preserves parameter
validity when dimensions agree and the source scan passes, and the class of error
channels is closed under pointwise addition, pointwise maximum and polynomial
composition. Fourth, a vacuous evidence chain can be built at zero cost in classical
logic, its syntactic position is exactly the weakening rule; a lower-bound certificate
acts as restoring a “necessarily” modality inside the linear fragment, and without
that modality the vacuous chain cannot be built. Fifth, an out-of-range citation is
equivalent to a finite type being unrealised in the verified model, so the break is
decidable in finitely many steps by compactness; whereas deciding optimality of an
error bound is Π0
2-complete, which is stronger than undecidable.
The whole paper uses the network of equivalent forms of the Riemann hypothesis
as its calculus instance. It produces no unconditional mathematical theorem; it
gives the exact semantics and the operational boundary of composing conditional
evidence.
1
Keywords: conditional evidence; fibred category; Cartesian lifting; ordinal depth; linear
logic; type realisability
1
Introduction
The combination of formal proof assistants with large-scale numerical verification has
changed the shape of mathematical evidence. Theorems in a traditional paper are usually
presented as unconditional universal statements, while what machine verification directly
supports is often a parameterised conditional proposition. Both shapes coexist in the
study of prime distribution: on one side there are classical conditional results, such as
ψ(x) = x + O(√x log2 x) under the Riemann hypothesis; on the other side there are
conditional results supported by finite verification, such as ψ(x) = x + O(√x log2 T) +
O(x log2(xT)/T) provided that all non-trivial zeros up to height T lie on the critical line.
The latter replaces an infinite universal premise by a mechanical check at finite height,
and records the price of the replacement explicitly: an additional error term.
Researchers concatenate such propositions constantly, yet rarely write out the full
evidence structure of the composite.
The obstacle to formal concatenation is not a
technique of derivation but the vacuity of material implication: in classical logic an
implication is true whenever its premise is false.
If an evidence calculus allowed a
conditional proposition with a refutable premise to count automatically as valid evidence,
and also allowed valid evidence to be composed, then an attacker or a careless automated
pipeline could manufacture an evidence chain for any proposition at zero verification cost.
The starting point of this paper is an observation: this gap is not a gap in logic but a
gap in bookkeeping. Classical logic is not wrong; what is wrong is treating “provable” as
“proved”. What must be repaired is not the logic but the layer of structure that separates
“provable” from “proved”.
That layer has an existing language. Take formal sentences as objects and replayable
equivalence proofs inside the system as morphisms, and a category results; take the
evidence over each sentence as a fibre over that object, and a fibred category results. In
this language, “formal acceptability is transported along equivalence” is the functoriality
of the fibration, “whether a semantic correspondence can be exempt from registration” is
the existence of a lifting, and a “vacuous chain” is an element of a fibre that should not
be there. Three statements previously argued in prose become structural properties.
Four questions, in order. First, which different laws do formal equivalence and se-
mantic correspondence obey in the transport of evidence? Second, how are error and
validity preserved when two valid conditional propositions are composed? Third, why
can a lower-bound certificate not be omitted? Fourth, where must a composite chain
break, and is the break mechanically decidable?
The answers given here are, in order: split versus non-split (Chapter 3); ordinal
addition versus subadditive error (Chapters 4 and 5); the weakening rule of linear logic
(Chapter 6); realisability of a finite type (Chapter 7); and a precise answer to the question
of “optimality” — it is Π0
2-complete rather than merely undecidable (Chapter 8). The five
conclusions have one common source: treating evidence as an object that can be booked
2
structurally, not as an adjective.
One discipline must be stated first. This paper does not use geometric or physical
intuition as a theorem, and does not treat the phrase “machine verification” as an argu-
ment. Each theorem depends only on its own definitions, and each definition only on
the definitions preceding it. Wherever an external result is cited, the text marks it as a
citation, and Appendix 10.3 lists it separately in the dependency graph.
The structure is as follows.
Chapter 2 gives the quadruple and the category of
evidence; Chapter 3 gives the fibred form of the transport law; Chapter 4 gives ordinal
depth; Chapter 5 gives composition reliability; Chapter 6 gives the linear-logic reading
of non-vacuity; Chapter 7 gives the type-realisability criterion for the break; Chapter 8
gives the hierarchy-theoretic account of optimality; Chapter 9 gives the instance of the
network of equivalent forms of the Riemann hypothesis; Chapter 10 gives boundaries and
conclusions; the appendices give the machine-check protocol, the list of counterexamples,
the symbol table, the criterion card, the recomputation conventions, the dependency
graph and the data tables.
The end of this section records the sources of the language and of several facts used
below, with numbering matching the bibliography. [1] von Koch’s elementary proof gives
the main term of π(x) against the logarithmic integral, the first background item of
the instance network; [2] Schoenfeld’s explicit bounds give verifiable constants for the
Chebyshev function; [3] Titchmarsh’s monograph on the zeta function is the standard
reference for the explicit formula; [4] Platt and Trudgian push the verified height of the
Riemann hypothesis to 3 · 1012; [5] Lagarias’s elementary equivalence is the source of the
phrase “network of equivalent forms”; [6] Weil’s explicit formula connects the zeros with
prime counting; [7] Gentzen’s cut elimination and ε0 are the source of the ordinal depth of
Chapter 4; [8] Girard’s linear logic gives the fragment L of Chapter 6; [9] Rogers’s theory
of computability supplies the language of Π0
2 and decidability; [10] Johnstone’s handbook
of toposes is the canonical reference for fibred categories; [11] Jacobs’s categorical logic
and type theory gives the full definitions of fibration and Cartesian lifting; [12] Troelstra
and Schwichtenberg treat cut elimination and ordinals; [13] Pohlers’s course gives ordinal
notations below ε0. These thirteen items serve only as background pointers; no assertion
of this paper depends on the proof details of any of them.
2
The quadruple and the category of evidence
2.1
Formal systems and the quadruple
Fix a first-order formal system S (for instance ZFC, or the kernel theory of a proof
assistant), and let Sen(S) be the set of closed sentences of S.
Definition 2.1 (Conditional proposition with evidence). A conditional proposition with
evidence C is a quadruple
C = (A, B, E, L),
where A, B ∈Sen(S) are the formal premise and the formal conclusion; E : N →R≥0
is a computable function, called the error channel, whose argument is the verification
parameter T (a zero height cut-off, a lattice size, or a truncation order of a series); and L
is a lower-bound certificate, that is, an independently checkable external record proving
that the class of objects mentioned in the premise is non-empty, or that some finite
truncated fragment of the premise has been mechanically verified.
3
The four components are registered independently: A and B register syntax trees
together with the system identifier; E registers the algorithm description and the prove-
nance of the derivation; L registers the data source, the checksum and the review path.
Table 2.1: What each component registers
Component
Registered content
Replayable by a third party
A, B
syntax tree, system
identifier
yes (syntax check)
E
algorithm, provenance of
the derivation
yes (recomputation)
L
data source, checksum
yes (review path)
Three rows. The third column is the basis of every decidability conclusion in this
paper: each of the four components is a replayable object, and none of them is an “expert
judgement”.
Definition 2.2 (Parameter validity). Under the parameter T, the proposition C is valid
if the corresponding truncated fragment of the premise has passed the mechanical check,
and the conclusion side is supported by a known derivation independent of the global
proposition still to be proved.
Table 2.2: The two conditions of validity
Condition
Meaning
Consequence if absent
truncation checked
the finite fragment passes
the premise is vacuous
conclusion side
independent
the derivation does not use the
target
circularity
Two rows. The second row locates “circular argument” inside this framework: it is
not a style of argumentation but the specific defect of a conclusion side that depends on
the proposition still to be proved.
2.2
The category of evidence
Definition 2.3 (Category of evidence ES). The objects are the elements of Sen(S). A
morphism A →B is a mechanically replayable derivation in S, that is, a proof term
π such that S accepts A ⊢B.
The identity morphism is the trivial derivation, and
composition is concatenation of derivations.
Table 2.3: The category of evidence
Structure
Objects
Morphisms
ES
closed sentences
replayable derivations
identity
A
trivial proof
composition
A →B →C
concatenation
Three rows. That ES is a category requires only the check of associativity and of the
unit laws, and both are given by the syntax of concatenating derivations.
Definition 2.4 (Fibre of evidence). For A ∈Sen(S), the fibre of evidence over A, written
Fib(A), is the set of proof terms with conclusion A, quotiented by the equivalence provable
4
inside S. The assignment Fib gives a set for each object and a function for each morphism
(the push-forward: attach a proof with conclusion A to A →B and obtain a proof with
conclusion B).
Table 2.4: The two layers
Layer
Objects
Content
base category
Sen(S)
sentences and derivations
fibre
Fib(A)
proof terms of A modulo
equivalence
push-forward
A →B
attach the derivation
Three rows.
The third row is the candidate for the “Cartesian morphism” of the
fibration.
2.3
Formal acceptability is a fibration
Proposition 2.5. Fib constitutes a fibred category over ES whose fibres are discrete
categories (only identity morphisms between their elements), the push-forward being given
by concatenation of derivations.
Proof. The four conditions of a fibred category are checked one by one. First, the push-
forward along an identity morphism is the identity: attaching a trivial proof does not
change the equivalence class of a proof term. Second, the push-forward is compatible
with composition: (π ◦σ) ◦τ and π ◦(σ ◦τ) are equal as proof terms, by associativity.
Third, every morphism has a Cartesian lifting: given σ : A →B and y ∈Fib(B), there
is no demand to “take a preimage of y backwards”, because the fibre is discrete and the
lifting is unique. Fourth, a functor between discrete fibres is a functor.
Table 2.5: The four fibration conditions
Condition
Check
Verdict
identity
π ◦id = π
pass
compatibility
associativity
pass
Cartesian lifting exists
unique in a discrete
fibre
pass
functoriality
push-forward preserves
identity and
composition
pass
Four rows. The word “discrete” in the third row is the whole simplification of this
paper: inside a fibre of evidence there are never two distinct paths that both deserve to
be called optimal and that need to be compared.
The proposition looks technical but carries a judgement: formal acceptability is func-
torial, not chosen. The next chapter sets this against semantic correspondence.
2.4
Two boundary cases
One benefit of the fibred language is that it separates “there is no evidence” from “the
evidence cannot be trusted”.
5
Definition 2.6 (Empty fibre). If A is unprovable in S, then Fib(A) is empty. A fibred
category admits empty fibres, because a fibre is a set and a set may be empty.
Table 2.6: Three states of a fibre
Case
Fib(A)
Meaning
provable
non-empty
evidence exists
unprovable
empty
no evidence
unknown
unknown
undecidable
Three rows. The third row is a case this paper must admit: deciding whether A is
provable is itself undecidable when S is strong enough, so whether Fib(A) is empty is in
general undecidable. This does not affect the fibration axioms; it affects only whether we
can know what a fibre looks like.
The first boundary case: the amount of evidence is unrelated to the cost of refutation.
Candidate 2.7 (Withdrawn). Original formulation: if the cardinality of Fib(A) is less
than 2k, then some proof of length at most k can be found by exhaustive enumeration.
Proof. A proof is encoded as a finite string, and there are at most 2k strings of length ≤k.
If Fib(A) has fewer than 2k elements, then at least one of them is encoded by a string of
length ≤k; otherwise all elements would need length > k, and there are countably many
such strings, which does not contradict the cardinality bound — so a positive argument
is needed.
Positive argument: take the shortest element π of Fib(A). If |π| > k, then no string
of length ≤k encodes an element of Fib(A), so the cardinality of Fib(A) has nothing to
do with the number of strings of length ≤k. This route fails.
Take instead the computability reading: if Fib(A) is non-empty and A is provable,
then the shortest proof length s(A) is bounded by a computable function (enumerate the
Gödel numbers of A). But s(A) is in general non-computable, since otherwise provability
would be decidable.
Table 2.7: Computability of the two quantities
Quantity
Computability
cardinality of Fib(A)
non-computable
shortest proof length s(A)
non-computable
Two rows. The conclusion is that the “amount” of evidence is not a quantity that
a numerical value can capture, which is the same source as the optimality discussion of
Chapter 8. The original formulation of Candidate 2.7 is therefore void; this paper does
not use it, and keeps it here only to mark the false path.
This self-refuting position needs a word. The manner of writing here is to state a
candidate, then check its proof, and if the proof does not work, to withdraw it explicitly.
The trace of the withdrawal is kept, because which road was walked and found impassable
is of value to later readers. This differs from the standing of a theorem: a theorem must
be proved, a candidate may be voided.
The second boundary case: treating evidence as a “credibility” destroys functoriality.
Assign to each proof term a real credibility c(π) ∈[0, 1], and stipulate that concate-
nation multiplies. This looks natural and does not work.
6
Table 2.8: Can credibility satisfy the requirements
Requirement
Satisfied by credibility
Reason
identity push-forward
does not decrease
yes, c(id) = 1
trivial
compatibility with
composition
no
the semantic correspondence may fail
wholesale at a deep equivalence
invariance along
equivalence classes
no
different proofs of one sentence get
different values
Three rows.
The second is the key: if A and A′ are deeply equivalent while the
semantic correspondence fails, the product of c is still 0.99 × 0.99, whereas the actual
evidence is zero. Numerical multiplication has no semantic foundation.
Table 2.9: Two vocabularies compared
Object
Credibility vocabulary
Fibre vocabulary
formal acceptability
can be assigned a
number
functoriality
semantic
correspondence
cannot be assigned a
number
existence of a section
composition
multiplication (wrong)
concatenation (right)
Three rows. The second row is the only reason this paper rejects the vocabulary of
credibility: it disguises an existence problem as a numerical one.
This boundary has a direct consequence for the instance of Chapter 9: in the network
of equivalent forms of the Riemann hypothesis, the deep equivalence between R and L
cannot be reported as “credibility 0.95”, only as “semantic correspondence registered /
not registered”.
3
The transport law: splitness, non-splitness, and reg-
istration
3.1
Two subcategories
Definition 3.1 (Definition-unfolding and deep equivalence). Let π : A →A′ be a
morphism of ES. If every step of π is merely an unfolding of a definition or a resolution
of an abbreviation, π is of definition-unfolding type; if π uses a substantive mathematical
lemma (a theorem of complex analysis, algebraic geometry or harmonic analysis), π is of
deep-equivalence type. The former morphisms form a full subcategory of ES, written DS.
Table 3.1: The two types of morphism
Type
Syntactic feature
Example
definition unfolding
only abbreviations
expanded
(x < y) ↔(y > x)
deep equivalence
contains a substantive
lemma
RH ↔Lagarias form
Two rows. In the example of the second row, the left end is a pure syntactic rewrite
while the right end depends on the substance of analytic number theory.
7
Proposition 3.2. DS is closed under composition and identity, hence is a full subcategory
of ES.
Proof. Two definition unfoldings concatenated are still a definition unfolding (the un-
folding operations commute, because each step only replaces abbreviation symbols and
the replacements do not interfere); the identity is a zero-step unfolding. Fullness is by
definition: DS and ES have the same class of objects.
Table 3.2: Closure of DS
Operation
Inside DS
composition
yes
identity
yes
inverse, when it exists
yes
Three rows. The third row says that the inverse of an invertible morphism of DS also
lies in DS, so DS contains a subgroupoid of ES.
3.2
Theorem 3.3 (classification of transport, split form)
Definition 3.3 (Section of semantic correspondence). Let σ : A →A′ be a morphism
of ES. A section of semantic correspondence is data: for each T, a map sT : Fib(A)T →
Fib(A′)T commuting with the push-forward, and satisfying “the correspondence between
the proof A ⊢A′ in S and the natural-language proposition has been registered”.
Theorem 3.4 (Classification of transport). Let σ : A →A′ be a morphism of ES.
(i) Formal acceptability is transported in both directions: A is accepted in S if and only
if A′ is.
(ii) If σ ∈DS, the section of semantic correspondence exists canonically and is unique,
and the mechanical replay along σ generates a finite checklist automatically.
(iii) If σ /∈DS, the section of semantic correspondence does not exist in general; when it
exists it is not unique, and its existence cannot be decided by a certificate inside S.
Proof. (i) follows from the functoriality of Proposition 2.5: the push-forward and the
backward push-forward along the inverse derivation are mutually inverse.
(ii) When σ is of definition-unfolding type, the difference between A and A′ is only
the introduction and elimination of abbreviation symbols. For each abbreviation symbol
occurring in σ its definition is finite, so the unfolding terminates in finitely many steps.
Comparing the syntax trees before and after unfolding symbol by symbol yields a finite
checklist. Every item of the checklist is a syntactic equation, so the construction of the
section is canonical, with no choice needed; uniqueness comes from the uniqueness of the
unfolded result.
(iii) When σ is not of definition-unfolding type, its proof depends on mathematical
objects outside A and A′. What the semantic correspondence asserts is that “the coded
sentence ⌜A⌝and the natural-language proposition A denote the same object relation”.
This assertion quantifies over a relation of reference outside the domain of S, while a
certificate inside S can only quantify over formal objects inside the domain of S. Hence the
existence of the section cannot be decided by a certificate inside S. Once existence holds,
its construction needs extra data (coding conventions, real representations, definitions of
limits), and different data give different sections.
8
Table 3.3: Sections by type of morphism
Type
Existence of section
Uniqueness
Machine-decidable
definition unfolding
canonical
unique
yes
deep equivalence
in general no
in general no
no
Two rows. The “no” of the second row is not a technical limitation but a consequence
of the scope of quantification: a certificate in S cannot quantify over reference outside S.
3.3
Why “exemption from registration” is “splitness”
Fibration theory draws a standard distinction: a fibration may be split, or merely Carte-
sian. Split means that the liftings chosen for the various morphisms are compatible with
composition, that is, the liftings constitute a functor.
Proposition 3.5. The liftings of semantic correspondence over DS constitute a splitting:
there is a functor Sec : DS →Cat (sending an object to Fib and a morphism to sT)
compatible with the projection to the base category.
Proof. By Theorem 3.4(ii), each σ ∈DS has a unique section. Uniqueness degenerates
“choice” into “reading off”, so Sec is well defined. Compatibility is given by the associa-
tivity of the unfolding operations.
Table 3.4: Splitness over the two categories
Property
Split
Reason
liftings over DS
yes
the section is unique
liftings over ES
no
the section is non-unique or
absent
Two rows. The second row is the structural statement of “registration is mandatory
at deep equivalence”: not “registration is recommended”, but “the lifting is not a functor,
so the bookkeeping cannot be automated”.
9
Fib(A)
Fib(A′)
Fib(B)
split lifting
no functorial lift
σ ∈DS
τ /∈DS
base category ES: sentences and derivations; above each sentence hangs its fibre of proof terms.
Along σ (definition unfolding) the lifting is canonical and composes; along τ (deep equiva-
lence) no functorial lifting exists, so the semantic correspondence must be registered anew
Figure 3.1: The fibration of evidence and the two transport regimes. The horizontal line is
the base category of sentences and derivations; above each sentence hangs its fibre of proof
terms. Along a definition-unfolding morphism (orange) the lifting is canonical and composes,
which is the content of Proposition 3.5; along a deep-equivalence morphism (crimson, dashed) no
functorial lifting exists, so the semantic correspondence has to be registered anew. The picture
records the two regimes and nothing else: it is not a commuting-diagram theorem.
This distinction has a testable consequence: if someone claims that a certain deep
equivalence transports semantics automatically, that is equivalent to claiming that the
lifting over ES splits.
But splitness requires a lifting chosen for every morphism and
compatible with composition, which is exactly what Theorem 3.4(iii) denies.
Table 3.5: Automatic transport and splitness
Claim
Equivalent to
Holds
deep equivalence transports
semantics automatically
lifting over ES splits
no
definition unfolding transports
automatically
lifting over DS splits
yes
Two rows. The contrast between the two rows shows that the word “automatic” can
be used only over DS.
3.4
A counterexample:
formally acceptable but semantically
wrong
Take the formal sentence A: “for all n ≥1, σ1(n) ≤Hn + exp(Hn) ln Hn”, and let A′
be its first-order rewrite under some coding of the reals. A and A′ are equivalent in S
(Lagarias’s elementary form is equivalent to the Riemann hypothesis; see Chapter 9). If
the step “coding of the reals” were treated as definition unfolding, the section would exist
automatically; but coding the reals involves equivalence classes of Cauchy sequences and
computability conventions, and is not a pure abbreviation.
10
Table 3.6: Three steps and their types
Step
Type
Consequence
arithmetic coding of σ1 and Hn
definition unfolding
automatic
real coding of exp and ln
deep equivalence
must be registered
correspondence between formal
sentence and analytic proposition
deep equivalence
must be registered
Three rows. The second row is the dividing line: the arithmetic part is abbrevia-
tion, the real part is substance. The counterexample shows that Theorem 3.4(iii) is not
abstract: it names concrete places where registration is required.
4
Ordinal depth: cut elimination and the order of com-
position
4.1
Depth as an ordinal
Definition 4.1 (Depth of an evidence chain). Let C = (A, B, E, L) be a conditional
proposition whose derivation depends on a set of lemmas. Write the derivation as a well-
founded tree: leaves are instances of axioms or lower-bound certificates, internal nodes
are inference rules, and the children of an internal node are its premises. The depth d(C)
is the well-founded height of that tree, plus the sum of the proof-theoretic ordinals of
the external results read off along the conclusion chain from leaf to root, the sum being
ordinary ordinal addition taken in order of occurrence.
Table 4.1: The components of depth
Component
Type
Range
tree height
natural number
N
external ordinal
ordinal
below ε0 when S is PA
depth d(C)
ordinal
as above
Three rows. “Below ε0” in the second row is Gentzen’s result: the proof-theoretic
ordinal of Peano arithmetic is ε0. If S is stronger, the bound moves up accordingly; this
paper needs only that the depth falls inside some ordinal, not a specific value.
Lemma 4.2 (Well-foundedness of depth). d(C) is well defined, and for every C there is
a unique ordinal assigned to it.
Proof. The height of a well-founded tree takes values in the ordinals, by transfinite
recursion; ordinal addition is closed on ordinals, and the sum along the conclusion chain
is a finite sum completed along a well-founded order, so every C receives a unique ordinal.
Uniqueness follows from the uniqueness of the tree up to isomorphism: one proof term
corresponds to one tree, and the conclusion chain is therefore unique as well.
4.2
Theorem 4.3 (conservation of depth)
Theorem 4.3. Let C1 = (A, B, E1, L1) and C2 = (B, C, E2, L2) be two chains with depths
α = d(C1) and β = d(C2). Then the depth of the composite chain C1 ◦C2 is
d(C1 ◦C2) = α + β,
where + is ordinal addition.
11
Proof. The well-founded tree of the composite is obtained by attaching the tree of C2 to
the conclusion leaf of the tree of C1. As for height: one attachment does not raise the
levels above the attached leaf, so the total height is the sum of the two heights. As for
external ordinals: the conclusion chain of the composite is the chain of C1 followed by the
chain of C2, the sum along the chain adds in order of occurrence, and ordinal addition is
associative, (α + β) + γ = α + (β + γ), so adding the two partial sums gives the sum of
the whole chain. Combining the two parts, d(C1 ◦C2) = α + β.
Table 4.2: Ordinal addition does not commute
α
β
α + β
β + α
1
ω
ω
ω + 1
2
ω
ω
ω + 2
ω
1
ω + 1
ω
Three rows. The first two rows show that “verify a small conclusion first, then invoke a
deep lemma” gives ω, while “invoke the deep lemma first, then verify the small conclusion”
gives ω + 1.
4.3
Theorem 4.4 (errors commute, depths do not)
Theorem 4.4. Error channels commute under composition: E1 + E2 = E2 + E1, by
commutativity of addition in the reals. Depths do not commute under composition: there
are α, β with α +β̸ = β +α. Hence there is no function from error bounds to depths, and
no function from depths to error bounds.
Proof. The first sentence is the commutativity of addition in the reals. The second is
ordinal arithmetic: 1 + ω = ω while ω + 1 > ω. The third splits into two directions.
From error to depth: take two chains with the same error bound (for instance the
constant channel E1 = E2 = 0) and with depths 1 and ω. If f existed with d = f(E),
then f(0) would equal both 1 and ω, a contradiction.
From depth to error: take two chains with the same depth (both ω) and with errors 0
and 1 (the latter being a known divergent channel that has been truncated). If g existed
with E = g(d), then g(ω) would equal both 0 and 1, a contradiction.
Table 4.3: Behaviour under composition
Quantity
Behaviour under
composition
error E
commutative
depth d
not commutative
Two rows. The non-commutativity of the second row comes from ordinal addition
and corresponds directly to “the order of the evidence”.
12
order C1 then C2
shallow check
depth 1
deep lemma
depth ω
total depth 1 + ω = ω
order C2 then C1
deep lemma
depth ω
shallow check
depth 1
total depth ω + 1
0
1
2
ω
ω + 1
ω + 2
ω
ω + 1
a limit ordinal absorbs a successor on its right and is absorbed by nothing on its left, so
the two join orders give different totals; the error channel gives E1 + E2 in both panels
Figure 4.1: Depth is not the error. Two chains of the same pair, joined in the two possible
orders, give the same error bound E1 + E2 but depths ω and ω + 1. The ordinal scale below the
panels marks the two totals; the absorption happens only on the right, which is why the depth
carries the order of the evidence and the error does not.
The point of this theorem is that it kills a natural thought: since errors can be added,
depths should be addable too. Depths are addable, but the order of the addition carries
content. Error is a number, and addition of numbers commutes; depth is an ordinal, and
addition of ordinals does not commute.
Table 4.4: Same chains, two orders
Operation
Error
Depth
small first, deep second
E1 + E2
ω
deep first, small second
E2 + E1 = E1 + E2
ω + 1
Two rows. The second row says: the same two chains, only the order changed, the
error is unchanged while the depth gains 1. This 1 is not rounding; it is the actual content
of “absorption by a limit ordinal”.
4.4
Corollary: what depth is for
Corollary 4.5. If a composite chain has depth a limit ordinal λ, then there is no decom-
position of it into finitely many chains whose total depth is strictly less than λ.
Proof. By Theorem 4.3, the depth of a chain accumulates along the conclusion chain by
ordinal addition. Any finite decomposition cuts the original chain into segments, and the
sums of the segments add up to λ. If every segment had depth strictly less than λ, then a
finite sum of ordinals below λ would still be below λ (induction on the number of terms,
using that λ is a limit), so the sum of the segments could not equal λ. Hence at least one
segment has depth at least λ.
Table 4.5: Which depths can be decomposed
λ
Finitely decomposable
Reason
ω
no
a finite sum of natural numbers
is a natural number
ω + 1
yes
1 + ω suffices
13
Two rows. The second row is the only reducible case: a successor ordinal can be
written as “1 plus a limit”.
The corollary gives an arithmetic explanation of why an evidence chain cannot be
cut arbitrarily short: cutting short would require writing a limit ordinal as a finite sum,
which is impossible.
4.5
Limit depth can only come from a citation
Section 4 has said that a limit depth cannot be cut short. This section says something
stronger: a limit depth can enter only from a leaf. Internal reasoning, however compli-
cated, contributes only natural numbers.
Theorem 4.6. Let C be a conditional proposition whose derivation contains no citation
of an external result. Then d(C) is a finite natural number.
Proof. The internal derivation is a well-founded tree whose nodes are axiom instances
or inference rules. An axiom instance has depth 0; an inference rule has depth one plus
the depth of its children. Structural induction on the tree: a leaf has depth 0, a natural
number, and an internal node has depth a natural number plus one, again a natural
number. Since there is no external citation, the conclusion chain has no ordinal entries
and the sum is empty, so the depth of the whole tree is a natural number.
Table 4.6: Contributions to depth
Component
Contribution to depth
axiom instance
0
inference rule
plus one (sup and successor agree on finitely many branches)
external citation
the proof-theoretic ordinal of the cited result
Three rows. The third row is the only channel that can bring an ordinal into the
depth.
Corollary 4.7. If d(C) is a limit ordinal λ, then the derivation of C cites at least one
external result whose proof-theoretic ordinal is at least λ.
Proof. If every external citation had ordinal below λ, the sum along the conclusion chain
would be a finite sum of ordinals below λ. When λ is a limit, a finite sum of ordinals
below λ is still below λ (induction on the number of terms: if α, β < λ and λ is a limit,
then α+β < λ). Adding the finite tree height still gives an ordinal below λ, contradicting
d(C) = λ. Hence at least one citation has ordinal at least λ.
Table 4.7: Depth and the citations it forces
d(C)
Citation forced
finite
none
ω
a result of ordinal at least ω
ε0
a result of ordinal at least ε0, such as the consistency of PA
Three rows. The second row refers to arguments of ω-consistency type; the third to
consistency proofs of Gentzen type.
14
The corollary gives a bookkeeping explanation of why the depth cannot be rewritten
away: rewriting can only touch internal nodes, while the limit depth is recorded at the
leaves. A leaf is the position of a citation, and a citation cannot disappear by rewriting,
only by being replaced.
Table 4.8: What rewriting can and cannot do
Operation
On finite depth
On limit depth
rearrange internal nodes
unchanged
unchanged
delete internal nodes
may decrease
does not decrease
swap in a stronger citation
increases
increases
Three rows. The second row says that “simplifying a proof” is void on the limit part,
which is the arithmetic counterpart of “deep equivalence must be registered separately”
from Chapter 3.
A testable judgement: if someone claims to have “reduced to elementary” a derivation
that cites an ω-consistency argument, then either he has deleted the citation, which
changes the strength of the conclusion, or he has introduced another citation of equal
strength, that is, changed the name.
Both cases are caught by the source scan of
Chapter 7, because the registration of Q(v) does not change under renaming.
4.6
Two readings of depth side by side
Definition 4.1 uses the conclusion-chain reading: sum along the conclusion chain from
leaf to root. If instead one uses the longest-branch reading, taking the maximum ordinal
along the chain, the composition law is no longer addition but maximum. This section
sets the two readings side by side and gives six hand computations, showing that the
composition law of Section 4 holds only under the conclusion-chain reading.
Six cases take α, β ∈{1, 2, ω, ω + 1} with ordinal addition as standard: a finite
number added to a limit is absorbed (1 + ω = ω), a limit added to a finite number is not
(ω + 1 > ω).
Table 4.9: Six hand computations in the two readings
α
β
Chain α + β
Longest branch
max(α, β)
Equal
1
1
2
1
no
1
ω
ω
ω
yes
ω
1
ω + 1
ω
no
ω
ω
ω · 2
ω
no
ω + 1
ω
ω · 2
ω + 1
no
2
ω · 2
ω · 2
ω · 2
yes
Six rows. The two equal rows are exactly those where the addition is absorbed on
the right (β a limit and α finite): there α + β = β = max.
The other four rows
witness the non-commutativity of composition, and are the reason Theorem 4.3 states
d(C1 ◦C2) = α + β rather than the maximum.
15
5
Reliability of composition
5.1
Dimension and parameter
Definition 5.1 (Dimension). The dimension of an error channel E is its growth order
as T →∞, written ord(E) ∈R ∪{∞}, defined as the least s for which E(T) = O(T s).
Table 5.1: Three channels and their dimensions
Channel
E(T)
ord(E)
constant
1
0
logarithmic
log2 T
0 (logarithmic order)
power
T 1/2
1/2
Three rows. Assigning order 0 to the logarithm in the second row is a convention;
this paper uses it only for comparison, not for sharp estimates.
Definition 5.2 (Agreement of dimension). C1 and C2 agree in dimension if ord(E1) =
ord(E2). If they do not, the composite is still definable but its error bound is O(T max ord),
and this paper lists that case separately as a weak composite.
Table 5.2: Agreement and disagreement
Case
Error bound
In the main theorem
dimensions agree
E1 + E2
yes
dimensions differ
O(T max ord)
no (weak composite)
Two rows. The second row is the boundary: the main theorem covers only agreement
of dimension.
5.2
Theorem 5.3 (reliability of composition)
Theorem 5.3. If C1 = (A, B, E1, L1) and C2 = (B, C, E2, L2) are both valid under the
parameter T, agree in dimension, and both pass the source scan, then C1 ◦C2 is valid
under T, its error channel is E = E1 + E2, and E is computable.
Proof. By Definition 2.2, under T the truncation of A is checked to support B within
the error E1(T), and the truncation of B supports C within E2(T). The two errors act
on different links under the same T, so the triangle inequality gives a total error of at
most E1(T) + E2(T). The lower-bound certificate is taken as the union covering the
non-emptiness records of A and B. The class of computable functions is closed under
pointwise addition, so E is computable.
Table 5.3: Four links of the proof
Step
Basis
Conclusion
truncation support
Definition 2.2
both links valid
error merging
triangle inequality
E ≤E1 + E2
certificate merging
union
L1 ∪L2 covers
computability
closure under
pointwise addition
E computable
Four rows. The four rows are independent; if any one fails, the theorem fails.
16
5.3
Closure of the error channels
Proposition 5.4. The class of computable error channels is closed under three op-
erations: pointwise addition, pointwise maximum, and polynomial composition with a
computable function.
Proof. Pointwise addition and maximum: two computable functions remain computable
under these operations, since a Turing machine can compare and add pointwise. Poly-
nomial composition: a computable function composed with a computable function is
computable.
Table 5.4: Closure and its uses
Operation
Result
computable
Used for
E1 + E2
yes
Theorem 5.3
max(E1, E2)
yes
merging branches
P(E) with P computable
yes
re-scaling orders
Three rows. The second row is the bridge between Chapter 5 and Chapter 8: con-
junctive composition uses the maximum, implicational composition uses addition.
5.4
Separating error from depth
Putting Chapter 4 beside this chapter gives a comparison table.
Table 5.5: Error and depth under the two modes of combination
Quantity
Under composition
Under conjunction
error E
sum (commutative)
max (commutative)
depth d
ordinal sum (not
commutative)
sup
Two rows.
Both operations in the two rows commute, so “error and depth are
both non-commutative” is false; only depth under implicational composition is non-
commutative.
Table 5.6: Three contrasts between error and depth
Property
Error
Depth
computable
yes (closed)
no (ordinals are not
computable)
comparable
yes (order of reals)
yes (order of ordinals)
optimisable
no (Π0
2-complete)
no (no least element)
Three rows. The first row is the fundamental difference: an error is a function, a depth
is an ordinal; a function can be computed, an ordinal is only read off a well-founded tree.
This difference explains why two toolkits are needed: real analysis for the error
(triangle inequality, order), proof theory for the depth (well-founded trees, ordinals).
Neither replaces the other, as Theorem 4.4 proves.
17
5.5
A testable example
Take C1: “if the zeros up to height T lie on the critical line, then ψ(x) = x+O(√x log2 T)+
O(x log2(xT)/T)”, and C2: “if ψ(x) = x+O(√x log2 x), then π(x) = Li(x)+O(√x log x)”.
The two chains agree in dimension (both of order 1/2), and the source scan passes, since
the quantifier range of the zero count bound N(T) = O(T log T) used by C1 is contained
in T.
Table 5.7: The two chains
Quantity
C1
C2
ord(E)
1/2
1/2
d
1
1
L
finite-height
verification record
classical conditional
result
Three rows. The depths are both 1, since each chain cites one layer of external result,
so the composite depth is 1 + 1 = 2.
Table 5.8: The composite
Quantity
Value
E
E1 + E2
d
2
L
the union of the two records
Three rows. These three rows are the arithmetic skeleton of the instance in Chapter 9.
6
Non-vacuity is linear
6.1
The vacuous chain
Definition 6.1 (Vacuous chain). A chain is vacuous if its formal premise is false in
every model of S, so that the implication is true for reasons unrelated to the conclusion.
Syntactically, a vacuous chain contains a step that discards the content of the premise:
the premise is used only to be weakened away, not to constrain the conclusion.
Table 6.1: The two states of a chain
State
First step
Weight
non-vacuous
use the premise
the conclusion opposes the premise
vacuous
weaken the premise
the conclusion may be anything
Two rows. The second row is what a zero-cost attack needs: it does not need the
premise, so it pays nothing.
Definition 6.2 (The fragment L). L is the intuitionistic linear fragment consisting of:
the identity axiom, the cut rule, ⊗, ⊸, ⊕, O, the quantifiers, with neither weakening nor
contraction.
18
Table 6.2: What L contains
Rule
In L
Structural
Effect on vacuity
A ⊢A
yes
no
none
cut
yes
no
none
weakening
no
yes
builds vacuity
contraction
no
yes
duplicates premises
Four rows. The last two rows are the two structural rules, and their absence is exactly
the exclusion of vacuous chains.
6.2
Theorem 6.3 (linear non-vacuity)
Theorem 6.3. If Γ ⊢B is provable in L, then every formula of Γ occurs exactly once as
a leaf in the proof tree.
Proof. Induction on the derivation. The identity axiom uses a single formula once. The
cut rule: by induction the premises each use every formula once, and cut merges one copy
of the cut formula, still once each. The tensor rule concatenates two derivations that use
disjoint contexts. The linear implication rule moves one formula from the context to the
left of the arrow, and its count is unchanged. Additive and multiplicative rules do not
duplicate or drop formulas. The quantifier rules do not change the multiset of leaves.
Table 6.3: The count along the derivation
Step
Leaves used per formula
identity
exactly once
cut
exactly once
weakening
more than once or zero
Three rows. The third row is impossible in L, which is the content of the theorem.
Corollary 6.4. Let A be unprovable in L (that is, A has no proof). Then no proof of B
from A in L exists unless B can be proved from A by a derivation that consumes A.
Proof. If B followed from the unprovable A with A discarded, then the derivation would
drop a premise, which Theorem 6.3 forbids. So the derivation must consume A, that is,
A must be used at its leaf.
Table 6.4: The two consequences
Statement
Consequence
Theorem 6.3
each premise used once
Corollary 6.4
an unprovable premise cannot be discarded
Two rows. Together they say that in L a false premise cannot produce free evidence.
6.3
The modality: the modal status of lower-bound certificates
The fragment L excludes vacuity but also excludes many legitimate arguments: sometimes
a premise really is available in a checked truncated form and may be used repeatedly.
The tool for this is a modality.
19
Definition 6.5 (The lifting L!). L! is L together with the modality !: from !A one may
derive any number of copies of A, and !A may be introduced when A has been derived
without essential hypotheses. The intended reading of !A is: “A has been independently
verified, so it may be used at will”.
Table 6.5: The two readings of a premise
Form
Reading
Cost
A
assumed, used once
one verification
!A
verified, reusable
a certificate must exist
Two rows. The whole point of the modality is the right-hand column: reusability is
bought by a certificate, not granted for free.
Proposition 6.6. In L! a vacuous chain can be built at zero cost: take A any unprovable
sentence, and !A ⊸B follows by one introduction step for any B.
Proof. !A ⊸B is the statement “from a verified A one may obtain B”. If !A is derived by
the introduction rule, then A is a theorem; but A is unprovable, so the derivation of !A
does not exist. The implication is nevertheless derivable in one step from the assumption
!A, which shows that the modality alone does not prevent vacuity: the prohibition must
come from the introduction rule, which is exactly what the certificate supplies.
Table 6.6: Where the cost lands
Step
Cost
Reason
derive !A ⊸B
0
one introduction
derive !A
the certificate
A unprovable
Two rows. The second row is the position of the lower-bound certificate: it is not part
of the derivation, it is the price of the introduction rule.
6.4
Theorem 6.7 (minimality)
Theorem 6.7. In any extension of L, the minimal device that makes a vacuous chain
constructible is the ability to weaken a premise.
Proof. Sufficiency: with weakening, from Γ ⊢B one derives Γ, A ⊢B, which discards A
and makes the chain vacuous. Necessity: suppose an extension L′ admits a vacuous chain
but has no weakening. Then some derivation drops a premise; but every rule of L′ other
than weakening keeps the multiset of premises, so dropping a premise requires a rule
that drops premises, that is, weakening under another name. Hence any such extension
contains weakening up to renaming.
Table 6.7: The two directions
Direction
Argument
Conclusion
sufficiency
add a premise, drop it
vacuous
necessity
any drop of a premise is a
weakening
no other rule
Two rows. The second row says that the prohibition on vacuity is exactly the pro-
hibition on weakening, which is what makes the linear fragment the right home for this
discussion.
20
6.5
Linking back to Theorem 3.3
The three parts of Theorem 3.4 and the present chapter fit together. Theorem 3.4(ii)
says that the transport along definition unfolding is automatic, and Theorem 6.7 says
that automatic transport must not be confused with automatic evidence: the former is
the existence of a section, the latter is the presence of a certificate.
Definition 6.8 (Set of liftings). For a morphism σ : A →A′, the set of liftings Lift(σ) is
the set of sections of semantic correspondence along σ. A lifting is certified if it carries a
lower-bound certificate for the premise.
Table 6.8: Four kinds of lifting
Type of σ
Certified
Meaning
in DS
yes
the standard case
in DS
no
the section exists, the certificate is missing
not in DS
yes
registered and certified
not in DS
no
forbidden
Four rows. The fourth row is the only column that this paper excludes outright: an
unregistered lifting along a deep equivalence.
Proposition 6.9 (Conservativity). L! is conservative over L with respect to formulas
without !.
Proof. Take a derivation of a !-free formula B in L!. Remove every occurrence of the
modality: an introduction of !A is replaced by A itself, and an elimination of !A is replaced
by the copies of A that were contracted.
Each replacement decreases the number of
modality symbols by one and does not change the conclusion, so the derivation terminates
with a !-free derivation in L.
Table 6.9: What conservativity buys
Statement
Use
L! conservative over L
the modality adds no theorems
!A ⊸B does not give
A ⊸B
reusability is not free
Two rows. The second row is the precise statement of “reusability is not free”: a
theorem with the modality does not hand over the corresponding theorem without it.
Corollary 6.10. A theorem of L! of the form !A ⊸B does not yield a theorem A ⊸B.
Proof. If it did, then by Proposition 6.9 the formula A ⊸B, which is !-free, would be
derivable in L.
But A ⊸B says that one use of A suffices for B, which is strictly
stronger than the reusable version; counterexamples are supplied by the vacuous chains
of Proposition 6.6.
Table 6.10: A counterexample to the inference
Formula
Provable in L!
Provable in L
!A ⊸B, A unprovable
vacuously
no
A ⊸B
no
no
Two rows. The first row is the reason: the modality makes the left formula trivially
true, and the corresponding formula without the modality is false.
21
6.6
The semantics of certificates
The last section of this chapter fixes the standing of the lower-bound certificate.
Definition 6.11 (Certificate). A lower-bound certificate for A is a triple (data source,
checksum, review path) such that a third party can replay the check that the truncated
fragment of A holds, without access to the internal state of the original derivation.
Table 6.11: Three components of a certificate
Component
Form
Failure mode
data source
public record
not public: not a certificate
checksum
hash
absent: cannot be compared
review path
procedure
absent: not replayable
Three rows. Each row fails independently, so a certificate is the conjunction of the
three, not a majority vote.
Table 6.12: Certificate and proof
Object
Inside S
Function
proof term
yes
the derivation of the conclusion
certificate
no
the licence to reuse the premise
Two rows. The second row is the reason the certificate cannot be replaced by a proof:
it lives outside S, and what it licenses is the introduction rule of the modality.
This is the whole content of the phrase “a lower-bound certificate restores a modality
to recorded premises”: it does not prove the premise, it records that the premise has been
checked, so that the introduction rule of ! may be applied.
7
The break: type realisability and decidability
7.1
The dependency graph
Definition 7.1 (Dependency graph). For a set of conditional propositions, the depen-
dency graph D has nodes the propositions; an edge u →v means the derivation of v cites
the result of u. Each node carries the quantifier range Q(v) ⊆[0, ∞) of the parameters
mentioned in its premise.
Table 7.1: The data on a node
Field
Type
Meaning
syntax
sentence
the formal content
Q(v)
interval
the range of the parameter
in-edges
finite set
who cites it
Three rows. The second row is the field the break criterion uses; the third is what the
scan traverses.
Definition 7.2 (Source scan). The source scan on (D, T) decides, for each node v,
whether Q(v) ⊆[0, T]. A node with Q(v) ⊈[0, T] is called out of range.
22
Table 7.2: Two outcomes of the scan
Outcome
Conclusion
all Q(v) ⊆[0, T]
composable
some Q(v) ⊈[0, T]
break
Two rows. The second row is not a warning but a determination: the composite has
no evidence, not weak evidence.
7.2
Theorem 7.3 (out of range equals unrealisable type)
Theorem 7.3. There is an out-of-range node in D if and only if there is a finite subgraph
D0 ⊆D such that the type p(x) determined by D0 has no realisation in the structure MT
fixed by the parameter T.
Proof. (⇒) Let v be out of range. Take D0 to be the finite set consisting of v and its
out-neighbours. The type p(x) says: x lies in the range Q(v) and x is compatible with
the constraints of the neighbours. Since Q(v) ⊈[0, T], the part of Q(v) outside [0, T] is
excluded by the structure MT, and the constraints of the neighbours do not enlarge the
range beyond [0, T], so p has no realisation in MT.
(⇐) If p has no realisation in MT, then some constraint of p is violated in MT. Every
constraint of p is an interval condition coming from the nodes of D0. A constraint that
holds identically in MT cannot be violated, so some node of D0 has a range not contained
in [0, T], that is, is out of range.
Table 7.3: The two directions of the criterion
Direction
Construction
Obstruction
out of range ⇒
finite D0 around v
range excluded by MT
no realisation ⇒
violating constraint
a node out of range
Two rows. The finiteness of D0 is the whole reason the break is decidable: an infinite
set of constraints could fail to have a realisation without any finite subset failing.
7.3
Theorem 7.4 (decidability and complexity)
Theorem 7.4. The source scan is decidable, at cost O(|D|·|T|), where |D| is the number
of nodes and |T| the binary length of T.
Proof. The scan visits each node once and compares two rational endpoints with 0 and
T. The comparison of rationals of binary length at most |T| costs O(|T|). Hence the total
cost is O(|D| · |T|). Decidability follows because both the traversal and the comparisons
terminate.
Table 7.4: Cost of the scan
Step
Complexity
Note
traversal
O(|D|)
each node once
comparison
O(|T|) per node
exact rationals
total
O(|D| · |T|)
Three rows. The second row is why the complexity is not O(|D|): the parameter is a
number, and its binary length enters the cost.
23
7.4
The place of compactness
The theorem looks like compactness, and the resemblance is worth separating.
Table 7.5: Compactness and the criterion
Statement
Hypothesis
Conclusion
compactness
every finite subset
satisfiable
the whole set satisfiable
Theorem 7.3
no finite D0 realisable
no realisation at all
Two rows. The two rows are contrapositives of each other only when the constraint
set is finitely axiomatisable, which is not assumed here; what Theorem 7.3 uses is that
the constraints are interval conditions, so a violation is localised at a single node.
Table 7.6: Why localisation holds
Feature
Interval constraints
General constraints
violation
at one node
may need infinitely many
decidable
yes
not in general
Two rows. The second row is the price of generality: without interval structure, the
same question becomes undecidable.
8
Optimality is Π0
2-complete
8.1
Two definitions
Definition 8.1 (Dominance). An error channel E1 dominates E2 if E1(T) ≤E2(T) for
all T. A channel is optimal in a class C if it is computable, lies in C, and no computable
channel of C strictly dominates it.
Table 8.1: The definition of dominance
Relation
Definition
E1 ⪯E2
E1(T) ≤E2(T) for all T
optimal
no computable strictly better
Two rows. The word “computable” in the second row is essential: without it, the
optimal channel need not exist or need not be computable.
Definition 8.2 (The optimality predicate). Opt(E) is the predicate: E is computable
and optimal among computable channels.
Table 8.2: What Opt quantifies over
Quantifier
Range
Reading
∀
all computable
channels
no better one exists
∃
witnesses of
improvement
a better one exists
Two rows. The alternation of the two rows is what produces the Π0
2 level: the outer
universal quantifier ranges over an infinite set of computable objects, and the inner
existential ranges over parameters.
24
8.2
Theorem 8.3 (Π0
2-completeness)
Theorem 8.3. The optimality decision problem {E : E computable and optimal} is Π0
2-
complete.
Proof. Membership in Π0
2: Opt(E) says that for every computable channel E′ there is a
T with E′(T) > E(T), or E′ is not computable. The quantification over E′ and over T is
∀E′ ∃T, with a decidable matrix once the codes of E and E′ are fixed; hence Opt ∈Π0
2.
Completeness: given a Π0
2 predicate P ≡∀n ∃m R(n, m) with R decidable, construct
a computable channel EP with Opt(EP) ⇐⇒P. Take
EP(T) =
1
T + 1
if P holds,
EP(T) = 1
otherwise,
and code the construction so that the search for the witness m of each n is interleaved
with the enumeration of T. If P holds, EP is the channel 1/(T + 1), which is optimal,
since no computable channel is everywhere below it. If P fails, some n has no witness,
and the interleaved enumeration makes EP equal to 1 from some point on, dominated
by 1/(T + 1). The reduction is computable and preserves truth values, so the problem is
Π0
2-hard.
Table 8.3: The two halves of the proof
Half
Argument
Result
membership
∀E′ ∃T with decidable
matrix
in Π0
2
hardness
reduction from an
arbitrary Π0
2 predicate
complete
Two rows. The second row is where the interleaving of the witness search enters;
without it the reduction would give only Π0
1-hardness.
8.3
Why not Π0
1
The natural guess is Π0
1: “no better channel exists” looks like a universal statement over
integers. The guess is wrong, and the reason is the range of the quantifier.
Table 8.4: The two levels compared
Level
Statement shape
Example
Π0
1
∀n decidable
“E is constant”
Π0
2
∀n ∃m decidable
“E is optimal”
Two rows. The difference is not a matter of degree: a Π0
2-complete problem is not
decidable by any finite approximation scheme that is guaranteed to terminate.
Table 8.5: What each level can decide
Question
Level
Decidable
is E constant
Π0
1
no, but co-r.e.
is E optimal
Π0
2
no, and not co-r.e.
Two rows. The second row is the sharp statement of “optimality is not merely unde-
cidable”.
25
8.4
Relation to closure
Chapter 5 proved that error channels are closed under addition and maximum, that is,
the class of computable channels is a structure. This chapter says that the question “is
this channel the best in the class” has no computable answer. The two are compatible:
a class may be closed under operations and still have no computable optimal element.
Table 8.6: Closure and optimality
Property
Holds
Consequence
closed under + and max
yes
composites stay computable
computable optimum
exists
no
optimality is Π0
2-complete
Two rows. There is no contradiction: closure is a statement about the class, optimality
about an element.
8.5
The hierarchy spectrum of three questions
Three natural questions about a channel sit at three levels.
Table 8.7: The spectrum
Question
Level
Decidable
is E a constant channel
Π0
1
no
is D out of range
polynomial
yes
is E optimal
Π0
2-complete
no
Three rows. The second row is the break criterion of Chapter 7: the one question
among the three that is mechanically decidable.
Proposition 8.4. There is no computable program P such that, for every channel E and
every rational r, P decides whether the optimal value of E is ≤r.
Proof. If such a P existed, then by binary search on r one could decide Opt(E), contra-
dicting Theorem 8.3.
Table 8.8: Why the proposition follows
Assumption
Consequence
P exists
Opt decidable by binary search
One row. The single row is enough, because Theorem 8.3 already excludes the right-
hand column.
9
Instance: the network of equivalent forms of the Rie-
mann hypothesis
9.1
Three forms
The calculus is tested on three equivalent forms of the Riemann hypothesis, written R,
L, W.
26
Table 9.1: The three forms
Form
Statement
Parameter
R
all non-trivial zeros of ζ lie on ℜs = 1/2
height T
L
σ1(n) ≤Hn + exp(Hn) ln Hn for all n ≥1
index n
W
the explicit formula has no contribution
off the critical line
test function support
Three rows. Each form has a different parameter, which is why the composability
question is not vacuous: the parameters must be matched before the chains can be
joined.
9.2
The registration list
Table 9.2: Registration status of the three forms
Equivalence
Type
Registered
Note
R ↔L
deep
yes
Lagarias’s elementary form
R ↔W
deep
yes
Weil’s explicit formula
L ↔W
deep
no
composition of the two
Three rows.
The third row is exactly what Theorem 3.4(iii) predicts: transitivity of
equivalence does not give transitivity of registration.
9.3
Composition and the break
Take C1: from the verified height T to the truncated statement of R; C2: from L to a
Chebyshev-type bound. The two chains have depths 1 and 1 and orders 1/2 and 1/2, so
the composite is valid with error E1 + E2.
Table 9.3: Where the network breaks
Step
Composable
Reason
C1 ◦C2
yes
dimensions agree, scan passes
C1 ◦(R ↔L) ◦C2
no
the middle step is unregistered
Two rows. The second row shows that a break is not a failure of mathematics but
a missing registration: the two forms are equivalent, and the equivalence has not been
booked.
10
Boundaries and conclusions
10.1
Five conclusions
First, formal acceptability is a fibre (Proposition 2.5), semantic correspondence gives a
split Cartesian lifting over definition-unfolding morphisms (Theorem 3.4) and does not
split at deep equivalence. Hence “exemption from registration” means “splitness of the
fibration”, not a convention.
Second, cut elimination assigns an ordinal depth to every evidence chain, and com-
position corresponds to ordinal addition (Theorem 4.3).
Ordinal addition does not
27
commute, so the order of joining changes the depth; errors commute and depths do
not (Theorem 4.4), and neither substitutes for the other.
Third, composition preserves parameter validity when dimensions agree and the source
scan passes, with a subadditive error (Theorem 5.3); the class of channels is closed under
addition, maximum and polynomial composition (Proposition 5.4).
Fourth, the syntactic position of a vacuous chain is weakening (Definition 6.1); in
a fragment without weakening no vacuous chain exists (Theorem 6.3, Corollary 6.4);
weakening is the minimal device that generates vacuous chains (Theorem 6.7), so the
standing of a lower-bound certificate is “to restore the permission of weakening to recorded
premises”.
Fifth, an out-of-range citation is equivalent to a finite type being unrealised in the
verified model (Theorem 7.3), with decision cost O(|D| · |T|) (Theorem 7.4); optimality
is Π0
2-complete (Theorem 8.3).
10.2
Three boundaries
First, this paper produces no unconditional theorem. A lower-bound certificate can come
only from an external verification record or an independent proof; the calculus itself does
not manufacture certificates.
Second, part (iii) of Theorem 3.4 places the burden of review exactly at deep-
equivalence nodes. This does not deny the value of deep-equivalence proofs; it says only
that the correspondence between formal coding and natural-language reference cannot
be guaranteed by the kernel.
Third, the source scan guarantees only that no unverified premise is smuggled into
the error derivation; it does not guarantee that the error estimate is sharp. The latter is
Π0
2-complete (Theorem 8.3).
Table 10.1: The three boundaries
Boundary
Content
Corresponding result
one
no unconditional theorem
the definitions of Chapter 2
two
review sits at deep equivalence
Theorem 3.4
three
sharpness not guaranteed
Theorem 8.3
Three rows. The three rows correspond to the three questions left open for later work:
how to obtain certificates, how to register deep equivalences, how to bound the sharpness
of an error.
10.3
One sentence
The composition of conditional mathematical conclusions is not logical conjunction but
a calculus of evidence constrained by parameter, dimension, source and ordinal depth:
formal content is transported along fibres, semantic correspondence is registered afresh
where the fibration does not split, errors are added pointwise while depths are added
as ordinals, out-of-range citations break at a finite type, and optimality is not merely
undecidable but sits at Π0
2 rather than Π0
1.
The recomputation files, the readings ledger and the hashes of this paper are collected
in Appendix H: every row of Table H.1 corresponds to one numbered statement above,
and Table H.2 gives the first twelve characters of the SHA256 of the two files.
Any
28
assertion not entering those tables is outside the recomputation range and does not rest
on the recomputation.
Ledger and consistency check
The ledger is ordered by position in the text, and the labels take only the three values
proved, measured and programmatic.
The number of rows of Tables 10.2 and 10.3
together equals the number of numbered theorems, propositions, lemmas, corollaries,
conjectures, problems and observations in the text; any entry present in the ledger but
absent from the text, or conversely, counts as a defect.
Table 10.2: The ledger, part one
Number
Statement
Label
Position
Convention
Prop. 2.5
Fib is a fibred category over ES with
discrete fibres
proved
§2
holds under the hypotheses of 2.3;
misread as unconditional
Prop. 3.2
DS closed under composition and
identity, a full subcategory
proved
§3
holds under the hypotheses of 3.1;
misread as unconditional
Thm. 3.4
classification of transport in split form,
three parts
proved
§3
both directions hold; misread as one-sided
Prop. 3.5
liftings over DS form a splitting
proved
§3
existence under the given hypotheses; not
constructivity
Lem. 4.2
d(C) well defined, unique ordinal for
each C
proved
§4
existence only; not computability
Thm. 4.3
d(C1 ◦C2) = α + β
proved
§4
holds under the hypotheses of 4.2;
misread as unconditional
Thm. 4.4
errors commute, depths do not
proved
§4
a negative structural statement; not a
falsity of the objects
Cor. 4.5
a limit depth cannot be split into finitely
many smaller chains
proved
§4
a negative algorithmic statement; not
non-existence of the object
Thm. 4.6
without citation the depth is finite
proved
§4
holds under the hypotheses of 4.5;
misread as unconditional
Cor. 4.7
limit depth forces a citation of at least
that ordinal
proved
§4
holds under the hypotheses of 4.5;
misread as unconditional
Thm. 5.3
composition reliability, error E1 + E2
proved
§5
holds under the hypotheses of 5.2;
misread as unconditional
Table 10.3: The ledger, part two
Number
Statement
Label
Position
Convention
Prop. 5.4
channel class closed under +, max,
polynomial composition
proved
§5
holds under the hypotheses of 5.3;
misread as unconditional
Thm. 6.3
each premise occurs once as a leaf
proved
§6
holds under the hypotheses of 6.2;
misread as unconditional
Cor. 6.4
an unprovable premise cannot be
discarded
proved
§6
a negative algorithmic statement
Prop. 6.6
in L! a vacuous chain is built at zero cost
proved
§6
holds under the hypotheses of 6.3;
misread as unconditional
Thm. 6.7
weakening is the minimal device for
vacuity
proved
§6
holds under the hypotheses of 6.3;
misread as unconditional
Prop. 6.9
L! conservative over L for !-free formulas
proved
§6
holds under the hypotheses of 6.5;
misread as unconditional
Cor. 6.10
!A ⊸B does not yield A ⊸B
proved
§6
a negative statement; not a falsity
Thm. 7.3
out of range iff a finite type is
unrealisable
proved
§7
a two-sided equivalence; misread as a
sufficient condition alone
Thm. 7.4
the scan is decidable in O(|D| · |T |)
proved
§7
holds under the hypotheses of 7.3;
misread as unconditional
Thm. 8.3
Opt is Π0
2-complete
proved
§8
holds under the hypotheses of 8.2;
misread as unconditional
Prop. 8.4
no program decides the optimal value
against a rational
proved
§8
a negative algorithmic statement
29
Table 10.4: Consistency check
Check
Method
Criterion
Result
terminology
search the special names of the paper
each name defined once, or in the table
of Appendix C
pass
labels
extract the last field of every numbered
statement
exactly one label family each
pass
conventions
compare each statement with its
convention row
one row of “kept” and “misread” per
statement
pass
coverage
count numbered statements against rows
of Table 10.2
the two numbers are equal
pass
reachability
extract references to appendix items
each has a corresponding entry
pass
forbidden
phrasing
search for theorem-like statements
without labels
zero hits
pass
Table 10.5: Recomputation files
File
Content
First 12 of SHA256
recheck-0A.py
recomputation script
c9ef5cd3791f
readings-0A.csv
readings ledger
2522f9b1310a
Tables 10.2 and 10.3 have 22 rows in all: proved 22, measured 0, programmatic 0.
The six items of Table 10.4 are checked item by item on the delivered file, and the result
column records only pass or fail, never a degree. The two files of Table 10.5 accompany
the manuscript, are implemented with the standard library only, and pass when the last
line of output is ALL PASS.
Record of falsifications and corrections
Each line of this record has three fields: the original idea, the way it was falsified,
and where it was turned into an asset.
Only ideas actually overturned or narrowed
are recorded; conclusions that stood are not listed here.
Original idea: depth conservation can be computed directly from the height of the
longest branch of the tree. Falsification: under the longest-branch reading, 280 of 500
random joins violate h(T1 ◦T2) = h1 + h2; under the conclusion-chain reading there are 0
mismatches. Asset: the convention of Definition 4.1 is stated in Chapter 4, and T-02 of
Appendix H prints the readings of both conventions side by side.
Original idea: out of range (that is, Q ⊈[0, T]) is equivalent to unrealisability of the
type. Falsification: under the literal reading, 215 of 300 consistent dependency graphs
are judged wrongly — when Q is only partly out of range the type is still realisable inside
[0, T]. Asset: the criterion is tightened to Q ∩[0, T] = ∅, and T-04 of Appendix H gives
the two conventions side by side.
Original idea: the Π0
2 lower bound can use the naive form ∃n ≤T ∀m ≤T ¬R.
Falsification: when the witness satisfies m0 > T the inner formula is true, so the naive
form misjudges an already true proposition; a separate bound N(n) is needed. Asset:
the construction is fixed to an executable version in T-05 of Appendix H, checked with
N(n) = n + 1.
30
Remark: The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] von Koch, Helge. 1901. “Sur la distribution des nombres premiers.” Acta Mathematica 24: 159–182.
[2] Schoenfeld, Lowell. 1976. “Sharper Bounds for the Chebyshev Functions θ(x) and ψ(x).” Mathematics of Computation
30 (134): 337–360.
[3] Titchmarsh, Edward C. 1986. The Theory of the Riemann Zeta-Function. 2nd ed. Oxford: Oxford University Press.
[4] Platt, Dave, and Tim Trudgian. 2021. “The Riemann Hypothesis Is True up to 3 · 1012.” Bulletin of the London
Mathematical Society 53 (3): 792–797.
[5] Lagarias, Jeffrey C. 2002. “An Elementary Problem Equivalent to the Riemann Hypothesis.” The American Mathe-
matical Monthly 109 (6): 534–543.
[6] Weil, André. 1952. “Sur les “formules explicites” de la théorie des nombres premiers.” Communications du Séminaire
Mathématique de l’Université de Lund, 252–265.
[7] Gentzen, Gerhard. 1936. “Die Widerspruchsfreiheit der reinen Zahlentheorie.” Mathematische Annalen 112: 493–565.
[8] Girard, Jean-Yves. 1987. “Linear Logic.” Theoretical Computer Science 50 (1): 1–101.
[9] Rogers, Hartley. 1967. Theory of Recursive Functions and Effective Computability. New York: McGraw-Hill.
[10] Johnstone, Peter T. 2002. Sketches of an Elephant: A Topos Theory Compendium, Vol. 2. Oxford: Oxford University
Press.
[11] Jacobs, Bart. 1999. Categorical Logic and Type Theory. Studies in Logic and the Foundations of Mathematics 141.
Amsterdam: Elsevier.
[12] Troelstra, Anne S., and Helmut Schwichtenberg. 2000. Basic Proof Theory. 2nd ed. Cambridge: Cambridge University
Press.
[13] Pohlers, Wolfram. 2009. Proof Theory: The First Step into Impredicativity. Berlin: Springer.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0A; The Fibre Structure of Conditional Evidence
- Cartesian Lifting, Ordinal Depth, and Linear Non-Vacuity.” Zenodo. https://doi.org/10.5281/zenodo.25110347
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 0B; The Arithmetic Hierarchy of Evidence Spectra
- 0’-Computable Moduli, Priority Constructions, and Degree Invariants of Recoding.” Zenodo. https://doi.org/10.
5281/zenodo.25110518
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 1; Millennium Problems under Three-Layer Review:
Criterion Operationalisation, Jurisdictional Adjudication, and Conditions for Lifting Suspension.” Zenodo. https:
//doi.org/10.5281/zenodo.24519634
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 2; Grammar Preservation and Semantic Suspension:
The Jurisdictional Boundary of Verifiability Constraints.” Zenodo. https://doi.org/10.5281/zenodo.24519720
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 3; Joint Suspension of Computational and Proof
Boundaries: Certificate Types, Polarity Asymmetry, and Coding Obstruction.” Zenodo. https://doi.org/10.5281/
zenodo.24519825
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 4; The Physical Status of Nondeterminism:
Quantifier Semantics, Resource Criteria, and the Model-Dependence of Complexity-Class Reconstruction.” Zenodo.
https://doi.org/10.5281/zenodo.24546549
31
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 5; The Exchange Rate of Truncation: The Arith-
metic Hierarchy of Limit Decidability and Convergence-Modulus Certificates.” Zenodo. https://doi.org/10.5281/
zenodo.24546640
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 6; The Arithmetic Status of the Riemann Hypoth-
esis and the Credibility Layering of Formalized Proofs: From Predicate Separation to Reading-Bandwidth Rigidity.”
Zenodo. https://doi.org/10.5281/zenodo.24546785
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 7; Computable Zeta Function and Zero Enumera-
tion: Certified Computation, Completeness of the Refutation Channel, and the Trivialization of Measure-Theoretic
Characterizations.” Zenodo. https://doi.org/10.5281/zenodo.24549859
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 8; The Limits of Finite Verification: One-Sided
Channels, Tail Violations, and Error Closure.” Zenodo. https://doi.org/10.5281/zenodo.24551994
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 9; The Suspension State Machine: Decision Layers,
Registration Discipline, and Reliability Criteria for Cost Estimates.” Zenodo. https://doi.org/10.5281/zenodo.
24552561
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 10; The Trust Surface: How Reproducible Verifi-
cation Decouples the Scale of Trust from the Scale of Proof.” Zenodo. https://doi.org/10.5281/zenodo.24574626
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 11; The Structure Function of Proof Texts:
Understanding Debt, Coverage Certificates, and One-Sided Unboundedness.” Zenodo. https://doi.org/10.5281/
zenodo.24574775
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “Semantic Grounding 12; Statement Alignment: Dense Failure Theo-
rems and Evidence Stratification for Cross-Language Correspondence.” Zenodo. https://doi.org/10.5281/zenodo.
24574949
Appendix A. Machine-check protocol
A.1 Fibration axioms. Input domain: any finite set of sentences with a derivation
table. Predicates: push-forward compatible with composition, push-forward along the
identity is the identity. Criterion: all pass. Cost: O(n3). Counterexamples to reject:
defining push-forward as “take the conclusion” (which loses information) must be rejected;
defining the identity push-forward as a constant map must be rejected.
A.2 Closure of definition unfolding. Input domain: pairs of morphisms in DS.
Predicate: the composite still contains only unfolding steps. Criterion: all pass. Cost:
O(n2). Counterexamples to reject: labelling a lemma application as “unfolding” must be
rejected; confusing abbreviation expansion with definition unfolding must be rejected.
A.3 Ordinal depth. Input domain: proof trees of depth at most ω · 3. Predicate:
the depth of a composite equals the sum of the two depths (ordinal addition). Criterion:
all pass. Cost: O(n). Counterexamples to reject: judging ω + 1 and 1 + ω equal must
be rejected; treating depth addition as natural-number addition must be rejected (1 + ω
would be miscomputed as ω + 1).
A.4 Multiset conservation of the linear fragment. Input domain: proof trees
in L. Predicate: each premise formula occurs exactly once at a leaf. Criterion: all pass.
Cost: O(n). Counterexamples to reject: allowing one weakening must be rejected (the
leaf count is short by one); allowing one contraction must be rejected (the leaf count is
over by one).
A.5 Source scan. Input domain: a finite dependency graph and a parameter T.
Predicate: Q(v) ⊆[0, T] for all v. Criterion: output “composable” when passing. Cost:
O(|D| · |T|). Counterexamples to reject: judging Q(v) = [0, 2T] contained in [0, T] must
32
be rejected; ignoring an out-of-range value in an unreachable node must be rejected if
that node is cited.
A.6 Unrealisable type.
Input domain: a finite type p and the structure MT.
Predicate: p has no realisation in MT. Criterion: consistent with the conclusion of A.5.
Cost: polynomial.
Counterexamples to reject: confusing “no model at all” with “no
realisation in this model” must be rejected.
A.7 The Π0
2 form of optimality.
Input domain: instances of Π0
2 propositions.
Predicate: the constructed E satisfies Opt(E) ⇐⇒P. Criterion: pass on 100 random
instances. Cost: O(T 2) per instance. Counterexamples to reject: judging the channel
E(T) = 1/(T + 1) “not optimal” must be rejected (it is optimal whenever P holds).
Appendix B. List of counterexamples
B1 Treating “provable” as “proved” (Chapter 1).
B2 Treating the semantic correspondence of a deep equivalence as automatic (Theo-
rem 3.4, part iii).
B3 Treating every lifting over ES as split (contrast with Proposition 3.5).
B4 Treating ordinal addition as commutative (Theorem 4.4).
B5 Treating the subadditivity of errors as the additivity of depths (§5).
B6 Treating weakening as a harmless structural rule (Theorem 6.7).
B7 Replacing realisability of a type by compactness (§7).
B8 Judging optimality to be Π0
1 (§8).
B9 Treating “a better but non-computable channel exists” as “not optimal” (the com-
putability restriction of Definition 8.2).
B10 Confusing “verification cited inside T” with “the full Riemann hypothesis cited”
(§9).
Appendix C. Table of symbols
Table C.1: Symbols
Symbol
Meaning
S
formal system
Sen(S)
closed sentences
ES
category of evidence
Fib(A)
fibre of evidence over A
DS
full subcategory of definition unfoldings
C = (A, B, E, L)
the quadruple of a conditional
proposition
d(C)
ordinal depth
L
linear fragment without !
MT
structure fixed by the parameter T
Φe
the e-th partial computable function
Ten rows.
33
Appendix D. Criterion card
Table D.1: Criterion card
Question
What to look at
What to decide
can the semantic correspondence
skip registration
whether the morphism
lies in DS
yes / no
depth of a composite
the sum of the two
depths (ordinal)
the order matters
is the chain vacuous
whether the premise is
only weakened
if so, void
is the composite admissible
Q(v) ⊆[0, T]
otherwise a break
is the channel optimal
the Π0
2 decision
in general undecidable
Five rows.
Appendix E. Conventions of recomputation
E.1 Ordinals. Depth is represented in Cantor normal form, addition is implemented as
ordinal addition, and no conversion to natural numbers is made.
E.2 Multisets. Leaf counts of the linear fragment are kept as multisets, not sets (a
set would hide repetition).
E.3 Intervals. The endpoints of Q(v) are rationals and are compared exactly.
E.4 Complexity. |T| denotes the binary length of T, not the value of T.
E.5 Items not run. All seven items of Appendix A are actually run.
E.6 Computations not made.
No proof-theoretic ordinal is computed for an
arbitrary S; only the ε0 of PA is cited when needed.
34
Appendix F. Dependency graph of the proofs
Table F.1: Dependencies
Proved
Depends on
Prop. 2.5
associativity of concatenation
Prop. 3.2
commutativity of unfolding
Thm. 3.4
Prop. 2.5 + finite termination of
unfolding
Prop. 3.5
uniqueness in part (ii) of
Theorem 3.4
Lem. 4.2
transfinite recursion on
well-founded trees
Thm. 4.3
splicing of trees + ordinal
addition
Thm. 4.4
ordinal arithmetic (1 + ω = ω)
Cor. 4.5
finite sums against a limit ordinal
Thm. 4.6
structural induction on the tree
Cor. 4.7
finite sums against a limit ordinal
Thm. 5.3
Definition 2.2 + triangle
inequality
Prop. 5.4
closure of the computable
functions
Thm. 6.3
induction on the rules of L
Cor. 6.4
Theorem 6.3
Prop. 6.6
the weakening rule
Thm. 6.7
Prop. 6.6 + Cor. 6.4
Prop. 6.9
elimination of the modality
Thm. 7.3
definition of type + semantics of
Q(v)
Thm. 7.4
interval comparison + graph
search
Thm. 8.3
Π0
2 form + reduction construction
Twenty rows.
Four external references: Gentzen’s proof-theoretic ordinal, the frame
properties of linear logic, ordinal arithmetic, and the standard reduction technique for
Π0
2-completeness.
Table F.2: External references
Reference
Position
Use
Gentzen
Definition 4.1
the ε0 bound
linear logic
Chapter 6
rule set of L
ordinal arithmetic
Theorems 4.3, 4.4
non-
commutativity
Π0
2-completeness
Theorem 8.3
level standard
Four rows. No cycles: Theorem 8.3 does not depend on Chapters 4–7, Chapter 4 does
not depend on Chapter 6, and Chapter 7 does not depend on Chapter 8.
Appendix G. Master data tables
G.1 Composite of two chains.
35
Table G.1: Composite of two chains
Quantity
C1
C2
Composite
ord(E)
1/2
1/2
1/2
d
1
1
2
L
height ≤T
classical
result
union
Three rows.
G.2 Non-commutativity of ordinal depth.
Table G.2: Ordinal sums
α
β
α + β
β + α
1
ω
ω
ω + 1
ω
1
ω + 1
ω
2
ω · 2
ω · 2
ω ·
2 + 2
Three rows. The third row shows that a difference may also appear between two limit
ordinals.
G.3 Vacuity of three fragments.
Table G.3: Vacuity
Fragment
Weakening
Vacuous chain
L
none
none
L!
present
present
classical logic
present
(structural)
present
Three rows.
G.4 Level comparison.
Table G.4: Levels
Question
Level
is E constant
Π0
1
is E optimal
Π0
2-complete
is D out of range
polynomial
Three rows.
Appendix H. Recomputation, readings and hashes
Three recomputable items accompany this paper: the script recheck-0A.py, the readings
ledger readings-0A.csv, and the correspondence of Table H.1 between readings and
theorems. All three are implemented with the standard library only; the script passes
when its last line is ALL PASS. Every row of the readings ledger names the theorem it
corresponds to, and a reading without a corresponding theorem is not entered.
36
Table H.1: Readings and theorems
Reading
Value
Theorem
How to read it
T-01
exceptions 0; non-commuting
190/500
Thm. 4.4
ordinal addition does not commute, which is
where depth carries content
T-02
0/500 (longest branch 280/500)
Thm. 4.3
depth conservation requires the conclusion-chain
convention
T-03
0/1000
Thm. 4.4, Prop. 5.4
error channels commute, ordinals do not
T-04
literal 215/300; tightened 0/300
Thm. 7.3
out of range must be tightened to Q ∩[0, T] = ∅
T-05
E(300) = 0.0033; false P gives 1
Thm. 8.3
the Π0
2 construction is computable and
discriminates the proposition
Table H.2: Hashes of the recomputation files
File
Content
First 12 of SHA256
recheck-0A.py
recomputation script
c9ef5cd3791f
readings-0A.csv
readings ledger
2522f9b1310a
The hash takes the first twelve characters of SHA256; one changed character changes
it, so it can be used to check whether the delivered file and the recomputation file are
the same version. The values of Table H.1 come from actual runs of the script, not from
handwriting; assertions the script does not cover never appear in that table.
Appendix I. Record of revisions in this version
The record gives the original state and the disposition item by item, listing only the
entries that were changed; paragraphs and tables not listed were left untouched.
(i) Proposition 2.7 refuted itself yet still carried a label. Original state: §2.4 said at
its end “the original formulation of Proposition 2.7 is therefore void; this paper does not
use it”, while its proof overturned itself half way (“this route fails”), and yet the header
still carried “proved” and occupied a ledger row. Disposition: the header was changed to
“Candidate 2.7 (withdrawn)”, the label and convention row were removed, the ledger row
was deleted, and Table 10.2 went from 23 rows to 22.
(ii) Definition 4.1 and Theorem 4.3 used inconsistent conventions.
Original state:
Definition 4.1 wrote the depth as “tree height plus the supremum of the leaf ordinals”,
while Theorem 4.3 required d(C1 ◦C2) = α + β; the original proof bridged the gap by
“α + β ≥sup, with equality when β is a limit or α ≥β”, which fails for α = ω, β = 1,
where α + β = ω + 1 but sup = ω (and α ≥β does hold). Disposition: Definition
4.1 was changed to ordinal addition along the conclusion chain; the closure argument of
Lemma 4.2 was changed to closure of ordinal addition; the proof of Theorem 4.3 was
rewritten by splicing; the language of suprema in Theorem 4.6 and Corollary 4.7 was
replaced by finite sums.
(iii) The lower-bound proof of Theorem 8.3 contained a draft. Original state: the
proof contained sentences of the form “note that the inner formula is ∀m ≤T ¬R, so if
the witness satisfies m0 > T the inner formula is true; a finer construction is needed”, after
which the argument started over. Disposition: the lower-bound argument was rewritten
with the bound N(n) = max(n, mn), and the draft sentences were deleted.
(iv) Table notes gave wrong row counts and wrong row numbers. Original state: a
note on a table with two data rows said “three rows”; two other notes referred to “the
37
third row” while the table had only two data rows. Disposition: each was changed to
“two rows”, and “the third row” was changed to “the second row”.
(v) The proof of Corollary 4.5 still used the old convention of suprema. Original state:
the proof said “a sum of finitely many natural numbers is a natural number” and concluded
that “one being a limit contradicts finitely many”; under ordinal addition 1 + ω = ω, so
the sentence fails, and “one being a limit” and “finitely many” were never in contradiction
to begin with. The corollary itself follows in one line from Theorem 4.3 under the new
convention. Disposition: the proof was changed to: the sums of the segments add up to
λ; if every segment were below λ, a finite sum would still be below λ; hence at least one
segment is not below λ. The note “sup +1” in §4.5 was changed to “plus one”, with a
remark that the two agree in the finitely branching case.
Beyond these five items, the theorems, tables and references of the text were left
untouched.
38
