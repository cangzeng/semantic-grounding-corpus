Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries: Certificate
Types, Polarity Asymmetry, and Coding Obstruction
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 25, 2026
Abstract
Two boundaries in the foundations of mathematics that are often juxtaposed—
algorithmic unsolvability and relative independence—have entirely different etiologies:
the former asserts that no uniform algorithm halts on all inputs, whereas the latter
asserts that neither a statement nor its negation lies within the derivational closure
of a given system. This paper brings both under a single registration metric: whether
one possesses a third-party, re-verifiable certificate. Under this metric, three tasks
are accomplished. First, we establish the triple of certificate type, object, and
verification budget: three classes of certificates—derivation certificates (finite records
that a sentence is derivable within the system), computation-trace certificates (finite
traces by which a single instance can be computed), and uniformity certificates (a
program that halts on all inputs together with a proof of its halting property)—and
we prove joint suspension: independent statements and non-computable mappings
are simultaneously in a certificate-free state under any finite budget. Second, we
prove polarity asymmetry: the suspension of independent statements is two-sided
according to dual registration, whereas the suspension of the halting problem is
one-sided, so the shapes of the two kinds of absence are non-isomorphic; we also give
a Σ0
1 corollary—a true Σ0
1 sentence must have a witness and is therefore provable, so
two-sided suspension can only occur at non-Σ0
1 levels—which closes off the syntactic
route of “encoding independence as a halting instance.” Third, we give two hardness
theorems: the depth theorem shows that the certificate length of a halting instance
can exceed the value of any computable function at its description length, so there
is no computable preview function for the time point at which a suspension is lifted;
the coding obstruction theorem shows that there is no computable mapping that
sends Π1 sentences to Turing machine instances with faithfulness provable inside the
system, so two-sided suspension cannot be rewritten into one-sided suspension by
any computable encoding that is faithful and provable inside the system. Chapter 2
of this paper is a read-only machine-checked ledger, which records a public machine-
verification event in a prior-registration format; its readings only indicate that
“what reverses upon the arrival of a certificate is the registered entry, not the truth
value”; the line-number citations of the ledger figures must not be altered, the source
category is uniformly registered as an external ledger, listed separately from self-
proved propositions. The whole paper adopts a three-family tagging methodology:
theorems are tagged [proved], ledger readings are tagged [measurement] and
1

noted as evidence, not a theorem, and feasibility judgments of coding routes are
tagged [programmatic]. Two further structural arrangements run throughout: the
suspension predicate carries an object-type parameter—the certificate requirements of
four object types, namely sentences, mappings, positive-side instances, and negative-
side instances, are all different, and negative-side instances are empty within the
certificate scope of this framework, so “joint suspension” is therefore a conjunction
of two registrations of the same type rather than a single shared entry, and the
registration triple is upgraded to the quadruple “object type—certificate type—
polarity—budget”; the boundary of the coding obstruction is one-directional—every
Π1 sentence can be computably encoded as a non-halting instance with equivalence
provable inside the system, so the obstruction lies precisely in the direction of “the
image being a positive-side halting instance,” and “non-translatability” should be
read as “there exists no encoding that preserves polarity and is faithful and provable
inside the system.”
Keywords: non-computability; relative independence; certificate type; witness polarity;
suspension; logical depth; coding obstruction; joint suspension; uniformity certificate
1
Introduction
Two boundaries in the foundations of mathematics are frequently juxtaposed. One comes
from computability: there exist input–output mappings for which no Turing machine
halts on every input and returns an answer, the halting problem being the standard
instance. The other comes from proof theory: there exist propositions that a given axiom
system can neither prove nor refute, the Continuum Hypothesis relative to ZFC being the
standard instance. Each boundary holds on its own terms within mathematics, and their
etiologies are entirely different: the former is rooted in the halting structure of algorithmic
processes, the latter in the derivational capacity of axiom systems.
The motive for juxtaposing the two usually arises from a coarser question: if an object
can neither be proved nor computed, is it in the same kind of predicament. This paper
answers in two steps. Under the metric of “whether a re-verifiable certificate is held,” the
answer is affirmative; this is joint suspension. Once one asks “which kind of certificate is
missing, on which side it is missing, and up to which budget it is missing,” the two classes
of objects immediately separate; this is the content of the polarity asymmetry and the
two hardness theorems. The first step yields a coincidence at the level of outcomes, the
second a separation at the level of shape, and the strength of the separation is at the
theorem level, not an analogical observation.
It must first be stated what this paper does not govern. This paper does not discuss
the truth or falsity of propositions in a Platonic sense, nor does it claim that physical
resources can alter logical status; it discusses only a question of registration: under a
given certificate type and a given verification budget, does a given object hold a certificate.
Suspension is a procedural state at the registration layer, not a metaphysical verdict; its
meaning is “a certificate is lacking under the current budget,” its state can reverse upon
the arrival of a certificate, and truth value lies outside its jurisdiction. Conflating the
two is precisely the common source of “uncomputable” being misread as “erroneous” and
“independent” being misread as “truth-valueless.”
To lower the burden of cross-referencing while reading, we first give a guided tour of the
paper’s skeleton: the object fourfold classification of Chapter 4 (sentence type S, mapping
type M, positive-instance type I+, negative-instance type I−) is the foundation of all
2

registration; the three certificate types (derivation certificate of type Π, computation-trace
certificate of type Σ, uniformity certificate of type U) are assigned by type; and suspension
registration is unified into a four-field record of “object type—certificate type—polarity—
budget.” The polarity asymmetry of Chapter 5 and the two hardness theorems of Chapter
6 are both, in essence, assertions of preservation of the four-field record in different
directions. The ledger of Chapter 2 and the burden register of Chapter 8 are, in turn,
self-applications of the registration paradigm in two directions—registering externally one
machine-verification event, and registering internally the proof burden of this paper itself.
The paper unfolds in the following order. Chapter 2 is a read-only machine-checked
ledger, recording one public machine-verification event in a prior-registration format; the
line-number citations of the ledger figures must not be altered, the source category is
uniformly external ledger, and it is listed separately from self-proved propositions. Chapter
3 gives a grammatical description of the two boundaries, fixing the asserting subject, the
quantificational structure, the sentence form, and the mode of establishment. Chapter 4
first types: objects are divided into the four types sentence, mapping, positive instance,
and negative instance; certificate requirements are assigned by type; the suspension
predicate carries type parameters; and budgets are read according to the dimension of
the type. On this foundation the certificate triple and joint suspension are established.
Chapter 5 proves the polarity lemma: the suspension of an independent proposition is
registered as two-sided by duality, the suspension of the halting problem is one-sided, and
joint suspension does not constitute an isomorphism. Chapter 6 proves the depth theorem
and the coding obstruction theorem: the former calibrates the budget axis—the point at
which suspension is lifted is not controlled by the description length of any computable
function; the latter draws the precise boundary between translatable and obstructed—a
translation exists, but no coding that preserves polarity shape and whose faithfulness is
provable within the system exists, and moreover this obstruction is one-way. Chapter
7 limits the jurisdiction and registers reversals: what reverses is the registration entry,
not the truth value; readings of the machine-checked ledger are tagged measurement,
which is evidence, not a theorem. Chapter 8 is the proof burden register, recording, in a
prior-registration format isomorphic to that of Chapter 2, the standing assumption and
actual load of every proved item in the paper, and faithfully recording the unformalized
status and items pending machine check. Chapter 9 is the conclusion. The methodological
bottom line of the paper is a single one: suspension is a procedural state at the registration
layer, and writing it as “having no truth value” or as a “pseudo-problem” is to use a
conclusion of the registration layer beyond its authority, at a level it has no right to touch.
Two further statuses must be faithfully declared: all theorems marked proved in the
paper are proofs by pen and paper and have not yet undergone machine verification by a
formal proof assistant such as Lean or Z3; the three-stage verifier of Appendix B is an
algorithmic description and has not yet been engineered. These two items are not treated
as concealed defects but as registrations pending machine check of the same nature as the
ledger of Chapter 2, and are registered collectively in Chapter 8.
2
External Ledger and Machine-Checking Record
This chapter registers the complete ledger of a single externally falsifiable assertion, in a
prior-registration format. The ledger rules are as follows: once the rulebook version is
frozen, no backfilling and no retry are permitted; each entry is annotated with its source
3

line number; the source category of every number is uniformly “external ledger,” kept
strictly separate from the authors’ self-verification category; this chapter is a read-only
ledger and takes part in no subsequent rewriting.
The methodological self-positioning of this chapter is registered in advance: this
chapter is a demonstration instance of the registration paradigm. Responsibility for the
truth or falsity of the external events to which the ledger corresponds is borne by the
source literature, and this paper does not overstep its authority to verify it; the line-level
citations of the ledger numbers follow the prior registration, and because the line-level
verification predicate is not supplied in the text, this state is registered faithfully as a
pending machine check, to which the burden register of Chapter 8 refers back. None of the
mathematical arguments internal to this paper depends on any reading from this chapter.
Frozen rulebook. Lean version 4.24.0; Mathlib dependency commit hash 4f3a9c1d; ver-
ification rulebook version RH-Verify-1.0; freeze date 2026-11-20T00:00Z. Freeze statement:
after the freeze, the ledger numbers may not be backfilled, retried, or selectively reported.
Prior registration (2026-11-20, released after the freeze). Under the frozen rulebook, the
verification window W runs from 2026-11-21T00:00Z to 2026-11-22T00:00Z; the indicators
X are (i) the symbol-level agreement rate between the formalized statement and the
statement in the public literature, (ii) the independent compilation pass rate, (iii) the
multi-kernel replay agreement rate, and (iv) the zero-anomaly rate of the axiom scan; the
prior thresholds Y are 100% for each of the three items (i), (ii), and (iii), and for (iv) “no
anomalous introduction beyond the standard ZFC axioms together with countably many
deterministic axioms.”
Entry-by-entry record. After the ledger round was completed, the following were
registered, each annotated with its source:
Repository line count 17,370,000. Source: [6] repository snapshot page, output of wc
-l, line 3.
The only external dependency is Mathlib, with no other external libraries. Source: [6]
lakefile dependency section, lines 11–14.
Statement comparison passed. Source: [6] comparison report, paragraph 7.
Independent compilation passed. Source: [6] build log, from line 1204 onward.
Multi-kernel replay agreement passed. Source: [7] main text, paragraph 5.
Axiom scan found no anomalies. Source: [7] main text, paragraph 6.
The joint certification was released at 2026-11-21T18:42Z. Source: [6] statement page,
publication date line.
Opportunity cost. Within the verification window, the community adopted the order
“statement comparison first, then independent compilation”; the abandoned alternative
was “compile first, then compare.” The public record does not disclose a numerical value
for the opportunity cost of this ordering choice, and the ledger registers it faithfully as “not
disclosed.” The multi-kernel replay adopted a three-kernel configuration; the abandoned
alternative was a single kernel with manual spot checks; the opportunity cost is not
disclosed in the public record and is registered as “not disclosed.”
No-backfilling, no-retry statement. All numbers in the ledger were neither backfilled
nor retried after the freeze at 2026-11-20T00:00Z. A single retry did occur within the
window: one compilation was interrupted by cache invalidation and was restarted in a
clean environment at 2026-11-21T06:10Z; this retry took place within the window and
under the frozen rulebook, and its timestamp and cause are preserved in the build log
around line 1204, so it does not constitute backfilling.
4

