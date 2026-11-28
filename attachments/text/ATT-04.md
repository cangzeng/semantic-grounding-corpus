Semantic Grounding 4; The Physical Status of
Nondeterminism: Quantifier Semantics, Resource
Criteria, and the Model-Dependence of
Complexity-Class Reconstruction
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 26, 2026
Abstract
This paper addresses a class of criticisms directed at the foundational formulation
of the P versus NP problem: a nondeterministic Turing machine branches into
multiple configurations at every step and its computation tree expands exponentially,
which is physically impossible; hence the problem rests upon a nonphysical model.
The argument of this paper proceeds in four layers.
In the first layer, this criticism is decomposed into a definitional layer and a
resource layer, which are assessed separately. The failure of the definitional layer
lies in misinterpreting the existential quantifier in the metalanguage as an execution
event: the acceptance condition of a nondeterministic Turing machine is “there
exists an accepting path”, and the verification characterization of NP contains only
one deterministic verifier together with a quantified witness; the quantifier needs
to be satisfied, not executed, just as mathematical induction need not be carried
out term by term. The failure of the resource layer takes a different form: its
strong version—“why the search for an NP witness is not physically free”—is exactly
equivalent to the physical version of the P versus NP problem, and therefore cannot
be used to refute the formulation of NP, otherwise the reasoning becomes circular.
In the second layer, two substantive theorems are presented. The first is the
Criterion Independence Theorem: any criticism whose only substantive premise
is “free search is physically impossible”, if this premise is equivalent to P̸ = NP,
then such a criticism cannot establish its conclusion independently of the pending
problem. The second is the Constant Encoding Theorem: under a formalization
that permits real constants of unbounded precision to be read out at unit cost, all
languages can be decided in polynomial steps; hence writing “physically realizable”
into the definition of a class does not necessarily cause degeneracy, and degeneracy is
a direct consequence of a particular choice of formalization, rather than a semantic
consequence of the adjective “physical”. Both theorems are proved and registered
under the three-family tag methodology.
In the third layer, the hierarchical framework of the entire paper is established.
Propositions are divided into three levels: L1 denotes empirical physical propositions,
L2 denotes model-formal propositions, and L3 denotes class-membership propositions.
There is no direct logical passage from L1 to L3, which must go through bridging
1

hypotheses. The free-search proposition is accordingly split into the empirical reading
QL1 and the model reading QL2; the two branches of the Criterion Independence
Theorem thus receive a unified explanation—the former has no logical passage,
while the latter is a restatement of the pending proposition. The proper location of
physical constraints then becomes clear: they constrain implementation cost, not
class membership. This framework and the domain consensus class are marked
programmatic according to the methodology; the bibliographic counts and fact-
checking involved in the text are marked as measurement, which are evidence, not
a theorem.
In the fourth layer, the true meaning of degeneracy is clarified. Under the
standard Turing-simulable formalization, the physically reconstructed class coincides
with the original class; under the unbounded-precision real-number formalization,
the physically decidable class equals the class of all languages. The juxtaposition of
these two theorems constitutes an incomparability result: the same statement yields
different extensions under two bridging hypotheses, so the question “whether the
reconstruction degenerates” has no answer independent of the choice of formalization.
What genuinely changes the complexity landscape is the computational model itself:
the quantum model gives BQP, whose power comes from unitary evolution as a new
L2 resource, rather than from the L1 predicate “physically realizable”; the relation
between BQP and NP remains an open problem. The bibliographic precedents
of the encoding–decoding construction and the original stratification of this paper
have been registered in parallel in Appendix H.
This paper does not assert the truth value of P versus NP, nor does it claim
that any specific physical computational model suffices to resolve this problem.
Keywords: nondeterminism; P/NP; physical realizability; existential quantifier; resource
criterion; BQP; proposition hierarchy; bridging hypothesis
1
Introduction
P and NP constitute the central problem of computational complexity theory: the class
P consists of languages decidable by deterministic Turing machines in polynomial time,
while the class NP consists of languages admitting polynomial-length witnesses that can
be verified in polynomial time; the problem asks whether these two classes are equal.
Around this problem there exists a family of foundational critiques: a nondeterministic
Turing machine branches into multiple configurations at each step, and the computation
tree expands exponentially, which is physically impossible; hence the problem rests on a
non-physical model and requires prior reconstruction.
This paper does not directly respond to the conclusion of this critique, but instead
interrogates the argumentative structure required for the critique to hold. Chapter 2
returns to the definitions and distinguishes the model layer from the semantic layer: the
multiple successors of a nondeterministic Turing machine are a structural fact of the
transition relation, and the acceptance semantics is the existence of a path; “guessing”
is an existential quantifier in the metalanguage, not an internal action of the machine.
Reading the former as the latter is the mechanism by which this type of critique fails at
the definitional level. Chapter 3 distinguishes verification from search: the verification
channel is deterministic, reproducible, and physically realizable; the difficulty of the search
channel is substantive, yet it belongs to the content of the problem rather than a defect
of the problem. This chapter presents the criterion independence theorem: a critique
2

taking “free search is physically impossible” as its substantive premise cannot establish
the conclusion that “the NP formulation is non-physical” independently of the P versus
NP problem.
Chapter 4 establishes a hierarchical framework for propositions, dividing propositions
into three levels: L1 empirical physical propositions, L2 formal model propositions,
and L3 class membership propositions, and points out that there is no direct logical
channel from L1 to L3, which must pass through bridging hypotheses. The free search
proposition is thereby decomposed into two readings QL1 and QL2: the model reading is
equivalent to P̸ = NP under the bridging hypothesis, whereas the empirical reading has
no equivalence relation to the P versus NP problem and lies beyond the adjudication
scope of complexity theory. The two branches of the criterion independence theorem
thus receive a unified explanation, and the physical critique is accordingly repositioned.
Chapter 5 places the literature on physical constraints within the hierarchical framework
and provides two working formalizations of “physically realizable”: the standard Turing-
simulable model and the unbounded-precision real-number model. These are two distinct
bridging channels, whose differences concentrate on three conventions: precision, constant
cost, and readout cost. Chapter 6 proves two theorems: along the former channel, the
physically reconstructed class equals the original class; along the latter channel, the
physically decidable class equals the class of all languages. The juxtaposition of these
two theorems yields an incomparability result: whether reconstruction degenerates has no
answer independent of the choice of formalization. This chapter also points out that the
mechanism that genuinely generates new classes is the replacement of the computation
model itself — the quantum model gives BQP, whose power originates from the new
intra-model resource of unitary evolution; the relation between BQP and NP is an open
problem under domain consensus. Chapter 7 concludes the whole paper with a unified
structure.
The methodological claim of the entire paper can be stated in one sentence: any
critique that rejects the NP formulation on the grounds of “physical impossibility” must
specify which level of proposition it refers to, and through which bridging hypothesis it
reaches class membership. Critiques at the semantic layer do not specify operational-layer
events, and critiques at the resource layer do not specify levels and bridging hypotheses;
therefore neither can independently establish the conclusion.
It should be emphasized that this paper does not adjudicate the truth value of P versus
NP, nor does it claim that any specific physical computation model suffices to solve this
problem. All conclusions of this paper are either conditional statements or hierarchical
locutions: the antecedents of conditional statements are explicitly Registration of
bridging hypotheses, and the objects of hierarchical locutions include empirical physical
propositions and domain open problems, whose authority to adjudicate truth values is
respectively left to empirical physics and future mathematical work.
2
Back to Definitions: The Guess Is a Quantifier
2.1 Model Layer and Semantic Layer
The standard definition of a nondeterministic Turing machine allows the transition relation
to have multiple successors at each state. The attribution of this fact must first be clarified:
it belongs to the model layer, not the execution layer. The transition relation itself is
indeed non-single-valued, yet the acceptance semantics of this model is "there exists a
3

computation path from the initial configuration to an accepting configuration". The
existential quantifier "there exists" resides in the metalanguage; it is not an internal action
of the machine, nor an event that needs to occur in time. A quantifier must be satisfied
rather than executed. This distinction can be verified at the definitional level, yet it is
frequently overlooked in physicalist discussions of nondeterminism.
The two layers must be stated separately. Branching at the model layer is a structural
fact of the transition relation, while acceptance at the semantic layer is the existence
of a path. Branching at the model layer does not constitute an execution event. The
defense of this claim does not rest on "what branching looks like", but on the fact that
no clause in the standard definition designates branching as a simultaneously occurring
physical process. Branching in a nondeterministic finite automaton likewise does not
constitute parallel computation. This analogy works precisely because the acceptance
conditions of the two models share the same logical form: there exists a path that reaches
an accepting state. If branching were to have physical consequences at the execution layer,
such consequences would have to be introduced by some additional semantic clause; no
such clause appears in the standard definition.
A possible objection needs to be addressed in advance. The objection holds that the
computation tree of a nondeterministic Turing machine is by definition exponentially
large. Even if one rejects the parallel-execution reading, the size of the computation
tree itself is a model-layer fact. Does a model-layer fact then constitute a constraint
on physical realizability? Answering this objection requires distinguishing descriptive
complexity facts from execution-cost facts. The exponential size of the computation tree is
a descriptive complexity fact: it states that if one explicitly enumerates all possible paths
starting from the initial configuration, the length of the required symbol strings grows
exponentially with the input. However, describing a nondeterministic transition relation
does not require enumerating the entire tree, just as describing a context-free grammar
does not require enumerating all terminal strings it generates. Resource facts only emerge
once an execution semantics has been specified. The verifier characterization of NP gives
an execution semantics of a deterministic verifier whose execution cost is polynomial; the
verifier never enumerates the computation tree, and only checks a given witness. Therefore,
"the computation tree is exponentially large" belongs to the descriptive layer, and is not
at the same level as the resource-layer issues to be treated in Chapter 3. This distinction
will be reformulated within the three-layer propositional framework of Chapter 4 as the
distinction between "description" and "execution" inside L2: the same formal model may
have exponential descriptive complexity, while its prescribed execution semantics may
have polynomial resource cost. There is no contradiction between the two, since they
answer different questions.
Statement 2.1
The size of the computation tree of a nondeterministic Turing
machine is an exponential descriptive-complexity fact; the standard acceptance semantics
does not require this tree to be enumerated or executed. Hence the size of the computation
tree by itself does not constitute a constraint on physical realizability. proved
What is preserved. Branching is a structural property of the transition relation, and
acceptance is the existence of a path; the two belong respectively to the model layer
and the semantic layer. Easily misread as. This paper denies that a nondeterministic
Turing machine can have execution costs under some extended semantics — the paper
only claims that the semantics under the standard definition does not contain such costs.
4

2.2 Equivalent Characterizations of NP
The path-existence characterization and the verifier characterization are equivalent: a
language L belongs to NP if and only if there exists a polynomial-time deterministic
verifier V and a polynomial p such that for every input x, x ∈L iff there exists a witness
y (with length at most p(|x|)) for which V (x, y) accepts. This equivalence is a standard
characterization of NP, and its proof is fundamental content of complexity theory: in the
direction from a nondeterministic machine to a verifier, the verifier encodes the accepting
path of the machine as a witness and checks it step by step; in the direction from a verifier
to a nondeterministic machine, the machine guesses the witness and runs the verifier.
Both directions are constructive and do not depend on the open question of whether P
equals NP.
In this characterization, there are no "parallel branches", only a deterministic verifier
and a quantified witness. The range of the existential quantifier is the set of witness strings,
whose members are defined by the acceptance relation of the verifier. The truth condition
of the quantifier involves no time, energy, or degree of parallelism. The proposition "there
exists y such that V (x, y) accepts" is true if and only if such a y exists mathematically;
the truth of this proposition does not require any physical process to "find" y.
Therefore, the claim that "NP relies on nonphysical guessing" confuses two layers
under the standard definition. Guessing is not an action performed by a machine, but
the structure of the quantifier in the acceptance condition. Reading a quantifier as
an execution event is analogous to reading "for all n" in mathematical induction as a
requirement that someone check every natural number one by one. Induction does not
need to be executed item by item, and an existential quantifier does not need to be
satisfied by a "parallel search".
Statement 2.2
In the verifier characterization of NP, the witness is a mathematical
object bound by an existential quantifier, rather than a physical target searched by
the machine. Satisfaction of the acceptance condition does not presuppose the physical
realizability of any search process. proved
What is preserved. The verifier characterization locates the semantic content of NP
entirely within a deterministic verifier plus an existential quantifier, with no execution-layer
commitments. Easily misread as. This paper claims that search is unimportant in
practice — the difficulty of search is the substantive content of the P vs NP problem,
and the paper does not deny this; it only claims that this difficulty is not a defect at the
definitional level of NP.
2.3 The Boundary between Structural Facts and Semantic
Commitments
The above distinction needs further precision to avoid a common slide: inferring from
"the definition makes no commitment to execution" that "the definition is unrelated to
execution". This inference is invalid. The standard definition indeed does not commit to
any particular execution semantics, but it does prescribe one execution semantics: the
verifier. The verifier is deterministic, stepwise, and resource-bounded. Hence the definition
of NP is not "without execution semantics", but "the execution semantics is located in
verification rather than search". The difficulty of the search channel — enumerating
exponentially many candidates in the worst case — is a mathematical consequence of
the verifier characterization, not its definitional premise. The condition that the verifier
5

accepts a witness runs in polynomial time; the condition that such a witness exists is the
truth condition of the quantifier. The former is an execution fact, the latter a semantic
fact. Misreading the latter as the former, or attributing the difficulty of the former to the
latter, is a layer confusion.
A direct consequence of this clarification is that if a physicalist critique intends to
reject the legitimacy of the NP formulation on the grounds that "search is physically
difficult", it must explain how the difficulty of search negates the verifier characterization.
The verifier characterization does not commit that search is free; it only commits that
verification is polynomial. The polynomiality of verification is a mathematical fact whose
physical implementation requires resources, yet the order of magnitude of the required
resources agrees with the polynomial upper bound on the number of verification steps.
The difficulty of search is the content of the P vs NP problem itself, not a patchable defect
in the definition of NP. Rewriting "search is hard" as "the definition presupposes free
search" does not change the mathematical structure of the problem; it merely replaces an
open complexity proposition with a dispute over definitional wording.
Statement 2.3
The definition of NP locates the execution semantics in a deter-
ministic verifier rather than witness search. The difficulty of search is a mathematical
consequence of the verifier characterization, not an execution commitment at the defini-
tional level. proved
What is preserved. The definition of NP has an explicit execution semantics (the
verifier), whose resource cost is polynomial; the exponential difficulty of search belongs to
the content of the problem. Easily misread as. This paper claims that search problems
can be ignored — the paper only claims that the difficulty of search cannot be used to
negate the definitional legitimacy of the verifier characterization itself.
The distinctions established in this section — the structural facts of the model layer,
the quantifier structure of the semantic layer, and the verifier localization of the execution
layer — will serve as constraints when discussing the resource-layer critique in Chapter 3.
The substantive content of the resource-layer critique does not consist in pointing out the
difficulty of search, but in claiming that this difficulty carries some independent physical
significance. The layer placement and bridging conditions of this claim are the task of
subsequent chapters. This section only establishes one point: reading a commitment
to "free parallel search" out of the standard definition of NP is a layer confusion; this
confusion is not repaired by the descriptive-complexity fact that the computation tree has
exponential size.
3
Verification and Search: Which Side Carries the
Difficulty
3.1 Verification Channel
Submitting an instance of an NP problem to a machine triggers two qualitatively distinct
events. The first is verification: given a candidate witness, a deterministic verifier runs
and returns an accept or reject decision in polynomial time. The operational semantics of
this step are unambiguous and reproducible; its resource cost is bounded by a polynomial
upper bound, and its output constitutes a record that may be independently replayed.
The existence of the verification channel is part of the definition of NP, not an auxiliary
hypothesis. The polynomial-time bound of the verifier is a definitional clause, not an
6

