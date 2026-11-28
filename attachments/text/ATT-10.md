Semantic Grounding 10; The Trust Surface: How
Reproducible Verification Decouples the Scale of Trust
from the Scale of Proof
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 27, 2026
Abstract
This paper defines “how many things that verification does not cover one must
believe in order to accept a theorem” as a countable set — the trust surface TR(π) —
and fixes its decision rule under the frozen rule R-v1.0: any component that a third
party can recompute from public inputs and compare byte by byte does not enter the
trust surface, and only what must be believed does. The central structural conclusion
proved here is that the decoupling of verification scale from proof scale does not hold
unconditionally; its condition is a bit-for-bit reproducible build. Under that premise
the trust surface is contained in a five-component set independent of proof size —
hash function, verification kernel, hardware firmware and toolchain bootstrapping,
statement encoding, axiom set — and that upper bound is tight under the item-wise
independent failure modes supplied by the separation lemma. By contrast, inside
the explicit model M-v1.0 peer review without a shared reproducible channel has its
trust requirement confined to an interval with explicit constants, [c1L/ℓ, c2L/ℓ], and
the ratio of the two sides grows without bound in the scale; the multi-kernel case
yields a one-parameter interpolation theorem running from the product bound to
the union bound, with independence operationalised as three checkable criteria. The
external ledger and machine-check records of Section 2 have read-only status and are
registered under the source category “external ledger”; the anatomy of the event is
structural analysis only and submits no new adjudication of any existing verification
conclusion. Every numbered statement of the paper carries one of three labels —
proved, measured, programmatic — ledger line numbers and ex-ante registrations
are immutable once locked, and falsification conditions are registered ex ante in
the frozen ledger, the authority to adjudicate resting on third-party recomputation
rather than on the author of this paper.
Keywords: trust surface; reproducible build; formal verification; verification kernel;
pre-registered ledger; social process.
1
Introduction
1.1
The location of the problem
When a theorem is accepted, there is always a set of components at work in it: once
they fail, the conclusion fails with them, and their correctness is not confirmed by the
1

verification process of the theorem itself. Whether the size of this set of components
changes as a proof grows from ten pages to four hundred thousand pages is the sole
question of this article. The premise of this question is the acknowledgement of two
things. First, the observation that formal proofs increase reliability is not a new discovery:
it belongs to the formalisation programme that has existed since the 1970s, and has
been repeatedly asserted in the machine-checked proofs of the Four-Color Theorem and
the Kepler conjecture. Second, the argument that the social process of proof cannot be
mechanically replaced is equally old; its classical formulation treats mathematics as a
meaning network maintained by communal checking and transmission, in which machine
verification plays at most an auxiliary role. This article does not take sides between the
two, because what the two sides dispute is “reliability”, a quantity that has not been
commonly measured. This article substitutes a countable object: trust. Trust here is not
an attitude term but a set—under frozen decision rules, the minimal set of components
that must be believed in order to accept a theorem, and that is not covered by the
verification process of that theorem. This article measures the behaviour of this set as
proof scale varies, and gives two theorems concerning its structure.
1.2
An event that can serve as an initial reading
On 21 November 2026, a Lean formalisation library targeting the Riemann hypothe-
sis completed community verification: approximately 17.37 million lines, 175,187 files,
depending only on the Mathlib library, executing statement comparison, independent
compilation, kernel replay and axiom scan according to four pre-published criteria. Con-
verted at forty lines per page, the library corresponds to more than four hundred thousand
pages. What happened on that day was not “the mathematical community accepted the
Riemann hypothesis”, but “a group of people can claim to believe a statement verified by
machine”. The former formulation is journalistic; the latter can be broken into parts and
counted. What this article counts is the parts. This event constitutes no evidence for any
theorem; it is merely a large-scale instance of the framework of this article: its scale of
magnitude causes two quantities that were once discussed in merged fashion—the reading
volume required for understanding and the number of beliefs required for trust—to appear
simultaneously in separable form for the first time.
1.3
The shape of the answer
The answer is given by two theorems. The first is the collapse proposition: under the
premise of a bit-for-bit reproducible build, the trust surface is contained in a five-component
set independent of proof scale, and this upper bound is tight—tightness depends on a
separation lemma, which proves that each of the five components admits a failure mode
independent of the other four, so that no proper subset can serve as the trust surface in
a consistent sense. The second is the forking proposition: within a social-process model
that explicitly writes out parameters and observable criteria, the trust demand on the
peer review side grows linearly with text length, while the machine side is constantly a
constant, and the ratio of the two curves is unbounded as scale increases. Both assertions
are registered in ex-ante form in a read-only ledger: decision rule R-v1.0 was frozen before
the date of the event announcement, and any objection to it must take the form of a
competing rule registered in a separate volume, and may not be patched onto the original
version. The multi-kernel case yields a one-parameter interpolation theorem from the
2

product bound to the union bound; its point lies not in the interpolation formula itself,
but in turning “independence” from a verbal assumption into three publicly checkable
registration lines.
1.4
The stratification of this article’s own assertions and the
version interlocking rules
All statements of this article are divided into three classes of labels; the labels run
through the main text, the appendices, and the ledger appendix, serving as internal
meta-constraints and serving the traceability of third-party recomputation. The three
classes of labels are defined as follows:
1. [PROVED] under the premise of frozen rule R-v1.0, model M-v1.0, and the
corresponding version of the ledger, structural assertions obtainable through internal
reasoning, algebraic calculation, or construction of counterexamples within this
article; checkable by recomputation, not dependent on external empirical data
assignments.
2. [REGISTERED] parameters, weights, criteria, thresholds, and conversion con-
stants on which the theorem derivations depend; not proved by this article itself,
all stored in chapter tables or the appendix ledger; modifying any registered item
requires raising the corresponding version number as a whole, and in-place backfilling
is forbidden.
3. [PROGRAMMATIC] open problems, propositions awaiting empirical verification,
methodological outlooks; not belonging to proved theorems, and may not be used
as premises by downstream derivations.
The underlying constraints of version interlocking: the derivational validity of the theorem
layer (Chapters 3–7) is bound to the accompanying frozen objects: R-v1.0 (census rule), M-
v1.0 (review model); the output of weighted numerical computation (Chapter 8, Appendix
H) is bound to the weight ledger W-v1.1; the falsification protocol (Appendix B, Appendix
F) is bound to R-v1.0, M-v1.0, and the conversion constants internal to the protocol.
Interlocking rule: if a recomputer replaces any one of the bound objects (any
upgraded version of R/M/W), then numerical results obtained under the old
version may not be directly cited; structural theorems (pure logical derivations
of the [PROVED] class) may be inherited provided the rule definitions are
compatible. Labels do not alter the original theorem proofs; they serve only
as provenance metadata for recomputation.
1.5
Methodological constraints
This article enforces three writing disciplines. First, label stratification: every num-
bered statement must carry one of “[PROVED]”, “[MEASURED]”, “[REGISTERED]”,
“[PROGRAMMATIC]”; the measurement family is annotated as evidence rather than
theorem; the registration family consists of ledger lines for parameters, weights, criteria,
and thresholds, and revisions must raise the version as a whole with in-place backfilling
forbidden; the programmatic family may not be cited by any downstream argument except
as annotation; this distinction runs through the entire text. Second, ledger locking: all
3

assertions registered in the external ledger always maintain the ex-ante form—under frozen
rules, within a given window, the indicator will manifest a certain value—line-number
references may not be changed, source categories are listed separately, and the external
ledger and self-verification do not serve as evidence for each other. Third, the executability
of falsification: each theorem is equipped with an ex-ante registered falsification condition,
and adjudication is completed by third parties recomputing according to the frozen rules;
the authors of this article do not participate in the secondary interpretation of results. The
function of these disciplines is to downgrade possible disputes from disputes of standpoint
to disputes of procedure.
1.6
Structure
Chapter 2 freezes the decision rules and registers the external ledger; that chapter is
read-only. Chapter 3 gives the definition of the trust surface and its rule anchoring, and
distinguishes the two different measures of trust and understanding. Chapter 4 treats the
heterogeneity of trust items and gives simplified and exact forms of the three theorems
under the weighted framework. Chapter 5 proves the collapse proposition and tightness.
Chapter 6 gives the forking proposition and its model assumptions. Chapter 7 treats
the interpolation bounds and the independence criterion for multiple kernels. Chapter 8
applies the preceding framework to the anatomy of the event, performing only structural
analysis and ledger reconciliation. Chapter 9 gives conclusions, boundaries, and ex-ante
registered falsification points.
2
External Ledger and Machine-Check Records
All externally adjudicable assertions of this paper, together with their decision rules and
data, are registered in this section. This section is read-only: no subsequent revision may
rewrite this section; any revision to decision rule R must establish a separate version
R-v1.1 with an effective date noted, and must not overwrite R-v1.0.
2.1 The frozen rulebook
Trust-surface decision rule R-v1.0, frozen on 15 November 2026, prior to the event
announcement date of 21 November 2026. Rule R consists of a single demarcation, defined
precisely as follows: let component c output byte string y(c). If any third party can
independently recompute y(c) from public inputs and pass a byte-for-byte comparison,
then c is called bit-for-bit verifiable and c does not enter the trust surface; if y(c) cannot be
recomputed in this way, or the premises on which recomputation depends are themselves
not comparable, then c must be trusted and c enters the trust surface. Rule R-v1.0 itself
is registered as ledger entry 1; any challenge to R must be established as a new version
and recomputed, and must not be patched onto the original version.
2.2 Registration records
Record L1 (rulebook): the full text of R-v1.0 is as above, frozen date 2026-11-15. Source
category: self-verification (the rule is constructed by this paper), but its recomputability
is an external property—any third party may execute it item by item per 2.1.
4

Record L2 (census of the Riemann hypothesis library): the Lean formalisation library
announced on 2026-11-21, approximately 17.37 million lines, 175187 files, dependency set
consisting of the single library Mathlib. Source: joint community statement and indepen-
dent reader’s guide; source category: external ledger; any third party may independently
perform the census and check it against the public repository.
Record L3 (execution records of the four gates): the statement comparison checklist
has been published and is auditable item by item; the hash of the independent compilation
output has been published and can be recomputed and compared in a clean environment;
the kernel replay log and the axiom scan output have both been made public. Source
category: external ledger, comparable item by item.
Record L4 (opportunity-cost registration): if the independent-compilation gate is
removed, then by a census under rule R the trust surface is expected to increase from
5 items to 6 items (adding a new item, “construction process trustworthy”). This is an
ex-ante prediction, recomputable by third parties under R.
Record L5 (declaration of zero backfilling and zero retries): all numbers in this section
are first registrations; rulebook R-v1.0 has not undergone any revision after the event
announcement; this paper has not retroactively patched the rules with results.
2.3 The ex-ante form of bound assertions
Assertion A1 (machine side): under the frozen rule R-v1.0, for the Riemann hypothesis
library announced on 2026-11-21, a census of its trust surface under rule R is expected
to yield ∥TR∥= 5, the five components being the hash function, the verification kernel,
hardware firmware and toolchain bootstrapping, the statement encoding, and the axiom
set; the census process is independently recomputable by third parties using the same rule.
The indicator is the cardinality of the trust surface; the window is from the announcement
date to the submission date of this paper.
Assertion A2 (review side): under the frozen model M-v1.0 (the reviewer has no
reproducible verification channel; the criterion is given in 6.1), for text lengths L in the
interval 104 to 107 pages, the ratio of review-side trust demand to L lies in the band [c1, c2]
divided by ℓ, i.e. the demand lies in [c1 · L/ℓ, c2 · L/ℓ]; the constants c1 = κ, c2 = κ + λ
are given by the parameters of M-v1.0, whose definitions are registered in premise M4 of
6.2, and whose numerical values and the reasons for their assignment are registered in
Table 3 of 6.2. This prediction is recomputable by third parties using the same model; if
a recomputer replaces any parameter, a separate model version must be established, and
no backfilling onto the original version is permitted.
2.4 Declaration of category separation
The derivational assertions of this paper (Theorem 1, Theorem 2, the interpolation
theorem) are registered under the self-verification category; the Riemann library census
data, the gate execution records, and the opportunity-cost prediction are registered
under the external ledger category. The two categories are kept separate throughout the
arguments of this paper and do not serve as evidence for each other.
5

3
The Trust Surface
3.1
Rule anchoring
The “minimality” of the trust surface TR(π) is not a metaphysical assertion. Under the
frozen rule R-v1.0, its precise meaning is: TR(π) is the smallest set satisfying the following
closure condition—for any component c therein, the failure of c invalidates the judgment
“π has been verified”, and the correctness of c is not covered by the verification process
of π itself. The rule R has itself been frozen as the first ledger record, so the criterion
of “minimality” is externally recomputable: any third party holding R-v1.0 can redo the
census for any π; an objection to R must take the form of a competing rule R’, and the
difference between the set enumerated under R’ and the set enumerated under R is a
comparison that can be laid on the table, not an undecidable dispute.
This anchoring also delimits the argumentative boundary of the present chapter: the
chapter treats only the structural question of “which components enter the set, and how
the cardinality of the set varies with proof size”, and does not treat the differences in
nature among components or the weights of their failure consequences. The latter question
is borne by the weighted framework of Section 4. The definitions of this chapter are exact
at the level of cardinality; at the weighted level they are a simplified form. Wherever
∥TR∥appears in this chapter, it denotes equal-weight cardinality and must not be read as
a weighted measure.
Proof text π
L lines, ℓlines per
page
Bit-for-bit
reproducible build
fixed toolchain,
byte-identical artefact
Kernel replay
every step re-checked
from the listed axioms
Trust surface TR(π): what must be
believed
hash function
verification kernel
hardware, firmware, toolchain
bootstrap
statement encoding
axiom set
Outside TR(π): recomputable by any
third party and compared byte by byte
(rule R-v1.0)
Separation lemma: each of the five
admits a failure mode independent of the
other four, so no proper subset is a trust
surface in the consistent sense — hence
what survives is |TR(π)| = 5, tight and
independent of L.
Figure 1: The trust surface of a verified statement. Everything a third party can recompute from
public inputs and compare byte by byte stays outside TR(π); the residue is the five-component
set whose size is independent of the proof scale L. The separation lemma supplies five item-wise
independent failure modes, which is what makes the bound tight rather than merely valid.
3.2
Definitions and the five classes of components
Under the frozen rule R-v1.0 and the five-class, class-by-class enumeration criterion,
the trust-surface components of a typical formal verification fall into five classes; the
completeness of this enumeration is an assertion internal to the rule, not a rule-independent
6

assertion. The class-by-class census of the five classes under rule R is as follows.
(i) Hash function. The comparison of root hashes depends on the collision resistance
of the hash; this property cannot be proved inside the formal system and can only be
assumed as a computational assumption (constructing a collision in polynomial time is
infeasible), not as an impossibility in the information-theoretic sense.
(ii) Verification kernel. The kernel replays the proof term into a decision result; the
correctness of the kernel itself is not guaranteed by the theorem being verified—this is
precisely the reason for the “small kernel” design: to compress what must be trusted to
a minimum. The kernel item can be further split into two subcomponents: the kernel
bytecode (recomputable by independent compilation and replay, removed from the trust
surface under rule R) and the correctness of the kernel design (not coverable by the verified
object, entering the trust surface). This split applies symmetrically to all five items; see
below.
(iii) Hardware, firmware, and toolchain bootstrapping. The instruction stream, mi-
crocode, and firmware on which the kernel runs, together with the parts of the compiler
bootstrap chain that are not bit-for-bit recomputable, are not objects of verification. If
the bootstrap chain can be recomputed and compared on public inputs, it is removed
from this item under rule R; the parts that cannot be recomputed remain in this item.
This extended class plugs the bootstrapping loophole: the trust surface does not regress
indefinitely along the chain because “the compiler compiled the compiler”; the regression
stops at the non-recomputable point and is assigned to this item.
(iv) Statement encoding. The correspondence between the propositions formalised
in the formal text and natural-language propositions must be handled part by part: the
parts of the comparison list that are recomputable item by item (the syntactic objects of
the formal statements and their one-to-one correspondence with natural-language entries)
are not included in the trust surface; the semantic correspondence judgment “this entry is
that proposition” is included in the trust surface, and its minimal unit is defined as: each
formal statement corresponds to one natural-language proposition, the judge being the
community of domain experts. The boundary between the recomputable part and the
non-recomputable judgment is fixed by “whether the comparison list can be recomputed
item by item by a third party”.
(v) Axiom set. Verification guarantees only that the conclusion follows from the listed
axioms; whether the listed axioms are acceptable is a judgment outside verification. The
axiom set can likewise be split into two subcomponents: the enumeration of the axioms
(recomputable, removed from the trust surface) and the acceptance of the axioms (a
conventional judgment, entering the trust surface).
The above split remains symmetric across the five items: each item distinguishes “the
part that is bit-for-bit recomputable” from “the part that is not recomputable and must
be trusted”, and the latter is the subcomponent that truly enters the trust surface. Table 1
gives the correspondence between the five classes of components and the four verification
gates.
7

Table 1: Correspondence between the five classes of trust components and the four verification
gates
Trust component
Recomputable part
(removed)
Non-recomputable part
(enters trust surface)
Gate that
contracts it
Residual nature
Hash function
None
Collision-resistance
assumption
None (built-in
premise)
Computational
assumption
(cryptographic)
Verification kernel
Kernel bytecode
(independent compilation
and replay)
Correctness of the kernel
design
Multi-kernel
replay
Engineering
Hardware, firmware,
and toolchain
bootstrapping
Bootstrap segments
recomputable and
comparable on public inputs
Non-recomputable instruction
stream, microcode, firmware
segments
None (built-in
premise)
Physical
Statement encoding
Syntactic objects of the
comparison list and their
one-to-one correspondence
Semantic judgment “this
entry is that proposition”
Statement
comparison
Social
Axiom set
Enumeration of the axioms
Acceptance of the axioms
Axiom scan
Conventional
Table 1 must be read precisely: the four gates do not all contract the trust surface.
The kernel and axiom items are indeed compressed by the gates into an enumerable,
comparable form; statement encoding is compressed by half, the comparison list being
recomputable item by item, while the semantic correspondence judgment is still made
by humans; the hash and hardware-firmware items are not shaken at all, being built-in
premises. Hence the statement “the four gates collapse the trust surface” holds for two
of the items, half-holds for one, and fails for two. This chapter writes according to this
precise formulation.
Remark 3.1 (Asymmetry risk of the split). The above split is symmetric, but the non-
recomputable parts of the five items after the split still differ radically in failure mode,
recoverability of failure consequences, and scope of impact: a hash failure contaminates
every verification that depends on the hash (global, unrecoverable); a kernel failure can be
partially recovered by multi-kernel redundancy (global, partially recoverable); a hardware-
firmware failure is unrecoverable (global); a statement-encoding disagreement affects only
the propositions involved in the disagreement (local, partially recoverable); an axiom
set smuggling in out-of-scope assumptions is unrecoverable (global). The equal-weight
cardinality ∥TR∥= 5 of the five items is a simplified form of the measure, not an assertion
that the five items are “of equal weight”. The precise treatment of heterogeneity is given
in the weighted framework of Chapter 4; the theorems of this chapter, wherever stated in
cardinality form, are simplified expressions of weighted forms.
Preserved meaning: the five items are censused symmetrically under the binary rule
“whether bit-for-bit recomputable”, and the cardinality five is a rule-internally recomputable
structural quantity. / Easily misread as: the five items are equally weighty in the reliability
sense, or the five items have identical failure consequences.
3.3
The distinction from “understanding”
The trust surface and understanding are two distinct quantities. Understanding asks “into
how many segments a person must cut the text in order to confirm it item by item”, and
its scale grows with the text; trust asks “how many things a person must believe that are
not covered by verification”, and its scale is determined by the verification architecture. A
proof of four hundred thousand pages may require a person to believe five things while
8