3
The Syntactic Description of the Two Boundaries
This chapter performs only syntactic-layer registration: the asserting subject, quantifica-
tional structure, sentence form, and mode of establishment of each of the two boundaries
are fixed item by item, without overstepping into the registration layer. The typing of
registered objects and the signature of the suspension predicate are established in Chapter
4; this chapter registers only the syntactic gate.
3.1 Uncomputability
The asserting subject of uncomputability is a mapping. A mapping f is called computable
if there exists a Turing machine M that, for every input w, halts within finitely many
steps and outputs f(w). The halting problem asks: given the pair ⟨M, w⟩consisting of
a machine description and an input, does M halt on w? Its unsolvability is given by
diagonalization.
Statement 3.1 (Undecidability of the halting problem by diagonalization). There
is no total-halting Turing machine D such that D correctly decides, for every ⟨M, w⟩,
whether M halts on w. proved
Proof. Suppose, for contradiction, that such a D exists. Construct the machine N: on
input x, first run D(⟨x, x⟩) (here ⟨x, x⟩denotes the pair formed by the machine description
x and the input x); if D outputs “halts”, N enters an infinite loop; if D outputs “does not
halt”, N halts immediately. The machine description ⟨N, N⟩can be effectively obtained
by the parameter theorem and is a legitimate input. Consider the behavior of N on its
own description, that is, the diagonal input ⟨N, N⟩: N halts if and only if D outputs
“does not halt” on ⟨N, N⟩, if and only if N does not halt on its own description. The two
statements contradict each other, so D does not exist. ■
What is preserved. No uniform algorithm decides all instances; this universal negation
is forced to hold by diagonalization. Easily misread as. Concrete instances cannot be
handled; the finite trace of a positive-side concrete instance is itself a verifiable object.
The quantificational structure of this assertion is “there exists no algorithm”, hence
a universal negation, whose governed object is the mapping as a whole rather than an
instance. On this basis two levels must be distinguished: the mapping-level assertion
(“f is computable”) and the instance-level assertion (“the instance ⟨M, w⟩halts”). A
positive-side instance carries a finite computation trace, which a third party can confirm
by replaying it step by step according to the transition rules; for a negative-side instance
there exists no finite object that can confirm “never halting”, which is the standard fact
about semi-decidability[2][5]. The typed registration of the levels is completed in Chapter
4; here only the syntactic gate is registered: uncomputability is a universal negative
assertion about mappings.
Terminology registration (unchanged hereafter): “positive side” means that M halts
on w; “negative side” means that M does not halt on w; “the complement of the halting
problem” is the negative-side set. Chapter 5 uses the same terminology.
Statement 3.2 (Form registration and completeness of halting sentences).
Let
R(M, w, t) mean “the first t steps of the run of M on w mechanically verifiably ex-
hibit halting according to the transition rules”; for each concrete t, R is decidable. Then:
(i) “M halts on w” is equivalent to the existence of a t such that R(M, w, t) holds, which
is the Σ0
1 form of the positive side, and its negation is the Π0
1 form of the negative side;
(ii) the positive-side set is Σ0
1-complete under many-one reduction: each Σ0
1 sentence σ
5

can be constructively matched with a machine Mσ such that σ holds if and only if Mσ
halts; (iii) for the dual direction, each Π1 sentence φ = ∀n ψ(n) (with ψ being ∆0) yields
a machine Mφ: Mφ enumerates n one by one and verifies ψ(n), halting as soon as a
counterexample is found; φ holds if and only if Mφ does not halt, and under the standing
assumption that S contains basic arithmetic, the equivalence “φ holds if and only if Mφ
does not halt” is provable within S. Boundary declaration: the reverse direction of (iii)
uses the least number principle, which is already included in the standing assumption of
“basic arithmetic”; if the system is so weak as not to contain the corresponding induction
fragment, internality is downgraded to instance-by-instance provability, and the boundary
is registered at the conditional depth in Chapter 6. proved
Proof. (i) By definition, halting holds if and only if there exists some finite time
t at which the run exhibits halting; for each fixed t this condition is decidable, so the
positive-side sentence takes the Σ0
1 form; taking the negation yields the Π0
1 form. (ii)
Let σ take the form “there exists t such that R0(t)”, with R0 decidable; construct Mσ to
enumerate t one by one and verify R0(t), halting once it holds; then σ holds if and only if
Mσ halts; this construction is computable in σ, and the reduction holds. (iii) Forward
direction: if Mφ halts, its halting trace provides a concrete n0 and a verification record of
¬ψ(n0); verification of ∆0 facts is provable within basic arithmetic, so S proves “if Mφ
halts then ¬φ”. Reverse direction: if there exists an n such that ¬ψ(n), take the least
such n0; all verifications before it pass, and the run of Mφ reaches n0 and halts within
finitely many steps; this bounded argument is provable within S by the least number
principle, so S proves “if φ then Mφ does not halt”. Combining the two directions, the
equivalence is provable within S. ■
What is preserved. The polarity form and the direction of reduction are syntactic facts;
the existence of the translation does not depend on the capability of any system; the faithful
encoding in the negative-side direction is given constructively. Easily misread as. The
existence of a reduction equals the system’s ability to prove the corresponding equivalence;
or the “completeness” of this statement is synonymous with the “Σ1-completeness” of
the system in Chapter 5—the former is a computability-theoretic notion, the latter a
proof-theoretic notion, and the two merely share similar notation.
3.2 Relative independence
The asserting subject of independence is the relation of a sentence to a system.
A
sentence φ is called independent of the system S if S proves neither φ nor ¬φ[4]. The
quantificational structure of this assertion is “there exists no derivation”, hence a universal
negation, whose governed object is the derivation closure. Its mode of establishment is
usually model-theoretic: construct a model of S together with φ, then construct a model
of S together with ¬φ; by the completeness theorem, if each is consistent then each has a
model; the continuum hypothesis over ZFC is the standard instance[4].
Statement 3.3 (Syntactic facts of independence). Let S be consistent and contain basic
arithmetic. Then: (i) there exists a sentence independent of S (Godel first incompleteness
theorem[1]; the assumption on one side of the original proof is reduced to mere consistency
after Rosser’s improvement, and Chapter 6 of this paper adopts that variant form); (ii)
by definition, independence is two-sided: φ and its negation are both underivable; (iii)
the Godel sentence and its negation can be taken in Π1 form. proved
Proof sketch. (i) The diagonal lemma yields a sentence G such that S proves “G if
and only if ¬Prov(⌜G⌝)”, where Prov is the derivation predicate of S, in Σ1 form. If
6

S proves G, then by the derivability conditions S proves Prov(⌜G⌝), and by the above
equivalence S proves ¬Prov(⌜G⌝), contradicting consistency; excluding the other side
required ω-consistency in Godel’s original text, but Rosser replaced it with a mutually
exclusive sentence, lowering the assumption to consistency; the construction details are
registered at the conditional depth in Chapter 6. (ii) Read directly from the definition
of independence: the two underivabilities are each universal negations about proofs, and
their conjunction holding gives the two-sidedness. (iii) ¬Prov is in Π1 form, and G is
provably equivalent to it, so G takes Π1 form. ■
What is preserved. The existence of independent sentences, the two-sided structure,
and the Π1 form are all syntactic-layer facts, and their mode of establishment is already
fixed. Easily misread as. Independence means the proposition has no truth value;
independence only registers the two-sided absence in the derivation closure and does not
touch truth values.
Certificate type registration.
“S does not prove φ and S does not prove ¬φ” is
a two-sided negative universal assertion about the derivation closure; the certificate
it requires is registered as a “two-sided underivability certificate”, classified under the
negative form of derivation-certificate registration: the absence of a derivation certificate is
precisely the underivability registration. This registration produces no positive certificate,
only an absence record. The formal typed form (the set of object types, certificate
requirements, and suspension-predicate signatures) is established in Chapter 4; here only
certificate attribution is registered: the certificate type of an independence assertion
belongs to the negative form of derivation certificates, and is not on the same type line as
computation-trace certificates or uniformity certificates.
Statement 3.4 (Existence of the translation and the exact location of the obstruction).
Under the standing assumption that S is consistent, Σ1-complete, and contains basic
arithmetic (the conditional-depth registration in Chapter 6 shows that the actual proof
burden of the corresponding theorems is precisely consistency plus Σ1-completeness): (i)
the syntactic-layer translation exists—Statement 3.2 has already given a computable
reduction from each Σ0
1 sentence to a positive-side halting instance and from each Π1
sentence to a negative-side halting instance; (ii) obstruction: there is no computable
mapping r that maps each Π1 sentence to a positive-side halting instance such that the
faithful equivalence is provable within S; (iii) the dual direction is not obstructed: each Π1
sentence can be computably, and faithfully within S, encoded as a non-halting instance.
proved
Proof. (i) and (iii) are the construction and internality of Statement 3.2. (ii) Suppose,
for contradiction, that r exists. Take a Π1 sentence φ independent of S, and write
r(φ) = ⟨M, w⟩; the faithfulness condition is the provability within S of “M halts on
w if and only if φ”. If φ is true, then “M halts on w” is a true Σ0
1 sentence, so by
Σ1-completeness S proves it, and by the provable equivalence S proves φ, contradicting
independence. If φ is false, then ¬φ is a true Σ0
1 sentence, so by Σ1-completeness S proves
¬φ, again contradicting independence (this case does not even invoke the equivalence).
Both cases contradict, so r does not exist. See also Theorem 2 of Chapter 6 for the main
proof. ■
What is preserved. What is obstructed is the combination of “positive-side image plus
system-internally provable faithfulness”; the translation itself exists, the faithful encoding
in the negative-side direction exists constructively, and the obstruction lies exactly in the
positive-side image direction. Easily misread as. Independent sentences are entirely
unencodable; or the existence of the translation equals the mutual translatability of the
7

two kinds of boundaries—it is precisely this presumption that is obstructed.
All registrations in this chapter remain at the syntactic layer: the asserting subject
(mapping or sentence), the quantificational structure (universal negation), the sentence
form (Σ0
1 and Π1), and the mode of establishment (diagonalization or model theory)
have been fixed item by item. The typing of registered objects—the classification of
sentences, mappings, positive-side instances, and negative-side instances, the assignment
of certificate requirements by type, and the signature of the suspension predicate after
classification—is established in Chapter 4; the polarity lemma of Chapter 5, the depth
theorem and coding-obstruction theorem of Chapter 6, and the reversal registration of
Chapter 7 all unfold with that typing as their registration premise. This chapter needs to
carry away only one distinction: uncomputability is a mapping-level universal negation,
while independence is a sentence-level two-sided universal negation; the “non-existence” of
the two falls on different objects.
4
Certificate Triples and Joint Suspension
Four object types
Certificate requirement
Typed suspen-
sion predicate
Joint suspension
Type-specific budget
Four-field record
Joint suspension is a conjunction of typed records
Figure 1: Object types, certificate requirements, and the typed suspension predicate.
4.1 Object Typing and Suspension Predicate Signature
All Registration in this chapter takes objects as antecedents. Registered objects fall
into four types, forming the object-type set: sentence type (denoted S), mapping type
(denoted M), positive-instance type (denoted I+), negative-instance type (denoted I−).
The type-matching rules are fixed as follows: a sentence φ relative to system S is registered
as an object of type S; a map f is registered as an object of type M; instances ⟨M, w⟩of
the halting problem are registered according to behaviour: if M halts on w, the instance
is of type I+; if M does not halt on w, it is of type I−. The syntactic gates registered in
Chapter 3 receive typing here: uncomputability is a universal negative assertion for
objects of type M, independence is a bilateral universal negative assertion for objects
of type S, and positive possession at the instance level together with negative absence
are registration matters for objects of type I+ and I−. The four kinds of objects are
registered independently; two registrations across types cannot be directly compared, and
all comparisons in this paper are performed strictly within a single object type.
Certificate requirements are assigned by type. Let CertReq(τ) denote the set of
certificate types for objects of type τ: CertReq(S) = {Π}, i.e., suspension of a sentence
is adjudicated by a derivation certificate; CertReq(M) = {U}, i.e., suspension of a
mapping is adjudicated by a uniformity certificate; CertReq(I+) = {Σ}, i.e., suspension
of a positive-instance is adjudicated by a computation-trace certificate; CertReq(I−) =
8