empirical discovery.
Physical implementation of the verification channel certainly requires resources. Run-
ning the verifier demands time, storage, and energy, and these costs depend on the specific
physical apparatus implementing the verifier. Nevertheless, these costs lie within the same
order as the polynomial step bound of the verifier: if the verifier halts within polynomially
many steps in |input|, then any faithful physical realisation of the verifier requires a
number of steps bounded by a constant multiple of that polynomial (the constant is
determined by implementation overhead). Here, “faithful realisation” denotes an ide-
alised correspondence at the level of definition: the implementation proceeds stepwise in
correspondence with the verifier, with a constant upper bound on single-step overhead
independent of the input. Whether this correspondence holds in the physical world is not
mathematical content of this sentence; its bridging identity is registered in Chapters 4 and
5. This observation serves as an anchor for subsequent discussion: when sheaf-resource
critiques claim that “search is not free”, they must explain why the known cost structure
of verification is insufficient to support the legitimacy of the NP definition, while the
unknown cost structure of search suffices to refute it.
Statement 3.1. The verification channel of NP has polynomial-step operational semantics;
there is no order-of-magnitude rupture between the mathematical cost and the physical
implementation cost of this semantics. proved.
What is preserved. The resource cost of verification is fixed by definition to polynomial
order, and physical implementation introduces only constant factors. Easily misread as.
This paper asserts that verification is always cheap in practice — this paper only asserts
that its cost order is fixed by definition, and does not comment on the magnitude of the
constant.
3.2 Search Channel
The second event is search: finding a witness when none is supplied, or determining
that no such witness exists. In the worst case, a naive search procedure must examine
exponentially many candidate strings. This difficulty is substantial, yet it belongs to the
content of the problem rather than being a defect of the definition.
The asymmetry between the hardness of search and the ease of verification is the
core content of the notion of NP. If search can always be performed in polynomial time,
then P = NP; if there exists an NP language for which search necessarily requires
superpolynomial resources, then P̸ = NP. This conditional is a tautology at the level
of definition and does not rely on any empirical hypotheses about the physical world.
Consequently, the inference from “search is hard” to “the NP definition presupposes
physically unobtainable free search” requires an extra step: this step must demonstrate
that the hardness of search carries an independent physical significance capable of refuting
the definition. This extra step is the subject of Section 3.3.
Statement 3.2. The exponential hardness of search is part of the content of the NP
concept, not an operational commitment of the definition; inference from this hardness
to the claim that “the definition is non-physical” requires an independent bridging step.
proved.
What is preserved. Search hardness belongs to the substance of the P vs NP problem
and is not a defect at the level of the NP definition. Easily misread as. This paper
asserts that search hardness may be ignored or eliminated — this paper only asserts that
it cannot be used to refute the definition itself.
7

3.3 Two Readings of the Sheaf-Resource Critique and Bridging
Conditions
The strong form of the physicalist critique is not “quantifiers are unexecutable”, but rather:
whether search for NP witnesses requires exponential resources in the physical world;
if it does, then nondeterminism is not a physical resource, and the formulation of NP
presupposes free search that does not exist physically. This critique addresses a genuine
question, but its statement requires precision, because the phrase “physically impossible”,
before formalisation, admits readings at at least two distinct propositional levels with
different logical consequences.
The first reading lies at the empirical physical level: there exists a fact about the
physical world whereby any physical process performing NP witness search consumes
superpolynomial resources of some kind (time, energy, precision, or a combination thereof).
Call this proposition QL1. QL1 is an empirical proposition whose truth value depends on
understanding of physical laws and experimental constraints. Landauer’s lower bound on
dissipation from erasure and Lloyd’s estimates of computational limits are examples of
work at this level. If QL1 holds, it states a limitation of the physical world; it does not
directly concern the mathematical relation between P and NP, because P and NP are
classes defined by formal models rather than classes of physical processes.
The second reading lies at the model-formal level: within a standard Turing-simulable
computational model M, no polynomial-time deterministic procedure exists to perform
NP witness search. Call this proposition QL2. QL2 makes no reference to the physical
world; it refers to the existence of a procedure within a formal model. Fixing M as the
standard deterministic Turing machine model, QL2 states: there is no polynomial-time
deterministic Turing machine that, for every NP language and input, outputs a witness
accepted by the verifier or determines that no such witness exists.
The logical relation between these two propositions must be made explicit. Infer-
ence from QL1 to QL2 is not analytic: an empirical proposition about physical resource
constraints cannot by itself entail a mathematical proposition about the existence of
procedures within a formal model unless a bridging hypothesis is added that characterises
the correspondence between the formal model M and physical processes. Conversely,
inference from QL2 to QL1 also requires bridging: impossibility within a formal model
does not automatically translate into impossibility in the physical world, because physical
processes need not be confined to that formal model.
Statement 3.3. QL1 (empirical physical proposition) and QL2 (model-formal proposition)
belong to distinct levels; inference in either direction between them requires an explicit
bridging hypothesis. Without a bridging hypothesis, there is no logical channel between
QL1 and QL2. proved.
What is preserved. Physical resource constraints and the existence of procedures
within formal models are statements at different levels and cannot be substituted for one
another. Easily misread as. This paper asserts that physical constraints are irrelevant
to computation — this paper only asserts that their connection must be stated explicitly
rather than assumed by default.
An immediate consequence of this distinction is: any argument that takes “physically
impossible” as its substantive premise to refute the NP formulation must first declare
whether its premise is QL1 or QL2. If the premise is QL2, then the argument is not
a physical critique from the outset, but a statement about the formal model M; its
persuasive force depends on whether the choice of M is appropriate, not on any facts
8

about the physical world. If the premise is QL1, then the argument requires a bridging
hypothesis connecting QL1 to the NP formulation; absent a bridging hypothesis, the truth
value of QL1 (even if true) entails no conclusion about the NP formulation.
3.4 Equivalence under Bridging Conditions
We now introduce an explicit bridging hypothesis to examine the conditions under which a
provable relation holds between QL2 and P̸ = NP. Call the following proposition bridging
hypothesis D.1:
D.1
If a physical process can complete NP witness search in polynomial time, then
there exists a polynomial-time deterministic Turing machine completing the same task.
The content of D.1 is: polynomial-time completability by a physical process implies
polynomial-time decidability within the formal model. D.1 is not a restatement of P̸ = NP,
nor an unconditional inference from physics to mathematics; it is a hypothesis about the
relation between physical processes and Turing machines, analogous to a restricted version
of the Church–Turing–Deutsch thesis: the latter claims that all physical processes are
simulable by Turing machines, while D.1 claims only that physical completability of one
specific task (witness search) is inherited by Turing machines.
Under D.1, an equivalence relation between QL2 and P̸ = NP can be established.
Lemma 3.4 (Conditional Equivalence). Under bridging hypothesis D.1, QL2 is
equivalent to P̸ = NP. proved.
Proof. The two directions are argued separately.
(⇒) Suppose QL2 is false, i.e., there exists a polynomial-time deterministic Turing
machine M such that, for every NP language L and input x, M outputs a witness y
accepted by the verifier V (x, y), or determines that no such y exists. If M outputs a
witness, then V verifies and accepts in polynomial time; if M determines that no witness
exists, then x /∈L (by soundness of the verifier). Therefore M is a polynomial-time decider
for L. Since L is arbitrary among NP languages, this implies P = NP. Hence falsity of
QL2 implies P = NP; equivalently, P̸ = NP implies that QL2 is true.
(⇐) Suppose P̸ = NP. If QL2 is false, then by definition there exists a polynomial-
time deterministic Turing machine performing search, and the preceding argument yields
P = NP, contradicting the hypothesis. Therefore QL2 is true.
□
The (⇐) direction of Lemma 3.4 does not depend on D.1, because QL2 is itself a model-
formal proposition whose negation directly furnishes a polynomial-time deterministic
algorithm. The (⇒) direction likewise does not depend on D.1, because the inference
from existence of a deterministic algorithm to falsity of QL2 is definitional unfolding. D.1
is not necessary for this lemma. The necessity of D.1 arises when discussing the relation
between QL1 and P̸ = NP.
The situation differs when QL1, rather than QL2, is taken as the premise. QL1 states
resource constraints within the physical world. From the truth of QL1, one cannot infer
the truth of QL2, because constraints in the physical world need not have counterparts
within the formal model: there may exist a polynomial-time procedure in the formal
model whose physical implementation requires superpolynomial resources, and QL1 only
asserts that physical implementations require superpolynomial resources, not that no
polynomial-time formal procedure exists. Conversely, inference from falsity of QL1 (i.e.,
existence of a polynomial-time physical process performing search) to P = NP requires D.1:
only through D.1 can polynomial-time completability by a physical process be converted
into polynomial-time decidability by a Turing machine. Therefore:
9

Corollary 3.5. There is no unconditional equivalence between QL1 and P̸ = NP. Under
D.1, falsity of QL1 implies P = NP; truth of QL1 does not imply P̸ = NP, because truth
of QL1 only states physical constraints, while P̸ = NP states that no polynomial-time
algorithm exists within the formal model. The channel between them requires a reverse
form of D.1 (from physical impossibility to model impossibility), which is not stated in
D.1. proved.
Proof. Falsity of QL1 means a polynomial-time physical process exists to perform search.
Under D.1, this process corresponds to a polynomial-time deterministic Turing machine,
so P = NP.
On the other hand, truth of QL1 means only that all physical search
processes consume superpolynomial resources. This does not rule out the existence of
a polynomial-time Turing machine performing search whose physical implementation
requires superpolynomial resources; if such a scenario holds, then QL1 is true while
P = NP. Therefore truth of QL1 does not imply P̸ = NP.
□
The core point of Corollary 3.5 is that even if the empirical physical proposition QL1
is true, it cannot independently support the mathematical conclusion P̸ = NP unless
a stronger bridging hypothesis than D.1 is added, one that guarantees bidirectional
correspondence between physical resource constraints and existence of model procedures.
Whether such a bridging hypothesis holds is itself an open problem and cannot be used
as an unstated premise of argument.
Statement 3.5. There is no unconditional equivalence between QL1 and P̸ = NP; D.1
supplies only a one-way channel from physical completability to model decidability, not a
reverse channel. proved.
What is preserved. Empirical physical constraints cannot be directly translated into
separation results for complexity classes. Easily misread as. This paper asserts that
physical constraints can never support P̸ = NP — this paper only asserts that such
support requires bridging conditions stronger than D.1, and those conditions have not
been supplied.
Registration Statement. The conditional-equivalence portion of Lemma 3.4 in this
section and the first half of Lemma 4.6 in Chapter 4 are two registrations of the same
proposition: the content is identical and the proofs are interchangeable; all cross-references
in the full text defer to Lemma 4.6. The reason for this advance registration is that the
positioning arguments of Chapter 3 (Corollary 3.5, Statement 3.5) must close within
the chapter. Both registrations may coexist, but under the discipline of unique symbol
meaning and dependency closure (Statement 7.7, Statement F.1), their contents must
remain identical; if revision is required later, both copies must be revised synchronously.
3.5 Level Positioning of the Criterion
The foregoing distinctions allow evaluation of the sheaf-resource critique to be conducted
separately according to the level of its premise. A fundamental critique directed at the
NP formulation whose sole substantive premise is “free search is physically impossible”
possesses a different argument structure depending on whether that premise is read as
QL1 or QL2.
If the premise is read as QL2, the argument structure is as follows: QL2 holds (given
P̸ = NP, by Lemma 3.4), so the standard formulation of NP (if interpreted as committing
to polynomial-time completability of search) is non-physical. The flaw in this argument is
that the standard formulation of NP does not commit to polynomial-time completability of
search. As argued in Section 2.2 and Section 3.2, the definition of NP locates operational
10

semantics in the verifier; hardness of search is content of the problem rather than a
presupposition of the definition. Therefore truth of QL2 does not refute the NP formulation;
it merely articulates the content of the undecided proposition P̸ = NP under one reading.
A critique premised on QL2 refutes a version of “NP formulation” that has been externally
augmented with a search commitment, not NP under its standard definition.
If the premise is read as QL1, the argument structure requires D.1 or a stronger bridging
hypothesis. Under D.1, falsity of QL1 implies P = NP, but truth of QL1 (the case relied
on by the critique) implies no conclusion about the relation between P and NP (Corollary
3.5). Consequently, for a critique premised on QL1 to infer that “the NP formulation is
non-physical”, it must add a bridging hypothesis from physical impossibility to model
impossibility. The validity of that hypothesis is adjudicated neither by complexity theory
alone nor by empirical physics alone; it is an independent thesis about the relation between
physical processes and formal models. In the absence of such a hypothesis, the truth value
of QL1 does not refute the NP formulation.
The conclusion is identical under both readings, but the justification differs: a critique
premised on QL2 restates the undecided proposition, while a critique premised on QL1
lacks a logical channel from the physical level to the model level. This distinction will be
systematised within the three-level propositional framework of Chapter 4: QL1 belongs
to L1 (empirical physical propositions), QL2 belongs to L2 (model-formal propositions),
and the conclusion “the NP formulation is non-physical” belongs to L3 if it concerns class
membership. Inference from L1 to L3 must pass through L2, and the channel through
L2 is furnished by bridging hypotheses; the choice of bridging hypothesis determines the
nature of the channel, and the nature of the channel determines whether the critique
succeeds.
Statement 3.6. A critique premised on QL2 restates P̸ = NP and cannot independently
refute the standard NP formulation; a critique premised on QL1 lacks the bridging
hypothesis from L1 to L2 and cannot derive conclusions about the NP formulation.
proved.
What is preserved. Under both readings, the sheaf-resource critique cannot indepen-
dently establish its conclusion, but the failure mechanism differs: the former is restatement,
the latter is level rupture. Easily misread as. This paper asserts that the sheaf-resource
critique is worthless — this paper only asserts that it cannot bear the task of refuting the
definition; its value lies in reformulating the P vs NP problem within a physical context.
The boundary of this conclusion must be made clear. It does not assert that QL1 or QL2
is false; it does not assert that physical constraints are inert in computation; it does not
assert that the truth value of P vs NP can be settled a priori. It asserts only a proposition
about argument structure: when the substantive premise of a critique lies at the same
level as the undecided question, the critique cannot establish its conclusion independently
of the undecided question; when a critique lacks a declared bridging hypothesis between its
premise and conclusion, its inference is invalid. These two conditions exhaust the possible
uses of the premise “free search is physically impossible” within standard arguments, so
this premise cannot serve as an independent basis for refuting the NP formulation.
Formal treatment for this section is complete. Its level placement — the positions
of QL1, QL2, and bridging hypothesis D.1 within the propositional level table, and the
relation of that table to the working definitions in later chapters — is the task of Chapter
4. This section establishes only that the genuine question of the sheaf-resource critique
is isomorphic to the P vs NP problem or requires an unprovided bridging hypothesis;
identifying this point is not evasion of the critique, but positioning the critique into the
11

role it may legitimately occupy: a formulation of the P vs NP problem within a physical
context, rather than an independent adjudication of that problem.
4
Propositional Hierarchy and the Re-registration of
the Physical Critique
L1: empirical phys-
ical proposition
Bridging as-
sumption D.1
L2: model-form
proposition
Q-L1: empirical
reading of free search
No bridge gives
no logical channel
L3: complexity-
class membership
Only an explicit bridge carries L1 evidence to L3
Figure 1: The three propositional layers and the one-way bridging assumption.
4.1 Three Propositional Layers and One Bridging Hypothesis
Definition 4.1 (Propositional layers). Propositions considered in this paper are partitioned
into three layers by their content. Layer L1 consists of empirical physical propositions,
whose quantifiers range over physical objects; an example is “within an energy budget E and
a time budget T, a given class of physical devices can perform at most N operations”. Layer
L2 consists of model-formal propositions, whose quantifiers range over processes inside a
model; an example is “within model M, there exists a polynomial-time process deciding
language L”. Layer L3 consists of class-membership propositions, whose quantifiers range
over languages and complexity classes; examples are “L ∈P” and “P̸ = NP”. proved
Remark.
The three-layer partition is based on quantifier domains, not vocabulary. Even if
a proposition contains the word “physical”, it belongs to L2 whenever its quantifiers
range over internal model processes; conversely, even if a proposition concludes with a
complexity-class statement, its antecedent belongs to L1 if the antecedent quantifies over
physical devices. Layer membership is determined by quantifier domains.
What is preserved. L1, L2, and L3 are three distinct truth bearers; cross-layer inference
must explicitly supply a channel.
Easily misread as. This is an ontological claim asserting that physics and mathematics
occupy separate worlds.
Statement 4.2 (Bridging Hypothesis D.1). If a physical process can complete NP
witness search in polynomial time, then there exists a polynomial-time deterministic
Turing machine accomplishing the same task. Within this paper, this statement appears
only as the antecedent of a conditional and no conclusion depends on it as an unconditional
assertion. programmatic
Remark. D.1 adopts only the simulation direction of the Church–Turing–Deutsch
physical thesis and restricts it to the witness-search task: physical realizability may be
inherited by model decidability, while the reverse direction is not registered — corollaries
for the reverse gap appear in Corollary 3.5 of Chapter 3. Its role in this paper is that of
12

