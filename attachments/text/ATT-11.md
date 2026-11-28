Semantic Grounding 11; The Structure Function of
Proof Texts: Understanding Debt, Coverage
Certificates, and One-Sided Unboundedness
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 27, 2026
Abstract
Machine verification can certify a proof of several hundred thousand pages
within a single day, while the reading of the human community has not yet begun.
This paper turns that gap into an observable that can be registered and, once the
registration background matches, re-checked, and it uses one three-family label
convention throughout: every numbered statement carries exactly one of [PROVED],
[MEASURED], [PROGRAMMATIC]. [PROVED] marks a statement with a complete
proof chain whose conclusion holds under the stated premises; definitions, conventions
and registration rules are not statements that can be true or false, so [PROVED] takes
a weak sense for them — they are part of the registration format, take effect without
proof, and what downstream arguments cite is the format itself. [MEASURED]
marks a numerical observation: it is evidence, not a theorem, and may not serve as a
premise for any proposition. [PROGRAMMATIC] marks a conjecture or a plan and,
unless marked otherwise, may not be cited by any downstream argument. Every
reading concerning the size, the file count or the time cost of a concrete library is
marked [MEASURED].
Fix a one-step verifiability budget h. A segment of a text is h-verifiable if it carries
a registration sheet that states the minimal description of the reader’s background,
the explicit material on which the verification rests and the measurement convention
of the budget, and that states in addition the in-layer confirmation record of that
layer — a human confirmation script or a machine-assisted confirmation record, one
of the two frozen — which must be independently replayable by a third party. A
compression chain covers the text if it carries a coverage certificate such that, for
every layer, the proposition identifier and the registration sheet number, the index
of the in-layer confirmation record, the machine-checked script of the inter-layer
transition, and the kernel equivalence check of the chain’s final conclusion against
the target conclusion can all be independently replayed. The understanding debt
D is the least number of layers of a chain that covers the text, carries a coverage
certificate, and has a replayable in-layer confirmation record at every layer. The
closure test recognises only replayable records, never the account of the writer of the
chain; that clause turns “some layer was confirmed within budget” from a statement
into a re-runnable action.
The skeleton of this quantity is the Kolmogorov structure function hx(k): the
length of the shortest among all sufficient descriptions of length at most k. Its
1

incomputability and the non-existence of a uniform approximation are used as
lemmas and are not re-proved here. The original contribution lies in the instantiation
and in two theorems. The instantiation is given under a frozen prefix-free encoding
convention and transmits a qualitative conclusion only: no computable algorithm
computes the exact value of D, and no approximation with an error bound uniformly
valid for all target texts exists; no comparison that depends on the numerical value
of a constant term is inferred from that instantiation.
The first theorem gives the explicit form of one-sidedness. Under a kernel seman-
tics that is call-by-need and terminating the forward envelope exists: verification
cost bounds the understanding debt by a computable function, that is, there is a
computable f with D(π, h) ≤f(M(π)) for every π, with f written out explicitly and
its slack on the hyper-operation scale registered. The reverse bound does not exist:
understanding debt cannot bound verification cost by any computable function, that
is, for every computable g there is a π′ with M(π′) > g(D(π′, h)). Each direction
is supplied by an explicit construction; the failure mechanisms differ and cannot
compensate one another; if the kernel abandons termination the forward envelope
fails, and the first half-sentence revives as a conditional theorem (Conditional State-
ment 4.1, which enters no downstream argument). The second theorem is lineage
calibration: no computable process can read a family of certified chains alone and
output the reliable verdict “the lineage has approached the shortest chain”; every
such verdict must import an independent lower-bound certificate from outside the
framework. Together the two mark the boundary: the one-sided bound exists and
has been constructed, the two-sided calibration does not exist and has been refuted
by reduction.
Measurable points carry a direction. Given a certified chain with replayable
in-layer records, its layer count and its coverage relations can be independently
re-checked, so only a registrable upper bound on D is delivered; to say that at least
k layers are needed excludes a whole class of objects and has no finite certificate.
The lineage can therefore be only an upper-bound curve: a single-point value means
little, the shape is what means something. Every concrete layer count must carry a
registration-sheet number and a certificate number.
The first observation is a conditionalised retrospective of the Riemann hypothesis
formalisation event. The size and time readings of that library are marked [MEA-
SURED]: they are evidence, not theorems. Under the coarse h that takes a page
as a layer and a person-hour as the budget, the event supplies the first point of an
open upper-bound reading. That bound is coarse in three identifiable respects: h is
extremely coarse and verifiability differs enormously from page to page; open items
make the chain longer than the page count; and with pages as layers there is no
per-layer confirmation record, so the differences in verifiability enter no replayable
channel. It is therefore not an empirical test of any theorem; it supplies a real-world
counterpart of the construction.
Conclusions and boundaries: h is a registration parameter, not a universal
constant, and no universal layer count is given for any concrete h; the lineage is only
a certified upper-bound curve and may not be used to announce that the optimum
has nearly been reached; no independent audit of any concrete formalisation library
is undertaken, and no judgement on the mathematical content of such a library is
made.
Keywords: structure function; understanding debt; verifiability budget; coverage certifi-
cate; in-layer confirmation record; lineage calibration; incomputability.
2

1
Introduction
In November 2026, a Lean formalisation library for the Riemann hypothesis passed
community verification within a single day: approximately 17.37 million lines, more than
170,000 files, depending only on Mathlib, completing statement comparison, independent
compilation, kernel replay, and axiom scanning according to pre-announced standards
[measurement]. All figures of scale and elapsed time above are transcriptions of publicly
available external counts; they are evidence, not theorems, and may not serve as premises
for any proposition. What contrasts with the speed of certification is the speed of digestion:
at a conversion of forty lines per page, the library amounts to more than 400,000 pages
[measurement]; reading guides aimed at number theorists annotate key points extensively
with “cited rather than re-proved”. Certification is complete; understanding is not.
This gap is often described as “understanding lag”, but “lag” is not a quantity. Two
precedents in machine proof show that the gap is not incidental: the machine-checked
proof of the four-colour theorem has been accompanied since publication by a long-tail
controversy over whether humans had read the proof [7], and the formal proof of the Kepler
conjecture raised the trustworthiness of the checker as a separate topic [8]. Understanding
itself has long been an independent object of philosophical analysis rather than a by-
product of certification [9]. What this paper does is not to add another commentary to
such controversies, but to fit the gap with a reviewable ruler: to define an observable
that carries a budget parameter and carries credentials, so that “how many layers this
proof needs before it can be digested by humans” becomes an object that can be recorded,
compared, and falsified.
For this ruler not to be bent by the ruler-maker himself, the registration procedure
must be closed: every budget segment, every chain, every reading must carry credentials
that can be independently reviewed. The difficulty of closure lies not in the chains and
transitions—these are already machine-verified and retain replayable scripts—but within
layers. If “this layer has been confirmed by some qualified reader within budget” rests only
on the chain-writer’s own account, then the claim on one side can be rerun by a third
party while the claim on the other side can only be guaranteed by the party concerned;
the burden of proof for the two kinds of statement is asymmetric, and independent review
of readings becomes impossible to discuss. This paper therefore requires each layer to
carry a replayable confirmation record, and writes “whether the record is replayable” into
the reading convention: a layer that is not replayable does not count as a layer already
brought within budget, and its chain does not enter the statistics. The consequence of this
requirement is one-sided: stricter registration can only shrink the measurable set, never
expand it. To prevent local defects in registration credentials from being concealed by
unbounded patching, this paper also builds into the registration format rules for registering
gaps and patches, a patch-inflation threshold and a circuit-breaker mechanism, and pre-
check rules for claim posture: when credential defects reach the threshold, the relevant
readings are retained in the archive, but their eligibility to participate in lineage-curve
analysis is withdrawn.
Borrowing and originality must first be separated. The skeleton is the Kolmogorov
structure function [1]: for a finite string x and a description budget k, take all sufficient
descriptions of length not exceeding k; the length of the shortest among them is hx(k).
This function is incomputable [1][4], and no error-bound approximation exists that is
uniformly valid for all x [2][3][4]; these two facts are used here only as lemmas and are not
re-proved. The whole line of work surrounding shortest description—the formalisation of
3

inductive inference [5], the shortest description principle [6], and the minimum description
length criterion in coding and modelling [10][11]—provides the technical background for
“characterising objects by description length”, but none of it concerns the registration
closure problem that this paper cares about: description length is a mathematical object,
whereas “whether a certain layer has been confirmed by someone within budget” is an
evidential object, and the difference between the two is precisely what the instantiation in
this paper handles.
The original layer of this paper has two parts. The first is the instantiation and the
registration format: under a frozen prefix-free encoding convention, the structure function
is landed onto proof texts, so that understanding debt becomes the minimum number
of layers of a chain that carries a certificate and whose in-layer records are replayable;
this instantiation transmits only qualitative conclusions (the exact value is incomputable,
no uniform error bound exists) and transmits no numerical values. The second is the
two theorems of Section 4. Theorem 1 gives the explicit form of one-sidedness: under a
kernel semantics that is call-by-need and satisfies termination, the forward envelope exists:
verification cost constrains understanding debt by a computable function, that is, there
exists a computable function f such that D(π, h) ≤f(M(π)) for all π, with f written out
explicitly and its slack on the hyper-operation scale registered; the reverse bound does
not exist: for any computable function g, there exists π′ such that M(π′) > g(D(π′, h))—
understanding debt cannot constrain verification cost by any computable function. Each
direction is proved by an explicit construction: the former is given by the fully unfolded
fine-chain construction, the latter by the large certificate family under the trust-record
model, and the two cannot compensate for each other; if the kernel abandons termination,
the forward envelope fails in the form of a conditional theorem (Conditional Statement 4.1,
which enters no downstream argument). Theorem 2 is lineage calibration: no computable
process exists that, reading only the reference constraints of the certificate-bearing chain
family, can reliably output the judgement “the lineage has approached the shortest chain”;
any such announcement must introduce an independent lower-bound certificate outside
the framework.
Three points must be stated on methodology. First, all numbered statements in
this paper carry one of three families of labels: [proved], [measurement], [programme];
any downstream argument may cite only [proved] items; [measurement] serves only as
an evidential display, and [programme] only as a programme statement. Second, the
asymmetry between the two quantities is structural rather than technical: the upper
bound is friendly, the lower bound unfriendly. A chain written out explicitly and carrying
a certificate immediately gives a reviewable upper bound whose number of layers can
be counted; whereas “at least k layers are required” is an exclusion over a whole class of
objects, and usually has no finite certificate. Hence this paper presents conclusions as
a lineage rather than as numbers, and registers the value of the budget h together with
the registration-sheet number as registration items for each reading. Third, h must be
parameterised rather than fixed to a single number, because verifiability depends on the
reader’s background and tools: the same segment is verifiable for a trained number theorist
and not verifiable for a beginner; verifiable for a reader equipped with a proof assistant
and not verifiable for a reader with only pen and paper. The role of the registration
sheet is not to eliminate this dependence but to put it on the table, so that readings from
different sources can be compared and questioned.
The structure of the article is as follows. Section 2 gives definitions and the registration
format, including the minimal fields of the four kinds of registered object—registration
4

sheet, coverage certificate, verification-cost convention, and lineage reading—together with
the position of the in-layer confirmation record and the closure test; Section 3 explains
the relation to the structure function and registers lemmas; Section 4 gives the two
theorems and their proofs, with parameterised accounting and convention boundaries for
the two constructions; Section 5 discusses the directionality of measurable points and
pre-registered falsification conditions; Section 6 takes the Riemann hypothesis event as
the first observation, handles it as a conditionalised retrospective, and registers it only as
an unclosed upper bound; Section 7 gives conclusions and boundaries.
The boundaries must be stated here in the introduction, lest the quantitative ap-
pearance of what follows be misread. This paper does not claim that verification cost
and understanding debt are statistically uncorrelated—what Theorem 1 gives is that the
forward constraint exists as a computable envelope with hyper-operation slack, and the
reverse constraint is broken by an explicit family; this set of function-by-function construc-
tive statements does not touch the distributional level, and the question of correlation at
the distributional level lies outside their quantitative scope and requires another kind of
argument. This paper does not claim that lower bounds can never be computed—what
Theorem 2 excludes is “announcing approach to optimality on the strength of the upper-
bound chain family alone”; lower bounds may come from outside the framework, given
by a third party as a layer-exclusion argument with a replayable script. This paper does
not claim that the event of Section 6 constitutes an empirical test of the theorems—the
theorems are constructive mathematical propositions whose truth value does not depend
on that event; the event provides only a real-world counterpart of the construction and
the first point of an upper-bound curve. This paper also does not conduct an independent
audit of the correctness of any specific formalisation library, nor pass judgement on its
mathematical content.
2
Definitions and Registration Formats
This chapter presents the three foundational objects of the entire paper—the h-verifiable
step and its registration sheet, the compression chain and its coverage certificate, and the
verification cost and its registration convention—and on them registers four accompanying
rules and one boundary statement: the alignment of in-layer records with the budget
convention (Registration Rule 2.1), the treatment of unclosed readings (Registration Rule
2.2), the linkage of credential gaps, patch fuses, and the closure test (Registration Rule
2.3), the pre-check of claim posture (Registration Rule 2.4), and the domain of degenerate
readings (Boundary Statement 2.1). The common design goal of the three is one and the
same: every reading that enters later text must, at every link, either be independently
replayable or be explicitly marked as unclosed. All definitions in this chapter are given
in the form of registered objects, that is, each object is accompanied by a credential
with prescribed fields; objects that do not satisfy the field prescriptions do not enter the
measurement.
2.1
h-Verifiable Steps and Registration Sheets
Definition 2.1 (h-verifiable step). A segment in a proof text is called an h-verifiable step
if a reader possessing the minimum background recorded in the registration sheet can
independently confirm the segment within budget h, and the confirmation is accompanied
by an in-layer confirmation record conforming to Definition 2.2. [Proven]
5

What is preserved: an h-verifiable step is a ternary relation—segment, reader back-
ground, budget—and if any one of the three is missing, “verifiable” has no definition.
Commonly misread as: h-verifiability is an intrinsic property of the segment itself,
independent of reader and budget.
Definition 2.2 (h-registration sheet). Every h-reading must be accompanied by a reg-
istration sheet containing exactly four fields: (i) the minimum description of the reader
background, e.g. “a researcher familiar with the number theory direction of the Mathlib
core library”; (ii) the explicit list of materials on which the confirmation of the segment
relies, including lemma identifiers and tool versions; (iii) the measurement unit and start–
end convention of the budget, person-hours or symbol count, one of the two chosen and
then recorded; (iv) the in-layer confirmation record, whose form is one of the following two,
frozen once chosen: (a) a manual confirmation script—listing line by line the confirmation
steps of the layer from the first line to the conclusion, each step noting the explicit material
identifier on which it relies, the script being replayable by a third party against the same
material list; (b) a machine-assisted confirmation record—if the layer’s confirmation relies
on a proof assistant, then a replayable interaction script or checker run record is given,
with the kernel version noted. [Proven]
What is preserved: the registration sheet turns “this layer has been confirmed” from a
self-report into a credential with fields that can be verified item by item; what the third
party verifies is the completeness and replayability of the four fields, not the reputation of
the sheet’s author.
Commonly misread as: the existence of the registration sheet itself proves that the
layer was indeed confirmed; in fact it only proves that the layer is accompanied by a
confirmation credential that a third party can test by replay, and whether the replay
passes is decided by the third party after execution.
It must be explained that “replayable” has two distinct meanings, on the human side
and on the machine side, and this is the key distinction of the registration format in
this chapter. The replayability of a machine-assisted confirmation record is mechanical:
a third party runs the same script on the kernel of the noted version, and the result is
uniquely determined. The replayability of a manual confirmation script is procedural: the
third party must, with the minimum reader background recorded in the registration sheet,
execute the same confirmation step by step according to the script, and verify that the
material identifiers on which each step relies indeed appear in the material list. The two
kinds of replayability have different decision costs and different deciding subjects, but
they share one registration function: both transform “whether the layer was confirmed
within budget” from the chain author’s self-report into a test procedure executable by
a third party. Henceforth in this chapter, whenever “the in-layer confirmation record is
replayable” is said, it means one of the above two meanings, and which one is indicated
by the selection in the fourth field of the registration sheet.
h is a registration parameter, not a universal constant; all conclusions of this paper
hold in the sense of “for some h accompanied by a registration sheet”. The reason for
parameterisation does not rely on any empirical assumption: “verifiable” depends on
reader background and tool provision; the same segment is verifiable for a trained number
theorist and not for a beginner, verifiable for a reader equipped with a proof assistant
and not for a reader with only pen and paper; if h were fixed as a universal constant, all
conclusions would hang on an unargued empirical premise. The role of the registration
6

sheet is not to eliminate this dependence but to put it on the table: any h-reading without
a registration sheet does not enter the lineage of Section 5.
Remark 2.3 (Registration Rule 2.1: Alignment of In-Layer Confirmation Records with the
Budget Convention). The start and end points of the in-layer confirmation record must
agree with the budget start–end convention recorded in the third field of the registration
sheet; the measurement unit of the budget consumed by each step in the record is the
same as the unit chosen in the third field. The manual confirmation script registers the
budget consumed step by step; the machine-assisted confirmation record takes the script
run record as authoritative. [Proven]
What is preserved: the fourth field is not a free-floating narrative; its measurement is
locked to the same convention as the third field, and “exceeding the budget” becomes a
decidable statement rather than an impression.
Commonly misread as: as long as the script can run to completion, the layer automat-
ically falls within h; in fact the cumulative budget of each step must also not exceed the
registered upper limit.
Remark 2.4 (Registration Rule 2.2: Treatment of Unclosed Readings). An h-reading not
accompanied by an in-layer confirmation record is regarded as unclosed; an unclosed
reading does not enter the closed part of the lineage of Section 5, and its number of layers
may be registered as an upper-bound reading, but must be marked “unclosed” in the
remarks column of the lineage reading. A reading accompanied by an in-layer confirmation
record whose third-party replay does not pass is likewise regarded as unclosed and treated
the same. [Proven]
What is preserved: “unclosed” is a registration status, not a negation of the layer’s
content; it asserts only that the layer does not yet have an independently replayable
in-layer confirmation credential.
Commonly misread as: an unclosed reading is an erroneous reading and should be
discarded; in fact it is a legitimate form of upper-bound reading, only it cannot serve as
closed evidence.
Remark 2.5 (Registration Rule 2.3: Linkage of Gaps, Patches, Fuses, and the Closure
Test). [Proven] When an h-registration sheet or an in-layer confirmation record has locally
locatable gaps but is not wholly invalid, it is not directly classified as an unclosed reading,
and patch entries may be introduced for local bridging. The registration sheet must add
optional fields: a gap list and a patch registry. (i) The gap list records, item by item,
the localised gaps found in the registration sheet, stating the gap ID, the field in which
the gap lies, and a brief description of the gap. (ii) The patch registry records, item by
item, the patches used to bridge the corresponding gaps: patch type (lemma supplement,
estimate constraint, transition script correction), corresponding gap ID, and whether the
budget convention drifts after the patch is introduced. (iii) Gap-clearing test: a gap is
recorded as cleared if and only if the patch corresponding to it passes third-party review
against the registered background; a patch introduced but not passing third-party review
is recorded as uncleared; a patch marked “drift = yes” without realigning the convention
under Registration Rule 2.1 is invariably recorded as failed, i.e. uncleared. (iv) Relation
between patches and closure: a patch that passes third-party review makes the layer it
bridges count as replay-passed in the sense of condition (a) of Definition 2.8—a layer with
a cleared gap is a closed layer and is counted in D(π, h), and its coverage certificate must
register the depended-on patch ID in an optional meta-field; a layer with an uncleared
gap is still judged unclosed under Definition 2.8, not counted in D, and registered only
7