requiring the person to read four hundred thousand pages; the two numbers do not conflict,
because they do not measure the same thing. Conflating the two yields the two equally
erroneous conclusions “machine verification relieves one of understanding” and “machine
verification is meaningless”.
There is one irremovable dependence between the two: the semantic correspondence
judgment of the statement-encoding item depends on the existence of a community of
domain experts. If the community perishes, the item has no criterion to execute, and the
trust surface degenerates into an undecidable state. The trust surface can be censused,
but the act of census itself presupposes a community capable of executing semantic
judgment. This is the implicit dependence of the trust surface on “understanding”, and
also a boundary of the definitions of this chapter; it does not constitute a refutation of
the definitions.
Preserved meaning: the scale of trust and the scale of understanding are two inde-
pendent measures; machine verification changes the former without necessarily changing
the latter.
/ Easily misread as: machine verification can replace understanding, or
understanding has no influence on the trust surface.
3.4
Closure and minimality of the trust surface
To make the proof premises of the subsequent theorems complete, the closure condition
and minimality are here written in testable form.
Definition 3.2 (Closure condition). Let U be the domain of all candidate components,
C ⊆U. We say C is closed for π under rule R if and only if: for any c ∈C, if c fails, then
the judgment “π has been verified” fails; and the correctness of c is not covered by the
verification process of π itself. Equivalently, C is the whole of the components “whose
failure would break the verification judgment and which are not covered by verification”.
Definition 3.3 (Minimality). We say C is minimal for π under R if and only if C is
closed and no proper subset C′ of C is also closed.
The strength of the minimality criterion must be stated: it is minimality in the sense
of set inclusion, not minimum cardinality, nor minimum weight. When several mutually
non-inclusive minimal closed sets exist, rule R must specify a selection criterion (this
chapter follows the criterion “class-by-class census of the five classes of components”),
otherwise TR(π) is not unique. This uniqueness problem can be dissolved at the cardinality
level by the enumeration of the five classes of components; at the weighted level it must
be handled separately by the weight ledger of Section 4.
Proposition 3.4 (Compatibility of closure and minimality). Under rule R-v1.0, for any
verified π, the set S formed by the non-recomputable parts of the five classes of components
is closed; and by the class-by-class enumeration criterion of the five classes, S is a minimal
closed set.
Proof. Closure: by the item-by-item analysis of the five items in 3.2, when the non-
recomputable part of each item fails, “π has been verified” fails, and its correctness is not
covered by verification, so S is closed. Minimality: let S′ be a proper subset of S; then
there is a non-recomputable part c of some class of components not belonging to S′. By
the failure-mode analysis of that class in 3.2, there is a scenario in which c fails while the
remaining components are correct; in that scenario the verification judgment fails and no
component in S′ covers this failure, so S′ is not closed. Hence S is minimal. Q.E.D.
9

Preserved meaning: the non-recomputable parts of the five classes of components
are the unique minimal closed set determined by class-by-class enumeration under rule
R. / Easily misread as: the five classes are the logically unique possible classification of
components, or minimality implies weighted minimality.
Remark 3.5 (Rule-relativity of minimality). The minimality of Proposition 3.1 is rule-
internal. Under a competing rule R’, the enumerated set can of course differ, and the
difference between the two rules is itself comparable and registrable. This chapter does
not claim that S is a minimal set independent of all rules; that claim is neither provable
nor needed here.
Preserved meaning: minimality holds relative to the frozen rule, and rule differences
can be externally compared. / Easily misread as: the five items are components necessary
under any reasonable rule.
3.5
Boundary declaration of the cardinality form
The definitions and propositions of this chapter are simplified forms in the following three
respects, which must be explicitly registered before entering subsequent chapters, lest
downstream arguments misuse them.
First, heterogeneity simplification. The five items differ radically in nature, and the
equal-weight count ∥TR∥= 5 does not carry the semantics “the five items are of equal
weight”. The definitions of the weighted trust surface T w
R (π) and of the weight ledger
W-v1.0, the specification of weight assignment, and the restatement of the theorems under
the weighted framework are given in Section 4.
Second, the precise scope of scale decoupling. The cardinality definition of this chapter
and the collapse theorem of Section 5 jointly assert: the cardinality of the trust surface is
decoupled from proof size. This decoupling does not exclude coupling between the trust
surface and the “number of statements”—if a proof is a conjunction of m mutually distinct
conclusions, the statement-encoding item may grow with m. The precise formulation of
decoupling is “relative to proof size”, not “relative to all scale parameters”. This boundary
is developed in the limitation declaration of the tightness construction of Section 5.
Third, the separation of measurement and theorem. This chapter produces no numerical
observations. Any machine-check value appearing in subsequent chapters (such as the
line count or file count of some formalisation library, or a trust-surface census result) is
registered in source uniformly as “machine check of this article (self-verification)”; it is
evidence, not a theorem, and must not be read as a theorem constant, nor passed off as
an external adjudication. Proposition 3.1 of this chapter is a rule-internal derivation, and
its premises (the freezing of rule R-v1.0 and the class-by-class enumeration criterion of
the five classes of components) are the applicability boundary of this chapter; when the
premises do not hold the proposition does not hold, and this chapter does not assert the
necessity of the premises.
Preserved meaning: the cardinality conclusions of this chapter are structural conclusions
that are rule-internal, specific in scale parameter, and free of numerical observation. /
Easily misread as: the cardinality five is an empirical discovery, or decoupling holds for
all scale parameters.
Summary of statement labels in this chapter: Remark 3.1 [PROVED] (obtained
directly from the item-by-item analysis of 3.2); Proposition 3.1 [PROVED]; Remark 3.2
[PROVED] (rule-relativity obtained directly from Definitions 3.1 and 3.2); the three
boundary declarations of 3.5 [PROVED] (being statements of the applicability conditions
10

of the definitions and propositions, containing no independent mathematical assertion).
This chapter contains no [MEASURED] or [PROGRAMMATIC] statements.
Interface with the full text: S and Proposition 3.1 of this chapter are the common
premise of the upper-bound direction and the tightness direction of the collapse theorem
of Section 5; Remark 3.1 of this chapter is the motivation and input of the weighted
framework of Section 4; item two of 3.5 of this chapter is the pre-registration of the
limitation declaration of the tightness construction of Section 5; the community dependence
of 3.3 of this chapter is the terminology alignment point for the assertion in the forking
theorem of Section 6 that the statement-encoding residual term does not return to zero.
4
Heterogeneity of Trust Items and the Weighted
Framework
4.1
Problem statement and scope of applicability
Section 3 gave, under the frozen rule R-v1.0, the cardinality definition of the trust
surface: the non-recomputable parts of the five components form a minimal closed
set S, and ∥TR(π)∥takes the value 5 for every verified π. This conclusion is rigorous
within the rule, but what it measures is “how many things must be believed”, not “how
heavy is the cost of believing each thing, or the consequence of its failure”. The five
items differ non-negligibly along three dimensions: they belong to different categories of
nature (cryptographic computational assumption, engineering implementation, physical
assumption, social judgement, mathematical convention), they have different failure modes,
and their failure consequences differ in scope of impact and in recoverability. Equal-weight
counting treats the five items as equivalent units; this is operable at the structural level
and simplifying at the measurement level.
The task of this chapter is not to overturn the cardinality conclusion, but to provide
a refined alternative measure for it and to make explicit the relation between the two.
The scope of applicability is as follows. First, all constructions in this chapter take the
minimal closed set S of Section 3 as their domain; no component is re-enumerated and
no sixth category of component is introduced. Second, the introduction of the weighted
framework does not alter the cardinality upper-bound conclusion of the collapse theorem
of Section 5; it alters only the formulation of tightness. Third, the assignment of weights
is itself a registration act independent of rule R-v1.0, and its reliability is no higher than
the reasons on which the registration rests; this chapter does not assert the objective
correctness of any particular weight value, but only the structural necessity of the weight
framework.
4.2
Diagnosis of heterogeneity
The five trust components can be distinguished along the following three dimensions.
Dimension one: the nature of the failure mode. The failure of a hash function is the
overturning of a computational assumption—the existence of a polynomial-time algorithm
constructing collision pairs. This is a catastrophic failure in the cryptographic sense:
once it occurs, the root comparison of every verification in which that hash function
participates no longer carries evidentiary force. The failure of the verification kernel is
an implementation defect or a malicious backdoor: the kernel may judge an incorrect
11

proof as valid, or a correct proof as invalid. Kernel failure can be partially mitigated by
multi-kernel redundancy, but the degree of mitigation depends on independence between
kernels, and independence is itself a quantity requiring a registered judgement (see Section
7). The failure of hardware firmware and toolchain bootstrapping is at the physical and
engineering level: microcode errors, firmware defects, bootstrapping-chain contamination.
The peculiarity of the bootstrapping chain is that its contamination can propagate without
modifying any source code (the Thompson construction), and the part that is not bit-for-
bit recomputable under rule R is precisely where such contamination hides. The failure of
statement encoding is at the level of social judgement: the community of domain experts
disagrees on “which natural-language proposition a formal statement corresponds to”, or
that judgement itself changes as the community turns over. The failure of the axiom set
is at the level of mathematical convention: the listed axioms are inconsistent, or they
smuggle in assumptions beyond the declared scope.
Dimension two: the recoverability of failure consequences. Hash failure is unrecoverable:
once collisions can be constructed efficiently, the evidentiary force of all prior verification
records depending on that hash is damaged simultaneously, and no local repair is available.
Kernel failure is partially recoverable through redundancy: if several kernels are registered
as strongly independent, the defect of a single kernel can be overridden by the judgements
of the others. Hardware firmware failure is unrecoverable: physical-level defects cannot
be eliminated by adding verification layers, but only avoided by replacing hardware or
isolating the defective component, and the avoidance act itself introduces new trust
items. Statement-encoding failure is partially recoverable: enlarging the community
or introducing cross-review reduces the probability of disagreement, but recovery is
incomplete, because the semantic-correspondence judgement has no external criterion
independent of the community. Axiom-set failure is unrecoverable: inconsistency of the
axiom set deprives all derivations under that axiom system of meaning simultaneously,
and the discovery of the inconsistency may itself depend on metatheoretic judgements
outside that axiom system.
Dimension three: scope of impact. The failures of the hash, the kernel, the hardware
firmware and the axiom set are all global: they lie at the bottom or the top of the
verification architecture, and their failure contaminates every verification depending on
that layer. The failure of statement encoding is local: a semantic misreading of one
formal statement affects only the proposition corresponding to that statement, not the
verification judgements of other statements in the same proof library.
Table 2 summarises the above diagnosis.
Table 2: Heterogeneity diagnosis of the five categories of trust items
Trust item
Category of nature
Failure mode
Recoverability
Scope of
impact
Hash function
Cryptographic
computational assumption
Collision pair constructible
in polynomial time
Unrecoverable
Global
Verification kernel
Engineering
implementation
Implementation defect or
backdoor
Partially recoverable by
multi-kernel redundancy
Global
Hardware firmware
and bootstrapping
Physical and engineering
Microcode error, firmware
defect, chain contamination
Unrecoverable
Global
Statement encoding
Social judgement
Community disagreement on
semantic correspondence
Partially recoverable by
enlarging community
Local
Axiom set
Mathematical convention
Inconsistency or out-of-scope
assumptions
Unrecoverable
Global
12

The reading of Table 2 must be precise: the distinction along three dimensions does not
mean that the five items can be assigned to three ordinal grades. Recoverability takes the
two values “unrecoverable” and “partially recoverable”, and scope of impact takes the two
values “global” and “local”, but these values are not themselves cardinalities and cannot be
added or multiplied directly. The simplification of the equal-weight cardinality ∥TR∥= 5
lies in this: it treats the five items as five equivalent counting units, whereas the diagnostic
table shows that the five items are incomparable along at least two dimensions. The
weighted framework of this chapter is precisely the formal treatment of this incomparability.
Remark 4.1 (Irremovability of heterogeneity). The difference in nature among the five
items is not due to coarseness of classification but is a feature of the concept of the trust
surface itself. The trust surface enumerates “the things that must be believed”, and the
relation “is believed” has different failure logics for objects of different types. An attempt
to eliminate heterogeneity by refining the classification only pushes heterogeneity down to
a finer level without eliminating it. The weighted framework does not promise to eliminate
heterogeneity; it promises only to make heterogeneity visible in the measurement.
What is preserved: the five items are incommensurable in failure logic; the equal-weight
cardinality is a structural count, not a measure. / Common misreading: the weighted
framework can restore full comparability among the five items.
4.3
Definition of the weighted trust surface
Definition 4.2 (Weight function). Let S be the five-component set determined in Section
3. The weight function w : S →R+ satisfies the following conditions.
(i) Positivity: w(c) > 0 for all c ∈S. A weight of zero would mean that the component
is not counted in the measure, which contradicts the definition that “the component
enters the trust surface”.
(ii) π-independence: w(c) does not depend on the particular proof π. Weight is a
property of the component category, not of a particular verification instance. This
condition guarantees that the weighted trust surface remains comparable when the
proof scale varies. If w were allowed to vary with π, the weighted measure would
degenerate into a quantity customised separately for each π, losing comparability
across proofs.
(iii) Registeredness: the value of w(c) and the reasons for its assignment are registered
in an independent weight ledger W-v1.0. W-v1.0 is frozen just as R-v1.0 is, and a
revision requires establishing W-v1.1 separately. Weight assignment does not fall
within the jurisdiction of R-v1.0: R is a binary rule deciding “whether to enter the
trust surface”; W is an assignment rule deciding “with what weight to count after
entering”.
Definition 4.3 (Weighted trust surface). For a verified π, the weighted trust surface is
defined as
∥T w
R (π)∥w =
X
c∈TR(π)
w(c).
Here TR(π) is the cardinality trust surface defined in Section 3. By Proposition 3.1 of
Section 3, TR(π) = S (under the category-by-category enumeration criterion), hence
∥T w
R (π)∥w = W ∗≡P
c∈S w(c), independent of π. The upper bound of the weighted
13

trust surface is the constant W ∗, whose constancy is inherited from the constancy of the
cardinality trust surface and introduces no new assumption.
Definition 4.4 (Registration specification for weight assignment). Each weight record
in W-v1.0 must contain three items: (a) the value of w(c); (b) the reason for the value,
which must cover at least the three dimensions of failure mode, recoverability and scope of
impact of that component in Table 2, and explain how the value is derived from these three
dimensions; (c) a reconciliation statement with existing engineering practice or public
literature. Reconciliation does not require w(c) to agree with any external numerical
value, but requires stating whether the reason for the value has a statable relation to
known failure cases or reliability analyses. If no statable relation exists, the record must
be marked “no external reconciliation”.
Remark 4.5 (Subjectivity and contestability of weights). Definition 4.1 does not require
w(c) to be “objective” or “unique”. Weight assignment is essentially a registration act; its
function is not to discover a truth value waiting to be discovered, but to make comparison
possible. Two researchers holding different weight-assignment schemes can compute the
weighted trust surface separately under W-v1.0 and W′-v1.0, and the difference itself
is an object that can be compared and contested. This chapter does not assert the
correctness of any particular weight value, but only this: without weight registration, the
comparison “which of the five items has the more serious failure” can be conducted only at
the rhetorical level; with registration, that comparison at least acquires a recomputable
form.
What is preserved: the weighted trust surface brings the five incommensurable compo-
nents into a comparable measurement space, at the cost that the weight assignment itself
becomes a contestable item. / Common misreading: weight assignment is an objective
measurement of failure severity.
4.4
Restatement of theorems under the weighted framework
This section restates three core assertions of subsequent chapters under the weighted
framework and makes explicit the relation between the cardinality form and the weighted
form. The restatement does not change the proof structure of the original assertions; it
changes only the object of measurement.
Theorem 4.6 (Weighted form of collapse). Under bit-for-bit reproducible build and rule
R-v1.0, for any formal proof π, ∥T w
R (π)∥w ≤W, where W = P
c∈S w(c) is independent of
the scale of π. Tightness direction: there exists a proof family {πn} with ∥πn∥→∞such
that ∥T w
R (πn)∥w = W for every n.
Proof. The upper-bound direction follows directly from Definition 4.2 and Proposition 3.1
of Section 3: TR(π) = S, so the weighted sum is constantly W. Tightness direction: the
tightness construction πn of Section 5 (the long expansion of the same short conclusion)—
under that construction the actual participation of the non-recomputable part of each of
the five items has been proved in Section 5. For weighted tightness it suffices to note that
w(c) > 0 holds for all c ∈S (Definition 4.1(i)), so the weighted sum of any proper subset
is strictly less than W ∗. Hence the proof family that makes cardinality tightness hold also
makes weighted tightness hold.
What is preserved: the constancy of the weighted upper bound has the same origin as
the constancy of the cardinality upper bound, and the tightness condition is the same. /
14

