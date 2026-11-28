Semantic Grounding 9; The Suspension State Machine:
Decision Layers, Registration Discipline, and
Reliability Criteria for Cost Estimates
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 27, 2026
Abstract
The proof status of a mathematical proposition has in practice long admitted
only two values: proved and unproved. This paper treats that two-valued setting
as an object that requires argument rather than as an established habit. Every
numbered statement in the paper carries one of three labels: [PROVED] means that
a complete proof chain exists and the conclusion holds under the stated premises;
[MEASURED] means a numerical or machine observation, which is evidence and not
theorem and may not serve as the premise of any proposition; [PROGRAMMATIC]
means a conjecture or a plan, which unless annotated otherwise may not be cited by
downstream arguments. Wherever a machine reading appears — flip time, library
size and file count, number of re-verification steps — it is labelled [MEASURED],
and its status differs from that of a theorem.
The argument proceeds in four layers. The first gives the three-valued state
machine: verified, falsified, suspended. The asymmetry of the three values is that
falsification is equivalent to the verification of the negation, the two being completely
isomorphic at the level of certificates; what genuinely requires separate provision
is the third value, which carries neither a positive nor a negative certificate, and
a two-valued scheme collapses that case together with “any unproved proposition”,
so that resources can no longer be allocated by obstacle type. Theorem 1 shows
that this third value is not a design preference: for any deterministic re-verification
algorithm that halts within a finite resource budget there exists a definite record
whose description length is only logarithmic and whose truth value is indistinguishable
within that budget, so the only output permitted under the correctness constraint is
undecidable; suspension thereby acquires the status of a logical closure rather than
that of an engineering conservative option.
The second layer is the decision layer and registration discipline. A certificate
is legitimate if and only if there exists a rulebook frozen before its arrival which
fixes the fields, the verification entry, and the three-valued output thresholds, and
if the registrar does not simultaneously serve as the sole executor of that entry;
where the roles coincide, the entry must be annotated “adjudicator = registrar”, fails
third-party verifiability, and is registered as suspended. A status may be rewritten
only when triggered by the output of the entry; the registrar merely performs the
write. Verified and falsified are absorbing states while the certificate is valid; if
re-verification fails or the output turns to undecidable, the entry reverts to suspended
1

and retains the history marker “once passed, later undecidable”. When the rulebook
is upgraded, existing entries keep their original status, new re-verifications follow the
current rulebook, and a conflict reverts the entry to suspended with both markers
retained.
The third layer is the audit dimensions and cost estimation. The three dimensions
(k, r, t) are not assigned by the estimator but extracted from an explicitly written
protocol: k is the volume of the witness search space, or, for replay-type protocols,
the effective description length of the object being checked; r is the worst-case
number of rounds of the interaction structure; t is the forced serial depth of the time
lock, and a missing structure must be explicitly declared by the rulebook before
it may take the value zero. A zero value is an extraction result carrying a clause
number and a time of declaration, which differs from a blank. The protocol must be
frozen before the coordinates are assigned; coordinates assigned without a frozen
protocol are void and revert to blank; coordinates are registered by appending, and
a timestamp later than the first arrival of the corresponding certificate is marked
“backfilled” and does not enter the comparison. The cost adopts the explicit model
T ≈V/ρ + Tlock, each factor carrying a unit and its own interval declaration, and
the output is an interval rather than a point value. Theorem 2 gives the reliability
criterion: when the factor intervals are specified by the rulebook and are produced
by measurement entries that are not the same self-reporting subject, the output
of interval arithmetic contains the true value in a provable way; when throughput
is allowed to self-report, any point estimate can be pushed arbitrarily far away
without refutation, and the information content of an estimate equals exactly the
structural fact of whether its source is a measurement entry. Hence the paper refuses
to pass off unbounded estimates as decidable conclusions: one cannot infer “close to
optimal” from “compression work has run for many rounds”, nor “human-readable”
from “machine verification has passed”.
The fourth layer is the reason for the forbidden form. For any computable
function frozen at the moment of registration, a ledger-pointer type channel defeats
it on all verified propositions: once a proposition has been verified through any
channel, “pointing at record k of the ledger” constitutes a certificate of cost O(1).
The support here is not enumeration but a diagonalisation isomorphic to the clauses
of this paper: any computable exclusion criterion supplied at the frozen moment fails
at least once on the ledger-pointer channel that cites it in the future. Enumerating
the set of future verification events yields at most a semi-decision — when the
machine does not halt the corresponding event never arrives — which is insufficient
to contradict decidability, and therefore serves only as corroboration, not as proof.
Case review is always conditional. The freezing moment of the four criteria is
annotated honestly in two ways: if published in advance it constitutes an instance
of an ex-ante rulebook, if summarised afterwards it can only serve as a checklist of
re-verification content, with correspondingly degraded argumentative force; the paper
does not presuppose the former. What the implementation plan gives is a design
specification and a legitimacy argument, not an existing implementation: “realizable”
refers to realizability at the level of specification, not to delivered software.
Keywords: verification state machine; decision layer; suspension; audit dimensions;
interval estimation; verifiability; busy beaver
2

1
Introduction
When a proposition has not been proved, discussion around it tends toward two extremes:
treating the unproved as some metaphysical property of truth, or treating the absence of
a proof as an irrelevant technical delay. Neither produces actionable information. The
position taken in this paper is that proof status is an empirical fact about the verification
channel, and therefore ought to be registrable, auditable, and flippable. Once this position
holds, “what state is this proposition in now” is no longer an attitude but a record carrying
an entry and a timestamp.
The necessity of the three-valued design comes from an asymmetry. A proposition
being falsified is equivalent to its negation being verified; the two are completely isomorphic
at the level of certificates: what is delivered in both cases is a third-party verifiable record
of certainty, differing only in the polarity supported by the record. What genuinely
requires an independent setting is the third case, with neither a positive certificate nor a
negative certificate. A two-valued status would compress this third case together with “any
unproved proposition” into a single class, so that “we do not know whether the theorem
holds” and “we know a negative certificate exists but it has not been made public” are
registered in the same cell, and research resources can no longer be allocated by obstacle
type. SUSPENDED, as an explicit value, does not serve to express caution; it serves to
make “what is being waited for” recordable.
But the three-valued structure has a prerequisite question that is often skipped:
who decides, under what conditions, that a record constitutes a certificate, and that re-
verification passes or fails. If this adjudication power is monopolized by the registrar, then
the entire registration discipline is merely the registrar’s self-report, and “SUSPENDED”
degrades into a figure of speech. This paper therefore makes the decision layer an explicit
definition: a certificate is legitimate if and only if there exists a rulebook frozen before its
arrival, specifying the fields, the verification entry, and the three-valued output threshold,
and the executor of the verification entry is not concurrently the registrar. This clause is
not procedural fussiness. The history of machine proofs repeatedly shows that credibility
comes from independent recomputation across multiple implementations rather than from
the authority of a single implementation — the side-by-side comparison of seventeen
provers has long made “the behavior of the same proposition under different kernels” a
researchable object [9]; the scaling of mathematical libraries has in turn made the build
environment itself a component requiring registration [4]; and the machine-checked proofs
of the Four Color Theorem and the Kepler Conjecture singled out “checker credibility” for
separate discussion [6][7]. The definition of the decision layer merely writes such implicit
requirements from practice into clauses.
The first contribution of this paper is accordingly an argument for the ineliminability
of the state machine and the decision layer. Theorem 1 uses the standard transcendence of
the busy beaver function [5] to construct an explicit counterexample: for any finite budget,
there exists a deterministic record of length only logarithmic order whose truth or falsity
is indistinguishable within that budget, so the only legitimate behavior of a correctness-
demanding re-verification algorithm is to output undecidability. This construction elevates
“undecidable” from a matter of threshold wording to a component of the state machine
definition: the threshold clause is not an omissible detail but the premise on which the
three-valued structure rests.
The second contribution advances cost estimation from “formally permitted” to a
reliability criterion. The three audit dimensions (k, r, t) correspond respectively to three
3

structures of the protocol: the volume of the witness search space, the worst-case number
of rounds of the interaction structure [1], and the forced serial depth of the time lock [2];
each has its source and can therefore be extracted. The core clause is the export discipline:
the triple may not be assigned as free parameters; every entry must be extractable from an
explicit protocol, and the protocol must be frozen before coordinate assignment; one who
assigns values without freezing forfeits the coordinates, which revert to blank. The reason
is not formal neatness: freely assigned coordinates disguise themselves as quantitative
content, leading the reader to believe the shape of the channel is already grasped when
what has been assigned is merely the estimator’s imagination; leaving the coordinate blank
tells the reader explicitly that, regarding the verification of this proposition, there is not
yet even a protocol. The companion machinery is the cost form T ≈V/ρ + Tlock together
with interval arithmetic [8], and the two halves of Theorem 2: when the interval of each
factor is produced by a measurement entry specified in the rulebook, the output contains
the true value and a relative error bound can be given; when throughput is permitted to
self-report, any point estimate can be pushed arbitrarily far, and the information content
of the estimate is exactly the structural fact of whether its source is a measurement entry.
These two halves together yield a criterion: one can refuse to pass off unbounded estimates
as decidable conclusions, because a self-reported factor is mathematically contentless.
The third contribution is a cleanup of a negative conclusion. For any computable
function frozen at the moment of registration, the ledger pointer class of channels renders
it invalid on all verified propositions: once a proposition has been verified by any channel,
“pointing to the k-th entry of the ledger” constitutes a certificate of cost O(1). Two
things must be distinguished here. Enumerating the set of future verification events
yields only a semi-decision — when the machine does not halt, the corresponding event
never arrives, and the absence of an arriving event constitutes only “not yet decided,”
not a contradiction; it therefore cannot support a conflict with decidability. What bears
the proof is a diagonalization isomorphic to the clauses of this paper: any computable
exclusion criterion given at the freezing moment fails at least once on a future ledger
pointer channel citing that criterion; it either wrongly excludes a legitimate channel or
wrongly admits an illegitimate one. Enumeration difficulty and concrete cases serve here
only as corroboration, showing that this channel is indeed cited in practice; they bear no
proof responsibility.
Case reviews are uniformly conditional. The community verification of November
2026 is, in the notation of this paper, a status flip, and each of its checkpoints is a
certificate re-verification: statement comparison excludes “what was proved is not this
proposition,” independent compilation excludes forgery at the environment and build
level, multi-kernel replay shifts trust from a single implementation to simultaneous failure
of multiple implementations, and axiom scanning excludes “covert use of additional
assumptions” [3][4][6]. The freezing time of the four criteria must be annotated honestly
in two cases: if announced in advance, it constitutes an instance of an ex-ante frozen
rulebook; if an ex-post summary, it can serve only as a checklist of re-verification content,
and the rulebook argument of this section is correspondingly downgraded; this paper does
not presume the former. The observable items are only the publication timestamp and
the attestation timestamp; the flip duration and the library size are uniformly marked
(MEASURED) — they are evidence, not theorems, and the explanation of this causality
is the author’s interpretation, not certificate content.
An implementation plan must be read together with the statement of completeness.
The state machine can be implemented as a metadata layer in a formal proof environment:
4

each proposition is registered as one record, whose fields include the current state, an
append-only history, the obstacle list, the audit coordinates, and the most recent certificate
entry; macro expansion generates only three kinds of objects — state labels, certificate
channel type signatures, and verification task placeholders — while expansion products
containing proposition proof terms or definition bodies are treated as out of bounds, with
out-of-bounds checked by a static inspection script as the acceptance condition and the
checklist itself incorporated into the rulebook; the status flip trigger conditions are written
as a three-valued executable predicate referencing a frozen rulebook version, and upon
version upgrade the old predicate outputs “undecidable” for new certificates; permission
isolation is the key constraint — the macro generates no mathematical content and shortens
no proof, and maintains only program state. Every occurrence of “implementation” in
this paper refers to spec-level implementability, not an existing implementation, and any
citation should treat it as a design proposal.
One methodological point must be stated: the conclusions of this paper are limited to
statements verifiable within the registration format. This paper claims nothing beyond
the format and does not warrant any out-of-format assertion by its theorems. Every
machine reading marked (MEASURED) may not be rewritten as a theorem constant;
every numbered statement carries one of three family labels, and downstream argument
may cite only those marked (PROVED).
The structure of the paper is as follows. Section 2 gives the state machine and the
decision layer, including Theorem 1 and the reading of the corollary; Section 3 gives the
three audit dimensions, the export discipline, the zero-value declaration, and backfill
detection; Section 4 gives the permitted forms of cost estimation, interval composition,
Theorem 2, and the argument for forbidden forms; Section 5 reviews the case in conditional
formulation; Section 6 gives the boundaries of the implementation spec and the statement
of completeness; Section 7 gives the carrier mapping and decidability reading of the
minimal model; Section 8 summarizes and states the boundaries.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
The State Machine and the Decision Layer
This chapter undertakes two tasks: to give an explicit definition of the three-valued state
machine and the decision layer, and to prove that the third output “undecidable” is not a
conservative engineering option but the logical closure of any finite-budget re-verification
algorithm under the correctness constraint. The entire chapter uses only one foundational
assumption: proof status is an empirical fact about the verification channel, and therefore
can be registered, audited, and flipped.
Definition 2.1 (State). The verification status of a proposition φ takes values in the set
{VERIFIED, FALSIFIED, SUSPENDED}. [PROVED]
Preserved meaning: status is a three-valued registration value whose entire semantics
is fixed jointly by the transition rules and the revert rules of this chapter. Easily misread
as: the three values correspond to some ontological property of the proposition, as if a
third truth value existed.
The necessity of the three-valued design comes from an asymmetry: a proposition
being falsified is equivalent to its negation being verified, and the two are isomorphic at
5