as an unclosed upper bound. (v) Patch inflation threshold: when the number of patches
registered under the same gap exceeds a threshold P, a registration-sheet fuse is triggered.
P is a registration parameter frozen in advance and registered by a party other than
the sheet’s author, in the manner of the stagnation parameter r of Chapter 5; this draft
registers P = 3 as an example, which is a placeholder only and does not constitute a
universal constant. After the fuse, the registration sheet is marked in the fused state, and
all layer-count readings produced by that registration sheet may not be used as closed
readings; they are permitted only as fuse-archive readings. (vi) Convention isolation:
meta-registration fields such as gaps, patches, and fuses determine only whether a chain
is eligible to serve as a closed reading, and do not change D(π, h) or the mathematical
definition of the measured quantity.
What is preserved: local repair of defects in a registered object is permitted, but a
hard upper limit is set to prevent fundamental defects from being concealed by piling up
patches; a fuse is a registration status, not equivalent to the text’s proposition being false,
and merely represents that the registration credential no longer satisfies the eligibility of
a closed reading.
Commonly misread as: a fuse represents that the corresponding proof text is wrong;
in fact the fuse concerns only the registration credential itself, and the truth value of the
text’s proposition is independent of the registration credential’s status.
Layer L1
proposition T-001
·
registration sheet RS-03/L1
in-layer record
frozen, replayable
Layer L2
proposition T-002
·
registration sheet RS-03/L2
in-layer record
frozen, replayable
Layer L3
proposition T-003
·
registration sheet RS-03/L3
in-layer record
frozen, replayable
Layer L4
proposition T-004
·
registration sheet RS-03/L4
in-layer record
frozen, replayable
transition Sk: a
machine-checked
script, kernel vX.Y,
replayable at every
step
Target conclusion T ∗: the kernel
equivalence check EQ-01 passes, so the
chain end is the target inside the kernel
Understanding debt D(π, h): the least number of layers of a chain that
covers π, carries a coverage certificate, and whose in-layer records all
replay — a count of replayable layers, not of pages.
Figure 1: A compression chain and its coverage certificate. Each layer carries a registration
sheet and an in-layer confirmation record, one of the two forms frozen and independently
replayable; each inter-layer transition carries a machine-checked script; the chain end passes a
kernel equivalence check against the target conclusion. The debt counts layers whose confirmation
can be re-run, which is why a longer text need not have a larger debt and a shorter one need not
have a smaller.
2.2
Compression Chains, Coverage Certificates, and
Understanding Debt
Definition 2.6 (compression chain). A compression chain of a text π is a finite sequence
alternating between layers and transitions: each layer is a segment of π and is an h-
8

verifiable step (by Definition 2.1, i.e. accompanied by a registration sheet containing the
fourth field), and each transition is a machine-verification step connecting the conclusion
of the preceding layer to the premise of the succeeding layer. The number of layers means
the number of layers in the sequence, denoted the length of the chain. [Proven]
Definition 2.7 (coverage certificate). The coverage certificate of a compression chain
contains exactly four mandatory items: (i) the proposition identifier of each layer and the
number of its registration sheet; (ii) the machine-verification script of each transition, the
script being replayable and the kernel version used for replay recorded in the certificate;
(iii) the record of the kernel equivalence check between the chain-end conclusion item
and the target conclusion item; (iv) the index of in-layer h-confirmation records—one
line per layer, pointing to the fourth field of that layer’s h-registration sheet and stating
the selection of that record (manual confirmation script or machine-assisted confirmation
record). [Proven]
The coverage certificate permits a set of optional meta-registration fields: 1○a list
of associated gap-list IDs; 2○a copy of the patch registry; 3○the registration-sheet fuse
mark; 4○a posture mark field, used to record the claim posture used by the downstream
output of this certificate.
What is preserved: the coverage certificate registers both the skeleton of the chain
(inter-layer transitions, chain-end equivalence) and the joints of the chain (the human-side
confirmation of each layer); only when all four are present does every link of the chain
have a corresponding reviewable credential; the optional meta-fields propagate gap, patch,
and fuse states at the registration-sheet level upward to the coverage-certificate level,
realising upward inheritance of credential status.
Commonly misread as: the coverage certificate registers only machine-verifiable con-
tent; in fact the fourth item registers precisely the entry point of in-layer human-side
confirmation, and the optional meta-fields propagate the defect status of the registration
credential.
Definition 2.8 (coverage test). The criterion for a chain to cover π consists of three items,
none of which may be missing: (a) the in-layer confirmation records are replayable—for
every layer’s registration sheet indexed by the fourth item of the certificate, its fourth
field passes third-party replay in the human-side or machine-side sense above—where
“replayable” takes its meaning under item (iv) of Registration Rule 2.5: a layer bridged by
a third-party-reviewed patch counts as replay-passed, and the patch dependency ID is
registered in an optional meta-field of the coverage certificate; a layer with an uncleared
gap does not satisfy this item; (b) the inter-layer transition scripts are replayable—every
script of the second item of the certificate passes replay on the kernel of the noted version;
(c) the chain-end equivalence check passes—the equivalence check recorded in the third
item of the certificate holds in the kernel. A chain passing all three items is called a certified
chain covering π, and its number of layers is a closed reading; a chain failing any item is
called an unclosed chain, and its number of layers is an unclosed upper-bound reading.
This test does not depend on the chain author’s self-report: each item is independently
executed by a third party against the objects recorded in the certificate. [Proven]
What is preserved: coverage is a three-condition property with an explicit decision
procedure, the human side and the machine side each contributing one, and the decision
criteria correspond one-to-one with the registration fields.
9

Commonly misread as: the coverage test is wholly mechanical; in fact the executing
subject of condition (a) is a third-party human with the registered background, and
mechanicality covers only (b) and (c).
Definition 2.9 (understanding debt). D(π, h) is the minimum number of layers of a
chain that covers π and is accompanied by a coverage certificate, where “covers” is taken
in the closed sense of Definition 2.8; if no finite chain satisfies the decision criteria, D(π, h)
is recorded as infinity. Here “infinity” is a statement relative to the registration format:
it asserts that no finite chain satisfying the decision criteria exists, not an absolute
mathematical fact divorced from the format. A chain without a certificate is called a
candidate chain and is not counted in D; a chain with a certificate but unclosed is not
counted in D and is registered only as an unclosed upper bound. Under Registration
Rule 2.5, a chain with cleared gaps satisfies the three items of the coverage test after
patch review passes and is counted in D; a chain with uncleared gaps or a triggered
fuse is not counted in D and serves only as an unclosed upper bound or fuse-archive
reading. Meta-registration fields such as gaps, patches, and fuse marks belong to the
registration-format level and do not change the mathematical definition of D(π, h); they
constrain only the closed eligibility of readings. [Proven]
What is preserved: D measures “the minimum number of segments that a human has
confirmed”, and whether in-layer confirmation passes is a constitutive condition of D, not
an additional remark.
Commonly misread as: D counts only the number of machine-verified layers, and
in-layer confirmation is a soft requirement; in fact if any of the three items of Definition
2.8 is missing there is no coverage, and in-layer confirmation is a hard condition.
Remark 2.10 (Boundary Statement 2.1: Domain and Degenerate Readings). The mea-
surement of this paper is defined for objects with h > 0 and |π| ≥1. When h = 0 there is
no confirmable layer, and D(π, 0) is registered as ∞under the relative format; the empty
text π = ε produces no non-trivial layer, and its reading is registered as 0 layers with an
empty registration sheet for the record. Readings with D = ∞, empty-text readings, and
h = 0 readings are invariably entered in the remarks column of the lineage with their
convention and reason, and do not participate in the stagnation test nor enter any closed
statistics. [Proven]
What is preserved: degenerate inputs have an explicit landing point within the
registration format, the lineage fields remain complete at the boundary, and “undefined”
is not misread as “no reading”.
Commonly misread as: an ∞reading is an erroneous reading; in fact it is a legitimate
registration form of the statement “no finite chain satisfying the decision criteria exists”.
Proposition 2.11 (two direct properties). First, D is upper-bound friendly, but closed
and unclosed must be recorded separately: any chain explicitly written out and passing all
three items of the coverage test gives an independently reviewable upper bound for D(π, h),
and its number of layers is countable; a chain whose in-layer confirmation records are
not replayable gives only an unclosed upper bound, which is likewise countable but does
not serve as closed evidence. Second, D is lower-bound unfriendly: saying “at least k
layers are required” is saying “no chain with fewer than k layers passes the coverage test”,
which is an exclusion of an entire class of objects and usually has no finite certificate.
This asymmetry is the source of the directionality of the measurable points of Section 5.
[Proven]
10

Proof. The first half of the first property follows directly from Definitions 2.8 and 2.9: a
chain passing all three items covers π by definition, and its number of layers n satisfies
D(π, h) ≤n; the independent reviewability comes from the fact that the decision criteria
do not depend on the chain author’s self-report, and a third party need only repeat the
test on the same certificate. The second half follows from Registration Rule 2.4. Second
property: the negation of “at least k layers are required” is “there exists a chain with fewer
than k layers covering π”; to establish the lower bound one must exclude all such chains,
and chains with fewer than k layers do not form a finite class that can be enumerated in
advance before the text is given, so there is usually no finite certificate. Q.E.D.
What is preserved: the upper bound comes from an existence proof of a concrete chain
(construction is proof), the lower bound comes from the non-existence of an entire class of
objects, and the evidential forms of the two are asymmetric.
Commonly misread as: an unclosed upper bound and a closed upper bound have
the same evidential force; in fact the former becomes closed evidence only after in-layer
confirmation is filled in.
Remark 2.12 (Registration Rule 2.4: Posture Pre-Check Rule). [Proven] If a coverage
certificate carries uncleared gap entries (judged under item (iii) of Registration Rule 2.5),
or if the upstream registration sheet of the certificate carries a fuse mark, then all lineage
readings derived from that certificate are forbidden from downstream making the following
strong claims: “this chain has approached the shortest chain”, “the reading has approached
the theoretical lower bound”, “this lineage has converged to the optimum”. If a strong
claim is detected coexisting with uncleared gaps/fuse marks, a posture veto is triggered;
the reading is forcibly downgraded and may only be marked as an archive reading, and
does not participate in the lineage-curve shape analysis.
What is preserved: the claim posture is bound at the registration level to the credential
defect status; the truth or falsity of the proposition itself is not judged, only what assertions
the reading may output externally is constrained, avoiding outputting over-optimistic
qualitative conclusions when the credential has defects.
Commonly misread as: a posture veto represents that the proposition of the target
proof text does not hold; a posture veto constrains only the output posture of the reading,
and the truth value of the proposition requires independent mathematical argument,
mutually independent of the registration-credential posture check.
2.3
Verification Cost and Its Registration Convention
Definition 2.13 (verification cost). M(π) is the cost of machine verification of π, with
the registration convention chosen from two and frozen: symbol count, or kernel run steps.
Once the convention is chosen it may not be changed within the same reading lineage;
the two conventions are not declared interconvertible. In-layer confirmation records are
produced on the reader side, and their budget is used only for h and is not counted in M;
M counts only the quantity processed by the kernel under the registration convention.
[Proven]
What is preserved: M is a purely machine-side quantity whose reading is not polluted
by human-side confirmation activity; h and M each follow their own measurement channel.
Commonly misread as: a conversion factor exists between h and M (or could be
established with effort); in fact this paper neither claims nor uses any conversion, and all
growth-order statements of Section 4 are made under this frozen convention.
11

Remark 2.14 (Convention Registration Item 2.1: Two Registration Conventions Carrying
Theorem-Layer Statements). Any convention premise referenced by a theorem-layer
statement (Lemma 4.1, Lemma 4.2, Theorem 1(a)) must have an explicit registration
entry at the registration layer before it may be referenced; this section freezes two. First
(read-in lower bound): when M takes the symbol-count convention, the confirmation cost
is registered symbol by symbol, and the read-in lower bound M(σ) ≥|σ| is given by the
convention itself; when M takes the kernel-run-step convention, only kernel and registration
combinations satisfying the read-in lower bound M(σ) ≥|σ| are used, and combinations
not satisfying this lower bound do not carry the above theorem-layer statements under this
convention and must revert to the symbol-count convention. Second (human-side speed
convention): when h takes the symbol-count convention, symbol-by-symbol confirmation
is registered at 1 symbol = 1 unit of budget; when h takes the person-hour convention, the
third field of the registration sheet must be accompanied by a reading-speed convention
(an upper bound on the quantity of symbols confirmable per unit person-hour), and a
person-hour reading without a speed convention does not carry the above theorem-layer
statements. The two registration items are part of the registration format; they coexist
without contradiction with “the two conventions are not declared interconvertible”—they
establish no conversion factor, and only prescribe which registration combinations are
eligible to enter theorem-layer statements. [Proven]
What is preserved: the reference relation between the theorem layer and the registration
layer is closed by the format: every premise used by a theorem can be found verbatim at
the registration layer, and the case of a missing premise is explicitly excluded rather than
left dangling.
Commonly misread as: the registration items connect the two conventions; in fact they
only delimit the applicable registration combinations of each theorem, and cross-convention
comparison remains frozen.
M and D measure different things: M measures how much the machine must process,
D measures into how many segments the human must be divided, and each segment of D
must further carry a replayable in-layer confirmation. Section 3 will give the instantiation
relation between D and the Kolmogorov structure function under the frozen encoding
convention (Lemma 3 [Proven]), Section 4 will prove under the registration format of
this chapter the one-sidedness between verification cost and understanding debt—the
forward envelope exists and the reverse bound does not (Theorem 1 [Proven])—and
the negative result of lineage calibration (Theorem 2 [Proven]); the lineage of Section 5
admits only readings closed under the decision criteria of this chapter, and the Riemann
hypothesis event readings of Section 6 will be registered under the unclosed convention of
this chapter. The definitions of this chapter are therefore the registration foundation of all
later statements: every layer-count reading appearing later can be traced back to the field
completeness of the four classes of registered objects of this chapter and the three-item
passage of the coverage test.
3
Skeleton: Structure Function and Instantiation
This chapter does three things: it gives the definition of the Kolmogorov structure function
and registers two existing lemmas; it freezes the encoding conventions used in this paper;
and it proves that the content of these two lemmas can be carried along the frozen
conventions to the understanding debt D(π, h) defined in Chapter 2. The methodological
12

position of this chapter must be stated first: the structure function is a classical carrier of
incomputability, and this paper does not claim to give new incomputability results; the
constructive work of this chapter lies in instantiation—moving the domain of the structure
function from “finite strings” to “proof texts with registration sheets”, and verifying that
the registration format of Chapter 2 (the four fields of the registration sheet, the four
items of the coverage certificate, the three items of the closure test) remains closed after
instantiation. In other words, what this chapter proves is: every registration procedure
set up in Chapter 2 for human-side confirmation can be carried by the determinism of the
encoding conventions, and will not come loose through instantiation.
3.1
Structure Function and Two Existing Lemmas
Definition 3.1 (Structure function). Let x be a finite string. A description S is called
sufficient for x if x can be deterministically reconstructed given S; in the framework of
algorithmic statistics this is formalised as x belonging to the set determined by S together
with a random supplement not exceeding its length. Given a description budget k, the
structure function hx(k) is defined as: among all descriptions of length not exceeding k
that are sufficient for x, take one of minimal length, and its length is the value of hx(k) at
k. It answers the question: given a budget k, how long is the shortest model needed to
describe x? [Proved]
Preserved meaning: the structure function is an optimisation function with “description
budget” as its independent variable, and its value is uniquely determined by the existence
of a shortest sufficient description.
Commonly misread as: hx(k) is some “intrinsic complexity reading” of x independent
of the description system; in fact its value depends on the description system, and this
paper uses only qualitative conclusions such as its incomputability, which under standard
encoding conventions do not depend on the specific system.
Lemma 3.2 (Incomputability). There is no algorithm that, on input x and k, outputs
the exact value of hx(k). [Proved]
Preserved meaning: the pointwise exact value of the structure function exceeds the
capacity of every computable process; this is not “no algorithm has yet been found” but a
provable non-existence.
Commonly misread as: incomputability means hx(k) is undefined for some concrete x;
in fact it is defined for all finite strings, only no single algorithm can give its value on all
inputs.
Lemma 3.3 (Non-existence of a uniform approximation). There is no algorithm that
approximates hx(k) within a given error for all x; any quantitative claim that “one roughly
knows how long the shortest sufficient description of a text is” lacks an executable uniform
error bound. [Proved]
Preserved meaning: not only is the exact value unobtainable, but so is an approximating
value with a uniform error bound; “roughly knowing” is excluded in the algorithmic sense.
Commonly misread as: Lemma 2 forbids numerical estimation for all concrete texts; in
fact what it excludes is the global claim that “one algorithm is uniformly effective for all
texts”; heuristic estimation for a fixed text is not within its scope of exclusion—but such
estimation also has no error certificate, and is not used as a reading in the registration
system of this paper.
13

The proofs of the two lemmas are in the literature and are not repeated in this
chapter. Their sources are registered: the incomputability root of Lemma 1 is of the same
origin as the standard reduction to the halting problem, and the negation of uniform
approximation in Lemma 2 is a standard result in algorithmic statistics. This chapter
uses them in the form of already-proved results; the only thing that needs self-verification
is the transmission step, namely Lemma 3 below.
3.2
Frozen Encoding Conventions
Convention 3.4 (Frozen encoding conventions). Take e to be a prefix-free encoding: the
target text, layer indices and transition scripts are all represented as symbol strings over
a fixed instruction set, whose size is denoted q; layer indices are written in a fixed radix,
whose width is denoted b; registration sheets and coverage certificates are embedded as
tagged field encodings, the size of the label set being denoted t; the kernel version is
registered as a fixed-length identifier string, whose length is denoted v. Henceforth all
constant terms in the whole paper are relative only to this frozen set of conventions, and
any change to any item of the conventions causes the constant terms to be re-registered.
[Proved]
Preserved meaning: every “up to an additive constant” quantitative statement in this
paper has an explicit frame of reference, and the frame itself is registered, frozen and
auditable.
Commonly misread as: frozen conventions mean the encoding is unique or optimal; in
fact it only means that once chosen it no longer drifts, and this paper never compares the
merits of different encodings.
The role of prefix-freeness is to make the concatenated encoding of the fields uniquely
decodable; this is the premise for the direction “the object can be reconstructed from the
encoding” to hold later. If the encoding were not prefix-free, the concatenation of two
segments could produce an ambiguous decomposition, and the construction from chain to
description would require extra separator overhead, changing the constant term but not
the qualitative conclusion. This shows that this item in the frozen conventions cannot be
omitted, whereas the concrete values of q, b, t, v affect only the size of the constants, not
any qualitative conclusion.
3.3
Instantiation
Lemma 3.5 (Instantiation). Under the encoding conventions of Convention 3.1, for
a suitably parameterised h, D(π, h) equals the value of the structure function h at e(π)
plus a constant depending only on the encoding conventions. “Suitably parameterised”
means: the budget unit of h is aligned with the measurement unit of the third field of the
registration sheet, so that “a layer can be confirmed within h” corresponds to “a segment
can be registered within the description budget”. [Proved]
Proof. Let S(k) denote the family of sufficient descriptions of length not exceeding k, and
let D be D(π, h) in the closed sense of Definitions 2.5 and 2.6 of Chapter 2. The argument
splits into two directions, each with an explicit construction.
Direction one (chain to description): suppose there is a certified chain of length n
that passes all three items of the closure test. Under the boundary of Appendix B.3, this
direction constructs a sufficient description of e(π) under the reading “confirmation =
14