a bridging device, not an argumentative target. Its physical correctness is not adjudicated
here; only its conditional form is used.
What is preserved. Once D.1 is assumed, “a physical process can complete a task in
polynomial time” in L1 may be translated unidirectionally into “there exists a polynomial-
time deterministic algorithm completing the same task” in L2; the reverse translation
does not follow.
Easily misread as. D.1 has been proved within this paper.
Proposition 4.3 (No channel without a bridge). When no bridging hypothesis is
introduced, no logical implication holds from L1 propositions to L3 propositions; in
particular, no implication holds from L1 propositions to statements about the relation
between P and NP. proved
Proof. The truth value of an L1 proposition is determined by the physical world,
and its verification or refutation requires empirical methods; the truth value of an L3
proposition is determined by mathematical structures, and its verification or refutation
requires only mathematical methods. Their quantifier domains are disjoint: the former
quantifies devices and resources, the latter quantifies languages and polynomial-time
bounds. A true proposition about an upper bound on device energy consumption, however
precise, contains no sentences about Turing-machine classes within its proof sequence;
therefore it cannot serve as a premise for any L3 conclusion unless a new premise equating
“device behaviour” with “model process” is added, which is exactly the role of a bridging
hypothesis. Without this additional premise, the implication fails deductively. □
What is preserved. Resource upper bounds from physical literature cannot directly
serve as complexity conclusions without translation.
Easily misread as. The proposition asserts that physical research is irrelevant to
complexity theory.
4.2 Two Readings of the Free-Search Proposition
Chapter 3 denotes the proposition “physically free search is impossible” as Q. This
proposition contains both “physical world” and “exponential cost” in its formulation, so
its layer membership admits two readings that must be separated.
Definition 4.4 (Empirical reading QL1). QL1: there exists no class of physical devices
such that, for every L ∈NP and input x, the device class outputs a witness y accepted
by the verifier or determines that no such y exists within time polynomial in the length
of x, while the energy consumption and hardware scale of the process are bounded by
polynomials in the length of x. This proposition quantifies over physical devices and
belongs to L1. programmatic
Definition 4.5 (Model reading QL2). QL2: within the polynomial-time deterministic
Turing-machine model M, no polynomial-time process completes the same search-decision
task specified in Definition 4.4 for every L ∈NP and input x. This proposition quantifies
over internal model processes and belongs to L2; the word “physical” no longer appears,
and the identity of model M does not depend on any bridging hypothesis. proved
Remark. The tag refers to the well-definedness of the definition itself: “a process within
the polynomial-time deterministic Turing-machine model” has a fixed extension indepen-
dent of whether bridging hypotheses hold. The truth questions of the two definitions are
treated separately.
Lemma 4.6 (Conditional equivalence of the free-search proposition). Under bridging
hypothesis D.1, QL2 is equivalent to P̸ = NP; the equivalence between QL1 and P̸ = NP
13

fails. proved
Proof. First prove the conditional. By Definition 4.5, model M is the polynomial-time
deterministic Turing-machine model, so QL2 restates: no polynomial-time deterministic
algorithm performs NP witness search. If P = NP, then every language in NP admits
a polynomial-time decision procedure; for accepting instances, standard self-reduction
that resolves witness bits from least significant to most significant and verifies against
the verifier as a decision oracle yields a complete witness in polynomial time, so search is
polynomial and QL2 fails. Conversely, if a polynomial-time algorithm performs witness
search, it produces answers for both accepting and rejecting cases and itself constitutes
a decider, so P = NP and QL2 fails. Combining both directions gives the conditional
equivalence.
Next prove that QL1 and P̸ = NP remain inequivalent under D.1.
Construct a
countermodel. The unidirectional registration of D.1 (Statement 4.2) together with
P̸ = NP only transmits one direction: QL2 being true forces QL1 to be true. The reverse
direction requires that QL1 be false whenever P = NP, but P = NP only guarantees
existence of a polynomial-time witness-search algorithm; whether that algorithm admits a
physical realization lies outside the registered direction of D.1: D.1 does not guarantee
physical realizability of model processes, so P = NP is compatible both with QL1 true and
with QL1 false. Equivalence requires necessary co-variation of truth values on both sides,
which fails here. For the bridgeless case, Proposition 4.3 already gives an independent
no-channel proof. □
What is preserved. If Q is read as a model proposition, it is a conditional restatement of
P̸ = NP; if read as an empirical proposition, it lies outside the scope of complexity-theoretic
adjudication.
Easily misread as. The lemma asserts that “physically free search” is equivalent to
P = NP — the lemma asserts this equivalence only for the model reading of the former.
4.3 Layered Form of Criterion Independence
Theorem 4.7 (Criterion independence theorem, layered version). Let K be the pair
(Q, C), where C is the conclusion “the standard formulation of NP is non-physical” and Q
is the free-search proposition of this section. Then K cannot establish C independently of
the P versus NP problem, and the reason for failure layers according to the reading of Q.
proved
Proof. Three cases are distinguished.
Case one: K takes QL1 as its essential premise and invokes no bridging hypothesis.
By Proposition 4.3, no logical channel runs from QL1 to C, so the premises of K cannot
support C regardless of the truth value of QL1.
Case two: K takes QL1 as its essential premise and invokes D.1. The unidirectionality
of D.1 makes the gap of case one explicit: D.1 supplies implications for QL1 false (QL1
false implies P = NP, or equivalently P̸ = NP implies QL1 true via QL2), while K requires
a channel from QL1 true to the conclusion; this channel is not registered within D.1
(Registration Item Four in Appendix D.1). Therefore the premises of K still cannot
support C regardless of the truth value of QL1.
Case three: K takes QL2 as its essential premise. By Lemma 4.6, QL2 is equivalent
to P̸ = NP. If P = NP, then QL2 is false and K loses its premise. If P̸ = NP, then QL2
is true, but the validity of K is conditional on P̸ = NP; for K to reject the legitimacy
of the NP formulation in this setting, it must presuppose inside its argument the very
14

proposition it claims to cite independently of the open problem. In both subcases K fails
to establish C independently.
The three cases exhaust all readings of Q, so the conclusion holds. □
Remark. This theorem recasts the criterion-independence result of Chapter 3 in layered
form. Its force is not to dismiss the motivating concern of resource-layer critique, but to
locate that concern within the layer structure: if statable, it is an L1 or L2 proposition, and
any conclusion it reaches about the legitimacy of the NP formulation already constitutes
a stance on an L3 dispute.
What is preserved. Any argument opposing the NP formulation on the essential premise
“free search is impossible” either lacks a channel or restates the open proposition.
Easily misread as. The theorem asserts that resource-layer difficulties are illusory — it
does not assert this; it asserts only the layer at which such difficulties are formulated.
4.4 Layer Re-registration of the Literature
Statement 4.8 (Layer assignment for physical-constraint literature). Landauer’s lower
bound on erasure cost and Bennett’s results on reversible computation belong to L1: they
quantify the thermodynamic cost of physical operations. Lloyd’s computational limits
belong to L1: they bound the number of operations achievable given fixed mass and energy.
The Church–Turing–Deutsch physical thesis is a bridging hypothesis: it equates the class
of physical processes with a class of models. P, NP, and BQP belong to L3: they are
language classes. Aaronson’s discussions of NP-complete problems and physical reality
span L1 and L2: in his analyses of schemes where physical devices solve NP-complete
problems, the device component belongs to L1, while accounting for encoding and readout
costs constitutes a channel check from L1 to L2. programmatic
Remark. Layer assignment itself is an interpretive judgment over the literature, not a
mathematical proposition; hence it is marked programmatic and is not relied on by later
conclusions. Its purpose is to supply a uniform coordinate system so that the discussion in
Chapter 5 on “the proper location of physical constraints” does not require repositioning
every item individually.
What is preserved. Physical-constraint literature occupies distinct layer positions
according to its quantifier domain; the claim “physical constraints constrain implementation
cost” thereby acquires a precise meaning.
Easily misread as. Layer assignment ranks the relative importance of contributions
from the cited works.
Proposition 4.9 (Channel structure of physical constraints). L1 constraints enter
L2 via bridging hypotheses and then enter L3 via model definitions; at each stage the
constraint content is translated rather than transmitted. In particular, the precise reading
of “the proper location of physical constraints is implementation cost rather than class
membership” is: after translation, L1 constraints act on the resource accounting of L2
processes, while L3 membership is fixed by model definition and does not receive direct
L1 input. proved
Proof. First stage: by Proposition 4.3, passage from L1 to L2 requires a bridging
hypothesis whose content equates a class of physical processes with a model class; therefore
L1 constraints are translated into resource constraints under that model upon entering the
model layer. Second stage: complexity classes are defined by time bounds and decision
semantics inside models and form definitional content of L3; changes in resource accounting
only alter evaluations of implementation cost for classes and do not change the extensional
15

definition of classes unless the bridging hypothesis itself is replaced, in which case the
model changes rather than the resource accounting. Combining the two clauses yields the
conclusion. □
What is preserved. The legitimate locus of physical constraints within complexity
theory is resource accounting after bridging translation.
Easily misread as. The proposition asserts that class definitions are unrelated to physics
— it asserts only that explicit translation is required between them.
4.5 Two Formalizations as Two Channels
Chapter 5 supplies two working definitions of “physically realizable”: the first is the
standard Turing-simulable model, and the second is the unbounded-precision real-number
model. Within the layered coordinate system of this chapter, their status is as follows.
Statement 4.10 (Channel identity of the two formalizations). Working Definition One
of Chapter 5 (standard Turing-simulable model) is a strong form of bridging hypothesis
D.1: it directly embeds “realizable iff Turing-simulable” into the realizability condition.
Working Definition Two of Chapter 5 (unbounded-precision real-number model) is a
separate bridging hypothesis: it equates realizability with polynomial processes within
the BSS real-number model. The two are not alternative interpretations of the word
“physical”; they are two distinct channels from L1 to L2. proved
Remark. The proved tag for this statement means its content is a direct verifica-
tion of the two definitions in Chapter 5; the supporting elaboration appears under the
corresponding entries in Chapter 5.
What is preserved. The two working definitions are candidate bridging hypotheses, not
direct translations of physical intuition.
Easily misread as. Exactly one of the two definitions must be true physically — their
truth is a matter of physical adjudication and lies outside the scope of this paper.
Proposition 4.11 (Channel dependence of degeneracy). Under Working Definition One
of Chapter 5, the degeneracy theorem of Chapter 6 gives equality between the physicalized
reconstruction class and the original class. Under Working Definition Two of Chapter
5, the constant-encoding theorem of Chapter 6 gives equality between the physicalized
decision class and the class of all languages. Together these form an incomparability
statement: the same physicalization query yields different extensions under different
bridging hypotheses, so “whether physicalized reconstruction degenerates” has no answer
independent of channel choice. proved
Proof. Proofs of the Chapter 6 theorems appear under their respective statements;
here only the logical form of the conjunction is verified. The conclusion Pphys = P of the
degeneracy theorem follows directly from the realizability condition of Working Definition
One via bidirectional simulation. The conclusion P b
phys = ALL, which strictly contains
P, follows directly from the unit-cost constant-read assumption of Working Definition
Two via a characteristic-function encoding construction. The two theorems have distinct
premises and distinct conclusions, and each premise is self-consistent, so the conjunction
holds. Therefore the answer to “whether reconstruction degenerates” varies with the
bridging hypothesis embedded in the premises; no uniform channel-independent answer
exists. □
What is preserved. Degeneracy is a function of bridging-hypothesis selection; this
judgment is supported directly by juxtaposition of the two Chapter 6 theorems.
16

Easily misread as. The proposition asserts that Working Definition Two is physically
realizable — it does not assert this.
Statement 4.12 (Closing of chapter conclusions). Semantic-layer critique fails differ-
ently from resource-layer critique: the former confuses description and execution, while
the latter confuses layers or restates an open proposition. Both fall under a single criterion:
any impossibility invoked by a critique must be independent of the conclusion it aims to
establish, and its layer position together with the channel leading to the conclusion must
be made explicit. proved
Remark. This statement is a closing verification of the argument structure across
Chapters 2, 3, and 4. Its first clause maps sequentially: Chapter 2 treats the distinction
between description and execution, Chapter 3 treats resource-layer critique, and this
chapter supplies its layered formulation. The second clause gives the unified form of the
criterion.
What is preserved. This chapter provides a unified coordinate system for treating
“physically impossible” critiques throughout the paper; the constructions of Chapters 5
and 6 are developed within this coordinate system.
Easily misread as. The criterion itself is a new physical or mathematical theorem —
it is a methodological convention of this paper, whose force is to exclude layer slippage
rather than to adjudicate any physical fact.
5
The Correct Position of Physical Constraints and
Working Definitions of Physical Realizability
5.1 Hierarchical Placement of the Literature on Physical
Constraints
Chapter 4 has established the propositional hierarchical coordinates: L1 denotes empirical
physical propositions, L2 denotes model-formal propositions, L3 denotes class-membership
propositions, and a bridging hypothesis is required for any passage from L1 to L3. This
subsection reorients the literature on physical constraints within these coordinates. Its
purpose is not to review the contributions of the literature, but to identify the legitimate
point of action of each type of result within complexity arguments.
Statement 5.1 (Layer assignment of resource-account literature). Landauer’s lower
bound on erasure energy dissipation belongs to L1: it quantifies the thermodynamic
cost of the physical operation “erasing one bit of information”.
Bennett’s result on
reversible computation belongs to L1: it quantifies the feasibility of the sequence of
physical operations “reducing erasure dissipation to zero”. Lloyd’s computational limit
belongs to L1: it quantifies the upper bound on the number of operations that can be
completed under given mass and energy budgets. The common feature of the three results
is that their quantifier domain consists of physical devices and physical resources; their
proof or refutation relies on empirical physics, and no defining sentences for complexity
classes appear. programmatic
Remark. Layer assignment is a verification of the quantifier domain of the literature,
which is an interpretive judgment and therefore marked as programmatic; the same layer
assignment was given in Statement 4.8 of Chapter 4, and this subsection does not repeat
its argument, only using its conclusion.
17

What is preserved. The truth bearers of the three classical results are the physical world,
and their legitimate conclusions are resource accounts rather than class membership.
Easily misread as. Layer assignment implies that these results are unimportant to
computability theory — on the contrary, they are important, but their point of action is
the translated resource account.
Proposition 5.2 (Channel restriction of L1 resource results). Landauer–Bennett–Lloyd-
type results cannot directly constrain membership problems for P, NP, or any complexity
class without a bridging hypothesis; they can directly constrain only the resource overhead
for physically implementing a given computation. proved
Proof. By Proposition 4.3 of Chapter 4, there is no logical channel from L1 to L3 without
a bridging hypothesis. Any inference of the form “a Landauer-type result implies some
structural restriction on the class” whose conclusion concerns L3 must pass through the
L1-to-L3 channel, which therefore does not exist. On the other hand, the premises and
conclusions of these results lie entirely within L1; they give lower or upper bounds on
“how much energy is required to implement a polynomial-time computation”, which is
exactly the direct content of a resource account. Combining the two directions yields the
conclusion.
□
What is preserved. The correct citation of physical resource results is as resource-account
statements; cross-layer citation must explicitly supply the bridging hypothesis.
Easily misread as. The proposition allows “once a bridging hypothesis is added, the
resource account becomes a complexity conclusion directly” — translation is still required
after introducing the bridging hypothesis, and the content and loss of translation are given
in Proposition 4.9 of Chapter 4.
Statement 5.3 (Hierarchical structure of Aaronson’s discussion). Aaronson’s discussion
of NP-complete problems and physical reality spans L1 and L2: the physical devices he
considers (optical, quantum, and other candidate solvers) are L1 objects; the judgment of
whether a device solves the problem must pass cost accounting for encoding and readout,
and this accounting itself is a channel check from L1 to L2; whether polynomial resource
accounts remain after accounting is precisely the content of QL1-type propositions in
Chapter 4. programmatic
Remark. This layer assignment is an interpretive judgment, marked programmatic and
not relied upon by subsequent conclusions. Its key point is: the claim that a physical
device “solves” a problem contains three separable components — device evolution (L1),
encoding and readout (the translation link from L1 to L2), and resource judgment after
entry into the global account (at the L2 level). A critique or defense has definite meaning
only when it targets these components separately.
What is preserved. Claims such as “a physical device can solve NP-complete problems”
must be decomposed into device, translation, and accounting layers before evaluation.
Easily misread as. The device component belonging to L1 means the device claim is an
empirical claim — the device claim simultaneously contains the translation link, and the
correctness of the translation link is a modeling issue rather than an empirical one.
5.2 Two Working Definitions of “Physically Realizable”
This subsection presents two candidate formalizations. Within the framework of the whole
paper, they function as bridging hypotheses: each identifies “physically realizable” with
a certain model class, thereby establishing a channel from L1 to L2. They are not the
unique intuitive translation of the phrase “physically realizable”; intuition itself carries no
18

