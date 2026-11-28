Semantic Grounding 1; Millennium Problems under
Three-Layer Review: Criterion Operationalisation,
Jurisdictional Adjudication, and Conditions for Lifting
Suspension
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 25, 2026
Abstract
This paper proposes a three-layer review framework that divides judgments
about mathematical propositions into a syntactic layer (well-formedness and relative
consistency), a semantic layer, and a verifiability layer, with a typed registration
system serving as the framework’s carrier. The semantic layer is split into two
sub-registers: object registration (referred to / constructed / awaiting construction
/ no satisfying object) and target-proposition registration (established / not estab-
lished / refuted), so that “object existence” and “proposition truth value” are filled
in separately; the verifiability layer distinguishes two verification modes—internal
verification (the checker actually accepts the certificate under the declared repro-
ducible environment) and external event anchor (only the existence of some public
joint-attestation event is registered, not that this paper has independently verified its
internal mathematical correctness). Budget is operationalised as a quadruple (time
upper bound, record-line upper bound, upper bound on the number of independent
verifiers, reproducible-environment specification including dependency versions and
artefact hashes), and suspension is registered as a quintuple (proposition, budget,
slots already present, missing slots, reason); a suspension with an uninstantiated
budget may not support any “verified” tag. The framework yields two structural
results. The first is the separation of truncated verification from global decidability:
a truncated proposition defined by a Kleene normal-form predicate can be verified
point by point, while its universal closure is undecidable, so instance-level verifiability
does not imply a unified algorithm deciding the whole. The second is the register
conservation invariant: state transitions are defined only when the checker accepts
and all budget constraints are satisfied, and their scope is limited to certificate
status, protocol slots, and audit history, not touching object registration or target-
proposition registration, so the lifting of suspension is a programmatic event rather
than a status verdict. The framework is further equipped with three adjudication
rules: no cross-layer exemption, registration of composite gaps, and downgrade
priority. The framework is applied to case-by-case registration of four Millennium
Problems: the Riemann hypothesis case (object referred to, target proposition not
established by this paper, external certificate anchor awaiting verification, currently
marked as suspension rather than verified); the P vs. NP case (both language classes
1

constructed, proposition not established, the verification side is verifiable while the
decision-proof protocol is missing); the Yang–Mills case (target theoretical object
awaiting construction, existence and mass gap propositions not established, an axiom
profile must be specified before registration); and the Hodge conjecture case (vari-
eties and cohomology classes referred to, proposition not established, unified object
encoding and algebraic-proof or counterexample-certificate protocols both missing,
which is a same-layer double gap rather than a cross-layer conflict). Throughout,
a three-family tagging methodology is applied: external event readings are tagged
measurement and noted as evidence rather than verdict, theorems are tagged
proved, and directions of framework extension are tagged programmatic.
Keywords: verifiability; three-layer review; existence criterion; jurisdictional adjudi-
cation; suspension; formal verification; object registration and proposition registration;
registration-legitimacy invariant
1
Introduction
Introduction:
Discussions of mathematical hard problems have long conflated three types of judgment:
whether a proposition is well-formed, what existence status the objects involved possess,
and whether checkable evidence can be produced. Two typical errors arise from this:
saying "no evidence can be found" as "the proposition is meaningless," and taking "the
proposition is meaningful" as "the proposition has been proved." The work of this paper is
to thoroughly stratify the three types of judgment and to use a typed registration system
as the carrier of the stratification framework: each case registration row is divided into an
object registration field, a target proposition registration field, a certificate status field, a
protocol slot field, a budget field, and a history log field, with the value domains of the
fields mutually disjoint, and any cross-field mixed writing is rejected at the registration
operation layer. All statements of the framework are managed under three families of
tags—those with a complete proof chain are tagged proved, observations at the numerical
and event levels are tagged measurement with a note that they are evidence and not
verdicts, and the framework’s programmatic conventions and extension directions are
tagged programmatic—thereby fixing the boundary between the "provable part" and
the "conventional part."
The paper unfolds in the following order. Chapter 2 gives the operationalisation
of criteria: the separation convention for four heterogeneous attributes, the separation
theorem between truncated verification and global decidability, the rules of jurisdictional
adjudication and the hard budget threshold, and the register conservation invariant.
Chapter 3 gives the typed registration system: the six-field structure of the registration
row, the two-field separation of object registration and target proposition registration,
the two modes of internal verification and external event anchor, the checker and certifi-
cate acceptance conditions, the reversal and rollback operators, and the register-legality
invariant. Chapter 4 gives the permission table of the four registration dimensions and
the cross-dimension non-implication relations. Chapters 5 through 8 calibrate the four
Millennium Prize problems case by case in exactly the same registration language, giving
for each case the compliant filling of the object field, proposition field, certificate status
field, and budget field, while retaining each case’s own upgrade path and rollback hook.
Chapter 9 gives the usage regulations of the framework: a reader’s guide, a migration
2

example outside the Millennium set, and the completeness boundary. Chapter 10 collects
the master verdict table and the structural conclusions. The paper ends with appendices:
a manual for filling in the verdict table, suspension registration cards for the four cases,
a terminology index, a formalization addendum, and a three-dimensional reconciliation
procedure.
The boundaries of the methodology must be declared here first. This paper contains no
machine-checked ledger: the certainty claims throughout rely only on the Kleene normal
form theorem, the s-m-n theorem, the undecidability of the halting problem, and the
soundness metatheorem, and do not rely on any numerical verification or on the internal
correctness of external certification events. Wherever external verification events are
involved—in particular the joint certification event of November 2026—the references
in this paper are uniformly limited to the event level, i.e., registering that "the event
exists in public channels and its artifact identifiers are checkable," and not registering
that this paper has verified its mathematical interior; the verification conditions of that
event are written as an executable checklist of multiple observation points, any one of
which failing triggers the pre-attached rollback procedure, and the case automatically
returns to suspension.
Within this boundary, the conclusions of the framework are
programmatic: the output of the verifiability layer has only three values—verified, falsified,
and suspension—where suspension registers the absence of a certificate and protocol, and
the lifting of suspension takes as its registration condition a certificate protocol that is
accepted by a declared checker and satisfies the budget constraint; for cases still under
suspension, only one thing can change—within the instantiated budget quadruple, write
out the first explicit protocol that satisfies the acceptance conditions.
2
The Meta-Layer of the Three-Layer Framework:
Criterion Operationalisation, Jurisdictional
Adjudication, and Budget Thresholds
Four heteroge-
neous attributes
Decoupled reg-
istration fields
Truncation
check is finite
Global decidabil-
ity is separate
Budget quadruple
Hard thresh-
old for verdicts
Criterion decoupling before any verdict is written
Figure 1: Criterion decoupling and the separation of finite checks from global decidability.
This chapter undertakes two tasks:
to give a provable structural separation fact
(Theorem 1), and to give procedural rules (adjudication rules and budget thresholds).
Before executing these two tasks, a class of category confusions must first be excluded;
3

otherwise the subsequent theorems and rules would all be written into the same cell, and
the separation fact and the procedural rules would contaminate each other.
2.1 Decoupling of Criteria: Separation of Four Heterogeneous
Attributes
Discussion of a mathematical proposition in practice simultaneously involves four at-
tributes:
a Referential attribute: whether the object involved in the statement has a well-defined
reference in the standard model;
b Construction attribute: whether the object has been constructed according to the
specification stated in the problem;
c Truth-value attribute: whether the target proposition has been established (proved
within the declared formal system, or refuted);
d Procedural attribute: whether there exists a mechanical procedure that decides the
target proposition, or decides its finite truncations.
These four attributes have different value types: reference and construction are object-
level states, truth establishment is a proposition-level state, and procedure existence is a
function-level state. Calling construction completion “strong existence” and merging the
truth value of universal propositions into the “existence” slot—i.e., using the vocabulary
of (a)(b) to carry the content of (c)(d)—is a category error; its direct consequence is
the appearance in the register of unparseable cells such as “object strongly exists, to be
proved”—“to be proved” is a truth state, and once “strong existence” is defined as an alias
for truth value, the whole cell becomes an identity.
Convention 2.1 (Decoupling of Criteria) [programmatic]: The above four attributes
belong to different registration types, and the register is divided into columns by type; no
registration may substitute the value of one type for another; the word “existence” may
not appear as an uncolumned registration value, but must fall into a specific registration
column.
What is preserved. Reference, construction, truth establishment, and procedure exis-
tence each form an independent column; cross-type substitution is unrepresentable in the
register; both kinds of inference—“the object exists, therefore the proposition is true” and
“the proposition is unproved, therefore the object does not exist”—have no registration car-
rier. Easily misread as. The four attributes are mathematically completely independent
of one another (too strong; decoupling is a framework convention at the registration level,
and does not assert that there are no mathematical relations among the attributes—for
example, construction achieved usually accompanies the establishment of reference; this
convention only forbids passing off the value of one column as that of another).
The column scheme is given in Chapter 3: object registration, target proposition
registration, certificate registration, and budget registration—four columns; the types of
registered objects, proposition truth values, and certificate calculus are all developed in
Chapter 3. This chapter uses only one conclusion from it: existence strength and truth
establishment must be separated. The entire function of the earlier two-level criterion
“weak existence/strong existence” is taken over by the dual registration of Chapter 3:
“weak existence” is borne by “the object is referred to”; “strong existence” is retained only
for construction problems and renamed “construction achieved”, meaning the object is not
only referred to but also constructed according to specification; the truth value of universal
propositions is no longer named “existence” but is registered only as the establishment
4

status of the target proposition. Its definition is not restated here, to avoid defining the
same concept in two places.
2.2 Theorem 1: Separation of Truncation Verification and Global
Decidability
The framework needs a provable fact to anchor Convention 2.1, so that decoupling does
not remain at the conventional level. This section gives that fact. It is simultaneously
a guardrail for the registration of downstream cases: wherever registration involves
“truncation verifiability” and “global decidability”, the two must be distinguished.
Preliminary (Kleene normal form). Let T(e, x, y) be the Kleene normal form predicate:
y encodes a halting computation of the partial recursive function φe on input x. T is
a primitive recursive predicate; this is the content of the Kleene normal form theorem.
Define from T:
S(e, m) := ∀x ≤m ∃y T(e, x, y),
Tot(e) := ∀m S(e, m) (equivalently ∀x∃y T(e, x, y)).
S(e, m) reads “machine number e halts on all inputs from 0 to m”, and Tot(e) reads
“machine number e is total”.
Theorem 1 (Separation Theorem for Truncation Verification and Global Decidability)
[proved]:
i For each fixed (e, m), if S(e, m) holds, then there exists a finite witness tuple
(y0, . . . , ym), and given the witness tuple, verifying S(e, m) requires only m + 1 primitive
recursive checks; conversely, S(e, m) as a binary relation is a Σ1 relation, whose true
instances can be mechanically enumerated and confirmed, but whose false instances
admit no finite mechanical falsification. In particular, “verifying a given true truncation
proposition” is a bounded mechanical process, whereas “discovering a witness for a true
truncation proposition” is not a bounded process.
ii The set TOT = {e : Tot(e)} is Π2-complete.
iii TOT is undecidable. Therefore: the fact that every true truncation proposition can
carry a finite mechanical certificate does not entail the existence of a uniform algorithm
deciding the global property Tot(e).
Proof. In three steps.
Step one ((i)). Suppose S(e, m) holds. For each x ≤m, take yx such that T(e, x, yx),
forming the tuple (y0, . . . , ym). Verification consists of performing one T(e, x, yx) check
for each x ≤m; T is primitive recursive, so verification is m + 1 primitive recursive
checks, hence bounded. Conversely, S(e, m) is equivalent to ∃y0 . . . ∃ym
⋀︁
x≤m T(e, x, yx);
the matrix is decidable, so S is a Σ1 relation; its negation ∃x ≤m ∀y ¬T(e, x, y) contains
an unbounded universal quantifier and is not Σ1, so false instances cannot be finitely
mechanically falsified. This also shows that searching for a witness requires unbounded
search (running the inputs from 0 to m in parallel or interleaved), whereas verifying a
given witness is bounded—the cost structures of search and verification differ, and the
two must not be conflated in registration.
Step two ((ii)).
First prove TOT
∈Π2:
Tot(e) ≡∀x∃y T(e, x, y), and T is
primitive recursive, hence of Π2 form.
Then prove Π2-hardness:
take any Π2 set
A = {z : ∀x∃y R(z, x, y)}, with R primitive recursive. By the s-m-n theorem, there
exists a total recursive g such that φg(z)(x) is defined as: search for the least y making
R(z, x, y) hold, and halt upon finding it. Then φg(z) is total if and only if ∀x∃y R(z, x, y),
i.e., z ∈A if and only if g(z) ∈TOT. Hence A ≤m TOT, and TOT is Π2-complete.
5

Step three ((iii)). Given the diagonal halting set Kd = {i : φi(i) halts}. By s-m-n,
construct a total recursive h such that φh(i)(x) first runs φi(i), and after it halts, halts on
any x. Then φh(i) is total if and only if φi(i) halts, i.e., i ∈Kd if and only if h(i) ∈TOT.
If TOT were decidable, then Kd would be decidable, contradicting the undecidability of
the halting problem. Hence TOT is undecidable. By (i), every true truncation proposition
S(e, m) has a finite mechanical certificate; by (iii), no uniform algorithm deciding all
Tot(e) exists. Truncation-level verifiability and global decidability are separated. Q.E.D.
Remark 2.1 [proved]: Theorem 1 is an existential separation statement, not a
universal diagnostic template. Two boundaries must be remembered simultaneously.
First, there exist well-defined objects whose global properties are decidable: the set of
primes is primitive recursive and decidable, and “∀n decidable” and “∃a uniform decision
procedure” hold simultaneously in that example, showing that Theorem 1 excludes the
inference “truncation verifiability entails global decidability”, not the global decidability of
individual objects. Second, for a fixed index e, Tot(e) as a single mathematical proposition
can be true and can be established within the declared system (for example, e indexes
a machine whose halting is structurally obvious, and whose totality can be proved by
structural argument), while a uniform decision procedure still does not exist—“a single
target proposition can be established” and “a uniform decision procedure exists” are two
different levels of fact, registered in separate columns.
What is preserved. Truncation-level verifiability and global decidability are mutually
independent attributes, and the two columns in the register must be filled separately; at
the same time, the legitimate space of “individual objects globally decidable, individual
propositions establishable” is preserved, and the separation statement does not expand
into a universal prohibition. Easily misread as. Any object whose truncations are
verifiable must have an undecidable global property (wrong; the theorem asserts only
that the two are not equivalent and that separation instances indeed exist), or truth
establishment must be accompanied by a uniform decision procedure (wrong; the second
part of the remark gives the counterexample structure).
Corollary 2.1 (Structural Exclusion of Double Standards in Criteria) [proved]: An
object being well-defined (reference holding) does not entail that the target proposition
has been established; nor does it automatically entail that a proof record meeting the
budget exists within the given formal system.
Proof. Theorem 1 gives the well-defined object TOT: the reference is explicitly
given by a Π2 formula, and the separation of truncation-level verifiability from global
decidability of the target proposition precisely constitutes a concrete instance of “reference
holds, truth establishment cannot be inferred from reference”. For the second half: if
“the object is well-defined” entailed “a proof record meeting the budget exists”, then for
the truncation family in Theorem 1, the global truth value could be established by
exhausting the records of each truncation within budget, contradicting (iii)—since such
exhaustion would constitute a decision procedure for TOT. Hence the entailment fails.
Q.E.D.
What is preserved. Registration that uses definability as a stand-in for “the target
proposition has been established” can have its error structurally reproduced in form, and
the registration protocol can directly cite this corollary to exclude such cells. Easily
misread as. Target proposition establishment can never be supported by object reference
information (too strong; this corollary excludes only “automatic entailment”, not the
participation of object information as a component of the proof in specific cases).
6

2.3 Jurisdictional Adjudication Rules
The outputs of the three layers do not entail one another, and “apparently conflicting”
signal combinations occur among the layers (for example, the object is referred to while
the verifiability layer has no input format). The framework adjudicates such cases with
three rules. The three rules are procedural conventions of the framework; their justification
does not come from theorems but from their closure over the legal states of the register:
when they are obeyed, the conservation invariant of Section 2.5 is preserved by induction.
Rule R1 (No Cross-Layer Exemption) [programmatic]: The “pass” of any one layer
may not be used to exempt the “absence” of another layer; the object being referred to
does not constitute a reason for the verifiability layer to be excused from providing an
input format.
Rule R2 (Composite Gap Registration) [programmatic]: When the combination
of multi-layer signals cannot be assigned to the separate judgment of any single layer
(for example, object referred to ∧verifiability layer has no input format), register it as
a “cross-layer composite gap” and note the gap type; a composite gap is not a logical
conflict—unless the outputs of two layers genuinely negate each other, the word “conflict”
may not be used—it is a legal state in the register, but must be explicitly registered and
may not be absorbed by the pass of some layer.
Rule R3 (Premise Attachment) [programmatic]: If the statement supported by a
certificate takes as premise a target proposition that has not yet been established, then the
verification mark must carry that premise; a verification mark whose premise is unattached
is regarded as an incomplete registration and is handled according to the register-legality
invariant of Chapter 3.
The preserved meaning and misreading direction of each rule:
Rule R1. What is preserved. Cross-layer exemption has no registration carrier; “the
semantic layer passed, so the verifiability layer may be omitted” cannot be written in the
register. Easily misread as. The work of the layers is mutually irrelevant (too strong;
there are prescribed interfaces between layers, and R1 only forbids using the pass of one
layer as proof of exemption for another).
Rule R2. What is preserved. The composite state is made an explicit cell, the gap
type is traceable, and it is not swallowed by a single-layer judgment. Easily misread as.
A composite gap is an error state (wrong; it is a legal state, and the error lies only in not
registering it or in misclassifying it as a single-layer judgment).
Rule R3. What is preserved. Conditional verification always carries its condi-
tion, and the condition cannot be stripped when cited downstream. Easily misread
as. Verification with an attached premise is equivalent to unconditional verification
(wrong; attachment is a downgraded declaration, and its registration effect is specified in
Chapter 3).
2.4 The Budget Quadruple and Hard Thresholds
Definition 2.2 (Budget Quadruple) [programmatic]: The “finite budget” of the verifiabil-
ity layer means the quadruple B = (t, L, k, E), where t is the upper bound on verification
time (in wall-clock hours), L is the upper bound on the number of record lines, k is the
upper bound on the number of independent verifiers, and E is the reproducible environ-
ment specification, i.e., a closed description of the execution environment, dependency
versions, artifact hashes, and re-verification commands. None of the four may be missing;
if E lacks an artifact hash or a re-verification command, it is regarded as uninstantiated.
7

What is preserved. The budget has an explicit instantiation criterion, and “within
a finite budget” changes from rhetoric into a quadruple that can be checked item by
item. Easily misread as. The budget quadruple is an advisory template (wrong; its
completeness is enforced by Rule 2.4, see below).
Definition 2.3 (Suspension Registration) [programmatic]: Suspension is not an
empty tag but a quintuple (P, B, V, X, r): P is the target proposition, B is the budget
quadruple, V is the set of protocol slots already in place, X is the set of missing protocol
slots, and r is the reason for suspension, where r must be an explicit reference to some
slot in X. A suspension whose B is missing items or uninstantiated is recorded as an
“indefinite-budget suspension”.
What is preserved. Every suspension cell carries the budget parameters and the list of
missing slots, so that the conditions for lifting the suspension can be externally reviewed.
Easily misread as. Suspension is a negative verdict on the proposition (wrong; suspension
registers the absence of certificates and protocols and registers no truth judgment).
Rule 2.4 (Budget Hard Threshold) [programmatic]: An uninstantiated B may not
support the status “verified” or “falsified”—for any row registered as verified or falsified,
all four items of its B must be concrete, and the verification record must satisfy the E
specification; an indefinite-budget suspension may not be used for any argument concerning
speed or feasibility.
What is preserved. Status reversal takes budget instantiation as a precondition; mixed
cells such as “verified (budget to be supplemented)” are illegal in the register. Easily
misread as. Cases whose budget is not concretised lose eligibility for discussion (wrong;
they are registered as indefinite-budget suspensions, remain in the register, and merely
produce no conclusions about speed or feasibility).
2.5 Theorem 2: Register Conservation Invariant
For the rules of Sections 2.3 and 2.4 to become an “invariant” rather than a “wish”, it
must be proved that under the constraints of the rules, no legal operation can tamper
with another layer’s registration. This section gives that proof and shows that it does not
rely on the definitional trick “reversal only changes the tag”.
Register structure (following the column scheme of Chapter 3; here only its conclusion of
field disjointness is used): the register records in columns, including the object registration
column, target proposition registration column, certificate status column, protocol slot
column, budget column, and history log column, and the fields of the columns are
pairwise disjoint. Certificate verification is performed by a checker: CheckE(π, P) is a
mechanical program that returns accept or reject for certificate π and target proposition
P in environment E. Chapter 3 distinguishes two verification modes: internal verification
(the checker actually runs and accepts) and external event anchor (registering only the
existence of a public certification event and its artifact identifier); condition L0 of this
theorem targets the internal verification mode, while the acceptability conditions and
rollback protocol of the external anchor mode are separately specified in Chapter 3, and
the two modes may not be written mixed in one row.
Let τ be a state transition request (for example, suspension to verified, or verified
rolled back to suspension). It is called legal if and only if all of the following conditions
hold:
L0: CheckE(π, P) = accept;
L1: the verification time does not exceed t;
8