a single application of a fixed-length checker”: register in turn the proposition identifier
and layer index of each layer, the replay entry, input fingerprint and termination criterion
of the in-layer confirmation record carried in the fourth field of that layer’s registration
sheet (all three of fixed length, per the template of Appendix A.1, excluding the full
text of the human confirmation script), the verification script of each transition, and
finally the equivalence check record at the end of the chain. The target conclusion can
be deterministically reconstructed from this description: the equivalence check record
guarantees that the conclusion item at the end of the chain is equivalent in the kernel to
the conclusion item of e(π); the replay entry and termination criterion of each layer give
a deterministic reconstruction procedure, by which a third party (holding the material
corresponding to the input fingerprint and the frozen instruction set) replays and thereby
obtains the confirmation path of that layer. The length of this description consists of n
layer indices, n fixed-length record entries, n−1 transition scripts and fixed label overhead;
by Convention 3.1, the layer indices and label overhead total at most (b + t) · n plus a
constant, the transition script lengths are registered by the certificate, and the record
entries are of fixed length. Hence the value of the structure function at e(π) does not
exceed D(π, h) plus a constant depending only on the encoding conventions. This direction
uses the substantive content of condition (a) of the closure test: the in-layer confirmation
record is the registered object, and hence can be registered into the description; if the
closure test did not contain condition (a), the description of this direction would lack
one in-layer link and the reconstruction would not close. A boundary of reading must
be registered here: if some layer takes “the full text of the human confirmation script”
rather than a single application of a fixed-length checker, then the record length grows
with the content of that layer’s segment, and the “additive constant” of this direction
no longer holds—in that case D is not bounded by he(π) with a pure encoding constant,
and one should instead pass to the symbolic-reading fine-chain construction of Appendix
C.4. This direction therefore takes the meaning “plus a constant depending only on
the encoding conventions” only under the reading “record = a single application of a
fixed-length checker”, the same reading as Remark 3.1 and Appendix B.3.
Direction two (description to chain): let S be a sufficient description of length not
exceeding k. Construct a chain: let each layer be a deterministic unfolding of a segment of
S, the content of the layer being the unfolding sequence determined by the i-th segment
of S; let the inter-layer transition be the verification step recomputed according to S, that
is, for each unfolding segment recompute in the kernel its connection with the previous
segment’s conclusion, the script being replayable and the kernel version recorded in the
certificate; the equivalence check at the end of the chain is guaranteed by the sufficiency
of S for x—given S, e(π) can be reconstructed, so the equivalence check between the
chain-end conclusion item and the target conclusion item is executable and passes.
The key link of this direction is the construction and replayability of the in-layer
confirmation record, which is explained step by step here. The in-layer confirmation record
of the i-th layer is taken to be: the unfolding sequence of the i-th segment of S itself,
written line by line, each line noting the material number on which it is based—here the
material is the corresponding segment of S and the unfolding rules of the fixed instruction
set. Its replayability is guaranteed by the encoding conventions: S is a deterministic
object and the unfolding rules belong to the frozen instruction set, so any third party
holding S can recompute the unfolding sequence line by line, and the replay process is
deterministic; the choice of this record is registered in the fourth field of the registration
sheet as a machine-assisted confirmation record, and the kernel version identifier length
15

v is counted into the constant term. Its length is controlled by the length of the i-th
segment of |S| plus a fixed overhead per line for the material number, and after summing
over all layers does not exceed |S| plus a constant depending only on q, b, t. Therefore
the chain produced by the description S has at most |S| plus a constant layers, and this
chain satisfies the three items of Definition 2.5 of Chapter 2: condition (a) is satisfied by
the replayability of the above unfolding sequence, condition (b) by the script “recomputed
according to S”, and condition (c) by the sufficiency of S. Hence D(π, h) does not exceed
the value of the structure function at e(π) plus a constant depending only on the encoding
conventions.
Combining the two directions, the difference between D(π, h) and the value of the
structure function at e(π) is squeezed in both directions by a constant depending only on
the encoding conventions. This completes the proof.
Preserved meaning: the understanding debt and the structure function are, under
the frozen conventions, two instances of the same function, and incomputability and
non-existence of a uniform approximation are transmitted along this.
Commonly misread as: Lemma 3 gives a numerical value or a computational formula
for D; in fact it gives only an equivalence with a constant term, the constant term being
unknown and unknowable, and no numerical conclusion can be derived from it.
Remark 3.6 (Dependency list of the constant term). The full dependency scope of all
constants appearing in the proof of Lemma 3 is explicitly registered as follows: the layer
index overhead depends on the radix width b, the label and field overhead depends on the
label set size t, the per-line overhead of the in-layer confirmation record depends on the
instruction set size q and the label set t, and the kernel version identifier length depends
on v; none of these dependencies depends on the target text length, the number of layers
of the chain, the value of h, or the value of M. In particular, under the reading “record
= a single application of a fixed-length checker”, the length upper bound of the in-layer
confirmation record is a fixed length and does not grow with the target text size, the layer
segment length, the number of layers, h or M; the form of the full text of the human
script does not fall within the coverage of this remark, and its length accounting is in
Appendix C.4. [Proved]
Preserved meaning: the assertion “the constants depend only on the encoding con-
ventions” has, after the in-layer confirmation record is added, an explicit verification list,
every item of which can be audited item by item against Convention 3.1.
Commonly misread as: the constant term can be estimated in practice; in fact the
exact value of the constant term is likewise incomputable, and the list only delimits the
dependency boundary without providing a numerical value.
Remark 3.7 (Replayability of the in-layer confirmation record is a qualitative conclusion).
“The in-layer confirmation record is replayable” in Lemma 3 is guaranteed by the encoding
conventions and the determinism of S; this guarantee is qualitative: it asserts that the
replay procedure exists and is deterministic, does not give a cost reading of the replay,
and does not register anyone’s execution time as a component of the constant term. The
actual time consumed by human-side replay belongs to the measurement scope of h and
is unrelated to the encoding constants of Lemma 3. [Proved]
Preserved meaning: instantiation does not surreptitiously carry any human-side
empirical parameter; the machine-side encoding conclusion and the human-side budget
measurement remain separated in Lemma 3.
16

Commonly misread as: Lemma 3 proves that human-side confirmation can be completed
within some concrete time limit; in fact it proves only the replay determinism of the
confirmation procedure, and the time-limit question is separately registered in the third
field of the registration sheet.
3.4
Itemised Transmission Content and Boundaries of Use
Statement 3.8 (Itemised transmission content). What is transmitted from Lemma 1
along Lemma 3 is: no computable algorithm exists for the exact value of D(π, h). What
is transmitted from Lemma 2 along Lemma 3 is: no uniformly effective error-bound
approximation of D(π, h) exists for all target texts. The assertion “the lower bound is
unmeasurable” in Section 5 below uses only the former; the usage “forbidden to claim to
roughly know how long the shortest chain is” uses only the latter. The two lemmas are
not mixed. [Proved]
Preserved meaning: the two qualitative conclusions each have a clear source and their
own place of use, and the auditability of the argument depends on the separation of these
two lines.
Commonly misread as: incomputability and non-approximability are two ways of
stating the same conclusion; in fact the former concerns the exact value and the latter the
approximating value, the strengths of negation differ, and the places of use differ.
Boundary 3.9 (Only qualitative conclusions are used). What Lemma 3 gives is the
comparability of two quantities under the same parameterisation and the same encoding
conventions, not numerical equality. Any comparison depending on the size of the constant
term cannot be derived from Lemma 3; anything depending on the qualitative conclusions
“incomputable” and “non-existence of a uniform approximation” can be derived from
Lemma 3. This paper uses only the latter. Hence all operational statements of this
paper about D are negative—no algorithm exists, no uniform approximation exists, no
self-certifying calibration exists—rather than positive numerical statements. [Proved]
Preserved meaning: the legitimate uses of instantiation are precisely delimited, and
all arguments of this paper driven by Lemma 3 can be reviewed under the constraint of
“using only qualitative conclusions”.
Commonly misread as: Lemma 3 makes D a quantity that is “in principle measur-
able”; in fact this paper claims a weaker and more certain proposition: the registrable
upper-bound curve of D can be measured, whereas the exact value of D and a uniform
approximation are in principle unobtainable.
The above is the whole construction of this chapter. Lemmas 1 and 2 provide the
incomputability skeleton, Convention 3.1 provides the frame of reference, Lemma 3 proves
that the registration system of Chapter 2 is closed and carries the transmission under
that frame, and Statement 3.1 and Boundary Declaration 3.1 delimit the legitimate scope
of use for what follows. Theorem 1 (the explicit form of one-sidedness) and Theorem 2
(lineage calibration) of Chapter 4 will invoke the structure function only within the scope
delimited by this chapter, and will not touch any numerical claim.
17

4
The Explicit Form of One-Sidedness and Lineage
Calibration
This chapter presents the two negative theorems of the paper. We first register two
constructions, then give the corrected one-sidedness theorem and the lineage calibration
theorem, and finally give the methodological conclusions. All statements in this chapter
are made under the registration format of Chapter 2 (the four fields of the registration
sheet, the four items of the coverage certificate, and the three items of the coverage test)
and the frozen encoding convention of Chapter 3; the in-layer confirmation records appear
explicitly in each construction and are not treated as self-reports.
4.1
Construction One: Definitional Compression
Convention 4.1 (Reader unfolding convention). In-layer confirmation is measured by
meaning: confirming a segment that uses a defined symbol requires that, within the budget
of that layer, the compressed content be explicitly unfolded; deferring the unfolding to
a sub-layer is equivalent to increasing the number of layers. This is a convention at the
level of the registration discipline, not a psychological assertion: it stipulates that “content
skipped by call-by-need in a confirmation record does not count as content confirmed at
that layer.” [Proved]
What is preserved: the layer budget h constrains the number of symbols after unfolding;
the human side cannot pass off compressed encodings as content already understood.
Common misreading: it is taken to forbid readers from thinking with definitional
abbreviations; in fact it only forbids registering un-unfolded abbreviations as confirmed,
and the use of abbreviations as indices between already-unfolded layers is unrestricted.
Construction 4.2 (Statement 4.1). Fix a parameter t. Take a sequence of defined
symbols: the base case x0 is a constant symbol; the unfolding body of the recursive
definition xi+1 is obtained by applying one fixed doubling operation to the unfolding body
of xi. The whole paper need only register t definition entries, each with a body of constant
length, so the total length of the input text and the definition bodies is O(t log t). Then
take a proof that uses only the symbolic properties of the xi, with a body of constant
length, whose conclusion is a proposition about the unfolded object xt. Under call-by-need
kernel semantics, the kernel verifies by unfolding on demand and does not write out
all content at once; the symbol-processing volume is proportional to the length of the
definition bodies plus the unfolding depth: M(πt) ≤C · t, where the constant C depends
only on the kernel semantics and the frozen encoding convention. On the reader side: the
unfolded size of xt is Et, where Et satisfies a recursion of the form E0 = 1, Ei+1 = 2Ei,
i.e. Et is on the scale of a power tower of height t; by the reader unfolding convention, if
the in-layer confirmation record of any layer is to be replayed within budget h, that layer
confirms at most on the order of h unfolded symbols; but chain coverage of πt requires
that all Et-order unfolded content be confirmed at the various layers of the chain, so the
number of layers of the chain is at least on the order of Et/h. The lower bound here
is a lower-bound argument under the definition-level cut, and belongs to a different cut
from the already-closed upper bound E(π)/h + 1 of the symbol-discipline fine chain; by
Appendix C.4 the two cannot be averaged side by side. [Proved]
18

What is preserved: the definitional compression family realises “machine cost grows
linearly with the parameter, reader debt grows hyper-operationally with the parameter”,
and the two kinds of cost are split apart by the same text.
Common misreading: Et is the number of symbols the machine actually processes;
in fact Et is the number of symbols the reader must unfold, while the machine, under
call-by-need semantics, processes only O(t).
Remark 4.3 (Separation of machine-side and human-side measurement). In Construction
One, the in-layer confirmation records are produced by the reader side, and their length
and replay cost are counted only in h, not in M; M counts only the symbol-processing
volume of the kernel under call-by-need. The two measurement channels are distinct, and
this is the premise of all growth-order statements in this construction. [Proved]
What is preserved: the separation of M and D is not rhetoric but a separation of
disciplines: the same object is entered as two numbers in two ledgers.
Common misreading: human-side replay of in-layer records increases the kernel cost;
in fact, by Definition 2.7, the human-side budget is used only for h.
4.2
Construction Two: A Large Certificate with a Verification
Checker
Construction 4.4 (Statement 4.2). Take a proof whose conclusion is a finite enumeration
proposition, structured as follows: first give the specification of a checker C and a proof
of its correctness, of fixed length; then give a certificate c of size N such that C returns
accept on c. The reader model is explicitly of two kinds. Trusted-record model: the reader
confirms the specification and correctness proof of C (fixed length), and then confirms
that the execution record “C returns accept on c” actually exists; the in-layer confirmation
record of the latter is a single-step checking script—verifying the existence and format
of the machine execution record, whose replayability is guaranteed by the record itself.
In this case the chain is a constant number of layers c0, and the length of the in-layer
confirmation record at each layer does not grow with N. Machine side: verification must
run C on c, and the cost grows at least linearly with N: M ≥N. Independent replay
model: the reader must replay the full execution of C on c on its own, and the in-layer
confirmation record must contain this full replay script, which grows with N; hence that
layer cannot be replayed within a constant budget, the number of layers of the chain
grows with N, and the distinction between the two models is itself registered as the value
of a reader background field. [Proved]
What is preserved: the same proof gives two different D readings under the two reader
models; the choice of model is a registration parameter, not rhetoric.
Common misreading: the trusted-record model encourages credulity; in fact this model
registers the replayable step “confirm that the execution record exists and is correctly
formatted”, and what is trusted is only the faithful record of machine execution, not the
content of the conclusion.
4.3
Theorem One: The Explicit Form of One-Sidedness
Lemma 4.5 (Forward envelope). Suppose the kernel satisfies termination (a total kernel
of Lean/Coq type: the unfolding programs of all accepted definitions terminate), and the
registration discipline takes the values of item 2.1 of the discipline of Definition 2.7 (M in
19

the symbol-count discipline, or in the kernel-step discipline with the registered combination
satisfying the read-in lower bound; h in the symbol-count discipline, or in the person-hour
discipline with an attached reading-speed convention). Then there exists a computable
function f0 (depending on the frozen encoding convention, the kernel semantics, and the
symbol discipline of h) such that for all π, D(π, h) ≤f0(M(π)). [Proved]
Proof. In three steps. Step one: E(π) is computable. A total kernel guarantees that
unfolding terminates; full unfolding is a mechanical process, and its symbol count E(π)
can be computed by an algorithm. Step two: D(π, h) ≤E(π)/h+1. Cut the full unfolding
along formula boundaries into blocks of at most h symbols each, take each block as a
layer, and take the in-layer confirmation record to be a “line-by-line reading” type of
manual confirmation script: list line by line the preceding line or axiom number on which
each line of the block relies, replayable by a third party from the same material list; the
transitions between adjacent blocks are handed to the kernel for replay with an attached
script; the end-of-chain equivalence check is the equivalence check between the end of the
full unfolding and the conclusion of π. This chain satisfies the three items of the coverage
test, and the number of layers is at most E(π)/h + 1. The step “each block has at most
h symbols, hence the confirmation of that block falls within h” is registered precisely
by the convention of item 2.1 of the discipline: under the symbol discipline it is given
directly by 1 symbol = 1 unit, and under the person-hour discipline it is given by the
attached reading-speed convention. Step three: let Emax(m) = max{E(σ) : M(σ) ≤m}.
By the read-in lower bound of item 2.1 of the discipline, the candidates σ are finite; each
E(σ) is computable; hence Emax is computable. Taking f0(m) = Emax(m)/h + 1, we have
D(π, h) ≤f0(M(π)) for all π.
What is preserved: understanding debt is constrained by verification cost through a
computable function, the constraint is written out explicitly, and the bounding function is
itself the envelope function Emax; the discipline premises on which the constraint rests are
explicitly registered and are not absent from the theorem statement.
Common misreading: this bound has practical use; in fact the hyper-operational
growth rate of Emax gives it only principled significance, and the dependence of the bound
on the constant h is already registered in the parameters of f0.
Lemma 4.6 (Saturation of the envelope). Under the same set of premises as Lemma 4.5
(termination, discipline item 2.1), Emax(m) is at least of hyper-operational order:
Emax(m) ≥2 →2 →(m/C) (where C depends only on the kernel and the encoding
convention, and 2 →2 →r denotes the value of r levels of Knuth arrows). Construc-
tion One, modified according to the arrow family, realises this lower bound: registering
the base function and the iteration rule with O(m) symbols gives an unfolding size of
2 →2 →(m/C). Hence, writing Dmax(m) = max{D(σ, h) : M(σ) ≤m}, we have
Earrow(m/C)/h ≤Dmax(m) ≤Emax(m)/h + 1, where Earrow is the arrow lower envelope.
Both the upper and lower envelopes of Dmax are computable functions. [Proved]
What is preserved: the forward envelope is not a loose, extravagant upper bound;
Construction One squeezes the gap down to within the hyper-operational scale, and the
growth pattern of Dmax is completely determined.
Common misreading: Dmax is computable; in fact the computability of the two
envelopes does not imply the computability of the squeezed object, and the exact value of
Dmax remains unknown.
20