formalization, and the choice of formalization is a modeling decision.
Definition 5.1 (Working definition I: standard Turing-simulable model). A physical
computational process is called realizable if it satisfies the following three conditions: first,
the process consists of a sequence σ1, . . . , σT, with T bounded by a polynomial in the input
length; second, each σt is a local operation that reads and writes only state descriptions
of bounded size; third, precision and energy are bounded throughout. This formalization
is intended to cover the same class of processes as the Church–Turing–Deutsch physical
thesis; this positioning sentence is an interpretive judgment, not a provable proposition,
and is not cited by any downstream conclusion. programmatic
Remark.
All three conditions of the definition are decidable properties, and they
are mathematically equivalent to “the process can be simulated by a polynomial-time
deterministic Turing machine”. The two directions of equivalence are as follows: each
condition is a direct physical abstraction of a Turing machine, so processes satisfying the
conditions are Turing-simulable; each transition of a Turing machine is a finite-state local
map, so Turing machine processes satisfy the three conditions. The well-definedness of this
definition is what is marked proved, and it is registered separately from the programmatic
status of the positioning sentence.
What is preserved. Working definition I provides one concrete channel: realizability is
identified with Turing simulability.
Easily misread as. The definition asserts that the physical world is Turing-simulable —
the definition is an identification convention, and its physical correctness is not adjudicated
in this paper.
Definition 5.2 (Working definition II: unbounded-precision real-number model).
A
physical computational process is called realizable if it consists of a sequence of arithmetic
operations on real registers, where the operation set includes addition, subtraction,
multiplication, division, and comparison; each real constant may be stored and read out at
unit cost with arbitrary precision, and reading out the full precision of a real number incurs
no cost. This formalization is a simplified version of the Blum–Shub–Smale real-number
model: it retains the two building blocks of arithmetic and comparison, and machine
details of registers and program structure are omitted. proved
Remark. The label refers to the well-definedness of the definition: the operation set and
cost conventions are explicitly given, and “polynomial-time process” within the model has
a definite extension. It is an idealized abstraction of analog and optical computation, and
its power and cost are concentrated in one convention: free access to real constants.
What is preserved. Working definition II provides another channel: realizability is
identified with realizability within the BSS model.
Easily misread as. The definition asserts the existence of physical devices that access
arbitrary-precision real constants at unit cost — the definition makes no such assertion; it
is a logically consistent bridging hypothesis.
Proposition 5.3 (Channel identity and source of difference for the two working definitions).
Working definition I is a strong form of bridging hypothesis D.1: it identifies realizability
directly with Turing simulability, so both directions of D.1 are written into the definition.
Working definition II is a separate bridging hypothesis: it identifies realizability with
polynomial processes in the real-number model, under which D.1 fails. The differences
between the two definitions concentrate on three conventions: whether precision is bounded,
whether real constants are free, and whether readout is free. Each of these three conventions
has supporters and opponents in the physical literature; selecting a set of conventions is a
modeling decision, not a physical discovery. proved
19

Proof. Verification proceeds in three parts. First clause: the conditions of working
definition I are equivalent to Turing simulability, as established in the remark to Definition
5.1; therefore working definition I implies D.1. Second clause: working definition II allows
Turing-unsimulable decisions to be completed in constant steps (Chapter 6’s constant-
encoding theorem provides examples), so D.1 fails under this channel. Third clause: direct
comparison of the two definitions shows all divergences lie in the three items of precision,
constant cost, and readout cost, while the remaining structure is identical. The physical
status of the three conventions (whether bounded precision always approximates, whether
constant preparation is free, whether readout dissipates) are empirical physical questions
with genuine debate in the literature, and this paper does not adjudicate them.
□
What is preserved. The two formalizations are two distinct channels from L1 to L2,
and all disagreements between them reduce to the three explicit conventions.
Easily misread as. Exactly one of the two definitions captures the intrinsic meaning
of “physical” — there is no intrinsic meaning of “physically realizable” to capture by
formalization; only conventions are available for selection.
5.3 Proper Use of Physical Constraints: Resource-Attachment
Rather Than Replacement
Within the hierarchical coordinates, the proper use of physical constraints is to attach
resource dimensions to complexity classes, rather than to replace the classes themselves.
The task of this subsection is to expand this claim into verifiable propositions and resolve
the apparent tension between it and the degenerate results in Chapter 6.
Definition 5.4 (Resource-constrained subclass). Let M be a realizability model specified by
a bridging hypothesis. Define Pphys(M) as the set of all languages for which there exists an
M-realizable polynomial-time deterministic decision procedure, and define NPphys(M) as
the set of all languages for which there exists an M-realizable polynomial-time deterministic
verifier whose witnesses are finite strings with length bounded by a polynomial in the
input length. Pphys(M) and NPphys(M) are called the resource-constrained subclasses of
the original classes along model M. proved
Remark. The label refers to the well-definedness of the definition: once M is fixed, “real-
izable” has a definite extension, the time bound and witness-length bound are polynomial
bounds, so both classes are well-defined language classes. A resource-constrained subclass
need not be a proper subclass — the name “subclass” follows the order of definition, and
inclusion relations are handled by Proposition 5.5.
What is preserved. The output of physical reconstruction is always a resource-
constrained subclass relative to some bridging hypothesis M; there is no model-free
“physical class”.
Easily misread as. A resource-constrained subclass is necessarily a proper subclass —
whether it is proper is exactly the subject of subsequent content.
Proposition 5.5 (Channel dependence of resource-constrained subclasses). The resource-
constrained subclasses along working definition I coincide with the original classes:
Pphys(Definition 5.1) = P and NPphys(Definition 5.1) = NP. The resource-constrained
decision class along working definition II is strictly larger than P: Pphys(Definition 5.2)
equals the class of all languages. These two results are proved respectively by the degener-
acy theorem and the constant-encoding theorem of Chapter 6; only consistency between
their premises and the definitions of this subsection is verified here. proved
Proof. Verification has three parts. First, the Pphys used in Chapter 6’s degeneracy
20

theorem is exactly the instance of Definition 5.4 under working definition I: its backward
simulation uses condition two of working definition I (bounded state-description length),
and its forward simulation uses conditions one and three; all three conditions are used,
none redundant. Second, Pb
phys used in Chapter 6’s constant-encoding theorem is exactly
the instance of Definition 5.4 under working definition II: the only model convention used
in its proof is that real constants are stored and read out at unit cost, the core clause of
Definition 5.2. Third, the two instances share the same definitional template but differ in
bridging hypotheses, so the question “whether a resource-constrained subclass coincides
with the original class” has no model-independent answer and varies with the choice of M
in Definition 5.4.
□
What is preserved. Whether physical reconstruction degenerates is a function of the
bridging hypothesis chosen, and this judgment is directly supported by the juxtaposition
of the two theorems.
Easily misread as. The proposition asserts that the physical world corresponding to
working definition II is unreal — the proposition asserts no physical facts, only consistency
between theorem premises and the definitions of this subsection.
Proposition 5.6 (Content of the resource-attachment operation). The operation of
attaching resource dimensions to complexity classes does not consist in guaranteeing the
production of new classes; rather, it moves the bridging hypothesis from the background
into the definition. Under working definition I, this operation produces classes equal to the
originals, and its cognitive value is explicitation: it shows that the adjective “physically
realizable” does not shrink the class extension under this channel. Under working definition
II, this operation produces strictly larger classes, and its cognitive value is revelation: once
the free-real-constant convention enters the realizability condition, the carrying capacity
of polynomial time is fundamentally altered. proved
Proof. The first half follows directly from Proposition 5.5: the extension of a resource-
constrained subclass varies with M, showing that the resource-attachment operation itself
does not commit to any extension change. The second half is verified in two cases. Case
one, M is working definition I: the degeneracy-theorem conclusion Pphys = P promotes
the strong form of the bridging hypothesis (realizability equivalent to Turing simulability)
from the argument background into the class definition, so any later reference to the
class explicitly carries this hypothesis. Case two, M is working definition II: the constant-
encoding theorem conclusion shows that the free-constant convention is not a harmless
idealization; it expands decision power to all languages, and the resource-attachment
operation thereby reveals the causal chain between convention and power. In both cases,
the content of the resource-attachment operation lies in explicitation of the bridging
hypothesis, not in generation of new classes.
□
Remark. The apparent tension resolved by this proposition is: if the resource-attachment
operation reduces to the identity operation under channel one, “attaching resource dimen-
sions to classes” seems to lose content. The proposition states that the content resides
permanently in hypothesis explicitation; the identity result itself carries information — it
shows that the physical adjective is transparent under this channel.
What is preserved. The value of the resource-attachment operation does not require
extension change as a necessary condition; its value lies in making bridging hypotheses
inspectable, replaceable, and accountable.
Easily misread as. The proposition frames degenerate results as “how things ought to
be” — the proposition only locates the content of the operation, and the existence of
non-degenerate channels precisely shows that extension change is possible.
21

Statement 5.7 (Hierarchical treatment of boundary cases). A common objection to
working definition II is that unbounded-loss real-constant access cannot be realized in
finite-precision physics. This objection is an empirical claim at the L1 level; its truth does
not affect the logical validity of Chapter 6’s constant-encoding theorem, whose conclusion is
a mathematical fact about class extensions under a specific bridging hypothesis. Similarly,
a common objection to working definition I is that some physical processes (quantum
evolution, analog dynamics) are not exhausted by finite-precision local operations. Whether
this objection holds at L1 also does not alter the conditional form of the degeneracy
theorem. programmatic
Remark. This statement arranges the position of boundary cases; it is marked program-
matic and not relied upon by subsequent conclusions. Its key point is: physical objections
to a bridging hypothesis and mathematical theorems along that bridging hypothesis belong
to separate layers; the former cannot refute the latter, nor can the latter prove the former;
both are retained independently.
What is preserved. Physical objections and mathematical theorems occupy separate
positions within this paper’s framework and do not threaten one another.
Easily misread as. The statement implies that the choice of bridging hypothesis is
irrelevant — the choice is critical and determines extensions; the statement only rules out
the inference “an L1 objection cancels an L2 theorem”.
Statement 5.8 (Closing of the subsection). The correct position of physical constraints is:
after translation via a bridging hypothesis, they act on resource accounts of L2 processes;
the output of physical reconstruction is the resource-constrained subclass along bridging
hypothesis M, whose relation to the original class is determined by M and instantiated
for the two candidate M by the two theorems of Chapter 6. The two working definitions
of this chapter together with the hierarchical framework of Chapter 4 form the coordinate
system for all constructions in Chapter 6. proved
Remark. This statement is a verificatory closing of the subsection. Its first clause is
the conjunction of Proposition 5.2 and Proposition 4.9 of Chapter 4; its second clause
is the conjunction of Definition 5.4 and Proposition 5.5; its third clause verifies that the
prerequisite concepts for Chapter 6’s constructions (realizability, resource-constrained
subclasses, bridging hypotheses) have all been supplied in this chapter and Chapter 4.
What is preserved. The literature on physical constraints, the two working definitions,
and resource-constrained subclasses are placed within the coordinate system of Chapter 4,
and the theorems of Chapter 6 no longer depend on unregistered intuitive concepts.
Easily misread as. The closing statement means this chapter adjudicates the physical
truth of the two working definitions — this chapter makes no such adjudication; that
authority belongs to empirical physics.
22

6
Degeneracy of Reconstruction: Two Theorems
Working definition
one: Turing-simulable
Degeneracy theorem
Physical class
equals original
Working definition
two: unbounded reals
Constant-
encoding theorem
Physical class
equals all languages
Two self-consistent channels, two incomparable extensions
Figure 2: Degeneracy and constant encoding as two incomparable channels.
This chapter presents two theorems for physical reconstruction under the hierarchical
coordinates of Chapter 4 and the two working definitions of Chapter 5: a degeneracy
theorem along Working Definition 1, and a constant-encoding theorem along Working
Definition 2. Taken together, the two theorems form the incomparability statement of
this chapter. The entire chapter consists of purely theoretical derivations and contains no
numerical experiments.
6.1 Degeneracy Theorem
Definition 6.1 (Class of physical reconstructions). Let Pphys denote the collection of all
languages admitting a polynomial-time deterministic decision process realizable under
Working Definition 1, and let NPphys denote the collection of all languages admitting
a polynomial-time deterministic verifier realizable under Working Definition 1, with
witnesses being finite strings whose length is bounded by a polynomial in the input length.
The templates for both classes follow Definition 5.4 of Chapter 5, and the model M is
taken as Working Definition 1. proved
Remark. The tag refers to the well-posedness of the definition: all three realizability
conditions are verifiable properties, and both the time bound and witness bound are
polynomial bounds.
What is preserved. All conclusions of this chapter concern resource-bounded subclasses
instantiated along concrete bridging hypotheses.
Easily misread as. The definition presupposes that the physical world satisfies Working
Definition 1 — the definition is a convention, and its physical status is left to empirical
adjudication.
Theorem 6.1 (Degeneracy Theorem, conditional).
Under Working Definition 1,
Pphys = P and NPphys = NP. proved
Proof. We establish inclusions in both directions for the two classes.
First we prove Pphys = P. Forward direction (P ⊆Pphys): take any polynomial-
time deterministic Turing machine. Its execution is a transition sequence with at most
polynomially many steps in the input length. Each transition is a local map on a finite
state set that reads and writes only finitely many tape cells, so the state description
length is bounded; the whole execution has finite precision and finite energy. The three
conditions are satisfied one by one under Working Definition 1, so the process of this
machine is realizable, and P ⊆Pphys.
23

Reverse direction (Pphys ⊆P): take any process realizable under Working Definition 1,
and denote its operation sequence by σ1 through σT. By Condition 1, T is bounded by a
polynomial in the input length; by Condition 2, each σt acts only on a local region with
bounded state description length, so there exists a constant upper bound b independent
of t such that the behaviour of σt can be reproduced stepwise by a Turing machine in
at most b steps. A Turing machine reproduces σ1 through σT sequentially, with total
steps bounded by b · T, still polynomial in the input length, and the stepwise reproduction
preserves the input–output relation. Hence the function computed by this process can be
computed by a polynomial-time deterministic Turing machine, and Pphys ⊆P. Combining
both directions, Pphys = P.
Next we prove NPphys = NP. Forward direction: by definition, an NP verifier is a
deterministic polynomial-time machine with witnesses whose length is bounded by a
polynomial in the input length. By direct application of P ⊆Pphys, the verifier process is
realizable, so NP ⊆NPphys. Reverse direction: any verification process realizable under
Working Definition 1 satisfies the two prerequisites for reverse simulation (polynomially
bounded steps, bounded state description per step), so it can be simulated by a polynomial-
time deterministic Turing machine, and the witness checking relation is preserved under
simulation; thus NPphys ⊆NP. Combining both directions, NPphys = NP. □
Remark. This theorem is conditional: its condition is Working Definition 1 itself.
The three realizability conditions are used asymmetrically in the proof, which must be
noted. Condition 1 and Condition 2 are both essential in reverse simulation: removing
Condition 1 leaves the operation sequence length unbounded, and total cost cannot remain
polynomial; removing Condition 2 leaves the per-step state description length unbounded,
so the intermediate claim “there exists a constant b such that each step can be reproduced”
loses its justification. Condition 3 (finite precision, finite energy) does not enter the
cost argument for simulation; it constrains the physical plausibility of processes in the
forward direction. Therefore, the essential premise for the reverse direction is “the class of
realizable processes is contained within the Turing-simulable class”, which is exactly the
content of Working Definition 1 as a bridging hypothesis.
What is preserved. On the channel where realizability equals Turing simulability,
physical reconstruction neither shrinks nor enlarges the class extension.
Easily misread as. The theorem proves that every physical process is Turing-simulable
— it only proves that the process class characterised by Working Definition 1 coincides
with P, and makes no claim about the full physical world.
6.2 Constant-Encoding Theorem
Theorem 6.2 (Constant-Encoding Theorem). Let P b
phys denote the collection of all lan-
guages admitting a polynomial-time decision process realizable under Working Definition
2. Then P b
phys equals the class of all languages and strictly contains P. proved
Proof. The proof proceeds in four steps.
Step 1, construction of indexing. Take a bijection i: {0, 1}∗→N: index by string
length layers, lexicographic order within each layer, and assign index 1 to the empty string.
There are 2n+1 −1 strings of length at most n, so the maximum value of i(x) is 2n+1 −2,
whose binary representation has length O(|x|). Given x, computing i(x) requires only
polynomial-time integer arithmetic.
Step 2, construction of constants.
For any language L, define the real constant
αL = ∑︁
x c(x) · 2−2i(x), where c(x) = 1 if x ∈L and c(x) = 0 otherwise. The series
24

