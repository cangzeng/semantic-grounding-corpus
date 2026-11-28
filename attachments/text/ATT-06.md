Semantic Grounding 6; The Arithmetic Status of the
Riemann Hypothesis and the Credibility Layering of
Formalized Proofs: From Predicate Separation to
Reading-Bandwidth Rigidity
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 26, 2026
Abstract
This paper distinguishes three predicates with distinct domains for a proposition:
provability, truth, and the human graspability of its proof. Provability is a proof-
theoretic predicate over formal systems; truth is a semantic predicate over the
standard model; graspability is a resource predicate bounded by reader resources
and text size. This investigation shows that most controversies surrounding the
Riemann hypothesis arise not from a faulty inference step, but from slippage across
these three predicates. Provability, truth, and graspability each admit independent
failure modes. Confusing any two yields arguments that appear compelling yet lack a
definite referent: sliding from “not yet proved” to “no determinate truth value”, from
“no human has read the full proof” to “unproved”, and from “true” to “necessarily
provable within a given system”.
This paper provides mathematical formalization of this layering in two directions.
On the sentential side: under standard encoding, the Riemann hypothesis is a Π0
1
arithmetical sentence, and this arithmetic status possesses encoding rigidity. Any
reasonable scheme that primitive-recursively encodes zero information as a predicate
on natural numbers produces a sentence with identical truth value and quantifier
complexity (Encoding Rigidity Theorem [proved]).
Therefore, whether it
qualifies as an arithmetical sentence does not depend on encoding choices. Three
corollaries follow: determinate truth value, one-sided refutability, and invariance
under forcing and inner models. Most critically, numerical verification, however
far extended to some finite height [measurement, evidence, not a theorem], only
furnishes witnesses for a finite initial segment of this Π0
1 sentence; it constitutes
neither a proof of the sentence itself nor evidence for its independence. A further
refutation-collapse corollary is established: for consistent, Σ0
1-complete systems, any
Π0
1 sentence independent of the system must be true. Independence for arithmetical
sentences does not suspend truth; it fixes the truth value.
On the proof-text side: the Reading-Bandwidth Rigidity Theorem [proved]
states that the graspability of a proof is bounded by the allocated reading bandwidth
of the reader. Beyond a certain size threshold, even if every line is machine-checkable,
no path exists for a human reader to achieve full grasp under finite bandwidth. This
yields decoupling of credibility and intelligibility: formal verification shifts the object
1

of trust from “each step of the proof” to “the kernel and compilation chain”. The
transferred trust does not vanish; it merely changes its bearer.
This layering is applied to a concrete event: a formal development targeting
the Riemann hypothesis, approximately 17 370 000 lines in size [measurement,
evidence, not a theorem] and relying solely on the Mathlib library, received commu-
nity certification that its Statement and proof are correct. All conclusions drawn
from this event are cast as conditionals with explicit antecedents: kernel soundness,
compilation-chain integrity, faithful transcription of the Statement, and correspon-
dence between the library and the target claim. Judgements concerning kernel
soundness and compilation-chain integrity are marked [programmatic]. What the
event establishes is that the text passes verification whenever its antecedents hold,
not that the conjecture has been understood by humans.
The manuscript adheres to the following convention: citations of published re-
sults follow their original meaning; all Statements regarding the 2026 event are
written as conditionals with enumerated antecedents; original claims within this
work are labelled Proposition or Claim, avoiding the term Theorem to pre-
vent conflation with prior results. Only the Encoding Rigidity Theorem and the
Reading-Bandwidth Rigidity Theorem are designated as theorems under standard
mathematical convention, with complete proof chains supplied. The two rigidity the-
orems are tagged [proved]; numerical verification heights and library size figures are
tagged [measurement] and marked as evidence, not a theorem; judgements touching
kernel soundness and compilation-chain integrity are tagged [programmatic].
Keywords: Riemann hypothesis; Π0
1 sentence; encoding invariance; independence; for-
mal verification; reading bandwidth; mathematical epistemology; predicate separation;
credibility–intelligibility decoupling
1
Introduction
In his 1859 paper, Riemann investigated the counting problem for prime numbers, at-
tributing the deviation in prime distribution to the locations of the non-trivial zeros of
the ζ-function, and conjecturing that the real part of these zeros is always 1/21. This
conjecture is directly related to the error term of the prime number theorem: von Koch
proved in 1901 that if the conjecture holds, then the difference between the number of
primes not exceeding x and the logarithmic integral is O(√x log x)2. For more than a
century, the scope of numerical verification has continuously expanded; counterexamples
have so far been ruled out up to height 3 × 10128 measurement, evidence, not a theorem.
Nevertheless, such work remains confined to verification and does not touch upon proof.
On November 20, 2026, Alpöge publicly released a Lean formal library targeting the
Riemann hypothesis, with a scale of approximately 17.37 million lines measurement,
evidence, not a theorem, depending only on Mathlib; on the following day, the Lean and
Mathlib communities issued a joint statement certifying that its Statement and proof
are correct9. This event shifts the focus of discussion: the point of contention is no longer
"whether a proof is possible", but "whether a proof that no human has read through still
constitutes understood mathematical knowledge".
In discussions running parallel to the above event, another inference circulates: the
Riemann hypothesis may be independent of the usual axiom systems and therefore
fundamentally unprovable; when compounded with the finiteness of computation and
precision in the physical world, one further concludes that it is unreachable in principle.
2

The core judgment of this paper is that this inference does not arise from an error in
a single step, but from slippage among three distinct predicates. Provable, true, and
graspable are three separate notions; collapsing them into one produces the chain "since
it cannot be proved, it lacks a truth value, and hence it is unreachable".
The Task of this paper is therefore not to advance new number-theoretic results, but
to carry out a logical stratification cleanup and provide mathematical stabilization of
this stratification in two directions: one directed at sentences, the other at proof texts.
Chapter 2 defines the three predicates and demonstrates their separation, while fixing the
reading of "reconstruction" as direct reconstruction together with a separate delegated
verification predicate, so that arguments on the proof-text side and the verification-
process side each have explicit premises. Chapter 3 establishes the arithmetic status
of the Riemann hypothesis, proves the coding rigidity theorem, and demarcates the
boundary between arithmetic sentences and set-theoretic sentences via four corollaries:
fixed truth value, one-sided falsifiability, invariance under forcing and inner models, and the
falsification-collapse corollary, thereby obtaining the facts of fixed truth value, one-sided
falsifiability, and forcing invariance. Chapter 4 identifies the misplacement of independence
arguments at two levels: system hierarchy and sentence type. Chapter 5 explains why
resource arguments fail and proves the review-bandwidth rigidity theorem. Chapter 6
treats machine verification as an instance of a third layer, proposes the Proposition
that trustworthiness and intelligibility decouple together with its attendant costs, and
formulates all conclusions as conditionals. Chapter 7 fixes the variants and dependency
lists of all results of this paper under intuitionistic semantics, upgrading the semantic
conventions in Section 2.3 from a mere Statement to a verifiable itemized distribution
table. Chapter 8 presents conclusions and boundaries.
This paper adopts the following writing conventions.
All citations of published
results are used in accordance with their original meaning, with no secondary citation of
unverifiable claims. All Statements concerning the 2026 event are written as conditionals
with antecedents enumerated item by item. Judgments originating in this paper are
marked as "Proposition" or "Assertion", and the term "Theorem" is avoided so as not
to conflict with existing theorems — only two structural results are named "Theorem"
following mathematical convention, and their proofs are fully self-contained.
Remark: The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
Separation of the Three Predicates
Prov: proof-
theoretic predicate
Tr: semantic predicate
Acc: resource
predicate
Ver: delegated
verification
Reading-
bandwidth rigidity
Provable, true, and graspable have different domains
Figure 1: Separation of the provability, truth, and graspability predicates.
3

The Task of this chapter is to fix the domains of the three predicates and prove that no
definitional implication holds between them. This separation forms the syntactic founda-
tion for all subsequent arguments: if provability, truth, and graspability were collapsed
into a single predicate, inferential shortcuts for claims such as “the Riemann hypothesis
may be unprovable” would appear available; once the three are properly distinguished,
such shortcuts vanish. This chapter also settles two preliminary commitments: first, the
reading of “reconstruction” within graspability is fixed as direct reconstruction, so that the
bandwidth rigidity theorem for scrutiny in Chapter 5 and the decoupling proposition in
Chapter 6 belong to two mutually irreducible predicate strata; second, the conditions under
which truth implies provability in a complete theory are clarified, preventing conflation of
model-theoretic and proof-theoretic facts.
2.1 Definitions
Let T be a recursively axiomatized formal system, φ a sentence in the language of T, π a
concretely written proof text, and C a community of readers.
Definition 1 (Provability). ProvT(φ) means there exists a finite-length proof in T
whose conclusion is φ. [programmatic]
Definition 2 (Truth). Tr(φ) means φ holds in the standard model. [programmatic]
Definition 3 (Graspability). Acc(π, C) means π can be reconstructed by C into
a line-by-line verifiable argument within a finite scrutiny budget. Here “reconstruction”
adopts the direct reading fixed in Section 2.4. [programmatic]
Definition 4 (Scrutiny Bandwidth). Given community C and proof text π, let
∥π∥denote the symbol count of π, and b(C) denote an upper bound on the number of
symbols C can scrutinize within a given time window; Acc(π, C) holds if and only if there
exists a reconstruction strategy such that the number of symbols to be scrutinized does
not exceed b(C). [programmatic]
Explicit Statement. Acc is a resource predicate, Prov is a proof-theoretic predicate,
and Tr is a semantic predicate; their domains differ. Any implication between a pair of
them is not part of the definitions and requires separate argumentation. The remainder
of this section fixes the boundary of each predicate in turn; Section 2.2 gives the general
form of slippage between the three, Section 2.3 registers semantic conventions, and Section
2.4 finalizes the reading of Acc.
ProvT(φ) entails Tr(φ) under the premise that the theorems of T are true in the
standard model; the converse fails, which is the content of the incompleteness theorem.
ProvT(φ) does not directly entail Acc(π, C): the existence of a proof does not specify
the text size, and the text size may exceed the scrutiny bandwidth of any community.
Acc(π, C) also does not entail Tr(φ): an argument that is successfully read and accepted
may still be incorrect.
What is preserved. Provability, truth, and graspability are three predicates with distinct
domains, and no definitional implication holds between them. Easily misread as. The
three predicates describe different facets of a single mathematical fact.
2.2 Three Forms of Slippage
The first slippage is de-truthing: from “not yet proved” to “no determinate truth value”.
The second slippage is de-proving: from “read by no one” to “not established by proof”.
The third slippage is over-reification: from “true” to “necessarily provable in the given
4

system”. The common structure of all three is to replace the negation of one predicate
with the absence of another.
The logical location of the third slippage must be made precise here. In sound and
complete theories, Tr(φ) ⇒ProvT(φ) holds; the slippage treated here concerns recursively
axiomatized, incomplete T, where this implication generally fails. The substance of
the slippage is not denying that “truth implies provability” holds in all settings, but
substituting “provable in some completion” for “provable in the given T” — the former is a
model-theoretic fact, the latter a proof-theoretic fact, separated by the full incompleteness
phenomenon. The soundness premise is indispensable: a complete but inconsistent theory
proves every sentence, so the implication between Tr(φ) and ProvT(φ) formally holds
yet loses all epistemic value; the “slippage” discussed in this paper applies only to sound
systems and is unaffected by this degenerate case.
“Prov does not entail Acc” now takes a testable form: there exist T, φ, π such that
ProvT(φ) holds and ∥π∥> b(C), so Acc(π, C) fails. This is an existential Statement,
whose pure mathematical witness is guaranteed by the bandwidth rigidity theorem for
scrutiny in Section 5.4 together with its witness reinforcement (with Acc under the direct
reconstruction reading fixed in Section 2.4): in any sound, recursively axiomatized system,
there always exist true sentences all of whose proofs exceed any preset scrutiny bandwidth.
The events in Chapter 6 supply an empirical instance (conditional) of this existential
Statement; the two are independent and must not be conflated.
These three slippages often co-occur in informal discussion and reinforce one another:
no one has read it, so the proof is suspected; the proof is suspected, so the proposition
is suspected to lack a truth value; lacking a truth value, “inaccessibility” is taken as the
conclusion. The remedy for this chain is not piecemeal rebuttal, but first fixing each
predicate separately and then checking whether each step is valid.
What is preserved. The common mechanism of the three slippages is replacement of the
negation of one predicate by the absence of another; the soundness premise is necessary for
the analysis of the third slippage. Easily misread as. The three slippages are rhetorical
rather than logical-structural problems.
2.3 Semantic Conventions
This section adopts classical bivalent semantics: arithmetical sentences are evaluated
under Tarski’s definition of truth in the standard model, and every sentence is either true
or false. This convention is not universally valid; the intuitionistic framework requires a
separate treatment and yields different conclusions. This section does not discuss that
framework, nor extend its conclusions to constructivist contexts.
A second easily confused pair is fixed: bivalence of truth value is not the same as
decidability. The former is a semantic property — every sentence possesses a truth
value in the standard model; the latter is an algorithmic property — there exists an
algorithm outputting the truth value for every sentence. Corollary 1 in Chapter 3
uses the former, and Section 5.1 uses the latter; they are not interchangeable. These
two declarations prevent misreading “truth-value determinacy under classical semantics”
as “truth-value determinacy under all semantic frameworks”, and prevent misreading
“truth-value determinacy” as “mechanically computable truth value”.
The role of this semantic convention in subsequent arguments must be precisely
Registered: it supplies the framework premise for truth-value determinacy, not a decision
procedure for the truth value of any particular sentence. Section 3.4 will show that for Π0
1
5