Theorem 4.7 (The explicit form of one-sidedness). Under call-by-need semantics, sat-
isfying termination, and with the registration discipline taking the values of discipline
item 2.1: (a) there exists a computable function f such that for all π, D(π, h) ≤f(M(π))
(Lemma 4.5); (b) for any computable function g, there is no M(π) ≤g(D(π, h)) holding
for all π; equivalently, for any computable g there exists π′ such that M(π′) > g(D(π′, h)).
[Proved]
Proof. (a) is Lemma 4.5. (b) Given a computable g. Take the trusted-record model
instance of Construction Two with certificate size N satisfying N > g(c0), where c0 is
the constant number of layers under that model. By Construction Two, D(π′, h) ≤c0
and M(π′) ≥N. By monotonisation of g (any computable function may be replaced
by its upper envelope, a monotonically non-decreasing function, without affecting the
conclusion), g(D(π′, h)) ≤g(c0) < N ≤M(π′). Hence π′ is as required.
What is preserved: the two directions are asymmetric and the direction is fixed:
machine cost computably constrains understanding debt, while understanding debt cannot
constrain machine cost by any computable function; the discipline premises of the forward
constraint are registered, and the reverse breakdown depends on no discipline convention.
Common misreading: cheap verification implies cheap understanding, or cheap un-
derstanding implies cheap verification; in fact the former holds only in the sense of the
hyper-operational envelope f0, and the latter is explicitly broken by Construction Two.
Conditional statement 4.8 (Reversal under a non-terminating kernel). [Conditional
depth: the kernel permits non-terminating unfolding of definitions, i.e. the termination
premise is abandoned; the Lean-type kernel in which the instances of this paper reside
does not satisfy this condition, so this statement enters no downstream argument in
the main text and serves only as a boundary registration.] If the kernel permits non-
terminating unfolding, then Lemma 4.5 fails: E(σ) may diverge, and Emax(m) degenerates
into a busy-beaver type function, which is incomputable and dominates every computable
function; in this case, for any computable f there exists π such that D(π, h) > f(M(π))
(take an instance attaining Emax). The one-sided unboundedness of the first half-formula
characterises precisely not the essential relation between “understanding” and “verification”,
but the switch of the premise “whether the kernel terminates”. [Proved (within the
condition)]
What is preserved: the one-sided unboundedness of the first half-formula is a conditional
theorem about kernel termination, the condition is explicitly registered, and it explains
why the intuition seems to have a counterpart in mathematical practice.
Common misreading: a non-terminating kernel may be adopted in order to salvage
unboundedness; in fact the termination of the proof assistant kernel is the foundation of
its trustworthiness, and this condition has no practical appeal.
4.4
Theorem Two: Lineage Calibration
Theorem 4.9 (Lineage calibration). Let C0 be the sum of the encoding constants of the
two directions of Lemma 3 (depending only on the frozen encoding convention). For any
ε < C0, there is no computable process P of the following kind: on input a family of
certified chains all passing the three items of the coverage test, it outputs a yes/no decision,
satisfying (i) soundness: it decides yes only if the difference between the minimum number
of layers of the family and D(π, h) does not exceed ε; (ii) canonical completeness: for
21

every target text x and every budget k not less than |x| plus a constant, letting F(x, k) be
the canonical chain family obtained by unfolding, under the frozen encoding convention, all
candidate descriptions of length at most k, P outputs yes on F(x, k) when the difference
between the minimum number of layers and the true understanding debt does not exceed ε.
Here “chain with coverage certificate” is taken in the sense of Definition 2.5 of Chapter 2,
passing all three items, including replayability of the in-layer confirmation records; if the
in-layer records in the input family are not replayable, then the family does not satisfy the
input condition, and the constraint on P does not cover such inputs. [Proved]
Proof. Suppose such a P exists. First register two facts. Fact one: F(x, k) is computably
presented. By Definition 2.5 of Chapter 2, the three items of the coverage test—replay of
the in-layer confirmation records, replay of the transition scripts, and the end-of-chain
equivalence check—are all decidable procedures; hence one may enumerate all candidate
descriptions by length, unfold them into candidate chains, and retain those passing the three
items, obtaining F(x, k), and the minimum number of layers min F is computable. Fact
two: for the canonical family, the difference between min F and the value of the structure
function at e(x) depends only on the encoding constant (Lemma 3, both directions), so the
difference between min F and D(πx, h) does not exceed C0. Construct an approximation
algorithm A: on input (x, k), compute min F and run P. If P outputs yes, then by
soundness and min F ≥D (the family is obtained by unfolding candidate descriptions and
is a subfamily of all certified chains, so D ≤min F), we get D(πx, h) ∈[min F −ε, min F].
If P outputs no, then by canonical completeness (it must decide yes when the gap is ≤ε)
the gap is > ε, and the upper bound D < min F −ε is given by “min F −D > ε”; the
lower bound D ≥min F −C0 is given by fact two, “gap ≤C0”. Combining the two gives
D(πx, h) ∈[min F −C0, min F −ε). Hence, whatever decision P outputs, A squeezes D
into a computable interval of width not exceeding C0 (the yes branch is [min F −ε, min F],
width ε; the no branch is [min F −C0, min F −ε), width C0 −ε). By Lemma 3, this
simultaneously gives a uniform approximation of the structure function value within the
same width, contradicting Lemma 2.
What is preserved: each point of the lineage is inherently only an upper-bound reading;
for “has approached the shortest chain” to become an assertable proposition, its evidence
can only come from an independent lower-bound certificate outside the framework, such
as a layer-exclusion argument given by a third party with a replayable script.
Common misreading: some clever program can circumvent this theorem; in fact, after
the two patches close off both escape routes—the trivial program (always reject) and the
slack error (always accept)—the reduction is strict.
Remark 4.10 (Necessity of the two patches). The always-reject program satisfies the one-
sided soundness constraint (vacuously), so without canonical completeness the theorem is
empty; when ε is not less than C0, the always-accept program is always sound (the gap of
the canonical family never exceeds C0), so without the sub-slack restriction the theorem
is empty. Each of the two trivialisation directions is closed by one patch, and only then
does the negative content of the theorem become visible. [Proved]
What is preserved: the validity of Theorem 4.9 is conditional on blocking the trivial
programs, and the placement of the patches is itself auditable.
Common misreading: the patches are technical concessions; in fact they precisely
delimit the legitimate semantic boundary of the word “calibration”.
22

4.5
Comparison of the Two Constructions and Methodological
Conclusions
Table 1: Cost and debt comparison of the two constructions
Construction
Verification cost (M)
Understanding debt (D)
Mechanism
Construction One
(definitional
compression)
Grows linearly with the
parameter: M ≤C · t
Under the definition-level cut there is no
closed chain, and by the lower-bound
argument the number of layers is ≥Et/h
order; under the symbol-discipline fine
chain D(π, h) ≤E(π)/h + 1 (see
Appendix C.4—the two values belong to
two cuts and cannot be averaged side by
side)
Unfolding is skipped by the
machine on demand and borne
by the reader under the
convention
Construction Two
(checker plus large
certificate,
trusted-record
model)
Grows at least linearly
with the certificate size:
M ≥N
Constant layers: D ≤c0 (closed reading)
The reader confirms only the
checker specification and the
existence of the execution
record
(Table note: the understanding debt of Construction Two is a closed reading, i.e. its
in-layer confirmation records are replayable; the value of Construction One is registered
under the lower-bound argument, and the closed upper bound of its symbol-discipline fine
chain is given in Appendix C.4; the two values belong to two cuts and cannot be averaged
side by side; open readings are not counted.)
Three methodological conclusions. First, the inference from “machine verification
has passed” to human readability holds in the sense of Lemma 4.5—D ≤f0(M)—but
this bound is a hyper-operational envelope, logically justified and practically unusable;
extrapolating digestion speed from certification speed, extrapolating without defence
on this envelope, is precisely the failure mode warned of by Construction One and the
events of Chapter 6. Second, the inference from “humans read it smoothly” to machine
verification cost does not hold: Construction Two gives an explicit instance in which
understanding debt is bounded while verification cost is arbitrarily large; the failure
mechanisms of the two inferences differ and cannot compensate for each other. Third,
the inference from “many compression rounds have been done” to “the shortest chain
has been approached” does not hold: Theorem 4.9, under the cited constraints, excludes
self-certifying calibration, and any approximation claim must introduce an independent
lower-bound certificate outside the framework. Together the three constitute the corrected
boundary: the one-sided bound exists and its direction is fixed (D is constrained by M,
M is not constrained by D), while “approaching the optimum” is not a corollary of the
reading curve but an independent proposition requiring external evidence.
What is preserved: this chapter nails down the direction of one-sidedness and explicitly
registers the conditions under which calibration impossibility holds (sub-slack, canonical
completeness, input containing in-layer confirmation), so that every negative conclusion
can be reviewed against its conditions.
Common misreading: the negative conclusions mean that compression work is mean-
ingless; in fact compression work produces registrable upper-bound points of D, whose
lineage value is unaffected by any conclusion of this chapter; what is affected is only the
way the endpoint of the lineage is interpreted.
23

5
Directionality of the Measurable Points
This chapter answers an operational question: when D(π, h) is used as an observable,
what can actually be measured, what cannot be measured, and how the unmeasurable
part is fixed in pre-registered form. All statements in this chapter rest on an asymmetry
given by Proposition 2.1 of Chapter 2: the upper bound comes from the existence of a
concrete chain and is constructive evidence; the lower bound comes from the non-existence
of an entire class of objects and usually has no finite certificate. This chapter unfolds
the asymmetry into four blocks: the registration rules and reading-status labels of the
lineage, the lineage circuit-breaker and archiving rules, three prohibited usages, and a
set of pre-registered falsification conditions. The in-layer confirmation record plays a
dedicated role among them: it is the sole gate distinguishing a “closed reading” from an
“unclosed upper bound,” and every point of the lineage must carry its own closure state.
5.1
Explicit characterisation of measurable objects
Statement 5.1 (Explicit form of measurable objects). Under the registration system of
Chapter 2, a measurable object is: a certificate-bearing chain that passes all three items
of the coverage test, together with its number of layers, the h value of the chain, the
registration sheet numbers of each layer, and the coverage certificate number. The three
test items are: the in-layer confirmation record is replayable, the inter-layer transition
script is replayable, and the end-of-chain equivalence check passes. A chain whose in-layer
confirmation record is not replayable, even if furnished with the remaining credentials,
yields only an unclosed upper bound and does not enter the closed lineage. Candidate
chains without certificates are not counted in any reading. [Proved]
The preserved meaning: measurability is defined by the test criteria, not by instrument
precision; the existence of a reading is equivalent to a set of credentials passing the three
replayable tests.
Commonly misread as: a chain furnished with a registration sheet and a certificate is
automatically a closed reading; in fact the registration sheet must contain the fourth field
(the in-layer confirmation record) and that record must pass third-party replay before
closure is a proved state.
This characterisation directly inherits the two immediate properties of Proposition
2.1, but splits “upper-bound friendly” into two registration tiers. The first tier: any
chain explicitly written out and passing all three items gives a closed upper bound of
D(π, h), whose value is countable and whose credentials can be independently reviewed.
The second tier: a chain whose in-layer confirmation record is not replayable still has its
number of layers registered, but only as an unclosed upper bound entering the remark
column of the lineage; it does not serve as closed evidence, nor does it participate in any
derivation premised on closed readings. The existence of the two tiers makes the property
“upper-bound friendly” itself an auditable statement: the auditor need only spot-check the
replay results of the fourth field of each layer’s registration sheet to decide which tier each
point of the lineage belongs to.
That h is a registration parameter has a direct consequence in the lineage context.
The same text gives different minimal numbers of layers under different h: when h is
coarse, a single page can form a layer and the reading becomes smaller; when h is fine,
layers are sliced thinner and the reading becomes larger. Hence a single numerical value
of the lineage has no comparative meaning across readings; each reading must register the
24

value of h, the unit of measurement and the start–end convention, and the registration
sheet number together, otherwise the point does not enter the lineage. This rule is not
conservatism but a corollary of Proposition 2.1: the evidential force of an upper-bound
point comes entirely from its credential chain, and h drift decouples the credential chain
from the reading, whereupon the reading loses its evidential force.
verification cost M(π)
D(π, h)
forward envelope
exists
D ≤f(M), with f
computable and
written out
(a) constructive
understanding debt D(π, h)
M(π)
no computable g with
M ≤g(D): every
candidate is beaten
somewhere
π′
M(π′) >
g(D(π′, h))
for every g
(b) the reverse direction fails
The two directions have different failure mechanisms, so neither
compensates the other: the bound that exists was constructed, the one
that does not was refuted by an explicit family.
Figure 2: One-sidedness. (a) Under a call-by-need, terminating kernel the forward envelope
exists and is constructive: a computable, explicitly written f with D(π, h) ≤f(M(π)) for every
π. (b) No computable g bounds verification cost by understanding debt: for every g there is a π′
above it. The lineage can therefore be read only as an upper-bound curve — each certified chain
supplies an upper bound on D, and no finite certificate supplies a lower one.
5.2
The lineage as an upper-bound curve
Registration 5.2 (Fields of a lineage reading). Each point of the lineage registers the
following fields: round number; number of layers of the certificate-bearing chain; value of h,
unit of measurement, start–end convention; the h-registration sheet number of each layer;
coverage certificate number; reading-status label (one of [valid], [lineage frozen–patch
inflation], [lineage frozen–posture veto], [unclosed upper bound], annotated per Registration
Rule 5.3.1; a point taking [unclosed upper bound] must note the specific unclosed item—
missing in-layer confirmation record, failed replay of the in-layer confirmation record,
failed replay of the transition script, or failed end-of-chain equivalence check, at least one).
Any reading with incomplete fields does not enter the lineage. [Proved]
The preserved meaning: the lineage is an upper-bound curve with a complete credential
index, and each point can be traced by its fields back to a set of replayable tests.
Commonly misread as: the lineage is a numerical sequence, and a drop in the number
of layers means all is well; in fact a drop in the number of layers is comparable only within
the same h, the same registration convention, and the same closure state.
Statement 5.3 (Interpretive boundary of the lineage). As compression work advances,
the lineage gives a measured curve with only upper bounds and no lower bounds: each
point is a closed upper bound of D(π, h), and the whole curve asserts “understanding
debt is at most this,” never “understanding debt is approximately this.” The shape of
the curve—rate of descent, position of stagnation, change of slope under different h—is
25

meaningful within a fixed convention; the absolute value of a single point is meaningless
in cross-convention comparison. [Proved]
The preserved meaning: the lineage is one-sided evidence, and its entire information
content resides in “at most”; any “approximately” requires additional evidence outside the
framework.
Commonly misread as: a long-term lineage record itself characterises the level of D; in
fact the lineage at most characterises the descent trajectory of the upper envelope of D.
From this an operational criterion follows. If some compression draft claims “the core
idea has only very few layers,” the value of that claim equals the explicitness of its chain
and the completeness of its certificates: if the chain can be written out, every registered
object is in place, and the in-layer confirmation record passes third-party replay, the claim
stands as a reviewable closed upper bound whose value is exactly the claimed number
of layers; if it cannot be written out, or is written out but the in-layer record is not
replayable, the claim is only an unclosed estimate whose proved content is zero, leaving
only an upper bound awaiting supplementary registration. This criterion translates an
evaluative question of the kind “simplicity of the idea” into a testable question of the kind
“whether the credentials are closed”; the translation is faithful in both directions, because
by Proposition 2.1 there is no third form of evidence.
5.3
Lineage circuit-breaker and archiving rules [Proved]
The lineage consists of a series of closed upper-bound readings derived from coverage
certificates. The qualification of a reading inherits the state of the upstream coverage
certificate and registration sheet.
Rule for upward propagation of registration state:
• If the registration sheet corresponding to a reading triggers the patch-inflation
circuit-breaker, then that lineage point becomes lineage-frozen.
• If a reading triggers a posture veto, then that lineage point likewise enters the
lineage-frozen state.
Definition 5.4 (Lineage-frozen reading). [Proved] A reading in the lineage-frozen state
retains all registration sheet numbers and certificate numbers and can be reviewed by a
third party; but it is no longer regarded as a valid lineage data point, may not participate
in analysis of the lineage curve shape, may not be used for extrapolation, interpolation,
or trend claims, and is retained only as an archived reading.
Registration 5.5 (Status labels of lineage output). [Proved] When the lineage is output,
each data point must be annotated with a status label: [valid] / [lineage frozen–patch
inflation] / [lineage frozen–posture veto] / [unclosed upper bound]. Only data points
whose status is [valid] may be used to discuss the shape of the lineage curve.
The preserved meaning: the lineage as an observable has its analytical qualification
depend on the state of all upstream registration credentials; when internal defects of the
credentials reach a threshold, the observational data themselves are retained but the right
of analysis is withdrawn; this operation does not modify the value of the original reading,
only its right of use in lineage analysis.
26

Commonly misread as: lineage freezing is equivalent to deleting the data point; in
fact the original reading is archived in full, only its qualification for statistical and curve
analysis is revoked.
[Programme] A lineage-point automatic screening tool can be implemented in future
work: given a set of coverage certificates, batch-trace upward the registration-sheet gaps,
patch counts, and posture marks, and automatically stamp status labels on lineage points.
5.4
Three prohibited usages
Statement 5.6 (Three prohibited usages and their sources). First, it is prohibited to
assert a specific numerical value of D from a single lineage point or from the curve: the
exact value of D is incomputable (Chapter 3, Lemma 1, transmitted through Lemma
3), and a uniform-error-bound approximation does not exist (Chapter 3, Lemma 2), so
“roughly knowing how long the shortest chain is” is excluded in the algorithmic sense.
Second, it is prohibited to assert a lower bound from the lineage: “at least k layers are
required” excludes an entire class of chains and usually has no finite certificate; the second
property of Proposition 2.1 has already excluded it from the measurable range. Third,
it is prohibited to announce approach to optimality from the growth of a chain family:
by Chapter 4, Theorem 2, for any error smaller than the encoding slack C0, there exists
no computable decision procedure that is both reliable and complete on the canonical
family; hence if “approaching the shortest chain” is to become an assertable proposition, its
evidence can only come from an independent lower-bound certificate outside the framework.
[Proved]
The preserved meaning: the boundaries of the three prohibitions are supported
respectively by Lemma 1, Proposition 2.1, and Theorem 2; the prohibited list is an
operational compilation of three existing conclusions and contains no new empirical claim.
Commonly misread as: these prohibitions mean compression work cannot produce
knowledge; in fact they only strike out three out-of-bounds interpretations, and the
legitimate use of the lineage as an upper-bound curve is fully retained.
The precise shape of the third prohibition needs to be stated, because it is the
most easily misused. What Theorem 2 excludes is a calibration procedure that “reads
only the chain family and its certificates and introduces no independent lower-bound
evidence,” and the reliability level it excludes is sub-slack—that is, the case where the
claimed approximation error is smaller than the encoding constant C0. This does not
exclude much coarser practical judgements: for example, a wide-error judgement such
as “this text evidently still needs dozens of layers” lies outside the exclusion of Theorem
2, because the reduction in the theorem depends on the tightness of the error. The
registration requirement is therefore: whenever an error claim enters the sub-slack region,
an independent lower-bound certificate must be attached; a wide-error judgement may
omit it, but may not be registered using the words “approximation” or “optimal.”
5.5
Pre-registered falsification conditions
The endpoint interpretation of the lineage is an empirical expectation; it is itself neither a
theorem nor a measurement. To fix it as a reviewable object, five registered objects must
be frozen before compression work begins.
27