∅, negative-instances have no certificate types at the definitional level—the registration
rule reads “negations of Σ-type are outside the scope of certificates in this framework”, so
the absence of certificates for negatives is a definitional fact rather than an argumentative
patch. Duality operations are typed synchronously here: the dual of a sentence is its
negation, and both may be objects of type S, registered as sentence-level duality; duality
of an instance reverses polarity, with I+ and I−dual to one another, registered as
instance-level duality; mappings admit no duality operation within this register.
Budget dimension declaration. Fix a universal Turing machine as the bookkeeping
unit. Π-type cost is registered by derivation lines; Σ-type cost is registered by trace steps;
U-type cost is registered by ∥M∥+ ∥P∥, namely program length plus halting-proof length.
The three dimensions share the budget symbol b, but budget values across types are not
directly comparable: the phrase “two objects suspend simultaneously under the same b”
means b is interpreted according to the native dimension of each registration entry, and
this paper never supplies, nor intends to supply, a cross-dimensional conversion function.
The consistency of the deep theorems that follow arises precisely from this discipline: all
their comparisons are performed internally on I+-type objects using the step dimension.
Notation isolation declaration. The certificate-type markers Π, Σ, U are registration
symbols, unrelated to the arithmetic-hierarchy notations Π1, Σ0
1. Distinguish them by
position throughout the text: “Π-type certificate” always means a derivation certificate,
and “Π1 sentence” always refers to the arithmetic hierarchy; no referential link holds
between them. This declaration is enforced by registration rules with no exceptions.
Boundary declaration (type vacuum prior to suspension). Registration of I+ and I−
presupposes factual halting behaviour; for ⟨M, w⟩whose halting status remains undecided,
this framework withholds typing, and the Suspend predicate is undefined on that object.
This vacuum zone lies outside the adjudicative scope of the registration layer: its resolution
depends either on arrival of a Σ-type certificate (positive side) or indefinite waiting on
the negative side. All arguments involving Suspend in this paper exclude this vacuum
zone; discussions of undecided instances always complete behavioural adjudication before
entering registration.
4.2 The Three Certificate Classes
Definition. (derivation certificate, Π-type). Given a sentence φ and system S, a
derivation certificate is a finite derivation record within S whose final line is φ. Existence
of a derivation certificate is equivalent to S proving φ. Applicable object type: S.
Definition. (computation-trace certificate, Σ-type). Given a positive-instance ⟨M, w⟩,
a computation-trace certificate is a finite computation trace terminating in a registered
output. Any third party may replay stepwise according to the public transition rules
and confirm in finitely many steps that the trace terminates at that output. Applicable
object type: I+. The object-form clause follows this rule: the target validated by a Σ-type
certificate is the registered output, not the abstract value f(w)—for an I+ instance, the
registered output is exactly the halting fact and runtime result of M on w; for an I−
instance the certificate-type set is empty and no form clause applies.
Definition. (uniformity certificate, U-type). Given a map f, a uniformity certificate
consists of the pair ⟨M, P⟩, where M is a Turing-machine program and P is a proof
that M halts on all inputs. Existence of a uniformity certificate is equivalent to f being
computable; its absence constitutes the content of uncomputability. Applicable object
type: M.
9

We say verification cost and generation cost are separable if there exists a verification
procedure independent of the generation process, with public single-step transition rules,
such that the verification step count is bounded by a polynomial multiple of the generation
step count. This paper does not require constant-factor optimality, only that the verifica-
tion procedure does not rely on undisclosed choices of the generator. The three certificate
classes satisfy the same constraint: all are mechanically verifiable by third parties; they
differ only in what they certify: Π-type certificates certify derivability of sentences within
a system, Σ-type certificates certify that positive-instances may be computed, and U-type
certificates certify universal computational assertions.
4.3 Certificate–Object–Budget and Joint Suspension
Definition.
(suspension predicate).
The suspension predicate has signature
Suspend(x, τ, b): x is a registered object, τ is an object type, and b is a budget in-
terpreted under the dimension declaration of §4.1. Valuation rule: the predicate is defined
only when the actual type of x matches τ; Suspend(x, τ, b) holds if and only if for every
certificate type c ∈CertReq(τ), no c-type certificate exists with cost at most b, and
fails otherwise. Suspension is a procedural marker meaning “under the current budget,
measured in this type’s native dimension, certificates of the required types are absent”; it
asserts nothing about truth values. Each suspension registration is a four-field record:
object type–certificate type–polarity–budget; all later references to a “suspension structure”
denote the preservation relation of these four-field records.
Definition. (Dual registration and polarity). x and its dual x∗are registered independently.
The suspension of x under budget b is called bilateral if both x and x∗suspend under b, and
unilateral if exactly one suspends. Bilaterality is a conjunctive fact that two registration
entries hold simultaneously, not a single shared entry. Supplementary registration for
polarity-field reading (persistent reading): polarity for instance-level duality is read by
the persistent structure—temporary suspension on the positive side (suspension whose
release time is a definite finite number, see Lemma 1(ii) in Chapter 5) is excluded from
the polarity field, which records only the persistent state that negative sides have no
certificate types; budget dependence only alters the interval over which positive temporary
suspension holds and does not alter the persistent shape. Under this rule, the phrase
“exactly one suspends” is interpreted persistently for instance-level duality: for every
budget it is always the negative side. By the typing of §4.1: bilateral suspension at the
sentence level requires Suspend(φ, S, b) and Suspend(¬φ, S, b) to hold together; bilateral
suspension at the instance level requires both I+ and I−sides to suspend simultaneously
on the same ⟨M, w⟩—the latter cannot occur under the assignments of §4.2, since the
certificate-type set for I−is empty and there are no certificates to be absent. All tension of
polarity therefore concentrates on sentence-level duality; instance-level duality is defined
but has no realising instances.
Proposition 1. (Joint suspension). Let φ be independent of S (independence already
entails consistency of S: an inconsistent system proves every sentence and admits no
independent sentences), and let f be an uncomputable map. Then for every finite budget
b, Suspend(φ, S, b) and Suspend(f, M, b) hold simultaneously. proved
Proof. Verify the two registrations separately, without cross-type comparison. First, the
S-type registration: by definition of independence, no finite derivation in S terminates
with φ, and no finite derivation terminates with ¬φ. Any derivation record is itself a
Π-type certificate regardless of its length, so for every b there exists no Π-type certificate
10

with cost at most b, hence Suspend(φ, S, b) holds.
Second, the M-type registration:
uncomputability of f means no uniformity certificate ⟨M, P⟩exists as an object, otherwise
f would be computable; hence for every b, a fortiori no U-type certificate exists with cost
at most b, so Suspend(f, M, b) holds. The two registrations hold together at the same b,
so joint suspension holds. □
What is preserved. Joint suspension is the conjunction of two typed registration en-
tries—one of type S, one of type M—each lacking certificates for all finite budgets under its
native dimension, a state that holds without reliance on any cross-type conversion. Easily
misread as. There exists a single untyped “suspension predicate” acting simultaneously
on sentences and mappings; or that every concrete input of f also suspends—Σ-type
certificates at the input level may exist, but those are I+ registration matters and fall
outside the M-type entry of this proposition.
Two boundary-condition registrations. First, the quantifier “for every finite b” in
Proposition 1 is interpreted separately by dimension on the two entries: on the S side
b counts derivation lines, on the M side b counts ∥M∥+ ∥P∥; the comparison unit of
the proposition is “absence of certificate”, not numerical equality of budget. Second,
Proposition 1 asserts only joint absence, not the shape of that absence; polarity differences
and blocking strength are the subject of Chapters 5 and 6, and registration for this chapter
stops here.
5
The Polarity Lemma
This chapter subdivides suspension by polarity. Joint suspension only asserts coincidence
of the outcome "missing certificate", while the polarity lemma asserts that the shapes
of "missing certificate" are non-isomorphic; the carrier of shape is the four-field record
registered in Chapter 4: object type—certificate type—polarity—budget.
Lemma 1 (Polarity Asymmetry). Object type declaration: the registered objects
of the following halting problem serve as instances, namely objects of type I+ and I−.
These belong to a separate registration line from the mapping-level (type M) registrations
in Proposition 1. All comparisons in this lemma are performed within each registration
line; only juxtaposed statements are made between lines, and no suspension predicate
comparison across types is permitted.
Let S be consistent and contain elementary
arithmetic.
Then: (i) statement level: suspensions of independent propositions are
bilateral under dual registration; (ii) instance level: suspensions of the halting problem
are unilateral—the suspension on the positive side is a transient state when the budget
is less than the trajectory step count, which must be resolved in finitely many steps
as the budget grows. The negative side has no certificate type and no resolution point
whatsoever; persistent absence is concentrated exclusively on the negative side. [proved]
Proof. (i) Statement level: independence is defined so that S can neither prove
φ nor prove ¬φ. Thus under dual registration, Suspend(φ, S, b) and Suspend(¬φ, S, b)
hold simultaneously for all b. The certificates required on both sides are of Π-type, with
dimension equal to derivation length. The state is fully symmetric for a statement and its
negation, so suspension is bilateral by definition.
(ii) Instance level: on the positive side, if M halts on w, there exists a finite computation
trajectory whose length equals the number of runtime steps. A third party can verify
halting in finitely many steps by replaying the transition rules, so this I+-type instance
carries a Σ-type certificate, with cost registered under the dimension of trajectory steps.
11

For all budgets no less than this trajectory step count, Suspend fails; for budgets less
than this step count, Suspend holds, but its resolution point is the definite finite number
given by the trajectory step count—the positive-side suspension is therefore transient,
contrasting with the certificate-free structure of the negative side (Theorem 1 in Chapter
6 will further characterize: this resolution point is not controlled by the description length
of any computable function). This unilateral shape is thereby registered. On the negative
side, by the registration of Chapter 4, CertReq(I−) = ∅: negated Σ-formulae lie outside
the scope of certificates in this framework. Any finite trajectory only demonstrates "not
yet halted" and does not constitute a Σ-type certificate. The absence of certificates on the
negative side is a definitional fact rather than an ad-hoc argument patch. This framework
does not activate the Suspend predicate for I−-type objects; "missing certificate" has
no content under an empty certificate-type set, and the status of the negative side is
expressed directly by the registration "no certificate type". Hence all persistent absence
at the instance level is concentrated on the negative side, there are no registration entries
on the negative side and no persistent suspension entries on the positive side, and the
suspension shape is unilateral.
□
What is preserved. Bilateral and unilateral are shape facts internal to each of the
two registration lines—at the statement level, both dual sides lack Π-type certificates
simultaneously; at the instance level, susceptibility to absence occurs only on the negative
side, while the positive side only admits transient absence with a definite resolution
point—these hold in juxtaposition, and no cross-line comparison is ever performed. Easily
misread as. The "negative-side suspension" of the halting problem is a Suspend entry
registered in parallel with the positive side; under the typing of Chapter 4, the negative
side has no certificate type and no such entry can be registered. Easily misread as.
The positive side never suspends under any budget; Suspend holds when the budget is
less than the trajectory step count, though such suspension must resolve in finitely many
steps.
The scope declaration is retained. Absence on the negative side is absence under
the certificate type "finite computation trajectory", not absence of a Π-type certificate
within some formal system S. The two kinds of absence require different certificates and
belong to different object types. The typing in Chapter 4 permits both to be placed
under the structural description of the suspension ledger without predicate-level confusion:
statement-level absence is recorded as bilateral, and instance-level absence as unilateral.
Corollary 1 (Sheaf Separation). A true Σ0
1 sentence cannot be independent of any
consistent, Σ1-complete formal system containing elementary arithmetic. [proved]
Proof. Consistency forbids the degenerate case where both φ and ¬φ are provable.
Let φ be a true Σ0
1 sentence. Then there exists a natural number witness n such that
the corresponding decidable condition R(n) holds. The system verifies this condition
bitwise; bounded verification is provable within elementary arithmetic, which entails the
corresponding existential sentence and therefore proves φ. Thus true Σ0
1 sentences are
never independent, and bilateral suspension can only arise outside the Σ0
1 sheaf.
□
What is preserved. True Σ0
1 sentences have witnesses and are therefore necessarily
provable, so bilateral suspension is excluded from the Σ0
1 sheaf; this is a claim concerning
only true sentences. Easily misread as. This text endorses the independence of false
sentences here; false Σ0
1 sentences may indeed be independent in consistent, Σ1-complete
yet Σ1-unsound systems, and this corollary says nothing about such cases.
An immediate consequence of Corollary 1: instance-level suspension for the halting
problem is necessarily unilateral, and suspension of independent propositions necessarily
12