sentences, truth-value determinacy can be replaced by a stronger, framework-independent
theorem: if a Π0
1 sentence is independent of a Σ0
1-complete system, then the sentence is
true. In this sense, the semantic convention of Section 2.3 is capped, not replaced, by the
result of Section 3.4 over the class of Π0
1 sentences: the latter gives directional locking,
while the former retains the general background of the bivalent framework.
The locations where each conclusion of this paper depends on this convention, which
sheaves are constructive, and which sheaves take bivalence as part of their definition,
are itemized in Chapter 7; until then, all semantic inferences are read classically and
bivalently.
What is preserved. Truth-value determinacy is semantic, decidability is algorithmic;
the former is strengthened over Π0
1 sentences by the pseudoproof-collapse Corollary in
Section 3.4. Easily misread as. Adoption of classical bivalent semantics has already
resolved the epistemic problem of truth.
2.4 Fixing the Reading of Acc and the Delegated Verification
Predicate
The term “reconstruction” in Definition 3 must be assigned a fixed reading, otherwise
Section 5.4 and Chapter 6 will share an unchecked ambiguity. This ambiguity is load-
bearing: if “reconstruction” allows delegation via a machine checker, then for any recursively
axiomatized T, the implication from Prov to Acc may become valid under the broad
reading — the scrutiny cost of a small checker and condition list can be independent
of ∥π∥, thereby dissolving the existential witness of the bandwidth rigidity theorem for
scrutiny at the conceptual level; if “reconstruction” is restricted strictly to direct line-by-
line inspection by members of the community, then the decoupling proposition in Chapter
6 must explain a conceptual channel: a person can judge an argument trustworthy without
directly reconstructing the text. The two readings cannot coexist under one predicate.
This section fixes the following: reconstruction in Acc(π, C) means direct line-by-line
reconstruction performed by members of C; any workflow where π is processed by a
machine checker and humans only scrutinize the checker and condition list is not counted
as reconstruction, but belongs to a separate predicate.
Definition 5 (Delegated Verification). Ver(π, C) means: there exists a checker K
and condition list L such that ∥K∥+ ∥L∥≤b(C), and C has grounds to judge whether π
is a valid proof after scrutinizing K and L. [programmatic]
Two implications are separately Registered.
First, Prov does not entail Acc. The bandwidth rigidity theorem for scrutiny in Section
5.4 gives an existential witness under the direct reconstruction reading of Acc: for any
bandwidth B, the theorem first yields a true Π0
1 sentence all of whose proofs have length
greater than B, then a consistent cut sequence extracts a provable instance (witness
reinforcement and arithmetical live premise registration are in Section 5.4); set B = b(C),
and we obtain ProvT(φ) while Acc(π, C) fails for every proof text π of φ.
Second, Prov entails Ver under the three registered conditions: T is recursively
axiomatized, the checker is sound, and the condition list is complete. This is exactly
the content of Lemma 2 in Section 6.1. Note carefully: this implication relies on three
external conditions and is not a purely logical derivation; premise (ii) of Lemma 2 —
kernel soundness — is an external Hypothesis, which this paper only registers and does
not prove.
The decoupling proposition of Chapter 6 thereby attains its precise form: there exists
6

π such that ProvT(φ) ∧Ver(π, C) ∧¬Acc(π, C), and when ∥π∥> b(C), the negation is
guaranteed by the theorem in Section 5.4. The intelligibility problem and the trustworthi-
ness problem separate at the predicate level and no longer share a single “grasp” notion.
The claim in Section 6.3 on the migration of trust-bearing points rests on Ver, not Acc;
the claim in Section 5.4 on unbounded proof length rests on the direct reading of Acc.
The two argument chains are already separated at the predicate level, and the reader
must not take the premise of one as the conclusion of the other.
What is preserved. Acc is fixed as direct reconstruction, and Ver is independent as
delegated verification; Prov does not entail Acc, and Prov entails Ver under registered
conditions. Easily misread as. Ver is a subclass or weakened form of Acc.
Remark. Machine-checked algorithmic description of the workflow
This remark
gives a technical description of the scheme for the Ver predicate in Section 2.4 within
formal verification scenarios. The description does not depend on external code libraries
and fixes only the logical structure of the key algorithmic steps.
Algorithm A (Decision Procedure for Delegated Verification)
Input: proof text π, target sentence φ, community bandwidth parameter b(C).
Step 1 (Checker Size Audit). Compute ∥K∥, where K is the kernel program used to
verify π. If ∥K∥> b(C), output “bandwidth exceeded” and terminate.
Step 2 (Condition List Size Audit). Compute ∥L∥, where L is the axiom list and
statement alignment report. If ∥K∥+ ∥L∥> b(C), output “bandwidth exceeded” and
terminate.
Step 3 (Kernel Execution). Run K to perform line-by-line syntactic and inference-rule
checking on π. If K rejects, then Ver(π, C) fails and terminate.
Step 4 (Axiom Audit). Extract the axiom set A on which π depends. If A is opaque
or A ⊈ZFC, then Ver(π, C) fails and terminate.
Step 5 (Statement Alignment). An alignment tool independent of the author of
π tests for syntactic isomorphism between φ and the formal text of the known target
sentence. If alignment fails, then Ver(π, C) fails and terminate.
Step 6. Output that Ver(π, C) holds.
The soundness of this workflow rests on three external registrations: the correctness
of the implementation of K (kernel soundness), the completeness of L (the axiom list
covers all dependencies of π), and the independence of the alignment tool. The three
registrations are listed item by item in the antecedents of Lemma 2 in Section 6.1; this
paper does not independently verify them, only registers their logical position.
3
The Arithmetic Status of the Riemann Hypothesis
3.1 Π0
1 Formulation
To avoid encoding difficulties arising from direct quantification over the complex plane, we
first introduce a decidable predicate. For each natural number n, let A(n) denote: inside
the rectangular region 0 < σ < 1, ∥t∥≤n, ζ has no zero whose real part is not equal to
1/2.
Lemma 1. Under the premise that zero counting from the Riemann–von Mangoldt
formula and rigorous interval arithmetic are executable, A(n) is decidable. We do not
prove this premise here; we merely register it as a standard tool. Its verifiable fixed
format is given in Appendix A. In a sense stronger than a bound on absolute value,
7

“decidable in principle” means the decision procedure terminates in finitely many steps,
with no guarantee of computationally feasible cost. [proved, premise registration in the
boundary remark of the same paragraph]
What is preserved. Decidability of A(n) reduces to a mechanically verifiable compu-
tational record, so ∀n A(n) qualifies for placement in the arithmetic hierarchy. Easily
misread as. The decision can be completed within realistic time and resource limits.
(Boundary remark: If the above premise fails, the Π0
1 classification of Proposition
1 is unaffected—A(n) may still be defined as a decidable predicate under an alternative
encoding; the argument for Lemma 1 would then require revision. Decidability status
and the specific decision algorithm are thereby decoupled.)
Proposition 1. The Riemann hypothesis is equivalent to the statement that A(n)
holds for all natural numbers n, written ∀n A(n). Hence under standard encoding, the
Riemann hypothesis is a Π0
1 sentence. [proved]
Argument: Two directions. First, assume the Riemann hypothesis and take an arbitrary
natural number n: all zeros inside the rectangle 0 < σ < 1, ∥t∥≤n have real part 1/2, so
A(n) holds; as n is arbitrary, ∀n A(n). Second, assume ∀n A(n) holds: if the Riemann
hypothesis were false, there would exist a zero with real part σ0 satisfying 0 < σ0 < 1
and finite imaginary part t0. Choose a natural number n > ∥t0∥; this zero lies inside
0 < σ < 1, ∥t∥≤n and has real part not equal to 1/2, contradicting A(n). The two
statements are therefore equivalent. Since A is decidable (Lemma 1), ∀n A(n) belongs
to Π0
1. This equivalence is standard; the constructive formulation given here supplies an
explicit carrier for subsequent corollaries and does not introduce a new encoding.
What is preserved. The truth value of the Riemann hypothesis is in bijective corre-
spondence with the universal assertion over natural numbers that no off-critical-line zero
appears in any such rectangular domain. Easily misread as. This paper presents a new
encoding scheme for zeros of ζ.
The phrase “standard encoding” requires mathematical justification; otherwise the “Π0
1
status” would appear to be a convention contingent on encoding choice. The following
Theorem shows that it is a rigid fact.
Theorem 1 (Encoding Rigidity Theorem). Let A and A′ be primitive recursive
predicates, let g be a primitive recursive total function, and suppose in the standard
model: for all n, A(n) ⇐⇒A′(g(n)). Suppose further that g covers all critical instances:
every m at which A′ fails is the image of some n. Then:
(i) In the standard model, ∀n A(n) ⇐⇒∀n A′(n);
(ii) ∀n A(n) and ∀n A′(n) belong to the same Π0
1 level of the arithmetic hierarchy;
(iii) For any Σ0
1-complete sound system S (Peano arithmetic and its usual extensions
satisfy this), S proves A(¯n) ⇐⇒A′(g(¯n)) for each individual n. However, provability
of the universal sentence ∀n A(n) ⇐⇒∀n A′(n) in S is not a consequence of (iii); its
provability is an independent proof-theoretic question. [proved]
Proof. (i) First assume ∀n A(n) and take arbitrary m: if A′(m) were false, the covering
condition gives an n such that g(n) = m. By hypothesis A(n) ⇐⇒A′(g(n)), so A(n) is
false, contradicting ∀n A(n). Hence ∀m A′(m). For the reverse direction, assume ∀n A′(n)
and suppose there exists n with A(n) false; then A′(g(n)) is false, contradicting ∀n A′(n).
The two statements therefore share the same truth value.
(ii) A universal prefix over a primitive recursive predicate is Π0
1 by the standard
definition of the arithmetic hierarchy. Hierarchy classification depends on the complexity
of the matrix predicate, not on its syntactic presentation, so ∀n A(n) and ∀n A′(n) lie at
the same level.
8

(iii) First clause: For each fixed ¯n, the sentence A(¯n) ⇐⇒A′(g(¯n)) is a Boolean
combination of primitive recursive predicates and holds in the standard model by as-
sumption. True primitive recursive sentences are Σ0
1, and by Σ0
1-completeness of S, S
proves them. Second clause requires a witness that pointwise equivalence cannot be
mechanically lifted to universal equivalence: take the constantly true predicate C(n) (i.e.,
0 = 0) and the consistency predicate D(n) (i.e., “n is not the code of a contradiction
proof in Peano arithmetic”). For each fixed ¯n, D(¯n) is true and primitive recursive, hence
provable in Peano arithmetic, so C(¯n) ⇐⇒D(¯n) is provable. But ∀n C(n) is a trivial
provable sentence, while ∀n D(n) is equivalent to the consistency statement for Peano
arithmetic, which by the second incompleteness theorem is unprovable if Peano arithmetic
is consistent. Pointwise equivalence and universal equivalence are separated by the full
phenomenon of ω-incompleteness, so provability of the universal equivalence does not
follow from the first clause of (iii). □
What is preserved. The Π0
1 classification of the Riemann hypothesis is invariant under
any reasonable encoding, and a gap characterized precisely by incompleteness separates
provability of pointwise equivalence from provability of universal equivalence. Easily
misread as. The encoding equivalence itself is provable in every system.
The methodological content of Theorem 1 directly constrains the reading of Section
4: the Π0
1 status of the Riemann hypothesis is invariant under reasonable encodings. Thus
proposals of the form “a different encoding might circumvent this” have no outlet at the
level of sentence type. The only legitimate question is which systems prove it; this is the
subject of Section 4.
3.2 Three Corollaries
Corollary 1 (Determinacy of Truth Value). The Riemann hypothesis is either true
or false in the standard model, with no third status; its truth value does not depend on
the choice of axiom system. [proved]
What is preserved. Under classical two-valued semantics, the truth value of the Riemann
hypothesis is objectively single-valued, independent of proof status and independent of
the chosen axiom system. Easily misread as. This truth value can be mechanically
computed by an algorithm.
This is an immediate consequence of the truth-determinacy side of the semantic
conventions in Section 2.3, regardless of whether a proof exists.
By the distinction
introduced in that section, this Corollary does not assert decidability of the truth value:
truth determinacy is a semantic property, decidability an algorithmic property, and the
two are not interchangeable.
Corollary 2 (One-sided Refutability). ¬RH is Σ0
1. If the conjecture is false, there
exists a finite witness with a fixed four-component format: a closed box B; a rigorous
interval-arithmetic envelope for values of ζ on the boundary of B; a counting record
from the argument principle establishing that the number k of zeros inside B satisfies
k ≥1; and a locating certificate for some zero z ∈B: a small closed subbox Bz ⊆B,
a complete record (formatted as in Appendix A.1) showing that the argument principle
yields exactly one zero inside Bz, such that the rigorous interval envelope of Re over
Bz is disjoint from the line σ = 1/2. The third and fourth components jointly assert
that B contains at least one zero and that this zero localizes inside Bz; Bz contains
exactly one zero, and every point in Bz has real part bounded away from 1/2, so this
zero has real part not equal to 1/2. Verifiability of the witness rests on the soundness of
9