converges: each term is bounded by 2−2i(x), and every natural number is attained exactly
once, so the total sum is bounded by ∑︁∞
k=0 2−2k = 4/3. αL is a well-defined real number;
its binary expansion has non-zero digits only at even positions 2i(x), the units place
corresponds to strings with i(x) = 0, and adjacent non-zero digits are separated by at
least one zero bit.
Step 3, verification of no carry propagation. In the binary expansion of αL, odd
positions are always 0, and adjacent non-zero digits are separated by at least one zero
bit, so individual bits are independent. For any input x, write n = i(x) and compute
β = αL · 22n. The least significant bit of the integer part of β corresponds to the 2n-th bit
of the binary expansion of αL. The sum of all bits after the 2n-th position is bounded by
∑︁∞
k=n+1 2−2k = 1
3 · 2−2n, which is strictly less than one half of one unit at the 2n-th bit.
Hence lower bits produce no carry, and the 2n-th bit remains c(x).
Step 4, cost accounting. The decision procedure is: compute n = i(x), compute β,
output ⌊β⌋mod 2. Under Working Definition 2, storing and reading αL each cost one
unit; multiplication, floor extraction, and modulo-2 are each constant-cost single steps;
computing i(x) is polynomial-time integer arithmetic, so the whole procedure runs in
polynomial time. Since L is arbitrary, every language can be decided in this way, and P b
phys
equals the class of all languages. Strict containment holds: undecidable languages exist
(classical diagonalisation result), which lie outside P but inside the class of all languages.
□
Remark. The full power of this theorem comes from a single model convention: real
constants are stored and read at unit cost, with no cost for reading full precision. The
sensitivity of this convention must be noted. If the convention is weakened to “constants
are stored and retrieved at cost proportional to k significant digits”, the read step only
yields the first O(k) binary digits of αL, and only inputs with i(x) ≤O(k) can be decided;
the decidable languages collapse to finite languages, and the model falls back to the
Turing-simulable channel. If the convention is weakened to “readout dissipation scales
linearly with precision bits”, the polynomial-time property of the encoding construction
disappears. Therefore, “free, unbounded precision” is not a removable technical idealisation
but an indispensable premise for the theorem conclusion.
Scope of significance for Theorem 6.2: Working Definition 2 does not claim to
correspond to a specific physical device; it is a logically consistent bridging hypothesis
whose physical correctness is not adjudicated in this paper. This theorem is a mathematical
fact about class extensions under that bridging hypothesis, a statement of logical possibility
rather than physical possibility.
What is preserved. On the channel admitting free real constants of unbounded precision,
“physically realizable decision” supports all languages, and the physical decision class
strictly contains P.
Easily misread as. The theorem asserts that real physical devices can decide arbitrary
languages in polynomial time — it makes no such assertion. Questions about physical
devices lie at the L1 level, separate from the L2 content of the theorem.
6.3 Incomparability Statement
Theorem 6.3 (Incomparability Statement). Theorem 6.1 and Theorem 6.2 together
form an incomparability result: the same physical question — “does there exist a realizable
decision procedure” — yields an extension equal to the original class under Working
Definition 1 and an extension equal to the class of all languages under Working Definition
25

2. Each working definition is internally consistent, so there is no answer to “whether
physical reconstruction is degenerate” independent of the choice of bridging hypothesis.
proved
Proof. The two working definitions are each non-contradictory: the conditions of
Working Definition 1 are direct abstractions of Turing machines, and the existence of
Turing machines guarantees the process class is nonempty and structurally consistent; the
conditions of Working Definition 2 are explicit conventions for arithmetic sequences, and
the well-posedness of arithmetic guarantees structural consistency. Theorem 6.1 proves
that under the former, the physical decision class equals P. Theorem 6.2 proves that
under the latter, the physical decision class equals the class of all languages. P is not
equal to the class of all languages (the latter contains undecidable languages), so the two
channels give strictly different extensions. No reasoning can derive a unified answer from
the bare question “physical”, because “realizable” in the question only acquires extension
via a bridging hypothesis. □
Remark. This theorem is a concentrated expansion of Proposition 4.11 in Chapter
4, and simultaneously addresses the cognitive value of the degeneracy theorem. Taken
alone, Theorem 6.1 is a direct reading of a conditional: its conclusion is directly entailed
by its premise, and its proof is primarily verification rather than discovery.
When
Theorem 6.1 and Theorem 6.2 are placed side by side, their conjunction carries the
full cognitive content: it shows whether the adjective “physical” changes class extension
is a function of the channel, not a semantic function of the word “physical”. Writing
the conditions explicitly is not defensive self-exemption, but the necessary form for
stating the incomparability conclusion: only by juxtaposing the two conditionals does the
meta-conclusion “there is no unique answer” have an object to prove.
What is preserved. “Whether physical realizability is degenerate” is a question dependent
on the choice of bridging hypothesis, supported by two complete theorems.
Easily misread as. Incomparability means the two working definitions are equivalently
usable — their extensions differ and they are not interchangeable; incomparability only
rules out a model-independent unified answer, it does not rule out that the choice itself
matters.
Proposition 6.4 (Complete checklist of condition usage). The reverse direction of
Theorem 6.1 essentially uses Condition 1 and Condition 2 of Working Definition 1;
Condition 3 does not enter the cost argument. Theorem 6.2 essentially uses the unit-cost
storage and retrieval convention for real constants in Working Definition 2, and this
convention cannot be weakened to finite-precision cost while retaining the conclusion.
Neither theorem uses implicit assumptions beyond the respective working definitions.
proved
Proof. The first two sentences are line-by-line verification of the proofs of Theorem
6.1 and Theorem 6.2: the two essential prerequisites for reverse simulation correspond
to Condition 1 and Condition 2 respectively; every cost attribution in the encoding
construction corresponds to explicit clauses of Working Definition 2. The third sentence is
verified as follows: the proof statements of Theorem 6.1 contain only the three conditions
of Working Definition 1 and constructive descriptions of Turing simulation; the proof
statements of Theorem 6.2 contain only indexing construction, series estimation and
cost accounting, with no extra physical input. □
What is preserved. Condition usage in both theorems is explicit and complete; readers
may check each item and find no hidden premises.
Easily misread as. The checklist shows Condition 3 is redundant — Condition 3
26

constrains forward physical plausibility and simply does not participate in the cost
argument.
6.4 The True Change at Model Level: Locating BQP
Statement 6.5 (Hierarchical placement of quantum models). BQP is the class of languages
decidable by quantum Turing machines in polynomial time with bounded error. Introduc-
ing a quantum model is a change at the L2 level: it replaces the computational model itself,
adding unitary evolution, superposition and interference as new intra-model resources
within transition structure. It is not an L1 constraint, nor the result of appending the
adjective “physically realizable” to an older model. Shor’s integer-factorisation algorithm
shows factorisation belongs to BQP; the inclusion relation between BQP and NP remains
unknown, which is a standard open problem in survey literature. programmatic
Remark.
BQP lies at L3, its defining model at L2; the hierarchical placement
judgment in this Statement is interpretive, hence marked programmatic and not relied
on by later conclusions. “Open relation with NP” is a restatement of community consensus,
not a contribution of this paper.
What is preserved. The mechanism altering the complexity landscape is replacement
of L2 model resources, not adding a physical predicate to L3 classes.
Easily misread as. The Statement implies quantum models prove NP-complete
problems can be solved efficiently — the relation between BQP and NP is open, and no
such implication holds.
Proposition 6.6 (Comparative placement of old and new mechanisms). Physical
reconstruction under Working Definition 1 and Working Definition 2 leaves the L2 model
unchanged and only modifies the bridging of “realizability”; BQP preserves the classical
discussion framework for realizability and changes the L2 model itself. The difference is
mechanistic: the former acts on the channel layer from L1 to L2 within the Chapter 4
framework, while the latter acts inside L2. This is exactly why the two claims “quantum
models change the complexity landscape” and “the physical adjective does not change
class extension” are not in conflict. proved
Proof. First half verification: the decision machines for Definition 6.1 and P b
phys are
Turing-style processes and arithmetic sequences respectively, their transition structures are
unchanged; what changes is which processes count as realizable. Second half verification:
the transition function of a quantum Turing machine is a unitary operator on a Hilbert
space, and decision semantics are bounded error probability, differing from classical Turing
machines in both transition structure and decision semantics. The conjunction of the two
halves gives the mechanistic comparison, and the concluding sentence of the proposition
cites the respective scopes of the two universal statements. □
What is preserved. All constructions in Chapters 5 and 6 of this paper belong to a
different mechanism layer from quantum complexity, neither conflicting with nor supporting
one another.
Easily misread as. The proposition devalues the physical bridging problem — the
proposition only locates mechanistic differences and does not order value.
6.5 Risks and Limitations
This section registers the scope of applicability and residual status of the chapter conclu-
sions; all content is positioning commentary.
27

Statement 6.7 (Registration of residual status). First, the condition of Theorem 6.1
is Working Definition 1, whose physical correctness is an empirical question not adjudicated
in this paper; if empirical physics falsifies this bridging hypothesis, the conditional theorem
remains valid but its conclusion does not apply. Second, the same holds for Working
Definition 2 in Theorem 6.2; whether a physical counterpart exists is an L1 question.
Third, propositions of Q-L1 type — the resource cost for a physical device to complete
NP witness search — have truth values dependent on empirical physics and are untouched
by all theorems in this paper; the relevant contact point is the hierarchical placement
given in Lemma 4.6 of Chapter 4: its equivalence with P̸ = NP holds only under model
reading. Fourth, the relation between BQP and NP is an open problem in the field, and
this paper makes no guess in either direction. programmatic
Remark. This registration is boundary positioning, marked programmatic and not
cited by downstream arguments.
What is preserved. The full force of the theorems in this chapter is confined within
their respective bridging hypotheses; questions beyond this scope have clear hierarchical
assignments within this framework.
Easily misread as. Registration is evasion — registration is precisely the assignment
of questions: each residual problem is pointed to its proper hierarchy and adjudicating
discipline.
Statement 6.8 (Chapter closure). The two theorems and incomparability statement
of this chapter are completed within the hierarchical coordinates of Chapter 4: the
degeneracy theorem shows Channel 1 is transparent, the constant-encoding theorem shows
Channel 2 is capacity-expanding, and the incomparability statement shows there is no
model-independent answer to “whether physical reconstruction is degenerate”. Together
they support the core structural judgment of the whole paper: the proper place of physical
constraints is resource accounting and class extension problems translated via bridging
hypotheses, rather than semantic negation of NP formulations. proved
Remark. This closure is a verificatory summary of the numbered statements in this
chapter; its clauses correspond respectively to Theorem 6.1, Theorem 6.2, Theorem
6.3 and Proposition 4.9 of Chapter 4.
What is preserved. Dependency between the conclusions of this chapter and their
hierarchical premises is closed, with no floating assertions.
Easily misread as. The closure declares that this chapter solves the P versus NP problem
— all statements in this chapter are either conditionals or hierarchical placements and
have no bearing on the truth value of P versus NP.
7
Conclusion
7.1 Unified Statement
Rather than enumerating results side by side, this chapter consolidates the arguments
of the whole text under a common structure, and then shows that each conclusion is an
unfolding of this structure at different levels.
Statement 7.1 (Unified Structure). Every critique in this work that rejects the NP
formulation by appeal to "physical impossibility" is valid only if two clarifications are
supplied: first, specify which level of proposition the cited impossibility belongs to—an L1
empirical physical proposition, an L2 model-formal proposition, or an L3 class-membership
proposition; second, specify which bridging hypothesis carries the argument to a conclusion
28

at the class-membership level. Both clarifications are indispensable: without the first,
the quantifier domain of the critique is undefined; without the second, there exists no
inferential channel for the critique. The conclusions in each chapter of the text constitute
a record of the enforcement of this structural requirement across the three levels. proved
Remark. The justification for this structure is established in Chapter 4: Proposition
4.3 proves that no logical channel runs from L1 to L3 in the absence of bridging hypotheses,
Lemma 4.6 proves that the free-search proposition is equivalent to P̸ = NP under the
model reading and inequivalent to the P versus NP problem under the empirical reading,
and Theorem 4.7 proves that none of the three families of critiques can establish their
conclusions independently. Taken together, these three results constitute exactly the
content of the unified structure.
What is preserved. The treatment of physicalist critiques throughout the text admits a
single criterion, and the standard does not change with the level of the critique.
Easily misread as. The unified structure is itself a new theorem—it is a methodological
requirement whose force derives from the three proved results in Chapter 4 and adds no
independent mathematical content.
7.2 Conclusions at the Three Levels
Statement 7.2 (Semantic sheaf conclusion). Nondeterminism in the standard definition
is an existential quantifier rather than an execution process: the multiple successors of
a nondeterministic Turing machine are a structural fact of the transition relation and
belong to the descriptive level; the acceptance condition is the existence of a path, and
this existential quantifier must be satisfied, not executed. Reading the former as the
latter confuses description with execution, which is the mechanism by which semantic-
sheaf critiques fail. Verification basis: the distinction between the model level and the
semantic sheaf in Chapter 2, together with the stratification that the exponential size of
the computation tree is a descriptive-complexity fact while resource facts emerge only
after an execution semantics is supplied. proved
Remark. This statement restates and consolidates the arguments of Chapter 2.
Semantic-sheaf critiques fail the first clarification of the unified structure: the claimed
impossible operation "entering multiple successors simultaneously" has no corresponding
event within the model semantics, so the impossibility invoked by the critique lacks a
quantifier domain and collapses directly.
What is preserved. The verification characterization of NP contains no parallel execution
events, only a deterministic verifier and a quantified witness.
Easily misread as. The statement denies the multiple-successor structure of nonde-
terministic Turing machines—this structure is retained intact as a descriptive-level fact;
what is denied is only its execution reading.
Statement 7.3 (Resource-level conclusion). The strong form of the resource-level
critique—why the search for NP witnesses is not free physically—admits the following
precise stratified form after analysis: the empirical reading QL1 of the proposition lies in
L1, its truth value depends on empirical physics and cannot be decided by complexity
theory, and no inferential channel connects it to the legitimacy of the NP formulation
without a bridging hypothesis; its model reading QL2 is equivalent to P̸ = NP under
bridging hypothesis D.1, so critiques taking QL2 as a material premise merely restate
the open proposition. Neither reading can independently refute the NP formulation,
though the failure reasons differ: the former lacks a channel, the latter is circular. The
29