Common misreading: weighted tightness is stronger or weaker than cardinality tightness;
the two are equivalent on the tightness construction, differing only in the unit of measure.
Remark 4.7 (Relation between cardinality tightness and weighted tightness). Cardinality
tightness asserts that “any proper subset is not consistently sufficient”; weighted tightness
asserts that “the weighted sum of any proper subset is strictly less than the weighted sum
of the whole set”. By w(c) > 0, the former implies the latter. The converse does not
hold: if some w(c) were allowed to approach zero, weighted tightness could hold without
cardinality tightness. Hence weighted tightness is a weaker condition than cardinality
tightness, and this chapter adopts the positivity assumption w(c) > 0 so that the two are
logically aligned.
What is preserved: under the positive-weight assumption, weighted tightness and
cardinality tightness hold or fail together. / Common misreading: the weighted framework
makes tightness easier to satisfy.
Theorem 4.8 (Weighted form of forking). Within model M-v1.0, the machine-side
weighted trust demand is Wmachine = P
c∈S w(c) = W ∗, independent of L. The reviewer-
side weighted trust demand Dw(L) satisfies
wreview · c1 · L/ℓ≤Dw(L) ≤wreview · c2 · L/ℓ,
where wreview is the unit weight of reviewer-side non-recomputable dependence (registered
in W-v1.0), and c1, c2 are model parameters (as defined for M-v1.0). The upper bound of
the weighted ratio Wmachine/Dw(L) decreases without bound as L grows; equivalently, the
lower bound of Dw(L)/Wmachine grows without bound as L grows.
Proof. Machine side: by Theorem 4.1, the weighted sum is constantly W ∗, independent of
L. Reviewer side: model M-v1.0 gives the number of reviewers n ≥L/ℓ, each introducing
at least κ items of non-recomputable dependence, and the weight of each dependence is
registered in W-v1.0 as wreview (the model assumes equal weight for the dependences of
the same reviewer; this is a simplifying assumption of M-v1.0, and its revision requires
establishing M-v1.1 separately). Hence the lower bound is wreview ·κ·L/ℓ= wreview ·c1 ·L/ℓ.
The upper-bound direction is analogous: after apportioning coordination overhead, each
person has at most κ+λ items, giving wreview ·c2 ·L/ℓ. Ratio direction: the lower bound of
Dw(L) grows linearly in L, while Wmachine is constant, so the ratio is unbounded.
What is preserved: the weighted ratio removes the problem, present in the cardinality
ratio, that the units of measure on the two sides are inconsistent, making “forking” a
statement with consistent dimensions. / Common misreading: the weighted form proves
that the magnitude of forking is larger or smaller than the cardinality form shows; the
weighted form corrects only the dimensions and does not change the growth rate.
Remark 4.9 (Incommensurability of wreview with the machine-side weights). In Theorem 4.2,
wreview and the various weights in Wmachine are all registered in the same ledger W-v1.0, but
their reasons for assignment come from different failure logics: the machine-side weights
are based on the engineering and physical dimensions of Table 2, while the reviewer-side
weight is based on the failure mode of social coordination. The dimensional consistency of
the weighted ratio is formal: it guarantees that the measures on both sides are in “weight
units”, but does not guarantee that the weight units are substantively comparable. The
reader should read the weighted ratio as “a ratio in units of the weights registered in
W-v1.0”, not as “a ratio in the sense of severity”. This limitation is an inherent boundary
of the weight framework, not a repairable defect.
15

What is preserved: the weighted ratio is formally comparable, and its comparability is
conditional on registration in W-v1.0. / Common misreading: the weighted ratio gives an
objective comparison of machine verification and peer review in the sense of reliability.
Theorem 4.10 (Probabilistic interpretation of the weighted form of multi-kernel). In
the multi-kernel framework of Section 7, the defect probability pi of the i-th kernel should
be understood as a weighted probability: pw
i = wi · pi, where wi is the consequence weight
of failure of that kernel (registered in W-v1.0) and pi is the degree of belief that failure
occurs. Under this interpretation, the interpolation bound of Section 7 acts on the weighted
probabilities, not on the bare probabilities.
Proof. This restatement does not change the mathematical structure of the interpolation
bound; it changes only the interpretation of pi. If pi is substituted directly into the
interpolation formula Q p1−ρ
i
, the formula implicitly assumes that the consequences of
failure of the various kernels are equally heavy. The weighted interpretation absorbs the
difference in consequences into pw
i , so that the product structure of the interpolation
formula acts on “failure probabilities weighted by consequence”. The validity of this
operation depends on the registration stability of wi: if the consequence weights of failure
differ too greatly among kernels, pw
i may fall outside the interval [0, 1] (if wi > 1/pi), in
which case the interpolation formula must be truncated to 1. This chapter does not treat
the truncated case in depth and merely points out that this is a technical problem of the
weighted multi-kernel framework awaiting development.
What is preserved: the weighted probabilities absorb consequence weights into the
probability terms, so that the reliability analysis of multiple kernels no longer implicitly
assumes equal consequences. / Common misreading: the weighted probabilities are strict
probability measures; they are merely the original probabilities multiplied by a positive
consequence factor and need not satisfy the probability axioms.
Remark 4.11 (Incompleteness of Theorem 4.3). The proof of Theorem 4.3 is structural
rather than constructive: it states the intent and direction of the weighted interpretation,
but does not give a complete bound in the truncated case. This incompleteness must be
explicitly registered: the weighted multi-kernel framework lacks a rigorous upper bound
when wi · pi > 1, and downstream arguments citing Theorem 4.3 should cite only its
structural intent and must not read it as a complete interpolation theorem. A complete
treatment requires a weight normalisation specification in W-v1.1 and a separate derivation
thereafter.
What is preserved: Theorem 4.3 is a directional statement of the weighted multi-kernel
framework, not a complete theorem. / Common misreading: the weighted interpolation
bound already holds on the whole parameter range.
4.5
Scope of the weight framework and loss of precision
The weighted framework does not eliminate all the simplifications of the cardinality
definition of Section 3. What it eliminates is the specific simplification “the five items
are equally heavy”, at the cost of introducing a new, contestable assignment layer. The
following losses of precision must be kept visible in subsequent chapters.
First, weights cannot be fully reconciled.
Definition 4.3 requires the reasons for
assignment to be reconciled with existing practice, but the failure mode of “statement
encoding” in Table 2 (community semantic disagreement) lacks quantifiable engineering
16

failure data, so its weight assignment can rest only on structural argument rather than
empirical reconciliation. This means that the reliability of w(statement encoding) in
W-v1.0 is lower than that of the other four items. This difference must be marked in the
ledger and must not be ignored by downstream arguments.
Second, non-additivity of scope of impact. Global failure and local failure are simply
added by w(c) in the weighted sum, but the consequences of global failure have a
multiplicative structure: hash failure damages all verification records simultaneously, and
its consequence is not “adding one weight” but “invalidating the weights of the other
four items simultaneously”. The linear structure of the weighted sum cannot express this
multiplicative effect. This is a structural limitation of the weighted framework and must
be stated as an explanatory restriction in the anatomy of the event (Section 8).
Third, rules for using the weighted framework together with the cardinality frame-
work. This chapter does not assert that the weighted framework replaces the cardinality
framework. The collapse theorem of Section 5 is more concise in cardinality form, and its
proof does not depend on any assignment in W-v1.0; the forking theorem of Section 6
is dimensionally consistent in weighted form, but its core conclusion (unbounded ratio)
already holds in cardinality form. The position of this chapter is: the cardinality form is
used for structural assertions, and the weighted form is used for dimensionally consistent
comparison. The two must not be mixed in the same derivation without explanation.
What is preserved: the weighted framework is an additional measurement layer, not a
substitute for the cardinality framework; its gain in precision comes at the cost of intro-
ducing contestable assignments. / Common misreading: the weighted framework makes
the trust-surface measure “more precise”, so that the reliability of different verification
architectures can be compared in an empirical sense.
5
The Collapse Proposition
5.1
Argumentative framework and premise registration
This chapter proves two mutually supporting assertions: first, under bit-for-bit reproducible
builds and rule R-v1.0, the trust surface TR(π) is contained in a five-component set S that
is independent of proof size; second, this upper bound is tight, that is, there exists a family
of proofs for which the trust surface equals S exactly. Both assertions are stated within
the rules, and their force takes the definitions of Section 3 and the weighted framework of
Section 4 as boundary conditions.
The premises must be registered item by item before the proof. Premise A (bit-for-bit
reproducible build): starting from public source code and a public toolchain, any third
party can recompute the same set of bytes. This premise is a necessary condition for
the theorem to hold, not an optional engineering convenience. Without this premise,
the comparability of the source-tree hash and the root hash fails, and the transitivity
argument of Lemma 1 is invalidated. Premise B (freezing of rule R-v1.0): the census rules
for the trust surface have been registered and cannot be modified in the course of the
argument. Premise C (criterion for enumerating the five classes of components one by
one): when multiple minimal closed sets exist, TR(π) is determined by a class-by-class
census over the five classes of components. Premise D (collision resistance of the hash
function as a computational assumption): the collision resistance relied upon in this
chapter is the infeasibility of constructing collisions in polynomial time, not impossibility
in the information-theoretic sense. This assumption cannot be proved inside the formal
17

system; it can only be registered. Premise E (the correctness of the kernel is not covered
by the object being verified): the correctness of the verification kernel itself belongs to the
trust surface. This is a logical consequence of the “small kernel” design, not an optional
engineering choice.
Among the above premises, A and D are substantive: failure of A would deprive
the collapse proposition of its operational basis, and failure of D would overturn the
proof premise of Lemma 1. B and C are rule-like premises whose role is to fix the
census behaviour; they may be replaced by competing rules, but the conclusions after
replacement must be stated separately. E is a definitional premise, given directly by the
closure condition of Section 3.
All conclusions of this section are stated in cardinality form. By Theorem 4.1 of
Section 4, cardinality tightness and weighted tightness are true or false together under the
positive-weight assumption, so the conclusions of this section hold automatically in the
weighted framework and are not re-derived. Cardinality tightness is the simplified form;
the proof structure for weighted tightness (incompressibility of W ∗) is given in Section 4.
5.2
Lemma 1: hash transitivity
Lemma 1 (hash transitivity, computational-assumption form): let the source tree have m
leaf nodes, and let the root hash be obtained by merging the leaf hashes layer by layer
along the tree. Under Premise D (collision resistance as a polynomial-time computational
assumption): (i) a change in the content of any leaf changes the root hash with over-
whelming probability; (ii) confirming that the root hash agrees with a trusted reference
value confirms that all leaf contents agree with those used to generate that root hash; (iii)
the independent trust items required by the verifier do not grow with m.
Proof. (i) Let the content of leaf i be changed from x to x′, with x̸ = x′. Along the
path from that leaf to the root, each layer’s merge operation receives different inputs (at
least at the bottom layer they differ); if the output of some layer’s merge equals that of
the original path, then a colliding pair has been constructed at that layer. By Premise
D, constructing a colliding pair in polynomial time is infeasible, so at least one layer’s
output on the path changes, and the root hash changes. (ii) Conversely: if the root hash
agrees with the trusted reference value while some leaf content differs from that used to
generate the reference value, then by (i) the root hash should differ with overwhelming
probability, a contradiction. Hence agreement of the root implies agreement of all leaf
contents (under the computational assumption). (iii) The verifier starts from the trusted
reference root value, recomputes layer by layer along the tree, and compares against the
published values; the number of comparisons is the tree height O(log m). The independent
trust item required for the comparison is the collision-resistance assumption of the hash
function itself, and this item does not vary with m. QED.
Remark 5.1 (condition sensitivity of Lemma 1): the conclusion of Lemma 1 depends
on the strength of Premise D. If collision resistance is weakened to “constructing collisions
is difficult in practice”, then the “overwhelming probability” of (i) must be replaced
by “infeasibility under known attack complexity”; the proof structure of the lemma is
unchanged, but its statement must be weakened accordingly. In recent years, collision
attacks on SHA-256 have advanced to 37 steps; this progress does not overturn Lemma 1
(37 steps is far from covering the full algorithm), but it shows that the strength of Premise
D is a quantity requiring continuous registration, not a one-time assumption. The proof
of Lemma 1 does not depend on the specific strength parameter of collision resistance,
18

only on its property of being “infeasible”; if that property is overturned, the lemma fails
and the upper-bound direction of the collapse proposition fails with it.
Preserved meaning: hash transitivity, under the computational assumption, makes
the verifier’s trust items not grow with the number of leaves. / Liable to be misread as:
hash transitivity is an information-theoretic necessity, or the lemma fails completely once
collision resistance is weakened (the latter holds only when collisions can be constructed
efficiently).
5.3
Lemma 2: the separation lemma
Lemma 2 (separation lemma): for each component c in the five-component set S, there
exists a failure mode such that c fails while the other four components are all correct, and
under that failure mode the judgement “π has been verified” fails. The five failure modes
are mutually independent; no component’s failure is absorbed by another component’s
correctness.
Proof. For each component, construct a failure scenario and verify one by one that
the other four remain correct in that scenario and cannot absorb the failure.
Hash function: suppose there exists a polynomial-time algorithm A that outputs a
colliding pair (x, x′), x̸ = x′, such that hash(x) = hash(x′). Construct the scenario: the
actual content of the source tree is x′, but the published root hash corresponds to x. The
kernel, hardware, encoding and axioms all run correctly, but the root comparison yields a
false positive, and the judgement “π has been verified” rests on incorrect content. The
other four cannot absorb this failure: the kernel replays the proof terms of x′ (if x′ contains
a correct proof the kernel judges it valid, but the object verified has already deviated
from the claimed x); the statement encoding does not involve the hash; the axiom set
does not involve the hash; the hardware does not involve the hash. This scenario requires
only the hash assumption to fail.
Verification kernel: suppose the kernel has an implementation defect that judges some
incorrect encoding as valid (or a correct proof as invalid). Construct the scenario: the
hash, hardware, encoding and axioms are all correct, but the kernel gives an incorrect
judgement when replaying a particular proof term. The other four cannot absorb this
failure: the hash only guarantees byte consistency, not the correctness of the kernel’s
judgement; the statement encoding does not involve the kernel’s judgement; the axiom
set is an input to the kernel rather than an output; the hardware correctly executes the
kernel’s (defective) bytecode. This scenario requires only the kernel to fail.
Hardware firmware and toolchain bootstrapping: suppose the underlying hardware
implementation has a design defect (such as a floating-point unit bug or state contamination
caused by branch prediction) that, under particular inputs, causes correct kernel bytes
to produce an incorrect execution result. Construct the scenario: the kernel bytecode
is correct, the hash, encoding and axioms are all correct, but the hardware produces a
deviation when running the kernel. The other four cannot absorb it: the hash verifies
bytes rather than execution results; the kernel bytecode is correct but is not correctly
executed; the encoding and axioms do not involve hardware execution. This scenario
requires only the hardware to fail. Note: this failure mode is attributed to the hardware
implementation itself, not to a subsequent microcode patch; the latter is a repair action,
not an inherent failure mode.
Statement encoding: suppose the formal proof is entirely correct, the kernel judges it
valid, and the hash and hardware are both normal, but the natural-language proposition
19

corresponding to the formal statement is misread by the community of domain experts
as another proposition (or unresolvable disagreement arises within the community about
that correspondence). Construct the scenario: everything on the machine side passes, but
the judgement “π has been verified” is misaligned at the semantic level—what is verified
is the formal statement, while what is accepted is another natural-language proposition.
The other four cannot absorb it: the hash, kernel, hardware and axioms all do not involve
the judgement of semantic correspondence. This scenario requires only the statement
encoding to fail.
Axiom set: suppose the listed axioms derive the conclusion without error, but the
axiom set smuggles in assumptions beyond the declared scope (for example an unnoticed
strong choice axiom or an implicit consistency assumption). Construct the scenario:
the hash, kernel, hardware and encoding are all correct, and the verification process
faithfully reports that “the conclusion follows from the listed axioms”, but the listed
axioms themselves exceed the agreed scope accepted by the community. The other four
cannot absorb it: the kernel checks only the derivability relation, not the acceptability of
the axioms; the hash and hardware do not involve the content of the axioms; the statement
encoding concerns only the correspondence of propositions, not the scope of the axioms.
This scenario requires only the axiom set to fail.
Each of the five scenarios requires only its corresponding component to fail, and the
correctness of the other four in that scenario does not constitute coverage of that failure.
Hence the failure modes are mutually independent. QED.
Remark 5.2 (strength and boundary of the separation lemma): the “independence” in
Lemma 2 is logical independence at the level of failure modes, not statistical independence,
nor independence in the severity of consequences. The failure modes of two components
may occur simultaneously (for example the kernel and the hardware failing together);
Lemma 2 does not exclude such co-occurrence; it asserts only that each component’s
failure is not absorbed by the correctness of the remaining components. This distinction
is the key to the tightness argument: tightness requires that “no proper subset suffices”,
not that “failure modes are mutually exclusive”. The weighted framework of Section 4
further points out that the five items are not equivalent in the recoverability of failure
consequences or in scope of impact, but weighted tightness requires only w(c) > 0, so the
separation lemma remains sufficient in the weighted framework.
Preserved meaning: the failures of the five components are logically non-absorbable by
one another, and no proper subset can consistently serve as the trust surface. / Liable to
be misread as: the five failures are statistically independent, or the consequences of the
five failures carry equal weight.
5.4
Theorem 1: collapse and tightness
Theorem 1 (collapse and tightness, cardinality form): under Premises A to E: (1) for any
formal proof π one has TR(π) ⊆S, where S is the set of five components:/n
• hash function;
• verification kernel;
• hardware firmware and toolchain bootstrapping;
• statement encoding;
• axiom set.
The set S is independent of the size of π. (2) this upper bound is tight: there exists a
family of proofs {πn} with ∥πn∥→∞such that TR(πn) = S for every n.
20

Proof. (1) Upper-bound direction. The meaning of a bit-for-bit reproducible build
(Premise A) is: starting from public source code and a public toolchain, anyone can
recompute the same set of bytes. The product of verification is a quadruple: source-tree
hash, dependency hash, root hash, and decision result. The verifier must confirm the
correspondence among these four. By Lemma 1, confirming the root hash confirms all
leaf contents; the comparison cost is on the order of the tree height and generates no new
trust items. The computational cost of kernel replay is proportional to the size of the
proof term, but the correctness of replay is borne by the kernel; the non-recomputable
part of the kernel (the correctness of the kernel design) is fixed in size and does not grow
with π. For any component not in S, its output can be recomputed and compared from
public inputs, and it is removed from the trust surface by rule R. The five components in
S each possess an independent failure mode by Lemma 2 and none can be removed by R.
Hence TR(π) ⊆S, and ∥S∥is unrelated to π.
(2) Tightness direction. Take any arbitrarily large n and construct πn as a long
unfolding of the same short conclusion: write out the proof of that conclusion n times
and merge them at the end. Check item by item the participation of the five components
under this construction. Hash: the root hash grows with n and must be compared, but
the hash item itself does not become multiple components because of n; kernel: n copies
must be replayed, but the kernel item remains a single component; hardware firmware and
bootstrapping: as the carrying layer, unchanged; statement encoding: the n unfoldings
share a single encoding, and the encoding item neither increases nor disappears because of
n; axioms: they must be cited, and the axiom item is unchanged. By Lemma 2, the five
components in πn still each possess an independent failure mode, so TR(πn) cannot be any
proper subset of S: if component c is removed, then the failure mode of c makes “πn has
been verified” fail while the verification process has no coverage for it, violating the closure
condition. Therefore TR(πn) = S. Since ∥πn∥grows linearly with n, the proposition holds.
QED.
Remark 5.3 (declaration of the limitations of the tightness construction): the tightness
construction πn relies on the particularity of “repeating the same conclusion”, whose
role is to keep the statement-encoding item from growing with n. For the construction
“conjunction of m distinct conclusions”, the statement-encoding item may grow with m
(each conclusion independently corresponds to a natural-language proposition). In this
case the cardinality of the trust surface is still decoupled from proof size (since ∥S∥is
unchanged), but is coupled to the number of statements m. The precise scope of the
decoupling is: decoupled relative to proof size, not excluding coupling relative to the
number of statements. This boundary was pre-registered in Section 3, and its necessity is
confirmed here by construction analysis. The legitimacy of the tightness construction is
not impaired by this limitation: Theorem 1(2) asserts that “there exists a family of proofs
such that TR = S”, not that “TR = S for all families of proofs”. An existence assertion is
satisfied by a single construction.
Preserved meaning: the trust-surface upper bound is decoupled from proof size, and
there exists a family of proofs that fully consumes the upper bound. / Liable to be misread
as: the trust surface of every proof is exactly the five items, or the decoupling holds for
all size parameters.
Remark 5.4 (rule-relativity of the collapse proposition): all conclusions of Theorem
1 hold within rule R-v1.0. Under a competing rule R′, the set produced by the census
may differ; the difference between the two rules is itself comparable and registrable. This
chapter does not claim that S is a minimal set independent of all rules. This rule-relativity
21