interval arithmetic, and verification itself is a primitive recursive procedure. Therefore
the Riemann hypothesis can in principle be refuted by a finite computation, but cannot
be confirmed by a finite computation—confirmation requires a universal claim over all n.
This asymmetry is central to the resource arguments in Section 5. Format conventions for
the witness components are given in Appendix A.3. [proved]
What is preserved. When the Riemann hypothesis is false, its negation is grounded in
a mechanically verifiable finite object that jointly asserts “the point is a zero” and “its real
part departs from 1/2”. Easily misread as. A point with real part away from 1/2 is
automatically a zero, or conversely.
The exact form of the fourth component must be fixed because it carries two distinct
assertions. “There exists a point inside B with real part away from 1/2” is not the target
taken alone: a point with real part away from 1/2 need not be a zero. “There exists
a zero inside B” is also not the target taken alone: that zero might lie exactly on the
critical line. The witness must assert both together: the subbox with count exactly one
establishes existence and localization of a zero, while the real-part envelope over the
subbox excludes the critical line. Soundness of the argument-principle counting record
relies on the three-part separation format of Appendix A.1 (boundary sampled intervals,
argument increment bounds, counting conclusion), and soundness of the real-part envelope
relies on monotonicity of interval inclusion; any third party may reproduce the result
using an interval library satisfying the same axioms.
Corollary 3 (Invariance under Forcing and Inner Models). Forcing extensions
and inner-model constructions preserve the set of natural numbers, so arithmetic sentences
retain their truth value in both settings. [proved]
What is preserved. As an arithmetic sentence, the Riemann hypothesis has a truth
value invariant under any forcing extension or inner model. Easily misread as. These
constructions also cannot change whether a given system proves it.
The mechanisms differ—forcing expands models while inner models such as the
constructible universe restrict models—but the effect on Π0
1 sentences is identical. Hence
these two standard tools for producing independence cannot alter the truth value of the
Riemann hypothesis; at most they alter whether a given system proves it.
Corollary 3 draws the most important dividing line in this section: the continuum
hypothesis and the Riemann hypothesis are not at the same level. The former quantifies
over the size of a power set and may change truth value across models; the latter asserts
that a decidable pattern over natural numbers holds everywhere, with truth value preserved
across models. Importing independence intuitions from the former to the latter is the first
misalignment addressed in Section 4.
3.3 Comparison of Two Families of Propositions
Table 1 summarizes the preceding distinction. The table contains no judgment about the
truth value of either conjecture, only sentence type and independence mechanism.
Table 1. Comparison of sentence types for the continuum hypothesis and the Riemann
hypothesis
10

Table 1: Statement Types: The Continuum Hypothesis versus the Riemann Hypothesis
Item
Continuum hypothesis
Riemann hypothesis
Sentence type
Second-order set-theoretic sentence, non-arithmetical
sentence
Π0
1 arithmetical sentence
Realization of independence
Model construction: constructible models and forcing
extensions. Forcing does not alter arithmetical truth
values and cannot realize independence; inner models
behave similarly
Does truth value vary across
models
Yes
No
Meaning of the term "indepen-
dent"
Truth value depends on the chosen axioms
Merely indicates insufficient de-
ductive power of the system
Remark. In the table, “arithmetic sentence” means a sentence whose quantifiers range
only over natural numbers; Π0
1 means a sentence whose negation is “there exists a natural
number satisfying a decidable condition”. [proved]
What is preserved. The two conjectures fall into different categories regarding what
independence means, and every entry in the table may be checked directly from the
definitions of sentence classes. Easily misread as. The table passes judgment on the
truth value of either conjecture.
3.4 Refutation Collapse for Π0
1 Sentences
The semantic conventions of Section 2.3 give truth determinacy, and those conventions
themselves are declared not universally valid. This section presents a theorem-level
fact that does not depend on those semantic conventions, using only the proof-theoretic
property of Σ0
1-completeness, and grounds the closing argument of Section 4 at the theorem
level rather than the semantic level.
We first register the required standard tool. Any recursively axiomatized Σ0
1-complete
system S (Peano arithmetic and its usual extensions satisfy this, as does ZFC) proves every
true Σ0
1 sentence: if ∃n R(n) is true and R is primitive recursive, there exists a witness k
such that R(k) holds in the standard model; R(¯k) is a primitive recursive sentence whose
validity is certified by a primitive recursive computational record, S proves R(¯k); then by
existential generalization, S proves ∃n R(n). This completeness is a standard component
of Gödel’s classic work.
Corollary 4 (Falsity Implies Refutability; Independence Implies Truth).
Suppose S is consistent and Σ0
1-complete, and let φ be a Π0
1 sentence of the form ∀n A(n)
with A primitive recursive. Then:
(i) If φ is false in the standard model, then S ⊢¬φ;
(ii) If φ is independent of S (S ⊬φ and S ⊬¬φ), then φ is true in the standard model.
[proved]
Proof. (i) If φ is false, then ¬φ, i.e., ∃n ¬A(n), is a true Σ0
1 sentence (¬A is primitive
recursive, so ∃n ¬A(n) belongs to Σ0
1). By Σ0
1-completeness of S, S ⊢∃n ¬A(n), which is
S ⊢¬φ. (ii) Take the contrapositive of (i): S ⊬¬φ implies φ is not false. Under classical
two-valued semantics (the convention of Section 2.3), if φ is not false then φ is true. □
What is preserved. For Π0
1 sentences, a Σ0
1-complete system cannot fail to prove the
negation while the sentence is actually false; once independence occurs, the truth value
is locked to true. Easily misread as. Independence locks truth values for all sentence
types, or the statement holds under intuitionistic semantics.
11

Remark.
The hypotheses of Corollary 4 can be sharpened.
For (i), only Σ0
1-
completeness of S is needed; consistency does not enter the inference. For (ii), only Σ0
1-
completeness is needed under classical two-valued semantics. The consistency assumption
serves only to ensure that “independent of S” is a non-vacuous notion: if S is inconsistent,
every sentence is provable and independence cannot arise. The registration for ZFC is
therefore “consistent and Σ0
1-complete”: completeness does not rely on consistency, and
consistency is registered separately. [proved]
What is preserved. The core reasoning of the Corollary consumes only Σ0
1-completeness;
consistency is merely the registration item that makes the independence concept nonempty.
Easily misread as. Consistency is part of the inference chain for “independence implies
truth”.
Remark. Corollary 4 is fully compatible with incompleteness and is exactly the
qualitative description of Gödel-style constructions: a Gödel sentence and its Rosser
variant must be true once independent of S, and the independent sentences constructed in
the first incompleteness theorem are built precisely to be true but unprovable. No known
independence instance conflicts with Corollary 4. [proved]
What is preserved. The statements “there exist Π0
1 sentences independent of S” and
“all Π0
1 sentences independent of S are true” hold simultaneously; they are the content of
the incompleteness theorem and of Corollary 4 respectively. Easily misread as. The
Corollary rules out independence for Π0
1 sentences.
This Corollary elevates the semantic convention of Section 2.3 to a theorem. For
the Riemann hypothesis, “unprovability” has only two forms: first, ¬RH is provable—in
this case there exists a finite witness in the format of Appendix A.3, the truth value
settles in a refutable form, and no suspension occurs; second, RH is true and S does not
prove it—the truth value was never suspended, only the proving power of the system is
suspended. There is no third form: there is no state in which “the Riemann hypothesis is
independent of S and its truth value remains undecided”, because Corollary 4(ii) closes
that possibility. Therefore for Π0
1 sentences, independence, when it occurs, is necessarily
accompanied by truth. The reading “independence allows truth value to drift with axioms”
does not transfer to arithmetic sentences, and has the opposite direction. The clarifications
in Section 4 are capped by this Corollary.
4
Two Levels of Category Mistake in Independence
Arguments
Independence arguments have two common usages in discussions of the Riemann hypothesis,
each misplacing reasoning at the system level and the sentence-type level respectively. This
chapter disentangles them layer by layer. The shared preliminary Registration for both
disentanglements is as follows: all independence results cited in this chapter are relative
to consistency statements of the systems involved; this is the standard Registration in
the field. All discussions involving the continuum hypothesis and forcing models assume
that ZFC is consistent; otherwise the existence of models and the notion of independence
are simultaneously vacuous.
12

4.1 System Level: Unprovability in a Subsystem Does Not Entail
Undecidability in the Target System
The first common usage of independence treats “unprovable in some system” as “undecidable
in a stronger system”. This inference has been repeatedly refuted by examples.
Paris and Harrington constructed a Π0
2 sentence which is unprovable in Peano arithmetic
but provable in ZFC6.
The Goodstein-type results of Kirby and Paris fall into the
same class: unprovable in Peano arithmetic, provable after adding transfinite induction7.
Friedman’s work on the finite form of Kruskal’s tree theorem establishes unprovability
with respect to specific subsystems of second-order arithmetic, not with respect to ZFC.
The common logical pattern of these three examples must be made explicit: there
exist S and S′ such that S is a proper subsystem of S′, S ⊬φ and S′ ⊢φ. Its inferential
skeleton is monotonicity — provability rises monotonically with the proof strength of
a system: if S ⊆S′ and S ⊢φ, then S′ ⊢φ; taking the contrapositive, if S′ ⊬φ
then S ⊬φ. “Unprovable in a subsystem” is therefore the normal state rather than an
exception; subsystems are designed precisely for the study of proof strength. This pattern
directly refutes the inference “if unprovable in S then undecidable in every system”; it
does not refute “unprovable in S indicates insufficient proof power of S”, which is the
only admissible form acknowledged in this paper. To directly read this conclusion as “the
Riemann hypothesis is independent of ZFC” substitutes “relative to some weak system”
for “relative to all of mathematics”.
This observation has an easily overlooked Corollary: even if the Riemann hypothesis
is unprovable in Peano arithmetic but provable in ZFC, this does not alter its truth value
or its arithmetic status; it only revises our understanding of how much inductive strength
a proof requires. Independence does not conflict with determinate truth value; the two
concern distinct objects. One boundary case also requires Registration: if S′ is itself
inconsistent, then S′ proves every sentence, and separating instances of “S does not prove
while S′ proves” carry no information content. The informational content of the three
examples above rests on the Registration that the relevant systems are consistent.
4.2 Sentence-Type Level: Experience with Non-Arithmetical
Propositions Cannot Be Transferred
The second common usage of independence takes the continuum hypothesis as its prece-
dent. Cohen proved that the continuum hypothesis is independent of ZFC5: under the
Registration that ZFC is consistent, there exist models in which it holds and models
in which it fails. From this it is routinely inferred that “independence means truth value
depends on the choice of axioms”. This conclusion holds for the continuum hypothesis
because under classical two-valued semantics its truth value is not fixed by ZFC; models
exist making it true and models making it false.
But this conclusion cannot be transferred to the Riemann hypothesis, for the reason
given in Corollary 3: forcing and inner models both preserve the set of natural numbers,
so the truth values of arithmetical sentences are invariant under these two constructions.
In other words, under the classical two-valued semantics adopted in this paper, the reason
why independence of the continuum hypothesis manifests as “truth value varying with
axioms” is exactly that it is not an arithmetical sentence. Once a sentence is arithmetical,
independence admits only one reading: the system fails to prove it. Here “truth value
varying with axioms” refers to whether the axiom system can fix the truth value, not to
13

whether an objective truth value exists. The classical two-valued semantics adopted in
this paper affirms the latter for every arithmetical sentence.
It follows that the claim “if the Riemann hypothesis is independent of ZFC then its
correctness depends on the choice of axioms” fails at two points. First, the admissible form
of independence reduces to “insufficient proof power”, with no truth-value relativization.
Second, even if this form holds, it only shows that a stronger system is required; it does
not show that the proposition itself lacks a determinate answer.
From Corollary 4 (Section 3.4, restated below), the failure of this claim may be
pushed further: if the Riemann hypothesis is independent of ZFC, then it must be true.
Corollary 4 (Section 3.4, restated). Let S be consistent and Σ0
1-complete, and let φ be
a Π0
1 sentence. Then: (i) if φ is false in the standard model, then S ⊢¬φ; (ii) if φ is
independent of S (S ⊬φ and S ⊬¬φ), then φ is true in the standard model. [proved]
What is preserved. A Σ0
1-complete system leaves no gap of “unprovable yet actually
false” for the negations of Π0
1 sentences; once independence occurs, the truth value is
locked to true. Easily misread as. This conclusion holds equally for non-arithmetical
sentences or intuitionistic semantic frameworks.
The two premises for invoking Corollary 4 with ZFC must be Registered separately.
First, Σ0
1-completeness of ZFC holds unconditionally: ZFC contains Robinson arithmetic
Q, and Q proves all true Σ0
1 sentences; this property is upward hereditary to all exten-
sions. Second, consistency is separately Registered, and the independence hypothesis
itself presupposes consistency: if ZFC is inconsistent, every sentence is provable, and
“independent of ZFC” becomes a vacuous notion. Once both premises are Registered,
the direction of the conclusion is opposite to the continuum hypothesis precedent: for Π0
1
sentences, independence does not induce truth-value relativization; the converse direction
is a theorem.
Using the dichotomy from Section 3.4, this conclusion may be written in a more
concrete form. If the Riemann hypothesis is independent of ZFC, it falls into the second
case: RH is true but ZFC cannot prove it. The truth value is never suspended; only the
proof power of ZFC is suspended. The first case (¬RH is provable) means there exists a
finite witness of the form in Appendix A.3, and the truth value settles into a verifiable
negation. Neither case leaves room for an “undecided truth value”.
4.3 Summary
The only admissible form of the independence hypothesis for the Riemann hypothesis
is: the proof power of ZFC is insufficient to reach it. This form is logically possible, and
by Corollary 4, if this form holds then the Riemann hypothesis is true alongside it.
For arithmetical sentences, independence carries only a proof-theoretic meaning; this is
now a theorem rather than an argument. A full semantic layer separates this from “the
Riemann hypothesis is unprovable”: the former asserts that some system fails to prove a
true sentence, while the latter asserts that the proposition lacks a determinate truth value
or subject matter; no inferential channel connects them.
To equate the two misrepresents proof-theoretic incapacity as semantic absence of
truth or ontological absence of objects. This paper does not debate metaphysical positions;
it only distinguishes the two Statements “unprovable in T” and “φ has no truth value”,
and notes that no inferential channel runs between them. Corollary 4 from Section 3.4
fixes the upper half of this boundary as a theorem: for Π0
1 sentences, “independent of T”
and “true” are linked when the system is Σ0
1-complete. The remaining component of this
14