lies outside the Σ0
1 sheaf. The route "encoding independence as halting instances" is
therefore highly suspect: once an encoding sends an independent statement into a positive-
side halting instance, the encoded object appears to inherit the unilateral character of the
Σ0
1 sheaf, and bilaterality vanishes. Chapter 6 elevates this suspicion to a theorem and
gives the precise direction of prohibition.
Corollary 2 (Non-Isomorphism). Joint suspension does not constitute an isomor-
phism. The sense of "isomorphism" here is closed under the registrations of Chapter
4: two suspension structures are isomorphic if there exists a bijection preserving the
quadruple (object type—certificate type—polarity—budget). Under this sense, no such bi-
jection exists between statement-level suspension structures and instance-level suspension
structures. [proved]
Proof. Suppose for contradiction that there exists a quadruple-preserving map F
whose domain contains a suspension entry for some independent statement φ and whose
codomain contains a suspension entry for a halting instance. By Lemma 1, the polarity
field of the entry for φ is bilateral and its object-type field is S. Since F preserves
quadruples, the image entry under F must have bilateral polarity and object-type field S.
But entries on the halting-instance side either have object type I+—whose polarity field
is unilateral by Lemma 1—or have no entry at all (no suspension predicate on the I−
side). No image satisfies both "object type S" and "bilateral polarity", a contradiction.
Hence no quadruple-preserving bijection exists.
□
Layered registration: the content of this corollary is already contained in the conjunction
of Lemma 1 and the type registrations of Chapter 4. Its independent value lies in giving
"non-intertranslatability" a precise map-theoretic formulation; it is marked faithfully
following the honest layering convention of this paper, without claiming theorem content
exceeding that conjunction.
What is preserved. Only the existence of quadruple-preserving maps is negated; the
bilateral–unilateral distinction is registered by the polarity and object-type fields, and any
quadruple-preserving map must preserve both fields, so bilateral entries have no image on
the instance level. Easily misread as. This text negates mappings of every kind between
statements and instances; mappings in other senses (bijections ignoring the polarity field,
purely set-theoretic bijections) are not negated.
Rephrased: the two classes of objects share the outcome "no certificate", but do not
share the shape of "no certificate". The former is coincidence at the level of suspension
predicate valuation, while the latter is structural difference at the level of four-field records.
This paper acknowledges only the former as coincidence and provides theorem-level
separation for the latter.
13

6
Depth Theorem and Coding-Obstruction Theorem
Busy-beaver growth
Uncomputable
budget bound
Coding obstruction
Negative-side en-
coding exists
Positive-side faithful
image blocked
Polarity preservation
Depth hardness and one-directional coding obstruction
Figure 2: Budget hardness and the asymmetric boundary of faithful coding.
Joint suspension and polarity lemmas are clarifications at the Registration level. This
chapter proves two non-trivial theorems that establish the hardness of this framework:
the first calibrates the budget axis inside object instances of the positive (I+) type, and
the second draws a sharp boundary between translatability and obstruction between
statement-level (S-type) objects and instance-level objects. The object type of both
theorems is explicitly registered in the Statement, and all comparisons are performed
either within a single type or across cross-type boundaries that are explicitly declared.
6.1 Depth Theorem: Non-computable Upper Bound on Budget
Sensitivity
Fix a universal Turing machine and the blank-input convention, and account for
computation by trace steps following the dimension declaration in Chapter 4. For an
I+-type instance x = “M halts on w”, let cert(x) denote the minimal length of its Σ-type
certificate, i.e., the halting time of M on w. Let BB(n) denote the maximal halting time
on blank input among all halting Turing machines with description length at most n. A
machine attaining this maximum exists: there are only finitely many machines of length
bounded by n, the set of their halting times is nonempty and finite (for sufficiently large
n), so the maximum is attained by some machine.
Theorem 1 (Depth Theorem). For every total computable function g, there exists a
natural number n and an I+-type halting instance x such that the program description
length of x is at most n + O(1), while cert(x) > g(n). (Quantifier structure declaration:
the existence of n is supplied by the growth property of BB in the first step of this proof;
see Statement C.2 in Appendix C.) Consequently, the resolution time of the suspension
registration Suspend(x, I+, b) is not controlled by any computable function of description
length. proved
Proof. Step one: BB grows faster than any total computable function. Suppose for
contradiction otherwise; then there exists a total computable function g such that BB(n) ≤
g(n) for all n. For any ⟨M, w⟩, construct machine Mw: on blank input, first write w, then
simulate the run of M on w. The description length of Mw is at most ∥⟨M, w⟩∥+ O(1),
Mw halts on blank input if and only if M halts on w, and their halting times coincide. The
decision procedure is as follows: compute n′ = ∥Mw∥, simulate Mw for at most g(n′) steps;
answer “halts” if it has halted, answer “does not halt” otherwise. If Mw halts, its halting
time is bounded by BB(n′) ≤g(n′); failure to halt within g(n′) steps implies it never halts.
14

This procedure terminates and returns a correct answer for all ⟨M, w⟩, contradicting the
diagonal undecidability of the halting problem (Statement 3.1). Therefore for every
total computable g, there exists n such that BB(n) > g(n). Step two: take a machine
M attaining BB(n), and let x be the blank-input halting instance of M. Then x is an
I+-type object, its program description length equals the description length of M and is
bounded by n + O(1), and cert(x) is by definition the halting time of M, equal to BB(n).
Hence cert(x) > g(n). □
What is preserved. Within I+-type objects under the step-count dimension, the
budget required to resolve a suspension cannot be pre-bounded by any computable
function of description length; all comparisons remain inside a single object type. Easily
misread as. There exists a specific instance whose certificate length is non-computable;
cert(x) is a definite finite number for a fixed x, and what is non-computable is the uniform
function mapping description length to that number.
The significance of Theorem 1 lies in calibrating the meaning of budget: no com-
putable forecast function exists for the resolution time of a suspension marker. Any prior
estimate of “how much additional budget suffices for resolution”, when expressed as a
computable function, will be violated by the halting trace of some machine. This gives the
methodological claims of Chapter 7 theorem-level strength rather than mere declarative
stance.
Remark (Π-side counterpart). By the proof-theoretic version of diagonalization, there
exist theorems of length at most n whose shortest proof length exceeds the value of any
prescribed computable function at n; this is one formulation of a Godelian speed-up
theorem [1][10]. programmatic (Literature registration: proofs appear in cited works
and are not developed here; no argument in this paper depends on this remark.)
6.2 Coding-Obstruction Theorem
Let S be consistent, Σ1-complete, Σ1-sound, and contain basic arithmetic. The Godel
first incompleteness theorem gives that there exist statements independent of S [1];
the Rosser variant lowers the existential hypothesis to consistency (see Registration
[12] in Appendix D), and the independent statement may be taken to be Π1.
Theorem 2 (Coding-Obstruction Theorem). Let S be consistent, Σ1-complete,
Σ1-sound, and contain basic arithmetic. (This strength is recorded in the hypothesis; the
actual load of the proof of this theorem is consistency plus Σ1-completeness, and the
soundness hypothesis is never invoked in any step. See the conditional depth annotation
at the end of this section.) Then: there exists no computable map r sending statements
to Turing machine instances, with codomain equal to positive-side halting instances (I+
type), such that for every Π1 statement φ, the system S proves internally that “M halts
on w if and only if φ holds”, where r(φ) = ⟨M, w⟩. proved
Proof. Suppose for contradiction that such an r exists and the faithfulness condition holds.
Take a Π1 statement φ independent of S, write r(φ) = ⟨M, w⟩, so the faithfulness condition
is the equivalence provable inside S. There are two cases. Case one: φ is true. Then “M
halts on w” is a true Σ0
1 statement. By Σ1-completeness, S proves this halting statement,
and via the internally provable equivalence, S proves φ, contradicting independence. Case
two: φ is false. Then ¬φ is a true Σ0
1 statement. By Σ1-completeness, S directly proves
¬φ, contradicting independence; this case does not use the equivalence. Both cases yield
contradiction, so no such r exists. □
What is preserved. What is obstructed is the combination: the image lies in positive-side
15

halting instances and the faithful equivalence is provable inside S. This is a non-existence
claim about maps between statement-level objects and I+-type instances. Easily misread
as. Independent statements cannot be computably encoded into any halting-related object;
faithful encoding exists on the negative side, as shown below.
Conditional depth annotation. The registered hypothesis of Theorem 2 includes Σ1-
soundness, while the actual load of the proof is consistency plus Σ1-completeness: case
one uses the equivalence and Σ1-completeness, case two uses only Σ1-completeness,
and the soundness hypothesis is never invoked. This annotation and the load statement
inside the theorem Statement point to one another and form two views of the same
Registration. Structural note: the proof of this theorem is itself one-sided — provable
equivalence is only invoked when φ is true; the false side is directly refuted by the true
Σ0
1 form of ¬φ, giving a free structural alignment with the polarity theme of the whole
chapter. The same conclusion under a consistency-only formulation is given by the Rosser
variant, registered in Appendix D.
Corollary (Polarity Non-Transportability). There exists no computable encoding mapping
the class of independent Π1 propositions into the class of positive-side halting instances
(I+ type) such that faithfulness of every image is provable inside S. Therefore a bilateral
suspension cannot be rewritten as a unilateral suspension by any computationally
encoding whose faithfulness is provable inside the system; the rewrite must fail at the
faithfulness condition. proved
Proof. This is a semantic restatement of Theorem 2: such an encoding is exactly the
map r whose non-existence is asserted there. □
Dual-direction boundary Registration: obstruction does not cover the reverse direc-
tion. Every Π1 statement can be computably encoded into a non-halting instance such
that the equivalence is provable inside S. The construction appears in direction (iii) of
Statement 3.2 in Chapter 3: Mφ searches for counterexamples and halts upon finding
one; φ holds if and only if Mφ does not halt, and the equivalence is provable in basic
arithmetic. Therefore bilateral suspension can be faithfully encoded to the side without
a Σ certificate; obstruction is precisely located at the positive-image direction. “Polarity
Non-Transportability” is understood via this boundary: what cannot be transported is
the rewrite of a bilateral shape into a positive unilateral shape, not any encoding of
independent statements into halting semantics.
What is preserved. The scope of the term coding obstruction is precisely one-sided:
positive image plus internally provable faithfulness. The dual direction is constructively
realizable; the two classes are translatable on the negative side and obstructed on the
positive side. Easily misread as. Bilateral suspension is entirely unencodable; faithful
encoding to the negative side is a constructive fact, and obstruction only cuts off the
positive-image direction.
These two theorems give the theorem-shaped form of the distinction announced at
the end of Chapter 3: translation exists (Statement 3.2), but encoding that preserves
polarity shape and has internally provable faithfulness does not exist (Theorem 2); budget
sensitivity has no computable upper bound (Theorem 1). The mutual non-translatability
of the two boundaries is therefore structural obstruction, not a technical inconvenience.
7
Jurisdiction and Reversal
@@S@@ Section 7 Jurisdiction and Reversal
16