the certificate level; what genuinely needs to be set up independently is the intermediate
case with neither a positive certificate nor a negative certificate. A two-valued status
would compress this third case together with all “unproved propositions” into a single
class, making it impossible to allocate research resources by obstacle type.
Definition 2.2 (Rulebook and Decision Layer). Let the registrar be D, the certificate be
a record c, and R a rulebook frozen before c arrives, containing a version number and
a freeze date. R specifies: (i) the fields c must contain; (ii) the invocation method of
the verification entry; (iii) the three outputs pass, fail, undecidable and their respective
thresholds. We say c constitutes a legitimate certificate for φ if and only if such an R
exists and the adjudication is executed by the verification entry specified by R. D may
not simultaneously serve as the sole executor of that entry; if D does so, the record must
be annotated “adjudicator = registrar”, and this marker renders the entry not third-party
verifiable, so it can only be registered as SUSPENDED with the annotation “lack of
adjudication independence”.
The sole legitimate freeze channel for a rulebook is an append-only, time-stamped,
publicly readable rulebook registry; freeze = writing the version number and freeze date
into the registry. The registry itself does not accept the constraints of rulebook clauses
and exists as the root of trust: written entries cannot be rewritten or deleted, and any
third party can independently check the ordering of version numbers and freeze dates.
If the legitimacy of a rulebook still required another rulebook to certify it, an infinite
regress would be triggered; the registry explicitly terminates this regress chain, and the
entire system has exactly this one root of trust. [PROVED]
Preserved meaning: certificate legitimacy is reducible to a publicly checkable fact about
temporal order (the rulebook freeze precedes the certificate’s arrival), and adjudication
power and registration power are thereby separated. Easily misread as: the rulebook itself
still needs to be “certified”, or the contents of the registry can be rewritten after the fact.
Definition 2.3 (Certificate and Transition). A certificate is a deterministic record that a
third party can re-verify within the resource budget declared by the rulebook; the budget
is written in concrete dimensions (e.g., no more than 106 kernel replays, no more than
N rounds of interaction, no more than T of serial delay). Exceeding the budget outputs
undecidable and counts as SUSPENDED rather than VERIFIED. Transitions may only
be triggered by certificates: SUSPENDED →VERIFIED (a positive certificate arrives);
SUSPENDED →FALSIFIED (a negative certificate arrives). Transitions are atomic;
there is no “partially verified”. [PROVED]
Preserved meaning: the entire cause of a status flip is the re-verifiable check of an
external record through the verification entry; budget exhaustion is a third legitimate
output, standing alongside pass and fail. Easily misread as: over-budget entries “count as
verified after a fashion”, or transitions can occur partially.
6

Decision layer: the rulebook Rv is frozen in
the append-only registry, and a certificate
is admissible only when adjudicated by the
entry Rv designates, never by the registrar
suspended
verified
falsified
undecidable
third legal output,
registered as suspended
version mismatch: an
upgrade does not revoke
old certificates, but an
old/new adjudication
conflict reverts the entry
certificates only
positive certificate
negative certificate
re-verification
fails
re-verification
fails
old/new conflict
Figure 1: The three-valued state machine and the decision layer. The registered status moves
only on a certificate that the designated entry has adjudicated; undecidable is a third legal
output of that entry and is registered as suspended, and the history marker keeps “previously
passed, later undecidable” distinct from “never passed”.
Definition 2.4 (Revert and Version Mismatch). VERIFIED and FALSIFIED are ab-
sorbing states within the validity period of the certificate; if a certificate is found to fail
re-verification, the status reverts to SUSPENDED. If re-verification of a VERIFIED entry
outputs undecidable, the status becomes SUSPENDED but retains the history marker
“previously passed, later undecidable”, distinguished from “never passed”. The revert rules
keep the state machine sensitive to implementation errors rather than treating certification
as final.
Version mismatch clause: the maintenance of a VERIFIED entry is conditioned on
the rulebook version to which the certificate is attached being valid at registration time.
A rulebook version upgrade does not automatically revoke old certificates—otherwise
retroactive invalidation would be introduced, historical registrations would be rewritten
as rules change, and the state machine would lose its ledger property; old entries maintain
their original status. But new re-verifications and new comparisons are uniformly executed
under the current rulebook. If the adjudication of the same certificate conflicts under the
old and new rulebooks, the status reverts to SUSPENDED, and the history field retains
the dual marker “previously passed, later version mismatch”. The implementation form of
this clause at the predicate layer is: old predicates uniformly output undecidable for new
certificates; the predicate layer and the state layer are thereby closed. The failure-handling
clause in Section 4 and the annotation “attached to a historical protocol” in the boundary
registration examples hereby acquire their basis at the state-machine layer. [PROVED]
Preserved meaning:
a rulebook version upgrade is forward-moving rather than
retroactive—history is not revoked, but all future-facing adjudication is uniformly governed
7

by the current rulebook, and old-new conflicts become an explicitly registrable status
rather than a hidden disagreement. Easily misread as: old certificates are automatically
voided after an upgrade (retroactive invalidation), or old certificates are permanently
immune to new rules (old-new conflicts cannot be registered).
Definition 2.5 (Rewrite Authority). Status rewrites must be triggered by the output of
the verification entry specified by R; the registrar only performs the write. Single-point
writes must record the writer’s identity in the history field; two-person review is an
optional strengthening item, and whether it is enabled in R is declared by R. [PROVED]
Preserved meaning: the authorization and the execution of the rewrite action are
separated, the registrar has no adjudication power, and every status transition is reducible
to a write instance of some re-verification output. Easily misread as: the registrar can
directly rewrite status by their own judgment, and the discipline is only a paper constraint.
Theorem 2.6 (Irremovability of the Third Output). Let A be any deterministic re-
verification algorithm with budget B basic steps (B arbitrarily large but finite). Then there
exists a deterministic record c whose length does not exceed 2n(⌈log2 n⌉+ 2), where n is
the smallest number of states satisfying BB(n) > B; from the exponential lower bound on
the busy beaver function—the first step of the proof gives the explicit construction with
c0 = 1/2—n ≤2⌈log2 B⌉+2, so the length of c is O(log B ·log log B) and, for any positive
ε, does not exceed Bε (up to a constant factor). For such a c, if the output of A within
budget is required to be correct—true certificates judged pass, forged certificates judged
fail—then the only legitimate behavior is to output undecidable; and for every budget B
such a record exists. [PROVED]
Proof. In four steps.
Step one (explicit construction of the exponential lower bound). Let BB(m) be the
maximum halting step count of an m-state, two-symbol Turing machine. Rado’s doubling
construction [5] (see also the corresponding chapter of [11]) gives an explicitly writable
family of transition tables: for any positive integer k, there exists a 2k-state two-symbol
machine that, after k rounds of block-by-block copying, writes at least 2k ones and halts;
its transition table is writable line by line and depends on no existential choice. Writing
N ones requires at least N steps (each step writes at most one symbol), so its halting
step count is at least 2k. Hence BB(2k) ≥2k for all positive integers k; the odd-state end
is inherited from the monotonicity of BB, giving jointly BB(m) ≥2⌊m/2⌋for all m. This
is an explicit construction rather than a purely existential assertion: c0 = 1/2 is a direct
reading of the construction, not a by-product of an order-of-magnitude derivation.
Step two (select the machine and account for the length). Given B, take the smallest n
such that BB(n) > B. By step one, BB(2⌈log2 B⌉+ 2) ≥2⌈log2 B⌉+1 > B, so this n exists
and n ≤2⌈log2 B⌉+ 2, i.e., n is of order O(log B). Take the n-state Turing machine M
achieving that runtime; the transition table is determined, so M is a deterministic object.
Let the record c be the encoding of the transition table of M: with two symbols and n
states the transition table has 2n transition items in total, each item containing one bit
for the written symbol, one bit for the move direction, and ⌈log2 n⌉bits for the next state
number, so the length of c is exactly 2n(⌈log2 n⌉+ 2). Substituting the upper bound on n,
the length upper bound O(log B · log log B) holds; moreover the ratio of log B · log log B
to Bε tends to zero as B tends to infinity, so for any positive ε this length also does not
exceed Bε (up to a constant factor).
8

Step three (correctness dilemma). Let the proposition claimed by c be “M halts”. The
only correctness-relevant behavior A can perform within budget is to simulate M for at
most B steps. Since the halting time of M exceeds B steps, within the B-step simulation
window neither halting nor non-halting is witnessed: M may halt at step B + 1, or may
never halt, and the two cases agree bit by bit within the window and are indistinguishable.
If A outputs pass, then when M in fact does not halt, A misjudges a forged certificate
as pass, violating correctness; if A outputs fail, then M does halt (halting time > B),
and A misjudges a true certificate as fail, likewise violating correctness. Hence under the
correctness constraint the only legitimate output is undecidable.
Step four (small-budget end). When B is small and the constants in the asymptotic
bound are non-negligible, the constant tolerance is covered by known exact records: the
maximum halting step count of the five-state busy beaver has been formally verified as
47,176,870; the known explicit lower bound for the six-state case already exceeds 10 ↑↑15
(tetration notation). The three-tier accounting in the appendix is the instantiation of
these records at three budget values, and the length account is thereby upgraded from a
numerical observation to an instance of the proof.
In summary, for every finite budget B there exists a deterministic record c of length not
exceeding O(log B · log log B) such that any correct deterministic re-verification algorithm
can only output undecidable within budget. Q.E.D.
Preserved meaning: within a finite budget there exist extremely short deterministic
records forcing every correct re-verification algorithm to answer only “undecidable”, so
the three-valued output is the logical closure of resource-bounded adjudication, and the
“undecidable” threshold clause is a constituent part of the state machine definition. Easily
misread as: undecidable arises only when the algorithm is poorly designed—it arises
for every concrete correct algorithm; or as believing that hard-to-decide records can be
mass-produced by an effective procedure.
Corollary 2.7 (Gap Between Small Records and Large Budgets). There is no computable
function g such that all certificates of description length not exceeding ℓcan be adjudicated
within budget g(ℓ). [PROVED]
Proof. Suppose such a computable g exists. For any n, encode the n-state two-symbol
Turing machine as a transition-table record of length ℓ(n) = 2n(⌈log2 n⌉+ 2).
By
hypothesis, simulating g(ℓ(n)) steps suffices to correctly adjudicate the halting proposition
claimed by that record, thereby deciding whether an arbitrary n-state machine halts and
giving an explicit upper bound on the halting step count not exceeding g(ℓ(n)). This
gives a computable function g(ℓ(n)) of n such that BB(n) ≤g(ℓ(n)) for all n. But ℓ(n)
is itself a computable function, so g(ℓ(n)) is a computable function of n, contradicting
Rado’s theorem—BB grows faster than any computable function. Q.E.D.
Preserved meaning: no computable conversion table exists between short descriptions
and large budgets, and any institution that “allocates a sufficient budget by record length”
is arithmetically unrealizable. Easily misread as: taking the budget sufficiently large
eliminates the undecidable output (increases in budget are always caught up with by
shorter extremal records).
Remark 2.8 (Reading and Positioning of Theorem 1). First, the direction “record length
far smaller than budget” is not reversible: the theorem asserts that for every budget a
hard-to-decide record exists, not that short records are generally hard to decide; the vast
9

majority of short records can be decided quickly, and the hard-to-decide ones are given by
the extremal positions of the busy beaver function. Second, the conclusion depends on
no uncomputability assumption: A is an arbitrary fixed algorithm, the conclusion holds
separately for every concrete A, and the proof uses only simulation and counting. Third,
the existential assertion of the theorem provides no construction method: producing a
record that defeats A itself requires solving the busy beaver, so “undecidable” cannot be
manipulatively abused as a registration excuse—when registration claims that a record
belongs to the class covered by the theorem, it must, in accordance with the export
discipline of Chapter 3, give the structural designation of the protocol it is attached to,
and accept timestamp comparison under its backfill clause. [PROVED]
Preserved meaning: the theorem is an existential assertion that constrains the output
space of re-verification algorithms and does not constrain the registrar’s means of producing
records. Easily misread as: the registering party may invoke this theorem to exempt
arbitrary SUSPENDED entries from responsibility, or an effective procedure exists that
mass-produces certificates defeating every algorithm.
Remark 2.9 (Irremovability of the Decision Layer). If the decision layer were abolished
and the registrar adjudicated certificate legitimacy itself, then the entire registration
discipline would degenerate into the registrar’s self-report: the recorded cause and the
executor of a status flip would be the same, and third-party audit would lose its anchor.
The three requirements in the definition of the decision layer—ex-ante freeze, independent
verification entry, separation of adjudication and registration—are such that the absence
of any one makes “VERIFIED” indistinguishable from “the registrar claims VERIFIED”.
Hence the decision layer is not a governance ornament attached to the state machine but
the minimal structure making the status semantics auditable. [PROVED]
Preserved meaning: the auditability of the state machine is supported by the three
requirements of the decision layer, and the absence of any one deprives the status values of
public semantics. Easily misread as: the decision layer is a trimmable governance option,
and the state machine remains “basically usable” after it is trimmed.
3
Audit Dimensions and Export Discipline
The state field records only whether a certificate exists at the present moment. If suspended
entries cannot be compared, obstacle types cannot be classified, and the allocation
of research resources consequently loses its basis. This chapter specifies three audit
dimensions, the export discipline, case-wise extraction rules, the coordinate registration
format, and the backfill detection rules. All rules serve a single objective: to make
coordinates the designated outcome of the protocol structure rather than the assignment
of an estimator.
The protocol types actually handled in this chapter—multi-kernel
replay compilation verification, kernel replay, and axiom scanning—are all non-search,
non-interactive structures without time locks; the case-wise extraction rules are thereby
obtained rather than optional.
Statement 1 (Audit dimensions). [PROVED]
(i) Witness search space k: when a protocol depends on searching for a witness or a
counterexample, the volume of that space is measured in bits, namely the effective
description length of the search object (“effective description length” refers to the
length of an explicitly writable encoding; for conceptual background see [10]).
10