L2: the number of record lines produced does not exceed L;
L3: the number of independent verifiers involved does not exceed k;
L4: all operations are executed in an environment conforming to the E specification.
Theorem 2 (Register Conservation Invariant) [proved]: (a) The write set of any legal
transition contains only the certificate status column, the protocol slot column, and the
history log column; the object registration column and the target proposition registration
column are not in the write set of any legal transition. (b) If τ fails any of conditions L0
to L4, the register is unchanged. (c) The history log is append-only and not overwritten:
no transition (including rollback) may rewrite or delete an existing log entry; rollback is
realized by appending a rollback record.
Proof. By induction on the length of the transition sequence. Base case: the initial
register has empty columns or is initialised according to the protocol of Chapter 3, field
disjointness holds, and (a)(b)(c) hold trivially. Inductive step: suppose the current state
satisfies (a)(b)(c). Consider the next request τ. By Rule 2.4, each transition rule of τ
takes the conjunction of L0 to L4 as its precondition: when the conditions are not satisfied,
the rule is undefined, the register is unchanged, (b) holds, and (a)(c) are preserved. When
the conditions are satisfied, by the rule definition the fields explicitly written by τ are
confined to the certificate status column, the protocol slot column, and the history log
column; the rule definition contains no write operation on the object registration column
or the target proposition registration column, so (a) is preserved; append-only logging is
an explicit clause in the rule definition, so (c) is preserved. The induction holds, and for
any finite transition sequence, (a)(b)(c) hold. Q.E.D.
Remark 2.2 [proved]: This theorem is not a tautology of “reversal only changes the
tag”; there are two premises. First, L0 to L4 are externally checkable conditions: L0
requires a concrete checker in a concrete environment to actually return accept, and its
success or failure is not defined by the transition rules; L1 to L4 are measurable constraints
on resources and environment. Second, the substantive step of the inductive proof is the
meta-fact about the rule set that “the rule definitions contain no write operation on the
O column and the P column”, not a convention about a single tag. Hence conservation
constrains the future extension of the entire rule set: any new transition rule that contains
a write operation on the O column or the P column breaks the invariant and may not
enter the register. Rollback is likewise constrained by (c): undoing a reversal does not
erase history but only appends to the log, and the audit trail is fully preserved.
What is preserved. No legal operation of the verifiability layer can rewrite the object
registration or the target proposition registration; lifting a suspension, rollback, and
upgrade are all procedural events and do not constitute a verdict on the status of the
proposition; truth establishment can occur only in the target proposition column and
only through the channels specified in Chapter 3. Easily misread as. The state of the
verifiability layer is irrelevant to the truth value of the target proposition (too strong; the
two are related through the verification modes of Chapter 3, and this theorem excludes
only the illegal channel “rewriting the proposition registration through a status reversal”,
not legal channels).
2.6 Boundaries of This Chapter
All content given in this chapter falls into two classes. Theorem 1, Corollary 2.1,
Theorem 2 and their remarks are proved statements, whose proofs rely only on the
Kleene normal form theorem, the s-m-n theorem, and the undecidability of the halting
9

problem, and do not rely on any numerical verification or external certification event.
Convention 2.1, Rules R1 to R3, Definition 2.2 and 2.3, and Rule 2.4 are procedural
conventions of the framework, whose effect is to close the legal state space of the register so
that the conservation invariant is preserved by induction; they do not provide, nor pretend
to provide, any judgment about the truth value of a specific mathematical proposition.
Status judgments beyond this scope are not registered in this chapter, and downstream
chapters may not retroactively cite this chapter to obtain such judgments. For cases still
in suspension, only one thing can be changed: within an instantiated budget quadruple,
write out the first explicit verification protocol satisfying L0 to L4.
3
Registered-Object Types, Propositional Truth, and
Certificate Calculus
The conventions of Chapter 2, Convention 2.1, require that four heterogeneous kinds of
attributes be registered in separate columns, and the conservation invariant of Theorem 2
requires that the fields of the columns be pairwise disjoint. This chapter presents the type
system of the columns: which columns constitute a registration row, what values each
column takes, how certificates are accepted, how many modes of verification there are, and
how states are reversed and rolled back. All definitions in this chapter are programmatic
conventions of the framework, and all theorems are proved statements; the division of
labor between the two families is strictly enforced, and downstream chapters only register,
they do not adjudicate.
3.1 Registration Rows: The Five-Column Structure
Definition 3.1 (Registration Row) [programmatic]: Each row of the register registers
one case, and consists of six fields: the object registration column, the target proposition
registration column, the certificate status column, the protocol slot column, the budget
field, and the history log column. The six fields are pairwise disjoint; the same information
may not be written into two fields.
What is preserved. The register has a definite lattice structure: “object existence”,
“propositional truth value”, “certificate status”, and “program status” each have their own
column, and mixed writing is structurally unrepresentable.
Easily misread as. The six-column structure is a partition of mathematical content
(false; it is a partition of registration types, and a mathematical object may simultaneously
appear in the reference of the object column and the proposition column, with each
column recording its own status).
Definition 3.2 (Quadruple of the Registered Object) [programmatic]: Each case
row registers four objects: the mathematical object O, i.e. the object involved in the
statement, such as the ζ function, the set of nontrivial zeros, a language class, a quantum
field theory object, or a cohomology class; the target proposition P, i.e. the statement that
the case requires to be established or refuted; the certificate π, i.e. the record supporting
or opposing P, including formal proofs, computation records, counterexample records,
and records of external certification events; the budget B = (t, L, k, E), i.e. the budget
quadruple defined in Definition 2.2 of Chapter 2, where E must contain an executable
environment, dependency versions, artifact hashes, and re-verification commands; if any
of the four items is missing, it is regarded as uninstantiated. O and P go into the object
10

column and the proposition column respectively, π goes into the protocol slot column and
the supporting-material position of the certificate status column, and B goes into the
budget field.
What is preserved. The quadruple is the minimal complete registration unit of each
row; the absence of any item triggers the registration-incomplete state (see Definition
3.12).
Easily misread as. O and P can be registered together (false; one object may correspond
to multiple target propositions, and after merging it is impossible to express the most
common state “object already referred to, proposition not established”).
3.2 Object Registration and Target Proposition Registration
Definition 3.3 (Legal States of Object Registration) [programmatic]: The object
column takes values in four states: referred to, i.e. O has a well-defined reference
in the standard model; constructed (construction achieved), i.e. O is not only
referred to but has been constructed according to the specification stated in the problem;
awaiting construction, i.e. the construction of O is itself part of the problem content,
the specification being known while the object is not given; no satisfying object, i.e.
it has been proved that no object satisfying the specification exists. The four values are
mutually exclusive, and at registration the currently strongest attainable value is taken.
What is preserved. The strength of existence is graded according to construction
progress, and the word “existence” no longer appears as an ungraded registration value.
Easily misread as. referred to implies constructed (false; reference requires only well-
definedness, whereas construction requires item-by-item satisfaction of the specification;
the Yang–Mills case is precisely an instance of awaiting construction under a referred
to framework).
Definition 3.4 (Legal States of Target Proposition Registration) [programmatic]:
The target proposition column takes values in three states: established, i.e. P has been
proved within the declared formal system S, and the corresponding soundness statement
has been registered (see Definition 3.9); not established; refuted, i.e. ¬P has been
proved within S, or an accepted counterexample record has been registered. All three
values are registered relative to the declared system S; an “established” that does not
declare S is regarded as an incomplete registration.
What is preserved. The truth-value state always carries its formal-system attribution,
and establishment claims across systems must be registered system by system.
Easily misread as. established is an absolute system-independent state (false; the
boundary following Remark 3.1 of Chapter 2 is concretized here, see Remark 3.2).
Proposition 3.1 (Value Constraints on the Object Column and the Proposition
Column) [proved]: (a) Under the premise that the declared system is consistent, the same
target proposition may not be registered simultaneously as established and refuted; (b)
for a row whose object column is awaiting construction, its target proposition column
may not be registered as established; (c) for a row whose target proposition is registered
as refuted, there must exist an accepted counterexample record.
Proof. (a) If P and ¬P are both provable in S, then S is inconsistent, which conflicts
with the consistency premise declared by the row, and the registration is invalid. (b)
Awaiting construction means that the object is not given, whereas the establishment
of P requires that P be proved within the structure involved; when the object is missing,
P has no structure to bear it, and the establishment claim has nothing to attach to, so
11

the registration is invalid. (c) Writing into the refuted column proceeds by only two
routes: proving ¬P within the system, or having a counterexample record accepted by
the checker; the latter is an independent route, and its existence is the write condition
for the refuted column. Q.E.D.
What is preserved. The three values are not decorative labels; each value carries
checkable preconditions, and illegal combinations can be rejected at the row level.
Easily misread as. (b) excludes the registration of any progress on problems awaiting
construction (false; progress is registered through the filling of the protocol slot column
and the upgrading of the object column, not by writing directly into the proposition
column).
Remark 3.1 (The Boundary of the Completeness of the Value Range) [proved]:
The four values and the three values are closed under the registration of all cases in
Chapters 5 through 9, and this closure is a verifiable statement rather than a design
judgment: checking case by case, the values of the object column all fall within {referred
to, constructed, awaiting construction, no satisfying object}, and the values of
the proposition column all fall within {established, not established, refuted}, with no
value exceeding its grade. First, “no satisfying object” corresponds to the constructive-
refutation case: when it has been proved that no object satisfying the specification exists,
the object column takes this value, and the target proposition column accordingly takes
refuted. Second, the combination of “awaiting construction” and “not established”
is a legal intermediate state, not a gap: it precisely describes the real research state
“specification known, object not yet produced, proposition not yet decided”. The value
range does not contain a grade “holds”, because “holds” is not a state in type but rather
a message combination of the proposition column being established together with the
corresponding value of the object column.
What is preserved. The value range is closed under all cases registered so far, and the
closure statement itself carries a case-by-case verification path.
Easily misread as. The value range is closed under all future requirements (false;
“whether it covers future requirements and whether it is without redundancy” is a design
judgment at the framework level, belonging to the [programmatic] level and may not be
registered with [proved] status; this remark registers only the case-by-case verification
facts that have occurred).
Registration template (the object column and proposition column of four cases)
[programmatic]:
Registration 3.1 (Riemann case): Object column—the ζ function referred to, the
set of nontrivial zeros referred to; target proposition column—Riemann hypothesis not
established.
What is preserved. The reference of the analytic object is uncontroversial, and the
conjecture itself awaits establishment in the proposition column.
Easily misread as. The set of zeros being referred to is equivalent to the conjecture
being established (false; the reference is guaranteed by analytic continuation, whereas
the conjecture is a structural property of the set of zeros).
Registration 3.2 (P/NP case): Object column—the two language classes P and NP
constructed; target proposition column—P = NP not established.
What is preserved. The constructive definition of the language classes raises no existence
question, and it is separated into two columns from the not established status of the
equality proposition.
Easily misread as. The language classes being constructed implies that P = NP is
12

established (false; this is the typical misreading that the separation of the two columns is
designed to exclude, whose structural basis is Corollary 2.1 of Chapter 2: well-definedness
does not imply establishment).
Registration 3.3 (Yang–Mills case): Object column—the four-dimensional quantum
Yang–Mills theory object satisfying the specification is awaiting construction, with the
axiom profile registered according to Chapter 7; target proposition column—the existence
and mass gap proposition not established.
What is preserved. The object of this case is a construction problem, the object column
truthfully registers that the construction is incomplete, and the proposition column is not
established in advance merely because an axiom skeleton exists.
Easily misread as. Awaiting construction is a negative verdict on the object column
(false; it is a progress state, and its removal condition is given by the protocol slot).
Registration 3.4 (Hodge case): Object column—the complex projective algebraic
variety, the cohomology class, and the algebraic cycle are all referred to; target proposition
column—Hodge conjecture not established.
What is preserved. The reference of the geometric objects is uncontroversial, and the
conjecture, as a generative proposition, awaits establishment in the proposition column.
Easily misread as. The objects being referred to makes the existence of a decision
procedure necessary (false; reference is a semantic fact, whereas a decision procedure is a
function-level fact, and the two are separated by Theorem 1 of Chapter 2).
3.3 The Two Modes of Verification
Definition 3.5 (Internal Verification Mode) [programmatic]: Verification in which,
under the declared environment E, the checker actually runs and returns accept. The
registered content includes the checker identifier, all elements of E, the run record, and
the artifact hash. This mode has the strongest registration force but also the highest cost:
it requires the registering party to actually execute the verification.
What is preserved. “verified (internal verification)” is always accompanied by repro-
ducible execution evidence.
Easily misread as. Internal verification is mathematical truth itself (false; see the
transmission chain of Proposition 3.3, establishment of truth also requires a soundness
statement).
Definition 3.6 (External Event Anchor Mode) [programmatic]: Only “the existence
of some public joint certification event” and its artifact identifier are registered; the fact
that this paper has independently verified its internal mathematical correctness is not
registered. Anchor registration must pass the following acceptability conditions: O1,
the artifact address is resolvable and the timestamp agrees with the statement; O2, the
statement text is retrievable; O3, the issuing entity and co-signing identities are verifiable;
O4, the artifact hash agrees with that recorded in the statement; O5, the hash of the
formal theorem statement in the statement agrees with the hash of the target proposition
formulation registered in this paper; O6, the checker result is reproducible in a clean
environment conforming to the E specification, or at least k independent verification
paths give consistent conclusions. Only when O1 through O6 all pass may the anchor be
registered; failure of any item triggers rollback (see Definition 3.11).
What is preserved. The external anchor is a controlled weak registration, its evidence
level is strictly stratified from internal verification, and the anchor fields (artifact address,
artifact hash, toolchain version, statement text hash, re-verification path) are indispensable.
13

Easily misread as. Passing the anchor equals that the mathematical content of the
external certification has been verified by this paper (false; the anchor registers only the
checkability of the event and the artifact, not the completion of content verification).
Rule 3.1 (No Mixed Writing of Modes) [programmatic]: The certificate status
column of the same row may not mix the two modes simultaneously; if the same case first
uses the anchor and later internal verification, the state transition follows the reversal
rule of Definition 3.10, and all records of both modes are retained in the log.
What is preserved. The verification claim of each row has a unique mode attribution,
and the evidence level is traceable.
Easily misread as. The anchor mode is a cheap substitute for internal verification
(false; the two register different contents, and the anchor cannot write the words “internal
verification”).
Proposition 3.2 (Passing the Anchor Does Not Imply Completion of Internal Veri-
fication) [proved]: The anchor acceptability conditions O1 through O6 do not include
the checker’s actual running of π; by Definition 3.5, writing “verified (internal verifi-
cation)” requires the existence of a checker run record; therefore, for a row that passes
only O1 through O6, its certificate status column cannot legally write “verified (internal
verification)”.
Proof. By Definition 3.6, O1 through O6 are checks of resolvability, consistency, hashes,
and reproduction paths, and do not include the step of executing Check_E on the target
proposition P in the capacity of the checker; by Definition 3.5, the content requirement
for internal verification registration is a record that the checker actually ran and returned
accept. When the certificate status column takes “verified (internal verification)”, the
row-level legality condition (V3 of Theorem 3.1) requires that this record exist; the anchor
procedure does not produce this record, so the writing is illegal. Q.E.D.
What is preserved. Between “the external certification event exists” and “this paper
completes internal verification” there is an indispensable procedural gap.
Easily misread as. The proposition asserts that external certification is untrustworthy
(false; it asserts only the strictness of registration stratification; the credibility of the
content of external certification is assessed by the reader outside the framework, and
within the framework only its event level is registered).
3.4 Checkers and Certificate Acceptance Conditions
Definition 3.7 (Checker) [programmatic]: Check_E(π, P) is a mechanical procedure
that, in environment E, returns accept or reject for certificate π and target proposition P.
The reliability statement of the checker itself is registered together with E: the checker
accepts π as a certificate for P if and only if π is a legal proof, legal computation record,
or legal counterexample record of P within the declared system.
What is preserved. The criterion for certificate acceptance is made explicit, and “who
accepts, and according to what” can be externally reviewed.
Easily misread as. The checker accepting means the proposition is true (false; acceptance
is a judgment at the syntactic and computational level, and truth transmission is given
by Proposition 3.3).
Definition 3.8 (Acceptance Conditions) [programmatic]: The legality conditions L0
through L4 for a transfer request inherit Theorem 2 of Chapter 2: L0, Check_E(π, P)
returns accept; L1, the verification time does not exceed t; L2, the number of recorded
rows does not exceed L; L3, the number of independent verifiers does not exceed k; L4,
14

all operations are executed in an environment conforming to the E specification. If any of
L0 through L4 is missing, the register is unchanged.
What is preserved. The acceptance conditions are conjunctive hard constraints; there
is no “partial satisfaction counts as passing”.
Easily misread as. L1 through L4 are soft indicators (false; they are the execution form
of the budget hard thresholds of Rule 2.4).
Definition 3.9 (Soundness Statement) [programmatic]: A soundness statement is a
premise registered in the register concerning a declared system S and a class of sentences
Γ, written Sound(S, Γ): every sentence provable in S within Γ is true in the standard
model. This statement itself enters the register in the capacity of a premise, its own
establishment status is registered separately, and it is not mixed with any case row; its
registered text may adopt one of two legal readings—the purely soundness reading, or
the consistency-including reading (the registered text explicitly writes “every sentence
provable in S within Γ is true, and S is consistent”). The choice of reading is registered
together with the statement and may not be replaced afterwards.
What is preserved. Every step from formal provability to model truth carries an explicit
premise, and the premise’s row number is traceable; the reading of the soundness statement
is part of the registered content, not a free variable at the interpretive level.
Easily misread as. The soundness statement is a theorem provable within the framework
(false; see Remark 3.2).
Proposition 3.3 (Transmission Chain from Verification to Establishment) [proved]:
If the certificate status column of some row is verified (internal verification), the target
proposition P belongs to the declared class of sentences Γ, and the register has registered
Sound(S, Γ) for the declared system S, and the consistency of S is in place in one of
two ways—either the register separately registers the consistency premise Con(S), or the
registered Sound(S, Γ) adopts the consistency-including reading (Definition 3.9)—then
the target proposition column may legally write “established (conditioned on Sound(S,
Γ) and the consistency premise)”; for a row that passes the anchor mode through O1
through O6, the same writing may be made only after internal verification is separately
completed beyond the anchor registration and the corresponding premises are registered.
If neither way of having consistency in place is satisfied, then any established writing in
the target proposition column does not satisfy the write conditions of this proposition,
registration incompleteness is triggered according to Definition 3.12, and the row produces
no adjudicative force until the corresponding premise row is supplemented. The premise
formulation of this proposition is aligned with Proposition 3.1(a): the latter has already
used the consistency premise separately in the write conditions of the refutation column,
and this proposition lists consistency as an explicit co-premise of the transmission chain;
there must be no split in formulation where one has it and the other does not.
Proof.
The checker acceptance record gives S ⊢P (the reliability statement of
Definition 3.7 guarantees that acceptance means legal provability), and P ∈Γ is assumed.
If Sound(S, Γ) adopts the consistency-including reading, then S ⊢P together with that
statement directly yields that P is true in the standard model; if Con(S) is registered
separately, then Con(S) excludes the degenerate case in which S proves false sentences,
and together with Sound(S, Γ) under the purely soundness reading yields the same
conclusion. The write rule of the target proposition column (Definition 3.4) permits
writing established when provability within the system, the soundness statement, and
the consistency premise are all in place, with the condition annotation retaining references
to the two premises. The converse direction is registration rejection: when the premises
15