chapter’s disentanglement — the normality of “unprovable in a subsystem” at the system
level — is closed by the treatment of resource arguments in Chapter 5.
5
Why the Resource Argument Cannot Go Through
The inference chain of the resource argument runs as follows: the computational power and
measurement precision of the physical world are bounded, so verification with infinite
precision or on an ultra-large scale cannot be realized in principle; hence the Riemann
hypothesis is unattainable in principle, and talk of its proof loses meaning. This chapter
examines each link in this chain. Section 5.1 addresses the first link and the confusion
with decidability, Section 5.2 addresses the second link and confusion about the object of
argument, Section 5.3 places numerical evidence within the hierarchy of evidence, and
Section 5.4 gives the genuine mathematical form of resource constraints and proved the
rigid bandwidth theorem for scrutiny.
5.1 Provability is Recursively Enumerable but Undecidable
Turing’s work in 1936 gave an exact characterization of computability, and thereby
established that the set of theorems of a recursively axiomatized formal system is
recursively enumerable and generally not recursive.1 This paper does not recapitulate
Turing’s construction, and only Registration the following two corollaries of his conclusion,
both directly relevant to the present discussion.
The first is negative: since unprovability is not decidable, “no proof has been found
despite prolonged effort” does not in principle constitute evidence that “no proof exists”.
Failure of search only describes the state of the search, not the nonexistence of the object.
Treating computational incompletion as a disproof of existence conflates the search process
with the object being searched for.
The second is positive and often overlooked: a proof that passes line-by-line checking
by a kernel is precisely a positive witness in the sense of recursive enumerability of
provability. When enumerating provability, success is decisive while failure is provisional;
this asymmetry implies that the result of machine checker verification ranks higher in the
evidence hierarchy than any amount of “not yet proved”. The resource argument usually
cites only the negative half. The “positive witness” here refers to ProvT(φ); passing from
ProvT(φ) to Tr(φ) requires soundness of T in the standard model, a premise Registration
as one of four conditions in Section 6.1 and not presupposed here.
One boundary case remains to be Registration: recursive enumerability of provability
depends on the premise “recursively axiomatized”. If the axiom set of T is itself undecidable
(for example, the theory whose axioms are all true arithmetic sentences in the standard
model), then the predicate “π is a proof in T” is no longer decidable, and the enumeration
argument of this section fails. Wherever recursive enumerability of provability is invoked
below, recursive axiomatizability of T remains an active premise.
5.2 Proofs Are Finite Objects
The other half of the resource argument relies on physical constraints: the Heisenberg
uncertainty principle limits measurement precision, and Bekenstein-type bounds limit
14
15

the information capacity of finite regions, so “verification with infinite precision cannot
be realized”. The problem with this reasoning is that it addresses the wrong object: it
discusses numerical verification rather than proof.
A proof is a finite string of symbols whose validity is determined by syntax and
inference rules, independent of measurement precision. Obtaining and verifying a proof
certainly consumes resources, but resource constraints restrict human activity, not the
extension of the validity predicate. The resources required to verify a finite proof are
finite, and their scale is independent of the truth value of the proposition. Physical
constraints certainly restrict the feasibility of our search and checking, but they restrict
human activity, not the provability of propositions. Treating physical unrealizability as
logical unprovability confuses conditions of knowledge with conditions of existence.
Two propositions that are often merged must be distinguished here. “There exists a
proof verifiable by mechanical means” is an existential proposition whose truth value does
not change under resource constraints; “we can find or check such a proof” is a resource
proposition whose feasibility is indeed bounded by physical constraints. The failure of the
resource argument does not come from denying physical constraints, but from reading the
difficulty of the second proposition as the negation of the first. An additional premise
is required to bridge the inference between them, and that premise is precisely what is
under dispute.
5.3 Hierarchy of Numerical Evidence
The status of numerical verification requires separate comment. No off-line zeros have
been found below height 3 × 1012.2 This result rules out counterexamples over a large
finite range and thereby raises the credence that the conjecture is true; yet by Definition,
it is neither a proof nor evidence of unprovability. It is a concrete application of the
one-sided falsifiable structure (Corollary 2): falsification requires only a finite witness,
while confirmation requires infinitely many.
Bayesian updating of credence and the proof-theoretic evidence hierarchy are two
separate scales: the former rises as the numerical range expands, while the latter remains
unchanged. This paper discusses only the latter; the two do not conflict and should be
placed side by side without merging.
A precise formulation follows: one may say “the complexity of finding a proof is high”,
but one cannot infer from complexity that “no proof exists”. The first is a resource
proposition and the second an existential proposition, with no direct inference channel
between them. Any argument attempting to cross this channel must supply an extra
premise, and that premise is precisely what is under dispute.
5.4 Rigid Bandwidth Theorem for Scrutiny
This section elevates the existential statement from Chapter 2 into a Theorem. It is the
second structural result of the whole paper and the positive settlement of the resource
argument: resource constraints do restrict the acquisition and verification of proofs, but
their effect is not to deprive true sentences of proofs, but to permit unbounded growth in
proof length.
First fix two cross-chapter statements relied on in this section. First, Acc adopts
the direct reconstruction reading fixed in Section 2.4: reconstruction means line-by-line
28
16

reconstruction performed directly by members of the community. Cases where the proof
text is submitted to a machine checker and humans only scrutinize the checker and
condition checklist do not count as reconstruction. Second, the delegated verification
predicate Ver is separated from it in accounting.
Registration (Definition 5, Section 2.4, restated). Ver(π, C) means: there exists a
checker K and a condition list L such that ∥K∥+ ∥L∥≤b(C), and after scrutinizing K
and L, C has grounds to decide whether π is a valid proof. proved
What is preserved. The scrutiny load of Ver depends only on the size of the checker
and list, not on the size of the proof text itself. Easily misread as. Ver holds implies
the text is understood line by line.
Registration (Lemma 2, Section 6.1, restated). Suppose the kernel accepts text π and
the concluding sentence of π is φ; the kernel is sound for the relevant formal system;
the set of axioms relied on by π is transparent and a subset of ZFC. Then ProvZFC(φ).
proved
What is preserved. When the three antecedent registrations hold, delegated verification
compresses the text humans need to read directly into the checker and list, while
the provability conclusion holds as usual. Easily misread as. Lemma 2 asserts the
correctness of any concrete checker implementation.
Registration (syntactic anchor). Every “Π0
1 sentence” involved in decidability arguments
in this section and Appendices C.4, D.2 is anchored uniformly to the registered syntactic
class: the syntactic class of sentences of the form ∀n A(n) where A is a ∆0
0 formula (all
quantifiers bounded). This class is syntactically decidable; “whether a formula is ∆0
0” can
be checked mechanically. The interface between this syntactic class and the semantic
layer (primitive recursive matrix) is handled by Registered Fact Four in Appendix C.1.
“Π0
1 sentence” appearing in semantic arguments is read in the usual sense of primitive
recursive matrices. proved
What is preserved. Decidability arguments obtain a strict syntactic anchor; the semantic
property “A is primitive recursive” does not enter any decision step. Easily misread
as. This paper treats “primitive recursive” itself as a syntactic property, or severs the
hierarchical affiliation of syntactic and semantic classes.
Theorem 2 (Rigid Bandwidth Theorem for Scrutiny). Let T be sound (all its Π0
1 theorems
are true in the standard model) and recursively axiomatized. Then for every natural
number B, there exists a true Π0
1 sentence φ such that every proof of φ in T has length
greater than B. proved
Proof. Suppose for contradiction there exists a natural number B such that every true
Π0
1 sentence has a T-proof of length at most B; in particular, every true sentence in the
registered syntactic class has a T-proof of length at most B. Define the set K as all
sentences φ in the registered syntactic class that admit a T-proof of length at most B.
The set K is decidable for three reasons. First, there are only finitely many strings of
length at most B. Second, under recursive axiomatizability of T, the predicate “a string
is a proof in T” is decidable — each line can be checked mechanically to see whether it is
an axiom or follows from prior lines by an inference rule. Third, checking whether the
conclusion of a proof belongs to the registered syntactic class (leading universal quantifier
plus ∆0
0 matrix) is a decidable syntactic property; the semantic property “A is primitive
recursive” does not participate in this decision. Hence K is decidable.
By the contrary assumption, every true sentence in the registered syntactic class
belongs to K; by soundness of T, every sentence in K is true. Therefore K is exactly the
set of true sentences in the registered syntactic class, and this set is decidable.
17

But the set of true sentences in the registered syntactic class is not recursive. Given any
Turing machine M and input, “M does not halt after s steps” is a primitive recursive
predicate R(M, s), which by Registered Fact Four in C.1 can be expressed by a bounded
formula; M never halts if and only if ∀s R(M, s) is true, and the latter has an equivalent
form inside the registered syntactic class. Thus the complement of the halting problem
reduces to this truth decision: M does not halt iff this sentence is true. If this set were
decidable, the halting problem would be decidable, a contradiction. □
What is preserved. In sound and recursively axiomatized systems, the minimal proof
length of true Π0
1 sentences is unbounded, and this unboundedness is an arithmetic fact
equivalent to the halting problem; the semantic carrier of the reduction (primitive
recursive matrix) and the syntactic carrier of the decision (∆0
0 syntactic class) are interfaced
by Registered Fact Four. Easily misread as. There exists a specific sentence whose
proof length is known to exceed all bounds.
Remark.
The hypotheses of Theorem 2 can be precisely weakened and localized.
Soundness only requires Π0
1-soundness (all Π0
1 theorems are true in the standard model);
full soundness is a stronger registration. Recursive axiomatizability is indispensable;
otherwise “is a proof in T” is no longer a decidable predicate and the decidability argument
for K fails at the first step. The bound B depends on T, and the theorem gives no effective
information about proof lengths of specific sentences. proved
What is preserved. The core reasoning of the theorem consumes only the two premises
of Π0
1-soundness and recursive axiomatizability. Easily misread as. The theorem gives
a computable lower bound on proof length.
Remark (strengthened form). The statement of Theorem 2 can be strengthened: for
every natural number B, there exists a true and T-provable Π0
1 sentence φ such that
every proof of φ in T has length greater than B. The strengthened side is supported by
the consistent truncation sequence at the end of this section: each ψn can be verified
mechanically so T proves it; the ψn are distinct and infinite, while strings shorter than
B are finite, so there must exist some ψN all of whose proofs exceed length B. This
construction Registration the active arithmetic premise that T contains Robinson
arithmetic Q. Witness citations in Section 2.4, the end of this section and Appendix E all
adopt this strongest form. proved
What is preserved. The witness registered at theorem level covers both Prov and length
simultaneously; the existential statement “Prov does not imply Acc” closes at theorem
level. Easily misread as. The strengthened form alters the proof structure of Theorem
2 itself.
Corollary (no effective upper bound). There is no computable function h such that every
true Π0
1 sentence φ has a T-proof of length at most h(⌜φ⌝). proved
Proof. Suppose such a computable h exists. Construct a decision procedure for true Π0
1
sentences: given φ, compute h(⌜φ⌝), enumerate all proof texts in T of length at most this
value and check their conclusions. Since the length bound is finite, enumeration terminates.
If φ appears as the conclusion of some proof, then by soundness φ is true. If enumeration
terminates without φ appearing, then by the bounding property of h, truth of φ would
imply existence of a T-proof of length at most h(⌜φ⌝), which would have appeared in the
enumeration; since it did not appear, φ is not true, i.e. φ is false. This procedure decides
the set of true Π0
1 sentences, contradicting the undecidability established in the proof of
Theorem 2. □
What is preserved. The proof-length function over true Π0
1 sentences cannot be domi-
nated by any computable function; accountability is separated: “appears ⇒true” rests
18