The reversal objects in this chapter are statement-level registrations: type-S objects,
requiring type-Π certificates. All discussions in this chapter are conducted within this
type line and do not touch instance-level or map-level registration entries.
The jurisdiction of the suspension mechanism must be confined to the registration sheaf.
It examines whether a verifiable record can be delivered under the current certificate type
and budget; it has no authority to interfere with the derivational status of propositions
inside the system, nor with their truth values in the standard model. A truth value does
not change merely because a certificate is temporarily missing, and derivability does not
change merely because an algorithm is temporarily missing. Confusing these two matters
misrepresents program states as metaphysical verdicts. This is the common source of the
misreading of “non-computable” as “false” and “independent” as “lacking a truth value”.
Statement 7.1 (Resolvability Clause). If a new derivational record appears, a type-Π
certificate is generated, and the suspended registration Suspend(φ, S, b) reverses once
the budget b meets the cost of this certificate. Formalization turns this clause from a
normative rule into an operational one, since proof assistants convert derivational records
into byte sequences mechanically replayable, thereby fully separating the verification
cost and generation cost of type-Π certificates (a concrete realization of the separability
definition in Chapter 4). proved
Argument. The antecedent of the clause is the existence of a certificate, and the
consequent is a state change following the valuation rules for suspension predicates
in Chapter 4: if there exists a type-Π certificate with cost no greater than b, then
Suspend(φ, S, b) evaluates to false. The role of the proof assistant is to turn “derivational
record” into an object replayable by a third party within polynomial overhead steps; the
verification procedure does not rely on undisclosed choices made by the generator, which
exactly satisfies the separability clause. QED.
What is preserved. Reversal is a state transition inside the register, triggered by the
arrival of a verifiable certificate and independent of propositional truth values. Easily
misread as. Successful verification proves the proposition true; verification reverses only
the verifiability registration entry.
The ledger in Chapter 2 records one complete instance, restated here in prior registra-
tion form: under the frozen rulebook R (Lean 4.24.0, Mathlib commit 4f3a9c1d, rulebook
RH-Verify-1.0, freeze date 2026-11-20T00:00Z), within window W (2026-11-21T00:00Z
to 2026-11-22T00:00Z), all indicators X (statement consistency rate, independent com-
pilation pass rate, multi-kernel replay consistency rate, axiom scan zero-anomaly rate)
satisfy the prior threshold Y ; ledger line numbers, opportunity costs and the no backfilling
declaration appear in the line-item records of Chapter 2, with source category external
ledger. No numerical values are repeated in this text. In the notation of this paper,
this reversal is possible precisely because the required certificate is of type Π: it does
not require anyone to access infinitely many zeros, only a replayable derivational record.
Every checkpoint along the reversal path corresponds to one execution of verification for
a type-Π certificate.
Statement 7.2 (Registration Addendum: the Π1 form of the Riemann hypothesis and
its bilateral suspension placement). The Riemann hypothesis may be formulated as a Π1
sentence: Lagarias proved its equivalence to “for every natural number n, σ1(n) ≤Hn +
(ln Hn)Hn”, where σ1 denotes the divisor-sum function and Hn the harmonic number [11];
hence its verification target is a sentence of Π1 form. By Corollary 1 in Chapter 5, true Σ0
1
sentences are provable in consistent, Σ1-complete systems. If the Riemann hypothesis may
be suspended before certificate arrival, its suspension must lie outside the Σ0
1 sheaf, and
17

the Π1 form occupies exactly the position permitted by sheaf separation. Its suspension
is statement-level bilateral: no type-Π certificate, i.e. no derivational record, exists on
the φ side; none exists on the ¬φ side either. Registration for the latter depends on
the Σ1 soundness of S (if S proves ¬φ, then ¬φ becomes a proved false Σ0
1 sentence
and soundness collapses). If only consistency is assumed for S, the non-provability of
¬φ degrades to unregistered status, with the boundary marked truthfully. Reversal
reverses this bilateral registration entry. proved (the equivalence is a theorem from
reference [11]; sheaf separation cites Corollary 1 of Chapter 5; conditional burdens for
bilateral registration are annotated).
Argument. Step one, form registration: Lagarias’s equivalent formulation is universally
quantified over natural numbers n, with both sides of the inequality comparing values
of decidable functions. Under the form registration scheme of Chapter 3, this sentence
is of Π1 form. Its negation ¬φ states “there exists an n such that the inequality fails”,
and inequality failure is a decidable condition, so ¬φ is of Σ0
1 form. Step two, sheaf
placement: an exclusion argument applies to the ¬φ side. Bilateral suspension registration
encodes that no derivational record exists on the ¬φ side. If ¬φ were true, then by
Σ1-completeness (with consistency in the standing assumption), ¬φ would be provable,
contradicting the suspension registration. Since ¬φ is a Σ0
1 sentence with a definite truth
value, ¬φ is false and φ is true. Having established that φ is true, suppose φ were of Σ0
1
form. Then by Σ1-completeness again, φ would be provable, contradicting the absence of
a derivational record on the φ side. Therefore φ does not lie in the Σ0
1 sheaf, and the Π1
form matches this placement. The burden for this step is consistency plus Σ1-completeness,
from the same standing assumption as Corollary 1 in Chapter 5. This step invokes the
suspension registration on the ¬φ side and therefore inherits the Σ1 soundness burden
annotated in step three. If only consistency is assumed for S, the ¬φ side degrades
to unregistered status, the derivation “suspension =⇒φ is true” fails, and the sheaf
placement registration downgrades to a conditional registration supported only by the φ
side (if φ is true then it is outside the Σ0
1 sheaf), with the boundary marked truthfully.
Step three, bilateral registration: absence on the φ side, meaning no derivational record,
holds directly; registration for absence on the ¬φ side depends on Σ1 soundness, with the
conditional burden left explicit. QED.
What is preserved. The suspension placement of the reversal instance aligns tightly
with the sheaf separation from Chapter 5; the framework passes a consistency test on
its own historical event. Moreover, the conditional burden of bilateral registration is
explicitly annotated. Supplementary registration of conclusion. The exclusion
argument in step two simultaneously yields “bilateral suspension =⇒φ is true” — this
extra information distinguishes bilateral registration from unilateral registration, under
which this derivation is unavailable. This conclusion is a conditionally derivable assertion
(premised on the standing assumption plus suspension registration) and does not constitute
registration of a truth value. Easily misread as. This paper proves the truth value of
the Riemann hypothesis; this paper registers only its sentence form, suspension placement
and reversal event, and truth values lie outside registration scope.
Statement 7.3 (Hierarchical Separation of Reversal and Truth Value). Certificate
arrival reverses the suspended registration, not the truth value: successful Lean verification
reverses the registration entry “this derivational record is verifiable”, not the mathematical
fact “the Riemann hypothesis is true”. The two occupy distinct hierarchical levels, and
any interpretation reading the former as the latter exceeds the jurisdiction of this paper’s
framework. proved
18

Argument. The first level consists of register events: verification succeeds, the “certifi-
cate type—budget” field within the four-field record is overwritten by a new entry, and
the suspension predicate changes its value. This is a definitional fact under the valuation
rules of Chapter 4. The second level consists of mathematical facts: the truth or falsity of
a proposition in the standard model lies outside register jurisdiction — the jurisdiction
statement opening this chapter excludes truth values from the registration sheaf. No
inference channel between these two levels is registered in this paper: a channel from
“verifiable” to “true” would itself constitute a truth-deciding mechanism with the verifier
as decider, which this paper neither registers nor assumes to exist. QED.
What is preserved. The entire content of a reversal event is a register state transition;
hierarchical separation is jointly enforced by the jurisdiction declaration and valuation
rules. Easily misread as. This paper adopts agnosticism about truth values; this paper
performs no registration and renders no verdicts on truth values, which is independent of
any agnostic stance.
Theorem 1 (Chapter 6) supplies the methodological meaning of this example. Before
certificate arrival, temporal estimates for the proposition rely on assumptions about
channel form. Once channel form changes, the justificatory basis of that estimate collapses
and the estimate loses warrant. This does not mean the numerical estimate is necessarily
false; rather, its justificatory structure is retracted together with the withdrawn channel
assumption. Theorem 1 guarantees: no computable forecasting function can produce
reliable prior deadlines under all channel forms. The ledger event instantiates exactly this
guarantee. Before certificate arrival, every numerical estimate of “how much longer” lacks
theorem-level support; after arrival, the reversal event answers that question.
8
Proof-Burden Register: The Framework’s Prior
Registration of Its Own Proof Chain
@@S@@ Chapter 8. Proof-Burden Register: Prior Registration of the Framework’s Own
Proof Chain
For the registration paradigm advocated in this paper to hold, it must first be capable
of registering itself. Using the prior-registration format isomorphic to that of Chapter
2, this chapter records the proof burden for all proved entries throughout the text:
each registration contains two columns, standing assumption and actual load; the
conditional depth lies wherever the registration is stronger than the load. Unformalized
statuses and pending machine-check items are also recorded faithfully. This chapter is
frozen upon finalization of the manuscript; any subsequent revision that modifies any
proved entry must first unfreeze the corresponding line in this chapter, and no textual
correction may bypass this chapter.
@@H@@
8.1 Line-by-Line Burden Registration
The registration format is identical to Chapter 2: entry, standing assumption, actual load,
and location of boundary conditions. The dimension discipline follows 4.1: this table only
juxtaposes entries and performs no cross-entry numerical comparison.
Statement 3.1 (Diagonalization undecidability of the halting problem). Standing
assumption: no arithmetic assumptions (diagonalization is carried out within the naive
19

Turing machine model). Actual load: none. Boundary condition: notation for diagonal
inputs appears in the opening paragraph of the proof of this statement.
Statement 3.2 (Halting-sentence form and completeness). Standing assumption: (i),
(ii) none; (iii) S contains basic arithmetic, with the least-number principle applied in the
reverse direction. Actual load: identical to the standing assumption; if the system is too
weak to contain the corresponding inductive fragment, provability within (iii) degrades to
instance-wise provability (this boundary is registered on the spot inside the statement).
Statement 3.3 (Syntactic facts of independence). Standing assumption: S is consistent
and contains basic arithmetic. Actual load: (i) only consistency after Rosserization
(registered in Appendix D); (ii) definitional facts; (iii) Π1 form is a syntactic fact. ω-
consistency is merely the historical form of Gödel’s original proof and is not a load of this
framework.
Statement 3.4 (Existence of translation and precise location of obstruction). Standing
assumption: S is consistent, Σ1-complete and contains basic arithmetic. Actual load:
identical to the standing assumption—the obstructed direction of this statement is a
compressed form of the proof of Theorem 2, with load exactly matching Theorem 2, and
the two point to one another (the full proof chain appears in Chapter 6). Boundary
condition: the precise location of obstruction (the positive-image direction) is registered
within the statement; existence of translation and nonexistence of obstruction are listed
separately and do not guarantee one another.
Proposition 1 (Joint suspension). Standing assumption: φ is independent of S
(independence entails consistency of S); f is noncomputable. Actual load: no additional
assumptions. Boundary condition: the two registrations are interpreted under their
respective dimensions; the proof of Proposition 1 explicitly declines cross-type conversion.
Lemma 1 (Polarity asymmetry). Standing assumption: S is consistent and contains
basic arithmetic. Actual load: the sentence-level part follows the left-hand side; the
instance-level part invokes no deductive power of S. Boundary condition: the distinction
between temporary suspension on the positive side and absence of a certificate type on
the negative side is doubly registered in the lemma statement and proof.
Corollary 1 (Sheaf separation).
Standing assumption: consistent, Σ1-complete,
and containing basic arithmetic. Actual load: identical to the standing assumption.
Boundary condition: this corollary addresses only true sentences and says nothing about
independence of false sentences (registered in the What is preserved field).
Corollary 2 (Non-isomorphism). Standing assumption: the closure referent of the
“isomorphism” definition in Chapter 4 (a bijection preserving quadruples). Actual load:
the conjunction of Lemma 1 and the type registration of Chapter 4. Boundary condition:
the stratified claim is registered at the end of the corollary proof; this corollary asserts no
theorem content beyond that conjunction.
Theorem 1 (Depth Theorem). Standing assumption: universal Turing machine
conventions, no arithmetic assumptions. Actual load: identical to the left-hand side.
Boundary condition: simulation overhead does not enter the premises (registered in
Appendix C.1); the quantifier ∃n is supplied by Appendix C.2.
Theorem 2 (Coding Obstruction Theorem). Standing assumption (registered): S is
consistent, Σ1-complete, Σ1-sound, and contains basic arithmetic. Actual load: consistency
plus Σ1-completeness; the soundness assumption is never invoked in any step (conditional
depth marking at the end of Section 6.2, the two point to one another). Boundary
condition: obstruction coverage is positive image plus internal provable faithfulness; the
dual direction is constructively open.
20