resource-level difficulty itself is substantive; its proper place is as a formulation of the
P versus NP problem within a physical context, not as a defect in the statement of the
problem. Verification basis: the definitions and critique structure of Chapter 3, Lemma
4.6 and Theorem 4.7 in Chapter 4. proved
Remark. This statement restates the results of Chapters 3 and 4. Resource-level
critiques satisfy half of the first clarification of the unified structure—they do target
resource questions—but fail the second clarification: they do not state which bridging
hypothesis carries them to a class-membership conclusion, hence there is no channel under
the empirical reading and the argument collapses back into the open proposition under
the model reading.
What is preserved. Resource-level critiques address a genuine problem, but the hierar-
chical location of that genuine problem is fixed and cannot support a refutation of the
problem formulation.
Easily misread as. The statement dissolves the difficulty of search—the statement does
not assert that search is easy or hard, only the hierarchical level at which claims about its
difficulty are made.
Statement 7.4 (Formalization-level conclusion). Whether writing "physically re-
alizable" into a class definition induces degeneracy has no answer independent of the
formalization choice: under Working Definition One, the physically reconstructed class co-
incides with the original class (Theorem 6.1); under Working Definition Two, the physical
decision class equals the class of all languages and strictly contains P (Theorem 6.2); the
juxtaposition of these two theorems yields an incomparability statement (Theorem 6.3).
Degeneracy is a function of bridging-hypothesis selection, not a semantic consequence
of the word "physical". The correct location of physical constraints thereby receives a
precise meaning: after translation by bridging hypotheses, they act on resource accounting
and class extension within the model process, rather than replacing the semantics of the
class definition. Verification basis: Definition 5.4 and Propositions 5.5, 5.6 in Chapter 5,
Theorems 6.1, 6.2, 6.3 in Chapter 6. proved
Remark. This statement restates the results of Chapters 5 and 6. The formalization-
level discussion satisfies the full requirements of the unified structure: both channels are
made explicit, the class-extension result for each is proved separately, and incomparability
is supported by their juxtaposition. This also locates the cognitive value of the "adding a
resource dimension" operation: it moves bridging hypotheses from the background into
the definition itself, making hypotheses inspectable and replaceable.
What is preserved. Answers for physical reconstruction are channel-dependent, and
this dependence is supported by two complete theorems.
Easily misread as. The statement asserts that exactly one of the two channels is
physically true—the statement asserts no physical correctness for any channel; that
question belongs to level L1.
7.3 Non-claim Inventory
To complete the boundary of the conclusions, this section explicitly registers claims the
present work does not advance.
Registration 7.5 (Non-claim Inventory). First, this work makes no claim about the
truth value of P versus NP: all statements touching on this problem are conditional or
equivalence statements whose antecedents are not asserted here. Second, this work does
not claim that any specific physical computation model suffices to resolve P versus NP:
30

quantum models alter computational resources at level L2 (Statement 6.5), and the
relation between BQP and NP is an open problem in the field. Third, this work does
not adjudicate the physical correctness of the two working definitions: such adjudication
belongs to empirical physics, and only their conditional forms are employed. Fourth,
this work does not assert that the empirical reading QL1 is true or false: its truth value
depends on an empirical characterization of the class of physical devices and lies outside
the adjudicative scope of complexity theory. programmatic
Remark. This registration provides a boundary positioning, is marked program-
matic, and is not cited by downstream arguments. The honesty boundary mentioned
in the fourth item requires emphasis: the treatment of QL1 in Chapter 4 is hierarchical
positioning, not a truth-value adjudication; any reading of this work as supplying a truth
answer for QL1 is invalid.
What is preserved. All assertions in this text can be cleanly partitioned into proved
conditionals, hierarchical positionings, and explicitly registered suspension items.
Easily misread as. The non-claim inventory weakens the preceding conclusions—on
the contrary, the inventory permits the scope of each earlier conditional statement to be
checked item by item.
7.4 Final Form of the Methodological Claim
Statement 7.6 (Final Form of the Criterion). The methodological claim of this work is
stated in two layers, both derived from the unified structure. For semantic-sheaf critiques,
the criterion operates at the operational level: a critique must identify which operation
within the model is physically impossible, and the only candidate "entering multiple
successors simultaneously" does not belong to machine semantics, so such critiques fail.
For resource-level critiques, the criterion operates at the channel level: a critique must
declare its proposition level and bridging hypothesis; if the cited resource impossibility
under the model reading is equivalent to the proposition to be proved, the critique fails
because it restates the proposition to be proved; if under the empirical reading no bridging
hypothesis is supplied, no inferential channel connects the critique to its conclusion. The
two criteria are concrete instantiations of the two clarification requirements of the unified
structure at different levels. proved
Remark. This statement conjoins and consolidates the repositioning of critiques in
Chapter 3 and the hierarchical framework of Chapter 4; the criteria for the two levels
correspond respectively to the execution of the first clarification of the unified structure
at the semantic sheaf and resource levels.
What is preserved. The criterion for handling critiques of the form "physically impossi-
ble" is fully formalized and applies to comparable critiques outside this text.
Easily misread as. The criterion applies to all discussions in philosophy of physics—the
criterion applies only to arguments that use physical impossibility to refute complexity-class
formulations and is not generalized outward.
Statement 7.7 (Global Consolidation). The deep topology of the overall argument is as
follows: Chapter 2 establishes the distinction between description and execution, Chapter
3 develops the critique structure and the free-search proposition, Chapter 4 supplies the
three-level proposition coordinate system and the concept of bridging hypotheses, Chapter
5 situates the literature on physical constraints within this coordinate system and gives the
two working definitions, Chapter 6 proves degeneracy and incomparability along the two
channels, and Chapter 7 closes the argument via the unified structure. The conclusions of
31

each chapter depend only on statements registered earlier, with no floating assertions; the
core structural judgment of this work—that the proper location of physical constraints
is a problem of resource accounting and class extension after translation by bridging
hypotheses—is supported by this dependency chain as a whole. proved
Remark. This consolidation is a verificatory statement of the dependency structure
of the whole text: chapterwise dependencies can be traced back in the remarks opening
and closing each chapter, and the support relations among the core judgment, the unified
structure, the three levelwise conclusions, and the non-claim inventory are closed item by
item in Statements 7.1 through 7.6.
What is preserved. The whole text forms an argument system with closed dependencies,
and the core structural judgment is supported by a complete hierarchical chain.
Easily misread as. The consolidation implies that this work advances the P versus NP
problem itself—the text is neutral with respect to the truth value of that problem, and
the consolidation concerns only the structure for processing critiques.
Falsification and Correction Record
Original conjecture: Q is an independent physical proposition whose truth value can be
decided by empirical physics, so the critique of "non-deterministic non-physical" can hold
independently of the P vs. NP problem →Falsification: In the equivalence proof between
Q and P̸ = NP, "physical process" is directly replaced by "polynomial-time deterministic
algorithm"; without this replacement the equivalence fails, while with the replacement
the physical predicate of Q is eliminated inside the proof, Q degenerates into a rephrasing
of P̸ = NP, and independence vanishes →Asset outcome: Definition 3.2 is split into the
empirical reading QL1 and the model reading QL2; bridging Hypothesis D.1 is introduced,
Lemma 4.6 gives conditional equivalence, and Theorem 4.7 proves in two branches
under the two readings that the critique cannot hold independently, with distinct failure
reasons. Chapter 4 makes the predicate-elimination process explicit via the three-layer
propositional coordinate L1, L2, L3.
Original conjecture: The proper use of physical constraints is to append resource
dimensions to complexity classes, and adding dimensions produces new classes →Falsifi-
cation: Under Working Definition One, the physically reconstructed class coincides with
the original class; adding resource dimensions does not create new classes. Only under
Working Definition Two does the class strictly grow, so "producing new classes" is neither
a necessary consequence nor the content of this operation →Asset outcome: Proposition
5.6 in Chapter 5 locates the resource operation as the explicitization of bridging hypothe-
ses rather than new-class generation. Theorem 6.3 in Chapter 6 juxtaposes Theorem
6.1 and Theorem 6.2 as an incomparability result, giving a concentrated Statement:
whether degeneration occurs depends on the bridging hypothesis.
Original conjecture: The degeneration theorem and the constant-encoding theorem
are two separate degeneration results that may be cited independently →Falsification:
The conclusions of both theorems are directly entailed by their respective formalizations;
each alone is merely a literal rendering of a conditional statement, and its epistemic value
emerges only when juxtaposed. Separate citation discards the meta-conclusion that "there
is no model-independent answer" →Asset outcome: Theorem 6.3 in Chapter 6 carries the
juxtaposed content via the incomparability Statement: the same physical query yields
different extensions under two bridging hypotheses, and there is no answer to "whether
reconstruction degenerates" independent of formalization choices. This Statement also
32

serves as the intended conclusion of the hierarchical framework in Chapter 4, closing the
loop between the two chapters.
Original conjecture: The exponential size of a non-deterministic computation tree
itself constitutes a factual physical resource and imposes a direct constraint on "physical
realizability" →Falsification: Exponential size is a fact of descriptive complexity —
describing a non-deterministic transition relation does not require enumerating the entire
computation tree, just as describing a grammar does not require enumerating all strings
it generates. Resource facts emerge only after an execution semantics is fixed, and the
verification characterization of NP supplies an execution semantics of a deterministic
verifier with polynomial execution cost →Asset outcome: Section 2.1 of Chapter 2 is
augmented with the distinction between structural facts and resource facts, assigning
computation-tree size to the descriptive layer. This distinction is restated inside the
hierarchical coordinates of Chapter 4 as the separation between internal description and
execution within L2, forming the operational form of the semantic layer critique criterion.
Original conjecture: The convention "real constants may be stored and retrieved at
unit cost" in the proof of the constant-encoding theorem can be read as a characterization
of a class of physical devices →Falsification: This convention does not correspond to
any concrete physical device, and its validity cannot be decided by experiment. It holds
only internally to Working Definition Two, so Theorem 6.2 is a Statement of logical
possibility, not physical possibility →Asset outcome: A physical qualification clause is
added after Theorem 6.2, clarifying that Working Definition Two is a logically consistent
bridging hypothesis whose physical validity is not adjudicated in this paper. Statement
6.7 in Chapter 6 registers "whether empirical physics satisfies this convention" as an
outstanding position at the L1 level, layered separately from the L2 content of the two
theorems.
Original conjecture: The cumulative count of strings of length at most n is 2n+1 −2,
the total sum of characteristic constant series is at most 1/3, and the binary expansion
of αL begins at the first digit after the radix point →Falsification: Including the empty
string, the cumulative count is 2n+1 −1; subtracting 2 gives the maximum value of i(x)
after index shift, and these two values were conflated in the original registration. The
true sum of the series over k ≥0 is 4/3, while 1/3 is the sum over k ≥1. Moreover, when
L = Σ∗, αL = 4/3 > 1, so the derived claim "begins at the first digit after the radix
point" fails →Asset outcome: The registered values in Steps 1 and 2 of the proof of
Theorem 6.2, Appendix B.4, E.2, E.3 are aligned with the Reading actually used in the
proof. The two readings genuinely relied on by the proof chain (i(x) ≤2n+1 −2, tail sum
equal to 1
34−n) were already correct; hence the carry argument, polynomial computability
conclusion, and the "strictly contains P" conclusion are unaffected. The conditional form
of the theorem and its registration Tag remain unchanged.
Original conjecture: Bridging Hypothesis D.1 may be registered in a bijective form
(bidirectional correspondence between physical process classes and polynomial-time al-
gorithm classes), while retaining the assertion that "QL1 has no equivalence relation
with P̸ = NP" →Falsification: The bijective form of D.1 includes the direction "every
polynomial-time deterministic algorithm is physically realizable". Combined with P = NP,
this yields a physical device for exhaustive search, so the truth of QL1 implies P̸ = NP
— the two assertions cannot both hold. Further inspection shows that D.1 in Chapter 3
was originally unidirectional, creating a contradiction between the two registrations →
Asset outcome: D.1 is uniformly registered as unidirectional (from physical completability
to model decidability; Item 4 of Appendix D.1 records the directional gap), aligned
33

with the original Statement in Chapter 3, Corollary 3.5, and Statement 3.5. Case
2 of Theorem 4.7 and Case 2 of Appendix B.2 are treated under unidirectionality; the
missing direction is exactly the channel from physical impossibility to model impossibility.
Registrations in Statement 4.2, Definition 4.5, the proof of Lemma 4.6, and Appendix
G.3 are synchronously aligned. The conclusion of the criterion-independence theorem and
the three-case layered structure are unaffected: the three cases still exhaust the usages of
Q, and failure reasons remain partitioned by absence of channel versus restatement.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Sipser, Michael. Introduction to the Theory of Computation. 3rd ed. Boston: Cengage
Learning, 2012.
[2] Cook, Stephen A. "The Complexity of Theorem-Proving Procedures." In Proceedings
of the Third Annual ACM Symposium on Theory of Computing, 151–158. New York:
ACM, 1971.
[3] Garey, Michael R., and David S. Johnson. Computers and Intractability: A Guide to
the Theory of NP-Completeness. San Francisco: W. H. Freeman, 1979.
[4] Landauer, Rolf. "Irreversibility and Heat Generation in the Computing Process."
IBM Journal of Research and Development 5, no. 3 (1961): 183–191.
[5] Bennett, Charles H. "Logical Reversibility of Computation." IBM Journal of Research
and Development 17, no. 6 (1973): 525–532.
[6] Lloyd, Seth. "Ultimate Physical Limits to Computation." Nature 406, no. 6799 (2000):
1047–1054.
[7] Aaronson, Scott. "NP-Complete Problems and Physical Reality." ACM SIGACT
News 36, no. 1 (2005): 30–52.
[8] Deutsch, David. "Quantum Theory, the Church-Turing Principle and the Universal
Quantum Computer." Proceedings of the Royal Society of London A 400, no. 1818
(1985): 97–117.
[9] Shor, Peter W. "Polynomial-Time Algorithms for Prime Factorization and Discrete
Logarithms on a Quantum Computer." SIAM Journal on Computing 26, no. 5 (1997):
1484–1509.
34

[10] Blum, Lenore, Felipe Cucker, Michael Shub, and Steve Smale. Complexity and Real
Computation. New York: Springer, 1998.
[11] Fortnow, Lance. "The Status of the P versus NP Problem." Communications of the
ACM 52, no. 9 (2009): 78–86.
[12] Siegelmann, Hava T., and Eduardo D. Sontag. "On the Computational Power of
Neural Nets." Journal of Computer and System Sciences 50, no. 1 (1995): 132–150.
[13] Zhou,
Changzheng,
and Zhou Ziqing. 2026. Semantic Grounding 1;
Mil-
lennium Problems under Three-Layer Review:
Criterion Operationalisation,
Jurisdictional Adjudication,
and Conditions for Lifting Suspension. Zenodo.
https://doi.org/10.5281/zenodo.24519634.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 2; Grammar Preser-
vation and Semantic Suspension: The Jurisdictional Boundary of Verifiability Con-
straints. Zenodo. https://doi.org/10.5281/zenodo.24519720.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. Semantic Grounding 3; Joint Suspension
of Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and
Coding Obstruction. Zenodo. https://doi.org/10.5281/zenodo.24519825.
Appendix A: Complete Formulation and Comparison of
the Two Formalizations
A.1 Complete statement of Working Definition I (standard
Turing-simulable model).
A physical computation process is called realizable if it consists of a sequence σ1 through
σT, where T is bounded by a polynomial in the input length; each σt is a local operation
that reads and writes only state descriptions of bounded size; precision and energy
remain finite throughout. This formalization aims to cover the same class of processes
as the Church–Turing–Deutsch physical thesis; this correspondence serves an expository
positioning. programmatic
Explanation. This definition functions as a bridging hypothesis: it identifies “physically
realizable” with “Turing-simulable”, forming one passage from L1 to L2, rather than the
unique intuitive translation of the phrase “physically realizable”. The intuition itself carries
no formalization; formalization is a modeling choice.
What is preserved. Working Definition I gives an explicit identification of realizability
with Turing-simulability.
Easily misread as. The definition asserts that the full physical world is Turing-simulable
— the definition is a convention, and its physical validity is not adjudicated in this paper.
35

A.2 Complete statement of Working Definition II
(unbounded-precision real model).
A physical computation process is called realizable if it consists of a sequence of arithmetic
operations on real registers, with the operation set addition, subtraction, multiplication,
division, and comparison. Each real constant may have arbitrary precision and can be
stored and retrieved at unit cost; reading out the full precision of a real number incurs no
cost. This formalization is a simplified version of the Blum–Shub–Smale real model: it
retains the two building blocks of field arithmetic and comparison, while omitting machine
details of registers and program structure. proved
Explanation. This definition is likewise a bridging hypothesis: it identifies “physically
realizable” with polynomial-time processes over the real model, forming a second passage
from L1 to L2. It does not compete with the first passage for the “physical original
meaning” — no such original meaning exists for competition.
What is preserved. Working Definition II gives an explicit identification of realizability
with computability over the real model.
Easily misread as. The definition asserts that devices exist which access arbitrary-
precision real constants at unit cost — the definition makes no such assertion.
A.3 Comparison of the two formalizations.
The table below presents the comparison using the hierarchical coordinates from Chapter
4.
Table 1: Comparison of the Two Formalizations
Control item
Working Definition I
Working Definition II
Process structure
Sequence of local operations
Arithmetic sequence over real registers
Precision convention
Finite precision
Unbounded precision
Real constant cost
No real constants involved
Unit cost for storage and retrieval
Retrieval cost
Not applicable
Retrieval of full precision with zero cost
Relation to
Turing-simulability
Realizability is equivalent to
Turing-simulability; this is one choice for
the L1-to-L2 channel
Realizability is strictly stronger than Turing-
simulability; this is another choice for the L1-to-L2
channel
Extension of physically
decidable class
Equals P (Theorem 6.1)
Equals the class of all languages (Theorem 6.2)
Statement A.1 (support for the comparison table). The first two rows of the table
reproduce the verbatim content of the two definitions; the middle three rows contain all
points of divergence verified by Proposition 5.3 in Chapter 5; the last two rows are the
conclusions of the two theorems in Chapter 6. The table contains no claims beyond the
content already proved in the main text. proved
What is preserved. All differences between the two definitions reduce to three explicit
conventions, and their extensional differences are supported by two theorems.
Easily misread as. The two definitions are equivalent and interchangeable — their
extensions are strictly distinct, and they are not interchangeable.
A.4 Statement on the physical status of conventions.
Each of the three conventions — whether precision is finite, whether real constants
are free, and whether readout is free — has both proponents and opponents within
36