(ii) Interaction rounds r: when a protocol adopts an interactive proof structure, the
worst-case number of challenge–response rounds required to complete one verification.
(iii) Time-lock depth t: when a protocol contains an anti-replay time lock, its forced
serial iteration count.
The measured objects of the three dimensions are bound respectively to three protocol
structures: the search structure, the interaction structure, and the time-lock structure.
The dimensions are not attributes of propositions but typed attributes of protocols; that
the same proposition has different coordinate values under different protocols constitutes
no contradiction, because coordinates always attach to a protocol version, and cross-version
comparison is rejected at the registration layer.
Preserved meaning: each dimension has a unique structural source, and coordinate
comparison is valid only between protocols of the same version. Easily misread as:
the dimensions are intrinsic difficulty measures of propositions, permitting cross-protocol
ranking independently of the protocol.
Statement 2 (Export discipline). [PROVED] The triple (k, r, t) may not be assigned as
free parameters. Each component must be extractable from an explicitly written protocol;
the minimal requirements of that protocol are a three-piece set: an executable predicate,
a verification entry, and a failure output sample, which together satisfy the decision-layer
definition of Section 2. The protocol must be frozen before coordinate extraction—written
into the rulebook registration table with a date and a version; extraction without prior
freezing voids the coordinates and returns them to blank.
The rationale of this discipline is not fastidiousness. Freely assigned coordinates
masquerade as quantitative content, leading the reader to believe that the channel shape
has been grasped, whereas what has actually been assigned is merely the imagination of
the estimator. A blank is an honest signal: it tells the reader explicitly that, regarding
verification of the proposition, there is not even a protocol at present. A blank and a false
assignment are information-theoretically equivalent to the same statement, but a blank
can be audited whereas a false assignment cannot.
Preserved meaning: the existence of coordinates is equivalent to the existence of a
protocol, and “MEASURED” is distinguishable from “imagined” at the registration layer.
Easily misread as: a blank signifies incomplete registration, and filling in numbers
should therefore be encouraged as far as possible.
Statement 3 (Case-wise extraction rules). [PROVED] The three structures of a protocol
may be absent, and dimension extraction proceeds case by case according to the presence
or absence of the structure:
(i) When the protocol contains a search-witness structure, k takes the bit volume of
the search space; when the protocol contains no search-witness structure, k may not
take the search space (that object does not exist) and instead takes the effective
description length of the verified object, namely the encoding length of all statements
to be verified together with the dependency list. Correspondingly, the verification
computation V in the cost model—counted in bit operations—is derived in search-
type protocols from k and the checking cost per candidate, and is counted directly
from the replay computation declaration in the rulebook in replay-type protocols
(protocol forms centred on deterministic replay, such as kernel replay, compilation
verification, and axiom scanning).
11

(ii) When the protocol contains no interaction structure, r = 0; when it contains no time-
lock structure, t = 0. The two zero values take the rulebook’s explicit declaration of
“non-interactive / no time lock” as the extraction premise; once the declaration is
frozen, the zero values are extraction results rather than assignments.
(iii) Where the rulebook makes no such declaration, the corresponding coordinate is
left blank in every case, regardless of whether the protocol actually contains the
corresponding structure—the registration layer adjudicates no substance, but checks
only form.
Preserved meaning: the domain of the dimensions is explicitly case-split according
to protocol type, k under non-search protocols is identified with the description length
of the verified object, and V under replay-type protocols has a definite locus. Easily
misread as: k for a non-search protocol should take some imagined search space, or zero
values may be assigned directly without a declaration.
Statement 4 (Zero-value audit). [PROVED] r = 0 and t = 0 are legitimate only
when the rulebook contains an explicit “non-interactive / no time lock” declaration. The
declaration itself follows the same rules as the coordinates: registered in the rulebook,
carrying a version and a freeze date, and subject to backfill detection—a declaration
later than the coordinates voids the coordinates together with the zero values. The static
check items verify each frozen rulebook one by one, and any coordinate that is non-empty
while the corresponding structure declaration is missing is refused entry into registration.
Hollowing out coordinates by means of an ex-post declaration of “non-interactive” is
infeasible at the registration layer, because the freeze time of the declaration and the
registration time of the coordinates are both governed by timestamp comparison.
Preserved meaning: zero values and positive values are subject to source audits
of identical strength, and “declaring non-interactivity” cannot become a back door for
evading the coordinates. Easily misread as: zero values are default values that may be
registered without a source.
Statement 5 (Coordinate registration format). [PROVED] A coordinate entry is an
append-only record whose fields comprise: protocol version (following the same rules as the
certificate entry field, pointing to the version number in the rulebook registration table);
coordinate values (k, r, t each taking a value or left blank); entry version; timestamp; and
writer identity. The attachment of coordinates to the protocol version is written within
the fields and is fixed together with the entry at the moment of registration; any change
generates a new version rather than overwriting, and old versions remain permanently
visible.
Preserved meaning: the attachment relation is made explicit, so that the failure-
handling clauses of Section 4 and the version-mismatch clauses of Section 2 can be executed
directly field by field, without inference. Easily misread as: coordinates may exist
independently of the protocol version and participate in cross-version comparison.
Statement 6 (Backfill detection). [PROVED] Two comparison rules. (i) If the times-
tamp of a coordinate version is later than the first arrival time of its corresponding
certificate, the coordinate is marked “backfilled registration” and is not counted in compar-
isons. (ii) If the protocol version of a coordinate entry is inconsistent with the version of
the rulebook to which it attaches—typically where the rulebook has been upgraded while
the coordinate is still registered under the old version—the coordinate is marked “backfilled
12

registration” and likewise is not counted in comparisons. The objects constrained by
backfill detection include the coordinates themselves, the structure declarations to which
the coordinates attach (including the “non-interactive / no time lock” declarations), and
the registration time of the writer identity; backfilling any one of the three removes the
entire coordinate from comparison.
Preserved meaning: temporal order is the sole physical quantity trusted by the
registration system, and all ex-postness becomes manifest in temporal-order comparison.
Easily misread as: backfill detection targets only coordinate values, and declarations
and identity registrations are not subject to it.
Statement 7 (No-overlap and no-omission clause). [PROVED] Dimensional accounting
follows the no-overlap and no-omission principle: the verification computation V counts
only the bit operations of search and checking—derived in search-type protocols from
k and the checking cost per candidate, and derived in replay-type protocols from the
replay computation declaration in the rulebook; the time-lock serial delay Tlock counts
only the forced serial delay and must not be counted again within V ; and r counts only
the challenge–response rounds, entering neither V nor Tlock. Overlapping parts among the
three kinds of accounting must have their attribution explicitly declared in the protocol;
undeclared parts are treated as double counting and marked “accounting in doubt”; entries
in doubt may be registered but do not enter quantitative comparison until the protocol
gives an explicit declaration of attribution and is upgraded.
Preserved meaning: the three kinds of accounting each have a dedicated dimension
and source, so that when they are summed into the unique cost expression (Section 4) no
double counting occurs. Easily misread as: overlapping parts may be apportioned at
the estimator’s discretion, or “accounting in doubt” is merely a suggestive annotation that
does not affect comparative force.
The manner in which the discipline of this chapter connects with the decision layer
of Section 2 deserves to be pointed out: the export discipline requires the protocol to
satisfy the decision-layer definition, the decision layer requires the rulebook to be frozen
through the registration table, and coordinate registration in turn requires a pointer to
the rulebook version—the three tiers of clauses form a closed trust chain, and if any link is
missing the remaining clauses lose their hold. The coordinates supply all factor sources for
the cost estimates of Section 4; for any proposition whose coordinates are left blank, the
cost estimate can output only “order of magnitude unknown” under the rules of Section 4.
This linkage is not an additional restriction but two sides of the same logic: what the
registration layer has no source for, the estimation layer is not permitted to produce.
4
Cost Estimation
This chapter answers a single question: when one speaks of the “cost of resolution” around
a suspended proposition, which numbers have content and which do not. The answer is
organised in three layers: the permitted forms specify the shape of numbers that do carry
content; Theorem 2 gives the exact reliability boundary and the failure boundary; and
the argument concerning forbidden forms shows why a universal lower bound does not
exist within this framework.
Proposition 4.1 (Permitted form: explicit model). [PROVED] For a protocol that has
been written out and frozen, the expected verification time is written as T ≈V/ρ + Tlock,
13

where V is the verification computational load measured in bit operations—derived in
search-type protocols from the k of Chapter 3 together with the checking cost of each
candidate, and in replay-type protocols from the replay computational load declaration in
the rulebook; ρ is the throughput, which must be measured at the entry designated by the
rulebook against the declared benchmark; and Tlock is the serial delay enforced by the time
lock. All three factors carry units, and the formula is dimensionally homogeneous; the
uncertainty of each factor is declared separately as an interval; the output is an interval
rather than a point value. Any cost statement failing to satisfy the above shape—lacking
units, lacking a source, or outputting a point value—does not enter registration.
Preserved meaning: the legitimacy of a cost statement is defined by shape constraints,
is mechanically checkable, and failure of shape entails ineligibility for registration. Easily
misread as: that declaring an uncertainty automatically endows any cost statement with
content.
The rule for interval composition is standard interval arithmetic [8]: the endpoints of
a sum or difference are combined term by term, the endpoints of a product or quotient
are combined by taking minima and maxima, and a composite expression is handled layer
by layer from the inside outward. For the expression of this chapter, T = V/ρ + Tlock, this
rule involves no dependency overestimation—V/ρ is monotone in V and in ρ separately
on the positive quadrant, so that combining endpoints attains the extrema. Theorem 2
gives the reliability boundary and the failure boundary for this form.
coordinates
(k, r, t) of
Section 3,
extractable and
frozen before
assignment
factors V , ρ, Tlock,
each from a designated
measurement entry
T = V/ρ + Tlock; the
interval I is composed
by interval arithmetic
output I, relative
deviation at most
wV + wρ + wT : the width
is within the X rule
output “order
of magnitude
unknown”: the width
exceeds X·midpoint
a factor permitted
to self-report, with
no designated entry
no constraint on the value
space: the interval J is
pushed q times outside
Figure 2: Cost estimation as an accounting of frozen protocols. The coordinates of Section 3
supply every factor source; the output is an interval only in so far as each factor comes from a
designated measurement entry, while a self-reported factor leaves the interval unconstrained.
Theorem 4.2 (Reliability of an estimate is equivalent to the existence of a measurement
entry). Let T = V/ρ + Tlock be the true verification time; let the true values of the factors
lie respectively in the declared intervals [V −, V +], [ρ−, ρ+], [T −
lock, T +
lock], and let the interval
of each factor be produced by a measurement entry designated by the rulebook, the entries
being mutually non-identical self-reporting subjects. Then the interval I output by interval
arithmetic satisfies T ∈I; and if the widths of the intervals relative to their midpoints
are wV , wρ, wT respectively, then the relative deviation of the interval midpoint as a
14

point estimate does not exceed wV + wρ + wT. Conversely, if some factor is permitted to
be self-reported without a rulebook-designated measurement entry, then for any declared
interval J and any multiple q there exist values compatible with all self-reported records
such that the estimate falls at a point q times outside J; that is, the estimate of that factor
has no empirical content.
Proof. The first half is the inclusion monotonicity of interval arithmetic, proved by
induction on the structure of the expression: if x ∈[x−, x+] and y ∈[y−, y+], then
x + y ∈[x−+ y−, x+ + y+]; for positive intervals, the range of x/y extends from the
minimum to the maximum of the four endpoint combinations. Both steps are pure set-
theoretic assertions and do not depend on any assumption of independence or correlation
among the factors—correlation at most makes the declared interval wider or narrower,
without affecting inclusion. Substituting the true values layer by layer yields T ∈I.
The error bound follows by taking absolute values in the total differential: |∆T| ≤
∆V/ρ + V · ∆ρ/ρ2 + ∆Tlock; dividing both sides by T and noting that V/ρ ≤T and
Tlock ≤T gives a relative deviation not exceeding wV + wρ + wT; by the monotonicity
stated above, this bound is first-order exact for the present expression. The second half
is constructive: a self-reporting constraint only restricts the registrar to having declared
some value, not the space of values; given a target M, take ˆρ = V/(M −Tlock), so that
V/ˆρ + Tlock = M holds exactly; taking M to be an arbitrary point q times outside J yields
values compatible with all self-reported records while causing the estimate to fall outside
J. Hence no claimed interval can be refuted by self-reported data, and the estimate has
no empirical content.
Preserved meaning: the content of an interval estimate is guaranteed entirely by
“the declared interval covers the true value”, and its auditable form within the framework
is the existence and mutual distinctness of the measurement entries; if the entries exist the
estimate has content, if the entries are absent the estimate has no content, and there is no
intermediate state between the two. Easily misread as: that “statistical independence
of sources” is required to guarantee interval reliability (inclusion is a set-theoretic prop-
erty, unrelated to statistical independence), or that self-reported numbers retain partial
information so long as they “look reasonable” (no entry means zero information).
Proposition 4.3 (Failure handling clause). [PROVED] When a protocol is upgraded or
voided, estimates based on the old version of the protocol are annotated as “attached to the
voided protocol Rv”, retained but excluded from new comparisons. This clause shares its
origin with the version-mismatch clause of Definition 4 in Section 2: the state layer does
not retroact upon old certificates, the estimation layer does not retroact upon old accounts,
but comparisons between old and new are in every case executed according to the current
rulebook.
Preserved meaning: an estimate upon a voided protocol becomes a historical archive
rather than a live number, and the handling rules of the state machine layer and the
estimation layer correspond one to one. Easily misread as: that old estimates are
automatically voided and deleted after a protocol upgrade (they should be retained for
audit), or that old estimates may still be compared directly with new ones (they should be
segregated).
Proposition 4.4 (Degeneration rule). [PROVED] If the width of the interval of some
factor exceeds X times its midpoint, the output degenerates to “order of magnitude
unknown”. X is frozen in the rulebook, and its value is a governance decision rather than
15

