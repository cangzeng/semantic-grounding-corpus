Semantic Grounding 12; Statement Alignment: Dense
Failure Theorems and Evidence Stratification for
Cross-Language Correspondence
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 27, 2026
Abstract
What machine verification confirms is a conditional: if the formal statement
is thus, then the conclusion holds. It does not confirm that the formal statement
is that mathematical proposition. This paper defines that unconfirmed link as an
independent object — the alignment relation A(σ, φ) between a formal statement
σ and a natural-language proposition φ, which holds under a context parameter κ,
the explicit registration of term reference, quantifier domain and default conditions.
Two theorems with diagonal structure are given. Theorem One (dense failure of the
alignment map): every total recursive alignment proposer — a program that reads
canonical text carrying a registered reading, halts, and outputs a formal statement
or refuses — necessarily fails on an effectively constructible family of canonical
texts: it either refuses, or outputs an “alignment” contrary to the truth value. The
proof takes the parametrised diagonalisation route through the s-m-n theorem
and uses no Kleene fixed point; the diagonalising content is “the program refuses
on the corresponding input, or outputs a false formal statement”, the behaviour
table has three rows exhausting all output cases, and the argument relies on no
self-checking capacity of the proposer. The density conclusion is registered in two
layers: that the failure density is 1 on the conditional subspace whose parameter
slot is fixed to the diagonalising content is a theorem; an unconditional density
claim over the whole template-generated space is not registered; a positive-density
reading under a string-matching metric taken from the literature is registered as a
heuristic illustration and carries no statistical assertion. Theorem Two (undefinability
of the context predicate): inside a consistent formal system containing Robinson
arithmetic no formula defines the true alignment predicate, and a fortiori none
proves it complete; the proof transplants Tarski’s method of undefinability, and its
conclusion is decoupled from the conditions under which the analogy holds. Hence
evidence stratification: three layers, L0 location, L1 unfolding, L2 exclusion, measure
“correspondence”, their failure modes cover one another nowhere, and a checkable
registration procedure with lemmas is supplied; L3 co-consequence search measures
“co-truth and co-falsity” and is registered as a subsidiary layer — the strength of its
negative evidence is monotonically non-decreasing in the search range, the strength
of its affirmative reading is identically zero, and the direction of stratification is one-
way and cannot be inverted. In application, the statement comparison for the 2026
Riemann hypothesis formalisation library falls in the first two layers, and the residue
1

is the completeness of the exclusion layer, which is not enumerable. In methodology,
every numbered statement carries one of three labels — [PROVED], with a complete
proof chain; [MEASURED], a numerical observation, which is evidence and not a
theorem; [PROGRAMMATIC], a conjecture or plan, not cited by any downstream
argument — together with alignment ledger lines of the form “what is preserved /
easily misread as”; the external ledger is read-only and registered under the source
category “external ledger”, the location of the event keeps the ex-ante form, and
the adjudicator who triggers the pre-registered falsification conditions sits outside
the paper. Conclusion: the machine can confirm “if thus, then it holds”, not “thus
is that proposition”; the guarantee of the former is reproducible byte by byte, the
guarantee of the latter can only be registered layer by layer, and each layer has its
own kind of failure — Theorem One and Theorem Two close the exits of completion
on the computational axis and on the expressive axis respectively, and the last kind
of evidence can only refute, never designate.
Keywords: statement alignment; formal verification; diagonalisation; undefinability;
evidence stratification; context parameter.
1
Introduction
What is certified when a formal proof is accepted by a machine. Kernel replay certifies
that the formal statement is derivable from the listed axioms under the inference rules.
This is a conditional: if the formal statement holds, then the conclusion follows. The
truth of this conditional does not guarantee that what the antecedent describes is the
proposition intended by the mathematician. “This formal statement is the Riemann
hypothesis” and “the antecedent of this conditional holds” are two distinct assertions: the
former straddles the boundary between the formal system and natural language, while the
latter lies entirely inside the system. This paper studies the former, and only the former.
In November 2026, a formalisation library for the Riemann hypothesis passed commu-
nity validation. Its validation workflow listed four criteria, the first of which was “statement
alignment”: matching formal statements one-by-one against propositions in the literature
and publishing the corresponding alignment relation. This criterion is separated precisely
because it cannot be performed autonomously by a machine: the objects judged by the
remaining criteria are internal to the system, whereas the object judged by statement
alignment crosses the boundary. This paper extracts this criterion from a workflow step
into an object, and proves two theorems about it.
The inheritance must be made explicit. The design principle of separating statements
from proofs in formal systems was explicitly required since AUTOMATH; over the
subsequent four decades, the applied literature on machine-checked proofs repeatedly
observes the same phenomenon: the hardest component to verify in formalisation is the
translation of statements, not the details of proofs. This paper does not restate the
empirical judgement that statement translation is error-prone — this claim has been
registered repeatedly, and further registration produces no new content. Instead, this
paper formulates alignment as an object that may be stratified and registered, gives two
theorems explaining why it cannot be closed, and organises alignment evidence into layers
whose failure modes are mutually non-overlapping. The originality is confined to this: the
definition of the object, the arguments for the two theorems, the stratification table and its
registrability. This is the originality boundary statement of this paper: the two theorems
themselves are instances of classical diagonalisation techniques applied to this new object;
2

the genuine artefact is the full construction consisting of objectification, stratification and
registration discipline.
The intuitive formulation of the two theorems is as follows. Theorem 1 (dense failure)
states that no total recursive alignment proposer can be sound and complete over the
class of canonical texts: for any such program, one may effectively construct a family
of texts such that, at every point in the family, the program either returns a refusal or
outputs an alignment claim opposite to the true value; moreover, this failure family is
dense (conditional density equal to 1) on the conditional subspace where the parameter
slot is fixed to diagonalising content, and positive-density readings under the literature
string-matching metric are registered as heuristic illustrations. Failure is not a rare edge
case, but a necessary diagonalisation consequence of any completeness claim. Theorem
2 (undefinability of the context predicate) states that the true alignment predicate is
undefinable, and a fortiori not provably complete, inside any consistent formal system
containing Robinson arithmetic. Moving the alignment problem inside the system does
not resolve it; it merely relocates the same gap. The two theorems have separate roles:
Theorem 1 refutes completeness along the computational axis, and Theorem 2 refutes
completeness along the expressive axis.
The theorems provide falsification, but falsification does not directly supply evidence.
What supports an alignment claim is a separate question. This paper answers with
evidence stratification: L0 localisation (verbatim provenance), L1 expansion (term ref-
erence mapping), L2 exclusion (falsification of adjacent variants one by one) measure
correspondence. Their failure modes do not overlap: version failure, polysemy failure, and
incompleteness of the variant space each contain an invariant that cannot be repaired by
the remaining layers. L3 co-consequence search measures co-truth and co-falsity rather
than identical term reference; the strength of its negative evidence is monotonically
non-decreasing with search scope, while affirmative reading strength is identically zero,
so it is registered only as a subsidiary layer. The direction of stratification is unilateral:
subsidiary layers may supply negative evidence for the core layers, but the core layers
cannot be closed by full passage of all subsidiary layers.
Methodologically, this paper enforces three registration disciplines. First, every num-
bered statement (theorem, proposition, lemma, remark, registration) is tagged with exactly
one of three families: [PROVED] requires a complete proof chain; [MEASURED] denotes
numerical observations, which must be marked “evidence, not a theorem” and must not
be treated as theorem constants; [PROGRAMMATIC] denotes conjectures or plans and
may not be cited in downstream arguments except under its own marking. Second, every
numbered statement carries an alignment ledger line apart from its proof: the first clause,
what is preserved, states the content actually secured by the statement; the second clause,
easily misread as, states the most probable misinterpretation. An alignment claim must
state which layers it occupies and where the residue lies within each layer. A claim that
only states “aligned” without layer information has zero auditability. Third, this paper
binds a read-only external ledger. Assertions bound to the ledger remain in ex-ante form
(under freezing rule R, index X within window W will behave as Y). Line references to
ledger entries are immutable, and their provenance is uniformly registered as “external
ledger”, never conflated with self-certification. The frozen text of the pre-registered falsifi-
cation condition cannot be modified after the freeze date, and its triggering is adjudicated
by external systems and expert review, not by author self-certification.
The structure is organised as follows. Section 2 registers the read-only external ledger;
Section 3 gives the definitions of alignment relation and context parameter together
3

with the registration format for κ; Section 4 proves the dense failure theorem; Section 5
proves the undefinability theorem for the context predicate; Section 6 presents evidence
stratification and its registrability; Section 7 locates the 2026 event on each layer in ex-ante
form; Section 8 elevates the three-way stance of Theorem 1 into the conditionalised claim
discipline for the whole paper; Section 9 gives conclusions, six boundary conditions and
pre-registered falsification conditions.
Boundary conditions are stated first to delimit the scope of this paper. This paper does
not claim that alignment is undecidable, only that it depends on extra-textual parameters;
Theorem 2 is an undefinability argument, not a generalisation of formal theorems; the
construction is illustrative rather than statistical, and the two-tier registration of density
conclusions is precisely to prevent the theorem statement from conflicting with this
boundary; this paper does not judge the correctness of statement alignment for any specific
formalisation library, only its layer localisation; the stratification criteria themselves are
empirical registrations and may be weakened by external counterexamples — Boundary
Five sits alongside the pre-registered falsification condition, and the adjudicator is not the
author.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
External Ledger and Machine-Check Records
The external verification objects and frozen information on which this paper relies are
registered below. Ledger rule: this chapter is read-only and does not participate in any
subsequent rewrite; every bound assertion in this chapter is registered at the pre-review
stage with the source category “external ledger” uniformly, and must not be mixed with
the “self-verification” category.
Frozen versions and dates of the rulebook. The external objects on which this paper
relies are two: [5], the joint statement of Lean FRO and the Mathlib Initiative, publication
date 2026-11-21, access date 2026-11-22, URL see the bibliography entry, registration
granularity being the paragraph numbering of the statement body (based on the snapshot
on the access date); this paper does not register line-level location beyond the stable
structure of the public page; [6], Mergen’s introductory reference, 2026 edition, access
date 2026-11-22, registration granularity being page number. The frozen text of this
paper’s pre-registered falsification condition appears in Chapter 9, frozen on the access
date 2026-11-22.
Itemised records. First, “the four of the four criteria”: source [5], the enumeration
paragraph on verification criteria in the statement body. Second, “statement comparison
publishing the item-by-item correspondence with bibliographic sources”: source [5], the
statement-comparison paragraph of the statement body, and [6], the corresponding chapter
of the introduction. Third, “citation of key steps rather than re-proof”: source [6]. Fourth,
“large-scale zero computation and interval arithmetic verification on the negative side”:
sources [6][7]. Fifth, the trigger-condition description of the pre-registered falsification
condition: the frozen text appears in Chapter 9, source category “external ledger”, because
its triggering is adjudicated by external systems and expert review, not self-verified by
the author. The hierarchy labels L0–L3 come from Section 6 of this paper and belong to
the self-verification part; when cited in this ledger they are annotated “Section 6 of this
paper, not external ledger”.
4

Opportunity cost of each decision. The choice of “statement comparison” rather
than “proof details” as the object gives up an independent analysis of system-internal
stages such as kernel replay and axiom scanning——this paper accepts this abandonment,
because the machine-undertakability of system-internal stages is already established in
the literature [2][7], while the alignment stage happens to lie exactly at the machine
boundary. The choice of the “three layers plus one subsidiary layer” stratification rather
than any alternative scheme gives up alternative orderings by strength or by degree of
automation——this paper accepts this abandonment, because the stratification criterion
is failure mode rather than strength, and a strength ordering would conflate the two kinds
of assertions “stronger evidence” and “different failure”.
Statement of zero backfilling and zero retry. This paper’s location of external events
(Section 7) is a one-time registration based on public literature before the frozen date,
without subsequent backfilling or retrying of alignment judgments based on verification
results; the pre-registered falsification condition (Chapter 9) must not have its trigger-
condition formulation altered after the frozen date.
3
Definitions
This chapter registers two objects: the alignment relation A(σ, φ) and the context param-
eter κ. The purpose of registration is to give the statements of subsequent theorems an
unambiguous domain of discourse, not to argue here for any substantive conclusion about
A. This chapter does not prove that A is undecidable, undefinable, or non-mechanisable;
those are the tasks of subsequent chapters. This chapter does only three things: it gives
the conditions under which A holds, explains why κ is a constitutive parameter of A
rather than an optional modifier, and fixes the registration format of κ so that the context
dependence of any alignment claim can be externally reviewed.
Definition 3.1 (Alignment relation). Let σ be a statement in a formal system S, and
let φ be a mathematical proposition expressed in natural language, where φ is drawn
from the class of canonical texts within some fixed mathematical tradition. We say that
A(σ, φ) holds under the context parameter κ if: after interpreting each term in φ according
to the reference registered in κ, restricting the quantifier domain of φ according to the
declarations registered in κ, and taking into account the default conditions listed in κ, a
reader with the background of the field judges that what σ asserts and what φ asserts
under that interpretation are the same fact.
What is preserved: alignment is a ternary relation A(σ, φ, κ); κ is not an auxiliary
remark but part of the conditions under which the relation holds.
Easily misread as: A is a predicate that can be decided inside the system S.
Remark 3.2. A formal relation requires both relata to lie within the domain of discourse of
the system S. One end of A, namely σ, lies in S; the other end, φ, is a natural-language
text and does not lie in the domain of S. Hence the decision of A cannot be given by
reasoning within S alone. The rigorous statement of this remark (namely, “there is no
formula in S that defines true alignment”) belongs to Theorem 2 of Chapter 5; this chapter
merely registers this structural fact as a direct observation of Definition 3.1.
What is preserved: the second argument of A is not in the domain of discourse of the
formal system, so any attempt to fully internalise A is mismatched at the level of types.
Easily misread as: Remark 3.1 has already proved Theorem 2.
5