are incomplete the register is unchanged (Theorem 2(b)), the write request does not take
effect, and the row state enters registration incompleteness according to Definition 3.12.
For the latter part, by Proposition 3.2, the anchor does not produce a checker run record,
so the first premise of the transmission chain is not satisfied and must be supplied through
internal verification. Q.E.D.
What is preserved. The output of the verifiability layer is transmitted to the
proposition column through explicit premises, and every step of the transmission leaves a
trace and is revocable; the consistency premise is, as of this version, an explicit co-premise
of the transmission chain and is no longer implicit in the default semantics of Sound; the
handling when a premise is absent is hooked to the existing meta-state mechanism, with
no room for discretionary judgment.
Easily misread as. verified automatically implies that the target proposition is estab-
lished (false; the transmission takes the soundness statement and the consistency premise
as two premises, and both premises are themselves objects of registration; their absence
means the transmission chain is broken).
Remark 3.2 (The Gödel Boundary of the Soundness Premise) [proved]: For a system
S containing sufficient arithmetic, S cannot prove its own consistency within itself (Gödel’s
second incompleteness theorem), let alone its own soundness. Therefore Sound(S, Γ) can
never be registered in the capacity of a theorem within S, but only in the capacity of an
extra-register premise; any soundness statement registered in the capacity of a theorem
within S is invalidly registered. This boundary cannot be bypassed: any reasoning claiming
to “prove within the framework that the checker is reliable, therefore the proposition is
true” disguises the premise as a theorem. Similarly, Con(S) can only be registered in the
capacity of an extra-register premise; the consistency-including reading of Sound(S, Γ)
does not prove S consistent within the framework, but merely incorporates the consistency
premise into the text of the same premise registration.
What is preserved. The framework honestly places the strongest premises outside the
register, precluding circular self-proof of soundness or consistency.
Easily misread as. The Gödel boundary renders internal verification meaningless (false;
verification establishes “provable within the system”, which is a solid record, and truth
transmission merely carries extra-register premises in addition).
3.5 Reversal and Rollback Operators
Definition 3.10 (Reversal Operator Flip) [programmatic]: Flip is the execution operator
for state transitions. Its input is the current row, the certificate π, and the requested state
transition; it is legal if and only if L0 through L4 are all satisfied (internal verification
mode) or O1 through O6 are all satisfied (external anchor mode), and the budget field B
has been instantiated (Rule 2.4). Flip’s writes are limited to three places: the certificate
status column is rewritten to the new state; the protocol slot column is updated—slots
are divided into two kinds, certificate slots and interface slots, certificate slots being filled
by the accepted π, interface slots being filled by the accepted formal specification (such
as the input encoding format); one Flip may fill multiple slots, the content of each slot
independently passing its acceptance check, with the update rule V ←V ∪the slots filled
this time, X ←X minus the slots filled this time; the history log column appends one
transition record. Only when X is emptied and all acceptance conditions are satisfied
may the certificate status column be rewritten from suspension to verified.
What is preserved. Reversal is a constrained local rewriting; slots are independently
16

accepted one by one, and filling multiple slots at once does not lower the acceptance
standard of any slot.
Easily misread as. Emptying X automatically means verified (false; L0 through L4 or
O1 through O6 must also pass as a whole and B must be instantiated).
Definition 3.11 (Rollback Operator Rollback) [programmatic]: The triggering
situations for Rollback are: an anchor condition fails after the fact (artifact hash mismatch,
statement withdrawn, reproduction failure), the checker reliability statement is withdrawn,
or the budget field is audited as uninstantiated. Rollback’s writes are limited to two places:
the certificate status column is written back to the rollback target state (suspension or
registration incomplete); the history log column appends one rollback record, stating the
triggering situation, the original state, and the new state. Rollback may not rewrite the
object registration column or the target proposition registration column, and may not
rewrite or delete any existing log entry or supporting-material position.
What is preserved. Revocation is also a procedural event, the audit trail only grows
and never shrinks, and history cannot be rewritten.
Easily misread as. Rollback erases the previous verification work (false; the supporting-
material positions and the log are fully retained, and when the conditions are satisfied
again it can be restored via Flip).
Remark 3.3 (The Relation between the Operators and the Conservation Invariant)
[proved]: What Theorem 2 of Chapter 2 gives is the invariant—no legal transition may
rewrite the object column or the proposition column, history is append-only, and the
register is unchanged when conditions fail; Definitions 3.10 and 3.11 give the constructive
list of transitions permitted by that invariant. The invariant constrains the extension of
the list: any new operator that contains a write operation on the object column or the
proposition column, or contains an overwrite operation on the log, breaks the preservation
step of the inductive proof of Theorem 3.1 and may not enter the register.
What is preserved. The extension of the rule set has a definite legal boundary, and the
closure of the framework can be audited.
Easily misread as. The list exhausts all legal operations (false; the list is the current
constructive instance, and extensions are constrained by the invariant but not enumerated
by it).
3.6 Register Conservation: Legality Strengthened
Definition 3.12 (Registration Incomplete) [programmatic]: Registration incomplete is
a meta-state of the certificate status column, at a different level from verified, falsified,
and suspension: it indicates that the registration of the row itself is incomplete (missing
fields, B uninstantiated, modes mixed, premise row missing). When the meta-state is
triggered, the row produces no adjudicative force and only indicates the direction of
supplementation.
What is preserved. Register-surface problems are separated from mathematical verdicts,
and registration defects are not misread as mathematical states.
Easily misread as. Registration incomplete is a fourth kind of verdict (false; it does not
belong to the verdict sequence and cannot be written into the r slot of the suspension
quintuple).
Theorem 3.1 (Register-Legality Invariant) [proved]: In a legal register, the
following row-level conditions V1 through V5 are preserved under any sequence of Flip
and Rollback: V1, field types are correct, each item of the quadruple resides in its own
17

column, with no mixed writing; V2, all four items of the budget field are instantiated, with
no exception for rows registered as verified or falsified; V3, rows whose certificate status
column is verified (internal verification) or falsified have a checker acceptance record
satisfying the E specification, and rows that are verified (external event anchor) have an
anchor field registration passing O1 through O6; V4, after any transition the values of the
object registration column and the target proposition registration column are the same as
before the transition; V5, all established writings in the target proposition column carry
a reference to the Sound(S, Γ) premise, and the not established and refuted writings
each carry their basis record.
Proof. Induct on the length of the transition sequence. Base case: when the initial
row is initialized according to Definitions 3.1 through 3.4 and Rule 2.4, V1 through V5
are guaranteed by the registration procedure. Inductive step: assume the current state
satisfies V1 through V5. Consider one Flip: its writes are limited to the certificate status
column, the protocol slot column, and the history log column (Definition 3.10), with no
write operation on the object column or the proposition column, so V4 is preserved; V1
and V2 are preserved by Flip’s preconditions (B instantiated, modes not mixed); V3 is
preserved by the conjunctive precondition of L0 through L4 or O1 through O6; V5 is
preserved by the transmission chain of Proposition 3.3—established writings occur only
when the soundness statement is in place, and the condition reference is registered with
the writing. Consider one Rollback: its writes are limited to the certificate status column
and log appending (Definition 3.11), so V4 is directly preserved; the rollback target state
is suspension or registration incomplete, no new verified or falsified rows are produced,
and V2 and V3 have no new obligations; V1 and V5 are unaffected by the two writes. By
induction, V1 through V5 are preserved under any finite operation sequence. Q.E.D.
What is preserved. The field conservation of Theorem 2 of Chapter 2 (the core of V4)
and the row-level legality of this chapter (V1, V2, V3, V5) are merged into one inductively
maintainable invariant system, and each row of the register can be audited item by item
at any time.
Easily misread as. The invariant guarantees the correctness of the registered content
(false; it guarantees the legality of the registration, while correctness is borne by the
checker and the soundness premise at their respective levels, and this framework does not
guarantee across levels).
Remark 3.4 (The Boundary of This Chapter) [proved]: What this chapter delivers is
the type system and operational calculus of the register, and the force of all its theorems
is confined to the interior of the register; any judgment concerning the truth value of
a concrete case must be written along the transmission chain of Proposition 3.3 and
conditioned on the registered premises, and even after writing it remains a registration
act rather than a mathematical adjudication. The case reviews of downstream chapters
(Chapters 5 through 8) use only the registration language of this chapter to fill in the
rows; any verdict type not provided by this chapter may not be invented by downstream
chapters.
What is preserved. The completeness and the closure of the registration language
hold simultaneously, and every cell of the verdict table throughout the work has a type
attribution.
Easily misread as. The type system replaces mathematical judgment (false; what it
replaces is the mixed writing of judgments, not the judgments themselves).
18

4
Three Layers and Jurisdiction
Syntactic layer
Object registration
Proposition registration
Verifiability layer
Composite gap
Cross-layer ex-
emption forbidden
Each conclusion stays in its authorised field
Figure 2: The four registration dimensions and the jurisdiction boundary.
Chapter 2 gave the criteria, rules, and conservation invariants of the three-layer framework,
and Chapter 3 gave the type system of the register. This chapter completes the interface
between the two: the three-layer framework is not three parallel output machines, but a
division of jurisdiction over four registration dimensions—the semantic existence layer is
split within the type system into the two dimensions of object registration and proposition
registration. After the interface, each dimension speaks only its own language, each kind
of speech has its own column, and the jurisdiction table thereby changes from a flat table
into an index of the register.
4.1 From the Three-Layer Framework to Four Registration
Dimensions
In the original formulation of the three-layer framework, the semantic existence layer
simultaneously bears two kinds of output: what existence state an object is in, and
whether a proposition has been established. The type system of Chapter 3 shows that
these are two registration columns of different types, and that forcibly merging them is
precisely the source of the conflation of “object existence” and “proposition truth value”.
On this basis, this chapter implements the three-layer framework as four registration
dimensions.
Convention 4.1 (Registration of Jurisdiction Dimensions) [programmatic]: The
three-layer framework is implemented on the register of Chapter 3, with four jurisdiction
dimensions in total: the syntactic layer governs expressions and axiom systems, outputting
well-formedness judgments; semantic object registration governs the reference or construc-
tion status of objects in the standard model; semantic proposition registration governs the
truth-establishment status of target propositions, registered relative to the declared system
S; the verifiability layer governs certificates and records within the budget quadruple,
outputting certificate status. Every registration must be able to specify its dimension and
column; sentences that cannot specify dimension and column may not enter the register.
What is preserved. The three-layer framework has a type carrier; “which layer is
speaking” and “which column the speech is written into” correspond one-to-one. Easily
misread as. The four dimensions are four independent review agencies (false; they are
19

four jurisdiction faces on the same register, sharing the conservation invariants and budget
threshold of Chapter 3).
4.2 The Jurisdiction Table
Table 1: Four Registration Dimensions: Objects of Review and Outputs
Dimension
Object of review
Output
syntactic layer
expressions and axiom systems
well-formed / contradictory / undecidable whether
well-formed
semantic object
registration
referential or construction status
of the object in the standard
model
referred to / constructed / awaiting construction / no
satisfying object
semantic proposition
registration
truth-establishment status of the
target proposition (relative to
the declared system S)
established / not established / refuted
verifiability layer
certificates and records within
budget
verified / falsified / suspension
Table 1: Review objects and outputs of the four registration dimensions
Table note (1): The output column of the verifiability layer does not include “registra-
tion incomplete”. Registration incomplete is a meta-status: it describes the completeness
of the registration row itself (Definition 3.12), and is not a member of the case verdict
sequence; to list it in the output column is to let a cell missing fields masquerade as
mathematical content. When the meta-status is triggered, that row produces no verdict
force and only indicates the direction of completion.
Table note (2): “verified” only means that the certificate check passed; whether it can
entail that the target proposition is established depends on the verification mode, checker
reliability, consistency of the base system, and the corresponding soundness statement.
This note is a compressed formulation of Proposition 3.2 and Proposition 3.3: passing
in anchor mode produces no internal verification record; if internal verification lacks a
soundness statement, the transmission chain breaks; and the soundness statement itself
is constrained by the Gödel boundary of Remark 3.2. If any of the four conditions is
missing, there is no registered bridge between “verified” and “established”.
Table note (3): The third value output by the syntactic layer, “undecidable whether
well-formed”, is an honest output rather than a defect. It is used in two kinds of situation:
the expression has not yet been fully formalized, and well-formedness depends on the
choice of formal system; or the well-formedness question is entangled with an undecided
property such as the consistency of some system, and by Gödel’s second incompleteness
theorem there is no decision procedure within the system. The existence of the third value
prevents the syntactic layer from being forced to give a pseudo-precise judgment because
of the pre-formal state of an expression.
Table note (4): “constructed” in semantic object registration is what Chapter 3
calls construction achieved; all value constraints on the two columns are governed by
Definition 3.3, Definition 3.4, and Proposition 3.1, and this table sets no separate
values.
Remark 4.1 (The non-verdict nature of the jurisdiction table) [programmatic]:
Every cell of Table 1 is a jurisdiction declaration—what that dimension has the right to
say, and with what as output—and not a judgment of any concrete case. No case name,
no truth assertion, and no verification status appears in the table; all case-by-case content
is left to Chapters 5 through 8 to fill in according to the language of this table.
20

What is preserved. The jurisdiction table is separated from the verdict table; the former
closes the legal sentences of the language, the latter uses this language. Easily misread
as. The jurisdiction table itself makes preliminary verdicts on cases (false; no place in the
table points to a concrete case).
4.3 Cross-Dimensional Non-Implication Relations
Half of the force of the jurisdiction table is negative: the outputs of the dimensions do
not imply one another. This section turns “mutual non-implication” from a slogan into
demonstrable statements, giving the basis for each item, so that downstream chapters can
cite specific non-implication items rather than appeal vaguely to layering intuition.
Proposition 4.1 (Cross-dimensional outputs do not imply one another) [proved]:
i Well-formedness at the syntactic layer does not imply referred to in semantic object
registration.
ii An object being referred to does not imply that the target proposition is estab-
lished.
iii verified at the verifiability layer does not imply that the target proposition is
established.
iv The target proposition being established does not imply verified at the verifiability
layer.
v suspension at the verifiability layer does not imply a syntactic-layer defect, does
not imply any negative value in the object column, and does not imply that the target
proposition is not established or falsified.
vi The target proposition being falsified does not imply “no satisfying object” in the
object column.
Proof. The structural basis is given item by item.
i Take the expression “x is an even prime and x is greater than 2”: it is well-formed
in the language of arithmetic, but has no satisfying object in the standard model, so
the object column should be filled with “no satisfying object” rather than “referred to”.
Well-formedness is a property at the level of derivability, reference is a property at the
level of model theory, and the two constrain different objects.
ii This is a restatement of Corollary 2.1 of Chapter 2 [proved], whose structural
instance is given by Theorem 1 [proved]: the index set of total recursive functions is
well-defined (referred to), while truncated-level checkability and global decidability are
separated, and the establishment of the target proposition does not arrive automatically
with reference.
iii Two independent reasons. First, passing in anchor mode O1 through O6 produces
no checker run record, and by Proposition 3.2 [proved] internal verification cannot be
written down; second, even if internal verification is completed, the transmission chain by
Proposition 3.3 [proved] still requires Sound(S, Γ) and the consistency premise to be in
place, and that premise, constrained by Remark 3.2, cannot be registered in the capacity
of an in-system theorem.
iv Establishment requires only provability within the declared system, whereas ver-
ifiability additionally requires that the certificate deliver a re-verifiable record within
the budget quadruple. The standard fact of their separation comes from the speed-up
phenomenon of proof length: Gödel’s speed-up theorem gives non-elementary speed-up
of proof length under theory extension, and Statman’s classical result on lower bounds
for shortest proof length (reference [13]) gives a separation between formula length and
21

shortest proof length (the classical formulation and modern restatement of this result
are found in the corresponding chapter of reference [14]); hence there exist statements
that are established in a stronger system but whose shortest proof length exceeds any
given record-row upper bound L, and which within the budget (t, L, k, E) can only be
registered as suspension. Establishment and verifiability are two kinds of constraint: the
former belongs to the proposition column, the latter to the certificate column.
v suspension, by Definition 2.3, registers the absence of a protocol slot and is a
procedural status of the certificate-status column; it contains no judgment about expression
well-formedness (syntactic layer), object reference (object column), or proposition truth
value (proposition column). To read suspension as any of the above judgments is a
cross-layer reading without a registration carrier.
vi When the target proposition is falsified, the objects it involves may still be referred
to or even constructed. Counterexample structure: if P = NP were falsified, the
two language classes P and NP would remain intact as objects—the proposition column
would be changed to falsified, while the object column would remain constructed. “No
satisfying object” enters the column only in the case of constructive falsification, and its
triggering condition is stipulated by Proposition 3.1 and Definition 3.3, not triggered
in a chain by the value of the proposition column. Q.E.D.
What is preserved. The six non-implications give a complete negative list of cross-layer
inferences; any downstream sentence of the form “because some dimension outputs some
value, another dimension outputs some value” can find its corresponding prohibition
in this list. Easily misread as. Non-implication denies legitimate interfaces between
dimensions (false; the transmission chain of Proposition 3.3 is a legitimate interface; it is
constrained by premises and is entirely different in nature from unconstrained cross-layer
inference).
4.4 Jurisdiction Declarations
Convention 4.1 gave the division of dimensions, and Proposition 4.1 gave the negative
boundary. This section states the jurisdiction of each dimension in positive form, to be
used together with rules R1 through R3 of Chapter 2—the rules forbid using the passing
of one layer to exempt the deficiency of another, while the jurisdiction declarations explain
what each layer can do on its own face.
Statement 4.2 (Jurisdiction declarations) [programmatic]:
Jurisdiction of the syntactic layer: to decide whether an expression is well-formed in
a given formal system and whether it conflicts with known theorems of that system; its
output changes no other column in the register.
Jurisdiction of semantic object registration: to decide the reference and construction
progress of an object, registering one of four values; it has no right to output any status
of the target proposition, nor to declare the proposition established because the object
has been constructed.
Jurisdiction of semantic proposition registration: to register established when in-
system provability holds and the soundness statement is in place (conditioned on that
statement), and to register falsified when the basis for falsification is accepted; it has no
right to output the construction progress of the object, nor to rewrite the certificate-status
column.
Jurisdiction of the verifiability layer: to accept or reject certificates within the instan-
tiated budget, and to reverse or roll back certificate status; by Theorem 2 [proved] and
22

Theorem 3.1 [proved], all its legal operations have an empty write set on the object
column and the proposition column.
What is preserved. The “can” and “cannot” of each dimension have an execution
mechanism at the register level; jurisdiction is not a rhetorical description of division of
labor. Easily misread as. The jurisdiction declarations grant each dimension the power
to independently judge the truth value of cases (false; truth establishment is registered
only through the transmission chain of Proposition 3.3, and is always conditioned on
premises outside the register).
4.5 Layering of Meta-Status
Remark 4.2 (Meta-status and verdict status are not on the same layer) [proved]:
Registration incomplete and verified, falsified, suspension are not predicates of the
same kind. The latter are verdicts predicated of a case’s certificate status, whereas the
former is a completeness judgment predicated of the registration row itself; the subject
of the former is the register face, the subject of the latter is the case. The formal trace
of this categorical difference is: registration incomplete does not enter the r slot of the
suspension quintuple (expressly stipulated by Definition 3.12), while the three kinds of
verdict each have their own writing conditions and evidential-record requirements (V3 and
V5 of Theorem 3.1). If the meta-status were elevated to a fourth verdict, a row missing
fields would carry spurious mathematical content, and the inductive preservation of V1
through V5 would also fail at the base case—an incomplete initialization row would be
mistaken for the starting point of a legal verdict sequence.
What is preserved. Defects of the register face are always reported in the language
of the register face and are never mistaken for mathematical signals. Easily misread
as. Meta-status prompts are negligible formatting flaws (false; a row that triggers the
meta-status produces no verdict force at all, and its actual consequence is that the entire
row is suspended).
4.6 Boundaries of This Chapter
What this chapter delivers is the jurisdiction index of the registration language: four dimen-
sions, their respective review objects and outputs, six cross-dimensional non-implications,
a set of jurisdiction declarations, and the layering of meta-status. No output not listed in
Table 1 may be written by any chapter; no implication already denied by Proposition
4.1 may be used by any argument. Outside the jurisdiction table, this chapter makes not
a single word of judgment on concrete cases—that is the work of Chapters 5 through 8
under exactly the same registration language.
5
The Riemann Hypothesis
Chapter 5
The Riemann Hypothesis
The Riemann hypothesis was proposed by Riemann in 1859, asserting that the real
part of every nontrivial zero of the ζ function is 1/2. Following the registration language
of Chapter 3, this chapter decomposes the case into four fields—object registration,
proposition registration, verifiable registration, and budget registration—and fills them in
one by one; any external material that this paper cannot independently verify is registered
23

uniformly at the event level and hooked back for rollback according to the anchor protocol
of Chapter 3.
5.1 Case Statement and Syntactic-Layer Review
Statement 5.1(a) (formalizable) [proved]: the Riemann hypothesis can be formalized
in second-order arithmetic and in ZFC. Proof sketch: the ζ function is defined by the
Dirichlet series in Re(s) > 1, and analytic continuation and the functional equation are
constructible in ZFC; the “nontrivial zeros” are separated from all zeros by an explicit
characterization (zeros other than s = −2, −4, −6, . . .); “real part equal to 1/2” is a
definable property of complex numbers. Composition yields the formalized sentence.
What is preserved. The syntactic-layer review has a legitimate object, and the framework
can interface with it directly. Easily misread as. Formalizability implies that the
sentence is decidable within the system (false; formalizability is a syntactic property,
whereas decidability, by Theorem 1 of Chapter 2, is a fact at another layer).
Statement 5.1(b) (no contradiction record) [measurement]: since its proposal to
the present, the formalized sentence has not derived a contradiction in any recognized
system; this is an observation at the level of the literature record, and is evidence, not a
theorem.
What is preserved. The syntactic layer currently outputs “well-formed,” and there
is no record of conflict with known theorems. Easily misread as. A no-contradiction
record proves relative consistency (false; relative consistency is a proof-theoretic assertion,
whereas a no-conflict record supports only “no conflict has been seen so far”).
5.2 Object Registration and Proposition Registration
Statement 5.2 (objects referred to) [proved]: the ζ function and the set of nontrivial
zeros are already referred to in the standard model.
Proof: the series converges in
Re(s) > 1 and defines a holomorphic function; the functional equation completes the
analytic continuation, yielding a meromorphic function on the whole plane; the zero
set of a meromorphic function is a well-defined discrete point set; after removing the
trivial zeros (negative even points), the set of nontrivial zeros is well defined by the same
characterization. All constructions are carried out within the standard model, with no
unresolved existence premises.
What is preserved. The object field can legitimately be filled in as “referred to.” Easily
misread as. The zero set being referred to implies that its structural properties are
established (false; reference guarantees only that the set is well defined, whereas “all real
parts equal to 1/2” is a structural-property proposition about that set and can only be
registered in the proposition field).
Remark 5.1 (computability of individual zeros) [proved]: given a height interval,
the argument principle together with Newton iteration can isolate and approximate the
zeros within the interval to arbitrary precision. Hence for this case, at the instance level,
both “each zero can be located” and “each truncated proposition can be verified” hold;
combined with Remark 2.1 of Theorem 1 of Chapter 2, individual computability and
global decidability are two independent variables, and this case provides a concrete form
in which the former holds while the latter remains long unresolved.
What is preserved. If the grounds for suspension in this case cited “objects not
computable” or “individuals inaccessible,” there would be no carrier for them in the
24