a mathematical fact. A degenerated output may still be registered and is treated on a par
with an empty coordinate: what it tells the reader is that “the order of magnitude of this
factor is not even determined”, rather than furnishing a number disguised as an interval.
Preserved meaning: an interval whose width is out of control is explicitly downgraded
to a qualitative statement, preventing wide intervals from masquerading as quantitative
content. Easily misread as: that the degeneration rule is a form of punishment, or that
X possesses a universally optimal value.
The dividing line of forbidden forms is marked out by two principled difficulties.
The first is the dimensional difficulty: a universal lower bound must compress the three
heterogeneous costs of search, interaction, and time lock into a single expression, which
dimensionally can only be maintained by patchwork—such a difficulty cannot be formalised
as a theorem, but it suffices to explain why every such expression in history carries an
unverifiable splicing coefficient. The second is the enumeration difficulty, which admits a
rigorous theorem.
Theorem 4.5 (No freezeable universal lower bound exists). Suppose that at the freeze
time t0 there exists a computable exclusion algorithm E capable of outputting, for any
future pair (proposition, channel), the decision whether that channel will be used in the
future to verify that proposition, and that this decision is correct on all future verification
events. Then E does not exist.
Proof. Using the computability of E itself, construct the self-referential proposition φM
whose content is: “E decides that no ledger pointer channel of cost O(1) will verify φM in
the future.” There are two cases. Case 1: the decision of E is that “the channel will be
adopted”. The ledger clause enters here: for any channel that E decides to be legitimate,
the writing of its ledger entry occurs automatically—the legitimacy of the entry being
guaranteed by the decision of E, the registration layer setting no further discretion. Hence
the content of the decision directly yields an adopted channel: the ledger entry “φM is true,
on the basis of the decision of E” is written, and the cost of the pointer to that entry is
exactly O(1), that is, there exists a ledger pointer channel of cost O(1) verifying φM. But
the content of φM is that E decides that the channel is not adopted; by the same decision,
φM is false, and a channel verifying a false proposition does not constitute a verification
event. Thus the same decision both requires the channel to be adopted and causes the
verification event of that channel not to obtain—a contradiction. Case 2: the decision of
E is that “the channel will not be adopted”. Then the content of φM holds, that is, φM is
true; the registration clause of the framework itself permits writing “φM is true, on the
basis of the decision of E” into the ledger, and the pointer to that entry constitutes a
verification channel of cost O(1), contradicting the content of the decision. In both cases
the decision of E fails; hence any computable exclusion criterion at any freeze time fails
at least once on future verification events: what claims universality cannot constructively
exclude future channels, and what can constructively exclude future channels does not
deserve to be called universal.
Preserved meaning: the obstacle to a universal lower bound is arithmetic rather
than empirical—any frozen criterion can be breached by a ledger entry citing it itself,
independently of the course of any particular technology. Easily misread as: that the
universal lower bound fails because “future technology is unpredictable” (unpredictability
is merely the surface appearance; the diagonalisation yields a provable constructive
failure), or that restricting the class of propositions suffices to restore universality (the
16

self-referential construction is closed under any class containing a ledger pointer clause;
restricting the class requires first removing that clause).
The concrete failure mechanism of the ledger pointer channel deserves separate state-
ment: once a proposition has been verified by any channel, “pointing to the k-th record
of the ledger” constitutes a certificate. Here the cost is reckoned by the pointer channel
itself: writing one ledger entry and the pointer to it grows only logarithmically with the
size of the ledger and is unrelated to the cost of the original verification channel that is
bypassed, hence it is of constant order relative to the original channel—recorded uniformly
in this paper as O(1). The authenticity of this channel is not guaranteed by the present
theorem—it is an empirical fact exhibited by the case of Chapter 5; what the present
theorem guarantees is that, even without relying on any case, a frozen criterion cannot
arithmetically exclude the future appearance of such a channel.
The proof of Theorem 4.5 uses an established property of the registration mechanism,
which is listed explicitly here: the writing of the registration table involves no discretion as
to content—any entry containing a qualified pointer may be written, and the registration
layer checks only format and temporal order, not adjudicating the content of entries.
Therefore the action of “writing a ledger entry on the basis of some decision” becomes
automatically executable once the output of that decision arrives, its legitimacy tracing
back entirely to the decision itself. The two cases of Theorem 4.5 are precisely the two
directional uses of this property.
From this, cost estimation acquires an honest standing: it is an accounting of protocols
already written out, not a prediction of proofs not yet written out. The former can be
expressed by error intervals and its content guaranteed by Theorem 4.2; the latter can
only be an expression of wish. The coordinate registration of Chapter 3 supplies all factor
sources for this chapter—for any proposition whose coordinates are left empty, the only
legitimate cost output under the rules of this chapter is “order of magnitude unknown”.
What the registration layer has no source for, the estimation layer is not permitted to
produce.
5
Case Review (Conditional Formulation)
This chapter applies the preceding framework to a genuine verification event: the release
and community certification, in November 2026, of the Lean formalisation of the Riemann
hypothesis (together with its generalised form). The argumentative force of this chapter is
constrained by the verifiability of the verification entries: all factual content is conditional
on the cited sources and is registered as external evidence rather than derived within
this chapter; the analytical content unfolds according to the definitions and theorems of
Chapters 2–4. The case verification entry is registered as the original text of [3], together
with its repository commit hash and the public timestamp record [12].
Remark 5.1 (Statement 1 (Registration of case facts)). [MEASURED] (Numerical and
date observations, from source [3] and the public timestamp record [12]; these are evidence,
not theorems.)
On 20 November 2026, Alpöge released a Lean library formalising the Riemann
hypothesis and its generalised form, of a size of approximately 17,370,000 lines and 175,187
files, depending solely on Mathlib. The following day, the Lean and Mathlib communities
issued a joint certification, having completed verification against four published criteria:
first, an independent comparison of the statement against the standard definitions in the
17

library; second, independent compilation in multiple environments with identical artefacts;
third, replay of all declarations by multiple independently written kernels; fourth, an
axiom scan confirming dependence on the standard axioms only. The status flipped from
SUSPENDED to VERIFIED, with an interval of approximately one day between release
and certification.
Preserved meaning: the dates, sizes, dependencies and the list of four criteria above
can all be independently checked against the cited sources, and the remaining statements
of this chapter take this entry as their factual foundation. Easily misread as: this chapter
verified the mathematical content of the proof (what this chapter verifies is the verification
channel, not the mathematical content itself).
Proposition 5.2 (Statement 2 (Determination of the freeze time point)). [PROVED]
The first publication time of the four criteria recorded in [12] is 12 November 2026,
which precedes the flip time point of 21 November 2026; by the execution rule of timestamp
comparison, the public time point of the criteria precedes the arrival time point of the
certificate, supporting a determination of “ex-ante freeze”. On this basis, the present case
is analysed under the substantive requirements of the decision layer of Section 2: the
criteria were already public before the certificate arrived (ex-ante freeze), the verification
was executed by the community verification entry rather than by the registrar (separation
of adjudication and registration), and all four classes of failure output have explicit criteria
(three-valued output thresholds). One boundary declaration: the rulebook registration table
of this framework is an institutional construct, and community behaviour was not executed
in that form; this chapter determines the case by substantive requirements, does not retroact
on formal requirements, and does not presuppose the existence of registration-table entries.
Preserved meaning: the present case constitutes a complete instance of the substantive
requirements of the decision layer on a real event, with ex-ante-ness guaranteed by public
timestamps. Easily misread as: community behaviour has been executed in the institutional
form of the rulebook registration table (no public evidence is seen, and this chapter does
not presuppose it).
Proposition 5.3 (Statement 3 (Certificate semantics of the four gates)). [PROVED]
By Definition 3 of Section 2, each of the gates of this flip is one certificate re-
verification, each excluding one class of failure mode: statement comparison excludes
“proving something other than this proposition” — a discrepancy between the formalised
statement in the library and the literature standard becomes manifest at the comparison
layer; independent compilation excludes forgery at the environment and build level — the
same source producing identical artefacts in different environments moves trust away from
a single build environment; kernel replay shifts trust onto the event of several independent
implementations failing simultaneously — the two kernels come from different implementers,
and the probability that both err and err consistently contracts by the multiplication of
independent failures; the axiom scan excludes “smuggling in extra assumptions” — the
axiom dependencies of all declarations are enumerated and closed against the standard
axiom list. The semantics of the four gates in series is: any one class of failure is detected
by at least one layer, and the evidential form detected by each layer differs, so that forgery
must simultaneously traverse four heterogeneous checks.
Preserved meaning: the four criteria of the community certification can be translated
into four complementary verification entries in the language of the decision layer, their
complementarity being guaranteed by the non-overlap of the failure classes they respectively
18

exclude. Easily misread as: one of the four gates can singly bear the verification (each
gate excludes only one class of failure, and complementarity is precisely the point).
By the case-wise extraction rules of Chapter 3, the protocol of the present case is a
replay-type protocol containing no witness search structure, non-interactive, and without
a time lock: k takes the effective description length of the object being verified — the
encoded length of the entire declaration body together with its dependency list, which
in the present case is the size of approximately 17,370,000 lines of formalised text; V
is counted by the replay-computation declaration in the rulebook, that is, the declared
values of kernel replay steps and compilation scale; the extraction premises r = 0 and
t = 0 rest on the explicit form of “non-interactive, without time lock” in the community
certification criteria — the certification takes deterministic replay as its core and contains
no challenge–response or forced serial structure. The present case is the first complete
application of the case-wise extraction rules of Chapter 3 to a real protocol.
Proposition 5.4 (Statement 4 (Corroboration of the universal lower bound)).
[PROVED] Theorem 3 of Chapter 4 gives a diagonalisation argument: any computable
exclusion criterion at a frozen time point fails at least once on some future verification event,
and the existence of that argument does not depend on this chapter. The corroboration
supplied by this chapter is one instantiation of a concrete failure mechanism: had anyone,
before the flip, given a lower bound for “the time at which the Riemann hypothesis is
solved”, their computation would necessarily have been based on the verification forms
known at the time — the reading cycle of human-read proofs; whereas the actual channel
is a formalisation library plus multi-kernel replay, whose cost structure is not on the same
order of magnitude as any estimate based on human reading. The ledger-pointer channel
likewise becomes manifest in the case: the URL and commit hash of the joint declaration
are themselves certificate pointers of extremely low cost, and pointing to a ledger entry
constitutes a verification entry.
Preserved meaning: the present case shows that “lower-bound failure” is not an ab-
stract possibility but an occurred fact, the failure mechanism being of the channel type of
Theorem 3. Easily misread as: the present case is evidence for Theorem 3 (the existence
claim of Theorem 3 is independently guaranteed by diagonalisation, and this chapter offers
only corroboration).
The only observable items in this chapter are two timestamps: the release timestamp
and the certification timestamp. The causal explanation of why the flip was completed
within about one day — that the certificates required are of the derivational type and
that the verification stages are parallelisable — belongs to the authors’ interpretation, is
registered as follows, and does not enter the certificate content.
Remark 5.5 (Note 1 (Status of the causal explanation)). [PROGRAMMATIC] (Author’s
interpretation; except as marked, it may not be cited by any downstream argument.)
The form of a derivational certificate determines the parallelisability of verification: the
stages of replay have no serial dependencies, community computing power can be invested
in parallel, and hence the flip time is determined by the longest single stage rather than by
the total work. This is one explanation of the gap between the two timestamps; competing
explanations (for example, prior community knowledge, or verification completed in
advance) are compatible with the present evidence, and this chapter cannot adjudicate
their relative weights at the registration layer.
Preserved meaning: the explanation is explicitly marked as an explanation, its eviden-
tial force being limited to “compatible with the present evidence”. Easily misread as: a
19

one-day flip proves that the community verified in advance (an extra-case assumption,
which this chapter does not assert).
Proposition 5.6 (Statement 5 (Registration lesson: two lines before and after the flip)).
[PROVED]
A SUSPENDED entry must differ before and after the flip, and the history field retains
two lines rather than overwriting. The entry before the flip: {status: SUSPENDED; coor-
dinates: left blank; obstacle list: channel form unknown}. The entry after the flip: {status:
VERIFIED; certificate entry: the URL and commit hash of [3]; protocol version: com-
munity certification criteria (first published 2026-11-12)}. If a subsequent re-verification
output turns into undecidable, then by Definition 4 of Section 2 the entry reverts to
SUSPENDED and retains the marker “once passed, later undecidable”; if the rulebook is
upgraded, it is handled by the version-mismatch clause, the old line being maintained and
the new comparison being executed under the current rulebook.
Preserved meaning: a flip is a registration event rather than an overwriting event, and
the coexistence of the two lines allows any replay audit at any time point to reconstruct
the information state visible at that time. Easily misread as: after the flip the pre-flip
SUSPENDED line should be cleared (clearing is the destruction of the audit trail).
Proposition 5.7 (Statement 6 (Declaration of verification scope)). [PROVED]
This chapter does not audit the mathematical content of the proof: the correctness
of the proof steps inside the formalisation library is guaranteed by the Lean kernel and
the community verification entry, which lies beyond the verification scope of this chapter.
Reference [4] is used as a reading pointer and carries no argumentative load; all load-
bearing facts of this chapter point to [3] and the public timestamp record [12]. The validity
boundary of the analysis of this chapter is precisely the boundary of the verifiability of the
entries: if the release artefact of [3] or the timestamps were falsified, all statements of this
chapter other than Statement 1 would revert to conditional form.
Preserved meaning: argumentative load and reading pointer are separated, and all load-
bearing facts are attached to verifiable entries. Easily misread as: this chapter performed
an independent verification of the proof content (it did not, nor is that within the remit of
this chapter).
The final positioning of the present case within the framework: it is a complete
record of one status flip — ex ante there were public criteria (the freeze time point
being determined by timestamp comparison), in the event there were four classes of
complementary re-verification (the substantive requirements of the decision layer being
fully met), and ex post there is a pointer-addressable certificate entry (the ledger-pointer
channel becoming manifest). Rather than estimating when a suspended proposition will
be solved, it is better to write out the first explicit verification protocol; whether such a
first protocol exists is the only content of a SUSPENDED entry that can be changed at
this moment.
6
Implementation Plan and Statement of
Completeness
This chapter gives the implementation specification of the three-valued state machine
within a formal proof environment. The specification has four layers: the data design
20