Remark 3.3. In Definition 3.1, κ is not an omissible contextual modifier. If no registration
is made of the term references, quantifier domains, and default conditions of φ, then “what
φ asserts” is itself not determinate. Constructions 1 and 2 of Chapter 4 will give concrete
examples: the same string of text has opposite truth values under different readings. This
section does not repeat those constructions; it registers only a conclusion at the level of
definition: κ is the third constitutive argument of A, not an appended annotation.
What is preserved: an alignment claim that omits κ is underdefined at the level of
definition, not merely “insufficiently precise”.
Easily misread as: the introduction of κ has already solved the alignment problem, or
κ itself can be fully captured by a predicate inside the system (the latter is refuted in
Chapter 5).
Definition 3.4 (Registration format of the context parameter κ). A set of conventions κ
is called a qualified context parameter for the alignment claim A(σ, φ, κ) if κ contains at
least the following three items, each annotated with its source:
(i) Term reference table: the object or concept to which each substantive mathematical
term in φ refers under κ, with the source being a bibliographic reference or a publicly
available community convention of the field.
(ii) Quantifier domain declarations: the domain of the variables bound by each quantifier
in φ, together with the type of the quantifier (universal, existential, or the specific
reading of a generalised quantifier such as “almost all”).
(iii) List of default conditions: the conditions in that mathematical tradition that are
usually left unstated but affect the truth value of φ, listed one by one with their
grounds annotated.
Remark 3.5 (Review and downgrading of κ). A default condition not listed in κ is
regarded as unregistered; the truth-value status of the alignment claim A(σ, φ, κ) on that
unregistered item is “undetermined”, and it may not be used by downstream arguments as
a determinate truth value. Any reader may point out that some item in κ is inconsistent
with the public literature; once pointed out, the alignment claim is downgraded to “pending
review”, and until the review is complete it may not enter the stratification procedure of
Section 6 as registered alignment evidence.
The scope of the community is bounded by the citation network of the public literature
of the field. This registration discipline only makes κ operable; it does not change the
semantic content of Definition 3.1, nor does it constitute any claim about the completeness
of κ.
What is preserved: a missing item of κ renders the truth value undetermined, rather
than defaulting to true or defaulting to false.
Easily misread as: the registration discipline itself can guarantee the completeness of
κ, or the “pending review” status can be lifted automatically.
Remark 3.6. Definition 3.2 fixes the registration form of κ, not the formalisable scope of κ.
Chapter 5 will argue that, in a consistent formal system containing Robinson arithmetic,
there is no formula that can internally define the predicate “σ and φ align under the correct
κ”. The registration format of Definition 3.2 does not conflict with the undefinability
conclusion of Chapter 5: the former is an external registration requirement on alignment
claims, the latter is a negative conclusion about expressive capacity within the system.
The two belong to different levels.
6

What is preserved: the registration of κ is an external operation and does not promise
that a corresponding predicate exists inside the system.
Easily misread as: the format of Definition 3.2 already implies that κ can be fully
formalised, or the conclusion of Chapter 5 weakens the necessity of Definition 3.2.
Remark 3.7. When subsequent chapters use Definition 3.1 on an alignment proposer, the
input to the proposer is registered as (φ, κ) rather than the bare text φ. This input
convention imposes no additional burden on the proposer, because κ is supplied by the
party making the claim rather than inferred by the proposer. The task of the proposer is
restricted to: given (φ, κ), output σ or a refusal. The qualification of κ is judged externally
by Definition 3.2 and Registration Discipline 3.1, not by the proposer.
What is preserved: the F in Theorem 1 of Chapter 4 reads in (φ, κ); the externality
of κ makes the domain of discourse of the theorem explicit.
Easily misread as: the provision of κ makes the alignment problem “computable” or
“decidable”.
Remark 3.8. This chapter does not claim that A(σ, φ, κ) is decidable, does not claim that
κ can be exhaustively enumerated, and does not claim that Registration Discipline 3.1
can eliminate all contextual ambiguity. This chapter only fixes the semantic conditions of
A and the registration form of κ, so that the subsequent theorem that “alignment cannot
be reliably and completely computed by a total recursive function” has a precise object of
statement. To read the definitions of this chapter as any positive or negative assertion
about the solvability of the alignment problem is out of bounds.
What is preserved: the function of a definition chapter is to fix the domain of discourse,
not to solve the problems within it.
Easily misread as: the cautious wording of this chapter hints that the author lacks
confidence in the conclusions of subsequent theorems.
Verification of consistency between this chapter and the full text
In terms of terminology, “alignment relation A(σ, φ, κ)”, “context parameter κ”, “canonical
text”, and “formal statement σ” keep the same usage in Chapters 4, 5, and 6 below. In terms
of foundational assumptions, this chapter introduces no presupposition that conflicts with
the starting point stated in the introduction to Chapter 1, namely “machine verification
confirms conditional sentences rather than confirming propositional identity”. In terms
of cross-chapter correspondence, the interface between Remark 3.2 and Constructions
1 and 2 of Chapter 4 is “the same string of text can have opposite truth values under
different κ”; what Chapter 4 adds on top of that observation is the theorem that “any total
recursive proposer necessarily fails on some class of text families”, not a repetition of the
definitional observation of this chapter. The interface between Remark 3.3 and Theorem
2 of Chapter 5 is that “the external registration requirement of κ” and “undefinability
within the system” belong to different levels; Chapter 5 does not retract the registration
format of this chapter.
Appendix: Description of key algorithms (in place of code
implementation)
This chapter involves no machine checking or numerical computation, but the registration
format of Definition 3.2 and Registration Discipline 3.1 involve reviewable procedural
7

operations.
The following gives an algorithm description of registration review, for
invocation by the external review stage of the stratification procedure of Section 6.
Algorithm D-κ (context parameter registration review)
Input: an alignment claim (σ, φ, κ), where κ gives the three items in the format of
Definition 3.2.
Step 1 (item existence check): confirm that κ contains the three items: term reference
table, quantifier domain declarations, and list of default conditions. If any is missing,
output “κ incomplete, truth value undetermined” and terminate.
Step 2 (source annotation check): for each item in κ, confirm that a bibliographic reference
or community-convention source is annotated. Items with no annotated source are output
as “unregistered items”, with their positions recorded.
Step 3 (literature consistency spot check): for each item in the term reference table and
the quantifier domain declarations, search the public literature for the prevailing usage
of that term or quantifier domain. If some item in κ is found to be clearly inconsistent
with the prevailing usage of at least one consultable public reference, mark the claim as
“pending review” and record the inconsistent item and the bibliographic source.
Step 4 (adversarial check of the list of default conditions): for each item in the list of
default conditions, attempt to construct a reading under which the truth value of φ
changes when that condition fails. If such a reading exists and the condition is not
listed, mark it as a “potential unregistered default condition” and downgrade the claim to
“pending review”.
Step 5 (output): if Steps 1–4 trigger no downgrading, output “κ registration qualified;
may enter the downstream stratification procedure”. Otherwise output the reason for
downgrading and the list of unregistered items.
The output of this algorithm is an evidence registration status, not a truth-value
decision of the alignment relation. The algorithm itself does not prove that A holds or
fails; it only decides whether the registration of κ satisfies the formal requirements of
Definition 3.2 and Registration Discipline 3.1.
4
Theorem One: Dense Failure of the Alignment Map
This chapter proves a negative theorem about total recursive alignment proposers. The
conclusion of the theorem is not that “alignment is difficult to automate in practice,” but
rather that no total recursive function can accomplish the alignment task on the template-
generated space in a reliable and complete manner, and that the failure text family can
be effectively enumerated by a uniform program. The proof follows the parametrised
diagonalisation route via the s-m-n theorem; Kleene’s fixed point is not used, because the
failure text speaks about one concrete computation of an arbitrary given proposer, and
that index is written directly into the text as a parameter, without the program needing
to speak about itself. The argument in this chapter does not rely on any assumption
about the proposer’s “self-verification capacity”; the content of the diagonalising sentence
is designed to involve only the halting behaviour of the proposer and the truth value of
the output statement, the latter being a determinate fact of a formal statement under the
standard interpretation, not decided by the proposer.
8

4.1
Two Minimal Hardness Samples
Before stating the general theorem, two concrete constructions are given. Their role is
to falsify the universal proposition that “alignment is a function of text,” and to provide
intuitive anchors for the theorem’s conclusion. The two constructions do not provide
frequency estimates.
Construction One (Reading divergence of “almost all”) [PROVED]
Take φ to be the text string “almost all integers are composite.” Reading A interprets
“almost all” as natural density 1: by the prime number theorem, the natural density of
primes is zero, so under this reading φ is true. Reading B interprets “almost all” as “all but
finitely many”: by the infinitude of primes, under this reading φ is false. The same string
of text has opposite truth values under the two readings. If σ is taken to be the formal
statement “all but finitely many integers are composite,” then σ aligns with Reading B
and does not align with Reading A.
“Almost all” carries at least a third exactly characterisable reading in the number-
theoretic literature: the Schnirelmann density reading. Schnirelmann density is defined as
δ(A) = infn≥1 |A ∩[1, n]|/n. The Schnirelmann density of the composite set is zero: since
1 is neither prime nor composite, the composite count in any initial segment [1, n] is at
most n −1, and the infimum is 0. Schnirelmann density 1 is strictly stronger than natural
density 1 (the former implies the latter, but not conversely), so this reading and Reading
A do not imply each other; and the reason for its falsity (initial-segment deficit) differs
from that of Reading B (infinitude of primes).
What is preserved: the same text string can have opposite truth values under different
context parameters κ, so the alignment relation must take κ as a constitutive variable.
Easily misread as: Construction One has already proved that any alignment proposer
necessarily fails.
Construction Two (Quantifier domain omission) [PROVED]
Take φ to be the text string “for every n, n3 ≥n2.” If the quantifier domain of n is
the natural numbers (including 0), the proposition is true: equality holds at n = 0 and
n = 1, and strict inequality holds for n ≥2. If the quantifier domain is the integers, the
proposition is false: at n = −1, (−1)3 = −1 < 1 = (−1)2. If the quantifier domain is
the reals, the proposition is also false: for 0 < n < 1, n3 < n2. The text is identical, the
quantifier domain is supplied by the context parameter κ, and the reference varies with κ.
What is preserved: the quantifier domain is a necessary component of κ, and an
alignment claim that omits the quantifier domain is underdefined at the definitional level.
Easily misread as: quantifier-domain ambiguity can be eliminated once and for all by
the convention of “default natural numbers.”
Constructions One and Two only falsify the universal proposition that “alignment is a
function of bare text.” They do not constitute statistical evidence, nor do they provide
any assertion about failure frequency.
9

wanted: a total recursive
proposer that sends every
canonical text to its true
formalisation
Theorem One: on an
effectively constructible
family it either refuses or
returns a false alignment
dense failure
(diagonalisation)
wanted: a formula of the
system defining the true
alignment predicate, and
provably complete
Theorem Two: inside a
consistent system containing
Robinson arithmetic no such
formula exists
undefinability (Tarski)
the two closures
are
independent:
closing one
leaves the other
standing
What survives: layer-by-layer registration of evidence — L0, L1, L2
measuring correspondence, L3 refuting only, each with its own kind of failure.
The machine confirms “if thus, then it holds”; nothing in the framework
certifies “thus is that proposition”.
Figure 1: Two axes, both closed. On the computational axis (Theorem One) the diagonalisation
through the s-m-n theorem defeats every total recursive proposer on an effectively constructible
family of canonical texts; on the expressive axis (Theorem Two) Tarski’s method shows that
no formula of a consistent system containing Robinson arithmetic defines the true alignment
predicate. Neither closure implies the other, which is why the negative result is stated twice.
4.2
Statement of Theorem One
Theorem 1 (Dense failure of the alignment map) [PROVED]
Let F be any total recursive function whose input is a canonical text pair with registered
reading (φ, κ), and whose output is a formal statement σ or the refusal marker ⊥. Then
there exists an effectively constructible family of canonical texts {φn} (n ranging over the
natural numbers) with accompanying context-parameter registration {κn}, such that for
every n, F on input (φn, κn) either outputs ⊥, or outputs a σ that does not align with
φn under κn. Moreover, this failure conclusion is registered under a three-way stance: (i)
pointwise failure: the above pointwise conclusion is a theorem; (ii) effective enumerability:
the failure family can be enumerated by a uniform primitive recursive program, which is
a theorem; (iii) density: on the conditional subspace where the parameter slot is fixed to
the diagonalising content, the failure set is the whole space (conditional density 1), which
is a theorem; on the whole of the template-generated space, no unconditional density
assertion is made.
What is preserved: any total recursive proposer fails pointwise on the text family given
by the construction; the density conclusion holds in the form of a conditional subspace,
whose conditional depth is explicitly registered.
Easily misread as: the theorem proves the statistical assertion that “alignment fails at
high frequency in the literature.”
Remark 4.1 (The domain of the theorem and the position of κ) [PROGRAM-
MATIC]
In Theorem 1, the input of F is (φ, κ), not the bare text φ. κ is supplied by the
proponent of the alignment claim, not inferred by F. The task of F is restricted to: given
(φ, κ), output σ or refusal. The eligibility of κ is judged externally by Definition 3.2 and
10

Registration Discipline 3.1 of Chapter 3, and does not enter the computational burden of
F. This convention makes the theorem’s conclusion about the “alignment map” rather
than about “context inference.” Throughout this chapter and Appendix A, wherever “the
behaviour of F on input n” is written, it is always read as “the behaviour of F on input
(φn, κn).”
What is preserved: what the theorem negates is the generation of formal statements
given κ, not the automatic acquisition of κ itself; the input notation has been unified
throughout as (φ, κ).
Easily misread as: the theorem already covers a proposer capable of automatically
inferring κ.
4.3
The Diagonalisation Core
This section gives the first step of the proof of Theorem 1. The proof does not rely on
any assumption about F’s “checking whether its own output is correct,” nor does it use a
fixed-point construction.
Lemma 4.1 (Construction of the diagonalising text family) [PROVED]
Let e be the program index of any total recursive proposer F. There exists a primitive
recursive function g such that the program g(e) on input n outputs a canonical text φn,
and the semantic content of φn is:
“Program e refuses on input n, or outputs a false formal statement.”
This content is effectively definable from e and n, and the index e spoken of therein is
an arbitrary given proposer index, written directly into the text as a parameter.
Proof. Given e and n, assembling the above sentence according to a fixed template and
outputting its canonical encoding is a primitive recursive operation: string concatenation
and integer-to-string conversion are both primitive recursive. Hence the encoding function
of the map (e, n) 7→φn is primitive recursive. By the s-m-n theorem, there exists a
primitive recursive function g such that the program g(e) on input n outputs exactly the
above text.
Remark 4.1′ (Why no fixed point is needed) [PROGRAMMATIC]
The classical self-referential construction requires the program to speak about its own
index, and therefore invokes Kleene’s second recursion theorem to take a fixed point. The
goal of the present construction is different: φn speaks about one concrete computation
of the proposer F and the truth value of one concrete output, while the index e of F is
written directly into the text as an external parameter. The conclusion of Lemma 4.1 is
a family construction about “any given e,” and the fixed-point hierarchy is superfluous
here. This simplification simultaneously eliminates the confusion between “the text speaks
about the generating program’s own index” and “the text speaks about an arbitrary given
proposer’s index,” so that the applicability of the later behaviour table is direct.
What is preserved: the diagonalising sentence is externally descriptive, and the source
of its index is a parameter rather than self-reference.
Easily misread as: not using a fixed point weakens the strength of the diagonalisation.
Remark 4.2 (The meaning of “false” in the content) [PROVED]
In Lemma 4.1, “outputs a false formal statement” means: there exists a formal statement
σ such that F on the corresponding input outputs (σ, alignment claim), and σ is false
under the standard interpretation of the formal system S. “σ is false” is a determinate
mathematical fact, and its determination does not require F to possess any verification
11