Registration 5.7 (Five frozen registered objects). First, the compression round table:
the target text range and completion criterion of each round are declared in advance.
Second, the h-registration sheet template: fields per Chapter 2, Definition 2.2, containing
the minimal description of reader background, the list of explicit materials, and the unit of
measurement and start–end convention. Third, the in-layer confirmation record template:
exactly consistent with the fourth field of the h-registration sheet; the formats of the two
frozen options (manual confirmation script or machine-assisted confirmation record) are
given separately, and each round uses only the option contained in the template. Fourth,
the stagnation parameter r: a positive integer given in advance, with the meaning given
below. Fifth, the format of the independent lower-bound certificate: a layer-exclusion
argument given by a non-writer of the lineage and accompanied by a replayable script,
the script satisfying the same replayability standard as the transition script and the
equivalence check in the coverage test. [Proved]
The preserved meaning: the five registered objects fix the ex ante form of the contested
point “lineage endpoint,” so that ex post disputes can be traced field by field back to the
frozen items.
Commonly misread as: freezing templates hinders compression work from improving
its own methods; in fact what is frozen is the test convention, not the working method,
and new readings produced by methodological evolution are registered under new rounds.
Statement 5.8 (Handling of stagnation and unclosed rounds). Stagnation is defined
as: within r consecutive rounds, the minimal number of layers of the closed readings is
unchanged. Here “closed reading” is taken in the sense of Statement 5.1, namely that the
in-layer confirmation record is replayable; if in some round no closed reading is produced
because of a missing in-layer confirmation record or a failed replay, that round is not
counted in the r consecutive rounds, and the remark column of the round table must be
annotated “unclosed” together with the specific unclosed item. Stagnation is judged only
on the sequence of closed readings, for the direct reason: an unclosed round has no point
entering the lineage, so there is no way to judge whether the number of layers changed; if
unclosed rounds were allowed to count, the writer of the lineage could evade the stagnation
judgement by strategically leaving certain rounds unclosed, and pre-registration would
thereby lose its protective force. [Proved]
The preserved meaning: stagnation is a judgement defined on the closed subsequence,
with evasion strategies explicitly blocked.
Commonly misread as: unclosed rounds are discarded; in fact they are retained in the
remark column of the lineage in the form of upper-bound readings, merely not participating
in the stagnation judgement.
Statement 5.9 (Falsification condition). After the five registered objects are frozen,
the falsification condition for the empirical expectation “the compression lineage will
approach the shortest chain” is: if stagnation occurs and at the same time no independent
lower-bound certificate conforming to the format of item five of Registration Rule 5.2
exists, then the empirical expectation fails under this registration format, and the endpoint
interpretation of the lineage retreats from “approach” to “formation of an upper-bound
plateau.” This condition is a registration rule within the framework: the executor of the
judgement is moved away from the writer of the lineage and handed to a third party
issuing the certificate according to the frozen format, but it remains part of the registration
system of this paper, and all materials required for the judgement—the round table, the
reading fields of each round, the unclosed annotations—lie inside the system. [Proved]
28

The preserved meaning: the falsification condition makes “failure of approach” a
proposition decidable under an evidentiary standard agreed in advance, rather than an
unresolvable dispute.
Commonly misread as: the falsification condition proves the expectation false; in fact
it only gives the failure criterion of the expectation, and the truth value of the expectation
must await the actual evolution of the lineage and be adjudicated by that criterion.
The four blocks of this chapter—the explicit characterisation of measurable objects,
the lineage circuit-breaker and archiving rules, the three prohibited usages, and the
pre-registered falsification conditions—share one underlying structure: whatever can be
closed is handed to replayable tests; whatever cannot be closed has its unclosed state
registered and its test convention frozen. Chapter 6 applies this rule set to a concrete
event, whose reading is precisely an upper-bound point bearing an unclosed annotation.
6
First Observation: The Riemann Hypothesis
Formalisation Library
This chapter applies the registration system of Chapters 2 to 5 to a concrete event. The
purpose is demonstration, not testing: to demonstrate how one upper-bound reading is
registered, how it is judged unclosed on the in-layer confirmation dimension, and what
position this unclosed reading occupies in the lineage. All numerical values in this chapter
belong to the measurement layer, and their sources are registered one by one. This chapter
makes no independent judgement about the mathematical content of the formalisation
library; the library is treated only as a source of one upper-bound reading.
6.1
Fact Layer and Derived Quantities
Registration 6.1 (Fact layer). The following facts cite a community announcement;
the source is registered as a citation of an external announcement, not as independent
verification by this paper: the Lean formalisation library has approximately 17.37 million
lines and more than 170,000 files, depends only on Mathlib, and completed community
verification within a single day in November 2026 according to pre-announced standards;
the verification items include statement comparison, independent compilation, kernel
replay, and axiom scanning.
The community guide annotates key steps extensively
with “citation rather than reproof”. [Measurement] (The numerical values and process
descriptions are evidence, not theorems; the upper bound on evidential force is the
credibility of the cited announcement itself.)
The announcement and guide cited in this section are registered together as external
event sources: EVT-1 = the public announcement that the Riemann hypothesis Lean
formalisation library passed community verification (November 2026; the source of the
readings on line count, file count, verification items, and time consumption); EVT-2 = the
GRH guide for non-experts released with that announcement (the source of the “citation
rather than reproof” annotations). Both are transcriptions of public counts; the upper
bound on credibility is given by the fourth treatment idealisation of Statement 7.3, and
this paper does not conduct independent verification. Wherever Chapter 6 and Appendix
G involve readings of this library, they refer back to EVT-1/EVT-2.
29

What is preserved: all subsequent statements in this chapter proceed from these
cited facts; the source level is given explicitly in the registration and can be replaced by
independent review results.
What is easily misread as: this paper endorses the verification results of the library.
In fact this paper only cites its announcement; independent auditing is outside the scope
of this paper.
Proposition 6.2 (Calibre and sensitivity of derived quantities, Statement 6.1). Under
the conversion calibre of forty lines per page, the library corresponds to more than 400,000
pages. This quantity is a derived quantity rather than a new fact: the lines-per-page
calibre is declared as a registration parameter, and a sensitivity statement is given—under
alternative calibres of thirty to sixty lines per page, the page count lies between 270,000
and 580,000; the order of magnitude is unchanged, so “more than 400,000 pages” as a
statement of magnitude is insensitive to the conversion calibre. [Measurement] (It is
evidence, not a theorem.)
What is preserved: the derived quantity is registered with its own calibre and sensitivity
interval; the magnitude conclusion does not depend on the choice of a single-point
conversion.
What is easily misread as: the page count is exact. In fact the page count is only the
incarnation of the line count under a declared calibre; the line count is the cited fact.
6.2
Registration of the Reading
Registration 6.3 (Obtaining the reading). Take a coarse-grained h according to the
system of Chapter 2: the reader background is registered as “a researcher with training in
the field”, the budget is measured in person-hours, and the layer is measured in pages.
Under this h, there exists an explicit candidate chain: the pages of the guide serve as
layers, and the citation relations within the guide serve as the basis for transitions; the
number of layers is the order of magnitude of the page count. This candidate chain yields
an upper-bound reading of D, registered according to Registration Rule 5.1 of Chapter 5.
[Proved]
What is preserved: the page-count order of magnitude is a legitimate, registrable
upper-bound reading; its existence is given directly by the public availability of the guide
text.
What is easily misread as: the page-count order of magnitude is a closed reading. In
fact it has not yet passed the three tests of the coverage test.
Registration 6.4 (Judging the closure state). The coverage test is performed on the
candidate chain according to Definition 2.5 of Chapter 2. Transition step and end-of-chain
equivalence check: the in-library proofs pointed to by the guide’s citation relations can
be verified by kernel replay; this item has a closed path. In-layer confirmation step: for
every layer annotated by the guide as “citation rather than reproof”, the proof of the
proposition of that layer lies at the cited location, and the reader, using the material
given at that layer, cannot complete confirmation within that layer’s budget; according
to the unclosed handling of Registration Rule 2.2 and Registration Rule 5.1, the state
of the in-layer confirmation record of these layers is registered as “not replayable—the
cited location is not expanded; confirmation must be added at the cited location”. Hence
the entire candidate chain is judged unclosed: it is an unclosed upper bound, and its
30

upper-bound reading is registered in the remarks column of the lineage as “page order of
magnitude, unclosed; the open item is the layers whose in-layer confirmation records are
not replayable”. [Proved]
What is preserved: the source of the unclosedness is located layer by layer to the
in-layer confirmation dimension, rather than being a vague “nobody has read it all yet”.
What is easily misread as: unclosed means the reading is invalid. In fact an unclosed
upper bound retains all its evidential force; it merely cannot serve as closed evidence.
This judgement is worth spelling out mechanistically. Annotating “citation rather than
reproof” in the guide is a normal and reasonable practice in mathematical writing: the
function of a guide is navigation, not reconstruction. But under the registration format of
this paper, its registration consequence is determinate: the in-layer confirmation record of
the material cited by that layer must be attached at the cited location, and when the cited
location is not expanded, that record is not replayable at this layer. Thus the open item
is not a defect of the guide, but the necessary form that arises when the coarse granularity
of the reading meets the confirmation norm. To turn it into a closed reading there is only
one path: supply the in-layer confirmation records at the cited locations, or re-cut the
layers under a finer h so that each layer falls within the replayable range. The workload
of both paths is precisely what understanding debt measures.
6.3
Two Rough Spots in the Reading
Proposition 6.5 (Rough spot one: the granularity of h, Statement 6.2). The verifiability
differs enormously from page to page: a page may be a trivial interface description, or it
may be a complete proof of a key lemma. Taking pages as layers amounts to compressing
segments of vastly different character into the same layer thickness, so the upper bound is
extremely loose. The direction of the looseness is determinate: the true minimum number
of closed layers is no greater than the page order of magnitude, but may be far smaller
than it. [Proved]
What is preserved: the upper bound given by the coarse-grained h has a reliable
direction and a luxurious value; this is what is retained after parameterisation.
What is easily misread as: a loose upper bound means the framework fails. In fact
a loose upper bound is an expected consequence of the parameter value; taking h finer
tightens it, and the cost of tightening is registered separately.
Proposition 6.6 (Rough spot two: the form of the open item, Statement 6.3). The
concrete form of the open item is layers whose in-layer confirmation records are missing
or not replayable; their number varies with the density of the guide’s annotations. These
layers are not counted among the layers already falling within h, so the actual number of
layers of the chain exceeds the page count, and the upper-bound reading must be understood
accordingly. The registration meaning of “the actual number of layers of the chain exceeds
the page count” is: if each page is internally re-cut according to the in-layer confirmation
norm, a demand for more than one layer will arise. [Proved]
What is preserved: the open item makes the page order of magnitude an endpoint of
a directional interval estimate, rather than a point estimate.
What is easily misread as: the actual number of layers is necessarily far greater than
the page count. In fact only “not less than the page count plus the re-cutting amount of
the open items” is registered; the re-cutting amount itself has not yet been measured.
31

6.4
Comparison with the Construction
Proposition 6.7 (Directional consistency, Statement 6.4). The event displays two direc-
tions at once. Verification cost direction: the cost of kernel replay is of the same order as
the text size, and it was completed within a single day. Understanding debt direction: the
order of magnitude of more than 400,000 pages far exceeds the reading bandwidth of any
community, and the guide annotates key places with citation rather than reproof, which
is precisely the form of deferring confirmation to the cited location. This is consistent
with the realistic form of Construction One of Chapter 4: machines process by syntax and
skip expansion by call-by-need, whereas humans expand by meaning, and the expansion
must fall within the layer budget. The forward envelope of Lemma 4.1 of Chapter 4 is
also compatible with this: understanding debt is constrained by verification cost through a
computable function, and the slack of that envelope on the hyper-operation scale makes
this constraint numerically almost uninformative; the event data fall within the envelope
and constitute no test of the envelope whatsoever. [Proved]
What is preserved: the event is compatible with the two construction directions of
the framework; compatibility is the result of two-way registration: the form of the event
falls within the form predicted by the construction, and the numerical uninformativeness
predicted by the envelope is also confirmed by the event.
What is easily misread as: the event verifies the theorems of Chapter 4. In fact the
theorems are constructive mathematical propositions whose truth value depends on no
event; the event supplies only one instance, and the corrected one-sidedness of Chapter
4 has already absorbed the naive inference “fast verification implies fast understanding”
into the envelope.
It must be stated with equal clarity what is not a conclusion. The event is not an
empirical test of Theorem 1, because Theorem 1 is a constructive proposition; the event
is not a counterexample search for Construction One, because the annotation behaviour
of the guide is compatible with, not opposed to, the mechanism of Construction One; the
event is still less a measurement of D, because an unclosed reading is not a reading of D;
it is only one registration point of an upper bound on D.
6.5
Significance for the Lineage
Proposition 6.8 (The first point, not the curve, Statement 6.5). According to the lineage
definition of Chapter 5, the event yields the first point of the upper-bound curve: the round
column is recorded as “community verification round”, the layer-count column as the page
order of magnitude, the h column as the coarse-grained calibre of pages and person-hours,
and the status label column, according to Registration Rule 5.3.1, as [unclosed upper bound].
With only one point, all that can be said is “the upper bound exists and is very high”. What
cannot be said includes “the compression space is already small”—that requires a lower
bound; “the compression space is still large”—that likewise requires a lower bound, although
the large page order of magnitude gives it intuitive appeal; and “the lineage will approach
some value”—that is the empirical expectation governed by Statement 5.5 of Chapter 5,
whose criterion takes effect only after the five frozen registered objects are all in place.
[Proved]
What is preserved: the only legitimate inference of a single-point lineage is that the
upper bound exists; all statements about level and endpoint are explicitly assigned to the
forbidden zone.
32

What is easily misread as: the high numerical value of the first point itself proves the
inaccessibility of understanding. In fact it proves only the height of the upper bound; the
absence of a lower bound leaves “how many layers understanding requires” without an
answer under this registration format.
Proposition 6.9 (Audit boundary, Statement 6.6). This paper does not independently
audit the correctness of the formalisation library, does not verify its axiom scanning results,
makes no judgement about its mathematical content, and does not contact the provers
to obtain evidence. The entire relation of this paper to the event consists of the three
registrations of this chapter: the fact-layer citation, the declaration of the derived-quantity
calibre, and the unclosed upper-bound reading. Wherever other chapters of this paper need
the event, they cite only these three registrations. [Proved]
What is preserved: the separation of the roles of observer and auditor is written into
the registration rules, preventing the act of observation from quietly escalating into the
act of endorsement.
What is easily misread as: avoiding auditing weakens this chapter.
In fact the
argumentative strength of this chapter does not depend on the correctness of the library—
even if the library were found to be defective, what this chapter registers would still be
a genuine upper-bound reading and its unclosed state; the standing of the reading as a
registered object does not depend on the fate of the object it measures.
At this point the registration system has completed its first run: an upper-bound
reading from a real event has been obtained, judged unclosed, annotated with the concrete
dimension of its unclosedness, and placed in the correct position in the lineage. This
chapter deliberately stops at the boundary of the forbidden zone—as to how many layers
this library requires before a community can digest it, what this paper registers is not the
answer, but the list of procedures required to obtain the answer.
7
Conclusions and Boundaries
This chapter performs three closing tasks: it assembles the conclusions of the whole text
in registration form, it fixes the minimal fields of the four classes of registered objects into
a portable list, and it pins the boundaries and limitations one by one to the respective
supporting conclusions. This chapter introduces no new arguments; all content is a
compilation of previously proved statements together with boundary declarations.
7.1
The registration form of the conclusions
Statement 7.1 (Summary of conclusions). This paper turns “machine certification
precedes human understanding” into an observable carrying a budget parameter and a
registration format: the understanding debt D(π, h) is the minimal number of layers of a
certified compression chain covering the proof text, where within a layer the registration
sheet is h-verifiable and carries an in-layer confirmation record, between layers the
transitions are machine-verified and carry a replayable script, and at the end of the chain
the target conclusion passes the kernel equivalence check with the target conclusion; all
three are indispensable, and the absence of any one is registered as an open item. The
skeleton of this quantity is the Kolmogorov structure function: incomputability and the
non-existence of a uniform approximation are transferred from Chapter 3, Lemma 1 and
33

Lemma 2 via Lemma 3 under the frozen encoding convention, and the instantiation
transfers only qualitative conclusions, not any numerical value. The two theorems of
this paper give the complete boundary of this research object. Chapter 4, Theorem 1
(explicit form of one-sidedness): under a kernel with call-by-need semantics satisfying
termination, there exists a computable function f such that D(π, h) ≤f(M(π)) for all π,
and for any computable function g there exists π′ with M(π′) > g(D(π′, h))—verification
cost computably bounds understanding debt, while understanding debt cannot bound
verification cost by any computable function; the two directions have different evidential
forms, the former being the envelope function Emax and the latter the explicit family of
Construction 2. Chapter 4, Theorem 2 (lineage calibration): for any error smaller than
the encoding slack, there exists no computable calibration decision that is both reliable
and complete on the canonical family, and any announcement approaching optimality
must introduce an independent lower-bound certificate outside the framework. Chapter 5
transcribes these two theorems into the registration rules and pre-registered falsification
conditions of the lineage, and constrains the analytical eligibility of defect credentials by
the circuit-breaker and posture pre-check rules; Chapter 6 gives the observation sample of
the first complete run. [Proved]
What is preserved: the observable, the skeleton, the two theorems, the lineage rules
and the first observation form a self-consistent whole, and the validity of each component
traces back to the proof in its respective chapter.
What is easily misread as: this paper proves that understanding can never catch up
with verification; what this paper actually proves is a narrower and more determinate
proposition: between the two costs there is only a one-sided computable bound, and
approaching optimality is not a corollary of the reading curve.
The direction of Theorem 1 must be stated precisely once more, because it runs counter
to everyday intuition. Everyday accounts like to say “machines are fast, humans are slow,
and there is no conversion between the two”; the conclusion of this paper is: a conversion
exists—D ≤f0(M), with f0 explicitly computable—only this conversion is slack on the
hyper-operation scale and practically unusable; and the direction of non-convertibility is
exactly the opposite—however small the understanding debt, it cannot hold down the
verification cost by any computable function. The feeling of “no conversion” in intuition
comes half from the practical uninformativeness of f0 and half from the unboundedness in
the reverse direction; the two halves have independent proofs, and conflating them would
cause their respective conditions (the termination premise, the trust-record model) to be
omitted.
7.2
Summary of registration formats
Statement 7.2 (Minimal fields of the four classes of registered objects). The whole
text uses four classes of registered objects, whose minimal fields are as follows; any
reading not furnished with all of them enters neither the lineage nor any argument. First,
the h-registration sheet: the minimal description of the reader background, the explicit
material list (including lemma numbers and tool versions), the unit of measurement and
the starting and ending conventions (person-hours or symbol count, one frozen), the
in-layer confirmation record (manual confirmation script or machine-assisted confirmation
record, one of the two frozen; the manual script annotates line by line the material number
on which it relies, the machine record annotates the kernel version), and its optional
meta-fields (gap list, patch registry, registration-sheet status marker). Second, the coverage
34