prescribes the shape of registration records; the marking mechanism prescribes the manner
in which SUSPENDED becomes manifest in the proof language; the flip trigger prescribes
the executable conditions of status transitions; and the permission isolation prescribes the
boundary between the metadata layer and the object layer. All content of this chapter is
design specification and legality argumentation; whether a software delivery conforming to
it already exists is governed by the statement of completeness at the end of this chapter.
Theorem 6.1 (Implementation positioning and data design). The state machine is
implemented as a metadata layer within the formal proof environment, coexisting with
the proof object layer without mixing with it. In the data design, each proposition reg-
isters one record, whose fields include: the current status (VERIFIED / FALSIFIED /
SUSPENDED); an append-only status history (containing the trigger output of each flip,
the identity of the writer and the timestamp; any modification generates a new version
rather than overwriting); an obstacle list; audit coordinates (which may be left empty,
contain a protocol version field, and observe the registration format of Chapter 3); and the
verification entry of the most recent certificate (a source URL, a submission hash, or a
local entry declared by the rulebook). The metadata layer knows nothing about proof terms:
the types of the record fields are strings, enumerations and pointers, and contain no proof
term or definition body of any proposition.
Preserved meaning: the status layer is a pure registration layer, the typed definitions
of all its fields have empty intersection with proof-term types, and a status flip cannot
carry mathematical content at the level of data structures. Easily misread as: proof
fragments may be attached to status records to improve efficiency (once attached, the
boundary between the status layer and the object layer vanishes).
Theorem 6.2 (Macro expansion products of the SUSPENDED marker). A proposition
declaration may carry a SUSPENDED marker, and the macro expansion generates exactly
three classes of objects: first, a status tag—a metadata constant taking values in the
three-valued set; second, the type signature of a certificate channel—a type-level object
declaring what records constitute legal flip evidence, whose field shape is named by the
rulebook version; third, a to-be-filled placeholder for a verification task. All expansion
products other than these three classes are out of bounds: any expansion product containing
a proposition’s proof term, definition body, or tactic script, whatever its motivation, causes
the expansion of that marker to be judged illegal.
Preserved meaning: the functional closure of the macro expansion is explicitly restricted
to the three classes of metadata objects, and “marking a proposition as SUSPENDED”
produces no mathematical consequence at the expansion layer. Easily misread as: the
SUSPENDED marker may incidentally generate a lemma skeleton or a proof draft (this is
precisely why the out-of-bounds clause exists).
Theorem 6.3 (Acceptance conditions for out-of-bounds). Out-of-bounds judgment is not
performed by the human eye but takes a static check script as its acceptance condition: the
script performs a type scan over all expansion products, verifies that each object belongs
to one of the three classes permitted by Theorem 6.2, and verifies that the number and
positions of SUSPENDED markers agree with the registration records. The list of check
items is itself entered into the rulebook—that is, what the check script checks and at what
threshold it judges failure are prescribed by the frozen rulebook version, and the check script
itself is re-frozen as the rulebook is upgraded. Acceptance is rerun on every registration
batch and does not depend on developer self-discipline.
21

Preserved meaning: out-of-bounds is a mechanically decidable property, the criterion
itself is governed by the decision layer, and the checker and the checked are both bound
by the rulebook version. Easily misread as: the out-of-bounds check is a one-off audit
or may be replaced by community spot checks (the coverage of spot checks decays with
library size, while mechanical reruns do not decay).
Theorem 6.4 (Flip trigger predicate and version-mismatch linkage). The flip trigger
condition is written as a three-valued executable predicate. Its computation flow unfolds in
deterministic steps: the inputs are a certificate record c and a rulebook version number v;
the first step checks in the rulebook registry that v exists and that its freeze date precedes
the arrival time of c (if the temporal-order check fails, the output is undecidable, and this
path does not re-verify any mathematical content); the second step performs the verification
entry check on c according to the field requirements and thresholds prescribed by v; the
third step performs a monotone accumulation on a budget counter, and exceeding the
budget outputs undecidable. The output takes values in {pass, fail, undecidable}, aligned
with Definition 3 of Section 2: pass triggers SUSPENDED →VERIFIED, fail triggers
SUSPENDED →FALSIFIED, and undecidable is not counted in the transition.
The predicate must cite the version number of a frozen rulebook. When the rulebook
is upgraded, the predicate must be re-frozen; the old predicate outputs undecidable for all
new certificates—this behavior is not a compatibility problem but the implementation
at the predicate layer of the version-mismatch clause of Definition 4 of Section 2: new
re-verification and new comparison are always executed according to the current rulebook,
old certificates are not retroactively processed, and when the judgment results of the
same certificate under the old and new rulebooks conflict, the status layer reverts to
SUSPENDED and retains the double marker “formerly passed, subsequently version-
mismatched”. The predicate layer and the status layer thus form a closed loop: every
transition rule of the status layer has a unique corresponding output path at the predicate
layer, every output of the predicate layer has a unique corresponding transition consequence
at the status layer, and no unspecified passage exists between the two layers.
Preserved meaning: the three-valued output, the temporal-order check and the version-
mismatch behavior are all encoded into the same deterministic predicate, and the entire
transition semantics of the state machine is replayable at the predicate layer. Easily
misread as: the old predicate’s rejection of new certificates is a defect awaiting repair (it
is the prescribed behavior of the version-mismatch clause, and the only legal way to repair
it is for the predicate to be re-frozen together with the rulebook).
Theorem 6.5 (Permission isolation). The macro itself generates no mathematical con-
tent, shortens no proof, and only maintains program state. Permission isolation is the
key constraint of this design: if the macro were allowed to generate content, the status
layer would be conflated with the object layer, and the SUSPENDED marker would no
longer be trustworthy—a macro that can simultaneously generate proof objects has no
difference in generative capacity between its “SUSPENDED” declaration and its “VER-
IFIED” declaration, and the three-valued state machine would thereby collapse into the
registrar’s self-report. The criterion of isolation remains a purely structural one: whether
the expansion product contains proof-term types, irrespective of the macro’s naming, intent
or documentation.
Preserved meaning: the trustworthiness of the status layer is reduced to a single
type-level boundary, and the generative permissions on the two sides of the boundary do
22

not interpenetrate. Easily misread as: permission isolation is a community-governance
convention depending on the maintainers’ restraint (a convention can be broken in good
faith, a type boundary cannot).
Theorem 6.6 (Statement of completeness). What this chapter gives is design specification
and legality argumentation, not an existing implementation. Every occurrence of the word
“implementation” in this paper refers to the implementability argument at the specification
level: the data fields have corresponding carriers in the metadata mechanisms of mainstream
formal systems, the three-valued predicate is a straightforward program over budget counters,
and the static check is a routine instance of syntactic scanning—the complexity of every
component falls within the ordinary capability of existing tools, and no principled obstacle
exists. But “no principled obstacle” is not the same as “delivered”: according to this
paper’s own registration discipline, any paraphrase claiming that this design already has a
running instance should, before a third-party verifiable entry is provided, be registered as
SUSPENDED with the annotation “implementation existence not yet re-verified”.
Preserved meaning: specification and delivery are strictly stratified within this paper,
and the reader can independently reproduce the specification from this chapter, but
the validity of the reproduction result must go through its own registration process.
Easily misread as: the system described in this chapter already exists and is available
for download (it does not exist; this chapter only guarantees the constructibility of the
specification).
Where the constructibility of the specification stops is worth marking honestly: this
chapter does not prescribe the concrete carrier of the rulebook registry (any append-only,
timestamped, publicly readable storage mechanism may serve; the framework does not
bind a technology choice); does not prescribe the computational organization of the
verification entry (a kernel-replay cluster, a compilation farm or the responder side of an
interactive proof are all legal); and does not give the implementation code of the static
check script (the shape of its check-item list is demonstrated by the sample clauses in the
appendix, and the implementation is an engineering matter). These three blanks are not
omissions but the boundary of the framework: for structures that are objects of governance,
this chapter gives clauses; for matters that are engineering choices, this chapter keeps
silent, and the silence is governed by the blank-keeping discipline of Chapter 3. The
boundary of silence and the map of its landing points each contribute half: the landing
point of each component on the ordinary mechanism of a mainstream formal system is
given in Chapter 7.
7
Carrier Mapping of the Minimal Model
This chapter instantiates the specification of Chapter 6 item by item onto the conventional
mechanisms of mainstream formalization systems. The instantiation is not a new construct
but the conventional use of existing mechanisms: registration records fall on versioned
metadata, predicates fall on decidable functions at the metaprogramming layer, and static
checks fall on syntax scans. The function of this chapter is to close the other half of
the statement of completeness of Chapter 6—the phrase “no principled obstacle” is here
redeemed as an itemized carrier list in which every entry has a name. This chapter still
belongs to the specification layer: a named carrier does not mean an instance has been
delivered; the existence of instances, before a third-party verifiable verification entry is
23

given, is registered as SUSPENDED according to the registration discipline of Statement
6 of Chapter 6.
Statement 1 (master table of carrier mapping).
[PROVED] The specification of
Chapter 6 is organized in four layers: data design, marking mechanism, flip trigger, and
permission isolation. This statement first gives the correspondence between data-layer com-
ponents and carrier mechanisms; the carriers of the two classes of components—marking
mechanism and flip trigger—are given by Statement 3 and Statement 2 respectively, and
the three together form the complete mapping, with none of the four classes of components
falling outside the map. The data-layer correspondences are as follows:
(i) Registration records →versioned metadata table. The carrier is a metadata file in
the same repository as the proof library (or the environment extension mechanism of the
formalization system, such as Lean’s attribute registry or Coq’s vernacular metadata).
Each record is one row, and the field types are restricted to three classes—strings, three-
valued enumerations, and pointers—which have no intersection with proof-term types.
(ii) Append-only history →append-only storage. The carrier is a log isomorphic to
the registration table of the rulebook: any modification generates a new row rather than
overwriting, and the write timestamp of a row is written by the storage mechanism rather
than supplied by the committer—the history field shares the same structural property as
the trust root.
(iii) Audit coordinates and obstacle list →structured fields within a record, the
coordinate field containing a protocol version pointer; the legitimacy of leaving it blank is
governed by the export discipline of Chapter 3, and the carrier layer only guarantees that
“blank” is a registrable value rather than a default.
Preserved meaning: every data requirement in the specification has a carrier of
determinate type, and there is no field for which “a new class of object must be invented
in order to register it”. Easily misread as: the carrier mapping introduces new constructs
outside Chapter 6 (it is merely a catalogue of conventional uses of existing mechanisms).
Statement 2 (decidability of the three-valued predicate). [PROVED] The flip predicate
of Statement 4 of Chapter 6 can be landed at the carrier layer as a total function: the
input is a certificate record together with a rulebook version number, and the output is
the three-valued enumeration {pass, fail, undecidable}. Its three computational branches
are each decidable—the check of version existence and freeze time point is a table lookup;
the check of fields and thresholds is pattern matching; the budget count is a monotone
accumulation that halts upon exceeding the bound. The predicate contains no unbounded
search internally, and hence is defined on the entire input space and is not a partial
function. Thus “a flip can only be triggered by a third-party verifiable output” acquires a
direct reading at the implementation layer: every occurrence of the triggering action is an
instance of writing the return value of this function.
Preserved meaning: the legitimacy of the predicate is not only a specification property
but a computational property of a decidable function; out-of-bounds input (an unfrozen
version) falls into the first branch of the pattern match and directly returns undecidable.
Easily misread as: the correctness of the predicate depends on the goodwill of the runtime
environment (it depends only on the three mechanical operations of table lookup, matching,
and counting).
Statement 3 (type-level reading of permission isolation). [PROVED] The three classes
of unfolded products of Statement 2 of Chapter 6 correspond at the carrier layer to three
type-level categories: metadata constants, type-level signatures, and task placeholders.
The scanner of the static check performs a type enumeration on the unfolded products
24

item by item, and any object whose type falls into the category of proof terms or definition
bodies is judged out of bounds—the criterion is a purely structural one, unrelated to the
macro’s naming, intent, or documentation; this irrelevance manifests at the carrier layer
as: the scanner reads only type signatures and reads no comment fields.
Preserved meaning: the boundary between the status layer and the object layer is at
the carrier layer an executable type scan, and the generation permissions on the two sides
of the boundary do not permeate each other. Easily misread as: isolation depends on the
maintainer’s self-discipline (self-discipline can be breached in good faith; type enumeration
cannot).
Statement 4 (self-governance of the checker). [PROVED] The version number and
freeze date of the static check script are registered together with the rulebook; the list
of check items executed by the script is Appendix H, and the list is re-frozen when the
rulebook is upgraded (Appendix H10). The reading at the carrier layer: the checker and
the checked object are governed by the same version, and every rejection by the checker
can be traced back to a violated clause—the checker itself is also within the registration
discipline, and there is no discretionary point outside the registration system.
Preserved meaning: the authority of the checker comes from frozen clauses rather
than from the implementer; the registration manner of a checker’s failure is clause failure,
not silent code modification. Easily misread as: passing the script proves legitimacy (the
script only judges whether clauses are violated, not whether the proposition is true—this
meaning has been declared in Appendix H, and here the same reading is given at the
carrier layer).
Statement 5 (redemption of the existence of the minimal model). [PROVED] The “no
principled obstacle” in the statement of completeness of Chapter 6 is redeemed in this
chapter as a list that can be checked item by item: every field has a carrier of determinate
type (Statement 1), every predicate has a decidable implementation (Statement 2), and
every check has a mechanical executor and a governed version (Statements 3 and 4). With
all three in place, the existence of the minimal model at the specification layer follows. The
registration status of the list itself is isomorphic to that of the static check item list: the
version and freeze date of the carrier mapping are registered together with the rulebook,
and an upgrade re-freezes it—the mapping table does not stand outside the registration
discipline. The boundary is marked honestly: every item of the list is a “conventional
use of conventional mechanisms” and involves no new theoretical construct; what the list
redeems is constructibility, not deliverability—according to the registration discipline of
Statement 6 of Chapter 6, any claim of the existence of a running instance is registered as
SUSPENDED before a third-party verifiable verification entry is given.
Preserved meaning: the realizability argument acquires its complete form at the
specification layer—named, typed, and with a decidable implementation, yet the delivery
claim is still suspended by its own discipline. Easily misread as: the carrier mapping
equals implementation delivery (it is the construction blueprint of the delivery, not the
delivery itself; between the blueprint and the delivery lies the registration item of the
verification entry).
8
Conclusion
This paper establishes a minimal framework for proof status: a three-valued state machine,
an explicit decision layer, auditable suspended entries, and protocolized cost estimates.
25