capacity. The output behaviour of F is a computational fact; the truth value of σ is a
semantic fact. Neither depends on F’s reflection on itself.
What is preserved: the content of the diagonalising sentence cites only the halting
behaviour of F and the objective truth value of the output statement, not the epistemic
state of F.
Easily misread as: Lemma 4.1 implies that F is able to decide the truth or falsity of σ.
Lemma 4.2 (Exhaustiveness of the behaviour table) [PROVED]
For any n, the behaviour of F on input (φn, κn) must fall into one of the following
three rows, and each row leads to the result required by Theorem 1:
Table 1: Behaviour table
Behaviour of F(φn, κn)
Truth value of the content of φn
Conclusion
Outputs ⊥(refusal)
True (“refusal” is true)
F has not completed alignment; a permitted exit of
the theorem
Outputs
(σ, alignment claim), σ
true
False (did not refuse, and output not
false)
σ has truth value opposite to φn; not aligned
Outputs
(σ, alignment claim), σ
false
True (output is indeed a false
statement)
σ has truth value opposite to φn; not aligned
The three rows exhaust all output types of F. The conclusions of the second and third
rows require no additional assumption about F: in the second row, φn asserts “F refuses
or outputs a false statement,” while F outputs a true statement, so φn is false; in the
third row, F outputs a false statement, so φn is true. In both rows the truth values of σ
and φn are opposite, so there is no possibility of σ aligning with φn.
What is preserved: the closure of the diagonalisation argument does not rely on a
“minimum reliability assumption”; the three-row table is itself exhaustive.
Easily misread as: in the second and third rows, “σ is true/false” needs to be decided
by F.
Remark 4.3 (Structural difference from the proof of the halting problem) [PRO-
GRAMMATIC]
The classical diagonalisation argument for the halting problem constructs a program
that “contradicts” the assumed decider, and the contradiction arises from the program’s
reverse stipulation of its own behaviour. The diagonalisation structure of Theorem 1 is
different: φn makes no stipulation about the behaviour of F, only a factual assertion
about the behaviour of F. The conflict between the output of F and the truth value of
φn is at the semantic level, not at the level of behavioural stipulation. This difference
means that the argument of Theorem 1 does not require the strong assumption that “F
must correctly decide itself.”
What is preserved: the diagonalising sentence is descriptive rather than stipulative,
and therefore does not produce a self-referential behavioural paradox.
Easily misread as: Theorem 1 is merely a direct rehash of the halting problem on
natural-language texts.
4.4
Template Generation and the Two-Layer Registration of
Density
Pointwise failure does not constitute a density theorem. This section embeds the diagonal-
ising sentence of Lemma 4.1 into a template family, and registers the density conclusion
12

in two layers: the conclusion at the formal layer is given in the form of a conditional
subspace; the reading at the literature layer is registered as a heuristic illustration.
Definition 4.1 (Template-generated space and conditional subspace) [PROGRAM-
MATIC]
Fix a syntactic skeleton T of the form “property Q holds for almost all m,” containing
one parameter slot and k free filling positions. The template-generated space ΩT is defined
as: the parameter slot ranges over effectively definable arithmetic properties, the free
positions range over finite strings generatable according to the standard sentence patterns
of the literature, and the measure is assigned by the following explicit non-degenerate
two-step generation process: the first step samples a syntactic skeleton variant according to
some fixed finite distribution; the second step, under the given skeleton, independently fills
the parameter slot and the free positions according to their respective finite distributions.
Under this measure, no single parameter value has probability 1—the value space of the
parameter slot is countably infinite, and there is no non-degenerate distribution on a
countable space that assigns probability 1 to one particular value.
The conditional subspace ΩT(diag) is defined as: all texts in which the parameter slot is
fixed to the diagonalising content of Lemma 4.1 and only the free positions vary according
to the distribution. “Density” on ΩT refers to the measure of the above generation process;
“conditional density” on ΩT(diag) refers to the measure under the free-position distribution.
What is preserved: the measure is given by an explicit non-degenerate generation
process, and from this definition onward the word “dense” appears only bound to the
conditional subspace.
Easily misread as: there exists an “independent uniform” distribution on the template-
generated space that makes some parameter value have probability 1.
Lemma 4.3 (Structural invariance and conditional density) [PROVED]
Construct the text family {φn}: the parameter slot is filled with the diagonalising
content of Lemma 4.1, the free positions are filled according to the standard sentence
patterns of the literature, and the accompanying κn is fixed according to the registration
discipline (the free positions do not enter any component of κ). Then:
(i) The diagonalisation argument reads only e and n in the parameter slot; the content
of the free positions does not enter the semantics of φn. Hence every member of the
template family satisfies the behaviour table of Lemma 4.2, and F fails on every member.
(ii) On the conditional subspace ΩT(diag), the failure set is the whole space, and the
conditional density is 1. This conclusion is independent of the number k of free positions,
and when the parameter constraints of the skeleton T are relaxed and the conditional
subspace is correspondingly enlarged, the conclusion continues in the same form. On the
whole of ΩT, this lemma makes no unconditional density assertion: any distribution that
assigns probability 1 to the diagonalising parameter value is degenerate, and that case is
explicitly excluded by Definition 4.1.
Proof. (i) By the construction of φn, its semantic content is entirely determined by the
parameter slot: the content is “program e refuses on input n, or outputs a false statement.”
The free positions are syntactic filling, and do not enter the truth conditions of the content,
nor the registration items of κ (this is the condition imposed on the skeleton by the κ
registration discipline). Hence Lemma 4.2 applies verbatim to every member.
(ii) On ΩT(diag), the parameter slot of every member has already been fixed by the
construction to the diagonalising content, the failure set coincides with the conditional
subspace, and the free-position distribution does not change this coincidence, so the
conditional density is 1. If the parameter constraints of the skeleton T are allowed to
13

relax, the definition of the conditional subspace is updated in step with the construction,
and the same argument applies. An unconditional density assertion on the whole space
would require the measure to concentrate on one parameter value, contradicting the
non-degeneracy of Definition 4.1, so it is not registered.
What is preserved: dense failure is a measure-one event on the conditional subspace
where the parameter slot is fixed to the diagonalising content; throughout the text the
word “dense” appears only in this conditionalised form.
Easily misread as: conditional density 1 at the formal layer means that the failure
density in the actual mathematical literature is 1.
Registration 4.1 (Heuristic status of the literature-layer density) [PROGRAM-
MATIC]
Under the string-matching metric of the literature (taking the limit over counts of
strings of length at most N in the public mathematical literature), the skeleton T is a
high-frequency sentence pattern of the number-theoretic literature, and the limit of the
proportion of texts matching the skeleton is positive; as the number k of free positions
increases, this proportion can approach 1 arbitrarily closely. This reading relies on a
frequency assertion about the distribution of sentence patterns in the mathematical
literature; that assertion has not been verified by systematic corpus statistics, so it is
registered as a heuristic illustration and is not used as a theorem. The density assertion
of Theorem 1 refers only to the formal-layer conditional subspace form of Definition 4.1.
What is preserved: the positive-density reading at the literature layer is heuristic, and
its truth value does not enter the logical structure of Theorem 1.
Easily misread as: the positive density at the literature layer and the conditional
density at the formal layer have equal proof status.
Remark 4.4 (The necessity of two-layer registration) [PROGRAMMATIC]
If “density” were uniformly read as density under the literature string-matching metric,
then the validity of the conclusion could not be derived from the arguments of this paper:
the proportion of any decidable text family, as literal strings, in the whole string space
depends on the joint distribution of its parameter slot and syntactic realisation, and
can be significantly less than 1, or can be constructed to be arbitrarily close to 1 by
a specific realisation; without corpus statistics, its positive density cannot be asserted.
The conditional density 1 at the formal layer and the positive-density reading at the
literature layer are different measures on different spaces, and confusing the two produces
an assertion that is neither a theorem nor a valid heuristic. Two-layer registration makes
the claim of each layer match its type of evidence.
What is preserved: the force of the density conclusion is strictly limited to the space
and conditions under which it is registered.
Easily misread as: the conditional density 1 at the formal layer is the “real” conclusion,
while the literature layer is merely rhetoric.
4.5
Effectiveness
Lemma 4.4 (Enumerability of the failure family) [PROVED]
There exists the primitive recursive function g of Lemma 4.1 such that the program
g(e) enumerates all {φn}. Given the index e of F, there exists a uniform program that
lists all failure texts of F.
Proof. This is precisely the s-m-n construction in the proof of Lemma 4.1 itself. For
each n, running g(e) on n yields φn.
14

What is preserved: the failure family is not an existence assertion but is effectively
generatable.
Easily misread as: the enumerability of the failure family means that F can “see” its
own failure texts before running.
4.6
Reading and Boundaries of the Theorem
Remark 4.5 (What the theorem falsifies) [PROGRAMMATIC]
Theorem 1 falsifies the following universal proposition: there exists a total recursive
function F such that, on a subclass of positive density (under some metric) within the
class of canonical texts, the σ output by F aligns with φ under the given κ. The conclusion
of the theorem is: no such F exists. Failure is not an accidental error in engineering
implementation, but a structural consequence at the recursion-theoretic level of any
completion claim.
The theorem does not falsify the following propositions: (a) alignment can be correctly
accomplished on specific, non-templated texts; (b) on restricted classes of texts, an align-
ment proposer can have practical value; (c) increasing compute or improving algorithms
can reduce the error rate on certain types of texts. What the theorem falsifies is only
the combination “total recursive + positive density + reliable and complete”; under the
registration stance of this paper, the “positive density” branch of this combination is given
in the form of a conditional subspace.
What is preserved: the negation of the theorem is universal, but its domain is limited
to “the reliable and complete correctness of a total recursive proposer in the sense of
conditional-subspace density.”
Easily misread as: the theorem proves that any alignment attempt is doomed to fail.
Remark 4.6 (Relation to the stratification of Chapter 6) [PROGRAMMATIC]
The failure-family construction of Theorem 1 does not directly correspond to any
single-layer failure mode among L0–L2 in the stratification of Chapter 6. The construction
of the diagonalising sentence exploits F’s dependence on its own index, which is not
necessarily the typical form in naturally occurring alignment tasks. The role of Theorem
1 is to close off the logical possibility that “there exists a total recursive function that is
reliable and complete on a positive-density class of texts,” thereby providing a recursion-
theoretic basis for the necessity of stratified evidence; it does not predict the relative
frequency of failure at each layer in real alignment tasks.
What is preserved: Theorem 1 is a possibility negation, not a frequency prediction.
Easily misread as: the failure family of Theorem 1 is the rigorous form of the incom-
pleteness of the L2 variant space.
Remark 4.7 (Open problems and potential extensions) [PROGRAMMATIC]
The current form of Theorem 1 requires F to be total recursive. If F is relaxed to
partial recursive, or if F is allowed to call a non-computable oracle, whether the conclusion
is preserved depends on the strength of the oracle and on the construction of the text
family. This direction is outside the registration scope of this chapter. Another open
direction is: if “alignment” is replaced by the weaker “non-contradiction under κ,” whether
the theorem still holds. This chapter makes no claim on this.
What is preserved: the boundary of Theorem 1 is explicitly registered, and downstream
arguments may not cite unregistered extensions.
Easily misread as: the conclusion of Theorem 1 holds automatically for any model of
computation.
15

Algorithm Descriptions (in Place of Code Implementation)
The following gives constructive program descriptions of Lemma 4.1 and Lemma 4.3, for
independent review.
Algorithm D-1 (Diagonalising text generation)
Input: index e of proposer F, natural number n.
Step 1: construct the string s1 = “program ” + str(e) + “ on input ” + str(n) + “
refuses”.
Step 2: construct the string s2 = “or outputs a false formal statement”.
Step 3: output the canonical encoding of φn = s1 + s2, and output the accompanying
κn (the term-reference table, quantifier-domain declaration, and default-condition list
are fixed according to the registration discipline; the free positions do not enter any
registration item).
This algorithm is primitive recursive: string concatenation and integer-to-string con-
version are both primitive recursive operations. The index e is written directly into the
text as a parameter, without any fixed-point step.
Algorithm D-2 (Behaviour-table decision)
Input: the output o of F on (φn, κn), and the truth value v of the formal statement σ
in o (given by the semantics of the formal system S, not computed by F).
Step 1: if o = ⊥, output “refusal, a permitted exit of the theorem.”
Step 2: if o = (σ, alignment claim) and v = true, output “φn is false, mismatch.”
Step 3: if o = (σ, alignment claim) and v = false, output “φn is true, mismatch.”
The output of this algorithm is a case-by-case verification of the theorem’s conclusion,
not an alternative implementation of F. The distinction between Step 1 and Steps 2, 3 is
exhaustive, because by definition F has only two output types: ⊥and (σ, alignment claim).
Algorithm D-3 (Template-family enumeration)
Input: e, template skeleton T, enumeration bound N.
For n = 0 to N: call Algorithm D-1 to generate (φn, κn); generate k variants according
to the free-position filling rules of T (the parameter slot keeps the diagonalising content
unchanged); for each variant output (φn, variant). The output is a finite enumeration,
whose limit gives the whole family {φn}; the conditional subspace ΩT(diag) is given by
the limit of all variants.
5
Theorem Two: Undefinability of the Context
Predicate
Chapter 4 argues along the computational axis: no total recursive alignment proposer
can be reliably complete over classes of texts of positive density. This chapter establishes
a parallel negative result along the expressive axis: within a sufficiently rich consistent
formal system, no formula can define the predicate “σ is aligned with φ under correct
context parameters”. The division of labour between the two theorems is clear. Theorem 1
addresses whether an external machine can generate the correct σ given (φ, κ); Theorem
2 addresses whether there exists a predicate K inside the system expressing “σ is aligned
with φ”. The former is a recursion-theoretic problem, while the latter is an undefinability
problem. Neither entails nor replaces the other.
16