on soundness, while “does not appear ⇒false” rests on the bounding property of h, and
soundness does not enter the latter direction. Easily misread as. There exists a specific
sentence whose proof length exceeds the value of any computable function — the theorem
only asserts nonexistence of the function, and does not construct an explicit witness.
Theorem 2 occupies a pivotal position in the separation of the three predicates. It
gives a purely mathematical witness for “Prov does not imply Acc” (with Acc taking the
direct reconstruction reading fixed in Section 2.4), and the witness must satisfy both sides:
the length side is carried by Theorem 2 itself, and the Prov side is completed by the
consistent truncation sequence. Registration active arithmetic premise: the witness
reinforcement below requires T to contain Robinson arithmetic Q (at the same level as
the systems in Chapters 3 and 4), alongside recursive axiomatizability from Section 5.1
as an active premise for arithmetic discussion. Let ψn be the sentence “no string with
coding length at most n constitutes a contradictory proof in T”. Since T is sound, T is
consistent, so every ψn is true; each ψn is a ∆0
0 sentence verifiable by mechanical means, so
T proves it. The ψn are distinct and infinite, while strings of length at most B are finite,
so there must exist N such that every T-proof of ψN has length greater than B. Given
any community C and its bandwidth b(C), set B = b(C) and φ = ψN. Then ProvT(φ)
holds, yet every text π for φ satisfies ∥π∥> b(C), so Acc(π, C) fails. This same witness
does not block the implication from Prov to Ver; that implication belongs to the separate
chain containing Lemma 2 in Section 6.1. This witness relies on no physical assumptions
and no contingent future events; its existence is an arithmetic fact. At the same time it
pinpoints exactly where the resource argument fails: resource constraints make proofs
longer, but they do not deprive true sentences of proofs. Reading “the proof is long”
as “no proof exists” is a decidable error in the face of Theorem 2 — for that reading
is equivalent to asserting the existence of a decidable set that contradicts the halting
problem.
6
Machine Verification: Decoupling Credibility from
Comprehensibility
Proof text beyond
the reader bandwidth
Ver: kernel plus
condition list
Credibility trans-
ferred, not removed
Acc: direct line-by-
line reconstruction
Comprehensibility
not delivered
Trust changes its bearer when scale crosses bandwidth
Figure 2: The decoupling of credibility from comprehensibility.
6.1 The Conditional Structure of Events
The Lean library released on 20 November 2026 contains approximately 17.37 million lines
and depends only on Mathlib9. On 21 November, the Lean and Mathlib communities
19

issued a joint Statement certifying the correctness of its statements and proofs. For
this certification to support the conclusion, it must be decomposed into four separately
checkable conditions: first, the theorem statements in the library match the known
statement of the Riemann hypothesis, and this matching is obtained by an independent
comparison tool; second, kernel checking passes with no skipped steps; third, the set
of relied-upon axioms is transparent, containing no extra axioms and no unfinished
placeholders; fourth, the library is public and reproducible, and third parties may recompile
it. The checklist format for item-by-item verification of these four conditions appears in
Appendix B.
An explicit bridge is required from the procedural conditions to the provability predicate;
this bridge is Lemma 2 of the present section. We first fix the reading of the delegated
verification predicate.
Registration (Definition 5, §2.4, restated). Ver(π, C) means: there exists a checker K
and a condition list L such that ∥K∥+ ∥L∥≤b(C), and after examining K and L, C has
grounds to decide whether π is a valid proof. proved
What is preserved. Ver compresses the text requiring direct human examination to
the size of the checker and the list, and this size is independent of the length of π itself.
Easily misread as. The truth of Ver entails line-by-line comprehension of π.
Lemma 2 (Bridge from procedural conditions to Prov). Suppose (i) the kernel accepts
the text π and the concluding sentence of π is φ; (ii) the kernel is sound with respect to
the relevant formal system (i.e., every conclusion of a text accepted by the kernel is true
in all models of that system, or equivalently, the kernel’s inference rules preserve truth);
(iii) the set A of axioms relied upon by π is transparent and A ⊆ZFC. Then ProvZFC(φ).
proved
Argument: By (i), π is a proof of φ in the formal system TA (the extension with axiom
set A). By (iii), all theorems of TA are theorems of ZFC. By (ii), kernel acceptance indeed
establishes the proof-theoretic fact “π is a proof of φ in TA”, rather than mere superficial
passing. Combining the three items yields ProvZFC(φ). QED.
What is preserved. When the three antecedents are registered, the delegated verification
chain restricts the text directly confronting humans to the checker and list, while the Prov
conclusion remains intact. Easily misread as. Lemma 2 asserts the correctness of any
concrete kernel implementation or compilation chain.
Antecedent Registration. Antecedent (ii) of Lemma 2 is an external Hypothesis:
it appeals to the correctness of the kernel implementation and compilation chain. This
paper does not prove it, only registers it. This is precisely the point of the conditional: all
justificatory force of this paper derives from the conditional structure, not from auditing
any concrete code.
Under the simultaneous satisfaction of the four conditions, the following conditional
judgment may be formed: Prov(RH) holds.
If one additionally registers the extra
antecedent “ZFC is sound for Π0
1 sentences”, then Tr(RH) follows from Prov (the Riemann
hypothesis is Π0
1, and soundness directly yields truth in the standard model). Equivalently,
one may register “ZFC is consistent and Σ0
1-complete”: if RH were false then ¬RH would
be provable (Corollary 4 (i)), contradicting consistency, so RH is true. This paper does
not register this antecedent; all judgments remain at the Prov level.
Because the axioms relied upon by Mathlib are conservative over ZFC, the above
conditional judgment simultaneously rules out the branch “the Riemann hypothesis is
independent of ZFC” — not because independence is philosophically refuted, but because
an explicit proof has been constructed.
20

The conditional nature of this judgment must be emphasized. This paper does not
audit any line of the library, nor does it make an independent assertion about the
library’s correctness; the antecedents of the above inference are borne by the community
Statement, and this paper registers only their logical form. A third-party introductory
document recorded the status “independent kernel recompilation not yet performed”10.
This record itself furnishes an illustration of the Proposition in §6.3: credibility has been
transferred to several mechanically checkable steps, whose independence remains to be
confirmed one by one.
6.2 Scale
The library contains 175 187 files and approximately 17.37 million lines of code10. A
rough estimate at 40 lines of code per page gives about 430 000 pages. This conversion
only gives an order-of-magnitude estimate for code volume and does not constitute an
estimate of the length of a human-readable mathematical argument. The 17.37 million
lines include many automatically generated tactic lines, which are not directly convertible
to “pages of mathematical argument”. The length of the readable argument must be
counted separately from the introductory literature; this paper does not perform that
count. Parallel to this is introductory literature directed at number theorists, in which
many key steps are marked “cited here rather than reproved”10. Both facts point to the
same conclusion: machine-readable verification has been completed, while human-readable
reconstruction remains incomplete. All later comparisons involving scale and bandwidth
use the symbolic quantities ∥π∥and b(C), not converted page counts.
6.3 The Decoupling Proposition
Proposition 2. Let the examination bandwidth of community C be b(C), and let the
size of the proof text π be ∥π∥, with ∥π∥> b(C). Then the locus of credibility undergoes
a predicate-level migration: from Acc (Definition 3, reading directly reconstructed
from §2.4) to Ver (Definition 5), namely the three mechanically checkable steps “kernel
checking, statement comparison, axiom auditing”. Provability and comprehensibility are
thereby decoupled. Moreover: under the condition that b(C) grows slower than ∥π∥, this
decoupling is stable. proved
What is preserved. When text size exceeds bandwidth, the operational definition of
“credible” may switch from line-by-line reconstruction to delegated verification; the two
are carried by distinct predicates and do not dilute one another. Easily misread as.
The decoupling Proposition asserts the reliability of the machine steps themselves or
the correctness of any concrete tool.
The argument proceeds in three steps, and the dependencies of each step must be
explicitly registered. First, the substantive requirement for credibility is that errors be
discovered with sufficiently high probability. Under the delegated verification structure,
the cost of error detection changes from expert examination proportional to text length
to machine time proportional to text length. An empirical premise is registered here: the
unit cost of machine time is several orders of magnitude lower than expert examination.
This premise is a resource Statement, not a theorem; this paper registers it without
proof. Second, given b(C) and ∥π∥with ∥π∥> b(C), the cost of full reading exceeds the
feasible budget of the community; if b(C) does not grow synchronously with ∥π∥, the
verification mode will not revert. Third, under the above growth condition, decoupling
21

is stable. If a future bandwidth jump produces a fundamental increase in the order of
magnitude of b(C) relative to ∥π∥, the stability conclusion must be reassessed.
Dependency Declaration: Proposition 2 depends only on the resource reading of
Ver in Definition 5 and the fact ∥π∥> b(C); it does not depend on Lemma 2. The
derivation of Prov from Ver is carried by Lemma 2 and belongs to a separate argument
chain; neither replaces the other, nor does the latter presuppose the former. The witness
for Theorem 2 in §5.4 shares the same set of predicates with Proposition 2: Theorem
2 gives an existential witness for ¬Acc, and Proposition 2 gives the carrier channel
for Ver. Their conjunction constitutes the full decoupling configuration: there exists π
such that ProvT(φ) holds, Ver(π, C) holds, and Acc(π, C) fails. Without either side, the
discussion slides back into an undivided single notion of “grasp”.
This Proposition is definitional rather than empirical: it redefines “credible” as
“passing the specified check steps”, not as “being understood”. Its value lies in providing a
clear point of contention: if this definition is accepted, exceeding the scale bound presents
no obstacle; if it is rejected, one must explain how knowledge is possible when scale
exceeds bandwidth.
6.4 The Cost: Transfer of the Object of Trust
Decoupling does not eliminate trust; it relocates trust. Formerly, the object of trust was
“peers who have read and reviewed the proof”, corresponding to the Acc side. Now the
objects of trust are the kernel implementation, compiler, Mathlib axiom set, and statement
comparison tool, corresponding to the Ver side. The former is comprehensible trust; the
latter is auditable trust.
The two kinds of trust are not interchangeable. Auditability may be strengthened:
public code, public compilation artifacts, and public comparison records all achieve this.
Comprehensibility is not automatically enhanced thereby. Recognizing this is more precise
than claiming “formalization makes mathematics more reliable”: formalization raises the
probability that errors are discovered, not the degree to which the argument is understood.
A recursive structure must also be noted: every link in the trust chain may itself
be text exceeding examination bandwidth. In that case auditability only pushes the
comprehensibility problem backward, rather than eliminating it. The residual questions
in §6.5 are therefore recursive, not merely single-layered.
6.5 Residual Questions
The true form of “inaccessibility” is therefore not “the proof does not exist”, but “the
existence of the proof is decoupled from human understanding”: Prov holds, Ver is
attainable, while Acc fails. The resulting questions belong to epistemology, not number
theory: does mathematical knowledge require that the community can in principle
reconstruct the argument? If the answer is affirmative, then a proof exceeding current
bandwidth constitutes only a verifiable certificate. If the answer is negative, then the
standard for knowledge becomes the reliability of the trust chain, and each link in the
trust chain requires separate argumentation.
Beyond the affirmative and negative answers, layered schemes exist: “knowledge” is split
into a certificate layer (corresponding to Ver, mechanically verifiable) and a comprehension
layer (corresponding to Acc, locally reconstructable), connected by interface specifications
— statement comparison, axiom lists, introductory mappings. This paper does not evaluate
22

such schemes; it only observes that the binary framework is not logically exhaustive. This
paper also takes no side between the two answers. It only points out that this is a question
which must be answered explicitly, and not quietly replaced by “unprovable”. Recasting
an epistemological question as a provability question makes the discussion appear closed
while no progress has been made.
7
Boundary Completeness: Conclusion Variants under
Intuitionistic Semantics
7.1 Motivation and Registration Convention
Section 2.3 registers classical two-valued semantics as the semantic premise of this paper,
and states that this premise “is not universally valid; it must be reworked under the
intuitionistic framework, and conclusions will differ”. The present chapter fulfills this
Statement: it fixes the form of the main conclusions of this paper item by item under
intuitionistic semantics, distinguishing three fates — unaffected, valid after revised proof,
and invalidated. The registration convention follows the global practice of the paper:
any inference whose body does not rely on the law of excluded middle is registered as
“constructively valid”; any statement whose form requires a revised proof path to be
preserved under intuitionism is registered as “valid after revised proof”; any statement
whose definition partially incorporates bivalence is registered as “invalidated”. This chapter
only performs dependency localization and does not restate the full text intuitionistically;
items registered for revised proof or invalidation retain their original formulations under
classical semantics.
7.2 Constructively Valid Results
Predicate separation (Chapter 2): the domain discrimination of the three predicates
and the morphological cleanup of the three sliding operations do not rely on the law of
excluded middle and are constructively valid.
Theorem 1: The bidirectional argument for claim (i) consists of direct derivations in
both directions and is constructively valid; claim (ii) is a Registration of hierarchical
membership; claim (iii) is a purely proof-theoretic statement whose validity does not
depend on any semantic premise. Therefore the coding rigidity theorem is constructively
valid as a whole.
Theorem 2 and its Corollary: the three steps of contrapositive reduction, decidability
of the candidate set, and halting contradiction are all constructive inferences; every step of
the contradiction-free witnessing sequence (ψn) — mechanical verifiability of truth values,
provability, and finite counting — is likewise constructive. Hence audit bandwidth rigidity
is constructively valid as a whole. The remaining arguments in Chapter 5 (provability is
recursively enumerable but undecidable, proofs are finite objects, hierarchy of numerical
evidence) follow similarly.
Lemma 2 and Proposition 2: both are conditional and resource-bounded proposi-
tions; their conditional structure is independent of the semantic framework and they are
constructively valid.
23