register. Easily misread as. Individual computability implies that the global proposition
is decidable (false; Theorem 1 has already given a structural proof that the two are
separate).
Registration 5.1 (object registration) [programmatic]: continuing Registration
3.1—object field: the ζ function is referred to; the set of nontrivial zeros is referred to.
What is preserved. The final value of the object field agrees with the template of
Chapter 3 and is unique throughout the paper. Easily misread as. Completion of
object-field registration is equivalent to completion of the case review (false; each of the
four fields has its own registration, as set out below).
Registration 5.2 (proposition registration) [programmatic]: the target proposition
“the real part of every nontrivial zero is 1/2” is registered as not established, registered
relative to the declaration system S; this paper has not registered the premise line
Sound(S, Γ), so by Proposition 3.3, any write of “established” currently has no transmission
chain to support it.
What is preserved. The proposition field truthfully registers the not-established status,
and that status will not be rewritten by activity in the certificate field (Theorem 2; V4
and V5 of Theorem 3.1). Easily misread as. The existence of an external certification
event will cause the proposition field to be rewritten accordingly (false; writes to the
proposition field pass only through the transmission chain of Proposition 3.3, which is a
separate legitimate route from the status reversal of the certificate field).
5.3 Registration Form of Truncated Verification Records
Published literature contains numerical verification records for truncated families of zeros
(the work of Platt and Trudgian and others): for all zeros up to a certain height bound,
the computational record gives a verification that their real part is 1/2. In the language
of Theorem 1(i) of Chapter 2, each truncated proposition in such records carries a finite
mechanical certificate and is legitimate registration content verifiable at the truncated
level.
Remark 5.2 (numerical slot pending verification) [programmatic]: the correspon-
dence between the height values recorded in the public bibliography and the values
paraphrased in the main text was not fully checked word by word at the time of registra-
tion in this chapter. The in-register handling is: register only that “published truncated
verification records exist,” and place the specific height values into the pending-verification
slot of the protocol-slot field; before verification is complete, the specific values may not
be cited anywhere in the paper. This arrangement isolates numerical instability in a single
slot, and the remaining registrations are not thereby destabilized.
What is preserved. Existence assertions and numerical assertions are stratified: the
former enters the register immediately, while the latter does not enter any argument before
verification. Easily misread as. Pending-verification status means the records do not
exist (false; existence is undisputed, and only the correspondence between the values and
the bibliography is pending).
5.4 External Certification Event and Anchor Registration
Program event registration: on November 20, 2026, a Lean formalization library of about
seventeen million lines was released through public channels (releaser Alpöge), depending
only on the standard mathematics library; the next day, a joint certification statement
25

was released. This paper’s citation of the above material is limited to the event level as
stated in the public text.
Statement 5.3 (event-level paraphrase of the certificate structure) [programmatic]:
according to the public text, the structure of the certificate is not to access all zeros point
by point, but to impose a global upper bound on the growth of a class of weighted sums
and then infer the locations of the zeros via a standard equivalence. This paper does
not independently verify the correctness of that structural description; this statement
is a paraphrase of external material and must not be cited as a premise in this paper’s
internal arguments.
What is preserved. The framework can obtain structural information about the certifi-
cate, but its evidential level is explicitly downgraded to the event level. Easily misread
as. This paper has verified the proof structure (false; what is registered here is the content
stated in the public text, and the verification status is given in Rule 5.1).
Measurement 5.1 (time interval from release to certification) [measurement]: the
timestamps recorded in the public text show that the interval from release to the joint
certification statement is about one day. The source is a quotation from the public text,
not a measurement made by this paper; it is evidence, not a theorem. By Rule 2.4, before
the budget field is instantiated, this observation yields no conclusion about speed or
feasibility.
What is preserved. The temporal information is truthfully registered, and at the same
time its evidential level and scope of prohibition are marked together. Easily misread
as. An interval of about one day proves that such reversals are generally rapid (false; this
is a single-case observation, and while the budget is uninstantiated it cannot even support
a feasibility argument).
Rule 5.1 (source verification and rollback hooking) [programmatic]: this paper’s
item-by-item verification status for O1 through O6 of the joint certification is incomplete.
The rollback trigger has been hooked: if the joint certification is not reproducible through
publicly searchable channels, or if the artifact hash does not match what is stated in
the declaration, the registration of this case executes a rollback according to Definition
3.11—the certificate-status field is rewritten as suspension (external anchor invalid), a
rollback record is appended to the history log, and the object-registration field and the
target-proposition registration field remain unchanged.
What is preserved. The invalidation path of the external anchor is a pre-registered
procedure; upon invalidation the case automatically returns to suspension, with no ad hoc
adjudication required. Easily misread as. Hooking a rollback is equivalent to prejudging
that the certification must fail (false; hooking defines only the procedure upon invalidation
and takes no position on the final verification result of the certification itself).
5.5 Current Registration Status and Upgrade Path
Registration 5.3 (verifiable registration and current marker) [programmatic]: budget
field—B is uninstantiated, and the meta-status “registration incomplete” is triggered.
Suspension quintuple—P is the Riemann hypothesis; V contains the truncated-verification-
record slot (records exist, numerical slot pending verification) and the external-anchor
slot (event registered); X contains the item-by-item verification records for O1 through
O6, the instantiation of the budget quadruple, and the internal verification records and
Sound(S, Γ) premise registration required to reach the proposition field; r explicitly cites
“budget uninstantiated” and “anchor verification incomplete” in X. Current marker of
26

the certificate-status field: suspension (external certificate anchor pending verification).
Program-event marker: the November 2026 joint certification event is registered.
What is preserved. Each field of this case currently has either a definite value or an
explicit missing item, and all missing items enter the set X, so the release conditions can
be externally reviewed. Easily misread as. The current marker denies the value of the
joint certification event (false; the event is retained in the register as a program-event
marker, see Remark 5.3).
Proposition 5.1 (compliance of the current registration) [proved]: Registration 5.3
satisfies V1 through V5 of Theorem 3.1. Proof: V1, this chapter registers by field, and
each component of the quadruple occupies its own field; V2, the status field has not
registered verified or falsified, so the uninstantiated B does not trigger its constraint;
V3, there is no verified or falsified declaration, and the anchor material is stored in the
slot field and does not constitute a status declaration; V4, all operations in this chapter
are registration acts rather than transitions, and the values of the object field and the
proposition field remain unchanged; V5, the proposition field is not established, so there
is no write obligation. At the same time, the current registration of “verified” on this row
is illegal: by Rule 2.4, an uninstantiated B cannot support verified; by Proposition 3.2,
the existence of an anchor event is not equal to completion of internal verification. Q.E.D.
What is preserved. Suspension (external certificate anchor pending verification) is the
only compliant marker for this case under the current evidential state, and this conclusion
is derived from the framework rules rather than chosen at discretion. Easily misread as.
Compliant registration means that the Riemann hypothesis is judged unresolved within
the framework (false; the framework registers certificate status and does not adjudicate
mathematical truth, and “not established” in the proposition field is a registration fact).
Rule 5.2 (upgrade conditions) [programmatic]: this case upgrades from suspension
(external certificate anchor pending verification) to verified (external event anchor) if and
only if the following five conditions are all satisfied: all four items of B are concretized; E
contains the public artifact address, artifact hash, and toolchain version or commit; the
declaration-text hash and the formalized-theorem-statement hash are reviewable; at least
k independent verification paths reproduce within t; and the rollback trigger conditions are
hooked. Once the five conditions are satisfied, Flip is executed according to Definition 3.10.
In addition: verified (external event anchor) itself still does not support an established
write to the proposition field; that write additionally requires internal verification records
and the Sound(S, Γ) premise to be registered according to Proposition 3.3.
What is preserved. The upgrade path is a conjunctive checklist of five conditions,
each item checkable; the gap between certificate-field upgrade and proposition-field
establishment is explicitly retained. Easily misread as. Upgrading to verified (external
event anchor) is equivalent to the Riemann hypothesis being established (false; the
transmission chain between the two fields is an independent second procedure).
Remark 5.3 (calibration value of the program-event marker) [proved]: before the
upgrade is completed, the program-event marker has already assumed the calibration
function of this case for the framework: it registers the fact that “a global certificate
channel that does not access individuals point by point has appeared at the level of the
public literature.” This fact suffices to correct a class of erroneous obstacle diagnoses (see
Remark 5.4), while at the same time carrying no adjudicative force—the separation of
event markers from adjudication markers is precisely the direct effect of the type system
of Chapter 3.
What is preserved. Calibration value and adjudicative force are separated, and this
27

case still contributes to the framework in the unupgraded state. Easily misread as.
Calibration value constitutes a guarantee of the event’s authenticity (false; whether it is
guaranteed depends on the verification results for O1 through O6, which are currently
incomplete).
5.6 Framework Lessons of This Case
Remark 5.4 (a universal quantifier does not constitute grounds for non-verifiability)
[programmatic]: in this framework, the conditions for using “involves non-computable
individuals” or “a universal quantifier covers infinitely many individuals” as grounds for
suspension are tightened to the simultaneous satisfaction of the following three: (i) there
is no finite representation at the object layer; (ii) the key property has no instance-level
decision procedure; (iii) there is no boundedness or structural argument channel leading
to the global conclusion. At the event level this case constitutes an instance in which
condition (iii) fails: the certificate structure stated in the public text does not access zeros
point by point, but reaches the conclusion via a global upper bound. If any one of the
three conditions is missing, the grounds may not be registered. These three are procedural
registration rules and do not constitute an assertion that any particular proof exists.
What is preserved. “Non-computable individuals” changes from a catchphrase into a
conditional registration ground, and this case marks the location where condition (iii)
fails. Easily misread as. This case proves that a global argument channel necessarily
exists (false; the remark registers only the appearance of one channel as stated in the
public text, and existence does not assert necessity).
Remark 5.5 (separation of program status and status adjudication) [proved]: ac-
cording to the public text, the certificate is delivered in the form of a derivation record
on the foundation of classical ZFC and the standard mathematics library, introducing
no alternative axiom system. Regardless of the subsequent verification result of that
event, the output of the verifiability layer in this case is always the program status of the
certificate-status field and does not constitute an adjudication of the status of the Rie-
mann hypothesis—this is the concretization of the conservation property of Theorem 2 of
Chapter 2: even if the upgrade is completed, what is rewritten is only the certificate-status
field, the protocol-slot field, and the history log.
What is preserved. No layer crossing occurs throughout this case: no result of certificate
activity automatically rewrites the object field or the proposition field. Easily misread as.
Program status is forever unrelated to mathematical truth (false; the two are legitimately
linked through the transmission chain of Proposition 3.3, and what this remark excludes
is only the illegal route of the flip operator).
Registration conclusion of this case: object field—the ζ function and the zero set are
referred to; proposition field—the Riemann hypothesis is not established; certificate-status
field—suspension (external certificate anchor pending verification), with the program-event
marker in the register; budget field—uninstantiated, registration incomplete triggered. The
release path from suspension is procedural: first instantiate B within the budget quadruple,
then complete O1 through O6 item by item and hook the rollback, and Flip upgrades
the certificate status; thereafter, if internal verification and a soundness declaration are
further registered, the proposition field may write established along Proposition 3.3. Only
the contents of the protocol slot can change; whether the Riemann hypothesis itself holds,
this paper takes no position and does not predict any reversal time.
28

6
P versus NP
Chapter 6 is P versus NP.
The P versus NP problem asks whether two language classes are equal. This chapter
fills in the present case according to the registered-language columns of Chapter 3: the
object column registers the construction status of the two language classes, the proposition
column registers the establishment status of the equality proposition, and the certificate
status column registers suspension and its missing slots. This case also clarifies two
popular obstacle diagnoses—one misreads the defining device as a physical device, and the
other misdescribes the consequence of the falsification case as a universal assertion—both
of which have the same root cause: mixed registration types.
6.1 Definitions, object registration, and proposition registration
Statement 6.1 (Definition) [programmatic]: P is the class of languages decidable by
a deterministic Turing machine in polynomial time; NP is the class of languages for which
there exists a witness of polynomial length, and the witness can be verified by a verifier
in polynomial time: L ∈NP if and only if there exist a polynomial p and a deterministic
Turing machine VL such that x ∈L if and only if there exists y of length not exceeding
p(|x|) such that VL accepts on input (x, y). The above definition is the baseline for all
registrations in the present case and is not changed within this chapter.
What is preserved. The membership criteria of the two classes are explicitly fixed,
so that all later assertions of "constructed" and "verifiable" have determinate meanings.
Easily misread as. The existential quantifier in the definition promises the physical
accessibility of the witness (incorrect; see Remark 6.1).
Statement 6.2 (Objects constructed) [proved]: P and NP are constructed as
objects. Proof: both are given by the explicit defining formulas of Statement 6.1—the
classes are defined by machines and running-time constraints, and membership in the
classes is given directly by the structure determined by the defining formulas. A construc-
tive definition is itself the way the object is given; there is no gap of "object awaiting
construction." Hence the object column takes "constructed."
What is preserved. The "constructed" entry in the object column is a determinate
fact at the level of definition, with no existence controversy whatsoever.
Easily misread as. The completion of the construction of the classes implies the
establishment of the class-equality proposition (incorrect; this is the direct application
of Corollary 2.1 of Chapter 2 in the present case: well-definedness does not imply
establishment).
Registration 6.1 (Object registration) [programmatic]: Following Registration
3.2—object column: the two language classes P and NP are constructed.
What is preserved. The final value of the object column is consistent with the
template of Chapter 3.
Easily misread as. The value of the object column has any transfer power over the
proposition column (incorrect; there is no write rule between the two columns).
Registration 6.2 (Proposition registration) [programmatic]: The target proposi-
tion P = NP is registered as not established, registered relative to the declaration system
S; this paper does not register the premise line Sound(S, Γ), and any "established" entry
in the proposition column currently has no transmission chain to support it.
29

What is preserved. The truth-value status of the equality proposition and the
construction status of the object column are separated into two columns.
Easily misread as. The clearer the definitions of P and NP, the closer P = NP is
to being established (incorrect; clarity of definition and establishment of truth value are
different constraints).
6.2 Clarification of obstacle diagnoses (I): the defining device is
not a physical device
Remark 6.1 (The non-physical diagnosis does not hold) [proved]: A popular
obstacle diagnosis is: the "guessing" of a nondeterministic Turing machine requires
exponentially many parallel branches, violating physical conservation, and therefore NP
is built on a non-physical model. This diagnosis does not hold, for three reasons. First,
nondeterminism is a defining device: x ∈L if and only if there exists a witness accepted
by VL; the semantics of the existential quantifier is satisfaction of a condition, not an
execution process; defining a class does not require implementing the class. Second,
misreading the defining device as an implementation device confuses a semantic question
with an engineering question: even if all physical machines are deterministic, the definition
and properties of NP as a mathematical class are unaffected. Third, the physical constraint
invoked by this diagnosis is a Landauer-type thermodynamic lower bound, which constrains
the energy consumption of irreversible operations in a concrete implementation; asymptotic
complexity constrains the growth order of the number of steps with input size; the two
have different dimensions and different objects, cannot be substituted for each other, and
cannot serve as obstacles for each other.
What is preserved. In the suspension-reason ledger of the present case, "the NP
model is non-physical" has no registration carrier and must not enter the r slot.
Easily misread as. This remark asserts that nondeterminism can be realized in the
physical world (incorrect; the remark only asserts that the mathematical problem does
not depend on that physical problem, and takes no position on physical realizability).
6.3 The verification side: a family of verifiers registered by
language
Statement 6.3 (Structure of the verification side) [proved]: For each concrete L ∈
NP, the verification-side protocol VL is already available: VL is a deterministic Turing
machine that decides the witness relation, and there exists a polynomial pL such that
verification is completed within pL(|x|) + |y| steps; the verification record given a witness
can be mechanically rechecked. At the same time, there is no unified protocol on the
verification side that is detached from concrete languages: any "universal verifier" must
receive language descriptions in some encoding, and its correctness condition will in turn
depend on the VL of each encoded language; a unified shell does not constitute new
verification content. Hence the verification side exists in the register in the form of a
family of slots {VL}, registered language by language.
What is preserved. The passability of the verification side is precisely stated as
"the verification protocol for each fixed language is already available," not as "there exists
a universal verifier."
Easily misread as. There exists a universal protocol on the verification side await-
ing discovery (incorrect; registration by language is a structural fact, not a temporary
30

engineering limitation).
Remark 6.2 (Search and decision are equivalent on a fixed language) [proved]:
For a fixed L ∈NP, the following two items are equivalent within a polynomial budget:
there exists a decision procedure for L; there exists a witness search procedure for L
(producing a witness or reporting its nonexistence in polynomial time). Proof: search plus
verification is decision—x ∈L if and only if the search finds a witness accepted by VL,
which is a direct corollary of the completeness direction; decision is degenerate search.
Hence for a fixed language, "missing on the search side" and "missing on the decision side"
are registered as the same slot and must not be listed as two independent missing items.
What is preserved. The statement of the missing slot is unified as "decision-proof
protocol," avoiding the artificial creation of a double absence.
Easily misread as. A unified search procedure over all of NP is therefore also not
missing (incorrect; the remark holds only for fixed languages, and a universal unified
procedure is precisely the content of P = NP awaiting proof).
6.4 The correct consequence of the falsification case
Proposition 6.1 (Conditional structural statement) [proved]: If P̸ = NP, then
there exists at least one NP language L∗for which no polynomial-time decision algorithm
exists; but "any fixed NP language lacks an efficient decision or search procedure" is a
false proposition, irrespective of whether P equals NP.
Proof. First half: P ⊆NP is a direct corollary of the definition (regarding a deter-
ministic machine as a verifier that ignores the witness); P̸ = NP is equivalent to the
difference of the two classes being nonempty, so there exists L∗∈NP \ P, and by the
definition of P this L∗has no polynomial-time decision procedure. Second half: take
the concrete language 2-SAT (binary satisfiability), which is a classical result in P, so at
least one NP language has an efficient decision procedure, and the universal assertion
is refuted by a single instance; a stronger example is primality testing, for which the
Agrawal–Kayal–Saxena theorem gives a polynomial-time algorithm, while primality ∈NP
is obvious. Combining the two parts yields the result. Q.E.D.
What is preserved. The consequence of the falsification case in the register is an
existential assertion—registering "there exists L∗and a lower-bound proof record"—rather
than a universal assertion.
Easily misread as. The establishment of P̸ = NP would pronounce every NP problem
practically unsolvable (incorrect; the second half of the proposition gives the concrete
structure that refutes this reading).
6.5 Missing slots and current markers
Registration 6.3 (Suspension registration) [programmatic]: Budget field—B is
not instantiated, and registration incompleteness is triggered. Suspension quintuple—P
is P = NP; V contains the verifier-family slot {VL} (registered by language, already
available); X contains three items: a decision-proof protocol for P = NP; explicit material
in the case where the proposition is false—a finite record of some L∗∈NP \ P and a
lower-bound proof record for L∗; instantiation of the budget quadruple. r explicitly cites
the first item: the decision-proof protocol is missing. Note: a universal polynomial search
procedure is only one possible form of the decision-proof protocol in the "proposition is
true" case—constructing a search procedure that uniformly works for all NP languages
31