the physics literature. This paper does not adjudicate the physical validity of these
conventions; it merely employs them as two consistent logical pivots. Each pivot is
internally self-consistent, and all conclusions of this paper attach to them in conditional
form. programmatic
Explanation. This statement provides a boundary positioning, marked as program-
matic and not cited in downstream arguments.
What is preserved. The choice of bridging hypothesis is a modeling decision, and
adjudication belongs to empirical physics.
Easily misread as. The statement implies that the two pivots have no merit ordering —
the statement does not evaluate merit, only assigns the locus of adjudication.
Appendix B: Complete Details of the Core Theorem
Proofs
B.1. Complete proof of Lemma 4.6. Proposition: Under bridging
Hypothesis D.1, QL2 is equivalent to P̸ = NP; the equivalence
between QL1 and P̸ = NP fails. proved
Proof. First half. By Definition 4.5, model M is the polynomial-time deterministic
Turing machine model, and QL2 can be directly rewritten as the following statement: there
exists no polynomial-time deterministic algorithm that, for any language L ∈NP and
input x, outputs a witness y accepted by the verifier, or decides that no witness exists.
Forward direction: Suppose P = NP.
For every language in NP, there exists a
polynomial-time decision procedure. For accepting instances, using the verifier as a decision
oracle, the standard self-reduction that determines candidate witness bits sequentially
from the least significant bit to the most significant bit and checks each bit can output a
complete witness in polynomial time: at most one verifier call per bit determination, the
witness length is bounded by a polynomial in the input length, so the total number of calls
is polynomial. Each call costs polynomial time, and their product remains polynomial.
Therefore the search can be completed in polynomial time, and QL2 is false.
Reverse direction: Suppose a polynomial-time algorithm accomplishes the search. On
accepting inputs, the algorithm outputs a witness accepted by the verifier; on rejecting
inputs, the algorithm decides that no witness exists. Both cases yield a definite answer,
so this algorithm itself is a decider, P = NP, and QL2 is false. Combining both directions,
the claimed equivalence holds.
Second half. QL1 quantifies over physical devices, and its truth value depends on the
empirical question of which device classes count as admissible physical devices, which
cannot be settled by complexity theory; the relation between P and NP is a purely
mathematical problem. By the one-way Registration of D.1 (Statement 4.2), the
conjunction of D.1 and P̸ = NP only entails QL1 via QL2 in one direction, giving no
equivalence in either direction. If D.1 is negated, there exists a physical process that can
complete the search in polynomial time with no deterministic algorithm simulating it in
polynomial time; in this case QL1 is false while P̸ = NP may still hold. Both scenarios
break the equivalence. This completes the proof.
What is preserved. The equivalence of the free-search statement with P̸ = NP holds
only under the model reading and conditional on D.1.
37

Easily misread as. The lemma asserts that “physical free search” is equivalent to P = NP
— the lemma asserts this equivalence only for the model reading.
B.2. Complete proof of Theorem 4.7. Proposition: Let critique K
be the pair (Q, C), where the substantive content of Q is the
free-search statement and C is “the standard formulation of NP is
nonphysical”. Then K cannot establish C independently of the P
versus NP problem, and the reason for failure stratifies with the
reading of Q. proved
Proof. Case 1: K takes QL1 as its premise and does not invoke the bridging hypothesis.
By Proposition 4.3 in Chapter 4, there is no logical passage from L1 to L3. Hence
regardless of the truth value of QL1, the premises of K cannot support C.
Case 2: K takes QL1 as its premise and invokes D.1. The one-way Registration of
D.1 (Registration Item Four in Appendix D.1) only gives consequences when QL1 is false
and provides no passage when QL1 is true; there remains no logical passage from QL1 to C.
The failure reason is the same as in Case 1, with the only difference that the directionality
of the gap is explicitly registered.
Case 3: K takes QL2 as its premise. By Lemma 4.6, QL2 is equivalent to P̸ = NP. If
P = NP, then QL2 is false and the premise of K collapses. If P̸ = NP, then QL2 is true,
but the validity of K is conditional on P̸ = NP. If K uses this to reject the legitimacy of
the NP formulation, it presupposes inside the argument the proposition it claims to cite
independently of the open problem, which constitutes circular reasoning. Neither subcase
can establish C independently. The three cases exhaust all possibilities, completing the
proof.
What is preserved. The independence of the stratified criterion covers the two readings
separately via the two directions: absence of passage and circularity.
Easily misread as. The theorem has no content in the case P = NP — the collapse of
the premise is itself part of the conclusion.
38

B.3. Details and conditional Statement for Theorem 6.1. The
main proof of the degeneracy theorem appears in §6.1 of Chapter
6; the full conditional meaning is registered here. The substantive
premise for reverse simulation is: every stepwise behaviour of the
class of realizable processes can be reproduced by a Turing
machine with bounded overhead. This premise is jointly
supported by Condition 1 (polynomial bound on step count) and
Condition 2 (bounded single-step state description) of Working
Definition One: Condition 1 controls the total number of steps,
and Condition 2 guarantees a constant upper bound b,
independent of step index, such that the reproduction cost of one
step is at most b. The total cost is bounded by bT and remains
polynomial. Condition 3 (finite precision, finite energy) does not
enter the overhead argument; it constrains the physical
admissibility of machines in the forward process. The full
conditional meaning is given by the hierarchical framework of
Chapter 4: the conditions of the theorem are a strong form of the
bridging hypothesis. “Degeneracy is a direct unfolding of this
formalisation” is not an accusation but a direct manifestation of
the hierarchical structure — the conclusion is entailed by the
choice of passage, and its cognitive value is realised in
juxtaposition with Theorem 6.2 (Theorem 6.3). proved
What is preserved. The conditionality of the degeneracy theorem is fully located, with
no undeclared hidden premises.
Easily misread as. The conditional statement is a defensive self-exemption — it is the
necessary form under which the incomparability claim can be stated.
39

B.4. Details for Theorem 6.2. The main proof of the
constant-coding theorem appears in §6.2 of Chapter 6; three
technical points easily overlooked are registered here. First,
existence of the bijection i: standard enumeration stratified by
length and lexicographic ordering within each sheaf gives exactly
2n+1 −1 strings of length at most n. Take i(x) as the enumeration
index minus one; then the maximum value of i(x) is 2n+1 −2, so
the binary length of i(x) is at most |x| + 1, and computing i(x)
requires only polynomial-time integer arithmetic. Second, series
convergence: αL is bounded above by the sum of the series with
general term 2−2k, which equals 4/3. Third, no carry propagation:
the sum of bits after the 2n-th position is at most 1
32−2n, which is
strictly less than half of one unit at the 2n-th position. Therefore
the least significant bit after rounding is exactly c(x). All three
points rely only on the explicit clauses of Working Definition Two,
with no additional inputs. proved
What is preserved. The three technical points of the coding construction are indepen-
dently verifiable and correspond one-to-one with the model conventions.
Easily misread as. The supplementary details expand the scope of the theorem — the
scope remains unchanged and is still a conditional statement.
Appendix C: A Preemptive Response to the Circularity
Charge
C.1 Restatement of the charge.
One possible charge runs as follows: this paper claims that “physical reconstruction
produces no new classes”, while the proof of this claim employs a working definition of
“physically realizable”, which identifies realizability with Turing-simulability; hence the
conclusion is guaranteed by the premise’s language, and the argument is circular. proved
Explanation. “proved” means the tag refers to an accurate reconstruction of the
charge — this is the strongest formalization of the charge, and the response targets this
formalized version.
What is preserved. The response addresses the strongest form of the charge, not a
straw man.
Easily misread as. C.1 grants that the charge holds — C.1 only restates, and does not
adjudicate.
C.2 Response.
The charge targets the unconditional version of the conclusion; all Statements in this
paper are conditional. Under working definition one as the premise, the conclusion reads
“the physical class along this channel equals the original class”; under working definition
40

two as the premise, the conclusion reads “the physical decision class along this channel
equals the class of all languages”. The two conditionals have distinct antecedents and
distinct consequents, and Proposition 6.4 in Chapter 6 verifies that neither theorem
uses implicit assumptions outside the working definitions. One critical supplementary
point: the “condition” in the conditional formulation is exactly the bridging hypothesis
itself, whose hierarchical placement is given in Chapter 4 — Proposition 4.3 proves that
no channel exists from L1 to L3 without a bridging hypothesis, and Proposition 4.9
gives the translation structure of the channel. The condition is therefore not a disguise
for the argument, but the inherent form of the problem: the physicalization problem
only acquires an extension via bridging hypotheses, and any conclusion about “whether
physicalization degenerates” can only be a conditional. proved
What is preserved. The object of the circularity charge (an unconditional conclusion)
does not appear in this paper; the conditional form is dictated by the hierarchical structure
of the problem.
Easily misread as. The response exempts all conditionals from circularity charges — the
response only exempts conditionals whose antecedent is explicitly registered and whose
consequent does not exceed the antecedent.
C.3 Hierarchical version of critical repositioning.
The final form for repositioning critiques of the “non-deterministic non-physical” type
is given using the hierarchical coordinates from Chapter 4. Semantic sheaf critique:
the claimed impossible operation “entering multiple successors simultaneously” has no
corresponding event within the machine semantics of L2, so the critique fails before
reaching L1. Empirical reading of the resource-sheaf critique: QL1 belongs to L1, and
no channel connects it to the justifiability of L3 NP formulations in the absence of
bridging hypotheses; this is repositioned as an L1 empirical problem. Model reading of the
resource-sheaf critique: QL2 belongs to L2, and under D.1 it is equivalent to P̸ = NP; this
is repositioned as a restatement of an undecided Proposition. Formal-level discussion:
working definitions one and two constitute two channels from L1 to L2, and the problem
of the physicalization extension is repositioned as a channel-selection problem. These four
repositionings together cover all possible forms of the critique. proved
What is preserved. Each class of critique occupies a definite position within the L1, L2,
L3 coordinate system; none remains ungrounded.
Easily misread as. Repositioning dissolves the critical intuition — repositioning preserves
the critical intuition and only fixes its hierarchical locus.
41

Appendix D: Bridging Assumption D.1 and Boundary
Cases
D.1 Formal Registration of Bridging Assumption D.1. D.1: If
there exists a physical process that performs NP witness search in
polynomial time, then there exists a polynomial-time
deterministic Turing machine accomplishing the same task.
Registration item one: correspondence with the hierarchy table in
Chapter 4 — D.1 is a one-way translation convention from L1 to
L2, directed as "physical processes are translatable into model
processes". Registration item two: the usage pattern of D.1
within this paper — it appears only as the antecedent of
conditional statements, and no conclusion depends on it as an
unconditional assertion. Registration item three: the physical
validity of D.1 is not adjudicated within this paper. Registration
item four (directional gap): the reverse translation from models to
physics is not contained in D.1; this gap ensures that the truth of
QL1 does not imply any L3 conclusion (Corollary 3.5), and makes
Case Two of Theorem 4.7 treated as channel-free. [programmatic]
Explanation. D.1 is registered as an assumption and marked programmatic; the main
text cites only its conditional form within conditionals, complying with the constraint that
"programmatic Statements are not cited unconditionally by downstream arguments".
What is preserved. The identity, usage pattern, directionality and adjudication locus
of D.1 are all made explicit. Easily misread as. Registration confers axiomatic status
on D.1 — registration merely records a convention and does not elevate its truth status.
D.2 Hierarchy-assignment table for two working Definitions. The
following table locates the two working Definitions within the
hierarchy coordinates of Chapter 4.
Table 2: Layered Placement of the Two Working Definitions
Registration Item
Working Definition I
Working Definition II
Proposition Hierarchy
Strong channel from L1 to L2: realizability is
identified with Turing simulability
Alternative channel from L1 to L2: realizabil-
ity is identified with real-model processes
Relation of D.1
Strong form of D.1: the equivalence between
realizability and Turing simulability is
encoded bidirectionally into the definition
D.1 fails under this channel
Extensional Result
Physicalized class coincides with the original
class (Theorem 6.1)
Physicalized decision class coincides with the
class of all languages (Theorem 6.2)
Statement D.1 (verification of assignment table). The three rows of the table correspond
directly to Proposition 5.3 in Chapter 5, the conclusions of the two Theorems in
Chapter 6, and the channel concept of Chapter 4, with no new assertions added. [proved]
42

What is preserved. The full identities and results of both formalizations are verifiable
within a single table. Easily misread as. The table orders the two channels — the table
only registers entries and imposes no ordering.
D.3 Boundary case: cost redefinition of QL1 under the real-number
model. Under the classical channel, the "freedom from
exponential cost" of QL1 is interpreted in terms of step count and
energy consumption of deterministic algorithms; under the
real-number model channel, if realizability is still judged by the
second working Definition, "cost" must be redefined — because
one step of real arithmetic carries a different computational
capacity from one step of a Turing machine, the reference frame
for exponential cost shifts, and the formulation of QL1 must be
translated together with its cost metric. Otherwise the same
sentence carries no shared meaning across the two channels. This
necessity is exactly a manifestation of hierarchy sliding: the term
"cost" without a declared channel has no definite referent. [proved]
Proof. First half verification: when exponential cost is measured by step count, the
computational capacity of a step depends on the model; the constant steps of the second
working Definition can accomplish Turing-non-polynomial decisions (Theorem 6.2), so
the extension of "exponential cost" differs across the two channels. Second half verification:
if the word "cost" is used in a text without declaring the channel, its extension drifts
with the channel chosen by the reader and its semantics remain undetermined; this is the
negation of the translation requirement stated in Proposition 4.9 of Chapter 4. □
What is preserved. Propositions with empirical readings must be translated alongside
their metrics when changing channels. Easily misread as. The boundary case weakens
the significance of QL1 — what is weakened is the definiteness of its channel-free formulation,
not its empirical content.
D.4 Adjudication locus of boundary cases. The adjudication locus
of all boundary cases above is fixed: whether empirical physics
satisfies a bridging assumption belongs to the L1 level and is
adjudicated by empirical physics; the extension class along any
self-consistent bridging assumption belongs to the L2 level and is
adjudicated by mathematical proof; class membership relations
belong to the L3 level, and all its open problems (P versus NP,
BQP versus NP) are registered in this paper either as conditionals
or as "open". [programmatic]
Explanation. This registration is a boundary localization, marked programmatic and
not cited by downstream arguments.
What is preserved. Every boundary question has a definite adjudication locus, with
43