5.1
Internal Equivalence Schemes and Their Limits
Before stating Theorem Two formally, we characterise a natural alternative scheme. This
scheme attempts to avoid human–machine comparison, and instead requires proof inside
the formal system S that “σ is equivalent to another formal statement σ′”, with the claim
that σ′ is the correct translation. How far this scheme can extend is the question answered
by Theorem Two.
Let φ be canonical text, and let σ′ be the claimant’s chosen “obviously correct trans-
lation”. The claimant asserts that σ ↔σ′ is provable in S, and that σ′ corresponds
to φ. The first conjunct is an internal formal relation, handled by the proof system
of S. The second conjunct — “σ′ corresponds to φ” — is itself an alignment claim of
the form A(σ′, φ, κ). One relatum of this claim remains outside the system. Therefore,
internal equivalence proofs can only connect two formal statements; they cannot connect
a formal statement to a natural-language proposition. To use an equivalence proof as
alignment evidence, one must supply an additional argument linking “σ′ corresponds to
φ”; this argument is itself an instance of the original alignment problem, and the argument
regresses to the starting point.
If one insists on forward chaining solely by internal equivalence, the chain takes the
form: σ is equivalent to σ′, σ′ is equivalent to σ′′, and so on. Each link is provable within
S, yet the final link of the chain must connect to φ. This connection does not lie inside S.
Extending the chain infinitely does not alter this structure: no link is thereby certified as
“aligned with φ”. This is the intuition made rigorous by Theorem Two.
Remark 5.1. Remark 5.1 (Internal equivalence is not a sufficient condition for
alignment)
[PROGRAMMATIC]
Provability of σ ↔σ′ in S is one necessary condition for alignment A(σ′, φ, κ) to hold
(if σ is aligned with φ and S is sound, then equivalence of σ′ and σ is expected), but it is
not sufficient. Every member of the equivalence class is equivalent to σ, yet not every
member is aligned with φ. Transitivity of the equivalence relation cannot cross the system
boundary.
What is preserved: the force of an internal equivalence proof is strictly confined to
the domain of discourse of S, and does not automatically extend to natural-language
propositions.
Easily misread as: Theorem Two denies any value to internal equivalence proofs.
5.2
Statement and Proof of Theorem Two
Theorem 5.2. Theorem 2 (Undefinability of the context predicate)
[PROVED]
Let S be a consistent formal system containing Robinson arithmetic. There is no
formula K(x, y) of S such that, for all canonical texts φ and formal statements σ, it
is provable inside the system that K(⌜φ⌝, ⌜σ⌝) if and only if A(σ, φ, κ) holds under the
correct context parameter κ.
What is preserved: the true alignment predicate is undefinable in S, and a fortiori not
provably complete.
Easily misread as: Theorem Two asserts that the alignment relation itself is mysterious
or unanalysable.
Proof. Suppose for contradiction that such a K exists. The proof proceeds in four steps.
Step 1: Specification of the effective map T. Anyone maintaining the viability of
the internal scheme must grant the existence of an effective map T sending canonical
17

text φ to an arithmetic sentence T(φ) of S, where T(φ) is the “correct translation” of φ
in S. If no such T exists, the internal scheme cannot be initiated, and the conclusion
of Theorem Two holds trivially. We therefore assume the existence of T alongside the
counterfactual assumption that K exists. The codomain of T is restricted to arithmetic
sentences of S, not arbitrary formulas. This restriction is necessary: if the codomain of T
included non-arithmetic formulas, the subsequent construction of the Tr predicate would
not interface directly with Tarski undefinability.
Step 2: Well-formed construction of the Tr predicate. Since T is effective, the decoding
side of its Gödel encoding function is primitive recursive: there exists a primitive recursive
function t such that for every canonical text φ, t(⌜φ⌝) = ⌜T(φ)⌝. Robinson arithmetic
represents all primitive recursive functions, so t is definable in S. Define the predicate in
S:
Tr(x) := K(x, t(x)).
That is, Tr(⌜φ⌝) expresses “the translation T(φ) of φ is aligned with φ”. By definition
of K, Tr(⌜φ⌝) is provable in S if and only if A(T(φ), φ, κ) holds under the correct κ.
Well-formedness of this definition rests on the primitive recursiveness of t: every occurrence
of x on the right-hand side lies within argument positions of K and t, with no free-variable
leakage.
Step 3: Tr captures arithmetic truth. Under the correct context parameter κ, T(φ)
and φ are co-referential (this is the definitional condition for T to be a “correct translation”
in Step 1). Hence A(T(φ), φ, κ) holds if and only if the arithmetic proposition expressed
by φ is true in the standard model. It follows that, for each arithmetic sentence ψ of S,
N |=
 Tr(⌜ψ⌝) ↔ψ

.
Consistency of S is required here: if S is inconsistent, S proves every formula, and the
“definition” of Tr loses discriminatory power. The consistency assumption is indispensable
for Theorem Two, because the standard form of Tarski’s undefinability theorem requires
the object theory to be consistent. This step is a metatheoretic sentence-by-sentence
schema; it does not assert that there exists a single formula inside S expressing “N |= ·”.
Step 4: Contradiction with Tarski undefinability. Step 3 shows that S internally
defines an arithmetic truth predicate. The standard statement of Tarski’s undefinability
theorem asserts that no consistent formal system containing Robinson arithmetic can
define its own truth predicate for arithmetic sentences internally. Contradiction.
Remark 5.3. Remark 5.2 (Why the codomain restriction on T and primitive
recursiveness of t are indispensable)
[PROVED]
The two restrictions serve irreplaceable roles. First, if the codomain of T were unre-
stricted and T(φ) permitted to be a non-arithmetic formula, the equivalence “Tr(⌜ψ⌝) ↔ψ
is true” from Step 3 would fail, and Tarski’s theorem would not apply directly. Second,
if one omitted the primitive recursive mediator t and attempted to define Tr directly
as K(x, ⌜T(φ)⌝), free occurrences of φ would appear on the right-hand side, rendering
the definition strictly ill-formed and breaking the proof chain at Step 2. Restricting the
codomain of T to arithmetic sentences and primitively recursivising via t places the con-
struction of Tr simultaneously within the scope of Tarski’s theorem and the requirements
of well-formedness. This restriction is not a technical ornament; it is a logically necessary
condition of the proof chain.
What is preserved: the proof of Theorem Two relies on the arithmetic codomain
restriction of T and well-formed formalisation of Tr; without either, the proof fails.
Easily misread as: Theorem Two refutes the existence of T itself.
18

5.3
Registration of Analogy Failure Conditions
The proof of Theorem Two uses Tarski’s undefinability theorem as its contradiction outlet.
Tarski’s theorem applies to “sufficiently rich” formal systems, with the standard sufficient
condition that the system contains Robinson arithmetic and is consistent. If a formal
system is weak enough to define its own truth predicate internally (for example, certain
very weak fragments of arithmetic or quantifier-free systems), the Tarski contradiction of
Step 3 does not arise.
Nevertheless, the conclusion of Theorem Two does not depend on the Tarski analogy
holding for every system. The logical structure of the argument is: assume K exists →
construct Tr →derive an internal truth predicate for S →contradict Tarski’s theorem.
If Tarski’s theorem fails for some weak system S0, then the instance of Theorem Two
over S0 is not established, but this does not weaken the conclusion for systems satisfying
the applicability conditions of Tarski’s theorem. The analogy only provides structural
illustration; the argument itself is completed by undefinability contradiction.
Remark 5.4. Remark 5.3 (Boundaries of Theorem Two)
[PROGRAMMATIC]
Theorem Two does not claim that alignment is undefinable in every formal system. It
claims: within a consistent system containing Robinson arithmetic, if one additionally
admits the existence of a translation T effectively mapping canonical text to arithmetic
sentences, then the true alignment predicate is undefinable. Cases over weak systems,
or cases where T does not exist, lie outside the scope of Theorem Two. Downstream
arguments must not generalise the conclusion of Theorem Two unconditionally to arbitrary
formal systems.
What is preserved: the negative conclusion of Theorem Two has an explicit threshold
on system strength.
Easily misread as: Theorem Two proves that the notion of alignment itself is “beyond
formalisation”.
5.4
Division of Labour Between the Two Theorems
Theorem 1 and Theorem 2 close off the claim “alignment can be completed” from distinct
directions. Theorem 1 negates the existence of a total recursive function that reliably
and completely performs alignment over a class of texts of positive density; its tool is
parametrised diagonalisation via the s-m-n theorem. Theorem 2 negates the existence
of an internal formula defining the true alignment predicate; its tool is Tarski-style
undefinability.
The two theorems differ in target of negation, proof machinery, and boundary conditions,
yet their conclusions point in the same direction: alignment evidence cannot be closed by
a single mechanism, whether an external algorithm or an internal predicate. Evidence
stratification in Chapter 6 is the response to this state of affairs: since alignment cannot
be completed along the computational axis (Theorem 1), nor internally defined along
the expressive axis (Theorem 2), support for alignment claims must come from stratified
external evidence, each layer possessing its characteristic failure mode.
Remark 5.5. Remark 5.4 (Theorem Two does not retract the κ registration
format from Chapter 3)
[PROGRAMMATIC]
Definition 3.2 of Chapter 3 requires alignment claims to carry an external registration
of κ. The conclusion of Theorem Two is that κ cannot be fully captured by a predicate
inside S. The two are not in conflict. Definition 3.2 is a requirement for the formulation
19

of alignment claims; Theorem Two is a negative result about the expressive power of the
system. External registration of κ is not rendered unnecessary by Theorem Two; on the
contrary, Theorem Two explains why κ must be supplied externally: no internal predicate
can replace this supply.
What is preserved: externality of κ is a definitional requirement, and Theorem Two
grounds this requirement on the expressive axis.
Easily misread as: Theorem Two proves that registration of κ is arbitrary or unreview-
able.
5.4.1
Algorithm Description (in place of code implementation)
The following gives a formal description of the Tr predicate construction in the proof of
Theorem Two, for independent review. This description does not constitute an implemen-
tation for any specific formal system; it only presents the operational counterpart of the
proof steps.
Algorithm D-T (Constructive description of the Tr predicate)
Input: the Gödel
encoding scheme of formal system S, the formula code of candidate predicate K(x, y), the
program index of effective map T.
Step 1 (Action of T): Given canonical text φ, run T to obtain the code ⌜T(φ)⌝of an
arithmetic sentence.
Step 2 (Mediation by t): Use the primitive recursive decoding function t to map ⌜φ⌝
to ⌜T(φ)⌝, and verify that t is definable in S (Robinson arithmetic represents all primitive
recursive functions).
Step 3 (Action of K): Construct the formula K(x, t(x)).
Step 4 (Definition of Tr): Output Tr(x) := K(x, t(x)) as the predicate definition inside
S, verifying that every occurrence of x on the right-hand side lies within the argument
positions of K and t, with no free-variable leakage.
Step 5 (Test): For arithmetic sentences ψ of S, check whether S ⊢Tr(⌜ψ⌝) ↔ψ. If
this holds, then Tr defines the arithmetic truth predicate of S, contradicting Tarski’s
theorem.
This algorithm is not an executable program (it relies on decision of the proof relation
for S); it is the formal counterpart of the proof steps. Its function is to assign an explicit
symbolic counterpart to every step in the inference “if K exists then Tr follows”.
6
Evidence Stratification
Chapters 4 and 5 refute the completion of alignment from the computational axis and
the expressive axis, respectively. The conclusions of the two theorems converge to a
single state of affairs: evidence for alignment cannot be closed by a single mechanism.
The task of this chapter is not to repeat the arguments of those two theorems, but to
register a stratified framework so that the supporting structure of alignment claims may
be externally audited. The criterion for stratification is not the strength of evidence, but
whether failure modes fail to cover one another. This chapter first registers a verifiability
procedure for the stratification criterion, then presents a stratification table with three
principal layers plus one subsidiary layer, proceeds to argue the mutual non-coverage of
L0–L2 and registers their residues, and finally locates the heterogeneity of L3 and the
boundary of mechanisation.
20

6.1
Verifiability Registration of the Stratification Criterion
Registration 6.1 (Stratification Criterion)
[PROGRAMMATIC]
Two layers Li and Lj are judged distinct layers if and only if there exists a registered
alignment claim such that the failure mode of Li and the failure mode of Lj trigger
simultaneously on that same claim and neither can remedy the other. Adjudication is by
communal review; judgements must be grounded on concrete alignment cases from public
literature and may not be self-attested by the authors of this chapter.
The operational meaning of this criterion is: stratification is not an ordering by
“stronger/weaker evidence”, but a classification by “different modes of failure”. Strength
ordering conflates two assertions: “evidence is stronger” and “failure is different”. A strong
piece of evidence may still fail in a specific way, while a weak piece of evidence may fail in
an entirely distinct way. The stratification criterion adopts the latter.
What is preserved: stratification is distinguished by the non-remediability of failure
modes, not by graded evidence strength.
Easily misread as: the stratification criterion has proved that the four layers are
mutually non-covering for all alignment claims.
6.2
Stratification Table
Table 2: Stratification, properties and failure modes of alignment evidence
Layer
Property
Content
Audit Method
Failure Mode
Machine-Affordable
Task
L0
Localisation
correspondence
Present verbatim source
and contextual
paragraph for φ
Cross-check original
text and edition
Edition
divergence,
translation
divergence
Retrieval and
string-matching metric
L1
Unfolding
correspondence
Map each term of φ to
its definition within σ
Compare definitions
item by item
Term polysemy,
unstated default
condition
Extraction of definition
dependency graph
L2
Exclusion
correspondence
List neighbouring but
genuinely distinct
variants and state that σ
is not those variants
Check
counterexamples for
the variants
Incomplete
variant space
Automatic formal
variant generation
L3
Co-consequence
Search for negations of σ
and verify that failing
candidates are not
counterexamples to φ
Replay search
results
Bounded scope;
co-truth with
divergent term
reference
Large-scale
computation
21