certificate: the identifier of the layer proposition item and the registration-sheet number,
the replayable transition script and the kernel version, the equivalence-check record at the
end of the chain, the index of in-layer h-confirmation records (one line per layer, pointing
to the fourth field of the corresponding registration sheet), and its optional meta-fields (list
of associated gap IDs, copy of the patch registry, circuit-breaker marker of the upstream
registration sheet, posture marker). Third, the verification-cost convention: symbol count
or number of kernel execution steps, one frozen, with no conversion declared; the budget
of the in-layer confirmation record is used only for h, not for M. Fourth, the lineage
reading: round number, number of layers of the certified chain, the value and convention
of h, the registration-sheet number of each layer, the coverage-certificate number, and the
closure status (marked according to registration rule 5.3.1 as [valid] / [lineage frozen–patch
inflation] / [lineage frozen–posture veto] / [open upper bound], with the specific open
item noted for open ones). [Proved]
What is preserved: the four classes of registered objects are the carrying format of
all empirical content in the whole text, and their field list is precisely the verifiability
boundary of this paper itself.
What is easily misread as: the registration format is a kind of documentary burden; in
fact each field corresponds to an independent failure mode, and the corresponding failure
when a field is missing is exactly the argument form excluded by the respective chapters
of this paper.
7.3
Boundaries
Statement 7.3 (Three boundaries). First, h is a registration parameter, and this paper
gives no universal numerical value for the number of layers under any specific h; whenever
a specific number of layers appears, it must be accompanied by an h-registration sheet
(including the in-layer confirmation record) and a coverage certificate (including the
in-layer record index), and if either is missing the number of layers is merely an open
upper bound and participates in no closed argument. Second, the lower bound of D is
incomputable (Lemma 1 via Lemma 3), a uniform approximation does not exist (Lemma
2), and Theorem 2 excludes the possibility of self-certifying an approximation from the
upper-bound chain family, so the lineage of this paper is only a certified upper-bound curve;
at the same time, although the forward envelope of Theorem 1 exists and is computable,
its hyper-operation slack makes it constitute no numerical prediction of the endpoint of
the lineage. Third, this paper conducts no independent audit of the correctness of any
specific formalisation library and makes no judgement of its mathematical content; all
relations in Chapter 6 are confined to three registrations: fact-layer citation, declaration
of derived-quantity convention, and open upper-bound reading. [Proved]
What is preserved: the three boundaries respectively delimit the legitimate scope of
numerical statements, lineage interpretation and observational behaviour, and each carries
the source of its supporting conclusion.
What is easily misread as: the boundaries are a posture of modesty; in fact each
boundary is a proved exclusion—excluding universal numerical values, excluding self-
certified approximation, excluding endorsement behaviour.
Beyond the boundaries there is one piece of conditional content that requires perma-
nent registration. Chapter 4, Conditional Statement 4.1 shows: if the kernel abandons
termination, the forward envelope fails and the first half-formula, one-sided unboundedness,
35

revives in the form of a conditional theorem. This paper does not trade that condition for
a stronger negative conclusion, on the grounds that the termination of the proof-assistant
kernel is the foundation of its trustworthiness, and all instances of this paper lie under a
Lean-style total kernel semantics. That conditional statement serves only as a boundary
registration and enters no downstream argument of this paper.
7.4
Limitations and risks
Statement 7.4 (Limitations and risks). The determinate conclusions of this paper depend
on four idealisations, each with a different failure direction, which must be registered
separately. First, the replayability of the in-layer confirmation record is, on the human
side, a procedural replay: a third party executes the confirmation script step by step
against the registration background; this is not a mechanical decision, and its quality
depends on the genuine match between the third party and the registration background; if
the background of actual readers is systematically lower than the registration background,
the evidential force of closed readings is correspondingly impaired in the real community,
and the registration system of this paper guarantees only that this impairment can be
discovered (manifesting as a failed replay), not that it does not occur. Second, the
reader-unfolding convention is a stipulation at the level of registration convention: it binds
“confirmation” and “unfolding” together and is the load-bearing wall for Construction 1 and
the lower bound of the forward envelope; any reader who holds that understanding may
legitimately exist in compressed form is disagreeing with this paper’s usage of the word
“understanding”, not discovering an arithmetic error in this paper, and this paper’s handling
of that disagreement is to register the convention explicitly rather than hide it. Third,
the reduction of Theorem 2 relies on the decidability of the three coverage-decision items,
which holds on the machine side and holds under the idealisation of manual procedural
replay; if it were proved that there exists an undecidable grey zone in human-side replay,
the formulation of Theorem 2 would need to be correspondingly downgraded, and the
direction of the downgrade is known. Fourth, the fact layer of the first observation relies
on the citation of a community announcement, and the upper limit of its evidential force is
the credibility of the cited announcement; independent review is an unfinished procedure,
not an excluded possibility. [Proved]
What is preserved: the reliability map of this paper is complete—the locations of
determinate conclusions, conditional conclusions and idealisation dependencies are all
marked, and no idealisation is implicit.
What is easily misread as: admitting idealisations weakens the conclusions; in fact
marking idealisations is precisely the proper function of the registration format, the
conclusions are rigorous under their registered conditions, and generalisations beyond the
conditions are explicitly intercepted by the boundary clauses.
Closing remark: a machine can confirm a proof overnight, a human cannot; the
conversion between the two “cannots” exists in principle and is unusable in practice,
while in the reverse direction there is no conversion; and “how far short is the human”
is itself not a reading but a list of procedures that requires evidence from outside the
framework to guarantee it. Writing this list in a registrable format is the first step in
turning “understanding lag” from a sentiment into a research object—the load-bearing wall
of this format is the in-layer confirmation record: every closed reading of this one-sided
bound must carry an in-layer confirmation record, and one not so furnished is merely
36

an open upper bound, and although an open upper bound is legitimate, countable and
registrable, it never answers “how far short”, only “at most how much short”.
Falsification and correction record
Original idea: h-verifiability could be self-reported by the reader, and the h-registration
sheet needed only to register the background, the material list and the budget convention
→falsification mode: the self-report itself produces no replayable confirmation record.
On the same registration sheet, the two classes of claims—inter-layer transition and
end-of-chain equivalence—are machine-verified, leaving scripts and decision outputs that
a third party can rerun; the in-layer “human confirmation” has neither script nor evidence
and can only be guaranteed on the spot by the party concerned. The burden of proof is
therefore asymmetric between the machine side and the reader side: claims on one side
can be independently reviewed, claims on the other cannot, the reading of understanding
debt loses any entry point for external audit, and any budget upper bound premised on
that reading degenerates into self-report →capitalisation destination: the h-registration
sheet template of Chapter 2, 2.1 is expanded from three lines to four, with the fourth
line “in-layer confirmation record” stipulating that a manual confirmation script or a
machine-assisted confirmation record be frozen as one of the two, both paths being
independently replayable and not dependent on the presence of the party concerned; the
coverage-certificate template gains the line “in-layer h-confirmation record index”, pointing
to the corresponding entry in the registration sheet; the toy example fills in this line,
bringing the template from the declaration layer down to the instance layer.
Original idea: the length of in-layer confirmation must grow with the length of the
target text, and hence cannot be accommodated within a finite budget →falsification
mode: this judgement conflates “the record” with “the object recorded”. The content of the
in-layer confirmation record is only the confirmation result of a fixed-length checker plus
a segment of single-step execution trace; its length is determined by the instruction-set
size q, the radix width b and the label-set size t, and is independent of the target-text
length, the number of layers or the budget h; taking “any record grows with the text” as a
premise would misjudge a finite item that is registrable as non-registrable, thereby making
an unnecessary contraction in the budget convention →capitalisation destination: the
dependency list and non-dependency list of Chapter 2, 2.2 and Appendix B are changed
into two separately listed columns: depends on q, b, t; does not depend on target length,
number of layers, h or M; an index overhead item is added to the chain→description
direction, and the description→chain direction states that the record is given directly by
the unfolding sequence, its length being the description length plus a constant, so that
the cost accounting of both sides lands on the same finite quantity.
Original idea: the instantiation of Lemma 3 need only handle the encoding length to
complete the mutual derivation of chain and description →falsification mode: the sentence
“each layer is a segment of the unfolding of that description” requires, besides the encoding
length, in-layer confirmation; an instantiation that accounts only for the encoding length
verifies only that the text of the unfolding can be aligned, not that the unfolding can be
independently confirmed within the budget h. When the in-layer confirmation record is
missing, confirmability is undecidable, and the mutual derivation closes on only one side:
the contraction from chain to description holds, while the reconstruction from description
to chain has no reviewable anchor point →capitalisation destination: the argument
skeleton of Chapter 3, Lemma 3 gains a sentence stating that the in-layer confirmation
37

record is given by the confirmation steps determined by the description, its replayability
guaranteed by the encoding convention, and its length counted into the constant term; in
Appendix C the reader-side accounting and the independent replay model each account
for this record separately, so that the two directions of the mutual derivation each have
an independent verification path instead of sharing a single length argument.
Original idea: a measurable reading is simply “the number of layers of the certified
chain” →falsification mode: the number of layers is itself only a structural count; for a
chain lacking an in-layer confirmation record, its number of layers cannot be confirmed
by third-party replay; counting such a chain into the reading amounts to registering
an open item as a closed item, the upper bound on which lineage calibration relies
loses meaning through the admixture of unreviewable samples, and the direction of the
error is uncontrollable—an unclosable chain may either underestimate or inflate the
number of layers →capitalisation destination: Chapter 5 tightens the definition to “what
is measurable is the number of layers of a chain that is certified and whose in-layer
confirmation record is replayable”; chains without certificates and chains whose in-layer
records are not replayable are excluded from the reading and from any mean or extremum
statistic; the observation of Chapter 6 uses only closed readings and states the excluded
sample size in the main text, so that the reading convention and its evidential basis are
visible together.
Original idea: the “stagnation” in the pre-registered falsification condition can be
judged by the minimal number of layers remaining unchanged for r consecutive rounds →
falsification mode: if in some round the layer-count reading is unclosable due to a missing
in-layer record, it is still counted as “unchanged” under the original definition, which treats
open rounds as evidence of stagnation, diluting or even fabricating the trigger of the
falsification condition with unreviewable samples; on the other hand, for an independent
lower-bound certificate to be reviewable it must carry an explicit status field, otherwise
the reviewer cannot distinguish “the number of layers is indeed unchanged” from “that
round has no closable reading at all” →capitalisation destination: Chapter 6 changes the
definition of stagnation to “within r consecutive rounds, the minimal number of layers of
certified chains whose in-layer confirmation record is replayable is unchanged”, with open
rounds not counted into the r consecutive rounds, the consecutive count resetting to zero
and restarting upon encountering an open round; the round table of Appendix F gains
a column “in-layer confirmation record status” recording round by round whether it is
closed; the open-item list of Appendix G gains the line “layers whose record is missing or
not replayable”, registering that the upper-bound reading of that layer has not yet closed.
Original idea: credential defects can be handled by “patching”, and it is unnecessary to
define when a gap counts as discharged →falsification mode: without defining “whether a
layer with a gap counts as closed”, the inclusion scope of D and the input-family convention
of Theorem 2 slip, and the same reading can be read both as closed and as open, which is
precisely the kind of slip that the registration format of this paper is required to intercept
→capitalisation destination: items (iii) and (iv) of registration rule 2.3 give the discharge
criterion (a patch passing third-party review = discharged), the reviewed patch is merged
into condition (a) of Definition 2.5 and into Definition 2.6, and item (vi) declares that
the meta-fields constrain only analytical eligibility and do not change the mathematical
definition of D.
Original idea: direction one of Lemma 3 registers “the full text of the manual confirma-
tion script”, and one may still claim to “add only a constant depending on the encoding
convention” →falsification mode: the length of the full script grows with the content of
38

the layer segment, directly conflicting with Appendix B.3 and Note 3.1, “the record length
does not grow with the text length”, amounting to a list that has been drawn up while
omitting its largest item →capitalisation destination: direction one instead registers the
replay entry point + input fingerprint + termination criterion of the record (fixed length,
according to Appendix A.1), and the full-text form of the manual script is explicitly
excluded from the convention of this note and transferred to the symbolic-convention fine
chain of Appendix C.4.
Original idea: the top level retains the name “one-sided unboundedness” to carry
through the intuition →falsification mode: since the forward envelope exists and is
computable, “unboundedness” contradicts the first half-formula of Theorem 1, and the
mismatch of name and substance would lead readers to misread “there is no reverse bound”
as “there is no bound in either direction” →capitalisation destination: the label of Theorem
1 and the chapter title of Chapter 4 are changed to “explicit form of one-sidedness”, while
the last sentence of the abstract, “the one-sided bound exists and has been constructed”,
is retained to set the tone.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Kolmogorov, A. N. “Three Approaches to the Quantitative Definition of Information.”
Problems of Information Transmission 1, no. 1 (1965): 1–7.
[2] Vereshchagin, Nikolai K., and Paul M. B. Vitányi. “Kolmogorov’s Structure Functions
and Model Selection.” IEEE Transactions on Information Theory 50, no. 12 (2004):
3265–3290.
[3] Gács, Péter, John Tromp, and Paul M. B. Vitányi. “Algorithmic Statistics.” IEEE
Transactions on Information Theory 47, no. 6 (2001): 2443–2463.
[4] Li, Ming, and Paul M. B. Vitányi. An Introduction to Kolmogorov Complexity and
Its Applications. 4th ed. Cham: Springer, 2019.
[5] Solomonoff, Ray J. “A Formal Theory of Inductive Inference. Part I.” Information
and Control 7, no. 1 (1964): 1–22.
[6] Rissanen, Jorma. “Modeling by Shortest Data Description.” Automatica 14, no. 5
(1978): 465–471.
[7] Gonthier, Georges.
“Formal Proof—The Four-Color Theorem.”
Notices of the
American Mathematical Society 55, no. 11 (2008): 1382–1393.
39

[8] Hales, Thomas, Mark Adams, Gertrud Bauer, et al. “A Formal Proof of the Kepler
Conjecture.” Forum of Mathematics, Pi 5 (2017): e2.
[9] Avigad, Jeremy. “Understanding Proofs.” In The Philosophy of Mathematical Practice,
edited by Paolo Mancosu. Oxford: Oxford University Press, 2008.
[10] Vitányi, Paul M. B., and Ming Li. “Minimum Description Length Induction, Bayesian-
ism, and Kolmogorov Complexity.” IEEE Transactions on Information Theory 46,
no. 2 (2000): 446–464.
[11] Barron, Andrew R., Jorma Rissanen, and Bin Yu. “The Minimum Description Length
Principle in Coding and Modeling.” IEEE Transactions on Information Theory 44,
no. 6 (1998): 2743–2760.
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
40

[21] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 10; The Trust Surface:
How Reproducible Verification Decouples the Scale of Trust from the Scale of Proof”
Zenodo, 2026. https://doi.org/10.5281/zenodo.24574626.
Registration of the external event sources. These two items are not numbered in the
table above: they are the announcement page of the project and the reader’s guide issued
with it, first-hand network material that is retrievable but carries no stable permanent
identifier, and they are therefore registered as event sources rather than as bibliographic
entries. EVT-1 is the public announcement that the Lean formalisation library for the
Riemann hypothesis passed community verification (issuer: the project community; date:
November 2026; retrieval: the announcement page on the project’s home site). EVT-2 is
the guide to the generalised Riemann hypothesis addressed to non-specialists and released
together with that announcement (same issuer and retrieval). Wherever Section 6.1 and
Appendix G touch a reading of that library they refer back to EVT-1 and EVT-2; both
are restatements of public counts, not independent verification by this paper, and may be
rewritten neither as self-verification nor as a constant of any theorem.
Appendix A. Field Templates for Registration Sheets
and Coverage Certificates, with a Worked Example
This appendix corresponds to Sections 2.1, 2.2 and 7 of the main text. It gives the minimal
fillable templates for the four classes of registered objects, together with one filled toy
example, in order to demonstrate the test that “a reading that does not have all four
classes of registered objects attached does not enter the lineage”.
41

A.1 Template for the h-registration sheet
Table 2: Template for the h-registration sheet
Field
Filling requirement
Example
Minimal description of
reader background
One sentence stating the minimal background the
reader must have; no irrefutable terms such as
“expert”
A researcher familiar with the
number-theory direction of the Mathlib
core library
Explicit list of materials
Item-by-item list of the lemma numbers and tool
versions on which the confirmation of this segment
rests
Lemma L-17; kernel version vX.Y;
compiler version vZ
Budget unit and
start/end convention
Person-hours or symbol count, one of the two
chosen and then frozen, with the start and end
points written out
Person-hours; from reading the first line
of the layer to the independent
confirmation of that layer’s conclusion
In-layer confirmation
record
A manual confirmation script or a machine-assisted
confirmation record, one of the two frozen, and it
must be independently replayable; both forms
must give a replay entry point, an input fingerprint
and a termination criterion
Machine-assisted: the confirmation
output of checker vX.Y on the layer
segment plus the single-step execution
record S-L1; replay entry point RS-03/L1
Optional meta-fields
Gap list (gap ID, field in which it lies, description),
patch registry (patch ID, corresponding gap ID,
patch type, budget-drift marker), registration-sheet
status marker (normal / registration-sheet
fuse–patch inflation)
See Appendix K
Filling rules: the sheet is not complete unless all four fields are present; once the budget
unit is chosen it may not be converted mid-way within the same lineage; once the in-layer
confirmation record is frozen, later rounds of the same lineage may not switch to the other
form, and anyone who genuinely needs to switch must re-register and state the reason.
The two forms differ only in the carrier of the record, not in reviewability: the manual
confirmation script records the checking action item by item together with its verdict,
while the machine-assisted record records the checker output and the single-step execution
trace; both must let a third party rerun the same conclusion without knowing the identity
of the chain’s author.
A.2 Template for the coverage certificate
Table 3: Template for the coverage certificate
Field
Filling requirement
Example
Layer proposition-item
identifier and
registration-sheet number
One row per layer; the proposition-item identifier
corresponds one-to-one with the h-registration-sheet
number
L1→T-001/RS-03;
L2→T-002/RS-03
Index of the in-layer
h-confirmation record
One row per layer, pointing to the specific entry in the
fourth field of the h-registration sheet, never to the sheet
as a whole
L1→RS-03/L1 – record
Transition script and kernel
version
Every inter-layer transition carries a replayable script,
and the kernel version is recorded
S12; kernel vX.Y
End-of-chain equivalence check
record
The record of the equivalence check, inside the kernel,
between the chain-end conclusion item and the target
conclusion item
EQ-01: chain-end item ≡
target item, passed under
vX.Y
Optional meta-fields
List of associated gap IDs, copy of the patch registry, fuse
marker of upstream registration sheets, posture marker
See Appendix K
42

Criteria of judgement: coverage holds only when all three conditions hold simultaneously—
the transition scripts are replayable, the records pointed to by the index rows are indepen-
dently replayable, and the end-of-chain equivalence check passes; the judgement does not
rest on the chain author’s own account, nor does it accept irrefutable statements of the
kind “this layer is evidently confirmed by the foregoing materials”.
A.3 Registration table for the verification-cost convention
Table 4: Registration table for the verification-cost convention
Field
Filling requirement
Choice of convention
Symbol count or kernel run steps, one of the two chosen and then frozen
Declaration of conversion
State explicitly that “no conversion between the two conventions is claimed”
Scope of application
Note which readings this convention applies to
A.4 Registration table for lineage readings
Table 5: Registration table for lineage readings
Round ID
Number of certified chain layers
Certificate ID
h-registration-sheet ID
Remark
R-01
R-02
Filling rules: a reading does not enter the lineage if any of the four columns is missing; the
remark column carries a status label under registration rule 5.3.1, taking exactly one of
[valid] / [lineage frozen–patch inflation] / [lineage frozen–posture veto] / [unclosed upper
bound], and when [unclosed upper bound] is taken the missing item must be written out
(missing equivalence check, missing in-layer record index, record not replayable); only
[valid] data points take part in the shape analysis of the lineage curve.
A.5 A filled toy example
Take a small three-layer fragment and demonstrate the closed filling of the four classes of
registered objects.
Table 6: Filled toy example of the four classes of registered objects
Registered object
Content filled in
h-registration sheet
Reader background: a researcher familiar with elementary number theory and the basic tactics of
Lean; materials: lemmas L-01, L-02, kernel vX.Y; budget: person-hours, from the first line of the
layer to the independent confirmation of the conclusion; in-layer confirmation record:
machine-assisted, checker vX.Y confirmation output plus single-step execution records S-L1, S-L2,
S-L3, replay entry points RS-01/L1, RS-01/L2, RS-01/L3
Coverage certificate
L1→T-101/RS-01, script S-101, kernel vX.Y, record index RS-01/L1; L2→T-102/RS-01, script
S-102, record index RS-01/L2; L3→T-103/RS-01, script S-103, record index RS-01/L3; EQ-01:
chain-end item ≡target item, passed
Verification-cost
convention
Kernel run steps, frozen, no conversion to person-hours claimed
Lineage reading
R-01, 3 layers, certificate C-01, registration sheet RS-01, remark: [valid]
Demonstration of the judgement: if the coverage certificate lacks EQ-01, the reading is
labelled [unclosed upper bound] and does not enter the lineage; if the coverage certificate
43