is a direct consequence of the anchoring work of Section 3, not a defect of the theorem. If
R′ removes some component from the trust surface (for example, reclassifying the semantic
judgement of statement encoding as “recomputable”), then the corresponding statement
of Theorem 1 under R′ must be reproved, and its conclusion may differ from S.
Preserved meaning: the collapse proposition is determinate within the frozen rule, and
rule differences can be compared externally. / Liable to be misread as: the five items are
the necessary component set under any reasonable rule.
5.5
Determinacy of the conclusions and risk statement
The determinately established part of Theorem 1: under Premises A to E, the proof chain
of the upper-bound direction (1) is complete, and its reliability depends on the continued
validity of Premise D (collision resistance). The proof chain of the tightness direction (2)
is complete, and its establishment does not depend on additional empirical assumptions.
The five failure constructions of the separation lemma (Lemma 2) are rigorous at the
logical level, but their practical relevance is not equivalent: the scenarios of statement-
encoding failure and axiom-set failure are more common in formalisation practice, while
the scenarios of hash failure and hardware failure are rarer in engineering practice but
have more global consequences. This difference does not affect the logical conclusions, but
it affects the reader’s judgement of “which item most deserves attention”—the latter is
the object of the weighted framework of Section 4, not an assertion of this chapter.
The part awaiting verification or containing potential defects: the long-term validity of
Premise D cannot be proved by this chapter. If a practical collision attack on the current
hash function appears in the future, the “infeasibility” premise of Lemma 1 is overturned
and the upper-bound direction of Theorem 1(1) fails. This risk is outside the control of this
chapter but has been registered in the falsification conditions. Another potential defect
is the “unnaturalness” of the tightness construction: πn, as a repeated unfolding, would
not appear in mathematical practice; the practical significance of the tightness conclusion
lies in its excluding the possibility of “slack in the upper bound”, not in asserting that
the trust surface of a real proof necessarily reaches the upper bound. The TR of a real
proof may be strictly smaller than S (for example when the statement-encoding item does
not actually constitute a dispute because of the determinacy of the semantic judgement);
this does not constitute a refutation of Theorem 1, because Theorem 1 asserts the upper
bound and the existence of tightness, not a lower bound.
Interfaces with subsequent chapters: the cardinality form of Theorem 1 is the machine-
side input to the forking theorem of Section 6; Theorem 4.1 of Section 4 provides the
parallel conclusion in weighted form; the weighted expression of the residual item in the
anatomy of the event of Section 8 (Wresidual = whash + whardware + wencoding_residual) takes
the composition of S in this chapter as its premise; the falsification conditions of Section
9 are directed at the upper-bound direction of Theorem 1(1).
Summary of statement labels in this chapter: Lemma 1 [PROVED] (under Premise
D); Remark 5.1 [PROVED] (condition-sensitivity explanation, containing no independent
mathematical assertion); Lemma 2 [PROVED]; Remark 5.2 [PROVED] (conceptual
clarification); Theorem 1 [PROVED] (under Premises A to E); Remark 5.3 [PROVED]
(analysis of construction limitations); Remark 5.4 [PROVED] (rule-relativity, obtained
directly from the definitions of Section 3). This chapter contains no [MEASURED] or
[PROGRAMMATIC] statements.
22

6
The Forking Proposition
6.1
Argumentative framework and the necessity of a model
The collapse proposition of Section 5 characterises the machine side: under bit-for-bit
reproducible builds and frozen rules, the trust surface is bounded by five components,
independent of proof size. This chapter treats the other side: peer review. To place
both sides on the same diagram for comparison, a methodological problem must first be
resolved: there is no generally accepted formal model of the trust mechanism of peer
review. Any quantitative assertion about it, unless a model is first written down and its
parameters frozen, is mere rhetoric.
This chapter therefore adopts the following strategy: first write down an explicit
model M-v1.0, freeze its parameters and observable criteria, and then derive the forking
conclusion within that model. The force of in-model conclusions is strictly confined to the
model; reading them as empirical laws is a transgression. This limitation is not a weakness
of the chapter but the necessary price of any quantitative statement about a social process
in the absence of a formalised benchmark. De Millo, Lipton and Perlis argued in 1979
that formal verification cannot replace the social process on which mathematical proof
depends; this chapter does not repeat that argument nor take sides, but merely writes the
part of the “social process” that can be modelled—the relation between the number of
reviewers and the scale of non-recomputable dependence—as a recomputable model.
The versioning rule of model M-v1.0 is the same as that of rule R-v1.0: a revision must
be established as a separate M-v1.1 and must not be patched onto the original version.
Parameter values and criteria are frozen together, so that third parties may recompute
independently on that basis.
proof scale L (lines)
trust requirement
machine side: constant in L
peer review with no shared
reproducible channel: inside
[c1L/ℓ, c2L/ℓ]
ratio
unbounded
Multi-kernel (N kernels, defect δi):
product bound Q
i(1 −δi)
−→union bound min{1, P
i δi}
one parameter interpolates;
independence registered as three
checkable criteria, not assumed
Model M-v1.0, parameters and observable criteria
written out: the fork is structural, not empirical — one
side grows with L, the other does not.
Figure 2: The forking proposition. Inside the explicit model M-v1.0 the trust requirement of
peer review grows linearly in the proof scale, with explicit constants c1, c2 and the page-to-line
ratio ℓ; on the machine side it is constant. The ratio of the two is therefore unbounded, and
“decoupling” is a statement about the machine side only. The inset records the multi-kernel case:
a one-parameter family running from the product bound to the union bound, with independence
registered rather than assumed.
23

6.2
Structure of model M-v1.0
Premise M1 (text length and reading bandwidth): let the length of the text under review
be L pages. The per-reviewer reading bandwidth is ℓpages. Then the number of reviewers
n required satisfies n ≥L/ℓ. Here L and ℓare both model parameters; the value of ℓis
registered in Table 3. This chapter does not claim the empirical correctness of ℓ, only the
conclusions derived under that parameter.
Premise M2 (no shared reproducible verification channel): there is no shared repro-
ducible verification channel among reviewers. The observable criterion for this premise is:
if reviewers cannot independently recompute the same set of bytes and compare them
byte by byte—that is, if there is no shared hash root for the parties to compare—then it
is judged that no channel exists. Any third party can apply this criterion to any review
process. Note that the criterion is binary: partial shared infrastructure (such as preprint
servers or citation databases) does not constitute a “reproducible verification channel”,
because such sharing does not provide byte-level independent recomputation capability.
The coarseness of the binary criterion is registered in Section 6.5 as a model limitation; a
revision with a channel-completeness parameter must be established as a separate M-v1.1.
Premise M3 (individual lower bound on non-recomputable dependence): each reviewer
introduces at least κ items of dependence that cannot be recomputed byte by byte. The
justification for the value of κ is as follows: a reviewer’s acceptance of a judgement
involves dependence on at least one of the following—dependence on the judgements of
other reviewers, dependence on the editorial and review process, dependence on domain
consensus. These dependences enter the trust surface under rule R of Chapter 3, and the
dependence items of different reviewers cannot absorb one another: dependence on others’
judgements differentiates with each individual reviewer, and no shared hash root exists to
compress them. M-v1.0 takes κ ≥1. The derivation of this chapter uses the frozen value
κ = 2.
Premise M4 (apportionment of coordination overhead): the fixed coordination overhead
of the review process is apportioned at λ items per reviewer, λ ≥0. The difference between
this item and κ is that κ is the dependence item generated by each reviewer himself,
whereas λ is the per-capita share of process-level overhead (such as editorial decisions,
version management, communication coordination). M-v1.0 takes the frozen value λ = 1,
and takes c1 = κ = 2, c2 = κ + λ = 3.
Premise M5 (linearity assumption for coordination overhead): M-v1.0 assumes that
coordination overhead grows linearly with the number of reviewers n. This assumption is
the strongest limitation of the model. Organising n reviewers may require hierarchical
coordination (logarithmic growth) or superlinear coordination (communication cost grow-
ing as the square of the number of people). Section 6.5 gives a sensitivity analysis of the
three cases, showing that the core conclusion is not reversed in any of the three, though
the growth rates differ.
Table 3 gives the frozen parameter values of M-v1.0. The function of these values is
to provide a common yardstick for recomputation; they are model registration values,
not empirical laws, nor constants proved by this paper. Any recomputer may replace the
parameters wholesale and rerun the model, but the replaced model must be established
as a separate version and must not be backfilled into M-v1.0.
24

Table 3: Frozen parameter registration of M-v1.0
Parameter
Registered
value
Registration reason
Recomputation and replacement rule
L
model variable
length of the text under review, in pages
takes values in the window [104, 107]
pages
ℓ
25 pages
per-capita registered reading bandwidth; this
value makes the adjudication scale of 107 lines at
40 lines per page correspond to order n ≥104
replacement requires a separate M-v1.1
κ0
2
inherent lower bound on non-recomputable
dependence per reviewer
replacement requires a separate M-v1.1
κ1
0
M-v1.0 does not register interpersonal
dependence items growing logarithmically with
the number of reviewers
a nonzero value requires a separate
M-v1.1
κ
κ0 +
κ1 log2 n = 2
frozen lower bound of M3
recomputed directly from κ0, κ1
λ
1
registered per-capita apportionment of fixed
process coordination overhead
replacement requires a separate M-v1.1
q
0.01
registered upper bound on the miss probability of
a single reviewer for a single page, used only for
the redundancy remark in 6.4, not entering the
main derivation of Theorem 2
replacement requires a separate M-v1.1
c1
2
c1 = κ
recomputed directly from κ
c2
3
c2 = κ + λ
recomputed directly from κ, λ
The observable criteria and parameter values of model M-v1.0 have been frozen above
and in Table 3, with the same versioning rule as above. A third-party recomputation
must first lock the table of this section and then substitute into the theorem of Section
6.3; backfilling parameters after results have appeared is forbidden.
6.3
Theorem 2: forking (cardinality form)
Theorem 6.1 (Forking, cardinality form). Within model M-v1.0, the trust demand on
the machine side is ∥S∥= 5, independent of L; the trust demand D(L) on the review side
satisfies
c1 · L/ℓ≤D(L) ≤c2 · L/ℓ,
where c1 = κ, c2 = κ + λ. The lower bound of the ratio D(L)/∥S∥of the two sides
grows without bound with L: for any constant B there exists L0 such that D(L)/∥S∥> B
whenever L > L0.
Proof. (Lower-bound direction). A text of L pages must be covered by reading. By M1,
the number of reviewers n ≥L/ℓ. By M3, each reviewer introduces at least κ items of
dependence that cannot be recomputed byte by byte. By rule R, all these items enter
the trust surface. By the criterion of M2, the dependence items of different reviewers
cannot be compressed through a shared verification channel: there is no common hash
root that allows the dependences of the parties to be covered by a single comparison.
Hence D(L) ≥κ · n ≥κ · L/ℓ= c1 · L/ℓ. Note here that the lower bound does not depend
on the specific value of n, only on n ≥L/ℓ. Even if the actual number of reviewers far
exceeds L/ℓ(as when multi-level review is introduced), the lower bound still holds and
may be tighter.
(Upper-bound direction). By M5, take n = L/ℓ(the minimum feasible number of
reviewers). Each reviewer introduces κ individual dependence items, and after apportion-
ment of the fixed process overhead each person adds at most λ coordination dependence
items. Hence D(L) ≤(κ+λ)·n = c2 ·L/ℓ. The upper bound here depends on the linearity
assumption of M5; Section 6.5 states the corrected form after this assumption is relaxed.
25

(Ratio direction). On the machine side ∥S∥= 5 (by Theorem 1 of Section 5). On the
review side the lower bound c1 · L/ℓgrows linearly with L and c1 = κ ≥1 > 0. Hence
D(L)/∥S∥≥c1 · L/(5ℓ), and this lower bound is unbounded in L. Taking L0 = 5ℓB/c1
makes the ratio exceed B whenever L > L0.
Remark 6.2 (In-model nature of Theorem 2). Theorem 2 is not an empirical assertion
about real academic communities. Its entire force comes from the five premises of M-v1.0.
If communities generally adopt reproducible builds and cross-replay, the premise of M2 is
judged by the observable criterion not to hold, the model degenerates, and the forking
shrinks. But the forking does not disappear, because the statement-encoding item (the
fourth item of S in Section 5) still depends on human semantic judgement; although its
scale is independent of L, it does not vanish. The correct reading of Theorem 2 is therefore:
the magnitude of the forking depends on the prevalence of verification infrastructure; the
existence of the forking depends on the sociality of statement encoding. The former is a
parameter-sensitive item of the model; the latter is a structural residue that the model
cannot dissolve.
Preserved meaning: within the explicit model, the trust demand on the review side
grows linearly with text length while the machine side is constant, so the ratio is unbounded.
/ Liable to be misread as: the trust demand of real academic communities has been proved
to grow at that rate.
Remark 6.3 (Dimensional problem of the cardinality ratio). The ratio D(L)/∥S∥of
Theorem 2 is dimensionally inconsistent in cardinality form: the numerator is a count
of dependence items on the review side, the denominator a count of components on the
machine side. The weighted framework of Section 4 provides a dimensionally consistent
correction: the machine side has weighted constant Wmachine = P w(c), the review side has
weighted interval [wreview · c1 · L/ℓ, wreview · c2 · L/ℓ], and the ratio is measured in the weight
units registered by W-v1.0. The weighted ratio and the cardinality ratio agree in growth
rate (both linear on the review side and constant on the machine side), but the weighted
form removes the surface problem that “items” and “components” are incommensurable.
It must be stressed that dimensional consistency is formal; the justification for assigning
wreview and the machine-side weights comes from different failure logics, and the substantive
interpretation of the weighted ratio remains subject to the restriction of Remark 4.4 of
Section 4.
Preserved meaning: the cardinality ratio is valid in the direction of growth; the
weighted form corrects the dimension. / Liable to be misread as: the weighted ratio gives
an objective comparison in the sense of reliability.
6.4
Miss probability and the limited role of redundancy
Model M-v1.0 also contains the parameter q: an upper bound on the miss probability of a
single reviewer for a single page. The probability that n reviewers jointly miss a particular
error is at most qn (under the independent-miss assumption), and this probability decreases
exponentially in n. This fact is often invoked to argue that “increasing the number of
reviewers improves reliability”. This chapter gives a limiting qualification.
Proposition 6.4 (Trust cost of redundant review). Within M-v1.0, the cost of reducing
the miss probability from q to qn is an increase in trust demand from c1 · L/ℓto at least
n · κ (if the number of reviewers exceeds the minimum feasible value). The decrease in
26

miss probability and the increase in trust demand occur simultaneously and cannot be
separated.
Proof. By M3, each additional reviewer adds at least κ non-recomputable dependence
items. If the number of reviewers is set to n > L/ℓin order to reduce the miss probability
to qn, then D(L) ≥n · κ > (L/ℓ) · κ. The decrease in miss probability (q →qn) and the
increase in the lower bound of trust demand (κ · L/ℓ→n · κ) are two consequences of the
same decision.
Preserved meaning: redundant review lowers the miss probability while enlarging the
trust surface; there is no operation that “lowers misses without increasing trust”. / Liable
to be misread as: increasing the number of reviewers is a pure benefit.
The boundary of this proposition must be made explicit: it does not deny the
effectiveness of redundant review for miss control, but points out that this effectiveness
comes at the cost of an expanding trust surface. Within the framework of the forking
ratio, the growth of trust demand on the review side is not offset by the decrease in miss
probability.
6.5
Model limitations and sensitivity analysis
The conclusion of Theorem 2 is sensitive to several assumptions of M-v1.0. They are
registered item by item below, without attempting to dissolve them within the model,
but making explicit the changed form of the conclusion after each assumption is relaxed.
First, nonlinearity of coordination overhead (relaxation of M5).
If coordination
overhead grows logarithmically in n (economies of scale), the upper bound is corrected to
the form c2 · log(L/ℓ). The growth rate of D(L) is then sublinear, but the lower bound
c1 · L/ℓis unchanged (the lower bound depends only on M1 and M3, not on M5). Hence
the lower bound of the ratio D(L)/∥S∥remains unbounded in L, only the upper bound is
tighter. If coordination overhead grows superlinearly (say ∝(L/ℓ)α, α > 1), the upper
bound is corrected to c2 · (L/ℓ)α, the ratio’s lower bound remains unbounded, and the
growth is faster. In all three cases (linear, logarithmic, superlinear) the core conclusion of
Theorem 2—that the ratio’s lower bound is unbounded in L—holds; what changes is the
functional form of the upper bound, not the existence of the forking. The source of this
robustness is that the lower-bound direction does not pass through M5.
Second, partiality of channel completeness (relaxation of M2). The binary crite-
rion of M2 (a shared reproducible verification channel exists or does not exist) is too
coarse in reality: reviewers may share partial infrastructure without possessing byte-
level recomputation capability. Introducing a channel completeness σ ∈[0, 1] (σ = 0
corresponding to no shared channel, σ = 1 to full sharing), the corrected form is
D(L) ∈[(1 −σ) · c1 · L/ℓ+ σ · c′
1, (1 −σ) · c2 · L/ℓ+ σ · c′
2], where c′
1, c′
2 are constants under
a fully shared channel. M-v1.0 is retained as the special case σ = 0. This chapter does not
develop the specification for assigning σ, only registers it as a revision direction for M-v1.1.
Key limitation: even when σ = 1, the semantic judgement of statement encoding still
cannot be compressed by a shared channel, so c′
1 > 0 and the forking does not disappear.
Third, the constancy assumption on κ (refinement of M3). M3 counts “dependence on
others’ judgements” as part of the constant κ. But the actual scale of this dependence
may vary with the number of reviewers n: each reviewer depends on the judgements of
the other n −1 reviewers, and the non-recomputable part of this dependence may grow
with n rather than being constant. If κ should be parameterised as κ(n) rather than a
27