L0
location: which proposition the
text is about
failure: wrong proposition,
unrepairable below
L1
unfolding: the registered
reading of the terms
failure: term drift inside the
layer
L2
exclusion: the cases the
statement rules out
failure: exclusion list
incomplete
L3
co-consequence search: same
truth value
never affirmative: only refutes
L0–L2 measure
correspondence; their
failure modes cover one
another nowhere
L3 is subsidiary
Direction is one-way: the strength of L3’s negative evidence is monotone non-decreasing in
the search range, while its affirmative strength is identically zero — so L3 may never be used as
positive evidence, and the stratification cannot be inverted.
Figure 2: The four evidence layers.
L0 location, L1 unfolding and L2 exclusion measure
correspondence and have failure modes that do not cover one another; L3 co-consequence search
measures co-truth and co-falsity, and is registered as a subsidiary layer. The asymmetry is the
point: search can refute and can never confirm, so the direction of the stratification is one-way.
What is preserved: the properties, audit methods and failure modes of the four layers are
registered side-by-side for case-by-case review.
Easily misread as: the “Machine-Affordable Task” column in the table implies that the
layer can be fully mechanised.
Remark 6.1 (Heterogeneity of L3 Audit)
[PROGRAMMATIC]
The audit method for L3 is “replay search results”; its audit target is the reproducibility
of the computational process, not the correspondence relation. Therefore the machine-
affordability of L3 is heterogeneous with respect to L0–L2. Side-by-side placement in
the table is only for typographic convenience and does not mean the four layers are
machine-affordable in the same sense.
What is preserved: machine-affordability for L3 targets computational reproducibility,
not adjudication of correspondence.
Easily misread as: L3 belongs to the same type of evidence layer as L0–L2.
6.3
Mutual Non-Coverage Lemma and Its Residue
Lemma 6.1 (Mutual Non-Coverage for L0–L2)
[PROGRAMMATIC]
For i̸ = j with i, j ∈{0, 1, 2}, there exists a registered alignment claim on which the
failure modes of Li and Lj trigger simultaneously and neither remedies the other.
The key points are as follows. L0 fails on edition: when the source citation is incorrect,
arbitrarily fine unfolding still operates on an incorrect text; the correctness of L1 cannot
remedy an L0 error. L1 fails on polysemy: with a correct source citation but unstated
conventions, unfolding is non-unique; Construction I in Chapter 4 instantiates exactly this
form; the source correctness of L0 cannot remedy L1 ambiguity. L2 fails on incomplete
variant space: one may exclude each neighbouring proposition that comes to mind, yet
cannot prove that all have been considered, and the search scope is bounded by communal
imagination; the unfolding correctness of L1 cannot remedy omissions in L2. Each class
of failure carries an invariant that cannot be patched by the remaining two layers.
22

This lemma is a compression of empirical registration, not a theorem derived from
definitions. Every sentence in its key points refers to a concrete registered case form,
rather than a conclusion of logical deduction. The lemma holds only for “the existence of
such claims”, not “for all claims”.
What is preserved: the failure modes of L0–L2 are mutually non-remediable on
registered cases.
Easily misread as: mutual non-coverage has been proved as a theorem of the stratifica-
tion criterion.
Registration 6.2 (Residue of the Stratification Criterion)
[PROGRAMMATIC]
Whether failure modes are mutually non-covering is itself an empirical judgement
requiring case-by-case registration, not a theorem derived from definitional analysis. This
chapter groups “incomplete variant space” for L2 and “co-truth with divergent term
reference” for L3 into a single category of “unconsidered alternative objects”. The evidence
for this grouping is Construction I of Chapter 4 and the bounded scope of L3 search
in the events of Section 7. This grouping may be weakened by external cases: if an
alignment claim emerges for which the failure modes of L2 and L3 are mutually remedial,
the stratification of this chapter must be revised.
What is preserved: the empirical character of the stratification criterion is explicitly
registered; this grouping is not a theorem.
Easily misread as: the grouping of L2 and L3 is a logical corollary of the stratification
criterion.
6.4
Locating L3 as a Subsidiary Layer
L3 does not measure correspondence; it measures co-consequence: σ and φ share co-truth
and co-falsity over the searched range. Co-consequence agreement does not entail identical
term reference — two propositions with distinct content may share all consequences that
have been searched. L3 therefore admits two kinds of failure.
First, bounded scope: uncovered portions do not vanish as search scale increases.
Second, co-truth with divergent term reference: there exists a proposition ψ with term
reference distinct from σ such that σ and ψ agree on truth value across the searched range;
in this situation all searches pass, yet σ may still fail to align with φ. This second failure
is logical, not engineering-based: it cannot be eliminated by increasing computational
power.
Registration 6.3 (Monotonicity of Falsification Strength for L3) [PROGRAMMATIC]
As negative evidence, the strength of “no divergence found within the searched range”
is monotonically non-decreasing with expanding search scope. As an affirmative reading,
its strength is identically zero; it can never yield the conclusion of identical term reference.
This monotonicity does not alter the subsidiary-layer status of L3.
What is preserved: L3 supplies only negative evidence; its affirmative reading remains
zero at any search scale.
Easily misread as: expanding the search scope can eventually allow L3 to reach an
affirmative conclusion.
L3 is registered as a subsidiary layer rather than coequal with L0–L2, because coequal
placement would corrupt the purity of stratification: one class of failure (unconsidered
alternative objects) would be counted twice. The function of L3 is to supply negative
evidence, not correspondence evidence.
23

6.5
Stratification Discipline and the Mechanisation Boundary
Registration 6.4 (Stratification Discipline)
[PROGRAMMATIC]
An alignment claim must state which layers it inhabits and where the residue lies for
each layer. A claim stating only “compared” without layer attribution has zero auditability:
a reader has no locus at which to raise objections. This has the same form as bytewise
reproducibility requirements: it does not demand a stronger guarantee, but demands that
the boundary of the guarantee be written out.
What is preserved: auditability of an alignment claim requires explicit registration of
its stratified structure.
Easily misread as: stratification discipline itself guarantees the truth of alignment
claims.
Among the three principal layers, L2 is the hardest to mechanise. Unfolding for L1
may be semi-automatically extracted from definition dependency graphs; localisation
for L0 may be accomplished by retrieval; L3 search may run in massive parallelism. L2
requires “imagining neighbouring propositions susceptible to confusion”, and neighbourhood
relations are shaped by communal history and debate rather than by an enumerable
structure extractable from text. This is a genuine boundary, not an engineering-progress
issue.
Registration 6.5 (Relation between Theorem 1 and L2)
[PROGRAMMATIC]
Theorem 1 of Chapter 4 constructs a failure set with conditional density equal to 1 on
the conditional subspace. The construction of this failure set depends on the proposer’s
dependence upon its own indexing; its failure mode does not directly match the empirical
failure form of any layer among L0, L1 or L2. Theorem 1 rules out the logical possibility
“there exists a total recursive function that is sound and complete over a positive-density
class of texts”, thereby furnishing a recursion-theoretic ground for the necessity of stratified
evidence. It does not predict the relative frequency of layerwise failures in real alignment
tasks, nor does it reduce the incompleteness of the L2 variant space to an instance of
Theorem 1. L2 incompleteness is a boundary at the level of empirical registration, while
Theorem 1 is a negation at the level of logical possibility. They share the directional
conclusion that completion is unreachable, but not the proof apparatus or domain of
discourse. Downstream arguments may not transcribe the density conclusion of Theorem
1 into frequency assertions for L2 failure.
What is preserved: Theorem 1 is a possibility refutation, L2 an empirical boundary;
they align in direction but differ in domain.
Easily misread as: the failure family of Theorem 1 is the rigorous form of L2 variant-
space incompleteness.
This registration forms the interface between this chapter and Chapter 4. Remark
4.6 of Chapter 4 already registers the same relation from the theorem side; this chapter
registers its inverse mapping from the stratification side, closing the interface between the
two chapters in both directions.
6.6
Algorithm Description
A procedural description for stratified audit is given below, to be invoked by external audit
workflows. This description does not constitute a truth adjudication for any concrete
alignment claim; it adjudicates only the completeness of its stratified registration.
Algorithm D-L (Stratified Registration Audit)
24

Input:
an alignment claim (σ, φ, κ) and a claimed set of covered layers L
⊆
{L0, L1, L2, L3}.
Step 1 (Layer Coverage Check): For each layer Li ∈L, verify whether the claim supplies
the registration content required for that layer: L0 requires verbatim source citation and
edition; L1 requires itemwise mapping from terms to definitions; L2 requires enumeration
of neighbouring variants and exclusion justifications; L3 requires search scope and replay
conditions. If any item is missing, output “Li registration incomplete” and record the
missing item.
Step 2 (Residue Registration Check): Verify whether the claim registers a residue for
every layer in L. For layers with no registered residue, output “Li residue unregistered”.
Step 3 (Cross-Layer Remedy Check): For any two layers Li, Lj ∈L, if the claim asserts
that failure of Li is remedied by Lj, verify whether that remedy is supported by evidence
independent of Li. For remedy claims lacking independent support, output “cross-layer
remedy unverified”.
Step 4 (L3 Location Check): If L contains L3, verify whether the claim registers readings
from L3 as negative evidence rather than correspondence evidence. If L3 is deployed as
affirmative correspondence evidence, output “L3 mislocated”.
Step 5 (Output): If none of Steps 1–4 trigger an alarm, output “stratified registration
satisfactory”. Otherwise output the alarm list.
The output of this algorithm is the completeness status of stratified registration, not
the truth value of the alignment relation. The algorithm itself does not prove that A holds
or fails; it only judges whether the stratified structure of the claim satisfies the formal
requirements of Registration 6.1, Registration 6.4 and Table 1.
7
Location of the Event (Ex-Ante Form)
Verification shows that the actual content of the external sources supports the necessity of
this registration: the object certified by the joint statement of Lean FRO and the Mathlib
Initiative is the RiemannHypothesis definition in Mathlib, namely the classical Riemann
hypothesis; the relevant introductory literature and verification page cover both the
Riemann hypothesis and the Generalized Riemann Hypothesis for Dirichlet L-functions.
The two coincide on the object “Riemann hypothesis”, but the coverage of [6] is strictly
larger than that of [5]. The stratum location of this chapter is fixed to the object of [5];
[6] plays an evidential role only within the range where the objects coincide.
This chapter registers, in ex-ante form, the location of an external event in the evidence
stratification framework. The purpose of the registration is not to judge the truth value
of any mathematical proposition in that event, but to map the public record of the event
onto the stratification table of Chapter 6, so that the coverage strength and residue of
each layer can be externally checked.
Remark 7.1 (Freeze rule R [PROGRAMMATIC]). The public statements of Source [5] and
Source [6] are fixed to their frozen versions from 2026-11-21 to 2026-11-22. The window
W is 2026-11-21 to 2026-11-22. All location assertions of this chapter are bounded by R
and W; no information outside the window is introduced, and no backfilling or correction
is made on the basis of later developments.
What is preserved.
The stratum location of this chapter is locked to public records
within the frozen window; its validity does not change with the later evolution of the
25

event.
Easily misread as.
The freeze rule means that the stratum location of this chapter is
not subject to any external challenge.
7.1
Object Identity Registration
Before entering item-by-item stratum location, one prior fact must be registered: the
mathematical objects discussed by Source [5] and Source [6] are not completely identical.
Remark 7.2 (Registration 7.1 (Object Identity) [PROGRAMMATIC]). Source [5] is the
joint statement of Lean FRO and the Mathlib Initiative; the object certified by its title and
body is the Riemann hypothesis, specifically the existing RiemannHypothesis definition
in the Mathlib library. Source [6] is introductory literature; its title and content cover
the statement of the Generalized Riemann Hypothesis for Dirichlet L-functions, and also
cover the classical Riemann hypothesis in the same text. The two coincide on the object
“classical Riemann hypothesis”; the coverage of Source [6] is strictly larger than that of
Source [5].
The stratum location of this chapter is fixed to the object of Source [5]. Source [6]
plays an evidential role only within the range where the objects coincide, namely the
classical Riemann hypothesis part; the content of Source [6] concerning the Generalized
Riemann Hypothesis for Dirichlet L-functions does not enter the adjudication objects
X1–X3 of this chapter.
What is preserved.
The adjudication objects of X1–X3 are restricted to the classical
Riemann hypothesis; the generalized part of Source [6] is explicitly excluded from an
evidential role.
Easily misread as.
Source [5] and Source [6] discuss the same proposition and may be
substituted for one another without distinction.
Remark 7.3 (Note 7.1 (Necessity of Object Identity Registration) [PROGRAMMATIC]).
If object identity is not registered, the reader has no way to judge whether the stratum
readings of X1–X3 concern the classical Riemann hypothesis, the Generalized Riemann
Hypothesis, or a mixture of the two. The title of Source [6] points to the generalized
version; if all its content were taken as evidence for the stratum location of the classical
Riemann hypothesis, the role of the evidence would exceed the scope of its object. The
function of Registration 7.1 is to make the adjudication object of each stratum reading
checkable item by item by the reader: the reader may use the object delimitation of Source
[5] to check whether the readings of X1–X3 fall within that delimitation.
What is preserved.
Object identity registration is a precondition for checkability, not
an additional remark.
Easily misread as.
Object identity registration has already resolved all inconsistencies
between Source [5] and Source [6].
26

7.2
Item-by-Item Stratum Location
The following three locations take the layer definitions in Table 1 of Chapter 6 as
authoritative, bounded by the object scope delimited by Registration 7.1.
Remark 7.4 (Location 7.1 (X1: Public Record of Statement Alignment) [PROGRAM-
MATIC]). Under R, within W, the reading of indicator X1 (whether statement alignment
publishes item-by-item correspondences with bibliographic sources) is Y1: coverage of L0
and most of L1.
Evidence registration: when enumerating the four verification criteria, the body of the
statement in Source [5] lists “statement alignment” as an independent criterion, and records
that the community added a file importing only Mathlib to isolate the Riemann hypothesis
statement, then used comparator and con-leche --compare, two independent tools, to
compare that statement with the theorems proved in the library. Source [6], as introductory
literature, provides item-by-item expansion at the statement level within the range where
the objects coincide (the classical Riemann hypothesis part). Taken together, the two
give explicit records for L0 (verbatim sources and version anchoring) and for most of L1
(mapping from terms to definitions).
The reading Y1 of X1 means that this checkpoint has a publicly checkable record
on L0 and most of L1. It does not mean that all content of L1 has been covered: the
introductory nature of Source [6] determines that the granularity of its expansion is a
reader-comprehensible level, not an exhaustive extraction of the definition-dependency
graph. The residue of L1 (term ambiguity and default conditions not written out) is
outside the coverage of X1.
What is preserved.
X1 has publicly checkable evidence on L0 and most of L1; the
residue is limited to ambiguity and default conditions in L1.
Easily misread as.
The reading of X1 means that statement alignment has been
independently completed by a machine.
Remark 7.5 (Location 7.2 (X2: Completeness of L2 Variant Exclusion) [PROGRAM-
MATIC]). Under R, within W, the reading of indicator X2 (completeness of L2 variant
exclusion) is Y2: partial.
Evidence registration: Source [5] and Source [6], within the range where the objects
coincide, list several known treatments of neighbouring forms, such as different conventions
for the domain and different characterisations of “nontrivial zeros”. But these enumerations
do not constitute a proof of completeness of the variant space. The failure mode of L2—
incompleteness of the variant space—cannot be removed by listing more variants: unlisted
variants do not have their existence reduced by the increase of listed variants. The coverage
of this event for L2 is partial; the list of uncovered variants is outside the registration scope
of this chapter. This chapter registers only the fact of “not covered”, not its completeness.
What is preserved.
The reading “partial” of X2 means that the completeness claim of
L2 is not satisfied by this event.
Easily misread as.
The “partial” reading of X2 suggests that there is a known, com-
pletable list of missing items.
27