lacks an index row, or the record it points to is not replayable, the reading is likewise
labelled [unclosed upper bound] and does not enter the lineage; if the h-registration sheet
lacks the start/end convention of the budget, then that layer is not counted among the
layers that have fallen within h.
Statement 7.5 (Decision rule for registration closure). A chain counts towards a lineage
reading if and only if the transition scripts of its coverage certificate are replayable, the
end-of-chain equivalence check passes, and the in-layer confirmation record of every layer
can be independently replayed by a third party; if any one of the three is missing, the layer
count of that chain may be recorded but must not enter any reading statistics. [Proved]
What is preserved: closure is not a judgement about the truth value of the layer
propositions but a judgement that “the confirmation action can be rerun by someone else”;
truth value is still borne on the kernel side.
Commonly misread as: the in-layer confirmation record certifies that the layer proposi-
tion is true; it certifies only that the confirmation steps were executed completely within
budget, and the two are not interchangeable.
Appendix B. Frozen Encoding Conventions and the
Explicit Constant of Lemma 3
This corresponds to Section 3 of the main text and to Lemma 3. This appendix expands
“prefix-free encoding, fixed radix, tagged field embedding” into conventions that can be
accounted for, and gives a list of what the constant term depends on and what it does not
depend on. This appendix does not give the numerical value of the constant; it gives only
the dependency structure.
B.1 Formalisation of the Encoding Conventions
Table 7: Encoding conventions
Encoded object
Encoding method
Convention points
Target text π
Symbol string over a fixed instruction
set
The instruction-set size is denoted q and is frozen
throughout
Layer index
Written in a fixed radix
The radix is denoted b and is frozen throughout
Transition script
Symbol string over a fixed instruction
set
Same instruction set as the target text
Registration sheet
Tagged field embedding
The tag-set size is denoted t
In-layer confirmation
record
Tagged field embedding (replay entry
+ input fingerprint + execution
record)
Shares the tag set with the registration sheet; the
execution record is encoded in the same instruction set
and the same radix
Coverage certificate
Tagged field embedding
Shares the tag set with the registration sheet
44

B.2 List of Dependencies of the Constant Term
Table 8: Dependencies of the constant term
Dependency
Explanation
Instruction-set size q
The upper bound on the encoding length of each instruction depends on q; each entry of
the execution record in an in-layer confirmation record is likewise counted in terms of q
Radix width b
The encoding length of the layer index depends on b; the position labels in the
execution record are likewise counted in terms of b
Tag-set size t
The tag overhead of the registration sheet and certificate fields depends on t; the three
tags of the in-layer confirmation record—replay entry, input fingerprint, and
termination criterion—also depend on t
Kernel version identifier length
The upper bound on the length of the kernel version field in the certificate
Field-separator overhead
The fixed separator overhead of the tagged embedding
Upper bound on the script
length of the in-layer
confirmation record
Depends only on q, b, t, and the fixed number of entries of the checker for that layer;
the checker has a fixed size, so the upper bound is independent of the length of the
layer segment
B.3 List of Non-Dependencies of the Constant Term
Table 9: Non-dependencies of the constant term
Non-dependency
Explanation
Target text length
The constant does not grow with the length of π
Number of layers
The constant does not grow with the number of layers of the chain
Budget parameter h
The constant does not vary with the value of h
Verification cost M
The constant is independent of the choice of convention for M
Number of in-layer confirmation
records
The number equals the number of layers, but the upper bound on the length of the
record itself does not grow with the length of π, the number of layers, h, or M
Boundary remark: the last item of B.3 holds under the premise that “confirmation” is
defined as a single application of a fixed-size checker, rather than as an independent
re-derivation of the mathematical content of that layer. If in-layer confirmation were
defined as independent re-derivation, the record length would grow with the length of the
layer segment, and B.3 would fail. The main text fixes the use of the term to the former
meaning; the boundary is stated here so that the list of constant-term dependencies is not
read as covering a range it does not cover.
B.4 Length Accounting for the Encodings in the Two Directions
Table 10: Encoding length accounting in the two directions
Direction
Construction
Length control
Chain →description
Encode the certified chain as a description: record each
layer index, in-layer confirmation record index, inter-layer
transition script, and certificate field
Length ≤number of layers × (index
encoding + in-layer record index
overhead + script length) + certificate
field overhead + constant
Description →chain
Construct a chain from a sufficient description of length at
most k: each layer is an expansion of a segment of the
description, transitions are given by machine steps
recomputed from the description, and the expansion is
accompanied by a replayable script; the in-layer
confirmation record is given directly by the expansion
sequence of that layer in the description
Number of layers ≤description length
+ constant; in-layer confirmation
record length ≤description length +
constant; certificate fields consist of
the registration sheet and the kernel
equivalence check
45

Statement 7.6 (Dependency structure of the constant term of Lemma 3). Under the
above encoding conventions, the encoding-length constants in the two directions depend
only on q, b, t, the kernel version identifier length, and the field-separator overhead, and
do not depend on the target text length, the number of layers, h, or M; hence the phrase
“plus a constant depending only on the encoding conventions” in Lemma 3 holds, and this
constant carries no numerical claim. [Proved]
Preserved meaning: the length difference between the two interderivable sides is a
bookkeeping quantity independent of text scale. / Liable to be misread as: the constant
can be estimated to a specific numerical value and used to compare different lineages; it is
not a comparable quantity, only an existence bookkeeping.
Appendix C. Complete Parametrisation of
Constructions One and Two, with Growth-Order
Accounting
This appendix corresponds to Sections 4.1, 4.2 and 4.3 of the main text.
It writes
the parametrisation details of the two constructions in a form that can be replayed
independently, and marks the premise on which each step depends.
C.1 Construction One: Definitional Compression
Table 11: Construction One: definitional compression
Parameter / Step
Content
Premise depended on
Defining symbol F
Define the body length as a generator program of logarithmic order;
after unfolding it produces an object of size k
none
Proof body
Uses only the symbolic properties of F; a proof of constant length; the
conclusion concerns the unfolded object
none
Machine-side
accounting
Under call-by-need semantics, the symbolic processing volume is
proportional to the definition-body length plus the unfolding depth, with
upper bound C · log k, where C depends only on the kernel semantics
and the encoding convention
call-by-need kernel
semantics
Reader-side accounting
(Construction One,
original cut)
Confirming each layer requires first knowing what F unfolds to: layers
under the definition-level cut use the compressed symbol, and their
manual confirmation script must read out the unfolded content item by
item, exceeding the budget h; the machine-assisted record presupposes
that the proposition of that layer has already been decided, and that
decision is precisely the open item
h - registration sheet
attached, and the
in-layer confirmation
record must be
replayable within h
Reader-side judgement
(original cut)
For the chain given by the definition-level cut, the in-layer confirmation
record of every layer is not replayable within h; hence under this cut no
layer closes, and the chain does not constitute a closed reading
Statement A-1
Growth-order
comparison
For any computable f, its upper envelope may be taken monotone
non-decreasing; for k sufficiently large, k > f(C log k)
f computable
46

C.2 Construction Two: Large Certificate with Verification Checker
Table 12: Construction Two: large certificate with verification checker
Parameter / Step
Content
Premise depended on
Checker C
The specification and the correctness proof have fixed length
none
Certificate c
Of size N, such that C returns accept on c
none
Machine-side
accounting
Verification must run C on c; the cost grows linearly with N
none
Reader side
(trusted-record model)
Confirm that the specification and correctness proof of C have fixed
length; confirm that the execution record is an h-verifiable segment,
with registration sheet and coverage certificate attached; the
compression chain needs only a constant number of layers c0; the
in-layer confirmation record is the confirmation output of the
fixed-length checker plus a single-step execution-record check, whose
length does not grow with N, so every layer closes
trusted-record model
Reader side
(independent-replay
model)
The reader must replay the execution of C on c themselves, with cost
growing with N; the in-layer confirmation record contains the full
replay script, whose length grows with N; the number of layers is still
c0 but the per-layer record and replay overhead grow with N, so the
joint reading “few layers and low cost” no longer holds
independent-replay
model
C.3 Parallel Accounting of the Two Constructions
Table 13: Parallel accounting of the two constructions
Construction
Verification cost
Understanding debt (closed-reading basis)
Mechanism
Key premise
Definitional
compression
Grows
logarithmically
with k, upper
bound C · log k
Under the definition-level cut there is no closed
chain (see C.4); under the symbolic-basis fine
chain (the construction of Lemma 4.1),
D(πF , h) ≤E(πF )/h + 1, and by the
lower-bound argument of Construction One the
number of layers is at least of order Et/h; the
reading is finite and measurable
Unfolding is
borne by the
machine; the
reader must
unfold it
themselves
call-by-need
kernel semantics;
basis
registration item
2.1
Checker plus
large certificate
Grows linearly
with N, at least N
Constant c0, and it is a closed reading
The reader
only confirms
the checker
and the
execution
record
trusted-record
model
Footnote: the values listed in the “understanding debt” column of the table are all values
of closed readings; open upper-bound readings must not be listed together with the values
in this column, nor participate in the same mean or extremum statistics. The two values
in the Construction One row belong to two different cuts; by the basis discipline of the
main text they may not be mixed, nor averaged in parallel.
C.4 Premise Marking and Basis Boundaries
The validity of Construction One depends on “call-by-need kernel semantics”; the validity
of the first half of Construction Two depends on the “trusted-record model”, while the
second half, under the “independent-replay model”, degenerates in the cost dimension to a
type of Construction One. The divide between the two constructions is itself part of the
registration format of Section 5 of the main text; the appendix adds no new premises.
47

Basis boundaries that must be marked explicitly: Construction One, under the basis
of “counting only closed readings”, must be stated by cut. Under the definition-level
cut, for any candidate chain covering πF, the in-layer confirmation record of every layer
must replay the unfolding of the compressed content within h, hence is not replayable;
under this cut no closed chain exists, and the reading is registered under this cut as
“not closable”. Under the symbolic-basis fine chain (the construction of Lemma 4.1: full
unfolding cut into blocks of at most h symbols, with a line-by-line reading script), the
same text yields the closed upper bound D(πF, h) ≤E(πF)/h + 1, which pinches together
with the layer-count lower bound given by Construction One at the same order. If instead
one adopts the basis of “allowing open items to constitute an upper-bound reading”, the
original cut yields an upper-bound reading that grows unboundedly with k, of the same
type as the upper-bound readings of Appendix G. All three registration forms hold, but
each belongs to its own cut and basis and may not be mixed; mixing would quietly read
“not closable” as “a large number has been measured”, or quietly attribute the closed
reading of the fine chain to the original cut—precisely the slippage that the registration
format is meant to stop.
Statement 7.7. Statement C-1 (Judgement of Construction One under the
closed basis) [proved]. “Not closable” is a property of the cut, not of the text: under
the chain given by the definition-level cut, Construction One has no layer that can close
within h, and the reading under this cut is registered as “not closable”; under the symbolic-
basis fine chain, D(πF, h) of the same text is finite and measurable, with upper bound
E(πF)/h+1 and lower bound of order Et/h; the two do not contradict each other, because
they state readings under two different cuts.
What is preserved: the failure mode of the verifiability budget under the definition-level
cut is “cannot be measured”, while under the fine-chain basis it is “can be measured and is
pinched”; the two readings are each legitimate, each carrying its own cut label. / Easily
misread as: Construction One proves that the understanding debt is at least k; under the
fine-chain basis what it proves is that the reading is pinched from both sides, with the
lower-bound argument giving at least Et/h layers, and “not closable” is not a universal
property of the text.
Statement 7.8. Statement C-2 (Reading of Construction Two under the trusted-
record model) [proved, premise: trusted-record model]. Under this model all
constant layers c0 of the compression chain close, so the understanding debt is measurable
and equals c0; the verification cost grows linearly with N; the two quantities can be
observed side by side within the same registration without constraining each other.
What is preserved: low cost and few layers can occur simultaneously, provided the
execution record is treated as one verifiable segment. / Easily misread as: this model
proves that compression is universally feasible; it only shows that within this model the
reading is measurable, and the replay cost outside the model is accounted separately.
Appendix D. Quantifier Clarification of “Computable
Function” and “Upper Envelope” in Theorem 1
This appendix corresponds to Section 4.3. It clarifies the quantifier scope of “for any
computable function f” in Theorem 1, so that the statement is not read as stronger than
it actually is.
48

D.1 Construction of the Upper Envelope and Preservation of
Computability
Table 14: Construction of the upper envelope and preservation of computability
Step
Content
Envelope definition
For computable f, define f ∗(n) = maxm≤n f(m).
Computability
f∗is obtained from the computability of f by finite maximisation, and remains computable.
Monotonicity
f∗is monotonically non-decreasing.
Relation to f
f∗(n) ≥f(n) holds for all n.
D.2 Monotonisation
The phrase “taking its upper envelope allows us to assume f is monotonically non-
decreasing” in the proof means replacing f by f ∗. Since f ∗(n) ≥f(n), if the understanding
debt exceeds f ∗(C log k), it necessarily exceeds f(C log k); hence replacing f by the
envelope does not weaken the conclusion.
D.3 Discussion of Degenerate Cases
Table 15: Degenerate cases
Case
Conclusion
f is constant
The construction still yields readings that cannot be closed, or an unbounded upper bound;
the conclusion holds.
f grows slower than log
k > f(C log k) still holds for sufficiently large k; the conclusion holds.
f is not computable
Theorem 1 does not concern this case; the quantifier scope of Theorem 1 is computable
functions.
f grows extremely fast
The conclusion still holds, only the required k is larger.
D.4 Statement of the Quantifier Scope
The phrase “for any computable function” in Theorem 1 means: for each computable f,
there exists a proof π such that the verification cost is bounded while the understanding
debt exceeds the value of f at the verification cost. This statement does not concern
the distributional level, and does not claim that the two quantities are statistically
uncorrelated; statistical uncorrelation requires a distributional-level argument and lies
outside the quantifier scope of Theorem 1.
Statement 7.9 (Quantifier scope). The quantification of Theorem 1 covers only com-
putable f, and the form of the conclusion is a per-f existence statement; it does not
constitute a distributional-level statement of correlation or uncorrelation. [Proved]
What is preserved: the strength of the conclusion stops at “no computable uniform
constraint exists”. / What is easily misread: that the two quantities necessarily diverge
in actual measurement; the measured samples belong to the unclosed upper bound of
Appendix G and cannot in turn serve as evidence for the theorem.
49

Appendix E. Step-by-Step Formalisation of the
Reduction in Theorem 2
This corresponds to Section 4.4 of the main text. This appendix expands “constructing
a uniform approximation of the structure function from the reliability of P” into a
step-by-step checkable reduction.
E.1 Formal definition of the decision procedure P
Table 16: Formal definition of the decision procedure P
Item
Definition
Input
A family of chains with coverage certificates, each chain containing the records pointed to by the
indices of its in-layer confirmation records
Reference
constraint
Apart from reading the input chains, their certificates, and their in-layer confirmation records, no
independent lower-bound evidence is introduced
Output
“yes” or “no”
Reliability
condition
Output “yes” only when the difference between the minimum number of layers of the input family
and the true understanding debt does not exceed a given constant
E.2 The unfolding map from sufficient descriptions to certified
chain families
Table 17: The unfolding map from sufficient descriptions to certified chain families
Step
Content
Basis
Input
Target text π and integer k
—
Candidate
description family
All sufficient descriptions of length not exceeding k
Definition of the structure
function
Unfolding
Each sufficient description is unfolded, according to the encoding
convention of Appendix B, into a certified chain with number of layers
≤description length + constant
Lemma 3, reverse
direction
Certificate
composition
The verification script is recomputation according to the description;
the certificate fields are the registration sheet and the kernel equivalence
check; the in-layer confirmation record indices are given layer by layer
according to the template of Appendix A, pointing to the records
determined by the unfolding sequence
Template of Appendix A
E.3 Derivation when P outputs “yes”
Table 18: Derivation when P outputs “yes”
Step
Content
Assumption
P outputs “yes”
By reliability
The difference between the minimum number of layers and the true understanding debt is
bounded
By Lemma 3, forward
direction
The difference between the value of the structure function and the minimum number of
layers depends only on the encoding constant
Conclusion
An error-bounded approximation value of hx at k is obtained
50

E.4 Derivation when P outputs “no”
Table 19: Derivation when P outputs “no”
Step
Content
Assumption
P outputs “no”
Meaning
No error-bounded approximation exists (within the range covered by the input family)
Conclusion
This likewise constitutes a binary approximation decision
E.5 Reduction conclusion and use of the reference constraint
Regardless of the internals of P, its output, after adjustment by the encoding constant,
yields a uniform approximation algorithm for hx(k); this algorithm reads only the chain
family mechanically generated by x and k, and satisfies the form excluded by Lemma 2.
The reference constraint plays two roles in the reduction: first, it ensures that P cannot
bypass the limitations of the chain family itself by invoking lower-bound certificates; second,
it ensures that P cannot bypass the same limitations by invoking in-layer confirmation
records—in-layer records are not external evidence, they are part of the chain family and
must be input together with the chains, so invoking them neither violates the reference
constraint nor constitutes additional information.
Statement 7.10 (Reduction conclusion). Any decision procedure that satisfies the
reliability condition of E.1 and reads only the chain family and its in-layer confirmation
records has an output that, after adjustment by the encoding constant, constitutes a
uniform approximation of the structure function, contradicting Lemma 2; hence such a
procedure does not exist. [Proved, under the premises of Lemma 2 and Statement A-1]
What the statement preserves: what is forbidden is “declaring the approximation
optimal on the basis of upper-bound chain families alone”, not all lower bounds. / A
common misreading: lower bounds can never be computed; lower bounds may come from
independent lower-bound certificates outside the framework (Appendix F.3).
Appendix F. Operating Manual for the Pre-Registered
Falsification Conditions
This corresponds to Section 5 of the main text. This appendix expands the pre-registered
falsification conditions into a registration and adjudication procedure executable by a
third party.
F.1 Template of the compression round table
Table 20: Template of the compression round table
Round
number
Date
Compression
draft identifier
Number of layers of
attached certificate
chain
Status of in-layer
confirmation
record
Certificate
number
h - registration
sheet number
R-01
R-02
51