constant, the lower-bound direction must be corrected to D(L) ≥κ(n) · n. If κ(n) tends
to a positive constant, Theorem 2 is unchanged; if κ(n) grows with n (even slowly), the
lower bound is stronger. The conservatism of M-v1.0 in taking κ constant lies in this:
it gives a possibly low estimate of the lower bound, not a high one. This conservative
direction does not affect the existence of the forking conclusion.
Fourth, the statement-encoding item in the machine-side S is shared with the review
side. Theorem 2 compares the trust demands of the two sides as independent quantities,
but the machine-side S contains the statement-encoding item, and the review-side D(L)
also contains dependence on semantic judgement. The two sides share this item, and
a strict comparison should deduct the shared part. The conclusion after deduction is
nevertheless unchanged: after deducting statement encoding the machine side is four
constant items, while after deducting the individual dependence on semantic judgement
the review side still retains the part of κ consisting of other dependence items (on process,
on consensus) that grows with L/ℓ. The root of the forking is not the shared item but
the interpersonal coordination dependence unique to the review side. This clarification
does not change the numerical form of Theorem 2, but clarifies the logical location of the
forking.
Preserved meaning: the conclusion of Theorem 2 is robust to relaxations of the
coordination-overhead form, channel completeness and the parameterisation of κ; the
existence of the forking does not depend on the model’s strongest assumptions. / Liable
to be misread as: all parameters of the model have been empirically validated, and the
consequences of relaxation have been fully quantified.
6.6
Certainty of the conclusion and statement of risk
Parts that certainly hold: under the five premises and parameter values of M-v1.0, the
proof chain of Theorem 2 is complete. The lower-bound direction depends only on M1
(n ≥L/ℓ) and M3 (κ ≥1), not on M5, and is therefore robust to the linearity assumption
for coordination overhead. Proposition 6.1 is a direct corollary of M3. The qualifying
remarks of Remarks 6.1 and 6.2 are logically rigorous.
Parts awaiting verification or with potential defects: the applicability of the binary
criterion of M2 to real review processes has not been empirically tested; the linearity
assumption of M5 may deviate significantly in large-scale review scenarios; the specific
value of κ lacks publicly reconcilable engineering data, its registration reason being a
structural argument rather than an empirical measurement. These defects do not affect
the in-model validity of Theorem 2, but they limit the reliability of reading it as an
empirical prediction. The position of this chapter is: the value of in-model conclusions
lies in making “whether the forking exists and at what rate” a recomputable question, not
in giving a quantitative prediction of the real world.
Interfaces with subsequent chapters: the machine-side input of Theorem 2 comes
from Theorem 1 of Section 5; the dimensional correction of the weighted form comes
from Theorem 4.2 of Section 4; the formulation of the review-side residual item in the
anatomy of the event of Section 8 presupposes the decomposition of D(L) in this chapter;
the boundary statement of Section 9 must include the clause “Theorem 2 is an in-model
conclusion”.
Summary of statement labels in this chapter: Theorem 2 [PROVED] (within M-v1.0);
Remark 6.1 [PROVED] (in-model nature statement); Remark 6.2 [PROVED] (dimensional
correction citing Section 4); Proposition 6.1 [PROVED]; the four sensitivity analyses of 6.5
28

[PROVED] (statements of the change in conclusion after relaxation of model assumptions,
containing no independent numerical assertion). This chapter contains no [MEASURED]
or [PROGRAMMATIC] statements.
7
Multiple Kernels and Independence
7.1
Argumentative framework and location of the problem
The collapse proposition of Section 5 lists the verification kernel as one of the five
components of the trust surface. The kernel item is special in that it is the only one of
the five components that can in principle be partially contracted through a redundant
architecture.
The trust in the other four items—hash function, hardware firmware,
statement encoding, and axiom set—cannot be reduced by “adding more of the same kind”:
hashing more times does not make the collision-resistance assumption more credible,
and the semantic judgement of the statement encoding does not acquire a machine-
recomputable criterion through repeated human confirmation. The kernel is different: if
there exist multiple independently implemented kernels, and the probability that they
simultaneously accept an erroneous proof is lower than the defect probability of any
single kernel, then “trusting some one kernel” can be replaced by “trusting that the defect
correlation among these kernels is no higher than some registered value”.
The mathematical form of this replacement is the product bound: if the defect events
of N kernels are mutually independent, the probability of simultaneously accepting an
erroneous proof is the product of the individual kernel defect probabilities. The validity of
the product bound depends entirely on the word “independent”. Yet independence is often
invoked verbally in engineering practice and academic discussion and rarely furnished
with an operational criterion. If two kernels share a specification document, share a code
pedigree, or are maintained by the same team, their defect patterns may be homologous,
and the product bound degenerates to the union bound. The task of this chapter is not
to claim that multi-kernel redundancy necessarily improves reliability, but to convert
“independence” from an attitude word into a judgement that can be registered, checked,
and disputed, and to give a one-parameter interpolation framework running from the
product bound to the union bound.
The applicable boundary must be made explicit before the derivation. First, the object
of contraction treated in this chapter is only the kernel item of the trust surface. The four
items—hash, hardware, statement encoding, and axioms—do not change their trust status
on account of a multi-kernel architecture. Second, the probability assignments pi in this
chapter are subjective degrees of belief, not frequencies; their assignment is registered in
the ledger and is not adjudicated by this chapter. Third, under the weighted framework the
pi should be understood as weighted probabilities (the product of the failure-consequence
weight and the failure probability), for which Theorem 4.3 of Section 4 has already given
a directional statement; the interpolation derivation of this chapter proceeds in the bare-
probability form, and the complete treatment of the weighted correction is limited by the
incompleteness of Remark 4.5 of Section 4, a boundary that downstream citations must
observe.
29

7.2
Operational criteria for independence
Definition 7.1 (Three criteria). For any two verification kernels i and j, register the
following three criteria:
(a) Specification document sharing: whether i and j are implemented against the same
type-theoretic specification document. If both claim to implement “the Lean kernel
type theory” and have not made different rulings on the ambiguous points of the
specification, they are judged as sharing.
(b) Code pedigree sharing: whether i and j have a common ancestral code base, or
are derived from the same code-generation source. The distinction between a port
and a reimplementation must be registered case by case under this criterion: if a
kernel rewritten in Rust follows the algorithmic structure of the original kernel line
by line, its code pedigree is registered as “partially shared”; if its design document
is independent of the original implementation and its algorithmic decisions are
traceable to the specification rather than to the original code, it is registered as “not
shared”.
(c) Maintenance team sharing: whether i and j are maintained by the same team or by
teams with a direct subordinate relationship.
The values of the three criteria are all binary: shared or not shared. The checking materials
(specification document versions, code lineage records, team composition statements) are
all objects that can be publicly compared, and any third party can perform the same check.
The binarity of the criteria is a simplification: intermediate states of “partial sharing” may
exist in reality, and the treatment adopted in this chapter is to assign intermediate states
to the “shared” side, i.e. to adopt conservative registration. This conservative direction is
consistent with the degeneration rule of §7.5.
Definition 7.2 (Independence grade). If none of the three criteria is shared, the pair
is registered as strongly independent; if at least one is shared, it is registered as weakly
independent together with the shared items; if all three are shared, it is registered as
non-independent.
It must be noted: strong independence is not equivalent to “the defect events being
independent in the probabilistic sense”. The three criteria check observable homology
at the implementation level; two kernels independently implemented by different teams
from the same specification may still make the same kind of error at the same ambiguous
point of the specification. Strong independence is a necessary but not sufficient condition
for probabilistic independence. The assignment of the interpolation parameter ρ in this
chapter takes the three criteria as input, but ρ itself is a registered judgement about
“defect correlation”, not a mechanical sum of the three criteria. This distinction is the
core of the framework of this chapter: the criteria are checkable facts, ρ is a disputable
judgement, and the two belong to different registration levels.
7.3
Strict interpolation derivation
Let there be N kernels, and let the probability that the i-th kernel has an undetected
defect be pi ∈(0, 1). pi is a subjective degree of belief, whose assignment is registered in
the assumption line of the ledger. Let the correlation parameter be ρ ∈[0, 1].
30

Model assumption: the defect event Ei of each kernel can be decomposed as the
union of two parts: a shared part Eshared
i
and an independent part Eind
i
. The shared
part corresponds to defect patterns caused by specification ambiguity, common design
constraints, or common external dependencies, under which all kernels are exposed
simultaneously once the shared failure occurs; the independent part corresponds to defects
specific to the implementation level of each kernel. The decomposition satisfies
P(Ei) = pi,
P(Eshared
i
) = ρpi,
P(Eind
i
) = (1 −ρ)pi.
Here ρ is interpreted as “the proportion of the defect probability of kernel i attributable
to shared sources”. This decomposition is a modelling choice, not a theorem of probability
theory: the union of Eshared
i
and Eind
i
is Ei, but the two are not necessarily disjoint, and
the above probability assignments are strictly self-consistent only under the disjointness
assumption. This chapter adopts the disjointness assumption as a registered model
premise; its relaxation must be established in a separate version.
Theorem 7.3 (Interpolation bound, strict form). [Premise registration: for each i, Eshared
i
and Eind
i
are disjoint (see the modelling assumption of §7.3); this disjointness condition
is a registered model component and may not be discarded unconditionally; its relaxation
must be established in a separate version.] Under the above decomposition and disjointness
assumption, conditional on the belief assignments pi and the correlation registration ρ, the
probability that all kernels simultaneously accept an erroneous proof is upper-bounded by
P
 N
\
i=1
Ei

≤min
i (ρpi) +
N
Y
i=1
(1 −ρ)pi.
Proof. T Ei = T(Eshared
i
∪Eind
i
). By the distributive law, this intersection is contained in
(T Eshared
i
) ∪(T Eind
i
). Hence
P
\
Ei

≤P
\
Eshared
i

+ P
\
Eind
i

.
For the shared part: if it is assumed that once a shared failure occurs all kernels are
exposed simultaneously (i.e. the Eshared
i
are perfectly correlated), then P(T Eshared
i
) =
mini P(Eshared
i
) = mini(ρpi). This equality is the operational definition of “perfect correla-
tion”: the probability of simultaneous failure of the shared parts equals the shared-failure
probability of the weakest kernel, because under the perfect-correlation assumption the
shared failure of the weakest kernel already implies the shared failure of the remaining
kernels.
For the independent part: if the Eind
i
are assumed mutually independent (given that
the shared part does not occur), then
P
\
Eind
i

≤
Y
i
P(Eind
i
) =
Y
i
(1 −ρ)pi.
Adding the two terms yields the upper bound.
Remark 7.4 (Endpoint degeneration and intermediate form). Write m = mini pi, P = Q
i pi,
and the right-hand side of Theorem 7.3 as
B(ρ) = ρm + P(1 −ρ)N.
31

When ρ = 0, B(0) = P = Q
i pi, i.e. the standard product bound.
When ρ = 1,
B(1) = m = mini pi, i.e. the union bound. Endpoint degeneration holds.
The intermediate form must not be asserted to be monotone. Counterexample: for
N = 2 and p1 = p2 = 0.9,
B(0) = 0.81,
B(0.5) = 0.5 · 0.9 + 0.92 · 0.52 = 0.6525,
B(1) = 0.9.
Thus the upper bound decreases as ρ goes from 0 to 0.5 and increases as ρ goes from 0.5
to 1. More generally,
B′(ρ) = m −NP(1 −ρ)N−1,
B′′(ρ) = N(N −1)P(1 −ρ)N−2 ≥0,
so B(ρ) is a convex function. If m ≥NP, then B′(ρ) ≥0 and the upper bound is
nondecreasing in ρ; if m < NP, there exists an interior minimum
ρ∗= 1 −
 m
NP
1/(N−1)
,
and the upper bound first decreases and then increases. Therefore comparison across ρ
must proceed by pointwise computation; it is forbidden to directly assert that the upper
bound monotonically worsens on the grounds that “ρ increases”, and equally forbidden to
directly assert that it monotonically improves on the grounds that “ρ decreases”.
Preserved meaning: under the shared–independent decomposition and the perfect-
correlation/perfect-independence assumptions, the upper bound on the simultaneous
failure probability is given by the sum of the infimum of the shared term and the product
of the independent terms; ρ = 0 and ρ = 1 degenerate respectively to the product bound
and the union bound, and the intermediate form has no general monotonicity. / Liable
to be misread as: the upper bound is monotone in ρ; or the upper bound is tight. It is
a valid upper bound only under the decomposition assumptions, and is not necessarily
attainable.
Remark 7.5 (Weighted correction of the ρ assignment). The weak-independence registration
of Definition 7.2 does not distinguish the relative severity of the three criteria. Shared
code pedigree may contribute more to defect correlation than shared maintenance team
(the latter can be partially mitigated by process isolation). If criterion weights α, β, γ > 0
are introduced, ρ may be assigned as ρ = (α · Ispec + β · Ipedigree + γ · Iteam)/(α + β + γ),
where the I are indicator functions. The default weights α = β = γ = 1 degenerate to
the equal-weight sum. The weighted correction itself does not change the structure of
Theorem 7.3, only the value of ρ; the registration specification of the weights is isomorphic
to the registration requirements of W-v1.0 and must be accompanied by reasons for the
assignment. This chapter does not develop the weight assignment and registers it only as
a revision direction of M-v1.1.
Preserved meaning: the assignment of ρ can be refined from an equal-weight sum to a
weighted sum without changing the structure of the theorem. / Liable to be misread as:
a weighted ρ makes the correlation judgement “objective”; it only transfers the dispute
from the summing of criteria to the assignment of weights.
7.4
Trust location of multi-kernel contraction
Theorem 7.3 gives a mathematical upper bound, but its trust-theoretic meaning must
be stated precisely. What multi-kernel replay contracts is the manner of trusting the
32

non-recomputable part of the kernel item of the trust surface (the correctness of the
kernel design): from “trusting that some one kernel’s design is correct” to “trusting that
the defect correlation among the N kernels is no higher than the registered value ρ, and
trusting the correlation registration itself”.
The latter “trust” is irreducible. The assignment of ρ is a registered judgement and,
under rule R, is not bit-for-bit recomputable, so it enters the trust surface. This is
consistent with the definition of Section 3: trust does not disappear; its location moves
from “the kernel component” to “the correlation judgement”. The multi-kernel architecture
does not remove the kernel item from the trust surface, but replaces the trust content of
the kernel item with a finer set of assumptions: a belief assignment for each kernel defect
probability, the check results for the three criteria, and the registered judgement of ρ.
The benefits and costs of this replacement must be registered together. Benefits: when
ρ is small and the pi are small, the upper bound on the simultaneous failure probability is
lower than the single-kernel pi. Costs: (a) the maintenance cost of N kernels and the cost
of verifying specification consistency; (b) the assignment of ρ introduces a new disputable
item; (c) if ρ is underestimated (registered as strongly independent while unregistered
shared sources actually exist), the upper bound loses its guarantee. Cost (c) is an inherent
risk of the framework of this chapter, and its mitigation can depend only on the rigour
of the criterion checks and the disputability of the registration, not on mathematical
derivation.
Remark 7.6 (Diminishing marginal returns of multiple kernels). The upper bound of
Theorem 7.3 does not necessarily improve monotonically as N increases. If the added
kernel has a high pN or a large ρ with the existing kernels, the product term may rise
rather than fall, and the min term may be determined by the new kernel and deteriorate.
The reliability argument for a multi-kernel architecture must be registered kernel by kernel;
one may not infer a decrease of the upper bound merely from an increase in N. This
conclusion is consistent with the general principle of reliability analysis of redundant
systems: the benefit of redundancy depends on the independence and reliability of the
added units, not on the number of redundant units itself.
Preserved meaning: multi-kernel contraction moves the trust location from the kernel
component to the correlation judgement, and the benefit depends on the quality of the
kernel-by-kernel registration. / Liable to be misread as: increasing the number of kernels
necessarily improves reliability.
7.5
Degeneration rule and unregistered cases
Registration rule 7.1 (degeneration rule). Wherever the multi-kernel product bound
or interpolation bound is cited, the check results of the three criteria and the registered
value of ρ must be given simultaneously. If the three criteria have not been checked, or ρ
has not been registered, only the union bound with ρ = 1 may be used. The union bound
does not depend on the independence assumption; its cost is that the upper bound may
be far looser than the actual one.
This rule is not a conservative posture but a necessary constraint. Treating the
product bound as an unconditional conclusion would turn “multi-kernel raises reliability
exponentially” into an unfounded quantitative claim. The mathematical validity of the
product bound presupposes independence; when the premise is unchecked, there is no
defensible middle ground between the product bound and the union bound.
33

Remark 7.7 (Weak empirical basis of independence). The checkability of the three criteria
does not imply the empirical reliability of the independence judgement. Two kernels
implemented by different teams, in different languages, with different specification rulings
(none of the three criteria shared) may still fail simultaneously on the same class of proofs
because of the same mathematical intuition or the same blind spot of the same test
suite. Instances of kernel-level defects exist in the history of formal verification: the goal
of independent kernel projects for Lean (such as lean4lean and con-leche) is precisely
to detect such defects through reimplementation, but reimplementation itself does not
guarantee coverage of all failure modes of the original implementation. The position
of this chapter is: the independence criteria give the discussion of defect correlation a
recomputable registration form, but the sufficiency of the criteria is an open empirical
question and lies outside the scope of the proof of this chapter.
Preserved meaning: the three criteria are necessary but not sufficient conditions for
independence, and their empirical reliability is unproved. / Liable to be misread as: none
of the three criteria shared guarantees probabilistic independence.
7.6
Determinacy of the conclusions and statement of risk
Parts that hold with certainty: the derivation of Theorem 7.3 is rigorous under the
shared–independent decomposition and the disjointness assumption. The degeneration
behaviour at ρ = 0 and ρ = 1 is correct. The conservatism of Registration rule 7.1 is
logically necessary. The weighted correction of Remark 7.5 does not change the structure
of the theorem.
Parts pending verification or harbouring potential defects: the shared–independent
decomposition is a modelling choice whose correspondence to reality is untested; the
assignment of ρ lacks a publicly reconcilable empirical benchmark; the sufficiency of
the three criteria is an open problem. The interpolation bound in weighted-probability
form (Theorem 4.3 of Section 4) lacks a truncation treatment when wi · pi > 1, and the
bare-probability derivation of this chapter cannot be transplanted directly to the weighted
case. These defects do not affect the validity of this chapter as a “registrable framework”,
but they limit its reliability when read as a quantitative guarantee of reliability.
Interfaces with subsequent chapters: the kernel-item contraction of this chapter is the
theoretical basis of the “kernel replay” checkpoint in the anatomy of the event of Section 8;
the registration of ρ and the degeneration rule are the source of “the interpolation bound
depends on the correlation registration” in the boundary statement of Section 9; the
incompleteness remark on Theorem 4.3 of Section 4 is reconfirmed in §7.1 of this chapter,
and the two statements are consistent.
Summary of statement labels in this chapter: Definitions 7.1 and 7.2 [PROVED]
(operational definitions involving no empirical assertion); Theorem 7.1 [PROVED] (under
the decomposition and disjointness assumptions); Remark 7.1 [PROVED] (the degeneration
behaviour follows directly from the formula); Remark 7.2 [PROVED] (structural statement
of the weighted correction); Remark 7.3 [PROVED] (diminishing marginal returns is
a direct corollary of Theorem 7.1); Registration rule 7.1 [PROVED] (an applicability
rule of the framework, not a mathematical assertion); Remark 7.4 [PROGRAMMATIC]
(empirical reliability is an open problem and must not be cited by downstream arguments
as a proved conclusion). This chapter contains no [MEASURED] statements.
34