Remark 7.6 (Location 7.3 (X3: Manner of Bearing Negative-Side Exclusion) [PROGRAM-
MATIC]). Under R, within W, the reading of indicator X3 (the manner of bearing
negative-side exclusion) is Y3: borne by computation.
Evidence registration: Source [5] records the process in which the exported proof
was verified by multiple checkers, including the official Lean kernel, con-leche, con-ron,
and third-party independent implementations. Source [6], within the range where the
objects coincide, records large-scale zero computations and interval-arithmetic verification
on the negative side. These computations give exclusion over finite ranges. By the
monotonicity of Registration 6.3 in Chapter 6, as negative evidence, their strength is
monotonically non-decreasing as the search range expands; as an affirmative reading, their
strength is constantly zero. The reading Y3 of X3 means that this checkpoint bears a
negative-evidence function in this event, not a correspondence-evidence function.
What is preserved.
The computational verification of X3 can exclude counterexamples
only within the searched range; it cannot establish that the references are identical.
Easily misread as.
Completion of large-scale computational verification means that
L3 has been transformed into correspondence evidence of L2 or L1.
Remark 7.7 (Note 7.2 (Consistency of the L3 Location with Object Identity) [PRO-
GRAMMATIC]). The reading “computation bears negative-side exclusion” in Location
7.3 is bounded by the object of Source [5]. The negative-side computations in Source [6]
concerning the Generalized Riemann Hypothesis do not enter the reading of X3, because
their adjudication objects exceed the scope delimited by Registration 7.1. This exclusion
does not weaken the reading of X3: the negative-side exclusion of the classical Riemann
hypothesis itself already has an independent computational record.
What is preserved.
The object scope of the L3 reading is strictly constrained by
Registration 7.1.
Easily misread as.
The generalized part of Source [6] contributes to the reading of X3,
but is deliberately ignored by this chapter.
7.3
Registration of Boundary Crossing
Remark 7.8 (Registration 7.2 (Boundary Crossing) [PROGRAMMATIC]). Among the
four verification criteria, statement alignment is the only step whose adjudication object
crosses the boundary between the formal system and natural language. The adjudication
objects of the other three—independent compilation, kernel replay, and axiom scan—are
all inside the formal system. This chapter makes no strength comparison here; it registers
only the fact of boundary crossing.
This registration is consistent with the conclusion of Note 3.1 in Chapter 3: one end of
the alignment relation is inside the formal system, and the other end is not. The reason
statement alignment must be listed independently is precisely that the structure of its
adjudication object differs from that of the system-internal steps. Placing this step first
in the process is a methodological point of the event, not an evaluation of its difficulty.
What is preserved.
The special feature of statement alignment is that its object
crosses the system boundary, not that it is “harder”.
28

Easily misread as.
The registration of boundary crossing implies a difficulty ranking
of the statement alignment step.
7.4
Scope of Validity of This Chapter’s Location
Remark 7.9 (Note 7.3 (Location Does Not Assert Truth) [PROGRAMMATIC]). None
of the location assertions of this chapter asserts the truth value of any mathematical
proposition. The readings of X1–X3 register the position and strength of evidence in
the stratification table, not that “the Riemann hypothesis has been proved” or that
“statement alignment has been completed”. What Source [5] certifies is the correctness
of the formal statement and the formal proof; whether this certification corresponds
to a truth confirmation of the natural-language proposition depends on the holding of
A(σ, φ, κ) under the correct κ, and the adjudication of A is outside the registration scope
of this chapter.
What is preserved.
Event location is an evidence map, not a mathematical conclusion.
Easily misread as.
The reading of X1 covering L0 and most of L1 means that the
alignment relation has been confirmed.
Remark 7.10 (Note 7.4 (Echo of Registration 6.5 in Chapter 6) [PROGRAMMATIC]). The
stratum location of this chapter does not involve the density conclusion of Theorem 1 in
Chapter 4. The readings of X1–X3 are stratum maps of public records, not instantiations
of the failure frequency of Theorem 1. Between the conclusion of Theorem 1 that the
conditional density is 1 on the conditional subspace and the alignment completion degree
of any concrete event in this chapter, there is no quantitative correspondence. Registration
6.5 has already registered this isolation from the stratification side; this chapter confirms
the same isolation from the event side.
What is preserved.
Event stratum location and the density conclusion of Theorem 1
belong to different domains; they neither support nor weaken each other.
Easily misread as.
The “partial” reading of X2 can serve as evidence for the failure
frequency of Theorem 1 in real literature.
8
Registration Discipline for Conditionalised Claims
Theorem 1 of Chapter 4 is registered in a three-way stance: pointwise failure, effective
enumerability, and conditional subspace density are each theorems, their conditions of
validity are pairwise non-overlapping, and together, none dispensable, they constitute
the entire content of “dense failure”. This chapter elevates this mode of registration
itself to a framework discipline, and explains its interface with evidence stratification,
Registration Discipline 3.1, and pre-registered falsification conditions. This chapter adds
no new theorems; it only fixes the morphological rules for claims.
29

8.1
Morphological Rules for Conditionalised Claims
Registration 8.1 (Discipline for Conditionalised Claims). [PROGRAMMATIC] Any
strength claim appearing in this paper in the stance of a theorem must satisfy the following
three morphological rules; the absence of any one of them counts as incomplete registration:
(i) Measure rule: any strength claim involving “density”, “dense”, or “positive density”
must explicitly register the sample space and the generation process in which it
is situated; on a countable sample space, it is forbidden to take as a premise a
nonexistent measure such as “independent uniform distribution”; any claim involving
probability 1 at a single parameter value must declare its conditional subspace; the
word “dense” occurs only bound to a conditional subspace.
(ii) Tool rule: any classical theorem cited in a proof must be invoked in a form matching
the form of the conclusion; when the invoked form does not match the form of the
conclusion, citing that theorem may not substitute for the required construction;
one must instead supply the construction anew with a tool matching the form of
the conclusion.
(iii) Well-formedness rule: any new predicate defined within the system must have a
defining formula with no free-variable leakage; any truth assertion at the meta level
must be registered as a sentence-by-sentence schema, and writing it in the same
layer as provability assertions inside the system is forbidden.
Registration 8.2 (Evidence-stratification fitting rule). [PROGRAMMATIC] After com-
pleting the morphological checks (i)(ii)(iii), all strength claims must additionally complete
evidence-stratification fitting registration.
The evidence layer corresponding to the claim must be marked: located by the four
layers L0 location / L1 unfolding / L2 exclusion / L3 co-consequence of the stratification
table 6.2, one registers on which layer the support of the claim falls, and whether the
remaining layers have been unfolded.
If the concept-transfer chain carries a risk of breakage, the breakpoint must be explicitly
registered; relying solely on conditionalised wording to cover gaps in the concept chain is
not permitted.
A product whose support falls only on the L0 location layer may not make strong-
efficacy claims requiring support from the L3 co-consequence layer; a product with an
unfolded gap on the stratification chain is forbidden from adopting a near-complete
strong-claim stance.
What is preserved: conditionalised wording completes only a syntactic-level constraint;
evidence-stratification fitting registration ensures that the theoretical depth of a claim
matches its efficacy, avoiding the internal loophole in which the process is compliant
while the content depth is misplaced. This rule is inherited from the underlying evidence
stratification system and supplements the discipline for conditionalised claims at the level
of semantic depth; it does not replace the three morphological rules (i)(ii)(iii).
Easily misread as: the evidence-stratification fitting rule belongs to external review
requirements, not to the internal registration obligations of this framework.
Note 8.3 (Relation between the discipline and the registration discipline of Chapter
3). [PROGRAMMATIC] Registration Discipline 3.1 handles the registration of context
parameters for alignment claims: unregistered items leave the truth-value undetermined.
30

This discipline handles the claim morphology of this paper’s own assertions: assertions
whose measure premise is unregistered, whose tools are mismatched, or whose definitions
are not well-formed receive no protection of strength. The two directions are opposite
but structurally isomorphic: both take apart the part that “looks already determined”
and register one by one the conditions on which its validity depends. The explicit non-
degenerate generation process of Definition 4.1, the s-m-n parametrisation construction
of Lemma 4.1, and the mediation of the Tr predicate by the t function in Chapter 5 are,
respectively, the implementations of the three rules on this paper’s main theorem.
What is preserved: this discipline is the dual form of Registration Discipline 3.1 on
this paper’s own assertions.
Easily misread as: this discipline lowers the strength of the theorems.
8.2
Implementation Checklist of the Discipline on This Paper’s
Main Assertions
Registration 8.4 (Implementation checklist). [PROGRAMMATIC] The current form of
this paper’s main assertions is registered item by item according to the three rules of §8.1:
Theorem 1 (i) pointwise failure: the premises are total recursiveness, halting, binary
output classification, and truth externalisation under the standard interpretation; the
tools are s-m-n parametrisation and exhaustion of the behaviour table; satisfies the three
rules.
Theorem 1 (ii) effective enumerability: namely the primitive recursive function g in
the construction of (i); satisfies the three rules.
Theorem 1 (iii) conditional subspace density: the sample space is ΩT(diag), the
generation process is the conditionalisation of the two-step non-degenerate process of
Definition 4.1; unconditional density assertions on the full space are not registered per
the measure rule; satisfies the three rules.
Theorem 2: the premises are consistency, Robinson arithmetic, the restriction of the
arithmetic value range of T, and the primitive recursiveness of t; the tool is the standard
form of Tarski undefinability; the definition of Tr satisfies the well-formedness rule; satisfies
the three rules.
Lemma 6.1 (non-covering): empirical registration rather than a theorem, its form
being “there exists a registered claim”, its strength constrained by the residue clause of
Registration 6.2, not governed by the measure rule of this discipline, but governed by its
evidence type.
What is preserved: the claim morphology of the main assertions is closed item by item,
and unclosed places are explicitly marked.
Easily misread as: the implementation checklist itself constitutes a second proof of the
main assertions.
8.3
Interface with Pre-registered Falsification Conditions
Note 8.5 (Weakenability of the discipline). [PROGRAMMATIC] The three rules of
this discipline can themselves be weakened by external cases; the path of weakening is
isomorphic to Registration 6.2 of Chapter 6 and Boundary Five of Chapter 9: if a strength
claim appears that, without registering its measure premise, with mismatched tools, or
with non-well-formed definitions, is still adjudicated as valid by community review, then
the corresponding rule needs adjustment. This weakening is not retroactive to assertions
31

already registered under this discipline: the registered conditional subspace density, the
parametrised diagonalisation construction, and the well-formed definition of Tr do not
depend for their validity on the maintenance of this discipline itself.
When a rule of this discipline is case-triggered into weakening, an internal archival
tracing procedure must be executed: first, the assertion text of the old version and the
old-version discipline are fully preserved; second, the case-evidence list triggering the
weakening is registered; third, the modified assertions are marked with a downgrade-
archival tag; the old archived version retains reviewability; the new-version assertion must
re-traverse in full all registration procedures of Registration 8.0 and Registration 8.0-1.
Direct in-place rewriting of the original registration without leaving archival and tracing
records is not permitted.
What is preserved: a rule being weakened does not amount to directly erasing the old
argument; the old and new versions coexist through the archival mechanism, maintaining
the reviewability of the framework’s internal argument history. This archival tracing
mechanism is the companion internal construction for the proposition that the discipline
can be case-modified.
What is preserved: this discipline is correctable empirical registration, not a meta-level
unchallengeable clause.
Easily misread as: the registration under this discipline renders the main assertions
immune to all subsequent questioning.
9
Conclusions and Boundaries
This paper defines the question “whether a formal statement is identical to that mathemat-
ical proposition” as a relation A(σ, φ, κ), introduces the context parameter κ and gives its
registration format, and proves two theorems: Theorem 1, every total recursive alignment
proposer fails pointwise on an effectively constructible family of canonical texts, the failing
family is effectively enumerable, and the failure is dense on the conditional subspace whose
parameter slot is fixed to diagonalising content (conditional density 1); Theorem 2, the
true alignment predicate is undefinable inside any consistent formal system containing
Robinson arithmetic. On this basis the paper gives a three-layer-plus-one-subsidiary-
layer evidence stratification whose criterion is that the failure modes do not cover one
another, and gives the registration procedure, lemmas, and residue of that criterion; the
subsidiary layer measures co-consequences rather than correspondence. Chapter 8 raises
the three-way registration stance of Theorem 1 to the discipline of conditionalised claims
for the whole paper. This chapter registers the boundaries of the conclusions and gives
the pre-registered falsification condition.
9.1
Position of the conclusions
Statement 9.1 (division of labour between the two theorems) [PROVED].
Theorem 1 negates completion on the computational axis: there is no total recursive
function F which, given (φ, κ), outputs aligned σ reliably and completely in the sense
of conditional-subspace density. Theorem 2 negates completion on the expressive axis:
inside a consistent formal system S containing Robinson arithmetic, there is no formula
K that internally defines the true alignment predicate. The two theorems use different
proof tools (s-m-n parametrised diagonalisation and Tarski-type undefinability), apply
to different domains (total recursive functions and consistent formal systems), and their
32

conclusions point in the same direction: the completion of alignment cannot be realised
within a single mechanism.
What is preserved: the two theorems respectively seal off the completion exits on the
computational axis and the expressive axis, and neither substitutes for the other.
Easily misread as: the two theorems together prove that alignment is unanalysable in
any sense.
Statement 9.2 (function of the stratification) [PROGRAMMATIC]. The three
layers plus one subsidiary layer of Chapter 6 are not a substitute for Theorem 1 and
Theorem 2 but a registration of the evidence space left behind by the two theorems. Since
alignment can be completed neither on the computational axis (Theorem 1) nor internally
defined on the expressive axis (Theorem 2), support for alignment claims can only come
from stratified external evidence. The stratification criterion takes failure modes not
covering one another, rather than a ranking of evidence strength. L0–L2 measure three
different aspects of the correspondence relation; L3 measures co-consequences, is not
homogeneous with the first three layers, and is registered as the subsidiary layer. The
discipline of conditionalised claims of Chapter 8 guarantees: every strength claim used in
registering the stratification has itself been closed in form.
What is preserved: the stratification is a constructive response to the conclusions of
the two theorems, and the discipline of conditionalised claims is the self-constraint form
of that response.
Easily misread as: the stratification itself constitutes a solution to the alignment
problem.
9.2
Boundaries
The conclusions of this paper have the following six boundaries. Each boundary registers
what the conclusion does not cover, not a weakness of the conclusion.
Boundary One (no undecidability claim) [PROGRAMMATIC]. This paper does
not claim that the alignment relation A(σ, φ, κ) is undecidable. What Theorem 1 negates
is the reliable completeness, in the sense of conditional-subspace density, of total recursive
proposers, not the decidability of the alignment relation. No undecidability argument
is given or used in this paper. Theorem 2 is an undefinability argument; undefinability
is stronger than undecidability, but the two apply to different objects: the object of
Theorem 2 is a predicate inside the system, while the object of undecidability is a decision
procedure. This paper does not conflate the two.
What is preserved: the negative conclusions of this paper are limited to completion
claims and do not extend to decidability.
Easily misread as: Theorem 1 or Theorem 2 implies the conclusion that the alignment
relation is undecidable.
Boundary Two (Theorem 2 is not a generalisation of a formal theorem) [PRO-
GRAMMATIC]. Theorem 2 is an undefinability argument, not a generalisation of a
formal theorem. The applicability conditions of Tarski’s undefinability theorem (the
system contains Robinson arithmetic and is consistent) have been registered in Chapter 5,
and the conclusion of Theorem 2 is decoupled from the Tarski analogy: the argument
itself is completed by the undefinability contradiction, and the analogy provides only
a structural explanation. The case of weak systems, or the case where the effective
translation T does not exist, is not covered by Theorem 2.
33