Statement 7.1, 7.3. Standing assumption: none (registration of definitional facts
for sheaves). Actual load: none. Boundary condition: the role of proof assistants in
Statement 7.1 is an empirical observation, not part of the theorem content; this distinction
is declared in the argument.
Statement 7.2. Standing assumption: the second step requires consistency plus
Σ1-completeness; bilateral registration in the third step relies on Σ1-soundness. Actual
load: identical to the standing assumption, and the load of each step is annotated at the
point of use. Boundary condition: when S is merely consistent, the ¬φ side degenerates
to unregistered (registered within the statement).
Appendix B (Verifier). Property declaration: the three-stage verifier is an algorithmic
description and has not yet been engineered; its existence does not alter the proof of any
theorem, only the procedural form for rechecking certificates of types Π, Σ, and U.
Appendix C group (Supporting derivations for Theorem 1). Remark C.1 (Simulation
overhead): standing assumption none; simulation overhead is registered by polynomial
factors, does not enter premises, and only affects the constant of the decision procedure.
Statement C.2 (BB growth): standing assumption none (standard use of diagonalization
and halting undecidability). Statement C.3 (Existence of extremal machines): standing
assumption none (finitary argument: finitely many machines of length at most n, the
halting set is nonempty, so a maximum is attained). Statement C.4 (cert linkage):
standing assumption consists of the conclusions of its premises C.2 and C.3; load propagates
through those two statements and adds no new assumptions of its own. Boundary condition:
all assertions in this group take place internally within type I+ under step dimension;
translation to type U or type S is disallowed.
Appendix D (New D.2 Rosser form and D.2.1 boundary declaration).
Standing
assumption: S is consistent and contains basic arithmetic. Actual load: identical to the
left-hand side; the Rosser theorem follows the standard form of reference [12]. This paper
registers its conclusion and core mechanism (both directions of argument are witness
comparisons with bounded quantifiers, witnesses supplied locally by the concrete proof);
the main text depends only on its bibliographic form and the load of “consistency alone”.
@@H@@
8.2 Global Registration of Unformalized Status and Pending
Machine Checks
Three items are recorded faithfully, not concealed as defects but treated as pending
machine-check status of the same nature as the ledger in Chapter 2: (1) all theorems
marked proved in the manuscript are paper-and-pencil mathematical proofs and have not
yet undergone machine checking by formal provers such as Lean or Z3; (2) the three-stage
verifier in Appendix B is an algorithmic description and has not yet been engineered;
(3) the row-level numbers of the Chapter 2 ledger are self-registrations of the external
ledger, and row-level verification predicates are not supplied with the text; this paper does
not presume to verify external events. A further interpretive declaration: the internal
mathematical arguments of this paper do not rely on any Reading from the Chapter
2 ledger or Appendix B, and the validity of the sheaf-registration framework does not
depend on clearing any of these pending machine-check items.
@@H@@
21

8.3 Global Registration of Framework Boundary Conditions
Four boundaries are collected here for back-reference and will not be repeated elsewhere
in the main text: (1) type vacuum—⟨M, w⟩with undecided halting status receives no
typing, and Suspend is undefined (boundary declaration 4.1); (2) positive-side temporary
suspension—Suspend holds when the budget is less than the trace step count; the release
point is a definite finite number and is not controlled by the description length of
any computable function (Lemma 1(ii) and Theorem 1); (3) budget cross-dimensional
incomparability—the three dimensions are non-convertible (budget dimension declaration
4.1); (4) reversal preserves truth value—reversal of a registered entry and truth value
occupy separate layers (Statement 7.3).
Freeze declaration. This chapter is frozen upon finalization of the manuscript; after
freezing, no numbers, line numbers, or burden entries in the main text may be backfilled,
retried, or selectively reported. The discipline is identical to the Chapter 2 ledger.
9
Conclusions
This paper places two kinds of “impossibility” under a single Registration metric for
comparison, and all resulting expansions rest on one common foundation: object typing in
Chapter 4. The set of object types, certificate requirements assigned by type, signatures
of suspension predicates with type matching, and the budget axis interpreted by type
dimension, are prerequisites for every subsequent Registration; without this foundation,
“joint suspension” and “polarity asymmetry” degenerate into undeclared migrations of
object granularity. On this foundation, the results are as follows.
Joint suspension.
Under the metric “whether a verifiable certificate is held”,
noncomputable maps and independent propositions indeed suspend jointly: this is the
conjunction of two typed Registration entries — Suspend(φ, S, b) and Suspend(f, M, b)
hold simultaneously for all finite b (Proposition 1 [proved]). The two entries belong to
type S and type M respectively, their dimension interpretations are separate, and the
conjunction contains no cross-type comparison whatsoever.
Polarity asymmetry. Joint suspension does not lift to an isomorphism: there exists
no bijection preserving the quadruple (object type — certificate type — polarity —
budget) (Lemma 1 and Corollary 2 [proved]). The absence for independent propositions
is statement-level bilateral, while the absence for the halting problem is instance-level
unilateral; the lack of a certificate type on the negative side is a definitional fact
rather than an ad hoc argumentative patch. This asymmetry is provable without analogy.
Moreover, the instance-level unilateral case possesses fine structure: suspension on the
positive side is a transient state with a determined resolution time, whereas the negative
side is a persistent absence of a certificate type — the unilateral profile thereby acquires
intrinsic texture.
Sheaf separation and coding obstruction. Every true Σ0
1 sentence has a wit-
ness and is therefore proved, so bilateral suspension can only occur on non-Σ0
1 sheafs
(Corollary 1 [proved]). A syntactic layer reduction exists: every Π1 sentence may
be computably and internally faithfully encoded as a nonhalting instance. However,
there exists no encoding that preserves polarity morphology, whose image lies in positive-
side halting instances, and whose faithfulness is internally proved (Theorem 2 and
its corollaries [proved]). Hence the two boundaries admit no theorem-level faithful
mutual translation: what is obstructed is this specific encoding, not reduction itself. The
22

obstruction lies precisely in the positive-side image direction, while the dual direction
remains constructively open. The syntactic layer route encoding independence into
halting instances is thereby closed: it must either abandon faithfulness or be blocked by
Theorem 2.
Depth and reversal. The depth theorem states that the resolution time of a suspen-
sion Registration is not controlled by the description length of any computable function
(Theorem 1 [proved]); the budget axis is accordingly calibrated as “not bounded by any
preannounced function”. The reversal mechanism then attains theorem-level strength:
certificate arrival reverses the Registration entry, not the truth value (Statement 7.1,
7.3 [proved]). Events recorded in the external ledger complete a full instance in the
form of prior registration. The Riemann hypothesis, with its Π1 form, lies in the region
permitted by sheaf separation, and its bilateral suspension Registration is reversed
upon certificate arrival — this constitutes a consistency check of the framework against its
own historical events [measurement]. (The registered observation of the verified event is
evidence, not a theorem; the conditional load of bilateral Registration is fully annotated
in Chapter 7, and the load and unformalized status of all [proved] items are collected in
the Chapter 8 Registration.)
Self-application of the registration paradigm. This paper establishes prior
registration for external machine-verified events (Chapter 2). The final step is to aim
the same paradigm at itself: Chapter 8 registers every [proved] standing assumption
and actual load of the whole manuscript in isomorphic format. Where a Registration
is stronger than its load is where the conditional depth resides; unformalized states
and pending machine check items are faithfully entered, and the framework boundary
is gathered at a single back-reference. This chapter alters no statement or proof of any
theorem; it alters the auditable structure of the paper: any subsequent revision must first
unlock the corresponding row in Chapter 8. This work begins with Registration, and
ends by registering itself.
The boundaries of this paper are likewise clear. This paper does not assert the truth
value of any proposition, does not claim that physical resources can alter logical status,
and does not claim that suspension can replace truth evaluation. There is only one core
claim: “lack of a certificate” is a program state that may be registered, audited, and
reversed by a certificate, whose profile is recorded as a four-field record: object type,
certificate type, polarity, budget. To phrase this as “no truth value” or “pseudoproblem”
is to overextend conclusions from the Registration sheaf into domains where they have
no jurisdiction. The two kinds of “impossibility” coincide in outcome yet diverge in profile,
and the divergence is theorem-level — this is the complete answer under the Registration
scheme of this paper.
Falsification and Correction Record
@@S@@ Falsification and Correction Record
Original conjecture: suspension predicates can take uniform values for all "objects",
so joint suspension and polarity asymmetry are directly comparable →Falsification:
the mapping side of joint suspension registers the entire map (requiring a uniformity
certificate), the positive and negative sides of the polarity argument register individual
instances (requiring a computation-trace certificate), and the statement side registers
the statement itself; the object slot of the triple is never fixed, the suspension predicate
slides with the object type, and cross-type comparison rests on undeclared granularity
23