8
Anatomy of the Event
8.1
Anatomical framework and method
This chapter applies the framework established in Chapters 3 to 7 to a concrete formal
verification event, in order to test the framework’s explanatory power and to expose its
boundaries. The object of the anatomy is the community verification process of a large-
scale formal proof library: the library has roughly seventeen million lines and more than
one hundred seventy thousand files, and statement comparison, independent compilation,
kernel replay, and axiom scan were carried out according to several criteria published in
advance. This chapter does not evaluate whether the mathematical proposition itself is
true, nor does it evaluate the mathematical value of the library. This chapter does one
thing only: according to the rules R of Section 3, the weighted framework of Section 4,
and the W-v1.1 initial weights separately registered in Appendix H, it enumerates, gate
by gate, the contraction and residue of the trust surface, and registers the criterion and
the uncertainty of each step.
All derivations and numerical outputs in this chapter obey the statement labels and
version interlocking rules of Section 1.4 of Chapter 1; the weighted numerical outputs
obtained from the anatomy are bound to the W-v1.1 ledger version, and when the ledger
version drifts, only the structural analysis [PROVED] part may be retained, while the
concrete numerical results cannot be reused directly.
The methodology of the anatomy must be declared first. First, the gate analysis of this
chapter is a structural analysis, not an empirical audit. The way in which each gate acts
on the trust surface is given by the framework of Chapters 3 to 7, not by an item-by-item
re-examination of concrete logs. The source of the machine-check values (number of
files, number of lines, hash values, checker run results) is registered as “machine check
of this article (self-verification)”; they are evidence, not theorems, and must not be read
as theorem constants. Second, this chapter does not claim that the verification process
in this event perfectly executed the actions described by the framework. There may be
deviations between actual execution and design intent; the analysis of this chapter targets
the design function of the gates, and deviations are registered as residual uncertainty.
Third, the conclusions of this chapter are in weighted form: residual terms are expressed
by the weighted residual weight Wresidual; numerical values are given when the W-v1.1
initial registered values are adopted, and the symbolic form is retained when only the
W-v1.0 structural definition is adopted.
8.2
Statement comparison gate
The function of statement comparison is to compare the formal statement with the
natural-language proposition item by item and to publish the correspondence. According
to the decomposition of the statement encoding item in Section 3, this gate acts on
two sub-components: the syntactic object of the comparison list and the one-to-one
correspondence (bit-for-bit recomputable, removed from the trust surface), and the
semantic correspondence judgment that “this item is that proposition” (non-recomputable,
retained within the trust surface).
Contraction effect: statement comparison transforms the statement encoding item
from an “implicit semantic assumption” into an “auditable list plus one residual judgment”.
The list part is removed from the trust surface by rule R: a third party can check item by
item whether the syntactic object of the formal statement agrees with its natural-language
35

item annotation in the list. The semantic judgment part remains within the trust surface:
the list annotation “formal statement S corresponds to natural-language proposition P”
does not itself prove that the semantic content of S is P; this judgment is still made by
the community of domain experts.
Nature of the residue: the residual weight is wencoding_residual. According to the W-v1.1
initial registration in Appendix H, wencoding_residual = 0.25; this value is a ledger registered
value, not a theorem constant. The social character of this residue must be stated precisely:
the list has been verified by the expert community, but the semantic correspondence
judgment cannot be performed by a machine. This residue is not a temporary defect “not
yet solved by technology”, but a structural feature of the statement encoding item: a
formal system operates only on symbols, and the referential relation between symbols and
natural-language propositions is not decidable within the formal system.
Risk registration: the actual effectiveness of the statement comparison gate depends on
the completeness and independence of the list. If the list is compiled by the author team
of the formalisation library without review independent of the authors, then the list itself
may carry the same blind spots as the formal statement. This chapter makes no empirical
judgment on this, and only registers the existence of this risk: the composition of the
list’s verifiers is an input to the assignment of the residual weight, and the registration
reasons for both W-v1.0 and W-v1.1 must include a statement on this.
8.3
Independent compilation gate
The function of independent compilation is to recompute bytes from public source code in
a clean environment and to verify the consistency of the source-tree hash, the dependency
hash, and the root hash. According to premise A of Theorem 1 in Section 5, a bit-for-bit
reproducible build is a necessary condition for the collapse proposition to hold, not an
optional engineering convenience. The independent compilation gate is precisely the
operational execution of this premise.
Contraction effect: what independent compilation contracts is the implicit assumption
“the build process is trustworthy”. Without independent compilation, the verifier must
believe that “the published source code is the source code actually compiled” and that “the
compilation toolchain did not inject undeclared content during compilation”. Independent
compilation removes these two trusts from the trust surface: any third party can recompute
in a clean environment and compare bit by bit. This removal is a direct application of
Lemma 1 (hash transitivity) in Section 5, at the cost of a hash comparison of tree-height
magnitude, and it generates no new trust item.
Opportunity cost: if the independent compilation gate were removed, then by the
census of rule R the trust surface would gain one item, “the build process is trustworthy”.
The weight of this added item is initially registered in Appendix H as wbuild = 0.80, and
its assignment reason must cover the globality and irrecoverability of build-process failure.
This prediction can be independently recomputed by a third party according to R and
the weight ledger; its nature is ex-ante registration, not ex-post narrative. Note that the
assignment of wbuild and the assignment of the weights of the other components share the
same registration norm, and its contestability is not reduced by the engineering maturity
of independent compilation.
Residue: independent compilation does not eliminate the trust item of hardware and
toolchain bootstrapping. Recompute in a clean environment must still be executed on
some hardware and some compiler, and the non-recomputable part of this execution layer
36

(the third item of S in Section 3) is not removed from the trust surface by independent
compilation. Independent compilation makes the correspondence “source code to bytes”
recomputable, but does not make the correspondence “bytes to execution result” recom-
putable. This is the direct manifestation of the stopping mechanism at the physical layer
discussed in Section 5.
8.4
Kernel replay gate
The function of kernel replay is to replay proof items with an independent kernel. According
to the framework of Section 7, what this gate contracts is the non-recomputable part of
the kernel item (the correctness of the kernel design), and the contraction mode depends
on the registration of the independence of multiple kernels.
The adopted path of this event is registered according to Appendix D.2 as: Lean main-
kernel replay, plus cross-comparison of independently compiled artefacts. This registration
does not constitute that this event has named and adopted a second independent kernel;
therefore, by the census of rule R, the kernel item of this event is initially treated as a
complete item, and is not automatically rewritten into a multi-kernel interpolation form.
Independent checkers in the public ecosystem that are available for subsequent regis-
tration and criterion checking include nanoda (Rust implementation), lean4lean (Lean
implementation, partly formally verified), con-leche (Lean implementation, accompanied
by a machine-checked set-theoretic model proof), and others. The above list is a list of
“available for registration in the public ecosystem”, not a list of “already adopted by this
event”; if the ledger subsequently registers the actual adopted path, the three criteria of
Definition 7.1 in Section 7 must again be checked pair by pair, and ρ must be registered
separately.
A formal check against the three criteria yields the following conservative registration
form: nanoda shares the Lean core type-theory specification with the official kernel, and
is registered as weakly independent; lean4lean shares the specification with the official
kernel and has a porting lineage, and is registered as weakly independent; con-leche shares
the specification with the official kernel but has an independent implementation path, and
the maintenance-team relationship must be registered case by case according to public
materials, and may not be upgraded to strongly independent before registration. The
above criteria determine only the checkable fact of “shared / not shared”, and do not
directly give ρ; the assignment of ρ must still be registered separately.
Residue and risk: the warning in Section 7 about the weakness of the empirical basis
of independence applies here: the non-sharing of all three criteria does not guarantee
probabilistic independence. Two kernels independently implemented by different teams
from the same specification may still commit the same kind of error because of the
same ambiguity in the specification. The verification theorem of con-leche itself carries a
condition: what it proves is that “the derivation environment accepted in its verification
mode has a set-theoretic model”; this theorem depends on an explicitly declared set-
theoretic interface, and the “trust mode” outside the verification mode is not covered by
the theorem. This conditional restriction must be noted in the registration reason for ρ,
and must not be simplified into “con-leche has been proved correct”.
37

8.5
Axiom scan gate
The function of the axiom scan is to enumerate all cited axioms and to confirm that
none contains assumptions beyond the declared scope. According to the decomposition of
Section 3, the axiom set item can be split into “the enumeration of axioms” (recomputable,
removed from the trust surface) and “the acceptance of axioms” (a conventional judgment,
retained within the trust surface).
Contraction effect: the axiom scan transforms the axiom set from a “background
accepted by default” into a “finite list that can be enumerated”. The enumeration part is
removed from the trust surface by rule R: a third party can check whether the scan output
completely lists all cited axioms. The acceptance part remains within the trust surface:
whether the listed axioms fall within the conventional scope accepted by the community
is a judgment outside verification.
Residue: the residue is the conventional judgment of “axiom acceptance”. In typical
formalisation practice this judgment usually does not constitute a dispute (if the axiom
set is limited to the standard axioms of classical logic), but the possibility of dispute does
not therefore disappear. If a formalisation library introduces axioms beyond the usual
conventional scope (for example a strong infinity axiom or an undeclared choice principle),
the axiom scan will list it, but the judgment of “whether this axiom is acceptable” is still
made by the community. This chapter does not claim that such a dispute exists in this
event; it claims only that the design function of this gate is to make disputes localisable,
not to eliminate them.
8.6
Aggregation of the weighted residue and interpretive
limitations
After the four gates, the residual terms of the trust surface are aggregated according to
the weighted framework of Section 4 as:
Wresidual = whash + whardware + wencoding_residual.
According to the W-v1.1 initial registration in Appendix H (see Table H.1 of Appendix H
for details; that table gives ledger registered values, not derivation results, and the values
change when the ledger version is changed),
whash = 1.00,
whardware = 0.90,
wencoding_residual = 0.25,
hence
Wresidual = 2.15.
If the independent compilation gate were removed counterfactually, then wbuild = 0.80
would be added according to the same register, giving 2.95. These values are ledger
registered values, comparable only within the registration unit of W-v1.1; they are not
theorem constants, nor are they the probability or total amount of risk.
Three interpretive limitations must be emphasised.
First, Wresidual is a weighted
sum, not a cardinality statement that “the three items have equal weight”. The three
items differ radically in the consequences of failure: hash failure is globally irrecoverable,
hardware failure is globally irrecoverable, and statement encoding failure is local and partly
recoverable. The linear structure of the weighted sum cannot express the multiplicative
effect of global failure (this limitation is already registered in Section 4.5). The numerical
38

meaning of Wresidual is limited to comparability within the registration unit of the weight
ledger, and must not be read as “the total amount of residual risk”. Second, among the
four gates, independent compilation contracts in a different way from kernel replay and
axiom scan. What independent compilation removes is the implicit assumption “the build
process is trustworthy”; what kernel replay and axiom scan remove is the recomputable
sub-component of the corresponding item. What statement comparison removes is the
list part. The contraction logic of the four cannot substitute for one another, and the
weight assignment reasons of their residual terms cannot be interchanged either. Third,
the statement encoding residue has a scale-amplification mechanism in giant libraries:
definitions and results can be reused by subsequent work as a foundation without semantic
review, the library can continue to compile and produce the target formal theorems, while
the user’s ability to track “which mathematical claims can be responsibly relied upon”
declines accordingly. This mechanism is the amplification of the statement encoding
residue under scale effects; this chapter registers it as a factor that must be considered
in the assignment reason of wencoding_residual, but does not claim that it has actually been
observed in the event.
8.7
Boundaries of the anatomy and risk statement
The parts of the anatomy of this chapter that are established with certainty: the way in
which the four gates act on the trust surface is given by the framework of Chapters 3 to 7,
and their logical relations are determinate. Statement comparison removes the list and
retains the semantic judgment; independent compilation removes the trust in the build
process; kernel replay replaces kernel trust with a correlation registration; axiom scan
transforms axiom acceptance into an enumerable list judgment. These contraction effects
do not depend on empirical checking of the concrete execution details of the event.
The parts that remain to be verified or that harbour potential defects: whether
the actual execution of the gates strictly conforms to the design intent is not audited
in this chapter. The completeness of the list, the rigour of the criterion checking of
independent checkers, and the coverage of the axiom scan are all empirical questions
requiring external checking. The warning of Chapter 7 about the weakness of the empirical
basis of independence applies throughout this chapter: the sufficiency of the three criteria
is unproved, and the empirical basis of the ρ assignment is weak. This chapter does not
disguise these empirical questions as solved derivations.
Interfaces with subsequent chapters: the composition of Wresidual is the direct source of
“the residue involves three classes of components” in the boundary statement of Chapter
9; the social analysis of the statement encoding residue in Section 8.2 of this chapter is
the instance correspondence of “forking does not disappear” in Note 6.1 of Chapter 6; the
registration of the con-leche verification condition restriction in Section 8.4 of this chapter
is a concrete application of the degeneration rule of registration rule 7.1 of Chapter 7;
the numerical aggregation of this chapter takes W-v1.1 of Appendix H as its registration
condition.
Summary of statement labels of this chapter: 8.1 methodological declaration [PROVED]
(an applicability statement for the framework); 8.2 contraction and residue analysis of
statement comparison [PROVED] (derivation within the framework); 8.3 contraction and
opportunity cost of independent compilation [PROVED] (the opportunity-cost prediction
is a derivation within the framework, recomputable by a third party); 8.4 contraction
of kernel replay and the con-leche conditional restriction [PROVED] (the conditional
39

restriction is quoted from public documents, with source category external ledger); 8.5
contraction and residue of the axiom scan [PROVED]; 8.6 Wresidual aggregation and
the three limitations [PROVED] (the limitation statements are derivations within the
framework); 8.7 boundary statement [PROVED]. This chapter contains no [MEASURED]
statements; machine-check values are cited only as evidence and are not written into the
statement of any theorem or proposition.
9
Conclusions and Boundaries
9.1
Structural restatement of the conclusions
The work of this paper can be reduced to conclusions at three levels, each with a different
scope of validity, which must be stated separately.
Level one: the definitional level. The trust surface TR(π) is defined as a minimal closed
set under the frozen rule R-v1.0: the failure of a member destroys the judgment that
“π has been verified”, and its correctness is not covered by the verification process itself.
The operability of this definition comes from the external recomputability of the rule:
any third party holding R-v1.0 can independently carry out the census. The work at the
definitional level produces no empirical assertion; its value lies in converting “trust” from an
attitudinal word into a countable set. Chapter 3 simultaneously completes two necessary
qualifications: the cardinality definition is a simplified form, and the precise treatment
of heterogeneity is borne by the weighted framework; the enumerative completeness of
the five-component set is an assertion within the rule, not a rule-independent assertion;
the trust surface and understanding are two independent measures, and between them
there exists an implicit dependence of the statement encoding item on the existence of a
community.
Level two: the theorem level. On this definition, the paper proves three theorems
with non-trivial structure. Theorem 1 (collapse and tightness, Chapter 5) asserts: under
the bit-for-bit reproducible build and rule R-v1.0, the trust surface is contained in the
five-component set S that is independent of proof size, and this upper bound is tight—by
the separation lemma, each of the five items possesses a failure mode not absorbed by
the correctness of the other four, so no proper subset can consistently serve as the trust
surface. Theorem 2 (forking, Chapter 6) asserts: within the explicit model M-v1.0, the
trust demand on the review side falls within an interval with an explicit constant, and
the lower bound of its ratio to the constant demand on the machine side grows without
bound with text size; the lower-bound direction of this conclusion does not depend on
the model’s coordination-overhead assumption, and is therefore robust with respect to
the linear, logarithmic and superlinear coordination forms. Theorem 3 (interpolation,
Chapter 7) converts the independence of multiple kernels from an attitudinal word into
three checkable criteria, and gives a strict interpolation upper bound from the product
bound to the union bound; the interpolation bound degenerates to the product bound
and the union bound at ρ = 0 and ρ = 1 respectively, but in intermediate forms lacks
general monotonicity, and comparisons across ρ must be computed pointwise.
Level three: the registration level. Table 3 in Section 6.2 places the parameters of
M-v1.0 onto the recomputable registration level; Appendix H separately registers the
normalised initial weights of W-v1.1, giving the weighted comparison and the event residual
a numerical carrier. The registration level does not change the structural conclusions of
the theorem level, only the ruler that can be substituted during recomputation. Chapter
40

8 applies the framework to a concrete formal verification event, counting the contraction
and residual of the trust surface gate by gate. The four gates are not equivalent in
effect: the kernel and axiom items are compressed into enumerable, comparable forms,
the statement encoding is compressed by half, and the hash and hardware firmware
items are not shaken at all. The residual items are aggregated in weighted form as
Wresidual = whash + whardware + wencoding_residual; under the initial registration of W-v1.1 its
value is 2.15. The three items differ radically in the consequences of failure, and the linear
structure of the weighted sum cannot express the multiplicative effect of global failure;
this limitation is registered in Chapter 4.
Closing of version interlocking. Among the internal components of this framework
there exist version interlocking relations, which must be explained here together: structural
[PROVED] derivations can be inherited across versions under the condition of definitional
compatibility; all quantitative numerical outputs are strictly bound to the accompanying
frozen objects—the census rule R-v1.0, the review social model M-v1.0, and the weighted
weight ledger W-v1.1. Replacing any one of these frozen objects means the quantitative
results corresponding to the original ledger can no longer be carried over directly and
must be recomputed; but its structural conclusions (the theorems of Chapters 5, 6 and 7)
do not become invalid because of a ledger revision. This distinction is the concrete form
in which the paper brings “reproducible” down from a slogan to a registered object: what
can be inherited is the logic, what must be recomputed is the numbers.
9.2
Declaration of boundaries
The conclusions of this paper hold within the following boundaries; use beyond them is
misreading. There are six boundaries in total.
Boundary one: Theorem 1 is a bookkeeping theorem, not a reliability theorem. It does
not claim that formal verification is more reliable than peer review, only that the trust
scale of the two depends on scale in different ways. The trust surface on the machine
side is a constant number of items, while that on the review side grows with text size;
this structural difference implies no value judgment whatsoever about “which verification
method is more credible”.
Boundary two: the trust chain stops at the physical layer. Compiler bootstrapping
and hardware microcode make trust impossible to eliminate completely. The legitimate
formulation of the collapse proposition is “collapses to a constant number of items above
the software–hardware interface”, not “trust disappears”. The hardware firmware item is
registered as a non-recomputable physical assumption row, with source category external
ledger, not self-verification.
Any formulation that reads the collapse proposition as
“machine verification eliminates trust” is out of bounds.
Boundary three: Theorem 2 is a conclusion within the model. The premises of model
M-v1.0, the observable criteria and the parameter values of Table 3 are all written down
and versioned; reading it as an empirical law is out of bounds. The correct reading of
Theorem 2 is: the magnitude of the forking depends on the penetration of verification
infrastructure, and the existence of the forking depends on the social character of statement
encoding. The former is a parameter-sensitive item of the model, the latter a structural
residual that the model cannot dissolve.
Boundary four: the interpolation bound depends on correlation registration. Where
nothing is registered, only the union bound may be used. Registration rule 7.1 of Chapter
7 is not a conservative posture but a necessary constraint: treating the product bound as
41