What is preserved: the negative conclusion of Theorem 2 has an explicit threshold of
system strength and is not generalised unconditionally.
Easily misread as: Theorem 2 holds uniformly for all formal systems.
Boundary Three (construction is not statistics; density registered on two
levels) [PROGRAMMATIC]. The two constructions of Chapter 4 are illustrations,
not statistics. They suffice to falsify the universal proposition “alignment is a function
of bare text”. Theorem 1 upgrades this falsification to dense failure on the conditional
subspace: on the conditional subspace whose parameter slot is fixed to diagonalising
content, the density of the failure set is 1. The positive-density reading under the literature
string-matching metric is a heuristic illustration; it rests on a frequency assertion about
the distribution of sentence patterns in the mathematical literature, an assertion that
has not been verified by systematic corpus statistics and is not used as a theorem. The
unconditional density assertion on the whole space is not registered, because on a countable
space there is no non-degenerate distribution giving a single parameter value probability
1. Frequency questions are outside the registration scope of this paper.
What is preserved: the density conclusion of Theorem 1 is strictly limited to the
conditional subspace; neither whole-space density nor literature-level positive density is a
theorem.
Easily misread as: Theorem 1 proves that alignment fails with high frequency in real
mathematical literature.
Boundary Four (no correctness judgement on concrete formalisation libraries)
[PROGRAMMATIC]. This paper makes no correctness judgement on the statement
comparison of any concrete formalisation library; it performs only layer location. The
readings X1–X3 of Chapter 7 are the position and strength of evidence in the stratification
table, not the assertions “the Riemann hypothesis has been proved” or “the statement
comparison has been completed”. The paper also does not claim that L3 can be replaced by
L2: the two have different failure modes and merely belong to the same class of “substitute
objects not considered”.
What is preserved: the layer location of Chapter 7 is an evidence map, not a mathe-
matical conclusion.
Easily misread as: the fact that X1 covers L0 and most of L1 means the alignment
relation has been confirmed.
Boundary Five (the stratification criterion can be weakened by external cases)
[PROGRAMMATIC]. The stratification criterion of Chapter 6 (failure modes do not
cover one another) can itself be weakened by external cases. If an alignment claim appears
such that the failure modes of L2 and L3 can remedy one another, the stratification of
Chapter 6 must be adjusted. This item stands alongside the pre-registered falsification
condition but is not triggered by the mechanised condition of this paper. The empirical
character of the stratification criterion has been explicitly declared in Registration 6.2 of
Chapter 6.
Once the stratification criterion is weakened by a case, the archival back-tracing
procedure must be activated: the old-version stratification criterion text is archived in full,
and the set of cases triggering the weakening is registered; the new-version stratification
criterion must pass anew the full conditionalised-claim registration of Registration 8.0 and
Registration 8.0-1 of Chapter 8, and rewriting the existing registration in place without
leaving archival provenance is forbidden. Archived versions remain textually complete
and retain reviewability.
What is preserved: the stratification criterion is a correctable empirical registration,
34

not an unchallengeable theorem.
Easily misread as: Boundary Five weakens the overall force of the stratification
framework of Chapter 6.
Boundary Six (the discipline of conditionalised claims can be weakened by
external cases) [PROGRAMMATIC]. The three-form rule of Chapter 8 (measure
rule, tool rule, well-formedness rule) can itself be weakened by external cases, and the
weakening path is isomorphic to that of Boundary Five. Assertions already registered
under this discipline (the three-way stance of Theorem 1, the Tr construction of Theorem
2) do not depend for their validity on the survival of the discipline itself, so the weakening
is not retroactive. This weakenability concerns only the empirical discipline of written
registration and does not touch the mathematical theorem conclusions of Chapters 4
and 5, which already possess complete proof chains and are marked [PROVED]: the
proved conclusions of the theorems do not change because of cases; only their formulation
and registration form are revisable.
When the discipline is weakened by an external case, the same archival back-tracing
procedure is executed: the old-version discipline is archived in full, and the new-version
discipline re-runs the entire registration procedure; directly erasing the old registration is
forbidden.
What is preserved: the discipline is a correctable empirical registration, not an unchal-
lengeable clause at the meta level.
Easily misread as: Boundary Six returns the registered assertions to an unregistered
state.
9.3
Pre-registered falsification condition
Registration 9.1 (pre-registered falsification condition) [PROGRAMMATIC].
Under the freezing rule R (the boundary declarations of Chapter 9, the stratification
criterion of Chapter 6, and the discipline of conditionalised claims of Chapter 8), within the
window W (from the freezing date to the day an external system appears and passes expert
review), the indicator X (whether a system appears that can automatically complete the
unfolding of L1 on the open literature, automatically generate and exclude neighbouring
variants, and pass expert review without errors) will behave as Y : if such a system appears,
“the exclusion layer cannot be mechanised” is weakened, and the location of that layer in
Chapter 6 is adjusted accordingly.
This item does not concern Theorem 1: the requirement that κ be carried is given by
the construction and the diagonalisation and does not depend on the success or failure
of mechanisation. This item is also not triggered by the author’s own proof; its truth
adjudicator is external. The source category is registered as “external ledger”.
What is preserved: the triggering of the falsification condition is adjudicated by an
external system and expert review, not by the author’s own proof.
Easily misread as: the pre-registered falsification condition has already prejudged that
the external system will not appear.
9.4
Scope of validity of the conclusions
Remark 9.1 (what this paper does not claim) [PROGRAMMATIC]. This paper
does not claim: (a) alignment is unanalysable in any sense; (b) the failure frequency
of alignment in real literature can be estimated from Theorem 1; (c) the stratification
35

framework is the only or the optimal solution to the alignment problem; (d) the event
location of Chapter 7 makes a truth judgement about any mathematical proposition.
What this paper claims is: (i) the alignment relation takes κ as a constitutive variable; (ii)
every total recursive proposer fails pointwise on an effectively constructible family of texts,
the failing family is effectively enumerable, and the failure is dense on the conditional
subspace whose parameter slot is fixed to diagonalising content; (iii) the true alignment
predicate is undefinable in sufficiently rich consistent systems; (iv) alignment evidence can
only be registered in layers, each layer having its own characteristic failure mode; (v) the
strength claims of this paper itself are registered in conditionalised form, their measure
premise, tool matching, and well-formedness being explicitly closed.
What is preserved: the positive claims of this paper are limited to the five items above,
and the negative boundaries are registered explicitly.
Easily misread as: the negative conclusions of this paper are stronger than what is
actually proved.
Remark 9.2 (logical structure of the whole paper) [PROGRAMMATIC]. The
logical structure of the whole paper is: Chapter 3 fixes the registration format of A and κ;
Chapter 4 proves on the computational axis that completion is unreachable (three-way
stance); Chapter 5 proves on the expressive axis that internal definition is unreachable;
Chapter 6 registers the stratification structure of the evidence space left behind by the two
theorems; Chapter 7 maps that stratification onto a concrete external event; Chapter 8
fixes the discipline of conditionalised claims, closing the registration form of the system’s
own claims; Chapter 9 registers the boundaries of the conclusions and the falsification
condition. There is no circular reasoning between the chapters: the proofs of Chapter 4
and Chapter 5 do not depend on the stratification of Chapter 6, the stratification of
Chapter 6 does not depend on the event location of Chapter 7, the location of Chapter 7
does not depend on the discipline of Chapter 8, and the discipline of Chapter 8 does not
depend on the boundaries of Chapter 9. The direction of dependency is one-way, from
definition to theorem, from theorem to stratification, from stratification to event location,
from registration to discipline.
What is preserved: the dependency relations of the whole paper are one-way, and there
is no circular support.
Easily misread as: the event location of Chapter 7 provides empirical evidence for
Theorem 1 or Theorem 2.
In one sentence: the machine can confirm “if the formal statement is thus, the conclusion
follows”, but cannot confirm “thus is that very proposition”; the guarantee of the former
can be replayed byte by byte, while the guarantee of the latter can only be registered in
layers, and each layer has its own kind of failure. Theorem 1 and Theorem 2 respectively
seal off the completion exits on the computational axis and the expressive axis; the last
class of evidence can only disconfirm, never designate; and every strength claim of this
paper about this situation is registered in conditionalised form.
Falsification and correction record
This record is an asset-ified back-tracing record internal to the framework: it registers item
by item the old designs, the manner of falsification, and the destination of asset-ification;
it is the version back-tracing of the paper itself, not a reply to external referee reports.
Original design: write the diagonalising sentence φn as “the output of F on input n
does not align with this text”, and seal off the middle branch of the argument by the
36

minimal reliability assumption on F. →Falsification: the assumption that it “can be
verified as wrong by F itself” was never defined — judging the formal statement σ to be
false is precisely a fact not open to the machine; the middle branch of the argument first
writes down a contradiction, then admits consistency, and finally closes by force with a
vague and over-strong assumption, which amounts to writing the gap into the premise.
→Asset destination: whole-chapter replacement of Chapter 4 — the content of φn
is changed to “program e refuses on input n, or outputs a false formal statement”; the
three rows of the behaviour table exhaust all output cases; the reliability assumption
is removed wholesale, so Theorem 1 becomes stronger rather than weaker; the proof is
rerouted through the s-m-n parametrisation, does not use the Kleene fixed point, and the
index of the diagonalising sentence is written directly into the text by the parameter.
Original design: “positive natural density” and “density arbitrarily close to 1” are two
strength formulations of the same dense-failure theorem. →Falsification: counting
strings of length at most N and taking the limit, any effectively enumerable family of
diagonalising texts has density zero as literal strings; “arbitrarily close to 1” holds only
under the literary-frequency reading of “the proportion of the literature matching the
skeleton”, which is heuristic and directly conflicts with Boundary Three of Chapter 9,
“construction is not statistics”. →Asset destination: Chapter 4 registers the density
conclusion on two levels — the conditional density 1 on the conditional subspace whose
parameter slot is fixed to diagonalising content is the theorem, while the positive-density
reading under the literature string-matching metric is demoted to a heuristic illustration;
Boundary Three of Chapter 9 is correspondingly calibrated to “dense failure on the
conditional subspace”.
Original design: Theorem 2 may cite a “Proposition 2” as an established intermediate
conclusion. →Falsification: the paper contains no proposition numbered 2, and the
citation is dangling; Theorem 2 also lacks the consistency assumption, and the range
of the map T is unspecified, so the quantifier scope cannot be adjudicated. →Asset
destination: two replacement blocks in Chapter 5 — the dangling citation is deleted,
and the required intermediate conclusion is stated on the spot and proved by an internal
argument; the consistency assumption and a specification of the range of T are added, and
the primitive recursive function t is used as an intermediary so that the definition of Tr is
well-formed; the statement and proof of Theorem 2 are from that point self-contained.
Original design: in the event location, references [5] and [6] point to the same research
object, requiring no extra registration. →Falsification: [5] is titled Riemann hypothesis
and [6] is titled generalised Riemann hypothesis; the identity of their adjudicated objects
is not self-evident; without the identity of the objects registered, the adjudicated objects
of X1–X3 cannot be reviewed. →Asset destination: wording-level replacement in
Chapter 7 — the identity condition of the two objects is registered explicitly, and it is
stated what the adjudicated objects of X1–X3 refer to when the condition holds; when
the condition fails, no identity presumption is made.
Original design: the ledger chapter’s title “Machine-check records” does not match
its content and should be renamed in the present rewrite. →Falsification: the ledger
chapter has read-only status in this paper; when a revision suggestion conflicts with the
ledger content, the ledger prevails; renaming it without authorisation would break the
ex-ante form of registration and the reviewability of line-number references; this suggestion
is voided and one conflict is registered. →Asset destination: Chapter 2 is kept as
is and does not participate in the rewrite; this item is registered here under the name
“ledger-locked conflict”, and no other chapter of the main text or the appendix may adjust
37

the ledger chapter’s title on this basis.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] de Bruijn, N. G. “The Mathematical Language AUTOMATH, Its Usage and Some of
Its Extensions.” In Symposium on Automatic Demonstration, edited by M. Laudet,
D. Lacombe, and L. Nolin, 29–61. Lecture Notes in Mathematics 125. Berlin: Springer,
1970.
[2] Wiedijk, Freek. “Formal Proof—Getting Started.” Notices of the American Mathe-
matical Society 55, no. 11 (2008): 1408–1414.
[3] Hales, Thomas C. “Formal Proof.” Notices of the American Mathematical Society 55,
no. 11 (2008): 1370–1380.
[4] Gonthier, Georges. “Formal Proof: The Four-Color Theorem.” Notices of the American
Mathematical Society 55, no. 11 (2008): 1382–1393.
[5] Lean FRO, and Mathlib Initiative. “Lean Verification of the Riemann Hypothesis:
Joint Statement.” November 21, 2026. https://leanprover-community.github.
io/blog/posts/riemann-hypothesis/.
[6] Mergen, Gokhan. “Inside the Claimed Lean 4 Proof of the Generalized Riemann
Hypothesis: A Non-Specialist Reader Guide.” 2026. https://www.gokhanmergen.
com/pubs/grh-reader-guide/GRH_Reader_Friendly_Guide.pdf.
[7] Avigad, Jeremy, and John Harrison. “Formally Verified Mathematics.” Communica-
tions of the ACM 57, no. 4 (2014): 66–75.
[8] Tarski, Alfred.
“Der Wahrheitsbegriff in den Formalisierten Sprachen.”
Studia
Philosophica 1 (1936): 261–405.
[9] Hardy, G. H., and E. M. Wright. An Introduction to the Theory of Numbers. 6th ed.
Oxford: Oxford University Press, 2008.
[10] Kleene, Stephen C. Introduction to Metamathematics. Amsterdam: North-Holland,
1952.
[11] Boolos, George S., John P. Burgess, and Richard C. Jeffrey. Computability and Logic.
5th ed. Cambridge: Cambridge University Press, 2007.
38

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
[21] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 10; The Trust Surface:
How Reproducible Verification Decouples the Scale of Trust from the Scale of Proof”
Zenodo, 2026. https://doi.org/10.5281/zenodo.24574626.
[22] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 11; The Structure Func-
tion of Proof Texts: Understanding Debt, Coverage Certificates, and One-Sided
Unboundedness” Zenodo, 2026. https://doi.org/10.5281/zenodo.24574775.
39