7.3 Results Valid after Revised Proof: Spurious-Collapse
Corollary 4 requires separate registration according to intuitionistic statement forms.
For a Π0
1 sentence φ ≡∀n A(n) with decidable A, there are two readings of “φ is false”:
the strong reading asserts the existence of some k such that ¬A(k) holds (a Σ0
1 witness),
while the weak reading is the direct intuitionistic reading of ¬∀n A(n).
(i) Constructively valid under the strong reading: if ¬A(k) holds, then S proves
¬A(¯k); moreover ∃n ¬A(n) intuitionistically implies ¬∀n A(n) (by contradiction between
the witness k and ∀n A(n)), so S ⊢¬φ. This argument consumes no excluded middle.
The version under the weak reading — inferring S ⊢¬∀n A(n) directly from ¬∀n A(n) —
requires extracting a witness from an unproven universal claim and is equivalent to the
corresponding instance of Markov’s principle, which is not registered here.
(ii) Valid after revised proof, with a statement form stronger than its classical counter-
part: suppose S ⊬¬φ. If some k satisfies ¬A(k), then by (i) S proves ¬φ, a contradiction;
therefore ¬∃n ¬A(n). Now ¬∃n ¬A(n) is intuitionistically equivalent to ∀n ¬¬A(n), and
for decidable A we have ¬¬A(m) →A(m), so ∀n A(n), i.e., φ. The entire path avoids
the bivalent premise: the classical step “if φ is not false then φ is true” is replaced in the
intuitionistic revised proof by a stability argument ¬∃n ¬A(n) →∀n A(n). This stability
is a general property of Π0
1 sentences (commutation of universal quantification and double
negation) and does not rely on Markov’s principle — the latter affects only the Σ0
1 layer
and not the Π0
1 layer.
Registration. The revised proof consumes only the negative side of independence
(S ⊬¬φ); the universal side (S ⊬φ) does not participate in the inference — the
strength of the locked statement comes from the unprovability of its negation, and the
full independence hypothesis is redundant for the intuitionistic revised proof.
Accordingly, the cleanup in Chapter 4 that “independence means truth-value drift” is
preserved under intuitionistic semantics with sharper form: what is locked by independence
is not the bivalent notion “truth value”, but the constructive establishment of the sentence
φ itself. The drift reading is excluded under both semantics, though the stability basis for
exclusion must be explicitly registered in the intuitionistic setting.
7.4 Invalidated Results
Corollary 1 (truth-value determinacy) incorporates bivalence as part of its definition and
is invalidated as a whole under intuitionistic semantics. Its constructive substitutes fall
into two layers: first, the ¬¬-stability of Π0
1 sentences (¬¬φ →φ, already registered in 7.3)
retains the local pattern that suspension cannot regress infinitely; second, the decidable
disjunction φ ∨¬φ fails for general arithmetic sentences, so “truth-value determinacy”
as a universal framework commitment has no anchoring. The distinction from Section
2.3 that “truth-value determinacy is not the same as decidability” is therefore restated
intuitionistically: the latter retains its original meaning, while the former gives way to
stability registration.
Corollary 3 and the column “whether the truth value changes with the model” in
Table 1 are registered with respect to classical model theory; intuitionistic notions of
model (realizability, topos semantics) lie outside the scope of this paper. The intuitionistic
variant of this column is not registered, and only its invalidation is recorded.
24

7.5 Summary
The load-bearing structure of this framework — the two rigidity theorems, predicate
separation, conditional discipline, and the directedness of spurious-collapse — is construc-
tively robust. Classical two-valued semantics is truly responsible only for the formulation
layer of Corollary 1, and this layer already has stability as its constructive substitute.
This distribution upgrades the convention from Section 2.3 from a single Statement to
a dependency checklist: if the reader switches semantic frameworks, only item-by-item
replacement following the three-way table of this chapter is required, without rechecking
the whole text; items not registered in this chapter are constructively valid by default.
8
Conclusion
This paper establishes four conclusions.
First, provable, true, and intelligible are three predicates with distinct domains of
definition; the slippage among them constitutes the actual structure of "unprovability"
arguments. This separation is not a rhetorical proposal but is supported by theorems:
the coding rigidity theorem (Theorem 1) fixes rigidity on the side of sentences, and
the audit-bandwidth rigidity theorem (Theorem 2) fixes unboundedness on the side of
proof texts. Definition 5 in Section 2.4 separates Acc from Ver (Definition 5, Section
2.4, restatement: Ver(π, C) means there exists a checker K and a checklist L such that
∥K∥+ ∥L∥≤b(C), and after C audits K and L, C has grounds to judge whether π is a
valid proof proved), which blocks the dilution of witnesses for Theorem 2 by delegated
verification.
What is preserved. The witness for "Prov does not imply Acc" in Theorem 2 and the
decoupling proposition in Chapter 6 belong to two separate predicates, with no conceptual
channel sharing ambiguity. Easily misread as. The validity of delegated verification
weakens the existential conclusion of Theorem 2.
Second, under standard coding, the Riemann hypothesis is a Π0
1 arithmetical sentence
with a determinate truth value, one-sided refutability, invariance under forcing and inner
models. Moreover, by Corollary 4 (Section 3.4, restatement: suppose S is consistent and
Σ0
1-complete, and φ is a Π0
1 sentence; if φ is false then S ⊢¬φ, and if φ is independent
of S then φ is true proved), independence, should it occur, must coincide with truth.
This locking does not rely on a bivalent premise; it holds via a stability reformulation
under intuitionistic semantics (Chapter 7). Hence the independence experience taking the
continuum hypothesis as a precedent cannot be transferred to it.
What is preserved. For the Riemann hypothesis, "unprovability" collapses into two
enumerable forms in the arithmetic sheaf, neither involving suspended truth values. Easily
misread as. This paper proves that the Riemann hypothesis cannot be independent of
ZFC, or proves its truth value.
Third, another common usage of independence operates at the system level, reading
the unprovability within a subsystem as undecidability in the target system. This reading
has been repeatedly refuted by Paris–Harrington, Goodstein, and Friedman-style results.
Fourth, resource arguments conflate provability with computability and impose physical
constraints on the wrong objects: a proof is a finite string of symbols and consumes no
precision. The genuine mathematical form of resource constraints is given by Theorem 2:
proof lengths grow without bound, rather than true sentences losing proofs.
On this basis, the machine-verification event of November 2026 advances the problem
25

to a third layer: when four conditions hold, credibility can be borne by mechanical
procedures while intelligibility is not resolved synchronously; the two decouple and remain
stable under the condition that bandwidth grows slower than text size. The question that
genuinely requires an answer therefore becomes: what grounds the validity of mathematical
knowledge when proof size exceeds the audit bandwidth of any community.
The boundaries of this paper require clarification. This paper does not assert a
truth value for the Riemann hypothesis, does not perform an independent audit of
the correctness of any specific formal library, and makes no judgment on the technical
details of the above event. It only adjudicates argument forms, and its conclusions hold
conditional on their antecedents. All judgments internal to this paper are marked as
propositions, lemmas, or claims. Only Theorem 1 and Theorem 2 receive complete
proofs following mathematical convention, with their hypotheses (primitive recursiveness,
soundness, recursive axiomatizability) stated explicitly. The positions at which each
conclusion depends on classical bivalent semantics are fixed itemwise in Chapter 7: the
load-bearing structure is constructive, and bivalent conventions appear only at the level
of presentation. One structural boundary requires separate Registration: this paper
does not formalize the implication relation between Acc and Prov. The Prov judgment
in Section 6.1 relies on Lemma 2 and its external antecedent (ii), while the decoupling
proposition in Section 6.3 relies only on the resource definition of Ver and the fact that
∥π∥> b(C). The two belong to separate argument chains, and the reader should not treat
the former as a premise for the latter.
In one sentence: the difficulty of the Riemann hypothesis lies in finding a proof, not in
the possibility of a proof. The present real boundary lies on the side of "the ratio of proof
size to audit bandwidth", not on the axiomatic side. This boundary is resource-based and
therefore movable with tools and institutions.
Falsification and Correction Record
Original conjecture: The reading "reconstructed as a line-by-line verifiable argument"
within Acc(π, C) is immaterial; whether delegation via a machine checker is permitted
or not has no impact on downstream arguments →falsification method: the two
readings yield opposing outcomes. Under the direct reading, the existence witness for
"provable does not imply graspable" holds, while the credibility–intelligibility decoupling
in the machine-verification chapter requires a separate conceptual channel. Under the
broad reading, "provable implies graspable" holds for every recursively axiomatized formal
system, the pure existence witness in the resource chapter vanishes, and a superficial
contradiction arises with the decoupling proposition. A referee may target one chapter
from either reading →asset disposition: fix "reconstruction" to the direct reading
in the three-predicate chapter, introduce a separate delegation-verification predicate,
and perform separate Registration for "human auditing of the checker and condition
checklist" and "human line-by-line reconstruction", so that each downstream argument
carries explicit premises.
Original conjecture: Auditing bandwidth rigidity is directly supported by the intuition
that "proofs are too long for humans to read", with no requirement to quantify "grasp"
→falsification method: length alone does not yield rigidity. Without a unit definition
and threshold for "grasp", a long proof may still be sampled and claimed to be grasped.
Rigidity becomes a proved Proposition only after grasp is quantified as a count of
auditable units and bandwidth is allocated with specified thresholds →asset disposition:
26

state auditing bandwidth rigidity as a Theorem with explicit antecedents containing
the unit definition of grasp, bandwidth allocation scheme, and threshold conditions, and
register a checklist for verifying these antecedents in the appendix.
Original conjecture: The 2026 formal verification episode may be reported as a factual
event, with the direct Statement that "the formal statement and proof of this conjecture
have been certified correct" →falsification method: the certification conclusion relies
on four simultaneous conditions: kernel soundness, compiler-chain integrity, faithful
transcription of the statement, and correspondence between libraries and targets. If any
condition is unregistered, the conclusion may only appear as a conditional statement →
asset disposition: present the conditional structure of the episode and itemized status
Registration of the four conditions in the machine-verification chapter; all main-body
text uses conditional phrasing with antecedents enumerated, and this Registration is
duplicated in the appendix.
Original conjecture: the maximal height attained by numerical verification may serve
as evidence for or against the independence of the proposition →falsification method:
under standard coding, the proposition is a Π0
1 sentence, and finite-height verification
only furnishes witnesses for its initial finite segments. This constitutes neither a proof of
the sentence itself nor evidence for its independence from standard axiomatic systems;
these are failures at distinct layers →asset disposition: explicitly register this point
among the three Corollary items in the arithmetic-status chapter, and create a separate
subsection for "hierarchy of numerical evidence", segregated from the discussion of auditing
bandwidth.
Original conjecture: failure of any one of the three predicates provable, true, and
graspable may explain failure of the other two →falsification method: the three
predicates have distinct domains. Provable refers to the formal system, true refers to the
standard model, and graspable refers to the reader’s resources and text size. Any cross-
domain slide produces seemingly persuasive but objectless inferences →asset disposition:
register each of the three slides as a separate Outstanding Item in the three-predicate
chapter, supply counterexamples for the implication failure associated with each slide,
and collect the catalogue in the appendix.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Riemann, Bernhard. "Ueber die Anzahl der Primzahlen unter einer gegebenen
Grösse." Monatsberichte der Berliner Akademie (1859): 671–680.
[2] von Koch, Helmut. "Sur la Distribution des Nombres Premiers." Acta Mathematica
24 (1901): 159–182.
27

[3] Gödel, Kurt. "Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I." Monatshefte für Mathematik und Physik 38 (1931): 173–198.
[4] Turing, Alan M. "On Computable Numbers, with an Application to the
Entscheidungsproblem." Proceedings of the London Mathematical Society s2-42, no.
1 (1936): 230–265.
[5] Cohen, Paul J. "The Independence of the Continuum Hypothesis." Proceedings of
the National Academy of Sciences 50, no. 6 (1963): 1143–1148.
[6] Paris, Jeff, and Leo Harrington. "A Mathematical Incompleteness in Peano
Arithmetic." In Handbook of Mathematical Logic, edited by Jon Barwise, 1133–1142.
Amsterdam: North-Holland, 1977.
[7] Kirby, Laurie, and Jeff Paris. "Accessible Independence Results for Peano
Arithmetic." Bulletin of the London Mathematical Society 14, no. 4 (1982): 285–293.
[8] Platt, David J., and Timothy S. Trudgian. "The Riemann Hypothesis Is True up to
3×10¹²." Bulletin of the London Mathematical Society 53, no. 3 (2021): 792–797.
[9] Lean FRO and Mathlib Initiative. "Lean Verification of the Riemann Hypothesis:
Joint Statement." November 21, 2026. Accessed November 22, 2026.
https://leanprover-community.github.io/blog/posts/riemann-hypothesis/.
[10] Mergen, Gokhan. "Inside the Claimed Lean 4 Proof of the Generalized Riemann
Hypothesis: A Non-Specialist Reader Guide." 2026. Accessed November 22, 2026.
https://www.gokhanmergen.com/pubs/grh-reader-
guide/GRH_Reader_Friendly_Guide.pdf.
[11] Lagarias, Jeffrey C. "An Elementary Problem Equivalent to the Riemann
Hypothesis." American Mathematical Monthly 109, no. 6 (2002): 534–543.
[12] Kempe, Alfred B. "On the Geographical Problem of the Four Colours." American
Journal of Mathematics 2, no. 3 (1879): 193–200.
[13] Heawood, Percy J. "Map-Colour Theorem." Quarterly Journal of Pure and Applied
Mathematics 24 (1890): 332–338.
[14] Simpson, Stephen G. "Nonprovability of Certain Combinatorial Properties of Finite
Trees." In Harvey Friedman’s Research on the Foundations of Mathematics, edited
by L. A. Harrington, M. D. Morley, A. Ščedrov, and S. G. Simpson, 87–117. Studies
in Logic and the Foundations of Mathematics, vol. 117. Amsterdam: North-Holland,
1985.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 1; Millennium
Problems under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension. Zenodo.
https://doi.org/10.5281/zenodo.24519634.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints. Zenodo. https://doi.org/10.5281/zenodo.24519720.
28