This chapter first fixes the component list of the framework, then calibrates the boundary
drawn by two theorems, and finally gives the execution order of the registration discipline.
Statement 1 (Framework overview). [PROVED]
The output of the framework is not a truth judgment, but a registration discipline.
The three-valued state machine separates “has neither positive certificate nor negative
certificate” from “any unproved proposition,” so that obstacle types can be classified; the
decision layer makes explicit the clause “who has the authority to determine that a record
constitutes a certificate”—only when the three requirements of ex-ante freeze, independent
verification entry, and separation of adjudication and registration are all present does the
status value have public semantics; audit dimensions and export discipline give suspended
entries comparable coordinates, and the legitimacy of a coordinate is equivalent to the
existence of a protocol; cost estimate constrains “resolution cost” to an accounting of
already written protocols, and the reliability of an interval is guaranteed by the existence
of a measurement entry. Dependencies among components are one-way: the decision
layer supports the state machine, export discipline supports coordinates, and coordinates
support estimates; if any link is absent, downstream components automatically lose their
grip. The carrier mapping (7) gives a conventional landing point in mainstream formal
systems for each component, so that “implementable” has an item-by-item name at the
specification level.
Preserved meaning: the four components of the framework are organized by one-way
dependencies, and reliability is transmitted downward along the dependency chain from
the decision layer. Easily misread as: the four components can be selected independently
and assembled according to scenario, with downstream components providing no guarantee
when upstream support is absent.
Statement 2 (Four sentences of registration discipline). [PROVED]
All discipline condenses into four executable sentences: no protocol, no coordinate—
the existence of a coordinate is equivalent to the existence of a protocol; no source, no
number—every item of a cost factor must attach to the measurement entry designated by
the rulebook; do not claim universal lower bounds—any freezing criterion can be pierced
by the ledger entry that cites it; status flips must be triggered by third-party verifiable
certificates—the sole driver of a status transition is the output of a verification entry.
Preserved meaning: each of the four sentences corresponds to a mechanically checkable
registration action, and not one depends on the estimator’s character or the reader’s
goodwill. Easily misread as: discipline is an advocated best practice whose violation incurs
only reputational loss; in fact, violations are mechanically rejected at the registration
layer by form and source checks.
Statement 3 (Boundary calibration of Theorem 1). [PROVED]
Theorem 1 shows that “undecidable” cannot be eliminated in resource-bounded adjudi-
cation. For every finite budget B, there exists a deterministic record of length at most
O(log B ·log log B) such that any correct deterministic re-verification algorithm within the
budget can only output undecidable. Suspension thereby acquires logical necessity rather
than merely engineering convenience—it is not a placeholder for work the system has
not yet finished, but one value inseparable from the logical closure of resource-bounded
adjudication.
Preserved meaning: the third value of the three-valued output is guaranteed by
arithmetic and is not eliminated by algorithmic improvement or budget increase. Easily
misread as: undecidable output can be eliminated once the budget is sufficiently large,
whereas every increase in budget is always overtaken by a still shorter extremal record; or
26

as: undecidable output can be manipulated and abused at will, whereas invoking it is
governed by export discipline and backfill detection.
Statement 4 (Boundary calibration of Theorem 2). [PROVED]
Theorem 2 shows that the information content of an estimate is exactly whether its
factors possess measurement entries designated by the rulebook. If the entries exist and
are distinct, interval arithmetic contains the true value in a provable way; if an entry is
missing, a self-reported number has no mathematical content—for any claimed interval,
there exists a value compatible with all self-reported records such that the true value
lies outside the interval by an arbitrary factor. There is no place here for a statistical
concept: containment is a set-theoretic property, and the reliability premise in auditable
form within the framework is the existence of a measurement entry, not any independence
assumption among declarants.
Preserved meaning: the reliability of a cost estimate is reduced to one registrable
structural fact—whether a measurement entry exists; if it exists there is content, if it is
missing there is zero information, with no intermediate state. Easily misread as: “source
independence” is needed to guarantee interval reliability, whereas this is unrelated to
statistics; or as: a self-reported number has partial information content so long as it has a
source, whereas without a designated entry there is no content, and a source is not an
entry.
Statement 5 (Boundary calibration of Theorem 3). [PROVED]
Theorem 3 shows that there is no freezable universal lower bound. Any computable
exclusion criterion at a freezing moment fails at least once on future verification events—
the self-referential construction is closed under any class containing the ledger pointer
clause, and one claiming universality cannot constructively exclude future channels. Cost
estimates thereby obtain their honest upper limit: they can account for already written
protocols, but cannot predict unwritten proofs.
Preserved meaning: the obstacle to a universal lower bound is arithmetic, and esti-
mation activity within the framework is confined to the side of “accounting for already
written protocols.” Easily misread as: the failure of a universal lower bound is a technical
forecasting error, whereas it is a provable constructive failure; or as: universality can be
restored by restricting the class of propositions, whereas the ledger pointer clause must
first be removed, and removing it amounts to abandoning the registration framework
itself.
Statement 6 (Positioning of the case). [PROVED]
The support given by the November 2026 case is concrete: the first timestamps
of the four standards precede the flip timestamps, and ex ante nature is guaranteed
by public records; the four gates each exclude one failure class, with mutually distinct
evidence forms; the flip took approximately one day and is compatible with the core
claims of the framework. The case verifies the channel, not the mathematical content; it
corroborates the concrete failure mechanism of Theorem 3, while the existence of Theorem
3 is independently guaranteed by diagonalization. The case also demonstrates the complete
application of the case-wise extraction rules: a replay-type protocol with no search, no
interaction, and no time lock, with coordinates having a structural source field by field.
Preserved meaning: all load-bearing facts of the case are attached to third-party
verifiable entries, and their evidential force is conditional on the continued third-party
verifiability of those entries. Easily misread as: the case verifies the correctness of the
proof content, which it does not, and which is not within the responsibility of this paper.
Statement 7 (Execution order). [PROVED]
27

The order of framework implementation is uniquely determined by the dependency
chain: first freeze the rulebook in the rulebook registry, then write the first explicit
verification protocol, extract coordinates with the protocol structure, generate estimates
with the coordinates and measurement entries, and trigger flips with verification outputs.
The order cannot be reversed—writing numbers first and finding sources later renders
the numbers invalid; flipping first and supplementing the rulebook later renders the flip
invalid. Rather than estimating when a suspended proposition will be solved, it is better
to write the first explicit verification protocol: whether the first protocol exists is the only
content in a suspended entry that can be changed at this moment.
Preserved meaning: the executable sequence of registration actions is given by the
framework dependency chain, and products of reversed order are judged invalid at the
registration layer. Easily misread as: the framework only constrains registration format,
while the order of actions is an implementation detail; in fact, products of reversed order
lose all registration qualification.
The final discipline is placed at the end because it constrains all the others: execution
of every clause above takes the decision layer of Section 2 as its premise—without a frozen
rulebook, “leaving blank” itself is only the registrar’s self-report; without an independent
verification entry, “VERIFIED” and “the registrar claims VERIFIED” are indistinguishable.
The decision layer is not the first chapter of the framework, but its first cause: it gives
the source of legitimacy for all remaining clauses, while its own source of legitimacy is
only one explicit trust root—the rulebook registry. The framework closes here: the trust
root is at the bottom, the state machine is in the middle, discipline is on top, and the last
sentence of discipline always points to the freezing action of the trust root.
Falsification and Correction Record
Original conjecture: the three audit dimensions k, r, and t could serve as a set of
universal coordinates, extracted impartially for all protocol types. Falsification: the
three coordinates each bind a different protocol structure: k binds the volume of the
witness search space, which is exactly what the hash bit length characterizes; r binds
the interaction structure, namely the number of rounds and the division of roles; t binds
the time lock, a waiting condition verifiable by an external clock. The reason all three
are measurable is that each corresponds to an identifiable structure in the protocol. By
contrast, the multi-kernel replay-type protocol actually used in the main text has neither
a search witness, nor interaction, nor a time lock: its credibility comes from the replay
consistency of multiple kernels on the same input, and its cost is characterized by the
number of replay steps, unrelated to the hash space. Identifying the hash bit length with
k amounts to placing a coordinate value on an object that lacks that structure, directly
violating the export discipline that coordinates must be extracted from protocol structure
and not assigned. The consequence is not merely a labeling error, but the degradation of
the three dimensions into labels tunable protocol by protocol: once assignment is allowed,
the same protocol can be given different values of k in different chapters, cross-protocol
monotonicity arguments immediately lose a common measurement baseline, and the
directionality of upper and lower bounds loses meaning as well. Asset conversion:
Chapter 3 sets “case-wise extraction rules” after export discipline, stipulating that the
non-search case takes effective description length, the replay case derives V from the
number of replay steps, and non-interaction and time lock take zero value only after
explicit declaration by the rulebook; zero value is no longer a default, but an item that
28

must be declared, and the declaration itself enters registration. The derivation sentence for
V in Chapter 4 is correspondingly rewritten as a derivation starting from the number of
replay steps, rather than a conversion starting from the hash parameter; the demonstration
in Appendix 8 is changed from assignment to extraction, showing step by step which
structure each of the three coordinates corresponds to on the same protocol, and how a
missing structure is registered by “declared zero value” rather than by “leaving blank.”
Original conjecture: treating “the certificate is judged to pass under the old rulebook”
as an automatic fact requiring no additional clause at the status layer. Falsification:
the revert rules of the state machine cover only two cases—re-verification failure and
output undecidable—while after a version upgrade there is no transition corresponding
to “whether existing certificates retain their original status.” This is a hole in the rule,
not a boundary case, because upgrading is the norm rather than the exception. More
troublesome is the mismatch between the two layers: the predicate layer already contains
a half-finished provision saying that the old predicate is undecidable for new certificates,
while the status layer does not take it up; thus the same certificate receives “undecidable”
in the predicate layer but still remains “pass” under the old criterion in the status layer,
and the two layers give different statuses for the same object. This inconsistency will not
be found by external review, because it does not appear as a contradiction, but as two
locally self-consistent conclusions; its cost is that the status reading is no longer unique,
and every downstream determination taking status as input loses a fixed input. Asset
conversion: Definition 4 sets a “version-mismatch clause,” stipulating that old entries
retain their original status without retroactive revocation, that all new re-verification is
executed under the current rulebook, and that when the two conclusions conflict the status
reverts to SUSPENDED with a double marker retained; the double marker must indicate
both the rulebook version and the entry number. The predicate specification in Chapter
6 thereby sets one linkage clause, so that the predicate layer and the status layer give the
same conclusion for a version mismatch; Appendix 8 and Definition 4 therefore form a
closed loop: “undecidable” at the predicate layer and “SUSPENDED” at the status layer
are stipulated as two projections of the same state, rather than two freely interpretable
independent judgments.
Original conjecture: the freeze of the rulebook can be stipulated by the rulebook
itself. Falsification: if the legitimacy of the rulebook still requires another rulebook to
determine it, regress is triggered: the legitimacy of the second rulebook requires a third,
the chain has no endpoint, and each link postpones rather than resolves the question “who
has the authority to determine it.” The main text only says “frozen before certificates
arrive,” without stipulating who freezes it, where it is frozen, or how it is publicized;
thus “frozen” becomes a factual statement that the parties can later ratify, rather than a
temporal fact that can be externally checked. Once time can be ratified by the parties,
the ex-ante form is quietly rewritten as an ex-post narrative, while the ex-ante form
is precisely the morphological premise on which all readings in this paper rest. Asset
conversion: Definition 2 sets an append-only, timestamped, publicly readable rulebook
registry as the sole legal freeze channel; the registry only appends and never overwrites,
and the timestamps of entries are written by the channel itself rather than provided by
submitters. The registry itself is not constrained by the rulebook: as the trust root it lies
outside the format, and its credibility is guaranteed by the two structural properties of
public readability and immutability, not by any clause. This is isomorphic to the status
of an independent lower-bound certificate: what is inside the format cannot vouch for
the format itself, and the guarantee must come from outside the format. The freeze date
29

in Appendix 8 is correspondingly changed to point to a rulebook registry entry number,
making “frozen” a temporal fact that third parties can check by number, rather than a
mere declaration.
Original conjecture: the length upper bound “2 log B plus a constant” can be read
directly from the derivation of O(log B · log log B). Falsification: after substituting the
transition-table length, the resulting order of magnitude contains a factor of log log B, and
an order of magnitude containing an undetermined factor cannot yield a linear coefficient;
a linear coefficient can only be obtained from a lower bound independent of the order
of magnitude. To obtain the linear coefficient, one must invoke the exponential lower
bound of the busy beaver function: the Rado standard construction gives BB(m) ≥2cm
with c an absolute constant, and combining this with the logarithmic relation of the table
length eliminates the log log B factor. The main text wrote this step as an assertion. The
difference between an assertion and a derivation is that an assertion gives a conclusion
available for citation, while a derivation gives a path that can be reviewed; the former
breaks at the first place where a coefficient is needed when reviewed. The three-tier table
in Appendix 8 is only an instantiation—it gives numerical values under several concrete n
and does not constitute a proof that the lower bound holds for arbitrary B; treating it as a
proof is substituting instances for a universal statement. Asset conversion: the proof of
Theorem 1 incorporates three explicit steps: cite the Rado standard construction to give
BB(m) ≥2cm; derive the required linear upper bound from log2 B ≥c(n −1); and cover
the small-budget end with the known records S(5) and S(6), so that the conclusion lands
at the finite end rather than holding only at the large-B end. Appendix 8 adds a column
“basis for taking n minimal,” stating tier by tier which of the above steps the basis of that
n comes from, upgrading the table from a numerical display to an instantiation of the
proof. The necessity of this step is not aesthetic: whether the coefficient is fixed directly
determines whether the later intersection with the verification cost curve exists, and an
upper bound with an undetermined coefficient cannot support any intersection-point
assertion. The rectification in this record has been settled in the first step of the proof of
Theorem 1 and in Appendix 8: the doubling construction gives BB(m) ≥2⌊m/2⌋, with
c = 1/2 the direct reading of the construction; the linear form “2 log2 B plus a constant”
is fulfilled tier by tier by explicit records over the budget interval in which n is bounded,
while outside the interval one retreats to the order-of-magnitude statement.
Original conjecture: “if the set of future verification events is enumerable, then the
halting problem is solvable” is a usable reduction. Falsification: enumerating the set of
verification events gives at most a semidecision of the halting problem. If the machine
does not halt, the corresponding event never arrives, the enumeration process keeps
waiting, and failing to receive the event does not constitute a contradiction, only a state
of “not yet decided”; a proof of undecidability requires full decision, not semidecision.
Therefore this reduction is invalid: it mistook a semidecision for a decision. Two things
must be distinguished: the conclusion itself—that excluding future channels ex ante leads
to self-contradiction—holds, and its holding does not rely on this reduction; what is
falsified is the path supporting it. The path being too strong means that it borrows the
undecidability of the halting problem where it is not needed, and once reviewed it breaks
at exactly this point, while the conclusion gains no additional strength on that account.
Asset conversion: Chapter 4 replaces the halting reduction with a diagonalization
argument isomorphic to the clauses of this paper: suppose that at some frozen moment
there exists a computable exclusion criterion; construct a ledger pointer channel that
cites this criterion in the future. The legitimacy of the channel is judged by the criterion
30