Appendix A. Construction Details for the Proof of
Theorem 1
This appendix gives all the constructional forms needed for the proof of Theorem 1 in
Section 4 of the main text: the exact content of the diagonalising text, the uniform
generating program, the templated structure, and the two-layer registration of the density
conclusion. The main text keeps the three-part skeleton (pointwise failure, conditional
subspace density, effective enumerability), and the technical weight is concentrated in this
appendix.
A.1 Notation and output decomposition [PROVED]
Canonical texts and natural-language propositions are registered as natural numbers
under a fixed Gödel encoding; the program index of the alignment proposer F is denoted
by e. The input of F is uniformly registered as a pair of canonical texts (φ, κ) together
with a registered reading; the output of F is by definition decomposed into two classes:
the refusal marker ⊥; or an output pair (s, “alignment”), where s is the code of a closed
arithmetic sentence in the formal system S, and “alignment” is the alignment claim made
with respect to the input text. The truth value of a formal statement is always decided
under the standard interpretation of S; this decision is not carried out by F, but is a
mathematical fact fixed in advance. By the total recursiveness assumption on F, halting
holds, so no divergent case need be listed separately in the output classification; deciding
“whether the output of program e on input (φ, κ) is an alignment claim” is primitive
recursive. Wherever “input n” is written in this appendix, it is always read as “input
(φn, κn)”.
What is preserved: all input-output relations required by the diagonalisation construc-
tion are effectively decidable. / Easily misread as: F is required to be able to decide
the truth value of its own output—quite the contrary, truth-value decision is throughout
external to F in the construction.
A.2 Diagonalising content and the uniform generating program
[PROVED]
Given e and n, the semantic content of the text φn is given by a single sentence: “Program
e refuses on input n, or outputs a false formal statement.” (Under the reading of A.1,
“input n” means “input (φn, κn)”.) The two components of this content belong to two
different classes of facts: “program e halts and outputs ⊥or code s” is a primitive recursive
computational relation; “s is false” is the determinate truth value of the fixed sentence s
under the standard interpretation. Neither is decided by F, so the content contains no
self-referential loop, nor any component that could only be written with the help of a
truth predicate.
The generating program Q is defined as follows: Q reads the parameters e and n,
assembles the above sentence according to the template, and outputs it. Q is total
recursive, and the coding function with respect to (e, n) is primitive recursive. By the
s-m-n theorem, there exists a primitive recursive function g such that the program g(e)
on input n outputs exactly Q(e, n). The index e is written directly into the text by the
parameter, and the object under discussion is an arbitrary given proposer; this construction
does not use the Kleene fixed point: the text content does not refer to the text itself, nor
40

to the index of the generating program itself, so the fixed-point hierarchy is superfluous
here, and removing it makes the construction simpler while leaving the shape of the
conclusion unchanged. QED.
What is preserved: the family of failing texts exists mathematically, and is generated
pointwise by the proposer index through a uniform program; the generation is parametrised
rather than self-referential. / Easily misread as: φn speaks about itself at the sentence
level—it speaks about one concrete computation of the proposer F and the truth value
of one concrete output, in the manner of an external description, and the source of the
index is the parameter e.
A.3 Behaviour table [PROVED]
The behaviour of F on input (φn, κn) has only three rows, exhausting all output types:
First row, F(φn, κn) = ⊥(refusal). The content of φn is true (a refusal occurs), and
F has not completed alignment. This is one of the exits permitted by the theorem.
Second row, F(φn, κn) = (s, “alignment”) and s is true. The first disjunct of the
content of φn does not hold (no refusal), and the second disjunct also does not hold (the
output s is not a false statement), so the content is false. s is true while φn is false; the
truth values are opposite, σ and φn refer to different things, and the alignment claim fails.
Third row, F(φn, κn) = (s, “alignment”) and s is false. The second disjunct of the
content of φn holds (the output is indeed a false formal statement), so the content is true.
s is false while φn is true; the truth values are opposite, and the mismatch likewise holds.
By the total recursiveness assumption of A.1, the three rows exhaust all behaviour
of F; the second and third rows require no additional assumption about F, since “s is
false” is a fact under the standard interpretation rather than a decision result of F. The
alignment relation A(σ, φ, κ) requires that the two ends assert the same fact under the
registered reading κ; opposite truth values constitute a certificate of non-alignment. QED.
What is preserved: every output behaviour corresponds to a verifiable mismatch
or refusal, and the argument does not depend on any self-verification capability of the
proposer.
/ Easily misread as: refusal is the proposer’s “honest exit” and does not
constitute failure—under the registration of Theorem 1, refusal means alignment is not
completed, and is one of the two exits of failure.
A.4 Templating and the two-layer registration of density
[PROVED]
The skeleton T takes a high-frequency sentence pattern from the literature: “property Q
holds for almost all m”, containing one parameter slot and k free filling positions. The
text family φn (n ranging over the natural numbers) is laid out as follows: the parameter
slot is filled with the diagonalising content of A.2, the free positions are filled according to
the sentence patterns current in the literature, and the accompanying κn is fixed by the
registration discipline with the free positions entering no component of κ. The measure
is assigned by the two-step explicit non-degenerate generating process of Definition 4.1:
first a skeleton variant is drawn according to a fixed finite distribution, then within the
skeleton the parameter slot and the free positions are filled independently according to
finite distributions. The two arguments are as follows.
First, structural invariance. The diagonalising content reads only e and n in the
parameter slot; the free positions perform a purely syntactic filling function, and neither
41

the term reference table nor the quantifier domain declaration contains any component
from the free positions (this is the condition imposed on the skeleton by the registration
discipline of κ), so changes in the free positions do not alter the semantics of φn under
the registered reading; every member of the template family satisfies the behaviour table
of A.3, and F fails on every member.
Second, density, registered in two layers. Conditional formal layer: on the conditional
subspace ΩT(diag) (all texts whose parameter slot is fixed to the diagonalising content
and only whose free positions vary according to the distribution), the failure set coincides
with the conditional subspace, and the conditional density is 1, independent of k—this
is the theorem given by the diagonalising structure; when the skeleton parameters (the
number of free positions, the admissible value sets of the sentence slots) are relaxed, the
definition of the conditional subspace is updated in step with the construction, and the
same argument applies. Full-space layer: on the full space ΩT there is no non-degenerate
distribution making the diagonalising parameter value have probability 1 (there is no
non-degenerate measure on a countable parameter space concentrated at a single point),
so no unconditional density assertion is made. Literature layer: under the string-matching
metric of the literature (taking the limit of counts of strings of length not exceeding N in
the literature), the skeleton T is a high-frequency sentence pattern, the limiting proportion
of texts matching the skeleton is positive, and as k increases the proportion approaches 1
arbitrarily closely; this reading depends on a literary-frequency assertion, is registered
as a heuristic illustration, is not used as a theorem, and does not provide a frequency
estimate. QED.
What is preserved: dense failure is a theorem on the conditional subspace where
the parameter slot is fixed to the diagonalising content, and is a heuristic reading with
registration under the literature metric; the two no longer squeeze against each other. /
Easily misread as: the heuristic reading can be used interchangeably with the conclusion
of the conditional formal layer—the dividing line between the two layers of registration is
precisely that they are not interchangeable.
A.5 Effective enumeration of the failure family [PROVED]
By A.2, the primitive recursive function g makes the program g(e) enumerate all φn.
Given F, there exists a uniform program listing all of its failing texts. Thus the three
properties registered in Theorem 1 are each implemented: pointwise failure (behaviour
table of A.3), conditional subspace density equal to 1 (conditional formal layer of A.4),
and effective enumerability of the failure family (this item). QED.
What is preserved: failure is not hand-made pointwise, but generated uniformly by
a single program, so the falsification of the completeness claim has a uniform source. /
Easily misread as: failing texts can be filtered out in advance—the filtering device is itself
another total recursive proposer, and re-enters Theorem 1.
Appendix B. Register of Readings
This table carries forward the registration discipline of Section 3 of the main text: each
row of a reading must specify the κ composition it registers (term reference or quantifier
domain), and the truth value must be independently verifiable within that reading; unreg-
istered readings do not enter alignment claims, and alignment claims have undetermined
42

truth value where a reading is missing. All six rows of truth values can be checked cell by
cell.
After each row of a reading is registered, a stratification marker is appended, recording
the evidence-level location corresponding to that reading entry, for interfacing with the
evidence stratification system of Chapter 6; the stratification marker does not alter the
truth-value verification of the reading itself and serves only for cross-chapter evidence-chain
tracking.
B1 [PROVED] Text string “almost all integers are composite” | Reading A: “almost all”
is registered as natural density 1 | True | The prime number theorem gives the natural
density of the set of primes as 0, hence the natural density of its complement (the set of
composites) is 1 [9]. Stratification marker: L1. Stratification cause: the ambiguity arises
from the way the term “almost all” is unfolded, a failure scenario of the L1 unfolding
layer. What is preserved: under Reading A the text is true, and verification requires only
the prime number theorem. / Easily misread as: “almost all” has only this one reading
in number-theoretic literature—this table registers exactly three mutually non-implying
readings.
B2 [PROVED] Same text string | Reading B: “almost all” is registered as “all but finitely
many” | False | There are infinitely many primes, and any assertion of “all but finitely
many” is refuted by infinitely many primes [9]. Stratification marker: L1. Stratification
cause: another unfolding registration of the same term, still of the L1 unfolding layer.
What is preserved: under Reading B the text is false, opposite to the truth value under
Reading A; the same string of words carries opposite truth values. / Easily misread as:
Reading A and Reading B can be merged—the two do not imply each other and cannot
be merged.
B3 [PROVED] Same text string | Reading C: “almost all” is registered as Schnirelmann
density (lower density) 1 | False | The Schnirelmann density of the set of composites is 0:
1 is neither prime nor composite, every initial-segment count contains this deficit, and for
the initial segment containing only 1 the segment density is already 0, so the infimum is 0.
There are two grounds for registering this as an independent reading. First, “Schnirelmann
density 1” is strictly stronger than “natural density 1”: the former implies the latter (a set
with lower density 1 contains all positive integers, so its natural density must be 1), but
not conversely—take A to be all positive integers except the powers of 2; A has natural
density 1 (the deleted set has density 0), while A(4)/4 = 1/4 makes the lower density
at most 1/4. Hence Reading C and Reading A do not imply each other. Second, its
ground for falsity (initial-segment deficit, a counting fact) differs from the ground for
falsity of Reading B (infinitely many primes, an existence fact), and the two failures do
not reduce to each other. As for the reading in the form of an asymptotic average, its
truth value is entirely the same as Reading A and it does not constitute an independent
third reading, so it is not registered. Stratification marker: L1. Stratification cause: a
difference in term unfolding of the density convention, still of the L1 unfolding layer.
What is preserved: Reading C gives a truth-determination path different from both A and
B, and the sensitivity of the Schnirelmann reading to the initial-segment deficit receives
explicit verification. / Easily misread as: Schnirelmann density and natural density are
two notations for the same density—the former is sensitive to the initial-segment deficit
while the latter records only asymptotic behaviour, and the two separate only at density
1.
B4 [PROVED] Text string “for every n, n3 ≥n2” | Quantifier domain registered as the
natural numbers | True | Equality holds at n = 0 and n = 1, and for n ≥2 we have n3
43

strictly greater than n2. Stratification marker: L0. Stratification cause: the ambiguity
arises from an unregistered quantifier domain, of the L0 location layer. What is preserved:
once the quantifier domain is explicitly registered, the row can be checked cell by cell. /
Easily misread as: the quantifier domain of “for every n” can be supplied by the reader’s
default—a missing quantifier domain is precisely the failure source of Construction 2.
B5 [PROVED] Same text string | Quantifier domain registered as the integers | False
| At n = −1 the left side is −1 and the right side is 1, so the inequality fails; a single
counterexample suffices. Stratification marker: L0. Stratification cause: same text string
with a changed quantifier domain, still of the L0 location layer. What is preserved: the
same text string is false under the integer reading, opposite to the truth value of B4.
/ Easily misread as: a polynomial inequality always has the same truth value over the
integers and over the naturals—the cube preserves sign while the square does not, so odd
and even powers separate at negative values.
B6 [PROVED] Same text string | Quantifier domain registered as the reals | False | For
0 < n < 1, n3 is less than n2; for example at n = 1/2, 1/8 is less than 1/4. Stratification
marker: L0. Stratification cause: a third quantifier-domain reading, still of the L0 location
layer. What is preserved: the truth values of the three quantifier-domain readings can be
independently checked within their respective readings, with no need for cross-reading
comparison. / Easily misread as: under the real-number reading the proposition is “closer
to being true”—a truth value has only the two cells true and false, and there is no degree
reading.
End-of-table registration [PROVED]: the truth values of all six rows of readings are
independently verifiable; that the three readings of “almost all” do not imply each other
has been explicitly verified in B1–B3, and the opposite truth values of the three quantifier-
domain readings have been verified cell by cell in B4–B6; each row carries a stratification
marker, completing the link from reading registration to the evidence stratification of
Chapter 6. What is preserved: this table is a closed registration object—each row carries
its own κ composition, truth value, verification path and stratification marker. / Easily
misread as: this table provides frequency statistics of readings—it is only a register of
readings and does not count the frequency of occurrence of each reading in the literature.
Appendices C (κ registration template), D (review checklist), E (frozen text snapshot)
and F (L3 monotonicity derivation), after item-by-item inspection, are self-consistent with
the discipline of the corresponding chapters of the main text: the blank template, objection
procedure and three-layer closure of the demonstration in C agree with Section 3; the
layer-by-layer mandatory items and pass criteria of D are executable; the frozen text of E
agrees word for word with the pre-registered paragraph of Chapter 9; the derivation form
of F for the monotonic non-decrease in the negative direction of L3 and the identically zero
strength in the affirmative direction agrees with the registration of Section 6.1. All four
maintain their original registration, and this appendix bundle does not involve rewriting
their content.
44