and proving its correctness; it is not the whole of the missing item, and still less is it the
form of the missing item in the "proposition is false" case.
What is preserved. The missing list covers both truth-value cases, and the conditions
for lifting the suspension do not presuppose "the proposition is true."
Easily misread as. The suspension registration implies a bias toward P = NP
(incorrect; the set X is symmetrically open to both cases).
Remark 6.4 (Lifting paths in the two cases) [programmatic]: Case one, P = NP
is true: the lifting slot is filled by "the explicit construction of a unified search procedure
and its proof records of polynomiality and correctness," which is a deliverable certificate
and can be accepted by the checker. Case two, P = NP is false: the lifting slot is filled by
"an explicit record of L∗and a polynomial lower-bound proof for L∗," and the lower-bound
proof is likewise a deliverable formal record (circuit lower bounds, diagonalization, or
explicit arguments outside relativization, in any form). The two paths exist side by side
in the register, and the suspension in the present case does not prejudge either case.
What is preserved. The dual form of the lifting paths keeps the suspension registra-
tion truth-neutral.
Easily misread as. The framework takes a position on which case is more likely
(incorrect; the framework registers only protocol slots, not truth tendencies).
Registration 6.4 (Current markers) [programmatic]: Certificate status col-
umn—suspended; budget field—not instantiated; meta-status registration incompleteness
triggered; program event marker—none (no external certification event is registered in
the present case).
What is preserved. The current status is compliant under V1 to V5: there is no
verified or falsified claim, V2 and V3 have no new obligations, and there is no transfer in
the object column or the proposition column.
Easily misread as. Registration incompleteness indicates that the present case is
downgraded by the framework (incorrect; the meta-status describes only the completeness
of the ledger, and the budget fields of all four cases are treated the same way, with no
distinction of rank).
Remark 6.5 (Suspension does not imply impossibility) [proved]: What is
registered as suspended in the present case is the absence of a decision-proof protocol,
not any impossibility conclusion.
The lifting material in both directions—a unified
search construction (case one) and an explicit lower-bound proof (case two)—are record
forms deliverable at the verifiability layer; the gap between the absence of a decision-proof
protocol and "the protocol does not exist" is precisely the manifestation in the present case
of the gap between truncated verifiability and global decidability separated by Theorem
1 of Chapter 2. At the same time, the three conditions of Remark 5.4 of Chapter 2
all fail in the present case: the objects have explicit finite representations (Statement
6.2), and the key properties have instance-level decision procedures (Statement 6.3), so
reasons of the "non-computable individual" type have no carrier in the present case.
What is preserved. The suspension in the present case is a neutral procedural state,
and its lifting conditions are statable and externally reviewable.
Easily misread as. The long persistence of the suspension itself constitutes evidence
for P̸ = NP (incorrect; the suspension registers an absence, and the duration of the absence
yields no truth-value information).
The registration conclusion of the present case: object column—P and NP are
constructed; proposition column—P = NP is not established; certificate status col-
umn—suspended (decision-proof protocol missing), registration incompleteness triggered;
32

program event marker—none. The obstacle classification of the present case is thus clear:
it is not a semantic-layer dispute (there is no existence doubt about either the objects
or the proposition), not a physical dispute (Remark 6.1), but the dual-form absence of
a decision-proof protocol—and this distinction directs subsequent work to the concrete
construction of two deliverable records, algorithm design and lower-bound argumentation,
rather than to any foundational dispute.
7
Yang–Mills Existence and Mass Gap
The Yang–Mills problem requires proving that, in four-dimensional spacetime, quantum
Yang–Mills theory exists as a mathematical object and that its energy spectrum has a
positive mass gap. This chapter fills in this case by fields according to the registration
language of Chapter 3. Unlike the previous cases, the object field of this case is filled with
“awaiting construction”, and for “awaiting construction” to hold as a legal registration
value, an axiomatic profile must first be fixed—the same statement “the theory exists” has
different specifications under different axiomatization routes, so the well-formedness of
the syntactic layer is profile-relative. Putting the profile first is a prerequisite step for all
registrations in this chapter.
7.1 Axiomatic Profile First
Statement 7.1 (Multiple axiom routes) proved: The axiomatization of quantum field
theory has multiple routes, whose primitive concepts and specifications of theoretical
objects differ: the Wightman route takes field operators on Lorentzian spacetime and
the vacuum state as primitive concepts; the Osterwalder–Schrader route takes correlation
functions on Euclidean spacetime and reflection positivity as primitive concepts, and under
standard conditions reconstructs each other with Wightman theory; the Haag–Kastler
route takes algebras of local observables as primitive concepts, and its interface with
the field-theory route requires additional conditions. Because the primitive concepts
differ, the well-formedness of the statement “a theory satisfies the axioms” depends on the
choice of profile: when the profile is not specified, the formal object of the statement is
indeterminate, and the syntactic layer cannot give an output of “legal” or “contradictory”.
What is preserved. The well-formedness of “the theory exists” is profile-relative;
syntactic-layer review must first have a profile.
Easily misread as. The routes contradict each other (incorrect; under standard conditions
they have reconstruction correspondences, and the divergence lies in the granularity of
specification, not in logical conflict).
Statement 7.2 (Axiomatic profile EYM of this case) programmatic: The registration
of this case adopts the following fixed profile, entered into the register as a registration
premise: (i) spacetime dimension—four-dimensional Minkowski spacetime, or its Euclidean
counterpart; (ii) gauge group—a compact non-abelian simple Lie group (such as SU(2)
or SU(3)); (iii) field and state-space axioms—the fundamentality of field quantities and
the existence of a physical Hilbert space, registered according to the chosen route; (iv)
path—one of the Euclidean path (with reflection positivity) or the Lorentzian path (with
unitarity) is explicitly chosen and registered; (v) reflection positivity/unitarity conditions—
the positivity conditions matching the chosen path are registered item by item; (vi)
spectral definition of the mass gap—the Hamiltonian spectrum in the vacuum sector is
isolated at zero, i.e. there exists a positive number mg such that the spectrum is disjoint
33

from the interval (0, mg) and mg > 0; (vii) meaning of convergence of the continuum
limit—the mode of convergence from lattice or cutoff sequences to the continuum theory
(existence conditions for correlation-function limits or measure limits) is explicitly defined.
The seven items of EYM form an integral registration unit, and a missing item triggers
registration incompleteness.
What is preserved. All existence and spectral statements in this case hang on the same
explicit profile, and the profile itself is traceable and checkable.
Easily misread as. EYM is a restatement of some existing axiom system (incorrect; it is
the registration choice of this case, and the correspondences between routes do not change
the requirement that “registration must choose one”).
Rule 7.1 (Profile first) programmatic: The syntactic-layer well-formedness of all
existence, constructiveness, and spectral-property statements in this case is relative to the
registration of EYM; when the profile is not registered, the status of the corresponding
statement at the syntactic layer is “undecidable whether well-formed”, and it must not be
treated as “uncontroversial”.
What is preserved. The third output value of the syntactic layer (Table 1 of Chapter
4) has a real carrier in this case.
Easily misread as. Putting the profile first delays substantive discussion (incorrect; it
gives substantive discussion a determinate object; it is a prerequisite of registration, not a
substitute for it).
7.2 Object Registration and Proposition Registration
Statement 7.3 (Object awaiting construction) proved: Relative to EYM, a nontrivial
quantum Yang–Mills theory object satisfying all seven items of the profile is awaiting
construction. The argument proceeds in two stages. First, the referred-to part: perturba-
tion series, free-field examples, and finite-dimensional theories under lattice regularization
are all objects with well-defined reference within the standard model; among them, that
free-field examples satisfy the field-theory axioms is a classical result, so the type “ax-
iomatized theoretical object” is not entirely empty. Second, the awaiting-construction
part: the problem specification requires a nontrivial gauge-interaction example whose
spectrum satisfies the definition of the mass gap; among the referred-to objects, the
perturbation series at most gives an asymptotic expansion, free-field examples are trivial
(noninteracting), and lattice examples live only at finite lattice spacing; none of the three
satisfies all seven items of the profile. Therefore the object field is truthfully filled with
“awaiting construction”, and the semantics of “awaiting construction” is restricted to “no
nontrivial instance satisfying the specification has been given”, not “this type has no
referred-to members at all”.
What is preserved. “Awaiting construction” in the object field has a precise meaning
and is not confused with “the object does not exist at all” or “nothing has been achieved
in this field”.
Easily misread as. Awaiting construction means the object field is empty (incorrect;
free-field and other examples are referred to, and what is awaiting construction is a
nontrivial instance within the specification).
Registration 7.1 (Object registration) programmatic: Continuing Registration
3.3—object field: a nontrivial four-dimensional quantum Yang–Mills theory object satisfy-
ing all seven items of EYM is awaiting construction; the axiomatic profile EYM has been
registered as a premise row.
34

What is preserved. The binding relation between the object field and the profile premise
is entered into the register, and any subsequent constructive statement must be checked
against the seven items.
Easily misread as. Registering awaiting construction is equivalent to predicting that
construction must fail (incorrect; awaiting construction is a progress status and carries no
directional judgment).
Registration 7.2 (Proposition registration) programmatic: Target proposition—
“there exists an object satisfying EYM, and its spectrum has a positive mass gap”—is
registered as not established, registered relative to statement system S, and interpreted
relative to EYM; this paper does not register the premise row Sound(S, Γ).
What is preserved. The existence proposition and the mass-gap proposition enter the
proposition field as a conjunctive proposition; its two conjuncts correspond respectively to
the object field and the spectral-property slot, and the registration structure is internally
consistent.
Easily misread as. The proposition being not established can be partially established
by lattice evidence (incorrect; the registration form of partial evidence is given in 7.3, and
it is not written into the proposition field).
7.3 Registration Form of Perturbative and Lattice Material
Statement 7.4 (Status of the perturbation series) proved: Perturbative expansion gives
an asymptotic series for interacting field theories, whose coefficients are given by Feynman
diagram rules, but the series generally diverges and is at most asymptotic; the legitimacy of
its resummation (Borel summability, instanton contributions, nonperturbative completion)
belongs to unsolved content. Therefore the perturbation series is a referred-to record, not
a substitute for construction C: it does not satisfy the full field-theory existence of item
(iii) of the profile, still less can it imply the spectral isolation of item (vi).
What is preserved. Perturbative material has a determinate registration position (a
record in the slot field), and its upper limit of efficacy is explicitly marked.
Easily misread as. The divergence of the perturbation series proves that the theory
does not exist (incorrect; divergence and object existence are two different levels, and the
existence of free-field examples already shows that the axiomatic type is nonempty).
Statement 7.5 (Legal registration form of lattice records) programmatic: Lattice
regularization turns the theory into a finite-dimensional system; at fixed lattice spacing
the spectrum can be studied numerically; the legal name of its computational record
(finite-dimensional, reproducible, mechanically checkable) in the register is “spectral lower-
bound record at finite lattice spacing”, and its lattice-spacing parameter and finite-volume
parameter are explicitly marked at registration. The prohibited registration name is
“continuum-limit mass-gap certificate”: this name claims to cover spectral isolation in the
continuum limit, whereas the meaning of convergence of the continuum limit is precisely
the content awaiting connection registered in item (vii) of EYM; using it as a premise
while serving as a conclusion constitutes circular registration.
What is preserved. The legal boundary of lattice evidence is written as a naming rule,
and out-of-bounds naming is directly rejected at registration.
Easily misread as. The legal boundary denies the value of lattice computations (incorrect;
lower-bound records are valuable verified material, but they do not cover the continuum
limit).
Proposition 7.1 (Exclusion of circular registration) proved: Any certificate whose
35

acceptance condition is “the continuum-limit connection theorem holds” must not be
registered as a proof of the mass gap. Proof: By Definition 3.10, Flip requires the content
of each filled slot to independently pass its acceptance check; if the acceptance condition of
some certificate π includes the holding of slot T (the continuum-limit connection theorem),
then the acceptance of π presupposes a slot in the set X that has not yet been filled,
its validation is not independent, the legality condition of Flip is not satisfied, and the
register is unchanged. By induction from Theorem 3.1, this exclusion is preserved under
any operation sequence. QED.
What is preserved. Circular registration is rejected at the operator layer and does not
depend on the reviewer’s subjective vigilance.
Easily misread as. The proposition forbids indirect reference to lattice evidence in
a proof (incorrect; the prohibition targets using an unproved premise as an acceptance
condition; indirect heuristic use is unaffected).
7.4 Missing Slots and Structure of the Reasoning Chain
Registration 7.3 (Suspension registration) programmatic: Budget field—B is not
instantiated; registration incompleteness is triggered. Suspension quintuple—P is the
target proposition (interpreted relative to EYM); V contains three types of prepared-
material slots: a perturbation-expansion record slot, a finite-lattice-spacing spectral lower-
bound record slot (specific numerical values are registered according to their respective
sources; the numerical values themselves are not theorems), and an axiomatic-profile
EYM premise slot; X contains four missing items: nonperturbative construction C (an
object satisfying all seven items of EYM is explicitly given); mass-gap proof G (an explicit
argument establishing spectral isolation on the constructed object); closure R of the
reasoning chain between the constructed object and the spectral property (the intermediate
statements on which G depends—reflection positivity, existence of the spectral measure,
characterization of the vacuum sector—must be satisfied by the output of C, rather
than positing separate premises); continuum-limit connection theorem T (a convergence
statement from lattice or cutoff sequences to the continuum object, giving numerical
evidence a transmission channel in the limit). r explicitly refers to C: the nonperturbative
construction is missing.
What is preserved. The missing list is arranged according to the topology of the
reasoning chain; the four slots are each independently validated and none can be omitted.
Easily misread as. The four slots can be filled in arbitrary order (incorrect; the validation
of T has an attachment point only after C, G, and R are in place, see Statement 7.6).
Statement 7.6 (Structure of closure of the reasoning chain) programmatic: The
dependency structure of the four slots is: C provides the object and is the starting point
of the chain; G establishes the spectral property on the object of C, and every premise
in its proof must be satisfiable by the output of C—this premise attribution is R; R
is not an additional certificate but the dependency audit of G relative to C; T makes
the convergence statement of the continuum limit explicit, so that lattice-type records
in V acquire a transmission channel in the limit, but it itself does not produce the gap
conclusion, only the condition that “the conclusion is transmissible in the limit”. The
three forms of chain breakage each have their registration: with C but no G, the object
exists but there is no spectral conclusion, and the proposition field cannot move; with G
but no R, the premises of G are dangling, the validation of G is not independent, and it
is rejected by the isomorphism reason of Proposition 7.1; with C, G, and R in place but
36

no T, the continuum-limit statement remains to be proved, and lattice evidence keeps its
original registration name “spectral lower-bound record at finite lattice spacing”.
What is preserved. Closure of the reasoning chain is decomposed into independently
validatable slots and auditable dependency relations; degree judgments such as “nearly
complete” have no registration carrier.
Easily misread as. T is the most important of the four slots (incorrect; if any one of
the four is missing the chain breaks, and registration does not order importance).
7.5 Current Marker and Positioning of This Case
Registration 7.4 (Current marker) programmatic: Certificate status field—suspension
(nonperturbative construction missing, mass-gap proof missing, reasoning chain not closed,
continuum-limit connection theorem missing); budget field—not instantiated, registration
incompleteness triggered; program event marker—none.
What is preserved. The current status is compliant under V1 to V5, and the missing
list is complete enough that every slot can be identified.
Easily misread as. The heaviness of the suspension means this case is “harder” than the
other cases (incorrect; the number of slots does not order difficulty, and the registrations
of the four cases are not comparable).
Remark 7.2 (Distinction in positioning from the Riemann case) proved: This case and
the Riemann case represent two opposite forms of suspension. Riemann case: the overall
certificate already exists at the level of public literature, and the lifting of suspension
lies on the verification side (the five conditions of Rule 5.2 of Chapter 5). This case: the
key component of the certificate (construction C) does not yet exist, and the lifting of
suspension lies on the construction side—first write an explicit construction satisfying the
seven items of EYM and its spectral argument. From this one obtains a characterization
that is often inverted: continuous mathematics as a whole can pass at the verifiability layer,
and the overall certificate structure of the Riemann case is its public-level demonstration;
the obstacle in this case is not “continuous objects are unverifiable”, but the targeted
absence of an explicit construction for this specification and of its reasoning chain. Reading
the obstacle of this case as a general difficulty of continuous mathematics is a cross-layer
exemption prohibited by Rule R1 of Chapter 2.
What is preserved. The contrast between the two suspension forms prevents “suspension”
from being misread as a single signal.
Easily misread as. Construction-side suspension is lower-grade than verification-side
suspension (incorrect; the two forms have equal status in the register; only their lifting
paths differ).
Registration conclusion of this case: object field—a nontrivial four-dimensional quan-
tum Yang–Mills theory object satisfying all seven items of EYM is awaiting construction,
with the profile premise row in the register; proposition field—the existence and mass-gap
proposition is not established; certificate status field—suspension (four slots missing),
registration incompleteness triggered; program event marker—none. The lifting path is
procedural: within the instantiation budget, construct slot by slot, first C, so that G
has an object to attach to; while constructing G, complete the dependency audit of R
simultaneously; finally close T, so that lattice-type records acquire a transmission channel
in the limit. Only after the four slots are all in place and each independently passes
validation may Flip be executed; before that, any “partial proof” is registered under the
legal name of the material in V and does not cross into the proposition field.
37

8
The Hodge Conjecture
Chapter 8
The Hodge Conjecture
The Hodge conjecture asserts: every rational cohomology class of type (p, p) on a
complex projective algebraic variety is a rational-coefficient linear combination of algebraic
subvarieties. This chapter fills in the case file column by column using the registration
language of Chapter 3. The registration form of this case is in contrast with the Yang–Mills
case: the object field is not “awaiting construction”—the variety, the cohomology class,
and the algebraic cycles are all referred to objects; the real gaps all lie in the protocol
slots of the verifiability layer, and the exact form of these gaps must be refined item by
item, otherwise they would be polluted by two kinds of exaggerated statements: one kind
exaggerates the gap (“cohomology classes simply cannot be finitely represented”), and the
other kind exaggerates the requirement (“lifting the suspension requires a general decision
procedure applicable to all objects”).
8.1 Case Statement and Object Registration
Statement 8.1 (Proposition statement) [programmatic]: The target proposition—for
every complex projective algebraic variety X and every rational cohomology class c of
type (p, p), there exists a rational-coefficient linear combination of algebraic subvarieties
that equals c in cohomology. This is the object registered in the proposition field of this
case, and its coefficients are restricted to rational numbers.
What is preserved. The precise form of the proposition is entered into the register, and
the coefficient range is part of the proposition rather than an appendix note.
Easily misread as. The proposition holds for arbitrary-coefficient versions (false; the
integer-coefficient version has been disproved, see Statement 8.7).
Statement 8.2 (Objects already referred to) [proved]: The objects involved in this
case are already referred to in the standard model. Proof: complex projective algebraic
varieties are standard objects of algebraic geometry; de Rham cohomology and singular
cohomology are standard constructions, and the comparison isomorphism between them
is a known theorem; the Hodge decomposition is given by the Kähler geometry of the
complex structure, and projective varieties are all Kähler; the subspaces of type (p, p)
are explicitly defined by the decomposition; algebraic subvarieties and their classes in
cohomology are given by the algebraic cycle map. Each link above is a well-defined
construction with no undecided existence premise, so the object field takes “referred to”.
What is preserved. The registration of the object field is consistent with the template
of Chapter 3, and its basis is checked construction by construction.
Easily misread as. Objects being referred to automatically solves the problem of
“finite representation of classes” (false; reference is a semantic fact, while finite representa-
tion and encoding format are protocol-slot facts, and the stratification is guaranteed by
Theorem 1 of Chapter 2).
Registration 8.1 (Object registration) [programmatic]: Following Registration
3.4—object field: complex projective algebraic varieties, rational cohomology classes of
type (p, p), algebraic subvarieties and their classes, all referred to.
What is preserved. The final value of the object field is unique throughout the paper.
Easily misread as. The richness of the object field has any effect on the thickness
of the suspension (false; the suspension is carried by the X set of the slot field and is
unrelated to the object field).
38

Registration 8.2 (Proposition registration) [programmatic]: The target proposition
is registered as not established, registered relative to the statement system S; this paper
does not register the Sound(S, Γ) premise line.
What is preserved. The not-established status of the universal proposition is entered
into the proposition field and is not diluted by locally proved results.
Easily misread as. The existence of locally proved results means the proposition field
should be filled with “partially established” (false; the three-valued field has no “partially
established” grade, and local results go into the slot field, see 8.2).
8.2 Established Fragments and the Registration Form of Positive
Results
Statement 8.3 (Codimension-one case established) [proved]: The codimension-one
fragment of the Hodge conjecture is established—the Lefschetz (1,1) theorem asserts:
every rational class of type (1, 1) in H2 on a projective variety is a rational-coefficient
linear combination of divisor classes. This is a classical theorem whose proof chain is
complete and verifiable. Thus filling the proposition field with “not established” only
negates the overall establishment of the universal proposition, and does not conflict with
this proved fragment: the fragment enters the V set with the status of a theorem, the
universal proposition enters the proposition field with the status of not established, and
the two coexist in separate fields.
What is preserved. The coexistence relation between the three-valued registration of
the proposition field and local theorems is made explicit, and “the conjecture is unproved”
never lies.
Easily misread as. The establishment of the codimension-one case is a prelude to
or template for the establishment of the universal proposition (false; the statement only
registers the establishment of the fragment and does not predict the direction of higher
codimension).
Remark 8.1 (Registration form of positive results for special cases) [programmatic]:
Positive results of Hodge type are known on several special families of varieties (classes
of specific types must be generated by algebraic cycles), and their proof form is mostly
an existence argument—proving that the target class can be generated by certain cycles,
without providing a decision procedure executable on arbitrary input classes. Such results
enter the V set in the register under the name “positive records in existence form”; their
value is mathematical, and their registration effect is limited to the families of objects
covered by their proofs.
What is preserved. Positive results are registered faithfully according to their proof
form and are not improperly upgraded to decision protocols.
Easily misread as. Enough accumulated existence results can synthesize a decision
protocol (false; a collection of existence proofs does not provide a mechanical procedure
for arbitrary classes, and synthesis requires new protocol constructions).
8.3 Refinement of the Encoding Format Slot F
Statement 8.4 (Precise definition of the missing content of slot F) [proved]: The
missing content of slot F is refined as—a unified, finite, machine-readable encoding
format across all projective varieties and all rational classes of type (p, p) has not yet
been given. The three qualifications are indispensable: “unified” means a single format
39