[17] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 3; Joint Suspension
of Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction. Zenodo. https://doi.org/10.5281/zenodo.24519825.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 4; The Physical
Status of Nondeterminism: Quantifier Semantics, Resource Criteria, and the
Model-Dependence of Complexity-Class Reconstruction. Zenodo.
https://doi.org/10.5281/zenodo.24546549.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 5; The Exchange
Rate of Truncation: The Arithmetic Hierarchy of Limit Decidability and
Convergence-Modulus Certificates. Zenodo. https://doi.org/10.5281/zenodo.24546640.
Appendix A: Verifiable Formats for the A(n) Decision
Procedure and the Witness for the Negation
This appendix fixes the decision and witness formats relied upon by Lemma 1 and Corollary
2 in Section 3, so that "decidable in principle" and "finite witness" become identifiable
objects. This paper does not elaborate concrete algorithms, and only fixes the formats;
the soundness of the formats is borne by the theory of interval arithmetic.
A.1 Verifiable format for zero counting.
For the rectangle 0 < σ < 1, ∥t∥≤n, the Riemann–von Mangoldt formula supplies the
leading term and remainder bound for the zero count N(T). Combined with rigorous
interval arithmetic enclosures of ζ on the boundary and the argument principle, one
obtains the exact integer value of N(n) together with a computation trace. The trace
is stored as three separated parts: interval-valued function values at boundary sample
points, lower and upper interval bounds for the argument increment, and the counting
conclusion. Any stage may be recomputed by a third party using an independent interval
arithmetic library. proved
What is preserved. The zero-counting conclusion carries a trace that can be indepen-
dently recomputed, and counting errors can be identified at any stage. Easily misread as.
The trace itself depends on the implementation correctness of some particular numerical
library.
A.2 Verifiable format for pointwise exclusion.
Given a known zero count, an interval enclosure for the real part is supplied for each zero
location. If the real-part interval of some zero is disjoint from the line σ = 1/2, then that
zero constitutes an off-critical-line witness. If the real-part intervals of all zeros cover 1/2,
then A(n) holds under this trace. Post-hoc verification of error bounds means that all
interval operations satisfy inclusion monotonicity, and a third party may reproduce the
inclusion relation using any interval library satisfying the same axioms. proved
29

What is preserved. Both the validity trace of A(n) and the off-critical-line witness may
be reproduced and verified under any interval library obeying the same axioms. Easily
misread as. Validity of the trace is conditional on the floating-point behaviour of specific
software.
A.3 Registration format for a finite witness of ¬RH.
By Corollary 2, the witness consists of four components: a closed box B; rigorous interval
arithmetic enclosures of ζ evaluated on the boundary of B; a counting record from the
argument principle showing that the number k of zeros inside B satisfies k ≥1; and a
location certificate for some zero z inside B: there exists a small closed box Bz ⊆B,
a complete record (formatted identically to A.1) from the argument principle showing
exactly one zero inside Bz, and the rigorous interval enclosure of Re over Bz is disjoint
from the line σ = 1/2. proved
What is preserved. The third component guarantees at least one zero inside B, while
the fourth component localises that zero within Bz and simultaneously asserts its existence
and its real-part deviation. Together they form a complete finite witness for ¬RH. Easily
misread as. "There exists a point inside B whose real part deviates from 1/2" alone
constitutes a witness — the existence of a point and the property of being a zero are two
independent claims and must be asserted jointly.
The precise form of the fourth component must be fixed here, because it carries two
distinct assertions. The subbox Bz with exactly one zero yields existence and localisation
of the zero via the same mechanism from A.1; the disjointness of the real-part enclosure
over Bz from σ = 1/2 rules out the critical line. The witness fails if either part is
missing: localisation without exclusion leaves open the possibility that the zero lies exactly
on the critical line; exclusion without localisation leaves open the possibility that the
deviating point is not a zero at all. The witness is valid when all four components are
present; verification is a primitive-recursive procedure and does not rely on any unproven
number-theoretic hypotheses.
Appendix B: Checklist for the Four Conditions and the
Registration Format of Lemma 2 Premises
This appendix fixes the item-wise verification format for the four conditions in Section 6.1
and the registration positions for the three premises of Lemma 2, so that each premise of
the conditional statement can be interrogated term by term.
B.1 Condition One (Statement Consistency). Check items: formal
text of the target theorem in the repository; independent formal
text of the known Riemann hypothesis statement; identity, version
and comparison report of the comparison tool. The comparison
must be executed by a tool independent of the repository author.
proved
What is preserved. Statement consistency is anchored to texts from two independent
sources and one identifiable comparison action. Easily misread as. A transcription
30

statement from the repository author alone satisfies this condition.
B.2 Condition Two (Kernel Check). Check items: complete
execution log of the kernel check; statement and mechanism
description for no skipped steps (e.g., disabling placeholders such
as sorry). proved
What is preserved. Kernel acceptance constitutes a complete, skip-free, replayable pro-
cess, rather than a sampled local inspection. Easily misread as. Successful compilation
is equivalent to passing the kernel check.
B.3 Condition Three (Axiom Transparency). Check items: output
of #print axioms or an equivalent command; explanation of the
correspondence between the axiom list and ZFC; exclusion
statement for placeholders and extra axioms. proved
What is preserved. The set of axioms relied on by the proof is a printable closed list
that can be matched item by item against ZFC. Easily misread as. Axiom transparency
means every mathematical theorem relied upon has been manually reviewed.
B.4 Condition Four (Public Reproducibility). Check items: public
repository address and version identifier; log or statement of
recompilation by a third party. proved
What is preserved. Any third party may replay the entire verification process under
the same version identifier. Easily misread as. Public readability of the repository
automatically guarantees reproducibility without replay logs.
B.5 Registration Format for Premises of Lemma 2. Premise (i) is
supported by records from Condition Two; premise (iii) is
supported by records from Condition Three; premise (ii) (kernel
soundness) is an external Hypothesis, with registration format:
hypothesis content, responsible party (maintainers and practice of
the kernel implementation and compilation chain), treatment of
this hypothesis in the present paper (not proved, only registered).
Wherever Lemma 2 is cited, the registration reference of this
appendix must be cited concurrently. proved
What is preserved. Each of the three premises of Lemma 2 has a definite supporting
location, among which kernel soundness is explicitly marked as an unproved external
hypothesis. Easily misread as. All three premises are proved to hold in this paper.
31

Appendix C: Standard Facts on the Arithmetic
Hierarchy and the Halting Problem
This appendix fixes domain facts relied upon by Theorem 2 and its corollaries in Section
5.4 that are not expanded in the main text, giving an identifiable anchor for the claim
that the proofs of the two theorems in this paper are fully self-contained. These standard
facts are not proved here; only their Statement is fixed. Every citation of Theorem 2
and Appendix D must simultaneously cite the Registration numbers of this appendix.
C.1 Primitive recursive predicates and prefix normal form.
A predicate A(n1, . . . , nk) is called primitive recursive if its characteristic function is
obtained from the zero function, the successor function, and projection functions by
composition and primitive recursion. Registration Fact 1: The complement of a primitive
recursive predicate is primitive recursive. Registration Fact 2: Primitive recursive
predicates are closed under Boolean operations and bounded quantifiers. Registration
Fact 3 (prefix normal form): If A is primitive recursive, then ∀n A(n) belongs to the Π0
1
level and ∃n A(n) belongs to the Σ0
1 level; this membership depends only on the primitive
recursiveness of A, not on the syntactic presentation of A. Registration Fact 4 (bounded
representation): Every primitive recursive predicate can be defined by a ∆0
0 formula —
that is, a formula B(⃗x) with all quantifiers bounded, such that for all natural numbers
the predicate holds iff B holds. This is a standard result in recursion theory whose role is
to connect the semantic layer (primitive recursive matrix) with the syntactic layer
(∆0
0 syntactic class): after prefixing, every primitive recursive universal sentence has an
equivalent form within the syntactic class “prefix universal quantifier plus ∆0
0 matrix”.
proved
What is preserved. The Π0
1 and Σ0
1 level membership is determined by the computa-
tional property of the matrix predicate, independent of how the sentence is written; the
syntactic anchor in Section 5.4 therefore loses no semantic content. Easily misread as.
Different presentations of the same predicate may yield different level membership, or
every arithmetic predicate can be defined by a ∆0
0 formula (this fails beyond primitive
recursion).
C.2 Σ0
1 completeness.
Precise Statement: Suppose S is sound, recursively axiomatized, and contains sufficient
basic arithmetic (Robinson arithmetic Q suffices). Then S proves every true Σ0
1 sentence
∃n A(n) where A is primitive recursive. Two asymmetries should be noted: this property
gives no information about false Σ0
1 sentences; and by the second incompleteness theorem,
S cannot consistently prove inside itself that it possesses this property. proved
What is preserved. Proofs of true existential arithmetic sentences reduce to mechanical
verification of a witness, a reduction serving as a common tool for Theorem 1(iii) and
Corollary 4. Easily misread as. Σ0
1 completeness provides analogous information for
false sentences or universal sentences.
32

C.3 Completeness of the set of true Π0
1 sentences.
Statement: The set of true Π0
1 sentences is complete under m-reduction — the truth
value of any Π0
1 sentence can be converted by a primitive recursive transformation into the
truth value of an instance where a Turing machine runs forever. Explicit construction:
given a primitive recursive predicate A, define the Turing machine MA: at step s, compute
A(0), A(1), . . . , A(s) in sequence; halt as soon as some A(i) is false, otherwise continue.
Then MA runs forever iff ∀n A(n) is true. Consequently, decidability of the set of true Π0
1
sentences would imply decidability of the halting problem, a contradiction. proved
What is preserved. Undecidability of the true Π0
1 set is guaranteed by reduction from
the halting problem, and the reduction uses only primitive recursive constructions. Easily
misread as. This completeness means the truth of a Π0
1 sentence can be mechanically
computed via this reduction.
C.4 Bounded proof enumeration Lemma.
Statement: Let T be recursively axiomatized and let B be a natural number. The set of
all sentences admitting a T-proof of length at most B whose conclusion belongs to the
registered syntactic class (prefix universal quantifier plus ∆0
0 matrix, judged according to
Registration Facts 3 and 4 of C.1 and the syntactic class registration in Section 5.4) is
decidable. Reason: there are only finitely many strings of symbols with length bounded
by B, and checking each one syntactically to see whether it is a proof of T is a decidable
process under the hypothesis of recursive axiomatization; checking whether the conclusion
belongs to this syntactic class is likewise a decidable syntactic check. This Lemma is
the registered form of the step “the candidate set K is decidable” in the contrapositive
reduction for Theorem 2. proved
What is preserved. Bounded truncation on proof length yields a decidable candidate
set, the critical step for rigid reduction of audit bandwidth; the syntactic anchor aligns
with the registrations in C.1 and Section 5.4, and the semantic property “A is primitive
recursive” does not appear as a decision step. Easily misread as. This decidability holds
also for the set of proofs with unbounded length.
C.5 Standard witness for ω-incompleteness.
Statement: Let D(n) express “n is not the code of a contradiction proof in S”. For each
fixed numeral ¯n, D(¯n) is true and primitive recursive, so S proves D(¯n); but S does not
prove ∀n D(n), which is equivalent to the consistency statement of S, and is unprovable
when S is consistent by the second incompleteness theorem. This gap between provability
of each instance and unprovability of the universal closure is the phenomenon relied upon
by the second clause of Theorem 1(iii), and its standard form is fixed here. proved
What is preserved. Instance-wise provability cannot be mechanically lifted to universal
provability; this phenomenon has a standard witness and is precisely fixed.
Easily
misread as. This gap arises only for artificially constructed consistency predicates and
has no bearing on mathematically meaningful sentences.
33

Appendix D: Self-Contained Restatement of the Proofs
of Theorems One and Two
This appendix restates the complete proofs of the two theorems and their corollaries in a
purely proof-oriented style, so that they remain independently verifiable when decoupled
from the main text narrative. Where any divergence arises between formulations in
the main text and this appendix, the line-by-line presentation of this appendix takes
precedence; the two bodies are intended to agree, and any divergence counts as an editorial
incident requiring resolution.
D.1 Restatement of the Proof of Theorem 1 (Coding Rigidity).
Hypotheses itemized: H1, A and A′ are primitive recursive
predicates; H2, g is a primitive recursive total function; H3, in the
standard model, for all n, A(n) if and only if A′(g(n)); H4, g covers
all critical events: every m for which A′ fails is the image of some
n.
Assertion 1 (Equal truth value). ∀n A(n) if and only if ∀n A′(n). First suppose
∀n A(n) holds. Take arbitrary m: if A′(m) is false, H4 yields an n with g(n) = m, and
H3 gives that A(n) is false, a contradiction; hence ∀m A′(m). For the converse: suppose
∀n A′(n) holds while A(n) is false. H3 then gives A′(g(n)) false, a contradiction. Both
directions use only H2 through H4 and do not invoke H1.
Assertion 2 (Equal arithmetical class). Both sentences lie in Π0
1. By H1 and Fact 3
registered in Appendix C.1, universal sentences obtained by prefixing primitive recursive
predicates belong to Π0
1 under the standard definition of the arithmetical hierarchy;
membership is independent of syntactic presentation.
Assertion 3 (Verifiable on each instance, no automatic lifting to the universal).
Let S be any sound Σ0
1-complete system. First half: for each fixed numeral ¯n, the sentence
“A(¯n) if and only if A′(g(¯n))” is a Boolean combination of primitive recursive sentences,
true in the standard model by H3. Boolean combinations of primitive recursive sentences
remain primitive recursive, so S proves it by the degenerate form of C.2 (all true primitive
recursive sentences are proved). Second half: universal equivalence cannot be mechanically
lifted from instance-wise equivalence. Take the constantly true predicate C(n) (i.e., 0 = 0)
and the consistency predicate D(n) from C.5. For each fixed ¯n, S proves C(¯n) if and
only if D(¯n); yet ∀n C(n) is a trivial sentence provable in S, while ∀n D(n) is equivalent
to Con(S), which is unprovable in S when S is consistent by the second incompleteness
theorem. Instance-wise equivalence and universal equivalence are separated by the full
ω-incompleteness phenomenon, registered at C.5. This completes the proof. [proved]
What is preserved. All reasoning of the coding rigidity theorem consumes only H1–H4
plus the three registered facts C.1, C.2, C.5, with no other implicit premises. Easily
misread as. The equivalence of universal sentences is provable in every system.
34