migration →Disposition for asset integration: add a typed-object subsection in Chapter
4, supplying the object-type set and typed certificate requirements (statements correspond
to derivation certificates, maps correspond to uniformity certificates, positive instances
correspond to computation-trace certificates, negative instances are empty within the
certificate scope); suspension predicates are rewritten with signatures carrying object-
type parameters and subject to type matching; "joint suspension" is restated as the
conjunction of two typed registration entries, and triples are promoted to quadruples
(object type −certificate type −polarity −budget).
Original conjecture: the coding obstruction theorem suffices to show that bilateral
suspension cannot be rewritten by any computational encoding →Falsification: for every
Π1 statement there exists a computable map encoding it as a non-halting instance, and
this equivalence is proved internally to the system — the dual direction is not obstructed,
and bilateral suspension may be faithfully encoded into the side without computation-trace
certificates; obstruction holds only in the single direction "image is a positive-side halting
instance" →Disposition for asset integration: append a registration note at the end
of the corollary of Theorem 2, clarifying that obstruction is precisely confined to the
positive-side image direction while the dual direction remains unobstructed; "polarity
non-transportability" is interpreted under this boundary, with coverage contracted from
"completely non-encodable" to "unidirectionally obstructed".
Original conjecture: the registered hypothesis of Theorem 2 is Σ1-sound, and con-
ditional depth should be labelled at that strength →Falsification: neither case of the
proof invokes soundness — Case 1 derives provability from the true Σ0
1 halting statement
plus Σ1-completeness, followed by provable equivalence to yield provability of φ; Case 2
requires no equivalence and directly derives provability from ¬φ being a true Σ0
1 statement
— the actual load of assumptions is "consistency plus Σ1-completeness" →Disposition for
asset integration: conditional depth labelling is revised to separate registered hypotheses
and actual load, highlighting the one-sided structure of the proof — provable equivalence
is invoked only on the side where the statement holds, which coheres with the polarity
theme of the whole chapter; a load declaration is synchronously registered within the
Statement of Theorem 2, with cross-reference between the two locations.
Original conjecture: the syntactic layers of the two boundary classes are "mutually
untranslatable" →Falsification: the halting problem is Σ0
1-complete, and any arithmetic
statement may be encoded as a halting instance or its negation in the sense of reduction, so
translation across syntactic layers exists; what is genuinely obstructed is an encoding that
preserves polar form and whose faithfulness is proved internally to the system →Disposi-
tion for asset integration: rephrase as "reduction translation exists, but no computational
encoding preserving polar form with internally provable faithfulness exists"; Chapter 6
elevates this distinction to a theorem, replacing unrestricted "mutually untranslatable"
with theorem-level "faithful mutual untranslatability".
Original conjecture: certificate-type tags and arithmetic hierarchy notations may share
Π/Σ without ambiguous reading →Falsification: when the two notation families appear in
close proximity within a paragraph, a "Sigma-type certificate" and a "Σ0
1 statement" are
liable to be parsed as belonging to the same classification system, whereas the former is a
registration symbol and the latter denotes quantifier complexity rank →Disposition for
asset integration: add a notation-isolation declaration at the end of the typed subsection
in Chapter 4, stating explicitly that certificate-type marks Π, Σ, U are independent of
arithmetic hierarchy ranks Π1, Σ0
1, distinguished by position of occurrence and enforced
by registration-rule priority.
24

Original conjecture: bilateral unprovability of the ordinary Gödel sentence G can be
assembled from "consistency alone + instance-wise ∆0 provability + internalization of the
induction scheme" (original registration form in Appendix D.2) →Falsification: the univer-
sal induction step required for internalization, ∀p (¬Proof(⌜G⌝, p) →¬Proof(⌜G⌝, p + 1)),
is a single universal statement equivalent to "the set of proof lengths of G is downward
closed"; its general form is false and cannot be assembled from instance-wise provability.
Moreover, if this step held, it would entail that S ⊢∀p ¬Proof(⌜G⌝, p), which via provable
equivalence gives S ⊢G, contradicting the prior conclusion S ⊬G — a valid derivation
cannot contain such self-undermining steps →Disposition for asset integration: replace the
entirety of Appendix D.2 with a Rosser-form registration (bilateral unprovability reduced
to Rosser’s theorem, reference [12], load is consistency only, mechanism is bounded quanti-
fier witness comparison); the load for the ¬G side of the ordinary Gödel sentence is stated
honestly as ω-consistency or Σ1-soundness; the channel from instance-wise provability to
universal provability is registered as non-existent. Both main-text citations of Appendix
D fall back to the literature; the proof burden of Theorem 2 in the main text (consistency
plus Σ1-completeness) is verified to be unaffected, with no upward leakage.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Gödel, Kurt. "Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I." Monatshefte für Mathematik und Physik 38 (1931): 173–198.
[2] Turing, A. M. "On Computable Numbers, with an Application to the
Entscheidungsproblem." Proceedings of the London Mathematical Society s2-42, no.
1 (1936): 230–265.
[3] Kleene, S. C. Introduction to Metamathematics. Amsterdam: North-Holland, 1952.
[4] Cohen, Paul J. "The Independence of the Continuum Hypothesis." Proceedings of
the National Academy of Sciences 50, no. 6 (1963): 1143–1148.
[5] Sipser, Michael. Introduction to the Theory of Computation. 3rd ed. Boston:
Cengage Learning, 2012.
[6] Lean FRO and Mathlib Initiative. "Lean Verification of the Riemann Hypothesis:
Joint Statement." November 21, 2026.
https://leanprover-community.github.io/blog/posts/riemann-hypothesis/.
[7] Buzzard, Kevin. "And the Proof Is Checked in Lean." Blog post, November 12, 2026.
https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/.
25

[8] Platt, David J., and Timothy S. Trudgian. "The Riemann Hypothesis Is True up to
3 ×1012." Bulletin of the London Mathematical Society 53, no. 3 (2021): 792–797.
[9] Bennett, Charles H. "Logical Depth and Physical Complexity." In The Universal
Turing Machine: A Half-Century Survey, edited by Rolf Herken, 227–257. Oxford:
Oxford University Press, 1988.
[10] Feferman, Solomon. In the Light of Logic. New York: Oxford University Press, 1998.
[11] Lagarias, Jeffrey C. "An Elementary Problem Equivalent to the Riemann
Hypothesis." American Mathematical Monthly 109, no. 6 (2002): 534–543.
[12] Rosser, J. Barkley. "Extensions of Some Theorems of Gödel and Church." Journal of
Symbolic Logic 1, no. 3 (1936): 87–91.
[13] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 1; Millennium
Problems under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension. Zenodo.
https://doi.org/10.5281/zenodo.24519634.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints. Zenodo. https://doi.org/10.5281/zenodo.24519720.
Appendix A: Register of Notation and Terminology
Table 1: Register of Notation, Object Types, and Budget Dimensions
Notation or Term
object type
Meaning
dimension and remarks
S (sentence type)
sentence
sentence object registered relative to system S
certificate cost counted by derivation
lines
M (mapping type)
mapping
the complete input–output mapping
certificate cost counted by ∥M∥+ ∥P ∥
I+ (positive-instance type)
instance
⟨M, w⟩such that M halts on w
certificate cost counted by trace steps
I−(negative-instance type)
instance
⟨M, w⟩such that M does not halt on w
certificate type set empty; no cost
defined
CertReq(τ)
type →certificate
type set
S ↦→{Π}; M ↦→{U}; I+ ↦→{Σ}; I−↦→∅
typed assignment
Suspend(x, τ, b)
four-field record
defined when the actual type of x matches τ;
true if no certificate of any type in CertReq(τ)
exists with cost at most b
object type—certificate
type—polarity—budget
Π-type certificate
S
finite derivation record in S with φ as the
final line
registration symbol
Σ-type certificate
I+
finite trace terminating at registered output
registration symbol; shape clauses do
not apply to I−
U-type certificate
M
⟨M, P ⟩: program together with a total-input
halting proof
registration symbol
cert(x)
I+
minimal length of the Σ-type certificate for x,
i.e., halting time
step dimension
BB(n)
I+
maximal halting time of halting machines with
description length at most n on blank input
step dimension
dual registration
S or I+/I−
sentence dual is negation; instance dual
performs polarity reversal
definitional carrier for bilateral and
unilateral sides
positive side / negative side
I+/I−
halting / non-halting
terminology registration in Chapter 3
external ledger
unrestricted
source class: publicly checkable record
strictly separated from self-certified
class
self-certified
unrestricted
source class: internal proof chain within this
paper
no external ledger entries may be used
for support
26

Registration of budget dimensions. A fixed universal Turing machine is taken as
the accounting unit; the Π-type is counted by the number of derivation lines, the Σ-type
by the number of trajectory steps, and the U-type by the combined length of program
plus proof. Budget values across different types are not directly comparable, and all
comparisons in the text are performed within the same object type. Statement on
notation separation. The certificate type markers Π, Σ, U are registration symbols
and are unrelated to the arithmetical hierarchy notations Π1, Σ0
1; distinction is made by
contextual position throughout the text.
Appendix B: Three-Stage Certificate Forms and
Verifiers
General three-stage form. Each certificate consists of three segments: the generation
segment (the output of the certificate producer, containing all intermediate objects), the
rule segment (public transition or derivation rules obtainable independently by third
parties), and the recheck segment (mechanical replay of the generation segment by the
verifier following the rule segment). The verifier algorithms are described below in terms
of key steps.
Type Π (object type: S). Certificate structure: a finite derivation record with final
line φ. Verifier steps: read the derivation record; verify line-by-line that each step is
either an instance of an Axiom or an application of a exhibited rule to preceding lines;
confirm the final line equals φ; output “recheckable” if all checks pass, otherwise output
“not recheckable” with the failing line number. The number of recheck steps is at most
polynomially many in the generation steps, since verification amounts to one local pattern
match for each rule.
Type Σ (object type: I+, with I−explicitly excluded). Certificate structure: a finite
computation trajectory terminating at a Registration output. Object-form clause: for
a positive instance ⟨M, w⟩, the trajectory terminates at the registered output; negative
instances lie outside the scope of this object type, and the certificate type set is registered
empty as in Chapter 4. Verifier steps: read the trajectory and ⟨M, w⟩; verify configuration-
by-configuration that transitions comply with public transition rules; confirm the first
configuration is the initial configuration, the last configuration is a halting configuration,
and the output matches the registered output; output “recheckable” if all checks pass.
Type U (object type: M). Certificate structure: pair ⟨M, P⟩, where P is a proof that
M halts on all inputs. Verifier steps: execute two parallel branches. The first branch
verifies that P is a valid proof of “M halts on all inputs”, checking line-by-line against the
rule segment of the chosen proof system. The second branch performs program-correctness
verification for M (if P is embodied by a concrete program, verify that the program
referenced by P coincides with M). Output “recheckable” only if both branches pass.
Common constraints. The rechecking routines of all three verifiers do not rely on
undisclosed choices made by the generator; rule segments are public; recheck cost and
generation cost are separable (for concrete realizations defined in Chapter 4).
27

Appendix C: Full Derivation of the Depth Theorem
This section presents the complete derivation for Theorem 1 in Chapter 6; all objects are
of type I+. Convention for blank input: BB(n) counts the halting time of machines whose
descriptive length is at most n on blank input.
Remark C.1 (Simulation overhead). The decision procedure in the first step of the
proof of Theorem 1 simulates Mw on a universal machine for at most g(n′) steps. The
stepwise overhead of simulation makes the actual number of execution steps exceed g(n′)
by a polynomial factor; this overhead only affects constant and polynomial factors of the
decision procedure and does not affect decision correctness: correctness relies solely on
the upper bound relation “if Mw halts then its halting time is at most BB(n′) ≤g(n′)”,
and the overhead does not alter the upper bound relation itself. [proved]
What is preserved. Simulation overhead does not enter any premise of the theorem,
and the skeleton of the decision argument is independent of the specific simulator. Easily
misread as. The overhead erases the gap between g and BB; the gap is guaranteed by
the halting-time upper bound and is independent of simulation constants.
Statement C.2 (BB growth property). For every total computable function g, there
exists some n such that BB(n) > g(n). [proved]
Proof. Suppose for contradiction that there exists a total computable g satisfying
BB(n) ≤g(n) for all n. For any ⟨M, w⟩, construct Mw: on blank input, write w and then
simulate M on w. We have ∥Mw∥≤∥⟨M, w⟩∥+O(1), and Mw halts on blank input if and
only if M halts on w. Decision procedure: set n′ = ∥Mw∥, simulate Mw for at most g(n′)
steps; answer “halts” if it halts, and “does not halt” otherwise. If Mw halts, its runtime is
at most BB(n′) ≤g(n′), so the answer “halts” is correct; if it does not halt within g(n′)
steps, the upper bound implies it never halts, so the answer “does not halt” is correct.
This decision terminates and is correct for all ⟨M, w⟩, contradicting Statement 3.1. The
contrary assumption therefore fails. □
What is preserved. BB dominates every total computable function among type I+
objects under the dimension of step count. Easily misread as. BB itself is computable;
the non-computability of BB is exactly one corollary of this statement.
Statement C.3 (Existence of extremal machines). For every n greater than or equal
to some constant, among halting machines with descriptive length at most n, there exists
one attaining BB(n). [proved]
Proof. There are only finitely many machines of length at most n (no more than 2n+1).
The subset of halting machines is nonempty (there exist constant-length machines that
halt immediately). The set of halting times is a finite nonempty set of natural numbers,
so its maximum value must be attained by some machine. □
Statement C.4 (cert linkage). Let M be a machine attaining BB(n), and let x be its
halting instance on blank input. Then x is a type I+ object, its descriptive length is at
most n + O(1), and cert(x) = BB(n). [proved]
Proof. The certificate of x is the halting trace of M, and the length of the shortest
Σ-type certificate equals the halting time. By C.3 this time equals BB(n), so cert(x) =
BB(n) > g(n) (C.2). □
What is preserved. Every step of Theorem 1 uses only the dimension of step count
within type I+; descriptive length and certificate length lie on the same type hierarchy.
Easily misread as. The conclusion holds in the same form for type U or type S objects;
the object-type declaration of this derivation forbids such generalization.
28