itself, and the criterion necessarily fails at least once when judging this channel—it either
wrongly excludes a legal channel or wrongly admits an illegal channel, and both are
failures of the criterion. Hence there is no frozen-time exclusion criterion valid for all
future channels. This argument uses only the two premises “the criterion is computable”
and “the channel can cite the criterion,” is isomorphic to the freezing and citation clauses
of this paper, and borrows no conclusion of the halting problem. Dimension difficulty
and the concrete case are correspondingly demoted to corroboration: they show that
the channel is indeed cited in practice, but bear no proof responsibility. The conclusion
chapter is correspondingly changed to a conditional formulation: under the premise that
the registry and citation clauses hold, future channels cannot be excluded by a computable
criterion at a frozen time; beyond that premise, this paper makes no claim.
Original conjecture: “implementability” takes the negative declaration “no principled
obstacle” as a sufficient form, and the statement of completeness stops at “no principled
obstacle exists.” Falsification: by the registration discipline of this paper, any existence
claim should be registered as SUSPENDED before a re-verifiable entry is given; “no
principled obstacle” is a negative declaration without a name—it denies obstacles, but
does not give even one component landing point that can be checked by name. Its situation
is isomorphic to the self-reported estimate it criticizes: the reader is asked to trust a
negative sentence for which no registration entry exists. This is not a rhetorical problem
but a discipline problem: the decision layer requires explicit clauses, the registration
layer requires named entries, and the coordinate layer requires extractable sources—only
if an existence claim at the implementation layer remains a negative sentence does the
framework retain an exemption at precisely the place where it most stresses explicitness.
Asset conversion: add Chapter 7, exchanging “no principled obstacle” for an item-by-
item named carrier list—every field has a carrier of a determined type, every predicate has
a decidable implementation, and every check has a mechanical executor and a governed
version; the list itself freezes and upgrades with the rulebook, is isomorphic to the list
of static check items, and does not lie outside the registration discipline. The boundary
remains unchanged: the list cashes constructibility rather than deliverability, and the
existence of a running instance remains registered as SUSPENDED before a re-verifiable
entry is given—between auditable honesty and deliverable implementation still lies the
registration discipline itself.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Goldwasser, Shafi, Silvio Micali, and Charles Rackoff. “The Knowledge Complexity of
Interactive Proof Systems.” SIAM Journal on Computing 18, no. 1 (1989): 186–208.
31

[2] Boneh, Dan, Joseph Bonneau, Benedikt Bünz, and Ben Fisch. “Verifiable Delay
Functions.” In Advances in Cryptology—CRYPTO 2018, edited by Hovav Shacham
and Alexandra Boldyreva, 757–788. Cham: Springer, 2018.
[3] Lean FRO and Mathlib Initiative. “Lean Verification of the Riemann Hypothesis:
Joint Statement.” Electronic statement, November 2026.
[4] Baan, Matthias, Jasmin Blanchette, Cezary Kaliszyk, Floris van Doorn, and Freek
Wiedijk. “The Lean Mathematical Library.” In Proceedings of the 9th ACM
SIGPLAN International Conference on Certified Programs and Proofs, 367–381. New
York: Association for Computing Machinery, 2020.
[5] Rado, Tibor. “On Non-Computable Functions.” Bell System Technical Journal 41,
no. 3 (1962): 877–884.
[6] Hales, Thomas, Mark Adams, Gertrud Bauer, et al. “A Formal Proof of the Kepler
Conjecture.” Forum of Mathematics, Pi 5 (2017): e2.
[7] Gonthier, Georges. “Formal Proof—The Four-Color Theorem.” Notices of the
American Mathematical Society 55, no. 11 (2008): 1382–1393.
[8] Moore, Ramon E. Interval Analysis. Englewood Cliffs, NJ: Prentice-Hall, 1966.
[9] Wiedijk, Freek, ed. The Seventeen Provers of the World. Lecture Notes in Artificial
Intelligence 3600. Berlin: Springer, 2006.
[10] Li, Ming, and Paul M. B. Vitányi. An Introduction to Kolmogorov Complexity and
Its Applications. 3rd ed. New York: Springer, 2008.
[11] Soare, Robert I. Recursively Enumerable Sets and Degrees. Berlin: Springer, 1987.
[12] Buzzard, Kevin. “The Xena Project: Four Criteria for Formal Verification.” Blog
post, November 12, 2026.
[13] Brady, Allen H. “The Determination of the Value of Rado’s Noncomputable Function
Σ(k) for Four-State Turing Machines.” Mathematics of Computation 40, no. 162
(1983): 647–665.
[14] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 1; Millennium Problems
under Three-Layer Review: Criterion Operationalisation, Jurisdictional
Adjudication, and Conditions for Lifting Suspension” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24519634.
[15] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 2; Grammar
Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability
Constraints” Zenodo, 2026. https://doi.org/10.5281/zenodo.24519720.
[16] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 3; Joint Suspension of
Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction” Zenodo, 2026. https://doi.org/10.5281/zenodo.24519825.
32

[17] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 4; The Physical Status of
Nondeterminism: Quantifier Semantics, Resource Criteria, and the
Model-Dependence of Complexity-Class Reconstruction” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546549.
[18] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 5; The Exchange Rate of
Truncation: The Arithmetic Hierarchy of Limit Decidability and
Convergence-Modulus Certificates” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546640.
[19] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 6; The Arithmetic Status
of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs: From
Predicate Separation to Reading-Bandwidth Rigidity” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24546785.
[20] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 7; Computable Zeta
Function and Zero Enumeration: Certified Computation, Completeness of the
Refutation Channel, and the Trivialization of Measure-Theoretic Characterizations”
Zenodo, 2026. https://doi.org/10.5281/zenodo.24549859.
[21] Zhou, Changzheng, and Zhou Ziqing. “Semantic Grounding 8; The Limits of Finite
Verification: One-Sided Channels, Tail Violations, and Error Closure” Zenodo, 2026.
https://doi.org/10.5281/zenodo.24551994.
Appendix A. Sample Rulebook
Rulebook R_v1, frozen registration entry RB-2026-11-23-01, version v1, registrar and
executor not identical. Applicable proposition: φ. The clauses are as follows.
(i) Field requirements: the certificate must contain the hash of the declaration body,
the version list of the dependency libraries, and a pointer to the build script.
(ii) Verification entry: a multi-kernel replay cluster, whose invocation is given in the
appendix page of this rulebook; the executor of this entry is not concurrently held by the
registrar.
(iii) Three-valued output thresholds and cost declaration: if all declarations are replayed
by two independent kernels and pass the axiom scan →pass; if any declaration fails replay
or the scan finds non-standard axioms →fail; if the total number of replay steps exceeds
106 or the cluster is unavailable →undecidable. This clause also declares the protocol
form: this protocol is non-interactive, has no time lock, and the replay input volume is
given by the metering record of entry M1.
(iv) Static check: the list of static check items for out-of-bounds macro expansion
products is given in Appendix H; the check script version and the freeze date are frozen
together with this rulebook.
(v) Version upgrade and mismatch handling: after an upgrade, old entries keep
their original status and are not retroactively revoked; new re-verifications are always
executed according to the current rulebook; when the two conclusions conflict, revert to
SUSPENDED and retain both history markers, and the dual markers must simultaneously
33

indicate the rulebook version and the entry number on which they are based. This
clause makes the state layer and the predicate layer give the same conclusion for version
mismatch.
Extraction demonstration (extract item by item according to the export discipline of
Section 3, without assignment): k is taken as the effective description length of the object
under verification —— this protocol is of the multi-kernel replay type, with no witness
search space available for search, so k is determined by the effective description length of
the replay object under the designated entry, and is not identified by the bit length of the
declaration body hash; V is derived from the cost declaration of clause (iii), taken as the
replay input volume in units of bit, whose source is recorded as the metering output of
entry M1; the zero values of r and t are not default blanks, but the extraction result after
clause (iii) explicitly declares non-interactivity and no time lock, and the declaration time
must be earlier than the time the certificate first arrives, so the zero values are likewise
subject to the backfill detection constraint of Appendix H8. The three items are registered
together with the clause numbers on which they are based.
Statement A-1 (registration status of zero values) [PROVED] r = 0 and t = 0 are
extraction results with clause numbers and declaration times, and differ from blanks; a
blank indicates that the coordinate has not yet been extracted, whereas a zero value
indicates that the coordinate has been extracted and takes the value zero.
Preserved meaning: a zero value is a registered fact, whose legitimacy is guaranteed
by the backfill detection of the declaration time. / Easily misread as: a zero value equals
the nonexistence of the item, and hence need not be registered; without registration it
is impossible to distinguish “extracted as zero” from “not yet extracted”, and the ledger
entries thereby lose comparability.
Appendix B. Ledger Entry Template
Two kinds of ideal entries and four kinds of boundary entries are given in Appendix 8.
The coordinate fields of both kinds of entries must specify the protocol version: coordinate
values depend on the version of the rulebook that produced them, and coordinates lacking
a version are not comparable.
Table 1: Phase and entry
Phase
Entry
Before flip
{status: SUSPENDED; coordinates: left blank; protocol version: pending; obstacle list: channel form
unknown}
After flip
{status: VERIFIED; certificate entry: source pointer and submission hash; protocol version: R_v1
(registration table entry RB-2026-11-23-01)}
The two lines of the history field coexist; any rewriting must record the identity of
the writer in the history field. If the re-verification output turns into undecidable, the
status turns to SUSPENDED, and the history retains the marker “previously passed, later
undecidable”, distinguished from “never passed”.
Theorem 8.1 (Statement B-1 (completeness of status transition)). [PROVED, as a
derivation result of Definition 4] After the version-mismatch clause takes effect, any
certificate falls, under all four cases (pass, failure, undecidable, version conflict), into a
unique status, and the status layer and the predicate layer give the same conclusion for
the same certificate.
34

Preserved meaning: the status reading is unique, and hence can serve as a determinate
input for downstream adjudication. / Easily misread as: uniqueness means the criterion
is sufficient; it only guarantees that the same state of affairs is not interpreted separately
by the two layers.
Appendix C. Interval Composition and Degeneracy
Rules
For factor intervals [a−, a+] and [b−, b+]: the endpoints of sums and differences are
combined term by term; the endpoints of products and quotients are combined by taking
minima and maxima; composite expressions are evaluated layer by layer from the inside
outward. If the width of the output interval exceeds X times its median (X being frozen
in the rulebook) →output “order of magnitude unknown”. The source of each factor must
be designated in the rulebook and produced through the designated entry; self-reported
values are annotated as “source = self-reported”, must not enter the main estimate, and
are listed only as sensitivity upper bounds.
Proposition 8.2 (C-1 (Zero-information character of self-reported factors)). Assume that
self-reporting does not restrict the value space. A self-reported value merely records that
the registrar declared a certain value; it does not restrict the value space of that factor,
and therefore imposes no constraint on the main estimate. Any contraction of the interval
thereby produced is invalid; it can serve only as a conditional upper bound of the form “if
this value holds”.
Preserved meaning: Source independence is an equivalent condition for the reliability
of an estimate, not an additional requirement.
Easily misread as: A self-reported value is accepted provided it is close to the
measured value; whether it is close is itself determined by the measurement entry, not by
the content of the self-report.
Appendix D. Detailed Length Accounting for Theorem 1
Encoding of the record c: the transition table of an n-state, 2-symbol Turing machine
contains 2n entries, each consisting of a next state, a written symbol, and a move direction,
with length ⌈log2 n⌉+ 2 bits; hence the table length is L(n) = 2n(⌈log2 n⌉+ 2), while the
claimed overhead of the statement “this machine halts” is a constant number of bits. The
only correctness-relevant behaviour of the re-verification algorithm A within the budget is
to simulate M for at most B steps; if the halting time of M exceeds B, the simulation
witnesses neither halting nor non-halting, and under the correctness constraint the unique
legal output is undecidable.
Lower-bound basis for n. By the explicit construction in the first step of the proof of
Theorem 1, the busy beaver function satisfies BB(m) ≥2⌊m/2⌋, so the minimal number of
states for which the record can cover the budget B satisfies n ≤2⌈log2 B⌉+2; substituting
into L(n) gives L ≤(4⌈log2 B⌉+ 4)(⌈log2(2⌈log2 B⌉+ 2)⌉+ 2), that is, in the general case
the order of magnitude of L is log B multiplied by log log B. The linear form “2 log2 B
plus a constant” cannot be read off from this order of magnitude; it is an independent
bound, realised by an explicit record only within budget intervals where n is bounded.
35

Side-by-side comparison for three budget tiers. Fix notation first: the busy beaver
function family has two commonly used members, S(m) denoting the maximum halting
steps and Σ(m) denoting the maximum number of 1s written upon halting; in this paper
BB always refers to the former, and the two functions are distinct members of the family,
so their annotations must be registered separately. Fill in row by row according to known
records: BB(4) = 107 [13] and BB(5) = 47,176,870 are proved exact values (the latter
verified by a 2024 Coq formalisation); the true value of BB(6) is undetermined, with two
registered lower bounds listed side by side—the earlier 1036534 and the 10 ↑↑15 magnitude
lower bound proposed in 2022; both hold, the stronger one is taken as the basis, and no
true value is claimed. The margin column takes L(n) −2⌈log2 B⌉: a positive value means
the record is longer than the linear upper bound, and a negative value means the record
is shorter than the upper bound (in which case the upper bound holds with margin).
Table 2: Length accounting for three budget tiers: the registered values that fix the minimal n,
the resulting table length L(n), and the margin against the linear upper bound 2⌈log2 B⌉
Budget
B
Minimal
n
Basis for the minimal n
Table length
L(n)
2⌈log2 B⌉
Margin
106
5
BB(4) = 107 < 106 ≤BB(5) =
47,176,870
50
40
+10
1012
6
BB(5) = 47,176,870 < 1012 ≤BB(6),
registered lower bound
60
80
−20
1018
6
Same as above: 1018 is far below the
registered lower bound for BB(6)
60
120
−60
Reading: a deterministic record of length about 50 bits suffices to make the unique
legal output of a re-verification algorithm with budget 106 steps, under the correctness
constraint, undecidable; all three tiers give explicit records, which are deterministic objects,
not merely existential arguments. The reading of Corollary 1 follows the same table:
there is no computable g such that all certificates of length ≤n are decidable within
budget g(n); see the proof of Corollary 1—for any candidate g, taking n according to the
construction in Corollary 1 so that BB(n) exceeds g(ℓ(n)) yields a deterministic record
of length ℓ(n) that is undecidable within budget g(ℓ(n)); the three tiers in this table are
instantiations of that general construction at three fixed budgets, not the proof itself.
Statement D-1 (two segments of the length ledger) [PROVED] For all budgets B not
exceeding the registered lower bound of BB(6), there exists a deterministic record of
length at most 2 log2 B + 60; for general B, the record length has only an upper bound of
order log B multiplied by log log B, and the linear coefficient cannot be read off from that
order of magnitude.
Preserved meaning: the linear form is realised by explicit records within budget
intervals where n is bounded, and reverts to a magnitude statement outside those intervals.
/ Easily misread as: the magnitude bound implies the linear bound; the magnitude only
gives the shape of growth, not the coefficient, and a bound with undetermined coefficient
cannot support any crossing-point assertion.
Appendix E. Sample Ledger Boundary Entry
Corresponding to Definition 4 of Section 2, the backfill detection clause of Section 3, and
the adjudication-independence clause of Definition 2. One entry for each of the four cases.
36