an unconditional conclusion would turn “multiple kernels raise the reliability exponent”
into an unfounded quantitative claim. The sufficiency of the three criteria is an open
empirical question and must not be cited by downstream arguments as a proved conclusion.
The interpolation bound lacks general monotonicity in intermediate forms; any argument
that directly infers the size of the upper bound from the level of the registered value of ρ
must first complete the pointwise computation.
Boundary five: cardinality is a simplified form, the precise measure is the weighted
framework. All core conclusions of this paper are stated in cardinality form, whose unit
of measure is “number of components” or “number of dependence items”; the weighted
framework (Chapter 4) provides a dimensionally consistent correction, at the cost of
introducing disputable weight assignments. W-v1.1 in Appendix H only gives a normalised
initial registration and does not claim that the weight values are objectively unique. The
cardinality form is used for structural assertions, the weighted form for dimensionally
consistent comparison, and the two must not be mixed in the same derivation without
explanation. The three precision-loss registrations of Section 4 (the impossibility of fully
reconciling weight assignments, the non-additivity of the scope of influence, and the rules
for using the weighted and cardinality frameworks together) must be cited together with
every weighted conclusion of this paper.
Boundary six: the precise scope of the decoupling. The decoupling of Theorem 1 is a
decoupling relative to proof size, and does not exclude coupling relative to the number
of statements. If a proof consists of the conjunction of m mutually distinct conclusions,
the statement encoding item may grow with m. Note 5.3 of Chapter 5 confirms the
necessity of this boundary by constructive analysis; downstream arguments must not read
“decoupled from proof size” as “decoupled from all scale parameters”.
Among the above six boundaries, boundaries one, two, three and six follow directly from
the proof conditions of Chapters 5 and 6; boundary four follows from the registration rule
of Chapter 7 and the analysis of intermediate forms of the interpolation bound; boundary
five follows from the framework structure of Chapter 4 and the separate registration of
Appendix H. The six boundaries do not weaken the theorems but precisely characterise
the scope of their applicability.
9.3
Falsification conditions
The core assertions of this paper are registered in testable form as follows. The falsification
conditions do not depend on the after-the-fact judgment of the author of this paper; the
adjudicator is a third party recomputing according to the frozen rules. To execute any
falsification, all accompanying versions it depends on must be locked simultaneously:
R-v1.0, M-v1.0, and, where weighted numerical values are involved, additionally W-v1.1;
recomputation results with mismatched versions cannot serve as the basis for adjudicating
this clause.
Falsification condition N1 (for Theorem 1): if there exists a formal proof π such that,
under the frozen rule R-v1.0, a third party’s census of its trust surface yields ∥TR(π)∥
growing with ∥π∥—that is, there exists a component whose size grows with proof size
and which is not bit-for-bit recomputable under R—then the upper-bound direction of
Theorem 1 fails. The adjudicator is a third party’s recomputation according to R-v1.0; R
is frozen, and this paper has no opportunity to revise it after the results appear. This
falsification does not depend on the model or the weight ledger, and is determined solely
by the census rule R-v1.0.
42

Falsification condition N2 (for Theorem 2): if, under the parameter registration of
model M-v1.0, recomputation for some text length L yields D(L) falling outside the
registered interval, then Theorem 2 fails at that parameter point. The adjudicator is
a third party’s independent recomputation according to the parameters and criteria of
M-v1.0. Note: the failure of M-v1.0 does not automatically negate the existence of the
forking phenomenon, only its characterisation by that model; a correction must establish
M-v1.1 separately. This falsification depends on all registered parameters of M-v1.0; on
changing the model version, N2 no longer applies.
Falsification condition N3 (for Theorem 3): if two kernels registered as strongly
independent empirically exhibit defect correlation significantly higher than the registered
ρ, then the premise of the interpolation bound is weakened. The adjudication of this
condition depends on empirical measurement of defect correlation, and the measurement
method itself is an open question; therefore N3 has weaker falsifying power than N1 and
N2, and this paper registers it as a conditional falsification point, without claiming that it
can be executed immediately. This falsification depends on the ledger registration of ρ;
when ρ is unregistered, N3 cannot initiate adjudication.
Among the three falsification conditions, N1 is the strongest: it points at the most
central structural assertion of this paper, and its adjudication depends neither on model
parameters nor on empirical measurement, only on the census under the frozen rule. N2 is
next, N3 the weakest. This ordering of strength is itself part of the paper’s assessment of
the reliability of its own conclusions: Theorem 1 has the highest certainty, the certainty of
Theorem 2 is constrained by the model premises, and the framework validity of Theorem
3 is higher than its quantitative validity.
9.4
Certainty assessment and open problems
Parts that certainly hold: the proof chain of Theorem 1 under premises A to E is complete;
the hash transitivity of Lemma 1 is rigorous under computational assumptions; the
separation lemma of Lemma 2 is rigorous at the logical level; the lower-bound direction
of Theorem 2 depends only on the lower bound on the number of reviewers and the
lower bound on individual dependence, not on the coordination-overhead assumption,
and its robustness is verified item by item in 6.5; the interpolation upper bound of
Theorem 3 is rigorous under the shared-independent decomposition and the mutual-
exclusion assumption, the degenerate behaviour at ρ = 0 and ρ = 1 is correct, and
the non-monotonicity of intermediate forms has explicit counterexamples and derivative
criteria. The weighted framework of Section 4, under the positive-weight assumption,
makes cardinality tightness and weighted tightness true and false together.
Parts yet to be verified: the long-term validity of premise D (hash collision resistance)
cannot be proved by this paper, and its practical strength is a quantity requiring continuous
registration; the parameters of M-v1.0 have obtained registration within the model, but
their empirical calibration still lacks publicly reconcilable engineering data; the sufficiency
of the three criteria for probabilistic independence is unproved; the weight assignment of
the statement encoding item lacks quantifiable engineering failure data for reconciliation.
These pending items do not weaken the validity of the paper’s conclusions within the
rules, but they limit the reliability of reading them as empirical predictions.
Open problems: first, the weighted multi-kernel framework eliminates the truncation
case wipi > 1 within the registration domain of W-v1.1 through normalised initial
weights; beyond that registration domain, or when consequence weights greater than 1
43

are introduced, a general normalisation specification must still be given in a later version.
Second, the channel completeness parameterisation (σ ∈[0, 1]) of the M2 binary criterion
in real review processes has not yet been developed, and is the revision direction for
M-v1.1. Third, the scale effect of the statement encoding residual (the accumulation
mechanism of semantic debt) is registered in Chapter 8 as a factor to be considered in the
rationale for the Wresidual assignment, but its quantitative characterisation is outside the
scope of this paper. Fourth, the registration specification of the weighted assignments
of the three criteria (the α, β, γ of Note 7.2 in Chapter 7) is isomorphic to the weight
ledger, but has not yet been actually executed.
The common feature of the above open problems is: they do not affect the logical
validity of the proved conclusions of this paper, but they affect the degree of completeness
with which these conclusions can pass from “structural assertions within the rules” to an
“empirically operable framework”. The position of this paper is: explicitly registering open
problems is preferable to implicitly filling them in within the conclusions.
9.5
Closing
What this paper does is not to make proofs credible, but to make “what needs to be
believed” no longer grow with the proof—within the rules, under the registered premises,
and within the measurement precision of the weighted framework. Theorem 1 says that
this decoupling holds in both cardinality and weighted forms, and that the upper bound
is tight; Theorem 2 says that the trust demand on the review side grows with scale in a
model-internally recomputable way, that the magnitude of the forking depends on the
penetration of infrastructure, and that the existence of the forking depends on the social
character of statement encoding; Theorem 3 says that the independence of multiple kernels
can be registered, but that the empirical sufficiency of its registration is an open question.
Trust has not disappeared; its position has been counted, registered and stratified; the
census rule itself, the weight assignment itself and the independence criteria themselves
remain on the table as disputable items. As for whether people need to read those four
hundred thousand pages, that is another quantity, and cannot be answered by this one.
Summary of statement labels in this chapter: 9.1 three-level restatement of conclusions
[PROVED] (restating the proved conclusions of Chapters 3 to 8); 9.2 six boundaries
[PROVED] (precise characterisation of the applicability conditions of the theorems); 9.3
falsification conditions N1, N2 [PROVED] (in testable falsification form), N3 [PROGRAM-
MATIC] (adjudication method open, falsifying power weak); 9.4 parts that certainly hold
[PROVED], parts yet to be verified and open problems [PROGRAMMATIC] (must not
be cited by downstream arguments as proved conclusions); 9.5 closing is a rhetorical
summary, not registered as a ledger assertion. This chapter contains no [MEASURED]
statements.
Record of falsification and correction Original idea: the five types of trust items can
be placed in the same set, and the size of the trust surface measured by the cardinality
TR. →Manner of falsification: the failure consequences of the five items—cryptographic
assumption, engineering implementation, physical assumption, social judgment, mathe-
matical convention—are completely different: hash failure contaminates all verifications
depending on the hash, a global failure; statement encoding disagreement affects only one
proposition, a local failure; equal-weight counting treats these two kinds of consequence as
the same “1”, and the precision loss is not registered in the text. →Where the asset went:
a new Chapter 4 was added, first giving a heterogeneity diagnostic table distinguishing
44

item by item the recomputable from the non-recomputable parts and the local from
the global consequences, and restating the simplified and precise forms of Theorem 1,
Theorem 2 and Theorem 3 under the weighted framework; the original chapters retain only
the cardinality form as a simplified declaration and point to the new chapter. Original
idea: the tightness criterion “removing any one item makes it fail” is already sufficient
to express the incompressibility of the trust surface. →Manner of falsification: this is
cardinality tightness; if the item removed is a low-weight item while a high-weight item is
retained, the cardinality is unchanged but the consequences differ enormously, and the
traditional single-item removal test cannot capture this difference. →Where the asset
went: Chapter 4 gives the precise form of the incompressibility of weighted tightness W ∗;
Chapter 5 (formerly §4) declares after Theorem 1 that “cardinality tightness is a simplified
form, weighted tightness see Chapter 4”, and explains that under the weighted framework
the upper-bound direction is unchanged while the tightness direction must be restated.
Original idea: the machine side and the review side can be compared directly by the ratio
of two cardinalities. →Manner of falsification: one side is counted in items, the other in
review length, so the dimensions are inconsistent; the “statement encoding” in the ratio also
appears on both sides at once, and treating it as an independent set would double-count it.
→Where the asset went: Chapter 4 gives a weighted ratio and a dimensionally consistent
interval form; Chapter 6 (formerly §5) declares after Theorem 2 that “the cardinality ratio
is a simplified form, the weighted ratio see Chapter 4”, and registers the handling of the
“statement encoding” item shared by both sides; Chapter 9 (formerly §8) accordingly adds
the boundary clause “cardinality is a simplified form”. Original idea: the multi-kernel
independence criteria are sufficient to give a product upper bound on failure probability.
→Manner of falsification: all three items being distinct is only independence at the
engineering level; two kernels may still share the same mathematical foundation (axiom
set, metatheory) and thus be correlated; treating engineering independence as probabilistic
independence would misread pi as an objective probability. →Where the asset went:
Chapter 4 changes pi to a weighted probability (consequence weight × failure probability);
Chapter 7 (formerly §6) adds a “limitations of strong independence” declaration after
the strong independence criterion, and registers the correlation of shared axiom sets as
a ledger assumption row at the metatheory level. Original idea: “after the four gates
the residual is three items” is a precise census conclusion. →Manner of falsification:
reckoned item by item according to the event table, hash and hardware firmware are
complete residuals, while statement encoding is only a half residual (the checklist part
has been moved out, the semantic judgment retained), so the precise count should be 2.5
items; three items is a deviation caused by the cardinality formulation. →Where the
asset went: Chapter 8 (formerly §7) rewrites the residual as three classes of components
and gives the weighted residual weight Wresidual = whash + whardware + wencoding_residual,
and explicitly states wencoding_residual < wencoding; Chapter 9 lists heterogeneity as a newly
added boundary.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
45

References
[1] De Millo, Robert A., Richard J. Lipton, and Alan J. Perlis. “Social Processes and
Proofs of Theorems and Programs.” Communications of the ACM 22, no. 5 (1979):
271–280.
[2] Wiedijk, Freek. “Formal Proof—Getting Started.” Notices of the American Mathe-
matical Society 55, no. 11 (2008): 1408–1414.
[3] Dolstra, Eelco. “The Purely Functional Software Deployment Model.” PhD diss.,
Utrecht University, 2006.
[4] Thompson, Ken. “Reflections on Trusting Trust.” Communications of the ACM 27,
no. 8 (1984): 761–763.
[5] Gonthier, Georges.
“Formal Proof—The Four-Color Theorem.”
Notices of the
American Mathematical Society 55, no. 11 (2008): 1382–1393.
[6] Hales, Thomas C. “Formal Proof.” Notices of the American Mathematical Society 55,
no. 11 (2008): 1370–1380.
[7] Lean FRO, and Mathlib Initiative. “Lean Verification of the Riemann Hypothesis:
Joint Statement.” Blog post, November 21, 2026. https://leanprover-community.
github.io/blog/posts/riemann-hypothesis/.
[8] Mergen, Gokhan. “Inside the Claimed Lean 4 Proof of the Generalized Riemann
Hypothesis: A Non-Specialist Reader Guide.” 2026. https://www.gokhanmergen.
com/pubs/grh-reader-guide/GRH_Reader_Friendly_Guide.pdf.
[9] Landauer, Rolf. “Irreversibility and Heat Generation in the Computing Process.”
IBM Journal of Research and Development 5, no. 3 (1961): 183–191.
[10] Avigad, Jeremy, and John Harrison. “Formally Verified Mathematics.” Communica-
tions of the ACM 57, no. 4 (2014): 66–75.
[11] Wiedijk, Freek, ed. The Seventeen Provers of the World. Berlin: Springer, 2006.
[12] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 1; Millennium Problems
under Three-Layer Review: Criterion Operationalisation, Jurisdictional Adjudication,
and Conditions for Lifting Suspension” Zenodo, 2026. https://doi.org/10.5281/
zenodo.24519634.
[13] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 2; Grammar Preservation
and Semantic Suspension: The Jurisdictional Boundary of Verifiability Constraints”
Zenodo, 2026. https://doi.org/10.5281/zenodo.24519720.
[14] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction” Zenodo, 2026. https://doi.org/10.5281/zenodo.24519825.
[15] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 4; The Physical Status of
Nondeterminism: Quantifier Semantics, Resource Criteria, and the Model-Dependence
of Complexity-Class Reconstruction” Zenodo, 2026. https://doi.org/10.5281/
zenodo.24546549.
46

[16] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 5; The Exchange Rate
of Truncation: The Arithmetic Hierarchy of Limit Decidability and Convergence-
Modulus Certificates” Zenodo, 2026. https://doi.org/10.5281/zenodo.24546640.
[17] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs: From
Predicate Separation to Reading-Bandwidth Rigidity” Zenodo, 2026. https://doi.
org/10.5281/zenodo.24546785.
[18] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 7; Computable Zeta Func-
tion and Zero Enumeration: Certified Computation, Completeness of the Refutation
Channel, and the Trivialization of Measure-Theoretic Characterizations” Zenodo,
2026. https://doi.org/10.5281/zenodo.24549859.
[19] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 8; The Limits of Finite
Verification: One-Sided Channels, Tail Violations, and Error Closure” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24551994.
[20] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 9; The Suspension State
Machine: Decision Layers, Registration Discipline, and Reliability Criteria for Cost
Estimates” Zenodo, 2026. https://doi.org/10.5281/zenodo.24552561.
Appendix A. Formalisation of the Decision Rules
A.1
The overall decision procedure [registration]
The decision procedure of rule R-v1.0 is executed in three steps: the first step decomposes
the object under census into a component list; the second step applies the recomputability
decision of A.2 to each component; the third step places the part whose decision is “must
be trusted” into the trust surface, and moves out the part that is recomputable. The
output of the decision is a set together with the item-by-item reasons; any third party
holding the rulebook can rerun the whole process. What is preserved: the census of the
trust surface is a deterministic procedure rather than expert discretion; the same input
necessarily yields the same output. What is easily misread: that the decision procedure
itself proves the completeness of the list; completeness lies outside the procedure, at the
step of component decomposition.
A.2
The recomputability decision algorithm [PROVED]
The key algorithm is described below, given in the form of a decision function R. Input:
a component c, a set of public inputs P, and a set of trusted reference values H. Step
one (decomposition): if c declared a subcomponent decomposition c = (c1, . . . , ck) at
registration, execute steps two to four independently for each subcomponent; otherwise
treat c as a single subcomponent. The decomposition table is registered in the same volume
as rule R; the adjudicator does not invent decompositions. Step two (recomputation):
starting from P, recompute the output bytes y(ci) of ci. Step three (comparison): if
47

y(ci) agrees byte for byte with the corresponding reference value in H, decide that ci is
recomputable and move it out of the trust surface; if it cannot be recomputed, or if the
premises on which the recomputation depends cannot themselves be compared, decide that
ci must be trusted and place it into the trust surface. Step four (aggregation): the trust-
surface contribution of c is the set of its non-recomputable subcomponents; a component
may enter the trust surface partially—recomputable subcomponents and non-recomputable
subcomponents are registered on separate lines of the same decision record. Property one
(determinacy): the output of R depends only on (c, P, H) and the registered decomposition
table, not on the identity of the adjudicator. This holds directly, since steps two and three
are both byte-level operations. Property two (termination): the decomposition table is
finite, and layer-by-layer adjudication of subcomponents introduces no new components;
the length of the decision chain is bounded by the depth of the registered decomposition
table, hence it necessarily terminates. What is preserved: the decision rule covers the
actual shape of “partially recomputable components”; all five categories of components
may enter or leave the trust surface according to their subcomponents. What is easily
misread: that the splitting is an ex post relaxation; the basis of the splitting is that
“recomputability holds independently per subcomponent”, and it is registered before the
decision.
A.3
The bootstrapping chain rule [registration]
The bootstrapping chain is handled by the same algorithm as A.2: each level on the chain
is recomputed from the public inputs and compared, and those that pass are moved out
of the trust surface; when there exists on the chain a bootstrap point that cannot be
recomputed over the public inputs, the decision stops there, and the uncovered segment is
assigned as a whole to the single item “hardware firmware and toolchain bootstrapping”.
The materials certifying the stopping point (the hash of the public bootstrap point,
the version of the recomputation environment) are registered together with the decision
record. The trust chain does not regress indefinitely along the chain because “the compiler
compiled the compiler”; the regression terminates at the first non-recomputable level.
What is preserved: the bootstrapping chain is an instantiation of the algorithm of A.2,
not an independent rule. What is easily misread: that the non-recomputable segment is
proved harmless; the rule registers only its non-recomputability, not its harmlessness.
A.4
Classification table of boundary cases
Table 4: Classification of boundary cases
Case
Decision
Example
Output can be recomputed
byte for byte and the
premises can be compared
Fully
recomputable,
moved out
Source-tree hash, root-hash comparison
Output cannot be
recomputed, or the premises
cannot be compared
Must be trusted,
enters
Semantic-correspondence judgement, collision resistance
Component internally
contains both kinds of
subparts
Enters the trust
surface partially,
split decision
Statement encoding (list moved out, semantic judgement enters);
axiom set (enumeration moved out, acceptability enters); verification
kernel (bytecode replay moved out, design correctness enters);
bootstrapping chain (recomputable segment moved out,
bootstrap-point segment enters)
48