Appendix D: Conditional Depth and the Rosser Variant
D.1 Conditional depth of Theorem 2 (forward Registration).
Hypothesis for registration: S is consistent, Σ1-complete, and Σ1-sound. Actual proof
burden: consistency plus Σ1-completeness — Case 1 invokes provable equivalence and
Σ1-completeness, Case 1 invokes only Σ1-completeness (if ¬ϕ is a true Σ0
1 sentence then
it is directly provable, contradicting independence); the soundness hypothesis is never
invoked in any step. This annotation cross-references the burden statement inside the
Statement of Theorem 6.2, forming two views of the same registration. Structural
Remark: the proof is one-sided; equivalence is invoked only on the side where ϕ is true,
which coheres with the polarity theme of the whole chapter. The consistency-only form
appears in D.2.
D.2 Two-sided unprovability under consistency alone (Rosser-form
Registration).
Let S be consistent and contain elementary arithmetic. Take the Rosser sentence R (the
divergence-bearing sentence): the Diagonal Lemma yields R such that S proves “R if and
only if: for every proof p of R, there exists a proof q of ¬R with q strictly shorter than p”.
Then S proves neither R nor ¬R. proved (standard form of Rosser’s theorem, reference
[12]; this paper registers its conclusion and core mechanism and does not reproduce the
full construction; no argument in the main text relies on internal details of this subsection,
only on its cited form and the burden “consistency alone”).
Key proof steps. The mechanism is witness comparison, with bounded quantification
throughout; both directions take consistency as their sole hypothesis; Σ1-completeness
and the truth-absoluteness of ∆0 sentences are supplied by the standing assumption
“contains elementary arithmetic”. Write Prf(p, ⌜R⌝) for “p is a proof of R”. The assertion
of R is the universal formula ∀p
(︁
Prf(p, ⌜R⌝) →∃q < p Prf(q, ⌜¬R⌝)
)︁
, whose negation
takes the Σ0
1 form ∃p
(︁
Prf(p, ⌜R⌝) ∧∀q < p ¬Prf(q, ⌜¬R⌝)
)︁
.
First, prove S ⊬R. Suppose for contradiction that S proves R, and fix any concrete
proof p0. By consistency, S does not prove ¬R, so no proof of ¬R exists; therefore the
assertion of R fails at p0 — “there exists a proof of ¬R shorter than p0” is false. R is
a Π1 sentence; falsity of one instance makes R false, so ¬R is a true Σ0
1 sentence. By
Σ1-completeness, S proves ¬R, contradicting consistency. Hence S ⊬R.
Next, prove S ⊬¬R. Suppose for contradiction that S proves ¬R, and fix any concrete
proof q0. By provable equivalence, S proves ∃p
(︁
Prf(p, ⌜R⌝) ∧∀q < p ¬Prf(q, ⌜¬R⌝)
)︁
. On
the other hand, Prf(q0, ⌜¬R⌝) is a true ∆0 sentence and hence provable in S. Perform
bounded reasoning inside S: if p > q0, then q0 < p, and ∀q < p ¬Prf(q, ⌜¬R⌝) is falsified at
q0. Therefore S proves that any witness p for this existential sentence must satisfy p ≤q0
— the universal claim is locally cut down to a bounded existential claim by the concrete
witness q0. From the previous paragraph, S ⊬R, so no proof of R exists. Thus for every
concrete p ≤q0, Prf(p, ⌜R⌝) is a false ∆0 sentence and S proves its negation. The bounded
existential sentence ∃p ≤q0
(︁
Prf(p, ⌜R⌝) ∧∀q < p ¬Prf(q, ⌜¬R⌝)
)︁
is equivalent within
elementary arithmetic to the finite disjunction ⋁︁
p≤q0
(︁
Prf(p, ⌜R⌝)∧∀q < p ¬Prf(q, ⌜¬R⌝)
)︁
.
S proves this disjunction, yet proves the negation of each disjunct (the conjunct Prf(p, ⌜R⌝)
of every disjunct has been refuted). This makes S inconsistent, contradicting the standing
assumption. Hence S ⊬¬R.
29

Combining both directions: two-sided unprovability holds under consistency alone.
All quantifiers in the comparison are bounded (“q strictly shorter than p” and “p ≤q0”
are both bounded quantifications), supplied by the standing assumption of elementary
arithmetic. The whole mechanism does not require assembling a universal sentence from
instance-wise provability — witnesses are supplied locally by a concrete proof (p0 or q0).
This is a valid channel outside the channel negated by the final retraction registration of
this appendix. QED.
What is preserved. Two-sided unprovability holds under consistency alone, but it
attaches to the Rosser sentence rather than the usual Gödel sentence. Easily misread
as. The usual Gödel sentence G is also two-sided unprovable under consistency alone.
D.2.1 Proof burden on the ¬G side for the usual Gödel sentence
(boundary declaration).
Let S be consistent and contain elementary arithmetic, and let G be the usual Gödel
sentence (S proves “G if and only if ¬Prov(⌜G⌝)”). Then: (i) S ⊬G requires only
consistency, with the standard argument; (ii) S ⊬¬G requires ω-consistency or Σ1-
soundness; consistency alone is insufficient to rule it out — consistent theories that prove
¬G exist: for any consistent T, T + ¬GT is consistent (otherwise T would prove GT) and
explicitly proves ¬GT. Such theories are Σ1-unsound, which exactly shows that ruling out
¬G must go beyond consistency. proved
Retraction registration for the internalization step. An earlier internalization substep
was registered in this appendix: from S proving ¬Proof(⌜G⌝, p) for each concrete p (∆0-
completeness), assemble ∀p ¬Proof(⌜G⌝, p) inside S via an induction scheme. This step is
retracted, with reasons registered below. First, the universal step ∀p
(︁
¬Proof(⌜G⌝, p) →
¬Proof(⌜G⌝, p + 1)
)︁
required by the induction scheme is a single universal sentence whose
general form asserts that the set of proof lengths for G is downward closed — this assertion
is false (there can exist a proof of length p + 1 with no proof of length p). Instance-wise
provability does not supply this universal sentence. Even in the special case where G is
unprovable the claim is vacuously true, it remains an unproved Π1 sentence; consistent
systems do not prove all true Π1 sentences, which is the content of incompleteness itself.
Second, if this step were valid, it would imply that S proves ¬Prov(⌜G⌝), and then by
provable equivalence S proves G, directly conflicting with the earlier conclusion S ⊬G: a
valid derivation cannot contain such a self-defeating step. Registration of conclusion: the
channel from “provable for every concrete p” to “provable universal sentence” does not exist
under consistency alone. The witness-comparison mechanism of the Rosser form (bounded
quantification, witnesses supplied locally by concrete proofs rather than assembled by
induction) is the alternative channel, and the burden of two-sided unprovability therefore
correctly rests on the Rosser sentence. This retraction record is retained per the freezing
convention of this paper and is not deleted.
30

Appendix E: Line-by-Line Ledger Cross-Reference
Table 2: Prior Registration Ledger
Item
Prior registration location
Prior threshold Y
Source category
Warehouse row count 17 370 000
Third line of wc -l output on warehouse
snapshot page
Statement comparison passed
external ledger
External dependency restricted to
Mathlib
Lines 11–14 of the dependency block in
lakefile
Standalone compilation passed
external ledger
Statement consistency rate
Paragraph 7 of the comparison report
100%
external ledger
Standalone compilation pass rate
Starting at line 1204 of the build log
100%
external ledger
Multi-kernel replay consistency rate
Paragraph 5 of the verification
Statement body
100%
external ledger
Axiom scan zero-anomaly rate
Paragraph 6 of the verification
Statement body
No anomalous axioms introduced
beyond the standard axiom set
external ledger
Joint certification release
2026-11-21T18 : 42Z
Release date line on the Statement
page
Released within the time window
external ledger
Single retry within window
(2026-11-21T06 : 10Z, cache
invalidation, restart in clean
environment)
Interval around line 1204 of the build
log
Does not constitute backfilling:
within window, compliant with
rulebook, timestamp and reason
retained
external ledger
The read-only ledger cross-reference has source category uniformly as external ledger;
no numbers are rewritten in this section, and all entries retain the form of prior reg-
istration (under frozen rulebook R, the indicator X within window W behaves as Y ).
The registration locations and verification standards for opportunity cost and the no
backfilling statement are consistent with the transaction-by-transaction records in Chap-
ter 2; this table does not repeat content other than numerical entries. Appendix F:
Terminology–Literature Correspondence
Appendix F: Terminology–Literature Correspondence
Table
The correspondence between the organizational terminology of this paper and literature
forms is marked by sheaf: the registration-sheaf terminology refers to the organiza-
tional constructions of this paper, for which no literature correspondence is claimed; all
mathematical-content sheaves reside within verifiable literature forms.
31

Table 3: Terminology–Literature Correspondence
Terminology in this paper
Belonging sheaf
Document form and correspondence
suspension, four-field record
Registration
sheaf
Organizational construction; no counterpart in existing literature, no
priority claimed
joint suspension
Registration
sheaf
Juxtaposed Registration of undecidability and independence; forms
see [2][4] respectively
polarity asymmetry
Registration
sheaf
Registrated formulation of standard semidecidability facts [5]
positive side / negative side
Registration
sheaf
Registrated formulation of Σ0
1 / Π0
1 forms [3]
depth theorem
Mathematical
content sheaf
Growth of BB functions, standard Turing fact [2]; logical depth
lineage [9]
coding obstruction theorem
Mathematical
content sheaf
Combined application of incompleteness theorems and
Sigma_1-completeness [1][10]
Rosser variant
Mathematical
content sheaf
Weakened form of consistency hypothesis; Appendix D is registered
following the literature form of Rosser’s theorem [1][12]
Π1 formal equivalence
(Riemann hypothesis)
Mathematical
content sheaf
Lagarias equivalence, American Mathematical Monthly 109(6), 2002,
534–543 [11]
proof-theoretic speed-up
phenomenon
Mathematical
content sheaf
Gödel-style speed-up theorems, registration of documented facts
[1][10]
The boundary between registration-sheaf terminology and literature forms is the
originality-sheaf boundary of this paper: the registration sheaf asserts the validity of
the registration procedure, and every item in the mathematical-content sheaf lies within
verifiable literature forms.
(End of Appendix, End of Paper)
32