covers all varieties and classes; “finite” means the encoding of each class is a finite object;
“machine-readable” means the format comes with a mechanical decoding procedure so
that the encoding can be unambiguously parsed by a checker. The exaggerated statement
that must be simultaneously negated is “cohomology classes simply cannot be finitely
represented”: this claim has no registration carrier—on a fixed variety there obviously
exist finitely representable classes (the zero class, classes explicitly given as combinations
of algebraic subvarieties), and what is missing is a unified format, not the existence of any
representation. Finally, this gap is a protocol absence, not an existence disproof: slot F
registers “format not given”, not “format does not exist”.
What is preserved. The acceptance object of slot F is compressed into three checkable
qualifications, and exaggerated statements are excluded by name one by one.
Easily misread as. Slot F requires that a pre-existing beautiful format be found
(false; the slot only requires that one be given and accepted, and presupposes nothing
about the origin of the format).
Rule 8.1 (Acceptance conditions for slot F) [programmatic]: The filling of slot F
must consist of three parts—encoding syntax, a coverage statement across varieties and
across classes, and a mechanical decoding procedure; if any part is missing, acceptance
fails and the slot remains missing.
What is preserved. The format and the decoding procedure are accepted as a bundle,
preventing a half-finished product with syntax but no decoding from entering the register.
Easily misread as. The coverage statement needs to be proved variety by variety
(false; the coverage statement is an explicit statement subject to spot-checking, not a
universal theorem).
8.4 Certificate Protocol Slot D and the Applicability-Domain
Statement
Statement 8.5 (Positioning of slot D) [programmatic]: The content of slot D is an
algebraicity proof or finite counterexample certificate protocol—given a class encoded in
format F, the protocol outputs one of two things: an explicit proof record that the class
is a rational combination of algebraic cycles, or a finite counterexample certificate for
the class. D need not first be a general recursive decision algorithm. The rationality of
the construction order: a certificate protocol is a weakened form of a decision algorithm,
and having the protocol first makes the registration “verified (algebraicity of some class)”
possible, so that discussion of upgrading to a decision algorithm has a point of attachment
afterwards. Setting the sole condition for lifting the suspension as a general decision
procedure replaces the certificate-protocol problem with the stronger decidability problem—
the strength relation between the two is a heuristic judgment, and the only fact established
at the registration level is: a decision algorithm does not automatically arrive with a
certificate protocol, whereas a certificate protocol automatically arrives with the existence
of a decision algorithm, so the former is strictly stronger in the direction of the requirement.
What is preserved. The acceptable form of slot D is relaxed to a certificate protocol,
and the lifting path is no longer unnecessarily raised.
Easily misread as. The relaxed D makes the conjecture easy (false; what is relaxed
is the protocol threshold for lifting the suspension, and the difficulty of the conjecture
itself is not in the register).
Statement 8.7 (Rational-coefficient applicability-domain statement) [programmatic]:
The registration scope of slots F and D in this case is limited by the applicability-domain
40

statement to the rational-coefficient case. The factual basis of this statement is: the integer-
coefficient version of the Hodge conjecture has been disproved—Atiyah and Hirzebruch
gave a counterexample to the integer-coefficient version using a twisted cohomology
construction. The registration role of this counterexample in the present framework
is twofold: it excludes any registration that mistakes the integer-coefficient version for
established or still open; it indicates that any decision procedure for the integer-coefficient
version is inapplicable.
This counterexample does not touch the rational-coefficient
conjecture itself, nor does it weaken any value of the object field.
What is preserved. The applicability-domain statement precisely limits the effect of
the counterexample to the integer-coefficient version, and the registration of the rational-
coefficient case is unaffected by it.
Easily misread as. The counterexample shows that the Hodge programmatic as a
whole fails (false; what is disproved is the strengthened version, and the conjecture itself
is a weaker statement untouched by the counterexample).
Rule 8.2 (Premise attachment of verification marks) [programmatic]: Every regis-
tration of “verified (algebraicity of some class)” in this case attaches two premises—the
object of judgment belongs to the rational-coefficient version, and the protocol relied upon
can accommodate the counterexample structure of Statement 8.7 (i.e., the protocol will
not falsely report verified on the class of integer-coefficient counterexamples). Verification
marks without attached premises are regarded as incomplete registrations according to
Rule R3.
What is preserved. The scope of application of a single-class verification conclusion is
registered together with the conclusion, eliminating silent extrapolation.
Easily misread as. Premise attachment makes single-class verification worthless
(false; attachment is a fidelity condition, and once satisfied the registration effect is
complete).
8.5 Suspension Registration and Current Marks
Registration 8.3 (Suspension registration) [programmatic]: Budget field—B not in-
stantiated, registration incompleteness triggered. Suspension quintuple—P is the target
proposition (rational-coefficient version, with applicability-domain statement attached); V
contains three kinds of prepared material slots: the codimension-one Lefschetz theorem
record, the positive records in existence form for special families of varieties, and the
counterexample record of Statement 8.7; X contains three missing items: the unified
object encoding F (accepted in three parts according to Rule 8.1), the algebraicity proof
or counterexample certificate protocol D (accepted in the certificate-protocol form of
Statement 8.5), and the rational-coefficient applicability-domain statement A; r explicitly
cites the simultaneous absence of F and D. Program event mark—none.
What is preserved. Each item of the missing list carries its own acceptance conditions
and applicability domain, and the lifting path can be externally reviewed.
Easily misread as. The three missing items are three ways of saying the same gap
(false; F is a format, D is a protocol, A is a limiting statement, and the three are accepted
independently).
Proposition 8.1 (Gap classification) [proved]: The gap classification of this case is a
same-layer double gap in the verifiability layer (F and D are simultaneously missing in
the same layer, plus the preceding statement A), and does not constitute a cross-layer
composite gap. Proof: a cross-layer composite gap is registered according to Rule R2
41

only when the combined output of multiple layers cannot be assigned to a single layer;
the combination of the referred-to object field and the missing slot field in this case does
not produce any multi-layer output conflict—being referred to is not an output of the
verifiability layer, and a gap is not an output of the semantic layer, so there is no mutually
negating signal between the two layers. At the same time, a diagnosis such as “cohomology
theory is illegitimate” has no registration carrier: the referred-to status of the object field
is checked construction by construction in Statement 8.2, and the syntactic layer has no
record of any defect. Q.E.D.
What is preserved. The gap of this case is correctly classified, and cross-layer vocabulary
has no registration carrier in this case.
Easily misread as. A same-layer double gap is lighter than a cross-layer gap (false;
the classification describes the location of the gap and does not rank severity).
Remark 8.2 (Lifting order) [programmatic]: The reasonable construction order of
the three missing items is A →F →D: the applicability-domain statement A is a purely
registration step, the lightest, and is the preceding limitation for the latter two; the output
of encoding format F is the input of protocol D, and the acceptance of D has no point
of attachment before F is in place. Upgrading D to a unified decision algorithm is an
optional subsequent goal, not a necessary condition for Flip; the execution condition of
Flip is that the three items A, F, and D each independently pass acceptance and the
budget quadruple is instantiated.
What is preserved. The lifting path is directed, ordered, and decomposable, and the
point of attachment of each step is clear.
Easily misread as. The order is a logical necessity (false; the order is a judgment of
construction rationality, and the logical independence of the three items is still maintained—
only the acceptance attachment points have an order).
The registration conclusion of this case: object field—the variety, the rational classes
of type (p, p), and the algebraic cycles are all referred to; proposition field—the Hodge
conjecture (rational-coefficient version, with applicability-domain statement attached)
is not established; certificate status field—suspension (F and D missing, A awaiting
registration), registration incompleteness triggered; program event mark—none. What
this case demonstrates is the third form of suspension: the objects are uncontroversial, the
proposition is not established, the obstacles all lie in the protocol slots, and the obstacle
list can be refined to “what kind of format is missing, what form of protocol is missing, and
what scope of statement is missing”. Lifting the suspension is a program event; whether
the Hodge conjecture itself holds is not asserted in this paper.
9
Usage Protocol of the Framework: Reading Guide,
Transfer Examples, and Completeness Boundaries
The first eight chapters unfold in the order “meta-level rules →type system →permissions
→four-case registration →grand verdict”, with concepts first and cases after, and with
forward references concentrated and dense. Before the grand verdict, this chapter gathers
the usage protocol of the framework into three sections: Section 1 gives the conceptual
map of the registration language, so that the reader can review the first eight chapters
along a single thread without having to mentally cache unread definitions; Section 2
performs the first complete transfer registration outside the four millennium cases, testing
whether the registration language can carry objects outside the framework with zero new
42

components; Section 3 declares the completeness boundary of the framework itself, closing
both the open direction and the closed direction of the framework. The three sections
correspond respectively to three requirements internal to the framework: the language
must be guideable, the language must be transferable, and the language must declare its
own closed scope—they are not supplementary explanatory text, but direct corollaries of
the self-closedness of the registration language.
9.1 Conceptual Map: One Column, One Responsibility
Statement 9.1 (Statement of the conceptual map of the registration language)
[programmatic]: The complete set of components of the registration language and
their responsibilities are as follows. Six columns: the object registration column records
reference and construction progress, the target proposition registration column records
the truth-establishment status, the certificate status column records the decision sequence
(verified, falsified, suspension), the protocol slot column records the available slot set
V and the missing slot set X, the budget field records the quadruple B = (t, L, k, E),
and the history log records the append-only audit trail; the quadruple: the minimal
complete registration unit (O, P, π, B) of each row, where the absence of any item triggers
registration incompleteness; three Tags: [proved] records a statement whose proof chain
is completely registered, [measurement] records evidence at the event and numerical
level and notes “it is evidence, not a verdict”, and [programmatic] records a procedural
convention, where the strength of a Tag must not exceed the strength of the content; the
budget quadruple and the suspension quintuple: the admission ticket of a verdict and the
list of absences, where an uninstantiated B produces no verdict force whatsoever; Flip
and Rollback: two classes of registered state-rewriting operators, whose list is the current
constructive instance rather than an enumeration, and whose extension is constrained by
Theorem 3.1 (Remark 3.3); the transmission chain: the sole legitimate transmission
channel from verified to established, with Sound(S, Γ) and the consistency premise as
its two premises and with off-register registration as its condition (falsified writes take
the separate counterexample-record route, see Proposition 3.1(c)). The dependency
direction among concepts is one-way: columns precede values, values precede verdicts,
verdicts precede summaries; any reverse flow (writing values back from verdicts) has no
carrier in the register.
What is preserved. All components of the entire work are gathered at once into a single
responsibility index, so that the reader can review the first eight chapters by means of
this section, and the cognitive burden of forward references is lowered from “building a
model while reading” to “following the map to find what is sought”.
Easily misread as. The conceptual map replaces the definitions of the individual
chapters (false; this section gives only a responsibility index, and all definitions are
governed by the main text of the respective chapters, with the chapters prevailing in case
of conflict).
9.2 Transfer Example: The Goldbach Conjecture Case
The permission table of Chapter 4 contains no case name, and the framework thereby
claims that the registration language is not limited to the four millennium cases. The
way this claim is cashed out is not to register another millennium case, but to perform
a complete registration outside the millennium set, testing whether the language can
43

carry it with zero new components. The Goldbach conjecture—every even number not
less than 4 is the sum of two primes—is a suitable test subject: the statement is short,
the objects are elementary, the structural contrast between the verification side and the
decision side is clear, and its registration form can be expected to form a contrast with
Card 2 of Chapter 6.
Statement 9.2 (the object is referred to and constructed) [proved]: The set of even
numbers, the set of primes, and the relation “sum of two primes” are already referred to in
the standard model, and all are constructed by explicit definitions: the set of even numbers
= {2n : n ∈N}, the primes are given by the definition of divisibility, and “p + q = m” is
an atomic sentence of the arithmetic language. Hence the object column is filled with
“constructed”.
What is preserved. The first step of the transfer registration is not obstructed at the
object level, and the registration procedure of the framework is directly usable on objects
outside the framework.
Easily misread as. The elementarity of the objects suggests the elementarity of
the proposition (false; a universal proposition carried by elementary objects can be a
long-standing open problem, which is precisely another scenario of Corollary 2.1 of
Chapter 2).
Registration 9.1 (object registration) [programmatic]: Object column: the set of
even numbers, the set of primes, the relation of being a sum of two primes, constructed.
What is preserved. Same format as the template of Chapter 3, and the registration
language is usable on objects outside the framework with zero modification.
Easily misread as. The completeness of the object column has any transmission
force on the proposition column (false; there is no write rule between the two columns).
Registration 9.2 (proposition registration) [programmatic]: The target proposition
“every even number not less than 4 is the sum of two primes” is registered as not established,
registered relative to the declared system S; this paper does not register the premise
line Sound(S, Γ), and any “established” write in the proposition column currently has no
transmission-chain support.
What is preserved. The proposition column truthfully registers the not-established
status.
Easily misread as. The massive accumulation of small-value verification should
upgrade the proposition column (false; truncated records go into the slot column, see
Statement 9.3, and the upgrade of the proposition column proceeds only through the
transmission chain of Proposition 3.3).
Statement 9.3 (structure of the verification side) [proved]: The instance-level verifia-
bility of this case holds completely: for each concrete even number m, “m is the sum of
two primes” is an arithmetic sentence bounded by an existential quantifier, whose witness
(p, q) can be mechanically enumerated and verified, with bounded verification cost; for
the truncated family S(m) := “every even number 2n satisfying 4 ≤2n ≤m is the sum
of two primes”, each true truncated proposition carries a finite certificate (a joint table
of all witnesses), and verification is a bounded mechanical process. By the language of
Theorem 1 of Chapter 2, this case is in the standard form of “truncation-level verifiable,
overall decidability not established”; and by the structural fact of Theorem 1, the former
does not imply the latter—the accumulation of truncated records does not constitute the
construction of a decision procedure.
What is preserved. The verification side of this case can be registered in the same
language as Remark 5.1 of Chapter 5, without adding new slot types.
44

Easily misread as. The completeness of instance verifiability constitutes inductive
support for the truth of the conjecture and should be written into the proposition column
(false; the boundary between [measurement] and [proved] is strictly enforced here—
truncated records are evidence, not verdicts).
Registration 9.3 (suspension registration) [programmatic]: Budget field—B is
not instantiated, triggering registration incompleteness. Suspension quintuple—P is
the Goldbach conjecture; V contains the instance verification protocol slot (the witness
enumeration and verification procedure for each concrete even number, available) and
the truncated record slot (finite certificate joint-table form, available); X contains the
universal proof protocol (an explicit record of a universal proof holding for all even
numbers, or, in the refutation case, an explicit record and verification of a counterexample
even number) and the instantiation of the budget quadruple; r explicitly cites the absence
of the universal proof protocol. Current marking: suspension.
Supplementary registration: the missing slot of this case is precisely the instantiation
of what Remark 9.1 calls the “proof–refutation protocol”—the universal proof protocol
and the counterexample record certificate correspond respectively to the two forms in
which the proposition is true and the proposition is false; this abstract slot shares the
same registration type as the decision-proof protocol of Card 2, the instantiated form is
determined by the case type, and the framework does not presuppose a truth scenario for
any case.
What is preserved. The suspension registration of this case is isomorphic to Card 2
of Chapter 6—object constructed, verification side available, proof–refutation protocol
missing—constituting the standard form of “the construction direction lies in the protocol”.
Easily misread as. The transfer example suggests that the Goldbach conjecture is
of the same difficulty as P = NP (false; what is isomorphic is the registration form, not
the mathematical content, and the framework makes no statement about the difficulty of
any case).
Remark 9.1 (cost Reading of the transfer) [proved]: All components used in this
transfer registration—the six columns, the quadruple, the three Tags, the budget threshold,
the suspension quintuple, Flip/Rollback, and the truncated language of Theorem 1—
are all existing components of the framework, with zero new additions; the registration
workload is concentrated on case verification rather than language construction. This
yields a positive Reading of the framework’s transferability: for any open problem whose
objects can be explicitly defined, whose instance-level decision procedure exists, and
whose overall proof protocol is missing, the framework can directly perform an isomorphic
registration. The missing slots of the two cases share the same abstract form: a truth-
neutral proof–refutation protocol—instantiated in the P vs NP case as the decision-proof
protocol (a unified search construction or an explicit lower-bound proof), and instantiated
in this case as the universal proof protocol (a universal proof or a counterexample record);
the abstract slot is the same, the instantiated form is determined by the case type, and
the framework does not presuppose a truth scenario for any case. The boundary of this
Reading is equally clear: transferability is not decidability, the framework makes no
statement about the truth of this case, and a single execution record does not support a
universal assertion of general transferability.
What is preserved. Transferability now has one complete execution record outside
the framework, rather than remaining in the silence of the permission table; the proof–
refutation protocol enters the register as a cross-case abstract slot, and subsequent transfer
registrations inherit it directly.
45

Easily misread as. One transfer proves general transferability (false; the test sub-
ject was selected, and generality requires more execution records, which belongs to the
framework revision agenda rather than to the current registration).
9.3 Completeness Boundary: The Framework Declares Its Own
Closed Scope
Within what scope the registration language is closed must itself be a registrable statement;
otherwise closedness is merely an undeclared default.
This section declares its own
completeness boundary in the framework’s own language.
Statement 9.4 (completeness boundary declaration) [programmatic]: The framework
declares its own completeness boundary, four items in total. (i) Range closedness: the four
values of the object column and the three values of the proposition column are closed with
respect to the current registration procedure (Remark 3.1); whenever a value requirement
exceeds the range, no new value may be created at the row level, and entry is possible
only through framework revision: the revision itself is a procedural event, registered in
the history log, and may take effect only after passing the three-dimensional reconciliation
of Appendix E. (ii) Verdict-type closedness: the output of the verifiability layer has only
the three values verified, falsified, and suspension, plus the meta-state of the predicate of
registration incompleteness on the ledger face (Table Note 1 of Chapter 4); the framework
reserves no hidden space for new verdict types outside the registration language, and
no chapter may write any output not listed in Table 1. (iii) The non-registration list:
truth, difficulty, schedules, and any prediction of the status of any case are all outside the
register; the framework’s silence on these is not an omission but the boundary itself. (iv)
The boundary of self-reference: the language of this framework can be used to register
revision events of the framework itself (this clause is itself a demonstration), but the
language cannot register objects that it has not itself specified—the boundary declaration
is itself subject to the boundary: this clause registers only the fact of the “closed scope”,
not the universal assertion that “the closed scope has exhausted all future needs”, which
cannot be proved within the ledger.
What is preserved. The open direction of the framework (extension through revision)
and the closed direction (rejection of row-level creation) are made explicit simultaneously;
revision has a gate, self-creation has none.
Easily misread as. The boundary declaration is modest rhetoric rather than a
substantive constraint (false; it is enforced by V1 to V5 and the reconciliation procedure of
Appendix E—row-level creation of values is directly rejected at registration time, without
need of an ex post reviewer).
The concluding result of this chapter: the registration language has withstood the first
complete execution on objects outside the millennium set—zero new components, and the
registration form is isomorphic to Card 2 of Chapter 6; the framework has at the same
time declared its own closed scope. Thus the three sections of reading guide, transfer, and
boundary together constitute the final procedure before the grand verdict: the language
is usable, the language is transferable, and the language knows its own limits.
46