Table note: the third row is the partially recomputable category; its decision record must
give a reason line for each subcomponent, and may not be merged into a single decision
for the whole component.
Appendix B. Model Parameter Register (M-v1.1)
B.1 Parameterisation of κ [REGISTERED]
The non-recomputable dependence introduced by each reviewer splits into a fixed term
and a term that grows with the number of reviewers:
κ(n) = κ0 + κ1 log2(n),
where κ0 ≥1 is the intrinsic dependence lower bound (dependence on the editorial process
and on field consensus), and κ1 ≥0 is the non-recomputable part of the dependence on
others’ judgements, growing logarithmically with the number of reviewers (each reviewer
must establish consistency judgements with others, but information sharing amortises
this). The value κ = 2 in M-v1.0 corresponds to the exact form κ0 = 2, κ1 = 0, not an
approximate form. The values of κ0 and κ1, together with their justification, are registered
in the ledger; a revision requires a separate M-v1.2.
What is preserved: the lower bound on the growth rate of the reviewer-side trust
requirement is secured by κ0 alone, independently of the functional form in n.
Common misreading: that κ(n) is an empirical fit; it is a model parameter, whose
value and justification are registered in the same volume, and which a recomputer may
replace wholesale and rerun the model.
B.2 λ and q [REGISTERED]
λ = 1 is the number of items per reviewer over which the fixed process coordination
overhead is amortised, and q = 0.01 is the upper bound on the probability that a single
reviewer misses a single page. Both have the same status as in B.1: the numbers are model
registration values, not constants proved in this paper; replacement requires a separate
model version.
B.3 Sensitivity analysis [PROVED]
Three forms of coordination overhead as a function of the number of reviewers n:
Linear case: D(L) ≤(κ(n) + λ) · L/ℓ, consistent with the original form of Theorem 2.
Logarithmic case (economies of scale): hierarchical coordination makes the overhead
term a lower-order form (κ0 + λ) · L/ℓ+ κ1 · log2(L/ℓ) · L/ℓ; the conservative rendering is
D(L) ≤c2 · (L/ℓ) · log2(L/ℓ), and the ratio still grows without bound in L.
Superlinear case (diseconomies of scale): D(L) ≤c2 · (L/ℓ)α, α > 1, and the ratio
grows without bound faster.
In all three cases the reviewer-side lower bound c1 · L/ℓis unaffected, and the core
assertion of Theorem 2—that the lower bound on the ratio of the two sides grows without
bound in L—holds throughout; only the quantitative reading of the growth rate changes.
Theorem 2 is thus robust to uncertainty in the coordination form: what is robust is the
unboundedness, what is fragile is the rate.
49

What is preserved: the forking conclusion does not depend on the most unfavourable
assumption that coordination overhead is linear.
Common misreading: that the forking rate is the same under all three forms; the rate
is precisely what the sensitivity analysis distinguishes.
B.4 Channel-completeness criterion [REGISTERED]
The no-shared-channel assumption of model M-v1.0 is replaced by a parameterised form.
Let σ ∈[0, 1] be the channel completeness: σ = 0 corresponds to no shared recomputable
channel whatsoever, σ = 1 to all parties sharing the same hash root and recomputation
environment. The criterion is assigned by graded observable objects: whether a reviewer
can independently recompute the same set of bytes and compare them byte for byte (a
shared hash root present gives σ ≥1/2), and whether the comparison covers the whole
process (full coverage gives σ = 1). The reviewer-side trust requirement is rewritten as
D(L) ∈[(1 −σ)c1L/ℓ+ σc′
1, (1 −σ)c2L/ℓ+ σc′
2],
where c′
1 and c′
2 are the constant terms under a fully shared channel. At σ = 0 this
degenerates to M-v1.0.
What is preserved: the reading that the magnitude of forking depends on the prevalence
of infrastructure acquires a parameterised carrier.
Common misreading: that σ is a subjective attitude score; σ is assigned by the
observable criteria of B.4, and the criterion materials are public and comparable.
B.5 Model-revision trigger conditions [REGISTERED]
A separate M-v1.2 is required when any of the following occurs: first, the σ criterion
check result for some review process deviates from its registered value by more than one
half-unit; second, the parameterised form of κ(n) is falsified in recomputation (e.g. a
measured process appears in which per-capita dependence decreases with n); third, the
upper-bound assumption on q is breached by a process instance within the registration
window. The trigger conditions themselves are frozen with the model version.
Appendix C. Register of Failure Modes of the
Separation Lemma
C.1
Failure mode of the hash function [registration]
Assume the existence of a polynomial-time algorithm A that outputs a hash collision
pair (x, x′). An adversary replaces the registered version of some leaf content in the
source tree by x′ while retaining x in the computation of the root hash, or performs the
reverse operation, so that the root comparison yields a false positive. In this situation the
verification kernel, the hardware firmware, the statement encoding and the axiom set are
all correct, yet the judgement that the object has been verified is contaminated. Note
that the failure depends on the computational existence of A, not on the mathematical
existence of a collision pair (the latter is guaranteed unconditionally by the pigeonhole
principle and does not constitute a failure mode); the hash item is therefore registered as a
computational-assumption row, and the failure mode is stated within the polynomial-time
framework.
50

C.2
Failure mode of the verification kernel [registration]
The kernel implementation contains a replay defect: a malformed proof item is judged
to hold. Hash comparison, hardware execution, statement correspondence and axiom
enumeration are all correct, yet the replay conclusion is wrong. The failure is attributed
to the kernel implementation itself and is not covered by the theorem being verified.
C.3
Failure mode of the hardware firmware and toolchain
bootstrapping [registration]
Construct a hardware implementation H that deviates in its result on particular inputs:
boundary rounding errors in the floating-point unit, state contamination caused by branch-
prediction training sequences, and erroneous decoding of particular instruction sequences
by the microcode all belong to this class. A correct kernel byte stream is executed
incorrectly. The failure is attributed to the hardware implementation and to the non-
recomputable segment of the bootstrapping chain; it is an inherent failure of the carrying
layer, not a post-hoc modification: the construction of H already contains the defect
at the design or manufacturing level, independently of any patch applied to a running
system.
C.4
Failure mode of the statement encoding [registration]
The formal proof is entirely correct, but the correspondence between some formal statement
and its natural-language proposition is misread—the judgement that “this item is that
proposition” is misplaced. The hash, the kernel, the hardware and the axioms are all
correct, yet the act of acceptance points at a different proposition. This failure affects
only the misread proposition and is therefore local; this is the fundamental difference in
weight between it and the global consequences of C.1, C.2 and C.3.
C.5
Failure mode of the axiom set [registration]
The listed axioms entail the conclusion without error, but the axiom set smuggles in as-
sumptions beyond the declared scope (redundant axioms, contamination by metatheoretic
presuppositions). Verification is powerless here, because verification only guarantees that
the conclusion follows from the listed axioms, not that the listed axioms are the intended
ones.
C.6
Independence matrix of the failure modes [PROVED]
The matrix has five rows and five columns, the rows and columns being the hash, the
kernel, the hardware firmware and bootstrapping, the statement encoding, and the axiom
set. The diagonal holds the active failure modes (C.1 to C.5); the off-diagonal entries hold
the placeholder “the component is correct”. The reason each off-diagonal position holds
is as follows: in C.1 hash failure does not contaminate the kernel’s decision logic; in C.2
a kernel defect does not alter the leaf-content bytes; in C.3 the hardware executes the
correct bytes (the error lies in the hardware, not in the bytes); in C.4 what is misplaced is
the semantic correspondence, not the formal content; in C.5 the smuggling of axioms does
not alter the recomputability of the axiom enumeration. Each of the five scenarios requires
only the failure of its corresponding component and invokes none of the others; hence no
51

failure mode is absorbed by the correctness of another component, and no proper subset is
consistently sufficient. The independence required by the separation lemma holds. What
is preserved: the non-removability of the five components is a bookkeeping fact verifiable
cell by cell. What is easily misread: that the five failure modes are equally probable or
equally consequential; the matrix proves only independence, not uniformity—uniformity
is precisely the illusion that the weighted framework is meant to dismantle.
Appendix D. Event Reconciliation
D.1 Scale registration [MEASURED]
The scale of the formalisation library is registered as an interval: number of lines ∈
[17,369,000, 17,371,000], number of files 175,187, dependency set the single library Mathlib.
Rationale for interval registration: the line count is subject to reasonable jitter from
toolchain version and counting convention, and an interval is more robust to convention
differences than a point value; any third party independently performing a census against
the public repository, whose landing point falls within the interval, is judged consistent
with this registration. This line is evidence, not a theorem.
D.2 Kernel inventory registration [MEASURED]
The verification path adopted for the event is: Lean main kernel replay, plus cross-
comparison with independently compiled artefacts. This event did not name a second
independent kernel, so by the enumerated rule R the kernel item is not compressed by
the gate into interpolation form, and its residue is handled as a complete item; should
a supplementary registration naming an independent kernel follow, that item is instead
entered in interpolation form according to the criterion check result of Appendix E. This
line is evidence, not a theorem.
D.3 Four gates execution reconciliation [MEASURED]
Table 5: Four gates execution reconciliation
Gate
Execution material
Reconciliation status
Statement
comparison
Correspondence list published, item-by-item
auditable
Complete; list partially moved off the trust surface
Independent
compilation
Bytes recomputed in a clean environment,
artefact hash published
Complete; “build process trustworthy” item moved off
Kernel replay
Replay log made public
Complete, but single-kernel form per D.2
Axiom scan
Cited axioms enumerated and made public
Complete; axiom set compressed to a listable
inventory
Every row of this table is evidence, not a theorem; reconciliation status refers to the
comparability of materials, not to the correctness of mathematical content.
52

D.4 Reconciliation method for the opportunity-cost prediction
[REGISTERED]
The opportunity-cost item is a prediction rather than an execution record, so the rec-
onciliation method differs accordingly: any third party may hypothetically remove the
independent-compilation gate and re-run the census under enumerated rule R, with the
expected result that the trust surface goes from 5 items to 6 items (adding the “build pro-
cess trustworthy” item). In this event that gate was actually executed and the prediction
was not instantiated, but its recomputability is itself part of the registered content.
D.5 Census field specification [REGISTERED]
The two columns of the reconciliation table, census taker and census date, are registered
with status “to be supplied”: after the event the actual census taker fills in name and
date, and before that filling-in the reconciliation table has only the force of material
comparability, not the force of execution traceability.
Appendix F. Protocol for Falsification Conditions
F.1 Protocol purpose [REGISTERED]
Falsification conditions are registered before results appear, so that the executors of failure
adjudication do not depend on the authors of this paper; the rules and model versions are
frozen, and this paper has no opportunity to revise them after the results are out.
F.2 Falsification steps for Theorem 1 [REGISTERED]
Step 1: Lock rule version R-v1.0 and its freeze date.
Step 2: Choose a naturally growing proof family—that is, a conjunctive family with
distinct conclusions, where the number of conclusions m grows with the construction scale,
rather than a mechanical repetition of the same short conclusion. The reason for choosing
this family: it remains sensitive to the real form in which “statement encoding may grow
with the number of statements”; any decoupling conclusion that holds on a repeated family,
if it fails on a natural family, immediately exposes that the true boundary of decoupling
is “with respect to proof scale” rather than “with respect to statement count”.
Step 3: A third party performs a census of the trust surface of arbitrarily large instances
in the family according to R-v1.0, recording each non-recomputable component and its
scale.
Step 4: If there exists a component whose scale grows with the construction scale
and which is not bit-for-bit recomputable, then Theorem 1 is adjudicated to fail, and
simultaneously the premise reading of Theorem 2 is adjudicated to fail; otherwise the
falsification does not hold, and Theorem 1 is maintained within the registered scope.
Step 5: The adjudication result and all materials from Steps 1 to 4 are registered in
the same volume; the ledger line numbers must not be rewritten.
53

F.3 Falsification condition for Theorem 2 [REGISTERED]
If there exists a review process whose criterion check is σ = 0 (no shared channel), and
whose trust-requirement recomputation result falls outside the registered interval of B.4,
then Theorem 2 fails. The existence of the process is evidenced by a third party, and the
registration method is the same as F.2 Step 5.
F.4 Falsification condition for Theorem 3 [REGISTERED]
If there exists a kernel combination whose criterion check is registered as strongly indepen-
dent (engineering independence), while measurement simultaneously accepts erroneous
proofs with probability significantly exceeding the product of the registered belief degrees—
that is, the mapping from criterion to true correlation fails—then the interpolation
framework of Theorem 3 is downgraded to the union bound only.
F.5 Rationale for the order-of-magnitude threshold on line count
[REGISTERED]
The scale threshold for falsification adjudication is registered as L∗= 107 lines; converted
at 40 lines/page, this is 2.5 × 105 pages, which falls within the page window [104, 107]
registered in A2. A2 counts in pages, F.5 counts in lines; the conversion constant of
40 lines/page is frozen with the protocol; the two must not be conflated as the same
unit. There are three reasons for taking this threshold. First, at a per-capita registration
bandwidth of ℓ= 25 pages, 2.5 × 105 pages corresponds to a lower bound on the number
of reviewers n ≥104, so that the scale of coordination dependencies far exceeds the
machine-side constant components, and the scale effect of forking is fully developed.
Second, giant proofs above this order of magnitude have already appeared in practice; the
threshold is not an extrapolation. Third, the threshold is a protocol-agreed value, not a
theorem constant; its function is to provide a common ruler for adjudication, and any
revision must be established separately with a protocol version.
What preservation means: at the protocol level, falsification adjudication is executable,
registrable, and not retroactively patchable; the line/page convention already has a frozen
conversion constant.
What it is easily misread as: that the threshold itself carries mathematical necessity;
it is merely a common ruler agreed upon by all executors.
Appendix H. Weight Ledger W-v1.1: Normalised Initial
Registration
H.1
Version relation and freezing [registration]
W-v1.1 inherits all definitions, positivity assumptions, the π-independence assumption and
the registration conventions of W-v1.0, and adds only the normalised initial weight values;
W-v1.0 is not retroactively modified. The registration date of W-v1.1 is 2026-11-26; any
revision must establish a separate W-v1.2. The function of this appendix is to provide
a recomputable carrier for weighted comparison, event residual and opportunity-cost
prediction, not to assert that the weight values possess objective uniqueness.
54

H.2
Normalisation rule [PROVED]
W-v1.1 adopts consequence-weight normalisation:
0 < w(c) ≤1.
Multi-kernel registration simultaneously requires pi ∈[0, 1]. Hence, within the registration
domain of W-v1.1,
wipi ≤1,
and the truncation case wipi > 1 registered in Remark 4.5 of Chapter 4 does not arise.
If some future version introduces consequence weights greater than 1, a normalisation
specification must first be given, and the weighted interpolation bound re-derived; unnor-
malised weights must not be substituted directly into the product structure. Preserved
meaning: within the registration domain of W-v1.1, weighted probabilities do not exceed
[0, 1]. Easily misread as: the weights are probabilities; the weights are only consequence
weights within the registration units.
H.3
Initial weight registration [registration]
Table 6 gives the initial weights of W-v1.1. Each weight is accompanied by its assignment
rationale and reconciliation status; “no external numerical reconciliation” means that the
assignment rationale admits a qualitative statement against public failure cases, but no
bit-for-bit recomputable external numerical value exists.
Table 6: W-v1.1 initial weight registration
Component
Subcomponent
Weight
Assignment rationale
Reconciliation status
Hash function
Collision-
resistance
assumption
1.00
Global failure, unrecoverable,
contaminates all verification records
depending on hashing
Qualitative public attack
progress reconcilable; no
unique external numerical
value
Verification kernel
Kernel design
correctness
0.60
Global failure, but multi-kernel
redundancy permits partial recovery
Kernel defects and
re-implementation practice
qualitatively reconcilable
Hardware firmware
and toolchain
bootstrapping
Non-
recomputable
execution layer
0.90
Global failure, unrecoverable; evasive
behaviour introduces new trust items
Hardware failure cases
qualitatively reconcilable
Statement encoding
Total item
0.40
Local failure, partially recoverable;
semantic judgement has no machine
decision criterion
No external numerical
reconciliation
Statement encoding
Comparison-list
syntax
correspondence
0.15
Recomputable, moved outside the trust
surface; retained as a decomposition
record
Item-by-item recomputable
by a third party
Statement encoding
Semantic-
judgement
residual
0.25
Non-recomputable, remains on the trust
surface; a semantic-debt amplification
mechanism exists in giant libraries
No external numerical
reconciliation
Axiom set
Axiom
acceptance
1.00
Global failure, unrecoverable;
inconsistency contaminates every
derivation in the system
Cases from the history of
logic qualitatively
reconcilable
Independent-
compilation
counterfactual item
Build-process
trustworthiness
0.80
Newly added if independent compilation
is removed; global, unrecoverable
No external numerical
reconciliation
Review side
Interpersonal
dependence per
unit
1.00
Serves as the unit weight of the
review-side weighted count, facilitating
comparison with the machine side in the
same ledger
Model registration value, not
an empirical constant
55

H.4
Derived ledger values [PROVED]
Summing directly over Table 6, the machine-side weighted constant is
W ∗= 1.00 + 0.60 + 0.90 + 0.40 + 1.00 = 3.90.
The event residual is
Wresidual = 1.00 + 0.90 + 0.25 = 2.15.
If the independent-compilation gate is counterfactually removed, the build-process trust-
worthiness item is added:
Wresidual + wbuild = 2.15 + 0.80 = 2.95.
The review-side weighted interval is
wreviewc1L/ℓ≤Dw(L) ≤wreviewc2L/ℓ.
Substituting the frozen parameters of M-v1.0, namely c1 = 2, c2 = 3, ℓ= 25, wreview = 1,
yields
2L
25 ≤Dw(L) ≤3L
25 .
The above equalities are ledger substitution results, not new theorems; replacing any
parameter or weight requires establishing a corresponding separate version.
H.5
Usage rules [registration]
First, the numerical values in Table 6 provide only comparability within the registration
units of W-v1.1, and provide no measurement of “objective severity” or “objective reliability”.
Second, any downstream theorem may cite the structural conclusions of the weighted
framework, but must not cite the numerical values of Table 6 as theorem constants. Third,
competing weight schemes may be registered separately as W′-v1.0 or subsequent versions;
differences between distinct ledgers are objects that are comparable and open to dispute.
Fourth, if recomputable failure data appear externally, the registration rationale should
be supplemented with a reconciliation note, but already frozen ledger line numbers must
not be retroactively filled in.
H.6
Label summary
H.1 [registration]; H.2 [PROVED] (the inequality after normalisation follows directly from
0 < wi ≤1 and 0 ≤pi ≤1); H.3 [registration] (the numerical values are not proved
mathematical constants); H.4 [PROVED] (direct algebraic substitution of the values in
the table); H.5 [registration].
56