Filling rule: the status of the in-layer confirmation record takes one of the three values
“all replayable”, “partially non-replayable”, “record missing”; when the latter two are taken,
the round does not constitute a closed round, and its lineage point is marked [unclosed
upper bound] according to registration rule 5.3.1.
F.2 Registration rule for the stagnation parameter r
Table 21: Registration rule for the stagnation parameter r
Item
Rule
Time of specification
Specified in advance before lineage registration begins
Specifying party
Registered by a party other than the lineage writer, or frozen after registration by the lineage
writer
Change requirement
A change of r requires re-registration with stated reasons; readings before the change are
adjudicated under the old r
Definition of
stagnation
Within r consecutive rounds, the minimum number of layers of chains that have an attached
certificate and a replayable in-layer confirmation record remains unchanged
Unclosed rounds
Not counted into the r consecutive rounds; the consecutive count is interrupted at that round
and restarts from the next round, taking “interrupt and recount” rather than “skip and continue
counting”, so as to avoid selecting a favourable subsequence within a window containing unclosed
rounds
Statement 7.11 (Stagnation adjudication rule). Stagnation holds only within a window
of r consecutive closed rounds; when the window contains an unclosed round, the window
yields no stagnation adjudication, and the adjudication result is “no adjudication this
round” rather than “not stagnated”. [Proved, as an in-format contract]
Meaning of the preservation: the triggering of the falsification condition is confined to
reviewable samples; better no adjudication than a mistaken adjudication. / Liable to be
misread as: unclosed rounds may be skipped and accumulated towards r; skipping dilutes
non-reviewable rounds into the evidence chain.
F.3 Format of the independent lower-bound certificate
Table 22: Format of the independent lower-bound certificate
Field
Requirement
Issuing party
Not an author of this paper
Content
Argument excluding the number of layers
Script
Replayable script attached
Reviewability
A third party can independently replay and confirm the exclusion conclusion
F.4 Execution procedure of the falsification adjudication
Table 23: Execution procedure of the falsification adjudication
Step
Content
1
Read the round table, use only closed readings, and confirm that the minimum number of layers remains
unchanged over r consecutive closed rounds
2
Search for whether an independent lower-bound certificate conforming to the F.3 format exists
3
If the above stagnation occurs and no independent lower-bound certificate conforming to the format exists,
adjudicate that the empirical expectation “the compression lineage will approach the shortest chain” fails
under this registration format
4
Register the adjudication result in the remarks column of the lineage reading table, noting the round numbers
of the window start and end
52

F.5 Declaration within the framework
This manual is a registration rule within the framework: the adjudicator is moved away
from the lineage writer and transferred to a third party with an attached certificate, but
it remains part of the framework of this paper and is not a scoring environment outside
the framework.
Appendix G. Reading Register and Open-Item List for
the Riemann Hypothesis Event
This appendix corresponds to Section 6 of the main text. It registers the first observation
as a reviewable table and lists the open items one by one.
G.1 Event Fact Registration
Table 24: Event fact registration
Item
Content
Source
Number of lines
Approximately 17.37 million lines
Community
announcement
Number of files
More than 170 thousand
Community
announcement
Dependency library
Mathlib only
Community
announcement
Verification
standard
Statement comparison, independent compilation, kernel replay, axiom
scan
Community
announcement
Verification time
Completed within one day
Community
announcement
Note on source registration: the source of every item above is uniformly registered as
“community announcement”. These are external public counts, not obtained by machine
verification in this paper; they therefore must not be rewritten as self-verification, nor
used as theorem constants.
G.2 Derived-Quantity Registration
Table 25: Derived-quantity registration
Item
Content
Basis
Page conversion
Approximately more than 400 thousand pages
40 lines per page; the conversion basis is
declared as a registration parameter
Sensitivity
Under the alternative conversion of 30–60 lines per page,
the order of magnitude of the page count is unchanged
Sensitivity note on the registration
parameter
53

G.3 Open-Item List
Table 26: Open-item list
Open item
Description
Treatment
Layers cited but not reproved in
the reader’s guide
Their h budget must be added at the
place of citation
Such layers are not counted among the
layers already falling within h
Layers not expanded at the place of
citation
The upper-bound reading must be raised
accordingly or marked as open
Mark [open upper bound]
Layers whose in-layer confirmation
records are missing or not
replayable
Such a layer has no independent replay
entry; its confirmation is merely the
spectrum-writer’s self-report
Such layers are not counted among the
layers already falling within h; the
upper-bound reading is marked [open
upper bound]
The gap between the page-count
order of magnitude and the number
of layers with an attached
certificate chain
The page-count order of magnitude is not
the number of layers with an attached
certificate chain, but an upper bound
carrying open items
The reading is registered as [open upper
bound]
G.4 Upper-Bound Reading Registration
Table 27: Upper-bound reading registration
Item
Content
Reading
D does not exceed the page-count order of magnitude
Value of h
A coarse-grained h that takes the page as the layer and the person-hour as the budget
Status
[open upper bound]
Status of in-layer confirmation
records
Open: when the page is taken as the layer, no layer-by-layer confirmation records
exist, and the verifiability differences among pages cannot be made explicit at the
record level
First roughness
h is extremely coarse; the verifiability differs enormously from page to page, and the
upper bound is extremely loose
Second roughness
Open items exist, and the chain is longer than the page count
Statement 7.12 (Reading of the first observation). This event yields the first point of
an open upper-bound reading; its numerical value comes from external public counts
and does not constitute an empirical test of any theorem; it is evidence, not a theorem.
[Measured]
Meaning preserved: an upper bound exists and is very high, and its high value has
three identifiable roughnesses. / Liable to be misread as: the compression space is already
close to its lower limit, or the compression space is still enormous; a single round of
observation cannot support either direction.
G.5 Qualifying Statement
This event provides only one instance of constructing a real-world counterpart; it does not
constitute an empirical test of the theorem. The theorem is a constructive mathematical
proposition, and its truth value does not depend on this event. What this event provides
is the first point of an upper-bound curve, not the curve itself; with only one round, all
that can be said is that an upper bound exists and is very high, while what cannot be
said includes “the compression space is already very small” or “the compression space is
still very large”. Moreover, this upper-bound reading is open in the dimension of in-layer
confirmation records: when the page is taken as the layer, no layer-by-layer records exist,
54

and the verifiability differences are described only in prose and have not entered any
replayable channel.
Appendix H. Item-by-Item Correspondence with the
Kolmogorov Structure Function Literature, and
Boundary Notes
Corresponds to Section 3 of the main text and Lemmas 1–3. This appendix lists existing
results item by item, so as to prevent this paper from being misread as making new
numerical claims about the structure function.
H.1 Literature correspondence of Lemma 1 and Lemma 2
Table 28: Literature correspondence of Lemma 1 and Lemma 2
Lemma
Statement of this paper
Literature source
Manner of use in this paper
Lemma 1
(incomputability)
There is no algorithm that takes x
and k as input and outputs the
exact value of hx(k)
References [1][4] of
the main text
Used only as a lemma, to
establish that no computable
algorithm yields the exact
value of D
Lemma 2 (non-existence of
a uniform approximation)
There is no algorithm that
approximates hx(k) for all x within
a given error
References [2][3][4] of
the main text
Used only as a lemma, to rule
out “roughly knowing how long
the shortest chain is”
H.2 Correspondence between the instantiation and the original
definition
Table 29: Correspondence between the instantiation and the original structure-function object
Object of this paper
Original
structure-function
object
Correspondence
D(π, h)
hx(k)
Under the encoding convention of Appendix B, D equals the
structure-function value of h at e(π) plus an encoding constant
(Lemma 3)
Certificated
compression chain
Sufficient description
The chain is encoded as a description, and the description is unfolded
into the chain (Appendix B.4)
h-verifiable layer
Description budget k
h is a registration parameter and k is a description-length budget; the
two correspond in the instantiation
H.3 Structure-function properties not used in this paper
Table 30: Structure-function properties not used in this paper
Property not used
Explanation
Numerical equality
Lemma 3 gives only “up to an additive constant”, not numerical equality
Comparison of constant terms
Any comparison that depends on the constant term cannot be derived from
Lemma 3
Concrete form of the uniform error
bound
This paper uses only the qualitative conclusion “non-existence of a uniform
approximation”
55

H.4 Declaration that the two lemmas are not used interchangeably
One-sided unboundedness of the lower bound uses only Lemma 1 (incomputability);
the prohibition on claiming “roughly knowing how long the shortest chain is” uses only
Lemma 2 (non-existence of a uniform approximation). The two lemmas are not used
interchangeably in this paper, and the separate listing in H.1 is the side-by-side basis for
this declaration.
Statement 7.13 (Boundary with the literature). The in-layer confirmation record belongs
to the construction of the registration format and is not a numerical claim about the
structure function; what it changes is the bookkeeping of “whether a given layer can be
confirmed by a third party through replay”, not the value of the structure function, and
therefore it does not conflict with the incomputability and non-existence-of-a-uniform-
approximation results in the literature. [Proved]
What is preserved: the thickening of the registration format occurs on the evidence
side, not on the side of the measured quantity. / What it is easily misread as: this
paper weakens the negative results of the literature by imposing stronger registration
requirements; the results of the literature hold for arbitrary algorithms and are independent
of the registration format.
Appendix I. Glossary and Table of Symbols
This appendix corresponds to the whole text. It unifies terminology so that third-party
review can check items side by side.
56

I.1 Table of Symbols
Table 31: Table of symbols
Symbol
Meaning
First appearance
π
Proof text
2.2
σ
Instance variable of a proof text (the candidate variable in
Emax(m) = max{E(σ) : M(σ) ≤m})
4.3
h
Single-step verifiability budget, a registration parameter
2.1
D(π, h)
Understanding debt: the minimum number of layers of a chain that carries a
certificate and whose in-layer confirmation records are replayable
2.2
M(π)
Verification cost
2.3
hx(k)
Value of the structure function
3
e
Prefix-free encoding
3
k
Description budget / construction parameter
3, 4.1
r
Stagnation parameter: r consecutive rounds
5
c0
Constant number of layers of a chain under the trust-record model
4.2
N
Size of a large certificate
4.2
C
In Construction 1, a constant depending only on kernel semantics and encoding
conventions
4.1
P
Patch-inflation threshold: if the number of registered patches for the same gap
exceeds this value, the registration sheet is tripped; a registration parameter frozen in
advance (in this draft P = 3, a placeholder)
2.1
C0
Sum of the two directional encoding constants of Lemma 3, depending only on the
frozen encoding convention
4.4
ε
Slack error of lineage calibration, required to satisfy ε < C0
4.4
f0
Forward envelope function given by Lemma 4.1
4.3
Emax
Envelope of the fully expanded symbol count, max{E(σ) : M(σ) ≤m}
4.3
E→
Envelope under the arrow family
4.2
Et
Expansion size of xt in Construction 1
4.1
Dmax
max{D(σ, h) : M(σ) ≤m}
4.2
q
Size of the frozen instruction set
3.2
b
Radix width of the layer index
3.2
t
Size of the label set
3.2
v
Length of the kernel version identifier
3.2
57

I.2 Glossary
Table 32: Glossary
Term
One-sentence definition
First
appearance
Registered object?
h-verifiable
A segment that a reader with the relevant background can
independently confirm within budget h
2.1
Yes (with
registration sheet)
Registration sheet
A four-field credential stating the reader background, explicit
materials, budget convention, and in-layer confirmation record
2.1
Yes
In-layer
confirmation record
A manual confirmation script or a machine-assisted
confirmation record, one of the two frozen; it must be
independently replayable, and serves to turn in-layer
confirmation from self-report into a rerunnable record
2.1
Yes (fourth field
of the registration
sheet)
Gap list
An item-by-item record of localised gaps within a registration
sheet (gap ID, field in which it lies, description)
2.1
Yes (optional
field)
Patch registry
An item-by-item record of patches that fill gaps (patch type,
corresponding gap ID, budget-drift marker)
2.1
Yes (optional
field)
Registration-sheet
trip
A status marker of a registration sheet once the number of
patches for the same gap exceeds the threshold; its reading
may not be used as a closed reading
2.1
Yes (status
marker)
Stance veto
Forced downgrade of a reading when a strong claim coexists
with an unsettled gap or a trip marker
2.2
Yes (registration
rule)
Compression chain
A finite sequence alternating layers and transitions, each layer
h-verifiable and each transition a machine verification step
2.2
Yes (with
coverage
certificate)
Coverage certificate
Layer identifiers and registration-sheet numbers, in-layer record
indices, replayable transition scripts and kernel version, and
the equivalence check record at the end of the chain
2.2
Yes
Understanding debt
The minimum number of layers of a chain that covers π,
carries a coverage certificate, and whose in-layer confirmation
records are replayable
2.2
Yes (reading)
Candidate chain
A chain without a certificate or whose in-layer records are not
replayable; not counted in D
2.2
No
Verification cost
The cost of machine-verifying π, with one of two conventions
frozen
2.3
Yes (convention
registration)
Lineage
A sequence of closed upper-bound readings
5
Yes (reading
registration)
Lineage-frozen
reading
A lineage point that retains all credential numbers and can be
reviewed but may not participate in curve analysis
5.3
Yes (status label)
Unclosed upper
bound
An upper-bound reading with an open item; not the number of
layers of a chain with a certificate
6
Yes (annotation)
Independent
lower-bound
certificate
A layer-count exclusion argument given by an author other
than the present one, with a replayable script
5
Yes (format
registration)
I.3 Provenance of Terms
Table 33: Provenance of terms
Category
Terms
Original to this
paper
understanding debt, coverage certificate, in-layer confirmation record, unclosed upper bound,
lineage reading, gap list, patch registry, registration-sheet trip, stance veto, lineage-frozen reading,
convention registration item, reading status label, gap settlement, patch dependency
Borrowed
structure function, sufficient description, incomputability, non-existence of a uniform approximation
58

Appendix J. List of What This Paper Does Not Claim
This corresponds to Sections 4.3, 4.5, 5, 6, and 7 of the main text. This appendix
collects the “does not claim” statements scattered throughout the main text, in order to
prevent three common misreadings: reading Theorem 1 as a statistical conclusion, reading
Theorem 2 as “the lower bound can never be computed”, and reading Section 6 as an
audit of a specific library.
J.1 List of negative boundaries
Table 34: List of negative boundaries
Number
Does not claim
Corresponding main
text
J-1
Does not claim that verification cost and understanding debt are statistically
uncorrelated
4.3
J-2
Does not claim that failures in the two directions can compensate for each other
4.5
J-3
Does not claim that the events of Section 6 constitute an empirical test of the
theorem
6
J-4
Does not claim to independently audit the correctness of any specific formalisation
library or to judge its mathematical content
7
J-5
Does not claim that the lineage of this paper can be used to assert “already near
optimal”
5, 7
J-6
Does not claim that h takes some universal constant
2.1, 7
J-7
Does not claim that Lemma 3 conveys any numerical conclusion
3, Appendix B
J-8
Does not claim that the existence of in-layer confirmation records improves the
truth reliability of any layer; it only changes the replayability of the confirmation
action
2.1, Appendix A
J-9
Does not claim that a registration sheet fuse or posture veto means the
corresponding textual proposition is false; the two only constrain the analytical
eligibility of the registration credential
2.1, 2.2, 5.3
J-10
Does not claim that meta-registration fields change the mathematical definition of
D(π, h) or M(π); meta-fields belong to the level of registration format
Appendix K
J.2 Clarification of three misreadings
Table 35: Clarification of three misreadings
Misreading
Correct reading
Basis
Theorem 1 states that the two
quantities are statistically
uncorrelated
Theorem 1 only states that the two directions cannot constrain each
other by computable functions; it does not involve distributions
J-1, D.4
Theorem 2 states that the lower
bound can never be computed
Theorem 2 only states that one cannot reliably announce
near-optimality on the strength of the upper-bound chain family
alone; lower bounds may come from independent lower-bound
certificates outside the framework
4.4, F.3
Section 6 is an audit of the
Riemann hypothesis formalisation
library
Section 6 only treats that event as one source of an open
upper-bound reading
J-3, J-4, G.5
Statement 7.14 (The force of negative boundaries). None of the items in the above
list is guaranteed by the theorems of this paper; the theorems of this paper are valid
only within the registration format and only for reviewable statements. [Proved, as an
in-format statement]
Preserved meaning: the scope of the conclusions of this paper is delimited by the
registration format, and claims outside the format have no guarantee. / Liable to be
59

misread as: the list is a rhetorical disclaimer; it is at the same time a constraint on the
scope of application when downstream work cites this paper.
J.3 Boundary declaration
The above list is a component of the methodological self-awareness of this paper: the con-
clusions of this paper are limited to statements that are reviewable within the registration
format; for any assertion going beyond that format, this paper does not claim it, nor does
it guarantee it by the theorems of this paper. It should also be pointed out that, after the
in-layer confirmation records thicken the evidence side, readings become smaller rather
than larger: a chain formerly counted as closed may exit the statistics because its record
is not replayable. This directional consequence should be preserved in any downstream
citation: tightening registration only compresses the measurable set, never expands it.
Appendix K. Specification of the Meta-Registration
Fields
This appendix collects the mandatory and optional meta-fields of the three classes of
registered objects, namely the registration sheet, the coverage certificate and the lineage
reading, aligned with the whole registration–review–circuit-breaker closed loop of this
paper. All conventions in this appendix belong to the level of registration format: they
do not alter the mathematical definitions of D(π, h) and M(π), and do not modify the
conditions, proofs or conclusions of the two theorems in Chapter 4.
K.1 Fields of the h-registration unit
Mandatory (Definition 2.2):
• minimum description of the reader background
• explicit material list
• budget measurement unit and start/end conventions
• in-layer confirmation record (frozen choice of one of: human script record, machine-
assisted record)
Optional meta-fields:
• gap list: [gap ID, location, description]
• patch registry: [patch ID, corresponding gap ID, patch type, budget-drift flag]
• registration sheet status flag: normal / registration-sheet circuit-breaker–patch
inflation
60

K.2 Meta-fields of the coverage certificate
Mandatory (the four mandatory items of Definition 2.4):
• the proposition identifier of each layer and the number of the registration sheet to
which it belongs
• the machine verification script and kernel version of each transition
• the equivalence check record at the end of the chain
• the index of the in-layer h-confirmation records
Optional meta-fields:
• list of associated gap IDs
• copy of the patch registry
• circuit-breaker flag of the upstream registration sheet
• posture flag
K.3 Meta-fields of the lineage reading registration
Mandatory:
• h budget parameter
• registration sheet number
• coverage certificate number
• number-of-layers reading
• reading-type label: [valid] / [lineage frozen–patch inflation] / [lineage frozen–posture
veto] / [open upper bound]
K.4 State propagation among registered objects
Gaps and patches are registered at the level of the registration sheet, propagate upward
through the optional meta-fields of the coverage certificate, and finally land as the status
labels of the lineage reading. When the number of patches under the same gap exceeds
the threshold P11 = 3, the registration-sheet circuit-breaker is triggered; readings that
are circuit-broken or posture-vetoed enter the lineage-frozen state, fully archived but not
permitted to participate in curve analysis. All the newly added statements above obey
the three-family label system of the whole paper: definitional items are marked [proved],
future tool extensions are marked [programmatic], and observational readings are marked
[measured].
Meaning of preservation: the meta-fields of all registered objects constitute a complete
audit trail; a third-party review can trace back from the lineage reading in reverse to the
in-layer confirmation records, the gap and patch records, and the circuit-breaker flags; the
state-propagation chain (gap record →patching →threshold circuit-breaker →upward
propagation →labelled output) is closed within the registration format.
61

Commonly misread as: adding meta-fields would change the mathematical definition
of D(π, h); in fact the mathematical definition of D(π, h) is entirely unchanged, and the
meta-registration fields belong to the level of registration format, not to the mathematical
definition of the understanding debt itself.
62