10
Final Verdict
Chapter 10 collects the four-case registrations from Chapters 5 through 8 and gives
the overall verdict table and structural conclusions. The summary introduces no new
verdicts: every cell in the table can be traced back to the registration statements of the
corresponding chapter, and where the summary and the chapter registration differ, the
chapter registration prevails.
10.1 Reading Rules for the Verdict Table
Statement 10.1 (Nature of the verdict table) [programmatic]: Table 2 is a summary
view of the four-case rows in the register and introduces no new verdicts; the value of
each cell is traced back to the registration number of the corresponding chapter; the word
“holds” is not used anywhere in the table—“holds” is not a legal value of any field, and the
proposition field uses only the three values established, not established, refuted.
What is preserved. The evidential structure of the overall verdict table is entirely
carried by the registrations of the preceding four chapters; this chapter has no independent
adjudicative power. Easily misread as. The summary itself constitutes a retrial of the
cases (wrong; a retrial occurs only in the corresponding chapter, and this chapter only
summarizes).
10.2 Overall Verdict Table
Table 2: Case-by-Case Verdict Register
Case
Object registration
Target proposition
registration
Verifiability layer registration
Current compliance
mark
Riemann
hypothesis
ζ function and zero
set referred to
Not established; external
material claims proved
(registered at event level,
not used as input to
proposition column)
External certificate anchor pending
verification; B not instantiated,
registration incompleteness triggered;
programmatic event mark on record
Suspension
(external certificate
anchor pending
verification)
P vs NP
P, NP constructed
P = NP not established
Verifier family checkable per
language; decision-proof protocol
missing
Suspension
Yang–
Mills
Nontrivial theoretical
object satisfying
EYM awaiting
construction;
cross-section premise
line on record
Existence and mass gap
proposition not
established (interpreted
relative to EYM)
Construction C, gap proof G,
inference-chain closure R, and
continuum-limit connection theorem
T missing; lattice material present in
V as "spectral lower-bound record at
finite lattice spacing"
Suspension
Hodge
conjecture
Varieties, (p, p)-type
rational classes, and
algebraic cycles
referred to
Hodge conjecture not
established
(rational-coefficient
version,
applicability-domain
statement attached)
Unified encoding F, certificate
protocol D, and applicability-domain
statement A missing;
codimension-one theorem and
positive record present in V
Suspension
Table 2
Field-by-field verdict for the four cases
Table note (1): None of the four cases triggers a cross-layer composite gap. The gap
in the Riemann case lies on the verification side; the gaps in the Yang–Mills case and the
Hodge case are both missing slots on the verifiability layer at the same layer; the gap
47

in the P vs. NP case is a missing decision-proof protocol—all gaps can be assigned to
single-layer registrations, and the composite gap of rule R2 has no carrier in any of the
four cases.
Table note (2): The budget field is uninstantiated in all four cases, and incomplete
registration is triggered in all; no argument in this chapter or in Chapters 5 through 8
infers speed, feasibility, or severity from suspension duration or case difficulty.
Table note (3): The upgrade path for the Riemann row has two stages; see Remark
10.1.
10.3 Structural Conclusions
Statement 10.2 (Conclusion one: field-by-field form of syntax and semantics) [proved]:
The syntactic layer of all four cases has no defect record; no object field has an ambiguous
value—two cases are referred to (Riemann, Hodge), one case is constructed (P vs. NP),
and one case is awaiting construction (Yang–Mills); no proposition field is established.
Proof: case by case—on the syntactic layer, Statement 5.1, the baseline definition of
Statement 6.1, the profile-first registration under rule 7.1, and the construction-by-
construction verification of Statement 8.2 all have no defect record; on the object field,
Registration 5.1, Registration 6.1, Registration 7.1, and Registration 8.1 have each
been verified; on the proposition field, Registration 5.2, Registration 6.2, Registration
7.2, and Registration 8.2 are all not established. Q.E.D.
What is preserved. The registration status of the four cases on both the syntactic and
semantic sides is fixed in a form that can be checked cell by cell; sentences such as “all four
cases hold at the semantic layer” cannot be written in the registration language. Easily
misread as. The proposition field being wholly not established means the four cases
have made no progress (wrong; the local theorems and positive records in the V set are
substantive progress, they are simply not written into the proposition field).
Remark 10.1 (Two-stage upgrade path for the Riemann row) [programmatic]: In
the first stage, complete the budget quadruple B of the external anchor and the
item-by-item review record (the five conditions of rule 5.2), and upgrade to verified
(external event anchor) via Flip. In the second stage, writing to the target proposition
field follows a separate transmission chain: after registering the internal verification
record and Sound(S, Γ) (including the consistency premise, see Proposition 3.3), write
established (conditioned on the soundness of the declared formal foundation) according
to Proposition 3.3. The two stages are mutually independent: completion of the first
stage does not automatically open the second stage, and the opening of the second stage
does not presuppose the first stage—but by Proposition 3.2, the internal verification
record of the second stage usually takes as its object artifacts verified in the first stage, so
in practice the first stage comes first.
What is preserved. The procedural gap between certificate-field upgrade and proposition-
field establishment is explicitly retained at the level of the whole paper. Easily misread
as. Upgrading the external anchor to verified equals the Riemann hypothesis being
established (wrong; this is the cross-layer reading jointly excluded by Proposition 3.2
and Proposition 3.3).
Statement 10.3 (Conclusion two: registration form of the non-computable-individual
template) [programmatic]: The use condition for “involving a non-computable individual
means unverifiable” as a registration reason is that all three of object encoding, property
verification, and overall proof channel are missing; only when all three are simultaneously
48

missing may “currently no verifiable record” be registered as suspension. Suspension
itself proves no impossibility; it is merely the registration of an absent protocol. None
of the four cases constitutes an instance of this template: the zeros in the Riemann case
have an individual localization procedure and an event-level overall certificate channel
exists; the objects in the P vs. NP case have explicit finite representations and their
properties have instance-level verification; the objects in the Yang–Mills case and the
Hodge case are all referred to construction by construction. These three conditions are a
procedural registration rule and do not constitute an assertion about the computability of
any concrete object.
What is preserved. The template is turned from a catchphrase into a conditional
registration reason, and all four cases fall outside its scope of application. Easily misread
as. Objects satisfying the three conditions are forever unverifiable (wrong; the conditions
describe the current missing form of registration and do not predict the future appearance
of a protocol).
Statement 10.4 (Conclusion three: registration conditions for lifting suspension)
[programmatic]: Under the operational definition of this framework, the registration
condition for lifting a suspension is that there exists a certificate protocol accepted by the
declared checker and satisfying the budget constraint, such that the legality conditions
of Flip (Definition 3.10: L0–L4 or O1–O6 jointly pass, B instantiated) are satisfied.
This “if and only if” is a statement at the level of state-transition rules, not a substantive
theorem: it does not claim that a given case has or lacks a lifting path, it only defines
what “lifting” means in the register.
What is preserved. The precise form of the lifting condition is executable and auditable,
and its logical status (rule rather than theorem) is explicitly marked. Easily misread as.
The framework proves that every suspension can be lifted (wrong; the rule defines the
registration condition for lifting, and the framework does not touch questions at the level
of existence).
Remark 10.2 (Three forms of suspension) [proved]: The suspensions of the four cases
fall into three forms, whose lifting paths differ. Verification-side suspension (Riemann
case): the certificate already exists at the level of public literature, lifting is on the
verification side, and Flip is possible once the five conditions are complete. Construction-
side suspension (Yang–Mills case): the key component of the certificate (construction
C) does not yet exist, lifting is on the construction side, and slots must be constructed
one by one in the order C →G/R →T. Protocol-format-side suspension (P vs. NP case,
Hodge case): neither the objects nor the propositions are in dispute; what is missing is the
encoding format, the certificate protocol, and the domain-of-applicability declaration, and
lifting is at the protocol slot; among these, the decision-proof protocol of the P vs. NP
case has two truth-neutral forms (a unified search construction or an explicit lower-bound
proof), and the D slot of the Hodge case is accepted in the form of a certificate protocol,
with the decision algorithm upgraded to an optional follow-up. The three forms share
the same registration language, but their construction directions are completely different
and cannot be transplanted into one another. The basis for the form classification in
this remark is the retrospective fact of the V/X slots in the suspension registration cards
of the respective chapters; the cited Statement 10.4 merely provides wording for the
three forms, and its rule force does not participate in the classification logic—even if that
statement is revised in the future, the factual basis of the classification (the slot structure
of the four cases) still stands independently.
What is preserved. The heterogeneity beneath the word “suspension” is made explicit
49

by the classification, so the direction of lifting work becomes clear; the separation of the
classification basis from the wording source keeps this remark unaffected by revisions of
the cited statement. Easily misread as. The form classification ranks the difficulty of
the cases (wrong; the classification describes the location of the gap and the direction of
lifting, and outputs no difficulty measure).
10.4 Boundary Statement
Statement 10.5 (Boundary statement) [programmatic]: This paper does not predict
the flip time of any case and does not take a position on the truth values of the four
cases; regarding the November 2026 joint certification event, the reference in this paper
is limited to the event level described in its public text, and this framework does not
take a position on the mathematical correctness of that proof—what the framework
demonstrates is the procedure for registering, verifying, and rolling back an external
certification event, and the existence of an event-level registration does not constitute
any stance of this framework on the truth value of the event’s content; if the event
is withdrawn or is not reproducible in publicly searchable channels, the Riemann case
registration rolls back to suspension according to Definition 3.11 (external anchor
invalidated), a record is appended to the history log, and the object field and proposition
field remain unchanged. All deterministic claims of this paper are confined to the interior
of the framework—Theorem 1, Corollary 2.1, Proposition 3.1, Proposition 3.2,
Proposition 3.3, Proposition 4.1, Proposition 5.1, Proposition 6.1, Proposition
7.1, Proposition 8.1, Statement 10.2, and Remark 10.2 are proved statements, while
the remaining numbered statements are procedural conventions of the framework, and
this division of labor remains unchanged throughout the paper. The verification status
of the proved Tag (the distinction between pencil-and-paper proof chains and machine-
formalization certificates) is registered uniformly in Appendix D.4; the machine-readable
ledger format of all registration rows and the ledger reconciliation identities are given
in Appendix D.5; the Tag attachment rules are given in Appendix A.5; the completeness
boundary of the framework itself and the first migration execution outside the Millennium
set are given in Chapter 9.
What is preserved. The boundary between the provable part and the conventional
part of the framework is finally closed; the procedural stance toward external events, the
registration of the verification status of the proved Tag, the bookkeeping rules for the
ledger and Tag attachment, and the declaration of the framework’s own closed scope
each take their place, and this paper outputs no assertion beyond this boundary. Easily
misread as. The boundary statement is a humble gesture rather than a substantive
limitation (wrong; it is enforced by the conservation properties of Theorem 2 and
Theorem 3.1—assertions that cross the boundary have nowhere to be written in the
register).
The registration conclusions for the four cases are now complete: the syntactic layer
has no defects, no object field is ambiguous, no proposition field is established, and
no certificate status field has a verdict that crosses layers; all forms of suspension are
classified, and all conditions for lifting are operationalized. For cases still under suspension,
only one thing can be changed: within the instantiated budget quadruple, write the
first explicit protocol that satisfies the acceptance conditions. The migration example of
Chapter 9 shows that this sentence holds equally for objects outside the Millennium set.
Everything else—truth values, difficulty, timetables—is not in the register, and is not in
50

this paper.
Falsification and Correction Record
Original proposal (two-level criterion): the semantic existence layer can be characterized by
two levels, “weak existence/strong existence”, and the two levels suffice to carry the decision
table. →Falsification: this two-level scheme compresses four types of properties—whether
an object has standard-model reference, whether construction is complete, whether a
universal proposition is true, and whether a decision procedure exists—into one cell,
which is a category mistake; “strong existence” is equated with universal truth, mixing
object existence and proposition truth. →Asset disposition: split into object registration
(referred to/constructed/awaiting construction/no satisfying object) and target proposition
registration (established/not established/refuted) as two sub-registers; “strong existence”
is retained only for construction-type problems and renamed “construction achieved”.
Original proposal (theorem hybrid): a single theorem can simultaneously prove weak
existence, instance-level verifiability, and strong existence independently using a set
of indices of total recursive functions and a truncated family of Riemann zeros. →
Falsification: “strong existence” is not defined as an algorithmic property separable
by that recursion-theoretic example, and the theorem does not match its proof object;
writing external numerical verification into the theorem proper makes the theorem depend
on external results. →Asset disposition: restate as a separation theorem for truncated
verification and global decidability, define truncated propositions and universal propositions
via the Kleene normal form predicate, and let the undecidability of universal propositions
carry the conclusion; move the zero-truncation family out of the theorem proper and
downgrade it to a later case.
Original proposal (direct Riemann registration): the Riemann case can be directly
registered as “verified” in the verifiability layer. →Falsification: the budget quadruple
is not instantiated, which conflicts with the rule that a missing B may not support a
feasibility argument, and the register is self-contradictory; the existence of an external
joint certification event does not mean this paper has completed the internal mathematical
verification. →Asset disposition: downgrade to suspension (external certificate anchor
pending verification); expand external anchor verification into executable multiple obser-
vation points (channel existence, timestamp consistency, text retrievability, artifact hash,
statement hash, clean-environment reproduction, independent checker consistency), with
upgrade conditions stated item by item.
Original proposal (P/NP strong existence): register the P and NP cases as “strong
existence” in the semantic existence layer because the two language classes have been
constructively defined. →Falsification: the language classes having been constructed
only shows that object registration is complete; whether the target proposition P = NP
is established is a different matter, and conflating them misreads object existence as
proposition validity.
→Asset disposition: split registration—object registration as
constructed, target proposition registration as not established; change the missing slot from
“general protocol on the search side” to a decision-proof protocol and (if the proposition is
false) a finite counterexample language and lower-bound proof record.
Original proposal (substantive equivalence): the lifting of suspension “if and only if”
there exists an explicit protocol filling the missing slot within budget can be stated as a
substantive theorem. →Falsification: this “if and only if” is merely definitional content
of a state-transition rule; writing it as substantive equivalence lets a procedural rule
51

masquerade as a mathematical conclusion. →Asset disposition: restate as a registration
condition under the operational definition—the registration condition for lifting is the
existence of a certificate protocol accepted by the declared checker and satisfying the
budget constraint; tighten the template “involving an uncomputable individual implies
unverifiable” to require simultaneous absence of object encoding, property verification,
and a global proof channel before it can be invoked.
Original proposal (single-premise transmission chain): transmission from verified to
established can hold with the soundness statement Sound(S, Γ) as the sole premise. →
Falsification: in the same book, Proposition 3.1(a) already uses the consistency premise
separately in the writing conditions of the falsification column; the transmission chain
and the falsification column differ in having one premise present and the other absent,
so the premise standard splits; moreover, by Gödel’s second incompleteness theorem,
consistency must not be implicitly obtained as an in-system theorem, and the single-
premise formulation weakens the explicitness of premises outside the book. →Asset
disposition: Definition 3.9 adds two legitimate readings of the soundness statement (pure
soundness reading / consistency-including reading); Proposition 3.3 lists the soundness
statement and the consistency premise as two co-premises; the handling when a premise
is absent is attached to the registration-incompleteness mechanism of Definition 3.12,
and Remark 3.2 is expanded accordingly.
Original proposal (attach Lemma D.1 directly as proved according to maturity at the
method layer): the four-component algorithm skeleton for zero localization can enter the
book with proved status directly because the literature is mature. →Falsification: the
explicit upper bound on the derivative and the specific constants of the convexity bound
estimate on which component two depends, and the accuracy–radius linkage parameters of
component three, have not yet been registered in the book with their classical sources and
component-level acceptance records; tag discipline requires that tag strength not exceed
content strength, and maturity in the literature is an external fact, not a registered fact
in the book. →Asset disposition: downgrade Lemma D.1 to programmatic, keeping
the four-component skeleton and slot registration names as is; after completing the two
registrations, upgrade via Flip, and register the upgrade itself in the history log; the
method-layer assertion of Remark 5.1 is unaffected, and the hierarchical relation between
the two is explicitly separated in the main text.
Original proposal (the ledger is in sync with the manuscript at submission): the machine-
readable ledger registered in Appendix D.5 is naturally usable as the manuscript circulates.
→Falsification: D.5 registers the ledger’s maintenance obligations and desynchronization
handling, but does not register the delivery time point or the handling rules before delivery;
according to Rule 2.4, any state depending on an undelivered artifact must not support
an argument, and D.5’s own three identities have no executable object when the ledger is
absent, so the protocol’s constraint domain self-idles; in the same reconciliation round,
the chapter-distribution sentence of D.4 synchronously exposes an outdated form with
the addition of a proved item in Chapter 9. →Asset disposition: D.5 adds two clauses
on the delivery time point and pre-delivery handling; silence is never a legal state in the
register; the chapter distribution in D.4 is corrected to Chapters 2, 3, 4, 9, and 10.
52

Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Riemann, Bernhard. "Ueber die Anzahl der Primzahlen unter einer gegebenen
Grösse." Monatsberichte der Königlich Preussischen Akademie der Wissenschaften
zu Berlin (1859): 671–680.
[2] Sipser, Michael. Introduction to the Theory of Computation. 3rd ed. Boston:
Cengage Learning, 2012.
[3] Landauer, Rolf. "Irreversibility and Heat Generation in the Computing Process."
IBM Journal of Research and Development 5, no. 3 (1961): 183–191.
[4] Atiyah, Michael F., and Friedrich Hirzebruch. "Analytic Cycles on Complex
Manifolds." Topology 1 (1962): 25–45.
[5] Jaffe, Arthur, and Edward Witten. "Quantum Yang–Mills Theory." In The
Millennium Prize Problems, edited by James Carlson, Arthur Jaffe, and Andrew
Wiles, 129–152. Providence, RI: American Mathematical Society, 2006.
[6] Lean FRO and Mathlib Initiative. "Lean Verification of the Riemann Hypothesis:
Joint Statement." Web log post. November 21, 2026. Accessed November 22, 2026.
https://leanprover-community.github.io/blog/posts/riemann-hypothesis/.
[7] Mergen, Gokhan. "Inside the Claimed Lean 4 Proof of the Generalized Riemann
Hypothesis: A Non-Specialist Reader Guide." 2026. Accessed November 22, 2026.
https://www.gokhanmergen.com/pubs/grh-reader-
guide/GRH_Reader_Friendly_Guide.pdf.
[8] Platt, David J., and Timothy S. Trudgian. "The Riemann Hypothesis Is True up to
3 ×1012." Bulletin of the London Mathematical Society 53, no. 3 (2021): 792–797.
[9] Kleene, S. C. "Recursive Predicates and Quantifiers." Transactions of the American
Mathematical Society 53, no. 1 (1943): 41–73.
[10] Cook, Stephen A. "The Complexity of Theorem-Proving Procedures." In
Proceedings of the Third Annual ACM Symposium on Theory of Computing,
151–158. New York: Association for Computing Machinery, 1971.
[11] Hodge, W. V. D. "The Topological Invariants of Algebraic Varieties." In Proceedings
of the International Congress of Mathematicians, Cambridge, Massachusetts, 1950,
Vol. 1, 182–192. Providence, RI: American Mathematical Society, 1952.
[12] Lefschetz, Solomon. L’Analysis Situs et la Géométrie Algébrique. Paris:
Gauthier-Villars, 1924.
53

[13] Statman, R. "Structural Complexity of Proofs." Ph.D. thesis, Stanford University,
1974.
[14] Pudlák, P. "The Lengths of Proofs." In Handbook of Proof Theory, edited by S. R.
Buss, 547–637. Amsterdam: Elsevier, 1998.
Appendix A: Filling Manual for Three-Layer Verdict
Tables
A.1. Filling Rules for the Double Registration programmatic
When filling in any case row, ask yourself three questions in order. Question one: does the
object have a well-defined reference in the standard model? If yes, fill “referred to” in the
object column. Question two: has the object been constructed to the specification stated
in the problem? If yes, fill in “constructed” in the object column (construction achieved); if
the construction itself is the content of the problem, fill in “awaiting construction”; if it has
been proved that no satisfying object exists, fill in “no satisfying object”. Question three:
has the target proposition been established within the Statement system? This question
goes into the proposition column alone and takes one of the three values established,
not established, refuted. The first two questions and the third question are answered
in separate columns; any suggestion that “construction achieved implies universal truth
value” is prohibited mixing of the two.
What is preserved. The three-step self-examination fixes the filling procedure for the
object column and the proposition column, and mixing is rejected at the operational level.
Easily misread as. The third step is an automatic extension of the first two (wrong;
the three questions are mutually independent, and answering “yes” to the second question
does not advance the third).
A.2. Registration Rules for Composite Gaps programmatic
When a combination of signals from multiple layers cannot be classified into a single-layer
verdict, register it as a “cross-layer composite gap” and note the type of gap; the word
“conflict” is used only when the outputs of two layers genuinely negate each other. A
composite gap is a legitimate state and must be registered explicitly; it must not be
absorbed by a pass of any layer.
What is preserved. The wording of gap and conflict is each kept in its place, and the
signal types in the register are not confused. Easily misread as. A composite gap is an
error to be eliminated (wrong; it is a legitimate state, and the error lies only in failing to
register it or mislabelling it as a conflict).
A.3. Hard Budget Threshold Rules programmatic
The budget quadruple B has only two compliant forms: all four entries instantiated, or
the row containing neither “verified” nor “falsified”. In a formal registration card, wording
54