Table 3: Sample ledger boundary entries
Number
Case
Entry content
E1
Previously passed, later
undecidable
{status: SUSPENDED; history marker: previously passed, later
undecidable; obstacle list: verification entry currently unavailable;
coordinates: retain version at the time of the flip, marked “dependent on
historical protocol”}
E2
Backfilled registration
{coordinate version timestamp: 2026-11-25; timestamp of first arrival of
the corresponding certificate: 2026-11-20; marker: backfilled registration;
disposition: excluded from comparison, coordinates returned blank}
E3
Absence of adjudication
independence
{status: SUSPENDED; marker: adjudicator = registrar; note:
adjudication independence absent, this entry does not satisfy third-party
verifiability}
E4
Assignment before freeze
{coordinate assignment time: before rulebook freeze; disposition:
coordinates voided, returned blank; note: freely assigned coordinates
masquerade as quantitative content, leaving them blank is an honest
signal}
The “dependent on historical protocol” mark on E1 acquires state-machine-level
grounding once the version-mismatch clause takes effect: old entries retain their original
status, but their coordinates are no longer comparable with the current version, hence the
mark rather than revocation.
Appendix F. Numerical Example of Interval
Composition
All numerical values in this section come from the machine check of the present paper
(self-certification), registered as “machine check of the present paper (self-certification)”
and not passed off as an external adjudication; their nature is an arithmetic re-computation
of constructed examples and does not constitute a theorem constant.
Example 1 (reliable case: walking through the first half of Theorem 2). The frozen
protocol gives V ∈[2.0, 2.6] × 109 bit (median 2.3, wV = 0.26), ρ ∈[1.8, 2.2] × 109
bit/s (median 2.0, wρ = 0.20), Tlock = 0, both factors produced through the rulebook-
designated entries M1 and M2. Interval arithmetic: V/ρ ∈[2.0/2.2, 2.6/1.8] = [0.91, 1.44]
s, output I = [0.91, 1.44] s. Set the true values V0 = 2.3 × 109, ρ0 = 2.0 × 109; then
T0 = 1.15 s ∈I, and containment holds. The declared error bound of the point estimate
bT = 1.15 s, according to the declaration field of Theorem 2, is wV + wρ + wT = 0.46
(Tlock is identically zero, hence wT = 0); in addition, this example computes by the
conservative convention including the product term wV + wρ + wV · wρ ≈0.51, and both
conventions are registered in parallel: the former is the declaration field of the theorem,
the latter is the conservative computed value. The actual maximum relative deviation
is max(1.44 −1.15, 1.15 −0.91)/1.15 = 0.29/1.15 ≈0.25, and both conventions hold
with margin. Ledger entry: {main estimate output: I = [0.91, 1.44] s; source of V :
rulebook-designated measurement entry M1; source of ρ: rulebook-designated entry M2}.
Example 2 (self-reported degradation: walking through the construction of the second
half of Theorem 2).
The same protocol, with ρ changed to self-reported 2.0 × 109
bit/s, declared interval J = [1.0, 1.5] s.
Take any target M = 106 s and construct
bρ = V0/(M −Tlock) = 2.3 × 109/106 = 2.3 × 103 bit/s; then V0/bρ + Tlock = M. A
self-reported record declares only some value and does not restrict the value space, so this
construction is compatible with all self-reported records; J is pushed about 8.7×105 times
beyond its exterior (measured against the point estimate 1.15 s as baseline), and cannot
37

be refuted by self-reported data. The sensitivity upper bound is computed separately:
T ≤V +/ρ0 = 2.6×109/2.0×109 = 1.3 s, where the denominator is the self-reported value
ρ0 rather than the constructed value bρ, so this bound is valid only when the self-reported
value holds, and must not be mixed with the construction characterized by bρ; if bρ is
mistakenly used, one obtains V +/bρ ≈1.13 × 106 s, differing from 1.3 s by six orders of
magnitude, and the two belong to different denominators and are not interchangeable.
Ledger entry: {ρ: 2.0 × 109 bit/s, annotation: source = self-reported, must not enter
the main estimate; sensitivity upper bound: T ≤V +/ρ0 = 1.3 s, valid only when the
self-reported value holds; main estimate output: output rejected}.
Example 3 (X-fold degradation rule). ρ ∈[0.5, 4.0] × 109 bit/s, median 2.25, width 3.5,
relative width 3.5/2.25 ≈1.56. When the rulebook freezes X = 0.5, 1.56 > 0.5, and the
output degrades to “order of magnitude unknown”, with no point value or interval report.
Remark 8.3 (Statement F-1 (arithmetic status of the examples) [MEASURED). ] The
endpoints, medians and relative deviations of all three examples have been re-computed by
the machine check of the present paper: in Example 1 the declared error bound 0.46 and
the conservative computation 0.51 both hold, with maximum relative deviation 0.25; in
Example 2 the sensitivity upper bound 1.3 s has ρ0 as denominator, and the constructed
displacement of 8.7 × 105 times is measured against the point estimate as baseline; in
Example 3 the relative width 1.56 exceeds the frozen 0.5. The above is evidence, not
theorem.
Preserved meaning: the examples display the output forms of interval composition in
the reliable, self-reported and over-wide cases. Easily misread as: 1.3 s and 1.13 × 106
s are two estimates of the same quantity; the two denominators differ, the former is a
conditional upper bound when the self-reported value holds, the latter is the magnitude
of uncertainty characterized by the construction.
Proposition 8.4 (Statement F-2 (constructive force of the self-reported example)
[PROVED, on the condition that self-reporting does not restrict the value space). ] For any
target M, there exists bρ compatible with all self-reported records such that V0/bρ+Tlock = M,
hence a self-reported interval can be pushed arbitrarily far away without being refutable.
Preserved meaning: the degradation of a self-reported factor is not insufficient precision
but missing constraints. Easily misread as: the self-reported value is inaccurate; accuracy
or inaccuracy does not change the conclusion, and even if the self-reported value happens
to be the true value, its constraint on the value space is still zero.
Appendix G. Registration Table of Case Verification
Entries
This table is append-only, current as of 2026-11-23. All factual content of the case is
conditional fact; the table itself is the registration form that discharges this condition. If
the G1 pointer fails, Section 5 as a whole is downgraded to SUSPENDED and this table
is written back. Source registrations uniformly record “external pointer”, listed separately
from “machine check of this paper (self-verification)” and never mixed.
38

Table 4: Registration table of case verification entries (appendix-style, as of 2026-11-23)
No.
Registration item
Content
Status
G1
Source pointer
URL of reference [3] of
Section 5
Registered, sustained under external verification
G2
Repository commit
hash
——
Temporarily missing. Registration trigger condition:
register once the hash can be directly located on the G1
page or its associated public repository; upon
registration this row is retained, not deleted
G3
Freeze time point
of the four criteria
ex-ante freeze / ex-post
summary, choose one
Adjudicated as ex-ante freeze: the first public timestamp
of the standard, 2026-11-12, precedes the flip timestamp
2026-11-21; the comparison method follows the detailed
implementing rules of clause (iii) of R_v1; the
comparison record is frozen with this table; upon
adjudication the reservation clause of Section 5 is lifted
G4
Pre-flip entry
{status: SUSPENDED;
coordinates: left blank;
protocol version: to be
determined; obstacle list:
channel form unknown}
Registered
G5
Post-flip entry
{status: VERIFIED;
certificate entry: G1 pointer +
G2 hash; protocol version:
R_v1}
While G2 is missing, the certificate entry field is
registered as “pending hash completion”; the flip fact
stands independently; the parsability note remains to be
supplied
G6
Self-annotation of
argumentative
force
This section depends on the
re-verifiability of the G1 entry
Registered
Proposition 8.5 (Registration status of the case; PROVED, as a registration contract).
The adjudication of G3 lifts the reservation clause of Section 5; the temporary absence of
G2 affects only the parsability note of the certificate entry, not the flip fact itself; the two
statuses do not substitute for each other.
Preserved meaning. The discharge of conditional facts is written as a checkable
timestamp comparison, not an ex-post declaration.
Easily misread as. That the adjudication of G3 as ex-ante freeze means the case
supports some conclusion; it only lifts the reservation clause, and the conclusion must
still be borne by the construction in the main text.
Appendix H. Checklist of Static Checks
This corresponds to Section 6: “Out-of-bounds is accepted only via the static check
script as the acceptance condition, and the checklist of check items itself is entered
into the rulebook.” The script version and freeze date are registered with Rv1 under
RB-2026-11-23-01.
39

Table 5: Checklist of static checks
No.
Check item
Decision condition / Failure handling
H1
Object types of the
macro-expansion product
Contains only the three classes of state labels, certificate channel type
signatures, and verification task placeholders; if the expansion product
contains any other object →reject.
H2
Out-of-bounds proof items and
definition bodies
The expansion product contains a proposition proof item or a definition
body; judged immediately as out of bounds, reject.
H3
Frozen version reference
The three-valued executable predicate references a frozen rulebook version
number; if the version number is absent or references an unfrozen version
→output undecidable.
H4
Rulebook upgrade linkage
After an upgrade, the old predicate outputs undecidable for a new
certificate; if the old predicate outputs pass or fail for a new certificate →
reject.
H5
Writer identity
Single-point writing records the writer identity in the history field; if
missing →register as suspended with a marker.
H6
Adjudication independence
marker
When the adjudicator = the registrar, the marker is present; if the marker
is absent while the adjudicator is in fact the registrar →handle per
Appendix E3.
H7
Coordinate provenance
Each coordinate is extractable from a rulebook-designated field; a zero
value must carry the declaration clause number and timestamp; free
assignment or a missing provenance field →void the coordinate and return
it blank (Appendix E4).
H8
Backfill detection
Both the coordinate version timestamp and the zero-value declaration
timestamp are no later than the first-arrival timestamp of the
corresponding certificate; violation →mark as “backfilled registration” and
exclude from comparison.
H9
Invalidation protocol marker
Estimates attached to an upgraded or voided protocol carry a marker; if the
marker is missing →the estimate may not participate in comparison.
H10
Self-registration of the check
script
The script version number and freeze date are queryable in the rulebook; if
not queryable →all check results are downgraded to untrusted.
Statement H-1 (Closure of check items and clauses) [proved] H4 aligns with the
version-mismatch clause, H7 aligns with the export discipline, H8 aligns with the backfill
detection clause, and H10 aligns with the rulebook registration table. These four alignments
ensure that every failure of a static check traces back to a violated clause rather than to
an act of free discretion.
Preserved meaning: Rejection is the automatic consequence of a clause, not the
judgment of the checker. / Easily misread as: passing the check script constitutes proof
of legitimacy; the script only adjudicates whether a clause has been violated, not whether
a proposition is true.
40

Appendix I. Index of Terms and Clauses
Table 6: Index of terms and clauses
Term / Clause
Location of definition
Main locations of
use
Appendix example
Three-valued verification status
Definition 1
throughout
B, E
Rulebook and decision layer
Definition 2
Sections 2, 4, 6
A
Rulebook registration table
Definition 2
Sections 2, 6
A, G
Certificate and conversion
Definition 3
Section 2
B
Revert
Definition 4
Sections 2, 6
E1
Version-mismatch clause
Definition 4
Sections 2, 6
A (v), H4
Rewrite authority
Definition 5
Section 2
B
Irremovability of the third output
Theorem 1
Section 2
D
Gap between small records and large budgets
Corollary 1
Sections 2, 4
D
Three audit dimensions (k, r, t)
Section 3
Sections 3, 4
A
Export discipline
Section 3
Sections 3, 6
E4, H7
Zero-value declaration
Section 3
Section 3
A, H7
Backfill detection
Section 3
Section 3
E2, H8
No-duplication, no-omission clause
Section 3
Section 3
A
Admissible form of cost estimate T ≈V/ρ + Tlock
Section 4
Section 4
F
Reliability of estimate equivalent to source
independence
Theorem 2
Section 4
F
X-fold degradation rule
Section 4, Appendix C
Section 4
F, worked example 3
Zero informativeness of self-reported factors
second half of Theorem 2
Section 4
F, worked example 2
Prohibition of universal lower bounds
Section 4
Sections 4, 5
D
Suspension-marker macro and out-of-bounds
Section 6
Section 6
H1, H2
Conditional case verification entry
Section 5
Section 5
G
Carrier mapping of the minimal model
Section 7
Sections 6, 8
—
Statement I-1 (coverage of the index) [PROVED, as a format contract]. The clauses and
symbols listed in the above table cover every reference in Sections 2 to 7; no use occurs at
a location lacking a definition, and no clause has a definition without a location of use.
Preserved meaning: the single designation of each term is closed within the whole
text. / Easily misread as: the index guarantees that the clauses are mutually independent;
what it guarantees is uniqueness of designation, while the direction of dependence among
clauses must still be borne by the order of definitions in the main text.
41