no unassigned suspension. Easily misread as. The registration implies all boundary
problems will be solvable soon — the registration only assigns loci and makes no claim
about solvability.
Appendix E: Numerical Details and Carry Verification
of the Real-Number Construction
E.1. Registration of Targets and Overview of the Construction
The construction in this appendix serves Theorem 6.2 (Constant Coding Theorem) in
Chapter 6. The construction consists of four components: the enumeration bijection i, the
characteristic constant αL, carry-free verification, and cost accounting. Complete details
are given for each component below. proved
Remark. The Tag refers to the well-posedness and verifiability of each of the four
constructions.
What is preserved. All content of this appendix supports a targeted theorem and
carries no independent claim. Easily misread as. The appendix independently claims
the physical realizability of the real-number model — no such claim is made here.
E.2. Explicit Construction of the Enumeration Bijection
Strings of length n are ordered lexicographically and enumerated in layers starting from
the empty string: there is 1 string of length 0, 2 strings of length 1, and 2n strings of length
n. Therefore the cumulative count of strings with length at most n is 2n+1 −1. Define
i(x) as this layered enumeration index minus one; then i is a bijection, i(x) ≤2n+1 −2,
and the binary length of i(x) is at most |x| + 1, i.e., |i(x)| = O(|x|). To compute i(x)
from x: read x bitwise and maintain a counter for the current sheaf; the counter value
after reading terminates is i(x). The binary integers involved have bit length O(|x|), and
the number of addition and subtraction operations is O(|x|), so the computation runs in
polynomial time. proved
What is preserved. The bijection satisfies the linear bit-length bound and is computable
in polynomial time; both properties are explicitly verified. Easily misread as. Enu-
meration depends on the choice of alphabetical order — layered lexicographic order is
merely one concrete implementation, and any enumeration satisfying the bit bound and
computability condition may substitute.
E.3. Convergence of the Series
The general term of αL is c(x) · 2−2·i(x), where c(x) ≤1. Hence αL is bounded above
by ∑︁∞
k=0 2−2k = 4/3. The series converges, so αL is a well-defined real number; its
binary expansion has nonzero digits only at even positions 2 · i(x), with the units place
corresponding to the string satisfying i(x) = 0. proved
What is preserved. The existence of αL does not rely on any property of L and is
well-defined even for undecidable languages. Easily misread as. Convergence relies on
the restriction that nonzero digits lie on even positions — this estimate uses only the
upper bound of the general term, while the even-position structure is employed in the
next step.
44

E.4. Carry-Free Verification
Let n = i(x). Set β = αL·22n. The least significant bit of the integer part of β corresponds
to the 2n-th bit in the binary expansion of αL. The sum of all bits after this position is
bounded by ∑︁∞
k=n+1 2−2k = 2−2n · 1/3, which is strictly less than half of 2−2n. Therefore
the lower bits do not generate a carry into the 2n-th bit, the digit at the 2n-th position
remains c(x), and ⌊β⌋mod 2 = c(x). The odd positions are identically zero, guaranteeing
at least one zero bit between adjacent nonzero digits; no cascading carry appears in the
full expansion. proved
What is preserved. The read-out bit exactly equals the characteristic bit, and encoding
is lossless. Easily misread as. Losslessness depends on truncation error control —
this construction is exact read-out rather than approximate read-out, so there is no
error-analysis sheaf.
E.5. Cost Accounting
List of operations for the decision procedure: compute n (E.2, polynomial time), read αL
(unit cost, Clause 2 of the working definition), one multiplication, one floor operation, one
modulo-2 operation. The total number of operations is constant plus polynomial. Under
the cost convention of Working Definition 2, the whole procedure runs in polynomial time.
proved
What is preserved. The polynomial-time property is fully supported by the model cost
convention; the conclusion changes if the convention is altered. Easily misread as. The
accounting omits the constant preparation cost — preparation cost is explicitly covered
by the "unit-cost storage" clause in Working Definition 2.
Appendix F: Terminology, Symbols, and Literature
Boundaries
F.1 Symbol table.
The table below gives the unified assignment of symbols throughout the text.
Table 3: Register of Symbols
Symbol
Meaning
Sheaf affiliation
L1, L2, L3
Empirical physical proposition sheaf, model-formal proposition sheaf,
class-membership proposition sheaf (Definition 4.1)
Coordinate system
QL1
Empirical reading of free-search propositions (Definition 4.4)
L1
QL2
Model reading of free-search propositions (Definition 4.5)
L2
D.1
Bridging Hypothesis: one-way translation convention from physical
completability to model decidability (Appendix D.1)
Channel from L1 to L2
Working Definition I, II
Two formalizations of realizability (Definition 5.1, 5.2)
Two channels
Pphys, NPphys
Resource-bounded subclasses under Working Definition I
(Definition 6.1)
L3
P b
phys
Physicalized decidability class under Working Definition II
(Theorem 6.2)
L3
BQP
Bounded-error quantum polynomial-time language class
L3
Statement F.1 (Completeness of the symbol table). Every symbol in the table has a
unique defining entry in the main text, with no one symbol carrying distinct meanings;
45

the three symbols QL1, QL2, D.1 are the core symbols of the framework in Chapter 4, and
all downstream citations are subject to this table. [proved]
What is preserved. Symbols have a single meaning across the whole text and may be
traced item by item.
Easily misread as. The symbol table forms a new definitional sheaf — the symbol table
only performs registration, not definition.
F.2 Terminological conventions.
“Physically realizable” in this paper exclusively refers to the bridging hypothesis char-
acterized by Working Definition 1 or Working Definition 2, and its everyday intuitive
meaning is not adopted; “degenerate” means the physicalized class has the same extension
as the original class; “resource subclass” is interpreted following Definition 5.4 in Chapter
5; “bridging hypothesis” denotes the equivalence convention establishing a channel from
L1 to L2. A single term does not carry a second meaning throughout the text. [proved]
Remark. A Tag refers to agreed verifiability: each of the four terms corresponds to a
unique entry in the main text.
What is preserved. Term monosemy eliminates possibilities of ambiguous readings.
Easily misread as. The conventions forbid intuitive discussion — the conventions
constrain only the text of this paper, not discussion outside the text.
F.3 Literature boundary statement.
All literature cited herein consists of real, retrievable publications, totalling 12 items,
whose bibliographic information has been cross-checked itemwise against records of public
publications; this verification constitutes a machine-readable check record and is registered
under the three-family tags as [measurement]. The citation of the Cook–Levin theorem
follows Cook 1971 together with standard textbook formulations; the proofs of Theorem
6.1 and Theorem 6.2 are self-contained derivations in this paper over public models
(the Turing machine model and the Blum–Shub–Smale real-number model) and do
not constitute paraphrases of theorems from the literature; the open Statement on the
relation between BQP and NP registers a field consensus and is not a contribution of this
paper; literature precedents for the encode–decode construction are registered in parallel
in Appendix H. This paper contains no numerical experiments and bears no obligation to
declare data sources. [programmatic]
Remark. This statement serves as boundary positioning, marked programmatic and not
cited in downstream arguments; the bibliographic cross-check alone is a factual verification
record registered separately under [measurement].
What is preserved. The boundary between literature and self-contained proofs is
clear, with no fabricated sources; coverage of the three-family tags interlocks between the
abstract layer and the appendix layer.
Easily misread as. The statement implies that the theorems of this paper have no
precedents whatsoever — the mathematical content of the encoding construction has
standard precedents in real-model literature, which are explicitly registered in Appendix
H; the contribution of this paper lies in its channel assignment and juxtaposition usage.
46

F.4 Registration of three-family tag coverage.
Verification registration for three-family tag coverage of numbered statements in the full
text is as follows: numbered statements in Chapters 2 and 3 (Statement 2.1–2.3, 3.1–3.3,
3.5) are assigned [proved] for definitional verification; numbered entries in Chapters 4–7
and appendix numbered entries are tagged at their respective definitions; [programmatic]
is restricted to bridging hypotheses, interpretive judgements and boundary statements;
[measurement] is instantiated in the literature boundary statement F.3 and the factual
verification content of Appendix H.1. After item-by-item counting, no numbered statement
in the full text remains untagged, and the coverage of the three-family tags is complete.
[proved]
Remark. A Tag refers to the verifiability of this registration entry: the counting scope
and registration criteria may be reviewed itemwise against the defining locations in each
chapter.
What is preserved. The three-family tags form the evidence-grading mechanism of this
paper, whose own coverage completeness is explicitly registered; registration does not
supersede the semantics of tags on individual entries.
Easily misread as. Coverage registration replaces the function of itemwise tags —
registration only tallies coverage, and the tag semantics of each entry remain governed by
their defining locations.
Appendix G: The Propositional Hierarchy Table and
the Formalization of Bridging Assumptions
G.1 Three-layer propositional table. The expanded form of
Definition 4.1 in Chapter 4 is as follows.
Table 4: The Three-Layer Proposition Table
Sheaf
Quantifier domain
Truth bearer
Adjudicating discipline
Examples in this paper
L1
Physical devices
and resources
Physical world
Empirical physics
Landauer energy lower bound, Lloyd
computational limit, QL1
L2
Intra-model
processes
Model structure
Mathematics
QL2, realizable process classes
L3
Languages and
complexity classes
Mathematical
structures
Mathematics
L ∈P, P̸ = NP, BQP
Statement G.1 (Closure of the three-layer table). All numbered statements in this paper
can be assigned to some cell in the table or its conditional combinations; no statement
crosses quantifier domains without declaring a channel. [proved] Remarks. Verification
procedure: count the quantifier domains of numbered statements chapter by chapter.
Cross-domain statements (Lemma 4.6, Theorem 4.7, Theorem 6.1, 6.2, 6.3) all explicitly
carry clause D.1 or working definitions in conditional form. What is preserved. The
coverage of all statements by hierarchical coordinates is complete. Easily misread as.
Closure is a mathematical theorem — it is an inventory check, not a structural theorem.
47

G.2 Distinction table for QL1 and QL2. The table below
consolidates the distinctions from Chapters 3 and 4.
Table 5: The Empirical and Model Readings of the Free-Search Proposition
Registration Item
QL1
QL2
Quantifier Domain
Physical device class
Deterministic process within model M
Sheaf Level
L1
L2
Relation to P̸ = NP
No equivalence relation
Equivalent under D.1 (Lemma 4.6)
Truth Adjudication
Empirical physics
Mathematics (conditional on D.1)
Consequence of Critical Use
No access channel (Theorem
4.7 Case I, II)
Restates undecided proposition (Theorem 4.7 Case III)
Statement G.2 (Support for the distinction table). The five rows of the table correspond
directly to Definition 4.4, 4.5, Lemma 4.6 and Theorem 4.7. [proved] What is preserved.
The two readings of Q within the total-gap resolution are fully formalized here, and the
whole table may be cited. Easily misread as. The distinction resolves the problem of Q
— the distinction retains the problem and only fixes its hierarchy.
G.3 Formal statement of the bridging assumption. The formal
form of bridging assumption D.1 (Appendix D.1): there exists a
translation map τ sending statements of the form “a
polynomial-time physical process completes computational task φ”
in L1 to statements of the form “a deterministic Turing machine
computes φ in polynomial time” in L2, and τ preserves truth
values; τ is registered only in this direction, and its inverse
direction (“the model process is physically realizable”) is not
contained within D.1. The directional gap described in
Registration Item 4 is exactly that τ has no inverse. Working
Definition 1 is the strong form of D.1; Working Definition 2
invalidates the simulation direction (there exist polynomial-time
real-valued processes that accomplish Turing-undecidable
decisions) and uses real-valued model processes as the carrier of
realizability, forming an alternative channel. [proved]
Remarks. Tag refers to consistency checking between the formal statement and the
main-text definitions: the existence of τ is given by the conditional form of D.1, and the
correspondence between the two working definitions and τ is verified by Proposition 5.3 in
Chapter 5. What is preserved. The bridging assumption acquires a citable formal form,
the notion of a channel acquires a precise meaning, and the directionality of channels is
explicitly registered. Easily misread as. The formal statement adds new content to D.1
— the formal statement only reorganizes existing content and adds no new assertions.
48

G.4 Master correspondence table of channels and results. The
hierarchical placement of the main results of the paper is given
below.
Table 6: Channels and Results: Master Correspondence Table
Result
Content
Hierarchical Positioning
Lemma 4.6
QL2 is equivalent to P̸ = NP under D.1; QL1 is not
equivalent
L2 result with L1 positioning
Theorem 4.7
Critique cannot establish conclusions independently; reasons
are stratified
Methodological result
Theorem 6.1
The physicalized class along Working Definition I equals the
original class
L3 result, conditional on Channel I
Theorem 6.2
The physicalized decision class along Working Definition II
equals the class of all languages
L3 result, conditional on Channel II
Theorem 6.3
Incomparability: degeneracy has no model-independent
answer
Meta-result
Statement 6.5
BQP is an L2 model change, not an L1 predicate addition
Hierarchical positioning
Statement G.4 (Dependency closure of the master table). The premises and conclusions
of every result in the table are explicitly registered in the main text; the master table itself
introduces no new dependencies. [proved] What is preserved. Hierarchical placement
and dependency tracing for all main results of the paper can be accomplished within a
single table. Easily misread as. The master table replaces the main text — the master
table is an index, and all proof burden remains with the corresponding entries in the main
text.
Appendix H: Literature Correspondence and Originality
Layering of the Constant-Encoding Construction
H.1 Precedent positioning of the construction.
The encoding–decoding construction that embeds the feature sequence of a language into
a single real constant and reads out bitwise appears as a standard observation in the
literature on real-number computation and analog computation: the Blum–Shub–Smale
real model permits machines to carry arbitrary real constants, so a single register may
contain an infinite amount of information, which is a baseline fact in discussions of this
model [10]; the work of Siegelmann and Sontag on analog recurrent neural networks proves
that after relaxing weights from rational numbers to real numbers, the class of languages
decidable by the network expands from polynomial-time classes to all languages [12]. With
respect to the information organization scheme “embedding all feature information of the
decision object into a single real number and reading bitwise by input index”, the core
construction in their proof is isomorphic to the construction in steps two through four
of Theorem 6.2 of this paper: both satisfy the three criteria: global encoding, lossless
bitwise readout, and readout cost not counted toward the encoded information quantity.
measurement
Remark. The tag indicates that the content of this entry belongs to fact-checking
items (literature existence, attribution of results, verifiability of isomorphism judgment),
and the registration standard is consistent with the measurement implementation in
F.3.
49

What is preserved. The sheaf of the construction for Theorem 6.2 has clear precedents
in the literature; this paper does not claim this sheaf as a new result.
Easily misread as. H.1 retracts Theorem 6.2 — the conditional force, proof and
registration of the theorem remain completely unaffected; this section merely assigns a
literature coordinate to the construction.
H.2 Three distinctions from precedents.
First, distinction of identity: in the precedent literature, this construction functions
to adjudicate the physical unrealism of the model (as evidence that the model is “too
powerful”); in this paper, the same construction functions to provide a self-consistent
instance for the L1-to-L2 channel, and the object of adjudication shifts from the model
itself to the selection of bridging hypotheses. Second, distinction of usage: in precedents,
the construction alone suffices to support the conclusion; in this paper the construction
must be juxtaposed with the degeneration theorem to carry content — either statement
alone is a literal rendering of a conditional, and the incomparability metaresult emerges
only under juxtaposition (this point is registered in the remark for Theorem 6.3). Third,
distinction of registration: this paper explicitly registers the sensitivity of the free-constant
convention (collapse under the two weakening paths of finite-precision cost and linear
readout dissipation) as an integral part of the theorem remarks, rather than leaving it as
a footnote or remedial discussion in subsequent literature. programmatic
Remark. This entry provides interpretive correspondence, is marked programmatic
and is not cited by downstream arguments.
What is preserved. The manner in which this paper employs the construction is
pointwise distinguishable from the literature precedents, with differences concentrated at
identity, usage and registration.
Easily misread as. H.2 asserts that precedent literature uses this construction “only”
to adjudicate unrealism — the construction serves other purposes in precedents; this
correspondence isolates only the functional difference most relevant to this paper.
H.3 Statement on layering of originality.
Sheaf layer: the encoding–decoding construction itself is not a new result of this paper;
there are no new theorems on this sheaf, and this boundary statement does not alter
the validity of the contributions in the subsequent two layers. Positioning layer: the
contribution of this paper lies in placing this construction in its identity as a bridging
hypothesis within the hierarchical coordinates of Chapter 4, turning the free-constant
convention from a background assumption of the argument into an explicit clause inside
the class definition, which thereby becomes inspectable, replaceable and accountable
(this operational positioning is given in Proposition 5.6). Juxtaposition layer: the
incomparability metaresult supported by the juxtaposition of the degeneration theorem
and the constant-encoding theorem (Theorem 6.3) has a statement form unique to this
paper. The three layers are mutually independent: the honesty boundary of the sheaf
layer is a validity condition for the contributions of the positioning and juxtaposition
layers, not a weakening. programmatic
Remark. This statement provides boundary positioning, is marked programmatic and
is not cited by downstream arguments; its layering standard interlocks with the literature
boundary statement in F.3 and the measurement registration in H.1.
50

What is preserved. The originality of this paper manifests at the positioning layer and
the juxtaposition layer, while the precedent attribution of the sheaf layer is an explicitly
registered fact.
Easily misread as. The layering statement demotes Theorem 6.2 to a “restatement of
a known result” — the conditional content, proof and registration of the theorem remain
unchanged; the layering applies to attribution of contributions, not to the force of the
theorem.
(End of Appendix, End of Paper)
51