of the kind “suggested supplementary entry” is uniformly treated as a missing entry of
B, triggering incompleteness of registration; a pending budget suspension produces no
conclusion about speed or feasibility.
What is preserved. The budget threshold has, at the manual level, an independent
check item executable card by card. Easily misread as. When B has a missing entry
the row as a whole is invalid (wrong; the row remains validly registered as suspended, it
simply carries no verdict force).
A.4. Six Sample Mis-Fillings programmatic
Sample one: writing “holds” for not established — rejected on the basis of: the proposition
column has no such slot. Sample two: using reference of an object in place of establishment
of a proposition — rejected on the basis of: the write-in condition of Proposition 3.1
and Corollary 2.1. Sample three: reading suspension as a negative verdict — rejected on
the basis of: Definition 2.3, the suspension registration protocol being absent. Sample
four: exempting another layer’s omission by one layer’s pass — rejected on the basis of:
rule R1. Sample five: mis-writing “P and NP both constructed” as “P = NP established”
— rejected on the basis of: the object column and the proposition column being separated,
so well-definedness does not imply establishment. Sample six: mis-writing the existence
of an external certification event as this paper having completed mathematical internal
verification — rejected on the basis of: Proposition 3.2, an anchor producing no checker
run record. The rejection of all six samples occurs at the time of registration and does
not depend on the alertness of a post-hoc examiner.
What is preserved. The six samples cover the most common types of mixing, each
carrying an independent basis of rejection. Easily misread as. The samples exhaust all
possible mis-fillings (wrong; the samples are a high-frequency list, and novel mis-fillings
are rejected item by item under V1 through V5).
A.5. Rules for Tag Attachment programmatic
The three families of tags [proved] [programmatic] [measurement] together with the
Statement body to which they are attached constitute a single registration unit and must
not be separated in transcription. Any separation of tag from body caused by typesetting,
conversion, or excerpting (attachment rupture) triggers incompleteness of registration
according to Definition 3.12: the row carries no verdict force until repaired; repair has
restoration of attachment as its sole condition, and the history log is not retroactively
altered. When citing a single Statement, the tag is transcribed together with the body;
a tag string transcribed alone (such as the bare word “proved”) has no registration force.
This rule is the executional form of V1 (field type correctness) in the tag dimension: a
tag is not a comment but a registration field.
What is preserved. The registration force of a tag is bound to its physical location, and
ledger-surface integrity has a rejection mechanism at the operational level, not remaining
at the soft-constraint level of “please note”. Easily misread as. The attachment rule is
a typographic aesthetic requirement (wrong; it is a force rule — a row with attachment
rupture is suspended, receiving the same treatment as a row whose B is not instantiated).
55

Appendix B: Suspended-Registration Cards for the Four
Cases
Card 1 (Riemann hypothesis) [programmatic]: current mark—suspension (external
certificate anchor pending verification); budget field—B not instantiated, triggered by
incomplete registration; V—truncated verification record slot (published records exist,
numerical slot pending verification), external anchor event slot (the November 2026 joint
certification event has been registered); X—item-by-item verification records O1 to O6,
budget quadruple instantiation, internal verification records and Sound(S, Γ) premise
registration; r—cites “budget not instantiated” and “anchor verification incomplete”;
program event mark—on the books; rollback attachment—Rollback is triggered if public
channels cannot reproduce it or the artifact hash does not match.
What is preserved. Card 1 simultaneously registers the suspension status, the upgrade
checklist, and the failure path.
Easily misread as. Card 1 is a verified provisional form (incorrect; the current mark
is suspension, and none of the registration conditions for verified status is satisfied).
Card 2 (P vs. NP) [programmatic]: current mark—suspension; budget field—B not
instantiated, triggered by incomplete registration; V—verifier family slot {VL} (registered
by language, already in place); X—the decision-proof protocol for P = NP; the finite
counterexample language record in the case where the proposition is false and its lower-
bound proof record; budget quadruple instantiation; r—cites the absence of the decision-
proof protocol.
What is preserved. The missing-item list covers both truth cases and does not presuppose
that “the proposition is true”.
Easily misread as. The search-side protocol is an independent member of X (incorrect:
Remark 6.2 has already merged search over a fixed language and decision into a single
slot).
Card 3 (Yang–Mills) [programmatic]: current mark—suspension; budget field—B not
instantiated, triggered by incomplete registration; V—perturbative expansion record slot,
finite-lattice-spacing spectral lower-bound record slot (registered under a legitimate name),
axiom profile EYM premise slot; X—non-perturbative construction C, mass gap proof
G, inference chain closure R, continuum-limit connection theorem T, budget quadruple
instantiation; r—cites the absence of C; domain of applicability—the seven items of EYM
are prerequisites for all construction and spectral statements.
What is preserved. The slot topology of the construction-side suspension is fully entered
into the card, and the construction order has attachment points.
Easily misread as. Lattice records can serve as a substitute for T (incorrect:
Proposition 7.1 rules out registration that takes an unproved premise as an acceptance
condition).
Card 4 (Hodge conjecture) [programmatic]: current mark—suspension; budget field—
B not instantiated, triggered by incomplete registration; V—codimension-one Lefschetz
theorem record, positive record of the existence form for special variety families, integer-
coefficient counterexample record; X—domain-of-applicability statement A, unified object
encoding F (acceptance in three parts: syntax, coverage statement, mechanical decoding
procedure), algebraic-proof or counterexample certificate protocol D (certificate protocol
form acceptance), budget quadruple instantiation; r—cites the simultaneous absence of
F and D; lifting order—A to F to D; upgrading D to a unified decision algorithm is an
optional subsequent goal.
56

What is preserved. Every missing item on the protocol-format side of the suspension
carries its own acceptance condition.
Easily misread as. The overall decision algorithm is a necessary condition for lifting
the suspension (incorrect: the certificate protocol form already suffices for acceptance,
and the upgrade is optional).
Appendix C: Term Index
Registration row: a row of the register, consisting of six fields: object registration field,
target proposition registration field, certificate status field, protocol slot field, budget field,
and history log field (Definition 3.1).
Quadruple: the four objects registered in each row—mathematical object O, target
proposition P, certificate π, and budget B (Definition 3.2).
Budget quadruple: B = (t, L, k, E), where t is the upper bound on verification time,
L is the upper bound on the number of recorded rows, k is the upper bound on the
number of independent verifiers, and E is a closed-environment specification containing
the executable environment, dependency versions, artifact hashes, and re-verification
commands (Definition 2.2).
Suspension quintuple: (P, B, V, X, r), which are respectively the target proposition,
the budget, the set of available protocol slots, the set of missing protocol slots, and the
reason for suspension citing slots in X (Definition 2.3).
Suspension with undetermined budget: a suspension in which B has missing entries or
is not instantiated, producing no conclusions about speed or feasibility (Definition 2.3,
Rule 2.4).
Object registration: registers the reference or construction status of an object in
the standard model, with values referred to, constructed, awaiting construction, and no
satisfying object (Definition 3.3).
Construction achieved: the object is not only referred to but has also been constructed
according to the problem specification; used only for construction-type problems (Definition
3.3).
Target proposition registration: registers the establishment status of the target propo-
sition, with values established, not established, and refuted, relative to the declaration
system S (Definition 3.4).
Checker: Check_E(π, P), a mechanical procedure that returns accept or reject for a
certificate and a target proposition in environment E (Definition 3.7).
Acceptance conditions: L0, the checker returns accept; L1 to L4, the constraints on
time, number of rows, number of verifiers, and environment (Definition 3.8, Theorem 2).
Internal verification: a verification mode in which the checker actually runs and accepts
the certificate (Definition 3.5).
External event anchor: a verification mode that registers only public certification events
and their artifact identifiers, passing the acceptability conditions O1 to O6 (Definition
3.6).
Soundness statement: Sound(S, Γ), an off-book premise that statements provable in S
within Γ are true in the standard model (Definition 3.9).
Consistency premise: Con(S), an off-book premise registration declaring the consistency
of the declaration system S; together with the soundness statement it forms the twin
premises of the transmission chain (Proposition 3.3, Remark 3.2).
57

Transmission chain: the legitimate write path from verified to established, with the
soundness statement and the consistency premise as twin premises (Proposition 3.3).
Reversal operator Flip: the operator that performs state transitions, with writes
restricted to the certificate status field, the protocol slot field, and the history log field
(Definition 3.10).
Rollback operator Rollback: the operator that writes back state and appends to the
log under triggering circumstances such as anchor invalidation, without rewriting the
object field, the proposition field, or existing logs (Definition 3.11).
Register incompleteness: a meta-state of the certificate status field indicating that the
registration row itself is incomplete and produces no adjudicative effect (Definition 3.12).
Cross-sheaf composite gap: a registration category for when a multi-sheaf signal
combination cannot be assigned to a single-sheaf verdict; only when the outputs of two
sheaves genuinely negate each other is it called a conflict (Rule R2).
Truncated verification and global decidability separation theorem: there exist well-
defined objects whose truncated propositions are all mechanically verifiable while their
global properties admit no decision procedure (Theorem 1).
Register conservation invariant: legitimate transitions do not rewrite the object field or
the proposition field, the history log is append-only, and on condition failure the register
is unchanged (Theorem 2).
Register-legality invariant: V1 to V5—field types, budget instantiation, acceptance
records, field conservation, and premise attachment—are preserved under any operation
sequence (Theorem 3.1).
Tag attachment: the three families of tags and their statement subjects form a single
registration unit; rows with broken attachment are suspended as register-incomplete
(Appendix A.5).
Assertion ledger: the machine-readable ledger of all numbered registrations throughout
the paper, with three in-book identities ensuring that the ledger stays synchronized with
the body-text tags (Appendix D.5).
Appendix D: Formalisation Supplement
D.1. Complete Proof of Theorem 1 (proved)
Let T(e, x, y) denote the Kleene normal form predicate, where y codes a halting computa-
tion of φe on input x; the primitive recursiveness of T is the content of the Kleene normal
form theorem. Define S(e, m) := ∀x ≤m ∃y T(e, x, y) and Tot(e) := ∀x∃y T(e, x, y).
The proof has three steps.
Step one: S(e, m) is equivalent to ∃y0 . . . ∃ym (verifying
T(e, x, yx) separately for each x ≤m); the matrix is decidable, so S is a Σ1 relation.
A true instance is verified by m + 1 primitive-recursive checks, while a false instance
admits no finite mechanical falsification. Step two: Tot is Π2 in form. For any Π2 set
A = {z : ∀x∃y R(z, x, y)} with R primitive recursive, the s-m-n theorem yields a total
recursive g such that φg(z)(x) searches for the least y satisfying R(z, x, y); then z ∈A
if and only if g(z) ∈TOT. Hence TOT is a Π2-complete set. Step three: by the s-m-n
construction, take h such that φh(i) is total if and only if φi(i) halts; decidability of TOT
would imply decidability of the diagonal halting problem, a contradiction. This separates
finitely checkable truncation-level properties from global decidability. Q.E.D.
What is preserved. The proof chain of Theorem 1 closes completely, and its dependencies
are only the Kleene normal form theorem, the s-m-n theorem, and the undecidability of
58

the halting problem. Easily misread as. The theorem asserts that every global property
is undecidable (false: Remark 2.1 has already restricted it to an existential separation).
Lemma D.1 (programmatic strategy for the computability of zero location)
(programmatic): In the context of Riemann truncated families, the technical programme
of “every zero can be located mechanically” consists of four components. Component one,
contour subdivision: take rectangular contours along the height axis and use the argument
principle to evaluate the contour integral of (1/2πi) ζ′/ζ; its value equals the number of
zeros inside the contour minus the number of poles. There are no poles in the critical strip,
so the integral value is exactly the zero count. Repeatedly bisect the contours until every
small contour contains at most one zero. Component two, lower bound for zero isolation:
from an explicit upper bound on the derivative of ζ in the critical strip and the classical
convex-bound estimate on function values, one derives a computable positive lower bound
on the distance between adjacent zeros. Component three, finite-precision error bounds:
all computations are carried out in interval arithmetic, with each step carrying an error
radius; when the radius exceeds half the isolation lower bound, the working precision is
automatically increased. Component four, computability of the counting function: after
composing the first three components, the truncated proposition that the real part of the
nth nontrivial zero equals 1/2 can be mechanically verified. The reason this entry carries
the programmatic rather than proved tag is the framework’s discipline of tag strength:
the four components constitute an algorithmic skeleton, while the concrete constants
underlying Component two—namely the explicit derivative bound and the convex-bound
estimate—and the precision–radius coupling parameters of Component three have not
yet had their classical sources and component-level acceptance records entered in the
register. Before the content strength is completed, tag strength must not exceed content
strength. The completion path is definite: register retrievable classical sources for the
estimates used in Components two and three (the critical-strip derivative bound for ζ and
the convex bound), and append component-level acceptance records. Once both items are
in place, this entry can be upgraded from programmatic to proved by Flip; the upgrade
itself is a procedural event, registered in the history log. The registration of Remark
5.1 is not affected by this entry: that remark asserts methodological-level localisability
(the argument principle together with Newton iteration), whose classical basis is mature
and retrievable in the literature, whereas this entry registers the completeness of the
four-component skeleton; the two are at different levels.
What is preserved. The four-component structure of the skeleton and the slot-
registration names (materials related to zero location in the V set) remain unchanged;
only the tag and the completion path change—the value of the skeleton is not diminished
by the tag downgrade, and the upgrade channel is already written as a procedure. Easily
misread as. The tag downgrade rejects the computability conclusion (false; what the
downgrade registers is the absence of the premises of completeness, the direction of the
conclusion is unaffected, and the completion path is stated in full).
D.2. Formal Provisions for the Reversal and Rollback Operators
(programmatic)
Provision one (L0): every transfer request has CheckE(π, P) returning accept as its first
precondition; without this condition, the register is unchanged. Provision two (non-
overwritable log): the history log is append-only; rollback neither deletes nor rewrites
any existing entry, and revocation is realised by appending a rollback record. Provision
59

three (rollback operator): Rollback is triggered when an anchor condition later fails,
when a checker-reliability declaration is withdrawn, or when a budget field is audited
as uninstantiated; writes are restricted to the certificate-status field and one log entry.
Provision four (scope conventions for k and t): k is the upper bound on the number of
independent verifiers, whose executions may run in parallel; t is the total wall-clock-time
upper bound, an envelope bound under parallel execution and not diluted by parallelism;
when requesting a transfer, one must explicitly register whether the verification activity
is serial or parallel. Provision five (multi-slot updates): one request may fill multiple
slots, with each slot independently accepted; rewriting the status field is governed by
all preconditions of the requested transfer; slots failing acceptance remain in the X set,
accepted slots enter the V set, and partial acceptance does not constitute a status transfer.
What is preserved. The five provisions eliminate all scope ambiguity in operator
execution, and acceptance disagreements have a determinate disposition. Easily misread
as. Upon partial acceptance, the status field may be rewritten first (false: Provision five
explicitly states that partial acceptance does not constitute a status transfer).
D.3. External Anchor Verification Procedure (programmatic)
Anchor registration executes a seven-step operating procedure, corresponding to O1
through O6 in Definition 3.6. Step one: the artefact address is resolvable. Step two:
the timestamp is consistent with the declaration. Step three: the declaration text is
retrievable, and the publishing entity and co-signing identities are verifiable. Step four:
the artefact hash agrees with the one stated in the declaration. Step five: the hash of
the formal theorem statement in the declaration agrees with the hash of the registered
target-proposition formulation in this paper. Step six: reproduce the checker result in
a clean environment conforming to the E specification. Step seven: an independent
mirror or independent checker reaches the same conclusion (Steps six and seven jointly
implement the two independent requirements of O6). If any step fails, the anchor must
not be registered as passed; a merely accessible web page passing only Steps one through
three does not constitute an anchor—accessibility and reproducibility are separated by
the triple verification of the artefact hash, the statement hash, and the clean environment,
and false positives are excluded at the level of the procedure.
What is preserved. The seven-step procedure upgrades anchor verification from “looking
at the URL” to an audit checklist that can be signed off item by item. Easily misread
as. Passing all seven steps for an anchor means that internal mathematical verification is
complete (false: the gap identified in Proposition 3.2 remains unchanged at the level of
the procedure).
D.4. Master Registration of Verification Status for proved-Tagged
Entries (programmatic)
The verification status of all entries tagged proved in the paper (the list is governed by the
tags in the main text: the meta-framework and registration-calculus layer is distributed
across Chapters 2, 3, 4, 9, and 10; the assertion layer within cases is distributed across
Chapters 5 through 9, with Chapter 9 being the assertion layer of the outside-the-
Millennium-set migration case) is registered uniformly here. One master note covers all
of them: the proofs of these statements are given in full in this paper in the form of
pen-and-paper proof chains, without attached machine-formalised certificates (Lean/Coq
60

artefacts).
“A complete proof chain registered within the framework” and “external
machine verification completed” are two distinct registration states; the proved tag in this
paper registers only the former. The latter belongs to future work; before it is registered,
no proved tag may be read as stating that machine verification has been completed.
The external dependencies of the proved entries are limited to classical results that
can be independently recomputed: the Kleene normal form theorem, the s-m-n theorem,
the undecidability of the halting problem, Gödel’s second incompleteness theorem, the
argument principle and classical estimates from the theory of analytic functions, the
Lefschetz (1, 1) theorem, the Atiyah–Hirzebruch torsion-coefficient counterexample, and
standard constructions within ZFC. Each dependency can be independently recomputed
along the standard textbook argument, and the recomputation depends on none of the
procedural conventions of this paper.
What is preserved. Tag strength and verification status correspond one-to-one, so
the reader need not guess entry by entry whether a proved entry is accompanied by a
machine certificate. Easily misread as. The absence of a machine certificate weakens
the registration force of a proved entry (false; registration force is borne by the proof
chain, while a machine certificate is an additional independent verification channel whose
absence registers only a fact and does not devalue the content).
D.5. In-Register Format and Reconciliation Rules for the
Assertion Ledger (programmatic)
Every numbered registration in the paper (Definition, Convention, Rule, Theorem, Corol-
lary, Proposition, Statement, Remark, Registration) is maintained in an accompanying
machine-readable ledger file, with a uniform field format: number, registration type, chap-
ter location, tag (proved/programmatic/measurement), and premise dependencies
(the numbers of cited theorems and external references). The ledger maintains three
in-register identities: total number of ledger entries = number of scanned tags in the
main text = sum of the per-chapter distribution. Any inequality triggers registration
incompleteness, and the reconciliation conclusion must not be recorded as “consistent.”
Ledger reconciliation is incorporated into the “legality consistency” dimension of the
three-dimensional reconciliation procedure in Appendix E and is executed as its first
subcheck. Revisions to the ledger itself are governed by Provision two of D.2: append-only,
no overwrites, and historical forms are preserved completely in the log.
The ledger’s delivery time and pre-delivery disposition are registered as follows. Delivery
time: the ledger is delivered as a machine-readable file with the publicly circulated version,
and the act of delivery itself is registered in the history log. Pre-delivery disposition: while
the ledger remains undelivered, the three identities use the main-text tag scan as the
temporary checking baseline, and all checking conclusions under it must be registered as
“pre-delivery status of the ledger,” not as “consistent.” The provision “loss of synchronisation
entails suspension” has no triggering object during the undelivered period; this neither
constitutes loss of synchronisation nor is to be regarded as already synchronised. Beginning
with the first reconciliation after ledger delivery, that provision is activated and executed.
Any argument citing the ledger identities (including the legality dimension of the Appendix
E reconciliation procedure) is, before ledger delivery, restricted to the results of the main-
text tag scan.
What is preserved. Every citable assertion of the framework has a unique machine-
readable coordinate, so questions such as “how many proved entries are there,” “what is
61

the premise chain of a given assertion,” and “does the distribution total reconcile” become
mechanically answerable without manual full-text checking; when the ledger is absent,
its registration form changes from silence to an explicit rule. Easily misread as. The
ledger is a publication attachment (false; it is part of the register—when the ledger loses
synchronisation, the affected lines are suspended for registration incompleteness, with
the same force and constraints as the main text). Easily misread as. The pre-delivery
disposition provisions lower the force of the ledger (false; they write “how to register in
the event of absence” as an explicit rule, and silence has never been a legitimate state in
the register—explicitisation completes registration force rather than weakening it).
Appendix E: Three-Dimensional Reconciliation Protocol
E.1 programmatic Reconciliation Rule
After every change to chapter content, the register undergoes three-dimensional reconcilia-
tion: textual consistency — in the same case, the wording of the same field everywhere
traces back to the same Registration number; type consistency — each field’s value
belongs to its value range; legitimacy consistency — each row satisfies V1 through V5
and Rule 2.4. If any of the three dimensions is missing, the reconciliation conclusion is
not “consistent”.
What is preserved. Reconciliation is upgraded from textual proofreading to a legitimacy
audit. Easily misread as. Textual consistency alone passes reconciliation (error: the
first dimension is only a necessary condition; the third dimension is the verdict).
E.2 programmatic Reconciliation Record Format and Example
Reconciliation records enter the history log in the format: case, three-dimension conclusions,
triggered clause, disposal. Example (the Riemann row): textual consistency — the fields of
Chapter 5 agree word-for-word with Card 1, passed; type consistency — all values belong
to legitimate value ranges, passed; legitimacy consistency — not passed, the historical
card surface retains a residual form in which “verified” and “suggested supplementary
Registration” coexist, triggering Rule 2.4 and A.3; disposal — that historical form has
been cleared under the rollback clause, the current Registration is based on Card 1, and
the reconciliation conclusion is Registration incomplete, not “consistent”.
What is preserved. Problems found by reconciliation have formatted records, clause
citations, and disposal trajectories. Easily misread as. Disposal equals erasing history
(error: rollback only appends; historical forms are fully preserved in the log).
Note: this appendix set does not contain Appendices F and G; their main texts were not
provided with this draft and cannot be audited under the above protocol. After they are
added, they will be reviewed under the same three-dimensional reconciliation protocol,
and their conclusions are all Registration pending verification until then.
(End of Appendix, End of Paper)
62