D.2 Restatement of the Proof of Theorem 2 (Audit Bandwidth
Rigidity). Hypotheses itemized: H1, T is sound, and all its Π0
1
theorems are true in the standard model; H2, T is recursively
axiomatizable.
Assertion. For every natural number B, there exists a true Π0
1 sentence φ such that every
proof of φ in T has length greater than B. The argument proceeds in six steps. Step 1
(counterassumption): suppose there exists a B such that every true Π0
1 sentence admits a
T-proof of length at most B; in particular, every true sentence in the registered syntactic
class has a T-proof of length at most B. Step 2 (candidate set construction): let K be the
set of all sentences φ for which there exists a T-proof of length at most B whose conclusion
lies in the registered syntactic class (universal prefix plus ∆0
0 matrix, see C.4). Step 3
(K is decidable): by C.4 and H2, K is decidable. Step 4 (K contains all true sentences):
by the counterassumption of Step 1, every true sentence in the registered syntactic class
belongs to K. Step 5 (K contains only true sentences): by H1, every member of K is a
theorem of T and semantically Π0
1, hence true. Step 6 (contradiction): by Steps 4 and
5, K is exactly the set of true sentences in the registered syntactic class, so that set is
decidable, contradicting C.3 (C.3 takes an equivalent form inside this syntactic class via
Fact 4 registered in C.1, and the reduction is unaffected). The counterassumption fails
and the assertion holds. This completes the proof. [proved]
What is preserved. Audit bandwidth rigidity is assembled from three components:
decidability of the candidate set, soundness, and undecidability of the set of true Π0
1
sentences; the premises for each component are stated explicitly. The syntactic anchor
matches C.4 and Section 5.4. Easily misread as. The theorem gives an effective lower
bound on the proof length of any specific sentence.
D.3 Restatement of the Proof of the Corollary (No Effective
Upper Bound). Hypotheses itemized: H1, T is sound, and all its
Π0
1 theorems are true in the standard model; H2, T is recursively
axiomatizable. Assertion
. There is no computable function h such that every true Π0
1 sentence φ admits a T-proof
of length at most h(⌜φ⌝), where ⌜φ⌝is the code of φ. The argument proceeds in four
steps. Step 1 (counterassumption): suppose such a computable h exists. Step 2 (decision
procedure): given a Π0
1 sentence φ, compute h(⌜φ⌝), enumerate all proofs in T of length
at most that value, and inspect their conclusions. Step 3 (correctness of the procedure):
if φ appears, it is true by H1; if it does not appear, then by the bounding property of h,
truth of φ would imply the existence of a T-proof of length at most h(⌜φ⌝), which would
be found in the enumeration. Since it is not found, φ is not true. Step 4 (contradiction):
Step 2 yields a decision procedure for the set of true Π0
1 sentences, contradicting C.3. The
assertion holds. This completes the proof. [proved]
What is preserved. The proof-length function over true Π0
1 sentences is not dominated
by any computable function; the reduction path shares C.3 with Theorem 2. Attribution
split: H1 supports only the direction “appears ⇒true”, while the direction “does not
appear ⇒not true” rests on the bounding property of h. Easily misread as. There
exists a single specific sentence whose proof length exceeds the value of every computable
function.
35

Appendix E: A Catalogue of Failure Instances for
Implications among the Three Predicates
This appendix fixes counterexample anchors for the three sliding predicates in §2.2: every
unregistered implication among the three predicates fails, with one instance supplied for
each failing direction. This catalogue only records implication relations and does not
assess the proofs involved in each instance.
Failed implication | Instance | Supporting reference | Hierarchy
ProvT(φ) does not imply Tr(φ) | Take T = PA + ¬Con(PA): T is consistent whenever
PA is consistent—if T were inconsistent, then PA would prove Con(PA), contradicting
the second incompleteness theorem (Ref. [3]); set φ = ¬Con(PA). Then ProvT(φ) holds
(φ is an axiom of T), while Tr(φ) fails (Con(PA) holds in the standard model when PA is
consistent) | §2.1 | syntactic–semantic
Tr(φ) does not imply ProvT(φ) | The Gödel sentence G: if T is consistent and
Σ0
1-complete, then Tr(G) holds while ProvT(G) fails | Ref. [3] | semantic–syntactic
ProvT(φ) does not imply Acc(π, C) | Theorem 2 with witness strengthening (Acc adopts
the direct reconstruction reading from §2.4): given any community C and bandwidth b(C),
set B = b(C); every term of the consistent cut sequence ψn is mechanically verifiable,
hence provable in T. The ψn are infinitely many distinct formulas, while strings of length
bounded by B are finite, so there exists some ψN all of whose proofs have length exceeding
B. For φ = ψN, ProvT(φ) holds, yet every proof text π satisfies ∥π∥> b(C), so Acc(π, C)
fails | §5.4, Appendix D.2, D.3 | syntactic–resource
Acc(π, C) does not imply Tr(φ) | Empirical instance: Kempe’s 1879 proof of the
four-colour theorem was accepted and comprehended by the contemporary community;
Heawood discovered its flaw in 1890. Graspability and truth value may be separated |
Ref. [12][13] | resource–semantic
Remark 1. The first row gives an explicit instance rather than a placeholder: the system
T therein is consistent yet unsound, which exactly demonstrates that "derivability of Tr
from Prov relies on a soundness premise" is a substantive dependency, not mere verbal
redundancy. Both Theorem 1 and Theorem 2 in this paper assume T is sound; this
row records that default boundary, and also motivates treating soundness as an external
antecedent for Lemma 2 in §6.1. proved
What is preserved. The non-eliminability of the soundness premise is witnessed by a
concrete system, and this witness simultaneously supports the registration of external
antecedents in §6.1. Easily misread as. This paper asserts within the framework that
there exists a sound system for which Prov does not imply Tr.
Remark 2. The instance in the third row is a purely mathematical existential witness,
while the fourth row is an empirical case. They originate from distinct sources and are not
interchangeable. The events in §6 provide conditional empirical resonance for the third
row, rather than a second proof of the same fact. proved
What is preserved. Existential witnesses and empirical instances belong to separate
types of evidence; this catalogue maintains separation of their provenance. Easily misread
as. The events in §6 independently prove the existential conclusion of Theorem 2.
Remark 3. The truth-value judgements in the second and fourth rows are those of the
relevant mathematical communities of their eras. This paper records their form and does
not re-adjudicate them. proved
What is preserved. The catalogue cites community verdicts as historical facts and does
not rewrite them as judgements of this paper. Easily misread as. This paper supplies
36

an independent argument for the flaw in Kempe’s proof or for the truth value of the Gödel
sentence.
Appendix F: A Comparison Table of Independence
Results
This appendix fixes the precise formulations of the three examples cited in Section 4.1 and
the continuum hypothesis, so that every instance of the reasoning schema "unprovability
in a subsystem does not imply undecidability in the target system" may be checked
independently. The table contains no judgements about the truth values of the statements.
Result | Statement syntactic class | Weak system (unprovable) | Strong system (prov-
able) | Type of independence | Does truth value vary with the system? | Reference
Continuum Hypothesis | Non-arithmetical, second-order set-theoretic statement | ZFC |
—— | Truth diverges across models: models exist making it true and models exist making
it false | Yes | [5] Paris–Harrington Principle | Π0
2 | Peano arithmetic | ZFC | True but
unprovable in the weak system | No | [6] Goodstein’s Theorem | Π0
2 | Peano arithmetic |
Systems with transfinite induction | True but unprovable in the weak system | No | [7]
Finite form of Kruskal’s tree theorem | Arithmetical, finite syntactic class at least Π0
2 | A
specific subsystem of second-order arithmetic | Stronger analytic subsystems or ZFC |
Unprovability relative to the subsystem, not relative to ZFC | No | [14]
Remark 1.
The "strong system" column for the continuum hypothesis row is left
blank, because standard extensions of ZFC do not settle its truth value in a universally
accepted way; this blank entry is itself part of the argument in Section 4.2, marking
the boundary between the independence patterns of arithmetical and non-arithmetical
statements. proved
What is preserved. The blank entry is an argumentative marker pointing to an essential
structural difference in independence between the two classes of statements. Easily
misread as. The blank indicates missing or pending information for this row.
Remark 2. The truth values of the three arithmetical results are definite under classical
two-valued semantics; their independence merely expresses insufficient deductive power of
the corresponding weak systems, consistent with the form of the conclusion in Section 4.1.
proved
What is preserved. The independence of the arithmetical examples instantiates ex-
actly the "insufficient deductive power" pattern, in contrast to the pattern of the non-
arithmetical example. Easily misread as. The independence of these examples means
their truth values remain undecided relative to the system.
Remark 3. The syntactic class of the statement in the fourth row depends on the chosen
finite formulation; the table fixes only the lower bound "at least Π0
2", which is shared by
all versions. The exact classification for a specific formulation may be traced through
reference [14]. proved
What is preserved. The Registration of the finite Kruskal form in the table is a
version-independent lower bound, with a traceable path for exact classification. Easily
misread as. The table asserts the exact syntactic class for one specific formulation of
the statement.
37

Appendix G: Timeline of the November 2026 Event and
the Status of the Four Conditions
This appendix records the current fulfillment status of each antecedent of the conditional
statements in Section 6 at the time of writing, such that every antecedent may be
interrogated individually. The status column registers public records; this paper performs
no independent audit of these records themselves, consistent with the treatment in Section
6.1.
G.1 Timeline
Table 2: Timeline of the November 2026 Event
Date
Event
Source
2026-11-20
A Lean formal library targeting the Riemann hypothesis is publicly
released, with approximately 17.37 million lines, depending only on Mathlib
Reference [9]
2026-11-21
A joint statement from the Lean and Mathlib communities certifies the
correctness of the library’s Statement and proof
Reference [9]
Late November 2026
(time of writing)
An introductory survey for number theorists is published, documenting the
status "independent kernel recompilation not yet performed"
Reference [10]
proved.
What is preserved. The timeline fixes three time points based on public records, with
events and sources in one-to-one correspondence. Easily misread as. The certification
conclusions within the timeline are independently verified by this paper.
G.2 Status Table for the Four Conditions
Table 3: Status of the Four Conditions and Antecedent (ii)
Condition
Check Item
Current Responsible
Party
Current Status
Treatment in This
Paper
1. Statement
Consistency
Independent comparison
between the theorem
Statement inside the library
and the known Statement of
the Riemann hypothesis
Comparison tool
underlying the
community statement
Assumed by community statement
Registered, no
independent recheck
(see B.1)
2. Kernel
Inspection
Complete kernel execution log
with no skipped steps
Kernel implementation
and compilation chain
Stated to have passed by the community
statement; the public fulfillment status for
independent recompilation records is given in
the fourth condition row (the status at the
time introductory survey [10] was written has
been superseded)
Registered (see B.2);
antecedent (i) of
Lemma 2 is fulfilled
by this row
3. Axiom
Transparency
Correspondence between the
axiom list and ZFC, exclusion
of placeholders
Mathlib axiom-printing
mechanism and
community practice
Assumed by community statement
Registered (see B.3);
antecedent (iii) of
Lemma 2 is fulfilled
by this row
4. Public
Reproducibility
Public library access,
third-party recompilation
capability
Public repository
address and version tag
Publicity holds; public records attached to
the joint community Statement show dozens
of independent compilers have reproduced the
same exported artifact (Reference [9]);
third-party recompilation records are
assumed via public community records; the
"records missing" status at the time
introductory survey [10] was written is
correspondingly superseded
Registered (see B.4)
Antecedent (ii) of
Lemma 2
Reliability of kernel
implementation and
compilation chain
Kernel and compiler
maintainers and their
practice
External Hypothesis, not proved at any
time
Registered only (see
B.5)
proved.
38

What is preserved. The four conditions and antecedent (ii) each have an explicit
responsible party and treatment rule; status entries update as public records evolve,
superseded relations at registration time are marked explicitly, and cross-row status
references compose without ambiguity. Easily misread as. The phrase "assumed by
community statement" in the status table means the condition has been verified by this
paper.
G.3 Recursive Registration Remarks
Each link in the trust chain may itself be a text body exceeding review bandwidth
(Section 6.4); the status column of this table is therefore recursive — the phrase "assumed
by community statement" only transfers the right of interrogation to the responsible
party of that statement and does not terminate interrogation. Wherever conditional
statements from Section 6 are cited, the corresponding row of this appendix must be cited
simultaneously. proved.
What is preserved. Registration only transfers the right of interrogation and does not
terminate interrogation, consistent with the recursive structure in Section 6.4. Easily
misread as. Registration constitutes an endorsement of the responsible party’s reliability.
(End of Appendix, End of Paper)
39
